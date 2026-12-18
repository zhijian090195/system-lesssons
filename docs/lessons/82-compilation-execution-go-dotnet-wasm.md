# 第 82 堂：編譯與執行：Go 編譯器、.NET JIT/AOT、WebAssembly

> 位置：**進階主題第四組第四堂**，屬於「作業系統 / 程式執行環境」層。上一堂講程式跑起來之後記憶體怎麼被 GC 回收；這堂往前推一步：**你寫的 Go、C# 原始碼，到底是怎麼變成 CPU 能執行的機器碼？** 為什麼 Go 編完就是一個可執行檔、.NET 卻要先編出 IL 再交給 JIT、而 WebAssembly 又號稱能當新一代沙盒？會串連到第 10 堂（CPU cache）、第 12 堂（容器）、第 51 堂（Go runtime）、第 54 堂（SIMD）、第 75 堂（Envoy）與第 81 堂（逃逸分析與 GC）。

## 0. 先公布第 81 堂測驗答案（重點版）

1. **(a)** 目標堆積 ≈ 活堆積 × (1 + GOGC/100) = 600 MB × 2 = **約 1.2 GB**。Go 不會自動讀 cgroup 上限，還沒到 1.2 GB 觸發點就先撞破 1 GiB limit，被核心 OOM killer 殺掉。**(b)** 設 `GOMEMLIMIT=900MiB`，逼近上限時 GC 會變積極；代價是若活堆積本身接近上限，GC 會頻繁觸發、CPU 飆高（解法是減少活物件或加 limit）。也可調低 `GOGC`（例如 50），代價是平常也更常 GC。
2. 假設 A 已標黑、C 還是白、灰色的 B 指著 C。Goroutine 執行 `A.ptr = C` 後再 `B.ptr = nil`：GC 掃 B 時看不到 C，又不會重掃已黑的 A，導致 C 在標記結束時仍為白色而被誤收，形成 use-after-free。寫入屏障會在寫指標時把 C 塗灰，守住「黑不指白」。
3. **(a)** 200,000 bytes 超過 **85,000 bytes** 門檻，直接配置在 **LOH**；LOH 只在昂貴的 **Gen2 GC** 才回收，預設又不壓縮，容易碎片化。**(b)** 用 `ArrayPool<byte>.Shared.Rent` / `Return` 重用緩衝區，或改成串流分塊處理（如 `System.IO.Pipelines`）。

---

## 1. 從原始碼到機器碼：編譯器的三段式管線

CPU 看不懂 `if`、`for`、`struct`，它只認得固定長度的二進位指令（例如 x86-64 或 ARM64 的 `ADD`、`MOV`、`JMP`）。把人類寫的程式碼翻譯成機器碼，現代編譯器（Go `gc`、LLVM、.NET RyuJIT）幾乎都分成三段：

~~~mermaid
flowchart LR
  SRC[原始碼 Go / CSharp / Rust] --> FE[前端 Frontend<br/>詞法 / 語法 / AST / 型別檢查]
  FE --> IR[中端 Middle-end<br/>IR 與 SSA 形式<br/>內聯 / 逃逸分析 / 死碼消除]
  IR --> BE[後端 Backend<br/>指令選擇 / 暫存器配置<br/>產出 x86-64 或 ARM64 機器碼]
~~~

- **前端（Frontend）**：把文字切詞（Lexing）、組成抽象語法樹（AST）、做型別檢查。這一段跟「寫什麼語言」有關，跟「跑在什麼 CPU」無關。
- **中端（Middle-end）**：把 AST 轉成**中間表示（IR, Intermediate Representation）**，現代編譯器幾乎都用 **SSA（Static Single Assignment，靜態單賦值）**——每個變數只會被賦值一次（例如 `x1 = 1; x2 = x1 + 2`）。為什麼要這麼麻煩？因為「每個值只有一個來源」讓資料流一目了然，編譯器能非常乾淨地做各種**與平台無關的最佳化**：
  - **常數摺疊（Constant Folding）**：`24 * 60 * 60` 直接算成 `86400`。
  - **死碼消除（Dead Code Elimination）**：永遠走不到的 `if false` 分支直接砍掉。
  - **函式內聯（Inlining）**：把短小函式的內容直接貼到呼叫點，省下函式呼叫開銷，也打開更多後續最佳化空間。
  - **逃逸分析（Escape Analysis）**：判斷物件能不能留在堆疊（第 81 堂）。
  - **邊界檢查消除（BCE）**：如果編譯器證明迴圈索引 `i` 一定小於 `len(slice)`，就不必每次存取都檢查越界。
- **後端（Backend）**：跟「目標 CPU」有關。決定哪幾條 IR 對應哪些 CPU 指令（例如能不能用第 54 堂的 SIMD 向量指令）、把大量虛擬變數塞進有限的實體暫存器（Register Allocation，塞不下才溢位到堆疊），最後輸出真正的機器碼。

---

## 2. 兩大執行哲學：AOT vs JIT

關鍵差別在於**「後端產出機器碼」這一步什麼時候做**：

- **AOT（Ahead-Of-Time，提前編譯）**：在你的電腦或 CI/CD 建置時就編好目標 CPU 的機器碼（代表：Go、Rust、C/C++、.NET Native AOT）。
- **JIT（Just-In-Time，即時編譯）**：建置時只編到平台無關的中間碼（.NET 的 IL、Java 的 Bytecode），程式**跑起來之後**再由執行環境裡的編譯器動態翻譯成機器碼（代表：.NET CoreCLR RyuJIT、JVM HotSpot、Node.js/Chrome V8）。

| 面向 | AOT（Go、.NET Native AOT） | JIT（.NET CoreCLR、JVM） |
|---|---|---|
| 冷啟動速度 | **極快**（毫秒級，直接跑機器碼） | 較慢（要載入 runtime + 邊跑邊編譯） |
| 記憶體佔用 | **較低**（執行期不帶編譯器、不留中介資料） | 較高（runtime + JIT 編譯器 + code cache） |
| 峰值吞吐量 | 穩定；缺乏執行期資訊，除非加 PGO | **極高**（能看真實資料分佈做動態特化） |
| 動態特性（反射、動態載入） | 受限（未用到的型別可能被裁掉） | 完整支援 |
| 容器映像大小 | 極小（Go 可到 10～20 MB） | 較大（需帶 .NET runtime，約 80～200 MB） |

一個直覺比喻：**AOT 像出門前把整份演講稿翻譯成當地語言背好**，上台一秒就能開講，但沒辦法臨場看觀眾反應改稿；**JIT 像帶了一位超強同步口譯**，前幾分鐘要適應講者口音（預熱），但熟了之後能針對聽眾最常問的段落把講稿改寫得超精煉。

---

## 3. Go 編譯器（gc）：快、乾脆、單一二進位

如果你同時寫過 Go 和 C#，一定對 Go 的 `go build` 印象深刻：幾秒就編完，產出一個**自給自足的單一執行檔**（裡面直接包進了第 51 堂的 GMP 排程器和第 81 堂的 GC runtime）。

### 為什麼 Go 編譯特別快？
1. **沒有標頭檔爆炸**：C++ 每 `#include` 一次就重解析幾萬行標頭檔；Go 編完套件會產出精簡的 **export data**（只放公開簽章與內聯體），引用者直接讀二進位摘要，且禁止循環依賴。
2. **務實的 SSA 後端**：Go 的 SSA 最佳化走「80/20 法則」，只做性價比最高的最佳化（逃逸分析、內聯、BCE、去重複），不做像 LLVM `-O3` 那樣耗時極長的超激進最佳化，換取極快的開發迭代速度。

### 日常最有感的兩個最佳化：內聯與逃逸分析
你可以直接叫 Go 編譯器「把心裡話印出來」：

~~~bash
go build -gcflags="-m" ./...
~~~

它會告訴你：
- `can inline Foo` / `inlining call to Foo`：Go 給每個函式算一個「成本分數」（預設預算 80），超過就不內聯。小工具函式被內聯後，連帶著裡面的指標也不會逃逸到 heap！
- `x escapes to heap`：只要某個值被傳進 `interface{}`（例如 `fmt.Println(x)`）或指標活得比函式久，就會逃逸到堆積，增加 GC 壓力。

### Go 的秘密武器：PGO（Profile-Guided Optimization）
傳統 AOT 最大的遺憾是「編譯時不知道線上哪條路徑最熱、哪個介面實際上 99% 都是同一個實作」。Go 1.20 起正式支援 **PGO**：
1. 在線上服務抓一份 30 秒的 CPU profile（`/debug/pprof/profile`），存成專案根目錄的 `default.pgo`。
2. 照常執行 `go build`——編譯器會自動讀這份 profile！
3. 它會對**熱點呼叫**放寬內聯預算，並對介面呼叫做**去虛擬化（Devirtualization）**：例如發現 `io.Reader` 95% 都是 `*bytes.Reader`，就在機器碼裡加一個快速分支「如果是 `*bytes.Reader` 直接內聯跑，否則才走介面虛擬表」。

實務上幾乎零改碼就能白撿 **2%～7% CPU 效能**，在高負載微服務裡非常划算。

### 交叉編譯與靜態連結
~~~bash
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -ldflags="-s -w" -o myapi .
~~~
- `CGO_ENABLED=0`：關閉 C 函式庫依賴，產出純靜態二進位，直接塞進 `FROM scratch` 或 `distroless` 容器就能跑。
- `-s -w`：拿掉符號表與 DWARF 除錯資訊，檔案再縮小約 25%～30%。

---

## 4. .NET 執行模型：IL、分層 JIT、Dynamic PGO 與 Native AOT

C# 走的是另一條路：`dotnet build` 並不是產出 x86/ARM 機器碼，而是把 C# 編譯成 **IL（Intermediate Language）** 放進 `.dll`。執行時由 CLR（Common Language Runtime）接手，而且現代 .NET（.NET 8/9）把 JIT 玩到了極致：

~~~mermaid
flowchart TD
  CS[CSharp 原始碼] -->|roslyn| IL[IL 中間碼 .dll]
  IL --> R1[路線一: CoreCLR JIT]
  IL --> R2[路線二: PublishAot=true]

  R1 --> T0[Tier 0 Quick JIT<br/>快速產碼 + 插探針收集 profile]
  T0 -->|熱點函式呼叫超過門檻| T1[Tier 1 RyuJIT + Dynamic PGO<br/>去虛擬化 / 內聯 / SIMD]
  T0 -->|長迴圈執行中直接替換| OSR[OSR 堆疊上即時替換]
  OSR --> T1

  R2 --> ILC[ILCompiler 靜態編譯 + Trimming]
  ILC --> BIN[單一原生機器碼執行檔<br/>無 JIT / 毫秒啟動]
~~~

### (1) 分層編譯（Tiered Compilation）+ Dynamic PGO
如果一啟動就把每個函式都用最高等級最佳化編譯，冷啟動會慢到受不了；所以 .NET 分兩層：
- **Tier 0（Quick JIT）**：啟動時先用最快速度編出「能跑就好」的機器碼，順便插上輕量探針，記錄「這個分支往哪邊走得多」、「這個 `ILogger` 或 `IEnumerable<T>` 實際上是哪個類別」。
- **Tier 1（Optimized JIT）**：某個函式呼叫超過門檻（預設約 30 次）變成熱點後，背景執行緒會拿著 Tier 0 收集到的真實資料（**Dynamic PGO**，.NET 8 起預設開啟）重新用 RyuJIT 深度編譯，做 **Guarded Devirtualization**（猜最常見的具體類別直接內聯）、迴圈展開、甚至自動套用目標 CPU 才有的 **AVX2 / AVX-512 SIMD 指令**（AOT 為了相容舊 CPU 通常不敢預設開）。
- **OSR（On-Stack Replacement）**：萬一一個函式只被呼叫一次，但裡面有個跑一億次的 `for` 迴圈怎麼辦？OSR 能在迴圈**跑一半的時候**，把當前堆疊框無縫切換成 Tier 1 最佳化後的機器碼！

這也是為什麼長跑的 ASP.NET Core 服務在預熱幾秒後，吞吐量常常非常驚人。

### (2) ReadyToRun（R2R）與 Native AOT
- **ReadyToRun（`PublishReadyToRun=true`）**：折衷方案。發佈時先把大部分 IL 預編成機器碼塞進 DLL，減少冷啟動的 Tier 0 編譯時間，同時**保留完整 JIT 能力**（熱點還是能升級到 Tier 1 + Dynamic PGO，反射照常能用）。
- **Native AOT（`PublishAot=true`）**：跟 Go 一樣直接編出**單一原生機器碼**，不包含 JIT。
  - **好處**：冷啟動從幾百毫秒降到十幾毫秒、記憶體省一大截、Docker 映像可縮到 15～30 MB，非常適合 AWS Lambda、Cloud Run（縮到零）或 CLI 工具。
  - **代價**：執行期不能動態生碼（`Reflection.Emit` 失效）；傳統靠反射運作的 `System.Text.Json` 或 EF Core 查詢會出問題，必須改用**編譯期 Source Generators**（例如 `[JsonSerializable]` 產生 `JsonSerializerContext`），並配合 **Trimming** 裁掉未引用的程式碼。

~~~csharp
// .NET Native AOT 必備：用 Source Generator 在編譯期產生序列化程式碼，不靠執行期反射
[JsonSerializable(typeof(OrderDto))]
internal partial class AppJsonContext : JsonSerializerContext { }

var json = JsonSerializer.Serialize(order, AppJsonContext.Default.OrderDto);
~~~

---

## 5. WebAssembly（Wasm）：可攜式沙盒與「下一個運算單位」

講完原生機器碼（Go / Native AOT）和語言專屬虛擬機（.NET CLR），第三個角色是 **WebAssembly（Wasm）**。

很多人以為 Wasm 只是「讓 C++/Rust 在瀏覽器跑更快」，其實它真正的定位是：**一個與語言無關、與硬體無關、天生為安全沙盒設計的低階二進位指令集**（堆疊式虛擬機）。

### Wasm 怎麼同時做到「又安全又快」？
1. **線性記憶體（Linear Memory）**：每個 Wasm 模組只看得到自己的一塊連續位元組陣列（從位址 `0` 到 `N`），沒有指標能指向宿主程式或其他模組的記憶體。引擎（如 Wasmtime、V8）會用**硬體虛擬記憶體 guard page**（第 4 堂）讓邊界檢查幾乎零成本：越界存取直接觸發硬體 fault 被安全攔下。
2. **能力基礎安全模型（Capability-based Security / WASI）**：跟 Linux 容器相反（容器預設共享整個核心，再靠 seccomp 一個個擋），Wasm 模組**預設什麼都不能做**——沒有檔案系統、沒有網路、沒有系統時鐘、沒有環境變數。宿主必須明確「遞給它一把鑰匙」（例如透過 **WASI** 只掛載 `/tmp/plugin` 目錄），它才碰得到。
3. **極快載入與執行**：Wasm 二進位格式緊湊，設計成可以**單趟線性時間**完成型別與安全驗證，邊下載就能邊編譯成宿主機器碼（JIT 或 AOT 預編）。冷啟動常在 **亞毫秒到幾毫秒**。

把第 12 堂（容器）、第 79 堂（Firecracker microVM）和今天的 Wasm 放在同一條光譜上看，就很清楚各自的位置：

~~~mermaid
flowchart LR
  VM[MicroVM / Firecracker<br/>獨立核心 / 強隔離<br/>啟動約 125ms / 記憶體 5MB+] --> CT[容器 / Docker<br/>共用核心 / namespace+cgroup<br/>啟動數十至數百 ms]
  CT --> WASM[Wasm 沙盒 / WASI<br/>同程序記憶體隔離 / 零預設權限<br/>啟動亞毫秒至數 ms / 記憶體 KB 級]
~~~

### Wasm 在後端與雲端實務怎麼用？
- **外掛沙盒（Plugin Sandbox）**：你在第 75 堂看過的 **Envoy Proxy** 就支援 Wasm filter——你可以用 Go（TinyGo）或 Rust 寫一個驗證外掛編成 `.wasm` 塞進 Envoy，外掛就算寫出 bug 當掉，也不會把整個 Proxy 弄掛。資料庫、API Gateway 也越來越多這樣做。
- **邊緣運算與 Serverless**：Fastly Compute、Fermyon Spin、Cloudflare Workers（支援 JS/TS 與 Wasm）把請求直接丟進毫秒級的輕量沙盒跑完就收掉，不用像傳統容器一樣為冷啟動付錢。
- **跨語言互操作（Component Model + WIT）**：用 WIT 定義介面，Rust 寫加密或影像壓縮、C# 或 Go 寫商業邏輯，雙方透過 Wasm 元件直接呼叫，不必再包成 HTTP/JSON 浪費序列化成本。

*(註：目前 Go 標準編譯器支援 `GOOS=wasip1 GOARCH=wasm`，但編出來的檔案會帶完整 runtime 比較大；寫輕量 Wasm 外掛常會改用 TinyGo 或 Rust。)*

---

## 6. Docker 與雲端實務：選型與常見踩坑

1. **短命、會縮到零的服務（Lambda、Cloud Run、排程 Worker）**：
   - 優先選 **Go** 或 **.NET Native AOT**（或 Wasm）。避免傳統 JIT 冷啟動一兩秒 + 記憶體 150 MB 起跳的成本。
2. **長跑、高吞吐的微服務 / ERP 後端**：
   - **Go**（加 PGO）和 **.NET CoreCLR**（開 Tiered JIT + Dynamic PGO）都是頂尖選擇。
   - 跑 .NET JIT 服務在 Kubernetes 時，記得讓 **readinessProbe** 先打過一次核心熱身路徑再導流，否則新 Pod 剛起時，第一批真實使用者會吃到 Tier 0 編譯延遲尖峰。
3. **Docker 常見架構與動態連結坑**：
   - **坑 A（glibc vs musl）**：在 Ubuntu 機器上沒設 `CGO_ENABLED=0` 編出的 Go 二進位會動態連結 `glibc`，丟進 `alpine` 容器（用的是 `musl`）會噴詭異的 `exec ./myapi: no such file or directory`（其實是找不到動態載入器 `/lib64/ld-linux-x86-64.so.2`）。解法：設 `CGO_ENABLED=0`，或用 `distroless/base`。
   - **坑 B（ARM64 vs AMD64）**：在 Apple Silicon Mac（ARM64）本機 `docker build` 後直接推到 x86-64 雲端機器，會直接噴 `exec format error`。解法：交叉編譯指定 `GOARCH=amd64`，或用 `docker buildx build --platform linux/amd64`。

---

## 7. 整理

- 編譯器三段：**前端（語法/型別）→ 中端（IR/SSA 與平台無關最佳化）→ 後端（目標 CPU 機器碼）**。
- **AOT**（Go、.NET Native AOT）把編譯留在建置期，換來極快啟動與小映像；**JIT**（.NET CoreCLR）把編譯搬進執行期，靠 **Tiered Compilation + Dynamic PGO + OSR** 換取極高的長跑峰值效能。
- **Go** 用精簡設計換極快編譯，靠逃逸分析、內聯與 **PGO** 榨出效能，`CGO_ENABLED=0` 一行就能出跨平台靜態執行檔。
- **WebAssembly** 是低階可攜式沙盒指令集，靠**線性記憶體 + WASI 零預設權限**實現亞毫秒冷啟動與強安全邊界，補齊 VM 與容器之外的最後一塊拼圖。

下一堂（第 83 堂）講 **CDN 與邊緣運算：Anycast、快取、Cloudflare Workers V8 isolate**——剛好接上今天講的 Wasm 與輕量隔離，看看你的程式碼被部署到全球幾百個邊緣節點時，流量怎麼進來、程式怎麼在幾毫秒內跑完！

---

## 小測驗

1. 你在 Apple Silicon Mac（ARM64）上開發一個 Go API，用 `go build -o myapi .`（沒有加其他環境變數）或在 Ubuntu CI 上編譯後，直接 `COPY` 進 `FROM alpine:3.20` 的 Docker 映像。部署到 x86-64 的雲端主機後，可能分別遇到哪兩種錯誤？請用「目標架構」與「動態連結（CGO / glibc vs musl）」解釋，並寫出正確的編譯指令。

2. 團隊有一個 ASP.NET Core 9 的訂單 API，跑在 Kubernetes 上，平常每個 Pod 會持續跑好幾天、QPS 很高，內部重度使用 EF Core 與動態反射；另外還有一個每天只被觸發幾十次、需要毫秒級冷啟動的 AWS Lambda 函式。(a) 這兩個場景分別適合 **CoreCLR（Tiered JIT + Dynamic PGO）** 還是 **Native AOT**？為什麼？(b) 針對 Kubernetes 上那支 API，新 Pod 剛啟動時第一批請求延遲特別高，從 JIT 運作原理解釋原因，並給出一個改善做法。

3. 你的公司做了一個 SaaS 平台，想讓付費客戶自己上傳一段「價格計算外掛」在你們的後端每次結帳時執行（每次執行只需 1～2 毫秒）。同事提出兩個方案：方案 A 是每次結帳開一個 Docker 容器跑客戶程式碼；方案 B 是要求客戶編譯成 **WebAssembly（WASI）** 模組，由你們的後端載入執行。從「冷啟動延遲」與「安全預設模型（權限邊界）」兩個角度，說明為什麼方案 B 更適合這個場景。

<details><summary>參考答案</summary>

1. **(1) Mac ARM64 編譯丟到 x86-64 雲端**：`go build` 預設產出本機架構（`darwin/arm64`）的執行檔，放到 Linux x86-64 容器裡核心認不得 ELF/架構，會報 **`exec format error`**。**(2) Ubuntu（glibc）編譯丟進 Alpine（musl）**：若 `CGO_ENABLED=1`（預設在有 C 編譯器時開啟，例如用了 `net` 或 SQLite 等 CGO），執行檔會動態連結 `/lib64/ld-linux-x86-64.so.2` 與 glibc；Alpine 用的是 musl，沒有那個動態載入器，執行時會報令人困惑的 **`no such file or directory`**。**正確指令**：`CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -o myapi .`（若必須使用 CGO，則改在目標架構的同一套 libc 基底映像裡用 multi-stage build 編譯，例如都用 Debian/Ubuntu 或都用 Alpine）。

2. **(a)** 長跑高 QPS、重度依賴 EF Core 與反射的訂單 API 適合 **CoreCLR（Tiered JIT + Dynamic PGO）**：冷啟動分攤到好幾天可忽略，完整支援反射與 EF Core，而且預熱後 Tier 1 + Dynamic PGO 能針對實際型別做去虛擬化與 SIMD，峰值吞吐極高。每天只跑幾十次、重視冷啟動的 AWS Lambda 適合 **Native AOT**（搭配 `System.Text.Json` Source Generator）：沒有 JIT 啟動開銷、毫秒級響應、記憶體小省費。**(b)** 原因：新 Pod 剛啟動時，熱點函式還沒經過 JIT 編譯，第一批真實請求必須同步等待 **Tier 0 Quick JIT** 把 IL 翻成機器碼（且還沒升級到最佳化的 Tier 1），導致初期延遲飆高。改善做法：開 **ReadyToRun（R2R）** 預先編好常見路徑機器碼，並在 Kubernetes 的 **`readinessProbe`**（或啟動預熱腳本）先對關鍵 endpoint 打幾次預熱請求，讓 JIT 完成編譯後再把 Pod 加入 Service 導流。

3. **(1) 冷啟動延遲**：結帳邏輯本身只要 1～2 ms，每次開 Docker 容器建立 namespace/cgroup/overlayfs 光啟動就要數十到數百 ms，完全無法接受（就算常駐容器，幾千個客戶也吃不消記憶體）；Wasm 模組體積小、單趟驗證、可直接載入同程序沙盒，**亞毫秒～幾毫秒**就能啟動並執行完畢，記憶體開銷僅 KB 級。**(2) 安全預設模型**：Docker 容器共用主機 Linux 核心，預設看得到大量 syscall，安全得靠「黑名單」層層加鎖；Wasm 則是**線性記憶體隔離**（碰不到宿主或其他客戶的記憶體）加上 **WASI 能力模型（預設零權限）**——只要宿主不給它檔案、網路、時鐘的 capability，它就是純粹的數學運算函式，外掛當掉也不會影響宿主程序，極適合跑多租戶短命外掛。

</details>
