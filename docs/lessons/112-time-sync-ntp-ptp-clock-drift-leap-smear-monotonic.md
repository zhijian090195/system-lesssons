# 第 112 堂：分散式時間同步與時鐘硬體（NTP、PTP/IEEE 1588、晶體振盪器漂移、Leap Second/Smearing 與 Monotonic Clock 陷阱）

> **整體架構定位**：這是進階第九組（109～114）的第四堂，位置在**硬體層 × 作業系統層 × 分散式系統層**的交會處。第 37 堂說過「分散式系統沒有共同的時鐘」，第 39 堂用 Lamport / vector clock 繞過它，第 63 堂看 Spanner 用 TrueTime 把時鐘誤差變成一個區間。這一堂往下挖：**一台機器的時間到底從哪裡來？為什麼會漂？NTP、PTP 怎麼把幾千台機器對齊？閏秒和「時間倒退」又怎麼讓你的 Go / C# 服務當掉？**

---

## 〇、第 111 堂小測驗答案重點

1. **(a)** A 依序走訪陣列，同一 row 裡的連續 cache line 大多是 **row hit**，約 tCL ≈ **14 ns**，再加上硬體預取，頻寬能跑滿。B 是隨機指標跳躍，常常撞到同一 bank 已開著別的 row，是 **row conflict**，約 tRP + tRCD + tCL ≈ **42 ns**（bank 閒著則是 row miss，約 28 ns）。**(b)** ① CPU cache miss，而且預取器猜不到下一個位址，存取沒辦法平行發出；② **TLB miss**，節點散在很多 4 KB 頁，還要多走頁表。
2. **(a)** RDB 快照會 `fork()`，父子用 Copy-on-Write 共用頁。THP 開著時一頁是 2 MB，寫一個小 key 就要複製 2 MB，所以記憶體暴增、page fault 變慢，P99 跳升。改法：THP 設 `never`/`madvise`。**(b)** PostgreSQL 的 shared buffers 是長期存在、預先配置的共享記憶體，不靠 fork + COW 寫入，大頁省下的 TLB miss 好處遠大於壞處；它用的是 **HugeTLB 靜態大頁**（預先設 `vm.nr_hugepages`），不是 THP。
3. **(a)** 這是 **cgroup 內部 OOM**：`limits.memory` 寫進 cgroup 的 `memory.max`，只看這個 cgroup 自己的用量，節點多空閒都沒用。**(b)** GC 讓 heap 長到存活量約兩倍（設 `GOMEMLIMIT`）；goroutine stack、cgo、mmap 等非 heap 記憶體也算在 cgroup 裡；THP 膨脹；page cache 也算在 cgroup 裡。**(c)** **BestEffort 先死**：它的 `oom_score_adj` 是 1000，Guaranteed 是 -997；而且在核心 OOM 之前，kubelet 的 eviction 也會先驅逐 BestEffort。

---

## 一、一台電腦的「時間」是從哪裡來的？

你呼叫 `DateTime.UtcNow` 或 `time.Now()` 時，底下其實有三層：

| 層 | 是什麼 | 特性 |
|---|---|---|
| **振盪器（硬體）** | 石英晶體，通電後以固定頻率震動 | 頻率會受溫度、老化、電壓影響而偏移 |
| **計數器（硬體）** | TSC（CPU 時間戳計數器）、HPET、RTC | 數「震了幾下」，換算成經過的時間 |
| **核心時鐘（OS）** | Linux 的 clocksource + timekeeping | 開機時從 RTC 讀一次「現在幾點」，之後靠計數器往前推，再由 NTP/PTP 慢慢校正 |

幾個關鍵角色：

- **RTC（Real-Time Clock）**：主機板上靠鈕扣電池供電的小時鐘，通常用 **32.768 kHz** 晶體（2¹⁵，除 15 次剛好 1 秒）。關機也在走，但精度很差，只在開機時讀一次。
- **TSC**：x86 CPU 每個 cycle 加一的計數器。現代 CPU 有 **invariant TSC**，不受變頻（第 108 堂的 DVFS）影響，讀取只要幾十個 cycle，所以 Linux 優先用它當 clocksource。
- **在 VM 裡**：虛擬機的 TSC 可能因為 live migration 換到另一台實體機而不準，所以 KVM 用 `kvm-clock`、Hyper-V 用自己的參考時鐘，由 hypervisor 提供換算參數。

```bash
# 看你的機器現在用哪個 clocksource
cat /sys/devices/system/clocksource/clocksource0/current_clocksource
# 實體機常見：tsc；AWS Nitro / GCP 常見：kvm-clock；Azure：hyperv_clocksource_tsc_page
```

---

## 二、晶體振盪器為什麼會漂？ppm 是什麼？

石英晶體的頻率誤差用 **ppm（parts per million，百萬分之一）** 表示。

> 一般主機板晶體約 **±20～50 ppm**。20 ppm 代表每秒差 20 µs，一天就差：
> 20 × 10⁻⁶ × 86,400 秒 ≈ **1.7 秒**。

而且漂移量不是固定的：機房冷氣變化、CPU 負載讓機殼變熱，頻率就跟著變。所以**光是校正一次是不夠的，要持續校正「速度」**。

| 振盪器 | 大約穩定度 | 用在哪 |
|---|---|---|
| 一般石英（XO） | 10～100 ppm | 筆電、伺服器主機板 |
| 溫度補償（TCXO） | 0.5～2 ppm | 手機、GPS 接收器 |
| 恆溫槽（OCXO） | 0.001～0.1 ppm | 電信基地台、PTP grandmaster |
| 銣 / 銫原子鐘 | 遠小於 0.001 ppm | 授時中心、GPS 衛星、Google/AWS 機房參考時鐘 |

很多機房會用 **GPS 接收器 + 原子鐘或 OCXO** 當參考時鐘：平常用 GPS 對時，GPS 訊號斷了就靠原子鐘撐住（holdover）。

---

## 三、NTP：用四個時間戳估算「我差了多少」

NTP（Network Time Protocol）是網際網路上最普遍的對時協定。核心只有四個時間戳：

```mermaid
sequenceDiagram
    participant C as 用戶端（你的 VM）
    participant S as NTP 伺服器
    Note over C: T1 = 送出請求的本機時間
    C->>S: 請求（帶 T1）
    Note over S: T2 = 伺服器收到的時間
    Note over S: T3 = 伺服器回覆的時間
    S->>C: 回覆（帶 T1、T2、T3）
    Note over C: T4 = 收到回覆的本機時間
```

- **往返延遲** δ = (T4 − T1) − (T3 − T2)　→ 總時間扣掉伺服器處理時間
- **時鐘偏差** θ = [(T2 − T1) + (T3 − T4)] / 2　→ 伺服器比我快多少

**關鍵假設：去程和回程一樣久。** 如果去程 15 ms、回程 5 ms，NTP 算出來的偏差就會錯 **(15 − 5) / 2 = 5 ms**。這是 NTP 的根本誤差來源，網路路徑越不對稱（例如上傳塞車、走不同路由）誤差越大。

**Stratum（層級）**：

- Stratum 0：原子鐘、GPS（不在網路上）
- Stratum 1：直接接著 stratum 0 的伺服器
- Stratum 2：跟 stratum 1 對時的伺服器……最多到 15；**16 代表「沒同步」**

**調整方式：slew（慢慢調）vs step（直接跳）**

- **Slew**：偷偷把時鐘調快或調慢一點點（ntpd 最多 500 ppm，也就是每秒最多修正 0.5 ms），時間**不會倒退**，只是走得比較快或慢。
- **Step**：差太多時直接把時鐘設成新值，**時間可能往回跳**。ntpd 預設偏差超過 128 ms 就 step；chrony 通常只在開機時 step（`makestep` 設定），之後都用 slew。

實務精度：走網際網路的 NTP 約 **幾 ms 到幾十 ms**；同一機房的 LAN 可以到 **次毫秒**。

```bash
chronyc tracking        # 看目前偏差（System time）、頻率誤差（Frequency, ppm）
chronyc sources -v      # 看每個上游伺服器的 stratum、延遲、偏差
timedatectl             # 看系統是否已同步
```

雲端實務：

- **AWS**：Amazon Time Sync Service，VM 裡直接連 link-local 位址 `169.254.169.123`，部分 Nitro 執行個體還提供 PTP 硬體時鐘，可以做到微秒等級。
- **GCP**：連 `metadata.google.internal`。
- **Azure**：Hyper-V 主機提供時間同步；Linux VM 可以用 chrony 接 `/dev/ptp_hyperv`。

雲端內部的時間伺服器延遲短、路徑對稱，比自己連 `pool.ntp.org` 準得多。

---

## 四、PTP（IEEE 1588）：從毫秒到奈秒

NTP 的誤差主要不是演算法，而是**時間戳打得太晚**：封包在核心網路堆疊、中斷、排程裡排隊（第 7、69 堂），這些延遲每次都不一樣。PTP 的做法：

1. **硬體時間戳**：在網卡（甚至 PHY）上，封包進出的那一刻就蓋上時間戳，跳過軟體排隊造成的抖動。網卡本身有一顆 **PHC（PTP Hardware Clock）**。
2. **Grandmaster**：整個網域裡最準的時鐘（通常接 GPS），用 **BMCA（Best Master Clock Algorithm）** 自動選出來，有點像第 42 堂 Raft 選主，但比的是時鐘品質。
3. **交換機也幫忙**：
   - **Transparent Clock**：交換機把封包「在我這裡停留了多久」寫進封包，讓接收端扣掉。
   - **Boundary Clock**：交換機自己同步上游，再當下游的 master，把網路切成好幾段。
4. 訊息流程：Sync → Follow_Up（帶精確送出時間）→ Delay_Req → Delay_Resp，原理跟 NTP 四個時間戳一樣，只是時間戳更準、更頻繁。

Linux 上用 **linuxptp**：`ptp4l` 讓網卡的 PHC 跟 grandmaster 同步，`phc2sys` 再把 PHC 的時間同步到系統時鐘。精度可以到 **次微秒**，金融交易（例如歐盟 MiFID II 對交易時間戳精度的要求）、5G 基地台、工業控制都靠它。

| | NTP | PTP |
|---|---|---|
| 時間戳位置 | 軟體（核心或應用程式） | 硬體（網卡/PHY） |
| 典型精度 | ms（WAN）～次 ms（LAN） | 次微秒～奈秒 |
| 網路設備要求 | 無 | 交換機最好支援 TC/BC |
| 適用 | 一般伺服器、雲端 VM | 金融、電信、資料庫 commit wait |

---

## 五、閏秒（Leap Second）與 Smearing

地球自轉不規律，UTC 偶爾要插入一秒來對齊天文時間，於是出現 **23:59:60** 這種「不存在」的時間。最近一次是 **2016-12-31**。

它造成過的事故：

- **2012 年閏秒**：Linux 核心的一個 bug 讓很多 Java、MySQL 行程的 futex 計時器狂轉，CPU 衝到 100%，多家網站出事。
- **2017 年元旦 Cloudflare 當機**：他們的 Go DNS 程式用兩個 wall clock 時間相減算經過時間，閏秒時時間倒退，算出**負數**，再丟進 `rand.Int63n()` 直接 panic。這件事也是 **Go 1.9 在 `time.Time` 裡加入 monotonic clock** 的重要推手。

**Leap Smearing（抹平）**：Google、AWS 的做法是不插入那一秒，而是在閏秒前後 **24 小時**（中午到中午）把時鐘每秒調慢約 11.6 ppm，慢慢把那一秒「吃掉」。好處是不會出現 23:59:60，也不會倒退。

⚠️ **陷阱：不能混用抹平和不抹平的時間來源。** 閏秒那天，抹平的伺服器和標準 NTP 伺服器最多差 0.5 秒，chrony 會認為其中一邊壞掉，或者在兩邊之間來回擺盪。

好消息：國際度量衡大會（CGPM）在 2022 年決議，**2035 年前廢除閏秒**。但你的系統在那之前還是要能撐得住。

---

## 六、Monotonic Clock 陷阱：最常見的時間 bug

Linux 提供好幾種時鐘，用錯就出事：

| 時鐘 | 意義 | 會倒退嗎？ | 用途 |
|---|---|---|---|
| `CLOCK_REALTIME` | 牆上時間（UTC） | **會**（step、手動改時間） | 記錄「事件發生在幾點」 |
| `CLOCK_MONOTONIC` | 開機後經過的時間 | 不會（但會被 slew 調速） | **量測經過時間、timeout** |
| `CLOCK_MONOTONIC_RAW` | 未經 NTP 調速的原始計數 | 不會 | 精密量測硬體 |
| `CLOCK_BOOTTIME` | 同 MONOTONIC，但包含休眠時間 | 不會 | 手機、筆電的計時器 |
| `CLOCK_TAI` | 國際原子時，沒有閏秒 | 不會跳閏秒 | PTP、需要連續時間的系統 |

**口訣：問「現在幾點」用 wall clock；問「過了多久」用 monotonic。**

### Go

```go
start := time.Now()           // 同時帶 wall clock 和 monotonic 讀數
doWork()
elapsed := time.Since(start)  // ✅ Go 1.9+ 用 monotonic 相減，時鐘倒退也不會變負數

// ❌ 陷阱：從 JSON / Redis / DB 讀回來的時間「沒有」monotonic 讀數
var t time.Time
json.Unmarshal(data, &t)
d := time.Since(t)            // 這裡用 wall clock 相減，NTP step 時可能是負數
// t.Round(0) 也會刻意拿掉 monotonic 讀數
```

### C#

```csharp
// ❌ 用牆上時間量經過時間
var t0 = DateTime.UtcNow;
DoWork();
var bad = DateTime.UtcNow - t0;          // NTP step 時可能變負

// ✅ Stopwatch 底層是 monotonic 的高精度計數器
var sw = Stopwatch.StartNew();
DoWork();
var good = sw.Elapsed;

// ✅ .NET 8 的 TimeProvider：好測試、又是 monotonic
long ts = TimeProvider.System.GetTimestamp();
DoWork();
TimeSpan elapsed = TimeProvider.System.GetElapsedTime(ts);
```

還有一個你在第 106 堂見過的例子：.NET JwtBearer 的 `TokenValidationParameters.ClockSkew` **預設是 5 分鐘**，就是為了容忍簽發 token 的伺服器和驗證端的時鐘不一致。

### Docker / K8s

- 容器**共用主機的核心時鐘**，容器裡沒辦法有自己的牆上時間；要改時間需要 `CAP_SYS_TIME`，而且改的是整台主機。
- Linux 5.6 的 **time namespace** 只能虛擬化 MONOTONIC 和 BOOTTIME，**不能虛擬化 REALTIME**。
- 所以時間同步應該在**節點（VM）層**做好，不要在每個容器裡各自跑 ntpd。
- VM 被暫停、快照還原或 live migration 之後，時鐘可能一次差好幾秒，chrony 要設定允許 step 才追得回來。

---

## 七、時鐘誤差在分散式系統裡的後果

把時鐘當成「大概準」可以，但**不能拿它當正確性的唯一依據**：

1. **Last-Write-Wins 掉資料**：Cassandra 這類系統用時間戳決定哪個寫入贏。A 節點快了 2 秒，它舊的寫入就會蓋掉 B 新的寫入。
2. **Lease 失效**：leader 以為自己的 10 秒 lease 還沒過期，但其實因為 GC 停頓、VM 暫停或時鐘被調整，別人已經選出新 leader，兩個 leader 同時寫入（split-brain，第 107 堂）。解法是 lease 留安全邊際，再加上**fencing token**（第 44 堂）。
3. **怎麼「誠實地」用時鐘**：
   - **Spanner TrueTime**（第 63 堂）：用 GPS + 原子鐘把誤差壓到幾 ms，並且明確回傳誤差區間 [earliest, latest]，commit 時等誤差過去（commit wait）。
   - **HLC（Hybrid Logical Clock）**：CockroachDB 使用，把物理時間和 Lamport 計數器合在一起，同時保有因果順序和「接近真實時間」。CockroachDB 設定一個最大時鐘偏差（預設 500 ms），節點發現自己偏差太大會主動退出，寧可停機也不讓資料錯亂。

```mermaid
flowchart TD
    A[GPS / 原子鐘<br/>Stratum 0] --> B[機房時間伺服器<br/>PTP Grandmaster / NTP Stratum 1]
    B -->|PTP 硬體時間戳<br/>次微秒| C[實體主機 PHC]
    B -->|NTP<br/>次毫秒| D[雲端 VM / chrony]
    C --> E[Linux 系統時鐘<br/>REALTIME + MONOTONIC]
    D --> E
    E --> F[你的 Go / C# 服務<br/>time.Now / Stopwatch]
    E --> G[容器共用同一個核心時鐘]
```

---

## 八、實務檢查清單

- ✅ 每台 VM / 節點都跑 **chrony**，上游用雲端供應商的時間服務。
- ✅ 監控 `chronyc tracking` 的偏差，超過門檻（例如 100 ms）就告警。
- ✅ 量經過時間、timeout、重試間隔：Go 用 `time.Since`（同一個行程內的 `time.Now()`），C# 用 `Stopwatch` / `TimeProvider`。
- ✅ 跨機器比較時間時，假設有誤差：JWT 留 clock skew、lease 留安全邊際、需要順序就用邏輯時鐘或 HLC。
- ✅ 不要混用抹平和不抹平的 NTP 來源。
- ✅ 儲存時間一律用 **UTC**（`DateTimeOffset` / RFC 3339），顯示時才轉成使用者時區（例如 Asia/Kuala_Lumpur）。

---

## 九、小測驗（答案將於第 113 堂開頭公布）

1. **NTP 計算**：你的 VM 送出 NTP 請求，四個時間戳是 T1 = 100.000、T2 = 100.130、T3 = 100.131、T4 = 100.021（單位：秒）。
   - (a) 算出往返延遲 δ 和 NTP 估計的時鐘偏差 θ。
   - (b) 如果實際上去程花了 15 ms、回程花了 5 ms，真正的偏差是多少？NTP 的估計錯了多少？

2. **時間倒退 bug**：NTP 在凌晨把一台機器的時鐘往回 step 了 2 秒。
   - (a) Go 程式裡 `start := time.Now(); …; time.Since(start)` 會出錯嗎？如果 `start` 是從 Redis 讀回來的時間呢？為什麼？
   - (b) C# 程式用 `DateTime.UtcNow - t0` 算 API 延遲並送去監控，你會看到什麼怪現象？要改用什麼？

3. **混用時間來源**：你的 chrony 同時設了 `time.google.com` 和 `pool.ntp.org` 當上游。
   - (a) 平常看起來沒問題，但閏秒那天可能發生什麼事？為什麼？
   - (b) 在 K8s 叢集裡，時間同步應該設在哪一層？為什麼不在每個容器裡各自跑 NTP？

<details><summary>參考答案</summary>

1. **NTP 計算**
   - **(a)** δ = (T4 − T1) − (T3 − T2) = 0.021 − 0.001 = **0.020 秒（20 ms）**。θ = [(T2 − T1) + (T3 − T4)] / 2 = (0.130 + 0.110) / 2 = **0.120 秒（伺服器比 VM 快 120 ms）**。
   - **(b)** 設真正偏差為 θ。去程：T2 = T1 + 0.015 + θ → 100.130 = 100.015 + θ → **θ = 0.115 秒（115 ms）**。驗算回程：T4 = T3 − θ + 0.005 = 100.131 − 0.115 + 0.005 = 100.021 ✓。NTP 的估計錯了 **5 ms**，剛好是 (去程 − 回程) / 2 = (15 − 5) / 2。

2. **時間倒退 bug**
   - **(a)** 同一個行程內用 `time.Now()` 取得的 `start`，Go 1.9+ 會帶 monotonic 讀數，`time.Since` 用它相減，**不受 step 影響**。但從 Redis / JSON / DB 讀回來的時間只剩 wall clock，`time.Since` 只能用牆上時間相減，結果可能**少 2 秒，甚至變負數**；如果拿來當 `rand.Int63n` 或 `time.Sleep` 的參數，就可能 panic 或邏輯錯誤（2017 年 Cloudflare 事故就是這樣）。
   - **(b)** step 那一刻正在跑的請求會被算成**負的延遲**或異常小的值，監控圖表出現負數或尖刺，P99、平均值都被汙染。改用 **`Stopwatch`**，或 .NET 8 的 **`TimeProvider.GetTimestamp()` / `GetElapsedTime()`**，它們都是 monotonic 的。

3. **混用時間來源**
   - **(a)** `time.google.com` 會做 **leap smear**（24 小時慢慢吃掉那一秒），`pool.ntp.org` 的伺服器通常不抹平，而是直接插入閏秒。閏秒前後兩邊最多差約 **0.5 秒**，chrony 會認為部分來源是錯的（falseticker），或在兩邊之間來回擺盪，偏差忽大忽小，甚至發生 step。只能選一種：全部用抹平的，或全部不抹平。
   - **(b)** 設在**節點（VM / 實體機）層**，上游用雲端供應商的時間服務。容器共用主機的核心時鐘，time namespace 也不能虛擬化 REALTIME；容器裡要改時間需要 `CAP_SYS_TIME`，改的會是整台主機，多個容器各自跑 NTP 會互相打架，也有安全風險。

</details>
