# 第 75 堂：Service mesh 與 Envoy

> 位置：**進階主題第三組的第三堂**，橫跨「網路」和「平行運算／分散式應用」兩層。上一堂講了 mTLS 和零信任：每個服務都要有身分、每個請求都要驗證。問題是，**幾十個服務、好幾種語言，難道每個團隊都自己寫一次 mTLS、重試、逾時、熔斷、監控嗎？** Service mesh 的答案是：把這些「網路上的雜事」從程式裡搬出來，交給每個 Pod 旁邊的一個代理（proxy）去做。最常見的代理就是 **Envoy**。

## 1. 問題：每個服務都在重複寫同一套網路邏輯

想像你的 ERP 後端拆成這幾個服務：

- `order-service`（Go）
- `payment-service`（C#）
- `inventory-service`（Go）
- `notification-service`（Node.js）

服務之間互相呼叫時，每一個都需要：

| 需求 | Go 的做法 | C# 的做法 |
|---|---|---|
| 逾時 | `context.WithTimeout` | `HttpClient.Timeout` |
| 重試 | 自己寫迴圈或用 interceptor | Polly |
| 熔斷 | `sony/gobreaker` | Polly CircuitBreaker |
| mTLS | 自己載入憑證、設定 `tls.Config` | 設定 `HttpClientHandler` 憑證 |
| metrics／tracing | Prometheus client + OTel SDK | 另一套 SDK |

這樣做有三個問題：

1. **重複**：四種語言要各寫一次，行為還不一定一致（Go 的重試 3 次，C# 的重試 5 次）。
2. **改不動**：安全團隊說「全公司改成強制 mTLS」，就要每個團隊改程式、重新部署。
3. **看不見**：誰呼叫誰、哪一段慢，要每個服務都正確埋點才看得到。

## 2. Service mesh 的想法：資料平面 + 控制平面

Service mesh 把系統拆成兩層：

- **資料平面（data plane）**：每個 Pod 旁邊放一個代理（**sidecar**），所有進出這個 Pod 的流量都先經過它。代理負責 mTLS、重試、逾時、負載平衡、收集 metrics。
- **控制平面（control plane）**：一個中央服務（Istio 的 `istiod`），負責「告訴每個代理該怎麼做」：路由規則、憑證、後端有哪些 IP。

~~~mermaid
flowchart LR
    CP["控制平面 istiod<br/>監看 K8s、發憑證、推設定"]
    subgraph PodA["Pod：order-service"]
        A[Go 程式] --> EA[Envoy sidecar]
    end
    subgraph PodB["Pod：payment-service"]
        EB[Envoy sidecar] --> B[C# 程式]
    end
    EA -->|mTLS| EB
    CP -.xDS 設定.-> EA
    CP -.xDS 設定.-> EB
~~~

對你的 Go 程式來說，它還是用明文 HTTP 呼叫 `http://payment-service:8080/pay`，**一行程式都不用改**。加密、重試、驗身分都在兩個 Envoy 之間完成。

這和第 68 堂的 Kubernetes 很像：**控制平面存「期望狀態」，資料平面負責執行**。也和第 21 堂的 L7 負載平衡器一樣，只是負載平衡器從「一台集中的機器」變成「每個 Pod 身邊各放一台」。

## 3. 流量是怎麼被「攔截」到 Envoy 的？

你的程式連的是 `payment-service:8080`，並沒有連 Envoy，那流量怎麼會跑進 Envoy？答案是第 12 堂和第 69 堂的知識：**network namespace + iptables**。

1. 同一個 Pod 裡的容器**共用同一個 network namespace**（同一張網卡、同一個 `localhost`、同一份 iptables 規則）。
2. Pod 啟動時，Istio 先跑一個 init container（`istio-init`，或用 CNI 外掛），在這個 namespace 裡寫入 iptables 規則：
   - **出去的** TCP 流量 → 轉到 Envoy 的 **15001** 埠
   - **進來的** TCP 流量 → 轉到 Envoy 的 **15006** 埠
3. Envoy 自己以 UID **1337** 執行，iptables 規則會**排除這個 UID**，否則 Envoy 送出去的封包又會被轉回自己，變成無窮迴圈。
4. Envoy 用 `SO_ORIGINAL_DST` 這個 socket 選項，查出「這個連線原本想連到哪裡」，再照規則轉發。

~~~mermaid
sequenceDiagram
    participant App as Go 程式
    participant IPT as iptables（Pod 的 netns）
    participant E1 as Envoy（本 Pod）
    participant E2 as Envoy（對方 Pod）
    participant Svc as C# 程式
    App->>IPT: connect payment-service:8080
    IPT->>E1: REDIRECT 到 :15001
    E1->>E1: 查原始目的地、選後端、套重試和逾時
    E1->>E2: mTLS 連線（:15006）
    E2->>E2: 驗證對方身分、檢查授權政策
    E2->>Svc: 明文送到 localhost:8080
~~~

所以一個請求多經過了兩個代理、兩次使用者態和核心態切換（第 3 堂）。這就是 sidecar 的代價：每一跳通常多出約一毫秒以內的延遲，另外每個 Pod 多吃一些 CPU 和記憶體。

## 4. Envoy 內部：一個請求在 Envoy 裡怎麼走

Envoy 是用 C++ 寫的 L4/L7 代理，原本由 Lyft 開發，現在是 CNCF 專案。它的設定有固定的幾層，名字一定要記住：

| 名詞 | 意思 | 類比 |
|---|---|---|
| **Listener** | 監聽一個位址和埠 | Go 的 `net.Listen` |
| **Filter chain** | 連線進來後依序經過的處理器 | ASP.NET Core 的 middleware pipeline |
| **HTTP connection manager** | 把 TCP 位元組解析成 HTTP 請求的 filter | Kestrel 的 HTTP 解析 |
| **Route** | 依 host、path、header 決定送去哪個 cluster | Gin／ASP.NET 的路由表 |
| **Cluster** | 一組提供同樣服務的後端，加上負載平衡策略 | 一個 K8s Service |
| **Endpoint** | cluster 裡實際的 IP:port | 一個 Pod IP |

~~~mermaid
flowchart LR
    L[Listener :15001] --> FC[Filter chain]
    FC --> HCM[HTTP connection manager]
    HCM --> F1[授權 filter] --> F2[metrics/tracing filter] --> R[Router filter]
    R --> RT{Route 表}
    RT -->|path /pay| C1[Cluster payment v1]
    RT -->|header x-canary| C2[Cluster payment v2]
    C1 --> EP1[10.1.2.3:8080]
    C1 --> EP2[10.1.2.4:8080]
~~~

### 執行緒模型：和第 7、20 堂的 epoll 一樣

Envoy 不是「一個連線一個執行緒」：

- 一個 **main thread**：管理設定更新、統計、admin 介面。
- 數個 **worker thread**（預設等於 CPU 核數）：每個 worker 跑自己的**事件迴圈**（底層是 libevent，Linux 上就是 epoll）。
- 一條連線被某個 worker 接受後，**整個生命週期都留在那個 worker**，所以處理請求時幾乎不需要上鎖。
- 設定更新時，main thread 用 thread-local storage 把新設定「發」給每個 worker，而不是讓 worker 去搶同一份資料。

這和第 73 堂的 Redis 單執行緒事件迴圈、第 51 堂 Go 的 GMP 排程器是同一個想法：**避免共享，就不用鎖**。

## 5. xDS：控制平面怎麼「遠端遙控」Envoy

Envoy 的設定可以寫成靜態 YAML，但在 mesh 裡它是**動態下發**的，協定叫 **xDS**（x Discovery Service），用 gRPC 雙向串流（第 22 堂）：

| API | 下發什麼 |
|---|---|
| **LDS**（Listener） | 要開哪些 listener |
| **RDS**（Route） | 路由規則 |
| **CDS**（Cluster） | 有哪些後端群組、連線池設定 |
| **EDS**（Endpoint） | 每個 cluster 目前有哪些 Pod IP |
| **SDS**（Secret） | TLS 憑證和私鑰 |

`istiod` 的工作流程就是一個控制迴圈：

1. **監看** Kubernetes API：Service、EndpointSlice、Pod，以及 Istio 的 CRD（VirtualService、DestinationRule 等）。
2. **翻譯**成 Envoy 看得懂的 xDS 設定。
3. **推送**給每個 Envoy。例如 Pod 被擴容到 5 個，istiod 只推一份新的 EDS，Envoy 就會開始把流量分給新 Pod，**完全不用重啟**。

這裡有第 47 堂的味道：xDS 是**最終一致**的。在推送完成前的幾百毫秒內，不同 Envoy 看到的後端清單可能不一樣，所以 Pod 下線時要配合 `preStop` 延遲和連線排空（drain），否則會打到已經關掉的 Pod。

## 6. 自動 mTLS：把上一堂的東西接起來

上一堂講的 SPIFFE 身分和短效憑證，在 Istio 裡是這樣自動完成的：

1. 每個 Pod 的 Envoy 啟動時，旁邊的 agent 產生私鑰和 CSR，送給 `istiod`。
2. `istiod` 檢查這個 Pod 的 Kubernetes service account，簽發 SPIFFE 憑證，例如 `spiffe://cluster.local/ns/prod/sa/order-service`，預設效期約 24 小時，並在到期前自動輪替。
3. 憑證透過 **SDS** 送進 Envoy 的記憶體，**不寫進檔案或 image**。
4. 兩個 Envoy 之間自動用 mTLS。

再加兩個設定，就是上一堂的零信任：

~~~yaml
# 整個 prod namespace 只接受 mTLS
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: prod
spec:
  mtls:
    mode: STRICT
---
# payment 只允許 order-service 呼叫 POST /pay
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payment-allow-order
  namespace: prod
spec:
  selector:
    matchLabels:
      app: payment-service
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/prod/sa/order-service"]
    to:
    - operation:
        methods: ["POST"]
        paths: ["/pay"]
~~~

上一堂第 2 題那台被入侵的筆電，在這個設計下連 TLS 握手都過不了。

## 7. 流量管理：金絲雀、重試、逾時、熔斷

### 金絲雀發布：10% 流量給新版

~~~yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payment
spec:
  hosts: ["payment-service"]
  http:
  - route:
    - destination: { host: payment-service, subset: v1 }
      weight: 90
    - destination: { host: payment-service, subset: v2 }
      weight: 10
    timeout: 2s
    retries:
      attempts: 2
      perTryTimeout: 500ms
      retryOn: "5xx,connect-failure,reset"
~~~

注意：重試只適合**冪等**的請求（第 77 堂會詳細講）。`POST /pay` 如果沒有冪等鍵，重試可能讓客人被扣兩次錢。

### 熔斷與異常剔除

~~~yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: payment
spec:
  host: payment-service
  trafficPolicy:
    connectionPool:
      tcp: { maxConnections: 100 }
      http: { http1MaxPendingRequests: 50, http2MaxRequests: 200 }
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
  subsets:
  - name: v1
    labels: { version: v1 }
  - name: v2
    labels: { version: v2 }
~~~

- **connectionPool**（Envoy 叫 circuit breaker）：排隊的請求超過上限時，Envoy **立刻回 503**，而不是讓請求越堆越多，把整條鏈拖垮。
- **outlierDetection**（被動健康檢查）：某個 Pod 連續回 5 次 5xx，就把它**踢出負載平衡 30 秒**。這和 K8s readiness probe 不同：probe 是 kubelet 主動去問，outlier detection 是看真實流量的結果。

## 8. 代價與替代方案

Sidecar 不是免費的：

- **延遲**：每個請求多兩跳代理。
- **資源**：1000 個 Pod 就有 1000 個 Envoy，每個都要記憶體，而且每個都要收到 xDS 設定。
- **維運**：升級 mesh 要滾動重啟所有 Pod；出問題時要多查一層。

所以近年有幾種替代做法：

| 做法 | 想法 |
|---|---|
| **Istio ambient mode** | 不放 sidecar。每個節點一個 `ztunnel` 負責 L4 和 mTLS；需要 L7 功能（重試、路由）的服務才加一個共用的 **waypoint** Envoy |
| **Cilium service mesh** | 用 eBPF（第 61、69 堂）在核心裡處理 L4，L7 再交給每節點一個 Envoy |
| **Proxyless gRPC** | gRPC 函式庫自己講 xDS 協定，直接從 istiod 拿路由和端點，省掉代理那一跳 |

## 9. 實務：除錯工具和常見坑

Envoy 有一個 admin 介面（Istio 裡是 `localhost:15000`），除錯時非常有用：

~~~bash
# 看這個 Pod 的 Envoy 收到哪些 cluster、endpoint
istioctl proxy-config clusters deploy/order-service -n prod
istioctl proxy-config endpoints deploy/order-service -n prod

# 直接問 Envoy
kubectl exec deploy/order-service -c istio-proxy -- curl -s localhost:15000/clusters
kubectl exec deploy/order-service -c istio-proxy -- curl -s localhost:15000/config_dump
~~~

Envoy 的 access log 有 **response flags**，看到 503 時先看它：

| Flag | 意思 |
|---|---|
| `UH` | 沒有健康的後端（全部被剔除或沒有 endpoint） |
| `UF` | 連不上後端 |
| `UO` | 超過 circuit breaker 上限，Envoy 自己拒絕的 |
| `URX` | 重試次數用完了 |
| `NR` | 找不到路由 |

常見的坑：

1. **啟動順序**：程式比 Envoy 先就緒，一啟動就去連資料庫，結果 Envoy 還沒拿到設定，連線失敗。解法：Istio 的 `holdApplicationUntilProxyStarts: true`，或 K8s 1.29 起預設啟用的 **native sidecar**（init container 設 `restartPolicy: Always`）。
2. **Job 永遠不結束**：批次程式跑完退出了，但 Envoy 還活著，Pod 就一直不會 Completed。native sidecar 會在主容器結束後自動關掉它。
3. **重試風暴**：程式裡用 Polly 重試 3 次，mesh 又重試 3 次，上下游一乘就爆了。重試只放在**一層**。
4. **協定判斷錯誤**：Istio 要靠 Service 的 port 名稱（如 `http-web`、`grpc-api`）或 `appProtocol` 判斷是 HTTP 還是 TCP；判斷錯了，L7 功能就不會生效。

## 10. 小結

- **Service mesh** 把 mTLS、重試、逾時、熔斷、觀測從程式裡搬到 **sidecar 代理**，程式不用改。
- **資料平面**是每個 Pod 旁的 Envoy；**控制平面**（istiod）用 **xDS** 動態推送 listener、route、cluster、endpoint、憑證。
- 流量靠 Pod 共用的 network namespace + **iptables REDIRECT** 攔截進 Envoy。
- Envoy 內部：**Listener → Filter chain → Route → Cluster → Endpoint**；每個 worker 有自己的 epoll 事件迴圈，連線綁在 worker 上，幾乎不用鎖。
- 上一堂的零信任在 mesh 裡變成兩份 YAML：**PeerAuthentication STRICT** + **AuthorizationPolicy**。
- 代價是延遲和資源；**ambient mode、eBPF、proxyless gRPC** 都在想辦法減少這個代價。
- 下一堂：**Linux 效能分析方法論（USE、perf、火焰圖）**，當 Envoy 或你的服務 CPU 飆高時，要怎麼有系統地找出原因。

## 小測驗

1. 呼叫鏈是 `gateway → order-service → payment-service`。order-service 的 C# 程式用 Polly 對 payment 重試 3 次（最多送出 4 次），mesh 的 VirtualService 在每一跳也設了 `attempts: 3`（每一跳最多送出 3 次）。某天 payment-service 完全掛了。(a) 使用者送出 1 個請求，payment-service 最多會收到幾次呼叫？算給我看。(b) 你會怎麼改？

2. 你把一個每天凌晨跑的 Kubernetes `Job`（Go 程式，跑完就 `os.Exit(0)`）放進有 Istio sidecar 的 namespace 後，出現兩個問題：程式剛啟動時連資料庫偶爾失敗；跑完後 Job 一直顯示 Running。(a) 分別解釋原因。(b) 各要怎麼修？

3. 促銷活動時，order-service 的 Envoy access log 出現大量 `503`，response flag 是 `UO`，但 payment-service 的 CPU 只有 30%，也沒有錯誤日誌。(a) 這代表什麼？為什麼 payment 那邊看不到錯誤？(b) 把 `connectionPool` 上限調高十倍是對的修法嗎？你會先檢查什麼？

<details><summary>參考答案</summary>

1. **(a)** 從外往內算：gateway 到 order 這一跳，mesh 最多送 3 次，order-service 會被叫 3 次；每次 order-service 的 Polly 最多送 4 次給 payment；而 order 的 Envoy 對每一次 Polly 呼叫，mesh 又最多送 3 次。所以 payment 最多收到 3 × 4 × 3 = **36 次**（payment 完全掛掉時，連線失敗也會觸發重試）。一個使用者請求放大成 36 倍，1000 個使用者就是 36000 次，payment 恢復時也會被這波流量再次打垮。**(b)** 重試只放一層（通常放在離失敗最近的那層，例如 order → payment 這一跳的 mesh，或者只留 Polly，二選一），其他層設成 0；加上**重試預算**（例如重試量不超過正常流量的 20%）、指數退避加隨機抖動；設好整體逾時，讓 `perTryTimeout × attempts` 小於上游的逾時；搭配 outlierDetection 和熔斷，讓 payment 掛掉時快速失敗，而不是一直重試。非冪等的 `POST /pay` 要有冪等鍵才能重試。

2. **(a)** 啟動失敗：Pod 裡的容器是同時啟動的，iptables 規則已經把出去的流量導向 Envoy，但 Envoy 還沒從 istiod 拿到 listener、cluster 和憑證，所以 Go 程式的第一次連線會被拒絕或重置。Job 不結束：Job 要等 Pod 裡**所有**容器都結束才算 Completed，Go 程式退出了，但 `istio-proxy` 是長期執行的容器，不會自己結束。**(b)** 啟動問題：設 `holdApplicationUntilProxyStarts: true`（等 Envoy 就緒再啟動主容器），或使用 native sidecar（K8s 1.29 起預設啟用，sidecar 以 `restartPolicy: Always` 的 init container 形式啟動，就緒後才啟動主容器）；程式本身也應該對資料庫連線做有限次數的退避重試。Job 問題：用 native sidecar，主容器結束後 kubelet 會自動關掉它；舊版的做法是程式結束前呼叫 `curl -X POST localhost:15020/quitquitquit` 讓 sidecar 退出；或者這個 Job 不需要 mesh 時，加上 `sidecar.istio.io/inject: "false"`（但要確認它不需要 mTLS 才能連到目標）。

3. **(a)** `UO` = upstream overflow：請求是被 **order-service 這邊的 Envoy 自己拒絕的**，因為到 payment 的連線數、排隊數或並行請求數超過了 DestinationRule 的 `connectionPool` 上限（Envoy 的 circuit breaker）。請求根本沒送到 payment，所以 payment 看不到錯誤，CPU 也不高。**(b)** 不一定。熔斷上限是保護 payment 的，盲目調高十倍可能在下次真正變慢時把它壓垮。先查：① payment 的延遲是不是變高了（延遲高 → 同時在途的請求變多 → 碰到上限，根據 Little's law：在途數 = 到達率 × 延遲）；② 上限當初怎麼定的，是否和現在的副本數、流量相符（擴容後 `maxConnections` 是**每個 Envoy 對整個 cluster** 的上限，不會因為 payment 多了幾個 Pod 自動變大）；③ 用 HTTP/1.1 還是 HTTP/2（HTTP/1.1 一條連線一次只能處理一個請求，很容易碰到連線上限，換 HTTP/2 或 gRPC 多工可以改善）；④ 用 Envoy 的 `/stats` 看 `upstream_rq_pending_overflow`、`upstream_cx_overflow` 是哪一個上限被碰到。依照壓力測試的結果調整到合理值，同時擴容 payment，並讓呼叫端對 503 有降級處理。

</details>
