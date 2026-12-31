# 第 119 堂：作業系統實作導讀：讀 xv6（開機、分頁表、context switch、系統呼叫路徑）

> **整體架構定位**：這是進階第十組（115～120）的第五堂，回到**作業系統**的最底層。前面第 1～12 堂講的是「概念」，這堂帶你去看這些概念在一個真的、能開機的核心裡，到底是哪幾行 C 和組合語言。下一堂（第 120 堂）是系統設計總複習。

## 一、xv6 是什麼？為什麼讀它

xv6 是 MIT 為作業系統課（6.S081 / 6.1810）寫的教學用核心，重新實作 1970 年代的 Unix v6，現在跑在 **RISC-V** 上（原始碼：`github.com/mit-pdos/xv6-riscv`）。

- **小**：整個核心只有幾千行 C，週末讀得完；Linux 是上千萬行。
- **真**：有行程、分頁、檔案系統、shell、多核心 spinlock，可以在 QEMU 上開機。
- **對照 Linux**：機制一樣（trap、page table、scheduler），只是 Linux 多了大量優化和驅動。

讀 xv6 的價值在於：以後看到 `strace` 輸出、Go runtime 的 goroutine 切換、Docker 的 namespace，你會知道它們底下踩的是什麼。

### 自己跑起來（用你熟的 Docker）

```bash
docker run -it --rm -v "$PWD":/work -w /work ubuntu:24.04 bash
apt update && apt install -y git build-essential gcc-riscv64-linux-gnu qemu-system-misc
git clone https://github.com/mit-pdos/xv6-riscv && cd xv6-riscv
make qemu          # 看到 "init: starting sh" 和 $ 提示符就成功了
# 離開 QEMU：Ctrl-a 然後按 x
```

進去後可以打 `ls`、`cat README`、`echo hi > a`，這是一個完整的小 Unix。

### 建議閱讀地圖

| 檔案 | 內容 | 對應前面哪堂 |
|---|---|---|
| `kernel/entry.S`、`start.c`、`main.c` | 開機 | 第 3 堂（特權等級） |
| `kernel/vm.c`、`kalloc.c`、`riscv.h` | 分頁表、實體頁配置 | 第 4、5 堂 |
| `kernel/proc.c`、`swtch.S` | 行程、排程、context switch | 第 1、2 堂 |
| `kernel/trampoline.S`、`trap.c`、`syscall.c` | trap 與系統呼叫 | 第 3 堂 |
| `kernel/spinlock.c` | 多核心鎖 | 第 8、11 堂 |
| `kernel/bio.c`、`log.c`、`fs.c` | buffer cache、日誌、檔案系統 | 第 6、26 堂 |

## 二、開機：從通電到第一個 shell

RISC-V 有三種特權模式：**M-mode**（machine，最高，韌體用）、**S-mode**（supervisor，核心）、**U-mode**（user）。開機就是一路「降級」到正確的位置。

```mermaid
flowchart TD
  A["QEMU 把 kernel 載入 0x80000000<br/>每顆 CPU 從這裡開始執行"] --> B["entry.S<br/>為每顆 CPU 設好堆疊 stack0"]
  B --> C["start.c（M-mode）<br/>設定 mstatus.MPP = S、mepc = main<br/>把中斷/例外委派給 S-mode、設定時鐘"]
  C -->|mret| D["main.c（S-mode）"]
  D --> E["CPU 0：kinit 實體頁配置器<br/>kvminit 建核心分頁表、kvminithart 開分頁<br/>procinit、trapinit、binit、iinit…"]
  E --> F["userinit：建立第一個行程<br/>跑 initcode → exec('/init')"]
  F --> G["/init fork + exec('sh')"]
  D --> H["其他 CPU：等 CPU 0 初始化完<br/>只開自己的分頁和中斷"]
  E --> I["每顆 CPU 最後都進 scheduler() 永不返回"]
```

重點觀察：

- `start()` 用的技巧很漂亮：它**假裝**自己是從 S-mode trap 上來的，把「返回位址」設成 `main`、「返回後的模式」設成 S，然後執行 `mret`，CPU 就「返回」到 S-mode 的 `main`。降低權限永遠是用「返回」指令做的。
- `main()` 的最後一行是 `scheduler()`，它是一個無限迴圈。之後核心不再有「主程式」，只剩**排程器 + 被中斷/系統呼叫喚醒的程式碼**。這就是 Go runtime 每個 M 最後都進 `schedule()` 迴圈的原型（第 51 堂）。

## 三、分頁表：Sv39 三層樹

xv6 用 RISC-V 的 **Sv39**：虛擬位址用 39 個位元，頁大小 4 KB。

```
 38        30 29        21 20        12 11          0
+------------+------------+------------+-------------+
|  L2 (9b)   |  L1 (9b)   |  L0 (9b)   | offset (12b)|
+------------+------------+------------+-------------+
```

- 每一層分頁表剛好是一個 4 KB 頁，裡面有 **512 個 PTE**（每個 8 bytes，2⁹ = 512）。
- PTE = 44 位元的實體頁號（PPN）+ 旗標：**V**（有效）、**R/W/X**（讀/寫/執行）、**U**（使用者可存取）。
- `satp` 暫存器存最上層表的實體位址。切換行程時換 `satp`，整個位址空間就換掉了（第 4 堂）。

為什麼要三層？如果只用一層，2²⁷ 個 PTE × 8 bytes = **1 GB**，每個行程一張根本放不下。多層樹只為「真的有用到」的區域配置中間節點，稀疏的位址空間就很省。

核心的查表函式 `walk()`（vm.c）就是硬體 MMU 的軟體版：

```c
// 簡化自 kernel/vm.c
pte_t *walk(pagetable_t pagetable, uint64 va, int alloc) {
  for (int level = 2; level > 0; level--) {
    pte_t *pte = &pagetable[PX(level, va)];   // 取出這一層的 9 位元索引
    if (*pte & PTE_V) {
      pagetable = (pagetable_t)PTE2PA(*pte);  // 往下一層走
    } else {
      if (!alloc || (pagetable = (pde_t*)kalloc()) == 0) return 0;
      memset(pagetable, 0, PGSIZE);           // 需要時才配置中間節點
      *pte = PA2PTE(pagetable) | PTE_V;
    }
  }
  return &pagetable[PX(0, va)];               // 最底層的 PTE
}
```

### 位址空間長怎樣

```
使用者行程（每個行程一張表）          核心（全部共用一張表）
MAXVA ┌──────────────┐               ┌──────────────┐
      │ trampoline   │ ← 同一個實體頁 → │ trampoline   │
      │ trapframe    │               │ 各行程核心堆疊 │（中間夾 guard page）
      │   ...        │               │   ...        │
      │ heap (sbrk)  │               │ RAM 直接對映  │ 0x80000000 起
      │ stack        │               │ PLIC/UART/    │
      │ guard page   │               │ virtio (MMIO) │（第 114 堂）
      │ data / text  │               │              │
   0  └──────────────┘               └──────────────┘
```

- 核心把整個 RAM **恆等對映**（虛擬位址 = 實體位址），所以核心拿到實體位址可以直接用。
- **guard page**：stack 下面放一頁沒有 V 旗標的頁，堆疊溢位時會立刻 page fault，而不是默默蓋掉別的資料。Go 的 goroutine 堆疊則改用「函式開頭檢查堆疊夠不夠，不夠就搬到更大的堆疊」。
- 實體頁配置器 `kalloc.c` 只有一條 free list：每個空閒頁的開頭存「下一個空閒頁」的指標。`kfree` 會先把整頁填滿垃圾值，讓 use-after-free 早點爆出來。這是第 5 堂配置器最原始的樣子。

## 四、Context switch：swtch.S 只有 29 道指令

xv6 的行程狀態：`UNUSED → USED → RUNNABLE ⇄ RUNNING → SLEEPING / ZOMBIE`（第 1 堂的狀態圖，真的就是 proc.c 裡的一個 enum）。

切換流程不是「行程 A 直接跳到行程 B」，而是**一定經過每顆 CPU 自己的排程器執行緒**：

```mermaid
sequenceDiagram
  participant A as 行程 A（核心態）
  participant S as CPU 的 scheduler()
  participant B as 行程 B（核心態）
  Note over A: 時鐘中斷 → usertrap → yield()
  A->>A: acquire(&p->lock)，state = RUNNABLE
  A->>S: sched() → swtch(&A->context, &cpu->context)
  Note over S: 從上次 swtch 返回的地方繼續
  S->>S: release(A->lock)，迴圈找下一個 RUNNABLE
  S->>S: acquire(B->lock)，state = RUNNING
  S->>B: swtch(&cpu->context, &B->context)
  Note over B: 從 B 上次呼叫 swtch 的地方「返回」
  B->>B: release(&p->lock)，回到使用者態
```

`swtch` 本身非常短：

```asm
# kernel/swtch.S（節錄）
swtch:                # a0 = &old->context, a1 = &new->context
    sd ra, 0(a0)      # 存舊的返回位址
    sd sp, 8(a0)      # 存舊的堆疊指標
    sd s0, 16(a0)     # ... s0 ~ s11
    ...
    ld ra, 0(a1)      # 載入新的返回位址
    ld sp, 8(a1)      # 換成新的堆疊
    ld s0, 16(a1)
    ...
    ret               # 跳到 ra：也就是「新行程上次呼叫 swtch 之後的那一行」
```

三個值得想清楚的點：

1. **只存 14 個暫存器**（ra、sp、s0～s11）。因為 `swtch` 是一個普通的 C 函式呼叫，依照呼叫慣例，caller-saved 暫存器（t0～t6、a0～a7）呼叫者自己會存在堆疊上，只需要存 callee-saved 的。**換了 sp 就等於換了整個呼叫堆疊**，之後的 `ret` 自然回到另一個執行緒。
2. **使用者暫存器不在這裡存**。使用者態的 32 個暫存器在 trap 進核心時就存進 `trapframe` 了（下一節）。所以一次完整的切換是：使用者態 →（trap 存 trapframe）→ 核心態 →（swtch 存 context）→ 排程器 → 另一個行程。
3. **鎖跨越了 swtch**：`p->lock` 在 A 的 `yield()` 裡拿，卻在排程器裡放。這是因為「狀態改成 RUNNABLE」和「真的停下來」之間不能讓別的 CPU 插進來把 A 撿去跑，否則同一個行程會在兩顆 CPU 上用同一個核心堆疊（第 8 堂的臨界區，這裡是用最極端的方式實現）。

**對照你熟的東西**：Go 的 goroutine 切換（`gogo`、`mcall`）做的事幾乎一樣：存 sp、pc 和少數暫存器，換堆疊，跳過去。差別是它完全在使用者態、不換分頁表，所以比 OS 執行緒切換便宜很多（第 51 堂）。C# 的 `await` 更進一步，連堆疊都不換，而是把區域變數搬進一個狀態機物件（第 52 堂）。

## 五、系統呼叫路徑：一次 write() 的完整旅程

使用者程式呼叫 `write(1, "hi\n", 3)`，到底發生什麼：

```mermaid
flowchart TD
  U1["user/usys.S（由 usys.pl 產生）<br/>li a7, SYS_write<br/>ecall"] -->|"硬體：切到 S-mode<br/>sepc = 使用者 pc、scause = 8<br/>跳到 stvec"| T1
  T1["trampoline.S: uservec<br/>把 32 個使用者暫存器存進 trapframe<br/>從 trapframe 載入核心 sp、核心 satp<br/>切換分頁表 + sfence.vma"] --> T2
  T2["trap.c: usertrap()<br/>stvec 改指向 kernelvec<br/>trapframe->epc = sepc<br/>scause==8 → epc += 4，開中斷"] --> T3
  T3["syscall.c: syscall()<br/>num = trapframe->a7<br/>trapframe->a0 = syscalls[num]()"] --> T4
  T4["sysfile.c: sys_write()<br/>argfd / argaddr / argint 取參數<br/>filewrite → copyin 從使用者記憶體複製"] --> R1
  R1["usertrapret()：stvec 改回 uservec<br/>把核心 satp、sp 填回 trapframe"] --> R2
  R2["trampoline.S: userret<br/>切回使用者分頁表<br/>從 trapframe 還原 32 個暫存器<br/>sret"] --> U2["回到使用者程式 ecall 的下一行<br/>a0 = 寫入的位元組數"]
```

逐一拆解幾個「為什麼」：

- **為什麼要 trampoline（跳板頁）？** `uservec` 執行到一半要把 `satp` 從使用者分頁表換成核心分頁表。換掉的瞬間，下一道指令的位址會用**新的**分頁表翻譯。所以這段程式碼必須在兩張表裡對映在**同一個虛擬位址**（MAXVA 最上面一頁），換表前後都能繼續執行。
- **為什麼 `epc += 4`？** `sepc` 存的是 `ecall` 本身的位址。如果原樣返回，又會再執行一次 `ecall`，變成無限系統呼叫。RISC-V 指令是 4 bytes，加 4 就是下一道指令。（page fault 則**不**加 4，因為要重新執行出錯的那道指令，第 5 堂。）
- **為什麼要 `copyin`，不直接讀 `buf`？** 在 xv6 裡，核心和使用者用**不同的分頁表**，使用者傳進來的指標在核心分頁表裡沒有意義。`copyin` 用 `walkaddr` 查**使用者的**分頁表，把虛擬位址翻成實體位址再複製，順便檢查 PTE_U，防止使用者傳一個核心位址進來偷讀資料。Linux 的 `copy_from_user` 也是同樣的安全邊界，只是 Linux 把核心對映在每個行程的上半部，不用自己查表。
- **回傳值怎麼回去？** 寫進 `trapframe->a0`，`userret` 還原暫存器時 a0 就成了使用者看到的回傳值。Go 的 `syscall.Syscall` 或 C# P/Invoke 到 libc，最後都走到這種「把號碼放進暫存器、執行陷入指令」的形式（x86-64 是 `syscall` 指令，號碼放在 rax）。

### 跟 strace 連起來

在 Linux 上跑 `strace -c dotnet run` 或 `strace -f ./mygoapp`，每一行輸出都是一次「ecall → trap → syscall 表查號 → 返回」。第 3 堂說「系統呼叫比函式呼叫貴」，貴在哪裡現在看得很清楚：存 32 個暫存器、換分頁表（可能刷 TLB）、跑一堆檢查、再全部還原。這也是 io_uring（第 7 堂）要用共享佇列**批次**送請求、減少陷入次數的原因。

## 六、fork 與 exec：最小的行程生命週期

- `fork()`（proc.c）：配置新的 proc、用 `uvmcopy` **整份複製**父行程的記憶體、複製 trapframe，然後把子行程的 `trapframe->a0` 設成 0。所以同一行程式碼，父行程拿到子行程 PID，子行程拿到 0。
- xv6 **沒有** copy-on-write，每次 fork 都真的複製。把它改成 COW 正是 MIT 課程的作業之一：fork 時把兩邊的 PTE 都改成唯讀、共用實體頁，寫入觸發 page fault 時才複製（第 5 堂）。Linux 和 Docker 讓 fork 和啟動容器很快，靠的就是這個。
- `exec()`（exec.c）：建一張**全新**的分頁表，讀 ELF 檔把各段載入，在新 stack 上排好 argv，最後換掉舊的分頁表。這就是為什麼 exec 成功就「不會返回」：舊的程式碼已經不存在了。
- 行程結束變成 **ZOMBIE**，等父行程 `wait()` 收屍才真正釋放。在容器裡 PID 1 不收屍，就會累積殭屍行程，所以 Docker 有 `--init`（tini）選項（第 12 堂）。

## 七、怎麼讀最有效率

1. 先讀 MIT 的 **xv6 book**（免費 PDF，約 100 頁），每章對應一組檔案。
2. 一次只追一條路徑：例如今天只追「`ls` 按下 Enter 到結果印出來」，用 `grep` 跳檔案。
3. 用 `make qemu-gdb` 加 `gdb-multiarch` 下中斷點，例如 `b syscall`、`b swtch`，看暫存器怎麼變。
4. 做課程作業：加一個系統呼叫（`trace`）、lazy allocation、COW fork、多執行緒排程，每個作業都只要改幾十行，但會逼你真正搞懂。

## 八、重點整理

- **開機**：M-mode 的 `start()` 用 `mret`「返回」降到 S-mode 的 `main()`；初始化完成後每顆 CPU 都進入 `scheduler()` 無限迴圈。
- **分頁表**：Sv39 三層、每層 512 個 PTE；核心恆等對映 RAM，每個行程有自己的表；guard page 防堆疊溢位。
- **Context switch**：經過每顆 CPU 的排程器；`swtch` 只存 callee-saved 暫存器 + sp，換堆疊就換了執行緒；`p->lock` 跨越 swtch。
- **系統呼叫**：`ecall` → trampoline 存 trapframe、換分頁表 → `usertrap` → `syscall()` 查表 → `copyin` 安全讀使用者記憶體 → `userret` 還原 → `sret`。
- 這些機制在 Linux、Go runtime、Docker 裡都找得到對應，只是被優化和包裝起來了。

## 九、小測驗（答案將於下一堂開頭公布）

1. **位址拆解**：使用者虛擬位址 `0x403A10`，在 Sv39 下 L2、L1、L0 三層的索引和頁內 offset 各是多少？如果這個行程目前只對映了這一頁，它的分頁表最少要用掉幾個實體頁？

2. **找問題**：同學想「優化」xv6，把 `uservec` 和 `userret` 從 trampoline 頁搬到核心一般的 `.text` 區段（只在核心分頁表有對映），同時把 `usertrap()` 裡的 `epc += 4` 刪掉，說「交給硬體處理就好」。分別會發生什麼事？

3. **思考題**：`swtch` 只存 14 個暫存器，可是一個被時鐘中斷打斷的使用者程式，正在用 t0、a3 這些 caller-saved 暫存器做計算，切換回來後它的值為什麼沒有遺失？請說出這些暫存器在整個切換過程中被存在哪裡。


<details><summary>參考答案</summary>

1. **位址拆解**：Sv39 的虛擬位址是 `L2(9 bits) | L1(9 bits) | L0(9 bits) | offset(12 bits)`。
   - offset = 最低 12 bits = `0xA10`
   - VPN = `0x403A10 >> 12` = `0x403` = 1027
   - L0 = 1027 & 511 = **3**；L1 = (1027 >> 9) & 511 = **2**；L2 = 1027 >> 18 = **0**
   - 只對映這一頁時，三層各需要一個頁表頁：**最少 3 個實體頁**（L2 根頁表、L1 一頁、L0 一頁），每頁 512 個 PTE 只用到 1 個。資料頁本身另算。這也說明多層分頁表為什麼省記憶體：沒用到的區域，下層頁表根本不用配置。

2. **找問題**：
   - **搬走 trampoline**：`ecall` 之後 CPU 跳到 `stvec` 的位址，但這時 `satp` 還是**使用者分頁表**，而新的位置只在核心分頁表有對映，取指令就 page fault。處理這個 fault 又要跳到同一個沒對映的位址，陷入連續 fault，核心直接卡死或 panic。`userret` 也一樣：換成使用者分頁表的下一道指令就找不到了。trampoline 之所以要在兩張表的**同一個虛擬位址**都有對映，就是為了讓「換表」這一刻前後都能繼續執行。
   - **刪掉 `epc += 4`**：RISC-V 硬體對 `ecall` 存進 `sepc` 的是 **ecall 本身**的位址，不會自動加 4。返回後又執行同一道 `ecall`，變成無限系統呼叫，程式永遠不會往下走（`write` 會一直重寫）。

3. **思考題**：使用者程式的**全部 32 個暫存器**（包含 t0、a3 這些 caller-saved）在進入核心的第一刻，就被 trampoline 的 `uservec` 存進這個行程的 **`p->trapframe`**。之後核心路徑是 `usertrap → yield → sched → swtch`：
   - `swtch` 切換的是**核心執行緒**的 context，按照 RISC-V 呼叫慣例，caller-saved 暫存器本來就該由呼叫者（編譯器產生的程式碼）自己存在核心堆疊上，所以 `swtch` 只要存 ra、sp、s0～s11 這 14 個。
   - 使用者的值一直安全地待在 trapframe 裡。行程被排回來時，`swtch` 返回 → `usertrapret` → `userret` 從 trapframe 還原 32 個暫存器 → `sret`，t0、a3 原封不動。
   - 簡單說：**使用者狀態存在 trapframe，核心執行緒狀態存在 `p->context` 和核心堆疊**，兩層各存各的。

</details>
