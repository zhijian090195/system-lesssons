# 第 52 堂：C# async/await 與 TPL

> **位置**：第五部分「平行運算應用層」的第四堂。上一堂看 Go 用 goroutine（有堆疊的輕量執行緒）把並行做進語言裡；這堂看 .NET 走的另一條路：**編譯器把 async 方法改寫成狀態機，等待時把執行緒還給 ThreadPool**。它用到第 7 堂（epoll/IOCP）、第 49 堂（並行 vs 平行）和第 50 堂（ThreadPool、work stealing）。

## 0. 先公布第 51 堂測驗答案

1. (a) 大約只有 **GOMAXPROCS 條加幾條**（sysmon、備用的 M），個位數到十幾條。`http.Get` 是網路 I/O，socket 是非阻塞的，goroutine 等待時停在 netpoller（epoll）裡，M 不會被卡住，馬上去跑別的 goroutine。(b) 讀一般檔案是**阻塞式系統呼叫**，每個卡在 syscall 的 goroutine 都佔住一條 M；sysmon 把 P 轉給其他 M，沒有閒的就新建，執行緒數一路暴增，超過預設上限 10000 條就崩潰（`program exceeds 10000-thread limit`）。避免：用有界 channel、semaphore 或 `errgroup.SetLimit` 限制同時做檔案 I/O 的數量（例如 16～64）。
2. **Go 1.13**：迴圈裡沒有函式呼叫，協作式搶佔的檢查點永遠不會跑到，它霸住唯一的 P，印 log 的 goroutine **永遠排不到**；GC 要停止全世界時也停不下它，整個程式可能卡住。**Go 1.14+**：有非同步搶佔，sysmon 發現它連續跑超過約 10ms，就送 `SIGURG` 把它停下、放回佇列，log 能正常每秒印出。
3. **goroutine 洩漏**：`ch` 沒有緩衝。逾時後 handler 回傳，沒人再讀 `ch`，背景 goroutine 做完後**永遠卡在 `ch <-`**。跑一天後 `runtime.NumGoroutine()` 和記憶體持續上升，`/debug/pprof/goroutine` 看到大量 goroutine 停在 `chan send`。修法：(1) `make(chan Result, 1)`；(2) 更好的是把 `r.Context()` 或 `context.WithTimeout` 傳進 `callSlowService(ctx)`，逾時就一起取消。

## 1. 兩個問題，兩套工具

先分清楚你要解決的是哪一種（第 49 堂）：

| | **I/O 等待**（呼叫 API、查 DB、讀檔） | **CPU 計算**（PDF 轉圖、壓縮、加密） |
|---|---|---|
| 目標 | 等的時候不要佔著執行緒 → **並行** | 把工作分給多個核心 → **平行** |
| 工具 | `async` / `await`、`Task.WhenAll` | TPL：`Parallel.For`、`Parallel.ForEach`、PLINQ、`Task.Run` |
| 執行緒用量 | 等待中幾乎是 **0 條** | 大約 = CPU 核心數 |

兩者都用 `Task` 表示「一件還沒做完的事」，所以很容易混在一起用錯。

## 2. Task 是什麼？

`Task` / `Task<T>` 是一個**承諾物件**：裡面有狀態（執行中、完成、失敗、取消）、結果或例外，還有一份「完成後要呼叫誰」的 continuation 清單。

重點：**Task 不等於執行緒。** `Task.Delay(1000)` 背後只是一個計時器；`httpClient.GetAsync()` 背後是一個登記在 epoll（Linux）或 IOCP（Windows）上的 socket。等待的這段時間裡，**沒有任何執行緒在等它**。

## 3. async/await 的真面目：狀態機

你寫的：

```csharp
async Task<int> GetLenAsync(string url)
{
    Console.WriteLine("開始");
    string body = await _http.GetStringAsync(url);   // ← 暫停點
    return body.Length;
}
```

編譯器大致改寫成（簡化）：

```csharp
struct GetLenStateMachine : IAsyncStateMachine
{
    public int state;                       // 走到第幾個 await
    public AsyncTaskMethodBuilder<int> builder;
    TaskAwaiter<string> awaiter;            // 區域變數變成欄位

    public void MoveNext()
    {
        if (state == 0) {
            Console.WriteLine("開始");
            awaiter = _http.GetStringAsync(url).GetAwaiter();
            if (!awaiter.IsCompleted) {      // 還沒好 → 登記 continuation，然後 return！
                state = 1;
                builder.AwaitUnsafeOnCompleted(ref awaiter, ref this);
                return;                     // 執行緒被釋放，回去做別的事
            }
        }
        // state == 1：被叫回來時從這裡繼續
        string body = awaiter.GetResult();  // 失敗的話這裡會丟出例外
        builder.SetResult(body.Length);     // 完成回傳的 Task<int>
    }
}
```

三個關鍵：

1. **在第一個「真的要等」的 await 之前，都是同步執行的。** 呼叫者拿到 Task 時，「開始」已經印出來了。
2. **快速路徑**：如果 awaited 的 Task 已經完成（例如快取命中），`IsCompleted` 為 true，直接往下跑，不切換執行緒也不排隊。
3. 區域變數被搬進狀態機的欄位，所以方法「暫停」時不需要保留一個堆疊。這就是 **無堆疊（stackless）協程**；Go 的 goroutine 是**有堆疊（stackful）**的。

## 4. 一次 await 的完整旅程

```mermaid
sequenceDiagram
    participant W as ThreadPool 執行緒 #5
    participant SM as 狀態機
    participant OS as 核心 (epoll/IOCP)
    participant W2 as ThreadPool 執行緒 #9
    W->>SM: MoveNext() state=0
    SM->>OS: 送出 HTTP 請求，socket 登記到 epoll
    SM-->>W: 還沒好，登記 continuation 後 return
    Note over W: #5 回池子處理別的請求
    OS-->>W2: 回應到了（I/O 完成事件）
    W2->>SM: MoveNext() state=1
    SM->>SM: GetResult()、SetResult()
```

注意 await 前後**可能是不同執行緒**（#5 → #9）。所以 await 之後不要依賴 `[ThreadStatic]` 變數；要跟著非同步流程走的資料用 `AsyncLocal<T>`（ASP.NET Core 的 `HttpContext`、OpenTelemetry 的 trace context 就是這樣傳的）。

在 Linux 上，.NET 的 socket 由 `SocketAsyncEngine` 用 **epoll** 監聽，就是第 7 堂和第 51 堂 Go netpoller 的同一招。

## 5. SynchronizationContext 與 ConfigureAwait(false)

await 完成後「回到哪裡繼續」由 **SynchronizationContext** 決定：

- **WPF / WinForms / MAUI**：有 UI context，await 後會回到 **UI 執行緒**，所以可以直接更新畫面。
- **ASP.NET Core、Console app**：**沒有** context，continuation 直接丟到 ThreadPool。
- 舊的 **ASP.NET（.NET Framework）**：有一個請求 context，一次只允許一條執行緒進入。

經典死結（UI 程式或舊 ASP.NET）：

```csharp
void Button_Click(object s, EventArgs e)
{
    var data = LoadAsync().Result;   // ① UI 執行緒被 .Result 卡住
}
async Task<string> LoadAsync()
{
    var r = await _http.GetStringAsync(url); // ② 完成後想「回到 UI 執行緒」繼續
    return r;                                 //    但 UI 執行緒正在 ① 等它 → 互等
}
```

這就是第 9 堂的死結：兩方各自持有對方需要的資源。修法：**一路 async**（`async void Button_Click` + `await`，事件處理器是 `async void` 唯一合理的地方），或在函式庫裡寫 `await ... .ConfigureAwait(false)`，告訴它「不用回到原本的 context」。

在 ASP.NET Core 不會死結，但 `.Result` / `.Wait()` 仍然會造成第 50 堂講的 **ThreadPool 飢餓**。

## 6. TPL：真的要平行計算時

```csharp
// CPU 密集：每頁 PDF 轉圖，分給所有核心
Parallel.ForEach(pages, new ParallelOptions { MaxDegreeOfParallelism = Environment.ProcessorCount },
    page => RenderToPng(page));

// PLINQ
var hashes = files.AsParallel().WithDegreeOfParallelism(4).Select(ComputeSha256).ToList();

// I/O 密集但要限流（.NET 6+）：同時最多 10 個請求
await Parallel.ForEachAsync(invoices, new ParallelOptions { MaxDegreeOfParallelism = 10 },
    async (inv, ct) => await SubmitAsync(inv, ct));
```

TPL 背後是第 50 堂那套：`Parallel.ForEach` 把資料切成區塊，交給 ThreadPool，每條 worker 有本地佇列，閒的會去偷別人的工作。

`Task.Run(() => ...)` 的意思是「把這段同步程式碼丟到 ThreadPool 跑」。使用時機：

- ✅ UI 程式把重計算移出 UI 執行緒。
- ❌ ASP.NET Core 裡 `await Task.Run(() => DoCpuWork())`：本來就在池子執行緒上，換一條池子執行緒只是多一次排隊，沒有好處。
- ❌ `Task.Run(() => SyncHttpCall())`：假非同步，執行緒還是被卡著。
- 會跑很久（幾分鐘、無限迴圈的背景 worker）的工作用 `TaskCreationOptions.LongRunning`，它會開一條專用執行緒，不佔池子。

## 7. 常用組合技

| 需求 | 寫法 |
|---|---|
| 同時呼叫三個服務，全部等完 | `await Task.WhenAll(a, b, c)`（總時間 ≈ 最慢的那個） |
| 逾時 / 誰先回來用誰 | `Task.WhenAny`，或 `await task.WaitAsync(TimeSpan.FromSeconds(2))`（.NET 6+） |
| 取消 | 一路傳 `CancellationToken`，ASP.NET Core 用 `HttpContext.RequestAborted` |
| 限制同時數量 | `SemaphoreSlim.WaitAsync()` + `try/finally Release()`，或 `Parallel.ForEachAsync` |
| 生產者-消費者 | `System.Threading.Channels.Channel<T>`（很像 Go 的 channel） |
| 常常同步完成的熱路徑 | 回傳 `ValueTask<T>` 避免配置，但**只能 await 一次** |

**例外**：`await` 會丟出第一個原始例外；`.Wait()` / `.Result` 會包成 `AggregateException`。`Task.WhenAll` 失敗時，`await` 只給你第一個，全部的例外在回傳 Task 的 `.Exception.InnerExceptions` 裡。

**`async void` 的危險**：沒有 Task 可以 await，例外會直接丟到 context 上，在 ASP.NET Core 或背景服務裡可能讓整個程序崩潰。除了事件處理器，一律回傳 `Task`。

## 8. 和 Go 對照

| | C# async/await | Go goroutine |
|---|---|---|
| 協程類型 | 無堆疊：編譯器產生狀態機 | 有堆疊：每個 G 有自己 2KB 起的堆疊 |
| 暫停點 | 只有 `await` 的地方 | 任何地方（channel、I/O、搶佔） |
| 傳染性 | 有：呼叫 async 的方法通常也要 async（「函式著色」） | 沒有：程式碼看起來是同步的 |
| 排程 | ThreadPool（work stealing）+ SynchronizationContext | GMP 排程器（work stealing） |
| 阻塞呼叫 | 卡住池子執行緒，池子慢慢補 | 卡住 M，sysmon 把 P 轉走 |
| 等待 I/O | epoll / IOCP | netpoller（epoll / kqueue / IOCP） |

兩邊底層幾乎一樣：**少數 OS 執行緒 + 工作佇列 + 偷工作 + 事件通知 I/O**。差別在把「暫停」做在編譯器（C#）還是 runtime（Go）。

## 9. 連結你的工作

- **ERP 後端呼叫 MyInvois / Gemini / OpenAI**：用 `Parallel.ForEachAsync` 或 `SemaphoreSlim` 限制同時數量，配合 `HttpClientFactory`（避免第 15 堂的 socket 耗盡和 TIME_WAIT 堆積）和 Polly 的重試／退避。
- **上傳文件抽取**：OCR 前的 PDF 轉圖是 CPU 工作，用 `Parallel.ForEach` 或丟給背景 `Channel<T>` worker；呼叫模型 API 是 I/O 工作，用 await。不要在 controller 裡用 `Task.Run` 包一個同步 SDK。
- **Docker / K8s**：`Environment.ProcessorCount` 在 .NET 6+ 會讀容器的 CPU limit，所以 `MaxDegreeOfParallelism = Environment.ProcessorCount` 在容器裡也合理；這點和第 51 堂舊版 Go 的 GOMAXPROCS 不同。
- **背景工作**：`BackgroundService.ExecuteAsync` 裡記得處理例外並尊重 `stoppingToken`；從 .NET 6 起，未處理例外預設會讓整個 Host 停掉。

## 10. 一句話總結

**async/await 把方法改寫成狀態機：遇到還沒完成的 Task 就登記 continuation 然後釋放執行緒，I/O 完成時由 epoll/IOCP 叫醒、從 ThreadPool（或 UI context）接著跑；TPL 的 `Parallel` 和 PLINQ 才是把 CPU 工作分給多核心的工具。不要 `.Result`，函式庫用 `ConfigureAwait(false)`，並用 SemaphoreSlim 或 `Parallel.ForEachAsync` 限流。**

下一堂：**Lock-free 資料結構**，看 CAS 怎麼做出不用鎖的佇列和堆疊，以及 ABA 問題。

## 11. 小測驗

1. 下面程式（.NET 6+ Console app，沒有 SynchronizationContext）會依什麼順序印出？`D` 一定和 `A` 在同一條執行緒嗎？如果把 `await Task.Delay(100)` 換成 `await Task.CompletedTask`，順序會變成怎樣？

```csharp
static async Task Main()
{
    Console.WriteLine($"A {Environment.CurrentManagedThreadId}");
    Task t = WorkAsync();
    Console.WriteLine("C");
    await t;
    Console.WriteLine("E");
}
static async Task WorkAsync()
{
    Console.WriteLine("B");
    await Task.Delay(100);
    Console.WriteLine($"D {Environment.CurrentManagedThreadId}");
}
```

2. 你要把 2,000 張發票送到 MyInvois，對方限制同時最多 10 個請求，每次約 500ms。比較三種寫法：(a) `await Task.WhenAll(invoices.Select(SubmitAsync))`；(b) `Parallel.ForEach(invoices, inv => SubmitAsync(inv).Wait())`；(c) `Parallel.ForEachAsync` 加 `MaxDegreeOfParallelism = 10`。各有什麼問題或好處？(c) 理想情況下大約要多久？
3. 一個 WPF 程式在按鈕事件裡寫 `var s = LoadAsync().Result;`，`LoadAsync` 裡 `await _http.GetStringAsync(url)` 沒有加 `ConfigureAwait(false)`。按下去會怎樣？為什麼？給兩種修法。同樣的 `LoadAsync().Result` 放在 ASP.NET Core controller 裡會死結嗎？會有什麼別的問題？

<details><summary>參考答案</summary>

1. 順序是 **A、B、C、D、E**。呼叫 `WorkAsync()` 時，第一個 await 之前同步執行，所以先印 B；`Task.Delay` 還沒完成，WorkAsync 回傳未完成的 Task，Main 繼續印 C；`await t` 讓 Main 也暫停；100ms 後計時器觸發，D 印出，WorkAsync 完成後 Main 的 continuation 才印 E。Console app 沒有 SynchronizationContext，continuation 跑在 ThreadPool 上，所以 **D 不一定（通常不會）和 A 同一條執行緒**。換成 `Task.CompletedTask`：awaiter 的 `IsCompleted` 是 true，走快速路徑直接往下，順序變成 **A、B、D、C、E**，而且 D 和 A 在同一條執行緒。
2. (a) **沒有限流**：2,000 個請求幾乎同時送出，會觸發對方的速率限制（429）或被封鎖，自己這邊也可能撐爆連線池；不佔執行緒是它的優點，但不能直接用。(b) **最差**：用 CPU 平行的工具包 I/O，每條 worker 執行緒在 `.Wait()` 上卡住（sync over async），同時數量由 ThreadPool 決定、不受控，還會造成 ThreadPool 飢餓。(c) **正確**：同時最多 10 個、等待時不佔執行緒，支援 CancellationToken。理想時間約 2000 ÷ 10 × 0.5 秒 = **100 秒**。等價寫法：`SemaphoreSlim(10)` + `Task.WhenAll`。再加上 Polly 對 429/5xx 做重試與退避更穩。
3. **死結，UI 凍結**。`.Result` 讓 UI 執行緒阻塞等待；HTTP 完成後，await 的 continuation 要透過 UI 的 SynchronizationContext 回到 UI 執行緒執行，但 UI 執行緒正在等 `LoadAsync` 完成，兩邊互等。修法：(1) 一路 async：`private async void Button_Click(...) { var s = await LoadAsync(); }`；(2) 在 `LoadAsync`（尤其是函式庫）裡用 `await _http.GetStringAsync(url).ConfigureAwait(false)`，continuation 改在 ThreadPool 跑，就不需要 UI 執行緒（但這只是避開死結，UI 仍然會在等待期間凍結，所以 (1) 才是正解）。**ASP.NET Core 沒有 SynchronizationContext，不會死結**，但每個請求的池子執行緒會被 `.Result` 卡住，流量大時造成 **ThreadPool 飢餓**：CPU 很閒、延遲暴增、`ThreadPool Queue Length` 一直升高。

</details>
