# 第 102 堂：AI 模型訓練與分散式運算底層（反向傳播記憶體帳本、Data/Tensor/Pipeline Parallelism、ZeRO、All-Reduce 與 NCCL/RDMA）

> **整體架構定位**：這堂課站在 **OS 記憶體管理與 Kernel Bypass（第 4、5、69 堂）**、**GPU/CUDA 硬體平行（第 55 堂）**、**集合通訊與 HPC（第 58 堂 MPI）** 以及 **LLM 推論系統（第 66 堂）** 的交會處，回答一個現代 AI 基礎設施的核心問題：**「當一個大模型大到連單張 80GB GPU 都塞不下它的靜態權重時，我們怎麼把它拆到數十～數千張卡上，用最少的冗餘記憶體與最快的卡間通訊把它訓練出來？」**

---

## 一、為什麼「訓練」比「推論」吃記憶體十幾倍？反向傳播記憶體帳本

第 66 堂談 LLM **推論（Inference）** 時，記憶體主要花在「模型權重」和「KV Cache」。用 BF16/FP16 推論一個 **7B（70 億參數）** 模型，權重只要約 **14 GB**，一張消費級 24GB 顯卡就勉強跑得動。

但一旦變成**訓練（Training）**，尤其是使用現代最常見的 **混合精度（Mixed Precision：BF16/FP16 計算＋FP32 AdamW 優化器）**，同樣一顆 7B 模型卻連一張 **80GB 的 H100** 都塞不下！原因在於訓練必須維護一本龐大的 **靜態記憶體帳本**（假設參數量為 Ψ，這裡以十進制 1 GB = 10⁹ bytes 計）：

| 內容 | 資料型別 | 每個參數佔位 | 7B 模型大小 |
| --- | --- | --- | --- |
| **模型權重（Weights）** | BF16 / FP16 | 2 bytes | 14 GB |
| **梯度（Gradients）** | BF16 / FP16 | 2 bytes | 14 GB |
| **優化器狀態：主權重（Master Weights）** | FP32 | 4 bytes | 28 GB |
| **優化器狀態：一階動量 `m`** | FP32 | 4 bytes | 28 GB |
| **優化器狀態：二階動量 `v`** | FP32 | 4 bytes | 28 GB |
| **靜態合計（每份完整副本）** | — | **16 bytes（16Ψ）** | **112 GB** |

> **為什麼優化器一定要用 FP32？**
> 反向傳播算出的梯度更新值（`learning_rate × gradient`）往往非常小（例如 10⁻⁶），如果直接加回 BF16/FP16 權重，會因為精度不夠被直接捨去（「**更新消失**」）。所以業界標準做法是：前向/反向傳播用 BF16 加速矩陣乘法，但把「權重副本 + AdamW 的歷史動量 `m` 與變異數 `v`」保留在 FP32 裡做精準累加。
> *補充*：BF16 的指數範圍跟 FP32 一樣大，比較不容易溢出；如果用的是 FP16，還得搭配 **Dynamic Loss Scaling** 把梯度先放大再縮回，避免下溢成 0。

用 **`16Ψ`** 這個心算公式，一秒就能估出靜態門檻（還**沒算動態 Activation**！）：
- **7B 模型**：`16 × 7 = 112 GB`（單張 80GB 卡直接 OOM）
- **13B 模型**：`16 × 13 = 208 GB`
- **70B 模型**：`16 × 70 = 1,120 GB ≈ 1.12 TB`（至少要 14 張 80GB 卡才裝得下靜態狀態）

### 帳本上的另一隻巨獸：Activations（中間激活值）

反向傳播（Backpropagation）需要靠前向傳播每一層算出來的中間結果（Activations）才能用鏈式法則算梯度。這塊記憶體是**動態的**，會隨 `batch_size × seq_len × hidden_size × layers` 線性膨脹——長上下文訓練時，Activations 往往比靜態權重還大。

**經典解法：Gradient Checkpointing（梯度檢查點 / Activation Recomputation）**
- 就像資料庫不敢把整張表都留著、改用 WAL 重放一樣，這裡只保留部分關鍵層（Checkpoints）的輸出，中間層算完就丟掉。
- 反向傳播退回那一段時，再從最近的 Checkpoint **重新做一次前向計算**把 Activation 補回來。
- **代價與收益**：多花約 **33% 的額外算力**（多做一次 Forward），換取 Activation 記憶體從 **`O(L)` 降到 `O(√L)`**，**用算力換顯存**，是訓練大模型的標配。

---

## 二、一張卡塞不下怎麼辦？3D 平行策略（DP / TP / PP）

把訓練拆給多張 GPU，業界形成三個正交的切割維度，合稱 **3D Parallelism**：

1. **Data Parallelism（DP / DDP，資料平行）**
   - **怎麼切**：每張 GPU 都放一份完整的模型，吃**不同批資料（mini-batch）**。
   - **怎麼同步**：各自算完 Forward + Backward 得到梯度後，把所有卡的梯度做一次 **All-Reduce 取平均**，每張卡再用相同的平均梯度更新自己那份權重。
   - **優缺點**：實作最單純、每步只需同步一次；但**要求模型靜態帳本必須塞進單卡**，而且多卡之間有大量重複副本。

2. **Tensor Parallelism（TP，張量平行，代表：Megatron-LM）**
   - **怎麼切**：連**單一矩陣乘法**都切開！例如把一層 MLP 或 Attention 的大投影矩陣按欄（Column Parallel）或列（Row Parallel）劈成 8 份，分給 8 張 GPU 一起算。
   - **怎麼同步**：**每一層**的 Forward 和 Backward 結束後，都要立刻做一次 All-Reduce 合併部分結果，等於一個訓練步驟內要通訊幾十～上百次。
   - **硬體限制**：對延遲與頻寬極度敏感——**幾乎永遠綁在「同一台機器內」（Intra-node）有 NVLink / NVSwitch 的 GPU 之間**，絕對不要跨一般網路硬切 TP。

3. **Pipeline Parallelism（PP，管線平行）**
   - **怎麼切**：像工廠產線一樣把層數切開。例如一個 80 層模型分給 4 台機器：節點 0 負責第 1～20 層、節點 1 負責第 21～40 層……
   - **怎麼同步**：只需在「交界層」把 Activation（Forward）和 Gradient（Backward）傳給下一台機器，通訊量小得多，非常適合**跨節點（Inter-node）**。
   - **最大痛點：Pipeline Bubble（管線氣泡）**：如果只有一個大 Batch，節點 1～3 必須乾等節點 0 算完才能開工，GPU 使用率暴跌。
   - **解方**：把大 Batch 切成許多小的 **Micro-batches**，用 **GPipe** 或 **1F1B（One Forward, One Backward）** 排程讓各台機器重疊工作，壓縮氣泡並降低需要暫存的 Activations 數量。

~~~mermaid
flowchart LR
  subgraph N0["Node 0 (NVLink 機內高速互連)"]
    direction TB
    G0["GPU 0: L1-20 (TP 切片 A)"]
    G1["GPU 1: L1-20 (TP 切片 B)"]
    G0 <-->|"TP: 每層 All-Reduce"| G1
  end
  subgraph N1["Node 1 (NVLink 機內高速互連)"]
    direction TB
    G2["GPU 2: L21-40 (TP 切片 A)"]
    G3["GPU 3: L21-40 (TP 切片 B)"]
    G2 <-->|"TP: 每層 All-Reduce"| G3
  end
  subgraph N2["Node 2 (另一組 DP 副本)"]
    direction TB
    G4["GPU 4: L1-20 (TP 切片 A)"]
    G5["GPU 5: L1-20 (TP 切片 B)"]
    G4 <-->|"TP: 每層 All-Reduce"| G5
  end
  subgraph N3["Node 3 (另一組 DP 副本)"]
    direction TB
    G6["GPU 6: L21-40 (TP 切片 A)"]
    G7["GPU 7: L21-40 (TP 切片 B)"]
    G6 <-->|"TP: 每層 All-Reduce"| G7
  end

  N0 -->|"PP: 傳遞 Activation / Gradient"| N1
  N2 -->|"PP: 傳遞 Activation / Gradient"| N3
  N0 <-->|"DP: 每步 All-Reduce 同步梯度"| N2
  N1 <-->|"DP: 每步 All-Reduce 同步梯度"| N3
~~~

| 平行方式 | 切割對象 | 通訊頻率 | 頻寬／延遲要求 | 實務常見邊界 |
| --- | --- | --- | --- | --- |
| **TP（張量平行）** | 單層內的權重矩陣 | 極高（每層 2 次以上） | 極高（百 GB/s 級、微秒延遲） | **單機內（NVLink/NVSwitch）** |
| **PP（管線平行）** | 模型的連續層（Stage） | 中（僅交界處 P2P） | 中（只傳單層 Activation） | **跨節點（InfiniBand / RoCE）** |
| **DP（資料平行）** | 訓練資料（Batch） | 低（每個 step 1 次） | 中～高（同步全模型梯度） | **跨節點（搭配 ZeRO/FSDP）** |

---

## 三、ZeRO（Zero Redundancy Optimizer）與 FSDP：消滅冗餘副本

回頭看傳統 DDP：如果有 8 張 GPU 跑資料平行，每張卡都一模一樣存著「14GB 權重 + 14GB 梯度 + 84GB 優化器狀態 = 112GB」。整台 8 卡機器總共有 **896 GB** 的靜態資料，但真正「獨一無二」的資訊其實只有 **112 GB**——整整 **7/8 的顯存都被重複複本吃掉了**！

微軟提出的 **ZeRO（DeepSpeed）** 以及 PyTorch 原生對應的 **FSDP（Fully Sharded Data Parallel）**，核心想法非常直覺：**不要每張卡存全份，改用「分片（Sharding）」思維把資料平分給 N 張卡，需要時再跟鄰居借來算、算完丟掉。**

- **ZeRO-1（只切 Optimizer States）**：每張卡只保管 `1/N` 參數的 AdamW 狀態。因為更新權重本來就是獨立的，通訊量**完全不增加**，卻立刻砍掉最大塊的記憶體肥肉！
- **ZeRO-2（再切 Gradients）**：反向傳播算完某一層梯度後，用 **Reduce-Scatter** 把梯度平均結果直接歸屬給負責那片參數的卡，其他卡當場釋放該層梯度。通訊量同樣**幾乎不增加**。
- **ZeRO-3 / FSDP（連 Model Weights 都切）**：連權重也只留 `1/N`。Forward/Backward 走到某一層時，臨時用 **All-Gather** 把那一層的完整權重抓齊來算，**算完立刻釋放**。
  - **取捨**：能把靜態記憶體壓到極限 `1/N`，但因為 Forward 和 Backward 都要再抓一次權重，通訊量會從 ZeRO-2 的 `2S` 增加約 **1.5 倍（變成 `3S`）**。

看看同樣一顆 **7B 模型（112 GB 靜態狀態）** 放在 **N = 8 張 80GB GPU** 上的變化：

| 策略 | 權重 / 卡 | 梯度 / 卡 | 優化器 / 卡 | 靜態合計 / 卡 | 通訊量（相較 DDP） |
| --- | --- | --- | --- | --- | --- |
| **DDP（無分片）** | 14 GB | 14 GB | 84 GB | **112 GB（OOM!）** | 1.0x |
| **ZeRO-1** | 14 GB | 14 GB | 10.5 GB | **38.5 GB** | 1.0x |
| **ZeRO-2** | 14 GB | 1.75 GB | 10.5 GB | **26.25 GB** | 1.0x |
| **ZeRO-3 / FSDP** | 1.75 GB | 1.75 GB | 10.5 GB | **14 GB**（＋單層暫存緩衝） | ~1.5x |

> **記憶體還不夠怎麼辦？ZeRO-Offload / ZeRO-Infinity**
> 就像 OS 的虛擬記憶體分頁（第 4 堂）和 NVMe 儲存（第 86 堂），這兩招會把暫時沒用到的 Optimizer States 或權重卸載（Offload）到 **CPU 系統記憶體（RAM）** 甚至 **NVMe SSD**，代價是 PCIe 頻寬遠慢於 GPU HBM，訓練速度會掉不少，但讓小團隊在少數顯卡上也能微調更大的模型。

---

## 四、集合通訊與 Ring All-Reduce：為什麼不用 Parameter Server？

早期分散式訓練常採 **Parameter Server（PS）** 架構：所有 Worker 把梯度傳給一台中心伺服器，伺服器加總完再廣播回去。問題一眼就看穿——當 Worker 數量 N 變大時，中心節點的網路頻寬必須扛下進出合計 **`2NS`** 的流量，**N 翻倍、塞車就翻倍**。

現代 GPU 訓練幾乎全部改用 HPC/MPI 傳統的**集合通訊原語（Collective Operations）**，最核心的三個是：
- **Reduce-Scatter**：把每張卡切成 N 塊，做完加總平均後，**每張卡只拿到屬於自己負責的那 `1/N` 塊結果**（ZeRO-2 愛用）。
- **All-Gather**：每張卡手上有 `1/N` 塊資料，交換完後**每張卡都拿到拼好的完整份**（ZeRO-3 前向載入權重愛用）。
- **All-Reduce**：等於 **`Reduce-Scatter` ＋ `All-Gather`**！每張卡最後都拿到完整且同步平均後的梯度（DDP/TP 愛用）。

### Ring All-Reduce 的數學魔術

把 N 張 GPU 排成一個邏輯環（Ring），每張卡只跟左邊收、右邊送。把總大小為 S 的梯度切分成 N 個區塊（每塊 `S/N`）：

1. **第一階段（Reduce-Scatter，共 `N - 1` 步）**：每張卡每次把一塊送給下一張卡並加上自己對應那塊。跑完 `N - 1` 步後，**每張卡手上剛好各有一塊是「所有 N 張卡完整加總」的結果**。
2. **第二階段（All-Gather，共 `N - 1` 步）**：沿著環把這 N 塊完整結果再繞一圈傳給大家。跑完後**每張卡都擁有全部 N 塊完整結果**。

~~~mermaid
flowchart LR
  subgraph S1["Phase 1: Reduce-Scatter (N-1 步)"]
    direction LR
    A0["GPU 0"] -->|"傳 1 塊 (S/N)"| A1["GPU 1"]
    A1 -->|"累加並傳 1 塊"| A2["GPU 2"]
    A2 -->|"累加並傳 1 塊"| A3["GPU 3"]
    A3 -->|"累加並傳 1 塊"| A0
  end
  subgraph S2["Phase 2: All-Gather (N-1 步)"]
    direction LR
    B0["GPU 0 (完整塊0)"] -->|"廣播完成塊"| B1["GPU 1 (完整塊1)"]
    B1 -->|"廣播完成塊"| B2["GPU 2 (完整塊2)"]
    B2 -->|"廣播完成塊"| B3["GPU 3 (完整塊3)"]
    B3 -->|"廣播完成塊"| B0
  end
  S1 -->|"每張卡各持 1/N 完整結果"| S2
~~~

**算一下每張卡的總發送量**：

`Per-GPU Sent = 2 × ((N - 1) / N) × S ≈ 2S`

不可思議的地方就在這裡：**無論叢集有 8 張卡還是 1,024 張卡，每張 GPU 只要發送接近 `2S` 的流量，完全不隨 N 爆增**（延遲步驟會隨 N 增加，所以超大叢集上會進一步換成 **Tree All-Reduce** 來把延遲壓到 `O(log N)`）。

來算個真實體感：7B 模型 BF16 梯度 `S = 14 GB`，在 `N = 8` 張卡上做一次 All-Reduce：
- 每張卡發送量：`2 × (7/8) × 14 = 24.5 GB`。
- 若走一般 **200 Gbps 乙太網路**（理論單向約 25 GB/s）：光是同步梯度就要 **約 1 秒/步**（未含協定開銷）！
- 若走 **H100 NVLink**（單向約 450 GB/s、雙向合計 900 GB/s）：理論只要 **約 54 ms/步**，快了將近 20 倍。

---

## 五、硬體互連與網路底層：NVLink、NCCL、InfiniBand / RoCE 與 GPUDirect RDMA

算力再強，卡跟卡之間傳資料卡住就是全體發呆。現代 AI 叢集的互連分成明顯兩層：

- **機內（Intra-node）**：傳統 GPU 插在 **PCIe** 上，彼此要經過 CPU/Root Complex，頻寬有限（PCIe Gen5 x16 單向約 64 GB/s）。高階訓練節點（如 8×H100 DGX/HGX）則使用專用的 **NVLink + NVSwitch**，讓同機任意兩張卡能以 **900 GB/s 雙向（單向 450 GB/s）** 全連接直通。
- **跨機（Inter-node）**：為什麼訓練叢集砸重金買 **InfiniBand** 或 **RoCEv2（RDMA over Converged Ethernet）**，而不用普通 TCP/IP？

回憶第 3 堂（系統呼叫）與第 69 堂（Linux 網路堆疊）——普通 TCP/IP 送一個封包，得把資料從 **GPU HBM → 複製到主機 RAM → 切進 Kernel Socket Buffer → CPU 處理 TCP/IP 協議棧與中斷 → 再給網卡（NIC）**。更慘的是，TCP 在多對一同時回傳的 **Incast** 場景會觸發壅塞控制降速、重傳與可怕的尾端延遲（Tail Latency）。

**GPUDirect RDMA** 直接把整條冗餘路徑砍掉：
- 網路卡（NIC）透過 PCIe 匯流排直接存取遠端另一台機器的 **GPU HBM**。
- **Zero-Copy＋Kernel Bypass**：資料不經過 CPU、不經過作業系統核心、也不繞道主機 RAM。

~~~mermaid
flowchart TB
  subgraph TCP["傳統 TCP/IP 路徑（高延遲、吃 CPU、多次複製）"]
    direction LR
    TG1["GPU 0 HBM"] -->|"PCIe Copy"| TR1["Host RAM"]
    TR1 -->|"Kernel Copy + TCP/IP"| TN1["NIC 0"]
    TN1 -->|"網路"| TN2["NIC 1"]
    TN2 -->|"Kernel Copy + TCP/IP"| TR2["Host RAM"]
    TR2 -->|"PCIe Copy"| TG2["GPU 1 HBM"]
  end
  subgraph RDMA["GPUDirect RDMA 路徑（Zero-Copy + Kernel Bypass）"]
    direction LR
    RG1["GPU 0 HBM"] -->|"Direct DMA"| RN1["NIC 0 (IB/RoCE)"]
    RN1 -->|"無損網路 (PFC/ECN)"| RN2["NIC 1 (IB/RoCE)"]
    RN2 -->|"Direct DMA"| RG2["GPU 1 HBM"]
  end
~~~

### 站在中間的總指揮：NCCL

PyTorch 呼叫 `all_reduce()` 時，實際幹活的通常是 **NCCL（NVIDIA Collective Communications Library）**。它會自動偵測機器拓撲（哪些卡走 NVLink、哪些卡同一個 NUMA node、哪些要跨網卡走 IB/RoCE），自動決定要用 **Ring** 還是 **Tree** 演算法。

更關鍵的效能秘訣叫 **Compute-Communication Overlap（計算與通訊重疊）**：
- NCCL 在獨立的 **CUDA Stream** 上非同步搬運梯度。
- 反向傳播從**最後一層**往回算，**剛算完第 L 層的梯度，就立刻丟進 Bucket 開始做 All-Reduce**，同時 GPU 繼續算第 L-1 層的反向傳播——理想上等第 1 層算完時，前面絕大多數層的通訊早已偷偷跑完了！

---

## 六、分散式訓練的工程現實：容錯、Straggler 與 Checkpoint

把幾千張卡綁在一起做「同步」訓練，本質上就是一個極度脆弱的分散式系統：

1. **Straggler（落後者）效應**：
   每一次 All-Reduce 都是一個**全局 Barrier**。只要叢集裡有**唯一一張卡**因為過熱降頻、光模組微抖動或記憶體 ECC 重試慢了 200 ms，剩下 999 張昂貴的 GPU 就只能全員乾等。
2. **故障率隨規模線性爆炸**：
   單張 GPU 一年壞一次看起來很穩，但如果有 10,000 張卡，平均**每天都會有幾張卡或網路埠出問題**。
3. **工業界標準防線：非同步 Checkpoint 與彈性重啟**
   - 類似資料庫的 **WAL（第 26 堂）**，訓練迴圈每隔固定步數就把權重與 Optimizer States 存到高吞吐分散式物件儲存（如 S3 / GCS / Lustre，對應第 64 堂）。
   - 為避免「存檔時全部卡停擺十幾分鐘」，現代框架會先用背景執行緒把張量快速拷貝到 CPU RAM（**Async Checkpointing**），GPU 繼續算下一步，背景慢慢把檔上傳雲端。
   - 偵測到節點掛掉或 NCCL Watchdog Timeout 後，自動踢掉壞節點、換入備援節點、從最新 Checkpoint 恢復訓練。

---

## 七、跟你熟悉的技術棧連起來

- **Docker / Kubernetes 的頭號地雷：`/dev/shm` 只有 64MB！**
  在 Docker 容器裡跑多卡訓練（PyTorch DDP / NCCL），同機卡之間會透過 Linux 共享記憶體 **`/dev/shm`** 傳遞 IPC 訊號與資料。但 Docker 預設只給容器 **`64 MB`** 的 `/dev/shm`，一開訓練常常立刻噴 **`Bus error` 或 `NCCL Error`**！標準解法是在啟動時加上 `--shm-size=16g`（或 `--ipc=host`；在 Kubernetes 則掛載 `emptyDir` with `medium: Memory` 到 `/dev/shm`），並搭配 GPU Device Plugin 與高吞吐網路設定。
- **C# / Go 後端工程師的心智對應**：
  你已經很熟微服務的 `fan-out / fan-in`、Worker Pool、Kafka 批次與分散式 Barrier（第 50、58、59 堂）。分散式 AI 訓練完全是同一套概念的**極端硬體化版**：RPC 換成了微秒級 **RDMA**，JSON payload 換成了數十 GB 的 **BF16 Tensor**，而每一次 HTTP 併發請求變成了每秒同步數次的 **All-Reduce**。
- **雲端與商業選型（Azure / GCP / 實務判斷）**：
  - 雲端上看到 **Azure ND H100 v5（InfiniBand）** 或 **GCP A3（H100 + GPUDirect）** 為什麼比「單買同樣數量的零散 GPU 機型」貴得多？貴在的就是上面講的 **NVSwitch + 無損 RDMA 互連網路**，它決定了你買 8 張或 64 張卡能不能線性加速、還是都在網路上排隊等。
  - 也正因為全量訓練（Full Pre-training / Full Fine-tuning）吃記憶體又吃互連，實務上做客戶應用時，通常優先順序是：**Prompt / RAG（第 65 堂） → API / 輕量微調 LoRA/QLoRA（只更新不到 1% 的參數，Optimizer States 跟著縮小 100 倍！）→ 真的沒路走才上 Full Fine-tune + ZeRO**。
- **跟第 66 堂（LLM 推論）的最後對照**：
  - **訓練**：記憶體大頭是 **Optimizer States + Activations**，瓶頸在 **Tensor Core 算力＋多卡互連頻寬**。
  - **推論 Decode**：記憶體大頭是 **KV Cache**，瓶頸在單卡 **HBM 記憶體頻寬**。

---

## 八、小測驗（共 3 題，答案將於第 103 堂開頭公布）

1. **反向傳播記憶體帳本與 ZeRO 選型**：
   假設你想在一台 **8 × 80GB H100** 機器上，用標準混合精度（BF16 權重/梯度 ＋ FP32 AdamW Optimizer States）全量微調一顆 **14B（140 億參數）** 模型：
   - (a) 請算出 **DDP、ZeRO-1、ZeRO-2、ZeRO-3** 四種模式下，**每張 GPU 的靜態記憶體占用**（以十進制 GB 計，1 GB = 10⁹ bytes）。
   - (b) 如果有人看算式說「ZeRO-1 的靜態記憶體小於 80GB，所以直接開 ZeRO-1 就穩了」，請指出這個判斷**在實務上有什麼致命風險**，並說明你會改選哪個方案＋搭配什麼技術？

2. **3D 平行放置邊界與 Ring All-Reduce 計算**：
   - (a) 為什麼實務上 **Tensor Parallelism（TP）** 幾乎只放在單機 NVLink 內，而 **Pipeline Parallelism（PP）** 較適合跨機器（Inter-node）？
   - (b) 假設有一組 `N = 8` 張 GPU 的資料平行群組，梯度總大小為 **`S = 12 GB`**：請計算 **Ring All-Reduce** 模式下**每張 GPU 的總發送流量**，並與「獨立於 Worker 之外的單一 **Parameter Server（PS）** 中心節點總進出流量」做比較。

3. **Docker 踩雷排錯與商業選型**：
   - (a) 你用 Docker 在一台 4×A100 機器上啟動 PyTorch DDP 多卡訓練容器，沒跑幾秒就跳出 `Bus error (core dumped)` 與 NCCL 錯誤。請從**容器與 OS 底層（Linux IPC）**說明最常見的元兇與兩種修復寫法。
   - (b) 某客戶想針對「公司內部報關文件」客製化一個 7B 語言模型，預算有限、手上只有幾張消費級 24GB 顯卡，也沒有 IB/RDMA 網路。請結合今天這堂課的記憶體帳本與通訊限制，說明你會建議**哪種務實策略**（比較 Full Fine-tune vs LoRA/QLoRA 或 RAG）。

<details><summary>參考答案</summary>

1. **反向傳播記憶體帳本與 ZeRO 選型**：
   - **(a)** 14B 模型靜態記憶體（`16Ψ = 224 GB`：權重 28 GB、梯度 28 GB、AdamW 優化器狀態 `3 × 4 × 14 = 168 GB`）：
     - **DDP**：`28 + 28 + 168 = 224 GB` / 卡（直接 OOM）。
     - **ZeRO-1**：`28 + 28 + 168/8 = 56 + 21 = 77 GB` / 卡。
     - **ZeRO-2**：`28 + 28/8 + 168/8 = 28 + 3.5 + 21 = 52.5 GB` / 卡。
     - **ZeRO-3 / FSDP**：`224/8 = 28 GB` / 卡（外加單層 All-Gather 暫存緩衝）。
   - **(b)** ZeRO-1 雖然靜態 77 GB 看起來低於 80 GB，但只剩約 **3 GB** 空間！實務上 **CUDA Context / NCCL 通訊緩衝** 就會吃掉 1～3+ GB，再加上訓練必備的 **Activations（隨 batch 與 sequence length 暴增）**，幾乎**百分百 OOM**。應改選 **ZeRO-2**（若 batch/seq 很大則選 **ZeRO-3/FSDP**），並開啟 **Gradient Checkpointing**（用約 33% 額外算力換大幅降低 Activation 顯存）。

2. **3D 平行放置邊界與 Ring All-Reduce 計算**：
   - **(a)** TP 切的是**單層內的矩陣**，每一層 Forward/Backward 都要做多次 All-Reduce 同步，極度敏感於延遲與頻寬，因此必須放在同機 NVLink/NVSwitch 上；PP 切的是**連續模型層**，只有在交界層之間透過 P2P 傳送單份 Activation/Gradient，通訊頻率與延遲敏感度低很多，更適合跨節點網路。
   - **(b)** 對於 `S = 12 GB`、`N = 8`：
     - **Ring All-Reduce 每張 GPU 總發送量**：`2 × (8 - 1)/8 × 12 = 2 × 0.875 × 12 = 21 GB`（隨 N 增大只會逼近 `2S = 24 GB`，每張卡負擔固定）。
     - **獨立 Parameter Server 中心節點總進出流量**：接收 8 張卡各 12 GB（96 GB）＋回傳 8 張卡各 12 GB（96 GB）＝ **192 GB**，中心節點頻寬壓力會隨 N 線性爆增成為瓶頸。

3. **Docker 踩雷排錯與商業選型**：
   - **(a)** 最常見元兇是 **Docker 預設只分配 64 MB 的 `/dev/shm`（共享記憶體）**。NCCL 在同機多卡通訊時會使用 POSIX shared memory 交換 IPC 資料，超過 64 MB 就會引發 `SIGBUS`（`Bus error`）崩潰。
     - **修復方式**：Docker 啟動時加上 **`--shm-size=16g`** 或 **`--ipc=host`**；若在 Kubernetes 裡，則把 `/dev/shm` 掛載成 `emptyDir`（`medium: Memory`）並給足上限。
   - **(b)** 在幾張 24GB 顯卡且沒有 RDMA 的環境下，**完全不適合做 7B Full Fine-tune**（光是靜態帳本 112 GB 就塞爆，硬上 ZeRO-3 也會被一般乙太網或 PCIe 拖慢到崩潰）。務實策略應優先評估 **RAG（向量檢索＋現成強 API）**；若確實需要調整回答格式或領域語氣，採用 **LoRA / QLoRA**——把基底權重量化（如 4-bit）並凍結，只訓練不到 1% 的低秩適配器參數，讓 Optimizer States 和 Gradients 縮小數十～上百倍，單張 24GB 顯卡就跑得動，省錢又避開分散式通訊瓶頸。

</details>
