# 第 121 堂：Linux 核心模組與驅動程式（character device、ioctl、核心同步）

> **整體架構定位**：這是進階第十一組「動手實作組」（121～126）的第一堂，回到**作業系統**的最底層。第 3 堂講系統呼叫怎麼從使用者態進到核心，第 119 堂在 xv6 看了這條路徑。這堂再往下一步：自己寫一段跑在核心裡的程式，讓 `/dev/mailbox` 這個檔案真的能被 `read`、`write`、`ioctl`。

## 一、核心模組是什麼

Linux 核心是一個很大的程式，但不用每加一個驅動就重新編譯整個核心。**可載入核心模組（Loadable Kernel Module, LKM）** 是一個 `.ko` 檔，可以在系統執行中載入或卸載：

```bash
sudo insmod mailbox.ko   # 載入
lsmod | grep mailbox     # 看有沒有在
sudo dmesg | tail        # 看核心印出的訊息
sudo rmmod mailbox       # 卸載
```

你電腦上的網卡、USB、檔案系統（例如 ext4、overlay）大多就是模組。`lsmod` 一下通常有上百個。

模組和一般程式最大的差別：

| | 使用者程式（Go、C#） | 核心模組 |
|---|---|---|
| 權限 | ring 3，只能看自己的虛擬記憶體 | ring 0，整台機器都能碰 |
| 出錯 | segfault，行程被殺掉 | **kernel oops / panic**，可能整台機器當掉 |
| 可用函式庫 | libc、標準函式庫 | 沒有 libc，只能用核心提供的 API（`printk`、`kmalloc`） |
| 浮點數 | 隨便用 | 原則上不能用 |
| 堆疊 | 數 MB | 通常只有 **16 KB** |

所以寫模組要非常小心：一個空指標，不是你的程式掛掉，是整台機器掛掉。

## 二、驅動程式的三種類型

Linux 把裝置分成三類：

- **Character device（字元裝置）**：一個位元組一個位元組讀寫的資料流，例如序列埠 `/dev/ttyUSB0`、`/dev/null`、`/dev/random`。
- **Block device（區塊裝置）**：以固定大小的區塊存取，可以隨機讀寫，例如硬碟 `/dev/sda`、`/dev/nvme0n1`，上面通常會掛檔案系統（第 6 堂）。
- **Network device（網路裝置）**：例如 `eth0`，不在 `/dev` 底下，用 socket 存取（第 20 堂）。

你做 POS 時接的**收據印表機和掃描槍**，很多是 USB 轉序列埠，在 Linux 上就出現成 `/dev/ttyUSB0` 或 `/dev/ttyACM0` 這種字元裝置；掃描槍有些則模擬成鍵盤（HID）。

用 `ls -l /dev` 看，第一個字元 `c` 是字元裝置、`b` 是區塊裝置，中間兩個數字是 **major / minor number**：

```
crw-rw-rw- 1 root root 1, 3 Dec 31 10:00 /dev/null
crw-rw---- 1 root dialout 188, 0 Dec 31 10:00 /dev/ttyUSB0
```

- **major**：哪一個驅動程式負責（1 是記憶體類裝置，188 是 USB serial）。
- **minor**：同一個驅動底下的第幾個裝置（第一個 USB 序列埠、第二個……）。

## 三、「一切皆檔案」怎麼做到的

當 Go 程式呼叫 `os.Open("/dev/mailbox")` 再 `Read`，核心裡發生的事：

```mermaid
sequenceDiagram
    participant App as Go / C# 程式
    participant VFS as 核心 VFS 層
    participant Drv as mailbox 驅動
    App->>VFS: open("/dev/mailbox")
    VFS->>VFS: 查 inode：字元裝置，major/minor
    VFS->>Drv: 找到驅動的 file_operations，呼叫 .open
    App->>VFS: read(fd, buf, 64)
    VFS->>Drv: 呼叫 .read(file, ubuf, 64, &off)
    Drv->>Drv: copy_to_user() 把資料複製到使用者記憶體
    Drv-->>App: 回傳讀到的位元組數
```

關鍵是一張函式指標表 **`struct file_operations`**。驅動把自己的 `read`、`write`、`ioctl` 函式填進去，VFS（第 6 堂）在收到系統呼叫時，就照表呼叫。這就像 C# 的 **interface** 或 Go 的 **interface**：VFS 只認介面，不管你背後是印表機、硬碟，還是一塊記憶體。

```go
// 概念上等同於這個 Go interface
type FileOperations interface {
    Open() error
    Read(p []byte, off *int64) (int, error)
    Write(p []byte, off *int64) (int, error)
    Ioctl(cmd uint, arg uintptr) (int, error)
}
```

## 四、動手：寫一個 `/dev/mailbox`

這個模組做一件小事：寫進去的字串存在核心記憶體裡，讀出來會拿到同一個字串；用 `ioctl` 可以查「總共被寫了幾次」或清空。

為了不用處理 major number 和建立 `/dev` 節點的細節，這裡用 **misc device**：核心會自動分配 minor，udev 會自動建出 `/dev/mailbox`。

```c
// mailbox.c
#include <linux/module.h>
#include <linux/miscdevice.h>
#include <linux/fs.h>
#include <linux/uaccess.h>
#include <linux/mutex.h>

#define BUF_SIZE 256
#define MB_IOC_MAGIC     'k'
#define MB_IOC_GET_COUNT _IOR(MB_IOC_MAGIC, 1, int)
#define MB_IOC_CLEAR     _IO(MB_IOC_MAGIC, 2)

static char buf[BUF_SIZE];
static size_t len;
static int write_count;
static DEFINE_MUTEX(lock);          // 保護 buf、len、write_count

static ssize_t mb_read(struct file *f, char __user *ubuf,
                       size_t n, loff_t *off)
{
    ssize_t ret;

    mutex_lock(&lock);
    if (*off >= len) { ret = 0; goto out; }       // 讀完了，回 0 = EOF
    if (n > len - *off) n = len - *off;
    if (copy_to_user(ubuf, buf + *off, n)) { ret = -EFAULT; goto out; }
    *off += n;
    ret = n;
out:
    mutex_unlock(&lock);
    return ret;
}

static ssize_t mb_write(struct file *f, const char __user *ubuf,
                        size_t n, loff_t *off)
{
    if (n > BUF_SIZE) n = BUF_SIZE;
    mutex_lock(&lock);
    if (copy_from_user(buf, ubuf, n)) {
        mutex_unlock(&lock);
        return -EFAULT;
    }
    len = n;
    write_count++;
    mutex_unlock(&lock);
    return n;
}

static long mb_ioctl(struct file *f, unsigned int cmd, unsigned long arg)
{
    int cnt;

    switch (cmd) {
    case MB_IOC_GET_COUNT:
        mutex_lock(&lock);
        cnt = write_count;
        mutex_unlock(&lock);
        return put_user(cnt, (int __user *)arg);
    case MB_IOC_CLEAR:
        mutex_lock(&lock);
        len = 0;
        mutex_unlock(&lock);
        return 0;
    default:
        return -ENOTTY;               // 不認得的命令
    }
}

static const struct file_operations mb_fops = {
    .owner          = THIS_MODULE,
    .read           = mb_read,
    .write          = mb_write,
    .unlocked_ioctl = mb_ioctl,
};

static struct miscdevice mb_dev = {
    .minor = MISC_DYNAMIC_MINOR,
    .name  = "mailbox",
    .fops  = &mb_fops,
    .mode  = 0666,
};

static int __init mb_init(void)
{
    pr_info("mailbox: loaded\n");
    return misc_register(&mb_dev);
}

static void __exit mb_exit(void)
{
    misc_deregister(&mb_dev);
    pr_info("mailbox: unloaded\n");
}

module_init(mb_init);
module_exit(mb_exit);
MODULE_LICENSE("GPL");
```

`Makefile`（注意縮排要用 Tab）：

```makefile
obj-m += mailbox.o

all:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules
clean:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
```

試跑：

```bash
make
sudo insmod mailbox.ko
echo "hello kernel" > /dev/mailbox
cat /dev/mailbox          # hello kernel
sudo rmmod mailbox
```

> **在哪裡跑？** 模組要跟**正在執行的核心版本**一致編譯，需要對應的 kernel headers（Ubuntu：`sudo apt install build-essential linux-headers-$(uname -r)`）。你的 MacBook 不能直接載入 Linux 模組；Docker Desktop 雖然背後有一台 Linux VM，但那台 VM 的核心 headers 不好取得。建議用 UTM 或 Multipass 開一台 Ubuntu VM 來玩，**當掉也只是 VM 當掉**。不要在正式機或雲端正式節點上練習。

### 幾個要注意的細節

1. **`__user` 和 `copy_to_user`**：`ubuf` 是使用者空間的位址，核心**不能直接解參考**。`copy_to_user` / `copy_from_user` 會檢查位址是否真的屬於使用者空間，並處理那一頁不在記憶體時的 page fault（第 5 堂）。回傳值是「**沒複製成功的位元組數**」，不是 0 就代表失敗，要回 `-EFAULT`。
2. **回傳負的 errno**：核心慣例是回傳 `-EFAULT`、`-ENOTTY` 這種負數；到了使用者態，libc 會把它轉成 `-1` 並設定 `errno`，Go 會變成 `syscall.Errno`，C# 會變成 `IOException`。
3. **`*off`**：檔案位置由核心幫你記在 `struct file` 裡。`read` 回傳 0 時，`cat` 才知道讀完了。如果你永遠回傳資料，`cat` 就會無限讀下去。

## 五、ioctl：讀寫以外的「控制命令」

`read` / `write` 只能傳資料流。要對裝置下「設定鮑率」「清空」「查狀態」這種命令，就用 **ioctl**（I/O control）。

命令編號不是隨便取的數字，而是用巨集編碼四個欄位：

```
_IOR('k', 1, int)
 ┌─────────┬──────────────┬──────────┬──────────┐
 │ 方向 2b │ 參數大小 14b │ 類型 8b  │ 編號 8b  │
 │ 讀=2    │ sizeof(int)=4│ 'k'=0x6b │ 1        │
 └─────────┴──────────────┴──────────┴──────────┘
 => 0x80046b01
```

這樣設計是為了避免不同驅動的命令撞號，也讓工具（例如 `strace`）能解讀參數。

用 Go 呼叫（`golang.org/x/sys/unix`）：

```go
package main

import (
    "fmt"
    "golang.org/x/sys/unix"
)

const (
    mbIocGetCount = 0x80046b01 // _IOR('k', 1, int)
    mbIocClear    = 0x00006b02 // _IO('k', 2)
)

func main() {
    fd, err := unix.Open("/dev/mailbox", unix.O_RDWR, 0)
    if err != nil { panic(err) }
    defer unix.Close(fd)

    unix.Write(fd, []byte("from go"))
    n, err := unix.IoctlGetInt(fd, mbIocGetCount)
    if err != nil { panic(err) }
    fmt.Println("write count:", n)

    unix.IoctlSetInt(fd, mbIocClear, 0) // _IO 不帶參數，arg 會被忽略
}
```

C# 可以用 P/Invoke 呼叫 libc 的 `ioctl`：`[DllImport("libc", SetLastError = true)] static extern int ioctl(int fd, uint request, ref int arg);`。.NET 的 `System.IO.Ports.SerialPort` 在 Linux 上設定鮑率時，底層也是走 ioctl / termios。

用 `strace` 看 `stty -F /dev/ttyUSB0 9600`，你會看到一串 `ioctl(3, TCGETS, ...)`、`ioctl(3, TCSETS, ...)`，這就是真實驅動在做的事。

## 六、核心裡的同步：不是每把鎖都能用

第 8 堂講過 mutex 和 spinlock。在核心裡，選哪一把鎖取決於**你在什麼情境（context）執行**：

```mermaid
flowchart TD
    A[我的程式碼在哪裡跑？] --> B{行程情境<br/>例如 read/write/ioctl}
    A --> C{中斷情境<br/>例如中斷處理函式}
    B -->|臨界區可能睡眠<br/>copy_to_user、kmalloc GFP_KERNEL| D[mutex]
    B -->|很短、不睡眠| E[spinlock]
    C --> F[只能用 spinlock<br/>不能睡眠]
    D --> G[若同一份資料也會被中斷處理碰到]
    E --> G
    G --> H[行程情境要用 spin_lock_irqsave<br/>先關本地中斷再上鎖]
```

- **行程情境（process context）**：例如上面的 `mb_read`，是某個行程呼叫系統呼叫進來的，可以睡眠。`copy_to_user` 可能觸發 page fault 而睡眠，所以這裡用 **mutex** 是對的；用 spinlock 拿著鎖去睡，其他 CPU 就會一直空轉。
- **中斷情境（interrupt context）**：例如網卡收到封包觸發的中斷處理函式，它不屬於任何行程，**不能睡眠**，所以不能用 mutex，只能用 spinlock。
- **同一份資料兩邊都碰**：行程情境拿著 spinlock 時，如果同一顆 CPU 被中斷打斷，中斷處理又去搶同一把鎖，就會**自己等自己，死結**（第 9 堂）。所以要用 `spin_lock_irqsave`，先關掉本 CPU 的中斷再上鎖。

其他常見工具：

- **`atomic_t`**：簡單計數，像 Go 的 `atomic.AddInt64`、C# 的 `Interlocked.Increment`（第 11 堂）。上面的 `write_count` 其實可以改用它。
- **wait queue**：讓 `read` 在沒資料時睡著，等 `write` 寫進來再叫醒，像 Go 的 channel 接收端阻塞，或 C# 的 `SemaphoreSlim.WaitAsync`。這就是第 7 堂阻塞 I/O 在驅動裡的實作；再加上 `.poll`，驅動就能支援 `epoll`。
- **RCU**：讀多寫少的資料，讀者完全不上鎖（第 53 堂 lock-free 的親戚），路由表、行程列表都在用。

## 七、和你熟悉的雲端、容器實務連起來

- **容器共用主機核心**（第 12 堂）：Docker 容器裡沒有自己的核心。在容器裡 `insmod` 需要 `CAP_SYS_MODULE`（通常要 `--privileged`），而且載入的模組是**整台主機共用**的，壞了整個節點上的所有容器一起倒。這就是為什麼 `--privileged` 是大忌。
- **GPU 驅動**：NVIDIA 驅動就是核心模組（`nvidia.ko`），提供 `/dev/nvidia0` 這種字元裝置，CUDA 程式透過 ioctl 跟它溝通（第 55 堂）。K8s 的 NVIDIA device plugin 做的事，就是把這些 `/dev` 節點掛進容器。你的 DGX Spark 跑 vLLM，底下就是這條路。
- **更安全的替代方案**：只是想觀察或過濾核心事件，現在多用 **eBPF**（第 61 堂），它有驗證器保證程式不會讓核心當掉。只是想寫裝置的使用者態邏輯，可以用 **UIO / VFIO**（DPDK 用這個）或 **FUSE**（使用者態檔案系統）。真的需要碰硬體、處理中斷，才寫核心模組。
- **嵌入式**：第 114 堂講的 MMIO、中斷、DMA，在 Linux 上就是寫在這種驅動裡（`ioremap`、`request_irq`、`dma_alloc_coherent`）。

## 八、重點整理

- 核心模組是可在執行中載入的 `.ko`，跑在 ring 0，出錯會讓整台機器當掉。
- 字元裝置透過 `struct file_operations` 把 `open/read/write/ioctl` 接到 VFS，就像實作一個 interface。
- 使用者位址一定要用 `copy_to_user` / `copy_from_user` / `put_user`，錯誤回傳負的 errno。
- `ioctl` 用來下讀寫以外的控制命令，編號用 `_IO/_IOR/_IOW/_IOWR` 編碼。
- 鎖要依情境選：可睡眠用 mutex，中斷情境用 spinlock，兩邊共用要 `spin_lock_irqsave`。
- 容器共用主機核心；能用 eBPF、FUSE、使用者態驅動，就不要寫核心模組。

## 九、小測驗（答案將於下一堂開頭公布）

1. **找問題**：有人把 `mb_read` 裡的 `copy_to_user(ubuf, buf + *off, n)` 改成 `memcpy(ubuf, buf + *off, n)`，在自己的機器上測試也能正常運作。請說明這樣寫至少兩個風險：如果使用者傳進來的位址那一頁剛好被換出去了會怎樣？如果惡意程式傳進一個**核心位址**又會怎樣？

2. **選鎖**：你要替一張自製的 USB 條碼掃描卡寫驅動。硬體每掃到一筆條碼就觸發中斷，中斷處理函式把條碼放進一個環狀緩衝區；使用者程式用 `read` 把條碼取走。(a) 保護環狀緩衝區應該用 mutex 還是 spinlock？(b) `read` 那一端要用 `spin_lock` 還是 `spin_lock_irqsave`？為什麼？(c) 緩衝區是空的時候，`read` 應該怎麼做才不會讓使用者程式一直空轉？

3. **思考題**：同事說：「我們的 K8s 節點要監控每個容器的 TCP 重傳次數，我寫了一個核心模組，用 DaemonSet 搭配 `privileged: true` 在每個節點上 `insmod`。」從第 12、61 堂和這堂的觀念，指出這個做法的風險，並提出更好的方案。

<details><summary>參考答案</summary>

1. **`memcpy` 取代 `copy_to_user` 的風險**
   - **頁被換出或尚未對映**：`copy_to_user` 在存取使用者位址時有例外表（exception table）保護，碰到 page fault 會正常處理（把頁換回來）或回傳「沒拷完的位元組數」，驅動再回 `-EFAULT`。`memcpy` 沒有這層保護，若位址無效會直接造成 kernel oops；在開了 SMAP 的 CPU 上，核心直接碰使用者頁本身就會觸發例外。
   - **惡意傳入核心位址**：`copy_to_user` 會先用 `access_ok` 檢查位址落在使用者空間範圍內。`memcpy` 不檢查，攻擊者可以把 `ubuf` 指向核心記憶體，讓驅動把資料寫進核心任意位置（改掉 cred 結構就能提權），反方向的 `copy_from_user` 改成 `memcpy` 則會洩漏核心資料。「我機器上能跑」只是因為正常程式傳的都是合法位址。

2. **條碼掃描卡驅動**
   - (a) 用 **spinlock**。中斷處理函式不能睡眠，而 mutex 拿不到鎖時會睡眠，所以只要有一方在中斷情境，就只能用 spinlock。
   - (b) `read` 那端要用 **`spin_lock_irqsave`**。如果只用 `spin_lock`，`read` 拿著鎖時同一顆 CPU 來了中斷，中斷處理函式也去搶同一把鎖，就會在同一顆 CPU 上自己等自己，形成死結（第 9 堂）。`irqsave` 會在持鎖期間關掉本 CPU 的中斷，並保存原本的中斷狀態，解鎖時再還原。
   - (c) 用 **wait queue**：緩衝區空的時候呼叫 `wait_event_interruptible(wq, 有資料)` 讓行程睡眠（狀態變成 TASK_INTERRUPTIBLE，第 1 堂），中斷處理函式放入條碼後呼叫 `wake_up_interruptible(&wq)`。若檔案以 `O_NONBLOCK` 開啟就直接回 `-EAGAIN`，再實作 `poll`，讓使用者程式可以用 epoll（第 7 堂）等待。

3. **用 privileged DaemonSet 去 `insmod` 的風險**
   - 核心模組跑在 ring 0，沒有任何隔離，一個空指標就讓整個節點 kernel panic，上面所有 Pod 一起掛掉，爆炸半徑是整台節點。
   - `privileged: true` 等於拿掉第 12 堂講的 namespace、cgroup、capability 隔離，容器被入侵就等於節點被入侵。
   - 模組必須對每個核心版本重新編譯，雲端節點映像（GKE COS、AKS Ubuntu）自動升級後就載入失敗，而且很多受管節點或 Secure Boot 環境根本不允許載入未簽章模組。
   - **更好的方案**：用第 61 堂的 **eBPF**。程式在載入前會經過 verifier 檢查，不會讓核心崩潰；配合 CO-RE/BTF 一份程式就能跑在多個核心版本上。例如掛在 `tcp_retransmit_skb` tracepoint 上，按 cgroup id 統計，再對應回 Pod。現成工具有 Cilium/Hubble、Pixie、Inspektor Gadget，或直接用 node-exporter 的 `/proc/net/netstat` 指標。仍然需要權限，但可以只給 `CAP_BPF`、`CAP_PERFMON` 這類較小的 capability。

</details>
