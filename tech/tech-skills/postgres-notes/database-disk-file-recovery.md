---
title: 数据库磁盘文件异常恢复
notebook: 专业技能
section: Postgres
source: OneNote 本地全文索引导出
---

# 数据库磁盘文件异常恢复

> **一句话**：`pg_resetwal` 不是修复工具而是「放弃一致性恢复」的最终手段——先备份、再预演、最后全量导出重建新集群，别在「复活」的实例上继续跑生产。

## 一、原始记录

```bash
su postgres
pg_resetwal $PGDATA
```

这两行命令是 PostgreSQL 在**磁盘文件异常（如 WAL 日志损坏、控制文件丢失、无法定位有效检查点）导致实例无法启动**时，常用的最后手段。原笔记只记录了"怎么敲"，下面补全它的原理、风险与完整处置流程。

> 说明：PostgreSQL 10 起该工具名为 `pg_resetwal`；更早的版本中名为 `pg_resetxlog`。命令行选项与行为在不同版本间存在差异，实际操作前请以当前版本 `pg_resetwal --help` 输出为准。

## 二、背景：PostgreSQL 的磁盘文件结构

要理解为什么 `pg_resetwal` 能"救活"数据库，需要先了解数据目录（`$PGDATA`）里到底有什么。

一个典型的数据目录包含：

| 路径 | 内容 |
| --- | --- |
| `base/` | 各数据库的表、索引数据文件，按 OID 分目录 |
| `global/` | 集群级系统表（如 `pg_database`、`pg_authid`）与 `pg_control` |
| `pg_control` | **控制文件**，记录集群状态、最新检查点位置、下一事务 ID（XID）、下一 OID、timeline 等关键元信息 |
| `pg_wal/` | 预写日志（WAL，Write-Ahead Logging），保存尚未刷入数据文件的变更记录 |
| `pg_xact/`（旧名 `pg_clog`） | 事务提交状态（提交/回滚标记） |
| `pg_multixact/` | 多事务（共享行锁）状态 |
| `pg_tblspc/` | 外部表空间软链接 |
| `postgresql.conf` / `pg_hba.conf` | 配置文件 |
| `postmaster.pid` | 运行期锁文件，标记实例正在运行 |

### 数据目录与 WAL 的结构关系

```text
$PGDATA/
├── global/
│   ├── 1260            ← 集群级系统表（pg_database / pg_authid ...）
│   └── pg_control      ← 控制文件：检查点位置 / NextXID / timeline ★关键
├── base/
│   ├── 1/              ← template1 数据库的 OID 目录
│   │   ├── 1259        ← pg_class 的堆文件
│   │   ├── 2606       ← pg_attribute 的堆文件（列类型 atttypmod 存在这）
│   │   └── ...
│   ├── 16384/         ← 业务库 mydb 的 OID 目录（表/索引数据文件）
│   └── ...
├── pg_wal/             ← 预写日志
│   ├── 000000010000000000000001   ← 段文件，每段固定大小
│   ├── 000000010000000000000002
│   └── ...                          ★ 重置时会被清空
├── pg_xact/            ← 事务提交状态（旧名 pg_clog）
├── pg_multixact/       ← 多事务/行锁状态
├── pg_tblspc/          ← 表空间软链接
└── postgresql.conf / pg_hba.conf

  数据流向：
    事务提交 ──先写──▶ pg_wal/  (fsync 落盘)
                          │
                          │ 崩溃后从 pg_control 记录的检查点位置重放
                          ▼
                      base/ 各数据文件（被补齐到一致状态）
```

图解说明：

- `pg_control` 是整个集群的「状态快照」，它记录了最新检查点位置、下一事务 ID、时间线——`pg_resetwal` 改的就是它。
- `pg_wal/` 是**唯一**能被牺牲的部分：它记录过程，而 `base/` 里的数据才是结果。
- 重放（redo）的前提是「有 WAL 且能定位到检查点」，这两个条件任缺其一，实例就会 PANIC 在启动阶段。

### 写前日志（WAL）机制

PostgreSQL 的核心持久化保证是**先写日志、再改数据**：

1. 事务修改数据页时，先把变更记录（redo record）追加写入 `pg_wal/`；
2. 事务提交时，把提交记录写入 WAL 并 `fsync` 落盘；
3. 数据页本身可以稍后由后台进程（checkpointer、bgwriter）异步刷盘；
4. 崩溃后重启时，实例读取 `pg_control` 中记录的**最新检查点**，从该位置开始重放 WAL，把数据文件恢复到一致状态。

因此，"磁盘文件异常"最常见的致命症状就是 **WAL 损坏或丢失**——重放无法进行，实例在启动阶段就 PANIC 退出，典型报错包括（以具体版本与实际日志为准）：

```text
FATAL:  could not locate a valid checkpoint record
PANIC:  could not locate a valid checkpoint record
FATAL:  WAL ends before end of online backup
PANIC:  invalid record length at ...
FATAL:  the database system is starting up  （反复重启）
```

其他磁盘异常还包括：

- 数据页损坏：`invalid page in block N of relation ...`、`incorrect checksum in data file`；
- 文件丢失/截断：`could not open file "base/..."`；
- 磁盘写满或 inode 耗尽：`could not write to file ...: No space left on device`；
- 文件系统损坏、坏块、掉电导致元数据丢失。

### 崩溃恢复时序

```mermaid
sequenceDiagram
    participant C as 客户端
    participant B as Backend 进程
    participant W as pg_wal/ 目录
    participant D as base/ 数据文件
    participant K as Checkpointer

    C->>B: UPDATE t SET ...
    B->>W: 写 redo record + WAL 刷盘(fsync)
    B-->>C: COMMIT 成功返回
    Note over W: 提交记录已落盘 ← 一致性的保证点
    B->>D: 数据页延迟刷盘（后台异步）
    Note over K: 定期做检查点，记录刷盘进度
    K->>D: 刷脏页
    K->>W: 写 checkpoint record
    K->>W: 写 pg_control（最新检查点位置 + NextXID）
    Note over C,D: ——— 此处掉电 / 内核崩溃 ———
    C->>D: 实例重启
    D->>W: 读 pg_control 取最新检查点位置
    D->>W: 从该位置重放 WAL（redo）
    W-->>D: 回放变更，重建一致状态
    D-->>C: 数据库恢复可用
```

图解说明：

- 客户端拿到「提交成功」的那一刻，WAL 已经落盘；数据页什么时候刷盘并不影响持久性——这是写前日志的全部意义。
- 检查点的作用是「告诉未来的自己：重放可以从哪里开始」，`pg_control` 里的检查点位置就是重放的起点坐标。
- 重放失败（缺段、段损坏、找不到检查点）不是数据丢了，而是**恢复路径断了**——此时才轮到 `pg_resetwal` 登场。

## 三、pg_resetwal 是什么、做了什么

`pg_resetwal` 的作用可以概括为一句话：**丢弃 WAL 日志并重写控制文件，让实例"假装"上一次检查点就是当前状态，从而能重新启动**。

它大致执行以下动作（细节以具体版本为准）：

1. 读取数据目录中的 `pg_control`，取出当前的事务 ID、OID、multi-transaction ID、timeline 等值；
2. 清空 `pg_wal/` 目录下现有的 WAL 文件（**这些日志就此丢失**）；
3. 重新生成 `pg_control`，把这些"下一个 XID / OID / 检查点"等字段重置为合理值；
4. 如果某些 WAL 段文件缺失或控制文件不可读，通常需要 `-f` 强制执行。

```mermaid
flowchart TD
    A[pg_resetwal -f $PGDATA] --> B[读取 pg_control<br/>取出 NextXID / OID / mxid / timeline]
    B --> C{pg_control 可读?}
    C -->|否| C1["-f 强制: 全部按推断值重置"]
    C -->|是| D[沿用读到的值]
    C1 --> E
    D --> E[清空 pg_wal/ 目录<br/>★ 所有 WAL 段文件被删除]
    E --> F[重写 pg_control<br/>检查点位置 = 当前状态<br/>NextXID 等字段重置]
    F --> G[实例可以启动<br/>但跳过了一致性恢复]
    G --> H[后果]
    H --> H1[未落盘的已提交事务丢失]
    H --> H2[半写的数据页可能仍损坏]
    H --> H3[索引与数据不匹配]
    H --> H4[复制/订阅/PITR 基线全部失效]
```

图解说明：

- 整个流程的实质只有一句话：**删掉重放的原材料，然后告诉系统「不需要重放了」**。
- 删的是过程（`pg_wal/`），保的是结果（`base/`），所以「事务已提交但还没刷盘」的那部分数据会永久消失。
- 重写后的 `pg_control` 与旧的备份对照着看，是事后评估「丢了多少」的重要依据。

### 为什么要以 postgres 用户运行

```bash
su postgres          # 切换到数据目录属主
pg_resetwal $PGDATA  # $PGDATA 为数据目录环境变量
```

`pg_resetwal` 必须由**数据目录的属主**（通常是 `postgres`）执行：它要删除 WAL 文件、重写控制文件，属于直接操作数据库最核心的文件。若用 root 执行，生成的文件属主会变成 root，反而导致后续数据库进程无法读写，启动时报权限错误。

数据目录可以用环境变量 `$PGDATA` 指定，也可以用 `-D` 选项或直接作为最后一个参数传入：

```bash
pg_resetwal -D /var/lib/pgsql/data
# 或
pg_resetwal /var/lib/pgsql/data
```

### 前置条件

- **数据库服务必须已经停止**。若实例仍在运行，工具通常会检测到并拒绝执行（行为以具体版本为准）。
- **必须先做完整备份**（见下一节）。这是硬性要求，不是建议。
- 建议先使用 `-n`（dry-run）预演一次，确认它将要做的修改。

```bash
# 预演，只显示将要做的修改，不实际写入
pg_resetwal -n $PGDATA
# 输出形如（示例，具体内容随版本与集群状态变化）：
# pg_control values:
# Latest checkpoint's NextXID:             0/1234567
# ...
# Values to be changed:
# ...

# 确认无误后强制执行
pg_resetwal -f $PGDATA
```

常用选项（以具体版本为准，请以 `pg_resetwal --help` 为准）：

| 选项 | 含义 |
| --- | --- |
| `-f` / `--force` | 强制执行，即使控制文件损坏或无法读取也继续 |
| `-n` / `--dry-run` | 只显示将要做的修改，不实际改动文件 |
| `-V` / `--version` | 显示版本 |
| `-?` / `--help` | 显示帮助 |
| `-u` / `--next-transaction-id` | 手工指定下一个事务 ID（**危险**，仅在确切知道时使用） |
| `-o` / `--next-oid` | 手工指定下一个 OID |
| `-l` / `--next-timeline-id` | 手工指定下一个 timeline |
| `-m` / `--multixact-id` | 手工指定下一个 multi-transaction ID |
| `-O` / `--next-mxact-offset` | 手工指定 multi-transaction 偏移 |
| `-x` / `--oldest-transaction-id` | 手工指定最老事务 ID |
| `-c` / `--commit-timestamp-ids` | 手工指定 commit timestamp 相关 ID |

> 强烈建议：**除非你完全清楚后果，否则不要手工指定这些高级选项**。把 XID 设得太小会导致事务 ID 回绕风险与可见性判断错误，设得太大则会造成 XID 空间浪费。它们主要用于专家级的灾难恢复。

## 四、风险：它为什么是"最后手段"

`pg_resetwal` 并没有真正修复数据，它只是**放弃了一致性恢复**：

1. **丢失事务**：尚未刷入数据文件、仅存在于 WAL 中的已提交事务会被直接丢弃——即使客户端已经收到"提交成功"。
2. **数据文件可能处于不一致状态**：如果崩溃发生在数据页刷盘过程中，数据页可能只写了一半，重放被跳过的话，坏页会一直留在那里。
3. **索引与数据可能不匹配**：索引项指向了不存在的行，或行缺少索引项，查询会报 `could not find left sibling` 之类错误。
4. **可见性判断可能出错**：`pg_xact` 中的事务状态与重置后的 XID 边界不再严格对应，可能出现"已提交事务被判为不可见"或反之。
5. **后续 WAL 与时间线混乱**：主从复制、逻辑复制订阅、PITR 基线全部失效，必须重建。

因此，**执行完 `pg_resetwal` 之后不应长期继续使用该实例**。标准做法是：启动 → 全量逻辑导出 → 新建干净集群 → 导入 → 校验 → 切换业务。

## 五、完整处置流程

### 0. 流程总览

```mermaid
flowchart TD
    A[实例起不来] --> B[确认故障性质<br/>dmesg / df -h / df -i / 日志]
    B --> C{是不是磁盘层面问题?}
    C -->|是: 空间满/坏块/文件系统错| C1[先修磁盘/空间<br/>再谈数据库]
    C -->|否| D[pg_controldata 记录现状<br/>pg_waldump 看 WAL]
    D --> E[停库 + 整目录物理备份<br/>★ 不可跳过]
    E --> F{常规恢复走得通吗?}
    F -->|正常启动/单用户模式/校验和检查| F1[修复后正常启动<br/>不需要 resetwal]
    F -->|走不通| G[pg_resetwal -n 预演<br/>→ pg_resetwal -f 执行]
    G --> H[启动并立即全量导出<br/>pg_dumpall / pg_dump -Fc]
    H --> I[initdb 新建干净集群<br/>换端口启动]
    I --> J[导入 + 数据校验<br/>行数/金额/最新数据比对]
    J --> K[修复残留索引损坏<br/>REINDEX TABLE/DATABASE]
    K --> L[切换连接串到新实例<br/>旧目录保留一段时间]
    L --> M[复盘根因<br/>坏块?掉电?误删?<br/>备份与 PITR 是否可用]
```

图解说明：

- 流程的铁律是**备份在最前、`pg_resetwal` 在中、导出重建在后**，任何一步跳过都会把「可挽回」变成「不可挽回」。
- `pg_resetwal` 之后的标准形态是「旧库只用来导出，新库才是干活的」，不是「修好了继续用」。
- 复盘的最后一项（备份与 PITR 是否可用）才是真正的结论：能走到这一步，通常说明备份体系有洞。

### 第 1 步：确认故障性质

```bash
# 查系统层面是否有 I/O 错误、坏块
dmesg | tail -50
grep -i -E "error|fail|io" /var/log/messages | tail

# 查磁盘空间与 inode
df -h
df -i

# 查 PostgreSQL 日志
tail -200 /var/lib/pgsql/data/log/postgresql-*.log
```

### 第 2 步：查看控制文件与 WAL 状态

```bash
su postgres
pg_controldata $PGDATA
```

`pg_controldata` 会输出集群状态、`Latest checkpoint location`、`Latest checkpoint's NextXID` 等字段。把这些值记录下来（截图或存文本），**重置后可以用它们对照**。若 `pg_controldata` 本身就报错，说明控制文件已损坏。

如果 WAL 文件还部分可读，可以用 `pg_waldump` 查看其内容，帮助判断最后可用的 LSN 与事务边界（用法以具体版本为准）：

```bash
pg_waldump $PGDATA/pg_wal/000000010000000000000001 | tail -50
```

### 第 3 步：停库并做物理备份（不可跳过）

```bash
# 确保实例已停止
systemctl stop postgresql      # 或 pg_ctl stop -D $PGDATA -m fast

# 整目录备份（保留属主与权限）
tar -czf /backup/pgdata_$(date +%F_%H%M).tar.gz -C /var/lib/pgsql data
# 或者
cp -a /var/lib/pgsql/data /backup/data_$(date +%F_%H%M)
```

备份要放到**另一块磁盘或另一台机器**，同盘备份在磁盘故障场景下毫无意义。这一步是后续一切操作的安全网——如果 `pg_resetwal` 结果不理想，还能回到原点。

### 第 4 步：先尝试常规恢复

在动 `pg_resetwal` 之前，按代价从低到高尝试：

1. **正常启动**：有些"异常"只是磁盘满、权限被改、`postmaster.pid` 残留。

   ```bash
   # 清理残留的 pid 文件（确认进程确实不在）
   ps aux | grep postgres
   rm -f $PGDATA/postmaster.pid
   pg_ctl start -D $PGDATA
   ```

2. **单用户模式启动**（不做恢复重放以外的常规启动流程，适合手工修复索引）：

   ```bash
   postgres --single -D $PGDATA postgres
   # 进入单用户后可以执行 REINDEX 等修复操作
   ```

3. **检查数据页校验和**（需停机，PostgreSQL 12 起提供，行为以具体版本为准）：

   ```bash
   pg_checksums --check -D $PGDATA
   ```

4. 只有以上都走不通、且报错明确指向 WAL/控制文件问题时，才进入下一步。

### 第 5 步：执行 pg_resetwal

```bash
su postgres
# 先预演
pg_resetwal -n $PGDATA
# 再强制执行
pg_resetwal -f $PGDATA
```

成功后会输出控制文件被重写的信息，此时 `pg_wal/` 中的旧日志已被清空。

### 第 6 步：启动并立即全量导出

```bash
pg_ctl start -D $PGDATA
# 启动成功后不要立即放业务流量，先导出
pg_dumpall -h 127.0.0.1 -U postgres -f /backup/full_$(date +%F).sql
# 或按库导出
pg_dump -Fc -h 127.0.0.1 -U postgres -d mydb -f /backup/mydb_$(date +%F).dump
```

导出过程中要**认真看日志**：坏页、损坏索引会在访问相关表时抛错，需要记录下来后续单独处理。

### 第 7 步：重建干净集群并导入

```bash
# 新建数据目录
initdb -D /var/lib/pgsql/data_new -U postgres
# 启动新实例（换端口，避免与旧实例冲突）
pg_ctl -D /var/lib/pgsql/data_new -o "-p 5433" start
# 导入
psql -h 127.0.0.1 -p 5433 -U postgres -f /backup/full_$(date +%F).sql
```

导入完成后做**数据校验**：核对关键表行数、聚合金额、业务关键记录，比对时间戳靠后的最新数据是否齐全（有丢失就说明确实丢了未落盘的事务）。

### 第 8 步：修复残留的索引损坏

如果日志中出现索引损坏报错，可以在旧库或新库上重建索引：

```sql
-- 重建单表索引
REINDEX TABLE mytable;
-- 重建整个数据库
REINDEX DATABASE mydb;
-- 重建系统表索引（谨慎）
REINDEX SYSTEM mydb;
```

### 第 9 步：切换与复盘

- 停业务写入 → 最终增量/全量校验 → 切换连接串到新实例 → 保留旧数据目录一段时间后再清理；
- 复盘根因：是磁盘坏块、掉电、文件系统故障、还是运维误删？是否缺少 RAID/ECC、是否没开数据校验和（`data_checksums`）、是否有可用备份与 PITR（`pg_basebackup` + WAL 归档）？

## 六、常见问题与注意事项

1. **不要把它当成"修复工具"**：`pg_resetwal` 不修复数据，只让实例能启动。用完之后数据一致性没有任何保证。
2. **执行前必须备份**：没有备份的 `pg_resetwal` 是一次性赌博。
3. **务必先 `-n` 预演**：确认它要改的值，避免在控制文件已损坏的情况下被自动推断出的错误值坑到。
4. **不要用 root 执行**：会导致文件属主错误，后续启动失败。
5. **不要在实例运行时执行**：会造成更严重的破坏。
6. **不要手工乱设 `-u` / `-o` 等参数**：错误的 XID/OID 会造成事务可见性错乱。
7. **数据校验和（data_checksums）不是默认开启的**：只有初始化集群时启用才会在读取时发现坏页；未开启时坏页可能静默传播。是否开启以具体版本与初始化参数为准。
8. **遇到坏页时的兜底参数**：PostgreSQL 提供 `zero_damaged_pages`（会话级，需超级用户）可把损坏页清零继续访问，但**会丢数据**；另有与校验和失败相关的忽略参数（名称与可用性以具体版本为准）。这两者都属于"能读出来就行"的取舍，生产上使用前务必评估数据损失。
9. **不要指望它兼容复制**：`pg_resetwal` 之后，物理流复制从库、逻辑复制订阅、`pg_basebackup` 基线、PITR 全部不可继续使用，需要重建。
10. **磁盘层面问题优先解决**：如果底层磁盘仍在报错，继续使用该实例只是把问题延后。更换磁盘、重建 RAID、校验文件系统之后再谈恢复。
11. **真正的防线是备份**：有 `pg_basebackup` + WAL 归档（PITR）的话，可以恢复到故障前任意时间点，完全不需要 `pg_resetwal`。所有"最后手段"都是备份缺失的代价。

## 七、文件损坏排查决策树

```mermaid
flowchart TD
    A[实例启动失败 / 查询报错] --> B{看日志的错误类型}
    B -->|could not locate a valid checkpoint| C[检查点丢失<br/>查 pg_wal 段是否缺失/被删]
    B -->|invalid record length at ...| D[WAL 段损坏<br/>pg_waldump 定位坏段]
    B -->|invalid page in block N| E[数据页损坏<br/>pg_checksums --check 扫全库]
    B -->|incorrect checksum in data file| E
    B -->|could not open file base/...| F[文件缺失<br/>可能被误删或文件系统损坏]
    B -->|No space left on device| G[磁盘/inode 满<br/>清理空间后重启]
    B -->|could not find left sibling| H[索引损坏<br/>REINDEX TABLE]
    B -->|the database system is starting up| I[残留 postmaster.pid<br/>确认进程已停后删除]
    C --> J{常规手段能修吗?}
    D --> J
    E --> J
    F --> J
    G --> J
    H --> H1[单用户模式 REINDEX<br/>先试这个，别急着 resetwal]
    I --> I1[删 pid 文件后重启<br/>成本最低]
    J -->|能: 清空间/删pid/单用户修复| K[恢复后校验并继续使用]
    J -->|不能: 备份后 pg_resetwal| L[resetwal → 导出 → 新集群重建]
    H1 --> K
    I1 --> K
```

图解说明：

- 决策树从「错误类型」起步而不是从「工具」起步：日志里的报错短语直接指向该用哪一类手段。
- `could not find left sibling` 与 `invalid page in block` 是两类问题——前者多为索引损坏（可 `REINDEX` 修好，数据没事），后者是数据页本身坏了（要接受丢数据）。
- 树的最右侧（`pg_resetwal`）是终点而不是起点，任何走到这里的路径都必须先经过备份分支。

## 八、命令速查

```bash
# 身份与数据目录
su postgres
echo $PGDATA

# 诊断
pg_controldata $PGDATA                       # 查看控制文件
pg_waldump $PGDATA/pg_wal/<segment>          # 查看某段 WAL 内容
pg_checksums --check -D $PGDATA              # 校验数据页（需停机，版本相关）

# 备份
tar -czf /backup/pgdata_$(date +%F).tar.gz -C /var/lib/pgsql data

# 重置（先预演，再强制）
pg_resetwal -n $PGDATA
pg_resetwal -f $PGDATA

# 启动与导出
pg_ctl start -D $PGDATA
pg_dumpall -U postgres -f /backup/full.sql
pg_dump -Fc -U postgres -d mydb -f /backup/mydb.dump

# 重建集群
initdb -D /var/lib/pgsql/data_new -U postgres
pg_ctl -D /var/lib/pgsql/data_new -o "-p 5433" start
psql -p 5433 -U postgres -f /backup/full.sql
```

## 九、常见诱因与预防措施

导致磁盘文件异常、进而需要动用到 `pg_resetwal` 的典型诱因，以及对应的预防手段：

| 诱因 | 现象 | 预防 |
| --- | --- | --- |
| 主机掉电 / 内核崩溃 | WAL 未 `fsync`、数据页写一半 | UPS、RAID 卡带电池缓存（BBU）、`fsync=on` 不可随意关闭 |
| 磁盘坏块、SSD 磨损 | 读页校验失败、文件损坏 | RAID 定期巡检、`smartctl` 监控、校验和开启 |
| 文件系统故障 | 元数据损坏、文件截断 | 定期 `fsck`（需卸载）、避免超卖存储 |
| 磁盘写满 / inode 耗尽 | 写失败、WAL 无法落盘 | 磁盘与 inode 容量告警、WAL 目录独立分区 |
| 运维误删 `pg_wal` 或数据文件 | 启动时找不到检查点 | 严格权限控制、变更走流程、禁止手工清理 WAL |
| 内存故障（无 ECC） | 静默数据损坏 | 使用 ECC 内存、压力测试 |
| 备份缺失或不可用 | 只能靠最后手段硬救 | 定期 `pg_basebackup` + WAL 归档，并**演练恢复** |

一条重要原则：**没有验证过恢复的备份，等于没有备份**。定期在备用机器上做一次完整恢复演练，比任何事后抢救都有效。

## 十、小结

- PostgreSQL 依赖 WAL + 检查点保证崩溃可恢复；WAL 或控制文件损坏会让实例在启动重放阶段直接失败。
- `pg_resetwal`（旧名 `pg_resetxlog`）通过清空 `pg_wal/` 并重写 `pg_control`，让实例跳过一致性恢复重新启动，代价是**丢弃未落盘的事务**并可能留下不一致的数据页与索引。
- 使用前必须：停库、整目录物理备份、`pg_controldata` 记录现状、`-n` 预演、以 `postgres` 身份执行。
- 使用后必须：立刻 `pg_dumpall` / `pg_dump` 全量导出 → 新建集群导入 → 校验 → 重建索引 → 切换业务，不要长期在"复活"的实例上继续跑生产。
- 它是最后手段，不是常规工具；把精力放在 RAID/ECC、数据校验和、监控告警和可验证的备份恢复演练上，才是避免走到这一步的关键。

## 相关笔记

- [locale-lc_ctype](locale-lc-ctype.md)
- [timescaledb时区压缩](timescaledb-timezone-compression.md)
- [修改字段长度](alter-column-length.md)
- [修改最大连接数](alter-max-connections.md)
- [外表修改](alter-foreign-table.md)
