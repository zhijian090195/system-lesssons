# 第 32 堂：查詢處理：解析、優化器、執行計畫

> **位置**：資料庫系統 → 查詢層。前面幾堂我們從下往上蓋好了頁、索引（B+Tree、LSM）、buffer pool、WAL、交易與 MVCC。這一堂往上走一層：**一句 SQL 進來之後，資料庫怎麼決定「要怎麼拿資料」**。這就是你在 `EXPLAIN` 裡看到的東西。

## 0. 先公布第 31 堂測驗答案

1. **RC**：每句 SQL 重新拿快照，第二次會看到 **300**。**RR**：沿用第一句的快照，還是 **500**。**RR 下接著 UPDATE**：PostgreSQL 發現 id=1 在自己的快照之後被 T2 改過，會報 `40001 could not serialize access due to concurrent update`，要整個交易重試（first-committer-wins）。InnoDB 不報錯，UPDATE 走「當前讀」，用最新的 300 去扣，結果是 **200**；之後 T1 自己 SELECT 也會看到 200（自己寫過的版本），但其他沒改過的列還是讀舊快照。
2. **最可能的原因**：(a) **長交易或 idle in transaction 的連線**拖住 VACUUM，死版本收不回來；(b) **大量 UPDATE/DELETE** 而 autovacuum 跟不上，或改到有索引的欄位讓 HOT 失效，連索引一起膨脹。其他可能還有讀副本開了 `hot_standby_feedback` 加長查詢、遺留的 replication slot 或 prepared transaction。**查**：`pg_stat_activity`（`state`、`xact_start`、`backend_xmin`）、`pg_stat_user_tables` 的 `n_dead_tup` 和 `last_autovacuum`、`pg_replication_slots`、`pg_prepared_xacts`。**修**：結束長交易並設 `idle_in_transaction_session_timeout`；對這張表調低 `autovacuum_vacuum_scale_factor`；考慮降低 fillfactor 給 HOT 空間；要把空間還給 OS，用 `pg_repack`（線上）或 `VACUUM FULL`（會鎖表）。
3. **InnoDB** 原地更新，主鍵索引裡永遠是最新版，讀新的快；讀舊版要順著 undo 鏈往回找，鏈越長越慢。**PostgreSQL** 每個版本都是 heap 裡獨立的一列，讀舊版不用回溯，但最新版可能散在別處，還要跳過大量死版本。**大量更新 + 長報表**：InnoDB 的 undo 無法 purge，history list length 暴增，報表越跑越慢；PostgreSQL 則是 VACUUM 收不回死版本，表和索引膨脹，所有查詢都變慢，嚴重時要擔心 xid wraparound。共同解法：報表移到讀副本或資料倉儲、縮短交易、把報表切小段。

---

## 1. 一句 SQL 的旅程

SQL 是**宣告式**的：你只說「我要什麼」，沒說「怎麼拿」。把「要什麼」翻譯成「怎麼拿」，就是查詢處理器的工作。

```mermaid
flowchart LR
    A["SQL 字串"] --> B["Parser<br/>語法分析 → 語法樹"]
    B --> C["Analyzer / Binder<br/>查表名、欄位、型別、權限"]
    C --> D["Rewriter<br/>展開 view、規則改寫"]
    D --> E["Optimizer<br/>產生候選計畫、估成本、挑最便宜的"]
    E --> F["Executor<br/>一個一個運算子跑起來"]
    F --> G["結果列"]
    E -.讀.-> S[("統計資訊<br/>pg_statistic")]
    F -.讀.-> P[("Buffer pool / 索引 / heap")]
```

這個流程和編譯器幾乎一模一樣：C# 原始碼 → Roslyn 解析成語法樹 → 語意分析（綁定型別）→ 優化 → 產生 IL → JIT 執行。資料庫只是把「目標機器碼」換成「執行計畫」。

## 2. Parser 與 Analyzer：先確認你在說什麼

**Parser** 只看語法：`SELEC * FORM users` 在這一步就失敗。輸出是一棵**語法樹**（parse tree）。

**Analyzer（Binder）** 才去查 catalog：

- `users` 這張表存在嗎？是 table 還是 view？
- `u.name` 指的是哪張表的哪個欄位？有沒有歧義？
- `WHERE age > '18'` 要不要做隱式型別轉換？
- 你有沒有 SELECT 這張表的權限？

輸出是一棵**邏輯計畫**（關聯代數樹）。例如：

```sql
SELECT u.name, o.total
FROM users u JOIN orders o ON o.user_id = u.id
WHERE u.country = 'MY' AND o.created_at > now() - interval '7 days';
```

一開始的邏輯計畫長這樣（還沒優化）：

```mermaid
flowchart TB
    P["π 投影：name, total"] --> S["σ 篩選：country='MY' AND created_at > ..."]
    S --> J["⋈ Join：o.user_id = u.id"]
    J --> U["users"]
    J --> O["orders"]
```

意思是：先把兩張表整個 join 起來，再篩選，再取欄位。正確，但可能慢得要命。

## 3. Rewriter：不用算成本就知道比較好的改寫

有些改寫「一定比較好」，不用估成本，資料庫會直接做（rule-based）：

- **述詞下推（predicate pushdown）**：把 `country='MY'` 推到 join 之前，先篩 users；把 `created_at > ...` 推到 orders。要 join 的列一下子少很多。
- **投影下推**：只讀需要的欄位（對 columnar 儲存特別重要）。
- **展開 view**：`SELECT * FROM my_view` 會被換成 view 的定義，再一起優化。
- **子查詢扁平化**：`WHERE id IN (SELECT ...)` 常被改寫成 semi-join。
- **常數折疊**：`WHERE 1=1 AND x > 2+3` 變成 `x > 5`。

下推之後的樹：

```mermaid
flowchart TB
    P["π name, total"] --> J["⋈ o.user_id = u.id"]
    J --> SU["σ country='MY'"] --> U["users"]
    J --> SO["σ created_at > now()-7d"] --> O["orders"]
```

## 4. Optimizer：在一大堆等價計畫裡挑最便宜的

同一棵邏輯樹可以變成很多種**實體計畫**（physical plan），差別在：

1. **存取路徑**：每張表要 Seq Scan、Index Scan、Index Only Scan，還是 Bitmap Heap Scan？
2. **Join 順序**：先 users 再 orders，還是反過來？三張表以上，順序的組合會爆炸（n 張表約有 n! 種左深樹）。
3. **Join 演算法**：Nested Loop、Hash Join、Merge Join（下一堂細講）。
4. **其他**：要不要先排序、要不要平行、聚合用 hash 還是 sort。

### 4.1 成本模型

主流資料庫（PostgreSQL、MySQL 8、SQL Server、Oracle）都是 **cost-based optimizer（CBO）**。每個計畫算出一個「成本」數字，挑最小的。PostgreSQL 的成本大致是：

```text
成本 ≈ 讀的頁數 × seq_page_cost(1.0) 或 random_page_cost(4.0)
     + 處理的列數 × cpu_tuple_cost(0.01)
     + 運算子/函式呼叫 × cpu_operator_cost(0.0025)
```

注意 `random_page_cost = 4`：預設假設隨機讀比循序讀貴 4 倍，這是 HDD 年代的設定。雲端 SSD（例如 AWS gp3、Azure Premium SSD）上，常見做法是調成 1.1 左右，優化器才會比較願意用索引。

### 4.2 基數估計（cardinality estimation）才是真正的難題

成本公式本身很簡單，難的是**估「這一步會出來幾列」**。估錯一個數量級，後面的 join 順序和演算法全部選錯。

資料庫靠 `ANALYZE` 收集的**統計資訊**來估：

- 表的總列數、總頁數
- 每欄的 **distinct 值數量**（n_distinct）
- **最常見值（MCV）** 及其比例：例如 country 欄 'MY' 佔 40%
- **直方圖**：把其他值切成等量的桶，用來估範圍條件，例如 `created_at > ...`

估 `WHERE country='MY' AND city='Johor Bahru'` 時，預設假設**兩個條件互相獨立**：40% × 5% = 2%。但 city 是 JB 的人幾乎全在 MY，真實比例是 5%，低估了 2.5 倍。多個相關欄位疊起來，誤差會成倍放大。PostgreSQL 可以用 `CREATE STATISTICS ... (dependencies) ON country, city FROM users` 告訴它欄位之間有關聯。

### 4.3 怎麼在一大堆計畫裡搜尋

- **動態規劃（System R 風格）**：先算每張表單獨的最佳存取方式，再算每兩張表組合的最佳 join，再三張……重用子問題的答案。PostgreSQL、MySQL 都是這個做法。
- 表太多時（PostgreSQL 預設超過 12 張，`geqo_threshold`），改用**基因演算法**找「夠好」的解，不保證最佳。
- **Cascades / Volcano 框架**（SQL Server、CockroachDB、Calcite）：用一套規則把等價的表達式放進 memo 結構，邊展開邊剪枝。

這就像 Go 編譯器或 .NET JIT 的優化：都在「等價的程式」裡挑最快的，只是資料庫的成本嚴重依賴資料分佈，而資料分佈會一直變。

## 5. Executor：計畫怎麼跑起來

最經典的是 **Volcano / 迭代器模型**：每個運算子都實作 `Open()`、`Next()`、`Close()`。上層呼叫 `Next()` 跟下層要一列，一路往下拉（pull-based）。

```go
type Operator interface {
    Open() error
    Next() (Row, bool) // 沒資料時回傳 false
    Close()
}

// Filter 運算子：從子節點拉資料，只傳回符合條件的
type Filter struct {
    child Operator
    pred  func(Row) bool
}

func (f *Filter) Next() (Row, bool) {
    for {
        r, ok := f.child.Next()
        if !ok { return nil, false }
        if f.pred(r) { return r, true }
    }
}
```

如果你寫過 C# 的 LINQ，這個感覺你一定熟：`users.Where(...).Select(...).Take(10)` 就是一串 `IEnumerator.MoveNext()` 互相拉資料，**惰性求值**，`Take(10)` 拿到 10 筆就停，下面的掃描也跟著停。`LIMIT 10` 在資料庫裡也是這樣「提早結束」的。

有些運算子是**阻斷式**（blocking）：Sort、Hash Join 的 build 端、Hash Aggregate 必須先吃完所有輸入才能吐第一列。看到這些就知道「第一列出來的時間」會比較晚，記憶體也可能不夠，溢寫到磁碟（`work_mem`）。

現代的分析型引擎（DuckDB、ClickHouse、Snowflake）改用**向量化執行**：一次 `Next()` 傳一批（例如 1024 列）而不是一列，減少函式呼叫成本、吃到 CPU cache 和 SIMD（第 10 堂、第 54 堂）。另一派（HyPer、Umbra）則把計畫**編譯成機器碼**，就像 JIT。

## 6. 讀懂 EXPLAIN

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT u.name, o.total
FROM users u JOIN orders o ON o.user_id = u.id
WHERE u.country = 'MY' AND o.created_at > now() - interval '7 days';
```

可能的輸出（示意）：

```text
Hash Join  (cost=1250.00..9870.40 rows=3200 width=40)
           (actual time=12.1..48.7 rows=31050 loops=1)
  Hash Cond: (o.user_id = u.id)
  ->  Index Scan using idx_orders_created_at on orders o
        (cost=0.43..7900.10 rows=52000 width=16)
        (actual time=0.03..20.4 rows=51800 loops=1)
        Index Cond: (created_at > (now() - '7 days'::interval))
  ->  Hash  (cost=1100.00..1100.00 rows=12000 width=36)
        ->  Seq Scan on users u  (cost=0.00..1100.00 rows=12000 width=36)
              Filter: (country = 'MY'::text)
              Rows Removed by Filter: 18000
  Buffers: shared hit=4210 read=380
```

怎麼讀：

- **由內往外、由下往上**讀：最深的縮排先執行。這裡先掃 users 建 hash 表，再用 orders 去探測。
- `cost=啟動成本..總成本`：成本單位是抽象數字，只拿來比較，不是毫秒。
- `rows=` 是**估計**，`actual ... rows=` 是**真實**。這一題 Hash Join 估 3,200 列，實際 31,050 列，差了 10 倍。**估計和實際差很多，就是優化器可能選錯計畫的訊號**，先查統計資訊是否過期、欄位是否相關。
- `loops=`：這個節點被執行幾次。Nested Loop 的內層 loops 很大時，要把 actual time 乘上 loops 才是總時間。
- `Buffers: shared hit / read`：hit 是 buffer pool 命中，read 是去 OS 讀（第 27 堂）。

MySQL 用 `EXPLAIN ANALYZE`（8.0.18+）或 `EXPLAIN FORMAT=TREE`；SQL Server 看「實際執行計畫」（SSMS 的 Ctrl+M）；EF Core 可以用 `.ToQueryString()` 拿到 SQL 再去 EXPLAIN。

## 7. 實務上最常踩的坑

| 現象 | 原因 | 怎麼辦 |
|---|---|---|
| 明明有索引卻 Seq Scan | 條件選擇性太低（要回傳 30% 的列，掃全表反而快）；或在欄位上套了函式，例如 `WHERE lower(email)=...`、`WHERE created_at::date = ...` | 建表達式索引，或改寫條件讓欄位「裸露」 |
| 型別不一致讓索引失效 | 欄位是 `varchar`，傳進來的參數是數字，觸發隱式轉換 | 參數型別和欄位一致；C# 的 `nvarchar` vs `varchar` 在 SQL Server 很常見 |
| 昨天快、今天慢 | 大量匯入後統計資訊過期，估計列數失準 | `ANALYZE`；確認 autovacuum/autoanalyze 有在跑 |
| 同一句 SQL 有時快有時慢 | **參數嗅探（parameter sniffing）**：plan cache 用第一次的參數值決定計畫，後來的參數分佈完全不同 | SQL Server 用 `OPTION (RECOMPILE)` 或 `OPTIMIZE FOR`；PostgreSQL 看 `plan_cache_mode` |
| ORM 產生的查詢很慢 | N+1 查詢、`SELECT *`、過多 `Include` 造成笛卡兒積 | EF Core 用 `AsSplitQuery()`、投影成 DTO；Go 用 sqlc 寫明確的 SQL |
| `OFFSET 100000 LIMIT 20` 很慢 | 前面 10 萬列還是要掃過、丟掉 | 改用 keyset 分頁：`WHERE id > @lastId ORDER BY id LIMIT 20` |

**Prepared statement 與 plan cache**：Go 的 `db.Prepare`、C# 的參數化查詢，除了防 SQL injection，也讓資料庫可以跳過解析和優化，重用計畫。PostgreSQL 前 5 次用 custom plan（每次依參數重新優化），之後如果 generic plan 不比較貴，就改用 generic plan；這正是參數嗅探問題的來源。

## 8. 一句話總結

**SQL 進來先被解析、綁定成邏輯計畫，再經過規則改寫（如述詞下推），由成本優化器靠統計資訊估算每個候選計畫的列數與成本、挑最便宜的實體計畫，最後交給迭代器式（或向量化）的執行器一層層拉資料；EXPLAIN ANALYZE 裡「估計 vs 實際列數」的落差，是你診斷慢查詢最重要的線索。**

## 9. 小測驗

1. 你的 `orders` 表有 1,000 萬列，`status` 欄有索引。`WHERE status = 'pending'`（佔 0.1%）走了 Index Scan，但 `WHERE status = 'completed'`（佔 95%）卻走 Seq Scan。這是優化器的 bug 嗎？為什麼？如果要讓「查 pending」更快、索引更小，你會怎麼建索引？
2. 下面這個 EF Core 查詢在 PostgreSQL 上很慢：`db.Users.Where(u => u.CreatedAt.Date == today).ToList()`。EXPLAIN 顯示對 users 做了 Seq Scan，雖然 `created_at` 有 B+Tree 索引。請說明原因，並給出兩種修法。
3. 某報表在測試環境跑 0.2 秒，正式環境跑 40 秒。`EXPLAIN ANALYZE` 顯示一個 Nested Loop，外層估計 `rows=10`、實際 `rows=250000`，內層 `loops=250000`。發生了什麼事？你會依序檢查哪些東西，可能怎麼修？

<details><summary>參考答案</summary>

1. **不是 bug**。95% 的列都要回傳時，走索引等於對幾乎每一列做一次隨機讀 heap，成本遠高於一次循序掃完整張表；優化器靠 MCV 統計知道 'completed' 佔 95%，所以選 Seq Scan 是對的。要讓查 pending 更快、索引更小，建**部分索引（partial index）**：`CREATE INDEX idx_orders_pending ON orders (created_at) WHERE status = 'pending';`，索引只收 0.1% 的列，體積小、容易留在 buffer pool。如果查詢只要少數欄位，還可以用 `INCLUDE` 做成 covering index，走 Index Only Scan。
2. **原因**：EF Core 把 `u.CreatedAt.Date` 翻成 `date_trunc('day', created_at)` 之類的表達式，欄位被包在函式裡，B+Tree 索引存的是原始 `created_at` 值，無法用來比對（條件不是 sargable）。**修法一**：改寫成範圍條件，讓欄位裸露：`Where(u => u.CreatedAt >= today && u.CreatedAt < today.AddDays(1))`，就能走 Index Range Scan。**修法二**：建表達式索引，例如 `CREATE INDEX ON users ((created_at::date))`（注意 timestamptz 要先處理時區，表達式必須是 IMMUTABLE），並確認 EF 產生的 SQL 和索引表達式完全一致。第一種通常更好，也不受時區影響。
3. **發生的事**：優化器以為外層只有 10 列，選了 Nested Loop（每一列去內層查一次，10 次很便宜），結果實際有 25 萬列，內層被執行 25 萬次，變成災難。測試環境資料少或分佈不同，所以沒事。**依序檢查**：(a) 統計資訊是否過期：看 `pg_stat_user_tables.last_analyze/last_autoanalyze`，手動 `ANALYZE`；(b) 條件中有沒有**相關欄位**被當成獨立估計，必要時 `CREATE STATISTICS`；或統計抽樣太粗，調高該欄的 `STATISTICS` target；(c) 是否用了函式、型別轉換、CTE 或參數化（generic plan / 參數嗅探）讓優化器無法估計；(d) 內層的 join 欄位有沒有索引。**修**：更新/補強統計資訊後通常會自己換成 Hash Join；改寫查詢讓條件可估計；SQL Server 可用 `OPTION (RECOMPILE)`；最後手段才是 hint（PG 需要 pg_hint_plan 外掛）或暫時 `SET enable_nestloop = off` 驗證假設。

</details>
