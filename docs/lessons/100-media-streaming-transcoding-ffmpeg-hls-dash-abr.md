# 第 100 堂：媒體串流與轉碼底層（FFmpeg、H.264/H.265/AV1、HLS/DASH ABR 自適應碼率與 CDN 切片分發）

> **整體架構定位**：這是我們的第 100 堂課 🎉。它把前面學過的 **CPU 快取與 SIMD 向量化（第 10、54 堂）**、**GPU 硬體運算（第 55 堂）**、**網路傳輸與 QUIC/HTTP/3（第 16、17 堂）**、**一致性雜湊與物件儲存（第 62、64 堂）** 以及 **瀏覽器渲染（第 97 堂）** 全部串在一起，回答每個影音產品、短影音平台與線上課程網站都會碰到的核心問題：**「一支動輒幾百 MB 甚至幾 GB 的原始影片，怎麼在不壓垮頻寬與伺服器的前提下，做到一秒內秒開、依觀眾網速無縫升降畫質、並用最低成本分發給全球使用者？」**

---

## 一、容器（Container）vs 編碼（Codec）：別再把 `.mp4` 和 `H.264` 搞混

工程師在處理影音檔案時，第一個最常混淆的概念就是「副檔名」跟「壓縮格式」：

- **編碼（Codec，Coder-Decoder）**：決定**影像或聲音怎麼壓縮成位元流**。例如視訊編碼 **H.264 (AVC)、H.265 (HEVC)、AV1、VP9**；音訊編碼 **AAC、Opus、MP3**。
- **容器（Container / Format）**：決定**這個「快遞箱」怎麼把視訊軌、音訊軌、字幕軌、章節與時間戳打包在一起**。例如 **MP4、MKV、MOV、WebM、MPEG-TS（`.ts`）、fMP4（`.m4s`）**。

所以同一個 `.mp4` 檔，裡面可能裝著 `H.264 + AAC`，也可能裝著 `H.265 + Opus`；反過來，同一條壓縮好的 `H.264` 影像位元流，也可以不重壓縮就直接換裝進 `.mkv` 或 `.ts`（這就是所謂的 **Remux / 封裝轉換**）。

### 決定 MP4 能不能「秒開」的關鍵：`moov atom`

MP4 由一堆稱為 **atom / box** 的區塊組成，最重要的兩個是：
- **`mdat`**：真正放影像與音訊位元流的巨大貨櫃。
- **`moov`**：**索引表（metadata）**，記錄每一幀在檔案的哪個位元組偏移量、什麼時間點該播、解析度與編碼參數是多少。

預設情況下，FFmpeg 或錄影程式會先把 `mdat` 一邊錄一邊寫完，最後才知道總長度與每一幀位置，於是把 **`moov` 放在檔案最尾端**。結果網頁用 `<video src="demo.mp4">` 播放時，瀏覽器得先跳去抓檔尾的 `moov`（如果伺服器不支援 Range Request 或用漸進式下載，就得把整支 200 MB 載完才能播第一幀！）。加上 `-movflags +faststart` 會讓 FFmpeg 多跑一次把 `moov` 搬到檔頭，才能做到真正的**邊載邊播**。

~~~mermaid
flowchart LR
  subgraph Bad["預設 MP4（不能邊下邊播）"]
    F1["ftyp"] --> M1["mdat（200MB 影音資料）"] --> MV1["moov（索引表在尾端）"]
  end
  subgraph Good["+faststart MP4（秒開）"]
    F2["ftyp"] --> MV2["moov（索引表移到開頭）"] --> M2["mdat（200MB 影音資料）"]
  end
~~~

### 影音怎麼對齊？PTS 與 DTS

播放器裡有兩條獨立的軌（Video Track 與 Audio Track），彼此靠**時間基（Timebase）與時間戳**維持同步（A/V Sync）：
- **PTS（Presentation Timestamp）**：這一幀**應該在螢幕上顯示**的時間點。
- **DTS（Decoding Timestamp）**：這一幀**應該送進解碼器計算**的時間點。

等一下看到 B-frame 你就會明白，為什麼這兩個數字**常常不一樣**。

---

## 二、視訊壓縮的底層魔法：為什麼原始畫面能壓小 300 倍？

先算一筆帳，感受一下未壓縮視訊有多恐怖：

```text
1920 × 1080 像素 × 3 bytes (RGB) × 30 fps ≈ 186.6 MB/s ≈ 1.49 Gbps
```

一支 **10 分鐘的 1080p 原始影片超過 110 GB**，連一條 1 Gbps 家用光纖都即時傳不動。但實際上 YouTube 或 Netflix 的 1080p 串流只需要約 **4～8 Mbps**，壓縮倍率超過 **200～350 倍**，靠的是四層聯合拳：

1. **色彩空間轉換與降採樣（YUV 4:2:0）**：人眼對亮度（**Y**）極度敏感，對色度（**Cb/Cr**）比較遲鈍。把 RGB 轉成 YUV，並讓每 `2×2 = 4` 個像素共享一組 Cb/Cr，**瞬間無感砍掉 50% 資料量**。
2. **空間冗餘（Intra-frame Prediction + 頻域轉換 + 量化）**：同一個畫面裡天空是一大片相近的藍色，不必逐像素存顏色，而是參考左邊／上方已編碼的區塊只存差異，再做類似 DCT 的整數轉換，把人眼看不出來的高頻雜訊**量化（Quantize）歸零**（有損壓縮主要發生在這裡）。
3. **時間冗餘（Inter-frame Prediction + 動態補償 Motion Vector）**：電影每秒 30 格，相鄰兩格其實 95% 都沒變，只是人物往右移了 3 個像素。編碼器不需要重存整張人像，只要寫：「**把上一格這個區塊往右平移 (3, 0) 像素，再補一點殘差**」。
4. **熵編碼（Entropy Coding）**：對最後剩下的係數與運動向量做無損統計壓縮（H.264/H.265 常用 **CABAC**，AV1 用 **ANS**）。

### I-frame、P-frame、B-frame 與 GOP

為了兼顧壓縮率與隨機跳轉（Seek），視訊串流會把畫面分成三種幀，並以 **GOP（Group of Pictures）** 為單位重複：

| 幀類型 | 英文 | 參考對象 | 壓縮率 | 角色 |
| :--- | :--- | :--- | :--- | :--- |
| **I-frame / IDR** | Intra / Instantaneous Decoder Refresh | **誰都不參考**（獨立完整一張圖） | 最低（最大） | 跳轉進度條、切換畫質的「合法起點」 |
| **P-frame** | Predicted | 參考**前面**的 I 或 P 幀 | 中 | 只存運動向量與殘差 |
| **B-frame** | Bi-directional | 同時參考**前面與後面**的幀 | 最高（最小） | 壓縮率王者，但會讓 **DTS ≠ PTS** |

舉個例子，假設播放順序（顯示時間 PTS）是 `I0 → B1 → B2 → P3`。因為 `B1`、`B2` 必須參考還沒顯示的 `P3`，解碼器**必須先把 `P3` 解出來**，所以位元流裡的傳輸／解碼順序（DTS）會變成 `I0 → P3 → B1 → B2`。解碼完放進重排序緩衝區（Reorder Buffer），再依 PTS 依序送到螢幕上。

~~~mermaid
flowchart LR
  I0["I0 (IDR)"] --> P3["P3"]
  I0 --> B1["B1"]
  P3 --> B1
  I0 --> B2["B2"]
  P3 --> B2
  P3 --> I4["I4 (下一個 GOP / IDR)"]
~~~

> **關鍵差異**：普通 I-frame 雖然自己不參考別人，但它**後面**的幀仍可能跨過它去參考它**前面**的幀；只有 **IDR（Instantaneous Decoder Refresh）** 才保證「它之後的任何幀都不准參考它之前的畫面」。因此 **HLS / DASH 的每個切片（Segment），第一幀都必須是 IDR！** 否則切換畫質時解碼器手上沒有參考畫面，螢幕就會瞬間花屏或黑屏。

### 音訊壓縮與 Podcast 響度

順便補一筆音訊帳：CD/影片常見的未壓縮 PCM `48kHz × 16-bit × 2ch` = **1.536 Mbps**（1 小時約 690 MB）。經過心理聲學模型遮罩掉人耳聽不到的頻段後，**AAC-LC 128 kbps** 或 **Opus 64–96 kbps**（壓縮 12～24 倍）就能達到非常乾淨的人聲與配樂。做 Podcast / 短影音時，別忽略 **響度標準（LUFS）**——Podcast 通常歸一到 **-16 LUFS**（立體聲），短影音平台如 Reels/TikTok/Shorts 常見 **-14 LUFS**，避免觀眾上一則聽得到、切到下一則耳朵被炸。

### 三代視訊編碼器工程取捨：H.264 vs H.265 vs AV1

| 面向 | **H.264 (AVC)** | **H.265 (HEVC)** | **AV1** |
| :--- | :--- | :--- | :--- |
| 同畫質碼率（相對 H.264） | 100%（基準） | 約 **50%～60%** | 約 **35%～50%** |
| 編碼算力成本 | 低（最快） | 高（約 3～5×） | 極高（軟體約 10～30×，靠硬體/svt-av1 改善） |
| 瀏覽器／手機硬體解碼 | **99.9% 全覆蓋** | iOS/macOS 強，部分舊瀏覽器受限 | 新手機/M3+/RTX 40+/現代瀏覽器逐步普及 |
| 專利授權 | 複雜但實務成熟 | 專利池分散、授權費較貴 | **免授權費（AOMedia 開源聯盟）** |
| 工程定位 | **永遠的安全基底**（相容性首選） | 4K/HDR、Apple 生態、頻寬貴的熱門片 | 大規模 VOD 省頻寬（YouTube/Netflix 熱門片） |

---

## 三、FFmpeg 管線底層架構：為什麼 `-c copy` 只要一秒，轉碼卻燒爆 CPU？

FFmpeg 看似是一把萬能瑞士刀，其實內部只有一條非常乾淨的五段管線：

~~~mermaid
flowchart LR
  In["輸入檔<br/>.mkv / .mov / .mp4"] --> Demux["Demuxer<br/>拆封裝（libavformat）"]
  Demux -->|"-c copy（Remux，毫秒級無損）"| Mux["Muxer<br/>重新封裝（libavformat）"]
  Demux --> Dec["Decoder<br/>解碼成原始像素/PCM（libavcodec）"]
  Dec --> Filter["Filtergraph<br/>縮放、裁切、燒字幕、loudnorm（libavfilter）"]
  Filter --> Enc["Encoder<br/>重新壓縮（libx264 / NVENC / aac）"]
  Enc --> Mux
  Mux --> Out["輸出<br/>.mp4 / .m3u8 + .m4s"]
~~~

- **`-c copy`（Stream Copy / Remux）**：跳過解碼、濾鏡、編碼，**直接搬運壓縮好的封包**，不損失任何畫質、幾乎不吃 CPU，速度只受磁碟 I/O 限制。
- **轉碼（Transcode）**：把壓縮封包解回龐大的原始 YUV/PCM，經過濾鏡再重新壓縮。這非常吃 CPU（尤其 SIMD AVX2/NEON 指令集，連結第 54 堂）或專用硬體編碼晶片（如 NVIDIA NVENC、Apple VideoToolbox、Intel QuickSync）。

### 碼率控制三兄弟：CRF、CBR、VBR Constrained

1. **CRF（Constant Rate Factor）**：告訴編碼器「**我要固定主觀畫質**」（例如 `x264 -crf 20～23`，數字越小畫質越好、檔案越大）。靜態簡報自動給低碼率，高速打鬥自動給高碼率。**點播（VOD）與本機輸出最推薦。**
2. **CBR（Constant Bitrate）**：死鎖每秒位元數，適合對延遲和網路波動極度敏感的舊式廣播／特定直播場景，缺點是簡單畫面浪費位元、複雜畫面直接糊掉。
3. **VBR Constrained（CRF + `-maxrate` + `-bufsize`）**：**ABR 串流的黃金組合**——平時維持好畫質省流量，遇到爆炸特效畫面時把碼率上限卡死，防止超過該清晰度檔位的網速承諾、害觀眾緩衝區見底（Buffer Underrun）。

### 一段可以直接看懂的實戰 FFmpeg 轉碼指令

```bash
# 產出適合 HLS/DASH 切片對齊的 1080p H.264 軌（固定每 2 秒一個 IDR 關鍵幀）
ffmpeg -i input.mov \
  -c:v libx264 -preset medium -profile:v high -pix_fmt yuv420p \
  -crf 22 -maxrate 5M -bufsize 10M \
  -g 60 -keyint_min 60 -sc_threshold 0 \
  -c:a aac -b:a 128k -ar 48000 \
  -movflags +faststart \
  output_1080p.mp4
```

注意這四個最容易救命的參數：
- `-pix_fmt yuv420p`：確保 iOS Safari、手機硬解與大多數瀏覽器都能正常播（預設有時會轉成 `yuv444p` 導致黑屏！）。
- `-g 60 -keyint_min 60 -sc_threshold 0`：假設影片 30fps，每 60 幀 = **每 2 秒強制插入一個 IDR**，並**關閉場景切換自動插關鍵幀**（`sc_threshold 0`），保證 360p / 720p / 1080p 每一檔的關鍵幀時間點**毫秒不差完全對齊**！
- `-ar 48000`：統一音訊取樣率，降低多段拼接或串流播放時的時間基漂移。
- `-movflags +faststart`：把 MP4 索引搬到檔頭。

如果是 Podcast / 短影音需要響度正規化，會在音訊加上 `-af loudnorm=I=-16:TP=-1.5:LRA=11`（短影音可改 `I=-14`）。

---

## 四、串流協議與 ABR 自適應碼率：HLS、DASH 與 CMAF

### 為什麼大型平台不直接給一條 `movie.mp4`？

1. 無法依網速動態切換解析度（使用者在地鐵訊號變差就直接轉圈卡死）。
2. 很難做直播（MP4 天生偏向固定長度的靜態檔案）。
3. 瀏覽器對單一大檔發 Range Request 時，CDN 快取切片管理笨重，且無法輕鬆替換獨立音軌／多國語言字幕。

於是業界把影片**事先切成固定長度的小片段（通常 2 秒、4 秒或 6 秒）**，再配一份純文字的**播放清單（Manifest / Playlist）**，讓播放器自己像「抓網頁」一樣用普通 HTTP/2、HTTP/3 下載切片：

| 協定 | 主導者 | 播放清單 | 傳統切片格式 | 生態重點 |
| :--- | :--- | :--- | :--- | :--- |
| **HLS** | Apple | `.m3u8` | `.ts`（MPEG-TS）或 `.m4s`（fMP4） | **iOS Safari 原生內建**；其他瀏覽器用 `hls.js`（走 MSE） |
| **MPEG-DASH** | MPEG 國際標準 | `.mpd`（XML） | `.m4s`（fMP4） | Android / 網頁（`dash.js` / Shaka Player）支援廣；iOS Safari 不原生支援 |

### 省下 50% 儲存與 CDN 成本的神器：CMAF

以前要同時支援 iPhone（HLS `.ts`）和 Android/Chrome（DASH `.m4s`），同樣一支影片得**存兩份完全不同的切片**，CDN 也要快取兩倍份額。

**CMAF（Common Media Application Format）** 的核心想法很乾脆：**底層切片統一都用 fMP4（`.m4s` + 一個 `init.mp4`）**，只在最上層放兩份輕量級的純文字清單——給 iOS 讀 `master.m3u8`、給 Android/Web 讀 `manifest.mpd`，它們指向**同一批 `.m4s` 切片**！儲存空間減半、CDN Cache Hit Ratio 大幅拉高。

~~~mermaid
sequenceDiagram
  autonumber
  actor U as 觀眾播放器（hls.js / AVPlayer）
  participant CDN as CDN 邊緣節點
  U->>CDN: GET /video/123/master.m3u8
  CDN-->>U: 回傳 ABR 梯階清單（360p / 720p / 1080p + 音軌）
  Note over U: 初始階段先選較低碼率 720p 搶 TTFF 秒開
  U->>CDN: GET /video/123/720p/seg_0001.m4s
  CDN-->>U: HIT（下載耗時 180ms，估算頻寬 12 Mbps）
  Note over U: 頻寬充足且緩衝區健康 → 升檔至 1080p
  U->>CDN: GET /video/123/1080p/seg_0002.m4s（IDR 對齊！）
  CDN-->>U: HIT（無縫銜接播放，不花屏）
  Note over U: 觀眾進電梯，下載變慢至 2 Mbps
  U->>CDN: GET /video/123/360p/seg_0003.m4s
  CDN-->>U: HIT（先保住不斷播，不轉圈）
~~~

### 播放器 ABR 怎麼決定下一秒要抓哪一檔？

主流播放器通常結合兩種訊號（**Hybrid ABR**）：
- **Throughput-based（頻寬估算）**：量測最近幾個切片的實際下載速率，保守打個折（例如取 70% 安全係數）再選低於它的最高碼率。
- **Buffer-based（緩衝水位，例如 BOLA）**：直接看本機播放緩衝區還剩幾秒影片。緩衝少於 4 秒時就算頻寬看起來不錯也先降檔保命；緩衝滿到 20 秒以上就敢大膽升到 1080p。

### 延遲天平：傳統 HLS vs LL-HLS vs WebRTC

- **傳統 HLS / DASH**：切片 4～6 秒，播放器通常先囤 3 片才開播 → 延遲約 **15～30 秒**（點播與一般講座完全 OK，CDN 超好擴容）。
- **LL-HLS（Low-Latency HLS）/ LL-DASH**：把一片 4 秒的 Segment 再細拆成 0.2～0.5 秒的 **Partial Segments**，搭配 **Blocking Playlist Reload（類似長輪詢）** 與 HTTP/2 Push/Preload Hint，把延遲壓到 **2～5 秒**，同時保留 CDN 大規模分發優勢。
- **WebRTC**：走 **UDP / SRTP / ICE**（不經 CDN 切片），延遲 **< 500ms**，適合視訊會議與即時互動連麥，但萬人同時觀看必須靠 **SFU（Selective Forwarding Unit）** 轉發，成本遠高於 CDN 切片分發。

---

## 五、大規模轉碼與 CDN 切片分發架構（雲端實戰）

當使用者上傳一支 1 小時的 4K 影片，如果單台機器從頭轉到尾，可能要等 40 分鐘。現代雲端轉碼管線長這樣：

~~~mermaid
flowchart TB
  Upload["使用者直傳母檔<br/>Pre-signed URL → S3 / GCS"] --> Event["物件事件觸發<br/>(Queue / PubSub)"]
  Event --> Split["Probe & Split<br/>依 IDR 切出數十個小 Chunk"]
  Split --> W1["Worker 1 (Spot VM / Docker)"]
  Split --> W2["Worker 2 (Spot VM / Docker)"]
  Split --> W3["Worker N (Spot VM / Docker)"]
  W1 --> Stitch["Stitch / Package<br/>封裝成 CMAF (.m4s) + .m3u8 / .mpd"]
  W2 --> Stitch
  W3 --> Stitch
  Stitch --> Origin["物件儲存 Origin<br/>(Immutable 切片)"]
  Origin --> CDN["CDN Edge 邊緣快取<br/>(Signed Cookie 授權)"]
  CDN --> Viewers["全球觀眾（HTTP/2 / HTTP/3）"]
~~~

這套架構有四個極具工程價值的設計點：

1. **Split-and-Stitch 平行轉碼**：先用 `ffprobe` 探測，依關鍵幀邊界把長片切成數十個 10～30 秒的獨立片段，派給一排 Docker/Spot VM 平行轉碼，最後無損拼接。1 小時影片可以在 **2～3 分鐘內完成全套多碼率打包**（類似第 56 堂 MapReduce 思維！）。
2. **Per-Title Encoding（依內容調整階梯）**：純簡報錄影在 1080p 只要 800 kbps 就很銳利，但 FPS 遊戲畫面可能需要 6 Mbps。先進平台會先跑一次低成本探測轉碼，算每個解析度的 **VMAF（感知畫質分數）**，決定最適碼率梯階，並只對「熱門影片」轉碼高成本的 AV1/H.265，冷門影片留著 H.264 基礎梯階就好——省下大量算力與儲存費。
3. **CDN 快取標頭分離（快取命中率 95%+ 的關鍵）**：
   - `.m4s` / `.ts` / `init.mp4`：**永遠不會被修改（Immutable）**，加上版號路徑並設 `Cache-Control: public, max-age=31536000, immutable`。
   - **直播中**的 `.m3u8` / `.mpd`：每隔幾秒就更新一次，必須設極短 TTL（例如 `max-age=1, s-maxage=1` 或 `stale-while-revalidate`），否則觀眾會永遠卡在舊清單上！
4. **Edge 防盜鏈（Signed Cookie vs Signed URL）**：
   連結第 99 堂的授權架構——我們**不可能**讓 CDN 每抓一片 `.m4s` 都回源問後端 API「這人能不能看？」。正確做法是觀眾通過授權檢查後，由後端核發有時效的 **Signed Cookie**（綁定路徑前綴 `/video/123/*` 與過期時間），CDN Edge 在本機驗簽放行。比起 Signed URL，Signed Cookie 不用改寫 `.m3u8` 裡面成百上千行的切片網址，清單本身也能被所有合法觀眾共用 CDN 快取！

### 影音平台的四個核心觀測指標（QoE）

別只監控伺服器 CPU，影音產品要看的是觀眾體感：
- **TTFF（Time to First Frame）**：按下播放鍵到看到第一張畫面的時間（目標 < 1 秒）。
- **Rebuffer Ratio（卡頓率）**：緩衝轉圈總時間 ÷ 總播放時間（目標 < 0.5%）。
- **Average / Effective Bitrate**：實際平均拿到的畫質檔位。
- **Startup Failure Rate**：根本沒播起來就報錯或跳出的比例。

---

## 六、七大地雷與除錯清單

1. **MP4 沒加 `-movflags +faststart`**：結果 `moov` 落在檔尾，手機或網頁必須下載大半支影片才能起播。
2. **多解析度梯階 GOP 沒對齊（忘了 `-sc_threshold 0`）**：720p 的切片從 2.0s 開始，1080p 因為場景切換提前在 1.6s 插了關鍵幀，一升檔就頓一下或音畫不同步。
3. **忘了 `-pix_fmt yuv420p`**：從特定剪輯工具或 PNG 序列轉出來的 MP4 變成 `yuv444p`，電腦 Chrome 正常、iPhone Safari 直接黑屏有聲沒影。
4. **Docker 容器裡跑 FFmpeg 沒限執行緒與記憶體**：`libx264` 預設看到宿主機 64 核心就開 96 條執行緒，但容器 `cgroup` 只給 2 個 vCPU，結果瘋狂 context switch 與 CPU throttling（連結第 2、12 堂）。解法：依配額顯式設 `-threads` 並限制輸入緩衝。
5. **直播清單設成超長 CDN Cache**：`*.m3u8` 誤吃到靜態資產規則的 `max-age=31536000`，觀眾永遠只重複播一開始那 18 秒。
6. **重複有損轉碼（Generation Loss）**：剪片、壓縮、上傳平台又壓一次，每經過一次有損 AAC/H.264，音質就變悶、畫面就出方塊。工程原則：**工作母檔永遠留無損／高碼率（如 PCM WAV、ProRes / 低 CRF），只在最後發佈那一步做目標格式轉碼。**
7. **盲目信任使用者上傳檔**：沒用 `ffprobe` 先檢查解析度、幀率、時長與編碼格式就直接丟進 FFmpeg，遇到惡意構造的「100000×100000 像素炸彈檔」或異常長度的假 Metadata，直接把 worker 記憶體打到 OOM Kill。

---

## 七、跟你熟悉的技術棧連起來

- **C# / .NET Core**：
  用 `System.Threading.Channels` 建一個有界工作佇列，讓背景 `BackgroundService` 消費轉碼任務、解析 FFmpeg `stderr` 回報百分比進度（或封裝 `FFMpegCore`）。你做過 **DICOM / 數位病理影像檢視器**，其實概念完全相通：超大病理切片的 **Deep Zoom / Image Pyramid 金字塔分塊按需載入**，本質上就是空間版的「HLS/DASH 切片」——只拉使用者視野內需要的那幾塊瓦片，而不是一次塞整張幾 GB 原圖給瀏覽器 Canvas！
- **Go**：
  用 `os/exec.CommandContext(ctx, "ffmpeg", ...)` 搭配逾時控制與行程群組管理，避免卡死的 FFmpeg 變殭屍子程序（連結第 1 堂）；再配合 `io.Pipe` 可以讓 FFmpeg 把轉出來的資料邊寫邊做 **Multipart Upload** 串流進 S3/GCS，甚至不用佔滿容器本地磁碟。
- **Docker / 雲端（Azure / GCP）**：
  轉碼是經典的「CPU 密集、可中斷重試、無狀態」任務，最適合放 **Spot VM / Preemptible VM / Cloud Run Jobs** 壓低 60～80% 算力成本；容器映像內只打包精簡的靜態 FFmpeg，並嚴格設 `--memory`、`--cpus` 與硬體加速（GPU NVENC）資源上限。
- **短影音 / Podcast 工作流**：
  你在用 Voice Studio、ElevenLabs 產製配音與做短影音、Podcast 時，最穩的管線是：原始配音與素材保持 **48kHz PCM WAV**（避免多次轉 AAC 越轉越糊）→ 最後輸出成 **AAC 128–192 kbps / 48kHz + `loudnorm`（Podcast `-16 LUFS`、短影音 `-14 LUFS`）**；影片則統一 **H.264 + `yuv420p` + `+faststart`**，就能在所有手機和網頁秒開且聲音乾淨一致。

---

## 八、小測驗（共 3 題，答案將於第 101 堂開頭公布）

1. **秒開失敗與 ABR 花屏除錯**：
   團隊上線了一套線上課程網站，遇到兩個怪問題：
   - (a) 某支 300 MB 的教學 MP4 上傳後，學員用網頁播放每次都要等快 10 秒下載一大半才會出現第一幀，而且某位剪輯師用螢幕錄影轉出來的另一支影片在電腦 Chrome 正常，在 iPhone Safari 卻「只有聲音、畫面全黑」。最可能分別是什麼原因？用什麼 FFmpeg 參數修？
   - (b) 後來改用 HLS 並提供 480p / 720p / 1080p 三檔，但觀眾網速波動切換畫質時，畫面會偶爾卡頓甚至閃出半秒馬賽克花屏。請從 **GOP / IDR / `sc_threshold`** 的角度解釋原因與修正方法。

2. **編碼器選型與 CMAF 儲存成本**：
   假設你幫一個東南亞語言學習平台設計 VOD 影音架構，目前每個月有 500 支新影片上傳（有 10% 是爆款熱門課、90% 是長尾冷門課），觀眾一半用 iPhone Safari、一半用 Android Chrome：
   - (a) 你會怎麼搭配 **H.264 / H.265 / AV1** 決定這 500 支影片的轉碼策略（兼顧相容性、轉碼算力帳單與 CDN 頻寬成本）？
   - (b) 什麼是 **CMAF**？為什麼它能讓同時支援 iOS HLS 和 Android/Web DASH 的平台直接砍半儲存空間並提升 CDN 命中率？

3. **CDN 快取、防盜鏈與 Go/Docker 轉碼防護**：
   你要把上述平台的課程影片做成「付費會員專屬 + 低成本直播講座」：
   - (a) 在 CDN 快取設定上，**直播的 `.m3u8`** 和 **`.m4s` 切片** 應該分別給什麼 `Cache-Control` 策略？如果把兩者設定搞反了，分別會發生什麼災難？
   - (b) 為了防盜鏈，為什麼在 HLS/DASH 場景下通常推薦 **Signed Cookie** 而不是「逐片回源驗證 API」或「每片不同 Signed URL」？
   - (c) 用 Go 在 Docker 容器裡跑 FFmpeg 轉碼服務時，至少要做好哪三道系統級防護（防 OOM、防 CPU throttling／殭屍程序、防惡意檔案）？

<details><summary>參考答案</summary>

1. **秒開失敗與 ABR 花屏除錯**：
   - **(a)**
     - 等 10 秒才出第一幀：MP4 的索引表 **`moov atom` 位於檔案尾端**，瀏覽器無法邊下載邊解析播放位置。加上 **`-movflags +faststart`** 將 `moov` 搬到檔頭即可秒開。
     - Chrome 正常但 iPhone Safari 黑屏有聲：色度像素格式可能是 `yuv444p` 或 `yuv422p`（或過高 Profile/Level），iOS Safari 硬體解碼不支援。轉碼時顯式加上 **`-pix_fmt yuv420p`**（通常搭配 `-profile:v high` 或相容性最高的 `main`）即可解決。
   - **(b)** 不同清晰度梯階的 **GOP 沒有對齊**，或沒關掉場景切換自動插關鍵幀，導致 720p 與 1080p 的切片邊界沒有落在完全相同的時間點，甚至切點不是 **IDR** 幀（後面的 P/B 幀跨切點參考了舊畫面的參考幀）。修正：在所有梯階轉碼指令中統一固定幀率、固定 GOP（如 30fps 下 `-g 60 -keyint_min 60`）並加上 **`-sc_threshold 0`**，確保每一片都從對齊時間點的 **IDR** 開始。

2. **編碼器選型與 CMAF 儲存成本**：
   - **(a)** 採**分層轉碼策略**：
     - **全部 500 支影片（100%）**：先轉 **H.264 (`yuv420p`)** 基礎 ABR 梯階當安全基底，保證舊手機、所有瀏覽器 99.9% 能播放，且轉碼成本最低。
     - **只有 10% 爆款熱門課（依播放量門檻動態觸發）**：再背景加轉 **H.265 / AV1**（例如高觀看數才值得花高昂編碼算力，換取省下 40%～60% CDN 出站頻寬費）；90% 長尾冷門課絕不盲目全轉 AV1。
     - 母檔則統一保存高畫質版於冷儲存（如 S3 Glacier / GCS Coldline），未來需要補轉新格式隨時重產。
   - **(b)** **CMAF（Common Media Application Format）** 把 HLS 與 DASH 的底層媒體切片統一成同一份 **fMP4（`.m4s` + `init.mp4`）**，只在上層分別產生兩份輕量的純文字清單（給 iOS 的 `.m3u8` 與給 Android/Web 的 `.mpd`）。好處是：不用再像過去同時存 `ts` 和 `m4s` 兩套重複影音檔，**儲存空間直接減半**；同時 iOS 與 Android 觀眾抓的都是同一組切片 URL，**CDN 邊緣快取不必存兩份、快取命中率明顯提高**。

3. **CDN 快取、防盜鏈與 Go/Docker 轉碼防護**：
   - **(a)**
     - **`.m4s` 切片（Immutable）**：設超長快取（如 `public, max-age=31536000, immutable`）。若誤設成不快取，所有流量直接打穿 Origin，頻寬費用爆炸且伺服器掛掉。
     - **直播 `.m3u8` 清單（Mutable）**：設極短快取（如 `max-age=1, s-maxage=1` 或 `no-cache`）。若誤設成超長快取，觀眾會一直拿到一開始那份舊清單，畫面永遠停在過去或播完幾片就卡住斷線。
   - **(b)**
     - **為何不逐片回源驗證 API**：每秒幾萬個切片請求全部打回後端與 DB，授權服務瞬間被打死且增加 RTT 延遲。
     - **為何 Signed Cookie 優於每片不同 Signed URL**：Signed URL 必須幫每一位會員動態改寫整份 `.m3u8`（無法共用清單快取），而且切片網址常帶不同 query string 參數，處理不當會破壞快取命中率；**Signed Cookie** 只需針對路徑前綴 `/course/123/*` 簽發一次，CDN Edge 本地驗簽、零回源，清單與切片都能保持最高共享快取率。
   - **(c)** 至少做好三道防護：
     1. **防惡意檔案／OOM**：先用 `ffprobe`（設逾時與上限）預檢解析度、幀率、時長與格式，拒絕 Pixel Bomb；並在容器層設定 `--memory` 限制與合理輸入佇列背壓。
     2. **防 CPU throttling 與執行緒暴衝**：依 Docker `cgroup` 配額顯式傳入 `-threads N`，避免 `libx264` 依宿主機核心數亂開執行緒互搶。
     3. **防卡死與殭屍程序**：在 Go 用 `exec.CommandContext(ctx, ...)` 配逾時取消、正確呼叫 `cmd.Wait()` 回收子程序（並確保容器內有 init / reaper），防止 FFmpeg hang 住或累積 zombie。
</details>
