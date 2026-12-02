# 第 41 堂：Paxos

> **位置**：第四部分「共識層」的第五堂。上一堂 FLP 告訴我們：非同步網路裡，沒有確定性演算法能**保證**共識一定結束。Paxos 是 Leslie Lamport 對這個困境的經典回答：**安全性永遠成立，活性只在網路「夠穩定」時才保證**。它是 Google Chubby、Spanner、Azure Storage、Cassandra 輕量交易（LWT）的核心，也是下兩堂 Raft 的「前身」，懂了 Paxos，Raft 為什麼要那樣設計就一清二楚。

## 0. 先公布第 40 堂測驗答案

1. (a) **不在前提內**：沒有任何節點會故障，大家可以等所有人的值到齊再決定，一定會結束（FLP 需要「至少一個可能故障」）。(b) **不在前提內**：延遲有上限就是同步模型，超過 50 ms 沒回應就能確定對方死了，可以設計出保證終止的演算法。(c) **正是 FLP 的情況**：非同步 + 一台可能當機 + 確定性 → 一定存在讓演算法永遠不決定的訊息排序。(d) **不在前提內**：FLP 只針對確定性演算法；隨機化演算法（如 Ben-Or）可以讓「永遠不決定」的機率為 0，以機率 1 終止。
2. **發生了什麼**：心跳間隔 100 ms 比 RTT 還短，選舉逾時 1000 ms 只有 RTT 的 4～6 倍，網路一抖動 follower 就以為 leader 死了而發起選舉，即使 leader 其實健康；選舉又因延遲高而容易撞票。這是**活性**問題（暫時無法提交寫入，API 卡住），**安全性沒有被破壞**：Raft 仍保證同一 term 最多一個 leader、已提交的資料不會丟。**改善**：(1) 調高參數，例如 heartbeat 約等於 RTT（250～300 ms）、election-timeout 約 RTT 的 10 倍（2500～5000 ms），並確保磁碟 fsync 夠快；(2) 更根本的是別把單一 etcd 叢集橫跨洲際，改成每個區域一個叢集（每個 Kubernetes 叢集各自的 etcd 放在同一區域的三個可用區），跨區域用非同步複寫或聯邦式管理。
3. **問題**：「3 次 ping 沒回應」只能說明「我沒收到」，不能區分主節點當機、主節點卡在長 GC、還是兩者之間網路分割。若主節點其實還活著（例如只是和備援之間斷線，客戶端還連得到它），備援升格後就會出現**兩個主節點同時接受寫入（split brain）**，資料分歧、無法合併。**Raft 的做法**：(1) 成為 leader 必須拿到**過半數**節點的投票，兩個分割區不可能同時過半，所以同一 term 最多一個 leader；(2) 每次選舉遞增 **term**，舊 leader 回來後看到更大的 term 會自動降級，它在舊 term 的請求也會被拒絕；(3) leader 寫入必須複寫到過半才算提交，被隔離的舊 leader 拿不到過半，寫入無法提交。兩節點主備要安全切換，通常需要第三方仲裁（例如 etcd/ZooKeeper 的租約或 witness 節點），並搭配 fencing token。

## 1. 問題：讓一群機器對「一個值」達成一致

最簡單的版本叫 **單一值 Paxos（Single-decree Paxos）**：好幾台機器可能同時提議不同的值（例如「新 leader 是 A」、「新 leader 是 B」），最後**只能選出一個**，而且一旦選出就**永遠不能改**。

要容忍機器當機、訊息遺失、延遲、重複、亂序（但不容忍說謊，那是第 45 堂拜占庭容錯的事）。

## 2. 三種角色

| 角色 | 工作 | 類比 |
|---|---|---|
| **Proposer（提議者）** | 收到客戶端請求後，發起提案、推動大家接受某個值 | 想推法案的議員 |
| **Acceptor（接受者）** | 投票、記住自己承諾過什麼、接受過什麼（**要寫到磁碟**） | 有投票權的議員 |
| **Learner（學習者）** | 得知哪個值被選定，然後拿去用 | 公告結果的書記 |

實務上一台機器通常三個角色都兼。常見部署是 3 或 5 個 acceptor。

## 3. 核心概念：多數派（quorum）一定重疊

一個值被「**選定（chosen）**」= 被**過半數** acceptor 接受。

為什麼是過半？因為**任兩個過半集合一定至少有一個共同成員**。5 台機器裡，{A,B,C} 和 {C,D,E} 共享 C。這個重疊的成員就是「傳話的人」：後來的提案者一定會從它那裡聽說前面已經接受過什麼值，進而不會選出不同的值。

這也是為什麼 5 台能容忍 2 台掛掉（剩 3 台仍過半），4 台卻也只能容忍 1 台，**偶數台通常不划算**。

## 4. 提案編號：用「更大的號碼」排序一切

每個提案帶一個全域唯一、可比大小的**提案編號 n**。常見做法：`(輪次, 節點ID)`，例如 `(5, B)` > `(5, A)` > `(4, C)`。這就像第 39 堂的 Lamport 時間戳加節點 ID 打破平手。

編號的用途：acceptor 只理會「比它承諾過的更大」的提案，**舊提案自動失效**。這就是 Raft 裡 term、ZooKeeper 裡 epoch、以及 fencing token 的同一個想法。

## 5. 兩階段協議

### 第一階段：Prepare / Promise（先佔位、問歷史）

1. Proposer 選一個新編號 n，向（至少過半的）acceptor 送 **Prepare(n)**。
2. Acceptor 收到 Prepare(n)：
   - 若 n **大於**它承諾過的任何編號 → 承諾「以後不再接受編號小於 n 的提案」，回 **Promise(n, 我之前接受過的 (編號, 值)，若有)**。
   - 否則忽略或回拒絕。

### 第二階段：Accept / Accepted（真正投票）

3. Proposer 收到**過半**的 Promise 後決定要提議的值 v：
   - **若任何 Promise 帶回了「已接受過的值」→ v 必須是其中編號最大的那個值**（不能用自己想要的值！）
   - 若都沒有 → v 才可以是自己想要的值。
4. 送 **Accept(n, v)** 給 acceptor。
5. Acceptor 若沒有承諾過比 n 更大的編號 → 接受 (n, v)，寫磁碟，回 **Accepted**，並通知 learner。
6. 過半 acceptor 接受了 (n, v) → **v 被選定**。

```mermaid
sequenceDiagram
    participant P as Proposer
    participant A1 as Acceptor 1
    participant A2 as Acceptor 2
    participant A3 as Acceptor 3
    P->>A1: Prepare(n=5)
    P->>A2: Prepare(n=5)
    P->>A3: Prepare(n=5)
    A1-->>P: Promise(5, 無)
    A2-->>P: Promise(5, 已接受 (3,"X"))
    Note over P: 過半回覆，且有人接受過 "X"<br/>→ 只能提議 "X"
    P->>A1: Accept(5, "X")
    P->>A2: Accept(5, "X")
    A1-->>P: Accepted
    A2-->>P: Accepted
    Note over P,A2: 過半接受 → "X" 被選定
```

**關鍵直覺**：第 3 步那條「必須沿用已接受過的最大編號值」的規則，是 Paxos 安全性的全部祕密。它保證：一旦某個值可能已被選定，之後任何更大編號的提案都只會再推同一個值。**提案者不是在「投自己的票」，而是在「把可能已經存在的決定延續下去」。**

## 6. 一個衝突的小例子

3 個 acceptor：A1、A2、A3。兩個 proposer P1、P2 同時想提議「X」和「Y」。

1. P1 送 Prepare(1)，A1、A2 回 Promise(1, 無)。
2. P1 送 Accept(1, "X")，只有 A1 收到並接受，送 A2 的訊息延遲了。
3. P2 送 Prepare(2) 給 A2、A3，兩者回 Promise(2, 無)（A2 還沒接受任何值），並承諾不再接受編號 < 2 的提案。
4. P1 遲到的 Accept(1, "X") 抵達 A2 → **被拒**（A2 已承諾 2）。
5. P2 沒聽說任何已接受值，送 Accept(2, "Y") → A2、A3 接受 → **"Y" 被選定**。
6. A1 雖然接受過 "X"，但 "X" 只有 1 票，從未被選定，沒關係。

如果第 3 步 P2 的 Prepare 剛好問到了 A1（例如問 A1、A3），它會在 Promise 中看到 (1,"X")，就**只能提議 "X"**，結果選定 "X"。無論哪條路，**最後只會選出一個值**。

## 7. 活性問題：dueling proposers（決鬥的提議者）

兩個 proposer 可能互相搶：

- P1 Prepare(1) 成功 → 還沒 Accept，P2 Prepare(2) 搶走承諾 → P1 的 Accept(1) 被拒 → P1 改 Prepare(3) → P2 的 Accept(2) 被拒 → P2 改 Prepare(4)……

**永遠沒有值被選定**，但也**永遠不會選出兩個值**。這正是 FLP 在現實中的樣子：安全性沒事，活性卡住。

解法（都是上一堂提過的逃生門）：
- **選一個 distinguished proposer（leader）**，只有它發提案。
- **隨機退避**：被拒後等一段隨機時間再試（就像 Raft 的隨機選舉逾時、乙太網路的指數退避）。

## 8. Multi-Paxos：從「一個值」到「一串 log」

真實系統要的不是一個值，而是一整串命令（複寫狀態機：每個節點按同樣順序執行同樣的命令，就得到同樣的狀態，例如資料庫的 WAL，第 26 堂）。

**Multi-Paxos** = 每個 log 位置（slot）各跑一次 Paxos，加上優化：
- 選出一個穩定 leader 後，它對**所有後續 slot 一次做完第一階段**（Prepare 一次涵蓋所有未來位置）。
- 之後每個新命令只要**一輪 Accept**（1 次 RTT）就能提交。
- leader 掛了，新 leader 用更大編號重新 Prepare，把舊 leader 可能留下的「半選定」值補完。

```mermaid
flowchart LR
    C[客戶端] -->|寫入 cmd| L[Leader / Proposer]
    L -->|Accept slot=7| F1[Acceptor 2]
    L -->|Accept slot=7| F2[Acceptor 3]
    F1 -->|Accepted| L
    F2 -->|Accepted| L
    L -->|過半 → 已提交，套用到狀態機| S[(狀態機)]
    L -->|回應| C
```

這已經非常像 Raft 了。差別是 Lamport 的論文沒有詳細規定 leader 選舉、log 空洞、成員變更怎麼做，每家實作各自發明，所以 Google 的 Chubby 團隊寫了著名的〈Paxos Made Live〉抱怨「論文和實際系統之間有巨大鴻溝」。Raft（2014）的動機正是**把 Multi-Paxos 規定得清楚、好懂、好實作**。

## 9. 連結你熟悉的實務

- **Go / C# 實作直覺**：acceptor 的狀態只有三個欄位：`promisedN`、`acceptedN`、`acceptedValue`。**每次改動都必須先 fsync 再回覆**，否則重開機後忘了自己承諾過什麼，安全性就破功（跟第 26 堂 WAL 一樣的紀律）。在 Go 用 `file.Sync()`、C# 用 `FileStream.Flush(true)`。
- **Cassandra 的 LWT**：`INSERT ... IF NOT EXISTS`、`UPDATE ... IF balance = 100` 背後就是 Paxos，要 4 次來回（prepare/promise、read、propose/accept、commit），所以比普通寫入慢很多，官方建議少用。
- **Google Spanner**：每個分片（split）是一個 Paxos group，跨分片再疊 2PC（第 36 堂）。這是「共識解決 2PC 協調者單點問題」的經典組合：協調者本身是一個 Paxos group，不會因單機掛掉而卡住。
- **Azure Storage、Service Fabric、Neo4j 叢集**：內部都用 Paxos 類協定複寫。
- **Docker Swarm / Kubernetes（etcd）**：用的是 Raft，下兩堂會看到它就是「有固定規則的 Multi-Paxos」，同樣的過半投票、同樣的「更大編號（term）勝出」。
- **雲端選主的日常版本**：你在 Azure Blob lease 或 DynamoDB 條件寫入（`ConditionExpression attribute_not_exists`）做「只有一個 worker 當 leader」，本質上是把共識外包給一個已經用 Paxos 保證一致的服務。

## 10. 常見誤解

| 誤解 | 正確理解 |
|---|---|
| 「Paxos 保證一定能選出值」 | 只保證**不會選出兩個值**；dueling proposers 時可能一直選不出（FLP） |
| 「proposer 收到 Promise 後就提議自己的值」 | 若任何 Promise 帶回已接受值，必須沿用其中**編號最大的那個** |
| 「被某個 acceptor 接受就是選定了」 | 要**過半**接受才算選定；單一 acceptor 接受的值可能被覆蓋 |
| 「acceptor 狀態放記憶體就好」 | 必須持久化，否則重啟後可能違背承諾，選出兩個值 |
| 「Paxos 和 Raft 是完全不同的東西」 | Raft 本質上是規則更明確的 Multi-Paxos，安全性靠同樣的過半重疊與編號 |

## 11. 一句話總結

**Paxos 用「過半數一定重疊」加上「更大編號作廢舊提案、新提案必須沿用可能已選定的值」，保證一群會當機、訊息會延遲的機器永遠只選出一個值；它在網路不穩時可能卡住，但絕不出錯，而 Multi-Paxos 選出穩定 leader 後，每筆命令只要一輪往返就能提交。**

## 12. 小測驗

1. 5 個 acceptor（A1～A5）。A1、A2 已接受 (n=3, "X")，A3 已接受 (n=4, "Y")，A4、A5 什麼都沒接受。新的 proposer 用 n=5 送 Prepare，收到 A2、A3、A4 的 Promise。它在第二階段必須提議哪個值？為什麼？此時 "X" 有沒有被選定過？
2. 同事寫 Go 版 acceptor 時，為了效能把 `promisedN`、`acceptedN`、`acceptedValue` 只放在記憶體的 struct 裡，回覆後才非同步寫磁碟。描述一個「機器重啟後選出兩個不同值」的情境。
3. 為什麼 Multi-Paxos 選出穩定 leader 後，每個新命令只要一輪 Accept 就能提交，而單一值 Paxos 每次都要兩輪？如果有兩個節點都以為自己是 leader，會不會出錯？會發生什麼？

<details><summary>參考答案</summary>

1. **必須提議 "Y"**。收到的 Promise 裡，A2 帶回 (3,"X")、A3 帶回 (4,"Y")、A4 沒有，規則是沿用**編號最大**的已接受值 → (4,"Y")。**"X" 從未被選定**：它只有 A1、A2 兩票，沒有過半（5 台要 3 票）。而且編號 4 的 proposer 能拿到 Promise 並發出 Accept(4,"Y")，代表它在第一階段問過的過半集合中沒有看到 "X" 被過半接受的跡象；過半重疊保證了若 "X" 真的已被選定，編號 4 的 proposer 一定會看到並沿用 "X"。
2. **情境**：A1 回了 Promise(n=5)（承諾不接受 < 5），但還沒寫進磁碟就當機重開，記憶體裡的承諾消失。接著舊 proposer 遲到的 Accept(4,"Y") 抵達，A1 以為自己沒承諾過任何事就接受了，於是 "Y" 可能湊到過半（A1 + 另一台）被選定；同時 n=5 的 proposer 依據它在 Promise 中看到的（當時沒有 "Y"）提議 "X"，也湊到過半 → **兩個值都被選定**。同理，已接受的值若遺失，後續 proposer 在 Promise 中就看不到它，可能推出不同的值。**修正**：每次改變 promisedN / accepted 都必須先 fsync（Go 的 `file.Sync()`）再回覆，可以批次 fsync 攤銷成本（group commit），但不能「先回覆再寫」。
3. **為什麼一輪就夠**：第一階段的作用是「搶到編號 + 問出可能已選定的值」。穩定 leader 用一個編號 n 對**所有未來的 slot** 一次做完 Prepare，acceptor 承諾後，之後每個新 slot 都還沒有人接受過值，所以 leader 可以直接 Accept(n, slot, cmd)，1 次 RTT 就提交。**兩個 leader 不會出錯**：舊 leader 編號較小，新 leader 的 Prepare 讓過半 acceptor 承諾了更大編號，舊 leader 的 Accept 會被拒，無法湊到過半，所以不會提交出矛盾的命令；新 leader 也會沿用舊 leader 可能已選定的值。**代價是活性**：兩者可能互相用更大編號搶，造成 dueling、暫時沒有命令被提交（延遲飆高），直到其中一個退讓（靠逾時、隨機退避或租約）。

</details>
