# 第 63 堂：Spanner 與 TrueTime

> 位置：**進階主題第三堂**，橫跨「資料庫」與「共識」兩層。第 36 堂講 2PC、第 37 堂講「分散式系統裡沒有可靠的時鐘」、第 41～43 堂講 Paxos/Raft、第 31 堂講 MVCC、第 47 堂講線性一致性。Google Spanner 把這些全部組合起來，再加上一個大膽的點子：**承認時鐘有誤差，但把誤差量出來，然後等它過去。**

## 0. 先公布第 62 堂測驗答案

1. **(a)** 一個 key 要留在原地，必須 `hash % 4 == hash % 5`，只有 hash 除以 20 的餘數是 0～3 時成立，也就是只有 **20%** 留下，**約 80% 的 key 換了機器**。換了機器的 key 在新位置都查不到（cache miss），應用程式只好全部回頭查資料庫。原本快取擋掉大部分讀取，現在大部分讀取一起湧向資料庫，又剛好是流量最大的一天，資料庫就被壓垮了。**(b)** 約 **1/5 = 20%** 的 key 會搬家，而且只有「現在歸新機器管」的那些 key 會搬。因為有虛擬節點，新機器的 vnode 散落在環上各處，這 20% 是**平均從原本 4 台各拿一點**，每台大約讓出自己 1/5 的 key，其他 80% 的 key 完全不動。

2. **(a)** 機器在環上的位置是雜湊算出來的，等於隨機。只放 3 個點，點和點之間的距離很可能差很多。某台機器逆時針前方剛好有一大段空白，那一大段的 key 全部歸它，所以它可能管到 60% 的環。**(b)** 它負責的 key 會**全部**交給環上順時針的下一台機器。那台機器突然要承擔大約 60% 加上自己原本的量，可能也被壓垮，接著再倒給下一台，形成**連鎖故障**。同時這些 key 在新機器上都是 cache miss，資料庫也會受到衝擊。**(c)** 加上**虛擬節點**，每台機器放 100～200 個點（例如 `cache-a#0`～`cache-a#159`），分配會接近均勻，一台掛掉時它的負載也會分散到所有剩下的機器。記憶體兩倍的機器就放**兩倍數量的 vnode**（例如 320 個），它就會管到約兩倍的 key。

3. **(a)** ① 是**快取擊穿**（cache breakdown，也叫 cache stampede）：熱門 key 一過期，同一瞬間大量請求都 miss，一起去查 DB。解法任選兩種：用 Go 的 **singleflight**，同一個 key 同時只放一個 goroutine 查 DB；用 Redis **分散式鎖**（`SET lock:product:123 1 NX PX 3000`），只有搶到鎖的請求去查 DB，其他人短暫等待或先回舊值；**提前刷新**，在過期前由背景更新；TTL 加 **jitter**，避免很多 key 同時過期。**(b)** 一致性雜湊和 slot 分散的是 **key**，不是**請求**。`product:123` 只有一個 key，永遠對應同一個 slot、同一台機器，所有讀取都打到那一台，加再多機器也沒用，這叫**熱點 key**。解法任選兩種：在應用程式記憶體加 **本機 L1 快取**，保留 1～5 秒，大部分讀取不必出行程；把熱 key **複製成多份**（`product:123#0`～`product:123#7`），讀取時隨機挑一份，分散到不同分片；把讀取導向該分片的**唯讀副本**。

## 1. 問題：全球分散的資料庫，要怎麼知道「誰先誰後」？

第 37 堂說過：每台機器的時鐘都會漂移，NTP 校正後仍可能差好幾毫秒，甚至幾百毫秒。第 39 堂的 Lamport clock 能排出**因果順序**，但它不知道「真實世界」的先後。

為什麼真實先後很重要？看這個例子：

1. 你在吉隆坡把 100 元從帳戶 A 轉到帳戶 B（交易 T1），App 顯示「成功」。
2. 你打電話叫在美國的朋友去查帳戶 B（交易 T2，在 T1 **完成之後**才開始）。
3. 朋友看到的 B 卻還是舊餘額。

如果 T1 和 T2 在不同機器上，用各自的本機時鐘當時間戳，T2 的時鐘慢了一點，就可能拿到**比 T1 還小**的時間戳。資料庫以為 T2 在 T1 之前，於是給朋友看了舊快照。

資料庫保證「如果 T1 在真實時間上先完成，T2 才開始，那 T2 的時間戳一定比 T1 大」，這叫做**外部一致性（external consistency）**。它其實就是第 47 堂的**線性一致性**套用在交易上（嚴格可序列化，strict serializability）。

要做到這件事，傳統做法是**所有交易都去同一個地方領號碼**（中央時間戳服務，例如 TiDB 的 PD/TSO）。但如果資料分散在美國、歐洲、亞洲，每筆交易都要跨洋去領號碼，延遲就很高。

Spanner 的答案是 **TrueTime**。

## 2. TrueTime：回傳「區間」的時鐘

一般的時鐘 API 回傳一個點：

~~~
now() → 12:00:00.000
~~~

TrueTime 回傳一個**區間**，並保證真實時間**一定**落在裡面：

~~~
TT.now()    → [earliest, latest]，例如 [12:00:00.000, 12:00:00.008]
TT.after(t) → 真實時間一定已經超過 t 了嗎？
TT.before(t)→ 真實時間一定還沒到 t 嗎？
~~~

區間的一半寬度叫 **ε（epsilon，誤差上限）**。論文（2012 年）裡 ε 通常在 **1～7ms** 之間，平均約 4ms。

它怎麼知道自己的誤差？

- 每個資料中心有幾台 **time master**：大部分接 **GPS 天線**，少數裝**原子鐘**。兩種來源故障方式不同（GPS 怕天線、訊號干擾；原子鐘怕慢慢漂移），互相備援。
- 每台伺服器跑一個 daemon，約每 **30 秒**向多台 time master 對時，並剔除說謊的 master（類似第 45 堂「容忍少數壞節點」的想法）。
- 兩次對時之間，本機時鐘會漂移。Google 保守假設漂移率最多 **200 微秒/秒**，所以 30 秒後誤差最多多出約 6ms。這就是為什麼 ε 會呈現**鋸齒狀**：剛對完時最小，然後慢慢變大，再對時又掉下來。

重點：**一般 NTP 也有誤差，但它不告訴你誤差多大。TrueTime 的貢獻是把誤差變成一個有保證的數字。**

## 3. 核心機制：Commit Wait

有了區間，Spanner 怎麼保證外部一致性？規則只有兩條：

1. 提交時，選時間戳 `s = TT.now().latest`（取區間的上界）。
2. **Commit wait**：持續等，直到 `TT.after(s)` 為真，也就是 `TT.now().earliest > s`，才放掉鎖、回覆客戶端「成功」。

~~~mermaid
sequenceDiagram
    participant C as 客戶端
    participant L as Paxos Leader
    participant R as 其他副本
    C->>L: COMMIT T1
    Note over L: 取 s = TT.now().latest
    L->>R: Paxos 複寫（帶時間戳 s）
    Note over L: commit wait：<br/>等到 TT.now().earliest > s
    R-->>L: 多數派已寫入
    L-->>C: 成功（此時真實時間 > s）
    Note over C: 之後才開始的 T2<br/>不論在哪台機器<br/>拿到的時間戳都 > s
~~~

為什麼這樣就對了？

- 客戶端收到「成功」時，真實時間**一定**已經超過 s。
- 之後才開始的 T2，不管在地球哪一端，它取的時間戳是自己那台的 `TT.now().latest`，**一定 ≥ 真實時間 > s**。
- 所以 T2 的時間戳一定比 T1 大，真實先後被保住了。

**要等多久？** 平均約 **2ε**（s 是現在 + ε，要等到現在 − ε 超過 s）。ε = 4ms 時大約 8ms。

而且這段等待可以和 **Paxos 複寫重疊**：資料本來就要送到多數副本，跨區複寫通常要好幾毫秒，commit wait 在這段時間裡同步進行，實際多出來的延遲常常很小。

這就是 Spanner 的哲學：**用一點點固定延遲，換到不用中央授時的全球一致性。** 所以 Google 花大錢在資料中心裝 GPS 和原子鐘，目的是把 ε 壓小，因為 ε 越小，每筆寫入等得越少。

## 4. Spanner 的整體架構

把前面學過的零件組起來：

~~~mermaid
flowchart TB
    subgraph Zone_US["美國區域"]
        L1["Split A 的 Leader"]
        L2["Split B 的副本"]
    end
    subgraph Zone_EU["歐洲區域"]
        F1["Split A 的副本"]
        L3["Split B 的 Leader"]
    end
    subgraph Zone_ASIA["亞洲區域"]
        F2["Split A 的副本"]
        F3["Split B 的副本"]
    end
    L1 <-->|Paxos 群組 A| F1
    L1 <-->|Paxos 群組 A| F2
    L3 <-->|Paxos 群組 B| L2
    L3 <-->|Paxos 群組 B| F3
~~~

- **Split（分片）**：表依主鍵範圍切成很多段（第 35 堂的 range partitioning），每段叫 split。
- **每個 split 是一個 Paxos 群組**（第 41 堂）：通常 3 或 5 個副本分散在不同區域，有一個 leader。leader 持有**租約（lease）**，預設約 10 秒，租約期間只有它能處理寫入。
- **同一個 split 內的交易**：leader 用 **2PL 鎖**（第 30 堂）+ Paxos 複寫就搞定。
- **跨 split 的交易**：用 **2PC**（第 36 堂）。其中一個 Paxos 群組當協調者，其他當參與者。第 36 堂說 2PC 最怕「協調者掛了，參與者卡住」；Spanner 的協調者和參與者**本身都是 Paxos 群組**，一台機器掛掉，同群組的另一台會接手，所以 2PC 不會永遠卡住。
- 底層儲存：每筆資料都存多個版本（MVCC，第 31 堂），版本號就是 TrueTime 時間戳。

### 4.1 三種交易

| 種類 | 怎麼做 | 拿鎖嗎 | 可以在哪讀 |
|---|---|---|---|
| 讀寫交易 | 2PL + Paxos（跨 split 加 2PC）+ commit wait | 要 | 只能 leader |
| 唯讀交易（強一致） | 挑時間戳 `TT.now().latest`，讀那個時間點的快照 | 不要 | 任何夠新的副本 |
| 過期讀取（stale read） | 讀「15 秒前」之類的快照 | 不要 | 就近副本，幾乎都能馬上回 |

唯讀交易為什麼不用鎖？因為它讀的是**某個時間點的 MVCC 快照**，那個時間點之前的資料都已經定了，不會再變。

副本怎麼知道自己「夠新」？每個副本維護一個 **safe time**：「到這個時間點為止，我已經看過所有已提交的寫入」。讀取時間戳 ≤ safe time，就可以直接回答。

### 4.2 小例子：時間戳怎麼排

ε 固定 4ms，看兩筆交易：

~~~
T1 在美國 leader 提交：
  真實時間 100ms，TT.now() = [96, 104] → s1 = 104
  commit wait：等到 earliest > 104，也就是真實時間 > 108 才回覆
  客戶端在真實時間 108ms 收到成功

T2 在亞洲某台機器開始（真實時間 110ms，在 T1 完成之後）：
  TT.now() = [106, 114] → s2 = 114 > 104 ✓
~~~

就算亞洲那台的時鐘偏慢，只要誤差在 ε 之內，區間上界仍然 ≥ 真實時間，s2 一定大於 s1。

## 5. 不是每家都有原子鐘：其他資料庫怎麼做

| 系統 | 時間戳來源 | 怎麼保證順序 | 代價 |
|---|---|---|---|
| **Spanner** | TrueTime（GPS + 原子鐘），ε 約數毫秒 | commit wait | 每筆寫入多等約 2ε |
| **CockroachDB** | HLC（混合邏輯時鐘）+ NTP，max offset 預設 500ms | 讀取遇到不確定區間就 **read restart** | 衝突多時重試多 |
| **YugabyteDB** | HLC | 類似 CockroachDB | 類似 |
| **TiDB** | 中央 TSO（PD 發號） | 所有交易向 PD 領時間戳 | 每筆交易多一次往返，PD 是熱點 |

**HLC（Hybrid Logical Clock）** = 第 37 堂的實體時鐘 + 第 39 堂的 Lamport clock：時間戳由「實體時間」加「邏輯計數器」組成。收到別人的訊息時，若對方的時間比自己大，就把自己推到對方之後。這保證**因果順序**，又盡量接近真實時間。

CockroachDB 沒有 TrueTime 那麼小的誤差，如果也做 commit wait，每筆寫入要等將近一秒，不可行。所以它反過來處理：讀取時如果看到某筆資料的時間戳落在「我的時間戳」到「我的時間戳 + max offset」之間，它不確定那筆寫入到底在不在我之前，就把自己的讀取時間戳往後推、重新讀。節點若偵測到自己的時鐘偏離其他節點太多，會**自己停掉**，避免破壞正確性。

雲端也開始提供「有誤差上限的時鐘」：例如 AWS 的 Time Sync Service 搭配開源工具 **ClockBound**，可以讀到「現在時間 ± 誤差」，概念和 TrueTime 很像。

## 6. 連到你熟悉的實務

### 6.1 Go：Cloud Spanner 用戶端

~~~go
import "cloud.google.com/go/spanner"

// 讀寫交易：函式可能因為衝突被自動重跑，所以裡面不要做有副作用的事（例如寄信）
_, err := client.ReadWriteTransaction(ctx, func(ctx context.Context, txn *spanner.ReadWriteTransaction) error {
	row, err := txn.ReadRow(ctx, "Accounts", spanner.Key{"A"}, []string{"Balance"})
	if err != nil {
		return err
	}
	var bal int64
	if err := row.Column(0, &bal); err != nil {
		return err
	}
	return txn.BufferWrite([]*spanner.Mutation{
		spanner.Update("Accounts", []string{"Id", "Balance"}, []any{"A", bal - 100}),
	})
})

// 過期讀取：允許讀 15 秒前的資料，就近副本就能回答
ro := client.Single().WithTimestampBound(spanner.ExactStaleness(15 * time.Second))
iter := ro.Query(ctx, spanner.Statement{SQL: "SELECT Name, Price FROM Products"})
defer iter.Stop()
~~~

注意第一段的註解：Spanner 用戶端在交易被中止（abort）時會**自動重跑整個函式**。這和第 60 堂說的一樣：交易內只做資料庫操作，外部 API 呼叫放到交易外，並用冪等鍵保護。

### 6.2 C#

.NET 用 `Google.Cloud.Spanner.Data`，介面是熟悉的 ADO.NET：`SpannerConnection`、`SpannerCommand`。交易用 `connection.RunWithRetriableTransactionAsync(...)`，同樣會自動重試，所以 lambda 內要能安全地重跑。唯讀交易可以用 `TimestampBound.OfExactStaleness(TimeSpan.FromSeconds(15))`。

### 6.3 Docker：本機用模擬器開發

~~~bash
docker run -p 9010:9010 -p 9020:9020 gcr.io/cloud-spanner-emulator/emulator
export SPANNER_EMULATOR_HOST=localhost:9010
~~~

模擬器適合跑單元測試和 CI，但它**不模擬 TrueTime 和多區域延遲**，效能和真實環境完全不同。

### 6.4 雲端選型的直覺

- 單一區域、資料量一台 PostgreSQL 放得下：**不需要 Spanner**，用 Cloud SQL / RDS 就好，便宜很多。
- 需要**跨區域強一致寫入**（全球金流、全球庫存、遊戲帳號）且不想自己處理分片：Spanner、CockroachDB、Aurora DSQL 這類分散式 SQL 才值得。
- Schema 設計要避免**單調遞增主鍵**（例如自動遞增 ID、時間戳開頭），否則新資料全部落在最後一個 split，形成熱點，這和第 62 堂的熱點 key 是同一個問題。用 UUIDv4 或在主鍵前加雜湊前綴。

## 7. 重點回顧

1. **外部一致性**：真實時間上 T1 先完成、T2 才開始，T2 的時間戳一定比 T1 大。它就是交易版的線性一致性。
2. **TrueTime** 回傳區間 `[earliest, latest]`，靠 GPS + 原子鐘把誤差 ε 壓在幾毫秒，而且**誤差是有保證的**。
3. **Commit wait**：取 `s = latest`，等到 `earliest > s` 才回覆。代價約 2ε，可以和 Paxos 複寫重疊。
4. Spanner = **range 分片** + **每片一個 Paxos 群組** + **2PL** + **跨片 2PC** + **MVCC** + **TrueTime**。2PC 的協調者本身是 Paxos 群組，所以不怕單點故障。
5. 唯讀交易讀 MVCC 快照，不用鎖；**過期讀取**讓就近副本回答，延遲很低。
6. 沒有原子鐘的系統：CockroachDB 用 **HLC + 不確定區間 + read restart**，TiDB 用**中央 TSO**。

## 8. 小測驗（答案下一堂公布）

1. 你自己設計一個分散式資料庫，直接用每台機器的本機時鐘當交易時間戳。A 機器時鐘比 B 快 50ms。**(a)** 交易 T1 在 A 上提交後，T2 才在 B 上開始並提交。這樣會出什麼錯？**(b)** TrueTime 加上 commit wait 怎麼避免這個問題？**(c)** 如果 ε = 7ms，每筆寫入大約要多等多久？為什麼實際的延遲通常沒有多那麼多？

2. 你的 Spanner 資料庫 leader 都放在美國，使用者在新加坡。**(a)** 唯讀交易為什麼不需要拿鎖？**(b)** 新加坡的商品頁每次查詢都要 180ms，因為要去問美國的 leader。在不搬 leader 的前提下，怎麼讓查詢變快？代價是什麼？

3. CockroachDB 也提供可序列化交易，但它跑在普通的雲端 VM 上。**(a)** 它為什麼不像 Spanner 一樣做 commit wait？它改用什麼方法處理時鐘誤差？**(b)** 它的 max offset 預設是多少？如果某台節點的時鐘偏移超過這個值，會發生什麼事？部署時要注意什麼？**(c)** 這個做法在什麼情況下會讓效能變差？

<details><summary>參考答案</summary>

1. **(a)** 會出錯。兩台機器的時鐘差了 50ms：A 機器時鐘快、B 機器時鐘慢。交易 T1 在 A 上提交，拿到時間戳 1000；接著 T2（在 T1 提交**之後**才開始，例如使用者看到「轉帳成功」後才發起）在 B 上提交，但 B 的時鐘慢，拿到 980。照時間戳排序，T2 反而排在 T1 前面。用時間戳 990 做快照讀的人會看到 T2 卻看不到 T1，真實世界的先後順序被打亂了，這違反**外部一致性**（第 47 堂的線性一致性）。**(b)** TrueTime 不回傳一個點，而是回傳區間 `[earliest, latest]`，保證真實時間一定在裡面。Spanner 提交時取 `s = TT.now().latest` 當時間戳，接著做 **commit wait**：一直等到 `TT.now().earliest > s`，才把鎖放掉、回覆客戶端。等完之後，真實時間一定已經超過 s，所以之後才開始的交易，不管在哪台機器上，拿到的時間戳一定比 s 大。**(c)** 平均要等大約 **2ε**，也就是約 14ms。因為 s 取的是 latest（現在 + ε），要等到 earliest（現在 − ε）超過它，中間差了 2ε。不過 commit wait 可以和 Paxos 複寫**重疊**：寫入要先送到多數副本，這段時間本來就要花好幾毫秒，所以實際多出來的延遲往往比 2ε 少。

2. **(a)** 唯讀交易不需要拿鎖。Spanner 幫它挑一個時間戳（例如 `TT.now().latest`），在那個時間點的 **MVCC 快照**（第 31 堂）上讀資料。只要副本的 **safe time** 已經超過這個時間戳，任何一個副本（不一定要是 leader）都可以直接回答，不會擋住寫入，寫入也不會擋住它。**(b)** 用**有界過期讀取（bounded staleness / exact staleness）**，例如允許讀 15 秒前的資料。這時就近的副本（例如新加坡的唯讀副本）多半已經有那個時間點的完整資料，可以馬上回答，不用跨洋去問美國的 leader，延遲從一百多毫秒降到幾毫秒。代價是看到的資料最多舊 15 秒，適合商品目錄、報表，不適合查餘額後馬上扣款。

3. **(a)** CockroachDB 跑在普通機器上，沒有 GPS 和原子鐘，時鐘誤差可能到幾百毫秒。如果像 Spanner 一樣每次提交都等 2ε，每筆寫入都要多等將近 1 秒，沒辦法用。所以它改用 **HLC（混合邏輯時鐘）**，加上**不確定區間**：讀取時如果看到一筆資料的時間戳落在「我的時間戳」到「我的時間戳 + max offset」之間，就不知道它是不是在我之前發生，只好把自己的時間戳往後推、**重新開始讀取（read restart）**。**(b)** 預設的 max offset 是 500ms。如果某台節點時鐘偏移超過這個值，保證就失效了，所以 CockroachDB 偵測到節點時鐘偏離太多時，會讓那個節點**自己停掉**，寧可少一台也不要資料錯亂。部署時一定要開 NTP / chrony，雲端上用供應商的時間服務（AWS Time Sync、GCP 的 metadata NTP）。**(c)** 讀寫衝突多、時鐘誤差大時，read restart 會變多，延遲變高、重試變多。Spanner 是「寫入時固定等一下」；CockroachDB 是「讀取時遇到不確定才重來」，代價放的位置不同。

</details>
