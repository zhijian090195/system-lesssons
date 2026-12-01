# 第 37 堂：分散式系統基本問題：時鐘、故障模型

> **位置**：進入第四部分「共識層」的第一堂。前面我們學了單機作業系統、網路怎麼傳封包、資料庫怎麼複寫與分片，上一堂的 2PC 卡在「協調者當機怎麼辦」。要解決它，得先承認分散式系統的兩個殘酷事實：**沒有共同的時間**，以及**你分不清對方是掛了還是慢了**。這堂把這兩件事講透，後面的 CAP、邏輯時鐘、FLP、Paxos、Raft 都建立在它上面。

## 0. 先公布第 36 堂測驗答案

1. **B 不能自己 commit，也不能自己 abort**：它回了 YES 就失去單方面決定權，不知道協調者的決定，只能處於 in-doubt 狀態等待，而且**一直持有鎖**，其他要動那些列的交易全部卡住（2PC 的阻塞問題）。B 可以去問 A（cooperative termination）：A 已 commit，B 就能放心 commit；但若 A 也不知道，還是只能等。**協調者重啟後**讀自己的日誌，看到 COMMIT 決定，就重送 COMMIT 給還沒 ACK 的參與者（要冪等），收齊後寫 END 記錄。
2. **先 SaveChanges 再 Publish**：存檔後程式當機或 RabbitMQ 連不上，訊息就丟了。**先 Publish 再 SaveChanges**：訊息送出後存檔失敗，下游處理了一筆根本不存在的訂單，更糟。兩者都是雙寫問題。**設計**：Transactional Outbox——同一個 `SaveChanges()` 寫 `Orders` 和 `OutboxMessages`，背景 `BackgroundService`（或 Debezium CDC）把 outbox 送到 RabbitMQ 再標記已送；at-least-once，消費端用 message id 去重。MassTransit、NServiceBus、CAP 都有內建 outbox。
3. **補償順序**（反向）：③ 失敗本身不用補償 → 補償 ② **退款** → 補償 ① **取消訂單**（標記 CANCELLED、保留紀錄）。違反的是 **I（隔離性）**：Saga 每步獨立 commit，中間狀態別人看得到。**緩解**：語意鎖（訂單維持 PENDING、UI 顯示處理中）；把易失敗且不可補償的步驟往前；改用 TCC 先預授權凍結款項，開票成功才請款；補償要可重試、冪等，並有逾時告警。

## 1. 為什麼分散式這麼難？一句話

單機程式：函式要嘛回傳、要嘛丟例外、要嘛整台當掉（大家一起死）。
分散式程式：你送出一個請求，可能出現**第四種結果——什麼都沒回來**。而你**無法分辨**是：

- 請求在路上丟了
- 對方收到了但正在 GC / 很忙
- 對方處理完了，但回覆在路上丟了
- 對方真的當機了

這叫**部分失效（partial failure）**：系統一部分壞了、一部分正常，而且壞的那部分不會通知你。你唯一的工具是**逾時（timeout）**，但逾時只告訴你「我等得不耐煩了」，不告訴你對方發生什麼事。

```mermaid
sequenceDiagram
    participant C as 客戶端 (Go)
    participant S as 付款服務
    C->>S: POST /charge 100 元
    Note over S: 扣款成功
    S--xC: 200 OK（封包丟了）
    Note over C: 3 秒逾時…要重試嗎？
    C->>S: POST /charge 100 元（重試）
    Note over S: 又扣一次！
```

這就是為什麼你在 C# 用 Polly、在 Go 寫 retry 時，**一定要配冪等鍵（Idempotency-Key）**：重試是逾時的唯一出路，而重試只有在操作冪等時才安全。

## 2. 網路模型：同步、非同步、部分同步

理論上把網路假設分成三種：

| 模型 | 假設 | 現實 |
|---|---|---|
| **同步（synchronous）** | 訊息延遲、處理時間、時鐘誤差都有已知上限 | 幾乎不存在（除了專用硬體、航太） |
| **非同步（asynchronous）** | 沒有任何時間上限，訊息可以延遲任意久 | 最悲觀，也最安全，但很多問題在此不可解（第 40 堂 FLP） |
| **部分同步（partially synchronous）** | 大部分時間有上限，偶爾會失控一段時間 | **最接近真實**：平常延遲 1ms，偶爾 GC 停 2 秒、交換器塞車 |

Paxos、Raft 都是設計在部分同步模型下：**安全性（不會出錯）不依賴時間**，只有**活性（最終會有進展）依賴時間**。記住這個區分，後面每一堂都會用到。

## 3. 故障模型：節點會怎麼壞？

由輕到重：

1. **Crash-stop（當機即停）**：節點掛了就永遠不回來。最簡單，理論常用。
2. **Crash-recovery（當機可恢復）**：掛了之後可能重啟，**記憶體內容消失、硬碟上的保留**。這是真實世界——Docker 容器被 OOM kill 後 restart policy 拉起來就是這種。所以 Raft 要求 term、votedFor、log **先寫入硬碟（fsync）才能回覆**，否則重啟後會「忘記自己投過票」。
3. **遺漏故障（omission）**：節點活著但偶爾丟訊息（網卡壞、佇列滿）。
4. **拜占庭故障（Byzantine）**：節點會**說謊**、送矛盾訊息、被駭。需要 3f+1 台才能容忍 f 個壞人（第 45 堂 PBFT、第 46 堂區塊鏈）。

在公司內部機房、雲端 VPC 裡，我們通常假設 **crash-recovery、非拜占庭**：機器會掛會重啟，但不會惡意騙人。區塊鏈則必須假設拜占庭。

### 網路分割（network partition）

另一種常見故障：機器都活著，但**彼此連不到**。例如 AWS 某個 AZ 之間的連線斷了，A 區的節點看 B 區「全掛了」，B 區看 A 區也一樣。雙方都以為自己是倖存者，各自選出 leader 就會**腦裂（split brain）**——兩個主庫同時接寫入。這是下一堂 CAP 的主角。

## 4. 故障偵測：逾時要設多長？

- 設太短：GC 停頓、網路抖一下就判定對方死亡 → 誤判 → 不必要的 failover，甚至腦裂。
- 設太長：真的掛了也要很久才發現 → 服務中斷變長。

實務做法：

- **心跳 + 逾時**：Kubernetes 的 liveness probe（`periodSeconds`、`failureThreshold`）、Raft 的 election timeout（150–300ms 隨機）。
- **Phi accrual 偵測器**（Cassandra、Akka 用）：不是二元的「生/死」，而是根據歷史心跳間隔算出「對方已死的懷疑程度 φ」，超過門檻才行動，能自動適應網路抖動。

> 實務教訓：一台 .NET 服務 Full GC 停了 5 秒，k8s 判定它死掉、重啟它；它的 Redis 分散式鎖到期被別人拿走；它醒來後**還以為自己持有鎖**繼續寫——資料就壞了。這就是下一節「時鐘」要解決的問題。

## 5. 時鐘：沒有「共同的現在」

### 5.1 兩種時鐘

每台機器有兩種時鐘，用途完全不同：

| | **牆上時鐘（time-of-day / wall clock）** | **單調時鐘（monotonic clock）** |
|---|---|---|
| 意義 | 現在是幾年幾月幾點 | 從某個任意起點開始經過多久 |
| 會跳嗎 | **會**：NTP 校時可能往前或**往後**跳、閏秒 | 只會往前走 |
| 能跨機比較嗎 | 勉強（有誤差） | **不能**，每台起點不同 |
| 用途 | 顯示時間、記錄日誌 | **量測經過時間、逾時** |
| C# | `DateTime.UtcNow` | `Stopwatch`、`Environment.TickCount64` |
| Go | `time.Now()` 的牆上部分 | `time.Since(start)`（Go 1.9 起 `time.Time` 內含單調讀值，自動使用） |
| Linux | `CLOCK_REALTIME` | `CLOCK_MONOTONIC` |

```csharp
// ❌ 錯：NTP 往回調 2 秒，elapsed 變成負數，逾時邏輯整個亂掉
var start = DateTime.UtcNow;
DoWork();
var elapsed = DateTime.UtcNow - start;

// ✅ 對：量經過時間用單調時鐘
var sw = Stopwatch.StartNew();
DoWork();
var elapsed2 = sw.Elapsed;
```

Go 很貼心：`start := time.Now(); ...; time.Since(start)` 自動用單調部分。但如果你把 `time.Time` 序列化成 JSON 傳到另一台機器，單調部分就消失了——**單調時鐘永遠不能跨機器**。

### 5.2 時鐘會飄、會跳

- 石英振盪器每天會飄移，Google 假設約 **200 ppm**，即每 30 秒誤差 6ms、一天約 17 秒。
- NTP 同步一般只能做到幾毫秒到幾十毫秒的精度；網路擁塞時更差。
- VM 被暫停（live migration）、容器被 cgroup 限流、行程被 swap 出去，對該行程來說時間「突然跳了一大段」。

### 5.3 用時間戳排序事件的陷阱：Last Write Wins

```mermaid
sequenceDiagram
    participant A as 節點 A（時鐘快 5ms）
    participant B as 節點 B（時鐘準）
    participant R as 副本
    A->>R: set x=1  @ts=105
    Note over B: B 讀到 x=1 之後才寫
    B->>R: set x=2  @ts=102
    Note over R: LWW：ts 105 > 102<br/>保留 x=1，B 的寫入被默默丟掉！
```

B 明明是在 A **之後**（因果上）寫入的，但因為 A 時鐘快，A 的時間戳比較大，B 的新值被丟了，**沒有任何錯誤訊息**。Cassandra、DynamoDB 的 LWW 衝突解決都有這個風險。解法是第 39 堂的 **邏輯時鐘（Lamport clock / vector clock）**：不比「幾點」，只比「誰先發生（happened-before）」。

### 5.4 Google Spanner 的解法：承認誤差

Spanner 的 TrueTime API 不回傳一個時間點，而是回傳一個**區間** `[earliest, latest]`，靠 GPS 和原子鐘把區間壓到約 1–7ms。交易 commit 時刻意**等待區間寬度（commit wait）**，確保之後的任何交易時間戳一定更大。這是「花錢買硬體 + 等一下」換取全球一致的排序。CockroachDB 沒有原子鐘，改用 HLC（混合邏輯時鐘）加上最大時鐘誤差設定（預設 500ms），超過就讓節點自殺。

## 6. 行程暫停：最容易被忽略的故障

任何一行程式碼之間，你的行程都可能被暫停任意久：

- .NET / Go / Java 的 **GC stop-the-world**
- VM 被 hypervisor 暫停、live migration
- 筆電闔上（睡眠）
- Linux 把記憶體 swap 出去、或 cgroup CPU 限流（Docker `--cpus=0.5` 被 throttle）
- 同步磁碟 I/O 卡住

```go
// 看起來很安全的租約（lease）程式
for {
    if lease.ExpiresAt.After(time.Now().Add(1 * time.Second)) {
        // ← 若在這裡被 GC 暫停 15 秒，租約早就過期、被別人拿走了
        process(request)
    }
}
```

### 解法：Fencing token（隔離令牌）

```mermaid
sequenceDiagram
    participant C1 as 客戶端 1
    participant L as 鎖服務 (etcd/ZK)
    participant C2 as 客戶端 2
    participant S as 儲存
    C1->>L: 取鎖
    L-->>C1: OK, token=33
    Note over C1: GC 暫停…租約過期
    C2->>L: 取鎖
    L-->>C2: OK, token=34
    C2->>S: 寫入 (token=34) ✅
    Note over C1: 醒來，以為還有鎖
    C1->>S: 寫入 (token=33)
    S-->>C1: 拒絕！33 < 34 ❌
```

鎖服務每次發鎖給一個**單調遞增的號碼**，儲存端記住看過的最大號碼，拒絕更小的。重點是：**檢查放在資源端，而不是信任客戶端自己判斷**。etcd 的 revision、ZooKeeper 的 zxid 都能當 fencing token；單純的 Redis `SET NX PX` 鎖沒有這個機制，所以不適合用在正確性攸關的地方。

## 7. 把這堂串起來

```mermaid
flowchart LR
    A[部分失效<br/>分不清死還是慢] --> B[只能靠逾時]
    B --> C[逾時會誤判]
    C --> D[需要多數決<br/>quorum 決定真相]
    E[時鐘不可靠] --> F[不能用時間戳排序]
    F --> G[邏輯時鐘 第39堂]
    H[行程會被暫停] --> I[租約要配 fencing token]
    D --> J[共識演算法<br/>Paxos / Raft 第41-43堂]
    G --> J
    I --> J
```

**真相由多數決定**：一個節點不能憑自己的判斷宣稱「我是 leader」或「那台死了」，必須得到多數節點（quorum）同意。這是共識演算法的核心思想，也是解決 2PC 協調者單點問題的方向。

## 8. 一句話總結

**分散式系統裡，訊息會丟會延遲、節點會當會暫停、時鐘會飄會跳，而且你無法區分「死了」和「慢了」；所以不能信任單一節點的判斷和牆上時鐘，要用單調時鐘量逾時、用冪等讓重試安全、用 fencing token 保護租約、用多數決決定真相。**

## 9. 小測驗

1. 你的 Go 服務用 `resp, err := client.Do(req)` 呼叫庫存服務扣庫存，3 秒後得到 `context deadline exceeded`。你能確定庫存「沒有被扣」嗎？列出至少三種可能狀況，並說明要怎麼設計才能安全重試。
2. 同事用 C# 寫了一段「每 30 秒續約一次分散式鎖」的程式，判斷逾時用 `DateTime.Now - lastRenew > TimeSpan.FromSeconds(30)`。指出其中至少兩個問題（提示：時鐘種類、行程暫停），並說明怎麼改。
3. 一個 3 節點的叢集分布在 AWS 的 3 個 AZ。AZ-a 和其他兩個 AZ 的網路斷了，但 AZ-a 的節點本身還活著、原本是 leader。如果每個節點都「只要連不到其他人就自己當 leader」，會發生什麼？用這堂的概念說明正確的做法應該是什麼。

<details><summary>參考答案</summary>

1. **不能確定**。可能狀況：(a) 請求在網路上丟了，庫存服務根本沒收到 → 沒扣；(b) 庫存服務收到、正在處理（慢查詢、GC、鎖等待），之後才扣 → 會扣；(c) 已扣完，但回應在路上丟了或回得太慢 → 已扣；(d) 庫存服務當機，可能在 commit 前或後。逾時只代表「我等不下去了」。**安全重試的設計**：客戶端為每次業務操作產生一個**冪等鍵**（例如 orderId 或 UUID），放在 header；庫存服務在同一筆本地交易裡記錄「這個鍵已處理過」及結果（唯一索引），重複的請求直接回傳上次結果；客戶端用指數退避 + jitter 重試，並設上限；若最終仍不確定，可提供查詢 API 對帳。
2. **問題 1：時鐘種類錯**。`DateTime.Now` 是牆上時鐘（還是本地時區，會遇到日光節約時間），NTP 往回調時差值會變小甚至負數，往前跳又會誤判逾時；量經過時間應該用單調時鐘 `Stopwatch` / `Environment.TickCount64`。**問題 2：行程暫停**。GC、VM 暫停、容器 CPU 被 throttle 都可能讓程式在「檢查完還有鎖」和「實際寫入」之間停很久，租約早就過期、被別人拿走，自己卻不知道。**問題 3**：續約間隔等於租約長度，一點延遲就過期，應該在租約的 1/3 左右就續約。**改法**：用 `Stopwatch` 量時間、提前續約；更重要的是改用能發 **fencing token** 的鎖服務（etcd lease + revision、ZooKeeper zxid），寫入資源時帶上 token，由資源端拒絕舊 token，而不是靠客戶端自己判斷鎖還在不在。
3. **會腦裂**：AZ-a 的舊 leader 連不到別人，仍自認是 leader 繼續接寫入；AZ-b、AZ-c 的兩個節點也連不到 AZ-a，各自（或其中一個）宣稱自己是 leader，可能出現兩到三個 leader 同時接寫入，網路恢復後資料互相衝突、遺失。根本原因是部分失效下「連不到」不等於「對方死了」，單一節點不能憑自己的判斷決定真相。**正確做法**：用**多數決（quorum）**——3 個節點要 2 票才能當 leader、寫入要多數確認才算 commit。AZ-a 只有 1 個節點，拿不到多數，必須**退位、停止接受寫入**；AZ-b + AZ-c 有 2 個節點，可以選出新 leader 繼續服務。再加上 term/epoch 編號（類似 fencing token），舊 leader 回來後看到更大的 term 就知道自己過時了。這正是 Raft 的做法（第 42–43 堂）。

</details>
