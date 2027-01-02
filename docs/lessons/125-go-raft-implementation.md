# 第 125 堂：用 Go 實作 Raft（MIT 6.5840 lab 思路）

> **整體架構定位**：這是進階第十一組「動手實作組」（121～126）的第五堂，屬於**共識**領域。第 42、43 堂講了 Raft 的選主與日誌複寫理論，第 44 堂看了 etcd 實務。這堂照著 MIT 6.5840（舊稱 6.824）Lab 3 的路線，用 Go 從零寫出一個能過測試的 Raft：選主 → 日誌複寫 → 持久化 → 快照。上一堂的 KV 引擎是「單機不掉資料」，這堂要做到「多台機器對同一份日誌達成一致」。

---

## 零、先公布第 124 堂小測驗答案

1. **崩潰題**：(a) 已經回覆「成功」的寫入可能還在 bufio 或 page cache 裡，斷電就會丟掉最多約 10ms 的資料。使用者以為寫進去了，其實沒有，違反 ACID 的 **D（Durability，持久性）**。正確的 group commit 是「多筆一起 fsync，fsync 完成後才一起回覆」，而不是先回覆再 fsync。(b) 靠每筆紀錄的 **CRC 和長度**：`io.ReadFull` 讀不滿 header 或 key/value，或者算出來的 CRC 對不上，就代表這是斷電時寫到一半的紀錄，停在它的前一筆。最好順便把檔案 truncate 到這個位置，之後的追加才不會接在垃圾後面。
2. **墓碑復活題**：`Get(a)` 會回傳 **`v1`**，已經刪掉的資料「復活」了。因為墓碑消失後，查詢一路往下找，會在更舊的 SST-1 找到 `v1`。只有在**這次合併的輸出已經是這個 key 最舊的一層**（所有可能含有 `a` 舊版本、key 範圍重疊的更舊檔案都參與了合併，也就是合併到最底層），而且沒有仍在使用的快照需要看到舊版本時，才可以安全丟掉墓碑。
3. **估算題**：(a) 10 GB ÷ 4 MB ≈ 2560 個 flush 檔。每級大小是上一級的 4 倍：4 MB → 16 MB → 64 MB → 256 MB → 1 GB → 4 GB，所以 L0 之上約 **5～6 級**（4^5=1024、4^6=4096，2560 介於兩者之間）。(b) 每筆資料：寫 WAL 1 次 + flush 1 次 + 每往上一級合併 1 次（約 5～6 次），合計約 **7～8 次**寫放大。這就是 size-tiered「寫放大小」的意思，leveled 通常是 10～30 倍。(c) 每個 SST 先查 bloom filter，1% 誤判才真的讀檔：8 × 0.01 = **平均 0.08 次**真正的 SST 讀取。

---

## 一、我們要做什麼

MIT 的 lab 給你一個框架：一個模擬網路 `labrpc`（可以隨機丟包、延遲、斷線、分區），一個假磁碟 `Persister`，還有一整套測試。你要實作的介面只有這幾個：

```go
func Make(peers []*labrpc.ClientEnd, me int,
	persister *Persister, applyCh chan ApplyMsg) *Raft

func (rf *Raft) Start(command any) (index int, term int, isLeader bool)
func (rf *Raft) GetState() (term int, isLeader bool)
func (rf *Raft) Snapshot(index int, snapshot []byte)
```

- `Start`：上層服務（例如 KV server）交一個指令進來。只有 leader 會接受，**馬上回傳**，不等 commit。
- `applyCh`：指令一旦 commit，Raft 就把 `ApplyMsg{CommandValid: true, Command, CommandIndex}` 依序送進這個 channel，上層收到後才執行。

```mermaid
flowchart LR
  C[Client] --> K1[KV server 1<br/>leader]
  K1 -- Start(cmd) --> R1[Raft 1]
  R1 -- AppendEntries --> R2[Raft 2]
  R1 -- AppendEntries --> R3[Raft 3]
  R1 -- 過半數複寫後 commit --> A1[applyCh]
  R2 --> A2[applyCh]
  R3 --> A3[applyCh]
  A1 --> K1
```

---

## 二、狀態：直接照論文 Figure 2 抄

Raft 論文的 Figure 2 是整個 lab 的聖經。MIT 助教的建議是：**一個字一個字照做，不要自作聰明**。

```go
type Role int
const (Follower Role = iota; Candidate; Leader)

type Entry struct {
	Term    int
	Command any
}

type Raft struct {
	mu        sync.Mutex
	peers     []*labrpc.ClientEnd
	persister *Persister
	me        int
	applyCh   chan ApplyMsg
	applyCond *sync.Cond

	// 持久化狀態（改了就要 persist）
	currentTerm int
	votedFor    int     // -1 表示這個 term 還沒投
	log         []Entry // log[0] 是哨兵（dummy），讓索引從 1 開始

	// 揮發性狀態
	role        Role
	commitIndex int
	lastApplied int
	lastHeard   time.Time // 最後一次收到合法 leader 或投出票的時間

	// leader 專用（每次當選時重設）
	nextIndex  []int
	matchIndex []int
}
```

在 `log[0]` 放一個 `Entry{Term: 0}` 哨兵，之後 `prevLogIndex = 0` 的比對就不用特判。到快照那一節，這個哨兵會改存「快照最後一筆的 index 和 term」。

---

## 三、選主：ticker + 隨機逾時

每個節點跑一個 goroutine 當鬧鐘。follower 太久沒聽到 leader 的消息，就自己跳出來選：

```go
func (rf *Raft) ticker() {
	for !rf.killed() {
		timeout := time.Duration(300+rand.Intn(300)) * time.Millisecond
		time.Sleep(50 * time.Millisecond)
		rf.mu.Lock()
		if rf.role != Leader && time.Since(rf.lastHeard) > timeout {
			rf.startElection()
		}
		rf.mu.Unlock()
	}
}

func (rf *Raft) startElection() { // 呼叫時已持有 rf.mu
	rf.role = Candidate
	rf.currentTerm++
	rf.votedFor = rf.me
	rf.persist()
	rf.lastHeard = time.Now()
	term := rf.currentTerm
	args := RequestVoteArgs{term, rf.me, rf.lastIndex(), rf.lastTerm()}
	votes := 1
	for i := range rf.peers {
		if i == rf.me { continue }
		go func(i int) {
			var reply RequestVoteReply
			if !rf.peers[i].Call("Raft.RequestVote", &args, &reply) { return }
			rf.mu.Lock()
			defer rf.mu.Unlock()
			if reply.Term > rf.currentTerm { rf.becomeFollower(reply.Term); return }
			// 回覆可能很晚才到：term 或角色已經變了就當作沒看到
			if rf.role != Candidate || rf.currentTerm != term || !reply.VoteGranted { return }
			votes++
			if votes*2 > len(rf.peers) { rf.becomeLeader() }
		}(i)
	}
}
```

投票端的規則只有兩條：**同一個 term 只投一票**，而且**候選人的日誌至少要和我一樣新**（第 43 堂的「選舉限制」）：

```go
func (rf *Raft) RequestVote(args *RequestVoteArgs, reply *RequestVoteReply) {
	rf.mu.Lock()
	defer rf.mu.Unlock()
	if args.Term > rf.currentTerm { rf.becomeFollower(args.Term) }
	reply.Term = rf.currentTerm
	upToDate := args.LastLogTerm > rf.lastTerm() ||
		(args.LastLogTerm == rf.lastTerm() && args.LastLogIndex >= rf.lastIndex())
	if args.Term == rf.currentTerm &&
		(rf.votedFor == -1 || rf.votedFor == args.CandidateId) && upToDate {
		rf.votedFor = args.CandidateId
		rf.persist()
		rf.lastHeard = time.Now() // 投了票才重設計時器；拒絕投票時不要重設
		reply.VoteGranted = true
	}
}
```

三個新手最常踩的坑：

1. **發 RPC 時還抱著鎖**：`Call` 可能卡好幾百毫秒。抱著鎖等，其他 RPC handler 全部堵住，很容易死結（第 9 堂）。規則是：**先準備好 args，放鎖，再發 RPC；回來重新拿鎖，並檢查世界有沒有變**。
2. **沒檢查過期回覆**：上面的 `rf.currentTerm != term` 就是在擋「上一輪選舉的票」。
3. **逾時設太短**：測試要求每秒最多送約 10 次心跳，所以心跳間隔大約 100ms，選舉逾時要明顯大於它（例如 300～600ms），同時又要能在 5 秒內選出新 leader。

---

## 四、日誌複寫：AppendEntries 與 nextIndex

當選後，leader 把每個 `nextIndex[i]` 設成「自己最後一筆 + 1」（先樂觀假設大家都跟上了），`matchIndex[i]` 設成 0，然後立刻送一輪心跳。心跳就是 entries 為空的 AppendEntries。

```go
func (rf *Raft) AppendEntries(args *AppendEntriesArgs, reply *AppendEntriesReply) {
	rf.mu.Lock()
	defer rf.mu.Unlock()
	reply.Term = rf.currentTerm
	if args.Term < rf.currentTerm { return } // 過期的 leader，拒絕
	rf.becomeFollower(args.Term)             // 同 term 的 candidate 也要退回 follower
	rf.lastHeard = time.Now()

	// 一致性檢查：我在 PrevLogIndex 的那一筆，term 要對得上
	if args.PrevLogIndex > rf.lastIndex() {
		reply.XLen = rf.lastIndex() + 1
		reply.XTerm = -1
		return
	}
	if t := rf.termAt(args.PrevLogIndex); t != args.PrevLogTerm {
		reply.XTerm = t
		reply.XIndex = rf.firstIndexOfTerm(t)
		return
	}
	// 逐筆比對：只有遇到「衝突」才截斷，不能無條件把後面全砍掉
	for i, e := range args.Entries {
		idx := args.PrevLogIndex + 1 + i
		if idx > rf.lastIndex() || rf.termAt(idx) != e.Term {
			rf.log = append(rf.sliceTo(idx), args.Entries[i:]...)
			rf.persist()
			break
		}
	}
	if args.LeaderCommit > rf.commitIndex {
		rf.commitIndex = min(args.LeaderCommit, args.PrevLogIndex+len(args.Entries))
		rf.applyCond.Broadcast()
	}
	reply.Success = true
}
```

為什麼不能無條件截斷？因為網路會**重排**。leader 先送了 [5..8]，又送了 [5..6]，如果 [5..6] 比較晚到，無條件截斷會把已經收下的 7、8 砍掉，而 leader 可能已經把它們算進 commit 了。

### 快速回退（fast backup）

論文的基本版是「失敗就 `nextIndex--`，一次退一格」。落後 1000 筆的 follower 就要來回 1000 次 RPC，lab 的測試會超時。所以 follower 回傳 `XTerm`、`XIndex`、`XLen` 三個提示，leader 一次跳一整個 term：

```go
if reply.XTerm == -1 {
	rf.nextIndex[i] = reply.XLen // follower 的日誌太短
} else if last := rf.lastIndexOfTerm(reply.XTerm); last > 0 {
	rf.nextIndex[i] = last + 1 // 我也有這個 term：從我這個 term 的最後一筆之後開始送
} else {
	rf.nextIndex[i] = reply.XIndex // 我沒有這個 term：跳過 follower 整段這個 term
}
```

### commit 規則：只算當前 term 的日誌

```go
func (rf *Raft) advanceCommit() { // leader，持有鎖
	for n := rf.lastIndex(); n > rf.commitIndex; n-- {
		if rf.termAt(n) != rf.currentTerm { break } // 關鍵！
		cnt := 1
		for i := range rf.peers {
			if i != rf.me && rf.matchIndex[i] >= n { cnt++ }
		}
		if cnt*2 > len(rf.peers) {
			rf.commitIndex = n
			rf.applyCond.Broadcast()
			return
		}
	}
}
```

`termAt(n) != currentTerm` 這行就是論文 Figure 8 的情境：舊 term 的日誌就算已經複寫到過半數，也可能被之後的 leader 覆蓋。所以 leader 只能直接 commit **自己任期內**的日誌；舊的日誌等新日誌 commit 時，順便一起被 commit。也因此新 leader 上任後，通常會先寫一筆 no-op（etcd 就這麼做），才能盡快把之前的日誌 commit 掉。

### applier：一個專門送 applyCh 的 goroutine

```go
func (rf *Raft) applier() {
	rf.mu.Lock()
	defer rf.mu.Unlock()
	for !rf.killed() {
		for rf.lastApplied >= rf.commitIndex { rf.applyCond.Wait() }
		rf.lastApplied++
		msg := ApplyMsg{CommandValid: true,
			Command: rf.entryAt(rf.lastApplied).Command, CommandIndex: rf.lastApplied}
		rf.mu.Unlock()
		rf.applyCh <- msg // 送 channel 時絕對不能抱鎖：上層可能正在呼叫 Start() 拿同一把鎖
		rf.mu.Lock()
	}
}
```

這是 Go 版的 condition variable（第 8 堂），和 C# 的 `Monitor.Wait/PulseAll` 是同一個概念。

---

## 五、持久化：三個欄位，改了就存

只有 `currentTerm`、`votedFor`、`log` 需要持久化，而且必須在**回覆 RPC 之前**存好：

```go
func (rf *Raft) persist() {
	w := new(bytes.Buffer)
	e := labgob.NewEncoder(w)
	e.Encode(rf.currentTerm)
	e.Encode(rf.votedFor)
	e.Encode(rf.log)
	rf.persister.Save(w.Bytes(), rf.persister.ReadSnapshot())
}
```

為什麼 `votedFor` 一定要存？假設節點在 term 5 投給 A，接著當機重啟，忘了自己投過，又投給 B。同一個 term 就可能出現兩個 leader，Raft 的安全性直接破功。這和上一堂的 WAL 一樣：**「承諾」在落盤之後才能對外說出口**。真實系統裡這個 `Save` 要做 fsync（etcd 的 WAL 就是上一堂那種格式）。

---

## 六、快照與日誌壓縮

日誌不能無限長。上層服務定期呼叫 `Snapshot(index, data)`，表示「index 之前的狀態我已經存成快照了」，Raft 就可以把那段日誌丟掉：

- `log[0]` 哨兵改存 `lastIncludedIndex` 和 `lastIncludedTerm`。
- 所有「全域 index ↔ 切片位置」都要經過換算：`pos = index - log[0].Index`。**這是 Lab 3D 最大的 bug 來源**，所以前面的 `termAt`、`entryAt`、`sliceTo` 一開始就要包成函式，不要直接寫 `rf.log[i]`。
- 如果 leader 要送的 `nextIndex[i]` 已經被快照吃掉了，就改送 **InstallSnapshot RPC**，把整份快照傳過去。follower 收下後透過 `applyCh` 送 `SnapshotValid: true` 的訊息給上層。

```mermaid
sequenceDiagram
  participant L as Leader
  participant F as 落後的 Follower
  L->>F: AppendEntries(prev=120)
  F-->>L: 失敗，XLen=40
  Note over L: 40 已經被快照吃掉（快照到 100）
  L->>F: InstallSnapshot(lastIncluded=100, data)
  F-->>L: OK
  L->>F: AppendEntries(prev=100, entries 101..)
```

---

## 七、怎麼測、怎麼 debug

- **`go test -race`**：Go 的 race detector 會抓到「讀 `rf.role` 忘了拿鎖」這種 bug（第 11 堂的記憶體模型）。每次都要開。
- **跑很多次**：Raft 的 bug 常常 1000 次才出現 1 次。社群常用腳本平行跑幾百次，例如 `for i in $(seq 500); do go test -run 3B -race || break; done`。
- **結構化日誌**：每行印出 `[時間][節點][term][角色] 事件`，出錯時把 3 個節點的日誌並排看。MIT 助教推薦的就是這種「彩色分欄」的 debug 輸出。
- **一把大鎖就好**：lab 的建議是整個 Raft 只用一把 `mu`。細粒度鎖帶來的效能在這裡完全不重要，正確性才重要。

### 常見 bug 對照表

| 症狀 | 常見原因 |
|---|---|
| 一直選不出 leader（split vote） | 逾時沒隨機化，或拒絕投票時也重設了計時器 |
| 分區恢復後出現兩個 leader | 收到更大的 term 沒有退回 follower |
| 已 commit 的日誌被覆蓋 | commit 了舊 term 的日誌（忘了 Figure 8 檢查） |
| 日誌被亂砍 | AppendEntries 無條件截斷，沒處理重排 |
| 測試卡住、逾時 | 抱著鎖發 RPC 或送 applyCh |
| 重啟後行為錯亂 | 改了 term 或 votedFor 卻忘了 persist |

---

## 八、和你的日常連起來

- **Go 生態**：lab 寫完後可以去讀 **etcd/raft**（現在叫 `go.etcd.io/raft`）和 **hashicorp/raft**（Consul、Nomad、Vault 在用）。etcd/raft 的設計很特別：它是**純狀態機**，不碰網路也不碰磁碟，由你呼叫 `Ready()` 拿到「要送的訊息、要存的日誌」，自己去送、自己去存。這讓測試變得容易，概念上也正是這堂 lab 的結構。
- **C# / .NET**：有 **DotNext.Net.Cluster** 這類 Raft 實作，可以嵌進 ASP.NET Core 做多節點。寫法和 Go 版差在用 `async/await` 取代 goroutine（第 52 堂），但 Figure 2 的規則一字不變。
- **Docker 實驗**：把你的 Raft 包進一個小 KV 服務，用 `docker compose` 起 3 個節點，再用 `docker network disconnect` 模擬分區，用 `tc qdisc add dev eth0 root netem delay 200ms loss 10%` 模擬爛網路。這基本上就是自己做一個迷你版 **Jepsen**。
- **雲端**：你在 GCP 上用的 Firestore、Spanner（第 63 堂），底層都是 Paxos 系的共識。Kubernetes 的所有狀態存在 etcd 裡，control plane 要 3 或 5 台（奇數），原因就是「過半數」：3 台能容忍掛 1 台，5 台能容忍掛 2 台，4 台和 3 台一樣只能掛 1 台。

---

## 九、小測驗（答案將於下一堂開頭公布）

1. **鎖題**：有人為了「保證一致」，在 `startElection` 裡抱著 `rf.mu` 依序呼叫 `rf.peers[i].Call("Raft.RequestVote", ...)`。3 個節點同時逾時、同時這樣做，會發生什麼事？請說明原因，以及正確寫法的兩個重點。

2. **Figure 8 題**：5 個節點 S1～S5。S1 是 term 2 的 leader，把 index 2 的日誌（term 2）複寫到 S1、S2 後當機。S5 用 S3、S4、S5 的票當選 term 3 的 leader，在 index 2 寫了一筆 term 3 的日誌，還沒送出就當機。S1 重啟，當選 term 4 的 leader，把 index 2（term 2）複寫到 S3，現在有 3 台（過半數）擁有它。(a) S1 這時能不能把 index 2 標記為 committed？(b) 如果能，接下來可能發生什麼壞事？(c) 正確做法是什麼？

3. **持久化題**：如果你為了效能，把 `persist()` 改成「每 100ms 批次存一次」，而不是每次修改都立刻存。請舉一個具體的當機時序，說明這會如何讓同一個 term 出現兩個 leader，或讓已 commit 的日誌遺失。


<details><summary>參考答案</summary>

1. **鎖題**：3 個節點各自抱著自己的 `rf.mu` 去呼叫別人的 `RequestVote`，對方的 handler 也要拿 `rf.mu`，但那把鎖正被對方抱著、在等回應，3 台互相等待，形成**死結**。依序呼叫也會讓一台慢機器拖住整個選舉。正確寫法：(a) 在鎖內複製好參數，放掉鎖之後，每個 peer 開一個 goroutine 平行送 RPC；(b) 收到回覆時重新拿鎖，先檢查 `currentTerm` 和角色有沒有變，變了就丟掉過期的回覆，沒變才計票。
2. **Figure 8 題**：(a) **不能**。不能只靠副本數 commit 舊 term 的日誌。(b) S1 標記 committed 後當機，S5 的最後一筆是 term 3，比 S2～S4 的 term 2 新，可以當選 term 5 的 leader，把 index 2 覆蓋成 term 3 的日誌，已 commit 的資料就不見了。(c) leader 只用計算副本數的方式 commit **目前 term** 的日誌：先把一筆 term 4 的日誌（常是當選後寫的 no-op）複寫到過半數，它一 commit，index 2 就間接 commit，S5 也不可能再當選。
3. **持久化題**：S1 在 term 5 投票給 A，回覆之後、存檔之前當機，重啟後 `votedFor` 是空的，又在 term 5 投給 B。3 節點時 A 拿到 {A, S1}、B 拿到 {B, S1}，同一個 term 出現兩個 leader。日誌同理：follower 先回覆成功、後存檔，leader 據此 commit，follower 當機就丟了日誌，已 commit 的資料可能遺失。規則：**先 persist，再回覆 RPC**。

</details>
