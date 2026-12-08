# 第 59 堂：訊息佇列：Kafka

> 位置：**第五部分：平行運算**的倒數第二堂。上一堂的 MPI 訊息是即時、點對點、送完就沒了；這堂的 Kafka 把訊息變成一份**持久化、可重播的分散式日誌**，讓生產者和消費者在時間和速度上完全解耦。它把前面好幾部分的東西串在一起：第 6 堂（page cache）、第 26 堂（WAL）、第 34 堂（複寫）、第 35 堂（分片）、第 38 堂（CAP）、第 43 堂（Raft）和第 50 堂（工作分配）。

## 0. 先公布第 58 堂測驗答案

1. **原因是 eager 和 rendezvous 協定的差別**。小訊息走 eager 協定，MPI 直接把資料推到對方的內部緩衝區，`MPI_Send` 馬上返回，所以兩邊都能走到 `MPI_Recv`。大訊息改走 rendezvous，`MPI_Send` 要等對方呼叫 `MPI_Recv` 準備好緩衝區才會傳；兩邊都卡在 Send，互相等對方 Recv，形成**循環等待**的死結（第 9 堂）。這種 bug 很陰險，因為換一套 MPI 實作、改一下 eager 門檻，行為就會不同；依 MPI 標準，這段程式本來就是**不安全的**。**改法**：(a) **依 rank 排序**：偶數 rank 先 Send 再 Recv，奇數 rank 先 Recv 再 Send，打破循環；(b) 用 **`MPI_Sendrecv`**，一次呼叫同時送和收，由實作保證不會死結；(c) 用 **`MPI_Isend` + `MPI_Irecv` + `MPI_Waitall`**，兩個操作都先發出去再一起等，還能在等待時做計算；(d) 這種「兩兩交換」若是全體都要做，可以考慮直接用集體操作（例如 `MPI_Alltoall`）。

2. **(a)** 參數伺服器要收 63 張 GPU 各 1 GB，共 **約 63 GB**，加總後再送回 63 GB，全部經過**同一張網路卡**。就算 400 Gbps（約 50 GB/s）、收送雙向同時進行，每一步也要 1.3 秒左右，而且 GPU 數量越多越慢。**(b)** Ring allreduce 每張 GPU 送 2 × (N-1)/N × S = 2 × 63/64 × 1 GB ≈ **1.97 GB**，大約 2 GB，而且 64 條鏈路同時在傳，負擔平均分散，**和 GPU 數量幾乎無關**。**(c)** Ring 要走 **2 × (N-1) = 126 步**，每一步不管資料多少都有固定的啟動延遲（幾微秒）。大訊息時延遲占比很小，頻寬才是瓶頸，ring 最好；小訊息（例如幾 KB）時傳輸本身幾乎不花時間，126 次延遲反而是大頭，tree 演算法只要約 2 × log₂64 = 12 步，快得多。實際上 NCCL 和 MPI 實作會依訊息大小和拓撲自動挑演算法，這是「頻寬最佳」和「延遲最佳」的經典取捨。另一個實務技巧是把很多小梯度**合併成大 bucket** 再 allreduce（PyTorch DDP 的 bucket 就是做這件事）。

3. **(a)** 5 年 ≈ 5 × 365 × 24 = 43,800 小時。1,024 個節點獨立故障，整體 MTBF ≈ 43,800 ÷ 1,024 ≈ **43 小時**，也就是不到兩天。3 天 = 72 小時，預期故障約 72 ÷ 43 ≈ **1.7 次**。沒有 checkpoint 的話，這個 job 幾乎不可能一次跑完。**(b)** C = 10 分鐘 ≈ 0.167 小時，間隔 ≈ √(2 × 0.167 × 43) ≈ √14.3 ≈ **3.8 小時**，大約每 3～4 小時存一次。每次故障平均損失約半個間隔（約 2 小時）加上重啟時間，checkpoint 本身的開銷約 10 分鐘 ÷ 3.8 小時 ≈ 4%。**(c)** 因為 MPI 程式的 rank 之間**每一步都緊密耦合**：第 t 步的每個 rank 都依賴鄰居在第 t-1 步的結果，壞掉一個 rank，要重算它就需要所有相關鄰居的歷史狀態，依賴關係會一路擴散到幾乎全體。Spark 的 lineage 之所以可行，是因為 partition 之間依賴很少、每個 task 是沒有副作用的純函式。HPC 刻意選擇不付「記錄血統、可重算」的成本，讓正常路徑跑到最快，故障路徑用 checkpoint 承擔；這和 MapReduce 把中間結果寫本機硬碟是同一種取捨：**優化常見情況，讓罕見情況付出代價**。MPI-4 和 ULFM 等研究也在嘗試讓 MPI 能在 rank 故障後繼續執行，但目前主流仍是 checkpoint / restart。

## 1. 為什麼需要訊息佇列

想像你的 ERP：一張銷售單成立後，要扣庫存、寄 email、送 MyInvois 電子發票、更新報表。如果訂單 API 用同步呼叫一個一個做：

- 任何一個下游慢或掛了，下單就跟著慢或失敗（耦合）。
- 雙 11 流量暴增，下游一起被打爆（沒有緩衝）。
- 想新增一個「推薦系統也要知道訂單」，就得改訂單服務的程式碼。

訊息佇列的解法是：**訂單服務只負責把「訂單已建立」這件事寫下來**，其他服務自己來讀。這帶來三個好處：**解耦**（生產者不知道誰在消費）、**削峰**（流量先堆在佇列裡，消費者照自己的速度消化）、**非同步**（下單 API 立刻回應）。

## 2. Kafka 和傳統佇列的根本差別

| | RabbitMQ / SQS（傳統佇列） | Kafka（分散式日誌） |
|---|---|---|
| 訊息被消費後 | ack 後就刪除 | **不刪**，依保留期限（例如 7 天）或大小才清 |
| 誰記得讀到哪 | broker 追蹤每則訊息狀態 | **消費者自己記 offset**（一個整數） |
| 多個系統讀同一份資料 | 要 fan-out 成多個佇列 | 每個 consumer group 各讀各的，互不影響 |
| 重播歷史 | 做不到 | 把 offset 往回調就好 |
| 順序 | 單一佇列有序，多消費者時難保證 | **每個 partition 內嚴格有序** |

一句話：**傳統佇列是「待辦清單」，Kafka 是「只能追加的帳本」**。這和第 26 堂的 WAL 是同一個點子：資料庫內部用日誌當真相來源，Kafka 把這份日誌拿出來，變成整個公司共用的基礎設施。

## 3. 核心概念：topic、partition、offset

~~~mermaid
flowchart LR
  P1[訂單服務 Producer] -->|key=客戶A| T0
  P1 -->|key=客戶B| T1
  subgraph Topic: orders
    T0["Partition 0: 0 1 2 3 4 ..."]
    T1["Partition 1: 0 1 2 3 ..."]
    T2["Partition 2: 0 1 2 ..."]
  end
  T0 --> C1[庫存服務 consumer 1]
  T1 --> C2[庫存服務 consumer 2]
  T2 --> C2
  T0 --> E1[發票服務 consumer]
  T1 --> E1
  T2 --> E1
~~~

- **Topic**：一類事件，例如 `orders`。
- **Partition**：topic 被切成多個分區，每個分區是一個**只追加的檔案**，分散在不同 broker 上（就是第 35 堂的分片）。
- **Offset**：訊息在分區內的序號，從 0 開始遞增，永不重複。
- **Key**：生產者決定訊息去哪個分區，預設是 `hash(key) % 分區數`。**同一個 key 一定進同一個分區，所以同一個客戶的事件保持先後順序**；不同分區之間沒有全域順序。

**為什麼要切分區？** 因為一個分區只能被同一個 consumer group 裡的**一個**消費者讀。分區數就是你的**最大平行度**。這和第 50 堂的工作分配很像，只是 Kafka 的「工作單位」是一整個分區，不是單一訊息。

## 4. 為什麼 Kafka 這麼快

Kafka 單一叢集每秒處理數百萬則訊息很常見，秘訣全是你學過的作業系統知識：

1. **循序寫入**：只往檔尾追加，沒有隨機寫。硬碟和 SSD 的循序寫入都比隨機寫快很多（第 23、25 堂）。
2. **依賴 page cache**：Kafka 自己幾乎不做快取，直接靠作業系統的 page cache（第 6 堂）。剛寫入的資料多半還在記憶體裡，消費者讀最新資料時常常完全不碰磁碟。
3. **Zero-copy**：送資料給消費者時用 `sendfile` 系統呼叫，資料從 page cache 直接送到網卡，不經過使用者態的緩衝區（第 3 堂）。
4. **批次與壓縮**：生產者把多則訊息打包成一批（`linger.ms`、`batch.size`），整批壓縮（lz4、zstd）再送，攤平網路往返與系統呼叫的成本。
5. **Broker 很「笨」**：不追蹤每則訊息有沒有被讀，只記檔案和 offset，消費者自己拉（pull）。

## 5. 複寫：leader、follower、ISR

每個分區有 **replication factor**（通常 3）份副本，其中一個是 **leader**，負責所有讀寫；其他是 **follower**，不斷向 leader 拉資料（第 34 堂的主從複寫）。

**ISR（In-Sync Replicas）** 是「跟得上 leader 的副本集合」。follower 落後太久（`replica.lag.time.max.ms`）就被踢出 ISR。

生產者用 `acks` 決定要多可靠：

| 設定 | 意思 | 風險 |
|---|---|---|
| `acks=0` | 送出就算，不等回應 | 可能直接遺失 |
| `acks=1` | leader 寫入就回應 | leader 在 follower 複製前掛掉就遺失 |
| `acks=all` | ISR 全部寫入才回應 | 最安全，延遲稍高 |

搭配 `min.insync.replicas=2`：ISR 少於 2 個時，寫入直接失敗。這就是第 38 堂 CAP 的取捨：**寧可拒絕寫入（放棄可用性），也不接受可能遺失的寫入**。

**High watermark**：消費者只能讀到「ISR 全部都有」的 offset 為止，避免讀到之後可能被回滾的資料。

**有趣的對照**：Raft（第 43 堂）要容忍 f 台故障需要 2f+1 台，因為它靠多數決。Kafka 的 ISR 模式只要 f+1 份副本就能容忍 f 台故障，因為「誰在 ISR 裡」這個決定交給另一個共識系統管。以前那個系統是 ZooKeeper（第 44 堂），現在是 Kafka 內建、以 Raft 為基礎的 **KRaft** 控制器；Kafka 4.0 已經完全移除 ZooKeeper。也就是說：**資料面用便宜的 ISR，控制面用嚴格的 Raft**。

## 6. Consumer group 與 rebalance

同一個 `group.id` 的消費者組成一個 group，Kafka 把分區平均分給他們：

- 6 個分區、3 個消費者：每人 2 個。
- 6 個分區、6 個消費者：每人 1 個。
- 6 個分區、8 個消費者：**有 2 個閒著**。

消費者加入、離開或太久沒呼叫 `poll()`（超過 `max.poll.interval.ms`）時，會觸發 **rebalance** 重新分配。舊版的 rebalance 會讓整個 group 暫停（stop-the-world）；新版的 cooperative / incremental 協定只搬動需要移動的分區，影響小很多。常見事故是：處理一批訊息太久 → 被判定死亡 → rebalance → 另一個消費者重讀同一批 → 又太久 → 一直 rebalance。

**Offset commit**：消費者處理完後，把「我讀到第幾則」寫進一個內部 topic `__consumer_offsets`。什麼時候 commit 決定了語意：

- **先 commit 再處理**：處理到一半掛了，訊息就跳過 → **at-most-once**。
- **先處理再 commit**：處理完、commit 前掛了，重啟後會再處理一次 → **at-least-once**（最常見）。
- **Exactly-once**：Kafka 提供**冪等生產者**（producer id + 序號，broker 會丟掉重送的重複訊息）和**交易**（讀 → 處理 → 寫回 Kafka，連同 offset 一起原子提交）。但要注意，這只在「Kafka 進、Kafka 出」時成立。只要你的處理會寫外部資料庫或呼叫外部 API，就得自己做**冪等**。

## 7. 保留與 log compaction

- **依時間或大小保留**：`retention.ms=604800000`（7 天），舊的 segment 檔整個刪掉，成本很低。
- **Log compaction**：每個 key 只保留**最新的一筆**。適合「狀態」類資料，例如每個客戶最新的地址。新的消費者從頭讀一遍，就能重建完整的最新狀態，像一張可重播的資料表。

這就是 **event sourcing** 和 **CDC（Change Data Capture）** 的基礎：例如 Debezium 讀 PostgreSQL 的 WAL，把每一筆異動送進 Kafka，下游的搜尋索引、快取、資料倉儲都從這裡同步。

## 8. 一個小例子：Go 的生產者與消費者

~~~go
// 生產者：同一個客戶的訂單用相同 key，保證順序
w := &kafka.Writer{
    Addr:         kafka.TCP("localhost:9092"),
    Topic:        "orders",
    Balancer:     &kafka.Hash{},
    RequiredAcks: kafka.RequireAll, // acks=all
}
w.WriteMessages(ctx, kafka.Message{
    Key:   []byte("customer-42"),
    Value: []byte(`{"orderId":"SO-1001","total":250}`),
})

// 消費者：先處理、再 commit（at-least-once）
r := kafka.NewReader(kafka.ReaderConfig{
    Brokers: []string{"localhost:9092"},
    GroupID: "invoice-service",
    Topic:   "orders",
})
for {
    m, err := r.FetchMessage(ctx)
    if err != nil { break }
    if err := submitInvoice(m); err != nil { continue } // 失敗就不 commit，之後會重來
    r.CommitMessages(ctx, m)
}
~~~

（這裡用 `segmentio/kafka-go` 示意；Go 另有 `franz-go`、`confluent-kafka-go`。C# 主流是 `Confluent.Kafka`，API 結構幾乎一樣：`ProduceAsync`、`Consume`、`Commit`。）

## 9. 連結你的工作

- **Docker 本機開發**：官方映像 `apache/kafka` 預設就是 KRaft 單節點模式，一個容器就能跑，不用再額外開 ZooKeeper。
- **雲端**：AWS 有 **MSK**（含 Serverless），Azure 的 **Event Hubs** 提供 Kafka 相容的端點，也有 **Confluent Cloud**。若只需要簡單的工作佇列，SQS 或 Azure Service Bus 往往更省事；需要多個系統重播同一份事件流時，Kafka 才真正值回票價。
- **ERP 的 Outbox 模式**：最常見的坑是「寫資料庫成功、送 Kafka 失敗」，兩邊不一致（第 36 堂的分散式交易問題）。解法是在**同一個資料庫交易**裡，把訂單和一筆 outbox 事件一起寫入，再由背景程式（或 Debezium CDC）把 outbox 送到 Kafka。這樣就不需要 2PC。
- **MyInvois 串接**：送電子發票的消費者一定是 at-least-once，所以要用發票編號或 UUID 當**冪等鍵**，避免同一張發票被重複提交。
- **分區數要一開始就想好**：之後再加分區，`hash(key) % N` 的結果會改變，同一個 key 的新舊訊息會落在不同分區，順序可能亂掉。

## 10. 一句話總結

**Kafka 是一份被分區、被複寫的只追加日誌：key 決定分區、分區內有序、分區數就是平行度；它靠循序寫入、page cache 和 zero-copy 換來極高吞吐，靠 ISR + acks=all 換來可靠性，靠 KRaft（Raft）管理叢集；消費者自己記 offset，所以可以重播，但也因此要自己面對 at-least-once 帶來的重複處理。**

下一堂是最後一堂：**實戰：設計一個分散式任務系統（總複習）**。我們會把作業系統、網路、資料庫、共識和平行運算這五層全部用上，從零設計一個像 Celery 或 Temporal 的系統。

## 11. 小測驗

1. `orders` topic 有 6 個分區，你為了加速把 `invoice-service` 消費者從 3 個擴到 8 個。(a) 吞吐量會變成原本的幾倍？為什麼？(b) 同一個客戶的訂單必須依序處理，key 應該怎麼選？(c) 後來你把分區從 6 個加到 12 個，可能會出什麼問題？
2. 某個 topic 的 replication factor 是 3。(a) 生產者用 `acks=1`，leader 回應成功後馬上當機，這則訊息可能遺失嗎？請描述過程。(b) 改用 `acks=all` 加上 `min.insync.replicas=2`，三台 broker 掛了兩台時，生產者會遇到什麼？這是 CAP 中的哪種選擇？
3. 發票消費者的流程是：讀訊息 → 呼叫 MyInvois API 提交發票 → commit offset。某天消費者在 API 成功之後、commit 之前被 Kubernetes 重啟。(a) 會發生什麼事？(b) 打開 Kafka 的 exactly-once（冪等生產者 + 交易）能解決嗎？為什麼？(c) 你會怎麼設計，讓重複的訊息不會造成重複的發票？

<details><summary>參考答案</summary>

1. **(a)** **最多只有 2 倍**（從 3 個消費者各讀 2 個分區，變成 6 個消費者各讀 1 個分區），而且**有 2 個消費者完全閒著**。在同一個 consumer group 裡，一個分區同時只能分給一個消費者，所以**分區數就是平行度的上限**。要再快，得增加分區數，或在單一消費者內用 worker pool 平行處理（但要自己顧好同一個 key 的順序）。**(b)** 用**客戶 ID** 當 key。同一個 key 一定落在同一個分區，分區內嚴格有序，所以同一位客戶的訂單會依序處理；不同客戶之間則可以平行。注意不要用「訂單編號」當 key，那樣同一位客戶的訂單會散到不同分區，順序就無法保證。**(c)** 分區對應是 `hash(key) % N`，N 從 6 變 12 後，**同一個客戶的新訂單可能落到另一個分區**，舊訂單還在原本的分區沒處理完，新分區的消費者可能先處理到新訂單，**順序就亂了**。而且 Kafka 不會搬移舊資料，log compaction 的「每個 key 最新一筆」也會跨分區失準。做法：一開始就預留足夠分區（例如 12 或 24），或在擴分區時先暫停生產者、等消費者把舊分區讀完再恢復。

2. **(a)** **會遺失**。`acks=1` 只要 leader 寫進自己的日誌就回應。如果 follower 還沒來得及拉取這則訊息，leader 就當機，控制器會從 ISR 中選出新 leader，而新 leader 根本沒有這則訊息。舊 leader 恢復後成為 follower，會把自己日誌中超出新 leader 的部分**截斷**，訊息就永遠消失了，但生產者早就收到「成功」。**(b)** 只剩一台 broker 時，ISR 只有 1 個，小於 `min.insync.replicas=2`，生產者會收到 **`NotEnoughReplicas`** 錯誤，寫入被拒絕（讀取仍可從剩下的 leader 進行）。這是 **CP 的選擇**：在分區或故障時犧牲可用性，換取「回應成功的資料一定不會丟」。另外，預設 `unclean.leader.election.enable=false`，也就是不允許落後的、不在 ISR 裡的副本當 leader，同樣是選一致性而不是可用性。

3. **(a)** 重啟後，消費者從**上次 commit 的 offset** 繼續讀，所以會**再讀到同一則訊息、再提交一次發票**，造成重複發票。這就是 at-least-once 的代價。**(b)** **不能**。Kafka 的 exactly-once 只保證「從 Kafka 讀、寫回 Kafka、commit offset」這三件事在**同一個 Kafka 交易**裡原子完成。呼叫 MyInvois 是**外部副作用**，Kafka 無法把它納入交易，也無法回滾一個已經送出的 HTTP 請求。**(c)** 讓處理變成**冪等**：(1) 每張發票有穩定的唯一 ID（例如訂單編號或事件 UUID），送出前先查本地資料庫是否已提交過；(2) 在資料庫建**唯一索引**，在同一個交易裡寫入「已提交發票」紀錄（也可以把 Kafka offset 一起存進這個資料庫，重啟時從資料庫讀 offset）；(3) 若外部 API 本身支援冪等鍵或可以依編號查詢狀態，重試前先查詢。這樣「至少一次投遞 + 冪等處理」= **效果上的恰好一次**，這也是業界最常見的做法。

</details>
