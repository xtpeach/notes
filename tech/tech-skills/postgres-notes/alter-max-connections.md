---
title: 修改最大连接数
notebook: 专业技能
section: Postgres
source: OneNote 本地全文索引导出
---

# 修改最大连接数

> **一句话**：`max_connections` 是资源闸门不是性能旋钮——先用 `pg_stat_activity` 定位是谁占满了连接，改参数只是**重启生效**的兜底手段，长期靠连接池收敛与中间件。

修改最大连接数

## 一、背景

PostgreSQL 采用「每连接一个后端进程」的连接模型：客户端每建立一个连接，postmaster 主进程就 fork 出一个独立的后端（backend）进程为其服务。每个进程消耗数 MB 到十几 MB 的基础内存，执行排序、哈希时还会按 `work_mem` 等参数临时申请更多；进程数量本身也受操作系统 `ulimit` 限制。因此必须有参数控制并发连接上限，这就是 `max_connections`。

当应用连接池配置过大、多实例叠加、或代码里存在连接泄漏（borrow 后不归还）时，连接数会被打满，新连接报错：

```
FATAL: sorry, too many clients already
```

处理这类问题的完整链路是：**先诊断**（当前连接用掉多少、被谁占着、离上限多远），**再调整**（改 `max_connections` 并重启），**长期靠治理**（连接池收敛 + 中间件）。本笔记按这个链路整理常用 SQL 与操作步骤。

## 二、核心概念

### 2.1 连接模型与内存代价

与 MySQL 线程模型（线程比进程轻量）不同，PostgreSQL 的进程模型让「连接」更昂贵：

- 每个后端进程有自己的内存上下文（catalog 缓存、执行计划缓存等）；
- 所有后端共享的 buffer pool 固定（`shared_buffers`），连接越多，每连接私有内存总量越大；
- 高并发短连接场景下，进程创建/销毁的开销也很显著。

所以 `max_connections` 不是越大越好：它约束的是「资源上限」，而不是「性能开关」。盲目调到几千，连接洪峰时会先 OOM 再宕库。

```text
PostgreSQL 进程模型（一条连接 = 一个进程）

        ┌─────────────────────────────┐
        │  postmaster（主进程，1 个）   │  ← 监听端口、fork 子进程
        └──────────┬──────────────────┘
     ┌───────────┼───────────┬────────────┐
     ▼           ▼           ▼            ▼
  backend1   backend2   backend3    backendN   ← 每连接一个进程
  ~5MB 私有   ~5MB 私有   ~5MB 私有    ~5MB 私有
     │           │           │            │
     └───────────┴───────────┴────────────┘
                     │
        ┌────────────┴────────────┐
        ▼                         ▼
  shared_buffers              work_mem
  （共享，固定大小）        （每连接，按算子临时申请）
  例：8GB                     例：32MB × 算子数

  进程总量还受 OS 限制：ulimit -n / ulimit -u
  → 连接数上限 = min(max_connections, OS 允许的进程数, 内存能撑住的数)
```

图解说明：

- 私有内存部分随连接数**线性增长**，这就是「调大 `max_connections` 有内存代价」的物理原因。
- `shared_buffers` 是共享的、不随连接数增长，但它和私有内存抢的是同一块物理内存，OOM 时一起完蛋。
- 最后一行是真正的天花板：`max_connections` 设 5000 但 `ulimit -u` 只有 1024 时，多出来的连接根本 fork 不出来。

### 2.2 相关参数

- **`max_connections`**：允许的最大并发连接数，默认 100（各发行版打包默认可能不同，以具体版本为准）。
- **`superuser_reserved_connections`**：为超级用户保留的连接槽，默认 3。普通用户连接数达到 `max_connections - superuser_reserved_connections` 后就无法再连，但超级用户仍能从保留槽登录做诊断和清理——这是「连接打满后还有救」的机制。
- **`reserved_connections`**：PostgreSQL 16 新增的普通角色保留槽（以版本支持为准），可将保留槽分配给指定角色组。
- 复制相关：`max_wal_senders`、`max_replication_slots` 等也占用连接预算，规划容量时要一并计入。

### 2.3 生效方式（最容易踩的坑）

`max_connections` 与 `superuser_reserved_connections` 属于 **postmaster 启动期参数（PGC_POSTMASTER）**：修改后必须**重启 PostgreSQL 实例**才生效，仅 reload 无效。这与 `work_mem`（会话级）等参数完全不同。生产实例重启需要走变更窗口，这正是「不要随意调大、优先池化治理」的另一个理由。

```bash
# Linux systemd 系统重启示例（服务名以实际为准）
systemctl restart postgresql
# 或
pg_ctl restart -D /data/pgdata
```

### 2.4 参数生效范围

```mermaid
flowchart TD
    A[修改一个 GUC 参数] --> B{pg_settings.context 是什么?}
    B -->|user| C[会话内 SET 即可<br/>如 SET work_mem]
    B -->|superuser| D[超级用户本会话可改<br/>如 SET idle_in_transaction_session_timeout]
    B -->|sighup| E["reload 生效<br/>pg_reload_conf() / SELECT pg_reload_conf"]
    B -->|postmaster| F[必须重启实例<br/>max_connections<br/>superuser_reserved_connections]
    C --> G[立即生效]
    D --> G
    E --> H[新会话采用新值]
    F --> I[重启窗口 + 回滚预案<br/>且需核对内存预算]
    G --> J["确认: SHOW 参数名"]
    H --> J
    I --> J
```

图解说明：

- 四档生效范围里，只有 `postmaster` 档需要重启，而 `max_connections` 恰好在最重的那一档——所以调它必须走变更窗口。
- `reload` 只影响**新建立**的会话，已有的连接仍用旧值，这一点常被误认为「reload 没生效」。
- 判断某参数属于哪一档，标准动作是查 `pg_settings.context`，不要凭记忆。

## 三、用法：先诊断、再修改

### 3.1 连接占用诊断 SQL

本笔记整理的常用诊断语句（原文行内空格缺失处已修正为合法 SQL）：

```sql
-- 当前总共正在使用的连接数
SELECT count(1) FROM pg_stat_activity;

-- 显示系统允许的最大连接数
SHOW max_connections;

-- 显示系统保留的超级用户连接数
SHOW superuser_reserved_connections;

-- 按照用户分组查看连接分布，找出连接大户
SELECT usename, count(*) FROM pg_stat_activity GROUP BY usename ORDER BY count(*) DESC;

-- 查看数据库版本（不同版本的视图字段与默认参数有差异）
SHOW server_version;
```

解读要点：

- `count(1) FROM pg_stat_activity` 的结果包含后台 worker、walsender 等非客户端会话，比「业务连接数」略大；只看客户端可加 `WHERE backend_type = 'client backend'`（10+ 版本支持该列）。
- `SHOW max_connections` 返回当前生效值；`SELECT setting FROM pg_settings WHERE name='max_connections'` 还能看到 `pending_restart` 字段判断是否处于「改了待重启」状态（10+ 支持）。

### 3.2 更细粒度的泄漏定位

```sql
-- 按状态分组：active 在干活，idle 空闲池，idle in transaction 是可疑泄漏/长事务
SELECT state, count(*) FROM pg_stat_activity GROUP BY state ORDER BY count(*) DESC;

-- 空闲会话明细：看来源 IP、应用名、起始时间，定位到具体应用实例
SELECT pid, usename, application_name, client_addr, state, backend_start, state_change, left(query, 60) AS last_query
FROM pg_stat_activity
WHERE state = 'idle'
ORDER BY backend_start;
```

按 `usename`（数据库用户）+ `application_name` + `client_addr` 三个维度分组统计，通常能把连接洪峰精确归因到某个应用、某个实例甚至某段代码。

### 3.3 修改最大连接数

```sql
-- 修改参数：写入数据目录下的 postgresql.auto.conf（需要超级用户或 pg_write_all_settings 权限）
ALTER SYSTEM SET max_connections = 500;
```

`ALTER SYSTEM` 等价于手工编辑 `postgresql.conf`（写入 `postgresql.auto.conf`，优先级更高），**重启后生效**：

```bash
systemctl restart postgresql
```

重启后验证：

```sql
SHOW max_connections;   -- 期望返回 500
```

也可以直接编辑 `postgresql.conf` 中的 `max_connections = 500` 后重启，效果一致。调整 `superuser_reserved_connections` 同理（改参数 + 重启）。

### 3.4 连接打满时的紧急处理

普通用户已登不进去时，用超级用户从保留槽登录，清理占用会话：

```sql
-- 看谁占着（重点看 idle 与 idle in transaction）
SELECT pid, usename, client_addr, state, backend_start, left(query, 60)
FROM pg_stat_activity ORDER BY backend_start;

-- 终止指定会话（回滚其未提交事务并断开）
SELECT pg_terminate_backend(12345);

-- 仅取消正在执行的查询，不切断连接
SELECT pg_cancel_backend(12346);
```

应急完成后回到根因：调池配置或修泄漏代码，否则重启后很快再次打满。

## 四、常见问题与注意事项

1. **改了不生效**：`max_connections` 需要重启；只 `SELECT pg_reload_conf()` 无效。用 `pg_settings` 的 `pending_restart` 列确认状态。
2. **内存预算先行**：调大上限前估算峰值内存 ≈ 连接数 ×（基础进程内存 + work_mem × 活跃算子数）。上限翻倍前先确认机器内存余量，否则连接洪峰触发 OOM killer。
3. **保留槽必须保留**：`superuser_reserved_connections` 不要设为 0，那是连接打满时唯一的自救通道。
4. **池化才是长期方案**：应用侧连接池（HikariCP、Druid 等）的 `maxPoolSize × 应用实例数` 必须明显小于 `max_connections`，并给运维/备份/监控预留连接；跨应用共享大库时引入 PgBouncer（transaction pooling 模式）把数据库侧连接数压到几百以内。
5. **PgBouncer 与 prepared statement**：transaction 模式下部分驱动的事务级 prepared statement 会冲突（老版本 PostgreSQL JDBC 与它的兼容问题，新版驱动已支持），上中间件前做回归验证。
6. **短连接风暴**：函数式脚本频繁建连时，`max_connections` 再大也扛不住 fork 风暴，同样交给池化解决；客户端启用连接复用。
7. **版本差异**：不同 PG 大版本的 `pg_stat_activity` 字段（`backend_type`、等待事件 `wait_event` 等）与默认参数存在差异，写诊断脚本前先 `SHOW server_version;` 对照该版本文档。
8. **监控前置**：把「连接使用率 = 当前连接数 / max_connections」纳入监控（阈值如 80% 告警），在报 `too many clients already` 之前介入。

### 4.1 超限报错排查决策树

```mermaid
flowchart TD
    A["报错: sorry, too many clients already"] --> B{还能用超级用户连上吗?}
    B -->|能| C[走保留槽登录<br/>查 pg_stat_activity]
    B -->|不能| B1[确认 superuser_reserved_connections > 0<br/>否则重启实例用本地 socket 救]
    B1 --> C
    C --> D{按 state 分组的结果}
    D -->|idle 占绝大多数| D1[连接池常驻空闲<br/>调小 maximumPoolSize 或上 PgBouncer]
    D -->|idle in transaction 多| D2[事务悬挂/泄漏<br/>pg_terminate_backend + 修代码]
    D -->|active 占多数| D3[慢查询堆积<br/>pg_stat_statements 找 TOP SQL]
    D -->|按 usename 集中在一两个账号| D4[某应用池配大或连接泄漏<br/>按 application_name/client_addr 定位到实例]
    D1 --> E[应急清理<br/>pg_terminate_backend]
    D2 --> E
    D3 --> E
    D4 --> E
    E --> F[根因修复后再评估是否需要调大 max_connections]
    F --> G{内存预算够吗?}
    G -->|不够| G1[优先池化/中间件<br/>不调上限]
    G -->|够| G2[ALTER SYSTEM SET + 走重启窗口]
```

图解说明：

- 第一步永远是「能不能用超级用户连上」：保留槽存在与否，决定了你是否只能重启救火。
- 按 `state` 分组是分水岭：`idle` 多是池配置问题，`active` 多是 SQL 与并发设计问题，两条路的治理手段完全不同。
- 清理只是应急，`pg_terminate_backend` 之后必须回到根因，否则重启后很快再次打满。

## 五、延伸：参数体系、连接状态与池化模式

### 5.1 pg_settings 与参数生效级别

判断「改了要不要重启」，看 `pg_settings` 的 `context` 列（`pending_restart` 列还能看出有没有改了待重启的值）：

```sql
SELECT name, setting, unit, context, pending_restart
FROM pg_settings
WHERE name IN ('max_connections',
               'superuser_reserved_connections',
               'work_mem',
               'idle_in_transaction_session_timeout');
```

`context` 取值含义（通用规则，具体以版本为准）：`user` 会话内可改；`superuser`/`superuser_backend` 超级用户可改；`sighup` reload 生效；`postmaster` 必须重启——`max_connections` 与保留连接数都在最后一档。调整任何参数前先看它属于哪一档，避免「改完以为生效了」的乌龙。

### 5.2 idle in transaction 与超时保护

`pg_stat_activity` 的 `state` 值语义要分清：

- `active`：正在执行 SQL；
- `idle`：连接空闲（连接池里的常态，量最大通常属正常）；
- `idle in transaction`：开着事务但不在执行——**最危险的状态**，它持有的锁不释放、阻塞 VACUUM 推进（xid 老化），多半对应代码里「开了事务不提交/忘记提交」；
- `idle in transaction (aborted)`：事务内语句报错后未回滚。

```mermaid
stateDiagram-v2
    state "已连接" as Conn
    state "active 执行 SQL" as Active
    state "idle 空闲（已提交）" as Idle
    state "active in transaction 事务中执行" as InTx
    state "idle in transaction 空闲但事务未提交" as IdleTx
    state "idle in transaction (aborted) 出错未回滚" as IdleTxErr
    [*] --> Conn
    Conn --> Active: 收到查询
    Active --> Idle: 语句结束且事务已提交
    Active --> InTx: 语句开启事务
    InTx --> IdleTx: 空闲但事务未提交
    IdleTx --> Active: 继续执行
    IdleTx --> IdleTxErr: 事务内语句报错
    IdleTxErr --> Active: 应用回滚后继续
    InTx --> Idle: COMMIT
    Idle --> [*]: 断开
    IdleTx --> [*]: 断开（事务回滚）
    note right of IdleTx
        最危险状态：持锁不放、阻塞 VACUUM
        通常是代码漏了 commit/rollback
    end note
```

图解说明：

- 状态机里 `idle` 与 `idle in transaction` 的分界点就是「事务有没有提交」，这一个布尔差别带来了完全不同的资源占用。
- `idle in transaction` 会持有锁并让事务 ID 变老，从而阻塞 VACUUM 回收，是连接类事故中最容易拖垮全库的一种。
- `idle in transaction (aborted)` 表示事务里出过错而应用没回滚，它比前者更糟，因为错误已经发生却没人收拾。

对第二类空闲连接可配置保护超时（参数按版本支持情况使用）：

```sql
ALTER SYSTEM SET idle_in_transaction_session_timeout = '5min';
SELECT pg_reload_conf();   -- 该参数为 sighup 级，reload 即可生效
```

### 5.3 内存预算估算示例

调大上限前做一次粗算（数字为演示用经验量级，实际以监控为准）：假设每连接基础内存约 5 MB，执行排序/哈希时最多再用 2 个 `work_mem`（设 32 MB）：

- 基础部分：500 连接 × 5 MB ≈ 2.5 GB；
- 活跃部分：并发 50 个重查询 × 64 MB ≈ 3.2 GB；
- 峰值 ≈ 6 GB 上下，再加 shared_buffers、OS 页缓存与备份进程余量，机器 16 GB 内存就比较紧张。

结论：连接数与 work_mem 不能同时拉满；上调 `max_connections` 前先把这套账算一遍，或者干脆用连接中间件把数据库侧连接压到几百以内。

```text
连接预算分配（max_connections = N 的槽位怎么分）

  ┌─────────────────────────────────────────────┐
  │  N = 500                                  │
  ├─────────────────────────────────────────────┤
  │  业务连接（Σ 各实例 maximumPoolSize）        │  ~360
  ├─────────────────────────────────────────────┤
  │  superuser_reserved_connections（自救槽）    │  ~3
  ├─────────────────────────────────────────────┤
  │  复制 / walsender / 逻辑订阅                 │  ~20
  ├─────────────────────────────────────────────┤
  │  备份、监控采集、运维脚本                     │  ~17
  ├─────────────────────────────────────────────┤
  │  预留缓冲（突发、发布期翻倍）                │  ~100
  └─────────────────────────────────────────────┘
  规则：业务那一份必须远小于 N，
        监控与备份有专用额度，不与业务抢槽
```

图解说明：

- 预算表是「连接治理」的最小单位：每一个占槽的东西都要在这张表上有一行，看不见的行就是隐患。
- 预留缓冲不能省——发布期新旧实例并存，连接需求瞬时翻倍，没有缓冲就会直接见 `too many clients`。
- 监控与备份给专用额度（PG 16+ 用 `reserved_connections`），可以避免「业务把监控挤下线后没人发现」这种次生故障。

### 5.4 PgBouncer 的三种池化模式

- **session pooling**：客户端连着期间独占一个数据库连接，兼容性最好、省的连接最少；
- **transaction pooling**：事务结束即归还连接，数据库侧连接数最少，但**不能使用会话级特性**（会话级 `SET`、advisory lock、跨事务的 prepared statement 早期限制等，随版本改进）；
- **statement pooling**：语句级复用，只适合不带多语句事务的场景，用得少。

选型口诀：应用用了会话级特性就选 session；追求极致收敛且代码规范则选 transaction，切换前必须回归测试（JDBC 驱动新版已适配 transaction 模式，以驱动版本为准）。

### 5.5 应急处理脚本模板

连接打满时的完整操作序列（超级用户从保留槽登录执行）：

```sql
-- 1) 看占用大户
SELECT usename, client_addr, state, count(*)
FROM pg_stat_activity
GROUP BY usename, client_addr, state
ORDER BY count(*) DESC;

-- 2) 杀掉超过 1 小时的 idle 会话（先确认它们不是常驻连接池的合法空闲）
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state = 'idle'
  AND now() - state_change > INTERVAL '1 hour'
  AND backend_type = 'client backend';

-- 3) 杀掉事务挂起的会话
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state LIKE 'idle in transaction%'
  AND now() - xact_start > INTERVAL '10 minutes';
```

注意第 2 步会把连接池的空闲连接也杀掉（池会自动重连，但会造成应用抖动），优先按 `client_addr`/`application_name` 圈定可疑来源再执行。

## 六、延伸二：应用侧连接池配置与监控落地

### 6.1 HikariCP 侧的配套参数

数据库侧调 `max_connections` 的同时，应用侧池参数必须对齐（以 HikariCP 为例，其他池概念相同）：

```properties
# 单实例最大连接数：所有应用实例之和 + 运维预留 < max_connections
maximumPoolSize=20
# 最小空闲连接：与 maximumPoolSize 相等可避免动态伸缩抖动（官方推荐固定大小池）
minimumIdle=20
# 拿连接超时：池耗尽时快速失败而不是无限等待
connectionTimeout=3000
# 空闲连接存活：小于数据库/中间件侧的空闲超时，避免被先杀
maxLifetime=1800000
# 连接泄漏检测：借出超过阈值打警告日志，抓泄漏代码的利器
leakDetectionThreshold=60000
```

一个常见的容量算式：`max_connections >= Σ(各应用 maximumPoolSize) + superuser_reserved_connections + 复制/运维预留`。四个应用实例 × 20 池 = 80，加预留 20，`max_connections=100` 的默认值刚好够用——超出的应用一上线就打满，这就是「没改任何代码却突然 too many clients」的常见剧本。

### 6.2 把连接监控做进告警

```sql
-- 连接使用率（阈值告警常用 80%）
SELECT round(100.0 * count(*) FILTER (WHERE backend_type = 'client backend')
             / current_setting('max_connections')::int, 1) AS usage_pct
FROM pg_stat_activity;

-- 近 5 分钟内 idle in transaction 最长持续时间（泄漏/事务悬挂预警）
SELECT coalesce(max(now() - xact_start), INTERVAL '0') AS longest_open_tx
FROM pg_stat_activity
WHERE state LIKE 'idle in transaction%';
```

采集频率建议 30~60 秒；告警分级：使用率超 80% 警告、超 90% 严重、出现 `too many clients already` 字样的日志直接致命级。有了这两条曲线，「连接打满」从事故退化为提前一周可见的趋势。

### 6.3 版本新特性提示

PostgreSQL 16 引入了 `reserved_connections` 参数：在 `max_connections - superuser_reserved_connections - reserved_connections` 之外再为特定角色（需 `pg_use_reserved_connections` 权限）预留槽位，典型用途是给监控采集账号、备份账号留专用通道，不再与业务抢连接。老版本无此参数，等价效果要靠账号配额或中间件实现（以具体版本支持为准）。

### 6.4 复盘模板：连接事故的标准归因

每次连接事故后按四个问题写复盘，能沉淀出团队的连接治理规范：

1. 谁占的？（按 usename/client_addr/application_name 分组的时间线）
2. 为什么占？（池配错、泄漏、慢查询堆积、发布期流量翻倍…）
3. 什么挡住了自救？（无保留槽、无监控、无超时、 PgBouncer 未上…）
4. 结构性措施是什么？（池参数收敛、leakDetectionThreshold 常开、监控告警、中间件上量）

## 七、常见报错与现象速查

```text
FATAL: sorry, too many clients already
    → 连接数达上限。应急：超级用户走保留槽登录，pg_terminate_backend 清 idle；
      根因：池参数收敛 / 泄漏修复 / 评估调大 max_connections（重启生效）

FATAL: remaining connection slots are reserved for non-replication superuser connections
    → 普通槽已满，只剩超级用户保留槽。说明业务连接彻底打满；操作同上

FATAL: too many connections for role "xxx"
    → 该角色配置了 CONNECTION LIMIT（ALTER ROLE ... CONNECTION LIMIT n），
      是角色级限额而非实例上限；调整角色限额

FATAL: password authentication failed / no pg_hba.conf entry
    → 认证问题，与连接数无关；别把它当连接满处理

连接数高但系统不慢
    → 多半是连接池的常驻空闲连接（idle），属正常水位；看 active 数量而非总数

连接数不高但建立新连接很慢
    → 检查 DNS 反解析（log_hostname）、认证方式（scram 迭代）、连接风暴；考虑池化复用
```

区分「总量高」与「活跃高」是连接诊断的分水岭：**总量高看池配置与保留策略，活跃高看慢查询与并发设计**，两者的治理手段完全不同——前者是资源分配问题，后者是 SQL 与架构问题。

## 八、与其他运维场景的联动

连接数治理与另外几类运维活动有直接的相互影响，规划时放在一起看：

- **与慢查询治理联动**：连接打满常常是慢查询的下游症状——每条查询变慢 → 连接被占用更久 → 池里排队 → 并发洪峰连接数飙升。只调连接参数不治慢查询，等于把水闸开大而不管洪水；`pg_stat_statements` 的耗时排行是它的上游治理入口；
- **与发布窗口联动**：发布期实例重启、流量回放，连接建立速度远超平时；滚动发布时新旧实例并存，连接需求瞬时翻倍，窗口内临时上调池/连接上限（或错峰发布）是常见预案；
- **与备份恢复联动**：`pg_dump`、逻辑复制 worker、物理备份工具都占连接槽，且备份高峰与业务高峰重叠时容易顶满；给备份专用角色预留额度（PG 16+ 用 `reserved_connections`，老版本用独立账号限额管理）；
- **与监控联动**：监控采集账号每 30~60 秒连一次库，采集器自身也要走池化；监控账号被业务挤掉线（采集断点）是最隐蔽的次生故障——监控账号必须享受最高优先级的保留额度。

一句话收束：**连接是数据库最基础的资源额度，所有后台活动（备份、复制、监控、发布）都在分这块蛋糕，治理必须全局算账，而不是只盯应用连接池。**

## 九、小结

PostgreSQL 连接问题的标准处理链路：诊断用 `SELECT count(1) FROM pg_stat_activity` 看总量、按 `usename`/`state` 分组看分布、`SHOW max_connections` 与 `SHOW superuser_reserved_connections` 看上限；修改用 `ALTER SYSTEM SET max_connections = N` 且**必须重启生效**；应急用超级用户走保留槽登录后 `pg_terminate_backend()` 清理。长期治理靠应用连接池收敛与 PgBouncer 中间件，并监控连接使用率——`max_connections` 是资源保护闸门，不是越大越好的性能旋钮。

## 相关笔记

- [locale-lc_ctype](locale-lc-ctype.md)
- [timescaledb时区压缩](timescaledb-timezone-compression.md)
- [修改字段长度](alter-column-length.md)
- [外表修改](alter-foreign-table.md)
- [常用命令](common-commands.md)
