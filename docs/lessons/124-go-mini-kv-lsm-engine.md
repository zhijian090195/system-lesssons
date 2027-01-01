# 第 124 堂：用 Go 寫一個迷你 KV 儲存引擎（WAL + memtable + SSTable + compaction）

> **整體架構定位**：這是進階第十一組「動手實作組」（121～126）的第四堂，屬於**資料庫**層的最底部：儲存引擎。第 23 堂講頁與 heap file，第 25 堂講 LSM-Tree，第 26 堂講 WAL 與 crash recovery，第 122 堂講 fsync 和原子 rename。這堂把它們串成一個能跑的 Go 程式：大約 400 行，就能做出 RocksDB、Pebble、BadgerDB 的骨架。

---

## 零、先公布第 123 堂小測驗答案

1. **忘了加 `IFF_NO_PI`**：沒有這個旗標時，核心會在每個封包前面多塞 4 bytes 的 packet information（2 bytes flags，加上 2 bytes 協定種類，IPv4 是 `0x0800`）。所以 `buf[0]` 其實是 flags 的第一個 byte，通常是 0，`buf[0]>>4` 算出的「版本」就是 0。程式以為這不是 IPv4 就丟掉了。修法：建立時加 `IFF_NO_PI`，或者讀的時候跳過前 4 bytes、寫的時候自己補上。
2. **序號**：對方 SYN 的 seq=5000。你回 SYN+ACK：**seq=1000, ack=5001**。對方送 5 bytes 資料（seq=5001）。你回 ACK+回聲：**seq=1001, ack=5006**。對方送 FIN（seq=5006）。你回 FIN+ACK：**seq=1006, ack=5007**。FIN 佔一個序號，你回聲的 5 bytes 也讓自己的 seq 前進到 1006。最後對方回 ACK：ack=1007。
3. **Tailscale userspace networking**：(a) 沒有 TUN 就沒有虛擬網卡能攔截流量，所以改成讓應用程式**主動把流量交給它**：tailscaled 開一個 SOCKS5 或 HTTP proxy，應用程式設定 `ALL_PROXY` 連過去。tailscaled 在自己的行程裡用 gVisor netstack 組 TCP/IP 封包，經過 WireGuard 加密後，透過**一般的 UDP socket** 送出，這一步不需要 `NET_ADMIN`。(b) **效能**：多一跳 proxy，多幾次使用者態複製，Go 版 TCP 也沒有核心 stack 的 offload，CPU 用量較高。**透明度**：程式必須支援 proxy；ping 和部分 UDP 用不了；路由表和 tcpdump 都看不到 tailnet；本機服務看到的來源位址是 localhost。

---

## 一、我們要做什麼

API 只有三個：

```go
db.Put(key, val []byte) error
db.Get(key []byte) ([]byte, bool)
db.Delete(key []byte) error   // 其實是寫一個 tombstone（墓碑）
```

LSM 的核心思想只有一句：**寫入永遠是追加，排序在記憶體裡做，合併在背景做**。這樣就不必像 B+Tree（第 24 堂）那樣原地改頁。

```mermaid
flowchart LR
  P[Put/Delete] --> W[(WAL 追加 + fsync)]
  W --> M[memtable<br/>記憶體中、可寫]
  M -- 滿 4MB --> I[immutable memtable<br/>唯讀、等待 flush]
  I -- flush --> S0[SST L0 新]
  S0 -- compaction --> S1[SST L1 較大、較舊]
  G[Get] --> M --> I --> S0 --> S1
```

磁碟上的檔案：

```
data/
  000007.wal        # 目前 memtable 對應的日誌
  000005.sst        # 不可變的有序檔
  000006.sst
  MANIFEST          # 「目前哪些 SST 是活的」，原子替換
```

---

## 二、WAL：先寫日誌，斷電才救得回來

memtable 在記憶體裡，斷電就沒了，所以每筆寫入要先追加到 WAL（第 26 堂）。紀錄格式：

```
| crc32 (4) | op (1) | klen (4) | vlen (4) | key | val |
```

```go
const hdrSize = 13

func (l *WAL) Append(op byte, key, val []byte) error {
	var hdr [hdrSize]byte
	hdr[4] = op
	binary.LittleEndian.PutUint32(hdr[5:9], uint32(len(key)))
	binary.LittleEndian.PutUint32(hdr[9:13], uint32(len(val)))
	c := crc32.NewIEEE()
	c.Write(hdr[4:]); c.Write(key); c.Write(val)
	binary.LittleEndian.PutUint32(hdr[0:4], c.Sum32())
	l.w.Write(hdr[:]); l.w.Write(key)
	_, err := l.w.Write(val) // l.w 是 bufio.Writer
	return err
}

func (l *WAL) Sync() error {
	if err := l.w.Flush(); err != nil { return err } // 交給核心（page cache）
	return l.f.Sync()                                 // 真的落到磁碟
}
```

**重放（recovery）**：開機時從頭讀到尾，遇到讀不完整或 CRC 對不上的紀錄就停下。這代表斷電時最後一筆只寫了一半（torn write），它之後的內容都不可信。

```go
func Replay(r io.Reader, apply func(op byte, k, v []byte)) {
	br := bufio.NewReader(r)
	for {
		var hdr [hdrSize]byte
		if _, err := io.ReadFull(br, hdr[:]); err != nil { return } // EOF 或半個 header
		klen := binary.LittleEndian.Uint32(hdr[5:9])
		vlen := binary.LittleEndian.Uint32(hdr[9:13])
		if klen+vlen > 64<<20 { return }  // 垃圾長度，別真的去配 4GB
		buf := make([]byte, klen+vlen)
		if _, err := io.ReadFull(br, buf); err != nil { return }
		c := crc32.NewIEEE(); c.Write(hdr[4:]); c.Write(buf)
		if c.Sum32() != binary.LittleEndian.Uint32(hdr[0:4]) { return }
		apply(hdr[4], buf[:klen], buf[klen:])
	}
}
```

### Group commit：一次 fsync 服務一整批

雲端磁碟（GCP Persistent Disk、Azure Managed Disk）一次 fsync 常常要 1～數 ms。每筆 Put 都 fsync，一秒只能寫幾百筆。解法是用一個 writer goroutine 收集一批請求，**一次 fsync 完再一起回覆**。這是很道地的 Go 寫法：

```go
type req struct { op byte; k, v []byte; done chan error }

func (db *DB) writer() {
	for r := range db.reqs {
		batch := []req{r}
	drain:
		for len(batch) < 512 { // 把已經在排隊的請求一起帶走
			select {
			case r2 := <-db.reqs: batch = append(batch, r2)
			default: break drain
			}
		}
		var err error
		for _, b := range batch {
			if err = db.wal.Append(b.op, b.k, b.v); err != nil { break }
		}
		if err == nil { err = db.wal.Sync() }
		if err == nil {
			db.mu.Lock()
			for _, b := range batch { db.mem.put(b.k, b.v, b.op) }
			db.mu.Unlock()
			db.maybeRotate() // memtable 超過 4MB 就凍結
		}
		for _, b := range batch { b.done <- err } // fsync 之後才回覆成功
	}
}
```

PostgreSQL 的 `commit_delay`、MySQL 的 binlog group commit、Kafka 的批次刷盤，都是同一個想法。

---

## 三、Memtable：記憶體裡的有序表

最簡單的版本是 `map[string]entry`，flush 時再排序。正式的引擎會用 skiplist（RocksDB、Pebble）或 B-tree，因為還要支援範圍掃描，而且要能一邊寫一邊讀。

```go
type entry struct { val []byte; tomb bool }
type memtable struct { m map[string]entry; size int }

func (t *memtable) put(k, v []byte, op byte) {
	t.m[string(k)] = entry{val: v, tomb: op == opDel}
	t.size += len(k) + len(v) + 16
}
```

**凍結與輪替**：memtable 滿了就變成 immutable，同時開一個**新的 WAL 檔**和新的 memtable。背景 goroutine 把 immutable 寫成 SST，MANIFEST 更新成功之後，**才能刪掉舊的 WAL**。如果順序反了，中間斷電就會掉資料。

---

## 四、SSTable：不可變的有序檔

```
[ record | record | ... ][ 稀疏索引 ][ bloom filter ][ footer: indexOff(8) bloomOff(8) magic(8) ]
record = [flag 1][klen 4][vlen 4][key][val]
```

- **稀疏索引**：每 16 筆記一次「key → 檔案位移」。查詢時先在索引上二分搜尋，再往後最多掃 16 筆。正式的引擎是每個 4KB block 記一筆，block 還會壓縮。
- **Bloom filter**：每個 key 用 10 bits，誤判率約 1%。它的作用是「確定沒有就不用讀檔」。
- **footer 放在最後**：寫入時才知道索引在哪裡，所以開檔時先讀最後 24 bytes。

```go
func writeSST(path string, es []kv) error { // es 已依 key 排序
	tmp := path + ".tmp"
	f, err := os.Create(tmp)
	if err != nil { return err }
	w := bufio.NewWriter(f)
	var off uint64
	var idx []idxEntry
	bf := newBloom(len(es), 10)
	for i, e := range es {
		if i%16 == 0 { idx = append(idx, idxEntry{e.key, off}) }
		bf.add(e.key)
		off += writeRecord(w, e)
	}
	indexOff := off
	off += writeIndex(w, idx)
	bloomOff := off
	w.Write(bf.bytes())
	writeFooter(w, indexOff, bloomOff)
	if err := w.Flush(); err != nil { return err }
	if err := f.Sync(); err != nil { return err }          // 1. 資料落盤
	f.Close()
	if err := os.Rename(tmp, path); err != nil { return err } // 2. 原子換名
	return syncDir(filepath.Dir(path))                      // 3. 目錄也要 fsync（第 122 堂測驗！）
}
```

Bloom filter 只要十幾行（用兩個雜湊值組出 k 個位置，也就是 double hashing）：

```go
func (b *bloom) add(k string) {
	h1, h2 := hash2(k) // 例如 fnv64 拆成高、低 32 bit
	for i := uint32(0); i < b.k; i++ {
		p := (h1 + i*h2) % b.m
		b.bits[p/8] |= 1 << (p % 8)
	}
}
// mayContain 用同樣的公式，只要有任何一個 bit 是 0，就「一定不存在」
```

---

## 五、讀取路徑：由新到舊，遇到墓碑就停

```go
func (db *DB) Get(k string) ([]byte, bool) {
	db.mu.RLock()
	for _, m := range []*memtable{db.mem, db.imm} {
		if m == nil { continue }
		if e, ok := m.m[k]; ok {
			db.mu.RUnlock()
			if e.tomb { return nil, false }
			return e.val, true
		}
	}
	ssts := db.ssts // 新到舊；拿到快照後就可以放鎖（檔案不可變）
	db.mu.RUnlock()
	for _, t := range ssts {
		if !t.bloom.mayContain(k) { continue } // 99% 的「不在這裡」在這行就擋掉
		if e, ok := t.get(k); ok {             // 索引二分搜尋 + 最多掃 16 筆
			if e.tomb { return nil, false }    // 較新的刪除蓋過較舊的值
			return e.val, true
		}
	}
	return nil, false
}
```

關鍵在於**順序就是版本**。越新的資料越先被查到，所以同一個 key 的舊值不必立刻刪掉，之後交給 compaction 清理。

> 注意：compaction 可能刪掉一個 Get 正在讀的 SST。正式的引擎會用 **reference count** 或 **version** 物件（RocksDB 的 `Version`、Pebble 的 `readState`），等最後一個讀者離開才真的刪檔。Linux 上已開啟的檔案被 unlink 後還能繼續讀（第 6 堂 inode 的 link count），所以 mini 版可以偷懶。但在 Windows 上這樣做會出問題。

---

## 六、Compaction：k 路合併

L0 的 SST 越積越多，Get 就得查越多檔（**讀放大**）。所以當 L0 累積 4 個檔，就把它們和下一層合併成一個新檔。因為每個輸入都已經排好序，用一個最小堆做 k 路合併就行（和第 33 堂的 sort-merge join 同一招）：

```go
type item struct { e kv; src int }  // src 越小代表越新
type mh []item
func (h mh) Len() int { return len(h) }
func (h mh) Less(i, j int) bool {
	if h[i].e.key != h[j].e.key { return h[i].e.key < h[j].e.key }
	return h[i].src < h[j].src // 同一個 key：新的先出來
}
func (h mh) Swap(i, j int)  { h[i], h[j] = h[j], h[i] }
func (h *mh) Push(x any)    { *h = append(*h, x.(item)) }
func (h *mh) Pop() any      { o := *h; x := o[len(o)-1]; *h = o[:len(o)-1]; return x }

func merge(its []*iter, bottom bool) []kv {
	h := &mh{}
	for i, it := range its {
		if e, ok := it.next(); ok { heap.Push(h, item{e, i}) }
	}
	var out []kv
	var last string
	first := true
	for h.Len() > 0 {
		x := heap.Pop(h).(item)
		if e, ok := its[x.src].next(); ok { heap.Push(h, item{e, x.src}) }
		if !first && x.e.key == last { continue } // 同一個 key 的舊版本：丟掉
		first, last = false, x.e.key
		if x.e.tomb && bottom { continue }        // 只有合併到最底層才能丟墓碑
		out = append(out, x.e)
	}
	return out // mini 版放在記憶體；正式版一邊合併一邊寫出，並按大小切檔
}
```

合併完成後的順序很重要：

1. 用 `writeSST` 寫出新檔（fsync 加 rename）
2. 寫新的 MANIFEST（一樣走 tmp、fsync、rename、目錄 fsync），列出新的活檔清單
3. 最後才刪掉舊 SST

如果在第 2 步之前斷電，新檔只是一個沒人引用的孤兒，開機時清掉就好。在第 2 步之後斷電，舊檔變成孤兒，一樣清掉。**MANIFEST 的原子替換就是整個引擎的「commit 點」**。

### 兩種合併策略

| 策略 | 做法 | 優點 | 缺點 | 代表 |
|---|---|---|---|---|
| Size-tiered | 累積 N 個大小相近的檔就合併 | 寫放大小 | 空間放大大、讀較慢 | Cassandra 預設 |
| Leveled | 每層大小上限是上一層的 10 倍，同層 key 範圍不重疊 | 讀快、空間省 | 寫放大大（10～30 倍） | RocksDB、Pebble 預設 |

這就是第 25 堂說的 **RUM 三角**：讀放大、寫放大、空間放大，三者無法同時最小化。

---

## 七、和你的日常連起來

- **Go 生態**：CockroachDB 用 **Pebble**（Go 寫的 RocksDB 相容引擎），Dgraph 用 **BadgerDB**（WiscKey 設計：key 放在 LSM、大 value 另外存 value log，減少寫放大）。etcd 則用 **bbolt**（B+Tree、mmap、單一寫者），適合讀多寫少的設定資料。第 44 堂的 etcd 就是建在它上面。讀 Pebble 的 `db.go` 和 `compaction.go`，會發現結構和這堂的骨架幾乎一樣，只是多了很多邊界情況。
- **C# / .NET**：微軟研究院的 **FASTER KV**（C#）走的是另一條路：hybrid log 加 hash index，主打極高吞吐。.NET 也可以用 RocksDbSharp 包 RocksDB。
- **你的 PostgreSQL ERP**：PG 是 heap 加 B+Tree、原地更新（搭配 MVCC），不是 LSM。寫入特別密集的場景（例如 POS 交易流水、稽核日誌），可以考慮把事件先寫進 LSM 系（RocksDB、ScyllaDB、ClickHouse 的 MergeTree），或者用 Kafka 承接（第 59 堂的 Kafka 本身就是一個只追加的日誌）。
- **Docker / 雲端**：容器裡跑嵌入式 KV，資料目錄一定要掛 volume，否則容器重建就全沒了。Cloud Run 沒有持久磁碟，不適合放這類引擎。fsync 延遲決定寫入吞吐，GCP 的 Local SSD 比 PD 快一個數量級，但 VM 停掉資料就會消失，要搭配複寫（第 34 堂）。

---

## 八、動手路線建議（週末 3～4 小時）

1. 只做 WAL 加 map memtable，寫一個測試：Put 一萬筆 → 不正常結束（`os.Exit`）→ 重開 → 全部讀得到
2. 加 flush 成 SST 和 bloom filter，用 `go test -bench` 比較有無 bloom 時查不存在 key 的速度
3. 加 size-tiered compaction 和 MANIFEST
4. 加分：寫一個「亂數操作加隨機 kill」的測試，拿一個 `map` 當標準答案比對（第 113 堂的 property-based testing）。再用 `dd` 截斷 WAL 最後幾個 byte，確認重放會停在正確的位置

---

## 九、小測驗（答案將於下一堂開頭公布）

1. **崩潰題**：你的 group commit 為了更快，改成「Append 到 bufio 之後就回覆 Put 成功，背景每 10ms fsync 一次」。(a) 斷電時會發生什麼事？對使用者來說違反了 ACID 的哪一個字母？(b) 重開機重放時，WAL 尾端有半筆紀錄，你的程式怎麼知道該停在哪裡？

2. **墓碑復活題**：key `a` 在最舊的 SST-1 裡值是 `v1`。之後 `Delete(a)` 的墓碑被 flush 到 SST-2。現在 compaction 只合併 SST-2 和更新的 SST-3（不包含 SST-1），如果這次合併就把墓碑丟掉，`Get(a)` 會回傳什麼？什麼條件下才能安全丟掉墓碑？

3. **估算題**：每筆約 100 bytes，memtable 4 MB，採 size-tiered（每 4 個同級檔合併成一個上一級檔），總資料 10 GB。(a) 大約會有幾級？(b) 每筆資料一生大約被重寫幾次（寫放大，含 WAL）？(c) 若有 8 個 SST、每個 bloom 誤判率 1%，Get 一個不存在的 key，平均要做幾次真正的 SST 讀取？


<details><summary>參考答案</summary>

1. **崩潰題**：(a) 已經回覆「成功」的寫入可能還在 bufio 或 page cache 裡，斷電就會丟掉最多約 10ms 的資料。使用者以為寫進去了，其實沒有，違反 ACID 的 **D（Durability，持久性）**。正確的 group commit 是「多筆一起 fsync，fsync 完成後才一起回覆」。(b) 靠每筆紀錄的 **CRC 和長度**：`io.ReadFull` 讀不滿 header 或 key/value，或者 CRC 對不上，就代表這是寫到一半的紀錄，停在它的前一筆，並把檔案 truncate 到這個位置。
2. **墓碑復活題**：`Get(a)` 會回傳 **`v1`**，已刪除的資料「復活」了。只有在這次合併已經涵蓋這個 key 所有更舊的版本（key 範圍重疊的更舊檔案都參與合併，也就是合併到最底層），而且沒有仍在使用的快照需要舊版本時，才能安全丟掉墓碑。
3. **估算題**：(a) 10 GB ÷ 4 MB ≈ 2560 個 flush 檔，每級 4 倍（4 MB → 16 MB → … → 4 GB），L0 之上約 **5～6 級**。(b) WAL 1 次 + flush 1 次 + 每級合併 1 次，約 **7～8 次**。(c) 8 × 1% = **平均 0.08 次**真正的 SST 讀取。

</details>
