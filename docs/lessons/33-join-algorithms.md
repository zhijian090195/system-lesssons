# 第 33 堂：Join 演算法

> **位置**：資料庫系統 → 查詢層的「執行器」。上一堂我們看到優化器會在 Nested Loop、Hash Join、Merge Join 之間挑一個；這一堂就打開這三個黑盒子，看它們各自怎麼把兩張表「配對」起來、成本差多少、什麼時候該用哪一個。這也是之後分散式資料庫（分片、Spark）裡 shuffle join、broadcast join 的基礎。

## 0. 先公布第 32 堂測驗答案

1. **不是 bug**。95% 的列都要回傳時，走索引等於幾乎每列都隨機讀一次 heap，比一次循序掃整張表貴得多；優化器靠 MCV 統計知道 `completed` 佔 95%，選 Seq Scan 是對的。要讓查 pending 更快、索引更小，建**部分索引**：`CREATE INDEX idx_orders_pending ON orders (created_at) WHERE status = 'pending';`，只收 0.1% 的列，小到容易留在 buffer pool；只需少數欄位時再加 `INCLUDE` 做成 covering index，走 Index Only Scan。
2. **原因**：`u.CreatedAt.Date` 被翻成 `date_trunc('day', created_at)` 之類的表達式，欄位被包在函式裡，B+Tree 存的是原始 `created_at`，條件不是 sargable，用不上索引。**修法一**（推薦）：改成範圍條件讓欄位裸露：`Where(u => u.CreatedAt >= today && u.CreatedAt < today.AddDays(1))`。**修法二**：建表達式索引，例如 `CREATE INDEX ON users ((created_at::date))`（timestamptz 要先處理時區，表達式必須是 IMMUTABLE），並確認 EF 產生的 SQL 和索引表達式完全一致。
3. **發生的事**：優化器以為外層只有 10 列，選了 Nested Loop（內層查 10 次很便宜），實際有 25 萬列，內層被執行 25 萬次。**依序檢查**：(a) 統計是否過期：看 `last_analyze / last_autoanalyze`，手動 `ANALYZE`；(b) 是否有**相關欄位**被當成獨立估計，必要時 `CREATE STATISTICS`，或調高該欄的統計取樣；(c) 函式、型別轉換、參數化（generic plan / 參數嗅探）讓估計失準；(d) 內層 join 欄位有沒有索引。修好統計後通常會自動換成 Hash Join；SQL Server 可用 `OPTION (RECOMPILE)`；hint 或 `SET enable_nestloop = off` 只當驗證假設的最後手段。

## 1. 問題是什麼？

```sql
SELECT u.name, o.amount
FROM orders o JOIN users u ON o.user_id = u.id
WHERE o.created_at >= '2026-11-01';
```

邏輯上 join 就是「兩張表的笛卡兒積，再留下符合條件的那幾對」。但沒有人真的去做笛卡兒積：10 萬筆 × 4 萬筆 = 40 億對。三種 join 演算法，其實就是三種**避免把每一對都比一次**的策略：

| 策略 | 核心想法 | 生活比喻 |
|---|---|---|
| Nested Loop | 外層每一列，去內層找配對 | 拿著名單一個個去翻通訊錄 |
| Sort-Merge | 兩邊先排序，再像拉拉鍊一樣同步往下走 | 兩疊按學號排好的考卷，一起翻 |
| Hash | 把小的那邊做成雜湊表，大的那邊逐列查表 | 先把通訊錄做成「姓名 → 電話」的字典 |

下面用一個固定的例子算成本（以「讀寫幾個頁」計，這是第 23、27 堂講的單位）：

- **R = orders**：M = 1,000 頁，m = 100,000 列
- **S = users**：N = 500 頁，n = 40,000 列
- buffer pool 給這個 join 用的頁數 B = 100
- 假設一次頁 I/O 約 0.1 ms

## 2. Nested Loop Join（巢狀迴圈）

### 2.1 最笨的版本：Simple NLJ

```text
for each row r in R:          // 外層 (outer)
    for each row s in S:      // 內層 (inner)
        if r.user_id == s.id: emit(r, s)
```

成本：讀一次 R，然後**每一列** R 都把 S 整張掃一遍：
**M + m × N = 1,000 + 100,000 × 500 ≈ 5,000 萬次 I/O ≈ 1.4 小時**。

### 2.2 Block NLJ：一次拿一大塊外層

改進：不是「每一列」掃一次內層，而是把外層**一次讀 B−2 頁**進記憶體（留 1 頁給內層、1 頁給輸出），內層每掃一遍，就跟這一大塊所有列比對。

成本：**外層頁數 + ⌈外層頁數 / (B−2)⌉ × 內層頁數**。
讓**小表當外層**：500 + ⌈500/98⌉ × 1,000 = 500 + 6 × 1,000 = **6,500 次 I/O ≈ 0.65 秒**。

> 規則一：**NLJ 永遠讓小的那邊當外層**。如果小表整張塞得進記憶體（N ≤ B−2），成本直接降到 M + N，只掃一遍。

### 2.3 Index NLJ：內層有索引

如果 `users.id` 有 B+Tree 索引（主鍵一定有），內層不用掃，直接用索引查：

成本：**M + m × C**，C 是一次索引查找的成本（B+Tree 高度 3-4，上層通常在 buffer pool 裡，實際約 1-3 次 I/O）。

這就是 OLTP 最常見的 join：**外層很少列 + 內層有索引**，例如「查某個使用者最近 20 筆訂單的商品名稱」。外層 20 列 × 每次 2 個 I/O = 40 次 I/O，任何其他演算法都比不上。

但也正是上一堂第 3 題的陷阱：外層一旦從 10 列變 25 萬列，m × C 就爆炸。

## 3. Sort-Merge Join（排序合併）

兩個階段：

1. **Sort**：R 和 S 都按 join key 排序（記憶體放不下就用**外部排序**：先切成多個排好序的 run 寫到磁碟，再多路合併）。
2. **Merge**：兩個指標同時往下走，像拉鍊：

```text
r = R.first(); s = S.first()
while r and s:
    if   r.key < s.key: r = r.next()
    elif r.key > s.key: s = s.next()
    else: 輸出所有 key 相同的 r × s 組合，兩邊一起前進
```

成本：
- 外部排序一張 P 頁的表 ≈ **2P × 趟數**，趟數 = 1 + ⌈log_{B−1}(⌈P/B⌉)⌉
  - R：1 + ⌈log₉₉ 10⌉ = 2 趟 → 2 × 1,000 × 2 = 4,000
  - S：1 + ⌈log₉₉ 5⌉ = 2 趟 → 2 × 500 × 2 = 2,000
- Merge：M + N = 1,500
- 合計 ≈ **7,500 次 I/O**

看起來比 Block NLJ 還貴？但 Sort-Merge 有兩個大殺器：

- **資料本來就排好序**：例如兩邊都走 B+Tree 索引按 key 讀出，或子查詢已經 `ORDER BY`，排序成本是 0，只剩 M + N。
- **結果需要排序**：`... ORDER BY user_id`，merge 完順序天生就對，省掉最後一次排序。

缺點：key 有大量重複時（例如 join 在「國家」欄位上），merge 階段要對重複區段做小型笛卡兒積，可能需要回頭重讀。

## 4. Hash Join（雜湊連接）

### 4.1 記憶體放得下：經典 Hash Join

1. **Build**：讀小表 S，以 join key 建雜湊表（key → 列）。
2. **Probe**：逐列讀大表 R，用 r.user_id 去雜湊表查，命中就輸出。

成本：**M + N = 1,500 次 I/O**，每列查表是 O(1)。這是**大表 join、等值條件、沒有好索引**時的王者，也是分析型查詢（報表、數倉）最常見的計畫。

### 4.2 記憶體放不下：Grace Hash Join（分區）

S 有 500 頁，B 只有 100 頁，雜湊表塞不下怎麼辦？先**分區**：

```mermaid
flowchart LR
  subgraph P1["階段一：Partition（用 h1）"]
    R[(orders R)] -->|"h1(user_id) mod k"| RP["R0 R1 ... Rk-1<br/>寫回磁碟"]
    S[(users S)] -->|"h1(id) mod k"| SP["S0 S1 ... Sk-1<br/>寫回磁碟"]
  end
  subgraph P2["階段二：逐對 Build + Probe（用 h2）"]
    SP -->|Si 建雜湊表| HT[記憶體雜湊表]
    RP -->|Ri 逐列 probe| HT
    HT --> OUT[結果]
  end
```

關鍵：用**同一個雜湊函式**分區，所以 user_id = 42 的訂單一定落在 R_i，id = 42 的使用者一定落在 S_i，**只需要比對同號的分區**。每個 S_i 夠小就能放進記憶體。

成本：分區時讀寫各一次（2(M+N)），再各讀一次做 build/probe（M+N）→ **3(M+N) = 4,500 次 I/O ≈ 0.45 秒**。

如果某個分區還是太大（資料傾斜，例如某個超級大客戶佔一半訂單），就對那個分區**再分區一次**（遞迴分區），或改用其他策略。

在 PostgreSQL 的 `EXPLAIN ANALYZE` 裡，你會看到：

```text
Hash Join  (actual time=... rows=98213 loops=1)
  Hash Cond: (o.user_id = u.id)
  ->  Seq Scan on orders o ...
  ->  Hash  (actual rows=40000 loops=1)
        Buckets: 65536  Batches: 1  Memory Usage: 3201kB
        ->  Seq Scan on users u ...
```

**`Batches: 1`** 代表整個 build 端塞進了 `work_mem`；**`Batches: 16`** 代表它被迫做了 Grace 式的分區，寫了暫存檔到磁碟。

### 4.3 Hash Join 的限制

- **只支援等值條件**（`=`）。`a.x < b.y`、`BETWEEN`、`LIKE` 都不能用雜湊。
- build 完之前不會輸出第一列（blocking），對「`LIMIT 10` 只要前幾筆」不友善，這時 Index NLJ 可能更快拿到第一筆。

## 5. 三種演算法總比較

以本例（M=1,000、N=500、B=100）：

| 演算法 | 成本公式 | 本例 I/O | 適用條件 | 支援非等值？ |
|---|---|---|---|---|
| Simple NLJ | M + m·N | ≈ 5,000 萬 | 幾乎不該用 | ✅ |
| Block NLJ（小表外層） | N + ⌈N/(B−2)⌉·M | 6,500 | 小表、無索引、非等值 join | ✅ |
| Index NLJ | M + m·C | 視外層列數 | **外層少**、內層有索引（OLTP） | ✅（索引支援範圍即可） |
| Sort-Merge | sort(R)+sort(S)+M+N | 7,500（已排序時 1,500） | 已排序或需要排序輸出 | 部分（範圍條件可做） |
| Hash（放得下） | M + N | 1,500 | 大表、等值、build 端放得進記憶體 | ❌ |
| Grace Hash | 3(M+N) | 4,500 | 大表、等值、記憶體不夠 | ❌ |

優化器做的事，就是拿上一堂的「列數估計」代入這些公式，挑最便宜的那個。**估錯列數 → 公式算錯 → 選錯演算法**，這就是第 32 堂第 3 題的完整因果鏈。

```mermaid
flowchart TD
  A[兩張表要 join] --> B{外層估計列數很少<br/>且內層 join 欄位有索引？}
  B -- 是 --> NL[Index Nested Loop]
  B -- 否 --> C{等值條件？}
  C -- 否 --> D{資料已排序 / 可用範圍？}
  D -- 是 --> MJ[Sort-Merge / 範圍 Join]
  D -- 否 --> BNL[Block Nested Loop]
  C -- 是 --> E{兩邊已按 key 排序<br/>或結果需要排序？}
  E -- 是 --> MJ2[Sort-Merge Join]
  E -- 否 --> HJ[Hash Join<br/>放不下就 Grace 分區]
```

## 6. 連結到你的日常：其實你天天在手寫 join

### 6.1 N+1 查詢 = 應用層的 Nested Loop

```csharp
// C#：每張訂單去資料庫查一次使用者
var orders = await db.Orders.Where(o => o.CreatedAt >= start).ToListAsync();
foreach (var o in orders)
{
    var user = await db.Users.FindAsync(o.UserId);   // 每次一個網路來回
    Console.WriteLine($"{user!.Name} {o.Amount}");
}
```

這就是 **Index NLJ**，只是每一次「內層查找」不是 2 次頁 I/O，而是**一次網路來回**（同機房約 0.5-1 ms，跨區更多）。1 萬張訂單 = 1 萬次來回 ≈ 5-10 秒，而資料庫自己做 Hash Join 只要幾十毫秒。

修法：
- 讓資料庫 join：`db.Orders.Include(o => o.User)` 或投影 `Select(o => new { o.User.Name, o.Amount })`。
- 或者自己在應用層做 **Hash Join**：先收集所有 UserId，用一次 `WHERE id IN (...)`（或 PostgreSQL 的 `= ANY(@ids)`）把使用者全撈回來，做成 Dictionary，再逐張訂單查表。

### 6.2 Go 手寫 Hash Join

微服務架構下，訂單和使用者常在不同服務、不同資料庫，資料庫幫不了你，只能自己 join：

```go
type Order struct{ ID, UserID int64; Amount float64 }
type User  struct{ ID int64; Name string }

func hashJoin(orders []Order, users []User) []string {
    // Build：小的那邊（users）建雜湊表
    idx := make(map[int64]User, len(users))
    for _, u := range users {
        idx[u.ID] = u
    }
    // Probe：大的那邊逐列查表
    out := make([]string, 0, len(orders))
    for _, o := range orders {
        if u, ok := idx[o.UserID]; ok {
            out = append(out, fmt.Sprintf("%s %.2f", u.Name, o.Amount))
        }
    }
    return out
}
```

這就是第 4.1 節的演算法，O(m + n)。如果改成兩層 for 迴圈，就是 O(m × n) 的 Simple NLJ。LINQ 的 `orders.Join(users, o => o.UserId, u => u.Id, ...)` 底層也是 build 一個 lookup（雜湊表）再 probe。

### 6.3 預告：分散式 Join

資料分散在多台機器（第 35 堂分片、第 57 堂 Spark）時，Hash Join 的「分區」概念直接變成網路操作：

- **Broadcast Join**：小表很小（例如幾十 MB 的國家代碼表），直接複製一份給每台機器，大表不用動。Spark 的 `spark.sql.autoBroadcastJoinThreshold` 就是這個門檻。
- **Shuffle Hash Join**：兩邊都很大，就用**同一個雜湊函式**把兩張表的資料按 key 重新分送到各台機器（shuffle），然後每台機器在本地做 Hash Join，正是 Grace Hash Join 的「分區」，只是分區寫到了**別台機器**而不是磁碟。
- **Co-located Join**：如果兩張表本來就按同一個 key 分片（例如 orders 和 users 都按 user_id 分片），連 shuffle 都省了。這就是分片鍵設計這麼重要的原因之一。

## 7. 一句話總結

**Join 演算法就是三種避免「每對都比一次」的方法：Nested Loop 靠「外層少、內層有索引」取勝，Sort-Merge 靠「資料已排序」取勝，Hash Join 靠「等值條件 + 雜湊表」在大表上取勝；記憶體不夠時 Hash Join 會分區（Grace），而同樣的分區想法到了分散式系統就叫 shuffle。**

## 8. 小測驗

1. 某個報表查詢的 `EXPLAIN ANALYZE` 顯示 `Hash Join`，底下的 Hash 節點寫著 `Batches: 32  Memory Usage: 4096kB`，查詢跑了 12 秒，而且伺服器磁碟 I/O 很高。這代表什麼？你可以從哪幾個方向讓它變快？
2. 你在一個 C# 服務裡看到這段程式：先撈出 5,000 張訂單，然後 `foreach` 每張訂單 `await db.Users.FindAsync(o.UserId)`。從 join 演算法的角度，這是哪一種 join？成本大概取決於什麼？請給出兩種改寫方式。
3. 你要把每張訂單對應到它的價格級距：`SELECT ... FROM orders o JOIN price_tiers t ON o.amount >= t.min_amount AND o.amount < t.max_amount`。優化器能用 Hash Join 嗎？為什麼？如果 orders 有 1,000 萬列、price_tiers 只有 20 列，你預期它會選哪種演算法？成本大概如何？

<details><summary>參考答案</summary>

1. **代表**：build 端（被做成雜湊表的那張表）放不進 `work_mem`，PostgreSQL 被迫做 Grace Hash Join，把兩邊都切成 32 個分區寫到暫存檔，再一對一對讀回來 build/probe，所以多了大量磁碟寫讀（約 3(M+N) 而不是 M+N）。**加速方向**：(a) 對這個查詢調高 `work_mem`（`SET LOCAL work_mem = '256MB'`，不要全域調，因為每個連線的每個 hash/sort 節點都會用一份）；(b) 讓 build 端變小：確認優化器挑的是較小的那邊、在 join 之前先用 WHERE 過濾、只 SELECT 需要的欄位（雜湊表存的是整列）；(c) 確認統計資訊正確，避免把大表誤估成小表拿去 build；(d) 若有資料傾斜導致某些分區特別大，考慮先處理熱點 key；(e) 報表類查詢可以改用預先彙總的表或物化檢視。
2. **這是應用層的 Index Nested Loop Join**：外層是 5,000 張訂單，內層每次用主鍵索引查一個使用者。成本主要取決於**外層列數 × 每次網路來回延遲**（5,000 × ~1 ms ≈ 5 秒），資料庫端的索引查找反而很便宜。EF Core 的 change tracker 可能讓重複的 UserId 命中本地快取，但沒命中的仍是一次來回。**改寫一**：讓資料庫做 join，`db.Orders.Where(...).Select(o => new { o.Amount, o.User.Name })` 或 `.Include(o => o.User)`，一次查詢，資料庫自己選 Hash Join 或 Index NLJ。**改寫二**：應用層 Hash Join，`var ids = orders.Select(o => o.UserId).Distinct().ToList(); var users = await db.Users.Where(u => ids.Contains(u.Id)).ToDictionaryAsync(u => u.Id);`，再逐張訂單查 Dictionary，只有 2 次來回。
3. **不能用 Hash Join**：雜湊只能判斷「相等」，`>=` / `<` 這種範圍條件無法透過雜湊值定位，相近的金額會被打散到不同桶。**預期選擇**：Nested Loop，而且讓 price_tiers（20 列，1 頁）當成放在記憶體的那一邊：掃一遍 orders，每一列去和記憶體裡 20 個級距比對。I/O 成本約等於掃一遍 orders（M + 1），CPU 成本約 1,000 萬 × 20 = 2 億次比較，現代 CPU 幾秒內可完成。PostgreSQL 常會在內層加一個 `Materialize` 節點把 price_tiers 快取起來。若 orders.amount 有索引，也可以反過來用 price_tiers 當外層（20 列），對每個級距做一次 orders 的 Index Range Scan，在只取部分訂單時更快。另一個常見寫法是把級距做成可排序的邊界，用 Sort-Merge 式的範圍 join，或在應用層用二分搜尋。

</details>
