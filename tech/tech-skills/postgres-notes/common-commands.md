---
title: 常用命令
notebook: 专业技能
section: Postgres
source: OneNote 本地全文索引导出
---

# 常用命令

> **一句话**：PostgreSQL 日常运维就三板斧——`psql` 登录、`ALTER TABLE` 改结构、`psql -f` 跑脚本；本篇把这三者连同巡检、备份、排错串成可复用的一页速查。

常用命令

## 零、命令地图

```mermaid
mindmap
  root((PostgreSQL 常用命令))
    连接
      psql -h -p -U -d
      PGPASSWORD
      pgpass 文件
      连接串
    元命令
      列表与结构
      执行与编辑
      显示与计时
    DDL 变更
      ADD COLUMN
      CREATE INDEX CONCURRENTLY
      COMMENT
      DEFAULT PRIVILEGES
    脚本执行
      psql -f
      ON_ERROR_STOP
      single-transaction
    备份恢复
      pg_dump
      pg_restore
    监控排错
      pg_stat_activity
      pg_stat_user_tables
      pg_locks
      pg_stat_statements
    空间管理
      VACUUM
      REINDEX
```

图解说明：

- 这张图是全篇的索引：连接 → 元命令 → 变更 → 脚本 → 备份 → 监控 → 空间，七条线正好对应后面各章。
- 左边三条（连接、元命令、脚本）属于「怎么把活干完」，右边两条（监控排错、空间管理）属于「干完怎么确认没搞坏」。
- 遇到新问题先在这张图上定位到分支，再翻对应小节，比全文搜索更快。

## 一、背景

这是 PostgreSQL 日常运维最高频的一组命令，覆盖三个典型场景：

1. 用 `psql` 登录数据库；
2. 给监控告警表 `mon_warn_log` 及其历史表 `mon_warn_log_his` 增加 `notify_type` 字段（加字段是日常变更里最常见的一类 DDL）；
3. 用 `psql -f` 从磁盘执行 SQL 脚本文件，用于批量 DDL、数据订正、备份恢复。

原文只记录了三条命令，本笔记在此基础上补全参数形态、配套元命令与易错点，作为日常速查手册使用。

## 二、psql 登录

### 2.1 基本语法

```bash
# 原文用法：-U 指定用户，-d 指定数据库
psql -U user -d dbname
```

完整常用形态：

```bash
psql -h 主机 -p 5432 -U 用户名 -d 数据库
# -h 主机（缺省走本地 Unix socket，Windows 缺省 localhost）
# -p 端口（缺省 5432）
# -U 用户名（缺省取当前操作系统用户名）
# -d 数据库（缺省与用户名同名）
```

连接时会提示输入口令。脚本化免交互的几种方式：

```bash
# 方式一：环境变量（注意不要写进脚本仓库与 shell 历史）
PGPASSWORD='xxx' psql -h dbhost -U app -d appdb -c 'select 1'
# 方式二：~/.pgpass 文件（权限必须 600），格式：host:port:db:user:password
chmod 600 ~/.pgpass
# 方式三：连接串（与上面等价）
psql "host=dbhost port=5432 user=app dbname=appdb"
```

### 2.2 psql 元命令速查

登录后进入交互终端，以反斜杠开头的元命令（不属于 SQL，psql 自身解析）覆盖了大部分日常查询：

```text
\l            列出所有数据库
\c dbname     切换数据库
\dn           列出 schema
\dt           列出当前 schema 的表（\dt public.*）
\d 表名       查看表结构：列、类型、约束、外键
\di           列出索引；\dv 视图；\ds 序列；\df 函数
\du           列出用户/角色
\dx           列出已安装扩展
\x            切换扩展显示（宽结果竖排）
\timing on    显示每条 SQL 耗时
\i 文件       在交互会话中执行 SQL 文件
\e            用编辑器编辑当前查询缓冲区
\q            退出
```

`\d 表名` 是排查「这表里到底有没有这个字段/索引」的第一工具，比查 `information_schema` 快。

### 2.3 psql 使用流程

```mermaid
flowchart TD
    A[明确目的] --> B{要做什么}
    B -->|看结构/元信息| C["psql 交互模式<br/>\d \l \di \dt"]
    B -->|跑一条 SQL| D["psql -Atc 'SQL'"]
    B -->|跑一整份脚本| E["psql -f file.sql"]
    B -->|批量生成 SQL| F["psql -c 'SELECT ... \gexec'"]
    C --> G{结果是否满意?}
    D --> G
    E --> H{脚本是否中途报错?}
    F --> G
    H -->|是| I[ON_ERROR_STOP=1 复跑<br/>定位第几条语句]
    H -->|否| J[归档脚本与输出]
    G -->|否| C
    G -->|是| J
    I --> E
```

图解说明：

- 四种进入方式对应四种心智模型：交互模式是「看」，`-c` 是「点」，`-f` 是「批量」，`\gexec` 是「让数据库自己生成并执行」。
- 交互模式适合探索，但绝不要在交互窗口里敲 `ALTER`——它没有 `ON_ERROR_STOP` 保护，误操作即刻落库且不留脚本。
- 脚本一旦报错，最有效的动作是带 `-a` 重跑一次，让失败语句和它的上下文一起打印出来。

## 三、给表加字段（ALTER TABLE ADD COLUMN）

### 3.1 原文示例

```sql
-- 给监控告警表增加通知类型字段
ALTER TABLE mon_warn_log ADD notify_type varchar(32);

-- 同步给历史表增加同名字段（主表与历史表结构必须保持一致）
ALTER TABLE mon_warn_log_his ADD notify_type varchar(32);
```

未指定 `NOT NULL`/`DEFAULT` 时，`ADD COLUMN` 是纯元数据操作：只改系统目录，不重写数据，亿级表同样秒级完成，返回 `ALTER TABLE` 即成功。这里两条一起写是有讲究的——监控系统通常用「主表存近期数据、历史表存归档」的双表结构（配合 TimescaleDB 的 drop_chunks 清理历史，见本仓库另一篇笔记），**主表加字段而历史表不加，会导致归档写入或 UNION 查询因列数不匹配而报错**。改表结构时把「主表 + 历史表 + 同步表」当一个整体处理，是这类系统的基本纪律。

### 3.2 变体写法

```sql
-- 显式加 COLUMN 关键字（两种写法等价，显式写更清晰）
ALTER TABLE mon_warn_log ADD COLUMN notify_type varchar(32);

-- 带默认值：新列对已有行立即呈现默认值
ALTER TABLE mon_warn_log ADD COLUMN notify_type varchar(32) DEFAULT '';

-- 非 NULL + 默认值（PG 11+：带常量默认值的加列也是元数据操作，以版本为准）
ALTER TABLE mon_warn_log ADD COLUMN notify_type varchar(32) NOT NULL DEFAULT 'none';

-- 加注释（良好的习惯，方便后人）
COMMENT ON COLUMN mon_warn_log.notify_type IS '通知类型：1-邮件 2-短信 3-Webhook';
```

### 3.3 加列对表与索引的影响

```text
ALTER TABLE t ADD COLUMN c varchar(32);

  改前磁盘布局（页）
  +----------------------------------------+
  | PageHeader | Tuple | Tuple | Tuple |Free |   ← 每行末尾有 NULL 位图
  +----------------------------------------+

  改后磁盘布局（页）
  +----------------------------------------+
  | PageHeader | Tuple | Tuple | Tuple |Free |
  +----------------------------------------+
       ↑
  物理数据一个字节没动！
  只是 pg_attribute 里多了一行：新列对老行一律视为 NULL

  系统目录变化：
  pg_attribute      +1 行（c 列的类型/默认值/是否可空）
  pg_class.relnatts +1
  物理 relfilenode 不变，堆文件不重写
```

图解说明：

- 默认值的新增列在旧版本需要重写全表；较新版本（PG 11 起）对**常量默认值**允许只写系统目录，避免大表重写，但具体行为随版本变化，实测为准。
- 加列之后新写入的行会真正占用该列的空间，老行仍然是 NULL，所以表会缓慢「变胖」，这是正常的。
- 唯一例外是 `NOT NULL` 且没有默认值——此时新列对老行无法用 NULL 表示，PG 必须回填并逐行校验，等价于一次全表重写。

### 3.4 注意事项

- **重复加列**：列已存在时报 `column "notify_type" of relation "..." already exists`；先 `\d 表名` 确认，或用 `ADD COLUMN IF NOT EXISTS ...`（PG 9.6+，幂等脚本可用）。
- **NOT NULL 无默认值**：会校验并重写全表，大表长时间锁表；此类变更改用「加可空列 → 分批回填 → 加 NOT NULL 约束」的流程。
- **字段顺序**：新列追加在表尾；若下游有 `INSERT INTO t VALUES (...)` 这种不带列名的写法会立刻出错——INSERT 一律带列名是规避手段。
- **视图与函数**：`SELECT *` 视图不会自动包含新列，需重建视图；`SELECT * FROM 表` 的应用代码同理有隐患。

## 四、执行 SQL 脚本文件（psql -f）

### 4.1 原文示例

```bash
# 以 postgres 用户执行磁盘上的 SQL 文件（未指定 -d 时连与用户同名的库）
psql -U postgres -f /home/db.sql
```

`-f` 适合一切「一次性跑一段 SQL」的场景：初始化建库建表、批量 DDL 变更、数据订正、恢复 `pg_dump` 导出的纯 SQL 备份。

### 4.2 推荐参数组合

```bash
# 指定库执行；出错即停（默认某条失败会继续执行后面的语句，危险）
psql -U postgres -d dbname -v ON_ERROR_STOP=1 -f /home/db.sql

# 回显执行的语句（排错用）+ 输出留档
psql -U postgres -d dbname -a -f /home/db.sql > /home/db.out 2>&1

# 整个脚本放进单个事务：要么全成功要么全回滚
psql -U postgres -d dbname --single-transaction -v ON_ERROR_STOP=1 -f /home/db.sql

# 单条命令不进交互（-c），常用于监控脚本
psql -U postgres -d dbname -Atc "select count(*) from mon_warn_log;"
# -A 不对齐输出，-t 只输出数据行，配合 shell 取值
```

`-v ON_ERROR_STOP=1` 是跑 DDL 脚本的标准配置：否则脚本中间某条失败，后面的语句照常执行，最后得到一个「改了一半」的中间态，回滚都无从谈起。

### 4.3 脚本执行流程与失败处理

```mermaid
flowchart TD
    A[psql -f db.sql] --> B{ON_ERROR_STOP?}
    B -->|未设置| C[遇错打印错误<br/>但继续执行后续语句]
    C --> D[脚本跑完<br/>留下改了一半的中间态]
    B -->|已设置| E{当前语句执行}
    E -->|成功| F[提交并继续下一条]
    E -->|失败| G[立刻中止脚本<br/>退出码非 0]
    F --> H{是否单事务模式}
    G --> I[已提交部分保留<br/>需人工订正]
    H -->|是| J[整个脚本同一事务<br/>失败整体回滚]
    H -->|否| K[逐条独立提交<br/>前面的成功无法自动撤销]
    J --> L[库结构回到脚本执行前]
    K --> I
```

图解说明：

- `ON_ERROR_STOP` 管的是「要不要继续往下跑」，`--single-transaction` 管的是「已跑的部分要不要撤销」，两个参数解决的是不同问题。
- 生产 DDL 脚本的推荐组合是二者同用：要么整体成功，要么整体不动。
- 只加 `ON_ERROR_STOP` 不加 `--single-transaction` 时，脚本中止但已成功的语句已提交，需要人工写回滚脚本——所以变更单里永远要附回滚 SQL。

### 4.4 与备份恢复的配套

```bash
# 导出整个库为纯 SQL
pg_dump -U postgres -d dbname > /home/db.sql
# 恢复（pg_dump 的纯 SQL 格式必须用 psql 恢复）
psql -U postgres -d dbname -f /home/db.sql

# 自定义压缩格式（-Fc）则必须用 pg_restore，两者不能混用
pg_dump -U postgres -Fc -d dbname > /home/db.dump
pg_restore -U postgres -d dbname /home/db.dump
```

## 五、常见问题与注意事项

1. **连接类报错**：`role "user" does not exist`（用户名错）、`database "dbname" does not exist`（库名错）、`FATAL: password authentication failed`（口令错或 `pg_hba.conf` 认证方式不匹配）、`too many clients already`（连接满，见本仓库「修改最大连接数」篇）。
2. **脚本中途失败继续跑**：加 `-v ON_ERROR_STOP=1`；需要原子性再加 `--single-transaction`。两者配合使用。
3. **DDL 长时间等待**：`ALTER TABLE` 要排他锁，被长事务挡住会无限等待并阻塞后续查询。跑变更脚本前查 `pg_stat_activity` 清场，或先 `SET lock_timeout='5s';` 让拿不到锁时快速失败。
4. **大小写敏感**：建对象时带双引号的标识符（`"TableName"`）此后访问都必须带引号；不带引号一律折叠为小写。团队规范通常要求全小写蛇形命名，避开这个坑。
5. **口令安全**：`PGPASSWORD` 内联、连接串带口令都会留在 shell 历史与进程列表里；优先 `~/.pgpass`（600 权限）或密钥管理，口令不进任何仓库与日志。
6. **时区与显示**：psql 显示 `timestamptz` 按会话时区；脚本化输出对时间敏感时显式 `SET timezone`，避免跨机器执行结果不一致。
7. **不同大版本差异**：`pg_stat_activity` 字段、`ADD COLUMN IF NOT EXISTS` 等能力随版本演进，写通用脚本前先 `SHOW server_version;` 确认。

## 六、延伸：日常巡检与批量操作模板

### 6.1 表与索引体检

```sql
-- 看表大小（含索引、附带头部），找膨胀大户
SELECT relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total,
       pg_size_pretty(pg_relation_size(relid))       AS data,
       pg_size_pretty(pg_indexes_size(relid))        AS indexes
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 10;

-- 顺序扫多、膨胀可疑的表（n_live_tup/n_dead_tup 视图字段以版本为准）
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 100000
ORDER BY n_dead_tup DESC;

-- 找没用过的索引（上线满一个统计周期后才可信）
SELECT indexrelname, relname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0 AND schemaname = 'public';
```

这三组查询是例行巡检的基础：第一个看空间去哪了，第二个找需要手工 VACUUM 的表，第三个清理冗余索引（索引不是越多越好，每个索引都在拖慢写入）。

### 6.2 活动会话与锁等待

```sql
-- 正在执行的 SQL 与耗时
SELECT pid, usename, state, now() - query_start AS duration, left(query, 80)
FROM pg_stat_activity
WHERE state = 'active' AND backend_type = 'client backend'
ORDER BY query_start;

-- 找被阻塞的会话（新版本可直接看等待事件）
SELECT pid, usename, wait_event_type, wait_event, left(query, 60)
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';

-- 按表汇总锁
SELECT relation::regclass, mode, granted, count(*)
FROM pg_locks
WHERE relation IS NOT NULL
GROUP BY relation, mode, granted
ORDER BY relation;
```

与「修改最大连接数」篇的连接诊断互补：那篇看「连接有多少、谁占的」，这里看「在跑什么、谁挡了谁」。变更脚本报锁超时时，用第三条按表查锁，通常一眼就能看到持锁者。

### 6.3 批量 DDL 的生成与执行

几十张表要加同一字段、建同一索引时，用 SQL 生成 SQL（psql 的 `\gexec` 或查询后导出再执行）：

```sql
-- 为所有 mon_ 开头的主表与历史表生成加字段语句，\gexec 直接逐条执行
SELECT format('ALTER TABLE %I ADD COLUMN IF NOT EXISTS notify_type varchar(32);', tablename)
FROM pg_tables
WHERE schemaname = 'public' AND tablename LIKE 'mon_%' \gexec
```

`\gexec` 会把每行结果当作 SQL 执行，是批量 DDL 的利器；不想立即执行时去掉 `\gexec` 先人工过一遍生成的语句。批量表名过滤注意排除视图（用 `pg_tables` 只列真表）与分区子表（对父表操作即可，按分区方案区分）。

### 6.4 快速验证脚本：连不上时的四步定位

```bash
# 1) 网络通不通
ping -c 2 dbhost            # 或 telnet dbhost 5432
# 2) 端口有没有服务
psql -h dbhost -p 5432 -U postgres -d postgres -c "select version();"
# 3) 认证是否通过（分离用户/口令问题）
psql "host=dbhost port=5432 user=app dbname=appdb" -c "select current_user, current_database();"
# 4) 库内权限是否正常
psql -U app -d appdb -c "\dp 表名"     # 查看表授权
```

把「网络 → 服务 → 认证 → 授权」四层拆开逐步排，绝大多数「连不上数据库」的问题十分钟内可以定位。

```mermaid
flowchart TD
    A[psql 连不上] --> B{ping 通吗?}
    B -->|不通| B1[网络/DNS/防火墙<br/>换 IP、telnet 5432]
    B -->|通| C{端口有服务吗?}
    C -->|Connection refused| C1[PG 没起或端口不对<br/>pg_ctl status / SHOW port]
    C -->|通| D{报 role/database 不存在?}
    D -->|是| D1["名字写错<br/>\du / \l 核对"]
    D -->|否| E{password authentication failed?}
    E -->|是| E1[口令错或 pg_hba 认证方式不匹配]
    E -->|否| F{连上了但没权限?}
    F -->|是| F1["\dp 看授权<br/>GRANT 补齐"]
    F -->|否| G[正常，检查其他维度]
    B1 --> R[重测]
    C1 --> R
    D1 --> R
    E1 --> R
    F1 --> R
    R --> B
```

图解说明：

- 这条链是严格串行的：前一层不通，后一层的验证结果没有意义，先排除网络再谈权限。
- `Connection refused` 与 `timeout` 含义不同——refused 是没人监听，timeout 是包被丢在路上（防火墙最常见）。
- `password authentication failed` 说明网络与服务都没问题，口令或 `pg_hba.conf` 有问题；不要再去查网络。

### 6.5 一页速查（打印友好）

```text
登录：     psql -h host -p 5432 -U user -d db
执行脚本：  psql -U postgres -d db -v ON_ERROR_STOP=1 -f /path/x.sql
单条查询：  psql -U postgres -d db -Atc "SQL"
库列表：    \l     表列表：\dt     表结构：\d t     索引：\di     角色：\du
加字段：    ALTER TABLE t ADD COLUMN c varchar(32);
加索引：    CREATE INDEX CONCURRENTLY idx ON t(col);   -- 不锁写，不能在事务内
看大小：    SELECT pg_size_pretty(pg_total_relation_size('t'));
杀会话：    SELECT pg_terminate_backend(pid);
看版本：    SELECT version();   /   show server_version;
```

### 6.6 常用命令速查表

| 场景 | 命令 | 说明 |
|---|---|---|
| 登录 | `psql -h host -p 5432 -U user -d db` | 缺省走本地 socket，Windows 走 localhost |
| 免交互 | `PGPASSWORD='xxx' psql ...` / `~/.pgpass` | 口令不进历史与仓库，`.pgpass` 权限 600 |
| 跑脚本 | `psql -d db -v ON_ERROR_STOP=1 -f x.sql` | 出错即停，变更脚本标配 |
| 原子执行 | `psql -d db -v ON_ERROR_STOP=1 --single-transaction -f x.sql` | 失败整体回滚 |
| 单条取值 | `psql -d db -Atc "SQL"` | `-A` 不对齐、`-t` 只输出数据行 |
| 看表结构 | `\d 表名` | 列、类型、约束、外键一次看全 |
| 看对象 | `\l \dt \di \dv \ds \df \du \dx` | 库/表/索引/视图/序列/函数/角色/扩展 |
| 加字段 | `ALTER TABLE t ADD COLUMN c varchar(32);` | 主表与历史表同步改 |
| 幂等加字段 | `ALTER TABLE t ADD COLUMN IF NOT EXISTS c varchar(32);` | PG 9.6+，可重入脚本 |
| 加索引 | `CREATE INDEX CONCURRENTLY idx ON t(col);` | 不阻塞写，但不能在事务块内执行 |
| 批量生成 SQL | `SELECT format(...) ... \gexec` | 让数据库生成并执行 DDL |
| 看表大小 | `SELECT pg_size_pretty(pg_total_relation_size('t'));` | 含索引与附带头部 |
| 看会话 | `SELECT pid, state, query FROM pg_stat_activity;` | 谁在跑、跑多久 |
| 看锁等待 | `SELECT * FROM pg_locks WHERE NOT granted;` | 定位 DDL 卡住的原因 |
| 杀会话 | `SELECT pg_terminate_backend(pid);` | 暴力手段，先确认 PID |
| 回收空间 | `VACUUM (ANALYZE) t;` / `VACUUM FULL t;` | 前者日常，后者锁表重写 |
| 导数据 | `\copy t TO 'f.csv' CSV HEADER` / `\copy t FROM 'f.csv' CSV HEADER` | 客户端侧读写，不碰服务端文件权限 |
| 备份恢复 | `pg_dump` → `psql -f`；`pg_dump -Fc` → `pg_restore` | 纯 SQL 与自定义格式不可混用 |
| 看版本 | `SELECT version();` / `SHOW server_version;` | 写通用脚本前先确认 |

## 七、实战剧本：一次完整的表结构变更

把本篇的命令串成真实工作流——需求：给告警链路增加通知类型字段并上线。

```text
背景：告警规则升级，mon_warn_log 需要记录每条告警走何种通知渠道（notify_type）。

1) 环境确认
   psql -U postgres -d monitor -c "SHOW server_version;"
   psql -U postgres -d monitor -c "\d mon_warn_log"        # 现有结构
   psql -U postgres -d monitor -c "\d mon_warn_log_his"    # 历史表结构

2) 低峰窗口执行（脚本内置防护）
   -- change_notify_type.sql
   SET lock_timeout = '5s';
   ALTER TABLE mon_warn_log     ADD COLUMN notify_type varchar(32);
   ALTER TABLE mon_warn_log_his ADD COLUMN notify_type varchar(32);
   COMMENT ON COLUMN mon_warn_log.notify_type IS '通知类型：1-邮件 2-短信 3-Webhook';
   执行：psql -U postgres -d monitor -v ON_ERROR_STOP=1 -f change_notify_type.sql

3) 验证
   psql -U postgres -d monitor -c "\d mon_warn_log" | grep notify_type
   psql -U postgres -d monitor -c "SELECT count(*) FROM mon_warn_log WHERE notify_type IS NOT NULL;"

4) 应用侧同步：ORM 映射、DTO 校验、INSERT 语句补列名（不依赖列序）

5) 留痕：变更脚本与输出归档到发布单，回滚脚本（DROP COLUMN）一并附上备查
```

步骤 2 的两条 ALTER 分属两张表、不在同一事务（`psql -f` 默认逐条提交），第一条成功第二条失败时会留下「主表有列、历史表无列」的中间态——这正是必须带 `ON_ERROR_STOP` 并把验证步骤做实的原因；要求严格原子性的场景把脚本包进 `BEGIN/COMMIT`。

## 八、速查卡：按场景索引

```text
【连不上】 网络不通 → 端口不通 → 认证失败 → 授权不足（6.4 四步法）
【改表】   \d 表名 看结构 → SET lock_timeout → ALTER → \d 验证 → 应用同步
【跑脚本】 psql -v ON_ERROR_STOP=1 -f x.sql（原子性需求加 --single-transaction）
【看状态】 count(pg_stat_activity) 连接数 / pg_stat_activity where active 在跑什么
           / pg_stat_user_tables 增长与膨胀 / pg_stat_statements 慢查询
【清空间】 VACUUM (ANALYZE) 表;   -- 日常回收
           VACUUM FULL 表;        -- 重写整表换空间，锁表，最后手段
【导数据】 \copy 表 TO 'f.csv' CSV HEADER      -- 服务端/客户端导出
           \copy 表 FROM 'f.csv' CSV HEADER   -- 导入
【看版本】 SELECT version();
```

`\copy` 是 psql 元命令（客户端侧读写文件），与 SQL 层的 `COPY`（服务端侧、需要服务器文件权限）区分使用；运维本机导出一律 `\copy`，避免服务端路径权限问题。

## 九、常见报错速查

```bash
# 连接阶段
psql: error: connection to server at "dbhost", port 5432 failed: Connection refused
    → 网络不通/端口错/库没起：先 ping/telnet，再看远端 pg_ctl status

psql: error: FATAL: role "user" does not exist
    → 用户名错（PG 用户与操作系统用户是两回事），\du 看真实角色名

psql: error: FATAL: database "dbname" does not exist
    → 库名错，\l 看真实库名；或未指定 -d 且与用户同名的库不存在

psql: error: FATAL: too many connections for role "xxx"
    → 角色级或实例级连接满，见《修改最大连接数》篇

# 执行阶段
ERROR:  syntax error at or near ...
    → SQL 语法错；-a 回显定位是脚本第几条语句出的问题

ERROR:  column "notify_type" of relation "mon_warn_log" already exists
    → 重复加列；改用 ADD COLUMN IF NOT EXISTS 或先 \d 核对

ERROR:  canceling statement due to lock timeout
    → 变更拿不到锁被自己设的 lock_timeout 打断，属防护生效；清长事务后重试
```

排错习惯建议：跑脚本时永远 `-a`（回显）+ `ON_ERROR_STOP`，出错的第一现场（第几条、什么错、上下文）直接可从输出定位，避免「跑了一半不知道卡哪」的猜测。

## 十、运维节奏建议

把本篇的散装命令组织成固定节奏，比「想起什么跑什么」有效得多：

- **每日（自动化）**：连接使用率、最长事务、复制延迟、磁盘水位四项巡检（6.2 与「修改最大连接数」篇的 SQL 已覆盖大半），异常才进告警群，正常不发声；
- **每周（人工过目）**：表大小 Top10、死元组 Top10、未使用索引三张报表（6.1），标记需要手工 VACUUM 或删索引的对象，评估后下工单；
- **每次变更（强制模板）**：`\d` 看现状 → `SET lock_timeout` → ALTER/UPDATE → `\d` 验证 → 应用侧同步 → 留档脚本与输出；
- **每次事故后**：把本次用到的诊断 SQL 追加进本篇速查卡，让手册随事故生长。

手册的价值不在「全」，而在「每次都用同一份」：同样的 SQL 反复出现在变更单、巡检脚本与事故复盘中，团队对输出形态形成肌肉记忆，异常一眼可辨。这也是本笔记把原文三条命令扩成手册的目的——命令是入口，节奏才是产出。

## 十一、权限与角色管理速查

日常变更常卡在权限上，把最常用的一组角色管理命令并入速查（详细 ACL 设计超出本篇范围）：

```sql
-- 创建登录角色与业务库（建库者需有 CREATEDB 权限）
CREATE USER app_user WITH PASSWORD '********';      -- 口令走密钥流程，不入仓库
CREATE DATABASE appdb OWNER app_user;

-- 常用授权（在目标库内执行）
GRANT CONNECT ON DATABASE appdb TO app_user;        -- 连库
GRANT USAGE ON SCHEMA public TO app_user;           -- 用 schema
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO app_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
    GRANT SELECT, INSERT, UPDATE ON TABLES TO app_user;  -- 未来新建表也自动授权

-- 回收与查看
REVOKE DELETE ON mon_warn_log FROM app_user;        -- 收回某权限
\dp mon_warn_log                                    -- psql 查看表的授权清单
```

要点两条：`GRANT ... ON ALL TABLES` 只覆盖已存在的表，新建表要靠 `ALTER DEFAULT PRIVILEGES` 补未来时态；角色是全局对象、权限是库内对象，「有用户」不等于「能连库」，「能连库」不等于「能读表」，三层逐级检查。

## 十二、小结

PostgreSQL 日常操作三板斧：`psql -U user -d dbname` 登录，`ALTER TABLE ... ADD COLUMN` 加字段（主表与历史表同步改，注意默认值与 NOT NULL 的成本差异），`psql -U postgres -f /home/db.sql` 执行脚本（必配 `-v ON_ERROR_STOP=1`）。配合 `\d`、`\l`、`\x` 等元命令与 `pg_dump`/`pg_restore` 备份恢复，即可覆盖绝大多数日常变更与排障场景；牢记三条纪律：脚本要可中断、DDL 要防锁等待、口令不入仓。

## 相关笔记

- [locale-lc_ctype](locale-lc-ctype.md)
- [timescaledb时区压缩](timescaledb-timezone-compression.md)
- [修改字段长度](alter-column-length.md)
- [修改最大连接数](alter-max-connections.md)
- [外表修改](alter-foreign-table.md)
