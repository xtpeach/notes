---
title: Linux<Redis安装和部署>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<Redis安装和部署>

> **一句话**：Redis 源码部署只有四步（解压 → make → 改 `redis.conf` → 启动），真正决定它能不能被安全、稳定地用在生产上的，是 `bind` / `protected-mode` / `requirepass` / `dir` 这几个配置项。

## 一、背景：Redis 是什么，为什么手工部署

Redis（Remote Dictionary Server，远程字典服务）是一款开源的**内存数据结构存储系统**，由 Salvatore Sanfilippo（antirez）于 2009 年发布。它以键值（key-value）形式组织数据，但 value 不只是字符串，而可以是字符串（string）、哈希（hash）、列表（list）、集合（set）、有序集合（sorted set / zset）、位图（bitmap）、HyperLogLog、地理空间（geo）、流（stream）等多种结构。

因为数据主要放在内存中，Redis 的读写延迟通常在微秒到亚毫秒级，单实例轻松达到每秒数万到十多万次操作，这是它被广泛采用的根本原因。典型用途包括：

- **缓存**：旁路缓存（cache-aside）降低数据库压力；
- **会话存储**：分布式 Session 共享；
- **排行榜 / 计数器**：利用 zset 与 `INCR`；
- **消息队列**：利用 list（`LPUSH`/`BRPOP`）或 stream；
- **分布式锁**：`SET key value NX PX ttl`（需要注意这不是严格安全的锁，复杂场景要用 Redlock 或带 fencing token 的方案）；
- **限流、签到、UV 统计**：bitmap、HyperLogLog 等结构。

Redis 有三种常见部署形态：**单机（standalone）**、**主从复制（replication）**、**哨兵（Sentinel，高可用）** 与 **Cluster（分片集群）**。本文记录的是最基础的单机部署，后续所有形态都建立在"能正确编译、正确配置、正确启动"之上。

安装方式选择：

| 方式 | 命令 | 适用 |
| --- | --- | --- |
| 包管理器 | `yum install redis` / `apt-get install redis-server` | 快速验证、非定制需求 |
| 官方仓库 | 添加 EPEL 或 redis.io 的 yum/apt 源 | 想要较新版本且有包管理 |
| 源码编译 | 本文方式 | 需要指定版本、离线环境、定制编译项 |

原文使用源码编译，版本 5.0.3。**版本提醒**：5.0.3 发布于 2019 年前后，已不在维护周期内。当前主流版本是 6.x / 7.x / 8.x，配置项与命令存在差异（例如 6.0 引入 ACL、7.0 引入 Functions 与多 AOF 文件、7.x 起部分配置名调整）。本文中涉及的具体配置项请以具体版本的 `redis.conf` 注释为准，`redis.conf` 文件本身带有非常详尽的英文注释，是最权威的本地参考。

## 二、核心概念与原理

### 2.1 单线程事件循环模型

Redis 的核心命令执行是**单线程**的：主线程在一个事件循环（event loop）里通过 I/O 多路复用（epoll、kqueue、select）同时监听大量客户端连接。这带来两个结论：

- **好处**：所有命令天然串行执行，不需要加锁，没有锁竞争与上下文切换开销，数据结构实现可以做到非线程安全而无需同步。
- **代价**：单条**慢命令**会阻塞整个实例。`KEYS *`、大 key 的 `HGETALL`、对百万元素的集合做 `SMEMBERS` 都会让其他请求排队，这就是生产上禁止 `KEYS *`、要求用 `SCAN` 的原因。

Redis 6.0 起引入了**多线程 I/O**（`io-threads`），但它只把网络读写与协议解析放到多个线程，命令执行仍在主线程，因此"单线程执行"的核心模型没有变。

```text
                 ┌─────────────── 客户端连接（多个） ───────────────┐
                 │                                                  │
   client A ─────┤                                                  ├───── client C
   client B ─────┘                                                  └───── client D
                                    │  socket 可读事件
                                    ▼
                    ┌───────────────────────────────────┐
                    │   I/O 多路复用（epoll / kqueue）  │
                    │   一次返回「哪些连接有数据」       │
                    └───────────────────────────────────┘
                                    │
                    ┌───────────────▼───────────────┐
                    │  6.0+ 可选：io-threads 解析协议 │  ← 只做读/写与解析
                    └───────────────┬───────────────┘
                                    │
                    ┌───────────────▼───────────────┐
                    │   主线程：串行执行命令          │  ← 永远单线程
                    │   GET / SET / HGETALL ...      │
                    └───────────────┬───────────────┘
                                    │
                          内存数据结构（单线程无锁）

  慢命令（KEYS *、大 key HGETALL）在这里排队 ──► 后面所有请求全部跟着等
```

图解说明：

- 多路复用解决的是「一个线程怎么同时盯住上万个连接」，**不是**「怎么并行执行命令」——命令队列永远只有一条。
- 慢命令的危害是全局的：它卡住的是整条队列，而不只是发起它的那条连接，这就是生产禁用 `KEYS *` 的根本原因。
- 6.0 的 `io-threads` 只把「网络读写 + 协议解析」摊到多个线程，执行的串行性没变，所以它优化的是网络 I/O 密集场景，不解决慢命令问题。

### 2.2 持久化：RDB 与 AOF

Redis 是内存数据库，进程退出数据就没了，所以需要持久化：

- **RDB（Redis Database）**：在某个时刻把整个数据集做成**快照**（`.rdb` 文件）。由 `save` 规则或 `BGSAVE` 触发，`BGSAVE` 会 `fork` 子进程去写盘，主线程继续服务。优点是文件紧凑、恢复快；缺点是可能丢失最后一次快照之后的数据。
- **AOF（Append Only File）**：把每条**写命令**追加到日志文件。`appendfsync` 可选 `always`（每条都 fsync，最安全也最慢）、`everysec`（每秒 fsync，默认，折中）、`no`（交给 OS）。AOF 文件过大时会触发重写（rewrite）压缩。
- 两者可同时开启，Redis 重启时若 AOF 开启则优先加载 AOF。

原文只做了最基础的部署，没有改持久化配置，默认是 RDB（`save` 规则开启）+ AOF 关闭。生产环境建议明确决定持久化策略。

```mermaid
flowchart TD
    A[写命令到达主线程] --> B[改内存数据结构]
    B --> C{RDB 快照规则触发?}
    C -->|save 规则命中 或 BGSAVE| D[fork 子进程]
    D --> E[子进程遍历内存写 dump.rdb<br/>主线程继续服务]
    C -->|否| F{AOF 是否开启?}
    E --> F
    F -->|appendonly yes| G[追加写命令到 AOF 缓冲区]
    G --> H{appendfsync 策略}
    H -->|always| I[每条命令都 fsync<br/>最安全 最慢]
    H -->|everysec| J[每秒 fsync 一次<br/>默认 折中]
    H -->|no| K[交给 OS 决定<br/>最快 最易丢]
    F -->|appendonly no| L[仅内存 进程退出即丢]
    I --> M[AOF 过大触发 rewrite 压缩]
    J --> M
    K --> M
    M --> N[重启时：有 AOF 优先加载 AOF<br/>否则加载 RDB]
```

图解说明：

- RDB 是**时间点快照**（丢最后一次快照之后的数据），AOF 是**命令日志**（丢多少取决于 fsync 策略），两者可以同时开。
- RDB 的 `fork` 是它的关键设计：主线程几乎不被阻塞，代价是 fork 瞬间的内存页复制开销——所以大内存实例 + 大 key 会让 fork 变慢。
- 重启加载顺序固定为「有 AOF 用 AOF，否则用 RDB」，所以同时开启时 RDB 相当于兜底。

### 2.3 网络安全：bind、protected-mode、requirepass

这是原文配置部分的重点，三个配置项共同决定"谁能连、连上后能不能操作"：

**`bind`**

指定 Redis 监听的网卡地址。默认 `bind 127.0.0.1` 表示只接受本机连接，外部机器完全连不上。原文说"若想让其他机器访问该机器 redis 服务请关闭 127.0.0.1 绑定"，可操作的做法有两种：

- 注释掉 `bind` 行（Redis 会监听所有网卡）；
- 或改成 `bind 0.0.0.0`（效果相同，显式写法）。

**`protected-mode`**

Redis 3.2 引入的保护开关，默认 `yes`。它的语义是：**当 Redis 没有配置 `bind`、也没有设置 `requirepass` 时，只接受来自本机回环地址的连接**，拒绝外部连接。

这里有一个很多人踩的坑：很多人以为"注释掉 bind 就等于对外开放"，实际上如果 `protected-mode` 还是 `yes`，外部依然连不上并会收到 `DENIED Redis is running in protected mode`。所以原文的"关闭保护模式"和"关闭 127.0.0.1 绑定"通常是**成对出现**的。

反过来，如果已经设置了 `requirepass`，`protected-mode` 的限制就不再生效（因为未认证用户反正什么都做不了）。

**`requirepass`**

设置客户端连接后需要 `AUTH` 的密码。配置示例：

```text
requirepass yourStrongPasswordHere
```

注意：

- Redis 的密码是**明文**写在配置文件里的，`CONFIG GET requirepass` 也能取到，权限控制要靠操作系统文件权限（`chmod 600`）。
- Redis 的 `AUTH` 是明文传输的，在不受信任的网络上需要配合 TLS（Redis 6.0+ 支持 TLS）或 SSH 隧道。
- Redis 6.0 引入 **ACL**，可以用 `ACL SETUSER` 做更细粒度的用户名 + 密码 + 命令权限控制，比单一 `requirepass` 更推荐。ACL 与 `requirepass` 的关系与优先级请以具体版本为准。

### 2.4 关键结论：安全配置三件套

```text
bind 0.0.0.0          # 或注释掉 bind
protected-mode no     # 关闭保护模式
requirepass <密码>     # 必须设密码
```

**但请注意**：把 Redis 暴露到公网且密码较弱，是历史上最常见的服务器入侵入口之一（攻击者通过 `CONFIG SET dir` + `CONFIG SET dbfilename` 写入 SSH 公钥或计划任务）。因此正确的做法是：

1. `bind` 只绑定到内网网卡地址，而不是 `0.0.0.0`；
2. 防火墙（firewalld / iptables / 安全组）只放行需要访问的源 IP；
3. 必须设强密码；
4. 尽量启用 ACL（6.0+）并禁用危险命令（`CONFIG`、`FLUSHALL`、`DEBUG` 等）。

```mermaid
flowchart TD
    A[外部客户端发起连接] --> B{bind 包含的地址<br/>是否覆盖该来源?}
    B -->|否| C[连接被拒绝<br/>Connection refused]
    B -->|是| D{protected-mode 是 yes?}
    D -->|no| E{是否已 AUTH?}
    D -->|yes| F{是否设置了 requirepass?}
    F -->|否 且 bind 未配置| G[DENIED Redis is running<br/>in protected mode]
    F -->|是| E
    E -->|否| H[(error) NOAUTH<br/>Authentication required]
    E -->|是| I[命令正常执行]
    C --> J[排查：ss -lntp 看监听地址<br/>+ 防火墙/安全组]
    G --> K[排查：设 requirepass 或 bind<br/>不要只注释 bind]
    H --> K
```

图解说明：

- 三个配置项各管一段：`bind` 管「能不能连上」，`protected-mode` 是「没绑地址又没密码时的兜底拒绝」，`requirepass` 管「连上后能不能操作」。
- 最常见的误判是「我注释掉 bind 了为什么外部还是连不上」——因为 `protected-mode` 还是 `yes`，此时应同时设密码而不是关保护模式。
- 一旦设了 `requirepass`，`protected-mode` 的限制就自动失效（未认证用户本来就什么都做不了），所以**设强密码是性价比最高的一步**。

## 三、详细安装与部署过程

### 3.1 上传 redis 包并解压

```bash
tar -zxvf redis-5.0.3.tar.gz
```

参数：`-z` gzip、`-x` 解包、`-v` 详细、`-f` 文件。

源码包结构（解压根目录）：

```text
redis-5.0.3/
├── src/               # 源码与编译产物（redis-server、redis-cli、redis-benchmark 等）
├── deps/              # 内置依赖（jemalloc、hiredis、linenoise、lua 等）
├── redis.conf         # 默认配置文件（部署时最常改的文件）
├── sentinel.conf      # 哨兵默认配置
├── utils/             # 辅助脚本（install_server.sh 等）
├── tests/             # 测试用例
└── Makefile
```

注意 `redis.conf` 在**源码根目录**，编译安装后并不会自动复制到别处，所以原文直接引用 `/home/redis/redis-5.0.3/redis.conf` 是可行的。但生产上更推荐把它复制到 `/etc/redis/`，避免源码目录被误删导致配置丢失。

```mermaid
flowchart TD
    A[上传 redis-5.0.3.tar.gz] --> B[tar -zxvf 解压]
    B --> C[cd redis-5.0.3]
    C --> D[make 编译]
    D --> E{编译报错?}
    E -->|缺 gcc/make| F[yum install -y gcc make<br/>或 build-essential]
    E -->|jemalloc 头文件缺失| G[make MALLOC=libc]
    E -->|无报错| H[可选 make test / make install]
    F --> D
    G --> H
    H --> I[改 redis.conf]
    I --> I1[daemonize yes]
    I1 --> I2[bind 内网地址]
    I2 --> I3[protected-mode / requirepass]
    I3 --> I4[dir /var/lib/redis 等]
    I4 --> J[redis-server redis.conf 启动]
    J --> K{ps / ss / 日志 验证}
    K -->|通过| L[可选：写 systemd unit 托管]
    K -->|失败| M[看 logfile 与 ss -lntp<br/>对照第四节的报错清单]
    M --> I
```

图解说明：

- 编译阶段的两个报错分支最常见：缺构建工具链、jemalloc 编译失败，后者用 `make MALLOC=libc` 绕过（代价是高并发下内存碎片可能更明显）。
- 配置改动集中在启动之前完成，改完再启动比「启动后线上改」安全得多。
- 验证不只看进程在不在，还要看 `ss -lntp` 的监听地址是否是预期的那个网卡——`bind` 配错时进程照样存在，但外部连不上。

### 3.2 安装 redis（编译）

```bash
cd /home/redis/redis-5.0.3

make
```

要点：

- Redis 的 `Makefile` 不走 `./configure`，直接 `make` 即可；它会先自动编译 `deps/` 下的 jemalloc 等依赖。
- 常见报错与处理：
  - `make: command not found` → 缺构建工具：`yum install -y gcc make`（或 `apt-get install -y build-essential`）。
  - `cc: command not found` → 同上。
  - `zmalloc.h:50:31: fatal error: jemalloc/jemalloc.h: No such file or directory` → jemalloc 编译失败，可以改用系统 malloc：`make MALLOC=libc`。注意 `libc` 模式在高并发下内存碎片可能更明显，是否可接受取决于场景。
- 建议接着跑一遍测试与安装：
  ```bash
  make test          # 可选，耗时较长，验证编译产物正确性
  sudo make install  # 把 redis-server、redis-cli 等装到 /usr/local/bin
  ```
  `make install` 后就能在任意目录直接敲 `redis-server`、`redis-cli`，不必每次 `cd src`。原文的写法是不执行 `make install`、直接用 `src/` 下的二进制，这也可以，只是每次都要写相对路径。

编译产物说明（都在 `src/` 下）：

| 二进制 | 作用 |
| --- | --- |
| `redis-server` | 服务端 |
| `redis-cli` | 命令行客户端 |
| `redis-benchmark` | 压测工具 |
| `redis-check-aof` / `redis-check-rdb` | AOF / RDB 文件校验与修复 |

### 3.3 修改 redis 配置

配置文件位置为：`/home/redis/redis-5.0.3/redis.conf`

**（1）将 `daemonize` 属性改为 `yes`（表明需要在后台运行）**

```text
daemonize yes
```

- 默认是 `no`，Redis 会在前台运行，占住终端，Ctrl+C 就退出。
- 设为 `yes` 后，Redis 启动时 `fork` 出子进程自己后台运行，父进程退出，命令行立即返回。
- 前台模式在容器里反而是推荐的（Docker 需要前台进程），但传统 Linux 部署用 `yes`。
- 配套项：`pidfile /var/run/redis_6379.pid` 指定 pid 文件路径；`logfile /var/log/redis/redis.log` 指定日志文件（不设则输出到 `/dev/null`，后台模式下会丢日志）。

**（2）若想让其他机器访问该机器 redis 服务请关闭 127.0.0.1 绑定**

```text
# bind 127.0.0.1          ← 注释掉
# 或显式监听所有网卡
bind 0.0.0.0
```

更安全的做法是只绑定内网网卡：

```text
bind 127.0.0.1 10.0.0.15
```

**（3）关闭保护模式 `protected-mode`**

```text
protected-mode no
```

**（4）设置密码 `requirepass`**

```text
requirepass YourStr0ngP@ssw0rd
```

注意：改了配置文件后如果密码已生效，重启服务前请确认运维脚本里有对应的 `AUTH`，否则自动化任务会全部失败。

**（5）其他值得一并确认的配置（按需）**

```text
port 6379                        # 监听端口
dir /var/lib/redis               # RDB/AOF 文件存放目录，需存在且可写
dbfilename dump.rdb              # RDB 文件名
appendonly yes                   # 开启 AOF
appendfsync everysec             # AOF 刷盘策略
maxmemory 4gb                    # 内存上限
maxmemory-policy allkeys-lru     # 内存淘汰策略
timeout 0                        # 客户端空闲超时（0=不超时）
```

关于 `dir`：默认是当前工作目录（`.`）。这非常危险——如果以 root 身份在 `/` 下启动 Redis，`dump.rdb` 会写到根目录；这也是"写 SSH 公钥"攻击能成立的原因。**务必显式设置 `dir` 到专用目录**。

```text
原笔记的「源码目录即部署目录」布局（可直接跑，但不便于运维）

/home/redis/redis-5.0.3/
├── redis.conf              ← 配置文件与二进制放一起，源码目录被删就全没了
├── src/
│   ├── redis-server        ← 启动时要写相对/绝对路径
│   ├── redis-cli
│   ├── redis-benchmark
│   ├── redis-check-aof
│   └── redis-check-rdb
├── dump.rdb                ← dir 默认是「当前工作目录」，跑在哪就写在哪！
└── ...

生产推荐布局（职责分离，配置/数据/日志各归各位）

/etc/redis/redis.conf           ← 配置（chmod 600，含 requirepass）
/usr/local/bin/redis-server     ← make install 后的二进制
/usr/local/bin/redis-cli
/var/lib/redis/                 ← dir 指向这里，权限 redis:redis 0700
├── dump.rdb                    ← RDB 快照
└── appendonlydir/              ← 7.x 多 AOF 文件（版本相关）
/var/log/redis/redis.log        ← logfile 指向这里
/var/run/redis_6379.pid         ← pidfile 指向这里
/run/redis/                     ← 建议独立用户，勿用 root
```

图解说明：

- 左侧布局是原文的写法，能跑但把配置、二进制、数据混在源码目录里，一旦清理源码目录就会连带丢配置与数据。
- 右侧布局对应 `redis.conf` 里 `dir` / `dbfilename` / `logfile` / `pidfile` 四个配置项，各自指向独立目录。
- 最危险的是 `dir` 用默认值：Redis 会把 `dump.rdb` 写到**启动时的工作目录**，用 root 在 `/` 下启动就写到根目录，这也是「CONFIG SET dir + dbfilename 写 SSH 公钥」攻击能成立的前提。

### 3.4 启动 redis

```bash
cd /home/redis/redis-5.0.3/src

./redis-server /home/redis/redis-5.0.3/redis.conf
```

说明：

- `redis-server <配置文件>` 指定配置文件启动；**不带参数时使用内置默认配置**（前台运行、端口 6379），所以生产上必须显式传配置文件。
- 因为配置里 `daemonize yes`，命令会立即返回。
- 若想临时覆盖某个配置项而不改文件，可以用 `--` 传参（会覆盖配置文件中的同名项）：
  ```bash
  ./redis-server /home/redis/redis-5.0.3/redis.conf --port 6380 --daemonize yes
  ```

启动后验证：

```bash
# 看进程
ps -ef | grep redis-server
# 看端口
ss -lntp | grep 6379
# 看日志（若配置了 logfile）
tail -f /var/log/redis/redis.log
```

### 3.5 关闭 redis

```bash
cd /home/redis/redis-5.0.3/src

./redis-cli shutdown
```

说明：

- `shutdown` 会让服务端先完成必要的持久化（若配置了 `save` 或 AOF）再退出，属于**优雅关闭**，数据更安全。
- 如果设置了 `requirepass`，必须先认证，否则报错：
  ```bash
  ./redis-cli -a YourStr0ngP@ssw0rd shutdown
  ```
  注意 `-a` 把密码写在命令行会进入 shell 历史和 `ps` 输出，更安全的做法是设置环境变量 `REDISCLI_AUTH`（Redis 6.0+ 的 redis-cli 支持）或用 `-a` 提示输入。
- 若服务卡死无法正常关闭，可 `kill <pid>`（会触发信号处理做清理）；**不要**用 `kill -9` 除非确认数据可丢弃，因为可能造成 RDB/AOF 不完整。
- 只关闭本机默认实例时 `redis-cli shutdown` 即可；要关远程实例需 `-h host -p port`。

### 3.6 连接 redis

基本连接：

```bash
# 本机默认端口
./redis-cli

# 指定主机端口
./redis-cli -h 127.0.0.1 -p 6379

# 带密码（明文出现在 ps 中，谨慎）
./redis-cli -h 127.0.0.1 -p 6379 -a YourStr0ngP@ssw0rd

# 安全的密码方式（推荐，Redis 6.0+）
export REDISCLI_AUTH='YourStr0ngP@ssw0rd'
./redis-cli
```

连上后的典型交互：

```text
127.0.0.1:6379> PING
PONG
127.0.0.1:6379> AUTH YourStr0ngP@ssw0rd
OK
127.0.0.1:6379> SET site "example.com"
OK
127.0.0.1:6379> GET site
"example.com"
127.0.0.1:6379> INFO server
# Server
redis_version:5.0.3
os:Linux 3.10.0-693.el7.x86_64 x86_64
process_id:12345
tcp_port:6379
...
127.0.0.1:6379> exit
```

如果没先 `AUTH` 就执行写命令，会得到：

```text
(error) NOAUTH Authentication required.
```

`INFO` 是最常用的诊断命令，配合子段落使用：

```bash
redis-cli INFO server      # 版本、端口、pid、运行天数
redis-cli INFO memory      # 内存占用、碎片率
redis-cli INFO clients     # 连接数
redis-cli INFO stats       # 命令统计、命中率
redis-cli INFO replication # 主从状态
redis-cli INFO keyspace    # 各 db 的 key 数量
```

一次性执行（脚本里常用）：

```bash
redis-cli -h 127.0.0.1 -p 6379 GET site
redis-cli --scan --pattern 'user:*' | head -100
```

### 3.7 做成 systemd 服务

源码部署后建议写一个 unit 文件，避免靠手工命令启停：

```ini
# /etc/systemd/system/redis.service
[Unit]
Description=Redis In-Memory Data Store
After=network.target

[Service]
Type=forking
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
ExecStop=/usr/local/bin/redis-cli -a YourStr0ngP@ssw0rd shutdown
PIDFile=/var/run/redis_6379.pid
Restart=on-failure
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

要点：先创建专用用户与目录（`useradd -r -s /sbin/nologin redis`、`mkdir -p /var/lib/redis /etc/redis`、`chown -R redis:redis /var/lib/redis`），**不要用 root 跑 Redis**；`LimitNOFILE` 要调大，否则高并发连接会被文件描述符上限卡住。

```mermaid
sequenceDiagram
    participant S as systemd
    participant P as redis-server（fork 模式）
    participant C as redis-cli
    S->>P: ExecStart=redis-server /etc/redis/redis.conf
    Note over P: 读配置 → daemonize yes → fork 子进程<br/>父进程退出
    P-->>S: 写 pidfile /var/run/redis_6379.pid
    Note over S: Type=forking 靠 pidfile 判定「已就绪」
    S->>S: 记录 MainPID，状态 active (running)
    Note over P: 后台持续服务；崩溃则触发 Restart=on-failure
    S->>C: ExecStop=redis-cli -a 密码 shutdown
    C->>P: SHUTDOWN 命令
    Note over P: 完成 RDB/AOF 持久化后优雅退出
    P-->>S: 进程退出，pidfile 清理
    S->>S: 状态变为 inactive (dead)
```

图解说明：

- `Type=forking` 是这段 unit 的关键：它告诉 systemd「启动命令会自己 fork 后退出，请等 pidfile 出现再算启动成功」，与 `daemonize yes` 正好配套。
- 用 `redis-cli shutdown` 而不是 `kill -9`，能让 Redis 先完成持久化再退出，避免 RDB/AOF 不完整。
- `Restart=on-failure` 只在异常退出时重启，正常 `shutdown` 不会触发，符合「服务被主动停掉就别自己起来」的预期。

## 四、常见问题与注意事项

1. **`NOAUTH Authentication required`**。设了 `requirepass` 后没认证。执行 `AUTH <密码>` 或用 `-a`。
2. **`DENIED Redis is running in protected mode`**。没绑地址又没设密码时，外部连接被拒。解法是设 `bind`/`requirepass`（推荐）或关闭 `protected-mode`。
3. **`Connection refused`**。服务没起、端口不对、或防火墙拦截。先 `ps`/`ss` 确认进程和监听地址，再查 firewalld/安全组。注意 `bind 127.0.0.1` 时外部 `redis-cli -h <外网IP>` 必然失败。
4. **`Could not connect to Redis at 127.0.0.1:6379: Resource temporarily unavailable`** 或连接挂住。多半是 `maxclients` 或文件描述符不足；也可能是主线程被慢命令阻塞。
5. **`WARNING: overcommit_memory is set to 0`**。Redis 启动时会警告。建议设置 `vm.overcommit_memory = 1`（写入 `/etc/sysctl.conf` 后 `sysctl -p`），避免 `fork` 因内存不足失败导致 BGSAVE/AOF 重写失败。
6. **`WARNING: the TCP backlog setting of 511 cannot be enforced`**。调大 `net.core.somaxconn`（如 1024 以上）。
7. **`WARNING you have Transparent Huge Pages (THP) support enabled`**。建议关闭 THP（`echo never > /sys/kernel/mm/transparent_hugepage/enabled`），否则可能造成延迟毛刺。
8. **启动后找不到 pid 文件**。`daemonize yes` 下会写 `pidfile` 指定的路径；若路径目录不存在或无权限会失败。
9. **`make` 报 jemalloc 错误**。用 `make MALLOC=libc` 绕过。
10. **不要用 `KEYS *`**。它会遍历全库并阻塞主线程，生产上用 `SCAN` 系列（`SCAN`、`HSCAN`、`SSCAN`、`ZSCAN`）增量遍历。
11. **大 key 是隐患**。单个 value 过大（百万元素的集合、几十 MB 的字符串）会导致 `fork` 慢、删除阻塞、内存碎片。可用 `redis-cli --bigkeys` 扫描，或用 `UNLINK` 代替 `DEL` 异步删除。
12. **RDB/AOF 文件权限**。`dir` 目录必须可写，否则持久化会静默失败，日志里会有 `Background save error`。
13. **升级与兼容**。不同大版本的 RDB 文件格式不保证向后兼容（旧版本无法读新版本的 RDB）。升级前先在测试环境验证，并保留旧版本二进制以便回滚。
14. **单机不等于高可用**。单机实例进程挂掉就全没了。要高可用需要主从 + Sentinel，或 Redis Cluster。数据重要时必须做主从复制并定期演练故障切换。

## 五、小结

- Redis 源码部署四步：**解压 tarball → `make` 编译（必要时 `make MALLOC=libc`）→ 改 `redis.conf` → `redis-server <conf>` 启动**。
- 配置文件四个必改项：`daemonize yes`（后台运行）、`bind`（开放访问）、`protected-mode no`（关闭保护模式）、`requirepass`（设密码）。三者关系是：`bind` 决定监听哪张网卡，`protected-mode` 是"没绑地址且没密码时拒绝外部连接"的兜底，`requirepass` 是认证关。
- 停止用 `redis-cli shutdown`（优雅，会做持久化），带密码时需先认证；连接后用 `PING`、`INFO` 做验证与诊断。
- 安全是重点：不要 `0.0.0.0` + 弱密码暴露公网，务必绑内网地址 + 防火墙 + 强密码（有条件用 6.0+ 的 ACL），并显式设置 `dir` 到专用目录。
- 生产落地补齐三件事：systemd unit + 专用非 root 用户、明确持久化策略（RDB/AOF）、系统参数调优（`vm.overcommit_memory`、THP、somaxconn、文件描述符）。
- 配置项与命令随版本变化较大（6.0 ACL、7.x 多 AOF 等），遇到行为不一致请以具体版本的 `redis.conf` 注释与官方文档为准。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
- [linux-yum离线包](linux-yum-offline-packages.md)
