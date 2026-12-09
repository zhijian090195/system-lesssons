# 第 64 堂：物件儲存內部（S3、Ceph、Erasure Coding）

> 位置：**進階主題第四堂**，落在「資料庫 / 儲存」層，往下連到作業系統。第 6 堂講單機檔案系統（inode、page cache），第 34 堂講複寫，第 35 堂講分片，第 62 堂講一致性雜湊。這堂把它們放大到**幾百台機器、幾 EB 資料**：你每天 `PutObject` 的 S3、MinIO、Ceph，裡面到底怎麼存？

## 0. 先公布第 63 堂測驗答案

1. **(a)** 會出錯。兩台機器的時鐘差了 50ms：A 機器時鐘快、B 機器時鐘慢。交易 T1 在 A 上提交，拿到時間戳 1000；接著 T2（在 T1 提交**之後**才開始，例如使用者看到「轉帳成功」後才發起）在 B 上提交，但 B 的時鐘慢，拿到 980。照時間戳排序，T2 反而排在 T1 前面。用時間戳 990 做快照讀的人會看到 T2 卻看不到 T1，真實世界的先後順序被打亂了，這違反**外部一致性**（第 47 堂的線性一致性）。**(b)** TrueTime 不回傳一個點，而是回傳區間 `[earliest, latest]`，保證真實時間一定在裡面。Spanner 提交時取 `s = TT.now().latest` 當時間戳，接著做 **commit wait**：一直等到 `TT.now().earliest > s`，才把鎖放掉、回覆客戶端。等完之後，真實時間一定已經超過 s，所以之後才開始的交易，不管在哪台機器上，拿到的時間戳一定比 s 大。**(c)** 平均要等大約 **2ε**，也就是約 14ms。因為 s 取的是 latest（現在 + ε），要等到 earliest（現在 − ε）超過它，中間差了 2ε。不過 commit wait 可以和 Paxos 複寫**重疊**：寫入要先送到多數副本，這段時間本來就要花好幾毫秒，所以實際多出來的延遲往往比 2ε 少。

2. **(a)** 唯讀交易不需要拿鎖。Spanner 幫它挑一個時間戳（例如 `TT.now().latest`），在那個時間點的 **MVCC 快照**（第 31 堂）上讀資料。只要副本的 **safe time** 已經超過這個時間戳，任何一個副本（不一定要是 leader）都可以直接回答，不會擋住寫入，寫入也不會擋住它。**(b)** 用**有界過期讀取（bounded staleness / exact staleness）**，例如允許讀 15 秒前的資料。這時就近的副本（例如新加坡的唯讀副本）多半已經有那個時間點的完整資料，可以馬上回答，不用跨洋去問美國的 leader，延遲從一百多毫秒降到幾毫秒。代價是看到的資料最多舊 15 秒，適合商品目錄、報表，不適合查餘額後馬上扣款。

3. **(a)** CockroachDB 跑在普通機器上，沒有 GPS 和原子鐘，時鐘誤差可能到幾百毫秒。如果像 Spanner 一樣每次提交都等 2ε，每筆寫入都要多等將近 1 秒，沒辦法用。所以它改用 **HLC（混合邏輯時鐘）**，加上**不確定區間**：讀取時如果看到一筆資料的時間戳落在「我的時間戳」到「我的時間戳 + max offset」之間，就不知道它是不是在我之前發生，只好把自己的時間戳往後推、**重新開始讀取（read restart）**。**(b)** 預設的 max offset 是 500ms。如果某台節點時鐘偏移超過這個值，保證就失效了，所以 CockroachDB 偵測到節點時鐘偏離太多時，會讓那個節點**自己停掉**，寧可少一台也不要資料錯亂。部署時一定要開 NTP / chrony，雲端上用供應商的時間服務（AWS Time Sync、GCP 的 metadata NTP）。**(c)** 讀寫衝突多、時鐘誤差大時，read restart 會變多，延遲變高、重試變多。Spanner 是「寫入時固定等一下」；CockroachDB 是「讀取時遇到不確定才重來」，代價放的位置不同。

## 1. 物件儲存和檔案系統差在哪？

第 6 堂的檔案系統有目錄樹、inode、可以 `seek` 到中間改幾個位元組、可以 `rename` 整個資料夾。物件儲存把這些**通通拿掉**：

| | 檔案系統（ext4、NFS） | 物件儲存（S3、MinIO、Ceph RGW） |
|---|---|---|
| 命名 | 階層式目錄 `/a/b/c.txt` | **扁平**：bucket + key，`a/b/c.txt` 只是一個字串 |
| 修改 | 可以改中間幾個位元組 | 只能**整個物件**重寫（或 append 類特殊 API） |
| rename 資料夾 | 改一個 inode，很快 | 沒有資料夾，要逐一複製再刪除，很慢 |
| 存取 | 系統呼叫（`open`、`read`） | **HTTP API**（PUT、GET、DELETE、LIST） |
| 規模 | 一台機器或一個叢集 | 幾乎無限，跨資料中心 |

拿掉這些功能是**刻意的**：不支援部分修改和目錄，就不需要分散式鎖、不需要維護全域目錄樹，系統可以水平擴充到非常大。代價是你的應用程式要用「整個物件」的方式思考。

S3 key 裡的 `/` 只是一般字元。主控台看到的「資料夾」，是 LIST API 用 `prefix` 和 `delimiter=/` 模擬出來的。

## 2. 核心架構：三層

不論 S3、Ceph 還是 MinIO，大致都分成三層：

~~~mermaid
flowchart TB
    C["用戶端<br/>(aws-sdk / minio-go)"] -->|HTTPS PUT/GET| FE["前端閘道<br/>驗證簽章、限流、路由"]
    FE --> META["元資料 / 索引服務<br/>bucket+key → 資料位置、版本、ETag"]
    FE --> D1["儲存節點 1"]
    FE --> D2["儲存節點 2"]
    FE --> D3["儲存節點 …N"]
    META -.->|自己也是分片 + 複寫的 KV| META
~~~

1. **前端閘道**：無狀態，可以隨便加機器（第 21 堂的負載平衡）。驗證 SigV4 簽章、檢查權限、把大物件切塊。
2. **元資料服務**：一個巨大的分散式 KV，記錄「這個 key 的資料存在哪些節點的哪些區塊、大小、ETag、版本」。它通常用第 35 堂的 range 分片 + 第 41～43 堂的共識複寫。
3. **儲存節點**：真正放位元組的地方。每台接很多顆硬碟，每顆硬碟上通常是一個簡單的本機格式（大檔案 append、或 Ceph 的 BlueStore 直接管裸裝置）。

一次 PUT 大致是：前端收資料 → 切成區塊 → 編碼（副本或 erasure coding）→ 平行寫到多個儲存節點 → 都確認後，**最後才寫元資料**指向新資料 → 回覆 200。

「最後才寫元資料」很重要：元資料那一下寫入就是**提交點**。寫到一半當機，資料區塊只是沒人指向的垃圾，背景會清掉，讀者永遠不會看到寫一半的物件。這和第 26 堂 WAL 的「commit record 寫進去才算數」是同一個思路。

### 2.1 一致性

S3 從 **2020 年 12 月**起提供**強的 read-after-write 一致性**：PUT 成功後，馬上 GET 或 LIST 一定看得到新版本。在那之前，覆寫和 LIST 是最終一致性（第 47 堂），很多舊文章和舊程式還在處理那時的問題。

但強一致**不等於有交易**：兩個人同時 PUT 同一個 key，結果是**最後寫的贏**，中間那次修改會整個不見。要協調就要用條件寫入（下面第 6 節）。

## 3. 耐久性：副本 vs Erasure Coding

S3 標榜 **11 個 9**（99.999999999%）的年耐久性。硬碟每年壞 1～2% 是常態，大叢集**每天**都在壞硬碟，所以耐久性靠的是**多存幾份 + 壞了快速修好**。

### 3.1 三副本

最簡單：每個區塊存 3 份，放在不同機櫃或不同可用區。壞一份就從另一份複製。

- 空間：**3 倍**
- 容錯：任意壞 2 份還活著
- 修復：讀 1 份、寫 1 份，簡單

### 3.2 Erasure Coding（糾刪碼）

**Reed-Solomon RS(k, m)**：把資料切成 **k** 份，再用數學算出 **m** 份「同位資料」，總共 k + m 份分散存放。**任意 k 份**就能還原全部資料。

用最簡單的 XOR 理解（RAID 5 的做法，相當於 m = 1）：

~~~
資料 D1 = 1010
資料 D2 = 0110
同位 P  = D1 XOR D2 = 1100

D2 壞了？ D2 = D1 XOR P = 1010 XOR 1100 = 0110 ✓
~~~

Reed-Solomon 是這個想法的推廣，用有限體上的多項式運算，讓 m 可以大於 1。

以 RS(6, 3) 為例：

~~~mermaid
flowchart LR
    O["物件 600MB"] --> S["切成 6 份<br/>每份 100MB"]
    S --> E["編碼<br/>多算 3 份同位"]
    E --> N1["D1"] & N2["D2"] & N3["D3"] & N4["D4"] & N5["D5"] & N6["D6"] & P1["P1"] & P2["P2"] & P3["P3"]
~~~

9 份放在 9 個不同的節點（最好跨機櫃、跨可用區）。

| | 三副本 | RS(6,3) | RS(10,4) |
|---|---|---|---|
| 空間倍數 | 3.0 | **1.5** | **1.4** |
| 容忍遺失 | 2 份 | 3 份 | 4 份 |
| 修復一份要讀 | 1 份 | **6 份** | **10 份** |
| 讀取延遲 | 低（任一份） | 要湊齊 k 份，受最慢節點影響 | 更受尾端延遲影響 |

結論：**EC 用一半的空間換到更強的容錯，代價是修復流量、CPU 和延遲。**

所以實務上常混著用：

- **熱資料、小物件**：多副本（延遲低、修復便宜）。
- **冷資料、大物件**：EC（省錢）。很多系統先寫副本，背景再轉成 EC。
- 修復流量太大時用 **LRC（Local Reconstruction Codes）**：Azure Storage 用的做法，把資料分組，每組多一份本地同位，壞一份時只讀同組的幾份。

EC 的運算用 SIMD（第 54 堂）加速：Intel ISA-L、Go 的 `klauspost/reedsolomon` 都靠 AVX2 / AVX-512 做有限體乘法，一顆核心每秒能編碼好幾 GB。

### 3.3 Bit rot 與 scrubbing

硬碟上的位元可能**默默壞掉**（bit rot），讀出來不會報錯，只是內容錯了。所以每個區塊都存 **checksum**（CRC32C 等），讀的時候驗證；背景還會定期**掃描（scrubbing）**所有區塊，發現壞了就從其他份修復。這跟第 6 堂的 ZFS / Btrfs checksum 是同一個想法，只是放大到整個叢集。

## 4. Ceph：不查表，用算的

Ceph 是最有名的開源分散式儲存，一套系統同時提供物件（RGW，相容 S3）、區塊（RBD，給 VM 和 Kubernetes 當磁碟）和檔案（CephFS）。底層都是 **RADOS**。

最特別的是 **CRUSH**：資料放在哪裡不是查表，而是**算出來的**。

~~~mermaid
flowchart LR
    OBJ["物件名稱<br/>photo-123.jpg"] -->|"hash(name) mod pg_num"| PG["Placement Group<br/>PG 3.1a"]
    PG -->|"CRUSH(PG, cluster map, 規則)"| OSDS["OSD 12, OSD 47, OSD 88<br/>（不同機櫃）"]
~~~

- **OSD**：一顆硬碟配一個 daemon，負責存資料、複寫、修復。
- **PG（Placement Group）**：把幾百億個物件先分到幾千個 PG 裡，搬遷和修復以 PG 為單位（類似第 62 堂 Redis Cluster 的 16384 個 slot）。
- **CRUSH**：輸入 PG 編號和 **cluster map**（有哪些 OSD、在哪個機櫃、權重多少），輸出要放的 OSD 清單。規則可以寫「三份副本放在三個不同機櫃」。
- **Monitor（MON）**：3 或 5 台，用 Paxos 維護 cluster map。用戶端拿到 map 後**自己算位置**，直接和 OSD 溝通，monitor 不在資料路徑上。

好處：

1. **沒有中央索引瓶頸**：幾百億物件也不用一張巨大的位置表。
2. **加機器只搬一部分**：新增 OSD 只讓部分 PG 換位置，搬的量大約是新 OSD 權重占總權重的比例，和一致性雜湊目標相同。
3. **懂拓撲**：自動避開「三份副本在同一個機櫃」這種失誤。

S3 和 MinIO 的做法不同：MinIO 把硬碟分成固定大小的 **erasure set**（例如 16 顆），用物件名稱的雜湊決定放哪個 set，每個物件在 set 內做 EC。它沒有獨立的元資料服務，元資料直接和資料一起存在每顆硬碟上。

## 5. 小例子：用 Docker 跑 MinIO，再用 Go 上傳

~~~bash
docker run -d --name minio -p 9000:9000 -p 9001:9001 \
  -e MINIO_ROOT_USER=admin -e MINIO_ROOT_PASSWORD=password123 \
  minio/minio server /data --console-address ":9001"
~~~

單機單碟沒有 EC，只適合開發。正式環境至少要 4 顆碟以上才會啟用 erasure coding。

Go 用 AWS SDK v2 指向 MinIO（S3 相容）：

~~~go
cfg, _ := config.LoadDefaultConfig(ctx,
	config.WithRegion("us-east-1"),
	config.WithCredentialsProvider(credentials.NewStaticCredentialsProvider("admin", "password123", "")),
)
client := s3.NewFromConfig(cfg, func(o *s3.Options) {
	o.BaseEndpoint = aws.String("http://localhost:9000")
	o.UsePathStyle = true // MinIO 用 path-style：http://host/bucket/key
})

// 大檔案用 manager.Uploader，會自動切成多段並行上傳（multipart）
uploader := manager.NewUploader(client, func(u *manager.Uploader) {
	u.PartSize = 64 * 1024 * 1024 // 每段 64MB
	u.Concurrency = 4
})
_, err := uploader.Upload(ctx, &s3.PutObjectInput{
	Bucket: aws.String("videos"),
	Key:    aws.String("2026/12/09/demo.mp4"),
	Body:   file,
})
~~~

C# 對應的是 `AWSSDK.S3`：`AmazonS3Client` 加上 `TransferUtility` 做 multipart，`ServiceURL = "http://localhost:9000"`、`ForcePathStyle = true` 指向 MinIO。

## 6. 連到你熟悉的實務

### 6.1 Presigned URL：別讓大檔案流過你的 API

~~~mermaid
sequenceDiagram
    participant B as 瀏覽器 / App
    participant API as 你的 Go / C# API
    participant S3 as S3
    B->>API: 我要上傳 demo.mp4（帶登入 token）
    API->>API: 驗證身分、檢查權限
    API-->>B: presigned PUT URL（15 分鐘有效）
    B->>S3: PUT 檔案（直接傳，不經過 API）
    S3-->>B: 200 + ETag
    B->>API: 上傳完成，key = ...
~~~

API 只發「簽好名、有期限的網址」，位元組不經過你的 Pod，省頻寬、省記憶體，也不怕 Pod 重啟中斷。

### 6.2 Multipart upload

- 大檔案切段（每段 5MB～5GB，最多 10000 段），**並行上傳**，某段失敗只重傳那段。
- 全部傳完呼叫 `CompleteMultipartUpload`，S3 才把它組成一個物件（又是「最後一步才提交」）。
- 一定要設 **lifecycle 規則**刪除超過幾天還沒完成的 multipart 上傳，不然殘片會默默計費。

### 6.3 條件寫入：物件儲存的 CAS

多個實例要更新同一個 `config.json`？直接 PUT 會「後寫的贏」。用 ETag 做樂觀並行控制（第 11 堂 CAS 的 HTTP 版）：

~~~
GET config.json        → ETag: "abc"
（修改內容）
PUT config.json
  If-Match: "abc"      → 別人沒改過：200；別人改過：412 Precondition Failed → 重讀重試
PUT lock.json
  If-None-Match: *     → 只有第一個建立的人成功
~~~

AWS S3 在 2024 年加入了條件寫入（`If-None-Match` 與 `If-Match`）；MinIO 等 S3 相容系統是否支援要看版本。不支援時，要協調的狀態放到資料庫或 etcd。

### 6.4 效能直覺

- S3 每個 **prefix** 大約可以撐每秒 3500 次寫入、5500 次讀取，而且會依流量自動切分。流量很大時讓 key 分散在多個 prefix 上。
- **LIST 很貴又慢**：不要把 S3 當資料庫用 LIST 查資料，把索引放在 DB 裡。
- **小檔案很不划算**：每個請求都有固定延遲和費用。幾百萬個 1KB 的檔案，先合併成大檔（例如 Parquet）。
- 資料湖（Delta Lake、Iceberg）在 S3 上做出「交易」，靠的就是「資料檔不可變 + 一個原子提交的 manifest / log」，和上面的「最後寫元資料」同一招。

## 7. 重點回顧

1. 物件儲存拿掉目錄樹和部分修改，換來**水平擴充**；key 是扁平字串，只能整個物件重寫。
2. 架構三層：**無狀態閘道**、**分片複寫的元資料服務**、**儲存節點**。元資料最後寫入，那一刻就是提交點。
3. S3 自 2020 年起提供強的 read-after-write 一致性，但同 key 並行寫入仍是**後寫的贏**；用 `If-Match` / `If-None-Match` 做條件寫入。
4. **Erasure coding RS(k,m)**：任意 k 份可還原，RS(6,3) 只要 1.5 倍空間就容忍 3 份遺失；代價是修復要讀 k 份、延遲受最慢節點影響。**LRC** 降低修復成本。
5. **Ceph CRUSH**：物件 → PG → OSD 全部用算的，不查中央表，懂機櫃拓撲，加機器只搬一部分。
6. 實務：**presigned URL** 直傳、**multipart** 上傳大檔、清掉未完成的上傳、避免小檔案和濫用 LIST。

## 8. 小測驗（答案下一堂公布）

1. 你有 1PB 的資料要存。**(a)** 用三副本和用 RS(6,3)，各需要多少原始空間？各能容忍幾份遺失？**(b)** 某台節點的一顆硬碟壞了，兩種做法在修復時各要讀多少資料？為什麼有人改用 LRC？**(c)** 既然 EC 這麼省，為什麼很多系統對**小的熱門物件**還是用多副本？

2. 你在公司機房部署 Ceph。**(a)** 為什麼 Ceph 用 CRUSH「算出」資料位置，而不是用一張中央表記錄每個物件在哪？**(b)** 你新增了一台有 10 顆硬碟的伺服器，資料會怎麼搬？這和第 62 堂的一致性雜湊有什麼共同點？**(c)** 同事把 pool 的 PG 數設得很小（例如 8 個），會有什麼問題？

3. 你的 Go 服務讓使用者上傳影片（最大 5GB），程式先把檔案收進 API Pod，再轉傳到 S3；另外有 3 個實例會同時讀改寫同一個 `settings.json` 物件。**(a)** 上傳這樣做有什麼問題？你會怎麼改？**(b)** 3 個實例同時更新 `settings.json` 會發生什麼事？要怎麼避免修改遺失？

<details><summary>參考答案</summary>

1. **(a)** 三副本要 **3PB** 原始空間，最多容忍任意 **2 份**遺失。RS(6,3) 每 6 份資料加 3 份同位，空間是 9/6 = **1.5 倍**，也就是 **1.5PB**，最多容忍任意 **3 份**遺失。所以 erasure coding 省了一半空間，容錯還更強。**(b)** 三副本壞一顆硬碟，修復時只要從另一個副本**複製 1 份**回來。RS(6,3) 壞一份，要從其他節點**讀 6 份**，用數學算出遺失的那份，修復時的網路與磁碟流量約是三副本的 **6 倍**，也比較吃 CPU。叢集很大時每天都有硬碟壞，修復流量會變成負擔。**LRC（Local Reconstruction Codes）**把資料分成幾個小組，每組多加一份**本地同位**，壞一份時多半只要讀同組的幾份就能修好，大幅降低修復流量，代價是多一點點空間。**(c)** 小物件切成 9 份，每份只有幾 KB，元資料和每份的固定開銷就比資料本身還大；讀一個物件要湊齊 6 個節點的回應，延遲取決於最慢的那個（尾端延遲）。熱門小物件用多副本，任何一份都能直接回答，延遲低。所以實務上常見「小物件或熱資料用副本、大物件或冷資料用 EC」。

2. **(a)** 用中央表記錄「每個物件在哪」，表會有幾百億筆，每次讀寫都要查它，它就是瓶頸和單點故障。CRUSH 是一個**確定性的計算**：只要有同一份 cluster map（機器、機櫃、權重）和物件名稱，任何用戶端都能**自己算出**資料在哪幾個 OSD，直接去讀，不用問任何人。monitor 只負責維護那份不常變動的 cluster map（用 Paxos 保持一致）。**(b)** 只有一部分 PG 會改對應到新的 OSD，大約是「新 OSD 的權重 / 總權重」那麼多的資料會搬家，其他 PG 不動。這和第 62 堂一致性雜湊的目標一樣：加一台機器只搬約 1/N。而且 CRUSH 知道機櫃拓撲，搬完後同一個 PG 的副本仍會分散在不同機櫃。**(c)** PG 數太少，每個 PG 很大，資料分佈不均（有的 OSD 分到 3 個 PG、有的分到 1 個），而且一個 PG 壞了要搬的量很大。一般建議每個 OSD 大約分到 100 個左右的 PG，新版 Ceph 的 pg_autoscaler 會自動調整。

3. **(a)** 經過 API 伺服器轉傳，5GB 會**流過你的 Pod 兩次**（進來、再送去 S3），吃掉頻寬、記憶體和連線，HTTP 逾時或 Pod 被重啟就要整個重傳。改法：API 只負責驗證身分，產生 **presigned URL**（或 presigned multipart 上傳的每一段 URL），讓瀏覽器或 App **直接上傳到 S3**。檔案用 **multipart upload** 切成例如 64MB 一段並行上傳，某一段失敗只重傳那一段，全部傳完再呼叫 CompleteMultipartUpload。記得設定 lifecycle 規則清掉沒完成的 multipart 上傳，不然殘片會一直計費。**(b)** 兩個實例都先讀到版本 v1，各自修改後 PUT，**後寫的會整個覆蓋先寫的**（last writer wins），先寫的那次修改就不見了。物件儲存沒有「改一部分」或交易。改法：用**條件寫入**，讀的時候記下 ETag，寫的時候帶 `If-Match: <ETag>`，如果別人已經改過，ETag 不同，S3 回 412，你就重新讀、重新合併、再試（第 11 堂的 CAS 迴圈）。建立新物件時可以用 `If-None-Match: *`，確保只有一個人能建立成功。如果供應商不支援，就把這種要協調的狀態放到資料庫或 etcd（第 44 堂）。

</details>
