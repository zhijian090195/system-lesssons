# 第 67 堂：分散式追蹤與 OpenTelemetry

> 位置：**進階主題第二組的第一堂**。第 61 堂講的是「一台機器裡」的可觀測性（eBPF、metrics、直方圖），這堂把視角拉到**一個請求穿過好幾個服務**的時候：網路（第 13、22 堂的 HTTP/gRPC）、時鐘（第 37、39 堂）、訊息佇列（第 59 堂）、一致性雜湊（第 62 堂）都會再出現。主題是：**使用者說「結帳好慢」，你怎麼知道慢在十個微服務裡的哪一個？**

## 0. 先公布第 66 堂測驗答案

1. **(a)** 每個 token 的 KV cache = 2（K 和 V）× 32 層 × 8 個 KV head × 128 維 × 2 位元組 = **128KB**。8192 個 token 就是 **1GB**。80GB 扣掉 16GB 權重剩約 64GB，理論上可以同時放約 **64 個**滿 8K 的請求，實際上還要留給 activation 和 CUDA 執行環境，會再少一些。沒有 GQA（32 個 KV head）的話每個 token 是 512KB，只放得下約 16 個。**(b)** decode 每產生一個 token 都要把 16GB 權重從 HBM 讀一遍，但運算量很小，瓶頸在**記憶體頻寬**。批次讓同一次讀進來的權重服務 32 個請求，讀一次產生 32 個 token，所以吞吐量接近 32 倍，單一請求速度幾乎不變，直到運算追上頻寬或 KV cache 塞滿為止。

2. **(a)** 靜態批次要等整批**最慢**的請求做完。其他 7 個在第 50 步就結束了，位置卻**空轉** 1950 步，新請求也要排很久。**continuous batching** 每產生一個 token 就重新排程一次：做完的立刻移出，排隊的馬上補進。**(b)** 大部分請求用不到 4096 個 token，保留卻沒用的是**內部碎片**，連續大區塊的配置與釋放還造成**外部碎片**，舊系統有 60%～80% 的 KV 記憶體被浪費。PagedAttention 借用**虛擬記憶體分頁**（第 4 堂）：固定大小的 block 加上每個請求一張 **block table**，用到才配置。**(c)** **prefix caching**：共用 system prompt 的 KV block，block table 直接指向同一批實體 block，用參考計數管理，要改寫時才 **copy-on-write**（第 5 堂 fork 的 COW）。省下重算 2000 個 token 的 prefill 時間和重複的記憶體。

3. **(a)** 長文件的 **prefill** 是一大塊運算密集的工作，一次做完的那幾百毫秒裡，其他正在 decode 的請求吐不出 token，新請求的 TTFT 也被拉長。解法任選兩種：**chunked prefill**（切成每次 512～2048 個 token，和 decode 混在同一批）、**prefill / decode 分離**、把長文件請求**導到獨立部署**、限制輸入長度或設優先權。**(b)** 量 **TTFT**（第一個字多快出來）和 **TPOT / ITL**（之後每個字的間隔），都要看 **p50 / p95 / p99**。平均值會把少數卡好幾秒的尾端延遲蓋掉，而且總延遲會隨輸出長度變化，拆開才知道問題在 prefill 還是 decode。

## 1. 問題：log 和 metrics 為什麼不夠

假設你的電商系統長這樣：前端呼叫 API Gateway，Gateway 呼叫 Order 服務（Go），Order 再呼叫 Inventory（C#）、Payment（Go），最後把「訂單已建立」丟進 Kafka，由 Notification 服務寄信。

使用者抱怨「下單有時候要 3 秒」。你手上有：

- **Metrics**（第 61 堂）：每個服務的 p99 延遲。你看到 Gateway 的 p99 是 3 秒，Order 也是 3 秒，Inventory 和 Payment 看起來都還好。到底是誰慢？metrics 只告訴你**整體分佈**，看不出**某一個請求**的路徑。
- **Logs**：每個服務各自寫 log，分散在五個 Pod 裡。要把同一張訂單的 log 串起來，你得自己用時間和訂單編號去猜，而且不同機器的時鐘不一樣準（第 37 堂）。

缺的是一條把「**同一個請求**在所有服務裡做的事」串起來的線。這就是**分散式追蹤（distributed tracing）**。Google 在 2010 年的 **Dapper** 論文把做法定型，後來有 Zipkin、Jaeger，現在統一成 **OpenTelemetry（OTel）** 標準。

## 2. 核心概念：Trace、Span、Context

- **Span**：一段有開始和結束的工作。例如「Order 服務處理 POST /orders」或「Inventory 執行一條 SQL」。每個 span 記錄：名稱、開始時間、持續時間、**attributes**（鍵值對，例如 http.status_code=200、db.system=postgresql）、**events**（span 中途發生的事，例如例外）、**status**（OK / Error）。
- **Trace**：同一個請求產生的所有 span 組成的一棵**樹**。
- **trace_id**：16 位元組的隨機 ID，整棵樹共用同一個。
- **span_id**：8 位元組，每個 span 自己的 ID。
- **parent_span_id**：指向父 span，這樣才能還原成樹。

一個 trace 畫出來就是常見的「瀑布圖」：

~~~mermaid
gantt
    title trace_id = 4bf92f...（POST /orders，共 3.0 秒）
    dateFormat x
    axisFormat %S.%L s
    section Gateway
    POST /orders            :0, 3000
    section Order (Go)
    CreateOrder             :20, 2970
    section Inventory (C#)
    ReserveStock            :40, 180
    SQL UPDATE stock        :60, 150
    section Payment (Go)
    Charge                  :200, 2700
    呼叫銀行 API 重試 3 次 :220, 2650
    section Kafka
    produce order.created   :2910, 2940
~~~

一眼就看得出來：慢的是 Payment 呼叫銀行 API，而且**重試了三次**。這是 metrics 和 log 很難直接告訴你的。

## 3. 關鍵機制：Context Propagation（上下文傳遞）

整個分散式追蹤最核心的一件事：**trace_id 和目前的 span_id 怎麼從一個服務傳到下一個？**

分兩段：

### 3.1 行程內：跟著呼叫鏈走

- **Go**：放在 context.Context 裡。這也是為什麼 Go 的慣例是每個函式第一個參數都收 ctx，你在第 51 堂看到的 goroutine 之間，就是靠把 ctx 傳下去來帶著 trace。
- **C#**：.NET 內建 System.Diagnostics.**Activity**，它其實就是 OTel 的 span。目前的 Activity 存在 **AsyncLocal** 裡，所以 await 之後換了執行緒（第 52 堂）也還找得到。

### 3.2 跨行程：塞進網路訊息的標頭

W3C 定了一個標準 HTTP 標頭 **traceparent**：

~~~
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             版本 └──────── trace_id (32 hex) ──────┘ └ parent span_id ┘ └旗標
~~~

最後的 01 代表「這個 trace 被取樣了，請記錄」。另外還有 **tracestate** 標頭給各家廠商放自己的資料，以及 **baggage** 標頭讓你帶業務資訊（例如 tenant_id）一路往下傳。

- HTTP：放在 header。
- gRPC：放在 metadata（底層也是 HTTP/2 header，第 22 堂）。
- Kafka：放在**訊息的 headers**（第 59 堂），消費者讀出來接上。

流程：

~~~mermaid
sequenceDiagram
    participant O as Order (Go)
    participant P as Payment (Go)
    O->>O: 開 span A（trace_id=T）
    O->>P: HTTP POST /charge<br/>traceparent: 00-T-A-01
    P->>P: 從 header 取出 T 和 A<br/>開 span B，parent=A
    P-->>O: 200 OK
    Note over O,P: 兩邊各自把 span 送到 Collector，<br/>Collector/後端用 trace_id 拼成一棵樹
~~~

注意：**span 不是跟著請求一起傳的**，只有 ID 在傳。每個服務各自把自己的 span 非同步送出去，後端再用 trace_id 把它們拼起來。這讓追蹤對請求本身的影響很小。

**最常見的坑：鏈子斷了。** 只要中間有一個環節沒傳 context，trace 就斷成兩棵樹。例如：

- Go 裡用 context.Background() 開新的 goroutine，而不是傳入原本的 ctx。
- 用自己寫的 HTTP client，沒有套上自動插樁（instrumentation）。
- Kafka 消費者沒有從訊息 header 取出 traceparent。

## 4. OpenTelemetry 的架構

OTel 不是一個資料庫或 UI，它是一套**標準 + SDK + 傳輸協定 + Collector**，目標是「插樁寫一次，後端隨便換」。

~~~mermaid
flowchart LR
    subgraph App["你的服務"]
      API["OTel API<br/>（程式碼呼叫這層）"] --> SDK["OTel SDK<br/>取樣、批次、資源屬性"]
      SDK --> EXP["OTLP Exporter"]
    end
    EXP -- "OTLP<br/>gRPC :4317 / HTTP :4318" --> COL
    subgraph COL["OTel Collector"]
      R[Receivers] --> PR["Processors<br/>batch、過濾、取樣、去敏"] --> E[Exporters]
    end
    E --> J[(Jaeger / Grafana Tempo)]
    E --> M[(Prometheus)]
    E --> L[(Loki / 雲端廠商)]
~~~

- **API / SDK**：API 是你程式碼依賴的介面，SDK 是實作。沒裝 SDK 時 API 什麼都不做，成本接近零，所以函式庫作者可以放心插樁。
- **自動插樁**：ASP.NET Core、HttpClient、gRPC、Go 的 net/http（otelhttp）、database/sql 都有現成套件，裝上就自動產生 span 並傳遞 traceparent。
- **BatchSpanProcessor**：span 結束後先放進記憶體佇列，累積一批再送。佇列滿了就**丟掉**而不是阻塞你的請求，這是刻意的取捨：觀測系統壞掉不能拖垮業務。
- **OTLP**：OTel 自己的傳輸格式（protobuf），traces、metrics、logs 都用它。
- **Collector**：通常跑成 Docker 容器或 Kubernetes 的 sidecar / DaemonSet。好處是應用程式只要知道「送到 localhost:4317」，後端要換 Jaeger、Tempo 還是雲端廠商，改 Collector 設定就好，不用重新部署所有服務。

### Go 範例

~~~go
var tracer = otel.Tracer("order-service")

func CreateOrder(ctx context.Context, req OrderReq) error {
    ctx, span := tracer.Start(ctx, "CreateOrder")
    defer span.End()
    span.SetAttributes(attribute.Int("order.items", len(req.Items)))

    if err := reserveStock(ctx, req); err != nil { // 一定要傳 ctx 下去
        span.RecordError(err)
        span.SetStatus(codes.Error, "reserve failed")
        return err
    }
    return charge(ctx, req)
}

// HTTP client 套上 otelhttp，就會自動開 client span 並注入 traceparent
var client = &http.Client{Transport: otelhttp.NewTransport(http.DefaultTransport)}
~~~

### C# 範例

~~~csharp
static readonly ActivitySource Source = new("Inventory");

public async Task ReserveAsync(Order o)
{
    using var activity = Source.StartActivity("ReserveStock"); // = 開一個 span
    activity?.SetTag("order.id", o.Id);
    await _db.ExecuteAsync(...);   // await 之後 Activity.Current 仍然正確（AsyncLocal）
}
~~~

在 Program.cs 裡用 AddOpenTelemetry().WithTracing(...) 加上 AddAspNetCoreInstrumentation、AddHttpClientInstrumentation、AddOtlpExporter，進來和出去的 HTTP 就都會自動追蹤。

## 5. 取樣（Sampling）：不可能每個都記

一個每秒 1 萬個請求、每個請求 30 個 span 的系統，每秒就是 30 萬個 span，全存下來又貴又沒必要。

| 方式 | 在哪裡決定 | 優點 | 缺點 |
|---|---|---|---|
| **Head-based**（頭部取樣） | 根 span 開始時，例如 TraceIdRatioBased(0.05) 只留 5% | 簡單、成本低；決定寫在 traceparent 的旗標裡，下游照著做（ParentBased），整棵樹一致 | 決定時還不知道這個請求會不會出錯或變慢，**錯誤和慢請求可能剛好被丟掉** |
| **Tail-based**（尾部取樣） | Collector 收齊整個 trace 後再決定，例如「有錯誤的全留、超過 1 秒的全留、其他留 1%」 | 留下真正有價值的 trace | Collector 要把 span **暫存在記憶體**等 trace 結束（例如 10 秒），而且**同一個 trace 的所有 span 必須送到同一台 Collector** |

最後那一點很有意思：多台 Collector 時，前面要先放一層用 **trace_id 做一致性雜湊**的負載平衡（OTel 的 loadbalancing exporter），這正是第 62 堂的一致性雜湊，加減 Collector 時只有一小部分 trace 換手。

## 6. 跟 metrics、logs 串起來

三種訊號的威力在於能互相跳轉：

- **Logs 帶 trace_id**：在 log 裡印出 trace_id 和 span_id（Go 的 slog、.NET 的 ILogger 都有整合），在 Grafana 看到一行錯誤 log，點一下就跳到整個 trace。
- **Exemplars**：在 metrics 直方圖的某個桶子裡附上一個 trace_id 範例。你在 p99 的尖峰上點一下，就看到**一個真的落在 p99 的請求**長什麼樣子。
- **Span metrics**：Collector 也可以從 span 直接算出 RED 指標（Rate、Errors、Duration）。

## 7. 幾個進階但實務常遇到的問題

**時鐘偏差。** 每個 span 的時間是各自機器的時鐘量的（第 37 堂），所以有時會看到子 span 比父 span 早開始。後端通常用父子關係（因果，第 39 堂的 happened-before）做校正，而不是完全相信時間戳。**同一台機器內的持續時間**是可靠的，跨機器的絕對時間要打折扣。

**非同步訊息：parent 還是 link？** 訂單服務把訊息丟進 Kafka，Notification 可能 5 分鐘後才處理，甚至一次批次處理 100 則來自不同 trace 的訊息。這時用 **span link**（「我跟那個 span 有關係，但不是它的子工作」）比較合適，不然一個 trace 會被拉成 5 分鐘長、或者一個 span 有 100 個父親。

**基數與隱私。** span attributes 不要放信用卡號、密碼、完整 email；可以在 Collector 的 processor 統一刪除或雜湊。attributes 的值很多樣沒關係（trace 本來就是逐筆存），但如果拿 span 去算 metrics，像 user_id 這種**高基數**欄位就不能當 metric 標籤。

**成本。** 插樁本身很便宜（幾微秒），貴的是**存和查**。這就是為什麼 Grafana Tempo 這類後端只依 trace_id 建索引，把 span 便宜地存在物件儲存（第 64 堂的 S3）上。

## 8. 在 Docker 上 5 分鐘試玩

~~~bash
docker run -d --name jaeger \
  -p 16686:16686 -p 4317:4317 -p 4318:4318 \
  jaegertracing/all-in-one:latest
~~~

新版 Jaeger 直接收 OTLP。把你的服務的環境變數設成 OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317、OTEL_SERVICE_NAME=order-service，打幾個請求，開 http://localhost:16686 就能看到瀑布圖。正式環境再在中間加上 Collector。

## 9. 重點整理

1. **Trace** 是一個請求跨服務的 span 樹；**span** 有開始、持續時間、attributes、events、status，用 trace_id + parent_span_id 拼成樹。
2. **Context propagation** 是核心：行程內靠 Go 的 context.Context / .NET 的 Activity（AsyncLocal），跨行程靠 W3C **traceparent** 標頭（HTTP、gRPC metadata、Kafka headers）。只傳 ID，span 各自非同步送出。
3. **OpenTelemetry** = API + SDK + OTLP + Collector，插樁一次、後端可換；Batch processor 佇列滿了寧可丟資料也不阻塞業務。
4. **Head 取樣**便宜但可能丟掉錯誤；**tail 取樣**留下有價值的 trace，但要暫存並用 trace_id 一致性雜湊把同一 trace 送到同一台 Collector。
5. 用 trace_id 把 logs、metrics（exemplars）、traces 串起來；跨機器時間有偏差，以因果關係為準；非同步批次用 span link。

## 10. 小測驗（答案下一堂公布）

1. 你在 Go 的 Order 服務裡寫了 go sendAuditLog(context.Background(), order)，在 C# 的 Inventory 裡則是自己 new 了一個沒有經過 IHttpClientFactory 的 HttpClient 去呼叫第三方 API，而且沒有啟用 HttpClient 插樁。**(a)** 在 Jaeger 上分別會看到什麼現象？**(b)** 各要怎麼改？

2. 你的系統用 head-based 取樣 1%。某天 Payment 有 0.5% 的請求會失敗，客服收到很多投訴，但你在 Jaeger 裡幾乎找不到失敗的 trace。**(a)** 為什麼？**(b)** 改用 tail-based 取樣後，你部署了 3 台 Collector 放在一般的 round-robin 負載平衡器後面，發現很多 trace 只有一半的 span，或者明明有錯卻沒被留下來。為什麼？要怎麼修？

3. 你看到一個 trace：Payment 的子 span「呼叫銀行 API」的開始時間，竟然比它的父 span「Charge」還早 15 毫秒，兩個 span 分別在 Payment 服務和一個 sidecar 代理（不同機器）上記錄。**(a)** 這代表程式有 bug 嗎？可能原因是什麼？**(b)** 為什麼 span 的「持續時間」通常仍然可信？

<details><summary>參考答案</summary>

1. **(a)** Go 那邊：context.Background() 是一個全新、空的 context，裡面沒有目前的 span，所以 sendAuditLog 裡開的 span 會變成**另一個 trace 的根**，在 Jaeger 上看到一個孤立的小 trace，和原本的下單 trace 對不起來。C# 那邊：沒有插樁的 HttpClient 不會開 client span，也不會注入 traceparent，所以在原本的 trace 裡**看不到呼叫第三方 API 的那段**，ReserveStock 的時間裡有一大塊「空白」，你不知道時間花在哪；如果第三方也有追蹤，它那邊會是另一棵獨立的樹。**(b)** Go：把原本的 ctx 傳進去。如果背景工作會比請求活得久、不希望被請求取消連帶取消，用 context.WithoutCancel(ctx)（Go 1.21+），保留 trace 資訊但不繼承取消；或者開新 trace 但用 **span link** 指回原本的 span。C#：改用 IHttpClientFactory（AddHttpClient）建立 HttpClient，並在 OTel 設定加上 AddHttpClientInstrumentation()，就會自動開 client span 並帶上 traceparent。

2. **(a)** head-based 取樣在**請求一開始**就決定留不留，那時還不知道它會失敗。失敗的請求只占 0.5%，再乘上 1% 的取樣率，每 100 萬個請求只有大約 50 個失敗的 trace 被留下，隨機分散，很難找到，而且可能剛好不包含客戶抱怨的那幾筆。**(b)** tail-based 取樣要在**同一台 Collector**上看到整個 trace 的所有 span 才能判斷「這個 trace 有沒有錯」。round-robin 會把同一個 trace 的 span 隨機分給 3 台，每台都只看到一部分：有錯誤的那個 span 可能在 A 台，A 台決定留下，但 B、C 台手上的 span 沒看到錯誤而丟掉，所以 trace 殘缺或錯誤沒被留下。修法：前面加一層 Collector 使用 **loadbalancing exporter**，以 **trace_id 做一致性雜湊**（第 62 堂）路由，保證同一個 trace 的 span 都落到同一台做 tail 取樣的 Collector；並把等待時間（decision_wait）設得比大部分 trace 的長度長一點。

3. **(a)** 不一定是程式 bug。兩個 span 的時間戳是**不同機器各自的時鐘**記的，機器之間有**時鐘偏差**（第 37 堂，NTP 也只能做到毫秒級，甚至更差），15 毫秒的偏差很常見。因果上子 span 一定在父 span 之後發生（第 39 堂的 happened-before），所以應該相信父子關係而不是時間戳；很多後端（如 Jaeger）會做 clock skew 調整，把子 span 平移到父 span 的範圍內。另一個可能是 sidecar 在請求真正送出前就開始計時。**(b)** 持續時間 = 同一台機器上結束時間減開始時間，用的是同一個時鐘，偏差會互相抵消；而且 SDK 通常用**單調時鐘**（monotonic clock）量經過的時間，不受 NTP 調整或時鐘跳動影響，所以「這段花了多久」是可信的，只有「跨機器比較誰先誰後」才不可信。

</details>
