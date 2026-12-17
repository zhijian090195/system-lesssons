# 第 80 堂：Linux 開機流程與 systemd

> 位置：**進階主題第四組第二堂**，屬於「作業系統」層。上一堂講 hypervisor 怎麼把一台「機器」假出來；這堂接著問：**機器通電（或 VM 被拉起）之後，到你的 Go/C# 服務開始收請求，中間經過哪些步驟？** 會用到第 1 堂（程序、PID）、第 3 堂（使用者態/核心態）、第 6 堂（檔案系統）、第 12 堂（cgroup）。

## 0. 先公布第 79 堂測驗答案（重點版）

1. **(a)** `%st`（steal time）是 vCPU 想跑、但實體 CPU 被 hypervisor 分給別人或限流的時間。那段時間 vCPU 根本沒在跑，所以 `%us` 看起來不高，請求卻在排隊，延遲就爆了。**(b)** t3 是可爆發型機型，**CPU credits 用完**就被壓回基準效能。到 CloudWatch 看 `CPUCreditBalance` 確認；短期開 unlimited 模式，長期換 m/c 系列或水平擴展，也順便用火焰圖找 CPU 熱點。
2. **(a)** 容器**共用主機核心**，隔離邊界是三百多個 syscall 加上 /proc、/sys、各種驅動，核心只要有一個漏洞就可能逃逸。多租戶跑不受信任的程式碼，這個邊界太寬。**(b)** 極簡裝置模型（只有 virtio、沒有 BIOS/PCI 列舉，直接載入核心，約 125 ms 開機）、每台記憶體開銷小於 5 MiB、快照還原、再加 jailer 做第二層防護。
3. **(a)** 最壞 **24 次**：客體 4 層表，每層的位址都要先走 4 層 EPT（16 次），加上讀客體表項本身 4 次，最後資料的 GPA 再走 4 層 EPT（4 次）。Huge pages 讓層數變少，一個 TLB 項目也涵蓋更大範圍。**(b)** 模擬 e1000 時，每次碰網卡暫存器都觸發 **VM exit**；virtio 把多個封包放進共享記憶體的 virtqueue，「按一次門鈴」就好，exit 次數大幅減少。

## 1. 一句話版本：開機是一場接力賽

每一棒只做一件事：**把下一棒載入記憶體，然後把 CPU 交給它。**

~~~mermaid
flowchart LR
  A[通電 / VM 啟動] --> B[韌體<br/>BIOS 或 UEFI]
  B --> C[開機載入器<br/>GRUB / systemd-boot]
  C --> D[Linux 核心<br/>vmlinuz]
  D --> E[initramfs<br/>臨時根檔案系統]
  E --> F[真正的根檔案系統<br/>switch_root]
  F --> G[PID 1<br/>systemd]
  G --> H[你的服務<br/>myapi.service]
~~~

下面一棒一棒拆開看。

## 2. 第一棒：韌體（BIOS / UEFI）

CPU 通電後，會從一個寫死的位址開始執行，那裡是主機板上的韌體。

- **BIOS**（老派）：做硬體自我測試（POST），然後讀硬碟**第一個磁區（512 bytes，叫 MBR）**，把它當程式跑。512 bytes 太小，只夠放一個「去載入更大程式」的小跳板。
- **UEFI**（現代，雲端 VM 幾乎都是）：它看得懂檔案系統，會到一個叫 **ESP（EFI System Partition）** 的 FAT32 分割區，直接執行裡面的 `.efi` 檔，例如 `/EFI/ubuntu/grubx64.efi`。
- **Secure Boot**：UEFI 會先驗證這個 `.efi` 的**數位簽章**，簽章不對就不給跑。這就是第 74 堂 PKI 的「信任鏈」用在開機上：韌體信任微軟/發行版的金鑰 → 驗證 bootloader → bootloader 驗證核心。

> 對照上一堂：**Firecracker 直接跳過這一棒和下一棒**，不模擬 BIOS/UEFI，由 VMM 把核心直接放進客體記憶體再跳過去。這是它能 125 ms 開機的原因之一。

## 3. 第二棒：開機載入器（GRUB）

GRUB 的工作：

1. 顯示選單（選哪個核心版本、要不要進救援模式）。
2. 把兩個檔案從 `/boot` 載入記憶體：
   - **核心映像** `vmlinuz-6.8.0-xx`（壓縮過的 Linux 核心）
   - **initramfs** `initrd.img-6.8.0-xx`（一個小的壓縮檔案系統）
3. 把**核心命令列參數**交給核心，然後跳過去執行。

核心命令列長這樣（可以在任何 Linux 上 `cat /proc/cmdline` 看）：

~~~text
BOOT_IMAGE=/vmlinuz-6.8.0-1015-aws root=PARTUUID=abcd-01 ro console=ttyS0 nvme_core.io_timeout=4294967295
~~~

- `root=`：真正的根檔案系統在哪。
- `ro`：先唯讀掛載，等檢查完再改讀寫。
- `console=ttyS0`：核心訊息輸出到序列埠，這就是 **AWS「取得系統日誌」/ GCP 序列主控台**看得到開機訊息的原因。
- `init=`（沒寫就用預設）：指定 PID 1 要跑哪個程式。

## 4. 第三棒：核心自己的初始化

核心開始執行後（這時還在**核心態**，沒有任何使用者程式）：

1. 解壓縮自己，設定 CPU 模式、**分頁表**（第 4 堂的虛擬記憶體從這裡開始生效）。
2. 初始化記憶體管理、排程器（第 2 堂）、中斷。
3. 偵測硬體、載入**內建**的驅動。
4. 把 initramfs 解開到記憶體裡，當作暫時的根目錄 `/`。
5. 執行 initramfs 裡的 `/init`，它是**第一個使用者態程式**。

用 `dmesg` 或 `journalctl -k -b` 可以看到這段的訊息，每行前面的 `[    0.123456]` 就是開機後經過的秒數。

## 5. 第四棒：initramfs，為什麼需要一個「臨時根目錄」？

這是很多人卡住的地方。問題是一個**雞生蛋**：

- 要掛載真正的根檔案系統，需要對應的驅動（NVMe、RAID、LVM、加密磁碟 LUKS、網路磁碟 iSCSI…）。
- 但這些驅動是**核心模組**，放在 `/lib/modules/`，而 `/lib/modules/` 就在根檔案系統裡。

解法：把「掛載根目錄所需的最少驅動和工具」打包成一個小檔案系統（initramfs），讓 bootloader 一起載進記憶體。initramfs 的 `/init` 會：

1. 載入需要的模組（例如 `nvme`、`ext4`）。
2. 找到 `root=` 指定的磁碟；加密的話就問密碼解鎖。
3. 掛載它，然後 `switch_root`：把真正的根目錄換成 `/`，丟掉 initramfs，執行真正的 `/sbin/init`（通常是指向 systemd 的連結）。

> 實務關聯：你在 EC2 換了一個新機型，結果開不了機，常見原因就是 initramfs 裡**沒有新機型需要的 NVMe 或 ENA 驅動**。所以 AWS 文件會叫你先確認 initramfs 有包含這些模組。

## 6. 第五棒：PID 1 與 systemd

### 6.1 PID 1 為什麼特別？

PID 1 是核心啟動的第一個使用者程式，有三個特殊之處：

1. **它不能死**。PID 1 結束，核心會 panic（整台機器掛掉）。
2. **孤兒收養**：父程序先結束的子程序（孤兒），會被過繼給 PID 1。PID 1 要負責呼叫 `wait()` 回收它們，不然會堆積成**殭屍程序（zombie）**（第 1 堂提過的行程狀態）。
3. **訊號特例**：核心不會把「沒有註冊處理函式」的訊號（例如預設的 SIGTERM）送給 PID 1，避免它被誤殺。

### 6.2 systemd 做什麼？

早期的 SysV init 是**依序**跑一堆 shell script（`/etc/init.d/`），一個慢全部等。systemd 改成：

- **以「unit」為單位描述**：`.service`（服務）、`.socket`、`.mount`、`.timer`（取代 cron）、`.target`（一組 unit 的集合，類似舊的 runlevel）。
- **依賴圖 + 平行啟動**：把所有 unit 的依賴關係建成一張圖（DAG，第 57 堂 Spark 也是這個概念），沒有依賴關係的就**同時啟動**。
- **每個服務一個 cgroup**（第 12 堂）：服務 fork 出來的所有子程序都在同一個 cgroup，所以 systemd 能**準確地全部停掉**，也能限制 CPU/記憶體。
- **統一收日誌**：服務寫到 stdout/stderr 的東西都進 **journald**，用 `journalctl -u myapi` 看。

開機目標通常是 `multi-user.target`（伺服器）或 `graphical.target`（桌面）。

### 6.3 兩種依賴：「要不要」和「誰先」

這是 systemd 最常被誤解的地方，它把兩件事分開：

| 指令 | 意思 |
|---|---|
| `Wants=` / `Requires=` | **要不要**一起啟動（Requires 更強：對方失敗我也停） |
| `After=` / `Before=` | **誰先誰後**（只管順序，不會自動拉起對方） |

只寫 `After=postgresql.service` 而沒寫 `Wants=`，PostgreSQL 根本不會被啟動；只寫 `Requires=` 沒寫 `After=`，兩個會**同時**啟動，你的 API 可能比資料庫先起來就連線失敗。通常兩個一起寫。

## 7. 小例子：把 Go API 包成 systemd 服務

假設你編出了一個 Go 執行檔 `/opt/myapi/myapi`：

~~~ini
# /etc/systemd/system/myapi.service
[Unit]
Description=My Go API
Wants=network-online.target
After=network-online.target

[Service]
ExecStart=/opt/myapi/myapi --port 8080
User=myapi
Restart=on-failure
RestartSec=2s
Environment=GOMAXPROCS=2
# 資源限制（底下就是 cgroup）
MemoryMax=512M
CPUQuota=150%
# 安全加固（底下是 namespace 和 seccomp）
NoNewPrivileges=yes
ProtectSystem=strict
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
~~~

~~~bash
sudo systemctl daemon-reload        # 重新讀 unit 檔
sudo systemctl enable --now myapi   # 設定開機自動啟動，並立刻啟動
systemctl status myapi              # 看狀態、PID、cgroup、最近日誌
journalctl -u myapi -f              # 像 docker logs -f
systemd-analyze blame               # 哪個 unit 拖慢開機
systemd-analyze critical-chain      # 開機的關鍵路徑
~~~

注意幾點：

- `Restart=on-failure` 加上 `RestartSec`，就是一個單機版的「控制迴圈」（第 68 堂 Kubernetes 的觀念：期望狀態是「要在跑」，掛了就拉回來）。
- `MemoryMax`、`CPUQuota` 跟 Docker 的 `--memory`、`--cpus` **是同一個 cgroup 機制**。
- `ProtectSystem=strict`、`PrivateTmp` 底下用的是 mount namespace，等於「半個容器」。
- **停止時**：systemd 先送 **SIGTERM**，等 `TimeoutStopSec`（預設 90 秒），還沒停就送 **SIGKILL**。所以 Go 要用 `signal.NotifyContext(ctx, syscall.SIGTERM)` 搭配 `http.Server.Shutdown` 做優雅關閉；.NET 的 Generic Host 有 `UseSystemd()`，會處理 SIGTERM 並回報「我準備好了」（`Type=notify`）。

## 8. 連到 Docker：容器裡的 PID 1 問題

容器有自己的 **PID namespace**，你 `CMD` 指定的程式在容器裡就是 **PID 1**，上面 6.1 的三個特性全部適用。這造成兩個經典問題：

1. **`docker stop` 要等 10 秒才停**：Docker 送 SIGTERM 給 PID 1。如果你的程式沒有註冊 SIGTERM 處理，因為「PID 1 訊號特例」，核心直接忽略這個訊號，Docker 等 10 秒後只好 SIGKILL。用 shell 形式 `CMD myapp`（實際是 `/bin/sh -c myapp`）更糟：sh 是 PID 1，它不會把訊號轉給 myapp。
   - 解法：用 exec 形式 `CMD ["/app/myapi"]`，並在程式裡處理 SIGTERM。
2. **殭屍程序堆積**：如果你的程式會 fork 子程序（例如呼叫外部指令），又不會回收孤兒，殭屍就會一直累積。
   - 解法：`docker run --init`，或在映像檔裡用 **tini** 當 PID 1。tini 很小，只做兩件事：轉送訊號、回收殭屍。

~~~mermaid
flowchart TB
  subgraph Host[主機]
    S[systemd PID 1] --> DK[dockerd / containerd]
    DK --> SH[containerd-shim]
  end
  subgraph Ctr[容器 PID namespace]
    T[tini 容器內 PID 1] --> APP[myapi PID 7]
  end
  SH --> T
~~~

所以：**在 VM 上，systemd 是 PID 1；在容器裡，你的程式（或 tini）是 PID 1。** Kubernetes 刪 Pod 時也是先 SIGTERM、等 `terminationGracePeriodSeconds`（預設 30 秒）、再 SIGKILL，跟 systemd 是同一套邏輯。

## 9. 雲端實務：cloud-init

你在 EC2 填的 **user data** 是怎麼跑起來的？答案是 **cloud-init**，它本身就是幾個 systemd unit：

1. 開機早期，cloud-init 從 **metadata 服務**（`169.254.169.254`，現在要用 IMDSv2 先拿 token）讀取設定。
2. 設定主機名、網路、注入你的 SSH 公鑰、擴大根分割區。
3. 最後階段執行你的 user data 腳本（例如安裝 Docker、拉映像、`systemctl enable --now myapi`）。

除錯時看 `/var/log/cloud-init-output.log`。這就是「機器開起來後自動變成我要的樣子」的底層。

## 10. 整理：一張表

| 階段 | 誰 | 在哪 | 主要工作 | 出事怎麼看 |
|---|---|---|---|---|
| 韌體 | BIOS/UEFI | 主機板 / VMM | 自我測試、找 bootloader、Secure Boot 驗章 | 序列主控台 |
| 載入器 | GRUB | ESP、`/boot` | 載入核心和 initramfs、傳命令列 | 序列主控台 |
| 核心 | vmlinuz | 記憶體 | 分頁、排程、驅動 | `dmesg` |
| 臨時根 | initramfs | 記憶體 | 載入模組、掛真正的根、`switch_root` | 救援 shell |
| PID 1 | systemd | 根檔案系統 | 依賴圖平行啟動、cgroup、日誌 | `journalctl -b`、`systemd-analyze` |
| 你的服務 | myapi | cgroup 裡 | 收請求 | `journalctl -u myapi` |

下一堂（第 81 堂）講**垃圾回收：Go 的並行標記清除 vs .NET 的世代式 GC**。你的服務跑起來之後，記憶體是怎麼被自動回收的、為什麼有時會「停頓」。

## 小測驗

1. 你把一個 Go 服務做成 Docker 映像，Dockerfile 最後一行是 `CMD /app/myapi`。每次 `docker stop` 都要剛好等 10 秒才結束，而且日誌裡看不到優雅關閉的訊息。(a) 為什麼？請用「PID 1」和「shell 形式」解釋。(b) 給出兩個修正方法。

2. 你寫了一個 `report.service`，裡面只有 `After=postgresql.service`，沒有其他依賴設定。開機後發現 report 服務起來了，PostgreSQL 卻沒有在跑。(a) 為什麼？(b) 要怎麼改？如果把 `After=` 拿掉、只留 `Requires=`，會有什麼風險？

3. 你把一台 EC2 從舊的 Xen 機型換到新的 Nitro 機型（磁碟改成 NVMe 介面），結果開不了機，序列主控台最後停在「找不到根裝置」並掉進一個簡單的 shell。(a) 這時卡在開機流程的哪一棒？(b) 最可能的原因是什麼？為什麼這個驅動不能「等掛好根目錄再載入」？

<details><summary>參考答案</summary>

1. **(a)** shell 形式的 `CMD /app/myapi` 實際上執行 `/bin/sh -c /app/myapi`，所以容器裡的 **PID 1 是 sh**，myapi 是它的子程序。`docker stop` 把 SIGTERM 送給 PID 1，sh 不會把訊號轉給子程序；而且 PID 1 沒有註冊處理函式的訊號會被核心忽略，所以什麼事都沒發生。Docker 等滿預設 10 秒後送 **SIGKILL**，myapi 被直接殺掉，當然沒有優雅關閉。**(b)** ① 改成 exec 形式 `CMD ["/app/myapi"]`，讓 myapi 自己當 PID 1，並在 Go 裡用 `signal.NotifyContext` 接 SIGTERM，呼叫 `http.Server.Shutdown`。② 用 `docker run --init` 或在映像裡用 **tini** 當 PID 1（例如 `ENTRYPOINT ["/sbin/tini", "--"]`），由它轉送訊號、回收殭屍。（若一定要用 shell 腳本啟動，最後一行用 `exec /app/myapi`，讓 myapi 取代 sh 成為 PID 1。）

2. **(a)** `After=` 只規定「**如果兩個都要啟動**，我排在它後面」，**不會**把 PostgreSQL 拉起來。PostgreSQL 沒被 enable、也沒人 Wants/Requires 它，就不會啟動。**(b)** 同時寫 `Requires=postgresql.service`（或比較寬鬆的 `Wants=`）和 `After=postgresql.service`：前者決定「要不要」，後者決定「誰先」。若只留 `Requires=` 沒有 `After=`，systemd 會**同時平行啟動**兩者，report 可能比資料庫先就緒，一連線就失敗。（另外，After 只等到對方「啟動完成」的訊號，資料庫真的能接連線可能還要一點時間，所以程式本身也要有重試，就像第 77 堂講的。）

3. **(a)** 卡在 **initramfs** 這一棒：核心已經起來了，initramfs 的 `/init` 找不到 `root=` 指定的磁碟，所以無法 `switch_root`，掉進 initramfs 的救援 shell（例如 dracut 或 busybox shell）。**(b)** initramfs 裡**沒有 NVMe 驅動**（`nvme` 模組；新機型網路還需要 ENA）。這是雞生蛋：驅動模組放在根檔案系統的 `/lib/modules/`，但不先載入 NVMe 驅動就讀不到那顆磁碟，自然拿不到模組，所以必須事先打包進 initramfs（或編進核心）。修法：用舊機型開機，確認並重建 initramfs 讓它包含 nvme/ena（例如 `dracut -f` 或 `update-initramfs -u`），同時注意 `/etc/fstab` 用 UUID 而不是 `/dev/xvda1` 這種會隨介面改變的裝置名稱。

</details>
