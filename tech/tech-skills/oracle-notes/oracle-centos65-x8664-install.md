---
title: Oracle<centos6.5_X86_64安装Oracle>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<centos6.5_X86_64安装Oracle>

> **一句话**：这条 CentOS 6.5 + Oracle 11g R2 路径的核心是六件事——**定主机名与 hosts → 装依赖包 → 建用户组与用户 → 调内核参数与资源限制 → 建目录并配环境变量 → OUI 图形安装并跑 root 脚本**；其中主机名解析、用户组权限、内核参数 + PAM 限制是最容易出错的三块。

## 一、背景与写作动机

学习 Oracle，首先要有个环境。在自己机器上用虚拟机装了个 CentOS 版的 Linux，准备装 Oracle。实际动手时发现很多资料都缺点什么：设置内核参数及安装依赖包基本都有，其他的参数设置都不大一样，可能是安装环境不同所致。

俗话说好记性不如烂笔头，这里把整个安装过程整理成文档放在这里，以便以后参考。本文是「CentOS 6.5 x86_64 + Oracle 11g R2（11.2.0.x）」这一条完整路径的实录，特点是：**使用 /opt/oracle 作为 Oracle 用户家目录与软件根目录、用 FTP 传包、图形界面向导安装并同时建库**。

先记录安装过程中踩到的三个坑，后面还会展开：

1. 创建 oracle 用户时，最好指定家目录，常规的为 `/opt/oracle`。如果不指定家目录，系统默认为 `/home/oracle`；此时再更改家目录虽然也可以，但可能会出现一些问题（主要是环境变量、已生成的配置文件路径对不上）。当然利用默认的 `/home/oracle` 也是可以的。
2. 系统的 FTP 设置好后，如果还是连不上，可以尝试将防火墙关掉。
3. 在“添加主机名与 IP 地址对应”一步中，一定要配置对 IP，不然安装过程中会出现 **Oracle Net Configuration Assistant failed** 的错误。

## 二、核心概念：先搞清楚 Oracle 在 Linux 上到底装了什么

在敲命令之前，先理解几个后面会反复出现的概念，能解释“为什么必须这么做”。

### 2.1 ORACLE_BASE / ORACLE_HOME / ORACLE_SID

- **ORACLE_BASE**：Oracle 所有产品的根目录。本例是 `/opt/oracle/app`。
- **ORACLE_HOME**：某一套数据库软件产品的安装目录。本例是 `$ORACLE_BASE/product/11.2.0/dbhome_1`。一台机器上可以并存多个 ORACLE_HOME（比如 11.2.0 与 12c），因此它们必须分开目录。
- **ORACLE_SID**：实例名（System Identifier），用来在操作系统层面区分不同的数据库实例，**大小写敏感**，通常与 `orcl` 这类名字一致。一个 ORACLE_HOME 下可以跑多个 SID。

### 2.2 用户组：oinstall / dba

Oracle 不允许用 root 直接运行数据库，必须创建专用用户：

- **oinstall**：Oracle 清单组（Inventory Group），其成员被视为 Oracle 软件的“所有者”，拥有对中央清单目录 `oraInventory` 的写入权限。首次安装时 OUI（Oracle Universal Installer）会创建 `/etc/oraInst.loc`，其中记录清单组名（默认 oinstall）与清单目录路径。
- **dba**：OSDBA 组，成员可通过操作系统身份验证以 `SYSDBA` 身份连接实例，可执行创建数据库、启动/关闭实例等关键管理任务。默认组名 dba。注意 **SYSDBA 系统权限与数据库角色 DBA 不是一回事**——DBA 角色并不包含 SYSDBA/SYSOPER 系统权限。
- **oper**（OSOPER，可选）：成员可以 `SYSOPER` 身份连接，只有有限的运维权限（如管理和运行备份）。

### 2.3 图形安装器（OUI）与“清单”

`runInstaller` 是 OUI 的入口。OUI 负责检查环境（OS 版本、依赖包、内核参数、用户组、目录权限），通过后把软件解压到 ORACLE_HOME，并把安装记录写入 `oraInventory`，保证后续可以“升级”“打补丁”“卸载”。所以 `oraInventory` 目录权限必须给 oinstall 组。

### 2.4 概念之间的静态关系

```mermaid
classDiagram
    class ORACLE_BASE {
        /opt/oracle/app
        所有 Oracle 产品的根
    }
    class ORACLE_HOME {
        $ORACLE_BASE/product/11.2.0/dbhome_1
        一套软件产品的安装目录
        +bin(sqlplus/lsnrctl/dbca)
        +network/admin(ora文件)
        +dbs(spfile/口令文件)
    }
    class ORACLE_SID {
        实例名 orcl
        大小写敏感
        OS 层区分实例
    }
    class oinstall {
        清单组
        写 oraInventory
        软件目录属主
    }
    class dba {
        OSDBA 组
        SYSDBA 操作系统认证
        建库/启停实例
    }
    class oper {
        OSOPER 组（可选）
        SYSOPER
        有限运维权限
    }
    class oracle用户 {
        uid=256
        主组 oinstall
        附加组 dba
        家目录 /opt/oracle
    }
    ORACLE_BASE "1" --> "n" ORACLE_HOME : 包含
    ORACLE_HOME "1" --> "n" ORACLE_SID : 可跑多个实例
    oracle用户 --> oinstall : 主组 -g
    oracle用户 --> dba : 附加组 -G
    oracle用户 --> oper : 可选附加组
    oinstall --> ORACLE_BASE : 拥有目录写权限
    dba --> ORACLE_SID : 可 SYSDBA 登录
```

图解说明：

- 「一对多」体现在两处：一个 `ORACLE_BASE` 下可并存多个 `ORACLE_HOME`（升级期），一个 `ORACLE_HOME` 下可跑多个 `SID`（单机多实例）。
- 用户与组的关系必须分清 `-g`（主组）与 `-G`（附加组）：主组决定新文件的默认属组，附加组决定额外权限，写错会直接影响 SYSDBA 认证与文件属主。
- `oraInventory` 的写权限归 `oinstall`，这是 OUI 能「打补丁、能卸载」的前提——清单损坏后升级与卸载都会失败。

## 三、硬件环境与虚拟机设置

### 3.1 环境配置

| 项目 | 取值 |
| --- | --- |
| 虚拟机版本 | VM8 |
| 操作系统 | CentOS-6.5-x86_64 |
| 主机名 | oracledb |
| 内存 | 2G（很多资料说是官方建议最低 1G，这里划分了 2G） |
| 硬盘 | 30G（安装时 30G 也可以安装，为了方便业务数据扩展实际划分了 60G，依据自己的实际需求及配置而定） |
| Oracle 数据文件 | `linux.x64_11gR2_database_1of2.zip` 1.2G；`linux.x64_11gR2_database_2of2.zip` 1.1G |

说明：Oracle 11g R2 安装包分成两个 zip，必须**都下载、都在同一目录解压**（第二个包会补充第一个包缺少的 `database/stage` 组件），只解压一个会导致安装中途报文件缺失。

### 3.2 虚拟机设置

操作系统选择 CentOS-6.5-x86_64。安装 OS 时建议直接选带 GNOME 桌面的安装方式，因为 OUI 是 Java 图形程序，必须有 X 环境（可以用 Xmanager、VNC、xrdp 等方式远程显示，具体以实际环境为准）。

## 四、系统环境设置（安装前准备）

以下步骤全部在 **root** 用户下执行，除非特别说明。

### 4.0 十一步准备工作的依赖顺序

```mermaid
flowchart TD
    S1["① 改主机名<br/>/etc/sysconfig/network + hostname"] --> S2["② 写 /etc/hosts<br/>真实网卡 IP + 主机名"]
    S2 --> S3["③ yum 装依赖包"]
    S3 --> S4["④ groupadd oinstall/dba<br/>useradd -g oinstall -G dba -d /opt/oracle -m oracle<br/>passwd oracle"]
    S4 --> S5["⑤ sysctl.conf<br/>共享内存/句柄/端口/AIO"]
    S5 --> S6["⑥ limits.conf + pam.d/login<br/>nproc / nofile"]
    S6 --> S7["⑦ mkdir + chmod + chown<br/>/opt/oracle/app、/opt/oracle/oradata"]
    S7 --> S8["⑧ oracle 用户 .bash_profile<br/>ORACLE_BASE/HOME/SID/PATH"]
    S8 --> S9["⑨ 关 SELinux<br/>config + setenforce 0"]
    S9 --> S10["⑩ 关防火墙<br/>service iptables stop + chkconfig off"]
    S10 --> S11["⑪ 装 vsftpd 传安装包"]
    S11 --> Z[以 oracle 用户图形登录<br/>解压 + runInstaller]
    S2 -.->|IP 写错 → Oracle Net Configuration Assistant failed| Z
    S4 -.->|组不全 → SYSDBA 认证失败| Z
    S6 -.->|PAM 未配 → 资源限制不生效| Z
    S7 -.->|属主错 → 安装写不进去| Z
```

图解说明：

- 实线顺序基本不可调换：主机名决定监听绑定，组与用户决定目录属主，目录决定环境变量，环境变量决定 OUI 落点。
- 虚线标出「这一步没做对、故障在安装阶段才暴露」的四条路径，其中 `/etc/hosts` 的 IP 写错是最典型的（表现为 Net Configuration Assistant failed）。
- ⑧ 之后的命令要在 `oracle` 用户下做，⑪ 的 FTP 只是传包手段，用 `scp`/`sftp` 同样可以。

### 步骤 1 修改主机名

```bash
[root@oracledb ~]# sed -i "s/HOSTNAME=localhost.localdomain/HOSTNAME=oracledb/" /etc/sysconfig/network
[root@oracledb ~]# hostname oracledb
```

第一条改持久化配置（重启后生效），第二条让当前会话立即生效。可以用 `hostname` 命令验证输出是否为 `oracledb`。

### 步骤 2 添加主机名与 IP 对应记录

```bash
[root@oracledb ~]# vi /etc/hosts
192.168.204.128     oracledb
```

这一步极其关键。Oracle 的监听器与客户端解析都依赖主机名解析结果，如果 `hostname` 出来的名字在本机解析不到，netca 会失败、监听器起不来。**IP 一定要写本机真实网卡 IP**，不要随手写成 127.0.0.1 以外的错误地址。

### 步骤 3 安装依赖包

```bash
[root@oracledb ~]# yum -y install  gcc gcc-c++ make binutilscompat-libstdc++-33 elfutils-libelf elfutils-libelf-devel glibc glibc-commonglibc-devel libaio libaio-devel libgcclibstdc++ libstdc++-devel unixODBC unixODBC-devel
```

说明：因为虚拟机直接联网，这一步的包都是自动找到镜像下载安装。如果是采用单机光盘安装，可能在光盘中查找包进行安装（SUSE 或者其他 Linux 都是在光盘中查找安装）。

> 实际敲命令时注意原文这段包名因为导出格式问题粘在了一起，正确写法是空格分隔的多个包名：`binutils`、`compat-libstdc++-33`、`glibc-common`、`glibc-devel`、`libgcc`、`libstdc++` 等。Oracle 11g R2 在 RHEL/CentOS 6 上的依赖清单以官方安装文档为准，不同小版本（如 11.2.0.1 与 11.2.0.4）要求可能略有差异。

### 步骤 4 创建用户和组

```bash
[root@oracledb ~]# groupadd -g 251 oinstall
[root@oracledb ~]# groupadd -g 252 dba
[root@oracledb ~]# useradd -u 256 -g oinstall -G dba -d /opt/oracle -s /bin/bash -m oracle
[root@oracledb ~]# passwd oracle   #更改oracle密码
```

参数说明：

- `-g`：指定用户所属的群组（主组）
- `-G`：指定用户所属的附加群组
- `-u`：指定用户 ID
- `-d`：指定用户主目录
- `-s`：指定用户登录 shell
- `-m`：若用户主目录不存在，则自动创建

如果最后修改设定密码也为 `oracle`，系统会提示密码过于简单，此时无需理会，再次输入回车即可（前提是两次输入一致）。

### 步骤 5 修改内核参数

```bash
[root@oracledb ~]# vi /etc/sysctl.conf  #末尾添加如下
net.ipv4.ip_local_port_range= 9000 65500
fs.file-max = 6815744
kernel.shmall = 10523004
kernel.shmmax = 6465333657
kernel.shmmni = 4096
kernel.sem = 250 32000 100128
net.core.rmem_default=262144
net.core.wmem_default=262144
net.core.rmem_max=4194304
net.core.wmem_max=1048576
fs.aio-max-nr = 1048576
```

改完必须执行 `sysctl -p` 让它立即生效。各参数含义：

| 参数 | 含义 | 调大的原因 |
| --- | --- | --- |
| `net.ipv4.ip_local_port_range` | 本机可分配的临时端口范围 | Oracle 进程间通信会占用大量本地端口，默认范围太窄会报端口耗尽 |
| `fs.file-max` | 系统级最大打开文件句柄数 | 每个数据文件、每个会话都要占句柄 |
| `kernel.shmall` | 可分配共享内存总量（**单位是页**，4K 一页） | SGA 走共享内存 |
| `kernel.shmmax` | 单个共享内存段最大字节数 | 最好不小于 SGA 大小，否则 SGA 被拆成多段影响性能 |
| `kernel.shmmni` | 系统最大共享内存段数量 | 段数上限 |
| `kernel.sem` | 四个值依次是 SEMMSL、SEMMNS、SEMOPM、SEMMNI | 信号量：每组最大信号量数、系统最大信号量数、每次操作最大数、信号量组数 |
| `net.core.rmem_*` / `wmem_*` | TCP 收发缓冲区默认/最大值 | 影响网络 IO 吞吐 |
| `fs.aio-max-nr` | 异步 IO 请求最大数 | 11g 开启异步 IO 后需要 |

> 数值只是“能跑”的经验值，不是最优值。生产环境建议按 Oracle 官方给出的公式（与物理内存、SGA 目标值挂钩）重新计算，**以具体版本文档为准**。

### 步骤 6 修改系统资源限制

```bash
[root@oracledb ~]# vi /etc/security/limits.conf  #末尾添加如下
oracle   soft  nproc   2047
oracle   hard  nproc   16384
oracle   soft  nofile   1024
oracle   hard  nofile   65536
```

`soft` 是普通操作可达到的警告线，`hard` 是强制上限；`nproc` 限制进程数，`nofile` 限制打开文件数。

```bash
[root@oracledb ~]# vi /etc/pam.d/login
session    required    pam_namespace.so  #在此行下面添加一条pam_limits.so
session    required    pam_limits.so
```

`pam_limits.so` 的作用是让 `limits.conf` 里的设置真正对登录会话生效，否则改了 limits.conf 也不起作用。

```bash
[root@oracledb ~]# vi /etc/profile    #这一段后来注释掉，偶尔会报错
if [ $USER ="oracle" ]; then
  if [ $SHELL = "/bin/ksh" ];then
    ulimit -p 16384
    ulimit -n 65536
  else
    ulimit -u 16384 -n 65536
  fi
fi
```

原文注明这一段后来被注释掉了——因为它与 `limits.conf` + `pam_limits.so` 的机制重复，且 `[ $USER ="oracle" ]` 少了空格（写成 `=` 而非 `==`）在部分 shell 下会产生语法/比较异常，偶尔会报错。既然已经通过 PAM 限制了，这段可以不再启用。

#### 内核参数与资源限制的分工

```text
Oracle 进程要的资源
   │
   ├─ 共享内存（SGA）──────────► kernel.shmall  总页数（4K 一页）
   │                              kernel.shmmax  单段最大字节
   │                              kernel.shmmni  段数量上限
   │                              fs.aio-max-nr  异步 IO 请求数
   │
   ├─ 文件句柄 ─────────────────► fs.file-max    系统级总量（内核）
   │                              nofile         单用户上限（limits.conf）
   │
   ├─ 进程数 ───────────────────► nproc          单用户上限（limits.conf）
   │
   └─ 网络 ─────────────────────► ip_local_port_range  本地临时端口范围
                                  rmem_*/wmem_*        TCP 收发缓冲区

生效方式对比
  ┌──────────────────┬────────────────────┬─────────────────────────┐
  │ 配置             │ 生效时机           │ 使其生效的命令           │
  ├──────────────────┼────────────────────┼─────────────────────────┤
  │ sysctl.conf      │ 内核立即生效       │ sysctl -p               │
  │ limits.conf      │ 登录会话建立时     │ pam_limits.so + 重新登录 │
  │ /etc/profile     │ 登录 shell 启动时  │ source 或重新登录        │
  │ SELinux config   │ 重启后             │ setenforce 0 仅当前状态  │
  └──────────────────┴────────────────────┴─────────────────────────┘
```

图解说明：

- 「系统级」与「单用户级」是两个层面：`fs.file-max` 是内核给整台机器的上限，`nofile` 是给 oracle 用户的上限，两者谁小谁生效。
- `sysctl -p` 立即生效、**不需要重启**；而 `limits.conf` 靠 PAM 在登录时套用，改完必须**重新登录**才看得到效果。
- `/etc/profile` 那段 `ulimit` 与 PAM 机制重复，两处都设时以较小值为准，原文注释掉它正是为了避免互相打架。

### 步骤 7 创建安装目录及设置权限

```bash
[root@oracledb ~]# mkdir -p /opt/oracle/app/
[root@oracledb ~]# mkdir -p /opt/oracle/oradata/
[root@oracledb ~]# chmod 755 /opt/oracle/
[root@oracledb ~]# chmod 775 /opt/oracle/app/
[root@oracledb ~]# chown oracle.oinstall -R /opt/oracle/
```

`chown oracle.oinstall` 是“用户.组”的旧式写法，现代写法为 `oracle:oinstall`。这一步保证 oracle 用户对软件目录与数据目录有读写权限；`/opt/oracle/oradata/` 是预留给数据文件的目录。

### 步骤 8 设置 oracle 环境变量

```bash
[oracle@oracledb ~]$ vi ~/.bash_profile
export ORACLE_BASE=/opt/oracle/app
export ORACLE_HOME=$ORACLE_BASE/product/11.2.0/dbhome_1
export PATH=$PATH:$ORACLE_HOME/bin
export ORACLE_SID=orcl
[oracle@oracledb ~]$ source .bash_profile  #立即生效
```

注意 `PATH` 必须包含 `$ORACLE_HOME/bin`，否则 `sqlplus`、`lsnrctl`、`dbca`、`netca` 都要敲全路径。可以用 `echo $ORACLE_HOME` 验证。

### 步骤 9 关闭 SELinux

```bash
[root@oracledb ~]# sed -i "s/SELINUX=enforcing/SELINUX=disabled/" /etc/selinux/config
[root@oracledb ~]# setenforce 0
```

`setenforce 0` 只是把当前状态切成 permissive（只告警不拦截），配置文件改成 `disabled` 才是重启后彻底关闭。SELinux 的强制模式会拦截 Oracle 对 `shm`、部分目录的访问，是安装期最常见的“莫名其妙失败”来源之一。生产环境更推荐配置策略而不是直接关，具体做法超出本文范围。

### 步骤 10 关闭防火墙

```bash
[root@oracledb vsftpd]# service iptables stop
[root@oracledb vsftpd]# chkconfig iptables off
```

CentOS 6 用的是 `iptables` + `service`/`chkconfig`（CentOS 7 起换成 `firewalld` + `systemctl`）。安装期先关掉省事，装完后再按需放通 1521 端口。

### 步骤 11 设置 FTP

安装 vsftpd：

```bash
[root@oracledb ~]# yum -y install vsftpd
```

启动 vsftpd：

```bash
[root@oracledb ~]# service vsftpd start
```

配置 vsftpd：

```bash
[root@oracledb ~]# vi /etc/vsftpd/vsftpd.conf
#修改下面三项配置
chroot_local_user=YES                  #限制用户FTP连接目录为家目录
chroot_list_enable=YES
chroot_list_file=/etc/vsftpd/chroot_list
```

将 oracle 用户添加到 `chroot_list` 文件中（`chroot_list` 中的用户可以切换到其他目录）：

```bash
[root@oracledb vsftpd]# vi chroot_list
oracle
```

修改完成配置，重启 vsftpd：

```bash
[root@oracledb ~]# service vsftpd restart
```

顺带说明：`chroot_local_user=YES` + `chroot_list_enable=YES` 的组合含义是“默认所有用户都被锁在家目录，只有 chroot_list 里列出的用户可以自由切换目录”。因为安装包要放到 `/opt/oracle`，所以必须把 oracle 加进白名单。

#### chroot 白名单的两组开关组合

```text
chroot_local_user   chroot_list_enable   效果
───────────────     ──────────────────   ────────────────────────────────
   YES                   YES             默认锁家目录；chroot_list 里的用户可自由切换
   NO                    YES             默认不锁；chroot_list 里的用户被锁在家目录
   YES                   NO              全体锁家目录，chroot_list 不生效
   NO                    NO              全体不锁

本例用的是第一行：
   ┌─ 普通用户 ──► 只能看到自己的家目录（安全）
   └─ oracle  ──► 在 /etc/vsftpd/chroot_list 里 → 可切到 /opt/oracle 放安装包
                  （家目录本来就设成 /opt/oracle，所以多数情况下也不需要切换）

上传路径
   客户端 FTP ──► /opt/oracle/linux.x64_11gR2_database_1of2.zip
                  /opt/oracle/linux.x64_11gR2_database_2of2.zip
   → 解压后得到 /opt/oracle/database/runInstaller
```

图解说明：

- 两组开关是「与」的关系，容易记反：只有 `chroot_local_user` 决定「默认锁不锁」，`chroot_list_enable` 决定「名单是否生效」，名单的语义随默认值的不同而反转。
- oracle 的家目录本身就是 `/opt/oracle`，所以把安装包传到家目录是最省事的做法，不必依赖白名单切换。
- FTP 传不上去时按顺序查四件事：`vsftpd` 是否启动、SELinux 是否关、防火墙是否放行 21 端口、用户是否被 chroot 限制。

## 五、安装 Oracle

### 5.1 上传 Oracle 安装包

首先把 `linux.x64_11gR2_database_1of2.zip`、`linux.x64_11gR2_database_2of2.zip` 上传至 Oracle 家目录 `/opt/oracle`。可以用上面的 vsftpd，也可以用 scp/sftp。

### 5.2 利用 Oracle 用户登录并解压安装包

**利用 oracle 用户登录图形界面，解压文件，并执行安装**（如果不用 oracle 用户登录安装，例如从 root 用户切换到 oracle，可能会出现一些异常，例如 `$HOME`、X 授权、`DISPLAY` 环境变量不对）。

解压：

```bash
[oracle@oracledb ~]$ unzip linux.x64_11gR2_database_1of2.zip
[oracle@oracledb ~]$ unzip linux.x64_11gR2_database_2of2.zip
```

运行安装脚本：

```bash
[oracle@oracledb ~]$ cd database
[oracle@oracledb ~]$ ./runInstaller
```

> 原文的 `[root@oracledb~]# ./ runInstaller` 只是笔录时的提示符写法，实际应以 oracle 用户执行，且命令与参数之间不能有空格。

### 5.3 图形向导步骤

- **步骤 1** 输入邮件地址信息，这里也可以不输入，直接进行下一步（不填的话会提示是否跳过，选是即可）。
- **步骤 2** 选择安装数据库软件并创建数据库，也可以选择第二项仅安装数据库软件（后者适合之后用 dbca 单独建库）。
- **步骤 3** 选择版本为 Server（Enterprise Edition）。
- **步骤 4** 选择单例数据库（Single instance）。
- **步骤 5** 选择安装模式 - 高级（Advanced）。
- **步骤 6** 选择语言为英文，也可以选择中文。
- **步骤 7** 选择安装版本。
- **步骤 8** 选择安装目录，这里保持默认即可（与 ORACLE_BASE/ORACLE_HOME 环境变量一致）。
- **步骤 9** 设置实例名（Global database name / SID，如 `orcl`）。
- **步骤 10** 自动内存管理（Automatic Memory Management，AMM）。
- **步骤 11** 设置字符集为 UTF-8。**这一步要慎重**，字符集一旦建库就很难改（需要重建库或用 CSALTER 之类手段），应与业务实际需要一致。
- **步骤 12** 启用 Oracle 企业管理控制台 OEM。
- **步骤 13** 选择数据库文件的目录，保持默认值即可。
- **步骤 14** 设置自动备份（一般测试环境可以先不启用 RMAN 快速恢复区备份）。
- **步骤 15** 设置用户名密码，这里为了方便，设置了统一的密码，也可以分别设置（SYS/SYSTEM/DBSNMP/SYSMAN）。
- **步骤 16** 设置授权用户组，保持默认值即可（OSDBA=dba，OSOPER=dba）。
- **步骤 17** 检查安装包，选择忽略（前提是这些包确实已装或已有更高版本）。
- **步骤 18** 开始安装。
- **步骤 19** 安装完成后，会提示执行下面两个脚本。

### 5.4 执行 root 脚本

利用 root 用户登录，到下面的两个目录下执行脚本即可：

```bash
/opt/oracle/oraInventory/orainstRoot.sh
/opt/oracle/app/product/11.2.0/dbhome_1/root.sh
```

执行 `root.sh` 时会交互式询问本地 bin 目录，直接敲回车即可。**必须先执行 orainstRoot.sh，再执行 root.sh**，且必须在 OUI 提示的窗口里点“OK”之前完成，否则清单信息不完整。

### 5.5 向导 19 步与 root 脚本的衔接

```mermaid
flowchart TD
    A[步骤 1-7<br/>邮件/安装类型/版本/单例/高级/语言] --> B[步骤 8<br/>安装目录<br/>必须与 ORACLE_HOME 一致]
    B --> C[步骤 9-10<br/>实例名 SID + AMM 内存管理]
    C --> D[步骤 11<br/>字符集 UTF-8<br/>建库后极难改]
    D --> E[步骤 12-14<br/>OEM / 数据文件目录 / 备份]
    E --> F[步骤 15-16<br/>SYS 等口令 + OSDBA 组=dba]
    F --> G[步骤 17<br/>依赖检查<br/>确认后 Ignore All]
    G --> H[步骤 18<br/>开始安装<br/>长时间无响应先看日志]
    H --> I[步骤 19<br/>提示执行两个 root 脚本]
    I --> J["root 执行<br/>/opt/oracle/oraInventory/orainstRoot.sh"]
    J --> K["root 执行<br/>/opt/oracle/app/product/11.2.0/dbhome_1/root.sh"]
    K --> L[回到 OUI 点 OK]
    L --> M[安装完成]
    J -.->|顺序颠倒 → 清单信息不完整| K
    I -.->|用 oracle 跑会报权限错误| J
    D -.->|选错需重建库或 CSALTER| M
```

图解说明：

- 向导里真正「改不了」的决定只有两个：**步骤 8 的安装目录**（要与环境变量一致）和**步骤 11 的字符集**（建库后只能重建库或走 CSALTER 之类的补救）。
- 步骤 17 的依赖检查失败多数是版本比较误报，确认后 Ignore All 是常规操作，不要为此反复重装系统。
- 两个 root 脚本必须**按序由 root 执行**：先 `orainstRoot.sh` 建立清单信息，再 `root.sh` 完成系统级配置，用 oracle 身份跑会因权限不足失败。

## 六、验证安装

安装完毕，验证：利用 `system` 用户登录，查询 `v$tablespace` 的 `name` 字段。

```bash
[oracle@oracledb ~]$ sqlplus system/密码@orcl
SQL> select name from v$tablespace;

NAME
------------------------------
SYSTEM
SYSAUX
UNDOTBS1
TEMP
USERS
```

能正常返回这五个默认表空间，说明实例已经启动并且可正常查询。再补两条常用检查：

```sql
SQL> select instance_name, status from v$instance;   -- 实例名与状态
SQL> select banner from v$version;                    -- 版本信息
```

如果监听还没起，可以执行：

```bash
[oracle@oracledb ~]$ lsnrctl status   #查看状态
[oracle@oracledb ~]$ lsnrctl start    #启动监听
```

### 6.1 验证从里到外的四层

```text
第 1 层  软件装上了吗？
   ls /opt/oracle/app/product/11.2.0/dbhome_1/bin | head
   → 有 sqlplus / lsnrctl / dbca / netca

第 2 层  实例起来了吗？
   sqlplus system/密码@orcl
   SQL> select instance_name, status from v$instance;
   → orcl | OPEN
   SQL> select name from v$tablespace;
   → SYSTEM / SYSAUX / UNDOTBS1 / TEMP / USERS

第 3 层  监听注册了吗？
   lsnrctl status
   → Instance "orcl", status READY, has 1 handler(s)

第 4 层  远程连得上吗？
   客户端 telnet <IP> 1521  → 黑屏闪烁 = 通
   或 sqlplus user/pwd@IP:1521/orcl

   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
   │ 软件    │──►│ 实例    │──►│ 监听    │──►│ 客户端  │
   │ 已安装  │   │ OPEN    │   │ READY   │   │ 可连接  │
   └─────────┘   └─────────┘   └─────────┘   └─────────┘
        ↑             ↑             ↑             ↑
     ls bin/      v$instance   lsnrctl status  telnet 1521
```

图解说明：

- 四层是逐层依赖的：软件没装好实例无从谈起，实例没 OPEN 监听上不会显示 READY，监听没注册客户端必然连不上。
- `v$tablespace` 返回五个默认表空间（SYSTEM/SYSAUX/UNDOTBS1/TEMP/USERS）是最直观的「实例可用」信号。
- 停在第 4 层时，按「网络 → 端口/防火墙 → 监听状态 → 连接串」顺序排查，别一上来就怀疑数据库本身。

## 七、常见问题与注意事项

1. **Oracle Net Configuration Assistant failed**：几乎都是 `/etc/hosts` 里主机名与 IP 映射不对，或主机名解析不到。检查 `hostname` 与 `ping <主机名>`。
2. **依赖包检查不通过**：很多时候是系统已装更高版本，OUI 的版本比较是字符串式的，会误报“低于要求”。确认包确实存在且版本更高后可以忽略（Ignore All）。
3. **runInstaller 启动就报错**：检查是否用 oracle 用户在图形会话中执行、`DISPLAY` 是否正确、是否有 X 授权；root 直接跑会失败。
4. **FTP 连不上**：确认 vsftpd 已启动、selinux 已关、防火墙已关、用户是否被 chroot 限制。
5. **磁盘空间**：30G 仅够装软件加一个小库，数据量大时务必按业务评估 `/opt/oracle/oradata` 所在分区。
6. **密码太简单**：`passwd` 会警告，直接再输一遍确认即可。
7. **切勿混用 root 与 oracle**：解压、运行安装器、后续建库都应该在 oracle 用户下做，否则会留下 root 属主的文件，导致后续补丁/升级失败。
8. **版本敏感性**：本文基于 CentOS 6.5 + Oracle 11g R2。Oracle 11g R2 官方并未认证 CentOS 7/8，11.2.0.1 与 11.2.0.4 的依赖包清单也不完全一致，具体以对应版本的官方安装文档为准。

## 八、小结

整条链路可以概括为六件事：**定主机名与 hosts → 装依赖包 → 建用户组与用户 → 调内核参数与资源限制 → 建目录并配环境变量 → 用 OUI 图形安装并跑 root 脚本**。其中“主机名解析”“用户组与权限”“内核参数 + PAM 限制”是最容易出错也最值得反复核对的三块。装完用 `sqlplus` 查一次 `v$tablespace` 确认实例可用，再按需放通防火墙 1521 端口、配置 `listener.ora`/`tnsnames.ora`，这套环境就可以长期使用了。

## 相关笔记

- [oracle-centos6.5安装oracle11g](oracle-centos65-oracle11g-install.md)
- [oracle-centos7.0_x86_64安装oracle](oracle-centos70-x8664-install.md)
- [oracle-命令行sqlplus登陆](oracle-sqlplus-cli-login.md)
- [oracle-导数据操作步骤](oracle-data-import-steps.md)
- [oracle-忘记密码](oracle-forgot-password.md)
