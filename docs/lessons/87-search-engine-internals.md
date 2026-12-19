# 第 87 堂：搜尋引擎底層（倒排索引、BM25、Elasticsearch 與混合檢索）

> **整體架構定位**：這堂課位於**資料庫儲存引擎（第 24～25 堂 B+Tree / LSM-Tree、第 65 堂向量資料庫與 HNSW）**與**分散式系統（第 35 堂分片、第 42 堂 Raft 共識）**的交會點，拆解為什麼關聯式資料庫的 `LIKE '%keyword%'` 會全表掃描、全文搜尋引擎（Lucene / Elasticsearch / OpenSearch）如何用倒排索引與不可變分段在毫秒內搜完上億筆文件，以及現代 AI 應用如何結合 BM25 與向量做混合檢索。

---

## 一、為什麼 B+Tree 救不了全文搜尋？

在關聯式資料庫（PostgreSQL、MySQL）裡，B+Tree 索引（第 24 堂）非常擅長兩種查詢：
- 精確比對：`WHERE order_id = 10293`
- 前綴範圍：`WHERE sku LIKE 'ERP-2026%'`

但只要使用者在搜尋框打「記憶體 洩漏」，你在 SQL 裡寫：

~~~sql
SELECT * FROM articles
WHERE content LIKE '%記憶體%' AND content LIKE '%洩漏%';
~~~

B+Tree 立刻失效，資料庫只能做 **Full Table Scan（全表掃描）**，把每一筆文章的整段文字讀出來逐字比對。原因很單純：B+Tree 是依照欄位「從頭開始的字典序」排好的，開頭是 `%` 就無從二分搜尋。此外，全文搜尋還需要解決三件 SQL 很不擅長的事：
1. **詞形與語言處理**：搜 `running` 要能找到 `run`、大小寫不分、中文要能正確斷詞。
2. **多條件快速交集**：同時包含三個詞、排除一個詞，且限定某個租戶與時間範圍。
3. **相關度排序（Ranking）**：符合條件的文章可能有 5 萬篇，哪 10 篇最該排在第一頁？

搜尋引擎的核心翻轉只有一句話：把原本「**文件 -> 裡面有哪些詞**」的**正排索引（Forward Index）**，反轉成「**詞 -> 出現在哪些文件**」的**倒排索引（Inverted Index）**，就像一本厚技術書最後面的「名詞索引頁」——你想找「TLB」，不會從第 1 頁翻到第 800 頁，而是翻到書尾查 T 開頭，直接拿到頁碼清單 `[42, 118, 509]`。

---

## 二、倒排索引的內部解剖：Analyzer、FST 與 Posting List

當一筆文件寫進 Lucene（Elasticsearch / OpenSearch 底層的核心函式庫）時，不會直接整段存進索引，而是先經過 **Analysis Pipeline（分析管線）**，再拆成三個緊密配合的資料結構。

### 1. Analysis Pipeline（文字分析管線）
- **Character Filter**：清理原始字元，例如去掉 HTML 標籤 `<b>` 或把全形轉半形。
- **Tokenizer（斷詞器）**：把句子切成一個個 Token。英文通常照空白與標點切；中文沒有空白，必須靠詞典分詞（如 IK、jieba）或 N-gram（把「分散式」切成「分散」「散式」）。
- **Token Filter**：轉小寫（`Docker` -> `docker`）、去掉停用詞（`the`、`的`）、詞幹還原（`running` -> `run`）或展開同義詞（`k8s` -> `kubernetes`）。

> **實務重點**：寫入時（Index Time）與查詢時（Query Time）通常要使用相容的 Analyzer；如果寫入時把文字轉小寫，查詢時沒轉，搜大寫就永遠找不到。

### 2. Term Dictionary、Term Index（FST）與 Posting List

切出來的每個不重複詞彙（Term）會按字典序排列，構成底層的三層結構：

~~~mermaid
flowchart LR
  subgraph Mem["記憶體（常駐 RAM）"]
    FST["Term Index (FST)
壓縮前綴樹，快速定位區塊偏移"]
  end
  subgraph Disk["磁碟 / OS Page Cache（Segment 檔案）"]
    TD["Term Dictionary (.tim)
排序後的詞彙表"]
    PL1["Posting List (.doc/.pos)
docker -> Doc 3, 12, 19, 105"]
    PL2["Posting List (.doc/.pos)
gc -> Doc 12, 44, 105, 200"]
  end
  subgraph Query["交集查詢：docker AND gc"]
    INT["Skip List 跳躍比對
結果：Doc 12, 105"]
  end

  FST -->|"指向磁碟偏移量"| TD
  TD -->|"docker"| PL1
  TD -->|"gc"| PL2
  PL1 --> INT
  PL2 --> INT
~~~

- **Term Dictionary（詞彙字典）**：存著所有排序好的詞。詞量一多（上千萬個詞）放不進記憶體，所以存在磁碟上。
- **Term Index（FST, Finite State Transducer）**：類似字典每一頁右上角的「A–Am 索引標籤」。FST 同時壓縮相同的前綴與後綴，體積極小、**常駐在記憶體中**。查詢時先在記憶體走完 FST，算出該詞在磁碟 Term Dictionary 的區塊偏移量，只需一次磁碟隨機讀（且通常命中 OS Page Cache）就能找到目標詞。
- **Posting List（倒排列表）**：每個詞對應一份有序的 `DocID` 清單，通常還附上詞頻（`TF`）與詞的位置（`Positions`，用來支援片語查詢如 `"connection reset"`）。

### 3. 為什麼上億筆 DocID 也能瞬間交集？
Lucene 在 Posting List 上做了兩大壓縮與加速黑科技：
1. **Delta Encoding（差值編碼）+ Bit-Packing**：
   假設有序 DocID 是 `[100, 105, 112, 120]`，原本每個 32-bit 整數要 4 bytes；存成差值後變成 `[100, 5, 7, 8]`，最大值不超過 8，只需要 4 bits 就能存一個數字，體積瞬間縮小數倍，OS Page Cache 就能塞進更多索引。
2. **Skip List 與 Roaring Bitmap**：
   查詢 `docker AND gc` 時，不會傻傻逐筆比對，而是用短清單的元素透過 **Skip List（跳表）** 在長清單中大步跳躍。而對於 `status = 'paid'`、`tenant_id = 42` 這類不需要算相關度的 **Filter 條件**，Lucene 會把結果快取成 **Roaring Bitmap**（把 32-bit DocID 拆成高 16 位與低 16 位，依稀疏/稠密自動切換陣列或位元圖），多個 Filter 做交集幾乎只是 CPU 的位元 `AND` 指令，微秒級完成。

---

## 三、誰排第一名？從 TF-IDF 到 BM25

找到 5,000 筆同時包含關鍵字的文件後，下一步是**計分（Scoring）**。

早期大家用 **TF-IDF**：
- **TF（Term Frequency）**：這個詞在文章裡出現越多次，越相關。
- **IDF（Inverse Document Frequency）**：這個詞在整個資料庫裡越稀有，辨識度越高（例如搜「Go 記憶體 洩漏」，「洩漏」比「Go」稀有得多，權重應該更高）。

但經典 TF-IDF 有兩個致命缺陷：
1. **灌水漏洞**：一篇文章把「Docker」重複寫 100 次，TF 分數就會線性飆高，輕鬆打敗真正優質的文章。
2. **偏愛長文**：一篇 2 萬字的大雜燴，就算主題不是 Docker，順口提到 5 次的機率也遠高於一篇 300 字精闢的筆記。

現代搜尋引擎（包含 Elasticsearch 5.0 之後的預設演算法）都改用 **BM25（Best Matching 25）**，它在 TF-IDF 的基礎上加了兩個非常聰明的煞車機制：

1. **詞頻飽和（Term Frequency Saturation，參數 `k1`，預設 1.2）**：
   詞頻對分數的貢獻會隨次數增加而迅速「邊際遞減」，趨近於一個上限。同一個詞從出現 1 次變 3 次，分數跳升明顯；但從 20 次變 200 次，分數幾乎不再增加，直接封殺關鍵字灌水。
2. **文件長度正規化（Length Normalization，參數 `b`，預設 0.75）**：
   BM25 會把「這篇文章的長度」跟「整個索引的平均文章長度（`avgdl`）」拿來比較。如果一篇文章遠長於平均長度，裡面出現幾次關鍵字會被適度**扣分（稀釋）**；反之，短短 10 個字的標題裡命中 2 次關鍵字，含金量極高，分數就會衝上第一。

**白話例子**：
假設平均文章長度是 500 字，你搜尋 `NVMe FTL`：
- **文件 A（30 字短筆記）**：`NVMe SSD 的 FTL 負責 LBA 到實體頁的映射與 GC。` -> 雖然兩個詞各只出現 1 次，但文章極短、含金量爆表，BM25 給高分。
- **文件 B（5,000 字年度報告）**：文中順便提到 2 次 `NVMe`、1 次 `FTL` -> 長度是平均的 10 倍，長度懲罰把分數壓低，排在文件 A 後面。

---

## 四、Lucene / Elasticsearch 的寫入與分散式架構

如果你還記得第 25 堂的 **LSM-Tree**，Lucene 的儲存架構會讓你覺得非常眼熟：它一樣採用 **Immutable Segments（不可變分段）**。

為什麼倒排索引不直接原地修改？因為 Posting List 是高度壓縮的位元流，只要新增一筆文件就去改動舊檔案，幾乎等於要解壓重寫整個大檔案，鎖競爭與磁碟隨機寫會讓吞吐量崩盤。

### 1. Near Real-Time（NRT）寫入路徑

~~~mermaid
flowchart TB
  subgraph WritePath["寫入路徑（單一 Shard 內部）"]
    W["Client 寫入 Document"] --> BUF["In-Memory Indexing Buffer"]
    W --> TL["Translog (WAL)
確保持久化，防斷電遺失"]
    BUF -->|"每 1 秒 refresh
產生新 Segment"| PC["OS Page Cache
新 Segment 立即變成可搜尋 (NRT)"]
    PC -->|"定期 flush (fsync)"| DISK["磁碟持久化 Segment
並截斷舊 Translog"]
    DISK -->|"背景 Segment Merge"| MERGE["合併小 Segment
真正物理清除已標記刪除 (.del) 的文件"]
  end
~~~

這個設計藏著三個必懂的工程細節：
1. **為什麼剛寫進去的文件要等最多 1 秒才搜得到？**
   剛寫進 Memory Buffer 的文件還不能被搜尋。Elasticsearch 預設每隔 1 秒執行一次 **`refresh`**，把 Buffer 轉成一個新的不可變 Segment 寫進 **OS Page Cache**（注意：此時還沒 `fsync` 到磁碟，所以速度極快！），一旦進了 Page Cache 就能被打開搜尋，這就是所謂的 **Near Real-Time（近即時）**。
2. **還沒 `fsync` 就斷電，資料會不會不見？**
   不會，因為寫入時同時寫了 **Translog（等同資料庫的 WAL，第 26 堂）**。節點重啟時會重播 Translog 重建還沒 `flush` 成磁碟 Segment 的資料。
3. **刪除與更新怎麼做？**
   因為 Segment 不可變，**刪除**只是在獨立的 `.del` 檔案裡記一筆「DocID 105 已作廢」，查詢時再過濾掉；**更新**則是「標記舊文件刪除 + 寫入一筆新文件」。直到背景的 **Segment Merge** 把多個小 Segment 合併成大 Segment 時，被刪除的空間才會真正釋放。

### 2. 為什麼 ES 官方要求「留一半 RAM 給 OS Page Cache」？
這是雲端維運最常踩的雷：很多人開了一台 32 GB RAM 的機器，就把 JVM Heap（`-Xms/-Xmx`）設成 28 GB，結果查詢反而變慢甚至 OOM。
原因在於 **Lucene 把大量的索引檔案直接交給作業系統的 Page Cache（搭配 `mmap`）來快取**，而不是全部塞進 JVM Heap！Heap 留太大不但搶光了 Page Cache 導致頻繁讀磁碟，還會讓 JVM GC 停頓時間變長（呼應第 81 堂）。黃金法則：**JVM Heap 設為機器/容器記憶體的 50%，且上限不超過約 31 GB**（超過 32 GB 會失去 JVM Compressed OOPs 指標壓縮，可用物件反而變少）。

### 3. 分散式查詢：Scatter-Gather（Query Then Fetch）
在 Elasticsearch 叢集裡，一個 Index 會水平切成多個 **Primary Shards**，每個 Primary 可配一或多個 **Replica Shards**（提升讀吞吐與高可用）。當你查「第 1 頁、前 10 筆」時：
1. **Query 階段**：收到請求的協調節點（Coordinator）把查詢廣播（Scatter）到該 Index 的每一個 Shard（可打在 Primary 或 Replica 上）。
2. 每個 Shard 各自在本地搜出自己的 Top 10，但**只回傳 `(DocID, Score)`**，不回傳龐大的原始 JSON。
3. **Fetch 階段**：Coordinator 把所有 Shard 回來的結果合併排序（Gather），選出真正的全局 Top 10，再只針對這 10 筆去對應的 Shard 撈回完整 `_source` JSON 文件。

**深度分頁陷阱**：如果你有 10 個 Shard，卻查 `from: 10000, size: 20`，**每一個 Shard 都必須各自排序並吐出前 10,020 筆給 Coordinator**，Coordinator 再從 100,200 筆裡排序挑出 20 筆！這會瞬間吃光 CPU 與記憶體（ES 預設用 `index.max_result_window = 10000` 擋掉這種查詢）。實務做無限捲動或大資料匯出，要改用 **`search_after`（基於上一頁最後一筆排序值的游標分頁）** 搭配 PIT（Point in Time）。

---

## 五、現代實務：混合檢索（Hybrid Search = BM25 + Vector + RRF）

在第 65 堂我們學了向量資料庫與 HNSW，現在很多團隊做 AI 知識庫或 RAG 時，會直覺覺得「有 Embedding 向量搜尋就夠了，BM25 過時了吧？」

結果一上線，使用者立刻回報各種慘案：
- **純 BM25 的痛點**：不懂語意。使用者搜「筆電發燙」，文章寫「MacBook 散熱異常」，字面零重合，完全找不到。
- **純向量的痛點**：對**精確字串**極度不穩。搜發票單號 `INV-2026-00492`、API 錯誤碼 `ERR_SSL_BAD_RECORD`、冷門商品型號或公司內部專有名詞時，Embedding 模型沒看過這些詞，會回傳一堆「長得很像但根本不同單號」的文件。

因此現代搜尋架構（Elasticsearch、OpenSearch、PostgreSQL `pg_search` + `pgvector`、Qdrant 等）幾乎全面走向 **Hybrid Search（混合檢索）**：同時跑一路 BM25 關鍵字檢索、一路 HNSW 向量檢索，最後把兩份清單融合成一份最終排序。

### 分數融合難題與 RRF（Reciprocal Rank Fusion）
直接相加行不行？不行！因為 **BM25 分數沒有固定上限**（可能是 `3.2`，也可能是 `28.6`），而 **Cosine 相似度介於 `0` 到 `1`**（例如 `0.81`）。直接做 `0.5 * BM25 + 0.5 * Vector` 會讓 BM25 徹底輾壓向量，而做 Min-Max 正規化又容易受單一極端值干擾。

工程界最流行、幾乎免調參的解法叫 **RRF（Reciprocal Rank Fusion，倒數排名融合）**。它乾脆忽略原始分數，**只看每一筆文件在各自清單中的排名（rank）**：

~~~text
RRF_score(doc) = 1 / (k + rank_bm25(doc)) + 1 / (k + rank_vector(doc))
~~~

其中 `k` 通常取常數 `60`（用來平滑前幾名的差距，避免某一路衝到第 1 名就完全支配結果）。
- 如果文件 X 在 BM25 排第 2、向量排第 3：`1/62 + 1/63 = 0.0320`
- 如果文件 Y 在 BM25 排第 1、向量沒進前 100：`1/61 + 0 = 0.0164`

兩路都認可的文件 X 會自然浮到最上面！如果應用對精準度要求極高（如客服 RAG），還可以在 RRF 選出前 30～50 名後，最後再過一層 **Cross-Encoder Reranker** 做精細重排。

---

## 六、連結 C# / Go / Docker / 雲端實務避坑清單

1. **善用 `filter` 與 `query` Context（最重要效能開關）**：
   在 Go（`elastic/go-elasticsearch`）或 C#（`Elastic.Clients.Elasticsearch`，.NET 8+ 官方新版套件取代舊 NEST）寫 Bool 查詢時：
   - 放進 `must`（`query` context）：需要計算 BM25 相關度分數，**不快取**，適合使用者輸入的關鍵字。
   - 放進 `filter`（`filter` context）：租戶 ID（`tenant_id`）、狀態（`status`）、日期區間。**跳過 BM25 計分，而且自動命中 Roaring Bitmap Filter Cache**，高併發下吞吐量可差好幾倍。
2. **批次寫入用 Bulk API**：
   寫資料進 ES 絕對不要用 `for` 迴圈逐筆送 HTTP `PUT`，要湊成 **Bulk API**（經驗值每批約 5～15 MB，或 1,000～5,000 筆），大幅減少 HTTP 往返與 Segment 碎片數量。
3. **Docker / Linux 系統設定**：
   - 在宿主機調高 `vm.max_map_count=262144`（Lucene 大量使用 `mmap` 映射 Segment 檔案，預設 65530 會讓 ES 容器直接啟動失敗，呼應第 5 堂）。
   - 容器內 `ES_JAVA_OPTS="-Xms4g -Xmx4g"` 上下限設相等（避免動態擴縮 Heap 觸發 GC 震盪），並遵守「不超過容器 cgroup 記憶體 50%」的原則。
4. **雲端分片規劃與「別過度設計」**：
   - 每個 Shard 本質上就是一個完整的 Lucene 實例，有獨立的記憶體與檔案描述子開銷。**千萬別為小表開 20 個 Shard**；實務上單一 Shard 控制在 **10～50 GB** 最健康。
   - 如果你的 SaaS / ERP 系統資料量只有幾十萬到幾百萬筆、查詢模式單純，**未必需要多養一套 Elasticsearch 叢集**。PostgreSQL 內建的 **GIN 倒排索引**（`tsvector` / `pg_trgm`）搭配 `pgvector`，或是輕量級的 **Meilisearch / Typesense**，在維運成本與資料一致性上常常划算得多。

---

## 本堂小測驗

1. **`query` vs `filter` 與深度分頁**：
   - (a) 一個多租戶 SaaS 系統用 Elasticsearch 搜訂單，工程師把 `tenant_id = "T001"` 和 `created_at >= "2026-01-01"` 都放進 `bool.must`，而不是 `bool.filter`。從底層機制來說，這樣寫為什麼浪費效能？
   - (b) 使用者想跳到第 2,500 頁（`from: 50000, size: 20`），假設這個 Index 有 10 個 Shard，為什麼這單一查詢會把 Coordinator 節點打爆？實務上應該怎麼改寫分頁？
2. **Elasticsearch 記憶體配置與 NRT 持久性**：
   - (a) 維運同事把一台 64 GB RAM 機器的 Elasticsearch JVM Heap 設成 56 GB，想說「給 Java 多一點記憶體一定比較快」，結果查詢延遲反而飆升。請用 **Lucene Segment、OS Page Cache 與 JVM Compressed OOPs** 解釋原因，並說出較合理的 Heap 大小。
   - (b) 剛寫進 Elasticsearch 的文件，預設最多要等 1 秒才搜得到（`refresh_interval`），那如果在這 1 秒內機器突然斷電，這筆剛寫入、還沒 `refresh` 也還沒 `flush` 的資料會遺失嗎？為什麼？
3. **RAG 混合檢索（Hybrid Search）**：
   你幫客戶的 ERP 檔案系統做 AI 搜尋，一開始只用 Embedding + 向量資料庫，結果會計抱怨「我打精確發票號碼 `INV-2026-00492` 都搜不到正確檔案」。請說明為什麼純向量搜尋會踩這個坑，以及當你改成 **BM25 + 向量混合檢索**時，為什麼通常選擇 **RRF（Reciprocal Rank Fusion）** 而不是直接把 BM25 分數和 Cosine 相似度相加？

<details><summary>參考答案</summary>

1. **`query` vs `filter` 與深度分頁**：
   - **(a)** 放進 `must`（`query` context）會強制 Lucene 對每筆符合條件的文件計算 **BM25 相關度分數**，而且不會使用 Filter Cache；但 `tenant_id` 與日期區間屬於「是或否」的精確過濾條件，不需要算分。改放 `bool.filter` 後不但能完全省掉打分運算，還能命中底層的 **Roaring Bitmap Filter Cache**，以極快的位元 `AND` 運算縮小候選集合。
   - **(b)** 在 Scatter-Gather 架構下，要保證全局排序後的第 50,001～50,020 筆正確，**10 個 Shard 每個都必須各自排序並回傳前 50,020 筆 `(DocID, Score)`** 給 Coordinator，Coordinator 再對高達 **500,200 筆**資料做全局合併排序，造成嚴重的 CPU、網路與記憶體負擔。實務應改用 **`search_after`（游標分頁）** 搭配 **PIT（Point in Time）**，帶入上一頁最後一筆的排序鍵值，讓每個 Shard 只需回傳下一批 20 筆即可。
2. **Elasticsearch 記憶體配置與 NRT 持久性**：
   - **(a)** 兩個原因：第一，Lucene 的倒排索引（`.tim`、`.doc` 等 Segment 檔案）高度依賴 **作業系統的 OS Page Cache** 來加速讀取；把 56 GB 劃給 JVM Heap 只剩 8 GB 給作業系統，導致索引大量 Cache Miss、被迫頻繁讀磁碟。第二，JVM Heap 超過約 32 GB 會關閉 **Compressed OOPs（指標壓縮）**，每個物件指標從 4 bytes 膨脹成 8 bytes，且大 Heap 會讓 GC 停頓變長。64 GB 機器建議將 Heap 設在 **30～31 GB**（不超過 50% 且低於 32 GB 門檻），把剩下 33+ GB 留給 OS Page Cache。
   - **(b)** **不會遺失**（前提是 Translog 設為預設的 `request` 級別同步）。雖然資料還沒透過 `refresh` 變成可搜尋的 Segment，也還沒透過 `flush` 把 Segment `fsync` 到磁碟，但寫入當下已經先寫入了磁碟上的 **Translog（即 WAL）**。機器斷電重啟後，Shard 會重播 Translog 把未刷盤的寫入重新恢復出來。
3. **RAG 混合檢索與 RRF**：
   - **純向量的坑**：Embedding 模型是把文字壓縮成「語意空間的向量」，對沒見過的精確編號（如 `INV-2026-00492`）、錯誤碼、型號或專有名詞缺乏字面精確匹配能力，容易把外觀相似的編號映射到很近的向量位置，導致張冠李戴；而倒排索引 + BM25 對這種罕見精確詞（極高 IDF）幾乎是百發百中。
   - **為什麼用 RRF 而非直接相加**：BM25 分數是**無界（unbounded）**的（隨查詢詞數與語料庫變動，可能是 2 也可能是 30），而向量的 Cosine 相似度落在**固定區間（如 0～1）**，兩者尺度完全不同，直接相加會讓數值大的 BM25 淹沒向量結果，且在不同查詢下難以找出一組通用權重。**RRF（`1 / (k + rank)`）** 只使用「排名」而非原始分數，天然消除了尺度不一致問題，無需複雜正規化或調參，就能把兩路檢索都排在前面的文件穩定推到頂部。

</details>
