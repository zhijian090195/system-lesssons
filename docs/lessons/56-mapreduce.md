# 第 56 堂：MapReduce

> 位置：**第五部分：平行運算**。前面幾堂的平行都在一台機器裡（執行緒池、goroutine、SIMD、GPU）；這堂第一次跨出機器，看 Google 在 2004 年怎麼讓上千台便宜的伺服器一起處理 PB 級資料。會用到第 6 堂（檔案系統、原子 rename）、第 34 堂（複寫）、第 35 堂（分片）、第 37 堂（故障模型）和第 49 堂（Amdahl 定律）。

## 0. 先公布第 55 堂測驗答案

1. **(a) 會變慢**。分支發散以 warp（32 條執行緒）為單位。(a) 的每個 warp 裡，偶數編號走 A、奇數走 B，硬體只能先執行 A（奇數閒著）、再執行 B（偶數閒著），時間是兩段相加，效率大約砍半。**(b) 不會**：同一個 block 的所有執行緒 blockIdx.x 都一樣，所以同一個 warp 的 32 條執行緒一定走同一條路；不同 block（不同 warp）走不同路完全沒問題，它們本來就各自排程。改寫 (a) 的常見方法：讓同一個 warp 處理同一種工作，例如改成依 `(threadIdx.x / 32) % 2` 分流，或先依類型把資料分組再處理。

2. **原因：搬運成本遠大於計算**。三個陣列各 1 億 × 4 位元組 = 400 MB，總共要搬 1.2 GB（兩個進、一個出）。PCIe 4.0 x16 單向約每秒 25–30 GB，光搬運就要 40–50 毫秒左右；GPU 真正算加法可能不到 1 毫秒。CPU 版本只要從自己的 DRAM 讀寫同樣的 1.2 GB，伺服器記憶體頻寬每秒幾十 GB，加上 SIMD，往往只要幾十毫秒以內，而且沒有搬運和 kernel 啟動的額外開銷。陣列相加每讀 8 個位元組只做 1 次運算，算術密度極低，是 Amdahl 定律的典型例子：被加速的那段只佔總時間的一小部分。**讓 GPU 划算的方法**：(1) **算術密度高的工作**，例如矩陣乘法、卷積、模型推論，資料量 n² 但運算量 n³；(2) **資料留在 GPU 上**，前後好幾步運算都在 GPU 上接力做，只在最後搬回結果；(3) 用 **CUDA stream** 把資料切塊，讓搬運和計算重疊；(4) 在統一記憶體的硬體（如 Apple Silicon）上就沒有 PCIe 搬運這一段。

3. **改法：批次處理（batching）**。一次只處理一個請求時，GPU 的上萬個核心大多閒著，而且每次都要重新從記憶體讀一遍模型權重。把同一時間到達的多個請求合成一批（例如等最多 10–50 毫秒或湊滿 16 筆），一次送進模型，同樣讀一次權重就服務很多個請求，吞吐量可以提升好幾倍。LLM 推論引擎（vLLM 等）用 **continuous batching**，讓新請求隨時插入正在執行的批次。其他做法：同一張卡上開多個模型副本或多個 worker、把前處理（PDF 轉圖片、OCR）移到 CPU 平行做，讓 GPU 只做推論、用量化（INT8/FP8）降低記憶體用量以放進更大的批次。**代價**：(1) **單一請求延遲變長**：要等湊批，大批次每一步也比較久，這是延遲和吞吐量的取捨；(2) **顯示記憶體用量增加**，批次太大會 OOM；(3) 實作和監控更複雜（佇列、逾時、背壓）。如果流量本來就很低，乾脆用 Gemini 或 OpenAI 這類 API，或換更小、更便宜的 GPU 機型，可能更划算。

## 1. 問題：資料大到一台機器扛不住

假設你有 **100 TB** 的網站存取紀錄，要算「每個 URL 出現幾次 5xx 錯誤」。

- 一顆硬碟循序讀取大約每秒 200 MB。100 TB ÷ 200 MB/s = 50 萬秒，大約 **5.8 天**，這還只是讀完而已。
- 換成 1,000 台機器、每台讀自己那 100 GB：大約 **500 秒，8 分鐘多**。

道理很簡單，難在細節：工作怎麼切？中間結果怎麼在機器之間交換？1,000 台機器裡**每天都有幾台會壞**（第 37 堂的故障模型），壞了怎麼辦？有一台特別慢，大家都要等它嗎？

MapReduce 的核心洞見：**讓工程師只寫兩個沒有副作用的小函式，其餘所有分散式系統的髒活（切分、排程、搬資料、容錯）全部交給框架。**

## 2. 程式設計模型：只寫兩個函式

```text
map(k1, v1)          → list(k2, v2)     # 把一筆輸入轉成任意多個「鍵值對」
reduce(k2, list(v2)) → list(v3)         # 把同一個鍵的所有值合併成結果
```

經典例子「數字數」（word count），用 Go 寫：

```go
type KV struct {
    Key string
    Val int
}

// map：一行文字 → 每個字發出 (字, 1)
func mapFn(line string) []KV {
    var out []KV
    for _, w := range strings.Fields(line) {
        out = append(out, KV{w, 1})
    }
    return out
}

// reduce：同一個字的所有 1 → 加總
func reduceFn(key string, values []int) int {
    sum := 0
    for _, v := range values {
        sum += v
    }
    return sum
}
```

你其實天天在用同一個概念：

- **C# LINQ**：`lines.SelectMany(l => l.Split(' ')).GroupBy(w => w).Select(g => (g.Key, g.Count()))`。`SelectMany` 就是 map，`GroupBy` 是框架幫你做的分組，`Select + Count` 是 reduce。
- **SQL**：`SELECT word, COUNT(*) FROM words GROUP BY word`。

MapReduce 做的事，就是把這個 GROUP BY **搬到上千台機器上**跑。

## 3. 執行流程

```mermaid
flowchart LR
  subgraph IN["GFS/HDFS 上的輸入（切成 64–128 MB 的 split）"]
    S1[split 1]
    S2[split 2]
    S3[split 3]
  end
  S1 --> M1[Map 1]
  S2 --> M2[Map 2]
  S3 --> M3[Map 3]
  M1 -->|partition 0| R0[Reduce 0]
  M1 -->|partition 1| R1[Reduce 1]
  M2 -->|partition 0| R0
  M2 -->|partition 1| R1
  M3 -->|partition 0| R0
  M3 -->|partition 1| R1
  R0 --> O0[part-00000]
  R1 --> O1[part-00001]
  C[Master 協調者] -.指派任務、追蹤狀態.-> M1
  C -.-> R0
```

一步一步看：

1. **切分**：輸入檔本來就存在分散式檔案系統（Google 的 GFS，開源版是 HDFS）上，切成 M 個 split，每個大約一個區塊大小（64 或 128 MB）。
2. **Master 指派**：一個 master 行程把 M 個 map task、R 個 reduce task 分給閒置的 worker，並記錄每個 task 的狀態：閒置、進行中、已完成。
3. **Map**：worker 讀自己的 split，逐筆呼叫 mapFn，產生中間結果 (k2, v2)。
4. **分區（partition）**：每個中間結果用 `hash(k2) mod R` 決定要交給哪個 reducer，寫到 **map worker 自己的本機硬碟**，分成 R 個檔案。關鍵保證：**同一個 key 一定落在同一個 reducer**。這就是第 35 堂的雜湊分片。
5. **Shuffle**：每個 reducer 從**所有** map worker 把屬於自己那一份拉過來（M × R 個小檔案的全對全傳輸）。
6. **排序與分組**：reducer 把拉來的資料依 key 排序（太大就用外部合併排序），相同 key 的值排在一起。
7. **Reduce**：對每個 key 呼叫 reduceFn，輸出寫回 GFS/HDFS，最後得到 R 個檔案（part-00000、part-00001…）。

## 4. Shuffle：整個流程最貴的一步

Map 和 Reduce 本身通常很快，真正花時間的是中間那段 **shuffle**：全部中間資料都要寫硬碟、跨網路、再排序。三個常見優化與陷阱：

- **Combiner（本地預先合併）**：在 map 端先做一次小規模 reduce。word count 裡，一個 split 可能發出一千次 ("the", 1)，combiner 先合成一筆 ("the", 1000) 再送出，網路流量可能少掉好幾倍。前提：這個運算要滿足**結合律和交換律**（加總、最大值可以；平均值、中位數不能直接套，見今天的小測驗）。這和第 54 堂「浮點加法沒有結合律，所以編譯器不敢重排」是同一個數學條件。
- **資料傾斜（data skew）**：如果某個 key 特別熱（例如 URL "/"，或 ERP 裡某個大客戶的 ID），它的所有資料都會擠進同一個 reducer，其他 reducer 早就做完了，整個工作還在等它。這是 Amdahl 定律的分散式版本：最慢那段決定總時間。解法之一是**加鹽（salting）**：把熱 key 拆成 "/#1"、"/#2"…分散出去，最後再合併一次。
- **本地性（locality）**：搬資料比搬程式貴得多。Master 會盡量把 map task 排到**剛好存有那個 split 複本**的機器上（GFS 每個區塊有 3 份複本，第 34 堂），讓大部分輸入直接從本機硬碟讀，不過網路。這句話後來變成大數據的口號：**把運算搬到資料旁邊，而不是把資料搬到運算旁邊。**

## 5. 容錯：壞了就重做

這是 MapReduce 最聰明的地方，因為它**不需要任何共識演算法**。

- **Worker 掛掉**：master 定期 ping 每個 worker，沒回應就判定它死了。
  - 它手上**進行中**的 task 全部重設成閒置，交給別人重做。
  - 它**已完成的 map task 也要重做**，因為輸出存在那台機器的本機硬碟上，機器死了就讀不到。
  - 它**已完成的 reduce task 不用重做**，因為輸出已經寫進有複本的 GFS。
- **為什麼重做是安全的**：mapFn 和 reduceFn 是**確定性、沒有副作用**的純函式，同一個輸入跑兩次結果一樣。輸出先寫到暫存檔，完成後用**原子 rename** 改成正式檔名（第 6 堂），所以就算兩個 worker 做了同一個 task，最後也只會留下一份完整結果。
- **Straggler（拖油瓶）**：硬碟快壞了、機器被別的工作搶資源，都會讓某個 task 慢得離譜。工作快結束時，master 會把還在跑的 task **另外派一份備份**（backup task，Hadoop 叫 speculative execution），誰先做完就用誰的。原論文裡，關掉這個機制的排序測試要多花 44% 的時間。
- **Master 掛掉**：原論文的做法很直接，就是整個工作失敗、讓使用者重跑。Master 只有一台，掛的機率很低，用簡單換取正確。對照第 42 堂的 Raft：etcd 這類系統必須一直在線，才要花大力氣做選主。

## 6. 小例子：算每個 URL 的 5xx 次數

兩個 split、R = 2，假設 hash 讓 /a 進 reducer 0、/b 進 reducer 1。map 只對狀態碼 ≥ 500 的紀錄發出 (URL, 1)：

| 階段 | Split 1：/a 200、/b 500、/a 500 | Split 2：/a 500、/b 200、/b 500 |
|---|---|---|
| Map 輸出 | (/b,1)、(/a,1) | (/a,1)、(/b,1) |
| 分區 | /a → p0；/b → p1 | /a → p0；/b → p1 |

| Reducer | Shuffle 後拿到 | Reduce 結果 |
|---|---|---|
| 0 | /a: [1, 1] | /a → 2 |
| 1 | /b: [1, 1] | /b → 2 |

如果加上 combiner，這個例子裡每個 split 的每個 URL 本來就只有一筆，看不出差別；但在 100 TB 的紀錄裡，熱門 URL 在每個 split 都可能出現幾萬次，combiner 能把它們先壓成一筆。

## 7. 用 goroutine 寫一個單機迷你版

把上面的流程縮小到一個 Go 程式，分散式的每個角色都看得到：

```go
func run(lines []string, R int) []map[string]int {
    parts := make([]chan KV, R)
    for i := range parts {
        parts[i] = make(chan KV, 1024)
    }

    // Map 階段：每行一個 goroutine（真實系統是每個 split 一個 task）
    var mwg sync.WaitGroup
    for _, line := range lines {
        mwg.Add(1)
        go func(l string) {
            defer mwg.Done()
            for _, kv := range mapFn(l) {
                h := fnv.New32a()
                h.Write([]byte(kv.Key))
                parts[h.Sum32()%uint32(R)] <- kv // partition：同一個 key 永遠進同一個 reducer
            }
        }(line)
    }
    go func() { mwg.Wait(); for _, p := range parts { close(p) } }()

    // Reduce 階段：每個 partition 一個 goroutine
    results := make([]map[string]int, R)
    var rwg sync.WaitGroup
    for i := 0; i < R; i++ {
        rwg.Add(1)
        go func(i int) {
            defer rwg.Done()
            groups := map[string][]int{} // shuffle + 分組
            for kv := range parts[i] {
                groups[kv.Key] = append(groups[kv.Key], kv.Val)
            }
            results[i] = map[string]int{}
            for k, vs := range groups {
                results[i][k] = reduceFn(k, vs)
            }
        }(i)
    }
    rwg.Wait()
    return results // 就像 R 個 part-0000x 檔案
}
```

單機版少了最難的部分：機器會壞、網路會斷、要把中間結果落地。想真正練一次，**MIT 6.5840（分散式系統）的 Lab 1 就是用 Go 實作 MapReduce 的 coordinator 和 worker**，包含 worker 當掉時的重派，很適合你目前「由下往上」學系統的路線，後面幾個 Lab 還會做 Raft（第 42、43 堂）。

## 8. 限制，以及後來的發展

- **每一步都寫硬碟**：一個 MapReduce 工作的輸出寫進 HDFS，下一個工作再讀出來。機器學習、PageRank 這種要迭代幾十次的演算法，就是幾十次完整的讀寫，非常慢。→ 下一堂的 **Spark**：把中間結果留在記憶體，用 DAG 描述多個步驟。
- **只能批次**：要等整批資料到齊才開始，延遲以分鐘、小時計。→ **串流處理**（Flink、Kafka Streams，第 59 堂會碰到 Kafka）。
- **手寫 map/reduce 很囉嗦**：→ **Hive**（把 SQL 翻成 MapReduce）、Pig。
- **Hadoop** 是 MapReduce 和 GFS 的開源版（HDFS + YARN + MapReduce），曾經是大數據的代名詞。Google 內部早就改用更新的系統，對外的後代是 **Cloud Dataflow / Apache Beam**。
- 但它的思想到今天都還在：**分區 → 本地處理 → shuffle → 彙總**。BigQuery、Spark、分散式資料庫裡的每一個 GROUP BY 和 JOIN，底層都有一次 shuffle。

## 9. 連結你的工作

- **雲端**：想跑 Hadoop/Spark 不必自己架叢集，AWS 有 **EMR** 和 **Glue**，GCP 有 **Dataproc** 和 **Dataflow**，Azure 有 **HDInsight**。都是「開一群機器跑完就關」，按用量計費。
- **ERP 報表**：幾百萬張發票、幾十 GB 的資料，一台 Postgres 或 DuckDB 加上好的索引和列式儲存（第 54 堂）通常就夠了，分散式的協調和 shuffle 成本反而會讓它變慢。一句老話：**你的資料多半不是大數據**。真正的門檻大約是一台機器的硬碟或記憶體放不下、或單機算不完的時候。
- **文件擷取批次**：把幾萬份上傳的 PDF 丟給 Gemini 或 OpenAI 擷取，天然就是 MapReduce 的形狀：map = 每份文件擷取欄位，reduce = 依供應商或月份彙總。但要注意 **map 裡有副作用**（呼叫付費 API），而框架的容錯是靠「重做」，這兩者會衝突，今天第 3 題就是這個情境。
- **Docker / Kubernetes**：Kubernetes 的 **Job**（設定 `completions` 和 `parallelism`）可以當成簡化版的 map 階段：一堆 Pod 各處理一片資料，失敗就重試。重試安全的前提一樣是每片工作要**冪等**。

## 10. 一句話總結

**MapReduce 讓工程師只寫 map 和 reduce 兩個純函式，框架負責把資料切片、依 key 分區、跨機器 shuffle 和排序，並靠「把壞掉或太慢的 task 重做一次」來容錯；它的限制是每步都落地硬碟、只能批次，後來由 Spark 和串流系統接手。**

下一堂：**Spark 與 DAG**，看怎麼把多個 MapReduce 步驟串成一張圖、留在記憶體裡跑。

## 11. 小測驗

1. 你要算「每個城市的平均訂單金額」。同事為了減少 shuffle，加了一個 combiner：每台 map 機器先算出本地每個城市的平均值，reducer 再把各台送來的平均值取平均。這樣做錯在哪？請舉一個小數字的反例，並說明怎麼改才正確。
2. Worker 掛掉時，為什麼它**已完成的 map task** 要重做，但**已完成的 reduce task** 不用？如果改成把 map 的中間結果也寫進 HDFS（3 份複本），會得到什麼、又付出什麼？
3. 你用 MapReduce 風格批次處理 10 萬份 PDF：map 呼叫 Gemini API 擷取發票欄位，reduce 依供應商彙總。框架開著 speculative execution，月底帳單顯示 API 呼叫次數比 PDF 數多了大約 8%，但最終結果完全正確。為什麼會這樣？你會怎麼改？

<details><summary>參考答案</summary>

1. **錯在平均值沒有結合律**，「平均的平均」只有在每組筆數相同時才剛好等於總平均。反例：吉隆坡的訂單，A 機器有 100 和 200（本地平均 150，2 筆），B 機器只有 900（本地平均 900，1 筆）。平均的平均 = (150 + 900) ÷ 2 = 525，真正的平均 = (100 + 200 + 900) ÷ 3 = **400**。**改法**：combiner 輸出 **(總和, 筆數)**，例如 A 送出 (300, 2)、B 送出 (900, 1)；reducer 把總和、筆數各自加起來得到 (1200, 3)，最後才相除得 400。原則：combiner 的輸出格式要和 map 的輸出一樣，而且運算要滿足結合律和交換律。中位數連這招都沒有，只能不用 combiner，或接受 t-digest 這類近似演算法。

2. **Map 的輸出存在那台 worker 的本機硬碟**，機器死了，還沒拉取的 reducer 就拿不到，只能重算；而且 master 無法確定每個 reducer 都已經拉完，所以全部重做最保險。**Reduce 的輸出寫進 GFS/HDFS**，本來就有 3 份複本，機器死了資料還在，不用重做。**改寫進 HDFS 的得失**：得到的是 worker 掛掉時不用重算 map，長時間、昂貴的 map 工作比較安心；付出的是每份中間資料都要多寫兩份、多走兩次網路，而中間資料用完就丟，正常情況（絕大多數時候機器不會壞）下整個工作明顯變慢。MapReduce 的取捨是**優化正常路徑、讓罕見的故障路徑付出代價**。Spark 的 shuffle 檔案也一樣放在本機，靠重算 lineage 來容錯（下一堂）。

3. **原因**：框架的容錯假設 map 是**沒有副作用的純函式**，所以它放心地把同一個 task 跑兩次：speculative execution 對慢的 task 派備份，worker 掛掉或逾時也會重派。兩份都做完時，框架只保留一份**輸出**，所以結果正確；但兩份都已經**呼叫過 API**，錢已經花了。8% 大約就是被備份或重試的 task 比例。**改法**（可以組合使用）：(1) 這個工作**關掉 speculative execution**，並放寬逾時，避免慢的 API 呼叫被誤判成 straggler；(2) **以檔案內容的雜湊（例如 SHA-256）當快取鍵**，把擷取結果存進物件儲存或 Redis，map 先查快取、有就直接用，讓重做幾乎不花錢，重跑整個工作也便宜；(3) 進一步把「呼叫 API」這個有副作用的步驟從批次框架抽出來，改成工作佇列加去重（第 59 堂的 Kafka 或 SQS），批次工作只讀擷取好的結果；(4) 順便設好並行上限，避免觸發 API 的速率限制、造成更多重試。

</details>
