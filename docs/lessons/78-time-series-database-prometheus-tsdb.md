# 第 78 堂：時序資料庫（Prometheus TSDB、壓縮）

> 位置：**進階主題第三組的最後一堂**，屬於「資料庫系統」，但用到很多前面學過的東西：頁與 heap file（第 23 堂）、B+Tree（第 24 堂）、LSM-Tree 與 compaction（第 25 堂）、WAL（第 26 堂）、mmap（第 5 堂）、物件儲存（第 64 堂）、OpenTelemetry（第 67 堂）。這堂回答一個問題：**每秒幾十萬個「時間點 + 數字」湧進來，要存好幾週還要秒查，資料庫要長成什麼樣子？**

## 0. 先公布第 77 堂測驗答案（重點版）

1. **Token bucket（rate 100/s、capacity 500）閒置後湧入 800**：(a) 桶早已補滿 500，先放行 500，這 1 秒內再補約 100，所以大約放行 **600 個**，其餘約 200 個回 429 或排隊。(b) 不要突發就改用 **leaky bucket**（固定速率流出），或把 token bucket 的 **capacity 調成 1**（或很小）。
2. **Go 重試「建立訂單」的五個問題**：非冪等 POST 盲目重試會重複下單（加 `Idempotency-Key`、下游唯一約束去重）；`err == nil` 不代表成功，要看狀態碼，只重試連線錯誤、超時、503、429；固定 1 秒沒有抖動（改指數退避 + full jitter，遵守 `Retry-After`）；沒有逾時和 `context`（設好 `http.Client.Timeout`、用 `NewRequestWithContext`、`select` 等 `ctx.Done()`）；沒關 `resp.Body`、沒有重試預算或熔斷，故障時負載放大 5 倍。
3. **推薦服務慢拖垮整頁**：(a) 三個呼叫共用連線池、執行緒池或並發上限，依 Little's Law，延遲變 100 多倍時卡住的並發也暴增，資源被推薦吃光，庫存和價格排不到。(b) **艙壁**（每個下游獨立連線池或 semaphore）+ **每次呼叫的逾時**（推薦設 200ms 左右）+ **熔斷器** + **降級**（推薦失敗就回熱門商品或空清單），三個呼叫並行發出，整頁用一個總 deadline。

（完整答案在第 77 堂檔尾。）

## 1. 時序資料長什麼樣子

你在 Docker 裡跑的每個服務，Prometheus 每 15 秒來抓一次指標（scrape）。抓到的東西長這樣：

~~~text
http_requests_total{method="GET", path="/api/orders", status="200"}  1027  @1734325200
http_requests_total{method="GET", path="/api/orders", status="500"}     3  @1734325200
process_resident_memory_bytes{job="order-api", instance="10.0.0.5:8080"}  2.1e8  @1734325200
~~~

拆開來看：

| 部分 | 例子 | 意思 |
|---|---|---|
| 指標名稱 | `http_requests_total` | 量的是什麼 |
| 標籤 labels | `method="GET", status="200"` | 哪一種、從哪來 |
| 樣本 sample | `(時間戳, float64 值)` | 某個時間點的數字 |

**指標名稱 + 一組標籤 = 一條 series（序列）**。標籤只要有一個值不同，就是另一條 series。每條 series 就是一條不斷往後長的 `(時間, 值)` 串列。

這種資料有幾個很特別的性質：

1. **幾乎只有追加**：新資料永遠是「現在」，很少改舊資料，也幾乎不刪單筆（整段過期才刪）。
2. **寫入量巨大**：1,000 個 Pod × 每個 1,000 條 series ÷ 15 秒 ≈ **每秒 6.7 萬個樣本**，24 小時不停。
3. **查詢以「時間範圍 + 標籤篩選 + 聚合」為主**：例如「過去 1 小時，order-api 所有 Pod 的 5xx 比例」，很少問單一個點。
4. **越新的資料越常被查**：dashboard 和告警幾乎只看最近幾小時。
5. **相鄰的點很像**：時間間隔幾乎固定，數值變化很小。這一點是壓縮的關鍵。

### 為什麼不直接用 PostgreSQL 一列一點？

想像一張表 `samples(series_id, ts, value)`，加一個 `(series_id, ts)` 的 B+Tree 索引：

- **每點太大**：一列光是 tuple header 就約 23 bytes，加上欄位和索引項，一個樣本動輒 50~70 bytes。真正的資訊只有 16 bytes（8 bytes 時間 + 8 bytes 值）。
- **寫入放大**：每秒 6.7 萬次插入，每次都要寫 heap、寫索引頁、寫 WAL（第 23、24、26 堂）。
- **刪過期資料很痛**：`DELETE WHERE ts < ...` 刪幾億列，產生大量 dead tuple 要 VACUUM（第 31、72 堂）。

時序資料庫的設計，就是針對上面五個性質，把這三個痛點一個一個解掉。

## 2. Prometheus TSDB 的整體架構

~~~mermaid
flowchart LR
  S[Scrape 抓指標] --> W[WAL 預寫日誌]
  S --> H[Head block 記憶體]
  H --> M[已寫滿的 chunk 用 mmap 放磁碟]
  H -->|每 2 小時切一次| B1[Block 2h]
  B1 --> C[Compaction 合併]
  C --> B2[Block 數天]
  B2 -->|超過保留期| D[整個目錄刪掉]
~~~

### (1) Head block：最近的資料在記憶體

最近約 2~3 小時的資料放在記憶體裡的 **head block**。每條 series 有自己的 **chunk**（一小段壓縮過的樣本，最多約 120 個點，15 秒抓一次就是 30 分鐘）。

- 正在寫的 chunk 在記憶體裡持續追加。
- 寫滿的 chunk 會寫到磁碟上的 `chunks_head/`，再用 **mmap**（第 5 堂）映射回來，記憶體裡只留一個參照，要用時再讓 page cache 載入。這樣 head 的記憶體用量就不會跟著資料量一直漲。

### (2) WAL：當機也不丟

樣本進記憶體之前，先寫一份到 `wal/` 目錄，每 128MB 一個 segment。Prometheus 重啟時重播 WAL，把 head 恢復回來。這和第 26 堂資料庫的 WAL 是同一個想法：**先寫日誌，再改記憶體裡的狀態**。

### (3) 持久化 block：每 2 小時一個目錄

head 裡的資料滿 2 小時，就被切出來寫成一個不可變的 **block**：

~~~text
data/
├── 01JF3K8Z.../            ← 一個 block（ULID 命名，可按時間排序）
│   ├── meta.json           ← 時間範圍、樣本數、series 數、compaction 層級
│   ├── index               ← 倒排索引：標籤 → series（第 4 節）
│   ├── chunks/000001       ← 所有 series 的壓縮 chunk，最多 512MB 一個檔
│   └── tombstones          ← 刪除標記（不會真的去改 chunk）
├── chunks_head/            ← head 寫滿的 chunk（mmap）
└── wal/                    ← 預寫日誌
~~~

### (4) Compaction：像 LSM-Tree 一樣合併

小 block 太多，查詢要開很多檔案，所以背景會把相鄰的 block 合併成更大的：2h → 6h → 18h → 54h ……，最大到 31 天或保留期的 10%（取較小的）。合併時順便套用 tombstones，真正移除被刪的資料。

這跟第 25 堂的 **LSM-Tree** 很像：**寫入只追加，產生不可變的檔案，背景再合併**。差別是 TSDB 的資料天生就按時間切好，所以合併規則簡單得多。

### (5) 過期刪除：直接刪目錄

保留期（預設 15 天）到了，整個 block 目錄直接 `rm -rf`，沒有 VACUUM，也沒有碎片。這就是第 1 節第三個痛點的解法：**按時間分區，過期就整塊丟掉**。PostgreSQL 世界的對應做法是按時間做 partition，然後 `DROP PARTITION`（TimescaleDB 自動幫你做）。

## 3. 壓縮：把 16 bytes 擠成大約 1.3 bytes

Prometheus 的 chunk 編碼來自 Facebook 2015 年的 **Gorilla** 論文。核心想法：**相鄰的點很像，所以只存「跟上一個點差多少」**。

### 時間戳：delta-of-delta（差值的差值）

假設每 15 秒抓一次：

| 樣本 | 時間戳 | delta（和前一個差） | delta-of-delta（和前一個 delta 差） |
|---|---|---|---|
| 1 | 1000 | - | -（完整存起來） |
| 2 | 1015 | 15 | -（存第一個 delta） |
| 3 | 1030 | 15 | **0** |
| 4 | 1045 | 15 | **0** |
| 5 | 1061 | 16 | **1** |
| 6 | 1076 | 15 | **-1** |

抓取間隔很規律，所以 delta-of-delta 幾乎都是 0。編碼用**可變長度**：

| delta-of-delta | 編碼（Gorilla 論文） | 位元數 |
|---|---|---|
| 0 | `0` | **1 bit** |
| -63 ~ 64 | `10` + 7 bits | 9 bits |
| -255 ~ 256 | `110` + 9 bits | 12 bits |
| -2047 ~ 2048 | `1110` + 12 bits | 16 bits |
| 其他 | `1111` + 32 bits | 36 bits |

（Prometheus 用毫秒時間戳，所以範圍改成 14、17、20 bits，概念一樣。）一個本來要 64 bits 的時間戳，大部分只要 **1 bit**。

### 數值：和前一個值做 XOR

浮點數不能直接相減（會有精度問題），所以 Gorilla 用 **XOR**：把這次的 64 bits 和上次的 64 bits 做 XOR。

- **值一樣**（例如 gauge 一直是 42.0）：XOR 結果全是 0，只寫 `0`，**1 bit**。
- **值不一樣**：XOR 後通常只有中間一小段是 1，前後都是 0。只存「前面幾個 0、中間有效位元多長、有效位元本身」。

實際算一次，12.0 變成 24.0：

~~~text
12.0 = 0x4028000000000000
24.0 = 0x4038000000000000
XOR  = 0x0010000000000000
     = 前面 11 個 0，中間 1 個有效位元，後面 52 個 0
~~~

編碼：控制位 `11` + 5 bits 寫「前導 0 個數 = 11」+ 6 bits 寫「有效位元長度 = 1」+ 1 bit 有效位元 = **14 bits**。如果下一個 XOR 的有效位元剛好落在同一個區間，連長度都不用重寫（控制位 `10`），更省。

Gorilla 論文在 Facebook 實際資料上量到**平均每個樣本約 1.37 bytes**，Prometheus 官方也說大約 1~2 bytes。原本 16 bytes，**壓縮約 10 倍**。

這也解釋了為什麼 chunk 只放約 120 個點：這種編碼必須**從頭依序解碼**，沒辦法跳到中間。chunk 小，查一小段時間就不用解一大堆。

> 和第 54 堂 SIMD 對照：這種 bit 級的可變長度編碼很難向量化。ClickHouse 這類欄式資料庫則選了另一條路（Delta、DoubleDelta、Gorilla codec 再加 LZ4/ZSTD），批次解壓更快。

## 4. 倒排索引：用標籤找 series

查詢 `http_requests_total{job="order-api", status=~"5.."}` 時，第一步不是讀資料，而是**找出符合條件的 series 有哪些**。這靠每個 block 裡的 `index` 檔，結構就是搜尋引擎在用的**倒排索引（inverted index）**：

~~~text
__name__="http_requests_total" → [1, 2, 3, 5, 8, 9]
job="order-api"                → [2, 3, 5, 7]
status="200"                   → [1, 2, 9]
status="500"                   → [3, 5]
status="503"                   → [8]
~~~

每個「標籤=值」對應一串**排序好的 series ID**，叫 **postings list**。查詢就是做集合運算：

1. `status=~"5.."` → 先在標籤值清單裡用正規表示式比對出 `500`、`503`，聯集 → `[3, 5, 8]`
2. 和 `__name__`、`job` 的清單**交集**（排序過的串列可以用雙指標線性合併，跟第 33 堂的 merge join 一樣）→ `[3, 5]`
3. 拿 series 3、5 的 chunk 參照，只讀查詢時間範圍內的 chunk，解壓。

### 致命問題：基數（cardinality）

series 的數量 = 所有標籤值組合的數量。這叫 **cardinality**，是 Prometheus 最常見的事故原因。

~~~mermaid
flowchart TD
  A[一個 histogram 指標] --> B[method 4 種]
  B --> C[status 5 種]
  C --> D[path 20 種路由]
  D --> E[12 條 series：10 個 bucket 加 sum 和 count]
  E --> F[總共 4 x 5 x 20 x 12 = 4800 條 series，還好]
  D --> G[如果 path 放原始 URL，或加上 user_id]
  G --> H[乘上幾萬甚至幾百萬，head 記憶體爆掉]
~~~

每條活著的 series 在 head 裡大約要幾 KB 記憶體（標籤字串、索引項、正在寫的 chunk）。一百萬條 series 就是好幾 GB。所以：

- **標籤值必須是有限且小的集合**：method、status、路由**模板**（`/users/:id`，不是 `/users/123`）、服務名。
- **不要放**：user ID、訂單編號、email、完整 URL、錯誤訊息全文、trace ID。這些東西要放在 log 或 trace（第 67 堂），需要連結時用 **exemplar**（在某個樣本上附一個 trace ID，不會變成標籤）。
- 還有一個隱性問題叫 **churn**：Kubernetes 每次部署，Pod 名稱都換新，所有帶 `pod` 標籤的 series 全部換一批。舊的停止更新，新的冒出來，短時間內 series 數翻倍。

## 5. 查詢：PromQL 的 rate 怎麼算

Counter（計數器，例如 `http_requests_total`）只會一直往上加，本身沒什麼意義，要看的是**增加的速度**：

~~~text
rate(http_requests_total{job="order-api"}[5m])
~~~

意思是：對每條 series，取過去 5 分鐘的樣本，算「每秒平均增加多少」。

細節：服務重啟時 counter 會歸零，例如 `1000, 1010, 1020, 5, 15`。`rate` 看到值變小就當成重啟，把後面的值補上 1020 再算，所以不會算出負數。這也是**為什麼 counter 要用 `rate`，不要自己相減**。

區間要至少涵蓋 4 個抓取間隔（15 秒抓一次就至少 `[1m]`），不然窗口裡可能只有 1 個點，算不出斜率。

查詢的資料流：用倒排索引找 series → 每個 block 只開時間範圍有交集的 → 每條 series 只解壓涵蓋範圍的 chunk → 算 rate → 依 `sum by (status)` 聚合。從頭到尾都在利用「按時間切」和「按 series 分」這兩個結構。

## 6. 長期保存與規模化

單機 Prometheus 設計上就是**單節點、本機磁碟、短期保存**（官方明說 local storage 不是為了長期、可複寫而設計的）。要存一年、跨多個叢集統一查詢，常見做法：

| 方案 | 做法 | 用到的舊觀念 |
|---|---|---|
| **Thanos** | 每個 Prometheus 旁邊放 sidecar，把 2h block 上傳到 S3/GCS；Store Gateway 讀物件儲存；Querier 做全域查詢、去重；Compactor 做降採樣 | 物件儲存（第 64 堂）、不可變 block |
| **Grafana Mimir / Cortex** | Prometheus 用 **remote write** 推給叢集，ingester 用一致性雜湊分片、複寫 3 份，最後也落到物件儲存 | 一致性雜湊（第 62 堂）、複寫（第 34 堂） |
| **VictoriaMetrics** | 自己的儲存格式，同樣資料通常佔更少記憶體和磁碟，單機版很省 | LSM 類的合併 |
| **TimescaleDB** | PostgreSQL 擴充套件，hypertable 自動按時間切 chunk、欄式壓縮 | 第 72 堂 PostgreSQL |
| **InfluxDB、ClickHouse** | 欄式儲存 + 各種 codec，適合高基數或事件型資料 | 欄式、向量化（第 54 堂） |

**降採樣（downsampling）**：一年前的資料不需要 15 秒一點。Thanos 會把超過 40 小時的資料另外產生 5 分鐘解析度、超過 10 天產生 1 小時解析度的版本（存 min、max、sum、count），查一年的趨勢圖就讀很少的點。

## 7. 連到你熟悉的環境

**本機試玩（Docker）**

~~~bash
docker run -d -p 9090:9090 prom/prometheus
# 開 http://localhost:9090，查 prometheus_tsdb_head_series 看目前有多少條 series
# 開 http://localhost:9090/tsdb-status 看哪個指標、哪個標籤貢獻最多 series
~~~

**Go**：`prometheus/client_golang`

~~~go
var reqDur = promauto.NewHistogramVec(prometheus.HistogramOpts{
    Name:    "http_request_duration_seconds",
    Buckets: prometheus.DefBuckets, // 11 個 bucket
}, []string{"method", "route", "status"}) // route 用模板，不要用原始 URL

reqDur.WithLabelValues("GET", "/users/:id", "200").Observe(elapsed.Seconds())
~~~

**C# / .NET**：.NET 8 起內建 `System.Diagnostics.Metrics`，用 OpenTelemetry 的 Prometheus exporter 或 OTLP 匯出（第 67 堂）；ASP.NET Core 的 `http.server.request.duration` 指標預設就用路由模板當標籤，剛好避開基數爆炸。另一個常見套件是 `prometheus-net`。

**雲端**：AWS 有 Amazon Managed Service for Prometheus（底層是 Cortex），GCP 有 Managed Service for Prometheus，Grafana Cloud 底層是 Mimir。它們多半**按樣本數或 active series 收費**，所以基數控制直接等於省錢。

**實務檢查清單**

1. 新加指標前，先算「標籤值組合數 × bucket 數」。
2. 用 `topk(10, count by (__name__)({__name__=~".+"}))` 找出 series 最多的指標。
3. 在 scrape 設定加 `sample_limit`，或用 `metric_relabel_configs` 丟掉不要的標籤，避免一個服務拖垮整台 Prometheus。
4. 高基數、需要逐筆查的資料，放 log 或 trace，不要放 metrics。

## 8. 小結

- 時序資料：**名稱 + 標籤 = series**，每條 series 是一串 `(時間, 值)`，只追加、量大、按時間範圍查。
- Prometheus TSDB：**WAL + 記憶體 head + mmap chunk + 每 2 小時一個不可變 block + 背景合併 + 過期整塊刪**，是 LSM 思想的時序特化版。
- 壓縮：時間戳用 **delta-of-delta**，數值用 **XOR**，16 bytes 壓到約 1.3 bytes。
- 查詢：**倒排索引**找 series，再只解壓需要的 chunk。
- 最大的敵人是 **cardinality**：標籤值一定要是小的有限集合。
- 長期、多叢集：Thanos、Mimir 把 block 放到物件儲存，加上降採樣。

### 進階主題第三組（73～78）完成

Redis 內部、PKI 與零信任、Service mesh、效能分析、限流熔斷、時序資料庫，這組全部上完了。

**下一組（第四組）建議順序**，如果你沒有其他想法，就照這個順序上：

- **79** 虛擬化：hypervisor、KVM、Firecracker microVM（Docker 之下的那一層，也是 AWS Lambda 的底層）
- **80** Linux 開機流程與 systemd
- **81** 垃圾回收：Go 的並行標記清除 vs .NET 的世代式 GC
- **82** 編譯與執行：Go 編譯器、.NET JIT/AOT、WebAssembly
- **83** CDN 與邊緣運算：Anycast、快取、Cloudflare Workers 的 V8 isolate
- **84** 分散式 SQL：CockroachDB、TiDB 架構（把 Raft、MVCC、分片串起來）

想換順序、跳課，或加別的主題，直接在聊天裡說就好。

## 小測驗

1. 某條 series 的抓取時間戳（秒）依序是：`2000, 2015, 2030, 2045, 2061, 2075`，數值依序是 `7.0, 7.0, 7.0, 7.0, 7.0, 8.0`。(a) 寫出從第 3 個樣本起每個時間戳的 delta-of-delta，哪一個最占位元？(b) 數值那一欄，哪些樣本只要 1 bit？為什麼最後一個不行？

2. 同事在 Go 服務加了一個 histogram：`http_request_duration_seconds`，標籤是 `method`（4 種）、`path`（直接放原始 URL，像 `/orders/98231`，一天出現約 5 萬種）、`user_id`（約 2 萬人），bucket 用預設 11 個。上線兩天後 Prometheus OOM 重啟，重啟還要等很久。(a) 粗估最壞情況有多少條 series？(b) 為什麼「重啟還要等很久」？(c) 你會怎麼改？如果還是想從某個慢請求追到是哪個使用者，要怎麼做？

3. 老闆要「所有 3 個 Kubernetes 叢集的指標存 2 年，而且能在同一個 Grafana 看跨叢集的圖」。(a) 為什麼不能只把每台 Prometheus 的 `--storage.tsdb.retention.time` 調成 2 年就好？(b) 畫出（或描述）你的架構，並說明查「過去一年的趨勢」時為什麼不會慢。

<details><summary>參考答案</summary>

1. **(a)** delta 依序是 15、15、15、16、14。delta-of-delta 從第 3 個樣本起：第 3 個 0、第 4 個 0、第 5 個 1、第 6 個 -2。前兩個 0 各只要 1 bit；**1 和 -2** 落在 -63～64 的區間，用 `10` + 7 bits = 9 bits，所以這兩個最占位元（-2 和 1 一樣都是 9 bits）。（第 1 個時間戳完整存，第 2 個存第一個 delta。）**(b)** 數值第 2～5 個（7.0 和前一個 7.0 相同）XOR 是 0，各只要 **1 bit**。最後一個 8.0 和 7.0 的 64 bits 不同，XOR 不是 0，要寫控制位、前導 0 數、有效位元長度和有效位元，十幾個 bits。（第 1 個值完整存 64 bits。）

2. **(a)** 每個標籤組合有 11 個 bucket + `_sum` + `_count` = 13 條 series（`+Inf` 已含在 bucket 裡，視寫法約 12～13 條）。最壞情況 4 × 50,000 × 20,000 × 13 ≈ **520 億條**。實際上不是每種組合都會出現，但就算只出現萬分之一也有幾百萬條，head 記憶體一定撐不住。**(b)** 重啟時要**重播 WAL**，把幾百萬條 series 和最近的樣本重建回 head，series 越多重播越久，記憶體也一樣會爆，可能重啟後又 OOM，形成循環。**(c)** `path` 改成**路由模板**（`/orders/:id`），通常只剩幾十種；**拿掉 `user_id`**；結果大約 4 × 30 × 13 ≈ 1,560 條。急救時可先在 scrape 設定用 `metric_relabel_configs` 丟掉 `user_id` 標籤，並設 `sample_limit`。要從慢請求追到使用者：用 **trace**（OpenTelemetry，第 67 堂），把 user ID 放在 span attribute，並在 histogram 上記錄 **exemplar**（附上 trace ID），在 Grafana 點那個慢的點就能跳到那條 trace，再看是哪個使用者。也可以在 log 裡記 user ID。

3. **(a)** 單機 Prometheus 的本機儲存**沒有複寫**，那台機器或磁碟壞了，兩年的資料就沒了；資料量隨時間線性增加，要很大的本機磁碟；查一年的圖要解壓幾千萬到幾億個原始樣本，很慢；而且 3 個叢集各自一台，**沒辦法在同一個查詢裡跨叢集聚合**。官方文件也說本機儲存不是為長期、耐久保存設計的。**(b)** 一種做法：每個叢集的 Prometheus 只保留幾天，旁邊掛 **Thanos sidecar**，每 2 小時把 block 上傳到 **S3/GCS**（物件儲存本身有多副本或 erasure coding，第 64 堂）；**Thanos Store Gateway** 讀物件儲存裡的歷史 block；**Thanos Querier** 同時問 3 個 sidecar（最近資料）和 Store Gateway（歷史資料），合併、去重後給 Grafana；**Thanos Compactor** 合併 block 並產生 **5 分鐘和 1 小時解析度的降採樣**資料。查一年的趨勢時，Querier 自動用 1 小時解析度的資料，一條 series 一年只有約 8,760 個點，不用解壓幾百萬個 15 秒的原始樣本，所以很快。另一種做法是用 **remote write** 推到 Grafana Mimir 或雲端的 Managed Prometheus，概念類似。外加：每個 Prometheus 加 `external_labels`（例如 `cluster="prod-a"`）區分來源，不然跨叢集的 series 會撞在一起。

</details>
