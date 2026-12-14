---
title: Mysql<备份>
notebook: 专业技能
section: MySql
source: OneNote 本地全文索引导出
---

# Mysql<备份>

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

## 五、小结

- 小库/开发环境：Navicat 导出"结构和数据"（原文方案）或 `mysqldump`，简单直接；
- 生产 InnoDB：`mysqldump --single-transaction` 或物理备份（XtraBackup），大库一律选物理；
- 真正的安全网 = **定期全量 + 持续 binlog + 异地存放 + 定期还原演练**；
- 选型前先明确 RPO/RTO，再决定备份频率、方式与恢复流程；
- 所有参数、选项名都随版本变化（例如 `--master-data` 与 `--source-data`），落地前**以具体版本为准**。

## 相关笔记

- [mysql-创建用户](mysql-%E5%88%9B%E5%BB%BA%E7%94%A8%E6%88%B7.md)
- [mysql-密码过期](mysql-%E5%AF%86%E7%A0%81%E8%BF%87%E6%9C%9F.md)
- [命令行创建database](%E5%91%BD%E4%BB%A4%E8%A1%8C%E5%88%9B%E5%BB%BAdatabase.md)
- [数据库引擎](%E6%95%B0%E6%8D%AE%E5%BA%93%E5%BC%95%E6%93%8E.md)
- [redis-redis 命令](../redis-notes/redis-redis%20%E5%91%BD%E4%BB%A4.md)
