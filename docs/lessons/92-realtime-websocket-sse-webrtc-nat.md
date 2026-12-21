# 第 92 堂：現代即時通訊底層（WebSocket、SSE、WebRTC、NAT 穿透 ICE/STUN/TURN）

> **整體架構定位**：這堂課站在**網路通訊層（第 14 堂 IP 與路由、第 15 堂 TCP、第 17 堂 UDP/QUIC、第 19 堂 TLS、第 20 堂 Socket 與 C10K、第 21 堂 L4/L7 負載平衡）**之上，補齊傳統「HTTP 請求-回應」模型之外的即時通訊拼圖——從最輕量的單向串流 **SSE**、全雙工長連線 **WebSocket**，一路深入到低延遲音視訊的 **WebRTC**，以及網路工程裡最棘手的 **NAT 穿透（STUN / TURN / ICE）**。

---

## 0. 先公布第 91 堂小測驗重點解答

1. **決定性重播（Deterministic Replay）與 NDE**：
   - **(a) 兩個地雷與修法**：
     1. `for sku, item := range order.Items`：Go 的 `map` 迭代順序是隨機的，重播時呼叫 `CheckStockActivity` 的順序可能與 Event History 不同而觸發 NDE。**修法**：先把 `sku` 收集成 slice，`slices.Sort(skus)` 排序後再迭代。
     2. `time.Now()`：直接讀本機時鐘，重播若跨過週日會走進不同分支。**修法**：改用 `workflow.Now(ctx)`，取得記錄在 Event History 中的決定性時間。
   - **(b) 為何 Activity 仍須冪等**：Replay 只對「已將 `ActivityTaskCompleted` 寫入 History」的步驟直接回傳快取結果。若 Activity 已經扣款成功，但在回報給 Temporal Server 前斷線或當機，Server 逾時後會重試，導致外部金流收到第二次請求。因此必須把 `WorkflowID + ActivityID` 當作 **Idempotency Key** 傳給金流 API。
2. **長生命週期 Workflow 與 `Continue-As-New`**：
   - **(a)** 每小時一輪、跑兩年會累積數萬筆事件，導致每次 Replay 延遲與記憶體暴增，並觸及 Temporal Server 的 Event History 上限（預設約 50,000 筆）而被強制終止。
   - **(b)** 每跑滿固定輪數（或偵測 `workflow.GetInfo(ctx).GetContinueAsNewSuggested()`），將目前累積狀態打包為輸入參數，回傳 `workflow.NewContinueAsNewError(ctx, BillingWorkflow, nextState)`，原子性開啟一條 History 歸零的新 Run 接續執行。
3. **線上熱升級與版本相容**：
   - 直接部署會讓 20,000 筆舊訂單在 7 天後被 `TimerFired` 喚醒重播時，新版程式碼發出 `ScheduleActivity(SendSmsActivity)`，但舊 History 記的是 `TimerStarted`，全部引爆 NDE 卡死。
   - **修法**：使用 `workflow.GetVersion(ctx, "add-sms-reminder", workflow.DefaultVersion, 1)` 包裹新 Activity；舊訂單重播時沒有該 Marker 會拿到 `DefaultVersion` 安全跳過，新訂單拿到 `1` 並寫入 Marker 正常執行，等 7 天後所有舊流程結束即可清掉分支。

---

## 一、為什麼傳統 HTTP 撐不起即時通訊？三條現代路線

傳統 HTTP 是嚴格的 **Request-Response（一問一答）**：客戶端不問，伺服器就不能主動開口。早期為了做聊天室或即時看板，工程師發明了兩種「土法煉鋼」：

- **Short Polling（短輪詢）**：前端每隔 2 秒發一次 `GET /messages`。99% 都是「沒新資料」的空跑，白燒頻寬與資料庫連線，且延遲最高就是輪詢間隔。
- **Long Polling（長輪詢）**：伺服器收到請求後先不回，把連線「掛著」等有新資料（或 30 秒逾時）才回，前端收到立刻再發下一條。雖然省了一點空跑，但每次推播還是要重新走完整的 HTTP Header 與請求生命週期。

現代系統根據**方向性、延遲容忍度、資料型態**，演化出三條主流協定路線：

| 維度 | SSE（Server-Sent Events） | WebSocket | WebRTC |
|---|---|---|---|
| **通訊方向** | 單向（Server → Client） | 全雙工（雙向同時傳） | 全雙工（支援 P2P 或經 SFU） |
| **底層傳輸** | HTTP/1.1 或 HTTP/2（TCP） | 獨立二進位 Frame（TCP） | **UDP**（RTP/SRTP/SCTP over DTLS） |
| **延遲特性** | 低（受 TCP 隊頭阻塞影響） | 極低（仍受 TCP 隊頭阻塞） | **超低延遲**（可容忍掉包不重傳） |
| **防火牆／代理友善度** | 最高（就是普通 HTTP） | 中高（需代理支援 `Upgrade`） | 較低（常須 STUN/TURN 穿透 NAT） |
| **斷線重連機制** | 瀏覽器內建 `EventSource` + `Last-Event-ID` | 需自己寫重連與心跳 | 內建 ICE Restart 機制 |
| **典型場景** | **AI LLM Token 串流**、股價推播、通知列、進度條 | 聊天室、協作白板、POS 即時看板、線上遊戲文字/狀態 | 視訊／語音通話、螢幕分享、即時 AI 語音對話 |

---

## 二、SSE（Server-Sent Events）：AI 時代的低調王者

你有沒有想過：為什麼 OpenAI、Gemini、Claude 的串流 API（打字機效果）幾乎清一色用 **SSE**，而不用 WebSocket？

因為 **SSE 的本質就只是一條「不急著關閉」的普通 HTTP 回應**！

1. 客戶端送出普通的 `GET`（或 LLM API 常用的 `POST` 搭配 `fetch` 讀 `ReadableStream`）。
2. 伺服器回傳標頭 `Content-Type: text/event-stream`，且不送 `Content-Length`（走 `Transfer-Encoding: chunked` 或 HTTP/2 Data Frame）。
3. 伺服器每生成一個 Token，就往回應串流裡寫入一段純文字事件，以**兩個換行（`\n\n`）**作為訊息邊界，並立刻 `Flush()`：

~~~text
id: 42
event: token
data: {"delta": "你好"}

id: 43
event: token
data: {"delta": "，世界"}

~~~

### 為什麼 SSE 在雲端架構裡特別香？
- **天然吃透 HTTP/2 多工**：早期 HTTP/1.1 瀏覽器對同一網域最多只開 6 條連線，開幾個分頁就塞爆；但換成 **HTTP/2** 後，多個 SSE 串流共享同一條 TCP 連線的不同 Stream（預設可並發 100+ 條），完全無痛。
- **與現有基礎設施 100% 相容**：認證 Header、Cookie、CORS、API Gateway、WAF、Cloudflare、Kubernetes Ingress 全部不用改規則。
- **內建斷線續傳**：瀏覽器的 `EventSource` 斷線時會自動重連（可由伺服器透過 `retry: 3000` 指定毫秒數），並自動帶上 `Last-Event-ID: 43` Header，後端只要從第 44 筆補推即可。

### 實務第一大地雷：反向代理緩衝（Proxy Buffering）
這幾乎是每個用 Go 或 C# 寫 SSE 的工程師第一次上線必踩的坑：本機 `localhost` 測試逐字吐出很絲滑，一部署到 Nginx / AWS ALB / Cloudflare 後面，畫面竟然卡住 10 秒，最後一口氣全部噴出來！

原因是反向代理預設會 **Buffer 回應**（湊滿 4KB～8KB 才送給客戶端以節省封包）。解法必須**前中後三處配合**：
1. **後端程式**：每寫完一筆事件一定要主動 Flush。
   - Go：`flusher, _ := w.(http.Flusher); flusher.Flush()`
   - C#（ASP.NET Core）：`await Response.Body.FlushAsync(ct);`（.NET 10 甚至內建 `TypedResults.ServerSentEvents`）
2. **回應標頭**：加上 `Cache-Control: no-cache` 與 `X-Accel-Buffering: no`（直接叫 Nginx 關閉這條請求的代理緩衝）。
3. **代理設定**：Nginx 關閉 `proxy_buffering off;`、關閉該路徑的 gzip（壓縮演算法會先吞資料湊 block 才輸出），並拉長 `proxy_read_timeout`，否則閒置 60 秒就會被 Nginx 砍斷。

---

## 三、WebSocket：從 HTTP 升級出來的全雙工 TCP 通道

當你需要**客戶端與伺服器高頻雙向互傳**（例如即時聊天室、多人協作、線上看板雙向指令），SSE 單向的限制就不夠用了（每次客戶端講話都要另發一次 HTTP POST）。這時候輪到 **WebSocket（RFC 6455）** 登場。

### 1. Handshake：披著 HTTP 外皮的協定切換
WebSocket 為了能順利穿過只放行 80 / 443 Port 的企業防火牆，連線第一步故意走標準 HTTP/1.1：

~~~mermaid
sequenceDiagram
    participant C as Client (Browser/App)
    participant LB as L7 Proxy / Nginx
    participant S1 as Backend Pod 1 (Go/C#)
    participant R as Redis Pub/Sub
    participant S2 as Backend Pod 2 (Go/C#)

    C->>LB: GET /ws HTTP/1.1<br/>Upgrade: websocket<br/>Sec-WebSocket-Key: dGhlIH...
    LB->>S1: 轉發 Upgrade 請求
    S1-->>C: HTTP/1.1 101 Switching Protocols<br/>Sec-WebSocket-Accept: s3pPLM...
    Note over C,S1: 此刻起這條 TCP Socket 脫離 HTTP<br/>改跑雙向 WebSocket 二進位 Frame
    C->>S1: Frame: 傳訊息給 User B
    S1->>R: PUBLISH room:101 "{to:B, msg:hi}"
    R->>S2: 推送給訂閱 room:101 的節點
    S2->>LB: Frame: 推播給連在 Pod 2 的 User B
~~~

伺服器收到 `Sec-WebSocket-Key` 後，將它拼上 RFC 寫死的魔術字串 `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`，做 SHA-1 再 Base64，放進 `Sec-WebSocket-Accept` 回傳 `101 Switching Protocols`。這不是為了加密（加密靠 `wss://` 底層的 TLS），而是為了**確認對方真的是懂 WebSocket 的伺服器**，不是把升級請求當成一般靜態網頁亂回的舊快取代理。

### 2. Frame 結構與「為什麼 Client 要做 Masking？」
握手完成後，資料不再有臃腫的 HTTP Header，而是切成極輕量的 **Frame**（最小開銷只有 **2 bytes**）：
- `FIN`（1 bit）：這是不是最後一個分片。
- `Opcode`（4 bits）：Text（`0x1`）、Binary（`0x2`）、Close（`0x8`）、Ping（`0x9`）、Pong（`0xA`）。
- `MASK`（1 bit）＋ 4-byte Masking Key：**規範強制要求「Client → Server」的每個 Frame 都必須用隨機 4-byte Key 做 XOR 遮罩**，但 Server → Client 不用。原因不是防竊聽，而是防**代理快取投毒（Proxy Cache Poisoning）**——避免惡意前端在 WebSocket Payload 裡偽造一段看起來像合法 HTTP 請求的位元組，把路徑上不懂 WebSocket 的透明舊 Proxy 搞混。

### 3. 工程實務三大坑（Go / C# / Docker / 雲端）
1. **半開連線（Half-Open Connection）與心跳**：手機走進電梯突然斷網，不會送 TCP `FIN` 封包，伺服器端的 Socket 會以為連線還活著，佔住記憶體與 File Descriptor（fd）直到天荒地老。解法是固定每 20～30 秒送 **Ping / Pong**，並在 Socket 上設定 **Read Deadline**（例如 60 秒內沒收到任何資料或 Pong 就主動關閉並釋放資源）。
2. **Go 的併發寫入禁忌**：常用的 `gorilla/websocket` 允許同時 1 個讀取 goroutine 和 1 個寫入 goroutine，但**嚴禁多個 goroutine 同時呼叫 `WriteMessage`**（會把二進位 Frame 交錯寫爛）。標準寫法是每個連線配一個帶緩衝的 `send chan []byte`，由單一寫入 goroutine 負責抽出來送；如果某個慢速客戶端把 channel 塞滿了，要立刻踢掉它以防拖垮整台伺服器（呼應第 90 堂背壓／卸載）。
3. **水平擴展的「跨節點孤島」**：在 Docker / Kubernetes 裡跑 4 個 Pod，User A 連在 Pod 1、User B 連在 Pod 2，Pod 1 記憶體裡的連線表根本找不到 User B！解法是在背後接一層 **Backplane**（例如 **Redis Pub/Sub**、NATS、Kafka，或在 C# ASP.NET Core **SignalR** 裡直接掛 `AddStackExchangeRedis` 或託管版 Azure SignalR Service）。另外，滾動更新（Rolling Update）砍掉舊 Pod 時，成千上萬條長連線會同時斷線並瞬間湧向新 Pod 造成 **Thundering Herd（驚群效應）**，前端重連必須加上 **指數退避 + 隨機抖動（Jitter）**。

---

## 四、WebRTC：為什麼語音與視訊不能用 TCP / WebSocket？

假設你要做一個視訊通話或即時 AI 語音對話功能。如果直接把攝影機與麥克風的資料切塊丟進 WebSocket（TCP），只要網路稍微抖動掉了一個封包，會發生什麼事？

第 15 堂學過的 **TCP 隊頭阻塞（Head-of-Line Blocking）** 會立刻發威：核心為了保證「嚴格按順序、零遺失」，會把後面已經到達的 0.5 秒最新語音與畫面全鎖在接收緩衝區裡，死等那一個遺失的舊封包重傳回來。等它重傳到齊，通話早就延遲 2 秒變成「你講一句、我頓三秒」的災難。

**即時音視訊的哲學完全相反：「寧可掉一幀畫面（糊個 30 毫秒），也絕不卡住現在這一刻！」**

因此 **WebRTC（Web Real-Time Communication）** 底層放棄 TCP，直接建在 **UDP** 之上，並把協定分層拆得很乾淨：
- **RTP / RTCP**：負責即時切分與傳送音視訊串流（帶時間戳與序號），RTCP 負責定期回報丟包率與抖動（Jitter），讓發送端動態調降畫質或碼率（擁塞控制，如 GCC 演算法）。
- **DTLS + SRTP**：WebRTC **強制端到端加密**。先用 UDP 上的 TLS（**DTLS**）握手交換金鑰，再把金鑰交給 **SRTP**（Secure RTP）加密所有音視訊封包。
- **SCTP over DTLS**：用來實作 **DataChannel**（點對點傳文字、檔案或遊戲操作），讓你自由設定要「完全可靠」還是「最多重傳 1 次／超過 100ms 就丟棄」。
- **信令（Signaling）與媒體分離**：WebRTC 故意不規定兩台裝置一開始怎麼認識彼此。你通常用現有的 **WebSocket** 或 HTTP 當「媒人（Signaling Server）」，讓雙方先交換兩樣東西：
  1. **SDP（Offer / Answer）**：宣告彼此支援的編解碼器（Opus、VP8/VP9、H.264/AV1）、解析度、DTLS 憑證指紋。
  2. **ICE Candidates**：列出自己所有可能被連上的 `IP:Port` 候選清單。

---

## 五、最硬核的一關：NAT 穿透與 ICE / STUN / TURN

雙方透過 Signaling Server 交換完 SDP 後，真正頭痛的問題才剛開始：你的筆電在家裡路由器後面，IP 是 `192.168.1.5`；對方的手機在 5G 基地台後面，IP 是 `10.24.0.8`。兩個都是**私有 IP**，在公網上根本無法直接路由！

這就是 **NAT（Network Address Translation）** 帶來的牆。NAT 路由器只允許「從裡面先發出去的連線，把對方的回包放進來」；陌生外網 IP 主動敲門，一律直接丟棄。

### 1. NAT 的兩種關鍵脾氣
簡化實務上最需要記住的差別（RFC 4787 分類）：
- **錐型 NAT（Cone NAT / Endpoint-Independent Mapping）**：家用路由器大多屬於這類。只要你從內網同一個 `192.168.1.5:5000` 發出去，不管寄給誰，路由器都幫你對應到**同一個外網 `203.0.113.10:41234`**。這讓「打洞」有機會成功。
- **對稱型 NAT（Symmetric NAT / Endpoint-Dependent Mapping）**：常見於 **4G/5G 電信網路與嚴格企業防火牆**。你從內網同一個 port 寄給伺服器 A，路由器給你外網 port `41234`；你再寄給 B，路由器竟然換成另一個隨機外網 port `58901`！這會導致你告訴 B 的外網 port 根本對不上。

### 2. 三大主角如何聯手過關？

~~~mermaid
flowchart TD
    A["1. 收集 ICE Candidates<br/>(Host 內網 IP)"] --> B["2. 問 STUN 伺服器<br/>照出外網 IP:Port (srflx)"]
    B --> C["透過 Signaling (WebSocket)<br/>雙方交換 SDP 與 Candidates"]
    C --> D["3. ICE 連通性測試<br/>雙方同時互發 UDP 封包 (Hole Punching)"]
    D -->|"直連成功 (約 80% 情況)<br/>家用 Wi-Fi / Cone NAT"| E["P2P 直接加密傳輸 (SRTP)<br/>延遲最低、伺服器零頻寬成本"]
    D -->|"打洞失敗 (約 20% 情況)<br/>Symmetric NAT / 嚴格防火牆擋 UDP"| F["4. 降級走 TURN 中繼伺服器<br/>(Relay Candidate，可退回 TCP/443)"]
    F --> G["所有音視訊經 TURN 轉發<br/>100% 保證連通，但吃伺服器頻寬費"]
~~~

1. **STUN（Session Traversal Utilities for NAT）——「公網鏡子」**
   STUN 伺服器極度輕量（幾乎不吃頻寬，Google 甚至有公開免費的 `stun.l.google.com:19302`）。你的裝置發一個小 UDP 封包給 STUN，STUN 看一眼來源封包頭，把「我看到你是從 `203.0.113.10:41234` 來的」原話回傳給你，這就是你的 **Server Reflexive（`srflx`）Candidate**。
2. **UDP Hole Punching（打洞）**
   A 和 B 透過 Signaling 拿到彼此的外網 `IP:Port` 後，**同時**朝對方的外網 `IP:Port` 發送 UDP 探測包：
   - A 的第一包寄出時，A 自己的 NAT 記下一筆規則「允許 B 的 IP 回包」——雖然第一包可能被 B 的 NAT 擋掉，但同時 B 也往 A 寄了包、在 B 的 NAT 打開了洞！
   - 下一毫秒，雙方的後續封包就能穿過剛剛打好的洞直接對話，**從此媒體流量完全不經過你的伺服器**。
3. **TURN（Traversal Using Relays around NAT）——「最後保底中繼」**
   一旦遇到**雙方都是 Symmetric NAT**，或公司防火牆直接封死所有對外 UDP，打洞一定失敗。此時退而求其次，雙方都去連你架在雲端的 **TURN 伺服器**（開源首選 `coturn`，或託管服務 Cloudflare Calls / Twilio），甚至改走 **TLS over TCP 443** 偽裝成普通 HTTPS 穿過企業防火牆。TURN 伺服器會配一個中繼位址（`relay` Candidate）幫雙方轉發所有音視訊封包——**保證連通，但所有流量都要走你的雲端出口頻寬（Egress），這往往是 WebRTC 產品最大的成本來源。**
4. **ICE（Interactive Connectivity Establishment）——「總指揮官」**
   工程師不用手寫 `if/else` 去猜網路環境。**ICE** 會自動把所有候選位址（`host` 區域網 → `srflx` STUN → `relay` TURN）按優先權排隊、兩兩配對發送 STUN 綁定測試包，最後自動挑出**延遲最低且最省錢**的那條活路（例如兩台裝置在同一個 Wi-Fi 下，ICE 會直接選 `host` 內網直連，連外網都不用出！）。

### 3. 進階延伸：多人視訊為什麼不能純 P2P？SFU vs MCU
純 P2P（**Mesh 架構**）在 2～4 人時很省錢，但只要開到 **20 人會議**，每個人都要把自己的視訊流複製 19 份上傳（上行頻寬瞬間爆炸，筆電 CPU 編碼直接燒到 100%）。
所以現代視訊會議（Zoom、Google Meet、Discord、LiveKit）幾乎都採用 **SFU（Selective Forwarding Unit）**：
- 每個人**只需要上傳 1 條視訊流**（或搭配 **Simulcast** 上傳高／中／低三種畫質）給雲端的 SFU 伺服器。
- SFU **不解碼、不重新編碼**，只是聰明地把封包轉發給其他 19 個人，並根據每個接收者的網速動態切換要轉發高畫質還是低畫質（跟必須把所有畫面合成單一畫面的傳統 **MCU** 相比，SFU 省下巨量 CPU 且延遲極低）。
- 在 Go 生態裡，**Pion WebRTC** 與基於它打造的高效能開源 SFU **LiveKit**（同時也是許多即時 AI 語音 Agent 的標準底層）非常值得認識；C# 生態則有 **SIPSorcery** 或透過 LiveKit SDK 串接。

---

## 六、架構選型速查表

下次設計系統時，照這三句口訣就能秒選不踩雷：
1. **只需要伺服器往客戶端推送**（AI 對話串流、即時報表進度、通知中心）→ **首選 SSE**（最簡單、免改代理、天然相容 HTTP/2 與重連續傳）。
2. **需要雙向低延遲文字／結構化訊息**（聊天室、線上協作、即時 POS／訂單狀態同步）→ **選 WebSocket**（C# 用 SignalR、Go 用 `gorilla/websocket` 或 `coder/websocket`，多節點記得配 Redis Pub/Sub Backplane 與心跳清理）。
3. **需要即時音視訊、螢幕分享、超低延遲語音 AI** → **選 WebRTC**（務必規劃 STUN + TURN 預算；超過 4 人果斷上 **SFU**，別硬撐 Mesh）。

> 下一堂（**第 93 堂**）我們將進入第六組進階主題第三堂：**現代密碼學工程實務（AEAD、KMS、信封加密、Passkeys/WebAuthn）**——把工程師日常最容易寫錯的加密、金鑰輪換與無密碼登入一次打通。

---

## 七、今日小測驗（共 3 題）

1. **SSE 串流卡頓與斷線續傳**：
   你用 Go 或 C# 寫了一個串流輸出 AI 回覆的 SSE API，本機測試時逐字顯示非常順暢；但部署到 Docker + Nginx 上線後，前端畫面總是空白卡住 8～10 秒，直到 AI 全部生成完才一口氣全部彈出來。此外，行動網路偶爾閃斷重連後，中間有幾段文字漏掉了。
   - (a) 為什麼過了 Nginx 就會「一整坨才出來」？請列出至少**兩個**需要檢查或修改的地方（後端或代理層）。
   - (b) 如果要讓斷線重連後「不漏字」地補回中斷期間的內容，你該如何搭配 SSE 內建機制設計後端？

2. **WebSocket 水平擴展與記憶體洩漏**：
   你用 C# SignalR（或 Go WebSocket）做了一個即時客服聊天系統。原本單台容器跑得很穩，流量成長後你在 AWS ALB 後面擴展成 4 個容器 Pod，結果立刻冒出兩個怪問題：① 客服發給客戶的訊息，常常一半收不到；② 每個 Pod 跑幾天後記憶體與 File Descriptor 緩慢往上爬、連線數只增不減，直到 OOM 重啟。
   - 請分別診斷問題 ① 與問題 ② 的底層原因，並給出標準的工程解法。

3. **WebRTC NAT 穿透與架構演進**：
   你替客戶做了一套 1 對 1 遠端語音／視訊客服系統，上線後觀察監控數據：大約 80% 的通話延遲極低且幾乎不佔用你的雲端頻寬，但剩下 20%（大多發生在用戶使用 4G/5G 行動網路或大型企業辦公室 Wi-Fi 時）流量全灌進你的雲端伺服器，導致月底頻寬費暴增。
   - (a) 請用 **NAT 類型（Cone vs Symmetric）、STUN、ICE、TURN** 解釋為什麼會有這 80% vs 20% 的分流現象？
   - (b) 客戶接著想把這個功能升級成「20 人線上培訓視訊會議」，要求繼續沿用原本的純 P2P（Mesh）架構以省伺服器錢。請說明為什麼純 P2P 在 20 人會議行不通，並建議該改用哪種伺服器架構？

<details><summary>參考答案</summary>

1. **SSE 串流卡頓與斷線續傳**：
   - **(a) Nginx 卡頓原因與解法**：
     - 反向代理預設會開啟 **Response Buffering**（或 Gzip 壓縮緩衝），必須等緩衝區湊滿一定位元組或後端關閉回應才送給前端。
     - **解法**（任選兩個以上皆對）：① 在回應 Header 加上 `X-Accel-Buffering: no` 與 `Cache-Control: no-cache`（或在 Nginx 設定 `proxy_buffering off;`）；② 關閉該 SSE 路徑的 `gzip off;`；③ 確認後端每送完一筆事件都有明確呼叫 `Flush()`（Go 的 `http.Flusher` / C# 的 `Response.Body.FlushAsync()`）；④ 順手調大 `proxy_read_timeout` 避免長閒置被切斷。
   - **(b) 斷線續傳設計**：
     - 伺服器送出每個事件時都帶上遞增的 `id: <seq>`（並將近期該對話的 chunk 暫存在 Redis Stream 或快取裡保留幾分鐘）。
     - 當網路閃斷、前端 `EventSource` 自動重連時，瀏覽器會自動在請求 Header 帶上 `Last-Event-ID: <最後收到的序號>`（若用 `fetch` 手刻則由前端自行記錄並帶入 Header／Query）。後端讀到該 ID 後，先從快取補推 `id > Last-Event-ID` 的遺漏片段，再無縫銜接即時串流。

2. **WebSocket 水平擴展與記憶體洩漏**：
   - **問題 ①（一半收不到）**：WebSocket 是**有狀態長連線**，客服連在 Pod A、客戶可能被 ALB 分配到 Pod B，Pod A 本機記憶體裡的連線表找不到在 Pod B 的客戶，訊息自然石沉大海。**解法**：在所有 Pod 背後加上分散式訊息中介層（**Backplane**），例如 **Redis Pub/Sub**、NATS，或在 SignalR 直接啟用 Redis Backplane / Azure SignalR Service，讓訊息透過訂閱頻道跨 Pod 轉送。
   - **問題 ②（記憶體與 fd 緩慢洩漏）**：行動裝置斷網、強制滑掉 App 或中間 NAT 逾時回收連線時，伺服器收不到 TCP `FIN`，形成大量**半開連線（Half-Open Connections）**，對應的 goroutine／連線物件與 Socket fd 永遠沒被釋放。**解法**：實作定期 **Ping / Pong 心跳**，並在每次讀寫時設定 **Read/Write Deadline**（逾時沒收到 Pong 就主動 `Close()` 並從連線表移除）；若搭配 Go 寫入 channel，也要設緩衝上限，慢速消費者塞滿就主動斷線釋放資源。

3. **WebRTC NAT 穿透與架構演進**：
   - **(a) 80% vs 20% 分流原因**：
     - 家用寬頻與一般 Wi-Fi 多為 **Cone NAT**，雙方透過 **STUN** 取得外網 `IP:Port` 後，**ICE** 透過 **UDP Hole Punching（打洞）** 能成功建立 P2P 直連，媒體完全不經過你的伺服器（佔 80%）。
     - 但 4G/5G 電信與企業防火牆常見 **Symmetric NAT**（對不同目標配不同外網 port）或直接封鎖對外 UDP，導致 STUN 回報的位址無法用來打洞。**ICE** 在連通性測試失敗後，會自動降級改走 **TURN 中繼伺服器**（甚至走 TCP/443），此時雙方所有音視訊流量都必須經過你的雲端伺服器轉發，因而吃爆 Egress 頻寬費（佔 20%）。
   - **(b) 為何 20 人不能用 Mesh，以及替代架構**：
     - 在 **Mesh（全網狀 P2P）** 中，20 人會議代表每個人要同時建立 **19 條上行加密視訊流**與 19 條下行流，總連線數達 $N(N-1)/2 = 190$ 條，普通用戶的上行頻寬與裝置 CPU 編碼能力在 5～6 人就會徹底崩潰。
     - **建議架構**：改用 **SFU（Selective Forwarding Unit，如 LiveKit / mediasoup / Pion）**。每個人只需上傳 **1 條**視訊流（可搭配 Simulcast 送高/低畫質）到 SFU，SFU 不做昂貴的影音重編碼，直接按各接收者的頻寬狀況轉發對應畫質的封包，兼具低延遲、省運算資源與高擴展性。

</details>
