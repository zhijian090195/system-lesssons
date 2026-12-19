# 第 86 堂：現代儲存硬體與 I/O 實戰（NVMe、FTL、Direct I/O、io_uring）

> **整體架構定位**：這堂課把先前學過的**作業系統儲存堆疊（第 6 堂檔案系統與 Page Cache、第 7 堂 I/O 模型）**與**資料庫儲存引擎（第 23～27 堂 Heap File、WAL、Buffer Pool）**一路往下打通到**現代 SSD 硬體與高吞吐非同步 I/O 介面**，解釋為什麼「把 NVMe SSD 當成比較快的傳統硬碟來寫程式」會踩出延遲抖動、寫入放大與效能瓶頸。

---

## 1. 為什麼「把 SSD 當成很快的硬碟」會踩大坑？

過去幾十年，作業系統與資料庫的儲存假設都建立在 **HDD（傳統機械硬碟）** 之上：讀寫磁頭要移動（Seek）並等碟片旋轉，所以「循序讀寫遠快於隨機讀寫」，且磁區可以直接原地覆寫（In-place update）。

但現代伺服器幾乎全面換成了 **NAND Flash SSD**。它沒有機械馬達，隨機讀取極快，但底層物理特性卻帶來三個跟 HDD 完全相反的硬限制：

1. **讀寫以 Page（頁）為單位，抹除以 Block（區塊）為單位**：
   - 一個 Page 通常是 **4 KB ～ 16 KB**。
   - 一個 Block 由幾百個 Page 組成，大小常達 **數 MB**。
   - 你可以只寫入單一 Page，但**無法單獨覆寫一個已經寫過的 Page**——想重寫，必須先將它所屬的**整個 Block 一起抹除（Erase）**。
2. **不能原地覆寫（Out-of-place Update）**：
   - 因為不能原地改寫單一 Page，任何更新都必須寫到另一個「已經抹除過的空白 Page」，再把舊 Page 標記成無效（Invalid）。
3. **抹除次數有限（P/E Cycle 壽命限制）**：
   - 每個 Flash Cell 的氧化層在反覆高壓抹寫後會劣化（SLC > MLC > TLC > QLC），如果某個區塊一直被重複寫入，它會比其他區塊早好幾年報銷。

作業系統原本預期磁碟是「給一個區塊編號（LBA）就能任意讀寫」的塊裝置（Block Device）。為了不讓全球的檔案系統與資料庫全部重寫，SSD 廠商在硬碟裡面塞了一顆多核 ARM 處理器、獨立 DRAM 快取與一套迷你作業系統——這就是 **FTL**。

---

## 2. FTL（Flash Translation Layer）：SSD 裡隱藏的迷你作業系統

FTL 是跑在 SSD 控制器裡的韌體層，負責把 OS 看到的**邏輯區塊位址（LBA）**翻譯成 NAND Flash 裡真正的**實體頁位址（PBA）**。它的運作邏輯非常像我們在第 25 堂學過的 **LSM-Tree / Log-Structured 儲存**，主要做三件事：

1. **動態位址映射（LBA → PBA）**：
   - 當 OS 要求「覆寫 LBA 100」時，FTL 不會真的去動舊的實體頁，而是把新資料寫進下一個空白的 Page（例如 PBA 502），把映射表更新為 `100 -> 502`，並將原本的舊頁標記為 `Invalid`。
   - 這張映射表通常常駐在 SSD 自帶的 DRAM 裡（無 DRAM 的廉價 SSD 隨機寫入會慢非常多）。
2. **垃圾回收（Garbage Collection, GC）與寫入放大（Write Amplification, WAF）**：
   - 隨著覆寫越來越多，磁碟裡會充滿「部分有效、部分無效」的 Block。當空白 Block 不夠用時，FTL 必須挑出一個舊 Block，把裡面僅存的 **Valid Pages 讀出來搬到新 Block**，才能把整個舊 Block Erase 回收。
   - 這會導致「應用程式只寫了 1 GB，SSD 底層 NAND 實際寫了 3 GB」，這就是 **寫入放大（WAF = 實際 NAND 寫入量 / 主機寫入量）**。
   - **實務踩坑**：當 SSD 使用率超過 **80%～90%** 時，可用空白 Block 變少，GC 頻率與搬運成本呈指數上升，**P99 尾端延遲（Tail Latency）會突然飆高好幾倍**！企業級 SSD 通常會保留 7%～28% 的 **Over-Provisioning（預留空間）** 專門給 GC 緩衝。
3. **耗損均衡（Wear Leveling）與 `TRIM` / `DISCARD`**：
   - FTL 會平均分配寫入到不同 Block，避免熱資料把單一區塊寫壞。
   - 當你在 Linux 刪除一個 100 GB 的檔案時，檔案系統只改了 inode 與 bitmap，**SSD 根本不知道那些 LBA 已經沒用了**！FTL 還是會在 GC 時傻傻地把那 100 GB 當成 Valid Page 搬來搬去。
   - 透過定期執行 `fstrim`（或掛載 `discard=async`），OS 會發送 `TRIM`（NVMe 稱為 `Dataset Management / Deallocate`）指令通知 FTL：「這些 LBA 已經無效，下次 GC 直接丟掉不用搬。」

~~~mermaid
flowchart LR
    OS["作業系統發起寫入: LBA 100"] --> FTL["FTL 映射表 (SSD DRAM)"]
    FTL -->|"舊頁標記 Invalid"| OldP["Block A: PBA 12 (Invalid)"]
    FTL -->|"Append 到空白頁"| NewP["Block B: PBA 502 (Valid)"]
    OldP -->|"空白 Block 不足觸發 GC"| GC["GC 搬移剩餘 Valid Pages 並抹除整個 Block A"]
~~~

---

## 3. 從 SATA/AHCI 到 NVMe：把佇列直接接上多核心 CPU

早期 SSD 雖然內部很快，卻還插在為傳統硬碟設計的 **SATA / AHCI** 介面上：
- **AHCI** 只有 **1 條指令佇列（Command Queue）**，最大深度只有 **32**。
- 在 32 核、64 核的現代伺服器上，所有 CPU 核心都要搶同一把鎖去塞這條唯一的佇列，硬體還沒滿載，CPU 鎖競爭就先塞爆了。

**NVMe（Non-Volatile Memory Express）** 徹底改寫了協定，直接走 **PCIe 匯流排**（跟顯示卡、高速網卡同層級）：
- 支援最多 **65,535 條 I/O 佇列**，每條佇列深度最高 **65,535**。
- 搭配 Linux 核心的 **`blk-mq`（Multi-Queue Block Layer）**，系統會為每一顆 CPU 核心分配專屬的 **提交佇列（Submission Queue, SQ）** 與 **完成佇列（Completion Queue, CQ）**。核心送出 I/O 幾乎不需要跨核搶鎖，完成中斷也能直接回到原本的 CPU 核心，L1/L2 Cache 命中率大幅提升。

**雲端實務對照（AWS / GCP / Azure）**：
- **雲端網路硬碟（如 AWS EBS `gp3` / `io2`）**：在 VM 裡看起來常是 NVMe 裝置（`/dev/nvme0n1`），但底層其實是**走網路連到分散式儲存叢集**。它的好處是高耐久、可跨機掛載與快照；代價是單次 I/O 延遲約 0.3～1 ms，且受限於你購買的 IOPS 與 Throughput 配額。
- **本地 NVMe（Instance Store）**：實體機直通 PCIe 的 NVMe SSD，延遲可低至 50～100 微秒、IOPS 動輒數十萬；但機器重啟或硬體故障資料就沒了，適合放 **Kafka / ClickHouse / Elasticsearch 有多副本複寫的資料、或暫存排序與快取**。

---

## 4. Page Cache、Direct I/O（`O_DIRECT`）與落盤真相（`fsync`）

第 6 堂我們學過，一般檔案讀寫預設走 **Buffered I/O（經由 OS Page Cache）**：
- 讀取時若命中 Page Cache，完全不用碰硬碟；寫入時只要拷貝進記憶體標記為 Dirty Page 就立刻回傳成功，核心背景執行緒（`kworker`）再批次刷回磁碟。

這對一般 Web 應用、靜態檔案或 Log 寫入非常棒，但對 **資料庫與儲存引擎（InnoDB、RocksDB、ClickHouse）** 卻有三大痛點：
1. **雙重快取（Double Buffering）**：資料庫自己有精心設計的 Buffer Pool（懂 B+Tree 頁的熱度、能防全表掃描污染快取），若資料同時又被 OS 放進 Page Cache，同一份資料佔兩份 RAM。
2. **多一次 CPU 記憶體拷貝**：資料必須從 Disk → Kernel Page Cache → User Space Buffer。
3. **不可控的寫入抖動**：OS 累積太多 Dirty Pages 後突然觸發背景大量刷盤，可能把磁碟頻寬吃滿，導致線上查詢延遲暴衝。

解法就是開檔時加上 **`O_DIRECT`（Direct I/O）**：
- 繞過 OS Page Cache，讓 NVMe 透過 **DMA（Direct Memory Access）** 直接在磁碟與 User Space Buffer 之間搬移資料。
- **嚴格限制**：因為繞過了核心幫你拼湊對齊的緩衝層，**記憶體位址、檔案偏移量（offset）、讀寫長度都必須對齊底層區塊大小**（通常是 512B 或 4KB），否則 syscall 會直接報 `EINVAL`。

### 別被騙了：`write()` 回傳成功 ≠ 資料已安全落盤！

即使你用了 `O_DIRECT`，資料送到 SSD 後，可能還停在 **SSD 內部的揮發性 DRAM Write Cache** 裡，還沒真正寫入 NAND Flash。如果此時斷電，資料依然會遺失！

因此關鍵資料（如資料庫 **WAL**、Raft Log）必須明確呼叫落盤指令：
- **`fsync(fd)`**：把檔案內容 **加上所有 Metadata**（如檔案大小、`mtime` 修改時間）刷到非揮發性儲存，並向 SSD 下達 `FLUSH` 指令。
- **`fdatasync(fd)`**：只刷檔案內容與「讀取資料所必需的 Metadata」（例如檔案變大時的新長度），**省去更新 `mtime` 等非關鍵中繼資料的額外磁碟寫入**。如果資料庫先把 WAL 檔案預先配置好固定大小（`fallocate`），搭配 `fdatasync()` 往往只需要一次磁碟刷寫，延遲直接減半！
- **企業級 SSD 為什麼貴很多？**：除了更高耐久度，關鍵在於主機板上焊了一排**斷電保護電容（PLP, Power Loss Protection）**。突然斷電時，電容能撐住幾十毫秒，讓控制器把 DRAM Cache 裡的資料全數寫進 NAND Flash，因此可以放心地安全加速 `FLUSH`。

~~~mermaid
flowchart TB
    App["應用程式 User Space Buffer"]
    PC["Kernel Page Cache"]
    Block["Linux blk-mq 多佇列層"]
    NVMe["NVMe SSD (DRAM Cache + FTL + NAND)"]

    App -->|"Buffered I/O (read/write)"| PC
    PC -->|"Dirty Page Flush / Miss"| Block
    App -->|"Direct I/O (O_DIRECT 繞過快取)"| Block
    App -.->|"io_uring (共享 SQ/CQ Ring 批次提交)"| Block
    Block -->|"PCIe DMA + FLUSH (fsync/fdatasync)"| NVMe
~~~

---

## 5. `io_uring` 實戰：打破「檔案 I/O 無法真正非同步」的魔咒

在第 7 堂我們學過 `epoll` 是高併發網路伺服器的基石，但很多後端工程師踩過一個經典盲區：**`epoll` 對本地磁碟檔案幾乎沒有用！**

為什麼？Linux 規範裡，普通磁碟檔案的 fd 在 `epoll` 中「永遠被視為可讀可寫（Always Ready）」。所以你就算把檔案丟進 `epoll`，真正呼叫 `read()` 碰到 Page Cache Miss 時，執行緒還是會乖乖卡死等磁碟回應。

早期的替代方案也各有缺陷：
- **POSIX AIO（`glibc`）**：根本不是核心非同步，而是在 User Space 偷偷開一個執行緒池去跑阻塞 I/O。
- **Linux `libaio`**：只支援 `O_DIRECT`，不支援 Buffered I/O，不支援 Socket，而且某些情況下（例如需要配置檔案區塊或 Metadata 鎖）依然會默默退化成同步阻塞。

**`io_uring`（Linux 5.1 引入，由核心儲存維護者 Jens Axboe 設計）** 徹底統一並解決了這個問題：
1. **User/Kernel 共享兩條無鎖 Ring Buffer**：
   - 透過 `mmap` 建立 **SQ（Submission Queue，提交佇列）** 與 **CQ（Completion Queue，完成佇列）**。
   - 應用程式把幾十個讀檔、寫檔、網路 `recv`/`send`、甚至 `fsync` 請求（SQE）直接寫進共享記憶體的 SQ。
2. **極少（甚至零）System Call 開銷**：
   - 傳統 I/O 每次讀寫都要進出核心態（第 3 堂學過的 Context Switch 與 Spectre/Meltdown 防護成本）。
   - `io_uring` 可以一次打包 64 個 I/O 請求，只呼叫**一次** `io_uring_enter()` 通知核心；若開啟進階的 **`SQPOLL`** 模式，核心會派專屬執行緒輪詢 SQ，高吞吐場景下甚至能做到 **Zero-syscall I/O**。
3. **統一介面 + 進階加速**：
   - 同時原生支援 **Buffered File I/O、Direct I/O、網路 Socket**。
   - 支援 **Registered Buffers / Fixed Files**：事先把記憶體頁釘住（Pin）並註冊給核心，每次 I/O 省去反覆查表與鎖定頁面，大幅壓低 CPU 使用率。

> **銜接第 85 堂容器安全**：`io_uring` 雖然效能驚人，但因為它直接暴露了一套龐大且複雜的核心非同步狀態機，過去幾年曾爆出多起 Linux Kernel 提權漏洞（CVE）。因此 **Docker 預設的 seccomp profile、Kubernetes 許多安全環境、以及 gVisor（見第 85 堂）目前都預設封鎖或未完整支援 `io_uring`**。在雲端多租戶或高安全環境裡，開啟 `io_uring` 前務必先評估攻擊面與核心版本修補狀態。

---

## 6. 連結 C#、Go、Docker 與雲端實務

### Go 實務
- Go 的網路 Socket 走 `netpoller`（底層 `epoll`/`kqueue`），所以十萬條 goroutine 等網路完全不佔 OS 執行緒；但**本地磁碟檔案（`os.File`）在 Linux 上仍走阻塞 syscall**。當大量 goroutine 同時做隨機磁碟讀寫時，Go Runtime（第 51 堂 GMP 排程器）會不斷喚醒或新建 OS Thread（`M`），造成執行緒暴增與排程抖動。
- 寫高吞吐檔案或自製儲存元件時：
  - 需要落盤保證務必呼叫 `f.Sync()`（底層是 `fsync`；若要 `fdatasync` 可用 `unix.Fdatasync(int(f.Fd()))`）。
  - 需要繞過 Page Cache 可用 `unix.O_DIRECT` 搭配對齊的 Buffer（例如社群常用的 `ncw/directio`）。

### C# / .NET 實務
- .NET 6 起新增了靜態 API **`RandomAccess.ReadAsync` / `RandomAccess.WriteAsync`**，直接傳入 `SafeFileHandle` 與 `offset`，完全避開傳統 `FileStream` 為了維護內部位置游標與緩衝區所帶來的鎖與記憶體配置，非常適合高併發資料庫/日誌檔讀寫。
- 需要確保落盤時使用 `FileStream.Flush(flushToDisk: true)`（或 `FileOptions.WriteThrough`）；若只是 `Flush()`（預設 `false`），只會把 .NET 自己的 user-space buffer 推出去給 OS Page Cache，**並不會呼叫 `fsync`**！

### Docker 與雲端運維避坑指南
1. **資料庫絕對不要寫在容器可寫層（OverlayFS）**：OverlayFS 的 Copy-on-Write 機制會讓每次檔案修改觸發額外拷貝與嚴重的寫入放大，且 `O_DIRECT` 行為常受限。所有資料庫、WAL、Kafka 目錄務必掛載獨立 Volume（底層 `ext4` 或 `xfs`）。
2. **用 cgroup v2 防止「惡鄰居」打爆 NVMe**：同一台宿主張上如果某個容器瘋狂備份或跑 Compaction，會把整個主機的 NVMe 頻寬吃光。透過 `--device-read-bps` / `--device-write-iops`（cgroup v2 `io.max`）可以硬性限制單一容器的磁碟配額。
3. **別誤讀 `iostat -xz` 的 `%util`**：在 HDD 時代，`%util = 100%` 代表硬碟已滿載；但在 **NVMe 多佇列**架構下，只要「任何時刻至少有 1 個請求在排隊」，`%util` 就會顯示 100%，哪怕這顆 NVMe 其實能同時並行處理 64 個請求、真實負載還不到 10%！看 NVMe 瓶頸要改看 **`await`（平均延遲）**、**`aqu-sz`（佇列深度）** 與 **IOPS / MBps 是否逼近硬體或雲端 EBS 上限**。

---

## 本堂小測驗

1. **SSD 效能雪崩與 `TRIM`**：某個部署在本地 NVMe SSD 上的服務跑了一年後，磁碟空間使用率來到 92%，團隊發現雖然每秒寫入量（MB/s）跟半年前一樣，但資料庫的 **P99 寫入延遲卻暴增了 5 倍**。後來團隊刪掉 400 GB 的舊備份檔，但沒跑 `fstrim`，延遲依然居高不下。請用 **FTL、Garbage Collection、寫入放大（WAF）與 `TRIM`** 解釋整個現象。
2. **`write()`、`O_DIRECT` 與 `fdatasync()`**：假設你用 Go 或 C# 寫一個迷你交易日誌（WAL），為了避免斷電掉資料，有人建議你：「開檔加上 `O_DIRECT` 就不用呼叫 `fsync()` / `fdatasync()` 了，因為資料已經直接寫進硬碟、沒經過 Page Cache。」請問這個說法對不對？為什麼？另外，為什麼許多資料庫喜歡預先配置（`fallocate`）固定大小的 WAL 檔，再搭配 `fdatasync()`？
3. **`epoll` vs `io_uring` 與監控誤區**：
   - (a) 為什麼一個使用 `epoll` 的高併發伺服器，在處理 10 萬條 TCP 連線時游刃有餘，但只要請求路徑裡加上「隨機讀取本地大檔案」，吞吐量就會驟降？`io_uring` 是如何從架構上解決這個問題的？
   - (b) 維運同事看到 NVMe 伺服器的 `iostat -xz` 顯示 `%util = 99%`，緊張地說硬碟快撐爆了、要立刻擴容。你會怎麼向他解釋為什麼在 NVMe 上不能單看 `%util`，應該改看哪些指標？

<details><summary>參考答案</summary>

1. **SSD 延遲暴增與 `TRIM`**：
   - SSD 的 NAND Flash 不能原地覆寫，只能以 Page 寫入、以整個 Block 抹除。當磁碟使用率達到 92% 時，剩餘空白 Block 極少，FTL 必須極高頻率地執行 **Garbage Collection（GC）**：不斷把舊 Block 裡殘留的 Valid Pages 搬到新 Block 再抹除整塊，造成嚴重的 **寫入放大（WAF）**，並與前端正常的讀寫爭搶控制器與通道頻寬，導致 P99 尾端延遲暴衝。
   - 刪除 400 GB 檔案後若沒有執行 `fstrim`（發送 `TRIM`/`Deallocate` 指令），檔案系統只是釋放了作業系統層級的 inode 與空間標記，**SSD 內部的 FTL 並不知道這些 LBA 已經無效**，GC 時仍會把這 400 GB 當成有效資料反覆搬運，因此效能無法立即恢復。
2. **`O_DIRECT` 不能取代 `fsync`/`fdatasync`**：
   - **不對。** `O_DIRECT` 只是繞過作業系統的 **Page Cache**，不代表資料已經真正寫入非揮發性 NAND Flash——資料仍可能暫存在 **SSD 內部的揮發性 DRAM Write Cache** 裡，一旦斷電仍會遺失。此外檔案系統的 Metadata（如新配置的區塊指標）也未必已刷盤。必須呼叫 `fsync()` 或 `fdatasync()` 發出磁碟 `FLUSH` 指令（並搭配具 PLP 斷電保護的企業級 SSD）才能保證持久性。
   - 預先配置（`fallocate`）固定大小的 WAL 檔後，後續追加寫入不會改變檔案大小與區塊配置，搭配 **`fdatasync()`** 只需刷寫資料頁本身，不必額外同步 `mtime` 等非關鍵 Metadata，往往能把兩次磁碟寫入縮減為一次，顯著降低 WAL 寫入延遲。
3. **`epoll` vs `io_uring` 與 `iostat` 指標**：
   - **(a)** Linux 的 `epoll` 對本地磁碟檔案幾乎無效（一般檔案 fd 在 `epoll` 中永遠回報 Ready），一旦發生 Page Cache Miss，呼叫 `read()` 的執行緒就會同步阻塞等待磁碟 I/O，卡死事件迴圈或迫使 Runtime 開出大量 OS Thread。`io_uring` 在 User Space 與 Kernel Space 之間透過 `mmap` 共享 **SQ（提交佇列）與 CQ（完成佇列）** 兩條 Ring Buffer，支援真正非同步的檔案 I/O（含 Buffered 與 Direct I/O），且能批次提交多個請求減少 syscall 次數（甚至以 `SQPOLL` 達成零 syscall）。
   - **(b)** `%util` 的定義是「這段時間內，裝置**至少有 1 個 I/O 請求正在處理**的時間百分比」。HDD 一次只能處理 1 個磁頭動作，所以 99% 代表滿載；但 NVMe 支援多佇列與高度內部並行，即使同時只有 1 個請求在跑（遠未達硬體 64+ 並行上限），`%util` 也會接近 100%。判斷 NVMe 是否真的瓶頸，應該看 **`await`（單次 I/O 平均等待與服務延遲是否飆高）**、**`aqu-sz`（平均佇列深度）**，以及實際 **IOPS / 頻寬（rMB/s, wMB/s）** 是否逼近硬體或雲端 EBS 規格上限。

</details>
