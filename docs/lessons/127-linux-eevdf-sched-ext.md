# 第 127 堂：Linux 新排程器 EEVDF 與 sched_ext（用 eBPF 寫自訂排程器）

> **整體架構定位**：這是進階第十二組（127～132）的第一堂，回到**作業系統**的核心：CPU 排程。第 2 堂講過排程的基本觀念（公平、回應時間、吞吐），第 51 堂講過 Go 在使用者態的 GMP 排程器，第 61 堂講過 eBPF。這堂把三者接起來：Linux 6.6 用 **EEVDF** 取代了用了 16 年的 CFS 挑任務方式，Linux 6.12 又加入 **sched_ext**，讓你用 eBPF 程式自己寫排程器。

---

## 零、先公布第 126 堂小測驗答案

1. **預留題**：(a) 損益平衡點是使用率 u > 1 − d = 0.5。60% 大於 50%，**該買**：預留成本是全價的 0.5 倍，隨需是 0.6 倍。30% 就**不該買**：隨需只要 0.3 倍，比預留的 0.5 倍便宜。(b) 風險包括：架構可能改變（例如從 VM 搬到 Cloud Run 或 GKE Autopilot，資源型承諾就用不到）、客戶合約比 3 年短、機型換代、用量預測不準。可以改買 1 年期、彈性較大的支出型承諾（spend-based / Savings Plans），或只承諾確定會用到的基礎量。

2. **容量題**：(a) Little's Law：L = 800 × 0.25 = 200 個同時請求。每台有效容量 80 × 0.6 = 48。200 ÷ 48 ≈ 4.17，無條件進位得 5 台，加 1 台容錯 = **6 台**。(b) 等待時間大約和 1/(1 − ρ) 成正比，利用率接近 100% 時延遲會暴增；突發流量沒有緩衝，一台掛掉其他台立刻過載，引發連鎖故障；自動擴展開新實例也要時間，餘裕就是在撐這段空窗。

3. **Spot 題**：只有 **(a) 適合**。(b) etcd 被收回就會掉節點，多台同時被收回會失去過半數，整個叢集停擺，而 Spot 常在同一時間、同一區大量收回。(c) 付款 API 要高可用，中斷會造成交易失敗或重複扣款的風險。(a) 的設計：工作切成小批（每份 PDF 一個任務）放進佇列（Pub/Sub 或 Cloud Tasks）；每份處理完**冪等**寫入（第 77 堂，用文件 ID 當 key，重跑不會重複建單）；收到收回通知（GCP 約 30 秒）時處理 SIGTERM，把做到一半的任務放回佇列；再設一個截止時間，來不及就改用隨需機器補跑。

---

## 一、排程器要回答的兩個問題

一顆 CPU 上有一堆「可執行」的執行緒，排程器每次都要決定：

1. **分多少**：長期來看，每個任務該拿到多少比例的 CPU？（公平性、權重）
2. **多快輪到**：一個任務醒來之後，要等多久才能跑？（延遲）

CFS 很擅長回答第 1 題，但第 2 題只能靠一堆經驗法則。EEVDF 的重點就是**把這兩題分開回答**。

Linux 的排程類別由高到低是：

```mermaid
flowchart LR
  A[stop<br/>核心內部] --> B[deadline<br/>SCHED_DEADLINE] --> C[rt<br/>SCHED_FIFO / RR] --> D[fair<br/>SCHED_NORMAL<br/>CFS → EEVDF] --> E[ext<br/>SCHED_EXT<br/>eBPF 排程器] --> F[idle]
```

高類別有任務可跑，低類別就輪不到。你的 Go 服務、.NET API、Docker 容器裡的程式，幾乎全部跑在 **fair** 這一層。

---

## 二、CFS 回顧：vruntime 與紅黑樹

CFS（Completely Fair Scheduler，2007 年進入 Linux 2.6.23）的想法：

- 每個任務有一個 **vruntime（虛擬執行時間）**。實際跑了 Δt，vruntime 增加 Δt × (1024 / weight)。
- **weight** 來自 nice 值：nice 0 是 1024，nice 每差 1，權重大約差 1.25 倍。權重越大，vruntime 長得越慢，所以拿到的 CPU 越多。
- 所有可執行任務依 vruntime 放進**紅黑樹**，每次挑**最左邊**（vruntime 最小、最「吃虧」）的任務跑。

CFS 的問題出在「多快輪到」：

- 時間片長度由 sched_latency、min_granularity 這類參數間接算出，還有「剛醒來的任務要補償多少」的 sleeper bonus 等經驗法則。
- 想要低延遲（例如音訊、UI、遊戲、網路請求處理），唯一的工具是**調高權重**（nice 調低），但這等於也拿走了更多 CPU 份額。「我不需要更多 CPU，只想早點輪到」這件事，CFS 表達不出來。

---

## 三、EEVDF：Earliest Eligible Virtual Deadline First

EEVDF 來自 1995 年 Stoica 和 Abdel-Wahab 的論文。Peter Zijlstra 把它實作進 Linux，**6.6 版（2023 年 10 月）**起取代 CFS 的挑選邏輯。vruntime、權重、紅黑樹都還在，變的是「挑誰」。

### 3.1 三個概念

1. **V（系統的平均虛擬時間）**：所有可執行任務 vruntime 的加權平均，代表「理想上大家應該跑到哪裡」。
2. **lag（落後量）**：任務「應得的服務」減「實際拿到的服務」，大約正比於 V − vruntime。
   - lag ≥ 0：還沒拿夠，**eligible（有資格跑）**。
   - lag < 0：已經拿超過了，先等一下。
3. **virtual deadline（虛擬截止時間）**：任務每要一份時間片（slice / request）r，就算出 vd = 開始時的 vruntime + r / weight。

**規則**：在所有 eligible 的任務中，挑 **virtual deadline 最早**的那個。

- **權重**決定「分多少」（vruntime 長多快）。
- **slice** 決定「多快輪到」：slice 小，deadline 就近，比較早被挑中，但每次只跑一小段；長期份額仍由權重決定。

### 3.2 算一次看看

兩個任務，A 權重 2、B 權重 1，slice 都是 2 ms。vruntime 每跑 Δt 增加 Δt / weight（為了好算，把 1024 拿掉）。

| 步驟 | A vruntime | B vruntime | V（加權平均） | 誰 eligible | deadline | 挑誰 |
|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | A、B | A: 0+2/2=1，B: 0+2/1=2 | **A**（跑 2 ms） |
| 2 | 1 | 0 | (2·1+1·0)/3≈0.67 | 只有 B（A 超前） | B: 2 | **B**（跑 2 ms） |
| 3 | 1 | 2 | (2·1+1·2)/3≈1.33 | 只有 A | A: 1+1=2 | **A** |
| 4 | 2 | 2 | 2 | A、B | A: 2+1=3，B: 2+2=4 | **A** |

跑下去會是 A、B、A、A、B、A…，A 拿到約 2/3 的 CPU，正好是權重比 2:1。「eligible」這道門檻保證超前的任務不會一直霸佔 CPU；「最早 deadline」讓 slice 短的任務更早輪到。

### 3.3 睡醒的任務怎麼辦

CFS 用經驗法則決定醒來的任務 vruntime 要放哪。EEVDF 改成**保留 lag**：任務睡著前落後多少，醒來就接著落後多少（並隨時間衰減），不再靠 sleeper bonus 亂補償。這讓行為更可預測，也比較難被「故意短暫睡一下來插隊」的程式利用。

### 3.4 可以自訂 slice

Linux 6.12 起，程式可以用 sched_setattr() 把 sched_attr.sched_runtime 設成自己想要的 slice（預設約 3 ms，依 CPU 數量調整）。要低延遲就設小 slice，要吞吐就設大 slice，**不必改 nice**。這就是 CFS 做不到的「只想早點輪到」。

> 升級到 6.6 之後，有些工作負載的延遲或吞吐確實變了（例如部分資料庫的壓測結果），所以核心版本升級後要重新壓測。第 120 堂的容量估算，前提是排程行為不變。

---

## 四、sched_ext：用 eBPF 寫排程器

### 4.1 為什麼需要

排程器改一行都要重編核心、重開機，而且上游很難接受只對某種工作負載有利的改動。但 Meta 想針對自家服務調、Valve 想針對 Steam Deck 遊戲調，Google 也有自己的需求。**sched_ext**（Linux 6.12，2024 年 11 月合併）的答案是：核心提供一個 ext 排程類別，真正的決策交給**執行時載入的 eBPF 程式**。

### 4.2 怎麼運作

你寫一個 struct sched_ext_ops，填幾個回呼（callback）：

| 回呼 | 什麼時候呼叫 | 你要做什麼 |
|---|---|---|
| select_cpu | 任務被喚醒 | 挑一顆 CPU（例如挑閒置、同一個 cache 的 CPU） |
| enqueue | 任務變成可執行 | 把任務放進某個**分派佇列（DSQ）** |
| dispatch | 某顆 CPU 沒事做了 | 從你的 DSQ 搬任務到這顆 CPU 的本地佇列 |
| running / stopping | 任務開始跑、停下來 | 記帳（例如記錄 vruntime） |
| init_task / exit_task | 任務建立、結束 | 配置、釋放你自己的資料 |

```mermaid
flowchart LR
  W[任務喚醒] --> S[select_cpu<br/>挑 CPU]
  S --> E[enqueue<br/>放進 DSQ]
  E --> G[(全域或自訂 DSQ)]
  G -->|CPU 閒下來時呼叫 dispatch| L[(該 CPU 的本地 DSQ)]
  L --> R[CPU 執行任務]
```

最簡單的排程器（sched-ext/scx 專案裡的 scx_simple）核心只有幾行，概念上是：

```c
// enqueue：所有任務丟進全域 FIFO 佇列，給 5 ms slice
void BPF_STRUCT_OPS(simple_enqueue, struct task_struct *p, u64 enq_flags)
{
    scx_bpf_dsq_insert(p, SCX_DSQ_GLOBAL, SCX_SLICE_DFL, enq_flags);
}
```

（較舊的核心裡這個函式叫 scx_bpf_dispatch，6.13 改名。）

### 4.3 安全網

排程器寫錯，整台機器就會卡住。sched_ext 有幾層保護：

- eBPF **驗證器**保證程式不會越界存取或無限迴圈（第 61 堂）。
- **watchdog**：有可執行任務太久沒被排到，核心就自動卸載你的 BPF 排程器，所有任務退回 fair 類別。
- 按 SysRq-S 也能強制退回。
- 使用者態程式結束，排程器也跟著卸載。

所以實驗成本很低：載入、壓測、不滿意就 Ctrl-C。

### 4.4 現有的排程器

scx 專案裡有好幾個可以直接用：scx_rusty（Rust 使用者態加 BPF，做負載平衡）、scx_lavd（Igalia 為 Steam Deck 遊戲做的延遲導向排程器）、scx_bpfland（桌面互動）、scx_layered（Meta，把任務分層給不同策略）。這和第 51 堂的 Go GMP、第 50 堂的 work stealing 是同一類問題，只是這次在核心層解。

---

## 五、和你的日常連起來

- **Docker 與 Kubernetes 的 CPU 設定就是排程器參數**：
  - docker run --cpu-shares、Kubernetes 的 CPU requests → cgroup v2 的 **cpu.weight**。這正是上面那個「權重」，決定 CPU 搶不到時各拿多少比例。
  - docker run --cpus=2、Kubernetes 的 CPU limits → **cpu.max**（CFS bandwidth control，名字還叫 CFS）。每 100 ms 週期只能用 200 ms 的 CPU，用完就被**節流（throttle）**到下個週期。尾延遲突然變高時，先看 cpu.stat 裡的 nr_throttled。
- **Go**：GMP 把 goroutine 排到 M（OS 執行緒）上，而 M 由 Linux 的 EEVDF 排。GOMAXPROCS 大於容器的 CPU 配額時，很多 M 搶配額，很容易被節流。Go 1.25 起 GOMAXPROCS 預設會參考 cgroup 的 CPU 上限；舊版本可以用 uber-go/automaxprocs。
- **.NET**：Environment.ProcessorCount 在容器裡會反映 CPU 限制，ThreadPool 也依此調整。async/await（第 52 堂）讓少量執行緒就能處理大量請求，減少 context switch，對排程器更友善。
- **Cloud Run**：你的 Go 後端跑在沙盒裡，看不到也改不了主機的排程器，但「只在處理請求時分配 CPU」模式下，回應後 CPU 會被大幅節流，背景 goroutine 幾乎停擺，這就是排程器層的限制。
- **DGX Spark 上的 vLLM**：推論服務的 CPU 端（tokenizer、HTTP、排程 batch）如果和其他工作搶 CPU，GPU 會餓著等。可以用 taskset 或 cgroup 綁核心，或把推論程序的 slice 調小、權重調高。

---

## 六、動手練習（20 分鐘，需要 Linux 機器或 VM）

1. uname -r 看核心版本：6.6 以上就是 EEVDF，6.12 以上才有 sched_ext。
2. 執行 cat /sys/kernel/sched_ext/state，看 sched_ext 是否可用、目前是否有 BPF 排程器載入。
3. 開兩個 CPU 滿載的程式，一個 nice -n 0、一個 nice -n 5，綁在同一顆 CPU（taskset -c 0），用 top 看 CPU 比例，對照 1024 和 335 的權重（nice 5 約 335）。
4. 在一台測試機裝 scx 套件（Ubuntu 24.10 以上或 Arch、CachyOS 有提供），執行 sudo scx_simple，同時跑一個壓測，再 Ctrl-C 回到 EEVDF，比較 perf sched latency 的結果。
5. 在一個 Docker 容器設 --cpus=0.5 跑 Go 壓測，觀察 /sys/fs/cgroup/cpu.stat 的 nr_throttled 和 throttled_usec。

---

## 七、小測驗（答案將於下一堂開頭公布）

1. **EEVDF 題**：三個任務權重相同，某時刻 vruntime 分別是 A = 10、B = 12、C = 14（ms），V = 12。A 的 virtual deadline 是 16、B 是 13、C 是 15。(a) 哪些任務 eligible？(b) 下一個會跑誰？為什麼不是 deadline 最早的那個（如果它不 eligible）或 vruntime 最小的那個？

2. **延遲題**：你的 LINE OA webhook 處理程序和一個每晚跑的 PDF 批次擷取工作放在同一台 VM。白天批次工作補跑時，webhook 的 p99 延遲變高。(a) 在 CFS 時代，只能怎麼調？副作用是什麼？(b) 在 EEVDF（6.12 以上）可以怎麼調？為什麼比較好？

3. **容器題**：一個 Go 1.22 服務跑在 64 核的節點上，Kubernetes CPU limit 設 2。壓測時平均 CPU 使用率只有 60%，但 p99 延遲很高。(a) 最可能的原因是什麼？要看哪個指標確認？(b) 列出兩種修法。

<details><summary>參考答案</summary>

1. **EEVDF 題**：(a) eligible 的條件是 vruntime ≤ V（lag ≥ 0）。A（10）和 B（12）eligible，C（14）超前、不 eligible。(b) 在 A、B 中挑 deadline 最早的 **B**（13 < 16）。C 的 deadline 15 也比 A 早，但 C 已經拿超過應得的份額，不能跑；A 的 vruntime 最小，但那是 CFS 的挑法，EEVDF 看的是 eligible 任務中的最早 deadline。B 的 slice 比較短（deadline 離 vruntime 近），所以較早輪到。

2. **延遲題**：(a) CFS 只能調權重：把 webhook 程序的 nice 調低（或把批次工作 nice 調高、放進低 cpu.weight 的 cgroup）。副作用是份額也跟著變：webhook 忙的時候會拿走更多 CPU，而批次工作可能被餓到跑不完；而且 CFS 的喚醒延遲仍由經驗法則決定，效果不一定穩定。(b) EEVDF 可以用 sched_setattr() 把 webhook 執行緒的 slice（sched_runtime）設小，讓它醒來時 deadline 很近、很快被挑中，但長期 CPU 份額仍由權重決定；批次工作則可以設大 slice，減少 context switch、提高吞吐。「多快輪到」和「分多少」分開調，不用互相犧牲。再搭配批次工作放低 cpu.weight 的 cgroup 效果更好。

3. **容器題**：(a) Go 1.22 的 GOMAXPROCS 預設等於主機 CPU 數 64，不看 cgroup 限制。64 個 M 同時跑，很快用完每 100 ms 週期 200 ms 的配額，整個容器被節流到下個週期，請求卡住，p99 暴增；平均使用率看起來卻不高。看 cgroup 的 cpu.stat 中 nr_throttled、throttled_usec（或 Prometheus 的 container_cpu_cfs_throttled_periods_total）。(b) 修法：把 GOMAXPROCS 設成 2（環境變數，或 uber-go/automaxprocs）；升級到 Go 1.25 以上（GOMAXPROCS 預設參考 cgroup 限制）；拿掉 CPU limit 只留 requests（靠 cpu.weight 分配）；或提高 limit。

</details>
