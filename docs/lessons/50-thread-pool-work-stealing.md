# 第 50 堂：執行緒池、work stealing

> **位置**：第五部分「平行運算應用層」的第二堂。上一堂用 Amdahl 定律算出「最多能快多少」；這堂看實際上**誰把工作分給核心**：執行緒池（thread pool）。Go 的排程器、.NET 的 ThreadPool、Java 的 ForkJoinPool、Rust 的 Tokio，底層都用同一招來解決負載不均：**work stealing（工作竊取）**。它也串起第 1 堂（執行緒）、第 2 堂（排程）、第 8 堂（同步）和第 10 堂（cache）。

## 0. 先公布第 49 堂測驗答案

1. 4 核：S = 1 / (0.2 + 0.8/4) = 1 / 0.4 = **2.5×**；上限 1 / 0.2 = **5×**。若原本 100 秒：4 核是 20 + 20 = 40 秒。升級 16 核：20 + 5 = **25 秒**。循序降到 10%、仍用 4 核：10 + 22.5 = **32.5 秒**。這個例子裡升到 16 核比較快；但把循序降到 10% 也把上限從 5× 提高到 10×，之後加核心的報酬更高（16 核時只要 10 + 5.6 ≈ 15.6 秒）。重點是先算過，而不是憑直覺加機器。
2. 最可能是 **CFS 節流**：Go 1.22 的 `GOMAXPROCS` 預設是主機的 32 核，GC 和多個 goroutine 在多條執行緒上同時跑，很快就把每 100ms 週期 200ms 的 CPU quota 用完，接下來整個容器被暫停到下個週期，所以平均使用率不高，卻有約 100ms 的尖峰。確認：看 `container_cpu_cfs_throttled_periods_total` / `throttled_seconds_total`，或容器內 `cat /sys/fs/cgroup/cpu.stat` 的 `nr_throttled`、`throttled_usec`。修法：設 `GOMAXPROCS=2` 或用 `go.uber.org/automaxprocs`，或升級到 Go 1.25 以上；也可考慮拿掉 CPU limit、只留 request。
3. (a) **並行、沒有平行**：單一事件迴圈輪流處理事件。(b) **兩者都有，主要是平行**：8 個 goroutine 是並行結構，8 核時真的同時計算。(c) **並行**：5 個請求同時在等網路，加速來自「重疊等待時間」，不是平行運算。

## 1. 為什麼需要執行緒池？

最直覺的寫法是「來一個工作就開一條執行緒」。問題有三個：

- **建立成本**：一條 OS 執行緒要配堆疊（Linux 預設常見 8MB 虛擬空間）、核心資料結構，建立和銷毀都要系統呼叫（第 3 堂）。
- **context switch**：執行緒遠多於核心時，大量時間花在切換和 cache 失效（第 2、10 堂）。
- **沒有上限**：流量尖峰時開一萬條執行緒，記憶體先爆。

執行緒池的想法很簡單：**先開好固定幾條執行緒（worker），工作丟進佇列，worker 不斷從佇列拿工作來做。** 把「工作」和「執行工作的執行緒」分開。

```mermaid
flowchart LR
    P1[生產者 / 請求] --> Q[(共享工作佇列)]
    P2[生產者 / 請求] --> Q
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
    Q --> W4[Worker 4]
```

在 Go 裡你常自己寫這個模式：

```go
jobs := make(chan Invoice, 100)   // 有界佇列 = 自帶背壓
var wg sync.WaitGroup
for i := 0; i < 4; i++ {          // 4 個 worker
    wg.Add(1)
    go func() {
        defer wg.Done()
        for inv := range jobs {
            process(inv)
        }
    }()
}
for _, inv := range invoices { jobs <- inv } // 佇列滿了就會阻塞
close(jobs)
wg.Wait()
```

C# 的對應寫法通常不用自己管 worker，而是限制平行度：

```csharp
await Parallel.ForEachAsync(invoices,
    new ParallelOptions { MaxDegreeOfParallelism = 4 },
    async (inv, ct) => await SubmitAsync(inv, ct));
```

## 2. 池子要開多大？

| 工作類型 | 建議大小 | 原因 |
|---|---|---|
| CPU 密集 | 約等於核心數（N 或 N+1） | 再多只是排隊和切換 |
| I/O 密集（阻塞式） | N ×（1 + 等待時間 / 計算時間） | 執行緒大部分時間在等，需要更多條才能把 CPU 填滿 |
| 有外部限制 | 取「對方限制」和上式的較小值 | 例如資料庫連線池 20 條、對方 API 每秒 10 次 |

例：4 核，每個請求計算 10ms、等資料庫 90ms → 4 × (1 + 90/10) = **40 條**。但資料庫連線池只有 20 條的話，開 40 條也只會有 20 條在跑，其餘卡在拿連線。

用 async（C# async/await、Go 的 goroutine 在網路 I/O 時讓出）可以讓少數 OS 執行緒撐住大量 I/O 工作，所以現代執行環境的池子通常就在「核心數」附近，靠執行環境自己調整。

## 3. 共享佇列的問題

只有一條全域佇列時，所有 worker 都要搶同一把鎖（或同一個原子變數）來取工作：

- **鎖競爭**：工作很小（例如每個只要幾微秒）時，搶鎖的時間比做事還久。
- **cache 不友善**：佇列頭在不同核心之間來回彈（第 10 堂的 cache line 彈跳）。
- **局部性差**：工作 A 產生的子工作 B，最好在同一個核心上馬上做，因為 A 剛碰過的資料還在 L1/L2 cache 裡；全域佇列做不到。

## 4. Work stealing：自己的工作自己做，閒了去偷

解法是**每個 worker 有自己的雙端佇列（deque）**：

1. 新產生的工作，推進**自己**的 deque。
2. 自己從 deque 的**同一端（尾端）**拿，像堆疊一樣 **LIFO**：最新的工作資料最熱，cache 命中率高。
3. 自己的 deque 空了，就隨機挑一個別人的 deque，從**另一端（頭端）**偷，**FIFO**：偷走的是最舊、通常最大的工作。
4. 都偷不到，再去看全域佇列，最後才休眠。

```mermaid
flowchart TB
    subgraph W1[Worker 1 忙碌]
        D1["deque：頭 [T1, T2, T3, T4] 尾"]
    end
    subgraph W2[Worker 2 閒置]
        D2["deque：空"]
    end
    W1 -- "自己從尾端拿 T4（LIFO）" --> D1
    W2 -- "從 Worker 1 頭端偷 T1（FIFO）" --> D1
```

為什麼一頭一尾？

- **減少衝突**：擁有者和小偷在 deque 的兩端操作，大多數時候碰不到同一個元素。經典實作（Chase-Lev deque）讓擁有者的 push/pop 幾乎不需要鎖，只有在 deque 剩最後一個元素時才用 CAS（第 11 堂）和小偷競爭。
- **偷大的**：在遞迴分治（例如平行 merge sort）裡，最舊的工作是靠近根的大塊工作，偷一次就能拿到很多事做，偷的次數少。
- **局部性**：擁有者一直做最新、最熱的工作。

關鍵效果是**負載自動平衡**：不必事先知道每個工作多大，誰先做完誰就去幫忙。只有閒著的 worker 才去偷，忙的 worker 幾乎不付同步成本。

## 5. 各家實作

| 執行環境 | 做法 |
|---|---|
| **Go** | 每個 P（處理器，數量 = GOMAXPROCS）有一個本地佇列（256 格）加一個 `runnext` 槽；本地空了就去全域佇列和其他 P 偷，一次偷一半。下一堂細講 GMP。 |
| **.NET ThreadPool** | 有全域佇列，也有每個 worker 的本地佇列。在池子執行緒裡產生的 Task 預設進本地佇列（LIFO），閒的 worker 會偷別人的；`TaskCreationOptions.PreferFairness` 可強制進全域佇列。執行緒數由 hill-climbing 演算法動態調整。 |
| **Java ForkJoinPool** | 每個 worker 一個 deque，`fork()` 推進自己的 deque，`join()` 等待時會去做別的工作而不是乾等；`parallelStream()` 和 `CompletableFuture` 預設用 common pool。 |
| **Rust Tokio** | 多執行緒 runtime 每個 worker 有本地佇列，加上一個 LIFO 槽給最新喚醒的任務，也會互相偷。 |

## 6. 常見坑

- **執行緒池飢餓（thread pool starvation）**：在 C# 裡對 I/O 寫 `.Result`、`.Wait()`（sync over async），會讓池子執行緒卡著等待。流量一大，所有 worker 都在等，而完成那些 I/O 所需的 continuation 又排在同一個池子裡等 worker。CPU 很低，延遲卻爆高。池子雖然會慢慢補執行緒，但跟不上尖峰。解法：**async all the way**；用 `dotnet-counters` 看 `ThreadPool Queue Length` 和 `ThreadPool Thread Count` 確認。
- **池內死結**：固定大小的池子裡，任務 A 同步等待它丟進**同一個池子**的子任務 B；如果所有 worker 都是這種 A，就沒人能執行 B（第 9 堂）。ForkJoin 的 `join()` 會趁等待時幫忙做事，正是為了避免這個問題。
- **無界佇列**：Java 的 `Executors.newFixedThreadPool` 預設搭配無界佇列，生產比消費快時記憶體一路漲。用有界佇列加上拒絕策略或背壓（Go 的有界 channel 天生就是）。
- **在池子裡做長時間阻塞**：一個要跑幾分鐘的工作佔住共用池子的一條執行緒。C# 可用 `TaskCreationOptions.LongRunning` 讓它用專屬執行緒。
- **池子太大反而變慢**：CPU 密集工作開 64 條執行緒跑在 8 核上，只會增加切換和 cache 失效；在容器裡記得對齊 CPU limit（上一堂的 CFS 節流）。

## 7. 連結你的工作

- **ERP 批次提交 MyInvois**：用 Go 的 worker pool 或 C# 的 `Parallel.ForEachAsync` 時，`MaxDegreeOfParallelism` 應該由**對方 API 的速率限制**決定，不是核心數；再加一個 rate limiter（如 `golang.org/x/time/rate`）。
- **AI 文件擷取**：呼叫 Gemini / OpenAI 是 I/O，用 semaphore 控制同時請求數；PDF 轉圖、影像前處理是 CPU 密集，丟到大小約等於核心數的池子。兩種工作**分開兩個池子**，避免 CPU 工作把 I/O 工作餓死。
- **ASP.NET Core / Kestrel**：每個請求都跑在 ThreadPool 上；只要某段程式碼用 `.Result` 卡住，整個服務都可能變慢，這是最常見的「CPU 很閒但很慢」原因之一。
- **Docker / K8s**：.NET 的 `Environment.ProcessorCount` 會看容器 CPU 限制；Go 1.25 前要自己處理 GOMAXPROCS。池子的大小起點都由這個數字決定。

## 8. 一句話總結

**執行緒池把「工作」和「執行緒」分開，限制執行緒數量並重複使用；work stealing 讓每個 worker 用自己的 deque 以 LIFO 做自己的工作、閒時從別人那端以 FIFO 偷最舊的大工作，同時拿到低同步成本、好的 cache 局部性和自動負載平衡。池子大小看工作類型和外部限制，最大的坑是在池子裡阻塞。**

下一堂：**Go goroutine 與 GMP 排程器**，看 Go 怎麼把幾十萬個 goroutine 放到少數 OS 執行緒上跑。

## 9. 小測驗

1. 你要處理 100 張發票，4 個 worker。其中 10 張是大型 PDF，每張 9 秒；其餘 90 張每張 1 秒。(a) 如果用**靜態分配**，每個 worker 依序拿 25 張，而 10 張大 PDF 剛好都在第一份，總共要多久？(b) 改用共享佇列或 work stealing（誰閒誰拿），理論上最少要多久？為什麼實際會接近這個值？
2. 一個 ASP.NET Core 服務在 controller 裡寫 `var data = _http.GetStringAsync(url).Result;`。平時正常，但流量尖峰時 CPU 只有 15%，p99 延遲卻從 200ms 漲到 10 秒以上。發生了什麼事？怎麼確認？怎麼修？
3. Work stealing 裡，為什麼擁有者從 deque 的**尾端**拿（LIFO），小偷卻從**頭端**偷（FIFO）？請至少說出兩個理由。

<details><summary>參考答案</summary>

1. (a) 第一個 worker：10 × 9 + 15 × 1 = **105 秒**；其他三個各 25 秒。總時間由最慢的決定，所以是 **105 秒**，另外三個 worker 有 80 秒在閒著。(b) 總工作量 = 90 + 90 = 180 秒，4 個 worker 平分的下限是 **45 秒**。誰閒誰拿時，忙著做大 PDF 的 worker 不會再接新工作，其他 worker 自動多做小張的，負載自然攤平；若先排大的（或大工作被先偷走），最後只剩 1 秒的小工作收尾，各 worker 完成時間最多差約 1 秒，所以實際會很接近 45 秒。這就是動態分配 / work stealing 不需要事先知道工作大小的好處。
2. **ThreadPool 飢餓**：`.Result` 讓處理請求的池子執行緒卡著等 HTTP 回應（sync over async）。尖峰時所有 worker 都被這樣卡住，而 HTTP 完成後需要執行的 continuation 也要排隊等池子執行緒，池子只能慢慢加執行緒，所以 CPU 很閒、延遲卻爆高。確認：`dotnet-counters monitor -n <程序>` 看 `ThreadPool Queue Length` 持續升高、`ThreadPool Thread Count` 慢慢爬升；或用 `dotnet-stack` / dump 看到大量執行緒停在 `Task.Wait`、`.Result`。修法：**async all the way**，改成 `var data = await _http.GetStringAsync(url);`，controller 方法回傳 `Task<IActionResult>`；調高 `ThreadPool.SetMinThreads` 只是止痛藥。
3. (1) **減少衝突**：擁有者和小偷在兩端操作，平常不會碰到同一個元素，擁有者的 push/pop 幾乎不用鎖，只有剩最後一個元素時才需要 CAS 競爭。(2) **cache 局部性**：擁有者做最新產生的工作，相關資料還在自己核心的 cache 裡。(3) **偷大的**：在分治演算法中，最舊的工作通常是最靠近根的大塊工作，偷一次就能分到很多工作，偷的次數少、同步成本低。(4) 擁有者 LIFO 也讓遞迴工作的 deque 長度保持較小（類似深度優先），記憶體用量較低。

</details>
