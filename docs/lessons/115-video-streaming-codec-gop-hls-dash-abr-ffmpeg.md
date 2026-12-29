# 第 115 堂：影音串流與編解碼底層（H.264/HEVC/AV1、GOP、HLS/DASH、ABR、FFmpeg 管線）

> **整體架構定位**：這是進階第十組（115～120）的第一堂，橫跨**平行運算**（編碼器大量用 SIMD、GPU，第 54、55 堂）與**網路**（TCP 壅塞控制、QUIC、CDN，第 16、17、21 堂）。你做過的 ByteDance 短轉長影片管線、醫療影像 viewer，底下跑的都是這一套。

## 一、為什麼影片一定要壓縮？先算一筆帳

一部 1080p、30 fps、8-bit、YUV 4:2:0 的原始影片：

- 一格畫面：1920 × 1080 × 1.5 bytes ≈ **3.1 MB**
- 一秒 30 格：≈ **93 MB/s ≈ 746 Mbps**
- 一部 10 分鐘的影片：≈ **56 GB**

可是 YouTube 播 1080p 通常只要幾 Mbps。也就是說，編碼器要把資料壓到原本的**一百多分之一**，而且人眼看起來差不多。它靠的是三種「重複」：

1. **空間重複**：同一格裡，天空的一大片藍色彼此很像。
2. **時間重複**：相鄰兩格之間，99% 的內容只是稍微移動。
3. **感知重複**：人眼對亮度敏感、對色彩細節不敏感，對高頻細節也不敏感。

> **YUV 4:2:0** 就是利用第 3 點：亮度 Y 保留全解析度，兩個色度 U/V 長寬各砍一半，資料量直接剩一半（3 → 1.5 bytes/像素）。

## 二、編碼器的核心管線

H.264、HEVC、AV1 名字不同，骨架幾乎一樣，都是「**預測 → 算殘差 → 轉換 → 量化 → 熵編碼**」：

```mermaid
flowchart LR
  A[原始畫面] --> B[切成區塊<br/>H.264 16x16 巨集區塊<br/>HEVC CTU 最大 64x64<br/>AV1 超級區塊最大 128x128]
  B --> C{預測}
  C -->|Intra 幀內| D[用同一格<br/>鄰近像素猜]
  C -->|Inter 幀間| E[運動估計<br/>從參考幀找相似區塊<br/>記下運動向量 MV]
  D --> F[殘差 = 實際 - 預測]
  E --> F
  F --> G[整數 DCT 類轉換<br/>能量集中到低頻]
  G --> H[量化 QP<br/>唯一會失真的步驟]
  H --> I[熵編碼<br/>CAVLC / CABAC]
  I --> J[位元流]
```

逐步白話：

- **預測**：與其存整塊像素，不如存「怎麼猜」加上「猜錯多少」。幀間預測會說「這塊跟上一格往右 3 像素那塊幾乎一樣」，只存一個運動向量。**運動估計**是編碼最吃 CPU 的部分，這就是第 54 堂講的 SIMD 主戰場：x264 的手寫組語大量用 SAD（絕對差之和）向量指令。
- **轉換**：殘差做類似 DCT 的轉換後，大部分能量集中在少數低頻係數，高頻多半接近 0。
- **量化**：把係數除以一個步長再取整。**QP（量化參數）越大，丟越多細節，檔案越小**。這是整條管線**唯一不可逆**的步驟。
- **熵編碼**：把一堆 0 和小數字用更短的位元表示。H.264 的 CABAC 比 CAVLC 省約 10～15% 位元，但難平行化，解碼也比較慢。

解碼器做的就是反方向：熵解碼 → 反量化 → 反轉換 → 加回預測。

## 三、I / P / B 幀與 GOP

| 幀型 | 參考誰 | 大小 | 特性 |
|---|---|---|---|
| **I 幀** | 不參考別人（只用幀內預測） | 最大 | 可以從這裡開始解碼；**IDR** 是會清空參考清單的 I 幀 |
| **P 幀** | 參考前面的幀 | 中 | 前面壞了它也跟著壞 |
| **B 幀** | 參考前面**和後面**的幀 | 最小 | 解碼順序 ≠ 顯示順序 |

**GOP（Group of Pictures）** 是兩個 I 幀之間的那一串，例如 `I B B P B B P ... I`。

```mermaid
flowchart LR
  I1[I] --> P1[P] --> P2[P] --> I2[I 下一個 GOP]
  I1 -.-> B1[B]
  P1 -.-> B1
  P1 -.-> B2[B]
  P2 -.-> B2
```

**B 幀帶來 PTS 和 DTS 的區別**：顯示順序是 I B B P，但 B 需要 P 先解出來，所以位元流裡的順序是 I P B B。

- **DTS（Decode Timestamp）**：什麼時候解碼
- **PTS（Presentation Timestamp）**：什麼時候顯示

你用 FFmpeg 剪片時看到「Non-monotonous DTS」警告，就是這兩個時間軸被弄亂了。

**GOP 長度的取捨**：

- **長 GOP**（例如 10 秒）：I 幀少、壓縮率高；但拖動進度條要從前一個 I 幀開始解碼，seek 慢，丟一個封包會錯很久。
- **短 GOP**（例如 2 秒）：seek 快、串流切畫質快；但檔案大一些。
- 串流服務通常讓 **GOP = 分段長度（或它的整數因數）**，原因在第五節。

## 四、Codec 與 Container：最常搞混的兩件事

- **Codec（編解碼器）**：怎麼壓縮畫面，例如 H.264、HEVC、AV1、VP9；音訊有 AAC、Opus。
- **Container（容器）**：怎麼把視訊流、音訊流、字幕、時間戳記、索引裝成一個檔，例如 MP4（ISO BMFF）、MKV、MPEG-TS、WebM。

同一段 H.264 可以裝在 MP4 也可以裝在 MKV，**換容器不用重新編碼**（`-c copy`，幾秒完成且畫質不變）。

**MP4 的 moov 陷阱**：MP4 的索引（moov box）預設寫在檔尾。網頁播放器下載前面的資料後，還要再去拿檔尾才能開始播。加上 `-movflags +faststart` 把 moov 移到檔頭，就能邊下載邊播。

### 三代 codec 比較

| | H.264/AVC（2003） | HEVC/H.265（2013） | AV1（2018） |
|---|---|---|---|
| 同畫質位元率 | 基準 | 約省 40～50% | 再比 HEVC 省約 20～30% |
| 編碼成本 | 低 | 中高 | 高（軟體編碼很慢） |
| 相容性 | 幾乎所有裝置 | Apple 生態好，瀏覽器支援不一 | 新 Android、Chrome、新 GPU |
| 授權 | 專利池，相對單純 | 多個專利池，授權複雜 | AOMedia 推動、免權利金 |

**實務建議**：要「到處都能播」，就用 H.264 + AAC 的 MP4。量大到頻寬費很高時（例如 YouTube、Netflix），才值得多花編碼算力去做 AV1，因為**編碼只做一次，頻寬每播一次就付一次**。

## 五、HLS 與 DASH：把一部影片切成小段

一個 2 GB 的 MP4 直接放在 CDN 上當然能播，但有三個問題：網路變慢時沒辦法降畫質；拖動進度條需要 Range 請求；直播根本沒有「完整檔案」可以放。

解法是 **HTTP 自適應串流**：把影片**轉成多種畫質**，每種再**切成 2～6 秒的小段**，用一份清單描述它們。

```mermaid
flowchart TB
  M[master.m3u8<br/>列出所有畫質] --> V1[1080p.m3u8<br/>5 Mbps]
  M --> V2[720p.m3u8<br/>2.8 Mbps]
  M --> V3[480p.m3u8<br/>1.2 Mbps]
  V1 --> S1[seg_000.m4s<br/>seg_001.m4s ...]
  V2 --> S2[seg_000.m4s<br/>seg_001.m4s ...]
  V3 --> S3[seg_000.m4s<br/>seg_001.m4s ...]
```

- **HLS**（Apple）：清單是文字檔 `.m3u8`，分段早期是 MPEG-TS，現在多用 fMP4。
- **DASH**（MPEG 標準）：清單是 XML 檔 `.mpd`。
- **CMAF**：讓 HLS 和 DASH 共用同一批 fMP4 分段，只要準備兩份清單，CDN 快取不用存兩份。

一份簡化的 master playlist：

```
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080,CODECS="avc1.640028,mp4a.40.2"
1080p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2800000,RESOLUTION=1280x720,CODECS="avc1.64001f,mp4a.40.2"
720p/index.m3u8
```

**關鍵約束：每個分段都必須從關鍵幀（IDR）開始，而且所有畫質的分段邊界要對齊。** 否則播放器從 720p 切到 1080p 時，新分段的第一格是 P 幀，沒有參考幀可以解，就會花屏。所以轉檔時要固定 GOP、關掉場景切換自動插 I 幀（後面 FFmpeg 範例會示範）。

**為什麼用 HTTP 而不是專用協定？** 因為分段就是普通靜態檔案，可以直接放在 S3/GCS（第 64 堂）後面接 CDN，享受第 62 堂的一致性雜湊快取和全球節點。HTTP/3（第 17 堂）在行動網路掉包時還能避免 TCP 的隊頭阻塞。

## 六、ABR：播放器怎麼決定下一段要哪種畫質？

ABR（Adaptive Bitrate）邏輯在**用戶端**，伺服器完全不管。常見三派：

1. **吞吐量導向**：量最近幾段的下載速度，挑「略低於它」的畫質。問題是網速估計很吵，畫質會一直跳。
2. **緩衝區導向**（如 BBA）：看緩衝區還剩幾秒。剩很多就大膽選高畫質，快見底就降到最低，先保住不卡。
3. **混合 / 最佳化**（如 BOLA、MPC）：把「畫質、卡頓、切換次數」寫成目標函數求最佳解。hls.js、dash.js、ExoPlayer 都有實作。

這跟第 16 堂 TCP 壅塞控制是同一種思路：**在看不清楚的網路上，用回饋控制去逼近可用頻寬**。只是 TCP 管的是一條連線，ABR 管的是使用者體驗。

**延遲從哪來？** 傳統 HLS 要先緩衝約 3 個分段，6 秒分段就有 15～30 秒的直播延遲。降低延遲的做法：

- **LL-HLS / LL-DASH**：把分段再切成更小的部分分段（約 0.2～1 秒），邊產生邊送，延遲可壓到 2～5 秒。
- **WebRTC**：走 UDP、低於 1 秒，適合視訊會議和互動直播，但很難大規模用 CDN 擴展。
- **RTMP**：現在多半只用在推流端（OBS → 伺服器），播放端已經被 HLS/DASH 取代。

## 七、FFmpeg 管線：所有影音工具背後的引擎

FFmpeg 內部就是一條很清楚的管線：

```mermaid
flowchart LR
  A[輸入檔 / 串流] --> B[Demux 解封裝<br/>libavformat]
  B --> C[Decode 解碼<br/>libavcodec]
  C --> D[Filter 濾鏡<br/>libavfilter<br/>scale / crop / overlay / fps]
  D --> E[Encode 編碼<br/>libx264 / libsvtav1 / NVENC]
  E --> F[Mux 封裝<br/>MP4 / HLS / DASH]
```

`-c copy` 就是跳過中間三步，只做 demux → mux，所以非常快。

### 常用指令與背後的意義

```bash
# 1. 重新編碼：CRF 是「固定品質」，數字越小越清晰（x264 預設 23，範圍 0~51）
ffmpeg -i in.mov -c:v libx264 -preset medium -crf 23 \
       -c:a aac -b:a 128k -movflags +faststart out.mp4

# 2. 只換容器，不重新編碼（幾秒完成、畫質不變）
ffmpeg -i in.mkv -c copy out.mp4

# 3. 快速剪片：-ss 放在 -i 前面是快速 seek
#    搭配 -c copy 時只能從關鍵幀切，開頭可能多出幾秒或畫面凍住
ffmpeg -ss 00:01:00 -i in.mp4 -t 30 -c copy clip.mp4

# 4. 轉成 HLS：24 fps、每段 2 秒 → GOP 固定 48 幀，關掉場景切換自動插 I 幀
ffmpeg -i in.mp4 -c:v libx264 -crf 22 -g 48 -keyint_min 48 -sc_threshold 0 \
       -c:a aac -f hls -hls_time 2 -hls_playlist_type vod \
       -hls_segment_type fmp4 out/index.m3u8
```

**位元率控制三種模式**：

- **CRF / 固定品質**：適合點播、存檔，檔案大小不固定。
- **CBR / 固定位元率**：適合直播推流，頻寬可預測，但簡單畫面會浪費位元。
- **Capped CRF / VBV**（`-crf 23 -maxrate 5M -bufsize 10M`）：品質導向但設上限，ABR 階梯最常用。

**硬體編碼**：NVIDIA NVENC、Intel QSV、Apple VideoToolbox（你的 MacBook 可以用 `-c:v h264_videotoolbox`）。比軟體編碼快好幾倍，但同位元率下畫質通常略差，適合直播和大量預覽轉檔。

## 八、連結到你的實務

### 1. 在 Go 裡安全呼叫 FFmpeg（短轉長影片管線）

```go
func transcode(ctx context.Context, in, out string) error {
    ctx, cancel := context.WithTimeout(ctx, 10*time.Minute) // 壞檔可能讓 ffmpeg 卡住
    defer cancel()
    cmd := exec.CommandContext(ctx, "ffmpeg",
        "-hide_banner", "-nostdin", "-y",
        "-i", in, // 參數分開傳，不要拼字串丟給 shell，避免指令注入
        "-c:v", "libx264", "-crf", "23", "-preset", "veryfast",
        "-c:a", "aac", "-movflags", "+faststart", out)
    var stderr bytes.Buffer
    cmd.Stderr = &stderr // ffmpeg 的進度和錯誤都寫在 stderr
    if err := cmd.Run(); err != nil {
        return fmt.Errorf("ffmpeg: %w: %s", err, tail(stderr.String(), 2000))
    }
    return nil
}
```

架構重點（連到第 59、60 堂）：上傳到物件儲存 → 發一個任務到佇列 → worker 轉檔 → 結果寫回物件儲存，並更新資料庫狀態。任務要**冪等**（輸出路徑用輸入的雜湊值命名，重跑會覆蓋同一個檔），失敗了可以重試，重試多次仍失敗就進死信佇列。

把多段素材接成長片時，如果每段的解析度、fps、codec 參數都一樣，就可以用 concat demuxer 加 `-c copy`，快好幾十倍；只要有一段不一樣，就得用 concat filter 重新編碼。

### 2. Docker 與雲端

- 映像檔可以用帶 ffmpeg 的基底映像，或用靜態編譯的 ffmpeg binary。注意授權：libx264 是 GPL，商用散布時要留意。
- Cloud Run 適合短片轉檔；長片可以用 Cloud Run Jobs，或先切成多段**平行轉檔再合併**（這就是第 56 堂的 MapReduce 思路，前提是分段點落在關鍵幀上）。
- 轉檔是 CPU 密集工作。x264 會吃滿所有核心，在 cgroup 限制 CPU 的容器裡（第 12 堂）要設 `-threads`，不然會因為 CPU 被節流而變慢。

### 3. 和醫療影像的關係（預告第 117 堂）

DICOM 也能把超音波、內視鏡的動態影像用 MPEG-2、H.264、HEVC 的 transfer syntax 包起來。你在 EBM 做 viewer 時碰到的「多幀影像要不要轉成串流格式」，背後就是本堂這些取捨：要逐格精準存取，還是要省頻寬。

## 九、重點整理

- 影片壓縮 = **預測 + 轉換 + 量化 + 熵編碼**，只有量化會失真。
- I/P/B 幀決定壓縮率和容錯力；B 幀讓 **DTS ≠ PTS**。
- **Codec ≠ Container**：換容器用 `-c copy`，換 codec 才要重新編碼。
- HLS/DASH 把影片切成**多畫質、對齊關鍵幀**的小段，用一般 HTTP 和 CDN 傳送；ABR 在用戶端決定畫質。
- FFmpeg = demux → decode → filter → encode → mux；在 Go 裡呼叫時要設逾時、參數分開傳、保留 stderr。

## 十、小測驗（答案將於下一堂開頭公布）

1. **找 bug**：你用這個指令把 1080p 和 720p 轉成 HLS 給同一個播放器：
   `ffmpeg -i in.mp4 -c:v libx264 -crf 23 -f hls -hls_time 4 out.m3u8`（兩種畫質各跑一次）。使用者回報「網路一變化，畫面就花屏或卡一下」，而且分段長短不一。可能原因是什麼？怎麼修？

2. **算一算、做決策**：你的平台每月播放 50 萬小時的 1080p 影片，目前用 H.264，平均 5 Mbps。如果改成 AV1 能在同畫質下省 40% 位元率，每月大約省多少 TB 流量？要不要全面改用 AV1？說說除了流量費以外你會考慮的兩個因素。

3. **設計**：你要讓短轉長影片管線支援「客戶上傳 30 分鐘素材 → 5 分鐘內可以開始線上預覽」。說明你會怎麼設計轉檔流程（提示：分段、平行、先出低畫質），以及如何確保重試不會產生重複或損壞的輸出。

<details><summary>參考答案</summary>

1. **原因**：(a) 沒有固定 GOP。x264 預設 keyint 是 250，而且會在場景切換時自動插 I 幀，所以 HLS muxer 只能在關鍵幀切段，分段長短不一；(b) 兩種畫質各自決定關鍵幀位置，**分段邊界沒有對齊**，播放器切換畫質時新分段的開頭不一定能獨立解碼，或時間軸對不上，就會花屏或卡頓。**修法**：固定 GOP 等於分段長度乘上 fps，例如 30 fps、4 秒就是 `-g 120 -keyint_min 120 -sc_threshold 0`（或用 `-force_key_frames "expr:gte(t,n_forced*4)"`）；兩種畫質用同一組參數，最好在**同一個 ffmpeg 指令**裡用 `-var_stream_map` 一起輸出並產生 master playlist；同時加上 `-maxrate`/`-bufsize`，讓每種畫質的位元率穩定，BANDWIDTH 標示才準確。

2. **計算**：50 萬小時 × 3600 秒 × 5 Mbps = 9 × 10^15 bits ≈ 1.125 × 10^15 bytes ≈ **1,125 TB/月**；省 40% ≈ **450 TB/月**。**要考慮的因素**（任選兩個）：(a) **用戶端相容性**：舊手機、舊瀏覽器、智慧電視沒有 AV1 硬體解碼，軟體解碼會耗電、發燙，所以仍要保留 H.264 備援版本，儲存量反而增加；(b) **編碼成本**：AV1 軟體編碼比 x264 慢很多，要更多 CPU 或專用硬體；(c) **長尾效應**：只有熱門影片值得轉 AV1，冷門影片播放次數少，編碼成本回不了本；常見做法是依觀看次數決定，先只為熱門影片產生 AV1。結論：**不全面改，按熱度和裝置分層導入**，播放器依 `CODECS` 屬性和裝置能力選擇。

3. **設計重點**：(a) 上傳完先用 `-c copy` 快速探測和切段，或直接依關鍵幀把素材切成數十段；(b) 每段丟進佇列，由多個 worker **平行**轉檔（MapReduce 思路），**先產出 480p/720p 的低畫質 HLS**，第一批分段完成就寫出 playlist（可先用 EVENT 類型，邊產生邊附加），使用者幾分鐘內就能開始預覽，高畫質在背景補上；(c) 冪等：每段的輸出路徑由「素材雜湊 + 段號 + 畫質設定」決定；先寫到暫存路徑，完成並驗證（ffprobe 檢查時長、可解碼）後才**原子性 rename 或 copy** 到正式路徑；資料庫用段號當唯一鍵記錄狀態，重試只會覆蓋同一個位置，playlist 只列出已驗證完成的分段；(d) 每段設逾時，失敗重試有上限，超過就進死信佇列並通知；全部完成後才把狀態改成 ready，並寫出最終的 VOD playlist（加 `#EXT-X-ENDLIST`）。

</details>
