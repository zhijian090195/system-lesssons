# 第 99 堂：授權與存取控制引擎（RBAC、ABAC、ReBAC / Google Zanzibar、OpenFGA 與 Policy-as-Code OPA）

> **整體架構定位**：這堂課把前面學過的**多租戶隔離與 PostgreSQL RLS（第 98 堂）**、**Spanner TrueTime 與一致性模型（第 47、63 堂）**、**分散式快取與一致性雜湊（第 62 堂）**以及**容器安全與供應鏈防護（第 12、85 堂）**串在一起，解決系統進入真實企業場景後最難纏的問題：**「認證（AuthN）確認你是誰之後，系統怎麼在毫秒內、零漏洞、又不會讓 `if/else` 腐爛的前提下，回答『你現在能不能對這個資源做這個動作？』」**

---

## 一、認證（AuthN）與授權（AuthZ），以及為什麼 `if (user.Role == "admin")` 遲早會爆掉

工程界很常把兩個詞混用，但底層職責完全不同：

- **認證（Authentication, AuthN）**：回答 **「你是誰？」**（帳密、OAuth 2.0 / OIDC、Passkey、JWT 驗簽）。
- **授權（Authorization, AuthZ）**：回答 **「你能不能對資源 R 做動作 A？」**（而且在**這個時間點、這個情境、這個租戶底下**）。

小型專案起步時，幾乎所有人都寫過這種程式碼：

```go
if user.Role == "admin" || doc.OwnerID == user.ID {
    return doc, nil
}
return nil, ErrForbidden
```

這個寫法在 1 個服務、3 種角色時完全沒問題。但當系統長大（多租戶 SaaS、診所系統、ERP、協作文件），它會立刻遇到五個經典崩壞：

1. **角色爆炸（Role Explosion）**：一開始只有 `admin`、`staff`、`viewer`。接著客戶要「能看 A 分店不能看 B 分店」、「能審核但不能刪除」、「實習醫師只能看自己被指派的 3 張影像」。最後資料庫冒出 `clinic_a_branch2_radiology_readonly_temp` 這種角色，沒人敢改。
2. **權限邏輯散落各服務**：Go API 寫一套、C# 報表服務寫一套、Python AI Worker 又寫一套。哪天改一條規則，漏改一個服務就是資料外洩漏洞。
3. **資源有樹狀與分享關係**：資料夾裡面有子資料夾、群組裡面還有子群組、客戶把**單一張發票**或**單一筆病歷**分享給外部會計師或外院醫師。單靠 `user.Role` 根本表達不了。
4. **撤權延遲（Revocation Lag）**：為了省查資料庫，工程師把權限名單全塞進 JWT，效期設 24 小時。離職員工被停權後，拿著舊 Token 還能繼續下載資料一整天。
5. **稽核答不出問題**：法規或客戶問：「昨天下午 3 點，系統**為什麼**允許這個帳號看到那份報表？是靠哪條規則、哪個版本？」只看程式邏輯根本還原不了。

這就是為什麼現代系統會把「授權」從業務程式碼抽離，演進成專門的**授權引擎（Authorization Engine）**。

---

## 二、四大授權模型演進：ACL → RBAC → ABAC → ReBAC

授權模型沒有誰「絕對最強」，而是在**表達能力、維護成本、效能與可稽核性**之間做取捨：

| 模型 | 核心句型 | 典型代表 | 強項 | 致命弱點 |
| :--- | :--- | :--- | :--- | :--- |
| **ACL**（存取控制清單） | 資源 R 的名單上有 U | Linux 檔案權限 `rwx`、早期共用目錄 | 最直覺、單筆資源好理解 | 人與資源一多，管理與批次撤權是惡夢 |
| **RBAC**（基於角色） | U 屬於角色 R，R 擁有權限 P | Kubernetes RBAC、一般後台系統、傳統 ERP | 好管理、易稽核、開戶離職只要改角色 | **無法自然表達「實例級（某張單）關係」**，容易角色爆炸 |
| **ABAC**（基於屬性） | 若 `f(User屬性, Resource屬性, 動作, 環境) == true` | AWS IAM Conditions、OPA / Rego、ASP.NET Policy | 表達力極強，支援金額、時間、IP、部門、合規條件 | **很難反向查詢**「這個人能看哪些資源」（ListObjects） |
| **ReBAC**（基於關係） | 圖中從 `user` 到 `object` 是否存在符合規則的路徑 | Google Zanzibar、OpenFGA、SpiceDB、GitHub / Google Drive | 天生支援資料夾繼承、群組嵌套、單筆分享、跨組織協作 | 模型設計門檻較高；分散式下要處理圖遍歷效能與一致性 |

### 一個白話比喻

想像一棟大樓的門禁：
- **ACL**：每扇門上貼一張紙，手寫「允許王小明、李小華進入」。
- **RBAC**：發「工程師卡」、「財務卡」、「訪客卡」，門鎖只認卡種。
- **ABAC**：門鎖內建規則引擎：「持財務卡 + 平日 09:00–18:00 + 內部員工狀態為在職 + 金庫金額警報未觸發」。
- **ReBAC**：看整個人的**關係網路**：「你是這份病歷所屬診所的主治醫師」**或**「你是這張 DICOM 影像的被分享會診醫師」**或**「你是該資料夾擁有者所屬團隊的成員」。

---

## 三、Google Zanzibar 論文精髓（2019）：把全世界權限變成一張圖

Google 在 2019 年發表 **Zanzibar** 論文，統一管理 YouTube、Google Drive、Docs、Calendar、Cloud 等所有產品的授權。它的規模非常驚人：管理超過數兆筆權限關係、每秒處理超過 1,000 萬次授權查詢、P95 延遲在 10 毫秒以內、可用率 > 99.999%。

今天開源界最紅的 **OpenFGA**（CNCF 專案）與 **SpiceDB**，都是 Zanzibar 的直接後裔。

### 1. 統一資料模型：Relation Tuple（關係元組）

Zanzibar 不管是 Drive 資料夾、YouTube 影片還是 Slack 頻道，全部存成同一種三元組格式：

```text
<object>#<relation>@<user>
```

更酷的是，`<user>` 不只能是一個具體的人，還可以是另一個集合（**Userset**）：

```text
# 直接指派
study:dicom_42#owner@user:dr_lin
clinic:jb_01#doctor@user:dr_chen

# 巢狀群組（Userset）：clinic:jb_01 的所有 doctor 都是這個資料夾的 viewer
folder:2026_q4#viewer@clinic:jb_01#doctor

# 資源從屬關係（父子繼承）：study:dicom_42 的 parent 是 folder:2026_q4
study:dicom_42#parent@folder:2026_q4

# 單筆跨院會診分享：外院醫師只能看這一張
study:dicom_42#viewer@user:dr_ext_tan
```

### 2. Namespace 設定（推導規則 / Rewrite Rules）

資料只存「**直接事實（Tuples）**」，「**誰能做什麼**」則由型別定義（Schema）自動推導：

- **Union（聯集 `or`）**：`viewer = viewer | editor | owner`（擁有者當然能編輯，能編輯當然能檢視）
- **Intersection（交集 `and`）**：`can_export = viewer and mfa_verified`
- **Exclusion（差集 `but not`）**：`can_view = viewer but not blocked`（明確封鎖優先）
- **Tuple-to-Userset（沿父節點繼承 `from`）**：`viewer from parent`（看得到資料夾，就看得到裡面的影像）

### 3. 五大核心操作

| API | 問題 | 範例 |
| :--- | :--- | :--- |
| **Check** | 某人能不能對某物件做某關係？ | `Check(user:dr_chen, can_view, study:dicom_42)` → `true / false` |
| **Expand** | 哪些人擁有某物件的某關係？ | 回傳一棵使用者集合樹（給 UI 顯示「誰有權限」） |
| **ListObjects** | 某人能存取哪些物件？ | `ListObjects(user:dr_chen, can_view, study)` → `[study:1, study:42]` |
| **Write** | 新增／刪除 Relation Tuple | 加入或移除一筆分享或群組成員 |
| **Watch** | 訂閱 Tuple 變更流 | 同步索引、觸發快取失效或稽核 |

### 4. 最陰險的分散式難題：New Enemy Problem（新敵人問題）

這是 Zanzibar 論文最精華、也最容易在面試與真實事故裡出現的坑，直接連回我們在第 **47 堂（一致性模型）**與第 **63 堂（Spanner TrueTime）**學過的知識！

看這個時間軸（嚴格照現實時間 `t1 < t2 < t3` 發生）：

1. **`t1`**：管理員把 **Alice** 從「機密資料夾」的授權清單裡**移除**。
2. **`t2`**：Bob 確認 Alice 已經被踢出後，才放心把一份「超機密報價單」存進這個資料夾，並告訴系統「這份新檔案要繼承資料夾權限」。
3. **`t3`**：Alice 馬上發出讀取這份新報價單的請求。

如果授權系統為了追求低延遲，隨便挑了一台**落後一點的唯讀副本（Stale Replica）**或過期的 Redis 快取來回答 `Check`：
- 它看到的是 **`t1` 之前**的舊資料夾 ACL（以為 Alice 還在群組裡），卻又套用到 **`t2` 之後**的新檔案內容！
- **結果**：Alice **既不應該在 `t1` 前看到新檔案（當時還沒上傳），也不應該在 `t2` 後看到（她已經被踢了）**——卻因為「時空錯位」真的讀到了！這就是 **New Enemy Problem**。

**Zanzibar 的解法：Zookie（一致性權杖，Consistency Token）+ Spanner TrueTime**

~~~mermaid
sequenceDiagram
    participant Bob as Bob (寫入端)
    participant App as 業務 API
    participant Z as Zanzibar / SpiceDB
    participant DB as Spanner / DB (MVCC)

    Bob->>Z: 1. t1: 移除 Alice 權限 (Commit TS = T1)
    Z-->>Bob: 回傳 Zookie(T1)
    Bob->>App: 2. t2: 上傳新檔案 (帶或記錄 T2)
    App->>Z: 要求最小一致性版本
    Z-->>App: 回傳新 Zookie(T2)
    App->>DB: 存檔案 metadata + zookie = T2

    Note over App,Z: 之後任何人讀這份新檔案時...
    App->>Z: 3. Check(Alice, view, new_file, at_least_as_fresh = T2)
    Z->>Z: 若本機快取 / 副本快照 < T2，必須等到 >= T2 才回答
    Z-->>App: 回傳 false (保證不會時空錯位)
~~~

簡單講：**Zookie 就是一個不透明的時間戳／版本號（例如 SpiceDB 的 `ZedToken`）**。它不需要每次查詢都強讀主庫（犧牲效能），而是採用 **Bounded Staleness / At-Least-As-Fresh**：
- 只要快取或副本的快照時間 `>= T2`，就能**安心高速直讀快取**；
- 只有副本比檔案本身的 `Zookie` 還舊時，才強制拉到較新的快照或回源查詢。

### 5. Zanzibar 維持 P95 < 10ms 的效能三招

1. **Leopard Index（扁平化索引）**：如果有「公司 → 部門 → 子部門 → 專案 → 團隊」10 層巢狀群組，每次 Check 都逐層遞迴一定逾時。Zanzibar 在背景把深層群組展開並壓平成「使用者 ↔ 集合」的跳表／倒排索引，讓層層成員判斷退化成近乎 O(1) 的集合比對。
2. **分散式快取 + 一致性雜湊（第 62 堂）**：依 `(object, relation, user)` 路由到固定快取節點提高命中率，並配合 **Request Hedging**（如果主節點過了 2ms 還沒回，立刻同時問備援節點，砍掉長尾延遲 P99）。
3. **Hotspot 防護（防止全員群組打爆）**：若 `user:*` 或「全員 10 萬人」群組變成熱點，快取分片與局部批次快取能避免單一節點 CPU 打滿。

---

## 四、OpenFGA 實戰模型：畫出一張多租戶診所／DICOM 影像權限圖

假設你要幫一家連鎖診所打造雲端影像系統，用 **OpenFGA DSL** 寫起來會非常直覺（這份檔就像資料庫 Schema 一樣進 Git 版控）：

```text
model
  schema 1.1

type user

type clinic
  relations
    define admin: [user]
    define doctor: [user] or admin
    define member: [user] or doctor

type folder
  relations
    define clinic: [clinic]
    define viewer: [user, clinic#member] or viewer from clinic
    define admin: admin from clinic

type study
  relations
    define parent: [folder]
    define owner: [user]
    # 可直接分享給外院醫師 (user)，也可從資料夾繼承
    define shared_viewer: [user]
    define can_view: owner or shared_viewer or viewer from parent
    define can_share: owner or admin from parent
```

> 實務註記：寫 OpenFGA 模型時要留意 `from` 關係只支援單跳 `userset_from_tupleset`（所以上面把 `admin` 先投影到 `folder` 上，再從 `study` 寫 `admin from parent`），寫完記得用 `fga model validate` 驗證並附上單元測試（`.fga.yaml`）。

看看請求 `Check(user:dr_ext_tan, can_view, study:dicom_42)` 和 `Check(user:dr_chen, can_view, study:dicom_42)` 是怎麼走的：

~~~mermaid
flowchart LR
    U1["user:dr_chen"] -->|doctor| C1["clinic:jb_01"]
    C1 -->|member| F1["folder:2026_q4"]
    F1 -.->|parent| S1["study:dicom_42"]
    U2["user:dr_ext_tan"] -->|shared_viewer| S1
    U3["user:dr_lin"] -->|owner| S1

    style S1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style U2 fill:#fff3e0,stroke:#ef6c00
~~~

- **`dr_chen`**：`user:dr_chen` → `clinic:jb_01#doctor` → `clinic:jb_01#member` → `folder:2026_q4#viewer` → `study:dicom_42#can_view` ✅
- **`dr_ext_tan`（外院會診醫師）**：不屬於 `clinic:jb_01`，但因為有一條 `shared_viewer` 邊直接連到 `study:dicom_42` → **只看得到這一張影像，看不到同資料夾的其他病患！** ✅

### 工程師最常撞牆的魔王題：`ListObjects` 與 SQL 分頁

很多工程師把 OpenFGA 導入後，第一天就寫出這樣的列表 API：

```go
// ❌ 災難寫法：N+1 Check + 分頁壞掉
rows := db.Query("SELECT * FROM studies ORDER BY created_at DESC LIMIT 100")
for _, r := range rows {
    if fga.Check(user, "can_view", "study:"+r.ID) {
        result = append(result, r)
    }
}
```

這會造成兩個嚴重 Bug：**① 100 筆資料打 100 次網路 RPC**；**② 過濾後可能只剩 3 筆，前端「第 1 頁 20 筆」直接開天窗！**

**業界三大正解**：

1. **ID 集合交集法（物件數 < 數萬筆）**：先呼叫 `ListObjects(user, can_view, study)` 拿到允許的 ID 清單，再下 `WHERE id = ANY($1) ORDER BY created_at DESC LIMIT 20 OFFSET 0`。
2. **混合粗篩法（最推薦給多租戶 SaaS）**：列表頁絕大部分資料其實來自「**同租戶**」，真正零星的跨租戶分享只有少數幾筆。
   - **主查詢**交給 **PostgreSQL RLS（第 98 堂）**＋`tenant_id` 索引高速分頁；
   - **額外共用清單**（`shared_viewer`）只會把少數外部資源 ID 撈出來，用 `WHERE tenant_id = $1 OR id = ANY($shared_ids)` 做合併排序。
3. **搜尋索引／物化視圖同步（大規模搜尋，如 Elasticsearch）**：訂閱 Zanzibar `Watch` 變更流，把簡化後的可見集合（如 `allowed_principals`）同步進搜尋文件裡（要留意更新延遲與大規模群組變更的重新索引成本）。

---

## 五、Policy-as-Code：OPA（Open Policy Agent）與 Rego

如果 Zanzibar / OpenFGA 強在「**誰跟誰有什麼關係**（圖）」，那麼 **OPA（Open Policy Agent）** 就強在「**現在的屬性與環境符不符合規則**（布林公式）」。

OPA 的核心哲學是把 **決策（PDP, Policy Decision Point）** 與 **執行（PEP, Policy Enforcement Point）** 徹底解耦：

- **PEP**：你的 Go API、ASP.NET Core Middleware、Envoy Proxy、Kubernetes API Server。它只負責收集 `input`（誰、做什麼、哪個資源、時間、IP、金額），問 PDP 一句「`allow?`」，然後照著回傳 `200` 或 `403`。
- **PDP**：OPA 引擎，載入用宣告式語言 **Rego** 寫的政策檔 + 參考資料，回傳決策結果（還可順便附帶拒絕原因 `reason` 與記錄 **Decision Log**）。

### OPA 三種部署拓樸的延遲與維運取捨

~~~mermaid
flowchart TB
    subgraph M1["模式 1：內嵌 SDK（如 Go 程式內）"]
        G1["Go API + OPA Engine (In-Process)"]
    end

    subgraph M2["模式 2：Sidecar / Daemon（Docker / K8s）"]
        A2["API Container"] -- "localhost HTTP/gRPC (<1ms)" --> O2["OPA Sidecar"]
    end

    subgraph M3["模式 3：集中式 PDP 服務"]
        A3["Service A"] --> C3["OPA Cluster"]
        B3["Service B"] --> C3
    end

    BP["Policy Bundle Server (S3 / Git CI)"] -. "定期拉取版本化規則" .-> M1
    BP -.-> M2
    BP -.-> M3
~~~

| 部署模式 | 單次求值延遲 | 適用場景 | 注意事項 |
| :--- | :--- | :--- | :--- |
| **內嵌 Library**（Go SDK / WASM） | **數十微秒（µs）**，零網路跳數 | 超高 QPS 熱路徑、單體／Go 微服務 | 非 Go 語言（如 C#）需用編譯好的 Rego WASM 或改走 Sidecar |
| **Sidecar**（K8s Pod 內） | **< 1 ms**（loopback） | 多語言微服務（Go + C# + Python 混編）、Envoy External Authz | 每個 Pod 多吃一點記憶體與 Bundle 同步連線 |
| **集中式服務** | **2–10 ms**（含網路 RTT） | 規則需要接很大一份集中資料、或呼叫量低但管理要集中 | PDP 變成高可用關鍵路徑，斷線要明確設計 Fail-Closed |

### 一段簡潔的 Rego ABAC 範例（電子發票作廢管制）

```rego
package erp.invoice

import rego.v1

default allow := false

# 預設必須同租戶（Fail-Closed，避免規則漏寫放行）
same_tenant if {
    input.user.tenant_id == input.resource.tenant_id
}

# 一般員工在上班時間內、且金額 <= RM 10,000（1,000,000 sen）可申請作廢
allow if {
    same_tenant
    input.action == "void"
    "finance_staff" in input.user.roles
    input.resource.amount_sen <= 1000000
    input.context.is_business_hours == true
}

# 超過 RM 10,000 必須是財務主管 + 已通過 MFA + 已完成第二人覆核
allow if {
    same_tenant
    input.action == "void"
    "finance_manager" in input.user.roles
    input.user.mfa_verified == true
    input.resource.second_approver_id != null
    input.resource.second_approver_id != input.user.id
}
```

寫好規則後，還可以像寫程式一樣用 `opa test` 跑單元測試、用 Git PR 做 Code Review，每次線上判斷都會產生帶 `policy_version` 與 `input` 的 **Decision Log**——稽核人員問「為什麼昨天讓這張單作廢」，直接查紀錄就有答案！

---

## 六、真實企業系統怎麼混搭？防禦縱深四層架構

千萬不要覺得「上了 OpenFGA 就可以把 RLS 拆掉」或「用了 OPA 就不需要角色」。成熟系統通常把四層疊起來，每一層各司其職：

~~~mermaid
flowchart LR
    Req["HTTP / gRPC 請求"] --> L1["1. AuthN 邊界層<br/>OIDC / JWT 驗簽 + 短期 Token"]
    L1 --> L2["2. Policy / ABAC 層 (OPA)<br/>時間、IP、MFA、金額門檻、停權狀態"]
    L2 --> L3["3. ReBAC 關係層 (OpenFGA)<br/>資料夾繼承、跨組織單筆分享"]
    L3 --> L4["4. 資料層最後防線 (DB RLS)<br/>強制 tenant_id 邊界 (第 98 堂)"]
~~~

> 實務建議：如果專案還在早期（例如 1 個團隊、10 張資料表），**先用 RBAC + PostgreSQL RLS + 結構化的 ASP.NET Core / Go Policy Layer** 就非常夠用，**不要一開始就上整套 SpiceDB 叢集**。等到真的出現「跨組織／資料夾多層繼承／單筆資源分享」或「多語言微服務規則必須集中稽核與熱更新」時，再引入 OpenFGA / OPA，架構演進會最舒服。

---

## 七、授權系統七大地雷與除錯清單

1. **預設放行（Fail-Open）**：連不到 OPA / OpenFGA 或規則拋例外時，誤寫成 `return true` 放行。正確永遠是 **Fail-Closed（預設拒絕）**，並搭配監控告警。
2. **把動態細粒度權限塞滿 JWT**：不只 Token 肥大到撐爆 HTTP Header（超過 8KB 被反向代理擋下），更致命的是**撤權延遲**。JWT 只放穩定身分（`sub`、`tenant_id`、短效期 5–15 分鐘），細粒度授權即時查授權引擎。
3. **忽略 New Enemy Problem**：用一般 Redis 快取 `Check` 結果卻沒帶 Zookie / 版本戳記，移權後短暫放行。寫入權限變更或新建子資源時，保存並傳遞 Consistency Token。
4. **圖裡出現循環（Cycle）或過深遞迴**：A 資料夾的 parent 是 B、B 的 parent 又是 A。授權引擎必須限制最大解析深度（如 OpenFGA 預設 `max_resolution_depth = 25`）與寫入防呆。
5. **N+1 Check 爆炸**：在 `for` 迴圈裡逐筆呼叫 `Check`。改用 `BatchCheck`、混合 RLS 粗篩或 `ListObjects`。
6. **沒有區分「誰被拒絕」的錯誤語義（404 vs 403）**：對外部或跨租戶請求，回 `403 Forbidden` 可能會洩漏「這個 `study_id` 真的存在」（ID 枚舉／探測漏洞）。敏感多租戶資源常刻意對無權者回 **`404 Not Found`**。
7. **只寫程式沒留 Decision Log**：出事後只知道「誰呼叫了 API」，不知道當時授權規則是哪一版、輸入屬性是什麼、有沒有走管理員例外。

---

## 八、跟你熟悉的技術棧連起來

- **C# / ASP.NET Core**：
  - 內建的 `[Authorize(Policy = "CanVoidInvoice")]` 搭配 `IAuthorizationRequirement` 與 `IAuthorizationHandler`，本質上就是一個乾淨的 **ABAC（PEP/PDP 介面）**。
  - 若搭配 **OpenFGA .NET SDK**，只要在自訂 `AuthorizationHandler` 裡呼叫 `Check`（帶入 `Zookie/Consistency` 與快取策略），業務 Controller 完全不必知道底層是 RBAC 還是圖遍歷。
  - 切記不要把幾百筆細粒度 permission claim 全塞進 ASP.NET Cookie / JWT。
- **Go**：
  - `net/http` 或 Gin Middleware 很適合當 PEP；Go 的一大主場優勢是 **OPA 官方原生 Go SDK（`github.com/open-policy-agent/opa/rego`）** 可以**直接內嵌進同一支 binary**，求值延遲只有數十微秒、零外部網路依賴，搭配定期拉取 Bundle 就能熱更新規則。
  - 呼叫 OpenFGA / SpiceDB gRPC 時，對同一條熱門 Check 可以搭配 `golang.org/x/sync/singleflight`，避免快取失效瞬間打爆授權叢集（Cache Stampede）。
- **Docker / Kubernetes / 雲端（Azure / GCP）**：
  - Kubernetes 原生授權就是 **RBAC**（`Role` / `ClusterRole` / `RoleBinding`），加上 **OPA Gatekeeper** 或 **Kyverno** 作為 Admission Controller（直接串連第 **85 堂供應鏈安全**：自動攔截使用 `:latest` tag、沒掛唯讀根目錄、或開了 `privileged: true` 的 Pod YAML）。
  - **Azure RBAC + Azure Policy / GCP IAM + IAM Conditions** 都是 **「階層繼承 + RBAC + ABAC 條件」** 的混合體（例如允許某帳號在特定時間或特定資源 tag 上操作）。
- **ERP / POS / MyInvois / 醫學影像（DICOM）實務**：
  - **DICOM 跨院會診 / 病歷分享**：同一位外院醫師只需要看「這 1 筆 study」7 天。這就是 ReBAC（OpenFGA + 帶 `exp` 的 conditional tuple）的主場。
  - **MyInvois / ERP 電子發票作廢與匯出**：角色 + 金額上限 + 雙人覆核 + 必須在營業時間 + 必須同 `tenant_id`，交給 OPA（ABAC）搭配 DB RLS（底層保險）最乾淨、最經得起稽核。

---

## 九、小測驗（共 3 題，答案將於第 100 堂開頭公布）

1. **New Enemy Problem 與 Zookie 除錯**：
   某協作文件系統用自建的授權服務（主從 PostgreSQL + Redis 60 秒快取 Check 結果），沒有任何版本權杖。今天發生一件資安事件：主管在 `14:00:01` 把員工 **Ben** 移出「薪資資料夾」，確認後在 `14:00:05` 上傳了一份新的「2027 調薪表」進該資料夾；結果 Ben 在 `14:00:08` 點連結，竟然成功下載了這份他從來不該看的新檔案。
   - (a) 為什麼「單純快取 Check 結果 60 秒」或「隨機讀 Lag 5 秒的副本」會造成這種 **New Enemy Problem**？（提示：Ben 在 `14:00:01` 之前也沒看過這份新檔。）
   - (b) 如果改用 Zanzibar / SpiceDB 的 **Zookie（Consistency Token）** 思維，上傳新檔案與讀取新檔案時，系統流程要怎麼改才能兼顧「高命中率快取」與「絕不時空錯位」？

2. **授權模型選型與架構設計**：
   你幫客戶設計一套**多租戶連鎖診所 DICOM 影像與報告平台**，同時有四條需求：
   - ① 租戶 A 永遠不能看到租戶 B 的任何病患資料；
   - ② 同診所內「放射科醫師」預設可以查看該診所資料夾底下所有影像；
   - ③ 遇到疑難病例時，主治醫師可以把**單一筆影像**限時 72 小時分享給外院醫師（該外院醫師看不到同診所其他病例）；
   - ④ **非營業時間**（晚上 10 點後）或**未開啟 MFA** 的帳號，一律禁止批次下載原始 DICOM 檔案。
   - 請把這四條需求分別對應到 **RLS / RBAC / ReBAC / ABAC（OPA）** 中最適合的層，並說明為什麼**不該把所有權限清單直接塞進效期 8 小時的 JWT**？

3. **`ListObjects` 分頁爆炸與 OPA 部署模式取捨**：
   某 Go 多租戶 ERP 系統遇到兩個效能問題：
   - ① 財務人員打開「發票列表頁」（系統總共 50 萬筆發票、每頁 20 筆），後端先用 SQL 撈 `LIMIT 20`，再跑 `for` 迴圈逐筆打 OpenFGA `Check`。結果 API P99 高達 800ms，而且第 1 頁常常只顯示 4 筆。
   - ② API Gateway 每一筆高 QPS 請求（每秒 15,000 次）都需要判斷一條簡單的 ABAC 規則（同租戶、IP 白名單、方案額度），架構師正在猶豫要把 OPA 部署成「獨立集中式叢集」還是「Go 內嵌 SDK / Sidecar」。
   - 請分別給出 ① 的正確修正架構（兼顧分頁完整性與低延遲），以及 ② 的部署選擇與原因。

<details><summary>參考答案</summary>

1. **New Enemy Problem 與 Zookie 除錯**：
   - **(a)** 授權系統將「**`14:00:01` 之前的舊權限快照**（Ben 還在資料夾群組裡，或 Redis 裡存了 `true`）」套用到了「**`14:00:05` 之後才存在的新檔案**」上，造成因果倒錯。這就是 **New Enemy Problem**——即使把檔案與 ACL 分開看各自都曾經合法，但兩者在不同時間點的快照被混用，產生了從未真實存在過的非法授權組合。
   - **(b)** 採 Zanzibar **Zookie（Consistency Token）** 的 *at-least-as-fresh* 機制：
     1. `14:00:01` 移除 Ben 權限時，授權服務回傳最新權杖 `T1`；
     2. `14:00:05` 上傳新檔案時，業務 API 取得授權服務當前權杖 `T2`（保證 `T2 >= T1`），並把 `zookie = T2` 存進該新檔案的資料庫欄位裡；
     3. `14:00:08` Ben 讀取新檔案時，API 必須把 `at_least_as_fresh = T2` 帶進 `Check(Ben, view, new_file, T2)`；
     4. 授權節點檢查自己的快取／副本版本：若 `< T2`，就**不准用舊快取回答**，必須等到同步至 `>= T2` 或回源查新快照，從而回傳 `false`；相反地，如果讀取的是一份很久以前上傳的老檔案（`zookie = T0`），只要副本 `>= T0` 就能繼續高速吃快取。

2. **授權模型選型與架構設計**：
   - **① 租戶 A 永遠看不到租戶 B**：**PostgreSQL RLS（Pool 隔離最後防線，第 98 堂）**，用 Transaction 層級 `set_config('app.current_tenant_id', $1, true)` 配 `FORCE ROW LEVEL SECURITY`，防止漏寫 `WHERE`。
   - **② 同診所「放射科醫師」看該診所所有影像**：**RBAC + 階層關係（ReBAC 群組邊）**，用 `clinic:a#radiologist` 賦予整個資料夾的 `viewer` 權限，避免每新增一張影像就手動逐筆授權。
   - **③ 單筆影像限時 72 小時分享給外院醫師**：**ReBAC（OpenFGA / SpiceDB Conditional Relation Tuple）**，對該 `study` 新增一條直連外院醫師的 `shared_viewer` 邊並附帶 `expires_at` 條件（到期自動失效），不影響同診所其他影像。
   - **④ 非營業時間／未開 MFA 禁批次下載**：**ABAC（OPA / Rego）**，因為這依賴**動態環境與請求屬性**（當前時間、`mfa_verified`、動作為 `bulk_export`）。
   - **為何不塞進 8 小時 JWT**：① 權限與單筆分享數量會爆表，撐爆 HTTP Header；② **撤權延遲（Revocation Lag）**——當外院醫師 72 小時到期、或某醫師離職停權時，舊 JWT 在過期前仍會被放行，形成長達數小時的資安空窗。

3. **`ListObjects` 分頁爆炸與 OPA 部署模式取捨**：
   - **① 發票列表頁修正**：不能先 `LIMIT 20` 再在應用層過濾（會 N+1 RPC 且分頁缺頁）。最佳做法是**混合粗篩架構（Hybrid Pre-filtering）**：
     - 99% 的內部發票本來就屬於同一個 `tenant_id`，交給 **SQL + PostgreSQL RLS + 複合索引 `(tenant_id, created_at DESC)`** 直接分頁查出精確 20 筆；
     - 額外跨租戶單筆分享給該使用者的少數發票 ID，先向 OpenFGA 查出（或維護一份同步的 `shared_invoice_ids` 表），在 SQL 裡用 `WHERE tenant_id = $1 OR id = ANY($shared_ids)`（或 `UNION`）合併排序後再 `LIMIT 20`；
     - 若有大量複雜條件與全文檢索，則訂閱授權系統 `Watch` 事件流，將可見原則同步進搜尋引擎索引。
   - **② 高 QPS API Gateway 的 OPA 部署**：選 **Go 內嵌 SDK（或編譯成 WASM / 同 Pod Sidecar）**，**不要**用獨立集中式 PDP 叢集。原因：每秒 15,000 次跨網路呼叫會多出數毫秒 RTT、增加序列化開銷，而且集中式 PDP 一旦抖動或斷線，全站熱路徑跟著雪崩。內嵌 SDK 在本機記憶體求值僅需**數十微秒（µs）**，搭配背景定期拉取版本化 **Policy Bundle** 即可同時兼顧超低延遲、高可用與集中版控。

</details>
