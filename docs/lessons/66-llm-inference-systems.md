# 第 66 堂：LLM 推論系統（KV Cache、PagedAttention / vLLM、Continuous Batching）

> 位置：**進階主題第六堂**，也是第 61～66 堂這組進階主題的最後一堂。它幾乎用上整套課程：第 4～5 堂的虛擬記憶體與 copy-on-write、第 2 堂的排程、第 10 堂的記憶體階層、第 55 堂的 GPU、第 58 堂的 MPI 集體通訊、第 59～60 堂的佇列與任務系統，以及第 65 堂的 RAG。主題是：**你呼叫一個 ChatGPT 類的 API 時，伺服器端怎麼讓一張很貴的 GPU 同時服務幾十個人。**

## 0. 先公布第 65 堂測驗答案

1. **(a)** 100 萬 × 768 維 × 4 位元組 = 約 **3.07GB**，光是向量本身就要 3GB 記憶體，還沒算索引。暴力搜尋每次查詢要算 100 萬次內積，每次 768 個乘加，總共約 **7.7 億次乘加**。就算有 SIMD（第 54 堂），單核心也要幾十到幾百毫秒，而且每秒 1000 個查詢就需要非常多 CPU。**(b)** ANN（近似最近鄰）只檢查一小部分「最有希望」的候選，速度快上百倍，代價是**不保證找到真正最近的那幾個**。**recall@10** 就是「ANN 找到的 10 個裡，有幾個真的在正確答案的前 10 名裡」，例如找回 9 個就是 0.9。做法：先用暴力搜尋對一批測試查詢算出正確答案，再拿 ANN 的結果去比，一邊調參數一邊看 recall 和延遲。

2. **(a)** HNSW 是多層圖：最上層點很少、連線很長，最下層有全部的點、連線很短。查詢從最上層的入口點開始，**貪婪地**一直往離查詢更近的鄰居走，走不動了就下降一層繼續，最後在第 0 層用大小為 ef_search 的候選清單做較仔細的搜尋。**M** 是每個點保留的鄰居數，越大越準、越吃記憶體；**ef_construction** 是建索引時的候選清單大小，越大圖品質越好、建得越慢；**ef_search** 是查詢時的候選清單大小，越大 recall 越高、查詢越慢。**(b)** nprobe = 1 只看離查詢最近的那**一個**簇。但真正的最近鄰常常落在**簇的邊界**另一側，屬於隔壁的簇，只看一個就漏掉了。把 nprobe 調大（例如 nlist 的 1%～10%）會多看幾個簇，recall 上升，但掃描的向量變多，延遲也跟著上升。**(c)** PQ 把 768 維切成例如 96 段，每段 8 維；每一段用 k-means 學出 256 個代表向量，存的時候只記「最像哪一個」，也就是 1 個位元組。一個向量從 768 × 4 = 3072 位元組變成 **96 位元組，壓縮 32 倍**，100 萬個向量從 3GB 變成約 96MB。代價是距離變成近似值，recall 會下降，常見做法是先用 PQ 找出幾百個候選，再用原始向量**重新排序（rerank）**。

3. **(a)** HNSW 索引先找出最近的 ef_search 個候選（pgvector 預設 40），**再**套用 `tenant_id = 42` 的過濾（後過濾）。如果租戶 42 只占全部資料的 1%，40 個候選裡平均不到 1 個屬於它，所以只回傳很少的結果，甚至 0 筆。**(b)** 解法任選兩種：調高 `hnsw.ef_search`（例如 400），讓候選夠多，代價是變慢；pgvector 0.8 以上開啟 **iterative scan**（`SET hnsw.iterative_scan = relaxed_order`），結果不夠時自動繼續往下找；大租戶用**分區表或 partial index**（`CREATE INDEX ... WHERE tenant_id = 42`），讓每個租戶有自己的索引；租戶很小時乾脆**不用向量索引**，先用 `tenant_id` 的 B-tree 索引篩出幾千筆，再精確計算距離。專用向量資料庫（Qdrant、Milvus）則有在圖搜尋**過程中**就套用過濾條件的機制。**(c)** 不能。不同模型產生的向量在**不同的空間**，維度可能也不同，就算維度一樣，兩個模型的「方向」意義也完全不一樣，新舊向量互相比距離沒有意義。要用新模型**重新產生所有文件的 embedding**，建新的索引或新欄位，雙寫一段時間，切換後再刪掉舊的。這就像資料庫的 schema migration。

## 1. LLM 怎麼產生文字：一次一個 token

LLM（大型語言模型）是一個很大的神經網路，輸入一串 token（字或字的片段），輸出「下一個 token 的機率」。產生一段回答，就是**重複**這件事：

~~~
輸入：「吉隆坡的天氣」
第 1 步 → 「很」
第 2 步 →「吉隆坡的天氣很」→「熱」
第 3 步 →「吉隆坡的天氣很熱」→「，」
...直到產生結束符號，或達到 max_tokens
~~~

所以推論分成兩個階段，特性完全不同：

| 階段 | 做什麼 | 特性 | 影響的指標 |
|---|---|---|---|
| **Prefill** | 一次處理整個 prompt（可能幾千個 token） | **運算密集**，矩陣乘法很大，GPU 吃滿 | **TTFT**（第一個 token 多久出來） |
| **Decode** | 每次只產生 **1 個** token，重複幾百次 | **記憶體頻寬密集**，每步都要讀完整份權重 | **TPOT / ITL**（每個 token 的間隔） |

### 1.1 為什麼 decode 卡在記憶體頻寬

以 8B 參數、FP16 的模型為例，權重約 16GB。decode 每產生一個 token，GPU 要把這 16GB **全部從 HBM 讀一遍**，但每個權重只做一次乘加。

一張 H100 的 HBM 頻寬約 3.35TB/s：

~~~
16GB ÷ 3.35TB/s ≈ 4.8ms  → 單一請求最多約每秒 200 個 token
~~~

運算單元大部分時間在**等資料**，這就是第 10 堂「記憶體牆」的極端版本。

解法很直覺：**一次讀權重，同時算很多個請求**。batch 裡有 32 個請求，讀一次權重就產生 32 個 token，吞吐量接近 32 倍，每個請求的速度幾乎不變。所以 LLM 推論伺服器的核心工作就是：**把 batch 塞得越滿越好**。

但能塞多少，被另一個東西限制：KV cache。

## 2. KV Cache：用記憶體換運算

Transformer 的 attention 層，每個 token 都要和**前面所有 token** 做比較。每個 token 在每一層會算出兩個向量：**K（Key）** 和 **V（Value）**。

如果每產生一個新 token 都把前面的 K、V 重算一次，第 1000 個 token 就要重算 999 個，越後面越慢。所以推論系統把算過的 K、V **存起來**，新 token 只要算自己的那一份，再和存好的比較。這份暫存就叫 **KV cache**。

### 2.1 KV cache 有多大

~~~
每個 token 的大小 = 2（K 和 V）× 層數 × KV head 數 × 每個 head 維度 × 每個數字的位元組
~~~

例子：

| 模型 | 層數 | KV head | head 維度 | 每 token（FP16） | 4096 token |
|---|---|---|---|---|---|
| Llama 2 7B | 32 | 32 | 128 | 2×32×32×128×2 = **512KB** | **2GB** |
| Llama 3 8B（GQA） | 32 | 8 | 128 | 2×32×8×128×2 = **128KB** | **512MB** |

**一個請求**的 KV cache 就可能和模型的一大塊權重一樣大。GPU 記憶體扣掉權重後，剩下的空間能放多少 KV cache，就決定了**同時能服務幾個請求**。

**GQA（Grouped-Query Attention）**讓多個 query head 共用同一組 K/V head，KV cache 直接縮小好幾倍，這是近年模型普遍採用它的主因。KV cache 也可以量化成 FP8，再省一半。

## 3. PagedAttention：把作業系統的分頁搬到 GPU

舊式推論系統替每個請求**預先配置一塊連續記憶體**，大小是「最大長度」（例如 4096 個 token）。問題就是第 4～5 堂的老問題：

- **內部碎片**：使用者只問一句話、回答 200 個 token，卻占了 4096 個 token 的空間。
- **外部碎片**：大小不一的連續區塊配置、釋放之後，剩下很多零碎空洞，放不下新的大區塊。

vLLM 的論文（2023）量測發現，舊系統有 **60%～80%** 的 KV cache 記憶體被浪費。

**PagedAttention** 的做法跟作業系統的虛擬記憶體一模一樣：

~~~mermaid
flowchart LR
    subgraph REQ_A["請求 A 的 block table"]
        A0["邏輯 block 0"] 
        A1["邏輯 block 1"]
        A2["邏輯 block 2"]
    end
    subgraph GPU["GPU 上的實體 KV block 池"]
        P7["實體 7"]
        P2["實體 2"]
        P9["實體 9"]
        P4["實體 4（空）"]
    end
    A0 --> P7
    A1 --> P2
    A2 --> P9
~~~

| 作業系統（第 4 堂） | vLLM |
|---|---|
| 分頁（page，4KB） | KV block（例如每塊 16 個 token） |
| 頁表（page table） | block table |
| 實體頁框 | GPU 上的實體 block |
| 用到才配置（demand paging） | 產生到新 block 時才配置 |
| `fork` 的 copy-on-write（第 5 堂） | 共享前綴的 copy-on-write |
| swap 到磁碟 | KV block 換到 CPU 記憶體，或丟掉之後重算 |

效果：只有每個請求的**最後一個 block** 會有少量浪費，論文報告浪費降到 **4% 以下**。省下的記憶體可以放更多請求，batch 更大，吞吐量就上去了。

### 3.1 Prefix caching：共享開頭

很多請求有**一樣的開頭**：同一段 system prompt、同一份 RAG 文件、多輪對話的前幾輪。PagedAttention 讓不同請求的 block table 指向**同一批實體 block**，用參考計數管理，需要修改時才複製一份（copy-on-write）。

結果是：一樣的前綴只算一次 prefill、只存一份，TTFT 大幅下降。很多雲端 API 對「命中快取的輸入 token」收比較低的價錢，背後就是這個機制。

## 4. Continuous Batching：每一步都重新排程

### 4.1 靜態批次的問題

~~~
請求 A：回答 30 個 token
請求 B：回答 500 個 token
請求 C：回答 40 個 token

靜態批次：A、B、C 一起開始 → A、C 在第 40 步就做完了
          但要等 B 做到第 500 步，整批才結束，新請求才能進來
          → A、C 的位置空轉 460 步
~~~

### 4.2 Continuous batching（iteration-level scheduling）

2022 年的 **Orca** 論文提出：排程單位不是「一個請求」，而是「**一次 decode 迭代**」。每產生一個 token，排程器就看一次：

- 誰產生了結束符號 → 馬上移出，釋放它的 KV block。
- 等待佇列裡有人、而且還有空的 KV block → 馬上加入。

~~~mermaid
sequenceDiagram
    participant Q as 等待佇列
    participant S as 排程器（每一步）
    participant G as GPU batch
    Note over G: 第 n 步：A B C D
    G-->>S: A 產生結束符號
    S->>G: 移出 A，釋放 KV block
    Q->>S: E 在排隊
    S->>G: 加入 E（先做它的 prefill）
    Note over G: 第 n+1 步：E B C D
~~~

這就像第 2 堂的 CPU 排程從「一個工作做完才換下一個」變成「時間片輪轉」。GPU 一直保持滿載，吞吐量通常比靜態批次高好幾倍。

### 4.3 記憶體不夠時：搶占

KV block 用完了，但 batch 裡的請求還在變長，怎麼辦？vLLM 會**搶占（preempt）**某些請求：把它的 KV block 換到 CPU 記憶體（swap），或直接丟掉、之後重新 prefill（recompute）。這和作業系統記憶體不足時把頁換出去是同一個決策。

### 4.4 Chunked prefill 與 P/D 分離

新請求帶著 3 萬 token 的長文件進來，它的 prefill 要好幾百毫秒，這段時間其他使用者的 decode 全部卡住。兩種常見解法：

- **Chunked prefill**：把長 prompt 切成小塊（例如每次 2048 個 token），和其他請求的 decode 混在同一步裡，每一步的時間有上限。
- **Prefill / Decode 分離（disaggregation）**：一群 GPU 專做 prefill，另一群專做 decode，中間透過高速網路傳 KV cache。兩種工作特性不同，分開後各自調整。

## 5. 模型放不進一張 GPU：平行化

70B 模型 FP16 要約 140GB，一張 80GB 的 GPU 放不下：

| 方法 | 怎麼切 | 通訊 |
|---|---|---|
| **Tensor parallelism** | 把每一層的矩陣切給多張 GPU 一起算 | 每一層都要 **all-reduce**（第 58 堂），需要 NVLink 這類高速互連，通常限一台機器內 |
| **Pipeline parallelism** | 不同的層放在不同 GPU，像生產線 | 只傳層與層之間的結果，可跨機器 |
| **量化** | 權重用 INT8 / INT4 / FP8 存 | 不切，直接變小；也讓 decode 讀的位元組變少、變快 |

另一個常見加速：**speculative decoding**。先用小模型快速猜好幾個 token，再讓大模型**一次驗證**（驗證是平行的，像 prefill），猜對就一次前進好幾步。輸出結果和大模型自己生成的分佈一樣，只是更快。

## 6. 連到你熟悉的實務

### 6.1 Docker 跑 vLLM

~~~bash
docker run --gpus all -p 8000:8000 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  vllm/vllm-openai:latest \
  --model Qwen/Qwen2.5-7B-Instruct \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.90 \
  --enable-prefix-caching
~~~

- 它提供 **OpenAI 相容的 API**（`/v1/chat/completions`），你原本呼叫 OpenAI 的程式改 base URL 就能用。
- `--gpu-memory-utilization`：扣掉權重後，剩下的記憶體幾乎都拿去切成 KV block。啟動 log 會告訴你總共有多少 block、最多能同時放多少個 token。
- `--max-model-len` 越大，單一請求能用的 KV cache 越多，但不是預先配置，所以不會直接浪費。
- `/metrics` 提供 Prometheus 指標，包括 TTFT、每個 token 間隔、執行中與等待中的請求數、KV cache 使用率。

同類的系統還有 SGLang、TensorRT-LLM、Hugging Face TGI，本機玩可以用 Ollama 或 llama.cpp。

### 6.2 Go：串流讀取與量測 TTFT

~~~go
req, _ := http.NewRequestWithContext(ctx, "POST", "http://localhost:8000/v1/chat/completions", body)
req.Header.Set("Content-Type", "application/json")
start := time.Now()
resp, err := http.DefaultClient.Do(req) // body 內設定 "stream": true
if err != nil {
	return err
}
defer resp.Body.Close()

sc := bufio.NewScanner(resp.Body)
first := true
for sc.Scan() {
	line := sc.Text() // Server-Sent Events：每行 "data: {...}"
	if !strings.HasPrefix(line, "data: ") || line == "data: [DONE]" {
		continue
	}
	if first {
		ttft.Observe(time.Since(start).Seconds()) // Prometheus 直方圖
		first = false
	}
	// 解析 JSON，把 delta 文字轉送給前端
}
~~~

重點：

- 一定要**串流**，不然使用者要等整段回答產生完才看到東西。
- 用 `context` 設逾時；使用者關掉頁面時取消 context，連線斷掉後 vLLM 會停止產生，**釋放 KV block** 給別人。
- 量 **TTFT** 和 **每個 token 的間隔**，看 p50 / p95 / p99，不要只看平均（第 61 堂）。

C# 一樣：`HttpClient.SendAsync(request, HttpCompletionOption.ResponseHeadersRead)`，再用 `StreamReader` 逐行讀，包成 `IAsyncEnumerable<string>` 用 `await foreach` 消費（第 52 堂）。

### 6.3 容量規劃的直覺

~~~
可同時服務的 token 數 ≈ (GPU 記憶體 × 使用率 − 權重) ÷ 每 token 的 KV 大小
~~~

例如 80GB × 0.9 − 16GB ≈ 56GB，Llama 3 8B 每 token 128KB → 約 45 萬個 token。平均每個請求（輸入 + 輸出）用 3000 個 token，大約可以同時跑 150 個請求。超過就排隊，這時你在第 59～60 堂學的佇列、限流、退避重試就派上用場。

## 7. 重點回顧

1. LLM 一次產生一個 token：**prefill** 吃運算、決定 TTFT；**decode** 吃記憶體頻寬、決定 TPOT。
2. decode 每步都要讀完整份權重，所以**批次越大越划算**；能塞多少被 KV cache 限制。
3. **KV cache** = 2 × 層數 × KV head × head 維度 × 位元組 × token 數；GQA、FP8 讓它變小。
4. **PagedAttention** 把虛擬記憶體分頁搬到 GPU：固定大小 block + block table，浪費從 60%～80% 降到 4% 以下；**prefix caching** 用 copy-on-write 共享相同開頭。
5. **Continuous batching** 每一步重新排程，做完就移出、新的馬上補進；記憶體不夠就搶占（swap 或重算）；長 prompt 用 **chunked prefill** 或 **P/D 分離**。
6. 大模型用 tensor / pipeline parallelism 和量化；用戶端要串流、可取消，並量 TTFT 與 TPOT 的分佈。

## 8. 第 61～66 堂進階主題收束

這六堂其實是同一件事的六個面向：**把前 60 堂學的底層原理，放進真實的大型系統裡看。**

| 堂次 | 主題 | 主要用到的底層原理 |
|---|---|---|
| 61 | eBPF 與可觀測性 | 系統呼叫、核心、容器 |
| 62 | 一致性雜湊與分散式快取 | 分片、複寫、一致性 |
| 63 | Spanner 與 TrueTime | 時鐘、Paxos、2PC、MVCC |
| 64 | 物件儲存 | 檔案系統、複寫、erasure coding、SIMD |
| 65 | 向量資料庫 | 索引、分片、SIMD、GPU |
| 66 | LLM 推論系統 | 虛擬記憶體、排程、GPU、集體通訊 |

你會發現同一批想法一直出現：**分頁與間接層**（page table、slot、PG、block table）、**用算的取代查表**（一致性雜湊、CRUSH）、**最後一步才提交**（WAL、S3 元資料、multipart）、**承認不確定再設法界定它**（TrueTime、ANN 的 recall）、**排程器決定吞吐量**（CPU、work stealing、continuous batching）。

接下來照原本的規劃繼續，下一組候選主題依序是：分散式追蹤 / OpenTelemetry、Kubernetes 排程器與控制迴圈、Linux 網路堆疊（XDP / DPDK）、分散式檔案系統（GFS / HDFS）、串流處理（Flink、watermark），以及 PostgreSQL 內部實作導讀。第 67 堂從**分散式追蹤 / OpenTelemetry** 開始，正好接上第 61 堂的可觀測性，並把這堂的 TTFT 量測延伸成跨服務的追蹤。

## 9. 小測驗（答案下一堂公布）

1. 你用一張 80GB 的 GPU 跑 Llama 3 8B（32 層、8 個 KV head、head 維度 128、FP16 權重約 16GB）。**(a)** 每個 token 的 KV cache 有多大？一個 8192 token 的請求要多少？大約能同時放幾個這樣的請求？**(b)** 為什麼 batch 從 1 加到 32，總吞吐量幾乎變成 32 倍，但每個請求的速度幾乎沒變慢？

2. 你接手一個舊的推論服務，它用靜態批次（每批 8 個請求），並替每個請求預先配置 4096 個 token 的 KV cache。**(a)** 一批裡有一個請求要產生 2000 個 token，其他 7 個只要 50 個，會發生什麼事？continuous batching 怎麼解決？**(b)** 預先配置 4096 個 token 有什麼浪費？PagedAttention 借用了作業系統的哪個機制來解決？**(c)** 你的每個請求都帶同一段 2000 token 的 system prompt，vLLM 可以怎麼省下時間和記憶體？

3. 你的 Go 聊天服務接在 vLLM 後面。最近加了「上傳長文件摘要」功能後，聊天使用者抱怨回答會突然卡住好幾百毫秒，新對話的第一個字也變慢。**(a)** 為什麼會這樣？給兩種解法。**(b)** 你要在 Go 服務裡量哪兩個延遲指標？為什麼只看「平均總延遲」不夠？

<details><summary>參考答案</summary>

1. **(a)** 每個 token 的 KV cache = 2（K 和 V）× 32 層 × 8 個 KV head × 128 維 × 2 位元組 = **131,072 位元組 = 128KB**。8192 個 token 就是 128KB × 8192 = **1GB**。80GB 扣掉 16GB 權重，剩約 64GB，理論上可以同時放約 **64 個**滿 8K 的請求；實際上還要留空間給啟動值（activation）和 CUDA 執行環境，所以會再少一些。如果模型沒有 GQA（32 個 KV head），每個 token 會是 512KB，同時只放得下約 16 個，這就是 GQA 對推論這麼重要的原因。**(b)** decode 每產生**一個** token，就要把 16GB 的權重從 HBM 全部讀一遍，但每個權重只做一兩次乘加，運算量很小，瓶頸在**記憶體頻寬**，GPU 的運算單元大多在等資料。批次處理讓同一次讀進來的權重同時服務 32 個請求，讀一次權重產生 32 個 token，吞吐量接近變成 32 倍，而單一請求的速度幾乎不變。直到 batch 大到運算量追上頻寬，或 KV cache 塞滿記憶體為止。

2. **(a)** 靜態批次要等整批**最慢**的請求做完，才能換下一批。那個要產生 2000 個 token 的請求跑完前，其他 7 個早就在第 50 步結束了，它們的位置**空轉** 1950 步，GPU 利用率很低；排隊中的新請求也要等很久才能開始，延遲變高。**continuous batching（iteration-level scheduling）**每產生一個 token 就重新排程一次：誰做完就立刻移出，排隊的新請求馬上補進空位，GPU 一直保持滿載。**(b)** 預先配置最大長度，大部分請求根本用不到 4096 個 token，保留了卻沒用的空間是**內部碎片**；不同請求的連續大區塊配置與釋放，還會造成**外部碎片**，論文量測舊系統 60%～80% 的 KV 記憶體被浪費。PagedAttention 借用**虛擬記憶體分頁**（第 4 堂）：KV cache 切成固定大小的 block（例如每塊 16 個 token），每個請求有一張 **block table**，把「邏輯 block」對應到 GPU 上任意位置的「實體 block」，用到才配置，最後一塊才會有少量浪費。**(c)** 這 2000 個 token 的 system prompt 每個請求都一樣，它們的 KV cache 也一模一樣。用 **prefix caching**：第一次算完後保留那些 block，之後的請求在 block table 裡**直接指向同一批實體 block**，用參考計數管理；某個請求要改寫共享 block 時才**複製一份（copy-on-write）**，跟第 5 堂 `fork` 的 COW 一樣。這樣省下重算 2000 個 token 的 prefill 時間（TTFT 大幅下降）和重複存放的記憶體。

3. **(a)** 長文件的 prompt 有好幾萬個 token，它的 **prefill** 是一大塊運算密集的工作。如果整段一次做，那幾百毫秒裡 GPU 都在算它，其他正在 decode 的請求**一個 token 都吐不出來**，所以聊天使用者看到輸出卡住，新請求的 TTFT 也被拉長。解法任選兩種：**chunked prefill**，把長 prompt 切成例如每次 512～2048 個 token，和其他請求的 decode 混在同一個 batch 裡，每一步的時間都有上限；**prefill / decode 分離（disaggregation）**，用不同的 GPU 群分別處理 prefill 和 decode，再把 KV cache 傳過去；把長文件請求**導到另一個獨立的部署**（不同的佇列或模型實例）；限制單一請求的最大輸入長度或做排隊優先權。**(b)** 量 **TTFT（Time To First Token）**：從送出請求到收到第一個 token，決定使用者覺得「有沒有反應」；以及 **TPOT / ITL（每個輸出 token 的間隔）**：決定文字吐出來順不順。兩個都要看 **p50、p95、p99** 的分佈（第 61 堂的直方圖），不能只看平均，因為平均延遲會把「大部分很快、少數卡好幾秒」的情況蓋掉，而使用者抱怨的正是那些尾端延遲。另外總延遲會隨輸出長度變化，一個回答 20 字、一個回答 2000 字，總時間沒有可比性，拆成 TTFT 和 TPOT 才能看出問題在 prefill 還是 decode。

</details>
