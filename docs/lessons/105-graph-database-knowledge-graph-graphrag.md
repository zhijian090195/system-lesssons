# 第 105 堂：圖資料庫與知識圖譜底層（Index-Free Adjacency、Property Graph vs RDF、BFS/最短路徑與 GraphRAG）

> **整體架構定位**：這堂課站在 **儲存引擎與 B+Tree 索引（第 23～25 堂）**、**查詢優化器與 Join 演算法（第 32～33 堂）**、**CPU 快取局部性與分散式分片（第 10、35、62 堂）** 以及 **向量資料庫與 LLM 檢索系統（第 65～66 堂）** 的交匯處，回答一個關鍵問題：**「當問題從『查一筆發票或使用者』變成『順著關係跳 4～6 層找間接關聯』時，為什麼關聯式資料庫會被 Join 拖垮？圖資料庫在磁碟和記憶體裡到底動了什麼手腳，又怎麼一路演變成 AI 時代的知識圖譜與 GraphRAG？」**

---

## 一、先感受痛點：為什麼關聯式資料庫最怕「多跳查詢（Multi-hop）」？

假設你正在幫企業做 ERP 與發票風控，手上有 `Company`（公司）和 `Transaction`（交易關係）兩張表。某天稽核突然問你：

> 「找出所有從 A 公司出發、**經過 4 層轉手交易**後連到的供應商，而且每層金額都大於 RM 10,000。」

在關聯式資料庫（PostgreSQL / SQL Server）裡，你必須寫 4 層 `JOIN` 或 `WITH RECURSIVE`。每一層「跳」到下一家公司時，資料庫引擎都得做兩件事：
1. 拿目前的 `to_company_id` 去查 **B+Tree 索引**（成本 $O(\log N)$，需要走過根節點、中間頁、葉節點）。
2. 把符合條件的紀錄拉出來，暫存成中間結果集，再準備做下一層 Join。

如果平均每家公司有 $d = 20$ 家往來對象，跳 $k = 4$ 層，就算沒有環，理論分支量就來到 $20^4 = 160{,}000$ 條路徑。更糟的是，每次 B+Tree 查找都是 **邏輯上的隨機跳頁**，總成本接近 $O(d^k \log N)$，再加上中間結果集膨脹、大量 Buffer Pool 換頁，延遲很快就會從幾毫秒飆升到幾秒甚至超時。

**關聯式資料庫的強項是「集合運算與固定結構聚合」（例如算上個月總營收）**，但只要問題的核心變成 **「順著關係走很多步、且跳數事前不固定」**，每次都要回頭翻索引目錄就變得非常昂貴。

---

## 二、核心底層黑魔法：Index-Free Adjacency（免索引鄰接）

原生圖資料庫（Native Graph DB，如 Neo4j）的破局之道很直覺：**乾脆把「關係」本身變成磁碟與記憶體裡的一等公民，讓每個節點直接存著指向它鄰居關係的實體指標（或固定長度 Record ID）。**

先用一張圖對照兩者「跳一步」的底層路徑差異：

~~~mermaid
flowchart LR
  subgraph RDBMS["關聯式資料庫（每跳都要查全域索引）"]
    direction LR
    R1["公司 A<br/>(Table Row)"] -->|"拿外鍵查 B+Tree<br/>O(log N)"| IDX1["交易表索引<br/>(Global B+Tree)"]
    IDX1 -->|"跳到 Row"| R2["交易紀錄 -> 公司 B"]
    R2 -->|"再查一次 B+Tree<br/>O(log N)"| IDX2["交易表索引<br/>(Global B+Tree)"]
    IDX2 -->|"跳到 Row"| R3["公司 C"]
  end

  subgraph GRAPH["原生圖資料庫（Index-Free Adjacency）"]
    direction LR
    G1["Node A<br/>firstRelId = 42"] -->|"指標直達<br/>O(1) 偏移計算"| REL1["Rel #42<br/>src=A, tgt=B<br/>srcNext=57"]
    REL1 -->|"指標直達<br/>O(1)"| G2["Node B<br/>firstRelId = 91"]
    G2 -->|"指標直達<br/>O(1)"| REL2["Rel #91<br/>src=B, tgt=C"]
    REL2 -->|"指標直達<br/>O(1)"| G3["Node C"]
  end
~~~

### 1. 固定長度紀錄（Fixed-Size Records）怎麼做到 $O(1)$？
以 Neo4j 的經典儲存佈局為例，節點檔（`neostore.nodestore.db`）與關係檔（`neostore.relationshipstore.db`）都採用 **固定位元組長度** 設計：
- **Node Record**（約 15 bytes）：`inUse` 標記、`firstRelId`（第一條關聯邊的 ID）、`firstPropId`（第一個屬性區塊 ID）、`labels`。
- **Relationship Record**（約 34 bytes）：`startNode`、`endNode`、`type`、`firstPropId`，以及四個雙向鏈結指標：**`srcPrevRelId` / `srcNextRelId`** 與 **`tgtPrevRelId` / `tgtNextRelId`**。

因為每筆紀錄長度固定，**要讀 `Rel #42`，引擎只需要算 `offset = 42 * 34`**，直接去 Page Cache 抓那個位址——完全不用搜尋 B+Tree！每走一步的複雜度只取決於「這個節點自己有幾條邊」，**和全資料庫總共有 10 萬筆還是 100 億筆毫無關係**。這就是 **Index-Free Adjacency** 的真正含義。

> **別被名字騙了！三個常被誤解的工程真相：**
> 1. **「找起點」還是需要索引！** 當你寫 `MATCH (c:Company {taxId: 'IG12345'})-[*1..4]->(s)`，找到 A 公司這第一步仍然必須查 B+Tree／Hash 索引；免索引只發生在「找到起點之後，沿著邊往外走」的階段。
> 2. **邏輯 $O(1)$ ≠ 物理快！** 雖然 `Rel #42` 能用乘法算出偏移量，但如果它的鄰居散落在磁碟不同 8 KiB Page 上，你依然會吃下大量 **CPU Cache Miss 與 Random Disk I/O**（第 4、10 堂）。所以原生圖資料庫極度依賴 **Pagecache 把整個圖常駐記憶體**；而靜態/唯讀分析型圖引擎（如 DuckDB/Kuzu 裡的圖結構或 GraphX）常改用 **CSR（Compressed Sparse Row）**，把某節點的所有鄰居 ID 緊密排在同一段連續陣列裡，換取極佳的快取局部性。
> 3. **分散式圖分片的惡夢（Graph Partitioning）**：一般 SaaS 表可以照 `tenant_id` 或 `user_id` Hash 分片（第 35 堂），查詢幾乎不會跨機。但社交圖與供應鏈圖是高度互連的，**隨機一跳就可能撞上「邊切斷（Edge Cut）」**——把一次原本幾十奈秒的記憶體指標跳躍，直接劣化成好幾毫秒的網路 RPC 往返。因此很多大規模線上圖服務寧可買單機 TB 級 RAM 垂直擴展，也盡量不隨便做水平分片。

---

## 三、兩大資料模型對決：Property Graph（LPG）vs RDF / Triple Store

當你決定要存「知識與關係」時，會遇到兩大派系：

| 比較維度 | Property Graph（LPG，屬性圖） | RDF / Triple Store（語意網三元組） |
| --- | --- | --- |
| **基本單位** | Node（節點）+ Edge（有向邊）+ Key-Value 屬性 | `(Subject, Predicate, Object)` 三元組 |
| **邊上掛屬性** | **原生支援**（如 `[:ISSUED {amount: 12000}]`） | 傳統上不行，需透過 **Reification**（把邊再變節點）或 **RDF-star** |
| **識別方式** | 內部 ID + 自訂標籤（Label） | 全域 **URI / IRI**（天然適合跨組織合併資料） |
| **查詢語言** | **Cypher**、**GQL**（ISO/IEC 39075 標準，2024 發布）、Gremlin | **SPARQL** |
| **邏輯推論 / 本體論** | 較弱（多半靠應用層寫規則） | **強項**（原生支援 RDFS / OWL Ontology 自動推論） |
| **代表系統** | Neo4j、Memgraph、Kuzu、Amazon Neptune（PG 模式） | Apache Jena、GraphDB、Virtuoso、Blazegraph、Neptune（RDF 模式） |
| **最常見場景** | 詐欺偵測、供應鏈追蹤、即時推薦、ERP/權限關係 | 醫療/生技知識庫、政府開放資料、跨機構標準知識圖譜 |

**白話選型口訣**：
- 如果你的需求偏向 **「像寫業務程式一樣存交易金額、時間戳、狀態，然後跑快速路徑查詢」**（例如電商風控、MyInvois 交易網絡、微服務相依性），選 **Property Graph（LPG）**。
- 如果你的需求偏向 **「跨系統語意對齊、標準分類法與嚴格邏輯推論」**（例如 DICOM/醫療本體 SNOMED CT、ICD-10 疾病階層、法規條文推導），選 **RDF + OWL**。

---

## 四、核心走訪演算法：BFS、雙向 BFS、Dijkstra 與實戰地雷

### 1. 為什麼找「無權最短路徑」要改用雙向 BFS？
假設圖裡每個節點平均有 $b = 100$ 個鄰居，你要找兩家公司之間距離 $d = 6$ 的最短轉手路徑：
- **單向 BFS**：從起點一路往外擴張 6 層，最壞要展開 $b^d = 100^6 = 10^{12}$ 個狀態（一兆！直接爆記憶體）。
- **雙向 BFS（Bidirectional BFS）**：起點和終點**同時往彼此擴張各 3 層**，兩邊 frontier 一旦交會就找到最短路徑！展開量驟降至 $2 \times b^{d/2} = 2 \times 100^3 = 2{,}000{,}000$（兩百萬）——**差了整整 50 萬倍！**

~~~mermaid
flowchart LR
  subgraph UNI["單向 BFS：面積 ∝ b^d"]
    S1(("起點 S")) --> M1["... 一路擴張 d 層<br/>指數級膨脹 ..."] --> T1(("終點 T"))
  end

  subgraph BI["雙向 BFS：面積 ∝ 2 × b^(d/2)"]
    S2(("起點 S")) --> FS["擴張 d/2 層"]
    FS --> MEET{"交會點"}
    T2(("終點 T")) --> FT["擴張 d/2 層"]
    FT --> MEET
  end
~~~

### 2. 常見演算法速查表
- **BFS（廣度優先）**：無權重最短路徑、$k$-hop 鄰居探索。空間複雜度取決於最大層寬，高分支時容易吃爆 RAM。
- **DFS（深度優先）**：找環（Cycle Detection，例如循環假交易／死結偵測，呼應第 9 堂）、拓樸排序（建置系統相依順序，呼應第 101 堂）。
- **Dijkstra**：邊有非負權重（如手續費、網路延遲、道路距離）時的最短路徑，靠 **Min-Heap 優先佇列**達成 $O((V+E)\log V)$。
- **A\***：在 Dijkstra 的代價 $g(n)$ 上加上「到終點的啟發式下界 $h(n)$」（如地圖直線距離），大幅減少探索無關方向。

### 3. 上線前必防的三大圖查詢地雷
1. **環（Cycle）導致無限迴圈**：交易圖與推薦圖到處都是環（A→B→C→A），走訪一定要維護 `visited` 集合或路徑邊唯一性檢查（Cypher 預設走訪會避免在同一條路徑重複走同一條邊）。
2. **Supernode（超級節點）問題**：假如你追蹤金流，中間經過「大型銀行清算帳戶」或「蝦皮／電商平台帳號」，它連著 500 萬條邊。一條沒有限制的 BFS 撞上去會瞬間展開百萬節點、直接把查詢打掛。**防禦手段**：限制邊類型、加上時間窗濾除（只看最近 90 天）、設置 `maxDepth`（例如最多 4 層）、或把超級節點當成「阻斷/拆分節點」處理。
3. **別忘了 SQL 也能做輕量圖查詢**：PostgreSQL 的 `WITH RECURSIVE` 從 PG 14 起原生支援 **`CYCLE` 子句**防無窮迴圈。如果邊數只有幾十萬到數百萬、跳數 ≤ 3，直接用 PG 就不用多維運一套圖資料庫！

---

## 五、AI 時代的重頭戲：知識圖譜與 GraphRAG

在第 65 堂我們學過 **Vector RAG**：把文件切塊（Chunk）轉成 Embedding 向量丟進 HNSW 索引，查詢時找「語意最相近的 Top-K 塊」塞給 LLM。

但做過真實專案（例如分析幾百份商業合約、ERP 文件、或客服紀錄）的人很快會撞到 **傳統 Vector RAG 的兩個死角**：
1. **多跳關係拼不起來**：問「A 公司的哪一家間接合作夥伴同時出現在 2026 年違約紀錄裡？」——「A 公司與 B 公司簽約」在第 3 份文件，「B 公司委託 C 廠商」在第 47 份文件，「C 廠商違約」在第 188 份文件。單靠向量相似度，很難同時把這三塊跨文件拼在一起。
2. **全域聚合問題（Global Sensemaking）**：問「這 200 份文件整體最常出現的三大合規風險是什麼？」——向量 Top-K 只能抓到 5～10 段局部文字，LLM 看不到全貌。

**GraphRAG（Microsoft 2024 推廣的代表性架構）** 的解法是：**在索引階段就把非結構化文件蒸餾成「知識圖譜＋階層式社群摘要」，查詢時結合圖結構與向量檢索。**

~~~mermaid
flowchart TB
  subgraph IDX["索引階段（Offline Indexing，燒 Token 的重頭戲）"]
    DOC["原始文件<br/>(合約 / 發票 / 報告)"] --> CHUNK["切塊 (Chunking)"]
    CHUNK --> EXT["LLM 抽取<br/>實體 (Node) + 關係 (Edge)"]
    EXT --> ER["實體消歧 / 合併<br/>(Entity Resolution)"]
    ER --> KG["知識圖譜<br/>(Graph DB + Vector Index)"]
    KG --> COM["社群偵測 (如 Leiden)<br/>切分關聯群組"]
    COM --> SUM["LLM 生成每層<br/>社群摘要 (Community Reports)"]
  end

  subgraph QRY["查詢階段（Online Query）"]
    Q["使用者提問"] --> TYPE{"問題類型判斷"}
    TYPE -->|"局部多跳<br/>(Local Search)"| LOC["向量命中種子實體<br/>→ BFS 展開 1~2 跳子圖與原文塊"]
    TYPE -->|"全域總結<br/>(Global Search)"| GLO["掃描相關社群摘要<br/>→ Map-Reduce 彙整答案"]
    LOC --> LLM["LLM 生成有根據的回答"]
    GLO --> LLM
  end

  SUM --> GLO
  KG --> LOC
~~~

### 工程師必知的 GraphRAG 真實代價（別被 Demo 騙了）
1. **索引成本暴增**：純 Vector RAG 只需要跑一次便宜的 Embedding；GraphRAG 每份文件都要讓 LLM **讀一遍抽實體關係、再對每個社群寫摘要**，建索引成本往往貴 **10～100 倍**，且文件一更新就得局部重算社群摘要。
2. **實體消歧（Entity Resolution）才是最大髒活**：如果第 1 份文件寫「AICDE Solution」、第 2 份寫「AICDE」、第 3 份寫「Tee 的工作室」，LLM 沒把它們合併成同一個 Node，你的圖就會碎成三座孤島，多跳查詢直接漏答。實務上通常要結合 **標準化規則（如統一編號/TIN）、Embedding 相似度比對、以及 LLM 二次確認**。
3. **多租戶權限外洩風險（呼應第 98～99 堂）**：如果「社群摘要」是跨文件預先算好的，假設裡面不小心混入了一筆只有主管能看的機密合約，普通員工一跑 Global Search 就會透過摘要**把機密讀出來**！因此多租戶系統一定要把 ACL / `tenant_id` **綁在節點、邊、以及社群分區的邊界上**（隔離建圖或查詢時嚴格過濾後再即時聚合）。
4. **實務最穩的組合拳是 Hybrid RAG**：不需要「非黑即白」。多數生產系統採用 **BM25（精準關鍵字／發票號碼）＋ Vector（模糊語意）＋ Graph（實體多跳關係）**，三路結果用 RRF（Reciprocal Rank Fusion）融合排序，只有在真的需要全域盤點時才啟動昂貴的 Global Search。

---

## 六、C# / Go / Docker / 雲端實務對照

### 1. Go：安全呼叫 Neo4j（防 Cypher Injection ＋ 限深 ＋ 唯讀交易）
跟 SQL 一樣，**絕對不要用 `fmt.Sprintf` 拼 Cypher 查詢！** 一定要用參數化查詢，並且強制限制最大跳數（例如 `*1..4`），避免一條失控的查詢打穿整個圖：

```go
package main

import (
	"context"
	"fmt"
	"github.com/neo4j/neo4j-go-driver/v5/neo4j"
)

func findSuppliers(ctx context.Context, driver neo4j.DriverWithContext, taxID string, minAmt float64) ([]string, error) {
	session := driver.NewSession(ctx, neo4j.SessionConfig{AccessMode: neo4j.AccessModeRead})
	defer session.Close(ctx)

	res, err := session.ExecuteRead(ctx, func(tx neo4j.ManagedTransaction) (any, error) {
		// 參數化 $taxId、$minAmt；關係跳數硬性限制 1..4 並濾除金額過小邊（抗 Supernode 膨脹）
		cypher := `
			MATCH p = (start:Company {taxId: $taxId})-[rels:PAID*1..4]->(target:Company)
			WHERE all(r IN rels WHERE r.amount >= $minAmt)
			  AND start <> target
			RETURN DISTINCT target.taxId AS id, length(p) AS hops
			ORDER BY hops ASC
			LIMIT 50`
		result, err := tx.Run(ctx, cypher, map[string]any{
			"taxId":  taxID,
			"minAmt": minAmt,
		})
		if err != nil {
			return nil, err
		}
		var out []string
		for result.Next(ctx) {
			id, _ := result.Record().Get("id")
			hops, _ := result.Record().Get("hops")
			out = append(out, fmt.Sprintf("%s (hops=%d)", id, hops))
		}
		return out, result.Err()
	})
	if err != nil {
		return nil, err
	}
	return res.([]string), nil
}
```

> **補充（C# / .NET 與 PostgreSQL 替代方案）**：在 .NET 專案裡如果資料量還沒到需要獨立維運 Neo4j 的規模（例如 ERP 的 **BOM 物料清單展開**、組織審批鏈），可以直接用 Dapper / EF Core 呼叫 PostgreSQL 14+ 的 `WITH RECURSIVE ... CYCLE`：
> ```sql
> WITH RECURSIVE chain(company_id, depth) AS (
>   SELECT to_company_id, 1
>   FROM transactions
>   WHERE from_company_id = @StartId AND amount >= @MinAmt
>   UNION ALL
>   SELECT t.to_company_id, c.depth + 1
>   FROM chain c
>   JOIN transactions t ON t.from_company_id = c.company_id
>   WHERE c.depth < 4 AND t.amount >= @MinAmt
> )
> CYCLE company_id SET is_cycle USING path
> SELECT DISTINCT company_id, depth FROM chain WHERE NOT is_cycle LIMIT 50;
> ```
> **能少養一套有狀態資料庫，就少養一套！** 等到多跳查詢成為效能瓶頸、或需要複雜圖演算法（PageRank、Leiden 社群偵測）時，再引進 Neo4j / Kuzu / Neptune。

### 2. Docker 與雲端部署必調參數（Neo4j 記憶體帳本）
很多人第一次把 Neo4j 包進 Docker，最常犯的錯是沒分清楚 **JVM Heap** 與 **Pagecache**：
- **Pagecache**：直接快取磁碟上的 Node/Relationship/Property 檔案，**決定會不會一直打磁碟做 Random I/O**（理想上要能塞下熱圖檔）。
- **JVM Heap**：處理查詢暫存、交易狀態與 Cypher 執行計畫。

```yaml
services:
  neo4j:
    image: neo4j:5-community
    environment:
      - NEO4J_AUTH=neo4j/${NEO4J_PASSWORD}
      - NEO4J_server_memory_heap_initial__size=1G
      - NEO4J_server_memory_heap_max__size=2G
      - NEO4J_server_memory_pagecache_size=4G
    volumes:
      - neo4j_data:/data
    ports:
      - "7474:7474" # Browser UI
      - "7687:7687" # Bolt 二進位協定
```
*(記得容器的 `mem_limit` 要高於 Heap + Pagecache + OS 開銷，避免觸發 cgroup OOM Killer，呼應第 12 堂！)*

在雲端選型上：想免維運可看 **Neo4j AuraDB** 或 **Amazon Neptune**（同時支援 LPG 與 RDF）；如果只是單機或隨 App 打包的輕量分析／GraphRAG，嵌入式的 **Kuzu**（類似圖界的 DuckDB）或 PostgreSQL + **Apache AGE / pgvector** 往往更符合小團隊成本結構。

---

## 七、本堂重點總結

1. **圖資料庫解決的是「深層且不定跳數的關聯走訪」**：關聯式 DB 每跳一次要查 B+Tree（$O(\log N)$），多跳容易發生指數級中間結果膨脹。
2. **Index-Free Adjacency 是核心武器，但不是萬靈丹**：起點仍需索引；固定長度紀錄讓每跳邏輯上是 $O(1)$，但物理上仍會撞到 **Cache Miss / Random I/O**、**Supernode** 與 **跨機分散式分片（Edge Cut）** 難題。
3. **LPG（屬性圖）重業務與邊屬性，RDF 重語意互通與本體論推論**：查詢語言分別對應 Cypher/GQL/Gremlin 與 SPARQL。
4. **演算法要算帳**：找無權最短路徑優先用 **雙向 BFS**（把 $O(b^d)$ 砍到 $O(2 b^{d/2})$）；所有圖走訪務必防 **環**、限 **深度**、擋 **超級節點**。
5. **GraphRAG 補齊了 Vector RAG 的多跳與全域盲區**，但代價是高昂的建索引 Token 成本、棘手的 **Entity Resolution（實體消歧）**，以及必須嚴格隔離的多租戶社群摘要權限。

---

## 八、小測驗（共 3 題，答案將於第 106 堂開頭公布）

1. **Index-Free Adjacency 辨析與工程現實**：
   - (a) 有人說：「圖資料庫完全不用索引，所以不管查什麼都比 PostgreSQL 快。」這句話哪裡錯了？請從「**找起點**」與「**沿著邊跳躍（固定長度紀錄）**」兩階段說明。
   - (b) 為什麼把圖資料庫像一般 SaaS 表一樣做「水平分片（Sharding）」特別困難？又什麼是 **Supernode（超級節點）** 問題，實務上有哪兩種常見緩解手段？

2. **資料模型選型與雙向 BFS 計算量**：
   - (a) 以下兩個專案分別更適合 **Property Graph（LPG）** 還是 **RDF / Triple Store**？請寫出理由：
     1. 設計一個支援 MyInvois 風格的企業交易金流風控系統，需要在「付款邊」上記錄金額、幣別、時間與風險分數，並快速查 3 層內關聯帳戶。
     2. 整合多間醫院的病歷、DICOM 報告標籤與國際標準醫學本體（SNOMED CT / ICD-10），需要跨機構 URI 對齊並自動推論「所有屬於上呼吸道感染的子疾病」。
   - (b) 假設圖中每個節點平均有 $b = 50$ 個鄰居，要找出兩個節點間距離 $d = 4$ 的最短路徑，**單向 BFS** 與 **雙向 BFS** 在理想最壞情況下的展開節點數量大約各是多少？相差約幾倍？

3. **GraphRAG 架構與系統選型實戰**：
   - (a) 你幫客戶做了一套多租戶合約知識庫的 **GraphRAG**，上線後卻出現兩個嚴重問題：① 同一個供應商被拆成三個節點（「ABC Ltd」「ABC 有限公司」「ABC Sdn Bhd」），導致多跳查詢漏掉一半合約；② 一般員工問「公司今年有哪些主要風險？」時，回答竟意外總結了只有財務長有權限看的併購草約內容。請分別說明這兩個問題的根因與解法。
   - (b) 假設你只是要替一家中小企業做 ERP 的「BOM 物料清單展開（最多 4 層，資料量約 30 萬列）」，目前已經有 PostgreSQL 在跑，該立刻架一套 Docker Neo4j 嗎？請說明你的判斷與具體做法。

<details><summary>參考答案</summary>

1. **Index-Free Adjacency 辨析與工程現實**：
   - **(a)** 這句話混淆了兩個階段：
     - **找起點仍需索引**：像 `MATCH (c:Company {taxId: 'IG12345'})...` 必須透過 B+Tree 或 Hash 索引定位起點節點，並不是「完全不用索引」。
     - **沿著邊跳躍才是免索引（Index-Free Adjacency）**：原生圖資料庫使用固定長度紀錄（Node/Relationship Record 互存雙向鏈結指標 ID），從節點走到相鄰節點只需要做 `recordId * recordSize` 的偏移量計算，成本為 $O(1)$（不隨全表總筆數成長）。但若鄰居散落磁碟不同頁，仍會受 Random I/O 與 CPU Cache Miss 影響，因此聚合類查詢（如全表 SUM）往往反而不如列式或關聯式 DB 快。
   - **(b)** **水平分片困難**是因為圖高度互連，很難像 `tenant_id` 那樣完美切開；一旦跨機發生 **Edge Cut（邊切斷）**，一次原本幾十奈秒的記憶體指標跳躍就會退化成毫秒級網路 RPC。**Supernode（超級節點）** 是指連線度數極高的節點（例如清算中心、熱門帳號、平台節點），一旦被 BFS 撞上會展開百萬級鄰居導致查詢卡死或 OOM。常見緩解手段：① 查詢時強制過濾 **邊類型 / 時間窗 / 屬性條件** 並設定 **`maxDepth`**；② 對超級節點做資料建模拆分（如依日期或類別分桶掛子節點），或在特定走訪中將其列為阻斷節點／改用非同步批處理。

2. **資料模型選型與雙向 BFS 計算量**：
   - **(a)**
     1. **企業金流風控** → **Property Graph（LPG）**：邊上需要原生掛載多項屬性（金額、幣別、時間、風險分數），查詢語言 Cypher/GQL 表達多跳路徑非常直覺且適合即時走訪。
     2. **跨醫院醫學本體整合與推論** → **RDF / Triple Store**：天然使用全域 URI 識別概念、支援 OWL/RDFS 本體論自動邏輯推論（例如階層 `subClassOf` 推導），並方便遵循醫療標準進行跨機構資料互通。
   - **(b)** 平均分支係數 $b = 50$，目標距離 $d = 4$：
     - **單向 BFS**：約 $b^d = 50^4 = \mathbf{6{,}250{,}000}$ 個節點。
     - **雙向 BFS**：兩端各擴張 $d/2 = 2$ 層，約 $2 \times b^{d/2} = 2 \times 50^2 = 2 \times 2{,}500 = \mathbf{5{,}000}$ 個節點。
     - **差距**：$6{,}250{,}000 / 5{,}000 = \mathbf{1{,}250\text{ 倍}}$。

3. **GraphRAG 架構與系統選型實戰**：
   - **(a)**
     - ① **供應商分裂**：根因是缺乏健全的 **Entity Resolution（實體消歧／實體合併）**，導致同一實體產生多個孤立 Node。解法：建立正規化前處理（去除 Ltd / Sdn Bhd 等後綴、優先比對統一編號/TIN）、結合 Embedding 相似度聚類候選節點，再交由規則或 LLM 二次確認合併（保留別名清單 `aliases`）。
     - ② **越權外洩併購草約**：根因是離線預先生成的 **Global Search 社群摘要（Community Report）** 把不同權限層級的文件混在一起濃縮，導致查詢端無法剔除單一來源文件。解法：**在建立社群與摘要前先依權限邊界／租戶隔離切圖**（或在節點與邊上嚴格綁定 ACL 標籤，只針對該使用者有權存取的子圖即時或分群產生摘要），絕對不要把機密與公開文件混算成同一份預先快取摘要。
   - **(b)** **不需要立刻架 Neo4j**。30 萬列、最多 4 層的 BOM 展開規模完全在 PostgreSQL 的舒適圈內。直接使用 **PostgreSQL 14+ 的 `WITH RECURSIVE` 搭配 `CYCLE` 子句防循環**，並為 `parent_id` / `child_id` 建好複合索引即可輕鬆跑在幾毫秒內，還能省下多維運一套有狀態圖資料庫（備份、監控、Heap/Pagecache 調校、跨 DB 資料一致性）的成本。等未來跳數不固定且極深、資料規模成長數個量級，或需要頻繁執行圖演算法（社群偵測、PageRank）時再評估 Neo4j 或嵌入式 Kuzu。

</details>
