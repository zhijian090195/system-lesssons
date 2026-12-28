# 第 114 堂：嵌入式系統、韌體與硬體介面基礎（MMIO、中斷/DMA、I2C/SPI/UART、Bootloader、RTOS 與邊緣裝置可靠設計）

> **整體架構定位**：這是進階第九組（109～114）的最後一堂，位置在**作業系統**的最底層、甚至更下面——當沒有 Linux、沒有 Docker、沒有虛擬記憶體時，軟體怎麼直接跟硬體說話。第 3 堂的系統呼叫、第 7 堂的 I/O 模型、第 80 堂的開機流程，在這裡都會「脫掉外衣」露出原形。

---

## 一、為什麼一個寫雲端與 Web 的人要懂嵌入式？

你每天碰到的東西，底下幾乎都有一顆微控制器（MCU）：

- POS 機的熱感印表機、刷卡模組、錢箱，都是靠 UART/USB 跟主機溝通的小型韌體。
- 醫療影像設備（你熟悉的 DICOM 來源）裡，X 光感測器的讀取、馬達控制，是跑在 RTOS 上的韌體。
- 雲端伺服器的 BMC（遠端管理晶片）、SSD 的 FTL（第 86 堂）、網卡上的 SmartNIC，本身都是嵌入式系統。

理解這一層，你就能看懂「為什麼印表機偶爾吐亂碼」「為什麼 IoT 裝置更新失敗會變磚」，也能在接 IoT/邊緣專案時跟硬體工程師對話。

**MCU vs MPU 先分清楚**：

| | MCU（如 STM32、ESP32、RP2040） | MPU / SoC（如 Raspberry Pi、手機晶片） |
|---|---|---|
| 記憶體 | 幾十 KB～幾 MB SRAM，程式放內建 Flash | 外接 DRAM，GB 等級 |
| MMU | 通常沒有（最多有 MPU 記憶體保護單元） | 有，可跑 Linux |
| 作業系統 | 裸機（bare-metal）或 RTOS | Linux / Android |
| 開機時間 | 毫秒級 | 秒級 |
| 功耗 | µA～mA | 數百 mA～數 W |

沒有 MMU 代表**沒有虛擬記憶體**（第 4 堂）：所有程式共用同一個實體位址空間，一個野指標可以直接把別人的資料、甚至硬體暫存器寫壞。

---

## 二、MMIO：硬體就是一段「特別的記憶體」

### 核心機制

CPU 要控制 GPIO 腳位、UART、計時器，最常見的方式是 **Memory-Mapped I/O（MMIO）**：晶片設計時，把每個周邊的控制暫存器**對映到某段實體位址**。對那個位址讀寫，就不是在存取 RAM，而是在操作硬體。

以 STM32F4 為例（簡化）：

```text
0x0800_0000  Flash（你的程式）
0x2000_0000  SRAM（變數、堆疊）
0x4000_0000  APB1 周邊（UART2、I2C1、Timer...）
0x4002_0000  AHB1 周邊（GPIOA、GPIOB、DMA...）
0xE000_E000  Cortex-M 核心周邊（NVIC 中斷控制器、SysTick）
```

點亮一顆 LED 的 C 程式本質上只是：

```c
#define GPIOA_BASE  0x40020000u
#define GPIOA_MODER (*(volatile uint32_t *)(GPIOA_BASE + 0x00))
#define GPIOA_ODR   (*(volatile uint32_t *)(GPIOA_BASE + 0x14))

GPIOA_MODER |= (1u << (5 * 2));   // PA5 設為輸出模式
GPIOA_ODR   |= (1u << 5);         // PA5 輸出高電位 → LED 亮
```

### 為什麼一定要 `volatile`？

編譯器（第 82 堂）看到「寫一個位址、再寫一次」，會以為前一次寫入沒用而刪掉；看到「迴圈讀同一個位址」，會以為值不會變而只讀一次。對 RAM 這是合理優化，對硬體卻是災難——狀態暫存器的值是**硬體在改**的。`volatile` 告訴編譯器：每一次讀寫都要真的發生、而且照順序。

注意：`volatile` **不是**執行緒同步工具，也不提供第 11 堂講的 memory barrier。C# 的 `volatile` 關鍵字和 C 的語義不同，別混用直覺。

### 讀取時的副作用

有些暫存器「讀了就會改變狀態」：例如讀 UART 的資料暫存器會把接收 FIFO 彈出一個 byte、順便清掉「有資料」旗標。所以除錯器在 watch 視窗看暫存器，有可能**把資料吃掉**——這是嵌入式除錯的經典坑。

### 跟你熟悉世界的連結

- Linux 驅動程式裡的 `ioremap()` + `readl()/writel()`，就是把 MMIO 實體位址映射進核心虛擬位址再存取。
- PCIe 裝置（GPU、NVMe）的 BAR 空間也是 MMIO；第 69 堂 DPDK 能「繞過核心」，就是把網卡的 MMIO 區域 mmap 進使用者空間直接操作。
- x86 另有 **Port I/O**（`in`/`out` 指令），是比較古老的另一套位址空間，ARM/RISC-V 則全部用 MMIO。

---

## 三、輪詢、中斷、DMA：三種「等硬體」的方式

這其實就是第 7 堂 I/O 模型的硬體版本。

### 1. 輪詢（Polling）

```c
while (!(UART2_SR & RXNE)) { }   // 一直問：有資料了嗎？
char c = UART2_DR;
```

簡單、延遲低，但 CPU 100% 忙等，耗電又不能做別的事。像 Go 裡寫 `for { if ready { break } }` 的 busy loop。

### 2. 中斷（Interrupt）

周邊有事時拉一條訊號給中斷控制器（ARM Cortex-M 是 **NVIC**），CPU 會：

1. 做完目前這條指令；
2. 自動把部分暫存器（R0–R3、R12、LR、PC、xPSR）推進堆疊；
3. 查**中斷向量表**，跳到對應的 **ISR（中斷服務程式）**；
4. ISR 結束後還原暫存器，回到原本程式。

```mermaid
sequenceDiagram
    participant Main as 主程式
    participant NVIC as 中斷控制器 NVIC
    participant UART as UART 周邊
    participant ISR as UART ISR
    Main->>Main: 正常執行 / 睡眠 (WFI)
    UART->>NVIC: 收到 1 byte，觸發 RXNE 中斷
    NVIC->>Main: 打斷目前指令流
    Main->>ISR: 硬體自動存暫存器，跳向量表
    ISR->>UART: 讀 DR（同時清旗標）
    ISR->>ISR: 放進 ring buffer，設旗標
    ISR-->>Main: 返回，還原暫存器
    Main->>Main: 稍後在主迴圈處理 ring buffer
```

**ISR 的鐵律**：

- **要短**：ISR 執行時，同優先權或更低的中斷都被擋住。只做「搬資料、設旗標、通知任務」，重活交給主迴圈或 RTOS 任務。這就是 Linux 的 **top half / bottom half**（softirq、tasklet、workqueue）切分，也是第 69 堂 NAPI「中斷只叫醒、之後改輪詢」的原因。
- **不能阻塞**：不能 `malloc`、不能等 mutex、不能 `printf`（通常內部有鎖或很慢）。
- **共享變數要保護**：主程式讀一個 32 位元計數器時被中斷改掉，可能讀到撕裂的值（8 位元 MCU 讀 32 位元值要好幾條指令）。解法是短暫關中斷，或用原子操作（第 11 堂）。

**中斷優先權與巢狀**：NVIC 支援優先權，高優先權中斷可以打斷低優先權的 ISR。設錯優先權會導致**優先權反轉**（第 9 堂死結與活結的親戚），後面 RTOS 會再遇到。

### 3. DMA（Direct Memory Access）

UART 一秒收 11,520 byte，若每個 byte 都中斷一次，CPU 會被打斷一萬多次。**DMA 控制器**是一個專門搬資料的小引擎：

1. CPU 設定：來源（UART 資料暫存器）、目的（RAM 某段 buffer）、長度、模式；
2. DMA 自己搬，CPU 去做別的事或睡覺；
3. 搬到一半（half-transfer）和搬完（transfer-complete）各發一次中斷。

**雙緩衝 / 環形 DMA**：DMA 循環寫一個 buffer，前半滿了 CPU 處理前半、DMA 繼續寫後半，就像 Go 的兩個 channel 交替、或 .NET `System.IO.Pipelines` 的概念。

**DMA 的兩個坑**：

- **Cache 一致性**：有 data cache 的晶片（Cortex-M7、所有 MPU），DMA 直接寫 RAM，CPU 卻從 cache 讀到舊資料。要在 DMA 前後做 cache clean / invalidate，或把 buffer 放在不可快取區。這跟第 10 堂 cache line 是同一件事，只是這次「另一個寫入者」是硬體。
- **對齊與生命週期**：DMA 正在寫的 buffer 如果是函式裡的區域變數，函式一返回堆疊被重用，DMA 會把別人的資料寫爛。這跟 C# 把 `byte[]` 交給 native code 時必須 **pin**（`fixed` / `GCHandle` / `Memory<T>.Pin()`）防止 GC 搬移，是完全同一類問題——第 81 堂的 GC 會移動物件，DMA 不知道。

| 方式 | CPU 負擔 | 延遲 | 適合 |
|---|---|---|---|
| 輪詢 | 高 | 最低 | 極短等待、開機初始化 |
| 中斷 | 中 | 低 | 零星事件（按鈕、少量資料） |
| DMA | 低 | 每批一次 | 大量連續資料（音訊、ADC、UART 串流、SPI 螢幕） |

---

## 四、三大序列介面：UART、I2C、SPI

這三個是 MCU 和感測器、模組、其他晶片溝通的「方言」。可以想成硬體版的通訊協定（第 13 堂分層裡最底下的實體層 + 資料鏈結層）。

### UART：兩條線、沒有時脈的老朋友

- 線路：TX、RX（加 GND），交叉接。
- **非同步**：沒有共用時脈，雙方事先約好**鮑率**（如 115200 bps）。
- 一個 frame：起始位元（低電位）→ 8 個資料位元（LSB 先）→ 可選同位位元 → 停止位元。常見設定寫成 **115200 8N1**。
- 點對點、全雙工。

**常見故障**：鮑率不一致 → 亂碼；這正是 POS 熱感印表機吐亂碼的頭號原因。兩端時脈誤差累積超過約 ±2～3% 也會出錯，所以便宜的內部 RC 振盪器（第 112 堂的晶體漂移）跑高鮑率時容易不穩。

**電壓層級**：MCU 的 UART 是 3.3V/5V TTL；RS-232 是 ±3～15V（舊式 COM 埠）；RS-485 是差動訊號、可多點、可拉上千公尺（工廠、門禁、電錶常見，Modbus RTU 就跑在上面）。接錯電壓會燒晶片。你電腦上的「USB 轉 TTL」小板子（CH340、CP2102、FT232）就是做這個轉換，在 macOS 上出現成 `/dev/tty.usbserial-xxxx`。

### I2C：兩條線、多裝置共用的匯流排

- 線路：**SDA**（資料）、**SCL**（時脈），都需要**上拉電阻**，屬於開汲極（open-drain）：誰都只能把線「拉低」，放開就被電阻拉高。
- **主從架構 + 7 位元位址**：一條匯流排可掛上百個裝置（溫溼度感測器、EEPROM、RTC 時鐘、OLED）。
- 一次交易：START → 位址 + 讀/寫位元 → 從裝置回 **ACK** → 資料 byte（每個都要 ACK）→ STOP。
- 速度：100 kHz（標準）、400 kHz（快速）、1 MHz+。

```text
SCL  ‾‾_/‾_/‾_/‾_/‾_/‾_/‾_/‾_/‾_/‾‾
SDA  ‾__A6_A5_A4_A3_A2_A1_A0_RW_ACK__...
     START                         ↑從裝置拉低=ACK
```

**常見故障**：
- **NACK**：位址錯（資料手冊寫 8 位元位址 0x90，實際 7 位元是 0x48）或裝置沒上電。
- **匯流排卡死**：MCU 在交易中途重開，從裝置還在拉低 SDA 等時脈。解法是手動打 9 個 SCL 脈波讓它放開——這就是嵌入式版的「分散式鎖沒釋放」。
- **位址衝突**：兩顆一樣的感測器位址相同，要靠位址腳或 I2C mux。

### SPI：四條線、最快、最單純

- 線路：**SCLK**（時脈）、**MOSI**（主出從入）、**MISO**（主入從出）、**CS/SS**（每個從裝置一條片選）。
- 同步、全雙工，沒有位址、沒有 ACK：主裝置拉低某條 CS 就是在跟它說話。
- 速度可到數十 MHz，常用於 SD 卡、TFT 螢幕、Flash 記憶體、高速 ADC。
- 有 4 種模式（CPOL/CPHA：時脈閒置電位、在哪個邊緣取樣），兩邊設不一樣就會讀到位移一位的錯資料。

### 比較

| | UART | I2C | SPI |
|---|---|---|---|
| 線數 | 2 | 2 | 3 + 每裝置 1 條 CS |
| 時脈 | 無（約定鮑率） | 有 | 有 |
| 拓撲 | 點對點 | 多主多從匯流排 | 一主多從 |
| 定址 | 無 | 7/10 位元位址 | 片選線 |
| 確認 | 無 | 每 byte ACK | 無 |
| 速度 | ~1 Mbps | 0.1～3.4 Mbps | 10～100 Mbps |
| 典型用途 | 除錯輸出、GPS、印表機、模組 AT 指令 | 感測器、EEPROM、RTC | 螢幕、SD 卡、Flash |

其他你會聽到的：**CAN**（汽車、工業，差動、有優先權仲裁）、**USB**（複雜、有列舉流程）、**1-Wire**（DS18B20 溫度計）。

---

## 五、Bootloader 與韌體更新：怎麼更新才不會變磚

### 開機流程（以 Cortex-M 為例）

第 80 堂講的是 PC/伺服器的 UEFI → GRUB → kernel → systemd。MCU 簡單得多：

1. 上電或重置，CPU 從位址 0（通常映射到 Flash 開頭）讀兩個字：**初始堆疊指標**和 **Reset_Handler 位址**；
2. Reset_Handler（啟動碼）把 `.data` 初始值從 Flash 複製到 RAM、把 `.bss` 清零、設定時脈；
3. 呼叫 `main()`。

在 Go 或 C# 裡這些全由 runtime 幫你做了；在 MCU 上這段啟動碼和 **linker script** 就是你的 runtime。

### 為什麼需要 bootloader？

要能**在現場更新韌體**（OTA，Over-The-Air）。Flash 會分區：

```text
┌──────────────┐ 0x0800_0000
│ Bootloader   │  32 KB，幾乎永不更新，負責驗證與切換
├──────────────┤
│ Slot A       │  目前運行的韌體 v1.4
├──────────────┤
│ Slot B       │  下載中的新韌體 v1.5
├──────────────┤
│ 設定 / 狀態  │  記錄哪個 slot 有效、試開幾次
└──────────────┘
```

### A/B 更新流程

```mermaid
flowchart TD
    A[執行 Slot A v1.4] --> B[背景下載 v1.5 寫入 Slot B]
    B --> C{驗證簽章與雜湊}
    C -- 失敗 --> A
    C -- 通過 --> D[標記 B 為 pending, 重開機]
    D --> E[Bootloader 開 Slot B, 試開計數 +1]
    E --> F{新韌體自我檢查通過?<br/>網路/感測器/看門狗正常}
    F -- 是 --> G[標記 B 為 confirmed]
    F -- 否或當機 --> H[看門狗重置]
    H --> I{試開次數超過上限?}
    I -- 是 --> J[回滾到 Slot A]
    I -- 否 --> E
```

這跟你在雲端做的事一模一樣：

- **A/B slot** ≈ 藍綠部署（第 90 堂灰度發布）。
- **「新韌體自己確認健康才 commit」** ≈ K8s readiness probe + 自動回滾。
- **試開計數 + 回滾** ≈ deployment 的 progressDeadline。
- **先寫完整再切換指標** ≈ 第 26 堂 WAL「先記錄、再生效」、第 96 堂 Iceberg 原子替換 metadata 指標。

**安全啟動（Secure Boot）**：bootloader 內建公鑰，只開**有簽章**的韌體；並有**防降版（anti-rollback）計數器**，防止攻擊者刷回有漏洞的舊版。這是第 85 堂 Sigstore 供應鏈簽章、第 93 堂密碼學在硬體端的落地。開源實作可看 **MCUboot**（Zephyr、ESP-IDF、mbed 都用）。

**Flash 的物理限制**：Flash 只能「整塊擦除、再按頁寫入」，每塊有擦寫壽命（MCU 內建 Flash 常見約 1 萬次）。所以設定值不能每秒寫一次同一個位置，要做**磨損平均**（wear leveling）——就是第 86 堂 SSD FTL 的迷你版。寫到一半斷電的話，用「兩份 + 序號 + CRC」選最新的有效那份，跟資料庫的 double-write 一個思路。

---

## 六、RTOS：當你需要「準時」而不只是「快」

### 什麼是即時（Real-Time）？

**即時不是快，而是可預測**。安全氣囊必須在 30 ms 內觸發，平均 1 ms、偶爾 200 ms 的系統就是不合格。

- **硬即時（hard）**：錯過期限 = 系統失敗（煞車、心律調節器、馬達控制）。
- **軟即時（soft）**：錯過期限 = 品質下降（音訊爆音、影片掉格）。

一般 Linux 是「平均很快、尾延遲難保證」，因為有分頁、page fault、核心不可搶占區段、GC（第 81 堂）。這也是為什麼 .NET 或 Go 不適合直接寫硬即時控制迴圈——GC 暫停無法給出嚴格上限。

### RTOS 提供什麼

**FreeRTOS**（AWS 維護）、**Zephyr**（Linux 基金會）、**ThreadX/Azure RTOS**（現為 Eclipse ThreadX）是最常見的三個。它們提供：

- **任務（task）**：每個任務有自己的堆疊，就像第 1 堂的執行緒，但全部共用一個位址空間。
- **固定優先權、可搶占排程**：永遠跑「就緒中優先權最高」的任務；第 2 堂 CPU 排程的最簡單、最可預測版本。同優先權才時間片輪轉。
- **同步原語**：佇列、semaphore、mutex、event group（第 8 堂）。
- **時間服務**：`vTaskDelay`、軟體計時器，靠 SysTick 中斷（常見 1 kHz）驅動。

```c
// FreeRTOS：ISR 把資料丟給任務處理（ISR 要短的標準作法）
static QueueHandle_t rxQueue;

void USART2_IRQHandler(void) {
    BaseType_t woken = pdFALSE;
    uint8_t b = USART2->DR;                       // 讀資料並清旗標
    xQueueSendFromISR(rxQueue, &b, &woken);       // ISR 專用 API，不阻塞
    portYIELD_FROM_ISR(woken);                    // 若叫醒更高優先權任務，立刻切換
}

void ProtocolTask(void *arg) {
    uint8_t b;
    for (;;) {
        xQueueReceive(rxQueue, &b, portMAX_DELAY); // 阻塞等待，不耗 CPU
        parse_byte(b);
    }
}
```

對照你熟悉的寫法：

```go
// Go 版的心智模型：ISR ≈ 生產者 goroutine，任務 ≈ 消費者
rx := make(chan byte, 64)
go func() { for b := range rx { parseByte(b) } }()
```

差別在於：Go 的 GMP 排程器（第 51 堂）追求吞吐與公平，不保證哪個 goroutine 何時被排上；RTOS 則保證「最高優先權就緒任務**立即**執行」，切換延遲是固定的幾微秒。

### 優先權反轉：火星探路者的教訓

1997 年 NASA 火星探路者（Mars Pathfinder）落地後反覆重開機，原因就是**優先權反轉**：

1. 低優先權任務 L 拿著匯流排的 mutex；
2. 高優先權任務 H 要同一個 mutex，被擋住；
3. 中優先權任務 M（跟 mutex 無關）一直搶占 L，L 放不了鎖；
4. H 等太久，看門狗判定系統卡死 → 重開。

解法是 **優先權繼承（priority inheritance）**：H 在等 L 的鎖時，L 暫時被提升到 H 的優先權，M 就搶不走。工程師從地球上傳指令打開了 VxWorks mutex 的這個選項才解決。FreeRTOS 的 mutex（不是 binary semaphore！）預設就有優先權繼承——**這就是「用 mutex 保護共享資源、用 semaphore 做通知」的實務理由**。

### 常見 RTOS 陷阱

- **堆疊溢位**：每個任務堆疊是固定大小（例如 512 byte），遞迴或大區域陣列直接踩爛隔壁任務。開啟 stack overflow hook 和高水位檢查。
- **動態配置**：長時間運行的裝置盡量在開機時一次配好記憶體，避免 heap 碎片化（第 5 堂配置器）。很多安全規範（MISRA C）乾脆禁止執行期 `malloc`。
- **在 ISR 裡呼叫一般 API**：要用 `...FromISR` 版本。

---

## 七、邊緣裝置的可靠設計

雲端服務掛了可以重開 Pod；一台裝在客戶店裡、或掛在電線桿上的裝置，沒人能幫你按重開機。可靠設計的重點：

### 1. 看門狗（Watchdog）

一個獨立的硬體計時器，倒數到零就**硬體重置**整顆晶片。程式要定期「餵狗」（踢一下重設計數）。

**錯誤做法**：在計時器中斷裡餵狗——主程式卡死了，中斷照樣跑，狗永遠吃飽。
**正確做法**：每個關鍵任務定期回報「我還活著」，由一個監督任務確認**全部**都回報了，才餵狗。這就是 K8s liveness probe 的硬體版：檢查要反映真正的健康，而不是「行程還在」。

### 2. 欠壓偵測與斷電保護

- **Brown-out Detector（BOD）**：電壓掉到不穩定區時主動重置，避免 CPU 在電壓不足時亂跑、亂寫 Flash。
- **寫入要能承受隨時斷電**：寫新資料到新位置 → 寫 CRC → 最後才更新指標。跟資料庫 crash recovery（第 26 堂）同一個原則。

### 3. 防禦性韌體

- 所有外部輸入（UART 指令、無線封包）都當作不可信——第 113 堂的 fuzzing 正好用得上，很多韌體 CVE 都是封包解析的緩衝區溢位。
- 狀態機要有「未知狀態 → 安全預設」的分支。
- 關鍵資料加 CRC，甚至存兩份比對。

### 4. 遠端可觀測性

- 重開原因暫存器（看門狗？欠壓？軟體重置？）每次開機上報。
- 當機時把 PC、LR、故障暫存器（Cortex-M 的 HardFault 資訊）存進保留的 RAM 區，下次開機上傳——這是嵌入式版的 crash dump + 第 67 堂的分散式追蹤。
- 心跳與遙測走 **MQTT**（輕量 pub/sub，QoS 0/1/2 對應最多一次/至少一次/恰好一次，和第 59 堂 Kafka 的語義對照）。

### 5. 離線優先與時間

裝置可能斷網好幾天：資料先存本地環形緩衝，恢復連線再補傳（記得用第 77 堂的冪等鍵防重複）；沒有網路就沒有 NTP（第 112 堂），要靠 RTC 晶片 + 電池，並在上傳時標註「裝置時間可能不準」。

---

## 八、把整條路串起來：一個 IoT 溫度監控的完整封包旅程

假設你幫一家新山的冷鏈倉庫做溫度監控：

```mermaid
flowchart LR
    S[溫度感測器<br/>SHT31] -- I2C 400kHz --> M[ESP32 MCU<br/>FreeRTOS]
    M -- Wi-Fi + TLS --> B[MQTT Broker<br/>雲端]
    B --> W[Go 消費者服務]
    W --> D[(時序資料庫)]
    W --> A[告警：Telegram/WhatsApp]
    M -. UART 除錯 log .-> P[筆電 USB-TTL]
```

1. **感測任務**（優先權中）：每 10 秒透過 I2C 讀 SHT31，驗 CRC。
2. **網路任務**（優先權低）：把讀數放進佇列，連線時用 MQTT QoS 1 + TLS（第 19 堂、第 74 堂 mTLS 憑證存在晶片的安全區）發出；斷線時寫入 Flash 環形緩衝。
3. **監督任務**（優先權高）：確認前兩者都有回報才餵看門狗。
4. **OTA**：雲端推送新版，A/B slot + 簽章驗證 + 自我檢查後 confirm。
5. **雲端**：你熟悉的那一半——Go 或 .NET 消費 MQTT，寫第 78 堂的時序資料庫，超溫就告警，全部可以 Docker 化部署。

這就是「邊緣 + 雲端」的完整架構：底層這一半決定了資料**可不可信、會不會漏**，上層那一半決定了資料**好不好用**。

---

## 九、給軟體工程師的入門路線

1. **Raspberry Pi Pico（RP2040）或 ESP32 開發板**（在馬來西亞網購大約 RM20～40），先用 **MicroPython** 點燈、讀 I2C 感測器，熟悉概念。
2. 換 **C + 官方 SDK（ESP-IDF / Pico SDK）**，自己寫 UART 中斷與 FreeRTOS 任務。
3. 想要記憶體安全，試 **Embedded Rust**（`embassy` 框架用 async 取代 RTOS 任務，概念和 C# async/await 第 52 堂非常像）或 **TinyGo**（Go 的子集，可跑在 MCU 上）。.NET 也有 **nanoFramework** 可以在 ESP32 上跑 C#。
4. 買一台便宜的邏輯分析儀（RM30 左右的 Saleae 相容板 + 開源軟體 PulseView），**親眼看 I2C/SPI 波形**，除錯能力會大躍進。

---

## 十、重點整理

1. **MMIO**：硬體暫存器就是特殊位址，讀寫要用 `volatile`，有些讀取本身有副作用。
2. **輪詢 / 中斷 / DMA** 是硬體版的 I/O 模型；ISR 要短、不阻塞，重活交給任務；DMA 要注意 cache 一致性與 buffer 生命週期（同 C# pin 的道理）。
3. **UART** 靠約定鮑率、**I2C** 靠位址與 ACK 共用兩條線、**SPI** 靠片選線求速度。
4. **Bootloader + A/B slot + 簽章 + 自我確認 + 回滾**，就是韌體世界的藍綠部署。
5. **RTOS** 追求可預測而非最快；mutex 要有優先權繼承，否則重演火星探路者。
6. **邊緣可靠性**：看門狗要反映真實健康、寫入要能承受斷電、輸入都不可信、當機資訊要能帶回雲端。

---

## 十一、進階第九組完成，下一組（第十組，115～120）提議

第九組（CPU 微架構、虛擬網路、記憶體階層、時間同步、測試驗證、嵌入式）到這裡全部完成。如果你沒有其他想法，接下來照這個順序上：

- **115** 影音串流與編解碼底層（H.264/HEVC/AV1、GOP 與 I/P/B 幀、HLS/DASH、ABR 自適應碼率、FFmpeg 管線）
- **116** 支付與金融交易系統底層（卡組織授權/清算/結算、ISO 8583、對帳、DuitNow/FPX 即時支付、PCI DSS 與 Tokenization）
- **117** 醫療影像系統底層（DICOM 檔案與網路協定、PACS、DICOMweb/WADO-RS、全玻片病理影像金字塔與 Tile Server）
- **118** 地理空間與位置系統（GeoHash、R-Tree、Google S2/Uber H3、PostGIS 與叫車派單匹配）
- **119** 作業系統實作導讀：讀 xv6（開機、分頁表、context switch、系統呼叫路徑的真實原始碼）
- **120** 系統設計總複習：從需求、容量估算到瓶頸分析，串連 1～119 堂

想換順序、加主題或調深度，直接跟我說就好。

---

## 十二、小測驗（答案將於下一堂開頭公布）

1. **找 bug**：下面這段 MCU 程式想「等 UART 收到資料」，在開啟編譯器最佳化（`-O2`）後主迴圈卡住不動，但關閉最佳化就正常。為什麼？怎麼修？
   ```c
   uint8_t rx_ready = 0;
   void USART2_IRQHandler(void) { rx_byte = USART2->DR; rx_ready = 1; }
   int main(void) { ...; while (!rx_ready) { } handle(rx_byte); }
   ```

2. **選介面與模式**：你要做一台 POS 周邊盒，需要 (a) 讀一顆溫度感測器（每秒一次）、(b) 驅動一塊 320×240 的彩色 TFT 螢幕做動畫、(c) 跟收銀機主機交換指令。各自會選 UART / I2C / SPI 哪一種？資料搬運用輪詢、中斷還是 DMA？說明理由。

3. **設計 OTA**：你負責 2,000 台裝在各地店面的裝置，要推一次韌體更新。請說明 (a) 怎麼確保斷電或新版有 bug 時不會變磚；(b) 怎麼避免一次讓 2,000 台全部出事；(c) 看門狗應該怎麼餵，才能真的偵測到「新版韌體網路任務卡死」。

<details><summary>參考答案</summary>

1. **缺 `volatile`**。編譯器只看 `main` 本身，看不出 `rx_ready` 會在別處被改，於是把 `while (!rx_ready)` 優化成只讀一次再無限迴圈（甚至直接變成 `while(1)`）。修法：宣告 `volatile uint8_t rx_ready;`（`rx_byte` 也要 `volatile`）。更穩健的寫法是在主迴圈讀取並清除旗標時短暫關中斷、或用原子操作，避免「讀到旗標後、清除前」又來一個 byte 被覆蓋；資料量多時改用 ring buffer，或在 RTOS 中用佇列 + `xQueueSendFromISR`。另外迴圈裡可放 `__WFI()` 讓 CPU 睡覺等中斷，省電。

2. **選擇**：
   - **(a) 溫度感測器 → I2C + 輪詢（或計時器觸發）**：資料量極小、每秒一次，兩條線就能和其他感測器共用匯流排；一次讀幾個 byte，輪詢或簡單中斷就夠，用 DMA 反而複雜。
   - **(b) TFT 螢幕 → SPI + DMA**：一張 320×240×16 位元的畫面約 150 KB，30 fps 要每秒搬約 4.6 MB，只有 SPI 的速度夠；用 DMA 把 frame buffer 直接送出，CPU 才有空算下一幀（可用雙緩衝）。若用中斷逐 byte 送，CPU 會被打斷到沒時間做事。
   - **(c) 收銀機主機 → UART（經 USB-TTL 或 RS-232/RS-485）+ 中斷或 DMA 環形接收**：標準點對點、主機端好接（虛擬 COM 埠）、可自訂指令協定；接收用中斷放進 ring buffer，或用 DMA 循環模式 + 閒置線偵測（IDLE interrupt）接收不定長度封包。協定要有長度、CRC、序號與逾時重送，並在主機端做冪等處理。

3. **OTA 設計**：
   - **(a) 不變磚**：A/B 雙 slot；新版完整下載到非運行 slot 並驗證**簽章 + 雜湊**後，才標記 pending；bootloader 開新版時遞增試開計數，新版通過自我檢查（能連上雲端、感測器可讀）才寫入 confirmed；當機或看門狗重置超過上限就自動回滾舊 slot。狀態區用「兩份 + 序號 + CRC」確保寫到一半斷電也能選到有效狀態。bootloader 本身不透過 OTA 更新（或也做雙份）。加上防降版計數器防止刷回舊版。
   - **(b) 分批發布**：灰度 / 金絲雀（第 90 堂）：先 1%（20 台，最好挑內部或配合度高的店），觀察回報的重開原因、confirm 率、心跳；再 10%、50%、100%。設定自動停止條件（例如回滾率超過 2% 就暫停推送）。更新時間錯開，避免全部同時下載打爆伺服器（加隨機抖動，第 77 堂），並避開營業尖峰。
   - **(c) 正確餵狗**：不要在計時器中斷或單一任務裡無條件餵狗。讓每個關鍵任務（網路、感測、UI）各自定期設定「存活位元」，由監督任務確認**所有位元都到齊**才餵狗並清除位元；網路任務若卡死，位元不再出現，看門狗逾時重置，配合 OTA 的試開計數就會觸發回滾。重開後把重置原因與卡在哪個任務一起上報雲端。

</details>
