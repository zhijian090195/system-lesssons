# 第 128 堂：用 Go 寫一個迷你 SQL 引擎（Volcano 迭代器、向量化執行、基數估計與代價模型）

> **整體架構定位**：這是進階第十二組（127～132）的第二堂，屬於**資料庫**的查詢層。第 32 堂講過查詢處理的流程（解析、優化器、執行計畫），第 33 堂講過 Join 演算法，第 124 堂用 Go 寫了底下的 KV 儲存引擎。這堂往上一層，動手拆一個迷你 SQL 引擎：SQL 字串怎麼變成一棵運算子樹、資料怎麼一列一列（或一批一批）流過這棵樹，以及優化器怎麼「猜」哪個計畫最便宜。

---

## 零、先公布第 127 堂小測驗答案

1. **EEVDF 題**：(a) eligible 的條件是 vruntime ≤ V（lag ≥ 0）。A（10）和 B（12）eligible，C（14）超前、不 eligible。(b) 在 A、B 中挑 deadline 最早的 **B**（13 < 16）。C 的 deadline 15 也比 A 早，但 C 已經拿超過應得的份額，不能跑；A 的 vruntime 最小，但那是 CFS 的挑法，EEVDF 看的是 eligible 任務中的最早 deadline。B 的 slice 比較短（deadline 離 vruntime 近），所以較早輪到。

2. **延遲題**：(a) CFS 只能調權重：把 webhook 程序的 nice 調低（或把批次工作 nice 調高、放進低 cpu.weight 的 cgroup）。副作用是份額也跟著變：webhook 忙的時候會拿走更多 CPU，而批次工作可能被餓到跑不完；而且 CFS 的喚醒延遲仍由經驗法則決定，效果不一定穩定。(b) EEVDF 可以用 sched_setattr() 把 webhook 執行緒的 slice（sched_runtime）設小，讓它醒來時 deadline 很近、很快被挑中，但長期 CPU 份額仍由權重決定；批次工作則可以設大 slice，減少 context switch、提高吞吐。「多快輪到」和「分多少」分開調，不用互相犧牲。再搭配批次工作放低 cpu.weight 的 cgroup 效果更好。

3. **容器題**：(a) Go 1.22 的 GOMAXPROCS 預設等於主機 CPU 數 64，不看 cgroup 限制。64 個 M 同時跑，很快用完每 100 ms 週期 200 ms 的配額，整個容器被節流到下個週期，請求卡住，p99 暴增；平均使用率看起來卻不高。看 cgroup 的 cpu.stat 中 nr_throttled、throttled_usec（或 Prometheus 的 container_cpu_cfs_throttled_periods_total）。(b) 修法：把 GOMAXPROCS 設成 2（環境變數，或 uber-go/automaxprocs）；升級到 Go 1.25 以上（GOMAXPROCS 預設參考 cgroup 限制）；拿掉 CPU limit 只留 requests（靠 cpu.weight 分配）；或提高 limit。

---

## 一、一條 SQL 的旅程

以這條查詢為例：

```sql
SELECT c.name, o.amount
FROM orders o JOIN customers c ON o.customer_id = c.id
WHERE c.city = '台北' AND o.amount > 1000;
```

```mermaid
flowchart LR
  A[SQL 字串] --> B[Lexer<br/>切成 token]
  B --> C[Parser<br/>產生 AST]
  C --> D[Binder<br/>查表名、欄位型別]
  D --> E[邏輯計畫]
  E --> F[規則優化<br/>謂詞下推、欄位裁剪]
  F --> G[代價優化<br/>Join 順序、演算法]
  G --> H[實體計畫]
  H --> I[執行器<br/>Volcano 或向量化]
  I --> J[結果列]
```

每一段都可以用幾十到幾百行 Go 寫出玩具版。下面一段一段看。

---

## 二、解析：從字串到 AST

**Lexer** 把字串切成 token：SELECT、識別字 c.name、逗號、數字 1000、字串 '台北'……。**Parser** 通常用遞迴下降（recursive descent）：一個文法規則對應一個函式，parseSelect() 呼叫 parseExprList()，parseExpr() 再依運算子優先順序呼叫 parseOr()、parseAnd()、parseComparison()。

產出的 AST 在 Go 裡大概長這樣：

```go
type Expr interface{ exprNode() }

type ColumnRef struct{ Table, Name string }
type Literal struct{ Value any }
type BinaryExpr struct {
    Op          string // "=", ">", "AND", ...
    Left, Right Expr
}

type SelectStmt struct {
    Columns []Expr
    From    []TableRef
    Joins   []JoinClause
    Where   Expr
}
```

接著 **Binder** 對照 catalog（系統目錄）：orders 這張表存在嗎？c.city 是什麼型別？'台北' 能不能和它比較？錯誤訊息「column does not exist」就是在這一步丟出來的。

> C# 對照：EF Core 把 LINQ 的 `IQueryable` **運算式樹**（Expression Tree）翻成 SQL，其實就是反方向的同一件事：運算式樹就是一棵 AST。

---

## 三、邏輯計畫與規則優化

AST 轉成**關聯代數**樹（邏輯計畫）：

```mermaid
flowchart TB
  P["Project(c.name, o.amount)"] --> F["Filter(c.city='台北' AND o.amount>1000)"]
  F --> J["Join(o.customer_id = c.id)"]
  J --> O[Scan orders]
  J --> C[Scan customers]
```

接著套用**一定不會變差**的改寫規則：

- **謂詞下推（predicate pushdown）**：把 c.city = '台北' 推到 Scan customers 上面、o.amount > 1000 推到 Scan orders 上面。先篩掉資料再 Join，Join 的輸入就小很多。
- **欄位裁剪（projection pruning）**：orders 只需要 customer_id 和 amount，其他欄位不用讀。對列式儲存來說，這代表整欄檔案都不用碰。
- **常數折疊（constant folding）**：WHERE price > 100 * 1.05 先算成 105。

規則優化不需要統計資料。要決定「先 Join 誰」、「用哪種 Join」，就得靠第六、七節的代價模型。

---

## 四、Volcano 迭代器模型：一次拉一列

1994 年 Goetz Graefe 的 Volcano 模型是多數傳統資料庫（PostgreSQL、MySQL、SQL Server 的列模式）的執行方式。每個運算子都實作同一個介面：

```go
type Row []any

type Operator interface {
    Open() error
    Next() (Row, bool, error) // 回傳下一列；沒有資料時 ok = false
    Close() error
}
```

上層呼叫下層的 Next()，資料是「被拉上來」的（pull-based）。Filter 的實作只有幾行：

```go
type Filter struct {
    Child Operator
    Pred  func(Row) bool
}

func (f *Filter) Open() error  { return f.Child.Open() }
func (f *Filter) Close() error { return f.Child.Close() }

func (f *Filter) Next() (Row, bool, error) {
    for {
        row, ok, err := f.Child.Next()
        if err != nil || !ok {
            return nil, ok, err
        }
        if f.Pred(row) {
            return row, true, nil
        }
    }
}
```

Hash Join 也一樣：Open() 時把小表（build side）全部讀進 `map[any][]Row`，Next() 時從大表（probe side）一列一列拉，查 map 找配對。Limit 只要數到 N 就不再呼叫子節點，所以 LIMIT 10 很自然就能提早結束。

**優點**：每個運算子獨立、好組合、好寫，記憶體用量小。
**缺點**：每一列、每一個運算子都是一次介面呼叫（Go 的 interface 動態分派、C# 的虛擬方法），還要把值包成 `any`（裝箱）。一億列經過 5 個運算子就是 5 億次呼叫，CPU 大多花在「直譯的開銷」上，不是花在真正的比較和加總上。

> 熟悉的對照：C# 的 `IEnumerable<T>` 加 `yield return`、LINQ to Objects 的 Where().Select()，就是 Volcano 模型；Go 的 `database/sql` 的 `rows.Next()`、Go 1.23 的 `iter.Seq`，也都是一次拿一筆的迭代器。

---

## 五、向量化執行：一次拉一批

MonetDB/X100（2005）提出的改良：Next() 一次回傳一批（例如 1,024 或 2,048 列），而且資料以**欄**為單位放在連續陣列裡。DuckDB、ClickHouse、Snowflake、BigQuery 的執行器都是這一派。

```go
type Batch struct {
    Cols [][]int64 // 每欄一個連續陣列（玩具版只支援 int64）
    Sel  []int32   // selection vector：哪些列仍然有效
    N    int
}

type VecOperator interface {
    Next() (*Batch, error) // nil 代表沒有資料了
}

// amount > 1000：一個緊湊的迴圈，沒有介面呼叫
func filterGT(col []int64, sel []int32, c int64, out []int32) []int32 {
    out = out[:0]
    for _, i := range sel {
        if col[i] > c {
            out = append(out, i)
        }
    }
    return out
}
```

為什麼快：

1. **呼叫次數少三個數量級**：一次介面呼叫處理 1,024 列。
2. **對 CPU cache 友善**：連續的 []int64 會被硬體預取（第 10 堂），一批資料剛好塞得進 L1/L2。
3. **編譯器和 CPU 能發揮**：迴圈簡單，容易做迴圈展開和 SIMD（第 54 堂）；分支預測也比較準。
4. **selection vector**：Filter 不搬資料，只記下「哪些列還活著」，後面的運算子跳著讀。

另一派是**編譯執行**（HyPer、Umbra、Spark 的 whole-stage codegen）：把整條管線編譯成一個迴圈，資料留在暫存器裡。兩派各有取捨，但都是為了消除 Volcano 每列一次的直譯開銷。

---

## 六、基數估計：優化器的「猜」

代價優化的第一步，是估計每個運算子會輸出**幾列**（cardinality）。資料庫用 `ANALYZE` 收集統計資料：

| 統計量 | 用途 | PostgreSQL 在哪裡看 |
|---|---|---|
| 總列數、頁數 | 掃描成本 | pg_class.reltuples、relpages |
| 相異值數量（NDV） | 等值條件的選擇率 | pg_stats.n_distinct |
| 最常見值（MCV） | 資料傾斜時的等值條件 | most_common_vals |
| 直方圖 | 範圍條件 | histogram_bounds |
| NULL 比例 | IS NULL | null_frac |

常用公式（**選擇率** selectivity 指「留下的比例」）：

- col = 常數：1 / NDV（如果常數在 MCV 裡，就用它的實際頻率）
- col > 常數：用直方圖估計落在範圍內的比例
- A AND B：sel(A) × sel(B) ← **獨立性假設**
- R JOIN S ON R.a = S.b：|R| × |S| / max(NDV(R.a), NDV(S.b))

算一次例子：customers 有 10,000 列，city 的 NDV 是 50，所以 city = '台北' 估計留下 10,000 / 50 = 200 列。orders 有 1,000,000 列，customer_id 的 NDV 是 10,000。Join 後估計 1,000,000 × 200 / 10,000 = **20,000 列**。

**最大的陷阱**：誤差會**相乘放大**。每一層估錯 10 倍，三層 Join 之後可能差 1,000 倍。欄位之間有相關性（例如「縣市」和「區」）時，獨立性假設會嚴重低估。研究（Leis 等人，2015 年的 Join Order Benchmark）發現，多數爛計畫的根源是基數估錯，不是代價公式不準。

---

## 七、代價模型與 Join 順序

有了列數，就能算成本。PostgreSQL 的成本是個沒有單位的數字，由幾個參數組成：

- seq_page_cost = 1.0（循序讀一頁）
- random_page_cost = 4.0（隨機讀一頁；SSD 上常調到 1.1～1.5）
- cpu_tuple_cost = 0.01（處理一列）
- cpu_operator_cost = 0.0025（算一次運算子）

**掃描方式**：條件選擇率很低時，走索引（少量隨機讀）比較便宜；選擇率高時，全表循序掃反而比較快。這就是為什麼你加了索引，優化器有時候仍然不用它。

**Join 順序**：n 張表的 Join 順序數量隨 n 呈階乘成長。System R（Selinger，1979）用**動態規劃**：先算出每一個子集合的最佳計畫，再往上組合，而且通常只考慮左深樹。PostgreSQL 表多到超過 geqo_threshold（預設 12）時，改用基因演算法找「夠好」的解。

```mermaid
flowchart TB
  subgraph 計畫A["計畫 A：Hash Join"]
    HA[Hash Join] --> SA["Seq Scan orders<br/>(amount>1000)"]
    HA --> HB["Hash ← Seq Scan customers<br/>(city='台北')"]
  end
  subgraph 計畫B["計畫 B：Nested Loop + 索引"]
    NL[Nested Loop] --> SC["Seq Scan customers<br/>(city='台北')"]
    NL --> IX["Index Scan orders<br/>customer_id = c.id"]
  end
```

哪個便宜，完全取決於「台北客戶有幾個」這個估計值（小測驗第 3 題會算）。

---

## 八、和你的日常連起來

- **ERP 的 PostgreSQL**：遇到慢查詢先跑 `EXPLAIN (ANALYZE, BUFFERS)`，逐個節點比對 rows=（估計）和 actual rows=（實際）。差距超過 10 倍的那一層，通常就是禍首。大量匯入資料後記得 `ANALYZE`；欄位有相關性（例如審核流程的「狀態」和「目前關卡」）時，用 `CREATE STATISTICS ... (dependencies, ndistinct)`。
- **C# / EF Core**：`IQueryable` 會被翻譯成 SQL 交給資料庫優化；一旦呼叫 `AsEnumerable()` 或 `ToList()`，後面的 Where 就在 .NET 記憶體裡用 Volcano 式的迭代器執行，資料庫的索引和優化器都幫不上忙。
- **Go**：`rows.Next()` 是一次一列的迭代器；大量匯出時用 pgx 的 `CopyFrom` 或 COPY 協定，就是「一批一批」的精神。
- **BigQuery**：列式儲存加向量化執行，所以「只 SELECT 需要的欄位」直接省錢（按掃描的欄位量計費），這是第三節欄位裁剪的實際效益。
- **DuckDB**：可以在 Go（go-duckdb）或 Python 裡內嵌，拿來分析 LINE OA 的訊息紀錄或月報統計很方便，它的 EXPLAIN 也能看到向量化的管線。

---

## 九、動手練習（約 1 小時，做一個 300 行的玩具）

1. 定義 Operator 介面，實作 Scan（從 `[]Row` 讀）、Filter、Project、Limit、HashJoin。
2. 手動組一棵樹跑上面的查詢，不寫 Parser 也沒關係。
3. 產生 1,000 萬列的 orders，用 `testing.B` 量 Volcano 版的 Filter + Sum。
4. 改寫成 Batch 版（每批 1,024 列、欄式 `[]int64`），再量一次，並用 `go test -cpuprofile` 看時間花在哪裡。常見結果是快好幾倍，主要省在介面呼叫和 `any` 裝箱。
5. 進階：寫一個迷你 Parser，只支援 SELECT ... FROM ... WHERE col op 常數；再讓它接上第 124 堂的 KV 引擎當 Scan 的資料來源。
6. 參考：CMU 15-445 的 BusTub 專案（C++）、sqlparser-rs（Rust）、DuckDB 原始碼中的 src/execution。

---

## 十、小測驗（答案將於下一堂開頭公布）

1. **基數估計題**：users 表有 1,000,000 列，city 的 NDV 是 100，district（行政區）的 NDV 是 1,000，每個 district 只屬於一個 city，資料大致平均分布。查詢條件是 WHERE city = '台北' AND district = '信義區'。(a) 用獨立性假設，優化器估計幾列？(b) 實際大約幾列？差幾倍？這會讓優化器做出什麼錯誤選擇？(c) 在 PostgreSQL 怎麼修正？

2. **Volcano vs 向量化題**：(a) 對 1,000 萬列做 WHERE amount > 1000 再 SUM(amount)，說出向量化執行比 Volcano 快的至少兩個原因。(b) 為什麼「用主鍵查一筆訂單」這類 OLTP 查詢，幾乎得不到向量化的好處？

3. **Join 代價題**：orders 有 1,000,000 列、占 20,000 頁，orders.customer_id 上有 B+Tree 索引。篩選後的台北客戶有 200 位，每位平均 100 筆訂單，而且這些訂單分散在不同頁上。假設一次索引查找要讀 3 頁，每筆訂單再讀 1 頁（全部算隨機讀，random_page_cost = 4），循序讀 seq_page_cost = 1，其他 CPU 成本忽略不計。(a) 分別算出 Nested Loop + 索引和 Hash Join（循序掃 orders）的成本，優化器會選哪個？(b) 如果篩選後只剩 2 位客戶呢？(c) 如果統計資料過期，優化器以為只有 2 位、實際有 200 位，會發生什麼事？

<details><summary>參考答案</summary>

1. **基數估計題**：(a) 獨立性假設：1,000,000 × 1/100 × 1/1,000 = **10 列**。(b) 實際上「信義區」一定在台北，district 決定了 city，所以 city = '台北' 這個條件幾乎沒有再篩掉任何列。真實結果約 1,000,000 × 1/1,000 = **1,000 列**，低估了 100 倍。優化器以為只有 10 列，可能會選 nested loop join、把這邊當成外層，或不做平行化；實際 1,000 列時，內層就要被查 1,000 次，查詢變慢很多。(c) PostgreSQL 用 `CREATE STATISTICS st_city_district (dependencies) ON city, district FROM users;` 再 `ANALYZE users;`，讓優化器知道兩欄有函數相依。也可以改寫查詢，只留 district 條件。

2. **Volcano vs 向量化題**：(a) 向量化比較快的原因：① 函式呼叫與介面動態分派（Go 的 interface 呼叫、C# 的虛擬方法）從每列一次降到每批一次，1,000 萬列從 1,000 萬次降到大約 9,766 次；② 緊湊的 for 迴圈處理連續的 []int64，CPU cache 和預取效果好（第 10 堂），編譯器也比較容易做迴圈展開或 SIMD（第 54 堂）；③ 分支預測比較穩定，也可以寫成無分支（branchless）的版本。(b) OLTP 查詢例如「用主鍵查一筆訂單」，只讀幾列，時間主要花在 B+Tree 走訪、鎖、網路往返和交易處理上，每列的直譯成本占比很小，所以一批一批處理幾乎沒有好處。而且查詢計畫很短，資料本身也是列式（row）儲存，硬轉成向量還要多一次複製。

3. **Join 代價題**：(a) Nested loop + 索引：200 × (3 + 100) = 20,600 次隨機頁讀取，× 4 = **82,400**。Hash join：循序掃 orders 20,000 頁 × 1 = **20,000**（建 200 列的雜湊表成本很小）。所以選 **hash join**。(b) 只剩 2 個客戶：2 × 103 × 4 = **824**，遠小於 20,000，改選 **nested loop + 索引**。(c) 如果統計資料舊了，優化器以為只有 2 個客戶、實際有 200 個，它就會選 nested loop，實際成本約 82,400，比 hash join 貴 4 倍多。這就是 `EXPLAIN ANALYZE` 裡「估計列數」和「實際列數」差很多時要先跑 ANALYZE 的原因。

</details>
