# 第 103 堂：文字編碼、Unicode、字型渲染與正規表示式引擎（UTF-8/16、Grapheme Cluster、NFA vs RE2 防 ReDoS）

> **整體架構定位**：這堂課站在 **OS 位元組流與本地化（第 6、80 堂）**、**序列化與網路傳輸（第 22 堂）**、**資料庫儲存與索引（第 23、24 堂）** 以及 **瀏覽器渲染管線（第 97 堂）** 的交界處，回答一個每個工程師都踩過雷的根本問題：**「一段文字從網路/磁碟進來，經過記憶體字串、資料庫比對、正規表示式驗證，最後畫到螢幕或 PDF 上，為什麼明明『看起來像一個字』，卻常常出現亂碼、長度算錯、比對失敗、豆腐塊 □，甚至一個 regex 就讓整台伺服器 CPU 飆到 100%？」**

---

## 一、Unicode 不是編碼方式：先把「編號」跟「位元組」切開

初學者最容易混淆的觀念是把 **Unicode** 和 **UTF-8** 混為一談。其實它們是兩層完全不同的抽象：

1. **Unicode（字元集標準）**：只負責給全世界每個抽象字元一個唯一的編號，稱為 **Code Point（碼位）**，寫作 `U+XXXX`。範圍是 `U+0000` ～ `U+10FFFF`（共 1,114,112 個碼位，分成 17 個平面 Plane 0～16）。
   - **BMP（Basic Multilingual Plane，Plane 0）**：`U+0000` ～ `U+FFFF`，英文字母、標點、常用漢字、日韓文字都在這裡。
   - **輔助平面（Supplementary Planes，Plane 1～16）**：超過 `U+FFFF`，包含大量 **Emoji**（如 😀 `U+1F600`）以及 **生僻漢字 / 人名用字**（如 **𠮷** `U+20BB7`，中日韓統一表意文字擴展 B 區）。
2. **UTF-8 / UTF-16 / UTF-32（編碼方案）**：負責決定「怎麼把每個 Code Point 轉成實際存在記憶體或磁碟裡的 **bytes**」。

### 三大 UTF 編碼對照表

| 編碼 | 最小單位（Code Unit） | 每個 Code Point 長度 | 需要 BOM / Endianness？ | 向後相容 ASCII？ | 自同步（Self-sync）？ | 主要戰場 |
| --- | --- | --- | --- | --- | --- | --- |
| **UTF-8** | 1 byte（8 bits） | 1～4 bytes（變長） | 否（固定位元組序） | **是** | **是** | Linux、Go、Rust、Web、JSON、網路協議、檔案系統 |
| **UTF-16** | 2 bytes（16 bits） | 2 或 4 bytes（變長） | **是**（LE / BE） | 否 | 否（須看代理對） | C# / .NET、Java、JavaScript 記憶體字串、Windows API、SQL Server `nvarchar` |
| **UTF-32** | 4 bytes（32 bits） | 4 bytes（定長） | **是**（LE / BE） | 否 | 是 | 少數內部運算（隨機存取 O(1)，但純英文膨脹 4 倍） |

### 親手拆解 UTF-8 與 UTF-16 怎麼打包位元

#### 1. UTF-8：用前綴位元標記長度與接續（自同步設計）

UTF-8 的天才設計在於「**看任何一個 byte 的高幾位，就能立刻知道它是字元開頭還是中間**」：

- **1 byte**（`U+0000`～`U+007F`）：`0xxxxxxx`（完全等於 ASCII！）
- **2 bytes**（`U+0080`～`U+07FF`）：`110xxxxx 10xxxxxx`
- **3 bytes**（`U+0800`～`U+FFFF`）：`1110xxxx 10xxxxxx 10xxxxxx`
- **4 bytes**（`U+10000`～`U+10FFFF`）：`11110xxx 10xxxxxx 10xxxxxx 10xxxxxx`

實算 **`'中'`（`U+4E2D`）**：
- 二進位 16 bits：`0100 1110 0010 1101`（共 16 bits，落在 3-byte 區間）
- 按 `4 + 6 + 6` 拆開填入模板：
  - Byte 1：`1110` + `0100` = `11100100` = **`0xE4`**
  - Byte 2：`10` + `111000` = `10111000` = **`0xB8`**
  - Byte 3：`10` + `101101` = `10101101` = **`0xAD`**
- 結果：`0xE4 0xB8 0xAD`（**3 bytes**）。因為所有續位元組都以 `10xxxxxx` 開頭，就算資料流中間掉了一個 byte，解析器往後跳最多 3 bytes 就能重新對齊，**不會整份檔案一路錯位成亂碼**；而且 ASCII 搜尋可以直接比對 `0x00`～`0x7F`，永遠不會誤中中文字的內部 byte！

#### 2. UTF-16：BMP 之外必須使用 Surrogate Pair（代理對）

UTF-16 把每個 code unit 定為 16 bits（2 bytes），但 16 bits 最多只能編碼 65,536 個值，裝不下輔助平面。於是 Unicode 特地保留 `U+D800`～`U+DFFF` 這段區間當 **Surrogate Pair（代理對）**（注意：單獨的 surrogate 本身**不是合法字元**）：

1. 先把碼位減去 `0x10000`，得到 20 bits（拆成高 10 bits 和低 10 bits）。
2. High Surrogate = `0xD800 + high10`（範圍 `0xD800`～`0xDBFF`）
3. Low Surrogate = `0xDC00 + low10`（範圍 `0xDC00`～`0xDFFF`）

實算 **`'😀'`（`U+1F600`）**：
- `0x1F600 - 0x10000 = 0x0F600`
- 高 10 bits = `0x0F600 >> 10 = 0x003D` → `0xD800 + 0x003D` = **`0xD83D`**
- 低 10 bits = `0x0F600 & 0x03FF = 0x0200` → `0xDC00 + 0x0200` = **`0xDE00`**
- 結果：兩個 16-bit code units（**`0xD83D 0xDE00`，共 4 bytes**）。

> **C# / JS 經典大雷**：C#、JavaScript、Java 的 `string` 都是 **UTF-16**！所以 `"😀".Length === 2`、`"𠮷".Length === 2`。如果你用 `s.Substring(0, 1)` 截斷使用者暱稱或備註欄位，就會把代理對劈成一半，製造出 **孤立代理（lone surrogate）**，存進資料庫或序列化成 JSON 時立刻變成替換字元 `�`（U+FFFD）或壞掉的字元！

---

## 二、文字的「四層長度」與 Unicode 正規化（NFC vs NFD）

工程上問「這串字有幾個字？」，如果不先說清楚在哪一層，答案差到十倍以上：

~~~mermaid
flowchart LR
  B["第 1 層：Bytes（實際儲存）<br/>網路 / 磁碟 / Go len(s)"]
  U["第 2 層：Code Units（編碼最小單位）<br/>UTF-16 char / C# .Length / JS .length"]
  P["第 3 層：Code Points（Unicode 碼位）<br/>Go rune / C# Rune / U+XXXX"]
  G["第 4 層：Grapheme Cluster（人眼看到的字）<br/>UAX #29 / C# StringInfo / uniseg"]
  B --> U --> P --> G
~~~

### 真實字串四層長度實測表

| 字串 | 說明 | UTF-8 Bytes | UTF-16 Code Units | Code Points | Grapheme Clusters（肉眼字數） |
| --- | --- | --- | --- | --- | --- |
| `"A"` | 標準 ASCII | 1（`0x41`） | 1（`0x0041`） | 1（`U+0041`） | 1 |
| `"é"` | NFC 預組字 | 2（`0xC3 0xA9`） | 1（`0x00E9`） | 1（`U+00E9`） | 1 |
| `"é"` | NFD 組合字（`e` + 重音） | **3**（`0x65 0xCC 0x81`） | **2**（`0x0065 0x0301`） | **2**（`U+0065 U+0301`） | 1 |
| `"中"` | BMP 常用漢字 | 3（`0xE4 0xB8 0xAD`） | 1（`0x4E2D`） | 1（`U+4E2D`） | 1 |
| `"𠮷"` | 擴展 B 區漢字（真實姓名/店名常有） | **4**（`0xF0 0xA0 0xAE 0xB7`） | **2**（`0xD842 0xDFB7`） | 1（`U+20BB7`） | 1 |
| `"😀"` | 單一 Emoji | **4**（`0xF0 0x9F 0x98 0x80`） | **2**（`0xD83D 0xDE00`） | 1（`U+1F600`） | 1 |
| `"👍🏽"` | Emoji + 膚色修飾符 | 8 | 4 | 2（`U+1F44D U+1F3FD`） | 1 |
| `"🇲🇾"` | 馬來西亞國旗（兩個區域碼 M + Y） | 8 | 4 | 2（`U+1F1F2 U+1F1FE`） | 1 |
| `"👨‍👩‍👧‍👦"` | 家庭 Emoji（4 人 + 3 個 ZWJ `U+200D`） | **25** | **11** | **7** | **1** |

看看最後一行：一個看似只有 1 個字的家庭 Emoji，在 Go `len(s)` 是 **25**，在 C# `s.Length` 是 **11**，在 Go `utf8.RuneCountInString(s)` 是 **7**，但使用者按下一次 **Backspace** 要刪掉的是 **1 個 Grapheme Cluster**！

### 隱藏殺手：Unicode 正規化（NFC / NFD / NFKC / NFKD）

看這兩個在畫面上**完全長一樣**的字串：
- `Café`（NFC 預組，`é` 是單一 `U+00E9`）：UTF-8 **5 bytes**、4 code points
- `Café`（NFD 分解，`e` + 組合重音 `U+0301`）：UTF-8 **6 bytes**、5 code points

直接做字串比較：`"Café" === "Cafe\u0301"` 結果是 **`false`**！這在跨平台非常容易發生：
- **macOS** 的檔系統（APFS/HFS+ 歷史慣例）常把檔名存成類似 **NFD** 的分解形式；
- **Linux / Windows / 網頁表單** 通常送出 **NFC**；
- 結果就是你在 Mac 傳檔案到 Linux 伺服器、或做資料庫去重/檔名比對、計算 SHA-256 簽章、比對 OCR 結果時，明明肉眼完全一致卻「找不到資料」！

四種正規化形式怎麼選：
- **NFC**（Canonical Composition，先分解再合併成標準預組字）：**跨系統文字比對、資料庫儲存、檔名與雜湊前的預設首選**。
- **NFD**（Canonical Decomposition）：拆成基底字元 + 組合符號，適合需要「移除重音符號搜尋」的情境。
- **NFKC / NFKD**（Compatibility 相容正規化）：還會把語意近似的相容字元折疊，例如全形 `Ａ１２３` → 半形 `A123`、上標 `²` → `2`、`ﬁ` 連字 → `fi`。**非常適合做 ERP/搜尋關鍵字正規化與使用者輸入清理**（但不可亂用在需要保留原本格式的地方，如密碼或顯示原文）。

### 資料庫踩雷：MySQL 的歷史烏龍與 SQL 長度語意

- **MySQL 的 `utf8` 是假的 UTF-8（其實叫 `utf8mb3`）**：最多只支援 3 bytes，遇到 **Emoji（😀）** 或 **擴展 B 區漢字（𠮷）** 就會報錯 `Incorrect string value` 或靜默截斷！建表、連線字串一律強制指定 **`utf8mb4`**。
- **Collation（定序規則）**：決定字串怎麼排序、`=` 忽略大小寫/重音與否（如 `utf8mb4_0900_ai_ci` 中 `ai` = accent-insensitive 忽略重音，`ci` = case-insensitive 忽略大小寫）。
- **欄位 `N` 的定義各家不同**：PostgreSQL `varchar(N)` 與 MySQL `utf8mb4` 算的是 **Code Points**；但 SQL Server `nvarchar(N)` 算的是 **UTF-16 Code Units**（一個 Emoji 吃掉 2 格！）。設計跨資料庫 API 驗證時（例如電子發票客戶名稱上限 300），要清楚對齊的是哪一層！

---

## 三、字型渲染管線：文字怎麼從 Bytes 變成螢幕上的像素？

第 97 堂我們講過瀏覽器會做 Layout → Paint → Composite，但單獨把「畫文字」那一段放大，它遠遠不是「查一張字元圖片表貼到畫布上」那麼簡單。完整的文字渲染管線長這樣：

~~~mermaid
flowchart LR
  S["UTF-8 / UTF-16 Bytes"] --> D["1. 解碼<br/>Code Points"]
  D --> I["2. 分段 / BiDi / 字型回退<br/>Itemization + Font Fallback"]
  I --> H["3. 文字塑形（Text Shaping）<br/>HarfBuzz：Code Point → Glyph ID + 偏移"]
  H --> R["4. 光柵化（Rasterization）<br/>FreeType：Bezier 曲線 → Bitmap / SDF"]
  R --> A["5. 字形圖集快取（Glyph Atlas）<br/>GPU 合成上螢幕"]
~~~

每一步的核心職責：

1. **解碼（Decode）**：把 UTF-8/16 bytes 解成 Code Point 序列，無效序列轉成替換字元 `U+FFFD`（`�`）。
2. **分段、BiDi 與字型回退（Itemization / Font Fallback）**：
   - 把混排文字（如中文 + 英文 + 阿拉伯文 + Emoji）切段。
   - 執行 **Unicode BiDi（雙向演算法）**，處理 RTL（右到左）跟 LTR（左到右）混排。
   - **Font Fallback**：沒有任何單一字型檔裝得下全部 15 萬+ Unicode 字元。如果主字型找不到 `'中'` 或 `'😀'`，引擎必須沿著回退鏈找下一個字型（例如 Noto Sans → Noto Sans CJK → Noto Color Emoji）。**如果整條回退鏈都找不到，螢幕上就會畫出著名的「豆腐塊」`□□□`（`.notdef` glyph）！**
3. **文字塑形（Text Shaping — 代表引擎：HarfBuzz）**：
   - 區分兩個重要名詞：**Character**（邏輯字元）≠ **Glyph**（字型檔裡的圖形輪廓）。
   - HarfBuzz 負責查字型裡的 OpenType 表格（GSUB / GPOS），把 **Code Point 序列** 轉換成 **Glyph ID 列表＋精確位置偏移（advance / kerning / mark positioning）**。
   - 處理的事包含：拉丁文 **連字（Ligatures，如 `fi`、`=>`）**、字距調整（Kerning，如 `AV` 貼近一點）、重音與聲調精準定位（如馬來/法文 `é` 或泰文 `ผู้` 的上下母音聲調疊加）、阿拉伯文連寫（同一個字母在字首/字中/字尾長得完全不同）。
4. **光柵化（Rasterization — 代表引擎：FreeType / CoreText / DirectWrite）**：
   - 向量字型檔（TrueType/OpenType）存的是貝茲曲線輪廓；FreeType 根據目標字級（px）、DPI 與 Hinting 規則，將 Glyph 輪廓轉成灰階點陣圖、Subpixel（RGB 次像素）反鋸齒圖，或是 **SDF（Signed Distance Field，遊戲/WebGL/地圖放大不糊）**。
5. **快取與合成（Glyph Atlas / GPU Composite）**：
   - 算好的 Glyph 點陣圖會快取進 **Glyph Atlas**（一張大 GPU 紋理圖），下一幀重複出現同個字就直接貼圖，不必重跑 HarfBuzz 與 FreeType。

> **Docker / 雲端 PDF 服務經典踩雷**：
> 很多用 Puppeteer / Playwright / LibreOffice / SkiaSharp 在 **Alpine 或 Debian slim Docker 容器** 裡產生發票 PDF 或報表截圖的系統，本機（Mac/Windows）中文好好的，一部署上雲端就全部變成 **`□□□`**！原因很單純：**不是編碼壞了，而是容器裡沒有裝 CJK 字型**，Font Fallback 鏈走到盡頭只剩下 `.notdef` 豆腐塊。另外如果環境變數 `LANG` 沒設成 `C.UTF-8`（退回舊的 `C` / POSIX ASCII locale），許多 CLI/Python 腳本碰到中文檔名也會直接崩潰。

---

## 四、正規表示式引擎：Backtracking NFA vs Thompson NFA / RE2（防 ReDoS）

你可能聽過一個可怕的安全漏洞：**ReDoS（Regular Expression Denial of Service）**——攻擊者不需要任何流量洪水，只要送出一個 **30～40 個字元** 的惡意表單字串，就能讓你的 API 單核 CPU **卡死 100% 數秒到數十分鐘**，把整個執行緒池塞爆！

這背後的罪魁禍首，就是 **正規表示式引擎的實作方式**。以經典的「邪惡樣式（Evil Regex）」**`^(a+)+$`** 配上失敗輸入 **`"aaa...a!"`**（例如 30 個 `a` 加一個結尾 `!`）為例：

~~~mermaid
flowchart TB
  subgraph BT["Backtracking NFA（PCRE / JS / Python / .NET 預設）"]
    direction TB
    B1["嘗試分配外層 (a+) 與內層 a+"] --> B2["遇到 '!' 失敗 → 回溯退一格"]
    B2 --> B3["把同一段 'aaa...' 換種切法再試一次"]
    B3 --> B4["指數級路徑爆炸：O(2^n)<br/>n=30 → 最壞逾 10 億次組合！"]
  end
  subgraph RE["Thompson NFA / RE2（Go regexp / Rust regex / .NET NonBacktracking）"]
    direction TB
    R1["維護「當前所有可能狀態集合」State Set"] --> R2["每讀入 1 個字元，同步推進整個集合"]
    R2 --> R3["重複狀態自動去重（不重複走回頭路）"]
    R3 --> R4["嚴格線性時間保證：O(m × n)<br/>n=30 → 幾微秒結束，免疫 ReDoS！"]
  end
~~~

### 為什麼會指數爆炸？

對於長度 `n` 的 `"aaa...a"`，要把它切成好幾段連續的 `a+`，每個字元邊界都可以選擇「**在這裡切開**」或「**繼續併在同一組**」。長度 `n` 有 `n - 1` 個邊界，總共有 **`2^(n-1)`** 種切法！
- `n = 20`：約 50 萬次（幾毫秒，測試根本沒感覺）
- `n = 30`：**`2^29 ≈ 5.3 億` ～ `2^30 ≈ 10.7 億`** 次量級（單核直接卡好幾秒到十幾秒！）
- `n = 50`：**宇宙毀滅前都跑不完。**

### 兩大引擎能力與取捨對照

| 比較項目 | Backtracking NFA（回溯型） | Thompson NFA / RE2 / DFA（自動機型） |
| --- | --- | --- |
| 代表引擎 | PCRE、JS `RegExp`、Python `re`、Java `Pattern`、.NET 預設 `Regex` | **Go `regexp`（RE2）**、Google RE2、Rust `regex`、**.NET 7+ `RegexOptions.NonBacktracking`** |
| 最壞時間複雜度 | **`O(2^n)`**（可能遭受 ReDoS） | **`O(m × n)`**（`m` = pattern 長度、`n` = 輸入長度，保證線性） |
| 反向引用（如 `\1`） | 支援 | **不支援**（已超出正規語言 Chomsky Type-3 能力） |
| 任意環視（Lookahead/Lookbehind） | 支援 | 通常不支援 |
| 適合場景 | 受信任的內部腳本、離線文字處理 | **任何面對外部使用者輸入的 API、WAF、日誌分析、ERP/表單驗證** |

> **補充一個常見迷思**：很多人以為「`Regex` 編譯過（`RegexOptions.Compiled`）就不會 ReDoS」——**錯！** 編譯只是把每個回溯步驟變快幾倍，指數曲線 `2^n` 還是會垂直衝天，一樣幾秒卡死。真正的解法只有三條：
> 1. **改用線性引擎**（Go `regexp`、.NET `RegexOptions.NonBacktracking`）。
> 2. **消除巢狀量詞與重疊分支**（如 `(a+)+` 改成 `a+`、`(a|ab)+` 避免前綴重疊）。
> 3. **加上超時保底**（.NET `matchTimeout`）與輸入長度上限（如先檢查 `s.Length <= 256`）。

---

## 五、C# / Go / Docker / 實務工程對照

### 1. C# (.NET 8+) vs Go 實務寫法

```csharp
using System.Globalization;
using System.Text;
using System.Text.RegularExpressions;

string s = "👨‍👩‍👧‍👦";
Console.WriteLine(s.Length); // 11 (UTF-16 code units!)
Console.WriteLine(s.EnumerateRunes().Count()); // 7 (Unicode code points)
Console.WriteLine(new StringInfo(s).LengthInTextElements); // 1 (Grapheme cluster)

// 跨平台比對前先 NFC 正規化
string a = "Café";
string b = "Cafe\u0301";
bool same = a.Normalize(NormalizationForm.FormC) == b.Normalize(NormalizationForm.FormC); // true

// 面對外部輸入：使用 NonBacktracking（免疫 ReDoS）並加 timeout 雙保險
var safeRegex = new Regex(
    @"^[A-Z0-9]{10,14}$",
    RegexOptions.NonBacktracking,
    TimeSpan.FromMilliseconds(100));
```

```go
package main

import (
    "fmt"
    "regexp"
    "unicode/utf8"
    "golang.org/x/text/unicode/norm"
)

func main() {
    s := "👨‍👩‍👧‍👦"
    fmt.Println(len(s))                    // 25 (UTF-8 bytes!)
    fmt.Println(utf8.RuneCountInString(s)) // 7  (Unicode code points)
    // 若要算人眼字數（1），使用第三方庫如 rivo/uniseg：uniseg.GraphemeClusterCount(s)

    a, b := "Café", "Cafe\u0301"
    fmt.Println(a == b)                                  // false
    fmt.Println(norm.NFC.String(a) == norm.NFC.String(b)) // true

    // Go 標準庫 regexp 底層就是 RE2，天生 O(m*n) 免疫 ReDoS
    re := regexp.MustCompile("^[A-Z0-9]{10,14}$")
    fmt.Println(re.MatchString("IG1234567890"))
}
```

### 2. Docker 最小化映像檔：防豆腐塊與防亂碼範本

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine

# 1. 安裝 CJK 與 Emoji 字型（PDF 產生 / Canvas / Playwright 截圖必裝）
RUN apk add --no-cache fontconfig font-noto-cjk font-noto-emoji && fc-cache -fv

# 2. 確保 UTF-8 locale（避免 CLI/子行程退回 POSIX/ASCII 模式）
ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8
```

### 3. 馬來西亞多語系 ERP / AI OCR / 電子發票實戰觀察

你在馬來西亞處理商業系統（中文姓名含罕見字如 `𠮷`、馬來文/法文重音字如 `Café`、英文地址、甚至 OCR / Gemini 抽出來的文件文字）時，這堂課直接對應四條保命守則：
1. **入庫前先做 Unicode 正規化**：比對統編/稅號、店名去重、檔名索引前，用 **NFC**（搜尋關鍵字可另存一份 **NFKC** 小寫欄位把全形轉半形）。
2. **DB 一律 `utf8mb4`**：永遠別碰 MySQL 舊的 `utf8`，否則一碰到 Emoji 或客戶姓氏擴展字就當場炸裂。
3. **截斷顯示或檢查長度時，分清楚規格層級**：API / DB 欄位限制可能寫「100 chars」，但實作上要避免把 UTF-16 Surrogate Pair 或 Grapheme Cluster 切一半（否則 JSON / 畫面直接壞掉）。
4. **驗證外部欄位格式禁用回溯型巢狀 Regex**：例如驗證發票號碼、Email、地址欄位時，Go 直接用 `regexp`（RE2），C# .NET 7+ 優先開 `RegexOptions.NonBacktracking` 並搭配 `Length` 上限，能用 `Contains` / 專用 parser 就不要硬寫複雜 Regex。

---

## 六、本堂重點總結

1. **Unicode ≠ UTF-8**：Unicode 定義 Code Point 編號；UTF-8（1–4 bytes、自同步、相容 ASCII）與 UTF-16（2/4 bytes、Surrogate Pair）才是位元組編碼。
2. **牢記「四層長度」**：`Byte` → `Code Unit`（C#/JS `.Length`）→ `Code Point`（Go `rune`）→ `Grapheme Cluster`（人眼字數）。
3. **比對前先 NFC**：視覺相同的字可能位元組完全不同（如 macOS NFD vs Linux NFC）；MySQL 務必使用 `utf8mb4`。
4. **字型渲染 = 解碼 → 分段/BiDi/Fallback → HarfBuzz 塑形 → FreeType 光柵化 → GPU 圖集**；Docker 變 `□□□` 通常是缺字型，不是編碼壞掉。
5. **防 ReDoS**：Backtracking NFA 遇巢狀量詞最壞 `O(2^n)`；對外輸入務必改用線性引擎（Go RE2 / .NET `RegexOptions.NonBacktracking`），並避免邪惡樣式、加上長度上限與逾時。

---

## 七、小測驗（共 3 題，答案將於第 104 堂開頭公布）

1. **編碼拆解與「四層長度」實戰**：
   - (a) 請分別寫出 **`"中"`（`U+4E2D`）**、**`"𠮷"`（`U+20BB7`，擴展 B 區漢字）** 與 **`"🇲🇾"`（馬來西亞國旗，由 `U+1F1F2` + `U+1F1FE` 組成）** 這三個字串的：
     - UTF-8 Bytes 數
     - UTF-16 Code Units 數（即 C# `s.Length`）
     - Unicode Code Points 數（即 Go `utf8.RuneCountInString(s)`）
     - Grapheme Cluster 數（人眼看到的字數）
   - (b) 如果在 C# 對 `"𠮷田商店"` 執行 `.Substring(0, 1)` 當縮寫，會發生什麼問題？另外如果把這家店名寫進 MySQL 的舊 `utf8`（`utf8mb3`）欄位，又會發生什麼事？

2. **正規化與 Docker 字型渲染除錯**：
   - (a) 使用者在 macOS 上傳名為 `Café.pdf` 的檔案（系統送出 NFD：`Cafe\u0301.pdf`），而你的 Linux API 去查詢資料庫裡存的 NFC 字串 `"Café.pdf"`，結果查無此檔。請說明為什麼會發生，並指出儲存／比對前應該統一正規化成哪種形式（NFC / NFD / NFKC？）以及各自適用時機。
   - (b) 你把一個 HTML 轉 PDF 的服務打包進 Alpine Docker 容器部署到雲端，英文和數字都正常，但中文全部變成 **`□□□`**。請說明這屬於渲染管線哪個環節的問題（並簡述 HarfBuzz 與 FreeType 各自負責什麼），以及 Dockerfile 該補上什麼？

3. **ReDoS 原理與 C# / Go 安全防禦**：
   - (a) 為什麼正規表示式 `^(a+)+$` 在匹配 `"a".repeat(30) + "!"` 時，在 JS / Python / .NET 預設 `Regex` 上會卡死，但在 Go 的標準庫 `regexp` 上卻幾乎瞬間回傳 `false`？請從兩種引擎底層機制與時間複雜度說明。
   - (b) 你正在開發一個接收外部 ERP 客戶資料的 API，需要驗證一個欄位是否符合特定文字格式。請分別說明在 **C#（.NET 8）** 與 **Go** 中，你會採取哪幾層防線避免 ReDoS？

<details><summary>參考答案</summary>

1. **編碼拆解與「四層長度」實戰**：
   - **(a)**
     | 字串 | UTF-8 Bytes | UTF-16 Code Units (C# `.Length`) | Code Points (Go `rune`) | Grapheme Clusters |
     | --- | --- | --- | --- | --- |
     | `"中"` | **3**（`0xE4 0xB8 0xAD`） | **1**（`0x4E2D`） | **1** | **1** |
     | `"𠮷"` | **4**（`0xF0 0xA0 0xAE 0xB7`） | **2**（代理對 `0xD842 0xDFB7`） | **1** | **1** |
     | `"🇲🇾"` | **8** | **4**（兩組代理對） | **2**（`U+1F1F2 U+1F1FE`） | **1** |
   - **(b)** C# 字串內部是 UTF-16，`"𠮷"` 佔 2 個 code units（Surrogate Pair），`.Substring(0, 1)` 只取到 High Surrogate `0xD842`，會把字劈成一半，產生無效的 **孤立代理（lone surrogate）**，顯示成 `�`（U+FFFD）或破壞 JSON。寫進 MySQL 舊 `utf8`（`utf8mb3`）欄位時，因 `utf8mb3` 最多只容納 3 bytes 而 `"𠮷"` 需要 **4 bytes**，會拋出 `Incorrect string value` 錯誤或截斷失敗，必須改用 **`utf8mb4`**。

2. **正規化與 Docker 字型渲染除錯**：
   - **(a)** `Café` 的 NFC（`U+00E9`，5 UTF-8 bytes / 4 code points）與 NFD（`U+0065 U+0301`，6 UTF-8 bytes / 5 code points）雖然視覺上相同，但底層 bytes 與 code points 序列不同，導致精確相等比對（`=`）或雜湊值完全對不上。**儲存、檔名與精確比對前應統一正規化為 NFC**（最通用的標準預組形式）；若是「搜尋關鍵字正規化」（想讓全形英數 `Ａ１` 等同半形 `A1`）才用 **NFKC**，需要「剝離重音符號」的模糊搜尋則用 **NFD**。
   - **(b)** 變成豆腐塊 `□□□` 代表 **Font Fallback（字型回退）找不到包含該中文 Code Point 的字型檔**，最後退回到 `.notdef` glyph——這不是編碼壞掉。管線中 **HarfBuzz** 負責 **Text Shaping（塑形）**：將 Code Point 序列轉成 Glyph ID 與精確位置偏移（處理連字、重音定位、RTL/複雜腳本）；**FreeType** 負責 **Rasterization（光柵化）**：將向量字型輪廓轉成像素點陣或 SDF。**解法**：在 Dockerfile 安裝中文字型（如 Alpine 的 `fontconfig font-noto-cjk`，視需求加 `font-noto-emoji`）並執行 `fc-cache -fv`，同時建議設定 `ENV LANG=C.UTF-8 LC_ALL=C.UTF-8`。

3. **ReDoS 原理與 C# / Go 安全防禦**：
   - **(a)** 預設的 JS / Python / .NET 採用 **Backtracking NFA（回溯型引擎）**。面對巢狀量詞 `(a+)+` 與結尾不匹配的 `!`，每個字元邊界都可選擇切開或合併，失敗時引擎會不斷回溯重試所有組合，產生指數級時間複雜度 **`O(2^n)`**（`n = 30` 時約數億～十億量級，單核卡死）。而 Go 標準庫 `regexp` 採用 **RE2（Thompson NFA / 有限自動機）**，同時追蹤「當前所有可能狀態集合」，每讀一個字元就批次推進一次並對重複狀態去重，嚴格保證線性時間 **`O(m × n)`**，因此瞬間結束。
   - **(b)**
     - **共通防線**：先限制輸入長度上限（如 `Length <= 256`）；簡化 Regex 避免巢狀量詞與重疊分支；簡單規則直接用 `StartsWith` / `Contains` / 專用 parser 取代 Regex。
     - **C#（.NET 8）**：建立 `Regex` 時加上 **`RegexOptions.NonBacktracking`**（改用保證線性時間的自動機實作），並搭配明確的 **`matchTimeout`**（如 100ms）作為雙保險。
     - **Go**：直接使用標準庫 **`regexp`**（底層 RE2 天生線性時間、免疫 ReDoS），同時仍建議設定請求層與欄位長度上限避免無意義記憶體消耗。

</details>
