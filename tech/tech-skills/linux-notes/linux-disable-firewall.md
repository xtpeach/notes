---
title: Linux<关闭防火墙>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<关闭防火墙>

> **一句话**：「关防火墙」其实是两件事——`stop`（当前不拦）与 `disable`（开机不启），永久关闭必须两者都做；生产环境的正确姿势是保留防火墙、只放行端口。

## 防火墙的分层结构

```mermaid
flowchart TD
    subgraph 用户态 管理工具
      F[firewalld<br/>zone / service 概念<br/>运行时热更新]
      I[iptables<br/>表 → 链 → 规则]
      N[nftables<br/>现代前端，一表管 v4+v6]
      U[ufw<br/>Ubuntu 的简单封装]
    end
    subgraph 内核态
      NF[netfilter 框架<br/>在网络栈上挂 hook 点]
      H1[PREROUTING]
      H2[INPUT]
      H3[FORWARD]
      H4[OUTPUT]
      H5[POSTROUTING]
      NF --> H1
      NF --> H2
      NF --> H3
      NF --> H4
      NF --> H5
    end
    F -->|调用| I
    F -->|或调用| N
    I --> NF
    N --> NF
    U --> I
    U --> N
```

图解说明：

- 真正决定「包放不放行」的是内核里的 **netfilter**；iptables / nftables / firewalld / ufw 都只是**写规则的界面**。
- firewalld 自己不实现过滤，它在底层调用 iptables 或 nftables，因此 `firewall-cmd --reload` 可能覆盖你手工 `iptables -I` 加的规则。
- 这也解释了为什么「不同发行版关防火墙的命令完全不同」——换的是前端，不是机制。

## 一、背景与适用场景

在 Linux 运维和开发过程中，「关掉防火墙」是一个高频但也高风险的操作。常见需要关闭或调整防火墙的场景有：

- 在虚拟机（VMware / VirtualBox / 云主机）里搭建实验环境，宿主机与虚拟机之间互相 ping 不通、端口访问不通，临时排查是否为防火墙拦截；
- 本机部署了 Web、MySQL、Redis、SSH 跳板等服务，外部机器连不上，需要放行端口；
- 搭建集群（Kubernetes、大数据、Hadoop）时，各节点之间需要大量内部端口互通。

需要强调的是：**生产环境不要简单粗暴地关闭防火墙**。正确做法是保留防火墙服务，只按需放行（open）具体端口与来源 IP。本笔记先讲清原理，再给出原笔记中记录的两代命令体系（`iptables`/`service` 与 `firewalld`/`systemctl`），并说明「临时关闭」与「永久关闭」的本质区别。

## 二、核心概念：Linux 防火墙的演进

Linux 的防火墙并不是一个单一软件，而是「内核态 + 用户态」的组合：

1. **内核态**：`netfilter` 框架，是内核网络栈里的钩子（hook）机制，报文在流入、转发、流出时会经过这些挂载点。真正的包过滤动作发生在这里。
2. **用户态（第一代）**：`iptables`，用命令行维护一组规则表（`filter`、`nat`、`mangle` 等），每张表里是若干链（`INPUT`、`FORWARD`、`OUTPUT`、`PREROUTING`、`POSTROUTING`）。
3. **用户态（第二代）**：`nftables`，新一代前端，语法更统一，性能更好，CentOS 8 / RHEL 8 起成为默认，Debian 10+ 也已切换。
4. **用户态（封装层）**：`firewalld`，CentOS 7 / RHEL 7 起引入的动态防火墙管理服务。它自身并不实现过滤，而是**在底层调用 iptables 或 nftables**，引入了「区域（zone）」和「服务（service）」的概念，规则可以运行时热更新而不断开已有连接。

因此「关闭防火墙」在不同发行版上对应完全不同的命令：

| 发行版 / 年代 | 防火墙前端 | 服务管理方式 | 默认防火墙服务名 |
| --- | --- | --- | --- |
| CentOS 5/6、RHEL 5/6 | iptables | SysVinit（`service` / `chkconfig`） | `iptables` |
| CentOS 7/8、RHEL 7/8/9 | firewalld（底层 nftables/iptables） | systemd（`systemctl`） | `firewalld` |
| Ubuntu / Debian | ufw（封装）或直接 nftables | systemd | `ufw` |

> 说明：不同小版本、不同镜像可能预装的服务不同，**以具体版本为准**。Ubuntu 系的 `ufw` 命令（`ufw status` / `ufw disable` / `ufw allow 3306/tcp`）不在本笔记讨论范围，但原理相同。

## 三、两个关键概念：停止服务 vs 禁止开机自启

原笔记把命令分成「即时生效，重启后失效」和「永久性生效」两类，这正是初学者最容易混淆的地方。对应到 systemd 上是两件事：

- `systemctl stop firewalld`：立即停止服务，规则被清空，**重启后失效**（因为开机自启没变）。
- `systemctl disable firewalld`：取消开机自启，**当前正在运行的服务不受影响**，重启后才不再启动。
- `systemctl disable --now firewalld`（或先 disable 再 stop）：既不自启，也立刻停掉，这才是「永久关闭」的完整含义。

SysVinit 时代同理：`service iptables stop` 是即时停止，`chkconfig iptables off` 是取消开机自启。

```text
报文在本机经过的链路（filter 表视角）

   网卡收到包
       │
       ▼
  ┌─────────────┐
  │ PREROUTING  │  （nat 表主要在这里做 DNAT）
  └──────┬──────┘
         │ 路由判断：目标是本机吗？
    ┌────┴─────────────┐
    │是                │否（要转发给别的机器）
    ▼                  ▼
┌────────┐      ┌──────────┐
│ INPUT  │      │ FORWARD  │  ← 本机只开服务时，FORWARD 通常用不到
└───┬────┘      └────┬─────┘
    │                │
    ▼                ▼
 本机应用          ┌──────────────┐
（监听端口）        │ POSTROUTING  │  （nat 表在这里做 SNAT/MASQUERADE）
    │                └──────┬───────┘
    ▼                       ▼
┌────────┐                 网卡发出
│ OUTPUT │  本机发出的包先过这里
└────────┘

链内匹配规则：自上而下逐条比对，命中即执行该规则的动作（ACCEPT / DROP / REJECT）
             全部未命中 → 执行该链的默认策略（policy）
             ⚠ 一旦前面有一条 -j DROP，后面的放行规则永远不会生效
```

图解说明：

- 别人访问本机服务走 **INPUT** 链；本机主动外连走 **OUTPUT**；只有本机当路由器时 FORWARD 才有意义。
- 规则是「自上而下、命中即返回」，所以「放行规则加在 DROP 之后」是最典型的「配了没用」原因。
- `-I` 插到链首（优先级最高）、`-A` 追加到链尾，排查时用 `iptables -L -n -v --line-numbers` 看行号。

所以原笔记里第 5 条「永久关闭后重启」的正确理解是：**先 stop + disable，然后重启机器验证**。原笔记标注为「暂时还没有试过」，这里补齐验证方法：重启后执行 `systemctl is-enabled firewalld`，输出 `disabled`；再执行 `systemctl is-active firewalld`，输出 `inactive`。

### 3.1 stop 与 disable 的二维矩阵

```mermaid
stateDiagram-v2
    [*] --> 运行中且自启
    运行中且自启 --> 已停止但仍自启: systemctl stop firewalld<br/>（重启后自动恢复）
    已停止但仍自启 --> 运行中且自启: systemctl start firewalld
    运行中且自启 --> 运行中但不自启: systemctl disable firewalld<br/>（此刻仍在拦，重启后才彻底关）
    运行中但不自启 --> 运行中且自启: systemctl enable firewalld
    运行中但不自启 --> 已停止且不自启: systemctl stop<br/>或直接 disable --now
    已停止但仍自启 --> 已停止且不自启: systemctl disable firewalld
    已停止且不自启 --> [*]: 这才是「永久关闭」
```

图解说明：

- 「当前是否运行」和「开机是否自启」是**两个独立维度**，只做其中一个都会留下「重启后复活」或「现在还在拦」的意外。
- `systemctl disable` **不会**停掉正在运行的服务，这是最常见的误解；想一步到位用 `disable --now`。
- 验证必须成对：`is-active`（当前）与 `is-enabled`（自启），只有两者分别是 `inactive` 与 `disabled` 才算真正关闭。

## 四、详细用法：按代际分类

### 4.1 旧版（CentOS 6 及更早）：iptables + service/chkconfig

原笔记记录的方法：

```bash
# 1. 永久性生效（控制开机自启）
chkconfig iptables on     # 开启开机自启
chkconfig iptables off    # 关闭开机自启

# 2. 即时生效，重启后失效（控制当前运行状态）
service iptables start    # 启动
service iptables stop     # 停止

# 3. 查看防火墙状态
service iptables status
```

`chkconfig` 的本质是维护 `/etc/rc.d/rc[0-6].d/` 下指向 `/etc/rc.d/init.d/iptables` 的符号链接（`S` 开头表示启动、`K` 开头表示停止），从而决定各运行级别（runlevel）下服务是否自动拉起。

`service iptables status` 的典型输出（返回码为 0 表示运行中）：

```text
Table: filter
Chain INPUT (policy ACCEPT)
num  target   prot opt source    destination
1    ACCEPT   all  --  0.0.0.0/0 0.0.0.0/0  state RELATED,ESTABLISHED
...
```

原笔记特别提示：**这些操作需要 root 用户**（或 `sudo`）。非 root 执行会报 `Permission denied` 或 `must be root`。

### 4.2 新版（CentOS 7 及以后）：firewalld + systemctl

原笔记记录的方法：

```bash
# 1. 查看防火墙状态
systemctl status firewalld
service iptables status      # 兼容写法：service 会转调 systemctl

# 2. 暂时关闭防火墙
systemctl stop firewalld
service iptables stop

# 3. 永久关闭防火墙
systemctl disable firewalld
chkconfig iptables off

# 4. 重启防火墙
systemctl enable firewalld
service iptables restart

# 5. 永久关闭后重启（验证）
# 先 stop + disable，再 reboot，之后用 is-enabled / is-active 确认
```

`systemctl status firewalld` 的典型输出：

```text
● firewalld.service - firewalld - dynamic firewall daemon
     Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled)
     Active: active (running) since Mon 2024-01-08 09:12:33 CST; 3h 20min ago
       Docs: man:firewalld(1)
   Main PID: 1024 (firewalld)
      Tasks: 2 (limit: 4915)
     Memory: 32.1M
```

其中 `Active:` 一行是判断关键：`active (running)` 表示运行中，`inactive (dead)` 表示已停止。

> 注意 `systemctl enable firewalld` 只是**恢复开机自启**，并不会立刻启动服务；若要立刻启动需要 `systemctl start firewalld`。原笔记把 `enable` 写在「重启防火墙」条目下，实际执行时建议写成 `systemctl restart firewalld`（重启当前服务）或 `systemctl enable --now firewalld`（启用并立即启动）。

### 4.3 推荐的「不关防火墙」替代方案：放行端口

比关闭防火墙更安全的做法是放行指定服务/端口。

firewalld（CentOS 7+）：

```bash
# 查看当前区域与已放行服务
firewall-cmd --state                       # running / not running
firewall-cmd --get-default-zone            # 例如 public
firewall-cmd --list-all                    # 查看该区域全部配置

# 临时放行（重启失效）
firewall-cmd --add-port=3306/tcp
firewall-cmd --add-service=http

# 永久放行（写入配置文件，需 reload 才立即生效）
firewall-cmd --permanent --add-port=3306/tcp
firewall-cmd --reload

# 撤销
firewall-cmd --permanent --remove-port=3306/tcp
firewall-cmd --reload
```

iptables（CentOS 6 或手动模式）：

```bash
# 在 INPUT 链追加一条放行 3306 的规则
iptables -I INPUT -p tcp --dport 3306 -j ACCEPT
# 查看规则（带行号）
iptables -L INPUT -n --line-numbers
# 保存规则（CentOS 6 及以前）
service iptables save
```

> `iptables -I` 是插入到链首（立即生效但优先级最高），`iptables -A` 是追加到链尾。改动只是内存中的规则，重启后丢失，必须 `service iptables save`（写入 `/etc/sysconfig/iptables`）或使用 `iptables-save > /etc/sysconfig/iptables` 持久化。

### 4.4 放行端口的完整流程与「临时/永久」区别

```mermaid
flowchart TD
    A[需要让外部访问 3306] --> B{先确认服务在监听吗?}
    B -->|ss -lntp 显示 127.0.0.1:3306| B1[先改 bind-address=0.0.0.0<br/>这与防火墙无关]
    B -->|0.0.0.0:3306| C{防火墙在跑吗?}
    C -->|systemctl is-active = inactive| C1[防火墙没开<br/>问题在别处：SELinux / 安全组 / 路由]
    C -->|active| D[临时放行验证<br/>firewall-cmd --add-port=3306/tcp]
    D --> E{外部能连上吗?}
    E -->|能| F[确认是防火墙问题<br/>改为永久放行]
    E -->|不能| G[不是防火墙<br/>查 SELinux / 安全组 / 监听地址]
    F --> H[firewall-cmd --permanent --add-port=3306/tcp]
    H --> I[firewall-cmd --reload<br/>★ 只加 --permanent 不 reload 不生效]
    I --> J[firewall-cmd --list-ports 复核]
    J --> K[更安全：加 rich rule 限定来源网段]
```

图解说明：

- 「先临时验证、再永久放行」比一上来就 `disable` 安全得多：既能确认问题归属，又不会让机器长时间裸奔。
- `--permanent` 只写配置文件，**必须 `--reload` 才立即生效**；只执行 `--permanent` 那条是最常见的「success 但不生效」。
- 最后一步用 rich rule 限定来源网段（如只允许运维网段访问 22），是生产环境的基本要求。

## 五、典型示例：排查「本机服务外部访问不到」

场景：虚拟机（CentOS 7）里启动了 MySQL，宿主机 Navicat 连不上，怀疑防火墙。

```bash
# 1) 确认 MySQL 在监听，且监听到 0.0.0.0 而不是 127.0.0.1
ss -lntp | grep 3306
# 输出示例：
# LISTEN 0 128 0.0.0.0:3306 0.0.0.0:* users:(("mysqld",pid=1234,fd=25))
# 若显示 127.0.0.1:3306，则防火墙无关，是 MySQL bind-address 配置问题

# 2) 确认防火墙状态
systemctl is-active firewalld
# 输出 active 说明防火墙在运行

# 3) 临时关闭验证是不是防火墙拦的（验证完立刻恢复）
systemctl stop firewalld
# 宿主机再次连接，能连上 → 说明确实是防火墙问题

# 4) 正确做法：恢复防火墙，只放行 3306
systemctl start firewalld
firewall-cmd --permanent --add-port=3306/tcp
firewall-cmd --reload
firewall-cmd --list-ports
# 输出：3306/tcp
```

这个「先临时关闭定位问题 → 再精确放行」的流程，比一上来就 `disable` 安全得多。

## 六、常见问题与注意事项

1. **不要在生产环境执行 `systemctl disable firewalld`**。一旦失去防护，暴露在公网的机器会在很短时间内被扫描并尝试爆破 SSH（22 端口）。若确实要关，至少限制在安全组/内网环境，并保证 SSH 端口已改非默认 + 禁用密码登录。
2. **关闭防火墙后仍然连不上**。说明问题不在防火墙，常见原因有：服务只监听了 `127.0.0.1`（检查 `ss -lntp`）、SELinux 拦截（`getenforce` 为 `Enforcing` 时需 `setsebool` 或临时 `setenforce 0` 验证）、路由/网段不通（`ping` / `traceroute`）、云平台安全组未放行。
3. **`service iptables status` 在新系统上报错**。CentOS 7+ 往往没有 `iptables.service`，`service iptables status` 会提示 `Unit iptables.service could not be found`。此时应改用 `systemctl status firewalld`，或先 `systemctl status iptables` 确认是否存在。
4. **`chkconfig` 在新系统上不存在**。systemd 时代应使用 `systemctl enable/disable`，或用 `systemctl list-unit-files | grep firewall` 查看可用的单元。
5. **firewalld 与 iptables 不要混用**。firewalld 默认接管规则，手工执行 `iptables -I` 追加的规则可能在 `firewall-cmd --reload` 或服务重启后被覆盖。建议二选一。
6. **规则顺序敏感**。iptables 链是自上而下匹配，命中即返回；一旦前面有一条 `-j DROP`，后面放行规则永远不会生效。排查时用 `iptables -L -n -v --line-numbers`。
7. **必须 root 权限**。原笔记已注明；实际执行可用 `sudo` 前缀，或先 `su -` 切换到 root。
8. **忘记恢复**。临时 `stop` 后若忘记 `start`，机器重启前一直裸奔。养成用 `is-active` 复查的习惯。

### 6.9 常见误区对比表

| 误区 | 实际行为 | 正确做法 |
| --- | --- | --- |
| `systemctl disable firewalld` 就等于关闭防火墙 | 只取消开机自启，**当前服务仍在运行、仍在拦包** | `systemctl disable --now firewalld`，或 disable 后再 stop |
| 加了 `--permanent` 规则就生效了 | 只写入配置，运行时规则未变 | 再执行 `firewall-cmd --reload`，并用 `--list-ports` 复核 |
| 放行规则写在 DROP 规则后面也没关系 | 链是自上而下匹配，命中 DROP 即返回，后面的放行永不生效 | 用 `-I` 插到链首，或用 `--line-numbers` 调整顺序 |
| firewalld 和 iptables 可以混着用 | firewalld 会在 reload/重启时重建规则，覆盖手工 iptables 规则 | 二选一；改用 firewalld 时清掉手工 iptables 规则 |
| 关了防火墙外部就能访问 | 还可能卡在监听地址（127.0.0.1）、SELinux、云安全组 | 按「监听 → 防火墙 → SELinux → 安全组 → 路由」顺序排查 |
| `ufw enable` 之后 SSH 肯定能连 | 未显式放行 22 可能把自己关在门外 | 先 `ufw allow 22/tcp` 再 enable |
| 临时 stop 排查完就忘了恢复 | 机器在重启前一直无防护 | 用 `systemctl is-active` 复查，养成收尾检查习惯 |

图解说明：

- 前两行是「命令语义误解」，占实际故障的很大比例：`disable` 不停止、`--permanent` 不生效。
- 第三、四行是「规则顺序与工具混用」，表现为「规则明明在却没用」。
- 后三行是「把防火墙当成唯一原因」，实际链路还有监听地址、SELinux、云安全组多层。

## 七、firewalld 的区域（zone）与服务（service）机制

理解 firewalld 的关键是「区域」概念：每块网卡被绑定到一个 zone，不同 zone 预设了不同的信任级别。

常见预定义 zone（由不信任到信任）：

| 区域 | 默认策略 | 典型用途 |
| --- | --- | --- |
| `drop` | 丢弃所有入站包，不回应 | 面向完全不可信的网络 |
| `block` | 拒绝入站并返回 ICMP 拒绝 | 明确拒绝 |
| `public` | 只放行 ssh、dhcpv6-client 等少量服务 | **默认区域**，适合公网/不可信网络 |
| `external` | 适合做 NAT 的外网接口 | 网关机器 |
| `work` | 信任同网段大部分流量 | 办公网 |
| `home` | 更信任 | 家用网络 |
| `internal` | 更信任 | 内网 |
| `trusted` | 接受所有连接 | 完全可信 |

常用区域操作：

```bash
# 查看默认区域与网卡绑定的区域
firewall-cmd --get-default-zone
firewall-cmd --get-active-zones
# 输出示例：
# public
#   interfaces: ens33

# 把网卡改绑到 trusted
firewall-cmd --permanent --zone=trusted --change-interface=ens33
firewall-cmd --reload

# 查看 public 区域预置放行的服务
firewall-cmd --list-services --zone=public
# 输出示例：dhcpv6-client ssh

# 查看系统预置支持哪些服务名
firewall-cmd --get-services
# 输出：amanda-client amanda-k5-client bacula bacula-client cockpit dhcp dhcpv6 dns docker ...

# 放行服务（永久）
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
```

为什么优先用 `--add-service=xxx` 而不是 `--add-port=xxx/tcp`？因为 service 是「带协议与端口的语义化封装」，例如 `http` = `80/tcp`、`https` = `443/tcp`、`mysql` 可能包含 `3306/tcp`。用 service 名更容易维护和审计，团队成员一看就懂。若服务是自定义端口，则必须用 `--add-port`。

### 7.1 限定来源 IP 放行（更安全）

```bash
# 只允许 192.168.145.0/24 网段访问 3306
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.145.0/24" port protocol="tcp" port="3306" accept'
firewall-cmd --reload

# 只允许某台机器访问
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.145.160" port protocol="tcp" port="22" accept'
firewall-cmd --reload

# 查看与删除 rich rule
firewall-cmd --list-rich-rules
firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="192.168.145.0/24" port protocol="tcp" port="3306" accept'
```

`rich rule`（丰富规则）是 firewalld 里表达力最强的语法，可组合源地址、目的地址、端口、协议、动作（`accept`/`reject`/`drop`）以及日志记录（`log`）。生产环境强烈建议用 rich rule 把 SSH 端口限制在运维网段。

## 八、其他发行版：ufw 与 nftables 速览

原笔记只涉及 iptables 与 firewalld，但同一件事在其他发行版上写法不同，这里做最小补充（**具体语法以发行版文档为准**）。

**Ubuntu 的 ufw（Uncomplicated Firewall）**：

```bash
ufw status verbose        # 查看状态与规则
ufw enable                 # 启用（会默认放行已建立的连接与 SSH）
ufw disable                # 关闭
ufw allow 3306/tcp         # 放行端口
ufw allow from 192.168.1.0/24 to any port 3306   # 限定来源网段
ufw deny 23/tcp            # 拒绝
ufw delete allow 3306/tcp  # 删除规则
```

ufw 是 iptables/nftables 的前端封装，设计目标是「简单」。注意 `ufw enable` 之后 SSH 若未显式放行可能被挡在外面，执行前先确认 `ufw allow 22/tcp`。

**nftables（现代前端）**：

```bash
nft list ruleset                      # 列出全部规则
nft add rule inet filter input tcp dport 3306 accept   # 放行 3306
nft delete rule inet filter input handle 5             # 按 handle 删除
nft list ruleset > /etc/nftables.conf                  # 持久化（注意是覆盖写）
systemctl enable --now nftables
```

nftables 的优势：一张表里可以同时处理 IPv4 与 IPv6（`inet` 族）、支持集合（set）与映射（map），规则数量大时性能更好。

## 九、防火墙与 SELinux、云安全组的关系

排查「访问不通」时，防火墙只是其中一环。完整链路上还有：

1. **监听地址**：服务是否只绑在 `127.0.0.1`（用 `ss -lntp` 检查）；
2. **主机防火墙**：iptables / firewalld / nftables（本笔记主题）；
3. **SELinux**（CentOS/RHEL 系）：即使端口放行，SELinux 也可能因上下文标签阻止访问。例如 httpd 默认不允许连接非标准端口，需 `semanage port -a -t http_port_t -p tcp 8080`；MySQL 的数据目录标签不对也会被拒。排查时 `getenforce` 看是否 `Enforcing`，`ausearch -m avc -ts recent` 查最近的拒绝记录；
4. **云平台安全组**（ECS 的安全组、AWS Security Group）：在主机外侧再拦一层，**主机内关掉防火墙也无效**，必须在控制台放行；
5. **中间设备**：虚拟机 NAT 端口转发、宿主机 Windows 防火墙、交换机 ACL、公司内网代理。

排查口诀：**先本机自连（`curl localhost:port`）→ 再本机查监听 → 再查主机防火墙 → 再查 SELinux → 再查安全组/网络设备 → 最后查路由与 DNS**。哪一层开始失败，问题就在那一层。

## 十、运维决策清单

在按下回车前，逐条确认：

- [ ] 这是测试环境还是生产环境？生产环境是否可以用「放行端口」替代「关闭防火墙」？
- [ ] 是否已用 `ss -lntp` 确认服务监听在需要的地址上？
- [ ] 若要放行端口，是否用了 `--permanent` + `--reload`，并用 `--list-ports` 复核？
- [ ] 放行规则是否限制了来源网段（rich rule）？
- [ ] SSH（22）是否保证可达，避免把自己关在门外？
- [ ] 若执行 `disable`，是否同时执行了 `stop`（或用 `--now`）？
- [ ] 操作完成后是否用 `systemctl is-active` / `is-enabled` 复核了预期状态？
- [ ] 是否记录了变更（哪台机器、什么时间、改了什么、为什么），便于回滚与交接？

## 十一、错误信息对照表

执行防火墙相关命令时，常见报错与原因如下，逐条对照可快速定位：

| 报错信息 | 原因 | 处理 |
| --- | --- | --- |
| `Unit firewalld.service could not be found.` | 系统用的是 iptables/nftables，或防火墙服务未安装 | `systemctl list-unit-files \| grep -E "firewalld\|iptables\|nftables"` 确认实际服务 |
| `Failed to stop firewalld.service: Access denied` | 不是 root | 加 `sudo` 或 `su -` |
| `FirewallD is not running` | 服务已停止，仍在执行 `--list-*` | `systemctl start firewalld` 后再执行 |
| `Warning: ALREADY_ENABLED: 3306:tcp` | 该端口已放行 | 用 `firewall-cmd --list-ports` 确认即可 |
| `Warning: NOT_ENABLED: 3306:tcp` | 端口本来就没放行，无需移除 | 忽略 |
| `success` 但规则不生效 | 只加了 `--permanent` 忘记 `--reload` | 执行 `firewall-cmd --reload` 或改用不带 `--permanent` 的即时命令 |
| 客户端报 `Connection timed out` | 报文被 DROP（无任何回应） | 检查是否为 `drop` 区域或 iptables 中有 DROP 规则 |
| 客户端报 `Connection refused` | 主机收到报文但端口无监听 | 不是防火墙问题，用 `ss -lntp` 查服务 |
| `iptables: command not found` | 未安装或被 nftables 取代 | 用 `nft`/`firewall-cmd` 替代 |

区分 `timeout` 与 `refused` 是排查的关键分叉点：**超时通常是被丢包（防火墙、路由、安全组），拒绝通常是目标端口没有服务在听**。

### 11.1 从客户端现象反推问题层

```mermaid
flowchart TD
    A[客户端连不上] --> B{报什么错?}
    B -->|Connection timed out<br/>长时间无响应| C[报文被丢在某处]
    C --> C1[主机防火墙 DROP<br/>iptables -L -n -v 看]
    C --> C2[云安全组未放行<br/>主机内关防火墙也无效]
    C --> C3[路由/网段不通<br/>ping / traceroute]
    B -->|Connection refused<br/>立刻返回| D[报文到了主机，但端口没服务]
    D --> D1[服务没启动<br/>systemctl status]
    D --> D2[只监听 127.0.0.1<br/>ss -lntp 确认]
    D --> D3[端口写错]
    B -->|能连但行为异常| E{现象}
    E -->|偶发超时| E1[规则顺序 / 来源限制<br/>rich rule 只放了某网段]
    E -->|Permission denied| E2[SELinux 拦截<br/>getenforce / ausearch]
    B -->|本机能连，外部不能| F[本机 curl localhost 正常<br/>→ 问题在网络层或防火墙，不在应用]
```

图解说明：

- **timeout 与 refused 是最关键的分叉**：超时=包被丢弃（防火墙/安全组/路由），拒绝=包到了但没人监听（服务问题）。
- 「本机能连、外部不能」这一条能立刻排除应用自身问题，把排查范围缩小到监听地址与网络路径。
- SELinux 与云安全组是最容易被漏掉的两层：前者在内核里拦，后者根本在主机之外。

## 十二、临时关闭与永久关闭的命令速查

最后给一张对照表，便于按环境快速取用（**所有命令均需 root 权限**）：

| 目的 | SysVinit（旧系统） | systemd（新系统） |
| --- | --- | --- |
| 查看状态 | `service iptables status` | `systemctl status firewalld` |
| 暂时关闭 | `service iptables stop` | `systemctl stop firewalld` |
| 恢复运行 | `service iptables start` | `systemctl start firewalld` |
| 重启服务 | `service iptables restart` | `systemctl restart firewalld` |
| 禁止开机自启 | `chkconfig iptables off` | `systemctl disable firewalld` |
| 恢复开机自启 | `chkconfig iptables on` | `systemctl enable firewalld` |
| 彻底永久关闭 | `service iptables stop` + `chkconfig iptables off` | `systemctl disable --now firewalld` |
| 验证自启状态 | `chkconfig --list \| grep iptables` | `systemctl is-enabled firewalld` |
| 验证运行状态 | `service iptables status` | `systemctl is-active firewalld` |
| 放行端口 | `iptables -I INPUT -p tcp --dport 3306 -j ACCEPT` + `service iptables save` | `firewall-cmd --permanent --add-port=3306/tcp` + `firewall-cmd --reload` |

## 十三、小结

```mermaid
mindmap
  root((防火墙))
    机制
      内核 netfilter
      链 INPUT FORWARD OUTPUT
      自上而下命中即返回
    前端演进
      iptables CentOS6
      firewalld CentOS7
      nftables CentOS8
      ufw Ubuntu
    两个维度
      stop 即时
      disable 自启
      永久关闭两者都做
    推荐姿势
      保留防火墙
      放行端口
      rich rule 限来源
      permanent + reload
    排查
      timeout 丢包
      refused 无监听
      SELinux
      云安全组
    易错点
      disable 不停止
      permanent 不 reload
      规则顺序
      工具混用
```

图解说明：

- 六个分支对应「原理 → 工具 → 命令语义 → 正确做法 → 排查 → 坑」，是一条完整的认知链。
- 最需要形成肌肉记忆的是「两个维度」与「permanent + reload」，它们解释了绝大多数「我明明执行了」的问题。
- 生产环境的标准答案是：保留防火墙 + 放行端口 + rich rule 限定来源，而不是关掉。



- Linux 防火墙 = 内核 `netfilter` + 用户态前端；老系统用 `iptables` + `service/chkconfig`，CentOS 7+ 用 `firewalld` + `systemctl`，新内核上是 `nftables`。
- **即时生效**看 `stop/start/restart`（`service` 或 `systemctl stop`），**永久生效**看自启（`chkconfig off` 或 `systemctl disable`），两者是独立维度，永久关闭必须两者都做。
- 查看状态：`service iptables status`、`systemctl status firewalld`，快速判断用 `systemctl is-active` / `is-enabled`。
- 生产环境优先「放行端口」而不是「关闭防火墙」：`firewall-cmd --permanent --add-port=3306/tcp && firewall-cmd --reload`。
- 关了还连不上，多半是监听地址、SELinux、路由或云安全组的问题，按第 5 节的排查顺序逐项验证。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
