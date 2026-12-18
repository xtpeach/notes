---
title: 修改字段长度
notebook: 专业技能
section: Postgres
source: OneNote 本地全文索引导出
---

# 修改字段长度

> **一句话**：加长是元数据操作、秒级完成；收窄和跨类型是全表重写、高危需流程——动手前先把这条 ALTER 归类到「快车道」还是「慢车道」。

修改字段长度

## 一、背景

业务迭代中经常遇到「字段当初建短了」的问题：例如方案表 `f_r_scheme` 的 `scheme_version` 当初定义为 `varchar(100)`，新需求的版本编码规则变长后直接写入报错 `value too long for type character varying(100)`；又或者接口对接方要求的报文字段要扩到 3000 字符。这类需求每天都会出现，处理方式是 PostgreSQL 的 `ALTER TABLE ... ALTER COLUMN ... TYPE` 语法。

但「改字段长度」在不同情况下代价天差地别：有的是秒级元数据操作、随时可做；有的要锁表并重写全表数据、大表上必须按变更流程走。理解背后的机制，才能判断手上这条 ALTER 是「随手改」还是「要走工单评审」。

## 二、核心概念

### 2.1 变长类型与存储

PostgreSQL 中 `varchar(n)`、`character varying(n)`（两者完全同义）是变长字符串类型，`n` 是**长度上限**而非固定占用：实际存储只按内容长度占空间，外加 1~4 字节的长度头。`text` 类型与 varchar 无性能差异，只是没有长度约束。这个前提决定了改长度的成本模型。

### 2.2 加大长度：低成本元数据操作

从 PostgreSQL 9.2 起（以具体版本为准），以下变更被优化为**纯元数据操作**（metadata-only change）：

- `varchar(n)` 改为更大的 `varchar(m)`（n < m）；
- `varchar(n)` 与 `text` 之间互相转换；
- 反方向（收窄）则不在优化范围内。

原理：加长限制不改变已有数据的合法性（原来合法的数据必然仍然合法），所以只需修改系统目录 `pg_attribute` 中该列的类型定义（atttypmod，长度修饰符），并对表做一次快速校验，不需要触碰任何数据页，也不需要重写索引。耗时与表大小无关，亿级表上同样秒级完成。

### 2.3 执行前后的结构对比

```text
【执行前】f_r_scheme.scheme_version

  系统目录 pg_attribute
    attname    = scheme_version
    atttypid   = 1043   (varchar)
    atttypmod  = 104    ← 100 + 4(VARHDRSZ)，长度上限存在这里
    attnotnull = false

  物理数据页（完全不动）
    +--------------------------------------------------+
    | Tuple: [scheme_version = 'V1.0.0'] [其他列...]     |
    | Tuple: [scheme_version = 'V2.1']   [其他列...]     |
    | Tuple: [scheme_version = 'V3']     [其他列...]     |
    +--------------------------------------------------+
    实际最长值 8 字节，但上限是 100 字节

【执行后】ALTER ... TYPE varchar(500);

  系统目录 pg_attribute
    atttypmod  = 504    ← 500 + 4，只有这一个数字变了
    其余字段、pg_class.relnatts 均不变

  物理数据页
    +--------------------------------------------------+
    | Tuple: [scheme_version = 'V1.0.0'] [其他列...]     |  ← 一模一样
    | Tuple: [scheme_version = 'V2.1']   [其他列...]     |
    +--------------------------------------------------+

  索引（普通 btree on scheme_version）
    索引条目不变，不需要重建

  耗时：与表大小无关（亿级表也是秒级）
```

图解说明：

- 加长只改 `atttypmod` 这一个整数，数据页、索引页一个字节都不动，所以耗时与表大小无关。
- 「上限」和「实际占用」是两回事：列实际只存了 8 个字节，但上限是 100——上限写在系统目录里，不写在数据里。
- 这也解释了为什么 `varchar(n)` 加到 `varchar(m)` 不会改变已有数据的任何合法性，不需要逐行校验。

### 2.4 缩小长度与跨类型修改：重写全表

以下变更会触发**全表重写**（table rewrite）：

- `varchar(n)` 收窄到更小的 `varchar(m)`（要校验每一行是否超长）；
- `varchar` 改 `integer` 等跨类型变更（需要 `USING` 表达式做值转换）；
- 改变排序规则（COLLATE）或部分类型修饰符。

全表重写意味着：持有 `ACCESS EXCLUSIVE` 锁直到完成、复制整张表的数据和索引、占用一倍的临时磁盘空间、期间该表完全不可读写。大表上这是高危变更。

### 2.5 快车道 / 慢车道决策树

```mermaid
flowchart TD
    A[要改列长度] --> B{新类型与旧类型的关系}
    B -->|varchar(n) → varchar(m) 且 n < m| C[快车道<br/>纯元数据操作]
    B -->|varchar ↔ text 互转| C
    B -->|varchar(n) → varchar(m) 且 n > m| D[慢车道<br/>全表重写]
    B -->|varchar → integer 等跨类型| D
    B -->|改变 COLLATE 排序规则| D
    C --> E[秒级完成<br/>亿级表也一样]
    D --> F{表有多大?}
    F -->|小表| F1[可直接 ALTER<br/>仍需 lock_timeout]
    F -->|大表| F2[走影子列分批迁移<br/>见 3.5 节]
    E --> G["执行前: 清长事务 + SET lock_timeout"]
    F1 --> G
    F2 --> G
    G --> H["执行后: 验证 atttypmod + 应用层同步"]
```

图解说明：

- 判定的核心问题是「新类型是否与旧类型在存储上兼容」：兼容就只改元数据，不兼容就必须把每一行重新编码写回。
- 收窄之所以重写，是因为 PostgreSQL 必须逐行确认「没有超长」，而这个校验无法用元数据表达。
- 表越大越要走影子列流程；小表直接 ALTER 也要带 `lock_timeout` 防止锁队列堆积。

### 2.6 锁级别与阻塞

`ALTER TABLE ... ALTER COLUMN TYPE` 默认申请 `ACCESS EXCLUSIVE` 锁——PostgreSQL 里最重的表级锁，与一切锁冲突。即使是不重写数据的「加大长度」，也要短暂持有它修改系统目录。两个关键推论：

1. 执行瞬间如果表上有长查询/长事务/未提交事务，ALTER 会等待，**并且排在它后面的所有该表读写请求都会跟着排队**（锁队列机制），业务瞬间大面积阻塞；
2. 因此变更前先清场（查 `pg_stat_activity` 确认无长事务），必要时给 ALTER 设置 `lock_timeout`，拿不到锁就快速失败重试，而不是无限排队。

### 2.7 锁与重写的风险形态

```text
【场景一：无长事务（顺利执行）】

  T1  业务查询   ──SELECT──▶  完成
  T2  ALTER      ──ACCESS EXCLUSIVE──▶  秒级完成（加长）
  T3  业务查询   ──SELECT──▶  完成
       └─ 短暂阻塞，业务基本无感

【场景二：有长事务未提交（锁队列雪崩）】

  T1  长事务 BEGIN ... SELECT ... （忘了 COMMIT，一直挂着）
  T2  ALTER 申请 ACCESS EXCLUSIVE → 排队等待 T1
  T3  SELECT      → 排队等待 T2   ← 本来没冲突，却被 T2 挡住
  T4  SELECT      → 排队等待 T2
  T5  INSERT      → 排队等待 T2
       （锁队列是 FIFO 的，一个 ALTER 能把整张表的流量堵死）

  T2 没有 lock_timeout → 无限等；业务全面不可用
  T2 有 lock_timeout='3s' → 3 秒后报错退出，队列释放，业务恢复
```

图解说明：

- 危险的不是 ALTER 本身有多重，而是**它排在锁队列的头部**：后面的请求本来与它不冲突，也被连带堵住。
- `lock_timeout` 是唯一能防止雪崩的开关——宁可 ALTER 失败重试，也不要让它一直占着队头。
- 图二里真正该修的是 T1（那个忘了提交的事务），清场动作的价值就在这里。

## 三、用法与示例

### 3.1 基本语法

```sql
ALTER TABLE 表名 ALTER COLUMN 列名 TYPE character varying(新长度);
-- varchar 是 character varying 的同义词，两种写法等价
ALTER TABLE 表名 ALTER COLUMN 列名 TYPE varchar(新长度);
```

### 3.2 本笔记保留的两个实际示例

```sql
-- 示例一：通用写法，把某表某列长度改到 3000
ALTER TABLE your_table_name ALTER COLUMN your_column_name TYPE character varying(3000);

-- 示例二：把方案表的版本字段从原长度改到 500
ALTER TABLE f_r_scheme ALTER COLUMN scheme_version TYPE varchar(500);
```

成功后 psql 返回 `ALTER TABLE`。原有数据不变，超长的非法数据会在执行时被报错拒绝（收窄场景）；列上的索引、默认值、非空约束自动保留。

### 3.3 动手前的检查清单

```sql
-- 1) 看当前列的定义（类型与最大长度）
SELECT column_name, data_type, character_maximum_length
FROM information_schema.columns
WHERE table_name = 'f_r_scheme' AND column_name = 'scheme_version';

-- 2) 看表上现存的锁与长事务，确认清场
SELECT pid, usename, state, xact_start, query
FROM pg_stat_activity
WHERE datname = current_database() AND state <> 'idle';

-- 3) 看是否有视图/外键等依赖该列（被视图依赖时 ALTER 会直接报错）
SELECT DISTINCT dependent_ns.nspname AS view_schema, dependent_view.relname AS view_name
FROM pg_depend d
JOIN pg_rewrite r ON r.oid = d.objid
JOIN pg_class dependent_view ON dependent_view.oid = r.ev_class
JOIN pg_namespace dependent_ns ON dependent_ns.oid = dependent_view.relnamespace
WHERE d.refobjid = 'f_r_scheme'::regclass;
```

### 3.4 给 ALTER 设置安全阀

```sql
-- 等锁最多 3 秒，拿不到立即报错，避免锁队列雪崩（需在会话内执行）
SET lock_timeout = '3s';
ALTER TABLE f_r_scheme ALTER COLUMN scheme_version TYPE varchar(500);
```

配合发布脚本时可以包一层重试逻辑；生产变更窗口建议把 `lock_timeout` 写进变更脚本而不是全局配置。

### 3.5 缩小长度（重写表）的推荐替代流程

确实需要**收窄**时，避免直接 ALTER 重写大表，改用「影子列」迁移：

```sql
-- 1) 加新列
ALTER TABLE big_table ADD COLUMN col_new varchar(200);
-- 2) 分批回填（按主键区间分批，每批一个短事务）
UPDATE big_table SET col_new = left(col_old, 200) WHERE id BETWEEN 1 AND 50000;
-- 3) 新列建索引、加约束
-- 4) 短事务内换名（锁窗口毫秒级）
BEGIN;
SET lock_timeout = '2s';
ALTER TABLE big_table RENAME COLUMN col_old TO col_old_backup;
ALTER TABLE big_table RENAME COLUMN col_new TO col_old;
COMMIT;
-- 5) 观察数日后删除备份列
ALTER TABLE big_table DROP COLUMN col_old_backup;
```

代码切换期间新旧列并存，写入侧双写或由 ORM 映射统一，最终删除旧列即完成迁移。

### 3.6 影子列迁移流程

```mermaid
flowchart TD
    A[确定新长度与截断规则<br/>先用 count 统计超长行] --> B[ADD COLUMN col_new varchar 新长度<br/>元数据操作，快]
    B --> C[分批回填<br/>按主键区间，每批一个短事务]
    C --> D{每批耗时可接受?}
    D -->|否| D1[调小批大小 / 错峰执行]
    D -->|是| E[新列建索引 + 加约束<br/>CREATE INDEX CONCURRENTLY]
    D1 --> C
    E --> F["短事务内换名<br/>BEGIN → RENAME COLUMN x TO x_backup →<br/>RENAME COLUMN x_new TO x → COMMIT"]
    F --> G[应用侧切换<br/>ORM 映射指向新列，写入双写]
    G --> H[观察数日后<br/>DROP COLUMN col_backup]
    H --> I[完成迁移]
```

图解说明：

- 影子列方案的本质是**把一次长锁换成一串短事务**：每批回填只持有短暂的行锁，业务几乎无感。
- 真正的切换点只有一个——那个毫秒级的 `RENAME` 事务，它才是「切一刀」的时刻。
- 旧列要留几天再删：回滚窗口依赖它，出问题时改回去比重新回填快得多。

## 四、常见问题与注意事项

1. **报错 `cannot alter type of a column used by a view or rule`**：该列被视图依赖，需先删除视图、改完后重建；视图多时应评估依赖链，必要时用 3.5 节的影子列方案绕开。
2. **改了却没生效/报语法错**：`ALTER COLUMN TYPE` 必须写 `TYPE` 关键字；`MODIFY COLUMN` 是 MySQL 的语法，PostgreSQL 不支持，混用数据库时容易写串。
3. **收窄报 `value too long ...`**：表中已有超长数据，先用 `SELECT count(*) FROM 表 WHERE length(列) > 新长度` 统计，再决定截断（`USING left(列, n)`）或先清洗数据。
4. **跨类型修改必须写 USING**：例如 `ALTER TABLE t ALTER COLUMN c TYPE int USING c::int;`；转换失败（含非数字内容）会整体回滚。
5. **锁队列雪崩**：ALTER 前有长事务未提交时，ALTER 排队、后续业务全排队。所有 ALTER 都要带 `lock_timeout` + 清场确认，选业务低峰执行。
6. **应用层同步**：数据库改完后同步更新 ORM 映射、DTO 校验注解（如 `@Size(max=...)`）、前端表单 maxlength，否则应用层仍按旧长度拦截或校验放行后数据库报错。
7. **主从与发布订阅**：直接 DDL 不会通过逻辑复制同步到订阅端，主从都要执行；物理流复制则随 WAL 自动一致。
8. **带 COLLATE 的列**：本仓库外表笔记中的列定义带 `COLLATE "pg_catalog"."default"`，普通改长度无需显式写排序规则；若同时要改排序规则，在 TYPE 后追加 `COLLATE "xxx"`。

### 4.1 影响范围一览

```mermaid
flowchart TD
    A[ALTER COLUMN ... TYPE varchar N] --> B{数据库内部}
    B --> C[pg_attribute.atttypmod<br/>类型修饰符]
    B --> D[堆表数据页<br/>加长不重写/收窄重写]
    B --> E[索引<br/>普通 btree 保留<br/>表达式索引需核对]
    B --> F[约束与默认值<br/>长度限制需同步调整]
    B --> G[TOAST 阈值<br/>超大值走 TOAST 存储]
    A --> H{数据库外部}
    H --> I[视图与规则<br/>依赖列会被挡住<br/>cannot alter type ... used by a view]
    H --> J["ORM 实体与 DTO 校验<br/>@Size(max=) 注解"]
    H --> K[前端表单 maxlength]
    H --> L[ETL / 报表 / 导出的字段宽度假设]
    H --> M[主从与订阅端<br/>逻辑复制不自动同步 DDL]
    H --> N[主表与历史表<br/>双表结构必须同步改]
    C --> O["验证: SHOW / atttypmod / max(length)"]
    D --> O
    E --> O
    F --> O
    G --> O
    I --> O
    J --> O
    K --> O
    L --> O
    M --> O
    N --> O
```

图解说明：

- 内圈（数据库内部）改一条 SQL 就能搞定，外圈（数据库外部）才是漏改重灾区——尤其 ORM 校验和主从/历史表同步。
- `cannot alter type of a column used by a view or rule` 这条报错出现在内圈与外圈的交界处：视图依赖的是列的类型定义。
- 逻辑复制不同步 DDL，所以主从都要各执行一次；物理流复制则随 WAL 自动一致。

## 五、延伸：系统目录、USING 与变更脚本模板

### 5.1 长度存在哪里：atttypmod

varchar 的长度上限并不存在数据页里，而是记录在系统目录 `pg_attribute` 的 `atttypmod`（类型修饰符）字段上。varchar 的规则是 `atttypmod = 声明长度 + 4`（4 是长度头的 VARHDRSZ），无上限的 varchar 与 text 的 `atttypmod = -1`：

```sql
SELECT attname, atttypmod
FROM pg_attribute
WHERE attrelid = 'f_r_scheme'::regclass AND attname = 'scheme_version' AND NOT attisdropped;
-- 返回 504 说明当前是 varchar(500)
```

「加大长度只改元数据」的本质就是把这一个整数值改大并做一致性校验，因此与表数据量无关。理解这一点也解释了为什么跨类型修改必须重写表：类型本身变了，行存储格式随之变化。

### 5.2 varchar 与 text 互转：去掉长度上限的正确姿势

不想要长度限制了（改成无上限），推荐直接转 `text`，同样是元数据操作、秒级完成：

```sql
-- 去掉长度上限（快）
ALTER TABLE f_r_scheme ALTER COLUMN scheme_version TYPE text;
-- 反方向 text → varchar(n) 是收窄，会重写全表，按第 3.5 节流程处理
```

很多团队规范干脆用 `text` + `CHECK (length(col) <= n)` 表达长度约束：收紧时只需删旧 CHECK 建新 CHECK（校验快于重写），放大时无成本。

### 5.3 USING 子句的更多用法

跨类型变更必须提供 `USING` 转换表达式，收窄时的截断也可以借它完成：

```sql
-- 字符串转数值：先清洗脏数据再转换，避免中途报错回滚
ALTER TABLE t_order ALTER COLUMN amount TYPE numeric(12,2)
    USING nullif(trim(amount), '')::numeric;

-- 收窄时按新长度截断（明确接受丢数据时才用）
ALTER TABLE t_order ALTER COLUMN remark TYPE varchar(200) USING left(remark, 200);
```

### 5.4 标准变更脚本模板

把「备份 → 限锁 → 变更 → 验证」固化成模板，降低每次变更的心智负担：

```sql
-- 0) 备份目标表（psql 内执行，导到本机 CSV）
\copy f_r_scheme TO 'f_r_scheme_bak.csv' WITH CSV HEADER

-- 1) 限制锁等待，防止锁队列雪崩
SET lock_timeout = '3s';

-- 2) 执行变更
ALTER TABLE f_r_scheme ALTER COLUMN scheme_version TYPE varchar(500);

-- 3) 验证
SELECT max(length(scheme_version)) AS max_len FROM f_r_scheme;   -- 实际最长值
SELECT atttypmod FROM pg_attribute
WHERE attrelid = 'f_r_scheme'::regclass AND attname = 'scheme_version';  -- 应为 504
```

回滚预案：加长属于无害变更，无需回滚；收窄与跨类型变更在执行前必须留有备份（模板第 0 步），失败或发现误判时从备份恢复。

### 5.5 大表分批回填的自动化

第 3.5 节的影子列流程里，「分批回填」可以用 DO 块按主键区间自动循环，每批一个短事务：

```sql
DO $$
DECLARE
  v_batch int := 50000;
  v_max   bigint;
  v_id    bigint := 0;
BEGIN
  SELECT max(id) INTO v_max FROM big_table;
  WHILE v_id < v_max LOOP
    UPDATE big_table
    SET col_new = col_old
    WHERE id > v_id AND id <= v_id + v_batch;
    COMMIT;                 -- 需在支持事务控制的存储过程中执行（以版本为准）
    v_id := v_id + v_batch;
  END LOOP;
END $$;
```

要点是每批提交、控制批大小、留断点日志，中断后可从断点续跑；回填期间对源列建临时索引（或直接按主键走）避免每批全表扫描。

## 六、实战案例与设计建议

### 6.1 一个完整的线上事故复盘

某系统接口突然批量报错，日志显示 `value too long for type character varying(100)`，出错列为订单表的 `sku_code`。复盘过程值得记录：

1. **定位**：`information_schema.columns` 确认该列为 `varchar(100)`，而上游 SKU 编码规则升级后达到 120 位；
2. **决策**：这是「加长」场景，属元数据操作，可立即执行 `ALTER TABLE t_order ALTER COLUMN sku_code TYPE varchar(150);`；
3. **执行时踩的坑**：变更脚本未设 `lock_timeout`，恰逢一个未提交的大事务占着表，ALTER 排队期间所有该表的读写全部阻塞约 40 秒——变更本身没问题，流程保障缺失；
4. **改进**：此后所有 DDL 模板统一带上 `SET lock_timeout`，并规定 DDL 前必须查 `pg_stat_activity` 确认无长事务。

这个案例的两个教训：加长虽然快，但「快」不等于「随便」；事故的根因往往不是 SQL 写错，而是变更流程缺防护。

### 6.2 上游系统变更的联动检查

字段长度的需求常来自上游（对接方、编码规则、第三方接口），改库之前应把下游也过一遍：

- **应用校验**：DTO/实体上的长度注解、前端表单 `maxlength` 是否同步放宽；
- **日志与监控**：字段加长后日志行变宽，若有按行宽假设的解析（老式 ETL、Excel 导出）需确认；
- **下游同步**：数据仓库抽数、主从同步表、缓存反序列化是否按长度截断；
- **历史表**：本仓库「常用命令」篇提到的主表/历史表双表结构，字段变更必须两边同时做，否则归档写入中途报错造成数据断层。

### 6.3 建表时的长度规划建议

减少未来变更频率的建表习惯：

- **开放型字段（备注、地址、描述）用 `text`**，长度约束交给应用层校验，数据库不设上限；
- **有明确编码规则的字段（编码、单号）**：按规则上限再留 30%~50% 余量，并写注释说明依据，后人改起来有据可查；
- **不要用「放大一倍」拍脑袋**：`varchar(20)` 放大到 `varchar(2000)` 这类无依据的膨胀会误导下游对数据形态的判断；长度即约定，约定要可解释；
- **版本编码类字段**：预留分段（如每段 8 字符 × 4 段），并在文档里写清分段规则，编码规则变化时按段扩充而不是整列重审。

## 七、常见报错速查

```text
value too long for type character varying(100)
    → 写入超过长度上限。临时止血：应用截断；根治：按本文加长（元数据操作）或收窄流程

cannot alter type of a column used by a view or rule
    → 列被视图/规则依赖。处理：DROP VIEW 后改、改完重建；或走影子列方案绕开

cannot alter table "..." because it has pending trigger events
    → 表上有未消化完的触发器事件/长事务占用。等待或清场后重试

column "..." of relation "..." already exists
    → 加列重复。用 ADD COLUMN IF NOT EXISTS 或先 \d 确认

tuple value too long / index row size ... exceeds maximum
    → 单行/索引条目超物理限制（如 btree 条目上限约 1/3 页）。大字段改用 TOAST 友好类型
      （text/varchar 自动 TOAST）或拆表，而不是继续加长

lock timeout 报错（canceling statement due to lock timeout）
    → lock_timeout 触发，是防护生效。查长事务清场后重跑
```

最后再强调一次判定口诀：**varchar 加长、varchar↔text 互转走「快车道」；收窄、跨类型、改排序规则走「重写车道」**。把每一条 ALTER 先归类再执行，是字段变更不翻车的全部秘密。

## 八、与其他改表需求的联动

字段长度变更很少孤立发生，落地时把它放进「表结构变更家族」里统一考虑，一次窗口做完同一张表的所有变更：

- **与加字段联动**：加长旧列 + 新增列可以在同一条 `ALTER TABLE` 里用逗号并列（`ALTER TABLE t ALTER COLUMN a TYPE varchar(500), ADD COLUMN b varchar(32);`），共享一次锁获取，减少排队次数；
- **与改列名/删列联动**：改名列（`RENAME COLUMN`）是元数据操作、很快，可与加长合并执行；删列注意下游依赖，先备份再删（或先 `SET UNUSED` 思路的软删——PG 无此语法，用注释标记 + 停止写入 + 延期物理删）；
- **与索引变更联动**：加大长度后原表达式索引（如 `upper(col)`、`left(col, 10)`）的定义如需调整，用 `CREATE INDEX CONCURRENTLY` 新建、再删旧索引，避免重建期间的写阻塞；
- **与数据订正联动**：长度变更完成后，顺手用一条 UPDATE 修正历史脏数据（如去掉前后空格 `trim(col)`），把「结构」与「数据」两个技术债一次清掉。

把这些放在同一个变更工单里执行，好处是只走一次审批与窗口、只清一次场，坏处是单点失败影响面大——按「同类表、同风险级别」分组拆分执行，是折中的成熟做法。

## 九、小结

PostgreSQL 修改字段长度的标准语句是 `ALTER TABLE ... ALTER COLUMN ... TYPE varchar(n)`，判定成本的口诀是「**加长是元数据操作，秒级完成；收窄和跨类型是全表重写，高危需流程**」。执行前检查列定义、依赖视图与长事务，执行时设置 `lock_timeout` 防锁队列雪崩，执行后同步 ORM 与校验逻辑；确需收窄大表时用影子列分批迁移代替直接 ALTER。把这几点形成习惯，字段长度变更就从「怕出事」变成「常规操作」。

## 相关笔记

- [locale-lc_ctype](locale-lc-ctype.md)
- [timescaledb时区压缩](timescaledb-timezone-compression.md)
- [修改最大连接数](alter-max-connections.md)
- [外表修改](alter-foreign-table.md)
- [常用命令](common-commands.md)
