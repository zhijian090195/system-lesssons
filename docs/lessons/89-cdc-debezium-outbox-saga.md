# 第 89 堂：事件驅動與變更資料擷取（CDC、Debezium、Transactional Outbox、Saga）

> **整體架構定位**：這堂課站在**資料庫儲存引擎（第 26 堂 WAL、第 34 堂主從複寫）**、**分散式交易（第 36 堂 2PC）**與**訊息佇列（第 59 堂 Kafka）**的交會點。當系統從單體走向微服務，或需要把 OLTP 資料庫的變動即時同步到搜尋引擎（第 87 堂 Elasticsearch）、分析引擎（第 88 堂 ClickHouse）與其他服務時，我們面臨兩個最致命的分散式難題：**「怎麼保證資料庫寫入與事件發送完全一致？」**以及**「不用 2PC 鎖死系統，怎麼完成跨服務的長交易？」**

---

## 一、雙寫問題（Dual Write Problem）：為什麼「寫 DB 再發 Kafka」註定會掉資料？

在日常寫 Go 或 C# 後端服務時，最直覺的事件驅動寫法長這樣：

1. 收到建立訂單請求，把訂單寫進 PostgreSQL（`COMMIT`）。
2. 呼叫 Kafka Producer 發送一則 `OrderCreated` 事件，讓庫存服務、通知服務與 ClickHouse 報表各自去消費。

這段程式碼在開發機上跑一百次都沒事，但上線後只要流量一來，**資料不一致只是時間問題**。因為 PostgreSQL 與 Kafka 是兩個獨立的系統，沒有共享的原子交易邊界：

- **先寫 DB，再發 Kafka**：PostgreSQL `COMMIT` 成功後，如果這 2 毫秒內容器剛好被 K8s OOM Kill、網路閃斷或 Kafka Broker 暫時不可用，事件就永遠發不出去。結果是**資料庫有訂單，但庫存沒扣、報表漏單、客戶沒收到通知**。
- **反過來，先發 Kafka，再寫 DB**：Kafka 發送成功了，結果下一行 PostgreSQL 因為唯一鍵衝突、Deadlock 或連線逾時而 `ROLLBACK`。結果更慘——**發出一則「幽靈事件」**，下游已經幫一筆根本不存在的訂單出貨了。

~~~mermaid
sequenceDiagram
    participant App as Go / C# API
    participant DB as PostgreSQL
    participant MQ as Kafka

    Note over App,MQ: 情況 A：先寫 DB，再發 Kafka
    App->>DB: BEGIN / INSERT order / COMMIT
    DB-->>App: OK (已持久化)
    App-xMQ: Publish OrderCreated (💥 容器崩潰 / 網路逾時)
    Note right of MQ: 結果：DB 有資料，下游完全沒收到（漏事件）

    Note over App,MQ: 情況 B：先發 Kafka，再寫 DB
    App->>MQ: Publish OrderCreated
    MQ-->>App: ACK (下游已開始消費)
    App-xDB: INSERT order (💥 約束錯誤 / ROLLBACK)
    Note right of DB: 結果：DB 沒訂單，下游卻已處理（幽靈事件）
~~~

你可能會想：「第 36 堂不是教過 **兩階段提交（2PC / XA）** 嗎？」
實務上幾乎不會拿 2PC 來綁資料庫與 Kafka：一來 Kafka 本身不支援標準 XA 兩階段提交協議；二來 2PC 會在跨網路等待期間鎖住資料庫資源，只要協調者或任一節點卡頓，整個系統吞吐量就斷崖式下跌。

真正的解法，是**不要做跨系統的雙寫，而是把「寫業務資料」與「寫事件」合併成同一個本地 ACID 交易**——這就是 **Transactional Outbox Pattern**。

---

## 二、Transactional Outbox Pattern（交易型發件箱）

### 1. 核心思想：借用單一資料庫的 ACID 保證

在同一個 PostgreSQL（或 SQL Server / MySQL）資料庫裡，多建一張 `outbox_events` 表：

```sql
CREATE TABLE outbox_events (
    id             UUID PRIMARY KEY,
    aggregate_type TEXT NOT NULL,      -- 例如 'Order'
    aggregate_id   TEXT NOT NULL,      -- 例如訂單 ID（可用來當 Kafka Partition Key）
    event_type     TEXT NOT NULL,      -- 例如 'OrderCreated'
    payload        JSONB NOT NULL,     -- 事件內容
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at   TIMESTAMPTZ         -- 輪詢模式才需要
);
```

當應用程式處理請求時，在**同一個本地交易**裡同時寫入業務表與發件箱表：

```sql
BEGIN;
  INSERT INTO orders (id, tenant_id, amount, status)
  VALUES ('ord_1001', 'T01', 2500, 'PENDING');

  INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload)
  VALUES (
    'evt_9001', 'Order', 'ord_1001', 'OrderCreated',
    '{"order_id":"ord_1001","tenant_id":"T01","amount":2500}'
  );
COMMIT;
```

靠著單機資料庫的 **ACID 原子性（第 28 堂）**，這兩筆寫入要嘛一起成功、要嘛一起回滾，**徹底消滅「寫了訂單卻沒留事件」或「留了事件卻沒訂單」的中間狀態**。

### 2. 誰把 `outbox_events` 送到 Kafka？兩種 Relay（中繼器）策略

事件安全落盤後，還需要一個背景角色（Message Relay）把它搬到 Kafka，主要有兩種做法：

| 維度 | 做法一：Polling Publisher（輪詢派發） | 做法二：Transaction Log Tailing（CDC 讀 WAL） |
| :--- | :--- | :--- |
| **運作方式** | Go goroutine / C# BackgroundService 每隔幾百毫秒執行 `SELECT ... FOR UPDATE SKIP LOCKED` 撈未發送事件，發到 Kafka 後標記 `published_at` 或刪除 | 透過 **Debezium** 直接訂閱資料庫的 WAL / Binlog，偵測到 `outbox_events` 有新 INSERT 就轉發到 Kafka |
| **端到端延遲** | 數百毫秒～數秒（取決於輪詢間隔） | **毫秒級**（近即時） |
| **對主庫的負擔** | 高頻輪詢查詢、更新索引、產生 dead tuples（PG 需要頻繁 VACUUM） | **幾乎零查詢負擔**（循序讀磁碟 WAL，不打擾查詢執行緒） |
| **維運複雜度** | 極低（純應用程式程式碼，零額外元件） | 較高（需維運 Debezium / Kafka Connect 與 Replication Slot） |

> **實務建議**：中小型系統、每秒幾十～幾百筆事件時，用 **Polling Publisher + `FOR UPDATE SKIP LOCKED`** 已經非常穩健（而且 C# 的 MassTransit / CAP / Wolverine 內建就能開箱即用）；當寫入量進入每秒數千筆以上、延遲要求低於 100ms，或有多個資料庫需要統一同步到分析/搜尋平台時，再引入 **CDC / Debezium**。

### 3. 關鍵前提：At-Least-Once 與消費者冪等性（Idempotency）

注意！Outbox 模式保證的是 **At-Least-Once（至少送達一次）**，**不是** Exactly-Once。
想像一下：Relay 剛把 `evt_9001` 成功寫進 Kafka，但還沒來得及把 `outbox_events.published_at` 更新回資料庫（或 Debezium 還沒來得及紀錄新 offset），進程就重啟了。重啟後它會再讀到 `evt_9001`，再發一次到 Kafka。

因此，**所有下游消費者都必須具備冪等性（對應第 77 堂）**：
- 最穩的做法是在下游資料庫建一張 `processed_events (event_id PRIMARY KEY)`，在消費者的**同一個本地交易**裡先 `INSERT INTO processed_events VALUES ($1) ON CONFLICT DO NOTHING`，只有成功插入時才執行業務邏輯；如果衝突就直接忽略並 ACK。

---

## 三、CDC（Change Data Capture）與 Debezium 底層原理

### 1. 把資料庫的 WAL 變成一條即時事件流

第 26 堂學過，為了崩潰恢復（Crash Recovery），PostgreSQL 的每一次 `INSERT / UPDATE / DELETE` 在提交前都已經循序寫入 **WAL（Write-Ahead Log）**；第 34 堂學過主從複寫靠的就是把 WAL 傳給從庫。

**CDC（變更資料擷取）** 的天才之處在於：**既然資料庫自己已經把所有異動按順序記在 WAL 裡了，何不讓外部系統偽裝成一個「從庫」，直接把 WAL 轉譯成結構化事件流？**

以 PostgreSQL 為例，這依賴兩個核心機制：

1. **Logical Decoding（邏輯解碼）**：
   - 傳統物理複寫（Physical Replication）傳的是「第 42 號資料頁第 128 byte 改成 `0xAF`」，只有同版本 PostgreSQL 看得懂。
   - 把 `wal_level` 設成 `logical` 後，PostgreSQL 會在 WAL 裡補充足夠的中繼資訊，透過輸出外掛（如內建的 `pgoutput`）把二進位 WAL 還原成「**哪張表、哪一列、改前（before）與改後（after）的值、操作類型（c/u/d）、以及 LSN 位置**」。
2. **Replication Slot（複製槽）**：
   - PostgreSQL 會為每個 CDC 消費者建立一個具名的 Slot，記錄它已經確認消費到的 **LSN（Log Sequence Number，`confirmed_flush_lsn`）**。
   - 只要這個 Slot 還沒追上，PostgreSQL 就會**保留那些尚未被消費的 WAL 區段檔**，確保 Debezium 重啟後能從精確的斷點接續，一筆都不漏。

~~~mermaid
flowchart LR
    App["Go / C# 服務"] -->|"單一 ACID 交易<br/>寫 orders + outbox_events"| PG[("PostgreSQL<br/>(wal_level=logical)")]
    PG -->|"循序寫入"| WAL["WAL 日誌區段<br/>(Logical Replication Slot)"]
    WAL -->|"pgoutput 串流"| Deb["Debezium<br/>(Outbox Event Router SMT)"]
    Deb -->|"依 aggregate_id 分區"| Kafka["Kafka Topic<br/>orders.events"]
    Kafka --> ES["Elasticsearch<br/>即時搜尋索引"]
    Kafka --> CH["ClickHouse<br/>即時 OLAP 報表"]
    Kafka --> Inv["庫存 / 通知微服務<br/>(冪等消費)"]
~~~

### 2. Debezium 首次啟動怎麼辦？Initial Snapshot 與無鎖增量快照

資料庫裡早就存了 5 年、1,000 萬筆舊訂單，今天才裝上 Debezium，總不能只同步未來的新資料吧？
- **傳統初始快照**：開一個 `REPEATABLE READ` 快照交易（利用第 31 堂的 MVCC），記下當下的 LSN 位置，全表 `SELECT` 把 1,000 萬筆舊資料先吐進 Kafka，再從剛剛記下的 LSN 開始串流 WAL。缺點是若表超大（數百 GB），長交易會阻擋 VACUUM，甚至中斷就得重來。
- **增量快照（Incremental Snapshot，基於 DBLog 演算法）**：Debezium 新版把大表切成許多小塊（例如每塊 1,024 筆），在訊號表寫入「高/低水位標記（Watermark）」，邊讀小塊邊聽 WAL，並用記憶體緩衝區自動去重與合併。不僅不卡長交易，中途重啟還能斷點續傳。

### 3. 生產環境三大經典陷阱（必考實戰！）

1. **Replication Slot 吃爆主庫磁碟（最常見的 P0 事故）**：
   - 如果 Debezium 掛掉、被停用、或開發者刪掉測試容器卻忘了 `pg_drop_replication_slot()`，PostgreSQL 會因為「消費者還沒讀完」而**永遠不回收舊的 WAL 檔案**。幾天後 `pg_wal/` 目錄把硬碟塞到 100%，整個主庫直接宕機！
   - **保命設定**：PostgreSQL 13+ 務必設定 `max_slot_wal_keep_size`（例如 `20GB`）。超過上限時 Postgres 會主動讓落後的 Slot 失效並回收 WAL——**代價是該 CDC 消費者必須重新做一次 Snapshot，但至少保住了線上主庫不宕機**。同時要監控 `pg_replication_slots` 的延遲位元組數。
2. **別直接把內部資料表結構（Raw Table CDC）暴露給下游**：
   - 如果直接讓 Debezium 監聽 `orders` 表並丟進 Kafka，一旦你哪天改了欄位名稱或拆表，所有下游微服務會集體炸裂——這叫做**透過資料庫 Schema 造成的隱性強耦合**。
   - **最佳實踐**：搭配 **Outbox 表 + Debezium Outbox Event Router SMT**。Debezium 只讀取 `outbox_events` 的 WAL，自動把 `payload` 路由到乾淨的領域事件 Topic（如 `orders.events`），內部表結構想怎麼重構都可以。
3. **低流量資料庫的 WAL 心跳問題（Heartbeat）**：
   - 如果同一個 PostgreSQL 實例有多個 Database，A 庫流量很大但 Debezium 只監聽流量很小的 B 庫，因為 B 庫遲遲沒有新事件，Debezium 就沒有機會回報新的 `confirmed_flush_lsn`，導致整個實例的 WAL 堆積。解法是開啟 Debezium 的 `heartbeat.interval.ms`，定期寫一筆極小的心跳更新推進 LSN。

---

## 四、Saga Pattern：不用 2PC，怎麼協調跨服務長交易？

Outbox + CDC 解決了「單一服務寫 DB + 發事件」的一致性。那如果一個業務流程橫跨 4 個微服務，例如電商/ERP 結帳：

**建立訂單（Order）→ 預扣庫存（Inventory）→ 信用卡扣款（Payment）→ 通知物流出貨（Shipping）**

每個服務都有自己的獨立資料庫。前兩步都已經各自 `COMMIT` 了，結果第三步信用卡餘額不足失敗，這時已經不可能用資料庫 `ROLLBACK` 退回前兩步，只能執行一連串**補償交易（Compensating Transactions）**：**釋放庫存 → 取消訂單**。

這就是 **Saga Pattern**：把一個分散式長交易拆成一連串本地 ACID 交易 `T1, T2, ..., Tn`；如果 `Tk` 失敗，就反向執行對應的補償交易 `Ck-1, ..., C1`，最終達到業務上的一致狀態。

### 1. 兩種協調風格：Choreography（編舞） vs Orchestration（編排）

~~~mermaid
flowchart TB
    subgraph Choreo["1. Choreography（編舞式：去中心化事件流）"]
        direction LR
        O1["Order<br/>建單"] -->|"OrderCreated"| I1["Inventory<br/>扣庫存"]
        I1 -->|"StockReserved"| P1["Payment<br/>扣款"]
        P1 -.->|"PaymentFailed<br/>(觸發反向補償)"| I1
        I1 -.->|"StockReleased"| O1
    end

    subgraph Orch["2. Orchestration（編排式：中央狀態機協調）"]
        direction TB
        S["Saga Orchestrator<br/>(Temporal / MassTransit)"]
        S -->|"1. ReserveStock"| I2["Inventory"]
        S -->|"2. ChargeCard"| P2["Payment"]
        S -->|"3. CreateShipment"| Sh2["Shipping"]
        P2 -.->|"失敗 → 指揮補償"| S
    end
~~~

- **Choreography（編舞式）**：沒有總指揮，每個服務訂閱感興趣的事件，做完自己的事再發出下一個事件。優點是高度解耦、沒有單點協調器；缺點是**超過 3～4 個步驟就會變成難以追蹤的「事件義大利麵」**，很難一眼看出某張訂單現在卡在哪一步，還容易不小心寫出循環觸發。
- **Orchestration（編排式）**：由一個專屬的協調器（例如 Go/C# 都能接的 **Temporal**，或 .NET 生態的 **MassTransit State Machine Saga**）以狀態機驅動每一步命令與補償。優點是流程全貌一目了然、重試與逾時策略集中管理；缺點是別把所有業務邏輯都塞進協調器，讓它變成臃腫的「上帝服務」。

### 2. Saga 沒有「隔離性（I）」：從 ACID 變成 ACD，怎麼靠「語意鎖」補救？

這是 Saga 最容易被忽略的底層本質：**傳統資料庫交易有 ACID，但 Saga 只有 ACD——沒有 I（Isolation，隔離性）！**

因為 `T1`（建訂單）與 `T2`（扣庫存）一做完就立刻對各自資料庫 `COMMIT`，在整個 Saga 還沒結束前，其他並行請求**立刻看得到中間狀態**。例如：
- 客戶 A 下單把最後 1 件商品扣成 0，但信用卡還在驗證；此時客戶 B 看到沒貨就離開了，結果 3 秒後客戶 A 刷卡失敗補償加回 1 件。
- 更危險的是：在訂單還沒確定付款成功前，另一個批次排程就把這筆訂單拿去開發票或合併出貨了！

實務上處理缺隔離性的四大對策：
1. **語意鎖（Semantic Lock）**：在應用層明確設計**過渡狀態**。建訂單時狀態是 `PENDING`（不是 `PAID`），扣庫存時不是直接 `stock - 1`，而是把數量移到 `reserved_stock`（或新增一筆 `RESERVATION_PENDING` 預扣紀錄）。只有整個 Saga 確認成功才轉成 `CONFIRMED`；其他查詢與排程看到 `PENDING` 就知道這筆資料正在交易中，不得隨意修改。
2. **樞紐交易（Pivot Transaction）**：把流程分成三段：
   - **可補償交易（Compensatable）**：在樞紐之前（建單、預扣庫存），失敗可以靠補償退回。
   - **樞紐交易（Pivot）**：成敗的轉折點（通常是**實際扣款成功**）。一旦樞紐失敗就全部反向補償；一旦樞紐成功，整個流程**只許前進不許後退**。
   - **可重試交易（Retriable）**：在樞紐之後（通知出貨、寄發票、更新會員點數），這些步驟必須設計成**冪等 + 持續重試直到成功**，絕不因為寄信服務暫時斷線就幫客戶退刷！
3. **補償交易也必須冪等且可重試**：網路會重送，釋放同一筆預扣編號兩次不能讓庫存多加回來。

---

## 五、Go / C# (.NET) 與 Docker 實務對照

### 1. Go（`pgx`）寫 Transactional Outbox

```go
func CreateOrder(ctx context.Context, pool *pgxpool.Pool, req OrderReq) error {
    tx, err := pool.Begin(ctx)
    if err != nil {
        return err
    }
    defer tx.Rollback(ctx) // 若未 Commit 會自動回滾

    // 1. 寫入業務表（帶語意鎖狀態 PENDING）
    _, err = tx.Exec(ctx,
        `INSERT INTO orders (id, tenant_id, amount, status) VALUES ($1, $2, $3, 'PENDING')`,
        req.OrderID, req.TenantID, req.Amount,
    )
    if err != nil {
        return err
    }

    // 2. 同一個本地交易寫入 outbox_events
    payload, _ := json.Marshal(req)
    _, err = tx.Exec(ctx,
        `INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload)
         VALUES ($1, 'Order', $2, 'OrderCreated', $3)`,
        uuid.NewString(), req.OrderID, payload,
    )
    if err != nil {
        return err
    }

    return tx.Commit(ctx) // 原子提交：要嘛全有，要嘛全無
}
```

如果暫時不想架設 Debezium，背景開一個 Goroutine 用 `SELECT id, payload FROM outbox_events WHERE published_at IS NULL ORDER BY created_at LIMIT 50 FOR UPDATE SKIP LOCKED`，就能支援多個 Go 容器同時安全輪詢而不重複抓取。

### 2. C# (.NET) 生態系

.NET 開發者在這一塊非常幸福，幾乎不用手刻輪詢器：
- **MassTransit + EF Core Outbox**：在 `DbContext` 裡呼叫 `await publishEndpoint.Publish(new OrderCreated(...))`，MassTransit 不會立刻打向 RabbitMQ/Kafka，而是把訊息寫進同一個 `DbContext` 的 Outbox 表，跟著 `await dbContext.SaveChangesAsync()` 一起原子提交，再由背景 Delivery Service 送出。
- **DotNetCore.CAP**：同樣把事件寫進同一個資料庫交易，內建重試與管理儀表板。
- **長流程編排**：MassTransit 內建 State Machine Saga（Automatonymous），或是跨語言統一用 **Temporal**（Go 與 .NET 都有官方一等公民 SDK）。

### 3. Docker 與雲端部署小撇步

- **輕量級 Debezium Server**：如果不想為了 CDC 養一整套笨重的 Kafka Connect 叢集，官方有獨立單容器的 **Debezium Server**，直接讀取 PostgreSQL WAL 並推送到 Kafka、NATS JetStream、Redis Streams、AWS Kinesis 或 Google Pub/Sub，用 `docker compose` 幾十行就能跑起來。
- **雲端託管資料庫（AWS RDS / Supabase / Cloud SQL）**：開啟邏輯複寫通常需要在 Parameter Group 調整 `rds.logical_replication = 1` 並重啟一次實例，且務必一併把 `max_slot_wal_keep_size` 設好再上線。

---

## 六、今日小測驗（共 3 題）

1. **Dual Write 與 Outbox**：
   為什麼在微服務裡，「先寫 PostgreSQL 再發 Kafka」和「先發 Kafka 再寫 PostgreSQL」兩種寫法都無法保證資料一致？改用 **Transactional Outbox** 後，既然已經放進同一個 ACID 交易了，為什麼下游消費者仍然必須實作**冪等性（Idempotency）**？

2. **Debezium 與 PostgreSQL WAL 事故**：
   你在生產環境用 Debezium 串接 PostgreSQL 做 CDC，週末 Debezium 容器因為 OOM 崩潰停機了兩天。週一早上 PostgreSQL 主庫突然磁碟 100% 滿載宕機，但週末的訂單量其實很普通。
   - (a) 請用 **Logical Replication Slot** 與 **WAL** 的運作機制解釋為什麼會發生這場事故？
   - (b) PostgreSQL 端應該設定哪個參數來防止單一壞掉的 CDC 消費者拖垮主庫？啟用這個保護機制的代價是什麼？

3. **Saga 補償與語意鎖**：
   一個跨服務下單 Saga 的流程是：**「建訂單 → 扣庫存 → 信用卡扣款 → 通知物流出貨」**。
   - (a) 為什麼在「扣庫存」這一步，實務上不應該直接 `UPDATE inventory SET stock = stock - 1`，而建議改用**語意鎖（例如預扣狀態 `RESERVED`）**？
   - (b) 這個流程裡的 **Pivot Transaction（樞紐交易）** 是哪一步？如果「通知物流出貨」因為物流商 API 維護而暫時失敗，應該觸發前面步驟的補償交易把錢退刷給客戶，還是持續重試？為什麼？

<details><summary>參考答案</summary>

1. **Dual Write 與 Outbox**：
   - **兩種順序都會不一致**：PostgreSQL 與 Kafka 沒有共享原子交易。先寫 DB 再發 Kafka，若 DB `COMMIT` 後、Kafka 發送前進程崩潰或網路逾時，就會「DB 有紀錄、下游漏事件」；反過來先發 Kafka 再寫 DB，若 Kafka 已送出但 DB 因約束衝突或異常 `ROLLBACK`，就會產生「DB 無紀錄、下游卻已執行」的幽靈事件。
   - **為什麼下游仍需冪等性**：Outbox + Relay（無論 Polling 或 Debezium）只能保證 **At-Least-Once（至少送達一次）**。如果 Relay 成功把事件寫進 Kafka，卻在更新 `published_at` 或提交 CDC offset 前崩潰重啟，它會重新讀取同一筆 Outbox 紀錄並再次發送。因此下游消費者必須透過 `event_id` 去重（如 `processed_events` 唯一鍵）或版本號檢查，確保同一事件重複收到也不會重複扣款或重複扣庫存。

2. **Debezium 與 PostgreSQL WAL 事故**：
   - **(a) 事故原因**：PostgreSQL 的 Logical Replication Slot 會追蹤每個消費者的 `confirmed_flush_lsn`。為了保證消費者斷線重連後能從精確位置續傳而不掉資料，PostgreSQL 會**禁止清理或回收任何尚未被該 Slot 確認的舊 WAL 區段檔**。週末雖然訂單不多，但整個實例所有表的更新、索引變更、VACUUM 與其他庫的寫入仍會持續產生 WAL；Debezium 停機兩天沒推進 LSN，`pg_wal/` 就一路累積直到撐爆磁碟。
   - **(b) 防護參數與代價**：設定 **`max_slot_wal_keep_size`**（例如設為可用磁碟的安全上限 `20GB`）。當某個 Slot 積壓的 WAL 超過上限時，PostgreSQL 會主動將該 Slot 標記為無效（`invalidated`）並回收 WAL 以保護主庫不宕機。**代價**是等 Debezium 修好重啟後，因為中間的 WAL 已經被清掉，它無法直接續傳，必須重建 Slot 並重新執行一次 **Initial / Incremental Snapshot** 才能追齊資料。

3. **Saga 補償與語意鎖**：
   - **(a) 語意鎖的必要性**：Saga 的每個步驟都會立刻各自 `COMMIT`，**缺乏傳統 ACID 的隔離性（Isolation）**。若直接把庫存減 1，在扣款還沒確認前，其他查詢無法區分「已售出」還是「交易進行中」，且若後續需要補償或追蹤超時未付款的庫存，直接加減數值非常容易因為併發更新而算錯（Lost Update）或重複加回。改用帶有訂單編號的 `RESERVED` 預扣紀錄（語意鎖），就能清楚標示中間狀態、防止其他流程誤動，且補償時只需針對該筆預扣編號執行冪等釋放（`RELEASED`）即可。
   - **(b) 樞紐交易與失敗處理**：**「信用卡扣款」**是 Pivot Transaction（樞紐交易），因為它代表真正向外部金融系統完成收款，是業務成敗的轉折點。在它之後的「通知物流出貨」屬於 **Retriable Transaction（可重試交易）**：客戶已經成功付款了，物流 API 暫時維護只是短暫技術故障，不應該輕易取消訂單並退刷（體驗差且退款手續費與對帳複雜），正確做法是把出貨命令持久保存在佇列/狀態機中，搭配指數退避與冪等鍵**持續重試直到成功**（若超過長時限再轉人工介入）。

</details>
