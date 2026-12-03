# 第 44 堂：etcd / ZooKeeper 實務

> **位置**：第四部分「共識層」的第八堂。前兩堂把 Raft 的選主和日誌複寫拆開來看，這堂把它們「包成產品」：**etcd（Raft）和 ZooKeeper（ZAB）是把共識演算法包成一個小型、強一致的鍵值服務**，讓你的應用不用自己寫共識，就能做分散式鎖、選主、服務發現和設定中心。Kubernetes 的所有狀態都住在 etcd 裡。

## 0. 先公布第 43 堂測驗答案

1. **commitIndex = 9**。把 leader 自己（10）和 matchIndex 排序：10、10、9、7、4，過半（3 台）都有的最大 index 是 **9**。index 9 是當前 term 5 寫的，可以直接提交；index 8（term 4）會跟著**間接提交**。答案不變。但若 index 9 是 term 4 寫的，就**不能**靠計數推到 9，要等某筆 term 5 的日誌過半。
2. nextIndex 從 6 開始：送 prev=(5, t6) → follower 第 5 格是 t4，拒絕；退到 prev=(4, t5) → 第 4 格是 t4，拒絕；退到 prev=(3, t4) → 一致，接受。follower 刪掉 4、5、6，換成 4:t5、5:t6，最後是 `[1:t1, 2:t1, 3:t4, 4:t5, 5:t6]`。**被刪的日誌不可能曾被提交**：若 4:t4 已提交，依 Leader Completeness 它一定在 term 6 leader 的日誌裡，但 leader 的 index 4 是 t5。
3. **情境**：3 節點，leader 和 S2 都「先回覆、背景 fsync」，leader 把自己 + S2 算成過半、回客戶端 OK，接著兩台同時斷電，日誌沒落盤就消失，新 leader 也沒有這筆 → **客戶端拿到 OK 的資料遺失**；S2 還可能忘了自己投過的票。**正確順序**：先持久化 HardState 和 Entries（fsync）→ 再送 Messages → 套用 CommittedEntries → `Advance()`。要降延遲用批次 fsync（group commit）和 pipeline，不要跳過持久化。

## 1. 一句話先講結論

**etcd 和 ZooKeeper 都是「3 或 5 台機器跑共識、對外提供一棵小而強一致的鍵值樹」的協調服務。** 它們真正好用的不是 get/put，而是四個積木：**租約／臨時節點（活著才存在）**、**watch（變更通知）**、**全域遞增的版本號（排序與 fencing）**、**條件交易（compare-and-swap）**。分散式鎖、選主、服務發現都是用這四塊拼出來的。

## 2. 為什麼需要「協調服務」

你在雲上跑 3 個副本的 Go 服務，每天凌晨要跑一次「產生月結發票」的排程。問題來了：

- 3 個副本都跑 → 發票重複開三次。
- 用 Redis `SETNX` 當鎖 → Redis 主從非同步複寫，主掛掉時鎖可能「消失」（第 34 堂），兩個副本同時以為自己拿到鎖。
- 用資料庫一列當鎖 → 可以，但持鎖的程序當機時誰來釋放？要自己寫逾時、心跳、清理。

協調服務把這些難題一次解決：**資料靠 Raft／ZAB 過半提交，不會因單台故障而遺失或分歧（第 41-43 堂）；「持有者死掉」靠租約或 session 自動偵測。** 代價是它**很小、很慢（每次寫入都要過半 fsync）**，所以只放「協調用的元資料」，不放業務資料。

## 3. etcd 的資料模型

etcd v3 是一個**扁平的、有序的 key 空間**（沒有真正的目錄，用前綴 `/services/payment/` 模擬），底層是 Raft 日誌 + bbolt（一個 B+Tree 檔案，第 24 堂）+ 記憶體中的 MVCC 索引（第 31 堂）。

| 概念 | 說明 |
|---|---|
| **revision** | 整個叢集共用的全域計數器，每次寫入 +1。像資料庫的 LSN |
| 每個 key 的版本 | `create_revision`（建立時的 revision）、`mod_revision`（最後修改的 revision）、`version`（這個 key 被改了幾次） |
| **MVCC** | 舊版本會保留，可以讀「revision 100 時的樣子」，直到被 **compaction** 清掉 |
| **lease** | 一個有 TTL 的租約，key 可以綁在 lease 上；客戶端要定期 KeepAlive，否則 lease 到期，綁在上面的 key **全部自動刪除** |
| **watch** | 訂閱一個 key 或前綴，從某個 revision 開始串流所有變更（不會漏，除非那段歷史被 compaction 掉） |
| **txn** | `If(條件).Then(操作).Else(操作)` 的原子交易，條件可比 value、version、create/mod revision |

用 Docker 本機玩一下：

```bash
docker run -d --name etcd -p 2379:2379 quay.io/coreos/etcd:v3.5.17 \
  etcd --advertise-client-urls http://0.0.0.0:2379 --listen-client-urls http://0.0.0.0:2379

docker exec etcd etcdctl put /config/feature-x on        # OK
docker exec etcd etcdctl get /config/feature-x -w json   # 看得到 create_revision / mod_revision
docker exec etcd etcdctl watch --prefix /config/          # 另開一個終端機監看

docker exec etcd etcdctl lease grant 10                   # lease 694d... granted with TTL(10s)
docker exec etcd etcdctl put /services/api/10.0.0.5 up --lease=694d...
# 10 秒後沒人 keepalive，這個 key 就自己消失 → 服務發現的「自動下線」
```

## 4. ZooKeeper 的資料模型

ZooKeeper（ZK）比 etcd 早，Hadoop、HBase、舊版 Kafka 都靠它。共識協定是 **ZAB**（ZooKeeper Atomic Broadcast），概念和 Raft 很像：一個 leader、過半提交、epoch（≈ term）＋ 計數器組成的 **zxid**（≈ revision）。

| 概念 | 說明 |
|---|---|
| **znode** | 真正的樹狀路徑 `/app/locks/job`，每個節點都能存資料也能有子節點 |
| **session** | 客戶端連上後有一個 session，靠心跳維持；逾時就過期 |
| **ephemeral znode** | 綁在 session 上，**session 過期就自動刪除**（≈ etcd 的 lease） |
| **sequential znode** | 建立時自動在名字後面加遞增編號，例如 `lock-0000000042` |
| **watch** | 傳統上是**一次性**觸發：通知一次就失效，要重新註冊（3.6 起有 persistent watch） |
| 讀取 | **任何一台都可以直接回答讀取**，可能讀到稍舊的資料；要最新就先呼叫 `sync()` 再讀 |

## 5. 兩者對照

| | etcd | ZooKeeper |
|---|---|---|
| 共識 | Raft | ZAB |
| 語言／介面 | Go，gRPC + HTTP/JSON gateway | Java，自訂 TCP 協定 |
| 資料模型 | 扁平有序 key + MVCC 歷史 | 樹狀 znode，只有最新版 |
| 「活著才存在」 | lease（可多個 key 共用一個） | ephemeral znode（綁 session） |
| watch | 串流、可從舊 revision 重播 | 一次性（3.6 起可持久） |
| 預設讀一致性 | **線性一致**（走 ReadIndex，第 43 堂） | 單台本地讀，**可能讀到舊值** |
| 代表用戶 | Kubernetes、CoreDNS、Cilium、Patroni | Hadoop、HBase、Solr、舊版 Kafka |

> Kafka 自己也從 ZK 搬走了：KRaft 模式在 3.3 版可上生產，4.0 版完全移除 ZooKeeper。新系統選協調服務，etcd 通常是預設答案。

## 6. 實務模式一：分散式鎖（以及為什麼一定要 fencing token）

etcd 官方 `concurrency` 套件的鎖做法：

1. 每個候選人建一個 lease，在 `/locks/invoice/` 前綴下放一個綁 lease 的 key。
2. **create_revision 最小的人拿到鎖**。
3. 其他人只 watch「排在自己前面那一個」key 被刪除，避免一刪就驚醒所有人（**羊群效應 herd effect**）。
4. 持鎖者當機 → lease 到期 → key 被刪 → 下一位自動接手。

```mermaid
sequenceDiagram
    participant A as 副本 A
    participant B as 副本 B
    participant E as etcd 叢集
    participant S as 儲存 (S3/DB)
    A->>E: 建 lease(TTL 10s)，put /locks/invoice/A (rev 101)
    B->>E: 建 lease(TTL 10s)，put /locks/invoice/B (rev 102)
    E-->>A: 你是最小 rev → 拿到鎖，token=101
    B->>E: watch /locks/invoice/A 的刪除
    A->>S: 寫入，附 token=101
    Note over A: GC 停頓 / 網路斷 15 秒，lease 過期
    E-->>B: A 的 key 被刪 → B 拿到鎖，token=102
    B->>S: 寫入，附 token=102（S 記住最大 token=102）
    A->>S: 醒來繼續寫，附 token=101
    S-->>A: 拒絕：101 < 102
```

Go 寫法大概是這樣：

```go
cli, _ := clientv3.New(clientv3.Config{Endpoints: []string{"etcd-0:2379", "etcd-1:2379", "etcd-2:2379"}})
sess, _ := concurrency.NewSession(cli, concurrency.WithTTL(10)) // 背景自動 KeepAlive
defer sess.Close()

m := concurrency.NewMutex(sess, "/locks/invoice")
if err := m.Lock(ctx); err != nil { return err }
defer m.Unlock(context.Background())

token := m.Header().Revision // 拿鎖時的 revision，全域遞增，可當 fencing token
return writeInvoices(ctx, token) // 下游要檢查 token 不可倒退

// 持鎖期間要監看 sess.Done()：一旦關閉代表 lease 沒了，必須立刻停手
```

**重點**：鎖服務只能保證「同一時刻 etcd 認為只有一個持有者」，**不能保證持有者自己知道它已經失去鎖**（GC 停頓、程序被凍結、網路斷）。所以真正安全的做法是**下游資源檢查 fencing token**（全域遞增的 revision／zxid 天生適合）。這是第 37 堂「程序停頓」故障模型的直接應用。

ZooKeeper 版本的經典食譜一模一樣，只是換成 **ephemeral + sequential znode**：建 `/locks/job/lock-` 拿到 `lock-0000000007`，看自己是不是最小編號；不是的話只 watch 前一號。

## 7. 實務模式二：選主、服務發現、設定中心

- **選主**：其實就是「拿到鎖的人當 leader」。etcd 有 `concurrency.NewElection`（`Campaign` / `Observe`）。Patroni 用 etcd 幫 PostgreSQL 選主庫（第 34 堂的自動故障切換）。
- **服務發現**：每個實例用 lease 註冊 `/services/payment/<ip:port>`，客戶端 watch 前綴更新連線清單；實例當掉，lease 一過期就自動從清單消失。gRPC 的 etcd resolver 就是這樣做（連結第 22 堂）。
- **設定中心／功能開關**：設定寫在 etcd，所有服務 watch，改一次全部熱更新，不用重新部署。

## 8. Kubernetes 怎麼用 etcd

- 每個物件（Pod、Deployment、Secret…）都是 etcd 裡的一個 key，例如 `/registry/pods/default/web-7d9f`。**只有 kube-apiserver 直接連 etcd**，其他元件都透過 API server。
- 物件的 `metadata.resourceVersion` 就是 etcd 的 **mod_revision**。`kubectl apply` 的衝突偵測（"the object has been modified"）就是 etcd txn 的「若 mod_revision 還是 X 才寫入」——**樂觀並行控制**，跟第 31 堂 MVCC 同一個思路。
- `kubectl get pods -w` 和所有 controller 的 informer，底層都是 etcd 的 **watch 從某個 revision 開始串流**。
- controller-manager、scheduler 的選主用 `coordination.k8s.io` 的 **Lease 物件**（也存在 etcd 裡），持有者定期續約。

## 9. 運維：你真的會踩到的坑

| 問題 | 原因 | 怎麼辦 |
|---|---|---|
| `mvcc: database space exceeded`，叢集變唯讀 | MVCC 歷史累積，超過 `--quota-backend-bytes`（預設 2 GB，建議上限 8 GB） | **compact** 清舊版本 → **defrag** 把檔案縮回來 → `etcdctl alarm disarm`；設定 `--auto-compaction-retention` |
| 寫入延遲高、頻繁換 leader | 磁碟 fsync 慢或網路 RTT 高（第 43 堂那兩段延遲） | 用 SSD、獨立磁碟；看 `wal_fsync_duration` 與 `peer_round_trip_time` 指標；跨區時調大 heartbeat / election timeout |
| watch 收到 compacted 錯誤 | 客戶端斷線太久，要從已被 compaction 的 revision 重播 | 重新 list 全量再從新 revision watch（K8s informer 的 relist 就是這個） |
| 把大東西塞進去 | 單一請求上限約 1.5 MB，整個 DB 應保持很小 | 大檔放物件儲存，etcd 只放指標 |
| 備份 | — | 定期 `etcdctl snapshot save`；還原要整個叢集一起還原 |
| 叢集大小 | 第 42 堂：偶數台沒好處 | 3 台（容忍 1）或 5 台（容忍 2），分散在不同 AZ；ZK 可以加不投票的 observer 擴充讀取 |

> defrag 會短暫卡住那台成員，要**一台一台輪流做**，不要同時對整個叢集下手。

## 10. 連結你的工作

- **Go**：`go.etcd.io/etcd/client/v3` 加 `concurrency` 套件就有鎖和選主；第 43 堂提到的 `go.etcd.io/raft` 是更底層的演算法庫，一般應用用不到。
- **C#**：NuGet 有 `dotnet-etcd`（gRPC 客戶端，支援 lease/watch/txn），ZooKeeper 有 `ZooKeeperNetEx`。在 .NET 的 `BackgroundService` 裡用鎖保護排程工作，觀念跟上面的 Go 範例一樣。
- **雲端**：AWS、Azure、GCP 的託管 Kubernetes（EKS、AKS、GKE）把 etcd 藏起來替你管；自建 kubeadm 叢集則要自己做 etcd 備份。不想維護協調服務時，DynamoDB 條件寫入、Azure Blob lease、Postgres advisory lock 也能做簡單的鎖，但同樣**要 fencing token**。
- **你的接案專案**：多副本部署的排程任務（例如批次上傳 MyInvois 發票）最怕重複送出；用鎖保證單一執行者，再用**冪等鍵**讓下游即使重送也不會重複開票——兩層保護。

## 11. 常見誤解

| 誤解 | 正確理解 |
|---|---|
| 「拿到分散式鎖就絕對安全」 | 持有者可能停頓後不知道鎖已過期，**下游要檢查 fencing token** |
| 「etcd 可以當一般資料庫」 | 它很小、每次寫入都要過半 fsync，只放協調用的元資料 |
| 「刪掉 key 資料庫就會變小」 | MVCC 留著歷史，要 compact + defrag 才會縮 |
| 「ZooKeeper 讀到的一定是最新值」 | 本地讀可能落後，需要時先 `sync()` |
| 「ZK watch 註冊一次就一直有效」 | 傳統 watch 是一次性的，觸發後要重新註冊（3.6 起可用 persistent watch） |
| 「叢集越大越可靠」 | 寫入要過半，台數越多越慢；3 或 5 台就夠 |

## 12. 一句話總結

**etcd／ZooKeeper 把 Raft／ZAB 包成一棵強一致的小鍵值樹，用「租約／臨時節點 + watch + 全域遞增版本號 + 條件交易」拼出鎖、選主、服務發現與設定中心；用的時候記得：只放元資料、鎖要配 fencing token、MVCC 要定期 compact 和 defrag。**

## 13. 小測驗

1. 你的 3 個 Go 副本用 etcd 鎖（lease TTL 10 秒）保護「每晚把發票檔寫到 S3 的同一個路徑」。副本 A 拿到鎖後遇到 15 秒的 GC 停頓。請描述會發生什麼錯誤，並說明怎麼用 fencing token 修正（token 從哪裡來、誰負責檢查）。
2. 監控告警：etcd 回報 `mvcc: database space exceeded`，Kubernetes 不能建立新 Pod。同事說：「我刪掉一堆舊的 ConfigMap 了，應該就好了吧？」為什麼不會好？請列出正確的處理步驟，以及怎麼預防再發生。
3. 在 ZooKeeper 上，100 個客戶端搶同一把鎖，天真的做法是大家都 watch 同一個 `/lock` 節點，誰建成功誰拿鎖。這有什麼效能問題？請用 ephemeral + sequential znode 描述更好的做法，並說明持鎖者當機時鎖怎麼被釋放。

<details><summary>參考答案</summary>

1. **會發生什麼**：A 停頓期間 lease 沒續約，10 秒後過期，A 的鎖 key 被刪，B 拿到鎖開始寫 S3。A 15 秒後醒來，**不知道自己已失去鎖**，繼續把它寫到一半的內容寫進同一個路徑 → 兩個副本交錯覆蓋，發票檔內容錯亂或被舊資料蓋掉。**修正**：拿鎖時取得全域遞增的 **fencing token**（例如 `m.Header().Revision` 或鎖 key 的 create_revision），每次寫入都附上；**由下游儲存檢查**：記住看過的最大 token，比它小的寫入一律拒絕。S3 本身不會檢查 token，所以要改成寫入帶條件的儲存（例如資料庫的 `UPDATE ... WHERE token < $new`、或把 token 放進物件路徑／條件寫入），或在寫入前再用 etcd txn 確認鎖 key 仍存在且 revision 相同（只能縮小窗口，不能完全消除）。此外程式要監看 `sess.Done()`，一旦關閉立刻停手。
2. **為什麼不會好**：etcd 是 MVCC，刪除只是寫入一筆新的「刪除版本」，舊版本仍留在歷史裡；而且 bbolt 檔案釋放的頁只標記為可重用，檔案大小不會縮。超過 quota 後 etcd 會觸發 **NOSPACE alarm**，叢集只接受讀取和刪除，就算空間降下來 alarm 也不會自己解除。**步驟**：(1) 用 `etcdctl endpoint status` 取得目前 revision；(2) `etcdctl compact <rev>` 清掉舊版本；(3) **一台一台**執行 `etcdctl defrag` 把檔案縮回來；(4) `etcdctl alarm disarm` 解除告警；(5) 確認 Kubernetes 恢復寫入。**預防**：設定 `--auto-compaction-retention`（kube-apiserver 預設也會定期 compact）、定期 defrag、監控 DB 大小並設告警、必要時調高 `--quota-backend-bytes`（不超過約 8 GB），並找出是誰在大量寫入（例如頻繁更新的 Event 或大型 CRD）。
3. **問題**：100 個客戶端都 watch 同一個 `/lock`，每次鎖被釋放，ZooKeeper 要**同時通知 100 個人**，100 個人同時衝去建節點，只有 1 個成功，其餘 99 個再重新註冊 watch——這是**羊群效應（herd effect）**，造成 ZK 和網路的尖峰負載，鎖越熱越嚴重。**更好的做法**：每個客戶端在 `/locks/job/` 下建立 **ephemeral + sequential** 節點（得到 `lock-0000000042` 這樣的名字），列出所有子節點：**自己是最小編號就拿到鎖**；否則**只 watch 編號比自己小的前一個節點**。前一個節點消失時只通知一個人，他再檢查自己是不是最小。這樣每次釋放只喚醒一個客戶端，而且天然公平（先來先得）。**持鎖者當機**：它的 session 停止心跳，逾時後 session 過期，**ephemeral 節點自動被刪除**，下一號收到 watch 通知接手。sequential 編號（或 zxid）也可以當 fencing token。

</details>
