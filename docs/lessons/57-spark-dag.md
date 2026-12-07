# 第 57 堂：Spark 與 DAG

> 位置：**第五部分：平行運算**。上一堂的 MapReduce 把工作分給上千台機器，但每一步都要寫進硬碟。這堂的 Spark 把多個步驟畫成一張 **DAG（有向無環圖）**，中間結果盡量留在記憶體，並用「記住資料是怎麼算出來的」來容錯。會用到第 32 堂（查詢優化器）、第 33 堂（Join 演算法）、第 35 堂（分區）、第 49 堂（Amdahl 定律）、第 54 堂（列式儲存與向量化）和第 56 堂（shuffle、combiner）。

## 0. 先公布第 56 堂測驗答案

1. **錯在平均值沒有結合律**。「平均的平均」只有在每組筆數相同時才剛好等於總平均。反例：吉隆坡的訂單，A 機器有 100 和 200（本地平均 150，共 2 筆），B 機器只有 900（本地平均 900，共 1 筆）。平均的平均是 (150 + 900) ÷ 2 = 525，但真正的平均是 (100 + 200 + 900) ÷ 3 = **400**。**改法**：combiner 輸出 **(總和, 筆數)**，A 送出 (300, 2)，B 送出 (900, 1)。reducer 把總和、筆數各自加起來得到 (1200, 3)，最後才相除，得到 400。原則有兩條：combiner 的輸出格式要和 map 的輸出一樣；運算要滿足結合律和交換律。中位數連這招都用不上，只能不用 combiner，或改用 t-digest 這類近似演算法。

2. **Map 的輸出存在那台 worker 的本機硬碟**。機器一死，還沒拉取資料的 reducer 就拿不到，只能重算。master 也無法確定每個 reducer 都已經拉完，所以全部重做最保險。**Reduce 的輸出寫進 GFS/HDFS**，本來就有 3 份複本，機器死了資料還在，不用重做。**改寫進 HDFS 的得失**：好處是 worker 掛掉時不用重算 map，執行時間長、成本高的 map 工作比較安心。代價是每份中間資料都要多寫兩份、多走兩趟網路，而中間資料用完就丟。絕大多數時候機器不會壞，所以正常情況下整個工作會明顯變慢。MapReduce 的取捨是**優化正常路徑，讓罕見的故障路徑付出代價**。今天會看到 Spark 也做了一樣的選擇。

3. **原因**：框架的容錯假設 map 是**沒有副作用的純函式**，所以放心地把同一個 task 跑兩次。speculative execution 會替慢的 task 派備份，worker 掛掉或逾時也會重派。兩份都跑完時，框架只保留一份**輸出**，所以結果正確；可是兩份都已經**呼叫過 API**，錢已經花掉了。8% 大約就是被備份或重試的 task 比例。**改法**（可以一起用）：(1) 這個工作**關掉 speculative execution**，並放寬逾時，避免慢的 API 呼叫被誤判成 straggler；(2) **用檔案內容的雜湊（例如 SHA-256）當快取鍵**，把擷取結果存進物件儲存或 Redis，map 先查快取，有就直接用，這樣重做幾乎不花錢，整個工作重跑也便宜；(3) 進一步把「呼叫 API」這個有副作用的步驟從批次框架抽出來，改成工作佇列加去重（第 59 堂的 Kafka 或 SQS），批次工作只讀已經擷取好的結果；(4) 順便設好並行上限，免得觸發 API 速率限制，又造成更多重試。

## 1. MapReduce 卡在哪裡

上一堂說過，MapReduce 的一個工作只有 map → shuffle → reduce 兩段，**輸出一定寫進 HDFS**（3 份複本）。真實的資料處理很少一步就做完：

- **多步 ETL**：清洗 → join 客戶表 → 依月份彙總 → 排名。要串 4 個 MapReduce 工作，每個工作之間都要完整寫一次、讀一次分散式檔案系統。
- **迭代演算法**：PageRank、K-means、邏輯迴歸，同一份資料要掃 10～100 次。每一輪都從硬碟重新讀，每一輪結束都寫回去。
- **互動查詢**：分析師下一句 SQL，等好幾分鐘才看到結果，然後改一個條件，再等好幾分鐘。

時間大多花在 I/O 和複寫上，真正的計算只佔一小部分，這又是第 49 堂 Amdahl 定律的情況。Spark（2009 年起源於 UC Berkeley AMPLab）的想法是：**把整個流程看成一張圖，一次交給系統規劃；中間結果不必落地成 3 份複本，能留在記憶體就留在記憶體。**

## 2. RDD：不可變、分區、記得自己的來歷

Spark 最底層的抽象叫 **RDD（Resilient Distributed Dataset，彈性分散式資料集）**。它有三個特徵：

1. **分區（partition）**：一個 RDD 被切成很多片，分散在不同機器上，每一片由一個 task 處理（第 35 堂的分區）。
2. **不可變（immutable）**：RDD 一旦建立就不會被修改。`filter`、`map` 不會改原本的 RDD，而是產生一個**新的** RDD。
3. **血統（lineage）**：每個 RDD 都記得「我是由哪個父 RDD、經過哪個函式算出來的」。這份紀錄就是容錯的關鍵，第 5 節會講。

操作分成兩類：

| 類型 | 例子 | 會不會馬上執行 |
|---|---|---|
| **Transformation（轉換）** | `map`、`filter`、`flatMap`、`reduceByKey`、`join` | **不會**，只在圖上多畫一個節點 |
| **Action（動作）** | `count`、`collect`、`take`、`saveAsTextFile` | **會**，觸發整張圖真正開始計算 |

這叫**惰性求值（lazy evaluation）**。你寫十行 transformation，Spark 一筆資料都還沒讀；直到呼叫 action，它才看著整張圖決定怎麼切、怎麼排程。

**你其實早就用過這個模型**：C# LINQ 的 `IEnumerable` 就是延遲執行。`Where`、`Select` 只是組出一條管線，`ToList()`、`Count()`、`foreach` 才真正跑。同一個查詢列舉兩次就會跑兩次，所以你會先 `ToList()` 存起來。Spark 的 transformation 和 action 是同一件事，只是規模換成上千台機器，而 `ToList()` 對應的是 `cache()`。

## 3. 窄依賴、寬依賴，以及 stage

DAG 排程器做的第一件事，是看每條邊屬於哪一種依賴：

- **窄依賴（narrow dependency）**：子分區只依賴**一個**父分區（或固定少數幾個）。例如 `map`、`filter`：第 3 片的輸出只需要第 3 片的輸入。**不用跨機器搬資料**，可以在同一個 task 裡一筆接一筆做完，這叫 **pipelining（管線化）**。
- **寬依賴（wide dependency）**：子分區需要**所有**父分區的一部分資料。例如 `reduceByKey`、`groupByKey`、`join`（兩邊分區方式不同時）、`repartition`。同一個 key 的資料散在每一片裡，必須做一次 **shuffle**，就是上一堂那個依 key 重新分區、跨網路交換的步驟。

**Spark 以寬依賴為界，把 DAG 切成多個 stage。** 同一個 stage 裡全是窄依賴，串成管線一路跑完；stage 和 stage 之間是 shuffle。

### 例子：每個 URL 的 5xx 次數，取前 10 名

延續上一堂的存取紀錄例子，用 PySpark 寫：

~~~python
logs   = sc.textFile("s3://my-logs/2026/12/*")          # 每個檔案區塊一個分區
errors = (logs.map(parse)                              # 窄
              .filter(lambda r: r.status >= 500)       # 窄
              .map(lambda r: (r.url, 1)))              # 窄
counts = errors.reduceByKey(lambda a, b: a + b)        # 寬 → shuffle
top10  = counts.takeOrdered(10, key=lambda kv: -kv[1]) # action：到這行才開始跑
~~~

Spark 畫出來的圖：

~~~mermaid
flowchart LR
  subgraph S0["Stage 0：窄依賴串成管線，每個分區一個 task"]
    A["textFile"] --> B["map parse"] --> C["filter 5xx"] --> D["map (url, 1)"] --> E["map 端先加總<br/>（像 combiner）"]
  end
  subgraph S1["Stage 1：每個 reduce 分區一個 task"]
    F["reduceByKey<br/>合併各片部分和"] --> G["每片取前 10"]
  end
  E -- "shuffle（寬依賴）<br/>寫本機磁碟、跨網路拉取" --> F
  G --> H["Driver 合併成最終前 10 名"]
~~~

執行順序：

1. **Stage 0**：假設輸入有 2,000 個分區，就產生 2,000 個 task。每個 task 讀一塊檔案，在**同一個迴圈**裡完成 parse、filter、轉成 (url, 1)，最後做 map 端預先加總，把結果依 `hash(url) % 分區數` 寫成本機的 shuffle 檔案。中間的 RDD 從來沒有被完整「存」出來過，資料是一筆一筆流過去的。
2. **Stage 1**：每個 reduce task 從所有 Stage 0 的輸出裡拉走屬於自己的那幾個 key，加總，取本片的前 10 名。
3. **Driver** 收到每片的前 10 名，合併成全域前 10 名。

換成 MapReduce，這只是一個工作，看不出差別。如果後面再接「join URL 對照表、依服務名稱彙總、存成報表」，MapReduce 要再開兩個工作、多寫兩次 HDFS；Spark 只是在同一張 DAG 上多加兩個 stage，中間只有 shuffle 檔案。

## 4. 誰在執行：Driver、Executor、Task

~~~mermaid
flowchart TB
  D["Driver<br/>你的 main 程式<br/>建 DAG、切 stage、派 task"] --> CM["Cluster Manager<br/>YARN / Kubernetes / Standalone"]
  CM --> E1["Executor 1（JVM）<br/>4 核心 → 同時跑 4 個 task<br/>+ 快取區"]
  CM --> E2["Executor 2"]
  CM --> E3["Executor 3"]
  D -. "task 和結果" .- E1
  D -. "task 和結果" .- E2
  D -. "task 和結果" .- E3
~~~

- **Driver**：執行你的程式。遇到 action 時，DAG Scheduler 把圖切成 stage，Task Scheduler 把每個 stage 的 task 派給 executor，並盡量派到**資料所在的機器**（資料在地性，和 MapReduce 一樣）。
- **Executor**：長期存在的工作程序。每個核心一次跑一個 task，執行緒池重複使用（第 50 堂），還負責保存 `cache()` 的資料。MapReduce 每個 task 都要啟動一個新 JVM，Spark 的 executor 從頭到尾都是同一批，省下大量啟動成本。
- **Cluster Manager**：負責要機器。在 Kubernetes 上，`spark-submit --master k8s://...` 會讓 driver 和每個 executor 各自跑成一個 Pod，用的映像檔就是一個 Docker image。

## 5. 容錯：不靠複本，靠「重算」

MapReduce 靠 HDFS 的 3 份複本保住中間結果。Spark 的中間 RDD 在記憶體裡、只有一份，機器死了怎麼辦？

**答案是 lineage：既然每個 RDD 都記得自己是怎麼算出來的，丟了哪幾片，就照著血統把那幾片重算回來。**

- 一台 executor 死在 Stage 0：只重跑它負責的那幾個分區，其他分區照用。
- 死在 Stage 1，而它身上還有 Stage 0 的 shuffle 檔案：那些 shuffle 輸出也不見了，Spark 會回頭把**產生它們的** Stage 0 task 重跑（和上一堂第 2 題一模一樣的理由，shuffle 檔案在本機）。
- 前提和 MapReduce 一樣：**函式必須是確定性、沒有副作用的**。重算一次要得到同樣的結果，也不能多扣一次錢。上一堂第 3 題的問題，在 Spark 上一樣存在。

**血統太長怎麼辦？** 迭代 100 輪的演算法，第 100 輪的 RDD 血統一路串回第 1 輪，萬一要重算會非常久。這時用 **checkpoint**：每隔幾輪把 RDD 真正寫進 HDFS 或 S3，砍斷血統。這是用「偶爾多寫一次」換「故障時不必從頭來」，又是一次取捨。

## 6. Cache：把會重複用的資料留在記憶體

因為惰性求值，**每個 action 都會從頭沿著血統算一遍**：

~~~python
errors = logs.map(parse).filter(lambda r: r.status >= 500)
errors.cache()                        # 標記：第一次算出來時存著
print(errors.count())                 # 第 1 個 action：讀 S3、parse、filter，順便存進記憶體
errors.map(lambda r: (r.url, 1)).reduceByKey(add).saveAsTextFile(out)  # 第 2 個：直接從記憶體開始
~~~

- `cache()` 等於 `persist(MEMORY_ONLY)`。放不下的分區會被丟掉，需要時再重算。
- `persist(MEMORY_AND_DISK)`：放不下的分區寫到本機硬碟。
- 用完記得 `unpersist()`，不然會佔掉之後 shuffle 和運算需要的記憶體。

PageRank、K-means 這類演算法比 MapReduce 快好幾倍甚至幾十倍，主要就是因為那份要掃 100 次的資料一直待在記憶體裡。

## 7. DataFrame 與 Spark SQL：讓優化器幫你寫計畫

直接寫 RDD 時，Spark 只看得到一堆黑箱函式（`lambda`），不知道裡面在做什麼，無法替你優化。現在大多數人改用 **DataFrame / Spark SQL**：

~~~python
from pyspark.sql import functions as F
(spark.read.parquet("s3://my-logs/2026/12/")
      .where(F.col("status") >= 500)
      .groupBy("url").count()
      .orderBy(F.desc("count")).limit(10)
      .show())
~~~

因為你描述的是「要什麼」而不是「怎麼做」，Spark 的 **Catalyst 優化器**可以做第 32 堂學過的事：

- **述詞下推（predicate pushdown）**：`status >= 500` 直接推到讀 Parquet 的階段，利用每個區塊的 min/max 統計整塊跳過。
- **欄位裁剪（column pruning）**：只用到 `url` 和 `status`，Parquet 是列式儲存，其他欄位根本不讀（第 54 堂）。
- **選 Join 演算法**：小表自動用 **broadcast hash join**，把小表複製到每個 executor，大表完全不用 shuffle（第 33 堂）。
- **Tungsten 執行引擎**：資料用緊湊的二進位格式存在 JVM heap 外面，並把整個 stage 產生成一段 Java 程式碼（whole-stage codegen），避免逐筆呼叫虛擬函式。
- **AQE（Adaptive Query Execution）**：Spark 3 起，執行中看到 shuffle 的實際大小後，可以重新調整：合併太小的分區、把 join 改成 broadcast、切開傾斜的分區（今天第 3 題會用到）。

在 Spark UI 或用 `df.explain()` 可以看到實際的執行計畫，看法和 Postgres 的 `EXPLAIN` 很像。每次出現 `Exchange` 節點就是一次 shuffle，也就是一個 stage 邊界。

## 8. 實務上最常見的效能問題

1. **用 `groupByKey` 算加總**：會把每一筆原始資料都送過 shuffle，同一個 key 的所有值還要擠在同一個 executor 的記憶體裡。改用 `reduceByKey` 或 DataFrame 的 `groupBy().agg()`，它們會先在 map 端預先彙總，就是上一堂的 combiner。
2. **資料傾斜（data skew）**：某個 key 特別多，它所在的那個分區要跑 40 分鐘，其他分區 30 秒就跑完。整個 stage 要等最慢的 task，叢集大部分時間都閒著。
3. **分區數不對**：分區太少，平行度不夠，單一 task 還可能爆記憶體；分區太多，排程開銷和小檔案都會暴增。經驗法則是每個分區約 100～200 MB，數量是總核心數的 2～4 倍（`spark.sql.shuffle.partitions` 預設是 200）。
4. **`collect()` 把大資料拉回 driver**：driver 只有一台機器的記憶體，很容易 OOM。只拉彙總後的小結果，或直接寫回儲存。
5. **在 executor 裡做有副作用的事**：在 `foreach` 裡呼叫外部 API、寫資料庫，重試時就可能重複執行，要做到冪等。

## 9. 連結你的工作

- **雲端**：AWS EMR / EMR Serverless、AWS Glue（底層就是 Spark）、GCP Dataproc、Azure Synapse / HDInsight，還有 Databricks。一般做法是開一個暫時的叢集跑完就關，或直接用 serverless 版本。
- **Docker / Kubernetes**：Spark on Kubernetes 會把 driver 和 executor 都跑成 Pod，executor 的資源用法和你設定 Pod 的 requests/limits 一樣。Executor 被 OOMKilled 時，常見原因是沒算到 JVM heap 外的記憶體（`spark.executor.memoryOverhead`）。
- **C# 與 Go**：Spark 主要用 Scala、Java、Python（PySpark）和 SQL。微軟的 .NET for Apache Spark 已經不再積極維護，Go 也沒有主流的 Spark API。實務上，C# 或 Go 服務通常把資料寫進 S3/Parquet，交給 Spark SQL 或 PySpark 處理，再讀回結果。概念上最接近的是你熟悉的 LINQ：惰性、可組合、最後才執行。
- **ERP 報表**：上一堂那句話仍然成立：幾十 GB 的資料，用 DuckDB 或 Postgres 在一台機器上跑，通常比 Spark 叢集還快，也便宜很多。Spark 的優勢是資料大到一台機器放不下、需要多步驟 ETL，或要和資料湖（Delta Lake、Iceberg）整合的時候。
- **文件擷取管線**：如果要彙總幾百萬筆擷取好的發票欄位、和供應商主檔 join、做月度報表，用 Spark SQL 很合適。但「呼叫 Gemini 或 OpenAI 擷取」這一步最好放在 Spark 外面，改用有去重機制的工作佇列，理由和上一堂第 3 題一樣。

## 10. 一句話總結

**Spark 把多步驟計算畫成 DAG：transformation 都是惰性的，遇到 action 才開始跑；以 shuffle（寬依賴）為界切成 stage，stage 內用管線一路做完；中間資料留在記憶體、只有一份，靠 lineage 重算來容錯；DataFrame 讓 Catalyst 優化器像資料庫一樣替你選執行計畫。**

下一堂：**MPI 與 HPC**。這堂的 Spark 為了容錯，假設機器隨時會壞、任何 task 都能重跑；超級電腦的世界走另一條路：節點之間緊密同步、直接交換訊息，追求極致的速度。

## 11. 小測驗

1. 下面這段程式讀了 S3 上的紀錄幾次？parse 和 filter 又各執行了幾輪？要怎麼改？什麼情況下**不該**這樣改？
   ~~~python
   errors = sc.textFile(path).map(parse).filter(lambda r: r.status >= 500)
   print(errors.count())
   errors.map(lambda r: (r.url, 1)).reduceByKey(add).saveAsTextFile(out)
   ~~~
2. 同事用 `rdd.map(lambda r: (r.url, r.bytes)).groupByKey().mapValues(sum)` 計算每個 URL 的總流量。改成 `reduceByKey(add)` 為什麼比較快、也比較不容易 OOM？另外，`textFile → map → reduceByKey → filter → collect` 這個工作會被切成幾個 stage？為什麼？
3. 你在 Spark SQL 裡把 10 億筆訂單 join 只有 5 萬筆的客戶表。Spark UI 顯示這個 stage 有 199 個 task 30 秒內跑完，1 個 task 跑了 40 分鐘。你發現 30% 的訂單客戶 ID 都是「walk-in（散客）」。為什麼會這樣？開 speculative execution 有用嗎？請提出至少兩種解法。

<details><summary>參考答案</summary>

1. **讀了 2 次，parse 和 filter 也各跑了 2 輪**。`count()` 和 `saveAsTextFile()` 是兩個 action，各自觸發一個 job，每個 job 都從 `textFile` 沿著血統從頭算起。**改法**：在第一個 action 之前加上 `errors.cache()`（或 `persist(StorageLevel.MEMORY_AND_DISK)`），第一個 job 算出來就存著，第二個 job 直接從記憶體開始；最後 `unpersist()`。**不該 cache 的情況**：(a) 結果只用一次，cache 只是浪費記憶體；(b) 資料大到放不進記憶體，硬塞會把 shuffle 和運算需要的記憶體擠掉，造成溢寫或 OOM，反而更慢；(c) 重算很便宜（例如只是讀一個 Parquet 檔再 filter），cache 省下的時間不多。這題其實也可以不用兩個 action：只算第二步，再從結果加總出總數。

2. **`reduceByKey` 會先在 map 端預先彙總**（就是上一堂的 combiner）：每個分區對每個 URL 只送出一筆 (url, 部分和) 過 shuffle。`groupByKey` 則把**每一筆**原始的 (url, bytes) 都送過網路，reduce 端還要把同一個 URL 的所有值收成一個串列放進記憶體再加總；熱門 URL 可能有上千萬筆，很容易讓單一 executor OOM，也會造成資料傾斜。只有真的需要「所有值」（例如排序後取中位數）時才用 `groupByKey`。**Stage 數：2 個**。`reduceByKey` 是唯一的寬依賴：Stage 0 = `textFile → map →` map 端彙總並寫 shuffle 檔；Stage 1 = reduce 端合併 `→ filter`，`collect` 是 action，結果送回 driver。`filter` 是窄依賴，直接接在 Stage 1 的管線裡，不會多切一個 stage。

3. **原因是資料傾斜**。Sort-merge join 會依客戶 ID 做 hash 分區，所有「walk-in」的訂單（約 3 億筆）都被分到同一個分區，由同一個 task 處理，其他 199 個 task 很快做完後只能等它。整個 stage 的時間由最慢的 task 決定，正是 Amdahl 定律裡那段無法平行的部分。**Speculative execution 幾乎沒用**：它是替「在一台慢機器上跑的普通 task」開備份，但這個 task 慢是因為它本身的資料量大，換一台機器跑一樣要 40 分鐘，還多佔一份資源。**解法**：(a) **Broadcast join**：5 萬筆的客戶表只有幾 MB，直接廣播到每個 executor，訂單表完全不用依客戶 ID shuffle，傾斜也就消失了。可以用 `broadcast(customers)` 提示，或調高 `spark.sql.autoBroadcastJoinThreshold`。這是這題最好的解法。(b) **開啟 AQE 的 skew join**（`spark.sql.adaptive.enabled` 和 `spark.sql.adaptive.skewJoin.enabled`，Spark 3.2 以後預設開啟 AQE），執行時偵測到過大的分區，自動切成幾塊，並把對應的另一邊複製過去。(c) **Salting（加鹽）**：在大表的 key 後面加上 0～N-1 的隨機數，小表每一筆複製 N 份、分別配上 0～N-1，join 完再去掉鹽，把一個熱門 key 攤到 N 個 task。(d) **分開處理**：先把 walk-in 訂單過濾出來另外處理（它們其實不需要 join 客戶明細），其餘訂單正常 join，最後 union。

</details>
