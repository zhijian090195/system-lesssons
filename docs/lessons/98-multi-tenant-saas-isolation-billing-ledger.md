# 第 98 堂：多租戶 SaaS 隔離與計費系統底層（Row-Level Security、Pool vs Silo、Usage Metering 與 Double-Entry Ledger 複式記帳）

> **整體架構定位**：這堂課把前面學過的**隔離與容器思維（第 12 堂）**、**B+Tree 索引與交易隔離／鎖（第 24、28～31 堂）**、**連線池（第 94 堂）**、**冪等性與事件驅動（第 77、89 堂）**以及**時序／分析聚合（第 78、88 堂）**串在一起，直接面對真實商業軟體最致命的兩道關卡：**「怎麼保證 A 客戶永遠看不到 B 客戶的一筆資料？」**以及**「怎麼保證向客戶收的每一分錢都對得上帳、禁得起併發與稽核？」**

---

## 0. 先公布第 97 堂小測驗重點解答

1. **Event Loop 執行順序與畫面凍結**：
   - **(a)** 輸出順序：**`1 → 5 → 3 → 4 → 2`**。原因：同步程式碼（`1`、`5`）最先在 Call Stack 跑完；接著在進入渲染或下一個 Macrotask 之前，瀏覽器會把所有 Microtask（`Promise.then` 的 `3` 與 `queueMicrotask` 的 `4`，照 FIFO 順序）全部清空；最後才會執行下一個 Macrotask（`setTimeout` 的 `2`）。
   - **(b)** 遞迴的 **`Promise.resolve().then(loop)`** 會凍結整個分頁。因為 Event Loop 在每個 Macrotask 結束後，**必須清空 Microtask Queue（包含執行途中新增的）**才會進入 Rendering Opportunity 與處理點擊，造成 **Microtask Starvation**。`setTimeout(loop, 0)` 每次只排進下一個 Macrotask，本輪結束後仍有空檔渲染畫面與回應輸入。

2. **動畫卡頓與醫學影像 Canvas 除錯**：
   - **(a)** ① **Layout Thrashing（強制同步排版）**：讀寫交錯迫使瀏覽器對 100 個元素重算 100 次 Layout。改法：拆成**先全部讀取、再全部寫入**兩階段。② **動畫觸發 Layout/Paint**：改 `left/top` 會讓主執行緒每幀重跑 Layout → Paint → Composite。改法：改用 **`transform: translate3d(x, y, 0)`**，交給 Compositor Thread 與 GPU 搬移圖層。
   - **(b)** 全域套用 `* { will-change: transform; }` 會讓所有元素都被升級成獨立 **GPU Compositing Layer**，各自佔用獨立的 VRAM 與圖層樹開銷，引發 **Layer Explosion** 導致手機記憶體耗盡閃退。正確原則：**只對當下正在動畫的少數元素套用，結束後移除**。

3. **Blazor / React / AI 串流實務判斷**：
   - **(a)** Blazor Server 每次更新都要經 **SignalR（WebSocket）** 往返伺服器計算 diff 再回傳 DOM patch，高頻 `mousemove` 會受 RTT 延遲與伺服器資源限制。改用 **Blazor WASM + Canvas** 時：① 把靜態底圖與動態框選拆成**雙層 Canvas**，滑鼠移動只重繪上層；② 拖曳平移縮放先用 CSS `transform`，放開後再重繪清晰像素；③ 把影像解碼與重運算丟給 **Web Worker / OffscreenCanvas**，並用**批次／TypedArray** 減少高頻 JS Interop 序列化開銷。
   - **(b)** ① 用可變緩衝區（如 `useRef` 或模組變數）累積 SSE chunk，**不要每收一個 chunk 就呼叫 `setState`**；② 用 **`requestAnimationFrame`** 節流，每個螢幕幀（60Hz 約 16.6ms）最多 flush 一次；③ Markdown 解析做分段快取：已完成的歷史段落透過 `memo` 凍結不重解析，每幀只 parse 正在輸出的最後一段。

---

## 一、為什麼多租戶 SaaS 最容易死在「資料外洩」與「帳務差一分錢」？

寫單一公司內部系統時，資料表就是全部人的，收錢也是固定月費。但只要系統開始做成**多租戶 SaaS（Multi-Tenant SaaS）**——例如你賣給多家診所、中小企業或電商的 ERP、POS、AI 客服、電子發票平台——底層立刻會冒出五個經典地雷：

1. **漏寫一次 `WHERE tenant_id = ?`**：某支報表 API、後台匯出腳本或原生 SQL 忘記加條件，A 客戶直接看到 B 客戶的病歷或發票，信任一次歸零。
2. **吵鬧鄰居（Noisy Neighbor）**：租戶 A 突然跑一張沒索引的年度大報表，打滿 DB 連線池與 CPU，結果租戶 B 的結帳 API 跟著全部 Timeout。
3. **連線池交叉污染**：用了 PgBouncer 卻在 Session 層設 `tenant_id`，連線歸還池子後被租戶 B 借走，查詢範圍瞬間串台。
4. **用量重複計費或漏算**：Webhook 重試、網路逾時重送、跨午夜／跨月底的晚到事件，加上用 `float`/`double` 算金額，月底帳單對不起來。
5. **直接 `UPDATE wallets SET balance = balance - 10`**：併發雙花（Double Spend）、中途當機不知道誰扣的、客戶要求退款或稅務稽核時拿不出完整流水帳。

這堂課把這五個地雷拆成四大底層支柱：**隔離模型（Silo / Bridge / Pool）→ 資料庫強制隔離（RLS）→ 用量計費管線（Usage Metering）→ 不可變複式記帳（Double-Entry Ledger）**。

---

## 二、三大隔離架構：Silo、Bridge、Pool

多租戶隔離本質上是在**「隔離強度／法規合規」**與**「單位成本／維運效率」**之間做取捨。業界通常分成三種模型：

~~~mermaid
flowchart TB
    subgraph Silo["Silo 模型（完全獨立）"]
        A1["App / Container (Tenant A)"] --> DB1[("專屬 DB A")]
        A2["App / Container (Tenant B)"] --> DB2[("專屬 DB B")]
    end

    subgraph Bridge["Bridge 模型（共叢集、分 DB / Schema）"]
        B["共用 API 服務"] --> C{"Tenant Router"}
        C --> SA[("Schema / DB: tenant_a")]
        C --> SB[("Schema / DB: tenant_b")]
    end

    subgraph Pool["Pool 模型（共表 + RLS）"]
        P["共用 API 服務"] --> PT[("共用資料表<br/>(tenant_id + RLS)")]
    end
~~~

| 維度 | Silo（獨立部署 / 獨立 DB） | Bridge（共 DB 叢集，獨立 Schema / DB） | Pool（共用資料表 + `tenant_id`） |
| :--- | :--- | :--- | :--- |
| **資料隔離強度** | 最高（實體／邏輯邊界徹底切開） | 中高（靠權限與 Schema 隔離） | 依賴應用層 + RLS + 測試紀律 |
| **單租戶成本 / 密度** | 最低（閒置資源浪費大，小客戶養不起） | 中等（Schema 數千以上時 Metadata 會膨脹） | **最高**（最適合 SMB、免費／低單價方案） |
| **Noisy Neighbor 影響** | 幾乎無（各自配額） | 中（共用同顆 DB 的 CPU / IOPS / 記憶體） | 高（需靠連線限流、查詢逾時與索引控制） |
| **Schema 遷移（第 94 堂）** | 麻煩（N 份部署／DB 要逐一遷移與監控） | 麻煩（N 個 Schema 跑遷移，容易卡在部分失敗） | **簡單**（一次遷移全體生效，但要零停機） |
| **單租戶備份還原 / 退租刪資料** | **超簡單**（直接還原或刪整個 DB） | 簡單（針對單一 Schema/DB dump 或 drop） | 較麻煩（需依 `tenant_id` 邏輯匯出／刪除） |
| **典型場景** | 大型醫院、銀行、政府、客製合約 | 中大型 B2B、需地區駐留或客製欄位 | SaaS 大多數方案、POS、AI 工具訂閱 |

### 實務上最聰明的做法：分層混合（Tiered Multi-Tenancy）

不需要非黑即白。**Free / Starter 租戶放進 Pool**（壓低 RM/月成本、好部署）；付高額年費的 **Enterprise / 醫療法規租戶放進 Silo**（給獨立 Azure SQL / Cloud SQL 實例甚至獨立容器與 KMS 金鑰）。

關鍵設計技巧是從第一天就讓程式碼**透過 Control Plane（租戶路由表）解析連線**，而不是寫死單一 `ConnectionString`。就算 MVP 階段全部租戶都在同一個 Pool DB，只要每個請求先拿到 `TenantContext { TenantId, IsolationMode, DsnKey }`，日後把某個大客戶無痛搬到獨立 Silo DB，幾乎不必改業務邏輯。

---

## 三、資料庫層最後一道防線：Row-Level Security（RLS）

在 C#（EF Core **Global Query Filter**）或 Go（Repository 強制傳入 `tenantID`）寫過濾條件很重要，但**它們只保護「有走過 ORM／封裝層」的程式碼**。只要有一天有人寫了一段 Raw SQL、Dapper 查詢、手動跑資料修復腳本，或者誤用 `.IgnoreQueryFilters()`，防線就會被繞過。

**PostgreSQL 的 Row-Level Security（RLS）** 讓資料庫引擎自己替每一句 `SELECT / INSERT / UPDATE / DELETE` 自動加上 `WHERE tenant_id = ...`，就像裝在資料表門口的硬體閘門。

### 標準安全寫法（避開三個致命地雷）

```sql
-- 1. 啟用 RLS
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;

-- 地雷一：資料表擁有者（table owner）預設會繞過 RLS！
-- 一定要加 FORCE，否則你用同一個 DB 帳號建表兼跑 API，RLS 形同虛設。
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;

-- 2. 建立讀取與寫入策略（USING 管讀／刪／改前篩選；WITH CHECK 管寫入後的新列）
CREATE POLICY invoice_tenant_isolation ON invoices
  USING (
    tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid
  )
  WITH CHECK (
    tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid
  );
```

注意這段 SQL 裡藏著三個非常關鍵的工程細節：

1. **地雷一：`FORCE ROW LEVEL SECURITY` 與 `BYPASSRLS`**。
   正式環境的 API 帳號應該用**非 superuser、無 `BYPASSRLS` 權限**的一般角色；同時加上 `FORCE ROW LEVEL SECURITY`，避免連 owner 都意外繞過。只有跨租戶維運工具／遷移腳本才使用獨立高權限帳號。
2. **地雷二：Fail-Closed（預設拒絕，而非預設放行或噴錯）**。
   `current_setting('app.current_tenant_id', true)` 的第二個參數 `true` 代表「找不到變數時回傳 `NULL` 而不是拋例外」；外層再包 `NULLIF(..., '')` 把空字串轉成 `NULL`。因為在 SQL 三值邏輯裡 `tenant_id = NULL` 結果是 `UNKNOWN`（視為 false），**就算某支程式忘記設定 tenant_id，也只會查到 0 筆、寫入失敗，絕不會意外洩漏全部租戶的資料！**
3. **地雷三：PgBouncer Transaction Pooling 的連線污染（連結第 94 堂）**。
   如果 API 前面掛了 PgBouncer（Transaction mode），**絕對禁止用 Session 層級的 `SET app.current_tenant_id = '...'`**，因為交易結束後連線會還給池子，下一個借到這條連線的請求可能還殘留著上個租戶的 ID！必須使用 **Transaction 層級的設定**：

```sql
-- 正確：參數化、防 SQL Injection，且僅在當前 Transaction 有效，COMMIT/ROLLBACK 自動清空
SELECT set_config('app.current_tenant_id', $1, true);
```

（第三個參數 `is_local = true` 等效於 `SET LOCAL`，但支援參數化綁定，比字串拼接 `SET LOCAL` 安全得多。）

### 在 Go 與 C# 怎麼落實「應用層 + DB 層雙重保險」？

- **Go（`pgx`）**：封裝一個強制入口 `WithTenantTx(ctx, pool, tenantID, fn)`，開啟交易 → `SELECT set_config('app.current_tenant_id', $1, true)` → 執行業務邏輯 → Commit/Rollback。Code Review 規定業務 handler 拿不到裸 `pool`，只能呼叫 `WithTenantTx`。
- **C#（.NET Core / EF Core）**：同時保留 **Global Query Filter**（讓 LINQ 與開發階段早早攔錯、也方便套用到快取鍵與索引）＋ **`DbConnectionInterceptor` / 交易層執行 `set_config(..., true)`**。雙重防線之下，就算某段 Dapper 或 SQL 漏寫 `WHERE`，DB 依然幫你守住。
- **索引設計（連結第 24 堂 B+Tree）**：Pool 表的複合索引幾乎都該**把 `tenant_id` 放第一欄**（例如 `(tenant_id, created_at DESC)`），否則每個查詢加上 RLS 條件後仍要掃描大量別人的索引葉節點。

---

## 四、Noisy Neighbor 防護：隔離資料之後，還要隔離資源

資料沒外洩不代表不會互相拖死。如果一個租戶突然匯入 10 萬筆商品或狂打報表 API，共用 Pool 的系統需要四道緩衝墊：

1. **分級速率限制（Per-Tenant Rate Limit，連結第 77 堂）**：用 Redis / Token Bucket 依 `tenant_id` 做限流（Starter 50 req/s、Pro 300 req/s），超出直接回 `429 Too Many Requests`，別讓一個租戶吃光整個後端的執行緒或 DB 連線。
2. **交易與查詢逾時**：設定 `SET LOCAL statement_timeout = '3s'`（前台 API），防止單條爛查詢鎖住資源；大型批次報表改走 **Read Replica** 或分析庫，不跟前台結帳搶同一顆主庫。
3. **非同步佇列公平調度（Weighted Fair Queuing）**：不要讓租戶 A 丟 5 萬筆批次任務（例如批量開電子發票／OCR 文件）塞滿單一 Queue，把租戶 B 的 1 筆任務擋在後面 30 分鐘。可以採 **Per-Tenant 虛擬佇列／Round-Robin 消費**，或把「即時單筆」與「批次大任務」拆成兩條 Queue。
4. **外圍資源前綴隔離**：Redis 快取 Key（`t:{tenantId}:menu:v1`）、物件儲存路徑（`s3://bucket/{tenantId}/...`）、Message Header 都必須帶 `tenant_id`，防止跨租戶快取命中（Cache Poisoning）或簽名 URL 誤發。

---

## 五、Usage Metering（用量計費管線）：從原始事件到不可否認的帳單

現代 SaaS（特別是 AI API、簡訊、OCR、發票張數、雲端儲存）越來越常採用**用量計費（Usage-Based Pricing）**。寫一個 `counter++` 看起來很簡單，真正上線收錢卻有四個大坑：

1. **重複送達（At-least-once）**：網路逾時重試，同一次 LLM 呼叫或 Webhook 送到兩次，沒有去重就會向客戶重複收費。
2. **晚到與跨期事件（Late-arriving Events）**：邊緣節點或離線 POS 斷網半小時才補傳，事件發生在 `23:55`（上月帳期），伺服器收到已是 `00:25`（本月帳期）。
3. **浮點數誤差**：`0.1 + 0.2 = 0.30000000000000004`，乘上百萬次呼叫和稅率，對帳永遠差幾分錢。
4. **月中改價／升方案**：如果你月底才拿「今天的價格表」回頭乘「整個月份的總量」，舊用量會被錯算成新價格！

### 可靠的 Metering 管線架構

~~~mermaid
flowchart LR
    API["API Gateway / Worker<br/>(C# / Go)"] -->|"同交易寫入 Outbox"| Q["Kafka / Queue"]
    Q --> ING["冪等收集器<br/>UNIQUE(idempotency_key)"]
    ING --> RAW[("不可變用量事件表<br/>usage_events (Append-only)")]
    RAW --> AGG["視窗聚合 (Watermark / 寬限期)<br/>Hourly / Daily Rollups"]
    AGG --> RATE["計價引擎 Rating Engine<br/>(綁定價格版本快照)"]
    RATE --> INV["帳單快照 Invoice<br/>(不可變 + 稅額進位規則)"]
    INV --> LED[("複式記帳帳本<br/>Double-Entry Ledger")]
~~~

關鍵設計原則（只有四條，卻能擋掉 99% 帳務災難）：

- **每筆用量帶 `idempotency_key`（連結第 77 堂）**：例如 `{tenant_id}:{source}:{request_id}`，在寫入端靠 DB `UNIQUE` 約束去重（`INSERT ... ON CONFLICT (idempotency_key) DO NOTHING`）。就算重送 100 次，只會計一次費。
- **時間分「事件發生時間（`occurred_at`）」與「系統收到時間（`ingested_at`）」**：帳期結算加上 **Grace Period（寬限期，例如關帳後多等 24 小時收遲到事件）**；超過寬限期才補傳的事件，**絕不竄改已開立的舊帳單**，而是開一張下一期的調整項／Credit Note（這點跟馬來西亞 **MyInvois** 等合規電子發票制度的原則完全一致）。
- **永遠用整數最小單位（Minor Units）或固定精度 `decimal`**：馬幣用 `sen`（`1 RM = 100 sen`），美金微額 API 用 `micro-dollar`（`10^-6 USD`），在 Go 用 `int64` / `shopspring/decimal`，在 C# 用 `long` / `decimal`，徹底杜絕 `float` / `double`。
- **價格版本快照（Price Version Snapshot）**：每一筆計費結果除了金額，還記錄 `plan_version_id`、`unit_price_snapshot`、`tax_rate_snapshot`。未來就算調價或調整 SST 稅率，舊帳單永遠能 100% 重現當時的計算過程。

---

## 六、Double-Entry Ledger（複式記帳）：為什麼絕不能直接 `UPDATE balance`？

很多開發者第一次做點數包、預付錢包或 POS 儲值時，會寫出這樣的資料表：

```sql
-- 危險寫法：沒有歷史脈絡、無法稽核、容易靜默漂移
UPDATE tenant_wallets SET balance = balance - 3000 WHERE tenant_id = $1;
```

這叫**可變狀態帳（Mutable Balance）**。一旦發生某個 Bug、手動修資料或兩筆並發交易交錯，你永遠查不出「現在這個 RM 70 到底是對還是錯？哪一筆扣款少記了？退款退回去了嗎？」。

**Double-Entry Ledger（複式記帳）** 是人類用了一千多年的防錯資料結構，核心不變量（Invariant）只有兩條：

1. **Append-only（只增不改）**：任何已入帳的紀錄都**禁止 `UPDATE` 或 `DELETE`**。算錯了？新增一筆反向的**補償分錄（Compensating / Reversal Entry）**，永遠保留完整審計軌跡。
2. **借貸必平衡（Zero-Sum）**：每一筆業務交易（**Journal Entry**）至少包含兩筆分錄明細（**Postings**），且同一筆交易的**借方總和一定等於貸方總和**（錢不能憑空產生，也不能憑空蒸發，只能從一個帳戶流到另一個帳戶）。

### 四大常用帳戶類型（SaaS / 支付場景）

- **資產（Assets）**：平台實際擁有的錢或應收款，例如 `platform_bank`、`gateway_clearing`（金流清算中）。
- **負債（Liabilities）**：平台欠別人的錢，例如 `tenant_wallet:{id}`（客戶預付儲值，還沒消耗前是你的負債，不是你的收入！）、`tax_payable`（代收待繳稅款）。
- **收入（Revenue）**：實際提供服務後才認列，例如 `saas_usage_revenue`。
- **費用（Expenses）**：經營成本，例如 `payment_gateway_fee`。

> **信任與透明的底層設計**：把**客戶款項／託管款（Escrow / Pass-through）**與**平台自己的營收帳戶**拆成不同 Ledger Account，就算系統替客戶對接金流或代繳稅費，也一眼分清「哪些錢屬於平台、哪些錢只是代收或客戶餘額」。

### 實例演練：用整數 `sen` 記三筆真實交易

假設租戶 A（`tenant_A`）經歷以下三件事：
1. **儲值 RM 100.00（10,000 sen）**：金流手續費 RM 2.00（200 sen），平台銀行實收 RM 98.00（9,800 sen）。
2. **消耗 RM 30.00（3,000 sen）** 的 API 用量。
3. **發現其中 RM 10.00（1,000 sen）系統誤扣**，做沖正退款回租戶錢包（**不改動 Entry 2！**）。

| 交易 (Journal Entry) | 帳戶 (Account) | 借方 Debit (sen) | 貸方 Credit (sen) | 說明 |
| :--- | :--- | ---: | ---: | :--- |
| **JE-001** 儲值 | `asset:gateway_clearing` | 9,800 | 0 | 金流實收淨額增加 |
| **JE-001** 儲值 | `expense:gateway_fee` | 200 | 0 | 認列金流手續費 |
| **JE-001** 儲值 | `liability:wallet:tenant_A` | 0 | 10,000 | 欠租戶 100 RM 服務額度 |
| *JE-001 檢驗* | *總計* | **10,000** | **10,000** | ✅ 借貸平衡 |
| **JE-002** 扣款 | `liability:wallet:tenant_A` | 3,000 | 0 | 負債減少 30 RM |
| **JE-002** 扣款 | `revenue:usage` | 0 | 3,000 | 認列 30 RM 營收 |
| *JE-002 檢驗* | *總計* | **3,000** | **3,000** | ✅ 借貸平衡 |
| **JE-003** 沖正退款 | `revenue:usage` | 1,000 | 0 | 沖回多認列的 10 RM 收入 |
| **JE-003** 沖正退款 | `liability:wallet:tenant_A` | 0 | 1,000 | 退回 10 RM 額度給租戶 |
| *JE-003 檢驗* | *總計* | **1,000** | **1,000** | ✅ 借貸平衡 |

結算後對帳：
- `tenant_A` 可用餘額 = 貸方合計 `(10,000 + 1,000)` − 借方合計 `(3,000)` = **`8,000 sen`（RM 80.00）**
- 實際營收 = `3,000 - 1,000` = **`2,000 sen`（RM 20.00）**
- 所有交易從頭到尾都能追溯原因、時間、關聯 `idempotency_key`，完全不用動任何舊列。

### 併發安全與效能：怎麼防「雙花超扣」與「`SUM()` 太慢」？

1. **雙層結構（Source of Truth + 物化餘額）**：
   - `journal_entries` 與 `ledger_postings`（Append-only）是**唯一真相來源**。
   - `account_balances(account_id, balance, version, updated_at)` 存目前快取餘額，**在同一筆 DB Transaction 內同步更新**，並加上 `CHECK (balance >= 0)`（針對不允許透支的預付錢包）。
   - 每天半夜跑一支配對任務（Reconciliation），核對 `account_balances.balance == SUM(postings)`，只要差 1 sen 立刻警報。
2. **鎖順序防死結（連結第 9 堂）**：
   - 寫入前先依 **`account_id` 字典序升冪排序**，再執行 `SELECT ... FROM account_balances WHERE account_id IN (...) ORDER BY account_id FOR UPDATE`。這樣「A 轉 B」與「B 轉 A」同時進來時，一定會按同樣順序搶鎖，**徹底杜絕 Deadlock**。
   - 接著在記憶體檢查餘額是否足夠 → 寫入 `journal_entries`（帶 `UNIQUE(idempotency_key)`）→ 寫入 `ledger_postings` → 更新 `account_balances` → Commit。
3. **兩階段入帳（Pending / Posted）**：
   - 遇到耗時不確定額度的操作（例如呼叫 LLM 生成回應，不知道最後會用 200 還是 4,000 tokens），不要等結束才發現錢包餘額變負數。
   - 實務作法是先做一筆 **Pending Hold（預扣凍結，例如鎖住 `available_balance` RM 5.00）** → 呼叫完成知道真實用量 RM 1.20 → 在結算交易裡 **Void/Release 凍結額度並寫入正式 Posted 分錄 RM 1.20**（多餘的 RM 3.80 自動釋放回可用餘額）。這正是信用卡「預授權（Pre-auth）」的同款底層機制。

---

## 七、實務架構檢核表（C# / Go SaaS 上線前必查 6 件事）

1. **隔離邊界**：租戶解析是否統一經過 `TenantContext`／路由層，方便未來把高價客戶從 Pool 升到 Silo？
2. **RLS 雙保險**：PostgreSQL 是否同時開了 `ENABLE` + **`FORCE ROW LEVEL SECURITY`**，API 帳號沒有 `BYPASSRLS`，且用 `set_config(..., $1, true)` 配合 Fail-Closed（`NULLIF`）？
3. **索引與周邊**：Pool 表複合索引是否 `tenant_id` 優先？Redis Key、物件儲存路徑、Queue Message 是否全部帶租戶前綴？
4. **用量去重與精度**：每筆事件都有 `idempotency_key` 嗎？金額全部用整數最小單位或 `decimal`，絕不用 `float/double`？
5. **不可變帳務**：帳本與歷史帳單是否禁止 `UPDATE / DELETE`，錯誤一律走補償分錄／Credit Note，且綁定價格版本快照？
6. **併發與對帳**：扣款與轉帳是否固定鎖順序（`ORDER BY account_id FOR UPDATE`）＋ `CHECK (balance >= 0)` ＋ 每日自動對帳任務？

---

## 八、小測驗（共 3 題，答案將於第 99 堂開頭公布）

1. **PgBouncer + PostgreSQL RLS 資料外洩除錯**：
   某 Go SaaS 上線後，客服回報「偶爾租戶 B 重新整理頁面，會短暫看到租戶 A 的發票」，而且工程師用本機整合測試（使用建表帳號直連 Postgres）測 RLS 時，發現沒設 `tenant_id` 竟然查出了**所有租戶的資料**。
   - (a) 線上「偶爾看到別人發票」最可能是哪個設定踩到了 PgBouncer Transaction Pooling 的雷？請寫出正確的 SQL 設定方式。
   - (b) 本機整合測試為什麼會查出所有資料？另外，如果 API 查詢沒設定 `app.current_tenant_id`，怎麼寫 RLS Policy 才能保證「Fail-Closed（回傳 0 筆而非全表或崩潰）」？

2. **Usage Metering 計費管線重試與調價設計**：
   你幫客戶做一個「按張計費的 AI 發票辨識 SaaS」。系統遇上三個狀況：① Webhook 逾時重試，同一張發票送了兩次辨識完成事件；② 某診所離線 POS 在 `11 月 30 日 23:50` 產生用量，但 `12 月 2 日 10:00` 才補傳回雲端（11 月帳單已關帳開出）；③ 公司在 11 月 15 日把單價從 RM 0.20 調成 RM 0.30。
   - 請分別說明你的 Metering 管線與資料表要怎麼設計，才能同時處理這三個狀況而**不出錯帳、不竄改已關帳帳單**？

3. **複式記帳與併發扣款除錯**：
   某租戶的預付錢包餘額只剩 **RM 50.00（5,000 sen）**，但兩個併發請求同時要扣除 **RM 40.00（4,000 sen）**。另外，上週有工程師發現一筆 RM 10.00（1,000 sen）扣錯，想直接執行 `DELETE FROM ledger_postings WHERE id = ...` 刪掉它。
   - (a) 為什麼不該用 `DELETE` 修正那筆錯帳？請寫出正確的**補償分錄**（列明借方、貸方帳戶與金額 `sen`）。
   - (b) 若要防止那兩筆 RM 40.00 的併發請求同時成功（超扣成 -RM 30），以及若系統另有「租戶 A 錢包轉給租戶 B 錢包」功能，資料庫交易裡的**鎖定順序與約束**應該怎麼設計才能同時避免雙花與死結？

<details><summary>參考答案</summary>

1. **PgBouncer + PostgreSQL RLS 資料外洩除錯**：
   - **(a)** 幾乎確定是用了 **Session 層級的 `SET app.current_tenant_id = '...'`**。在 PgBouncer Transaction Pooling 模式下，交易結束後連線會歸還連線池，Session 變數不會被清除，下一個借到這條連線的租戶 B 就會讀到租戶 A 的值。正確寫法是在**每個交易內**使用參數化的 Transaction 層級設定：**`SELECT set_config('app.current_tenant_id', $1, true);`**（第三個參數 `true` 代表 `is_local`，COMMIT/ROLLBACK 後自動重置）。
   - **(b)** 因為測試帳號是 **table owner（資料表擁有者）**，PostgreSQL 預設讓擁有者（以及 superuser / `BYPASSRLS` 角色）繞過 RLS。修正：① 加上 **`ALTER TABLE invoices FORCE ROW LEVEL SECURITY;`**，並讓 API 使用無 `BYPASSRLS` 的一般角色連線。② Policy 寫成 `USING (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid)`（並配對相同條件的 `WITH CHECK`），未設定或空字串都會變 `NULL`，`tenant_id = NULL` 判定為 `UNKNOWN`（false），達到 Fail-Closed。

2. **Usage Metering 計費管線重試與調價設計**：
   - **① 去重**：每筆用量事件帶上穩定的 **`idempotency_key`**（例如 `{tenant_id}:{source}:{invoice_doc_id}`），寫入 `usage_events` 時靠 `UNIQUE` 約束搭配 `ON CONFLICT DO NOTHING`，確保重試幾次都只記一筆。
   - **② 遲到跨期事件**：區分 **`occurred_at`**（事件發生時間）與 **`ingested_at`**（接收時間），並設定結算寬限期（Grace Period，如關帳後 24 小時）。超過寬限期且 11 月帳單已關帳時，**不修改舊帳單**，而是在 12 月帳期新增一筆「前期補記／調整項」明細（或單獨開立 Adjustment Invoice / Credit Note），並註明原發生月份，兼顧會計與電子發票合規。
   - **③ 月中調價**：使用**價格版本快照（Price Version Snapshot）**與 `effective_from / effective_to`。每筆用量在計價（Rating）時依據 `occurred_at` 綁定當時有效的 `plan_version_id` 與 `unit_price_snapshot`，並將計算結果固化存進帳單明細，永遠不拿最新單價重算過去已發生的用量。

3. **複式記帳與併發扣款除錯**：
   - **(a)** `DELETE` 會破壞 **Append-only 審計軌跡**，也無法與外部銀行／對帳單或已產生的報表對應，且若已有人引用該筆 ID 會造成帳務斷鏈。正確做法是新增一筆**補償分錄（Reversal / Compensating Entry）**，關聯原交易 `reverses_entry_id`：
     - **借方（Debit）`revenue:usage`：`1,000 sen`**（沖回多認列的收入）
     - **貸方（Credit）`liability:wallet:{tenant_id}`：`1,000 sen`**（退回預付餘額給租戶）
     - 總計：借方 `1,000` == 貸方 `1,000`，保持平衡。
   - **(b)** 防雙花：在交易內先鎖定 `account_balances` 對應列（`SELECT balance FROM account_balances WHERE account_id = $1 FOR UPDATE`），確認餘額足夠後寫入 `journal_entries`（帶 `UNIQUE(idempotency_key)`）、`ledger_postings` 並更新 `account_balances`，資料庫同時加上 **`CHECK (balance >= 0)`** 當最後防線，讓第二個交易排隊後讀到剩餘 `1,000 sen` 而失敗拒絕。防死結：轉帳涉及兩個以上帳戶時，先在程式端**依 `account_id` 升冪排序**，再用 `ORDER BY account_id FOR UPDATE` 固定順序取鎖，讓「A→B」與「B→A」永遠以相同順序加鎖。

</details>
