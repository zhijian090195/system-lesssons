# 第 43 堂：Raft 日誌複寫與安全性（Log Replication & Safety）

> **位置**：第四部分「共識層」的第七堂。上一堂 Raft 選出了「每個 term 只有一個」的 leader；這堂講 leader 選出來之後真正的工作：**把客戶端的命令寫成日誌、複寫到過半節點、再安全地提交**，以及 Raft 怎麼保證「已提交的資料永遠不會被改寫」。這就是 etcd 每一次 `kubectl apply` 背後在做的事。

## 0. 先公布第 42 堂測驗答案

1. **S2 成為 term 7 的 leader**：S2 拿到 S1、S3 加自己共 3 票，5 台過半是 3，**S2 當選**；S4 只有自己加 S5 共 2 票，落選。S2 立刻發心跳，S4 看到 term 7 的 leader 就退回 follower。**若 `votedFor` 沒持久化**：S1 重開後忘了自己在 term 7 投過 S2，S4 重送 RequestVote 時 S1 又投給 S4，S4 也湊到 3 票 → **同一個 term 出現兩個 leader**，破壞 Election Safety。
2. **沒有 PreVote**：S3 被隔離時每次逾時都把 term +1，恢復時帶著超大 term 發 RequestVote，leader 看到更大 term **被迫降級**；S3 日誌落後拿不到票，叢集要再選一次才恢復。這段時間沒有 leader，**Kubernetes API 的寫入會卡住或逾時**。**PreVote**：先問「你們會投我嗎？」，另兩台還收得到 leader 心跳就回答「不會」，S3 不加 term，恢復後安靜當 follower 追日誌。
3. **問題一**：4 台的過半是 3，跟 3 台一樣只容忍 1 台故障，卻多一台要複寫（延遲更高）。**問題二**：2 台放同一個 AZ，那個 AZ 一掛就剩 2/4，失去過半。**更好**：3 台分散 3 個 AZ；要更高容錯就 5 台分散 3 個 AZ（2+2+1）。

## 1. 一句話先講結論

**Leader 把每個命令附上 (term, index) 追加到自己的日誌，用 AppendEntries 推給 follower；某筆日誌被過半節點存下（且屬於當前 term）就算「已提交」，可以套用到狀態機並回覆客戶端。** 安全性靠兩條規則撐住：**一致性檢查**（每次附帶前一筆的 term/index）和**選舉限制**（日誌不夠新的人當不了 leader）。

## 2. 日誌長什麼樣子

每個節點都有一份日誌，每格（entry）有三個欄位：

| index | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| term | 1 | 1 | 2 | 3 | 3 |
| 命令 | x=1 | y=2 | x=5 | del y | z=9 |

- **index**：位置，從 1 開始遞增。
- **term**：這筆是哪一任 leader 寫的。
- **命令**：要套用到狀態機的操作（etcd 裡就是 put/delete 某個 key）。

另外每個節點維護兩個游標：
- **commitIndex**：已知被提交的最大 index。
- **lastApplied**：已經套用到狀態機的最大 index（永遠 ≤ commitIndex）。

Leader 對每個 follower 再多記兩個值：
- **nextIndex[i]**：下一筆要送給 follower i 的 index（樂觀猜測，起始為 leader 最後一筆 + 1）。
- **matchIndex[i]**：確定 follower i 已經跟我一致的最大 index（起始為 0）。

> 類比 Go：這就像一個 append-only 的 `[]Entry` 加上兩個 int 游標；狀態機是一個 `map[string]string`，只有「commitIndex 推進」才會把 entry 套進 map。

## 3. 一次寫入的完整旅程

```mermaid
sequenceDiagram
    participant C as Client (kubectl)
    participant L as Leader S1
    participant F2 as Follower S2
    participant F3 as Follower S3
    C->>L: put /pods/web
    L->>L: 追加到日誌 index=8, term=3 (fsync)
    par 平行複寫
        L->>F2: AppendEntries(prevIndex=7, prevTerm=3, entries=[8])
        L->>F3: AppendEntries(prevIndex=7, prevTerm=3, entries=[8])
    end
    F2->>F2: 檢查 7 號 term=3 ✓，寫入並 fsync
    F2-->>L: success, matchIndex=8
    Note over L: S1 + S2 = 2/3 過半 → commitIndex=8
    L->>L: 套用到狀態機
    L-->>C: OK
    F3-->>L: success（晚到也沒關係）
    L->>F2: 下一次心跳帶 leaderCommit=8
    F2->>F2: 套用 index 8
```

重點：
1. **leader 只追加、從不刪改自己的日誌**（Leader Append-Only）。
2. **過半寫入磁碟就提交**，不必等最慢的節點，所以一台慢機器不會拖慢整個叢集（這就是 etcd 寫入延遲 ≈ leader 到「第二快」follower 的 RTT + fsync）。
3. **follower 怎麼知道可以套用？** leader 在下一次 AppendEntries（包含心跳）帶上 `leaderCommit`，follower 把自己的 commitIndex 設為 `min(leaderCommit, 自己最後一筆 index)`。

## 4. 一致性檢查：Log Matching Property

AppendEntries 不只帶新日誌，還帶 **prevLogIndex 和 prevLogTerm**（新日誌前一筆的位置和 term）。follower 的規則很簡單：

> 如果我在 prevLogIndex 那格的 term 不是 prevLogTerm，就**拒絕**。

靠這一條檢查，Raft 保證 **Log Matching Property**：

- 兩份日誌若在某個 index 的 term 相同，那這格的命令一定相同（一個 term 只有一個 leader，它在每個 index 只寫一次）。
- 而且**這格之前的所有日誌也全部相同**（數學歸納法：每次追加都檢查過前一格）。

所以 leader 不用比對整份日誌，只要找到「最後一個一致的點」就好。

## 5. Follower 日誌不一致時怎麼修

leader 換人後，follower 的日誌可能多、可能少、可能有別任 leader 留下沒提交的垃圾：

```
index:     1  2  3  4  5  6  7
Leader:    1  1  2  3  3  3       (term 3 的新 leader)
S2:        1  1  2  3             (少了兩筆)
S3:        1  1  2  2  2  2  2    (舊 term 2 leader 留下、沒提交的日誌)
```

修法（**leader 的日誌就是真相**）：
1. leader 送 AppendEntries，prevLogIndex = nextIndex − 1。
2. follower 拒絕 → leader 把 **nextIndex[i] 減 1** 再試。
3. 一路退到一致的點（上例 S3 退到 index 3），follower **刪掉衝突那格之後的全部日誌**，換成 leader 的版本。

S3 的 index 4–7（term 2）被覆蓋掉了，這安全嗎？安全，因為它們**從來沒被提交**（沒有過半），客戶端也沒收到 OK。

> **加速優化**：一格一格退太慢。實作上 follower 拒絕時回傳「衝突的 term 和那個 term 的第一個 index」（etcd 用 `RejectHint`），leader 一次跳過整個 term。

## 6. 選舉限制：為什麼新 leader 一定有全部已提交的日誌

上一堂提過：投票時要檢查 candidate 的日誌「**至少跟我一樣新**」。比較方法：
1. 先比**最後一筆的 term**，大的比較新；
2. term 一樣，比**最後一筆的 index**，長的比較新。

為什麼這就夠？
- 已提交的日誌存在**過半**節點上。
- candidate 要贏，必須拿到**過半**選票。
- 兩個過半一定**重疊至少一台**（跟 Paxos 同一招！）。那台重疊的節點有已提交的日誌，而它只投給日誌「至少一樣新」的人 → 當選的 leader 一定也有。

這就是 **Leader Completeness Property**：已提交的日誌一定出現在之後所有 leader 的日誌裡。再加上 leader 只追加不刪改，**已提交的資料永遠不會被覆蓋**。

## 7. 最微妙的陷阱：不能用「舊 term 的日誌過半」直接提交

直覺上「過半存下 = 提交」，但對**前任 term 的日誌**這不成立。論文 Figure 8 的情境（5 台 S1–S5）：

1. term 2：S1 是 leader，index 2 寫入 (term 2)，只複寫到 S2 就當機。
2. term 3：S5 當選（S3、S4、S5 投票），在 index 2 寫入 (term 3)，只存在自己身上就當機。
3. term 4：S1 重新當選，把 index 2 (term 2) 複寫到 S3 → 現在 S1、S2、S3 **過半**都有它。
4. 如果 S1 此時就宣布 index 2 已提交，然後又當機……
5. S5 可以靠 S2、S3、S4 的票再當選（它最後一筆 term 3 > 它們的 term 2），然後**用自己的 (term 3) 覆蓋掉 index 2** → 已提交的資料被改寫了！

**Raft 的規則**：leader 只用「**當前 term 的日誌**過半」來推進 commitIndex。舊 term 的日誌只能**間接提交**：當前 term 的某筆日誌過半了，根據 Log Matching，它之前的全部日誌也一起提交。

在上例中，S1 在 term 4 必須先讓一筆 **term 4 的日誌**過半，此時 S5 就不可能再當選（它的日誌不夠新），index 2 才真正安全。

> **實務對應**：這就是為什麼新 leader 上任第一件事是**追加一筆 no-op 空日誌**。etcd、Consul 都這樣做：no-op 一過半，前任留下的所有日誌就一併提交，leader 也才知道自己的 commitIndex 是最新的（這對線性一致讀很重要）。

## 8. Raft 的五條安全保證（考試重點）

| 性質 | 意思 | 靠什麼 |
|---|---|---|
| Election Safety | 每個 term 最多一個 leader | 一人一票 + 過半（上一堂） |
| Leader Append-Only | leader 不刪改自己的日誌 | 規則本身 |
| Log Matching | 同 index 同 term → 之前全部相同 | prevLogIndex/prevLogTerm 檢查 |
| Leader Completeness | 已提交的日誌一定在之後的 leader 裡 | 選舉限制 + 只用當前 term 提交 |
| State Machine Safety | 各節點在同一 index 套用同一個命令 | 以上全部 |

## 9. 實務上還要處理的三件事

**(1) 日誌不能無限長：快照（Snapshot）**
狀態機定期存一份快照（etcd 預設每 10,000 筆，`--snapshot-count`），快照之前的日誌就可以丟掉。落後太多的 follower 收不到舊日誌了，leader 改送 **InstallSnapshot**。這跟第 26 堂的 WAL checkpoint 是同一個概念。etcd 的 `etcdctl defrag` 和 compaction 則是在清 MVCC 舊版本（第 31 堂）。

**(2) 讀取也要小心：線性一致讀**
直接讀 leader 的狀態機可能讀到舊值（它可能已經被隔離、別人已經是新 leader 了）。做法：
- **ReadIndex**：記下當前 commitIndex，發一輪心跳確認自己仍是過半認可的 leader，等狀態機套用到那個 index 再回答（etcd 預設）。
- **Lease Read**：靠時鐘租約假設自己仍是 leader，省一輪 RTT，但依賴時鐘（第 37 堂的時鐘問題又回來了）。
- Kubernetes 的 `resourceVersion=""` list 就走線性一致讀；設 `resourceVersion="0"` 則可能讀 API server 的快取，較快但可能舊。

**(3) 成員變更**
加減節點時如果直接切換設定，新舊兩組「過半」可能不重疊，出現兩個 leader。Raft 用 **joint consensus** 或「**一次只改一台**」（etcd 的 `member add` 就是一次一台，還有 learner 角色先追日誌、不投票）。

## 10. 連結你的工作

- **etcd / Kubernetes**：`etcd_disk_wal_fsync_duration_seconds` 和 `etcd_network_peer_round_trip_time_seconds` 就是第 3 節那張圖的兩段延遲；磁碟慢 → fsync 慢 → 每筆提交都慢 → API server 回應慢。這是為什麼 etcd 一定要 SSD。
- **Go 實作**：`go.etcd.io/raft` 是只有演算法、不管網路和磁碟的函式庫。你餵它 `Step(msg)`，它吐出 `Ready` 結構（要持久化的 Entries、要發的 Messages、可以套用的 CommittedEntries），**順序必須是先 fsync Entries 再發訊息**，否則會違反持久化假設。HashiCorp 的 `hashicorp/raft`（Consul、Nomad 用）則是包好網路和儲存的版本。
- **C#**：.NET 生態有 DotNext.Net.Cluster 的 Raft 實作，介面概念相同：`IAuditTrail` 就是日誌，狀態機自己實作。
- **雲端資料庫**：CockroachDB、TiKV 把資料切成很多 range/region，**每個 range 一個 Raft 群組**（Multi-Raft），把第 35 堂的分片和這堂的複寫組合在一起。
- **Kafka KRaft**：Kafka 拿掉 ZooKeeper 後，metadata 用的就是 Raft 變體，controller 的 metadata log 就是一份 Raft 日誌。

## 11. 常見誤解

| 誤解 | 正確理解 |
|---|---|
| 「寫入要等所有節點確認」 | 只要**過半**（含 leader）寫入磁碟，慢節點之後再追 |
| 「過半存下就一定已提交」 | **前任 term** 的日誌不能靠計數提交，要等當前 term 的日誌過半間接提交 |
| 「follower 的日誌不會被刪」 | 沒提交的衝突日誌會被 leader **覆蓋**，這是正常的 |
| 「讀 leader 一定是最新的」 | leader 可能已被隔離；要用 ReadIndex 或 Lease Read |
| 「快照只是備份」 | 快照讓日誌可以截斷，也用來追趕落後太多的 follower |
| 「一次換掉多台成員沒差」 | 新舊設定的過半可能不重疊，要 joint consensus 或一次一台 |

## 12. 一句話總結

**Raft 用「過半寫入才提交」加上 prevLogIndex/prevLogTerm 一致性檢查讓日誌收斂到 leader 的版本，再用「日誌不夠新選不上」和「只用當前 term 的日誌推進提交」保證已提交的資料永遠不會被覆蓋。**

## 13. 小測驗

1. 5 節點叢集，leader S1（term 5）的日誌最後一筆是 index 10。各 follower 的 matchIndex 是：S2=10、S3=9、S4=7、S5=4。leader 的 commitIndex 最大可以推到多少？如果 index 9 和 10 都是 term 5 寫的、index 8 是 term 4 寫的，答案會不會變？
2. 新 leader（term 6）的日誌是 `[1:t1, 2:t1, 3:t4, 4:t5, 5:t6]`（格式 index:term）。某 follower 的日誌是 `[1:t1, 2:t1, 3:t4, 4:t4, 5:t4, 6:t4]`。請描述 leader 用 nextIndex 回退修復這個 follower 的過程，最後 follower 的日誌長什麼樣？被刪掉的日誌有沒有可能曾經被提交？
3. 你的團隊用 `go.etcd.io/raft` 寫自己的分散式設定服務。同事為了降低延遲，在處理 `Ready` 時改成「**先送出 Messages，再背景 fsync Entries**」。請舉一個會讓已提交資料遺失的情境，並說明正確順序。

<details><summary>參考答案</summary>

1. **commitIndex = 9**。把 leader 自己（10）和 matchIndex 排序：10、10、9、7、4，過半（3 台）都有的最大 index 是第 3 大的值 **9**。index 9 是 term 5（當前 term）寫的，可以直接提交；index 10 只有 S1、S2 兩台，還不行。**若 index 9、10 是 term 5，index 8 是 term 4**：答案不變，仍是 9，而且 index 8（舊 term）會跟著 9 **間接提交**。反過來，如果 index 9 是 term 4 寫的，leader 就**不能**把 commitIndex 推到 9，要等某筆 term 5 的日誌過半（Figure 8 規則）。
2. 起始 nextIndex = 6。送 prevLogIndex=5、prevLogTerm=6 → follower 第 5 格是 t4，**拒絕**；nextIndex=5，送 prev=(4, t5) → follower 第 4 格是 t4，**拒絕**；nextIndex=4，送 prev=(3, t4) → 一致，**接受**。follower 刪掉 index 4 之後的全部（4:t4、5:t4、6:t4），換成 leader 的 4:t5、5:t6，最後是 `[1:t1, 2:t1, 3:t4, 4:t5, 5:t6]`。（用衝突 term 加速時，follower 回報「衝突 term=4、它的第一個 index=3」，leader 可以少退幾次。）**被刪的日誌不可能曾被提交**：若 index 4 的 t4 已提交，依 Leader Completeness 它一定出現在 term 6 leader 的日誌裡，但 leader 的 index 4 是 t5，所以它沒被提交過。
3. **情境**：3 節點，leader S1 先送 AppendEntries，S2 收到後也「先回覆、背景 fsync」，S1 自己也還沒 fsync。S1 把 S1+S2 算成過半，提交並回覆客戶端 OK。接著 S1、S2 同時斷電（例如同一台主機或同一個機櫃），日誌沒落盤就消失。重開後三台都沒有這筆，選出的新 leader 也沒有 → **客戶端收到 OK 的資料遺失**；更糟的是 S2 可能已經投過票卻忘了，或之後在同一 index 接受別的日誌，造成狀態機分歧。**正確順序**：處理 `Ready` 時 **先把 HardState 和 Entries 持久化（fsync）→ 再送 Messages → 再套用 CommittedEntries → 呼叫 `Advance()`**。（leader 自己的 fsync 可以跟送訊息平行（Raft 作者的博士論文有討論這個優化），但 leader 的那份要算進過半時必須已落盤；簡單起見，先 fsync 最安全。）要降延遲應該用 **批次 fsync（group commit）** 和 pipeline，而不是跳過持久化。

</details>
