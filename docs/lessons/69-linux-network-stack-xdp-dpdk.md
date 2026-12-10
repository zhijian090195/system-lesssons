# 第 69 堂：Linux 網路堆疊與 XDP / DPDK

> 位置：**進階主題第二組的第三堂**，橫跨「作業系統」和「網路」兩層。往下接第 3 堂（系統呼叫）、第 4 堂（分頁與 TLB）、第 7 堂（epoll / io_uring）、第 10 堂（CPU cache），往上接第 13～15 堂（TCP/IP）、第 21 堂（負載平衡）和第 61 堂（eBPF）。這堂回答一個問題：**一個封包從網路線進來，到你的 Go / C# 程式 recv() 拿到資料，中間經過什麼？如果每秒有幾千萬個封包，為什麼 Linux 核心會撐不住？XDP 和 DPDK 又是怎麼解決的？**

## 0. 先公布第 68 堂測驗答案

1. **(a)** CPU limit 是用 CFS 配額實作的：每 100ms 只能用 100ms 的 CPU 時間（1 核）。Go 的 GOMAXPROCS 預設看主機的 16 核，GC 和多個 goroutine 同時在 16 個執行緒上跑，可能 10ms 就把整個 100ms 週期的配額用完，剩下 90ms 全部被暫停。平均使用率不高，但請求剛好碰到被暫停的那段，就多等幾十毫秒，p99 被拉高。**(b)** 任選兩種：用 uber-go/automaxprocs 或手動設 GOMAXPROCS=1（或升級到 Go 1.25+，執行期會自己讀 cgroup 限制）；調高或拿掉 CPU limit，只保留 requests；減少 GC 突發（調 GOGC / GOMEMLIMIT）。

2. **(a)** 違反了 **level-triggered**（看現在的狀態，不看事件），Reconcile 也不是冪等的。控制器重啟時錯過事件、watch 斷線後重新 List 時事件被合併成一次「更新」、建立 Service 時剛好失敗但沒有重試，任何一種情況都會讓 Created 那一刻的處理永遠不再發生。**(b)** Reconcile 不管事件類型，每次都檢查「這個 OrderApp 應該有的 Service 存不存在、內容對不對」，不存在就建立，不對就更新，已經正確就什麼都不做。建立 Service 時設 ownerReference 指回 OrderApp，並 watch Service（Owns），Service 被誤刪也會觸發重建。出錯就回傳 error 讓工作佇列自動退避重試。

3. **(a)** Scheduler 的 Filter 看的是**已經被 requests 預留的量**，不是實際用量。很多 Pod 的 cpu requests 設得遠比實際需要大（例如要 1 核、平常只用 0.2 核），節點的可分配 CPU 早就被「訂滿」了，即使實際上很閒，新 Pod 也放不進去。**(b)** 根據實際用量（例如 p95）調整 requests，可以參考 VPA 的建議值；設定 LimitRange 給合理的預設值；必要時加 Cluster Autoscaler 自動加節點；並定期看 requests 和實際用量的差距報表。

## 1. 一個封包的旅程（接收端）

先看平常的路徑。假設你的 Go 服務在 8080 埠收 TCP 資料：

~~~mermaid
flowchart TD
    A[網路線 / 光纖] --> B[網卡 NIC]
    B -->|DMA 直接寫進記憶體| C[RX ring buffer<br/>描述子環形佇列]
    C -->|硬體中斷 IRQ| D[驅動程式：關中斷，排 softirq]
    D --> E[NAPI 輪詢：一次收一批封包]
    E --> X[XDP 掛勾點<br/>還沒有 sk_buff]
    X --> F[配置 sk_buff 結構]
    F --> G[GRO：把小封包合併]
    G --> H[netfilter / iptables<br/>PREROUTING、conntrack]
    H --> I[路由判斷]
    I --> J[IP 層 → TCP 層<br/>重組、ACK、壅塞控制]
    J --> K[socket 接收佇列]
    K -->|recv / read 系統呼叫，複製一次| L[你的程式]
~~~

一步一步用白話講：

1. **DMA**：網卡不經過 CPU，直接把封包寫進事先準備好的記憶體區塊。這些區塊排成一個**環形佇列**（ring buffer），每格是一個「描述子」，記錄某塊記憶體的位址。
2. **硬體中斷**：網卡寫完後通知 CPU：「有新封包。」
3. **NAPI**：如果每個封包都中斷一次，每秒百萬個封包，CPU 光處理中斷就累死了（叫「中斷風暴」）。所以 Linux 的做法是：第一次中斷後**先關掉中斷**，改成在 softirq（軟中斷，top 裡的 si）裡**輪詢**，一次拿一批（預設最多 64 個），拿完了才把中斷打開。這就是「中斷 + 輪詢」的混合。
4. **sk_buff**：核心為每個封包配置一個 sk_buff 結構（大約 200 多 bytes 的中繼資料，加上指向資料的指標）。後面每一層都在傳這個結構。
5. **GRO**：把同一條 TCP 連線的多個小封包合併成一個大的，讓後面的層少處理幾次。
6. **netfilter**：iptables 規則、conntrack 連線追蹤都在這裡。Docker 的 port mapping、Kubernetes kube-proxy 的 iptables 模式都在這一層動手腳。
7. **TCP 層**：檢查序號、送 ACK、更新壅塞視窗（第 15、16 堂），把資料放進 socket 的接收佇列。
8. **recv()**：你的程式呼叫系統呼叫（第 3 堂），核心把資料從核心記憶體**複製**到你的 []byte 或 byte[]，再切回使用者態。Go 的 netpoller 用 epoll（第 7 堂）知道哪個 socket 有資料。

## 2. 錢花在哪裡：算一下時間預算

10 Gbps 網卡，如果封包都是最小的 64 bytes（加上前導碼和間隔，實際線上佔 84 bytes）：

~~~
10,000,000,000 bit/s ÷ (84 × 8 bit) ≈ 14,880,000 個封包/秒（14.88 Mpps）
1 秒 ÷ 14.88M ≈ 67 奈秒 / 封包
3 GHz CPU：67ns ≈ 200 個時脈週期
~~~

200 個週期是什麼概念？**一次 cache miss 讀主記憶體就要大約 100 奈秒**（第 10 堂），也就是一次 miss 就超支了。而核心路徑每個封包要做：

| 成本來源 | 說明 |
|---|---|
| 中斷與 softirq | 進出中斷、排程 softirq |
| 配置 sk_buff | 每個封包一次記憶體配置與釋放 |
| 一層一層的處理 | netfilter 規則逐條比對、conntrack 查表、路由查表 |
| 系統呼叫 | 使用者態 ↔ 核心態切換（第 3 堂） |
| 記憶體複製 | 核心 → 使用者空間複製一次 |
| cache / TLB miss | 結構分散在各處，跨核心存取（第 4、10 堂） |

結果：標準核心路徑一個核心大概處理 **一到幾百萬 pps**。對一般 Web 服務綽綽有餘（後面會說），但對 DDoS 防禦、電信設備、軟體路由器、L4 負載平衡器就不夠了。

## 3. 先橫向擴展：多佇列網卡與 RSS

第一招不是繞過核心，而是**讓更多核心一起收**：

- **RSS（Receive Side Scaling）**：現代網卡有多個 RX 佇列。網卡用封包的五元組（來源 IP、目的 IP、來源埠、目的埠、協定）算雜湊，決定丟進哪個佇列，每個佇列的中斷綁到不同 CPU。這跟第 62 堂的雜湊分片是同一個想法：**同一條連線永遠落在同一個佇列**，保證順序，也讓 cache 比較熱。
- **RPS / RFS**：網卡不支援多佇列（某些虛擬網卡）時，由核心用軟體做同樣的分散；RFS 還會把封包送到「應用程式所在的那個 CPU」，減少跨核心。
- **SO_REUSEPORT**：讓多個執行緒各開一個 socket 綁同一個埠，核心分流給它們，避免大家搶同一個 socket 的鎖。

~~~bash
ethtool -l eth0          # 看網卡有幾個佇列
ethtool -L eth0 combined 8   # 開 8 個佇列
cat /proc/interrupts | grep eth0   # 看中斷分在哪些 CPU
~~~

在雲端：AWS 的 ENA、Azure 的 Accelerated Networking 都是 **SR-IOV**，讓 VM 直接拿到網卡的一個「虛擬功能」，跳過 hypervisor 的軟體交換機；VM 越大，給的佇列越多。

## 4. 解法一：DPDK —— 整個繞過核心

DPDK（Data Plane Development Kit）的想法很直接：**核心太慢，那就不要核心。**

做法：

1. **把網卡從核心拿走**：用 VFIO 驅動把網卡交給使用者空間程式。之後 ip a 根本看不到這張網卡。
2. **Poll Mode Driver（PMD）**：不用中斷，一個 CPU 核心**永遠在迴圈裡**問網卡「有沒有新封包？」，CPU 使用率永遠 100%，即使沒流量也一樣。
3. **Hugepages**：用 2MB 或 1GB 的大頁（第 4 堂），封包緩衝區用很少的 TLB 項目就能全部覆蓋，幾乎沒有 TLB miss。
4. **預先配置的 mbuf 池**：開機時就配好幾十萬個封包緩衝區，執行時不呼叫 malloc。
5. **批次處理**：一次收 32 個封包，一起處理，攤平函式呼叫和 cache 成本。
6. **零系統呼叫、零複製**：網卡 DMA 寫進的記憶體，你的程式直接讀。
7. **一核一事**：每個核心綁一個佇列，不共享資料，不加鎖（第 53 堂 lock-free 的極端版本）。

~~~c
// DPDK 主迴圈的樣子（簡化）
for (;;) {
    uint16_t n = rte_eth_rx_burst(port, queue, bufs, 32); // 一次拿最多 32 個
    for (uint16_t i = 0; i < n; i++) {
        handle_packet(bufs[i]);   // 自己解析乙太網路、IP、UDP 標頭
    }
    rte_eth_tx_burst(port, queue, out_bufs, out_n);
}
~~~

效果：一個核心可以處理**十幾到幾十 Mpps**。

代價很大：

- **沒有 TCP/IP 堆疊**。你拿到的是原始的乙太網路訊框，TCP、ARP、ICMP 全要自己處理，或用 F-Stack、Seastar 這類使用者態堆疊。你的 Go net/http 或 ASP.NET Kestrel **不能直接用**。
- **網卡整張離開核心**：tcpdump、iptables、ss 這些工具都看不到它。
- **燒 CPU**：專門的核心永遠 100%。
- 用的地方：電信 5G 核心網的使用者面（UPF）、Open vSwitch 的 DPDK 版、軟體路由器、高頻交易、部分商用負載平衡器。

## 5. 解法二：XDP —— 在核心最前面插一段 eBPF

XDP（eXpress Data Path）走另一條路：**不要繞過核心，而是在核心最早的地方加一個快速通道。**

第 61 堂講過 eBPF：一段經過驗證器（verifier）檢查、保證不會讓核心當機的小程式。XDP 就是把 eBPF 程式掛在**驅動程式剛收到封包、還沒配置 sk_buff** 的位置（圖中的 XDP 掛勾點）。程式看完封包，回傳一個決定：

| 回傳值 | 意思 |
|---|---|
| XDP_DROP | 直接丟掉，成本最低（記憶體直接還給網卡） |
| XDP_PASS | 放行，交給正常的核心堆疊 |
| XDP_TX | 改完封包從同一張網卡送回去（例如反射、L4 負載平衡） |
| XDP_REDIRECT | 轉到另一張網卡、另一個 CPU，或 AF_XDP socket 給使用者程式 |
| XDP_ABORTED | 出錯，丟掉並記錄 |

一個丟掉 UDP 9999 埠流量的 XDP 程式（簡化，略過部分邊界檢查）：

~~~c
SEC("xdp")
int drop_udp_9999(struct xdp_md *ctx) {
    void *data     = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;

    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > data_end) return XDP_PASS;   // 驗證器要求：讀之前先檢查邊界
    if (eth->h_proto != bpf_htons(ETH_P_IP)) return XDP_PASS;

    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > data_end) return XDP_PASS;
    if (ip->protocol != IPPROTO_UDP) return XDP_PASS;

    struct udphdr *udp = (void *)ip + ip->ihl * 4;
    if ((void *)(udp + 1) > data_end) return XDP_PASS;

    if (udp->dest == bpf_htons(9999)) return XDP_DROP;   // 在 sk_buff 之前就丟掉
    return XDP_PASS;                                      // 其他照常走核心
}
~~~

用 Go 載入它很常見：cilium/ebpf 這個函式庫可以把編好的 .o 載入核心，並掛到網卡上，用 eBPF map 和 Go 程式交換資料（例如動態更新黑名單 IP）。

XDP 的優點：

- **選擇性**：只有你想特別處理的封包走快速通道，其他照樣 XDP_PASS 給核心，SSH、tcpdump、你的 Go 服務全都正常。
- **安全**：驗證器保證程式會結束、不會亂讀記憶體。
- **快**：XDP_DROP 一個核心可以做到大約 **20 Mpps 以上**（依網卡與 CPU 而定），比 iptables DROP 快一個數量級。
- **不燒 CPU**：沒流量時不用空轉。

限制：eBPF 程式有大小和迴圈限制，不能做複雜運算；不能維護 TCP 狀態機；要網卡驅動支援「原生 XDP」才最快（不支援時有比較慢的 generic 模式）。

**AF_XDP** 是兩者的中間點：用 XDP_REDIRECT 把指定的封包**零複製**送到使用者空間的 socket，其他留給核心。很多原本用 DPDK 的系統開始改用它。

真實案例：

- **Cloudflare**：用 XDP 在每台伺服器上丟 DDoS 流量。
- **Meta 的 Katran**：用 XDP 做 L4 負載平衡（第 21 堂），封包進來直接改標頭 XDP_TX 出去。
- **Cilium**：Kubernetes 的網路外掛，用 eBPF / XDP 取代 kube-proxy 的 iptables 規則。

## 6. 三條路比一比

| | 核心標準堆疊 | XDP | DPDK |
|---|---|---|---|
| 在哪處理 | 核心各層 | 驅動層，sk_buff 之前 | 使用者空間 |
| 每核心大約 | 1～數 Mpps | 十幾～20+ Mpps（DROP） | 十幾～數十 Mpps |
| TCP/IP 堆疊 | 完整 | 放行的封包用核心的 | 沒有，要自己來 |
| 網卡還在核心嗎 | 在 | 在 | 不在 |
| 沒流量時 CPU | 閒 | 閒 | 100% |
| 一般工具（tcpdump、ss） | 可用 | 可用 | 不可用 |
| 適合 | 一般應用 | DDoS、L4 LB、過濾、Kubernetes 網路 | 電信、軟體路由、極致吞吐 |

和第 7 堂的 io_uring 的區別：io_uring 減少的是**系統呼叫的次數**（批次送出 I/O 請求），封包還是走完整核心堆疊；XDP / DPDK 處理的是**封包本身在核心裡的處理成本**。

## 7. 和你的日常有什麼關係

**Docker**：預設 bridge 網路，封包走 veth pair → docker0 bridge → iptables NAT（-p 8080:80 就是一條 DNAT 規則）→ conntrack。每一步都在第 1 節的路徑上多加一段。所以壓測時 --network host 常常比較快。

**Kubernetes**：kube-proxy 的 iptables 模式，Service 一多（幾千個），規則是一條一條比對的，更新也慢；IPVS 模式用雜湊表改善；**Cilium 用 eBPF 直接查 map**，連 iptables 都不用走。

**常見的「網路慢」其實是這些**（先查這些，不要先想 DPDK）：

~~~bash
ss -ti                          # 看重傳、RTT、壅塞視窗
nstat -az | grep -i drop        # 各種丟包計數
dmesg | grep conntrack          # "nf_conntrack: table full, dropping packet"
ethtool -S eth0 | grep -i drop  # 網卡層級丟包（ring buffer 滿了）
cat /proc/net/softnet_stat      # 第 2 欄不為 0：softirq 處理不完被丟掉
~~~

**誠實的判斷**：一個 Go 或 C# API 每秒幾千到幾萬個請求，每個請求幾個封包，總共遠低於百萬 pps。瓶頸幾乎一定在資料庫、GC、鎖、序列化或第 68 堂講的 CPU limit。XDP / DPDK 是給「封包處理本身就是工作」的系統用的：防火牆、負載平衡器、閘道、電信設備。

## 8. 一句話總結

- 封包路徑：**DMA → 中斷 → NAPI 輪詢 → sk_buff → netfilter → TCP → socket → 複製給你**，每一步都要錢，64 byte 線速每個封包只有約 67 奈秒預算。
- 先用 **RSS / 多佇列 / SO_REUSEPORT** 讓更多核心一起收。
- **DPDK**：整個繞過核心，輪詢、大頁、批次、零複製，最快，但沒有 TCP 堆疊、燒 CPU。
- **XDP**：在核心最前端用 eBPF 快速處理，只處理你要的，其他照常交給核心，是 DDoS 防禦和雲原生網路的主流。

下一堂（第 70 堂）：**分散式檔案系統 GFS / HDFS**，看 Google 怎麼用一台 master 加上幾千台 chunkserver 存下整個網路的資料。

## 小測驗

1. 你在 4 核的雲端 VM 上跑一個 UDP 遊戲伺服器。高峰時 top 顯示**一個核心的 si（softirq）接近 100%**，其他三個核心幾乎閒著，玩家開始掉封包。(a) 最可能的原因是什麼？(b) 舉兩種修法。

2. 公司遭到 SYN flood，每秒約 2,000 萬個偽造的 SYN 封包，來源 IP 很分散但有共同特徵。A 提議「加 iptables DROP 規則」，B 提議「改用 DPDK 寫一個過濾器」，C 提議「寫一個 XDP 程式」。比較三個方案，你會選哪個？為什麼？

3. 同事說：「我們的 Go API 每秒 5,000 個請求，p99 延遲很高，聽說 DPDK 可以讓網路快十倍，我們改用 DPDK 吧。」你怎麼回應？你會先查什麼？

<details><summary>參考答案</summary>

1. **(a)** 所有封包的處理都擠在同一個 CPU 的 softirq 裡。常見原因：VM 的網卡只開了一個 RX 佇列（或 RSS 沒有生效），所有中斷都綁在同一個 CPU；或者流量的五元組幾乎都一樣（例如所有玩家都經過同一個代理或閘道，來源 IP 和埠都相同），RSS 雜湊後全部落到同一個佇列（第 62 堂：雜湊鍵太集中就會熱點）。**(b)** 任選兩種：用 ethtool -L 開多個佇列，並確認 irqbalance 或手動設定 IRQ affinity 把中斷分到不同 CPU；網卡不支援多佇列時開 RPS/RFS 用軟體分散；伺服器用 SO_REUSEPORT 開多個 socket 由多個執行緒接收；如果是五元組太集中，讓代理使用多個來源埠或多個連線；必要時換更大規格的 VM（雲端給的佇列數通常跟 vCPU 數成正比）。另外可以調大 ring buffer（ethtool -G）和 netdev_budget 減少瞬間丟包。

2. **iptables DROP**：規則在 netfilter，封包到這裡之前已經配置好 sk_buff、走過 GRO，還可能先經過 conntrack，每個封包的成本最高，2,000 萬 pps 很可能把所有核心的 softirq 打滿，連合法流量也一起被拖垮。**DPDK**：效能上做得到，但整張網卡離開核心，**合法的 TCP 流量也得由你的程式處理或重新送回核心**，tcpdump、ss 等工具全失效，CPU 永遠 100%，為了一個過濾器把整台機器的網路架構改掉，風險和維運成本都很高。**XDP**：在驅動層、sk_buff 配置之前就把符合特徵的封包 XDP_DROP，成本最低；合法流量 XDP_PASS 照常進核心，你的服務和所有工具都不受影響；黑名單或特徵可以透過 eBPF map 由使用者程式（例如 Go + cilium/ebpf）即時更新，不必重新載入。所以選 **C（XDP）**，這也是 Cloudflare 的做法。再搭配核心的 SYN cookies 處理漏網的部分；流量大到超過單機網卡頻寬時，就要靠上游清洗服務（例如雲端的 DDoS 防護），單機再快也收不下塞滿網路線的流量。

3. 每秒 5,000 個請求，就算每個請求來回十幾個封包，也才大約每秒十萬個封包，**遠低於核心標準堆疊每個核心百萬 pps 的能力**，網路堆疊不是瓶頸。而且 DPDK 沒有 TCP、TLS、HTTP，Go 的 net/http 不能直接跑在上面，等於要重寫整個網路層，得不償失。應該先量測找出真正的瓶頸：用分散式追蹤（第 67 堂）看延遲花在哪個服務、哪個資料庫查詢；用 Go 的 pprof 看 CPU、鎖競爭和 GC；檢查容器的 CPU limit 有沒有造成 throttling（第 68 堂）。網路方面才看 ss -ti 有沒有大量重傳、conntrack 表是否滿了、/proc/net/softnet_stat 有沒有丟包、跨可用區延遲、DNS 解析慢（第 18 堂）、連線有沒有重用（每個請求都重新做 TCP + TLS 握手，第 15、19 堂，會讓 p99 明顯變高）。用 eBPF 工具（第 61 堂，例如 tcpretrans、tcplife）可以低成本地看到這些。

</details>
