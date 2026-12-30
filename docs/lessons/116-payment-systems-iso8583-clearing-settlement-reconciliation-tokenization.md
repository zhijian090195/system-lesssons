# 第 116 堂：支付與金融交易系統底層（授權/清算/結算、ISO 8583、對帳、DuitNow/FPX、PCI DSS 與 Tokenization）

> **整體架構定位**：這是進階第十組（115～120）的第二堂，主要落在**資料庫與分散式系統**：交易與 ACID（第 28 堂）、冪等與重試（第 60 堂）、分散式交易與最終一致（第 36、47 堂），再加上一層「錢不能算錯」的業務規則。你做過的 Spring Boot 支付閘道、POS 的 Google Pay / Apple Pay 與對帳流程，底下跑的都是這一套。

## 一、先建立心智模型：刷一次卡，錢其實沒有馬上動

使用者在你的 POS 按下付款，畫面一秒就顯示「成功」。但那一刻**錢沒有移動**，只是發卡銀行說「我答應會付」。真正的錢要一到兩天後才會進到商家帳戶。

卡片支付有四個主要角色（加上中間的轉接者）：

| 角色 | 是誰 | 做什麼 |
|---|---|---|
| 持卡人 Cardholder | 消費者 | 刷卡、感應、用 Apple Pay |
| 商家 Merchant | 你的客戶 | 收款 |
| 收單行 Acquirer | 商家的銀行或收單機構 | 替商家接交易、最後把錢撥給商家 |
| 卡組織 Card Network | Visa、Mastercard 等 | 在收單行與發卡行之間轉送訊息、做清算 |
| 發卡行 Issuer | 消費者的銀行 | 決定准不准、從持卡人額度扣款 |

Stripe、Adyen 這類 **PSP（Payment Service Provider）** 或支付閘道夾在商家和收單行之間，把複雜的協定包成一個 REST API。你寫的支付閘道就是在扮演這一層。

## 二、三個階段：授權、清算、結算

```mermaid
sequenceDiagram
    participant M as 商家 / POS
    participant G as 支付閘道 (PSP)
    participant A as 收單行
    participant N as 卡組織
    participant I as 發卡行
    Note over M,I: ① 授權（即時，約 1～3 秒）
    M->>G: 付款請求 NT$500
    G->>A: 授權請求 (ISO 8583 0100)
    A->>N: 轉送
    N->>I: 轉送
    I-->>N: 核准，授權碼 123456 (0110)
    N-->>A: 回應
    A-->>G: 回應
    G-->>M: 成功（持卡人額度被「圈存」）
    Note over M,I: ② 清算（批次，通常當天收盤後）
    A->>N: 送出當日已請款交易的清算檔
    N->>I: 分發給各發卡行
    Note over M,I: ③ 結算（T+1 或 T+2，錢真的移動）
    I->>N: 依淨額撥款
    N->>A: 扣掉費用後撥款
    A->>M: 撥款到商家帳戶（扣掉 MDR）
```

1. **授權（Authorization）**：發卡行檢查卡號、額度、風控，核准後**圈存**這筆金額（hold），並回傳一個授權碼。這時持卡人的可用額度減少了，但帳單上還沒有正式入帳。
2. **請款（Capture）**：商家確認「真的要收這筆錢」。很多 POS 是授權和請款一起做（sale）；飯店、租車則先授權、退房才請款，金額還可以調整。授權有期限，過期沒請款圈存就會被釋放。
3. **清算（Clearing）**：收單行把一整天已請款的交易打包成檔案，交給卡組織，卡組織再分發給發卡行。清算決定「誰欠誰多少」。
4. **結算（Settlement）**：卡組織算出各銀行之間的**淨額**，真正移動資金。商家拿到的是扣掉 **MDR（Merchant Discount Rate）** 後的金額；MDR 大致等於交換費（interchange，給發卡行）+ 卡組織費 + 收單行利潤。

**重點**：授權是即時的線上請求；清算和結算是批次的離線流程。這就是為什麼「付款成功」和「錢入帳」中間隔了一到兩天，也是為什麼一定要**對帳**。

退款（refund）是一筆新的反向交易；**撤銷（void/reversal）** 則是在清算前取消授權。持卡人向銀行申訴叫 **chargeback（爭議款）**，可能在幾週甚至幾個月後才發生，所以一筆交易的狀態永遠可能被改寫。

## 三、ISO 8583：銀行間的二進位訊息格式

PSP 對你提供 JSON API，但收單行和卡組織之間很多還在用 **ISO 8583**。它的設計很像第 22 堂講的序列化：用**位元圖（bitmap）** 標示「這則訊息帶了哪些欄位」，省空間。

一則訊息由三部分組成：

1. **MTI（Message Type Indicator）**：4 位數字，例如：
   - `0100` 授權請求、`0110` 授權回應
   - `0200` 金融交易請求（授權加請款）、`0210` 回應
   - `0400` 沖正（reversal）請求、`0410` 回應
   - `0800` 網路管理（例如 echo test、簽到）
2. **Bitmap**：第一個 bitmap 是 64 bit，第 n 個 bit 是 1 就代表帶了第 n 號欄位；第 1 個 bit 是 1 表示後面還有第二個 bitmap（欄位 65～128）。
3. **資料欄位（Data Elements, DE）**，常見的有：

| 欄位 | 意義 |
|---|---|
| DE 2 | 主帳號 PAN（卡號） |
| DE 3 | 處理碼（消費、退款、查詢…） |
| DE 4 | 交易金額（以最小貨幣單位表示的整數） |
| DE 11 | STAN，系統追蹤號，終端機每筆遞增 |
| DE 37 | RRN，檢索參考號，用來查詢和對帳 |
| DE 38 | 授權碼 |
| DE 39 | 回應碼：`00` 核准、`05` 不予承兌、`51` 餘額不足… |

用 Go 想像一下 bitmap 的解析：

```go
// 判斷第 n 號欄位（1-based）是否存在
func hasField(bitmap []byte, n int) bool {
    byteIdx := (n - 1) / 8
    bitIdx := 7 - uint((n-1)%8) // 最高位元是第 1 個欄位
    return bitmap[byteIdx]&(1<<bitIdx) != 0
}
```

### 逾時怎麼辦？沖正（Reversal）

最危險的情況是：你送出 `0100`，網路斷了，沒收到回應。發卡行可能**已經核准並圈存**，只是回應掉了。如果你直接回報失敗，客人再刷一次，就被圈存兩次。

ISO 8583 的標準做法是：逾時就送一則 **`0400` 沖正**，帶著原交易的 STAN、RRN 等資訊，告訴對方「如果你剛剛核准了，請取消」。沖正本身也可能逾時，所以要**重送直到收到回應**，而且沖正必須是冪等的。這和第 36 堂 2PC 的「不確定狀態」是同一個問題：分散式系統裡，**逾時 ≠ 失敗**，只代表「不知道」。

## 四、馬來西亞的即時支付：DuitNow 與 FPX

卡片之外，馬來西亞的帳戶對帳戶支付由 **PayNet** 營運：

- **FPX**：線上網銀付款。結帳時使用者被**導向自己的網銀**登入並確認，再導回商家網站。
- **DuitNow Transfer**：即時轉帳，可以用手機號碼、身分證號碼或公司註冊號碼當**代號（proxy）**，不用記帳號。
- **DuitNow QR**：全國共用的 QR 碼標準，任何參與銀行或電子錢包的 App 都能掃。

和卡片相比，帳戶對帳戶支付通常**即時扣款、即時入帳**，沒有「先授權、後請款」，也沒有 chargeback 那一套，但工程上的坑是一樣的：

```mermaid
sequenceDiagram
    participant U as 使用者瀏覽器
    participant S as 商家後端
    participant P as 支付閘道 / FPX
    participant B as 銀行網銀
    U->>S: 結帳
    S->>S: 建立訂單 (PENDING)
    S-->>U: 導向付款頁
    U->>P: 選銀行
    P->>B: 導向網銀
    B-->>P: 付款完成
    P-->>U: 瀏覽器導回商家（可能被關掉！）
    P->>S: 伺服器對伺服器通知（webhook）
    S->>S: 驗簽、更新為 PAID
```

**鐵律**：瀏覽器導回的那一次**不能**當作付款成功的依據。使用者可能關掉分頁、網路斷掉，參數也可能被竄改。要以**伺服器對伺服器的通知**為準，而且要**驗證簽章**；如果一直沒收到通知，就主動呼叫**查詢 API** 確認狀態。LINE Pay、街口、Google Pay 的處理器也都是同一個模式。

## 五、錢的資料模型：整數、雙式記帳、狀態機

### 1. 金額永遠不要用浮點數

`0.1 + 0.2 != 0.3`。錢要嘛用**最小單位的整數**（Go 用 `int64` 存「分」或「sen」），要嘛用十進位型別（C# 的 `decimal`、PostgreSQL 的 `numeric`），絕對不能用 `double`。還要注意幣別的小數位數不同：MYR 和 USD 是 2 位；日圓是 0 位。新台幣在不同系統中有的用 0 位、有的用 2 位，**要看對接方的規格**。

### 2. 雙式記帳（Double-entry Ledger）

不要只在 `orders` 表上放一個 `balance` 欄位然後 `UPDATE`。正規做法是**分錄帳本**：每一筆資金移動都寫成「借」和「貸」兩筆以上的分錄，**總和必須為零**，而且**只新增、不修改**（append-only，像第 26 堂的 WAL）。

| 交易 | 帳戶 | 借 | 貸 |
|---|---|---|---|
| 客人付 RM100 | 應收 PSP | 100 | |
| | 商家應付 | | 97 |
| | 平台手續費收入 | | 3 |

餘額是**算出來的**（加總分錄），不是存著改的。出錯時不是去改舊分錄，而是新增一筆反向分錄沖銷。這讓稽核、追查和重算都變得可能。

### 3. 狀態機

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PENDING: 送出到 PSP
    PENDING --> AUTHORIZED: 授權成功
    PENDING --> FAILED: 拒絕
    PENDING --> UNKNOWN: 逾時
    UNKNOWN --> AUTHORIZED: 查詢確認
    UNKNOWN --> FAILED: 查詢確認 / 沖正完成
    AUTHORIZED --> CAPTURED: 請款
    AUTHORIZED --> VOIDED: 撤銷
    CAPTURED --> REFUNDED: 退款
    CAPTURED --> DISPUTED: chargeback
```

注意 **UNKNOWN** 狀態：它不是錯誤，是誠實。轉移要用條件式更新，避免兩個 webhook 同時到時互相覆蓋（第 31 堂 MVCC 的樂觀鎖）：

```sql
UPDATE payments SET status = 'CAPTURED', version = version + 1
WHERE id = $1 AND status = 'AUTHORIZED' AND version = $2;
-- 影響 0 列 = 狀態已被別人改過，重新讀取再判斷
```

## 六、冪等：同一筆錢只能扣一次

使用者連點兩下、App 逾時自動重試、webhook 重送（webhook 一定是 **at-least-once**，而且可能亂序），都可能讓同一個請求到兩次。解法是**冪等鍵（Idempotency Key）**：用戶端為每一次「付款意圖」產生一個 UUID，伺服器用唯一索引確保只處理一次。

```go
func (s *Service) CreatePayment(ctx context.Context, idemKey string, req PayReq) (*Payment, error) {
    tx, err := s.db.Begin(ctx)
    if err != nil {
        return nil, err
    }
    defer tx.Rollback(ctx)

    // idempotency_key 上有 UNIQUE 索引
    var p Payment
    err = tx.QueryRow(ctx, `
        INSERT INTO payments (idempotency_key, amount_minor, currency, status)
        VALUES ($1, $2, $3, 'CREATED')
        ON CONFLICT (idempotency_key) DO NOTHING
        RETURNING id, status`, idemKey, req.AmountMinor, req.Currency).Scan(&p.ID, &p.Status)
    if errors.Is(err, pgx.ErrNoRows) {
        // 已經有人用這把鑰匙建立過：回傳原本的結果，不要再扣一次
        return s.getByKey(ctx, idemKey)
    }
    if err != nil {
        return nil, err
    }
    // 同一個交易裡寫 outbox，之後由 worker 送到 PSP（第 59、60 堂）
    if _, err := tx.Exec(ctx, `INSERT INTO outbox (topic, payload) VALUES ('payment.submit', $1)`, p.ID); err != nil {
        return nil, err
    }
    return &p, tx.Commit(ctx)
}
```

兩個細節：(a) 同一把鑰匙但**請求內容不同**（例如金額不一樣）應該回錯誤，而不是默默回舊結果；(b) 對 PSP 呼叫時，也要把**自己的冪等鍵或訂單號傳過去**，讓下游也能去重。Stripe 的 `Idempotency-Key` 標頭就是這個用途。

處理 webhook 時同理：用 PSP 的事件 ID 建唯一索引記錄「處理過了」，重複的直接回 200；亂序的事件則依狀態機判斷，例如已經是 REFUNDED，晚到的 CAPTURED 通知就忽略。

## 七、對帳：系統說的、PSP 說的、銀行說的要一致

就算程式完全沒有 bug，三方的資料也會不一致：webhook 遺失、PSP 端手動退款、手續費和你算的不同、跨日交易被歸到不同的結算日。所以每天都要做**對帳（Reconciliation）**，通常是三方：

1. **內部帳本**：你的 payments 表與分錄。
2. **PSP / 收單行的結算報表**：每天提供的 CSV 或 SFTP 檔，列出每筆交易、費用、淨額。
3. **銀行對帳單**：實際入帳的金額（往往是一整批的淨額）。

```mermaid
flowchart LR
    L[內部帳本] --> M{比對引擎<br/>依訂單號 / RRN / PSP ID}
    R[PSP 結算報表] --> M
    M -->|完全吻合| OK[已對平]
    M -->|只有我們有| A[疑似漏通知<br/>主動查詢 PSP]
    M -->|只有 PSP 有| B[疑似漏寫入<br/>或站外操作]
    M -->|金額不符| C[手續費 / 匯率 / 部分退款<br/>人工審核]
    OK --> S[加總淨額 vs 銀行入帳]
```

實作重點：

- **比對鍵**：建立交易時就把自己的訂單號傳給 PSP（很多 PSP 叫 merchant reference），對帳時才有共同的鍵。
- **時間窗**：比較時要容許跨日，例如 23:59 的交易可能落在隔天的報表裡。
- **差異是工作項目**，不是 log：每一筆不符都要進一個待處理清單，有人負責、有結案紀錄。
- **對帳本身要可重跑**：報表可能晚到或被更正，同一天重跑要得到一致結果（又是冪等）。

你做過的「Google Pay / Apple Pay 流程加對帳」與「把可開票事件排進電子發票流程的排程任務」，本質上是同一件事：**以事件為準，用排程做最終一致性的補齊**。

## 八、PCI DSS 與 Tokenization：不要碰卡號

**PCI DSS** 是卡組織要求所有儲存、處理或傳輸卡片資料的單位遵守的安全標準（目前是 4.0 系列版本）。要點：

- 卡號（PAN）若儲存必須**無法直接讀出**（加密、截斷或 token 化）。
- **CVV/CVC 等敏感驗證資料在授權後不可保存**，加密了也不行。
- 每一台接觸到卡片資料的系統（包括 log、備份、除錯工具）都在**稽核範圍**內。

所以最好的策略是**讓卡號根本不經過你的伺服器**：

- **託管欄位 / 跳轉付款頁**：卡號輸入框是 PSP 的 iframe 或頁面，你的前端只拿到一個 token。這樣你的合規範圍會小非常多（常見的是只需填最簡單的 SAQ A 自評問卷）。
- **PSP Token**：PSP 把卡號存在它的保險庫，回給你一個 `tok_xxx` 或 `pm_xxx`。下次扣款（訂閱、一鍵付款）就用 token。這個 token 只在**這個 PSP、這個商家**有效，外洩了也無法拿去別處刷。
- **網路代碼化（Network Token）**：由卡組織發出、取代真實卡號的代碼。**Apple Pay / Google Pay** 就是這樣：手機裡存的是裝置專屬的代碼（DPAN），而不是你的真實卡號，每次付款再產生一個**一次性的密碼值（cryptogram）**。所以即使商家被入侵，偷到的代碼也不能重放。卡片換發時，網路代碼還能自動更新，訂閱扣款不會因為換卡而失敗。

工程上記得：**log 永遠不要印出完整卡號**，結構化日誌加一層遮罩（只留後四碼），在 C# 或 Go 的 logger middleware 裡統一處理比靠每個人自律可靠得多。

## 九、和你的實務連起來

- **POS（Web / Android / iOS）**：離線時能不能收款？若允許「離線授權」，就要接受事後被拒的風險，並有補送佇列（store-and-forward）。印表機出單應該在**確認成功之後**，UNKNOWN 狀態要顯示「處理中」，不能讓店員以為失敗而叫客人重刷。
- **雲端部署（Cloud Run / Docker）**：Cloud Run 可能隨時重啟或縮成零，所以送往 PSP 的請求要經過 outbox 和 worker，不要在 HTTP handler 裡「先回應、再背景呼叫」。PSP 要求固定 IP 白名單時，Cloud Run 要搭配 VPC connector 加 Cloud NAT 取得固定出口 IP，和你在 LINE 平台用固定 IP 的做法相同。
- **C#**：金額一律用 `decimal`，資料庫交易用 `TransactionScope` 或 EF Core 的 `BeginTransaction`；ASP.NET Core 可以寫一個 middleware 統一處理 `Idempotency-Key`。

## 十、重點整理

- 卡片支付 = **授權（即時、圈存）→ 請款 → 清算（批次）→ 結算（錢真的移動）**；「付款成功」不等於「錢入帳」。
- ISO 8583 = **MTI + bitmap + 資料欄位**；逾時要送 **0400 沖正**，因為逾時不等於失敗。
- FPX / DuitNow 是即時的帳戶對帳戶支付；永遠以**驗簽過的伺服器通知 + 查詢 API** 為準，不信瀏覽器導回。
- 金額用**整數或 decimal**、帳本用**雙式記帳、只新增不修改**、狀態用**有 UNKNOWN 的狀態機**。
- **冪等鍵 + 唯一索引 + outbox** 讓重試安全；每天做**三方對帳**，差異要有人結案。
- PCI DSS 的最佳解是**讓卡號不經過你**：託管欄位、PSP token、網路代碼化（Apple Pay / Google Pay）。

## 十一、小測驗（答案將於下一堂開頭公布）

1. **找 bug**：你的 FPX 整合是這樣寫的：使用者付款完被導回 `/payment/return?orderId=123&status=success`，後端看到 `status=success` 就把訂單改成 PAID 並出貨。指出至少兩個問題，並說明正確的做法。

2. **情境判斷**：POS 送出授權請求後等了 30 秒都沒有回應，店員再按一次，第二次成功了。隔天客人投訴「被扣了兩次」。說明發生了什麼事，以及系統應該怎麼設計才能避免（至少提到兩個機制）。

3. **設計**：你要為一個多商家平台設計帳本。客人付 RM200，平台抽 5% 手續費，PSP 收 1.5%，商家 T+2 收到撥款。請寫出「付款成功」與「PSP 結算入帳」兩個時間點的分錄（借貸要平衡），並說明為什麼不直接在 `merchants` 表上 `UPDATE balance = balance + 190`。

<details><summary>參考答案</summary>

1. **問題**：(a) **導回網址可以被偽造**：使用者自己在網址列打 `status=success` 就能「付款成功」，沒有驗簽也沒有核對金額；(b) **導回不一定會發生**：使用者付完款就關掉瀏覽器、網路斷掉或 App 被殺掉，錢扣了訂單卻一直沒更新；(c) **沒有冪等**：使用者重新整理頁面，可能出貨兩次；(d) 沒有核對**金額與訂單號**是否和你建立的一致。**正確做法**：導回頁只負責顯示「付款處理中」；以 FPX/PSP 的**伺服器對伺服器通知**為準，先**驗簽**，再核對訂單號、金額、幣別，用狀態機做**冪等**轉換（只有 PENDING → PAID 才出貨，用唯一索引或條件式 UPDATE 防重複）；通知遲遲沒來就用**查詢 API** 主動查；每天**對帳**補齊漏掉的。

2. **發生了什麼**：第一次授權其實**已經被發卡行核准**（錢已圈存），只是回應在路上遺失或逾時。店員重按時系統當成全新交易送出第二筆授權，所以客人被圈存或扣款兩次。**逾時不等於失敗**。**設計**（至少兩個）：(a) 逾時時把交易標成 **UNKNOWN**，自動送 **0400 沖正**取消可能已核准的那筆，或先用**查詢**確認結果，不要直接讓店員重試；(b) 每筆付款意圖帶**冪等鍵**（或重送時沿用同一個 STAN/RRN），重試只會拿到同一筆結果；(c) UI 在 UNKNOWN 時鎖住按鈕、顯示「處理中」；(d) 隔天**對帳**找出重複授權，自動作廢或退款並通知。

3. **分錄**（金額：手續費 5% = RM10，PSP 費 1.5% = RM3，商家應得 RM190）。
   **付款成功時**：
   | 科目 | 借 | 貸 |
   |---|---|---|
   | 應收 PSP | 200 | |
   | 應付商家 | | 190 |
   | 平台手續費收入 | | 10 |

   **PSP 結算入帳時**（PSP 先扣掉自己的 1.5%）：
   | 科目 | 借 | 貸 |
   |---|---|---|
   | 銀行存款 | 197 | |
   | PSP 手續費支出 | 3 | |
   | 應收 PSP | | 200 |

   之後 T+2 撥款給商家時：借「應付商家」190、貸「銀行存款」190。平台實際淨賺 10 − 3 = RM7。
   **為什麼不直接 UPDATE balance**：(a) 失去歷史，出錯時無法追查餘額怎麼來的，稽核也不會接受；(b) 並發下容易發生 lost update（第 29 堂），重試又會重複加錢；(c) 退款、拒付、部分退款都需要「再記一筆反向分錄」，不能改舊資料；(d) 雙式記帳**借貸恆等**本身就是自我檢查，加總不平就知道有 bug；(e) 對帳需要逐筆比對。餘額應該是**只新增的分錄加總**而來，需要效能時再加快照或物化欄位，並且和分錄放在同一個資料庫交易裡更新。

</details>
