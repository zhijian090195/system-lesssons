# 第 62 堂：一致性雜湊與分散式快取

> 位置：**進階主題第二堂**，橫跨「資料庫」與「分散式系統」兩層。第 35 堂講過資料庫怎麼分片；這堂講**快取叢集**怎麼決定「這個 key 放哪台機器」，以及加減機器時怎麼不讓資料庫被打爆。會用到第 35 堂（分片）、第 34 堂（複寫）、第 47 堂（一致性）、第 21 堂（負載平衡）的觀念。

## 0. 先公布第 61 堂測驗答案

1. **(a)** strace 用 ptrace 機制。目標程式**每一次**進入和離開系統呼叫，核心都要把它**停下來**，切換到 strace 行程讓它讀暫存器、印出內容，再切回目標程式繼續跑。每個系統呼叫多了好幾次 context switch 和使用者態/核心態切換（第 2、3 堂），而 Go API 每秒有大量 read/write/epoll_wait 呼叫，累積起來就慢了好幾倍。加上 `-f` 會追蹤所有執行緒，開銷更大。**(b)** eBPF 程式掛在 tracepoint 上，**直接在核心內執行**，不用停下目標程式、不用切換到另一個行程。它只做幾十條 JIT 過的指令，例如進入時把時間存進以 tid 為鍵的 map，離開時算出耗時、更新直方圖 map。資料在**核心內彙總**，使用者態工具每秒才去讀一次 map，不必把每個事件都複製出來。

2. **(a)** 是 **verifier（驗證器）**拒絕的。最可能的原因是這個 while 迴圈**沒有明確上限**，驗證器無法證明它一定會結束（例如收到一個沒有 header 結尾的惡意封包，迴圈就跑不完）。另一個可能是迴圈裡讀封包內容前，沒有先檢查 `指標 + 長度 <= data_end`，驗證器無法確定不會越界讀取。改法：設定最大迴圈次數（例如最多看 512 個位元組），每次讀取前檢查邊界。**(b)** 傳統核心模組沒有這種檢查，一個無窮迴圈或錯誤指標就會讓**整台機器 kernel panic 或卡死**，正式環境上所有服務一起掛。eBPF 把錯誤擋在**載入前**，最壞情況是「工具不能用」，而不是「機器當機」，所以敢在正式環境上用。

3. **(a)** 第 12 堂說過，容器只是加了 namespace 和 cgroup 的普通 Linux 行程，主機上所有容器**共用同一個核心**。容器裡執行 `/bin/sh` 一樣會呼叫核心的 execve 系統呼叫。在主機核心的 execve tracepoint（或 LSM hook）上掛 eBPF，就能看見所有容器的 execve，再用行程的 cgroup ID 或 namespace 對應回是哪個 Pod。Falco、Tetragon 就是這樣做的，通常以 DaemonSet 在每個節點跑一個 agent。**(b)** 需要 root 或 `CAP_BPF`、`CAP_PERFMON`（舊核心要 `CAP_SYS_ADMIN`）這類高權限，通常是 privileged 容器。風險是：這個 agent 能看見主機上**所有**容器的活動，甚至讀取部分記憶體內容；如果 agent 本身被攻破，或映像被換成惡意版本，攻擊者就等於拿到整個節點。所以只用可信任來源的 agent、鎖定映像版本、限制誰能部署 DaemonSet。**(c)** 通常**不能**。Fargate 是無伺服器容器，AWS 管理底層主機，不給你節點權限，也不能跑 privileged 容器或 DaemonSet，所以無法載入自己的 eBPF 程式。只能改用應用層的方案（例如在容器裡跑不需要特權的偵測，或用 AWS 提供的託管安全服務，例如 GuardDuty 的 runtime monitoring），或把需要 eBPF 監控的工作負載移到自己能控制節點的 EC2 / EKS 節點上。

## 1. 問題：用「hash % N」分配 key，加一台機器就出事

假設你有 3 台 Redis（或 Memcached）當快取，最直覺的分配法是：

~~~
node = hash(key) % 3
~~~

平常很好用。但到了促銷活動，流量變大，你加了第 4 台：

~~~
node = hash(key) % 4
~~~

問題來了：一個 key 要留在原地，必須 `hash % 3 == hash % 4`。算一下，只有 hash 除以 12 的餘數是 0、1、2 的 key 符合，也就是只有 **25%** 留在原機器，**75% 的 key 換了位置**。

換了位置代表什麼？應用程式去新機器找，**找不到（cache miss）**，只好回頭查資料庫。原本快取擋下 95% 的讀取，現在突然有大量請求一起打到資料庫，資料庫 CPU 爆掉，整個系統變慢甚至掛掉。這就叫**快取雪崩**的一種。

我們要的是：**加一台機器時，只有約 1/N 的 key 需要搬家**，其他 key 原地不動。這就是一致性雜湊（Consistent Hashing）要解決的事。它是 1997 年 Karger 等人為了 Web 快取（後來成為 Akamai CDN 的基礎）提出的。

## 2. 核心機制：雜湊環

把雜湊值的範圍（例如 0 到 2³²−1）想成一個**圓環**，頭尾相接。

1. **機器也算雜湊**：把每台機器的名稱（例如 `cache-a`）算雜湊，放到環上的某個位置。
2. **key 順時針找機器**：把 key 算雜湊，落在環上某點，然後**順時針走，遇到的第一台機器**就是它的主人。

~~~mermaid
flowchart LR
    subgraph R["雜湊環（0 → 2³²−1，順時針，頭尾相接）"]
      A(("節點 A<br/>位置 100")) --> B(("節點 B<br/>位置 400"))
      B --> C(("節點 C<br/>位置 700"))
      C --> A
    end
    K1["user:1<br/>hash = 250"] -. 順時針第一個 .-> B
    K2["user:2<br/>hash = 820"] -. 繞過終點回到起點 .-> A
~~~

用小數字舉例（假設環只有 0～999）：

| 範圍 | 歸誰 |
|---|---|
| 701～999、0～100 | A（繞一圈） |
| 101～400 | B |
| 401～700 | C |

**現在加入節點 D，位置 550。** 誰受影響？只有 401～550 這段，原本屬於 C，現在順時針會先遇到 D。其他所有 key 都不動。

- 加機器：只搬「新機器到它逆時針前一台之間」的 key。
- 拿掉機器（例如 C 掛了）：只有 C 負責的 key 移到它順時針的下一台。

平均下來，N 台變 N+1 台時，只有約 **1/(N+1)** 的 key 搬家，而不是 75%。

## 3. 虛擬節點：解決分配不均

只放 3 個點在環上，位置是隨機的，很容易出現「A 管了 60% 的環，C 只管 10%」。而且 C 掛掉時，它的**全部**流量都倒給順時針的下一台，那台可能也被壓垮，再倒給下一台，形成**連鎖故障**。

解法：每台實體機器在環上放**很多個虛擬節點**（virtual node，vnode），例如 `cache-a#0`、`cache-a#1`……`cache-a#159`，各自算雜湊、散落在環上。

- **分配更均勻**：每台機器管 160 小段，加總後很接近 1/N。
- **故障時分散壓力**：A 的 160 小段，順時針的下一個 vnode 分別屬於 B、C、D……，所以 A 的負載會**平均分給所有剩下的機器**，而不是全部丟給一台。
- **可依容量加權**：記憶體大一倍的機器，就放兩倍的 vnode。

Memcached 常用的客戶端演算法 **ketama**，就是每台機器放 100～200 個點。

## 4. Go 實作：50 行的一致性雜湊環

~~~go
package ring

import (
	"fmt"
	"hash/crc32"
	"sort"
)

type Ring struct {
	hashes []uint32          // 排序過的虛擬節點位置
	owner  map[uint32]string // 位置 → 實體節點名稱
}

func New(nodes []string, vnodes int) *Ring {
	r := &Ring{owner: map[uint32]string{}}
	for _, n := range nodes {
		for i := 0; i < vnodes; i++ {
			h := crc32.ChecksumIEEE([]byte(fmt.Sprintf("%s#%d", n, i)))
			r.hashes = append(r.hashes, h)
			r.owner[h] = n
		}
	}
	sort.Slice(r.hashes, func(i, j int) bool { return r.hashes[i] < r.hashes[j] })
	return r
}

// Get 回傳 key 應該放在哪台機器
func (r *Ring) Get(key string) string {
	h := crc32.ChecksumIEEE([]byte(key))
	// 二分搜尋：找第一個位置 >= h 的虛擬節點（順時針第一個）
	i := sort.Search(len(r.hashes), func(i int) bool { return r.hashes[i] >= h })
	if i == len(r.hashes) {
		i = 0 // 超過最後一個，繞回環的起點
	}
	return r.owner[r.hashes[i]]
}
~~~

重點：

- 查詢是 **O(log V)**（V 是虛擬節點總數），用二分搜尋。3 台 × 160 個 vnode = 480 個點，log₂480 ≈ 9 次比較，非常快。
- 正式環境要處理雜湊碰撞、並行讀寫（用 `sync.RWMutex` 或每次重建新環再原子替換），雜湊函式也常換成 xxhash 或 murmur3，分布更均勻。

## 5. 其他做法：不是只有雜湊環

| 做法 | 原理 | 優點 | 缺點 | 誰在用 |
|---|---|---|---|---|
| 雜湊環 + vnode | 本堂主角 | 加減節點只搬 ~1/N | 要存整個環 | ketama、Cassandra、DynamoDB（概念上） |
| Rendezvous（HRW） | 對每台機器算 `hash(key, node)`，選分數最高的 | 不用存環、天生均勻 | 每次查詢 O(N) | 部分 CDN、負載平衡器 |
| Jump Consistent Hash | Google 2014 年的公式，幾行程式算出 0～N−1 | 不用記憶體、極均勻 | 只能在尾端加減節點，不能任意移除中間那台 | 資料分片（儲存系統） |
| **固定 slot（Redis Cluster）** | `CRC16(key) % 16384` 決定 slot，再由設定表記錄「slot → 節點」 | 搬遷以 slot 為單位、可手動控制 | 要維護 slot 對照表 | Redis Cluster |

**Redis Cluster 特別值得懂**，因為你在 AWS ElastiCache、Docker 裡最可能遇到它：

- 一共 **16384 個 hash slot**。每台主節點負責一段，例如 A 管 0～5460、B 管 5461～10922、C 管 10923～16383。
- 加新節點時，用 `redis-cli --cluster reshard` 把一部分 slot **搬過去**，搬多少你決定。這其實是「一致性雜湊的精神」換一種實作：key 不直接對應機器，而是對應一個**固定的中間層（slot）**。
- 客戶端連錯台時，伺服器回 `MOVED 3999 10.0.0.2:6379`，客戶端更新自己的對照表再重送。搬遷中途則回 `ASK`。Go 的 `go-redis` `ClusterClient`、C# 的 StackExchange.Redis 都會自動處理。
- **Hash tag**：key 裡用大括號包起來的部分才拿去算 slot。`{user:42}:cart` 和 `{user:42}:profile` 會落在同一個 slot，所以可以一起放進 `MULTI` 交易或 Lua 腳本。沒有 hash tag 的多 key 指令跨 slot 會直接報錯 `CROSSSLOT`。

想親手看：在 Docker 跑一個 Redis 後執行 `redis-cli CLUSTER KEYSLOT user:42`，就會算出它的 slot 編號（這個指令不需要真的組叢集）。

## 6. 分散式快取的四大災難（面試與實務都常見）

分好 key 只是第一步。快取放在資料庫前面，還有四個經典問題：

### 6.1 快取擊穿（Cache Breakdown / Stampede）

**一個熱門 key 剛好過期**，同一瞬間幾千個請求都 miss，全部去查資料庫同一筆資料。

解法：

- **單一飛行（singleflight）**：同一個 key 同時只放一個請求去查 DB，其他人等結果。Go 有現成的 `golang.org/x/sync/singleflight`；.NET 9 的 **HybridCache** 內建這個保護（舊的 `IMemoryCache.GetOrCreate` 沒有）。
- **分散式鎖**：多台應用伺服器之間用 Redis `SET lock:key 1 NX PX 3000`，搶到的人去查 DB。
- **提前刷新**：還沒過期前，背景先更新（例如剩 10% TTL 時，有機率觸發刷新）。

~~~go
var g singleflight.Group

func GetProduct(ctx context.Context, id string) (Product, error) {
	if p, ok := cache.Get(id); ok {
		return p, nil
	}
	// 同一個 key 同時只會有一個 goroutine 進入這個函式
	v, err, _ := g.Do("product:"+id, func() (any, error) {
		p, err := db.LoadProduct(ctx, id)
		if err == nil {
			cache.Set(id, p, 60*time.Second+jitter(10*time.Second))
		}
		return p, err
	})
	if err != nil {
		return Product{}, err
	}
	return v.(Product), nil
}
~~~

注意：singleflight 只在**同一個行程內**合併請求。你有 20 個 Pod，最壞還是有 20 個請求打到 DB，通常可以接受；要更嚴格就加分散式鎖。

### 6.2 快取雪崩（Cache Avalanche）

**大量 key 在同一時間過期**（例如凌晨批次一起寫入、TTL 都是 3600 秒），或**快取叢集整個掛掉**。

解法：TTL 加**隨機 jitter**（3600 ± 300 秒）；快取叢集做複寫與高可用（第 34 堂）；資料庫前面加**限流與熔斷**，寧可回舊資料或降級，也不要讓 DB 倒。

### 6.3 快取穿透（Cache Penetration）

查**根本不存在**的資料（例如攻擊者亂打 `/product/-99999`），快取永遠 miss，每次都打到 DB。

解法：把「查無資料」也快取起來（短 TTL，例如 30 秒）；或用 **Bloom filter** 先判斷「這個 id 一定不存在」就直接回 404。

### 6.4 熱點 key（Hot Key）

一致性雜湊分散的是 **key**，不是**請求**。如果「雙十一首頁商品」一個 key 每秒被讀 10 萬次，它永遠只在一台機器上，那台 CPU 100%，其他台閒著。

解法：

- **本機 L1 快取**：在應用程式記憶體裡再快取 1～5 秒（Go 用 ristretto 之類，C# 用 HybridCache 的 L1）。大部分讀取根本不出行程。
- **複製熱 key**：寫成 `product:123#0`～`product:123#7` 八份，讀的時候隨機挑一份，分散到不同 slot。
- 讀取導向**唯讀副本**（Redis replica）。

## 7. 快取與資料庫的一致性

快取是資料庫的「複本」，所以第 47 堂的一致性問題又回來了。最常用的模式是 **Cache-Aside**：

~~~mermaid
sequenceDiagram
    participant App as 應用程式
    participant Cache as Redis
    participant DB as 資料庫
    App->>Cache: GET product:123
    Cache-->>App: miss
    App->>DB: SELECT ... WHERE id=123
    DB-->>App: 資料
    App->>Cache: SET product:123（TTL 60s）
    Note over App,DB: 更新時：先寫 DB，再 DEL 快取
    App->>DB: UPDATE ...
    App->>Cache: DEL product:123
~~~

為什麼是「**刪除**快取」而不是「**更新**快取」？因為兩個並行的寫入可能以相反順序更新快取，留下舊值；刪除則讓下一次讀取重新從 DB 載入。

但「先寫 DB 再刪快取」仍有很小的競態窗口：讀取者在刪除前讀到舊 DB 值、在刪除後才寫回快取。常見補強：

- **一定要設 TTL**：最壞情況舊資料也只活 TTL 這麼久（最終一致性）。
- **延遲雙刪**：寫完 DB 刪一次，過幾百毫秒再刪一次。
- **CDC 失效**：用 Debezium 讀資料庫的 WAL / binlog（第 26 堂），把變更送進 Kafka（第 59 堂），由消費者負責刪快取。這樣就算應用程式在寫完 DB 後當機，快取也會被清掉。

**實務建議**：快取只放「舊幾秒也沒關係」的資料。餘額、庫存扣減這類要強一致的，直接讀 DB 或用 DB 的交易處理，不要靠快取。

## 8. 重點回顧

1. `hash % N` 在 N 改變時會讓大部分 key 換位置（3→4 台時約 75%），造成大量 cache miss 打爆資料庫。
2. **一致性雜湊**把機器和 key 放在同一個環上，key 順時針找第一台機器；加減一台只搬約 1/N 的 key。
3. **虛擬節點**讓分配均勻、讓故障的負載分散到所有機器，也能依容量加權。
4. Redis Cluster 用 **16384 個固定 slot** 當中間層，搬遷以 slot 為單位；多 key 操作要用 **hash tag** 放進同一個 slot。
5. 快取四大災難：**擊穿**（singleflight／鎖）、**雪崩**（TTL jitter、高可用、限流）、**穿透**（快取空值、Bloom filter）、**熱點 key**（本機 L1、複製 key）。
6. Cache-Aside 寫入時「先寫 DB、再刪快取」，並一定要設 TTL；強一致的資料不要靠快取。

## 9. 小測驗（答案下一堂公布）

1. 你的電商有 4 台 Memcached，用 `hash(key) % 4` 分配 key。黑色星期五當天加了第 5 台，資料庫 CPU 馬上衝到 100%。**(a)** 大約有多少比例的 key 換了機器？為什麼這會讓資料庫爆掉？**(b)** 如果改用一致性雜湊（有虛擬節點），從 4 台加到 5 台，大約多少比例的 key 會搬家？是哪些 key？

2. 同事實作了一致性雜湊，但**沒有用虛擬節點**，每台機器只在環上放一個點。上線後發現 3 台機器中有一台承擔了約 60% 的 key。**(a)** 為什麼會這樣？**(b)** 如果這台剛好掛了，它的流量會去哪裡？會有什麼風險？**(c)** 你要怎麼修？如果其中一台機器的記憶體是其他台的兩倍，又該怎麼做？

3. 你的 Go 服務把商品頁快取在 Redis Cluster，key 是 `product:123`，TTL 60 秒，這個商品每秒被讀 1 萬次。你觀察到兩件事：① 每隔 60 秒，資料庫就收到幾千個一模一樣的查詢；② Redis 叢集中有一個分片 CPU 100%，其他分片很閒。**(a)** ① 叫什麼現象？請給兩種解法。**(b)** 為什麼一致性雜湊（或 slot）救不了 ②？請給兩種解法。

<details><summary>參考答案</summary>

1. **(a)** 一個 key 要留在原地，必須 `hash % 4 == hash % 5`，只有 hash 除以 20 的餘數是 0～3 時成立，也就是只有 **20%** 留下，**約 80% 的 key 換了機器**。換了機器的 key 在新位置都查不到（cache miss），應用程式只好全部回頭查資料庫。原本快取擋掉大部分讀取，現在大部分讀取一起湧向資料庫，又剛好是流量最大的一天，資料庫就被壓垮了。**(b)** 約 **1/5 = 20%** 的 key 會搬家，而且只有「現在歸新機器管」的那些 key 會搬。因為有虛擬節點，新機器的 vnode 散落在環上各處，這 20% 是**平均從原本 4 台各拿一點**，每台大約讓出自己 1/5 的 key，其他 80% 的 key 完全不動。

2. **(a)** 機器在環上的位置是雜湊算出來的，等於隨機。只放 3 個點，點和點之間的距離很可能差很多。某台機器逆時針前方剛好有一大段空白，那一大段的 key 全部歸它，所以它可能管到 60% 的環。**(b)** 它負責的 key 會**全部**交給環上順時針的下一台機器。那台機器突然要承擔大約 60% 加上自己原本的量，可能也被壓垮，接著再倒給下一台，形成**連鎖故障**。同時這些 key 在新機器上都是 cache miss，資料庫也會受到衝擊。**(c)** 加上**虛擬節點**，每台機器放 100～200 個點（例如 `cache-a#0`～`cache-a#159`），分配會接近均勻，一台掛掉時它的負載也會分散到所有剩下的機器。記憶體兩倍的機器就放**兩倍數量的 vnode**（例如 320 個），它就會管到約兩倍的 key。

3. **(a)** ① 是**快取擊穿**（cache breakdown，也叫 cache stampede）：熱門 key 一過期，同一瞬間大量請求都 miss，一起去查 DB。解法任選兩種：用 Go 的 **singleflight**，同一個 key 同時只放一個 goroutine 查 DB；用 Redis **分散式鎖**（`SET lock:product:123 1 NX PX 3000`），只有搶到鎖的請求去查 DB，其他人短暫等待或先回舊值；**提前刷新**，在過期前由背景更新；TTL 加 **jitter**，避免很多 key 同時過期。**(b)** 一致性雜湊和 slot 分散的是 **key**，不是**請求**。`product:123` 只有一個 key，永遠對應同一個 slot、同一台機器，所有讀取都打到那一台，加再多機器也沒用，這叫**熱點 key**。解法任選兩種：在應用程式記憶體加 **本機 L1 快取**，保留 1～5 秒，大部分讀取不必出行程；把熱 key **複製成多份**（`product:123#0`～`product:123#7`），讀取時隨機挑一份，分散到不同分片；把讀取導向該分片的**唯讀副本**。

</details>
