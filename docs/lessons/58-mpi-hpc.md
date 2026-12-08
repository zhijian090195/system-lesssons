# 第 58 堂：MPI 與 HPC

> 位置：**第五部分：平行運算**。前兩堂的 MapReduce 和 Spark 屬於「大數據」路線：機器便宜、隨時可能壞，所以任何 task 都要能重跑。這堂看另一條路線：**HPC（高效能運算）**，也就是超級電腦和 AI 訓練叢集。它假設節點可靠、網路極快，程式自己決定誰和誰交換什麼資料，追求的是極致的速度。會用到第 8 堂（同步）、第 9 堂（死結）、第 16 堂（壅塞控制）、第 37 堂（故障模型）、第 49 堂（Amdahl 定律）和第 55 堂（GPU）。

## 0. 先公布第 57 堂測驗答案

1. **讀了 2 次，parse 和 filter 也各跑了 2 輪**。`count()` 和 `saveAsTextFile()` 是兩個 action，各自觸發一個 job，每個 job 都沿著血統從 `textFile` 重新算起。**改法**：在第一個 action 前加 `errors.cache()`（或 `persist(MEMORY_AND_DISK)`），用完再 `unpersist()`。**不該 cache 的情況**：結果只用一次；資料大到放不進記憶體，硬塞反而擠掉 shuffle 的記憶體，造成溢寫或 OOM；重算本來就很便宜（只是讀 Parquet 再 filter）。

2. **`reduceByKey` 會先在 map 端預先彙總**（就是上一堂的 combiner），每個分區對每個 URL 只送一筆部分和過 shuffle。`groupByKey` 把每一筆原始資料都送過網路，reduce 端還要把同一個 URL 的所有值收成串列放進記憶體，熱門 URL 很容易讓單一 executor OOM。**Stage 數：2 個**。`reduceByKey` 是唯一的寬依賴：Stage 0 = `textFile → map →` map 端彙總並寫 shuffle 檔；Stage 1 = reduce 端合併 `→ filter`，再由 `collect` 送回 driver。`filter` 是窄依賴，直接接在 Stage 1 的管線裡。

3. **原因是資料傾斜**。Sort-merge join 依客戶 ID 做 hash 分區，所有 walk-in 訂單（約 3 億筆）都落在同一個分區、同一個 task。整個 stage 的時間由最慢的 task 決定，正是 Amdahl 定律裡無法平行的那段。**Speculative execution 幾乎沒用**：它是替「跑在慢機器上的普通 task」開備份，但這個 task 慢是因為資料量本身大，換台機器一樣要 40 分鐘。**解法**：(a) **Broadcast join**，5 萬筆客戶表只有幾 MB，廣播到每個 executor，訂單表完全不用 shuffle，這是最好的解法；(b) 開啟 **AQE skew join**，執行時自動把過大的分區切塊；(c) **Salting**，在熱門 key 後加 0～N-1 的隨機數，把它攤到 N 個 task；(d) 把 walk-in 訂單**分開處理**，最後再 union。

## 1. 兩種世界：大數據 vs HPC

| | Spark / MapReduce | MPI / HPC |
|---|---|---|
| 典型工作 | ETL、報表、log 分析 | 天氣預報、流體力學、分子模擬、大模型訓練 |
| 機器 | 一般伺服器，壞了就換 | 同規格節點，排得很整齊 |
| 網路 | 一般乙太網路，延遲約 50～500 µs | InfiniBand / RDMA，延遲約 1～2 µs |
| 誰決定資料怎麼流 | 框架（DAG、shuffle） | 程式設計師自己寫 send/recv |
| 容錯 | 自動重跑 task（lineage） | 通常整個 job 一起掛，靠 checkpoint 重來 |
| 瓶頸 | 磁碟、shuffle | 節點間通訊、同步等待 |

為什麼 HPC 不用 Spark 就好？因為天氣模擬這類工作**每一步都要和鄰居交換資料**，一秒可能要同步上千次。Spark 每個 stage 都要經過 driver 排程、寫 shuffle 檔，光是排程開銷就是毫秒級；MPI 一次訊息只要幾微秒，差了上千倍。

## 2. MPI 是什麼

**MPI（Message Passing Interface）** 是一份標準（1994 年第一版，現在是 MPI-4），不是某個軟體。常見的實作有 **Open MPI**、**MPICH**、**Intel MPI**。它的模型很單純：

- **SPMD（Single Program, Multiple Data）**：同一支程式啟動 N 份，每份叫一個 **rank**（編號 0 到 N-1）。程式靠 `if rank == 0` 這種判斷讓不同 rank 做不同的事。
- **沒有共享記憶體**：每個 rank 是獨立的程序（第 1 堂），資料只能靠**訊息**傳遞。這和 Go 的「不要用共享記憶體來溝通，要用溝通來共享記憶體」是同一個精神，只是 channel 換成跨機器的網路。
- **Communicator**：一群 rank 的集合，最常用的是 `MPI_COMM_WORLD`（全部的 rank）。

~~~c
#include <mpi.h>
#include <stdio.h>

int main(int argc, char **argv) {
    MPI_Init(&argc, &argv);
    int rank, size;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);   // 我是第幾號
    MPI_Comm_size(MPI_COMM_WORLD, &size);   // 總共幾個

    double local = compute_my_part(rank, size);   // 各算各的一份
    double total = 0;
    MPI_Reduce(&local, &total, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);

    if (rank == 0) printf("total = %f\n", total);
    MPI_Finalize();
}
~~~

啟動方式：`mpirun -np 256 ./sim`，或在叢集上透過排程器 **Slurm**：`srun -N 8 --ntasks-per-node=32 ./sim`（8 台機器、每台 32 個 rank）。Slurm 之於超級電腦，大概就像 Kubernetes 之於你的微服務：排隊、分配節點、跑完收回。

## 3. 點對點通訊：Send / Recv

最基本的兩個呼叫：

~~~c
MPI_Send(buf, count, MPI_DOUBLE, dest, tag, MPI_COMM_WORLD);
MPI_Recv(buf, count, MPI_DOUBLE, src,  tag, MPI_COMM_WORLD, &status);
~~~

**Send 什麼時候會返回？** 這是 MPI 最容易踩坑的地方。實作通常有兩種協定：

- **Eager（小訊息，例如幾 KB 以下）**：直接把資料推給對方，對方先放進內部緩衝區。Send 馬上返回，不管對方有沒有呼叫 Recv。
- **Rendezvous（大訊息）**：先送一個「我要送 10 MB 給你」的請求，**等對方呼叫 Recv、準備好緩衝區**之後才真的傳資料。這時 Send 會一直卡住。

所以下面這段程式，訊息小的時候正常，訊息一大就**死結**（第 9 堂）：兩邊都卡在 Send，等對方 Recv。

~~~c
// rank 0 和 rank 1 都執行這段
MPI_Send(big, N, MPI_DOUBLE, other, 0, comm);   // 兩邊都卡在這裡
MPI_Recv(buf, N, MPI_DOUBLE, other, 0, comm, &st);
~~~

**非阻塞版本**：`MPI_Isend` / `MPI_Irecv` 立刻返回一個 request handle，之後再 `MPI_Wait` 或 `MPI_Waitall`。這就像 C# 的 `Task`：先發出去，中間做別的計算，最後 `await Task.WhenAll(...)`。好處除了避免死結，還能讓**通訊和計算重疊**，把等待網路的時間藏起來。

## 4. 集體通訊：MPI 真正的威力

很多模式是所有 rank 一起參與的，MPI 直接提供現成的**集體操作（collectives）**：

| 操作 | 做什麼 | 類比 |
|---|---|---|
| `Bcast` | rank 0 把資料送給所有人 | 設定檔下發 |
| `Scatter` / `Gather` | 切塊分給大家 / 收回來 | map 前分片 / collect |
| `Reduce` | 所有人的值加總到 rank 0 | reduce |
| `Allreduce` | 加總後**每個人**都拿到結果 | reduce + broadcast |
| `Alltoall` | 每個人送一塊給每個人 | shuffle |
| `Barrier` | 大家都到了才繼續 | Go 的 `sync.WaitGroup` |

為什麼不自己用 Send/Recv 寫？因為 MPI 實作會依訊息大小和網路拓撲挑最好的演算法。以 **Allreduce** 為例，假設 N 個節點、每人有 S 大小的資料：

- **天真做法**：全部送給 rank 0 加總再送回。rank 0 要收 (N-1)·S、送 (N-1)·S，它的網路卡成為瓶頸，N 越大越慢。
- **Ring Allreduce**：N 個節點排成一圈，資料切成 N 塊。先做 N-1 步 **reduce-scatter**（每步把一塊傳給右邊並累加），再做 N-1 步 **allgather**（把加好的塊轉一圈）。每個節點總共只送約 **2·(N-1)/N·S ≈ 2S**，**和節點數幾乎無關**，而且每條鏈路同時都在用。

~~~mermaid
flowchart LR
    G0[GPU 0] --> G1[GPU 1]
    G1 --> G2[GPU 2]
    G2 --> G3[GPU 3]
    G3 --> G0
~~~

代價是要走 2·(N-1) 步，每步都有固定延遲，所以**小訊息**時反而用樹狀（tree）或遞迴加倍（recursive doubling）演算法，只要 log₂N 步。這是一個經典取捨：**頻寬最佳 vs 延遲最佳**。

這正是今天**大模型訓練**的核心。資料平行訓練時，每張 GPU 算完自己那批資料的梯度，用 Allreduce 加總，大家再用同一份梯度更新模型。PyTorch DDP 底層呼叫的 **NCCL**（NVIDIA 的集體通訊函式庫）就是 MPI collectives 的 GPU 版本，ring 和 tree 演算法都有。你聽過的 Horovod，名字裡沒寫，其實就是「把 MPI Allreduce 帶進深度學習」。

## 5. 典型的 HPC 程式：區域分解與 halo exchange

以天氣模擬為例：把整個地圖切成 16×16 的格子，每個 rank 負責一塊。每個時間步，一格的新溫度取決於它上下左右的鄰居。問題是：**邊界上的格子，鄰居在別的 rank 那邊**。

做法是每塊多留一圈「影子格（ghost cells / halo）」，每一步先和鄰居交換邊界，再計算：

~~~text
for step in 1..10000:
    Isend 我的四條邊給四個鄰居
    Irecv 四個鄰居的邊，放進我的 halo
    計算內部格子（不需要鄰居資料）   ← 通訊和計算重疊
    Waitall
    計算邊界格子
    每 100 步：Allreduce 算全域誤差，判斷是否收斂
~~~

注意這裡的**比例關係**：一塊 n×n 的區域，計算量是 n²，通訊量只有 4n（周長）。區塊越大，通訊占比越小；可是切得越細、rank 越多，通訊占比就越大，最後被通訊拖住。這是 HPC 版的 Amdahl 定律，也叫**強擴展（strong scaling）**的極限。反過來，問題規模跟著節點數一起放大，叫**弱擴展（weak scaling）**，通常好看得多（Gustafson 定律）。

## 6. 為什麼 HPC 最怕「慢的那一個」

這種程式每一步都要等所有鄰居（甚至全體）到齊，屬於 **BSP（Bulk Synchronous Parallel）** 模式。只要有一個 rank 慢了 1 ms，**所有人都等它 1 ms**。在一萬個 rank 的規模，總會有某個節點剛好遇到：

- 作業系統的背景程序、中斷、排程雜訊（**OS jitter**，第 2 堂），所以 HPC 會把核心綁定（CPU pinning）、關掉不必要的服務。
- 一個熱點區域計算比別人多（就是上一堂的資料傾斜），需要負載平衡。
- 網路壅塞（第 16 堂）。

所以 HPC 的網路追求的不只是頻寬，更是**低且穩定的延遲**。**InfiniBand** 和 **RDMA（Remote Direct Memory Access）** 讓網路卡直接讀寫遠端機器的記憶體，**不經過對方 CPU、不經過核心的 TCP/IP 協定堆疊**（第 3 堂的系統呼叫和第 7 堂的 I/O 都省掉了），延遲從幾十微秒降到 1～2 微秒。同一台機器上的多張 GPU 之間則用 NVLink，比 PCIe 快一個數量級。

## 7. 容錯：checkpoint / restart

MPI 的故障模型（第 37 堂）基本上是：**任何一個 rank 死了，整個 job 就中止**。沒有 lineage，沒有自動重跑。這聽起來很脆弱，但它是刻意的取捨：

- 每一步都緊密同步，局部重算很難做對，也會拖慢正常路徑。
- 和 MapReduce 一樣，**優化正常路徑，讓故障路徑付出代價**。只是付出的方式不同。

標準做法是 **checkpoint / restart**：每隔一段時間把所有 rank 的狀態寫到平行檔案系統（Lustre、GPFS），掛了就從最近的 checkpoint 重新開始。間隔怎麼選？太密，大部分時間都在寫檔；太疏，一掛就損失很多進度。常用的近似是 **Young 公式**：

> 最佳間隔 ≈ √(2 × 寫一次 checkpoint 的時間 × 整個系統的平均故障間隔 MTBF)

大模型訓練也一樣：訓練幾週的 job 會定期存 checkpoint，GPU 壞了就換一台，從上一個 checkpoint 接著跑。Meta 公布過 Llama 3 的訓練在 54 天內遇到 400 多次非預期中斷，checkpoint 和自動重啟是不可或缺的。

## 8. 混合模型：MPI + OpenMP + GPU

現代超級電腦一個節點有幾十個 CPU 核心加好幾張 GPU，常見的分工是：

- **節點之間**：MPI（訊息傳遞）。
- **節點之內**：OpenMP 多執行緒共享記憶體（第 50 堂的執行緒池），或每張 GPU 配一個 rank，用 CUDA 計算（第 55 堂）。
- **向量化**：最內層迴圈用 SIMD（第 54 堂）。

所以這一整個第五部分，從 SIMD、執行緒、GPU 到訊息傳遞，在一台超級電腦上是**一層一層疊起來**一起用的。

## 9. 連結你的工作

- **雲端 HPC**：AWS 有 **EFA（Elastic Fabric Adapter）**，提供類 RDMA 的低延遲網路，加上 **AWS ParallelCluster** 幫你架 Slurm 叢集，搭配 **FSx for Lustre** 當平行檔案系統；Azure 的 HB / ND 系列 VM 直接配 InfiniBand；GCP 也有 HPC VM 和 Cluster Toolkit。重點是要把節點放在同一個 **placement group**（同一機房、網路最近），否則延遲一高，MPI 程式就快不起來。
- **Docker / Kubernetes**：HPC 中心常用 **Apptainer（Singularity）** 而不是 Docker，因為它不需要 root daemon，比較適合多人共用的叢集。Kubernetes 上有 **MPI Operator**（Kubeflow），用 `MPIJob` 資源啟動 launcher 和 worker Pod；但 Pod 預設的 overlay 網路延遲太高，正式用途要接 host network 或 RDMA 裝置外掛。
- **C# 與 Go**：MPI 的主流語言是 C、C++、Fortran 和 Python（`mpi4py`）。.NET 和 Go 都沒有主流維護中的 MPI 綁定。你在 Go 寫多機協作時，概念上對應的是 gRPC（第 22 堂）加自己實作的 fan-out / fan-in；但要注意，那是走 TCP、毫秒級，和 MPI 的微秒級是兩個世界。
- **AI 工程**：你如果之後微調或訓練模型，PyTorch 的 `torchrun` / DDP / FSDP、DeepSpeed 背後全是這堂的概念：rank、world size、Allreduce、ring、checkpoint。看到 `NCCL timeout`，通常代表某個 rank 掛了或卡住，其他 rank 在集體操作裡無限等它，這就是第 6 節講的「等最慢的那一個」。
- **ERP 實務**：一般商業系統幾乎用不到 MPI。但「通訊量 vs 計算量的比例」這個思考方式到處適用：微服務切太細，網路呼叫就會比業務邏輯還貴。

## 10. 一句話總結

**MPI 是 HPC 的通訊標準：同一支程式啟動 N 個 rank，各自擁有自己的記憶體，靠 Send/Recv 和 Allreduce 等集體操作交換資料；它用 InfiniBand/RDMA 換取微秒級延遲，用「一個掛全部重來 + checkpoint」換取正常路徑的極致速度；今天的大模型訓練，本質上就是 GPU 版的 MPI。**

下一堂：**訊息佇列：Kafka**。MPI 的訊息是即時、點對點、送完就沒了；Kafka 把訊息變成一份**可以重播的持久化日誌**，讓生產者和消費者完全解耦，是微服務和資料管線的骨幹。

## 11. 小測驗

1. 兩個 rank 互相交換一個陣列：都先 `MPI_Send` 給對方，再 `MPI_Recv`。陣列 100 個元素時一切正常，改成 1,000 萬個元素後程式卡住不動。為什麼？請提出至少兩種改法。
2. 你用 64 張 GPU 做資料平行訓練，每一步要同步 1 GB 的梯度。(a) 如果用單一參數伺服器（全部送給一台加總再送回），那台伺服器每一步要收和送多少資料？(b) 用 ring allreduce，每張 GPU 每一步大約送多少資料？(c) 既然 ring 這麼好，為什麼 NCCL 遇到很小的訊息時改用 tree 演算法？
3. 一個模擬工作要在 1,024 個節點上連續跑 3 天。假設每個節點的平均故障間隔是 5 年，且任何節點故障都會讓整個 MPI job 中止。(a) 整個叢集的平均故障間隔大約多久？這個 job 期間預期會遇到幾次故障？(b) 寫一次 checkpoint 要 10 分鐘，用 Young 公式估算 checkpoint 間隔。(c) 為什麼 MPI 不學 Spark 用 lineage 只重算壞掉的那部分？

<details><summary>參考答案</summary>

1. **原因是 eager 和 rendezvous 協定的差別**。小訊息走 eager 協定，MPI 直接把資料推到對方的內部緩衝區，`MPI_Send` 馬上返回，所以兩邊都能走到 `MPI_Recv`。大訊息改走 rendezvous，`MPI_Send` 要等對方呼叫 `MPI_Recv` 準備好緩衝區才會傳；兩邊都卡在 Send，互相等對方 Recv，形成**循環等待**的死結（第 9 堂）。這種 bug 很陰險，因為換一套 MPI 實作、改一下 eager 門檻，行為就會不同；依 MPI 標準，這段程式本來就是**不安全的**。**改法**：(a) **依 rank 排序**：偶數 rank 先 Send 再 Recv，奇數 rank 先 Recv 再 Send，打破循環；(b) 用 **`MPI_Sendrecv`**，一次呼叫同時送和收，由實作保證不會死結；(c) 用 **`MPI_Isend` + `MPI_Irecv` + `MPI_Waitall`**，兩個操作都先發出去再一起等，還能在等待時做計算；(d) 這種「兩兩交換」若是全體都要做，可以考慮直接用集體操作（例如 `MPI_Alltoall`）。

2. **(a)** 參數伺服器要收 63 張 GPU 各 1 GB，共 **約 63 GB**，加總後再送回 63 GB，全部經過**同一張網路卡**。就算 400 Gbps（約 50 GB/s）、收送雙向同時進行，每一步也要 1.3 秒左右，而且 GPU 數量越多越慢。**(b)** Ring allreduce 每張 GPU 送 2 × (N-1)/N × S = 2 × 63/64 × 1 GB ≈ **1.97 GB**，大約 2 GB，而且 64 條鏈路同時在傳，負擔平均分散，**和 GPU 數量幾乎無關**。**(c)** Ring 要走 **2 × (N-1) = 126 步**，每一步不管資料多少都有固定的啟動延遲（幾微秒）。大訊息時延遲占比很小，頻寬才是瓶頸，ring 最好；小訊息（例如幾 KB）時傳輸本身幾乎不花時間，126 次延遲反而是大頭，tree 演算法只要約 2 × log₂64 = 12 步，快得多。實際上 NCCL 和 MPI 實作會依訊息大小和拓撲自動挑演算法，這是「頻寬最佳」和「延遲最佳」的經典取捨。另一個實務技巧是把很多小梯度**合併成大 bucket** 再 allreduce（PyTorch DDP 的 bucket 就是做這件事）。

3. **(a)** 5 年 ≈ 5 × 365 × 24 = 43,800 小時。1,024 個節點獨立故障，整體 MTBF ≈ 43,800 ÷ 1,024 ≈ **43 小時**，也就是不到兩天。3 天 = 72 小時，預期故障約 72 ÷ 43 ≈ **1.7 次**。沒有 checkpoint 的話，這個 job 幾乎不可能一次跑完。**(b)** C = 10 分鐘 ≈ 0.167 小時，間隔 ≈ √(2 × 0.167 × 43) ≈ √14.3 ≈ **3.8 小時**，大約每 3～4 小時存一次。每次故障平均損失約半個間隔（約 2 小時）加上重啟時間，checkpoint 本身的開銷約 10 分鐘 ÷ 3.8 小時 ≈ 4%。**(c)** 因為 MPI 程式的 rank 之間**每一步都緊密耦合**：第 t 步的每個 rank 都依賴鄰居在第 t-1 步的結果，壞掉一個 rank，要重算它就需要所有相關鄰居的歷史狀態，依賴關係會一路擴散到幾乎全體。Spark 的 lineage 之所以可行，是因為 partition 之間依賴很少、每個 task 是沒有副作用的純函式。HPC 刻意選擇不付「記錄血統、可重算」的成本，讓正常路徑跑到最快，故障路徑用 checkpoint 承擔；這和 MapReduce 把中間結果寫本機硬碟是同一種取捨：**優化常見情況，讓罕見情況付出代價**。MPI-4 和 ULFM 等研究也在嘗試讓 MPI 能在 rank 故障後繼續執行，但目前主流仍是 checkpoint / restart。

</details>
