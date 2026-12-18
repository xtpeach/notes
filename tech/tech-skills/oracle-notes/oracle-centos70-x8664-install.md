---
title: Oracle<centos7.0_X86_64安装Oracle>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<centos7.0_X86_64安装Oracle>

> **一句话**：CentOS 7 上装 Oracle 11g R2，链路与 CentOS 6 相同（组 → 依赖 → 内核参数 → 目录环境变量 → 图形向导 → root 脚本），真正多出来的只有三件事：**systemd/firewalld 的新命令、11g 在 CentOS 7 上的兼容性、以及会以 netca 崩溃形式冒出来的主机名解析**。

## 一、背景与适用范围

本篇记录在 **CentOS 7.0 x86_64** 上安装 **Oracle 11g R2（11.2.0.x）** 的完整过程。与 CentOS 6 那条路线相比，最大的不同在于操作系统层面：CentOS 7 用 **systemd + firewalld** 取代了 init + iptables，软件源与包名也有变化，并且 Oracle 11g R2 官方并未认证 RHEL/CentOS 7（11.2.0.1 在 CentOS 7 上问题较多，通常需要 11.2.0.4 并按文档补依赖包）。因此本篇会把「CentOS 7 特有」的地方单独标出来，**具体版本差异以对应版本的官方安装文档为准**。

整条路线按阶段推进：**系统准备 → 网络与安全 → 远程图形 → 安装 → 安装后运维**。

### 1.1 五个阶段与它们的失败表现

```mermaid
flowchart LR
    subgraph S1["阶段一 系统准备"]
        A1[建组与 oracle 用户]
        A2[limits.conf + pam]
        A3[sysctl.conf + sysctl -p]
        A4[建目录 + chown]
        A5[.bash_profile 环境变量]
    end
    subgraph S2["阶段二 网络与安全"]
        B1[firewalld 停用或放行]
        B2[SELinux disabled]
    end
    subgraph S3["阶段三 图形环境"]
        C1[GNOME + epel + xrdp]
        C2[Windows 远程桌面 3389]
    end
    subgraph S4["阶段四 正式安装"]
        D1[解压两个 zip]
        D2[runInstaller 补依赖包]
        D3[netca 配监听]
        D4[dbca 建实例]
    end
    subgraph S5["阶段五 安装后运维"]
        E1[lsnrctl 启停监听]
        E2[sqlplus 验证]
        E3[放通 1521]
        E4[建表空间与用户]
    end
    S1 --> S2 --> S3 --> S4 --> S5
    A5 -.->|路径与向导不一致 → ORA-12547| D2
    B2 -.->|未重启 → 启动随机失败| E2
    D3 -.->|主机名解析不到 → SIGSEGV| D4
    D3 -.->|监听未启动 → dbca 报错| D4
```

图解说明：

- 每个阶段末尾都有「留给下一阶段的隐患」：虚线标出的是前面步骤没做对、在后面某一步才爆出来的典型故障。
- 阶段三的图形环境只是手段——OUI 是 Java 图形程序，没有 X 环境就走不下去，xrdp/VNC/Xmanager 任选其一即可。
- 阶段五不是收尾而是验收：监听、1521 端口、表空间与用户三样都通了，这套环境才算真正可用。

## 二、核心概念回顾

### 2.1 三类用户组

a. **oracle 清单组（一般为 oinstall）**

OINSTALL 组的成员被视为 Oracle 软件的“所有者”，拥有对 Oracle 中央清单（oraInventory）的写入权限。在一个 Linux 系统上首次安装 Oracle 软件时，OUI 会创建 `/etc/oraInst.loc` 文件。该文件指定 Oracle 清单组的名称（默认为 oinstall）以及 Oracle 中央清单目录的路径。

b. **数据库管理员（OSDBA，一般为 dba）**

OSDBA 组的成员可通过操作系统身份验证使用 SQL 以 SYSDBA 身份连接到一个 Oracle 实例。该组的成员可执行关键的数据库管理任务，如创建数据库、启动和关闭实例。该组的默认名称为 dba。SYSDBA 系统权限甚至在数据库未打开时也允许访问数据库实例。对此权限的控制完全超出了数据库本身的范围。**不要混淆 SYSDBA 系统权限与数据库角色 DBA。DBA 角色不包括 SYSDBA 或 SYSOPER 系统权限。**

c. **数据库操作员组（OSOPER，一般为 oper）**

OSOPER 组的成员可通过操作系统身份验证使用 SQL 以 SYSOPER 身份连接到一个 Oracle 实例。这个可选组的成员拥有一组有限的数据库管理权限，如管理和运行备份。该组的默认名称为 oper。SYSOPER 系统权限甚至在数据库未打开时也允许访问数据库实例。对此权限的控制完全超出了数据库本身的范围。要使用该组，选择 Advanced 安装类型来安装 Oracle 数据库软件。

理论上单例按照需要 3 种用户组，实际只建两个 oinstall 和 dba，后面再安装 oracle 数据库的时候把 OSOPER 组也设置是 dba 组。

### 2.2 目录结构约定

本篇选用的目录布局是：

```text
/home/oracle/app                                    ← ORACLE_BASE
/home/oracle/app/oracle/product/11.2.0/dbhome_1     ← ORACLE_HOME
/home/oracle/app/oradata                            ← 数据文件目录
```

`ORACLE_BASE` 是所有 Oracle 产品的根，`ORACLE_HOME` 是一套具体软件产品的安装目录（可以并存多套），`ORACLE_SID` 则是实例名。环境变量与安装向导里填的目录必须**逐字一致**，否则装完会出现“能连上但工具找不到库”的问题。

#### 三个环境变量的一对多关系

```text
一台主机
└── ORACLE_BASE = /home/oracle/app          （唯一，Oracle 产品的根）
     │
     ├── ORACLE_HOME #1  .../product/11.2.0/dbhome_1
     │        └── bin/  sqlplus lsnrctl dbca netca
     │        └── network/admin/  listener.ora tnsnames.ora
     │        └── dbs/  spfileorcl.ora  orapworcl
     │             └── 实例 SID = orcl
     │
     ├── ORACLE_HOME #2  .../product/12.2.0/dbhome_1   （可并存，互不干扰）
     │             └── 实例 SID = orcl2
     │
     └── oradata/   数据文件（*.dbf）、控制文件、日志
          └── orcl/

三者的约束：
  · 一个 BASE 可挂多个 HOME        → 升级/打补丁时并存新旧版本
  · 一个 HOME 可跑多个 SID         → 单机多实例（注意内存预算）
  · SID 是 OS 层标识，大小写敏感    → echo $ORACLE_SID 决定你连哪个实例
  · PATH 里是 HOME/bin，不是 BASE   → 敲 sqlplus 走的是哪套客户端由它决定
```

图解说明：

- 最常见的错配是「环境变量写的是一套路径，OUI 向导里装到了另一套」，结果 `sqlplus` 能敲但找不到库，或者 `lsnrctl` 连不上监听。
- `ORACLE_SID` 决定当前 shell 操作哪个实例；一台机器多实例时，忘了切换 SID 会把 `startup` 发给错误的实例。
- 数据文件放在 `ORACLE_BASE/oradata` 而不是 `ORACLE_HOME` 下，是为了升级软件时数据与程序分离——重装 HOME 不会动数据。

## 三、阶段一：安装前的系统准备

### 3.1 创建运行 oracle 数据库的系统用户和用户组

```bash
[humf@localhost ~]$ su root          #切换到root
Password:
[root@localhost sonny]# groupadd oinstall   #创建用户组oinstall
[root@localhost sonny]# groupadd dba        #创建用户组dba
[root@localhost sonny]# useradd -g oinstall -g dba -m oracle   #创建oracle用户，并加入到oinstall和dba用户组
[root@localhost sonny]# passwd oracle       #设置用户oracle的登陆密码，不设置密码，在CentOS的图形登陆界面没法登陆
Changing password for user oracle.
New password: # 密码
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: # 确认密码
passwd: all authentication tokens updated successfully.
[root@localhost sonny]# id oracle           # 查看新建的oracle用户
uid=1001(oracle) gid=1002(dba) groups=1002(dba)
```

> 注意两处细节：一是 `useradd` 里第二个 `-g` 应为 `-G`（附加组），写成两个 `-g` 时 oracle 只会属于一个组，从上面 `id` 的输出（只有 dba、没有 oinstall）也能看出来；建议写成 `useradd -g oinstall -G dba -m oracle` 后再用 `id oracle` 复核。二是 `BAD PASSWORD` 只是弱口令告警，两次输入一致仍会设置成功——但弱口令放到公网环境是实打实的风险，测试机无所谓，生产机请用强口令。

### 3.2 修改操作系统核心参数

以下在 root 用户下执行。

**1）修改用户的 SHELL 的限制，修改 /etc/security/limits.conf 文件**

输入命令：`vi /etc/security/limits.conf`，按 `i` 键进入编辑模式，将下列内容加入该文件：

```text
oracle soft nproc 2047
oracle hard nproc 16384
oracle soft nofile 1024
oracle hard nofile 65536
```

编辑完成后按 `Esc` 键，输入“`:wq`”存盘退出。

`soft` 是普通操作能达到的值，`hard` 是硬上限；`nproc` 管进程数，`nofile` 管打开文件数。Oracle 每个会话、每个数据文件都要占资源，这两个值太小时会报 `ORA-00064`、`ORA-04031` 之类的间接错误。

**2）修改 /etc/pam.d/login 文件**

输入命令：`vi /etc/pam.d/login`，按 `i` 键进入编辑模式，将下列内容加入该文件：

```text
session required /lib/security/pam_limits.so
session required pam_limits.so
```

编辑完成后按 `Esc` 键，输入“`:wq`”存盘退出。

`pam_limits.so` 是让上面 `limits.conf` 真正生效的开关。x86_64 上 32 位路径 `/lib/security/pam_limits.so` 通常无效（真实路径是 `/lib64/security/pam_limits.so`），所以以不带路径的 `pam_limits.so` 那行为准。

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

**4）要使 /etc/sysctl.conf 更改立即生效，执行以下命令：`sysctl -p`**，显示如下：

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

逐项含义：

| 参数 | 含义 | 备注 |
| --- | --- | --- |
| `fs.file-max` | 系统级打开文件句柄上限 | 会话多、数据文件多时必须调大 |
| `fs.aio-max-nr` | 异步 IO 请求数上限 | 11g 用 AIO 时需要 |
| `kernel.shmall` | 共享内存总**页**数 | 4K 一页，2097152 页≈8G |
| `kernel.shmmax` | 单个共享内存段最大字节 | 2G，决定 SGA 单段上限 |
| `kernel.shmmni` | 共享内存段数量上限 | 一般 4096 足够 |
| `kernel.sem` | SEMMSL / SEMMNS / SEMOPM / SEMMNI | 信号量四参数 |
| `net.ipv4.ip_local_port_range` | 本地临时端口范围 | 默认范围偏窄易耗尽 |
| `net.core.rmem_*`、`wmem_*` | TCP 收发缓冲区默认值/最大值 | 影响网络吞吐 |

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

首先切换到新创建的 oracle 用户下，输入 `su - oracle`（注意 `-` 会加载该用户的环境），然后直接输入 `vi .bash_profile`，按 `i` 进入编辑模式，增加以下内容：

```bash
export ORACLE_BASE=/home/oracle/app
export ORACLE_HOME=$ORACLE_BASE/oracle/product/11.2.0/dbhome_1
export ORACLE_SID=orcl
export PATH=$PATH:$HOME/bin:$ORACLE_HOME/bin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/usr/lib
```

编辑完成后按 `Esc` 键，输入“`:wq`”存盘退出。改完执行 `source ~/.bash_profile`，再用 `echo $ORACLE_HOME` 确认。

## 四、阶段二：网络与安全

### 4.1 关闭防火墙（CentOS 7 用 firewalld）

ps：我的云服务器没有防火墙，如果你们有，可以关闭。

--关闭防火墙 CentOS 7.2 默认使用的是 firewall 作为防火墙。

```bash
[humf@localhost /]$ su root
Password:
[root@localhost /]# systemctl status firewalld.service   #查看防火墙状态，运行中
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
   Active: active (running) since Thu 2016-04-07 18:54:29 PDT; 2h 20min ago
 Main PID: 802 (firewalld)
   CGroup: /system.slice/firewalld.service
           └─802 /usr/bin/python -Es /usr/sbin/firewalld --nofork --nopid

Apr 07 18:54:25 localhost.localdomain systemd[1]: Starting firewalld - dynamic firewall daemon.
Apr 07 18:54:29 localhost.localdomain systemd[1]: Started firewalld - dynamic firewall daemon.
[root@localhost /]# systemctl stop firewalld.service     #关闭防火墙
[root@localhost /]# systemctl status firewalld.service   #再次查看防火墙状态，发现已关闭
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
   Active: inactive (dead) since Thu 2016-04-07 21:15:34 PDT; 9s ago
 Main PID: 802 (code=exited, status=0/SUCCESS)

Apr 07 18:54:25 localhost.localdomain systemd[1]: Starting firewalld - dynamic firewall daemon.
Apr 07 18:54:29 localhost.localdomain systemd[1]: Started firewalld - dynamic firewall daemon.
Apr 07 21:15:33 localhost systemd[1]: Stopping firewalld - dynamic firewall daemon.
Apr 07 21:15:34 localhost systemd[1]: Stopped firewalld - dynamic firewall daemon.
[root@localhost /]# systemctl disable firewalld.service  #禁止使用防火墙（重启也是禁止的）
Removed symlink /etc/systemd/system/dbus-org.Fedoraproject.FirewallD1.service.
Removed symlink /etc/systemd/system/basic.target.wants/firewalld.service.
```

防火墙先禁用，搞好之后再配置，个人虚拟机，要毛线防火墙~~

> 生产环境别直接关。CentOS 7 上放行端口的正规做法是 `firewall-cmd --zone=public --add-port=1521/tcp --permanent` 再 `firewall-cmd --reload`，然后 `firewall-cmd --list-ports` 验证。

### 4.2 关闭 selinux（需重启生效）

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

为啥要关闭 selinux？因为 selinux 太高深，非专业人士搞不懂~~

实质原因：SELinux 强制模式会拦截 Oracle 进程对共享内存段、某些目录与文件的访问，表现为启动阶段随机失败。改配置文件需要重启才彻底生效；不想重启可临时执行 `setenforce 0`（切到 permissive）。可以用 `getenforce` 确认当前状态。

### 4.3 「关掉」与「放行」两条路的代价

```text
                CentOS 6（init + iptables）        CentOS 7（systemd + firewalld）
                ──────────────────────────       ──────────────────────────────
查看状态        service iptables status           systemctl status firewalld
临时关闭        service iptables stop             systemctl stop firewalld
禁止自启        chkconfig iptables off            systemctl disable firewalld
放行 1521       vi /etc/sysconfig/iptables        firewall-cmd --permanent
                加 -A INPUT ... --dport 1521      --add-port=1521/tcp
                service iptables save             firewall-cmd --reload
                service iptables restart          firewall-cmd --list-ports
改主机名        hostname 名字 +                   hostnamectl set-hostname 名字
                /etc/sysconfig/network            （仍需确认 /etc/hosts）

SELinux（两个版本相同）
   enforcing  ──► 拦截 Oracle 访问 shm/目录 ──► 启动期随机失败
   permissive ──► 只告警不拦截      （临时：setenforce 0）
   disabled   ──► 完全关闭          （改 /etc/selinux/config，需重启）
```

图解说明：

- 安装期「全关」省事，生产环境必须换成「按端口放行」：两套系统的命令完全不同，抄错版本是最常见的二次故障源。
- CentOS 7 上 `service iptables` 往往不可用（需要额外装 `iptables-services`），别因为命令报错就以为防火墙没在运行。
- SELinux 的三种状态要分清「当前状态」与「重启后状态」：`setenforce 0` 只改前者，配置文件才管后者，两者不一致时重启后问题会「莫名其妙复现」。

## 五、阶段三：准备图形环境（Windows 远程连接）

**1）** 当上述系统要求操作全部完成后，注销系统，在图形界面以 Oracle 用户登陆。

PS：对于不会用图形界面的这边教你怎么用 Windows 远程连接 Oracle 图形界面。

前提：

**2.1.1** CentOS 已经安装桌面，如果无桌面，请执行（yum 不会的可以百度，这边不赘述了）

```bash
# yum -y groups install "GNOME Desktop"
# startx
```

**2.1.2** 配置源

```bash
# yum install  epel* -y
```

**2.1.3** 安装 xrdp

```bash
# yum --enablerepo=epel -y install xrdp
```

**2.1.4** 启动 xrdp 并设置开机启动

```bash
# systemctl start xrdp
# systemctl enable xrdp
```

**2.1.5** 打开 Windows 的远程工具输入服务器 IP 用 Oracle 账户登陆就行。

> 补充说明：`epel` 源是 xrdp 的主要来源，`yum install epel* -y` 这种通配写法会顺带装一堆 epel 相关包，更稳妥的是 `yum install epel-release -y`。xrdp 默认走 3389 端口，远程前要确认该端口已放通；另外 `startx` 只能在已装 X 组件的机器上起作用。不用 xrdp 的话，也可以用 Xmanager、VNC，或者在 Windows 上开 X server 再 `export DISPLAY` 的方式跑 OUI。

## 六、阶段四：正式安装

首先将下载的 Oracle 安装包复制到 linux 中，用 SSH 或其他 ftp 工具拷贝。

打开一个终端，运行 unzip 命令解压 oracle 安装文件，如：

```bash
unzip linux.x64_11gR2_database_1of2.zip
unzip linux.x64_11gR2_database_2of2.zip
```

解压完成后 `cd` 进入其解压后的目录 `database`：

```bash
cd database
```

使用 `ls` 命令可以查看解压后 database 所包含的文件（`runInstaller`、`install/`、`response/`、`stage/` 等）。

**2）执行安装，输入命令：`./runInstaller`**

装到这一步，可以看到有很多的 rpm 包没有，这里可以通过 yum 安装。

我这边的是操作系统：Oracle Linux 7 centos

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
# （其余包同理，原文省略）
```

一个一个检查 package，在准备阶段中漏掉的，此处再安装。有些系统报错是因为现有的包的版本比检测要高，最后右上角忽略即可。

> `.i686` 是 32 位兼容库。CentOS 7 默认支持 multilib，一般可以 `yum install glibc.i686` 之类直接装上。`ksh` 是 Oracle 11g 的安装与某些脚本依赖的 shell，CentOS 7 上通常装 `ksh` 包即可。装完可以在 OUI 里点 “Recheck” 重新检查。

#### 依赖包检查不通过怎么判

```mermaid
flowchart TD
    A[OUI 报缺失依赖包] --> B[逐个 yum install 对应包名]
    B --> C{装得上?}
    C -->|装上了但 OUI 仍报错| D[对比已装版本与要求版本]
    D --> E{已装版本更高?}
    E -->|是| F[OUI 按字符串比较误报<br/>确认后 Ignore All]
    E -->|否| G[yum update 到要求的版本以上]
    C -->|.i686 装不上| H{系统支持 multilib?}
    H -->|支持| I[yum install 包名.i686]
    H -->|不支持| J[确认该 32 位库是否真的必需<br/>必要时忽略]
    C -->|源里找不到包| K[检查 yum 源 / epel<br/>或手动 rpm -ivh]
    F --> L[继续安装]
    G --> L
    I --> L
    J --> L
    K --> L
    L --> M[点 Recheck 复核]
```

图解说明：

- 「装的版本更高反而报不满足」是 OUI 依赖检查的经典误报：它做的是字符串比较而非语义比较，确认包确实存在且更新后可以安全忽略。
- `.i686` 包是 32 位兼容库，64 位系统靠 multilib 支持；装不上时先判断这个库在当前场景是否真的必需，再决定是否忽略。
- 装完点 `Recheck` 复核，比直接跳过更稳妥——万一是真缺库，后面 `dbca` 阶段才报错代价更大。

**3）** 安装过程是一个漫长的过程，中间有几次卡住，没有出现任何画面，屏幕中间有条小线，尝试多次，发现光标在该线上，右键点击 Closed，不知道关闭了啥，又能继续安装了。先装吧，到时有问题看日志。

> 事后判断更像是弹出了被遮挡的小对话框。遇到“假死”建议先看 `$ORACLE_BASE/cfgtoollogs/oui/` 下的 `installActions*.log`，确认是真卡住还是只是等待输入。

**4）配置监听 listener**

**1）执行 netca 报错**

```bash
[Oracle@localhost ~]$ netca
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
[oracle@localhost ~]$
```

错误原因：安装操作系统时默认主机名 localhost 造成错误。

解决办法：

```bash
[root@localhost oracle]# cat /etc/sysconfig/network
# Created by anaconda

[root@localhost oracle]# vi /etc/sysconfig/network   #增加HOSTNAME
[root@localhost oracle]# cat /etc/sysconfig/network
# Created by anaconda
HOSTNAME=odb-sonny

[root@localhost oracle]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

[root@localhost oracle]# vi /etc/hosts   #增加HOSTNAME
[root@localhost oracle]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4 odb-sonny
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

[root@localhost oracle]# hostname odb-sonny   #执行
```

最后注销当前 oracle 用户，重新登陆即可！！这次发现打开配置界面正常。

> 崩溃栈顶是 `snlinGetAddrInfo`（Oracle 的地址解析函数），说明问题在主机名解析而非 JVM 本身。CentOS 7 上其实改主机名的正规命令是 `hostnamectl set-hostname odb-sonny`，改完同样要确认 `/etc/hosts` 里有一行对应记录。**这是本篇最值得记住的一条经验：装 Oracle 之前先把主机名和 hosts 定好。**

#### 主机名解析链路与修复顺序

```text
netca 启动
   │
   ├─► 读 $ORACLE_HOME/network/admin 下的配置
   │
   └─► getaddrinfo(本机主机名)
          │
          ├─► 1) /etc/nsswitch.conf 决定先查 hosts 还是 DNS
          ├─► 2) /etc/hosts 查 IP 主机名 映射
          └─► 3) 查不到 → 返回失败 → snlinGetAddrInfo 崩溃（SIGSEGV）
                                  → 或 lsnrctl 报 TNS-12545 / 12560

修复顺序（从快到慢）：
  ① hostname                    看当前叫什么
  ② ping 主机名                  能否解析、解析到哪个 IP
  ③ vi /etc/hosts               补「真实网卡 IP  主机名」
  ④ hostnamectl set-hostname    （CentOS 7 正规改法）
  ⑤ 注销并重新登录               让环境变量与主机名在会话里生效
  ⑥ 再跑 netca
```

图解说明：

- 崩溃发生在 `getaddrinfo` 这一步，也就是「主机名 → IP」的解析，与 Java、JVM 版本、依赖包都无关。
- 修复的关键是 `/etc/hosts` 里必须有一行**真实网卡 IP + 主机名**；只写 `127.0.0.1 主机名` 在某些场景下仍会让监听绑定到错误地址。
- 第 ⑤ 步不能省：主机名与环境变量都在登录时确定，在当前 shell 里改完直接重跑 `netca` 依旧会崩。

**5）创建 Oracle 数据实例 Orcl**

执行 `dbca` 命令，启动 oracle 实例安装界面，剩下的与 Windows 上安装一样，不废话了。

注意：必须先创建监听，并且监听是启动中，否则报错。

经过漫长的等待，当看到此界面（Database creation complete），说明 oracle 建库完成。这样 oracle 服务器安装配置基本就完成了。

## 七、阶段五：安装完成后的配置与运维

注意：

**1、Linux oracle 数据库 listener.ora 存放路径**

```text
/home/oracle/app/oracle/product/11.2.0/dbhome_1/network/admin/listener.ora
```

**2、Linux oracle 数据库 tnsnames.ora 存放路径**

```text
/home/oracle/app/oracle/product/11.2.0/dbhome_1/network/admin/tnsnames.ora
```

（原笔记里写成 `cd ...listener.ora` 是不准确的，`cd` 只能进目录，查看文件应使用 `vi` 或 `cat`。）

一句话区分两者：`listener.ora` 在**服务端**决定监听哪个地址端口、为哪些实例服务；`tnsnames.ora` 在**客户端**把连接名映射成 `(DESCRIPTION ...)` 描述符。

**3、ORACLE 启动监听器**

```bash
su - oracle      # (1)切换至oracle安装用户（一般为oracle）
lsnrctl start    # (2)启动监听器
lsnrctl stop     # (3)停止监听器
```

**4、启动测试 oracle**

```bash
[oracle@oracle ~]$ sqlplus /nolog
SQL*Plus: Release 11.2.0.1.0 Production on Fri Jul 27 02:12:12 2012
Copyright (c) 1982, 2009, Oracle. All rights reserved.
SQL> quit
```

测试的另一种方法：找一台 windows 平台电脑，`telnet oracle 主机 IP 地址：1521`，通的话，会出现一个黑屏，光标一闪一闪。

**5、Linux 开放 1521 端口允许网络连接 Oracle Listener**

症状：

1. TCP/IP 连接是通的，可以用 `ping` 命令测试。
2. 服务器上 Oracle Listener 已经启动（`lsnrctl status` 查看 listener 状态，`lsnrctl start` 启动 Oracle listener）。
3. 客户端得到的错误信息通常是：`ORA-12170： TNS:连接超时`。

这时，我们基本可以肯定是服务器没有开放 1521 端口（假设你用默认设置）。

解决方法：

```bash
# (1)假如你是在一个局域网环境，配置了防火墙。那么可以关闭Linux的防火墙。
sudo service iptables stop

# (2)编辑iptables, 开放1521端口：
sudo vi /etc/sysconfig/iptables
-A INPUT -p tcp -m state --state NEW -m tcp --dport 1521 -j ACCEPT
:wq

# 重启防火墙
sudo service iptables restart
# 保存配置，以便linux重启后依然有效
sudo service iptables save
# 查看防火墙规则：
sudo iptables -L -n
```

PS：如果你是云服务器，请看看自己的安全策略组有没有给 1521 添加。

> 上面这组 `iptables` 命令是 CentOS 6 风格。CentOS 7 默认用 firewalld，等价做法是 `firewall-cmd --permanent --add-port=1521/tcp && firewall-cmd --reload`；只有装了 `iptables-services` 包才有 `service iptables` 可用。**以具体系统为准。**

**6、linux 下创建 oracle 用户表空间**

就是在已有的数据库实例上创建一个新的帐号，访问一些新的表。操作步骤如下：

1. 登录 linux，以 oracle 用户登录（如果是 root 用户登录的，登录后用 `su - oracle` 命令切换成 oracle 用户）。
2. 以 sysdba 方式来打开 sqlplus，命令如下：`sqlplus "/as sysdba"`。
3. 查看我们常规将用户表空间放置位置，执行如下 sql：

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

执行结果说明：三条 DDL（建表空间、建用户）在 SQL*Plus 中成功时会提示 `Tablespace created.`、`User created.`；每条 grant 成功会提示 `Grant succeeded.`。之后可以用 `conn scs/scs` 切换身份并 `create table` 验证。若报 `ORA-01031: insufficient privileges`，通常是连错了身份（必须用 sysdba 建用户）。

#### 表空间 → 用户 → 授权的依赖与验证

```mermaid
flowchart TD
    A[sqlplus / as sysdba<br/>必须是 SYSDBA 身份] --> B["select name from v$datafile<br/>看数据文件放在哪"]
    B --> C["CREATE TABLESPACE NOTIFYDB<br/>DATAFILE '.../scsdb.dbf' SIZE 200M<br/>AUTOEXTEND ON ..."]
    C --> D{目录存在且 oracle 可写?}
    D -->|否| D1[ORA-01119<br/>chown / mkdir 修目录]
    D -->|是| E["CREATE USER scs<br/>IDENTIFIED BY scs<br/>DEFAULT TABLESPACE NOTIFYDB"]
    E --> F{表空间名写对?}
    F -->|否| F1[ORA-00959<br/>表空间不存在]
    F -->|是| G["grant connect, resource to scs"]
    G --> H["grant unlimited tablespace to scs"]
    H --> I["grant create database link<br/>select any sequence<br/>create materialized view"]
    I --> J[conn scs/scs 切换身份]
    J --> K{create table 成功?}
    K -->|ORA-01950| K1[无配额<br/>grant unlimited tablespace]
    K -->|ORA-01031| K2[身份/权限问题<br/>确认是 sysdba 建的]
    K -->|成功| L[业务账号可用]
```

图解说明：

- 顺序是硬性的：表空间要指定给用户做默认表空间，用户要授权后才能建对象，任何一步前置缺失都会在后一步报错。
- 三条 DDL 的成功提示分别是 `Tablespace created.` / `User created.` / `Grant succeeded.`，`ORA-01031` 基本都是身份问题（必须 SYSDBA 建用户）。
- `grant unlimited tablespace` 给了该用户写任何表空间的权限，属于宽授权；生产环境应改为 `alter user scs quota unlimited on NOTIFYDB`，把写权限收在指定表空间内。

## 八、CentOS 6 与 CentOS 7 常用命令对照

本篇（CentOS 7）与 CentOS 6 的差异集中体现在服务管理与防火墙上，速查表如下：

| 目的 | CentOS 6 | CentOS 7 |
| --- | --- | --- |
| 关闭防火墙 | `service iptables stop` | `systemctl stop firewalld` |
| 禁止开机启动 | `chkconfig iptables off` | `systemctl disable firewalld` |
| 放行端口 | 编辑 `/etc/sysconfig/iptables` 后 `service iptables save` | `firewall-cmd --permanent --add-port=1521/tcp` + `--reload` |
| 改主机名 | `hostname 名字` + `/etc/sysconfig/network` | `hostnamectl set-hostname 名字` |
| 服务自启 | `chkconfig vsftpd on` | `systemctl enable vsftpd` |

## 九、常见问题与注意事项

1. **netca 崩溃（SIGSEGV / snlinGetAddrInfo）** → 主机名解析问题，改 `/etc/sysconfig/network`（或 `hostnamectl`）与 `/etc/hosts`，然后**注销重新登录**。
2. **依赖包检查不通过** → 高版本会被误判为“不满足”，确认后忽略；32 位库装不上时确认 multilib 可用。
3. **dbca 报错** → 监听必须先创建并处于启动状态。
4. **ORA-12170 连接超时** → 依次排查监听状态、主机防火墙、云安全组。
5. **`useradd` 的 `-g` 写两次** → 应为 `-g oinstall -G dba`，用 `id oracle` 复核。
6. **远程桌面连不上** → 确认 GNOME 已装、xrdp 已启动、3389 端口放通。
7. **安装向导“假死”** → 多半是被遮挡的弹窗，别急着重装，先看日志。
8. **版本兼容性** → Oracle 11g R2 未认证 CentOS 7，建议用 11.2.0.4 并按官方文档核对依赖包；本篇中的包版本号来自当时的检查输出，仅供参考，**以具体版本为准**。

## 十、小结

CentOS 7 上装 Oracle 11g R2，核心链路与 6 一致：**用户组 → 依赖包 → 内核参数与资源限制 → 目录与环境变量 → 图形向导 → root 脚本**；真正需要额外留心的是三件事：systemd/firewalld 的新命令、Oracle 11g 在 CentOS 7 上的兼容性，以及**主机名解析**（它会以 netca 崩溃、TNS 报错等形式冒出来）。装完之后把监听、1521 端口、表空间与用户这三样验证一遍，环境就算可用了。

## 相关笔记

- [oracle-centos6.5_x86_64安装oracle](oracle-centos65-x8664-install.md)
- [oracle-centos6.5安装oracle11g](oracle-centos65-oracle11g-install.md)
- [oracle-命令行sqlplus登陆](oracle-sqlplus-cli-login.md)
- [oracle-导数据操作步骤](oracle-data-import-steps.md)
- [oracle-忘记密码](oracle-forgot-password.md)
