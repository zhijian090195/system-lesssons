# 第 31 堂：MVCC 多版本並行控制

> **位置**：資料庫系統 → 交易與並行控制。上一堂的 2PL 用「鎖」讓交易排隊，代價是讀寫互卡。這一堂講另一條路：**同一列保留多個版本，讓讀的人讀舊版、寫的人寫新版**。PostgreSQL、MySQL InnoDB、Oracle、SQL Server 的快照隔離都靠它。

## 0. 先公布第 30 堂測驗答案

1. **第一種排程**：T1 先拿 S(A)、X(B)，之後才放 A、B，遵守 2PL；**T2 違反 2PL**，因為它放了 A 之後又去拿 S(B)。不過 T1 握著 X(B) 到最後，T2 的 S(B) 要等 T1 放 B，等價順序是 T1 → T2，結果還是可序列化。違反 2PL 不一定出錯，只是不再「保證」正確。**第二種排程**：T1 在拿 X(B) 之前就放掉 A，T1 也違反 2PL。T2 可以在 T1 放 A 之後立刻寫 A，並在 T1 寫 B 之前讀 B。這樣 A 上是 T1 → T2，B 上是 T2 → T1，形成環，**不可序列化**。
2. **原因**：(a) **S 鎖升級成 X 鎖**：同一個 user 的兩個請求都先拿到 S（S 和 S 相容），接著都要 X，各自等對方放 S，一定死結。(b) **user_id 沒有索引**：InnoDB 只能掃全表，每一列和每個縫隙都加 next-key 鎖，等於鎖住整張表，連不同 user 的請求也會互卡。(c) 多列用不同順序加鎖，也會增加死結。**修正**：一開始就用 `SELECT ... FOR UPDATE` 直接拿 X 鎖，或乾脆只用一句條件更新 `UPDATE orders SET status='paid' WHERE user_id=? AND status='pending'`，再檢查影響列數；替 `user_id` 加索引；縮短交易；捕捉 1213 後重試整個交易。
3. 偵測死結要建**全域**等待圖。每台機器只看得到自己的鎖等待，要把各節點的邊收集起來才能找環。這需要額外的網路往返，時間差還會造成誤判（phantom deadlock），而且找環期間交易一直卡著。Wound-wait 和 wait-die 只看交易的時間戳，就能在**本地**立刻決定要等還是回滾，不用協調，也保證不會成環。舊交易永遠不會被犧牲，所以也沒有飢餓問題。代價是可能多回滾一些其實不會死結的交易，但在分散式環境下，這比做全域偵測划算。Spanner 的 TrueTime 時間戳也讓「誰比較老」有全域一致的判斷依據。

---

## 1. 問題：為什麼讀一定要擋寫？

在 2PL 底下，跑月報的交易對 10 萬列拿 S 鎖，這段時間所有想更新這些列的交易都要等。反過來，一筆寫入沒 commit，讀的人也要等。

MVCC 的想法很簡單：

> **寫入不覆蓋舊資料，而是產生新版本。每個交易依照自己的「快照」，挑一個它該看到的版本來讀。**

結果是：

- **讀不擋寫，寫不擋讀**（最大的好處）
- **寫還是會擋寫**：兩個交易改同一列，仍然要用鎖或衝突檢查

這就像 Git：你在自己的 branch 上看到的是某個 commit 的快照，別人 push 新 commit 不會改到你眼前的檔案。

## 2. 核心元件：版本、交易 ID、快照

每個交易開始時拿到一個遞增的**交易 ID**（xid）。每一列的每個版本都記著：

- **誰建立了它**（PostgreSQL 叫 `xmin`）
- **誰刪除或取代了它**（`xmax`，還沒被取代時是空的）

**快照**（snapshot）就是一張「此刻哪些交易已經 commit」的清單，通常簡化成三個值：

- `xmin`：比這個小的交易都已經結束
- `xmax`：大於等於這個的交易，在快照建立時還沒開始
- `xip`：建立快照時還在跑的交易清單

**可見性規則**（白話版）：一個版本對我可見，條件是

1. 建立它的交易在我的快照裡**已經 commit**（或就是我自己），而且
2. 刪除它的交易**還沒 commit**，或對我的快照來說不存在

## 3. 一個例子：帳戶餘額

```mermaid
sequenceDiagram
    participant T100 as T100（報表）
    participant DB as accounts(id=1)
    participant T101 as T101（轉帳）
    Note over DB: v1: balance=500, xmin=90, xmax=∅
    T100->>DB: BEGIN（快照：100 以前已 commit 的才看得到）
    T101->>DB: UPDATE balance=300
    Note over DB: v1.xmax=101<br/>v2: balance=300, xmin=101
    T100->>DB: SELECT → 看到 v1 = 500（101 不在快照裡）
    T101->>DB: COMMIT
    T100->>DB: 再 SELECT → 仍然是 500（快照不變，RR）
    Note over T100: 若是 Read Committed，每句 SELECT 重拿快照 → 300
```

這同時說明了第 29 堂的隔離等級在 MVCC 下怎麼實作：

| 隔離等級 | 快照什麼時候拿 |
|---|---|
| Read Committed | **每一句** SQL 開始時拿新快照 |
| Repeatable Read / Snapshot Isolation | **交易第一句** SQL 時拿一次，整個交易沿用 |
| Serializable（PG 的 SSI） | 同 RR，另外追蹤讀寫依賴，偵測到危險結構就中止 |

## 4. 兩大實作流派

### PostgreSQL：新版本直接放在 heap（append）

- `UPDATE` = 把舊版本標上 `xmax`，在 heap 裡**插入一整列新版本**
- 舊版本留在原地，所以表會「膨脹」（bloat）
- 索引要指向新版本。如果改的欄位不在任何索引上，而且新版本放得進同一頁，就能走 **HOT update**（Heap-Only Tuple），不用更新索引
- 清理靠 **VACUUM**：確認沒有任何快照還需要某個舊版本後，才回收它的空間

### MySQL InnoDB / Oracle：原地更新 + undo log

- `UPDATE` = **原地改**主鍵索引裡的那一列，把舊值寫進 **undo log**
- 每一列有隱藏欄位 `DB_TRX_ID`（最後修改者）和 `DB_ROLL_PTR`（指向 undo 的指標）
- 讀的人如果發現這一版太新，就順著 roll pointer 一路往回找，直到找到自己可見的版本（版本鏈）
- 叫 **Read View** 的東西，就是 InnoDB 的快照
- 清理靠 **purge thread**：沒有 Read View 需要的 undo 才刪掉

```
InnoDB 版本鏈：
主鍵索引中的列 [balance=300, trx=101] --roll_ptr--> undo [balance=500, trx=90] --> undo [balance=800, trx=70]
  T100 的 Read View 看不到 101 → 往回走 → 讀到 500
```

| | PostgreSQL | InnoDB |
|---|---|---|
| 新版本放哪 | heap 裡新的一列 | 原地，舊版本放 undo |
| 讀最新版 | 可能要跳過死版本 | 直接讀 |
| 讀舊版 | 直接讀 | 順著 undo 鏈往回找 |
| 清理 | VACUUM（autovacuum） | purge thread |
| 長交易的傷害 | VACUUM 回收不了 → 表膨脹 | undo 無法 purge → history list 變長、讀變慢 |

## 5. 寫寫衝突怎麼辦？

MVCC 只解決讀寫衝突。兩個交易同時改同一列時：

- **寫入還是要拿列鎖**（X 鎖）。後來的人要等前一個 commit 或 rollback
- 前一個 commit 之後：
  - **Read Committed**：後來的人用**最新版本**重新評估 WHERE，然後繼續（PG 叫 EvalPlanQual）
  - **PG 的 Repeatable Read**：發現它要改的列在自己快照之後被別人改過 → 報錯 `40001 could not serialize access due to concurrent update`，叫你重試。這就是「**first-committer-wins**」
  - **InnoDB 的 RR**：不報錯，改用**當前讀**拿最新值繼續（這就是第 29 堂第 1 題扣到 -1 的原因）

所以實務上常說：「**快照讀**」讀舊版本、不加鎖；「**當前讀**」（`UPDATE`、`DELETE`、`SELECT ... FOR UPDATE`）讀最新版本，而且要加鎖。

## 6. MVCC 擋不住的：寫入偏斜

Snapshot Isolation 不等於 Serializable。經典例子：醫院規定至少一位醫生值班，Alice 和 Bob 同時請假：

```
T1（Alice）: SELECT count(*) FROM oncall WHERE on=true  → 2，可以請假
T2（Bob）  : SELECT count(*) FROM oncall WHERE on=true  → 2，可以請假
T1: UPDATE oncall SET on=false WHERE doctor='alice'; COMMIT
T2: UPDATE oncall SET on=false WHERE doctor='bob';   COMMIT
→ 0 人值班
```

兩個交易改的是**不同列**，沒有寫寫衝突，MVCC 完全放行。解法和第 29 堂一樣：`SELECT ... FOR UPDATE` 把讀過的列鎖起來、把衝突實體化成同一列，或者用 PostgreSQL 的 **SERIALIZABLE（SSI）**，它會偵測「讀寫依賴形成危險結構」，然後中止其中一個。

## 7. 運維上的實際影響

1. **長交易是 MVCC 的天敵**。一個忘了 commit 的連線（例如 `idle in transaction`）會讓所有比它新的舊版本都不能清理
   - PG：查 `pg_stat_activity` 裡 `state = 'idle in transaction'`，設定 `idle_in_transaction_session_timeout`
   - MySQL：看 `SHOW ENGINE INNODB STATUS` 的 `History list length`
2. **大量 UPDATE 造成膨脹**：PG 的表和索引會變大，要讓 autovacuum 跟得上，熱門表可調低 `autovacuum_vacuum_scale_factor`
3. **PG 的 xid wraparound**：xid 只有 32 位元，約 21 億就繞回來。VACUUM 會把很舊的版本「凍結」（freeze），否則資料庫會強制停寫保護資料。這是 PG 上最可怕的事故之一
4. **讀副本上的長查詢**也會拖住主庫清理（PG 的 `hot_standby_feedback`）

## 8. 和你熟悉的東西連結

**Go：** 交易包裝器裡，Repeatable Read 要預期 40001 並重試；只讀報表可以宣告 ReadOnly，讓資料庫少做事。

```go
// 報表：一致的快照，而且不擋任何寫入
tx, err := db.BeginTx(ctx, &sql.TxOptions{
    Isolation: sql.LevelRepeatableRead,
    ReadOnly:  true,
})
if err != nil { return err }
defer tx.Rollback()
// 這裡所有 SELECT 都讀同一個快照，跑 10 分鐘也不會鎖住轉帳
```

**C# / EF Core：** `[Timestamp]` / `rowversion` 的樂觀並行控制，就是在應用層手寫 MVCC 的寫寫衝突檢查：

```csharp
public class Product {
    public int Id { get; set; }
    public int Stock { get; set; }
    [Timestamp] public byte[] RowVersion { get; set; } = default!;
}
// SaveChanges 產生：UPDATE ... WHERE Id=@id AND RowVersion=@old
// 影響 0 列 → DbUpdateConcurrencyException → 重新讀取再試（first-committer-wins）
```

SQL Server 預設的 Read Committed 是用鎖的；打開 `READ_COMMITTED_SNAPSHOT ON` 後，讀的版本存在 tempdb 的 version store，行為就接近 PG。Azure SQL Database 預設就是打開的。

**其他地方也看得到同樣的想法：**

- **Go 的 `atomic.Pointer` + copy-on-write**：讀的人拿舊指標讀舊設定，寫的人建一份新設定再換指標（這就是 RCU）
- **Docker 映像層和 overlayfs**：舊層不變，寫入時複製到新的上層
- **etcd**：每個 key 都有 revision，可以讀歷史版本，也需要 compaction 清掉舊 revision（第 44 堂會再看到）
- **LSM-Tree**（第 25 堂）：同一個 key 的多個版本靠 sequence number 區分，compaction 時丟掉沒有快照需要的舊版本

## 9. 一句話總結

**MVCC 讓每次寫入產生新版本，每個交易用快照挑出自己可見的版本，所以讀寫互不阻塞；寫寫衝突仍要靠鎖或 first-committer-wins，寫入偏斜要靠 FOR UPDATE 或 SSI，而長交易會讓舊版本清不掉，是實務上最要盯的事。**

## 10. 小測驗

1. PostgreSQL 的 RC 下，T1 開始後先 `SELECT balance FROM accounts WHERE id=1` 得到 500。T2 把它改成 300 並 commit。T1 再查一次會看到多少？換成 RR 呢？如果 T1 在 RR 下接著執行 `UPDATE accounts SET balance = balance - 100 WHERE id = 1`，PostgreSQL 和 MySQL InnoDB 的結果分別是什麼？
2. 你的 PostgreSQL 某張訂單表一週內從 2 GB 長到 20 GB，但資料列數幾乎沒變。請說出最可能的兩個原因，以及你會查哪些地方、怎麼修。
3. 為什麼說「InnoDB 讀新資料快、讀舊資料慢；PostgreSQL 剛好相反」？在「大量更新 + 長報表查詢」並存的系統裡，兩者各會遇到什麼問題？

<details><summary>參考答案</summary>

1. **RC**：每句 SQL 重新拿快照，第二次會看到 **300**。**RR**：沿用第一句的快照，還是 **500**。**RR 下接著 UPDATE**：PostgreSQL 發現 id=1 在自己的快照之後被 T2 改過，會報 `40001 could not serialize access due to concurrent update`，要整個交易重試（first-committer-wins）。InnoDB 不報錯，UPDATE 走當前讀，用最新的 300 去扣，結果是 **200**；之後 T1 自己 SELECT 也會看到 200（自己寫過的版本），但其他沒改過的列還是讀舊快照。
2. **原因**：(a) **長交易或 idle in transaction 的連線**拖住 VACUUM，死版本回收不了；(b) **大量 UPDATE/DELETE**（例如頻繁改 status）而 autovacuum 跟不上，或改到有索引的欄位，HOT 失效，連索引也一起膨脹；其他可能還有讀副本開了 `hot_standby_feedback` 加上長查詢，或有遺留的 replication slot / prepared transaction。**查**：`pg_stat_activity`（`state`、`xact_start`、`backend_xmin`）、`pg_stat_user_tables` 的 `n_dead_tup` 和 `last_autovacuum`、`pg_replication_slots`、`pg_prepared_xacts`。**修**：結束長交易，設 `idle_in_transaction_session_timeout`；對這張表調低 `autovacuum_vacuum_scale_factor`、提高 autovacuum 的成本上限；考慮降低 fillfactor，讓 HOT 有空間；空間要真的還給 OS，需要 `pg_repack`（線上）或 `VACUUM FULL`（會鎖表）。
3. **InnoDB** 原地更新，主鍵索引裡永遠是最新版本，所以讀最新版很快；讀舊版要順著 undo 鏈一路往回找，鏈越長越慢。**PostgreSQL** 每個版本都是 heap 裡獨立的一列，用快照判斷可見性後直接讀，所以讀舊版不需要回溯；但最新版本可能散在別處，掃描時還要跳過大量死版本，索引也可能指到一堆死 tuple。**大量更新 + 長報表**：InnoDB 的 undo 無法 purge，history list length 暴增，長報表本身越讀越慢，其他查詢也受影響，undo 表空間變大；PostgreSQL 則是 VACUUM 回收不了死版本，表和索引膨脹，所有查詢都變慢，嚴重時還要擔心 xid wraparound。共同的解法：報表移到讀副本或資料倉儲、縮短交易，必要時把報表切成小段。

</details>
