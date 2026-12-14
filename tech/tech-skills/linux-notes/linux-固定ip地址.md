---
title: Linux<固定ip地址>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<固定ip地址>

## 一、背景与适用场景

Linux 服务器在局域网或虚拟机环境里默认通常使用 DHCP（Dynamic Host Configuration Protocol，动态主机配置协议）获取 IP。DHCP 的问题是地址可能变化：虚拟机重启、网络服务重启、DHCP 租约到期重新分配后，IP 就变了。这会带来一连串麻烦：

- 客户端（Navicat、Xshell、浏览器）保存的连接地址失效；
- 集群节点互相按 IP 配置的 `/etc/hosts`、配置文件全部错位；
- 端口转发、iptables/firewalld 白名单、安全组规则失效；
- 运维脚本里写死的 IP 指向了别的机器。

「固定 IP 地址」（也叫静态 IP，Static IP）就是把地址写死在网卡配置文件里，让它不随 DHCP 变化。这是运维的基本功。

> 注意：这里的「固定」是**本机自行指定**，与 DHCP 侧的「地址绑定（reservation）」不是一回事。后者是在 DHCP 服务器上把 MAC 与 IP 绑定，由服务器每次都分配同一个地址。两种方式都能达到「IP 不变」的效果，本笔记讲前者。

## 二、核心概念：网卡配置文件里各参数含义

原笔记给出的做法是进入 `/etc/sysconfig/network-scripts/` 目录，直接编辑网卡配置文件（CentOS/RHEL 系，文件名形如 `ifcfg-ens33`、`ifcfg-eth0`）。

原笔记记录的完整配置内容：

```ini
TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=static
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=ens33
UUID=4b630cbf-975e-427a-8a95-fa560e8f8ccd
DEVICE=ens33
ONBOOT=yes
IPADDR=192.168.145.160
GATEWAY=192.168.145.2
NETMASK=255.255.255.0
DNS1=8.8.8.8
```

逐项含义：

| 参数 | 取值 | 含义 |
| --- | --- | --- |
| `TYPE` | `Ethernet` | 网络类型，Ethernet 表示有线以太网；另有 `Bridge`（网桥）、`Bond`（绑定）等 |
| `PROXY_METHOD` | `none` | 代理方式，无代理时保持 `none` |
| `BROWSER_ONLY` | `no` | 是否仅供浏览器使用，`no` 表示常规网卡 |
| `BOOTPROTO` | `static` | **关键项**：地址获取方式。`static` 静态、`dhcp` 动态、`none` 不使用启动协议 |
| `DEFROUTE` | `yes` | 是否把该网卡作为默认路由出口 |
| `IPV4_FAILURE_FATAL` | `no` | IPv4 配置失败时是否视为致命错误（若为 `yes`，失败则整个网络服务启动失败） |
| `IPV6INIT` | `yes` | 是否初始化 IPv6 |
| `IPV6_AUTOCONF` | `yes` | 是否启用 IPv6 自动配置（基于 RA 报文） |
| `IPV6_DEFROUTE` | `yes` | 是否作为 IPv6 默认路由 |
| `IPV6_FAILURE_FATAL` | `no` | IPv6 配置失败是否致命 |
| `IPV6_ADDR_GEN_MODE` | `stable-privacy` | IPv6 地址生成方式，`stable-privacy` 会在 MAC 基础上生成稳定且随机的接口 ID，避免暴露 MAC |
| `NAME` | `ens33` | 网络连接名称（NetworkManager 里的连接名），可与设备名不同 |
| `UUID` | 唯一标识 | 连接的唯一 ID，克隆虚拟机时若多台机器 UUID 相同可能引发冲突，需要改成不同值或删掉让系统重新生成 |
| `DEVICE` | `ens33` | **关键项**：对应的物理/虚拟设备名，必须与 `ip addr` 看到的实际网卡名一致 |
| `ONBOOT` | `yes` | **关键项**：系统启动时是否自动启用该网卡，`no` 时重启后网卡不启动，表现为「没网」 |
| `IPADDR` | `192.168.145.160` | **关键项**：静态 IP 地址 |
| `GATEWAY` | `192.168.145.2` | **关键项**：默认网关（VMware NAT 模式常见网关是 `.2`） |
| `NETMASK` | `255.255.255.0` | **关键项**：子网掩码，对应 `/24` |
| `DNS1` | `8.8.8.8` | 首选 DNS 服务器；可继续写 `DNS2=` |

补充几个常一起出现的项（本笔记配置中未出现，但经常需要）：

- `PREFIX=24`：与 `NETMASK=255.255.255.0` 等价，二选一写即可，两个都写时以哪个为准各版本行为不完全一致，建议只写一个。
- `IPV4_DNS_PRIORITY`、多地址时的 `IPADDR0`/`PREFIX0`（NetworkManager 写法），不同版本支持程度不同，以具体版本为准。
- `HWADDR=xx:xx:xx:xx:xx:xx`：绑定 MAC，防止配置文件被套用到别的网卡。

### 网卡命名规则小科普

现代 Linux 用「可预测网络接口名（Predictable Network Interface Names）」：名称由固件/拓扑/位置信息推导。常见前缀：

- `en` = Ethernet，`o` = 板载（onboard），`s33` = 热插拔槽位 33 → `ens33`
- `enp0s3`：`p0` 表示 PCI 总线 0、`s3` 表示槽位 3
- `eth0`：传统命名，CentOS 6 及更早，或通过内核参数 `net.ifnames=0` 退回

因此不同机器的 `DEVICE` 值不同，**不要照抄 `ens33`**，要以本机 `ip addr` 的输出为准。

## 三、详细操作步骤

### 3.1 改之前先摸清现状

```bash
# 1) 看网卡名和当前 IP
ip addr            # 等价：ip a
# 典型输出片段：
# 2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
#     link/ether 00:0c:29:3a:4b:1c brd ff:ff:ff:ff:ff:ff
#     inet 192.168.145.128/24 brd 192.168.145.255 scope global dynamic ens33

# 2) 看当前网关（默认路由）
ip route
# 输出：default via 192.168.145.2 dev ens33 proto dhcp src 192.168.145.128

# 3) 看当前 DNS
cat /etc/resolv.conf
# 输出：nameserver 192.168.145.2

# 4) 找配置文件
ls /etc/sysconfig/network-scripts/
# 输出：ifcfg-ens33  ifcfg-lo
```

这一步的目的是：**记录改之前的 IP、网关、DNS**，万一改错了能原样改回去；同时确认 `DEVICE` 名、`GATEWAY` 值，避免凭印象填错。

### 3.2 选择一个未被占用的 IP

静态 IP 必须落在同一网段且不与 DHCP 池冲突。

```bash
# 探测目标 IP 是否已被占用（没有任何输出说明没人回，基本可用）
ping -c 3 -W 1 192.168.145.160
# 或用 arping（需要 root，工具不一定预装）
arping -I ens33 -c 2 192.168.145.160
```

建议把静态 IP 选在 DHCP 分配范围之外，或在 DHCP 服务器/家用路由器上给该 MAC 做地址保留，避免日后 DHCP 把同一地址分给别的机器造成地址冲突。

### 3.3 进入目录并备份、修改配置

```bash
cd /etc/sysconfig/network-scripts/
ls -l ifcfg-*

# 先备份！这是救命的一步
cp ifcfg-ens33 ifcfg-ens33.bak

# 用 vi 编辑
vi ifcfg-ens33
```

编辑要点：

1. 把 `BOOTPROTO=dhcp` 改为 `BOOTPROTO=static`；
2. 确保 `ONBOOT=yes`；
3. 确认 `DEVICE`、`NAME` 与实际网卡一致；
4. 追加 `IPADDR`、`NETMASK`、`GATEWAY`、`DNS1`（若有 IPv6 相关项想保持简单，可把 `IPV6INIT=yes` 改成 `no` 直接关掉 IPv6，但要确认业务不需要）。

### 3.4 让配置生效

```bash
# 方式一：重启整个网络服务（会断开所有网卡，远程操作有风险）
systemctl restart network          # CentOS 7 早期
# 或
service network restart            # CentOS 6

# 方式二：只重启单块网卡（推荐，SSH 断开概率小）
ifdown ens33 && ifup ens33
# 或 NetworkManager 环境
nmcli connection reload
nmcli device reapply ens33

# 方式三：直接用 nmcli 一条命令改（无需手改文件）
nmcli con mod ens33 ipv4.method manual \
  ipv4.addresses 192.168.145.160/24 \
  ipv4.gateway 192.168.145.2 \
  ipv4.dns "8.8.8.8"
nmcli con down ens33 && nmcli con up ens33
```

> 注意：远程 SSH 改 IP 时，`systemctl restart network` 很可能把会话直接掐掉。如果新 IP 与旧 IP 不同，连接必然中断（需用新 IP 重连）。稳妥做法是**通过虚拟机的本地终端（VMware 控制台）操作**，或者用 `nohup sh -c 'sleep 5; systemctl restart network' >/dev/null 2>&1 &` 延时重启，避免把自己关在门外。

### 3.5 验证

```bash
ip addr show ens33
# 期望：inet 192.168.145.160/24 ... scope global ens33（注意不应再有 dynamic）

ip route
# 期望：default via 192.168.145.2 dev ens33

ping -c 3 192.168.145.2          # 通网关
ping -c 3 8.8.8.8                # 通外网（能通说明路由正常）
ping -c 3 www.baidu.com          # 通域名（能通说明 DNS 正常）

# DNS 生效检查
cat /etc/resolv.conf
# 期望包含 nameserver 8.8.8.8
```

三类 ping 分别验证三层：**网关可达（链路层/网段正确）→ 外网 IP 可达（路由与 NAT 正常）→ 域名可解析（DNS 配置正确）**。哪一层断掉就对应哪一层配置有问题。

## 四、典型示例：VMware NAT 模式下固定 IP

这是原笔记配置（`ens33`、`192.168.145.x`、网关 `.2`）对应的典型场景。

1. 在 VMware「编辑 → 虚拟网络编辑器」里查看 NAT 模式子网：例如 `192.168.145.0/24`，网关 `192.168.145.2`。
2. 虚拟机内执行 `ip addr`，得到网卡名 `ens33`，当前 DHCP 地址 `192.168.145.128`。
3. 选定未占用地址 `192.168.145.160`，`ping` 确认无人应答。
4. 按 3.3 节把 `ifcfg-ens33` 改为原笔记中的内容（`BOOTPROTO=static` + 四个静态项）。
5. `ifdown ens33 && ifup ens33` 重启网卡。
6. 按 3.5 节三层 ping 验证。

宿主机侧还需注意：VMware NAT 模式下宿主机访问虚拟机，有时要确认 Windows 防火墙/虚拟网卡 `VMware Network Adapter VMnet8` 正常。

## 五、常见问题与注意事项

1. **重启后没网 / IP 没变**。十有八九是 `ONBOOT=no`，或文件名叫得不对（系统没加载到）。检查 `ONBOOT=yes` 且文件名与 `DEVICE` 对应。
2. **能 ping 网关但 ping 不通外网**。多数是 `GATEWAY` 写错，或宿主机/虚拟网络编辑器里的 NAT 网关不是这个值；也可能宿主机本身断网。
3. **能 ping 通 8.8.8.8 但解析不了域名**。DNS 没配或写错。检查 `DNS1`；某些系统 `resolv.conf` 会被 NetworkManager 覆盖，需要确认 `nmcli device show ens33 | grep DNS`。
4. **IP 地址冲突（Duplicate address）**。表现为时通时断、`ping` 丢包严重。原因是选的 IP 落在 DHCP 池里被别的机器占用。解决：换 IP 或做 DHCP 保留。
5. **克隆虚拟机后网卡起不来**。克隆的机器会有相同的 MAC/UUID，导致 NetworkManager 认为设备与连接不匹配（常见提示「Device eth0 has different MAC address than expected」）。处理：删除/改写 `UUID`、删掉 `HWADDR`，并删除 `/etc/udev/rules.d/70-persistent-net.rules`（若存在）。
6. **改了 `ifcfg-*` 但 NetworkManager 接管**，配置不生效。部分系统由 NetworkManager 生成 `ifcfg` 文件，手改文件后需要 `nmcli connection reload` 重新加载才会生效。
7. **改坏了连不上**。这就是必须先 `cp` 备份的原因。可通过虚拟机控制台登录，`cp ifcfg-ens33.bak ifcfg-ens33` 一键还原。
8. **云服务器不要这样改**。公有云 ECS 的网卡由平台控制，自行改私有 IP 容易导致元数据服务、网络管控异常；应在控制台修改或使用平台的弹性网卡能力。
9. **Ubuntu/Debian 不适用本目录**。Ubuntu 18.04+ 默认用 Netplan，配置在 `/etc/netplan/*.yaml`；老版本是 `/etc/network/interfaces`。语法完全不同，命令也不同。

## 六、延伸：其他发行版与工具

### 6.1 Ubuntu / Debian：Netplan

Ubuntu 18.04 及以后默认用 Netplan，配置为 YAML 文件，位于 `/etc/netplan/`（如 `01-network-manager-all.yaml` 或 `00-installer-config.yaml`）。

```yaml
network:
  version: 2
  renderer: networkd          # 或 NetworkManager
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 192.168.145.160/24
      routes:
        - to: default
          via: 192.168.145.2
      nameservers:
        addresses:
          - 8.8.8.8
          - 114.114.114.114
```

```bash
netplan try      # 先试跑，120 秒内不确认自动回滚（强烈推荐，防止把自己关在门外）
netplan apply    # 正式生效
netplan status   # 部分版本支持，查看当前状态
```

> Netplan 的 YAML **对缩进极其敏感**（必须用空格、不能用 Tab），缩进错误会导致 `netplan apply` 失败且网络服务可能异常。改之前先 `cp` 备份。

更老的 Debian/Ubuntu 用 `/etc/network/interfaces`：

```text
auto ens33
iface ens33 inet static
    address 192.168.145.160
    netmask 255.255.255.0
    gateway 192.168.145.2
    dns-nameservers 8.8.8.8
```

### 6.2 用 nmcli 管理（CentOS 7+ / RHEL）

NetworkManager 环境下，不改文件也能完成全部配置，而且命令可重复执行（幂等）：

```bash
# 查看连接与设备
nmcli connection show
nmcli device status

# 改当前连接为静态地址
nmcli connection modify ens33 ipv4.method manual \
    ipv4.addresses "192.168.145.160/24" \
    ipv4.gateway 192.168.145.2 \
    ipv4.dns "8.8.8.8,114.114.114.114" \
    ipv4.dns-search "" \
    connection.autoconnect yes

# 生效（会断开当前连接，SSH 会话可能中断）
nmcli connection up ens33

# 改回 DHCP
nmcli connection modify ens33 ipv4.method auto
nmcli connection up ens33
```

`connection.autoconnect yes` 等价于 `ifcfg` 里的 `ONBOOT=yes`，务必设置。

### 6.3 DNS 配置的细节

`DNS1` 写入 `ifcfg-*` 后，NetworkManager 会把这些地址写入 `/etc/resolv.conf`（该文件通常是符号链接或由 NetworkManager 动态生成，手工编辑会被覆盖）。

```bash
# 看当前实际使用的 DNS
cat /etc/resolv.conf
nmcli device show ens33 | grep DNS

# 若 resolv.conf 被覆盖，可在网卡配置里禁止 NetworkManager 改写 DNS
# ifcfg-ens33 中加：
# PEERDNS=no
```

常见公共 DNS：`8.8.8.8` / `8.8.4.4`（Google）、`114.114.114.114`（国内）、`223.5.5.5`（阿里）。生产内网建议优先用内网 DNS（可解析内部域名），公共 DNS 作为兜底。

### 6.4 一块网卡绑定多个 IP

```bash
# 临时添加（重启失效）
ip addr add 192.168.145.161/24 dev ens33
ip addr del 192.168.145.161/24 dev ens33

# 永久（NetworkManager）
nmcli connection modify ens33 +ipv4.addresses "192.168.145.161/24"
nmcli connection up ens33

# 旧式做法：复制一份配置文件改名为 ifcfg-ens33:0（别名网卡，CentOS 6 常见）
cp ifcfg-ens33 ifcfg-ens33:0
# 修改其中的 DEVICE=ens33:0、NAME=ens33:0、IPADDR=新地址
```

### 6.5 关闭 IPv6（可选）

某些内网环境没有 IPv6，IPv6 地址解析失败会造成「偶尔很慢」的诡异现象（尤其是 Java 应用）。关闭方式：

```bash
# 临时（重启失效）
sysctl -w net.ipv6.conf.all.disable_ipv6=1
sysctl -w net.ipv6.conf.default.disable_ipv6=1

# 永久
cat > /etc/sysctl.d/99-disable-ipv6.conf <<'EOF'
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
EOF
sysctl --system

# 也可在 ifcfg 文件里写 IPV6INIT=no（作用于单网卡）
```

> 关闭 IPv6 可能影响依赖它的服务（如某些 K8s 组件、systemd 的 NTP），执行前评估影响，**以具体业务为准**。

## 七、常见问题排查矩阵

| 现象 | 最可能原因 | 排查命令 |
| --- | --- | --- |
| 重启后没网 | `ONBOOT=no` 或配置文件名与设备不符 | `cat ifcfg-*`、`ip link` |
| IP 还是 DHCP 的 | `BOOTPROTO` 仍是 `dhcp`；或修改未 reload | `grep BOOTPROTO ifcfg-*`、`nmcli con show ens33` |
| 能通网关不能通外网 | `GATEWAY` 写错；宿主机 NAT 异常 | `ip route`、`ping 网关` |
| 能通 8.8.8.8 不能通域名 | DNS 未配或被覆盖 | `cat /etc/resolv.conf`、`nmcli device show` |
| 偶发掉线 / 丢包 | IP 地址冲突 | `arping -D -I ens33 <IP>`、`dmesg` |
| 克隆机器网卡起不来 | MAC/UUID 重复 | 删除 `HWADDR`、改 `UUID`、清理 udev 规则 |
| 改完配置不生效 | NetworkManager 未 reload | `nmcli con reload && nmcli con up ens33` |
| SSH 直接断开 | 远程改 IP 导致会话中断 | 用本地控制台；或延时重启网卡 |
| 云服务器网络异常 | 自改私有 IP 与平台冲突 | 回到平台控制台修改 |

## 八、操作检查清单

- [ ] 已记录改之前的 IP、网关、DNS、DNS 搜索域（截图或写进变更单）
- [ ] 已 `cp` 备份网卡配置文件
- [ ] 已用 `ping`/`arping` 确认目标 IP 未被占用
- [ ] 目标 IP 在同一网段、掩码正确、网关可达
- [ ] `BOOTPROTO=static`、`ONBOOT=yes`、`DEVICE` 与实际网卡名一致
- [ ] 已确认是本地控制台操作，或有延时重启的兜底方案
- [ ] 生效后已完成三层 ping 验证（网关 / 外网 IP / 域名）
- [ ] 已用 `ip addr`、`ip route`、`resolv.conf` 三处复核
- [ ] 已在客户端（SSH / Navicat / 浏览器）实际连通一次

## 九、相关命令速查

```bash
# 现状查看
ip addr                       # 所有网卡与 IP（等价 ip a）
ip -4 addr show ens33         # 只看 IPv4
ip link                       # 链路层状态（UP/DOWN、MAC、MTU）
ip route                      # 路由表与默认网关
cat /etc/resolv.conf          # 当前 DNS
nmcli device status           # NetworkManager 设备状态
nmcli connection show         # 连接列表
ethtool ens33                 # 网卡速率、双工模式（需 ethtool 包）
ethtool -S ens33              # 网卡收发包统计

# 启停网卡
ip link set ens33 down
ip link set ens33 up
ifdown ens33 && ifup ens33
nmcli device disconnect ens33
nmcli device connect ens33

# 临时改 IP（重启失效，排查时好用）
ip addr add 192.168.145.160/24 dev ens33
ip addr del 192.168.145.160/24 dev ens33
ip route add default via 192.168.145.2 dev ens33
ip route del default

# 释放/续租 DHCP（改回 DHCP 场景）
dhclient -r ens33             # 释放租约
dhclient ens33                # 重新获取

# 连通性验证
ping -c 3 192.168.145.2       # 网关
ping -c 3 8.8.8.8             # 外网 IP
ping -c 3 www.baidu.com       # 域名
arping -D -I ens33 192.168.145.160   # 检测地址冲突（需 root）
traceroute 8.8.8.8            # 路由追踪
curl -sI https://www.baidu.com | head -1   # HTTP 层连通性
```

## 十、配置模板

### 10.1 CentOS 7 最小静态 IP 模板（无 IPv6）

```ini
TYPE=Ethernet
BOOTPROTO=static
NAME=ens33
DEVICE=ens33
ONBOOT=yes
IPADDR=192.168.145.160
NETMASK=255.255.255.0
GATEWAY=192.168.145.2
DNS1=8.8.8.8
DNS2=114.114.114.114
IPV6INIT=no
```

### 10.2 CentOS 7 动态 IP 模板（改回 DHCP）

```ini
TYPE=Ethernet
BOOTPROTO=dhcp
NAME=ens33
DEVICE=ens33
ONBOOT=yes
```

### 10.3 回滚步骤（改坏了怎么办）

```bash
# 1) 用本地控制台（VMware/云平台 VNC）登录

# 2) 还原备份
cd /etc/sysconfig/network-scripts/
cp ifcfg-ens33.bak ifcfg-ens33

# 3) 重启网卡或网络服务
nmcli connection reload && nmcli connection up ens33
# 或 systemctl restart network

# 4) 验证恢复
ip addr show ens33
ip route
ping -c 3 8.8.8.8
```

若连控制台都进不去（如 SSH 密钥/密码也丢了），云服务器可通过平台提供的「重置密码」「VNC 登录」「挂载救援盘」功能恢复；虚拟机可通过快照回滚。这再次说明：**改网络配置前做快照/备份，是成本最低的保险**。

## 十一、名词速查

| 名词 | 全称 / 含义 | 与本主题的关系 |
| --- | --- | --- |
| IP 地址 | Internet Protocol Address | 主机在网络中的逻辑标识，如 `192.168.145.160` |
| 子网掩码 | Subnet Mask | 划分网段，`255.255.255.0` 等价 `/24`，决定同网段范围 |
| 默认网关 | Default Gateway | 访问本网段以外地址时的下一跳，如 `192.168.145.2` |
| DNS | Domain Name System | 域名解析服务，`DNS1`/`DNS2` 指定其地址 |
| DHCP | Dynamic Host Configuration Protocol | 动态分配 IP、网关、DNS 的协议，`BOOTPROTO=dhcp` |
| 静态 IP | Static IP | 手工写死地址，`BOOTPROTO=static` |
| 广播地址 | Broadcast Address | 网段内所有主机的地址，如 `192.168.145.255` |
| MAC 地址 | Media Access Control Address | 网卡物理地址，链路层标识，与 `HWADDR` 相关 |
| 网络接口 | Network Interface | 网卡在内核中的名字，如 `ens33`、`eth0` |
| 路由 | Route | 报文转发规则，`ip route` 查看 |
| 租约 | Lease | DHCP 分配地址的有效期，到期需续租 |

## 十二、小结

- 固定 IP 的核心是把网卡配置的 `BOOTPROTO` 从 `dhcp` 改为 `static`，再补 `IPADDR`/`NETMASK`/`GATEWAY`/`DNS1`，并保证 `ONBOOT=yes`。
- CentOS/RHEL 系的配置文件在 `/etc/sysconfig/network-scripts/ifcfg-<设备名>`；设备名（`ens33`、`enp0s3`、`eth0`）因系统版本而异，务必用 `ip addr` 确认。
- 操作四步走：**摸清现状并备份 → 探测目标 IP 未被占用 → 改文件 → 重启网卡并三层 ping 验证**。
- 远程操作有断连风险，优先用本地控制台或 `ifdown/ifup` 只动单网卡。
- 排查思路按层递进：网关不通看网段与网关，外网不通看路由/NAT，域名不通看 DNS。

## 相关笔记

- [curl 安装](curl%20%E5%AE%89%E8%A3%85.md)
- [linux-jdk 安装](linux-jdk%20%E5%AE%89%E8%A3%85.md)
- [linux-nginx安装](linux-nginx%E5%AE%89%E8%A3%85.md)
- [linux-redis安装和部署](linux-redis%E5%AE%89%E8%A3%85%E5%92%8C%E9%83%A8%E7%BD%B2.md)
- [linux-svn 安装启动](linux-svn%20%E5%AE%89%E8%A3%85%E5%90%AF%E5%8A%A8.md)
