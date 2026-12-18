---
title: Linux<安装 Mysql>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<安装 Mysql>

> **一句话**：MySQL 安装本身不难，难在「版本体系差异」（5.5 / 5.7 / 8.0 写法不同）和「远程访问三要素」（防火墙 + 监听地址 + 账号 host 授权）这两个坑。

## 安装路线全景

```mermaid
flowchart TD
    A[检查是否已装<br/>yum list installed MySQL*] --> B{有旧版本或 MariaDB?}
    B -->|有| B1[先卸载清理<br/>rpm -qa 逐个 rpm -e]
    B -->|无| C[yum install mysql<br/>mysql-server mysql-devel]
    B1 --> C
    C --> D[改 /etc/my.cnf<br/>字符集 / 绑定地址]
    D --> E[service 或 systemctl 启动]
    E --> F[首次启动会初始化数据目录<br/>5.7+ 生成临时 root 密码]
    F --> G[设 root 密码<br/>mysqladmin 或 ALTER USER]
    G --> H[设开机自启<br/>chkconfig on / systemctl enable]
    H --> I{需要远程访问?}
    I -->|是| J[放行 3306 + bind-address=0.0.0.0<br/>+ GRANT 授权 + flush privileges]
    I -->|否| K[本机验证即可]
    J --> L[客户端 mysql -h 验证]
    K --> L
```

图解说明：

- 前三步（检查 → 卸载 → 安装）是「环境准备」，任何一步跳过都可能在后面冒出冲突包或端口占用。
- 首次启动是隐藏关卡：5.5 及更早会初始化系统表，5.7+ 还会往错误日志里写一个**临时 root 密码**，不 grep 出来就登不进去。
- 远程访问是最后也最容易翻车的一环，它需要三个独立条件同时成立（详见第四章的三要素图）。

## 一、背景与适用场景

MySQL 是最常用的开源关系型数据库（RDBMS），在 Linux 上安装它是后端开发与运维的基本功。原笔记记录的是 **CentOS 6 时代 + yum 仓库自带的 MySQL 5.1/5.5** 的安装流程，因此里面的包名（`mysql`、`mysql-server`、`mysql-devel`）、启动方式（`service mysqld start`、`chkconfig`）、字符集配置项（`default-character-set=utf8`）都属于旧版本体系。

本笔记在**完整保留原笔记所有命令与要点**的前提下，补齐原理、每个步骤的输出说明、常见问题，并额外标注 MySQL 5.7/8.0 与 MariaDB 的差异（**具体以所用版本为准**）。

先说结论式的路线图：检查是否已装 → 安装服务端/客户端 → 启动并设开机自启 → 设置 root 密码 → 改字符集 → 开放端口/授权远程访问 → 验证。卸载则反向操作。

## 二、核心概念

### 2.1 包名与组件

| 包名（旧体系） | 作用 |
| --- | --- |
| `mysql` | 客户端，提供 `mysql` 命令行工具 |
| `mysql-server` | 服务端，提供 `mysqld` 守护进程 |
| `mysql-devel` | 开发头文件与库，C/C++ 编译 MySQL 驱动时需要 |
| `mysql-libs` | 运行库，PHP/Python 等依赖 |
| `mysql-connector-*` | 各类语言的连接驱动 |

注意：**新版本体系不同**。MySQL 5.7+ 官方提供 `mysql-community-server`、`mysql-community-client`（5.7.5 起有 `mysql-community-libs`）；CentOS 7/8 自带仓库里默认是 **MariaDB**（`mariadb-server`、`mariadb`），需要先卸载 MariaDB 再装 MySQL，否则会冲突。

```bash
# CentOS 7+ 上若要装官方 MySQL，先清理 MariaDB
rpm -qa | grep -i mariadb
yum -y remove mariadb-libs mariadb-server
```

### 2.1.1 包之间的关系

```text
                ┌──────────────────────────────────────┐
                │            应用程序 / 驱动            │
                │  PHP / Python / Java (mysql-connector)│
                └───────────────┬──────────────────────┘
                                │ 依赖运行库
                        ┌───────▼────────┐
                        │   mysql-libs   │  运行库（libmysqlclient）
                        └───────┬────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
┌───────▼────────┐    ┌─────────▼─────────┐   ┌─────────▼────────┐
│     mysql      │    │   mysql-server    │   │   mysql-devel    │
│  客户端命令     │    │  mysqld 守护进程   │   │  头文件 + 库      │
│  mysql / mysqldump│  │  监听 3306        │   │  编译驱动时需要   │
└────────────────┘    └───────────────────┘   └──────────────────┘
```

图解说明：

- `mysql-server` 是唯一「跑起来占端口」的包；`mysql` 只是命令行客户端，`mysql-devel` 只有编译时才用得上。
- `mysql-libs` 是被上面三者共同依赖的运行库，也是卸载时最容易把别的软件（PHP、Python 驱动）一起带走的一个。
- CentOS 7+ 仓库里这些包名对应的其实是 MariaDB，两者二进制名相同（`mysqld`、`mysql`），所以混装冲突才特别隐蔽。

### 2.2 安装方式对比

| 方式 | 特点 | 适用 |
| --- | --- | --- |
| `yum`/`dnf` 仓库 | 最简单，依赖自动解决，版本偏旧 | 学习、测试 |
| 官方 yum 源（`mysql-community-*`） | 可选版本，较新，需先下载 `mysql57-community-release` / `mysql80-community-release` 包 | 生产 |
| 源码编译 | 完全可控，耗时长（数十分钟到数小时） | 特殊定制 |
| 二进制 tar 包（generic） | 解压即用，需手工初始化 | 无包管理器环境 |
| Docker | 隔离、快速销毁 | 本地开发 |

原笔记使用的是第一种。

### 2.3 字符集与排序规则

原笔记提到在 `/etc/my.cnf` 中加 `default-character-set=utf8`，这属于 MySQL 5.1/5.5 的老写法（旧版本内部 `utf8` 实为 `utf8mb3`，最多 3 字节，无法存 emoji 和部分生僻字）。

现代推荐：

- 服务端配置：`character-set-server=utf8mb4` + `collation-server=utf8mb4_general_ci`（或 `utf8mb4_unicode_ci`）；
- 客户端连接：`default-character-set=utf8mb4`（写在 `[client]` 段）。
- **配置文件分节**：服务端项必须放在 `[mysqld]` 段，写在 `[client]` 段对服务端无效，这是最常见的踩坑点。

### 2.3.1 乱码的三层：哪一层错就改哪一层

```mermaid
flowchart LR
    A[客户端连接<br/>SET NAMES / --default-character-set] --> B[服务端<br/>character-set-server]
    B --> C[库 / 表<br/>DEFAULT CHARSET]
    C --> D[存储的字节]
    D --> E[读出来显示]
    E -.->|任一层不一致| F[乱码 / 问号 / 截断]
    A -.->|三处都是 utf8mb4| G[中文与 emoji 正常]
```

图解说明：

- 乱码永远是「链路某一层编码不一致」，不是 MySQL 的 bug；排查顺序按数据流方向走：连接 → 服务端变量 → 库表定义。
- 只改 `my.cnf` 不会改动**已经建好的库和表**，它们保留创建时的 CHARSET，必须 `ALTER DATABASE/TABLE` 才会变。
- `utf8`（实为 utf8mb3）与 `utf8mb4` 混用时，emoji 与部分生僻字会直接报 `Incorrect string value`，这是最典型的症状。

## 三、详细步骤（保留原笔记全部命令）

### 步骤 1：检查是否已安装

```bash
# 原笔记命令
yum list installed MySQL*
rpm -qa | grep mysql*

# 查看仓库里有哪些 mysql 相关包
yum list mysql*
```

- `yum list installed <通配符>`：列出已安装的包；无输出说明没装过。
- `rpm -qa | grep mysql*`：直接查 rpm 数据库。注意 `grep mysql*` 中 `*` 在正则里是「前一个字符重复 0 次或多次」，等价于 `grep mysq`，所以 `mysql-libs`、`mysqld` 都能匹配到，但也会误匹配 `mysq` 之类；更严谨的写法是 `rpm -qa | grep -i '^mysql'`。
- 若查到已安装（例如 `mysql-libs-5.1.73-8.el6.x86_64`），说明系统里已有相关组件，可能与新装版本冲突，需先卸载。

### 步骤 2：安装

```bash
# 安装客户端
yum install mysql

# 安装服务器端与开发包（原笔记把两条命令写在一行了，实际应分两次执行或用空格分隔）
yum install mysql-server
yum install mysql-devel
```

安装过程会打印依赖解析与下载进度，最后出现 `Complete!` 表示成功。

### 步骤 3：配置字符集

原笔记：在配置文件 `/etc/my.cnf` 中加入 `default-character-set=utf8`。

```bash
# 先备份
cp /etc/my.cnf /etc/my.cnf.bak
vi /etc/my.cnf
```

旧版本（MySQL 5.1/5.5）写法：

```ini
[mysqld]
default-character-set=utf8

[client]
default-character-set=utf8
```

新版本（5.7+/8.0）推荐写法：

```ini
[mysqld]
character-set-server=utf8mb4
collation-server=utf8mb4_general_ci
# MySQL 8 默认证证插件为 caching_sha2_password，老客户端连不上时可显式指定（按需，以版本为准）
# default_authentication_plugin=mysql_native_password

[client]
default-character-set=utf8mb4
```

> 注意：`/etc/my.cnf` 之外，还可能有 `/etc/my.cnf.d/*.cnf`（CentOS/RHEL 常见）会被加载；MySQL 8 官方包默认主配置可能是 `/etc/my.cnf` + `!includedir /etc/my.cnf.d`。**以具体发行版与版本为准**，可用 `mysqld --verbose --help | grep -A1 'Default options'` 查看实际加载的文件顺序。

### 步骤 4：启动与停止

```bash
# 原笔记命令（旧体系）
service mysqld start
# 或
/etc/init.d/mysqld start

# systemd 体系（CentOS 7+）
systemctl start mysqld
systemctl status mysqld
systemctl restart mysqld
```

首次启动通常会初始化数据目录并提示：

```text
Initializing MySQL database:  Installing MySQL system tables...
OK
Starting mysqld:                                           [  OK  ]
```

MySQL 5.7+ 首次启动会为 root 生成**临时密码**，写在错误日志里：

```bash
grep 'temporary password' /var/log/mysqld.log
# 输出示例：A temporary password is generated for root@localhost: xxxxxxxx
```

### 步骤 5：设置开机自启

```bash
# 原笔记命令（SysVinit 体系）
chkconfig --add mysqld
chkconfig mysqld on
chkconfig --list | grep mysql*
# 典型输出：
# mysqld   0:关闭  1:关闭  2:启用  3:启用  4:启用  5:启用  6:关闭

# systemd 体系（CentOS 7+）
systemctl enable mysqld
systemctl is-enabled mysqld        # 输出 enabled
```

`chkconfig --list` 中 0~6 是 SysVinit 的运行级别（runlevel）：0 关机、1 单用户、2 无网络多用户、3 有网络多用户（服务器常用）、4 保留、5 图形界面、6 重启。「关闭/启用」表示该级别下服务是否自动启动。

### 步骤 6：停止服务

```bash
# 原笔记命令
service mysqld stop
# systemd 体系
systemctl stop mysqld
```

### 步骤 7：创建 root 管理员并登录

```bash
# 原笔记命令：给 root 设置密码
mysqladmin -u root password 123456

# 登录
mysql -u root -p
# 回车后提示 Enter password: 输入密码（不回显）
```

登录成功后会看到：

```text
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 3
Server version: 5.5.62 MySQL Community Server (GPL)

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>
```

> 安全提醒：原笔记示例密码 `123456` 仅用于演示。生产环境请用强密码，且**不要把密码写在命令行参数里**（`mysql -uroot -p123456` 会被 `ps` 看到并记入 shell 历史）。交互式 `-p`（后面不带空格和密码）更安全。

### 步骤 8：忘记 root 密码怎么办

原笔记给出的旧版流程（完整保留）：

```bash
# 1) 停止服务
service mysqld stop

# 2) 以跳过权限表的方式启动
mysqld_safe --user=root --skip-grant-tables

# 这一步骤执行的时候不会出现新的命令行，你需要重新打开一个窗口执行下面的命令

# 3) 新窗口中免密登录
mysql -u root

# 4) 改密码
use mysql;
update user set password=password("123456") where user="root";
flush privileges;
```

逐条说明与**版本差异（重要）**：

- `mysqld_safe` 是旧版本的服务启动包装脚本，会在 `mysqld` 崩溃时自动重启。MySQL 5.7 起仍存在，**MySQL 8.0 起已废弃**（官方建议直接用 `mysqld`）。systemd 体系下应改为 `systemctl stop mysqld` 后手工启动，或用 `systemctl set-environment MYSQLD_OPTS="--skip-grant-tables"` 再启动。**以具体版本为准**。
- `--skip-grant-tables`：跳过权限表校验，此时任何人都能免密以任意身份登录，因此**必须同时断开网络**（加 `--skip-networking`），否则是严重安全漏洞。
- `update user set password=password("...")` 只适用于 MySQL 5.6 及更早。**MySQL 5.7 起 `mysql.user` 表中的 `password` 字段被 `authentication_string` 取代，`password()` 函数被废弃；MySQL 8.0 已彻底移除**。对应的新写法是：

```sql
-- MySQL 5.7（仍可用 password()，但已弃用）
UPDATE mysql.user SET authentication_string=PASSWORD('新密码') WHERE User='root';
FLUSH PRIVILEGES;

-- MySQL 5.7.6+ / 8.0 推荐
ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码';
FLUSH PRIVILEGES;
```

- `flush privileges;` 必须执行：让权限表变更立即生效（否则新密码在下次重载权限表前不生效）。
- 修改完毕后，停掉 `mysqld_safe`/`mysqld`，正常启动服务。

### 步骤 8.1 找回密码的流程与风险点

```mermaid
stateDiagram-v2
    [*] --> 正常运行
    正常运行 --> 跳过权限表: 停服务 + mysqld_safe --skip-grant-tables<br/>（务必同时 --skip-networking）
    跳过权限表 --> 免密登录: 新开终端 mysql -u root
    免密登录 --> 改密码: UPDATE user / ALTER USER
    改密码 --> 刷新权限: FLUSH PRIVILEGES
    刷新权限 --> 恢复正常: 停掉 mysqld_safe → 正常启动服务
    恢复正常 --> [*]
    跳过权限表 --> 危险窗口: 期间任何人可免密以任意身份登录
    危险窗口 --> 恢复正常
```

图解说明：

- 这条链上最危险的是「跳过权限表」这一段：它把整个实例变成无认证状态，所以必须断网或加 `--skip-networking`，并且用完立刻退出。
- `FLUSH PRIVILEGES` 不能省：权限表改完后需要显式重载，否则新密码在下次重载前不生效（这是「明明改了还是登不进」的常见原因）。
- 版本分叉在「改密码」这一步：5.6 及更早用 `password()` + `password` 字段，5.7 换成 `authentication_string`，8.0 只能 `ALTER USER`。

## 四、远程访问：开放端口与授权

原笔记第 4 条与第 7 条都在讲远程访问，这里合并展开。

### 4.1 开放防火墙端口

```bash
# 旧体系（iptables）
iptables -I INPUT -p tcp --dport 3306 -j ACCEPT
service iptables save

# firewalld（CentOS 7+）
firewall-cmd --permanent --add-port=3306/tcp
firewall-cmd --reload
```

### 4.2 确认 MySQL 监听了外部地址

```bash
ss -lntp | grep 3306
# 期望：LISTEN 0 128 0.0.0.0:3306
# 若显示 127.0.0.1:3306，则只能本机访问，需在 my.cnf 的 [mysqld] 段设置 bind-address=0.0.0.0 并重启
```

### 4.3 两种授权方式

原笔记明确指出：**下面两步都需要执行——第 1 步只修改了用户（host），第 2 步才是真正授权**。

**方式一：改表法**（原笔记）

> 可能是你的帐号不允许从远程登录，只能在 localhost。只要在 localhost 的那台电脑登入 MySQL 后，更改 `mysql` 数据库里的 `user` 表里的 `host` 项，从 `localhost` 改成 `%`。

```sql
mysql -u root -pvmware;

mysql> use mysql;
mysql> update user set host = '%' where user = 'root';
mysql> select host, user from user;
```

说明：

- `host` 字段决定「哪些主机可以用该账号连接」。`localhost` 仅本机；`%` 表示任意主机；也可以写具体 IP 或网段（5.7+ 支持 `192.168.1.%` 形式，**以版本为准**）。
- **改表法有隐患**：直接把 `root@localhost` 改成 `root@%` 会让 root 可从全网登录，且 `mysql.user` 表中还保留着大量 `root@'::1'` 等条目，容易造成权限混乱。**推荐使用下面的授权法**。
- `-pvmware` 表示密码为 `vmware`（`-p` 后紧跟密码，无空格）。语法上没问题，但**不安全**，见步骤 7 的提醒。

**方式二：授权法**（原笔记）

```sql
-- 想让 myuser 使用 mypassword 从任何主机连接到 MySQL 服务器
GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'%' IDENTIFIED BY 'mypassword' WITH GRANT OPTION;

-- 想让 myuser 只能从 192.168.1.3 这台主机连接
GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'192.168.1.3' IDENTIFIED BY 'mypassword' WITH GRANT OPTION;

-- 【下面这一句一定要执行，否则还是无法登录】
mysql> flush privileges;
```

语法说明：

- `ALL PRIVILEGES`：所有权限，也可写具体权限（`SELECT,INSERT,UPDATE,DELETE` 等）。
- `ON *.*`：数据库.表，`*.*` 表示所有库所有表；可细化为 `mydb.*`。
- `TO 'myuser'@'主机'`：账号与来源主机组成一个「用户身份」，**用户身份 = 用户名 + host**，`'myuser'@'%'` 与 `'myuser'@'localhost'` 是两个不同账号。
- `IDENTIFIED BY '密码'`：同时设置密码（旧版语法，**MySQL 8.0 已移除该语法中在 GRANT 内设置密码的能力**，8.0 需先 `CREATE USER ... IDENTIFIED BY ...` 再 `GRANT`）。
- `WITH GRANT OPTION`：允许该用户把自身权限再授予他人。

MySQL 8.0 等价写法：

```sql
-- 1) 先建用户并设密码
CREATE USER 'myuser'@'%' IDENTIFIED BY 'mypassword';
-- 2) 再单独授权（ON *.* 只出现一次）
GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'%' WITH GRANT OPTION;
-- 3) 刷新权限
FLUSH PRIVILEGES;
```

如果用户无法从**本地**登录，原笔记给出的补救：

```sql
GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost.localdomain' IDENTIFIED BY '123456' WITH GRANT OPTION;
flush privileges;
```

解释：某些 Linux 主机的主机名是 `localhost.localdomain`，MySQL 在通过 socket 连接时会用主机名匹配，导致 `root@localhost` 匹配不上。补一条 `root@'localhost.localdomain'` 记录即可。**更稳妥的做法是统一用 `'root'@'localhost'`**，并检查 `SELECT host, user FROM mysql.user;` 中实际存在哪些条目。

### 4.4 权限最小化建议

`GRANT ALL PRIVILEGES ON *.* ... WITH GRANT OPTION` 等于给了完整 DBA 权限，测试环境无所谓，生产环境应遵循最小权限原则：

```sql
-- 只给某个库的全部权限，且不能转授权
GRANT ALL PRIVILEGES ON `mydb`.* TO 'app'@'192.168.1.%' IDENTIFIED BY '强密码';

-- 只给只读权限
GRANT SELECT ON `mydb`.* TO 'reader'@'%' IDENTIFIED BY '强密码';

-- 查看某个账号的权限
SHOW GRANTS FOR 'app'@'192.168.1.%';

-- 回收权限
REVOKE ALL PRIVILEGES ON `mydb`.* FROM 'app'@'192.168.1.%';
```

### 4.5 远程访问三要素：三层关卡缺一不可

```mermaid
sequenceDiagram
    participant C as 客户端 Navicat
    participant F as 主机防火墙<br/>iptables / firewalld
    participant S as mysqld<br/>bind-address
    participant A as 权限表<br/>mysql.user host
    C->>F: 连接 目标IP:3306
    alt 防火墙未放行 3306
        F-->>C: 丢包 → Connection timed out
    else 已放行
        F->>S: 转交到本机 3306
        alt bind-address=127.0.0.1
            S-->>C: 只有本机能连 → 仍不通
        else 0.0.0.0 且已监听
            S->>A: 用 'user'@'来源host' 匹配账号
            alt host 不是 % 或来源 IP
                A-->>C: Access denied for user
            else 匹配成功
                A-->>C: 登录成功，可执行 SQL
            end
        end
    end
```

图解说明：

- 三道关卡是**串联**的，任何一道不过都表现为「连不上」，所以排查必须按防火墙 → 监听地址 → 账号 host 的顺序逐层验证。
- 报错的形态能直接区分卡在哪一层：`timed out` 多半是防火墙丢包，`Access denied` 说明网络通了但账号 host 不匹配。
- 授权改完必须 `flush privileges`；另外「用户身份 = 用户名 + host」，`'u'@'localhost'` 和 `'u'@'%'` 是两个不同账号，这是最容易混淆的一点。

## 五、Linux MySQL 的几个重要目录（原笔记第 5 条）

原笔记记录（旧版 rpm 包布局）：

| 用途 | 路径 |
| --- | --- |
| 数据库目录（数据文件） | `/var/lib/mysql/` |
| 配置文件（`mysql.server` 命令及配置文件） | `/usr/share/mysql` |
| 相关命令（`mysqladmin`、`mysqldump` 等） | `/usr/bin` |
| 启动脚本 | `/etc/rc.d/init.d/` |

补充说明：

- `/var/lib/mysql/` 下每个数据库是一个同名目录，InnoDB 表现为 `ibdata1`（共享表空间）、`ib_logfile0/1`（重做日志）以及 `*.ibd`（独立表空间）；MyISAM 则是 `*.frm`（表结构）、`*.MYD`（数据）、`*.MYI`（索引）。**数据目录是备份与迁移的重点**。
- `/usr/share/mysql` 里还有字符集文件、错误信息文件、初始化 SQL（如 `mysql_system_tables.sql`）。
- **MySQL 5.7/8.0 的布局不同**：启动脚本改为 systemd 单元 `/usr/lib/systemd/system/mysqld.service`，可执行文件在 `/usr/sbin/mysqld`，配置在 `/etc/my.cnf` 与 `/etc/my.cnf.d/`，默认数据目录仍为 `/var/lib/mysql`。**以具体版本为准**。

### 5.1 数据目录内部长什么样

```text
/var/lib/mysql/                     ← 数据目录（备份与迁移的重点）
├── mysql/                          系统库：user / db / tables_priv 等权限表
│   ├── user.frm / user.MYD / user.MYI   （MyISAM 时代的三件套）
├── mydb/                           每个数据库一个同名目录
│   ├── t_order.frm                 表结构定义
│   ├── t_order.ibd                 InnoDB 独立表空间（数据 + 索引）
│   └── db.opt                      库的字符集与排序规则
├── ibdata1                         InnoDB 共享表空间（老版本数据字典也在此）
├── ib_logfile0 / ib_logfile1       InnoDB 重做日志（redo log）
├── mysql.sock                      本机连接用的 Unix socket
└── ib_buffer_pool / auto.cnf       缓冲池信息、实例 UUID

/etc/my.cnf  +  /etc/my.cnf.d/*.cnf  ← 配置（注意分节与 !includedir）
/usr/bin/    mysql / mysqladmin / mysqldump
/usr/sbin/   mysqld（5.7/8.0）
/var/log/mysqld.log                 ← 错误日志，临时密码也在这里
```

图解说明：

- 备份的核心对象就是 `/var/lib/mysql` 整个目录，但**在线直接 cp 目录并不安全**（有写入时可能拷到不一致状态），逻辑备份用 `mysqldump`、物理备份用 XtraBackup。
- `mysql.sock` 决定了「本机怎么连」；报 `Can't connect through socket` 时，先看服务是否启动，再看配置里的 socket 路径是否与实际文件一致。
- `.frm/.MYD/.MYI`（MyISAM）与 `.ibd`（InnoDB）是两套存储引擎的产物，混着出现很正常，迁移时要连同引擎一起考虑。

## 六、卸载 MySQL（原笔记第 6 条）

```bash
# 1) 用 yum 卸载所有 mysql 相关包
yum -y remove mysql*

# 2) 把数据目录下的文件都删干净
rm -rf /var/lib/mysql/*

# 3) 最后再重新执行上面的安装步骤
```

注意事项：

- `yum -y remove mysql*` 中的 `*` 是 shell 通配符，会被展开成当前目录下以 `mysql` 开头的文件；**如果没有匹配文件，通配符会原样传给 yum**，yum 自身也支持 glob 匹配包名，所以通常能正常工作，但更稳妥的写法是先用 `rpm -qa | grep -i mysql` 列出包名再逐个 `rpm -e --nodeps` 或 `yum remove`。
- `rm -rf /var/lib/mysql/*` 是**不可逆删除**，执行前务必确认数据已备份（`mysqldump -uroot -p --all-databases > all.sql`）且确实要重装。
- 新版本（5.7+/8.0）卸载后 `/var/lib/mysql` 可能还残留配置文件、socket 文件 `/var/lib/mysql/mysql.sock`、以及 systemd 的 `/var/lib/mysql-files` 目录，同样需要手工清理。
- MySQL 8.0 若用 `dnf remove mysql-community-server`，数据目录默认保留。

## 七、常见问题与注意事项

```mermaid
flowchart TD
    A[MySQL 出问题] --> B{能连上吗?}
    B -->|连不上| C{报错是什么?}
    C -->|Can't connect through socket| C1[服务没启动 / socket 路径不一致<br/>/var/lib/mysql 权限不对]
    C -->|Connection timed out| C2[防火墙或安全组拦了 3306]
    C -->|Connection refused| C3[端口没有服务在听<br/>ss -lntp 确认]
    B -->|能连但被拒| D[Access denied]
    D --> D1[密码错 / host 不匹配<br/>SELECT host,user FROM mysql.user]
    D --> D2[5.7+ 字段名变成 authentication_string]
    B -->|能连但数据不对| E{现象}
    E -->|中文乱码| E1[连接 / 服务端 / 库表 三层编码不一致]
    E -->|my.cnf 不生效| E2[写错分节 / 被 includedir 覆盖 / 没重启]
    E -->|认证插件报错| E3[8.0 caching_sha2_password<br/>老客户端不兼容]
    E -->|启动失败| E4[数据目录属主不对<br/>chown -R mysql:mysql]
```

图解说明：

- 「连不上 / 被拒 / 数据不对」三分法能把 10 类问题快速归位，避免在配置里乱改。
- `timeout` 与 `refused` 的区别是关键分叉点：前者是被丢包（网络或防火墙），后者是到达了主机但端口没服务。
- 「改了不生效」类问题几乎都是配置加载顺序或分节问题，用 `SHOW VARIABLES` 看运行时实际值比看文件更可靠。



1. **`Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock'`**。原因：服务没启动、socket 路径与配置不一致、或数据目录权限不对。排查：`systemctl status mysqld`、`ls -l /var/lib/mysql/mysql.sock`、看错误日志 `/var/log/mysqld.log`。
2. **`Access denied for user 'root'@'localhost'`**。密码错、账号 host 不匹配、或账号被锁定。`SELECT host, user, authentication_string FROM mysql.user;` 确认；注意 5.7+ 的字段名变化。
3. **远程连不上**。按顺序排查：服务是否启动 → `ss -lntp` 是否监听 `0.0.0.0:3306` → 防火墙/安全组是否放行 → 用户 host 是否为 `%` 或对应 IP → 授权后是否 `flush privileges`。**用 `mysql -h 目标IP -P 3306 -u user -p` 在客户端侧验证**。
4. **MySQL 8.0 客户端报 `Authentication plugin 'caching_sha2_password' cannot be loaded`**。8.0 默认认证插件与老客户端不兼容。解决：升级客户端/驱动，或把账号改为 `mysql_native_password`（`ALTER USER 'u'@'%' IDENTIFIED WITH mysql_native_password BY '密码';`）。
5. **中文乱码**。检查三层：配置文件 `character-set-server`、库的 `DEFAULT CHARSET`、连接的 `SET NAMES utf8mb4`；用 `SHOW VARIABLES LIKE 'character_set%';` 与 `SHOW CREATE DATABASE dbname;` 确认。
6. **`my.cnf` 改了不生效**。项写错分节（服务端项写在 `[client]`）、被 `!includedir` 引入的文件覆盖、或服务没重启。`SHOW VARIABLES LIKE 'character_set_server';` 可验证运行时实际值。
7. **数据目录权限错误导致启动失败**。`chown -R mysql:mysql /var/lib/mysql`，并确保 SELinux 不阻止（`getenforce`）。
8. **不要用 `skip-grant-tables` 长期开着**。它让任何人免密登录，务必在改完密码后立即恢复正常启动。
9. **不要随意 `rm -rf /var/lib/mysql`**。这是生产数据，删除前必须备份并二次确认。
10. **版本差异再强调一次**：`password()` 函数、`mysql.user.password` 字段、`GRANT ... IDENTIFIED BY`、`mysqld_safe`、SysVinit 的 `service/chkconfig`，这些在 MySQL 5.7/8.0 上**部分或全部已废弃/移除**。执行前先 `mysql --version` / `mysqld --version` 确认版本。

## 八、备份、验证与日常维护

### 8.1 安装完成后的验证

```bash
# 1) 服务与自启状态
systemctl is-active mysqld
systemctl is-enabled mysqld

# 2) 端口与监听地址
ss -lntp | grep 3306

# 3) 登录并核对版本、字符集
mysql -u root -p -e "SELECT VERSION();"
mysql -u root -p -e "SHOW VARIABLES LIKE 'character_set%';"

# 4) 从另一台机器验证远程连接
mysql -h 192.168.145.160 -P 3306 -u myuser -p -e "SELECT NOW();"
```

### 8.2 备份与恢复

```bash
# 备份全部数据库（含存储过程、触发器、事件）
mysqldump -u root -p --all-databases --routines --triggers --events --single-transaction > all_$(date +%F).sql

# 备份单个库
mysqldump -u root -p mydb > mydb_$(date +%F).sql

# 只备份表结构
mysqldump -u root -p --no-data mydb > mydb_schema.sql

# 恢复（注意：恢复时目标库需已存在，字符集要与备份时一致）
mysql -u root -p < all_2024-01-08.sql
mysql -u root -p mydb < mydb_2024-01-08.sql
```

要点：

- `--single-transaction` 让 InnoDB 导出在一致性快照中进行，不锁表、**不阻塞线上业务**；MyISAM 无法获得该保证。
- 备份文件是纯文本 SQL，可以用 `less`、`grep` 抽查；大库建议再压缩 `gzip`。
- 备份必须**定期做恢复演练**：没有验证过恢复的备份等于没有备份。
- 大数据量时可考虑物理备份工具（如 Percona XtraBackup）或主从复制做高可用，**工具选择以具体版本与业务为准**。

### 8.3 日常巡检项

```sql
-- 当前连接数与最大连接数
SHOW STATUS LIKE 'Threads_connected';
SHOW VARIABLES LIKE 'max_connections';

-- 慢查询情况（需开启慢日志）
SHOW VARIABLES LIKE 'slow_query_log%';

-- 各库占用空间
SELECT table_schema AS '库名',
       ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS '大小(MB)'
FROM information_schema.TABLES GROUP BY table_schema ORDER BY SUM(data_length + index_length) DESC;

-- 当前正在执行的语句
SHOW PROCESSLIST;
```

## 九、安装与配置检查清单

- [ ] 已确认发行版与 MySQL 版本（`cat /etc/os-release`、`mysql --version`）
- [ ] 已清理可能冲突的 MariaDB（CentOS 7+）
- [ ] 已设置 root 强密码，且未把密码写进命令行/脚本/历史
- [ ] 已在 `my.cnf` 正确分节配置 `character-set-server=utf8mb4`
- [ ] 已设置开机自启并重启验证（`systemctl is-enabled mysqld`）
- [ ] 远程访问三要素齐备：防火墙放行、监听 `0.0.0.0`、账号 host 授权 + `flush privileges`
- [ ] 已按最小权限原则收敛远程账号（避免 `root@'%'` + `WITH GRANT OPTION`）
- [ ] 已配置数据备份计划并做过一次恢复演练
- [ ] 卸载/重装前已备份数据，且确认 `/var/lib/mysql` 可删
- [ ] 已在变更单记录版本、配置差异与回滚方式

## 十、小结

- 旧体系（CentOS 6 + MySQL 5.x）流程：`yum list installed` 检查 → `yum install mysql / mysql-server / mysql-devel` → `my.cnf` 设字符集 → `service mysqld start` → `chkconfig --add mysqld && chkconfig mysqld on` → `mysqladmin -u root password` → `mysql -u root -p` 登录。
- 远程访问三要素：**防火墙放行 3306 + 监听 0.0.0.0 + 用户授权（host 为 `%` 或指定 IP）**，授权后必须 `flush privileges`。
- 忘记密码用 `--skip-grant-tables` 绕过权限表，新窗口登录后改密码；5.7+/8.0 需改用 `authentication_string` / `ALTER USER`。
- 重要目录：数据 `/var/lib/mysql`、配置 `/usr/share/mysql` 与 `/etc/my.cnf`、命令 `/usr/bin`、启动脚本 `/etc/rc.d/init.d`（新版本为 systemd 单元）。
- 卸载：`yum -y remove mysql*` + 清空 `/var/lib/mysql`，**操作不可逆，务必先备份**。
- 上述命令多数为旧版本写法，在 MySQL 5.7/8.0、CentOS 7+、MariaDB 上需要相应替换，**以具体版本为准**。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
