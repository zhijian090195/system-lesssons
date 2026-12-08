# 第 60 堂：實戰：設計一個分散式任務系統（總複習）

> 位置：**課綱的最後一堂**，橫跨全部五層。我們從零設計一個像 Celery、Sidekiq、Temporal 或 Hangfire 那樣的「分散式任務系統」，每一個設計決定都回頭對應到前面學過的某一堂：作業系統（第 1～12 堂）、網路（第 13～22 堂）、資料庫（第 23～36 堂）、共識（第 37～48 堂）、平行運算（第 49～59 堂）。

## 0. 先公布第 59 堂測驗答案

1. **(a)** **最多只有 2 倍**（從 3 個消費者各讀 2 個分區，變成 6 個消費者各讀 1 個分區），而且**有 2 個消費者完全閒著**。在同一個 consumer group 裡，一個分區同時只能分給一個消費者，所以**分區數就是平行度的上限**。要再快，得增加分區數，或在單一消費者內用 worker pool 平行處理（但要自己顧好同一個 key 的順序）。**(b)** 用**客戶 ID** 當 key。同一個 key 一定落在同一個分區，分區內嚴格有序，所以同一位客戶的訂單會依序處理；不同客戶之間則可以平行。注意不要用「訂單編號」當 key，那樣同一位客戶的訂單會散到不同分區，順序就無法保證。**(c)** 分區對應是 `hash(key) % N`，N 從 6 變 12 後，**同一個客戶的新訂單可能落到另一個分區**，舊訂單還在原本的分區沒處理完，新分區的消費者可能先處理到新訂單，**順序就亂了**。而且 Kafka 不會搬移舊資料，log compaction 的「每個 key 最新一筆」也會跨分區失準。做法：一開始就預留足夠分區（例如 12 或 24），或在擴分區時先暫停生產者、等消費者把舊分區讀完再恢復。

2. **(a)** **會遺失**。`acks=1` 只要 leader 寫進自己的日誌就回應。如果 follower 還沒來得及拉取這則訊息，leader 就當機，控制器會從 ISR 中選出新 leader，而新 leader 根本沒有這則訊息。舊 leader 恢復後成為 follower，會把自己日誌中超出新 leader 的部分**截斷**，訊息就永遠消失了，但生產者早就收到「成功」。**(b)** 只剩一台 broker 時，ISR 只有 1 個，小於 `min.insync.replicas=2`，生產者會收到 **`NotEnoughReplicas`** 錯誤，寫入被拒絕（讀取仍可從剩下的 leader 進行）。這是 **CP 的選擇**：在分區或故障時犧牲可用性，換取「回應成功的資料一定不會丟」。另外，預設 `unclean.leader.election.enable=false`，也就是不允許落後的、不在 ISR 裡的副本當 leader，同樣是選一致性而不是可用性。

3. **(a)** 重啟後，消費者從**上次 commit 的 offset** 繼續讀，所以會**再讀到同一則訊息、再提交一次發票**，造成重複發票。這就是 at-least-once 的代價。**(b)** **不能**。Kafka 的 exactly-once 只保證「從 Kafka 讀、寫回 Kafka、commit offset」這三件事在**同一個 Kafka 交易**裡原子完成。呼叫 MyInvois 是**外部副作用**，Kafka 無法把它納入交易，也無法回滾一個已經送出的 HTTP 請求。**(c)** 讓處理變成**冪等**：(1) 每張發票有穩定的唯一 ID（例如訂單編號或事件 UUID），送出前先查本地資料庫是否已提交過；(2) 在資料庫建**唯一索引**，在同一個交易裡寫入「已提交發票」紀錄（也可以把 Kafka offset 一起存進這個資料庫，重啟時從資料庫讀 offset）；(3) 若外部 API 本身支援冪等鍵或可以依編號查詢狀態，重試前先查詢。這樣「至少一次投遞 + 冪等處理」= **效果上的恰好一次**，這也是業界最常見的做法。

## 1. 需求：我們要做什麼？

情境：你的 ERP 每天要跑大量背景工作，例如產生報表 PDF、送 MyInvois 電子發票、寄 Email、用 Gemini/OpenAI 抽取上傳文件。需求是：

- **提交**：API 收到請求後，丟出一個任務，馬上回應使用者，不讓 HTTP 請求等。
- **可靠**：任務被接受了就**不能遺失**，worker 當機也要有人接手。
- **重試**：失敗要自動重試，有上限、有退避（backoff），最後進「死信」區給人看。
- **延遲與排程**：「30 分鐘後執行」、「每天早上 8 點執行」。
- **擴展**：worker 可以水平加機器，吞吐量跟著上升。
- **可觀測**：能查到每個任務的狀態、重試次數、錯誤訊息。

非目標（先講清楚不做什麼，這本身就是設計）：不保證全域嚴格順序；不追求「真正的恰好一次」，而是做到「至少一次 + 冪等」。

## 2. 整體架構

~~~mermaid
flowchart LR
  API[API 伺服器] -->|1. 同一交易寫入任務| DB[(PostgreSQL\n任務表 = 真相來源)]
  DB -->|2. 掃描到期任務| SCH[排程器 / Dispatcher\n（用 lease 選出唯一一台）]
  SCH -->|3. 推入佇列| Q[[佇列\nKafka / Redis / 直接用 DB]]
  Q -->|4. 拉取| W1[Worker 1]
  Q --> W2[Worker 2]
  Q --> W3[Worker N]
  W1 -->|5. 心跳 + 回報結果| DB
  W2 --> DB
  W3 --> DB
  W1 -.->|呼叫外部 API| EXT[MyInvois / Email / LLM]
~~~

四個角色：**提交端（API）**、**真相來源（資料庫）**、**分派（排程器 + 佇列）**、**執行（worker）**。下面一層一層拆。

## 3. 資料庫層：任務表就是真相來源（第 23～36 堂）

最簡單也最常被低估的設計：**任務就是資料庫裡的一列**。

~~~sql
CREATE TABLE tasks (
  id            UUID PRIMARY KEY,
  type          TEXT NOT NULL,          -- 'submit_invoice'、'render_pdf'
  payload       JSONB NOT NULL,
  idempotency_key TEXT UNIQUE,          -- 冪等鍵，擋重複提交
  status        TEXT NOT NULL,          -- pending / running / succeeded / failed / dead
  run_at        TIMESTAMPTZ NOT NULL,   -- 何時可以執行（延遲任務就填未來時間）
  attempts      INT NOT NULL DEFAULT 0,
  max_attempts  INT NOT NULL DEFAULT 5,
  locked_by     TEXT,                   -- 哪個 worker 拿走的
  lease_until   TIMESTAMPTZ,            -- 租約到期時間
  last_error    TEXT
);
CREATE INDEX ON tasks (status, run_at);  -- 第 24 堂：B+Tree 讓「找到期任務」變 O(log n)
~~~

**提交（Outbox 模式，第 36 堂）**：建立訂單和建立「送發票」任務放在**同一個交易**裡。不是先寫 DB 再送 Kafka（兩邊可能不一致），所以不需要 2PC。ACID 的 A（第 28 堂）直接保證「訂單在、任務就在」。

**搶任務（第 30、31 堂）**：多個 worker 同時搶，怎麼避免兩台拿到同一個？PostgreSQL 的經典寫法：

~~~sql
UPDATE tasks SET status='running', locked_by=$1,
       lease_until = now() + interval '60 seconds', attempts = attempts + 1
WHERE id IN (
  SELECT id FROM tasks
  WHERE status='pending' AND run_at <= now()
  ORDER BY run_at
  LIMIT 10
  FOR UPDATE SKIP LOCKED      -- 被別人鎖住的列直接跳過，不排隊等
)
RETURNING *;
~~~

`FOR UPDATE` 是列鎖（第 30 堂 2PL 的實作），`SKIP LOCKED` 讓 worker 之間不互相等待，避免鎖競爭。很多成熟方案就是這樣做：.NET 的 **Hangfire**（SQL Server/PostgreSQL 儲存）、Go 的 **River**、Ruby 的 GoodJob、Elixir 的 Oban。

**寫入放大的代價（第 25、26、31 堂）**：每個任務會被 UPDATE 好幾次，每次在 MVCC 下都產生新版本、寫 WAL。量很大（每秒上萬）時，PostgreSQL 的 vacuum 會吃不消，這就是要引入專用佇列的時機。

## 4. 佇列層：什麼時候需要 Kafka 或 Redis？（第 59 堂）

| 方案 | 適合 | 代價 |
|---|---|---|
| **只用 DB**（SKIP LOCKED） | 每秒幾百到幾千個任務、要交易一致性 | DB 壓力大、輪詢延遲 |
| **Redis**（List / Stream） | 低延遲、中等量、可接受少量遺失風險 | 記憶體為主，持久化要自己調（AOF） |
| **RabbitMQ / SQS** | 典型工作佇列：每則訊息給一個消費者、逐則 ack | 不能重播 |
| **Kafka** | 超大量、多個系統要重播同一事件流 | 分區數 = 平行度上限、無逐則 ack |

關鍵觀念：Kafka 是「日誌」而不是「工作佇列」。一個慢任務會卡住整個分區後面的訊息（head-of-line blocking）。所以很多系統用 **DB 當真相來源 + 佇列只當「通知」**：佇列遺失了也沒關係，排程器下次掃 DB 會補送。

## 5. 共識層：誰是唯一的排程器？（第 37～44 堂）

排程器要做「每天 8 點跑報表」這種事。如果跑三份排程器（為了高可用），報表就會產生三份。需要**選主（leader election）**：

- **lease（租約）**：排程器到 etcd（第 44 堂）或 DB 搶一把有 TTL 的鎖，例如 15 秒，持有者每 5 秒續約。掛了就不續約，15 秒後別人接手。Kubernetes 的 `Lease` 物件、Go 的 `client-go/leaderelection` 就是這樣。
- **陷阱：舊主不知道自己被換掉了**（第 37 堂的 GC 停頓、網路分區）。舊主卡住 20 秒醒來，以為自己還是主，繼續派任務。解法是 **fencing token**：每次換主，token（例如 etcd 的 revision 或 Raft term，第 42 堂）遞增；寫入 DB 時帶上 token，DB 拒絕比目前更舊的 token。

~~~mermaid
sequenceDiagram
  participant A as 排程器 A（舊主）
  participant E as etcd
  participant B as 排程器 B
  participant D as DB
  A->>E: 拿到 lease，token=33
  Note over A: GC 停頓 20 秒…
  E-->>B: lease 過期，B 成為新主，token=34
  B->>D: 寫入（token=34）✅
  A->>D: 醒來後寫入（token=33）
  D-->>A: ❌ 拒絕：token 已過期
~~~

同樣的道理也用在 worker 的 **任務 lease**：worker 拿任務時設 `lease_until`，長任務要定期**心跳**延長。worker 當機 → lease 過期 → 「回收器」把任務改回 pending 讓別人重跑。這就是第 37 堂說的：在非同步網路裡，你**無法分辨「慢」和「死」**（FLP，第 40 堂的精神），只能用超時猜，所以必然出現「同一任務被執行兩次」。

## 6. 正確性核心：至少一次 + 冪等

把第 5 節的結論接著推：

1. 任務一定可能**重複執行**（lease 過期但原 worker 其實還活著、回報結果的網路封包丟了…）。
2. 所以**恰好一次投遞**做不到，只能做到**效果上的恰好一次** = 至少一次投遞 + 冪等處理（第 59 堂第 3 題）。

冪等的實作手法：

- **冪等鍵**：提交時帶 `idempotency_key`（例如 `invoice:INV-2026-0012`），UNIQUE 索引擋掉重複任務。
- **結果表**：處理前查「這張發票已送過嗎？」，處理結果和「已完成」標記在同一交易寫入。
- **外部 API 的冪等**：像 Stripe 支援 `Idempotency-Key` header；不支援的 API（例如有些政府 API），重試前先「查詢狀態」，查到已成功就不再送。
- **條件更新**：回報結果時 `UPDATE ... WHERE id=$1 AND locked_by=$2`，如果任務已被別人接手，舊 worker 的回報就寫不進去（又是 fencing 的概念）。

## 7. 重試、退避與死信

~~~go
// 指數退避 + 隨機抖動（jitter），避免所有失敗任務同時重試、把下游打爆
func nextRunAt(attempts int) time.Time {
    base := time.Second * time.Duration(1<<min(attempts, 10)) // 2s, 4s, 8s ... 上限約 17 分鐘
    jitter := time.Duration(rand.Int63n(int64(base / 2)))
    return time.Now().Add(base + jitter)
}

func onFailure(t *Task, err error) {
    if t.Attempts >= t.MaxAttempts || isPermanent(err) { // 例如 400 參數錯誤：重試也沒用
        markDead(t, err)    // 死信：等人工處理，並發警報
        return
    }
    reschedule(t, nextRunAt(t.Attempts), err)
}
~~~

為什麼要 jitter？第 16 堂的 TCP 壅塞控制也是同樣道理：大家同時退避、同時重來，會形成同步的流量尖峰（thundering herd）。要分清楚**暫時性錯誤**（逾時、503、429）和**永久性錯誤**（400、資料驗證失敗），後者不該重試。

## 8. Worker 內部：作業系統與平行運算層（第 1～12、49～52 堂）

- **並行度怎麼定？** 看任務是 CPU-bound 還是 I/O-bound（第 49 堂）。呼叫 LLM、MyInvois 這種 I/O-bound 任務，一台 worker 可以同時跑上百個（Go 用 goroutine 第 51 堂；C# 用 async/await 第 52 堂）。產生 PDF、影像處理這種 CPU-bound，並行數接近 CPU 核心數就好，再多只是增加 context switch（第 2 堂）。
- **背壓（backpressure）**：worker 只在有空位時才拉任務（Go 用 buffered channel 或 semaphore，C# 用 `SemaphoreSlim` 或 `Channel`），不要一次拉一大堆塞在記憶體。這和第 16 堂的流量控制、第 59 堂消費者主動拉取是同一個思想。
- **優雅關機**：Kubernetes 縮容時先送 **SIGTERM**（第 3 堂的訊號），worker 要停止拉新任務、把手上的跑完或釋放 lease，在 `terminationGracePeriodSeconds` 內結束；否則會被 SIGKILL，任務只能等 lease 過期再被重跑。
- **資源隔離**：不同類型的任務分不同佇列、不同 worker 部署，用 cgroup（第 12 堂，也就是 Docker/K8s 的 CPU 與記憶體限制）避免一個吃記憶體的 PDF 任務把整台機器拖垮（OOM killer）。
- **公平性**：一個大客戶一次丟 10 萬個任務，其他客戶的任務就要排很久。解法：依租戶分佇列、輪流取（第 2 堂的 Round Robin）、或加權公平排程。

## 9. 網路層與可觀測性（第 13～22 堂）

- worker 和 DB 之間用**連線池**（第 20 堂）。100 個 worker × 每台 20 條連線 = 2000 條，PostgreSQL 撐不住，所以要 PgBouncer 或降低每台的連線數。
- 外部 API 呼叫一定要設**逾時**，而且逾時要**小於** lease 時間，否則任務還在等回應，lease 就先過期，被別人重跑。
- worker 對外提供 gRPC 或 HTTP 管理端點（第 22 堂）：健康檢查、目前在跑的任務。
- 指標：佇列深度、任務延遲（從 `run_at` 到開始執行的時間）、成功/失敗率、死信數量。**佇列深度一直上升** = 消費速度低於生產速度，要擴容（Little's Law：平均排隊數 = 到達率 × 平均等待時間）。

## 10. 再往上一層：工作流（Temporal 的思路）

如果一件事要好幾步：「抽取文件 → 建立發票 → 送 MyInvois → 等 72 小時再查狀態 → 寄 Email」，每一步都是一個任務，中間任何一步失敗都要能從那一步繼續。**Temporal**（Go 寫的，C# 和 Go SDK 都很成熟）的做法是：把工作流的每一個事件記錄成**事件歷史**（又是第 26 堂的 WAL 和第 59 堂的日誌思想），worker 當機後在另一台**重播歷史**，恢復到相同的狀態再繼續。這要求工作流程式碼是**確定性的**：不能直接呼叫 `time.Now()` 或隨機數，必須透過 SDK 取得，才能讓重播結果一致。這和第 57 堂 Spark 的 lineage 重算是同一個思想：**只要記錄輸入和步驟，狀態就能重建**。

## 11. 從這個設計回看五層

| 層 | 這個系統用到的觀念 |
|---|---|
| 作業系統 | 訊號與優雅關機、cgroup 資源限制、I/O-bound vs CPU-bound、context switch |
| 網路 | 連線池、逾時、gRPC 健康檢查、指數退避（壅塞控制的精神） |
| 資料庫 | Outbox 交易、B+Tree 索引、行鎖 + SKIP LOCKED、MVCC 的寫入放大 |
| 共識 | lease 選主、fencing token、無法分辨慢和死 → 必然重複執行 |
| 平行運算 | worker 並行度、背壓、work 分配、Kafka 分區 = 平行度、日誌重播 |

## 12. 一句話總結

**分散式任務系統的本質是：用資料庫交易保證「任務不遺失」，用 lease + 心跳 + fencing 處理「worker 會死、時鐘不可靠」，接受「任務一定會重複執行」並用冪等抵消它，再用退避、背壓和隔離讓系統在壓力下不崩潰。**

恭喜！60 堂的課綱到這裡全部上完了 🎉 從程序與執行緒一路到共識與平行運算，你已經有一張完整的「電腦系統由下往上」的地圖。下一堂開始進入**進階主題**，候選有：

1. **eBPF 與可觀測性**：在核心裡安全地跑你的程式，看到每一個 syscall 和封包。
2. **一致性雜湊與分散式快取**：Redis Cluster、Memcached 怎麼分片和搬資料。
3. **Spanner 與 TrueTime**：Google 怎麼用原子鐘做到全球的外部一致性。
4. **物件儲存內部**：S3、Ceph 怎麼做到 11 個 9 的耐久性（erasure coding）。
5. **向量資料庫與 ANN 索引**：HNSW、IVF，RAG 背後的搜尋怎麼運作。
6. **LLM 推論系統**：KV cache、PagedAttention（vLLM）、continuous batching，直接連到你用 Gemini/OpenAI 的實務。

如果你有偏好，直接告訴我順序；沒有的話，我會從 **1. eBPF 與可觀測性**開始。

## 13. 小測驗

1. 你用 PostgreSQL 當任務表，worker 用 `FOR UPDATE SKIP LOCKED` 搶任務。(a) 如果拿掉 `SKIP LOCKED`，只留 `FOR UPDATE`，20 個 worker 同時搶會發生什麼？(b) worker 拿到任務後，在**同一個交易**裡呼叫要 30 秒的 LLM API，交易才 commit，這樣做有什麼問題？應該怎麼改？
2. 排程器 A 持有 etcd lease（TTL 15 秒）負責每天 8:00 產生報表。8:00:00 它開始產生報表，接著遇到 25 秒的 GC 停頓，期間排程器 B 拿到 lease，也在 8:00:16 產生了報表。(a) 結果會怎樣？(b) 光把 TTL 拉長到 60 秒能根本解決嗎？(c) 請用兩種方法讓「每天的報表只產生一份」。
3. 送 MyInvois 發票的任務設定：lease 60 秒、HTTP 逾時 90 秒、最多重試 5 次、固定每 1 秒重試一次。請指出這組設定的**兩個**問題，並給出你的改法。

<details><summary>參考答案</summary>

1. **(a)** 20 個 worker 都會掃到**同一批**最早到期的列，第一個 worker 鎖住後，其他 19 個全部**排隊等這把列鎖**（第 30 堂），等它 commit 後再重新檢查，發現狀態已變成 running 就拿不到東西。結果是 worker 幾乎被**序列化**，吞吐量接近單一 worker，還伴隨大量鎖等待。`SKIP LOCKED` 讓每個 worker 直接跳過別人鎖住的列，各拿各的。**(b)** 長交易的問題：(1) 列鎖和連線被占住 30 秒，連線池很快耗盡（第 20 堂）；(2) 長交易讓 MVCC 的舊版本無法被 vacuum 回收（第 31 堂），表會膨脹、變慢；(3) worker 當機時交易回滾，但外部 API 可能**已經成功**，任務又變回 pending，造成重複呼叫。**改法**：短交易「搶任務 + 設定 status=running、lease_until」後立刻 commit；交易**外**呼叫 API，期間定期心跳延長 lease；完成後再用另一個短交易寫結果（`WHERE id=$1 AND locked_by=$2` 防止已被別人接手的情況），並搭配冪等鍵。

2. **(a)** 兩台都以為自己是主，**報表產生兩份**（甚至寄出兩封 Email）。這就是「舊主不知道自己被換掉」的經典情況（第 37 堂）。**(b)** **不能**。GC 停頓、VM 被暫停、網路分區的時間**沒有上限**，TTL 拉多長都可能被超過；而且 TTL 越長，主真的掛掉時接手越慢，犧牲可用性。lease 只能降低機率，不能保證正確。**(c)** 兩種方法：① **冪等鍵 / 唯一約束**：報表任務用 `report:daily:2026-12-09` 當 idempotency_key，DB 的 UNIQUE 索引讓第二次插入失敗，不管誰是主都只會有一份；② **fencing token**：用 etcd 的 lease revision（或遞增 term）當 token，寫入時帶上，DB 只接受 token ≥ 已記錄的最大值，舊主（token 較小）的寫入被拒絕。實務上兩者常一起用：排程器只負責「建立任務」（冪等），實際產生報表由 worker 執行。

3. 問題與改法：① **HTTP 逾時（90 秒）大於 lease（60 秒）**：請求還沒回來，lease 就過期，回收器把任務交給另一個 worker，**同一張發票被送兩次**。改法：逾時要明顯小於 lease（例如逾時 30 秒、lease 120 秒），或長任務定期心跳延長 lease；並以發票編號當冪等鍵、重試前先查詢 MyInvois 上的狀態。② **固定每 1 秒重試**：MyInvois 若是暫時故障或回 429 限流，1 秒間隔會在 5 秒內把 5 次機會用完，還會和其他任務同時重試形成尖峰（thundering herd）。改法：**指數退避 + 隨機 jitter**（例如 2、4、8、16… 秒，加上隨機抖動），遵守 `Retry-After` header，並區分暫時性錯誤（逾時、5xx、429 → 重試）和永久性錯誤（400 驗證失敗 → 直接進死信）。附加：5 次用完要進死信並發警報，因為發票沒送出是會計和法規問題，需要人工處理。

</details>
