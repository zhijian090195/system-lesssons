# 第 110 堂：軟體定義網路與虛擬交換機（Veth、Bridge、VXLAN Overlay、iptables/nftables、Cilium 與 Docker/K8s 封包路徑全追蹤）

> **整體架構定位**：這是進階第九組（109～114）的第二堂，屬於**網路層與作業系統虛擬化的交會處**。第 12 堂學過 Linux Namespace / cgroup、第 14 堂學過 Ethernet / ARP / IP 路由、第 61 堂學過 eBPF、第 69 堂學過 Linux 網路堆疊。這一堂要把它們全部串起來——搞懂 **當你的 Go 或 C# 微服務跑在 Docker 或 Kubernetes 裡，送出一筆 HTTP 請求時，這個封包到底穿過了哪些「根本不存在於機房的虛擬網線與交換機」，又是怎麼跨越實體節點找到另一個 Pod 的**。

---

## 一、一台機器裡面，怎麼塞下十幾個「獨立網路」？

每次你執行 `docker run` 或在 K8s 啟動一個 Pod，容器裡都會看到自己的 `eth0`、自己的 IP（例如 `10.244.1.5`）、自己的路由表，彼此卻不會打架。這不是魔法，而是 Linux 核心內建的兩個積木拼出來的：**Network Namespace（netns）** 與 **veth pair**，再加上 **Linux Bridge**。

### 1. veth pair：一條「兩頭都要插著」的虛擬網路線

`veth`（Virtual Ethernet Device）一定**成對出現**，你可以把它想成一條真實的藍色 RJ45 網路線：
- 從 A 端塞進去的封包，會原封不動從 B 端冒出來；
- 它一頭插進**容器的 netns**，改名叫 `eth0`；
- 另一頭留在**宿主機的 root netns**，通常叫 `vethXXXX`。

### 2. Linux Bridge：核心裡寫出來的 L2 虛擬交換機

單有一條網路線，容器只能跟宿主機說話；要讓同一台宿主機上的 10 個容器彼此互通，Linux 核心提供了一個純軟體的 L2 交換機——**Bridge**（在 Docker 預設叫 `docker0`，在 K8s CNI 常見叫 `cni0`）。
- 它一樣會維護一張 **MAC 位址轉發表（FDB，Forwarding Database）**；
- 每個容器的宿主機端 `vethXXXX` 都像插在實體交換機埠口一樣，接進 `docker0` / `cni0`；
- Bridge 本身也是一個網路介面（帶 Gateway IP，例如 `172.17.0.1` 或 `10.244.1.1`），讓容器能把目的地不在同網段的封包交給宿主機核心路由層。

~~~mermaid
flowchart LR
    subgraph PodA["Pod A netns (10.244.1.5)"]
        AApp["Go / C# App"] --> AEth["eth0"]
    end
    subgraph PodB["Pod B netns (10.244.1.6)"]
        BApp["Go / C# App"] --> BEth["eth0"]
    end
    subgraph Host["Host root netns"]
        VA["vethA"]
        VB["vethB"]
        BR["Bridge: cni0 (10.244.1.1)"]
        RT["Host IP Routing + Netfilter"]
        HEth["eth0 (192.168.10.11)"]
    end
    AEth <--> VA
    BEth <--> VB
    VA <--> BR
    VB <--> BR
    BR <--> RT
    RT <--> HEth
~~~

**同節點通訊**最單純：Pod A 送給 Pod B（同在 `10.244.1.0/24`）→ 查 Pod A 路由表發現同網段 → 直接丟進 `eth0` → 透過 veth 冒出 `vethA` → 進 `cni0` bridge 查 MAC 表 → 從 `vethB` 塞進 Pod B 的 `eth0`。**全程甚至沒經過宿主機的實體網卡 `eth0`，也沒進 IP 層路由。**

---

## 二、跨節點怎麼辦？Underlay vs Overlay 與 VXLAN 封裝

問題來了：如果 Pod A 在 **Node 1**（宿主機 IP `192.168.10.11`），要呼叫在 **Node 2**（宿主機 IP `192.168.10.12`）上的 Pod C（`10.244.2.8`），中間那台雲端 VPC 的實體交換機或路由器**根本不認識 `10.244.x.x` 這個網段**！

工程界有兩派解法：

| 方案 | 做法 | 代表實作 | 優缺點 |
|---|---|---|---|
| **Underlay 路由模式** | 直接透過 BGP 把「哪個 Pod CIDR 在哪台 Node 上」公告給底層交換機/雲端路由器 | Calico (BGP)、Azure CNI、GKE VPC-native | 無額外封裝開銷、MTU 滿血 1500；但受限於雲端路由表上限與底層網路權限 |
| **Overlay 疊加網路** | 把原本的 L2 封包整包塞進一個 **UDP 封包**裡，用宿主機 IP 送過底層網路，到對面再拆包 | **VXLAN**（Flannel、Calico VXLAN、Cilium VXLAN） | 對底層網路零侵入、幾乎任何機房都能跑；但多了封裝/解封裝 CPU 開銷與 **MTU 縮水** |

### VXLAN 的封包長什麼樣？（多出整整 50 Bytes！）

VXLAN（Virtual Extensible LAN）的本質就是 **MAC-in-UDP**——它用一個 **24-bit 的 VNI（VXLAN Network Identifier）**來區分最多約 1,677 萬個虛擬二層網路（遠超傳統 VLAN 的 4,094 個上限），預設走 **UDP Port 4789**。

~~~mermaid
flowchart LR
    OE["Outer Eth: 14B"] --- OI["Outer IP: 20B"]
    OI --- OU["Outer UDP 4789: 8B"]
    OU --- VX["VXLAN Header (VNI): 8B"]
    VX --- IE["Inner Eth: 14B"]
    IE --- II["Inner IP (Pod to Pod): 20B"]
    II --- IPAY["TCP + HTTP/gRPC Payload: <=1410B"]
~~~

來算這筆**你遲早會在線上踩到的帳**：
- 一般乙太網路標準 MTU 是 **1500 bytes**（不含 Outer Eth 14B）。
- VXLAN 在原本的內層 IP 封包外面，多包了：`Outer IP (20B) + Outer UDP (8B) + VXLAN Header (8B) + Inner Eth (14B) = 50 bytes`！
- 所以 **Inner 介面（例如 `flannel.1` 或容器內 `eth0`）的 MTU 必須降到 `1450`**，否則封裝後的外層 IP 封包就會超過 1500 bytes。

### 線上經典靈異現象：「Ping 得通、小 JSON 沒事、上傳 PDF 或大回應直接卡死」

這就是惡名昭彰的 **MTU 黑洞（Path MTU Black Hole）**：
1. 小請求（幾百 bytes）封裝後小於 1500 bytes，順暢通過；
2. 某支 API 回傳較大的 JSON 或檔案時，TCP 切出接近 1460 bytes 的 payload；
3. 如果某個環節（例如 Docker-in-Docker、VPN、誤配的 CNI）把容器 MTU 留在 `1500`，而且 TCP 設了 **DF（Don't Fragment）** 位元、防火牆又擋掉了 ICMP *Fragmentation Needed* 訊息——**封包會在半路被靜默丟掉**，看起來就像對面伺服器突然不回話直到 timeout！

在 Linux 裡，通常要同時做到兩件事：正確設定虛擬介面 MTU（如 `1450`），並靠 **TCP MSS Clamping**（在 TCP 握手 SYN 時把 MSS 壓到 `MTU - 40 = 1410`）來防止大封包。

---

## 三、iptables / nftables 與 conntrack：K8s Service 怎麼「變出」虛擬 IP？

在 Docker 和 Kubernetes 裡，還有另一種魔法：**你明明打的是 `http://invoice-api.default.svc`，DNS 解析出一個 `ClusterIP: 10.96.45.12`，但這張網路上沒有任何一台機器的網卡綁著 `10.96.45.12`！**

傳統 Kubernetes（`kube-proxy` iptables 模式）完全靠 Linux 核心的 **Netfilter 框架（iptables / nftables）**搭配 **conntrack（連線追蹤表）**完成這場魔術：

1. **DNAT（去程）**：Pod A 送出封包給 `10.96.45.12:80` → 經過宿主機的 Netfilter `NAT PREROUTING / OUTPUT` 鏈 → `kube-proxy` 預先寫好的規則用 `statistic --mode random` 隨機挑一個活著的後端 Pod IP（例如 `10.244.2.8:8080`），**當場改寫目的 IP 與 Port**。
2. **conntrack 記帳**：核心把這條「`10.96.45.12:80` ↔ `10.244.2.8:8080`」的映射記進 conntrack 表。
3. **反 DNAT（回程）**：當 `10.244.2.8:8080` 回封包給 Pod A 時，如果來源 IP 是 `10.244.2.8`，Pod A 會一臉問號（「我剛剛是問 `10.96.45.12` 啊，你是誰？」）直接丟掉。所以封包回到宿主機時，conntrack 查到紀錄，**自動把來源 IP 改回 `10.96.45.12:80`**，完美瞞天過海。
4. **SNAT / Masquerade（出外網）**：當 Pod 要連外部 API（如 OpenAI、MyInvois、銀行閘道）時，Pod 的私有 IP（`10.244.1.5`）在網際網路上根本無法回包；宿主機的 `POSTROUTING` 會做 **SNAT（Masquerade）**，把來源 IP 改成宿主機公網/VPC IP，回來再還原。

### iptables 模式的兩大致命傷

1. **`O(N)` 線性比對**：叢集裡有 5,000 個 Service、上萬個 Pod 時，`iptables` 規則鏈會長到數萬條。每開一條新連線，封包可能要從頭線性掃過整張鏈；而且每次更新一條規則，傳統 `iptables-restore` 常要整表重載。
   - **`nftables`** 改進了核心結構，支援雜湊集合（sets/maps），減少了部分規則重載與匹配痛點。
   - **IPVS 模式**把負載平衡規則放進核心雜湊表，轉發降到 `O(1)`。
2. **conntrack 表打爆**：高併發短連線（例如沒開 Keep-Alive、每次都新建 TCP/HTTP 連線）會迅速塞滿 `nf_conntrack_max`。一旦滿了，核心會直接把新封包丟掉並在 `dmesg` 瘋狂噴 `nf_conntrack: table full, dropping packet`。

---

## 四、Cilium 與 eBPF：直接跳過「冗長的虛擬安檢門」

還記得第 61 堂學的 **eBPF** 嗎？**Cilium** 就是用 eBPF 把整個 Docker/K8s 的虛擬網路資料面重寫了一遍——它不再把封包一層層丟進 `cni0` bridge、`iptables` 長鏈、甚至整個 TCP/IP 堆疊。

~~~mermaid
flowchart TB
    subgraph Legacy["傳統 kube-proxy (iptables) 路徑"]
        L1["Pod A eth0"] --> L2["veth + cni0 Bridge"]
        L2 --> L3["Host IP Stack + Netfilter/iptables O(N)"]
        L3 --> L4["conntrack"] --> L5["VXLAN / Host eth0"]
    end
    subgraph EBPF["Cilium (eBPF) 路徑"]
        E1["Pod A socket (connect/sendmsg)"] --> E2["eBPF Map O(1) 直轉後端 Pod IP"]
        E2 --> E3["TC eBPF 直達目標 veth / Host eth0"]
    end
~~~

看懂上圖你就知道 Cilium（尤其搭配 `kube-proxy replacement`）為什麼快這麼多：
- **Socket-level LB（Socket 層負載平衡）**：當 Go 或 C# 程式呼叫 `connect("10.96.45.12:80")` 的**那一瞬間**，掛在 cgroup 上的 eBPF 程式就直接查 **eBPF Hash Map（`O(1)`）**，當場把目標改成真實後端 Pod IP。**根本不需要對每個封包逐一做 DNAT！**
- **繞過冗餘層**：直接透過 **TC（Traffic Control）eBPF hook** 用 `bpf_redirect` 把封包塞進目標 `veth` 或實體網卡，省掉無數次 Netfilter 遍歷。
- **L3/L4/L7 可觀測性（Hubble）**：因為所有封包決策本來就在 eBPF 裡跑，Cilium 能幾乎零成本輸出「哪個 Pod 在幾毫秒內呼叫哪個 Service、被哪條 NetworkPolicy 擋掉」。

> 小補充：上圖中 `E1 → E2 → E3` 在同節點下甚至可以直接 **bypass Host TCP/IP Stack**，把延遲與 CPU 開銷明顯拉低；在跨節點下同樣能配合 VXLAN 或原生 BGP 路由工作。

---

## 五、連結到你的實務：Go、C#、Docker 與雲端除錯

### 1. 實戰排查：進容器看虛擬網路長什麼樣

```bash
# 在 Linux 宿主機上看 bridge、veth 與 FDB（MAC 學習表）
ip link show type veth
bridge fdb show br docker0

# 看每個介面的 MTU（確認 overlay 介面是不是 1450）
ip addr | grep -E "^[0-9]+:|mtu"

# 看 K8s/Docker 的 NAT 規則（觀察 ClusterIP DNAT 與 Masquerade）
sudo iptables -t nat -S | head -n 40

# 檢查 conntrack 是否快滿了
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max
```

### 2. Go 實務：為什麼偶爾出現「大 JSON 請求 Timeout」，而且排查時很像 DNS 問題？

當你在 K8s / Docker Overlay 網路裡用 Go `net/http` 呼叫內部或外部 API，若遇到「`/healthz` 秒回、但上傳檔案或大查詢必 timeout」，可以寫個小工具確認實際的連線、回應與逾時階段（`httptrace`）或直接用 `ping -M do -s 1472 <target>` 測試路徑 MTU。

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptrace"
	"time"
)

func main() {
	client := &http.Client{Timeout: 5 * time.Second}
	req, _ := http.NewRequest("POST", "http://invoice-api.default.svc/upload", nil)

	trace := &httptrace.ClientTrace{
		GotConn: func(info httptrace.GotConnInfo) {
			fmt.Println("已建立/複用連線，Remote:", info.Conn.RemoteAddr(), "Reused:", info.Reused)
		},
		WroteRequest: func(info httptrace.WroteRequestInfo) {
			fmt.Println("請求寫出結果，Err:", info.Err)
		},
		GotFirstResponseByte: func() {
			fmt.Println("收到第一個回應位元組（若卡在這裡，常要檢查 MTU 或對端處理）")
		},
	}

	resp, err := client.Do(req.WithContext(httptrace.WithClientTrace(req.Context(), trace)))
	if err != nil {
		fmt.Println("請求失敗:", err)
		return
	}
	defer resp.Body.Close()
	fmt.Println("HTTP Status:", resp.Status)
}
```

### 3. C# (.NET) 實務：K8s 擴縮容後，流量為什麼「死咬著舊 Pod 不放」？

這題結合了今天的 **iptables / conntrack / Cilium Socket-level LB** 與 .NET 的連線池行為：
- 假設你在 .NET 使用長壽命的 `HttpClient`，背後預設開啟 HTTP Keep-Alive；
- **iptables / conntrack 或 Cilium Socket LB 只在「建立新 TCP 連線」的那一刻做負載平衡挑後端 Pod**！
- 所以當 K8s 從 2 個 Pod 橫向擴展到 6 個 Pod 時，如果你的 `HttpClient` 一直抱著原本那條 TCP 連線不放，所有請求還是會一直灌給舊的那 2 個 Pod，新 Pod 幾乎閒著！

解法：在 .NET 設定合理的 `PooledConnectionLifetime`，讓連線定期輪替、重新觸發 Service 負載平衡：

```csharp
var handler = new SocketsHttpHandler
{
    // 每 2 分鐘主動汰換一次閒置/舊連線，避免 K8s 擴縮容或滾動更新時流量卡在舊 Pod
    PooledConnectionLifetime = TimeSpan.FromMinutes(2),
    PooledConnectionIdleTimeout = TimeSpan.FromMinutes(1),
};

// 全域共用單一 HttpClient（避免短命 new 導致 TIME_WAIT 與 conntrack 表爆量！）
var httpClient = new HttpClient(handler);
```

### 4. 雲端（Azure AKS / GCP GKE）選型直覺

- **追求最高網路效能與大叢集擴展**：優先選 **Underlay 原生 VPC 路由 + eBPF 資料面**（例如 GKE Dataplane V2 本質就是 Cilium；AKS 也可選 Azure CNI Overlay 或 Cilium 資料面）。
- **重點避坑**：如果公司網路政策需要混用 **VPN / ExpressRoute / Interconnect + 容器 Overlay**，上線前一定要先算清楚整條路徑的最小 MTU，並在壓測時包含 **大 Payload（例如 > 10 KB、圖片/PDF 上傳）**，不要只測 `/healthz`！

---

## 六、本堂核心重點一句話總結

- **同節點容器網路**：`netns` 隔離 + `veth pair` 虛擬線 + `Linux Bridge` 軟體交換機。
- **跨節點 Overlay**：**VXLAN** 把內層乙太網訊框塞進 UDP 4789，多出 **50 bytes** 標頭，最怕 MTU 設錯導致「小包通、大包卡死」。
- **Service 虛擬 IP**：`kube-proxy` iptables 用 `O(N)` 線性規則 + `conntrack` 狀態表做 DNAT/SNAT；**Cilium (eBPF)** 改用 `O(1)` Map 與 socket-level LB，直接跳過冗長路徑。
- **應用程式搭配**：Go / C# 服務一定要複用長連線防止打爆 `conntrack`，同時設定連線輪替上限避免擴縮容時流量死咬舊 Pod。

---

## 七、小測驗（答案將於第 111 堂開頭公布）

1. **封包路徑與 MTU 計算**：
   - (a) 假設底層實體網路的 MTU 是 `1500` bytes，叢集採用 **VXLAN Overlay**。請列出多出來的 **50 bytes** 各自是哪些標頭，並說明容器內 `eth0` 的 MTU 應該設為多少？
   - (b) 你部署一個文件上傳 API（接收 PDF），健康檢查 `GET /healthz` 完全正常，但只要上傳超過幾 KB 的檔案就會 timeout。請從 MTU / DF 位元 / ICMP 的角度解釋可能發生了什麼事，並說出一個在 OS 或網路層常用的緩解方法。

2. **K8s Service 虛擬 IP 與 conntrack**：
   - (a) 當 Pod A 呼叫 `ClusterIP 10.96.45.12:80` 被 `iptables` DNAT 轉給 Pod C（`10.244.2.8:8080`）後，為什麼回程封包**一定要經過 `conntrack` 改寫來源 IP**？如果不改寫，Pod A 的 TCP 堆疊會怎麼處理？
   - (b) 如果某個高併發 C# 服務把 `new HttpClient()` 寫在每次請求的 `using` 區塊裡，在底層 Linux 的 `conntrack` 會引發什麼災難？反過來，如果改成「永久不輪替的單一長連線」，在 K8s 擴縮容時又會有什麼問題？

3. **iptables vs Cilium (eBPF)**：
   - 當叢集規模成長到上千個 Service 時，請說明 **傳統 `kube-proxy` iptables 模式** 和 **Cilium（啟用 kube-proxy replacement）** 在 **轉發時間複雜度** 以及 **「封包到底走過哪些層」** 這兩件事上的本質差異。

<details><summary>參考答案</summary>

1. **封包路徑與 MTU 計算**：
   - **(a)** VXLAN 在原本的內層 IP 封包外面多了 **50 bytes**：
     - Outer IP Header：**20 bytes**
     - Outer UDP Header（port 4789）：**8 bytes**
     - VXLAN Header（含 24-bit VNI）：**8 bytes**
     - Inner Ethernet Header：**14 bytes**
     - 合計：`20 + 8 + 8 + 14 = 50 bytes`。因此容器內 `eth0` / overlay 介面的 MTU 通常要設為 `1500 - 50 = 1450`。
   - **(b)** 這就是典型的 **Path MTU Black Hole（MTU 黑洞）**。`/healthz` 回應很小，封裝後低於 1500 bytes 可順利通過；但上傳大檔時 TCP 送出較大的封包（加上 50B VXLAN 標頭後超過 1500B），若該封包帶有 **DF（Don't Fragment）** 標記、中間設備又丟棄封包且防火牆攔截了 ICMP *Fragmentation Needed* 訊息，發送端就永遠不知道要縮小封包，只能一直重傳直到 timeout。
     - **緩解方法**：正確將 overlay / 容器介面 MTU 調整為 `1450`（或更小，若還有 VPN 層），並啟用 **TCP MSS Clamping**（在 TCP 握手時將 MSS 限制在 `MTU - 40`，例如 `1410`），同時避免無差別封鎖 ICMP Type 3 Code 4（Fragmentation Needed）。

2. **K8s Service 虛擬 IP 與 conntrack**：
   - **(a)** Pod A 送出的連線在它的 TCP socket 四元組紀錄裡，對端是 `10.96.45.12:80`。如果回程封包直接帶著真實後端 `10.244.2.8:8080` 的來源 IP 回來，Pod A 會認為這是「一個完全不認識的位址寄來的不明封包」，無法匹配到任何已開啟的 TCP socket，於是直接丟棄（或回 RST），握手與通訊會徹底失敗。`conntrack` 記住 DNAT 映射表後，在回程自動把來源 IP/Port 改回 `10.96.45.12:80`，對 Pod A 來說才像真的跟 Service 通訊。
   - **(b)**
     - 每次請求都 `new HttpClient()` 會造成大量短命 TCP 連線建立與關閉（伴隨 `TIME_WAIT` 與 ephemeral port 耗盡），同時讓核心的 **`nf_conntrack` 表快速塞滿**，一旦達到 `nf_conntrack_max` 就會直接丟棄新封包並出現 `table full, dropping packet`。
     - 反過來，如果單一長連線**永遠不輪替**，由於 iptables DNAT 與 Cilium Socket-level LB 都是在**建立新 TCP 連線時**才挑選後端 Pod，當 K8s 橫向擴容出新 Pod 時，舊的長連線仍會死死綁在舊 Pod 上，造成嚴重負載不均。實務解方是**共用連線池 + 設定合理的 `PooledConnectionLifetime`**（例如 1～5 分鐘）。

3. **iptables vs Cilium (eBPF)**：
   - **轉發時間複雜度**：傳統 `kube-proxy` iptables 模式使用線性規則鏈，尋找匹配 Service 規則是 **`O(N)`**（隨 Service 與 Endpoint 數量增加而變慢）；Cilium 使用 **eBPF Hash Map** 查表，轉發與查找接近 **`O(1)`**。
   - **封包走過的路徑差異**：
     - 傳統 iptables 模式需要讓封包進到宿主機網路堆疊、通過 Bridge（`cni0`）、逐條比對 Netfilter / iptables 鏈並依賴 conntrack 逐包做 DNAT/反 DNAT。
     - Cilium（啟用 `kube-proxy replacement`）可以在應用程式呼叫 **`connect()` / `sendmsg()` 的 socket 層** 就直接把目標位址替換成後端 Pod IP（不必每個封包重複 DNAT），並透過 **TC eBPF hook (`bpf_redirect`)** 直接把封包送進目標 `veth` 或實體網卡，大幅減少核心層的繞行與 CPU 開銷。

</details>
