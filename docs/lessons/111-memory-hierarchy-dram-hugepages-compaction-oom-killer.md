# 第 111 堂：記憶體與快取階層進階實戰（DRAM Bank/Row Buffer、HugePages、Memory Compaction 與 OOM Killer 演算法）

> **整體架構定位**：這是進階第九組（109～114）的第三堂，屬於**作業系統層 × 硬體層**的交會處。第 4、5 堂學過虛擬記憶體、分頁、TLB 和 page fault，第 10 堂學過 CPU cache，第 108 堂學過 NUMA。這一堂往下挖到 **DRAM 晶片內部**，再往上走到 **Linux 怎麼管理實體頁、怎麼湊出大頁、記憶體不夠時怎麼決定殺誰**——也就是你的 Go / C# 服務在 Docker 或 K8s 裡突然出現 `OOMKilled`、`exit code 137` 時，底下真正發生的事。

---

## 〇、第 110 堂小測驗答案重點

1. **(a)** VXLAN 多出 50 bytes = 外層 IP 20 + 外層 UDP 8 + VXLAN 標頭 8 + 內層 Ethernet 14，所以容器 `eth0` MTU 通常設 `1450`。**(b)** 典型的 **PMTU 黑洞**：小的 `/healthz` 封裝後不到 1500 能過；大檔上傳的封包帶 DF 又超過 1500 被丟掉，而 ICMP「Fragmentation Needed」被防火牆擋掉，發送端不知道要縮小封包，只能一直重傳到 timeout。解法：MTU 設對、開 **TCP MSS Clamping**、別一律封鎖 ICMP Type 3 Code 4。
2. **(a)** Pod A 的 socket 記的對端是 `10.96.45.12:80`，回程若帶 Pod C 真實 IP，對不上任何 socket，會被丟棄或回 RST；conntrack 會把來源改回 Service IP。**(b)** 每次 `new HttpClient()` → 大量短連線、`TIME_WAIT`、port 耗盡、`nf_conntrack` 表塞爆（`table full, dropping packet`）；反過來，永不輪替的長連線在擴容後仍黏在舊 Pod，負載不均。解法：共用連線池 + `PooledConnectionLifetime`（例如 1～5 分鐘）。
3. iptables 模式逐條比對規則鏈，**O(N)**，封包要走 Netfilter + conntrack 逐包 DNAT；Cilium 用 eBPF hash map，接近 **O(1)**，還能在 `connect()` 的 socket 層就換成後端 IP，再用 TC hook `bpf_redirect` 直接送到目標 veth，少繞很多路。

---

## 一、先把「記憶體階層」整張地圖攤開

| 層級 | 大約延遲 | 大約容量 | 誰在管 |
|---|---|---|---|
| 暫存器 | < 1 ns | 幾百 bytes | 編譯器 |
| L1 cache | ~1 ns（4～5 cycles） | 32～64 KB / 核 | 硬體 |
| L2 cache | ~3～5 ns | 1～2 MB / 核 | 硬體 |
| L3 cache | ~10～20 ns | 幾十 MB / 顆 | 硬體 |
| **DRAM** | **~80～120 ns** | 幾十 GB～TB | 記憶體控制器 + OS |
| NVMe SSD（swap） | ~數十～100 µs | TB | OS |

第 10 堂我們停在 L3。今天的重點是：**同樣是「打到 DRAM」，延遲也不是固定的**，而且 OS 管理實體頁的方式，會讓「明明還有很多記憶體」的機器卡住，甚至把你的服務殺掉。

---

## 二、DRAM 內部：Bank 和 Row Buffer

### 1. 從通道到 Cell 的層級

```mermaid
flowchart TD
    MC["記憶體控制器 (在 CPU 裡)"] --> CH1["Channel 0"]
    MC --> CH2["Channel 1"]
    CH1 --> DIMM["DIMM 記憶體條"]
    DIMM --> RANK["Rank (一組同時動作的晶片)"]
    RANK --> BG["Bank Group"]
    BG --> BANK["Bank"]
    BANK --> ROWS["一大片 Row x Column 的電容陣列"]
    BANK --> RB["Row Buffer (感測放大器)"]
```

- 每個 bit 是一顆**電容 + 一顆電晶體**。電容會漏電，所以 DRAM 要**定期刷新（refresh）**，標準是每 64 ms 把每一列都刷一次（高溫時要更頻繁）。
- 一個 **Bank** 是一大片二維陣列。DDR4 每顆晶片 16 個 bank（4 個 bank group），DDR5 增加到 32 個（8 個 bank group）。
- 每個 bank 有一個 **Row Buffer**：要讀任何資料，得先把**整列（row，在一個 rank 上通常是幾 KB，例如 8 KB）**搬進 row buffer，再從裡面挑出你要的那 64 bytes（一條 cache line）。

### 2. 三種情況：Hit、Miss、Conflict

用 DDR 的三個時序參數就能說明：

- **tRCD**：ACTIVATE（把某列打開、搬進 row buffer）要等多久
- **tCL（CAS Latency）**：從已打開的列讀出一個 column 要多久
- **tRP**：PRECHARGE（關掉目前這列、寫回電容）要多久

| 情況 | 發生時機 | 要做的事 | 時間 |
|---|---|---|---|
| **Row Hit** | 要讀的列剛好已經在 row buffer | 只做 READ | tCL |
| **Row Miss（Closed）** | bank 目前沒打開任何列 | ACT → READ | tRCD + tCL |
| **Row Conflict** | bank 開著**別的**列 | PRE → ACT → READ | tRP + tRCD + tCL |

以 DDR4-3200 CL22 來說，tCL ≈ 22 × 0.625 ns ≈ 13.75 ns，tRCD、tRP 也大約這個量級。所以 **conflict 大約是 hit 的三倍**，這還沒算上記憶體控制器排隊、跨 NUMA 等開銷。

### 3. 對寫程式的人有什麼意義？

- **連續存取（陣列、`[]byte`、`Span<T>`）**：一列幾 KB 會連續命中 row buffer，加上 CPU 的硬體預取，頻寬能跑滿。
- **隨機存取（鏈結串列、大 map 的指標跳躍、大量小物件散在 heap）**：每次都可能是不同的 bank / row，大量 row conflict。這就是「同樣 O(N) 走訪，陣列比 linked list 快 10 倍以上」的硬體原因之一（另一個是 cache miss 和 TLB miss）。
- 記憶體控制器會把**位址打散（interleave）**到不同 channel / bank，讓多個存取可以同時在不同 bank 進行（bank-level parallelism）。這也是為什麼主機板插滿雙通道、四通道很重要：通道數直接決定頻寬。
- 延伸知識：**Rowhammer**。反覆快速打開同一列，會讓**相鄰列**的電容漏電翻轉 bit。這是一個從硬體物理特性長出來的安全漏洞，DDR4/DDR5 有 TRR、RFM 等緩解機制，雲端廠商也用 ECC 記憶體來偵測和更正。

---

## 三、TLB 的天花板與 HugePages

### 1. 為什麼 4 KB 頁在大記憶體時代不夠用

第 4 堂講過：每次存取虛擬位址都要查 **TLB**，沒命中就要走**四層頁表**（x86-64，開了 5-level paging 是五層），每一層都可能是一次記憶體存取。

假設 CPU 的二級 TLB 有約 2048 個項目：

- 4 KB 頁：2048 × 4 KB = **8 MB** 覆蓋範圍
- 2 MB 頁：2048 × 2 MB = **4 GB** 覆蓋範圍
- 1 GB 頁：還要大得多（1 GB 頁的 TLB 項目數通常比較少）

你的 PostgreSQL shared buffers 設 16 GB、Redis 放 20 GB 資料、或 LLM 推論服務的 KV cache 佔幾十 GB，用 4 KB 頁時 TLB 幾乎一直 miss，**每次 miss 都要額外走頁表**。換成大頁，頁表層數少一層，TLB 覆蓋大幾百倍。

### 2. Linux 的兩種大頁

| | **HugeTLB（hugetlbfs，靜態大頁）** | **THP（Transparent Huge Pages）** |
|---|---|---|
| 怎麼拿 | 開機或執行期預先保留：`vm.nr_hugepages` | 核心自動幫你湊 2 MB 頁 |
| 程式要改嗎 | 要：`mmap(MAP_HUGETLB)`、`shmget(SHM_HUGETLB)` 或資料庫設定 | 不用（或用 `madvise(MADV_HUGEPAGE)` 指定區域） |
| 會不會被 swap | 不會 | 可能被拆回小頁 |
| 延遲穩定性 | 很穩定，預先保留好 | 可能有卡頓：要即時湊連續 2 MB 時會觸發 compaction |
| 典型使用者 | Oracle、PostgreSQL（`huge_pages = on/try`）、DPDK、VM（KVM 的 guest 記憶體） | 一般應用、JVM、Go/.NET 的 heap |

THP 的模式在 `/sys/kernel/mm/transparent_hugepage/enabled`：

- `always`：所有匿名記憶體都試著用大頁
- `madvise`：只有程式用 `madvise(MADV_HUGEPAGE)` 標記的區域才用（很多發行版和資料庫建議的折衷）
- `never`：關掉

背景還有 **khugepaged** 執行緒，會定期掃描，把相鄰的 512 個 4 KB 小頁「收攏（collapse）」成一個 2 MB 大頁。

### 3. 為什麼 Redis、MongoDB 文件叫你關 THP？

以 Redis 為例，做 RDB 快照或 AOF 重寫時會 `fork()` 出子行程，父子靠 **Copy-on-Write** 共用記憶體（第 5 堂）。

- 用 4 KB 頁：父行程寫 1 個 key，只複製 4 KB。
- 用 THP 2 MB 頁：父行程寫 1 個 key，可能要複製**整整 2 MB**。

寫入一多，記憶體用量可能暴增，加上大頁的 page fault 處理比較慢，延遲就會出現尖峰。Redis 啟動時會直接在 log 警告 THP 開著。

### 4. 跟你的技術棧的連結

- **Go**：runtime 會用 `madvise` 跟核心溝通大頁的使用，近年版本對 THP 的策略調整過好幾次（曾經造成 RSS 異常變大或 khugepaged 吃 CPU 的回報）。遇到容器 RSS 比 heap 大很多時，THP 是值得檢查的嫌疑犯之一。
- **.NET**：有 `GCLargePages` 設定，可讓 GC heap 用大頁，但需要搭配 `GCHeapHardLimit` 預先確定 heap 大小，並由 OS 先準備好大頁。
- **Docker / K8s**：大頁是**節點層級**的資源，K8s 用 `hugepages-2Mi`、`hugepages-1Gi` 當作可以 request 的資源，Pod 要在 `resources.limits` 裡宣告才能用。

---

## 四、Buddy Allocator、碎片化與 Memory Compaction

### 1. 實體頁怎麼配：Buddy System

Linux 核心用 **Buddy Allocator** 管理實體頁：把空閒頁依照 **2 的 order 次方**分堆（order 0 = 1 頁 = 4 KB、order 9 = 512 頁 = 2 MB、最高通常到 order 10 = 4 MB）。

- 要一塊 order 9：從 order 9 的清單拿；沒有就從 order 10 拆一半，另一半（buddy）放回 order 9。
- 釋放時：如果「夥伴」也空著，就合併成更高一階，一路往上合。

看現況：

```bash
cat /proc/buddyinfo
# Node 0, zone   Normal  1520  830  412  97  20  3  0  0  0  0  0
#                        o0   o1   o2  o3 o4 o5 o6 ...  o9 o10
```

上面這台機器 order 0～5 還有很多空閒頁，但 **order 6 以上全是 0**：總空閒記憶體可能有好幾百 MB，**卻湊不出一塊連續 2 MB**。這就是**外部碎片化（external fragmentation）**，THP、某些驅動程式要的連續 DMA 緩衝區都會失敗。

### 2. Memory Compaction：把頁搬一搬

```mermaid
flowchart LR
    subgraph Zone["一個記憶體 zone (低位址 → 高位址)"]
    A["已用 (可搬)"] --- B["空"] --- C["已用 (可搬)"] --- D["空"] --- E["已用 (不可搬)"] --- F["空"]
    end
    M["Migrate scanner<br/>從低位址往上找可搬的頁"] --> A
    FS["Free scanner<br/>從高位址往下找空頁"] --> F
```

Compaction 用兩個掃描器：

1. **Migrate scanner** 從 zone 的低位址往上，找「可以搬動」的已使用頁。
2. **Free scanner** 從高位址往下，找空閒頁。
3. 把前者的內容**複製**到後者，再**改頁表**讓虛擬位址指向新的實體頁（應用程式完全不知道）。
4. 兩個掃描器相遇時結束，低位址就空出一大段連續區域。

關鍵限制：**不是所有頁都能搬**。核心自己的資料結構（slab、page table、被 pin 住給 DMA 用的頁）通常不能搬。所以 Linux 把頁依「可移動性」分組：`MOVABLE`（使用者空間匿名頁、page cache）、`RECLAIMABLE`（可丟掉重建的快取）、`UNMOVABLE`（核心內部），盡量讓不可搬的頁集中在一起，不要到處卡住大塊區域。

觸發時機：

- **kcompactd**：背景執行緒，壓力不大時慢慢整理。
- **Direct compaction**：配置大頁的當下發現湊不出來，**由要記憶體的那個行程自己同步做 compaction**——這就是 THP `defrag` 設成 `always` 時，你的請求延遲會莫名多出幾十毫秒的原因。
- 手動：`echo 1 > /proc/sys/vm/compact_memory`。

---

## 五、記憶體不夠時：Reclaim → OOM Killer

### 1. 水位線（Watermarks）與回收

每個 zone 有三條水位線：**high > low > min**。

```mermaid
flowchart TD
    S["配置一頁"] --> Q1{"空閒 > low ?"}
    Q1 -- 是 --> OK["直接給"]
    Q1 -- 否 --> K["喚醒 kswapd 背景回收<br/>直到回到 high"]
    K --> Q2{"空閒 > min ?"}
    Q2 -- 是 --> OK
    Q2 -- 否 --> DR["Direct Reclaim<br/>行程自己同步回收 (卡頓!)"]
    DR --> Q3{"回收得到嗎?"}
    Q3 -- 是 --> OK
    Q3 -- 否 --> OOM["觸發 OOM Killer"]
```

回收的順序大致是：

1. **乾淨的 page cache**（第 6 堂）：直接丟，下次讀檔再從磁碟讀回來。
2. **髒的 page cache**：先寫回磁碟再丟。
3. **匿名頁**（heap、stack）：只能換到 swap；**沒有 swap 就回收不了**。`vm.swappiness` 調整偏好丟 page cache 還是換出匿名頁。

核心用 **LRU 清單**（active / inactive、anon / file）挑「最久沒用」的頁，Linux 6.1 之後還有 **MGLRU（多世代 LRU）**，判斷冷熱更準。

### 2. 為什麼會「malloc 成功，後來卻被殺」？

Linux 預設 **overcommit**（`vm.overcommit_memory = 0`，啟發式）：`malloc` / `mmap` 只是先劃一段虛擬位址，**真正第一次寫入時才 page fault 配實體頁**（第 5 堂）。所以配置時大多會成功，等到真的要用、實體記憶體又回收不出來時，核心才發現沒救，只好殺行程。

- `0`：啟發式，太誇張的請求才拒絕（預設）
- `1`：永遠答應（Redis 文件建議設這個，避免 `fork` 失敗）
- `2`：嚴格記帳，超過 `CommitLimit` 直接讓 `malloc` 失敗

### 3. OOM Killer 怎麼挑受害者？

核心函式 `oom_badness()` 幫每個行程算分數，大致是：

```text
分數 = (RSS 頁數 + swap 裡的頁數 + 頁表佔用的頁數)
     + oom_score_adj × (可用總頁數 / 1000)
```

- 本質上就是：**誰佔最多記憶體，誰先死**。
- `oom_score_adj` 範圍 **-1000 ～ +1000**：`-1000` 代表永遠不殺（sshd、kubelet 常設很低），`+1000` 代表優先被殺。
- 看分數：`cat /proc/<pid>/oom_score`；調整：`echo -500 > /proc/<pid>/oom_score_adj`。
- 被選中的行程收到 **SIGKILL（9）**，無法攔截，所以容器的退出碼是 **128 + 9 = 137**。
- `dmesg` 會留下 `Out of memory: Killed process 1234 (myapi) total-vm:... anon-rss:...` 這種紀錄。

### 4. 容器世界：cgroup OOM vs 整台機器 OOM

第 12 堂學過 cgroup。在 cgroup v2 裡：

- `memory.max`：硬上限。**這個 cgroup 自己**超過且回收不了時，觸發 **cgroup 內部的 OOM**，只在這個容器裡挑行程殺——整台機器可能還有很多空閒記憶體。Docker 的 `--memory=512m`、K8s 的 `resources.limits.memory` 就是設這個。
- `memory.high`：軟上限，超過會被**節流**、加速回收，不會直接殺。
- `memory.oom.group = 1`：要殺就殺整組，避免只死一半的行程留下殭屍狀態。

K8s 還多兩層：

1. **QoS 類別決定 oom_score_adj**：
   - **Guaranteed**（request = limit）：`-997`，最晚被殺
   - **BestEffort**（沒設 request/limit）：`1000`，最先被殺
   - **Burstable**：介於 2～999，request 佔節點記憶體的比例越大，分數越低
2. **kubelet eviction**：在核心 OOM 之前，kubelet 偵測到節點 `memory.available` 低於門檻（預設硬門檻 100Mi），就會**主動驅逐** Pod（狀態是 `Evicted`，不是 `OOMKilled`）。

### 5. Go 和 C# 的實戰設定

**Go**：GC 預設看 `GOGC=100`——heap 長到上次存活量的兩倍才 GC。容器限制 512 MiB 而存活資料 300 MiB 時，下一次 GC 前 heap 可能衝到 600 MiB → 被殺。Go 1.19 加了 **`GOMEMLIMIT`**：

```yaml
# K8s Deployment 片段
resources:
  limits:
    memory: "512Mi"
env:
  - name: GOMEMLIMIT
    value: "450MiB"   # 留一些給 goroutine stack、cgo、OS
```

接近上限時 GC 會變得積極，用 CPU 換記憶體，而不是直接被 OOM 砍掉。

**C# / .NET**：.NET Core 3.0 之後會讀 cgroup 限制，預設 GC heap 硬上限約為**容器記憶體限制的 75%**，可以用 `DOTNET_GCHeapHardLimit` 或 `DOTNET_GCHeapHardLimitPercent` 調整。另外 **Server GC** 每個核心一個 heap，核心數多、限制小的時候容易吃太多，小容器可以考慮 `DOTNET_gcServer=0` 或開 **DATAS**（.NET 8 起的動態 heap 數量調整）。

```csharp
// 觀察 GC 看到的限制，確認容器設定有被吃到
var info = GC.GetGCMemoryInfo();
Console.WriteLine($"TotalAvailableMemoryBytes = {info.TotalAvailableMemoryBytes / 1024 / 1024} MiB");
Console.WriteLine($"HeapSizeBytes = {info.HeapSizeBytes / 1024 / 1024} MiB");
```

### 6. 比 OOM Killer 更早出手：PSI

核心的 OOM Killer 出手時，系統往往已經卡了很久（瘋狂 direct reclaim、thrashing）。Linux 4.20 加入 **PSI（Pressure Stall Information）**：

```bash
cat /proc/pressure/memory
# some avg10=12.50 avg60=8.30 avg300=3.10 total=...
# full avg10=4.20  avg60=2.10 avg300=0.80 total=...
```

意思是「過去 10 秒，有 12.5% 的時間至少一個任務在等記憶體」。**systemd-oomd**、Facebook 的 **oomd**、Android 的 **lmkd** 都是看 PSI，在系統真的卡死之前就先挑一個 cgroup 結束掉，比核心 OOM Killer 更可預期。

---

## 六、一張排查清單（容器被殺時照這個看）

| 症狀 | 先看哪裡 | 可能原因 |
|---|---|---|
| `OOMKilled` / 137 | `kubectl describe pod`、`dmesg` | 超過 `memory.max`；Go 沒設 `GOMEMLIMIT`；.NET Server GC heap 太多 |
| `Evicted` | `kubectl get events` | 節點整體記憶體不足，kubelet 驅逐 |
| RSS 遠大於 heap 統計 | `/proc/<pid>/smaps_rollup` 的 `AnonHugePages` | THP 膨脹、記憶體碎片、cgo / native 記憶體 |
| 延遲偶爾尖峰幾十 ms | `/proc/vmstat` 的 `compact_stall`、`allocstall` | Direct compaction、direct reclaim |
| 明明有空閒卻配不到大頁 | `/proc/buddyinfo` | 外部碎片化 |
| 大記憶體服務 CPU 高但 IPC 低 | `perf stat -e dTLB-load-misses` | TLB miss，考慮大頁 |

---

## 七、小測驗（答案將於第 112 堂開頭公布）

1. **Row Buffer 計算**：假設 tCL = tRCD = tRP = 14 ns。程式 A 依序走訪一個 64 MB 的 `int[]`；程式 B 走訪同樣大小、但節點隨機散在 heap 的 linked list。
   - (a) 分別說明 A 和 B 大多會遇到 row hit、miss 還是 conflict，以及每次 DRAM 存取大約的核心時序延遲。
   - (b) 除了 row buffer，還有哪兩個硬體因素讓 B 更慢？

2. **THP 與 Redis**：你的 Redis 容器每次 RDB 快照時，記憶體用量從 10 GB 衝到 16 GB，P99 延遲也跳升。
   - (a) 用 Copy-on-Write 和 THP 解釋原因。
   - (b) 但你另一台 PostgreSQL 卻建議**開**大頁（`huge_pages = on`）。為什麼兩者建議相反？PostgreSQL 用的是哪一種大頁？

3. **容器 OOM 偵探**：一個 Go 服務在 K8s 設了 `limits.memory: 512Mi`，Prometheus 看到的 Go heap 才 280 MB，但 Pod 一直以 `OOMKilled`、exit code 137 重啟，節點本身還有 20 GB 空閒。
   - (a) 為什麼節點有空閒記憶體，Pod 還是被殺？這是哪一種 OOM？
   - (b) heap 280 MB 為什麼還會超過 512 MiB？請說出至少兩個可能原因，以及對應的處理方式。
   - (c) 如果這個 Pod 是 BestEffort，和 Guaranteed 相比，在**節點層級**記憶體不足時，誰先被殺？憑什麼機制？

<details><summary>參考答案</summary>

1. **Row Buffer 計算**
   - **(a)** A 是連續存取：同一列（幾 KB）裡的連續 cache line 大多是 **row hit**，只要 tCL ≈ **14 ns**，加上硬體預取，多數存取甚至在 cache 就命中了，頻寬能跑滿。B 是隨機指標跳躍：下一個節點常常落在不同 row，同一個 bank 正開著別的列，就是 **row conflict**，要 tRP + tRCD + tCL ≈ **42 ns**（bank 剛好閒著是 row miss，約 28 ns），還沒算控制器排隊。
   - **(b)** ① **CPU cache miss 和預取失效**：下一個位址要讀完目前節點才知道，預取器猜不到，每步都要等完整的記憶體延遲（約 80～120 ns），而且沒辦法平行發出（記憶體層級平行度很差）。② **TLB miss**：節點散在很多不同的 4 KB 頁，TLB 覆蓋不到，還要額外走頁表。

2. **THP 與 Redis**
   - **(a)** RDB 快照會 `fork()`，父子用 Copy-on-Write 共用頁。父行程每寫一個 key，就要複製那一頁。THP 開著時頁是 **2 MB**，寫 1 個小 key 也要複製 2 MB，寫入一多，複製量暴增，記憶體從 10 GB 衝到 16 GB；複製大頁的 page fault 本身就慢，還可能觸發 compaction，所以 P99 跳升。處理：把 THP 設成 `never` 或 `madvise`，再搭配 `vm.overcommit_memory = 1` 避免 `fork` 失敗。
   - **(b)** PostgreSQL 的 shared buffers 是一大塊**長期存在、預先配置好的共享記憶體**，不靠 `fork` + COW 寫入的模式來膨脹，大頁帶來的 TLB 好處遠大於壞處。它用的是 **HugeTLB 靜態大頁**（要預先設 `vm.nr_hugepages`），不是 THP，所以沒有 THP 的動態 collapse、compaction 卡頓和 COW 放大問題。

3. **容器 OOM 偵探**
   - **(a)** 這是 **cgroup 內部 OOM**：K8s 的 `limits.memory` 會寫進 cgroup 的 `memory.max`，只要**這個 cgroup 自己**的用量超過 512 MiB 又回收不了，核心就在這個 cgroup 裡挑行程送 SIGKILL（137）。整台節點有沒有空閒不重要。
   - **(b)** 可能原因與處理：
     - **GC 時機**：`GOGC=100` 讓 heap 長到存活量的約兩倍才回收，280 MB 的存活資料可能衝到 500 MB 以上。→ 設 **`GOMEMLIMIT`**（例如 450MiB）。
     - **非 heap 記憶體**：goroutine stack、cgo / C 函式庫配置的記憶體、mmap 的檔案、runtime 還沒還給 OS 的頁，都算在 cgroup 裡，但不在 heap 指標裡。→ 看 `/proc/<pid>/smaps_rollup` 和 `runtime/metrics`，排查 goroutine 洩漏或 cgo。
     - **THP 膨脹**：`AnonHugePages` 很高，代表很多小配置被撐成 2 MB 頁。→ THP 改 `madvise` 或 `never`。
     - **page cache 也算在 cgroup**：大量讀寫檔案時，髒頁一時寫不回去、回收不了。→ 控制檔案 I/O 或調高限制。
   - **(c)** **BestEffort 先被殺**。K8s 依 QoS 設定 `oom_score_adj`：BestEffort 是 **1000**，Guaranteed 是 **-997**，核心 `oom_badness()` 會把這個值加進分數，BestEffort 的分數幾乎一定最高。而且在核心 OOM 之前，kubelet 的 **eviction** 也會優先驅逐 BestEffort Pod。

</details>
