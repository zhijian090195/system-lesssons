# 第 113 堂：現代測試、靜態分析與形式化驗證（Property-Based Testing、Fuzzing/AFL++、Deterministic Simulation Testing 與 TLA+ 入門）

> **整體架構定位**：這是進階第九組（109～114）的第五堂，橫跨**作業系統、網路、資料庫、共識、平行運算**五條線。前面 112 堂都在講系統「怎麼運作」，這一堂講「怎麼確定它真的照你想的運作」。你學過 Raft（42、43 堂）、MVCC（31 堂）、lock-free（53 堂），這些東西的 bug 大多藏在**極少見的交錯順序**裡，一般單元測試碰不到。這堂介紹四種工具，由淺到深：**Property-Based Testing → Fuzzing → Deterministic Simulation Testing → TLA+ 形式化規格**，外加一路都會用到的**靜態分析**。

---

## 〇、第 112 堂小測驗答案重點

1. **NTP 計算**：**(a)** δ = (T4 − T1) − (T3 − T2) = 0.021 − 0.001 = **20 ms**；θ = [(T2 − T1) + (T3 − T4)] / 2 = (0.130 + 0.110) / 2 = **120 ms**。**(b)** 由去程 100.130 = 100.000 + 0.015 + θ 得真正偏差 **115 ms**，NTP 錯了 **5 ms**，剛好是 (去程 − 回程) / 2。NTP 假設路徑對稱，不對稱的那一半就成了誤差。
2. **時間倒退**：**(a)** 同一行程裡 `time.Now()` 帶 monotonic 讀數，`time.Since` 不受影響；但從 Redis 讀回的時間只剩 wall clock，可能少 2 秒甚至變負數。**(b)** 監控出現**負延遲或尖刺**，P99 被汙染；改用 `Stopwatch` 或 .NET 8 的 `TimeProvider.GetTimestamp()`。
3. **混用時間來源**：**(a)** Google 做 leap smear，pool.ntp.org 多半不做，閏秒前後最多差約 0.5 秒，chrony 會把其中一方當 falseticker 或來回擺盪，**只能選一種**。**(b)** 設在**節點層**：容器共用主機核心時鐘，容器內改時間要 `CAP_SYS_TIME`，改的是整台主機。

---

## 一、為什麼「測試全綠」還是會出事？

你寫單元測試時，輸入是**你想得到的**。但 production 的 bug 通常出在：

- **你沒想到的輸入**：空字串、emoji、`int.MinValue`、超長 JSON、UTF-8 斷在一半（第 103 堂）。
- **你沒想到的順序**：兩個 goroutine 交錯、網路訊息重排、節點在寫 WAL 寫到一半時斷電。
- **你沒想到的時間**：timeout 剛好在 retry 的前 1 ms 觸發、時鐘倒退（第 112 堂）。

測試能找到的 bug 數量，取決於你能**探索多大的狀態空間**。四種工具的差別就在這裡：

| 工具 | 誰產生測試案例 | 探索什麼 | 成本 |
|---|---|---|---|
| 範例測試（xUnit、`go test`） | 你手寫 | 幾個輸入 | 低 |
| Property-Based Testing | 隨機產生器 + 縮小 | 大量**輸入** | 低～中 |
| Fuzzing（AFL++、Go fuzz） | 變異 + 覆蓋率回饋 | 大量輸入，專挖**新程式路徑** | 中（要跑很久） |
| Deterministic Simulation Testing | 模擬器 + 種子 | 大量**交錯順序與故障** | 高（架構要配合） |
| TLA+ / 模型檢查 | 窮舉 | **設計**的所有可能狀態 | 高（要另寫規格） |
| 靜態分析 | 不執行程式 | 程式碼本身的模式 | 低，CI 就能跑 |

---

## 二、Property-Based Testing：不寫答案，寫「性質」

### 核心想法

範例測試是「輸入 X 應該得到 Y」。Property-based testing（PBT）是「**對任何**合法輸入，某個性質都要成立」，然後讓框架隨機產生幾百、幾千個輸入來試。

常見的「性質」有幾種模板：

- **來回一致（round-trip）**：`Decode(Encode(x)) == x`。JSON、Protobuf（第 22 堂）、MyInvois 的 UBL XML 都適用。
- **不變量（invariant）**：排序後長度不變、每個元素 ≤ 下一個。
- **與參考實作比對（oracle）**：你的快速版 LRU 和一個慢但明顯正確的版本結果要一樣。
- **冪等（idempotent）**：`Normalize(Normalize(s)) == Normalize(s)`。
- **交換律 / 結合律**：CRDT 的 merge（第 48 堂）必須滿足這三個性質，PBT 是驗證 CRDT 最自然的方法。

### 縮小（Shrinking）：PBT 的精華

隨機產生的失敗案例通常又大又亂，例如一個 87 個元素的陣列。框架會自動**縮小**它：試著刪元素、把數字變小，直到找到「最小的、仍然會失敗」的案例，例如 `[0, -1]`。這讓除錯從「看不懂」變成「一眼看出」。

### C# 例子（FsCheck）

```csharp
using FsCheck;
using FsCheck.Xunit;

public class InvoiceAmountTests
{
    // 性質：把金額拆成 n 筆分期，總和必須等於原金額（不能多也不能少 1 分錢）
    [Property]
    public bool SplitPreservesTotal(PositiveInt cents, PositiveInt parts)
    {
        var n = Math.Min(parts.Get, 24);
        var pieces = Money.Split(cents.Get, n);
        return pieces.Sum() == cents.Get && pieces.Length == n;
    }
}
```

如果 `Money.Split` 用 `decimal` 除完再四捨五入，FsCheck 很快會找到 `cents=1, parts=3` 之類的反例：三筆都變 0，總和少了 1 分。這種 bug 在 POS、ERP 系統裡極常見。

### Go 例子（`testing/quick` 或 rapid）

```go
func TestRoundTrip(t *testing.T) {
    rapid.Check(t, func(t *rapid.T) {
        inv := genInvoice(t) // 自訂產生器：隨機品項、稅率、幣別
        b, _ := json.Marshal(inv)
        var back Invoice
        if err := json.Unmarshal(b, &back); err != nil { t.Fatal(err) }
        if !reflect.DeepEqual(inv, back) { t.Fatalf("round-trip mismatch") }
    })
}
```

> **實務重點**：PBT 的難度不在框架，而在**想出好的性質**和**寫出好的產生器**（要能產生「合法但刁鑽」的資料）。

---

## 三、Fuzzing：讓程式自己告訴你「哪裡還沒走過」

### 覆蓋率導向（coverage-guided）

純隨機輸入很難穿過 `if (magic == 0xCAFEBABE)` 這種檢查。現代 fuzzer（AFL++、libFuzzer、Go 原生 fuzz）會在**編譯時插樁**，記錄每次執行走過哪些分支邊（edge）。流程：

```mermaid
flowchart LR
    A[語料庫 corpus<br/>種子輸入] --> B[挑一個輸入]
    B --> C[變異<br/>翻位元、插入、拼接、字典]
    C --> D[執行被測程式<br/>插樁記錄覆蓋率]
    D -->|走到新分支| E[加入語料庫]
    D -->|crash / hang / sanitizer 報錯| F[存成 crash 檔]
    D -->|沒新東西| B
    E --> B
```

關鍵在「**走到新分支就保留**」：fuzzer 會像爬山一樣一步步深入解析器，最後連 magic number 都能猜對（AFL++ 還有 CmpLog，直接把比較運算的常數抄進輸入）。

### Sanitizer：讓「沒當掉的錯」也現形

C/C++ 的記憶體錯誤不一定會 crash。Fuzzing 通常搭配：

- **ASan**（AddressSanitizer）：越界讀寫、use-after-free。
- **UBSan**：整數溢位、未定義行為。
- **TSan / Go `-race`**：資料競爭（第 8、11 堂）。

Go 和 C# 有記憶體安全，fuzzing 找到的多是 **panic、無限迴圈、超量記憶體配置、邏輯不一致**，一樣很有價值。

### Go 原生 fuzz

```go
func FuzzParseTLV(f *testing.F) {
    f.Add([]byte{0x01, 0x02, 0xAA, 0xBB}) // 種子
    f.Fuzz(func(t *testing.T, data []byte) {
        msg, err := ParseTLV(data)
        if err != nil { return }           // 拒絕壞輸入是合法的
        again, err := ParseTLV(msg.Bytes())
        if err != nil || !again.Equal(msg) {
            t.Fatalf("round-trip broken")  // fuzz + property 一起用
        }
    })
}
// 執行：go test -fuzz=FuzzParseTLV -fuzztime=10m
```

找到的失敗輸入會存進 `testdata/fuzz/`，之後每次 `go test` 都會當回歸測試重跑。C# 可以用 **SharpFuzz**（把 .NET 程式接上 AFL++/libFuzzer）。

### 在哪裡最值得 fuzz？

凡是**吃外部不可信輸入的解析器**：DICOM 檔頭（你在 EBM 做過的 viewer 就是典型目標，DICOM 解析器歷年 CVE 不少）、圖片解碼、JSON/XML、自訂二進位協定、正規表示式（第 103 堂的 ReDoS 也能靠 fuzz 找到 hang）。Google 的 **OSS-Fuzz** 專案靠這套方法在開源專案裡找出上萬個 bug。

---

## 四、Deterministic Simulation Testing（DST）：把整個分散式系統塞進一個可重播的世界

### 問題：分散式 bug 無法重現

Raft 的某個 bug 可能要「leader 在送出 AppendEntries 後、收到多數 ack 前被隔離，同時另一節點時鐘跳了」才會出現。真實環境裡你**遇到一次，就再也重現不了**。

### 做法：把所有不確定性都收進一顆種子

DST（FoundationDB 發揚光大，後來 TigerBeetle、Antithesis、Turso 等都採用）的想法是：

1. 程式裡**所有不確定的來源**——網路、磁碟、時鐘、亂數、執行緒排程——都不直接碰 OS，而是透過一層**介面**。
2. 測試時把這層換成**模擬器**：單執行緒、由一個亂數種子決定「下一個發生的事件是什麼」。
3. 模擬器主動**注入故障**：丟封包、重排訊息、磁碟寫一半、節點重啟、時鐘跳動。
4. 每一步檢查不變量（例如「同一個 term 不會有兩個 leader」）。
5. 一旦失敗，**同一顆種子能 100% 重播**，你可以加 log、下中斷點慢慢看。

```mermaid
flowchart TB
    S[seed = 42] --> R[決定性亂數產生器]
    R --> SCH[模擬排程器<br/>單執行緒事件迴圈]
    SCH --> N1[節點 1]
    SCH --> N2[節點 2]
    SCH --> N3[節點 3]
    R --> NET[模擬網路<br/>延遲/丟包/分區]
    R --> DISK[模擬磁碟<br/>fsync 失敗/寫一半]
    R --> CLK[模擬時鐘<br/>可快轉/跳動]
    N1 & N2 & N3 --> INV{不變量檢查}
    INV -->|違反| OUT[回報 seed=42 可重播]
```

因為時間也是模擬的，「等 30 秒 election timeout」瞬間就過了。一台機器一晚上可以跑**數百萬個叢集生命週期**，相當於真實世界好幾年的故障組合。

### 在 Go / C# 怎麼套用？

你不需要一開始就做到 FoundationDB 的程度。可以先做到這三件事：

- **時間注入**：Go 傳 `clock` 介面，C# 用 .NET 8 的 **`TimeProvider`**（測試用 `FakeTimeProvider` 快轉時間，第 112 堂提過它）。
- **亂數注入**：所有 `Random` 都從一個可設定種子的來源產生。
- **I/O 介面化**：網路和儲存層抽成 interface，測試時換成記憶體版、可注入錯誤的實作。

```csharp
// 生產環境
services.AddSingleton<TimeProvider>(TimeProvider.System);
// 測試：時間由測試控制，retry / timeout 邏輯可決定性重播
var time = new FakeTimeProvider();
var svc = new LeaseManager(time, new SeededRandom(seed));
svc.Acquire("job-1");
time.Advance(TimeSpan.FromSeconds(31)); // 瞬間「過了」31 秒
Assert.False(svc.IsHeld("job-1"));
```

Go 的難點是 goroutine 排程本身就不確定（第 51 堂 GMP），所以嚴格的 DST 通常要把核心邏輯寫成「**純狀態機 + 事件輸入**」（etcd 的 raft 函式庫就是這樣設計：`Step(msg)` 進、`Ready()` 出，不自己開 goroutine、不碰網路），測試就能完全決定性地驅動它。

> **Jepsen 對照**：Jepsen 是在**真實叢集**上注入網路分區、檢查線性一致性（第 47 堂）的黑箱測試，抓到過 MongoDB、Redis、etcd 等一大票資料庫的 bug。它能測任何系統，但不可重播；DST 可重播，但系統要從設計上配合。

---

## 五、TLA+：在寫程式之前先驗證「設計」

### 為什麼要驗證設計？

有些 bug 不是程式寫錯，而是**演算法本身就錯**。程式測試再多，也只是在錯誤設計上打補丁。AWS 在 2014 年公開的經驗是：DynamoDB、S3 等核心系統用 TLA+ 建模後，找到好幾個**要 35 步以上的特定交錯才會觸發**的設計 bug，這種 bug 靠測試幾乎不可能碰到。

### TLA+ 是什麼？

TLA+（Leslie Lamport 設計，就是第 39 堂 Lamport clock、第 41 堂 Paxos 的那位）用數學描述系統：

- **狀態**：一組變數。
- **初始條件 Init**：一開始的狀態長什麼樣。
- **下一步 Next**：每一步「可能」發生哪些動作（用「或」串起來，代表非決定性）。
- **不變量**：每個可達狀態都必須滿足的性質。

模型檢查器 **TLC** 會**窮舉**所有可達狀態（在你設定的小規模下，例如 3 個節點、2 個請求），任何一條路徑違反不變量，就給你完整的反例步驟。

### 小例子：沒有鎖的「查餘額再扣款」

兩個請求同時從帳戶扣款，程式是「讀餘額 → 判斷夠不夠 → 寫回」。用 PlusCal（TLA+ 的類程式語法）寫：

```tla
---- MODULE Withdraw ----
EXTENDS Integers
(* --algorithm withdraw
variables balance = 100;
process Req in {1, 2}
variables local = 0;
begin
  Read:   local := balance;
  Check:  if local >= 80 then
  Write:    balance := local - 80;
          end if;
end process;
end algorithm; *)
NoOverdraft == balance >= 0
====
```

TLC 會找到反例：

```mermaid
sequenceDiagram
    participant R1 as 請求 1
    participant DB as balance
    participant R2 as 請求 2
    R1->>DB: Read → local=100
    R2->>DB: Read → local=100
    R1->>DB: Write 100-80 → balance=20
    R2->>DB: Write 100-80 → balance=20
    Note over DB: 扣了兩次 80，卻只少 80（lost update）
```

這個例子其實沒有違反 `balance >= 0`，而是**錢憑空多了**，所以你會發現「我寫的不變量不夠」，要改成「已扣總額 + 餘額 = 100」。**寫不變量的過程本身就是在釐清設計**，這是 TLA+ 最大的價值。修法就是第 29～31 堂講的：`SELECT … FOR UPDATE`、樂觀鎖版本號，或 `UPDATE … SET balance = balance - 80 WHERE balance >= 80` 一句原子完成。

### 安全性 vs 活性

- **Safety（安全性）**：「壞事永遠不會發生」，例如不會有兩個 leader。用不變量檢查。
- **Liveness（活性）**：「好事最終會發生」，例如請求最終會被提交。要搭配公平性（fairness）假設，也是 FLP（第 40 堂）討論的範疇。

etcd、CockroachDB、MongoDB、Azure Cosmos DB 的一致性等級，都有公開的 TLA+ 規格。

---

## 六、靜態分析：不執行程式就能找 bug

靜態分析在 CI 上最便宜，也是你每天已經在用的東西：

| 層次 | 例子 | 能找到什麼 |
|---|---|---|
| 型別系統 | C# nullable reference types、Go 型別 | null 解參考、型別錯誤 |
| Linter | `go vet`、staticcheck、golangci-lint、Roslyn analyzers | 迴圈變數捕捉、忘記檢查 error、`async void` |
| 資料流 / 污點分析 | CodeQL、Semgrep | SQL injection、未驗證輸入流進危險函式 |
| 並行分析 | Go `-race`（動態）、C# 的 `ConfigureAwait` 分析器 | 資料競爭、死結模式 |
| 基礎設施 | hadolint（Dockerfile）、tfsec/Checkov（Terraform） | 以 root 執行容器、公開的 bucket |

原理上，靜態分析把程式轉成 **AST → 控制流程圖（CFG）→ 資料流分析**，在所有「可能」的路徑上追蹤值的來源與去向。它的根本限制是 **Rice 定理**：任何非平凡的程式行為性質都無法被完美判定，所以工具一定在「誤報（false positive）」和「漏報（false negative）」之間取捨。實務上，**把誤報多的規則關掉，讓剩下的規則成為 CI 的硬門檻**，比開一堆規則然後大家都忽略來得有用。

---

## 七、怎麼組合？一個務實的測試金字塔

```mermaid
flowchart TB
    T["TLA+ 規格<br/>（只給核心協定：共識、鎖、扣款、分散式交易）"]
    D["Deterministic Simulation<br/>（核心狀態機 + 注入時鐘/網路/磁碟）"]
    F["Fuzzing<br/>（所有解析外部輸入的地方）"]
    P["Property-Based Tests<br/>（序列化、金額計算、資料結構）"]
    E["範例測試 + 靜態分析 + -race<br/>（每次 commit 都跑）"]
    T --> D --> F --> P --> E
```

拿你 AICDE Solution 的實務來對照：

- **MyInvois 串接**：UBL XML/JSON 序列化用 **PBT round-trip**；稅額與四捨五入用「與參考實作比對」；簽章前的 canonicalization 用 **fuzz** 找會讓它 panic 的輸入。
- **POS / 付款系統**：「不重複扣款」「帳平」這種關鍵性質，值得花一個下午寫一份**小型 TLA+ 或 PlusCal 規格**，把 webhook 重送、timeout 後重試、使用者連點兩下的交錯全部窮舉一次。
- **排程 / lease / retry 邏輯**：全部改成注入 `TimeProvider` / `clock`，用**決定性測試**快轉時間。
- **Docker 與雲端**：CI 裡跑 `go vet`、`-race`、Roslyn analyzers、hadolint、CodeQL，成本幾乎是零。

---

## 八、重點整理

1. 測試能找到多少 bug，取決於它**探索多大的狀態空間**：輸入空間（PBT、fuzz）、交錯空間（DST）、設計空間（TLA+）。
2. **PBT** 寫的是「性質」不是「答案」，**shrinking** 讓反例變得好懂。
3. **Fuzzing** 靠**覆蓋率回饋**一步步鑽進程式深處，搭配 sanitizer 和 `-race` 效果最好；最該 fuzz 的是解析不可信輸入的程式。
4. **DST** 把網路、磁碟、時鐘、亂數都收進一顆種子，讓分散式 bug **可以重播**；起步就是把時間和亂數改成注入。
5. **TLA+** 在寫程式前窮舉設計的所有交錯，**寫不變量的過程本身就在釐清設計**。
6. **靜態分析**最便宜，但受 Rice 定理限制，重點是挑出低誤報的規則當 CI 硬門檻。

---

## 九、小測驗（答案將於第 114 堂開頭公布）

1. **想性質**：你寫了一個 `RateLimiter`（token bucket，每秒補 10 個 token、上限 20）。請寫出**兩個**可以用 property-based testing 驗證的性質，並說明測試時時間要怎麼處理才不會讓測試又慢又不穩定。

2. **Fuzz 還是 PBT？** 下面三個元件，各自最適合用哪種方法（範例測試、PBT、fuzzing、DST、TLA+）？說明理由。
   - (a) 解析使用者上傳 DICOM 檔頭的 C# 函式。
   - (b) 三個節點用 lease 選出唯一一個「排程主節點」的 Go 服務。
   - (c) 把 `decimal` 金額拆成 N 期分期付款的函式。

3. **反例在哪裡？** 一個「冪等付款」API 的設計是：收到請求 → 查 `idempotency_key` 是否存在 → 不存在就呼叫銀行扣款 → 成功後寫入 `idempotency_key`。
   - (a) 畫出或描述一條會導致**重複扣款**的交錯順序。
   - (b) 如果用 TLA+ 建模，你會寫什麼不變量？
   - (c) 怎麼修？

<details><summary>參考答案</summary>

1. **RateLimiter 的性質**
   - **性質一（上限）**：在任意長度 T 秒的時間窗內，被允許的請求數 ≤ 20 + 10 × T。
   - **性質二（不會多給）**：任何時刻 token 數介於 0 和 20 之間；隨機產生「請求 / 時間前進」的操作序列，每一步後都檢查這個不變量。
   - **性質三（不會餓死）**：停止請求 2 秒後，下一個請求一定會被允許。
   - **時間處理**：不要 `Thread.Sleep` / `time.Sleep`。把時鐘注入（C# `TimeProvider` + `FakeTimeProvider`，Go 傳 `clock` 介面），讓產生器產生「前進 37 ms」這類操作，測試瞬間跑完而且可重播，失敗時 shrinking 也能縮小時間序列。

2. **選工具**
   - **(a) Fuzzing**（可搭配 PBT round-trip）：輸入是外部不可信的二進位格式，bug 多在長度欄位、巢狀結構、奇怪的 VR 組合，覆蓋率導向的 fuzzer 最能鑽到深處。C# 可用 SharpFuzz 接 AFL++。
   - **(b) TLA+ 驗證設計 + DST 驗證實作**：bug 來自節點暫停、網路分區、時鐘漂移（第 112 堂）的交錯，例如 GC 暫停超過 lease 期限後舊主節點還以為自己是主。TLA+ 先確認「任何時刻最多一個有效主節點」在設計上成立（通常要加 fencing token），再用注入時鐘與網路的決定性模擬測實作。
   - **(c) PBT**：性質非常清楚，「各期加總等於原金額」「期數等於 N」「每期差距不超過 1 分」，隨機產生金額和 N 就能找到四捨五入的邊界案例。

3. **冪等付款的反例**
   - **(a)** 請求 A 和 B 帶同一個 key 幾乎同時到達（例如使用者連點，或 client timeout 後重試）。A 查 key → 不存在；B 查 key → 也不存在；A 呼叫銀行扣款；B 也呼叫銀行扣款；兩者都寫入 key。結果**扣兩次**。另一條：A 扣款成功後、寫入 key 前程式 crash，client 重試，又扣一次。
   - **(b)** 不變量：**對每一個 idempotency_key，銀行實際扣款次數 ≤ 1**。可以在模型裡用一個變數記錄每個 key 的扣款次數，再加上 crash（行程在任意一步後重啟、local 變數消失）的動作。
   - **(c)** 把「檢查 + 佔位」變成一個原子操作：先 `INSERT idempotency_key (status='pending')`，依靠**唯一索引**，只有插入成功的請求能繼續；失敗者回傳既有結果或「處理中」。呼叫銀行時**把同一個 key 傳給銀行**（多數支付閘道支援），讓 crash 後重試在銀行端也是冪等的；成功後把狀態更新為 `done` 並存結果。這正是第 26 堂 WAL「先記錄意圖再做事」和第 36 堂 2PC 的思路。

</details>
