---
title: Mysql<备份>
notebook: 专业技能
section: MySql
source: OneNote 本地全文索引导出
---

# Mysql<备份>

> **一句话**：备份选型先定 RPO/RTO——小库用 Navicat 转储或 `mysqldump --single-transaction`，大库用物理备份（XtraBackup），真正的安全网是「定期全量 + 持续 binlog + 异地存放 + 定期还原演练」，没验证过的备份等于没有备份。

备份是数据库运维里"平时看不见、出事时决定生死"的一环。MySQL 的备份方式很多：逻辑备份（mysqldump、MySQL Shell 的 dump）、物理备份（Percona XtraBackup、MySQL Enterprise Backup）、快照（文件系统/LVM/云盘快照），以及最省事的 GUI 工具导出。本文先保留原文的 Navicat 方案，再系统展开各条路线的原理、命令与注意事项。

## 一、原文要点

> 直接使用 navicat 导出结构和数据，导出的 .sql 文件可以直接用作备份。

这是最简单、门槛最低的方式：在 Navicat 中右键数据库 → 转储 SQL 文件（Dump SQL File）→ 选择"结构和数据"，即可得到一个包含 `CREATE TABLE` 与 `INSERT` 语句的 `.sql` 文件。该文件既能存档，也能直接用 `mysql` 命令行导入还原，属于**逻辑备份**。

它的优点是零学习成本、跨版本兼容性好、文件可读可 diff；缺点是大库导出/导入很慢、占用大量磁盘与单线程时间、备份期间不加锁可能拿到不一致的数据。因此它适合**小库、开发环境、迁移场景**，不适合 TB 级生产库或需要分钟级 RTO 的场景。

## 二、核心概念：备份的分类

### 2.1 逻辑备份 vs 物理备份

| 维度 | 逻辑备份 | 物理备份 |
| --- | --- | --- |
| 备份内容 | SQL 语句（DDL + INSERT）或逻辑数据 | 数据文件（.ibd、.frm/.sdi、redo/undo、系统表空间） |
| 代表工具 | mysqldump、mysqlpump、MySQL Shell util.dumpInstance | XtraBackup、MySQL Enterprise Backup、文件拷贝 |
| 速度 | 慢（需要把数据读出来再序列化） | 快（接近磁盘拷贝） |
| 体积 | 通常更大（文本 + 可能的重复内容） | 接近实际数据大小 |
| 跨版本/跨平台 | 兼容性好，可导入到不同版本、不同引擎 | 强依赖版本与平台，通常只能原地恢复 |
| 可读性 | 人可读，便于排查与部分恢复 | 二进制，不可读 |
| 恢复粒度 | 可精确到表、甚至某几条语句 | 通常是整实例 |

### 2.2 全量 / 增量 / 差异

- **全量备份（Full Backup）**：备份当前所有数据，恢复最简单，但耗时耗空间。
- **增量备份（Incremental）**：只备份上次全量或增量以来变化的部分。物理增量通常依赖 LSN（Log Sequence Number）或页变更；逻辑增量通常借助 **binlog**。
- **差异备份（Differential）**：备份上次全量以来的所有变化，恢复时只需"全量 + 最后一个差异"，比增量链短。

MySQL 生态里最常见的组合是：**定期全量（mysqldump 或 XtraBackup）+ 持续 binlog 归档**，靠 binlog 做时间点恢复（PITR，Point-In-Time Recovery）。

### 2.3 热备 / 温备 / 冷备

- 冷备：停库后拷贝文件，一致性最好，但对业务有中断。
- 温备：备份期间加锁只读（如 mysqldump 的 `--lock-all-tables`）。
- 热备：在线备份，不阻塞读写（XtraBackup、InnoDB 的 MVCC 配合 mysqldump `--single-transaction`）。

InnoDB 支持热备，MyISAM 不支持（MyISAM 只有表级锁，做不到真正热备）。

### 2.4 RPO 与 RTO

选备份方案前先问两个问题：

- **RPO（Recovery Point Objective）**：能容忍丢多少数据？只做每日全量 = 最坏丢一天；全量 + binlog = 可做到秒级。
- **RTO（Recovery Time Objective）**：能容忍多久恢复？逻辑导入几亿行可能需要数小时；物理恢复通常快得多。

### 备份方式的分类全景

```mermaid
mindmap
  root(("MySQL 备份"))
    按内容
      逻辑备份
        mysqldump
        mysqlpump
        MySQL Shell dumpInstance
      物理备份
        XtraBackup
        Enterprise Backup
        文件拷贝
      快照
        LVM / 文件系统
        云盘快照
    按范围
      全量
      增量
        物理 LSN
        逻辑 binlog
      差异
    按影响
      冷备 停库拷贝
      温备 加锁只读
      热备 在线不阻塞
    按目标
      RPO 丢多少数据
      RTO 多久恢复
```

图解说明：

- 四个维度是**正交**的：一次具体备份可以同时是「逻辑 + 全量 + 热备」，也可以是「物理 + 增量 + 热备」，选型时先按 RPO/RTO 定范围与频率，再定内容与影响。
- 逻辑/物理是影响最大的一个维度：它同时决定了速度、体积、跨版本能力与恢复粒度，其余三个维度基本只是参数。
- 增量在 MySQL 生态里主要靠 binlog（逻辑重放）实现，物理增量则靠页 LSN；两者不能混用同一条恢复链。
- 「热备」只对 InnoDB 成立：MyISAM 只有表级锁，做不到真正的不阻塞热备。

```text
时间线：全量 + binlog 做 PITR（时间点恢复）

 12-01 02:00        12-01 10:30           12-01 11:00
     │                   │                     │
     ▼                   ▼                     ▼
 ┌────────┐      ┌──────────────┐      ┌──────────────┐
 │ 全量备份 │      │ 误删表 DROP   │      │ 故障被发现    │
 │ full.sql│      │              │      │              │
 └────────┘      └──────────────┘      └──────────────┘
     │                   │
     └──── binlog.000012 持续归档（事件流） ────┐
                                               │
 恢复顺序：                                     │
   1) 还原 full.sql（回到 12-01 02:00 的状态）   │
   2) mysqlbinlog --stop-datetime="12-01 10:29:59" ◄─┘
      把 02:00 → 误操作之前的 binlog 重放完
   → 数据回到误操作前一秒，误删被"跳过"

 若只有全量、没有 binlog：最坏情况丢掉 02:00 → 现在 的全部数据
```

图解说明：

- 这张时间线解释了「为什么只做全量备份不够」：全量只能把数据带回备份那一刻，之后的写入全靠 binlog 补。
- 恢复是「先还原全量、再重放 binlog 到指定时间点/位点」，顺序不能颠倒，重放的终点必须卡在误操作**之前**。
- binlog 是恢复的**手段**而非备份本身：数据文件损坏且没有全量时，单靠 binlog 无法重建。
- 找到误操作的精确位点是关键——先把 `mysqlbinlog` 输出导成文本，定位到那条 `DROP TABLE` 的 position，再用 `--stop-position` 截断。

## 三、详细用法

### 3.1 Navicat 导出（原文方案）

操作路径（不同版本菜单文字略有差异，以实际版本为准）：

1. 左侧连接中选中目标数据库 → 右键 → **转储 SQL 文件** → **结构和数据**（或"仅结构"）；
2. 选择保存路径，等待导出完成；
3. 还原时，右键数据库 → **运行 SQL 文件**，选中 `.sql` 即可。

命令行等价的还原方式：

```bash
# 把 Navicat 导出的 .sql 文件导入到指定库
mysql -u root -p target_db < backup.sql
```

注意事项：

- 导出"结构和数据"时，Navicat 通常会带上 `SET FOREIGN_KEY_CHECKS=0` 之类的头尾语句以避免外键顺序问题；如果文件里没有，导入大库时可能出现外键约束失败。
- 导出期间数据库若在写入，得到的是**不一致快照**。对 InnoDB 建议在导出选项里启用事务一致性（等价于 `--single-transaction`），或在业务低峰期操作。
- 文件里常含 `DROP TABLE IF EXISTS`，导入会覆盖同名表，务必确认目标库是空库或可覆盖。

### 3.2 mysqldump（最常用的逻辑备份）

`mysqldump` 是 MySQL 自带的命令行工具，把库表导出成 SQL 文本。

常用参数：

- `-u` / `-p`：用户名与密码（`-p` 后不跟值则交互输入，避免密码进 shell 历史）；
- `--databases db1 db2` / `--all-databases`：指定库或全实例；
- `--single-transaction`：在**一个事务**内导出，对 InnoDB 实现一致性快照，**不锁表**（这是热备的关键）；对 MyISAM 无效；
- `--master-data`（5.7 及更早）/ `--source-data`（8.0.26+）：把 binlog 位点写进 dump 文件头部，搭建主从或做 PITR 时必需；参数值与可用版本**以具体版本为准**；
- `--routines` / `--triggers` / `--events`：导出存储过程、触发器、事件（默认不含存储过程与事件）；
- `--hex-blob`：二进制字段以十六进制导出，避免乱码；
- `--quick`：逐行取数而不是一次性读进内存，大表必备；
- `--no-data`：只导结构；`--no-create-info`：只导数据；
- `--extended-insert`（默认开启）：多行合并成一条 INSERT，文件更小、导入更快。

示例：

```bash
# 备份单个库（InnoDB，事务一致性，不锁表），并记录 binlog 位点
mysqldump -u root -p --single-transaction --routines --triggers --events \
  --hex-blob --master-data=2 --databases mydb > mydb_$(date +%Y%m%d_%H%M%S).sql

# 备份全部数据库
mysqldump -u root -p --single-transaction --all-databases > all_$(date +%F).sql

# 只导结构
mysqldump -u root -p --no-data mydb > mydb_schema.sql

# 只导数据
mysqldump -u root -p --no-create-info mydb > mydb_data.sql

# 直接压缩，减少磁盘占用
mysqldump -u root -p --single-transaction mydb | gzip > mydb.sql.gz
```

输出说明：命令成功时终端几乎没有输出（mysqldump 只在出错时打印信息），可检查生成文件大小与尾部是否包含 `-- Dump completed on ...` 来确认完整性。

还原：

```bash
# 还原 gzip 压缩的备份
gunzip < mydb.sql.gz | mysql -u root -p mydb

# 还原单库备份（dump 里带 CREATE DATABASE/USE 时不需要指定库名）
mysql -u root -p < mydb_20241201_020000.sql
```

### 3.3 物理备份（XtraBackup 等）

`mysqldump` 在大库上太慢时，需要物理备份。Percona XtraBackup 是社区最常用的免费方案，通过读取 InnoDB 数据页并在备份期间持续拷贝 redo log 来保证一致性，备份过程不阻塞业务。

典型流程（不同版本命令行参数有差异，**以具体版本为准**）：

```bash
# 1) 全量备份
xtrabackup --backup --user=root --password=*** \
  --target-dir=/backup/full_$(date +%F)

# 2) 增量备份（基于上一次备份的 LSN）
xtrabackup --backup --user=root --password=*** \
  --target-dir=/backup/inc1 \
  --incremental-basedir=/backup/full_2024-12-01

# 3) 准备（apply redo log，使备份集达到一致状态）
xtrabackup --prepare --apply-log-only --target-dir=/backup/full_2024-12-01
xtrabackup --prepare --apply-log-only --target-dir=/backup/full_2024-12-01 \
  --incremental-dir=/backup/inc1
xtrabackup --prepare --target-dir=/backup/full_2024-12-01

# 4) 恢复（需先停库并清空数据目录）
systemctl stop mysql
xtrabackup --copy-back --target-dir=/backup/full_2024-12-01
chown -R mysql:mysql /var/lib/mysql
systemctl start mysql
```

注意：恢复后数据目录的属主必须改回 `mysql`，否则服务起不来。

MySQL 官方另有 MySQL Enterprise Backup（商业版），MySQL Shell（8.0+）也提供了并行逻辑备份能力：

```bash
# MySQL Shell 并行逻辑备份（8.0+，语法以实际版本为准）
mysqlsh --uri root@localhost:3306 -- util.dumpInstance('/backup/dump_dir', {threads: 8})

# 还原
mysqlsh --uri root@localhost:3306 -- util.loadDump('/backup/dump_dir', {threads: 8})
```

### 3.4 binlog 与时间点恢复（PITR）

只有全量备份意味着"丢到上次备份为止的所有数据"。想做到误删表能救回来，必须开启 binlog 并做 PITR。

```sql
-- 确认 binlog 已开启
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'log_bin_basename';

-- 查看当前位点
SHOW MASTER STATUS;          -- 8.0.22 之前
-- SHOW BINARY LOG STATUS;   -- 8.0.22 之后（以具体版本为准）

-- 查看 binlog 列表
SHOW BINARY LOGS;
```

还原步骤：

```bash
# 1) 先还原最近一次全量备份
mysql -u root -p < full_20241201_020000.sql

# 2) 再用 binlog 重放到误操作之前的时间点
mysqlbinlog --stop-datetime="2024-12-01 10:30:00" \
  /var/lib/mysql/binlog.000012 \
  | mysql -u root -p

# 或按位点重放
mysqlbinlog --start-position=1234 --stop-position=5678 \
  binlog.000012 | mysql -u root -p

# 若只想恢复某个库，用 --database 过滤
mysqlbinlog --database=mydb binlog.000012 | mysql -u root -p
```

`mysqlbinlog` 输出的是可读的事件文本，可以先导出到文件、找到误操作（`DROP TABLE`）所在的位点，再 `--stop-position` 截断重放。这是"误删数据救命"的标准姿势。

> 提醒：`mysqlbinlog` 重放时默认带 `SET @@SESSION.GTID_NEXT` 等上下文；如果实例启用了 GTID，恢复时要考虑 GTID 幂等问题，必要时用 `SET GLOBAL gtid_purged` 处理。**GTID 相关行为以具体版本为准。**

### 3.5 备份自动化与验证

备份脚本示意（放到 crontab 定时执行）：

```bash
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR=/backup/mysql
DATE=$(date +%Y%m%d_%H%M%S)
mkdir -p "$BACKUP_DIR"

mysqldump -u backup -p"${MYSQL_PWD}" --single-transaction \
  --routines --triggers --events --all-databases \
  | gzip > "$BACKUP_DIR/all_$DATE.sql.gz"

# 只保留最近 14 天
find "$BACKUP_DIR" -name 'all_*.sql.gz' -mtime +14 -delete
```

关键点：

- **备份账号最小权限**：给一个专门的备份账号，通常需要 `SELECT`、`SHOW VIEW`、`TRIGGER`、`LOCK TABLES`、`RELOAD`（视参数而定），不要用 root。
- **备份必须验证**：没验证过的备份等于没有备份。至少定期在测试实例上做一次完整还原演练，并检查表数量、行数是否对得上。
- **异地/异介质存放**：备份文件不能只放在本机磁盘，最好同步到对象存储或另一台机器，并注意权限（备份含全量数据，等同敏感资产）。
- **监控备份是否成功**：脚本要有失败告警（退出码、文件大小为 0、缺 `Dump completed` 结尾）。

### 选型决策树与一致性原理

```mermaid
flowchart TD
    A["要给这个库做备份"] --> B{"数据量多大?"}
    B -->|小库 / 开发环境| C{"要不要跨版本迁移?"}
    C -->|要| D["Navicat 转储 或 mysqldump<br/>逻辑备份，可读可 diff"]
    C -->|不要| D
    B -->|大库 / 生产| E{"能接受多久恢复 RTO?"}
    E -->|小时级可接受| F["mysqldump --single-transaction<br/>简单但恢复慢"]
    E -->|分钟级| G["物理备份 XtraBackup<br/>或云盘快照"]
    D --> H["必须配 binlog 才能做 PITR"]
    F --> H
    G --> H
    H --> I{"引擎是什么?"}
    I -->|InnoDB| J["--single-transaction 热备不锁表"]
    I -->|含 MyISAM| K["只能加锁或改物理备份"]
    J --> L["备份必须验证：定期在测试实例还原演练"]
    K --> L
    L --> M["异地/异介质存放 + 失败告警"]
```

图解说明：

- 决策的三个关键输入是**数据量、RTO、引擎**：数据量决定逻辑还是物理，RTO 决定备份方式，引擎决定能不能热备。
- 无论选哪条分支，最后都汇到两件事：配 binlog（否则没有 PITR）、做还原演练（否则备份可能根本不可用）。
- `mysqldump` 的门槛最低，但在大库上它的恢复时间往往才是真正的瓶颈——备份快慢和恢复快慢是两笔账。
- 备份账号、异地存放、失败告警这三条属于「工程纪律」，与技术选型无关，但缺了任何一条都会让备份在关键时刻失效。

```text
--single-transaction 为什么能做到"不锁表却一致"

  备份开始
     │
     ├─ START TRANSACTION WITH CONSISTENT SNAPSHOT
     │      └─ InnoDB MVCC：此刻的快照版本被固定
     │         之后其他事务的写入对本次备份不可见
     │
     ├─ 逐表 SELECT 读取（读到的是快照版本）
     │
     └─ COMMIT / 结束
            └─ 备份期间业务照常写入，不阻塞

  成立前提（三个，缺一不可）：
    ① 表必须是 InnoDB（MyISAM 没有 MVCC，快照不成立）
    ② 备份期间不能有 DDL（ALTER / TRUNCATE 会破坏快照语义）
    ③ 不能同时混用会隐式提交的操作

  对比 --lock-all-tables：
    备份期间全库只读 → 一致但阻塞业务 → 属于"温备"
```

图解说明：

- 这张图解释了 `--single-transaction` 的本质：它不是「不锁」，而是用 MVCC 的一致性快照代替锁，从而在 InnoDB 上实现热备。
- 三个前提条件是最容易踩的坑：表引擎不是 InnoDB、备份窗口里有人跑 DDL，都会让「看起来一致」的备份实际不一致。
- `--lock-all-tables` 是另一条路：靠加锁保证一致，代价是备份期间业务只能读，属于温备。
- 判断备份是否可用不能只看「命令成功」，必须做还原演练——快照被破坏的问题在备份时不会有任何报错。

## 四、常见问题与注意事项

1. **备份期间数据库很慢/锁等待**：很可能是没用 `--single-transaction` 而触发了全局锁。InnoDB 场景优先加 `--single-transaction`；若必须一致性且含 MyISAM，则只能接受锁或改用物理备份。

2. **`mysqldump` 报 "Access denied; you need (at least one of) the PROCESS privilege"**：8.0 中 `--no-tablespaces` 或授予 `PROCESS` 权限可解决。新版本还引入了 `--no-tablespaces` 用来跳过表空间信息。

3. **导入时卡在 `ERROR 2006 (HY000): MySQL server has gone away`**：单个 SQL 语句/数据包过大，超过 `max_allowed_packet`。调大该变量（需在服务端与客户端两侧都调）。

4. **中文乱码**：导出/导入两端字符集不一致。确保数据库本身是 `utf8mb4`，导出时加 `--default-character-set=utf8mb4`，导入时同理。

5. **`--single-transaction` 并不能防 DDL**：备份过程中如果有人执行 `ALTER TABLE`、`TRUNCATE` 等 DDL，事务快照会被破坏，备份可能不一致。备份期间应避免 DDL。

6. **视图/存储过程丢失**：默认 `mysqldump` 不导出存储过程与事件，需显式加 `--routines --events`；触发器默认会导出（`--triggers`）。

7. **大数据量下逻辑备份不可行**：单库上 TB 级时，`mysqldump` 可能跑十几个小时且恢复更慢，应改用 XtraBackup 或云厂商的快照能力。

8. **云数据库（RDS 等）**：通常有自带的全量+日志备份与按时间点恢复功能，且不允许直接访问底层文件，优先使用控制台能力，配合下载备份集到本地。

9. **别把 binlog 当备份**：binlog 是恢复的**手段**不是备份本身，一旦数据文件损坏且无全量备份，单靠 binlog 无法恢复。

### 一次完整恢复的流程

```mermaid
flowchart TD
    A["发现数据丢失 / 误删"] --> B["立刻停止写入<br/>防止继续产生新 binlog 干扰"]
    B --> C["确认最近一次可用全量备份<br/>检查文件大小与 Dump completed 结尾"]
    C --> D{"备份文件完整吗?"}
    D -->|否| E["换更早的备份 + 更长的 binlog 链<br/>并记录数据丢失窗口"]
    D -->|是| F["还原全量：mysql < full.sql<br/>或 gunzip | mysql"]
    F --> G["定位误操作的 binlog 位点<br/>mysqlbinlog 导出文本后查找 DROP TABLE"]
    G --> H["重放 binlog 到误操作之前<br/>--stop-datetime 或 --stop-position"]
    H --> I{"启用了 GTID 吗?"}
    I -->|是| J["考虑 GTID 幂等与 gtid_purged<br/>避免重复执行已应用的事务"]
    I -->|否| K["直接重放"]
    J --> L["验证：表数量、行数、关键业务数据"]
    K --> L
    L --> M{"数据正确吗?"}
    M -->|否| N["回滚重来：调整位点重新重放"]
    M -->|是| O["恢复业务写入<br/>复盘：备份策略是否需要调整"]
    E --> O
    N --> G
```

图解说明：

- 第一步「停止写入」最容易被忽略但很关键：继续写入会产生新的 binlog 事件，让位点定位与重放范围变得复杂。
- 位点定位的标准做法是先把 `mysqlbinlog` 输出导成文本、找到那条误操作语句的 position，再用 `--stop-position` 精确截断，比按时间截断更可靠。
- GTID 场景需要额外考虑幂等：重放已应用过的事务会报错，具体处理方式随版本与配置而异。
- 恢复完成后的「验证 + 复盘」才算闭环：验证数据是否真的正确，复盘备份策略为何没能更快恢复（频率、保留期、演练缺失）。

### 备份参数速查

```text
mysqldump 常用参数与"它解决什么问题"

  一致性
    --single-transaction   InnoDB 一致性快照，不锁表（热备关键）
    --lock-all-tables      全局加锁只读（温备，含 MyISAM 时用）
  完整性
    --routines             导出存储过程
    --events               导出事件（默认不含）
    --triggers             导出触发器（默认含）
    --hex-blob             二进制字段十六进制，避免乱码
  位点
    --master-data=2        5.7 及更早，把 binlog 位点写进文件头（注释形式）
    --source-data          8.0.26+ 的对应参数（以具体版本为准）
  范围
    --databases db1 db2    指定库
    --all-databases        全实例
    --no-data              只导结构
    --no-create-info       只导数据
  性能与体积
    --quick                逐行取数，不一次性读进内存（大表必备）
    --extended-insert      多行合并 INSERT（默认开启，文件更小导入更快）
    | gzip                 管道压缩，减少磁盘占用
  字符集
    --default-character-set=utf8mb4   避免两端字符集不一致导致乱码
  表空间
    --no-tablespaces       8.0 缺 PROCESS 权限时的规避手段
```

图解说明：

- 参数按「它解决什么问题」分组，比按字母顺序更容易记住：一致性、完整性、位点、范围、性能、字符集。
- 最容易漏的是完整性那组：默认不导存储过程与事件，恢复后才发现「功能少了」，这类问题在演练中才会暴露。
- 位点参数是搭主从与做 PITR 的前提，且参数名随版本变化（`--master-data` / `--source-data`），落地前要确认。
- `--quick` 与 `--extended-insert` 是大表备份的两个必备开关：前者防内存爆，后者同时减小文件与加快导入。

## 五、小结

- 小库/开发环境：Navicat 导出"结构和数据"（原文方案）或 `mysqldump`，简单直接；
- 生产 InnoDB：`mysqldump --single-transaction` 或物理备份（XtraBackup），大库一律选物理；
- 真正的安全网 = **定期全量 + 持续 binlog + 异地存放 + 定期还原演练**；
- 选型前先明确 RPO/RTO，再决定备份频率、方式与恢复流程；
- 所有参数、选项名都随版本变化（例如 `--master-data` 与 `--source-data`），落地前**以具体版本为准**。

## 相关笔记

- [mysql-创建用户](mysql-create-user.md)
- [mysql-密码过期](mysql-password-expiry.md)
- [命令行创建database](create-database-cli.md)
- [数据库引擎](database-engines.md)
- [redis-redis 命令](../redis-notes/redis-commands.md)
