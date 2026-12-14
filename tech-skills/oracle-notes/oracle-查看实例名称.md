---
title: Oracle<查看实例名称>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<查看实例名称>

## 一、背景：为什么需要确认实例名称

在 Oracle 的运维与开发过程中，「实例名称」是最常被问到、也最容易混淆的基础信息之一。原因是 Oracle 的标识体系有多层：

- **DB_NAME**：数据库名，创建数据库时指定，写在数据文件与控制文件里，同一个数据库的所有实例的 DB_NAME 相同。
- **DB_UNIQUE_NAME**：用于 Data Guard 环境中区分主库与各备库的唯一名，是 `show parameter db_unique_name` 的值。
- **INSTANCE_NAME**：实例名，也就是本篇关注的「实例名称」，对应 `v$instance.instance_name`，通常与 `ORACLE_SID` 环境变量一致。
- **SERVICE_NAME**：服务名，客户端 `tnsnames.ora` 中最常配置的名字，对应 `v$instance.service_names` 或 `show parameter service_names`。
- **SID**：`v$instance.sid` 字段（数据库实例启动后的系统标识），在单机环境下一般等同于 `INSTANCE_NAME`。

在实际工作中，「查看实例名称」通常出现在这些场景：

- 连接串配错，怀疑连到了另一个实例；
- 一台服务器上装了多个 Oracle 实例（多 `ORACLE_HOME`/多 SID），需要确认当前连的是哪一个；
- Data Guard 切换后确认主备角色；
- 监控采集、巡检脚本需要采集实例标识作为维度。

## 二、连接方式

查看实例信息需要以 DBA 身份登录，常用 `sqlplus`：

```bash
sqlplus "sys/password as sysdba"
```

几点说明：

- `sys` 是 Oracle 权限最高的内置账号，必须以 `SYSDBA`（或 `SYSOPER`）身份登录，直接 `sqlplus sys/password` 会报 `ORA-28009: connection as SYS should be as SYSDBA or SYSOPER`。
- 连接标识也可以用 `/ as sysdba`（本机免密，依赖操作系统用户属于 `dba` 组）：

```bash
sqlplus / as sysdba
```

- 生产环境**不要**在命令行明文写密码，因为会留在 shell 历史和进程列表里。推荐做法是先 `export ORACLE_SID=xxx`，再 `sqlplus / as sysdba`；或者使用 `sqlplus /nolog` 之后再 `conn sys as sysdba` 交互式输入密码。
- 如果只想用普通用户查看，`v$instance` 和 `v$database` 对已授权用户是**可读**的（有 `CREATE SESSION` 并被授予 `SELECT_CATALOG_ROLE` 或直接授予 `SELECT ON SYS.V_$INSTANCE` 时），普通账号查询也可能成功。

## 三、三种查看实例名称的方法

### 1）查询动态性能视图 v$database

```sql
select name from v$database;
```

`v$database` 描述的是**数据库**级别的信息，`NAME` 列就是 `DB_NAME`（数据库名）。在单实例环境下，数据库名和实例名往往相同（例如都是 `ORCL`），所以很多人把它当作「实例名称」来用；但在 RAC 或 Data Guard 环境中，两者就可能不同。

`v$database` 中还常用到这些列：

| 列名 | 含义 |
| --- | --- |
| `NAME` | 数据库名（DB_NAME） |
| `DB_UNIQUE_NAME` | 唯一数据库名（Data Guard 场景） |
| `OPEN_MODE` | 打开模式：`READ WRITE` / `READ ONLY` / `MOUNTED` |
| `DATABASE_ROLE` | 角色：`PRIMARY` / `PHYSICAL STANDBY` / `LOGICAL STANDBY` |
| `CREATED`、`LOG_MODE` | 创建时间、归档模式 |
| `PLATFORM_NAME` | 操作系统平台 |

示例输出：

```text
NAME
---------
ORCL
```

### 2）查询动态性能视图 v$instance

```sql
select instance_name from v$instance;
```

`v$instance` 描述的是**当前连接的实例**，这才是严格意义上的「实例名称」。常用的列有：

| 列名 | 含义 |
| --- | --- |
| `INSTANCE_NUMBER` | 实例编号（RAC 中区分节点） |
| `INSTANCE_NAME` | 实例名 |
| `HOST_NAME` | 主机名 |
| `VERSION` | Oracle 版本号 |
| `STATUS` | 实例状态：`OPEN` / `MOUNTED` / `STARTED` |
| `PARALLEL` / `THREAD#` | RAC 并行与 redo 线程号 |
| `ARCHIVER` | 归档状态 |
| `LOGINS` | 是否允许登录：`ALLOWED` / `RESTRICTED` |
| `DATABASE_STATUS` | 数据库状态 |
| `SERVICE_NAMES` | 服务名列表 |

一次性拿到更完整的实例画像：

```sql
SELECT instance_number,
       instance_name,
       host_name,
       version,
       status,
       logins,
       database_status
FROM   v$instance;
```

示例输出：

```text
INSTANCE_NUMBER INSTANCE_NAME  HOST_NAME       VERSION    STATUS   LOGINS   DATABASE_STATUS
--------------- ------------- --------------- ---------- -------- -------- ---------------
              1 orcl          db-server-01    19.0.0.0.0 OPEN     ALLOWED  ACTIVE
```

如果当前连接的是 RAC 集群，也可以查询 `gv$instance`（全局视图）一次性看到所有节点的实例：

```sql
SELECT inst_id, instance_number, instance_name, host_name, status
FROM   gv$instance
ORDER  BY inst_id;
```

### 3）使用 show parameter 命令

```sql
show parameter instance
```

该命令在 sqlplus 中列出参数名中包含 `instance` 的初始化参数，典型输出包括 `instance_name`、`instance_number`、`instance_type`（`RDBMS` 表示数据库实例，`ASM` 表示 ASM 实例）等。

`show parameter` 底层等价于查询 `v$parameter`（或 `v$spparameter`），因此也可以用 SQL 精确过滤：

```sql
-- 查看实例名参数
SELECT name, value FROM v$parameter WHERE name = 'instance_name';
```

注意 `show parameter` 是 sqlplus 的客户端命令，**不能在 PL/SQL 块或 JDBC/OCI 客户端里执行**；而 `v$parameter` 是普通 SQL，可以用在任何客户端中。编写自动化采集脚本时应优先使用视图查询。

示例输出（`show parameter instance`）：

```text
NAME                        TYPE        VALUE
--------------------------- ----------- ------------------------------
instance_name               string      orcl
instance_number             integer     1
instance_type               string      RDBMS
```

## 四、其他相关查询（配套使用）

除了实例名，日常排查还会连带需要这些信息：

```sql
-- 数据库名、唯一名、打开模式、角色
SELECT name, db_unique_name, open_mode, database_role FROM v$database;

-- 服务名（客户端 tnsnames.ora 中配置的就是它）
SHOW parameter service_names;

-- Oracle 版本
SELECT banner FROM v$version;
-- 或
SELECT version FROM v$instance;

-- 当前会话信息（SID、SERIAL#、用户名、机器、程序）
SELECT s.sid, s.serial#, s.username, s.machine, s.program, s.status
FROM   v$session s
WHERE  s.audsid = userenv('SESSIONID');

-- 当前数据库唯一标识（DBID，常用于 RMAN 与 Data Guard）
SELECT dbid, name FROM v$database;
```

## 五、常见问题与注意事项

1. **`v$database` 与 `v$instance` 到底该用哪个**。要「实例名」用 `v$instance.instance_name`；要「数据库名」用 `v$database.name`。单机环境两者常相同，导致混淆，但在 RAC 中 `v$database.name` 只有一行，而 `gv$instance` 每个节点一行。

2. **`v$` 视图不带 `V_$` 前缀**。Oracle 中实际对象是 `SYS.V_$INSTANCE`（带下划线），`v$instance` 是指向它的 **public synonym**。权限不足时报 `ORA-00942: table or view does not exist`，此时需要以 `sys` 登录或显式授权 `GRANT SELECT ON SYS.V_$INSTANCE TO some_user;`。

3. **权限最小化**。不建议为了一个查询就把 `DBA` 角色给出去。`SELECT_CATALOG_ROLE` 可以在不授予 `DBA` 的前提下查询这些动态性能视图。

4. **`show parameter` 是客户端命令**。在 PL/SQL Developer、Navicat、JDBC 中执行会报语法错误，改用 `v$parameter` 查询即可。

5. **区分实例名与服务名**。客户端连接串里写的往往是服务名（`service_names`）或 SID（`SID=xxx`）。Listener 注册、连接池配置出现「连不上」时，先确认目标服务的 `service_names` 与 `v$instance.instance_name` 是否一致。

6. **ASM 实例**。在 Grid Infrastructure 环境中，`show parameter instance` 可能看到 `instance_type=ASM`；ASM 实例没有数据字典，`v$database` 不可用，只能用 `v$instance` 与 `asmcmd`。

7. **容器数据库（CDB/PDB）**。在 12c 及以后的多租户架构中，`v$instance` 反映的是**实例**级别的信息，CDB 与其下所有 PDB 共享同一个实例；而 `v$database.con_id`、`sys_context('USERENV','CON_NAME')` 才能判断当前所在容器：

```sql
SELECT sys_context('USERENV','CON_NAME') AS current_container FROM dual;
```

8. **安全**。不要在笔记、脚本、代码仓库中硬编码 `sys` 口令；通过环境变量、密钥管理或钱包（Oracle Wallet）方式提供凭据。

## 六、小结

查看 Oracle 实例名称的三种标准做法：

```sql
-- 1）数据库名
select name from v$database;
-- 2）实例名（严格意义上的实例名称）
select instance_name from v$instance;
-- 3）初始化参数（sqlplus 命令）
show parameter instance
```

其中 `v$instance` 是最准确、也是脚本化场景下最应采用的方式；`v$database` 更适合确认数据库名、打开模式与 Data Guard 角色；`show parameter` 适合交互式快速确认。配合 `gv$instance`（RAC）、`v$parameter`（脚本化替代 `show parameter`）以及 `sys_context('USERENV','CON_NAME')`（多租户），基本可以覆盖所有「我到底连到了哪个实例」的排查需求。不同 Oracle 版本的视图列可能略有增减，具体以实际版本的字典视图定义为准。

## 相关笔记

- [oracle-centos6.5_x86_64安装oracle](oracle-centos6.5_x86_64%E5%AE%89%E8%A3%85oracle.md)
- [oracle-centos6.5安装oracle11g](oracle-centos6.5%E5%AE%89%E8%A3%85oracle11g.md)
- [oracle-centos7.0_x86_64安装oracle](oracle-centos7.0_x86_64%E5%AE%89%E8%A3%85oracle.md)
- [oracle-命令行sqlplus登陆](oracle-%E5%91%BD%E4%BB%A4%E8%A1%8Csqlplus%E7%99%BB%E9%99%86.md)
- [oracle-导数据操作步骤](oracle-%E5%AF%BC%E6%95%B0%E6%8D%AE%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4.md)
