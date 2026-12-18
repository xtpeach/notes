---
title: timescaledb时区压缩
notebook: 专业技能
section: Postgres
source: OneNote 本地全文索引导出
---

# timescaledb时区压缩

timescaledb时区压缩

> **一句话**：时序历史表的维护就是一条「写入 → 压缩 → 保留期删除」的生命周期管道：压缩靠 `segment by`/`order by` 把旧 chunk 列式化省空间，`drop_chunks` 按 chunk 整块删除过期数据（快且不膨胀），而**所有时间边界都受会话时区影响，动手前必须统一时区并用 `timescaledb_information.chunks` 预演删除范围**。

## 一、背景

TimescaleDB 是基于 PostgreSQL 的开源时序数据库扩展（extension），在监控指标、物联网采集、告警日志、业务评分历史等「持续追加、按时间查询、旧数据定期淘汰」的场景里使用广泛。本笔记对应的业务背景是一套监控系统：`mon_indexdata_his` 存监控指标历史数据，`mon_warn_log_his` 存告警日志历史，`d_state_model_*` 系列表存状态模型的结构评分、目标评分等历史快照。这些表共同的特点是数据量随时间线性增长——如果只写不删，磁盘会持续膨胀，索引越来越深，查询计划越来越差，备份时间也越来越长。

因此这类时序表的生产维护通常要做两件事：

1. **压缩（compression）**：把较旧的数据按列式方式压缩存储，通常能把占用空间压缩到原来的几分之一甚至十几分之一，同时压缩后的 chunk 依然可查；
2. **保留策略（retention）**：超过保留期的数据整块删除（drop_chunks），腾出空间。

标题里的「时区」二字指的是：TimescaleDB 的时间桶（time bucket）、压缩窗口和保留边界都涉及时间计算，而 `drop_chunks` 接收的时间参数在带时区类型（`timestamptz`）下会受会话时区影响。同一句「保留 5 天」，服务器时区配置不同，实际删掉的数据边界可能差出几个小时甚至一天。所以配置压缩与保留策略前，必须先统一并确认数据库时区，这就是笔记标题把「时区」和「压缩」放在一起的原因。

## 二、核心概念

### 2.1 hypertable 与 chunk

- **hypertable（超表）**：TimescaleDB 的逻辑大表。用 `SELECT create_hypertable('表名', '时间列')` 把普通表转换成 hypertable，之后写入的数据会被扩展按时间列自动路由到不同的物理分片。hypertable 可以再叠加一个空间分区列（如设备 ID），实现时间 × 空间的二维切分。
- **chunk（块）**：hypertable 的物理分片，每个 chunk 覆盖一段时间窗口（默认 7 天，可用 `chunk_time_interval` 调整，以具体版本为准）。chunk 在物理上就是继承分区（声明式分区出现前的传统继承子表），每个 chunk 有自己的索引，存放在独立的 schema（通常形如 `_timescaledb_internal._hyper_1_2_chunk`）。
- **为什么要按 chunk 管理**：时序数据的典型查询都带时间范围条件，chunk 裁剪（chunk exclusion）可以让查询只扫命中的少数 chunk；同理，删除过期数据时，直接删掉整个 chunk 即可，完全不需要碰其他数据。

#### hypertable 与 chunk 的物理形态

```text
逻辑视图（应用看到的一张大表）
   mon_indexdata_his
   ┌──────────┬───────────┬──────────────────┬───────┐
   │ id       │ index_id  │ collect_time     │ value │
   ├──────────┼───────────┼──────────────────┼───────┤
   │ ...      │ ...       │ ...              │ ...   │
   └──────────┴───────────┴──────────────────┴───────┘
                   │  按 collect_time 自动路由
                   ▼
物理视图（按时间切分的独立子表）
   _timescaledb_internal/
   ├── _hyper_1_1_chunk   [03-01, 03-02)   ← 各自有独立索引
   ├── _hyper_1_2_chunk   [03-02, 03-03)
   ├── _hyper_1_3_chunk   [03-03, 03-04)
   ├── _hyper_1_4_chunk   [03-04, 03-05)
   └── _hyper_1_5_chunk   [03-05, 03-06)   ← 最新写入的 chunk

查询带时间条件时：
   WHERE collect_time >= '03-04'
   → 计划器裁掉 _hyper_1_1~_hyper_1_3，只扫 1_4 与 1_5
   → chunk exclusion：扫描量与命中 chunk 数成正比，与总数据量无关

删除过期数据时：
   DROP TABLE _hyper_1_1_chunk  ← 整块删，不产生死元组、不需要 VACUUM
```

图解说明：

- hypertable 只是「逻辑外壳」，真实数据在 `_timescaledb_internal` 下的若干 chunk 子表里，每个 chunk 有自己的索引与统计信息。
- chunk 的时间范围是创建时按固定间隔切分的，**与「几号」不一定对齐**——所以「保留 5 天」删掉的边界要看 `timescaledb_information.chunks` 的实际 `range_end`，不能按日历推算。
- 保留策略之所以快，是因为它等价于对每个过期 chunk 执行 `DROP TABLE`：不产生死元组、空间立即归还操作系统、耗时与数据行数无关。

### 2.2 压缩机制

TimescaleDB 的原生压缩是**列式压缩**。行存表对「一行」连续存储，列存则把「一列」的值连续存放，同类值聚集后重复度高，压缩效果好。TimescaleDB 的做法是：把旧 chunk 的行重新组织成「段（segment）」，段内按排序列排序，再逐列做压缩编码：

- **segment by 列**：分段的依据，通常是设备 ID、对象 ID 这类「同一值会连续出现多条记录」的列。同一个设备的一批记录落在同一个段里；
- **order by 列**：段内排序依据，通常是时间列，常用降序让最近的数据排在段首；
- 压缩在 chunk 级别进行：一个 chunk 被压缩后就变成压缩形态，查询时如果条件落在压缩 chunk 上，会自动解压参与查询（性能低于未压缩 chunk，但功能可用）。

配置压缩需要两步（接口名与参数随 TimescaleDB 版本变化，1.x/2.x 有差异，以所用版本文档为准）：

```sql
-- 第一步：在 hypertable 上声明压缩属性
ALTER TABLE mon_indexdata_his SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'index_id',
  timescaledb.compress_orderby = 'collect_time DESC'
);
-- 第二步：添加自动压缩策略，比如超过 7 天的 chunk 自动压缩
SELECT add_compression_policy('mon_indexdata_his', INTERVAL '7 days');
```

手动压缩/解压单个 chunk 也有对应接口（如 `compress_chunk('_timescaledb_internal._hyper_1_2_chunk')`，块名从 `timescaledb_information.chunks` 视图里查），用于首次开启压缩时把存量 chunk 分批转过去。

### 2.3 保留策略与 drop_chunks

- `drop_chunks(older_than, table_name)` 的语义是**按 chunk 整块删除**早于指定时间点的数据。它内部对每个符合条件的 chunk 近似执行 `DROP TABLE`（并更新扩展自身的元数据目录），因此：
  - 速度极快，与数据行数无关，只与 chunk 个数有关；
  - 不产生死元组（dead tuple），不需要事后 VACUUM 回收；
  - 磁盘空间立即可被操作系统复用（不像逐行 DELETE 还要等 autovacuum）。
- 第二个参数是目标 hypertable 名，可带 schema 前缀；不带前缀时在当前 search_path 中解析。
- 第一个参数 `older_than` 支持 `INTERVAL`（相对当前时间往前推）、明确的 `TIMESTAMP`/`TIMESTAMPTZ`，部分版本还支持 `newer_than` 反向限定窗口。`INTERVAL '5 days'` 表示「只保留最近 5 天，更早的 chunk 全删」。
- **参数形式随版本变化明显**：TimescaleDB 1.x 的签名是 `drop_chunks(older_than, table_name)`，2.x 引入了命名参数（`older_than =>`、`relation =>`）并调整了默认行为（如是否级联删连续聚合），落地时务必以所用版本的手册为准，不要跨版本照抄。

### 2.4 时区与时间边界

这是本笔记标题强调的要点：

- 如果 hypertable 的时间列是 `timestamp without time zone`，`drop_chunks(INTERVAL '5 days')` 的边界按「服务器当前本地时间」往前推 5 天，计算结果与 `SHOW timezone` 下的 `now()` 一致；
- 如果时间列是 `timestamptz`，存储的是绝对时间点，展示按会话时区；边界计算同样受会话时区影响，跨时区客户端执行清理任务时，看到的时间边界可能与预期不同；
- chunk 的边界本身是在 `create_hypertable` 时按固定间隔切分的，与「几号」不一定对齐；用 `time_bucket` 查询聚合时同理。实践中建议：**服务器统一时区（如 `timezone = 'Asia/Shanghai'`）、清理脚本固定在同一环境执行**，避免不同时区的会话各自跑出不同的边界。

时区相关检查语句：

```sql
SHOW timezone;                              -- 查看当前会话时区
SELECT now();                               -- 当前时间（timestamptz 按会话时区显示）
ALTER SYSTEM SET timezone = 'Asia/Shanghai';-- 服务级修改
SELECT pg_reload_conf();                    -- 重载配置使 timezone 生效
```

## 三、用法：手动清理历史 chunk

### 3.1 清理前先看有哪些 chunk

任何清理动作前，先确认目标 hypertable 上存在哪些 chunk、时间范围是什么：

```sql
SELECT chunk_schema, chunk_name, range_start, range_end, is_compressed
FROM timescaledb_information.chunks
WHERE hypertable_name = 'mon_indexdata_his'
ORDER BY range_start;
```

`timescaledb_information.chunks` 视图列出每个 chunk 的 schema、名字、时间范围与压缩状态（视图字段名以版本为准）。对照这个结果就能预判「5 天保留策略会删掉哪几个 chunk」，做到心中有数再动手。

### 3.2 本笔记保留的清理脚本：逐表 drop_chunks

以下是一组生产环境实际使用的清理语句，统一保留 5 天，超出部分整块删除：

```sql
-- 监控指标历史表：保留 5 天
SELECT drop_chunks(INTERVAL '5 days', 'mon_indexdata_his');
-- 告警日志历史表：保留 5 天
SELECT drop_chunks(INTERVAL '5 days', 'mon_warn_log_his');

-- 状态模型·结构评分相关历史表（按对象/指标/对象类型细分的三张表）
SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_structure_score_his');
SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_structure_score_object_metric_his');
SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_structure_score_object_type_his');

-- 状态模型·目标评分相关历史表（评分主表、评分项、指标三张表）
SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_target_score_his');
SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_target_score_item_his');
SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_target_score_metric_his');
```

输出说明：每条语句成功后返回一个行集，列出本次被删除的 chunk（`chunk_schema`、`chunk_name`、起止时间等字段，字段名随版本略有差异）；如果没有符合条件（即没有超过 5 天）的 chunk，返回空集——这是正常现象，不代表执行失败。

### 3.3 用定时任务固化

手动执行容易漏、也容易忘，生产上应把上述语句固化成定时任务。两种常见方式：

**方式一：pg_cron 扩展**（PostgreSQL 侧直接调度，需要先安装扩展并以版本支持为准）：

```sql
SELECT cron.schedule('drop-his-chunks', '30 2 * * *', $$
SELECT drop_chunks(INTERVAL '5 days', 'mon_indexdata_his');
SELECT drop_chunks(INTERVAL '5 days', 'mon_warn_log_his');
SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_structure_score_his');
SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_target_score_his');
-- 其余各表同理，逐条列出
$$);
```

**方式二：操作系统 crontab**，通过 psql 执行脚本：

```bash
# 每天 02:30 用 postgres 用户连库执行清理脚本
30 2 * * * psql -U postgres -d monitor -f /opt/scripts/drop_his_chunks.sql >> /var/log/drop_his_chunks.log 2>&1
```

也可以直接在 TimescaleDB 层面配置自动保留策略（如 `add_retention_policy('表名', INTERVAL '5 days')`，接口以版本为准），由扩展内部的后台 worker 调度，与压缩策略配套使用即可，无需外部 cron。两种思路选其一，避免 cron 与内置策略重复执行（重复执行本身无害，但日志和监控会混乱）。

### 3.4 压缩 + 保留的完整维护链路

一张新时序表从建表到稳态运行的完整流程：

```sql
-- 1) 建普通表
CREATE TABLE mon_indexdata_his (
    id         bigserial,
    index_id   int4 NOT NULL,
    collect_time timestamptz NOT NULL,
    value      float8
);
-- 2) 转成 hypertable，按 collect_time 自动分 chunk（间隔 1 天举例）
SELECT create_hypertable('mon_indexdata_his', 'collect_time',
                         chunk_time_interval => INTERVAL '1 day');
-- 3) 开启压缩：按 index_id 分段、时间倒序
ALTER TABLE mon_indexdata_his SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'index_id',
  timescaledb.compress_orderby = 'collect_time DESC'
);
-- 4) 自动压缩：超过 7 天的 chunk 压缩
SELECT add_compression_policy('mon_indexdata_his', INTERVAL '7 days');
-- 5) 保留：超过 5 天的 chunk 删除（或用 add_retention_policy 自动化）
SELECT drop_chunks(INTERVAL '5 days', 'mon_indexdata_his');
```

数据流向：新写入进入未压缩 chunk；chunk 老化越过压缩阈值后被压缩（省空间）；再老化越过保留阈值后被 drop_chunks 整块删除（彻底腾空间）。三个阈值依次递增，形成「写入 → 压缩 → 删除」的生命周期管道。

## 四、常见问题与注意事项

1. **权限**：drop_chunks 与压缩策略通常要求 hypertable 的 owner 或超级用户执行；用业务账号跑定时任务时报权限错误时，把脚本改由表属主执行或显式授权（不同版本权限模型有差异，以文档为准）。
2. **级联删除依赖**：如果 hypertable 上建有连续聚合（continuous aggregate），drop_chunks 老版本默认会拒绝或级联删除聚合数据，2.x 提供 `cascade_to_materializations` 之类的参数控制该行为（参数名以版本为准）。配置保留策略前必须先确认连续聚合的时间范围是否小于保留期，否则聚合视图会出现空洞。
3. **时区边界偏差**：表现为「删多了/少删了一天」。排查顺序：`SHOW timezone` 确认会话时区 → `SELECT now()` 确认服务器时钟 → 检查 `timescaledb_information.chunks` 中 chunk 的实际边界。跨时区团队协作时，把清理脚本里的 `INTERVAL` 改成明确的 `TIMESTAMP '...'` 边界也可以消除歧义。
4. **删除不可恢复**：drop_chunks 是物理删除，删除前确认备份策略；必要时先用 `SELECT ... WHERE time < now() - INTERVAL '5 days'` 抽样确认边界外确实无近期数据，再执行。
5. **阈值顺序不能颠倒**：保留期必须大于压缩阈值（先压缩后删除）。如果保留 5 天、压缩 7 天，数据还没来得及压缩就被删了，压缩策略完全失效。
6. **chunk 时间间隔的选择**：间隔太小会产生海量小 chunk（每个都有独立索引，元数据压力大，计划器变慢）；太大则压缩、删除粒度太粗，过期数据迟迟不能释放。经验上让单个 chunk 覆盖的行数在百万到千万级、或 1/4 天到 1 天区间，再结合数据量调整，以实测为准。
7. **不要用 DELETE 清理时序数据**：逐行 DELETE 产生大量死元组、索引膨胀，还要 autovacuum 长时间回收，磁盘占用不降反升；drop_chunks 是标准答案。
8. **监控清理任务本身**：对定时任务加日志与告警（如 pg_cron 的 `cron.job_run_details` 视图，版本支持为准），任务静默失败几天后磁盘告警才发现，是常见事故。

## 五、进阶用法补充

### 5.1 存量 chunk 的批量压缩

首次开启压缩时，已存在的历史 chunk 不会自动变压缩形态，策略只对「新越过阈值」的 chunk 生效。存量数据要一次性转过去，可循环调用 `compress_chunk`（函数名与视图字段以版本为准）：

```sql
DO $$
DECLARE r record;
BEGIN
  FOR r IN
    SELECT chunk_schema, chunk_name
    FROM timescaledb_information.chunks
    WHERE hypertable_name = 'mon_indexdata_his'
      AND range_end < now() - INTERVAL '7 days'   -- 只压已超过压缩阈值的
      AND NOT is_compressed                        -- 跳过已压缩的
  LOOP
    PERFORM compress_chunk(format('%I.%I', r.chunk_schema, r.chunk_name)::regclass);
  END LOOP;
END $$;
```

批量压缩是重 IO 操作，建议低峰期分批执行，压一批观察一批的磁盘与延迟指标。

### 5.2 观察压缩效果

部分版本提供 `hypertable_compression_stats('表名')`、`chunk_compression_stats('表名')` 之类的函数或视图，返回压缩前后的字节数对比（接口以版本为准）。没有现成函数时，也可以对比 `\dt+` 中该 chunk 表与 `_timescaledb_internal` 下压缩索引/表的大小来粗估压缩比。压缩比与 segment by/order by 的选择强相关：分段列基数越高（如把唯一 ID 当 segment by），压缩效果越差。

### 5.3 连续聚合与保留策略的配合

如果业务需要天级/周级统计（报表常用），TimescaleDB 的**连续聚合（continuous aggregate）**会自动维护物化的聚合结果。配置 drop_chunks 保留策略时要注意：原始数据被删后，聚合结果是否保留、按什么粒度保留，取决于版本对级联删除的处理（`cascade_to_materializations` 类参数，以版本为准）。常见设计是「原始明细保留 5 天，连续聚合保留数月」，让报表查聚合、排障查明细。

### 5.4 没有_TIMESCALEDB 时的替代思路

如果环境不允许安装 TimescaleDB，可用 PostgreSQL 原生**声明式分区**（`PARTITION BY RANGE (时间列)`）配合 `pg_partman` 扩展实现类似的「按时间自动建分区/删过期分区」，删除过期数据同样是删分区，成本与 drop_chunks 相当；缺的是内置的列式压缩与连续聚合（PG 后续版本提供了表级压缩等能力，能力边界以版本为准）。选型时按「能否装扩展、要不要压缩、报表怎么查」三个问题决定。

## 六、运维记录模板与监控

### 6.1 变更记录怎么留

每次对时序表动压缩/保留策略，留下四要素，半年后回看时不至于两眼一抹黑：

```text
时间：2026-03-10 02:30~02:55（pg_cron 触发，耗时 25 分钟）
对象：mon_indexdata_his（8 张 _his 表中的第 1 张）
动作：drop_chunks(INTERVAL '5 days')；本次删除 chunk 4 个（2026-03-04 之前）
结果：释放 38 GB；表总大小 210GB → 172GB；无报错；连续聚合未受影响
```

「删除了哪些 chunk」的明细建议执行前先 `SELECT ... FROM timescaledb_information.chunks WHERE range_end < ...` 存档一份——drop_chunks 的返回集只在当次事务里可见，事后无从追溯。

### 6.2 给清理任务加健康检查

监控一个「什么都不做也是成功」的定时任务，不能只看退出码，要看效果：

```sql
-- 最近 2 天该表有没有新 chunk 被删除的痕迹：看最老 chunk 的时间
SELECT min(range_start) AS oldest_kept
FROM timescaledb_information.chunks
WHERE hypertable_name = 'mon_warn_log_his';
-- 期望：oldest_kept ≈ now() - 5 天。若明显更老，说明清理任务已静默失败
```

把这个查询放进巡检（阈值：oldest_kept 早于 now()-6 天即告警），可以覆盖「cron 挂了、口令过期、函数签名不兼容」等一切静默失败场景。

### 6.3 磁盘水位与容量预估

时序库的容量规划口诀：「**净增速 ≈ 每日新增 - 每日清理**，压缩只改变系数」：

- 每日新增：按采样频率 × 行宽估算，并与 `pg_total_relation_size` 的日增量实测对齐；
- 压缩系数：开启压缩后旧数据按实测压缩比折算（先在测试 chunk 上压一块得实测值，不要用宣传值）；
- 峰值预留：预留一个完整保留周期 + 压缩前未压缩数据的最大重叠窗口（保留 5 天、压缩 7 天时，第 5~7 天的数据以未压缩形态同时存在，这是空间的峰值点）。

把这三笔账写进扩容评估文档，磁盘告警就不是玄学。

## 七、小结

TimescaleDB 时序历史表的维护是一条「写入 → 压缩 → 保留期删除」的生命周期管道：压缩用 `timescaledb.compress` + segment by/order by 把旧 chunk 列式存储，`drop_chunks(INTERVAL '5 days', '表名')` 按 chunk 粒度整块删除过期数据，效率与数据量无关且不产生膨胀。涉及时间边界时必须统一服务器时区，动手前用 `timescaledb_information.chunks` 预演删除范围，再用 pg_cron 或内置保留策略固化为每日任务。TimescaleDB 各版本的接口签名与默认行为差异较大，所有具体参数以所用版本文档为准。

## 相关笔记

- [locale-lc_ctype](locale-lc-ctype.md)
- [修改字段长度](alter-column-length.md)
- [修改最大连接数](alter-max-connections.md)
- [外表修改](alter-foreign-table.md)
- [常用命令](common-commands.md)
