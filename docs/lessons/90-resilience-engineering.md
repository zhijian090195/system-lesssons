# 第 90 堂：系統韌性工程（Backpressure、Load Shedding、混沌工程、灰度發布）

> **整體架構定位**：這堂課站在**作業系統與網路佇列（第 7 堂 I/O 模型、第 16 堂 TCP 壅塞控制、第 21 堂負載平衡）**、**可觀測性（第 67 堂分散式追蹤）**與**防護設計（第 77 堂限流與熔斷）**之上，回答大型線上系統最殘酷的問題：**當流量瞬間暴衝、下游變慢，或我們自己推了一個有 Bug 的版本上線時，如何讓系統「優雅降級」而不是全線雪崩？**

---

## 一、為什麼系統會雪崩？Little's Law 與「亞穩態故障」

在第 77 堂我們學過限流、重試與熔斷，但真實生產環境最常發生的災難，往往不是某台機器突然斷電，而是**「只是變慢了一點點，接著整個叢集就再也起不來了」**——這在系統工程裡叫做 **亞穩態故障（Metastable Failure）**。

理解它的鑰匙，是排隊理論裡最經典的 **利特爾法則（Little's Law）**：

$$L = \lambda \times W$$

- $L$：系統內**同時處理中（In-flight）**的請求數量（並發度）。
- $\lambda$：每秒湧入的請求速率（Throughput，例如 1,000 req/s）。
- $W$：每個請求在系統內停留的平均時間（Latency，包含**排隊等待 + 實際處理**）。

假設你的 Go 或 C# API 服務平時每秒收 1,000 個請求，平均耗時 50ms，那麼同一時間卡在記憶體裡的請求只有 $L = 1000 \times 0.05 = 50$ 個，輕鬆寫意。

現在假設下游資料庫做了一次慢查詢或網路抖動，讓處理時間 $W$ 突然拉長到 5 秒：
1. 同時滯留在系統裡的請求數 $L$ 瞬間膨脹 100 倍，變成 **5,000 個**。
2. 如果你的佇列沒設上限（Unbounded Queue），5,000 個請求會吃光記憶體、Go goroutine / .NET ThreadPool 暴增、GC 停頓拉長（第 81 堂），讓 $W$ 進一步惡化到 15 秒。
3. 更致命的是，呼叫端等了 3 秒覺得逾時，開始自動**重試（Retry）**，讓原本 1,000 req/s 的流量膨脹成 3,000 req/s。
4. 就算幾分鐘後資料庫恢復正常，系統裡積壓的龐大佇列與重試風暴仍會持續把 CPU 與連線池塞滿——**誘因已經消失，系統卻卡在「壞掉的穩態」裡自己好不起來**，最後只能靠人工重啟或切流量救火。

~~~mermaid
flowchart LR
    A["下游短暫變慢<br/>(Latency 上升)"] --> B["無界佇列迅速堆積<br/>(L = λ × W 暴增)"]
    B --> C["記憶體/執行緒/連線池耗盡<br/>GC 停頓惡化"]
    C --> D["上游請求逾時<br/>觸發重試風暴 (λ 翻倍)"]
    D --> B
    style B fill:#fde8e8,stroke:#e02424
    style D fill:#fde8e8,stroke:#e02424
~~~

要打破這個惡性循環，必須在系統邊界建立兩道防線：**對內用背壓（Backpressure）**，**對外用主動卸載（Load Shedding）**。

---

## 二、背壓（Backpressure）：把下游的極限「頂回」上游

**背壓**的核心概念非常直白：**消費者處理不過來時，不要硬吞進無界佇列，而是透過有界緩衝區（Bounded Buffer）把阻力反向傳導給生產者，迫使上游降速。**

其實你早在第 16 堂的 **TCP 流量控制（Receive Window）** 就看過背壓：接收端的核心緩衝區快滿時，會在 ACK 封包裡回報 `rwnd = 0`，發送端就乖乖停下來等，而不會把記憶體灌爆。

在應用層（Go 與 C#）實作背壓，最關鍵的原則是**消滅所有無界佇列**：

- **Go 實務**：
  - 用**有容量上限的 Buffered Channel**（例如 `jobs := make(chan Job, 100)`），當 channel 滿了，送資料的 goroutine 就會自然阻塞，或配合 `select` + `ctx.Done()` 放棄。
  - 用 `golang.org/x/sync/errgroup` 的 `g.SetLimit(32)` 限制同時執行的背景任務數，避免瞬間開出十萬個 goroutine 把資料庫打穿。
- **C# / .NET 實務**：
  - 使用 `System.Threading.Channels` 的 `Channel.CreateBounded<T>(new BoundedChannelOptions(100) { FullMode = BoundedChannelFullMode.Wait })`，讓 `WriteAsync` 在滿載時非同步等待，完全不佔用執行緒池。
- **事件驅動 / 串流實務**：
  - Kafka 消費者天然是 **Pull（拉取）模式**（第 59 堂），處理完這批才去 poll 下一批，這就是最標準的跨服務背壓。

---

## 三、主動卸載（Load Shedding）：為了救活 90%，果斷拒絕最後 10%

背壓對「內部服務之間」非常有效，但當上游是**真實人類用戶的瀏覽器或 App** 時，你沒辦法對全球十萬支手機施加背壓——請求還是會一直打進來。

這時候，你必須啟動 **主動卸載（Load Shedding）**：在請求剛進入 API Gateway 或服務入口、還沒花掉昂貴的 CPU 與 DB 查詢前，偵測到系統已逼近承載上限，就**立刻回傳 `503 Service Unavailable` 或 `429 Too Many Requests`**。

> **和第 77 堂「靜態限流（Rate Limiting）」有什麼不同？**
> - **限流（Rate Limiting）**：是「業務配額」角度（例如每個 API Key 每分鐘最多 600 次），保護系統不被單一惡意或失控客戶打爆。
> - **主動卸載（Load Shedding）**：是「自我生存」角度，看的是**服務當下的真實健康度（並發數、排隊延遲、CPU 飽和度）**。就算所有用戶都合規，只要資料庫變慢導致承載力掉了一半，就必須立刻卸載，保住還能處理的那一半請求在 SLA 內完成。

### 實務上讓 Load Shedding 更聰明的 4 個關鍵設計

1. **優先級卸載（Priority Shedding）**：
   把請求分級（例如 `P0 結帳付款`、`P1 瀏覽商品`、`P2 推薦猜你喜歡/日誌上報`）。當負載超過 80%，先丟 `P2`；超過 90% 再丟 `P1`，死守 `P0` 核心交易不中斷。
2. **LIFO + CoDel（Controlled Delay）取代盲目 FIFO**：
   傳統佇列是先進先出（FIFO）。但在高負載下，排在隊頭最久的請求，可能已經等了 5 秒、**用戶早就關掉網頁或逾時了**！如果你還傻傻按 FIFO 處理它，等於把寶貴的 CPU 全浪費在「已死請求」上，接著後面每個請求也都超時，全軍覆沒。
   改用 **LIFO（後進先出）** 或 **CoDel（追蹤佇列最舊元素的等待時間，只要超過門檻就直接丟棄過期請求）**，能讓最新進來的請求立刻被處理並成功回應，把有效吞吐量（Goodput）救回來。
3. **自適應並發控制（Adaptive Concurrency Limiting）**：
   靜態設定「最大並發 200」很難維護——機器升規或查詢變慢，這個數字就不準了。Netflix 開源的 `concurrency-limits` 借鏡 TCP 壅塞控制（AIMD / TCP Vegas / Gradient 演算法）：**只要目前延遲接近基準最小延遲，就慢慢調高並發上限；一旦偵測到排隊延遲拉長，就立刻乘性縮小上限**，自動貼合系統當下的真實極限。
4. **期限傳遞（Deadline Propagation）**：
   如果 API Gateway 只剩 200ms 就要向用戶逾時回錯，一定要把剩餘的 Deadline 放進 gRPC 的 `grpc-timeout` Header（Go 用 `context.WithDeadline`，C# 用 `CancellationTokenSource(remaining)`）一路往下傳。當下游服務收到請求時發現 Deadline 已經過期，**直接放棄執行**，絕不做無用功。

下面是一段 Go 服務入口結合「有界並發信號量 + 優先級卸載 + Deadline 檢查」的精簡示範：

```go
// 以 buffered channel 當作並發槽位（Semaphore），避免無界堆積
var inflight = make(chan struct{}, 200)

func loadShedMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// 1. 若呼叫端傳來的剩餘期限已過，直接放棄，不做白工
		if r.Context().Err() != nil {
			http.Error(w, "deadline exceeded", http.StatusGatewayTimeout)
			return
		}

		// 2. 負載超過 80% 時，優先卸載低優先級請求（例如推薦、分析事件）
		if r.Header.Get("X-Priority") == "low" && len(inflight) > 160 {
			w.Header().Set("Retry-After", "2")
			http.Error(w, "shedding low-priority load", http.StatusServiceUnavailable)
			return
		}

		// 3. 嘗試取得並發槽位；滿載時不排隊，立刻快速失敗（Fail Fast）
		select {
		case inflight <- struct{}{}:
			defer func() { <-inflight }()
			next.ServeHTTP(w, r)
		default:
			w.Header().Set("Retry-After", "5")
			http.Error(w, "server overloaded", http.StatusServiceUnavailable)
		}
	})
}
```

在 C# / .NET 8+ 裡，內建的 `System.Threading.RateLimiting` 也能直接用 `ConcurrencyLimiter`（把 `QueueLimit` 設為 `0` 或極小值，並搭配 `QueueProcessingOrder.NewestFirst` 即 LIFO）達成同樣的快速卸載效果。

~~~mermaid
flowchart TB
    Req["湧入請求 3,000 req/s"] --> Gate{"入口 Load Shedding<br/>檢查 Deadline 與並發槽位"}
    Gate -->|"超載 / 低優先級 / 已過期"| Drop["快速拒絕 503 / 429<br/>(耗時 < 1ms，不進業務層)"]
    Gate -->|"在承載上限內 (1,000 req/s)"| Worker["核心處理層<br/>維持穩定 P99 延遲"]
    Worker -->|"保護下穩定完成"| OK["有效吞吐量 Goodput 維持高檔"]
    style Drop fill:#fef3c7,stroke:#d97706
    style OK fill:#def7ec,stroke:#057a55
~~~

---

## 四、灰度發布與漸進式交付（Progressive Delivery）

統計各大雲端廠商的事故報告，**超過 60% 的線上故障不是硬體壞掉，而是「我們自己剛剛部署了新版本」**。再強的測試環境也複製不了真實線上的資料分布與流量形狀，因此韌性工程的核心之一是：**把每次發布的「爆炸半徑（Blast Radius）」壓到最小，且出事能秒級自動回滾。**

| 發布策略 | 運作方式 | 優點 | 風險與成本 |
| :--- | :--- | :--- | :--- |
| **Rolling Update（滾動更新）** | K8s 預設：逐批把舊 Pod 換成新 Pod | 資源成本最低、設定最簡單 | 新舊版本同時存在；若沒配監控，壞版本會默默換完 100% |
| **Blue-Green（藍綠部署）** | 同時開一套完整新環境（綠），驗證完把負載平衡器一次切過去 | 回滾極快（切回藍即可），沒有新舊混跑問題 | 發布瞬間需要 **2 倍機器資源**；一次切 100% 流量風險仍高 |
| **Canary Release（金絲雀發布）** | 先導 **1% → 5% → 25% → 100%** 真實流量到新版本，每階段驗證指標 | 爆炸半徑極小，能用真實流量抓出隱蔽 Bug | 需要 L7 流量切分（Nginx/Envoy/Istio）與自動化指標判讀 |
| **Shadow / Dark Launch（影子流量）** | 複製一份線上請求非同步打給新版本，**回應直接丟棄不給用戶** | 對用戶 **0 影響**，適合驗證重構或效能壓測 | 必須小心避免副作用（例如不能真的扣款或重複寫正式 DB） |

### 現代實務：自動化金絲雀分析（ACA）+ 單元化架構（Cell-Based Architecture）

在 Kubernetes 搭配 **Argo Rollouts** 或 **Flagger**（以及 Cloudflare Workers 的 Gradual Deployments）時，金絲雀發布早已不是工程師手動盯 Grafana：

~~~mermaid
flowchart LR
    Deploy["部署新版本 v2<br/>(初始流量 5%)"] --> Metric{"自動指標分析 (3~5 分鐘)<br/>對比 v1 vs v2:<br/>5xx 錯誤率 / P99 延遲 / CPU"}
    Metric -->|"指標異常 (例如 5xx > 1%)"| Rollback["自動秒級回滾<br/>100% 切回 v1 + 發告警"]
    Metric -->|"指標健康"| Promote["逐步放量<br/>5% → 25% → 50% → 100%"]
    Promote -->|"未達 100%"| Metric
    Promote -->|"達 100%"| Done["發布完成，下線 v1"]
    style Rollback fill:#fde8e8,stroke:#e02424
    style Done fill:#def7ec,stroke:#057a55
~~~

更進一步，像 AWS、Slack、Stripe 這類超大型系統會採用 **Cell-Based Architecture（單元化架構）**：把整個後端（API + 快取 + 資料庫）切成許多互相完全獨立的「小單元（Cell）」，每個 Cell 只服務 5%～10% 的租戶。發布時一次只升級一個 Cell，就算遇到最糟的資料庫遷移失誤或記憶體洩漏，**爆炸半徑也被物理鎖死在單一 Cell 內，其餘 90% 用戶完全不受影響**。

---

## 五、混沌工程（Chaos Engineering）：在災難來臨前先打疫苗

很多人聽到「混沌工程」，會以為就是像 Netflix 當年的 Chaos Monkey 一樣，上班時間隨便把生產機器的 Pod 殺掉看大家驚慌失措。**這是完全錯誤的誤解。**

混沌工程的本質是一套**嚴謹的科學實驗方法**，目標是在**可控的爆炸半徑**裡，主動把那些「我們以為有防禦、其實根本沒生效」的隱藏弱點挖出來（例如：設了 Circuit Breaker 卻忘了設底層 HTTP Client Timeout、備援 Redis 切換時連線池沒清掉、告警規則根本沒觸發）。

### 一個標準混沌實驗的 4 個步驟

1. **定義穩態（Steady State）**：
   先決定什麼叫「系統健康」，而且必須用**業務與用戶感受的指標**（例如「每秒結帳成功數維持基準 99% 以上、P99 延遲 < 300ms」），而不是只看 CPU 使用率。
2. **提出假設（Hypothesis）**：
   例如：「如果支付風控微服務的回應延遲突然增加 800ms，我們的訂單服務應該會觸發降級規則（改走本地快取白名單），結帳成功率仍維持在 99.5% 以上。」
3. **注入真實世界的故障（最小爆炸半徑）**：
   不要一上來就打爆全站！先從 Staging 環境或生產環境的單一 Canary Pod / 1% 測試帳號開始：
   - **網路層故障**：用 Linux 內建的 `tc netem` 注入 500ms 延遲或 5% 封包遺失，模擬跨可用區（AZ）網路抖動。
   - **基礎設施故障**：在 Kubernetes 用 **Chaos Mesh** 或 **LitmusChaos** 隨機殺 Pod、填滿磁碟、限縮 cgroup CPU（第 12 堂）或模擬 DNS 解析逾時。
   - **應用層故障**：在 Envoy / Istio（第 75 堂）的 VirtualService 設定 HTTP Fault Injection，只對帶有 `x-chaos-test: true` Header 的請求回傳 `503`。
4. **驗證假設、修復弱點並持續自動化**：
   如果實驗推翻了假設（例如系統真的因為少了 timeout 而執行緒耗盡），**這正是這場實驗最大的價值——你在白天全員清醒時抓出了一場半夜三點的 P0 大事故**。修好後，把這個實驗納入定期 **GameDay（故障演練日）** 或 CI/CD 持續驗證，避免幾個月後有人改程式碼又不小心把防線拆掉。

---

## 六、今日小測驗（共 3 題）

1. **Little's Law 與 FIFO vs LIFO 卸載**：
   你的 Go API 服務平時接收 500 req/s，平均處理時間 40ms。某天外部金流閘道故障，導致 API 處理時間拉長到 4 秒，且每個前端客戶端在等待 2 秒後就會主動斷線重試。
   - (a) 請用 **Little's Law** 估算：在還沒算入重試的情況下，服務內同時滯留的請求數 $L$ 會從原本的幾個暴增到幾個？
   - (b) 如果入口佇列採用傳統 **FIFO** 排隊，而不是 **LIFO / CoDel + 主動卸載**，為什麼會導致「CPU 100% 滿載，但用戶實際拿到的成功回應數（Goodput）卻幾乎歸零」？

2. **Backpressure 與 Load Shedding 的選型**：
   你在設計一個電商系統，有兩條資料流：
   - **路徑 A**：用戶透過手機 App 按下「結帳」呼叫 API Gateway → 訂單服務。
   - **路徑 B**：訂單服務把事件寫進 Kafka，下游的報表分析 Worker 從 Kafka 讀取並寫入 ClickHouse（第 88 堂）。
   請問這兩條路徑在面對瞬間 10 倍流量尖峰時，哪一條應該優先靠 **Backpressure（背壓）** 消化，哪一條必須靠 **Load Shedding（主動卸載）+ 優先級分級** 保護？為什麼？

3. **灰度發布與混沌工程實務**：
   團隊剛完成一次核心結帳服務重構，準備上線，同時想在正式環境驗證「當 Redis 快取叢集突然斷線時，系統能否平滑降級改查 PostgreSQL 而不崩潰」。
   - (a) 在 **Blue-Green**、**Canary**、**Shadow Traffic** 三種發布策略中，你會如何組合使用來把上線風險壓到最低？使用 Shadow Traffic 時對「結帳」這種會寫入資料庫的請求有什麼致命陷阱要注意？
   - (b) 如果要做「Redis 斷線」的混沌實驗，應該如何設計**穩態指標**與**爆炸半徑控制**，才不會把演練變成真正的線上事故？

<details><summary>參考答案</summary>

1. **Little's Law 與 FIFO vs LIFO 卸載**：
   - **(a)** 依據 $L = \lambda \times W$：
     - 平時：$L = 500 \times 0.04 = 20$ 個並發請求。
     - 故障後：$L = 500 \times 4 = 2,000$ 個並發請求（瞬間暴增 **100 倍**，這還不包含客戶端 2 秒逾時後湧入的重試流量）。
   - **(b)** 採用 FIFO 時，每個新進來的請求都要排在長長的隊伍尾端，輪到它被處理時往往已經排隊超過 2 秒——**發起請求的客戶端早就逾時斷線了**。結果伺服器把 100% 的 CPU 與資料庫資源全部浪費在處理「已經沒人在等的過期請求」上，而排在後面的新請求也因此被迫等到逾時，形成「忙得要死卻零產出（Zero Goodput）」的雪崩。改用 **LIFO / CoDel** 丟棄已過期請求、搭配 **Load Shedding** 快速拒絕超載流量並傳遞 **Deadline**，才能把算力集中給「還來得及在 2 秒內回應」的新請求。

2. **Backpressure 與 Load Shedding 的選型**：
   - **路徑 B（Kafka → 報表 Worker → ClickHouse）適合 Backpressure**：報表分析屬於非同步背景處理，Kafka 本身就是高吞吐的持久化緩衝區，且採用 Pull 模式。當 ClickHouse 寫入變慢時，Worker 只要放慢 `poll()` 速度、保持有界記憶體緩衝，把背壓留在 Kafka Topic 裡慢慢消化即可，完全不需要丟棄資料。
   - **路徑 A（手機 App → API Gateway → 訂單服務）必須用 Load Shedding + 優先級分級**：系統無法對外部數十萬名人類用戶施加背壓，而且同步結帳有嚴格的延遲上限。當負載逼近極限時，必須在入口先卸載低優先級流量（如推薦、商品評價、埋點日誌），把有限的並發槽位與連線池全部留給高優先級的「結帳」請求；若連結帳也超過承載極限，則快速回傳 `503` 保護系統不進入亞穩態雪崩。

3. **灰度發布與混沌工程實務**：
   - **(a) 發布策略組合與 Shadow Traffic 陷阱**：
     - 可先用 **Shadow Traffic** 驗證新版本的查詢/計算邏輯與效能表現，確認沒有 panic 或記憶體洩漏後，再透過 **Canary Release（1% → 5% → 25% → 100%）** 搭配自動化指標分析與自動回滾逐步放量。
     - **致命陷阱**：Shadow Traffic 是把線上真實請求「複製一份」打到新版本。結帳屬於**有副作用（Side-effect）的寫入操作**，如果直接把複製的請求打進新版本，可能會造成**重複扣款、重複扣庫存或污染正式資料庫**。因此 Shadow 環境必須將所有寫入與外部金流呼叫導向隔離的 Sandbox / Mock 端點，或只針對唯讀路徑（如計價、查詢）做影子流量測試。
   - **(b) 混沌實驗的穩態與爆炸半徑**：
     - **穩態指標**：不應只看系統存活，而要看**結帳 API 成功率（如 > 99.9%）、P99 延遲（如 < 500ms）以及 PostgreSQL 的 CPU / 連線數是否仍在安全水位內**（避免 Redis 斷線後發生快取擊穿把 DB 打爆）。
     - **爆炸半徑控制**：切勿一開始就在正式環境拔掉整個 Redis 叢集！應先在 Staging 跑通，進正式環境時只針對**單一 Canary Pod 或帶有特定測試 Header（如 `x-chaos-test: true`）的 1% 流量**，透過 Envoy/Chaos Mesh 注入 Redis 連線逾時或拒絕連線錯誤；同時預先備好一鍵中止開關（Abort Condition），一旦資料庫連線數或 5xx 錯誤率超過紅線立刻自動停止實驗。

</details>
