# 第 96 堂：資料湖倉一體（Lakehouse：Apache Iceberg、Delta Lake、ACID Metadata 與 Time Travel）

> **整體架構定位**：這堂課橫跨**物件儲存（第 64 堂 S3 不可變性與 Conditional Writes）**、**列式儲存（第 88 堂 Parquet / Arrow / DuckDB）**、**資料庫核心（第 26 堂 WAL/Checkpoint、第 28 堂 ACID、第 31 堂 MVCC、第 35 堂分區）**與**變更資料擷取（第 89 堂 CDC / Debezium）**，回答一個所有資料平台與中型 SaaS 團隊長大後都會碰到的問題：**「能不能直接把資料廉價地存在 S3 物件儲存上，同時又像關聯式資料庫一樣支援 ACID 交易、安全並發寫入、毫秒級過濾與時光回溯？」**

---

## 0. 先公布第 95 堂小測驗重點解答

1. **隔離邊界與憑證外洩除錯**：
   - **(a) 高危風險**：① **System Prompt 不是安全邊界**，惡意 Excel 內藏的間接 Prompt Injection 可覆蓋文字禁止規則；② **掛載 `/var/run/docker.sock` 等於交出宿主機 root**，容器內可直接呼叫 Docker API 起 `--privileged -v /:/host` 容器接管整台機器；③ **沙盒內有真實 `OPENAI_API_KEY` 又開外網**，一段 `os.environ` + HTTP POST 就能偷走金鑰；④ 普通 Docker 共享 Linux Kernel 且若未設 `--pids-limit`／`--memory`／逾時，還有核心逃逸與資源耗盡風險。
   - **(b) 替代架構**：拔掉 `docker.sock`；改用 **gVisor（如 GCP Cloud Run）或託管 MicroVM 沙盒（如 E2B / Modal）**，預裝套件並預設封鎖任意外連（只放行白名單）；沙盒內**不放任何真實 API Key**，由外層 **Credential Injection Proxy** 驗證授權後才注入憑證轉發；並加上 CPU／記憶體／PIDs／逾時限制。

2. **MCP 傳輸層、除錯與 Context 成本**：
   - **(a)** `stdio` Transport 把 `stdin` / `stdout` 當成 **JSON-RPC 2.0 協議通道**，`fmt.Println(...)` 混進去的純文字會弄壞 JSON 格式。**修法**：所有日誌改寫到 **`stderr`**（如 `log.New(os.Stderr, ...)`）或獨立檔案，保持 `stdout` 100% 純淨。
   - **(b)** ① **Tool Schema 膨脹（Context Tax）**：180 個工具定義每回合吃掉大量 tokens，又貴又容易選錯工具 → 改用**動態工具載入 / Tool Search** 或拆分專職 Sub-agent。② **KV Prefix Cache 100% 失效**：秒級時間戳放在 System Prompt 第一行，讓每步前綴都變了 → 把固定 System Prompt 與工具定義放最前面不動（Append-only），時間戳移到尾端最新訊息或改由工具按需查詢。

3. **Agent Harness 的狀態管理與斷點續跑**：
   - **① 工具輸出 Offloading**：不把 300 KB PDF 文字或 5,000 筆 SQL 直接塞進對話歷史；先落盤到暫存檔或物件儲存，只回傳路徑、總筆數、欄位摘要與樣本，讓 Agent 分頁或搜尋讀取。
   - **② 跨 4 小時暫停與恢復**：透過 **Append-only Checkpoint / Durable Execution（如 Temporal 或資料庫事件日誌）** 保存對話狀態、草稿 ID 與待審工具呼叫後釋放記憶體；核准後（或崩潰重啟後）直接從 Checkpoint 續跑，不重跑前面已完成的步驟。
   - **③ 付款工具重試安全**：強制掛上 **Approval Gate**，並帶入由採購草稿 ID 衍生的確定性 **Idempotency Key（冪等鍵）**，確保逾時重試也只會扣款一次。

---

## 一、為什麼需要 Lakehouse？（Data Warehouse 與 Data Lake 的兩難）

在資料分析架構演進裡，工程團隊一直卡在兩難之中：

| 比較面向 | 傳統 Data Warehouse（如 BigQuery、Snowflake、ClickHouse） | 傳統 Data Lake（S3 + 一堆 CSV/Parquet） | Lakehouse（Iceberg / Delta Lake） |
|---|---|---|---|
| **儲存成本** | 較高（儲存與算力往往綁定或加價） | **極低**（S3 / R2 / GCS，每 GB 幾美分） | **極低**（直接放在 S3 / R2 / GCS） |
| **開放格式** | 多為封閉內部格式，容易鎖定廠商 | 開放（Parquet / ORC），誰都能讀 | 開放（Parquet + 公開中繼資料規格） |
| **ACID 交易與並發寫入** | 支援 | **沒有**（寫一半會被讀到、覆寫撞車） | **支援**（Snapshot 隔離、OCC 原子提交） |
| **UPDATE / DELETE / Schema 演進** | 支援 | 極痛苦（整包目錄砍掉重寫） | **原生支援**（欄位改名、型別擴展、列級刪除） |
| **查詢速度與剪枝** | 快 | 靠資料夾 `LIST` + 手動分區，容易變慢 | **快**（靠 Metadata 跳過 99% 無關檔案） |

### 為什麼直接把 Parquet 丟上 S3 會出事？

別忘了第 64 堂講過的重點：**S3 / R2 不是 POSIX 檔案系統**。如果在上面「裸寫」Parquet，立刻會撞上三個經典問題：

1. **沒有原子改名與多檔交易**：傳統 ETL 寫 100 個 Parquet 檔，寫到第 47 個時 Pod OOM 崩潰。這時分析查詢跑進來，會看到「寫一半的髒資料」；更慘的是你沒辦法一口氣原子地把「舊版 100 個檔」換成「新版 100 個檔」。
2. **`LIST` 操作又慢又貴**：S3 根本沒有「資料夾」概念，只是 flat key-value。如果你的資料夾分了 `year=2026/month=12/day=22/`，查詢前光 `LISTObjectsV2` 掃幾十萬個物件就花掉好幾秒，還得付 API 費用。
3. **改欄位或刪單筆資料是噩夢**：GDPR 要求刪除某一位客戶的資料，或業務要改欄位名稱，裸 Parquet 只能寫腳本把整批歷史檔重新讀取、修改、覆寫，期間還不敢讓別人查。

**Lakehouse（資料湖倉一體）的核心想法一句話就能講完**：
> **底層照樣放不可變的 Parquet 檔案在便宜的 S3 上；上面再疊一層「資料庫等級的 ACID 中繼資料層」，讓所有寫入都變成「先寫好新檔，再原子切換指標」。**

---

## 二、Apache Iceberg 的核心結構：三層中繼資料樹

**Apache Iceberg**（最初由 Netflix 開發、解決 Hive 表規模爆炸痛點）是目前開放式 Lakehouse 最核心的標準。它的設計非常像我們第 24 堂學過的 **B+Tree 索引思路**——把龐大的檔案清單折成一棵扁平、不可變、每一層都帶統計摘要的樹。

~~~mermaid
flowchart TD
    CAT["Catalog (原子指標 CAS)<br/>current: v2.metadata.json"]
    M2["Metadata File<br/>v2.metadata.json<br/>Schema / Partition Spec / Snapshots"]
    ML2["Manifest List (Avro)<br/>snap-200.avro<br/>各 Manifest 的分區 min/max 摘要"]
    MF1["Manifest File 1 (Avro)<br/>m1.avro<br/>Data File 路徑 + 欄位 min/max + null count"]
    MF2["Manifest File 2 (Avro)<br/>m2.avro<br/>(可整包跳過!)"]
    DF1["part-001.parquet<br/>(不可變)"]
    DF2["part-002.parquet<br/>(不可變)"]
    DF3["part-003.parquet<br/>(不可變)"]

    CAT --> M2
    M2 --> ML2
    ML2 --> MF1
    ML2 --> MF2
    MF1 --> DF1
    MF1 --> DF2
    MF2 --> DF3
~~~

由上到下每一層都在做一件事：

1. **Catalog（唯一的「可變狀態」）**：
   - 可以是 AWS Glue、PostgreSQL/JDBC 表、或 Iceberg REST Catalog（如 Polaris / Cloudflare R2 Data Catalog）。
   - 它只存一行關鍵映射：**「`orders` 這張表目前指向 `v2.metadata.json`」**。
   - **真正的原子提交就發生在這裡**——透過資料庫交易或 S3 Conditional Write，做一次 Compare-And-Swap（CAS）：只有目前指標還是 `v1` 時，才允許換成 `v2`。
2. **Metadata File（`vN.metadata.json`，不可變）**：
   - 記錄整張表的**所有歷史版本清單（Snapshots）**、Schema 演化紀錄、Partition Spec（怎麼分區）。
   - `v2` 會繼承 `v1` 的舊 Snapshot 列表，並多加一個 `snap-200`。
3. **Manifest List（`snap-*.avro`，不可變）**：
   - 代表「某一個時間點（Snapshot）整張表的完整檔案目錄」。
   - 它不直接列幾百萬個 Parquet 檔，而是列幾十到幾百個 **Manifest File**，並附上每個 Manifest 的**分區範圍摘要**（例如 `date: 2026-12-01 ~ 2026-12-07`）。
4. **Manifest File（`m*.avro`，不可變）**：
   - 真正列出每個 Parquet 資料檔（或 Delete File）的 S3 路徑、筆數、大小，以及**關鍵欄位的統計值（min / max / null_count / lower_bound / upper_bound）**。
5. **Data Files（`*.parquet`，不可變）**：
   - 一旦寫入 S3 就永遠不原地修改！想查舊資料？只要舊 Snapshot 還留著指標，舊檔就還在。

### 查詢時怎麼變快？兩級 Metadata Pruning（剪枝）

假設你有 1 億筆發票（5 萬個 Parquet 檔），執行：

```sql
SELECT SUM(amount) FROM invoices
WHERE issued_at >= '2026-12-20' AND customer_id = 4208;
```

- **裸 Parquet + Hive**：要先打 S3 `LIST` 掃目錄，再一個個打開 Parquet Footer 讀統計資訊。
- **Iceberg**：
  1. 讀 `Catalog -> v2.metadata.json -> snap-200.avro`（幾 KB），看到 `m1.avro` 的 `issued_at` 範圍是 `2026-01 ~ 2026-11`，**直接整包跳過**，連 `m1.avro` 都不用下載！
  2. 只下載涵蓋 `2026-12` 的 `m2.avro`，在本地記憶體比對每個 Parquet 的 `customer_id` min/max，發現只有 **2 個 Parquet 檔**可能包含 `4208`。
  3. 最後總共只向 S3 發出 **2 次範圍讀取（Range GET）**，完全不用 `LIST` 目錄！

---

## 三、Delta Lake 的 `_delta_log`：另一個思路

與 Iceberg 並列兩大巨頭的是 Databricks 主導的 **Delta Lake**。如果你懂第 26 堂資料庫的 **WAL（Write-Ahead Log）＋ Checkpoint**，那你 30 秒就能看懂 Delta Lake：

```text
s3://bucket/invoices/
├── _delta_log/
│   ├── 00000000000000000000.json        # commit 0: add part-1.parquet
│   ├── 00000000000000000001.json        # commit 1: add part-2.parquet, remove part-1.parquet
│   ├── ...
│   ├── 00000000000000000010.checkpoint.parquet  # 每 10 次提交打一張快照加速重播!
│   └── 00000000000000000011.json
├── part-1.parquet
└── part-2.parquet
```

- 每次寫入都往 `_delta_log/` 寫一個**依序遞增編號**的 JSON 檔案，記錄這次交易做了哪些 `add` / `remove` / `metaData` 動作。
- 為了避免重播 10,000 個 JSON 太慢，Delta 每隔 N 筆（預設 10）把目前所有有效檔案狀態壓縮存成一張 **Checkpoint Parquet** 檔（跟 PostgreSQL Checkpoint 一模一樣！）。
- **怎麼保證並發寫入不撞號？** 直接利用 **S3 2024 年推出的原生 Conditional Write（`If-None-Match: *`）**（或 DynamoDB / Unity Catalog 協調），兩個人同時搶 `000011.json`，只有一個能成功，失敗的回去重讀最新 log 再重試！

### Apache Iceberg vs Delta Lake 對比

| 比較項目 | Apache Iceberg | Delta Lake |
|---|---|---|
| **中繼資料結構** | **Snapshot 樹狀結構**（Metadata JSON → Manifest List → Manifest） | **有序事件日誌**（`_delta_log/*.json` + Checkpoint Parquet） |
| **原子提交依據** | Catalog 指標 CAS（JDBC / REST / Glue） | 目錄內 JSON 檔案的原子新增（Conditional PUT / 協調服務） |
| **跨多表 / Catalog 管理** | 原生設計就以 Catalog 為中心 | 早期為單表目錄，後來補上 Unity Catalog |
| **Hidden Partitioning** | **原生一等公民**（查詢不用手動寫分區欄位） | 傳統需指定分區欄位，新版推出 Liquid Clustering |
| **Schema 演進** | 靠穩定的 **Column ID**，改名/移位/刪除超安全 | 支援欄位對應模式（Column Mapping Mode） |
| **生態系勢力** | AWS（Athena / S3 Tables）、Snowflake、BigQuery、Cloudflare R2、DuckDB、Trino、Spark 全面支援 | Databricks、Spark、Microsoft Fabric、DuckDB、Polars 深度整合 |

> **實務小觀察**：兩者技術正在快速趨同（例如 Delta UniForm 可以同時輸出 Iceberg metadata 給別人讀）。如果是**從零自建開放平台、想接 AWS S3 Tables / R2 / DuckDB / Athena / Snowflake**，目前業界預設優先選 **Apache Iceberg**。

---

## 四、並發寫入怎麼不互相覆蓋？樂觀並行控制（OCC）

假設你的 Go 排程器（Writer A）每分鐘把新訂單寫進 Iceberg，同時另一台 C# 後台批次服務（Writer B）正在補寫昨天的對帳資料。兩個人都沒有搶「全域寫入鎖」，那怎麼保證資料不會被覆蓋掉？

答案是第 28/31 堂提過的 **OCC（Optimistic Concurrency Control，樂觀並行控制）**：

~~~mermaid
sequenceDiagram
    participant A as Writer A (新訂單)
    participant B as Writer B (補對帳)
    participant S3 as S3 Object Storage
    participant Cat as Iceberg Catalog (CAS)

    A->>Cat: 讀取目前指標 -> v1 (S1)
    B->>Cat: 讀取目前指標 -> v1 (S1)

    par 各自並行上傳不可變檔案 (不鎖表!)
        A->>S3: PUT data-a.parquet, mA.avro, v2.metadata.json
        B->>S3: PUT data-b.parquet, mB.avro, v2-b.metadata.json
    end

    A->>Cat: CAS(expected: v1, new: v2.metadata.json)
    Cat-->>A: 成功! 目前指標 = v2 (S2)

    B->>Cat: CAS(expected: v1, new: v2-b.metadata.json)
    Cat-->>B: 失敗! 目前指標已經是 v2

    Note over B: 衝突檢查與合併<br/>A 寫今天, B 寫昨天 -> 無檔案衝突!
    B->>Cat: 重讀 v2 (S2)
    B->>S3: 基於 S2 產生合併後 v3.metadata.json (保留 mA + 加上 mB)
    B->>Cat: CAS(expected: v2, new: v3.metadata.json)
    Cat-->>B: 成功! 目前指標 = v3 (S3)
~~~

注意這個設計有多優雅：
1. **重活都在「鎖外」平行做完**：寫幾百 MB 的 Parquet 上傳 S3 完全不擋其他人。
2. **衝突的臨界區極小**：Catalog 上就只做一次幾微秒的指標比對與替換。
3. **重試不需要重寫 Parquet**：Writer B 失敗時，`data-b.parquet` 早已躺在 S3 上了！它只要重新產生輕量的 Metadata JSON（幾 KB）再 CAS 一次就好。只有當兩人**同時 DELETE / UPDATE 同一個資料檔**時，才會真的衝突需要重算該批次。
4. **讀取永遠無鎖（Lock-free Reads）**：讀者一開始拿到 `v1`，不管寫入者怎麼推到 `v2`、`v3`，讀者看到的都是完全一致的 `S1` 快照——這就是標準的 **Snapshot Isolation（MVCC）**！

---

## 五、Lakehouse 的四大超能力

### 1. Time Travel（時光旅行）與零成本回滾
因為舊 Snapshot 與舊 Parquet 都沒被原地改動，只要執行：

```sql
-- 查昨天晚上 23:59 的帳務快照（重現當時報表數字）
SELECT SUM(amount) FROM invoices TIMESTAMP AS OF '2026-12-21 23:59:00';

-- 發現剛才的 ETL 程式寫壞了，1 秒瞬間回滾整張表
CALL system.rollback_to_snapshot('invoices', 100239485712);
```

它根本沒搬動任何資料，只是把 Catalog 指標指回舊的 Snapshot 而已！對金融、發票、對帳系統（例如稽核查帳）來說是救命功能。

### 2. 靠「Column ID」做安全的 Schema Evolution
傳統 CSV/Parquet 最怕「把欄位刪掉，之後又加一個同名欄位」，舊檔案裡的資料會莫名其妙張冠李戴。
Iceberg 給每個欄位配一個**永遠不重複的整數 `field-id`**（類似 Protobuf 的 field number！連結第 22 堂）：
- `customer_name`（`id=3`）改名為 `buyer_name`：對照表改一下就好，歷史 Parquet 檔**一個位元組都不用重寫**。
- 刪除 `temp_note`（`id=7`）後，再新增一個同名 `temp_note`：新欄位會拿到 `id=8`，查詢時不會誤讀到舊資料。
- 型別從 `int` 擴展成 `long`、`float` 擴展成 `double` 也是安全的 Metadata 變更。

### 3. Hidden Partitioning（隱藏分區）
以前 Hive 的經典坑：你為了查得快，建立一個分區欄位 `event_date`（字串），但原本已經有 `created_at`（timestamp）。**如果前端分析師查詢時忘了額外多寫 `AND event_date = '2026-12-22'`，就會觸發全表掃描把帳單打爆！**

Iceberg 允許直接定義分區轉換函式：`PARTITIONED BY (day(created_at))`。
- 使用者只需要寫 `WHERE created_at >= '2026-12-22'`，Iceberg 引擎**自己會推導出該掃哪個 day partition**。
- 更強的是 **Partition Evolution**：第一年資料少用 `month(created_at)`，第二年資料暴增改成 `day(created_at)`——**舊資料不用重寫！**新舊兩種分區規則同時存在表裡，查詢引擎自動分別剪枝。

### 4. 列級更新與刪除：Copy-on-Write vs Merge-on-Read
既然 Parquet 是不可變的，那 `DELETE FROM users WHERE id = 99` 或 `UPDATE` 怎麼辦？有兩種權衡：

| 策略 | 做法 | 優點 | 缺點 | 適合場景 |
|---|---|---|---|---|
| **Copy-on-Write (CoW)** | 找到含 `id=99` 的整個 Parquet，複製一份不含該列的**新 Parquet**，再換 Manifest 指標 | 讀取極快（不需額外合併） | 寫入放大嚴重（刪 1 列可能重寫 256 MB 檔） | **讀多寫少**、每天整批更新一次 |
| **Merge-on-Read (MoR)** | 不重寫原本大 Parquet，改寫一個極小的 **Delete File**：<br/>• **Position Delete**：記 `(檔名, 第幾列)`<br/>• **Equality Delete**：記 `user_id = 99` | **寫入超快**（適合 CDC 串流即時同步） | 讀取時引擎要把 Delete File 與 Data File 做抗連接過濾，會變慢 | **寫多／近即時 CDC 更新**（搭配定期背景 Compaction） |

---

## 六、避坑指南：維運 Lakehouse 必做的三件事

別以為上了 Iceberg / Delta 就能完全不管：

1. **小檔地獄（Small File Problem）與 Compaction**：
   - 如果你的 Go/Kafka 消費者每 5 秒寫一個 50 KB 的 Parquet 檔，一天就會產生 17,280 個小檔。S3 請求數暴增、Metadata 樹肥大、查詢慢到哭。
   - **解法**：定期跑 **Compaction（Bin-packing）** 工作，把幾千個小檔合併成 **128 MB ～ 512 MB** 的標準大檔，順便把 MoR 累積的 Delete Files 吸收掉。
2. **Snapshot Expiration（過期快照清理）**：
   - 每個 Snapshot 都會拉著舊的 Parquet 檔不放（為了支援 Time Travel）。不定期清理的話，S3 儲存費會越疊越高。
   - **解法**：設定保留策略（例如保留近 7 天或最近 50 個 Snapshots），呼叫 `expire_snapshots` 移除過期指標，再刪除不再被任何 Snapshot 引用的 Parquet 檔。
3. **Orphan Files Cleanup（孤兒檔案清理）**：
   - 寫入程式上傳 `part-x.parquet` 後突然 Crash，來不及提交到 Catalog，這個檔案就變成沒人認識的「孤兒」。
   - **解法**：定期比對 S3 目錄與所有存活 Snapshots 引用的清單，清掉超過安全緩衝期（例如 3 天前，避免誤刪正在寫入中但還沒 Commit 的新檔！）的孤兒檔。

---

## 七、實務連結：不用起 Spark 叢集的輕量 Lakehouse 架構

很多中小團隊或獨立開發者聽到 Lakehouse 就以為要養一整座 Spark / EMR 大叢集。**2026 年完全不需要了！**

對於像 **ERP、POS 交易紀錄、電子發票歷史歸檔、對帳與報表分析**這類中小規模資料（數 GB ～ 數 TB），現在最省錢又強大的做法是：

~~~mermaid
flowchart LR
    PG["PostgreSQL<br/>(OLTP 交易庫)"] -->|"CDC (Debezium)<br/>或每小時增量匯出"| ING["輕量 Go / C# Worker<br/>(寫 Parquet + Commit Iceberg)"]
    ING --> S3["Cloudflare R2 / AWS S3<br/>(零出口費 / 超低價儲存)"]
    CAT["REST Catalog / SQLite / PG<br/>(或 S3 Tables / R2 Data Catalog)"] <-->|"CAS 原子提交"| ING
    S3 --> Q["DuckDB / Trino / Athena<br/>(單機或 Serverless 查詢)"]
    CAT --> Q
    Q --> API["Go / C# 報表 API<br/>(讀分析結果不拖慢 OLTP!)"]
~~~

- **儲存層**：Cloudflare R2（免 Egress 流量費）或 AWS S3（可用原生 **S3 Tables** 自動幫你做 Compaction 與過期清理）。
- **寫入層**：你的 Go / C# 服務在記憶體或本地把一段時間的交易批次壓成較大的 Parquet，透過 Iceberg REST Catalog 提交，天然具備原子性與防重試污染。
- **查詢層**：直接用 **DuckDB** 連上去做 OLAP 查詢（它原生支援 Iceberg metadata 與 Time Travel），跑在一台普通 Docker 容器裡就能秒查幾千萬列，完全不搶線上 PostgreSQL 的 CPU 和 Buffer Pool！

（註：若要處理超大寫入量與即時更新，再接回第 89 堂的 Debezium → Kafka → Flink Sink 寫入 Iceberg 即可，架構可無痛演進。）

---

## 八、進階第六組結業與第七組課綱提案（第 97～102 堂）

恭喜！到第 96 堂為止，我們已經完成了**進階第六組（第 91～96 堂）**：
- 91 工作流引擎與持久化執行（Temporal）
- 92 現代即時通訊底層（WebSocket、SSE、WebRTC、NAT）
- 93 現代密碼學工程實務（AEAD、KMS、信封加密、Passkeys）
- 94 資料庫連線池、代理與零停機 Schema 遷移
- 95 AI Agent 沙盒與工具執行架構（MicroVM、MCP、Context）
- 96 資料湖倉一體（Iceberg、Delta Lake、ACID Metadata、Time Travel）

接下來提議**進階第七組（第 97～102 堂）**，補齊幾塊還沒講到、但跟實務開發高度相關的底層拼圖：

97. **瀏覽器核心與前端渲染底層**：Event Loop、DOM/CSSOM、Layout/Paint/Composite 與 GPU 加速（連結 Blazor/React/Canvas 高效能繪圖）
98. **多租戶 SaaS 隔離與計費系統底層**：Row-Level Security、Pool vs Silo 模型、Usage Metering 與 Double-Entry Ledger（複式記帳，連結 ERP/SaaS 實務）
99. **授權與存取控制引擎**：RBAC、ABAC、ReBAC（Google Zanzibar / OpenFGA）與 Policy-as-Code（OPA）
100. **媒體串流與轉碼底層**：FFmpeg、H.264/H.265/AV1、HLS/DASH 自適應碼率（ABR）與切片分發
101. **現代建置系統、快取與 Monorepo 工程**：Bazel/Nix、內容尋址儲存（CAS）、遠端執行與可重現建置（Reproducible Builds）
102. **AI 模型訓練與分散式運算底層**：反向傳播記憶體帳本、Data/Tensor/Pipeline Parallelism、ZeRO、All-Reduce 與 NCCL/RDMA（與第 66 堂推論系統成對）

如果你想調整順序、換主題或深入某個領域，隨時跟我說；若沒有特別指示，下一堂就從 **第 97 堂：瀏覽器核心與前端渲染底層** 開始！

---

## 九、小測驗（共 3 題，答案將於第 97 堂開頭公布）

1. **為什麼裸 Parquet + S3 不能當資料庫？**：
   團隊把每天的訂單直接用 Go 程式寫成 Parquet 上傳到 `s3://bucket/orders/date=2026-12-22/`。某天遇到兩件事：第一，某批次寫到一半 Pod 被 OOM 殺掉，結果 BI 儀表板查到重複且不完整的金額；第二，為了支援即時性，改成每 10 秒寫一個小檔，兩週後查詢延遲從 1 秒飆到 40 秒。
   - (a) 請用 S3 特性解釋為什麼會「讀到寫一半的資料」，以及改用 Apache Iceberg 後哪一個機制徹底消除這個問題？
   - (b) 「每 10 秒寫一個小檔」引發了什麼經典問題？應該在 Lakehouse 裡搭配哪個維運機制與什麼寫入策略來解決？

2. **OCC 並行提交除錯**：
   兩個並發的 Iceberg 寫入任務同時基於 Snapshot `S1`（指向 `v1.metadata.json`）開始工作：Writer A 寫入 2026-12-22 的新訂單，Writer B 補寫 2026-12-10 的退款紀錄。Writer A 先成功把 Catalog 指標更新成 `v2`（`S2`）。
   - (a) 當 Writer B 試圖做 `CAS(expected: v1, new: v2-b)` 時會發生什麼事？
   - (b) Writer B 在重試前需要**重新把 Parquet 檔案上傳一次 S3** 嗎？為什麼？在什麼情況下（改寫什麼操作）兩者才真的會判定為衝突失敗？

3. **Schema Evolution、Delete 策略與垃圾回收**：
   - (a) 在 Iceberg 表裡，某工程師先刪掉欄位 `note`（假設 `field-id=5`），隔天又加回一個同名欄位 `note`。為什麼歷史資料裡的舊 `note` 內容**不會**突然跑出來污染新查詢？
   - (b) 如果你的系統每天接到 50 萬筆來自 PostgreSQL CDC（Debezium）的單筆 `UPDATE`／`DELETE`，你會選擇 **Copy-on-Write (CoW)** 還是 **Merge-on-Read (MoR)**？代價是什麼，該怎麼補救？
   - (c) 執行 **Orphan Files Cleanup（孤兒檔案清理）** 時，如果工程師圖方便把「安全保留緩衝時間」設成 `0 秒`（只要現在 Catalog 沒引用的檔案通通立刻刪掉），會釀成什麼災難？

<details><summary>參考答案</summary>

1. **為什麼裸 Parquet + S3 不能當資料庫？**：
   - **(a)** S3 是物件儲存而非 POSIX 檔案系統，**不支援多檔案原子提交或目錄原子切換**，BI 查詢透過 `LIST` 會直接看到已經上傳完成但同批次尚未結束的部分檔案。改用 Apache Iceberg 後，所有新 Parquet 檔都在鎖外寫好，**最後才透過 Catalog 的原子指標切換（CAS）一次把整批檔案暴露在新的 Snapshot 中**，讀取端只會看到舊 Snapshot（`v1`）或完整新 Snapshot（`v2`），絕不會看到寫一半的狀態。
   - **(b)** 引發了**小檔地獄（Small File Problem）**：大量小 Parquet 讓 S3 GET 請求次數暴增、Manifest metadata 體積膨脹，讀寫與解壓縮效率大幅下降。解法：① 在寫入端或緩衝層（如 Kafka/Memory batching）拉長批次或累積到數十～數百 MB 再 Flush；② 定期執行 **Compaction（Bin-packing）** 工作，將大量小檔合併成 128～512 MB 的最佳大小，並適時清理過期快照（Snapshot Expiration）。

2. **OCC 並行提交除錯**：
   - **(a)** Catalog 的 Compare-And-Swap 會失敗（回傳目前版本已變為 `v2`，而非預期的 `v1`），防止 Writer B 靜默覆蓋掉 Writer A 剛寫入的新訂單。
   - **(b)** **不需要重傳 Parquet 檔案**，因為那些不可變的資料檔早已成功寫在 S3 上了。Writer B 只需要重新讀取最新 `v2.metadata.json`，檢查發現 A 寫的是 12-22、B 寫的是 12-10（沒有操作同一個資料檔／分區重疊衝突），就在記憶體中產生合併了 A 與 B 的新 `v3.metadata.json`，再執行一次 `CAS(expected: v2, new: v3)` 即可。只有當兩者**修改或刪除了同一批資料檔／重疊的資料範圍**時（例如同時跑 `UPDATE` 或 `DELETE` 影響相同檔案，或衝突檢查規則判斷不安全），才會判定為真正衝突、需要重算重試。

3. **Schema Evolution、Delete 策略與垃圾回收**：
   - **(a)** 因為 Iceberg 追蹤欄位的依據是**全局唯一且永不重用的 `field-id`**（類似 Protobuf tag），而非欄位名稱字串。舊的 `note` 是 `field-id=5`，新加回來的 `note` 會配發新的 `field-id`（例如 `6`），讀取舊 Parquet 檔時找不到 `id=6` 就會安全地回傳 `NULL`，不會誤把 `id=5` 的舊值當成新欄位。
   - **(b)** 應該選 **Merge-on-Read (MoR)**。若用 CoW，50 萬筆分散的更新可能會不斷重寫整顆數百 MB 的 Parquet 檔，造成極嚴重的寫入放大與延遲。MoR 只需寫入極小的 Delete File（Position / Equality Delete）搭配新列，寫入延遲低。**代價是讀取時引擎必須合併刪除紀錄，查詢效能會隨時間衰退**；**補救方式**是定期在背景執行 **Compaction**，把累積的 Delete Files 與基底 Parquet 檔合併重寫為乾淨的新資料檔。
   - **(c)** 這會**誤刪「其他正在並行寫入中、已上傳完 Parquet 到 S3，但還沒完成最後一步 Catalog Commit」的合法新檔案**！當那個 Writer 幾秒後完成 Catalog CAS 提交時，新 Snapshot 指向的 Parquet 已經被刪光，導致查詢立刻報 **FileNotFound（表損壞、資料遺失）**。因此 Orphan Files Cleanup 一定要加上足夠的安全緩衝期（例如只清理建立時間早於 2～3 天且未被任何存活 Snapshot 引用的檔案）。

</details>
