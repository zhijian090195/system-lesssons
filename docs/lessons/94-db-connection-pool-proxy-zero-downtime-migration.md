# 第 94 堂：資料庫連線池、代理與零停機 Schema 遷移（PgBouncer、ProxySQL、Expand-Contract、gh-ost）

> **整體架構定位**：這堂課橫跨**作業系統（第 1 堂行程/執行緒、第 20 堂 Socket 連線開銷）**、**網路代理（第 21 堂 L4/L7 負載平衡）**與**資料庫核心（第 24 堂 B+Tree、第 30 堂 2PL 鎖、第 31 堂 MVCC、第 34 堂主從複寫）**，解決後端工程師上線後最容易踩爆的兩個營運級痛點：**「容器一擴容就把資料庫連線打死」**與**「跑一條 ALTER TABLE 就讓全站卡死」**。

---

## 0. 先公布第 93 堂小測驗重點解答

1. **AEAD 的 Nonce 與 AAD 實戰除錯**：
   - **寫法 A（固定 Nonce + 同把 Key）**：AES-GCM 重複使用 Nonce 是致命漏洞，攻擊者把兩段密文 XOR 就能消掉金鑰流、推知明文關聯，甚至反推出認證金鑰 $H$ 來任意偽造合法密文與 Tag。**修正**：每次加密都用密碼學安全亂數產生全新 Nonce（或改用 192-bit Nonce 的 XChaCha20-Poly1305／信封加密每筆換 DEK），並將 Nonce 連同密文一起存庫。
   - **寫法 B（AAD 為空）**：會留下**密文置換攻擊（Ciphertext Swapping）**漏洞，攻擊者把 A 公司的密文貼到 B 公司那一列就能借系統解密出 A 公司秘密。**修正**：加解密時都將不可偽造的上下文（如 `tenant_id:table:column:row_id`）傳入 **AAD** 綁死歸屬。

2. **信封加密的效能瓶頸與金鑰輪換**：
   - **(a) 解決 KMS 限流**：導入 **Data Key Caching**（本機記憶體 DEK 快取），把 `Encrypted_DEK -> Plaintext_DEK` 快取起來並設嚴格上限（TTL 3～5 分鐘、每把 DEK 加密筆數/位元組上限），砍掉 99% KMS 網路呼叫同時把暴露視窗壓到極短。
   - **(b) 10 TB PDF 輪換 KEK**：**完全不用下載重加密 10 TB 資料！** 只要用背景批次任務讀出 500 萬筆 metadata 裡的 `Encrypted_DEK`（各幾十 bytes），呼叫 KMS 的 **`ReEncrypt`** 從 `KEK_v1` 轉加密為 `KEK_v2` 再更新 metadata 即可。

3. **Passkeys / WebAuthn 為何能防釣魚？**：
   - **(a) TOTP vs Passkeys**：TOTP 是可被 AiTM 釣魚代理即時轉發的共享秘密；WebAuthn 裝置只針對符合真網域的 **`rpId`** 取出私鑰，且由瀏覽器核心把真實網址列寫進 **`clientDataJSON.origin`** 一起硬體簽章，釣魚假網域既喚不起真 Passkey，轉發簽出的 `origin` 也過不了後端驗簽。
   - **(b) 為何不能用 Unix Timestamp 取代伺服器端 Challenge**：會引入 **Replay Window（重放時間窗）**、用戶裝置時鐘偏移導致正常登入失敗，以及缺乏伺服器隨機熵（可能被預簽攻擊）；必須由伺服器發放高熵隨機 `challenge` 並**驗過即焚**。

---

## 一、為什麼資料庫撐不住「高併發連線」？

很多團隊把單體 C# / Go 服務拆成微服務、搬上 Docker / Kubernetes 或 Cloud Run（Serverless）後，第一個遇到的事故往往不是 CPU 不夠，而是資料庫直接報錯：

> `FATAL: sorry, too many clients already`（PostgreSQL）或 `Too many connections`（MySQL）

為什麼 Nginx / Go HTTP Server 輕鬆扛住 50,000 條 TCP 連線（第 20 堂 C10K），但 PostgreSQL 連開 1,000 條連線就開始喘、開 3,000 條效能就雪崩？

### 1. 資料庫連線不是「廉價的 Socket」
- **PostgreSQL（Process-per-connection）**：每來一條新連線，主行程 `postmaster` 就 `fork()` 一個獨立的 OS Backend Process。
  - **記憶體開銷**：每個連線行程有自己的私用記憶體（排序緩衝 `work_mem`、Prepared Statement cache、Catalog cache），實務上每條連線常吃掉 **5～10 MB**，2,000 條連線光底噪就吃掉 10～20 GB RAM，直接把原本該留給 Buffer Pool / Page Cache 的記憶體吃光。
  - **OS 排程與鎖競爭**：第 2 堂講過，8 核 CPU 同時跑幾百個活躍行程會瘋狂 Context Switch；更致命的是 PostgreSQL 每次建立 MVCC Snapshot（第 31 堂）都要掃描全域 `ProcArray`，活躍/閒置連線越多，拿 Snapshot 的鎖競爭越嚴重，吞吐量反而**隨連線數增加而倒退**。
- **MySQL（Thread-per-connection）**：每條連線對應一個 OS 執行緒，記憶體比 PG 省一些，但在高連線數下同樣面臨執行緒堆疊記憶體、OS 排程切換與 InnoDB 內部 mutex 競爭問題。

### 2. 雲端與容器時代的「連線乘法風暴」
假設你寫了一個 Go API 服務，內建的 `database/sql` 連線池設定 `MaxOpenConns = 25`。單機跑很健康，但上了 Kubernetes：
- 3 個微服務 × 每個 HPA 自動擴容到 20 個 Pod × 每個 Pod 開 25 條連線 = **1,500 條連線**！
- 這 1,500 條連線裡，可能 **95% 的時間都處於 `IDLE`（發呆）**——應用程式正在等外部 MyInvois API 回應、序列化 JSON 或跑商業邏輯，卻白白霸佔著資料庫的行程與記憶體。

**核心矛盾**：應用程式層的連線池（Go `pgxpool`、C# `Npgsql`/`SqlClient` Pool）只看得到「自己這一個 Pod」，看不到整個叢集。你需要一個站在資料庫前面的**中央連線多工代理（Connection Pooler / Proxy）**。

---

## 二、資料庫連線池代理底層：PgBouncer 與 ProxySQL

### 1. PgBouncer（PostgreSQL 生態的標準配備）
PgBouncer 是用 C 寫的單執行緒事件驅動（`epoll`/`kqueue`）輕量級代理，自己吃極少記憶體，能輕鬆接住上萬條應用程式連線，後面只對 PostgreSQL 維持幾十條真正的 Backend 連線。

它有三種 **Pooling Mode（池化模式）**，決定了「何時把背後那條珍貴的 DB 連線歸還給別人用」：

| 模式 | 歸還時機 | 多工效率 | 相容性 | 實務建議 |
|---|---|---|---|---|
| **Session Pooling** | 應用程式斷開連線才歸還 | 低（1 對 1 佔用） | 100% 相容所有 SQL 特性 | 只省下 TCP/TLS/fork 成本，擋不住閒置連線風暴 |
| **Transaction Pooling** | 每次 `COMMIT` / `ROLLBACK` 立刻歸還 | **極高**（5,000 Client → 50 DB 連線） | 禁用跨交易 Session 狀態 | **雲端與微服務最主流首選** |
| **Statement Pooling** | 每跑完一條 SQL 立刻歸還 | 最高 | 不支援多語句交易（`BEGIN...COMMIT`） | 極少使用（僅純單句唯讀查詢） |

~~~mermaid
flowchart LR
    subgraph App["K8s / Cloud Run (40 Pods)"]
        P1["Go Pod 1 (App Pool: 20)"]
        P2["C# Pod 2 (App Pool: 20)"]
        P3["... Pod 40 (App Pool: 20)"]
    end

    subgraph Proxy["PgBouncer / ProxySQL (Transaction Multiplexing)"]
        M["前端接 800 條連線<br/>僅在交易進行中動態借出後端連線"]
    end

    subgraph DB["資料庫叢集 (e.g. 8 vCPU)"]
        Primary[("Primary DB<br/>max_connections=200<br/>實際僅開 40 條連線")]
        Replica[("Read Replica<br/>唯讀查詢分流 (ProxySQL)")]
    end

    P1 & P2 & P3 -->|"800 條輕量 TCP 連線"| M
    M -->|"40 條熱連線 (寫入 / 交易)"| Primary
    M -.->|"唯讀 SELECT (ProxySQL 規則)"| Replica
~~~

### 2. Transaction Pooling 的四大經典地雷（Go / C# 工程師必看）
一旦切到 Transaction Pooling，你連續發出的兩筆交易，**可能被 PgBouncer 分派到兩條完全不同的 PostgreSQL Backend 連線**。以下做法立刻會出靈異現象：

1. **Prepared Statements（預編譯語句）**：
   - Go 的 `pgx`、C# 的 `Npgsql` 預設會把 SQL 預編譯在某條連線的記憶體裡（`PREPARE stmt_1`），下次直接送 `EXECUTE stmt_1`。
   - 若第二次交易被分到另一條 DB 連線，就會爆 `prepared statement "stmt_1" does not exist`！
   - **解法**：升級到 **PgBouncer 1.21+**（已原生支援 protocol-level prepared statement，設 `max_prepared_statements > 0`），或在舊版／保守設定下，於 Go `pgx` 設 `DefaultQueryExecMode = QueryExecModeSimpleProtocol`，於 C# `Npgsql` 連線字串設 `Max Auto Prepare=0; No Reset On Close=true`。
2. **Session 級變數（`SET search_path` / `SET TIME ZONE`）**：
   - 多租戶系統若用 `SET search_path TO tenant_a;` 切 schema，交易一結束連線還給別人，下個租戶 B 就會讀到租戶 A 的表！
   - **解法**：一律改用交易級的 **`SET LOCAL search_path TO tenant_a;`**（交易結束自動還原）。
3. **Temp Table（`CREATE TEMP TABLE`）與 Session-level Advisory Lock**：
   - 改用 `CREATE TEMP TABLE ... ON COMMIT DROP`，鎖改用交易級 `pg_advisory_xact_lock()`。
4. **`LISTEN / NOTIFY`**：長駐訂閱需要固定連線，應走獨立的直連連線池（Session Mode 或直連 DB）。

### 3. ProxySQL（MySQL 生態的 L7 智慧代理）
在 MySQL 世界，**ProxySQL**（以及雲端的 AWS RDS Proxy）除了同樣能做 **Connection Multiplexing（連線多工）**，還多了強大的 **L7 SQL 路由能力**：
- **透明讀寫分離**：透過 `mysql_query_rules`（正規表達式匹配），自動把 `^SELECT` 導去 Read Replica Hostgroup，而把 `^SELECT .* FOR UPDATE`、`INSERT/UPDATE/DELETE` 以及已經進入 `BEGIN` 交易內的查詢全數導回 Primary，應用程式**完全不用改程式碼**就能享受到讀寫分離。
- **限流與查詢重寫**：臨時遇到一條慢查詢把 DB 打死時，甚至能在 ProxySQL 層直接攔截或改寫它，替團隊爭取修程式的時間。

---

## 三、為什麼一個 `ALTER TABLE` 就能讓全站雪崩？

解決了連線數，接下來看資料庫營運第二大殺手：**線上改表結構（Schema Migration）**。

很多工程師在測試環境（只有 1 萬筆資料）跑一條 `ALTER TABLE invoices ADD COLUMN ...` 只花 5 毫秒，信心滿滿地部署到正式環境（5,000 萬筆發票表），結果 10 秒內全站 API 全部 504 Timeout！

### 罪魁禍首：`ACCESS EXCLUSIVE` 鎖與「鎖佇列（Lock Queue）雪崩」
在 PostgreSQL 裡，幾乎所有 `ALTER TABLE` 都需要拿到最高等級的 **`ACCESS EXCLUSIVE` 鎖**（與任何讀寫都互斥）；MySQL 也有類似的 **Metadata Lock（MDL）**。

就算這個 `ALTER TABLE` 本身只需要 **1 毫秒** 就能改完（例如 PG 11+ 加一個帶常數預設值的欄位），只要遇到下面這個時間線，全站照樣掛掉：

~~~mermaid
sequenceDiagram
    participant R as 慢速報表 SELECT (跑 60 秒)
    participant M as ALTER TABLE (只需 1ms)
    participant W as 數千個正常 API 請求 (SELECT/INSERT)
    participant DB as PostgreSQL Lock Queue

    R->>DB: 取得 ACCESS SHARE 鎖 (執行中...)
    M->>DB: 請求 ACCESS EXCLUSIVE 鎖 → 被 R 擋住，進入排隊！
    W->>DB: 請求 ACCESS SHARE / ROW EXCLUSIVE 鎖
    Note over W,DB: 為了防止 M 餓死，DB 採用 FIFO 排隊：<br/>所有後來的正常請求全部卡在 M 後面！
    Note over W,DB: 連線池瞬間塞滿 → API 全面 504 Timeout！
~~~

這就是著名的 **Lock Queue 阻塞效應**：不是 `ALTER TABLE` 跑太久，而是「**它等別人 60 秒的期間，後面幾千個請求全都在等它**」！

### 零停機防禦四招（PostgreSQL 實戰黃金法則）
1. **永遠加上 `lock_timeout`（鎖逾時保護）**：
   ~~~sql
   SET lock_timeout = '2s';
   ALTER TABLE invoices ADD COLUMN tax_category text DEFAULT 'standard';
   ~~~
   如果 2 秒內搶不到鎖，Migration **自己主動放棄報錯**（而不是卡住全站），交由部署腳本等幾秒後重試。
2. **建索引一律用 `CONCURRENTLY`**：
   - 一般 `CREATE INDEX` 會拿 `SHARE` 鎖，**鎖住整張表的寫入（INSERT/UPDATE/DELETE）** 好幾分鐘！
   - `CREATE INDEX CONCURRENTLY idx_invoices_created_at ON invoices(created_at);` 只拿 `SHARE UPDATE EXCLUSIVE` 鎖，分兩次掃描表，**完全不擋讀寫**（代價是耗時較長、不能包在 `BEGIN...COMMIT` 交易區塊裡，且失敗會留下 `INVALID` 索引需手動清掉重建）。
3. **善用「瞬時」操作，避開整表重寫（Table Rewrite）**：
   - PG 11+ 的 `ADD COLUMN col type DEFAULT 'constant'` 是瞬時的（只改系統表 `pg_attribute`，讀取舊列時自動補預設值），但 `DEFAULT random()` 這種**非固定函式**仍會觸發整表重寫！
   - 改欄位型別（例如 `int` → `bigint`）或 `varchar(50)` → `varchar(20)` 會觸發整表重寫，**絕對不能直接下 `ALTER COLUMN TYPE`**（但 `varchar(50)` 放寬成 `varchar(100)` 或 `text` 在 PG 是瞬時的）。
4. **加 `NOT NULL` 或 Foreign Key 用兩段式 `NOT VALID`**：
   - 直接下 `ADD CONSTRAINT ... CHECK (col IS NOT NULL)` 或 `SET NOT NULL` 會在持有 `ACCESS EXCLUSIVE` 鎖期間掃描整張表！
   - 正確做法：
     ~~~sql
     -- 第一步：瞬時完成，只檢查「之後的新寫入」
     ALTER TABLE invoices ADD CONSTRAINT chk_tax_not_null
       CHECK (tax_category IS NOT NULL) NOT VALID;
     -- 第二步：掃描歷史資料驗證，但只拿 SHARE UPDATE EXCLUSIVE 鎖（不擋讀寫！）
     ALTER TABLE invoices VALIDATE CONSTRAINT chk_tax_not_null;
     ~~~

---

## 四、破壞性變更的標準解：Expand-Contract（擴展－收縮）模式

如果今天不是單純加欄位，而是要**改欄位名稱**（`phone` → `mobile_e164`）、**改型別**（`int` 主鍵 → `bigint`，避免 21 億爆掉）、或**把 JSON 欄位拆成獨立關聯表**呢？

在現代零停機部署（Rolling Deployment / Blue-Green）下，**舊版程式碼（v1）和新版程式碼（v2）會同時存在於線上幾分鐘甚至幾小時**。你如果直接把舊欄位刪掉或改名，還沒下線的 v1 Pod 立刻全線報 `column "phone" does not exist`！

業界標準解法是 **Expand-Contract Pattern（又稱 Parallel Change，擴展－收縮模式）**，把一次破壞性變更拆成**四次向後相容的小步發布**：

~~~mermaid
flowchart LR
    S1["1. Expand (擴展)<br/>DB 新增新欄位 (nullable)<br/>v1 程式照常讀寫舊欄位"]
    S2["2. Dual-Write + Backfill<br/>部署 v2：寫入同時寫舊+新<br/>背景腳本分批回填歷史資料"]
    S3["3. Switch Read (切換讀取)<br/>比對資料 100% 一致<br/>部署 v3：改讀新欄位 (可暫留雙寫)"]
    S4["4. Contract (收縮)<br/>確認無舊版 Pod 與回滾需求<br/>部署 v4 停寫舊欄 → DROP 舊欄"]

    S1 --> S2 --> S3 --> S4
~~~

### 實戰中最容易翻車的細節：Backfill（歷史資料回填）
回填 5,000 萬筆資料時，**千萬不要一條 `UPDATE invoices SET mobile_e164 = phone;` 跑到底**！
- 一條超大 `UPDATE` 會產生巨量 **WAL / Binlog**，直接把 Read Replica 拖到延遲幾十分鐘（Replication Lag）；在 PostgreSQL MVCC 下更會一次產生 5,000 萬筆死元組（Dead Tuples），讓表膨脹一倍、Autovacuum 喘不過氣。
- **正確做法**：用主鍵 ID 切區間分批跑（例如每次 `WHERE id BETWEEN $1 AND $2` 處理 2,000 筆），每批之間 `sleep(50ms)` 並監控 Replica Lag 與 DB CPU；在 PG 期間適度讓 `VACUUM` 回收空間。

---

## 五、大表 Online Schema Migration 工具：`pt-osc` vs `gh-ost`

在 MySQL 生態裡，遇到 InnoDB 無法用 `ALGORITHM=INSTANT` 或 `INPLACE` 完成的重構（例如改欄位型別、加主鍵、回收幾百 GB 的表碎片），若要自己寫 Expand-Contract 太繁瑣，業界普遍使用 **Shadow Table（影子表）** 工具。

### 影子表（Shadow Table）核心原理
1. 建立一張結構已經改好的空表（影子表，例如 `_invoices_gho`）。
2. 背景一小塊一小塊（chunk by chunk）把原表歷史資料複製進影子表。
3. **同時把複製期間原表發生的即時 `INSERT / UPDATE / DELETE` 增量同步進影子表**。
4. 等歷史資料追平、增量延遲趨近於零時，執行一個毫秒級的原子切換：
   ~~~sql
   RENAME TABLE invoices TO _invoices_old, _invoices_gho TO invoices;
   ~~~

### 兩代神器的對決：`pt-online-schema-change` vs GitHub `gh-ost`

關鍵差異就在第 3 步「**怎麼捕獲原表的即時增量變更**」：

| 比較項目 | Percona `pt-online-schema-change` (pt-osc) | GitHub `gh-ost` |
|---|---|---|
| **增量捕獲機制** | 在原表掛 **`INSERT/UPDATE/DELETE` Trigger** | **偽裝成 MySQL Replica，直接讀 Row-based Binlog** |
| **對原表寫入影響** | **同步執行 Trigger**，增加原表寫入延遲與鎖競爭 | **完全無 Trigger、非同步套用**，原表寫入零額外鎖 |
| **動態暫停與節流** | 難以中途暫停或動態調速 | 內建互動式 Socket，**隨時暫停、動態調 chunk size、看 Replica Lag 自動 Throttle（節流）** |
| **可測試性** | 必須直接對主庫動刀 | 可先在 **Read Replica 上乾跑測試**，驗證無誤再上主庫 |
| **限制** | 若原表已有 Trigger 無法使用 | 需要開啟 `binlog_format=ROW`，且不支援 Foreign Key（大型 MySQL 通常本就不用 FK） |

### PostgreSQL 對應工具
- **`pg_repack`**：類似影子表思路，專門用來在**不鎖表**的情況下消除 PostgreSQL 因大量 UPDATE/DELETE 造成的表與索引膨脹（Bloat），取代會全程鎖表的 `VACUUM FULL`。
- **`pgroll`**：近年非常受歡迎的開源工具，把前面講的 **Expand-Contract** 自動化，並利用 PostgreSQL **Schema + View** 為每個版本提供獨立視圖，讓 v1 和 v2 應用程式同時看到各自版本的欄位名稱與結構！

---

## 六、C# / Go / 雲端實務 Checklist

1. **Go（`database/sql` / `pgxpool`）必設四個參數**：
   ~~~go
   db.SetMaxOpenConns(15)                  // 單一 Pod 上限，避免乘上 Pod 數打爆代理/DB
   db.SetMaxIdleConns(5)                   // 保留少量熱連線，省握手但別佔死記憶體
   db.SetConnMaxLifetime(30 * time.Minute) // 定期淘汰舊連線，配合雲端 DB Failover / DNS 切換
   db.SetConnMaxIdleTime(5 * time.Minute)  // 閒置太久主動釋放，防止被中間 NAT/LB 靜默切斷
   ~~~
   - 搭配 PgBouncer Transaction Mode 時，若使用 `pgx/v5` 且 PgBouncer < 1.21，務必設定 `DefaultQueryExecMode = pgx.QueryExecModeSimpleProtocol`（或改用 PgBouncer 1.21+ 並開啟 `max_prepared_statements`）。
2. **C#（.NET / `Npgsql` / EF Core）兩大實務禁忌**：
   - **千萬別在 `Program.cs` 啟動時無腦寫 `db.Database.Migrate()`！** 在 Docker / K8s 多 Pod 同時啟動時，多個容器會互搶 `__EFMigrationsHistory` 鎖；若遇到耗時 Migration，健康檢查失敗還會觸發 `CrashLoopBackOff` 反覆重啟。
   - **正確做法**：用 `dotnet ef migrations script --idempotent` 或 **EF Core Migration Bundle**（獨立可執行檔），在 CI/CD Pipeline 或 Kubernetes **Pre-upgrade Job** 裡以**單一實例**執行，且每支 Migration SQL 上線前都要人工／自動 Linter（如 Squawk）檢查有沒有漏加 `lock_timeout` 或 `CONCURRENTLY`。
3. **一句話總結選型**：
   - **管連線**：PostgreSQL 掛 **PgBouncer（Transaction Mode）**；MySQL 掛 **ProxySQL**（順便做讀寫分離）；雲端 Serverless 可直接用 **AWS RDS Proxy / Azure PgBouncer（Flexible Server 內建）**。
   - **改 Schema**：小變更靠 **`lock_timeout` + `CONCURRENTLY` + `NOT VALID`**；破壞性變更靠 **Expand-Contract**；MySQL 大表重組用 **`gh-ost`**，PG 消膨脹用 **`pg_repack`**。

下一堂（第 95 堂）講 **AI Agent 沙盒與工具執行架構（MicroVM、容器隔離、MCP 協議、Context 狀態管理）**——把我們前面學過的虛擬化、網路與安全，全部串到現代 AI Agent 系統的底層實作！

---

## 七、今日小測驗（共 3 題）

1. **PgBouncer Transaction Pooling 踩坑除錯**：
   你替客戶建了一套多租戶 ERP（Go + PostgreSQL），上了 Kubernetes 後因為連線數打爆，在前面加了 **PgBouncer（Transaction Pooling 模式）**。上線 10 分鐘後出現兩個詭異 Bug：
   - Bug A：偶爾噴出 `ERROR: prepared statement "lrupsc_1_0" does not exist`。
   - Bug B：偶爾有 B 公司的員工竟然查到了 A 公司的發票！（系統原本在請求進來時執行 `SET search_path TO tenant_xxx;` 來隔離各租戶 Schema）。
   - 請分別解釋這兩個 Bug 在 Transaction Pooling 底層是怎麼發生的，以及各該如何修正？

2. **一條看似無害的 Migration 搞掛全站**：
   團隊要在擁有 4,000 萬筆紀錄的 PostgreSQL `orders` 表上，新增一個必填欄位 `currency`（預設 `'MYR'`）並替它建索引。工程師寫了以下兩條 SQL 準備在白天離峰時直接跑：
   ~~~sql
   ALTER TABLE orders ADD COLUMN currency varchar(3) NOT NULL DEFAULT 'MYR';
   CREATE INDEX idx_orders_currency ON orders(currency);
   ~~~
   - (a) 第一條在 PostgreSQL 15 上會重寫整張 4,000 萬筆的表嗎？但它為什麼**仍然**可能讓全站 API 卡死 30 秒？該加什麼保護？
   - (b) 第二條會造成什麼災難？應該改成怎麼寫？改成那樣寫之後，能和第一條包在同一個 `BEGIN ... COMMIT` 交易裡執行嗎？

3. **`gh-ost` vs `pt-online-schema-change` 與 Expand-Contract**：
   你的 MySQL 8.0 主庫有一張 300 GB 的核心交易表 `ledger_entries`（寫入 TPS 很高，且掛了兩台 Read Replica 跑報表），現在要把欄位 `amount_cents` 從 `INT` 升級成 `BIGINT`。
   - (a) 為什麼這個變更不能直接跑原生的 `ALTER TABLE ... MODIFY COLUMN`，而改用 `gh-ost` 比 `pt-online-schema-change` 更安全？（請至少點出兩個底層機制差異）
   - (b) 如果今天你要把 `phone` 欄位改名成 `mobile_e164`，而且 Kubernetes 採用 Rolling Update（新舊版 Pod 會共存 5 分鐘），請簡述用 **Expand-Contract** 四個步驟要怎麼拆，才不會讓這 5 分鐘內的舊版 Pod 報錯？

<details><summary>參考答案</summary>

1. **PgBouncer Transaction Pooling 踩坑除錯**：
   - **Bug A（Prepared Statement 找不到）**：Transaction Pooling 會在每次交易結束後收回 DB 連線；應用程式在交易 1 透過 Backend 連線 #1 預編譯了 `lrupsc_1_0`，但交易 2 被 PgBouncer 分配到 Backend 連線 #7，連線 #7 的記憶體裡根本沒有這份預編譯語句就報錯。**修正**：升級 PgBouncer 至 **1.21+** 並設定 `max_prepared_statements` 讓 PgBouncer 代理管理 prepared statement，或在 Go `pgx` 端改用 `QueryExecModeSimpleProtocol` 關閉 server-side prepare。
   - **Bug B（跨租戶資料外洩）**：`SET search_path TO tenant_a;` 是 **Session 級別**設定，交易結束歸還連線給連線池後不會自動重置；下一個拿到這條髒連線的 B 公司查詢若沒重設（或執行失敗跳過）就會沿用 `tenant_a` 的 `search_path`。**修正**：一律在交易區塊內使用 **`SET LOCAL search_path TO tenant_xxx;`**（交易結束自動還原），或在查詢中明確加上 schema/tenant_id 條件（搭配 PostgreSQL RLS 更佳）。

2. **一條看似無害的 Migration 搞掛全站**：
   - **(a)** 在 PG 11+（包含 PG 15），`ADD COLUMN ... NOT NULL DEFAULT 'MYR'`（常數預設值）是**瞬時操作**，不會重寫整張表。但它仍需要取得 **`ACCESS EXCLUSIVE`** 鎖；若此時正好有一條慢查詢（如 30 秒報表 `SELECT`）拿著 `ACCESS SHARE` 鎖，`ALTER TABLE` 就會排隊等待，並觸發 **Lock Queue 阻塞效應**，把後面所有正常的讀寫請求全部卡死 30 秒！**保護**：執行前先下 `SET lock_timeout = '2s';`（搭配自動化重試），搶不到鎖就立刻自己退出，絕不拖垮全站。
   - **(b)** 普通 `CREATE INDEX` 會持有 `SHARE` 鎖，在掃描 4,000 萬筆建立索引的數分鐘內**完全鎖死整張表的寫入（INSERT/UPDATE/DELETE）**。**改法**：改用 `CREATE INDEX CONCURRENTLY idx_orders_currency ON orders(currency);`。**不能**包在 `BEGIN ... COMMIT` 交易區塊裡，因為 `CONCURRENTLY` 需要分兩階段掃描並各自等待舊交易快照結束，PostgreSQL 規定它必須在交易區塊外獨立執行。

3. **`gh-ost` vs `pt-online-schema-change` 與 Expand-Contract**：
   - **(a)** 將 `INT` 改為 `BIGINT` 改變了欄位位元組長度，MySQL InnoDB 無法用 `INSTANT`/`INPLACE` 完成，必須 `ALGORITHM=COPY` 重建整張 300 GB 的表，會長時間鎖表或嚴重拖垮主庫與 Replica。相較 `pt-osc`，`gh-ost` 更安全的原因：① **零 Trigger 開銷**：`gh-ost` 偽裝成 Replica 讀 **Row-based Binlog** 非同步套用到影子表，不在原表掛 Trigger，不會對高 TPS 寫入造成同步鎖競爭；② **動態節流與可暫停**：可即時監控兩台 Read Replica 的 **Replication Lag** 自動 Throttle 減速，也能隨時透過 socket 暫停或調整 chunk size，甚至先在 Replica 上乾跑測試。
   - **(b) Expand-Contract 四步驟**：① **Expand**：先新增可為 null 的 `mobile_e164` 欄位，舊版 Pod 照常讀寫 `phone`；② **Dual-Write + Backfill**：部署新版 Pod，寫入時同時寫 `phone` 與 `mobile_e164`（讀仍優先讀舊或 fallback），再跑背景腳本分批（控制 batch size + sleep）把歷史 `phone` 回填到 `mobile_e164`；③ **Switch Read**：驗證兩欄資料一致後，部署新版改讀 `mobile_e164`（可短暫維持雙寫以便安全回滾）；④ **Contract**：確認所有舊版 Pod 下線且觀察期穩定後，先部署停寫 `phone` 的版本，最後才 `DROP COLUMN phone`。

</details>
