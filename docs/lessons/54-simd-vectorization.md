# 第 54 堂：SIMD 與向量化

> 位置：**第五部分：平行運算**。前幾堂的平行是「多條執行緒、多個核心」；這堂往下鑽到**單一核心內部**：一條指令同時處理 8 個、16 個數字。它是 CPU 上最便宜的平行，也是下一堂 GPU 的前身。會用到第 10 堂（cache line）和第 32 堂（查詢執行）的概念。

## 0. 先公布第 53 堂測驗答案

1. **ABA 加 use-after-free**。堆疊 A → B → C。T1 讀到 old = A、old->next = B，還沒 CAS 就被搶佔。T2 pop A、T3 pop B，兩個都 free；接著有人 push 新節點，malloc 剛好重用了 A 的位址，堆疊變成 A' → C。T1 醒來，CAS 比較 head == A 成功，把 head 設成**已經被釋放的 B**，堆疊壞掉。另外 T1 讀 old->next 時，A 可能早已被 free，本身就是讀已釋放的記憶體。修法：(1) **帶版本號的指標**：把 (指標, 計數器) 用雙字 CAS（x86 的 CMPXCHG16B）一起比較；(2) **Hazard pointers** 或 **epoch-based reclamation / RCU**：確定沒有執行緒還在看這個節點才 free。Go 有 GC，只要 T1 還持有 A 的參照，A 就不會被回收、位址也不會被重用，所以不會 ABA。但如果用 **sync.Pool 或自製物件池重用節點**，同一個節點物件會被重新 push，ABA 就回來了。
2. (a) **Blocking**：持鎖的 goroutine 被暫停，其他人都得等。(b) **Lock-free**：某人 CAS 失敗，一定是別人成功了，整體總在前進；但個別 goroutine 理論上可能一直失敗，所以不是 wait-free。(c) **Wait-free**：x86 上就是一條 LOCK XADD，每條執行緒都在有限步內完成、不用重試（ARM 上若編成 LL/SC 迴圈，嚴格來說是 lock-free）。(d) **Blocking**：雖然只用了 CAS，但它本質上是一把鎖；持鎖者被搶佔時，其他人原地空轉，系統沒有前進。
3. 原子操作要求 CPU 取得那條 **cache line 的獨佔權**（MESI 的 Modified/Exclusive）。64 個核心輪流搶同一條 cache line，資料在核心之間來回搬（cache line ping-pong），每次 Add 可能要上百個 cycle，而且全部被序列化，等於一把隱形的全域鎖。改善：**分片計數器**，每個 CPU（或隨機挑一格）一個計數器，每格用 padding 撐滿 64 位元組避免 false sharing；寫入只碰自己那格，幾乎沒有競爭。代價：**讀總數時要把所有分片加總**（O(分片數)），而且讀到的是近似的瞬間值，不是和所有寫入嚴格同步的線性一致值；監控指標通常完全可以接受。另一種做法是每個 goroutine 本地累計，定期批次加到全域計數器。

## 1. 一條指令，多筆資料

Flynn 把計算機分成幾類，其中三種你已經很熟：

- **SISD**（Single Instruction, Single Data）：傳統的一條指令處理一個數字。
- **MIMD**（Multiple Instruction, Multiple Data）：多核心，每個核心跑自己的程式（第 49–53 堂都在這層）。
- **SIMD**（Single Instruction, Multiple Data）：**一條指令同時對一整排資料做同一件事**。

做法是給 CPU 加上很寬的**向量暫存器**，把好幾個數字並排放進去，一條指令一起算：

| 指令集 | 暫存器寬度 | 一次可處理的 float32 | 常見在哪 |
|---|---|---|---|
| SSE（x86） | 128 bit（XMM） | 4 個 | 所有 x86-64 都有 |
| AVX / AVX2 | 256 bit（YMM） | 8 個 | 2013 年後大部分 Intel/AMD |
| AVX-512 | 512 bit（ZMM） | 16 個 | 伺服器級 Intel、AMD Zen 4 之後 |
| NEON（ARM） | 128 bit | 4 個 | Apple M 系列、手機、AWS Graviton |
| SVE/SVE2（ARM） | 128–2048 bit，可變 | 依硬體 | Graviton 3/4 等 |

每一格叫一個 **lane**。8 個 lane 不是 8 條執行緒：它們**共用同一條指令、同一個程式計數器**，只是資料不同。

```mermaid
flowchart LR
  subgraph 純量["純量：8 條指令"]
    s1["a0+b0"] --> s2["a1+b1"] --> s3["..."] --> s4["a7+b7"]
  end
  subgraph 向量["SIMD：1 條 vaddps"]
    v["[a0..a7] + [b0..b7] → [c0..c7]"]
  end
```

## 2. 一個例子：兩個陣列相加

```c
void add(float *restrict c, const float *restrict a,
         const float *restrict b, int n) {
    for (int i = 0; i < n; i++)
        c[i] = a[i] + b[i];
}
```

用 gcc -O3 -mavx2 編譯，主迴圈大概會變成這樣（簡化）：

```asm
.loop:
    vmovups ymm0, [a + i*4]       ; 一次載入 8 個 float
    vaddps  ymm0, ymm0, [b + i*4] ; 8 個加法，一條指令
    vmovups [c + i*4], ymm0       ; 一次存回 8 個
    add     i, 8
    cmp     i, n_rounded
    jl      .loop
    ; 剩下不滿 8 個的「尾巴」用純量迴圈處理
```

這叫 **自動向量化（auto-vectorization）**：你寫的是普通迴圈，編譯器替你換成向量指令。理論上最多快 8 倍，實際要看資料是不是已經在 cache 裡（見第 6 節）。

這裡的 restrict 很重要：它告訴編譯器 c 不會和 a、b 重疊。如果可能重疊，寫 c[i] 可能改到 a[i+1]，編譯器就不敢一次讀 8 個（或要多加執行期檢查）。

## 3. 什麼會讓向量化失敗？

編譯器只在**確定結果和逐一執行一樣**時才敢向量化。常見的阻礙：

1. **迴圈攜帶相依**：a[i] = a[i-1] * 2，每一步都要等上一步的結果，8 個 lane 無法同時算。
2. **指標別名**：如上，不確定兩個陣列會不會重疊。
3. **分支**：if 在不同 lane 可能走不同方向。編譯器的解法是**兩邊都算，再用遮罩（mask）挑結果**，例如 s += a[i] > 0 ? a[i] : 0 會變成「比較 → 產生遮罩 → AND → 相加」。分支太複雜就放棄。
4. **浮點加總**：浮點數加法**沒有結合律**，(a+b)+c 不一定等於 a+(b+c)。向量化加總會改變相加順序，所以 gcc/clang 預設**不會**向量化 float 的累加，除非你加 -ffast-math（或 -fassociative-math）同意結果可以有微小差異。整數加總就沒有這個問題。
5. **不連續的記憶體**：跳著讀（stride）或透過指標串列讀，向量載入指令拿不到整排資料。
6. **迴圈裡呼叫函式**：編譯器看不進去，只好保守。

想知道編譯器做了什麼：gcc 用 -fopt-info-vec-missed，clang 用 -Rpass-missed=loop-vectorize，或直接把程式貼到 Compiler Explorer（godbolt.org）看組合語言。

## 4. 資料佈局：AoS vs SoA

SIMD 最在意的其實不是指令，而是**資料怎麼擺**。

```csharp
// AoS：Array of Structs（物件導向的直覺寫法）
struct Order { long Id; double Price; int Qty; int Status; /* ...還有很多欄位 */ }
Order[] orders;

// SoA：Struct of Arrays（每個欄位一條陣列）
double[] price; int[] qty; int[] status;
```

如果要算「所有訂單的 price × qty 總和」：

- **AoS**：每筆訂單的 price 之間夾著 Id、Status 等不需要的欄位。一條 64 位元組的 cache line 只用到一小部分，向量暫存器也沒辦法一次載入相鄰的好幾個 price，必須一個個撿（gather/shuffle）。
- **SoA**：price[] 是連續的 double，一條指令就載入一整排，cache line 每個位元組都有用。

這就是**列式資料庫**（ClickHouse、DuckDB、Parquet 檔）的核心理由：分析查詢只讀少數欄位，按欄存就能整排丟進 SIMD。第 32 堂講的火山模型一次處理一列；現代分析引擎改成**向量化執行**，運算子之間一次傳一批（例如 1024 或 2048 個值），每個運算子在這批值上跑緊湊的 SIMD 迴圈。

## 5. 你的語言怎麼用 SIMD

**C#／.NET**：支援很完整，而且你常常已經在免費享用。

- string.IndexOf、Span 的 IndexOf/SequenceEqual、Base64、UTF-8 轉碼等 BCL 函式內部都已向量化。
- `System.Numerics.Vector<T>`：寬度跟著機器走（AVX2 上 float 是 8 個）。
- Vector128/Vector256/Vector512（.NET 8 起有 Vector512）和 System.Runtime.Intrinsics.X86.Avx2 等：直接對應硬體指令。
- System.Numerics.Tensors 的 TensorPrimitives：Sum、Dot、CosineSimilarity 等現成向量化運算，做 embedding 相似度很方便。

```csharp
static float Sum(ReadOnlySpan<float> data)
{
    var acc = Vector<float>.Zero;
    int i = 0, w = Vector<float>.Count;             // AVX2 機器上是 8
    for (; i <= data.Length - w; i += w)
        acc += new Vector<float>(data.Slice(i, w)); // 8 個 lane 各自累加
    float sum = Vector.Sum(acc);                    // 最後水平加總 8 個 lane
    for (; i < data.Length; i++) sum += data[i];    // 處理尾巴
    return sum;
}
```

注意這段等於是**你自己選擇**改變加總順序（第 3 節第 4 點），結果可能和純量迴圈差在最後幾位小數。

**Go**：官方編譯器（gc）幾乎**不做自動向量化**，這是 Go 為了編譯速度做的取捨。標準庫的熱點（bytes.IndexByte、crypto、hash/crc32 等）是用手寫組合語言加上執行期 CPU 偵測做的。所以：

- 呼叫標準庫的 bytes、strings 函式，就自動拿到 SIMD 好處；自己寫的 for 迴圈通常就是純量。
- 需要高效能時，常見做法是用標準庫、找有組合語言實作的套件，或用 avo 這類工具產生 Go 組合語言。較新的 Go 版本也開始提供實驗性的 SIMD 套件（需要開 GOEXPERIMENT），值得留意但還不適合直接用在正式環境。

## 6. 實戰中的 SIMD 與陷阱

**到處都在用**：

- **simdjson**：用 SIMD 一次掃 32 或 64 個位元組，找出引號、括號的位置，JSON 解析速度可以到每秒數 GB。
- **FFmpeg、影像處理**：一個像素的 RGBA 剛好是 4 個 byte，天生適合 SIMD；你做影片時的轉碼和濾鏡大量使用。
- **CPU 上的 AI 推論**：llama.cpp 這類專案在沒有 GPU 時，靠 AVX2/AVX-512/NEON 做矩陣乘法和量化運算。
- **glibc 的 memcpy、strlen、memchr**：每支程式都在用。

**陷阱**：

1. **記憶體頻寬才是天花板**：如果資料不在 cache，CPU 算得再快也得等 RAM（memory-bound）。陣列相加這種「每讀一個數字只做一次加法」的運算，超出 cache 之後 SIMD 的加速就會明顯縮小。算術密度高的工作（矩陣乘法、影像卷積）才吃得到完整好處。
2. **降頻**：部分舊款 Intel 伺服器 CPU 在大量執行 AVX-512 時會降低時脈，可能拖慢同核心上其他程式。新一代處理器這個問題小很多，但要以實測為準。
3. **指令集跟著機器走**：用 -march=native 編譯的程式，搬到沒有那些指令的 CPU 上就會因 Illegal instruction（SIGILL）當掉。在雲端和 Docker 很常見：開發機和正式機型號不同，或從 x86 換到 ARM（Graviton）。解法是**執行期偵測再分派**（.NET 的 Avx2.IsSupported、gcc 的 __builtin_cpu_supports、Go 標準庫內部的 CPU 偵測），或編譯時鎖定一個保守的基準（例如 x86-64-v2/v3）。

## 7. 平行的三個層次

| 層次 | 怎麼平行 | 誰負責 |
|---|---|---|
| 指令層級（ILP） | 一個核心同時執行多條不相依的指令（超純量、亂序執行） | CPU 硬體自動 |
| **資料層級（DLP）** | **一條指令處理多筆資料（SIMD）** | **編譯器或你** |
| 執行緒層級（TLP） | 多個核心各跑一條執行緒 | OS 排程器、執行緒池、goroutine |

三者可以相乘：一台 64 核心、支援 AVX-512 的伺服器，每個時脈週期能做的 float 運算大約是 64 × 16 × 每核心的向量單元數。下一堂的 GPU 把 SIMD 推到極端：數千個 lane，用 **SIMT**（單一指令、多執行緒）模型讓你以為在寫一條條執行緒。

## 8. 連結你的工作

- **ERP 報表**：大批訂單加總、過濾時，在 C# 裡用 `Span<T>` 加 BCL 或 TensorPrimitives，通常比 LINQ 的 Sum/Where 快很多（LINQ 有委派呼叫和列舉器開銷，也比較難向量化）。真正的大表交給列式的分析資料庫，讓它的向量化引擎去跑。
- **AI 文件擷取**：比對 embedding 的餘弦相似度，用 TensorPrimitives.CosineSimilarity，一行就有 SIMD。
- **Docker 部署**：多架構 image（docker buildx --platform linux/amd64,linux/arm64）不要在 Dockerfile 裡寫 -march=native；在 CI 上建置，部署到不同的雲端機型才不會遇到 SIGILL。

## 9. 一句話總結

**SIMD 用很寬的向量暫存器，讓一條指令同時處理一整排資料；編譯器能自動向量化簡單、連續、沒有相依的迴圈，但真正決定效能的是資料佈局（SoA、列式儲存）和記憶體頻寬；部署時要注意指令集跟著 CPU 走。**

下一堂：**GPU 與 CUDA 基礎**，看數千個 lane 怎麼一起跑。

## 10. 小測驗

1. 下列迴圈（陣列都很大、互不重疊），哪些 gcc -O3 -mavx2 能自動向量化？不能的說明原因與可能的改法。
   (a) c[i] = a[i] * b[i];（float）
   (b) a[i] = a[i-1] * 2 + b[i];（float）
   (c) if (a[i] > 0) s += a[i];（int）
   (d) s += a[i];（float，沒有加 -ffast-math）
2. 你的 ERP 有 1,000 萬筆訂單，每筆是一個有 12 個欄位的 struct（AoS）。要算 sum(price × qty)。為什麼改成 SoA（price[]、qty[] 各一條陣列）會快很多？請從 cache line 和 SIMD 兩個角度說明，並舉出一個用了同樣原理的資料庫或檔案格式。
3. 同事的 Dockerfile 用 gcc -O3 -march=native 編譯一個 C 寫的影像處理模組。在他的開發機（支援 AVX-512）上跑得很好，部署到雲端另一種 x86 機型後，容器一啟動就因 Illegal instruction 當掉。原因是什麼？請提出兩種修法，並說明各自的取捨。

<details><summary>參考答案</summary>

1. (a) **可以**：每個 i 互相獨立、記憶體連續，是教科書例子，主迴圈一次算 8 個。(b) **不行**：迴圈攜帶相依，a[i] 要等 a[i-1] 算完，8 個 lane 無法同時進行。這種一階遞迴只能換演算法（例如平行前綴掃描 prefix scan），通常不值得硬做。(c) **可以**：編譯器把 if 轉成「比較產生遮罩 → 和 a[i] 做 AND（不符合的 lane 變 0）→ 向量累加」，最後再把 8 個 lane 水平加總。整數加法有結合律，改變順序不影響結果。(d) **預設不行**：浮點加法沒有結合律，向量化會改變相加順序、可能改變結果，所以編譯器不敢。改法：加 -ffast-math 或 -fassociative-math 同意重排；或自己用多個累加器／intrinsics 明確寫出向量加總（像 C# 的 `Vector<float>` 範例），接受最後幾位小數的差異。

2. **Cache line**：AoS 每筆 struct 有 12 個欄位，大約佔滿一條 64 位元組的 cache line；讀 price 和 qty 時整條都被搬進來，但只用到十幾個位元組，大部分記憶體頻寬浪費在不需要的欄位上。SoA 的 price[] 和 qty[] 是連續的，每條 cache line 的每個位元組都有用，硬體預取（prefetch）也很容易預測。**SIMD**：SoA 一條向量載入指令就拿到 4 個（AVX2 的 double）或更多相鄰的 price，乘法和累加都能整排做；AoS 的 price 散在不同 struct 裡，要用 gather 或一個個撿，往往讓向量化不划算。同樣原理：**列式資料庫**（ClickHouse、DuckDB、Redshift、BigQuery）和 **Parquet / ORC** 檔案格式，按欄存放，分析查詢只讀需要的欄位，再用向量化執行引擎處理。

3. **原因**：-march=native 讓 gcc 針對**編譯當下那台機器**的 CPU 產生指令，包括 AVX-512。docker build 在開發機上跑，所以 image 裡的二進位檔含有 AVX-512 指令；雲端那台 CPU 不支援，第一次執行到就觸發 SIGILL。容器不會隔離 CPU 指令集，它和主機共用同一顆 CPU（第 12 堂）。**修法 1：鎖定保守的基準**，例如 -march=x86-64-v2 或 x86-64-v3（v3 大致包含 AVX2）。簡單、穩定，但在高階機器上用不到 AVX-512 的額外效能。**修法 2：執行期偵測再分派**：同一個二進位檔裡編好多個版本（gcc 的 target_clones／function multiversioning，或自己用 `__builtin_cpu_supports("avx512f")` 判斷），啟動時挑最好的版本。每台機器都拿到最佳效能，但程式碼和測試更複雜、二進位檔變大。如果還要跑在 ARM 的 Graviton 上，另外需要 docker buildx 做多架構 image，並提供 NEON 版本或可攜的純量版本。固定部署機型也能暫時避開，但只是迴避問題。

</details>
