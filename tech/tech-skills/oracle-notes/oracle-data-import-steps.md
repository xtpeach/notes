---
title: Oracle<导数据操作步骤>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<导数据操作步骤>

> **一句话**：Oracle 导数据就是「建表空间 → 建用户授权 → EXP 导出 → IMP 导入 → 锁杀删」五步，最容易翻车的三处是**目录权限与配额、OWNER/TABLES 参数互斥、源目字符集不一致**。

## 一、背景与整体流程

在 Oracle 上「导数据」（把一套库的结构和数据搬到另一套库）通常按四步走：

1. **建表空间**——给数据文件安家；
2. **建用户并授权**——给导入操作用一个合适的账号；
3. **导出 / 导入 dmp 文件**——用 `EXP` / `IMP` 完成实际的数据搬运；
4. **清理**——删掉临时用户、临时表空间。

本篇按这个顺序记录一次真实操作里用到的全部命令，并补充每一步的原理、预期输出与常见坑。

### 1.1 整体流程全景

```mermaid
flowchart TD
    A[源库: 业务数据在线] --> B[EXP 导出 dmp<br/>加 LOG 参数]
    B --> C[拷贝 dmp 到目标机器]
    C --> D[目标库: 建表空间<br/>datafile 目录权限就绪]
    D --> E[建用户 + 授权<br/>DBA / ANY / 配额]
    E --> F[IMP 导入 dmp<br/>加 LOG 参数]
    F --> G{抽查数据量与内容}
    G -->|不一致| H[查字符集 / 约束冲突 / 日志]
    H --> F
    G -->|一致| I[锁账号 → 杀会话 → drop user cascade]
    I --> J[drop tablespace including contents and datafiles]
    J --> K[迁移完成]
```

图解说明：

- 顺序不可颠倒：表空间必须先于用户（用户要指定默认表空间），用户必须先于导入（dmp 要有地方落）。
- 导出与导入两端各留一份 `LOG`，是事后唯一能追溯「哪张表没导进去」的线索。
- 最后两步是**不可逆**的，务必在抽查数据量一致之后执行。

### 1.2 exp/imp 与数据泵的位置关系

```text
                客户端工具                          服务端作业
        ┌────────────────────────┐        ┌────────────────────────┐
        │  EXP / IMP             │        │  EXPDP / IMPDP         │
        │  客户端进程直接读写     │        │  由数据库后台作业执行   │
        │  dmp 文件在客户端本地   │        │  dmp 文件在 DIRECTORY  │
        │  无并行、无断点续传     │        │  支持并行、STOP_JOB    │
        │  存量脚本与历史 dmp     │        │  新项目的推荐方案       │
        └────────────────────────┘        └────────────────────────┘
                    ▲                                  ▲
                    └──── 同一份 dmp 生态，11g 起两者并存 ────┘
```

图解说明：

- 关键差别是**文件落在哪一端**：exp/imp 的 dmp 在执行命令的客户端机器上；数据泵的 dmp 在数据库服务器上，由 `DIRECTORY` 对象指向的目录决定。
- 数据泵能并行、能中断续跑、能只导元数据；exp/imp 唯一的优势是兼容历史 dmp 文件。
- 两者**不能互相读取**对方的 dmp 文件（exp 导出的不能 impdp 导入），选型时先确认手头 dmp 是谁导的。

先说明一个格式问题：原文里命令写作 `$EXP`、`$IMP`，前面的 `$` 是 **shell 提示符**（PowerShell/bash 会把 `$` 画在行首），真正要敲的命令是 `EXP` / `IMP`。另外 `EXP`/`IMP` 是**客户端工具**（`exp.exe` / `imp.exe`，Linux 下是 `exp` / `imp`，大小写不敏感），必须在装好 Oracle 客户端的机器上执行，而不是在 SQL*Plus 里敲。

> 版本提示：`EXP`/`IMP` 是 Oracle 早期的导出导入工具（Original Export/Import），功能弱于数据泵 `EXPDP`/`IMPDP`。11g 及以后版本两者都还保留，新项目建议优先用数据泵；但存量脚本与历史 dmp 文件仍大量使用 exp/imp。**参数细节以具体版本的工具为准。**

## 二、第一步：创建表空间

### 2.1 目录权限（Linux 环境）

```bash
chown -R oracle:oinstall /home/oradata/   （缺少权限的情况下）
```

说明：在 Linux 上，数据文件目录必须让 oracle 用户可写，否则建表空间会报 `ORA-01119: error in creating database file ...` 之类的错误。Windows 上则要确认路径所在磁盘存在且服务账号有写权限。

### 2.2 建表空间语句

```sql
create tablespace bdcdj_platform
datafile 'D:\app\user\oradata\orcl\bdcdj_platform.dbf' size 500M
autoextend on next 10M maxsize unlimited
LOGGING EXTENT MANAGEMENT LOCAL SEGMENT SPACE MANAGEMENT AUTO;
```

逐项解释：

| 子句 | 含义 |
| --- | --- |
| `create tablespace bdcdj_platform` | 表空间名，逻辑名 |
| `datafile '...dbf' size 500M` | 物理数据文件及初始大小。**一个表空间可以对应多个数据文件** |
| `autoextend on next 10M` | 空间不够时自动扩展，每次扩 10M |
| `maxsize unlimited` | 自动扩展不设上限（受文件系统与 `MAXDATAFILES` 限制） |
| `LOGGING` | 对该表空间对象的 DML 写重做日志（默认行为） |
| `EXTENT MANAGEMENT LOCAL` | 区（extent）管理采用本地管理方式（用位图记录空闲空间），比字典管理性能好，是现代默认值 |
| `SEGMENT SPACE MANAGEMENT AUTO` | 段内空闲空间采用自动位图管理（ASSM），减少手工设置 `PCTUSED`/`FREELISTS` 的需要 |

预期输出：

```text
Tablespace created.
```

成功后可以用下面的语句复核：

```sql
select tablespace_name, status, contents from dba_tablespaces where tablespace_name = 'BDCDJ_PLATFORM';
select file_name, bytes/1024/1024 mb, autoextensible from dba_data_files where tablespace_name = 'BDCDJ_PLATFORM';
```

> 提醒：Windows 路径要用**反斜杠**，且必须是数据库服务器上的路径（客户端执行的 DDL 路径也是服务端路径）。`maxsize unlimited` 意味着它可能一直涨到磁盘满，生产环境建议设一个合理上限并配合监控。

## 三、第二步：创建用户名（dba 管理员权限）

### 3.1 建用户

```sql
create user bdcdj_platform identified by bdcdj_platform default tablespace bdcdj_platform;
```

- `identified by`：口令。
- `default tablespace`：该用户建对象时默认落在哪个表空间。不指定会落到 `USERS`。

预期输出：`User created.`

### 3.2 授权

```sql
grant create session ,connect, resource,dba to bdcdj_platform;
GRANT CREATE ANY TABLE TO bdcdj_platform;
GRANT SELECT ANY TABLE TO bdcdj_platform;
GRANT COMMENT ANY TABLE TO bdcdj_platform;
GRANT LOCK ANY TABLE TO bdcdj_platform;
GRANT SELECT ANY DICTIONARY TO bdcdj_platform;
```

逐条说明：

- `CREATE SESSION`：能登录数据库的前提，没有它连 `sqlplus` 都进不去。
- `CONNECT`、`RESOURCE`：两个经典预置角色（`CONNECT` 主要就是 `CREATE SESSION`，`RESOURCE` 提供建表、建索引、建序列等基础权限）。
- `DBA`：数据库管理员角色，权限极大，**只适合迁移/运维账号**。
- `CREATE ANY TABLE` / `SELECT ANY TABLE` / `COMMENT ANY TABLE` / `LOCK ANY TABLE`：跨 schema 操作对象的能力，导入别人的 dmp 时需要。
- `SELECT ANY DICTIONARY`：读取数据字典视图（如 `DBA_*`）的能力。

预期输出：每条成功都会显示 `Grant succeeded.`

> 权限风险提示：`DBA` + 多个 `ANY` 权限等同于近乎全库权限。**导入完成后应立刻收回**（`revoke dba from bdcdj_platform;` 等），长期保留的账号应按最小权限原则重新授予。

### 3.3 一个容易被忽略的问题：表空间配额

新建用户即使有 `RESOURCE` 角色，也不一定有目标表空间的写配额，可能在导入时报 `ORA-01950: no privileges on tablespace 'XXX'`。补一句即可：

```sql
alter user bdcdj_platform quota unlimited on bdcdj_platform;
```

### 3.4 表空间、数据文件、用户三者的关系

```text
   逻辑层                物理层                    权限层
 ┌──────────┐        ┌──────────────┐        ┌───────────────┐
 │ 表空间    │ 1 ───► │ 数据文件 .dbf │        │ 用户/角色      │
 │ BDCDJ_   │  n     │ D:\app\...dbf│        │ bdcdj_platform│
 │ PLATFORM │        │ size 500M    │        │  · CONNECT     │
 └──────────┘        │ autoextend   │        │  · RESOURCE    │
      ▲              └──────────────┘        │  · DBA          │
      │ default tablespace                   │  · ANY 权限     │
      │                                      └───────────────┘
 ┌──────────┐                                      ▲
 │ 用户      │ ────────────── quota ────────────────┘
 │ bdcdj_   │   （有 RESOURCE 也不等于有配额！）
 │ platform │
 └──────────┘

 三个独立卡点，缺一个都导入失败：
   ① OS 目录权限  →  oracle 用户对 dbf 所在目录可写   （否则 ORA-01119）
   ② 表空间空间  →  autoextend / maxsize 是否够       （否则 ORA-01536）
   ③ 用户配额    →  quota unlimited on 表空间         （否则 ORA-01950）
```

图解说明：

- 三层是**独立**的：建了表空间不等于用户能写，有 `RESOURCE` 角色也不等于有配额，目录权限更是 OS 层的问题。
- 报错能直接定位层级：`ORA-01119` 是 OS 目录权限，`ORA-01950` 是配额，`ORA-01536` 是表空间空间不足。
- 生产环境别用 `maxsize unlimited`——磁盘被撑满后连实例都可能挂起，建议设上限并配监控。

## 四、第三步：导出、导入 dmp 数据文件（即数据备份）

### 4.1 EXP 导出

```bash
$EXP bdcdy_platform/sys@ORCL20 BUFFER=64000 FILE=D:\bdcdy_platform.dmp OWNER=(bdcdy_platform) tables=(xxx%);
```

**注意：owner 和 tables 不能同时存在。** 这是因为 `OWNER` 表示「按用户（schema）导出」，`TABLES` 表示「按表导出」，两种范围二选一；同时写会报参数冲突（类似 `EXP-00013` 或提示二者互斥）。

参数速查：

| 参数 | 含义 |
| --- | --- |
| `用户名/口令@连接串` | 导出端身份与连接标识符（可以是 TNS 别名或 `IP:端口/服务名`） |
| `BUFFER=64000` | 读取数据的缓冲区字节数，调大可减少磁盘 IO 交互次数 |
| `FILE=...` | 输出的 dmp 文件路径（客户端本地路径） |
| `OWNER=(schema1,schema2)` | 按 schema 导出 |
| `TABLES=(t1,t2)` | 按表导出 |
| `FULL=Y` | 导出全库（需要 `EXP_FULL_DATABASE` 角色） |
| `ROWS=N` | 只导结构不导数据 |
| `LOG=xxx.log` | 导出日志，建议总是加上 |

再看原文里的其他几条导出示例（都是「按表导出」或「按用户导出」的变体）：

```bash
# 按表导出，单表 ba_rzjl
$EXP dev/dev@orcl_153 tables=(ba_rzjl) file=E:\ba_rzjl.dmp

# 使用 Easy Connect 直连（IP:端口/服务名）按表导出
$EXP bdcdj_typt/bdcdj_typt@192.168.8.234:1521/orcl tables=(ba_rzjl) file=E:\ba_rzjl.dmp

# 这条同时写了 tables 与 owner，属于上面说的冲突写法，实际会被工具拒绝；应二选一
$EXP bdcdj_typt/bdcdj_typt@orcl tables=(ba_rzjl) file=E:\ba_rzjl.dmp owner=(gaofeng)
```

关于 `tables=(xxx%)` 里的通配符：原始 exp/imp 的 `TABLES` 参数是否支持 `%` 通配与具体版本有关，**以具体版本工具文档为准**；稳妥做法是显式列出表名，或改用数据泵（`EXPDP` 的 `TABLES`/`INCLUDE` 对通配支持更明确）。

#### EXP 导出范围怎么选

```mermaid
flowchart TD
    A[要导出什么范围?] --> B{整个库?}
    B -->|是| C["FULL=Y<br/>需 EXP_FULL_DATABASE 角色"]
    B -->|否| D{整个 schema?}
    D -->|是| E["OWNER=(schema1,schema2)"]
    D -->|否| F{指定若干表?}
    F -->|是| G["TABLES=(t1,t2)"]
    F -->|否| H[先用 SQL 查表名<br/>再显式列进 TABLES]
    E --> X{只要结构?}
    G --> X
    C --> X
    X -->|是| Y["ROWS=N"]
    X -->|否| Z[默认导结构+数据]
    E -.->|✗ 互斥| G
    G -.->|✗ 互斥| E
```

图解说明：

- `OWNER` 与 `TABLES` 描述的是两种正交的范围维度，工具不接受同时出现，图中虚线表示互斥关系。
- 无论选哪条分支，都建议同时加 `LOG=`；没有日志时「导出成功」只能靠最后一行输出判断，失败原因无处可查。
- `FULL=Y` 需要 `EXP_FULL_DATABASE` 角色，普通账号用不了，这也是「先建账号再导」的另一个理由。

导出成功的典型输出（节选）：

```text
Export: Release 11.2.0.1.0 - Production on ...
Copyright (c) 1982, 2009, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 11g Enterprise Edition Release 11.2.0.1.0 - 64bit Production
Export done in ZHS16GBK character set and AL16UTF16 NCHAR character set
. exporting pre-schema procedural objects and actions
. exporting foreign function library names for user BDCDY_PLATFORM
. exporting PUBLIC type synonyms
. exporting private type synonyms
. exporting object type definitions for user BDCDY_PLATFORM
About to export BDCDY_PLATFORM's objects ...
. exporting database links
. exporting sequence numbers
. exporting cluster definitions
. about to export BDCDY_PLATFORM's tables via Conventional Path ...
. . exporting table                       BA_RZJL       1234 rows exported
Export terminated successfully without warnings.
```

输出说明：开头会打印**导出所用字符集**，最后一行 `Export terminated successfully without warnings.` 表示完全成功；如果出现 `with warnings`，必须去 `LOG` 文件里看具体警告（常见是对象已存在、权限不足、统计信息收集失败）。

### 4.2 IMP 导入

```bash
$IMP bdcdy_platform/sys@ORCL_153 file=D:\bdcdy_platform.dmp full=y
$IMP bdcdj_platform_bz/gtis@orcl file=C:\Users\Administrator\Desktop\bdcdj_platform_bz.dmp full=y
$IMP bdcdj_typt/bdcdj_typt@orcl file=C:\Users\Administrator\Desktop\bdcdj_platform_bz.dmp full=y
$IMP gaofeng/gaofeng@orcl file=E:\ba_rzjl.dmp full=y
```

`full=y` 表示导入 dmp 文件里的全部内容。配合上面建好的账号，导入时还需要：

- 目标库中**已存在**存放数据的表空间（或 dmp 里带了建表空间语句）；
- 执行导入的账号有 `IMP_FULL_DATABASE` 或至少对目标对象有建表权限。

常用补充参数：

| 参数 | 作用 |
| --- | --- |
| `IGNORE=Y` | 忽略「对象已存在」错误（会追加数据，可能造成重复） |
| `FROMUSER=... TOUSER=...` | 把 A 用户的数据导入到 B 用户（**跨 schema 导入的关键参数**） |
| `TABLES=(t1,t2)` | 只导部分表 |
| `COMMIT=Y` | 每导一定行数就提交一次，减少回滚段压力 |
| `BUFFER=...` | 导入缓冲区 |
| `LOG=xxx.log` | 导入日志，强烈建议加 |

一条更完整的导入示例：

```bash
IMP bdcdj_platform/bdcdj_platform@orcl ^
  FILE=E:\ba_rzjl.dmp ^
  FROMUSER=gaofeng TOUSER=bdcdj_platform ^
  IGNORE=Y COMMIT=Y BUFFER=64000 ^
  LOG=E:\imp_ba_rzjl.log
```

（Windows 的 cmd 用 `^` 折行；Linux 用 `\`。）

导入输出示例（节选）：

```text
Import: Release 11.2.0.1.0 - Production on ...
Connected to: Oracle Database 11g Enterprise Edition Release 11.2.0.1.0 - 64bit Production
Import done in ZHS16GBK character set and AL16UTF16 NCHAR character set
. importing GAOFENG's objects into BDCDJ_PLATFORM
. . importing table                       "BA_RZJL"       1234 rows imported
Import terminated successfully with warnings.
```

`with warnings` 在导入里很常见——多数是「索引已存在」「约束已存在」这类无害提示，但也要逐条确认。

#### 导入过程的对象创建顺序

```mermaid
sequenceDiagram
    participant C as 客户端 imp 进程
    participant S as 目标库实例
    participant T as 表空间/数据文件
    C->>S: 连接目标库（用户名/口令@连接串）
    S-->>C: 认证通过，输出字符集信息
    C->>S: 创建用户对象定义（同义词、类型、序列）
    S-->>C: . importing XXX's objects into YYY
    C->>T: 建表 + 分配区（需 quota 与空间）
    T-->>C: 空间不足 → ORA-01536 / 无配额 → ORA-01950
    C->>S: 批量插入数据（Conventional Path）
    S-->>C: N rows imported
    C->>S: 建索引、约束、触发器
    S-->>C: 已存在 → IMP-00015 / 唯一冲突 → ORA-00001
    C-->>S: Import terminated successfully with warnings
```

图解说明：

- 导入是「先结构、后数据、再索引约束」的三段式，**索引在数据之后建**——这也是导数据比逐表 insert 快的原因之一。
- 中途任何一步失败都不会整体回滚：imp 默认逐对象提交，失败点之前的数据已经落库，重跑会撞上「对象已存在」。
- `with warnings` 出现在最后一行是常态，但必须逐条看 LOG：结构类警告无害，数据类警告（如唯一约束冲突）意味着有行被丢弃。

#### 导入失败的定位决策树

```mermaid
flowchart TD
    A[导入报错或数据不对] --> B{报错发生在哪一步?}
    B -->|建表空间/建用户阶段| C{具体错误?}
    C -->|ORA-01119| C1[OS 目录权限<br/>chown oracle:oinstall 目录]
    C -->|ORA-01950| C2[用户无配额<br/>alter user quota unlimited]
    B -->|建对象阶段| D{具体错误?}
    D -->|IMP-00015 对象已存在| D1{要覆盖还是追加?}
    D1 -->|追加| D2[IGNORE=Y<br/>注意可能产生重复行]
    D1 -->|覆盖| D3[先 drop 目标对象再导]
    B -->|插数据阶段| E{具体错误?}
    E -->|ORA-00001 唯一冲突| E1[重复导入<br/>清理目标表或去重]
    E -->|ORA-12899 值太大| E2[字符集不一致<br/>查 nls_database_parameters]
    E -->|ORA-01536 空间超限| E3[表空间不足<br/>查 autoextensible]
    B -->|无报错但内容乱码| F[源目字符集不同<br/>ZHS16GBK vs AL32UTF8]
    F --> G[评估转换方案<br/>不可直接忽略]
```

图解说明：

- 按「报错发生在哪个阶段」分流是最快的定位方式：建表空间阶段的错与数据库无关（OS/权限），建对象阶段的错与目标库现状有关，插数据阶段的错才是数据本身的问题。
- `ORA-12899` 与「无报错但乱码」同源，都是字符集问题，区别只是导出/导入时是否触发了长度校验。
- `IGNORE=Y` 是最危险的参数：它跳过建对象语句直接导数据，**结果是追加而不是覆盖**，重复跑两次数据就翻倍了。

## 五、第四步：删除用户（与清理表空间）

导入验证无误后，临时账号和表空间应当清掉。直接 `drop user` 往往因为对方还有会话而失败，标准做法是「先锁、再杀会话、后删」。

### 5.1 锁定账号并踢掉在线会话

```sql
alter user zsjg account lock;
select username,sid,serial# from v$session where username = 'ZSJG';
alter system kill session'8,3884';
```

说明：

- `account lock` 让新连接无法建立（已存在的会话不受影响）。
- `v$session` 里的 `username` 是**大写**，查询时要写 `'ZSJG'` 而不是 `'zsjg'`。
- `alter system kill session 'sid,serial#'` 中的两个数字来自上一步查询结果（示例里是 `8,3884`）。在 Windows 上被杀会话可能报 `ORA-00028: your session has been killed`；若会话持有大量事务，kill 需要等事务回滚，耗时较长。

### 5.2 查找用户与表空间信息

以 system 用户登录，查找需要删除的用户：

```sql
--查找用户
select  *　from dba_users;

--查找工作空间的路径
select * from dba_data_files;
```

- `DBA_USERS`：所有用户及其默认表空间、状态、创建时间。
- `DBA_DATA_FILES`：所有数据文件的路径与大小——删表空间前先确认文件位置，避免误删。

### 5.3 删除用户与表空间

```sql
--删除用户
drop user 用户名称 cascade;

--删除表空间
drop tablespace 表空间名称 including contents and datafiles cascade constraint;
```

- `cascade`：级联删除该用户下的所有对象（表、索引、视图、序列等）。**不带 cascade 时，只要用户还有对象就会报 `ORA-01922`**，所以删业务用户基本都要加。
- `including contents and datafiles`：连同表空间里的对象和操作系统上的 dbf 文件一起删。
- `cascade constraints`：同时删除其他表空间里引用了本表空间对象的外键约束。

例如：删除用户名为 LYK、表空间名称为 LYK：

```sql
--删除用户，及级联关系也删除掉
drop user LYK cascade;

--删除表空间，及对应的表空间文件也删除掉
drop tablespace LYK including contents and datafiles cascade constraint;
```

预期输出：`User dropped.` / `Tablespace dropped.`

> **这是不可逆操作**。执行前请确认：备份已就绪、用户确实不再使用、数据文件路径无误。删表空间后 dbf 文件会从磁盘上消失，`DBA_DATA_FILES` 里也会少掉对应行。

### 5.4 清理阶段的状态流转

```mermaid
stateDiagram-v2
    [*] --> 在线: 导入完成，数据已抽查
    在线 --> 已锁定: alter user XXX account lock
    已锁定 --> 已锁定: 新连接被拒绝<br/>存量会话仍在
    已锁定 --> 会话已清理: alter system kill session 'sid,serial#'
    会话已清理 --> 用户已删除: drop user XXX cascade
    用户已删除 --> 表空间已删除: drop tablespace XXX<br/>including contents and datafiles<br/>cascade constraints
    表空间已删除 --> [*]: dbf 文件从磁盘消失

    note right of 在线
        顺序不能跳：
        有会话时 drop user 会失败
        有对象时不加 cascade 会报 ORA-01922
    end note
```

图解说明：

- 三步是严格串行的：`account lock` 只挡新连接，不影响已建立的会话；`kill session` 之后 `drop user` 才不会因会话占用失败。
- `cascade` 与 `including contents and datafiles` 是两个独立的必选项：前者删用户下所有对象，后者删表空间并**物理删除 dbf 文件**（只删元数据的话文件会变成磁盘上的孤儿）。
- `cascade constraints` 负责清理其他表空间里指向本表空间的外键，不加的话删除可能因依赖而失败。

### 5.5 清理前后对比

```text
清理前                              清理后
┌───────────────────────────┐    ┌───────────────────────────┐
│ dba_users                 │    │ dba_users                 │
│  ... BDCDJ_PLATFORM  OPEN │    │  （无该行）                │
├───────────────────────────┤    ├───────────────────────────┤
│ dba_data_files            │    │ dba_data_files            │
│  D:\...\bdcdj_platform.dbf│    │  （无该行）                │
├───────────────────────────┤    ├───────────────────────────┤
│ 磁盘                      │    │ 磁盘                      │
│  bdcdj_platform.dbf 500M+ │    │  文件已消失，空间立即释放   │
└───────────────────────────┘    └───────────────────────────┘
```

图解说明：

- 判断清理是否干净的唯一标准是**两处同时为空**：`dba_users` 无该用户、`dba_data_files` 无该数据文件，且 OS 上 dbf 文件确实不见了。
- 只删用户不删表空间，磁盘空间不会释放；只删表空间不删用户，用户会变成「指向已不存在表空间」的悬空账号。
- 执行前务必把 `select * from dba_data_files;` 的结果存档，误删后至少知道删的是哪个文件。

## 六、常见问题与注意事项

1. **`ORA-01950: no privileges on tablespace`**：用户对默认表空间没有配额，执行 `alter user X quota unlimited on 表空间;`。
2. **`IMP-00015: following statement failed because object already exists`**：目标对象已存在。加 `IGNORE=Y` 会跳过建对象语句直接导数据——注意这会导致数据**追加**而非覆盖，可能产生重复行，需要评估。
3. **中文乱码 / `ORA-12899: value too large for column`**：源库与目标库字符集不一致（例如 ZHS16GBK → AL32UTF8）。迁移前先查 `select * from nls_database_parameters;` 比对，必要时在导出/导入时指定字符集，或先做字符集转换评估。
4. **`ORA-00001: unique constraint violated`**：主键/唯一索引冲突，常见于重复导入。清理目标表或加 `IGNORE=Y` 并先去重。
5. **`ORA-01536: space quota exceeded for tablespace`**：配额或表空间空间不足，检查数据文件是否 `AUTOEXTEND`。
6. **表空间在 Windows 上的路径**：`datafile 'D:\app\user\oradata\orcl\...dbf'` 中的盘符是**数据库服务器**上的，不是执行命令的客户端。
7. **权限过大**：导入用的 `DBA` + 多个 `ANY` 权限账号不应长期保留，导入完成后及时 `revoke` 或直接删掉。
8. **`owner` 与 `tables` 互斥**：导出时二选一；跨 schema 导入用 `FROMUSER`/`TOUSER`，而不是在导出端同时写两者。
9. **日志**：导出导入都要加 `LOG=`，否则出问题时没有任何线索。
10. **优先考虑数据泵**：新环境建议 `EXPDP`/`IMPDP`（需要目录对象 `DIRECTORY` 与 `DATAPUMP_DIR` 权限），它支持并行、断点续传（`CONTINUE_CLIENT`/`STOP_JOB`）、只导元数据等能力；exp/imp 主要用于兼容历史文件。

## 七、小结

整条链路的记忆口诀是：**建表空间 → 建用户授权 → EXP 导出 → IMP 导入 → 锁、杀、删**。四步里最容易出问题的有三个点：表空间目录权限与配额（建不进去/写不进去）、导出参数互斥（`OWNER` 与 `TABLES` 不能共存）、字符集不一致（数据看着导进去了但内容坏了）。每一步都留 `LOG`，导入后先抽查几张表的数据量与内容，再执行 `drop user ... cascade` / `drop tablespace ... including contents and datafiles`，就能把一次迁移做得干净可控。

## 相关笔记

- [oracle-centos6.5_x86_64安装oracle](oracle-centos65-x8664-install.md)
- [oracle-centos6.5安装oracle11g](oracle-centos65-oracle11g-install.md)
- [oracle-centos7.0_x86_64安装oracle](oracle-centos70-x8664-install.md)
- [oracle-命令行sqlplus登陆](oracle-sqlplus-cli-login.md)
- [oracle-忘记密码](oracle-forgot-password.md)
