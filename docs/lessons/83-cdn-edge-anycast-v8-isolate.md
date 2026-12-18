# 第 83 堂：CDN 與邊緣運算（Anycast、快取、Cloudflare Workers V8 isolate）

> **整體架構定位**：這堂課橫跨**網路（BGP Anycast、TLS 終止、HTTP 快取）**與**作業系統／執行時期（V8 isolate 輕量沙盒）**，解釋現代雲端如何把「靜態內容」與「程式碼」一起推到離使用者只有幾毫秒的網路邊緣。

---

## 一、為什麼需要 CDN？光速的硬限制

假設你的 Go 或 ASP.NET Core 服務跑在美國維吉尼亞（us-east-1）的容器裡，一位在馬來西亞新山或台北的使用者打開網頁。就算你的後端程式能在 **1 ms** 內吐出回應，光纖裡的訊號速度大約只有真空光速的三分之二（約 200,000 km/s），繞半個地球走海底電纜來回一趟（1 個 RTT），物理下限就是 **200～250 ms**。

而且一次新的 HTTPS 請求不只跑一趟：

1. **TCP 三次握手**（第 15 堂）：1 RTT（~220 ms）
2. **TLS 1.3 握手**（第 19 堂）：1 RTT（~220 ms）
3. **HTTP 請求 + 拿回應**：至少 1 RTT（~220 ms）

你的程式碼還沒跑到第一行，使用者已經乾等了將近 **700 ms**。如果頁面上還有圖片、JS、CSS 或 API 呼叫，延遲會立刻滾雪球。

**CDN（Content Delivery Network）** 的核心思路很直白：**既然光速無法突破，就把伺服器搬到使用者家門口。**

CDN 業者在全球幾百個城市部署 **PoP（Point of Presence，邊緣節點／Edge Node）**——例如吉隆坡、新加坡、台北、東京都有機房。使用者連上的是「離自己最近的 PoP」：

- **TCP 與 TLS 握手在 10 ms 內的近端 PoP 就地完成**，大幅砍掉前面兩趟跨洋 RTT。
- 如果內容有快取（Cache Hit），PoP 直接回傳，完全不必驚動美東源站（Origin）。
- 就算沒命中（Cache Miss），PoP 和源站之間通常維持著**長連線（Keep-Alive / HTTP/2 連線池）**與優化過的骨幹路由，省掉源站的握手成本，也不會讓源站直接暴露在公網流量下。

---

## 二、Anycast BGP：一個 IP 怎麼同時出現在全球 300 個機房？

你可能會好奇：我的網站域名查 DNS 只回傳一個（或一對）IP，例如 `104.21.x.x`，為什麼新山的使用者連這個 IP 會進到新加坡 PoP，倫敦的使用者連**同一個 IP** 卻進到倫敦 PoP？

早期 CDN 多用 **GeoDNS（Unicast）**：權威 DNS 伺服器看查詢者的 IP 位置，回傳不同機房的專屬 IP。但 GeoDNS 有兩個老毛病：
1. **TTL 快取遲鈍**：若新加坡機房突然掛掉，已快取舊 IP 的用戶端得等 DNS TTL 過期才能切換。
2. **定位失準**：如果用戶端用公共遞迴 DNS（或 VPN），DNS 看到的是遞迴解析器的位置，不一定是使用者的真實位置。

現代大型 CDN（Cloudflare、Fastly、CloudFront 等）普遍採用 **BGP Anycast**：

- 全球幾百個 PoP **同時透過 BGP 向各自相鄰的電信商（ISP / IXP）廣播同一段 IP 前綴**（例如同一個 `/24` IPv4 或 `/48` IPv6）。
- 網際網路的路由器（第 14 堂）看到多個方向都能到達同一個 IP，會依照 BGP 路由策略（通常是 **AS Path 最短**、成本最低）把封包送往拓樸上最近的 PoP。
- **故障自動秒級切換**：如果新加坡 PoP 斷電或主動撤回（Withdraw）BGP 廣播，鄰近路由器幾秒內就會把流量自動導向吉隆坡或香港 PoP，完全不用等 DNS TTL。
- **天然吸收 DDoS**：洪水攻擊的流量會被就近分散到全球數百個 PoP 消化，不會集中灌爆單一機房。

~~~mermaid
flowchart LR
  U1["新山使用者<br/>連 104.21.x.x"] -->|BGP 最短路徑 ~10ms| POP1["新加坡 PoP<br/>廣播 104.21.x.x/24"]
  U2["倫敦使用者<br/>連 104.21.x.x"] -->|BGP 最短路徑 ~5ms| POP2["倫敦 PoP<br/>廣播 104.21.x.x/24"]
  POP1 -->|Cache Miss| SHIELD["區域中繼快取<br/>Origin Shield"]
  POP2 -->|Cache Miss| SHIELD
  SHIELD -->|長連線回源| ORIGIN["你的源站<br/>Go / ASP.NET Core (us-east-1)"]
~~~

> **進階疑問：Anycast 路由變動時，進行中的 TCP 連線不會斷嗎？**
> 確實可能！因為 TCP 是有狀態的（認四元組 + 序號），如果連線中途 BGP 路由抖動把封包改送到另一個 PoP，新 PoP 不認識這條連線就會回 `RST`。
> 實務上解法有三層：(1) 在單一 PoP 內部用 **ECMP + 一致性雜湊（第 62 堂）** 把同條連線穩定導給同一台 L4 機器；(2) 大型網路平常 BGP 相當穩定，短連線（HTTP 請求）很少撞上切換；(3) **QUIC / HTTP/3（第 17 堂）** 用 **Connection ID** 識別連線而非 IP，天生對路由漂移更有韌性。

---

## 三、多層快取、HTTP Cache 語意與防雪崩

把流量接進 PoP 後，CDN 能不能真正幫你的 Go / C# 源站省下 95% 的算力與資料庫壓力，全看**快取設計**。

### 1. 決定誰能快取、快取多久：HTTP Header

在你的 Go `http.Handler` 或 ASP.NET Core Controller 裡，這幾個標頭就是你和 CDN 的溝通語言：

~~~http
Cache-Control: public, max-age=60, s-maxage=3600, stale-while-revalidate=600
ETag: "v42-9f86d08"
Vary: Accept-Encoding
~~~

- **`public` vs `private`**：`private` 告訴 CDN「這是個人資料（例如購物車、個人帳單），**只有使用者瀏覽器能存，CDN 絕對不准快取**」；`public` 才允許共享快取（CDN）存起來分給大家。
- **`max-age` vs `s-maxage`**：`max-age=60` 給瀏覽器看（存 60 秒）；`s-maxage=3600`（shared max-age）**專給 CDN 覆寫**，讓 CDN 存 1 小時。這樣你可以隨時在 CDN 一鍵 Purge 清快取，同時不怕使用者瀏覽器卡住舊版太久。
- **`stale-while-revalidate=600`（SWR）**：快取過期後的 600 秒內，CDN 先**立刻把稍舊的快取回給使用者**（維持極低延遲），同時自己在背景偷偷回源抓新版更新快取。對商品列表、新聞首頁極其好用。
- **`ETag` + `If-None-Match`**：快取過期後，CDN 帶上 `If-None-Match: "v42-9f86d08"` 問源站「內容變了嗎？」沒變的話源站只要回一個輕量的 `304 Not Modified`（無 body），省下頻寬與序列化成本。
- **`Vary`**：告訴 CDN 快取鍵（Cache Key）要納入哪些請求標頭。例如 `Vary: Accept-Encoding` 會把 gzip 與 brotli 分開存。**小心千萬別亂設 `Vary: User-Agent` 或 `Vary: Cookie`**——那會讓每個人都有不同 Key，快取命中率直接歸零。

### 2. 兩大救命機制：Tiered Cache 與 Request Coalescing

假設你有 300 個全球 PoP，一筆熱門商品資料的快取剛好同時過期，瞬間湧進 10,000 個請求：

- **Request Coalescing（請求合併／Collapsed Forwarding）**：同一個 PoP 裡如果同時有 500 個請求都打到同一個過期的 Cache Key，CDN **只放行 1 個請求回源**，其餘 499 個在原地稍等幾十毫秒，等那 1 個拿到結果後一起分享。這能防止 **Thundering Herd（驚群效應／快取擊穿）** 瞬間打死你的資料庫。
- **Tiered Cache（多層快取 / Origin Shield）**：就算每個 PoP 都合併成 1 個回源，300 個 PoP 同時回源還是 300 倍流量。啟用 Tiered Cache 後，各國邊緣 PoP 先向區域中心節點（Upper Tier / Shield）拿，Shield 沒命中才回你的源站。源站看到的併發量從 300 降到 **1**。

---

## 四、邊緣運算：為什麼是 V8 Isolate，而不是 Container 或 microVM？

傳統 CDN 只能存靜態檔案或整頁快取。但實務上我們常想在「離使用者 10 ms 的邊緣」跑一點邏輯：
- 驗證 JWT Token，不合法的請求直接在邊緣擋掉，別浪費源站算力
- A/B Testing 分流、依國別重導向、改寫 HTTP Header
- 在邊緣做輕量限流（Rate Limiting）或組裝快取片段

如果要在全球 300 個 PoP 同時跑數十萬個不同客戶（多租戶）的邊緣程式，用什麼執行環境？讓我們回顧第 12 堂（Container）與第 79 堂（Firecracker microVM），再對比 **Cloudflare Workers** 採用的 **V8 Isolate**：

~~~mermaid
flowchart TB
  subgraph C["Docker Container（第 12 堂）"]
    direction TB
    C1["App + Runtime"] --> C2["Namespace / cgroup"] --> C3["共用 Linux Kernel"]
  end
  subgraph M["Firecracker microVM（第 79 堂）"]
    direction TB
    M1["App + Runtime"] --> M2["精簡 Guest Kernel"] --> M3["KVM 硬體虛擬化"]
  end
  subgraph I["V8 Isolate（Cloudflare Workers）"]
    direction TB
    I1["租戶 A JS/Wasm<br/>獨立 Heap"]
    I2["租戶 B JS/Wasm<br/>獨立 Heap"]
    I3["租戶 C JS/Wasm<br/>獨立 Heap"]
    I1 & I2 & I3 --> I4["單一 V8 Runtime 程序<br/>(workerd)"]
  end
~~~

| 維度 | Docker Container | Firecracker microVM | V8 Isolate（Cloudflare Workers） |
| :--- | :--- | :--- | :--- |
| **隔離邊界** | Linux namespace / cgroup | 硬體虛擬化（KVM）+ 獨立核心 | 同一 OS 程序內的**獨立 V8 Heap 與執行上下文** |
| **冷啟動時間** | 數百 ms ～ 數秒 | ~125 ms | **< 5 ms**（甚至趁 TLS 握手期間預熱做到 ~0 ms） |
| **單實例記憶體** | 數十 ～ 數百 MB | 數十 MB | **幾 MB**（一台機器可塞數千個租戶） |
| **語言支援** | 任意 Linux 執行檔 | 任意 Linux 執行檔 | JS / TS，以及編譯成 **WebAssembly（第 82 堂）** 的 Go / Rust / C# |
| **主要代價** | 無法安全直跑不可信多租戶 | 啟動與記憶體仍不夠極致小 | 非完整 POSIX/Node.js、嚴格 CPU 時間限制、需防側通道攻擊 |

### V8 Isolate 怎麼做到毫秒級冷啟動？

**V8** 是 Chrome 和 Node.js 背後的 JavaScript／WebAssembly 引擎。傳統 Serverless（如早期 AWS Lambda）每個函式實例都要起一個微虛擬機或容器，光是開 OS、載入執行時期就要幾百毫秒。

Cloudflare 的做法是：在邊緣伺服器上常駐一個 **`workerd`** 程序，V8 引擎早已啟動完成。當某位開發者的 Worker 收到請求時，`workerd` 只需要在同一個程序內切出一個輕量的 **Isolate**（可以想成一個獨立的 V8 記憶體沙盒，彼此看不到對方的變數與 Heap），載入幾十 KB 的 JS/Wasm 程式碼就能立刻開跑。

> **安全插曲：同程序跑多租戶，不怕 Spectre 側通道嗎？**
> 非常好的問題！因為多個 Isolate 共用同一個 OS 程序與 CPU 快取（第 10 堂），理論上可能透過高精度計時器發動 Spectre 類型的側通道攻擊去猜測鄰居記憶體。Cloudflare 的防禦是組合拳：(1) **剝奪高精度時鐘**（`Date.now()` 只在發生 I/O 後才更新，讓攻擊者測不出 cache hit/miss 的奈秒差）；(2) 記憶體保護鍵（Intel MPK / ARM MTE 等硬體隔離）與細粒度沙盒；(3) 嚴格限制不可信程式碼不能用任意 native syscall。

---

## 五、邊緣運算最大的陷阱：資料重力（Data Gravity）

很多人第一次寫邊緣函式會掉進這個坑：把 API 邏輯搬到離新山只有 10 ms 的新加坡 Cloudflare Worker，結果函式裡連續對美東的 PostgreSQL 發了 **5 次串行 SQL 查詢**！

算一下帳：
- 以前（全在美東）：用戶 → 美東（220 ms）+ 美東 API 查美東 DB 5 次（5 × 1 ms = 5 ms）= **225 ms**。
- 搬去邊緣（沒搬資料）：用戶 → 新加坡（10 ms）+ 新加坡 Worker 跨洋查美東 DB 5 次（5 × 220 ms = 1,100 ms）= **1,110 ms**——**反而慢了快 5 倍！**

這就是分散式系統常說的 **Data Gravity（資料重力）**：**運算應該待在資料旁邊，而不是硬拆開。**

想在邊緣跑得快，資料層通常有三種分工策略：
1. **讀多寫少、可接受最終一致性（第 47 堂）**：用邊緣 KV（如 Cloudflare KV）或全球唯讀副本（Read Replicas），把商品目錄、設定檔、翻譯表複製到邊緣就近讀。
2. **需要強一致性的局部狀態（例如單一聊天室、即時搶票計數器）**：用 **Durable Objects** 這類「全球唯一單實例 Actor」模型——同一個 ID 的請求會被路由到同一個節點的單執行緒實例並搭配本地持久化儲存，避開跨區分散式鎖。
3. **重度關聯交易（如金流、帳務 ACID）**：**老老實實留在你的核心源站（Go / C# + PostgreSQL）**，邊緣只做認證、快取、限流與轉發，不要為了「邊緣」而邊緣。

---

## 六、實務連結：Go / ASP.NET Core 搭配 CDN，以及安全信任邊界

### 1. 在 Go 與 ASP.NET Core 正確輸出快取標頭

Go 源站回傳半靜態 API（例如房產列表或文章內容）：

~~~go
w.Header().Set("Cache-Control", "public, max-age=60, s-maxage=3600, stale-while-revalidate=600")
w.Header().Set("ETag", etag)
if r.Header.Get("If-None-Match") == etag {
    w.WriteHeader(http.StatusNotModified)
    return
}
~~~

ASP.NET Core 同理可用 `ResponseHeader` 或 Output Caching middleware 設定；記住一個鐵則：**只要回應內容跟登入者有關（例如 `/api/me`），務必回傳 `Cache-Control: private, no-store`**，千萬別讓 CDN 把 A 使用者的資料快取後發給 B 使用者（這是真實世界非常常見的「快取洩漏」資安事故）。

### 2. 邊緣 Worker 實戰長什麼樣？

一個極簡的 Cloudflare Worker，在邊緣驗證標頭、優先讀邊緣快取，未命中才回源：

~~~js
export default {
  async fetch(request, env, ctx) {
    const cache = caches.default;
    let response = await cache.match(request);
    if (response) return response;

    // 回源抓資料
    response = await fetch(request);
    // 只有成功且允許公開快取的回應，才在背景寫入邊緣快取
    if (response.ok && response.headers.get("Cache-Control")?.includes("public")) {
      ctx.waitUntil(cache.put(request, response.clone()));
    }
    return response;
  },
};
~~~

注意裡面的 `ctx.waitUntil(...)`：它讓 Worker **先把回應傳給使用者**，同時保活背景任務把資料寫進快取或送日誌，完全不拖慢回應延遲。

### 3. 安全視角：使用 Cloudflare（或任何 CDN）的信任邊界

談到安全第一，一定要搞清楚 **Proxy CDN 的加密邊界**：

- 當你在 Cloudflare 開啟代理（俗稱**橘色雲**）時，連線是**兩段式 TLS**：
  1. 使用者瀏覽器 ⟷ Cloudflare 邊緣節點（使用 Cloudflare 憑證，在此 **TLS 終止／解密**）
  2. Cloudflare 邊緣節點 ⟷ 你的源站（務必設為 **Full (Strict)** 模式，並在源站裝 Cloudflare Origin Certificate 或有效憑證，且源站防火牆只放行 Cloudflare IP 段，防止攻擊者繞過 CDN 直打源站 IP）
- **這代表什麼？** Cloudflare 的邊緣節點看得到解密後的 HTTP 流量——這正是它能幫你做 WAF 防火牆、快取、壓縮、跑 Workers 的前提。
- **評估原則**：對一般網站、SaaS、API 來說，Cloudflare 作為全球最大的基礎設施商之一，用「把 TLS 終止委託給它」換取頂級 DDoS 防護、隱藏源站 IP 與全球加速，通常是極划算的取捨；但若涉及極高合規要求（例如金融核心明文或客戶要求絕對端到端加密、連 CDN 都不能看），就應該改用 **DNS-only（灰雲）直連源站**，或採用應用層端到端加密（Payload 進 CDN 前就已加密）。清楚知道邊界在哪裡，才叫真正的安全。

---

## 下一堂預告

下一堂（第 84 堂，進階第四組最後一堂）我們進入 **分散式 SQL：CockroachDB 與 TiDB 架構**——把前面學過的 Raft（第 42-43 堂）、MVCC（第 31 堂）、Spanner（第 63 堂）串起來，看看現代分散式資料庫怎麼同時做到水平擴展與 ACID 交易！

---

## 小測驗

1. 你幫客戶上線了一個 Go API，前面掛了 Cloudflare CDN。上線隔天發現一個嚴重的 Bug：使用者 B 登入後打開 `/api/profile`，偶爾竟然看到使用者 A 的個資！檢查程式碼發現你為了省流量，在全域 middleware 加上了 `Cache-Control: public, max-age=300`。(a) 為什麼會發生跨帳號個資洩漏？(b) 應該怎麼修改 `/api/profile` 的回應標頭？(c) 如果這是一個公開商品頁，希望「瀏覽器只存 1 分鐘、CDN 存 1 小時、過期後 10 分鐘內先回舊內容同時背景更新」，請寫出對應的 `Cache-Control` 標頭。

2. 你把一個報表 API 從美東（us-east-1，跟你的 PostgreSQL 在同一個 VPC）搬到 Cloudflare Workers 上跑，希望讓馬來西亞的使用者覺得更快。結果上線一測，馬來西亞使用者的回應時間反而從 250 ms 暴增到 1,400 ms。(a) 請用「資料重力（Data Gravity）」與 RTT 解釋為什麼搬到更近的邊緣反而更慢。(b) 給出兩個合理的架構改進方向。

3. 說明為什麼 Cloudflare Workers 選擇 **V8 Isolate** 而不是為每個租戶開一個 **Docker Container** 或 **Firecracker microVM** 來跑邊緣函式（請從「冷啟動」與「記憶體密度」解釋）；同時說明因為多個租戶共用同一個 OS 程序，平台需要防範哪一類安全風險（以及一個常見緩解手段）。

<details><summary>參考答案</summary>

1. **(a)** `Cache-Control: public, max-age=300` 明確告訴共享快取（CDN）這份回應是公開可共用的；CDN 預設以 URL（不含 `Authorization` Header 或個人 Cookie）當作 Cache Key，所以使用者 A 呼叫 `/api/profile` 後回應被 CDN 存了 5 分鐘，使用者 B 接著打同一個 URL 就直接命中快取拿到 A 的個資。**(b)** 任何包含個人資料或需登入權限的端點，必須加上 `Cache-Control: private, no-store`（`private` 禁止 CDN 快取，`no-store` 連本機磁碟快取也不留）。**(c)** `Cache-Control: public, max-age=60, s-maxage=3600, stale-while-revalidate=600`。

2. **(a)** 雖然使用者到新加坡／吉隆坡邊緣節點只需要 ~10 ms，但資料庫還在美東。原本 API 跟 DB 在同一個 VPC（內網查詢只要 ~1 ms），跨洋只需跑「用戶 ⟷ 美東」這 1 趟 RTT；搬到邊緣後，如果報表邏輯對美東 DB 發了 5～6 次串行查詢，每一次查詢都要多跑一趟跨洋 RTT（~220 ms），總延遲就變成 `10 + 6 × 220 ≈ 1,330 ms`，這就是運算硬拆離資料所造成的 **Data Gravity** 問題。**(b)** ① 把需要多次查詢的報表組裝邏輯留回美東源站（讓運算待在資料庫旁），邊緣只負責快取整份報表結果（若可快取）與驗證/轉發；② 若報表偏向讀多寫少，可在東南亞建資料庫 Read Replica，或定期將聚合好的報表寫入邊緣 KV / 快取，讓 Worker 直接在邊緣就近讀取。

3. **冷啟動與記憶體密度**：Docker Container 與 microVM 都需要啟動獨立的執行環境甚至精簡核心，冷啟動動輒百毫秒到數秒、單實例記憶體數十 MB 起跳，很難在全球 300 個 PoP 塞進數十萬租戶並即時回應；**V8 Isolate** 是在常駐的單一 V8 程序內切出獨立 Heap 與執行上下文，冷啟動低於 **5 ms**（甚至在 TLS 握手時預熱趨近 0 ms），記憶體只要幾 MB，單機可承載數千個多租戶實例。**安全風險與緩解**：因為多個租戶共用同一個 OS 程序與實體 CPU 快取，存在 **Spectre 等側通道（Side-Channel）攻擊**風險（透過精準計時探測鄰居記憶體）；常見緩解手段包括**限制／降低計時器精度**（例如 `Date.now()` 僅在 I/O 後才推進，無法量測奈秒級 cache 差異）、搭配硬體記憶體保護（如 MPK）與嚴格的語言／API 沙盒（禁止直接系統呼叫）。

</details>
