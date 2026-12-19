# 第 85 堂：軟體供應鏈安全與容器沙盒（SBOM、Sigstore、seccomp、gVisor）

> **整體架構定位**：這堂課串起**作業系統核心隔離（第 3 堂系統呼叫、第 12 堂 namespace/cgroup、第 79 堂 KVM/Firecracker）與密碼學信任鏈（第 74 堂 PKI）**，從「**建置與交付期的軟體供應鏈**」一路防守到「**執行期的容器沙盒隔離**」，補齊雲端時代最關鍵的系統安全防線。

---

## 1. 為什麼現代系統的破口常不在你寫的程式碼？

很多工程師以為「只要我的 API 做好參數驗證、防止 SQL Injection、加上 HTTPS，系統就安全了」。但在現代雲端與微服務架構下，真正致命的資安事件往往來自你程式碼之外的**兩大盲區**：

1. **建置與交付期（軟體供應鏈攻擊）**：
   一個普通的 Go、.NET 或 Node.js 專案，動輒相依數百個第三方套件與數十層 Docker Base Image。即使你寫的商業邏輯零漏洞，只要上游某個套件被投毒（例如 2024 年震驚全球的 **XZ Utils 後門事件**）、CI/CD 管線被入侵偷換產物，或有人在映像檔倉庫掉包 tag（例如把 `latest` 換成惡意映像檔），你的伺服器就會直接把木馬跑起來。
2. **執行期（容器逃逸 Container Escape）**：
   我們在第 12 堂學過，**容器不是虛擬機**——Docker/Kubernetes 裡的每一個容器，本質上都是宿主機上受 namespace 與 cgroup 限制的普通行程，**所有容器共用同一顆宿主機 Linux Kernel**。一旦容器內的程式被攻破，攻擊者只要利用某個 Linux Kernel 的 system call 漏洞（例如 Dirty COW、Dirty Pipe，或是特定子系統的記憶體越界），就有機會直接突破邊界拿到宿主機 root 權限，進而橫向打穿同台機器上的其他容器。

要守住這兩道門，現代系統安全分成兩條防線：**上線前驗證「這份程式清不清白」（SBOM + Sigstore）**，以及**上線後限制「就算它叛變也傷不了宿主機」（Capabilities + seccomp + gVisor / MicroVM）**。

---

## 2. 防線一（建置與交付期）：SBOM 與 Sigstore

### 2.1 SBOM（Software Bill of Materials，軟體物料清單）

買一盒餅乾時，背面會列出完整的成分表；**SBOM 就是軟體與容器映像檔的「成分表」**。它是一份機器可讀的 JSON/XML 文件，精確記錄某個執行檔或 Docker 映像檔裡包含的所有元件：作業系統套件（如 `openssl`、`glibc`）、語言相依套件（Go modules、NuGet、npm）、確切版本號、授權條款與檔案雜湊值。

目前業界兩大標準格式：
- **SPDX**（Linux Foundation 主導，ISO 標準，偏重合規與授權管理）
- **CycloneDX**（OWASP 主導，輕量且偏重資安漏洞追蹤與相依圖）

**為什麼它很實用？** 想像明天突然爆出像當年 Log4Shell 一樣的嚴重 0-day 漏洞。沒有 SBOM 時，團隊得人工翻幾十個 Git repo、猜測哪個 Docker base image 裡藏了舊版函式庫；有了 SBOM，你在 CI 建置完映像檔就自動把清單存起來，漏洞一爆出來只要對 SBOM 資料庫做一次查詢，幾秒內就知道「哪三個微服務用到受影響的版本」。

### 2.2 Sigstore 與無私鑰簽章（Keyless Signing）

知道成分還不夠——你怎麼確定部署到 Kubernetes 的那份容器映像檔，**真的是你的 GitHub Actions 從主分支編譯出來的**，而不是途中被竄改過的？傳統做法是用 GPG 或一組靜態私鑰簽章，但現實中工程師最怕保管長期私鑰：放進 CI secret 怕外洩、輪換麻煩、交接更容易出事。

**Sigstore**（旗下工具為 **Cosign**、**Fulcio**、**Rekor**）用一個非常聰明的設計解決了「長期私鑰保管」難題，稱為 **Keyless Signing（無長期私鑰簽章）**：

1. **OIDC 身分證明**：當 GitHub Actions（或 GitLab CI）執行建置時，平台會發給這個 Job 一個經過簽章的短期 **OIDC Token**，裡面寫明「我是 `repo X` 的 `workflow Y` 在 `commit Z` 跑的」。
2. **短命金鑰與 Fulcio（短效 CA）**：`cosign` 在記憶體裡臨時生成一對全新的公私鑰，帶著 OIDC Token 去找 **Fulcio**（Sigstore 的免費憑證機構，概念接續第 74 堂 PKI）。Fulcio 驗證 OIDC Token 無誤後，簽發一張**有效期限只有 10 分鐘**的 X.509 憑證，並把 GitHub repo 與 workflow 身分寫進憑證欄位。
3. **簽章並立刻銷毀私鑰**：`cosign` 用這把短命私鑰對 Docker image 的 **SHA-256 Digest**（注意是不可變的 digest，不是可變的 tag）簽章，簽完後**直接把私鑰從記憶體丟掉**——從此世界上再也沒有這把私鑰，也就沒有「私鑰外洩」的問題。
4. **寫入 Rekor（公開透明日誌）**：`cosign` 把簽章、短命憑證與時間戳寫入 **Rekor**。Rekor 是一個只可新增、不可竄改的公開日誌（底層用 **Merkle Tree** 保護），用來做「公證人」。

**關鍵問題來了：憑證 10 分鐘就過期了，那隔天或三個月後 Kubernetes 部署時要怎麼驗證？**
驗證端（例如 Kubernetes 的 Admission Controller：Kyverno 或 Policy Controller）會同時檢查三件事：
- 映像檔的簽章確實對應那張憑證的公鑰；
- 憑證裡記載的身分符合公司政策（例如必須來自指定 GitHub repo 的 release workflow）；
- 查詢 **Rekor 的紀錄與時間證明**，確認「**當初簽章寫入 Rekor 的那一刻，正好落在憑證那 10 分鐘有效視窗內**」。

只要三項全過，就算憑證早已過期，依然能以密碼學方式百分之百確信這個映像檔在建置當下是正版產物，且之後完全沒被動過手腳。這也常搭配 **SLSA（Supply-chain Levels for Software Artifacts）Provenance**（出處證明），把建置參數與原始碼 commit 一起簽章附掛在映像檔上。

---

## 3. 防線二（執行期第一層）：Capabilities 與 seccomp-bpf

映像檔通過驗明正身後開始執行，但如果它本身存在未修補的 RCE（遠端程式碼執行）漏洞，攻擊者進了容器怎麼辦？第一層執行期防線是**在 Linux 核心門口把不必要的權限與系統呼叫全部關掉**。

### 3.1 Linux Capabilities：把 root 拆碎

早期 Unix 只有兩種身分：什麼都能做的 `root`（UID 0）和什麼都不能做的普通使用者。Linux 把 `root` 的特權拆成 40 多個細粒度權限（Capabilities），例如：
- `CAP_NET_BIND_SERVICE`：允許綁定 1024 以下的埠號（如 80、443）
- `CAP_NET_RAW`：允許使用 raw socket（`ping` 或偽造封包）
- `CAP_SYS_ADMIN`：幾乎等於完整 root，涵蓋掛載檔案系統、設定 namespace 等大量敏感操作

Docker 預設已經拿掉一部分危險權限，但依然保留了十幾個（包含 `CAP_NET_RAW`、`CAP_CHOWN` 等）。在正式環境的黃金法則是：**全部拔光（`drop: ["ALL"]`），只精準加回程式真的需要的那一兩個**，並同時開啟 `allowPrivilegeEscalation: false` 與 `readOnlyRootFilesystem: true`。

### 3.2 seccomp-bpf：核心門口的系統呼叫防火牆

第 3 堂我們看過，使用者態程式想對外做任何事（讀寫檔案、開網路、建立行程），都必須透過 **System Call（系統呼叫）** 進入 Linux Kernel。現代 Linux Kernel 有超過 350 個 syscalls，其中許多是冷門、複雜、歷史遺留的功能——**而歷史經驗告訴我們，大多數核心提權漏洞都藏在這些冷門 syscall 裡**（例如 `keyctl`、`userfaultfd`、`bpf`、`io_uring` 等）。

**seccomp-bpf（Secure Computing Mode with BPF）** 讓行程在啟動時向 Kernel 載入一段小型過濾程式（cBPF bytecode）。之後該行程每次發起 syscall，Kernel 在真正進入核心函式之前，會先跑這段過濾器檢查「syscall 編號與參數」，決定要：
- `ALLOW`：放行
- `ERRNO(EPERM)`：直接拒絕並回傳權限不足
- `KILL_PROCESS`：認定遇到惡意行為，直接把整個行程殺掉

一個典型的 Go 或 .NET Web API，其實只會用到 40～60 個常見 syscall（`read`、`write`、`epoll_wait`、`futex`、`socket` 等）。Docker 預設的 seccomp profile 會擋掉約 44 個高風險 syscall（如 `mount`、`kexec_load`、`ptrace`、`reboot`）。**這招的威力在於「減面防禦」**：就算明天核心爆出一個 `mount` 或 `unshare` 的 0-day 提權漏洞，只要 seccomp 在門口就把它擋下，攻擊者根本連觸發漏洞程式碼的機會都沒有。

---

## 4. 防線三（執行期進階沙盒）：gVisor vs Firecracker MicroVM

seccomp 很輕量、幾乎沒有額外延遲，但它有一個本質限制：**放行的那幾十個常用 syscall，依然直接打在共用同一顆宿主機 Linux Kernel 上**。萬一被攻破的是高頻放行的 syscall（例如檔案系統或 TCP 堆疊漏洞），或者你的平台必須執行**完全不受信任的外部程式碼**（例如線上程式評測 OJ、多租戶 Serverless、AI Agent 執行使用者給的指令與腳本），只靠 namespace + seccomp 是不夠的。

這時就必須祭出**強隔離沙盒（Container Sandbox）**，目標很單純：**切斷容器與宿主機 Kernel 的直接接觸**。現代雲端有兩大主流路線：

~~~mermaid
flowchart LR
  subgraph S1["防線一：建置與交付期"]
    CI["CI 建置<br/>(GitHub Actions)"] --> SBOM["產生 SBOM<br/>(Syft / CycloneDX)"]
    CI --> COSIGN["Cosign Keyless 簽章<br/>(OIDC + Fulcio 10m 憑證)"]
    COSIGN --> REKOR["Rekor 透明日誌<br/>(Merkle Tree 公證)"]
    SBOM --> REG["OCI Registry<br/>(映像檔 + 簽章 + SBOM)"]
    COSIGN --> REG
  end

  subgraph S2["防線二與三：執行期三種隔離架構"]
    REG --> VERIFY["Admission 驗章<br/>(Kyverno / Policy)"]
    VERIFY --> STD["一般容器<br/>App -> seccomp -> 宿主機 Kernel"]
    VERIFY --> GV["gVisor 沙盒<br/>App -> Sentry(Go核心) -> 少數受限 syscall -> 宿主機"]
    VERIFY --> FC["MicroVM (Firecracker/Kata)<br/>App -> 獨立 Guest Kernel -> KVM 硬體虛擬化 -> 宿主機"]
  end
~~~

### 4.1 gVisor：用 Go 寫的使用者態核心（User-space Kernel）

**gVisor** 是 Google 開源的容器沙盒（Google Cloud Run、GKE Sandbox 與 App Engine 背後的隔離核心）。它的核心思路非常大膽：**既然不想讓容器直接碰宿主機 Linux Kernel，那我就在使用者態用記憶體安全的 Go 語言，自己實作一顆迷你 Linux Kernel！**

gVisor 由兩個關鍵元件組成：
- **Sentry（哨兵）**：真正的使用者態核心。當容器內的程式發出 syscall（例如 `open`、`socket`、`mmap`）時，gVisor 會透過平台攔截機制（**Systrap** 或 **KVM** 平台）把它截下來，轉交給 **Sentry** 處理。Sentry 自己實作了超過 250 個 Linux syscall、自己的記憶體分頁管理、自己的使用者態 TCP/IP 網路堆疊（netstack）。它用 Go 寫成，天生免疫 C 語言常見的緩衝區溢位（Buffer Overflow）與 Use-After-Free 漏洞；而且 Sentry 本身又套了極度嚴格的 seccomp，只透過極少數（約 50 多個）基本介面與宿主機溝通。
- **Gofer（跑腿代理）**：Sentry 自己甚至沒有權限直接打開宿主機檔案系統！所有對掛載目錄的檔案讀寫，都必須透過獨立行程 Gofer 以 **9P / LISAFS** 協定代為存取，進一步縮小爆炸半徑。

**代價是什麼？** 攔截 syscall 與使用者態模擬會帶來額外開銷——對於純 CPU 運算幾乎無感，但若工作負載是**極高頻的 syscall 或大量小檔隨機 I/O**（例如資料庫或密集編譯），延遲會比原生容器明顯增加；此外極少數非常冷門的 Linux syscall 可能尚未被 Sentry 實作。

### 4.2 Kata Containers / Firecracker（回顧第 79 堂）：硬體級 MicroVM

另一條路線是直接用硬體虛擬化（Intel VT-x / AMD-V + KVM），給每個容器或 Pod 一顆**獨立的精簡 Linux Guest Kernel**。
- **Firecracker**（AWS Lambda / Fargate 使用）把傳統 QEMU 砍到只剩極簡裝置模擬，125ms 內即可開機，記憶體開銷僅約 5 MiB。
- **Kata Containers** 則把這套 MicroVM 封裝成標準 OCI Runtime，讓 Kubernetes 只需換一個 `RuntimeClass` 就能無縫把普通 Pod 變成 MicroVM。

因為裡面跑的是**真正的 Linux Kernel**，所以擁有 **100% 原生 Linux syscall 相容性**，且隔離邊界是 CPU 硬體層級（VT-x）；但相較於 gVisor，它的記憶體較難在多個沙盒之間彈性共享（固定配置給 VM 的記憶體較難即時回收給宿主機）。

---

## 5. 一張表比較四種執行期隔離方案

| 方案 | 隔離邊界 | 是否共用宿主機 Kernel | 啟動時間 | 效能 / I/O 開銷 | 典型適用場景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **一般容器 + seccomp + drop caps** | Linux namespace / cgroup / syscall 過濾 | 是（共用） | 數十毫秒 | 幾乎零開銷（接近原生） | 公司內部可信任的微服務（Go / .NET API） |
| **gVisor (`runsc`)** | 使用者態 Go 核心（Sentry）攔截 syscall | 否（由 Sentry 模擬） | 數十～百毫秒 | CPU 接近原生；高頻 syscall / 小檔 I/O 有額外開銷 | 多租戶 Serverless（Cloud Run）、不信任 Web 服務、一般 AI 沙盒 |
| **MicroVM（Firecracker / Kata）** | CPU 硬體虛擬化（KVM）+ 獨立 Guest Kernel | 否（各自獨立 Kernel） | ~125ms–500ms | 接近原生，100% Linux 相容；記憶體彈性較低 | AWS Lambda、Fargate、高相容性不信任程式碼執行環境 |
| **傳統 VM（QEMU / VMware）** | 完整硬體模擬 + 完整 Guest OS | 否 | 數十秒～數分鐘 | 較高（記憶體與磁碟佔用大） | 傳統單體系統、Windows 工作負載、高度合規隔離 |

---

## 6. 連結實務：Go / C# / Docker / 雲端安全落地清單

把這堂課的概念轉成明天就能用在專案裡的具體動作：

1. **Go 專案：最小化攻擊面到極致**
   - 編譯時使用靜態連結 `CGO_ENABLED=0 GOOS=linux go build`，執行階段放進 `gcr.io/distroless/static:nonroot` 或 `scratch`。映像檔裡連 `/bin/sh`、`curl`、`apt` 都沒有，體積只有十幾 MB，就算程式被找到漏洞，攻擊者也找不到工具可開 shell。
   - 用官方工具 `govulncheck ./...` 掃描相依套件：它不只看 `go.mod` 版本，還會做呼叫圖分析（reachability analysis），只報「你程式碼真的有呼叫到的漏洞函式」，大幅減少雜訊。

2. **C# / .NET 專案：善用 Chiseled 映像檔與鎖定檔**
   - .NET 8 / 9 官方提供極簡化的 **Chiseled Ubuntu 映像檔**（例如 `mcr.microsoft.com/dotnet/aspnet:8.0-noble-chiseled`），拔除 shell 與套件管理器，並預設以非 root 使用者（`app`，UID 1654）執行，非常適合搭配 `readOnlyRootFilesystem: true`。
   - 在 CI 啟用 `packages.lock.json`（`RestorePackagesWithLockFile=true`）搭配 `dotnet restore --locked-mode` 防止相依套件被偷換，並用 `dotnet list package --vulnerable --include-transitive` 定期掃描傳遞性相依漏洞。

3. **Docker / CI 管線（GitHub Actions）四步標配**
   ~~~bash
   # 1. 產生映像檔 SBOM（CycloneDX 格式）
   syft myregistry/myapp@sha256:... -o cyclonedx-json > sbom.json

   # 2. 根據 SBOM 或映像檔掃描已知 CVE 漏洞
   grype sbom:./sbom.json --fail-on high

   # 3. 使用 Sigstore Cosign 進行 Keyless 簽章（在 GitHub Actions 自動抓 OIDC）
   cosign sign --yes myregistry/myapp@sha256:...

   # 4. 本機或伺服器跑容器時，鎖死權限與唯讀根目錄
   docker run --read-only --cap-drop=ALL --security-opt=no-new-privileges:true myregistry/myapp@sha256:...
   ~~~
   - 在 Kubernetes 上，若某個工作負載需要跑第三方外掛或 AI Agent 產生的腳本，不要和核心資料庫或內部服務混在同一套普通 container runtime，直接透過 `runtimeClassName: gvisor` 或 `kata` 把它關進沙盒裡。

---

## 小測驗

1. **Sigstore Keyless 簽章**：`cosign` 透過 Fulcio 取得的 X.509 憑證**有效期限只有 10 分鐘**，簽完章後私鑰也立刻銷毀了。請問三個月後，Kubernetes 的 Admission Controller 要部署這個映像檔時，為什麼還能驗證它是否合法？如果沒有 **Rekor**，驗證會出什麼問題？
2. **多層防禦的邊界**：假設你的 Go 服務已經用了 `distroless` 映像檔、`--cap-drop=ALL`、唯讀檔案系統，並套用 Docker 預設的 `seccomp` profile。在什麼業務場景下，你仍然應該把執行環境升級成 **gVisor** 或 **Firecracker MicroVM**？為什麼原本的設定在該場景下不夠？
3. **gVisor vs Firecracker**：某個團隊正在打造「讓使用者上傳任意程式並編譯執行」的雲端沙盒，測試時發現兩個現象：(a) 執行包含大量小檔案讀寫的編譯任務時，gVisor 比 Firecracker 慢了不少；(b) 某套用到冷門 Linux `io_uring` 特性的測試程式在 Firecracker 正常通過，但在 gVisor 報 `ENOSYS`（系統呼叫未實作）。請用兩者的底層架構解釋這兩個現象。

<details><summary>參考答案</summary>

1. 驗證端同時檢查三件事：(1) 簽章與憑證公鑰相符；(2) 憑證中的 OIDC 身分（如特定 GitHub repo 與 workflow）符合安全政策；(3) 透過 **Rekor 公開透明日誌（Merkle Tree）** 查證「該筆簽章寫入 Rekor 的不可篡改時間戳，正好落在憑證那 10 分鐘有效期之內」。如果沒有 Rekor，就沒有可信的第三方時間公證：驗證端無法區分這份簽章是在憑證過期前簽的，還是有人事後偽造時間戳補簽的，一旦憑證過期就無從驗證。
2. 當你需要執行**不受信任的程式碼**（例如多租戶 Serverless、線上程式評測、AI Agent 動態執行外部腳本或外掛）時，仍需要 gVisor 或 Firecracker。原因是 `distroless`、`cap-drop` 與 `seccomp` 只是縮小了攻擊面，**容器本質上依然與宿主機共用同一顆 Linux Kernel**；被放行的常用 syscall（如網路、記憶體映射、檔案系統）一旦出現核心 0-day 漏洞，不受信任的程式碼仍可能完成容器逃逸、威脅同機器的其他租戶。gVisor 與 Firecracker 則是徹底切斷對宿主機 Kernel 的直接存取。
3. **(a)** gVisor 的每個系統呼叫都必須被攔截並轉交給使用者態的 Go 核心 **Sentry** 模擬處理，檔案讀寫還得透過獨立行程 **Gofer** 以 9P/LISAFS 協定轉發給宿主機；大量小檔案讀寫會觸發極高頻的跨行程與協定開銷，而 Firecracker 內是直接跑原生 Guest Linux Kernel 搭配 virtio-blk，效能更接近原生。**(b)** Firecracker 跑的是真正的完整 Linux Kernel（靠 KVM 硬體虛擬化隔離），天生具備 100% 原生 Linux syscall 相容性；而 gVisor 的 Sentry 是用 Go 重新實作 Linux syscall 介面，尚未實作到的冷門 syscall（如特定 `io_uring` 操作）就會直接回傳 `ENOSYS`。

</details>
