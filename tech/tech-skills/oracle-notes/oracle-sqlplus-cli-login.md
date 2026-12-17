---
title: Oracle<命令行sqlplus登陆>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<命令行sqlplus登陆>

> **一句话**：`sqlplus user/pass@ip/orcl` 这一行里，`user/pass` 决定认证方式，`@ip/orcl` 决定连到哪台机器的哪个服务，`as sysdba` 决定以什么身份——三者任一出错都会得到一个不同的 ORA 报错码，报错码本身就是最好的排查线索。

## 一、背景

安装了 Oracle 客户端之后，可以在命令行进行验证是否已经成功安装了 Oracle 客户端；验证之后使用 `sqlplus` 直接登陆到 Oracle 服务端使用命令：

```bash
sqlplus username/password@ip/orcl
sqlplus "sys/password as sysdba"    （英文双引号可有可无）
```

这两行看似简单，背后却牵涉到 Oracle 的**连接解析（connect identifier）**、**认证方式（口令认证 / 操作系统认证）**、**权限身份（SYSOPER / SYSDBA）** 三套机制。本篇把这条命令拆开讲清楚，并补充日常最常用的命令行用法与排错思路。

### 把这一行命令拆开看

```text
sqlplus  scott/tiger@192.168.8.234:1521/orcl   "as sysdba"
  │        │    │     │            │    │           │
  │        │    │     │            │    │           └─ 身份：SYSDBA / SYSOPER / 不写=NORMAL
  │        │    │     │            │    └─ 服务名（注意：不是 SID 也不是实例名）
  │        │    │     │            └─ 端口，省略时默认 1521
  │        │    │     └─ 主机名或 IP
  │        │    └─ 口令（明文会留在 shell 历史与 ps 列表里）
  │        └─ 用户名（口令认证走数据字典）
  └─ 客户端程序，$ORACLE_HOME/bin/sqlplus

整个 @ip:port/service 叫「连接标识符 connect identifier」
  ├── Easy Connect：@192.168.8.234/orcl      不需要任何配置文件
  └── TNS 别名    ：@ORCL_153               依赖 tnsnames.ora + TNS_ADMIN
```

图解说明：

- 这一行里藏着三个彼此独立的决策点：认证（谁来）、寻址（连哪）、身份（以什么权限）。任何一个出错都会得到一个**不同的 ORA 报错码**，所以看到报错先判断它属于哪一类。
- `@` 后面的部分整体叫连接标识符，它既可以是 IP 直连（Easy Connect），也可以是 `tnsnames.ora` 里的一个别名；两者的解析路径完全不同，报错也不一样（前者多为网络类，后者多为 `ORA-12154`）。
- `/orcl` 写的是**服务名**，不是实例名也不是 SID（除非监听器专门配了 SID 监听），这是新手最高频的错法。

### 一次登录到底发生了什么

```mermaid
sequenceDiagram
    participant U as 用户 shell
    participant S as SQL*Plus 客户端
    participant L as 监听器 1521
    participant I as 实例 orcl
    U->>S: sqlplus scott/tiger@IP:1521/orcl
    S->>S: 解析连接标识符<br/>EZCONNECT 或 tnsnames.ora
    S->>L: 建立 TCP 连接，发送 connect descriptor
    L->>L: 按 SERVICE_NAME 查注册表
    alt 服务名存在且实例已注册
        L->>I: 转发连接（或返回实例地址）
        I->>I: 认证：口令查数据字典<br/>SYSDBA 查口令文件 / OS 组
        I-->>S: 认证成功，建立会话
        S-->>U: Connected to: ...
    else 找不到服务名
        L-->>S: ORA-12514 listener does not know of service
    else 监听没起
        S-->>U: ORA-12541 TNS:no listener
    end
```

图解说明：

- 顺序是「先解析、再连监听、再认证」，所以 `ORA-12154/12541/12514` 这类 TNS 错误都发生在**认证之前**，此时根本还没碰到用户名密码。
- 认证有两种来源：普通用户查数据字典里的口令散列；SYSDBA 则可能走口令文件（远程）或操作系统用户组（本机 `/ as sysdba`），这解释了为什么数据库没 OPEN 时仍然能连上实例。
- 监听器只是「中介」，它本身不校验密码；密码校验由实例完成，所以监听日志和实例日志要分开看。

## 二、sqlplus 是什么

SQL*Plus 是 Oracle 自带的命令行交互工具，属于客户端组件的一部分。它做三件事：

1. **建立到数据库的连接**（解析连接串、发起网络请求、通过认证）。
2. **发送 SQL / PL/SQL 并接收结果**，以表格形式输出。
3. **提供一组客户端控制命令**（`set`、`spool`、`col`、`@` 等），用于格式化输出、执行脚本、生成报表。

关键点：**SQL*Plus 是客户端，不是数据库**。它的可执行文件在 `$ORACLE_HOME/bin/sqlplus`（Windows 上是 `%ORACLE_HOME%\bin\sqlplus.exe`）。所以“验证客户端是否装成功”最直接的办法，就是在命令行敲：

```bash
sqlplus -V
```

能打印出版本号（形如 `SQL*Plus: Release 11.2.0.1.0 Production`），说明客户端程序本身可执行。但这**只证明程序存在**，不代表网络能通、能连上库——那需要真正登录一次才知道。

## 三、连接串怎么解析

### 3.1 两种写法：Easy Connect 与 TNS 别名

`sqlplus username/password@ip/orcl` 中的 `@ip/orcl` 叫**连接标识符（connect identifier）**。它有两种常见形态：

**（1）Easy Connect（简易连接）**

格式：`主机名或IP[:端口][/服务名]`，端口省略时取默认 1521。

```bash
sqlplus scott/tiger@192.168.8.234:1521/orcl
sqlplus scott/tiger@192.168.8.234/orcl        # 省略端口，走默认 1521
```

这条路径不需要任何配置文件，SQL*Plus 直接把 IP 当主机、把 `/orcl` 当服务名。它的可用前提是 `sqlnet.ora` 的 `NAMES.DIRECTORY_PATH` 中包含 `EZCONNECT`（11g 及以后版本默认包含）。

**（2）TNS 别名**

先在 `$ORACLE_HOME/network/admin/tnsnames.ora`（Windows 同目录）里定义一个名字：

```text
ORCL_153 =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.8.153)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = orcl)
    )
  )
```

然后就可以：

```bash
sqlplus scott/tiger@ORCL_153
```

好处是连接信息集中管理、改 IP 不用改每条命令；坏处是必须保证 `tnsnames.ora` 在客户端能找到的位置（必要时用环境变量 `TNS_ADMIN` 指定目录）。

### 3.2 服务名、SID、实例名不要混淆

- **SID**：实例名，操作系统层面区分实例用，如 `orcl`。
- **SERVICE_NAME**：数据库对外暴露的服务名，默认常与全局数据库名一致（`orcl` 或 `orcl.domain`）。一个数据库可以注册多个服务名。
- 监听器按服务名把连接转给实例，所以 Easy Connect 里的 `/orcl` 指的是**服务名**。

连不上时，`lsnrctl status` 输出里的 `Service "orcl" has 1 instance(s).` 就是判断“服务名写对没有”的依据。

## 四、认证与身份

### 4.1 普通用户：口令认证

`username/password` 走的是数据字典里的口令校验。只要数据库处于 OPEN 状态、账号未锁定、密码未过期，就能连上，对应身份是 **NORMAL**（不附带任何管理权限）。

### 4.2 SYS：必须带 as sysdba

```bash
sqlplus "sys/password as sysdba"
```

这里有三点值得解释：

1. **为什么 SYS 要加 `as sysdba`**：SYS 是数据字典的拥有者，Oracle 强制要求以 SYSDBA/SYSOPER 身份连接，普通身份连接会被拒绝（`ORA-28009: connection as SYS should be as SYSDBA or SYSOPER`）。
2. **为什么双引号可有可无**：加上引号时，整串 `sys/password as sysdba` 作为**一个**参数交给 sqlplus，SQL*Plus 自己识别尾部的 `as sysdba`；不加引号时，shell 会按空格把 `sys/password`、`as`、`sysdba` 拆成三个参数，SQL*Plus 也会把它们重新拼起来识别。所以两种写法都成立——但**密码里含空格、`@`、`/`、`#` 等特殊字符时，必须加引号**，否则会被拆坏。
3. **Windows 下不要用 cmd 的转义习惯**：`cmd` 与 bash 的引号规则不同，若发现 `as sysdba` 被当成独立参数报错，改用整体加双引号即可。

### 4.3 三种身份

| 身份 | 权限范围 | 典型用途 |
| --- | --- | --- |
| NORMAL | 仅用户自身被授予的权限 | 业务操作 |
| SYSOPER | 启停实例、备份恢复、切换日志等有限运维权限，**看不到数据字典基表** | 日常运维 |
| SYSDBA | 最高管理权限，可建库、启停、授权、访问数据字典 | 安装、建库、紧急处理 |

注意：**SYSDBA 权限的授予在数据库之外**（靠操作系统用户组 `dba` 或口令文件），所以它不受数据库是否打开的限制——这也是“数据库没 open 也能连上实例”的原因。

### 4.4 操作系统认证：/ as sysdba

```bash
sqlplus / as sysdba
```

注意斜杠前**没有用户名密码**。这叫操作系统认证：Oracle 检查当前 OS 用户是否属于 `dba` 组（Unix/Linux，组名记录在 `$ORACLE_HOME/rdbms/lib/config.c` 或由 `OS_DBA_GROUP` 决定），是则直接以 SYSDBA 登录（用户名默认为大写的 OS 用户名）。它要求**在数据库服务器本机**执行，且 `$ORACLE_HOME` 环境变量正确。

安全提醒：`/ as sysdba` 不校验口令，因此任何能以 oracle 用户登录服务器的人都能拿到最高权限——**生产环境务必收紧对 oracle 账号的登录权限**。

### 4.5 两种交互路径：/nolog 与直接连

```bash
# 路径 A：先不连接，再手动 conn
sqlplus /nolog
SQL> conn scott/tiger@192.168.8.234/orcl
Connected.

# 路径 B：一步到位
sqlplus scott/tiger@192.168.8.234/orcl
```

`/nolog` 的价值在于：实例还没启动时先进入 SQL*Plus，再 `conn / as sysdba` 后 `startup`；另外脚本里也常用它，避免连接失败时直接退出。

## 五、常用命令行用法与典型示例

### 5.1 登录并查询版本（带输出说明）

```bash
$ sqlplus system/your_password@192.168.8.234:1521/orcl

SQL*Plus: Release 11.2.0.1.0 Production on Fri Jul 27 02:12:12 2012
Copyright (c) 1982, 2009, Oracle. All rights reserved.

Connected to:
Oracle Database 11g Enterprise Edition Release 11.2.0.1.0 - 64bit Production
With the Partitioning, OLAP, Data Mining and Real Application Testing options

SQL> select banner from v$version;
BANNER
--------------------------------------------------------------------------------
Oracle Database 11g Enterprise Edition Release 11.2.0.1.0 - 64bit Production
PL/SQL Release 11.2.0.1.0 - Production
CORE    11.2.0.1.0      Production
TNS for Linux: Version 11.2.0.1.0 - Production
NLSRTL Version 11.2.0.1.0 - Production

SQL> exit
```

输出说明：第一段 `SQL*Plus: Release ...` 是**客户端**版本；`Connected to:` 之后是**服务端**版本。两者版本不必完全一致（高版本客户端可连低版本服务端，反之则受限，具体兼容矩阵以官方文档为准）。退出用 `exit` 或 `quit`，`exit` 会提交未提交事务并断开。

### 5.2 静默模式与脚本执行

```bash
# -S 静默：不打印 banner 与版权信息
sqlplus -S scott/tiger@ORCL_153 @/home/oracle/check.sql

# -L 只尝试登录一次，失败即返回（批处理脚本里避免反复提示输入）
sqlplus -L scott/tiger@ORCL_153
```

脚本里常见的开头写法：

```sql
-- check.sql
set heading on
set linesize 200
set pagesize 100
set feedback off
spool /home/oracle/check_result.txt
select tablespace_name, status from dba_tablespaces;
spool off
exit
```

`spool` 把结果写到文件，`exit` 让 SQL*Plus 正常退出（否则在批处理中会挂住等待输入）。`set linesize/pagesize` 控制行宽与每页行数，输出被截断或满屏滚动时调大即可。

### 5.3 交互式切换身份与查看当前用户

```sql
SQL> show user
USER is "SCOTT"
SQL> conn / as sysdba
Connected.
SQL> show user
USER is "SYS"
```

`show user` 是确认“我现在到底是谁”的最直接手段，排错时先看它。

### 5.4 在命令行里直接执行一条 SQL

```bash
# 管道方式：把 SQL 喂给 sqlplus
echo "select sysdate from dual;" | sqlplus -S scott/tiger@ORCL_153

# 脚本 + 传参
sqlplus -S scott/tiger@ORCL_153 @/tmp/q.sql
```

也可以用 heredoc：

```bash
sqlplus -S scott/tiger@ORCL_153 <<'EOF'
set pagesize 0 feedback off
select count(*) from user_tables;
exit
EOF
```

输出只会留下一个数字，便于被 shell 变量捕获。

### 5.5 常见的其他选项

| 选项 | 作用 |
| --- | --- |
| `-S` | 静默模式，抑制 banner |
| `-L` | 只尝试登录一次 |
| `-V` | 显示 SQL*Plus 版本后退出 |
| `-H` 或 `-?` | 显示帮助信息 |
| `-R` | 以受限模式启动（限制与数据库交互的某些能力） |

具体选项集合随版本变化，**以 `sqlplus -H` 的实际输出为准**。

### 报错归类决策树

```mermaid
flowchart TD
    A["sqlplus 连不上 / 报错"] --> B{"报错码前缀"}
    B -->|ORA-01017 / 28000 / 28001| C["认证类：账号密码 / 锁定 / 过期"]
    B -->|ORA-28009| D["身份类：SYS 没带 as sysdba"]
    B -->|ORA-12154| E["解析类：别名找不到 / EZCONNECT 未启用"]
    B -->|ORA-12541 / 12514| F["监听类：监听没起 / 服务未注册"]
    B -->|ORA-12170 / 12535| G["网络类：不通 / 端口被拦 / 超时"]
    B -->|SP2-1503 等 SP2| H["客户端环境类：ORACLE_HOME / PATH / 库缺失"]
    C --> C1["确认用户名大小写<br/>查 DBA_USERS 的 ACCOUNT_STATUS"]
    D --> D1["改写为 sqlplus sys/pass as sysdba"]
    E --> E1["查 TNS_ADMIN / tnsnames.ora<br/>sqlnet.ora 的 NAMES.DIRECTORY_PATH"]
    F --> F1["服务端 lsnrctl status 看 Service 注册情况"]
    G --> G1["ping / telnet IP 1521 / 放行防火墙与安全组"]
    H --> H1["检查 ORACLE_HOME、PATH、LD_LIBRARY_PATH"]
```

图解说明：

- 按**报错码前缀**归类是最高效的第一步：ORA-01xxx 是认证与权限，ORA-12xxx 是网络与监听，SP2-xxxx 是 sqlplus 客户端自身的问题。
- 归类决定了「去哪台机器看」：认证类要在数据库里查，监听类要在服务端查，网络类要在两端与中间链路上查，SP2 类只看客户端环境变量。
- ORA-12154 与 ORA-12514 极易混淆：前者是「客户端没找到这个名字」（还没发出网络请求），后者是「监听器不认识这个服务名」（已经连上监听了）。
- 排查顺序建议自下而上：先确认客户端环境（SP2）→ 再确认名字解析（12154）→ 再确认监听（12541/12514）→ 再确认网络（12170）→ 最后才是账号密码（01017）。

### 身份与权限的边界

```text
NORMAL   普通身份：只能用被授予的权限，看不到数据字典基表
   │      登录：sqlplus scott/tiger@IP/orcl
   ▼
SYSOPER  运维身份：启停实例、备份恢复、切换日志
   │      登录：sqlplus sys/pass as sysoper
   │      限制：看不到数据字典基表，不能做授权
   ▼
SYSDBA   最高身份：建库、启停、授权、访问数据字典
          登录：sqlplus "sys/pass as sysdba"  或  sqlplus / as sysdba
          特点：权限来自数据库之外（OS dba 组 / 口令文件），
                所以数据库没 OPEN 时也能连上实例

认证来源对照
  ┌──────────────────────┬────────────────────┬────────────────────────┐
  │ 登录方式              │ 校验对象            │ 适用位置                │
  ├──────────────────────┼────────────────────┼────────────────────────┤
  │ user/password         │ 数据字典口令散列     │ 本机 / 远程均可          │
  │ sys/password as sysdba│ 口令文件 orapwd      │ 远程 SYSDBA 的唯一途径   │
  │ / as sysdba           │ 操作系统用户组 dba    │ 仅数据库服务器本机        │
  └──────────────────────┴────────────────────┴────────────────────────┘
```

图解说明：

- 三种身份是**包含关系**而非并列：SYSDBA 能做 SYSOPER 的全部事，反之不行；NORMAL 则完全是另一套权限体系。
- 关键点是「SYSDBA 的权限授予发生在数据库之外」：它靠 OS 组或口令文件，因此不受数据库是否 OPEN 的限制——这也解释了为什么实例没启动时仍能 `connect / as sysdba` 后 `startup`。
- `/ as sysdba` 不校验口令，等于把服务器登录权限直接兑换成数据库最高权限，所以对 oracle 账号的登录控制就是数据库安全的真正边界。
- 远程想用 SYSDBA 必须走口令文件（`REMOTE_LOGIN_PASSWORDFILE` 相关配置），不能指望操作系统认证。

## 六、常见问题与注意事项

### 6.1 典型报错速查

| 报错 | 常见原因 | 排查方向 |
| --- | --- | --- |
| `ORA-01017: invalid username/password; logon denied` | 账号或密码错、大小写问题、账号锁定 | 确认用户名大小写；用 `ALTER USER ... ACCOUNT UNLOCK` |
| `ORA-28000: the account is locked` | 密码错误次数过多或被手工锁定 | 用 DBA 解锁并 `IDENTIFIED BY` 重设 |
| `ORA-28001: the password has expired` | 口令到期 | 用 DBA 改密或取消过期策略 |
| `ORA-12154: TNS:could not resolve the connect identifier` | 别名找不到、tnsnames.ora 不在搜索路径、EZCONNECT 未启用 | 检查 `TNS_ADMIN`、`tnsnames.ora` 内容、`NAMES.DIRECTORY_PATH` |
| `ORA-12541: TNS:no listener` | 监听没起或 IP/端口写错 | 服务端 `lsnrctl status` / `lsnrctl start` |
| `ORA-12514: listener does not currently know of service` | 监听里没注册该服务名 | 核对服务名、确认实例已启动并注册 |
| `ORA-12170: TNS:connect timeout occurred` | 网络不通、端口被防火墙/安全组拦 | `ping`、`telnet IP 1521`、放行防火墙 |
| `ORA-28009: connection as SYS should be as SYSDBA or SYSOPER` | SYS 没带 `as sysdba` | 加上 `as sysdba` |
| `SP2-1503: Unable to initialize Oracle call interface` | 环境变量错、客户端库缺失 | 检查 `ORACLE_HOME`、`PATH`、`LD_LIBRARY_PATH` |

### 6.2 注意事项

1. **密码明文风险**：`sqlplus user/password@...` 会把口令留在 shell 历史与进程列表（`ps`）里。生产环境建议只写 `sqlplus user@别名` 让 SQL*Plus 交互式提示输入密码，或用钱包（Secure External Password Store）等方案。
2. **密码含特殊字符**：含 `@`、`/`、空格时务必整体加引号；更稳妥的做法是避免在口令中使用这些字符。
3. **实例名 vs 服务名**：Easy Connect 里写的是服务名，别写成 SID（除非监听配置了 SID 监听）。
4. **`/ as sysdba` 只能在服务器本机用**，远程客户端必须用口令文件认证（`REMOTE_LOGIN_PASSWORDFILE` 相关配置）。
5. **客户端与服务端版本**：高版本客户端通常可连低版本服务端，反向连接不保证可行，以官方兼容矩阵为准。
6. **字符集与中文乱码**：输出中文乱码多与客户端 `NLS_LANG`、终端编码有关，与登录本身无关；先确认 `select * from nls_database_parameters` 中的字符集，再设对应 `NLS_LANG`。
7. **不要用 root 直接跑 sqlplus**：普通用户身份应由具备权限的账号执行，操作系统认证依赖 oracle 用户组环境。

### 三种形态与安全要点速查

```text
日常三件套

  ① 普通用户（最常用）
     sqlplus user/pass@IP:端口/服务名
     例：sqlplus scott/tiger@192.168.8.234:1521/orcl

  ② 管理用户
     sqlplus "sys/pass as sysdba"      ← 远程，必须带身份（双引号可省）
     sqlplus / as sysdba               ← 本机免密，依赖 OS dba 组

  ③ 脚本场景
     sqlplus -S user/pass@tns @脚本.sql
     脚本开头：set pagesize/linesize/feedback + spool
     脚本结尾：spool off + exit（否则批处理会挂住）

密码安全三不要
  ✗ 不要在命令行明文写密码  → 会留在 shell 历史与 ps 进程列表
  ✓ 只写 sqlplus user@别名，让 SQL*Plus 交互式提示输入
  ✓ 或用钱包（Secure External Password Store）等凭据托管方案
  ✗ 不要在脚本、Git 仓库、聊天记录里硬编码口令

引号规则
  密码含空格 / @ / / / # 等特殊字符 → 整串必须加双引号
  Windows cmd 与 bash 引号规则不同 → 报错时优先改成整体加双引号
```

图解说明：

- 三种形态覆盖了 95% 的日常使用：普通用户查数据、管理用户做运维、脚本做自动化，三者的差别只在身份与输出控制。
- 脚本形态里 `exit` 特别关键：SQL*Plus 不加 `exit` 会停在提示符等待输入，批处理里表现为「任务卡住不结束」。
- 密码安全那段是生产环境的硬要求：明文口令不仅进 shell 历史，还会被 `ps` 让同机其他用户看到。
- 引号规则是「看似无关却高频」的坑：密码里一个 `@` 就会让 SQL*Plus 把后半截当成连接标识符解析，报出令人困惑的错误。

## 七、小结

`sqlplus username/password@ip/orcl` 这一行里，`username/password` 决定**认证**，`@ip/orcl` 决定**连到哪台机器的哪个服务**，`as sysdba` 决定**以什么身份**。三者任一出错都会得到一个不同的报错码，而报错码本身就是最好的线索。日常建议记住三件套：

- 普通用户：`sqlplus user/pass@IP:端口/服务名`；
- 管理用户：`sqlplus "sys/pass as sysdba"` 或本机 `sqlplus / as sysdba`；
- 脚本场景：`sqlplus -S user/pass@tns @脚本.sql` 配合 `spool` + `exit`。

把这三种形态与上面的报错速查表配合使用，绝大多数“连不上库”的问题都能在一两分钟内定位。

## 相关笔记

- [oracle-centos6.5_x86_64安装oracle](oracle-centos65-x8664-install.md)
- [oracle-centos6.5安装oracle11g](oracle-centos65-oracle11g-install.md)
- [oracle-centos7.0_x86_64安装oracle](oracle-centos70-x8664-install.md)
- [oracle-导数据操作步骤](oracle-data-import-steps.md)
- [oracle-忘记密码](oracle-forgot-password.md)
