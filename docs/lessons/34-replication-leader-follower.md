# 第 34 堂：複寫（Replication）：主從、同步/非同步

> **位置**：資料庫系統 → 從「單機」走向「多機」的第一步。前面 23–33 堂都在一台機器裡：頁、索引、WAL、交易、查詢。從這堂開始資料要放到**好幾台機器**上，先講最基本的「同一份資料複製多份」（複寫），下一堂講「把資料切開放」（分片），再下一堂講跨機交易（2PC），然後就正式進入第四部分「共識層」。複寫正是共識問題的起點：好幾份副本，誰說了算？

## 0. 先公布第 33 堂測驗答案

1. **代表**：build 端放不進 `work_mem`，PostgreSQL 被迫做 Grace Hash Join，把兩邊切成 32 個分區寫到暫存檔再讀回來，多了大量磁碟 I/O（約 3(M+N) 而非 M+N）。**加速方向**：(a) 只對這個查詢調高 `work_mem`（`SET LOCAL work_mem = '256MB'`，別全域調）；(b) 讓 build 端變小：先 WHERE 過濾、只 SELECT 需要的欄位、確認選的是較小的那邊；(c) 修正統計資訊，避免大表被誤估成小表；(d) 處理資料傾斜的熱點 key；(e) 報表改用預先彙總表或物化檢視。
2. **這是應用層的 Index Nested Loop Join**：外層 5,000 張訂單，內層每次用主鍵索引查一個使用者。成本主要是**外層列數 × 每次網路來回**（5,000 × ~1 ms ≈ 5 秒），資料庫端索引查找反而便宜。**改寫一**：讓資料庫做 join，`.Include(o => o.User)` 或投影 `Select(o => new { o.Amount, o.User.Name })`，一次查詢。**改寫二**：應用層 Hash Join，先 `ids = orders.Select(o => o.UserId).Distinct()`，再 `db.Users.Where(u => ids.Contains(u.Id)).ToDictionaryAsync(u => u.Id)`，逐張訂單查 Dictionary，只要 2 次來回。
3. **不能用 Hash Join**：雜湊只能判斷「相等」，範圍條件無法用雜湊值定位。**預期**：Nested Loop，price_tiers（20 列，1 頁）放記憶體（PG 常加 `Materialize` 節點），掃一遍 orders，每列比 20 個級距。I/O ≈ 掃一遍 orders，CPU ≈ 1,000 萬 × 20 = 2 億次比較，幾秒內完成。若 `amount` 有索引，也可反過來以 price_tiers 為外層、對 orders 做 20 次 Index Range Scan。

## 1. 為什麼要複寫？

把同一份資料放在多台機器上，通常是為了三件事：

| 目的 | 說明 | 你熟悉的例子 |
|---|---|---|
| **高可用（HA）** | 一台掛了，另一台頂上 | AWS RDS Multi-AZ、Azure SQL 的 zone redundant |
| **讀取擴展** | 讀流量分給多台副本 | RDS Read Replica、報表連 replica |
| **降低延遲** | 副本放在離使用者近的地方 | 跨區域的 Aurora Global Database、Cosmos DB 多區域 |

如果資料永遠不變，複寫很簡單：複製一次就好。**所有的難題都來自「變更」**：一筆寫入怎麼送到每個副本？送到之前有人來讀怎麼辦？主節點在送到一半時掛了怎麼辦？

## 2. 三種拓撲

```mermaid
flowchart LR
  subgraph A[單主 Leader-Follower]
    L1[Leader] --> F1[Follower]
    L1 --> F2[Follower]
  end
  subgraph B[多主 Multi-Leader]
    M1[Leader 新加坡] <--> M2[Leader 東京]
  end
  subgraph C[無主 Leaderless]
    Cl[Client] --> N1[Node]
    Cl --> N2[Node]
    Cl --> N3[Node]
  end
```

- **單主（主從、Leader-Follower、Primary-Replica）**：所有寫入只進 Leader，Leader 把變更送給 Follower；讀可以去任一台。MySQL、PostgreSQL、SQL Server Always On、MongoDB replica set、Redis 都是這種。**這堂的重點**。
- **多主（Multi-Leader）**：多個節點都能接受寫入，彼此互相同步。適合多資料中心、離線可寫（例如手機 App 離線編輯、Google Docs）。代價是**寫入衝突**：兩邊同時改同一列，誰贏？（第 48 堂 CRDT 會回來解這個。）
- **無主（Leaderless，Dynamo 風格）**：客戶端直接寫好幾個節點，靠 **quorum** 判斷成功。Cassandra、DynamoDB、Riak。

## 3. 主從複寫在送什麼？

Leader 要把「發生了什麼變更」送給 Follower。有幾種格式：

1. **語句複寫（statement-based）**：直接送 SQL，例如 `UPDATE users SET last_login = NOW()`。問題：`NOW()`、`RAND()`、自增 ID、觸發器在不同機器上結果可能不同。MySQL 早期預設，現在少用。
2. **WAL 傳送（physical replication）**：直接把第 26 堂講的 WAL（redo log）位元組流送過去，Follower 照著重放到**一模一樣的頁**。PostgreSQL streaming replication 就是這個。優點：精確、快。缺點：和儲存格式綁死，主從必須同版本，不能跨大版本、不能只複製一張表。
3. **邏輯（列）複寫（logical / row-based）**：送「哪張表、哪一列、改前改後的值」。MySQL 的 row-based binlog、PostgreSQL logical replication（`CREATE PUBLICATION / SUBSCRIPTION`）。可跨版本、可挑表，也正是 **CDC（Change Data Capture）** 的基礎：Debezium 讀 binlog/邏輯解碼，把每筆變更丟進 Kafka（第 59 堂）。

> 連回第 26 堂：WAL 原本是為了「當機後在**同一台**重放」；複寫只是把重放搬到**另一台**。所以 Follower 本質上就是一台「永遠在做 crash recovery」的機器。

## 4. 同步 vs 非同步：這堂最重要的取捨

一筆寫入，Leader 要等到什麼程度才回覆客戶端「成功」？

```mermaid
sequenceDiagram
  participant C as Client
  participant L as Leader
  participant F1 as Follower 1 (同步)
  participant F2 as Follower 2 (非同步)
  C->>L: INSERT order
  L->>L: 寫入本地 WAL 並 fsync
  L->>F1: 送 WAL
  L-->>F2: 送 WAL（不等）
  F1->>F1: 寫入 WAL 並 fsync
  F1->>L: ACK
  L->>C: COMMIT 成功
  Note over F2: 可能晚幾毫秒到幾分鐘才套用
```

| 模式 | Leader 何時回成功 | 優點 | 缺點 |
|---|---|---|---|
| **同步** | 所有（或指定）Follower 確認收到 | Leader 掛了資料也不丟 | 寫入延遲 = 最慢副本；任一副本卡住，寫入全部卡住 |
| **非同步** | 自己寫完 WAL 就回 | 最快，副本壞了不影響寫入 | Leader 掛掉時，還沒送出的寫入**永久遺失** |
| **半同步** | 至少 1 個（或 k 個）副本確認 | 折衷：至少兩台有資料 | 延遲仍受最快那個副本影響 |

實務設定：

- **PostgreSQL**：`synchronous_standby_names = 'ANY 1 (r1, r2)'` 就是「任一台確認即可」的半同步；`synchronous_commit` 還能細分到 `remote_write`（對方收到）、`on`（對方 fsync）、`remote_apply`（對方已套用、讀得到）。甚至可以對單一交易 `SET LOCAL synchronous_commit = off`，例如記 log 這種丟了也無妨的寫入。
- **MySQL**：semi-sync replication 外掛，`rpl_semi_sync_master_wait_for_slave_count`。
- **AWS RDS Multi-AZ**：備援節點是**同步**複寫（所以容錯切換不丟資料）；**Read Replica** 是**非同步**（所以會有延遲）。這兩個名詞常被混為一談，但保證完全不同。
- **Aurora**：把同步這件事下放到儲存層：寫入送到 3 個 AZ 的 6 份儲存，**6 份裡 4 份確認**就算成功，這其實就是 quorum（第 7 節）。

把 RPO（可接受丟多少資料）帶進來想：非同步的 RPO 是「複寫延遲那段時間」，同步的 RPO ≈ 0。

## 5. 複寫延遲（replication lag）帶來的怪現象

非同步副本落後是常態，平時幾毫秒，大批次寫入或副本 I/O 吃緊時可能是幾分鐘。讀副本時會出現三種經典異常：

### 5.1 讀不到自己剛寫的（Read-your-writes）

使用者改完暱稱，頁面重新整理，讀請求被送到落後的副本，看到舊暱稱，以為沒存成功。

**解法**：
- 使用者「自己的東西」一段時間內都讀 Leader（例如寫入後 10 秒內，或用 cookie 記住）。
- 記下寫入時的位置（PostgreSQL 的 LSN、MySQL 的 GTID），讀副本前確認它已追上：PG 可比較 `pg_last_wal_replay_lsn()`；MySQL 有 `WAIT_FOR_EXECUTED_GTID_SET()`。

### 5.2 時光倒流（Monotonic reads）

第一次讀命中進度快的副本 A，看到新留言；第二次讀命中落後的副本 B，留言又不見了。

**解法**：同一個使用者固定讀同一個副本（按 user_id 做雜湊路由，第 21 堂的 L7 負載平衡 sticky）。

### 5.3 因果顛倒（Consistent prefix）

先有問題才有回答，但副本先收到回答、後收到問題，讀者看到「回答在問題之前」。在分片的系統中最常見（不同分片各自複寫）。第 39 堂的 Lamport/vector clock 就是為了捕捉這種因果關係。

### C# / Go 實務：讀寫分離

```csharp
// EF Core：兩個 DbContext，一個連 primary，一個連 replica
services.AddDbContext<WriteDb>(o => o.UseNpgsql(cfg["Db:Primary"]));
services.AddDbContext<ReadDb>(o => o.UseNpgsql(cfg["Db:Replica"])
    .UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking));
```

```go
// Go：兩個 *sql.DB；剛寫完的請求強制走 primary
func (s *Store) dbFor(ctx context.Context) *sql.DB {
    if wroteRecently(ctx) { // 例如 request context 帶了 "read-primary" 旗標
        return s.primary
    }
    return s.replica
}
```

規則：**交易內、寫完馬上要讀、對一致性敏感（餘額、庫存）的讀，全部走 primary**；列表、報表、搜尋等可以容忍幾秒舊資料的，才丟 replica。

## 6. 容錯切換（Failover）：最容易出事的地方

Leader 掛了，要把某個 Follower 升為新 Leader。步驟看似簡單：

1. **偵測**：通常靠心跳逾時（例如 30 秒沒回應）。但「沒回應」可能只是網路慢或 GC 停頓（Go/C# 的 GC、長時間 `fsync`）。
2. **選新主**：挑資料最新的 Follower（LSN 最大）。
3. **重新導向**：客戶端改寫到新 Leader（DNS、VIP、Proxy 如 PgBouncer/ProxySQL、RDS 的 endpoint 切換）。

會出事的地方：

- **非同步時資料遺失**：舊 Leader 有幾筆寫入還沒送出就掛了，新 Leader 沒有。舊 Leader 回來後這些寫入通常只能丟掉。GitHub 2012 年就發生過：新主的自增 ID 和已存在 Redis 裡的 ID 撞號，導致使用者看到別人的私人資料。
- **腦裂（split-brain）**：舊 Leader 沒死，只是網路斷了；兩邊都以為自己是 Leader，都在接受寫入，資料分岔。解法是 **fencing**：用遞增的 epoch/term 號碼，舊 Leader 的寫入一律拒絕（STONITH：Shoot The Other Node In The Head）。
- **逾時怎麼設**：太短 → 誤判、頻繁切換；太長 → 停機久。

這三個問題（誰是 Leader、大家要對「誰是 Leader」達成一致、如何避免兩個 Leader）**正是共識演算法要解決的事**。Patroni（PostgreSQL HA）就是把「誰是主」這件事交給 etcd（Raft）決定；MongoDB replica set 內建類 Raft 的選舉。第 42–44 堂會回來細講。

## 7. 預告：無主複寫與 Quorum

無主系統沒有單一 Leader，寫入同時送 n 個副本，等 w 個確認；讀取同時問 r 個副本，取版本最新的。只要

**w + r > n**

讀和寫的副本集合必然有交集，至少讀到一份最新的。常見設定 n=3、w=2、r=2。Cassandra 的 `QUORUM` 一致性等級、DynamoDB 的強一致讀，都是這個想法的變形；Aurora 的 6 份寫 4 份、讀 3 份（4+3>6）也是。落後的副本靠 **read repair**（讀時發現舊就順手修）和 **anti-entropy**（背景用 Merkle tree 比對）追上。

## 8. 一句話總結

**複寫就是把 WAL（或列變更）從 Leader 送到 Follower 重放；同步複寫用延遲換「不丟資料」，非同步複寫用「可能遺失與讀到舊資料」換速度與可用性，而 Leader 掛掉時的容錯切換（偵測、選主、防腦裂）就是把我們帶進共識演算法的那扇門。**

## 9. 小測驗

1. 你的服務用 AWS RDS PostgreSQL，有 Multi-AZ，另外開了一台 Read Replica 給 API 的讀取流量。使用者回報：「下單後跳轉到訂單詳情頁，有時候顯示『找不到訂單』，重新整理一下就有了。」原因是什麼？請提出至少兩種修法，並說明各自的代價。
2. 某團隊為了「絕對不丟資料」，把 PostgreSQL 設成 `synchronous_standby_names = 'r1'`、只有一台同步副本 r1。某天 r1 所在的機器磁碟故障，整個服務的寫入全部卡住。為什麼？你會怎麼調整設定，在「不丟資料」和「可用性」之間取得比較好的平衡？
3. 一個三節點的無主資料庫，n=3。如果設定 w=1、r=1，會有什麼問題？如果設定 w=3、r=1 呢？各適合什麼樣的工作負載？

<details><summary>參考答案</summary>

1. **原因**：寫入（下單）進 primary，緊接著的讀取（詳情頁）被送到**非同步**的 Read Replica，副本還沒套用這筆寫入，違反 read-your-writes。Multi-AZ 的備援是同步的，但它不接讀流量，和這個問題無關。**修法一**：寫完後的那次讀（或寫入後幾秒內該使用者的讀）一律走 primary；代價是 primary 讀負載增加、程式要多一層路由判斷。**修法二**：下單 API 直接回傳完整訂單資料，詳情頁先用回傳值渲染，不必馬上再查；代價是 API 設計要調整、仍有其他頁面可能讀到舊資料。**修法三**：寫入後記下 commit 的 LSN（`pg_current_wal_lsn()`），讀 replica 前檢查 `pg_last_wal_replay_lsn()` 已追上，否則等一下或改讀 primary；代價是實作較複雜、多一次查詢。也可以加上監控 `ReplicaLag` CloudWatch 指標。
2. **原因**：同步複寫下，primary 每筆 commit 都要等 r1 確認；r1 掛了就永遠等不到，所有寫入交易卡在 commit。只有一台同步副本，等於把可用性綁在兩台機器同時健康上，比單機還差。**調整**：至少準備兩台以上副本，設成 quorum 形式的半同步，例如 `synchronous_standby_names = 'ANY 1 (r1, r2)'`：任一台確認就成功，任一台壞掉寫入照常。搭配 Patroni 之類的 HA 工具在副本全掛時自動降級（Patroni 的 `synchronous_mode` 會動態調整名單）。對不重要的寫入可以用 `SET LOCAL synchronous_commit = off` 進一步降低延遲。
3. **w=1、r=1**：w + r = 2，不大於 n=3，讀和寫的副本集合可能沒有交集，剛寫入的值可能讀不到（讀到舊值），只能提供最終一致性；優點是寫和讀都最快、只要一台活著就能讀寫。適合可容忍舊資料、追求低延遲高可用的場景，例如點擊計數、使用者活動記錄、快取型資料。**w=3、r=1**：w + r = 4 > 3，保證讀到最新值，而且讀只要問一台，讀非常快；但寫入要三台都確認，任一台掛掉寫入就失敗，寫入延遲等於最慢的那台。適合讀多寫少、寫入可以容忍偶爾失敗或重試的場景，例如設定檔、商品目錄、權限資料。

</details>
