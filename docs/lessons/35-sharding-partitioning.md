# 第 35 堂：分片與分區（Sharding / Partitioning）

> **位置**：資料庫系統 → 多機的第二步。上一堂「複寫」是把**同一份資料複製多份**（解決可用性與讀擴展）；這堂「分片」是把**資料切開，分給不同機器各管一塊**（解決寫入擴展與容量）。實務上兩者一起用：每個分片自己再做主從複寫。下一堂（2PC）處理「一筆交易要動到好幾個分片」的難題，之後就進入第四部分「共識層」。

## 0. 先公布第 34 堂測驗答案

1. **原因**：下單寫進 primary，跳轉後的詳情頁讀取被送到**非同步**的 Read Replica，副本還沒套用這筆寫入，違反 read-your-writes。Multi-AZ 備援是同步的，但它不接讀流量，和這個問題無關。**修法**：(a) 寫入後的那次讀（或該使用者幾秒內的讀）走 primary，代價是 primary 讀負載增加、程式要多一層路由；(b) 下單 API 直接回傳完整訂單，詳情頁先用回傳值渲染，代價是 API 要改、其他頁面仍可能讀舊資料；(c) 記下 commit 的 LSN，讀 replica 前確認 `pg_last_wal_replay_lsn()` 已追上，否則等或改讀 primary，代價是實作複雜。
2. **原因**：同步複寫下每筆 commit 都要等 r1 確認；r1 掛了就永遠等不到，寫入全卡在 commit。只有一台同步副本，等於可用性綁在兩台同時健康，比單機還差。**調整**：至少兩台副本，用 quorum 半同步 `synchronous_standby_names = 'ANY 1 (r1, r2)'`，任一台確認即可；搭配 Patroni 的 `synchronous_mode` 自動調整；不重要的寫入可 `SET LOCAL synchronous_commit = off`。
3. **w=1、r=1**：w + r = 2 ≤ 3，讀寫集合可能沒交集，會讀到舊值，只有最終一致性；但最快、最耐故障。適合點擊數、活動記錄、快取型資料。**w=3、r=1**：4 > 3，保證讀到最新，而且讀很快；但寫要三台都確認，任一台掛寫入就失敗。適合讀多寫少的設定、商品目錄、權限資料。

## 1. 為什麼要分片？

複寫能擴展**讀**，但**每台副本都存全部資料、都要套用全部寫入**。當：

- 資料量大到一台機器的磁碟／記憶體放不下（幾十 TB），或
- 寫入量大到單一 Leader 撐不住（每秒幾十萬筆），

就只能把資料**切開**：A 機器負責一部分 key，B 機器負責另一部分。每塊叫一個 **分片（shard）**，也叫 partition（Kafka、Cassandra）、region（HBase、TiKV）、vnode（Dynamo）、tablet（Bigtable、Spanner）、chunk（MongoDB），本質相同。

> 名詞小提醒：PostgreSQL 的「table partitioning」是**同一台機器內**把大表切成多個子表（方便刪舊資料、partition pruning）；「sharding」通常指**跨機器**。原理（怎麼切）是共通的。

分片的目標只有一個：**讓資料和負載平均分散**。若分得不平均，某個分片承擔特別多的流量，叫 **熱點（hot spot）**，最壞情況所有流量都打到一台，分了等於沒分。

## 2. 切法一：按 Key 範圍（Range Partitioning）

把 key 排序後切成連續區間，像百科全書分冊：

| 分片 | key 範圍 |
|---|---|
| S1 | A – F |
| S2 | G – M |
| S3 | N – S |
| S4 | T – Z |

- **優點**：範圍查詢很有效率（`WHERE created_at BETWEEN ...` 只需要掃一兩個分片）；區間可以依資料量動態切分（TiKV 的 region 超過 96MB 就自動 split）。
- **缺點**：**順序寫入會造成熱點**。若 key 是時間戳或自增 ID，所有新寫入都落在「最後一個」區間。今天的 log 全部打到同一台。
- **解法**：key 前面加上別的維度，例如 `sensor_id + timestamp`，讓寫入分散到不同感測器的區間；代價是「查某段時間的所有感測器」要掃所有分片。

用的系統：HBase、Bigtable、Spanner、TiKV/TiDB、CockroachDB、MongoDB（range sharding）。

## 3. 切法二：按 Key 的雜湊（Hash Partitioning）

先對 key 算雜湊，再按雜湊值分配：

```
shard = hash(user_id) % N
```

- **優點**：雜湊會把相鄰的 key 打散，資料和負載很平均，順序 ID 也不會熱點。
- **缺點**：**範圍查詢沒了**，`user_id BETWEEN 100 AND 200` 要問每一個分片（scatter-gather）。

### 致命陷阱：`hash % N` 的重新分配

當 N 從 4 變成 5，`hash(k) % 4` 和 `hash(k) % 5` 對大部分 key 都不一樣，**約 80% 的資料都得搬家**。這在線上系統是災難。兩個常見解法：

**(a) 固定數量的分區（預先多切）**：一開始就切成很多分區（例如 1,024 個），遠多於機器數；每台機器管好幾個分區。加機器時，只要把**整個分區**從舊機器搬幾個過去，key→分區的對應永遠不變。Redis Cluster（16,384 個 slot）、Elasticsearch、Kafka、Couchbase 都這樣做。

**(b) 一致性雜湊（Consistent Hashing）**：把雜湊空間想成一個環，機器和 key 都雜湊到環上，key 順時針找到的第一台機器就是它的歸屬。加一台機器只影響它在環上「前面一段」的 key，約 1/N 的資料需要搬。為了平均，每台實體機器在環上放很多「虛擬節點」。Dynamo、Cassandra、Memcached 客戶端都用它。

```mermaid
flowchart LR
  subgraph 環["雜湊環（0 ~ 2^32）"]
    A["節點 A @ 10"] --> B["節點 B @ 40"] --> C["節點 C @ 75"] --> A
  end
  K1["key x → hash 25"] -.順時針.-> B
  K2["key y → hash 60"] -.順時針.-> C
  K3["key z → hash 90"] -.順時針.-> A
```

若新增節點 D @ 55，只有雜湊落在 40–55 的 key 從 C 搬到 D，其他完全不動。

## 4. 熱點不只來自切法：熱門 Key

就算雜湊很平均，**單一 key 太紅**也沒救：明星發文、限時搶購商品、全站共用的計數器。同一個 key 永遠落在同一個分片。

應用層常見做法：

- **Key 加鹽**：把 `counter:product:42` 拆成 `counter:product:42:0` ~ `:9`，寫入隨機挑一個，讀取時加總 10 個。寫入分散了，讀取變貴。
- **快取**：熱門讀取放 Redis／CDN／程序內快取。
- **批次合併**：用訊息佇列先收集，每秒彙總一次再寫。

這是應用自己要懂資料分佈的地方，資料庫通常無法自動解決。

## 5. 次要索引（Secondary Index）怎麼辦？

主鍵決定資料在哪個分片。但如果要查「所有 `color = 'red'` 的商品」呢？有兩種做法：

| | **本地索引（document-partitioned）** | **全域索引（term-partitioned）** |
|---|---|---|
| 存放 | 每個分片只索引**自己**的資料 | 索引本身也按**索引值**分片（red 全在分片 X） |
| 寫入 | 只改一個分片，快 | 一筆寫入可能要改好幾個分片的索引，常是非同步的 |
| 讀取 | 必須問**所有**分片（scatter-gather），慢、受最慢那台拖累（tail latency） | 只問一個索引分片，快 |
| 例子 | MongoDB、Elasticsearch、Cassandra 本地索引 | DynamoDB GSI（非同步更新，最終一致）、TiDB 全域索引 |

DynamoDB 的 GSI 是你可能碰過的：寫入後立刻用 GSI 查，有時查不到，原因就是全域索引是非同步更新的，和上一堂的複寫延遲是同一回事。

## 6. 請求路由：客戶端怎麼知道要找哪台？

```mermaid
flowchart TB
  subgraph 方式1[① 任一節點轉發]
    C1[Client] --> N1[任一節點] -->|不是我的就轉| N2[正確節點]
  end
  subgraph 方式2[② 路由層]
    C2[Client] --> R["Router（mongos / Vitess vtgate / Citus coordinator）"] --> S[正確分片]
  end
  subgraph 方式3[③ 聰明的客戶端]
    C3["Client（拿著分片地圖）"] --> S3[正確分片]
  end
```

- ① Cassandra（gossip 協定讓每個節點都知道分佈）、Redis Cluster（回 `MOVED` 重導）。
- ② MongoDB 的 mongos、MySQL 的 Vitess、PostgreSQL 的 Citus。
- ③ Kafka 客戶端先抓 metadata，直接連到 partition leader；StackExchange.Redis、go-redis 的 cluster 模式也是。

不管哪種，都有一個核心問題：**「哪個分片在哪台機器」這份地圖誰說了算？** 機器增減、分片搬家時，所有人要對地圖達成一致。答案通常是一個**共識服務**：HBase 和舊版 Kafka 用 ZooKeeper，新版 Kafka 用 KRaft，Kubernetes 和 TiDB（PD）用 etcd（Raft）。我們又一次站在共識層的門口。

## 7. 再平衡（Rebalancing）

資料成長、機器增減時，要把分片在機器間搬動。好的再平衡要做到：

1. 搬完後負載平均；
2. 搬的過程中照常讀寫；
3. 只搬必要的資料（所以別用 `hash % N`）。

**要不要全自動？** 自動再平衡很方便，但危險：某台機器只是暫時變慢，系統誤判它掛了，開始大量搬資料，搬資料又加重網路和磁碟負擔，讓更多機器變慢……連鎖故障。很多團隊選擇「系統提出建議、由人按下確認」。

## 8. 連結到你熟悉的實務

- **C# / EF Core**：自己做分片時常見的模式是「多個 DbContext + 依 tenantId 選連線字串」，就是應用層路由（方式 ③）。多租戶 SaaS 按 tenant 分片是最自然的切法，但要提防一個超大客戶變成熱點。
- **Go**：go-redis 的 `ClusterClient` 會快取 slot → 節點表，收到 `MOVED` 就刷新，正是「聰明客戶端 + 轉發」的組合。
- **Docker / 雲端**：Azure Cosmos DB 建容器時強制你選 **partition key**，選錯（例如用 `createdDate`）就會出現熱點分區和 429 錯誤；DynamoDB 也一樣，partition key 是最重要的設計決定。Kafka topic 的 partition 數決定 consumer 的最大平行度，事後增加 partition 會改變 key 到 partition 的對應，破壞同 key 的順序性。
- **PostgreSQL 單機分區**：`PARTITION BY RANGE (created_at)` 按月切，刪舊資料只要 `DROP` 一個子表，比 `DELETE` 幾千萬列快得多；查詢帶日期條件會自動 partition pruning。

## 9. 分片的代價

分片不是免費的，盡量晚一點做：

- **跨分片 JOIN** 很貴或不支援（第 33 堂的 join 演算法要跨網路做）。
- **跨分片交易**需要分散式交易協定（下一堂的 2PC），慢又複雜。
- **全域唯一 ID** 不能再用單一自增序列，改用 UUID、Snowflake ID 或每分片不同的序列區段。
- **營運複雜度**：備份、schema 變更、監控都乘以 N。

先垂直擴充、讀寫分離、快取、單機分區，真的撐不住再分片。

## 10. 一句話總結

**分片就是決定「每個 key 歸哪台機器」：按範圍切利於範圍查詢但怕順序寫入熱點，按雜湊切分佈平均但失去範圍查詢；用固定大量分區或一致性雜湊避免擴容時大搬家，而「分片地圖」由誰維護，又把我們帶回共識問題。**

## 11. 小測驗

1. 你在 Azure Cosmos DB 存 IoT 感測器讀數，partition key 設為 `date`（例如 `2026-11-30`）。上線後發現大量 429（Request rate too large），但整體使用的 RU 遠低於配額。為什麼？你會改用什麼 partition key？
2. 一個 Redis 快取叢集原本 4 台，客戶端用 `hash(key) % 4` 選機器。加到 5 台後，資料庫的負載瞬間暴增好幾倍。為什麼？Redis Cluster 是用什麼設計避免這個問題的？
3. 電商系統按 `user_id` 雜湊分片存訂單。現在營運要一個「依商品 ID 查所有訂單」的功能。你有哪兩種索引做法？各自對寫入和讀取有什麼影響？

<details><summary>參考答案</summary>

1. **原因**：同一天的所有寫入都落在同一個邏輯分區（今天的 `date`），全部流量打到一個實體分區；Cosmos DB 的 RU 是平均分配到各實體分區的，單一分區的上限遠小於總配額，所以總用量不高卻一直 429。這是典型的「順序寫入熱點」。**改法**：用分佈較均勻且查詢常用的 key，例如 `sensorId`；若單一感測器量仍太大，用合成 key 如 `sensorId + 日期`（或 `sensorId-yyyyMM`），兼顧分散與常見查詢（「某感測器某段時間的讀數」）。也可以考慮 Cosmos DB 的階層式 partition key。
2. **原因**：`hash % N` 從 4 變 5，約 80% 的 key 對應到不同機器，等於快取幾乎全部失效，所有請求 cache miss 打到資料庫（cache stampede）。**Redis Cluster 的設計**：固定 16,384 個 hash slot，`slot = CRC16(key) % 16384` 永遠不變；機器只是持有一批 slot。加機器時只把部分 slot 搬到新機器（約 1/5），其他 key 位置不動；客戶端收到 `MOVED`/`ASK` 就更新 slot 地圖。（一致性雜湊也能達到類似效果。）
3. **做法一：本地次要索引**：每個分片在自己的訂單上建 `product_id` 索引。寫入只改一個分片，便宜；但查詢要對**所有**分片 scatter-gather，延遲受最慢的分片拖累，分片越多越貴。**做法二：全域次要索引**：另建一份按 `product_id` 分片的索引（或一張 `product_id → order` 的表）。查詢只要問一個分片，很快；但每筆下單除了寫訂單分片，還要寫另一個分片的索引，若要強一致就需要分散式交易（下一堂 2PC），通常改成非同步更新（例如 CDC / 訊息佇列），代價是索引短暫落後、查詢可能暫時看不到最新訂單。

</details>
