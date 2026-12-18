---
title: Oracle<Centos6.5安装oracle11g>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<Centos6.5安装oracle11g>

> **一句话**：Oracle 11g 在 CentOS 上装不装得上，七成取决于**主机名与 /etc/hosts**、**用户组与目录权限**、**内核参数与资源限制**这三件事；装完之后连不上，则按「主机名 → listener.ora/tnsnames.ora → 监听器 → 1521 端口」这条链逐环排查。

## 一、这篇笔记要解决什么

这是一份「从零装到能用」的完整实录，路径选择是 **家目录 /home/oracle、软件目录 /home/oracle/app**，并且把重点放在**装完之后马上会遇到的排错与运维操作**上：主机映射、TNS 配置、`netca` 崩溃、1521 端口不通、建表空间与用户。与另一篇「/opt/oracle + FTP 传包」的记录相比，本篇更偏「问题驱动」。

先列三条最容易被忽略、却直接决定成败的前置条件：

### 1.0 安装链路全景

```mermaid
flowchart TD
    A[定主机名 + 写 /etc/hosts] --> B[装依赖包 yum]
    B --> C[建 oinstall / dba 组与 oracle 用户]
    C --> D[改 limits.conf + pam.d/login]
    D --> E[改 sysctl.conf 并 sysctl -p]
    E --> F[建目录 + chown oracle:oinstall]
    F --> G[配 .bash_profile 环境变量]
    G --> H[关防火墙 + 关 SELinux]
    H --> I[图形环境: GNOME + xrdp]
    I --> J[解压安装包 → ./runInstaller]
    J --> K[补装缺失 rpm]
    K --> L[netca 配置监听]
    L --> M[dbca 建实例]
    M --> N[lsnrctl start + startup]
    N --> O[放通 1521 端口]
    O --> P[客户端连接验证]
    A -.->|跳过会在 netca 处崩溃| L
    L -.->|监听未启动则 dbca 报错| M
```

图解说明：

- 实线是必经步骤，顺序基本不可调换：没有组与用户就没有目录属主，没有目录与环境变量 OUI 就找不到落点，没有监听 dbca 建不了库。
- 虚线标出两条最常见的「前面偷懒、后面爆雷」路径：主机名没定好会一路炸到 `netca`，监听没启动会让 `dbca` 直接失败。
- 整条链的终点不是「装完」，而是**客户端能连上 1521**；端口放通这一步漏了，前面的努力全部体现不出来。

### 1.1 /etc/hosts 必须添加主机映射

格式：`10.0.0.6 xtpeach.home`

```bash
[root@localhost ~]# vi /etc/hosts
10.0.0.6    xtpeach.home
```

（不添加的话就会导致 TNS 解析报错。）原理是：Oracle 的监听器与客户端在解析连接串时依赖操作系统的主机名解析，`hostname` 出来的名字如果在本机 `/etc/hosts`（或 DNS）里查不到，`netca` 会崩溃、`lsnrctl start` 会报 TNS-12545/TNS-12560 之类错误。

### 1.2 tnsnames.ora 需要提前补配置

```text
/home/oracle/app/oracle/product/11.2.0/dbhome_1/network/admin/tnsnames.ora
```

（否则在添加/配置新 Oracle 实例时会报错。）这个文件位于 `$ORACLE_HOME/network/admin`，是**客户端侧**的「连接名 → 连接描述符」映射表；与之相对的是 `listener.ora`，那是**服务端**监听器的配置文件。两者经常被搞混，简单记：**listener.ora 决定服务端听哪个端口、给哪个实例服务；tnsnames.ora 决定客户端用什么名字连上去。**

一个典型的 `tnsnames.ora` 条目长这样：

```text
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 10.0.0.6)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = orcl)
    )
  )
```

### 名字解析与两个 ora 文件的分工

```text
客户端                                            服务端
┌──────────────────────┐                        ┌──────────────────────┐
│ tnsnames.ora         │                        │ listener.ora         │
│  ORCL =              │                        │  LISTENER =          │
│   (DESCRIPTION=      │                        │   (ADDRESS=(PROTOCOL │
│    (ADDRESS=...1521) │                        │    =TCP)(HOST=...)(PORT=1521))│
│    (CONNECT_DATA=    │                        │  SID_LIST_LISTENER = │
│     (SERVICE_NAME=   │                        │   (SID_DESC=(SID_NAME│
│      orcl))))        │                        │    =orcl)(ORACLE_HOME│
│  「名字 → 连接描述符」│                        │    =...)))           │
└──────────┬───────────┘                        │  「听哪个端口、给谁服务」│
           │                                    └──────────▲───────────┘
           │ 1) 取出 HOST/PORT                                  │
           ▼                                                    │ 4) 注册实例
   ┌───────────────┐                                            │
   │ 主机名解析    │─── 2) 查 /etc/hosts 或 DNS ───► IP          │
   │ (getaddrinfo) │─── 3) 解析失败 → netca SIGSEGV /            │
   └───────────────┘        lsnrctl TNS-12545/12560             │
                                                                 │
                                                    ┌────────────┴───────────┐
                                                    │ 实例 orcl（PMON 动态注册）│
                                                    └────────────────────────┘
```

图解说明：

- 一次连接要过两关：**名字解析**（主机名→IP）和**监听注册**（实例是否把自己的服务登记到监听器上）。
- `tnsnames.ora` 是客户端的「电话簿」，`listener.ora` 是服务端的「接线员配置」，两者常被混写——判断依据是文件里写的是 `DESCRIPTION`（客户端）还是 `SID_LIST`（服务端）。
- `netca` 崩溃栈顶的 `snlinGetAddrInfo` 正是图中的第 2 步，它崩在解析主机名而不是 Java 本身，所以修法是改主机名与 `/etc/hosts`，不是重装 JVM。

### 1.3 安装之前先添加依赖包

（直接复制，到主机上运行）

```bash
yum -y install  gcc gcc-c++ make binutilscompat-libstdc++-33 elfutils-libelf elfutils-libelf-devel glibc glibc-commonglibc-devel libaio libaio-devel libgcclibstdc++ libstdc++-devel unixODBC unixODBC-devel
```

> 原文这段包名因为导出格式粘在了一起，实际应为空格分隔的独立包名（`binutils`、`compat-libstdc++-33`、`glibc-common`、`glibc-devel`、`libgcc`、`libstdc++`、`libstdc++-devel` 等）。依赖清单随 Oracle 小版本变化，以对应版本官方安装文档为准。

## 二、安装 Oracle 前准备

### 2.1 创建运行 Oracle 数据库的系统用户和用户组

```bash
[humf@localhost ~]$ su root　　#切换到root
Password:
[root@localhost sonny]# groupadd oinstall　　#创建用户组oinstall
[root@localhost sonny]# groupadd dba　　#创建用户组dba
[root@localhost sonny]# useradd -g oinstall -g dba -m oracle　　#创建oracle用户，并加入到oinstall和dba用户组
[root@localhost sonny]# passwd oracle　　#设置用户oracle的登陆密码，不设置密码，在CentOS的图形登陆界面没法登陆
Changing password for user oracle.
New password: # 密码
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: # 确认密码
passwd: all authentication tokens updated successfully.
[root@localhost sonny]# id oracle # 查看新建的oracle用户
uid=1001(oracle) gid=1002(dba) groups=1002(dba)
```

两点说明：

- 上面 `useradd -g oinstall -g dba` 里的第二个 `-g` 应该是 `-G`（附加组）。写错时 oracle 只会属于一个组，`id` 输出里看不到两个组，**这会导致后续以 SYSDBA 身份操作系统认证失败**。从 `id` 的输出也能印证：只显示了 `gid=1002(dba) groups=1002(dba)`，并没有 oinstall。正确写法是 `useradd -g oinstall -G dba -m oracle`。
- 之所以要设置密码，是因为后面要在图形登录界面用 oracle 账号登录；`BAD PASSWORD` 只是警告，两次输入一致仍然会设置成功。

**（1）创建运行 oracle 数据库的系统用户和用户组**

理论上单例按照需要 3 种用户组，实际只建两个 oinstall 和 dba，后面再安装 oracle 数据库的时候把 OSOPER 组也设置是 dba 组。

a. **oracle 清单组（一般为 oinstall）**

OINSTALL 组的成员被视为 Oracle 软件的“所有者”，拥有对 Oracle 中央清单（oraInventory）的写入权限。在一个 Linux 系统上首次安装 Oracle 软件时，OUI 会创建 `/etc/oraInst.loc` 文件。该文件指定 Oracle 清单组的名称（默认为 oinstall）以及 Oracle 中央清单目录的路径。

b. **数据库管理员（OSDBA，一般为 dba）**

OSDBA 组的成员可通过操作系统身份验证使用 SQL 以 SYSDBA 身份连接到一个 Oracle 实例。该组的成员可执行关键的数据库管理任务，如创建数据库、启动和关闭实例。该组的默认名称为 dba。SYSDBA 系统权限甚至在数据库未打开时也允许访问数据库实例。对此权限的控制完全超出了数据库本身的范围。**不要混淆 SYSDBA 系统权限与数据库角色 DBA。DBA 角色不包括 SYSDBA 或 SYSOPER 系统权限。**

c. **数据库操作员组（OSOPER，一般为 oper）**

OSOPER 组的成员可通过操作系统身份验证使用 SQL 以 SYSOPER 身份连接到一个 Oracle 实例。这个可选组的成员拥有一组有限的数据库管理权限，如管理和运行备份。该组的默认名称为 oper。SYSOPER 系统权限甚至在数据库未打开时也允许访问数据库实例。对此权限的控制完全超出了数据库本身的范围。要使用该组，选择 Advanced 安装类型来安装 Oracle 数据库软件。

#### 组、用户与目录的依赖关系

```text
                 /etc/oraInst.loc
        （OUI 首次安装时生成，记录清单组与清单目录）
                        │
                        ▼
        ┌───────────────────────────────┐
        │ oinstall 组（清单组）          │
        │  · oraInventory 写入权限       │
        │  · 软件目录属主                │
        └───────────────┬───────────────┘
                        │ 主组 -g
                        ▼
        ┌───────────────────────────────┐
        │ oracle 用户                    │
        │  uid=1001  家目录 /home/oracle │
        └───┬───────────────────────┬───┘
            │ 附加组 -G              │ 属主
            ▼                       ▼
   ┌──────────────────┐   ┌──────────────────────────┐
   │ dba 组（OSDBA）   │   │ /home/oracle/app          │
   │  · SYSDBA 认证    │   │  ├─ oracle/product/11.2.0 │
   │  · 建库/启停实例  │   │  │   └─ dbhome_1  ← HOME  │
   │  · ≠ 数据库角色 DBA│   │  └─ oradata      ← 数据文件│
   └──────────────────┘   └──────────────────────────┘
            │
            └─ 写成两个 -g 时 oracle 只属于一个组
               → id 输出缺 oinstall → SYSDBA 认证可能失败
```

图解说明：

- 三个组各管一件事：`oinstall` 管软件与清单、`dba` 管 SYSDBA 操作系统认证、`oper`（可选）管有限的运维权限。
- 原文 `useradd -g oinstall -g dba` 写成两个 `-g`，后一个覆盖前一个，oracle 只落在 `dba` 组里，`id` 输出能直接印证这一点。
- 目录链是 `ORACLE_BASE → ORACLE_HOME → 数据文件目录` 三层，环境变量、OUI 向导默认值、实际落盘路径三者必须逐字一致，否则装完会出现「能连上但工具找不到库」。

### 2.2 修改操作系统核心参数

在 root 用户下执行以下步骤。

**1）修改用户的 SHELL 的限制，修改 /etc/security/limits.conf 文件**

输入命令：`vi /etc/security/limits.conf`，按 `i` 键进入编辑模式，将下列内容加入该文件：

```text
oracle soft nproc 2047
oracle hard nproc 16384
oracle soft nofile 1024
oracle hard nofile 65536
```

编辑完成后按 `Esc` 键，输入“`:wq`”存盘退出。

**2）修改 /etc/pam.d/login 文件**

输入命令：`vi /etc/pam.d/login`，按 `i` 键进入编辑模式，将下列内容加入该文件：

```text
session required /lib/security/pam_limits.so
session required pam_limits.so
```

编辑完成后按 `Esc` 键，输入“`:wq`”存盘退出。

这两行的意义：让 `limits.conf` 的资源上限对通过 login 进来的会话真正生效。注意在 64 位系统上 `pam_limits.so` 的实际路径是 `/lib64/security/pam_limits.so`，写 `/lib/security/...` 那一行在 x86_64 上通常无效（但写了也不报错），因此实际以 `pam_limits.so`（不带路径，由 PAM 自己找）这一行为准。

**3）修改 linux 内核，修改 /etc/sysctl.conf 文件**

输入命令：`vi /etc/sysctl.conf`，按 `i` 键进入编辑模式，将下列内容加入该文件：

```text
fs.file-max = 6815744
fs.aio-max-nr = 1048576
kernel.shmall = 2097152
kernel.shmmax = 2147483648
kernel.shmmni = 4096
kernel.sem = 250 32000 100 128
net.ipv4.ip_local_port_range = 9000 65500
net.core.rmem_default = 4194304
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576
```

编辑完成后按 `Esc` 键，输入“`:wq`”存盘退出。

参数含义速查：

- `fs.file-max`：系统级最大文件句柄数。
- `fs.aio-max-nr`：异步 IO 请求上限，11g 开启 AIO 时必须足够大。
- `kernel.shmall`：共享内存总页数（每页 4K）。
- `kernel.shmmax`：单个共享内存段最大字节数，这里 2G，是 SGA 的上限。
- `kernel.shmmni`：共享内存段数量上限。
- `kernel.sem`：依次为 SEMMSL、SEMMNS、SEMOPM、SEMMNI 四个信号量参数。
- `net.ipv4.ip_local_port_range`：本地可用端口范围。
- `net.core.rmem_*` / `wmem_*`：TCP 收发缓冲区默认值与最大值。

**4）要使 /etc/sysctl.conf 更改立即生效，执行以下命令**

输入：`sysctl -p`，显示如下：

```text
linux:~ # sysctl -p
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.conf.all.rp_filter = 1
fs.file-max = 6815744
fs.aio-max-nr = 1048576
kernel.shmall = 2097152
kernel.shmmax = 2147483648
kernel.shmmni = 4096
kernel.sem = 250 32000 100 128
net.ipv4.ip_local_port_range = 9000 65500
net.core.rmem_default = 4194304
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576
```

#### 三处资源限制各自管什么

```text
                 ┌──────────────────────────────────────┐
                 │            Oracle 实例                 │
                 │  SGA（共享内存段） + 每个会话的后台进程  │
                 └──────────────────────────────────────┘
                    ▲              ▲              ▲
        共享内存上限│              │句柄/进程数   │端口与网络缓冲
                    │              │              │
   ┌────────────────┴───┐  ┌───────┴────────┐  ┌──┴──────────────────┐
   │ /etc/sysctl.conf   │  │ limits.conf    │  │ /etc/sysctl.conf     │
   │  shmall（总页数）   │  │  nproc  进程数  │  │ ip_local_port_range │
   │  shmmax（单段上限） │  │  nofile 句柄数  │  │ rmem_*/wmem_*       │
   │  shmmni（段数量）   │  │  soft/hard      │  │ aio-max-nr          │
   └─────────┬──────────┘  └───────┬────────┘  └──────────┬──────────┘
             │ sysctl -p           │ pam_limits.so         │ sysctl -p
             │ 立即生效            │ 登录时生效           │ 立即生效
             ▼                     ▼                      ▼
        内核全局参数          登录会话资源上限         内核网络/IO 参数

   三者生效方式不同：
     sysctl  → 改完执行 sysctl -p 即可，不需重启
     limits  → 靠 PAM 在「登录时」套用，所以改完要「重新登录」
     SELinux → 改配置文件要「重启」，临时可用 setenforce 0
```

图解说明：

- 三类限制**互相独立**：`sysctl` 管内核全局（共享内存、句柄总数、端口范围），`limits.conf` 管单个登录用户能占多少（进程数、文件句柄）。
- `limits.conf` 必须配合 `pam.d/login` 里的 `pam_limits.so` 才生效，且是登录时套用——改完要**注销重登**，在当前会话里验证只会看到旧值。
- 参数不满足的症状往往不在启动阶段，而是运行期随机报 `ORA-04031`（共享内存不足）、`ORA-00064`（进程数超限）这类间接错误，容易被误判成 SQL 问题。

**5）编辑 /etc/profile**

输入命令：`vi /etc/profile`，按 `i` 键进入编辑模式，将下列内容加入该文件：

```bash
if [ $USER = "oracle" ]; then
  if [ $SHELL = "/bin/ksh" ]; then
    ulimit -p 16384
    ulimit -n 65536
  else
    ulimit -u 16384 -n 65536
  fi
fi
```

编辑完成后按 `Esc` 键，输入“`:wq`”存盘退出。

这段是在登录 shell 里手工再设一次 `ulimit`，与 PAM 的机制重复。保留它能兜底，但要注意别和 limits.conf 冲突（谁小谁生效）。

**6）创建数据库软件目录和数据文件存放目录**

目录的位置，根据自己的情况来定，注意磁盘空间即可。这里我把其放到 oracle 用户下，例如：

```bash
mkdir /home/oracle/app
mkdir /home/oracle/app/oracle
mkdir /home/oracle/app/oradata
mkdir /home/oracle/app/oracle/product
```

**7）更改目录属主为 Oracle 用户所有**

```bash
chown -R oracle:oinstall /home/oracle/app
```

**8）配置 oracle 用户的环境变量**

首先切换到新创建的 oracle 用户下，输入 `su - oracle`，然后直接输入 `vi .bash_profile`，按 `i` 进入编辑模式，增加以下内容：

```bash
export ORACLE_BASE=/home/oracle/app
export ORACLE_HOME=$ORACLE_BASE/oracle/product/11.2.0/dbhome_1
export ORACLE_SID=orcl
export PATH=$PATH:$HOME/bin:$ORACLE_HOME/bin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/usr/lib
```

编辑完成后按 `Esc` 键，输入“`:wq`”存盘退出。

注意本篇的 `ORACLE_HOME` 路径是 `$ORACLE_BASE/oracle/product/...`（中间多一层 `oracle`），这与安装向导里“保持默认目录”的结果要**完全一致**，否则 `sqlplus` 会报 `ORA-12547` 或找不到共享库。`LD_LIBRARY_PATH` 一般不需要手动设（Oracle 自带 `libclntsh.so` 的查找逻辑），但设上也无害。

### 2.3 关闭防火墙

ps：我的云服务器没有防火墙，如果你们有，可以关闭。

```bash
[humf@localhost /]$ su root
Password:
[root@localhost /]# systemctl status firewalld.service　　#查看防火墙状态，运行中
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
   Active: active (running) since Thu 2016-04-07 18:54:29 PDT; 2h 20min ago
 Main PID: 802 (firewalld)
   CGroup: /system.slice/firewalld.service
           └─802 /usr/bin/python -Es /usr/sbin/firewalld --nofork --nopid

Apr 07 18:54:25 localhost.localdomain systemd[1]: Starting firewalld - dynamic firewall daemon.
Apr 07 18:54:29 localhost.localdomain systemd[1]: Started firewalld - dynamic firewall daemon.
[root@localhost /]# systemctl stop firewalld.service　　#关闭防火墙
[root@localhost /]# systemctl status firewalld.service　　#再次查看防火墙状态，发现已关闭
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
   Active: inactive (dead) since Thu 2016-04-07 21:15:34 PDT; 9s ago
 Main PID: 802 (code=exited, status=0/SUCCESS)

Apr 07 18:54:25 localhost.localdomain systemd[1]: Starting firewalld - dynamic firewall daemon.
Apr 07 18:54:29 localhost.localdomain systemd[1]: Started firewalld - dynamic firewall daemon.
Apr 07 21:15:33 localhost systemd[1]: Stopping firewalld - dynamic firewall daemon.
Apr 07 21:15:34 localhost systemd[1]: Stopped firewalld - dynamic firewall daemon.
[root@localhost /]# systemctl disable firewalld.service　　#禁止使用防火墙（重启也是禁止的）
Removed symlink /etc/systemd/system/dbus-org.Fedoraproject.FirewallD1.service.
Removed symlink /etc/systemd/system/basic.target.wants/firewalld.service.
```

--关闭防火墙，CentOS 7.2 默认使用的是 firewall 作为防火墙。

防火墙先禁用，搞好之后再配置，个人虚拟机，要毛线防火墙~~

> 版本提示：标题写的是 CentOS 6.5，但这一段用的是 `systemctl` / `firewalld`，是 CentOS 7 的做法。CentOS 6 上应该用 `service iptables stop` 与 `chkconfig iptables off`。**以实际系统版本为准。**

### 2.4 关闭 SELinux（需重启生效）

```bash
[root@localhost /]# vi /etc/selinux/config
[root@localhost /]# cat /etc/selinux/config
# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=disabled   #此处修改为disabled
# SELINUXTYPE= can take one of three two values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected.
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```

为啥要关闭 SELinux？因为 SELinux 太高深，非专业人士搞不懂~~（更本质的原因：SELinux 强制模式下 Oracle 访问共享内存、某些目录会被拦截，表现为随机性的启动失败。改完配置文件需要**重启**才彻底生效，临时可用 `setenforce 0`。）

## 三、正式 Oracle 的安装过程

**（1）** 当上述系统要求操作全部完成后，注销系统，在图形界面以 Oracle 用户登陆。

### 3.1 用 Windows 远程连接 Oracle 图形界面

PS：对于不会用图形界面的，这边教你怎么用 Windows 远程连接 Oracle 图形界面。

前提：CentOS 已经安装桌面，如果无桌面，请执行（yum 不会的可以百度，这边不赘述了）：

```bash
# yum -y groups install "GNOME Desktop"
# startx
```

配置源：

```bash
# yum install  epel* -y
```

安装 xrdp：

```bash
# yum --enablerepo=epel -y install xrdp
```

启动 xrdp 并设置开机启动：

```bash
# systemctl start xrdp
# systemctl enable xrdp
```

打开 Windows 的远程工具输入服务器 IP，用 Oracle 账户登陆就行。

> 补充：xrdp 默认监听 3389 端口，远程前记得放通该端口；另外 `startx` 只适合已经装了 X 的环境，没有桌面时仍需先装 GNOME。也可以用 Xmanager/VNC 等替代方案。

### 3.2 上传并解压安装包

首先将下载的 Oracle 安装包复制到 linux 中，用 SSH 或其他 FTP 工具拷贝。

打开一个终端，运行 unzip 命令解压 oracle 安装文件，如：

```bash
unzip linux.x64_11gR2_database_1of2.zip
unzip linux.x64_11gR2_database_2of2.zip
```

解压完成后 `cd` 进入其解压后的目录 `database`：

```bash
cd database
```

使用 `ls` 命令可以查看解压后 `database` 所包含的文件，典型内容是 `install/`、`response/`、`stage/`、`runInstaller`、`welcome.html` 等。

**（2）执行安装，输入命令：`./runInstaller`**

（之前已经安装了依赖包，所以这里缺失的包可以忽略。）

装到这一步，可以看到有很多的 rpm 包没有，这里可以通过 yum 安装。我这边的是操作系统：Oracle Linux 7 / CentOS。

The following packages (or later versions) must be installed:

```text
binutils-2.23.52.0.1-12.el7.x86_64
compat-libcap1-1.10-3.el7.x86_64
gcc-4.8.2-3.el7.x86_64
gcc-c++-4.8.2-3.el7.x86_64
glibc-2.17-36.el7.i686
glibc-2.17-36.el7.x86_64
glibc-devel-2.17-36.el7.i686
glibc-devel-2.17-36.el7.x86_64
ksh
libaio-0.3.109-9.el7.i686
libaio-0.3.109-9.el7.x86_64
libaio-devel-0.3.109-9.el7.i686
libaio-devel-0.3.109-9.el7.x86_64
libgcc-4.8.2-3.el7.i686
libgcc-4.8.2-3.el7.x86_64
libstdc++-4.8.2-3.el7.i686
libstdc++-4.8.2-3.el7.x86_64
libstdc++-devel-4.8.2-3.el7.i686
libstdc++-devel-4.8.2-3.el7.x86_64
libXi-1.7.2-1.el7.i686
libXi-1.7.2-1.el7.x86_64
libXtst-1.2.2-1.el7.i686
libXtst-1.2.2-1.el7.x86_64
make-3.82-19.el7.x86_64
sysstat-10.1.5-1.el7.x86_64
```

一个一个的安装，命令也很简单，反正文档要求高版本也可以：

```bash
[humf@localhost data]$ su root
Password:
[root@localhost data]# yum install binutils
# ……（其余包同理，此处省略）
```

一个一个检查 package，在准备阶段中漏掉的，此处再安装。有些系统报错是因为现有的包的版本比检测要高，最后右上角忽略即可。

> 提醒：列表里的 `.i686` 包表示 32 位兼容库，64 位系统上装 32 位库需要系统开启了 multilib（CentOS 7 默认开启）。如果确实装不上且确认不需要，可以选择忽略。

**（3）** 安装过程是一个漫长的过程，中间有几次卡住，没有出现任何画面，屏幕中间有条小线。尝试多次，发现光标在该线上，右键点击 Closed，不知道关闭了啥，又能继续安装了。先装吧，到时有问题看日志。

> 事后看，这通常是弹出了一个被挡在后面的 Java 小窗口（进度/提示框），关掉它流程就继续了。遇到“假死”先别急着 kill，去日志里确认：`$ORACLE_BASE/cfgtoollogs/oui/` 下的 `installActions*.log`、`timeouts.log`，以及 `$ORACLE_HOME/install/` 下的日志。

**（4）配置监听 listener**

```bash
[oracle@localhost ~]$ netca
Oracle Net Services Configuration:
#
# An unexpected error has been detected by HotSpot Virtual Machine:
#
#  SIGSEGV (0xb) at pc=0x00007f69a69fcb9d, pid=8033, tid=140092892297024
#
# Java VM: Java HotSpot(TM) 64-Bit Server VM (1.5.0_17-b03 mixed mode)
# Problematic frame:
# C  [libclntsh.so.11.1+0x62ab9d]  snlinGetAddrInfo+0x1b1
#
# An error report file with more information is saved as hs_err_pid8033.log
#
# If you would like to submit a bug report, please visit:
#   http://java.sun.com/webapps/bugreport/crash.jsp
#
/data/oracle/product/11.2.0/db_1/bin/netca: line 178:  8033 Aborted   (core dumped) $JRE $JRE_OPTIONS -classpath $CLASSPATH oracle.net.ca.NetCA $*
```

**1）执行 netca 报错**

错误原因：安装操作系统时默认主机名 localhost 造成错误。

排查与修复：

```bash
[root@localhost oracle]# cat /etc/sysconfig/network
# Created by anaconda

[root@localhost oracle]# vi /etc/sysconfig/network　　#增加HOSTNAME
[root@localhost oracle]# cat /etc/sysconfig/network
# Created by anaconda
HOSTNAME=odb-sonny

[root@localhost oracle]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

[root@localhost oracle]# vi /etc/hosts　　#增加HOSTNAME
[root@localhost oracle]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4 odb-sonny
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

[root@localhost oracle]# hostname odb-sonny　　#执行
```

解决办法：最后注销当前 oracle 用户，重新登陆即可！！这次发现打开配置界面正常。

> 崩溃点在 `snlinGetAddrInfo`——这是 Oracle 做地址解析的函数，说明问题出在“解析主机名”这一步，而不是 Java 本身。经验：**装 Oracle 前先给主机起个像样的名字并写进 /etc/hosts**，能省掉一大半灵异问题。

#### netca 崩溃的排查路径

```mermaid
flowchart TD
    A[netca 启动即崩溃<br/>SIGSEGV in snlinGetAddrInfo] --> B[看 hs_err_pid 日志的 Problematic frame]
    B --> C{栈顶是什么?}
    C -->|snlinGetAddrInfo| D[主机名解析问题<br/>不是 JVM 问题]
    C -->|其他 .so| E[查缺库 / LD_LIBRARY_PATH / 依赖包]
    D --> F[hostname 看当前主机名]
    F --> G{与 /etc/hosts 一致?}
    G -->|hosts 里没有该名字| H[vi /etc/hosts 补 IP 主机名]
    G -->|一致但仍崩溃| I[ping 主机名 看是否解析到本机]
    I -->|解析失败| H
    I -->|解析到别的 IP| J[改成真实网卡 IP]
    H --> K[vi /etc/sysconfig/network 加 HOSTNAME]
    J --> K
    K --> L[hostname 新名字 使当前会话生效]
    L --> M[注销 oracle 用户并重新登录]
    M --> N[再跑 netca]
    N --> O{正常打开?}
    O -->|是| P[继续配监听]
    O -->|否| Q[检查 DISPLAY / X 授权 / 依赖包]
```

图解说明：

- 判断分支的起点是 `hs_err_pid*.log` 里的 `Problematic frame`：`snlinGetAddrInfo` 直接指向主机名解析，其他 `.so` 则指向缺库或依赖不全，方向完全不同。
- 修完之后必须**注销并重新登录**：环境变量与主机名都在登录时确定，只在当前 shell 里 `hostname` 一下是不够的。
- `ping 主机名` 是最便宜的验证手段——能解析且指向本机真实 IP，才算真的修好。

**（5）创建 Oracle 数据实例 Orcl**

执行 `dbca` 命令，启动 oracle 实例安装界面，剩下的与 Windows 上安装一样，不废话了。

注意：**必须先创建监听，并且监听是启动中，否则报错。**

经过漫长的等待，当看到“Database creation complete”界面，说明 oracle 建库完成。这样 oracle 服务器安装配置基本就完成了。

## 四、安装完成后的关键路径与运维命令

### 4.1 两个配置文件的位置

1. Linux oracle 数据库 `listener.ora` 存放路径：

```text
/home/oracle/app/oracle/product/11.2.0/dbhome_1/network/admin/listener.ora
```

2. Linux oracle 数据库 `tnsnames.ora` 存放路径：

```text
/home/oracle/app/oracle/product/11.2.0/dbhome_1/network/admin/tnsnames.ora
```

（原文中用 `cd` 去“打开”这两个文件是不对的，`cd` 只能进目录；查看/编辑应写成 `vi /home/oracle/app/oracle/product/11.2.0/dbhome_1/network/admin/listener.ora`。）

### 4.2 监听器启停

```bash
su - oracle        # (1)切换至oracle安装用户（一般为oracle）
lsnrctl start      # (2)启动监听器
lsnrctl stop       # (3)停止监听器
```

补充常用：`lsnrctl status` 查看状态与已注册服务；`lsnrctl reload` 平滑重载配置。

### 4.3 启动测试 Oracle

```bash
[oracle@oracle ~]$ sqlplus /nolog
SQL*Plus: Release 11.2.0.1.0 Production on Fri Jul 27 02:12:12 2012
Copyright (c) 1982, 2009, Oracle. All rights reserved.
SQL> quit
```

`/nolog` 表示“只进 SQL*Plus，不连接数据库”，常用于先启动实例再连接的场景。

测试的另一种方法：找一台 Windows 平台电脑，`telnet <oracle 主机 IP 地址> 1521`，通的话，会出现一个黑屏，光标一闪一闪。

### 4.4 Linux 开放 1521 端口允许网络连接 Oracle Listener

症状：

1. TCP/IP 连接是通的，可以用 `ping` 命令测试。
2. 服务器上 Oracle Listener 已经启动：`lsnrctl status` 查看 listener 状态，`lsnrctl start` 启动 Oracle listener。
3. 客户端得到的错误信息通常是：`ORA-12170： TNS:连接超时`。

这时，我们基本可以肯定是服务器没有开放 1521 端口（假设你用默认设置）。

解决方法：

```bash
# (1)假如你是在一个局域网环境，配置了防火墙。那么可以关闭Linux的防火墙。
sudo service iptables stop
```

```bash
# (2)编辑iptables, 开放1521端口：
sudo vi /etc/sysconfig/iptables
-A INPUT -p tcp -m state --state NEW -m tcp --dport 1521 -j ACCEPT
:wq
```

```bash
# 重启防火墙
sudo service iptables restart
# 保存配置，以便linux重启后依然有效
sudo service iptables save
# 查看防火墙规则：
sudo iptables -L -n
```

PS：如果你是云服务器，请看看自己的安全策略组有没有给 1521 添加。

> CentOS 7 的对应写法是 `firewall-cmd --zone=public --add-port=1521/tcp --permanent` 再 `firewall-cmd --reload`，**以具体系统版本为准**。

### 4.5 Linux 下创建 Oracle 用户表空间

就是在已有的数据库实例上创建一个新的帐号，访问一些新的表。操作步骤如下：

1. 登录 linux，以 oracle 用户登录（如果是 root 用户登录的，登录后用 `su - oracle` 命令切换成 oracle 用户）。
2. 以 sysdba 方式来打开 sqlplus，命令如下：`sqlplus "/as sysdba"`。
3. 查看我们常规将用户表空间放置位置：执行如下 sql：

```sql
select name from v$datafile;
```

4. 创建用户表空间：

```sql
CREATE TABLESPACE NOTIFYDB DATAFILE '/home/oracle/app/oradata/orcl/scsdb.dbf' SIZE 200M AUTOEXTEND ON EXTENT MANAGEMENT LOCAL SEGMENT SPACE MANAGEMENT AUTO;
```

5. 创建用户，指定密码和上边创建的用户表空间：

```sql
CREATE USER scs IDENTIFIED BY scs DEFAULT TABLESPACE NOTIFYDB;
```

6. 赋予权限：

```sql
grant connect,resource to scs;
grant unlimited tablespace to scs;
grant create database link to scs;
grant select any sequence,create materialized view to scs;
```

-- 经过以上操作，我们就可以使用 scs/scs 登录指定的实例，创建我们自己的表了。

> 权限说明：`CONNECT`、`RESOURCE` 是两个经典角色；`UNLIMITED TABLESPACE` 允许该用户不受配额限制地写表空间；`CREATE DATABASE LINK` 用于跨库访问；`SELECT ANY SEQUENCE` 让序列可读；`CREATE MATERIALIZED VIEW` 用于建物化视图。生产环境应按最小权限原则收敛，比如避免长期授予 `UNLIMITED TABLESPACE`。

### 4.6 启动命令汇总

```text
>sqlplus "sys/password as sysdba"
>sqlplus / as sysdba
>startup
```

启动监听：

```text
>lsnrctl start
```

关闭监听：

```text
>lsnrctl stop
```

补充：`startup` 等价于 `startup open`（nomount → mount → open）。其他常用形态：`startup nomount`（只分配内存、启动后台进程）、`startup mount`（挂载控制文件）、`startup restrict`（限制模式，仅 DBA 可连）、`shutdown immediate`（最常用的干净关机）、`shutdown abort`（强制终止，非必要不用）。

### 4.7 实例启动三阶段与监听的关系

```mermaid
sequenceDiagram
    participant OS as 操作系统
    participant L as 监听器 lsnrctl
    participant I as 实例 orcl
    participant C as 客户端
    OS->>L: lsnrctl start（读 listener.ora）
    L-->>OS: 监听 1521 端口，等待注册
    OS->>I: sqlplus / as sysdba → startup
    I->>I: NOMOUNT：读参数文件，分配 SGA，起后台进程
    I->>I: MOUNT：打开控制文件
    I->>I: OPEN：打开数据文件与日志，库可读写
    I->>L: PMON 动态注册服务（service orcl）
    L-->>I: lsnrctl status 可见 orcl 服务
    C->>L: 按 tnsnames.ora 发起连接
    L->>I: 转发/派生会话进程
    I-->>C: 连接建立，返回 SQL*Plus 提示符
    Note over L,I: 顺序颠倒（先实例后监听）也能连上<br/>但 dbca 建库时监听必须先在运行
```

图解说明：

- `startup` 的三个阶段各自只多做一件事：NOMOUNT 有内存无文件、MOUNT 有控制文件无数据、OPEN 才是真正可用；卡在哪一阶段，错误信息直接指出该阶段缺什么。
- 监听与实例是**两个独立进程**，靠 PMON 动态注册把服务名报给监听；`lsnrctl status` 看不到服务，多半是实例没起或注册没完成。
- 建库时监听必须先启动，是因为 dbca 建库过程中要通过监听做网络配置与验证；运行期则没有这个硬性顺序要求。

### 4.8 连不上时的分层排查

```mermaid
flowchart TD
    A[客户端连不上] --> B{ping 主机通?}
    B -->|不通| B1[网络/路由/安全组问题]
    B -->|通| C{telnet IP 1521 通?}
    C -->|不通| C1[防火墙 / 安全组未放通 1521]
    C1 --> C2[iptables 加规则 或 firewall-cmd 放行]
    C -->|通| D{lsnrctl status 有服务?}
    D -->|监听没起| D1[su - oracle 后 lsnrctl start]
    D -->|监听起了但无服务| D2[实例未起或未注册<br/>startup 后等 PMON 注册]
    D -->|有服务| E{报 TNS-12545/12560?}
    E -->|是| E1[主机名解析问题<br/>查 /etc/hosts]
    E -->|否| F{tnsnames.ora 配置对?}
    F -->|HOST/PORT/SERVICE_NAME 错| F2[按 lsnrctl status 的服务名修正]
    F -->|对| G[客户端 listener.ora / sqlnet.ora 干扰<br/>或服务端 pg 权限]
```

图解说明：

- 排查顺序必须由外到内：**网络 → 端口 → 监听 → 实例 → 名字解析 → 连接串配置**，跳层排查会走大量弯路。
- `ORA-12170 连接超时` 与 `TNS-12545/12560` 是两个不同层次的信号：前者通常是端口被拦或监听没起，后者明确指向主机名解析。
- `lsnrctl status` 输出里的服务名与端口是「标准答案」，拿它去核 `tnsnames.ora` 的 `SERVICE_NAME`，能一次解决大部分配置错位。

## 五、常见问题与注意事项

1. **TNS 解析报错** → 检查 `/etc/hosts` 是否包含 `IP 主机名` 映射。
2. **netca 崩溃（SIGSEGV / snlinGetAddrInfo）** → 主机名解析问题，按 3.2 节的步骤改 `/etc/sysconfig/network` 与 `/etc/hosts`，然后**注销并重新登录**（让环境变量与主机名生效）。
3. **添加/配置新实例时报错** → 提前补 `tnsnames.ora`。
4. **依赖包检查不通过** → 版本比较是按字符串，装的版本更高也会被误报，确认无误后可忽略。
5. **ORA-12170 连接超时** → 监听没起 / 1521 被防火墙拦 / 云主机安全组没放行。
6. **dbca 报错** → 监听必须先建好且处于启动状态。
7. **`useradd` 的 `-g` 写成了两次** → 应为 `-g oinstall -G dba`，用 `id oracle` 复核组信息。
8. **版本差异** → 本文混用了 CentOS 6（service/chkconfig/iptables）与 CentOS 7（systemctl/firewalld）的命令，请以实际系统为准；Oracle 11g R2 各小版本对依赖包的要求也略有不同。

## 六、小结

本篇的价值不在“装”这个动作，而在**装完之后的排错链**：主机名 → hosts → listener.ora/tnsnames.ora → 监听器 → 1521 端口 → 客户端连接。记住这条链上的每一环，90% 的连接类问题都能定位。另外，建库之后的「建表空间 → 建用户 → 授权 → 启停」是日常运维的基本盘，建议把 `sqlplus / as sysdba`、`lsnrctl start`、`startup` 这几条命令练成肌肉记忆。

## 相关笔记

- [oracle-centos6.5_x86_64安装oracle](oracle-centos65-x8664-install.md)
- [oracle-centos7.0_x86_64安装oracle](oracle-centos70-x8664-install.md)
- [oracle-命令行sqlplus登陆](oracle-sqlplus-cli-login.md)
- [oracle-导数据操作步骤](oracle-data-import-steps.md)
- [oracle-忘记密码](oracle-forgot-password.md)
