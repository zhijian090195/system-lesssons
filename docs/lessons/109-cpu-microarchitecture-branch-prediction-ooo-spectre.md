# 第 109 堂：現代 CPU 微架構深度解剖（Branch Prediction、Out-of-Order Execution、ROB、Spectre/Meltdown 與分支友善程式設計）

> **整體架構定位**：這是進階第九組（109～114）的第一堂，屬於硬體與執行層的深度核心。你在第 10 堂學過 CPU 快取與 False Sharing、第 11 堂學過記憶體模型與 Memory Barrier、第 76 堂學過 Linux 效能分析、第 108 堂把系統連回電力與機房物理極限。這一堂要揭開 CPU 晶片外殼——搞懂 **你的程式碼明明是一行一行寫的，為什麼現代 CPU 卻能「亂序偷跑、猜測未來」，而這份聰明又怎麼催生出 Spectre / Meltdown 與雲端多租戶的效能代價**。

---

## 一、從管線到亂序執行：為什麼 CPU 不乖乖「一行一行做」？

你寫的 Go 或 C# 程式經過編譯後是一串機器指令，語意上保證「上一行做完才輪到下一行」。但如果 CPU 真的這麼老實，效能會慘不忍睹——因為：
- 一條加法指令可能只要 1 個 clock cycle，
- 但從 L1 快取拿資料要幾個 cycles，從 DRAM 拿資料卻可能要 **數百個 cycles**。

如果 CPU 每次等記憶體都要停下來乾瞪眼，整顆晶片的運算單元大半時間都在空轉。所以現代超純量（Superscalar）CPU 做了兩件事：**指令管線（Pipeline）** 與 **亂序執行（Out-of-Order Execution, OoO）**。

### 1. 亂序執行、按序提交（Execute Out-of-Order, Commit In-Order）

核心原則非常優雅：**執行過程可以亂序插隊搶跑，但「對外可見的結果」必須嚴格照程式原本的順序提交（Retire / Commit）。**

~~~mermaid
flowchart LR
    FE["Frontend: Fetch & Decode"] --> BP["Branch Predictor & BTB"]
    BP -.->|"預測下一條位址"| FE
    FE --> RN["Register Renaming & Dispatch"]
    RN --> RS["Reservation Station / Scheduler"]
    RN --> ROB["Reorder Buffer (ROB)"]
    RS --> ALU["ALU / FPU / Branch Units"]
    RS --> LSU["Load / Store Unit"]
    ALU --> WB["Writeback (CDB)"]
    LSU --> WB
    WB --> ROB
    ROB --> CM["In-Order Commit / Retire"]
~~~

把這張圖拆成四個你應該記住的角色：

1. **Frontend（取指與解碼）**：把指令從 I-Cache 抓出來、解碼成更小的微操作（μops）。這裡同時問 **Branch Predictor**：「前面這條跳躍指令，等一下會往哪邊跳？」
2. **Register Renaming（暫存器重新命名）**：程式設計師只有少數架構暫存器（例如 x86-64 的 `rax`、`rbx`）。如果兩條毫無關係的指令剛好都想寫 `rax`，會產生**假相依（WAR / WAW hazard）**。CPU 內部其實有上百個實體暫存器（Physical Register File），透過重新命名把假相依直接消除。
3. **Reservation Station + 多組執行單元**：μops 被丟進排程佇列，**誰的操作數先準備好，誰就先衝去執行**，不需要傻等前面卡住的 DRAM 讀取。
4. **Reorder Buffer（ROB，重排緩衝區）**：**靈魂元件**。它是一條 FIFO 環狀佇列，按程式原本順序記錄每一條已派發、但尚未提交的指令：
   - 就算第 5 條指令比第 2 條指令早算完，它也得待在 ROB 裡等第 2、3、4 條都確定完成且沒有例外（exception）或分支猜錯，才能按順序真正更新架構狀態與記憶體。
   - **如果第 2 條突然發現分支猜錯或觸發 Page Fault**：CPU 只要把 ROB 裡第 2 條之後的投機結果**整批作廢（Flush）**，對外就好像它們從未發生過！

### 2. 舉個一眼懂的小例子

```text
(1) r1 = load [ptr_a]     // 不幸 L3 miss，要等 200 cycles
(2) r2 = r1 + 1           // 真相依 (RAW)：必須等 (1)
(3) r3 = r4 * r5          // 跟 (1)(2) 完全無關！
(4) r6 = r3 + 10          // 只相依於 (3)
```

在順序執行 CPU 上，`(3)`、`(4)` 只能乾等 200 cycles；但在 OoO CPU 上：
- `(1)` 去等記憶體的同時，`(3)`、`(4)` 馬上就被派發算完並停在 ROB 等著；
- 等 `(1)` 的資料回來、`(2)` 算完後，ROB 再依 `(1) -> (2) -> (3) -> (4)` 的順序快速提交。

> **跟第 11 堂（記憶體模型）的連結**：CPU 為了效能會亂序執行記憶體讀寫，但為了維持單執行緒語意（as-if-serial），會靠 Load/Store Buffer 與記憶體順序規則把關；而多執行緒共享記憶體時，跨核心才需要你用 atomic / memory barrier 去限制這種重排。

---

## 二、分支預測（Branch Prediction）：猜錯一次要付多少學費？

當管線裡同時飛著十幾到幾十個階段的指令，每當遇到 `if`、迴圈或函式呼叫（`call` / `ret`）時，CPU 根本還不知道條件成立不成立，但 Frontend 不能停下來等——**一停，整條管線就斷流。**

於是 CPU 選擇「先猜再說」（Speculative Execution，投機執行）：
- **猜對了**：全速前進，幾乎零額外成本。
- **猜錯了（Branch Misprediction）**：必須把猜錯路徑上所有已抓進來、算到一半的指令全部清空（**Pipeline Flush**），再從正確目標重新取指。在現代深管線 x86 / ARM 核心上，一次猜錯通常會賠掉約 **十幾個到二十個 clock cycles** 的有效吞吐量（再加上浪費的電力，連結第 108 堂）。

### 1. 現代預測器在猜哪三件事？

| 子元件 | 要預測的問題 | 生活化比喻 |
| --- | --- | --- |
| **條件預測器（Direction Predictor）** | 這個 `if` 會不會跳（Taken / Not Taken）？ | 猜今天這個路口紅綠燈是紅是綠 |
| **BTB（Branch Target Buffer）** | 如果是間接跳躍（例如虛擬函式 / interface call），目標位址在哪？ | 猜下一個彎道會轉去哪條街 |
| **RSB（Return Stack Buffer）** | 函式結束執行 `ret` 時，應該跳回哪裡？ | 維護一份呼叫堆疊便條紙，壓棧與彈棧幾乎零猜錯 |

### 2. 預測器怎麼越猜越準？（從 2-bit 到 TAGE）

- **1-bit 記錄器**：只記「上次有沒有跳」。缺點是在迴圈最後一次退出時會猜錯，下一次再進迴圈又再猜錯（連續錯兩次）。
- **2-bit 飽和計數器（Saturating Counter）**：四個狀態（強不跳 / 弱不跳 / 弱跳 / 強跳），需要連續兩次反轉才會改變預測方向，完美擋掉單次例外（例如迴圈結束那一次）。
- **全域/局部歷史（Gshare、Two-Level Adaptive）**：不只看「這一條 `if` 自己上次怎麼樣」，還把**最近幾十次分支的歷史紀錄（Global History Register, GHR）**跟程式計數器混在一起查表，於是能學到跨 `if` 的相關性（例如：前面 `a == 0` 成立，後面 `b == 0` 通常也不成立）。
- **TAGE（TAgged GEometric history length）**：現代高效能 CPU 的主流架構理念——同時維護多張表，分別使用不同長度（幾何級數成長）的歷史位元，優先採信「歷史匹配最長」那一張表的預測，準確率在一般商業程式裡常常高到 **95%～99%** 以上。

### 3. 經典反直覺實驗：為什麼「排序後」迴圈快好幾倍？

看這段邏輯：

```go
sum := 0
for _, x := range data {
    if x >= 128 {
        sum += x
    }
}
```

假設 `data` 裡有大量 `0..255` 的整數：
- **未排序（完全隨機）**：每一次 `x >= 128` 的真假就像丟硬幣，任何預測器長期都接近 **50% 猜錯率**，每兩個元素就可能吃一次 pipeline flush。
- **已排序**：前半段幾乎永遠是 `false`，後半段幾乎永遠是 `true`。預測器只在中間 `128` 交界處猜錯一兩次，幾乎 **99.9% 猜中**，執行時間會出現肉眼可見的巨幅落差（即使迴圈計算量完全一模一樣！）。

> **解法提示**：如果你把 `if x >= 128 { sum += x }` 改寫成無分支（Branchless）版本，或編譯器願意翻成 `cmov`（條件搬移指令）或 SIMD mask，就完全不會有分支猜錯——但代價是就算條件不成立，也還是會做一些算術／選擇運算。

---

## 三、聰明的代價：Spectre 與 Meltdown 到底利用了什麼？

這是電腦系統安全史上最震撼的發現之一：**硬體沒有「邏輯 bug」——ROB 回滾得超乾淨，所有暫存器與記憶體狀態都完美復原了。問題出在：ROB 沒有順便把「CPU 快取」和「預測器狀態」回滾！**

這種「程式邏輯不可見、但能透過**執行時間差**偷看出來」的狀態，稱為 **微架構側信道（Microarchitectural Side Channel）**。

### 1. Spectre v1（幽靈：邊界檢查繞過）一步步怎麼偷資料？

~~~mermaid
sequenceDiagram
    participant Att as 攻擊者控制輸入 x
    participant BP as Branch Predictor
    participant CPU as Speculative Execution
    participant Cache as L1/L2 Data Cache

    Att->>BP: 1. 先連續傳入合法的 x 訓練預測器「會通過檢查」
    Att->>CPU: 2. 改傳越界的惡意 x（同時讓 array1_size 不在快取裡）
    CPU->>BP: 3. 預測條件 x < array1_size 為 True，偷跑進 if 區塊
    CPU->>CPU: 4. 越界讀出機密 byte s = array1[x]
    CPU->>Cache: 5. 用機密當索引讀取 probe[s * 4096]，把該 cache line 拉進快取
    CPU-->>CPU: 6. array1_size 回來了，發現猜錯，ROB 乾淨回滾暫存器！
    Note over Cache: 但 probe[s * 4096] 仍然留在快取裡！
    Att->>Cache: 7. 依序測量 probe[0..255 * 4096] 讀取時間
    Cache-->>Att: 8. 只有 probe[s * 4096] 特別快 → 還原出機密 s！
~~~

重點看懂這件事：
- **攻擊者根本不需要拿到 `array1[x]` 的回傳值**。
- 他只是讓投機執行「用機密 `s` 當作陣列下標，去碰一下 `probe` 的某一頁（避免硬體 prefetcher 干擾通常會間隔一個 page 或多個 cache line）」。
- 回滾後，變數全沒了；但**量時間**時，哪一格讀起來飛快（Cache Hit，幾個 cycle），哪一格慢吞吞（Cache Miss，上百 cycle），機密就原形畢露。這叫 **Flush+Reload**（另一類常見手法是 Prime+Probe）。

### 2. Spectre vs Meltdown 一張表分清楚

| 比較項目 | **Meltdown（熔斷）** | **Spectre（幽靈）** |
| --- | --- | --- |
| 核心漏洞本質 | 某些 CPU（主要是早期部分 Intel 處理器）在**權限檢查（User vs Kernel）完成前**就先投機讀出核心位址資料 | 欺騙**分支預測器 / BTB / RSB**，讓程式在自己的權限內投機走進原本不該走的路徑 |
| 跨什麼邊界？ | 使用者空間直接偷讀 **OS Kernel 記憶體**（包含實體記憶體映射區） | 跨程序、跨瀏覽器分頁（沙盒）、或甚至在雲端多租戶虛擬機之間偷資料 |
| 軟體層主要緩解 | **KPTI**（Kernel Page-Table Isolation）：切換使用者態時卸載核心頁表映射 | **Spectre v1**：插入 `lfence` / `array_index_nospec`；**Spectre v2**：**Retpoline**、微碼 **IBRS / IBPB / eIBRS** |
| 硬體根本改善 | 新世代 CPU 在矽片內直接修補權限檢查時機 | 硬體強化隔離預測狀態，但完全消滅投機側信道極難（效能取捨） |

### 3. 為什麼這會讓你的 Docker / 雲端系統變慢？

連結你在第 3 堂（System Call）與第 79 堂（KVM/Firecracker）學到的東西：
- 打開 **KPTI** 之後，每一次 `syscall` 或中斷都要切換頁表（CR3），造成 TLB 壓力暴增——對高頻 `read/write`、資料庫與高併發 I/O 服務影響最顯著（雖然現代新 CPU 已搭配 PCID 與硬體修補把損耗壓低不少）。
- 打開 **Spectre v2 緩解**（IBPB / IBRS / Retpoline）會讓頻繁的跨 VM / 跨程序上下文切換與間接跳躍變慢。
- 這也是為什麼對**高敏感多租戶雲端**（例如跑不可信程式碼的 Serverless / AI Agent 沙盒，第 95 堂），雲端廠商除了靠 Firecracker MicroVM，還常會搭配 **關閉超執行緒（SMT / Hyper-Threading）** 或做核心排程隔離（core scheduling），避免同一顆實體核心上的兩個租戶共享 L1 快取與分支預測器狀態。

---

## 四、連結你的實務：C#、Go、Docker 與雲端怎麼用這堂課？

### 1. Go 實例：分支友善寫法與 BCE（Bounds Check Elimination）

在 Go 的熱路徑（例如高吞吐封包／解析器／影像像素處理）裡，有兩個常見的微架構陷阱：
1. **高度隨機的 `if/else`** 導致大量 branch misses。
2. **頻繁透過 `interface` 呼叫方法**（indirect branch），如果執行期底層型別一直變，BTB 很容易預測失敗。

對照一下「分支版」與「無分支累加版」的寫法概念：

```go
// 分支版：data 若完全隨機且接近一半 >= 128，branch predictor 會不斷 flush
func sumBranchy(data []int) int {
	sum := 0
	for _, x := range data {
		if x >= 128 {
			sum += x
		}
	}
	return sum
}

// 無分支想法（示意）：利用符號位遮罩消除跳躍（實務上先量測，確認是否勝過編譯器自動產生的 CMOV）
func sumBranchless(data []int) int {
	sum := 0
	for _, x := range data {
		// 當 x >= 128 時，(x - 128) >= 0，右移 63 位得 0，取反得全 1 (-1)
		// 當 x < 128 時，(x - 128) < 0，右移 63 位得 -1，取反得 0
		mask := ^((x - 128) >> 63)
		sum += x & mask
	}
	return sum
}
```

> **提醒**：不要盲目把所有 `if` 都改寫成這種難讀的位元魔術！很多時候現代編譯器已經會自動幫你轉成 `cmov`；**一定先用基準測試與硬體計數器確認瓶頸真的是 branch-misses**，再決定要不要改。

另外，Go 編譯器做切片存取 `data[i]` 時會插邊界檢查（bounds check），通常這是一條幾乎 100% 猜中的「不越界」分支，但仍佔用前端與 BTB 資源。用 `for i, v := range data` 或事先 `_ = data[len(data)-1]` 提示編譯器，可以觸發 **BCE（Bounds Check Elimination）**。

### 2. C# / .NET 實例：Dynamic PGO 與虛擬呼叫去虛擬化

在 .NET 8 / 9+ 中，JIT 編譯器內建 **Dynamic PGO（Profile-Guided Optimization）** 與 **Tiered Compilation**，本質上就是在幫 CPU 的分支預測器鋪紅毯：
- **Guarded Devirtualization**：原本呼叫 `IService.Process()` 是一個容易讓 BTB 猜錯的間接跳躍；Dynamic PGO 觀察到熱路徑 95% 都是某個具體型別 `OrderService` 後，會改寫成一條極便宜的型別比對 + 直接呼叫（甚至直接 inline！）。
- **Hot/Cold Block Layout**：把「幾乎一定會跑的快樂路徑（hot path）」排成連續位址，讓 I-Cache 與 Frontend 一次抓滿有用的指令，把罕見的錯誤處理分支（cold path）丟到後面去。
- 在做高密度數值或影像處理（像你之前在醫療 DICOM / 病理影像 canvas 或後端批次運算）時，`System.Numerics.Vector<T>` / `Vector256<T>` 會把條件運算轉成向量遮罩（blend/mask），徹底消除逐像素的 `if` 分支猜錯（連結第 54 堂 SIMD）。

### 3. Linux / Docker 上怎麼親眼看到你的程式有沒有「一直猜錯」？

在 Linux（或有開啟硬體效能計數器權限的環境）用 `perf stat`：

```bash
# 觀察 IPC (instructions per cycle) 與分支預測失敗率
perf stat -e cycles,instructions,branches,branch-misses ./my-service-bench

# 進一步追是哪個函式貢獻最多 branch-misses
perf record -e branch-misses -g ./my-service-bench
perf report
```

怎麼解讀結果？
- **IPC（instructions / cycles）**：一般商業 Web / API 服務常常在 0.8～2.0 之間；如果你預期是純運算熱迴圈卻連 0.5 都不到，不是**卡在記憶體（cache miss / TLB miss）**，就是**卡在分支猜錯（branch miss）**。
- **branch-misses / branches**：正常程式多半低於 **1%～2%**。如果某段熱迴圈飆到 **5%～15%+**，恭喜你找到一個非常值得調查的目標（排序／分群／查表／branchless 化）。
- **Docker / 雲端容器注意事項**：多數受管理的雲端容器（或未授權的 Container）基於安全考量（包括防側信道！）會限制 `perf_event_open` 存取硬體 PMC；在本地開發機、裸機或專用的壓測 VM 上跑 `perf stat` 會準確得多。而在虛擬機裡，也記得檢查是否有因為 Spectre/Meltdown 緩解策略導致系統呼叫成本偏高（例如 `cat /sys/devices/system/cpu/vulnerabilities/*`）。

---

## 五、工程取捨：什麼時候該管微架構？什麼時候不用？

| 情境 | 值不值得優化分支與微架構？ | 原因 |
| --- | --- | --- |
| 一般 CRUD API / I/O 等 DB 與外部 HTTP | **不值得** | 一次網路 RTT 或 DB 查詢動輒幾毫秒，是 pipeline flush（幾奈秒）的**數十萬倍** |
| 序列化、Parser、正則、壓縮、影像像素處理、即時撮合引擎 | **非常值得** | CPU-bound 熱迴圈，分支猜錯率從 10% 降到 0.5%，常能直接換回明顯吞吐量與雲端省錢 |
| 跑多租戶不可信程式碼（沙盒 / Serverless / AI 工具執行環境） | **務必納入安全設計** | 微架構側信道是真實威脅，必須考慮 VM 邊界、核心隔離與 SMT 取捨 |
| 看到網路上說「位元運算無分支一定比較快」 | **先量測再改** | 犧牲可讀性卻可能被編譯器本來就優化好的 `cmov` 打敗，或在預測率 99% 時反而更慢 |

---

## 六、小結

1. **亂序執行、按序提交**：CPU 靠 **Register Renaming** 消除假相依、靠 **Reservation Station** 讓準備好的指令先跑，最後靠 **ROB** 嚴格按程式順序提交（或在猜錯／發生例外時乾淨回滾）。
2. **分支預測是現代高 IPC 的命脈**：透過 2-bit / 歷史關聯 / TAGE、BTB、RSB 猜測方向與跳躍目標；猜錯一次會付出十幾個到二十個 cycles 的 pipeline flush 成本。
3. **Spectre 與 Meltdown 暴露了微架構側信道**：ROB 只保證「架構狀態」正確回滾，卻沒清掉**快取與預測器痕跡**；攻擊者透過讀取時間差把機密推算出來。
4. **安全緩解不是免費午餐**：KPTI、Retpoline、IBRS/IBPB 與關閉 SMT 都會帶來可觀的效能／切換開銷，尤其在高頻 syscall 與多租戶雲端環境最明顯。
5. **分支友善工程靠「量測 → 分群/消除熱點猜錯」**：善用 `perf stat` 的 IPC 與 `branch-misses`，理解編譯器／JIT（如 Go BCE、.NET Dynamic PGO）幫你做了什麼，只在真正 CPU-bound 熱路徑動手改寫。

---

## 七、小測驗（共 3 題，答案將於第 110 堂開頭公布）

1. **ROB 與亂序執行**：
   - (a) 為什麼亂序執行 CPU 一定要有 **Reorder Buffer（ROB）**，而不能「誰先算完就直接把結果寫回架構暫存器或主記憶體」？請舉出至少**兩個**原因。
   - (b) 「Register Renaming（暫存器重新命名）」能消除哪一種資料相依？遇到真正的 RAW（Read-After-Write，下一條真的需要上一條的計算結果）時，重新命名能幫上忙嗎？

2. **分支預測與效能怪現象**：
   - (a) 有一支處理陣列的熱迴圈，裡面只有一句 `if (val >= threshold) sum += val;`。當輸入資料「**完全隨機分布**」與「**事先排序好**」時，雖然做的比較次數完全相同，效能卻差了好幾倍。請用 **Branch Predictor 與 Pipeline Flush** 的機制解釋原因。
   - (b) 假設這段迴圈在某台機器上 `perf stat` 顯示 `branch-misses` 高達 12%。除了把整個陣列先排序（注意排序本身也要 O(n log n) 成本！）之外，請寫出**一種**可能的改進方式，以及它什麼時候反而會變慢或沒必要？

3. **Spectre / Meltdown 與雲端架構**：
   - (a) 用你自己的話區分 **Spectre（特別是 v1）** 和 **Meltdown** 的本質差異；並解釋「明明 CPU 發現猜錯後已經透過 ROB 把暫存器回滾了，攻擊者到底是靠什麼拿到機密資料的？」
   - (b) 你現在幫客戶設計一個需要執行「外部使用者提交之未知腳本」的雲端平台（多租戶 SaaS）。除了 Docker 容器的 namespace/cgroup 之外，從今天學到的微架構側信道角度，你會怎麼設計更安全的隔離層，以及這可能帶來什麼效能／成本取捨？

<details><summary>參考答案</summary>

1. **ROB 與亂序執行**：
   - **(a)** 至少兩個關鍵原因：
     1. **精準例外（Precise Exceptions）**：如果第 5 條指令先跑完寫入結果，但第 2 條指令突然觸發 Page Fault 或除零例外，程式狀態就會處於「部分未來指令已生效」的毀損狀態，OS 無法正確處理與恢復。
     2. **分支猜錯回滾（Misprediction Recovery）**：CPU 經常在分支條件未知前就投機執行後面指令；若最後發現猜錯，必須靠 ROB 把該分支之後的投機結果整批作廢，確保錯路徑的結果不會污染正式架構狀態與記憶體。
   - **(b)** Register Renaming 能消除的是**假相依（False Dependencies）**：**WAR（Write-After-Read）**與 **WAW（Write-After-Write）**，因為它們只是剛好撞到同一個有限的架構暫存器名稱。對於真正的 **RAW（Read-After-Write，真資料相依）**，重新命名**沒有辦法**跳過等待，後面的指令依然必須等前一條算出真正的值後才能執行。

2. **分支預測與效能怪現象**：
   - **(a)** 當資料**事先排序**時，條件結果呈現高度規律（前面長串皆為 false、後面長串皆為 true），分支預測器幾乎只需在跨越門檻值附近猜錯一兩次，預測準確率極高，管線能全速滿載。當資料**完全隨機**時，每次分支真假接近丟硬幣，預測器大量猜錯，每次猜錯都必須觸發 **Pipeline Flush**（清空十幾個階段並重抓指令），導致大量 clock cycles 浪費在重填管線上，實際效能暴跌。
   - **(b)** 改進方式例如：**無分支改寫（Branchless programming）**，用算術／位元遮罩（mask）或引導編譯器使用 **`cmov`（條件搬移指令）** 或 **SIMD 向量遮罩**，徹底消除條件跳躍與 flush 成本。
     - **什麼時候反而沒必要或變慢**：① 當分支原本就高度可預測（例如 98%+ 總是走同一條路，或熱分支裡包著非常昂貴的計算，無分支版反而必須「不管條件成不成立都把昂貴運算做完」）；② 該函式根本不是系統瓶頸（例如 I/O-bound CRUD API），盲目改寫只會犧牲可讀性。

3. **Spectre / Meltdown 與雲端架構**：
   - **(a)**
     - **Meltdown** 是硬體在權限檢查（User vs Kernel）完成前，就提前投機讀出高權限核心記憶體資料並留下微架構痕跡（通常靠 KPTI 隔離頁表與新版硬體修正）。
     - **Spectre v1** 則沒有違背權限邊界檢查硬體——它是**誘騙分支預測器**去投機執行合法程式裡原本不該進去的分支（例如越界讀取），把機密讀入暫存器並用來間接存取 probe 陣列。
     - **怎麼拿到資料**：ROB 只回滾了架構可見的暫存器與記憶體寫入，**沒有回滾 CPU 快取（L1/L2 Cache）等微架構狀態**。攻擊者事後逐格量測 probe 陣列各位置的存取時間（Flush+Reload 等側信道），存取明顯飛快（Cache Hit）的那一格索引，就對應到原本投機讀出的機密值。
   - **(b)** 設計方向：
     - 單靠共用同一個 Host Kernel 的一般 Docker 容器隔離性不足，應加上更強的虛擬化邊界（如 **KVM / Firecracker MicroVM**，每個租戶或任務獨立客體核心），並套用最新的 OS/微碼緩解（KPTI、Retpoline/eIBRS、`nospec`）。
     - 針對極高敏感場景，可進一步**關閉超執行緒（SMT / Hyper-Threading）**，或啟用核心排程隔離（core scheduling），避免不同租戶的執行緒同時跑在同一顆實體核心上共享 L1 Cache 與分支預測器狀態。
     - **效能／成本取捨**：虛擬機啟動／記憶體額外開銷增加；關閉 SMT 會直接損失一部份多執行緒吞吐量（通常約需多買一些運算容量）；開啟微架構緩解也會讓系統呼叫與上下文切換延遲上升，必須在安全性、延遲與雲端帳單之間取得平衡。

</details>
