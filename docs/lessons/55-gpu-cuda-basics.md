# 第 55 堂：GPU 與 CUDA 基礎

> 位置：**第五部分：平行運算**。上一堂的 SIMD 讓一個 CPU 核心一次算 8 到 16 個數字；這堂把同樣的想法推到極端：一張 GPU 上有上萬個簡單的運算單元，同時跑幾萬條執行緒。現在的 AI 訓練和推論，背後幾乎都是它。會用到第 10 堂（cache）、第 49 堂（Amdahl 定律）和第 54 堂（SIMD、SoA）的概念。

## 0. 先公布第 54 堂測驗答案

1. (a) **可以**：每個 i 互相獨立、記憶體連續，是教科書例子，主迴圈一次算 8 個。(b) **不行**：迴圈攜帶相依，a[i] 要等 a[i-1] 算完，8 個 lane 沒辦法同時算。這種一階遞迴只能換演算法（例如平行前綴掃描 prefix scan），通常不值得硬做。(c) **可以**：編譯器把 if 轉成「比較產生遮罩 → 和 a[i] 做 AND（不符合的 lane 變 0）→ 向量累加」，最後把 8 個 lane 水平加總。整數加法有結合律，換順序不影響結果。(d) **預設不行**：浮點加法沒有結合律，向量化會改變相加順序、可能改變結果，所以編譯器不敢做。改法：加 -ffast-math 或 -fassociative-math 允許重排；或自己用多個累加器或 intrinsics 明確寫出向量加總（像上一堂 C# 的 `Vector<float>` 範例），接受最後幾位小數的差異。
2. **Cache line**：AoS 每筆 struct 有 12 個欄位，大約佔滿一條 64 位元組的 cache line；讀 price 和 qty 時整條都被搬進來，卻只用到十幾個位元組，大部分記憶體頻寬浪費在不需要的欄位上。SoA 的 price[] 和 qty[] 是連續的，cache line 裡每個位元組都有用，硬體預取也很好預測。**SIMD**：SoA 一條向量載入指令就拿到 4 個（AVX2 的 double）或更多相鄰的 price，乘法和累加都能整排做；AoS 的 price 散在不同 struct 裡，要用 gather 或一個個撿，常常讓向量化不划算。同樣原理：**列式資料庫**（ClickHouse、DuckDB、Redshift、BigQuery）和 **Parquet / ORC** 檔案格式，按欄存放，分析查詢只讀需要的欄位，再交給向量化執行引擎。
3. **原因**：-march=native 讓 gcc 針對**編譯當下那台機器**的 CPU 產生指令，包括 AVX-512。docker build 在開發機上跑，image 裡的二進位檔就含有 AVX-512 指令；雲端那台 CPU 不支援，一執行到就觸發 SIGILL。容器不隔離 CPU 指令集，它和主機共用同一顆 CPU（第 12 堂）。**修法 1：鎖定保守的基準**，例如 -march=x86-64-v2 或 x86-64-v3（v3 大致包含 AVX2）。簡單穩定，但高階機器上用不到 AVX-512 的額外效能。**修法 2：執行期偵測再分派**：同一個二進位檔編好多個版本（gcc 的 target_clones／function multiversioning，或自己用 `__builtin_cpu_supports` 判斷），啟動時挑最好的。每台機器都拿到最佳效能，但程式碼和測試更複雜、檔案變大。如果還要跑在 ARM 的 Graviton 上，另外要用 docker buildx 做多架構 image，並提供 NEON 版本或可攜的純量版本。

## 1. CPU 和 GPU：兩種完全不同的設計哲學

把 CPU 想成**幾位資深工程師**，GPU 想成**一整個體育館的工讀生**。

| | CPU | GPU |
|---|---|---|
| 目標 | **低延遲**：讓一條執行緒越快跑完越好 | **高吞吐量**：讓一大批工作總共越快做完越好 |
| 核心 | 少（8–128 個），每個很強 | 多（上萬個），每個很簡單 |
| 晶片面積花在 | 大 cache、分支預測、亂序執行 | 大量 ALU（算術單元） |
| 遇到記憶體慢怎麼辦 | 靠大 cache 和預取**避免**等待 | 切換到另一批執行緒**藏住**等待 |
| 擅長 | 邏輯複雜、分支多、序列化的工作 | 同一種運算套在大量資料上 |

關鍵在最後一行之前那行：**延遲隱藏（latency hiding）**。從 GPU 的顯示記憶體讀一個數字要幾百個時脈週期。CPU 的做法是用大 cache 讓你不用去讀；GPU 的做法是：「這批執行緒在等資料？那換下一批來算。」只要手上同時有夠多執行緒，運算單元就永遠有事做。這也是為什麼 GPU 程式**要開幾萬條執行緒才划算**，開 100 條反而浪費。

## 2. 硬體長什麼樣子

以 NVIDIA 為例：

- 一張 GPU 由很多個 **SM（Streaming Multiprocessor）** 組成，資料中心級的卡有上百個。
- 每個 SM 裡有：一群 **CUDA core**（做整數和浮點運算）、**Tensor Core**（專門做小矩陣乘加，AI 用）、**warp 排程器**、一大塊**暫存器檔案**，以及一塊可程式控制的 **shared memory**（和 L1 cache 共用同一塊 SRAM）。
- 所有 SM 共用一個 **L2 cache**，再往外是 **global memory**：顯示卡上的 GDDR 或 HBM，容量幾十 GB，頻寬每秒可達數 TB，比一般伺服器的 DRAM 高很多。
- GPU 和 CPU 之間通常隔著 **PCIe** 匯流排，PCIe 4.0 x16 單向大約每秒 30 GB 左右，**比 GPU 自己的記憶體頻寬慢了好幾十倍**。記住這點，第 6 節會用到。

## 3. CUDA 程式模型：kernel、thread、block、grid

CUDA 是 NVIDIA 的 C/C++ 擴充。你寫一個叫 **kernel** 的函式，描述「**一條執行緒**要做什麼」，然後一口氣啟動幾百萬條執行緒去跑它。

執行緒分成三層：

- **Thread**：最小單位，每條有自己的編號。
- **Block**：一組執行緒（常見 128–1024 條），**保證在同一個 SM 上跑**，可以共用 shared memory、用 `__syncthreads()` 互相等待。
- **Grid**：一次 kernel 啟動的所有 block。block 之間不能互相等待，GPU 可以用任何順序、在任何 SM 上執行它們，所以同一份程式在 SM 多的卡上自動跑得更快。

### 範例：兩個陣列相加

```cuda
// kernel：每條執行緒負責一個元素
__global__ void vecAdd(const float* a, const float* b, float* c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;   // 算出自己負責第幾個
    if (i < n) c[i] = a[i] + b[i];                  // 邊界檢查：最後一個 block 可能多出來
}

int main() {
    int n = 1 << 24;                       // 約 1,600 萬個 float
    size_t bytes = n * sizeof(float);
    float *a, *b, *c;                       // 裝置（GPU）上的指標
    cudaMalloc(&a, bytes); cudaMalloc(&b, bytes); cudaMalloc(&c, bytes);

    cudaMemcpy(a, hostA, bytes, cudaMemcpyHostToDevice);   // CPU → GPU（走 PCIe）
    cudaMemcpy(b, hostB, bytes, cudaMemcpyHostToDevice);

    int threads = 256;
    int blocks = (n + threads - 1) / threads;   // 無條件進位
    vecAdd<<<blocks, threads>>>(a, b, c, n);    // 啟動 65,536 個 block × 256 條執行緒

    cudaMemcpy(hostC, c, bytes, cudaMemcpyDeviceToHost);   // GPU → CPU，也會等 kernel 跑完
    cudaFree(a); cudaFree(b); cudaFree(c);
}
```

注意幾件事：

- **沒有 for 迴圈**。CPU 版是「一條執行緒跑 n 次」；GPU 版是「n 條執行緒各跑一次」。迴圈被「攤平」成執行緒編號。
- `__global__` 表示這個函式在 GPU 上執行、由 CPU 呼叫。
- 角括號裡的兩個數字就是 grid 和 block 的大小。
- 程式分成 **host（CPU）** 和 **device（GPU）** 兩邊，各有各的記憶體，資料要明確搬來搬去（也可以用 cudaMallocManaged 讓系統自動搬，方便但不一定快）。

## 4. SIMT 與 warp：其實還是 SIMD

你寫的是一條條獨立的執行緒，但硬體實際上把 **32 條執行緒綁成一個 warp**，同一個時間點**執行同一條指令**，只是各自處理不同的資料。NVIDIA 叫它 **SIMT（Single Instruction, Multiple Threads）**。它就是上一堂的 SIMD，只是 lane 被包裝成「執行緒」，讓你不用手寫向量指令。

```mermaid
flowchart TB
    G["Grid（一次 kernel 啟動）"] --> B0["Block 0"]
    G --> B1["Block 1"]
    G --> BN["Block ...（數萬個）"]
    B0 --> W0["Warp 0：執行緒 0–31"]
    B0 --> W1["Warp 1：執行緒 32–63"]
    B0 --> WK["...（256 條執行緒 = 8 個 warp）"]
    subgraph SM["一個 SM"]
        S["warp 排程器：哪個 warp 的資料到了，就讓它執行下一條指令"]
    end
    B0 -. 整個 block 分配到一個 SM .-> SM
    B1 -. 可能在另一個 SM .-> SM
```

**分支發散（branch divergence）**是 SIMT 最大的陷阱：

```cuda
if (threadIdx.x % 2 == 0) doA(); else doB();
```

同一個 warp 裡一半走 A、一半走 B。硬體無法同時執行兩條不同指令，只好**先讓走 A 的執行、走 B 的閒著，再反過來**。兩段的時間加起來，等於效率砍半。這和上一堂 SIMD 的「遮罩」是同一回事。規則很簡單：**同一個 warp 內的 32 條執行緒，最好走同一條路**。分支以 warp 為單位一致（例如依 blockIdx 判斷）就沒有這個問題。

## 5. 記憶體階層與合併存取

GPU 的運算單元太多，**真正的瓶頸幾乎都在記憶體**。

| 層級 | 誰能看到 | 大概速度 |
|---|---|---|
| 暫存器 | 單一執行緒 | 最快 |
| Shared memory | 同一個 block | 很快，晶片內 SRAM |
| L2 cache | 全部 SM | 中等 |
| Global memory（HBM/GDDR） | 全部執行緒，CPU 也能透過 cudaMemcpy 存取 | 慢，幾百個週期 |

兩個最重要的優化：

1. **合併存取（coalesced access）**：一個 warp 的 32 條執行緒如果讀**連續的 32 個 float**（128 位元組），硬體合併成少數幾次記憶體交易；如果各讀各的、位址散落，就要分成很多次，頻寬大打折扣。這正是上一堂 **SoA 勝過 AoS** 的道理，在 GPU 上效果更誇張。
2. **用 shared memory 做 tiling**：矩陣乘法裡同一塊資料會被重複讀很多次。先讓整個 block 合作把一小塊（tile）從 global memory 搬進 shared memory，`__syncthreads()` 等大家搬完，再從 shared memory 反覆讀。這和第 27 堂的 buffer pool、第 10 堂的 cache 是同一個思路：**把常用的資料搬到近一點的地方**。

**Occupancy（佔用率）**：每個 SM 的暫存器和 shared memory 是固定的。如果每條執行緒用太多暫存器，SM 上能同時放的 warp 就變少，能拿來「切換以藏住延遲」的 warp 也跟著變少。這是 GPU 調校時常見的取捨。

## 6. 別忘了 PCIe：Amdahl 定律又來了

GPU 再快，資料也得先從 CPU 記憶體經過 PCIe 搬過去。對陣列相加這種「每讀 8 個位元組只做 1 次加法」的工作，**搬資料的時間遠大於計算時間**，整體甚至可能比 CPU 慢。這就是第 49 堂的 Amdahl 定律：你只加速了計算那一段，搬運那段沒變快。

GPU 划算的條件：

- **算術密度高**：每搬一個位元組進來，要做很多次運算。矩陣乘法是 n² 的資料、n³ 的運算，n 越大越划算。
- **資料留在 GPU 上**：連續好幾個 kernel 都在 GPU 上處理，最後才把結果搬回來。PyTorch 的 tensor 放在 cuda 上就是這個意思，訓練時模型權重整個留在顯示記憶體裡。
- **用 stream 重疊搬運與計算**：資料切塊，第 k 塊在計算時，第 k+1 塊同時在搬，像管線一樣。

## 7. 為什麼 AI 全靠 GPU

神經網路的核心是**巨大的矩陣乘法**：完全資料平行、算術密度高、分支很少，剛好命中 GPU 的所有強項。**Tensor Core** 再把「4×4 小矩陣乘加」做成單一硬體操作，並支援 FP16、BF16、FP8 等低精度格式，吞吐量比一般 CUDA core 高出一大截。

實務上你幾乎不會自己寫 kernel，而是用一層層的函式庫：

- **cuBLAS**（線性代數）、**cuDNN**（深度學習運算子）、**NCCL**（多張 GPU 之間的通訊）。
- 上面是 **PyTorch / TensorFlow / JAX**，再往上是 **vLLM、TensorRT-LLM** 這類推論引擎。
- 非 NVIDIA 的生態：AMD 的 **ROCm / HIP**（語法和 CUDA 很像），Apple 的 **Metal** 和 **MLX**。你的 MacBook 用 Apple Silicon，CPU 和 GPU 共用同一塊**統一記憶體**，不用經過 PCIe 搬資料，所以在 Mac 上跑本機模型時第 6 節的搬運成本小很多。

## 8. 連結你的工作

- **Docker 跑 GPU**：容器本身看不到 GPU，要在主機裝 NVIDIA 驅動和 **NVIDIA Container Toolkit**，再用 `docker run --gpus all ...`。驅動在主機上、CUDA 函式庫在 image 裡，兩者的版本要相容。這和上一堂的 SIGILL 是同一個教訓：**容器不隔離硬體**。
- **Kubernetes**：裝 NVIDIA device plugin 後，Pod 用 `resources.limits: nvidia.com/gpu: 1` 申請整張卡；預設一張卡不能被多個 Pod 切著用（要靠 MIG 或 time-slicing）。
- **雲端成本**：GPU 機器很貴，閒著也照算錢。你在正式環境呼叫 Gemini、OpenAI API 做文件擷取，等於把 GPU 的採購、排程、利用率問題外包給別人；自己架模型時，**批次處理（batching）**是讓利用率上去的關鍵，代價是單一請求的延遲變長。這正是第 1 節「延遲 vs 吞吐量」的取捨。
- **C# 與 Go**：.NET 可以用 **ONNX Runtime**（CUDA Execution Provider）或 **ILGPU** 這類函式庫；Go 幾乎沒有原生 GPU 生態，常見做法是用 cgo 呼叫 C 函式庫，或把模型包成獨立的推論服務，透過 gRPC/HTTP 呼叫（第 22 堂）。
- **ERP 報表**：一般的訂單加總、篩選用不到 GPU，CPU 的 SIMD 加上列式資料庫通常就夠了，搬運成本會吃掉 GPU 的好處。

## 9. 一句話總結

**GPU 用上萬個簡單核心、以 32 條執行緒為一組（warp）執行同一條指令，靠大量執行緒輪替來藏住記憶體延遲；寫 CUDA 時要讓同一個 warp 走同一條路、連續存取記憶體、讓資料留在 GPU 上，因為瓶頸通常是記憶體和 PCIe，不是運算。**

下一堂：**MapReduce**，從一台機器的平行跳到上千台機器的平行。

## 10. 小測驗

1. 下面兩個 kernel，每個 block 都是 256 條執行緒，doA() 和 doB() 的執行時間差不多。哪一個會因為分支發散而明顯變慢？為什麼另一個不會？
   (a) `if (threadIdx.x % 2 == 0) doA(); else doB();`
   (b) `if (blockIdx.x % 2 == 0) doA(); else doB();`
2. 同事把「1 億個 float 的兩個陣列相加」改成 CUDA，連同把資料從 CPU 搬到 GPU、再把結果搬回來一起計時，發現比原本的 C# 版本還慢。請說明原因（可以粗估資料量和 PCIe 頻寬），並舉出兩種讓 GPU 真正划算的情境或改法。
3. 你在一張 GPU 上自架一個文件擷取模型，透過 HTTP 一次處理一個請求。監控顯示 GPU 使用率只有 15% 左右，但尖峰時請求在排隊。你會怎麼改善吞吐量？這個改法要付出什麼代價？

<details><summary>參考答案</summary>

1. **(a) 會變慢**。分支發散以 warp（32 條執行緒）為單位。(a) 的每個 warp 裡，偶數編號走 A、奇數走 B，硬體只能先執行 A（奇數閒著）、再執行 B（偶數閒著），時間是兩段相加，效率大約砍半。**(b) 不會**：同一個 block 的所有執行緒 blockIdx.x 都一樣，所以同一個 warp 的 32 條執行緒一定走同一條路；不同 block（不同 warp）走不同路完全沒問題，它們本來就各自排程。改寫 (a) 的常見方法：讓同一個 warp 處理同一種工作，例如改成依 `(threadIdx.x / 32) % 2` 分流，或先依類型把資料分組再處理。

2. **原因：搬運成本遠大於計算**。三個陣列各 1 億 × 4 位元組 = 400 MB，總共要搬 1.2 GB（兩個進、一個出）。PCIe 4.0 x16 單向約每秒 25–30 GB，光搬運就要 40–50 毫秒左右；GPU 真正算加法可能不到 1 毫秒。CPU 版本只要從自己的 DRAM 讀寫同樣的 1.2 GB，伺服器記憶體頻寬每秒幾十 GB，加上 SIMD，往往只要幾十毫秒以內，而且沒有搬運和 kernel 啟動的額外開銷。陣列相加每讀 8 個位元組只做 1 次運算，算術密度極低，是 Amdahl 定律的典型例子：被加速的那段只佔總時間的一小部分。**讓 GPU 划算的方法**：(1) **算術密度高的工作**，例如矩陣乘法、卷積、模型推論，資料量 n² 但運算量 n³；(2) **資料留在 GPU 上**，前後好幾步運算都在 GPU 上接力做，只在最後搬回結果；(3) 用 **CUDA stream** 把資料切塊，讓搬運和計算重疊；(4) 在統一記憶體的硬體（如 Apple Silicon）上就沒有 PCIe 搬運這一段。

3. **改法：批次處理（batching）**。一次只處理一個請求時，GPU 的上萬個核心大多閒著，而且每次都要重新從記憶體讀一遍模型權重。把同一時間到達的多個請求合成一批（例如等最多 10–50 毫秒或湊滿 16 筆），一次送進模型，同樣讀一次權重就服務很多個請求，吞吐量可以提升好幾倍。LLM 推論引擎（vLLM 等）用 **continuous batching**，讓新請求隨時插入正在執行的批次。其他做法：同一張卡上開多個模型副本或多個 worker、把前處理（PDF 轉圖片、OCR）移到 CPU 平行做，讓 GPU 只做推論、用量化（INT8/FP8）降低記憶體用量以放進更大的批次。**代價**：(1) **單一請求延遲變長**：要等湊批，大批次每一步也比較久，這是延遲和吞吐量的取捨；(2) **顯示記憶體用量增加**，批次太大會 OOM；(3) 實作和監控更複雜（佇列、逾時、背壓）。如果流量本來就很低，乾脆用 Gemini 或 OpenAI 這類 API，或換更小、更便宜的 GPU 機型，可能更划算。

</details>
