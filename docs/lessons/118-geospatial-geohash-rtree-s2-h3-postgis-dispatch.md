# 第 118 堂：地理空間與位置系統（GeoHash、R-Tree、S2/H3、PostGIS 與派單匹配）

> **整體架構定位**：這是進階第十組（115～120）的第四堂，主要落在**資料庫**（多維索引，延伸第 24 堂 B+Tree），也會碰到**平行運算與分散式**（用空間格子分片，延伸第 35 堂分片和第 62 堂一致性雜湊）。你的 LINE OA 市民服務平台讓市民回報案件，案件會帶座標，「派給最近的志工或承辦單位」正是這堂的主題。

## 一、為什麼「找附近」很難：B+Tree 只懂一維

最直覺的寫法：

```sql
SELECT * FROM drivers
WHERE lat BETWEEN 3.14 AND 3.17
  AND lng BETWEEN 101.69 AND 101.72;
```

就算 `lat` 和 `lng` 各有一個 B+Tree 索引，資料庫也只能用其中一個：先用 `lat` 找出「整條緯度帶」上的所有點（從馬來西亞一路橫跨到南美洲），再一筆筆檢查 `lng`。複合索引 `(lat, lng)` 也一樣，因為 B+Tree 是**排序**結構，只能在第一欄上做範圍掃描。

根本問題：**B+Tree 把資料排成一條線，但地圖是平面。** 解法分成兩派：

1. **把二維壓成一維**，再用普通的 B+Tree 或排序集合：GeoHash、S2、H3 都屬於這派（空間填充曲線、格子編號）。
2. **直接做二維樹**：R-Tree（PostGIS 的 GiST 索引）、KD-Tree、Quadtree。

## 二、先把座標和距離弄對

- **WGS84（EPSG:4326）**：GPS 用的經緯度，單位是「度」。注意順序：GeoJSON 和 PostGIS 是 **(經度, 緯度)**，Google Maps API 多半是 (緯度, 經度)。搞反順序是最常見的 bug，點會跑到海裡。
- **Web Mercator（EPSG:3857）**：網頁地圖瓦片用的投影，單位是公尺，但**高緯度會嚴重放大**（格陵蘭看起來跟非洲一樣大），不能直接拿來量距離。
- **1 度有多長**：緯度 1 度約 111 km；經度 1 度約 111 km × cos(緯度)。在吉隆坡（北緯 3 度）幾乎一樣長，在台北（北緯 25 度）只剩約 101 km，在北歐就更短。所以「經緯度各加減 0.01 度」畫出來不是正方形。

**Haversine 公式**算球面上兩點的大圓距離（地球半徑取 6371 km）：

```go
func Haversine(lat1, lng1, lat2, lng2 float64) float64 {
    const R = 6371.0 // km
    rad := math.Pi / 180
    dLat := (lat2 - lat1) * rad
    dLng := (lng2 - lng1) * rad
    a := math.Sin(dLat/2)*math.Sin(dLat/2) +
        math.Cos(lat1*rad)*math.Cos(lat2*rad)*math.Sin(dLng/2)*math.Sin(dLng/2)
    return 2 * R * math.Asin(math.Sqrt(a))
}
// KLCC (3.1579, 101.7116) 到 KL Sentral (3.1390, 101.6869) ≈ 3.46 km
```

但這是**直線距離**。派單真正在乎的是**路網上的 ETA**（單行道、河流、塞車），直線距離只適合當第一輪粗篩。

## 三、GeoHash：把經緯度交錯成一個字串

做法是**二分法加位元交錯**：

1. 經度範圍 [−180, 180] 切一半，點在右半就記 1，左半記 0。
2. 緯度範圍 [−90, 90] 切一半，同樣記 0 或 1。
3. 經度、緯度輪流切下去，得到一串位元：經、緯、經、緯……
4. 每 5 個位元轉成一個 Base32 字元（字母表 `0123456789bcdefghjkmnpqrstuvwxyz`，拿掉了容易看錯的 a、i、l、o）。

例子：

| 地點 | 座標 | GeoHash（7 碼） |
|---|---|---|
| KLCC 雙子塔 | 3.1579, 101.7116 | `w283fwb` |
| KL Sentral | 3.1390, 101.6869 | `w283cgq` |
| 台北 101 | 25.0340, 121.5645 | `wsqqqm2` |

兩個吉隆坡地點共享前綴 `w283`，台北 101 只和它們共享 `w`。**前綴越長，格子越小**：

| 長度 | 格子大小（赤道附近，約） |
|---|---|
| 5 | 4.9 km × 4.9 km |
| 6 | 1.2 km × 0.61 km |
| 7 | 153 m × 153 m |
| 8 | 38 m × 19 m |

這背後是一條 **Z 字形的空間填充曲線**（Z-order curve）：把平面上的格子用 Z 字一路串起來，排成一條線。於是「找附近」就變成「找相同前綴」，也就是 B+Tree 上的範圍掃描：`WHERE geohash LIKE 'w283f%'`。

### GeoHash 的兩個坑

1. **邊界問題**：兩個點可能只隔 5 公尺，卻剛好落在格子邊界兩側，前綴完全不同。Z 曲線在大格子交界處會「跳很遠」。**解法：永遠查自己的格子加上周圍 8 個鄰居格子**，再用 Haversine 精確過濾。
2. **格子不是正方形，也不等面積**：越往高緯度，格子在東西方向越窄。

### 你會在哪裡碰到 GeoHash

- **Redis GEO**：`GEOADD` 把經緯度編成 52 位元的 GeoHash 整數，當作 Sorted Set 的分數存起來（第 73 堂）；`GEOSEARCH ... BYRADIUS 2 km` 內部就是算出需要的分數區間，再做精確過濾。
- **Firestore**：你的 LINE 平台用 Firestore，它**沒有原生的地理查詢**。官方建議的做法正是存一個 `geohash` 欄位，查詢時算出涵蓋圓形範圍的幾個 GeoHash 區間，各下一次 `orderBy('geohash').startAt(a).endAt(b)`，合併結果後再用距離過濾掉角落的偽陽性（Firebase 的 `geofire-common` 函式庫就是做這件事）。

## 四、S2：Google 的球面格子

GeoHash 是在**平面**的經緯度矩形上切，S2 則直接處理**球面**：

1. 把地球投影到一個外切**立方體的 6 個面**上。
2. 每個面用**四分樹**一路切下去，共 31 個層級（level 0～30），level 30 的格子大約 1 平方公分。
3. 每個面內用 **Hilbert 曲線**排序格子，並把「哪個面 + 曲線上的位置 + 層級」編成一個 **64 位元整數 Cell ID**。

Hilbert 曲線比 Z 曲線好在**不會跳**：曲線上相鄰的兩個格子，在地圖上也一定相鄰，所以範圍掃描的局部性更好。

S2 另一個強項是 **Region Coverer**：給一個任意形狀（圓、多邊形），它回傳「用最多 N 個、不同大小的格子蓋住這個形狀」。查詢就變成「Cell ID 落在這幾個區間內」。Google Maps、BigQuery GIS、MongoDB 的 `2dsphere` 索引都用到 S2。

## 五、H3：Uber 的六角形格子

Uber 需要回答「這一區現在有幾個司機、幾個乘客」來算動態加價，於是做了 H3：

- 以**正二十面體**為基礎，把球面切成**六角形**（每個解析度固定有 12 個五角形，盡量放在海上）。
- 16 種解析度（0～15）。res 0 有 122 個格子；每往下一層，每個格子大約分成 7 個子格子。res 8 的平均面積約 0.74 km²，res 9 約 0.1 km²，很適合當城市裡的「街區」。
- 為什麼要六角形？**六角形的 6 個鄰居到中心的距離都相同**；正方形有 4 個邊鄰居和 4 個角鄰居，距離不同。做「往外擴一圈」的搜尋（`gridDisk(cell, k)`，舊名 k-ring）和平滑化熱度圖時，六角形更自然。
- 代價：六角形無法完美地「7 個小的拼成 1 個大的」，父子關係是近似的，所以 H3 不適合做精確的區域包含查詢，比較適合**聚合統計和鄰近搜尋**。

```mermaid
flowchart LR
  subgraph 一維化
    G["GeoHash<br/>平面 + Z 曲線<br/>字串前綴"]
    S["S2<br/>立方體 + Hilbert<br/>64 位元 ID"]
    H["H3<br/>二十面體 + 六角形<br/>64 位元 ID"]
  end
  subgraph 二維樹
    R["R-Tree<br/>PostGIS GiST"]
  end
  G --> U1["Redis GEO / Firestore"]
  S --> U2["BigQuery GIS / MongoDB"]
  H --> U3["加價熱度圖 / 派單分區"]
  R --> U4["任意多邊形、精確幾何"]
```

## 六、R-Tree：直接處理形狀的索引

格子法適合「點」。但如果資料是**多邊形**（行政區、外送範圍、淹水區），就需要 R-Tree：

- 每個物件用**最小外接矩形（MBR）**包起來。
- 樹的內部節點也是矩形，**包住所有子節點的矩形**；結構上很像 B+Tree（平衡、每個節點是一個磁碟頁、高扇出），只是把「key 的區間」換成「二維矩形」。
- 查詢「哪些物件和這個框相交」時，從根往下走，只進入和查詢框有交集的子節點。
- 和 B+Tree 不同的是，**兄弟節點的矩形可以重疊**，所以查詢可能要走多條路徑；插入時的分裂策略（例如 R*-Tree）就是在想辦法減少重疊。

查詢分兩階段：**索引用矩形粗篩（filter），再用真正的幾何精確判斷（refine）**。這和 GeoHash 的「格子 + 距離過濾」是同一種思路，也就是「便宜的近似先擋掉大部分，貴的精確計算只做少數」。

## 七、PostGIS：PostgreSQL 上的空間資料庫

你的 ERP 用 PostgreSQL，加一個擴充套件就能做空間查詢：

```sql
CREATE EXTENSION postgis;

CREATE TABLE volunteers (
  id        bigserial PRIMARY KEY,
  name      text,
  location  geography(Point, 4326),   -- 經緯度，距離單位是公尺
  available boolean
);
CREATE INDEX ON volunteers USING gist (location);  -- GiST = R-Tree

-- 1) 範圍查詢：案件地點 2 公里內、有空的志工
SELECT id, name
FROM volunteers
WHERE available
  AND ST_DWithin(location, ST_MakePoint(101.7116, 3.1579)::geography, 2000);

-- 2) KNN：最近的 5 位志工（用 <-> 運算子，索引直接依距離排序）
SELECT id, name,
       ST_Distance(location, ST_MakePoint(101.7116, 3.1579)::geography) AS meters
FROM volunteers
WHERE available
ORDER BY location <-> ST_MakePoint(101.7116, 3.1579)::geography
LIMIT 5;
```

幾個要點：

- **geometry vs geography**：`geometry` 是平面座標，算得快，但用 4326 時距離單位是「度」，沒有實際意義；`geography` 在橢球面上算，單位是公尺，比較準但比較慢。城市尺度可以把資料投影到當地的公尺座標系，再用 `geometry`。
- **`ST_DWithin` 會用索引，`WHERE ST_Distance(...) < 2000` 不會**：後者必須對每一列算距離，就是全表掃描（第 32 堂：寫法要讓優化器看得懂）。這是最常見的 PostGIS 效能坑，用 `EXPLAIN` 檢查有沒有走 Index Scan。
- `ORDER BY ... <-> ... LIMIT k` 讓 GiST 索引**按距離由近到遠吐出資料**，拿到 k 筆就停，不用先撈全部再排序。
- 在 C# 可以用 **Npgsql + NetTopologySuite**，讓 EF Core 直接對應 `Point` 型別；Go 可以用 `pgx` 搭配 `ST_AsBinary`／WKB 解析，或直接在 SQL 裡算好距離。

## 八、派單匹配：把以上全部串起來

以叫車為例（外送、志工派案都是同一個形狀）：

```mermaid
sequenceDiagram
  participant D as 司機 App
  participant LOC as 位置服務（記憶體索引）
  participant M as 匹配服務
  participant ETA as 路網 ETA 服務
  participant P as 乘客
  D->>LOC: 每 4 秒回報位置 (lat, lng)
  LOC->>LOC: 換算 H3 cell，更新 cell → 司機集合
  P->>M: 叫車 (上車點)
  M->>LOC: gridDisk(上車點 cell, k=1,2…) 找候選司機
  LOC-->>M: 候選 30 人
  M->>ETA: 批次算這 30 人到上車點的 ETA
  ETA-->>M: ETA 排序
  M->>D: 派單給最佳司機（逾時就換下一位）
```

設計重點：

1. **位置更新是寫入洪水**：10 萬個司機每 4 秒回報一次，就是每秒 2.5 萬次寫入，而且舊位置幾秒後就沒用了。不要寫進交易式資料庫，而是放在**記憶體索引**（Redis GEO，或自己寫的 `map[H3Cell]set[DriverID]`），另外把軌跡丟進 Kafka（第 59 堂）供分析與計費。
2. **用格子分片**：以 H3 cell（或 S2 cell）當分片鍵，同一區的司機和乘客落在同一台機器，查詢不必跨節點（第 35、62 堂）。但要處理**熱點**（演唱會散場、機場），以及**跨分片邊界**的查詢（要問鄰近格子所屬的節點）。
3. **由內往外擴圈**：先查 k=1，候選不夠再查 k=2、k=3，避免一開始就掃很大的範圍。
4. **直線粗篩，ETA 精排**：最近的司機可能在河的對岸，要繞 15 分鐘。
5. **貪婪 vs 批次匹配**：每來一張單就派最近的司機（貪婪）很簡單，但可能把 A 乘客唯一的司機搶走，而 B 乘客明明還有別的選擇。進階做法是每 2～5 秒收集一批訂單和司機，做**二分圖最小成本匹配**（例如匈牙利演算法），讓整體 ETA 總和最小。代價是每張單多等幾秒。
6. **一致性與冪等**：同一個司機不能同時被派兩單。派單時用條件更新或分散式鎖（第 44 堂）把司機狀態從 `available` 改成 `offered`，逾時再改回來，和第 116 堂支付的狀態機是同一套思路。

### 套到你的 LINE OA 平台

市民在 LIFF 回報案件時附上位置。後端可以這樣做：

- **案件分派到轄區**：轄區是多邊形，用 PostGIS `ST_Contains(district.geom, case.point)`，或在 Go 裡預先把每個轄區轉成一組 H3 cell 放進記憶體 map，查詢就是 O(1)。
- **找附近志工**：資料在 Firestore 就用 GeoHash 欄位加上鄰居格子查詢；量大或需要 KNN 就同步一份到 PostGIS（Cloud SQL）。
- **熱度統計**：每月把案件依 H3 res 8 聚合，就能畫出「哪一區最常回報路燈故障」，直接放進你的月度報表。

## 九、重點整理

- B+Tree 只能做一維範圍，地理查詢要嘛**一維化**（GeoHash、S2、H3），要嘛用**二維樹**（R-Tree / GiST）。
- GeoHash 交錯經緯度位元，**前綴相同就代表鄰近**，但反過來不成立：一定要查**鄰居格子**再精確過濾。
- S2 用立方體投影和 Hilbert 曲線，局部性好，適合任意形狀的覆蓋；H3 用六角形，鄰居距離一致，適合聚合統計與擴圈搜尋。
- PostGIS 要用 **`ST_DWithin`** 和 **`<->`** 才會走 GiST 索引；分清楚 `geometry`（平面）和 `geography`（球面、公尺）。
- 派單系統 = **記憶體位置索引 + 格子分片 + 擴圈找候選 + ETA 精排 + 狀態機防重複派單**。

## 十、小測驗（答案將於下一堂開頭公布）

1. **找 bug**：同事用 Firestore 存志工位置，寫了「附近志工」查詢：算出案件地點的 6 碼 GeoHash `w283fw`，查 `geohash >= 'w283fw' AND geohash < 'w283fx'`，把結果顯示給承辦人。上線後有人回報：「隔壁巷子明明就有志工，卻沒有被列出來」，而且有時列出來的志工其實在 1 公里外。說明兩個現象的原因，並提出修正方法。

2. **效能判斷**：下面兩個 PostGIS 查詢都想找「2 公里內的店家」，`shops.location` 是 `geography` 並且已經建了 GiST 索引。哪一個快？為什麼？如果要改成「最近的 10 家」，你會怎麼寫？
   ```sql
   -- A
   SELECT * FROM shops WHERE ST_Distance(location, $1) < 2000;
   -- B
   SELECT * FROM shops WHERE ST_DWithin(location, $1, 2000);
   ```

3. **設計**：你要為吉隆坡做一個外送派單系統，尖峰有 2 萬名騎士，每 5 秒回報一次位置。(a) 每秒有多少筆位置寫入？為什麼不直接 `UPDATE riders SET location = ...` 寫進 PostgreSQL？(b) 你會用 GeoHash、S2 還是 H3 當分片和搜尋的格子？選哪個解析度？(c) 雙十一晚上 Bukit Bintang 一帶的訂單暴增，負責那個格子的節點被打爆，你會怎麼處理？


<details><summary>參考答案</summary>

1. **漏掉隔壁巷子的志工**：前綴範圍查詢只涵蓋**一個格子**。案件如果落在格子邊緣，隔壁巷子的志工可能在相鄰格子（例如 `w283fx`、`w283fq`），前綴不同，所以查不到。「前綴相同代表鄰近」成立，反過來「鄰近代表前綴相同」不成立。
   **列出 1 公里外的志工**：6 碼 GeoHash 的格子大約 1.2 km × 0.6 km，而且案件不一定在格子中央；同一格的另一個角落可能就在 1 公里外。格子只是粗篩，不是距離。
   **修正**：選一個格子邊長 ≥ 搜尋半徑的精度，查**中央格 + 8 個鄰居格**共 9 個前綴範圍（geofire-common 的 `geohashQueryBounds` 會幫你算），把結果合併去重，再用 Haversine 算**精確距離**，過濾掉超過半徑的、依距離排序後才顯示。

2. **B 比較快**。`ST_DWithin` 會被展開成「邊界框重疊（`&&`）+ 精確距離檢查」，邊界框那一步可以走 GiST 索引，只撈附近少量候選；A 的 `ST_Distance(...) < 2000` 要對每一列算距離，優化器沒辦法用索引，就是全表掃描。用 `EXPLAIN` 可以看到 A 是 Seq Scan、B 是 Index Scan。
   最近 10 家：
   ```sql
   SELECT id, name, ST_Distance(location, $1) AS meters
   FROM shops
   ORDER BY location <-> $1
   LIMIT 10;
   ```
   `<->` 讓 GiST 依距離由近到遠吐資料，拿到 10 筆就停。如果還要限制「最遠不超過 5 公里」，就再加一個 `WHERE ST_DWithin(location, $1, 5000)`。

3. **(a)** 20,000 ÷ 5 = **每秒 4,000 筆**。直接 `UPDATE` 進 PostgreSQL：每次 UPDATE 都產生一個新的 tuple 版本（第 31 堂 MVCC），留下大量 dead tuple 要靠 VACUUM 清；每筆都要寫 WAL（第 26 堂）、更新 GiST 索引，而且位置欄位有索引，所以用不到 HOT update。可是這些資料幾秒後就沒用了，付出交易式資料庫的成本很不划算。改放**記憶體索引**（Redis GEO，或服務內的 `map[H3Cell]set[RiderID]`），軌跡另外丟進 Kafka 給分析和計費，必要時定期快照。
   **(b)** 推薦 **H3**：六角形鄰居距離一致，`gridDisk` 擴圈搜尋很自然，也方便做熱區統計。搜尋從 **res 8**（約 0.74 km²，城市裡大約一個街區）開始擴圈；分片用比較粗的解析度（例如 res 5～6，一片涵蓋一個行政區），用 res 8 的父格子決定落在哪個分片。選 S2 也可以，理由講得通就對了。
   **(c)** 熱點處理（任選幾種）：把那個格子**拆成更細的解析度**，分到多個節點（動態重新分片）；位置索引多開唯讀副本分擔查詢；改成**批次匹配**，拉長收單視窗，降低每張單的計算量；限制擴圈的最大 k，避免每張單都掃很大範圍；用動態加價或預估等候時間**分流需求**；前面加排隊和限流，保護節點不被打爆。
</details>
