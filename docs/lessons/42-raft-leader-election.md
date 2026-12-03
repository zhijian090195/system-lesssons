# 第 42 堂：Raft 選主（Leader Election）

> **位置**：第四部分「共識層」的第六堂。上一堂的 Paxos 證明了「過半重疊 + 更大編號勝出」就能讓一群機器只選出一個值，但論文沒說清楚 leader 怎麼選、日誌怎麼排。**Raft（2014）把 Multi-Paxos 規定成一套好懂、好實作的規則**，你每天用的 Kubernetes（etcd）、Docker Swarm、Consul、CockroachDB、TiKV 都靠它。Raft 把共識拆成三塊：**選主**（這堂）、**日誌複寫**與**安全性**（下一堂）。

## 0. 先公布第 41 堂測驗答案

1. **必須提議 "Y"**。收到的 Promise 裡，A2 帶回 (3,"X")、A3 帶回 (4,"Y")、A4 沒有，規則是沿用**編號最大**的已接受值 → (4,"Y")。**"X" 從未被選定**：它只有 A1、A2 兩票，沒有過半（5 台要 3 票）。編號 4 的 proposer 能拿到過半 Promise 並發出 Accept(4,"Y")，代表它問過的過半集合裡沒看到 "X" 被選定的跡象；過半重疊保證若 "X" 真的已被選定，編號 4 的 proposer 一定會看到並沿用 "X"。
2. **情境**：A1 回了 Promise(n=5)（承諾不接受 < 5），但還沒寫進磁碟就當機重開，記憶體裡的承諾消失。接著遲到的 Accept(4,"Y") 抵達，A1 以為自己沒承諾過就接受了，"Y" 湊到過半被選定；同時 n=5 的 proposer 依它看到的 Promise（當時沒有 "Y"）提議 "X"，也湊到過半 → **兩個值都被選定**。已接受的值遺失也一樣危險。**修正**：每次改動 promisedN / accepted 都必須先 fsync（Go 的 `file.Sync()`）再回覆；可以用 group commit 攤銷成本，但不能「先回覆再寫」。
3. **為什麼一輪就夠**：第一階段的作用是「搶到編號 + 問出可能已選定的值」。穩定 leader 用一個編號 n 對**所有未來的 slot** 一次做完 Prepare，之後每個新 slot 都還沒人接受過值，所以直接 Accept(n, slot, cmd)，1 次 RTT 就提交。**兩個 leader 不會出錯**：新 leader 的 Prepare 讓過半 acceptor 承諾了更大編號，舊 leader 的 Accept 會被拒、湊不到過半，不會提交矛盾命令。**代價是活性**：兩者互相用更大編號搶（dueling），暫時沒有命令能提交，直到其中一個退讓（逾時、隨機退避或租約）。

## 1. Raft 的設計哲學：先選一個老大

Paxos 允許任何人隨時提議，所以要處理「大家同時搶」的混亂。Raft 反過來：

> **任何時刻最多只有一個 leader，所有寫入都只經過它。**

這叫 **strong leader**。leader 決定日誌順序、推給 follower，其他人只負責投票和複寫。問題就縮小成兩件事：**怎麼安全地選出 leader**、**leader 死了怎麼快速換人**。

## 2. 三種狀態

| 狀態 | 做什麼 |
|---|---|
| **Follower（追隨者）** | 被動。回應 leader 的心跳（AppendEntries）和 candidate 的拉票（RequestVote）。開機時大家都是 follower |
| **Candidate（候選人）** | 太久沒聽到 leader 的聲音，自己出來選 |
| **Leader（領導者）** | 處理所有客戶端寫入，定期發心跳壓住其他人的選舉衝動 |

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: 選舉逾時（沒收到心跳）
    Candidate --> Candidate: 逾時仍沒選出 → term+1 重選
    Candidate --> Leader: 拿到過半票
    Candidate --> Follower: 發現更大 term 或已有 leader
    Leader --> Follower: 發現更大 term
```

## 3. Term：Raft 的邏輯時鐘

**Term（任期）** 是一個只增不減的整數，等同 Paxos 的提案編號、也是第 39 堂邏輯時鐘的精神。

- 每次選舉開始，candidate 把 term +1。
- **每個 term 最多一個 leader**（可能 0 個：選票分裂時）。
- **所有訊息都帶 term**。規則只有兩條，卻是整個 Raft 的骨幹：
  1. 收到**比自己大**的 term → 立刻更新自己的 term，並退回 follower（就算你是 leader）。
  2. 收到**比自己小**的 term → 拒絕這個請求（它來自過時的世界）。

這就是第 37、40 堂講的「舊 leader 回來後不能亂寫」的解法：它一說話就暴露自己的舊 term，被拒絕，然後看到新 term 自動降級。term 和第 37 堂提過的 **fencing token** 是同一個概念。

## 4. 選舉流程

**觸發**：follower 在 **election timeout**（例如 150～300 ms 之間隨機）內沒收到 leader 心跳，就認定 leader 可能死了。

**candidate 做三件事**：
1. `currentTerm++`，狀態變 candidate。
2. **投自己一票**（`votedFor = self`），**持久化到磁碟**。
3. 平行對所有節點發 `RequestVote(term, candidateId, lastLogIndex, lastLogTerm)`。

**投票者的規則**（重點）：
- 請求的 term < 我的 term → 拒絕。
- 這個 term 我**已經投給別人** → 拒絕（**一個 term 一張票，先到先得**）。
- candidate 的日誌**沒有我新** → 拒絕（「新」的定義：最後一筆的 term 較大，或 term 相同但 index 較長。這條保證新 leader 一定擁有所有已提交的資料，下一堂細講）。
- 否則投給它，**先把 `currentTerm` 和 `votedFor` 寫入磁碟再回覆**，並重設自己的選舉計時器。

**結果三選一**：
- 拿到**過半**票 → 成為 leader，立刻發心跳宣告主權。
- 收到別人的 AppendEntries，且對方 term ≥ 自己 → 承認對方，退回 follower。
- 逾時都沒結果（選票分裂）→ term 再 +1，重新選。

### 一個 5 節點的例子

```mermaid
sequenceDiagram
    participant S1 as S1 (leader, term 3)
    participant S2
    participant S3
    participant S4
    participant S5
    Note over S1: 當機
    Note over S3: 逾時 210ms，最先醒來<br/>term=4，投自己
    S3->>S2: RequestVote(term 4)
    S3->>S4: RequestVote(term 4)
    S3->>S5: RequestVote(term 4)
    S2-->>S3: 同意（term 4 還沒投過）
    S4-->>S3: 同意
    Note over S3: 3 票（含自己）≥ 過半 → Leader
    S3->>S2: AppendEntries 心跳(term 4)
    S3->>S4: 心跳
    S3->>S5: 心跳
    Note over S5: 重設計時器，乖乖當 follower
```

S1 之後重開機回來，還以為自己是 term 3 的 leader，發出的心跳帶 term 3，被大家拒絕；它收到回覆中的 term 4，立刻降為 follower。**整個過程沒有任何人需要知道「S1 到底死了沒」**，這正是 FLP 下的生存之道：用 term 和多數決，讓「誤判」不會造成錯誤，只會造成一點延遲。

## 5. 為什麼同一個 term 不可能有兩個 leader？

兩個理由疊起來：
1. **每個節點在一個 term 只投一票**（而且寫在磁碟上，重開機也不會忘）。
2. **當選需要過半**，任兩個過半集合必有交集（上一堂的核心）。

若 A、B 在 term 7 都當選，它們的選民集合一定有共同成員 X，X 就在 term 7 投了兩票，矛盾。所以 **Election Safety** 成立。

注意：**不同 term 可以短暫同時存在兩個「自以為是 leader」的節點**（例如網路分割的舊 leader）。但舊 leader 拿不到過半複寫，它的寫入提交不了（下一堂），所以不會出錯。

## 6. 隨機逾時：解決選票分裂

如果大家逾時時間都一樣，leader 一死，所有 follower **同時**變 candidate、各投自己一票，誰都拿不到過半，然後同時逾時、再同時重選……這就是活鎖（第 9 堂）。

Raft 的解法樸素到好笑：**每個節點的 election timeout 在一個區間內隨機挑**（例如 150～300 ms），每次重設時重抽。最先醒來的那個通常能在別人醒來前拿到多數票。論文實驗顯示這樣幾乎總能在一兩輪內選出 leader。

這跟乙太網路 CSMA/CD 的隨機退避（第 14 堂）、你在 C#/Go 重試時加的 **jitter** 是同一招：**用隨機打破對稱**。FLP 說確定性演算法無法保證終止，Raft 就用隨機逾時讓「永遠選不出來」的機率趨近於 0。

## 7. 時間參數的黃金法則

Raft 的安全性**完全不依賴時間**，但活性依賴：

```
broadcastTime  ≪  electionTimeout  ≪  MTBF
(一次 RPC+fsync)   (選舉逾時)          (平均故障間隔)
   0.5～20 ms        150 ms～數秒          數月
```

- electionTimeout 太短 → 網路一抖動就誤判，**一直在選舉**，寫入卡住（第 40 堂測驗第 2 題的 etcd 情境）。
- electionTimeout 太長 → leader 真的死了要等很久才換人，停機時間變長。

**etcd 實務**：預設 `--heartbeat-interval=100`（ms）、`--election-timeout=1000`（ms）。官方建議 heartbeat 約等於節點間 RTT，election timeout 至少是 RTT 的 10 倍。**磁碟 fsync 慢也會拖垮心跳**，所以 etcd 要放 SSD，監控 `wal_fsync_duration_seconds`。

## 8. 實務上的兩個加強：PreVote 與 CheckQuorum

原版 Raft 有個煩人的問題：一個被網路隔離的節點 S5 會一直逾時、一直把 term 加上去（term 50、51、52…）。網路恢復後，它帶著超大的 term 回來，**leader 一看到更大 term 就被迫下台**，整個叢集白白重選一次。

- **PreVote（預投票）**：candidate 正式加 term 之前，先問一輪「如果我參選，你們會投我嗎？」。follower 只有在**自己也很久沒聽到 leader** 時才說好。被隔離的 S5 拿不到多數預投票，就不會加 term，也不會干擾。etcd、TiKV、Consul 都預設開啟。
- **CheckQuorum**：leader 定期檢查自己最近有沒有收到過半 follower 的回應；沒有就主動下台。避免被隔離在少數派的舊 leader 一直以為自己還是老大、繼續服務讀請求。

再加上 **leader lease**（租約），leader 可以在租約內直接回答讀請求而不必每次確認多數，這是 etcd 線性一致讀（第 47 堂）的優化基礎。

## 9. 用 Go 寫出選舉的骨架

```go
type Node struct {
    mu          sync.Mutex
    state       State // Follower / Candidate / Leader
    currentTerm int   // 必須持久化
    votedFor    int   // 必須持久化，-1 表示沒投
    resetCh     chan struct{}
}

func (n *Node) runFollower() {
    timeout := 150*time.Millisecond + time.Duration(rand.Intn(150))*time.Millisecond
    select {
    case <-n.resetCh:          // 收到心跳或投了票 → 重來
    case <-time.After(timeout):
        n.startElection()      // 太久沒聲音 → 參選
    }
}

func (n *Node) HandleRequestVote(req VoteReq) VoteResp {
    n.mu.Lock(); defer n.mu.Unlock()
    if req.Term < n.currentTerm {
        return VoteResp{Term: n.currentTerm, Granted: false}
    }
    if req.Term > n.currentTerm {          // 看到更大 term：更新並降級
        n.currentTerm, n.votedFor, n.state = req.Term, -1, Follower
    }
    if (n.votedFor == -1 || n.votedFor == req.CandidateID) && n.logUpToDate(req) {
        n.votedFor = req.CandidateID
        n.persist()                          // 先 fsync 再回覆！
        n.resetCh <- struct{}{}
        return VoteResp{Term: n.currentTerm, Granted: true}
    }
    return VoteResp{Term: n.currentTerm, Granted: false}
}
```

這裡用到你熟的 Go 元件：`select` + `time.After` 當計時器、`sync.Mutex` 保護狀態（第 8 堂）。想練手的話，MIT 6.5840 的 Lab 3A 就是用 Go 實作這段，hashicorp/raft 與 etcd-io/raft 是兩個可以對照閱讀的產品級實作。C# 端可參考 DotNext.Net.Cluster 的 Raft 實作。

## 10. 連結你熟悉的實務

- **Kubernetes**：控制平面所有狀態都在 etcd；etcd 的 leader 處理所有寫入。`etcdctl endpoint status -w table` 可以看到 `IS LEADER`、`RAFT TERM` 欄位，term 一直跳就代表選舉不穩。
- **為什麼 etcd / Swarm manager 要 3 或 5 台**：過半才能選主。3 台容忍 1 台故障，5 台容忍 2 台；**4 台跟 3 台一樣只容忍 1 台**（過半是 3），還多一台要同步，所以都用奇數。
- **Kubernetes 自己的 leader election**：kube-controller-manager、kube-scheduler 多副本時用 Lease 物件（存在 etcd）選主；你在 C#/Go 寫的 Operator 用 client-go 的 `leaderelection` 套件也是同一套：把「誰是老大」外包給已經用 Raft 保證一致的 etcd。
- **Docker Swarm**：`docker node ls` 顯示的 `Leader` / `Reachable` 就是 Raft 的 leader / follower。manager 掉到剩少數時，Swarm 無法再排程新服務。
- **雲端跨可用區部署**：3 個節點分在 3 個 AZ，任一 AZ 掛掉仍有過半；但若 2 台放同一個 AZ，那個 AZ 一掛就失去多數。

## 11. 常見誤解

| 誤解 | 正確理解 |
|---|---|
| 「leader 死了大家會立刻知道」 | 沒人知道，只是**太久沒心跳**就自己參選；誤判也沒關係，term 會收拾 |
| 「任何時刻最多一個 leader」 | 是**每個 term** 最多一個；舊 term 的 leader 可能短暫還活著，但提交不了寫入 |
| 「投票給最先問我的人就好」 | 還要檢查 candidate 的日誌**至少跟我一樣新**，否則可能選出缺資料的 leader |
| 「逾時設短一點切換比較快」 | 太短會一直誤判、一直選舉，寫入反而卡住 |
| 「4 台比 3 台更可靠」 | 容錯一樣（都只能掛 1 台），用奇數 |
| 「currentTerm、votedFor 放記憶體即可」 | 必須持久化，否則重開機後同一 term 可能投兩票，選出兩個 leader |

## 12. 一句話總結

**Raft 用「每個 term 一人一票、過半當選、看到更大 term 就降級」保證同一任期只有一個 leader，再用隨機選舉逾時打破選票分裂；安全性不依賴時間，時間參數只決定換主有多快、多穩。**

## 13. 小測驗

1. 5 節點叢集，目前 term 是 6。S2 和 S4 幾乎同時逾時，都變成 term 7 的 candidate。S1、S3 投給 S2，S5 投給 S4。結果是什麼？接下來會發生什麼？如果 S1 在投完票後立刻重開機且 `votedFor` 沒有持久化，可能出現什麼問題？
2. 3 節點 etcd 叢集，S3 被網路隔離 10 分鐘。在**沒有 PreVote** 的情況下，網路恢復那一刻會發生什麼？對 Kubernetes API 有什麼影響？PreVote 如何避免？
3. 你的團隊想把 etcd 從 3 台擴成 4 台「提高可用性」，並把其中 2 台放在同一個可用區。請指出這個設計的兩個問題，並給出更好的配置。

<details><summary>參考答案</summary>

1. **S2 成為 term 7 的 leader**：S2 拿到 S1、S3 加自己共 3 票 = 過半（5 台要 3 票），**S2 當選**；S4 只有自己加 S5 共 2 票，落選。S2 立刻發心跳，S4 看到 term 7 的 leader 就退回 follower。（若票數分成 2:2:1 都沒過半，就等隨機逾時後 term 8 重選。）**若 votedFor 沒持久化**：S1 重開後忘記自己在 term 7 投過 S2，S4 重送 RequestVote 時 S1 又投給 S4，S4 也湊到 3 票（S4、S5、S1）→ **同一個 term 7 出現兩個 leader**，破壞 Election Safety，可能提交出矛盾的日誌。
2. **沒有 PreVote**：S3 每次逾時都把 term +1，10 分鐘後 term 可能比叢集大幾千。恢復時它的 RequestVote 帶著超大 term，leader 和另一台看到更大 term 就**被迫降級**；而 S3 日誌落後，拿不到票，叢集要重新選舉一次（term 再拉高）才恢復。期間沒有 leader，**Kubernetes API 寫入（建立 Pod、更新 Deployment）會短暫卡住或逾時**。**PreVote**：S3 正式參選前先問「你們會投我嗎？」，另兩台還持續收到 leader 心跳，回答「不會」，S3 就不加 term，恢復後安靜地當 follower 追上日誌。
3. **問題一**：4 台的過半是 3，只容忍 1 台故障，跟 3 台一樣，卻多一台要複寫（寫入延遲更高），還多一個故障點。**問題二**：2 台在同一個 AZ，那個 AZ 一掛就剩 2/4，失去過半，整個叢集不能寫。**更好的配置**：用 **3 台分散在 3 個 AZ**（容忍 1 台或 1 個 AZ 故障），要更高容錯就 **5 台分散在 3 個以上 AZ**（例如 2+2+1，任一 AZ 掛掉仍剩 ≥3）。同時確保 AZ 間 RTT 低、磁碟用 SSD，並依 RTT 調 heartbeat / election-timeout。

</details>
