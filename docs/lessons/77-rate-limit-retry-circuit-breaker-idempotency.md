# 第 77 堂：限流、重試、熔斷與冪等設計

> 位置：**進階主題第三組的第五堂**，屬於「網路通訊」和「分散式系統」的交界。前面學過 TCP 壅塞控制（第 16 堂）、負載平衡（第 21 堂）、gRPC（第 22 堂）、2PC（第 36 堂）、Kafka（第 59 堂）、Envoy（第 75 堂）。這堂回答一個問題：**下游會慢、會壞、會回不了話，上游要怎麼保護自己，又不把下游打死？** 四個工具：限流、重試、熔斷、冪等。

## 0. 先公布第 76 堂測驗答案（重點版）

1. **8 核、load 24、CPU 85% idle**：Linux 的 load average 也算 **D 狀態**（卡在磁碟、NFS 的不可中斷睡眠）的任務，所以多半是 I/O 卡住。用 `vmstat 1`（看 b、wa）、`iostat -xz 1`（看 await、%util）、`ps -eo state,pid,cmd | grep '^D'`、`/proc/pressure/io`、`dmesg -T` 確認。
2. **火焰圖看錯了**：x 軸**不是時間**，同一層照字母排序；塔的**高度只是呼叫深度**。要看**寬度**，特別是頂端沒被蓋住的寬平台。想看時間順序用 `go tool trace` 或 flame chart。
3. **.NET 在容器裡一片 [unknown]**：JIT 產生的程式碼沒有符號表，要設 `DOTNET_PerfMapEnabled=1` 讓它寫出 `/tmp/perf-<PID>.map`，並處理容器 PID 和檔案系統不同的問題，或直接用 `dotnet-trace`。**p99 週期性飆高**先查 cgroup **CPU 節流**（`cpu.stat` 的 `nr_throttled`），再對照 GC 暫停和執行緒池佇列。

（完整答案在第 76 堂檔尾。）

## 1. 一個真實會發生的災難：重試風暴

想像這條呼叫鏈：

~~~mermaid
flowchart LR
  U[使用者 App] --> G[API Gateway]
  G --> O[Order 服務]
  O --> P[Payment 服務]
  P --> DB[(資料庫)]
~~~

某天資料庫變慢，Payment 回應從 50ms 變成 3 秒。接著發生：

1. Order 的 HTTP client 超時設 2 秒，**超時了就重試 3 次**。
2. Gateway 等 Order 也超時，**也重試 3 次**。
3. 使用者看到轉圈圈，**手動按重新整理**。

一個請求到了資料庫變成 3 × 3 × 2 = **18 倍**。資料庫本來只是慢，現在被打到完全死掉。這叫 **retry storm（重試風暴）**，也是大部分大型故障的劇本：**不是第一個錯誤殺死系統，是大家「好心」的重試殺死系統。**

還有第二個問題：Payment 其實**已經扣款成功**，只是回應來不及送回來。Order 一重試，**使用者被扣兩次錢**。

這堂的四個工具就是分別解決這些問題：

| 工具 | 解決什麼 | 站在哪一邊 |
|---|---|---|
| 限流 Rate limiting | 不讓別人把我打死 | 服務端（被呼叫方） |
| 重試 Retry | 暫時性錯誤自動恢復 | 呼叫方 |
| 熔斷 Circuit breaker | 下游壞了就別再打它 | 呼叫方 |
| 冪等 Idempotency | 重試不會造成重複副作用 | 服務端 |

## 2. 限流：四種演算法

### 2.1 固定視窗（Fixed window）

每分鐘最多 100 次，用一個計數器，每分鐘歸零。Redis 寫法就是 `INCR key` + `EXPIRE key 60`。

缺點：**邊界突波**。12:00:59 打 100 次、12:01:00 再打 100 次，兩秒內 200 次，全部通過。

### 2.2 滑動視窗（Sliding window）

- **滑動日誌**：記住每次請求的時間戳，數「過去 60 秒」有幾個。精確但吃記憶體（Redis 用 sorted set）。
- **滑動計數器**：用「上一個視窗計數 × 重疊比例 + 這個視窗計數」近似。例如現在是這分鐘的第 15 秒，上一分鐘 80 次、這分鐘 30 次，估計值 = 80 × 0.75 + 30 = 90。Cloudflare 就是用這種近似，誤差很小、只要兩個數字。

### 2.3 Token bucket（令牌桶）—— 最常用

~~~mermaid
flowchart TB
  R[每秒補 10 個令牌] --> B[桶子 容量 50]
  Q[請求進來] --> C{桶裡有令牌嗎}
  B --> C
  C -->|有 拿走一個| OK[放行]
  C -->|沒有| NO[拒絕 429 或排隊]
~~~

兩個參數：**補充速率 r**（長期平均）和**桶容量 b**（允許的突發量）。閒置一陣子後桶是滿的，可以一口氣放行 50 個，之後降回每秒 10 個。

實作不需要真的有計時器在「補令牌」，只要記住 **上次時間** 和 **剩餘令牌**，每次請求時算：

~~~go
// 懶惰補充：請求來的時候才算該補多少
now := time.Now()
tokens = min(capacity, tokens + rate*now.Sub(last).Seconds())
last = now
if tokens >= 1 { tokens--; allow() } else { reject() }
~~~

Go 標準擴充套件 `golang.org/x/time/rate` 就是 token bucket：`rate.NewLimiter(10, 50)`，然後 `limiter.Allow()` 或 `limiter.Wait(ctx)`。
.NET 7 以後內建 `System.Threading.RateLimiting`，ASP.NET Core 有 `AddRateLimiter`，提供 FixedWindow、SlidingWindow、TokenBucket、Concurrency 四種。AWS API Gateway 的「rate / burst」設定，也就是這兩個參數。

### 2.4 Leaky bucket（漏桶）

請求先進佇列，以**固定速率**流出。輸出非常平滑，但不允許突發。Nginx 的 `limit_req` 本質上就是漏桶（加 `burst=` 參數是允許在佇列裡排隊的量）。

### 2.5 分散式限流

10 台 API 伺服器，每台各自限 100/s，總共就是 1000/s，而且負載平衡不均時會失準。常見做法：

- **集中式**：Redis + Lua 腳本做原子的 token bucket（一次 round trip 完成「讀、算、寫」）。精確但每個請求多一次 Redis 呼叫。
- **本地 + 定期同步**：每台拿總額度的一部分，定期回報調整。Envoy 有 local rate limit（本地）和 global rate limit service（集中）兩種。
- **在邊緣做**：Cloudflare、API Gateway 先擋掉，不讓流量進到你的服務。

### 2.6 限流的另一種：限並發（Concurrency limit）

「每秒幾次」不是唯一的量。很多時候真正的資源是**同時在處理的數量**（執行緒、DB 連線）。這就是第 8 堂的 semaphore：同時最多 50 個在跑，第 51 個排隊或拒絕。**Little's Law**：並發數 = 吞吐量 × 延遲。下游延遲從 50ms 變 3 秒，同樣 100 QPS 的並發數從 5 暴增到 300，連線池瞬間耗盡。所以**限並發比限 QPS 更能自動適應下游變慢**。Netflix 的 adaptive concurrency limits 甚至參考 TCP 壅塞控制（第 16 堂），根據延遲自動調整上限。

被限流時要回什麼？HTTP 用 **429 Too Many Requests**，加上 `Retry-After` 標頭告訴對方多久後再來；gRPC 用 `RESOURCE_EXHAUSTED`。

## 3. 重試：要重試，但要「有禮貌」地重試

### 3.1 什麼可以重試？

- **可以**：連線被拒、超時、503、429（照 Retry-After）、gRPC `UNAVAILABLE`。
- **不可以**：400、401、403、404、422 這類「你的請求本身就錯」的錯誤，重試一萬次也不會成功。
- **要小心**：超時。超時代表「不知道對方有沒有做」，非冪等的操作（扣款、寄信）重試可能重複執行，這就是第 5 節冪等要解決的。

### 3.2 指數退避 + 抖動（Exponential backoff + jitter）

固定每 1 秒重試，1000 個客戶端在同一秒失敗，就會在同一秒一起重試，形成一波又一波的尖峰（thundering herd）。

- **指數退避**：等待 base × 2^n，例如 100ms、200ms、400ms、800ms，設一個上限。
- **抖動**：在等待時間上加隨機。AWS 建議的 **full jitter**：`sleep = random(0, min(cap, base * 2^n))`。把大家的重試打散，下游壓力變平滑。

~~~mermaid
flowchart LR
  A[失敗] --> B{可重試嗎}
  B -->|否| F[直接回錯誤]
  B -->|是| C{次數或預算用完了嗎}
  C -->|是| F
  C -->|否| D[等 random 0 到 base 乘 2 的 n 次方]
  D --> E[重試]
  E --> A
~~~

### 3.3 重試預算與只在一層重試

回到開頭的 18 倍放大。解法：

1. **只在一層重試**：通常是最靠近失敗點的那一層，或最外層，但**不要每層都重試**。
2. **重試預算（retry budget）**：重試量不得超過正常請求量的例如 10%。下游真的壞了，大部分請求就直接失敗，而不是全部變成三倍。gRPC 的 retry policy 和 Envoy 的 `retry_budget` 都支援。
3. **截止時間傳遞（deadline propagation）**：使用者總共只願意等 3 秒，那每一層都要知道「剩下多少時間」。Go 的 `context.WithTimeout` 一路傳下去、gRPC 會自動把 deadline 放進 metadata 傳到下游。剩 100ms 就不要再發一個需要 2 秒的重試了。C# 對應的是一路傳 `CancellationToken`。

### 3.4 Hedged request（對沖請求）

反過來的技巧：為了壓 p99，請求發出後 p95 時間還沒回來，就**再發一份**給另一台副本，誰先回就用誰，另一個取消。Google 的論文《The Tail at Scale》提出的。代價是多一點負載，只適合**唯讀或冪等**的請求。

## 4. 熔斷：下游壞了，就別再打它

電路的保險絲：電流太大就斷開，保護整棟房子。軟體版本是一個**三狀態的狀態機**：

~~~mermaid
stateDiagram-v2
  [*] --> Closed
  Closed --> Open: 失敗率超過門檻 例如 10 秒內 50%
  Open --> HalfOpen: 冷卻時間到 例如 30 秒
  HalfOpen --> Closed: 試探請求成功
  HalfOpen --> Open: 試探請求失敗
~~~

- **Closed（閉合，正常）**：請求照常通過，同時統計失敗率（通常用滑動視窗，並要求最少樣本數，避免 2 次失敗 1 次就跳）。
- **Open（斷開）**：**直接失敗，不呼叫下游**（fail fast）。呼叫方立即拿到錯誤，可以走降級邏輯；下游得到喘息時間恢復。
- **Half-Open（半開）**：冷卻後放少量試探請求。成功就回到 Closed，失敗就再 Open。

為什麼 fail fast 很重要？因為等待超時本身會**佔住資源**。每個請求卡 3 秒等超時，執行緒池、連線池、goroutine 全部被吃光，結果**一個下游壞掉，拖垮整個上游**（cascading failure）。熔斷把「等 3 秒才失敗」變成「1 毫秒就失敗」。

**降級（fallback）** 要事先設計：推薦服務掛了就顯示熱門商品；匯率服務掛了就用快取的昨天匯率；但**扣款服務掛了不能假裝成功**，只能明確告訴使用者稍後再試。

### 艙壁隔離（Bulkhead）

熔斷的好朋友。船身分成多個密封艙，一艙進水不會沉船。軟體上就是**每個下游一個獨立的連線池或執行緒池**：呼叫推薦服務最多用 20 個連線，呼叫付款服務另外 50 個。推薦服務卡住，最多卡死那 20 個，付款照常。Kubernetes 的 resource limits、第 12 堂的 cgroup，也是同一個概念在不同層次。

### 實務工具

- **C#**：**Polly**（.NET 8 起的 `Microsoft.Extensions.Http.Resilience` 就是建在 Polly v8 上），`AddStandardResilienceHandler()` 一行就幫 HttpClient 加上限並發、總超時、重試（指數退避加抖動）、熔斷、單次嘗試超時。
- **Go**：`sony/gobreaker`、`failsafe-go`；重試常用 `cenkalti/backoff`。
- **Service mesh（第 75 堂）**：Envoy 的 outlier detection（自動把連續 5xx 的實例踢出負載平衡池）和 circuit breakers（其實是限並發、限待處理請求），讓你**不改程式碼**就有這些能力。但注意：mesh 和程式碼兩邊都設重試，又回到放大問題。

## 5. 冪等：讓重試變安全

**冪等（idempotent）**：做一次和做 N 次，結果一樣。

- 天生冪等：`GET`、`PUT /users/1 {name: "A"}`（設成某個值）、`DELETE /orders/9`。
- 不冪等：`POST /payments`（建立一筆新扣款）、`UPDATE balance = balance - 100`。

網路只能保證 **at-least-once**（至少一次）或 **at-most-once**（最多一次），想要「效果上剛好一次（effectively exactly-once）」，公式是：

> **at-least-once 傳遞 + 冪等處理 = 效果上剛好一次**

這在第 59 堂 Kafka 和第 71 堂 Flink 也出現過。

### 5.1 Idempotency Key 模式（Stripe 的做法）

客戶端為每一個「業務操作」產生一個唯一 ID（UUID），放在標頭 `Idempotency-Key: 7f3a...`。**重試時用同一個 key**。

~~~mermaid
sequenceDiagram
  participant C as Order 服務
  participant P as Payment 服務
  participant DB as 資料庫
  C->>P: POST /payments  Key=K1
  P->>DB: INSERT idem_keys K1 狀態 processing
  P->>DB: 扣款 並把結果寫入 K1
  P--xC: 回應在網路上遺失
  C->>P: 重試 POST /payments  Key=K1
  P->>DB: 查 K1 已完成
  P-->>C: 直接回傳上次存的結果 不再扣款
~~~

實作重點：

1. **唯一約束**：`idempotency_keys(key PRIMARY KEY, request_hash, status, response, created_at)`。靠資料庫的 unique constraint 擋住**兩個重試同時到達**的競態，不要用「先 SELECT 沒有再 INSERT」（那是第 29 堂的 check-then-act 競態）。
2. **同一筆交易**：寫 key 和做業務變更放在**同一個資料庫交易**（第 28 堂 ACID）。不然扣款成功但 key 沒寫入，重試又扣一次。
3. **處理中的狀態**：第二個請求來時第一個還在跑，回 409 或讓它等，不要再執行一次。
4. **比對請求內容**：同一個 key 但金額不同，代表客戶端寫錯了，要回錯誤，而不是回舊結果。
5. **保存期限**：key 不用永遠存，Stripe 保留 24 小時。

### 5.2 其他冪等手法

- **自然唯一鍵**：訂單號、`(user_id, coupon_id)` 加 unique index，重複插入直接失敗，視為成功。
- **條件更新 / 樂觀鎖**：`UPDATE orders SET status='paid', version=6 WHERE id=9 AND version=5`，影響 0 筆就代表已經處理過。這是第 31 堂 MVCC 思維的應用版。
- **把增量變成設定值**：不要 `balance -= 100`，改成記一筆帶唯一 ID 的帳務流水（ledger），餘額由流水算出。
- **消費者去重**：Kafka consumer 處理訊息時，把 message ID 和業務變更寫在同一個交易裡（inbox 模式），重送的訊息查到已處理就跳過。

## 6. 把四個工具串起來：一個呼叫的完整防護

~~~mermaid
flowchart LR
  REQ[請求 帶 deadline 和 Idempotency-Key] --> BH[艙壁 這個下游專用連線池]
  BH --> CB{熔斷器 Open 嗎}
  CB -->|Open| FB[降級或快速失敗]
  CB -->|Closed 或 HalfOpen| RT[重試 指數退避加抖動 加預算]
  RT --> TO[單次超時]
  TO --> DS[下游服務]
  DS --> RL{下游限流}
  RL -->|超過| R429[429 加 Retry-After]
  RL -->|通過| IDEM[冪等檢查後執行]
~~~

順序有講究：**總超時**包在最外面（整件事最多多久）、**重試**包在**熔斷**外面還是裡面都有人做，常見是「重試在外、熔斷在內」，這樣熔斷打開時重試立刻拿到失敗，不會傻等；**單次超時**在最裡面。Polly 的 standard handler 就是這個順序：rate limiter → total timeout → retry → circuit breaker → attempt timeout。

### 和你熟悉的東西連起來

- **雲端**：AWS SDK 內建指數退避加抖動的重試（standard / adaptive 模式），adaptive 模式甚至在客戶端做 token bucket 限流。SQS 是 at-least-once，所以 Lambda 消費者**一定要冪等**。
- **Docker / Kubernetes**：readiness probe 失敗就把 Pod 移出 Service，等於基礎設施層的熔斷；`restartPolicy` 的 CrashLoopBackOff 本身就是指數退避（10s、20s、40s…最多 5 分鐘）。
- **你做的 ERP / MyInvois 串接**：呼叫政府 API 提交電子發票，超時了不能盲目重送，否則可能重複開票。要用你自己系統的唯一單號當冪等依據，先查詢該單號狀態再決定要不要重送，並遵守對方回傳的 429 與限流規定。

## 7. 一句話總結

- **限流**保護自己：token bucket 管速率、semaphore 管並發，超過就回 429。
- **重試**要有禮貌：只重試暫時性錯誤、指數退避加抖動、只在一層重試、有預算、尊重 deadline。
- **熔斷**是止血：下游壞了就 fail fast，給它時間恢復，並用艙壁隔離故障範圍。
- **冪等**讓重試安全：Idempotency Key + 唯一約束 + 同一交易。

下一堂（第 78 堂）是進階第三組的最後一堂：**時序資料庫（Prometheus TSDB、壓縮）**，上完會提議下一組主題。

## 小測驗

1. 你的 API 用 token bucket 限流，設定 rate = 100/s、capacity = 500。伺服器閒置了 10 分鐘後，突然在 1 秒內湧入 800 個請求。(a) 這 1 秒大約有多少請求被放行？(b) 如果你希望「絕對不能有任何突發，每秒嚴格 100 個平均流出」，要改成哪種演算法或怎麼調參數？

2. 一個 Go 服務呼叫下游時，用 `for i := 0; i < 5; i++ { resp, err := http.Post(...); if err == nil { break }; time.Sleep(time.Second) }` 做重試，呼叫的是「建立訂單」API。請指出至少三個問題，並說明怎麼改。

3. 推薦服務偶爾變慢（從 30ms 變 5 秒），每次發生時，整個商品頁 API（同時呼叫推薦、庫存、價格三個服務）都跟著逾時，連庫存和價格也受影響。(a) 為什麼一個服務慢會拖垮其他服務的呼叫？(b) 你會用這堂的哪些工具、怎麼組合來修？

<details><summary>參考答案</summary>

1. **(a)** 閒置 10 分鐘，桶早就補滿到容量 500。湧入時先一口氣消耗 500 個令牌，這 1 秒內還會再補 100 個，所以大約放行 **600 個**，其餘約 200 個被拒（429）或排隊。**(b)** 改用 **leaky bucket（漏桶）**，以固定速率每秒 100 個流出，多的進佇列或丟棄；或者繼續用 token bucket 但把 **capacity 設成 1**（或很小），等於不允許突發。Nginx 的 `limit_req` 不加 `burst` 就接近這種效果。

2. 問題至少有：
   - **非冪等的 POST 盲目重試**：「建立訂單」超時時可能已經建立成功，重試會建出重複訂單。要加 `Idempotency-Key`（同一個業務操作重試都用同一個 key），由下游用唯一約束去重。
   - **不分錯誤類型**：`err == nil` 只代表有收到 HTTP 回應，4xx、5xx 都當成功跳出；而真正的網路錯誤卻不分可不可重試。要檢查狀態碼：只重試連線錯誤、超時、503、429，400/422 這類直接回錯。
   - **固定間隔 1 秒、沒有抖動**：大量客戶端會同步重試形成尖峰。改成指數退避 + full jitter（例如 `cenkalti/backoff`），429 時遵守 `Retry-After`。
   - **沒有超時與 deadline**：`http.Post` 用預設 client，沒有逾時，可能永遠卡住；也沒有 `context`，上游已放棄還在重試。要用設好 `Timeout` 的 `http.Client` 和 `http.NewRequestWithContext`，每次重試前檢查 `ctx.Err()` 和剩餘時間，`time.Sleep` 改成 `select` 同時等 `ctx.Done()`。
   - **沒關 Body、沒有重試預算或熔斷**：失敗回應的 `resp.Body` 沒 `Close()` 會洩漏連線；5 次重試在下游故障時把負載放大 5 倍，應該加重試預算或熔斷器。

3. **(a)** 因為三個呼叫**共用資源**：同一個 HTTP 連線池、同一個執行緒池（或請求處理的並發上限），而且商品頁整體要等最慢的那個回來。推薦服務變成 5 秒，依 Little's Law 同樣 QPS 下卡住的並發數暴增 100 多倍，連線池與工作執行緒被推薦呼叫吃光，庫存和價格的呼叫排不到資源而跟著逾時，形成連鎖故障。**(b)** 組合：
   - **艙壁**：推薦、庫存、價格各用獨立連線池或並發上限（.NET 每個下游一個具名 HttpClient 搭 resilience handler；Go 每個下游一個 semaphore），推薦卡住只卡自己的額度。
   - **單次超時**：推薦是非必要功能，給它很短的超時（例如 200ms）。
   - **熔斷器**：推薦失敗率高時直接 Open，fail fast，不再浪費資源等它。
   - **降級**：推薦失敗就回熱門商品或空清單，商品頁照常顯示庫存和價格。
   - **並行呼叫加總 deadline**：三個服務並行呼叫（Go 的 errgroup、C# 的 `Task.WhenAll`），整頁有總截止時間；推薦的錯誤不讓整頁失敗。
   - 推薦是唯讀的，也可以考慮在 p95 時發 hedged request 壓尾延遲，但要先確定下游還有餘力。

</details>
