# 第 79 堂：虛擬化（hypervisor、KVM、Firecracker microVM）

> 位置：**進階主題第四組的第一堂**，屬於「作業系統」最底層，也是整個雲端的地基。前面學過的東西這裡都會用到：使用者態/核心態（第 3 堂）、虛擬記憶體與 TLB（第 4 堂）、CPU 排程（第 2 堂）、容器的 namespace/cgroup（第 12 堂）。這堂回答一個問題：**你在 AWS 開的一台 EC2、或者一次 Lambda 呼叫，底下的「機器」到底是怎麼假出來的？**

## 0. 先公布第 78 堂測驗答案（重點版）

1. **(a)** delta 是 15、15、15、16、14，delta-of-delta 從第 3 個樣本起是 0、0、1、-2。兩個 0 各 1 bit；**1 和 -2** 各要 9 bits（前綴 `10` + 7 bits），最占位元。**(b)** 數值第 2～5 個和前一個一樣，XOR = 0，各 **1 bit**；最後的 8.0 和 7.0 位元不同，XOR 不是 0，要寫前導 0 數、有效長度和有效位元，十幾個 bits。
2. **(a)** 每個標籤組合約 13 條 series（11 個 bucket + `_sum` + `_count`），最壞 4 × 50,000 × 20,000 × 13 ≈ **520 億條**；就算只出現極小比例也有幾百萬條。**(b)** 重啟要**重播 WAL** 重建 head，series 越多越久，還可能再 OOM。**(c)** `path` 改用路由模板（`/orders/:id`）、拿掉 `user_id`，約剩一千多條；要追到使用者就用 **trace + exemplar**（第 67 堂），或寫進 log。
3. **(a)** 本機儲存沒有複寫、磁碟壞就全沒；查一年要解壓海量原始樣本很慢；3 台各自獨立，無法跨叢集查。**(b)** Prometheus 只留幾天 + **Thanos sidecar 上傳 block 到 S3** + Store Gateway + Querier 合併去重 + Compactor **降採樣**（5 分鐘、1 小時）；查一年用 1 小時解析度，一條 series 只有約 8,760 點，所以快。記得加 `external_labels` 區分叢集。（或用 remote write 推到 Mimir / Managed Prometheus。）

---

## 1. 虛擬化要解決什麼？和容器差在哪？

一台實體伺服器有 64 核、512 GB 記憶體，但一個客戶只要 2 核 4 GB。雲端廠商要把它切給幾十個**互不信任**的客戶，而且每個客戶都覺得「我有一台完整的電腦」：自己的核心、自己的 `root`、能自己裝 Linux 或 Windows。

第 12 堂說過，**容器**只是「一個被 namespace 圈起來、被 cgroup 限量的普通行程」，**所有容器共用同一顆 Linux 核心**。這很輕，但有兩個限制：

- 不能跑別的核心（Linux 主機上不能直接跑 Windows 容器核心）。
- 隔離邊界是**整個 Linux 系統呼叫介面**（三百多個 syscall）。核心只要有一個漏洞，容器就可能逃出來碰到鄰居。

**虛擬機（VM）**則是假造一整台「硬體」：假的 CPU、假的記憶體、假的網卡和磁碟。客體（guest）在上面跑自己的完整核心。隔離邊界變成「虛擬硬體介面」，窄很多。

~~~mermaid
flowchart TB
  subgraph CT["容器"]
    A1[App A] --> K1[共用的 Linux 核心]
    A2[App B] --> K1
    K1 --> H1[硬體]
  end
  subgraph VMS["虛擬機"]
    B1[App A] --> G1[Guest 核心 A]
    B2[App B] --> G2[Guest 核心 B]
    G1 --> HV[Hypervisor]
    G2 --> HV
    HV --> H2[硬體]
  end
~~~

負責假造硬體、把實體資源分給多台 VM 的那層軟體就叫 **hypervisor**（也叫 VMM，Virtual Machine Monitor）。

## 2. CPU 虛擬化：讓客體核心「以為」自己是老大

### 2.1 Trap-and-emulate

客體核心會執行特權指令，例如改分頁表基底（`CR3`）、關中斷、讀寫硬體埠。如果真的讓它在實體 CPU 上這樣做，它就會搶走整台機器。

經典做法（Popek 與 Goldberg 在 1974 年整理的條件）是 **trap-and-emulate**：

1. 讓客體核心跑在**較低特權**。
2. 它一執行特權指令，CPU 就**陷入（trap）** 到 hypervisor。
3. hypervisor 檢查、**模擬**這條指令的效果（例如只改這台 VM 的「虛擬 CR3」），再回到客體。

就像第 3 堂的系統呼叫：使用者程式想做特權的事，就陷入核心；這裡是**客體核心**陷入 **hypervisor**，多了一層。

### 2.2 x86 的麻煩，以及三種解法

老 x86 有些「敏感但不會 trap」的指令（例如 `POPF` 在低特權下會**默默忽略**中斷旗標，不會陷入），trap-and-emulate 直接失效。歷史上出現三種解法：

| 解法 | 代表 | 做法 | 缺點 |
|---|---|---|---|
| 二進位轉譯 | 早期 VMware | 執行前掃描客體核心的機器碼，把麻煩指令改寫成呼叫 hypervisor | 複雜、有開銷 |
| 半虛擬化（paravirtualization） | 早期 Xen | **改客體核心原始碼**，主動呼叫 hypervisor（hypercall）而不是執行特權指令 | 要改 OS，Windows 很難 |
| 硬體輔助虛擬化 | Intel VT-x、AMD-V | CPU 多一個模式，從硬體層支援 trap | 今天的主流 |

### 2.3 VT-x：root 模式與 non-root 模式

VT-x 讓 CPU 多了兩個「世界」：

- **VMX root mode**：hypervisor 住這裡。
- **VMX non-root mode**：客體住這裡。客體在 non-root 裡**也有自己的 ring 0 和 ring 3**，所以客體核心跑在 ring 0 不用改任何程式。

當客體做了某些事（執行 `CPUID`、存取 I/O 埠、碰到 EPT 違規、外部中斷進來……），CPU 會自動 **VM exit** 跳回 root mode 給 hypervisor 處理；處理完用 `VMRESUME` 做 **VM entry** 回去。每台 vCPU 的狀態存在一塊叫 **VMCS** 的記憶體結構裡，像是硬體幫你做的「行程控制區塊」（第 1 堂的 PCB）。

> 效能關鍵：**VM exit 很貴**（要存取整組暫存器狀態、可能污染 cache 和 TLB）。下面講的記憶體和 I/O 虛擬化，本質上都是在想辦法**少 exit**。

## 3. 記憶體虛擬化：多一層位址翻譯

第 4 堂說過，一般行程的位址是「虛擬位址 → 實體位址」。VM 裡多了一層：

- **GVA**（Guest Virtual Address）：客體裡的程式看到的位址
- **GPA**（Guest Physical Address）：客體核心**以為**的實體位址
- **HPA**（Host Physical Address）：真正的 RAM 位址

~~~mermaid
flowchart LR
  GVA["GVA（客體程式）"] -- "客體分頁表（客體核心管）" --> GPA["GPA（客體以為的實體位址）"]
  GPA -- "EPT / NPT（hypervisor 管）" --> HPA["HPA（真正的 RAM）"]
~~~

兩種做法：

- **Shadow page table（舊）**：hypervisor 偷偷維護一張「GVA → HPA」的影子表給 CPU 用。客體每次改自己的分頁表都要 trap 讓 hypervisor 同步，VM exit 超多。
- **EPT（Intel）/ NPT（AMD）（今日主流）**：CPU 硬體直接支援**兩層翻譯**，客體自由改自己的分頁表，不用 exit。

代價：TLB miss 時硬體要走「二維」page walk。4 層客體分頁表的每一層位址都是 GPA，都要再走 4 層 EPT，最壞要 **4×4 + 4 + 4 = 24 次記憶體存取**（一般行程只要 4 次）。所以：

- **TLB 命中率變得超重要**，這也是 VM 上常開 **huge pages**（2 MB / 1 GB 頁）的原因：頁越大，需要的 TLB 項目越少、page walk 層數越少。
- **VPID/ASID** 讓 TLB 項目標上「這是哪台 VM 的」，切換 VM 時不用整個清空 TLB。

## 4. I/O 虛擬化：網卡、磁碟怎麼假？

這是最容易慢的地方，三種做法從慢到快：

1. **完全模擬**：hypervisor（通常是 QEMU）假裝成一張真實存在的老網卡（例如 Intel e1000）。客體用原本的驅動寫硬體暫存器，**每寫一次就 VM exit**，送一個封包可能 exit 好幾次。相容性最好，效能最差。
2. **virtio（半虛擬化 I/O）**：客體裝一個「知道自己在 VM 裡」的驅動。客體和 hypervisor 之間共用一塊記憶體叫 **virtqueue**（環狀緩衝區，概念像第 7 堂 io_uring 的 SQ/CQ ring）。客體一次放很多個請求進 ring，再「按一次門鈴」（一次 exit）通知 hypervisor 批次處理。exit 次數大減。Linux 的 `virtio_net`、`virtio_blk` 就是這個。
3. **裝置直通（VFIO、SR-IOV）**：把一張實體網卡（或 SR-IOV 切出來的「虛擬功能」VF）**直接分給 VM**，客體驅動直接對硬體做 DMA，hypervisor 幾乎不介入；IOMMU 負責保證這個 VM 只能 DMA 到自己的記憶體。最快，但 VM 比較難熱遷移。

## 5. Type 1、Type 2 與 KVM

| 類型 | 說明 | 例子 |
|---|---|---|
| Type 1（bare-metal） | hypervisor 直接跑在硬體上 | VMware ESXi、Xen、Hyper-V |
| Type 2（hosted） | hypervisor 是主機 OS 上的一個應用程式 | VirtualBox、VMware Workstation |

**KVM** 介於兩者之間，很聰明：它是 Linux 的一個**核心模組**，把 Linux 本身變成 hypervisor。

- KVM 在核心裡負責 CPU 和記憶體虛擬化（VT-x、EPT）。
- 使用者態的程式（傳統上是 **QEMU**）負責「假裝置」：模擬網卡、磁碟、BIOS。
- 介面是一個裝置檔 **`/dev/kvm`**，用 `ioctl` 操作。
- 重點：**每顆 vCPU 就是主機上的一條普通 Linux 執行緒**。所以 vCPU 由 CFS 排程（第 2 堂）、可以用 cgroup 限量（第 12 堂）、可以用 `top` 看到。Linux 已有的排程、記憶體管理、驅動全部白撿。

~~~mermaid
sequenceDiagram
  participant V as VMM 行程（QEMU / Firecracker）
  participant K as KVM（Linux 核心）
  participant C as CPU（non-root mode）
  V->>K: ioctl(KVM_RUN)
  K->>C: VM entry
  C-->>C: 客體程式碼原生速度執行
  C->>K: VM exit（例如寫 I/O 埠）
  K->>K: 能自己處理的就處理（例如 EPT 缺頁）
  K-->>V: KVM_RUN 回傳，exit_reason = KVM_EXIT_IO
  V->>V: 模擬裝置（例如把資料寫到 tap 網卡）
  V->>K: 再呼叫 ioctl(KVM_RUN)
~~~

### 小例子：一個 VMM 的骨架（Go 風格虛擬碼）

真實的 VMM 骨架就是這麼簡單，ioctl 名稱都是真的：

~~~go
kvm := open("/dev/kvm")
vm  := ioctl(kvm, KVM_CREATE_VM)             // 建立一台 VM
mem := mmap(512 << 20)                        // 在主機配 512MB 當客體 RAM
ioctl(vm, KVM_SET_USER_MEMORY_REGION, mem)    // 告訴 KVM：GPA 0 開始對應這塊
cpu := ioctl(vm, KVM_CREATE_VCPU, 0)          // 建立 vCPU 0
run := mmap(cpu)                              // 共享的 kvm_run 結構，放 exit 原因
loadKernel(mem, "vmlinux")                    // 把客體核心載入記憶體、設好暫存器

for {                                         // 這個迴圈跑在一條 goroutine / OS 執行緒上
    ioctl(cpu, KVM_RUN)                       // 進入客體，直到 VM exit
    switch run.exit_reason {
    case KVM_EXIT_IO:   emulatePort(run)      // 例如序列埠輸出 → 印到 stdout
    case KVM_EXIT_MMIO: emulateMMIO(run)      // 例如 virtio 裝置的門鈴
    case KVM_EXIT_HLT:  return                // 客體關機
    }
}
~~~

你可以把它想成一個**事件迴圈**：客體跑到需要幫忙時才回來，VMM 處理完再丟回去。

## 6. Firecracker：為 serverless 生的 microVM

AWS Lambda 每天要啟動海量的短命函式，而且同一台主機上跑的是**不同客戶**的程式碼。選擇是：

- 用容器：快，但多租戶只靠共用核心隔離，風險太高。
- 用傳統 QEMU VM：安全，但 QEMU 要模擬一大堆裝置（USB、VGA、各種老硬體），程式碼龐大、開機慢、記憶體開銷大。

AWS 的答案是 **Firecracker**（2018 年開源，Rust 寫的），一個**極簡的 KVM VMM**，用來取代 QEMU：

- **只提供極少裝置**：virtio-net、virtio-block、vsock、序列埠，以及一個只用來重開機的極簡鍵盤控制器。沒有 BIOS、沒有 USB、沒有顯示卡、沒有 PCI 列舉，直接載入 Linux 核心開機。
- 官方數字：開機最快約 **125 ms**，每台 microVM 的記憶體開銷**小於 5 MiB**，單機每秒可建立大量 microVM。
- **縱深防禦**：Firecracker 行程本身再用 **jailer** 關起來：chroot、namespace、cgroup、**seccomp** 只允許少數 syscall。也就是「VM 隔離 + 容器隔離」雙層。就算有人從客體打穿 Firecracker，看到的也是一個被層層限制的行程。
- **快照還原**：把一台已經開好機、載好執行環境的 microVM 存成快照，下次直接從快照還原，冷啟動更快。

用到它的地方：**AWS Lambda、AWS Fargate**，還有 Fly.io 等平台。

### 幾種「安全容器」比較

| 方案 | 隔離方式 | 特點 |
|---|---|---|
| Docker（runc） | 共用核心，namespace + cgroup | 最輕最快，多租戶隔離最弱 |
| gVisor（Google） | 使用者態的「假核心」攔截 syscall | 不用 VM，但部分 syscall 慢、相容性有限 |
| Kata Containers | 每個 Pod 一台輕量 VM（可用 QEMU 或 Firecracker） | 介面跟容器一樣（OCI），隔離是 VM 級 |
| Firecracker | 極簡 microVM + jailer | 為 serverless 的密度與冷啟動最佳化 |

## 7. 連結你的日常

- **你的 MacBook 跑 Docker**：macOS 沒有 Linux 核心，所以 Docker Desktop 其實是在背後開一台**輕量 Linux VM**（透過 Apple 的 Virtualization framework），容器都跑在那台 VM 裡。這就是為什麼 Mac 上綁定掛載（bind mount）檔案 I/O 比較慢：檔案要穿過 VM 邊界。
- **EC2 與 Nitro**：AWS 現代 EC2 用的是 **Nitro**，hypervisor 本身基於 KVM 的核心元件、做得很薄，網路（ENA）和 EBS 儲存則**卸載到專用的 Nitro 卡**上（硬體版的 virtio / SR-IOV），所以 VM 幾乎拿得到裸機效能。
- **Steal time**：在 VM 裡用 `top` 看到 `%st`（或 `vmstat` 的 `st` 欄），代表「我的 vCPU 想跑，但 hypervisor 把實體 CPU 給了別人」的時間比例。這是 **noisy neighbor** 或 **CPU 額度用完**（例如 t3 這種可爆發型機器）的訊號。你的 Go / C# 服務 CPU 看起來不高、延遲卻飆高時，記得看這一欄。
- **巢狀虛擬化**：在雲端 VM 裡再開 VM（例如在 EC2 上跑 Firecracker），需要 CPU 支援巢狀 VT-x，否則只能用 bare-metal 機型（`.metal`）。這也是為什麼自架 Firecracker 常常需要 metal 或支援巢狀虛擬化的機型。

## 8. 一句話總結

- Hypervisor 用 **trap-and-emulate**（今日靠 VT-x/AMD-V 硬體）讓客體核心以為自己掌控整台機器。
- 記憶體靠 **EPT/NPT** 兩層翻譯，代價是 TLB miss 更貴，所以 huge pages 很重要。
- I/O 從完全模擬 → **virtio** 共享 ring → **直通/SR-IOV**，核心精神都是**減少 VM exit**。
- **KVM** 把 Linux 變成 hypervisor，vCPU 就是一條執行緒；**Firecracker** 是極簡 VMM，用 VM 級隔離換到接近容器的啟動速度，撐起 Lambda。

下一堂（第 80 堂）：**Linux 開機流程與 systemd**：從按下電源到你的 Go 服務被 systemd 拉起來，中間發生了什麼（剛好接上今天 Firecracker「直接載入核心開機」的話題）。

## 小測驗

1. 你在一台 AWS `t3.medium` 上跑 Go API，Grafana 顯示 p99 延遲從 50 ms 飆到 800 ms，但 VM 內 `top` 看到 `%us` 只有 20%，`%st` 卻有 40%。(a) `%st` 代表什麼？為什麼 CPU「看起來不忙」延遲還是很高？(b) 在 t3 這種機型上最可能的原因是什麼？你會怎麼處理？

2. 某 SaaS 想讓客戶上傳任意程式碼來執行（像 Lambda）。同事說：「直接每個客戶開一個 Docker 容器就好，反正有 namespace 和 cgroup。」(a) 從「攻擊面」的角度說明為什麼多租戶時這樣不夠安全？(b) Firecracker 為什麼能同時做到「VM 級隔離」又「啟動夠快」？至少說出兩個原因。

3. (a) 客體程式存取一個位址發生 TLB miss，在 EPT 下、客體與 EPT 都是 4 層分頁時，最壞要幾次記憶體存取？為什麼？開 huge pages 為什麼有幫助？(b) 為什麼客體用 virtio-net 驅動通常比模擬 Intel e1000 網卡快很多？用「VM exit」解釋。

<details><summary>參考答案</summary>

1. **(a)** `%st`（steal time）是「vCPU 已經準備好要跑，但 hypervisor 把實體 CPU 分給別的 VM 或限流」而被偷走的時間比例。你的 goroutine 排隊等 CPU 卻拿不到，從 VM 內部看 `%us` 不高，因為那段時間 vCPU 根本沒在跑；請求只好排隊，延遲就爆了。**(b)** t3 是**可爆發型（burstable）**機型，靠 **CPU credits**：平常低於基準線時累積，超過時消耗；credits 用完就被壓到基準效能（標準模式），表現就是大量 steal time。（也可能是 noisy neighbor，但 t3 上最常見的是 credits 用完。）處理：在 CloudWatch 看 `CPUCreditBalance` 確認；短期開 **unlimited 模式**（超用另外收費）；長期改用固定效能機型（m 系列、c 系列）或水平擴展；同時檢查程式有沒有不必要的 CPU 熱點（第 76 堂的火焰圖）。

2. **(a)** 容器共用主機核心，隔離邊界是整個 Linux syscall 介面（三百多個 syscall，加上 /proc、/sys、各種檔案系統和驅動）。只要核心有一個可被利用的漏洞（歷史上有過不少容器逃逸 CVE），惡意客戶就可能拿到主機權限，看到其他客戶的資料。多租戶跑**不受信任的程式碼**時，這個邊界太寬。**(b)** ① **極簡裝置模型**：只有 virtio-net、virtio-block、vsock、序列埠，沒有 BIOS、PCI 列舉、USB、顯示卡，直接載入核心開機，開機路徑很短（官方約 125 ms），程式碼小、攻擊面也小。② **記憶體開銷小**（每台小於 5 MiB），單機能塞很多台。③ **快照還原**可以跳過開機和執行環境初始化。④ 安全上再加 **jailer**（chroot、namespace、cgroup、seccomp）做第二層防護，所以快不用拿安全換。

3. **(a)** 最壞 **24 次**。客體 4 層分頁表的每一層表本身的位址都是 GPA，讀它之前要先走 4 層 EPT 翻成 HPA（4 × 4 = 16 次），再加上讀客體每一層表項本身（4 次），最後拿到的資料 GPA 還要再走一次 4 層 EPT（4 次）：16 + 4 + 4 = 24。Huge pages（2 MB / 1 GB）讓客體和 EPT 的分頁層數變少、page walk 變短，而且一個 TLB 項目能涵蓋更大範圍，TLB miss 本身也變少。**(b)** 模擬 e1000 時，客體驅動以為在操作真硬體，每次讀寫網卡暫存器（MMIO / I/O 埠）都會觸發 **VM exit**，送一個封包可能就 exit 好幾次，每次 exit 都很貴。virtio-net 的客體驅動知道自己在 VM 裡，把多個封包描述放進共享記憶體的 **virtqueue** ring，再「按一次門鈴」通知 hypervisor（一次 exit，甚至可以用輪詢或事件抑制省掉），hypervisor 批次處理，exit 次數大幅減少，效能就上來了。

</details>
