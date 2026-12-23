# 第 97 堂：瀏覽器核心與前端渲染底層（Event Loop、DOM/CSSOM、Layout/Paint/Composite 與 GPU 加速）

> **整體架構定位**：這堂課把先前學過的**作業系統程序與隔離（第 1、12 堂）**、**事件迴圈與非同步 I/O（第 7、51、52 堂）**以及**GPU 平行運算（第 55 堂）**搬到使用者每天面對的「客戶端執行環境」——回答一個每位全端工程師都遇過的問題：**「為什麼後端 API 只花了 30ms，網頁卻還是卡成投影片？瀏覽器到底是怎麼把 HTML、CSS、JavaScript 變成螢幕上的 60/120 FPS 像素的？」**

---

## 0. 先公布第 96 堂小測驗重點解答

1. **為什麼裸 Parquet + S3 不能當資料庫？**：
   - **(a)** S3 是物件儲存而非 POSIX 檔案系統，**不支援多檔案原子提交或目錄原子切換**，BI 查詢透過 `LIST` 會直接看到已經上傳完成但同批次尚未結束的部分檔案。改用 Apache Iceberg 後，所有新 Parquet 檔都在鎖外寫好，**最後才透過 Catalog 的原子指標切換（CAS）一次把整批檔案暴露在新的 Snapshot 中**，讀取端只會看到舊 Snapshot 或完整新 Snapshot，不會看到寫一半的狀態。
   - **(b)** 引發了**小檔地獄（Small File Problem）**：大量小 Parquet 讓 S3 GET 次數暴增、Manifest metadata 膨脹，讀寫與解壓縮效率大幅下降。解法：① 在寫入端或緩衝層（如 Kafka/Memory batching）累積到數十～數百 MB 再 Flush；② 定期執行 **Compaction（Bin-packing）**，把小檔合併成 128～512 MB，並定期清理過期快照（Snapshot Expiration）。

2. **OCC 並行提交除錯**：
   - **(a)** Catalog 的 CAS 會失敗（目前版本已是 `v2`，而非預期的 `v1`），防止 Writer B 靜默覆蓋 Writer A 的新訂單。
   - **(b)** **不需要重傳 Parquet 檔案**，因為那些不可變的資料檔早已成功寫在 S3 上了。Writer B 只需重讀 `v2.metadata.json`，確認 A 寫 12-22、B 寫 12-10（沒有重疊衝突），就在記憶體產生合併兩者的新 `v3.metadata.json`，再做一次 `CAS(expected: v2, new: v3)`。只有當兩者修改或刪除了同一批資料檔／重疊資料範圍時，才會判定為真正衝突而需要重算重試。

3. **Schema Evolution、Delete 策略與垃圾回收**：
   - **(a)** Iceberg 依據**全局唯一且永不重用的 `field-id`** 追蹤欄位，而非名稱字串。舊 `note` 是 `id=5`，新加回來的 `note` 會拿新的 `id=6`，讀舊 Parquet 找不到 `id=6` 會安全回傳 `NULL`。
   - **(b)** 選 **Merge-on-Read (MoR)**。CoW 在大量零碎更新下會不斷重寫整顆大 Parquet，寫入放大嚴重；MoR 只寫小巧的 Delete File，代價是讀取端必須合併刪除紀錄導致查詢漸慢，解法是背景定期跑 **Compaction**。
   - **(c)** 設成 `0 秒` 會**誤刪其他並行寫入中、已上傳 Parquet 到 S3 但尚未完成 Catalog Commit 的合法新檔**，等該 Writer 完成 Commit 後查詢就會報 FileNotFound（表損壞）。因此必須保留足夠緩衝期（如 2～3 天）。

---

## 一、瀏覽器本身就是一個「迷你作業系統」：多程序架構

現代瀏覽器（以 Chromium 為代表）早就不是「一個程序開十個分頁」。它刻意把不同職責拆成多個**彼此隔離的作業系統程序**，透過 **IPC（Inter-Process Communication）** 溝通：

- **Browser Process**：老大。管理網址列、分頁框架、權限、書籤、以及協調其他程序。
- **Network Process**：負責 DNS、TCP/TLS、HTTP/2 & HTTP/3 連線池與快取（連結第 13～19 堂）。
- **GPU Process**：唯一直接和作業系統顯示驅動對話的程序，負責把各個分頁畫好的圖層貼圖（Texture）合成本機螢幕畫面。
- **Renderer Process**（沙盒內，權限極低）：每個站點原則上一個獨立程序（**Site Isolation**）。裡頭的主執行緒（Main Thread）同時跑：**JS 引擎（V8）**、**HTML/CSS 解析**、**排版（Layout）**、**繪製（Paint）**。另有獨立的 **Compositor Thread** 與 **Raster Workers**。
- **Web Worker / Service Worker**：跑在 Renderer 裡（或獨立背景）的額外執行緒，**沒有 DOM 權限**，但能幫忙做耗時的影像解碼、加密、大量 JSON 解析。

這跟我們學過的**容器隔離（第 12 堂）**與 **AI Agent 沙盒（第 95 堂）**是同一個設計哲學：一個分頁的 JS 崩潰或被惡意網頁攻擊，不會拖垮整個瀏覽器或偷走其他分頁的網銀 Cookie（OS 虛擬記憶體隔離 + Site Isolation）。

> **直覺類比**：Renderer 的 **Main Thread** 就像一間單人餐廳裡的「唯一大廚」，要同時負責點單（事件）、切菜炒菜（JS 邏輯）、擺盤（Layout）和寫菜單（DOM 操作）；而 **GPU Process** 則是「出餐傳送帶與擺盤牆」，能極快地把已經做好的整盤菜平行移動位置，不需要叫大廚重炒一次。

---

## 二、關鍵渲染路徑（Critical Rendering Path）：從程式碼到像素

瀏覽器收到 HTML 後，大致要走過這條管線才能把一幀畫面送到螢幕：

~~~mermaid
flowchart LR
    HTML["HTML 位元組"] --> DOM["DOM Tree"]
    CSS["CSS 位元組"] --> CSSOM["CSSOM Tree"]
    DOM --> RT["Render Tree<br/>(僅含可見節點)"]
    CSSOM --> RT
    RT --> L["1. Layout (Reflow)<br/>計算每個盒子的位置與大小"]
    L --> P["2. Paint<br/>產生繪製指令清單"]
    P --> R["Rasterize (多執行緒)<br/>轉成 GPU Texture Tiles"]
    R --> C["3. Composite (GPU)<br/>合成各圖層輸出到螢幕"]
~~~

幾個容易忽略但超實用的細節：

1. **`display: none` vs `visibility: hidden`**：
   - `display: none` **不會進入 Render Tree**，不佔空間，切換時會觸發 **Layout + Paint + Composite**。
   - `visibility: hidden` **仍在 Render Tree 佔著位置**，只是不畫出來，切換時通常只觸發 **Paint + Composite**（不用重算幾何位置）。
2. **JS 會阻塞 HTML 解析，CSS 會阻塞首次渲染**：
   - 瀏覽器遇到一般的 `<script>` 會先停下建 DOM、等腳本下載執行完（因為 JS 可能改 DOM），所以實務上都加 `defer` 或 `type="module"`。
   - CSS 雖然不會擋住 DOM 解析，但瀏覽器為了避免閃出「沒穿衣服的醜網頁」（FOUC），會等 CSSOM 建好才開始渲染。
3. **Rasterization（點陣化）已經高度平行化**：
   - Paint 階段在主執行緒上其實只是「錄製畫圖指令」（例如：在 `(10, 20)` 畫一個 `200x100` 的藍色矩形），真正把指令算成像素點陣圖的是背景的 **Raster Workers** 或 **GPU**（切分成許多 256×256 的 Tiles，只先畫螢幕看得到的那幾塊）。

---

## 三、為什麼 `transform` 絲滑順暢，`top/left/width` 卻掉幀？

這就是前端效能優化最核心的一張對照表——**每改一次樣式，你讓瀏覽器從管線的哪一站重跑？**

| 你修改的屬性 | 觸發階段 | 跑在哪條執行緒 | 成本體感 |
| :--- | :--- | :--- | :--- |
| `width`、`height`、`top`、`left`、`margin`、`padding`、`font-size` | **Layout → Paint → Composite** | 主執行緒全程參與 | **最貴**：牽一髮動全身，可能重算整頁幾何 |
| `color`、`background-color`、`box-shadow`、`border-color` | **Paint → Composite** | 主執行緒仍要重錄繪製指令 | **中等**：不影響他人位置，但大面積模糊陰影很吃力 |
| `transform`、`opacity`、`filter`（獨立合成層時） | **只有 Composite** | **Compositor Thread + GPU Process** | **極快**：把現有貼圖交給 GPU 矩陣平移／縮放／調透明度 |

### 1. 圖層合成（Compositing Layer）怎麼辦到「繞過主執行緒」？

當某個元素滿足特定條件（例如 `transform: translate3d(...)`、`will-change: transform`、`position: fixed`、`<video>`、WebGL `<canvas>`），瀏覽器會把它**升級（Promote）成獨立的合成圖層**，單獨畫成一張 GPU 紋理貼圖。之後你做動畫移動它時，**哪怕主執行緒正在忙碌算 JS，GPU 只要乘一個 4×4 變換矩陣**就能把這張貼圖滑到新位置——完全不用重排也不用重畫！

### 2. 常見效能殺手：Layout Thrashing（強制同步排版）

正常情況下，瀏覽器很聰明，會把你同一個 JS 函式裡連續做的 10 次 DOM 樣式修改「**先存起來，等幀尾一次算 Layout**」。
但如果你「**改完立刻讀幾何屬性**」，瀏覽器被迫當場停下來立刻重算一次 Layout，才能回傳正確數字給你：

```ts
// ❌ 壞寫法：讀寫交錯，N 個元素強制觸發 N 次同步 Layout
for (const el of items) {
  const h = el.offsetHeight;         // 強迫瀏覽器現在就 Flush Layout！
  el.style.height = (h + 10) + "px"; // 弄髒佈局
}

// ✅ 好寫法：先全部讀取（Batch Reads），再全部寫入（Batch Writes）
const heights = items.map(el => el.offsetHeight);
items.forEach((el, i) => {
  el.style.height = (heights[i] + 10) + "px";
});
```

會觸發強制同步排版的「讀取地雷」包含：`offsetWidth/Height/Top/Left`、`clientWidth/Height`、`scrollTop/Height`、`getBoundingClientRect()`、`getComputedStyle()`。

### 3. 反模式：濫用 `will-change: transform`

很多人覺得「既然獨立圖層好快，那我給所有 500 張卡片都加上 `will-change: transform` 吧！」
**代價是 GPU 顯存（VRAM）與圖層樹管理成本爆炸**：每一張圖層都要在 GPU 存一份獨立紋理（例如 1000×1000×4 bytes ≈ 4MB），500 張卡片瞬間吃掉數百 MB～GB 顯存，反而讓手機或筆電開始狂卡甚至閃退（Layer Explosion）。原則很簡單：**只給當下真的正在做動畫的少數元素開，動畫結束就拿掉。**

---

## 四、Event Loop、Microtask 與 Rendering Opportunity

假設你的螢幕是 **60Hz**，代表瀏覽器每 **`16.6ms`** 就要交出一張新畫面；如果是 MacBook Pro 的 **120Hz（ProMotion）**，預算更只剩 **`8.3ms`**！扣除瀏覽器自己排版繪製的時間，留給你的 JS 通常不到 **10ms**（甚至 4ms）。

Main Thread 的排程其實就是一個永不停歇的 **Event Loop（事件迴圈）**，但它跟 Node.js / Go 最大的差別是：**它還要安插「渲染機會（Rendering Opportunity）」！**

~~~mermaid
flowchart TD
    S["取出 1 個 Macrotask<br/>(setTimeout / click / fetch callback / MessageChannel)"] --> Run["執行同步 JS 直到 Call Stack 清空"]
    Run --> M{"Microtask Queue<br/>還有任務嗎？"}
    M -- "有 (Promise.then / queueMicrotask / MutationObserver)" --> RunM["全部執行完畢<br/>(含執行中新增的 Microtask！)"]
    RunM --> M
    M -- "空了" --> R{"到了下一個 VSync<br/>需要渲染畫面嗎？"}
    R -- "是 (約每 16.6ms / 8.3ms)" --> RAF["執行 requestAnimationFrame 回呼"]
    RAF --> Pipe["Style → Layout → Paint → Composite<br/>送交 GPU 顯示"]
    Pipe --> S
    R -- "否" --> S
~~~

把這張圖背下來，就能立刻解釋三個超經典的現象：

1. **Microtask 的優先權高於渲染與 Macrotask**：
   每個 Macrotask 結束後，瀏覽器**必須把 Microtask Queue 徹底清空，哪怕執行途中又塞了新的進去**，才會輪到渲染畫面或下一個 `setTimeout`。
2. **Microtask Starvation（微任務餓死畫面）**：
   如果你寫了遞迴的 `function loop() { Promise.resolve().then(loop); }`，Call Stack 雖然每次都短暫空了，但 Microtask Queue **永遠清空不了**，瀏覽器永遠走不到 `Rendering Opportunity`，整個分頁按鈕點不動、畫面完全凍結！相對地，遞迴 `setTimeout(loop, 0)` 每輪只跑一個 Macrotask，中間會讓出控制權給瀏覽器去渲染和處理點擊事件。
3. **Long Task（> 50ms 的單一任務）與 INP**：
   無論是同步跑超大迴圈、解析 20MB JSON，還是 React/Blazor 一口氣 diff 一萬個節點，只要一個任務卡住主執行緒超過 50ms，使用者點擊按鈕的反應延遲（**INP: Interaction to Next Paint**）就會飆高，視覺上就是「掉幀＋當機感」。

---

## 五、跟你的實務連結：DICOM/Canvas、Blazor、React 與 AI 串流

### 1. Canvas 2D 與高解析影像檢視器（連結你的 DICOM / 病理影像經驗）

做醫學影像檢視器時，拖曳、縮放（Zoom/Pan）、調窗寬窗位（Window/Level）或畫標註框，最容易把 Main Thread 塞爆：

- **雙層（多層）Canvas 疊放**：把「高解析度靜態影像層」放在下層 Canvas，把「滑鼠游標、量測線、框選 ROI 標註層」放在上層透明 Canvas。滑鼠每秒觸發 120 次 `mousemove` 時，只清掉並重畫**上層幾條線**，完全不動下層幾百萬像素的醫學影像。
- **拖曳縮放先用 CSS `transform`，放開再重算像素**：使用者拖曳滑鼠平移時，直接對 Canvas 元素改 `transform: translate3d(dx, dy, 0) scale(s)`，完全走 GPU Composite（零重繪）；等滑鼠放開（或用 `rAF` 防抖）再真正用高解析度 tile 重畫清晰畫面。
- **解碼與像素運算丟給 Web Worker + OffscreenCanvas**：像 DICOM 的 JPEG2000 解碼、16-bit 轉 8-bit LUT 映射，全都放在 Worker 執行緒算完再把 `ImageBitmap` 傳回主執行緒貼上（`transferable` 零拷貝轉交，連結第 4 堂記憶體觀念與第 53 堂資料移動成本）。

### 2. React vs Blazor：框架不會繞過渲染管線

很多人有個誤解：「用 Virtual DOM 就很快」。其實 **React 的 Virtual DOM 只是在 JS 記憶體裡幫你算「最小差異」**，真正改動螢幕的最後一哩路，還是同一條瀏覽器 Critical Rendering Path！
- **React Fiber** 為什麼要把渲染工作拆成小塊？就是為了避免大型元件樹 diff 變成一個 Long Task，必要時能把主執行緒還給高優先級的使用者輸入（Concurrent Rendering / `useTransition`）。
- **Blazor Server**：元件狀態與 diff 運算在 .NET Core 伺服器端，透過 **SignalR（WebSocket）** 傳送二進位 DOM patch 給瀏覽器。好處是客戶端 JS 主執行緒很輕（不用載入大型 WASM runtime），**瓶頸轉移到網路 RTT 與伺服器記憶體（每個連線一份 Circuit 狀態）**；滑鼠高頻拖曳若每次都回伺服器算，絕對會卡爆，必須留在前端 JS/Canvas 處理。
- **Blazor WebAssembly**：.NET runtime 透過 WASM 跑在瀏覽器**同一條 Main Thread** 上！好處是離線與低延遲，但要注意兩大雷點：① 同步跑重 CPU 運算（如大量 CSV/影像解析）會直接凍結 UI 畫面；② **高頻率 JS Interop（每幀來回序列化跨界呼叫幾千次）**會有不小的序列化與邊界切換開銷，應該批次打包傳遞（如一次傳 `Float32Array` 或批次指令）。

### 3. AI 串流回應（SSE / WebSocket）的常見卡頓

做 AI 聊天網站或串流助理時，後端可能每秒吐出 80～150 個 token chunk。如果**每收到一個 SSE chunk 就立刻 `setMessages(...)` 加上重新 parse 整段 Markdown**：
- 1 秒內觸發上百次 diff + DOM 更新 + Layout，甚至遠超螢幕更新率（60Hz 最多也只能顯示 60 次）！
- **正確做法**：收到的 chunk 先 append 進一個 ref / 緩衝字串（純 JS 操作，幾奈秒），再用 **`requestAnimationFrame`** 節流——**每個渲染幀最多只 commit 一次 state 更新到畫面**；更長的文件則搭配分段渲染（已完成段落 memoize 凍結，只重新 parse 正在生長的最後一段）。

---

## 六、實戰除錯與優化清單

1. **先量再改（Chrome DevTools → Performance）**：錄製 3 秒操作，看 Main 軌道右上角帶**紅三角**的 **Long Task**；點進去就能直接分辨時間是花在 **Scripting（JS）**、**Rendering（Layout/Recalculate Style）** 還是 **Painting**。
2. **長列表必開虛擬化或 `content-visibility: auto`**：10,000 列資料只渲染視口內的 30 列（Virtual List）；靜態長文區塊加上 CSS `content-visibility: auto`，讓瀏覽器自動跳過螢幕外的 Layout 與 Paint。
3. **動畫鐵律**：優先動 `transform` 與 `opacity`；避免用 `filter: blur()` 大面積動畫；善用 `contain: layout paint` 告訴瀏覽器某張卡片內部變化不會影響外部其他區塊。
4. **注意 `requestAnimationFrame` 的正確用法**：它不是「一定 60Hz 的計時器」，而是「**下一次螢幕重繪前的預約單**」，切到背景分頁時瀏覽器會自動暫停省電；真正算動畫位移時，應該用回呼傳進來的 `timestamp` 計算時間差（delta time），才能在 60Hz 和 120Hz 螢幕上保持一樣的移動速度。

---

## 七、小測驗（共 3 題，答案將於第 98 堂開頭公布）

1. **Event Loop 執行順序與畫面凍結**：
   看下面這段程式碼：
   ```js
   console.log("1");
   setTimeout(() => console.log("2"), 0);
   Promise.resolve().then(() => console.log("3"));
   queueMicrotask(() => console.log("4"));
   console.log("5");
   ```
   - (a) 請寫出 console 的**確切輸出順序**，並用一句話解釋原因。
   - (b) 如果工程師為了寫一個「平滑動畫／無限檢查狀態迴圈」，分別寫了遞迴的 `Promise.resolve().then(loop)` 與遞迴的 `setTimeout(loop, 0)`，哪一個會導致整個分頁畫面完全凍結、連按鈕都點不動？為什麼？

2. **動畫卡頓與醫學影像 Canvas 除錯**：
   某頁面有兩個效能問題：① 用 JS 迴圈在 100 張列表項目上「先讀 `el.offsetHeight`、立刻改 `el.style.height`」並同時用 `left/top` 做滑動動畫，結果只有 15 FPS；② 工程師發現 `will-change: transform` 很神奇，於是直接寫在 `* { will-change: transform; }` 裡，結果手機開網頁變超慢甚至閃退。
   - (a) 問題 ① 同時踩到了哪兩個底層地雷？請分別給出具體改法。
   - (b) 問題 ② 為什麼會造成手機閃退？正確的使用原則是什麼？

3. **Blazor / React / AI 串流實務判斷**：
   - (a) 你正在用 **Blazor** 做一個需要「滑鼠拖曳即時畫矩形框選（ROI）」的網頁檢視器。為什麼不該把 `mousemove` 座標送去 **Blazor Server** 更新 DOM？如果改用 **Blazor WASM + Canvas**，又該怎麼避免高頻渲染卡頓或解碼阻塞？
   - (b) AI 後端透過 SSE 每秒推送 120 個文字 chunk，前端每收到一個 chunk 就立刻觸發 React `setState` 並重新解析整篇 Markdown，畫面明顯掉幀發燙。請設計一個更省資源、最多跟上螢幕更新率的前端更新策略。

<details><summary>參考答案</summary>

1. **Event Loop 執行順序與畫面凍結**：
   - **(a)** 輸出順序是：**`1 → 5 → 3 → 4 → 2`**。原因：同步程式碼（`1`、`5`）會最先在 Call Stack 跑完；接著瀏覽器在進入渲染或下一個 Macrotask 之前，會先把所有 Microtask（`Promise.then` 的 `3` 和 `queueMicrotask` 的 `4`，照先進先出順序）全部清空；最後才會執行下一個 Macrotask（`setTimeout` 的 `2`）。
   - **(b)** 遞迴的 **`Promise.resolve().then(loop)`** 會凍結整個分頁。因為 Event Loop 在每個 Macrotask 結束後，**必須把 Microtask Queue 徹底清空（包含執行途中新增的）**才會進入 Rendering Opportunity 和處理點擊事件，造成 **Microtask Starvation**。而 `setTimeout(loop, 0)` 每次只把任務塞進下一個 Macrotask，本輪結束後瀏覽器仍有空檔渲染畫面與回應使用者輸入。

2. **動畫卡頓與醫學影像 Canvas 除錯**：
   - **(a)** ① **Layout Thrashing（強制同步排版）**：讀寫交錯讓瀏覽器被迫對 100 個元素連續重算 100 次 Layout。改法：拆成**先全部讀取、再全部寫入**的兩階段批次操作。② **動畫觸發 Layout/Paint**：修改 `left/top` 會讓主執行緒每幀都重跑 Layout → Paint → Composite。改法：改用 **`transform: translate3d(x, y, 0)`**，交給 Compositor Thread 與 GPU 直接搬移圖層貼圖，繞過主執行緒排版與繪製。
   - **(b)** 寫在全域選擇器上會把頁面所有元素都強制升級成獨立的 **GPU Compositing Layer**，每個圖層都需要配置獨立的 GPU 紋理記憶體（VRAM）與圖層樹管理開銷，引發 **Layer Explosion**，手機記憶體吃光就會卡死或閃退。正確原則是：**只對當下確實正在做動畫的少數元素套用，動畫結束後就移除**。

3. **Blazor / React / AI 串流實務判斷**：
   - **(a)** Blazor Server 每次更新都要走 **SignalR（WebSocket）往返伺服器**計算 diff 再送 DOM patch 回瀏覽器，受網路延遲（RTT）與伺服器 CPU/記憶體限制，高頻滑鼠事件會嚴重延遲且浪費頻寬與伺服器資源。改用 **Blazor WASM + Canvas** 時：① 把靜態影像與動態標註框拆成**雙層 Canvas**，滑鼠移動只重畫上層標註；② 拖曳平移縮放先用 CSS `transform`，放開後再重繪清晰像素；③ 將影像解碼或大型運算丟到 **Web Worker / OffscreenCanvas** 執行，避免卡死 WASM 所在的 Main Thread，並以**批次／TypedArray** 減少高頻 JS Interop 的序列化開銷。
   - **(b)** ① 用一個可變的緩衝區（如 `useRef` 或模組變數）先累積收到的 SSE chunk，**不要每收一個 chunk 就呼叫 `setState`**；② 搭配 **`requestAnimationFrame`** 節流，每個螢幕渲染幀（60Hz 約 16.6ms）最多只 flush 一次狀態更新到畫面（避免無謂的超過螢幕刷新率的重繪）；③ Markdown 解析也做分段快取：已經結束的歷史段落透過 `memo` 凍結不再重解析，每幀只重新 parse 正在輸出的最後一小段。

</details>
