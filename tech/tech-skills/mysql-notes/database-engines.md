---
title: 数据库引擎
notebook: 专业技能
section: MySql
source: OneNote 本地全文索引导出
---

# 数据库引擎

> **一句话**：MySQL 的存储引擎是**可插拔、表级**的；5.5 起默认 InnoDB，新表一律用 InnoDB，MyISAM 只留给只读归档与遗留兼容。

## 〇、全景：SQL 层与存储层如何分工

```mermaid
flowchart TD
    A[客户端 SQL] --> B[连接器]
    B --> C[分析器<br/>词法/语法解析]
    C --> D[优化器<br/>选索引 定执行计划]
    D --> E[执行器<br/>调用 Handler API]
    E --> F{表用什么引擎?}
    F -->|InnoDB| G[行锁 + MVCC + 事务]
    F -->|MyISAM| H[表锁 无事务]
    F -->|MEMORY| I[内存 哈希索引]
    F -->|CSV / ARCHIVE| J[交换 / 归档]
    G --> G1[聚簇索引 B+ 树<br/>主键叶子存整行]
    G --> G2[redo / undo / doublewrite]
    H --> H1[.MYD 数据 + .MYI 索引<br/>索引存物理偏移量]
    I --> I1[重启即清空]
    J --> J1[不支持事务]
    E --> K[服务器层 binlog<br/>与引擎无关 供复制与 PITR]
```

图解说明：

- **优化器与执行器只通过统一的 Handler API 向下调用**，它们不知道也不关心数据怎么存、怎么加锁——这正是引擎可插拔的前提。
- 引擎的选择是**表级**的：同一个库里的不同表可以用不同引擎，甚至能互相 `JOIN`（语法允许，但事务语义不一致，生产中应避免）。
- 服务器层的 **binlog 与引擎无关**，负责主从复制与 PITR；引擎层的 redo/undo 只在 InnoDB 内部生效，这两层日志职责不同，不要混淆。
- 选型的实质是选一组**能力包**：事务、锁粒度、崩溃恢复、索引组织方式、并发写能力，InnoDB 在这五项上全面领先。

MySQL 与其他关系型数据库最大的架构差异在于**存储引擎（Storage Engine）可插拔**：SQL 层（解析器、优化器、执行器）与存储层分离，同一个实例里的不同表可以使用不同的引擎。原文只记了两个名字——**MyISAM** 与 **InnoDB**——它们确实是最重要的一对，但要把选型讲清楚，还需要了解各自的底层机制、锁与事务模型，以及 MySQL 8.0 之后引擎格局的变化。

## 一、背景：什么是存储引擎

在 MySQL 中，一条 `SELECT` 的执行链路大致是：

```text
客户端 → 连接器 → 分析器 → 优化器 → 执行器 → 存储引擎（读取/写入数据）
```

优化器与执行器只通过统一的接口（Handler API）向下调用，具体数据怎么存、怎么加锁、支不支持事务、索引是什么结构，全由存储引擎决定。因此：

- **同一张表的建表语句**里可以指定 `ENGINE=xxx`；
- 不同引擎的表可以放在同一个库里，甚至相互 `JOIN`；
- 引擎的选择是**表级**的，不是库级的（虽然库有默认引擎）。

```sql
-- 建表时指定引擎
CREATE TABLE t (id INT PRIMARY KEY, name VARCHAR(50)) ENGINE=InnoDB;

-- 查当前默认引擎
SHOW VARIABLES LIKE 'default_storage_engine';

-- 改已存在表的引擎（会重建表，大表慢且锁表）
ALTER TABLE t ENGINE=MyISAM;

-- 查看表实际使用的引擎
SHOW TABLE STATUS FROM mydb\G
-- 或
SELECT TABLE_NAME, ENGINE FROM information_schema.TABLES WHERE TABLE_SCHEMA = 'mydb';
```

从 MySQL 5.5 起，**默认引擎就是 InnoDB**（5.5 之前默认是 MyISAM），8.0 中 MyISAM 已基本处于"仅兼容保留"地位。

## 二、MyISAM

### 2.1 定位与特点

MyISAM 是 MySQL 早期的默认引擎，特点：

- **不支持事务**（无 ACID，无回滚）；
- **只有表级锁**（table-level locking）：读加共享表锁、写加排他表锁，写操作会阻塞该表的所有读；
- **不支持外键**;
- **不支持崩溃安全恢复**：服务器异常退出后表可能损坏，需要 `REPAIR TABLE` 或 `myisamchk`；
- **支持全文索引**（FULLTEXT）——在 MySQL 5.6 之前这是 MyISAM 的独门优势；
- **非聚簇索引**：数据与索引分离，`.MYD` 存数据、`.MYI` 存索引；
- **表级计数优化**：维护了一个"表总行数"计数器，**不带 WHERE 的 `SELECT COUNT(*)` 是 O(1)**（InnoDB 不行）；
- **占用空间相对较小**，`PACK_KEYS`、压缩表（`myisampack`）可以进一步压缩；
- 支持 `INSERT DELAYED`（历史特性，现已基本弃用）。

### 2.2 文件结构

一个 MyISAM 表在数据目录下对应三个文件（5.7 及更早）：

```text
t.frm   -- 表结构定义
t.MYD   -- 数据文件（MyISAM Data）
t.MYI   -- 索引文件（MyISAM Index）
```

MySQL 8.0 用数据字典（`mysql.ibd` 中的 SDI）取代了 `.frm`，但 MyISAM 的 `.MYD`/`.MYI` 数据文件仍在。

### 2.3 MyISAM 的并发问题

表级锁的典型后果：

```sql
-- 会话 A
LOCK TABLES t WRITE;   -- 独占表锁

-- 会话 B
SELECT * FROM t;       -- 阻塞，直到 A 释放
```

即使不加显式锁，MyISAM 的 `UPDATE`/`INSERT` 也会隐式加表级写锁，高并发写入时读请求排队，吞吐急剧下降。这是 MyISAM 在互联网场景被淘汰的直接原因。

MyISAM 有一个"并发插入"（concurrent insert）优化：当表中间没有空洞时，读的同时允许在末尾追加插入。一旦表因删除/更新出现空洞，该优化失效。**具体行为与 `concurrent_insert` 参数有关，以具体版本为准。**

### 2.4 适用场景

- 只读或读多写极少的数据（如静态字典表、归档数据）；
- 需要频繁执行不带 WHERE 的 `COUNT(*)` 的场景；
- 对事务、外键、崩溃恢复没有要求；
- 老系统兼容（遗留表迁移成本高于收益时保留）。

### 2.5 MyISAM 维护命令

```sql
-- 检查表是否损坏
CHECK TABLE t;

-- 修复表（会占用较长时间，且修复期间表不可用）
REPAIR TABLE t;

-- 优化表（整理碎片、回收空间）
OPTIMIZE TABLE t;
```

命令行工具：

```bash
myisamchk /var/lib/mysql/mydb/t.MYI        # 检查
myisamchk -r /var/lib/mysql/mydb/t.MYI     # 修复（需先停库）
```

## 三、InnoDB

### 3.1 定位与特点

InnoDB 是 MySQL 5.5 起的默认引擎，也是现在的事实标准，特点：

- **支持事务**：ACID 特性，提供 `READ COMMITTED`、`REPEATABLE READ`（默认）、`SERIALIZABLE` 隔离级别；
- **行级锁**（row-level locking），并支持**意向锁**、**间隙锁（gap lock）**、**临键锁（next-key lock）**；
- **支持外键**约束（`FOREIGN KEY`）；
- **崩溃恢复**：通过 **redo log**（重做日志）保证持久性，**undo log**（回滚日志）保证原子性与 MVCC；
- **聚簇索引（clustered index）**：主键索引的叶子节点直接存放整行数据；
- **MVCC**（多版本并发控制）：读不加锁，通过 undo log 版本链 + ReadView 实现一致性非锁定读；
- **缓冲池（Buffer Pool）**：按页缓存数据与索引，默认页大小 16KB；
- 支持**自适应哈希索引**、**change buffer**（插入缓冲）、**doublewrite buffer**（双写缓冲，防页损坏）；
- 支持**在线 DDL**、**表空间压缩**、**全文索引**（5.6+）、**空间索引**（5.7+）。

### 3.2 聚簇索引与二级索引

这是 InnoDB 与 MyISAM 最核心的结构差异。

- **聚簇索引**：InnoDB 表的数据按主键组织成一棵 B+ 树，**主键索引叶子节点存的就是整行数据**。因此表数据本身就是一个 B+ 树；
- **二级索引（辅助索引）**：叶子节点存的是 **主键值**，而不是行指针；
- 查询二级索引时如果需要的列不在索引里，会先在二级索引找到主键，再回聚簇索引取整行——这就是**回表**；
- **覆盖索引**（covering index）：如果查询的列都在二级索引里（包括主键），就不需要回表，`EXPLAIN` 中会显示 `Using index`。

```sql
-- 示例：二级索引 + 回表
CREATE TABLE user (
  id   BIGINT PRIMARY KEY,
  name VARCHAR(50),
  age  INT,
  KEY idx_name (name)
) ENGINE=InnoDB;

-- 需要回表（age 不在 idx_name 中）
SELECT id, name, age FROM user WHERE name = 'tom';

-- 覆盖索引，不回表（Extra: Using index）
SELECT id, name FROM user WHERE name = 'tom';
```

MyISAM 则是**非聚簇**：索引文件里存的是数据文件的物理偏移量，索引与数据完全分离，查找时多一次磁盘随机读。

```text
InnoDB —— 聚簇索引（主键 B+ 树的叶子就是整行数据）

        主键索引 B+ 树                     二级索引 idx_name
              [ 10 | 20 ]                        [ tom | zoe ]
             /          \                        /          \
      [1|2|3|4]      [21|22|23]            [amy|bob]      [zed|zzz]
      ↓ 叶子存整行                          ↓ 叶子只存 主键值
  ┌──────────────────────┐              ┌──────────────────────┐
  │id=1, name=tom, age=20│              │name=amy  → id=1      │
  │id=2, name=bob, age=25│              │name=bob  → id=2      │
  └──────────────────────┘              └──────────────────────┘
        ▲ 数据就在这棵树里                      │
        └────────── 回表（再查一次主键树）───────┘
                    若所需列都在二级索引里 → 覆盖索引，不回表

MyISAM —— 非聚簇（索引与数据分离）

   .MYI 索引文件                        .MYD 数据文件
  [ tom | zoe ]                       ┌──────────────────────┐
   /        \                         │偏移 0: id=1 name=tom │
 [amy|bob]  [zed|zzz]   ──物理偏移──▶ │偏移 64: id=2 name=bob│
  叶子存「偏移量」                     └──────────────────────┘
  → 每次命中索引后都要再去数据文件做一次随机读
```

图解说明：

- InnoDB 的表数据**本身就是一棵按主键组织的 B+ 树**，主键索引叶子节点直接存整行；因此「没有显式主键时自动生成 6 字节隐藏 `ROW_ID`」会白白浪费有序性，也让二级索引都要指向它。
- 二级索引叶子只存**主键值**，所以查非索引列必须**回表**——多一次 B+ 树查找；把条件列与返回列一起放进联合索引形成**覆盖索引**，就能避免回表（`EXPLAIN` 显示 `Using index`）。
- MyISAM 的索引叶子存的是**数据文件的物理偏移量**，索引与数据彻底分离，命中索引后还要去 `.MYD` 做一次随机读，且数据行位置变动（碎片整理后）会影响索引。
- 推论：**主键要显式定义且尽量自增/趋势递增**，随机主键会造成页分裂与碎片，这是 InnoDB 特有的性能坑。

### 3.3 事务与锁

InnoDB 的锁体系要点：

| 锁类型 | 说明 |
| --- | --- |
| 共享锁（S）/ 排他锁（X） | 行级基本锁，`SELECT ... FOR SHARE` / `FOR UPDATE` |
| 意向锁（IS / IX） | 表级标记，表明事务打算在表内某些行上加 S/X 锁，用于快速判断表锁是否冲突 |
| 记录锁（Record Lock） | 锁住索引上的一条记录 |
| 间隙锁（Gap Lock） | 锁住索引记录之间的间隙，防止幻读 |
| 临键锁（Next-Key Lock） | 记录锁 + 间隙锁，RR 隔离级别下的默认行锁形态 |
| 插入意向锁 | INSERT 时的特殊间隙锁 |

示例：

```sql
-- 显式加排他锁（当前读）
SELECT * FROM user WHERE id = 1 FOR UPDATE;

-- 显式加共享锁
SELECT * FROM user WHERE id = 1 FOR SHARE;   -- 8.0 语法；5.7 用 LOCK IN SHARE MODE

-- 自动提交关闭后演示事务
BEGIN;
UPDATE user SET age = age + 1 WHERE id = 1;
-- 此时行被 X 锁住，其他事务修改同一行会等待
COMMIT;
```

**间隙锁带来的"坑"**：在 RR 隔离级别下，`UPDATE ... WHERE age = 20` 如果 `age` 上没有索引（或走了范围扫描），可能锁住整个范围甚至全表，导致并发插入被大量阻塞。所以"**该建索引就建索引**"在 InnoDB 下不只是性能问题，也是锁粒度问题。`SHOW ENGINE INNODB STATUS` 可以查看最近的锁等待与死锁信息。

```text
InnoDB 锁的层次与「索引决定锁范围」

  表级：  IS / IX 意向锁（只做标记，让表锁冲突判断不必逐行扫描）
            │ 表级 S / X 锁与它们互斥
            ▼
  行级：  落在「索引记录」上，而不是数据行上
            ├ Record Lock  记录锁：锁住索引上的一条记录
            ├ Gap Lock     间隙锁：锁住两条索引记录之间的空隙，防幻读
            └ Next-Key Lock 临键锁 = Record + Gap，RR 下默认形态

  有索引时（age 上有 idx_age，值 10 | 20 | 30）：
     UPDATE ... WHERE age = 20
     → 只锁 (10,20] 这一个区间，同区间外的插入不受影响   ← 锁范围小

  无索引时（age 上没有索引）：
     UPDATE ... WHERE age = 20
     → 全表扫描，所有记录与间隙都被锁住 ≈ 锁全表
     → 并发 INSERT 大面积阻塞，甚至出现死锁            ← 锁范围爆炸

  排查入口：
     SHOW ENGINE INNODB STATUS\G                看 LATEST DETECTED DEADLOCK
     SELECT * FROM performance_schema.data_locks;       -- 8.0
     SELECT * FROM performance_schema.data_lock_waits;  -- 8.0
```

图解说明：

- 意向锁是**表级标记**，作用是让「要不要加表锁」的判断不必逐行扫描，自身不阻塞行的读写。
- 行锁是**加在索引记录上**的，所以「有没有合适索引」直接决定锁范围——这是 InnoDB 最反直觉也最重要的一点。
- 有索引时 `WHERE age = 20` 只锁一个区间；无索引时退化为全表扫描，**所有记录与间隙都被锁住**，等价于锁表，并发插入大面积阻塞。
- 死锁时 InnoDB 会自动检测并回滚代价较小的事务（`ERROR 1213`）；定位手段是 `SHOW ENGINE INNODB STATUS` 的 `LATEST DETECTED DEADLOCK` 段，8.0 还可查 `performance_schema.data_locks` / `data_lock_waits`（5.7 是 `information_schema.INNODB_LOCKS` / `INNODB_LOCK_WAITS`，**以具体版本为准**）。

**死锁**：InnoDB 能自动检测死锁并回滚代价较小的事务（报错 `ERROR 1213 (40001): Deadlock found when trying to get lock`）。排查手段：

```sql
SHOW ENGINE INNODB STATUS\G          -- 看 LATEST DETECTED DEADLOCK 段
SELECT * FROM performance_schema.data_locks;        -- 8.0
SELECT * FROM performance_schema.data_lock_waits;   -- 8.0
```

**版本敏感**：8.0 中 `performance_schema.data_locks` / `data_lock_waits` 取代了 5.7 的 `information_schema.INNODB_LOCKS` / `INNODB_LOCK_WAITS`；8.0.13+ 还支持 `NOWAIT` 与 `SKIP LOCKED`（`SELECT ... FOR UPDATE SKIP LOCKED` 适合做任务队列）。**以具体版本为准。**

### 3.4 MVCC 与隔离级别

InnoDB 的 MVCC 依赖三个结构：

- 隐藏列：`DB_TRX_ID`（最后修改该行的事务 ID）、`DB_ROLL_PTR`（指向 undo log 的指针）；
- **undo log**：保存行的历史版本，形成版本链；
- **ReadView**：事务快照读时生成的可见性判断依据。

四个隔离级别：

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 说明 |
| --- | --- | --- | --- | --- |
| READ UNCOMMITTED | 可能 | 可能 | 可能 | 基本不用 |
| READ COMMITTED (RC) | 不会 | 可能 | 可能 | 每次语句都生成新 ReadView，锁粒度更小、并发更好 |
| REPEATABLE READ (RR) | 不会 | 不会 | 靠间隙锁基本避免 | **MySQL 默认**，快照读复用同一 ReadView |
| SERIALIZABLE | 不会 | 不会 | 不会 | 所有读加锁，并发最差 |

MySQL 的 RR 与 SQL 标准略有差异：它通过快照读 + 临键锁在很大程度上避免了幻读，因此很多场景下可以放心用默认 RR。但注意"快照读看不到幻行、当前读仍可能受影响"这类细节，**具体行为以具体版本为准**。

```text
MVCC 版本链与 ReadView 可见性判断

  当前行记录（聚簇索引叶子）
  ┌────────┬──────────┬───────────┬────────────┐
  │ id=1   │ age=20   │ DB_TRX_ID │ DB_ROLL_PTR│
  └────────┴──────────┴───────────┴─────┬──────┘
                                        │ 回滚指针
                                        ▼
                                 undo log 版本 1
                        ┌────────┬──────────┬───────────┬───────────┐
                        │ id=1   │ age=18   │ trx=101   │ roll_ptr ─┼──┐
                        └────────┴──────────┴───────────┴───────────┘  │
                                                                       ▼
                                                                undo log 版本 2
                                                      ┌────────┬────────┬─────────┐
                                                      │ id=1   │ age=15 │ trx=100 │
                                                      └────────┴────────┴─────────┘

  事务 trx=102 做快照读 → 生成 ReadView{m_ids, min_trx_id, max_trx_id, creator_trx_id}
     ↓ 沿版本链从新到旧逐个判断
     DB_TRX_ID 是生成 ReadView 时未提交的事务？ → 不可见，继续往旧版本走
     DB_TRX_ID < min_trx_id（生成时已提交）？   → 可见，返回该版本
     ⇒ 快照读不加锁，读到的是「该事务视角下的一致性历史版本」
  当前读（SELECT ... FOR UPDATE / UPDATE / DELETE）不看 ReadView，直接读最新版本并加锁
```

图解说明：

- MVCC 的三个零件：**隐藏列**（`DB_TRX_ID` 记录最后修改的事务、`DB_ROLL_PTR` 指向 undo）、**undo log 版本链**、**ReadView** 可见性判断。
- 快照读沿版本链**从新往旧**找到第一个「对该事务可见」的版本，因此读不加锁也不会阻塞写——这就是 InnoDB 并发好的关键。
- **RC 与 RR 的核心差别就是 ReadView 的生成时机**：RC 每条语句都生成新 ReadView（能读到别人刚提交的数据 → 不可重复读），RR 复用事务首次快照读的 ReadView（可重复读）。
- 快照读解决的是「读不阻塞写」，但 `UPDATE`/`DELETE`/`SELECT ... FOR UPDATE` 走**当前读**，读的是最新版本并加锁，仍会与并发写互相等待。

### 3.5 崩溃恢复与日志

- **redo log**：物理日志（记录"某个数据页的某处做了什么修改"），循环写入，用于崩溃后重放，保证 **D（持久性）**；
- **undo log**：逻辑日志（记录反向操作），用于事务回滚和 MVCC 版本链，保证 **A（原子性）**；
- **binlog**：MySQL **服务器层**的逻辑日志，与引擎无关，用于主从复制与 PITR；
- **doublewrite buffer**：写数据页前先写一份到 doublewrite 区，避免"部分写"（torn page）导致的数据损坏。

`innodb_flush_log_at_trx_commit` 是持久性与性能的关键权衡（取值 0/1/2，1 为默认最安全）；`sync_binlog` 控制 binlog 刷盘策略。"双一"（两者都为 1）最安全但最慢。**默认取值随版本变化，以具体版本为准。**

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器层
    participant I as InnoDB
    participant D as 磁盘
    C->>S: UPDATE t SET age=30 WHERE id=1
    S->>I: 进入事务，定位记录
    I->>I: 写 undo log（逻辑反向操作）
    I->>I: 修改 Buffer Pool 中的数据页（内存）
    I->>D: 写 redo log 并 fsync（提交前）
    I->>I: 写 doublewrite buffer → 再写数据页（后台刷脏）
    S->>D: 写 binlog 并 fsync
    S->>I: 提交事务（两阶段提交）
    I-->>C: OK
    Note over I,D: 崩溃恢复：redo 重放已提交事务，undo 回滚未提交事务
```

图解说明：

- 提交路径上的三份日志各有分工：**undo** 保证原子性（回滚 + MVCC 版本链）、**redo** 保证持久性（物理日志，循环写入）、**binlog** 是服务器层逻辑日志，供主从复制与 PITR。
- **redo 与 binlog 走两阶段提交**，目的是保证「引擎里的事务」与「复制出去的日志」一致，避免主从数据分叉；`innodb_flush_log_at_trx_commit` 与 `sync_binlog` 同时为 1 即「双一」，最安全也最慢。
- **doublewrite buffer** 解决的是「部分写」问题：数据页写一半断电会得到损坏页，先写一份到 doublewrite 区再写正式位置，恢复时可用完整副本校验修复。
- 崩溃恢复时 redo 只重放**已提交**的事务，未提交的事务靠 undo 回滚，所以断电最多丢「未提交」的部分——只要双一配置成立。

### 3.6 表空间

InnoDB 的存储结构：

```text
表空间 (tablespace)
  └ 段 (segment)
      └ 区 (extent, 默认 1MB = 64 个 16KB 页)
          └ 页 (page, 默认 16KB)
              └ 行 (row)
```

- **系统表空间** `ibdata1`：5.7 及更早中包含数据字典、undo、doublewrite 等；
- **独立表空间**：每个表一个 `.ibd` 文件（`innodb_file_per_table=ON`，5.6.6+ 默认开启），删除表时空间可回收；
- MySQL 8.0 引入了**通用表空间**（general tablespace）、**临时表空间**、**undo 表空间**，并用**数据字典**取代了 `.frm`。

碎片与空间回收：删除数据不会立即把 `.ibd` 文件还给操作系统，需要 `OPTIMIZE TABLE t`（对 InnoDB 会重建表）或 `ALTER TABLE t ENGINE=InnoDB`。

## 四、MyISAM vs InnoDB 对比

| 对比项 | MyISAM | InnoDB |
| --- | --- | --- |
| 事务 | 不支持 | 支持（ACID） |
| 锁粒度 | 表级锁 | 行级锁 + 意向锁 + 间隙锁 |
| 外键 | 不支持 | 支持 |
| 崩溃恢复 | 不支持（可能损坏） | 支持（redo/undo + doublewrite） |
| 索引结构 | 非聚簇（索引与数据分离） | 聚簇索引（主键叶子存整行） |
| `COUNT(*)` 无 WHERE | O(1)（有计数器） | 需扫描索引（不维护精确计数） |
| 全文索引 | 支持（早） | 5.6+ 支持 |
| 空间索引 | 不支持 | 5.7+ 支持 |
| 表文件 | `.MYD` + `.MYI` (+`.frm`) | `.ibd`（或共享表空间） |
| MVCC | 无 | 有 |
| 并发写 | 差（表锁） | 好（行锁） |
| 占用空间 | 较小，可压缩 | 相对较大 |
| 适用场景 | 只读/归档/老系统兼容 | 绝大多数 OLTP 业务 |

**结论**：除非有明确理由（如遗留系统、无事务要求的纯只读表），新表一律用 InnoDB。MySQL 8.0 中 MyISAM 虽仍存在，但仅用于系统内部表（如 `mysql.user` 相关历史表已逐步迁出）与兼容目的，官方文档明确不建议用于新业务。

```mermaid
flowchart TD
    A[新建一张表，选什么引擎?] --> B{是新建业务表?}
    B -->|是| C[直接 InnoDB<br/>默认即 InnoDB，无需显式指定]
    B -->|遗留迁移/特殊用途| D{需要事务 / 行锁 / 外键?}
    D -->|需要| C
    D -->|不需要| E{崩溃后能丢数据吗?}
    E -->|不能| C
    E -->|能| F{并发写多不多?}
    F -->|多| C
    F -->|几乎没有<br/>纯只读归档| G{需要 O(1) 的<br/>无 WHERE COUNT(*)?}
    G -->|需要| H[MyISAM<br/>有行数计数器]
    G -->|不需要| I{用途?}
    I -->|与外部交换数据| J[CSV<br/>不支持索引]
    I -->|日志归档| K[ARCHIVE<br/>高压缩 只支持 INSERT/SELECT]
    I -->|临时中间表| L[MEMORY<br/>重启即清空 哈希索引]
    I -->|多表合并视图| M[MRG_MYISAM]
    I -->|其他| C
    H --> N[注意：无事务/表锁/崩溃可能损坏]
    C --> O[要点：显式主键 趋势递增<br/>WHERE 建索引缩小锁范围<br/>覆盖索引减少回表]
```

图解说明：

- 决策树的主干只有一句：**新表一律 InnoDB**。所有分支都是「为什么不选 InnoDB」的例外，例外必须能说清理由。
- 三个硬性否决项——**要事务、要行锁级并发、不能丢数据**——任意一条成立就只能是 InnoDB；MyISAM 的表级锁在高并发写下吞吐会断崖式下降。
- MyISAM 仅剩的独特优势是「不带 WHERE 的 `COUNT(*)` 是 O(1)」与压缩能力，对应纯只读归档与静态字典表；一旦有写入需求，它的优势就被表锁抵消。
- 选定 InnoDB 后还有三条配套动作：**显式主键且趋势递增**（避免页分裂与隐藏 `ROW_ID`）、**给 WHERE 条件建索引**（缩小间隙锁范围，也是锁粒度问题）、**用覆盖索引减少回表**。

## 五、典型示例

### 5.1 查看实例中的引擎分布

```sql
-- 支持哪些引擎（DEFAULT 表示默认引擎）
SHOW ENGINES;

-- 输出示例（字段含义：Engine / Support / Comment / Transactions / XA / Savepoints）
-- +--------------------+---------+----------------------------------------------------------------+--------------+------+------------+
-- | InnoDB             | DEFAULT | Supports transactions, row-level locking, and foreign keys     | YES          | YES  | YES        |
-- | MRG_MYISAM         | YES     | Collection of identical MyISAM tables                          | NO           | NO   | NO         |
-- | MEMORY             | YES     | Hash based, stored in memory, useful for temporary tables      | NO           | NO   | NO         |
-- | MyISAM             | YES     | MyISAM storage engine                                          | NO           | NO   | NO         |
-- | CSV                | YES     | CSV storage engine                                             | NO           | NO   | NO         |
-- | ARCHIVE            | YES     | Archive storage engine                                         | NO           | NO   | NO         |
-- +--------------------+---------+----------------------------------------------------------------+--------------+------+------------+

-- 各库各表用的什么引擎
SELECT TABLE_SCHEMA, ENGINE, COUNT(*) AS cnt
FROM information_schema.TABLES
WHERE TABLE_TYPE = 'BASE TABLE'
GROUP BY TABLE_SCHEMA, ENGINE
ORDER BY TABLE_SCHEMA, ENGINE;
```

### 5.2 同一张表用两种引擎的行为差异

```sql
CREATE TABLE t_myisam (id INT PRIMARY KEY, v VARCHAR(10)) ENGINE=MyISAM;
CREATE TABLE t_innodb (id INT PRIMARY KEY, v VARCHAR(10)) ENGINE=InnoDB;

INSERT INTO t_myisam VALUES (1,'a'),(2,'b'),(3,'c');
INSERT INTO t_innodb VALUES (1,'a'),(2,'b'),(3,'c');

-- COUNT(*)：MyISAM 直接读计数器，InnoDB 需扫描
SELECT COUNT(*) FROM t_myisam;
SELECT COUNT(*) FROM t_innodb;

-- 事务：MyISAM 无法回滚
BEGIN;
DELETE FROM t_myisam WHERE id = 1;
ROLLBACK;
SELECT COUNT(*) FROM t_myisam;   -- 仍然是 2，删除已生效

BEGIN;
DELETE FROM t_innodb WHERE id = 1;
ROLLBACK;
SELECT COUNT(*) FROM t_innodb;   -- 恢复为 3，删除被撤销
```

### 5.3 观察聚簇索引与回表

```sql
CREATE TABLE user (
  id   BIGINT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(50) NOT NULL,
  age  INT,
  KEY idx_name (name)
) ENGINE=InnoDB;

EXPLAIN SELECT id, name, age FROM user WHERE name = 'tom';
-- type: ref, key: idx_name, Extra: （可能为空，说明需要回表）

EXPLAIN SELECT id, name FROM user WHERE name = 'tom';
-- Extra: Using index   —— 覆盖索引，不回表
```

### 5.4 MyISAM 转 InnoDB

```sql
-- 先评估：有没有 MyISAM 特有依赖（全文索引老语法、压缩表）
ALTER TABLE old_myisam_table ENGINE=InnoDB;

-- 大表建议用在线 DDL 工具，避免长时间锁表
-- pt-online-schema-change --alter "ENGINE=InnoDB" D=mydb,t=old_myisam_table --execute
```

注意事项：转换后 `COUNT(*)` 变慢、空间变大、锁粒度变化，可能需要重新评估索引与查询。

### 5.5 观察锁与并发

```sql
-- 会话 A（先关闭自动提交）
SET autocommit = 0;
BEGIN;
UPDATE user SET age = 30 WHERE id = 1;

-- 会话 B
UPDATE user SET age = 31 WHERE id = 1;   -- 阻塞等待

-- 会话 A
COMMIT;
-- 会话 B 此时获得锁并完成

-- 查看当前锁等待（8.0）
SELECT * FROM performance_schema.data_lock_waits\G
SELECT * FROM performance_schema.data_locks\G
```

## 六、常见问题与注意事项

1. **`SELECT COUNT(*)` 在 InnoDB 很慢**：InnoDB 不维护精确行数统计。优化手段：改用 `EXPLAIN` 估算行数、加合适的二级索引、引入汇总表/计数器，或业务上接受近似值。`information_schema.TABLES.TABLE_ROWS` 只是估算值，不能用于精确统计。

2. **MyISAM 表损坏**：服务器异常断电后常见 `Table 'xxx' is marked as crashed`。用 `CHECK TABLE` / `REPAIR TABLE` 或 `myisamchk` 修复。这也是不要在生产使用 MyISAM 的重要理由。

3. **MyISAM 的"隐式表锁"**：任何写操作都会阻塞读，高并发下表现很差。压测时如果 TPS 上不去又没发现慢查询，先看引擎。

4. **InnoDB 没有显式主键怎么办**：InnoDB 会自动生成一个 6 字节的隐藏 `ROW_ID` 作为聚簇索引，并用它组织数据，导致无法利用主键有序性、且二级索引都要指向它。**强烈建议每张 InnoDB 表都有显式主键**，并尽量用自增/趋势递增的值（避免随机主键导致页分裂与碎片）。

5. **二级索引"回表"变慢**：给高频查询建覆盖索引，或把条件与返回列一起放进联合索引。

6. **不同引擎的表互相 JOIN**：语法上允许，但事务语义不一致（MyISAM 不参与事务、不能回滚），**生产中应避免**。同时注意临时表引擎（`internal_tmp_mem_storage_engine` / `default_tmp_storage_engine`）也可能影响性能。

7. **`MEMORY` 引擎数据易丢**：表数据在内存里，MySQL 重启即清空，且不支持 `BLOB`/`TEXT`（旧版本），索引默认是哈希索引。适合临时中间表，不适合持久化数据。

8. **CSV / ARCHIVE / MERGE 等引擎**：CSV 用于与外部交换数据（不支持索引）；ARCHIVE 高压缩、只支持 INSERT/SELECT、适合日志归档；MRG_MYISAM 把多张 MyISAM 表合并成一张视图。它们都**不支持事务**，用途特定。

9. **MySQL 8.0 的变化**：默认引擎仍是 InnoDB；数据字典（SDI）取代 `.frm`；系统表基本全部迁到 InnoDB；`INNODB_LOCKS` 等老视图被 performance_schema 取代。升级时引擎相关的行为差异**以具体版本为准**。

10. **`ALTER TABLE ... ENGINE=xxx` 的代价**：会重建整张表并重建索引，大表耗时且期间锁表。生产环境优先使用 `pt-online-schema-change` 或 `gh-ost`。

11. **不要用引擎做"性能优化"**：多数"MyISAM 比 InnoDB 快"的说法来自早期无事务、简单查询的场景。在现代版本与真实并发负载下，InnoDB 的行锁与 MVCC 通常更占优。

## 七、小结

- MySQL 的存储引擎是**可插拔、表级**的；5.5 起默认 InnoDB，8.0 中 MyISAM 仅作兼容保留；
- **MyISAM**：无事务、表级锁、无崩溃恢复、非聚簇索引、`COUNT(*)` O(1)、可压缩；只适合只读/归档/遗留兼容；
- **InnoDB**：事务 + 行锁 + 外键 + MVCC + redo/undo + doublewrite + 聚簇索引，是绝大多数 OLTP 场景的唯一正确选择；
- 选型关键判据：要不要事务？并发写多不多？崩溃后能不能丢数据？要不要外键？
- 优化要点：InnoDB 表必须有显式主键、用覆盖索引减少回表、给 WHERE 条件建索引以缩小锁范围；
- 系统变量、视图名、锁相关 SQL 都随版本变化，**落地前以具体版本为准**。

## 相关笔记

- [mysql-创建用户](mysql-create-user.md)
- [mysql-备份](mysql-backup.md)
- [mysql-密码过期](mysql-password-expiry.md)
- [命令行创建database](create-database-cli.md)
- [redis-redis 命令](../redis-notes/redis-commands.md)
