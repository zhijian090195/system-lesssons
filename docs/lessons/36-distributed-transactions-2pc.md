# 第 36 堂：分散式交易與兩階段提交（2PC）

> **位置**：資料庫系統的最後一堂，也是通往「共識層」的橋。第 34 堂複寫讓資料有多份，第 35 堂分片讓資料分到多台機器；可是一筆交易如果同時要改**兩個分片**（或兩個服務的資料庫），要怎麼保證「要嘛全部成功、要嘛全部失敗」？這就是**分散式交易**，最經典的協定是**兩階段提交（Two-Phase Commit, 2PC）**。下一堂開始第四部分：共識層。

## 0. 先公布第 35 堂測驗答案

1. **Cosmos DB 用 `date` 當 partition key 為何 429？** 同一天的所有寫入都落在同一個邏輯分區，全部打到一個實體分區；RU 是平均分配到各實體分區的，單一分區上限遠小於總配額，所以總用量不高卻一直被限流，這是典型的順序寫入熱點。改用 `sensorId`，或合成 key 如 `sensorId-yyyyMM`（也可用階層式 partition key），兼顧分散和常見查詢。
2. **`hash % 4` 變 `hash % 5` 為何 DB 爆量？** 約 80% 的 key 換了機器，快取幾乎全部失效，請求全部 miss 打到資料庫（cache stampede）。Redis Cluster 固定 16,384 個 hash slot，`CRC16(key) % 16384` 永遠不變，加機器只搬一部分 slot，客戶端收到 `MOVED`/`ASK` 再更新地圖。
3. **依商品 ID 查訂單的兩種索引**：**本地次要索引**是每個分片自己建 `product_id` 索引，寫入便宜，查詢要對所有分片 scatter-gather，延遲被最慢的分片拖累。**全域次要索引**是另建一份按 `product_id` 分片的索引，查詢只問一個分片，但每筆下單要多寫一個分片；要強一致就得用分散式交易（就是今天的 2PC），通常改成非同步（CDC／訊息佇列），代價是索引短暫落後。

## 1. 問題：單機的原子性到了多機就失效

單機資料庫靠 WAL（第 26 堂）實現原子性：commit 記錄寫進日誌那一刻，交易就算成功。只有**一個**決定點。

現在想像轉帳：Alice 在分片 A，Bob 在分片 B。

```
分片 A: UPDATE accounts SET balance = balance - 100 WHERE id = 'alice';
分片 B: UPDATE accounts SET balance = balance + 100 WHERE id = 'bob';
```

如果各自 commit：A 成功、B 因為違反約束（或當機）失敗，錢就憑空消失了。我們需要一個方法讓**多個獨立的節點對「commit 或 abort」達成同一個決定**，而且這個決定不能反悔。

## 2. 2PC 的角色與流程

- **協調者（Coordinator）**：發起並主導交易的節點，常是應用伺服器裡的交易管理器或某個資料庫節點。
- **參與者（Participant）**：每個被這筆交易動到的分片／資料庫。

```mermaid
sequenceDiagram
    participant C as 協調者
    participant A as 參與者 A
    participant B as 參與者 B
    Note over C,B: 前面已各自執行 SQL（持有鎖、尚未 commit）
    C->>A: PREPARE
    C->>B: PREPARE
    A-->>C: YES（已寫 prepare 記錄到 WAL）
    B-->>C: YES
    Note over C: 把「COMMIT」決定寫進自己的日誌（commit point）
    C->>A: COMMIT
    C->>B: COMMIT
    A-->>C: ACK
    B-->>C: ACK
```

**第一階段：Prepare（投票）**
協調者問每個參與者：「你能保證 commit 嗎？」參與者檢查約束、把交易的所有變更和一筆 **prepare 記錄** fsync 到 WAL，然後回 **YES**。回 YES 是一個**承諾**：從此之後，就算當機重啟，只要協調者說 commit，它**一定**做得到；它也**不能自己決定 abort**。任一方回 NO 或逾時，協調者就決定 abort。

**第二階段：Commit／Abort（執行決定）**
全部 YES，協調者先把「COMMIT」寫進**自己的日誌**（這一刻叫 **commit point**，交易從此就是成功的），再通知所有參與者。參與者真正 commit、釋放鎖、回 ACK。如果某個參與者這時剛好掛了，協調者會**不斷重試**，直到它回來為止。

關鍵在於有兩個「不可反悔點」：參與者回 YES、協調者寫下決定。這兩個承諾讓多機的原子性成立。

## 3. 2PC 的致命弱點：協調者當機，參與者卡住

最麻煩的情境：參與者都回了 YES，然後**協調者在送出決定前當機**。

參與者此時處於 **in-doubt（不確定）** 狀態：

- 它不能 commit：也許別的參與者回了 NO，協調者其實決定了 abort。
- 它不能 abort：也許協調者已經寫下 COMMIT，其他參與者已經 commit 了。
- 它只能**等協調者回來**，同時**一直持有鎖**。

被鎖住的列，其他交易全部卡住（第 30 堂的 2PL：鎖要到 commit/abort 才放）。協調者如果是硬碟壞掉、日誌丟了，管理員就得手動決定（PostgreSQL 的 `COMMIT PREPARED` / `ROLLBACK PREPARED`），還可能做錯。

所以 2PC 是**阻塞式（blocking）協定**：它保證**安全性**（大家決定一致），但不保證**活性**（一定能做完）。協調者是單點故障。

> 「把協調者也複製多份，用多數決選出新的協調者並保留決定」，這就是共識演算法（Paxos/Raft）。Google Spanner 就是讓每個參與者本身是一個 Paxos 群組，再在上面跑 2PC，這樣「參與者掛掉」和「協調者掛掉」都不會讓交易永遠卡住。我們第 41-43 堂會講。

（還有一個 3PC 嘗試解決阻塞，但它假設網路延遲有上限，現實中的網路分割會讓它出錯，實務上幾乎沒人用。）

## 4. 2PC 的其他代價

- **慢**：至少兩輪網路往返，加上每個參與者和協調者都要 fsync。延遲 = 最慢的參與者。
- **鎖持有時間長**：從 prepare 到收到決定，鎖都不能放，吞吐量下降。
- **放大故障**：任何一個參與者掛掉或變慢，整筆交易都受影響。參與者越多，成功機率越低。

這也是為什麼第 35 堂說「能不跨分片就不跨分片」：好的 shard key 讓大部分交易只碰一個分片（例如多租戶系統按 `tenant_id` 分片，一個租戶的交易永遠在同一個分片）。

## 5. 實務中的 2PC

- **資料庫內建**：PostgreSQL 的 `PREPARE TRANSACTION 'tx1'` → `COMMIT PREPARED 'tx1'`（要設 `max_prepared_transactions` > 0）；MySQL 的 `XA START / XA PREPARE / XA COMMIT`。
- **分散式資料庫內部**：CockroachDB、TiDB（Percolator 模型）、Spanner、YugabyteDB 都在跨分片交易時跑 2PC 的變形，幫你處理好了。
- **跨異質系統的 XA**：Java 的 JTA、**C# 的 `TransactionScope`**。在 .NET Framework 裡，如果一個 `TransactionScope` 裡開了兩個不同資料庫的連線，交易會自動**升級成 MSDTC 分散式交易**，背後就是 2PC。很多人第一次遇到「為什麼程式突然要求開 MSDTC 服務」就是這個原因。.NET Core/.NET 5+ 在 Windows 上從 .NET 7 才重新支援分散式交易，Linux 容器上不支援，這也是一種提示：**微服務不鼓勵用 XA**。

```csharp
using var scope = new TransactionScope();
using (var c1 = new SqlConnection(ordersDb)) { c1.Open(); /* 寫訂單 */ }
using (var c2 = new SqlConnection(inventoryDb)) { c2.Open(); /* 扣庫存 → 升級成分散式交易（2PC） */ }
scope.Complete();
```

## 6. 微服務的替代方案：不用 2PC 也要一致

每個微服務有自己的資料庫（Database per Service），跨服務用 2PC 會讓服務互相鎖死，所以實務上用**最終一致性**的模式：

**① Saga**：把大交易拆成一連串本地交易，每步都有對應的**補償動作**。

```mermaid
flowchart LR
    A[建立訂單<br/>PENDING] --> B[扣款]
    B --> C[扣庫存]
    C -->|失敗| D[退款（補償）]
    D --> E[取消訂單（補償）]
    C -->|成功| F[訂單 CONFIRMED]
```

- **編排式（Orchestration）**：一個中央協調器（如 Temporal、AWS Step Functions、Azure Durable Functions）依序呼叫各服務並在失敗時跑補償。
- **協作式（Choreography）**：各服務發事件、聽事件自己決定下一步（Kafka、RabbitMQ）。
- 代價：沒有隔離性，中間狀態（已扣款、未扣庫存）別人看得到；補償要自己設計，而且「已寄出的 email」補償不了。

**② Transactional Outbox**：解決「寫資料庫 + 發訊息」的雙寫問題。在**同一個本地交易**裡寫業務資料和一筆 outbox 記錄，再由背景程式（或 Debezium 讀 WAL 做 CDC）把 outbox 送到 Kafka。訊息可能送重複，所以消費端要**冪等**（用 message id 去重）。

```go
tx, _ := db.BeginTx(ctx, nil)
tx.ExecContext(ctx, "INSERT INTO orders(id, ...) VALUES($1, ...)", id)
tx.ExecContext(ctx, "INSERT INTO outbox(id, topic, payload) VALUES($1, 'order.created', $2)", uuid.New(), payload)
tx.Commit() // 一次本地交易：要嘛兩筆都在，要嘛都不在
// 背景 relay：SELECT ... FROM outbox WHERE sent = false → 送 Kafka → 標記 sent
```

**③ TCC（Try-Confirm-Cancel）**：應用層的 2PC。Try 先預留資源（凍結 100 元、預扣庫存），全部成功再 Confirm，否則 Cancel 釋放。比 Saga 隔離性好，但每個服務要實作三個 API。

## 7. 什麼時候用哪個？

| 情境 | 選擇 |
|---|---|
| 同一個資料庫內 | 本地交易，別想太多 |
| 分散式 SQL（TiDB、CockroachDB、Spanner） | 交給資料庫內建的分散式交易 |
| 跨微服務、可接受短暫不一致 | Saga + Outbox + 冪等消費 |
| 跨服務、需要預留資源（金流、訂票） | TCC |
| 跨異質資料庫、強一致必要、規模不大 | XA/2PC（小心協調者單點） |

## 8. 一句話總結

**2PC 讓多個節點先投票（prepare，承諾一定能 commit）、再由協調者寫下決定並通知大家，換來跨機的原子性；代價是慢、長時間持鎖，而且協調者在投票後當機會讓參與者卡在 in-doubt 狀態。要讓協調者本身也能容錯，就需要共識演算法；在微服務世界則常改用 Saga、Outbox、TCC 換取可用性。**

## 9. 小測驗

1. 2PC 中，參與者 A 和 B 都已回覆 YES，協調者寫下 COMMIT 決定、送出 COMMIT 給 A 後就當機了，B 沒收到任何決定。B 能自己 commit 嗎？能自己 abort 嗎？這時 B 持有的鎖會怎樣？協調者重啟後怎麼收尾？
2. 你的 .NET 訂單服務在建立訂單後要發一則 `OrderCreated` 訊息到 RabbitMQ。現在的程式是「先 `SaveChanges()` 再 `Publish()`」。這樣會出什麼問題？改成「先 Publish 再 SaveChanges」能解決嗎？你會怎麼設計？
3. 一個訂機票 Saga：①建立訂單 → ②扣款 → ③向航空公司開票。步驟 ③ 失敗了，請寫出補償順序。另外，在補償完成前，使用者查詢自己的帳戶看到「已扣款但沒有機票」，這違反了 ACID 的哪個字母？有什麼方法緩解？

<details><summary>參考答案</summary>

1. **B 不能自己 commit，也不能自己 abort**：它回了 YES 就失去單方面決定權。它不知道協調者的決定（也許是 commit，也許有人回 NO 而決定 abort），只能處於 in-doubt 狀態等待，而且**一直持有鎖**，其他要動那些列的交易全部卡住（這正是 2PC 的阻塞問題）。B 也可以去問 A（cooperative termination）：A 已 commit，B 就能放心 commit；但若 A 也不知道，還是只能等。**協調者重啟後**讀自己的日誌，看到 COMMIT 決定，就重新送 COMMIT 給所有還沒 ACK 的參與者（A 收到重複的 COMMIT 也沒關係，要冪等），收齊 ACK 後寫一筆 END 記錄、清掉這筆交易。
2. **先 SaveChanges 再 Publish**：存檔成功後程式當機或 RabbitMQ 連不上，訊息就丟了，下游（庫存、通知）永遠不知道這筆訂單。**先 Publish 再 SaveChanges**：訊息送出後存檔失敗（約束違反、DB 當機），下游處理了一筆根本不存在的訂單，更糟。兩者都是雙寫問題，資料庫和 broker 之間沒有共同的交易。**設計**：Transactional Outbox。在同一個 EF Core 交易（同一個 `SaveChanges()`）裡寫 `Orders` 和 `OutboxMessages`；背景的 `BackgroundService`（或 Debezium CDC）讀 outbox 送到 RabbitMQ，成功後標記已送。這是 at-least-once，消費端用 message id 去重做到冪等。MassTransit、NServiceBus、CAP 這類框架都有內建 outbox。
3. **補償順序**（反向）：③ 開票失敗本身不用補償 → 補償 ② **退款** → 補償 ① **取消訂單**（標記為 CANCELLED，通常不直接刪除，保留紀錄）。**違反的是 I（Isolation，隔離性）**：Saga 的每一步都是獨立 commit 的本地交易，中間狀態別人看得到。**緩解**：(a) 語意鎖：訂單維持 `PENDING` 狀態，UI 顯示「處理中」而不是「已完成」；(b) 調整順序，把最可能失敗、又無法補償的步驟往前放，或改成 TCC 先「預授權凍結款項」（Try），開票成功才真正請款（Confirm），失敗就解凍（Cancel），使用者看到的是「預授權」而不是「已扣款」；(c) 補償動作要可重試、冪等，並設定逾時與人工處理的告警。

</details>
