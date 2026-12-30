# 第 117 堂：醫療影像系統底層（DICOM 檔案與網路協定、PACS、DICOMweb/WADO-RS、病理影像金字塔與 Tile Server）

> **整體架構定位**：這是進階第十組（115～120）的第三堂，橫跨**作業系統**（大檔案、mmap、page cache，第 5、6 堂）、**網路**（長連線協定、TLS、HTTP 快取，第 15、19 堂）、**資料庫**（索引與階層查詢，第 24 堂）和**平行運算**（平行切圖、批次轉檔）。你在 EBM Technologies 做了五年半的 DICOM 與病理影像 viewer，這堂把你每天碰的東西，從位元組一路講到雲端架構。

## 一、先建立心智模型：醫院裡的影像怎麼流動

一張 CT 從機器到醫師螢幕，中間會經過好幾個系統：

```mermaid
flowchart LR
  HIS["HIS/RIS<br/>開單、排程"] -->|"Modality Worklist<br/>C-FIND"| MOD["影像設備<br/>CT/MR/X 光"]
  MOD -->|"C-STORE"| PACS["PACS<br/>儲存與索引"]
  PACS -->|"C-FIND / C-MOVE"| WS["診斷工作站"]
  PACS -->|"DICOMweb<br/>QIDO/WADO-RS"| WEB["Web Viewer<br/>瀏覽器"]
  WS --> RPT["報告回寫 RIS"]
```

- **HIS/RIS**：醫院資訊系統與放射資訊系統，負責開單、排程、報告。
- **Modality**：CT、MR、超音波、數位 X 光等設備。它先向 RIS 查「今天要拍誰」（Worklist），拍完把影像送進 PACS。
- **PACS**（Picture Archiving and Communication System）：影像的儲存、索引與調閱中心。開源的有 **Orthanc**、**dcm4chee**。
- **Viewer**：傳統是安裝在工作站上的軟體，現在大多是瀏覽器（例如 OHIF、Cornerstone.js，或你做過的 Blazor + canvas viewer）。

整個流程的共同語言就是 **DICOM**（Digital Imaging and Communications in Medicine）。它同時是**檔案格式**也是**網路協定**。

## 二、DICOM 的資料模型：四層階層

DICOM 把影像組織成四層：

| 層級 | 意義 | 唯一識別 Tag |
|---|---|---|
| Patient 病人 | 一個人 | Patient ID `(0010,0020)` |
| Study 檢查 | 一次檢查，例如「胸部 CT」 | Study Instance UID `(0020,000D)` |
| Series 序列 | 一組影像，例如「肺窗、1mm 切片」 | Series Instance UID `(0020,000E)` |
| Instance 實例 | 一張影像或一個物件 | SOP Instance UID `(0008,0018)` |

UID 是像 `1.2.840.113619.2.55.3.604688119...` 這樣的點分數字字串，**全球唯一且不可變**。這個特性後面講快取時很重要：**同一個 UID 的內容永遠不會變**，改了就要發新的 UID。

一次胸部 CT 可能有 3 個 Series、每個 300～500 張切片。每張 512 × 512、16 位元，未壓縮約 512 KB，所以一次檢查就可能是 **200～300 MB**。這就是醫療影像系統一開始就得認真處理儲存和傳輸的原因。

## 三、DICOM 檔案格式：一串 Tag-Length-Value

一個 DICOM 檔案（標準第 10 部分，Part 10）長這樣：

```
[128 bytes 前導區 preamble，通常全 0]
[4 bytes "DICM" 魔術字]
[File Meta 資訊：Group 0002，固定用 Explicit VR Little Endian]
[資料集 Dataset：依 Transfer Syntax 編碼的一串資料元素]
  ... (0010,0010) PN "WANG^XIAOMING"
  ... (0028,0010) US 512        ← Rows
  ... (0028,0011) US 512        ← Columns
  ... (7FE0,0010) OW <像素資料>  ← Pixel Data，通常放最後
```

每個**資料元素**（Data Element）是：

- **Tag**：`(群組, 元素)` 兩個 16 位元數字，例如 `(0010,0010)` 是病人姓名。
- **VR**（Value Representation）：資料型別，例如 `PN` 人名、`DA` 日期、`US` 無號短整數、`UI` UID、`SQ` 巢狀序列。
- **長度**與**值**。

這基本上就是一個 **TLV 二進位格式**，和你看過的 Protobuf（第 22 堂）是同一類想法，只是早了二十幾年。

### Transfer Syntax：同一份資料，不同編碼

Transfer Syntax 決定三件事：VR 寫不寫在檔案裡（Implicit / Explicit）、位元組順序、像素要不要壓縮。常見的：

| Transfer Syntax | UID | 說明 |
|---|---|---|
| Implicit VR Little Endian | 1.2.840.10008.1.2 | 預設，所有系統都必須支援 |
| Explicit VR Little Endian | 1.2.840.10008.1.2.1 | 最常見的未壓縮格式 |
| JPEG Baseline | 1.2.840.10008.1.2.4.50 | 有損，8 位元 |
| JPEG-LS Lossless | 1.2.840.10008.1.2.4.80 | 無損，快 |
| JPEG 2000 Lossless | 1.2.840.10008.1.2.4.90 | 無損，壓縮率高但解碼慢 |
| RLE Lossless | 1.2.840.10008.1.2.5 | 簡單的游程編碼 |

**實務陷阱**：瀏覽器不會原生解 JPEG 2000 和 JPEG-LS，所以 Web viewer 要嘛在前端用 WebAssembly 解碼器，要嘛請伺服器先轉碼成瀏覽器看得懂的格式。

### 從像素到螢幕：Rescale 與 Window

CT 存的不是亮度，而是要換算成 **HU（Hounsfield Unit）**：

```
HU = 儲存值 × RescaleSlope(0028,1053) + RescaleIntercept(0028,1052)
```

常見設定是 Slope = 1、Intercept = −1024。水是 0 HU，空氣約 −1000，骨頭數百到上千。

人眼和螢幕只分得出約 256 階灰，但 CT 範圍有幾千 HU，所以要用**視窗**（Window Center / Width，`(0028,1050)`、`(0028,1051)`）挑一段放大顯示：

```
下界 = Center − Width/2，上界 = Center + Width/2
低於下界 → 全黑；高於上界 → 全白；中間線性對應 0～255
```

腦窗常用 L40/W80（只看 0～80 HU 的細微差異），肺窗常用 L−600/W1500。你在 canvas 上做的拖曳調窗，就是即時重算這個對應表（LUT）。

## 四、DICOM 網路協定：DIMSE

傳統 DICOM 網路通訊跑在 TCP 上（常用埠 104 或 11112），每個節點有一個 **AE Title**（Application Entity Title，最多 16 字元的名字）。流程：

1. **建立關聯（Association）**：用戶端送 A-ASSOCIATE-RQ，裡面列出「我想做哪些事（SOP Class，例如 CT Image Storage）以及我能用哪些 Transfer Syntax」，這叫 **Presentation Context**。伺服器逐一接受或拒絕。
2. **交換 DIMSE 指令**。
3. **釋放關聯**。

常用的 DIMSE 服務：

| 服務 | 作用 | 類比 |
|---|---|---|
| C-ECHO | 測通 | ping |
| C-STORE | 推一個 Instance 過去 | HTTP PUT |
| C-FIND | 依條件查詢 Patient/Study/Series | SELECT |
| C-MOVE | 請 PACS 把影像**送到某個 AE Title** | 「幫我寄給他」 |
| C-GET | 在同一條連線上把影像拉回來 | GET |

### C-MOVE 的經典坑

C-MOVE 的語意是「請你把這些影像送到 AE Title = VIEWER01」。PACS 會查自己的設定表，找到 VIEWER01 的 IP 與埠，**反過來主動開一條新連線**對它做 C-STORE。

```mermaid
sequenceDiagram
  participant V as Viewer（AE: VIEWER01）
  participant P as PACS
  V->>P: C-MOVE 請把 Study X 送到 VIEWER01
  Note over P: 查設定表：VIEWER01 = 10.0.0.5:11112
  P->>V: 新連線 C-STORE（一張一張送）
  P-->>V: C-MOVE 回應：完成 N 張、失敗 M 張
```

這在醫院內網沒問題，但放到雲端、NAT 或 Docker 裡就很痛：PACS 要能**主動連進**你的服務，還得事先登記 IP。這也是業界逐漸轉向 DICOMweb 的原因之一。

## 五、DICOMweb：把 DICOM 搬到 HTTP

DICOMweb 是 DICOM 標準中的 RESTful 服務，三個核心：

| 服務 | 對應 | 範例 |
|---|---|---|
| **QIDO-RS** 查詢 | C-FIND | `GET /studies?PatientID=123&StudyDate=20261201-20261231` |
| **WADO-RS** 取回 | C-GET | `GET /studies/{study}/series/{series}/instances/{inst}/frames/1` |
| **STOW-RS** 儲存 | C-STORE | `POST /studies`，內容是 `multipart/related; type="application/dicom"` |

查詢結果是 **DICOM JSON**，鍵是 8 位十六進位 Tag：

```json
{
  "00100010": { "vr": "PN", "Value": [ { "Alphabetic": "WANG^XIAOMING" } ] },
  "0020000D": { "vr": "UI", "Value": [ "1.2.840.113619.2.55.3.6046..." ] }
}
```

WADO-RS 很適合 Web viewer：

- 只拿**中繼資料**：`.../series/{uid}/metadata`，一次拿整個 Series 的所有 Tag，不用下載像素。
- 只拿**某一幀**：`.../frames/1`，可以用 `Accept` 指定要的編碼。
- 拿**已轉成圖片**的版本：`.../rendered`，伺服器套好視窗輸出 JPEG/PNG，手機上很好用。

**快取的關鍵**：因為 UID 不可變，`/frames/1` 的回應可以放心設 `Cache-Control: public, max-age=31536000, immutable`，交給 CDN 或瀏覽器快取。（但病人資料屬於敏感個資，若走公有 CDN 要注意存取控制，通常用 private 快取或簽名 URL。）

Google Cloud Healthcare API、Azure Health Data Services 都提供 DICOMweb 端點，Orthanc 也有 DICOMweb 外掛。

## 六、PACS 內部長什麼樣

拆開來，一個 PACS 就是你熟悉的三件事：

```mermaid
flowchart TB
  IN["DIMSE / STOW-RS 接收"] --> PARSE["解析 Tag<br/>抽出索引欄位"]
  PARSE --> DB[("索引資料庫<br/>Patient/Study/Series/Instance")]
  PARSE --> OBJ[("物件儲存<br/>原始 .dcm 檔")]
  Q["QIDO / C-FIND"] --> DB
  R["WADO / C-MOVE"] --> DB
  R --> OBJ
```

- **索引資料庫**：只存要查詢的 Tag（姓名、ID、日期、Modality、UID），四張表對應四層階層。PostgreSQL 就很適合，日期與 ID 欄位上建 B+Tree 索引（第 24 堂）。
- **物件儲存**：原始 .dcm 檔放在檔案系統或 S3/GCS（第 64 堂），路徑常用 UID 的雜湊。
- **分層儲存**：近三個月的熱資料放 SSD，舊資料移到便宜的冷儲存，法規通常要求保存很多年。

接收時要注意**冪等**：設備斷線重送同一個 SOP Instance UID 很常見，用 UID 當唯一鍵，重送就覆蓋或忽略，不能變成兩張。

## 七、病理影像：一張圖幾十 GB

數位病理掃描的是整張玻片（Whole Slide Image, WSI）。40 倍物鏡下約每像素 0.25 µm，一張玻片可能是 **100,000 × 80,000 像素**的 RGB 影像，未壓縮約 24 GB。沒有任何瀏覽器能直接開。

解法是**影像金字塔 + 切磚（tile）**：

```mermaid
flowchart TB
  L0["Level 0：原始解析度<br/>100000 × 80000，切成 256×256 磚"] --> L1["Level 1：縮小 2 倍<br/>50000 × 40000"]
  L1 --> L2["Level 2：縮小 4 倍"]
  L2 --> LN["……一直縮到一張磚放得下<br/>就是整張玻片的縮圖"]
```

- 每一層都切成固定大小的磚（常見 256 或 512 像素），各自用 JPEG 壓縮。
- 每縮小一層，面積變成 1/4，所以整座金字塔只比原圖多約 **1/3**（1 + 1/4 + 1/16 + … ≈ 4/3）。
- 使用者看到的畫面通常只需要**十幾到幾十塊磚**，不管原圖多大，每次互動的傳輸量都差不多。這和地圖服務（Google Maps）是同一個原理。

常見格式：Aperio **SVS**（基於 TIFF 的多層結構）、各廠牌的私有格式，以及標準化的 **DICOM WSI**（VL Whole Slide Microscopy Image，每一層是一個 Instance，裡面每一幀就是一塊磚）。開源函式庫 **OpenSlide** 可以讀多種廠牌格式。

### Tile Server 怎麼做

前端 viewer（例如 OpenSeadragon，或你自己的 canvas viewer）依目前的縮放與視窗算出需要哪幾塊磚，發出像這樣的請求：

```
GET /slides/{slideId}/tiles/{level}/{x}_{y}.jpg
```

伺服器端：

1. **算位置**：磚 (x, y) 在第 level 層的像素範圍是 `[x×256, (x+1)×256)`。
2. **讀取**：若檔案本身已是分磚的 TIFF 或 DICOM WSI，直接找到那塊磚的位元組偏移、**原樣回傳已壓縮的 JPEG**，不用解碼再編碼，CPU 幾乎不花。這就是零拷貝思路（第 104 堂）。用 `mmap` 或帶偏移的 `pread` 讀，讓 page cache 幫你快取熱門區域。
3. **快取**：磚的內容不會變，可以設長效快取；熱門玻片的低層級磚（縮圖附近）命中率非常高。
4. **預先產生 vs 即時產生**：預先把所有磚切好放物件儲存，伺服器最簡單，但儲存量大、上傳後要等；即時產生則只在被看到時才算，配合快取，冷門區域永遠不用算。

用 Go 寫的話，一個 HTTP handler 加上 `os.File.ReadAt` 就能做出最小版本；C# 可用 `MemoryMappedFile` 或 `FileStream` 搭配 `RandomAccess.Read`（.NET 6+）。

## 八、雲端與容器實務

- **Docker 部署 Orthanc**：一個容器就能跑起有 DICOMweb 的 PACS，資料目錄掛 volume，索引可以換成 PostgreSQL 外掛。
- **DIMSE 進雲端**：通常在醫院端放一台**閘道**（edge gateway），在內網用 DIMSE 收設備影像，再用 STOW-RS 經 HTTPS 往雲端推，避免把 104 埠直接暴露到網路上。
- **大檔上傳**：WSI 動輒數 GB，要用分段上傳（multipart upload）和斷點續傳，上傳完再丟佇列，由 worker **平行**產生金字塔（每一層、每一區可以分開算，是典型的 MapReduce 形狀，第 56 堂）。
- **去識別化**：研究或 AI 訓練用的資料要依 DICOM 的去識別化規範（PS3.15 附錄 E）移除或替換姓名、ID、日期等 Tag，並重新產生 UID；還要注意**燒在像素裡的文字**（例如超音波畫面上的病人姓名），Tag `(0028,0301) Burned In Annotation` 可以當線索，但不能完全依賴它。
- **稽核**：誰在什麼時間看了哪個病人的影像都要記錄，這和你在 LINE 平台做的 audit log 是同一件事。

## 九、和你的經驗連起來

- 你做過的 DICOM viewer：**解析 Tag → 套 Rescale → 套 Window LUT → 畫到 canvas**，這堂第三節就是它的理論基礎。多幀或大 Series 捲動時，「先拿 metadata、再按需求拿幀、預先載入前後幾張」就是 WADO-RS 的標準用法。
- 你做過的病理 viewer：**金字塔 + 磚 + 只載入可視區域**；若當時遇過「縮放時一片灰、磚慢慢出現」，瓶頸通常在磚的讀取延遲和快取，而不是前端繪製。
- .NET 生態有 **fo-dicom**（C# 的 DICOM 函式庫，支援 DIMSE 與檔案讀寫），Go 有 `github.com/suyashkumar/dicom`。

## 十、重點整理

- DICOM 同時是**檔案格式**（TLV：Tag + VR + 長度 + 值）和**網路協定**（DIMSE：C-ECHO/STORE/FIND/MOVE/GET）。
- 資料模型是 **Patient → Study → Series → Instance**，UID 全球唯一且**不可變**，因此可以放心長期快取。
- CT 顯示 = **儲存值 → HU（Slope/Intercept）→ 視窗（Center/Width）→ 0～255 灰階**。
- C-MOVE 需要 PACS **反向連線**到目的地，跨 NAT 或雲端時很難用；DICOMweb（QIDO/WADO/STOW-RS）走 HTTP，對 Web 與雲端友善。
- PACS = **索引資料庫 + 物件儲存 + 協定介面**，接收要以 SOP Instance UID 做冪等。
- 病理 WSI 用**金字塔 + 固定大小的磚**，傳輸量和原圖大小無關；Tile Server 盡量**原樣回傳已壓縮的磚**並加上快取。

## 十一、小測驗（答案將於下一堂開頭公布）

1. **算一算**：一張 CT 影像的某個像素儲存值是 1000，RescaleSlope = 1、RescaleIntercept = −1024。換算後是多少 HU？如果醫師用腦窗 L40/W80 觀看，這個像素在螢幕上會顯示成什麼顏色？改用 L−600/W1500 的肺窗呢？大約是多少灰階（0～255）？

2. **找原因**：你把 Web viewer 的後端搬到 Cloud Run，用 C-MOVE 向醫院的 PACS 調影像，在公司內網測試時正常，上雲之後 C-FIND 查得到病人，但 C-MOVE 一直失敗。說明可能的原因，並提出兩種改法。

3. **設計**：一張病理玻片是 80,000 × 60,000 像素，磚大小 256 × 256，每層縮小 2 倍直到整張圖放得進一塊磚。請算出：(a) Level 0 總共有幾塊磚？(b) 金字塔共有幾層？(c) 如果醫院每天上傳 500 張這樣的玻片，你會選擇「上傳後預先切好所有磚」還是「被看到時才即時產生」？說明你的取捨與快取策略。

<details><summary>參考答案</summary>

1. **HU = 儲存值 × Slope + Intercept = 1000 × 1 + (−1024) = −24 HU**（接近水與軟組織之間，例如脂肪和水的交界附近）。
   - **腦窗 L40/W80**：可見範圍是 40 − 40 = **0** 到 40 + 40 = **80** HU。−24 低於下限，所以直接被壓成**全黑（0）**。
   - **肺窗 L−600/W1500**：範圍是 −600 − 750 = **−1350** 到 −600 + 750 = **150** HU。灰階 ≈ (−24 − (−1350)) / 1500 × 255 = 1326 / 1500 × 255 ≈ **225**，是偏亮的灰白色。
   - 重點：同一個像素在不同窗下的顏色天差地遠，所以 viewer 一定要先換成 HU 再套窗，不能直接拿儲存值畫圖。

2. **原因**：C-MOVE 不是在同一條連線把影像傳回來，而是 PACS 依「Move Destination 的 AE Title」查自己的設定表，**主動開一條新連線**到目的地的 IP:Port 去 C-STORE。上雲之後：(a) Cloud Run 沒有固定的對外可連 IP，也不能監聽任意 TCP 埠（只接 HTTP/gRPC 經過它的前端），PACS 根本連不回來；(b) 醫院防火牆或 NAT 擋住對外的 104 埠，或 PACS 的 AE 設定表裡沒有你的新 AE Title／IP。C-FIND 能成功，是因為它只在你主動開的那條連線上回傳結果。
   **改法**（任選兩種）：
   - 改用 **DICOMweb（QIDO-RS / WADO-RS）**：在醫院端的 PACS（例如 Orthanc 外掛或廠商的 DICOMweb 介面）走 HTTPS，由雲端主動拉，完全不需要反向連線。
   - 在醫院內網放一台 **edge gateway**：在內網用 C-MOVE 把影像收進閘道，再由閘道用 STOW-RS 經 HTTPS 往雲端推。
   - 改用 **C-GET**：影像在同一條連線上回傳，不需要 PACS 反向連線（但要 PACS 支援）。
   - 用 **VPN / Cloud VPN + 有固定內網 IP 的 VM 或 GKE 服務**當 C-STORE SCP，並在 PACS 登記它的 AE Title、IP、Port（Cloud Run 本身不適合當 SCP）。

3. **(a)** 寬方向 ⌈80000 / 256⌉ = **313**（256 × 312 = 79,872 不夠），高方向 ⌈60000 / 256⌉ = **235**（256 × 234 = 59,904 不夠），Level 0 共 313 × 235 = **73,555 塊磚**。
   **(b)** 每層除以 2，直到長邊 ≤ 256：80000 / 2^k ≤ 256 → 2^k ≥ 312.5 → k = 9。所以 Level 0～9 共 **10 層**（Level 9 約 157 × 118 像素，一塊磚放得下）。
   **(c)** 全部層加起來約為 Level 0 的 4/3 倍，約 **9.8 萬塊磚／張**，一天 500 張約 **4,900 萬塊**。若每塊磚存成獨立物件，物件數與請求費用會爆炸。
   建議的折衷：**上傳後用 worker 平行轉成一個「已分磚的金字塔檔」**（pyramidal tiled TIFF 或 DICOM WSI），每張玻片只有一個檔、不是十萬個小檔；伺服器依偏移**原樣讀出壓縮好的磚**（第 7 節），不需要即時解碼重編碼。快取策略：低解析度層（Level 5～9，磚數少、每次開片都會看）預熱進記憶體或 CDN；高解析度層按需讀取，用 LRU 快取加長效 `Cache-Control: immutable`（UID 不變、內容不變）。若上傳量暴增或很多玻片一輩子只看一次，可以只預先產生低層級、高層級在第一次被看時才產生並快取，把運算成本移到真正需要的時候。

</details>
