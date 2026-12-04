# 第 45 堂：拜占庭容錯、PBFT

> **位置**：第四部分「共識層」的第九堂。前面的 Paxos、Raft、etcd 都假設節點「只會當機、不會說謊」（crash fault）。這堂把假設拿掉：**如果有節點會亂送訊息、對不同人說不同的話，甚至故意搗亂，系統還能達成共識嗎？** 這就是拜占庭容錯（BFT），而 PBFT 是第一個在真實系統裡跑得夠快的 BFT 演算法，也是下一堂區塊鏈共識的前身。

## 0. 先公布第 44 堂測驗答案

1. **GC 停頓的鎖**：A 停 15 秒，lease 10 秒就過期，鎖 key 被刪，B 拿到鎖開始寫 S3；A 醒來**不知道自己已失去鎖**，繼續寫 → 兩份內容互相覆蓋。**修正**：拿鎖時取得全域遞增的 **fencing token**（鎖 key 的 create_revision 或 `Header().Revision`），每次寫入都帶著；**由下游儲存檢查**，比看過的最大 token 小就拒絕。S3 本身不檢查 token，所以要改用能條件寫入的儲存（例如資料庫 `UPDATE ... WHERE token < $new`）。程式也要監看 `sess.Done()`，一關閉就停手。
2. **刪 ConfigMap 不會好**：etcd 是 MVCC，刪除只是多寫一筆「刪除版本」，舊版本還在；bbolt 釋放的頁只標記可重用，檔案不會縮；而且 NOSPACE alarm 不會自己解除。**步驟**：取得目前 revision → `etcdctl compact <rev>` → **一台一台** `etcdctl defrag` → `etcdctl alarm disarm` → 確認 K8s 恢復寫入。**預防**：`--auto-compaction-retention`、定期 defrag、監控 DB 大小、找出大量寫入的來源（頻繁的 Event、大型 CRD），必要時把 quota 調高（不超過約 8 GB）。
3. **羊群效應**：100 人 watch 同一個 `/lock`，每次釋放 ZK 要同時通知 100 人，100 人一起搶，只有 1 人成功，99 人重新註冊 watch，負載尖峰。**更好的做法**：每人在 `/locks/job/` 建 **ephemeral + sequential** 節點，編號最小的拿鎖，其他人**只 watch 前一號**；每次釋放只喚醒一人，而且先來先得。**持鎖者當機**：session 心跳停止、逾時過期，ephemeral 節點自動刪除，下一號收到通知接手；編號也能當 fencing token。

## 1. 一句話先講結論

**拜占庭容錯要對付「會說謊的節點」：要容忍 f 個壞節點，至少需要 3f+1 台，每個決定要拿到 2f+1 票。PBFT 用「pre-prepare → prepare → commit」三輪投票加上「換掉壞 leader 的 view change」，讓誠實節點在有人搗亂時仍然以同樣順序執行同樣的請求。**

## 2. 拜占庭將軍問題：當機和說謊差在哪

1982 年 Lamport 用一個比喻描述：幾位將軍圍城，要靠信差協調「一起進攻」或「一起撤退」。有些將軍是叛徒，會對 A 說「進攻」、對 B 說「撤退」。忠誠的將軍要怎麼達成一致？

| 故障模型 | 節點會做什麼 | 例子 | 演算法 |
|---|---|---|---|
| Crash（第 37 堂） | 停止回應，但送出的訊息都是真的 | 機器斷電、程序被 OOM kill | Paxos、Raft：2f+1 台容忍 f 台 |
| Byzantine | **任何行為**：說謊、送不同內容給不同人、竄改、假裝當機、與其他壞節點串通 | 被駭的節點、韌體 bug 寫出錯誤資料、互不信任的公司、區塊鏈上的惡意礦工 | PBFT、Tendermint、HotStuff：**3f+1 台**容忍 f 台 |

在 Raft 裡，如果有一台 follower 說謊回「我已經寫進日誌了」，leader 會把它算進過半而提早提交；如果 leader 說謊，送不同日誌給不同 follower，整個叢集就分歧了。**Raft 完全不防這些**，因為它假設大家都是自己人。

## 3. 為什麼是 3f+1：用法定人數交集來想

關鍵在第 41 堂學過的**法定人數交集**。

- 系統有 n 台，最多 f 台是壞的。壞的可能**故意不回**，所以你最多只能等 **n − f** 台的回覆就要往下走。
- 任兩個大小為 n − f 的集合，交集至少是 (n − f) + (n − f) − n = **n − 2f** 台。
- 這個交集裡可能有 f 台壞人，他們對兩邊說不同的話。要保證交集裡**至少一台誠實節點**，就需要 n − 2f ≥ f + 1，也就是 **n ≥ 3f + 1**。

取 n = 3f+1，法定人數 n − f = **2f+1**。

| 要容忍的壞節點 f | Raft（只防當機）需要 | BFT 需要 | BFT 法定人數 |
|---|---|---|---|
| 1 | 3 台 | **4 台** | 3 |
| 2 | 5 台 | **7 台** | 5 |
| 3 | 7 台 | **10 台** | 7 |

直覺版：**Raft 只要「交集有一人」就夠，因為每個人都說真話；BFT 要「交集裡誠實的人比壞人多」，所以要多付出 f 台。**

## 4. PBFT 的角色與假設

PBFT（Practical Byzantine Fault Tolerance，Castro 與 Liskov，1999）是一個**狀態機複寫**演算法，跟 Raft 一樣：大家按同樣順序執行同樣的請求，就得到同樣的狀態。

- **n = 3f+1 台副本（replica）**，其中一台是 **primary**（相當於 Raft 的 leader），其餘是 backup。
- **view（視圖）**：相當於 Raft 的 term。view v 的 primary 固定是 `v mod n` 號，輪流當，不用選舉。
- **訊息都有簽章或 MAC**：壞節點可以說謊，但**不能偽造別人的訊息**。這是 BFT 能成立的前提（論文為了速度主要用 MAC 向量，概念上當成簽章即可）。
- **部分同步**：網路可能暫時很慢，安全性（不分歧）永遠成立；活性（有進度）要等網路恢復正常。這正是第 40 堂 FLP 定理留下的出路。

## 5. 正常流程：三階段

以 n = 4、f = 1 為例，副本 0 是 primary，副本 3 是壞人（也可能只是當機）。

```mermaid
sequenceDiagram
    participant C as Client
    participant P0 as Replica 0 (primary)
    participant R1 as Replica 1
    participant R2 as Replica 2
    participant R3 as Replica 3 (壞的)
    C->>P0: REQUEST(op)
    Note over P0: 指定序號 n=7
    P0->>R1: PRE-PREPARE(v, 7, op)
    P0->>R2: PRE-PREPARE(v, 7, op)
    P0->>R3: PRE-PREPARE(v, 7, op)
    R1->>P0: PREPARE(v, 7, d)
    R1->>R2: PREPARE
    R2->>R1: PREPARE
    R2->>P0: PREPARE
    Note over P0,R2: 收到 pre-prepare + 2f 個相符的 prepare<br/>→ prepared
    P0->>R1: COMMIT
    P0->>R2: COMMIT
    R1->>R2: COMMIT
    R1->>P0: COMMIT
    R2->>P0: COMMIT
    R2->>R1: COMMIT
    Note over P0,R2: 收到 2f+1 個 commit<br/>→ committed，執行 op
    P0-->>C: REPLY(result)
    R1-->>C: REPLY(result)
    R2-->>C: REPLY(result)
    Note over C: 等到 f+1 個相同結果就採用
```

（圖裡省略了副本 3 和部分重複的訊息；實際上**每一台都廣播給其他每一台**。）

**第一階段：pre-prepare（primary 指定順序）**
primary 收到請求，指定一個序號 n，廣播 `PRE-PREPARE(v, n, d)`（d 是請求的雜湊）。backup 檢查：簽章正確、在目前 view、這個 (v, n) 沒有接受過**另一個不同的 d**。

**第二階段：prepare（確認「大家看到的是同一個順序」）**
每個 backup 接受 pre-prepare 後，廣播 `PREPARE(v, n, d)` 給所有人。一台副本收到 pre-prepare **加上 2f 個來自不同副本、內容相符的 prepare**，就說自己 **prepared**。
這一步防的是**壞 primary 對不同人說不同順序**：如果它把序號 7 給 A 說是「轉帳」、給 B 說是「刪帳」，兩種版本不可能都湊到 2f+1 個人背書（交集裡一定有誠實的人，而誠實的人只會替一個版本背書）。
**prepared 的意思是：在這個 view 裡，序號 7 只可能是這個請求。**

**第三階段：commit（確認「足夠多人知道大家都 prepared」）**
prepared 的副本廣播 `COMMIT(v, n, d)`。收到 **2f+1 個相符的 commit**，就是 **committed-local**，可以按序號順序執行，然後回覆客戶端。
為什麼 prepare 不夠？因為 prepared 只保證「這個 view 內」順序唯一。如果此時 primary 被換掉，新 view 必須知道序號 7 已經定案。有 2f+1 個 commit 代表**至少 f+1 個誠實副本已經 prepared**，換 view 時任何 2f+1 人的集合裡一定有人帶著這個證據，序號 7 就不會被改掉。**commit 讓決定能跨越 view change 存活**，角色很像 Raft 中「只有當前 term 的日誌才能靠計數提交」的那條規則（第 43 堂）。

**客戶端：等 f+1 個相同回覆**
客戶端不能只信一台，因為它可能就是壞人。收到 **f+1 個相同結果**，其中至少一個來自誠實副本，就能相信。

## 6. View change：換掉壞 primary

壞 primary 最簡單的搗亂方式是**什麼都不做**，或亂給序號。backup 會開計時器：收到請求後一段時間內沒有執行，就懷疑 primary。

1. 逾時的副本廣播 `VIEW-CHANGE(v+1, 最近的 checkpoint, 我手上所有 prepared 的證據)`，並停止接受 view v 的訊息。
2. 新 primary（`(v+1) mod n`）收集 **2f+1 個 VIEW-CHANGE**，廣播 `NEW-VIEW`，裡面附上這些證據，並且對所有「有人 prepared 過」的序號**重新發 pre-prepare**，沿用原本的請求；中間的空號用 no-op 補上。
3. 其他副本驗證 NEW-VIEW 的證據（壞的新 primary 無法捏造，因為證據都有別人的簽章），然後回到正常流程。

如果新 primary 也是壞的，再逾時、再換下一個，計時器每次加倍。最多換 f 次就會輪到誠實的 primary。

## 7. Checkpoint：別讓日誌無限長

每執行 K 個請求（例如 100 個），副本廣播 `CHECKPOINT(n, 狀態雜湊)`。收到 2f+1 個相同的 checkpoint，就成為 **stable checkpoint**，之前的日誌和訊息都能丟掉。這跟 Raft 的快照、資料庫的 checkpoint（第 26 堂）是同一個想法：**有一個大家都同意的乾淨起點，就能截斷歷史。**

## 8. 代價：為什麼大家內部系統不用 BFT

| | Raft | PBFT |
|---|---|---|
| 容忍 f 個故障需要 | 2f+1 台 | 3f+1 台 |
| 每個請求的訊息數 | O(n)：leader ↔ 每個 follower | **O(n²)**：prepare、commit 都是全員互相廣播 |
| 每次提交的網路往返 | 約 1 輪（leader → 過半 → leader） | 約 3 輪（pre-prepare、prepare、commit） |
| 加密成本 | 通常只有 TLS | 每則訊息都要簽章或 MAC 驗證 |
| 適合規模 | 3～7 台 | 傳統 PBFT 約幾十台以內 |

n = 4 時每輪大約十幾則訊息還好；n = 100 時每輪約上萬則訊息，就跑不動了。因此後來有改良版：

- **Tendermint／CometBFT**（Go 寫的，Cosmos 生態使用）：概念類似，輪流當 proposer，用 gossip 傳遞投票，簡化 view change。
- **HotStuff**（Meta 的 Diem／Libra 專案曾採用其變體）：用**門檻簽章**把 2f+1 票合成一個小證明，leader 收集後再發出，訊息數降到 **O(n)**，換 leader 也很便宜。
- 很多聯盟鏈（例如 Hyperledger Fabric 3.0 新增的 SmartBFT 排序服務）在 Raft 和 BFT 之間讓使用者選。

## 9. 什麼時候真的需要 BFT

**問自己一句：「我怕的是機器壞掉，還是有人作弊？」**

- **公司內部系統**（你的 K8s、資料庫叢集、etcd）：所有節點都是你管的，威脅是當機和網路分割，**Raft 就夠**，多付 33% 的機器和三倍延遲不划算。被駭的情況交給認證、網路隔離、稽核處理。
- **多個互不信任的組織共用一份帳**：例如幾家銀行共用清算帳本、供應鏈上下游共享紀錄，沒有一方願意讓另一方當「唯一的 leader」。這是 BFT 的主場。
- **公開區塊鏈**：任何人都能加入，連 n 都不知道，3f+1 的前提不存在，需要用 PoW／PoS 處理「誰有投票權」的問題（下一堂）。
- **航太和高可靠硬體**：飛機的飛控電腦用多台互相表決，防的是硬體算錯（宇宙射線翻轉位元）這種「說謊」型故障。

## 10. 連結你的工作

- **Go**：CometBFT（原 Tendermint Core）是 Go 寫的，用 ABCI 介面把共識和你的應用狀態機分開。你的應用只要實作「檢查交易、執行區塊、回傳狀態雜湊」幾個方法，就得到一條 BFT 複寫的狀態機，跟第 43 堂用 `go.etcd.io/raft` 時「共識給你日誌，你自己套用」的分工一樣。
- **C#**：.NET 生態比較少主流 BFT 函式庫；實務上是用 gRPC 或 REST 串接 Go／Rust 寫的節點。值得帶走的是**模式**：每則訊息都驗簽、決定要拿到 2f+1 個獨立背書、客戶端要比對多個來源的回覆。
- **雲端**：AWS Managed Blockchain（Hyperledger Fabric）、Azure 的機密帳本等服務，背後就是這類協定。一般 Web 後端很少直接碰到，但面試「分散式系統」或接區塊鏈案子時常會問 3f+1 怎麼來。
- **你的接案思維**：MyInvois 這類系統是**中心化信任**（LHDN 說了算），不需要 BFT。BFT 解決的是「沒有一個大家都信的中心」時的問題。先問清楚信任模型，再決定要不要用區塊鏈，這也是對客戶誠實透明的一部分。

## 11. 常見誤解

| 誤解 | 正確理解 |
|---|---|
| 「Raft 多加幾台就能防惡意節點」 | 台數不是重點，Raft 的協定本身就信任每一則訊息；壞 leader 一台就能讓叢集分歧 |
| 「BFT 要 2/3 以上節點誠實」 | 精確說是 n ≥ 3f+1，也就是壞節點**嚴格少於 1/3** |
| 「有簽章就不需要 BFT」 | 簽章只能防偽造別人的訊息，防不了「用自己的身分對不同人說不同話」，所以還需要 prepare／commit 的交叉確認 |
| 「PBFT 就是區塊鏈」 | PBFT 早於比特幣十年，是給固定成員、已知身分的副本用的；公開鏈還要解決身分和投票權問題 |
| 「客戶端問 primary 就好」 | primary 可能就是壞人，要等 f+1 個相同回覆 |

## 12. 一句話總結

**拜占庭容錯對付會說謊的節點：用 3f+1 台、每次拿 2f+1 票，讓任兩個法定人數的交集裡一定有誠實的人；PBFT 用 pre-prepare 定序、prepare 確保同一個 view 內順序唯一、commit 讓決定撐過 view change，客戶端等 f+1 個相同回覆。代價是 O(n²) 訊息和更多機器，所以只在「互不信任」的場景使用。**

## 13. 小測驗

1. 一個聯盟鏈有 7 個驗證節點。用 PBFT 時最多能容忍幾個拜占庭節點？每個階段的法定人數是多少？如果改用 Raft、而且只考慮當機故障，7 台能容忍幾台？為什麼兩個數字不同？
2. 同事說：「PBFT 的 prepare 階段已經保證大家對序號 7 的內容一致了，commit 階段是多餘的，刪掉可以省一輪延遲。」請用 view change 的情境說明為什麼不能刪。
3. 4 家馬來西亞公司（n = 4）要共用一份「誰欠誰多少貨款」的帳本，彼此不完全信任。(a) 為什麼不能由其中一家跑 Raft leader？(b) 如果 primary 是作弊的那家，它對 A、B 說序號 12 是「X 付款 1 萬」，對 C 說序號 12 是「X 付款 100」，PBFT 會發生什麼事？(c) 客戶端要怎麼確定拿到的查詢結果可信？

<details><summary>參考答案</summary>

1. **PBFT**：n = 7 ≥ 3f+1，所以 **f = 2**；每個階段的法定人數是 **2f+1 = 5**（prepared 需要 pre-prepare 加 2f = 4 個 prepare，committed 需要 5 個 commit，客戶端等 f+1 = 3 個相同回覆）。**Raft**：7 台過半是 4，可以容忍 **3 台當機**。差別在於當機的節點不會說謊，法定人數交集只要「有一台」就能傳遞真相；拜占庭節點會說謊，交集裡誠實的人必須至少 f+1 台，所以每容忍一個故障要多付一台。
2. prepared 只保證「**在 view v 裡**」序號 7 只可能是請求 X。假設沒有 commit 階段：副本 0 收到 2f 個 prepare 後就執行 X 並回覆客戶端，但其他副本可能還沒 prepared（訊息延遲或被壞 primary 擋住）。接著發生 view change，新 primary 收集的 2f+1 個 VIEW-CHANGE 裡**可能沒有任何人帶著序號 7 的 prepared 證據**，於是把序號 7 給了另一個請求 Y，其他副本執行 Y，**副本 0 與其他人分歧**，客戶端也拿到錯的結果。有了 commit：要執行前必須收到 2f+1 個 commit，代表至少 f+1 個**誠實**副本已經 prepared；任何 2f+1 人的 VIEW-CHANGE 集合與它們的交集至少一台誠實副本，新 view 一定會沿用 X。所以 commit 是讓決定撐過換 leader 的關鍵，不是多餘的一輪。
3. (a) Raft 信任 leader 和每一則回覆。當 leader 的公司可以亂排順序、竄改內容，或謊稱其他人已經確認；當 follower 的公司也可以謊稱「已寫入」，讓不安全的提交發生。沒有一方應該拿到這種權力。(b) n = 4、f = 1。在 PBFT 裡，prepared 要「pre-prepare + 2f = 2 個來自不同 backup 的相符 PREPARE」，committed 要 2f+1 = 3 個 COMMIT。A、B 各自收到「1 萬」並互相交換 PREPARE，所以 A、B 都能 prepared「1 萬」；C 只有自己一票，「100」**永遠湊不到法定人數**。接著「1 萬」若拿到 A、B 加上 primary 的 COMMIT，就會在 A、B 提交；C 沒有執行序號 12，之後靠 checkpoint 或狀態同步追上，也一樣是「1 萬」。若 primary 連 COMMIT 也不送，序號 12 卡住，backup 計時器逾時，觸發 **view change 換掉作弊的 primary**；新 primary 從 VIEW-CHANGE 證據裡延續已 prepared 的「1 萬」。無論哪種情況，**兩個版本不可能都被提交**，作弊最多造成延遲；C 手上那份帶 primary 簽章、內容矛盾的 pre-prepare 就是作弊的證據。(c) 客戶端把查詢送給所有副本（或至少 2f+1 台），等到 **f+1 = 2 個內容相同**的回覆才採用，因為其中至少一個來自誠實節點；只問一家（尤其是自己對口的那家）不能信。

</details>
