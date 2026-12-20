# 第 88 堂：列式儲存與 OLAP 引擎（Parquet、Arrow、ClickHouse、DuckDB）

> **整體架構定位**：這堂課站在**資料庫儲存引擎（第 23～25 堂 Heap File、B+Tree、LSM-Tree）**、**CPU 硬體最佳化（第 10 堂 Cache Line、第 54 堂 SIMD 向量化）**與**雲端物件儲存（第 64 堂 S3/Ceph）**的交會點，拆解為什麼 PostgreSQL/MySQL 跑億級報表查詢會直接卡死，以及現代分析型引擎（Parquet、Apache Arrow、ClickHouse、DuckDB）如何用列式佈局、高比率壓縮與向量化執行，把數十秒的聚合查詢壓縮到毫秒級。

---

## 一、為什麼 OLTP 資料庫跑報表會卡死？Row-Oriented vs Column-Oriented

假設你的 ERP / SaaS 系統有一張 `orders` 訂單表，累積了 **1 億筆紀錄**，每筆有 40 個欄位（`id`、`tenant_id`、`customer_name`、`shipping_address`、`notes`、`region`、`amount`、`created_at`……），單筆平均 500 bytes，整張表約 **50 GB**。

在傳統關聯式資料庫（PostgreSQL、MySQL InnoDB，第 23 堂）中，資料是以**列（Row-Oriented）**為單位連續存放在 8 KB / 16 KB 的 Page 裡：

- **OLTP 場景（單筆交易）很爽**：查詢或修改「訂單 #10293 的完整資料」時，透過 B+Tree 索引（第 24 堂）找到該 Page，**一次磁碟 I/O** 就能拿到這筆訂單的全部 40 個欄位。
- **OLAP 場景（分析報表）很慘**：當老闆想看「2026 年馬來西亞各區域的總營業額」：

~~~sql
SELECT region, SUM(amount)
FROM orders
WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'
GROUP BY region;
~~~

這個查詢其實只用到 **3 個欄位**（`region`、`amount`、`created_at`），但在 Row-Oriented 儲存下，資料庫必須把整張表 50 GB 的所有 Page 全掃一遍——把完全用不到的 `shipping_address`、`notes`（佔了 90% 空間）全都從磁碟搬進記憶體、再塞進 CPU 的 L1/L2 Cache Line（第 10 堂），造成嚴重的 **I/O 頻寬浪費** 與 **CPU Cache 污染**。

### 列式儲存（Column-Oriented）的逆向思維

列式儲存把整張表「轉置 90 度」，把**同一個欄位的所有值連續存放在一起**：

~~~mermaid
flowchart TB
  subgraph Row["Row-Oriented (PostgreSQL / MySQL)"]
    direction LR
    R1["Row 1: id=1 | region=MY | amount=120 | addr=..."]
    R2["Row 2: id=2 | region=SG | amount=350 | addr=..."]
    R3["Row 3: id=3 | region=MY | amount=80 | addr=..."]
    R1 --- R2 --- R3
  end

  subgraph Col["Column-Oriented (Parquet / ClickHouse / DuckDB)"]
    direction TB
    C1["Column id:     [1, 2, 3, ...]"]
    C2["Column region: [MY, SG, MY, ...]  <-- 只讀這幾條"]
    C3["Column amount: [120, 350, 80, ...] <-- 連續記憶體，SIMD 直接加總"]
    C4["Column addr:   ['JB...', 'SG...', ...] (完全跳過不讀!)"]
  end
~~~

這個看似簡單的排列改變，立刻帶來三大紅利：
1. **欄位裁剪（Projection Pushdown）**：查詢只讀 `region`、`amount`、`created_at` 三條欄位，磁碟讀取量直接從 50 GB 砍到 **3 GB（少讀 94%）**。
2. **極致壓縮率**：同一欄位型別完全相同、重複值極多，壓縮比輕鬆達到 **5x～20x**，實際從磁碟讀進來的可能只剩 **300～500 MB**。
3. **CPU Cache 與 SIMD 天作之合**：連續存放的 `int64` / `float64` 陣列，一條 64-byte Cache Line 可以裝 8 個 `amount`，CPU 一條 AVX2/AVX-512 指令就能同時相加 4～8 筆金額（呼應第 54 堂）。

> **代價是什麼？** 修改或新增「單一筆完整資料」變得很慢，因為一筆資料分散在 40 個不同欄位區塊裡，要做 40 次寫入！所以列式儲存天生適合**批次寫入（Append-Only / Bulk Insert）+ 大量讀取分析**，而不適合高頻單筆 `UPDATE`。

---

## 二、為什麼列式資料壓縮率可以高達 10 倍？四大編碼武器

一般人對壓縮的印象是 Gzip / Zstd，但列式格式在交給 Zstd/LZ4 壓縮之前，會先針對欄位特性套用**輕量級編碼（Encoding）**——重點不只是省空間，更是為了**能直接在編碼狀態下查詢（甚至不用完全解壓）**：

1. **字典編碼（Dictionary Encoding）**：
   像 `region`（`"MY"`, `"SG"`, `"ID"`）或 `status`（`"PAID"`, `"PENDING"`）這種低基數（Low Cardinality）字串欄位，建立一張字典表 `{0: "MY", 1: "SG", 2: "ID"}`，原本每筆佔好幾個 bytes 的字串全變成小整數 `[0, 1, 0, 0, 2]`。過濾 `region = 'MY'` 時，引擎直接查字典拿到 `0`，然後比對整數陣列，連字串比對都省了。
2. **游程編碼（RLE, Run-Length Encoding）**：
   如果資料事先按 `region` 或 `created_at` 排序，連續出現 50,000 次的 `0`（代表 `"MY"`）直接存成一對 `(值=0, 次數=50000)`，從 200 KB 縮成 **8 bytes**！這也是為什麼 ClickHouse 與 Parquet 都極度重視**排序鍵（ORDER BY / Sort Key）**。
3. **差值編碼（Delta Encoding）**：
   遞增的時間戳 `[1766188800, 1766188802, 1766188805, 1766188806]` 或自增 ID，原本每個要 8 bytes，改成存差值 `[1766188800, +2, +3, +1]`，數字瞬間變極小。
4. **位元打包（Bit-Packing）**：
   經過字典或差值編碼後，如果這批數字最大值不超過 7（只需要 3 bits 就能表示），就不要浪費 32 bits（4 bytes）存一個整數，直接把 8 個數字緊密塞進 3 bytes 裡。

---

## 三、Apache Parquet 檔案解剖：資料湖與 S3 上的列式標準

當你把歷史報表或日誌存到 AWS S3 / Cloudflare R2（第 64 堂物件儲存）時，**Apache Parquet** 是業界的標準檔案格式。它並不是「純列式」，而是**混合分層結構（PAX 模型：先水平切大塊，塊內再垂直切欄位）**：

~~~mermaid
flowchart TB
  subgraph File["orders_2026.parquet (存於 S3 / 本地磁碟)"]
    direction TB
    RG1["Row Group 1 (例如 100 萬筆, ~128 MB)<br/>├─ Col Chunk: created_at (Pages)<br/>├─ Col Chunk: region (Pages)<br/>└─ Col Chunk: amount (Pages)"]
    RG2["Row Group 2 (100 萬筆, ~128 MB)<br/>├─ Col Chunk: created_at<br/>├─ Col Chunk: region<br/>└─ Col Chunk: amount"]
    Footer["File Footer (檔案尾端 Metadata)<br/>• Schema 定義<br/>• 每個 Row Group / Column Chunk 的 Byte Offset<br/>• Min / Max 統計值 (Zone Maps) 與 Bloom Filter"]
  end

  Query["查詢: WHERE created_at >= '2026-12-01'"] -->|"1. 先用 HTTP Range GET 讀 Footer"| Footer
  Footer -->|"RG1 Max='2026-06-30' -> 整塊跳過!"| RG1
  Footer -->|"2. 只下載 RG2 的目標 Column Chunks"| RG2
~~~

### 兩個核心設計巧思：
1. **Metadata 放在檔案尾端（Footer）**：寫入 Parquet 時是一路順序寫出（Append-Only），邊寫邊統計每個 Row Group 的 Min/Max，全部寫完再把 Footer 補在檔尾。讀取時引擎先用一次 **S3 HTTP Range Request** 讀取檔尾最後幾十 KB，拿到整份檔案的地圖。
2. **謂詞下推（Predicate Pushdown）與 Zone Maps**：
   Footer 記錄了每個 Row Group 每個欄位的 `Min` / `Max`。如果查詢條件是 `WHERE created_at >= '2026-12-01'`，引擎一看 Row Group 1 的 `Max(created_at) = '2026-06-30'`，**直接整塊跳過，連網路下載都不必**！如果再搭配針對高基數 ID（如 `order_id`）的 **Bloom Filter**，精確點查也能跳過絕大多數無關的 Row Group。

> **實務陷阱**：Row Group 切太小（例如每檔只有 1 MB、几百筆）會導致大量 S3 小檔案請求（List/GET 延遲爆炸）且壓縮率差；切太大（例如 2 GB）會降低跳過粒度與記憶體壓力。業界經驗值通常是 **單一 Row Group 128 MB～512 MB**（約數十萬到數百萬筆）。

---

## 四、向量化執行與 Apache Arrow：把 CPU 榨乾的記憶體引擎

光有磁碟上的列式格式還不夠。如果引擎把資料讀進記憶體後，依然用傳統資料庫的 **Volcano 火山模型（Tuple-at-a-time）**——每處理一筆 Row 就呼叫一次 `next()` 虛擬函式、做一次 `if` 判斷——那 CPU 光是在函式呼叫開銷與分支預測失敗（Branch Misprediction）上就會浪費掉 80% 的時間。

### 1. 向量化執行（Vectorized Execution）
現代 OLAP 引擎（DuckDB、ClickHouse、Velox、DataFusion）把執行單位從「1 筆 Row」改成「**1 個 Vector（批次陣列，通常 1,024～4,096 個值）**」：
- 一個 `for` 迴圈緊密掃過 2,048 個連續的 `double`，完全沒有虛擬函式分派。
- 大小剛好塞進 CPU **L1 / L2 Cache**（例如 2,048 × 8 bytes = 16 KB，遠小於常見 32～48 KB 的 L1d Cache），避免反覆存取主記憶體。
- 編譯器（或手寫 Intrinsics）自動展開成 **SIMD 指令**（第 54 堂），單核每秒就能掃描數億筆數值。

### 2. Apache Arrow：記憶體中的列式通用語言
Parquet 解決了「磁碟上怎麼存」，**Apache Arrow** 解決的則是「**記憶體裡怎麼排**」。
過去跨系統傳資料（例如 Go 服務從資料庫撈 100 萬筆資料，丟給 Python Pandas 或 ML 模型分析）常要用 JSON、CSV 或 Protobuf（第 22 堂）反覆序列化與反序列化，CPU 全耗在格式轉換上。

Arrow 定義了一套**跨語言統一的記憶體列式佈局**（連續數值 Buffer + 獨立的 Validity Bitmap 標記 NULL）：
- DuckDB、ClickHouse、Spark、Polars、Go（`apache/arrow-go`）、C#（`Apache.Arrow`）都認得同一塊記憶體。
- 透過 **Arrow C Data Interface** 或 **Arrow Flight（基於 gRPC）**，資料在行程內可以直接傳指標達成 **Zero-Copy（零拷貝）**，跨網路傳輸也免去逐列解析的負擔。

---

## 五、兩大當紅 OLAP 引擎對決：ClickHouse vs DuckDB

理解了列式儲存、壓縮與向量化後，你就能一眼看穿目前開發圈最火的兩套 OLAP 引擎各自的定位：

| 維度 | ClickHouse | DuckDB |
| :--- | :--- | :--- |
| **定位** | 獨立部署的分散式 OLAP 資料庫伺服器 | **嵌入式（In-Process）** OLAP 引擎（「分析界的 SQLite」） |
| **儲存核心** | **MergeTree 家族**（類 LSM-Tree，不可變排序 Parts 背景合併） | 自有單檔列式格式 + **直接免匯入查詢 Parquet / CSV / JSON / S3** |
| **索引機制** | **稀疏主鍵索引（Sparse Primary Index）**（每 8,192 列才存 1 筆索引） | Zone Maps（Min/Max）+ ART 索引 |
| **典型規模** | TB ～ PB 級、高併發即時寫入與多租戶儀表板 | GB ～ 數 TB（單機多核 + 物件儲存）、資料科學 / BI / 邊緣分析 |
| **維運成本** | 需管理叢集、Keeper（類 Raft 協調）、分片與磁碟 | **零維運**，直接作為 Library 嵌入 Go / C# / Python 程式 |

### ClickHouse 的殺手鐧：MergeTree 與稀疏索引
ClickHouse 最核心的儲存引擎叫 `MergeTree`，概念很像第 25 堂的 **LSM-Tree**：
- 每批寫入會排序後直接寫成一個不可變的 **Part** 目錄（內含各欄位的壓縮檔），背景再把多個小 Parts 非同步合併（Merge）成大 Part。
- **為什麼不用 B+Tree 索引？** 10 億筆資料的 B+Tree 光索引本身就要幾十 GB 記憶體。ClickHouse 改用**稀疏索引**：把排好序的資料每 **8,192 筆切為一個 Granule（顆粒）**，索引只記錄**每個 Granule 第一筆的主鍵值**。10 億筆資料只剩約 **12 萬筆索引項目**，區區幾 MB 就能常駐記憶體！查詢時先用二分搜尋鎖定目標 Granule，再整顆讀進來做向量化過濾。

~~~sql
-- ClickHouse 典型建表：ORDER BY 同時決定磁碟排序、RLE 壓縮率與稀疏索引！
CREATE TABLE orders_analytics (
    tenant_id   LowCardinality(String), -- 強制字典編碼
    created_at  DateTime,
    region      LowCardinality(String),
    amount      Decimal64(2)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(created_at)       -- 按月分區，方便 TTL 整月秒刪舊資料
ORDER BY (tenant_id, created_at, region); -- 最常過濾的租戶與時間放最前面
~~~

### DuckDB 的殺手鐧：單機榨乾多核 + 直接查 S3 Parquet
很多人以為跑 50 GB 資料一定要架 Spark 叢集（第 57 堂），但現代單台雲端主機（16 cores、64 GB RAM、NVMe SSD）加上 DuckDB 的向量化引擎，**常常比跨網路 Shuffle 的小型 Spark 叢集還快 5～10 倍**，且完全不用養額外的 DB Server：

~~~mermaid
flowchart LR
  PG["OLTP: PostgreSQL<br/>(ERP 即時交易)"] -->|"定時匯出 / CDC<br/>轉成 Parquet"| S3["S3 / Cloudflare R2<br/>(按月分區 Parquet 檔)"]
  S3 -->|"Range GET +<br/>Zone Map 跳過"| Duck["Go / C# 報表服務<br/>內嵌 DuckDB"]
  Duck -->|"Arrow Zero-Copy /<br/>秒級聚合結果"| API["管理員儀表板 API"]
~~~

在 C#（`DuckDB.NET.Data.Full`）或 Go（`github.com/marcboeker/go-duckdb`）裡，你甚至可以直接對遠端物件儲存下 SQL，不必先把檔案全部下載回來：

~~~sql
-- DuckDB 直接查詢 Cloudflare R2 / S3 上的 Parquet，自動套用 Projection & Predicate Pushdown
SELECT region, SUM(amount) AS total_sales, COUNT(*) AS order_cnt
FROM read_parquet('s3://erp-analytics/orders/2026/*.parquet')
WHERE tenant_id = 'T001' AND created_at >= '2026-10-01'
GROUP BY region
ORDER BY total_sales DESC;
~~~

---

## 六、連結 C# / Go / Docker / 雲端實務避坑清單

1. **ClickHouse 的頭號大忌：千萬別逐筆 `INSERT`！**
   因為每次 `INSERT` 都會產生一個新的不可變 Part 目錄，如果你在 Go/C# API 裡收到一筆訂單就同步 `INSERT` 一筆進 ClickHouse，每秒幾百個小 Parts 會瞬間把背景 Merge 拖垮並報錯 `Too many parts`。實務上必須**批次累積（例如每秒或每 10,000 筆寫一次）**、透過 Kafka（第 59 堂）緩衝，或啟用 ClickHouse 的 `async_insert = 1` 讓伺服器端幫你合併批次。
2. **選型黃金法則（別過度設計）**：
   - **資料量 < 數千萬筆、查詢不複雜**：留在 PostgreSQL 加好複合索引、Partial Index 或定期刷新 Materialized View 就夠了，別多養一套系統。
   - **中小型 SaaS / ERP 的離線報表、對帳匯出、資料湖查詢（GB～數 TB）**：把冷資料定時匯出成 Parquet 放 Cloudflare R2 / S3（幾乎免流量費），在 Go / C# Worker 裡**嵌入 DuckDB** 直接查，維運成本趨近於零。
   - **高併發多租戶即時分析儀表板、大量日誌/埋點即時寫入（TB～PB 級）**：上 **ClickHouse**（或託管版 ClickHouse Cloud），善用 `LowCardinality` 與合適的 `ORDER BY` 排序鍵。
3. **Docker 容器內的記憶體陷阱**：
   DuckDB 與 ClickHouse 都會 aggressively 使用記憶體來做 Hash Join / 聚合加速。在 Docker 容器裡跑 DuckDB 時，務必明確設定 `SET memory_limit = '2GB';` 與 `SET temp_directory = '/tmp/duckdb_spill';`（允許超出記憶體時自動 **Out-of-Core Spill 到磁碟**），否則一遇到巨型 `GROUP BY` 很容易直接觸發 Linux cgroup **OOM Killer**（呼應第 12 堂）把整個 Go/C# 服務一起殺掉！

---

## 本堂小測驗

1. **Parquet 查詢加速與小檔案陷阱**：
   - (a) 假設你在 S3 上存了一份 10 GB、包含 50 個欄位的 `events.parquet` 檔案（內含 80 個 Row Groups，資料已按 `event_time` 排序）。當 DuckDB 執行 `SELECT user_id, COUNT(*) FROM 's3://.../events.parquet' WHERE event_time >= '2026-12-19' GROUP BY user_id` 時，只下載了不到 150 MB 的資料就跑完結果。請用 **Footer、Projection Pushdown 與 Predicate Pushdown（Zone Maps）** 解釋它怎麼辦到的。
   - (b) 如果上游管線改成「每 10 秒就寫出一個 50 KB 的 Parquet 檔到 S3」，累積一個月變成 25 萬個小檔，會造成哪些效能災難？
2. **ClickHouse `ORDER BY` 與「Too many parts」**：
   - (a) 在 ClickHouse 的 `MergeTree` 建表語法裡，為什麼把 `ORDER BY (tenant_id, created_at)` 改成 `ORDER BY (created_at, tenant_id)` 會讓單一租戶查自己三個月報表的速度大幅變慢，甚至連磁碟佔用空間都可能變大？
   - (b) 為什麼 ClickHouse 強烈禁止應用程式在迴圈裡逐筆 `INSERT`，應該怎麼改寫寫入架構？
3. **向量化執行與 Apache Arrow**：
   為什麼現代 OLAP 引擎（DuckDB、ClickHouse）捨棄傳統資料庫的「一次一筆 Row（Volcano 模型）」，改用「一次處理 2,048 個值的向量化執行」？如果今天你的 Go 服務要把查詢出來的 500 萬筆分析資料交給另一個元件做進一步處理，使用 **Apache Arrow** 相比 JSON 序列化省下了什麼底層開銷？

<details><summary>參考答案</summary>

1. **Parquet 查詢加速與小檔案陷阱**：
   - **(a)** 三個機制聯手省下超過 98% 流量：
     1. **先讀 Footer**：DuckDB 先發一次極小的 S3 HTTP Range GET 讀取檔尾 Metadata，取得每個 Row Group 的欄位偏移量與 Min/Max 統計值。
     2. **Predicate Pushdown（Zone Maps）**：因為資料按 `event_time` 排序，Footer 顯示前 78 個 Row Group 的 `Max(event_time)` 都小於 `2026-12-19`，引擎直接整塊跳過完全不下載。
     3. **Projection Pushdown**：在剩下的 2 個 Row Group 裡，只下載查詢需要的 `event_time` 與 `user_id` 這 2 個 Column Chunks（其他 48 個欄位完全跳過），再加上列式高壓縮率，最終下載量不到 150 MB。
   - **(b)** 「小檔案問題（Small File Problem）」會造成三重災難：第一，查詢要先對 S3 列出並發起數十萬次 HTTP `GET` 讀取每個檔案的 Footer，**網路 RTT 延遲與 S3 API 費用直接爆炸**；第二，每個 50 KB 檔案裡只有幾百筆資料，**字典編碼與 RLE 幾乎沒有重複樣本可壓縮**，空間暴增；第三，Zone Maps 統計粒度過度破碎，且無法發揮向量化批次掃描的連續 I/O 優勢。實務上需透過定期合併（Compaction）把小檔整合成 128 MB～512 MB 的大 Parquet 檔。
2. **ClickHouse `ORDER BY` 與「Too many parts」**：
   - **(a)** 兩個原因：
     1. **稀疏主鍵索引失效**：`MergeTree` 的稀疏索引遵守**最左前綴原則**。當 `created_at` 排在第一欄時，某單一租戶 `T001` 在三個月內的資料會分散在幾乎所有時間區段的 Granule 裡，稀疏索引無法幫你跳過其他租戶的 Granule，迫使引擎掃描整個三個月的全量資料。
     2. **壓縮率下降**：當 `tenant_id` 在最前面時，同一個租戶的資料緊密相鄰，`tenant_id`（以及該租戶常見的區域、幣別等欄位）能被 **RLE** 極度壓縮；改成 `created_at` 在前會打散同一租戶的資料，降低連續重複度，使壓縮後體積變大。
   - **(b)** `MergeTree` 類似 LSM-Tree，每次 `INSERT` 都會在磁碟上獨立生成一個不可變的 **Part**（含多個欄位壓縮檔與索引檔），再靠背景執行緒合併。高頻逐筆 `INSERT` 會瞬間製造出數千個極小 Parts，讓背景 Merge 來不及消化，進而觸發保護機制拋出 `Too many parts` 拒絕寫入。正確做法是**在應用程式端累積批次（每批數千～數萬筆或每 1～5 秒刷寫一次）**、透過 **Kafka** 非同步批次消費寫入，或啟用 ClickHouse 的 **`async_insert`** 由伺服器端自動緩衝成批次寫入。
3. **向量化執行與 Apache Arrow**：
   - **向量化執行的優勢**：傳統 Volcano 模型每處理 1 筆 Row 就要做一次虛擬函式呼叫（`next()`）與條件分支判斷，指令快取與分支預測開銷極大；向量化執行一次把 2,048 個同型別數值放進連續陣列，體積剛好能常駐 CPU **L1/L2 Cache**，透過緊密迴圈把函式分派成本攤提掉 2,000 倍，還能讓 CPU 直接用 **SIMD 指令**（AVX2/AVX-512）單指令同時運算多個數值。
   - **Apache Arrow 省下的開銷**：JSON 是文字且逐列交錯的格式，傳輸 500 萬筆資料需要大量 CPU 把二進位整數/浮點數轉成 ASCII 字串、重複寫入 500 萬次欄位名稱 Key，接收端再逐字解析並重新分配大量記憶體物件（還會給 Go/C# GC 帶來巨大壓力）。Apache Arrow 定義了跨語言一致的**記憶體列式二進位佈局**，同行程內可直接透過指標達成 **Zero-Copy（零拷貝、零解析）**，跨行程傳輸也能直接以原始數值陣列搬運並立刻送進 SIMD 引擎運算。

</details>
