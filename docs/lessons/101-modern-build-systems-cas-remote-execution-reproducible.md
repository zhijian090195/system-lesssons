# 第 101 堂：現代建置系統、快取與 Monorepo 工程（Bazel/Nix、內容尋址儲存 CAS、遠端執行與可重現建置）

> **整體架構定位**：這堂課站在 **OS 檔案系統與容器隔離（第 6、12 堂）**、**網路 RPC 與內容分發（第 22、62 堂）**、**分散式雜湊／不可變儲存（第 25、64 堂）** 以及 **平行 DAG 排程（第 57 堂）** 的交會點，解決軟體工程規模化後最痛的一個基礎設施問題：**「怎麼讓上百個套件、幾百萬行程式碼在每台開發機和 CI 機器上，都能以最少的重複計算、最快的速度，編出逐位元組一模一樣（bit-for-bit reproducible）的產物？」**

---

## 一、為什麼傳統建置腳本（Make / Dockerfile）在大專案會崩潰？

小專案只有一個 Go 服務或一個 .NET API 時，`go build` 或 `dotnet build` 幾秒就結束，幾乎感覺不到建置系統有什麼學問。但當公司同時維護 **15 個微服務、3 個 Flutter App、共用函式庫與 Protobuf 定義**，或專案走進 **Monorepo**，傳統建置方式會立刻撞上四堵牆：

1. **只看修改時間（`mtime`）不靠譜**：
   `make` 靠「原始碼的 `mtime` 有沒有比執行檔新」決定要不要重編。但 `git checkout` 切分支、`touch`、解壓縮 tar、跨機器同步時間，甚至把 CI 快取抓下來，都會讓時間戳記失真——不是**該重編卻沒重編**（產出鬼影 Bug），就是**沒改卻整包重編**。
2. **隱式依賴（Implicit Dependencies）與「在我電腦上會過」**：
   建置腳本常默默偷讀開發機上的全域套件、系統 `/usr/include`、環境變數（`NODE_ENV`、`LANG`、`PATH`）、甚至偷偷連網抓依賴。換到另一台電腦或 CI，版本差一個小版號就炸掉。
3. **粗粒度快取失效**：
   像早期 Dockerfile 的 `COPY . .` 後面接著 `RUN dotnet build`，只要改了一個 `README.md` 或另一個不相關的服務，整層快取就全部作廢，重新花 8 分鐘下載套件與編譯。
4. **單機算力上限**：
   如果每個開發者與每個 PR 都要從零編譯整個專案，CPU 與時間成本會呈線性甚至平方級膨脹。

### 核心轉變：把「建置」看成一個純函數

現代建置系統（Bazel、Buck2、Nix、Turborepo、BuildKit）的核心哲學只有一句話：

```text
Output = f(Declared Inputs, Toolchain, Env)
```

這叫做 **密閉性（Hermeticity）**：這個函數**不能看時鐘、不能看機器上有什麼全域檔案、不能偷偷連外網、也不能讀未宣告的環境變數**。只要輸入完全相同，無論你在新山的 MacBook、台北的桌機還是 GCP 的雲端 worker 上跑，輸出都應該一模一樣——而一旦具備這個性質，**「快取」和「丟到別台機器平行算」就變成水到渠成的數學推論！**

---

## 二、Build Graph（DAG）、Action Key 與沙盒隔離（Bazel 思維）

以 Google 內部系統開源出來的 **Bazel** 為例，它不會「一頭栽進去跑 shell script」，而是先把整場建置拆成清楚的三個階段與一張 **有向無環圖（DAG）**：

1. **Loading 階段**：讀取 `BUILD` / `MODULE.bazel` 設定檔，了解有哪些 Target（例如 `//services/api:server`、`//libs/auth:auth`）。
2. **Analysis 階段**：展開依賴關係，建構出 **Action Graph（DAG）**。每一個節點（**Action**）都明確列出：
   - 嚴格的**輸入檔案清單（Inputs）**
   - 精確的**執行命令與參數（Command）**
   - 允許傳入的**環境變數白名單（Env）**
   - **工具鏈版本（Toolchain）**（例如精確到某個雜湊的 Go 1.23.4 / GCC / .NET SDK）
   - 預期產出的**輸出檔案清單（Outputs）**
3. **Execution 階段**：依拓撲順序執行沒有依賴關係的 Action（彼此完全可平行！）。

### 怎麼把「不能偷讀未宣告檔案」強制執行起來？

靠的就是第 12 堂學過的 **OS 層隔離技術（Sandboxing）**：
- 在 Linux 上，Bazel 會建立一個暫時的空目錄，**只用 symlink 或 mount 把宣告在 `inputs` 的檔案放進去**，再搭配 **mount / PID / network namespace**（預設甚至斷網執行！）。
- 如果某段 C/C++ 或 Go 程式偷偷引用了一個沒寫在 `deps` 裡的函式庫，在沙盒裡它會**直接編譯失敗（找不到檔案）**，而不是「在開發機湊巧能過、上 CI 才爆」。

### Action Key（Digest）：怎麼判斷快取有沒有命中？

系統不會再看 `mtime`，而是把每個 Action 的所有決定性要素做一次雜湊（通常是 **SHA-256**），算出一個唯一指紋，叫做 **Action Digest（或 Action Key）**：

~~~mermaid
flowchart LR
  subgraph Inputs["決定性輸入（不含 mtime）"]
    SRC["原始碼檔案 SHA-256"]
    DEP["依賴產物 SHA-256"]
    TC["工具鏈／編譯器雜湊"]
    CMD["命令參數 + 環境白名單"]
  end

  SRC --> HASH["SHA-256 計算 Action Digest"]
  DEP --> HASH
  TC --> HASH
  CMD --> HASH

  HASH --> AC{"查詢 Action Cache (AC)"}
  AC -->|"Hit"| CAS_GET["從 CAS 下載輸出 Blobs"]
  AC -->|"Miss"| SANDBOX["在隔離沙盒／遠端 Worker 執行"]
  SANDBOX --> CAS_PUT["把輸出寫入 CAS 並更新 AC"]
  CAS_PUT --> DONE["回傳產物"]
  CAS_GET --> DONE
~~~

注意一個超關鍵的細節：**如果 `pkg-auth` 的註解改了，但編譯出來的 `auth.a` 二進位內容沒變**（假設是可重現的），那麼下游 `svc-api` 看到的「依賴產物 SHA-256」就**沒有變**！於是下游的 Action Digest 維持不變——這叫 **Early Cutoff（提前截斷）**，連重編下游都可以省下來！

---

## 三、內容尋址儲存（CAS）與 Remote Cache 的分工

傳統檔案系統是**路徑尋址（Path-Addressed）**：`/build/out/app` 這個位置今天放 v1，明天覆蓋成 v2，你得靠額外機制才知道裡面是哪一版。

**內容尋址儲存（Content-Addressed Storage, CAS）** 反過來：**檔案內容的雜湊值就是它的檔名／位址**（例如 `sha256/9f86d081884c...`）。你在 Git 的物件庫（`.git/objects`）、Docker Image Layer、IPFS、物件儲存分塊里其實都見過它。

CAS 有四個天生神力：
1. **絕對不可變（Immutable）**：雜湊為 `H` 的內容永遠只能是那串位元組，絕不會「半寫入被覆蓋」——因此**不需要複雜的分散式鎖**，CDN 和本地快取都可以設超長 TTL（`immutable`）。
2. **自動去重（Deduplication）**：100 個分支或 50 台機器如果共用同一個 `libssl.a` 或同一個工具鏈檔案，CAS 裡**只存一份**。
3. **併發寫入天然安全**：兩台機器同時算出一樣的輸出並上傳同一個雜湊，結果完全等價（冪等）。
4. **下載即驗證**：拿回來重算一次 SHA-256 就能確認沒有損毀或竄改。

### 為什麼 Remote Cache 要拆成 AC 和 CAS 兩個服務？

實務上（包括 Bazel Remote Cache / BuildKit / REAPI 標準），遠端快取會分成兩張表：

| 元件 | Key → Value | 體積 | 用途 |
| :--- | :--- | :--- | :--- |
| **Action Cache (AC)** | `Action Digest` → `ActionResult`（輸出檔案清單 + 各自的 Blob Digest + stdout/stderr） | 很小（KB 級） | 記錄「這個編譯動作以前算過了，結果指向哪幾個 Blob」 |
| **Content-Addressed Storage (CAS)** | `Blob Digest` → 實際檔案位元組 | 很大（GB～TB 級） | 存放所有原始碼、編譯中繼檔、最終產物（支援分塊去重） |

這就像資料庫的「索引」跟「資料本體」分離：同事 A 在早上編譯完後，下午 CI 或同事 B 只要做一次輕量查詢——

~~~mermaid
sequenceDiagram
  participant A as 同事 A 開發機
  participant CI as CI 機器 / 同事 B
  participant AC as Action Cache
  participant CAS as CAS 儲存

  A->>AC: 查 ActionDigest X
  AC-->>A: Miss
  Note over A: 本機沙盒執行編譯產出 app.bin (Digest Y)
  A->>CAS: 上傳 missing blob Y (app.bin)
  A->>AC: 寫入 X -> { app.bin: Y }

  CI->>AC: 查 ActionDigest X
  AC-->>CI: Hit -> { app.bin: Y }
  Note over CI: 不需重編！
  CI->>CAS: 若本地沒有 Y，下載 blob Y
  CAS-->>CI: 回傳 app.bin (驗 SHA-256)
~~~

---

## 四、Remote Execution（REAPI）：把編譯變成雲端平行運算

當專案大到連「本機 16 核全開」還是要編 10 分鐘時（例如首次冷啟動、大規模重構），我們就把整個 DAG 的獨立 Action 丟給雲端 Worker 叢集平行執行。這套跨工具的開放標準叫做 **REAPI（Remote Execution API）**，底層就是 **gRPC**（連結第 22 堂）：

1. Client 依 DAG 把輸入檔案打包成 **Merkle Tree（雜湊樹）**——目錄本身也變成一個只含子檔名與雜湊的描述檔。
2. Client 呼叫 `FindMissingBlobs`，**只上傳 CAS 裡還沒有的檔案**（增量上傳，絕不每次重傳整個 repo）。
3. Client 送出 `Execute(ActionDigest)` 給 Scheduler。
4. 遠端 Stateless Worker（通常跑在 Kubernetes 或 Spot VM 上）從 CAS 拉輸入 → 在沙盒執行編譯 → 把輸出上傳回 CAS → 更新 AC → 回報結果給 Client。
5. **關鍵紅利**：只要你是「寫完程式碼跑測試」，1,000 個獨立單元測試可以同時分散到 200 個雲端容器裡，**原本 40 分鐘的測試套件直接壓到 30 秒**。

### Remote Execution 不是萬靈丹：網路延遲的殘酷現實

如果你的 Action 本身只要 **5 毫秒**（例如編譯一個很小的檔案），但丟到遠端要經過：序列化 → 查缺失 Blob → 排隊 → Worker 拉檔 → 執行 → 回傳結果，光是 **RPC 來回與冷啟動就花掉 80 毫秒**——結果**遠端反而比本機慢 16 倍**！

因此成熟的系統（如 Bazel / Buck2）會使用兩個技巧：
- **Dynamic Execution（動態競速）**：同時啟動「本機執行」和「遠端執行」，誰先完成就取消另一邊（兼顧低延遲與大吞吐）。
- **合理的 Action 粒度與本機磁碟快取**：避免把任務切得過碎，並把熱點輸入檔常駐在 Worker 本地磁碟／SSD 快取裡。

---

## 五、Nix 與可重現建置（Reproducible Builds）

Bazel 強在「高速增量建置與多語言 Monorepo」，但它通常需要你在專案外先裝好部分基礎環境，或在專案裡定義工具鏈。而 **Nix** 走得更徹底——**它把整個作業系統的函式庫、編譯器、CLI 工具全部變成內容尋址的純函數**。

在 Nix 的世界裡，所有套件都住在 `/nix/store/<32字元雜湊>-<名稱>-<版本>`：
- `/nix/store/a8k2...-openssl-3.0.15`
- `/nix/store/f3m9...-openssl-3.3.2`

**兩個版本的 OpenSSL 可以和平共存、絕不互相覆蓋**，也不用再煩惱「A 專案要 Node 18、B 專案要 Node 22」或 `apt-get` 升級把舊服務搞掛。而且每個建置結果都會精確記錄它依賴哪些 `/nix/store/` 路徑（這叫做 **Closure 閉包**）。

### 為什麼 Dockerfile 預設「不算」真正可重現？

寫過 Dockerfile 的人都遇過這件事：同一個 `Dockerfile`，今天跑跟三個月後跑，編出來的 Image 不一樣：
- `RUN apt-get update && apt-get install -y curl` 每次都去抓「當下最新小版號」。
- `FROM golang:1.23` 是可變的 tag，不是鎖死 `@sha256:...` 的 digest。

### 阻礙 Bit-for-bit Reproducibility（逐位元組相同）的五大元兇

就算你鎖死了原始碼和所有套件版本，編譯出來的二進位檔還是常常兩次雜湊不同！背後最常見的五個內鬼是：

1. **內嵌時間戳記**：C/C++ 的 `__DATE__`、`tar` / `zip` 內記錄的檔案 `mtime`、.NET PE header 或 Java JAR metadata 時間戳。
   - **解法**：使用跨生態系標準環境變數 **`SOURCE_DATE_EPOCH`**（統一釘死成該次 Git commit 的時間戳）。
2. **檔案系統列舉順序不固定**：`readdir()` 回傳順序會隨 ext4/APFS/overlayfs 而變，導致連結器或打包工具順序不同。
   - **解法**：所有輸入清單進入建置／打包前強制按字元序 `sort`。
3. **雜湊表（Map）迭代順序隨機化**：例如 **Go 的 `map` 刻意每次隨機化迭代順序**（防 HashDoS）！若你在程式碼產生器裡直接 range map 輸出程式碼或 JSON，產物每次雜湊都不同。
   - **解法**：輸出前先把 keys 取出排序。
4. **寫死絕對路徑**：編譯器把 debug symbol 寫成 `/Users/alice/repo/main.go`，換到 CI 變成 `/workspace/repo/main.go`，二進位就不同了。
   - **解法**：Go 加上 `-trimpath`；C/C++ 用 `-fdebug-prefix-map`；.NET 開啟 `<Deterministic>true</Deterministic>` 與 `<ContinuousIntegrationBuild>true</ContinuousIntegrationBuild>`。
5. **非確定性平行順序／隨機數**：多執行緒寫檔競態、隨機 UUID 當 ID、或編譯參數使用 `-march=native` 導致看跑在哪顆 CPU。

### 常見工具怎麼選？一張表看懂

| 工具 / 技術 | 核心強項 | 最適合的場景 | 導入成本 |
| :--- | :--- | :--- | :--- |
| **Make / 傳統 Dockerfile** | 簡單直覺、零學習曲線 | 小型單一服務、POC | 極低 |
| **Docker BuildKit** | DAG 平行建置、層快取、`--mount=type=cache` | 幾乎所有中小團隊的容器建置 | 低 |
| **Turborepo / Nx** | JS/TS Monorepo 工作排程 + Remote Cache | 前端、Next.js、Node 全端 Monorepo | 低～中 |
| **Nix / Devbox** | 跨語言開發環境與套件層完全可重現 | 消除環境漂移、嚴格供應鏈安全、系統級部署 | 中～高 |
| **Bazel / Buck2** | 嚴格沙盒、Early Cutoff、大規模多語言 Remote Execution | 百人以上工程團隊、超大 Monorepo、C++/Go/Java 混編 | 高 |

---

## 六、Monorepo 工程實務與常見踩雷

在大 Monorepo 中，一個 PR 不可能每次都跑遍 100 個服務的測試。實務上最關鍵的是 **Affected Graph（變更影響分析）**：只找「改到的節點 + 沿反向依賴邊能走到的節點」。

~~~mermaid
flowchart TD
  LIB_LOG["libs/logger"] --> SVC_AUTH["services/auth"]
  LIB_LOG --> SVC_BILL["services/billing"]
  SVC_AUTH --> SVC_API["services/api（有受影響）"]
  WEB_DOCS["apps/docs（無關）"]

  MOD["變更檔案：services/auth/jwt.go"] -.-> SVC_AUTH

  style SVC_AUTH fill:#fde68a,stroke:#d97706,stroke-width:2px
  style SVC_API fill:#fde68a,stroke:#d97706,stroke-width:2px
  style LIB_LOG fill:#e5e7eb,stroke:#6b7280
  style SVC_BILL fill:#d1fae5,stroke:#059669
  style WEB_DOCS fill:#d1fae5,stroke:#059669
~~~

上圖裡只有 `services/auth` 被改動，所以只需重編並測試 `services/auth` 與依賴它的 `services/api`；`libs/logger`、`services/billing`、`apps/docs` 全部直接略過或命中既有快取。

### 生產環境最容易踩的 5 個雷

1. **快取污染（Cache Poisoning）**：
   如果讓一般 PR 分支也能**寫入（push）**共用的 Remote Cache，一個惡意 PR（或有非確定性 Bug 的本地建置）就能把壞產物塞進某個 Action Digest，污染主分支與其他同事。**鐵律：開發者與 PR 分支預設「唯讀」共享快取，只有受信任的 CI（如 `master` / protected branch）能寫入主快取。**
2. **把機密或個資塞進快取／映像**：
   遠端快取常是跨團隊共享的。一旦某個建置步驟把 API Key 寫進輸出檔或 `stdout`（AC 會存下來！），整間公司有讀快取權限的人都看得到。
3. **非確定性輸入讓快取命中率變 0%**：
   忘了把 `.git`、log、本機暫存檔或含時間戳記的自動生成檔排除在 `inputs` 之外，結果每次 Action Digest 都在變，花了一堆錢建 Remote Cache 卻永遠 Miss。
4. **忘記設定快取淘汰（GC / Eviction）與成本控制**：
   CAS 永遠只增不減。如果不設 LRU / TTL 過期回收（例如 14～30 天未存取即刪除），幾個月後 S3/GCS 帳單就會默默失控。
5. **小團隊過早導入 Bazel**：
   2～5 人的團隊強上 Bazel，維護 `BUILD` 檔與除錯工具鏈的時間可能比省下來的編譯時間多 10 倍。正確節奏是：**先做好鎖定版本 + BuildKit 快取 + Affected 檢查，等真的痛到受不了再評估 Turborepo / Nix / Bazel。**

---

## 七、跟你熟悉的技術棧連起來

- **Go**：
  你可能不知道，**Go 原生就內建了一套「迷你版 Bazel」**！執行 `go env GOCACHE` 看到的目錄，本質上就是一個**本機內容尋址的 Action Cache**（依檔案內容、Go 版本、編譯旗標算雜湊，不看 `mtime`）。要做可重現建置也很簡單：
  - `go.sum` 鎖定每個模組的 SHA-256 雜湊；
  - 編譯時加上 `-trimpath -ldflags="-s -w -buildid="` 消除本機路徑與 build ID；
  - 如果有自製 code generator，記得對 map key 排序後再輸出。
- **C# / .NET Core**：
  - 在 `Directory.Build.props` 加上 `<Deterministic>true</Deterministic>` 和（在 CI 環境下）`<ContinuousIntegrationBuild>true</ContinuousIntegrationBuild>`，就能消除 PE 時間戳與本機絕對路徑差異。
  - 啟用 `RestorePackagesWithLockFile` 產生 `packages.lock.json`，並用 `dotnet restore --locked-mode` 確保 CI 抓到的 NuGet 套件版本完全一致。
  - 如果在建置時有用 `csproj` 複製或打包多專案，留意 MSBuild 產物的依賴宣告，避免跨專案共用可變輸出目錄。
- **Docker / BuildKit / 雲端（Azure / GCP）**：
  現代 Docker 預設的 **BuildKit** 引擎就是一個基於 **DAG + 並行執行 + 內容快取** 的建置系統！實務上三個最划算的優化：
  1. **Multi-stage Build** + 把「變動頻率低」的依賴層（`go.mod` / `*.csproj` / `pubspec.yaml`）放前面，原始碼 `COPY` 放後面。
  2. 使用 **BuildKit Cache Mount**（如 `RUN --mount=type=cache,target=/go/pkg/mod` 或 `/root/.nuget/packages`），即使這層重新執行也不必重抓幾百 MB 套件。
  3. 在 GitHub Actions / Cloud Build / Azure Pipelines 搭配 **Registry Cache（`--cache-from` / `--cache-to type=registry,mode=max`）** 與固定基底映像 **`@sha256:...`**，用零維護成本享受到遠端快取的好處。
- **Flutter / 前端開發**：
  Flutter（Dart + Gradle + Xcode）與 React/Next.js 專案特別常遇到「清快取才能跑」的痛點。了解 CAS 與 Hermeticity 後你會更敏銳地分辨：是 **lockfile 沒鎖緊**、**環境變數沒納入快取鍵**（例如把 `API_BASE_URL` 烤進 bundle 卻共用同一份 cache）、還是 **依賴了未宣告的全域工具版本**。

---

## 八、小測驗（共 3 題，答案將於第 102 堂開頭公布）

1. **Action Key、Early Cutoff 與快取失效除錯**：
   團隊把一個包含 40 個 Go/TS 套件的 Monorepo 接上了 Remote Cache（AC + CAS），但工程師抱怨兩個問題：
   - (a) 有位同事只在底層套件 `libs/util` 裡面加了兩行註解（不影響編譯後的二進位輸出），理想上在具備 **Early Cutoff（提前截斷）** 的建置系統裡，後續會發生什麼事？為什麼？
   - (b) 另一個專案明明沒改程式碼，只是每天早上 CI 重跑一次建置，Remote Cache 命中率卻幾乎是 **0%**。請列出至少 **3 個**最可能造成「Action Digest 每天都在變」或「產物無法 bit-for-bit 重現」的原因，並給出對應解法（可結合 Go 或 .NET 的具體旗標）。

2. **AC vs CAS 架構與安全邊界**：
   假設你要幫公司自建一套簡化版的 CI Remote Cache（底層用 S3/GCS + 一個輕量 API 服務）：
   - (a) 為什麼實務上要把 **Action Cache (AC)** 和 **Content-Addressed Storage (CAS)** 拆成兩個元件，而不是直接把所有結果塞進同一個以 Action Digest 命名的巨大壓縮檔？
   - (b) 在多開發者與外部 PR 的情境下，為什麼 **不能** 讓所有 PR 分支都擁有對主分支共用 Remote Cache 的 **寫入權限**？你會怎麼設計讀寫權限（加上快取 GC 與防機密外洩）？

3. **實務選型與 Docker/BuildKit 優化**：
   假設你現在接手一個 4 人小團隊（含你自己），維護一個 .NET Core API + 一個 Go 背景 Worker + 一個 React 前端（都放在同一個 Git repo，部署在 GCP Cloud Run / Azure Container Apps）：
   - (a) 老闆聽說大公司都用 Bazel + Remote Execution，問你要不要這週就導入 Bazel。你會怎麼評估與回應？
   - (b) 若不導入 Bazel，請提出一套「低維護成本、就能拿走 80% 加速與可重現收益」的建置策略（涵蓋 lockfile、Dockerfile/BuildKit 層與快取設計、以及防 CI 漂移的做法）。

<details><summary>參考答案</summary>

1. **Action Key、Early Cutoff 與快取失效除錯**：
   - **(a)** `libs/util` 本身確實需要重編（因為它的原始碼檔案雜湊變了，Action Digest 改變），但如果編譯器是可重現的，產出的二進位檔（例如 `util.a` / 物件檔）SHA-256 **和之前完全相同**。因此所有依賴 `libs/util` 的下游套件在計算自己的 Action Digest 時，看到的「依賴產物雜湊」並未改變，所以**下游全部可以直接命中快取，不必重編也不必重跑下游測試**——這就是 Early Cutoff。
   - **(b)** 常見元兇與解法：
     1. **非確定性輸入混入雜湊**：例如把含當下時間的檔案、`git log`、暫存檔或 `.git` 目錄放進建置輸入 → **解**：嚴格整理輸入清單並排除非必要檔案（如正確設定 `.dockerignore` / 宣告 inputs）。
     2. **內嵌時間戳記或絕對路徑**：例如 CI 工作目錄路徑每日不同、ZIP/tar 或二進位 header 寫入當下時間 → **解**：設定 `SOURCE_DATE_EPOCH`；Go 用 `-trimpath -ldflags="-buildid="`；.NET 開啟 `<Deterministic>true</Deterministic>` 與 `<ContinuousIntegrationBuild>true</ContinuousIntegrationBuild>`。
     3. **未固定工具鏈／基礎映像或迭代順序不固定**：如 `FROM golang:1.23` 被上游更新、程式碼生成器直接遍歷 Go `map` 導致每次輸出順序不同、或 `readdir()` 沒排序 → **解**：映像鎖死 `@sha256:...`、輸出前強制 sort map keys 與檔案清單。

2. **AC vs CAS 架構與安全邊界**：
   - **(a)** 拆成 AC 與 CAS 有三大優勢：
     1. **自動去重省空間與頻寬**：100 個不同的 Action 可能共用相同的函式庫或大型二進位輸出；若各自包成大壓縮檔會重複存 100 份，拆開後 CAS 只存一份 Blob，AC 僅存輕量的 Digest 指標。
     2. **按需下載與平行傳輸**：AC 查詢只要幾 KB，Client 確認本地已擁有的 Blob 就完全不必重抓（搭配 `FindMissingBlobs`）。
     3. **更清楚的生命週期與完整性管理**：AC 的「映射」可設短 TTL，CAS 保持不可變去重並支援內容雜湊驗證。
   - **(b)** 若 PR 分支能寫入共享快取，會發生 **Cache Poisoning（快取污染）**：惡意 PR 或本地環境壞掉的建置可把受竄改／有 Bug 的產物綁定到某個 Action Digest，污染主分支或其他開發者的建置甚至正式部署。
     - **權限設計**：一般開發機與 PR 分支預設 **唯讀（Read-Only）** 共享快取；只有受保護分支的受信任 CI（如 `master`）能寫入主快取（PR 若要共享自己的快取，必須隔離到獨立 namespace 或受信任邊界）。
     - **防機密外洩**：絕不在建置指令把 Secret 寫入輸出產物或 stdout/stderr，避免連帶存進 AC/CAS。
     - **GC 淘汰**：為 CAS 設定 LRU / 過期策略（例如 14～30 天未存取即刪除）與容量上限，避免儲存費用無限膨脹。

3. **實務選型與 Docker/BuildKit 優化**：
   - **(a)** **不建議這週就導入 Bazel**。Bazel + Remote Execution 的維護門檻高（需長期維護 `BUILD` 檔、跨語言工具鏈設定、沙盒相容性除錯與遠端快取維運）。對 4 人小團隊、三個服務的規模而言，花在維護建置系統的時間遠大於省下的幾分鐘編譯時間。此外若沒有極大量平行 Action，Remote Execution 還可能因為網路 RTT 反而變慢。建議先把基礎的「鎖版本 + BuildKit 快取 + Affected 路徑觸發」做到位，等團隊與 Monorepo 規模成長到單機/一般 CI 真的難以忍受時再評估導入。
   - **(b)** 低成本高報酬的建置策略：
     1. **路徑過濾（簡易版 Affected）**：CI 用 path filters，改動 `services/api/**` 才觸發 .NET 建置部署，改 `worker/**` 才建 Go，改 `web/**` 才建 React。
     2. **鎖死所有版本**：Docker 基底映像釘死 `@sha256:...`；.NET 開啟 `packages.lock.json` + `dotnet restore --locked-mode`；Go 靠 `go.sum`；React 靠 `npm ci` / `pnpm install --frozen-lockfile`。
     3. **Docker BuildKit 優化**：採 Multi-stage build，先 `COPY` 依賴描述檔並下載套件，最後才 `COPY` 原始碼；搭配 `--mount=type=cache` 快取 NuGet / Go mod / npm 下載目錄，並啟用 **Registry Cache**（`--cache-from` / `--cache-to type=registry,mode=max`）讓不同 CI runner 共用層快取。
     4. **可重現旗標**：.NET 設 `Deterministic=true` / `ContinuousIntegrationBuild=true`；Go 設 `-trimpath -ldflags="-buildid="`；環境差異透過執行期環境變數注入，而非寫死在建置產物裡。
</details>
