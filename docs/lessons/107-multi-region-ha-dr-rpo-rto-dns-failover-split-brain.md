# 第 107 堂：高可用多區域部署與災難復原（Active-Active vs Active-Passive、RPO/RTO、DNS Failover 與 Split-Brain 防護）

> **整體架構定位**：這堂課把前面分散在不同層次的可靠性機制全部串起來——站在 **DNS 解析（第 18 堂）**、**L4/L7 負載平衡（第 21 堂）**、**資料庫主從複寫（第 34 堂）**、**故障模型與 CAP/PACELC（第 37–38 堂）**、**Raft / Quorum 共識（第 41–44 堂）**、**Spanner 與 TrueTime（第 63 堂）** 以及 **分散式身分認證 IdP 可用性（第 106 堂）** 之上，回答架構師最沉重的一個問題：**「當一整座機房、甚至整個雲端 Region 斷電或海纜斷線時，你的系統怎麼活下來、資料怎麼不丟也不亂？」**

---

## 一、先量化「可以壞多久、可以丟多少」：可用區、Region、SLA 與 RPO/RTO

做高可用設計最忌諱講「我們希望系統絕對不會掛」。工程上沒有 100% 不會掛的系統，只有**「你能承受多大範圍的故障，以及願意花多少錢換取恢復速度」**。

### 1. 故障域（Failure Domain）從小到大

雲端供應商把硬體隔成幾個層級，防禦的災難也不同：

| 層級 | 英文 | 獨立資源 | 能防什麼災難？ | 跨層 RTT（約略） |
| --- | --- | --- | --- | --- |
| **機櫃／伺服器** | Host / Rack | 單機電源、網卡、硬碟 | 單台 VM 壞掉、硬體換修 | < 0.2 ms |
| **可用區** | Availability Zone (AZ) | 獨立供電、冷卻、光纖的機房群 | 單機房火災、區域停電、施工挖斷光纖 | 0.5–2 ms |
| **區域** | Region | 不同城市／國家的獨立 AZ 群 | 地震、洪水、海嘯、區域網路骨幹中斷 | 10–200 ms |
| **雲端 Control Plane / 全域服務** | Global / Cross-Cloud | 不同廠商或獨立帳號控制平面 | IAM/DNS 全域誤設、供應商大當機 | 視路徑而定 |

> **關鍵提醒**：Multi-AZ 已經能擋掉 90% 以上的常見故障，而且延遲夠低、可以做**同步寫入（Synchronous Replication）**。但只有 **Multi-Region（多區域）** 才擋得住整座城市級別的災難與跨國法規要求。

### 2. 「幾個 9」到底等於一年能停多久？

很多人喊著要「五個 9（99.999%）」，但先算清楚帳（一年以 365 天 = 525,600 分鐘計算）：

| 可用性 SLA | 每年允許停機時間 | 每月允許停機時間 | 實務意義 |
| --- | --- | --- | --- |
| **99.9%（三個 9）** | 約 8 小時 45 分 | 約 43.8 分鐘 | 單 Region + Multi-AZ，允許人工介入處理 |
| **99.95%** | 約 4 小時 23 分 | 約 21.9 分鐘 | 常見雲端託管服務的預設 SLA |
| **99.99%（四個 9）** | 約 52.6 分鐘 | 約 4.4 分鐘 | 必須自動化偵測與切換，人工打電話一定來不及 |
| **99.999%（五個 9）** | 約 5.3 分鐘 | 約 26 秒 | 核心金融／電信級別，架構與維運成本呈指數上升 |

### 3. 災難復原的兩把尺：RPO 與 RTO

討論災難復原（DR, Disaster Recovery）一定要先和業務老闆講清楚兩個數字：

- **RPO（Recovery Point Objective，復原點目標）**：回答**「最多可以丟失最近多久的資料？」**
  - 例：RPO = 1 小時 → 每小時做一次備份即可，最多損失 1 小時的訂單。
  - 例：RPO ≈ 0 → 必須同步跨區複寫（代價是寫入延遲拉高，而且跨區斷線時可能得拒絕寫入）。
- **RTO（Recovery Time Objective，復原時間目標）**：回答**「系統掛掉後，最多要多久恢復服務？」**
  - 例：RTO = 4 小時 → 允許工程師從備份重建機器與資料庫。
  - 例：RTO < 1 分鐘 → 備援區必須一直熱熱地跑著，隨時能接流量。

~~~mermaid
flowchart LR
    A["最後一筆成功同步的資料"] -->|"遺失視窗 <= RPO"| B["災難發生 t=0"]
    B -->|"偵測與切換 <= RTO"| C["服務恢復運作"]
    B --- D["停機中: 無法處理新請求"]
    C --> E["補跑對帳與確認一致性"]
~~~

一句白話記法：**RPO 管「資料丟多少」（往過去看），RTO 管「系統斷多久」（往未來看）**。兩者越接近 0，你的雲端帳單和架構複雜度就越接近天價。

---

## 二、四種多區域災難復原光譜：Active-Passive 到 Active-Active

多區域不是只有「冷備」和「雙活」兩種，實務上像一條光譜，越往右邊越貴、越難管：

| 模式 | 平常備援區狀態 | 典型 RPO | 典型 RTO | 相對成本 | 核心特性與適用場景 |
| --- | --- | --- | --- | --- | --- |
| **1. Backup & Restore** | 什麼都沒開，只存異地備份／快照 | 小時級 | 小時～天 | 最低（1x） | 適合歸檔系統、非關鍵報表、內部工具 |
| **2. Pilot Light（引火燈）** | DB 持續複寫，但應用層關閉或極小化 | 分鐘級 | 10–30 分鐘 | 低（1.2–1.5x） | 像瓦斯爐的母火，災難時才啟動容器並拉高副本數 |
| **3. Warm Standby（溫備援）** | 備援區維持縮小版完整系統在線運作 | 秒～分鐘級 | 數分鐘 | 中（1.5–1.8x） | 平常可跑唯讀查詢或健康檢查，切換時只需擴容 |
| **4. Active-Active（雙活／多活）** | 兩區以上同時服務讀寫流量 | 近 0（同步）或秒級（最終一致） | 秒級 | 最高（>= 2x） | 延遲最低、容災最快，但**寫入衝突與腦裂最難解** |

### 為什麼「無狀態 API 做 Active-Active 很容易，資料庫才是地獄」？

把 Docker 容器部署在兩個 Region、前面掛全域負載平衡，只要幾小時就能搞定。真正讓人掉頭髮的是**有狀態的資料（Stateful Data）**。回想 **第 38 堂 PACELC 定理**：

- **如果追求強一致性（RPO ≈ 0）**：使用者在馬來西亞或新加坡寫入一筆付款紀錄，資料庫必須等另一區確認收到（例如東京或跨國區域）才能回 200 OK。兩區 RTT 若 70 ms，一個含 3 次寫入的交易立刻多出 210 ms；萬一兩區海纜斷線，為了不腦裂，少數派那邊必須**拒絕寫入**。
- **如果追求低延遲與斷線照常寫入（高可用優先）**：兩區各自收寫入，再非同步雙向同步（Multi-Master）。這時就會撞上**寫入衝突**：同一筆庫存或帳戶餘額，兩邊同時扣款，事後怎麼合併？除非業務模型天生適合 **CRDT**（見第 48 堂）或嚴格冪等／事件溯源，否則財務系統絕對會帳目錯亂。

### 實務上最聰明的折衷：Home Region + Cell-Based Architecture

很多大型 SaaS（包括雲端服務與跨國金融系統）不強求「同一位使用者同時在兩區亂寫」，而是把顧客劃分成一個個 **Cell（細胞／分片）**，並給每位租戶指定一個 **Home Region（主區域）**：

- 全球入口（Anycast / Global LB）看懂 Tenant ID 或路由表，把該租戶的寫入流量固定導到他的 Home Region。
- 該區平常獨佔主寫權，**完全沒有跨區雙寫衝突**；另一區則做非同步複寫當 Warm Standby（若該租戶的區域全滅，才透過受控程序切換 Home Region）。
- 同時這也天然滿足 **Data Residency（資料落地法規）**：例如醫療影像或稅務資料可以強制鎖在指定國家區域內，不違反合規。

~~~mermaid
flowchart TB
    U1["使用者 A (租戶 1)"] --> G["全域流量路由層 Anycast / GeoDNS"]
    U2["使用者 B (租戶 2)"] --> G

    subgraph R1["Region A 新加坡 (ap-southeast-1)"]
        A1["API 容器集群 Cell 1"]
        DB1[("Primary DB - 租戶 1 主寫")]
        DB2S[("Read Replica - 租戶 2 唯讀/備援")]
        A1 --> DB1
    end

    subgraph R2["Region B 馬來西亞/東京"]
        B1["API 容器集群 Cell 2"]
        DB2[("Primary DB - 租戶 2 主寫")]
        DB1S[("Read Replica - 租戶 1 唯讀/備援")]
        B1 --> DB2
    end

    G -->|"租戶 1 固定主寫"| A1
    G -->|"租戶 2 固定主寫"| B1
    DB1 -.->|"非同步複寫"| DB1S
    DB2 -.->|"非同步複寫"| DB2S
~~~

---

## 三、流量怎麼切？DNS Failover 的真相與連線池陷阱

當 Region A 真的倒了，我們要把使用者導去 Region B。最直覺的做法是改 DNS 紀錄（A/AAAA 或 CNAME）指向 Region B 的 IP。但上線演練過一次的人都知道：**DNS 切換常常慢得像烏龜，甚至根本沒切過去**。

### 1. 為什麼「TTL 設 30 秒」還是有人一直打死掉的 Region？

一路上有四層快取在跟你作對：

1. **ISP 或企業內網的遞迴 DNS Resolver**：有些老舊或激進的 Resolver 會無視你設的 TTL=30s，自行拉長快取到幾分鐘甚至幾小時。
2. **作業系統與瀏覽器 DNS 快取**：Chrome / macOS / Linux `systemd-resolved` 或 `nscd` 都有自己的快取行為。
3. **後端程式的 HTTP 連線池（最容易忽略！）**：就算 DNS 已經更新了，你的微服務／排程器手上還握著一條**已經建立好的 TCP/TLS Keep-Alive 長連線**，它會繼續往舊 IP 送請求，根本不會再做一次 DNS 查詢！
4. **TCP 逾時重試**：舊 IP 完全沒回應時，封包卡在 SYN/READ timeout，如果超時設了 60 秒，使用者的請求就死等 60 秒。

### 2. DNS Failover vs Anycast / Global Proxy

| 比較項目 | DNS Failover | Anycast BGP + 全域入口（如 Cloudflare / Global ALB） |
| --- | --- | --- |
| **原理** | 改變網域名稱回傳的 IP | 多區域同時宣告同一個 IP，BGP 路由把封包送往最近且健康的節點 |
| **切換速度** | 數十秒到數十分鐘（受 TTL 與長連線影響） | **秒級**（邊緣層健康檢查偵測異常後直接改轉發後端） |
| **是否受客戶端 DNS 快取影響** | 嚴重受影響 | 幾乎不受影響（IP 根本沒變） |
| **成本與門檻** | 低，幾乎所有雲端都內建 | 中～高，需依賴支援 Anycast 的服務商 |

實務建議：**對外入口優先用 Anycast / Global Accelerator / Cloudflare**；DNS Failover 則作為第二道保險或內部備援切換機制。

### 3. 健康檢查（Health Check）的兩難與「靜態穩定性」

健康檢查寫太淺，會「假健康」；寫太深，會「集體雪崩」：

- **Shallow Health Check（太淺）**：`/health` 只回 `200 OK`。結果資料庫全掛、磁碟爆滿，它還是回 200，流量持續被送進黑洞。
- **Deep Health Check（太深）**：`/health` 去查 DB、查 Redis、查外部第三方 API（例如 MyInvois）。結果外部 API 抖動 3 秒，全球監控以為**兩個 Region 的所有伺服器同時壞掉**，狂觸發 Failover 或把所有 Pod 全部踢出負載平衡，造成二次大雪崩！
- **正確做法**：區分 **Liveness**（行程還活著嗎？）與 **Readiness**（能接這個 Region 的流量嗎？）；多區域切換用的健康檢查只驗證**本區域核心依賴**（本機 DB、快取），**絕不綁定跨區或外部第三方 API**。
- **靜態穩定性（Static Stability）**：雲端最經典的原則——**災難當下，絕不要依賴「控制平面（Control Plane）」還能正常工作**（例如指望故障當下自動去開新 VM、改 Terraform、更新負載平衡設定）。正確設計是事前把備援資源開好（預留容量），切換只需要「資料平面（Data Plane）」把流量轉過去或調高權重即可。

---

## 四、多區域最可怕的噩夢：Split-Brain（腦裂）與防護機制

如果把「主區域掛掉」比喻成公司總經理失聯，那 **Split-Brain（腦裂）** 就是：**總經理其實只是在電梯裡訊號斷了 30 秒，副總以為他掛了就宣佈繼任；結果電梯門一開，兩邊同時批核公文、同時對銀行下匯款指令。**

在資料庫世界，一旦出現兩個 Primary 同時接受寫入，資料就會**分叉（Diverge）**，事後修復極度痛苦，甚至只能人工一筆筆對帳。

### 三道缺一不可的防線

#### 1. Quorum（多數派投票）：兩區部署一定會腦裂！

這就是為什麼不能只用「Region A + Region B」各放一台 DB 就做自動切換。兩邊斷線時：
- Region A 看到「總共 2 台，我連得到 1 台」——它不知道是自己斷網還是對方掛了。
- Region B 看到「總共 2 台，我連得到 1 台」——狀況完全對稱。

解法是引入 **奇數投票權（見第 42 堂 Raft）**：放入 **第三個區域作為 Witness / Arbiter（見證者，只投票不存完整資料）**，形成 2-of-3 多數派。哪一邊連得到 Witness 湊滿 2 票，哪一邊才有資格當 Primary；被孤立的那一邊只有 1 票，必須**自動降級為唯讀或拒寫**。

#### 2. Fencing（隔離圍欄）與 STONITH

就算你有 Quorum，依然會有「延遲封包」與「長暫停」的坑：
- 假設舊 Primary（A）在拿到租約後遭遇長達 20 秒的 **STW GC Pause** 或 VM 凍結。
- 期間 Quorum 確認 A 逾時失聯，選出新 Primary（B），並把世代號 **Epoch / Fencing Token** 從 `41` 加到 `42`。
- 20 秒後 A 醒來了！它**完全不知道自己已經被開除了**，腦袋裡還停在「我是 Primary，Token 是 `41`」，於是直接送出一筆覆寫資料到共享儲存層！

**解法不是祈禱 A 自己醒悟，而是讓儲存層（Storage / DB）當執法官**：
- 每次換主，Epoch / Fencing Token 嚴格單調遞增（`41 → 42`）。
- 儲存層只認「見過的最大 Token」：**一旦儲存層處理過 Token `42` 的寫入，任何帶著舊 Token `41` 的請求一律直接拒收！**
- 而更硬核的硬體/雲端版叫做 **STONITH（Shoot The Other Node In The Head）**：透過獨立管理通道或雲端 API 強制關閉舊主機電源、卸載它的雲端磁碟、或撤銷它的網路路由權限，確保它再也吐不出半個位元組。

~~~mermaid
sequenceDiagram
    participant C as 共識協調層 Witness/etcd
    participant A as 舊 Primary Region A
    participant B as 新 Primary Region B
    participant S as 共享儲存層 DB

    C-->>A: 授權當主，核發 Fencing Token = 41
    A->>S: 寫入訂單 X (Token = 41)
    Note over S: 記錄 max_token = 41，寫入成功
    Note over A: 突發 20 秒 GC Pause / 網路凍結
    C->>C: 偵測 A 租約逾期，觸發 Failover
    C-->>B: 選舉 B 為新主，核發 Fencing Token = 42
    B->>S: 寫入訂單 X 狀態已付款 (Token = 42)
    Note over S: 42 >= 41，更新 max_token = 42，寫入成功
    Note over A: A 醒來，仍以為自己是 Primary
    A->>S: 嘗試覆寫訂單 X 狀態未付款 (Token = 41)
    S-->>A: 拒絕寫入，Token 41 小於 max_token 42
~~~

#### 3. 租約（Lease）不能單獨靠牆上時鐘

回想 **第 37 堂時鐘漂移**：兩台機器的 NTP 時鐘可能差了幾百毫秒甚至突然跳變。租約過期判斷應儘量使用**單調時鐘（Monotonic Clock）**來計算經過時間，並且在關鍵寫入路徑上依然要搭配上面說的 **Fencing Token**，不能單靠「我覺得我的租約還沒過期」就當成安全性保證。

---

## 五、C#、Go、Docker 與雲端實務避坑清單

把理論翻成你每天寫 code 會遇到的具體細節：

### 1. 讓 HTTP 客戶端真正感知 DNS 切換

- **C#（.NET）**：`SocketsHttpHandler` 的 `PooledConnectionLifetime` 預設是 **`InfiniteTimeSpan`（永久複用）**！也就是說如果 DNS 切到 Region B，但舊 IP 還有回應（或半死不活），你的 `HttpClient` 可能會死黏在舊連線不放。建議明確設定短周期回收（例如 2 分鐘）：
  ~~~csharp
  var handler = new SocketsHttpHandler
  {
      PooledConnectionLifetime = TimeSpan.FromMinutes(2),
      ConnectTimeout = TimeSpan.FromSeconds(5)
  };
  using var client = new HttpClient(handler);
  ~~~
- **Go**：標準庫 `http.Transport` 沒有內建 `MaxConnAge` 欄位（那是 gRPC-Go `keepalive.ServerParameters` 才有的）。若後端遇到 DNS 切換，可以透過適度縮短 `IdleConnTimeout`（回收閒置連線）、在伺服器端主動回應 `Connection: close`、或自訂 `DialContext` 搭配連線存活時間控制來強制定期重解 DNS；另外別忘了幫 `Transport` 設定 `ResponseHeaderTimeout` 與 `context.WithTimeout`，避免連線卡在黑洞。

### 2. 跨區切換必配：冪等鍵（Idempotency Key）

切換瞬間最常見的是「客戶端已經把付款／開立電子發票（例如 MyInvois）請求送到 Region A，但還沒收到 HTTP 200 回應時網路斷了」。客戶端重試把請求打到 Region B，如果沒有 **Idempotency Key** 搭配資料庫唯一約束或 Outbox Pattern，就會造成重複扣款或重複開單。

### 3. 常見的四大災難復原反模式

1. **只測 Failover，不測 Failback（回切）**：災難過後要把主權從 B 切回 A，往往比當初從 A 切到 B 還危險——因為 B 上面已經累積了大量新資料，如果直接把 A 的舊資料重新接上線，就會覆蓋或遺失切換期間的所有新交易！標準做法是先讓 A **追平 B 的資料（反向複寫）**，確認零延遲後再執行計畫性切換。
2. **備援區容量不足引發「二次雪崩」**：平常 Warm Standby 只開了 2 台 Docker 容器（撐得住 20% 流量），災難瞬間 100% 流量湧入，立刻把備援區 CPU 打滿、觸發 OOMKilled 連環倒下。切記計算切換當下的「冷啟動與擴容時間」是否落在 RTO 內。
3. **隱藏的共用單點（Shared Fate）**：應用拆了兩個 Region，但 **CI/CD、Terraform State、Secrets/KMS、或是第 106 堂談的 IdP 登入服務** 全都只放在同一個主區域。結果主區掛掉時，工程師連部署修復程式或取得管理員 Token 都做不到！
4. **「寫在 PPT 上的 DR，從沒演練過」**：備份檔其實壞了、備援區忘記開 MyInvois／金流 IP 白名單、SSL 憑證過期、`.env` 少了一個金鑰——這些坑只有在定期做 **GameDay 實地演練** 時才會提前爆出來。

### 4. 延遲預算的直覺尺

規劃跨區架構時心裡要先有光速的物理底線：
- **新加坡 ↔ 吉隆坡 / 柔佛**：約 6–15 ms（近距離，跨區同步複製對延遲影響相對溫和）
- **新加坡 ↔ 東京**：約 65–80 ms
- **新加坡 ↔ 美國西岸**：約 160–190 ms

---

## 六、上線前必看的五個多區域 HA/DR 檢查點

1. **每個核心服務都有白紙黑字的 RPO 與 RTO**，而不是模糊的「要高可用」。
2. **自動 Failover 必備奇數 Quorum / Witness + Fencing Token**，絕不在兩區架構裡直接開自動選主。
3. **外部入口優先用 Anycast / Global LB**，內部 C# / Go HTTP 客戶端有設合理的連線回收與 Timeout，不會被 DNS 快取與長連線綁架。
4. **健康檢查只看本區域依賴**（避免外部第三方抖動引發雙區誤切），且切換流程不依賴災難當下的 Control Plane 臨時開機。
5. **每季至少演練一次 GameDay（包含 Failback 與備援區 IP 白名單／憑證驗證）**，用實測數字校驗 RTO/RPO。

---

## 七、小測驗（共 3 題，答案將於第 108 堂開頭公布）

1. **DR 光譜選型與兩區盲點**：
   - (a) 請替以下三種系統各挑選最合適的 DR 模式（Backup & Restore / Pilot Light / Warm Standby / Active-Active），並簡短說明你預期的 RPO / RTO 取捨：① **每晚才跑一次的內部財務報表歸檔系統**；② **B2B 電子發票／SaaS 核心 API（要求停機 < 5 分鐘、盡量不丟資料）**；③ **對全球使用者提供低延遲讀取的公開靜態活動官網**。
   - (b) 某團隊在「新加坡」與「馬來西亞」兩個 Region 各放一台資料庫，然後寫了一段腳本：「只要連不到對方超過 10 秒，就自動把自己升為 Primary」。這個設計有什麼致命缺陷？最低成本要怎麼補救？

2. **DNS Failover 切換後的幽靈流量**：
   - (a) 災難發生時，維運把 DNS TTL 調成 30 秒並成功把網域指到 Region B 的 IP。但 15 分鐘過去了，監控仍看到某台 **C# 背景服務** 和外部客戶持續把請求送到已故障的 Region A。請列出至少 **三個** 可能原因，以及你在 C#（`.NET`）和 Go 端該分別怎麼設定來降低這個問題。
   - (b) 為什麼 **Anycast + 全域負載平衡** 在切換速度上通常優於純 DNS Failover？

3. **腦裂防護與 Failback 陷阱**：
   - (a) 假設舊 Primary（A）經歷了 20 秒的 STW GC Pause，醒來後自認租約還沒過期（它不知道 B 已經被選為新 Primary 了），直接向共享儲存層送出覆寫寫入。為什麼單靠「本地 TTL 租約 + 牆上時鐘」擋不住這種資料損毀？請說明 **Fencing Token（世代號）** 如何徹底封死這個漏洞。
   - (b) 兩小時後 Region A 修好了，團隊準備執行 **Failback（切回主區）**。如果工程師直接把流量切回 A，最容易發生什麼災難？正確的回切步驟應該是什麼順序？

<details><summary>參考答案</summary>

1. **DR 光譜選型與兩區盲點**：
   - **(a)**
     - ① **內部財務報表歸檔系統**：**Backup & Restore**。RPO / RTO 可放寬到小時級～天級，日常成本最低，只要定期驗證備份檔能成功還原即可。
     - ② **B2B 電子發票／SaaS 核心 API**：**Warm Standby**（或 Home Region + 異地 Warm Standby）。備援區維持縮小版完整服務與資料庫複寫在線運作，切換時可在數分鐘內接手並擴容（RTO < 5 分鐘），同時透過同步或準同步日誌複寫壓低 RPO，且避免雙寫財務帳目衝突的風險。
     - ③ **全球公開靜態活動官網**：**Active-Active（直接靠 CDN / 物件儲存多區邊緣快取）**。靜態內容沒有寫入衝突問題，雙活成本極低、延遲最低且 RTO 幾乎為 0。
   - **(b)** 致命缺陷是 **Split-Brain（腦裂）**：兩區海纜斷線時，兩邊都連不到對方超過 10 秒，結果**兩台同時升為 Primary 並各自收寫入**，導致資料分叉損毀。最低成本的補救是引入**第三個獨立區域的 Witness / Arbiter（見證節點，不需存完整業務資料，只要極小規格 VM 參與投票）**，改成 2-of-3 Quorum 投票；只有湊滿 2 票的那一邊才能寫入，孤立那邊自動降級唯讀或拒寫（並搭配 Fencing）。

2. **DNS Failover 切換後的幽靈流量**：
   - **(a)** 可能原因（任三）：① **ISP／企業遞迴 Resolver 忽略低 TTL**，繼續快取舊 IP；② **作業系統或瀏覽器／執行環境的 DNS 快取**尚未過期；③ **HTTP Connection Pool 複用長連線（Keep-Alive）**，根本沒有重新做 DNS 查詢；④ 舊連線卡在過長的 TCP Read/Connect Timeout，尚未斷開重建。
     - **C#（.NET）**：在 `SocketsHttpHandler` 設定 `PooledConnectionLifetime = TimeSpan.FromMinutes(2)`（取代預設的 `InfiniteTimeSpan`）並搭配合理的 `ConnectTimeout`。
     - **Go**：標準庫 `http.Transport` 沒有 `MaxConnAge`，應搭配較短的 `IdleConnTimeout`、適當的 `ResponseHeaderTimeout` / `context.WithTimeout`，必要時由伺服器端送出 `Connection: close` 或自訂 `DialContext` 控制連線最大存活時間，強制定期重解 DNS。
   - **(b)** **Anycast** 讓全球多個邊緣節點宣告**同一個 IP**，客戶端的 DNS 與連線目標 IP 根本不用改變；一旦某個後端 Region 健康檢查異常，邊緣層透過 BGP / 代理路由在**秒級內**就把新封包轉發到健康的備援區，完全繞開客戶端與 ISP 的 DNS 快取延遲。

3. **腦裂防護與 Failback 陷阱**：
   - **(a)** 兩個原因：① 進程在檢查「我的租約還沒過期」與「送出網路寫入」之間，可能發生 **GC Pause / OS 調度延遲 / 網路抖動**，導致送出去的其實已是過期寫入；② 不同主機的**牆上時鐘（NTP）會有漂移或跳變**，無法當成嚴格順序保證。
     **Fencing Token 機制**：每次選主產生**嚴格單調遞增的整數世代號**（例如 A 是 `41`，新主 B 是 `42`），所有寫入請求都必須攜帶這把 Token。**儲存層自己維護見過的最高 Token（`max_token`）**：當 B 的 `42` 寫入成功後，儲存層把 `max_token` 更新為 `42`；稍後醒來的 A 送出帶著舊 Token `41` 的寫入時，儲存層直接比較 `41 < 42` 並**原子性地拒收**，徹底防止舊主覆寫新資料。
   - **(b)** 直接切回 A 會造成 **「資料倒退／覆蓋遺失」**：因為在故障期間所有新訂單與狀態變更都寫在 B 上，直接讓流量回到仍停在舊時間點的 A，會讓用戶看不到最近兩小時的交易，甚至覆蓋掉新資料或產生主鍵衝突。
     **正確回切順序**：① 先確認 A 硬體與依賴完全恢復穩定（且先不對外接流量）；② 把 A 降級為 Replica，**由 B 反向複寫資料給 A**，直到複製延遲追平為 0（並核對筆數與關鍵總帳一致）；③ 安排短暫維護視窗或優雅排空 B 的寫入（停止 B 收新寫入、確認最後一筆 WAL 已落到 A）；④ 提升 A 為新 Primary（並遞增 Fencing Token）；⑤ 最後才將全域流量切回 A，並保留 B 作為熱備援觀察一段時間。

</details>
