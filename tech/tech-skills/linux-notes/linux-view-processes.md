---
title: Linux<查看进程>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<查看进程>

Linux<查看进程>

1.查看tomcat对应的进程号

ps aux | grep tomcat

ps -ef | grep tomcat

2.查看端口对应的进程号

lsof  -i:9092

3.根据进程号查看对应的信息，比如端口信息

netstat -anop | grep PID

---

> **一句话**：进程排查只有一条主线——「名字 → PID → 详情」，`ps` 解决前半段，`lsof`/`netstat`/`ss` 解决后半段，兜底手段是直接读 `/proc/<PID>/`。

## 排查链路总览

```mermaid
flowchart LR
    A[只知道服务名<br/>tomcat] -->|ps aux  grep tomcat<br/>pgrep -f| B[拿到 PID]
    C[只知道端口<br/>9092] -->|lsof -i:9092<br/>ss -lntp| B
    B --> D[ps -p PID -o 详情<br/>看属主/启动时间/命令行]
    B --> E[lsof -p PID -a -i<br/>看它开了哪些端口]
    B --> F[ls -l /proc/PID/fd<br/>看它开了哪些文件]
    B --> G[pstree -p PID<br/>看父子关系]
    D --> H{要停掉它?}
    H -->|优雅| I[kill PID  SIGTERM]
    H -->|强制| J[kill -9 PID  SIGKILL]
    I --> K[lsof -i:9092 确认端口释放]
```

图解说明：

- 入口有两个（服务名、端口），但都收敛到同一个关键点：**PID**；拿到 PID 之后所有工具才好用。
- `ps` 是快照不刷新，看动态变化要换成 `top -p PID`；`lsof`/`ss` 是「PID ↔ 端口/文件」的双向映射。
- 终止后一定要回头复查端口是否真的释放，否则会出现「杀了进程但端口还在 TIME_WAIT」而误判。

## 一、背景与问题场景

在 Linux 上排查"服务起不来""端口被占用""程序卡住了"这类问题，几乎都绕不开三件事：

1. **进程在哪里** —— 目标程序是否在运行？PID 是多少？是谁启动的？占了多少 CPU 和内存？
2. **端口被谁占了** —— 启动时提示 `Address already in use`，到底是哪个进程占用了这个端口？
3. **某个 PID 到底在干什么** —— 它监听了哪些端口？打开了哪些文件？父子关系如何？

原文的三条命令正好对应这三类问题：先用 `ps` + `grep` 找到进程号，再用 `lsof -i` 由端口反查进程，最后用 `netstat` 由 PID 查看该进程的网络端口信息。这是一条非常典型的"由名到 PID → 由端口到 PID → 由 PID 到详情"的排查链路。

## 二、核心概念

### 2.1 进程与 PID

**进程（Process）**是程序的一次运行实例。每个进程在内核中都有一个唯一的**进程号 PID（Process ID）**，一个正整数。系统启动时 PID 从小到大分配，到达上限（`/proc/sys/kernel/pid_max`）后回绕复用。

与 PID 密切相关的几个概念：

- **PPID（Parent PID）**：父进程号。所有进程（除 PID 1）都有父进程，形成一棵进程树。
- **UID / EUID**：运行该进程的用户（实际用户 / 有效用户），决定权限。`ps` 输出中的 USER 列一般是有效用户。
- **TTY**：控制终端。`?` 表示没有控制终端，通常是守护进程。
- **STAT**：进程状态码（见下文）。
- **CMD**：启动命令行。

### 2.2 进程状态

`ps` 的 STAT 列由状态字符加修饰符组成：

| 字符 | 含义 |
| --- | --- |
| `R` | Running，运行中或处于就绪队列 |
| `S` | Sleeping，可中断睡眠（等待事件） |
| `D` | Uninterruptible sleep，不可中断睡眠，通常在等待磁盘 I/O |
| `T` | Stopped，被信号暂停（如 Ctrl+Z） |
| `Z` | Zombie，僵尸进程，已终止但父进程尚未回收 |
| `I` | Idle，空闲的内核线程 |

常见修饰符：

- `<`：高优先级（nice 值小于 0）。
- `N`：低优先级。
- `s`：会话首进程（session leader）。
- `l`：多线程。
- `+`：属于前台进程组。

长时间看到大量 `D` 状态进程，往往是磁盘 I/O 或 NFS 卡住的表现；出现 `Z` 僵尸进程则说明父进程没有正确 `wait()` 子进程。

### 2.2.1 进程状态机

```mermaid
stateDiagram-v2
    [*] --> R: fork 创建，就绪
    R --> S: 等待 I/O 或事件（可中断睡眠）
    R --> D: 等待磁盘/网络 I/O（不可中断睡眠）
    S --> R: 事件到达 / 被唤醒
    D --> R: I/O 完成
    R --> T: 收到 SIGSTOP 或 Ctrl+Z
    T --> R: 收到 SIGCONT
    R --> Z: 进程已退出，但父进程未 wait
    Z --> [*]: 父进程回收后消失
    S --> Z: 直接退出
```

图解说明：

- 平时看到的绝大多数进程都是 `S`（睡眠等待），真正在 `R` 的只有正在 CPU 上跑的那几个，所以 `R` 数量持续偏高才值得警惕。
- `D` 状态不可被信号打断，只能等 I/O 返回；大量 `D` 几乎等于磁盘或 NFS 卡死，此时 `kill -9` 也杀不掉。
- `Z` 是「已死未埋」：进程本身已不占资源，问题在父进程没有 `wait()`；`kill` 僵尸无效，只能处理或重启父进程。

### 2.3 `/proc`：进程信息的来源

`ps`、`lsof`、`netstat` 等工具的数据都来自内核的 **`/proc` 伪文件系统**。`/proc` 不占用磁盘空间，它是内核状态的一个"窗口"：

```bash
ls /proc/ | head -20
# 输出示例：1  10  100  101  102 ... （每个数字是一个 PID 对应的目录）
```

每个 `/proc/<PID>/` 目录下有大量文件，常用的有：

| 路径 | 内容 |
| --- | --- |
| `/proc/<PID>/cmdline` | 完整启动命令行（以 `\0` 分隔） |
| `/proc/<PID>/cwd` | 工作目录的符号链接 |
| `/proc/<PID>/exe` | 可执行文件的符号链接 |
| `/proc/<PID>/environ` | 环境变量 |
| `/proc/<PID>/fd/` | 该进程打开的所有文件描述符 |
| `/proc/<PID>/status` | 状态、内存、UID 等摘要信息 |
| `/proc/<PID>/stat` | CPU 时间、状态、父进程等（机器可读） |
| `/proc/<PID>/maps` | 内存映射 |

理解了这一点，就能明白为什么"任何命令都查不到进程"时要去看 `/proc` —— 工具只是 `/proc` 的美化展示。

### 2.3.1 `/proc` 的结构与工具的数据来源

```text
/proc/
├── 1/                       每个数字目录 = 一个 PID
│   ├── cmdline              完整命令行（\0 分隔，cat 时最好 tr '\0' ' '）
│   ├── cwd  → 链接          工作目录
│   ├── exe  → 链接          可执行文件真实路径
│   ├── environ              环境变量（\0 分隔）
│   ├── status               状态、UID、内存等摘要（人读）
│   ├── stat                 状态、PPID、CPU 时间（机读，ps 的数据源）
│   ├── maps                 内存映射
│   ├── fd/                  打开的文件描述符
│   │   ├── 0 -> /dev/pts/0
│   │   ├── 1 -> /var/log/app.log
│   │   └── 25 -> socket:[98765]     ← 套接字也是「文件」
│   └── task/                该进程下的线程
├── net/tcp  net/udp         网络连接的原始数据（无需 root）
├── sys/kernel/pid_max       PID 上限
└── self/                    指向当前进程自身

ps / lsof / netstat / ss  =  /proc 的「美化展示层」
工具查不到时 → 直接读 /proc/<PID>/ 兜底
```

图解说明：

- `/proc` 不占磁盘，是内核状态的实时映射；`ls /proc` 看到的数字目录就是当前所有进程。
- `fd/` 目录里的 `socket:[inode]` 是理解「端口 ↔ 进程」的关键：工具正是靠 inode 号把 `/proc/net/tcp` 里的连接和进程的 fd 对上。
- 任何命令都查不到进程时，直接看 `/proc/<PID>` 是否存在，是判断进程生死的最原始也最可靠的方式。

### 2.4 端口、套接字与监听

进程要对外提供服务，需要绑定一个**端口（Port）**，常见的是 TCP 端口和 UDP 端口。绑定并处于 `LISTEN` 状态的套接字（socket）称为**监听套接字**。

由端口查进程，本质上是遍历所有进程打开的套接字，反查哪个进程的 fd 指向了目标端口。`lsof -i` 和 `netstat -p` 做的是同一件事，只是数据来源和展示方式不同。

## 三、详细用法

### 3.1 `ps`：查看进程快照

`ps`（process status）显示的是**调用那一刻**的进程快照，它不会实时刷新（实时刷新用 `top`/`htop`）。

#### `ps aux` 与 `ps -ef` 的区别

这是原文第一点给出的两条命令，也是最常被问到的区别：

```bash
ps aux | grep tomcat
ps -ef | grep tomcat
```

- `ps aux` 来自 **BSD 风格**选项（不带短横线）。`a` 表示显示所有终端上的进程（含其他用户），`u` 表示以面向用户的格式输出，`x` 表示包含没有控制终端的进程。
- `ps -ef` 来自 **System V 风格**选项（带短横线）。`-e` 表示显示所有进程，`-f` 表示完整格式（full format）。

两者都能列出系统上几乎所有进程，但**列的含义不同**：

`ps aux` 的主要列：

```text
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1 191324  4380 ?        Ss   Mar25   0:12 /usr/lib/systemd/systemd --switched-root
tomcat   12345  2.3  8.6 4521340 1408764 ?     Sl   09:12   5:43 /usr/bin/java -Djava.util.logging.config.file=...
```

| 列 | 含义 |
| --- | --- |
| USER | 进程属主（有效用户） |
| PID | 进程号 |
| %CPU | CPU 占用百分比（进程生命周期内的平均值的近似） |
| %MEM | 物理内存占用百分比 |
| VSZ | 虚拟内存大小（KB） |
| RSS | 常驻内存大小（KB），更接近真实占用 |
| TTY | 控制终端 |
| STAT | 状态码 |
| START | 启动时间 |
| TIME | 累计占用的 CPU 时间 |
| COMMAND | 启动命令 |

`ps -ef` 的主要列：

```text
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 Mar25 ?        00:00:12 /usr/lib/systemd/systemd --switched-root
tomcat   12345     1  2 09:12 ?        00:05:43 /usr/bin/java -Djava.util.logging.config.file=...
```

| 列 | 含义 |
| --- | --- |
| UID | 属主用户 |
| PID | 进程号 |
| PPID | 父进程号 |
| C | CPU 占用（整数百分比） |
| STIME | 启动时间 |
| TTY | 控制终端 |
| TIME | 累计 CPU 时间 |
| CMD | 完整命令行 |

**选择建议**：想看资源占用（CPU/内存）用 `ps aux`；想看父子关系（PPID）用 `ps -ef`。

**字段对照图**：

```text
ps aux（BSD 风格，看资源）
┌──────┬──────┬──────┬──────┬────────┬────────┬────┬──────┬───────┬───────┬─────────┐
│ USER │ PID  │ %CPU │ %MEM │  VSZ   │  RSS   │TTY │ STAT │ START │ TIME  │ COMMAND │
└──────┴──────┴──────┴──────┴────────┴────────┴────┴──────┴───────┴───────┴─────────┘
  属主   进程号  CPU%   内存%  虚拟内存  常驻内存 终端  状态  启动时间 累计CPU 命令行
                              (KB,含未分配) (KB,真实占用)

ps -ef（SysV 风格，看父子）
┌─────┬─────┬──────┬───┬───────┬─────┬────────┬─────┐
│ UID │ PID │ PPID │ C │ STIME │ TTY │  TIME  │ CMD │
└─────┴─────┴──────┴───┴───────┴─────┴────────┴─────┘
 属主  进程号 父进程 CPU% 启动时间 终端 累计CPU  命令行

lsof -i（端口 ↔ 进程）
┌─────────┬──────┬──────┬─────┬──────┬────────┬─────────┬──────┬────────────────────────┐
│ COMMAND │ PID  │ USER │ FD  │ TYPE │ DEVICE │SIZE/OFF │ NODE │         NAME           │
└─────────┴──────┴──────┴─────┴──────┴────────┴─────────┴──────┴────────────────────────┘
  进程名    进程号 属主   描述符 类型   设备号   大小/偏移  节点号  地址:端口 (状态)

netstat -anp / ss -lntp
┌───────┬────────┬────────┬───────────────────┬───────────────────┬─────────────┬───────────────┐
│ Proto │ Recv-Q │ Send-Q │  Local Address    │  Foreign Address  │    State    │ PID/Prog name │
└───────┴────────┴────────┴───────────────────┴───────────────────┴─────────────┴───────────────┘
  协议    接收队列  发送队列  本地地址:端口      远端地址:端口       连接状态     进程号/进程名
          (LISTEN 时 = 已完成连接但未被 accept 的数量)
```

图解说明：

- 三个工具的列虽然名字不同，但核心信息只有三组：**谁（USER/UID）、哪个进程（PID/PPID）、在干什么（COMMAND/CMD + 资源或端口）**。
- `VSZ` 是虚拟内存，含大量未实际分配的地址空间，判断真实占用要看 `RSS`；只看 VSZ 会严重高估。
- `Recv-Q` 在 LISTEN 行上的含义容易被忽略：它持续偏高说明应用 `accept` 太慢，连接在队列里堆积。

#### `grep` 的小陷阱

`ps aux | grep tomcat` 往往会把 `grep` 自身也匹配出来：

```text
tomcat   12345  2.3  8.6 ... /usr/bin/java ... tomcat ...
root     15000  0.0  0.0 112712  972 pts/0   S+   10:00   0:00 grep --color=auto tomcat
```

第二行就是 `grep` 自己。常用规避方式：

```bash
# 方式一：用字符类让 grep 的命令行里不出现连续的 "tomcat"
ps aux | grep [t]omcat

# 方式二：pgrep，直接输出 PID（不显示 grep 自身）
pgrep -f tomcat
pgrep -af tomcat     # 同时显示完整命令行

# 方式三：只取 PID 列
ps -ef | grep [t]omcat | awk '{print $2}'
```

`[t]omcat` 这种写法的原理：`grep` 的命令行里是 `[t]omcat` 这个字符串，正则 `[t]omcat` 匹配的是 `tomcat`，但 `[t]omcat` 这个字面串自身不匹配该正则，所以 `grep` 进程自己不会被选中。

#### 其他常用 `ps` 组合

```bash
# 按 CPU 占用从高到低排序，取前 10
ps aux --sort=-%cpu | head -10

# 按内存占用排序
ps aux --sort=-%mem | head -10

# 只看某用户的进程
ps -u tomcat

# 以树形展示父子关系
ps -ef --forest
# 或使用 pstree
pstree -p

# 只输出 PID 和命令两列（便于脚本处理）
ps -eo pid,cmd

# 自定义输出列
ps -eo pid,ppid,user,%cpu,%mem,etime,cmd
```

### 3.2 `lsof`：由端口（和文件）反查进程

`lsof`（list open files）列出**打开的文件**。在 Linux 中"一切皆文件"，套接字也是文件，所以 `lsof -i` 可以列出所有网络连接。

原文命令：

```bash
lsof -i:9092
```

`-i` 表示列出网络文件（Internet files），`[46][protocol][@hostname|hostaddr][:service|port]` 是它的参数格式。`-i:9092` 是简写，等价于按端口过滤。常见变体：

```bash
lsof -i :9092          # 端口 9092（TCP 和 UDP 都列出）
lsof -i tcp:9092       # 只看 TCP 9092
lsof -i tcp            # 所有 TCP 连接
lsof -i -P -n          # -P 不把端口转成服务名，-n 不做反向 DNS 解析（更快）
lsof -i -P -n | grep LISTEN   # 只看监听端口
```

典型输出：

```text
COMMAND   PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
java    12345 tomcat  123u  IPv4 123456      0t0  TCP *:9092 (LISTEN)
java    12345 tomcat  125u  IPv4 123999      0t0  TCP 10.0.0.5:9092->10.0.0.9:51234 (ESTABLISHED)
```

列含义：

| 列 | 含义 |
| --- | --- |
| COMMAND | 进程名 |
| PID | 进程号 |
| USER | 属主 |
| FD | 文件描述符编号（`u` 表示读写模式） |
| TYPE | 类型，如 IPv4 / IPv6 |
| DEVICE | 设备号 |
| SIZE/OFF | 大小或偏移（套接字通常为 `0t0`） |
| NODE | 协议节点号 |
| NAME | 地址与端口，括号内是连接状态 |

`lsof` 的其他高频用法：

```bash
# 某进程打开了哪些文件
lsof -p 12345

# 谁占用了某个普通文件
lsof /var/log/messages

# 某目录下被打开的文件
lsof +D /data/app

# 某用户打开的文件
lsof -u tomcat

# 某进程的网络连接
lsof -p 12345 -a -i      # -a 表示条件"与"
```

> 注意：`lsof` 需要 root 权限才能看到其他用户的文件描述符。以普通用户执行时只能看到自己的进程，输出会不全。

### 3.3 `netstat`：网络状态与端口映射

原文命令：

```bash
netstat -anop | grep PID
```

各参数含义：

| 参数 | 含义 |
| --- | --- |
| `-a` | 显示所有套接字（含监听和已建立的连接） |
| `-n` | 以数字形式显示地址和端口，不做名字解析（更快，也避免 DNS 干扰） |
| `-o` | 显示与套接字关联的**进程 PID**（Windows 上是定时器，Linux 上是 PID） |
| `-p` | 显示套接字所属的进程名和 PID |

需要说明的是：在 Linux 上 `-o`（显示定时器/keepalive 计时器）与 `-p`（显示进程）是两个不同的选项，原文 `-anop` 同时开启了 `a`、`n`、`o`、`p`。如果你的目标就是"由 PID 反查端口"，用 `-anp` 就够；`-o` 会在部分版本上输出额外的一列计时器信息。

常见组合：

```bash
# 所有监听端口及对应进程（最常用）
netstat -anp | grep LISTEN

# 指定端口
netstat -anp | grep 9092

# 指定 PID
netstat -anp | grep 12345

# 只看 TCP
netstat -antp

# 统计各状态的连接数
netstat -an | awk '/^tcp/ {print $6}' | sort | uniq -c | sort -rn
```

典型输出：

```text
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:9092            0.0.0.0:*               LISTEN      12345/java
tcp        0      0 10.0.0.5:9092           10.0.0.9:51234          ESTABLISHED 12345/java
```

列含义：

| 列 | 含义 |
| --- | --- |
| Proto | 协议（tcp / tcp6 / udp / udp6 / unix） |
| Recv-Q | 接收队列中尚未被应用读取的字节数 |
| Send-Q | 发送队列中尚未被对端确认的字节数 |
| Local Address | 本地地址:端口 |
| Foreign Address | 远端地址:端口 |
| State | 连接状态（LISTEN、ESTABLISHED、TIME_WAIT、CLOSE_WAIT 等） |
| PID/Program name | 进程号/进程名（需要 root 或同用户才能看到） |

`Recv-Q` 在 LISTEN 状态下表示**已完成连接但尚未被 accept 的连接数**，这个值持续偏高说明应用 accept 不够快。

> **重要提醒**：`netstat` 在较新的发行版中已被标记为废弃（deprecated），官方推荐使用 `ss`（socket statistics）。`ss` 直接从内核取数据，速度更快，选项也更多。

### 3.4 `ss`：现代替代方案

```bash
# 所有监听端口及进程
ss -lntp

# 所有 TCP 连接
ss -antp

# 指定端口
ss -lntp 'sport = :9092'
# 或
ss -lntp | grep 9092

# 按 PID 过滤
ss -anp | grep 12345

# 统计各状态连接数
ss -ant | awk 'NR>1 {print $1}' | sort | uniq -c | sort -rn
```

`ss` 常用参数：

| 参数 | 含义 |
| --- | --- |
| `-l` | 只显示监听套接字 |
| `-a` | 显示所有套接字 |
| `-t` | TCP |
| `-u` | UDP |
| `-x` | Unix 域套接字 |
| `-n` | 不解析服务名 |
| `-p` | 显示进程信息 |
| `-s` | 输出汇总统计 |

### 3.5 `top` / `htop`：实时观察

`ps` 是快照，要看动态变化用 `top`：

```bash
top              # 交互式实时视图
top -p 12345     # 只看某个 PID
top -u tomcat    # 只看某用户
top -b -n 1      # 批处理模式，只输出一次（便于写脚本）
```

`top` 常用交互键：

- `P`：按 CPU 排序
- `M`：按内存排序
- `T`：按累计时间排序
- `H`：显示线程
- `c`：显示完整命令行
- `1`：显示每个 CPU 核的使用率
- `k`：杀掉某个进程
- `q`：退出

`htop` 是 `top` 的增强版，支持鼠标、彩色显示和树形视图，需要单独安装。

### 3.6 `pgrep` / `pkill` / `kill`：定位与终止

```bash
# 按名字查 PID
pgrep tomcat
pgrep -f 'java.*tomcat'    # -f 匹配完整命令行
pgrep -u tomcat            # 只看某用户

# 按名字杀进程
pkill tomcat
pkill -f 'java.*tomcat'

# 按 PID 杀进程
kill 12345           # 发送 SIGTERM（15），让进程有机会清理
kill -9 12345        # 发送 SIGKILL（9），强制终止，不可被捕获
kill -HUP 12345      # 发送 SIGHUP（1），很多守护进程收到后会重载配置
```

**注意**：`kill -9` 是最后手段。进程无法捕获 SIGKILL，来不及刷新缓冲区、释放锁、清理临时文件，可能留下脏数据。优先用 `kill`（SIGTERM）。

### 3.7 排查「机器很卡」的决策树

```mermaid
flowchart TD
    A[机器很卡 / 响应慢] --> B[top 看 load average 与 CPU 分布]
    B --> C{哪个高?}
    C -->|us 用户态高| D[ps aux --sort=-%cpu 看进程]
    C -->|sy 内核态高| E[网络/中断/大量系统调用<br/>看 si 软中断]
    C -->|wa 等待 I/O 高| F[磁盘瓶颈<br/>iostat 看 %util]
    C -->|load 高但 CPU 空闲| G[大量 D 状态进程<br/>磁盘或 NFS 卡住]
    D --> H{哪个进程?}
    H -->|单个 java| I[top -H -p PID 看线程<br/>再 jstack 抓栈]
    H -->|多个且分散| J[看是不是被扫描/爆破<br/>ss -ant 统计连接]
    F --> K{哪个进程在读写?}
    K -->|日志/备份| L[错峰或限速]
    K -->|数据库| M[看慢查询与连接数]
    G --> N[ps -eo stat,pid,cmd 找出 D 状态<br/>umount NFS 或检查磁盘]
    I --> O[定位到热点线程与代码]
```

图解说明：

- 先看 load 与 CPU 分布再动手：**us 高是应用问题，sy 高是内核/网络问题，wa 高是磁盘问题**，三者处理方式完全不同。
- load 高但 CPU 空闲是最容易误判的情况，通常意味着进程都在 `D` 状态等 I/O，此时杀进程没用。
- 定位到进程后还要继续下钻到线程（`top -H`）与栈（`jstack`），否则只知道「java 慢」而不知道慢在哪段代码。

## 四、典型示例

### 示例 1：Tomcat 启动报 "Address already in use"

```bash
# 1. 报错信息
# SEVERE: Failed to initialize end point associated with ProtocolHandler ["http-nio-9092"]
# java.net.BindException: Address already in use

# 2. 由端口反查占用者
lsof -i:9092
# 输出：
# COMMAND   PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
# java    11223 tomcat  123u  IPv4  98765      0t0  TCP *:9092 (LISTEN)

# 3. 确认这个 PID 是不是我们以为的那个进程
ps -p 11223 -o pid,ppid,user,etime,cmd
# 输出：
#   PID  PPID USER     ELAPSED CMD
# 11223     1 tomcat  2-03:15:22 /usr/bin/java ... org.apache.catalina.startup.Bootstrap start

# 4. 确认它的启动用户和时间，决定是否可以直接结束
ps -ef | grep [t]omcat

# 5. 优雅停止
kill 11223

# 6. 确认端口已释放
lsof -i:9092
# 无输出即表示已释放

# 7. 重新启动 Tomcat
```

### 示例 2：查看某进程占用了哪些端口

```bash
# 先拿到 PID
PID=$(pgrep -f 'org.apache.catalina.startup.Bootstrap' | head -1)
echo $PID
# 输出：12345

# 方式一：netstat
netstat -anp | grep $PID
# 输出：
# tcp  0  0 0.0.0.0:9092  0.0.0.0:*  LISTEN  12345/java
# tcp  0  0 0.0.0.0:8005  0.0.0.0:*  LISTEN  12345/java
# tcp  0  0 10.0.0.5:9092 10.0.0.9:51234 ESTABLISHED 12345/java

# 方式二：ss
ss -lntp | grep $PID

# 方式三：lsof
lsof -p $PID -a -i

# 方式四：直接读 /proc（无第三方工具时）
ls -l /proc/$PID/fd
# 输出中形如 socket:[98765] 的就是套接字
```

### 示例 3：找出 CPU 占用最高的进程

```bash
ps aux --sort=-%cpu | head -5
# 输出：
# USER   PID  %CPU %MEM    VSZ   RSS TTY  STAT START TIME COMMAND
# mysql  2211  98.2  5.1 4521340 1408764 ?  Rl  09:12  125:43 /usr/sbin/mysqld
# root   2001   1.2  0.3  123456  12345 ?  Ss  09:00    2:10 /usr/sbin/sshd -D
```

看到 `mysql` 的 `%CPU` 接近 100 且 STAT 为 `R`，可进一步用 `top -H -p 2211` 查看是哪个线程在跑。

### 示例 4：找出内存占用最大的进程

```bash
ps aux --sort=-%mem | head -5
# 或直接看 RSS（单位 KB），比 %MEM 更直观
ps -eo pid,user,rss,cmd --sort=-rss | head -5
```

### 示例 5：查找僵尸进程

```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'
# 输出示例：
# 20011 20010 Z    [sh] <defunct>
```

拿到 PPID（这里是 20010）后去查父进程为什么不回收子进程，通常父进程存在 bug。

### 示例 6：查看进程树，定位是谁拉起的

```bash
pstree -p 12345
# 输出示例：
# systemd(1)─┬─java(12345)─┬─{java}(12346)
#            │             └─{java}(12347)
#            └─sshd(2001)───sshd(2002)───bash(2003)───pstree(20100)
```

`{}` 包起来的是线程。父进程为 1 表示它由 init/systemd 托管（通常是守护进程）。

### 示例 7：无 root 权限时查端口

```bash
# 普通用户看不到其他用户的进程映射
netstat -anp | grep 9092
# 输出可能只有：
# tcp  0  0 0.0.0.0:9092  0.0.0.0:*  LISTEN  -
# 注意最后的 "-" 表示无权查看进程信息

# 办法一：加 sudo
sudo netstat -anp | grep 9092

# 办法二：读 /proc/net/tcp（内核原始数据，无需 root）
# 第二列是本地地址:端口的十六进制，9092 的十六进制是 2384
grep -i ':2384' /proc/net/tcp
```

## 五、常见问题与注意事项

1. **`ps aux | grep xxx` 把 grep 自己也显示出来**
   用 `grep [x]xx` 规避，或改用 `pgrep -f`。

2. **普通用户查不到其他用户的进程信息**
   `lsof`、`netstat -p`、`ss -p` 的进程列需要相应权限。`ps aux` 可以看到所有进程的基本信息，但 `lsof` 打开的文件描述符列表会受限。需要完整信息请用 `sudo`。

3. **`lsof` 提示 `command not found`**
   默认最小化安装的系统通常不带 `lsof`。安装：`yum install lsof`（RHEL 系）或 `apt-get install lsof`（Debian 系）。没有 `lsof` 时可以用 `ss -lntp` 替代。

4. **`netstat` 提示 `command not found`**
   属于 `net-tools` 包（RHEL 7 及更早默认包含，RHEL 8+ 需要手动安装）。新系统建议直接用 `ss`（属于 `iproute2` 包，默认安装）。

5. **找不到进程，但端口明明被占用**
   可能的原因：
   - 进程属于其他用户或处于其他 PID 命名空间（**容器**）。在宿主机上看容器内进程，需要进入对应命名空间：`nsenter -t <容器内PID> -n netstat -anp`，或 `docker exec -it <容器> ss -lntp`。
   - 权限不足导致显示不全，用 `sudo` 重试。
   - 进程刚退出、端口处于 `TIME_WAIT`（此时不会有 PID）。

6. **`TIME_WAIT` 很多**
   大量 `TIME_WAIT` 是主动关闭方在等待 2MSL 后的正常状态，通常无害。`CLOSE_WAIT` 堆积才是问题信号，说明对端已关闭而本端程序没有 `close()` 套接字，往往是代码 bug 或连接池配置不当。

7. **`ps` 的 `%CPU` 不等于瞬时 CPU 使用率**
   `ps` 的 `%CPU` 是"进程累计 CPU 时间 ÷ 进程运行时间"得到的平均值，长时间运行的进程会被平均掉。要看瞬时值请用 `top`。

8. **进程名被截断**
   `ps aux` 的 COMMAND 列默认可能截断。`ps auxww` 或 `ps -efww` 可以显示完整命令行，`ww` 表示不限制宽度。

9. **`kill` 之后进程还在**
   检查是否杀错了 PID（PID 已被其他进程复用），或者该进程忽略了 SIGTERM。确认后再用 `kill -9`。若是僵尸进程（STAT 为 Z），`kill` 无效，必须让父进程回收，或重启父进程。

10. **PID 复用**
    PID 会被复用。拿到 PID 后应尽快操作，并先确认 `ps -p <PID>` 显示的命令确实是目标进程。

11. **`grep PID` 可能匹配到无关内容**
    原文 `netstat -anop | grep PID` 中，如果直接写数字，可能匹配到端口号、时间戳等无关列。更稳妥的做法是用 `grep -w` 做整词匹配，或改用 `ss -p | grep 'pid=12345'`。

12. **`/proc/<PID>` 目录消失**
    说明进程已退出。这是判断"进程是否还活着"最直接的方式：

    ```bash
    [ -d /proc/12345 ] && echo alive || echo dead
    ```

## 六、小结

```mermaid
mindmap
  root((查看进程))
    名字到 PID
      ps aux 看 CPU 内存
      ps -ef 看 PPID
      grep [x]xx 排除自身
      pgrep -f 直接出 PID
    端口到 PID
      lsof -i:端口
      ss -lntp 首选
      netstat -anp 旧工具
    PID 到详情
      ps -p PID -o
      lsof -p PID -a -i
      /proc/PID/fd
      pstree -p
    动态观察
      top -p PID
      top -H 看线程
      htop 增强版
    状态码
      R 运行
      S 睡眠
      D 不可中断
      T 暂停
      Z 僵尸
    常见坑
      权限不足看不到进程列
      容器 PID 命名空间
      TIME_WAIT / CLOSE_WAIT
      PID 复用
      kill -9 是最后手段
```

图解说明：

- 六个分支正好覆盖「三条转换路径（名字→PID、端口→PID、PID→详情）+ 动态观察 + 状态解读 + 坑」。
- 工具选择上记住一句：新系统优先 `ss`，`netstat` 属旧工具；`lsof` 的强项是「文件 ↔ 进程」双向查询。
- 最后两支是排查卡住时的突破口：先怀疑权限与容器命名空间，再考虑连接状态与 PID 复用。



- 排查进程问题的主线是：**名字 → PID → 详情**。`ps` + `grep` 解决"名字到 PID"，`lsof -i` / `netstat -p` / `ss -p` 解决"端口与 PID 的互相映射"。
- 原文三条命令：
  - `ps aux | grep tomcat`、`ps -ef | grep tomcat` —— 查 Tomcat 的 PID；前者带资源占用列，后者带 PPID。
  - `lsof -i:9092` —— 由端口 9092 反查占用进程。
  - `netstat -anop | grep PID` —— 由 PID 查该进程的端口与连接信息。
- `ps aux`（BSD 风格，看 CPU/内存）与 `ps -ef`（SysV 风格，看 PPID/父子关系）是最基础的组合，配合 `grep [x]xx` 避免匹配到 grep 自身。
- `lsof` 的强项是"文件 ↔ 进程"的双向查询；`netstat`/`ss` 的强项是连接状态与端口统计。新系统优先用 `ss`，`netstat` 已属旧工具。
- 动态观察用 `top`/`htop`；批量脚本处理用 `pgrep`、`ps -eo`、`awk`；兜底手段是直接读 `/proc/<PID>/`。
- 权限、容器命名空间、`TIME_WAIT`/`CLOSE_WAIT` 是"查不到"或"杀不掉"时最常见的三个坑。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
