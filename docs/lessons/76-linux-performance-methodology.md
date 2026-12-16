# 第 76 堂：Linux 效能分析方法論（USE、perf、火焰圖）

> 位置：**進階主題第三組的第四堂**，回到最底層的「作業系統」。前面學過排程（第 2 堂）、虛擬記憶體（第 4、5 堂）、I/O 模型（第 7 堂）、cgroup（第 12 堂）、eBPF（第 61 堂），這堂把它們串起來，回答一個實務問題：**「系統變慢了，我該從哪裡開始查？」** 重點不是背指令，而是有一套**固定順序**的查法，不靠猜。

## 1. 先講反模式：大家常見的「亂查」

線上 API 變慢時，很多人會這樣做：

- **路燈效應**：只查自己會用的工具。會 `top` 就只看 `top`，CPU 不高就說「不是機器的問題」。
- **隨機改參數**：調大連線池、加 `GOGC`、加機器，改完好像好了，但不知道為什麼。
- **怪別人**：「一定是資料庫」「一定是網路」，沒有證據。

這些方法偶爾會成功，但很慢、不能重現，也學不到東西。Brendan Gregg（Netflix 前效能工程師、火焰圖發明人）提出的 **USE 方法**，就是為了解決這個問題。

## 2. USE 方法：每個資源問三個問題

先列出機器上所有的**資源**（CPU、記憶體、磁碟、網卡，在容器裡還有 cgroup 配額），然後對每一個資源問三個問題：

| 字母 | 意思 | 白話 | 比喻（收銀台） |
|---|---|---|---|
| **U**tilization | 使用率 | 資源有多少時間在忙 | 收銀員忙碌的時間比例 |
| **S**aturation | 飽和度 | 有多少工作**在排隊等** | 排隊的人數 |
| **E**rrors | 錯誤 | 有沒有出錯 | 刷卡失敗次數 |

為什麼要分開看 U 和 S？因為**使用率 70% 不代表沒問題**。如果工作是一波一波來的（例如每 100ms 湧進一批請求），平均 70% 的背後可能是「有時 100% 加上一大排在等」。**飽和度才是延遲的直接原因**：請求在排隊，就是在浪費時間。

對應到 Linux 指令：

| 資源 | U（使用率） | S（飽和度） | E（錯誤） |
|---|---|---|---|
| CPU | `mpstat -P ALL 1` 的 %usr+%sys | `vmstat 1` 的 `r` 欄 > CPU 核數；`/proc/pressure/cpu` | 很少見（MCE，看 `dmesg`） |
| 記憶體 | `free -m` 的 used/available | `vmstat` 的 `si/so`（swap 進出）；OOM kill；`/proc/pressure/memory` | `dmesg` 裡的 OOM、配置失敗 |
| 磁碟 | `iostat -xz 1` 的 `%util` | `iostat` 的 `aqu-sz`（佇列長度）、`await` 變高 | `dmesg` 的 I/O error |
| 網路 | `sar -n DEV 1` 的流量 ÷ 網卡頻寬 | `ss -s`、socket backlog 溢出（`nstat` 的 ListenDrops） | `sar -n EDEV 1`、TCP 重傳（`sar -n ETCP 1`） |
| **容器 CPU 配額** | cgroup 的 `cpu.stat` 的 usage | **`nr_throttled`、`throttled_usec`** | — |

最後一列是雲端實務最常漏掉的，後面的例子會用到。

> **PSI（Pressure Stall Information）**：Linux 4.20 以後的 `/proc/pressure/{cpu,memory,io}` 直接告訴你「過去 10 秒有百分之幾的時間，有任務因為等這個資源而卡住」。這幾乎就是現成的 S（飽和度），而且每個 cgroup 也有自己的一份。

## 3. 60 秒快速檢查清單

登入一台出問題的機器，先照順序跑這十個指令，60 秒內大概就知道問題在哪一層：

~~~bash
uptime              # load average：1/5/15 分鐘趨勢，是在變好還是變壞？
dmesg -T | tail     # OOM kill、TCP 丟包、磁碟錯誤，最容易被忽略
vmstat 1            # r=等 CPU 的數量，b=卡在 I/O 的數量，si/so=swap，us/sy/wa/st
mpstat -P ALL 1     # 每顆 CPU 的使用率：是不是只有一顆 100%（單執行緒瓶頸）？
pidstat 1           # 哪個行程吃 CPU
iostat -xz 1        # 磁碟：%util、await、aqu-sz
free -m             # 記憶體，注意看 available，不是 free
sar -n DEV 1        # 網卡流量
sar -n TCP,ETCP 1   # 每秒新連線數、TCP 重傳
top                 # 最後再整體看一次
~~~

幾個容易看錯的地方：

- **load average 不只算 CPU**。Linux 的 load 也包含 **D 狀態**（uninterruptible sleep，通常在等磁碟或 NFS）的任務。load 很高但 CPU 很閒，多半是 I/O 卡住了。
- **%st（steal）**：在雲端 VM 上，這是「hypervisor 把 CPU 給了別的 VM」的時間。st 很高，代表你被吵鬧的鄰居或 burstable 機型（例如 AWS t 系列的 CPU credit 用完）拖慢了，程式本身沒問題。
- **free 很小不代表記憶體不夠**。Linux 會把閒置記憶體拿去當 page cache（第 6 堂），要看 `available`。

## 4. 補充：RED 方法（看服務，不是看機器）

USE 看的是**資源**。對微服務來說，還要看**服務**本身，這就是 RED：

- **R**ate：每秒請求數
- **E**rrors：錯誤率
- **D**uration：延遲分布（看 p50、p99，不要只看平均）

實務上的順序通常是：**先用 RED 發現「哪個服務變慢」**（Grafana 儀表板、第 67 堂的 OpenTelemetry trace），**再用 USE 查「那台機器的哪個資源」**，最後用 **profiling** 查「程式的哪一行」。

## 5. perf：用取樣找出 CPU 花在哪裡

USE 告訴你「CPU 很忙」，但不知道**忙在哪個函式**。這時用 Linux 內建的 `perf`。

原理很簡單：**取樣（sampling）**。每秒中斷 CPU 99 次，每次記下「現在正在執行哪個函式，以及它的呼叫堆疊」。跑 30 秒後，某個函式出現在越多次取樣裡，代表它佔用的 CPU 越多。

~~~bash
# 全系統，每秒取樣 99 次，記錄呼叫堆疊（-g），跑 30 秒
sudo perf record -F 99 -a -g -- sleep 30
sudo perf report --stdio | head -50
~~~

為什麼是 99 不是 100？如果剛好用 100，取樣可能和某個每 10ms 跑一次的計時器工作**同步**，每次都剛好打到它（或剛好錯過），結果就會失真。用 99 可以避開這種巧合。

取樣的代價很低（約 1～2% 額外負擔），**可以在正式環境上跑**。這和「在每個函式進出都插樁記錄」的 tracing 不一樣，後者精確但很貴。

## 6. 火焰圖：把幾萬筆堆疊變成一張圖

`perf report` 輸出好幾千行，人看不完。火焰圖把它畫成一張圖：

~~~mermaid
flowchart LR
  A["perf record<br/>取樣"] --> B["perf script<br/>輸出原始堆疊"]
  B --> C["stackcollapse-perf.pl<br/>合併相同堆疊並計數"]
  C --> D["flamegraph.pl<br/>畫成 SVG"]
~~~

一張簡化的火焰圖長這樣（Go API 服務）：

~~~text
[         json.Marshal         ][  sql.Query  ][ regexp.Match ]   ← 越上面越深
[          handler.GetOrder (60%)              ][ middleware.Log ]
[                     net/http.(*conn).serve (85%)              ][ runtime.gcBgMarkWorker (15%) ]
[                                  all (100%)                                                  ]
~~~

**正確的讀法**（這是最常被誤解的部分）：

1. **y 軸是堆疊深度**：下面是呼叫者，上面是被呼叫者。**塔高不代表耗時多**，只代表呼叫層數多。
2. **x 軸不是時間！** 同一層的方塊依**字母順序**排列，左邊不代表比較早發生。
3. **寬度才是重點**：方塊越寬，代表它（含它呼叫的函式）佔用的 CPU 取樣越多。
4. **找「頂端很寬的平台」**：某個方塊上面沒有東西、自己又很寬，代表 CPU 真的花在**它自己的程式碼**上，這就是熱點。

上面這張圖告訴你：`json.Marshal` 很寬，是最大的熱點；GC 佔 15%，代表配置記憶體太多。改善方向就很清楚：減少序列化次數、換更快的 JSON 函式庫、用 `sync.Pool` 重用 buffer。

### On-CPU vs Off-CPU

perf 預設的火焰圖是 **on-CPU**：只看「CPU 正在執行什麼」。但很多慢的原因是**沒在跑**：等鎖、等資料庫、等磁碟、等網路。這時 CPU 很閒，on-CPU 火焰圖看不出問題。

這時要用 **off-CPU 分析**：記錄「執行緒被切出去時的堆疊，以及等了多久」。工具是第 61 堂提過的 eBPF，例如 bcc 的 `offcputime`，或 bpftrace。**CPU 高 → 看 on-CPU；CPU 低但很慢 → 看 off-CPU。**

## 7. 連到你熟悉的語言和環境

**Go**
- 最方便的是內建的 pprof：`import _ "net/http/pprof"`，然後 `go tool pprof -http=:8081 http://localhost:6060/debug/pprof/profile?seconds=30`，瀏覽器裡就有火焰圖。
- Go 預設保留 frame pointer，所以 `perf` 也能正確展開 Go 的堆疊。
- pprof 的 `block`、`mutex` profile 就是 Go 版的 off-CPU 分析（等鎖、等 channel）。

**C# / .NET**
- .NET 的程式碼是 JIT 即時編譯的，`perf` 只看到一堆記憶體位址，顯示成 `[unknown]`。要設 `DOTNET_PerfMapEnabled=1`，讓 runtime 把「位址 → 方法名」寫到 `/tmp/perf-<PID>.map`，perf 才看得懂。
- 更簡單的做法是用 .NET 自己的工具：`dotnet-counters`（即時看 GC、執行緒池佇列長度，這就是 USE 的 S）和 `dotnet-trace`（產生可以畫成火焰圖的 trace）。

**Docker / Kubernetes**
- 容器裡預設不能跑 `perf`（需要 `CAP_PERFMON` 或 `CAP_SYS_ADMIN`），通常改在**節點上**跑，再用 cgroup 過濾：`perf record -G <cgroup>`。
- 從節點看容器行程時，符號檔在容器的檔案系統裡，常常要另外處理才能看到函式名稱。
- **最重要的：CPU limit 的節流（throttling）**，見下一節的例子。

## 8. 實例：CPU 只有 35%，為什麼 p99 從 80ms 變成 900ms？

情境：你的 ERP 的 Go API 跑在 Kubernetes 上，Pod 設了 `resources.limits.cpu: "1"`，節點有 16 核。促銷那天 p99 延遲暴增，但監控顯示 Pod CPU 平均只有 35%。

**照 USE 查：**

1. CPU 使用率 35%：U 看起來沒問題。
2. CPU 飽和度：看 cgroup 的 `cpu.stat`：

~~~bash
cat /sys/fs/cgroup/cpu.stat
# usage_usec 8823412000
# nr_periods 91234
# nr_throttled 38211      ← 42% 的週期被節流！
# throttled_usec 1290412345
~~~

**原因**：CPU limit 是用 CFS 頻寬控制實作的（第 12 堂的 cgroup）：每 **100ms** 為一個週期，limit 1 核 = 每個週期最多用 100ms 的 CPU 時間。舊版 Go 的 `GOMAXPROCS` 預設等於**節點的核數 16**，所以請求一多、或 GC 啟動時，16 個執行緒同時跑，**只要約 6ms 就把這個週期的 100ms 額度用完**，接下來的 94ms 整個 Pod 被凍結。剛好在這段時間進來的請求，就會多等將近 100ms，而且一個請求可能撞上好幾次。

平均使用率 35% 完全看不出來，因為「平均」把「6ms 全力衝刺 + 94ms 被凍結」攤平了。**這就是為什麼 USE 要分開看 S。**

~~~text
一個 100ms 週期（limit = 1 核，GOMAXPROCS = 16）
0ms   6ms                                             100ms
|█████|░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░|
 16 條執行緒全力跑    被節流：整個 Pod 凍結，請求只能等
 用完 100ms 額度
~~~

**修法：**
- 讓 `GOMAXPROCS` 等於 limit：**Go 1.25 起，runtime 會自動讀 cgroup 的 CPU limit 來設定 GOMAXPROCS**；更舊的版本用 `go.uber.org/automaxprocs`，或直接設環境變數 `GOMAXPROCS=1`。
- 重新評估 limit：很多團隊對延遲敏感的服務**只設 requests、不設 CPU limit**，避免節流（記憶體 limit 還是要設）。
- 監控加上 `container_cpu_cfs_throttled_periods_total` 這個指標（cAdvisor 提供），把節流當成一級告警。

## 9. 本堂重點

- 先用 **RED** 找出哪個服務慢，再用 **USE** 查哪個資源，最後用 **profiling** 查哪一行程式。
- **飽和度（排隊）才是延遲的直接原因**，平均使用率會騙人。
- load average 包含 I/O 等待；雲端要看 %st；容器要看 `nr_throttled`。
- perf 用 99 Hz 取樣，成本低，可以在正式環境跑。
- 火焰圖：**看寬度，不看高度；x 軸不是時間**。
- CPU 高看 on-CPU，CPU 低但慢看 off-CPU。

下一堂（第 77 堂）：**限流、重試、熔斷與冪等設計**，接續第 75 堂的重試風暴，從程式設計的角度講清楚怎麼做才安全。

## 小測驗

1. 一台 8 核的伺服器，`uptime` 顯示 load average 是 24，但 `mpstat` 顯示 CPU 有 85% 是 idle。(a) 這可能是什麼情況？(b) 接下來你會用哪些指令確認？

2. 同事看著一張 Go 服務的火焰圖說：「最左邊那座 `encoding/json.Marshal` 塔是最先發生的，所以是啟動時的瓶頸；最高的那座塔是 `runtime.gcBgMarkWorker`，堆疊最深，所以最耗 CPU。」(a) 他哪裡說錯了？(b) 正確應該怎麼看？

3. 一個 C# .NET 服務跑在 Docker 裡（CPU limit 2 核）。你在節點上跑 `perf` 畫火焰圖，結果一大片都是 `[unknown]` 和十六進位位址。另外，服務平均 CPU 只有 30%，但 p99 每隔幾秒就飆高一次。(a) 為什麼是 `[unknown]`？怎麼修？(b) p99 週期性飆高，你會先檢查什麼？

<details><summary>參考答案</summary>

1. **(a)** Linux 的 load average 除了「正在跑和等 CPU 的任務」，還包含 **D 狀態（uninterruptible sleep）** 的任務，通常是卡在磁碟 I/O 或 NFS 等網路檔案系統。CPU 很閒但 load 很高，最可能是大量執行緒卡在 I/O：磁碟太慢或壞掉、NFS／EBS 卡住、或者記憶體不足導致大量 swap。**(b)** `vmstat 1` 看 `b` 欄（卡在 I/O 的任務數）和 `wa`；`iostat -xz 1` 看 `%util`、`await`、`aqu-sz`；`ps -eo state,pid,cmd | grep '^D'` 找出 D 狀態的行程，再看 `cat /proc/<pid>/stack` 卡在哪個核心函式；`cat /proc/pressure/io` 看 I/O 壓力；`dmesg -T | tail` 看有沒有 I/O error 或 `hung task` 訊息；`mount` 和 `df` 確認有沒有掛掉的 NFS。

2. **(a)** 兩個都錯。火焰圖的 **x 軸不是時間**，同一層的方塊依字母順序排列，`encoding/...` 排在左邊只是因為字母 e 比較前面，和發生時間無關。**塔的高度只代表呼叫層數**，GC 的堆疊深不代表它耗 CPU 多。**(b)** 要看**寬度**：方塊越寬，佔的 CPU 取樣越多。特別找「頂端沒有被其他方塊蓋住、自己又很寬」的平台，那是 CPU 真正花在它自己程式碼上的熱點。如果 `gcBgMarkWorker` 真的很寬，代表 GC 負擔大，應該用 pprof 的 `alloc_space` 找出配置最多的地方，減少配置（重用 buffer、`sync.Pool`、避免不必要的字串轉換），或調整 `GOGC`／`GOMEMLIMIT`。如果想看時間順序，要用 Go 的 `go tool trace`，或火焰圖的變體「flame chart」。

3. **(a)** .NET 的方法是執行時 JIT 編譯的，機器碼放在動態配置的記憶體裡，沒有一般的符號表，perf 不知道那些位址對應哪個方法。修法：啟動容器時設 `DOTNET_PerfMapEnabled=1`，runtime 會把對應表寫到 `/tmp/perf-<PID>.map`。但因為容器有自己的 PID namespace 和檔案系統，節點上的 perf 要能讀到這個檔案，而且檔名要用**節點看到的 PID**，通常要把檔案從容器複製出來並改名，或掛載共用的 `/tmp`。更簡單的替代方案是在容器裡用 `dotnet-trace collect` 產生 trace，再用 PerfView 或 speedscope 看火焰圖。**(b)** 先檢查 **CPU 節流**：`cat /sys/fs/cgroup/cpu.stat` 看 `nr_throttled` 和 `throttled_usec` 是不是持續上升，或看 `container_cpu_cfs_throttled_periods_total` 指標。平均 30% 不代表每個 100ms 週期都沒用完額度，GC 或突發請求可能在幾毫秒內用完 2 核的額度，然後整個容器被凍結到週期結束。再用 `dotnet-counters` 看 GC 次數、GC 暫停時間、執行緒池佇列長度是否和 p99 飆高同步；以及節點的 `%st`（steal）是否升高。修法視原因而定：調高或移除 CPU limit（保留 requests）、減少配置以降低 GC 頻率、或增加副本數分散負載。

</details>
