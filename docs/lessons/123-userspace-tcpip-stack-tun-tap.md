# 第 123 堂：用 TUN/TAP 在使用者態寫一個迷你 TCP/IP stack

> **整體架構定位**：這是進階第十一組「動手實作組」（121～126）的第三堂，位在**網路**和**作業系統**的交界。第 13～16 堂學了 IP、TCP 握手和壅塞控制，第 121 堂學了 `ioctl` 與字元裝置。這堂把兩者接起來：向核心借一張「虛擬網卡」，由你自己的 Go 程式接收封包，並回應 ping 和 TCP 連線。

---

## 零、先公布第 122 堂小測驗答案

1. **C# 存設定檔變成 0 bytes**：(a) `stream.Flush()` 只把 .NET 自己的緩衝區交給作業系統，資料還在 page cache，沒有落到磁碟。接著 `File.Move`（rename）是 metadata 操作，會被 journal 記錄、可能比資料先 commit。斷電後目錄已經指向新 inode，但資料區塊從沒寫下去，所以是 0 bytes。(b) 缺的兩次 fsync：rename **之前**對 `settings.tmp` 做 fsync（.NET 用 `FileStream.Flush(flushToDisk: true)`），rename **之後**對所在目錄做 fsync，讓新的目錄項目也持久化（.NET 沒有直接 API，要 P/Invoke `open` 目錄再 `fsync`，或用 Mono.Posix）。
2. **ext4 vs ZFS 改寫中間 4 KB**：ext4 `data=ordered` 只 journal metadata，改寫已存在的區塊是**原地覆寫**、不經過 journal。斷電時可能讀到舊的、新的，或者在磁碟只保證 512 B 扇區原子時讀到**一半新一半舊**（torn write）。ZFS 是 CoW：新資料寫到別處，同一個 txg 結束才切換 uberblock。重開後要嘛是整塊舊的、要嘛是整塊新的，而且每個區塊都有 checksum，就算真的寫壞也查得出來。所以只有 ext4 可能出現一半新一半舊。
3. **PostgreSQL 放 ZFS 每小時快照**：優點是 (1) 快照幾乎瞬間完成、只佔變動區塊的空間，一天 24 個也負擔得起；(2) 有 checksum/scrub 防靜默損壞，還可以用 `zfs send -i` 增量複寫到異地。要注意的是 (1) **雙重寫入**：PG 有 WAL 加 full_page_writes，ZFS 本身又是 CoW，寫入放大明顯。recordsize 預設 128K，PG 頁是 8K，要調成 8K/16K，也要控制碎片化。(2) 快照是 **crash-consistent**：還原等於 PG 剛斷電，要靠 WAL replay 才能恢復。資料目錄和 pg_wal 必須在**同一個**快照裡原子拍下（或者用 `pg_backup_start/stop` 包起來），還要實際演練還原。第 26 堂的 **WAL 歸檔 + base backup 做 PITR**（時間點還原）可以當替代或互補方案：它能回到任意一秒，不只限於整點。

---

## 一、為什麼要在使用者態「自己當網路卡另一端」？

平常寫 `net.Listen("tcp", ":8080")` 時，TCP 的所有細節（握手、序號、重傳、視窗）都由核心完成，你只拿到一條乾淨的位元組流。自己寫一遍的好處是：第 15 堂畫過的狀態圖，會變成你親手寫的 `switch`。

業界其實到處都有使用者態的 TCP/IP stack：

| 專案 | 用途 |
|---|---|
| **gVisor netstack**（Go） | Google 的沙箱容器執行環境，容器的網路完全不碰主機核心 |
| **Tailscale / wireguard-go** | 透過 TUN 裝置接封包，加密後經 UDP 送出。Tailscale 的 userspace 模式直接用 gVisor netstack |
| **lwIP / smoltcp** | 嵌入式裝置（第 114 堂）常用的輕量 stack |
| **DPDK + F-Stack/Seastar** | 繞過核心追求極致吞吐量（第 7 堂提過的 kernel bypass） |

---

## 二、TUN 和 TAP：核心給你的一個「假網卡」

`/dev/net/tun` 是一個字元裝置（就是第 121 堂講的那種）。程式 `open` 它之後，用 `ioctl(fd, TUNSETIFF, &ifr)` 建立一張虛擬網卡。之後：

- 核心要從這張卡「送出」的封包 → 你的程式 `read(fd)` 就會讀到
- 你的程式 `write(fd)` 寫進去的封包 → 核心當作從這張卡「收到」的

| | TUN | TAP |
|---|---|---|
| 層級 | L3（第 13 堂的網路層） | L2（資料鏈結層） |
| 讀到的東西 | **IP 封包**（從 IPv4 header 開始） | **Ethernet frame**（含 MAC） |
| 要自己處理 | IP、ICMP、TCP | 再多 ARP（第 14 堂）和 Ethernet |
| 典型用途 | VPN（WireGuard、OpenVPN tun 模式） | VM 橋接網路、QEMU |

這堂用 **TUN**，少處理一層。`ifr` 要加 `IFF_NO_PI` 旗標，否則每個封包前面會多 4 bytes 的協定資訊，解析時所有 offset 都會錯位。

```mermaid
sequenceDiagram
    participant P as ping / nc（主機上的程式）
    participant K as Linux 核心（路由 + 真的 TCP/IP）
    participant T as tun0（虛擬網卡）
    participant G as 你的 Go 程式（假裝是 10.0.0.2）
    P->>K: ping 10.0.0.2
    K->>K: 查路由表：10.0.0.0/24 走 tun0
    K->>T: 送出 IPv4 + ICMP Echo Request
    T->>G: read(fd) 讀到原始 IP 封包
    G->>G: 解析、交換位址、改 type、重算 checksum
    G->>T: write(fd) 寫回 Echo Reply
    T->>K: 核心當成「從 tun0 收到」
    K->>P: ping 顯示 64 bytes from 10.0.0.2
```

重點：核心並**不擁有** 10.0.0.2 這個位址，它只知道「往那裡的封包要從 tun0 送出去」。所以 10.0.0.2 背後的 IP、ICMP、TCP 全部由你的程式負責。

### 環境準備（Linux；你的 MacBook 用 Docker 就行）

macOS 只有 `utun`，行為不同，而且沒有原生 TAP。最簡單的做法是開一個 Linux 容器：

```bash
docker run -it --rm --cap-add NET_ADMIN --device /dev/net/tun golang:1.23 bash
# 容器內：
ip tuntap add dev tun0 mode tun
ip addr add 10.0.0.1/24 dev tun0   # 核心這端是 10.0.0.1
ip link set tun0 up                # 我們的程式扮演 10.0.0.2
```

`--cap-add NET_ADMIN` 是第 12 堂講的 Linux capability，`--device` 則把 `/dev/net/tun` 這個字元裝置交給容器。

---

## 三、第一步：讀封包、認出 IPv4

IPv4 header（第 14 堂）裡最常用的欄位：

```
 0      4      8              16                      31
+------+------+---------------+-----------------------+
|Ver=4 | IHL  |     TOS       |     Total Length      |
+------+------+---------------+-----------------------+
|        Identification       | Flags | Frag Offset   |
+---------------+-------------+-----------------------+
|     TTL       | Protocol    |   Header Checksum     |   Protocol: 1=ICMP, 6=TCP
+---------------+-------------+-----------------------+
|                  Source Address (12..15)            |
|                Destination Address (16..19)         |
+-----------------------------------------------------+
```

```go
package main

import (
    "encoding/binary"
    "log"

    "github.com/songgao/water" // 底下就是 open /dev/net/tun + ioctl(TUNSETIFF, IFF_TUN|IFF_NO_PI)
)

func main() {
    ifce, err := water.New(water.Config{
        DeviceType:             water.TUN,
        PlatformSpecificParams: water.PlatformSpecificParams{Name: "tun0"},
    })
    if err != nil { log.Fatal(err) }

    buf := make([]byte, 1500) // MTU
    for {
        n, err := ifce.Read(buf)
        if err != nil { log.Fatal(err) }
        pkt := buf[:n]
        if pkt[0]>>4 != 4 { continue } // 先只處理 IPv4
        ihl := int(pkt[0]&0x0f) * 4     // header 長度，單位是 4 bytes
        total := int(binary.BigEndian.Uint16(pkt[2:4]))
        switch pkt[9] {
        case 1:
            handleICMP(ifce, pkt[:total], ihl)
        case 6:
            handleTCP(ifce, pkt[:total], ihl)
        }
    }
}
```

注意 **網路位元組序是 big-endian**，一律用 `binary.BigEndian`。C# 也一樣，要用 `BinaryPrimitives.ReadUInt16BigEndian`，不能直接 `BitConverter`，因為 x86/ARM 是 little-endian。

### Internet checksum：整個 stack 最常出錯的地方

IP、ICMP、TCP 共用同一個演算法：把資料每 16 bit 相加，進位折回低位，最後取反（ones' complement）。

```go
func checksum(b []byte) uint16 {
    var sum uint32
    for i := 0; i+1 < len(b); i += 2 {
        sum += uint32(b[i])<<8 | uint32(b[i+1])
    }
    if len(b)%2 == 1 { sum += uint32(b[len(b)-1]) << 8 } // 奇數長度補 0
    for sum>>16 != 0 { sum = sum&0xffff + sum>>16 }     // 進位折回
    return ^uint16(sum)
}
```

算之前要先把 checksum 欄位清成 0。驗證時對整個 header（含 checksum）再算一次，結果應該是 0。

---

## 四、第二步：回應 ping（ICMP Echo）

ICMP Echo Request 的 type 是 8，Reply 是 0。回應只要做四件事：**交換來源與目的 IP**、**type 改成 0**、**重算 ICMP checksum**、**重算 IP header checksum**。

```go
func handleICMP(ifce *water.Interface, pkt []byte, ihl int) {
    icmp := pkt[ihl:]
    if icmp[0] != 8 { return } // 只處理 Echo Request
    // 1. 交換位址
    var tmp [4]byte
    copy(tmp[:], pkt[12:16]); copy(pkt[12:16], pkt[16:20]); copy(pkt[16:20], tmp[:])
    // 2. ICMP：type=0，重算 checksum
    icmp[0] = 0
    icmp[2], icmp[3] = 0, 0
    binary.BigEndian.PutUint16(icmp[2:4], checksum(icmp))
    // 3. IP header：TTL 重設，重算 checksum
    pkt[8] = 64
    pkt[10], pkt[11] = 0, 0
    binary.BigEndian.PutUint16(pkt[10:12], checksum(pkt[:ihl]))
    ifce.Write(pkt)
}
```

在另一個終端機執行 `ping 10.0.0.2`，看到 `64 bytes from 10.0.0.2` 就代表你的「網路卡另一端」活起來了。搭配 `tcpdump -i tun0 -n` 看封包，checksum 錯的封包會被核心直接丟掉，ping 也就沒有回應。

---

## 五、第三步：最小 TCP，能握手、收資料、回聲、關閉

### 5.1 每條連線一個 TCB

第 15 堂講過，一條 TCP 連線由四元組（src IP, src port, dst IP, dst port）識別。核心為每條連線維護一個 **TCB（Transmission Control Block）**，我們也照做：

```go
type connKey struct {
    srcIP, dstIP     [4]byte
    srcPort, dstPort uint16
}

type tcb struct {
    state  int    // LISTEN / SYN_RCVD / ESTABLISHED / LAST_ACK
    sndNxt uint32 // 下一個要送出的序號
    rcvNxt uint32 // 期待收到的下一個序號（也就是要回的 ACK 值）
}

var conns = map[connKey]*tcb{}
```

### 5.2 狀態機（被動開啟 + 被動關閉的最小子集）

```mermaid
stateDiagram-v2
    [*] --> LISTEN
    LISTEN --> SYN_RCVD: 收到 SYN / 回 SYN+ACK
    SYN_RCVD --> ESTABLISHED: 收到 ACK（ack == sndNxt）
    ESTABLISHED --> ESTABLISHED: 收到資料 / 回 ACK + 回聲資料
    ESTABLISHED --> LAST_ACK: 收到 FIN / 回 ACK+FIN（合併 CLOSE_WAIT）
    LAST_ACK --> [*]: 收到最後的 ACK
```

### 5.3 核心邏輯

```go
const (FIN = 0x01; SYN = 0x02; RST = 0x04; PSH = 0x08; ACK = 0x10)

func handleTCP(ifce *water.Interface, pkt []byte, ihl int) {
    seg := pkt[ihl:]
    off := int(seg[12]>>4) * 4          // TCP header 長度
    flags := seg[13]
    seq := binary.BigEndian.Uint32(seg[4:8])
    ack := binary.BigEndian.Uint32(seg[8:12])
    payload := seg[off:]
    k := keyOf(pkt, seg)
    c := conns[k]

    switch {
    case c == nil && flags&SYN != 0:                  // 新連線
        iss := rand.Uint32()                         // 初始序號要隨機，避免被猜中（防偽造注入）
        c = &tcb{state: SYN_RCVD, rcvNxt: seq + 1, sndNxt: iss + 1}
        conns[k] = c
        send(ifce, k, iss, c.rcvNxt, SYN|ACK, nil)   // SYN 佔一個序號

    case c == nil:
        return // 實務上要回 RST，這裡省略

    case c.state == SYN_RCVD && flags&ACK != 0 && ack == c.sndNxt:
        c.state = ESTABLISHED                         // 三次握手完成

    case c.state == ESTABLISHED && seq != c.rcvNxt:
        send(ifce, k, c.sndNxt, c.rcvNxt, ACK, nil)   // 亂序或重複：重送目前的 ACK（duplicate ACK）

    case c.state == ESTABLISHED && len(payload) > 0:
        c.rcvNxt += uint32(len(payload))
        send(ifce, k, c.sndNxt, c.rcvNxt, ACK|PSH, payload) // ACK 同時把資料回聲
        c.sndNxt += uint32(len(payload))

    case c.state == ESTABLISHED && flags&FIN != 0:
        c.rcvNxt++                                    // FIN 也佔一個序號
        send(ifce, k, c.sndNxt, c.rcvNxt, FIN|ACK, nil)
        c.sndNxt++
        c.state = LAST_ACK

    case c.state == LAST_ACK && flags&ACK != 0 && ack == c.sndNxt:
        delete(conns, k)
    }
}
```

測試：`nc 10.0.0.2 7`，打什麼字就回什麼字（7 是傳統的 echo port）。

### 5.4 TCP checksum 要加「偽標頭」

TCP checksum 的計算範圍除了 TCP header 和資料，還要在前面加一段 12 bytes 的 **pseudo-header**：來源 IP（4）、目的 IP（4）、一個 0、protocol=6、TCP 長度（2）。這是為了讓 TCP 也能驗證「這個封包確實是要送給我的」。漏掉這段是新手最常遇到的「tcpdump 看得到、對方卻不理我」。

```go
func tcpChecksum(src, dst [4]byte, seg []byte) uint16 {
    ph := make([]byte, 12+len(seg))
    copy(ph[0:4], src[:]); copy(ph[4:8], dst[:])
    ph[9] = 6
    binary.BigEndian.PutUint16(ph[10:12], uint16(len(seg)))
    copy(ph[12:], seg) // seg 裡的 checksum 欄位要先清 0
    return checksum(ph)
}
```

`send()` 要做的事：組 20 bytes IP header（來源/目的反過來、protocol=6、算 IP checksum）和 20 bytes TCP header（port 反過來、seq、ack、data offset=5、flags、window 例如 65535、算 TCP checksum），最後 `ifce.Write`。

### 5.5 序號會繞回：比大小不能直接用 `<`

序號是 32 bit，傳輸超過 4 GB 就會從 0 重新開始。判斷「a 在 b 之前」要用有號差值：

```go
func seqLT(a, b uint32) bool { return int32(a-b) < 0 }
```

Linux 核心的 `before()` / `after()` 巨集就是這樣寫的。

---

## 六、我們故意省略了什麼（也就是核心幫你做的事）

| 省略的功能 | 對應課程 | 少了它會怎樣 |
|---|---|---|
| 重傳計時器（RTO）、快速重傳 | 第 16 堂 | 掉一個封包，連線就卡住 |
| 滑動視窗、流量控制 | 第 16 堂 | 對方送太快會淹沒我們 |
| 壅塞控制（Reno/CUBIC/BBR） | 第 16 堂 | 會拖垮整條網路路徑 |
| 亂序重組緩衝區 | 第 15 堂 | 亂序封包只能丟掉等重傳 |
| MSS、window scaling、SACK 選項 | 第 16 堂 | 效能很差 |
| TIME_WAIT | 第 15 堂 | 舊連線的遲到封包可能混進新連線 |
| IP 分片重組 | 第 14 堂 | 大於 MTU 的封包收不到 |

寫完這 200 行，你會更體會核心網路 stack 為什麼有幾萬行：真正難的不是 happy path，而是**掉包、亂序、重複、延遲**這四種情況的所有組合。這也是第 113 堂說的 Deterministic Simulation Testing 最適合上場的地方。

---

## 七、和你的日常連起來

- **Docker / Kubernetes 網路**：第 110 堂的 veth pair 和 bridge 是核心裡的虛擬網卡，封包還是由核心 stack 處理；TUN 則把封包「交到使用者態」。gVisor（`runsc`）就是把容器的網路換成 Go 寫的 netstack，安全性換效能。
- **VPN**：WireGuard 的 Go 版本在 TUN 上 `read` IP 封包，加密後塞進 UDP 送出。你在 GCP 或 Azure 上架 WireGuard / Tailscale 連回地端的 DGX Spark，走的就是這條路。
- **C# / .NET**：.NET 沒有內建 TUN API，但可以用 P/Invoke 呼叫 `open` + `ioctl` 拿到 fd，再包成 `FileStream` 讀寫。封包解析可以用 `Span<byte>` 加 `BinaryPrimitives`，做到零配置。
- **除錯工具**：`tcpdump -i tun0 -n -vv` 會標出 checksum 錯誤。也可以把 pcap 存下來用 Wireshark 開，對照自己送的每個欄位。

---

## 八、動手路線建議（週末 2～3 小時）

1. 先只做 ICMP，讓 `ping 10.0.0.2` 通
2. 加 TCP 握手，讓 `nc -v 10.0.0.2 7` 顯示 connected
3. 加資料回聲和 FIN
4. 加分：用 `tc qdisc add dev tun0 root netem loss 10%` 製造掉包，觀察 stack 卡在哪裡，再補一個最簡單的重傳計時器

---

## 九、小測驗（答案將於下一堂開頭公布）

1. **除錯題**：你的程式用 TUN 建立 tun0，但忘了加 `IFF_NO_PI`。`ping 10.0.0.2` 完全沒有回應，而且你印出來的「IP 版本」看起來是 0。請說明原因，以及為什麼讀到的版本欄位會是 0。

2. **序號題**：你的 stack 回 SYN+ACK 時 `seq=1000`。對方接著送了 5 bytes 的資料，然後送 FIN。請寫出你依序回給對方的每個封包的 seq 和 ack 值（假設對方的 ISN 是 5000，而你用 ACK+資料回聲，最後回 FIN+ACK）。

3. **設計題**：Tailscale 在不能建立 TUN 裝置的環境（例如某些沒有 `NET_ADMIN` 權限的容器或 serverless 平台）會改用 gVisor netstack 的「userspace networking」模式。請說明 (a) 為什麼沒有 TUN 也能運作（提示：應用程式要怎麼把流量交給它？），(b) 跟 TUN 模式比起來，它在效能和透明度上各有什麼代價。

<details><summary>參考答案</summary>

1. **忘了加 `IFF_NO_PI`**：沒有這個旗標時，核心會在每個封包前面多塞 4 bytes 的 packet information（2 bytes flags，加上 2 bytes 協定種類，IPv4 是 `0x0800`）。所以 `buf[0]` 其實是 flags 的第一個 byte，通常是 `0x00`，`buf[0]>>4` 算出來的「版本」就是 0。程式以為這不是 IPv4 就丟掉了，ping 當然沒回應。就算你硬去解析，位移錯了 4 bytes，所有欄位都是錯的。寫回去時核心也期待前面有這 4 bytes。修法：建立時加上 `IFF_NO_PI`，或者讀的時候跳過前 4 bytes、寫的時候自己補上。
2. **序號**：對方 SYN 的 seq=5000。你回 SYN+ACK：**seq=1000, ack=5001**。對方回 ACK（seq=5001, ack=1001），接著送 5 bytes 資料（seq=5001）。你回 ACK+回聲 5 bytes：**seq=1001, ack=5006**。對方送 FIN（seq=5006）。你回 FIN+ACK：**seq=1006, ack=5007**（FIN 佔一個序號，你送出的 5 bytes 也讓自己的 seq 前進到 1006）。最後對方回 ACK：seq=5007, ack=1007。
3. **Tailscale userspace networking**：(a) 沒有 TUN 就沒有「虛擬網卡」能攔截 OS 的流量，所以改成讓應用程式**主動把流量交給它**：tailscaled 開一個 SOCKS5 或 HTTP proxy（例如 `localhost:1055`），應用程式透過 `ALL_PROXY` 之類的設定連過去。tailscaled 在自己的行程裡跑 gVisor netstack，自己組 TCP/IP 封包，再用 WireGuard 加密，透過**一般的 UDP socket** 送出（這不需要 `NET_ADMIN`）。進來的連線則由 netstack 接下，再用一般 socket 連到本機服務。(b) 代價：**效能**方面，多了 proxy 這一跳和幾次使用者態複製，TCP 由 Go 實作，沒有核心 stack 的多年優化和 GSO/GRO 之類的 offload，CPU 用量較高、吞吐量較低。**透明度**方面，應用程式必須支援並設定 proxy，不支援的程式就連不到；ICMP（ping）和部分 UDP 用不了；系統路由表、`ip`、`tcpdump` 都看不到 tailnet；本機服務看到的來源位址是 localhost，而不是真正的 tailnet IP。

</details>
