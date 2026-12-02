# 第 39 堂：Lamport clock、vector clock

> **位置**：第四部分「共識層」的第三堂。第 37 堂說過：分散式系統裡每台機器的牆上時鐘都不準，靠時間戳判斷「誰先誰後」會出錯。第 38 堂的 AP 系統又會讓兩邊各自寫入、事後要和解。這堂回答：**沒有可靠的共同時鐘，要怎麼排出事件的先後？又要怎麼看出兩個寫入其實是「同時」發生、互相衝突？** 答案就是邏輯時鐘：Lamport clock 和 vector clock。

## 0. 先公布第 38 堂測驗答案

1. **錯誤**：「P 可以不選」是誤解。同一個 VPC 裡照樣會有交換器故障、安全群組設錯、主機網卡掛掉、長 GC 被誤判為斷線，分割只是比較少見而不是不可能；只要資料在兩台機器上、中間隔著網路，就得面對 P。真正的 CA 只存在於單機。**實際表現**：非同步複寫下，主節點回 OK 時資料還沒到從節點。如果主從斷線、主節點又當機，把從節點升格繼續服務 → 這是 **AP**（保住可用性，但遺失最後幾筆已確認的寫入、讀者看到的資料「倒退」）；如果不升格、等主節點回來 → 這段時間寫入全部失敗，看起來像 **CP**，卻又沒有 CP 的保證（已確認的寫入仍可能隨主節點硬碟一起消失）。平常（E）則是 **EL**：從節點讀可能讀到舊值。想要真正的 CP，需要同步複寫到多數副本（例如 Patroni + etcd 搭配 synchronous_commit 與 quorum 同步副本）。
2. **保證讀到最新**看 R + W > N = 5：(a) 1+1=2 ✗ 不保證；(b) 3+3=6 ✓；(c) 5+1=6 ✓。**2 個節點掛掉時**：(a) 讀寫都能做但不保證最新；(b) 剩 3 個節點，W=3、R=3 都還湊得到 → **讀寫都正常且讀到最新** ✓；(c) W=5 需要全部 5 個節點確認，任何一台掛掉寫入就失敗 ✗（讀還能讀）。答案是 **(b)**，這也是 QUORUM（⌊N/2⌋+1）最常用的原因：讀寫都能容忍少數節點故障。
3. 參考設計（重點是理由，答案不唯一）：
   - **庫存扣減 → PC/EC**：超賣會造成真實損失。DynamoDB `UpdateItem` 搭配 `ConditionExpression: stock >= :qty`（單一項目的條件寫入是原子的）；或 Aurora / Azure SQL 用 `UPDATE ... SET stock = stock - @qty WHERE stock >= @qty`。高峰時可以先在 Redis 預扣，但最終真相要放在強一致的地方。
   - **錢包餘額 → PC/EC**：錢不能算錯。關聯式資料庫交易（RDS/Aurora、Azure SQL）、DynamoDB `TransactWriteItems`，或 Cosmos DB Strong；分割時寧可讓付款失敗、稍後重試（搭配第 37 堂的冪等鍵）。
   - **購物車 → PA/EL**：使用者一定要能加東西進去，偶爾合併出重複項目可以接受（Amazon Dynamo 論文的經典案例，衝突時取聯集）。DynamoDB 最終一致讀、Cosmos DB Session 一致性（自己加的東西自己看得到）。
   - **瀏覽次數 → PA/EL**：差幾次沒人在意。先在 Redis / ElastiCache `INCR` 計數，或丟進 Kinesis / Event Hubs 批次彙總，定期寫回資料庫；也可以用 CRDT 計數器（第 48 堂）。

## 1. 問題：用牆上時鐘排序會出什麼事？

假設兩台機器用 Last-Write-Wins（LWW，最後寫入者勝）合併資料，用的是各自的系統時間：

- 機器 A 的時鐘快了 2 秒。使用者在 A 上把暱稱改成「阿堅」，時間戳 `10:00:05`。
- 1 秒後，使用者在 B 上把暱稱改成「Zhi」，B 的時鐘準確，時間戳 `10:00:04`。

合併時 LWW 選了時間戳大的「阿堅」——**真正較晚的寫入被丟掉了**，而且沒有任何錯誤訊息。這不是理論問題：Cassandra 的衝突解決預設就是 LWW + 用戶端時間戳，時鐘漂移時就會悄悄遺失資料。

所以我們需要一種**不依賴實體時間**、只依賴「訊息因果」的排序方法。

## 2. 先定義「先發生」：happens-before（→）

Leslie Lamport 在 1978 年的論文〈Time, Clocks, and the Ordering of Events in a Distributed System〉定義了 **happens-before** 關係，記作 `a → b`：

1. 同一個程序裡，`a` 在 `b` 之前執行 → `a → b`
2. `a` 是「送出訊息」，`b` 是「收到同一則訊息」→ `a → b`
3. 遞移：`a → b` 且 `b → c` → `a → c`

如果 `a → b` 和 `b → a` 都不成立，就說 `a` 和 `b` **並行（concurrent）**，記作 `a ∥ b`。並行不代表「實際上同一瞬間」，而是**它們之間沒有任何資訊流**，誰都不可能影響誰。

白話：**只有資訊能傳過去，才談得上「因果」。** 這跟物理裡光錐的概念一模一樣（Lamport 自己就是從狹義相對論得到靈感的）。

## 3. Lamport clock：一個整數就夠

每個程序維護一個計數器 `C`，規則只有三條：

1. 每發生一個本地事件，`C = C + 1`
2. 送訊息時，先 `C = C + 1`，把 `C` 附在訊息上
3. 收到帶著 `T` 的訊息時，`C = max(C, T) + 1`

```mermaid
sequenceDiagram
    participant P1
    participant P2
    participant P3
    Note over P1: a: C=1（本地事件）
    P1->>P2: b: 送出 m1，C=2
    Note over P2: c: 收到 m1，C=max(0,2)+1=3
    Note over P3: d: C=1（本地事件）
    P2->>P3: e: 送出 m2，C=4
    Note over P3: f: 收到 m2，C=max(1,4)+1=5
```

它保證的性質（**時鐘條件**）：**如果 `a → b`，那 `L(a) < L(b)`。**

### 用來做什麼？全序（total order）

把時間戳配上程序編號 `(L, pid)` 當平手規則，就能把**所有**事件排成一條全世界都同意的順序。Lamport 在論文裡用它實作了分散式互斥鎖：大家都按 `(L, pid)` 最小的請求先進臨界區。這個「大家同意同一個順序」的想法，就是之後 Paxos/Raft 複寫日誌的祖先。

### 致命限制：反過來不成立

**`L(a) < L(b)` 不代表 `a → b`。** 上圖中，`d`（P3，L=1）和 `b`（P1，L=2）其實是並行的，但光看數字 1 < 2，你會以為 `d` 在 `b` 之前。

換句話說：**Lamport clock 能排出一個「不違反因果」的順序，但沒辦法告訴你兩件事是不是衝突的。** 要偵測衝突，需要更多資訊。

## 4. Vector clock：每個程序一格

N 個程序，每個程序維護一個長度 N 的向量 `V`，`V[i]` 的意思是「我知道程序 i 已經發生過幾個事件」。

1. 程序 i 發生本地事件或送訊息前：`V[i] = V[i] + 1`
2. 送訊息時附上整個 `V`
3. 程序 i 收到 `W`：每一格取 `max(V[k], W[k])`，然後 `V[i] = V[i] + 1`

比較兩個向量：

- `V ≤ W`：每一格都 `V[k] ≤ W[k]`
- `V < W`：`V ≤ W` 且至少一格嚴格小 → **V 的事件 happens-before W 的事件**
- 兩邊各有某一格比較大 → **並行，也就是衝突**

這次是**雙向成立**：**`a → b` 若且唯若 `V(a) < V(b)`。**

```mermaid
sequenceDiagram
    participant A as 副本 A
    participant B as 副本 B
    participant C as 副本 C
    Note over A: 寫入 x=1 → [1,0,0]
    A->>B: 複寫 [1,0,0]
    Note over B: 收到 → [1,1,0]，寫入 x=2 → [1,2,0]
    Note over C: 網路分割中，寫入 x=3 → [0,0,1]
    Note over B,C: 比較 [1,2,0] 與 [0,0,1]：<br/>B 的第 1、2 格大，C 的第 3 格大 → 並行，衝突！
```

`[1,0,0] < [1,2,0]`：A 的寫入被 B 看過、覆蓋掉，B 可以安心丟掉舊值。
`[1,2,0]` 和 `[0,0,1]` 互不包含：系統**知道**這是衝突，可以保留兩個版本（siblings）交給應用程式合併，而不是像 LWW 那樣悄悄丟一個。

## 5. 一個小程式：Go 版 vector clock

```go
type VClock map[string]uint64 // 用節點 ID 當 key，節點數可變

func (v VClock) Tick(node string) { v[node]++ }

func (v VClock) Merge(other VClock) {
    for k, c := range other {
        if c > v[k] {
            v[k] = c
        }
    }
}

type Order int
const (Before Order = iota; After; Equal; Concurrent)

func Compare(a, b VClock) Order {
    aLess, bLess := false, false
    keys := map[string]struct{}{}
    for k := range a { keys[k] = struct{}{} }
    for k := range b { keys[k] = struct{}{} }
    for k := range keys {
        if a[k] < b[k] { aLess = true }
        if a[k] > b[k] { bLess = true }
    }
    switch {
    case aLess && !bLess: return Before
    case bLess && !aLess: return After
    case !aLess && !bLess: return Equal
    default: return Concurrent
    }
}
```

收到訊息時：`local.Merge(msg.Clock); local.Tick(self)`。用 map 而不是固定陣列，是因為真實系統節點會加入、退出。

## 6. 實務上你會在哪裡碰到

| 系統 / 技術 | 用的是什麼 | 你看到的樣子 |
|---|---|---|
| Amazon Dynamo 論文、Riak | vector clock（Riak 後來改用 dotted version vector）| 讀取回傳多個 siblings，購物車取聯集 |
| Cassandra | **LWW + 時間戳**，沒有 vector clock | 時鐘漂移會悄悄遺失寫入；所以 Cassandra 要求節點跑 NTP |
| Kafka | 每個 partition 的 offset，本質是單一 leader 的 Lamport 式序號 | 同一 partition 內保證順序，跨 partition 不保證 |
| etcd / Raft | term + log index（第 42–43 堂）| `revision` 單調遞增，可當 fencing token |
| Git | commit DAG：每個 commit 記住父節點 | 「fast-forward」= happens-before；「需要 merge」= 並行 |
| CockroachDB、MongoDB | **Hybrid Logical Clock（HLC）** | 時間戳長得像實體時間，又保證因果 |
| Google Spanner | TrueTime（GPS + 原子鐘，給出誤差區間）| commit 時「等過誤差」再回應 |

**Git 是最好的直覺**：你在 feature 分支上 commit、同事在 master 上 commit，這兩個 commit 就是並行事件。Git 不會用「誰的電腦時間比較晚」決定誰贏，而是告訴你「需要合併」，有衝突就交給你解。vector clock 做的是同一件事。

### Hybrid Logical Clock：兩全其美

純邏輯時鐘的數字跟真實時間無關，不好查詢（「給我 10 點以後的資料」做不到）。HLC 用 `(物理時間, 邏輯計數)` 一對值：平常跟著 NTP 時間走，遇到收到的時間戳比自己還大時，就用對方的時間並把邏輯計數 +1。結果是：**時間戳接近真實時間，但絕不違反因果。** CockroachDB 和 MongoDB（cluster time）都用它。

### C# / 雲端實務的對應

- **樂觀鎖的 `rowversion` / ETag**（SQL Server、Cosmos DB 的 `_etag`、DynamoDB 的版本號屬性）是「單一權威節點」的 Lamport 式版本號：`If-Match` 不符就代表有人在你之後寫過，回 412。它能偵測「有人搶先」，因為所有寫入都經過同一個地方排序。
- **多區域多主寫入**（Cosmos DB multi-region writes、DynamoDB Global Tables）就沒有單一排序點了。Global Tables 用 **LWW**；Cosmos DB 預設 LWW（看 `_ts` 或自訂欄位），也可以改成自訂衝突解決程序或寫進 conflicts feed 讓你處理。這正是「要 LWW 簡單但可能丟資料，還是要偵測並行衝突」的選擇。
- **分散式追蹤**（OpenTelemetry 的 trace/span parent ID）也是記錄 happens-before：每個 span 記得自己的 parent，所以能畫出因果樹，而不是依賴各服務的時鐘排序。

## 7. 代價與取捨

- **向量大小隨節點數成長**：1000 個客戶端各自寫入，每筆資料就帶 1000 格。實務做法是只用**伺服器副本**當 key（而非客戶端），再加上修剪（pruning）舊項目；Riak 的 dotted version vector 就是為了避免 siblings 爆炸。
- **只能偵測衝突，不能解決衝突**：知道「並行」之後，還是要有合併規則：取聯集、取最大值、交給使用者選、或用 CRDT（第 48 堂）讓合併自動正確。
- **Lamport clock 便宜但資訊少**：一個整數、可全序；適合「大家要同意同一個順序」，不適合「找出衝突」。

## 8. 一句話總結

**分散式系統裡的「先後」只能由資訊流定義：Lamport clock 用一個整數給出不違反因果的全序，但看不出並行；vector clock 每個節點一格，能精確判斷「先、後、還是衝突」，代價是空間；實務上則常用 HLC 或單一 leader 的序號把兩者折衷。**

## 9. 小測驗

1. 三個程序 P1、P2、P3 的 Lamport clock 都從 0 開始。P1 做一個本地事件 a，然後送訊息給 P2（事件 b）；P2 先做一個本地事件 c，再收到 P1 的訊息（事件 d），然後送訊息給 P3（事件 e）；P3 先做兩個本地事件 f、g，再收到 P2 的訊息（事件 h）。寫出 a～h 每個事件的 Lamport 時間戳，並指出 `c` 和 `b` 之間、`g` 和 `e` 之間的關係（→ 或 ∥）。
2. 三副本的 key-value 存放區用 vector clock `[A,B,C]`。目前同一個 key 收到三個版本：v1 = `[2,1,0]`、v2 = `[2,2,0]`、v3 = `[1,1,1]`。哪些版本可以丟掉？哪些必須保留成 siblings？如果客戶端讀到 siblings 後合併並寫回副本 B，新版本的 vector clock 應該是多少？
3. 你的 C# 服務部署在 DynamoDB Global Tables（新加坡 + 東京兩區域都可寫），存的是使用者的「購物車」和「帳戶暱稱」。同事說：「Global Tables 有 LWW，衝突會自動解決，不用管。」這兩種資料各自會出什麼問題？各提出一個改法（提示：想想 happens-before、聯集合併、或把寫入導向單一區域）。

<details><summary>參考答案</summary>

1. **時間戳**：P1：a=1、b（送出）=2。P2：c=1、d（收到，max(1,2)+1）=3、e（送出）=4。P3：f=1、g=2、h（收到，max(2,4)+1）=5。**c 與 b**：c 是 P2 在收到訊息前的本地事件，b 是 P1 的送出，兩者之間沒有任何資訊流 → **並行（c ∥ b）**，雖然 L(c)=1 < L(b)=2，這正是「數字小不代表先發生」的例子。**g 與 e**：g 是 P3 收到訊息前的本地事件，e 是 P2 的送出 → 也是 **並行（g ∥ e）**；它們都 → h，但彼此無關。
2. v1 = [2,1,0] < v2 = [2,2,0]（每格 ≤ 且 B 格嚴格小）→ **v1 被 v2 取代，可以丟掉**。v2 = [2,2,0] 與 v3 = [1,1,1]：v2 的 A、B 格較大，v3 的 C 格較大 → **並行，必須保留成 siblings**。客戶端合併後寫回副本 B：先逐格取 max 得 [2,2,1]，再由 B 遞增自己那格 → **[2,3,1]**，它同時大於 v2 和 v3，之後兩個舊版本都可以丟掉。
3. **購物車**：新加坡和東京幾乎同時各加一件商品（並行寫入），LWW 只留時間戳較大的整份購物車，另一件商品**悄悄消失**；兩區域時鐘若有偏差，甚至可能讓較早的寫入勝出。**改法**：不要把整個購物車存成一個屬性覆蓋寫入，改成「每個購物車項目一筆 item」（PK=cartId、SK=productId），加入是新增 item、數量用 `ADD` 原子遞增，這樣兩邊的加入不會互相覆蓋（相當於聯集合併）；刪除則用墓碑（tombstone）標記，或接受偶爾「刪掉的又出現」（Dynamo 論文的取捨）。**帳戶暱稱**：LWW 結果「有一個贏」通常可接受，但並行修改時使用者可能看到自己剛改的值被蓋回去，時鐘偏差還可能讓真正較晚的修改輸掉。**改法**：把每個使用者的寫入導向一個「主區域」（home region，例如依註冊地），在該區域用版本號屬性 + `ConditionExpression` 做樂觀鎖，讓 happens-before 由單一排序點決定；另一區域只讀。重要資料（餘額、庫存）更應該只在單一區域寫入，跟第 38 堂的 PC/EC 選擇一致。

</details>
