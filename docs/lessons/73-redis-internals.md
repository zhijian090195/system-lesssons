# 第 73 堂：Redis 內部實作

> 位置：**進階主題第三組的第一堂**。Redis 是把前面好幾堂放進同一個程式的好例子：第 7 堂（epoll 事件迴圈）、第 5 堂（fork 和 copy-on-write）、第 6 堂（page cache 與 fsync）、第 26 堂（WAL 的想法）、第 34 堂（主從複寫）、第 62 堂（分散式快取與分片）。這堂回答一個問題：**一個只用一條執行緒執行命令的程式，為什麼每秒能處理十幾萬個請求？它的資料又怎麼做到斷電後不全丟？**

## 0. 先公布第 72 堂測驗答案（完整版在第 72 堂頁面的「參考答案」）

1. **(a)** 表會變成約 **400 MB**。UPDATE 不是原地修改，每一列都寫一個新版本，舊版本標上 xmax。**(b)** 一般的 VACUUM 只把空間標成「可重用」，檔案通常不會變小。要縮小可以用 **VACUUM FULL**（會鎖整張表，還要多一份磁碟空間）或 **pg_repack**（可以線上做，但要裝擴充）。最好一開始就**分批更新、每批 commit**。
2. **(a)** 長交易的 snapshot 決定了整個資料庫的清理界線。比它新的死版本，不管在哪張表，VACUUM 都不能清。**(b)** 查 `pg_stat_activity`，找 `idle in transaction`、`xact_start` 很早、`backend_xmin` 很舊的連線。**(c)** 不要在交易裡呼叫外部 API。改成「短交易改狀態 → 呼叫 API → 另一個短交易寫結果」，並設 `idle_in_transaction_session_timeout` 和告警。
3. 索引裡沒有可見性資訊，要查 **visibility map**。沒被標成「全部可見」的頁只能回表檢查，這就是 Heap Fetches。先跑 `VACUUM`，再讓 autovacuum 對這張表跑得更勤，也檢查有沒有長交易擋住 VACUUM。

## 1. Redis 是什麼：一個在記憶體裡的資料結構伺服器

很多人把 Redis 當成「很快的 key-value 快取」。更準確的說法是：**Redis 是一個透過網路提供資料結構的伺服器**。它的 value 不只是字串，還有 list、hash、set、sorted set（zset）、stream 等，而且每種結構都有原子操作，例如 `INCR`、`LPUSH`、`ZADD`、`HINCRBY`。

這和你在 Go 裡用 `map[string]any` 加上 `sync.Mutex` 很像，差別在三點：

1. 它是**另一個行程**，多個服務（Go API、C# worker）可以共用；
2. 它**不用鎖**，因為命令只由一條執行緒依序執行；
3. 它可以**落地到磁碟**（RDB、AOF），重啟後資料還在。

## 2. 單執行緒為什麼還這麼快

### 2.1 事件迴圈

Redis 的主執行緒跑一個事件迴圈（原始碼裡叫 `ae`，底層在 Linux 用 epoll，macOS 用 kqueue）。這就是第 7 堂講的 I/O 多工：

~~~mermaid
flowchart TD
  W[epoll_wait 等事件] --> R[可讀的 socket：讀進查詢緩衝區]
  R --> P[解析 RESP 協定，切出一個完整命令]
  P --> E[執行命令：改記憶體裡的資料結構]
  E --> B[回覆寫入輸出緩衝區]
  B --> T[時間事件 serverCron：過期清理、rehash、統計]
  T --> W
~~~

一個命令通常只是「在 hash table 找到 key、改幾個指標」，花的時間是**微秒以下**。真正花時間的是網路和系統呼叫（read、write）。所以單執行緒的 CPU 通常不是瓶頸，網路才是。

### 2.2 不用鎖的好處

因為同一時間只有一個命令在執行：

- `INCR counter` 天生原子，不需要 CAS 或 mutex（對照第 8、11 堂）；
- 沒有鎖競爭、沒有 context switch、沒有 false sharing（第 10 堂）的煩惱；
- `MULTI/EXEC` 交易和 Lua 腳本也很簡單：整段一次跑完，中間不會插進別的命令。

### 2.3 代價：一個慢命令會卡住所有人

單執行緒的另一面是：**任何一個慢命令都會讓所有客戶端一起等**。常見的地雷：

| 地雷 | 為什麼慢 | 改法 |
|---|---|---|
| `KEYS *` | 掃整個 keyspace，O(N) | 用 `SCAN` 分批游標掃 |
| `DEL` 一個有幾百萬欄位的 hash | 釋放記憶體是 O(N) | 用 `UNLINK`，交給背景執行緒釋放 |
| `HGETALL`、`SMEMBERS` 大 key | 一次回傳幾十 MB | `HSCAN`/`SSCAN`，或拆成小 key |
| 很長的 Lua 腳本 | 腳本執行期間整台 Redis 停住 | 腳本只做短小的原子操作 |

用 `SLOWLOG GET` 可以看最近的慢命令，`redis-cli --bigkeys` 可以找大 key。

### 2.4 「單執行緒」其實不完全是單執行緒

- **背景執行緒（bio）**：關檔、fsync AOF、`UNLINK` 的釋放記憶體，都丟給背景執行緒做。
- **I/O threads（Redis 6 起）**：可以設 `io-threads`，讓多條執行緒幫忙讀寫 socket、解析協定。但**命令的執行仍然只在主執行緒**，所以原子性的保證不變。
- **fork 出來的子行程**：做 RDB 快照和 AOF 重寫（第 5 節）。

## 3. 資料結構：同一個型別，背後有兩種編碼

Redis 很在意記憶體。同一個「hash」型別，小的時候和大的時候用不同的內部編碼。用 `OBJECT ENCODING key` 可以看到。

| 型別 | 小的時候 | 變大後 | 切換門檻（預設，Redis 7） |
|---|---|---|---|
| String | `int`（整數直接存）、`embstr`（≤44 bytes，和物件頭一起配置） | `raw`（SDS 另外配置） | 44 bytes |
| List | `listpack` | `quicklist`（很多個 listpack 串成雙向鏈結串列） | 依 `list-max-listpack-size` |
| Hash | `listpack`（緊密陣列） | `hashtable` | 128 個欄位或單一值 > 64 bytes |
| Set | `intset`（全是整數）或 `listpack` | `hashtable` | intset 512 個；listpack 128 個 |
| Sorted set | `listpack` | `skiplist` + `hashtable` | 128 個成員或成員 > 64 bytes |

（舊版本用的是 ziplist，Redis 7 起換成 listpack，概念一樣。）

### 3.1 SDS：Redis 自己的字串

C 的字串以 `\0` 結尾，要算長度得從頭數到尾（O(N)），而且不能存二進位資料。Redis 自己做了 **SDS（Simple Dynamic String）**：前面一個小標頭記 `len`（已用長度）和 `alloc`（已配置容量），後面才是內容。這和 Go 的 slice（ptr、len、cap）、C# 的 `StringBuilder` 是同一個想法：

- 取長度 O(1)；
- 可以存任意 bytes（圖片、protobuf 都行）；
- 追加時預留空間，減少重新配置。

### 3.2 listpack：小資料用一塊連續記憶體

小 hash 如果用真正的 hash table，每個欄位都要一個 entry 物件、指標、桶陣列，額外開銷可能比資料本身還大。listpack 就是把所有欄位和值**緊密排在一塊連續記憶體裡**，查詢時線性掃。128 個以內線性掃很快，而且連續記憶體對 CPU cache 很友善（第 10 堂）。

**實務意義**：存使用者資料時，用「一個 user 一個小 hash」（`HSET user:1001 name ... email ...`）通常比「每個欄位一個 string key」省很多記憶體。

### 3.3 Sorted set：skiplist + hash table

排行榜（`ZADD leaderboard 980 alice`）需要兩種操作：

- 依分數排序、取區間（`ZRANGE`）→ 用 **skiplist**；
- 用成員名直接找分數（`ZSCORE`）→ 用 **hash table**。

所以大的 zset 同時維護兩個結構，用空間換時間。Skiplist 是多層的有序鏈結串列，每往上一層大約跳過一半的節點，平均 O(log N)。它的效果和第 24 堂的 B+Tree 類似，但實作簡單很多，也比較容易支援區間查詢。

~~~mermaid
flowchart LR
  subgraph L3[第 3 層]
    a3[alice 520] --> d3[dave 980]
  end
  subgraph L2[第 2 層]
    a2[alice 520] --> c2[carol 760] --> d2[dave 980]
  end
  subgraph L1[第 1 層：全部成員]
    a1[alice 520] --> b1[bob 610] --> c1[carol 760] --> d1[dave 980] --> e1[eve 1200]
  end
~~~

### 3.4 Hash table 的漸進式 rehash

Redis 的 keyspace 本身就是一個大 hash table。當元素變多要擴容時，如果一次把幾千萬個 key 搬到新表，主執行緒會卡住好幾秒。Redis 的做法是**同時保留新舊兩張表**，之後每次對這個 dict 做操作時順便搬幾個桶，背景的 serverCron 也會花一點時間搬。搬完前，查詢會兩張表都找。

這是「把一次大停頓拆成很多次小工作」的思路，和 Go GC 的增量標記、第 25 堂 LSM-Tree 的 compaction 節流是同一類設計。

## 4. 過期與淘汰：記憶體有限

### 4.1 過期（TTL）怎麼刪

`SET session:abc ... EX 3600` 設了一小時過期。Redis 不會為每個 key 設計時器，而是兩種方式一起用：

1. **惰性刪除**：有人讀到這個 key 時檢查，過期就刪掉、回傳不存在；
2. **定期抽樣**：serverCron 每次從「有設過期時間的 key」裡隨機抽 20 個，刪掉過期的；如果過期比例超過 25%，就再抽一輪（有時間上限，不會一直卡住）。

所以過期的 key **不一定會馬上釋放記憶體**，但一定不會被讀到。

### 4.2 記憶體滿了怎麼辦：maxmemory-policy

設了 `maxmemory` 後，寫入超過上限時依策略處理：

- `noeviction`（預設）：寫入直接回錯誤。適合 Redis 當**主要資料存放**、不能丟資料的情境。
- `allkeys-lru` / `allkeys-lfu`：從所有 key 中淘汰最近最少用 / 最不常用的。適合**純快取**。
- `volatile-lru` / `volatile-ttl`：只淘汰有設過期時間的 key。

Redis 的 LRU 是**近似的**：不維護一條完整的 LRU 鏈結串列（太耗記憶體），而是每次抽樣幾個 key（`maxmemory-samples`，預設 5），淘汰其中最久沒用的，再配合一個候選池提高準確度。這是「用一點準確度換大量記憶體」的典型取捨。

## 5. 持久化：RDB 和 AOF

### 5.1 RDB：fork 一個子行程拍快照

`BGSAVE`（或依 `save` 規則自動觸發）時，Redis 呼叫 **fork()**。子行程拿到和父行程一模一樣的記憶體視圖，慢慢把所有資料寫成一個緊湊的 `dump.rdb` 檔；父行程繼續服務請求。

這靠的就是第 5 堂的 **copy-on-write**：fork 時並不真的複製記憶體，只複製頁表；之後父行程改到哪一頁，核心才複製那一頁。

~~~mermaid
sequenceDiagram
  participant P as 父行程（服務請求）
  participant K as 核心
  participant C as 子行程（寫 RDB）
  P->>K: fork()
  K-->>C: 共用同一批實體頁（只複製頁表）
  C->>C: 走訪所有 key，寫入 temp.rdb
  P->>K: SET 改到第 X 頁
  K->>K: page fault，複製第 X 頁給父行程
  C->>C: 寫完後 rename 成 dump.rdb
  C-->>P: 結束，回報成功
~~~

**實務上的坑**：

- **fork 本身會卡**：記憶體 25 GB 的 Redis，光複製頁表就可能讓主執行緒停住幾十到幾百毫秒。用 `INFO stats` 的 `latest_fork_usec` 可以看。
- **寫入量大時記憶體可能接近兩倍**：快照期間被改到的頁都會被複製。所以機器記憶體不能剛好等於 maxmemory，要留餘裕。
- 官方建議**關閉 Transparent Huge Pages**：頁變成 2 MB，改一個 byte 就要複製 2 MB，COW 成本暴增。
- RDB 是某個時間點的快照，**兩次快照之間的寫入，當機就會丟**。

### 5.2 AOF：把每個寫命令記下來

AOF（Append Only File）把每個寫命令依序追加到檔案，重啟時重放一遍。想法和第 26 堂的 WAL 很像，但有一個重要差別：**PostgreSQL 是先寫 WAL 再回覆成功，Redis 是先執行命令、改好記憶體，再寫 AOF**（寫進 page cache，什麼時候 fsync 看設定）。

`appendfsync` 決定 fsync 的頻率（對照第 6 堂的 page cache）：

| 設定 | 意思 | 當機時可能丟多少 |
|---|---|---|
| `always` | 每次寫都 fsync | 幾乎不丟，但很慢 |
| `everysec`（預設） | 背景執行緒每秒 fsync 一次 | 大約 1 秒（最壞約 2 秒） |
| `no` | 交給作業系統決定 | 可能幾十秒 |

AOF 會一直長大（同一個 counter `INCR` 一百萬次就是一百萬行）。所以 Redis 會做 **AOF 重寫**：同樣 fork 一個子行程，依目前記憶體狀態產生最精簡的命令集（一行 `SET counter 1000000`）。Redis 7 起改成 **multi-part AOF**：一個 base 檔（預設用 RDB 格式，載入快）加上幾個增量檔，由一個 manifest 檔管理。

**常見組合**：當快取用時可以只開 RDB 或都不開；當資料存放用時開 AOF `everysec` 加 RDB 備份。就算這樣，**Redis 也不是 PostgreSQL**：它保證的是「最多丟一秒左右」，不是每筆交易都安全落地。帳務資料應該放在關聯式資料庫，Redis 放可以重建的東西。

## 6. 複寫與叢集（快速帶過）

- **主從複寫是非同步的**（第 34 堂）：master 執行完命令就回覆客戶端，之後才把命令串流給 replica。replica 斷線重連時，如果落後的部分還在 master 的 **replication backlog**（一個環形緩衝區）裡，就只補差額（PSYNC）；不在的話就重新做一次完整的 RDB 同步。所以 master 掛掉、failover 後，**最後幾毫秒到幾秒的寫入可能遺失**。
- **Sentinel**：監控 master，掛掉時投票選一台 replica 升級。
- **Redis Cluster**：把 key 空間分成 **16384 個 hash slot**，`CRC16(key) mod 16384` 決定在哪個 slot，每個節點負責一部分 slot。這不是第 62 堂的一致性雜湊環，而是「固定數量的 slot + 搬 slot」，概念上接近 Kafka 的固定 partition 數。跨 slot 的多 key 命令不能用，要用 **hash tag** 讓相關的 key 落在同一個 slot，例如 `cart:{user1001}` 和 `order:{user1001}` 只拿大括號內的字串算雜湊。

## 7. 連結到你的實務

- **Go（go-redis）**：預設是連線池，每個命令從池裡拿一條連線。大量小命令時用 **Pipeline**，把 100 個命令一次送出、一次收回，省掉 99 次網路來回。對單執行緒的 Redis 來說，減少的系統呼叫也是一大好處。
- **C#（StackExchange.Redis）**：設計上是**一條連線多工**（ConnectionMultiplexer），所有執行緒的命令排進同一條 TCP 連線，自動就有 pipelining 的效果。所以 `ConnectionMultiplexer` 要做成 singleton，不要每個請求 new 一個。要注意的是：一個大 key 的回應很慢時，排在後面的所有命令都會一起變慢（head-of-line blocking，第 17 堂）。
- **分散式鎖**：`SET lock:order:1001 <隨機token> NX PX 30000`，釋放時用 Lua 腳本先比對 token 再刪，避免刪到別人的鎖。但因為複寫是非同步的，failover 時鎖可能遺失。所以要正確性的地方（扣庫存、扣款），鎖只當作「減少衝突」的優化，真正的保護要靠資料庫的約束或版本號（fencing token，第 44 堂）。
- **Docker / 雲端**：容器裡跑 Redis 要設 `maxmemory`，並且比容器的記憶體上限小很多，留空間給 fork 時的 COW。不然 BGSAVE 一跑就可能被 cgroup OOM kill（第 12 堂）。ElastiCache、Memorystore 這類代管服務會幫你處理 failover，但 big key、慢命令、淘汰策略還是你的責任。
- **授權變化**：Redis 在 2024 年改了授權，Linux Foundation 因此分出開源分支 **Valkey**，AWS、Google Cloud 的代管服務也開始提供 Valkey。兩者的內部機制基本相同，這堂講的概念都適用。

## 8. 一句話總結

- **單執行緒執行命令 + epoll 事件迴圈**：不用鎖、命令天生原子；代價是任何慢命令都會卡住所有人。
- **同一個型別有兩種編碼**：小的時候用 listpack/intset 省記憶體，變大後換成 hash table/skiplist。
- **漸進式 rehash、近似 LRU、抽樣過期**：都是把一次大停頓拆成小工作，或用一點準確度換效率。
- **RDB = fork + copy-on-write 快照；AOF = 執行後追加命令 + fsync 策略**，everysec 最多約丟一秒。
- **複寫是非同步的**，failover 可能丟寫入；Cluster 用 16384 個 slot 分片。

## 小測驗

1. 你的 Go 服務用 Redis 存購物車，每個使用者一個 hash。某天監控顯示 Redis 每隔幾分鐘延遲飆到 300 ms，持續一下就恢復；`SLOWLOG` 裡沒有慢命令。Redis 有 30 GB 資料，開了 RDB 自動快照。(a) 最可能的原因是什麼？怎麼確認？(b) 列出兩個改善方法。

2. 一個 C# 後台工作每晚清理過期活動：`DEL campaign:2025:participants`（一個有 800 萬成員的 set）。每次執行時，整個系統的 API 都會逾時幾秒。(a) 為什麼一個 DEL 會影響所有 API？(b) 怎麼改？

3. 你要做一個「每個使用者每分鐘最多 100 次請求」的限流。同事寫法是：先 `GET count`，在 Go 程式裡判斷 < 100 就 `SET count count+1`。(a) 這樣在多台 API 伺服器下有什麼問題？(b) 用 Redis 的特性怎麼改才正確？

<details><summary>參考答案</summary>

1. **(a)** 最可能是 **RDB 快照的 fork**。30 GB 的行程 fork 時要複製頁表，主執行緒會停住幾十到幾百毫秒。之後快照期間被寫到的頁觸發 copy-on-write page fault，也會讓延遲變高。SLOWLOG 只記錄命令本身的執行時間，所以看不到 fork 的停頓。確認方法：看 `INFO stats` 的 `latest_fork_usec` 和 `INFO persistence` 的 `rdb_last_bgsave_time_sec`，對照延遲飆高的時間點是否和 BGSAVE 一致；也可以用 `LATENCY LATEST`（要先設 `latency-monitor-threshold`）看到 fork 事件。**(b)** 任選兩個：關閉 Transparent Huge Pages；降低快照頻率，或只在 replica 上做 RDB/AOF、master 不做持久化（要確保 master 重啟時不會用空資料覆蓋 replica）；把資料分片到多個較小的 Redis（例如 Cluster），每個行程的 fork 成本就小；確認機器記憶體有餘裕，避免 COW 時用到 swap。

2. **(a)** Redis 只用一條主執行緒執行命令。`DEL` 一個 800 萬成員的 set，要逐一釋放每個成員的記憶體，是 O(N)，可能要好幾秒。這段時間所有客戶端的命令都在排隊，所以全部 API 一起逾時。**(b)** 改用 **`UNLINK`**：主執行緒只把 key 從 keyspace 拿掉（O(1)），真正的記憶體釋放交給背景執行緒。也可以設 `lazyfree-lazy-user-del yes` 讓 DEL 的行為和 UNLINK 一樣。另一個做法是用 `SSCAN` + `SREM` 分批刪。長期來看，避免這種 big key：依日期或 hash 拆成多個小 set，並直接設 TTL 讓它自動過期（過期刪除也可以設成 lazyfree）。

3. **(a)** 「讀 → 在程式裡判斷 → 寫」是三個步驟，不是原子操作。兩台伺服器可能同時讀到 99，都判斷可以，都寫入 100，實際放行了 101 次以上（race condition，第 8 堂）。而且 `SET` 會覆蓋別人的更新。**(b)** 用 Redis 的原子命令：key 加上分鐘，例如 `rate:user1001:202612112105`，用 `INCR` 直接加一並拿回新值，第一次（回傳 1）時設 `EXPIRE` 60 秒，回傳值 > 100 就拒絕。INCR 和 EXPIRE 最好放在同一個 `MULTI/EXEC` 或 Lua 腳本裡，避免 INCR 成功但 EXPIRE 沒設到、key 永不過期。因為 Redis 單執行緒執行命令，INCR 一定是原子的，不需要任何鎖。想要更平滑的限流，可以用 sorted set 做滑動視窗，或在 Lua 裡實作 token bucket（第 77 堂會細講）。

</details>
