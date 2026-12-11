# 第 72 堂：PostgreSQL 內部實作導讀

> 位置：**進階主題第二組的第六堂，也是最後一堂**。它屬於第三部分「資料庫系統」的總整理：第 23 堂（頁、heap file）、第 24 堂（B+Tree）、第 26 堂（WAL）、第 27 堂（buffer pool）、第 31 堂（MVCC）、第 32 堂（優化器）講的東西，這堂放進一個真實的資料庫裡看。問題是：**你在 Go 或 C# 裡跑一句 UPDATE，PostgreSQL 裡面到底發生了什麼？**

## 0. 先公布第 71 堂測驗答案（完整版在第 71 堂頁面的「參考答案」）

1. **(a)** watermark = 看過的最大事件時間 − 10 秒，依序是 10:00:40、10:00:55、10:00:55、10:01:02、10:01:02。**(b)** 第 4 筆（10:01:12）到達後 watermark 到 10:01:02，超過視窗結尾 10:01:00，視窗觸發，包含 **10:00:50 和 10:00:58**。第 5 筆 10:00:55 是**遲到資料**，預設丟掉，除非設了 allowedLateness 或 side output。
2. 最可能是**某個 partition 閒置**：凌晨沒資料，它的 watermark 停住，下游取所有輸入的**最小值**，整個作業的視窗都不觸發。lag 低是因為資料都讀進來了，只是卡在視窗裡。修法：加 `withIdleness(Duration.ofMinutes(1))`，Source 平行度不要大於 partition 數，並監控 watermark 落後多久。
3. **(a)** Flink 的 exactly-once 只保護**它內部的狀態**。上一個 checkpoint 之後已經寫進 PostgreSQL 的結果，重啟重算後會再寫一次；如果 SQL 是 `amount = amount + ?` 這種累加，就加了兩次。**(b)** 一、**冪等寫入**：以（商店 ID、視窗開始）當主鍵，`INSERT ... ON CONFLICT DO UPDATE SET amount = EXCLUDED.amount`，寫最終值而不是增量。二、**兩階段提交 Sink**：checkpoint 時預提交，成功後才正式提交。第一種最簡單、最常用。

## 1. 全貌：一個連線一個行程

PostgreSQL 用的是**多行程（process）**模型，不是多執行緒（回想第 1 堂）。

~~~mermaid
flowchart TB
  C1[Go 服務 pgx 連線] --> PM[postmaster 主行程]
  C2[C# 服務 Npgsql 連線] --> PM
  PM -->|fork| B1[backend 行程 1]
  PM -->|fork| B2[backend 行程 2]
  B1 --> SB[shared buffers 共享記憶體]
  B2 --> SB
  B1 --> WB[WAL buffers]
  B2 --> WB
  WB --> WW[walwriter] --> WAL[pg_wal 目錄 WAL 檔]
  SB --> BG[background writer 與 checkpointer] --> DATA[base 目錄 資料檔]
  AV[autovacuum workers] --> SB
  WS[WAL sender] --> R[複本 replica]
  WAL --> WS
~~~

- **postmaster**：負責監聽 5432 埠，每來一個連線就 fork 一個 **backend 行程**專門服務它。
- **共享記憶體**：所有 backend 共用 shared buffers（資料頁快取）、WAL buffers、鎖表。
- **背景行程**：checkpointer、background writer、walwriter、autovacuum、WAL sender（串流複寫，第 34 堂）。

**實務重點：連線很貴。** 每個連線是一個行程，要幾 MB 記憶體，fork 也有成本。所以：

- Go 用 `pgxpool`、C# 的 Npgsql 內建連線池，都要設上限；
- 服務一多（例如 Kubernetes 開 50 個 Pod × 每個池 20 條 = 1000 條連線），前面要加 **PgBouncer** 這類連線池代理（transaction pooling 模式）。
- 你在 `docker run postgres` 偶爾看到 `could not resize shared memory segment`，是因為 Docker 預設 `/dev/shm` 只有 64 MB，平行查詢需要更多，要加 `--shm-size=1g`。

## 2. 資料怎麼存：8 KB 的頁和 heap tuple

每張表是一個或多個檔案（每 1 GB 切一個），裡面是一頁一頁的 **8 KB page**，這就是第 23 堂的 heap file。

~~~text
┌──────────────────────────── 8 KB page ────────────────────────────┐
│ Page header (24 bytes，含這頁最後修改的 WAL 位置 LSN)              │
│ Line pointer 1 │ Line pointer 2 │ Line pointer 3 │ → 往後長        │
│                                                                    │
│                       （中間是空閒空間）                           │
│                                                                    │
│                       ← 往前長 │ Tuple 3 │ Tuple 2 │ Tuple 1        │
└────────────────────────────────────────────────────────────────────┘
~~~

- **line pointer**（每個 4 bytes）從前面往後長，**tuple**（一列資料）從後面往前長，中間是空閒空間，這叫 **slotted page**。
- 一列的實體位址叫 **ctid = (頁號, line pointer 編號)**，例如 `(0,3)` 是第 0 頁第 3 個。索引裡存的就是 ctid。
- 每個 tuple 前面有約 23 bytes 的 **tuple header**，最重要的兩個欄位：
  - **xmin**：建立這個版本的交易 ID（XID）；
  - **xmax**：刪除或更新掉這個版本的交易 ID（0 表示還活著）。
- 超過約 2 KB 的大欄位（長 text、jsonb）會被壓縮或切塊搬到另一張 **TOAST 表**，主表只留指標。

你可以直接看到這些隱藏欄位：

~~~sql
CREATE TABLE acct (id int PRIMARY KEY, balance int);
INSERT INTO acct VALUES (1, 100);
SELECT ctid, xmin, xmax, * FROM acct;
--  ctid  | xmin | xmax | id | balance
-- (0,1)  | 1001 |    0 |  1 |     100      ← 示意輸出，XID 數字每台不同

UPDATE acct SET balance = 80 WHERE id = 1;
SELECT ctid, xmin, xmax, * FROM acct;
--  ctid  | xmin | xmax | id | balance
-- (0,2)  | 1002 |    0 |  1 |      80      ← ctid 變了！
~~~

## 3. UPDATE 其實是「插入新版本」

第 31 堂講 MVCC 時說過「寫入不擋讀取」。PostgreSQL 的做法最直白：

1. **UPDATE 不改原地資料**，而是寫一個**新版本 tuple**（xmin = 自己的 XID）；
2. 把**舊版本的 xmax 設成自己的 XID**，舊版本的 ctid 指向新版本；
3. DELETE 只設 xmax，不真的刪除。

~~~mermaid
flowchart LR
  V1["(0,1) balance=100 xmin=1001 xmax=1002"] -->|ctid 指向新版| V2["(0,2) balance=80 xmin=1002 xmax=0"]
~~~

**誰看得到哪個版本？** 每個查詢（READ COMMITTED）或每個交易（REPEATABLE READ）開始時拿一份 **snapshot**：「哪些 XID 已經提交、哪些還在跑」。一個版本對你可見，條件大致是：

- 它的 **xmin 已提交**，而且在你的 snapshot 之前；
- 它的 **xmax 是 0**，或刪除它的交易對你來說「還沒提交」。

交易是否提交，記在 **pg_xact**（以前叫 clog）裡，每個交易只占 2 bits。查過一次後會在 tuple 上設 **hint bits**，下次不用再查。所以「SELECT 也會寫頁」不是 bug，是 hint bits。

和 MySQL InnoDB 對照：InnoDB 原地更新，舊版本放在 **undo log**；PostgreSQL 新舊版本都留在**表本身**。PostgreSQL 的好處是回滾很快（什麼都不用做），代價是**表會膨脹（bloat）**，需要 VACUUM 來清。

## 4. HOT：避免每次更新都改索引

如果每次 UPDATE 都產生新 ctid，那這張表上的**每個索引**都要多插一筆指向新 ctid，很貴。

**HOT（Heap-Only Tuple）**：如果
- 這次更新**沒有改到任何有索引的欄位**，而且
- 新版本**放得進同一頁**，

那就不改索引。索引還是指向舊的 line pointer，從那裡沿著同一頁裡的版本鏈找到最新版本。

實務：常被更新的表（例如訂單狀態、庫存）可以把 `fillfactor` 設成 80～90，每頁預留空間給 HOT；也不要在常變動的欄位上隨手建索引。可以看 `pg_stat_user_tables.n_tup_hot_upd` 的比例。

## 5. VACUUM：MVCC 的清潔工

舊版本不會自己消失。**VACUUM** 做四件事：

1. **清掉死版本**（沒有任何 snapshot 還看得到的版本），把空間記到 **free space map**，之後的 INSERT 可以重用（但檔案通常不會變小）；
2. 清掉索引中指向死版本的項目；
3. 更新 **visibility map**：標記「這頁的所有版本對所有人都可見」。這讓 **index-only scan** 可以不讀表（第 24 堂的覆蓋索引），也讓下次 VACUUM 可以跳過這頁；
4. **freeze**：把很舊的 XID 標記為「永遠可見」，防止 XID 繞回（下一節）。

`VACUUM FULL` 則是**整張表重寫一份**，檔案會變小，但要拿 **ACCESS EXCLUSIVE 鎖**，期間讀寫都被擋，線上系統要避免（可改用 pg_repack 擴充）。

**autovacuum** 會自動跑：預設一張表的死版本超過「50 + 20% × 列數」就觸發。大表要調小比例，例如 1 億列的表等到 2000 萬個死版本才清，太晚了。

**最常見的事故：長交易擋住 VACUUM。** 只要有一個交易的 snapshot 還開著，比它新的死版本都不能清（它可能還要看）。所以：
- Go 裡 `tx, _ := pool.Begin(ctx)` 之後去打外部 API、忘了 commit；
- C# 裡交易包住一個要跑 30 分鐘的報表；
- 一個沒人在用的 replication slot；

都會讓**整個資料庫**的表一起膨脹。檢查：`SELECT pid, state, xact_start, backend_xmin FROM pg_stat_activity ORDER BY xact_start;`，看到 `idle in transaction` 很久的就是兇手。設定 `idle_in_transaction_session_timeout` 做保險。

## 6. XID 繞回：32 位元的定時炸彈

XID 只有 **32 位元**（約 42 億），而且是環狀比較：對任何一個交易來說，約 21 億個是「過去」，21 億個是「未來」。如果一個舊版本的 xmin 太久沒被 freeze，XID 繞一圈後它會突然變成「未來的」，資料就**看起來消失了**。

所以 PostgreSQL 會強制 autovacuum 去 freeze（anti-wraparound vacuum，關不掉），如果還是快來不及，資料庫會**拒絕分配新的 XID**，也就是停止寫入，直到你手動 VACUUM。這是真實發生過的大型事故類型（例如 2015 年 Sentry、2019 年 Mailchimp 旗下 Mandrill 都曾因此停機）。監控：`SELECT datname, age(datfrozenxid) FROM pg_database;`，接近 20 億就要緊張。

## 7. Shared buffers 與 WAL：和第 26、27 堂接起來

**Shared buffers** 就是第 27 堂的 buffer pool：
- 預設只有 128 MB，常見建議是記憶體的 **25%** 左右；剩下的交給 OS 的 page cache（第 6 堂），所以 PostgreSQL 有「雙重快取」的特性。
- 置換用 **clock sweep**：每頁有 usage_count（最高 5），被用到就加 1，時鐘指針掃過就減 1，減到 0 就換掉。
- 大表的循序掃描用一個小的 **ring buffer**，避免一次全表掃描把熱資料都擠出去。

**WAL** 就是第 26 堂的 write-ahead log：
- 任何頁的修改先寫 WAL 記錄，**COMMIT 時只要把 WAL fsync 到磁碟**就算持久了，資料頁可以晚點再寫（髒頁由 background writer 和 checkpointer 寫出）。
- 每個 WAL 位置叫 **LSN**，每頁的 header 記著它最後修改的 LSN，恢復時用來判斷要不要重做（redo）。
- **checkpoint**（預設每 5 分鐘或 WAL 累積到 max_wal_size）：把所有髒頁寫回，之後的崩潰恢復只要從這個點開始 redo。
- **full_page_writes**：checkpoint 後每頁第一次被改時，把**整頁**寫進 WAL。原因是 PostgreSQL 的頁是 8 KB，但磁碟/OS 一次可能只保證 4 KB 原子寫入，斷電可能留下「寫一半的頁」（torn page），只靠增量記錄救不回來。
- 同一份 WAL 送給複本就是**串流複寫**；`synchronous_commit` 決定 COMMIT 要不要等複本確認（第 34 堂的同步/非同步複寫）。也可以把 WAL 歸檔到 S3 做 **PITR（時間點還原）**，雲端 RDS 的「還原到任意秒」就是這個。
- 補充：PostgreSQL 18（2025 年 9 月）加入了非同步 I/O（`io_method` 可選 worker 或 Linux 的 io_uring，第 7 堂），讀資料頁時可以一次送出多個請求。

## 8. 查詢：EXPLAIN 看懂優化器在想什麼

第 32 堂的優化器在 PostgreSQL 裡是**成本模型**：根據 `ANALYZE` 收集的統計（每欄的常見值、直方圖、相異值數量），估算每種計畫要讀幾頁、處理幾列。參數如 `seq_page_cost = 1`、`random_page_cost = 4`（SSD 上常調成 1.1）。

~~~sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE customer_id = 42;

-- Index Scan using orders_customer_id_idx on orders
--   (cost=0.43..8.45 rows=3 width=64) (actual time=0.031..0.035 rows=3 loops=1)
--   Index Cond: (customer_id = 42)
--   Buffers: shared hit=5        ← 5 頁都在 shared buffers 裡，沒讀磁碟
-- Planning Time: 0.1 ms  Execution Time: 0.06 ms     ← 示意輸出
~~~

看 EXPLAIN 的三個重點：
1. **估計列數 rows vs 實際 rows**：差很多（例如估 3 實際 30 萬），通常是統計過期，先跑 `ANALYZE`；
2. **Buffers 的 hit 和 read**：read 多表示要讀磁碟（或 OS page cache）；
3. **Join 方式**：Nested Loop、Hash Join、Merge Join，就是第 33 堂那三種。

索引種類：預設 **B-tree**（PostgreSQL 的實作是 Lehman-Yao 的 B-link tree，節點分裂時不用鎖整條路徑），另外有 **GIN**（jsonb、全文檢索、陣列）、**GiST**（地理資料，PostGIS）、**BRIN**（按時間順序寫入的超大表，索引極小），以及第 65 堂提到的 **pgvector**（HNSW、IVFFlat）。

## 9. 一次 UPDATE 的完整旅程

~~~mermaid
sequenceDiagram
  participant App as Go 服務
  participant BE as backend 行程
  participant SB as shared buffers
  participant WAL as WAL buffers 與 pg_wal
  participant Disk as 資料檔
  App->>BE: UPDATE acct SET balance=80 WHERE id=1
  BE->>SB: 經由主鍵 B-tree 找到 ctid 0,1 的頁
  BE->>BE: 確認可見、對這列加列鎖
  BE->>SB: 寫新版本 0,2，舊版本 xmax=1002，頁變髒
  BE->>WAL: 寫 WAL 記錄（可能含整頁映像）
  App->>BE: COMMIT
  BE->>WAL: fsync WAL，在 pg_xact 標記 1002 已提交
  BE-->>App: COMMIT 成功
  Note over SB,Disk: 之後 checkpointer 才把髒頁寫回資料檔
  Note over SB: 之後 autovacuum 清掉舊版本 0,1
~~~

## 10. 連結到你的實務

- **ERP 的大量批次更新**（例如每月把所有發票狀態改掉）：每一列都產生新版本，表會一下子變兩倍大。分批（每次 5000 列）、每批 commit，讓 autovacuum 跟得上。
- **佇列表**（用 PostgreSQL 當任務佇列，`SELECT ... FOR UPDATE SKIP LOCKED`）：大量 INSERT + DELETE 會產生大量死版本，要讓 autovacuum 對這張表更積極。
- **雲端代管**（RDS、Cloud SQL、Supabase、Neon）幫你管備份和複寫，但 **bloat、長交易、XID age、索引設計**還是你的責任。
- **監控清單**：連線數、`idle in transaction`、死版本數（`n_dead_tup`）、`age(datfrozenxid)`、複寫延遲、shared buffers 命中率、慢查詢（`pg_stat_statements`）。

## 11. 一句話總結

- 一個連線一個行程，連線要用池管理，多服務時加 PgBouncer。
- 資料存在 8 KB slotted page，每列有 **xmin/xmax**，位址是 **ctid**。
- **UPDATE = 插入新版本 + 標記舊版本**，snapshot 決定看到哪個版本；**HOT** 讓不改索引欄位的更新不必動索引。
- **VACUUM** 清死版本、維護 visibility map、freeze 舊 XID；**長交易**會擋住它，**XID 繞回**會讓資料庫停止寫入。
- **WAL 先寫、COMMIT 只 fsync WAL**，checkpoint 和 full_page_writes 保證崩潰可恢復，同一份 WAL 用來複寫和 PITR。
- 看 **EXPLAIN (ANALYZE, BUFFERS)**：估計 vs 實際列數、hit vs read、Join 方式。

進階主題第二組（第 67～72 堂）到這裡全部上完。下一組建議的順序是：**73 Redis 內部**（單執行緒事件迴圈、資料結構、RDB/AOF 持久化）、**74 PKI、mTLS 與零信任**、**75 Service mesh 與 Envoy**、**76 Linux 效能分析方法論**（USE 方法、perf、火焰圖）、**77 限流、重試、熔斷與冪等設計**、**78 時序資料庫**（Prometheus TSDB、壓縮）。想調整順序或換主題，直接說就好。

## 小測驗

1. `orders` 表有 100 萬列、大小 200 MB。你跑了 `UPDATE orders SET archived = true;`（一次更新全部，`archived` 沒有索引）。(a) 跑完後表大小大約變多少？為什麼？(b) 接著跑一般的 `VACUUM`，大小會變回 200 MB 嗎？想讓檔案變小有什麼辦法，各有什麼代價？

2. 一個 Go 服務在交易裡先 `SELECT ... FOR UPDATE` 一筆訂單，然後呼叫外部金流 API，偶爾會卡 20 分鐘。這段時間裡，DBA 發現**其他不相干的表**也在膨脹，autovacuum 有在跑但清不掉。(a) 為什麼不相干的表也受影響？(b) 怎麼找到兇手？(c) 程式和設定上各怎麼改？

3. 你為了讓報表查詢更快，建了覆蓋索引，EXPLAIN 顯示 `Index Only Scan`，但同時顯示 `Heap Fetches: 480000`（查詢回傳 50 萬列），速度沒有變快。為什麼 index-only scan 還要讀表？怎麼修？

<details><summary>參考答案</summary>

1. **(a)** 大約變成 **400 MB**（兩倍左右）。PostgreSQL 的 UPDATE 不是原地修改，而是每一列都寫一個新版本、舊版本設 xmax。在這個交易提交前，舊版本還可能被別人看到，同一頁裡空間也不夠放 100 萬個新版本，所以大部分新版本被寫到表的後面，檔案變長。（`archived` 沒有索引，有些列可以走 HOT，但頁裡沒空間時就不行。）**(b)** 一般的 VACUUM 只把死版本的空間標記為**可重用**（記到 free space map），之後的 INSERT/UPDATE 會填進去，但檔案通常**不會縮小**（只有表尾端整段都空了才能截掉）。要縮小：**VACUUM FULL** 整張表重寫，最乾淨，但要拿 ACCESS EXCLUSIVE 鎖，期間讀寫全被擋，還需要額外一份表的磁碟空間；**pg_repack** 擴充可以線上重寫，只在最後切換時短暫拿鎖，但需要安裝擴充、也要額外空間。更好的是一開始就**分批更新**（每次幾千列、每批 commit），讓 autovacuum 在批次之間回收空間，表就不會一次漲兩倍。

2. **(a)** VACUUM 只能清掉「**所有還開著的 snapshot 都看不到**」的死版本。這個交易從開始就持有一份 snapshot（以及 XID），它的 backend_xmin 成了整個資料庫的「清理地平線」：比它新的死版本，不管在哪張表，VACUUM 都不敢清，因為理論上這個交易可能會去讀。所以**全資料庫**的熱表都一起膨脹。**(b)** 查 `pg_stat_activity`：找 `state = 'idle in transaction'`、`xact_start` 很早、`backend_xmin` 很舊的連線，`application_name` 和 `client_addr` 可以對到哪個服務；VACUUM VERBOSE 也會顯示有多少死版本「還不能移除」。**(c)** 程式：**不要在資料庫交易裡呼叫外部 API**。改成先在短交易裡把訂單狀態改成「付款處理中」並 commit，再打金流 API，回來後用另一個短交易更新結果（用狀態欄位或樂觀鎖防止重複，第 60 堂的冪等思路），外部呼叫也要設 context timeout。設定：`idle_in_transaction_session_timeout`（例如 1 分鐘）自動斷掉卡住的交易、`statement_timeout` 限制單一查詢，並對「最老交易的年齡」設告警。

3. Index-only scan 雖然從索引就拿得到欄位，但**索引裡沒有可見性資訊**（xmin/xmax 只存在 heap tuple 上），它不知道這個版本對你的 snapshot 是否可見。PostgreSQL 的做法是查 **visibility map**：如果那一頁被標記為「全部可見」，就不用讀表；沒標記的頁就只能回表檢查，這就是 Heap Fetches。48 萬次 heap fetch 表示大部分頁都**沒被標記全部可見**，通常是因為這張表最近大量寫入/更新，而 VACUUM 還沒跑（visibility map 是 VACUUM 設的）。修法：先手動跑 `VACUUM orders;`（或 `VACUUM (ANALYZE) orders;`），再看 Heap Fetches 是否接近 0；長期則讓 autovacuum 對這張表更積極（調低 `autovacuum_vacuum_scale_factor`，PostgreSQL 13 起只 INSERT 的表也會依 `autovacuum_vacuum_insert_scale_factor` 觸發），並檢查有沒有長交易擋住 VACUUM（第 2 題）。如果這張表本來就一直被更新，就要接受 index-only scan 效果有限。

</details>
