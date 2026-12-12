# 第 74 堂：PKI、mTLS 與零信任

> 位置：**進階主題第三組的第二堂**，橫跨「網路」和「分散式系統」兩層。第 19 堂我們講了 TLS 握手，但只講了「瀏覽器怎麼確認網站是真的」。這堂往上一層：**一整套「誰可以為誰擔保」的制度（PKI）**、**服務之間互相驗明正身（mTLS）**，以及現代雲端的安全思路 **零信任（Zero Trust）**：不因為你在公司內網就相信你。下一堂（第 75 堂 Service mesh 與 Envoy）會講怎麼把這些自動化到幾百個微服務上。

## 0. 先公布第 73 堂測驗答案（完整版在第 73 堂頁面的「參考答案」）

1. **(a)** 最可能是 **RDB 快照時的 fork**。30 GB 的行程 fork 時要複製頁表，主執行緒會停住；快照期間寫入又會觸發 copy-on-write。SLOWLOG 只算命令本身的時間，所以看不到。用 `INFO stats` 的 `latest_fork_usec`、`LATENCY LATEST` 對照延遲飆高的時間點。**(b)** 關閉 Transparent Huge Pages、只在 replica 做持久化、分片成多個較小的實例、留足記憶體避免 swap。
2. **(a)** Redis 只用一條主執行緒執行命令，刪一個 800 萬成員的 set 是 O(N)，其他所有命令都得排隊等。**(b)** 改用 **`UNLINK`**（或開 `lazyfree-lazy-user-del`），讓背景執行緒去釋放記憶體；長期則拆掉 big key，並設 TTL。
3. **(a)** 「讀 → 判斷 → 寫」不是原子操作，多台伺服器會同時讀到 99、都放行（race condition）。**(b)** 用 `INCR`（原子操作）加上「每分鐘一個 key」和 `EXPIRE`，最好放在 Lua 或 `MULTI/EXEC` 裡一起做。第 77 堂會再細講限流。

## 1. 核心問題：你怎麼知道對面是誰？

加密很容易：雙方用 Diffie-Hellman 協商出一把金鑰就好（第 19 堂）。難的是**身分**。如果你連到的其實是攻擊者，那你只是「很安全地」把密碼交給了壞人。這就是中間人攻擊（MITM）。

現實世界的解法是**找一個雙方都信任的第三方來擔保**。就像你去銀行開戶，行員不認識你，但他信任政府發的身分證（MyKad）。政府就是「發證機關」。

網路世界的對應：

| 現實 | 網路 |
|---|---|
| 身分證 | **憑證（Certificate）** |
| 政府 | **CA（Certificate Authority，憑證機構）** |
| 防偽鋼印 | **數位簽章** |
| 「這張證是政府發的嗎？」 | 用 CA 的**公鑰**驗證簽章 |

**PKI（Public Key Infrastructure，公開金鑰基礎建設）** 就是這整套制度：誰能發證、證怎麼發、怎麼驗、怎麼作廢。

## 2. 三個積木：公鑰、簽章、憑證

**(1) 公鑰／私鑰**：一對數學上相關的金鑰。私鑰自己藏好，公鑰可以公開。用私鑰簽的東西，任何人用公鑰都能驗證「真的是持有私鑰的人簽的」，但沒有私鑰就偽造不出來。

**(2) 數位簽章**：先對內容算雜湊（例如 SHA-256），再用私鑰對雜湊簽名。內容改了一個 byte，驗證就會失敗。

**(3) 憑證（X.509）**：其實就是一份「被 CA 簽過名的聲明」，內容大致是：

~~~
Subject:       CN=api.aicde.my            ← 這張證屬於誰
SAN:           DNS:api.aicde.my, DNS:*.aicde.my   ← 實際比對用的名稱
Public Key:    (api.aicde.my 的公鑰)
Issuer:        CN=R11, O=Let's Encrypt     ← 誰發的
Validity:      2026-12-01 ~ 2027-03-01     ← 有效期間
Key Usage:     Digital Signature
Ext Key Usage: TLS Web Server Authentication
Signature:     (Issuer 用自己的私鑰簽的)
~~~

重點：**憑證本身是公開的，不是秘密**。真正要保護的是對應的**私鑰**。拿到別人的憑證沒有用，因為你無法在握手時證明自己持有私鑰。

> 現在瀏覽器只看 **SAN（Subject Alternative Name）**，不看 CN。你在 Go 裡遇到 `x509: certificate is not valid for any names`，通常就是 SAN 裡沒有你連的那個名稱。

## 3. 信任鏈：從根 CA 到你的伺服器

CA 不會直接用最重要的那把金鑰去簽每一張網站憑證，而是分層：

~~~mermaid
flowchart TD
    R["根 CA（Root CA）<br/>自簽、預裝在作業系統/瀏覽器<br/>私鑰離線鎖在保險庫"] -->|簽發| I["中繼 CA（Intermediate CA）<br/>日常線上簽證用"]
    I -->|簽發| L["葉憑證（Leaf）<br/>api.aicde.my"]
    T["你的電腦的信任庫<br/>macOS Keychain / /etc/ssl/certs"] -.預先信任.-> R
~~~

驗證時是**由下往上**一路檢查：

1. 伺服器在握手時送出「葉憑證 + 中繼憑證」（**不需要**送根憑證）；
2. 客戶端用中繼 CA 的公鑰驗證葉憑證的簽章；
3. 用根 CA 的公鑰驗證中繼憑證的簽章；
4. 根 CA 在本機信任庫裡 → 整條鏈成立。

為什麼要中繼 CA？因為**根 CA 的私鑰一旦外洩，整個世界都要更新信任庫**。把根鎖在離線的硬體（HSM）裡，平常只用中繼 CA；中繼 CA 出事時，用根 CA 把它作廢、再發一個新的就好。這和你在雲端把 root 帳號鎖起來、日常只用 IAM 角色是同一個想法。

## 4. 驗證一張憑證時，客戶端到底檢查了什麼

1. **簽章鏈**能一路接到信任的根；
2. **現在時間**在有效期間內（所以機器時鐘不準會出錯，還記得第 37 堂嗎？）；
3. 你連的名稱出現在 **SAN** 裡；
4. **用途**正確（伺服器憑證不能拿來當客戶端憑證，反之亦然）；
5. **沒有被作廢**。

第 5 點最麻煩。私鑰外洩了，但憑證還有半年才到期，怎麼辦？

- **CRL（作廢清單）**：CA 定期發佈一份黑名單。缺點是清單很大、更新慢。
- **OCSP**：客戶端即時問 CA「這張還有效嗎？」。缺點是慢、洩漏隱私（CA 知道你在連哪個網站），而且 CA 連不上時瀏覽器多半選擇「當作有效」（soft-fail），等於沒防到。
- **OCSP Stapling**：由伺服器先去問好、把結果「釘」在握手裡一起送。

現在業界的答案越來越傾向：**乾脆把憑證效期縮短**。效期只有幾天甚至幾小時，外洩了也很快自然失效，不太需要作廢機制。公開網站憑證的最長效期正在逐步縮短（CA/Browser Forum 已通過時程，最終會降到 47 天），內部服務常見做法是 24 小時甚至更短。**效期短的前提是全自動續期**，這就是 ACME 協定（Let's Encrypt、cert-manager）存在的原因。

## 5. mTLS：不只客戶端驗伺服器，伺服器也驗客戶端

一般 HTTPS 是**單向**的：瀏覽器驗網站，網站不驗你（你的身分是之後用密碼、cookie、JWT 證明的）。

**mTLS（mutual TLS，雙向 TLS）**：伺服器也要求客戶端出示憑證，雙方都要證明自己持有私鑰。在第 19 堂的 TLS 1.3 握手上多了三樣東西：

~~~mermaid
sequenceDiagram
    participant C as 訂單服務（客戶端）
    participant S as 付款服務（伺服器）
    C->>S: ClientHello
    S->>C: ServerHello + Certificate（付款服務的憑證）<br/>+ CertificateRequest（請出示你的憑證）<br/>+ CertificateVerify + Finished
    Note over C: 驗證伺服器憑證鏈與 SAN
    C->>S: Certificate（訂單服務的憑證）<br/>+ CertificateVerify（用私鑰簽握手內容）<br/>+ Finished
    Note over S: 用內部 CA 驗證客戶端憑證<br/>讀出身分：order-service
    S-->>C: 加密的應用資料
~~~

**CertificateVerify** 是關鍵：客戶端用自己的私鑰對「到目前為止的握手內容」簽名。所以偷到憑證檔案沒用，必須有私鑰才過得了這一步；而且簽的是這次握手的內容，錄下來重放也沒用。

mTLS 通常用**公司自己的內部 CA**，而不是 Let's Encrypt。因為你要驗的是「這是不是我們家的 order-service」，不是「這是不是某個公開網域」。

### Go 的寫法（伺服器端）

~~~go
caPEM, _ := os.ReadFile("internal-ca.pem")
pool := x509.NewCertPool()
pool.AppendCertsFromPEM(caPEM)

srv := &http.Server{
    Addr: ":8443",
    TLSConfig: &tls.Config{
        ClientCAs:  pool,                           // 只信任內部 CA 簽的客戶端
        ClientAuth: tls.RequireAndVerifyClientCert, // 沒證或驗不過就斷線
        MinVersion: tls.VersionTLS13,
    },
}
http.HandleFunc("/pay", func(w http.ResponseWriter, r *http.Request) {
    caller := r.TLS.PeerCertificates[0].URIs // 讀出對方身分，再做授權判斷
    _ = caller
})
srv.ListenAndServeTLS("payment.crt", "payment.key")
~~~

客戶端就在 `tls.Config` 裡放 `Certificates`（自己的憑證和私鑰）和 `RootCAs`（信任的內部 CA）。

### C# / ASP.NET Core

在 Kestrel 設 `ClientCertificateMode.RequireCertificate`，再加 `AddAuthentication().AddCertificate(...)`，驗過的憑證會變成 `HttpContext.User` 裡的 claims，之後就能像平常一樣用 `[Authorize]` 做授權。

## 6. 零信任：「在內網」不等於「可以信任」

傳統的「城堡加護城河」模型：防火牆和 VPN 擋在外面，**進了內網就全都信任**。問題是，只要一台員工筆電被釣魚攻破，攻擊者就能在內網橫向移動，把資料庫、管理後台一個個摸過去。

Google 在 2010 年左右被入侵（Operation Aurora）之後推出 **BeyondCorp**，這也成了零信任的代表案例。核心原則：

1. **網路位置不代表任何信任**：在辦公室、在咖啡廳、在同一個 VPC 裡，待遇都一樣；
2. **每個請求都要驗證身分**：使用者要驗、**機器和服務也要驗**；
3. **最小權限**：驗了身分之後還要授權。order-service 只能呼叫 payment 的 `/pay`，不能呼叫 `/admin`；
4. **持續評估**：憑證短效期、裝置狀態、異常行為都可能讓權限被收回。

~~~mermaid
flowchart LR
    subgraph OLD["傳統：信任網路位置"]
        A1[內網任何機器] -->|直接放行| B1[付款服務]
    end
    subgraph NEW["零信任：信任經過驗證的身分"]
        A2[order-service<br/>持短效憑證] -->|mTLS + 授權政策| B2[付款服務]
        A3[被入侵的筆電<br/>沒有有效身分] -.拒絕.-> B2
    end
~~~

### 服務的「身分證」從哪來：SPIFFE

幾百個容器隨時在建立、銷毀，IP 一直變，不可能拿 IP 當身分。**SPIFFE** 是一個開放標準，給每個工作負載一個 ID：

~~~
spiffe://aicde.my/ns/prod/sa/order-service
~~~

這個 ID 會放進一張短效 X.509 憑證的 SAN（URI 欄位）裡，叫做 **SVID**。實作 **SPIRE** 會在節點上跑一個 agent，確認「這個行程真的是 order-service 的 Pod」（看 Kubernetes service account、節點身分等），然後發給它一張只活一小時的憑證，並且自動輪替。

你其實已經用過同樣的想法：AWS 的 IAM Role for EC2/EKS、GCP 的 Workload Identity，都是「平台證明你是誰，發給你短效憑證」，讓你不用把長期有效的 access key 寫進 Docker image。

## 7. 實務上最常踩的坑

| 症狀 | 原因 | 正確做法 |
|---|---|---|
| `x509: certificate signed by unknown authority` | 信任庫裡沒有那個 CA；或伺服器沒送中繼憑證 | 把內部 CA 加進 `RootCAs`；伺服器設定 fullchain |
| 只在精簡 Docker image 裡出錯 | 映像檔沒裝 `ca-certificates` | 裝 CA bundle，或用多階段建置複製進去 |
| `certificate has expired or is not yet valid` | 憑證過期，或容器、VM 時鐘不準 | 自動續期 + 到期監控；校時（NTP） |
| 憑證過期導致半夜全站掛 | 靠人工記得續期 | ACME / cert-manager 自動化，提前 1/3 效期續 |
| 私鑰出現在 Git 或 image 裡 | 為了方便直接 COPY 進去 | 用 Secret 管理工具掛載，或由 SPIRE/雲端在執行時發放 |
| `InsecureSkipVerify: true` 上線了 | 開發時偷懶 | 這等於關掉身分驗證，只剩加密，MITM 照樣成功 |

## 8. 小結

- **PKI** 解決的是「身分」，不是「加密」。憑證 = CA 簽過名的「這把公鑰屬於某某」。
- **信任鏈**：根 CA（離線）→ 中繼 CA → 葉憑證，客戶端由下往上驗。
- **作廢很難**，所以趨勢是**短效憑證 + 全自動續期**。
- **mTLS** 讓服務之間互相驗證，**CertificateVerify** 證明對方真的持有私鑰。
- **零信任**：不信任網路位置，每個請求都驗身分、做授權；SPIFFE/SPIRE 給工作負載發短效身分。
- 下一堂會看到 **Service mesh** 如何讓每個服務「不改一行程式」就自動有 mTLS。

## 小測驗

1. 你的 Go 服務在 MacBook 上呼叫公司內部 API 一切正常，但打包成 `alpine` 或 `scratch` Docker image 部署後，出現 `x509: certificate signed by unknown authority`。(a) 列出兩個可能原因。(b) 正確的修法是什麼？為什麼不能用 `InsecureSkipVerify` 解決？

2. 公司內部的付款服務只靠「來源 IP 在 10.0.0.0/8 內」就放行管理 API。某天一位員工的筆電被釣魚入侵，攻擊者透過 VPN 進來，把管理 API 都呼叫了一遍。(a) 這個設計違反了零信任的哪些原則？(b) 用本堂的工具（mTLS、服務身分、授權政策）重新設計。

3. 某個服務的私鑰不小心被推到公開 GitHub repo，對應的憑證還有 11 個月才到期。(a) 為什麼單靠「作廢憑證」不一定擋得住攻擊者？(b) 如果一開始就用 SPIRE 發 1 小時效期的憑證，情況有什麼不同？還需要做什麼？

<details><summary>參考答案</summary>

1. **(a)** 任兩個：① 精簡映像檔裡**沒有 CA bundle**（`alpine` 要 `apk add ca-certificates`，`scratch` 什麼都沒有），而 Mac 上 Go 用的是系統 Keychain，裡面有公司 IT 裝的內部根 CA；② 內部 API 用的是**公司內部 CA**，只裝在員工 Mac 的信任庫裡，容器裡沒有；③ 伺服器**沒送中繼憑證**，macOS 的驗證器可能會用憑證裡的 AIA 網址自己去抓中繼憑證、或用快取補上，Linux 上的 Go 不會，所以鏈接不起來。**(b)** 在映像檔裡裝 `ca-certificates`（scratch 可以從建置階段把 `/etc/ssl/certs/ca-certificates.crt` 複製過去），並把內部根 CA 加進信任庫或程式的 `RootCAs`；伺服器端改送 fullchain（葉憑證 + 中繼憑證）。`InsecureSkipVerify` 會**完全跳過身分驗證**，連線仍然加密，但你不知道對面是誰，中間人可以拿自己的憑證冒充，等於把第 1 節的問題原封不動放回來。

2. **(a)** 違反了：① **用網路位置代表信任**（在 10.x 內就放行）；② **沒有驗證每個請求的身分**，不知道是哪個服務或哪個人在呼叫；③ **沒有最小權限**，任何內網來源都能碰管理 API；④ 沒有持續評估或監控，被入侵的裝置照樣能用。**(b)** 付款服務改成**強制 mTLS**，只接受內部 CA（或 SPIRE）簽發的憑證；每個呼叫者有自己的身分（例如 `spiffe://aicde.my/ns/prod/sa/order-service`）；加上**授權政策**：order-service 只能呼叫 `/pay`，管理 API 只允許 `admin-console` 這個服務，而且人員操作還要再經過 SSO + MFA 和裝置檢查（BeyondCorp 式的存取代理）。憑證短效期、自動輪替；所有拒絕和管理操作都寫入稽核日誌並告警。這樣即使筆電被入侵，它也沒有合法的服務身分，拿不到憑證，連 TLS 握手都過不了。

3. **(a)** 作廢要靠客戶端真的去檢查：CRL 有更新延遲、客戶端可能根本沒下載；OCSP 多半是 soft-fail，查不到就當作有效，攻擊者只要擋掉 OCSP 請求就能繼續用；很多內部服務的 Go/C# 客戶端預設**根本不檢查作廢**。所以接下來 11 個月內，攻擊者都可能用這把私鑰冒充這個服務。**(b)** 1 小時效期的憑證，最多 1 小時後就自然失效，攻擊時間窗從 11 個月縮成不到 1 小時，而且不用依賴作廢機制。不過仍然要：立刻輪替（產生新金鑰，不要沿用舊的）、確認 SPIRE 不會再發證給舊身分、檢查那段時間的存取日誌、從 Git 歷史清除私鑰（用 `git filter-repo` 等工具，並假設它已經被別人拿走），以及從根本改善：私鑰不應該是檔案，應該在執行時由 SPIRE 或雲端平台發放，只放在記憶體裡。

</details>
