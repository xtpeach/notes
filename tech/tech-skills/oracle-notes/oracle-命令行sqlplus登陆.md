---
title: Oracle<命令行sqlplus登陆>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<命令行sqlplus登陆>

## 一、背景

安装了 Oracle 客户端之后，可以在命令行进行验证是否已经成功安装了 Oracle 客户端；验证之后使用 `sqlplus` 直接登陆到 Oracle 服务端使用命令：

```bash
sqlplus username/password@ip/orcl
sqlplus "sys/password as sysdba"    （英文双引号可有可无）
```

这两行看似简单，背后却牵涉到 Oracle 的**连接解析（connect identifier）**、**认证方式（口令认证 / 操作系统认证）**、**权限身份（SYSOPER / SYSDBA）** 三套机制。本篇把这条命令拆开讲清楚，并补充日常最常用的命令行用法与排错思路。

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

## 七、小结

`sqlplus username/password@ip/orcl` 这一行里，`username/password` 决定**认证**，`@ip/orcl` 决定**连到哪台机器的哪个服务**，`as sysdba` 决定**以什么身份**。三者任一出错都会得到一个不同的报错码，而报错码本身就是最好的线索。日常建议记住三件套：

- 普通用户：`sqlplus user/pass@IP:端口/服务名`；
- 管理用户：`sqlplus "sys/pass as sysdba"` 或本机 `sqlplus / as sysdba`；
- 脚本场景：`sqlplus -S user/pass@tns @脚本.sql` 配合 `spool` + `exit`。

把这三种形态与上面的报错速查表配合使用，绝大多数“连不上库”的问题都能在一两分钟内定位。

## 相关笔记

- [oracle-centos6.5_x86_64安装oracle](oracle-centos6.5_x86_64%E5%AE%89%E8%A3%85oracle.md)
- [oracle-centos6.5安装oracle11g](oracle-centos6.5%E5%AE%89%E8%A3%85oracle11g.md)
- [oracle-centos7.0_x86_64安装oracle](oracle-centos7.0_x86_64%E5%AE%89%E8%A3%85oracle.md)
- [oracle-导数据操作步骤](oracle-%E5%AF%BC%E6%95%B0%E6%8D%AE%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4.md)
- [oracle-忘记密码](oracle-%E5%BF%98%E8%AE%B0%E5%AF%86%E7%A0%81.md)
