# 第 104 堂：Linux 行程間通訊（IPC）與零拷貝網路（Pipe、Unix Domain Socket、Shared Memory、sendfile/splice）

> **整體架構定位**：這堂課站在 **行程隔離與虛擬記憶體（第 1、4、5 堂）**、**系統呼叫與核心態切換（第 3 堂）**、**同步原語與記憶體模型（第 8、10、11 堂）** 以及 **TCP/IP 網路棧與 Socket I/O（第 7、13～15、20 堂）** 的交匯處，回答一個高性能系統的關鍵問題：**「作業系統為了安全把每個行程關進獨立的虛擬位址空間，但現實中服務之間、硬碟與網卡之間每秒都要搬運數 GB 資料——要怎麼在『不拆掉安全圍牆』的前提下，少走冤枉路、少讓 CPU 幫我們複製位元組？」**

---

## 一、先想清楚痛點：為什麼行程間交換資料這麼貴？

在第 1 堂與第 4 堂我們看過：Linux 會給每個行程一張獨立的頁表，行程 A 的指標 `0x7fff1234` 和行程 B 的 `0x7fff1234` 指向完全不同的實體記憶體。這讓某個程式崩潰或被入侵時，不會順手讀寫別人的資料。

但代價是：**如果行程 A 想把 100 MB 的資料交給行程 B，或是把磁碟上一支 100 MB 的檔案透過網路送出去，不能直接傳一個指標過去。** 你必須從下面兩條路選一條：

1. **讓核心當郵差（Pipe、Unix Domain Socket 等）**：行程 A 把資料拷貝進核心空間 → 核心再拷貝到行程 B。安全、有邊界與背壓，但有系統呼叫與 CPU 拷貝成本。
2. **請核心開一扇共同的窗（Shared Memory、`mmap`）**：把同一組實體 Page Frame 同時掛進兩個行程的頁表，讓資料不經過核心拷貝直接共享。極快，但同步、邊界、崩潰清理全得自己負責。

至於「從磁碟送到網卡」這種經典情境，則是另一種浪費：**資料根本不需要被應用程式「看過或改過」，卻被迫從核心 → 使用者空間 → 再回核心，白白讓 CPU 搬了兩次、還多切換了好幾次上下文。** 這就是「零拷貝（Zero-Copy）」要消滅的稅。

---

## 二、三大核心 IPC 通道：Pipe、Unix Domain Socket、Shared Memory

先用一張圖看懂三種方式在「資料路徑」上的本質差異：

~~~mermaid
flowchart LR
  subgraph PipeUDS["1. Pipe / 2. Unix Domain Socket（核心當郵差）"]
    direction LR
    A1["行程 A<br/>使用者空間"] -->|"syscall 拷貝<br/>(copy_from_user)"| K1["核心緩衝區<br/>(Pipe 環狀緩衝 / Socket Buffer)"]
    K1 -->|"syscall 拷貝<br/>(copy_to_user)"| B1["行程 B<br/>使用者空間"]
  end

  subgraph SHM["3. Shared Memory（共享實體頁）"]
    direction LR
    A2["行程 A<br/>虛擬位址 VA1"] --- P["同一組實體 Page Frame<br/>(/dev/shm 或 memfd)"]
    P --- B2["行程 B<br/>虛擬位址 VA2"]
  end
~~~

### 1. Pipe / FIFO（管線）
- **匿名管線（`pipe()`）**：你每天打的 `ls | grep foo`，背後就是 Shell 呼叫 `pipe()` 建立一組 `(read_fd, write_fd)`，再透過 `fork()` 繼承給子行程，把左邊的 `stdout` 接到右邊的 `stdin`。
- **具名管線（FIFO / `mkfifo`）**：在檔案系統上有一個特殊節點，讓**沒有親緣關係**的兩個行程也能開啟同一個管線。
- **底層機制**：核心裡一塊環狀緩衝區（Linux 預設大小為 **64 KiB**，可用 `fcntl(..., F_SETPIPE_SZ, ...)` 調整）。
  - **單向位元組流**：要雙向通訊就得開兩條 Pipe。
  - **內建背壓（Backpressure）**：寫滿了，寫端就阻塞（或回 `EAGAIN`）；讀空了，讀端就阻塞。如果所有讀端都關了，寫端會收到 **`SIGPIPE` / `EPIPE`**。
  - **原子寫入上限（`PIPE_BUF`）**：Linux 上 `PIPE_BUF` 為 **4096 bytes**。單次寫入 ≤ 4096 bytes 時核心保證不會跟其他寫入者交錯；超過就可能被切碎交錯。
- **適用場景**：CLI 工具串接、父子行程輸出擷取（Go `exec.Command` 的 `StdoutPipe`）、簡單單向串流。

### 2. Unix Domain Socket（UDS，`AF_UNIX`）
如果你只記一條同機 IPC 的「預設首選」，就是 **UDS**。

- **本質**：Socket API 完全一樣，但地址不是 `IP:Port`，而是檔案系統路徑（如 `/var/run/docker.sock`、`/run/postgresql/.s.PGSQL.5432`），或 Linux 特有的 **Abstract Namespace**（路徑第一個位元組為 `\0`，不落地檔案系統、行程結束自動消失）。
- **為什麼比 `127.0.0.1` Loopback TCP 快？**
  - Loopback TCP 雖然不出網卡，但封包仍會走過完整的 TCP/IP 協議棧：TCP/IP 標頭封裝、狀態機、序號、擁塞控制、Port 配額與 `TIME_WAIT` 管理。
  - **UDS 直接在核心內把資料從傳送端的 socket buffer 搬到接收端的 socket buffer**，完全跳過 IP 路由與 TCP 協議棧，延遲更低、吞吐更高、也不佔用 ephemeral port。
- **三種通訊模式**：`SOCK_STREAM`（雙向位元組流，像 TCP）、`SOCK_DGRAM`（保留訊息邊界，同機內不丟包不亂序）、`SOCK_SEQPACKET`（連線導向＋保留訊息邊界）。
- **兩大殺手級超能力**（TCP 做不到）：
  1. **權限控管直接走檔案系統 ACL**：用 `chmod`/`chown` 就能決定哪個使用者或群組能連進來，不必像 `localhost` 一樣誰都能打得到。
  2. **跨行程傳遞 File Descriptor（`SCM_RIGHTS`）**：透過 `sendmsg()`/`recvmsg()` 的輔助資料，行程 A 可以把一個**已經開啟的 TCP Socket 或檔案 fd** 直接「交棒」給行程 B（實際上是核心幫 B 的 fd 表新增一格指向同一個 open file description）。這正是 **systemd socket activation**、**Nginx/HAProxy 零停機熱升級** 與沙盒代理的核心原理。還能用 `SO_PEERCRED` 直接向核心查證「對面那個行程的真實 PID、UID、GID」，不怕偽造。

### 3. Shared Memory（共享記憶體）
- **建立方式**：
  - **POSIX Shared Memory（`shm_open` + `ftruncate` + `mmap`）**：在 Linux 上對應 `/dev/shm`（一個 `tmpfs` 記憶體檔案系統）。
  - **`memfd_create()`**：建立一個不出現在檔案系統路徑裡的匿名記憶體檔案，透過 UDS 的 `SCM_RIGHTS` 傳給對方再 `mmap`，還能用 `F_ADD_SEALS` 鎖死防止被惡意截斷或改寫（Chrome、Wayland、音訊框架愛用）。
- **為什麼最快？**：寫入端直接 `memcpy` 或改指標，讀取端**立刻在自己位址空間看到**，過程中**零次系統呼叫、零次核心拷貝**。
- **但代價全部轉嫁給你**：
  1. **沒有內建同步**：兩個行程同時寫同一塊區域就會 Data Race，必須自己配跨行程的 `pthread_mutex`（設 `PTHREAD_PROCESS_SHARED`）、Semaphore、或 Lock-free SPSC/MPSC Ring Buffer ＋ Atomic / Memory Barrier（第 8、11 堂）。
  2. **小心 False Sharing**：生產者的 `head` 和消費者的 `tail` 若擠在同一個 64-byte Cache Line 上，多核會瘋狂讓彼此快取失效（第 10 堂），效能直接崩盤——實務上會做 cache-line padding。
  3. **崩潰清理與安全**：行程掛了不會自動解鎖 mutex（需要 robust mutex），`/dev/shm` 裡的檔案也不會自己消失（容易悄悄吃光記憶體）。

### 補充：其他常見輕量機制
- **`eventfd`**：核心裡一個 64-bit 計數器，只用來傳遞「有事發生了！」的通知（搭配 `epoll` 與 Shared Memory / `io_uring` 幾乎是標配）。
- **Signal（訊號）**：非同步打斷通知（`SIGTERM`、`SIGUSR1`），不能可靠地傳送大量資料。
- **POSIX Message Queue（`mq_open`）**：有訊息邊界與優先權，但在現代後端裡多半被 UDS 或 Shared Memory Ring Buffer 取代。

### 三大 IPC 總整理表

| 維度 | Pipe / FIFO | Unix Domain Socket | Shared Memory |
| --- | --- | --- | --- |
| 雙向通訊 | 單向（雙向需兩條） | **雙向** | **雙向**（需自行規劃） |
| 訊息邊界 | 無（位元組流） | 可選（Stream / Dgram / Seqpacket） | 無（需自行設計協定/Ring Buffer） |
| 內建同步與背壓 | 有（滿了阻塞、空了阻塞） | 有（socket buffer） | **無**（需配 mutex/futex/atomic） |
| 核心資料拷貝 | 2 次（使用者↔核心↔使用者） | 2 次（跳過 TCP/IP 棧） | **0 次**（同實體頁） |
| 跨行程傳 FD | 不行 | **可以（`SCM_RIGHTS`）** | 需搭配 UDS 傳 `memfd` |
| 權限控管 | 繼承 / FIFO 檔案權限 | 檔案系統權限 + `SO_PEERCRED` | 檔案權限 + `memfd` seals |
| 典型場景 | Shell 管線、子行程 stdio | Nginx↔App、Docker daemon、本機 DB、側邊代理 | 資料庫緩衝區、瀏覽器渲染管線、AI/影音大張量 |

---

## 三、零拷貝網路（Zero-Copy Networking）：消滅沒必要的搬運

現在把鏡頭轉向後端最常見的任務：**「把磁碟上一個靜態檔（圖片、影片、PDF、JS bundle）透過 TCP Socket 送給客戶端。」**

### 1. 傳統做法：`read()` + `write()` 的「四次拷貝、四次切換」
```c
read(file_fd, user_buf, len);
write(sock_fd, user_buf, len);
```
看似只有兩行，底層卻發生了 **4 次上下文切換** 與 **4 次資料拷貝**（其中 2 次是 CPU 親自搬，2 次是 DMA 搬）：

~~~mermaid
sequenceDiagram
  autonumber
  participant U as 使用者空間 (App)
  participant K as 核心空間 (Kernel)
  participant H as 硬體 (Disk / NIC)

  Note over U,H: 傳統 read() + write()：4 次 Context Switch、4 次拷貝（2 DMA + 2 CPU）
  U->>K: (1) read() 進入核心態
  H-->>K: [DMA 拷貝 #1] 磁碟 → Page Cache
  K-->>U: [CPU 拷貝 #1] Page Cache → User Buffer
  K->>U: (2) read() 返回使用者態
  U->>K: (3) write() 進入核心態
  U-->>K: [CPU 拷貝 #2] User Buffer → Socket Buffer
  K-->>H: [DMA 拷貝 #2] Socket Buffer → 網卡 (NIC)
  K->>U: (4) write() 返回使用者態
~~~

問題一眼就看出來了：`User Buffer` 根本只是過水站！我們沒改半個位元組，卻讓 CPU 耗費大量週期搬了兩次，還順手把 L1/L2/L3 Cache 沖洗掉。

### 2. `mmap()` + `write()`：省掉一次 CPU 拷貝，但代價不小
把檔案直接 `mmap` 進虛擬位址空間，再直接呼叫 `write(sock_fd, mapped_ptr, len)`：
- **省掉了什麼**：少掉 User Buffer 那份記憶體，**CPU 拷貝從 2 次變 1 次**（Page Cache → Socket Buffer），總共 **3 次拷貝（2 DMA + 1 CPU）**。
- **沒省掉什麼**：還是 **4 次上下文切換**。
- **新風險**：每次讀新頁可能觸發 **Page Fault**（多出一次進核心的成本）；如果另一個行程在途中把檔案截斷（truncate），你存取對應區域會直接吃到 **`SIGBUS` 崩潰**！所以純送檔通常不優先用 `mmap + write`。

### 3. `sendfile()` ＋ 硬體 Scatter-Gather DMA：真正的零 CPU 拷貝
Linux 提供 `sendfile(out_fd, in_fd, offset, count)`，一次系統呼叫就搞定整件事：
- **上下文切換直接砍半：只剩 2 次**（進一次核心、回一次使用者態）。
- **沒有硬體 SG-DMA 時**：核心內部仍需把 Page Cache 拷貝到 Socket Buffer（**1 次 CPU 拷貝 + 2 次 DMA**）。
- **搭配網卡硬體 Scatter-Gather DMA（`NETIF_F_SG`，現代伺服器與雲端虛擬網卡標配）**：
  - Socket Buffer 裡**不再複製資料內容**，只放一筆極小的描述符（指向 Page Cache 哪一頁、`offset`、`length`）。
  - 網卡 DMA 引擎直接依照這份清單，**從 Page Cache 把資料「聚集（gather）」送到網卡送出**！
  - 結果：**2 次上下文切換、2 次 DMA 拷貝、0 次 CPU 拷貝！**

~~~mermaid
flowchart LR
  subgraph SG["sendfile() + Scatter-Gather DMA（2 次切換、0 次 CPU 拷貝）"]
    direction LR
    Disk["磁碟"] -->|"DMA #1"| PC["核心 Page Cache"]
    PC -.->|"只傳描述符<br/>(頁指標 + offset + len)"| SB["Socket Buffer"]
    PC -->|"DMA #2 (Gather)<br/>直達網卡"| NIC["網卡 (NIC)"]
  end
~~~

### 4. `splice()`、`tee()` 與 `vmsplice()`：兩個 Socket 之間也能零拷貝
`sendfile()` 有個經典限制：早期 `in_fd` 必須是支援 mmap/page cache 的一般檔案，**不能拿來直接「Socket → Socket」轉發**（例如寫反向代理、TCP Load Balancer、容器 Port Forwarder）。

Linux 2.6.17 引入了 **`splice()`**：
- 條件：**來源與目的兩個 fd 裡面，至少有一個必須是 Pipe**。
- 做法：建立一條核心 Pipe 當「中轉橋」，執行兩次 `splice`（`src_sock → pipe_w`，`pipe_r → dst_sock`）。資料完全不經過使用者空間，核心只是在 Pipe Buffer 之間**移動實體頁的參考計數**。
- **兄弟系統呼叫**：
  - **`tee()`**：Pipe → Pipe 的零拷貝「複製一份參考」（不消耗來源），適合一對多分發。
  - **`vmsplice()`**：把使用者空間的記憶體頁直接掛進 Pipe。

### 5. 進階戰場：`MSG_ZEROCOPY` 與 **kTLS（解決 HTTPS 痛點）**
- **為什麼開了 HTTPS，`sendfile()` 常常就廢掉了？**
  - 傳統 TLS（OpenSSL、Go `crypto/tls`）在使用者空間加解密。你就算想送一個靜態檔，也得先把檔案讀回使用者態加密，再 `write()` 進核心送給網卡——零拷貝瞬間破功！
  - **解法：kTLS（Kernel TLS，Linux 4.13+）**。TLS **握手**依然在使用者空間完成，握手後把對稱金鑰（如 AES-GCM）透過 `setsockopt(..., SOL_TLS, ...)` 交給核心。之後應用程式直接對 TLS socket 呼叫 `sendfile()`，核心就能一路「讀 Page Cache → 核心內加密（甚至卸載給網卡硬體）→ 送出」，讓 HTTPS 靜態檔與影音串流重新拿回零拷貝效能。
- **`MSG_ZEROCOPY`（Linux 4.14+）**：
  - 當你的資料本來就是**記憶體裡動態產生的大緩衝區**（不是磁碟檔案，所以沒法用 `sendfile`），可以在 `send()` 加上 `MSG_ZEROCOPY`，讓核心直接鎖定（pin）使用者頁給網卡 DMA 送出。
  - **大坑警告**：(1) 必須等到核心透過 `MSG_ERRQUEUE` 通知「發送完畢」後才能修改或釋放那塊 buffer，否則對方會收到亂碼；(2) pin page 與回收通知有固定成本，Linux 官方文件指出通常在較大緩衝區（例如 ~10 KB 以上）才划算，小封包開了反而變慢！

### 零拷貝方案一覽表

| 技術 | 上下文切換 | CPU 拷貝 | DMA 拷貝 | 適用來源 → 目的 | 最大限制 / 注意 |
| --- | --- | --- | --- | --- | --- |
| `read() + write()` | 4 | 2 | 2 | 任意 → 任意 | 基準線；最吃 CPU 與快取 |
| `mmap() + write()` | 4 | 1 | 2 | 檔案 → Socket/檔案 | Page fault、`SIGBUS` 截斷風險 |
| `sendfile()`（無 SG） | 2 | 1 | 2 | 檔案 → Socket* | 仍需核心內拷貝 |
| `sendfile()`（有 SG-DMA） | **2** | **0** | 2 | 檔案 → Socket | 不能在使用者空間改內容（需 kTLS 才能配 HTTPS） |
| `splice()` | 2～4（視迴圈） | **0** | 視端點 | 至少一端是 Pipe（如 Sock→Pipe→Sock） | 適合代理轉發，仍不能在途中改內容 |
| `MSG_ZEROCOPY` | 2（加回收檢查） | **0** | 1 | 使用者記憶體 → Socket | 大封包才划算；要等 `MSG_ERRQUEUE` 通知 |

*(註：Linux 2.6.33 後 `sendfile()` 底層改用 `splice()` 實作，`out_fd` 也不再限定只能是 socket。)*

---

## 四、C# / Go / Docker / 雲端實務對照

### 1. Go：`io.Copy` 的隱藏快車道（與最常踩的退化陷阱）
Go 標準庫把 `sendfile` 和 `splice` 包裝得非常優雅，你寫一行 `io.Copy(dst, src)`，背後其實會自動檢查介面：
- `*os.File` → `*net.TCPConn`：會走 `TCPConn.ReadFrom` → 呼叫 Linux **`sendfile()`**。
- `*net.TCPConn` → `*net.TCPConn`（反向代理）：會走 **`splice()`**，把資料留在核心內轉發。

```go
// 1. 連本機 Unix Domain Socket（例如 Docker Engine API）
conn, err := net.Dial("unix", "/var/run/docker.sock")

// 2. 反向代理使用 io.Copy —— 直接觸發 splice() 零拷貝
io.Copy(backendConn, clientConn)

// ⚠️ 常見陷阱：為了加監控或限速，把 conn 包一層 struct
type countingWriter struct{ w io.Writer; n int64 }
func (c *countingWriter) Write(p []byte) (int, error) {
    n, err := c.w.Write(p)
    c.n += int64(n)
    return n, err
}
// 傳入 countingWriter 後，它沒實作 io.ReaderFrom / io.WriterTo，
// io.Copy 會「悄悄退回」使用者空間 32 KiB buffer 的 read/write 迴圈！
```
**排查口訣**：只要你在 Go 的代理或靜態檔下載路徑加了 wrapper / middleware，記得用 `strace -e sendfile,splice,read,write` 驗證零拷貝有沒有默默失效。

### 2. C#（.NET 8）：Kestrel、UDS、`SendFileAsync` 與 `MemoryMappedFile`
- **零拷貝送檔**：`Socket.SendFileAsync` 與 ASP.NET Core 的 `HttpResponse.SendFileAsync` 在 Linux 未開 TLS（或底層條件允許）時會交由作業系統的 `sendfile` 加速；一旦前面疊了即時壓縮（Response Compression Middleware）或使用者空間 TLS，就會退回一般串流。
- **Kestrel 監聽 UDS**：同機掛 Nginx / Envoy sidecar 時，可直接監聽 Unix Socket，省掉 loopback TCP 開銷：
```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenUnixSocket("/run/myapp/kestrel.sock");
});
```
- **跨行程共享記憶體**：.NET 提供 `MemoryMappedFile`。但要注意平台差異——Windows 的具名 Shared Memory 不落地，而 Linux 上想做跨行程共享，最穩的做法是對 `/dev/shm/my_ring` 用 `MemoryMappedFile.CreateFromFile(...)`。
- **`System.IO.Pipelines`**：主要消除的是**使用者空間**的重複陣列配置與拷貝（搭配 `Span<T>` / `Memory<T>`），仍屬使用者態緩衝管理；和核心的 `sendfile` / `splice` 是不同層次的優化，常配合使用。

### 3. Docker 與 Kubernetes：兩個經典生產事故
1. **`/dev/shm` 預設只有 64 MB！**
   - Docker 容器的 `/dev/shm` 預設大小只有 **64 MB**，Kubernetes 的 Pod 預設也一樣。
   - 一旦你跑 **PostgreSQL（Parallel Query / DSM）**、**Chromium / Playwright**、或是 **PyTorch DataLoader（`num_workers > 0`）**，它們全部會拿 Shared Memory 傳大型資料，很快就會噴出 `No space left on device` 或神秘的 `Bus error (SIGBUS)`！
   - **解法**：Docker 加 `--shm-size=1g`（或 `2g`）；Kubernetes 掛一個 `emptyDir` 並設 `medium: Memory`、`sizeLimit: 1Gi` 到 `/dev/shm`。
   - 另外，如果用 `--ipc=host` 讓容器共享宿主機 IPC namespace，雖然快，但會破壞隔離（別隨便開在多租戶環境）。
2. **掛載 `/var/run/docker.sock` 的安全含義**
   - `docker.sock` 只是個 UDS 檔案，但掛進容器後，容器內程式能直接對 Docker Daemon 發 API 叫它開一個 `--privileged -v /:/host` 的新容器——**權限實質上等同於宿主機 root**。這也是為什麼很多 CI/CD 改用 Rootless Docker / Podman 或受限代理。
3. **Sidecar 架構（Nginx / Envoy）**
   - 同一個 Pod 內的兩個容器共享 network namespace，走 `127.0.0.1` 很方便，但高 QPS、低延遲服務（如 gRPC 微服務網格）常改用掛載共享 Volume 裡的 **UDS**，省掉 loopback TCP 棧與 ephemeral port 壓力。

### 4. 什麼時候「不該」盲目追求零拷貝？
- **檔案很小（例如幾 KB 的 JSON/CSS）**：`sendfile` 或 `MSG_ZEROCOPY` 的系統呼叫／描述符／通知成本可能比 CPU 直接拷貝幾 KB 進 L1 Cache 還高。
- **需要即時轉換內容**：Gzip/Brotli 即時壓縮、圖片縮放/浮水印、CSV 欄位遮罩、JSON 序列化——資料本來就要進 CPU 改寫，就別硬套 `sendfile`。
- **跑 HTTPS 卻沒開 kTLS**：使用者空間加密會把零拷貝直接歸零；實務上高流量靜態資源多半交給 CDN 或有支援 kTLS 的邊緣代理（如 Nginx）。

---

## 五、本堂重點總結

1. **安全隔離的代價是無法直傳指標**：同機 IPC 只有兩條路——核心當郵差（Pipe、UDS）或共享實體頁（Shared Memory）。
2. **同機通訊首選 Unix Domain Socket（`AF_UNIX`）**：跳過 TCP/IP 協議棧、支援檔案權限控制與 `SO_PEERCRED`，還能用 `SCM_RIGHTS` 跨行程交接 File Descriptor。
3. **Shared Memory 最快但最危險**：零核心拷貝，但同步（mutex/atomic）、cache line padding、與崩潰清理全要自己扛；容器內務必檢查 `/dev/shm` 預設 64 MB 限制。
4. **零拷貝的目標是砍掉多餘的 Context Switch 與 CPU 拷貝**：
   - `read+write`：4 切換、2 CPU 拷貝 + 2 DMA
   - `mmap+write`：4 切換、1 CPU 拷貝 + 2 DMA（有 page fault 與 `SIGBUS` 風險）
   - `sendfile + SG-DMA`：**2 切換、0 CPU 拷貝 + 2 DMA**
   - `splice`：把零拷貝擴展到「至少一端是 Pipe」（Socket → Pipe → Socket 代理）
   - **kTLS**：把加密搬進核心，讓 HTTPS 也能搭配 `sendfile` 享受零拷貝。
5. **實務一定要驗證有沒有退化**：Go 包裝了 `Writer` 沒保留 `ReaderFrom`/`WriterTo`、C# 疊了壓縮或使用者態 TLS，都會默默退回普通 `read/write`。

---

## 六、小測驗（共 3 題，答案將於第 105 堂開頭公布）

1. **零拷貝帳本與 HTTPS 退化**：
   - (a) 請列出 **傳統 `read() + write()`**、**`mmap() + write()`** 與 **`sendfile()`（含硬體 Scatter-Gather DMA）** 這三種做法，各自的「上下文切換次數」、「CPU 拷貝次數」與「DMA 拷貝次數」，並簡述 Scatter-Gather DMA 是怎麼把最後一次 CPU 拷貝也省掉的？
   - (b) 你把一個高流量的影片靜態檔伺服器從 HTTP 升級成 HTTPS（使用預設的 OpenSSL / Go `crypto/tls`）後，發現 CPU 使用率明顯飆升、吞吐量掉了一截。為什麼 `sendfile()` 在這裡失效了？Linux 上哪一項技術可以讓 HTTPS 重新搭配 `sendfile()` 做到零拷貝，它的分工方式是什麼？

2. **IPC 選型與 Docker `/dev/shm` 事故排查**：
   - (a) 以下兩個場景你各會選 **Pipe**、**Unix Domain Socket** 還是 **Shared Memory**？請寫出理由與要注意的坑：
     1. 同台機器上的 Nginx 反向代理把 HTTP 請求轉給本機 Go API。
     2. 同台機器上的推論引擎與前處理程序，每秒交換數十 GB 的未壓縮影像幀。
   - (b) 你把一個跑 Playwright（Chromium）或 PyTorch DataLoader 的服務包進 Docker 上雲，本機測試好好的，上容器後卻一直爆 `No space left on device` 或 `Bus error`，但 `df -h` 看根目錄明明還剩 80% 空間。請問最可能踩到哪個預設限制？在 Docker 與 Kubernetes 裡要怎麼修？

3. **Go 零拷貝陷阱、`splice()` 與 `SCM_RIGHTS`**：
   - (a) 你用 Go 寫了一個 TCP 轉發代理，原本直接 `io.Copy(dst, src)` 效能極好、CPU 很低；後來你在 `dst` 外面加了一層只實作 `Write()` 的自訂統計 struct，CPU 卻突然暴增。請說明底層發生了什麼事？可以用什麼 Linux 指令驗證？
   - (b) 為什麼 **`splice()`** 能拿來做「Socket → Socket」零拷貝轉發，而早期 `sendfile()` 不行？另外請簡述 Unix Domain Socket 的 **`SCM_RIGHTS`** 是怎麼做到「把一個已經連上的 TCP 連線交給另一個行程」，以及它最經典的系統用途是什麼？

<details><summary>參考答案</summary>

1. **零拷貝帳本與 HTTPS 退化**：
   - **(a)**
     | 做法 | 上下文切換 | CPU 拷貝 | DMA 拷貝 |
     | --- | --- | --- | --- |
     | `read() + write()` | **4** | **2** | **2** |
     | `mmap() + write()` | **4** | **1** | **2** |
     | `sendfile()` + SG-DMA | **2** | **0** | **2** |
     - **Scatter-Gather DMA 的關鍵**：Socket Buffer 不再複製檔案內容，只放入一份描述符清單（指向 Page Cache 中的實體頁位址、`offset` 與 `length`）。網卡的 DMA 引擎直接照清單從 Page Cache「聚集」資料送出，省掉核心內 Page Cache → Socket Buffer 的 CPU 拷貝。
   - **(b)** 傳統 TLS（OpenSSL / Go `crypto/tls`）在**使用者空間**加解密，伺服器無法把明文檔案直接用 `sendfile()` 丟給網卡，必須先把資料讀回使用者空間加密再 `write()` 回核心，零拷貝因此退化。解法是 **kTLS（Kernel TLS）**：TLS **握手**仍在使用者空間完成，握手後透過 `setsockopt(..., SOL_TLS, ...)` 把對稱金鑰交給核心，之後就能對 TLS Socket 呼叫 `sendfile()`，由核心完成加密（甚至卸載給網卡硬體）並直接送出。

2. **IPC 選型與 Docker `/dev/shm` 事故排查**：
   - **(a)**
     1. **Nginx → Go API**：選 **Unix Domain Socket（`AF_UNIX`）**。跳過完整 TCP/IP 協議棧、沒有 port 耗盡與 `TIME_WAIT` 問題，支援雙向串流與檔案系統權限控管（ACL），延遲比 `127.0.0.1` 低。注意要管理好 socket 檔案權限與重啟清理。
     2. **影像幀每秒數十 GB**：選 **Shared Memory**（`shm_open + mmap` 或 `memfd_create + mmap`）。零核心拷貝，避免大流量反覆 `copy_from_user`/`copy_to_user`。注意坑：必須自行實作同步（如 ring buffer + atomic / memory barrier 或 robust mutex）、避免指標/計數器的 false sharing，並處理行程崩潰後的記憶體回收。
   - **(b)** 最可能撞到 Docker / Kubernetes 容器裡 **`/dev/shm` 預設只有 64 MB** 的限制（Chromium、PyTorch DataLoader、PostgreSQL parallel query 都會把共享記憶體放在這，因此根目錄空間還很多卻爆 `No space left on device` 或 `Bus error`）。修法：Docker 啟動加上 `--shm-size=1g`（依需求調整，例如 `2g`）；Kubernetes 在 Pod 定義掛載一個 `emptyDir`（`medium: Memory`、設定 `sizeLimit`）到 `/dev/shm`。

3. **Go 零拷貝陷阱、`splice()` 與 `SCM_RIGHTS`**：
   - **(a)** Go 的 `io.Copy` 原本會偵測 `*net.TCPConn` 是否實作 `io.ReaderFrom` / `io.WriterTo`，成立就走核心的 `splice()`（或檔案到 socket 的 `sendfile()`）。自訂的統計 struct 只實作了 `Write()`，把 `io.ReaderFrom`/`io.WriterTo` 介面「遮蔽」掉了，導致 `io.Copy` **悄悄退回**使用者空間 32 KiB 緩衝區的 `read()`/`write()` 迴圈，大幅增加上下文切換與 CPU 拷貝。可用 **`strace -e sendfile,splice,read,write`** 驗證（會看到從 `splice` 退變成大量 `read/write`）。
   - **(b)** `splice()` 設計上允許「至少一端是 Pipe」的任意 fd 之間在核心內搬運頁參考，因此可以用一條核心 Pipe 當橋梁，串接 `src_sock → pipe_w` 與 `pipe_r → dst_sock` 完成零拷貝轉發；而早期 `sendfile()` 要求來源 `in_fd` 必須是支援 mmap/page cache 的檔案（不能是 socket）。**`SCM_RIGHTS`** 是 UDS `sendmsg()`/`recvmsg()` 的輔助資料機制：核心收到後會直接在接收端行程的 fd 表裡新增一格，指向與發送端同一個底層 **open file description**（並非複製連線資料，而是交接控制權）。經典用途包含 **systemd socket activation**、**Nginx/HAProxy 零停機熱升級**、以及沙盒行程拿受限 fd。

</details>
