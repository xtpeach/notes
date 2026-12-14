---
title: redis<安装>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<安装>

## 一、背景与安装方式概览

Redis 是用 C 语言编写的内存数据结构服务器，官方主要面向 Linux / Unix 环境发布，源码编译是最通用、最可控的安装方式；在 Windows 上则通常使用第三方或官方提供的预编译包。常见安装路径有四种：

1. **源码编译安装**（Linux 通用，版本可控，生产环境推荐）；
2. **发行版包管理器安装**（如 `apt`/`yum`，方便但版本往往偏旧）；
3. **Windows 预编译包**（解压即用，适合本地学习与开发测试）；
4. **容器镜像**（如 Docker，便于环境隔离与快速拉起）。

本篇笔记以 Windows 与 Linux（源码编译）两种方式为主线，记录完整步骤、关键配置项与常见坑点。**涉及版本差异的命令与配置项请以具体版本为准。**

### 1.1 版本怎么选

- **优先选择稳定版本**。Redis 的偶数/奇数版本号曾用于区分稳定与开发版，但发布节奏与版本策略会变化，判断"哪个版本适合生产"应参考官方发布说明，而不是只看版本号奇偶。
- **看生态兼容性**。客户端驱动、代理层（如各类中间件）、运维工具对新版本的支持往往有滞后，升级前要确认整条链路都已就绪。
- **注意废弃的命令与配置项**。例如 `SLAVEOF` 系列配置项在新版本中逐渐被 `REPLICAOF` 系列取代；跨大版本升级时应对照新版本的 `redis.conf` 与命令文档逐项核对。
- **先在测试环境验证**。用一份真实数据文件验证新版本能否正常加载与运行，再安排生产升级。

## 二、Windows 安装

下载地址：https://github.com/MSOpenTech/redis/releases。

Redis 支持 32 位和 64 位。这个需要根据你系统平台的实际情况选择，这里我们下载 Redis-x64-xxx.zip压缩包到 C 盘，解压后，将文件夹重新命名为 redis。

解压后的目录通常包含以下几类文件（具体文件名以实际下载的包为准）：

- `redis-server.exe`：服务端程序；
- `redis-cli.exe`：命令行客户端；
- `redis.windows.conf`：Windows 下的配置文件；
- `redis-benchmark.exe`：性能测试工具；
- `redis-check-aof.exe` / `redis-check-rdb.exe`：AOF 与 RDB 文件检查修复工具。

### 2.1 运行服务端

在命令行中切换到 `C:\redis` 目录，启动服务端：

```bash
cd C:\redis
redis-server.exe redis.windows.conf
```

启动成功后窗口会打印启动日志并保持前台运行（末尾通常出现 `Ready to accept connections` 之类的提示）。**不要关闭这个窗口**，否则服务端就停止了。

### 2.2 连接与验证

这时候另启一个cmd窗口，原来的不要关闭，不然就无法访问服务端了。

切换到redis目录下运行 redis-cli.exe 。

```bash
C:\redis>redis-cli.exe
127.0.0.1:6379> ping
PONG
```

以上说明我们已经成功安装了redis。

说明：

- 默认端口是 `6379`，`redis-cli` 不带参数时连接本机默认端口；若服务端端口被修改，需要用 `redis-cli.exe -p <端口>` 指定。
- `PING` 返回 `PONG` 表示服务端正常响应；若返回连接错误，说明服务端未启动或端口/防火墙不通。

### 2.3 Windows 上需要知道的几点

- MSOpenTech 仓库已长期不再维护，其版本通常停留在较老的 Redis 版本上；Windows 平台上的可用版本、来源与支持情况**以具体版本与官方说明为准**。
- Windows 版本在持久化、复制等特性上可能与 Linux 版本存在差异（例如早期 Windows 版本不支持 `BGSAVE` 的 fork 方式），生产环境强烈建议使用 Linux。
- Windows 上更推荐把 Redis 作为开发/测试依赖使用，正式部署放到 Linux 服务器或容器中。

## 三、Linux 源码编译安装

### 3.1 上传并解压

1.上传redis包并解压：

```bash
tar -zxvf redis-5.0.3.tar.gz
```

### 3.2 编译安装

2.安装redis：

```bash
cd /home/redis/redis-5.0.3
make
```

编译说明：

- 需要先安装 C 编译工具链与 `make`，例如在 Debian/Ubuntu 上执行 `apt-get install -y build-essential tcl`，在 CentOS/RHEL 上执行 `yum install -y gcc make`（包名以发行版为准）；
- Redis 默认使用 jemalloc 作为内存分配器，如果编译环境缺少 jemalloc 且不想安装它，可以使用 `make MALLOC=libc` 强制使用 libc 分配器（内存碎片表现可能略有差异）；
- 编译完成后建议执行 `make test` 跑一遍测试套件（需要 tcl 环境），确认功能正常；
- `make install` 会把 `redis-server`、`redis-cli` 等可执行文件安装到 `/usr/local/bin`（可用 `make install PREFIX=/your/path` 指定目录），之后就不用在源码目录里运行了。

### 3.3 修改配置

3.修改redis配置：

配置文件位置为：/home/redis/redis-5.0.3/redis.conf

将daemonize属性改为yes（表明需要在后台运行）

若想让其他机器访问该机器redis服务请关闭 127.0.0.1 绑定：

关闭保护模式 protected-mode：

设置密码 requirepass ：

对应的配置项写法如下（`redis.conf` 中以 `#` 开头的行是注释）：

```text
# 后台运行（默认 no，前台运行会占用终端）
daemonize yes

# 监听地址。默认只监听 127.0.0.1；允许其他机器访问时需要改
# 例如监听所有网卡：
# bind 0.0.0.0
# 或同时监听本机与内网地址：
# bind 127.0.0.1 192.168.1.10

# 保护模式（默认 yes）
# 保护模式在未设置密码且只监听回环地址时生效，用于防止未授权访问
protected-mode no

# 访问密码（默认被注释，即无密码）
requirepass your-strong-password

# 日志文件（daemonize yes 时通常需要指定）
logfile /var/log/redis/redis.log

# 工作目录（RDB/AOF 文件的存放位置）
dir /home/redis/redis-5.0.3
```

**安全提醒**：

- 把 `bind` 改成 `0.0.0.0` 并关闭 `protected-mode` 意味着任何能连通该端口的机器都可以访问 Redis，**如果同时没有设置 `requirepass`，等于把数据完全暴露**，历史上大量"未授权访问"安全事件都是这样产生的。
- 正确做法是：只在**受控的内网**开放监听地址（例如只绑定内网 IP），同时设置强密码，并且用防火墙（`iptables`/`firewalld`/安全组）限制来源 IP；**永远不要把 Redis 端口直接暴露在公网上**。
- 修改 `bind` 时要确认写的是**本机真实存在的地址**，写错会导致服务无法启动或无法连接。

### 3.4 启动

4.启动redis：

```bash
cd /home/redis/redis-5.0.3/src
./redis-server /home/redis/redis-5.0.3/redis.conf
```

说明：`redis-server` 的参数是**配置文件路径**，必须显式传入，否则按默认配置启动（默认前台运行、不带密码、只监听回环），容易与预期不符。启动后可以用 `ps -ef | grep redis` 或 `ss -lntp | grep 6379` 确认进程与端口。

### 3.5 关闭

5.关闭redis:

```bash
cd /home/redis/redis-5.0.3/src
./redis-cli shutdown
```

说明：

- `SHUTDOWN` 会让 Redis 先完成一次落盘（执行 SAVE 或写出 AOF），再退出进程，属于**优雅关闭**；加上 `nosave` 参数可以跳过落盘（`redis-cli shutdown nosave`）。
- 如果设置了 `requirepass`，需要先认证：`redis-cli -a <密码> shutdown`（注意 `-a` 会把密码留在命令历史里，更安全的做法是用 `REDISCLI_AUTH` 环境变量或交互式输入）。
- 不要用 `kill -9` 强杀进程，否则可能丢失尚未落盘的数据或损坏 AOF/RDB 文件。

### 3.6 连接

6.连接redis：

```bash
# 本机默认端口连接
./redis-cli

# 指定主机与端口
./redis-cli -h 127.0.0.1 -p 6379

# 连接后认证
127.0.0.1:6379> AUTH your-strong-password
OK

# 验证
127.0.0.1:6379> PING
PONG

# 设置并读取一个键
127.0.0.1:6379> SET hello "world"
OK
127.0.0.1:6379> GET hello
"world"
```

如果服务端**未设置密码但关闭了保护模式并监听在非回环地址**，连接是免认证的；如果设置密码而未认证就执行写操作，会收到 `NOAUTH Authentication required.` 错误。

### 3.7 验证安装

安装并启动之后，建议做以下几项验证，确认"版本、配置、连通性、性能"都符合预期：

```bash
# 1) 查看服务端与客户端版本（确认编译产物可用）
redis-server --version
redis-cli --version

# 2) 确认进程与监听端口
ps -ef | grep redis-server
ss -lntp | grep 6379

# 3) 查看服务端运行信息
redis-cli INFO server
```

`INFO server` 的典型输出（字段随版本略有差异）：

```text
# Server
redis_version:5.0.3
redis_mode:standalone
os:Linux 5.10.0 x86_64
arch_bits:64
process_id:12345
tcp_port:6379
uptime_in_seconds:3600
config_file:/home/redis/redis-5.0.3/redis.conf
```

说明：

- `redis_version` 确认实际运行的版本，避免"编译了一个版本、启动的却是另一个版本"（常见于同时存在系统包安装与源码安装的情况）；
- `config_file` 确认**实际加载的是哪个配置文件**，这是排查"配置改了不生效"的第一步；
- `os` / `arch_bits` 确认平台与位数是否与预期一致。

再做一次简单的连通性与功能验证：

```bash
redis-cli PING
# 输出：PONG
redis-cli SET install:test "ok"
# 输出：OK
redis-cli GET install:test
# 输出："ok"
redis-cli DEL install:test
# 输出：1
```

如需粗略了解机器性能，可以用自带的基准测试工具（参数含义以 `--help` 输出为准）：

```bash
# 100 并发连接，共 100000 次请求，测试 SET/GET
redis-benchmark -c 100 -n 100000 -t set,get
```

基准测试结果只能作为相对参考：它测的是单实例在简单命令下的吞吐，真实业务性能取决于数据结构、value 大小、命令复杂度、流水线使用情况与网络状况。

## 四、进阶：开机自启与容器化

### 4.1 systemd 托管

在生产环境中，通常用 systemd 管理 Redis 进程以便开机自启、异常自动重启。一个通用的 unit 文件示例如下（路径与用户请按实际环境调整）：

```ini
[Unit]
Description=Redis In-Memory Data Store
After=network.target

[Service]
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
ExecStop=/usr/local/bin/redis-cli -a your-strong-password shutdown
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

放置到 `/etc/systemd/system/redis.service` 后执行 `systemctl daemon-reload`、`systemctl enable --now redis` 即可。注意 `ExecStop` 中的密码会出现在进程列表里，更安全的做法是使用无密码的本地管理连接（通过 Unix socket 或只允许本机访问的配置）来关闭服务。

### 4.2 Docker 方式

```bash
# 拉取并启动一个带持久化目录挂载的容器（镜像标签以实际可用版本为准）
docker run -d --name my-redis \
  -p 6379:6379 \
  -v /data/redis:/data \
  redis:latest redis-server --appendonly yes --requirepass your-strong-password
```

容器方式的好处是环境隔离、升级方便；需要注意的是**务必挂载数据卷**，否则容器删除后数据丢失。

### 4.3 升级与卸载

升级 Redis 时推荐"新目录编译 + 逐实例切换"的做法，而不是在原目录上直接覆盖：

1. 备份数据目录（`dir` 下的 RDB/AOF 文件）与配置文件；
2. 解压新版本源码到新目录，独立编译并执行 `make test`；
3. 在测试实例上用旧数据文件验证能否正常加载——**跨大版本升级时尤其要做这一步**，因为 RDB/AOF 格式与部分命令语义可能发生变化；
4. 逐个实例停机、换用新二进制、启动、验证；
5. 确认无误后再清理旧目录。

卸载则相对简单：停掉进程与 systemd 服务，删除二进制文件、配置与数据目录即可。需要提醒的是，**数据目录必须显式确认后再删除**，否则数据无法找回。

### 4.4 单机多实例

一台机器上运行多个 Redis 实例时，每个实例必须拥有**互不冲突**的配置，否则会互相覆盖数据或抢端口：

```text
# 实例 1
port 6379
pidfile /var/run/redis_6379.pid
logfile /var/log/redis/redis_6379.log
dir /var/lib/redis/6379

# 实例 2
port 6380
pidfile /var/run/redis_6380.pid
logfile /var/log/redis/redis_6380.log
dir /var/lib/redis/6380
```

关键点：`port`、`pidfile`、`logfile`、`dir`（数据目录）以及开启 AOF 时的文件名都必须区分开。多实例常用于在单台开发机上模拟主从或哨兵环境；生产环境则更推荐"一机一实例"，以便资源隔离与故障定位。

## 五、常见问题与注意事项

1. **端口被占用**：启动时报 `Address already in use`，说明 6379 端口已被其他进程占用（可能是另一个 Redis 实例）。用 `ss -lntp | grep 6379` 找到占用者，或在配置中改 `port`。
2. **连接被拒绝 `Could not connect to Redis at 127.0.0.1:6379: Connection refused`**：服务端未启动、端口写错、或被防火墙拦截。
3. **`DENIED Redis is running in protected mode`**：服务端开启了保护模式且未设置密码。此时有两种正规做法——设置 `requirepass`（推荐），或调整 `bind`/`protected-mode`（需要确保网络隔离）。不建议为了"能连上"而直接关闭保护模式了事。
4. **`NOAUTH Authentication required.`**：设置了密码但未认证，执行 `AUTH <密码>` 即可。
5. **启动后立刻退出**：常见原因是配置文件路径写错、`dir` 目录不存在或无写权限、日志目录无权限、`bind` 地址不存在。
6. **数据目录权限**：Redis 需要对 `dir` 指定的目录有读写权限，否则无法写 RDB/AOF，会报 `Failed opening the temp RDB file` 之类的错误。
7. **不同版本配置项名称可能不同**：例如 `replicaof` 与 `slaveof`、`replica-read-only` 与 `slave-read-only`；升级版本时应对照对应版本的 `redis.conf` 逐项核对，**以具体版本为准**。
8. **升级前先备份**：升级 Redis 大版本前，建议先在测试环境验证，并备份 `dir` 目录下的 RDB/AOF 文件。
9. **不要用 root 直接跑**：建议创建独立的 `redis` 用户运行，遵循最小权限原则。
10. **确认加载的是哪个配置文件**：用 `INFO server` 的 `config_file` 字段核对。很多"配置改了不生效"的问题，都是因为启动时没有显式传入配置文件，或传入了另一个文件。
11. **忘记密码时只能重置**：`requirepass` 是明文保存在配置文件里的（可先用 `CONFIG GET requirepass` 在已认证连接上查看）；若密码丢失且未认证，只能停机修改配置文件后重启。
12. **公网暴露是最高危的误配**：Redis 一旦被未授权访问，攻击者不仅能读写数据，还可能借助写文件能力进一步入侵主机。部署时把"绑定地址 + 密码 + 防火墙"三者同时落实。

## 六、小结

- Windows 上安装最简单：下载解压包 → 运行 `redis-server.exe <配置文件>` → 另开窗口用 `redis-cli.exe` 连接 → `PING` 返回 `PONG` 即成功；适合学习与开发测试。
- Linux 上推荐源码编译：`tar` 解压 → `make`（必要时 `make MALLOC=libc`）→ 可选 `make test` / `make install` → 修改 `redis.conf` → 用 `redis-server <配置文件路径>` 启动 → 用 `redis-cli shutdown` 优雅关闭。
- 必改的配置项是 `daemonize yes`；需要远程访问时涉及 `bind` 与 `protected-mode`；**开放远程访问必须同时设置 `requirepass` 并做好网络隔离**，切勿把端口直接暴露公网。
- 生产环境还应考虑日志目录、数据目录权限、systemd 托管与数据卷挂载，并注意不同版本之间配置项名称的差异。
- 安装完成后用 `--version`、`INFO server`（特别是 `config_file` 字段）与 `PING`/读写命令做验证；升级走"新目录编译 + 数据文件验证 + 逐实例切换"的流程，多实例部署时注意端口、pid、日志与数据目录互不冲突。

## 相关笔记

- [redis-redis 命令](redis-redis%20%E5%91%BD%E4%BB%A4.md)
- [redis-redis 的 lua 脚本编程](redis-redis%20%E7%9A%84%20lua%20%E8%84%9A%E6%9C%AC%E7%BC%96%E7%A8%8B.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-%E4%BB%8B%E7%BB%8D.md)
- [redis-使用 redis 构建 web 应用](redis-%E4%BD%BF%E7%94%A8%20redis%20%E6%9E%84%E5%BB%BA%20web%20%E5%BA%94%E7%94%A8.md)
