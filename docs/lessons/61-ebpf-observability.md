# 第 61 堂：eBPF 與可觀測性

> 位置：**進階主題第一堂**，落在「作業系統」層，但服務的是最上層的維運。前面 60 堂學了系統怎麼運作；這堂學**怎麼在不改程式、不重開機的情況下，看見系統內部正在發生什麼**。它會用到第 3 堂（系統呼叫、使用者態/核心態）、第 7 堂（epoll）、第 12 堂（容器）、第 13～15 堂（封包與 TCP）的知識。

## 0. 先公布第 60 堂測驗答案

1. **(a)** 20 個 worker 都會掃到**同一批**最早到期的列。第一個 worker 鎖住後，其他 19 個都在**排隊等這把列鎖**（第 30 堂）。等它 commit 後重新檢查，發現狀態已變成 running，就拿不到東西。結果 worker 幾乎被**序列化**，吞吐量接近只有一個 worker，還有大量鎖等待。`SKIP LOCKED` 讓每個 worker 直接跳過別人鎖住的列，各拿各的。**(b)** 長交易有三個問題：(1) 列鎖和連線被占住 30 秒，連線池很快耗盡（第 20 堂）；(2) 長交易讓 MVCC 的舊版本無法被 vacuum 回收（第 31 堂），表會膨脹變慢；(3) worker 當機時交易回滾，但外部 API 可能**已經成功**，任務又變回 pending，造成重複呼叫。**改法**：用短交易「搶任務 + 設 status=running、lease_until」後立刻 commit；在交易**外**呼叫 API，期間定期心跳延長 lease；完成後再用另一個短交易寫結果（加上 `WHERE id=$1 AND locked_by=$2`，防止任務已被別人接手），並搭配冪等鍵。

2. **(a)** 兩台都以為自己是主，**報表產生兩份**（甚至寄出兩封 Email）。這是「舊主不知道自己被換掉」的經典情況（第 37 堂）。**(b)** **不能**。GC 停頓、VM 被暫停、網路分區的時間**沒有上限**，TTL 拉多長都可能被超過；而且 TTL 越長，主真的掛掉時接手越慢，犧牲可用性。lease 只能降低機率，不能保證正確。**(c)** 兩種方法：① **冪等鍵 / 唯一約束**：報表任務用 `report:daily:2026-12-09` 當 idempotency_key，DB 的 UNIQUE 索引讓第二次插入失敗，不管誰是主都只有一份；② **fencing token**：用 etcd 的 lease revision（或遞增 term）當 token，寫入時帶上，DB 只接受 token ≥ 已記錄的最大值，舊主（token 較小）的寫入會被拒絕。實務上兩者常一起用。

3. ① **HTTP 逾時（90 秒）大於 lease（60 秒）**：請求還沒回來，lease 就過期，回收器把任務交給另一個 worker，**同一張發票被送兩次**。改法：逾時要明顯小於 lease（例如逾時 30 秒、lease 120 秒），或長任務定期心跳；並以發票編號當冪等鍵，重試前先查 MyInvois 上的狀態。② **固定每 1 秒重試**：MyInvois 暫時故障或回 429 時，5 秒內就把 5 次機會用完，還會和其他任務一起重試形成尖峰（thundering herd）。改法：**指數退避 + 隨機 jitter**，遵守 `Retry-After`，並區分暫時性錯誤（逾時、5xx、429 → 重試）和永久性錯誤（400 驗證失敗 → 直接進死信）。5 次用完要進死信並發警報。

## 1. 問題：線上服務變慢，但你什麼都看不到

情境：你的 Go API 跑在 Docker 裡，p99 延遲突然從 50ms 變成 800ms。你有 log、有 Prometheus 指標，但它們只告訴你「慢了」，不告訴你**慢在哪裡**：

- 是 CPU 被別的容器搶走（第 2 堂排程、第 12 堂 cgroup）？
- 是 page fault 太多（第 5 堂）？
- 是磁碟 I/O 卡住（第 6 堂）？
- 是 TCP 重傳（第 16 堂）？
- 還是 DNS 查詢很慢（第 18 堂）？

這些事情都發生在**核心裡**。傳統做法有三種，各有痛點：

| 做法 | 問題 |
|---|---|
| 在程式裡加 log / metrics | 要改程式、重新部署；而且只看得到「你的程式」，看不到核心 |
| 寫核心模組（kernel module） | 一個 bug 就讓整台機器當機（kernel panic）；要針對核心版本編譯 |
| strace / tcpdump | strace 用 ptrace，每個系統呼叫都要停下來切換，**慢 10～100 倍**，不能在正式環境長時間開 |

**eBPF** 解決的就是這個：讓你把一小段程式**安全地**放進核心裡執行，掛在某個事件上（系統呼叫、函式進入、封包到達…），在核心內就把資料彙總好，開銷很低，而且不用改核心、不用重開機。

## 2. eBPF 是什麼？

一句話：**eBPF 是核心裡的一台小型、受限制、會被驗證的虛擬機。**

可以用你熟悉的東西類比：

- 像 **JavaScript 之於瀏覽器**：瀏覽器讓你跑一段網頁上的程式碼，但放在沙盒裡，不能亂碰你的檔案。eBPF 讓你在核心裡跑程式碼，但先經過檢查，確保不會弄壞核心。
- 像 **C# 的 IL / JIT**：你的程式先編譯成 eBPF bytecode（類似 IL），載入核心後再被 JIT 編譯成原生機器碼，所以跑起來很快。

名字的由來：BPF 原本是 1992 年的 "Berkeley Packet Filter"，是 tcpdump 用來在核心裡過濾封包的。2014 年 Linux 把它擴充（extended）成通用的執行環境，所以叫 eBPF。今天它早就不只用在封包了。

## 3. 核心機制：一段 eBPF 程式的一生

~~~mermaid
flowchart LR
    A["你寫的程式<br/>(C / Rust / bpftrace)"] --> B["編譯成 eBPF bytecode<br/>(clang/LLVM)"]
    B --> C["bpf() 系統呼叫<br/>載入核心"]
    C --> D{"Verifier 驗證器<br/>安全嗎？"}
    D -- 否 --> E["拒絕載入"]
    D -- 是 --> F["JIT 編譯成<br/>x86/ARM 機器碼"]
    F --> G["掛到 hook 上<br/>(kprobe / tracepoint / XDP…)"]
    G --> H["事件發生時執行<br/>結果寫進 BPF map"]
    H --> I["使用者態程式<br/>讀 map、顯示、送 Prometheus"]
~~~

拆成五個關鍵零件：

### 3.1 Verifier（驗證器）：安全的關鍵

載入前，核心會**靜態分析**你的程式，證明它「一定安全」才放行。它檢查：

- **一定會結束**：不能有無限迴圈（早期完全不准迴圈，現在只准有上限的迴圈）。所以 eBPF 程式不能把核心卡死。
- **不會亂讀記憶體**：每個指標存取前都要檢查邊界，例如讀封包前要先確認 `data + 長度 <= data_end`。沒檢查就不給過。
- **只呼叫允許的 helper 函式**：不能呼叫任意核心函式，只能用核心提供的白名單（例如取得目前時間、目前 PID、讀寫 map）。
- **程式大小有限**：指令數有上限。

這就是 eBPF 和核心模組最大的差別：**核心模組寫錯會讓機器當機，eBPF 寫錯只會被拒絕載入。** 代價是有些程式寫起來比較彆扭，因為你得「說服」驗證器。

### 3.2 Hook（掛載點）：在哪裡觸發

| Hook 類型 | 觸發時機 | 例子 |
|---|---|---|
| **tracepoint** | 核心預先埋好的穩定追蹤點 | `sched:sched_switch`（每次切換行程）、`syscalls:sys_enter_openat` |
| **kprobe / kretprobe** | 任何核心函式的進入 / 返回 | `tcp_retransmit_skb`（TCP 重傳時） |
| **uprobe / uretprobe** | **使用者程式**的函式進入 / 返回 | 你 Go 程式裡的某個函式、OpenSSL 的 `SSL_write` |
| **perf event** | 定時取樣（例如每秒 99 次） | CPU profiling、火焰圖 |
| **XDP** | 網卡驅動收到封包的最早時刻 | DDoS 過濾、負載平衡 |
| **tc** | 封包經過流量控制層 | 容器網路政策 |
| **cgroup / LSM** | 行程連線、存取檔案等安全事件 | 限制容器只能連特定 IP |

tracepoint 是穩定的介面（核心版本升級也不太會變）；kprobe 可以掛任何函式，但函式名稱可能隨核心版本改變，比較脆弱。

### 3.3 BPF Map：核心和使用者態之間的共享資料

eBPF 程式本身不能 printf 一大堆東西給你（太慢），它把結果存進 **map**，使用者態程式再去讀。map 是核心裡的鍵值結構，有很多種：hash、array、per-CPU array、ring buffer、LRU hash…

**重點**：資料在核心內就**彙總**好。例如「每個 PID 呼叫了幾次 read」，核心內直接 `count[pid]++`，使用者態每秒讀一次就好。不必把每個事件都複製到使用者態（第 3 堂講過，跨越使用者態/核心態是有成本的）。這是 eBPF 開銷低的主因。

### 3.4 為什麼比 strace 快這麼多？

~~~text
strace（ptrace）每個系統呼叫：
  程式 → 核心 → 停下程式 → 切到 strace 行程 → strace 讀暫存器 → 切回 → 繼續
  （每次都兩次以上的 context switch，第 2 堂）

eBPF 每個系統呼叫：
  程式 → 核心 → 執行幾十條 JIT 過的指令，count[pid]++ → 繼續
  （沒有切換，留在核心內）
~~~

一個是「每次都打電話回總部報告」，一個是「在現場的記帳本上畫一筆，下班再交」。

## 4. 小例子：用 bpftrace 一行看見系統

bpftrace 是 eBPF 的「awk」，一行就能寫追蹤腳本。（需要 root，在 Linux 主機上執行；Docker Desktop for Mac 的 VM 裡也能跑，但要 privileged 容器。）

**例 1：哪個程式在開哪些檔案？**

~~~bash
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
~~~

輸出類似：

~~~text
myapi /etc/ssl/certs/ca-certificates.crt
myapi /app/config.yaml
postgres base/16384/2619
~~~

`comm` 是行程名稱，`args->filename` 是 openat 的參數。你不用改 myapi 一行程式。

**例 2：read() 的延遲分布（直方圖）**

~~~bash
sudo bpftrace -e '
tracepoint:syscalls:sys_enter_read /comm == "myapi"/ { @start[tid] = nsecs; }
tracepoint:syscalls:sys_exit_read  /@start[tid]/ {
  @us = hist((nsecs - @start[tid]) / 1000);
  delete(@start[tid]);
}'
~~~

這段做了三件事：進入 read 時記下時間（存在以執行緒 ID 為鍵的 map）；離開時算出耗時、放進直方圖；刪掉暫存。按 Ctrl-C 後印出：

~~~text
@us:
[0]          12034 |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|
[1]           3051 |@@@@@@@@@                           |
[2, 4)         812 |@@                                  |
...
[512, 1K)       47 |                                    |
~~~

大部分 read 不到 1 微秒（命中 page cache，第 6 堂），但有一小撮花了 0.5～1 毫秒，那就是真的去磁碟讀的。**直方圖比平均值有用得多**：平均值會把這一小撮慢請求藏起來，而 p99 延遲正是被它們拉高的。

**例 3：TCP 重傳是誰造成的？**

~~~bash
sudo bpftrace -e 'kprobe:tcp_retransmit_skb { @[comm] = count(); }'
~~~

如果 myapi 的重傳數一直在漲，問題可能在網路（第 16 堂的壅塞控制），而不是你的程式碼。

## 5. 連到你熟悉的實務

### 5.1 Go 程式的 uprobe 小陷阱

uprobe 可以掛在 Go 函式上，但 **uretprobe（函式返回）在 Go 上容易出事**。原因跟第 51 堂有關：goroutine 的 stack 會**動態成長並搬移**，uretprobe 的做法是改寫 stack 上的返回位址，stack 一搬就壞掉，可能讓程式崩潰。實務工具（例如 OpenTelemetry 的 Go eBPF auto-instrumentation）改用「找出函式裡每個 RET 指令的位置，分別掛 uprobe」來避開。

C# / .NET 因為是 JIT，函式位址在執行時才決定，uprobe 不好掛；.NET 比較常用它自己的 EventPipe / `dotnet-trace`，或從核心層（系統呼叫、網路）觀察。

### 5.2 Docker 與 Kubernetes：eBPF 天生就「看得見所有容器」

第 12 堂說過，容器只是加了 namespace 和 cgroup 的普通行程，**大家共用同一個核心**。所以在主機上放一支 eBPF 程式，就能看見主機上**所有容器**的系統呼叫和網路，再用 cgroup ID 對應回是哪個 Pod。這就是很多雲端工具的底層：

| 工具 | 用 eBPF 做什麼 |
|---|---|
| **Cilium** | Kubernetes 網路（CNI）、取代 kube-proxy 的 iptables 規則做負載平衡（第 21 堂）、網路政策 |
| **Hubble**（Cilium 的） | 看 Pod 之間的流量、HTTP/DNS 請求，不用 sidecar |
| **Falco / Tetragon** | 安全偵測：容器裡有人開了 shell、讀了 /etc/shadow 就發警報 |
| **Pixie、Parca、Pyroscope** | 不改程式的 CPU profiling、火焰圖 |
| **Datadog、New Relic、Grafana Beyla** | 自動抓 HTTP/gRPC 請求延遲，零程式碼埋點 |
| **Katran（Meta）**、**Cloudflare** | 用 XDP 在網卡驅動層做 L4 負載平衡、擋 DDoS 封包 |

一個有趣的對比：傳統 service mesh（Istio）在每個 Pod 旁邊加一個 Envoy sidecar 來看流量，每個請求要多繞兩次使用者態代理；Cilium 這類方案把一部分工作放到核心的 eBPF 裡，省掉一些繞路。

### 5.3 XDP：為什麼它特別快

第 13～14 堂講封包旅程：網卡 → 驅動 → 配置 sk_buff 結構 → 網路堆疊（IP、TCP）→ socket → 你的程式。**XDP 掛在最前面，在配置 sk_buff 之前**就執行。它可以回傳：

- `XDP_DROP`：直接丟掉（擋 DDoS，連記憶體都還沒配置）
- `XDP_PASS`：交給正常網路堆疊
- `XDP_TX` / `XDP_REDIRECT`：直接從網卡送回去或轉到別張網卡（負載平衡器）

所以單核每秒能處理上千萬個封包。

## 6. 可觀測性的全貌：eBPF 在哪裡？

「可觀測性」（observability）常說的三大支柱：

| 支柱 | 回答什麼 | 例子 |
|---|---|---|
| **Metrics 指標** | 「有沒有問題？多嚴重？」 | Prometheus：QPS、錯誤率、p99 |
| **Logs 日誌** | 「當時發生了什麼事？」 | 結構化 JSON log |
| **Traces 追蹤** | 「一個請求經過了哪些服務、卡在哪？」 | OpenTelemetry、Jaeger |

很多人再加第四個：**Profiles（持續剖析）**，回答「CPU 時間花在哪一行程式碼」。

eBPF 不是第五根柱子，而是一種**收集方式**：它能從核心產生這四種資料，而且**不用改程式**。實務上的定位：

- **應用層的業務意義**（這個請求是哪個客戶、哪張發票）→ 還是要你在程式裡用 OpenTelemetry SDK 埋點。
- **系統層的真相**（排程延遲、磁碟、TCP、DNS、所有容器）→ eBPF 最擅長。

兩者互補，不是互相取代。

~~~mermaid
flowchart TB
    subgraph U[使用者態]
      APP["Go / C# 服務<br/>OpenTelemetry SDK 埋點"]
      AGENT["eBPF agent<br/>(讀 BPF map)"]
    end
    subgraph K[核心]
      P1["syscall tracepoint"]
      P2["TCP kprobe"]
      P3["sched_switch"]
      MAP[("BPF maps")]
      P1 --> MAP
      P2 --> MAP
      P3 --> MAP
    end
    MAP --> AGENT
    APP --> COL["OTel Collector"]
    AGENT --> COL
    COL --> BACK["Prometheus / Grafana / Jaeger"]
~~~

## 7. 限制與注意事項（安全第一）

- **需要高權限**：載入 eBPF 程式需要 root 或 `CAP_BPF` / `CAP_SYS_ADMIN` 能力。給容器這種權限，等於給它看見整台主機的能力。只把它給你信任的監控 agent，不要隨便給應用容器 `--privileged`。
- **eBPF 本身也是攻擊面**：驗證器曾經出過 bug，讓惡意程式繞過檢查。所以大多數發行版預設關閉「非特權使用者使用 eBPF」（`kernel.unprivileged_bpf_disabled`）。保持核心更新。
- **核心版本差異**：舊核心功能少。現代做法是 **CO-RE（Compile Once – Run Everywhere）**搭配 BTF（核心型別資訊），讓同一個編譯好的程式在不同版本核心上都能跑。
- **只有 Linux**：Windows 有 eBPF for Windows 專案，但生態遠不如 Linux。macOS 沒有（它有 DTrace，是 eBPF 的精神前輩）。你的 MacBook 上要玩，得在 Linux VM 或 Docker 的 Linux VM 裡。
- **託管服務的限制**：AWS Fargate、Cloud Run 這類「不給你主機」的服務，通常不能載入自己的 eBPF 程式。要用 eBPF，你得能控制節點（EC2、GKE 標準模式的節點等）。
- **開銷低不等於零**：在每秒百萬次的事件上掛 eBPF（例如每個封包、每次 malloc），累積起來還是會有感。先掛低頻率的事件，或用取樣。

## 8. 重點回顧

1. eBPF = 核心裡一台**受驗證的小型虛擬機**：bytecode → verifier 檢查 → JIT → 掛到 hook。
2. **Verifier** 保證程式一定會結束、不亂讀記憶體，所以寫錯只會被拒絕，不會讓核心當機。
3. **Hook** 決定何時執行：tracepoint（穩定）、kprobe（任何核心函式）、uprobe（使用者程式函式）、XDP（網卡最前端）。
4. **BPF map** 讓資料在核心內彙總，只把結果交給使用者態，所以比 strace 快非常多。
5. 因為容器共用核心，eBPF 在主機上就能看見**所有容器**，是 Cilium、Falco、Pixie 等雲原生工具的基礎。
6. eBPF 是**收集方式**，與 OpenTelemetry 的應用層埋點互補。

## 9. 小測驗（答案下一堂公布）

1. 你在正式環境的 Go API 上用 `strace -f -p <pid>` 追查延遲問題，結果 API 的 p99 延遲從 800ms 變成 5 秒，被同事緊急叫停。**(a)** 為什麼 strace 會讓程式慢這麼多？請用「使用者態/核心態切換」來解釋。**(b)** 改用 eBPF 的話，同樣是「統計每個系統呼叫的耗時」，為什麼開銷小很多？請提到 BPF map。

2. 同事寫了一支 eBPF 程式，內容是「收到封包時，用一個 while 迴圈一直往下找，直到找到 HTTP header 的結尾為止」，結果載入時被拒絕。**(a)** 是哪個元件拒絕的？最可能的原因是什麼？**(b)** 這個「寫錯就拒絕載入」的設計，和傳統核心模組比，對正式環境有什麼好處？

3. 你的公司把服務部署在 Kubernetes 上，安全團隊想偵測「任何容器裡有人執行了 `/bin/sh`」。**(a)** 為什麼在**主機**上放一支 eBPF 程式，就能看見所有容器裡的行程，而不用在每個容器裡安裝東西？（提示：第 12 堂）**(b)** 這支監控 agent 需要什麼權限？給它這種權限有什麼風險？**(c)** 如果服務是部署在 AWS Fargate 上，這個方案還能用嗎？為什麼？

<details><summary>參考答案</summary>

1. **(a)** strace 用 ptrace 機制。目標程式**每一次**進入和離開系統呼叫，核心都要把它**停下來**，切換到 strace 行程讓它讀暫存器、印出內容，再切回目標程式繼續跑。每個系統呼叫多了好幾次 context switch 和使用者態/核心態切換（第 2、3 堂），而 Go API 每秒有大量 read/write/epoll_wait 呼叫，累積起來就慢了好幾倍。加上 `-f` 會追蹤所有執行緒，開銷更大。**(b)** eBPF 程式掛在 tracepoint 上，**直接在核心內執行**，不用停下目標程式、不用切換到另一個行程。它只做幾十條 JIT 過的指令，例如進入時把時間存進以 tid 為鍵的 map，離開時算出耗時、更新直方圖 map。資料在**核心內彙總**，使用者態工具每秒才去讀一次 map，不必把每個事件都複製出來。

2. **(a)** 是 **verifier（驗證器）**拒絕的。最可能的原因是這個 while 迴圈**沒有明確上限**，驗證器無法證明它一定會結束（例如收到一個沒有 header 結尾的惡意封包，迴圈就跑不完）。另一個可能是迴圈裡讀封包內容前，沒有先檢查 `指標 + 長度 <= data_end`，驗證器無法確定不會越界讀取。改法：設定最大迴圈次數（例如最多看 512 個位元組），每次讀取前檢查邊界。**(b)** 傳統核心模組沒有這種檢查，一個無窮迴圈或錯誤指標就會讓**整台機器 kernel panic 或卡死**，正式環境上所有服務一起掛。eBPF 把錯誤擋在**載入前**，最壞情況是「工具不能用」，而不是「機器當機」，所以敢在正式環境上用。

3. **(a)** 第 12 堂說過，容器只是加了 namespace 和 cgroup 的普通 Linux 行程，主機上所有容器**共用同一個核心**。容器裡執行 `/bin/sh` 一樣會呼叫核心的 execve 系統呼叫。在主機核心的 execve tracepoint（或 LSM hook）上掛 eBPF，就能看見所有容器的 execve，再用行程的 cgroup ID 或 namespace 對應回是哪個 Pod。Falco、Tetragon 就是這樣做的，通常以 DaemonSet 在每個節點跑一個 agent。**(b)** 需要 root 或 `CAP_BPF`、`CAP_PERFMON`（舊核心要 `CAP_SYS_ADMIN`）這類高權限，通常是 privileged 容器。風險是：這個 agent 能看見主機上**所有**容器的活動，甚至讀取部分記憶體內容；如果 agent 本身被攻破，或映像被換成惡意版本，攻擊者就等於拿到整個節點。所以只用可信任來源的 agent、鎖定映像版本、限制誰能部署 DaemonSet。**(c)** 通常**不能**。Fargate 是無伺服器容器，AWS 管理底層主機，不給你節點權限，也不能跑 privileged 容器或 DaemonSet，所以無法載入自己的 eBPF 程式。只能改用應用層的方案（例如在容器裡跑不需要特權的偵測，或用 AWS 提供的託管安全服務，例如 GuardDuty 的 runtime monitoring），或把需要 eBPF 監控的工作負載移到自己能控制節點的 EC2 / EKS 節點上。

</details>
