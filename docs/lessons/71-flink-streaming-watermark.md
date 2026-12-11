# 第 71 堂：串流處理 Flink 與 watermark

> 位置：**進階主題第二組的第五堂**，接在第 56～57 堂（MapReduce、Spark 批次運算）和第 59 堂（Kafka）後面，也會用到第 16 堂（TCP 流量控制）、第 25 堂（LSM-Tree）、第 36 堂（2PC）和第 39 堂（邏輯時鐘）。這堂回答一個問題：**資料永遠不會「全部到齊」、還會亂序和遲到的時候，要怎麼算出正確的「每 5 分鐘營業額」？**

## 0. 先公布第 70 堂測驗答案（完整版在第 70 堂頁面的「參考答案」）

1. **(a)** 每天資料量約 **100 GB**（很小），但 NameNode 每天多約 **30 GB** 記憶體（1 億 × 300 bytes），一個月就要將近 900 GB heap。**(b)** NameNode 記憶體、GC 和請求量都撐不住，運算會開出 1 億個小任務。改法：先進 Kafka，再定期批次寫成大的 Parquet/ORC 檔，舊的小檔定期合併；要逐筆查詢就改用 HBase 或時序資料庫。
2. **(a)** Record append 是 at-least-once：部分副本寫失敗時 client 會重試，成功的副本上就會出現兩份；client 逾時重送也會重複。**(b)** 每筆事件帶唯一 ID 和 checksum，checksum 不對就跳過；開發票要冪等，例如對訂單 ID 設 unique constraint，並把「記錄已處理」和「開發票」放在同一個資料庫交易裡。
3. **(a)** 一台 master 撐不住整個叢集的資料流量；master 只回答「資料在哪裡」，資料由幾千台 chunkserver 分攤。**(b)** chunk 數變 64 倍，master 的記憶體和請求量都暴增，lease、心跳、重新複製的成本也變高；好處是熱點比較分散、平行度更細、空間浪費更少。GFS 的工作負載以大檔、順序讀為主，所以選了大 chunk。

## 1. 從批次到串流：資料「沒有結尾」

第 56～57 堂的 MapReduce、Spark 處理的是**有界資料（bounded）**：昨天的日誌就是那麼多，讀完、算完、輸出結果。

串流處理面對的是**無界資料（unbounded）**：Kafka topic 裡的訂單事件會一直進來，永遠沒有「最後一筆」。所以你沒辦法「等全部到齊再算」，只能：

- 把無限的資料流切成**視窗（window）**，例如每 5 分鐘一段；
- 決定**什麼時候**可以宣布「這 5 分鐘的結果算好了」。

第二點就是這堂的主角：**watermark**。

一個你熟悉的對照：用 Go 寫一個 consumer，從 Kafka 讀訂單、把金額加進 `map[string]float64`、每 5 分鐘印一次。這樣寫在 demo 能跑，但上線後會遇到三個問題：

1. 用 `time.Now()` 分桶，手機離線 10 分鐘後補送的訂單會被算到錯的時段；
2. 程式重啟後 map 不見了，計數歸零或重複算；
3. 流量太大時一台機器撐不住，要怎麼分給 10 台算？

Flink 這類串流引擎就是把這三件事（**時間語意、狀態與容錯、分散式平行**）做成框架。

## 2. 兩種時間：事件時間 vs 處理時間

| | 事件時間（event time） | 處理時間（processing time） |
|---|---|---|
| 意思 | 事件**真正發生**的時間，寫在事件裡 | 機器**處理到**這筆事件的時間（`time.Now()`） |
| 例子 | 顧客 10:03:12 按下付款 | Flink 在 10:07:40 才讀到這筆 |
| 優點 | 結果正確、可重算（重跑歷史資料結果一樣） | 簡單、延遲最低、不用等 |
| 缺點 | 必須處理**亂序與遲到** | 結果取決於「什麼時候跑」，重跑結果會不一樣 |

為什麼事件會亂序？

- 手機在電梯、地下停車場沒有訊號，事件晚幾分鐘才送出；
- Kafka 有多個 partition，各 partition 的消費進度不同；
- 上游服務重試、網路延遲不一。

這和第 37、39 堂講的一樣：**分散式系統沒有全域時鐘，「到達順序」不等於「發生順序」**。

## 3. 視窗：把無限切成有限

~~~mermaid
flowchart LR
  subgraph T[滾動視窗 Tumbling 5 分鐘]
    T1[10:00-10:05] --> T2[10:05-10:10] --> T3[10:10-10:15]
  end
  subgraph S[滑動視窗 Sliding 長 10 分鐘 每 5 分鐘一個]
    S1[10:00-10:10] --> S2[10:05-10:15] --> S3[10:10-10:20]
  end
  subgraph G[會話視窗 Session 閒置 30 分鐘就切]
    G1[使用者 A 第一段操作] --> G2[超過 30 分鐘沒動作] --> G3[第二段操作]
  end
~~~

- **滾動視窗**：不重疊，每筆事件只屬於一個視窗。例：每 5 分鐘營業額。
- **滑動視窗**：會重疊，一筆事件屬於多個視窗。例：「最近 10 分鐘」的錯誤率，每 5 分鐘更新一次。
- **會話視窗**：沒有固定長度，閒置超過一段時間就切。例：網站一次瀏覽行為、App 一次使用。

## 4. Watermark：「時間已經走到這裡了」的宣告

問題：10:00～10:05 的視窗，什麼時候可以輸出結果？

- 等到處理時間 10:05？那 10:04:58 發生、10:05:30 才到的事件就漏了。
- 永遠等下去？那就永遠不會有結果。

**Watermark 是一個插在資料流裡的特殊記號，意思是：「事件時間 ≤ W 的資料，我認為已經全部到了。」** 當 watermark 超過視窗的結束時間，這個視窗就可以觸發計算、輸出結果。

最常用的策略叫 **bounded out-of-orderness（有上限的亂序）**：

> watermark = 目前看過的最大事件時間 − 允許的亂序時間

在 Flink 裡寫成：

~~~java
WatermarkStrategy
    .<Order>forBoundedOutOfOrderness(Duration.ofSeconds(5))
    .withTimestampAssigner((order, ts) -> order.paidAtMillis);
~~~

（實作上 Flink 還會再減 1 毫秒，細節不影響理解。）

### 一個完整的時間線例子

允許亂序 5 秒，視窗是 10:00:00～10:00:10（以下省略「10:00:」，只寫秒數）。

| 到達順序 | 事件時間 | 看過的最大事件時間 | Watermark | 發生什麼 |
|---|---|---|---|---|
| 1 | 03 | 03 | -02（尚未有效） | 放進 [00,10) 視窗 |
| 2 | 08 | 08 | 03 | 放進 [00,10) |
| 3 | 06 | 08 | 03 | **亂序但沒關係**，照樣放進 [00,10) |
| 4 | 12 | 12 | 07 | 放進 [10,20)，[00,10) 還在等 |
| 5 | 09 | 12 | 07 | 晚到 4 秒，仍在容忍範圍內，放進 [00,10) |
| 6 | 16 | 16 | **11** | watermark 超過 10 → **[00,10) 觸發，輸出 03+08+06+09** |
| 7 | 07 | 16 | 11 | **遲到資料**：[00,10) 已經輸出了 |

重點：

- 允許亂序越長 → 結果越完整，但**延遲越高**（每個視窗都要多等）。
- 允許亂序越短 → 延遲低，但**遲到資料越多**。
- 這是一個**完整性 vs 延遲**的取捨，沒有標準答案，要看業務。

### 多個 partition 時：取最小值

一個運算子可能同時讀 Kafka 的 4 個 partition。它的 watermark 是**所有輸入 watermark 的最小值**，因為只要有一個 partition 還在 10:00:03，就不能宣布 10:00:10 以前的資料都到了。

~~~mermaid
flowchart LR
  P0[partition 0 watermark 10:00:20] --> W[視窗運算子 watermark = 最小值 10:00:03]
  P1[partition 1 watermark 10:00:18] --> W
  P2[partition 2 watermark 10:00:03] --> W
~~~

這帶來一個經典事故：**某個 partition 沒有新資料（閒置），它的 watermark 就不會前進，整個作業的視窗都卡住不輸出。** 解法是 `withIdleness(Duration.ofMinutes(1))`：一段時間沒資料的來源先不列入最小值計算。

## 5. 遲到資料怎麼辦？

watermark 之後才到的資料（上表第 7 筆），Flink 有三種處理：

1. **直接丟掉**（預設）。
2. **allowedLateness**：視窗觸發後狀態先保留一段時間（例如 1 分鐘），期間遲到資料進來就**再觸發一次**、輸出更新後的結果。下游要能處理「同一個視窗的結果被更新」，例如資料庫用 upsert。
3. **side output**：把遲到資料導到另一條流，寫進 Kafka 或資料表，之後再補算或對帳。

實務上常是 **2 + 3**：短時間內的遲到資料就更新結果，更晚的就存起來做每日對帳。

## 6. Flink 的架構

~~~mermaid
flowchart TB
  JM[JobManager 排程與 checkpoint 協調] --> TM1
  JM --> TM2
  subgraph TM1[TaskManager 1]
    A1[Source 讀 Kafka p0 p1] --> B1[keyBy 商店 ID]
  end
  subgraph TM2[TaskManager 2]
    A2[Source 讀 Kafka p2 p3] --> B2[keyBy 商店 ID]
  end
  B1 --> W1[視窗加總 商店 A-M]
  B1 --> W2[視窗加總 商店 N-Z]
  B2 --> W1
  B2 --> W2
  W1 --> K[Sink 寫回 Kafka 或資料庫]
  W2 --> K
~~~

- **JobManager**：類似第 68 堂 Kubernetes 的控制平面，負責把作業拆成任務、分配到 TaskManager、協調 checkpoint。
- **TaskManager**：真正跑運算的 worker，每台有幾個 **slot**（類似執行緒池的工作槽）。
- **keyBy**：依 key（例如商店 ID）做雜湊分區，同一家店的事件一定送到同一個平行實例。這就是 MapReduce 的 shuffle（第 56 堂），只是**一直在跑、不會結束**。
- 在 Kubernetes 上部署時，常用 Flink Kubernetes Operator，JobManager 和 TaskManager 都是 Pod。

## 7. 狀態：串流程式的「記憶」

視窗加總需要記住「商店 A 在 10:00～10:05 目前累計多少錢」，這叫**狀態（state）**。Flink 的狀態依 key 分開存（keyed state），和 keyBy 分區一致，所以不需要鎖（同一個 key 只會在一個執行緒被處理）。

狀態存在哪裡？

- **HashMap state backend**：存在 JVM heap，快，但受記憶體限制。
- **RocksDB state backend**：存在本機磁碟上的 RocksDB，也就是第 25 堂的 **LSM-Tree**，可以存遠大於記憶體的狀態（幾百 GB 也可以），代價是每次存取要序列化。

## 8. Exactly-once：checkpoint barrier

機器掛掉、程式重啟後，狀態不能歸零，也不能重複計算。Flink 的做法是定期做 **checkpoint**，演算法源自 **Chandy-Lamport 分散式快照**：

1. JobManager 叫所有 Source 在資料流中插入一個 **barrier**（編號 n），並記下自己目前讀到的 Kafka offset。
2. barrier 跟著資料往下游流。運算子收到 barrier 時，把自己的狀態快照存到持久儲存（S3、HDFS，第 64、70 堂），再把 barrier 往下傳。
3. 運算子有多個輸入時，要等**所有輸入的 barrier n 都到了**才做快照（叫 **alignment**，對齊），確保快照只包含 barrier 之前的資料。
4. 所有運算子都完成 → checkpoint n 成功。

~~~mermaid
sequenceDiagram
  participant JM as JobManager
  participant S as Source(Kafka offset)
  participant W as 視窗運算子
  participant K as Sink
  JM->>S: 開始 checkpoint 42
  S->>S: 記下 offset=1050
  S->>W: 資料... barrier 42 ...資料
  W->>W: 快照狀態到 S3
  W->>K: barrier 42
  K->>K: 預提交 Kafka 交易
  K-->>JM: 完成
  JM->>K: checkpoint 42 成功，正式提交交易
~~~

故障時：所有運算子**回到上一個成功的 checkpoint 狀態**，Source 從記錄的 offset 重讀。狀態和讀取位置是同一個時間點的快照，所以**對 Flink 內部的狀態來說，每筆事件剛好算一次**。

但**對外部系統**呢？如果 Sink 已經把結果寫進資料庫，重跑後會再寫一次。兩種解法：

- **冪等寫入**：用 upsert，同一個「商店 + 視窗」寫兩次結果一樣（第 70 堂測驗 2 的思路）。
- **兩階段提交 Sink**：寫 Kafka 時用 Kafka 交易，checkpoint 時先「預提交」，JobManager 確認 checkpoint 全部成功後才「正式提交」。這就是第 36 堂的 **2PC**，JobManager 當協調者。下游 consumer 要設 `isolation.level=read_committed`，才不會讀到未提交的資料。

代價：Kafka Sink 的結果要等 checkpoint 完成才看得到，checkpoint 間隔 1 分鐘，端到端延遲就至少 1 分鐘左右。

補充：barrier 對齊時，快的輸入要等慢的輸入，在**背壓**嚴重時 checkpoint 會變很慢，所以 Flink 1.11 起提供 **unaligned checkpoint**：不等對齊，把「還在路上的資料」也一起存進快照。

## 9. 背壓（backpressure）

Sink 寫資料庫變慢時怎麼辦？Flink 運算子之間用有限的網路緩衝區傳資料，下游緩衝區滿了，上游就送不出去，只好變慢，一路往回傳到 Source，Source 就少讀 Kafka。

這就是第 16 堂 **TCP 流量控制**（接收視窗）的同一個想法，也像 Go 裡的 **buffered channel**：channel 滿了，送的 goroutine 就被阻塞。好處是不會 OOM；代價是 Kafka 的 consumer lag 會上升，所以監控 lag 和背壓指標很重要。

## 10. 連結到你的實務

- **什麼時候用 Flink？** 即時風控、即時儀表板、IoT 告警、CDC（Debezium 把資料庫變更送進 Kafka，Flink 即時同步到搜尋或數倉）。
- **什麼時候不用？** 每小時算一次報表就夠的話，用批次（排程 SQL、Spark）簡單得多。串流系統的維運成本（狀態、checkpoint、升級、重放）很高。
- **輕量替代方案**：Kafka Streams（Java 函式庫，不用另外架叢集）、ksqlDB、RisingWave / Materialize（用 SQL 寫串流）。雲端代管：AWS Managed Service for Apache Flink、Confluent Cloud for Flink。
- **用 Go / C# 自己寫的時候**，至少照抄 Flink 的三個原則：用**事件時間**分桶、設**允許亂序的等待時間**、**狀態和 Kafka offset 一起存**（同一個資料庫交易裡更新累計值和 offset），或者讓寫入冪等。
- 在 ERP 或電商場景，「即時」營業額通常只是給人看的估計值，**正式數字仍以每日批次對帳為準**。這種「串流求快、批次求準」的組合叫 Lambda 架構；全部用串流、需要時重放 Kafka 重算，叫 Kappa 架構。

## 11. 一句話總結

- 串流處理面對**無界、亂序、會遲到**的資料，用**視窗**把無限切成有限。
- 正確性要用**事件時間**；**watermark = 看過的最大事件時間 − 允許亂序**，超過視窗結尾就觸發計算，多輸入時取最小值，閒置來源要設 idleness。
- 遲到資料可以丟掉、用 allowedLateness 更新結果，或用 side output 另外存。
- **Checkpoint barrier**（Chandy-Lamport）讓狀態和 Kafka offset 一起快照，對內 exactly-once；對外要靠**冪等寫入**或 **2PC Sink**。
- 背壓就是流量控制：下游慢，上游跟著慢。

下一堂（第 72 堂）：**PostgreSQL 內部實作導讀**，把第三部分學過的頁、B+Tree、WAL、buffer pool、MVCC 在一個真實資料庫裡串起來：heap tuple、xmin/xmax、VACUUM、shared buffers 和 EXPLAIN。這也是進階主題第二組的最後一堂。

## 小測驗

1. 允許亂序設為 10 秒，使用 10:00:00～10:01:00 的滾動視窗。事件依序到達，事件時間分別是：10:00:50、10:01:05、10:00:58、10:01:12、10:00:55。(a) 每筆到達後的 watermark 是多少？(b) 這個視窗什麼時候觸發？觸發時包含哪幾筆？哪一筆是遲到資料？

2. 你的 Flink 作業讀一個有 8 個 partition 的 Kafka topic，凌晨開始，**所有**視窗都停止輸出結果，但 consumer lag 很低、作業沒有報錯。最可能的原因是什麼？怎麼修？

3. 你用 Flink 計算每家店每 5 分鐘的營業額，結果寫進 PostgreSQL。Flink 開了 exactly-once checkpoint，但某次 TaskManager 掛掉重啟後，對帳時發現某些視窗的營業額被**加了兩次**。(a) 為什麼 Flink 的 exactly-once 沒有保護到你？(b) 給出兩種修法。

<details><summary>參考答案</summary>

1. **(a)** watermark = 看過的最大事件時間 − 10 秒：第 1 筆 10:00:50 → **10:00:40**；第 2 筆 10:01:05 → **10:00:55**；第 3 筆 10:00:58（最大仍是 10:01:05）→ **10:00:55**；第 4 筆 10:01:12 → **10:01:02**；第 5 筆 10:00:55 → 仍是 **10:01:02**。**(b)** 第 4 筆到達後 watermark 到 10:01:02，超過視窗結尾 10:01:00，視窗觸發，包含 **10:00:50 和 10:00:58** 兩筆（10:01:05、10:01:12 屬於下一個視窗）。第 5 筆 10:00:55 在觸發之後才到，是**遲到資料**：預設會被丟掉，除非設了 allowedLateness（會再觸發一次、輸出更新後的結果）或 side output（導到另一條流再補算）。

2. 最可能是**某個 partition 閒置**：凌晨流量低，8 個 partition 中有一個（或 Source 的某個平行實例分到的 partition）沒有新資料，它的 watermark 停住；下游運算子的 watermark 取所有輸入的**最小值**，於是整個作業的 watermark 不前進，視窗永遠不觸發。lag 很低是因為資料都讀進來了，只是卡在視窗狀態裡等 watermark。修法：在 WatermarkStrategy 加 `withIdleness(Duration.ofMinutes(1))`，讓閒置來源暫時不列入最小值計算；也要檢查 Source 的平行度不要大於 partition 數（多出來的實例沒有 partition，也會閒置）；並為「watermark 落後處理時間多久」設監控告警。

3. **(a)** Flink 的 exactly-once 是**對它內部的狀態**：故障時狀態回到上一個 checkpoint，Source 從那時的 offset 重讀。但上一個 checkpoint 之後、故障之前，Sink 已經把一些結果寫進 PostgreSQL，重啟後這段資料被重新計算、**再寫一次**。如果 SQL 是 `UPDATE ... SET amount = amount + ?` 這種累加寫法，就會加兩次。外部系統不在 Flink 的快照裡。**(b)** 修法一：**冪等寫入**，以（商店 ID、視窗開始時間）當主鍵，用 `INSERT ... ON CONFLICT (store_id, window_start) DO UPDATE SET amount = EXCLUDED.amount`，寫的是整個視窗的**最終值**而不是增量，寫幾次結果都一樣。修法二：**交易型 Sink（兩階段提交）**，在 checkpoint 時預提交、checkpoint 成功後才正式提交（例如先寫 Kafka 交易，下游用 read_committed 讀，再寫進資料庫；或用 Flink 的 JDBC exactly-once sink，靠資料庫的 XA 交易）。代價是結果要等 checkpoint 完成才看得到，延遲變高。實務上第一種比較簡單、最常用。

</details>
