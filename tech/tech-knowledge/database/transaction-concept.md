---
title: 事务的概念
notebook: 专业知识
section: 数据库
source: OneNote 本地全文索引导出
---

# 事务的概念

> **一句话**：事务是「一组要么全成功要么全失败的操作」，ACID 是它的四条保证；隔离级别则是「在并发性能和数据一致性之间选一个折中点」。

## 事务是什么

事务（Transaction）是数据库中**不可再分的最小逻辑工作单元**。一个事务里可以包含若干条 SQL，这些 SQL 要么全部提交生效，要么全部回滚撤销，数据库不会停在「执行了一半」的中间状态。

最经典的例子是转账：A 给 B 转 100 元，必然包含两条 UPDATE：

```sql
BEGIN;
UPDATE account SET balance = balance - 100 WHERE id = 'A';  -- 扣款
UPDATE account SET balance = balance + 100 WHERE id = 'B';  -- 入账
COMMIT;
```

如果扣款成功而入账失败，钱就凭空消失了——事务存在的意义就是杜绝这种状态。

```mermaid
flowchart LR
    A[BEGIN 开始事务] --> B[执行 SQL 1]
    B --> C[执行 SQL 2]
    C --> D[执行 SQL n]
    D --> E{全部成功?}
    E -->|是| F[COMMIT 提交<br/>持久化生效]
    E -->|否| G[ROLLBACK 回滚<br/>撤销全部修改]
    F --> H[事务结束]
    G --> H
```

图解说明：

- 事务的边界由 `BEGIN`（或 `START TRANSACTION`）和 `COMMIT` / `ROLLBACK` 显式划定；自动提交模式下每条 SQL 自己就是一个事务。
- 回滚不是「手工把数据改回去」，而是数据库靠 undo log 记录的前镜像把修改撤销，所以回滚是可靠的。
- 事务结束前，其他事务（取决于隔离级别）可能看得到也可能看不到中间状态，这就是并发问题产生的根源。
- 长事务是生产事故的常见来源：它会长时间持有锁、阻止 undo log 回收、撑大 undo 表空间。

## ACID 四个特性

```mermaid
mindmap
  root((ACID))
    A 原子性 Atomicity
      全成功或全失败
      靠 undo log 回滚
      中途出错自动撤销
    C 一致性 Consistency
      约束不被破坏
      主键/外键/唯一/检查约束
      业务层面的守恒
    I 隔离性 Isolation
      并发事务互不干扰
      靠锁 + MVCC 实现
      由隔离级别调节强弱
    D 持久性 Durability
      提交后永久生效
      靠 redo log 崩溃恢复
      fsync 落盘保证
```

图解说明：

- **原子性**的实现载体是 undo log：每条修改都记下「修改前的值」，回滚时按相反顺序重放即可还原。
- **持久性**的实现载体是 redo log：提交时先把修改写进日志并 fsync，再异步刷数据页；崩溃后靠 redo log 重放恢复。
- **一致性**是目的，前三个特性（A、I、D）都是为了一致性服务；它既包括数据库约束，也包括业务不变量（总金额不变）。
- **隔离性**是最灵活的一条，数据库提供了从低到高四个级别，让你在性能和一致之间自己选。

## 三种并发问题

| 问题 | 含义 | 典型场景 |
|---|---|---|
| 脏读（Dirty Read） | 读到了别的事务**未提交**的数据 | A 改了余额没提交，B 读到了；A 回滚后 B 读的是错的 |
| 不可重复读（Non-repeatable Read） | 同一事务内两次读**同一行**结果不同 | A 第一次读余额 100，B 提交修改为 50，A 第二次读变 50 |
| 幻读（Phantom Read） | 同一事务内两次按**同一条件范围查询**，行数变了 | A 查 `age < 30` 得 3 行，B 插入一行并提交，A 再查得 4 行 |

```text
脏读（读到未提交）
  T1: UPDATE balance=50 (未提交) ─────────────┐
  T2:         SELECT balance → 得到 50（脏）   │
  T1: ROLLBACK ───────────────────────────────┘  T2 手里是错数据

不可重复读（同一行两次读不同）
  T1: SELECT balance → 100 ────────────┐
  T2:        UPDATE balance=50; COMMIT │
  T1: SELECT balance → 50 ← 变了 ──────┘

幻读（同一范围两次行数不同）
  T1: SELECT COUNT(*) WHERE age<30 → 3 ─────┐
  T2:        INSERT (age=25); COMMIT          │
  T1: SELECT COUNT(*) WHERE age<30 → 4 ← 变了┘
```

图解说明：

- 脏读和不可重复读都发生在**同一行**上，区别是「读到的是未提交还是已提交的数据」。
- 幻读发生在**范围**上：新插入的行让原本不存在的记录「凭空出现」，这是行级锁挡不住的（需要间隙锁 / 谓词锁）。
- 不可重复读可以靠「锁住这一行不让别人改」解决，幻读必须靠「锁住一个范围 / 记录间隙」解决。
- 更弱的还有「丢失更新」（两个事务都基于旧值写回，后写覆盖先写），它需要乐观锁版本号或悲观锁 select ... for update 来防。

## 四个隔离级别

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 实现要点 |
|---|---|---|---|---|
| 读未提交 Read Uncommitted | 会 | 会 | 会 | 读不加锁，直接读最新版本 |
| 读已提交 Read Committed | 不会 | 会 | 会 | 读快照为「语句开始时」；Oracle/PostgreSQL 默认 |
| 可重复读 Repeatable Read | 不会 | 不会 | 标准会 / MySQL InnoDB 不会 | 读快照为「事务开始时」；MySQL 默认，靠 MVCC + 间隙锁 |
| 可串行化 Serializable | 不会 | 不会 | 不会 | 全部加锁或 SSI，读写互相阻塞 |

```mermaid
flowchart TD
    A[选择隔离级别] --> B{能容忍读到未提交数据?}
    B -->|能| C[读未提交<br/>几乎不用]
    B -->|不能| D{需要同一事务内<br/>重复读结果一致?}
    D -->|不需要| E[读已提交 RC<br/>Oracle / PostgreSQL 默认]
    D -->|需要| F{能容忍幻读?}
    F -->|能| G[可重复读 RR<br/>MySQL InnoDB 默认]
    F -->|不能| H[可串行化<br/>性能最差但最安全]
```

图解说明：

- 级别越高并发性能越差、一致性越强；**读已提交（RC）** 是多数数据库的默认，**可重复读（RR）** 是 MySQL InnoDB 的默认。
- 关于「RR 下是否会有幻读」：SQL 标准认为会；MySQL InnoDB 用 MVCC（快照读）+ 间隙锁（当前读）基本消除了幻读，这是实现细节而非标准保证。
- RC 和 RR 的核心差别在 MVCC 的**快照创建时机**：RC 每条语句建一次快照，RR 在事务第一次读时建一次并复用。
- 越高的级别锁的范围越大、持有越久，热点行上容易出现锁等待甚至死锁。

## MVCC：让读不再阻塞写

MVCC（Multi-Version Concurrency Control，多版本并发控制）的思路是：写操作不覆盖旧数据，而是**产生新版本**，读操作去读某个时间点的快照。

```text
undo log 版本链（trx_id 事务号，db_roll_ptr 指向前一版本）

  主记录（当前版本）
  ┌────┬──────────┬──────────────┬──────────────┐
  │ id │ balance  │ trx_id       │ db_roll_ptr  │
  │ 1  │ 50       │ 105          │ ────────┐    │
  └────┴──────────┴──────────────┘         │    │
                                            ▼    │
  undo log 中的历史版本                       │
  ┌────┬──────────┬──────────────┬──────────────┐
  │ 1  │ 100      │ 104          │ ────────┐    │
  └────┴──────────┴──────────────┘         │    │
                                            ▼    │
  ┌────┬──────────┬──────────────┬──────────────┐
  │ 1  │ 200      │ 98           │ NULL（链尾）  │
  └────┴──────────┴──────────────┴──────────────┘

ReadView（读视图）决定「当前事务能看到哪个版本」
  m_ids:     创建 ReadView 时还活跃的事务 ID 集合
  min_trx_id: m_ids 中的最小值
  max_trx_id: 下一个将分配的事务 ID
  creator_trx_id: 创建该 ReadView 的事务 ID

  可见性判断：
    trx_id == creator_trx_id        → 可见（自己改的）
    trx_id <  min_trx_id            → 可见（读视图前已提交）
    trx_id >= max_trx_id            → 不可见（读视图后开启的）
    min_trx_id <= trx_id < max_trx_id
        trx_id 在 m_ids 中          → 不可见（当时未提交）
        不在 m_ids 中               → 可见（当时已提交）
  不可见 → 顺着 db_roll_ptr 找上一版本，重复判断
```

图解说明：

- 版本链是「当前记录 + undo log 里的历史版本」串成的一条链，`db_roll_ptr` 就是指向上一版本的指针。
- ReadView 是判断「某个版本对当前事务是否可见」的依据，四个字段配合就能算出可见性。
- 找版本的过程是「从最新往旧走」，第一次遇到可见版本就返回，这个查找成本就是 undo 链的长度。
- MVCC 实现了「读不阻塞写、写不阻塞读」，这就是快照读（普通 SELECT）性能好的原因。

### 快照读 vs 当前读

```mermaid
sequenceDiagram
    participant T1 as 事务 T1 (RR)
    participant DB as InnoDB
    participant T2 as 事务 T2
    Note over T1: BEGIN，第一次 SELECT → 建立 ReadView
    T1->>DB: SELECT balance (快照读)
    DB-->>T1: 返回 100（按 ReadView 找版本）
    T2->>DB: UPDATE balance = 50
    T2->>DB: COMMIT
    T1->>DB: SELECT balance (快照读)
    DB-->>T1: 仍返回 100（快照不变 → 可重复读）
    T1->>DB: SELECT balance FOR UPDATE (当前读)
    DB-->>T1: 返回 50（读最新并加锁）
```

图解说明：

- **快照读**（普通 SELECT）走 MVCC，读的是 ReadView 决定的历史版本，不加锁。
- **当前读**（`SELECT ... FOR UPDATE`、`SELECT ... LOCK IN SHARE MODE`、UPDATE、DELETE）读最新已提交版本并加锁。
- 这就是 RR 级别下「普通 SELECT 前后两次结果一样、但 UPDATE 改的是最新数据」这种看似矛盾现象的根源。
- 在 RR 级别下如果先 SELECT 再 UPDATE，UPDATE 用的是最新值（当前读），可能导致「丢失更新」。

## 锁：并发控制的另一条腿

| 锁类型 | 作用 | 兼容性 |
|---|---|---|
| 共享锁 S（读锁） | 允许别人读，不允许别人写 | S 与 S 兼容，S 与 X 互斥 |
| 排他锁 X（写锁） | 自己能读能写，别人都不能 | X 与任何锁都互斥 |
| 意向共享锁 IS | 表级标记：「下面有行加了 S 锁」 | 避免逐行检查表锁 |
| 意向排他锁 IX | 表级标记：「下面有行加了 X 锁」 | 同上 |
| 记录锁 Record Lock | 锁住索引上的一条记录 | 行级 |
| 间隙锁 Gap Lock | 锁住记录之间的空隙，防插入（防幻读） | RR 级别下生效 |
| 临键锁 Next-Key Lock | 记录锁 + 间隙锁，InnoDB RR 的默认行锁 | 行级 |

```text
锁的兼容性矩阵
              已持有 S     已持有 X
  申请 S  →    ✓ 兼容      ✗ 互斥
  申请 X  →    ✗ 互斥      ✗ 互斥

行锁加在索引上，不是加在数据行上
  ┌────┬──────────────────────────────────────┐
  │ id │ 索引树叶子节点                         │
  │ 10 │ [10][20]     ← 记录锁锁住 20            │
  │ 20 │              间隙锁锁住 (20,30) 之间    │
  │ 30 │ [30]         ← 临键锁 = (20,30] 区间   │
  └────┴──────────────────────────────────────┘
  → 没有索引时 InnoDB 只能锁全表，退化成表锁
```

图解说明：

- S/X 锁的互斥关系决定了「读读不冲突、读写/写写冲突」这条基本规则。
- 意向锁是表级标记，作用是让「加表锁」时不必遍历所有行去判断有没有行锁，大幅降低开销。
- 间隙锁锁的是「记录之间的空隙」，阻止其他事务在这个范围内插入，从而防止幻读；这是 RR 级别才有的行为。
- 索引是加锁的前提：没有命中索引时 InnoDB 会锁住所有扫描到的行，实际效果接近表锁，热点表上很危险。

### 死锁与避免

```mermaid
flowchart LR
    A[T1 持有 id=1 的 X 锁] --> B[T1 申请 id=2 的 X 锁]
    B --> C[阻塞等待 T2]
    D[T2 持有 id=2 的 X 锁] --> E[T2 申请 id=1 的 X 锁]
    E --> F[阻塞等待 T1]
    C -.-> G[互相等待 → 死锁]
    F -.-> G
    G --> H[数据库检测到<br/>回滚代价小的事务]
```

图解说明：

- 死锁的四个必要条件：互斥、持有并等待、不可抢占、循环等待；数据库通常靠「检测 + 回滚」而不是预防。
- 最有效的规避手段是**固定加锁顺序**：所有事务都按 id 从小到大（或从大到小）操作资源，循环等待就不会形成。
- 缩短事务持续时间、减少一次事务里锁定的行数，也能显著降低死锁概率。
- 应用侧遇到死锁错误（MySQL 错误码 1213）应当重试整个事务，而不是直接报错。

## undo log 与 redo log

```text
写一条 UPDATE balance = 50 WHERE id = 1 的全过程

  1. 先写 undo log（记录前镜像）        → 保证原子性（能回滚）
     ┌───────────────────────────────────────┐
     │ undo: {id:1, balance: 100（旧值）}     │
     └───────────────────────────────────────┘

  2. 修改 Buffer Pool 里的数据页（内存）
     ┌───────────────────────────────────────┐
     │ Buffer Pool 页: balance 100 → 50       │
     └───────────────────────────────────────┘

  3. 写 redo log（记录后镜像）
     ┌───────────────────────────────────────┐
     │ redo: {id:1, balance: 50（新值）}      │
     └───────────────────────────────────────┘

  4. redo 刷盘（innodb_flush_log_at_trx_commit=1 时提交即 fsync）
     → 保证持久性（崩溃后能重放）

  5. 异步：后台线程把脏页刷回磁盘数据文件

崩溃恢复：
  磁盘数据页可能还是旧值 100
  → 重放 redo log → 恢复到 50  ✓
  → 未提交的事务用 undo log 回滚  ✓
```

图解说明：

- **undo log（回滚日志）**记的是「修改前的样子」，用于回滚和构建 MVCC 版本链，所以它不能被太早删除。
- **redo log（重做日志）**记的是「修改后的样子」，用于崩溃恢复；WAL（Write-Ahead Logging）要求日志先于数据页落盘。
- redo log 是**循环写**的固定大小文件（ib_logfile），写满后覆盖；undo log 存在 undo 表空间里，随事务提交后逐步回收。
- 「先日志后数据」是 WAL 的核心：只要 redo 落盘了，即使数据页没刷，崩溃后也能重放出来。

## 两阶段提交（内部 2PC）

MySQL InnoDB 的事务提交要和 binlog 保持一致（主从复制依赖 binlog），所以引入内部两阶段提交：

```mermaid
sequenceDiagram
    participant A as 应用
    participant E as InnoDB 引擎
    participant B as binlog
    participant D as 磁盘 redo
    A->>E: COMMIT
    Note over E: 阶段一 Prepare
    E->>D: 写 redo log，标记 prepare
    E->>B: 写 binlog 并 fsync
    Note over E: 阶段二 Commit
    E->>D: 写 redo log，标记 commit
    E-->>A: 返回提交成功
    Note over D: 崩溃恢复时：<br/>redo=prepare 且 binlog 完整 → 提交<br/>redo=prepare 且 binlog 缺失 → 回滚
```

图解说明：

- **prepare 阶段**把 redo log 落盘但标记为「未提交」，此时事务还没有真正生效。
- **写 binlog** 是分界点：binlog 是否完整决定了崩溃后这个事务是提交还是回滚。
- **commit 阶段**把 redo log 标记为已提交，事务真正生效。
- 崩溃恢复规则保证了 InnoDB 和 binlog 的一致性，这是主从复制不出错的基础。

### 分布式两阶段提交

在分库分表 / 微服务场景下，跨多个参与者的事务用 XA 两阶段提交：

```mermaid
sequenceDiagram
    participant TM as 事务管理器 TM
    participant R1 as 参与者 A（订单库）
    participant R2 as 参与者 B（库存库）
    Note over TM,R2: 阶段一：Prepare 投票
    TM->>R1: Prepare
    TM->>R2: Prepare
    R1-->>TM: Yes（已锁资源，日志落盘）
    R2-->>TM: Yes
    Note over TM,R2: 阶段二：Commit / Rollback
    TM->>R1: Commit
    TM->>R2: Commit
    R1-->>TM: ACK
    R2-->>TM: ACK
```

图解说明：

- 协调者（TM）先问所有参与者「准备好了吗」，只有全部说 Yes 才发 Commit，否则全部 Rollback。
- 缺点是**同步阻塞**：参与者在 prepare 后一直持有资源，等协调者发指令，协调者单点故障会导致参与者长期锁住。
- 折中方案：超时自动回滚、TCC（Try-Confirm-Cancel）、本地消息表、可靠消息最终一致性。
- Saga 是长事务的另一种思路：把一个大事务拆成若干小事务，每步都有补偿操作，失败时反向补偿。

## 常见误区

- **「RR 级别完全没有幻读」**：MySQL InnoDB 靠 MVCC + 间隙锁基本消除，但这是实现细节；其他数据库的 RR 仍可能有幻读。
- **「事务越大越好」**：恰恰相反，长事务会长时间持锁、阻塞 undo 回收、撑大 undo 表空间，应当尽量缩短。
- **「加了事务就安全」**：事务只保证 ACID，防不了并发下的丢失更新；乐观锁（版本号）或悲观锁仍需要显式使用。
- **「COMMIT 后数据就一定在磁盘上」**：取决于 `innodb_flush_log_at_trx_commit` 和 `sync_binlog` 的配置，设为 1 才保证每次提交都 fsync。
- **「MySQL 的 MVCC 没有锁」**：MVCC 只服务快照读；当前读和写操作照样要加锁。

## 相关笔记

- 无（本主题暂无其他笔记）
