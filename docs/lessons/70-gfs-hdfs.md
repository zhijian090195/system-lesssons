# 第 70 堂：分散式檔案系統 GFS / HDFS

> 位置：**進階主題第二組的第四堂**，橫跨「作業系統」（第 6 堂檔案系統、inode）、「資料庫」（第 26 堂 WAL、第 34 堂複寫）、「共識」（第 41～44 堂 Paxos / Raft / ZooKeeper）和「平行運算」（第 56 堂 MapReduce）。這堂回答一個問題：**一台機器的硬碟裝不下、而且硬碟每天都會壞的時候，要怎麼把幾 PB 的資料當成「一個檔案系統」來用？**

## 0. 先公布第 69 堂測驗答案（完整版在第 69 堂頁面的「參考答案」）

1. **(a)** 所有封包都擠在同一個 CPU 的 softirq：VM 網卡只開了一個 RX 佇列或 RSS 沒生效，或者流量的五元組幾乎相同（例如都經過同一個代理），RSS 雜湊後全落在同一個佇列。**(b)** 用 `ethtool -L` 開多佇列並把 IRQ 分散到不同 CPU；網卡不支援就開 RPS/RFS；伺服器用 SO_REUSEPORT 開多個 socket；讓代理用多個來源埠；換 vCPU 更多的 VM。
2. 選 **C（XDP）**。iptables 在 netfilter，封包到那裡前已配置 sk_buff、走過 GRO 和 conntrack，2,000 萬 pps 會把 softirq 打滿；DPDK 能做到但整張網卡離開核心，合法 TCP 流量和 tcpdump、ss 全受影響，維運成本太高；XDP 在驅動層、sk_buff 之前就 XDP_DROP，合法流量 XDP_PASS 照常進核心，黑名單可用 eBPF map 即時更新。再配合 SYN cookies 和上游清洗服務。
3. 每秒 5,000 個請求大約只有每秒十萬個封包，遠低於核心每個核心百萬 pps 的能力，網路堆疊不是瓶頸，而且 DPDK 沒有 TCP/TLS/HTTP，Go 的 net/http 跑不上去。先量測：分散式追蹤（第 67 堂）、pprof、CPU limit throttling（第 68 堂）、`ss -ti` 重傳、conntrack 滿了沒、DNS、連線有沒有重用。

## 1. 2003 年 Google 的問題

Google 要存整個網路的爬蟲資料、索引和日誌，量是 PB 級。買昂貴的儲存設備太貴，所以用**幾千台便宜的 Linux 伺服器加普通硬碟**。但便宜就代表常壞：1,000 台機器、每台好幾顆硬碟，**每天都有硬碟、機器或網路線壞掉**。

GFS 論文（2003）先寫下它的工作負載假設，整個設計都從這裡推出來：

| 假設 | 設計後果 |
|------|---------|
| 故障是常態，不是例外 | 每份資料存 3 份、持續監控、自動修復 |
| 檔案很大（幾百 MB 到幾 GB） | 用很大的區塊（64 MB），metadata 很少 |
| 寫入大多是「追加到檔尾」，很少改中間 | 特別優化 append，隨機寫只求能用 |
| 讀取大多是大量順序讀 | 重視**吞吐量**，不重視單次延遲 |
| 應用程式是自己人寫的 | 可以放寬一致性，讓應用程式配合 |

拿這張表對照你平常寫的 C# / Go API：API 要的是「小資料、低延遲、強一致」，剛好全部相反。所以 GFS / HDFS 從來不是拿來當 API 後端資料庫的，它是給**批次運算**用的。

## 2. 架構：一個 master、很多 chunkserver

~~~mermaid
flowchart TB
    C[Client 程式庫<br/>連進你的應用程式] -->|1 問：檔案 X 的第 N 塊在哪| M[Master<br/>只存 metadata 在記憶體]
    M -->|2 答：chunk handle + 3 個位置| C
    C -->|3 直接讀寫資料| S1[Chunkserver 1]
    C --> S2[Chunkserver 2]
    C --> S3[Chunkserver 3]
    M -. 心跳、下指令 .-> S1
    M -. 心跳、下指令 .-> S2
    M -. 心跳、下指令 .-> S3
~~~

- **檔案被切成固定大小的 chunk**：GFS 是 64 MB，HDFS 叫 block，預設 128 MB。每個 chunk 有一個全域唯一的 64 位元 ID（chunk handle）。
- **Chunkserver** 就是普通 Linux 機器，每個 chunk 直接存成本機檔案系統上的一個普通檔案（第 6 堂的 inode、page cache 都在幫它）。HDFS 裡叫 **DataNode**。
- **Master**（HDFS 叫 **NameNode**）只管 metadata，全部放在記憶體裡：
  1. 命名空間：目錄樹、檔名、權限
  2. 檔案 → chunk handle 清單
  3. chunk → 目前在哪幾台 chunkserver

第 3 項有個巧妙的設計：**master 不把 chunk 位置寫到硬碟**。開機時問每台 chunkserver「你手上有哪些 chunk」，之後靠心跳更新。理由是：chunkserver 才是事實的來源，硬碟壞了、機器改名了，chunk 就是不在了，master 自己記一份只會和現實不同步。這和第 68 堂 Kubernetes 的「看現在的狀態，不看歷史」是同一種思路。

## 3. 讀取：控制流和資料流分開

假設 Go 程式要讀 /logs/2026-12-10.log 從第 200 MB 開始的 1 MB：

1. Client 自己算：200 MB ÷ 64 MB = 第 3 塊（從 0 開始數）。
2. 問 master：「這個檔案第 3 塊是哪個 chunk、在哪裡？」master 回 chunk handle 和 3 個位置。
3. Client **快取**這個答案，之後同一塊不用再問。
4. 直接找**最近的**那台 chunkserver（同機架優先）讀資料。

**資料完全不經過 master。** master 每秒只回答小小的「在哪裡」問題，幾 GB/s 的資料流量全由幾千台 chunkserver 分攤。如果資料也經過 master，一台機器的網卡就是整個叢集的天花板。

你其實天天在用這個模式：
- S3 的 **presigned URL**：你的 API 只簽一個網址，檔案由瀏覽器直接上傳或下載 S3，不經過你的伺服器。
- CDN：DNS 告訴你去哪個節點，內容由節點直接給你。

## 4. 寫入：lease、primary、管線推送

寫入比較難，因為 3 份副本必須用**同樣順序**套用同樣的修改。GFS 的做法：

1. Master 挑其中一份副本發給它一個 **lease**（租約，預設 60 秒），它就是這個 chunk 的 **primary**，負責決定修改順序。（第 44 堂 etcd lease 是同一個概念：有期限的權力，master 當機或網路斷線時，等租約過期就能安全地換人。）
2. Client 先把**資料**推給 3 台副本，但不是一對三同時送，而是**串成一條鏈**：Client → 最近的 A → A 轉給 B → B 轉給 C，而且是邊收邊轉（管線化）。這樣每台機器的上傳頻寬都用滿，而不是 client 的頻寬被除以 3。
3. 資料都到了以後，Client 送「寫入請求」給 primary。primary 給這次修改一個**序號**，自己先套用，再叫 secondary 照序號套用。
4. 全部成功才回 client 成功；任何一台失敗就回失敗，client 重試。

~~~mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary（持有 lease）
    participant S1 as Secondary A
    participant S2 as Secondary B
    C->>S1: 推資料（鏈式管線）
    S1->>P: 轉推
    P->>S2: 轉推
    C->>P: 寫入請求
    P->>P: 指派序號 #42 並套用
    P->>S1: 照 #42 套用
    P->>S2: 照 #42 套用
    S1-->>P: ok
    S2-->>P: ok
    P-->>C: 成功
~~~

注意「資料推送」和「決定順序」又被分開了：重的資料走網路拓撲最省的路徑，輕的控制訊息才走 primary。

HDFS 的寫入很像，只是更簡單：**HDFS 一個檔案同時只允許一個寫入者**（NameNode 發 lease 給寫檔的 client），而且檔案寫完關閉後就不能改中間，只能 append。

## 5. Record append 與寬鬆的一致性

GFS 最特別的操作是 **record append**：「把這筆紀錄附加到檔尾，**位置由 GFS 決定**，告訴我加在哪裡。」好處是幾百個 MapReduce worker 可以同時往同一個檔案加資料，不用自己搶鎖。

但它的保證是 **at-least-once**（至少一次）：

- primary 和 A 寫成功，B 失敗 → 回報失敗 → client 重試 → 這筆紀錄在 primary 和 A 上**出現兩次**，B 上那段是垃圾或填充（padding）。
- 一個 chunk 剩下空間不夠放這筆紀錄時，primary 會把剩下的空間填滿 padding，叫 client 到下一個 chunk 重試。

GFS 把它的狀態分成三種：

| 狀態 | 意思 |
|------|------|
| defined | 所有副本相同，而且內容就是某次寫入完整的資料 |
| consistent but undefined | 所有副本相同，但可能是多個並行寫入交錯的碎片 |
| inconsistent | 副本之間不同 |

應用程式要自己配合：每筆紀錄帶 **checksum**（跳過垃圾）和**唯一 ID**（去掉重複）。這和第 59 堂 Kafka 的 at-least-once + 冪等消費者是完全一樣的思路，也和第 47 堂「弱一致性要靠應用層補」呼應。GFS 用「讓應用程式多做一點」換來了簡單又快的儲存層。

## 6. Master 是單點，怎麼辦？

一台 master 管全部，設計簡單（全域視角，放置、修復都很好決定），但有兩個風險：

**(1) 當機會遺失 metadata 嗎？** 不會。命名空間和「檔案→chunk」的每次修改都先寫 **operation log**（就是第 26 堂的 WAL），而且要寫到本機和遠端副本才算成功；定期做 **checkpoint**（像第 26 堂的檢查點）讓重啟時不用重播整份日誌。chunk 位置不用存，開機問 chunkserver 就好。

**(2) 當機時服務停止多久？** GFS 靠外部監控重新啟動 master，另有唯讀的 shadow master。HDFS 後來做了完整的 **NameNode HA**：

~~~mermaid
flowchart LR
    A[Active NameNode] -->|寫 edit log| J[JournalNode × 3<br/>多數派寫入]
    J -->|讀 edit log 跟上| S[Standby NameNode]
    Z[ZooKeeper<br/>+ ZKFC 故障偵測] -. 選出誰是 Active .-> A
    Z -. 選出誰是 Active .-> S
    D[DataNodes] -->|心跳、區塊報告送給兩邊| A
    D --> S
~~~

- 日誌寫到 3 台 JournalNode，**多數派（2/3）成功才算數**，就是第 41～43 堂的 quorum。
- 用 ZooKeeper（第 44 堂）選出 Active。
- 必須有 **fencing**：舊的 Active 可能只是網路斷了，其實還活著。JournalNode 只接受最新 epoch 的寫入（像 Raft 的 term），舊 Active 就算醒來也寫不進去，避免腦裂。

**(3) 記憶體天花板：小檔案問題。** NameNode 記憶體裡每個檔案、目錄、區塊物件大約 **150 bytes**。1 億個檔案、每個檔案 1 個區塊，就是 2 億個物件 × 150 bytes ≈ **30 GB heap**，而且是 JVM，GC 停頓也跟著變大。HDFS 最怕的不是資料多，而是**檔案多**。對策：把小檔案合併成大檔（SequenceFile、Parquet）、HAR 歸檔、HDFS Federation（多個 NameNode 各管一部分命名空間）。

## 7. 硬碟壞了怎麼辦：自動修復

- **心跳**：chunkserver 每幾秒向 master 報到。太久沒報到就當它死了。
- **重新複製**：某個 chunk 的副本少於 3 份，master 叫其他機器複製一份。**優先順序**：只剩 1 份的比剩 2 份的優先；正在被讀寫的比冷資料優先。同時限制複製流量，避免修復本身把網路塞爆。
- **機架感知放置**（rack-aware）：同一個機架共用電源和交換器，會一起壞。HDFS 預設：第 1 份放寫入者所在的機器，第 2 份放**另一個機架**，第 3 份放第 2 份同機架的另一台。這樣能撐過整個機架斷電，又只有一次跨機架的寫入流量。對照雲端：就是把副本分散在不同 **可用區（AZ）**。
- **Checksum**：每 64 KB 一個 checksum（HDFS 預設每 512 bytes），讀取時驗證。硬碟會默默地壞（bit rot），讀到錯的就從別的副本讀，並修復壞的那份。
- **過期副本**：每次發 lease，master 都把 chunk 的**版本號**加一。一台機器當機錯過了幾次修改，回來時版本號比較舊，master 就知道它的副本過期了，當垃圾回收。
- **延遲刪除**：刪檔只是改名成隱藏檔，幾天後才真正回收空間。誤刪可以救回，也讓刪除變成背景的批次工作。

## 8. 為什麼要配 MapReduce：資料本地性

第 56 堂的 MapReduce 和 GFS 是一起設計的。Map 任務會被排程到**資料所在的機器**（或同一個機架），變成「把運算搬到資料旁邊」，而不是把 PB 級的資料搬過網路。master 知道每個 chunk 在哪，所以排程器問一下就知道該把任務放哪裡。這就是第 57 堂 Spark 的 preferred locations 的由來。

## 9. 後來怎麼了？

- **Google Colossus**（GFS 的接班人）：單一 master 的記憶體和吞吐量撐不住了，metadata 改存在分散式資料庫（Bigtable）裡，用 Reed-Solomon **erasure coding**（第 64 堂）取代 3 份完整副本，省一半以上的空間。
- **HDFS 3.x** 也支援 erasure coding，冷資料用 RS(6,3)：1.5 倍空間就能容忍 3 塊壞掉，3 份副本則要 3 倍空間。
- **雲端時代：計算與儲存分離。** 現在很多公司不再自己架 HDFS，改用 S3 / GCS（第 64 堂）當資料湖，Spark 直接讀 S3，上面再加 Delta Lake、Apache Iceberg 這類表格式提供交易。資料本地性不那麼重要了，因為資料中心內網路已經比當年快 10～100 倍，而且儲存和運算可以各自擴縮、各自付費。
- 但 **GFS 的想法到處都還在**：中心化 metadata + 分散資料節點（Ceph 的 MDS、JuiceFS 用 Redis 存 metadata 再把資料放 S3）、控制流與資料流分開、租約、版本號、機架感知。

## 10. 和你的實務連結

- 你在雲端 **把檔案上傳 S3，DB 只存 key**：就是 GFS「master 只存 metadata、資料放 chunkserver」的縮小版。
- Docker 映像檔的 layer 存在 registry 後端（常常就是 S3），用 **內容雜湊** 當 ID，和 chunk handle 一樣是不可變區塊。
- 小檔案問題在 S3 也存在：S3 按請求次數收費，每秒請求數也有上限，100 萬個 1 KB 檔案比 1 個 1 GB 檔案貴得多、慢得多。資料管線裡常見的「每小時把小檔合併成 Parquet」就是為了這個。
- 做 ERP 文件上傳（你的 Gemini / OpenAI 文件擷取流程）：用 presigned URL 讓前端直傳物件儲存，API 只處理 metadata，是同一個「控制流與資料流分開」的原則。

## 11. 一句話總結

- **一個 master 只管 metadata，幾千台 chunkserver 存資料**，client 問完位置就直接找 chunkserver，資料不經過 master。
- 大區塊（64 / 128 MB）、3 份副本、機架感知、checksum、版本號、自動重新複製：**把故障當常態**來設計。
- 寫入用 **lease 決定 primary 和順序**，資料走鏈式管線；record append 是 at-least-once，應用程式用 ID + checksum 去重。
- Master 的弱點是單點和記憶體：用 WAL + checkpoint 保住資料，HDFS 用 JournalNode quorum + ZooKeeper 做 HA，小檔案會吃光 NameNode 記憶體。

下一堂（第 71 堂）：**串流處理 Flink 與 watermark**，從「一次處理昨天全部資料」的批次世界，走到「資料一直來、還會遲到」的串流世界：event time、watermark、視窗和 exactly-once checkpoint。

## 小測驗

1. 團隊把 IoT 感測資料**每筆存成一個約 1 KB 的 HDFS 檔案**，每天 1 億筆。假設 NameNode 每個檔案物件和每個區塊物件各約 150 bytes。(a) 每天新增的資料量和 NameNode 新增的記憶體各是多少？(b) 這樣做有什麼問題？你會怎麼改？

2. 你用 GFS 的 record append 存「訂單建立」事件，下游的計費程式讀這個檔案來開發票。(a) 為什麼同一筆訂單事件可能在檔案裡出現兩次？(b) 計費程式要怎麼寫才不會重複開發票？

3. (a) 為什麼 GFS 讓 client 讀寫資料時不經過 master？(b) 如果把 chunk 大小從 64 MB 改成 1 MB，對 master 和 client 各有什麼影響？有沒有好處？

<details><summary>參考答案</summary>

1. **(a)** 資料量：1 億 × 1 KB ≈ **100 GB/天**，對 HDFS 來說很小。記憶體：每個檔案至少 1 個檔案物件 + 1 個區塊物件 = 300 bytes，1 億 × 300 bytes ≈ **30 GB/天**。一個月就要將近 900 GB 的 NameNode heap，根本不可能。**(b)** 問題：NameNode 記憶體和 JVM GC 停頓爆掉；每個檔案的開檔、關檔都要找 NameNode，NameNode 的請求量變成瓶頸；128 MB 的區塊只裝 1 KB，MapReduce / Spark 會開 1 億個任務，排程成本比運算還高。改法：先寫進 Kafka（第 59 堂）緩衝，由串流程式每 5～60 分鐘批次寫成一個大檔（Parquet / ORC，順便欄式壓縮）；已經存在的小檔用定期 compaction 合併；需要逐筆隨機查詢的話改用 HBase 或時序資料庫，HDFS 只放歸檔資料。

2. **(a)** Record append 是 at-least-once：primary 和其中一台 secondary 寫成功，另一台失敗，primary 回報失敗，client 重試，這次在新的位移成功。結果寫成功的副本上同一筆事件有兩份，失敗的那份副本上那段是垃圾或 padding。另外 client 自己 timeout 後重送也會造成重複。**(b)** 每筆事件帶**唯一 ID**（例如訂單 ID 或事件 UUID）和 **checksum**。讀取時 checksum 不對就跳過（垃圾、padding）；開發票時做冪等：發票表對「訂單 ID」設 unique constraint，或先查「這個事件 ID 處理過沒有」再處理，而且「記錄已處理」和「開發票」放在同一個資料庫交易裡（第 28 堂）。這就是第 59 堂 Kafka 冪等消費者的寫法。

3. **(a)** 一台 master 的網卡和 CPU 撐不住整個叢集幾十到幾百 GB/s 的資料流量。讓 master 只回答「資料在哪裡」這種小請求，client 還會快取答案，資料流量由幾千台 chunkserver 平均分攤，叢集吞吐量就能隨機器數量增加。**(b)** 壞處：同樣的資料量 chunk 數變成 **64 倍**，master 記憶體裡的 metadata 也變 64 倍；client 讀一個大檔案要問 master 64 倍次數，快取更難命中，master 的請求量暴增；每個 chunk 都要獨立做 lease、心跳回報、重新複製，管理成本變高；順序讀要在更多 chunkserver 之間切換、開更多 TCP 連線。好處：小檔案不會只佔一個巨大 chunk；熱點分散，GFS 論文提過一個只有一個 chunk 的小執行檔被幾百台機器同時讀而變成熱點（當時的解法是提高那個檔案的副本數，並錯開啟動時間）；平行度更細，空間浪費也少一點。GFS 的工作負載以大檔、順序讀為主，所以選了大 chunk。

</details>
