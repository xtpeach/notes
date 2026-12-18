---
title: Linux<更新服务时间>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<更新服务时间>

Linux<更新服务时间>

更新Linux服务器时间

1、修改系统时区（不修改的话，你同步时间会发现总是不对）

ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime  --这里我修改为了上海

2、安装ntpdate

yum -y install ntpdate

3、更新时间

ntpdate ntp1.aliyun.com   --这里使用的阿里服务器，其余的可以百度ntp服务器就有了

4、将时间同步到BIOS里面，这样下次启动时，就会自动更新了

clock -w

直接手动更新：

date -s "20200326 20:16:00"

---

> **一句话**：更新时间必须按「先定时区 → 再同步时钟 → 最后写回硬件时钟」的顺序；只同步不定时区，时钟是准的但显示仍差 8 小时。

## 两个时钟、时区与 NTP 的全景

```mermaid
flowchart LR
    subgraph 硬件层
      RTC[硬件时钟 RTC<br/>主板电池维持<br/>hwclock -r]
    end
    subgraph 内核层
      SYS[系统时钟<br/>内核按 UTC 计时<br/>date 读的是它]
    end
    subgraph 时区层
      TZ[/etc/localtime<br/>指向 zoneinfo/Asia/Shanghai]
    end
    subgraph NTP 层
      N[NTP 服务器<br/>ntp1.aliyun.com]
      C[chronyd / ntpd / ntpdate]
    end
    RTC -->|开机时 --hctosys<br/>读入初始值| SYS
    SYS -->|关机或 clock -w<br/>--systohc 写回| RTC
    N -->|UDP 123 报文| C
    C -->|step 跳变 或 slew 渐进| SYS
    SYS --> T1[UTC 绝对时间]
    TZ --> T2[本地时间偏移 +08:00]
    T1 --> D[date 显示的本地时间]
    T2 --> D
```

图解说明：

- 系统时钟本身按 UTC 计时，**时区只影响显示**；所以「时间不准」有两种完全不同的病因：时钟偏了，或时区配错了。
- 硬件时钟与系统时钟开机时同步一次，之后各走各的；`clock -w` 的作用就是把调好的系统时间固化到 RTC，避免下次开机回到旧值。
- NTP 层负责把系统时钟拉准；`ntpdate` 是跳变（一次到位），`chronyd` 默认是渐进调整（应用几乎无感）。

## 一、背景：服务器时间为什么重要

Linux 服务器的时间不是"看着准就行"的问题，它直接参与系统的正常运行：

- **日志与审计**：日志文件的时间戳是排查线上故障的第一依据。应用日志、Nginx 访问日志、内核日志分散在不同机器上，时间不一致就无法还原真实的事件时序。
- **证书与签名校验**：HTTPS 证书、Kerberos 票据、JWT 令牌、API 签名都依赖时间窗口。客户端与服务器时间偏差过大时，会出现"证书尚未生效/已过期"、签名校验失败等看起来莫名其妙的问题。
- **定时任务**：`cron`、`systemd timer` 完全按系统时钟触发，时间跳变可能导致任务漏跑或重复执行。
- **分布式一致性**：数据库事务时间戳、消息队列的延迟队列、分布式锁的过期判定，都建立在各节点时钟基本一致的前提上。
- **文件系统与构建**：`make` 依赖文件修改时间判断是否需要重新编译，时间错乱会导致构建结果异常。

一台新装的云主机、长期未维护的虚拟机、或者换过主板电池的物理机，出现时间偏差（尤其是快慢几十分钟甚至几年）是很常见的情况。因此"更新服务时间"是运维接手一台机器后的标准动作之一。

## 二、核心概念

### 2.1 时钟的两个层次：系统时钟与硬件时钟

Linux 上存在两个时钟：

| 时钟 | 含义 | 查看命令 |
| --- | --- | --- |
| 系统时钟（System Clock / software clock） | 内核维护的运行时时钟，操作系统和应用程序读到的就是它 | `date` |
| 硬件时钟（Hardware Clock / RTC） | 主板上的实时时钟芯片，断电后由电池维持 | `clock -r` 或 `hwclock -r` |

两者关系是：开机时内核从硬件时钟读取初始值，之后系统时钟独立走时；关机或重启时通常会把系统时钟写回硬件时钟。虚拟机场景下硬件时钟往往是"虚拟"的，行为由宿主机决定。

原文第 4 步的 `clock -w` 就是把**系统时钟写回硬件时钟**，这样下次开机时不会又回到旧时间。

### 2.2 时区与 UTC

- **UTC（Coordinated Universal Time，协调世界时）**：全球统一的时间基准，Linux 内核内部按 UTC 计时。
- **时区（Timezone）**：决定"本地时间"如何由 UTC 换算出来，例如 `Asia/Shanghai` 是 UTC+8。

时区信息存放在 `/usr/share/zoneinfo/` 目录下，按"大洲/城市"组织，例如：

```bash
ls /usr/share/zoneinfo/Asia/
# 输出包含 Shanghai、Tokyo、Singapore、Hong_Kong 等文件
```

系统当前生效的时区通常由 `/etc/localtime` 决定。常见做法有两种：

1. `/etc/localtime` 是指向 `/usr/share/zoneinfo/Asia/Shanghai` 的**符号链接**（原文用的就是这种）；
2. `/etc/localtime` 是从 zoneinfo 复制出来的**实体文件**。

在 RHEL/CentOS 7 及以后、Ubuntu 16.04 及以后，普遍使用 `timedatectl` 管理，它会同时维护 `/etc/localtime` 和 `/etc/timezone`（Debian 系）。

### 2.2.1 时区是怎么决定「显示什么」的

```text
/usr/share/zoneinfo/            ← tzdata 包提供的时区数据库
├── Asia/
│   ├── Shanghai                ← UTC+8
│   ├── Tokyo                   ← UTC+9
│   └── Kolkata                 ← UTC+5:30
├── Europe/London
└── UTC

/etc/localtime  ──(符号链接)──▶ /usr/share/zoneinfo/Asia/Shanghai
                 或（实体文件拷贝）

内核按 UTC 走时 ──┐
                  ├─▶ 本地时间 = UTC + 时区偏移
时区偏移 +08:00 ──┘

举例：系统时钟 UTC = 12:16
  /etc/localtime → Asia/Shanghai  → date 显示 20:16 CST   ✓
  /etc/localtime → UTC            → date 显示 12:16 UTC   ✗ 差 8 小时
  /etc/localtime → America/New_York → date 显示 07:16 EDT ✗ 差 13 小时

关键结论：ntpdate 同步的是 UTC 绝对时间，时钟会被修正为正确值；
          显示对不对，取决于 /etc/localtime 指向哪里。
```

图解说明：

- 时区文件只是「偏移量 + 夏令时规则」的数据，本质是一张换算表，不含任何时间信息。
- 这就是原文强调「不改时区就同步不对」的原因：时钟已经准了，但换算表用错了，`date` 显示自然不对。
- 判断时区是否正确最快的办法是看 `date` 输出里的时区缩写（`CST`）与 `timedatectl` 的 `Time zone` 行，不要只看 `ls -l /etc/localtime`（实体文件时看不到指向）。

### 2.3 NTP 与时间同步机制

NTP（Network Time Protocol，网络时间协议）通过与上游时间服务器交换带时间戳的报文，估算网络往返延迟并修正本机时钟。它的目标是让本机时间与标准时间保持在很小的误差内（通常局域网内可到毫秒级）。

Linux 上实现 NTP 的常见组件：

- **ntpdate**：一次性同步工具，向服务器查询一次时间然后直接"跳变"设置系统时钟。原文用的就是它。属于**旧做法**，在较新的发行版中已被标记为废弃。
- **ntpd**：传统 NTP 守护进程，持续同步，并且会**渐进式调整**（slew）时钟，避免时间突然跳变影响正在运行的程序。
- **chrony（chronyd）**：现代替代方案，收敛速度快，对间歇性网络和虚拟机环境更友好。RHEL/CentOS 8+ 默认使用它。
- **systemd-timesyncd**：轻量的 SNTP 客户端，用于简单的只读同步场景，Debian/Ubuntu 默认启用。

需要理解的一个关键区别：

- **step（跳变）**：直接把系统时钟改成正确时间。`ntpdate` 就是跳变，误差大时会让日志出现"时间倒流"，也可能让定时任务提前或延后触发。
- **slew（渐进调整）**：微调时钟频率，让时间慢慢追上，速率变化极小，应用程序几乎无感。`ntpd`、`chronyd` 默认采用这种方式。

### 2.4 为什么"不改时区就同步不对"

原文特意强调"不修改的话，你同步时间会发现总是不对"，原因是：

- `ntpdate` 同步的是 **UTC 绝对时间**，它把系统时钟（按 UTC 计）设置正确；
- 但 `date` 显示的"本地时间" = 系统时钟 + `/etc/localtime` 决定的偏移量；
- 如果 `/etc/localtime` 仍指向 `UTC` 或 `America/New_York`，那么时钟本身是准的，显示出来却差 8 小时甚至更多。

所以正确顺序是：**先定时区，再做时间同步，最后确认显示正确**。

### 2.4.1 一次 NTP 同步的时序

```mermaid
sequenceDiagram
    participant C as 本机 ntpdate / chronyd
    participant S as NTP 服务器<br/>ntp1.aliyun.com UDP 123
    Note over C: 本机时间 T1，记录发送时刻
    C->>S: 报文（带 T1）
    S->>S: 收到时刻 T2，发送时刻 T3
    S-->>C: 应答（带 T1 T2 T3）
    Note over C: 收到时刻 T4
    Note over C: 往返延迟 = (T4 − T1) − (T3 − T2)<br/>时钟偏移 offset ≈ ((T2 − T1) + (T3 − T4)) / 2
    alt 偏移很大
        C->>C: step 跳变：直接把系统时钟改到正确值<br/>日志可能出现「时间倒流」
    else 偏移在阈值内
        C->>C: slew 渐进：微调频率慢慢追上<br/>应用几乎无感
    end
```

图解说明：

- NTP 不是简单地「问一下现在几点」，而是用**四个时间戳**估算出网络往返延迟并扣除它，从而得到更准的偏移量。
- 往返延迟不对称（去程慢回程快）时估算会有误差，所以用多个上游源、选延迟低的源能提高精度。
- 跳变与渐进的区别决定了业务影响：偏差大时一次性跳变会让日志时间戳倒流、定时任务提前或延后，生产环境更推荐渐进。

### 2.4.2 step 与 slew 的行为对比

```text
时间轴（真实时间从左到右）

step 跳变（ntpdate / chronyc makestep）
  本机:  10:00:00  10:00:01  10:00:02
                              ↓ 瞬间跳 +1 小时
         11:00:03  11:00:04  11:00:05
  现象:  日志时间戳倒流 / 重复
         超时判定提前失效（基于时间差的锁、连接池）
         cron 可能漏跑或重复执行

slew 渐进（ntpd / chronyd 默认）
  本机:  10:00:00  10:00:01.05  10:00:02.10  10:00:03.16 ...
                          ↑ 每秒多走一点点，速率变化极小
  现象:  应用无感，逐步追上正确时间
         代价: 偏差很大时收敛需要一段时间

选择建议:
  初次部署 / 偏差极大 / 离线环境 → 先 step 一次到位
  生产环境持续运行             → 用 chronyd 渐进
```

图解说明：

- 跳变的风险不在于时钟本身，而在于**依赖时间差的应用**：分布式锁过期、连接池超时、日志聚合的告警窗口都可能误判。
- 渐进调整通过微调时钟频率来追赶，速率变化极小，绝大多数应用察觉不到，但偏差极大时收敛较慢。
- 实践上的折中是：先用 `chronyc makestep` 一次性拉平，再交给 `chronyd` 持续渐进维护。

## 三、详细用法

### 3.1 第一步：修改系统时区

#### 方式一：符号链接（原文方式，通用）

```bash
# 备份原有的 localtime，避免无法回退
cp /etc/localtime /etc/localtime.bak

# 建立指向上海时区的符号链接
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

参数说明：

- `ln`：创建链接。
- `-s`：创建符号链接（symbolic link，软链接），而非硬链接。
- `-f`：若目标已存在则强制覆盖。这一步非常关键，因为 `/etc/localtime` 通常已经存在，不加 `-f` 会报 `File exists`。

可以立即验证：

```bash
date
# 输出示例：Thu Mar 26 20:16:00 CST 2020
```

看到 `CST`（China Standard Time）说明时区已生效。

> 提示：`/usr/share/zoneinfo` 中的时区数据由 `tzdata` 包提供。若该目录不存在或缺少目标时区文件，先安装/更新 tzdata。

#### 方式二：timedatectl（推荐，systemd 系统）

```bash
# 查看当前时间、时区与同步状态
timedatectl

# 列出所有可用时区
timedatectl list-timezones

# 设置时区（会自动更新 /etc/localtime）
timedatectl set-timezone Asia/Shanghai
```

`timedatectl` 的典型输出：

```text
               Local time: Thu 2020-03-26 20:16:00 CST
           Universal time: Thu 2020-03-26 12:16:00 UTC
                 RTC time: Thu 2020-03-26 12:16:00
                Time zone: Asia/Shanghai (CST, +0800)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

各行含义：

- `Local time`：本地时间，即 `date` 显示的值。
- `Universal time`：UTC 时间。
- `RTC time`：硬件时钟读数。
- `Time zone`：当前时区及偏移。
- `System clock synchronized`：系统时钟是否已与 NTP 源同步。
- `NTP service`：NTP 同步服务是否运行。
- `RTC in local TZ`：硬件时钟是否按本地时间解释，一般建议为 `no`（即 RTC 存 UTC）。

#### 方式三：交互式配置（RHEL 系）

```bash
tzselect
```

该命令会交互式询问大洲、国家、城市，最后给出建议的时区文件路径，但它**不会自动修改** `/etc/localtime`，需要按提示手动执行 `ln -sf`。

### 3.2 第二步：安装时间同步工具

原文使用 `yum`，适用于 RHEL/CentOS 7 及更早：

```bash
# RHEL / CentOS 7 及更早
yum -y install ntpdate

# RHEL / CentOS 8+、Fedora
dnf -y install chrony

# Debian / Ubuntu
apt-get update && apt-get install -y chrony
```

参数说明：`yum -y install ntpdate` 中的 `-y` 表示对所有确认提示自动回答 yes，`install` 表示安装指定包。

在 CentOS 8 之后，`ntpdate` 已被移除，官方推荐使用 `chrony`。如果确实想用 `ntpdate`，需要自行从第三方源获取，不建议在生产环境这样做。

### 3.3 第三步：更新时间

#### 一次性同步（原文方式）

```bash
ntpdate ntp1.aliyun.com
```

原文使用的是阿里云 NTP 服务器。常用公共 NTP 服务器（是否可用、延迟如何，**以实际网络环境为准**）：

- `ntp.aliyun.com`、`ntp1.aliyun.com` ~ `ntp7.aliyun.com`（阿里云）
- `ntp.tencent.com`、`time.cloud.tencent.com`（腾讯云）
- `pool.ntp.org` 及其子域（国际公共 NTP 池）
- `time.windows.com`、`time.apple.com`

成功时的典型输出：

```text
26 Mar 20:16:05 ntpdate[12345]: step time server 120.25.115.20 offset 3712.647891 sec
```

其中：

- `step time server <IP>`：表示以跳变方式修正，`offset` 是修正前本机与服务器的时间差（单位秒）。上例说明本机慢了约 3712 秒（约 1 小时）。
- 若输出 `adjust time server ...`，表示偏移在阈值内，做的是微调。
- 若输出 `no server suitable for synchronization found`，说明所有候选服务器都不可用（网络不通、防火墙拦截 UDP 123 端口，或上游服务器不可达）。

#### 持续同步（推荐）

使用 `chrony`：

```bash
# 启动并设置开机自启
systemctl enable --now chronyd

# 查看同步源及状态
chronyc sources -v

# 查看当前时间偏差统计
chronyc tracking
```

`chronyc sources -v` 输出中，比较关键的是最左边的状态字符：

- `^*`：当前正在使用的同步源（最佳源）。
- `^+`：可用的候选源。
- `^x`：已被判定为不可信的源（falseticker）。
- `^?`：尚未完成测量的源，通常是刚启动或网络不通。

如果只想立刻做一次强制同步（相当于 `ntpdate` 的跳变效果），可以使用：

```bash
chronyc makestep
```

该命令会让 chronyd 立即把时钟跳变到正确值，一般只在初次部署、时间偏差很大时使用。

### 3.4 第四步：把时间写回硬件时钟

```bash
# 原文写法（clock 是 hwclock 的简写/别名）
clock -w

# 更明确的写法
hwclock --systohc
```

- `-w` 等价于 `--systohc`，即 system clock to hardware clock，把**系统时钟写入硬件时钟**。
- 反向操作是 `hwclock --hctosys`（`-s`），把硬件时钟读出来设置系统时钟。
- 查看硬件时钟：`hwclock -r` 或 `hwclock --show`。

在 systemd 系统上，也可以用：

```bash
timedatectl set-local-rtc 0   # RTC 使用 UTC（推荐）
timedatectl set-local-rtc 1   # RTC 使用本地时间（与 Windows 双系统共存时可能需要）
```

> 双系统说明：Windows 默认把硬件时钟当作本地时间，Linux 默认当作 UTC，因此双系统切换后常出现差 8 小时的问题。统一约定其中一方的行为即可。

### 3.5 手动更新时间（原文第 5 点）

```bash
date -s "20200326 20:16:00"
```

`date -s <字符串>` 按给定字符串设置系统时间。这个字符串格式是 `[[CC]YY]MMDDhhmm[.ss]`，即"年月日时分秒"。原文的 `"20200326 20:16:00"` 表示 2020 年 03 月 26 日 20 时 16 分 00 秒；中间加空格是为了可读性，GNU date 可以识别。

其他常见写法：

```bash
date -s "2020-03-26 20:16:00"     # ISO 风格，GNU date 支持
date -s "20:16:00"                # 只改时间，不动日期
date -s "+1 hour"                 # 相对调整：往后拨 1 小时
date -s "-30 minutes"             # 相对调整：往前拨 30 分钟
```

原文另一处常见写法 `date 041217002007.00` 的含义是 `MMDDhhmmCCYY.ss`，即 04 月 12 日 17 时 00 分 2007 年 00 秒（注意这种紧凑写法容易看错，实践中更推荐带引号的字符串形式）。

手动设置只是**临时**手段：不写入硬件时钟、也不会被 NTP 覆盖（若 NTP 服务在运行，很可能被立刻改回去）。手动设置后若要持久化，同样需要 `hwclock -w`。

### 3.6 时间格式与输出

```bash
# 以指定格式输出
date +"%Y-%m-%d %H:%M:%S"
# 输出：2020-03-26 20:16:00

# 输出秒级时间戳
date +%s
# 输出：1585224960

# 时间戳转可读时间
date -d @1585224960
# 输出：Thu Mar 26 20:16:00 CST 2020

# 输出 UTC 时间
date -u
```

## 四、典型示例

### 示例 1：按原文流程完整执行（CentOS 7）

```bash
# 1. 修改时区为上海
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime

# 2. 安装 ntpdate
yum -y install ntpdate

# 3. 向阿里云 NTP 服务器同步
ntpdate ntp1.aliyun.com
# 输出示例：
# 26 Mar 20:16:05 ntpdate[12345]: step time server 120.25.115.20 offset 3712.647891 sec

# 4. 写入硬件时钟
clock -w

# 5. 验证
date
# 输出：Thu Mar 26 20:16:06 CST 2020
```

执行后 `date` 显示的时间应与标准时间一致，且时区标识为 `CST`。若只想快速复核，可以与权威时间源比对（例如另一台时间正确的机器，或手机上的网络时间）。

### 示例 2：现代发行版（CentOS 8 / Ubuntu 20.04+）推荐流程

```bash
# 1. 设置时区
timedatectl set-timezone Asia/Shanghai

# 2. 启用 chrony 持续同步
systemctl enable --now chronyd      # RHEL 系
# systemctl enable --now chrony      # Debian/Ubuntu 上服务名多为 chrony

# 3. 首次强制跳变（可选，时间偏差大时使用）
chronyc makestep

# 4. 检查同步状态
timedatectl status
chronyc sources -v

# 5. 同步到硬件时钟（chrony 会在必要时自动处理，也可手动执行）
hwclock --systohc
```

判断是否同步成功的标志：`timedatectl` 中 `System clock synchronized: yes`，且 `chronyc sources` 中有 `^*` 标记的源。

### 示例 3：把时钟拨回正确的过去时间

某些场景下（如容器内时间错乱、虚拟机快照恢复），需要一次性大幅修正：

```bash
# 先停掉自动同步，避免被立刻改回
systemctl stop chronyd

# 手动设置
date -s "20200326 20:16:00"

# 写入硬件时钟
hwclock --systohc

# 恢复同步
systemctl start chronyd
```

### 示例 4：排查时间不准的问题

```bash
# 1. 看系统时间与时区
date
timedatectl

# 2. 看硬件时钟是否也不对
hwclock -r

# 3. 看 NTP 是否在跑
systemctl status chronyd

# 4. 手动探测某个 NTP 服务器是否可达（需要 ntpdate）
ntpdate -q ntp.aliyun.com
# -q 表示只查询不修改本机时钟

# 5. 看防火墙是否放行 UDP 123
firewall-cmd --list-ports 2>/dev/null
```

## 五、常见问题与注意事项

1. **同步后仍然差 8 小时（整数小时偏移）**
   多半是时区没改对，或者 `/etc/localtime` 链接到了错误的时区文件。用 `timedatectl` 或 `ls -l /etc/localtime` 确认指向的是 `Asia/Shanghai`。注意 `/etc/localtime` 有时是复制出来的实体文件而非链接，此时 `ls -l` 看不到指向，需要用 `timedatectl` 判断，或用 `date` 输出中的时区缩写核对。

2. **`no server suitable for synchronization found`**
   常见原因：出网被限制（UDP 123 未放行）、DNS 解析失败、上游 NTP 服务器不可用。可以先 `ping`/`telnet` 探测，或换用 `pool.ntp.org`。云主机还要注意安全组规则。

3. **时间跳变导致业务异常**
   `ntpdate` 的跳变会让系统时间瞬间前进或后退，可能造成：
   - 日志时间戳"倒流"，日志聚合与告警系统误判；
   - 基于时间差的超时逻辑（如连接池、锁过期）提前失效；
   - 正在运行的定时任务被跳过或重复执行。

   因此生产环境更推荐 `chronyd` 的渐进调整。若必须跳变，建议先摘除流量、选择低峰期操作。

4. **`clock -w` 报权限不足**
   需要 root 权限。用 `sudo clock -w`，或切换到 root 后执行。

5. **`hwclock` 报 "Cannot access the Hardware Clock via any known method"**
   容器、部分虚拟化环境（以及无 RTC 的嵌入式设备）没有可访问的硬件时钟，这是正常现象。此时跳过第 4 步即可，时间同步靠 NTP 即可。

6. **手动 `date -s` 之后又被改回去**
   说明 NTP 服务正在运行并很快覆盖了手动值。想保留手动时间，需要先停掉 `chronyd`/`ntpd`，或修改其配置中的上游服务器地址。

7. **`/usr/share/zoneinfo/Asia/Shanghai` 不存在**
   说明系统缺少 tzdata 数据。安装：`yum install tzdata`（RHEL 系）或 `apt-get install tzdata`（Debian 系）。老系统上 tzdata 版本过旧也可能缺少新近调整过时区的城市，需要升级 tzdata。

8. **容器里的时间**
   容器通常与宿主机共享内核时钟，`date` 看到的时间由宿主机决定，容器内无法单独修改系统时间（`date -s` 会报权限错误）。容器内的时区可以通过设置 `TZ` 环境变量或挂载 `/etc/localtime` 来调整。

9. **不要同时跑多个同步组件**
   `ntpd`、`chronyd`、`systemd-timesyncd` 互相冲突，同时运行会争夺时钟控制权。启用一个、禁用其余：

   ```bash
   systemctl disable --now ntpd
   systemctl enable --now chronyd
   ```

10. **`ntpdate` 已被废弃**
    在 RHEL/CentOS 8 及之后的版本中，`ntpdate` 不再随发行版提供，官方文档推荐使用 `chrony`。原文中基于 `ntpdate` 的流程在旧系统上依然有效，但在新系统上应改用 `chronyc` 或 `systemd-timesyncd`。**具体可用性以所使用发行版和版本为准。**

11. **同步频率与上游服务器负载**
    不要把 `ntpdate` 写进高频 cron（如每分钟一次）。持续同步交给 `chronyd`/`ntpd` 即可，它们内部有自适应轮询间隔。

12. **修改时间前确认业务影响**
    修改系统时间是全局生效的变更。涉及数据库集群、消息队列、分布式事务的机器，应先评估时间跳变的影响，必要时在维护窗口内操作。

## 六、小结

- Linux 有**系统时钟**与**硬件时钟**两层，`date` 读前者，`hwclock`/`clock` 读写后者。
- 时间同步分两步：**先定时区**（`/etc/localtime` 或 `timedatectl set-timezone`），**再同步时钟**。只同步不定时区，显示出来仍然不对。
- 原文流程的四个步骤对应：`ln -sf` 定时区 → `yum -y install ntpdate` 装工具 → `ntpdate ntp1.aliyun.com` 一次性同步 → `clock -w` 写回硬件时钟；`date -s` 用于手动直接设置。
- 一次性跳变（`ntpdate`）简单直接，但可能带来时间倒流；持续同步（`chrony`/`ntpd`）渐进调整，更适合生产环境。
- 现代发行版上推荐组合：`timedatectl set-timezone` + `chronyd` + `chronyc sources -v` 校验。
- 遇到"差整数小时"先查时区，"差零散秒数"再查 NTP 连通性与同步服务状态。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
