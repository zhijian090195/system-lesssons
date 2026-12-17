# 第 81 堂：垃圾回收：Go 並行標記清除 vs .NET 世代式 GC

> 位置：**進階主題第四組第三堂**，屬於「作業系統」和「執行環境（runtime）」之間的那一層。第 5 堂講了作業系統怎麼把記憶體配給程序（mmap、配置器）；這堂往上走一層：**你的 Go/C# 程式 new 出來的物件，沒人 free，它們是怎麼被收回去的？為什麼有時候服務會突然「卡一下」？** 會用到第 5 堂（記憶體配置器）、第 10 堂（CPU cache）、第 11 堂（write barrier 的「barrier」概念）、第 12 堂（cgroup 記憶體上限）、第 51 堂（GMP 排程器）。

## 0. 先公布第 80 堂測驗答案（重點版）

1. **(a)** shell 形式 `CMD /app/myapi` 實際跑的是 `/bin/sh -c /app/myapi`，**PID 1 是 sh**。sh 不轉送 SIGTERM，而且 PID 1 沒註冊處理的訊號會被核心忽略，Docker 等滿 10 秒只好 SIGKILL，所以看不到優雅關閉。**(b)** ① 改 exec 形式 `CMD ["/app/myapi"]`，並在 Go 用 `signal.NotifyContext` 接 SIGTERM 後呼叫 `Shutdown`；② 用 `docker run --init` 或 tini 當 PID 1。
2. **(a)** `After=` 只管「誰先誰後」，不會把 PostgreSQL 拉起來。**(b)** 加 `Requires=`（或 `Wants=`）**加上** `After=`。只留 `Requires=` 的話兩者會平行啟動，report 可能比資料庫早起來、連線失敗。程式本身也要會重試（第 77 堂）。
3. **(a)** 卡在 **initramfs** 這一棒：核心起來了，但找不到 `root=` 指的磁碟，無法 `switch_root`。**(b)** initramfs 裡**沒有 NVMe 驅動**。驅動模組放在根檔案系統裡，但沒有驅動就讀不到那顆磁碟，雞生蛋，所以必須事先打包進 initramfs。修法：用舊機型開機，重建 initramfs，並讓 fstab 用 UUID。

## 1. 為什麼需要 GC？

在 C 裡，你 `malloc` 就要自己 `free`。忘了 free 是**記憶體洩漏**；free 了還在用是 **use-after-free**（很多資安漏洞的來源）；free 兩次是 **double free**。

Go 和 C# 的選擇是：**你只管配置，runtime 幫你判斷「誰已經沒人用了」，再收回去。** 這就是垃圾回收（Garbage Collection，GC）。

關鍵問題只有一個：**怎麼知道一個物件「沒人用了」？**

答案是**可達性（reachability）**：從「根（roots）」出發，順著指標走得到的物件就是活的，走不到的就是垃圾。

- **根**包括：每個 goroutine/執行緒的**堆疊**上的區域變數、**全域變數**、CPU 暫存器裡的指標。
- 例如：一個 HTTP handler 裡 `req := &Request{...}`，handler 還沒返回時，`req` 在堆疊上，所以 Request 物件是活的；handler 返回後，堆疊那格不見了，沒有別人指向它，它就變成垃圾。

> 補充：Python、Swift 用的是另一派「參考計數（reference counting）」，每個物件記著有幾個人指向它，歸零就馬上釋放。缺點是循環參照收不掉，而且每次指標賦值都要改計數。Go 和 .NET 都是「追蹤式（tracing）GC」，也就是上面說的從根出發去找。

## 2. 最基本的演算法：標記-清除（Mark & Sweep）

1. **標記（Mark）**：從根出發，把走得到的物件都打勾。
2. **清除（Sweep）**：掃過整個堆積，沒打勾的就收回，放回空閒清單。

最原始的做法是**全世界暫停（Stop-The-World，STW）**：標記期間所有程式碼停下來，以免你一邊改指標、GC 一邊數，數錯了。問題是堆積有 8 GB 時，標記可能要好幾百毫秒，你的 API 的 p99 延遲直接爆掉。

所以兩派 runtime 各自想辦法縮短停頓：

- **Go**：讓標記**和你的程式同時跑**（並行，concurrent），停頓只剩很短的兩小段。
- **.NET**：利用「**大部分物件都很短命**」這個觀察，**只常掃年輕的那一小塊**（世代式，generational），再加上背景 GC。

## 3. Go：並行三色標記清除

### 3.1 三色抽象

Go 把物件分成三種顏色：

- **白色**：還沒被看到。標記結束時還是白的，就是垃圾。
- **灰色**：已經確定活著，但它指向的東西**還沒檢查完**。
- **黑色**：活著，而且它指向的東西都檢查完了。

演算法：一開始所有東西都是白的，把根直接指到的變灰；然後不斷「拿一個灰的，把它指向的白物件變灰，自己變黑」，直到沒有灰色為止。

~~~mermaid
flowchart LR
  R[根：堆疊 / 全域變數] --> A[A 黑]
  A --> B[B 灰]
  B --> C[C 白：待檢查]
  D[D 白：沒人指向 → 垃圾]
~~~

### 3.2 並行的難題：程式一邊改指標怎麼辦？

標記是和你的 goroutine 同時跑的。想像這個情況：

1. GC 已經把 A 標成黑色（「A 檢查完了，不會再看」）。
2. 你的程式執行 `A.next = C`（C 是白色），然後把唯一指向 C 的 `B.next` 設成 nil。
3. GC 不會再看 A，也看不到 B 指向 C 了，於是 C 一直是白的，**被當成垃圾收掉，但 A 還指著它**，程式就壞了。

要守住的規則叫**三色不變式：黑色物件不能直接指向白色物件。**

Go 的解法是**寫入屏障（write barrier）**：在 GC 標記期間，編譯器在每次「把指標寫進堆積」的地方多插一小段程式碼，例如 `A.next = C` 時順手把 C（以及被覆蓋掉的舊值）塗成灰色，讓 GC 一定會再看到它。Go 1.8 起用的是結合兩種經典屏障的「混合寫入屏障」，好處是**堆疊不用在最後重新掃一遍**，停頓因此大幅縮短。

這跟第 11 堂的 memory barrier 是不同東西，但精神一樣：**在關鍵的寫入點多做一點事，換取另一方看到一致的狀態。**

### 3.3 一輪 Go GC 的時間軸

~~~mermaid
sequenceDiagram
  participant App as 你的 goroutine
  participant GC as GC 背景 worker
  Note over App,GC: 第一次 STW：開啟寫入屏障（通常幾十微秒）
  App->>App: 繼續處理請求（寫指標時走屏障）
  GC->>GC: 並行標記，預設約佔 25% 的 CPU
  App->>GC: 配置太快？被要求「GC assist」幫忙標記
  Note over App,GC: 第二次 STW：標記結束，關閉屏障（通常幾十微秒）
  GC->>GC: 並行清除（sweep），或在配置時順手清
~~~

幾個重點：

- **停頓很短**：兩次 STW 通常在 1 毫秒以下，常見是幾十到幾百微秒。
- **代價是 CPU**：標記期間大約 1/4 的 P（第 51 堂的 GMP 裡的 P）被拿去做 GC。
- **GC assist**：如果某個 goroutine 配置記憶體的速度太快，GC 會叫它「先幫忙標記一點再配」。所以有時候你看到的延遲不是 STW，而是 **assist 拖慢了正在配置的那個請求**。
- **不搬移（non-moving）**：Go 的 GC 不會移動物件，所以指標位址不變，跟 cgo 互動比較簡單；代價是可能有碎片，Go 用「依大小分級的 span」（類似第 5 堂講的 slab 配置器）來緩解。
- **不分代**：Go 沒有世代，每輪都標記整個活的堆積。Go 團隊的理由是：**逃逸分析**已經把大量短命物件放在堆疊上了，堆疊上的東西函式返回就自動消失，根本不用 GC。
- 補充：Go 1.25 加入實驗性的新 GC「Green Tea」（以 8 KiB 的頁為單位批次掃描，對 CPU cache 更友善，呼應第 10 堂），1.26 起預設開啟。三色和寫入屏障的觀念不變。

### 3.4 什麼時候觸發？GOGC 與 GOMEMLIMIT

Go 用一個很簡單的公式決定下一輪 GC 的時機：

> **目標堆積大小 ≈ 上一輪標記後的活堆積 × (1 + GOGC/100)**

預設 `GOGC=100`：上一輪結束時活物件有 200 MB，那麼堆積長到約 400 MB 時就開始下一輪。

- `GOGC=200`：允許長到 600 MB 才 GC，**GC 次數變少、CPU 省下來，但記憶體用更多**。
- `GOGC=50`：300 MB 就 GC，省記憶體、多花 CPU。
- `GOGC=off`：關掉（批次工具偶爾會這樣用）。

**這是記憶體和 CPU 之間的交換。**

Go 1.19 起還有 **`GOMEMLIMIT`**（軟性記憶體上限）：快碰到這個值時，不管 GOGC 怎麼說，GC 都會變得更積極。這對容器很重要：

> 你的 Pod 記憶體 limit 是 512 MiB（第 12 堂的 cgroup）。活堆積 300 MB、GOGC=100，Go 會讓堆積長到 600 MB 才 GC，結果還沒 GC 就先被 cgroup **OOMKilled**。設 `GOMEMLIMIT=450MiB`（留一點給堆疊、runtime 和非 Go 記憶體），Go 就會在接近 450 MiB 時自己加速回收。

注意：Go 1.25 起 GOMAXPROCS 會自動依照容器的 CPU limit 調整，但**記憶體上限 Go 不會自己去讀 cgroup**，GOMEMLIMIT 要你自己設。

## 4. .NET：世代式、會壓縮的 GC

### 4.1 世代假說

觀察：**大部分物件出生沒多久就死了**（一個請求裡的字串、DTO、LINQ 的中間結果），活得久的（快取、單例、連線池）會一直活下去。

所以 .NET 把堆積分成三個世代：

| 世代 | 放什麼 | 多常收 | 一次多快 |
|---|---|---|---|
| **Gen0** | 剛 new 出來的物件 | 非常頻繁 | 很快（範圍小，大部分是垃圾） |
| **Gen1** | Gen0 收完還活著的 | 中等 | 中等，是 Gen0 和 Gen2 之間的緩衝 |
| **Gen2** | 活過 Gen1 的「老物件」 | 很少 | 慢（整個堆積） |

另外兩個特別區：

- **LOH（Large Object Heap）**：**85,000 bytes 以上**的物件（例如大陣列、大字串）直接放這裡，邏輯上算 Gen2，跟 Gen2 一起收，**預設不壓縮**（搬大物件太貴）。
- **POH（Pinned Object Heap，.NET 5 起）**：要「釘住」不准搬的物件（例如交給原生 I/O 的緩衝區）。

~~~mermaid
flowchart LR
  N[new 物件] --> G0[Gen0]
  G0 -- 活過一次 GC --> G1[Gen1]
  G1 -- 再活過一次 --> G2[Gen2]
  G0 -. 大部分在這裡死掉 .-> X[回收]
  BIG[85,000 bytes 以上] --> LOH[LOH：跟 Gen2 一起收]
~~~

### 4.2 會搬家：壓縮（compacting）

.NET 收完 Gen0 時，會把活下來的物件**搬到一起**，然後更新所有指向它們的指標。好處：

- **配置超快**：堆積是連續的，new 一個物件只要把「下一個空位」指標往前推（bump pointer），比在空閒清單裡找洞快得多。
- **沒有碎片**，而且一起出生的物件靠在一起，對 CPU cache 友善（第 10 堂）。

代價是搬移要暫停執行緒（Gen0/Gen1 的 GC 是 STW 的，但通常只有幾毫秒內），而且被 pinned 的物件會擋路，這就是為什麼要有 POH。

### 4.3 老物件指向年輕物件怎麼辦？卡表（card table）

只收 Gen0 時，GC 只想看 Gen0，不想掃整個 Gen2。但如果某個 Gen2 的快取字典剛剛存了一個新物件，那個新物件只被 Gen2 指著，GC 不掃 Gen2 就會誤殺它。

解法也是**寫入屏障**：每次把指標寫進物件時，.NET 會在一張「卡表」上標記「這一小塊老記憶體被寫過了」。收 Gen0 時，除了根，只要**多掃被標記的那幾塊**就好。

所以兩邊都有寫入屏障，但目的不同：**Go 用它保護並行標記的正確性，.NET 用它（主要）記錄跨世代的指標。**

### 4.4 Workstation、Server 與背景 GC

- **Workstation GC**：一個 GC 堆積，適合桌面程式、小容器。
- **Server GC**：**每顆核心一個堆積和一條 GC 執行緒**，吞吐量高、記憶體也用得多。**ASP.NET Core 預設用 Server GC。**
- **背景 GC（Background GC）**：Gen2 的標記在背景執行緒做，期間 Gen0/Gen1 照常收，你的程式繼續跑。概念上跟 Go 的並行標記很像。
- **.NET 9 起 Server GC 預設開 DATAS**（Dynamic Adaptation To Application Sizes）：依照實際負載動態調整堆積數量，解決「Server GC 在小容器裡吃太多記憶體」的老問題。
- 在容器裡，.NET **會讀 cgroup 的記憶體上限**，預設把 GC 堆積的硬上限設在容器 limit 的 75% 左右，可以用 `GCHeapHardLimitPercent` 調整。

## 5. 一張表比較

| | Go | .NET |
|---|---|---|
| 演算法 | 並行三色標記清除 | 世代式標記，會壓縮；Gen2 有背景 GC |
| 分代 | 沒有（靠逃逸分析減少堆積配置） | Gen0 / Gen1 / Gen2 + LOH + POH |
| 搬移物件 | 不搬 | 搬（壓縮），LOH 預設不搬 |
| 寫入屏障的用途 | 維持三色不變式 | 卡表，記錄老指向新 |
| 典型停頓 | 很短（多半小於 1 ms） | Gen0/1 很短；Gen2 背景化 |
| 主要調整旋鈕 | `GOGC`、`GOMEMLIMIT` | Server/Workstation、Concurrent、DATAS、HeapHardLimit |
| 觀察工具 | `GODEBUG=gctrace=1`、pprof | `dotnet-counters`、`dotnet-trace` |
| 取捨 | 停頓短、設計簡單，用 CPU 換 | 配置快、吞吐高，用更多記憶體換 |

## 6. 小例子：少製造垃圾，比調 GC 參數更有效

**Go：看逃逸分析**

~~~go
type Point struct{ X, Y int }

func sum() int {
    p := Point{1, 2}   // 沒有逃逸：放在堆疊上，函式返回就消失，GC 完全不用管
    return p.X + p.Y
}

func newPoint() *Point {
    p := Point{1, 2}
    return &p          // 逃逸：回傳指標，函式結束後還有人用，只好配置在堆積
}
~~~

~~~bash
go build -gcflags=-m ./...         # 編譯器會印出 "moved to heap: p"
GODEBUG=gctrace=1 ./myapi          # 每輪 GC 印一行：耗時、堆積大小、CPU 比例
~~~

熱路徑上常用的手法：重複使用 buffer（`sync.Pool`）、事先 `make([]T, 0, n)` 預留容量、避免在迴圈裡把小值裝進 interface（會造成配置）。

**C#：用池子和 Span 避開 LOH**

~~~csharp
// 不好：每個請求都 new 一個 1 MB 陣列，直接進 LOH，逼出 Gen2 GC
var buf = new byte[1_000_000];

// 好：向池子借，用完歸還
var pool = System.Buffers.ArrayPool<byte>.Shared;
byte[] rented = pool.Rent(1_000_000);
try
{
    Span<byte> span = rented.AsSpan(0, 1_000_000); // Span 是 struct，不會額外配置
    // ... 處理資料 ...
}
finally
{
    pool.Return(rented);
}
~~~

~~~bash
dotnet-counters monitor -p <PID> System.Runtime   # 看 gen-0/1/2 GC 次數、GC 時間比例、LOH 大小
~~~

經驗法則：如果 **Gen2 GC 次數一直漲**，通常是有東西「活得比你以為的久」（例如被 static 字典或事件訂閱抓著），或是一直配置大物件進 LOH。

## 7. 雲端實務：GC 問題長什麼樣子？

1. **Go 服務在 Kubernetes 被 OOMKilled，但 pprof 看活堆積才一半**：GOGC=100 讓堆積長到活堆積的兩倍才 GC。設 `GOMEMLIMIT` 為 limit 的約 90%。
2. **Go 服務 CPU 很高，火焰圖裡 `runtime.gcBgMarkWorker`、`runtime.mallocgc` 很寬**（第 76 堂）：GC 太頻繁，配置太多。先減少配置，其次才調高 GOGC。
3. **ASP.NET Core 在 0.5 核、256 MB 的容器裡記憶體偏高**：舊版 Server GC 會開多個堆積。升級到 .NET 9（DATAS），或改用 Workstation GC。
4. **.NET 服務 p99 延遲週期性尖峰**：用 `dotnet-counters` 對時間軸，看是不是 Gen2 GC 或 LOH 配置造成的。
5. **兩邊共通**：GC 停頓對使用者來說就是「延遲」，所以 GC 指標要跟第 67 堂的追蹤、第 78 堂的 Prometheus 指標放在一起看，才知道尖峰是不是 GC 造成的。

## 8. 整理

- GC 判斷垃圾的依據是**從根出發走不走得到**。
- **Go**：並行三色標記清除，用寫入屏障守住「黑不指白」，停頓極短，用約 25% CPU 換；用 GOGC（記憶體 vs CPU）和 GOMEMLIMIT（容器上限）調整；靠逃逸分析讓短命物件留在堆疊上。
- **.NET**：世代式 + 壓縮，Gen0 收得又快又頻繁，卡表追蹤老指向新，大物件進 LOH，Server GC 和 DATAS 決定吞吐與記憶體的平衡。
- 最有效的調校永遠是：**少配置**。

下一堂（第 82 堂）講**編譯與執行：Go 編譯器、.NET JIT/AOT、WebAssembly**：你的程式碼是怎麼變成 CPU 指令的，以及「編譯時期」和「執行時期」各自做了哪些最佳化（包括這堂的逃逸分析）。

## 小測驗

1. 你的 Go 服務跑在記憶體 limit 1 GiB 的 Pod 裡，pprof 顯示 GC 後的活堆積大約 600 MB，GOGC 是預設值，Pod 隔一陣子就被 OOMKilled。(a) 為什麼活堆積明明只有 600 MB 還會被殺？請用 GOGC 的公式解釋。(b) 給出一個修正方法，並說明它的代價。

2. 用三色標記解釋：如果 Go 在並行標記期間**沒有**寫入屏障，會發生什麼錯誤？請舉一個「黑色物件指向白色物件」的具體步驟。

3. 一個 ASP.NET Core API 每個請求都 `new byte[200_000]` 來暫存上傳的資料。上線後 `dotnet-counters` 顯示 Gen2 GC 次數和 LOH 大小一直上升，p99 延遲出現尖峰。(a) 為什麼這個陣列會造成 Gen2 GC，而不是便宜的 Gen0 GC？(b) 給出一個改法。

<details><summary>參考答案</summary>

1. **(a)** 目標堆積 ≈ 活堆積 × (1 + GOGC/100) = 600 MB × 2 = **約 1.2 GB**。Go 會等堆積長到約 1.2 GB 才開始下一輪 GC，但 cgroup 的上限是 1 GiB，還沒到 GC 觸發點就先超過上限，被核心的 OOM killer 殺掉（再加上堆疊、runtime 本身也要記憶體）。Go 不會自己去讀 cgroup 的記憶體上限。**(b)** 設 `GOMEMLIMIT=900MiB` 左右：接近上限時 GC 會變積極，堆積被壓在 limit 以下。代價是：如果活堆積本身就逼近上限，GC 會非常頻繁，CPU 飆高（極端時接近「一直在 GC」）。這時真正的解法是減少活物件或加大 limit。另一個做法是把 GOGC 調低（例如 50，目標 900 MB），代價是平常也更常 GC、多花 CPU。

2. 假設 GC 已經把 A 標成**黑色**（不會再檢查 A），C 還是**白色**，目前只有灰色的 B 指著 C。這時你的 goroutine 執行 `A.ptr = C`，接著 `B.ptr = nil`。GC 接著處理 B，已經看不到 C；A 是黑的，也不會被重新檢查。標記結束時 C 還是白色，被**當成垃圾回收**，但 A 仍然指著它，之後讀 `A.ptr` 就是 use-after-free，資料錯亂甚至當機。寫入屏障在 `A.ptr = C`（以及覆蓋 `B.ptr` 的舊值）時把 C 塗成灰色，GC 一定會再看到它，守住「黑不指白」。

3. **(a)** 200,000 bytes 超過 **85,000 bytes** 的門檻，陣列直接配置在 **LOH**。LOH 邏輯上屬於 Gen2，只會在 Gen2 GC 時回收，所以這些短命的大陣列不會被便宜的 Gen0 GC 收掉，而是一直累積到觸發昂貴的 Gen2 GC（雖然有背景 GC，仍會有停頓和大量 CPU 開銷），LOH 預設又不壓縮，容易碎片化。**(b)** 用 `ArrayPool<byte>.Shared.Rent(200_000)` 借陣列，用完在 finally 裡 `Return`，搭配 `Span<byte>` 操作；或改成串流處理（例如用 `System.IO.Pipelines` 或直接讀 request body stream 分塊處理），不要一次把整份資料放進一個大陣列。

</details>
