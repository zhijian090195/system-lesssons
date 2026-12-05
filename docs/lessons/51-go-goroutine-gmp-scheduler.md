# 第 51 堂：Go goroutine 與 GMP 排程器

> **位置**：第五部分「平行運算應用層」的第三堂。上一堂講執行緒池和 work stealing；這堂看 Go runtime 怎麼把這套做進語言裡：**幾十萬個 goroutine 跑在少數 OS 執行緒上**。它是第 1 堂（執行緒）、第 2 堂（排程）、第 3 堂（系統呼叫）、第 7 堂（epoll）和第 50 堂（work stealing）的合體。

## 0. 先公布第 50 堂測驗答案

1. (a) 第一個 worker：10 × 9 + 15 × 1 = **105 秒**；其他三個各 25 秒。總時間看最慢的那個，所以是 **105 秒**，另外三個 worker 有 80 秒在閒著。(b) 總工作量 = 90 + 90 = 180 秒，4 個 worker 平分的下限是 **45 秒**。誰閒誰拿時，忙著做大 PDF 的 worker 不會再接新工作，其他 worker 自動多做小張的，負載自然攤平；最後只剩 1 秒的小工作收尾，各 worker 完成時間最多差約 1 秒，所以會很接近 45 秒（大工作越早被拿走越好）。動態分配不需要事先知道工作大小。
2. **ThreadPool 飢餓**：`.Result` 讓處理請求的池子執行緒卡著等 HTTP 回應（sync over async）。尖峰時所有 worker 都被卡住，而 HTTP 完成後要跑的 continuation 也要排隊等池子執行緒，池子只能慢慢加執行緒，所以 CPU 很閒、延遲卻爆高。確認：`dotnet-counters monitor -n <程序>` 看 `ThreadPool Queue Length` 持續升高、`ThreadPool Thread Count` 慢慢爬；或用 `dotnet-stack` / dump 看到大量執行緒停在 `Task.Wait`、`.Result`。修法：**async all the way**，改成 `var data = await _http.GetStringAsync(url);`，controller 回傳 `Task<IActionResult>`；調高 `ThreadPool.SetMinThreads` 只是止痛藥。
3. (1) **減少衝突**：擁有者和小偷在兩端操作，平常不碰同一個元素，擁有者的 push/pop 幾乎不用鎖，只有剩最後一個元素時才要 CAS 競爭。(2) **cache 局部性**：擁有者做最新產生的工作，相關資料還在自己核心的 cache 裡。(3) **偷大的**：分治演算法裡最舊的工作通常最靠近根、是大塊工作，偷一次就分到很多，偷的次數少、同步成本低。(4) 擁有者 LIFO 類似深度優先，deque 長度和記憶體用量較小。

## 1. 為什麼不直接用 OS 執行緒？

| | OS 執行緒 | goroutine |
|---|---|---|
| 堆疊 | 固定，Linux 常見 8MB 虛擬空間 | 起始 **2KB**，不夠時 runtime 複製到更大的堆疊（可長到 1GB 上限） |
| 建立 / 銷毀 | 系統呼叫（`clone`），微秒級 | runtime 內配置一個結構，約數百奈秒 |
| 切換 | 進核心、存全部暫存器、可能換 TLB 上下文 | 在使用者態換幾個暫存器（PC、SP 等），不進核心 |
| 排程者 | 核心（CFS，第 2 堂） | Go runtime |

所以開 10 萬條 OS 執行緒會吃光記憶體，但開 10 萬個 goroutine 通常只要幾百 MB 以內。代價是 Go 要**自己寫一個排程器**，把 goroutine 分給執行緒。這就是 M:N 模型：M 個 goroutine 對應 N 條 OS 執行緒。

## 2. G、M、P 三個角色

- **G（goroutine）**：要做的工作。裡面有自己的堆疊、程式計數器、狀態（可執行、執行中、等待中…）。
- **M（machine）**：一條真正的 **OS 執行緒**。只有 M 能執行程式碼。
- **P（processor）**：「執行 Go 程式碼的許可證」，數量 = `GOMAXPROCS`（預設等於可用 CPU 數）。每個 P 帶著一個**本地執行佇列**（最多 256 個 G）、一個 `runnext` 槽，還有記憶體配置用的快取（mcache）。

規則只有一條：**M 必須拿到一個 P，才能執行 G。** 所以同時在跑 Go 程式碼的執行緒最多就是 GOMAXPROCS 條；M 的總數可以更多（有些卡在系統呼叫裡）。

```mermaid
flowchart TB
    GQ[(全域執行佇列)]
    subgraph P0[P0]
      LQ0[(本地佇列 G G G)]
    end
    subgraph P1[P1]
      LQ1[(本地佇列 G)]
    end
    M0[M0 / OS 執行緒] -->|持有| P0
    M1[M1 / OS 執行緒] -->|持有| P1
    M2[M2 卡在 syscall<br/>沒有 P] -.-> S[(核心)]
    LQ0 -. 被偷一半 .-> LQ1
    GQ --> P0
    GQ --> P1
    NP[netpoller<br/>epoll / kqueue] -->|I/O 就緒的 G| GQ
```

為什麼要多一個 P，不讓 M 直接拿佇列？早期的 Go（1.0）就是只有 G 和 M，大家共用一個全域佇列加一把大鎖，核心一多就卡在搶鎖。Go 1.1 加入 P，把佇列和快取分到每個 P 上，正是上一堂「每個 worker 一個本地佇列」的做法。而且 M 卡在系統呼叫時，**P 可以被拿走交給別的 M**，佇列裡的工作不會跟著一起卡住。

## 3. 排程器怎麼找下一個 G

當 M 上的 G 結束或停下來，它找下一個 G 的順序大致是（runtime 裡的 `findRunnable`）：

1. **`runnext`**：剛被這個 G 喚醒的 G 優先（例如剛透過 channel 送資料給它的接收者），資料還熱在 cache 裡。
2. **本地佇列**（FIFO）。
3. **全域佇列**。另外每執行 61 次排程就先看一下全域佇列，避免它被餓死。
4. **netpoller**：問 epoll 有沒有已經就緒的網路 I/O，把等它的 G 叫醒。
5. **偷**：隨機挑別的 P，**偷它本地佇列的一半**。
6. 都沒有：這條 M 把 P 還回去、自己睡覺。

為了讓新工作很快被接手，runtime 會讓少數閒著的 M 「**自旋**」（spinning）一下找工作而不是立刻睡，但自旋的 M 數量有上限，避免空燒 CPU。

## 4. 三種「卡住」，處理方式完全不同

這是 GMP 最實用的部分。

**(a) 等 channel、mutex、`time.Sleep`**：純粹是 runtime 內部的事。G 被標成等待、從 M 上拿下來，M 立刻去跑別的 G。**OS 執行緒完全沒被卡住**。

**(b) 網路 I/O**：`net` 套件的 socket 都設成非阻塞（第 7 堂）。讀不到資料時，G 停下來、把 fd 註冊到 **netpoller**（Linux 上是 epoll），M 去跑別的 G。資料到了，netpoller 把 G 放回佇列。所以你寫的是「看起來阻塞」的 `conn.Read()`，底層其實是 epoll 事件迴圈。這就是 Go 寫網路服務這麼舒服的原因：同步的寫法，非同步的效能。

**(c) 阻塞式系統呼叫和 cgo**：例如讀檔案（一般檔案不支援 epoll）、呼叫 C 函式庫。這時 **M 真的被核心卡住**了。Go 的做法：

```mermaid
sequenceDiagram
    participant G1
    participant M1
    participant P as P0
    participant SM as sysmon
    participant M2
    G1->>M1: read(file) 進入 syscall
    Note over M1: M1 被核心卡住，仍掛著 P0
    SM->>P: 發現卡太久（約 20µs 以上）
    SM->>M2: 把 P0 交給別的 M（沒有閒的就新建）
    M2->>P: 繼續跑 P0 佇列裡的其他 G
    M1-->>G1: syscall 回來
    Note over M1,G1: M1 想拿回一個 P，<br/>拿不到就把 G1 放進全域佇列，M1 去睡
```

**sysmon** 是一條不需要 P 的特殊背景執行緒，負責巡邏：搶回卡在 syscall 的 P、搶佔跑太久的 G、必要時觸發 netpoll 和 GC。

後果：如果 1 萬個 goroutine 同時在做阻塞式檔案 I/O，Go 就可能開出上千條 OS 執行緒。預設上限是 **10000 條**（`debug.SetMaxThreads`），超過程式會直接崩潰。

## 5. 搶佔：一個 G 霸著 CPU 怎麼辦？

- **協作式**（一直都有）：每個函式開頭都有檢查堆疊夠不夠的程式碼，runtime 想讓某個 G 讓出時，就把它的堆疊界線設成假值，下次呼叫函式時就會進入排程器。
- **問題**：`for { i++ }` 這種沒有函式呼叫的緊密迴圈永遠不會檢查。Go 1.14 以前，在 GOMAXPROCS=1 時它會讓其他 goroutine 全部停擺，GC 要「停止全世界」時也會一直等它，整個程式卡死。
- **非同步搶佔**（Go 1.14 起）：sysmon 發現某個 G 連續跑超過約 **10ms**，就對那條 M 送一個訊號（Linux 上是 `SIGURG`），訊號處理器在安全點把 G 停下來、放回佇列。

這和 CFS 用時間片搶佔執行緒是同一個想法，只是發生在使用者態。

## 6. 小例子：看排程器在做什麼

```go
package main

import (
    "fmt"
    "net/http"
    "runtime"
    "sync"
)

func main() {
    var wg sync.WaitGroup
    for i := 0; i < 10000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            resp, err := http.Get("http://localhost:8080/slow") // 網路 I/O → netpoller
            if err == nil { resp.Body.Close() }
        }()
    }
    fmt.Println("goroutines:", runtime.NumGoroutine())
    wg.Wait()
}
```

用 `GODEBUG=schedtrace=1000 go run main.go` 執行，每秒印一行類似：

```
SCHED 1004ms: gomaxprocs=8 idleprocs=6 threads=12 spinningthreads=0 runqueue=0 [0 0 0 0 0 0 0 0]
```

一萬個 goroutine 在等網路，**threads 卻只有十來條**，因為它們都停在 netpoller 裡。把 `http.Get` 換成讀一個很慢的 NFS 檔案，threads 就會一路往上爬。更細的時間線可以用 `runtime/trace` 加 `go tool trace` 看每個 P 上跑過哪些 G。

## 7. 連結你的工作

- **Docker / K8s**：GOMAXPROCS 決定 P 的數量。Go 1.25 以前預設看的是**主機**核心數，不看容器 CPU limit，P 太多會造成第 49 堂講的 CFS 節流；舊版本用 `go.uber.org/automaxprocs` 或明確設定環境變數 `GOMAXPROCS`。
- **ERP 後端呼叫 MyInvois / Gemini / OpenAI**：都是網路 I/O，開很多 goroutine 也不會多開執行緒，但**對方的速率限制不會因此變大**。用有界 channel、`golang.org/x/sync/semaphore` 或 `errgroup.SetLimit(n)` 控制同時數量。
- **PDF 轉圖、呼叫 C 函式庫（cgo）**：會卡住 M，要限制同時數量，否則執行緒數暴增。
- **goroutine 洩漏**：goroutine 便宜，但不是免費，堵在 channel 上永遠不會結束的 goroutine 會一直佔著堆疊和它引用的物件。上線服務用 `net/http/pprof` 的 `/debug/pprof/goroutine` 看數量趨勢，測試可用 `go.uber.org/goleak`。
- **對比 C#**：.NET 的 async/await 是「無堆疊」的：編譯器把方法改寫成狀態機，你要一路寫 `await`。Go 的 goroutine 是「有堆疊」的：每個 goroutine 有自己的堆疊，任何地方都能停下來，程式碼看起來像同步。下一堂會詳細比較。
- **`runtime.LockOSThread()`**：把 G 綁死在目前的 M 上，用在需要執行緒本地狀態的 C 函式庫、OpenGL、或切換 Linux namespace（第 12 堂，容器工具會用到）。

## 8. 一句話總結

**Go 用 G（工作）、M（OS 執行緒）、P（執行許可證 + 本地佇列）實作 M:N 排程：每個 P 有自己的佇列並互相偷工作；channel 和網路 I/O 只停 goroutine 不停執行緒（靠 netpoller/epoll）；阻塞式 syscall 和 cgo 才會卡住執行緒，這時 sysmon 把 P 轉給別的 M；跑太久的 goroutine 由 sysmon 用訊號搶佔。**

下一堂：**C# async/await 與 TPL**，看 .NET 怎麼用狀態機和 ThreadPool 達到類似效果。

## 9. 小測驗

1. GOMAXPROCS=4 的程式開了 10 萬個 goroutine，每個都去 `http.Get` 一個很慢的 API。(a) 大約會有多少條 OS 執行緒？為什麼？(b) 如果改成每個 goroutine 都去讀一個很慢的網路磁碟（NFS）上的檔案，會發生什麼事？怎麼避免？
2. 在 Go 1.13、GOMAXPROCS=1 下，一個 goroutine 跑 `for { counter++ }`，另一個 goroutine 每秒印一行 log。會發生什麼事？換成 Go 1.14 以上呢？為什麼？
3. 下面這段 HTTP handler 有什麼問題？流量跑一天後會看到什麼現象？怎麼修？

```go
func handler(w http.ResponseWriter, r *http.Request) {
    ch := make(chan Result)
    go func() { ch <- callSlowService() }()
    select {
    case res := <-ch:
        json.NewEncoder(w).Encode(res)
    case <-time.After(2 * time.Second):
        http.Error(w, "timeout", 504)
    }
}
```

<details><summary>參考答案</summary>

1. (a) 大約只有 **GOMAXPROCS 條加幾條**（sysmon、閒置備用的 M 等），通常是個位數到十幾條。`http.Get` 是網路 I/O，socket 非阻塞，goroutine 等待時停在 netpoller（epoll）裡，M 不會被卡住，馬上去跑別的 goroutine。(b) 一般檔案的讀取是**阻塞式系統呼叫**，每個卡在 syscall 的 goroutine 都佔住一條 M；sysmon 把 P 轉給其他 M，沒有閒的就新建，執行緒數會一路暴增，超過預設上限 10000 條時程式崩潰（`runtime: program exceeds 10000-thread limit`），就算沒到上限也會吃大量記憶體並增加核心切換。避免：用有界 channel、semaphore 或 `errgroup.SetLimit` 限制同時做檔案 I/O 的數量（例如 16～64 個）。
2. **Go 1.13**：迴圈裡沒有函式呼叫，協作式搶佔的檢查點永遠不會執行，那個 goroutine 霸住唯一的 P，印 log 的 goroutine **永遠排不到**；而且 GC 需要停止全世界時也停不下它，整個程式可能卡死。**Go 1.14+**：有非同步搶佔，sysmon 發現它連續跑超過約 10ms，就送 `SIGURG` 訊號在安全點把它停下、放回佇列，所以 log goroutine 能正常每秒印一次（只是兩者要分享同一個 P 的時間）。
3. **goroutine 洩漏**：`ch` 是無緩衝 channel。逾時後 handler 回傳，沒有人再從 `ch` 讀，背景 goroutine 做完 `callSlowService()` 後會**永遠卡在 `ch <-`**，它的堆疊和引用的物件都無法回收。跑一天後 `runtime.NumGoroutine()` 和記憶體持續上升，`/debug/pprof/goroutine` 看到大量 goroutine 停在 `chan send`。修法：(1) 改成 `make(chan Result, 1)`，送出就不會卡；(2) 更好的是傳入 `r.Context()`（或 `context.WithTimeout`），讓 `callSlowService(ctx)` 在逾時後也一起取消，不要讓背景工作白白跑完。

</details>
