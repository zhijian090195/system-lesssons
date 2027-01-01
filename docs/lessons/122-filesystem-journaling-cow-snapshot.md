# 第 122 堂：檔案系統實作深入（ext4 journaling、Btrfs/ZFS copy-on-write 與快照）

> **整體架構定位**：這是進階第十一組「動手實作組」（121～126）的第二堂，屬於**作業系統**的儲存層。第 6 堂講了 inode 和 page cache，第 26 堂講了資料庫怎麼用 WAL 撐過當機。這堂把兩者接起來：**檔案系統本身怎麼做到「斷電也不會壞」**，以及 Btrfs/ZFS 為什麼能「一秒做快照」。

---

## 零、先公布第 121 堂小測驗答案

1. **`memcpy` 取代 `copy_to_user`**：`copy_to_user` 會先用 `access_ok` 確認位址在使用者空間，存取時碰到 page fault 有例外表接住，可以正常換頁或回 `-EFAULT`。`memcpy` 兩件事都不做：頁不在記憶體或位址無效時直接 kernel oops（開了 SMAP 的 CPU 連碰都不准碰）；惡意程式傳進核心位址，驅動就會幫它改寫核心記憶體，可以拿來提權。
2. **條碼掃描卡**：(a) 中斷處理函式不能睡眠，所以用 **spinlock**；(b) `read` 端用 **`spin_lock_irqsave`**，否則持鎖時同一顆 CPU 來了中斷，中斷處理函式也去搶同一把鎖，就會自己等自己而死結；(c) 用 **wait queue**（`wait_event_interruptible` 加 `wake_up_interruptible`）讓 read 睡著等資料，`O_NONBLOCK` 時回 `-EAGAIN`，再實作 `poll` 讓 epoll 能等。
3. **privileged DaemonSet 去 `insmod`**：模組跑在 ring 0，出一個 bug 整台節點 panic；privileged 拿掉了 namespace、cgroup、capability 的隔離；每個核心版本都要重編，受管節點升級或 Secure Boot 下會載入失敗。**改用 eBPF**：有 verifier 保證不會讓核心崩潰，CO-RE 一份程式跑多個核心版本，掛在 `tcp_retransmit_skb` tracepoint 上按 cgroup 統計，或直接用 Cilium/Hubble、Inspektor Gadget。

（完整解析已補在第 121 堂文末。）

---

## 一、問題：一次「寫檔」其實要改好幾個地方

你在 Go 裡寫 `os.WriteFile("a.txt", data, 0644)`，如果 a.txt 是新檔案，檔案系統至少要改這些地方：

1. **inode bitmap**：標記一個 inode 已被使用
2. **inode 本身**：寫入大小、權限、時間、指向哪些資料區塊
3. **block bitmap**：標記資料區塊已被使用
4. **資料區塊**：真正的內容
5. **目錄的資料區塊**：加一筆「a.txt → inode 號碼」

這五個寫入落在磁碟上的不同位置，**硬碟不保證它們一起完成**。假設寫到一半斷電：

| 寫完了哪些 | 結果 |
|---|---|
| 只有資料區塊 | 沒事，只是白寫（沒人指向它） |
| inode 寫了，bitmap 沒寫 | inode 指向的區塊被認為是空的，之後被別的檔案拿去用，**兩個檔案共用一個區塊** |
| bitmap 寫了，inode 沒寫 | 區塊被標記使用但沒人指向，**空間洩漏** |
| 目錄項寫了，inode 沒寫 | 目錄指向一個垃圾 inode，**讀檔讀到亂碼甚至別人的資料** |

這叫做 **crash consistency 問題**。早期的解法是開機時跑 **fsck**：掃描整顆磁碟的所有 inode 和 bitmap 互相比對。1 TB 的硬碟要跑幾十分鐘到幾小時，這在雲端 VM 重開機時完全不能接受。

現代檔案系統有兩大流派：

- **Journaling（日誌）**：先把要改的東西寫進日誌，再改原位置。代表：ext4、XFS、NTFS。
- **Copy-on-Write（寫時複製）**：永遠不改原位置，寫到新地方，最後換掉根指標。代表：Btrfs、ZFS、APFS（你 MacBook 上用的就是）。

---

## 二、ext4 journaling：檔案系統版的 WAL

### 2.1 核心機制

跟第 26 堂資料庫的 WAL 是同一個想法：**先寫日誌，日誌落盤後才改真正的位置**。

ext4 的日誌層叫 **JBD2**（Journaling Block Device 2），日誌是磁碟上一塊固定的環狀區域（預設 128 MB 左右）。一次「交易」（transaction）長這樣：

```mermaid
sequenceDiagram
    participant App as 應用程式
    participant PC as Page Cache
    participant J as Journal（磁碟上的環狀區）
    participant FS as 檔案系統原位置
    App->>PC: write()（只改記憶體，標記 dirty）
    Note over PC: 每 5 秒（commit=5）或 fsync 觸發
    PC->>J: 1. 寫 TxB（交易開始）+ 要改的 metadata 區塊
    PC->>J: 2. 寫 TxE（commit 區塊），並等落盤
    Note over J: 這一刻之後交易就算「成立」
    PC->>FS: 3. Checkpoint：把區塊寫回原位置
    FS-->>J: 4. 釋放日誌空間
```

**當機復原**很簡單：開機時掃日誌，有 TxE 的交易就**重做（replay）**一遍；沒有 TxE 的就當作沒發生。日誌只有幾十 MB，所以幾秒就完成，不用掃整顆磁碟。

重點：**第 2 步的 commit 區塊必須在前面那些區塊落盤之後才寫**。早期做法是兩次 flush；ext4 加了 **journal checksum**，在 commit 區塊裡放整筆交易的校驗碼，就可以一次寫完，復原時用 checksum 判斷交易是否完整。

### 2.2 三種模式：資料要不要也進日誌？

日誌裡放 metadata（inode、bitmap、目錄）是一定的，但**檔案內容**要不要也進日誌？ext4 有三種模式（mount 選項 `data=`）：

| 模式 | 檔案內容 | 保證 | 代價 |
|---|---|---|---|
| `data=journal` | 也寫進日誌 | 最強，內容和 metadata 一起原子化 | 資料寫兩次，吞吐量約減半 |
| `data=ordered`（**預設**） | 不進日誌，但**先寫資料、再 commit metadata** | 不會出現「inode 指向垃圾內容」 | 很小 |
| `data=writeback` | 不進日誌，順序不保證 | 只保證 metadata 一致 | 當機後檔案可能出現舊資料或垃圾 |

`ordered` 的巧妙之處：資料區塊直接寫到最終位置（只寫一次），只要確保它比指向它的 metadata 更早落盤，最壞情況就是「新內容寫了但 inode 還是舊的」，不會讀到別人的資料。

### 2.3 有名的坑：rename 技巧與 delayed allocation

很多程式（包含 VS Code、git、各種設定檔儲存）用這招「原子替換檔案」：

```go
f, _ := os.Create("config.json.tmp")
f.Write(newData)
f.Sync()                 // ← 很多人會漏掉這行
f.Close()
os.Rename("config.json.tmp", "config.json")
// 嚴格來說還要 fsync 所在目錄，rename 本身才算落盤
```

2009 年 ext4 剛推出時加了 **delayed allocation**（延遲配置：資料先留在 page cache，等真的要寫才決定放哪個區塊，可以減少碎片）。結果大量沒呼叫 `fsync` 的程式在當機後出現**長度為 0 的設定檔**：rename（metadata）已經 commit 了，但資料區塊還沒配置、沒寫。後來 ext4 加了啟發式規則：偵測到「rename 覆蓋既有檔案」時自動先把資料刷下去。

**實務教訓**：

- 要確保落盤就呼叫 `fsync`（Go 的 `f.Sync()`、C# 的 `FileStream.Flush(true)`）。`Flush()` 不帶參數只是把 .NET 緩衝區推給 OS，進了 page cache，**沒有落盤**。
- 新建或 rename 檔案後，**目錄也要 fsync**，目錄項才算真的寫下去。
- PostgreSQL 在 2018 年發現的「fsyncgate」：Linux 在 fsync 回報 I/O 錯誤後會把那些 dirty page 標成乾淨，**再 fsync 一次會回傳成功**，但資料其實已經丟了。PostgreSQL 因此改成 fsync 失敗就直接 PANIC，從 WAL 重來。

---

## 三、Copy-on-Write：永遠不覆蓋

### 3.1 核心機制

CoW 檔案系統把整個檔案系統看成**一棵樹**（Btrfs 是 B-tree 森林，ZFS 是 Merkle tree 形式的區塊指標樹）。修改一個資料區塊時：

1. 把新內容寫到**一個新的空區塊**
2. 它的父節點也得指向新位置，所以父節點也複製一份新的
3. 一路往上複製到**根節點**
4. 最後**原子地更新超級區塊（ZFS 叫 uberblock）裡的根指標**

```mermaid
graph TD
    subgraph 修改前
    R1[根 v1] --> A1[節點 A]
    R1 --> B1[節點 B]
    B1 --> D1[資料 X]
    B1 --> D2[資料 Y]
    end
    subgraph 修改資料 Y 之後
    R2[根 v2] --> A1b[節點 A（共用）]
    R2 --> B2[節點 B']
    B2 --> D1b[資料 X（共用）]
    B2 --> D3[資料 Y']
    end
```

只複製從被改的葉子到根那一條路徑（樹高通常 3～5 層），其他節點**新舊兩版共用**。

**當機一致性是白送的**：根指標只有一個，寫入它是一個區塊大小的原子操作。斷電時根指標要嘛還是舊的（看到完整的舊樹），要嘛已經是新的（看到完整的新樹），**不存在中間狀態**，也就不需要 fsck 或 journal replay。

這跟第 31 堂 MVCC 和第 25 堂 LSM-Tree 是同一個家族的想法：**不要原地修改，產生新版本，讓舊版本自然存在**。

### 3.2 快照為什麼是 O(1)？

既然舊的根節點和舊的樹都還在，**快照就是「把舊根指標存起來，叫它不要被回收」**。不需要複製任何資料，所以 1 TB 的 volume 做快照也只要一瞬間。

難的是**回收空間**：一個區塊什麼時候能釋放？要確定沒有任何快照或現役版本還指向它。

- **ZFS** 用「出生時間」：每個區塊記錄它在哪個交易群組（txg）被寫入，每個快照記錄它的 txg。刪掉一個區塊時，看前一個快照的 txg：區塊比它新，代表沒有快照看過它，可以直接釋放；否則放進「死亡清單」（deadlist），等相關快照被刪時再處理。
- **Btrfs** 用 **reference count**（存在 extent tree 裡）：每個 extent 記錄有多少個樹節點指向它，降到 0 才釋放。

### 3.3 Checksum 與自我修復

ZFS 的每個區塊指標裡都存了**子區塊的 checksum**（預設 fletcher4，可選 SHA-256），整棵樹就是一棵 Merkle tree（第 46 堂區塊鏈用的同一種結構）。

讀區塊時重新計算 checksum：

- 不符合，而且有 mirror 或 RAID-Z → 從另一份讀正確的，**順便把壞的那份修好**
- 不符合又沒有副本 → 回報錯誤，**而不是默默給你壞資料**

這能抓到 **silent data corruption（位元腐爛）**：硬碟韌體 bug、線材問題、寫錯磁軌、宇宙射線翻轉位元。傳統 ext4 只校驗 metadata，檔案內容壞了它完全不知道。ZFS 的 `zpool scrub` 會定期掃描所有區塊主動找出這些問題。

### 3.4 CoW 的代價

天下沒有白吃的午餐：

| 問題 | 原因 | 對策 |
|---|---|---|
| **寫放大** | 改 4 KB 資料要重寫整條路徑上的節點 | 批次化：ZFS 把 5 秒內的修改合成一個 txg 一起寫 |
| **碎片化** | 隨機改寫讓原本連續的檔案散落各處，循序讀變慢 | 預留空間、定期 defrag、ZFS 的 recordsize 調整 |
| **資料庫不友善** | PostgreSQL、MySQL 本身就有 WAL 和頁面管理，再疊一層 CoW 是**雙重寫入** | Btrfs 對資料目錄設 `chattr +C`（關閉 CoW）；ZFS 調 `recordsize=8K`（對齊 PG 頁大小）、`logbias=throughput` |
| **滿了很難救** | 刪檔案也要寫新 metadata，磁碟 100% 時可能連刪檔都失敗 | 永遠留 10～20% 空間 |
| **同步寫延遲** | fsync 不能等 5 秒一次的 txg | ZFS 用 **ZIL**（ZFS Intent Log）先把同步寫記下來，可放在高速 SSD 上（SLOG） |

注意 ZIL：**CoW 檔案系統最後還是需要一個日誌來處理 fsync**。兩大流派其實互相借鑑。

---

## 四、和你的日常連起來

### 4.1 Docker 的 overlay2 也是 CoW，但是檔案層級的

你每天用的 Docker 映像分層，底下是 **overlayfs**：

- 映像的每一層是唯讀的 lowerdir，容器有一個可寫的 upperdir
- 容器第一次修改某個檔案時，overlayfs 把**整個檔案**從 lowerdir 複製到 upperdir 再改（copy-up）
- 刪檔案時在 upperdir 放一個 whiteout 標記

這跟 Btrfs 的**區塊層級** CoW 不同：在容器裡改一個 2 GB 檔案的 1 個 byte，overlay2 要先複製 2 GB。所以資料庫的資料目錄**一定要掛 volume**，不要寫在容器層裡。Docker 早期也有 `btrfs`、`zfs` 儲存驅動，就是利用它們的原生快照來做映像分層。

### 4.2 雲端磁碟快照：同一個想法放大到區塊儲存

GCP Persistent Disk 快照、Azure Managed Disk 快照、AWS EBS 快照都是**增量**的：第一次存全部，之後只存變動過的區塊，概念跟 CoW 快照一樣，只是做在虛擬區塊裝置那層（底下通常是第 64 堂講的分散式物件儲存）。

但要小心 **crash-consistent vs application-consistent**：

- 雲端快照只保證「跟這一刻突然斷電一樣」的一致性
- ext4 有 journal 撐得住，PostgreSQL 有 WAL 撐得住，**所以通常能復原**
- 但如果資料庫橫跨多顆磁碟（資料一顆、WAL 一顆），兩顆的快照時間點不同就會出事，需要多磁碟一致性快照，或先 `pg_backup_start()` 再做

### 4.3 你的 MacBook：APFS

APFS 是 CoW 檔案系統，所以：

- Time Machine 的本機快照、`tmutil localsnapshot` 一瞬間完成
- Finder 裡複製一個 10 GB 的檔案幾乎是瞬間完成：APFS 用 **clonefile**，新檔案跟舊檔案共用區塊，修改時才 CoW。Linux 上對應的是 Btrfs/XFS 的 `cp --reflink`

### 4.4 你做過的醫療影像系統

第 117 堂講 PACS 存了大量 DICOM 和病理切片。這類「寫一次、讀很多次、絕對不能默默壞掉」的資料，正是 ZFS checksum 加 scrub 最有價值的地方：一張病理影像幾 GB，位元腐爛讓某個 tile 損壞時，ext4 不會告訴你，ZFS 會。

---

## 五、動手試試看（用 loop device，不用動到真正的磁碟）

在 Docker 裡或 Linux VM 上（需要 root）：

```bash
# 建一個 1 GB 的檔案當磁碟
truncate -s 1G /tmp/disk.img
sudo losetup -f --show /tmp/disk.img     # 假設得到 /dev/loop0

# --- Btrfs 快照 ---
sudo mkfs.btrfs /dev/loop0
sudo mount /dev/loop0 /mnt
sudo btrfs subvolume create /mnt/data
dd if=/dev/urandom of=/mnt/data/big bs=1M count=500
time sudo btrfs subvolume snapshot /mnt/data /mnt/snap1   # 幾毫秒
sudo btrfs filesystem du -s /mnt/data /mnt/snap1          # 看「Exclusive」幾乎是 0，表示共用
echo hello | sudo tee -a /mnt/data/big
sudo btrfs filesystem du -s /mnt/data /mnt/snap1          # 只多了被改的那幾個 extent

# --- reflink 複製 ---
time cp --reflink=always /mnt/data/big /mnt/data/big2     # 瞬間

# --- 看 ext4 的 journal ---
sudo umount /mnt
sudo mkfs.ext4 /dev/loop0
sudo dumpe2fs /dev/loop0 | grep -i journal               # journal 大小、checksum 功能
```

---

## 六、怎麼選？

| 情境 | 建議 |
|---|---|
| 雲端 VM 一般用途、Kubernetes 節點 | **ext4 或 XFS**：成熟、可預測，快照交給雲端磁碟 |
| 自架資料庫（PostgreSQL） | **ext4/XFS**；用 ZFS 的話要調 recordsize 並理解雙重日誌 |
| NAS、備份伺服器、醫療影像歸檔 | **ZFS**：checksum、scrub、快照、`zfs send` 增量複寫到異地 |
| 需要頻繁快照、回滾的開發機或系統碟 | **Btrfs**（openSUSE 預設用 snapper，升級失敗可回滾） |

一句話記住：**journaling 是「先記下要做什麼」，CoW 是「做在別的地方再換指標」**。兩者都是為了讓「多個寫入看起來像一個原子動作」，跟資料庫交易要解決的是同一個問題。

---

## 七、小測驗（答案將於下一堂開頭公布）

1. **找問題**：同事用 C# 寫了一個存發票設定的函式：寫入 `settings.tmp`，呼叫 `stream.Flush()`，關檔，然後 `File.Move("settings.tmp", "settings.json", overwrite: true)`。伺服器斷電後，`settings.json` 變成 0 bytes。請說明 (a) 哪一行沒做到他以為的事？(b) 完整做法還缺哪兩次 fsync？

2. **比較題**：一顆 ext4（`data=ordered`）和一顆 ZFS，同時在「改寫一個已存在檔案中間的 4 KB」時斷電。重開後，兩邊讀到那 4 KB 的內容分別可能是什麼？哪一邊可能出現「一半新、一半舊」？為什麼？

3. **實務題**：你要在一台自架的機器上跑 PostgreSQL，存一個 2 TB 的 ERP 資料庫，老闆希望「每小時一個快照、出事能回到任一小時」。有人提議直接放在 ZFS 上用 `zfs snapshot` 每小時做一次。請說出這個方案的兩個優點、兩個要注意的地方（提示：雙重寫入、快照是 crash-consistent），以及第 26 堂哪個機制可以當作替代或互補方案。

<details><summary>參考答案</summary>

1. **C# 存設定檔變成 0 bytes**：(a) `stream.Flush()` 只把 .NET 自己的緩衝區交給作業系統，資料還在 page cache，沒有落到磁碟。接著 `File.Move`（rename）是 metadata 操作，會被 journal 記錄、可能比資料先 commit。斷電後目錄已經指向新 inode，但資料區塊從沒寫下去，所以是 0 bytes。(b) 缺的兩次 fsync：rename **之前**對 `settings.tmp` 做 fsync（.NET 用 `FileStream.Flush(flushToDisk: true)`），rename **之後**對所在目錄做 fsync，讓新的目錄項目也持久化（.NET 沒有直接 API，要 P/Invoke `open` 目錄再 `fsync`，或用 Mono.Posix）。
2. **ext4 vs ZFS 改寫中間 4 KB**：ext4 `data=ordered` 只 journal metadata，改寫已存在的區塊是**原地覆寫**、不經過 journal。斷電時可能讀到舊的、新的，或者在磁碟只保證 512 B 扇區原子時讀到**一半新一半舊**（torn write）。ZFS 是 CoW：新資料寫到別處，同一個 txg 結束才切換 uberblock。重開後要嘛是整塊舊的、要嘛是整塊新的，而且每個區塊都有 checksum，就算真的寫壞也查得出來。所以只有 ext4 可能出現一半新一半舊。
3. **PostgreSQL 放 ZFS 每小時快照**：優點是 (1) 快照幾乎瞬間完成、只佔變動區塊的空間，一天 24 個也負擔得起；(2) 有 checksum/scrub 防靜默損壞，還可以用 `zfs send -i` 增量複寫到異地。要注意的是 (1) **雙重寫入**：PG 有 WAL 加 full_page_writes，ZFS 本身又是 CoW，寫入放大明顯。recordsize 預設 128K，PG 頁是 8K，要調成 8K/16K，也要控制碎片化。(2) 快照是 **crash-consistent**：還原等於 PG 剛斷電，要靠 WAL replay 才能恢復。資料目錄和 pg_wal 必須在**同一個**快照裡原子拍下（或者用 `pg_backup_start/stop` 包起來），還要實際演練還原。第 26 堂的 **WAL 歸檔 + base backup 做 PITR**（時間點還原）可以當替代或互補方案：它能回到任意一秒，不只限於整點。

</details>
