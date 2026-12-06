# 第 53 堂：Lock-free 資料結構

> 位置：**第五部分：平行運算**。上兩堂看了 Go 和 C# 怎麼把工作排到多核心上；這堂往下一層，看多條執行緒**共用同一份資料**時，怎麼不用鎖也能保持正確。它直接建立在第 8 堂（mutex、spinlock）、第 10 堂（cache line）和第 11 堂（原子操作、memory barrier）上。

## 0. 先公布第 52 堂測驗答案

1. 順序是 **A、B、C、D、E**。第一個 await 之前是同步執行，所以先印 B；Task.Delay 還沒完成，WorkAsync 回傳未完成的 Task，Main 接著印 C；await t 讓 Main 也暫停；100ms 後 D 印出，WorkAsync 完成後才印 E。Console app 沒有 SynchronizationContext，continuation 跑在 ThreadPool 上，所以 **D 不一定（通常不會）和 A 同一條執行緒**。換成 Task.CompletedTask：awaiter 的 IsCompleted 是 true，直接往下走，順序變成 **A、B、D、C、E**，D 和 A 在同一條執行緒。
2. (a) **沒有限流**：2,000 個請求幾乎同時送出，會觸發 429 或被封鎖，也可能撐爆連線池。(b) **最差**：用 CPU 平行的工具包 I/O，每條 worker 卡在 .Wait()（sync over async），同時數量不受控，還會讓 ThreadPool 飢餓。(c) **正確**：同時最多 10 個、等待時不佔執行緒、支援 CancellationToken。理想時間約 2000 ÷ 10 × 0.5 秒 = **100 秒**。等價寫法是 SemaphoreSlim(10) 加 Task.WhenAll，再用 Polly 對 429/5xx 重試退避。
3. **死結，UI 凍結**。.Result 讓 UI 執行緒卡住等待；HTTP 完成後，continuation 要回到 UI 執行緒跑，但 UI 執行緒正在等 LoadAsync，兩邊互等。修法：(1) 一路 async，事件處理器寫成 async void 並 await LoadAsync()；(2) 在 LoadAsync 裡加 ConfigureAwait(false)（只能避開死結，UI 仍會在等待時凍結，所以 (1) 才是正解）。**ASP.NET Core 沒有 SynchronizationContext，不會死結**，但每個請求的池子執行緒被 .Result 卡住，流量大時造成 **ThreadPool 飢餓**：CPU 很閒、延遲暴增、ThreadPool Queue Length 一直升高。

## 1. 鎖有什麼問題？

mutex 很好用，第 8 堂也說過它通常夠快。但鎖有幾個本質上的風險：

- **持鎖的人被卡住，大家一起等**：拿著鎖的執行緒被 OS 搶佔（第 2 堂）、遇到 page fault（第 5 堂）或被 GC 暫停，其他執行緒只能乾等。這叫 **lock convoy**。
- **優先權反轉**：低優先權執行緒拿著鎖，高優先權的反而被擋住（火星探路者號的著名 bug）。
- **死結**（第 9 堂）。
- **有些地方根本不能用鎖**：signal handler、中斷處理、即時系統。

Lock-free 的想法是：**不讓任何一條執行緒「拿著」資料**。每條執行緒都先在自己手上準備好新狀態，再用一個原子指令一次換上去；換失敗就代表別人先改了，重來一次。

## 2. 進度保證的等級

| 等級 | 意思 | 例子 |
|---|---|---|
| Blocking（阻塞） | 一條執行緒停住，可能讓其他人全部卡住 | mutex、用 CAS 寫的 spinlock |
| Obstruction-free | 只要其他人都暫停，自己一定能完成 | 少見，理論用 |
| **Lock-free** | 整個系統**總有人**在前進；個別執行緒可能一直重試 | CAS 迴圈、Treiber stack、Michael-Scott queue |
| **Wait-free** | **每一條**執行緒都在有限步內完成 | x86 上的 atomic add（LOCK XADD） |

重點：「沒用 mutex」不等於 lock-free。用 CAS 自己寫的 spinlock 仍然是 blocking，因為持鎖者被暫停時，其他人一樣在原地空轉。

## 3. 核心工具：CAS（Compare-And-Swap）

CAS 是一條原子指令，意思是：

> 「如果記憶體裡的值**還是** old，就把它改成 new，並告訴我成功；否則什麼都不做，告訴我失敗。」

- x86：LOCK CMPXCHG；ARM：LDXR/STXR（LL/SC）或 ARMv8.1 的 CAS
- Go：atomic.CompareAndSwapInt64、atomic.Pointer[T].CompareAndSwap
- C#：Interlocked.CompareExchange

幾乎所有 lock-free 演算法都是同一個樣子，叫 **CAS 迴圈**：

```go
// 把共享的最大值更新為 max(cur, v)，不用鎖
func UpdateMax(p *atomic.Int64, v int64) {
    for {
        cur := p.Load()          // 1. 讀目前的值
        if v <= cur {
            return               // 不需要改
        }
        if p.CompareAndSwap(cur, v) { // 2. 沒人動過才換上去
            return
        }
        // 3. 失敗：別人搶先改了，重讀再試
    }
}
```

```csharp
// C# 同樣的寫法
static void UpdateMax(ref long target, long v)
{
    long cur;
    do {
        cur = Volatile.Read(ref target);
        if (v <= cur) return;
    } while (Interlocked.CompareExchange(ref target, v, cur) != cur);
}
```

為什麼這是 lock-free？因為某人的 CAS 失敗，**一定是因為另一個人的 CAS 成功了**，所以整體總是在前進。

## 4. Treiber Stack：最簡單的 lock-free 資料結構

堆疊只有一個共享變數：head 指標。push 和 pop 都是「讀 head → 準備新 head → CAS 換上去」。

```go
type node[T any] struct {
    val  T
    next *node[T]
}

type Stack[T any] struct {
    head atomic.Pointer[node[T]]
}

func (s *Stack[T]) Push(v T) {
    n := &node[T]{val: v}
    for {
        old := s.head.Load()
        n.next = old                       // 新節點指向舊頂端
        if s.head.CompareAndSwap(old, n) { // 頂端沒變才換
            return
        }
    }
}

func (s *Stack[T]) Pop() (T, bool) {
    for {
        old := s.head.Load()
        if old == nil {
            var zero T
            return zero, false
        }
        if s.head.CompareAndSwap(old, old.next) {
            return old.val, true
        }
    }
}
```

```mermaid
sequenceDiagram
    participant T1 as 執行緒 1 (Push X)
    participant H as head
    participant T2 as 執行緒 2 (Push Y)
    T1->>H: Load() 得到 A
    T2->>H: Load() 得到 A
    T2->>H: CAS(A → Y) 成功
    T1->>H: CAS(A → X) 失敗（head 已是 Y）
    T1->>H: 重讀得到 Y，X.next = Y
    T1->>H: CAS(Y → X) 成功
```

## 5. ABA 問題：CAS 最有名的陷阱

CAS 只比較「值是不是一樣」，不知道「中間有沒有被改過又改回來」。在手動管理記憶體的語言（C/C++/Rust unsafe）裡，這很致命：

1. 堆疊是 A → B → C。T1 開始 Pop：讀到 head = A、A.next = B，**還沒 CAS 就被搶佔**。
2. T2 Pop 掉 A、Pop 掉 B，然後 free(A)、free(B)；接著 Push 一個新節點，配置器剛好**重用了 A 的位址**。現在堆疊是 A' → C。
3. T1 醒來，CAS(head, A, B)：head 的值「還是 A」，CAS 成功！head 被設成**已經釋放的 B**。堆疊壞掉，之後就是 use-after-free。

常見解法：

- **帶版本號的指標**（tagged pointer）：把 (指標, 計數器) 一起 CAS，每次修改計數器加一。x86-64 用 CMPXCHG16B 做 16 位元組的 CAS。
- **Hazard pointers**：每條執行緒公布「我正在看哪個節點」，別人回收前先檢查。
- **Epoch-based reclamation / RCU**：等所有執行緒都離開舊的「時代」後才釋放；Linux 核心大量使用 RCU。
- **有 GC 的語言**：Go、C# 裡只要 T1 還拿著 A 的參照，GC 就不會回收 A，位址不會被重用，所以上面的 ABA 自然不會發生。**但是**如果你自己用 sync.Pool 或物件池重用節點，ABA 就回來了。

換句話說，lock-free 最難的部分往往不是 CAS，而是**什麼時候可以安全地釋放記憶體**。

## 6. Lock-free 佇列與 SPSC ring buffer

**Michael-Scott queue**（1996）是經典的 lock-free 佇列：有 head 和 tail 兩個指標加一個 dummy 節點。入列要做兩次 CAS（接上 tail.next、再移動 tail），如果某條執行緒看到 tail 落後，就**順手幫忙**把 tail 往前推，這種「helping」技巧讓別人卡住時系統也能前進。Java 的 ConcurrentLinkedQueue 就是它。

如果只有**一個生產者、一個消費者**（SPSC），連 CAS 都不需要：

- 生產者只寫 tail，消費者只寫 head，各自用 **release 寫、acquire 讀**（第 11 堂）就夠了。
- head 和 tail 放在**不同 cache line**（第 10 堂），避免 false sharing。
- LMAX Disruptor、很多日誌庫、音訊處理都用這個結構，一秒可以傳上千萬筆訊息。

```mermaid
flowchart LR
    P[生產者<br/>只寫 tail] -->|release store| RB[(環形陣列<br/>slot 0..N-1)]
    RB -->|acquire load| C[消費者<br/>只寫 head]
    note1[head、tail 各佔一條 cache line] -.-> RB
```

## 7. 你每天在用的實作

| 東西 | 內部做法 |
|---|---|
| Go atomic.Int64.Add、C# Interlocked.Increment | 一條原子指令，wait-free |
| Go sync.Map | 讀取走原子載入的唯讀 map（不鎖），寫入新 key 才用 mutex；適合讀多寫少 |
| Go channel | **其實內部有鎖**（runtime 的 hchan 有一個 mutex），不是 lock-free |
| Go sync.Mutex | 先自旋幾次（CAS），失敗才讓 goroutine 睡覺 |
| C# `ConcurrentQueue<T>` | 分段陣列，大部分入列／出列靠 Interlocked，不拿鎖 |
| C# ConcurrentDictionary | **讀取不鎖**，寫入用分段的細粒度鎖 |
| .NET ThreadPool、Go 排程器的本地佇列 | 第 50、51 堂的 work-stealing deque，用 CAS 讓別人偷工作 |

## 8. Lock-free 不一定比較快

- **競爭激烈時**，大家一直 CAS 失敗重試，那條 cache line 在核心之間來回搬（cache line ping-pong），效能可能比有退避的 mutex 還差。
- 一次 CAS 在競爭下可能要上百個 cycle，因為要搶 cache line 的獨佔權（MESI，第 10 堂）。
- 程式難寫、難測、難證明正確，記憶體順序寫錯只會在特定 CPU、特定負載下出現。

實務原則：**先用 mutex 或標準庫的並行容器，量測（pprof、dotnet-counters）證明鎖是瓶頸，再考慮 lock-free**。而降低競爭最有效的方法通常是**不要共享**：分片（sharding）、每條執行緒一份、最後再合併。

## 9. 連結你的工作

- **指標計數器**：API 請求數、錯誤數用 atomic.Int64 或 Interlocked.Increment，不要為了加一而上鎖。超高流量時改成每個 CPU 一份計數器、讀取時加總（Prometheus client 的做法類似）。
- **設定熱更新**：ERP 服務每秒讀設定上萬次、每分鐘才改一次，用 **copy-on-write**：建一份新的設定物件，再用 atomic.Pointer[Config].Store（C# 用 Volatile.Write 或 Interlocked.Exchange）一次換上去。讀取完全不鎖，也不會讀到改一半的設定。
- **同一個點子放大到分散式**：EF Core 的 rowversion 樂觀並行、SQL 的 UPDATE ... WHERE version = @old、etcd 的 Txn(Compare(ModRevision)…)（第 44 堂）、Redis 的 WATCH/MULTI，本質都是 **CAS**：「如果沒人改過才寫入，否則重讀再試」。失敗重試、ABA（版本號只比值不比歷史）的思考方式完全一樣。

## 10. 一句話總結

**Lock-free 用 CAS 迴圈取代「拿著鎖」：每條執行緒先準備好新狀態，沒人動過才原子地換上去，失敗就重試，所以任何一條執行緒被暫停都不會卡住整個系統；代價是 ABA、記憶體回收和競爭下的 cache line 搶奪。先用標準庫，量過再自己寫。**

下一堂：**SIMD 與向量化**，看一條指令怎麼同時處理 8 個、16 個數字。

## 11. 小測驗

1. 下面是用 C 寫的 Treiber stack pop，pop 完會 free(old)。請用三條執行緒的時間軸說明它為什麼會出事，並給兩種修法。同樣的邏輯用 Go 寫（第 4 節的程式碼）為什麼通常沒事？什麼情況下 Go 版也會出同樣的問題？

```c
node* pop(stack* s) {
    node* old;
    do {
        old = atomic_load(&s->head);
        if (old == NULL) return NULL;
    } while (!atomic_compare_exchange_weak(&s->head, &old, old->next));
    return old; // 呼叫端用完會 free(old)
}
```

2. 判斷下列各是 blocking、lock-free 還是 wait-free，並說明理由：(a) 用 sync.Mutex 保護的計數器；(b) 用 CompareAndSwap 迴圈做的計數器加一；(c) x86 上的 atomic.AddInt64；(d) 用 for !flag.CompareAndSwap(0, 1) {} 自己寫的 spinlock 保護的計數器。
3. 你的 Go 服務在 64 核心機器上，所有 goroutine 每個請求都對同一個 atomic.Int64 計數器做 Add(1)。壓測時發現 CPU 用量很高但吞吐量上不去，pprof 顯示大量時間花在這個 Add 上。為什麼原子操作也會慢？請提出一種改善設計，並說明讀取總數時要付出什麼代價。

<details><summary>參考答案</summary>

1. 時間軸：堆疊 A → B → C。T1 讀到 old = A、old->next = B，還沒 CAS 就被搶佔。T2 pop A、T3 pop B，兩者都 free；接著有人 push 新節點，malloc 重用了 A 的位址，堆疊變成 A' → C。T1 醒來，CAS 比較 head == A 成功，把 head 設成已釋放的 B：堆疊壞掉、use-after-free（這就是 **ABA**）。另外 T1 讀 old->next 時 A 可能已被 free，本身就是讀已釋放記憶體。修法：(1) **帶版本號的指標**，把 (指標, 計數器) 用雙字 CAS（CMPXCHG16B）一起比較；(2) **Hazard pointers** 或 **epoch-based reclamation / RCU**，確定沒有執行緒還在看這個節點才 free。Go 有 GC，只要 T1 還持有 A 的參照，A 就不會被回收、位址不會被重用，所以不會 ABA。但如果用 **sync.Pool 或自己的物件池重用節點**，同一個節點物件會重新被 push，ABA 就會再出現。
2. (a) **Blocking**：持鎖的 goroutine 被暫停，其他人都得等。(b) **Lock-free**：某人 CAS 失敗一定是別人成功，整體總在前進，但個別 goroutine 理論上可能一直失敗（非 wait-free）。(c) **Wait-free**：x86 用一條 LOCK XADD 完成，每條執行緒都在有限步內完成，不需要重試（ARM 上若編成 LL/SC 迴圈則嚴格來說是 lock-free）。(d) **Blocking**：雖然只用了 CAS，但它是一把鎖；持鎖者被搶佔時，其他人原地空轉，系統沒有前進。
3. 原子操作要求 CPU 取得該 **cache line 的獨佔權**（MESI 的 Modified/Exclusive），64 個核心輪流搶同一條 cache line，資料在核心之間來回搬（cache line ping-pong），每次 Add 可能要上百個 cycle，而且全部序列化：等於一個隱形的全域鎖。改善：**分片計數器**，例如每個 P／CPU（或按 goroutine id、隨機挑一格）一個計數器，陣列中每格用 padding 撐滿 64 位元組，避免 false sharing；寫入只碰自己那格，幾乎沒有競爭。代價：**讀取總數要把所有分片加總**（O(分片數)），而且讀到的是一個近似的瞬間值，不是跟所有寫入嚴格同步的線性一致值；對監控指標通常完全可以接受。另一種做法是每個 goroutine 本地累計，定期批次加到全域計數器。

</details>
