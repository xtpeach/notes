---
title: 外表修改
notebook: 专业技能
section: Postgres
source: OneNote 本地全文索引导出
---

# 外表修改

> **一句话**：外表修改的套路是「整组重建」——`DROP SERVER ... CASCADE` 把 SERVER / USER MAPPING / FOREIGN TABLE 连同下游视图一起清掉，再按 Wrapper → Server → Mapping → Foreign Table 的顺序建回来。

外表修改

## 一、背景

PostgreSQL 通过外部数据包装器（FDW，Foreign Data Wrapper）机制访问外部数据源——另一台 PostgreSQL、MySQL、Oracle、甚至 CSV 文件都可以被映射成本地可查询的表。其中 `postgres_fdw` 是官方自带的 PostgreSQL 到 PostgreSQL 的包装器，是跨库数据集成最常用的手段：监控平台要跨库读网关库的指标配置、告警库的告警明细，就通过 FDW 把远端表「挂」到本地。

「外表修改」指的是：当远端库迁移（换库名、换端口、换账号）或本地外部表定义与远端真实表结构不一致时，需要**重建 SERVER / USER MAPPING / FOREIGN TABLE 这组对象**。由于三层对象间存在依赖关系，标准做法是「`DROP SERVER ... CASCADE` 整组删除，再按 SERVER → USER MAPPING → FOREIGN TABLE 的顺序重建」。本笔记记录了两个生产环境的完整重建脚本（gateway 网关库与 warning 告警库），并补充原理与注意事项。

## 二、核心概念

### 2.1 FDW 四层对象

- **FOREIGN DATA WRAPPER（外部数据包装器）**：定义「如何与某种外部数据源通信」的库。`postgres_fdw` 扩展安装后自带同名 wrapper；每种数据源各有自己的 wrapper（mysql_fdw、oracle_fdw、file_fdw 等）。
- **SERVER（外部服务器）**：一个远端数据源实例的本地登记，`OPTIONS` 里写连接信息：`dbname`（库名）、`host`（主机）、`port`（端口）。
- **USER MAPPING（用户映射）**：把「本地角色 → 远端账号」绑定，`OPTIONS` 里写远端的 `"user"` 与 `password`。`user` 是 SQL 关键字，必须加双引号作为选项名。本地哪个角色发起查询，就按哪个角色的 user mapping 取远端凭据。
- **FOREIGN TABLE（外部表）**：本地声明的远端表结构映射，`SERVER` 指向上面的 SERVER，`OPTIONS` 里用 `schema_name`、`table_name` 指定远端真实的 schema 与表名。列名、类型、顺序要尽量与远端一致。

### 2.2 FDW 架构

```mermaid
flowchart TD
    subgraph L["本地库（Local）"]
        APP["应用 / 报表 SQL<br/>SELECT * FROM mon_index"]
        FT["FOREIGN TABLE<br/>public.mon_index<br/>列定义 + OPTIONS"]
        UM["USER MAPPING<br/>FOR postgres SERVER gateway<br/>远端 user 与 password 选项"]
        SRV["SERVER gateway<br/>dbname / host / port"]
        WRP["FOREIGN DATA WRAPPER<br/>postgres_fdw"]
        VIEW["下游视图 / 物化视图"]
    end
    subgraph R["远端库（Remote）"]
        RT["真实表<br/>public.mon_index"]
        RAC["远端账号与权限<br/>pg_hba.conf / GRANT"]
    end
    APP --> FT
    FT --> UM
    FT --> SRV
    UM --> SRV
    SRV --> WRP
    WRP -->|建立连接<br/>用 user mapping 的凭据| RT
    RT --> RAC
    VIEW -.依赖.-> FT
```

图解说明：

- 四个对象是**逐层引用**而不是平铺关系：外表的列定义由本地声明，真正的数据形状由远端决定，两边不一致时以报错或隐式转换的形式暴露。
- SERVER 里放的是「连哪台机器、哪个库」，USER MAPPING 里放的是「用哪个身份连」——两者必须成对出现，缺一不可。
- 下游视图是最容易被忽略的一层：它依赖外部表，外部表一删它就没了。

### 2.3 依赖关系与 CASCADE

依赖方向：USER MAPPING 依赖 SERVER；FOREIGN TABLE 依赖 SERVER。因此单独 `DROP SERVER` 会报依赖错误，必须 `DROP SERVER ... CASCADE` 连同其下所有 user mapping 和 foreign table 一起删除，再整组重建。如果本地还有基于这些外部表创建的普通视图，CASCADE 同样会把视图删掉——动手前必须用 `pg_depend` 或 `\d+` 梳理依赖面。

```text
依赖树（CASCADE 会沿箭头向下删）

        postgres_fdw (FDW)
              │
        ┌─────┴─────┐
        │           │
   SERVER gateway  SERVER warning
        │           │
   ┌────┴────┐ ┌───┴────┐
   │         │ │        │
 USER     FOREIGN  FOREIGN      USER
 MAPPING  TABLE     TABLE       MAPPING
          mon_index mon_system…  (ithmp)
            │         │
            └────┬────┘
                 │  被依赖
        ┌────────┴─────────┐
        │                  │
   本地普通视图        物化视图 / 上层应用 SQL
   （CASCADE 会一起删）
```

图解说明：

- 依赖是**单向树形**，没有环，所以「重建顺序」永远是父先子后：SERVER → USER MAPPING → FOREIGN TABLE。
- `DROP SERVER ... CASCADE` 的杀伤范围等于这棵树的整个子树，最深处的普通视图往往被作者忘记。
- 反向重建时顺序反过来建即可，唯一要求是每层的父对象已经存在且名字一致。

### 2.4 外部表与本地表的数据流

```mermaid
sequenceDiagram
    participant A as 应用 SQL
    participant P as 本地 PostgreSQL
    participant F as postgres_fdw
    participant R as 远端 PostgreSQL

    A->>P: SELECT * FROM mon_index WHERE index_type = 1
    P->>P: 查 pg_foreign_table 取 server/options
    P->>P: 查 pg_user_mappings 取本地角色的远端凭据
    P->>F: 生成远端 SQL（条件下推）
    F->>R: 以映射账号建立连接并执行
    alt 下推成功
        R-->>F: 仅返回过滤后的结果集
        F-->>P: 少量行
        P-->>A: 结果集（与本地表用法一致）
    else 下推失败（类型不兼容/函数不稳定等）
        R-->>F: 返回整表数据
        F-->>P: 全量行（网络与内存双重压力）
        P->>P: 本地再过滤
        P-->>A: 结果集
    end
```

图解说明：

- 对应用来说，外部表和本地表**查询语法完全一样**，区别全部藏在服务端。
- 下推成功与失败的性能差距可能是数量级的：一个是「远端过滤完只回几行」，一个是「整表拉回本地再过滤」。
- 判断下推是否生效，最直接的办法是 `EXPLAIN`：看到 `Foreign Scan` 上挂着远端的过滤条件就说明成功了。

### 2.5 权限模型

- SERVER 有属主（owner）；默认只有属主和超级用户能通过它建外部表、使用它。`ALTER SERVER ... OWNER TO <角色>` 调整属主，或用 `GRANT USAGE ON FOREIGN SERVER ... TO <角色>` 授权。
- 查询外部表需要外部表上的 SELECT 权限（与普通表一致，`GRANT SELECT ON 外部表 TO ...`）。
- 真正连远端时用 user mapping 里配置的远端账号，远端 `pg_hba.conf` 要放行本地主机的访问。

### 2.6 下推与性能

postgres_fdw 会尽可能把查询「下推」到远端执行：WHERE 条件、JOIN、聚合在满足条件时（同版本或类型兼容、无不稳定函数等）会整条推过去，只回传结果。不满足下推条件时，远端表整表数据被拉到本地再过滤——跨库大表 JOIN 慢的根因多半在此。`fetch_size` 选项可控制每次取回的行数（新版本支持，以版本文档为准），调大可减少往返。

## 三、用法：完整重建示例

### 3.0 重建流程总览

```mermaid
flowchart TD
    A[确认改造原因<br/>远端迁移 / 结构不一致 / 凭据轮换] --> B["存档现状<br/>\des+ \det+ \deu+"]
    B --> C[评估 CASCADE 影响面<br/>pg_depend 查下游视图]
    C --> D{存在下游视图?}
    D -->|是| E[记录视图定义<br/>重建后按脚本恢复]
    D -->|否| F
    E --> F[DROP SERVER xxx CASCADE]
    F --> G[CREATE EXTENSION IF NOT EXISTS postgres_fdw]
    G --> H[CREATE SERVER<br/>dbname / host / port]
    H --> I[ALTER SERVER ... OWNER TO]
    I --> J[CREATE USER MAPPING<br/>远端 user 与 password 选项]
    J --> K[CREATE FOREIGN TABLE<br/>列定义 + schema_name/table_name]
    K --> L{手写列定义麻烦?}
    L -->|是| K2[IMPORT FOREIGN SCHEMA ... LIMIT TO]
    L -->|否| M
    K2 --> M["验证: SELECT count(*) / EXPLAIN"]
    M --> N[恢复下游视图与授权]
    N --> O[通知使用方回归]
```

图解说明：

- 流程分成「存档 → 评估 → 删 → 建 → 验 → 恢复」六段，其中**存档和评估**这两段最容易被跳过，也最容易出事。
- 重建顺序是硬约束：父对象不存在，子对象建不出来，所以 SERVER 必须先于 USER MAPPING 和 FOREIGN TABLE。
- 删之前一定要把下游视图的定义抄下来——CASCADE 不会提醒你它删了什么。

### 3.1 示例一：重建 gateway 外部服务器与外表

```sql
-- 0) 确认扩展已安装（每个库只需一次）
CREATE EXTENSION IF NOT EXISTS postgres_fdw;

-- 1) 级联删除旧 SERVER（连同其 user mapping 与外部表一起删除）
DROP SERVER gateway CASCADE;

-- 2) 重建 SERVER：postgres_fdw 包装器，连接本机 5432 的 data-gateway 库
CREATE SERVER gateway FOREIGN DATA WRAPPER postgres_fdw OPTIONS (
    dbname 'data-gateway',
    host '127.0.0.1',
    port '5432'
);

-- 3) 把 SERVER 属主改为本地 postgres 用户
ALTER SERVER gateway OWNER TO postgres;

-- 4) 建立用户映射：本地 postgres 以远端 postgres 账号连接（"user" 必须加引号）
CREATE USER MAPPING FOR postgres SERVER gateway OPTIONS (
    password '********',        -- 原笔记为明文口令，此处脱敏；见第四节安全事项
    "user" 'postgres'
);

-- 5) 重建外部表：列定义与远端 mon_index 表结构保持一致
CREATE FOREIGN TABLE "public"."mon_index" (
    "id" int4 NOT NULL,
    "index_type" int4 NOT NULL,
    "upper_limit" float8,
    "lower_limit" float8,
    "use_flag" bool,
    "create_by" varchar(64) COLLATE "pg_catalog"."default",
    "create_date" timestamp(6),
    "update_by" varchar(64) COLLATE "pg_catalog"."default",
    "update_date" timestamp(6),
    "remark" varchar(255) COLLATE "pg_catalog"."default",
    "index_id" int4,
    "description" varchar(255) COLLATE "pg_catalog"."default",
    "warn_rule" int4,
    "std_value" varchar(255) COLLATE "pg_catalog"."default",
    "value_valid" int4,
    "value_type" int4,
    "severity" int4,
    "unit" varchar(64) COLLATE "pg_catalog"."default",
    "metric_domain" varchar(20) COLLATE "pg_catalog"."default",
    "express" varchar(2000) COLLATE "pg_catalog"."default"
)
SERVER "gateway"
OPTIONS ("schema_name" 'public', "table_name" 'mon_index');
```

### 3.2 示例二：重建 warning 外部服务器与外表

```sql
-- 级联删除旧 SERVER
DROP SERVER warning CASCADE;

-- 重建 SERVER：指向本机 5432 的 warning 库
CREATE SERVER warning FOREIGN DATA WRAPPER postgres_fdw OPTIONS (
    dbname 'warning',
    host '127.0.0.1',
    port '5432'
);

-- SERVER 属主改为本地 ithmp 角色（远端查询将以 ithmp 的 user mapping 走凭据）
ALTER SERVER warning OWNER TO ithmp;

-- 本地 ithmp 用户以远端 ithmp 账号连接
CREATE USER MAPPING FOR ithmp SERVER warning OPTIONS (
    password '********',        -- 原笔记为明文口令，此处脱敏
    "user" 'ithmp'
);

-- 重建系统告警日志外部表（列结构与远端 mon_system_warn_log 一致）
CREATE FOREIGN TABLE public.mon_system_warn_log (
    id integer NOT NULL,
    system_id integer NOT NULL,
    system_name character varying(255) NOT NULL,
    system_level integer NOT NULL,
    system_level_name character varying(10) NOT NULL,
    target_id character varying(64) NOT NULL,
    target_name character varying(64) NOT NULL,
    warn_time timestamp(6) without time zone NOT NULL,
    warn_part character varying(100),
    warn_info text,
    warn_rule_id integer,
    warn_type integer,
    warn_level integer NOT NULL,
    warn_level_name character varying(10) NOT NULL,
    advise character varying(200),
    catalog character varying(255) NOT NULL,
    newest_warn_time timestamp(0) without time zone NOT NULL,
    process_status integer NOT NULL,
    process_status_name character varying(10) NOT NULL,
    process_user character varying(50),
    process_time timestamp(0) without time zone,
    object_type character varying(30),
    object_type_name character varying(30),
    object_sub_type character varying(30),
    object_sub_type_name character varying(30)
)
SERVER warning
OPTIONS (
    schema_name 'public',
    table_name 'mon_system_warn_log'
);
```

### 3.3 验证与日常运维查询

```sql
-- 连通性验证：直接查外部表（报错即连接/映射/结构有问题，看报错定位）
SELECT count(*) FROM mon_index;
SELECT * FROM mon_system_warn_log ORDER BY id DESC LIMIT 10;

-- 查看现有 FDW 对象
SELECT fdwname FROM pg_foreign_data_wrapper;
SELECT srvname, srvoptions FROM pg_foreign_server;          -- SERVER 及其连接选项
SELECT * FROM pg_user_mappings;                             -- 用户映射（口令对无权限者隐藏）
SELECT ft.ftrelid::regclass, ft.ftoptions FROM pg_foreign_table ft;  -- 外部表及其映射目标

-- 也可以用 EXPLAIN 看下推效果
EXPLAIN SELECT * FROM mon_system_warn_log WHERE system_id = 1;
-- 理想计划：Foreign Scan 上带着远端过滤；整表拉回则说明未下推
```

批量导入远端表定义可省去手写列结构：

```sql
-- 把远端 warning 库 public schema 的全部表（或指定表）一键导入为外部表
IMPORT FOREIGN SCHEMA public LIMIT TO (mon_system_warn_log)
FROM SERVER warning INTO public;
```

外部表支持 `SELECT/INSERT/UPDATE/DELETE`（postgres_fdw 支持写远端），本地视图、JOIN 也可正常引用外部表。

## 四、常见问题与注意事项

1. **先装扩展**：未 `CREATE EXTENSION postgres_fdw` 时建 SERVER 报 `foreign-data wrapper "postgres_fdw" does not exist`。
2. **CASCADE 影响面**：`DROP SERVER ... CASCADE` 会连带删除外部表与下游视图。重建前查清：`SELECT objid::regclass FROM pg_depend WHERE refobjid = 'gateway'::regclass;`（依赖 SERVER 的对象列表，方向以实际系统表语义核对）。
3. **凭据安全（重点）**：user mapping 的 `password` 以明文存在系统目录中，有相应权限的用户可通过 `pg_user_mappings` 看到原文；本笔记原文即包含生产明文口令（本文已脱敏）。安全要求：口令不进代码仓库、不进笔记与日志；用受限账号做映射账号；定期轮换；更高要求的环境评估 `.pgpass`/`password_exec` 类机制（以版本支持为准）。
4. **列定义必须对齐**：外部表与远端表列的类型、顺序、NULL 性不一致时，轻则查询报错，重则类型隐式转换导致精度/截断问题。远端 DDL 变更后，本地要么 `ALTER FOREIGN TABLE ... ALTER COLUMN TYPE ...` 同步，要么整体重建；用 `IMPORT FOREIGN SCHEMA` 生成的定义可直接对照。
5. **host 写 127.0.0.1 的含义**：本笔记两个示例中，本地库与远端库（data-gateway、warning）在同一台机器的不同端口/实例上，所以 host 是本机回环地址。跨机器时改远端 IP，并确认远端 `pg_hba.conf` 放行（host、用户、库、认证方式）与防火墙策略。
6. **连接与性能**：postgres_fdw 每次查询建立/复用到远端的连接，远端最大连接数要为 FDW 侧预留额度；大表跨库 JOIN 观察计划确认是否下推，必要时在远端建视图或用 `fetch_size` 调优。
7. **权限排查**：报 `user mapping not found for ...` 是当前本地角色没有对应映射；报权限拒绝则依次检查 SERVER 的 USAGE 授权、外部表 SELECT 授权、远端账号权限三层。
8. **版本差异**：FDW 各选项（`fetch_size`、并行取数等）与下推能力随 PostgreSQL 大版本增强，落地前以所用版本官方文档为准。

## 五、延伸：系统表速查、排错与替代方案

### 5.1 FDW 相关系统表/视图速查

| 对象 | 查询入口 | 常用用途 |
|------|----------|----------|
| 包装器 | `pg_foreign_data_wrapper` | 确认 postgres_fdw 已安装 |
| SERVER | `pg_foreign_server`（srvname/srvoptions） | 看连接参数（host/port/dbname） |
| 用户映射 | `pg_user_mappings` | 看本地角色与远端账号的映射（口令对无权限者隐藏） |
| 外部表 | `pg_foreign_table`（ftoptions） | 看映射到的远端 schema/table |
| 外部表列 | `information_schema.columns` | 与远端真实表核对列定义 |
| 依赖关系 | `pg_depend` | 删 SERVER 前评估 CASCADE 影响面 |

用 `\dE`（外部表）、`\des+`（SERVER）、`\deu+`（用户映射）等 psql 元命令也能快速浏览这些对象，日常排错优先用元命令。

### 5.2 报错对照表

```text
foreign-data wrapper "postgres_fdw" does not exist
    → 未执行 CREATE EXTENSION postgres_fdw;（在当前库执行）

user mapping not found for "xxx"
    → 当前本地角色没有对应 USER MAPPING；为其补建映射或改用有映射的角色查询

password authentication failed for user "xxx"
    → 映射里的远端口令错，或远端 pg_hba.conf 的认证方式不匹配；重建设映射

could not connect to server ... Connection refused
    → host/port 不通：远端库没起、端口错、防火墙拦截

relation "xxx" does not exist（远端报错透传）
    → OPTIONS 里 schema_name/table_name 拼错，或远端账号没有该 schema 的 search_path 权限

permission denied for foreign table xxx
    → 本地权限问题：给当前角色 GRANT SELECT ON 外部表
```

排错顺序建议：先本地（扩展、映射、授权）→ 再网络（host/port/hba）→ 最后远端对象（schema/table/账号权限）。postgres_fdw 的报错通常带远端原始信息，仔细读即可定位。

```mermaid
flowchart TD
    A[查询外部表报错] --> B{错误类型}
    B -->|wrapper does not exist| B1[CREATE EXTENSION postgres_fdw]
    B -->|user mapping not found| B2[为当前本地角色建 USER MAPPING]
    B -->|permission denied| B3[检查 SERVER USAGE + 外部表 SELECT + 远端账号权限]
    B -->|Connection refused| B4["网络层: host/port/防火墙/远端是否启动"]
    B -->|password authentication failed| B5[映射口令错或远端 pg_hba 认证方式不匹配]
    B -->|relation does not exist| B6[OPTIONS 的 schema_name/table_name 拼错<br/>或远端账号缺 search_path 权限]
    B -->|列类型/数量不匹配| B7[本地列定义与远端不一致<br/>ALTER 同步或整体重建]
    B -->|查询极慢| B8[EXPLAIN 看是否下推<br/>加过滤条件或改远端预聚合]
    B1 --> Z[重测]
    B2 --> Z
    B3 --> Z
    B4 --> Z
    B5 --> Z
    B6 --> Z
    B7 --> Z
    B8 --> Z
    Z --> A
```

图解说明：

- 报错信息本身就分好了层次：本地对象的报错（wrapper、mapping、permission）先查本地，远端透传的报错（relation、认证）再查远端。
- 「查询极慢」不是错误而是 FDW 最典型的痛点，排查方向永远是「有没有下推」和「有没有把小表做本地化」。
- 修复后一定要重测同一条 SQL，很多问题是「建好了但映射里还是旧口令」这种看起来无关的残留。

### 5.3 写远端的注意事项

postgres_fdw 支持对外部表执行 `INSERT/UPDATE/DELETE`，会转发到远端真实表执行：

```sql
-- 语法与普通表一致，事务语义由本地事务协调（两阶段能力有限，以版本为准）
INSERT INTO mon_index (index_type, remark) VALUES (1, '测试');
UPDATE mon_index SET use_flag = false WHERE id = 100;
```

要点：写远端同样要过远端账号的权限（映射账号不能是只读账号）；大批量写走外部表逐行转发性能差，数据迁移类需求改用 `COPY` + 远端直连，或逻辑复制；外部表上不能直接建普通索引/主键约束生效于远端（本地声明的约束不强制远端数据），唯一性必须由远端保证。

### 5.4 与其他跨库方案的取舍

- **postgres_fdw**：适合低频集成查询、配置表共享；SQL 透传、无外部组件，但大表 JOIN 依赖下推能力，网络抖动直接影响查询；
- **逻辑复制 / 订阅**：适合「把远端表同步成本地真表」的场景，查询性能与本地表一致，代价是同步延迟与存储翻倍；
- **ETL 定时抽取**：适合报表类离线分析，完全不侵入在线库；
- **dblink**：老式方案，SQL 内嵌连接串、返回非持久行集，新项目一律优先 postgres_fdw。

选型口诀：**查得少用 FDW、查得多用复制或抽取、要写回远端用 FDW 或直连**。

### 5.5 变更演练清单

按本笔记两个示例做重建时，建议按此清单走（可直接当工单模板）：

1. 记录当前 SERVER/OPTIONS/映射/外部表定义（`\des+`、`\det+` 输出存档）；
2. 确认 CASCADE 影响面（下游视图、基于外部表的物化视图）；
3. 低峰期执行 DROP + 重建脚本；
4. 验证：`SELECT count(*)` 各外部表、抽查 `EXPLAIN` 下推、跑一遍核心业务 SQL；
5. 恢复下游视图/授权，通知使用方回归。

## 六、实战场景与设计取舍

### 6.1 场景一：网关库地址迁移

本笔记 gateway 示例对应的典型需求：`data-gateway` 库从 A 机迁到 B 机。变更步骤与要点：

```text
1) 预演：在测试环境用同一套脚本跑通（只改 host）；
2) 冻结：确认迁移窗口内远端库无写入（或记录切换点，防止丢增量数据）；
3) 执行：DROP SERVER gateway CASCADE → CREATE SERVER（host 改新机 IP）→
   重建 USER MAPPING → 重建/IMPORT 外部表 → 恢复下游视图与授权；
4) 验证：SELECT count(*) 对比迁移前后两侧行数一致；EXPLAIN 确认下推正常；
5) 回退：host 改回旧地址重跑脚本即可，FDW 是无状态映射，回退成本极低。
```

这类迁移 FDW 方案的隐性优势：**本地业务 SQL、视图、报表零改动**，连接信息全部收敛在 SERVER 的 OPTIONS 里。

### 6.2 场景二：监控平台跨库聚合

warning 示例对应的场景：告警明细在独立告警库，监控平台主库需要联合查询「指标配置（本地）+ 告警明细（远端）」。设计要点：

- **高频字段本地化**：只把「最近告警」「告警状态分布」这类小结果集的查询走外部表；全量历史分析走远端或离线抽取；
- **过滤条件下沉**：查询永远带 `system_id`、时间范围等条件，让下推生效，避免整表拉回；
- **容错**：远端库不可用时外部表查询直接报错，主业务查询不要与外部表 JOIN 在同一条 SQL 里（避免告警库故障拖垮主业务），必要时把外部表查询包在独立的重试/降级逻辑中。

### 6.3 外部表的安全面评估

把外部表当普通表授权给业务账号前，过一遍这五问：

1. 映射账号在远端是否最小权限（只读业务给只读账号）？
2. 本地谁能看到映射里的口令（`pg_user_mappings` 的可见性按角色限定）？
3. 外部表授权是否过宽（`GRANT SELECT` 到具体表而不是整个 schema）？
4. 网络链路是否加密（远端 `pg_hba.conf` 是否要求 SSL，hostssl 规则）？
5. 审计：远端日志能否区分「本地用户 A 经 FDW 发来的查询」与映射账号的其他来源？（FDW 侧统一走映射账号，远端审计只见账号不见最终用户，这是天然盲区，敏感场景要在本地侧补审计。）

### 6.4 结构变更的双侧同步约定

远端表结构变更（加列、改类型）时，外部表不会自动跟随。约定一个同步流程：

```text
远端 DDL 上线 → 运维同步通知 → 本地按需 ALTER FOREIGN TABLE（加列）或重建（改类型）
→ 下游视图核对（外部表加列后，SELECT * 视图不会自动包含新列，需重建）
```

反向同理：本地想加的「本地专属字段」（如同步时间戳）不要混进外部表——外部表列必须映射远端真实列，本地专属信息应放独立的本地表按主键关联。

## 七、小结

postgres_fdw 跨库访问的骨架是「WRAPPER → SERVER（远端连接信息）→ USER MAPPING（远端凭据）→ FOREIGN TABLE（远端表结构映射）」。「外表修改」的标准流程是 `DROP SERVER ... CASCADE` 整组删除后按序重建，列定义与远端严格对齐，重建后用 `IMPORT FOREIGN SCHEMA` 或直查验证。两个生产示例（gateway/mon_index、warning/mon_system_warn_log）给出了可直接套用的模板；运维上要特别盯住三件事：CASCADE 的依赖影响、明文口令的安全管理、以及跨库查询的下推与连接额度。

## 相关笔记

- [locale-lc_ctype](locale-lc-ctype.md)
- [timescaledb时区压缩](timescaledb-timezone-compression.md)
- [修改字段长度](alter-column-length.md)
- [修改最大连接数](alter-max-connections.md)
- [常用命令](common-commands.md)
