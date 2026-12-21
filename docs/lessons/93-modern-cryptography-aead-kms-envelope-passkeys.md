# 第 93 堂：現代密碼學工程實務（AEAD、KMS、信封加密、Passkeys/WebAuthn）

> **整體架構定位**：這堂課站在**網路安全（第 19 堂 TLS 握手）**、**系統身分驗證（第 81 堂 OAuth2/OIDC/JWT）**與**供應鏈安全（第 85 堂 Sigstore）**之上，從「協議怎麼運作」下沉到「工程師每天寫程式該怎麼正確加密、管金鑰、做防釣魚登入」——涵蓋 **AEAD 認證加密**、**雲端 KMS 與信封加密（Envelope Encryption）**，以及正在取代傳統密碼的 **Passkeys / WebAuthn**。

---

## 0. 先公布第 92 堂小測驗重點解答

1. **SSE 串流卡頓與斷線續傳**：
   - **(a) Nginx 卡頓原因與解法**：反向代理預設開啟 **Response Buffering**（或 Gzip 緩衝），會等緩衝區滿或回應結束才吐給前端。**解法**（任選兩項以上）：① 回應 Header 加上 `X-Accel-Buffering: no` 與 `Cache-Control: no-cache`（或 Nginx 設 `proxy_buffering off;`）；② 該路徑關閉 `gzip off;`；③ 後端每寫完一個事件立刻 `Flush()`（Go `http.Flusher` / C# `Response.Body.FlushAsync()`）；④ 調大 `proxy_read_timeout`。
   - **(b) 斷線續傳**：伺服器每筆事件附上遞增的 `id: <seq>` 並把近期片段暫存在 Redis Stream／快取；瀏覽器 `EventSource` 自動重連時會帶上 `Last-Event-ID` Header，後端先補推 `id > Last-Event-ID` 的漏掉片段再接回即時串流。

2. **WebSocket 水平擴展與記憶體洩漏**：
   - **問題 ①（一半收不到）**：WebSocket 是**有狀態長連線**，客服連在 Pod A、客戶在 Pod B，Pod A 本機連線表找不到人。**解法**：加上分散式 **Backplane**（Redis Pub/Sub、NATS，或 Azure SignalR Service）跨 Pod 廣播／轉發。
   - **問題 ②（記憶體與 fd 洩漏）**：行動裝置斷網或中間 NAT 逾時回收時，伺服器收不到 TCP `FIN`，累積大量**半開連線（Half-Open Connections）**。**解法**：定期送 **Ping/Pong 心跳** + 設定 **Read/Write Deadline**，逾時立刻 `Close()` 並移出連線表；對慢速消費者的寫入 channel 設緩衝上限，塞滿就主動踢線。

3. **WebRTC NAT 穿透與架構演進**：
   - **(a) 80% vs 20% 分流**：家用 Wi-Fi 多為 **Cone NAT**，透過 **STUN** 拿到外網位址後，**ICE** 用 **UDP Hole Punching** 成功直連（不吃你的頻寬，佔 80%）；但 4G/5G 電信與企業防火牆常見 **Symmetric NAT** 或封鎖 UDP，打洞失敗後 **ICE** 自動降級走 **TURN 中繼**，所有音視訊流全經你的雲端伺服器轉發，因而吃爆 Egress 頻寬費（佔 20%）。
   - **(b) 20 人會議為何不能用 Mesh**：Mesh 每人要同時上傳 19 條加密視訊流、總連線數 $N(N-1)/2 = 190$ 條，上行頻寬與 CPU 在 5～6 人就會崩潰。**建議架構**：改用 **SFU（Selective Forwarding Unit，如 LiveKit / mediasoup / Pion）**，每人只上傳 1 條流（可搭 Simulcast），SFU 不重編碼、直接按接收端頻寬轉發封包。

---

## 一、現代密碼學的第一條鐵律：別只做「加密」，一定要用 AEAD

很多後端工程師第一次幫資料庫敏感欄位（例如客戶身分證字號、MyInvois API Secret、銀行帳號）加密時，直覺會 Google 一個「AES-256-CBC 範例」貼進程式碼。這在 2026 年的資安審查裡幾乎直接不及格，原因只有一個：**單純的加密只保證「機密性（Confidentiality）」，不保證「完整性（Integrity）」與「真實性（Authenticity）」**。

### 為什麼沒有驗證標籤（MAC）的加密會出事？
- **位元翻轉攻擊（Bit-Flipping）**：在 CBC 或 CTR 模式下，攻擊者就算看不懂密文，也能精準改動某幾個 byte，讓解密後的明文從 `role=user` 變成 `role=admn` 或讓金額錯位。
- **Padding Oracle 攻擊**：在 CBC 模式下，只要伺服器對「Padding 錯誤」跟「資料格式錯誤」回傳不同的錯誤訊息或耗時差異，攻擊者就能一 byte 一 byte 把整段密文反推回明文。

早期解法是手動做 **Encrypt-then-MAC**（先 AES-CBC 加密，再對密文算 HMAC-SHA256），但工程師常寫反順序（MAC-then-Encrypt）或忘了把 IV 一起算進 MAC。於是現代密碼學直接把兩者焊死成一個原語：**AEAD（Authenticated Encryption with Associated Data，關聯資料認證加密）**。

### AEAD 的四個輸入與兩個輸出
標準介面長這樣：

```
加密：(Key, Nonce, Plaintext, AAD)  ──▶  (Ciphertext, Auth Tag)
解密：(Key, Nonce, Ciphertext, Auth Tag, AAD)  ──▶  Plaintext 或「直接報錯（不回傳任何部分明文）」
```

工程上最主流的兩個選擇：
1. **AES-256-GCM**：現代 CPU（x86 AES-NI / ARMv8 Crypto）都有硬體加速，吞吐量極高（單核可破 GB/s），雲端與企業合規首選。
2. **XChaCha20-Poly1305**：純軟體實作就超快且抗側通道攻擊（不依賴硬體指令），**Nonce 長達 192-bit（24 bytes）**，隨機產生幾乎不可能撞號。

### AEAD 最容易踩爆的兩個地雷與一個神技巧

1. **地雷一：同一把 Key 絕不能重複使用同一個 Nonce！**
   - Nonce（Number used once）不需要保密，通常直接拼在密文前面一起存進資料庫。
   - 但在 **AES-GCM** 裡，只要同一把 Key 用了同一個 Nonce 加密兩筆不同明文，攻擊者把兩段密文做 XOR 就能直接消掉金鑰流、**洩漏明文差異，甚至直接反推出認證金鑰 $H$，從此能任意偽造合法密文**！
   - 注意 AES-GCM 的標準 Nonce 只有 **96-bit（12 bytes）**。如果你用隨機數產生 Nonce，依據生日悖論，同一把 Key 加密約 $2^{32}$（約 42 億）筆資料就會有不可忽視的碰撞風險。高頻率系統應該：**每筆換 DEK（信封加密）**、**改用 XChaCha20-Poly1305（192-bit Nonce）**，或用 **AES-GCM-SIV**（抗 Nonce 重用）。

2. **地雷二：把 Auth Tag 驗證失敗當普通錯誤吞掉或重試**
   - Tag 驗證失敗代表「密文被篡改」、「Key/Nonce 錯了」或「AAD 對不上」，**一定要立刻失敗並記錄資安告警**，絕不把未驗證的明文交給下層邏輯。

3. **神技巧：善用 AAD（Additional Authenticated Data）防止「密文置換攻擊」**
   - 想像你的多租戶 ERP 資料庫有個 `tax_credentials` 表，裡面存了各家公司的加密憑證。就算資料庫被 SQL Injection 攻破、攻擊者看不到明文，但假如他把 **A 公司的 `encrypted_secret` 複製貼上到自己（B 公司）的那一列**，再用 B 公司的帳號呼叫 API 觸發系統解密呢？
   - **解法**：加密時把「這筆資料屬於誰」的上下文（例如 `tenant_id:table:column:row_id`）放進 **AAD**。AAD 不會被加密，但會參與 **Auth Tag** 計算。一旦密文被搬到別的租戶或別的欄位，解密時帶入的 AAD 對不上，Tag 驗證直接失敗！

### C# 與 Go 實戰寫法

```csharp
// C# (.NET 8+)：System.Security.Cryptography.AesGcm
using System.Security.Cryptography;
using System.Text;

byte[] EncryptField(byte[] key, byte[] plaintext, string aadContext)
{
    byte[] nonce = RandomNumberGenerator.GetBytes(AesGcm.NonceByteSizes.MaxSize); // 12 bytes
    byte[] ciphertext = new byte[plaintext.Length];
    byte[] tag = new byte[AesGcm.TagByteSizes.MaxSize]; // 16 bytes
    byte[] aad = Encoding.UTF8.GetBytes(aadContext);    // 例如 "tenant:42:myinvois:client_secret"

    using var aes = new AesGcm(key, AesGcm.TagByteSizes.MaxSize);
    aes.Encrypt(nonce, plaintext, ciphertext, tag, aad);

    // 儲存格式：[12B nonce][16B tag][ciphertext...]
    return [.. nonce, .. tag, .. ciphertext];
}
```

```go
// Go 標準庫：crypto/aes + crypto/cipher (AES-256-GCM)
func EncryptField(key, plaintext []byte, aadContext string) ([]byte, error) {
    block, err := aes.NewCipher(key)
    if err != nil {
        return nil, err
    }
    gcm, err := cipher.NewGCM(block) // 預設 12-byte Nonce, 16-byte Tag
    if err != nil {
        return nil, err
    }
    nonce := make([]byte, gcm.NonceSize())
    if _, err := io.ReadFull(rand.Reader, nonce); err != nil {
        return nil, err
    }
    // Seal 會把 ciphertext + 16B tag 直接 append 到 nonce 後面
    return gcm.Seal(nonce, nonce, plaintext, []byte(aadContext)), nil
}
```

---

## 二、金鑰放哪裡？KMS（Key Management Service）與 HSM

演算法選對了，下一個更致命的問題是：**「那把 32-byte 的 AES Key 要放哪裡？」**

- 放進程式碼或 Docker Image？進了 Git 歷史或容器映像檔就等同公開。
- 放進 `.env` 或 K8s Secret？任何能 `kubectl exec` 或看得到設定檔的人都能把整張資料庫拖走解密；更糟的是**輪換金鑰（Key Rotation）時，你要把幾百萬筆資料全部重加密一遍**，停機與風險都極高。

### 雲端 KMS（AWS KMS / Azure Key Vault / GCP Cloud KMS）在做什麼？
KMS 的核心設計哲學很單純：**主金鑰（Master Key / KEK）永遠不離開 HSM（硬體安全模組）的邊界**。

- 你的應用程式（跑在 Docker / Azure App Service / GCP Cloud Run）透過 **Managed Identity / Workload Identity**（不需要放靜態 API Key！）向 KMS 證明身分。
- KMS 收到加密／解密請求後，在受防篡改保護的硬體裡運算，再把結果回傳給你；**誰在幾點幾分從哪個 Pod 解密了哪把金鑰，全部寫進不可竄改的稽核日誌（CloudTrail / Azure Monitor / Cloud Audit Logs）**。
- 就算整台伺服器硬碟被偷、資料庫被倒出來，沒有雲端 IAM 權限呼叫 KMS，資料就是一堆亂碼。

### 但為什麼不能把每筆資料都直接丟給 KMS 加密？
三個現實限制：
1. **大小上限**：AWS KMS `Encrypt` API 單筆明文上限只有 **4 KB**（存一份 PDF 發票或憑證檔直接爆掉）。
2. **延遲與吞吐**：每次網路往返 KMS 至少多 **5～30 ms**，加上各雲端 KMS 都有每秒呼叫配額（TPS Limit）。
3. **費用**：每百萬次 KMS API 呼叫都要計費，高頻讀寫帳單會非常精彩。

於是整個雲端世界都採用了同一套標準架構——**信封加密（Envelope Encryption）**。

---

## 三、信封加密（Envelope Encryption）：兩層金鑰的優雅分工

信封加密的概念就像寄機密文件：
- 你不把整箱文件塞進銀行金庫（KMS），而是**當場買一把新鎖（DEK，Data Encryption Key）把文件箱鎖起來**；
- 然後只把這把**小小的新鑰匙**送進銀行金庫，用銀行的**主鑰匙（KEK，Key Encryption Key）**鎖成一個「加密過的小信封（Encrypted DEK）」；
- 最後把「上鎖的文件箱（Ciphertext）」和「加密過的小信封（Encrypted DEK）」**綁在一起存進資料庫或物件儲存（S3 / Blob / GCS）**！

~~~mermaid
sequenceDiagram
    autonumber
    participant App as 後端服務 (Go / C# 容器)
    participant KMS as 雲端 KMS (HSM 內的 KEK)
    participant DB as 資料庫 / 物件儲存

    rect rgb(235, 245, 255)
    note over App,DB: 寫入流程（Envelope Encrypt）
    App->>KMS: GenerateDataKey(KeyId=KEK_v1, AES_256)
    KMS-->>App: 回傳 { Plaintext_DEK, Encrypted_DEK }
    App->>App: 本機用 Plaintext_DEK + AES-GCM + AAD 加密資料<br/>完成後立即清空記憶體中的 Plaintext_DEK
    App->>DB: 存 { Encrypted_DEK, Nonce, Tag, Ciphertext, kek_ver }
    end

    rect rgb(240, 255, 244)
    note over App,DB: 讀取流程（Envelope Decrypt）
    App->>DB: 讀取該筆加密紀錄
    DB-->>App: 回傳 { Encrypted_DEK, Nonce, Tag, Ciphertext }
    App->>KMS: Decrypt(Encrypted_DEK)（IAM 驗證 + 稽核日誌）
    KMS-->>App: 回傳 Plaintext_DEK（依內部 metadata 自動找對 KEK 版本）
    App->>App: 本機用 Plaintext_DEK + AAD 驗 Tag 並解密明文<br/>隨即清空記憶體中的 Plaintext_DEK
    end
~~~

### 信封加密帶來哪四大工程紅利？
1. **無限資料大小與零頻寬浪費**：大檔案在本機用 AES-NI 硬體全速加密，送去 KMS 的永遠只有 32 bytes 的 DEK。
2. **天然切分爆炸半徑（Blast Radius）**：每個租戶、甚至每個檔案都有獨立 DEK；就算某把 DEK 意外洩漏，也只影響那一筆資料，而且完全不用擔心 AES-GCM 的 Nonce 碰撞上限。
3. **無痛金鑰輪換（Key Rotation）**：
   - 當 KMS 開啟年度自動輪換（`KEK_v1` 升級為 `KEK_v2`），**舊資料完全不用立刻重加密**！因為 `Encrypted_DEK` 裡面自帶金鑰版本 metadata，KMS 解密時會自動用舊版本解開；新寫入的資料則自動用 `KEK_v2` 保護。
   - 若因合規要求必須淘汰 `KEK_v1`，你也只需背景批次呼叫 KMS `ReEncrypt(Encrypted_DEK)` 把 32 bytes 的小信封重新上鎖，完全不用把幾 TB 的主資料搬出來重加密！
4. **高併發效能調校（Data Key Caching）**：
   - 如果每秒要讀寫 5,000 筆資料，每筆都叫 KMS `Decrypt` 還是會撞限流。實務上會用 **AWS Encryption SDK** 或自建記憶體快取，把 `Encrypted_DEK -> Plaintext_DEK` 快取短時間（例如 TTL 5 分鐘，且限定最多加密 1,000 筆訊息或 100 MB 就強制換新 DEK），既省 99% KMS 費用，又把記憶體暴露視窗壓到最小。
   - **安全細節**：在 C# 用完 `Plaintext_DEK` 後呼叫 `CryptographicOperations.ZeroMemory(dek)`，避免明文金鑰長留 Heap 等 GC 回收甚至被 Core Dump 抓出來。

---

## 四、從密碼到無密碼：Passkeys 與 WebAuthn（FIDO2）底層原理

聊完資料加密，來看系統最常被攻破的大門——**使用者登入**。

### 為什麼「強密碼 + SMS / TOTP 6 位數驗證碼」還是擋不住現代釣魚？
這兩年企業帳密外洩的頭號元兇是 **AiTM（Adversary-in-the-Middle）即時釣魚代理**（例如 Evilginx 工具）：
1. 使用者點進假網域 `https://login-myinvois-verify.com`；
2. 假網站其實是一個透明的反向代理，把使用者輸入的**帳號、密碼、甚至即時 6 位數 Authenticator 驗證碼**，原封不動轉送給真網站；
3. 真網站驗證通過後回傳 Session Cookie，**釣魚代理順手把 Cookie 偷走**，直接接管帳號。

核心病根在於：密碼和 TOTP 都是「**共享秘密（Shared Secret）**」，誰都可以複製貼上給假網站，協定本身**完全不驗證你現在連的是不是真網域**。

### Passkeys / WebAuthn 如何從密碼學底層「把釣魚歸零」？
**WebAuthn** 是 W3C 與 FIDO2 聯盟制定的瀏覽器標準，**Passkey** 則是基於 WebAuthn、可透過系統安全元件（MacBook Touch ID / iPhone Secure Enclave / Android StrongBox / YubiKey）保存或端對端加密同步的非對稱金鑰憑證。

它的核心只有兩個動作，卻徹底顛覆了安全模型：
1. **公私鑰分離**：註冊時，裝置本地的 Authenticator 產生一對 **ECDSA P-256（或 Ed25519）** 金鑰對。**私鑰永遠不離開裝置（或安全雲端鑰匙圈）**，你的後端資料庫只存**公鑰**——就算資料庫整張外洩，駭客也無法登入任何人的帳號。
2. **瀏覽器強制執行 Origin Binding（來源綁定）**：
   - 登入時，**瀏覽器核心（不是網頁 JavaScript，駭客改不了！）**會把網址列當下真正的 `origin`（例如 `https://erp.aicde.com`）打包進 `clientDataJSON`，交給裝置硬體簽章。
   - 如果使用者誤入假網站 `https://erp-aicde.com`：
     - 首先，裝置根本找不到綁定給 `rpId = "erp-aicde.com"` 的 Passkey，連跳都不會跳出來；
     - 就算假網站硬把真網站的 Challenge 轉發過來，瀏覽器寫進 `clientDataJSON` 的 `origin` 仍是假網域，真網站後端驗簽時一比對 `origin` 不符，直接拒絕！

~~~mermaid
sequenceDiagram
    autonumber
    participant User as 使用者 + 裝置安全晶片<br/>(Touch ID / Face ID / YubiKey)
    participant Browser as 瀏覽器 / App 系統層<br/>(強制綁定真實 Origin)
    participant Server as 後端伺服器<br/>(Go / C# WebAuthn)

    Server->>Browser: 1. 下發一次性隨機 Challenge + rpId ("erp.aicde.com")
    Browser->>Browser: 2. 產生 clientDataJSON = { type, challenge, origin: "https://erp.aicde.com" }
    Browser->>User: 3. 依 rpId 找出對應私鑰，要求生物辨識解鎖 (UV)
    User->>User: 4. 在安全晶片內計算：<br/>Sig = Sign(PrivateKey, authenticatorData || SHA256(clientDataJSON))
    User-->>Browser: 5. 回傳 { credentialId, authenticatorData, signature }
    Browser-->>Server: 6. 送出 Assertion（含 clientDataJSON + 簽章）
    Server->>Server: 7. 依序驗證：<br/>① challenge 符合且未使用（防重放）<br/>② origin == 預期真網域（防釣魚）<br/>③ 用 DB 存的公鑰驗證 signature<br/>④ 檢查 flags (UP/UV) 與 signCount
    Server-->>Browser: 8. 驗證通過，簽發 Session / JWT
~~~

### 落地實務中工程師一定要知道的細節
- **Challenge 必須一次有效且綁定短 TTL（例如 2～5 分鐘）**：存進 Redis，驗過立刻刪除，防止重放攻擊（Replay Attack）。
- **UV（User Verification）vs UP（User Presence）**：`authenticatorData` 裡的 bit flags 會告訴後端，使用者是「只碰了一下安全金鑰（UP）」還是「真的通過了 Touch ID / PIN 驗證（UV）」。高敏感操作（如匯款、改金鑰）後端要強制要求 `UV = true`。
- **Sign Counter（簽章計數器）**：硬體金鑰（如 YubiKey）每次簽章會遞增 `signCount`，若後端發現收到比上次小的數字，代表金鑰可能被非法複製（注意：雲端同步型 Passkeys 如 iCloud Keychain 多半固定回傳 `0`，程式裡要做區分，別誤殺正常用戶）。
- **現成成熟套件（千萬別自己手刻 CBOR/COSE 解析）**：
  - **C# / .NET**：`Fido2NetLib`（可直接整合進 ASP.NET Core Identity）。
  - **Go**：`github.com/go-webauthn/webauthn`。
  - **Flutter App**：搭配 iOS `Associated Domains`（`apple-app-site-association`）與 Android `Digital Asset Links`（`assetlinks.json`），就能讓手機 App 與網頁共用同一組 Passkey！

---

## 五、現代密碼學工程實務速查表（該用什麼 vs 該淘汰什麼）

| 使用場景 | 現代標準首選 | 應該淘汰／避開 | 工程備註 |
| :--- | :--- | :--- | :--- |
| **對稱加密（欄位／檔案）** | **AES-256-GCM** 或 **XChaCha20-Poly1305** | AES-ECB、AES-CBC（無 MAC）、DES/3DES | 一定要用 AEAD；善用 AAD 綁定租戶與欄位 ID |
| **金鑰管理與資料庫加密** | **雲端 KMS + 信封加密（KEK/DEK）** | 硬編碼金鑰、單一靜態 `.env` Key | 容器用 Managed/Workload Identity 存取 KMS |
| **使用者密碼雜湊（若仍保留密碼）** | **Argon2id**（次選 scrypt / bcrypt） | MD5、SHA-1、單純 SHA-256 | SHA-256 太快，GPU 每秒可暴力算幾百億次 |
| **數位簽章 / JWT / Token** | **Ed25519** 或 **ECDSA P-256 (ES256)** | RSA-1024、HMAC 用弱短密鑰 | Ed25519 簽章短、速度快、不依賴隨機數品質 |
| **金鑰衍生（從主秘密派生子金鑰）** | **HKDF-SHA256** | 直接字串拼接做 SHA-256 | 用 `info` 參數區分用途（Domain Separation） |
| **高安全登入（取代密碼+簡訊）** | **Passkeys / WebAuthn（FIDO2）** | SMS OTP、純密碼、自製圖片驗證碼 | 原生綁定 Origin，徹底防禦 AiTM 釣魚代理 |

---

## 六、今日小測驗（共 3 題）

1. **AEAD 的 Nonce 與 AAD 實戰除錯**：
   你在審核同事寫的一段 Go／C# 資料庫欄位加密程式，用來加密多租戶 ERP 裡各公司的 `api_secret` 欄位。你發現了兩個寫法：
   - 寫法 A：為了方便除錯，同事把 `nonce` 寫死成全零的 12 bytes（`[]byte{0,0,...,0}`），並用同一把全域 Key 加密所有公司的 `api_secret`。
   - 寫法 B：同事把 `nonce` 改成每次隨機產生了，但加密時 `AAD` 傳了 `nil`（空的）。
   - 請分別說明 **寫法 A** 與 **寫法 B** 在實務上會導致什麼具體資安風險，以及該怎麼修正？

2. **信封加密的效能瓶頸與金鑰輪換**：
   你替客戶設計的文件儲存服務採用了「雲端 KMS + 信封加密」：每份合約 PDF 都用一把獨立的 DEK（AES-256-GCM）加密，並把 `Encrypted_DEK` 與密文一起存進 Azure Blob / GCS。
   - (a) 上線後客戶導入了稽核自動化腳本，每秒突然湧入 3,000 次讀取請求，結果 KMS API 直接報 `ThrottlingException`（限流）且延遲飆升。在不放棄 KMS 安全性的前提下，你該如何優化這個架構？
   - (b) 一年後資安政策要求將 KMS 主金鑰從 `KEK_v1` 輪換到 `KEK_v2`，且 30 天後要停用 `KEK_v1`。目前系統裡已有 500 萬份、總計 10 TB 的加密 PDF。你需要把這 10 TB 的 PDF 全部下載下來重新加密嗎？請說明最省成本的做法。

3. **Passkeys / WebAuthn 為何能防釣魚？**：
   客戶公司的財務部門原本已經全面啟用「強密碼 + Google Authenticator（TOTP 6 位數驗證碼）」，卻還是被釣魚網站盜走了登入 Session。你想說服他們導入 **Passkeys（WebAuthn）**。
   - (a) 請用一句話說明為什麼 TOTP 擋不住 **AiTM 釣魚代理**，並從 WebAuthn 登入流程中的 **`rpId`、`clientDataJSON.origin` 與硬體簽章** 解釋為什麼 Passkeys 能擋住這種攻擊？
   - (b) 導入後，後端開發團隊問：「既然都用非對稱簽章了，那每次登入還需要伺服器先發一個隨機 `challenge` 並存 Redis 嗎？直接請前端簽當下的 Unix Timestamp 不行嗎？」請指出用 Timestamp 替代伺服器端一次性 `challenge` 會有哪些漏洞。

<details><summary>參考答案</summary>

1. **AEAD 的 Nonce 與 AAD 實戰除錯**：
   - **寫法 A（固定 Nonce + 同一把 Key）**：這是 **AES-GCM 的致命死罪**。同一把 Key 重複使用 Nonce 加密多筆明文時，攻擊者把兩段密文做 XOR 就能消掉金鑰流、推知明文關聯，更嚴重的是能直接反推出 GCM 的認證金鑰 $H$，從此可以任意偽造合法密文與 Tag。**修正**：每次加密都必須用密碼學安全亂數產生全新 Nonce（或改用 192-bit Nonce 的 XChaCha20-Poly1305／搭配信封加密讓每筆換 DEK），並將 Nonce 連同密文一起存進資料庫。
   - **寫法 B（AAD 為空）**：這會留下**密文置換攻擊（Ciphertext Swapping）**漏洞。若攻擊者透過權限漏洞或 DB 寫入權限，把 A 公司的 `encrypted_api_secret` 複製貼上到自己（B 公司）那一列，系統解密時因為不綁定上下文，會乖乖解出 A 公司的明文。**修正**：加密與解密時都把不可偽造的紀錄上下文（例如 `tenant_id:table:column:row_id`）傳入 **AAD**，讓 Auth Tag 綁死這份密文的歸屬位置。

2. **信封加密的效能瓶頸與金鑰輪換**：
   - **(a) 解決 KMS 限流與延遲**：導入 **Data Key Caching（本機記憶體 DEK 快取）**（或對同租戶／批次共用短生命週期 DEK）。把 `Encrypted_DEK -> Plaintext_DEK` 快取在記憶體中並設嚴格上限（例如 TTL 3～5 分鐘、寫入時限制每把 DEK 最多加密 N 筆訊息或 M MB 資料即淘汰換新），大幅減少 99% KMS 網路呼叫，同時將記憶體暴露視窗控制在極短時間內。
   - **(b) 10 TB PDF 輪換 KEK**：**完全不需要下載重加密這 10 TB 的 PDF！** 因為 PDF 是用各自的 DEK 加密的，KEK 只包住了 32 bytes 的 `Encrypted_DEK`。只要跑一個背景批次任務，讀出這 500 萬筆 metadata 裡的 `Encrypted_DEK`，呼叫 KMS 的 **`ReEncrypt`**（從 `KEK_v1` 轉加密成 `KEK_v2`），再更新資料庫／物件 metadata 的 `Encrypted_DEK` 欄位即可，總傳輸量不到幾百 MB。

3. **Passkeys / WebAuthn 為何能防釣魚？**：
   - **(a) 為何 TOTP 擋不住而 Passkeys 擋得住**：TOTP 是可複製轉貼的「共享秘密」，AiTM 釣魚代理只要即時轉發使用者的密碼與 6 位數驗證碼就能偷走 Session。而 WebAuthn 中，裝置只會針對符合當前真網域的 **`rpId`** 取出私鑰，且由**瀏覽器核心**把真實網址列寫進 **`clientDataJSON.origin`** 一起簽章；釣魚網站的假網域既觸發不了真網域的 Passkey，就算轉發 Challenge，簽出來的 `origin` 也是假網域，真網站後端驗簽必然失敗。
   - **(b) 為何不能用 Unix Timestamp 替代伺服器端一次性 Challenge**：① **重放視窗（Replay Window）**：為了容忍用戶端與伺服器時鐘誤差，後端勢必要允許前後 30～60 秒的 Timestamp 窗口，攻擊者若攔截到該 Assertion 就能在時間窗內重複登入（除非後端記下所有用過的簽章，反而比存 Challenge 更麻煩）；② **時鐘偏移導致正常用戶失敗**：用戶裝置時間不準就會一直被拒；③ **缺乏伺服器隨機熵**：攻擊者甚至可以事先誘騙裝置對未來某個時間點預簽（Pre-computation）。因此標準 WebAuthn 強制由伺服器產生高熵隨機 `challenge`、存進短 TTL 快取並**驗過即焚（One-time use）**。

</details>
