# 第 84 堂：分散式 SQL：CockroachDB 與 TiDB 架構

> **整體架構定位**：這堂課站在**資料庫系統（第 23–36 堂）與共識層（第 37–48 堂）的交會點**，把 **LSM-Tree、MVCC、2PC、Raft 與 Spanner** 全部組裝起來，拆解現代開源分散式 SQL（NewSQL）如何在**沒有原子鐘**的一般雲端機器上，同時做到水平擴展、自動容錯與 ACID 交易。

---

## 1. 為什麼需要分散式 SQL？

在傳統後端架構裡，當一台 PostgreSQL 或 MySQL 的寫入量或資料量撐爆單機時，工程師過去只有兩條痛苦的路：

1. **手工分庫分表（Sharding）**：自己照 `user_id % 16` 把資料拆到 16 台資料庫。一旦這麼做，跨 shard 的 `JOIN`、全域唯一索引、跨 shard 交易通通不能直接用，日後要從 16 台擴到 32 台還得寫腳本停機或雙寫搬資料。
2. **改用 NoSQL（DynamoDB、Cassandra、MongoDB）**：水平擴展變輕鬆了，但代價是放棄強一致性的跨列 ACID 交易或標準 SQL，業務邏輯得自己處理最終一致性的各種邊界狀況。

**分散式 SQL（NewSQL）** 的目標很直接：**對外長得像一台普通的 PostgreSQL 或 MySQL，對內則是自動分片、自動多副本容錯、自動負載平衡，且支援跨節點 ACID 交易的分散式系統。**

Google 的 Spanner（第 63 堂）證明這條路可行，但它仰賴全球資料中心專屬的 GPS + 原子鐘（TrueTime）。一般公司買不到 TrueTime，於是開源界誕生了兩大代表作：**CockroachDB**（相容 PostgreSQL）與 **TiDB**（相容 MySQL）。

---

## 2. 共通骨架：把 SQL 表格塞進 Multi-Raft KV

不論是 Spanner、CockroachDB 還是 TiDB，底層都共用同一套「分層抽象」：

1. **SQL 層**：負責語法解析、查詢優化（CBO）、產生分散式執行計畫。
2. **表格到 KV 的映射**：每一列資料與每一個二級索引，都會被編碼成**字典序排列的 Key-Value**。例如：
   - 資料列：`/TableID/PrimaryKey/ColumnID -> Value`
   - 索引：`/TableID/IndexID/IndexedCol/PrimaryKey -> 空值`
   - 因為 Key 按順序排列，SQL 的範圍查詢（`WHERE id BETWEEN 100 AND 200`）就直接對應底層 KV 的有序掃描（Range Scan）。
3. **自動切分（Range / Region）**：整個龐大的有序 Key 空間，會被自動切成許多大小相近的連續區間：
   - CockroachDB 稱為 **Range**（預設上限 512 MiB）
   - TiDB 稱為 **Region**（預設上限 96 MiB）
   - 某個區間寫滿了就自動一分為二（Split）；資料刪空了會自動合併（Merge）。
4. **Multi-Raft 複製**：每一個 Range / Region 都是一個獨立的 **Raft Group**（通常 3 副本或 5 副本，分散在不同機器或可用區）。一台機器上會同時跑著成千上萬個 Raft Group 的副本，這就是 **Multi-Raft**。
   - 若某台機器掛掉，只要每個 Raft Group 還有多數派存活，就會自動重選 Leader 並在其他機器補齊副本，達到 **RPO = 0（零資料遺失）**。
5. **單機儲存引擎**：底層不自己從零寫磁碟格式，而是站在 **LSM-Tree（第 25 堂）** 的肩膀上——CockroachDB 用自己以 Go 寫的 **Pebble**（取代早年的 RocksDB），TiDB 的儲存節點 TiKV 則用 **RocksDB**。

---

## 3. 兩大陣營的架構分歧：對等一體 vs 存算分離

雖然骨架一樣，但 CockroachDB 與 TiDB 在架構哲學上走了兩條截然不同的路：

~~~mermaid
flowchart TB
  subgraph CRDB["CockroachDB（對等一體式 Shared-Nothing）"]
    C1["Client (pgx / Npgsql)"] --> LB1[Load Balancer]
    LB1 --> N1["Node 1<br/>SQL + Txn + Multi-Raft + Pebble"]
    LB1 --> N2["Node 2<br/>SQL + Txn + Multi-Raft + Pebble"]
    LB1 --> N3["Node 3<br/>SQL + Txn + Multi-Raft + Pebble"]
    N1 <-->|"Gossip + HLC + Raft"| N2
    N2 <-->|"Gossip + HLC + Raft"| N3
    N1 <-->|"Gossip + HLC + Raft"| N3
  end

  subgraph TIDB["TiDB（存算分離）"]
    C2["Client (MySQL Driver)"] --> LB2[Load Balancer]
    LB2 --> S1["TiDB Server（無狀態 SQL 層）"]
    LB2 --> S2["TiDB Server（無狀態 SQL 層）"]
    PD["PD Cluster（etcd + TSO 時間戳 + 調度）"]
    S1 <-->|"取 TSO / 查路由"| PD
    S2 <-->|"取 TSO / 查路由"| PD
    S1 --> KV1["TiKV 1（Multi-Raft + RocksDB）"]
    S1 --> KV2["TiKV 2（Multi-Raft + RocksDB）"]
    S2 --> KV2
    S2 --> KV3["TiKV 3（Multi-Raft + RocksDB）"]
    KV1 -.->|"Raft Learner 非同步列存"| TF["TiFlash（OLAP 分析）"]
  end
~~~

- **CockroachDB（對等一體式）**：每個節點都是同一個 Go binary，同時扮演 SQL 閘道、交易協調者、KV 儲存節點。部署極簡（拉 3 個容器就能跑），任何節點都能接 SQL 請求；但運算和儲存綁在同一批機器上擴縮。
- **TiDB（存算分離）**：刻意把角色拆成三層：
  - **TiDB Server**（Go）：無狀態 SQL 層，CPU 吃緊就只加 TiDB 節點。
  - **TiKV**（Rust + RocksDB）：有狀態分散式 KV 儲存層，磁碟滿了就只加 TiKV 節點。
  - **PD（Placement Driver）**（Go + etcd）：整個叢集的大腦，負責發放全域時間戳（TSO）、記錄 Region 路由表、指揮副本搬遷與負載平衡。
  - 還可外掛 **TiFlash**（列式儲存），透過 **Raft Learner** 非同步接收 TiKV 日誌，讓同一套資料庫同時跑線上交易（OLTP）與即時分析（OLAP），即所謂 **HTAP**。

---

## 4. 最核心的難題：沒有原子鐘，怎麼做分散式交易？

在分散式資料庫裡，要做到 **MVCC（第 31 堂）** 與 **分散式交易（第 36 堂）**，最關鍵的問題是：**怎麼給每筆交易一個全域一致的時間戳，決定「誰先發生、誰該看到誰」？**

沒有 Google TrueTime，CockroachDB 與 TiDB 給出了兩種非常經典的工程解法：

### 解法 A：CockroachDB —— HLC（混合邏輯時鐘）+ Read Restart + Parallel Commits

CockroachDB 堅持**去中心化**（不要有一個單點時間伺服器），所以採用 **HLC（Hybrid Logical Clock）**：

- 每個節點的時間戳由 `(實體時間 pt, 邏輯計數 l)` 組成。
- 節點之間發訊息時會夾帶自己的 HLC，收到訊息的節點會把自己的時鐘往前推進到至少大於對方（結合了 NTP 與第 39 堂的 Lamport Clock）。
- **問題來了**：普通雲端機器的 NTP 還是會有誤差（CockroachDB 預設容忍上限 `max_offset = 500ms`）。
- 假設交易 T1 在節點 A 以時間戳 `t = 100` 讀取某個 Key，結果讀到一筆寫入紀錄的時間戳是 `t = 120`。因為 `120` 落在 `[100, 100 + 500ms]` 這個**不確定視窗（Uncertainty Interval）**裡，系統無法確定這筆寫入在真實世界到底是發生在 T1 之前還是之後！
- **解法（Read Restart）**：為了守住最強的 **Serializable** 隔離等級，CockroachDB 寧可把 T1 的讀取時間戳往前推到 `120`，**重新執行一次交易**（若超過 `max_offset` 仍發生大偏移，節點甚至會主動自殺退出叢集，避免破壞一致性）。
- **效能大殺器（Parallel Commits）**：傳統 2PC 寫入要跑 2 輪共識（第一輪寫 Intent，第二輪把交易紀錄改成 COMMITTED），跨區會多一倍延遲。CockroachDB 引入 **Parallel Commits**：把「寫入所有 Key 的 Write Intent」與「寫入狀態為 `STAGING` 的交易紀錄」**並行發出**；只要所有 Intent 都寫成功，交易在邏輯上就算已提交，立刻回覆用戶端，再背景把紀錄改成 `COMMITTED`——把兩輪 RTT 壓縮成接近 **1 輪 RTT**！

### 解法 B：TiDB —— PD 統一發放 TSO + Percolator 兩階段提交

TiDB 走了另一條路：**既然各節點時鐘不可信，不如由中央統一發號碼牌！**

- **TSO（Timestamp Oracle）**：由 PD Leader 統一發放 64-bit 全域單調遞增時間戳（高 46-bit 實體毫秒 + 低 18-bit 邏輯計數）。因為一次可以批次預支大量時間戳，且 PD Leader 透過 etcd 備援容錯，單一 PD 每秒能輕鬆發出數百萬個 TSO，對區域網路內的叢集幾乎不是瓶頸。
- **Percolator 交易協定**（源自 Google 論文）：
  1. 交易開始時向 PD 要一個 `start_ts`。
  2. 交易準備提交時，從本次修改的所有 Key 中挑一個當 **Primary Key**，其餘為 **Secondary Keys**。
  3. **Phase 1（Prewrite）**：並行把所有 Key 的新值寫入各 TiKV，並加上 Lock（Secondary 的 Lock 裡會記著「我的 Primary Key 是誰」）。
  4. **Phase 2（Commit）**：向 PD 要一個 `commit_ts`，**只需把 Primary Key 的 Lock 原子轉換成 Write 紀錄**。這一刻交易就正式生效了！用戶端馬上收到成功回應，Secondary Keys 的 Lock 則在背景非同步清理（若有別的交易撞見還沒清理完的 Secondary Lock，只要順著指標去問 Primary Key 的狀態就知道交易到底成沒成）。
- 這個設計讓 TiDB 預設提供 **Snapshot Isolation（SI）**（在 MySQL 語意下對應 Repeatable Read），不需要像 HLC 那樣做 Read Restart，也支援悲觀鎖（`SELECT ... FOR UPDATE`）來防止 Write Skew。

---

## 5. CockroachDB vs TiDB 一張表總整理

| 面向 | CockroachDB | TiDB |
|---|---|---|
| **協定相容** | PostgreSQL（`pgx` / `Npgsql`） | MySQL（`go-sql-driver` / `MySqlConnector`） |
| **開發語言** | Go（含自研 Pebble 引擎） | TiDB/PD 用 Go；TiKV 用 Rust + RocksDB |
| **部署架構** | 對等一體式（Shared-Nothing） | 存算分離（TiDB + TiKV + PD + TiFlash） |
| **切分單位** | Range（預設 512 MiB） | Region（預設 96 MiB） |
| **時間戳機制** | 去中心化 HLC（受 NTP 偏移限制） | 中心化 PD TSO（跨洲時延會受 PD 位置影響） |
| **交易模型** | Parallel Commits（2PC 優化） | Google Percolator（Primary Key 單點提交） |
| **預設隔離等級** | **Serializable**（最強，會觸發重試） | **Snapshot Isolation**（近似 Repeatable Read） |
| **強項場景** | 跨洲多活（Multi-Region）、強一致金融帳務 | 大規模存算獨立擴展、MySQL 平滑遷移、HTAP 分析 |

---

## 6. 連結實務：Go / C# / Docker / 雲端踩坑指南

如果你在 Go、C# 或雲端專案裡引入 CockroachDB 或 TiDB，有四個底層細節**寫第一行 code 之前就一定要知道**：

### 1. 千萬別用遞增整數（`AUTO_INCREMENT` / `SERIAL`）當主鍵！
在單機資料庫裡，遞增主鍵對 B+Tree 很友善；但在分散式 SQL 裡，Key 是按主鍵順序切 Range / Region 的，**連續遞增的新主鍵會 100% 全部打進最後一個區間的同一個 Raft Leader**，就算你買了 20 台機器，寫入吞吐量還是卡死在 1 台！
- **解法**：CockroachDB 用 **UUIDv4**（`gen_random_uuid()`）或 Hash-sharded Index；TiDB 用專屬的 **`AUTO_RANDOM`**（在高位自動塞入隨機 shard bits，既分散熱點又維持 64-bit 整數效能）。

### 2. 應用層一定要寫「交易重試迴圈（Retry Loop）」
在 CockroachDB（Serializable）下，遇到並行寫入衝突或 HLC Read Restart，資料庫會回傳 `SQLSTATE 40001`（`serialization_failure`）。這不是系統壞了，而是它在保護你的資料一致性。在 Go 裡實務上會用官方 `crdbpgx.ExecuteTx`（或 C# 用 Polly 包一層針對 `40001` 的重試）：

~~~go
// Go + pgx 搭配 CockroachDB 自動重試 Serializable 衝突
err := crdbpgx.ExecuteTx(ctx, pool, pgx.TxOptions{}, func(tx pgx.Tx) error {
    _, err := tx.Exec(ctx,
        "UPDATE accounts SET balance = balance - $1 WHERE id = $2", amount, fromID)
    if err != nil {
        return err
    }
    _, err = tx.Exec(ctx,
        "UPDATE accounts SET balance = balance + $1 WHERE id = $2", amount, toID)
    return err
})
~~~

### 3. 跨區域（Multi-Region）延遲受限於光速，善用資料在地化
Raft 寫入需要多數派副本確認。如果你把 3 個副本放在新加坡、東京、美西，每一筆 `INSERT` 都要等跨洋 RTT（~100–200 ms）。
- 實務上要善用 **Locality / Placement Rules**（CockroachDB 的 `REGIONAL BY ROW` 或 TiDB 的 Placement Policy），例如把馬來西亞與新加坡用戶的資料主副本（Leaseholder / Raft Leader）釘在新加坡機房，讀取不用跨海，寫入在鄰近可用區完成共識。

### 4. 什麼時候「不要」用分散式 SQL？
工程上最常犯的錯是過早分散式化。如果資料量在幾 TB 以內、寫入 QPS 還在單機撐得住的範圍，**一台精心調校的單機 PostgreSQL + Read Replica** 永遠比分散式 SQL 更便宜、延遲更低（少了網路跳轉與 Raft 共識開銷）、維運也單純得多。只有當你真的碰到**單機寫入瓶頸、零停機跨區容災（RPO=0）、或不想再手工維護分庫分表**時，分散式 SQL 才值得上場。

---

## 進階第四組完課！下一組（第 85～90 堂）主題提議

恭喜完成進階第四組（第 79～84 堂：虛擬化、開機流程、GC、編譯與 Wasm、CDN 與邊緣運算、分散式 SQL）！

接下來建議 **進階第五組（第 85～90 堂）**，聚焦在「現代系統安全、硬體 I/O、搜尋與分析引擎、事件架構與系統韌性」——全都是跟 Go / C# / Docker / 雲端／AI 實務直接接軌的底層功底：

- **第 85 堂**：軟體供應鏈安全與容器沙盒（SBOM、Sigstore、seccomp、AppArmor、gVisor）
- **第 86 堂**：現代儲存硬體與 I/O 實戰（SSD/NVMe 內部、FTL、Direct I/O 與 `io_uring` 進階）
- **第 87 堂**：搜尋引擎底層（倒排索引、BM25、Elasticsearch 分片與混合檢索 BM25 + 向量）
- **第 88 堂**：列式儲存與 OLAP 引擎（Parquet、Apache Arrow、ClickHouse 與 DuckDB）
- **第 89 堂**：事件驅動與變更資料擷取（CDC、Debezium、Transactional Outbox 與 Saga 模式）
- **第 90 堂**：系統韌性工程（背壓 Backpressure、負載卸載 Load Shedding、混沌工程與灰度發布）

如果對這組順序或主題有任何想換、想加的（例如想插隊講某個主題），直接告訴我就能調整；若沒特別指示，下一堂我們就從 **第 85 堂：軟體供應鏈安全與容器沙盒** 開始！

---

## 小測驗

1. 你剛把一個電商訂單系統從單機 MySQL 遷移到 9 個儲存節點的 TiDB（或 CockroachDB），表結構照搬原本的 `id BIGINT AUTO_INCREMENT PRIMARY KEY`。一做壓測，發現系統總 TPS 跟單機時期差不多，監控圖顯示只有 1 台儲存節點的 CPU 飆到 100%，另外 8 台都在發呆。(a) 請從 Range / Region 與 Multi-Raft 的角度解釋為什麼會這樣。(b) 該怎麼修改主鍵設計來解決？

2. 比較 CockroachDB 的 **HLC（Hybrid Logical Clock）** 與 TiDB 的 **PD TSO（Timestamp Oracle）**：(a) 為什麼 CockroachDB 在讀取時可能會觸發 **Read Restart**，而 TiDB 不需要？(b) 如果你的業務要部署在「新加坡、法蘭克福、美東」三個跨洲機房並希望各洲就近快速寫入，哪一種時間戳架構比較容易遇到跨洲延遲瓶頸？為什麼？

3. 在 TiDB 的 **Percolator** 兩階段提交模型裡，交易同時修改了 5 個分布在不同 TiKV 節點的 Key。請問：(a) 系統如何保證這 5 個 Key 的修改「要嘛全部生效、要嘛全部不生效」（不會出現只提交一半的狀態）？(b) 為什麼把 **Primary Key** 提交完成後，就能馬上回覆用戶端成功，而不必等其餘 4 個 Secondary Keys 全部清理完畢？

<details><summary>參考答案</summary>

1. **(a)** 分散式 SQL 把表格資料按主鍵字典序編碼成 KV，並切成多個連續區間（Range / Region），每個區間由一個 Raft Group 負責寫入。使用遞增主鍵（`AUTO_INCREMENT`）時，每一筆新訂單的 Key 都會大於現有最大值，因此 100% 的寫入都會集中打到「最右邊那一個區間」的同一個 Raft Leader 所在節點，造成嚴重寫入熱點（Write Hotspot），其餘 8 台節點完全幫不上忙。**(b)** 把主鍵改成能均勻分散到不同區間的設計：在 CockroachDB 改用 **UUIDv4**（`gen_random_uuid()`）或 Hash-sharded Index；在 TiDB 改用 **`AUTO_RANDOM`**（在高位填入隨機 bits 打散區間），讓新訂單均勻分散到所有節點的 Raft Leader 上。

2. **(a)** CockroachDB 去中心化，依賴各節點自己的 NTP + 邏輯時鐘（HLC），但普通機器之間存在時鐘偏移（預設 `max_offset = 500ms`）。當交易讀取時，若撞見一筆時間戳落在不確定視窗 `[read_ts, read_ts + max_offset]` 內的寫入，無法判斷真實先後順序，為了守住 **Serializable** 隔離等級，只能拉高讀取時間戳觸發 **Read Restart**；而 TiDB 的 TSO 是由單一 PD Leader 全域單調發放的，時間戳本身就是嚴格全序（沒有時鐘偏移的不確定視窗），所以不需要 Read Restart。**(b)** **TiDB 的中心化 PD TSO** 比較容易在跨洲多活寫入時遇到瓶頸：因為無論請求落在哪一洲，每筆交易開始與提交都必須向位於單一機房的 PD Leader 請求 TSO，光拿兩次時間戳就得付兩趟跨洲 RTT；CockroachDB 的 HLC 每個節點本地就能產生時間戳，搭配資料在地化（Regional by Row）更適合跨洲多活。

3. **(a)** Percolator 在 Phase 1（Prewrite）先把 5 個 Key 的資料與 Lock 全部寫好，且所有 Secondary Keys 的 Lock 都記錄著同一個 **Primary Key** 的指標；Phase 2（Commit）時，只要把 **Primary Key** 這單一筆紀錄原子地從 Lock 轉成 Write 紀錄（單一 Raft Group 內的原子操作），整個交易就正式生效；若 Primary Key 提交失敗或超時被回滾，則 5 個 Key 通通無效。靠「單一 Primary Key 當作真相來源（Single Point of Commit）」保證原子性。**(b)** 因為 Primary Key 一旦提交成功，交易結果就已經不可逆轉地確定了；如果其他並行交易在 Secondary Keys 的 Lock 還沒清理完之前就讀到它們，只要順著 Lock 裡記錄的 Primary Key 位置去查詢狀態，就能立刻確認「這筆交易已提交（拿它的 `commit_ts` 讀取並順手幫忙清理 Lock）」，所以不必阻塞用戶端等背景清理完成。

</details>
