# 第 68 堂：Kubernetes 排程器與控制迴圈

> 位置：**進階主題第二組的第二堂**，橫跨「作業系統」和「共識」兩層。底下是第 12 堂的 namespace / cgroup 和第 2 堂的 CPU 排程，上面是第 44 堂的 etcd（Raft）。這堂回答兩個問題：**你 kubectl apply 之後，誰決定 Pod 跑在哪台機器？機器掛了，又是誰把它「救回來」？**

## 0. 先公布第 67 堂測驗答案

1. **(a)** Go 那邊：context.Background() 是一個全新、空的 context，裡面沒有目前的 span，所以 sendAuditLog 裡開的 span 會變成**另一個 trace 的根**，在 Jaeger 上看到一個孤立的小 trace，和原本的下單 trace 對不起來。C# 那邊：沒有插樁的 HttpClient 不會開 client span，也不會注入 traceparent，所以在原本的 trace 裡**看不到呼叫第三方 API 的那段**，ReserveStock 的時間裡有一大塊「空白」，你不知道時間花在哪；如果第三方也有追蹤，它那邊會是另一棵獨立的樹。**(b)** Go：把原本的 ctx 傳進去。如果背景工作會比請求活得久、不希望被請求取消連帶取消，用 context.WithoutCancel(ctx)（Go 1.21+），保留 trace 資訊但不繼承取消；或者開新 trace 但用 **span link** 指回原本的 span。C#：改用 IHttpClientFactory（AddHttpClient）建立 HttpClient，並在 OTel 設定加上 AddHttpClientInstrumentation()，就會自動開 client span 並帶上 traceparent。

2. **(a)** head-based 取樣在**請求一開始**就決定留不留，那時還不知道它會失敗。失敗的請求只占 0.5%，再乘上 1% 的取樣率，每 100 萬個請求只有大約 50 個失敗的 trace 被留下，隨機分散，很難找到，而且可能剛好不包含客戶抱怨的那幾筆。**(b)** tail-based 取樣要在**同一台 Collector**上看到整個 trace 的所有 span 才能判斷「這個 trace 有沒有錯」。round-robin 會把同一個 trace 的 span 隨機分給 3 台，每台都只看到一部分：有錯誤的那個 span 可能在 A 台，A 台決定留下，但 B、C 台手上的 span 沒看到錯誤而丟掉，所以 trace 殘缺或錯誤沒被留下。修法：前面加一層 Collector 使用 **loadbalancing exporter**，以 **trace_id 做一致性雜湊**（第 62 堂）路由，保證同一個 trace 的 span 都落到同一台做 tail 取樣的 Collector；並把等待時間（decision_wait）設得比大部分 trace 的長度長一點。

3. **(a)** 不一定是程式 bug。兩個 span 的時間戳是**不同機器各自的時鐘**記的，機器之間有**時鐘偏差**（第 37 堂，NTP 也只能做到毫秒級，甚至更差），15 毫秒的偏差很常見。因果上子 span 一定在父 span 之後發生（第 39 堂的 happened-before），所以應該相信父子關係而不是時間戳；很多後端（如 Jaeger）會做 clock skew 調整，把子 span 平移到父 span 的範圍內。另一個可能是 sidecar 在請求真正送出前就開始計時。**(b)** 持續時間 = 同一台機器上結束時間減開始時間，用的是同一個時鐘，偏差會互相抵消；而且 SDK 通常用**單調時鐘**（monotonic clock）量經過的時間，不受 NTP 調整或時鐘跳動影響，所以「這段花了多久」是可信的，只有「跨機器比較誰先誰後」才不可信。

## 1. 核心想法：宣告式 + 控制迴圈

你用 Docker 時是「命令式」：docker run 一次，容器死了就死了，除非你自己寫腳本重啟。

Kubernetes 是「宣告式」：你只寫下**想要的狀態**（desired state），例如「我要 3 份 order-api，每份 0.5 顆 CPU」。之後由一堆**控制器**（controller）不停地做同一件事：

1. 觀察**實際狀態**（actual state）
2. 跟想要的狀態比較
3. 做**一小步**讓兩者靠近
4. 回到第 1 步

這就是**控制迴圈**（control loop，也叫 reconcile loop）。生活例子是冷氣的恆溫器：你設 24°C，它不記得「剛剛發生什麼事」，只是一直量溫度、太熱就開壓縮機。

一個很重要的細節：Kubernetes 的控制器是 **level-triggered**（看「現在的水位」），而不是 **edge-triggered**（看「發生了哪個事件」）。就算控制器漏掉了某個事件、或者重啟了，下一輪它照樣會看到「現在只有 2 份，要 3 份」，補一份就好。這讓整個系統對故障非常有韌性，也是它能在第 37 堂講的「不可靠網路 + 會掛的機器」上穩定運作的原因。

## 2. 誰是誰：元件地圖

- **etcd**：唯一真正存狀態的地方（第 44 堂），底下是 Raft（第 42、43 堂）。
- **kube-apiserver**：所有人讀寫 etcd 的唯一入口，負責驗證、權限、版本。其他元件**彼此不直接講話**，全部透過 API server。
- **kube-controller-manager**：一個程序裡跑幾十個控制器（Deployment、ReplicaSet、Node、Job…）。
- **kube-scheduler**：其實也是一個控制器，它只做一件事：找到 spec.nodeName 是空的 Pod，幫它挑一台節點。
- **kubelet**：每台節點上的代理，看到「有 Pod 被分配給我」，就叫 containerd 建容器（建 namespace、cgroup，第 12 堂）。

一次 kubectl apply 的旅程：

~~~mermaid
sequenceDiagram
    participant U as kubectl
    participant A as API server
    participant E as etcd
    participant D as Deployment 控制器
    participant R as ReplicaSet 控制器
    participant S as Scheduler
    participant K as kubelet (node-7)
    U->>A: apply Deployment (replicas=3)
    A->>E: 寫入
    A-->>D: watch 事件：新 Deployment
    D->>A: 建立 ReplicaSet
    A-->>R: watch：新 ReplicaSet
    R->>A: 建立 3 個 Pod（nodeName 空白）
    A-->>S: watch：3 個未排程的 Pod
    S->>A: Binding：Pod-1 → node-7 ...
    A-->>K: watch：有 Pod 分配給我
    K->>K: containerd 建 namespace / cgroup，啟動容器
    K->>A: 回報 status = Running
~~~

注意：每一步都是「某個控制器 watch 到變化 → 寫回 API server」，沒有任何元件呼叫另一個元件。整個系統就是**一串控制迴圈透過共享狀態接力**。

## 3. 控制器內部：Informer、工作佇列、Reconcile

如果每個控制器每秒都去 API server 撈全部的 Pod，API server 和 etcd 很快就會被打爆。所以控制器用 **List + Watch**：

1. 啟動時 **List** 一次全部物件，放進本地快取（informer cache）。
2. 之後只 **Watch** 變化（像 etcd 的 watch，靠 resourceVersion 從某個版本開始接續）。
3. 有變化時，把物件的 **key**（namespace/name）丟進**工作佇列**，同一個 key 會被合併去重。
4. Worker 從佇列取出 key，呼叫 **Reconcile(key)**：從快取讀現況、算差距、寫回 API server。失敗就延遲重排（指數退避）。

用 Go 的 controller-runtime 寫起來大概是這樣（精簡版）：

~~~go
func (r *OrderAppReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    var app v1.OrderApp
    if err := r.Get(ctx, req.NamespacedName, &app); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err) // 已被刪除就結束
    }
    var pods corev1.PodList
    r.List(ctx, &pods, client.InNamespace(req.Namespace),
        client.MatchingLabels{"app": app.Name})

    diff := int(app.Spec.Replicas) - len(pods.Items)
    switch {
    case diff > 0:
        return ctrl.Result{}, r.createOnePod(ctx, &app) // 一次只做一小步
    case diff < 0:
        return ctrl.Result{}, r.Delete(ctx, &pods.Items[0])
    }
    return ctrl.Result{}, nil // 已經一致
}
~~~

兩個設計重點：

- **Reconcile 必須是冪等的**（idempotent，第 59 堂 Kafka 消費者那套）：同一個 key 被處理兩次、十次，結果都一樣。因為你只拿到 key，不知道是「新增」還是「修改」事件。
- **快取可能是舊的**。你讀到 2 份、建了第 3 份，但其實上一輪建的那份還沒出現在快取裡，就會多建。真正的 ReplicaSet 控制器用「expectations」記住「我剛剛送出了幾個建立請求」來避免這種重複。

### 樂觀並行控制：resourceVersion

兩個控制器同時改同一個物件怎麼辦？每個物件都帶一個 **resourceVersion**（來自 etcd 的 revision，概念上就是第 31 堂 MVCC 的版本號）。更新時 API server 會比對：你讀到的版本已經不是最新的，就回 **409 Conflict**，你要重新讀、重新算、再寫。這就是 **compare-and-swap**（第 53 堂 lock-free 的 CAS），只是搬到分散式層級。C# 裡 EF Core 的 concurrency token（rowversion）是同一個想法。

## 4. 排程器：Filter → Score → Bind

Scheduler 從**排程佇列**（依優先權排序）一次取一個 Pod，走一條 plugin 管線：

1. **Filter（過濾）**：刪掉不可能的節點。例如：
   - NodeResourcesFit：剩餘的 **requests** 夠不夠（注意是 requests，不是實際用量）
   - Taints / Tolerations：節點貼了「GPU 專用」標籤，Pod 沒有容忍就不能來
   - NodeAffinity、Pod 反親和性（anti-affinity）、volume 所在的可用區
2. **Score（打分）**：剩下的節點每個 plugin 打 0～100 分再加權。例如 LeastAllocated（偏好空的節點，分散負載）、ImageLocality（已經有映像檔的節點加分，省下載時間）、PodTopologySpread（跨可用區平均分佈）。
3. 選最高分（同分就隨機），然後 **Reserve → Permit → Bind**：寫一個 Binding 物件到 API server，把 Pod 的 nodeName 填上。

小例子：Pod 要求 cpu: 500m、memory: 1Gi。

| 節點 | 可分配 CPU / 已被 requests 佔用 | 記憶體剩餘 | Filter | LeastAllocated 分數 |
|---|---|---|---|---|
| node-1 | 4 / 3.8 | 6Gi | ❌ CPU 不夠 | — |
| node-2 | 4 / 1.0 | 2Gi | ✅ | 中 |
| node-3 | 8 / 2.0 | 20Gi | ✅ | 高 → 選它 |

兩個工程上的取捨：

- **不一定看完所有節點**：大叢集（幾千台）時，scheduler 找到「足夠多」可行節點就停（percentageOfNodesToScore），用一點最優性換速度。這和第 65 堂 ANN「近似最近鄰」是同一種取捨。
- **Bind 是非同步的**：Scheduler 在記憶體裡先「假設」Pod 已經放上去（assume），馬上排下一個，Bind 在背景做。失敗再還原。這是典型的樂觀做法。

### 排不進去：搶占（Preemption）

高優先權的 Pod 找不到位置時，scheduler 會找「踢掉哪些低優先權 Pod 就能放下」，然後驅逐它們。所以生產環境的關鍵服務要設 PriorityClass，批次工作設低一點。

## 5. requests / limits 最後變成什麼？

這裡接回第 2、12 堂。kubelet 把設定翻成 cgroup v2：

- cpu requests → **cpu.weight**（CFS 的權重，搶 CPU 時的比例）
- cpu limits → **cpu.max**（例如 50000 100000 = 每 100ms 最多跑 50ms）。用完配額就被**節流**（throttling），即使節點其他 CPU 是閒的。
- memory limits → **memory.max**。超過就被核心 **OOM kill**（Exit code 137）。記憶體不能「節流」，只能殺。

依設定，Pod 被分成三種 **QoS 等級**：Guaranteed（requests = limits）、Burstable、BestEffort（什麼都沒設）。節點記憶體吃緊時，kubelet 先驅逐 BestEffort。

跟你的實務連結：

- **Go**：舊版 Go 的 GOMAXPROCS 看的是**整台主機**的核心數。主機 32 核、容器 limit 2 核，就會開 32 個 P 去搶 2 核的配額，造成嚴重節流、p99 延遲飆高（第 51 堂 GMP）。以前要用 uber-go/automaxprocs，Go 1.25 起執行期會自己讀 cgroup 的 CPU 限制。
- **C# / .NET**：.NET 會讀 cgroup 限制來決定 Environment.ProcessorCount、執行緒池大小（第 50、52 堂）和 GC heap 上限。記憶體 limit 設太緊，GC 還沒來得及收，容器就先被 OOM kill。

## 6. 實戰演練：一台節點突然斷電

1. kubelet 每隔幾秒更新自己的 **Lease**（心跳）。斷電後不再更新。
2. **Node 生命週期控制器**等約 40 秒沒心跳，把節點標成 NotReady，並貼上 not-ready / unreachable 的 taint。
3. Pod 預設有 300 秒的容忍時間（tolerationSeconds），到期後被標成要驅逐。這是刻意的：避免網路短暫抖動就大搬家（第 37 堂：你**無法分辨**機器是掛了還是只是很慢）。
4. ReplicaSet 控制器看到「活著的只剩 2 份」，建一個新 Pod。
5. Scheduler 把它放到別的節點。

沒有任何一個元件「知道」發生了災難，每個控制器只是在做自己的那一小步。

還有一個問題：controller-manager 和 scheduler 通常跑 3 份做高可用，但同一時間只能有一份在做事，否則會重複建 Pod。它們用的是 **Lease 物件做領導者選舉**：誰先用 CAS 寫入 Lease 誰就是 leader，定期續約，過期了其他人搶。底層的強一致性由 etcd 的 Raft 保證（第 42、44 堂）。

~~~mermaid
flowchart LR
    W[Watch 變化] --> Q[工作佇列<br/>依 key 去重]
    Q --> R[Reconcile：<br/>讀快取 → 比較 → 做一小步]
    R -- 成功 --> W
    R -- 失敗/409 --> B[指數退避重排] --> Q
~~~

## 7. 重點整理

1. Kubernetes = **宣告式狀態 + 很多控制迴圈**，元件之間只透過 API server（背後是 etcd）溝通。
2. 控制器是 **level-triggered**：用 List + Watch + 本地快取 + 工作佇列，Reconcile 必須冪等。
3. 並行寫入靠 **resourceVersion 樂觀鎖**（409 就重來）。
4. Scheduler：**Filter → Score → Bind**，看的是 **requests** 不是實際用量；排不下可以搶占低優先權 Pod。
5. requests / limits 最後變成 **cgroup 的 cpu.weight、cpu.max、memory.max**；Go 和 .NET 都要能讀到 cgroup 限制才不會被節流或 OOM。

## 8. 小測驗（答案下一堂公布）

1. 你的 Go 服務在 Kubernetes 上 CPU 使用率看起來只有 40%，但 p99 延遲很高。監控顯示 container_cpu_cfs_throttled_periods_total 一直在漲。Pod 設定 cpu limit 為 1，節點是 16 核，Go 版本是 1.21。**(a)** 為什麼使用率不高卻被節流？**(b)** 給兩種改法。

2. 你寫了一個自訂控制器，Reconcile 收到事件時這樣寫：「如果事件類型是 Created，就幫這個 OrderApp 建立一個 Service」。上線後偶爾發現有些 OrderApp 沒有 Service。**(a)** 這是違反了控制器的哪個設計原則？可能怎麼漏掉的？**(b)** 應該怎麼改寫？

3. 叢集裡每台節點都還有 30% 的 CPU **實際用量**是閒置的，但新的 Pod 卻一直卡在 Pending，事件寫著「0/20 nodes are available: 20 Insufficient cpu」。**(a)** 怎麼可能？**(b)** 從長期來看應該怎麼處理？

<details><summary>參考答案</summary>

1. **(a)** CPU limit 是用 CFS 配額實作的：每 100ms 只能用 100ms 的 CPU 時間（1 核）。Go 1.21 的 GOMAXPROCS 預設看主機的 16 核，GC 和多個 goroutine 同時在 16 個執行緒上跑，可能 10ms 就把整個 100ms 週期的配額用完，剩下 90ms 全部被暫停。平均下來使用率不高，但請求剛好碰到被暫停的那段時間，就會多等幾十毫秒，p99 被拉高。**(b)** 任選兩種：用 uber-go/automaxprocs 或手動設 GOMAXPROCS=1（或升級到 Go 1.25+，執行期會自己讀 cgroup 限制）；調高或拿掉 CPU limit，只保留 requests（很多團隊對延遲敏感的服務這樣做）；減少 GC 突發（調 GOGC / GOMEMLIMIT）。

2. **(a)** 違反了 **level-triggered**（看現在的狀態，不看事件），Reconcile 也不是冪等的。控制器重啟時錯過事件、watch 斷線後重新 List 時事件被合併成一次「更新」、建立 Service 時剛好失敗但沒有重試，任何一種情況都會讓 Created 那一刻的處理永遠不再發生。**(b)** Reconcile 不管事件類型，每次都檢查「這個 OrderApp 應該有的 Service 存不存在、內容對不對」，不存在就建立，不對就更新，已經正確就什麼都不做。建立 Service 時設 ownerReference 指回 OrderApp，並 watch Service（Owns），Service 被誤刪也會觸發重建。出錯就回傳 error 讓工作佇列自動退避重試。

3. **(a)** Scheduler 的 Filter 看的是**已經被 requests 預留的量**，不是實際用量。很多 Pod 的 cpu requests 設得遠比實際需要大（例如要 1 核、平常只用 0.2 核），節點的可分配 CPU 早就被「訂滿」了，即使實際上很閒，新 Pod 也放不進去。**(b)** 根據實際用量（例如 p95）調整 requests，可以用 VPA 的建議值；設定 LimitRange 給合理的預設值；必要時加 Cluster Autoscaler 讓叢集自動加節點；並且定期看 requests 和實際用量的差距報表。

</details>
