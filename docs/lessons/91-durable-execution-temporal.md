# 第 91 堂：工作流引擎與持久化執行（Temporal、Durable Execution、Deterministic Replay）

> **整體架構定位**：這堂課站在**儲存與日誌（第 26 堂 WAL）**、**分散式交易與事件驅動（第 36 堂 2PC、第 59 堂 Kafka、第 89 堂 CDC / Outbox / Saga）**，以及**系統韌性（第 77 堂重試與冪等、第 90 堂背壓）**之上，解決現代後端開發最令人頭疼的難題：**當一個業務流程需要跨越多個微服務、容忍機器隨時當機，甚至橫跨數天或數週（例如訂單履約、電子發票補送與重試、訂閱扣款、多關卡審批），如何用一般的程式碼寫出「永遠不會失憶」的長流程？**

---

## 0. 先公布第 90 堂小測驗重點解答

1. **Little's Law 與 FIFO vs LIFO 卸載**：
   - **(a)** 依 $L = \lambda \times W$：平時 $L = 500 \times 0.04 = 20$ 個並發請求；故障後暴增至 $L = 500 \times 4 = 2,000$ 個（**100 倍**，還未計入逾時重試）。
   - **(b)** FIFO 會讓每個請求在排隊階段就超過 2 秒，輪到處理時前端早已斷線，導致伺服器 100% CPU 全在算「沒人要的過期請求」，**Goodput 歸零**。改用 **LIFO / CoDel + Load Shedding + Deadline 傳遞**，丟棄已過期請求，才能把算力留給來得及回應的新請求。
2. **Backpressure vs Load Shedding**：
   - **路徑 B（Kafka → 報表 Worker → ClickHouse）用 Backpressure**：屬於非同步背景消費，Kafka 本身就是持久化緩衝，Worker 放慢 `poll()` 即可自然背壓、不丟資料。
   - **路徑 A（App → API Gateway → 訂單服務）用 Load Shedding + 優先級分級**：無法對外部人類用戶施加背壓，必須先卸載低優先級流量（推薦、埋點），保住高優先級結帳，超載時快速回 `503` 防雪崩。
3. **灰度發布與混沌工程**：
   - **(a)** 先 **Shadow Traffic** 驗證效能與無崩潰，再 **Canary（1% → 5% → 25% → 100%）** 搭配自動回滾。Shadow 致命陷阱是結帳有寫入副作用，直接複製會重複扣款或污染正式庫，必須將寫入與金流導向 Sandbox/Mock，或僅針對唯讀路徑做影子測試。
   - **(b)** 穩態指標要看**結帳成功率、P99 延遲、PostgreSQL 連線與 CPU 水位**（防快取擊穿）；爆炸半徑先在 Staging 跑通，正式環境只針對單一 Canary Pod 或特定 Header 的 1% 流量注入故障，並預備自動中止紅線。

---

## 一、為什麼長流程總是演變成「義大利麵狀態機」？

想像你要替一個企業系統寫一段「開立並追蹤電子發票（例如 MyInvois）＋收款催繳」的業務流程：

1. 建立訂單並呼叫金流扣款。
2. 呼叫政府電子發票 API 提交發票；若對方維護中就指數退避重試，最多重試 24 小時。
3. 若 3 天內客戶沒確認簽收，自動發送提醒 Email。
4. 若第 7 天仍未付款，自動作廢發票並釋放庫存。

如果只用你最熟悉的 Go 或 C# 寫成一個函式：

~~~go
chargePayment(order)
submitEInvoice(order)          // 如果這裡 Pod 重啟或發版部署呢？
time.Sleep(3 * 24 * time.Hour) // 睡 3 天？容器一重啟狀態全沒了！
sendReminderEmail(order)
~~~

顯然不行——只要 Kubernetes 做一次滾動更新（Rolling Update）、機器 OOM 或節點縮容，記憶體裡的執行狀態與區域變數就人間蒸發。

於是傳統架構（包含第 89 堂講的手刻 Saga）只好把流程**打碎**：
- 在 PostgreSQL 開一張 `order_workflow_state` 表，存 `step`、`retry_count`、`next_run_at`。
- 寫 4 個獨立的 Kafka Consumer 或 RabbitMQ Worker，各自讀一段狀態、改一下 DB、發下一個事件。
- 再寫 2 個 Cron Job 每分鐘掃描「超過 3 天沒動作」和「超過 7 天沒付款」的資料列。

結果原本 30 行一眼看懂的商業邏輯，膨脹成**分散在 6 個檔案、3 張資料表、2 條佇列的「隱式狀態機」**。新人根本看不出整個流程長什麼樣子，哪一步漏設冪等或狀態改一半當機，線上就會出現永遠卡在 `PENDING_STEP_3` 的殭屍訂單。

**Durable Execution（持久化執行）**——以 **Temporal**（以及前身 Cadence、Azure Durable Functions、Restate）為代表——提出一個顛覆性的抽象：

> **讓開發者直接寫出上面那段像單機同步程式碼一樣直覺的流程，由底層引擎保證：就算 Worker 重啟 100 次、橫跨好幾個月，所有區域變數、迴圈進度與呼叫堆疊都不會遺失。**

---

## 二、核心架構：Workflow、Activity 與 Event History

Temporal 之所以能做到這件事，關鍵在於**把「決策（編排）」和「副作用（外部 I/O）」徹底切開**，並且用一條只追加不修改的 **Event History（事件日誌）** 記錄整個生命週期。

~~~mermaid
flowchart LR
    Client["Client API<br/>(StartWorkflow / Signal)"] --> Frontend["Temporal Server<br/>Frontend"]
    Frontend --> History["History Service<br/>(分片狀態機 + Event History WAL)"]
    History --> DB[("Persistence DB<br/>PostgreSQL / Cassandra")]
    History --> Matching["Matching Service<br/>(Task Queues)"]

    subgraph Workers["你的應用程式 Worker Pods (Go / C#)"]
        W1["Workflow Worker<br/>純決定性編排邏輯"]
        W2["Activity Worker<br/>實際外部 I/O / API / DB"]
    end

    Matching -- "Long Poll 派發<br/>Workflow Task" --> W1
    W1 -- "回報 Commands<br/>(ScheduleActivity / StartTimer)" --> History
    Matching -- "Long Poll 派發<br/>Activity Task" --> W2
    W2 -- "回報結果 / Heartbeat" --> History
    W2 --> Ext["金流 / MyInvois / DB / Email"]
~~~

這張圖裡有四個核心角色：

1. **Workflow（工作流，編排層）**
   - 決定「接下來要做什麼」的程式碼。它**不直接發 HTTP 請求、不直接讀寫業務資料庫**。
   - 每次被喚醒，它只會產生一組 **Commands**（例如：`ScheduleActivity("SubmitEInvoice")`、`StartTimer(72h)`、`CompleteWorkflow`）交給 Temporal Server。
2. **Activity（活動，執行層）**
   - 真正跟外部世界打交道的普通函式（呼叫金流 API、寫 SQL、寄信）。
   - Temporal Server 幫每個 Activity 內建了完整的**重試策略（RetryPolicy：初始間隔、退避倍率、最大重試次數）**、**逾時控制（Start-to-Close / Schedule-to-Close）**，以及針對長任務（如轉檔、跑報表）的 **Heartbeat（心跳）**——只要 Worker 當機沒送心跳，Server 就會立刻把這個 Activity 重新派給另一台健康的 Worker。
3. **Event History（事件歷史，本質是 WAL）**
   - 還記得第 26 堂的 WAL（Write-Ahead Log）嗎？Temporal 把 Workflow 的每一次進展都寫成一筆不可變事件：
     1. `WorkflowExecutionStarted`（輸入參數）
     2. `ActivityTaskScheduled`（排程扣款）
     3. `ActivityTaskCompleted`（扣款成功，結果：`{"txId": "TX-991"}`）
     4. `TimerStarted`（計時 72 小時）
     5. `TimerFired`（時間到）
   - 這份日誌持久化在資料庫裡，由 History Service 按 Workflow ID 分片（Sharding）確保單一 Workflow 的事件嚴格有序、不發生併發衝突。
4. **Worker（由你部署的 Go / C# 服務）**
   - **Temporal Server 根本不執行你的業務程式碼**，也不會主動推送請求進你的內網。
   - 你的 Worker Pod 像 Kafka Consumer 一樣，透過 gRPC Long Poll 主動向 Matching Service 的 **Task Queue** 拉取任務（天然具備第 90 堂講的 **Pull 型 Backpressure**，Worker 忙不過來就不拉）。

---

## 三、魔法的真相：Deterministic Replay（決定性重播）

現在揭曉最核心的問題：**當 Worker Pod A 在第 2 步執行完、準備進入第 3 步時突然被 OOM Kill，全新啟動的 Worker Pod B 怎麼知道所有區域變數的值、以及程式原本跑到哪一行？**

答案既暴力又優雅：**從頭重跑一次 Workflow 函式（Deterministic Replay），但把已經完成過的 Activity 直接從 Event History 裡「餵回歷史結果」，不再真的執行外部呼叫！**

~~~mermaid
sequenceDiagram
    participant S as Temporal Server (Event History)
    participant A as Worker A (即將當機)
    participant B as Worker B (接手續跑)

    S->>A: WorkflowTask #1 (History: [Started])
    A->>S: Command: ScheduleActivity(ChargePayment)
    Note over S: Activity 執行成功<br/>寫入 History: [Started, ChargeCompleted("TX-991")]
    Note over A: Worker A OOM 當機！

    S->>B: WorkflowTask #2 (派發完整 Event History)
    Note over B: 從第 1 行重跑 Workflow 函式：<br/>遇到 ChargePayment() -> 查 History 已有結果<br/>直接回傳 "TX-991"（不重複扣款！）
    Note over B: 區域變數 txId = "TX-991" 完整還原！<br/>繼續往下執行到 SubmitEInvoice(txId)
    B->>S: Command: ScheduleActivity(SubmitEInvoice, "TX-991")
~~~

看到這裡你就會瞬間明白，為什麼 Durable Execution 有一條**鐵律**：

> **Workflow 程式碼必須是完全決定性（Deterministic）的——給定相同的輸入與相同的 Event History，重播一萬次，都必須在相同的順序發出完全相同的 Commands。**

只要你在 Workflow 函式裡不小心寫了「非決定性」的程式碼，災難就會發生。以下是最常見的四大踩雷點：

| 踩雷寫法（禁止在 Workflow 直接用） | 為什麼重播會壞掉？ | 正確寫法（使用 SDK 提供的決定性 API） |
|---|---|---|
| `time.Now()` / `DateTime.UtcNow` | 第一次跑是 09:00，三天後重播變 14:00，若程式碼有 `if now.Hour() < 12` 就會走進不同分支 | `workflow.Now(ctx)`（Go） / `Workflow.UtcNow`（C#），時間來自 History 事件時間戳 |
| `uuid.New()` / `rand.Int()` | 重播會產生全新的隨機數，跟當初記在 History 的參數對不上 | `workflow.SideEffect` 或 SDK 內建的決定性 RNG（種子記在 History） |
| Go 的 `for k, v := range myMap` | **Go 語言刻意隨機化 map 迭代順序！** 若迴圈裡呼叫 Activity，重播時順序不同直接炸掉 | 先把 key 抽出 `slices.Sort(keys)` 再迭代 |
| 原生 `go func()` / `Task.Run()` | OS 執行緒與排程順序不可控，無法保證重播時誰先發出 Command | `workflow.Go(ctx, ...)`（由 SDK 協程排程器依序決定性切換） |

一旦重播產生的 Command 與 Event History 對不上（例如歷史寫第 3 步是 `StartTimer`，重播卻發出 `ScheduleActivity`），SDK 會立刻攔截並拋出 **Non-Deterministic Error（NDE）**，把 Workflow Task 暫停卡住，直到你修復程式碼重新部署，避免狀態被錯誤污染。

> **小補充（效能優化：Sticky Cache）**：正常沒當機時，Worker 會在記憶體裡快取活躍的 Workflow 協程（Sticky Execution），Server 會優先把後續事件派給同一台 Worker，**直接從上次暫停的 `await` 繼續跑，不需要每次都重播**。只有當機、重新平衡或被 LRU 驅逐時，才會觸發 Replay。

---

## 四、長睡眠、外部訊號、版本升級與 Saga 結合

理解 Replay 之後，Temporal 最迷人的幾個能力就全部串起來了：

### 1. 不佔資源的「跨月睡眠」（Durable Timers）
當你在 Workflow 寫 `workflow.Sleep(ctx, 7 * 24 * time.Hour)`：
- Workflow 發出 `StartTimer(7d)` 後立刻交還控制權，Worker 把它從記憶體快取踢掉——**這 7 天內，它在你的應用伺服器上消耗 0 bytes RAM、0 個執行緒**。
- Temporal Server 把到期時間寫進持久化 Timer Queue。7 天後時間一到，Server 寫入 `TimerFired` 事件，喚醒任何一台活著的 Worker 透過 Replay 瞬間還原現場，接著跑下一行。

### 2. Signal 與 Update（等待人類或外部 Webhook）
流程常常需要「停下來等外部事件」，例如等主管按核准、等銀行 Webhook 通知入帳。
- **Signal**：非同步發送一個事件寫進 Event History（像寫進這條 Workflow 專屬的持久化信箱），Workflow 用 `Selector`（類似 Go 的 `select`）同時等「收到 Signal」或「超過 7 天 Timer」，誰先到就走哪一條路。
- **Query**：唯讀查詢 Workflow 目前跑到哪一步（例如讓前端查「訂單審核進度」），不寫入 History。

### 3. 線上版本升級（Versioning / Patching）
假設線上正有 5,000 筆訂單在睡 7 天的 Timer，這時產品經理要求：「在扣款和開發票中間，多加一個風控檢查 Activity！」
如果你直接改程式碼部署，那 5,000 筆舊訂單醒來 Replay 時，第 2 步突然多出一個 `RiskCheck` Command，但歷史裡第 2 步是 `SubmitEInvoice`——**全部觸發 Non-Deterministic Error！**

解法是 **Patching（版本分支）**：

~~~go
v := workflow.GetVersion(ctx, "add-risk-check", workflow.DefaultVersion, 1)
if v == 1 {
    // 只有新啟動的 Workflow 會走這裡，並把版本號 1 寫進 History
    err = workflow.ExecuteActivity(ctx, RiskCheckActivity, order).Get(ctx, nil)
}
// 舊的 Workflow 重播時拿到的會是 DefaultVersion，安全跳過新步驟！
~~~

等 7 天後所有舊訂單都跑完了，再把舊分支清理掉即可（或者用 Temporal 的 **Worker Versioning / Build ID** 讓新舊版本 Worker 並存，舊流程繼續路由給舊版 Pod）。

### 4. 把第 89 堂的 Saga 縮成 10 行程式碼
還記得第 89 堂手刻 Saga 補償狀態機有多痛苦嗎？在 Temporal 裡，因為呼叫堆疊本身就是持久化的，**Go 的 `defer` 或 C# 的 `try/catch` 直接就是 Saga Orchestrator**：

~~~go
func OrderFulfillmentWorkflow(ctx workflow.Context, order Order) (err error) {
    ao := workflow.ActivityOptions{
        StartToCloseTimeout: 30 * time.Second,
        RetryPolicy: &temporal.RetryPolicy{
            InitialInterval:    time.Second,
            BackoffCoefficient: 2.0,
            MaximumAttempts:    5,
        },
    }
    ctx = workflow.WithActivityOptions(ctx, ao)

    // 註冊補償清單（LIFO 反向執行）
    var compensations []func(workflow.Context) error
    defer func() {
        if err != nil {
            // 使用 DisconnectedContext，確保即使主流程被取消，補償依然會執行完
            dCtx, _ := workflow.NewDisconnectedContext(ctx)
            for i := len(compensations) - 1; i >= 0; i-- {
                _ = compensations[i](dCtx)
            }
        }
    }()

    // Step 1: 預扣庫存
    if err = workflow.ExecuteActivity(ctx, ReserveInventory, order).Get(ctx, nil); err != nil {
        return err
    }
    compensations = append(compensations, func(c workflow.Context) error {
        return workflow.ExecuteActivity(c, ReleaseInventory, order).Get(c, nil)
    })

    // Step 2: 扣款（若失敗，defer 自動觸發 ReleaseInventory！）
    if err = workflow.ExecuteActivity(ctx, ChargePayment, order).Get(ctx, nil); err != nil {
        return err
    }
    compensations = append(compensations, func(c workflow.Context) error {
        return workflow.ExecuteActivity(c, RefundPayment, order).Get(c, nil)
    })

    // Step 3: 提交電子發票（若最終仍失敗，defer 自動依序退款＋釋放庫存）
    if err = workflow.ExecuteActivity(ctx, SubmitEInvoice, order).Get(ctx, nil); err != nil {
        return err
    }
    return nil
}
~~~

---

## 五、C# / .NET、Go 與雲端實務選型對照

對熟悉 **Go、C# (.NET Core)、Azure、GCP、Docker** 的開發者來說，這個領域最常比較的四種方案如下：

| 方案 | 底層機制 | 適用場景 | 優點與代價 |
|---|---|---|---|
| **自建 DB 狀態表 + Cron** | 輪詢資料庫 | 極簡單的 1～2 步排程 | 零新基礎設施；流程超過 3 步或有分支/等待就難以維護 |
| **Hangfire / Quartz.NET** | Job Queue + DB | 單一背景任務、定時排程 | .NET 生態整合極快；缺乏原生跨步驟 Replay 與複雜編排 |
| **Azure Durable Functions** | Event Sourcing + Azure Storage | 已深度綁定 Azure Serverless 的 .NET 團隊 | 免維運 Server、C# `async/await` 原生支援；與 Azure 綁定較深，長任務冷啟動與調試體驗略遜 |
| **Temporal（Go / .NET SDK）** | Event History + Sharded History Service | 跨微服務核心業務流程、AI Agent 長任務、金融/發票履約 | 跨語言（Go 編排可呼叫 C#/Python Activity）、強大 Web UI 可一眼看完整 Event History 與 Stack Trace；自架需維運 Cluster 或用 Temporal Cloud |

### 實務上一定要避開的兩個坑
1. **Activity 依然必須是冪等的（Idempotent）！**
   - Replay 不會重複執行「已回報成功」的 Activity，但如果 Activity **剛把錢扣完，還沒來得及把 `Completed` 回報給 Temporal Server 就斷網或當機**，Server 逾時後會重試這個 Activity！因此外部 API 呼叫（扣款、開立發票）仍然要帶 **Idempotency Key**（例如用 `WorkflowID + ActivityID`）。
2. **小心 Event History 膨脹與 `Continue-As-New`**
   - Temporal 單一 Workflow 的 Event History 建議不超過 **50,000 筆事件 / 50 MB**。如果你寫一個 `for { sleep(1 month); billCustomer() }` 跑十年的訂閱制 Workflow，每次重播都要讀幾萬筆事件，會越來越慢甚至被 Server 強制終止。
   - 正確做法是每跑完 N 輪（例如 100 輪）就回傳 **`workflow.NewContinueAsNewError(ctx, ...)`**：把當前必要狀態打包成參數，關掉舊 History，原子啟動一條全新、乾淨的 Workflow 繼續跑。

~~~mermaid
flowchart TD
    Q1{"你的任務屬於哪種？"} --> A1["高頻低延遲 API<br/>(<100ms, 單一服務)"]
    Q1 --> A2["海量資料串流 / ETL<br/>(日誌、指標聚合)"]
    Q1 --> A3["跨多服務、需可靠重試、<br/>等待數小時~數月的業務流程"]

    A1 --> R1["直接寫一般 HTTP/gRPC<br/>不要套工作流引擎"]
    A2 --> R2["用 Kafka / Flink / ClickHouse<br/>Temporal 不適合當 Data Pipeline"]
    A3 --> R3["使用 Durable Execution<br/>(Temporal / Azure Durable Functions)"]
~~~

> 下一堂（**第 92 堂**）我們將進入第六組進階主題第二堂：**現代即時通訊底層（WebSocket、SSE、WebRTC、NAT 穿透 ICE/STUN/TURN）**——看看聊天室、AI 串流輸出（LLM Token Streaming）與視訊通話在網路層到底怎麼穿透層層路由器與防火牆的。

---

## 六、今日小測驗（共 3 題）

1. **決定性重播（Deterministic Replay）與 NDE**：
   你在 Go 寫了一個 Temporal Workflow，收到一張包含多個商品的 `map[string]Item`，用 `for sku, item := range order.Items` 依序呼叫 `CheckStockActivity(sku)`，接著用 `if time.Now().Weekday() == time.Sunday` 決定要不要多發一張週日優惠券 Activity。
   - (a) 這段 Workflow 程式碼藏了**兩個**會在 Worker 當機重播時引爆 **Non-Deterministic Error（NDE）** 的地雷，請指出是哪兩個，以及該怎麼改？
   - (b) 同樣是 `ChargePaymentActivity`，為什麼我們說「Workflow Replay 不會重複執行已完成的 Activity」，卻又強調「Activity 內部呼叫金流 API 時依然必須做冪等性（Idempotency Key）」？

2. **長生命週期 Workflow 與 `Continue-As-New`**：
   你用 Temporal 寫了一個 SaaS 訂閱自動續費 Workflow：一個無限 `for` 迴圈，每小時檢查一次用戶用量並寫入計費記錄。跑了兩年後系統開始報警甚至失敗。
   - (a) 為什麼這個設計在跑久了之後會出問題？請從 **Event History** 與 **Replay 成本** 的角度解釋。
   - (b) 該如何用 **`Continue-As-New`** 重構這個迴圈？

3. **線上熱升級與版本相容**：
   目前正式環境有 20,000 個正在執行的「訂單履約 Workflow」正停在 `workflow.Sleep(7 days)` 等客戶付款。現在你需要在 `Sleep` **之前**插入一個新的 `SendSmsActivity`（發簡訊提醒）。
   - 如果你直接把 `ExecuteActivity(SendSmsActivity)` 插進程式碼並重新部署所有 Worker，這 20,000 個舊訂單在 7 天後醒來時會發生什麼事？
   - 請說明該如何使用 **Patching（`workflow.GetVersion`）** 安全上線這個改動，避免影響正在跑的舊流程。

<details><summary>參考答案</summary>

1. **決定性重播（Deterministic Replay）與 NDE**：
   - **(a) 兩個地雷與修法**：
     1. **`for sku, item := range order.Items`**：Go 的 `map` 迭代順序是隨機的，重播時呼叫 `CheckStockActivity` 的商品順序可能跟第一次不同，與 Event History 記錄的 `ActivityTaskScheduled` 參數對不上而觸發 NDE。**修法**：先把 `sku` 抽出成 slice、呼叫 `slices.Sort(skus)` 排序後再依序迭代。
     2. **`time.Now()`**：直接讀系統時鐘，重播時間可能已經跨過週日變成週一，導致分支判斷不同、少發或多發一個 Activity Command。**修法**：改用 `workflow.Now(ctx)`，它會回傳記錄在 Event History 裡的決定性時間。
   - **(b) 為何 Activity 仍需冪等**：
     - Replay 只針對「**已經把 `ActivityTaskCompleted` 寫進 Event History**」的步驟直接回傳快取結果。
     - 若 Activity **已經成功呼叫外部金流扣款，但在把成功結果回傳給 Temporal Server 前網路斷線或 Worker 當機**，Server 等到 `StartToCloseTimeout` 逾時後會判定該次執行失敗並重試，導致外部金流收到第二次請求。因此必須把 `WorkflowID + ActivityID`（或訂單號）當作 **Idempotency Key** 傳給金流端防重複扣款。

2. **長生命週期 Workflow 與 `Continue-As-New`**：
   - **(a) 原因**：每小時執行一次檢查與計費，一年就有 $24 \times 365 = 8,760$ 輪，每輪產生多筆事件（`TimerStarted`、`TimerFired`、`ActivityTaskScheduled/Started/Completed` 等），兩年下來 Event History 輕鬆突破數萬筆事件與數十 MB。每次 Worker 發生重播都要載入並從頭重跑這幾萬筆事件，導致延遲暴增、記憶體吃滿，最終觸及 Temporal Server 的 Event History 硬上限（預設約 50,000 筆事件）而被強制終止。
   - **(b) 解法**：在迴圈中記錄執行次數（或檢查 SDK 提供的 `workflow.GetInfo(ctx).GetContinueAsNewSuggested()`）。例如每跑完 500 輪，就將目前累積的必要狀態（如 `customerId`、`billingCycle`、`accumulatedUsage`）打包為輸入參數，回傳 `workflow.NewContinueAsNewError(ctx, BillingWorkflow, nextState)`。Temporal Server 會原子性地結束當前 Run、開啟一條 Event History 歸零的全新 Run 接續執行。

3. **線上熱升級與版本相容**：
   - **直接部署的後果**：這 20,000 筆舊訂單在 7 天後被 `TimerFired` 喚醒並進行 Replay 時，新版程式碼在 `Sleep` 之前發出 `ScheduleActivity(SendSmsActivity)`，但舊的 Event History 在同一個位置記的是 `TimerStarted`。兩邊對不上，所有舊訂單都會立刻拋出 **Non-Deterministic Error（NDE）** 並卡死在重試迴圈裡。
   - **安全上線方式**：在插入點包一層版本判斷：
     ~~~go
     v := workflow.GetVersion(ctx, "add-sms-reminder", workflow.DefaultVersion, 1)
     if v == 1 {
         err = workflow.ExecuteActivity(ctx, SendSmsActivity, order).Get(ctx, nil)
     }
     ~~~
     - **舊訂單重播時**：History 裡沒有 `"add-sms-reminder"` 的 Marker 事件，`GetVersion` 會回傳 `DefaultVersion`，安全跳過 `SendSmsActivity`，直接銜接後面的 `TimerFired`。
     - **新訂單執行時**：`GetVersion` 回傳 `1` 並寫入一筆 Marker 事件到 History，正常發送簡訊，未來重播也會穩定拿到 `1`。等 7 天後所有舊訂單都結束，即可移除 `if` 分支保留新邏輯。

</details>
