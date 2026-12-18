---
title: redis集群部署
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis集群部署

> **一句话**：Sentinel 解决「master 挂了谁来做主」（高可用），Cluster 解决「一台机器装不下/扛不住」（水平扩展）——两者解决的是不同问题。

本文整理 Redis 高可用与水平扩展的两条主线：一是 **Redis Sentinel（哨兵）**，解决单主从架构下 master 宕机后的自动故障转移问题；二是 **Redis Cluster（集群）**，通过虚拟槽分区解决单机内存与并发上限问题。全文按「是什么 → 原理 → 详细用法 → 示例 → 注意事项 → 小结」的顺序展开，所有命令与配置均来自实际搭建过程，可直接照做。

> 说明：Redis 5.0 起把配置项 `slaveof` 更名为 `replicaof`、`slave` 相关命令更名为 `replica` 相关命令，但旧写法在多数版本中仍然兼容；本文保留原始笔记中的 `slaveof` 写法，并标注版本差异，具体以所用 Redis 版本为准。

## 一、Redis-Sentinel（哨兵）

### 1、介绍

Redis-Sentinel 是 Redis 官方推荐的高可用性解决方案。

当用 Redis 作 master-slave（主从）的高可用时，如果 master 本身宕机，Redis 本身或者客户端都没有实现主从切换的功能。

而 redis-sentinel 就是一个独立运行的进程，用于监控多个 master-slave 集群，自动发现 master 宕机，进行自动切换 slave > master。

Sentinel 主要功能如下：

1. 不时的监控 redis 是否良好运行，如果节点不可达就会对节点进行下线标识；
2. 如果被标识的是主节点，sentinel 就会和其他的 sentinel 节点“协商”，如果其他节点也认为主节点不可达，就会选举一个 sentinel 节点来完成自动故障转移；
3. 在 master-slave 进行切换后，`master_redis.conf`、`slave_redis.conf` 和 `sentinel.conf` 的内容都会发生改变，即 `master_redis.conf` 中会多一行 `slaveof` 的配置，`sentinel.conf` 的监控目标会随之调换。

需要强调的是：**Sentinel 本身不存储数据，也不代理读写请求**，它只是监控 + 决策 + 改写配置 + 通知客户端。客户端通过 Sentinel 询问「当前 master 是谁」（`SENTINEL get-master-addr-by-name`），再连到真正的 master。

### 2、工作原理

Sentinel 的探测与判定是一套「主观 → 客观 → 选举 → 切换」的状态机：

- 每个 Sentinel 以每秒钟一次的频率向它所知的 Master、Slave 以及其他 Sentinel 实例发送一个 `PING` 命令；
- 如果一个实例（instance）距离最后一次有效回复 `PING` 命令的时间超过 `down-after-milliseconds` 选项所指定的值，则这个实例会被 Sentinel 标记为**主观下线**；
- 如果一个 Master 被标记为主观下线，则正在监视这个 Master 的所有 Sentinel 要以每秒一次的频率确认 Master 的确进入了主观下线状态；
- 当有足够数量的 Sentinel（大于等于配置文件指定的值，即 `sentinel monitor` 的最后一个参数 quorum）在指定的时间范围内确认 Master 的确进入了主观下线状态，则 Master 会被标记为**客观下线**；
- 在一般情况下，每个 Sentinel 会以每 10 秒一次的频率向它已知的所有 Master、Slave 发送 `INFO` 命令；
- 当 Master 被 Sentinel 标记为客观下线时，Sentinel 向下线的 Master 的所有 Slave 发送 `INFO` 命令的频率会从 10 秒一次改为每秒一次（因为要尽快拿到候选节点的最新 offset、优先级等信息，用于选举新 master）；
- 若没有足够数量的 Sentinel 同意 Master 已经下线，Master 的客观下线状态就会被移除；
- 若 Master 重新向 Sentinel 的 `PING` 命令返回有效回复，Master 的主观下线状态就会被移除。

#### 主观下线和客观下线

**主观下线（Subjectively Down，简称 SDOWN）**：指的是当前 Sentinel 实例对某个 redis 服务器做出的下线判断。这是「一家之言」，可能只是网络抖动导致单个 Sentinel 自己没连上。

**客观下线（Objectively Down，简称 ODOWN）**：指的是多个 Sentinel 实例在对 Master Server 做出 SDOWN 判断，并且通过 `SENTINEL is-master-down-by-addr` 命令互相交流之后，得出的 Master Server 下线判断，然后开启 failover。

SDOWN 适用于 Master 和 Slave，只要一个 Sentinel 发现 Master 进入了 ODOWN，这个 Sentinel 就可能会被其他 Sentinel 推选出，并对下线的主服务器执行自动故障迁移操作。

ODOWN 只适用于 Master，对于 Slave 的 Redis 实例，Sentinel 在将它们判断为下线前不需要进行协商，所以 Slave 的 Sentinel 永远不会达到 ODOWN。

#### 故障转移时如何选新 master

当某个 Sentinel 被选为 leader 执行 failover 时，它会按如下顺序在所有 slave 中挑选一个成为新的 master（规则在官方文档中定义，此处概括，细节以具体版本为准）：

1. 剔除已下线、已断连、以及最近一次回复 `PING` 超过 `down-after-milliseconds` 的从节点；
2. 比较 `slave-priority`（`replica-priority`），数值小的优先，0 表示永不被选为 master；
3. 优先级相同则比较复制偏移量（replication offset），offset 越大说明数据越新，优先；
4. 仍相同则按 runid 字典序最小者胜出。

选定之后，leader Sentinel 会向该节点发送 `SLAVEOF NO ONE`（`REPLICAOF NO ONE`）使其升主，再向其余从节点发送 `SLAVEOF <new-master-ip> <port>` 让它们改挂新主，最后把旧主也改挂到新主之下（所以旧主重启后会以 slave 身份回来，而不是原 master）。

```mermaid
stateDiagram-v2
    [*] --> 正常监控: 每秒 PING + 每 10 秒 INFO
    正常监控 --> 主观下线SDOWN: 超过 down-after-milliseconds 无有效回复
    主观下线SDOWN --> 正常监控: Master 又回复了 PING（撤销 SDOWN）
    主观下线SDOWN --> 确认中: Sentinel 之间每秒互相询问<br/>is-master-down-by-addr
    确认中 --> 正常监控: 同意票数 < quorum（撤销）
    确认中 --> 客观下线ODOWN: 同意票数 >= quorum
    客观下线ODOWN --> 选leader: Sentinel 间 Raft 风格投票
    选leader --> 选新主: 剔除下线/断连从节点<br/>比 slave-priority → offset → runid
    选新主 --> 执行切换: 对新主发 SLAVEOF NO ONE<br/>其余从节点改挂新主
    执行切换 --> 更新配置: 改写 sentinel.conf<br/>发布新主地址
    更新配置 --> 正常监控: 旧主恢复后被降级为从节点
    客观下线ODOWN --> 正常监控: fail 过程中出现多数派拒绝
```

图解说明：

- 整条链路上有两个「投票」环节：**quorum 决定是否认定客观下线**，**多数派决定谁来执行切换**，两者不可混为一谈。
- SDOWN 只是单个哨兵的「一家之言」，网络抖动就会触发，所以它可以随时被撤销。
- 只有 master 会被判 ODOWN；slave 的下线不需要协商，哨兵只会把它从候选名单里剔除。
- 旧主恢复后不会回到 master 身份，而是被哨兵改挂为新主的从节点——这是防止双写（脑裂）的关键一环。

### 3、master 宕机处理

如果 master 宕机，我们应该先选一个 slave 出来，让他成为新的 master，其他 redis 都修改成这个新的 master 的 slave。

但是 redis 本身或者客户端都没有实现主从切换的功能，当然，人为地修改配置文件，实现上图的功能也是可以的，但是如果是在深夜，所有人都睡觉了呢，谁来修改配置信息？

这个时候就可以使用 redis 的 Sentinel 功能了，它就是实现了，当发现 master 宕机，自动帮我们去修改其他 redis 配置文件，选举出一个新 master。

换句话说：**Sentinel 解决的是「无人值守的故障转移」问题**，它把原本需要人工执行的 `SLAVEOF` 改配置、`CONFIG REWRITE`、改客户端连接串这一整套动作自动化了。

### 4、Sentinel 功能实现图

（原文此处为一张拓扑示意图：一主两从被三个 Sentinel 进程共同监视，master 宕机后其中一个 Sentinel 当选 leader 完成切换，其余节点改挂新主。）

```text
Sentinel 拓扑：一主两从 + 三个哨兵

   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
   │ Sentinel    │  │ Sentinel    │  │ Sentinel    │
   │ :26379      │  │ :26380      │  │ :26381      │
   └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
          │   每秒 PING    │   互相发现      │
          └───────────────┼────────────────┘
                          v
                 ┌──────────────────┐
   客户端 ──────>│  Master :6379    │  读写都找它
                 └────────┬─────────┘
                    ┌─────┴─────┐
                    v           v
              ┌──────────┐ ┌──────────┐
              │Slave:6380│ │Slave:6381│  只读 / 备份 / 候选主
              └──────────┘ └──────────┘

  故障转移后（假设 6380 当选）：

                 ┌──────────────────┐
   客户端 ──────>│ 新 Master :6380  │  ← SLAVEOF NO ONE
                 └────────┬─────────┘
                    ┌─────┴─────┐
                    v           v
              ┌──────────┐ ┌──────────┐
              │Slave:6381│ │Slave:6379│ ← 旧主恢复后被降级收编
              └──────────┘ └──────────┘

  注意：Sentinel 不存数据、不代理请求，客户端要先问它「master 是谁」
```

图解说明：

- 哨兵与数据节点是**分离部署**的：哨兵挂了不影响读写，只影响自动切换能力。
- 三个哨兵是为了满足多数派投票；部署 3 个、quorum 设 2 是最常见组合。
- 客户端拿到的是「当前 master 地址」，切换后无需改配置，这是 Sentinel 最大的价值。
- 旧主回来后变成从节点，所以它的数据会被新主覆盖——**旧主在故障期间接受过的写入会丢**。

### 5、redis 一些查看命令

```bash
redis-cli info                # 查看 redis 数据库信息
redis-cli info replication    # 查看 redis 的复制授权信息(主从复制)
redis-cli info sentinel       # 查看 redis 的哨兵信息
```

补充几个排查时常用的命令：

```bash
redis-cli -p 26379 SENTINEL masters                       # 列出该哨兵监控的所有主节点及其状态
redis-cli -p 26379 SENTINEL get-master-addr-by-name zbjmaster   # 客户端最常用：取当前 master 的 ip:port
redis-cli -p 26379 SENTINEL slaves zbjmaster               # 查看该主节点下的从节点
redis-cli -p 26379 SENTINEL sentinels zbjmaster            # 查看监控同一主节点的其他哨兵
redis-cli -p 26379 SENTINEL failover zbjmaster             # 手动触发一次故障转移（演练用）
```

### 6、Redis 主从配置

#### 1. 准备三个 redis 实例，一主两从

```conf
# redis-6379.conf配置
port 6379
daemonize yes
logfile "6379.log"
dbfilename "dump-6379.rdb"
dir "/var/redis/data/"
```

```conf
# redis-6380.conf配置
port 6380
daemonize yes
logfile "6380.log"
dbfilename "dump-6380.rdb"
dir "/var/redis/data/"
slaveof 127.0.0.1 6379
```

```conf
# redis-6381.conf配置
port 6381
daemonize yes
logfile "6381.log"
dbfilename "dump-6381.rdb"
dir "/var/redis/data/"
slaveof 127.0.0.1 6379
```

几点解释：

- 三个实例放在同一台机器上做实验，所以用不同 `port`、不同 `logfile`、不同 `dbfilename` 区分，否则会互相覆盖日志与 RDB 文件；
- `dir` 指向同一个数据目录是允许的，因为文件名已经带端口；
- `slaveof 127.0.0.1 6379` 写在配置文件里表示「启动即从属于 6379」；也可以启动后用命令 `redis-cli -p 6380 slaveof 127.0.0.1 6379` 动态设置，两种方式效果相同；
- 默认情况下从节点是**只读**的（`slave-read-only yes`），写入会返回 `READONLY You can't write against a read only replica`。

#### 2. 准备好了三个数据库实例，启动三个数据库实例

```bash
# 启动前记得先去创建redis数据存放的文件夹
mkdir -p /var/redis/data/

# 启动实例
redis-server  redis-6379.conf
redis-server  redis-6380.conf
redis-server  redis-6381.conf

# 查看redis服务是否已经启动
ps -ef | grep redis
```

#### 3. 确定主从关系

```bash
redis-cli  -p 6379 info replication
```

```text
# Replication
role:master
connected_slaves:2
slave0:ip=127.0.0.1,port=6380,state=online,offset=336,lag=0
slave1:ip=127.0.0.1,port=6381,state=online,offset=336,lag=1
```

```bash
redis-cli  -p 6380 info replication
```

```text
# Replication
role:slave
master_host:127.0.0.1
master_port:6379
```

字段含义：

- `role`：该节点当前角色，`master` 或 `slave`；
- `connected_slaves`：当前连上的从节点个数；
- `state=online`：从节点状态正常（此外还有 `connect`、`sync` 等中间状态）；
- `offset`：主从复制偏移量，主从各自的 offset 越接近说明延迟越小；
- `lag`：从节点最后一次与主节点通信距今的秒数，0~1 属正常。

### 7、Redis Sentinel 安装配置

#### 1. Sentinel 配置解析

```conf
port 26379  // Sentinel的端口
dir /var/redis/data/  // Sentinel日志文件存放位置
logfile "26379.log"  // Sentinel日志文件名字

// 当前Sentinel节点监控 127.0.0.1:6379 这个主节点
// 2代表判断主节点失败至少需要2个Sentinel节点节点同意
// mymaster是主节点的别名
sentinel monitor mymaster 127.0.0.1 6379 2

// 每个Sentinel节点都要定期PING命令来判断Redis数据节点和其余Sentinel节点是否可达
// 如果超过30000毫秒30s且没有回复，则判定不可达
sentinel down-after-milliseconds mymaster 30000

// 当Sentinel节点集合对主节点故障判定达成一致时，Sentinel领导者节点会做故障转移操作，选出新的主节点，
// 原来的从节点会向新的主节点发起复制操作，限制每次向新的主节点发起复制操作的从节点个数为1
sentinel parallel-syncs mymaster 1

//故障转移超时时间为180000毫秒
sentinel failover-timeout mymaster 180000

// 后台执行
daemonize yes
```

逐条说明：

- `port 26379`：Sentinel 默认端口是 26379（Redis 数据节点默认 6379），多实例时依次用 26379/26380/26381；
- `sentinel monitor <name> <ip> <port> <quorum>`：`name` 是主节点别名，客户端用它查询主节点地址；`quorum` 是判定客观下线所需的最少同意票数。注意 quorum 只影响「判定 ODOWN」，真正执行 failover 还需要 Sentinel 之间再投一次票选出 leader，所以实际要求是 **Sentinel 节点数 ≥ quorum，且最好为奇数个（3 个最常见）**；
- `down-after-milliseconds`：主观下线阈值，单位毫秒。设得太小容易因网络抖动误判，设得太大故障恢复变慢，30 秒是常见折中；
- `parallel-syncs`：故障转移后，同时有几个从节点向新主发起全量同步。设为 1 表示串行同步，避免多个从节点同时做 BGSAVE 把新主磁盘与网络打满；
- `failover-timeout`：一次故障转移的超时上限，超时后本次 failover 视为失败并可重新尝试；
- Sentinel 配置文件会被 Sentinel **自动改写**（追加 `sentinel known-slave`、`sentinel known-sentinel`、`sentinel config-epoch` 等行），因此不要把配置文件设成只读，也不要手工维护这些自动生成行。

#### 2. 准备三个哨兵，开始监控主从架构

```conf
# 哨兵配置文件redis-26379.conf
port 26379
dir /var/redis/data/
logfile "26379.log"
sentinel monitor zbjmaster  127.0.0.1 6379 2
sentinel down-after-milliseconds zbjmaster 30000
sentinel parallel-syncs zbjmaster 1
sentinel failover-timeout zbjmaster 180000
daemonize yes
```

```conf
# 哨兵配置文件redis-26380.conf
port 26380
dir /var/redis/data/
logfile "26380.log"
sentinel monitor zbjmaster  127.0.0.1 6379 2
sentinel down-after-milliseconds zbjmaster 30000
sentinel parallel-syncs zbjmaster 1
sentinel failover-timeout zbjmaster 180000
daemonize yes
```

```conf
# 哨兵配置文件redis-26381.conf
port 26381
dir /var/redis/data/
logfile "26381.log"
sentinel monitor zbjmaster  127.0.0.1 6379 2
sentinel down-after-milliseconds zbjmaster 30000
sentinel parallel-syncs zbjmaster 1
sentinel failover-timeout zbjmaster 180000
daemonize yes
```

三个哨兵用**同一个主节点别名 `zbjmaster`** 指向同一套主从，这样才能互相发现并凑够 quorum。三个配置文件除了端口和日志名之外完全一致。

#### 3. 启动三个哨兵实例

```bash
redis-sentinel redis-26379.conf
redis-sentinel redis-26380.conf
redis-sentinel redis-26381.conf
```

> 注意！！如果发现实验不成功，需删掉所有的哨兵配置文件，从新来过
>
> 注意！！如果发现实验不成功，需删掉所有的哨兵配置文件，从新来过
>
> 注意！！如果发现实验不成功，需删掉所有的哨兵配置文件，从新来过

这条经验非常关键：Sentinel 的配置文件里记录了它已经发现的从节点、其他哨兵、以及 `config-epoch`（配置纪元）。这些状态是「活的」，重启时 Sentinel 会**读取并沿用**上一次的状态文件。如果你改了 `sentinel monitor` 的目标端口、或者主从已经换过主，旧状态文件会与新配置冲突，出现「怎么改都不生效」「监控的还是老节点」这类诡异现象。实验重来时正确做法是：停掉所有 sentinel 进程 → 删除 sentinel 配置文件（含自动生成的 `nodes-*.conf` 之类的持久化文件）→ 从干净的最小配置重新启动。

```bash
# 检查哨兵状态是否正常
# 只有发现如下信息，即为正常
redis-cli -p 26379 info sentinel
```

```text
# Sentinel
sentinel_masters:1
sentinel_tilt:0
sentinel_running_scripts:0
sentinel_scripts_queue_length:0
sentinel_simulate_failure_flags:0
# 最重要的一句
master0:name=zbjmaster,status=ok,address=127.0.0.1:6380,slaves=2,sentinels=3
```

字段含义：

- `sentinel_masters:1`：该哨兵正在监控 1 个主节点；
- `sentinel_tilt:0`：`tilt` 表示哨兵进入了「倾斜保护模式」（通常因为进程被阻塞太久、或时钟跳变），此时会暂停故障转移判定。**必须为 0 才算健康**；
- `sentinel_running_scripts` / `sentinel_scripts_queue_length`：通知脚本（`notification-script`、`client-reconfig-script`）的运行与排队数量，正常应接近 0；
- `master0` 一行最关键：`name=zbjmaster` 与配置别名一致，`status=ok` 表示主节点在线，`address` 是它认定的当前主节点地址，`slaves=2` 表示发现 2 个从节点，`sentinels=3` 表示发现 3 个哨兵（含自己）。**`sentinels=3` 且 `slaves=2` 才说明哨兵集群成员发现完整。**

#### 4. 测试哨兵的自动主从切换

**1）干掉 6379 的 redis 数据库**

```bash
kill -9 6379的PID
```

**2）查看 6380 和 6381 的身份信息，是否自动的进行主从切换**

我们设置的是 30s 后 master 没有响应，哨兵自动进行主从切换，因此 30s 后查看主从信息。

```bash
redis-cli -p 6380 info replication
redis-cli -p 6381 info replication
```

预期结果：其中一个从节点（如 6380）的 `role` 变成 `master`，另一个（6381）的 `master_host` 变成 `127.0.0.1`、`master_port` 变成 `6380`。同时 `redis-cli -p 26379 info sentinel` 中的 `address=127.0.0.1:6380` 也会随之变化。

**3）手动启动 6379 挂掉的数据库，查看是否会被哨兵，添加进新的主从集群**

```bash
redis-server redis-6379.conf
redis-cli -p 6379 info replication
```

预期结果：6379 起来后 `role:slave`，且 `master_port` 指向新的主节点（6380），而不是恢复成 master。也就是说旧主是被「降级后收编」的。这是哨兵高可用的重要一环——避免旧主恢复后与新主形成双写冲突（脑裂）。

## 二、redis 分区和集群

### 1、什么是分区和集群

#### 1. 分区

分区是分割数据到多个 Redis 实例的处理过程，因此每个实例只保存 key 的一个子集。

分区可以让 Redis 管理更大的内存，Redis 将可以使用所有机器的内存。如果没有分区，你最多只能使用一台机器的内存。

分区使 Redis 的计算能力通过简单地增加计算机得到成倍提升，Redis 的网络带宽也会随着计算机和网卡的增加而成倍增长。

#### 2. 集群

redis 集群就是分区的一种的实现。

严格来说，「分区」是思想，「集群」是落地：Redis Cluster 实现了分区内置于服务端，客户端无需自行算分片；而早期方案是客户端分片（客户端自己按 key 算节点）或代理分片（如 Twemproxy、Codis 等）。

### 2、为什么要用分区

#### 1. 并发问题

官方声称 redis 每秒可以执行 10 万条命令。

但是假如业务需要每秒 100 万的命令执行呢（例如新浪微博某某明星出轨、官宣之类的）？

单机 Redis 是**单线程处理命令**的（6.0 之后引入多线程做网络读写与协议解析，命令执行本身仍主要是单线程），所以单实例吞吐有上限，超过后只能排队、延迟升高。

#### 2. 数据量

当数据量太大的时候，一台服务器内存正常是 16~256G，假如你的业务需要 500G 内存，怎么办？

而且 Redis 的数据都在内存里，单机内存装不下就没法用（除非走 Redis on Flash 之类的特殊方案，成本与复杂度都更高）。

#### 3. 解决方案

**方案一**：配置一台超级牛逼的服务器，拥有超大内存和超强的 cpu。

但是这么做的成本是非常高的，而且，万一这台机器宕掉了，那你的服务还不是全挂了。

**方案二**：考虑分布式，加机器，把数据分到不同的位置，分摊集中式的压力，一堆机器做一件事。

方案二就是分区的思路：横向扩展（scale out）代替纵向扩展（scale up），同时多节点互为冗余，避免单点。

### 3、分区的数据分布理论

redis 是一个非关系型数据库，它的存储是 key-value 形式的。

redis 实例集群主要思想是将 redis 数据的 key 进行散列，通过 hash 函数特定的 key 会映射到指定的 redis 节点上。

分布式数据库首要解决把整个数据集按照分区规则映射到多个节点的问题，即把数据集划分到多个节点上，每个节点负责整个数据的一个子集。

常见的分区规则有**哈希分区**和**顺序分区**。

### 4、顺序分区

假设我有三个节点，100 个 redis 的数据，按照平均值（几乎是平均的），顺序分区的规则就是：

- 把 1-33 个数据 放在 node1
- 把 34-66 个数据 放在 node2
- 把 67-100 个数据 放在 node3

顺序分区（也称范围分区）的优点是**可以按范围高效查询**（例如要取 1~33 的数据只需访问 node1），并且单节点数据连续、易于局部性优化；缺点是**容易产生数据倾斜**——热点区间会压垮某一个节点，需要合理的分裂与均衡策略，运维复杂度高。典型的使用者是 HBase、MongoDB 的 range sharding。

### 5、哈希分区

#### 1. 哈希分区的规则

1. 节点取余分区
2. 一致性哈希分区
3. 虚拟槽分区（redis-cluster 采用的方式）

#### 2. 节点取余

例如按照节点取余的方式，分三个节点。

1~100 的数据对 3 取余，可以分为三类：余数为 0、余数为 1、余数为 2。

- 把余数为 0 的数据存到同一个节点
- 把余数为 1 的数据存到同一个节点
- 把余数为 2 的数据存到同一个节点

那么同样的分 4 个节点就是 `hash(key)%4`，余数相同的存到同一个节点。

节点取余的优点是简单，客户端分片直接是哈希 + 取余。

但缺点也很致命：**扩容/缩容时几乎所有 key 的归属都会变**（`hash(key)%3` 变成 `hash(key)%4`，余数基本全变），这意味着几乎全量数据需要搬迁，在线业务根本不可接受。所以它只适合节点数固定的场景。

#### 3. 一致性哈希

客户端进行分片，哈希 + 顺时针取余。

一致性哈希把节点和 key 都映射到一个 2^32 的哈希环上，key 从环上位置出发顺时针找到的第一个节点就是它的归属节点。好处是**增删一个节点只影响环上相邻区间的 key**，数据迁移量远小于节点取余。

它的痛点是：**节点数少时数据分布不均**（环上位置是随机的），以及某个节点下线后其负载会全部倾倒给顺时针方向的下一个节点。为此工程上会引入「虚拟节点」（每个物理节点在环上放若干个虚拟点）来打散负载。Memcached 客户端、Twemproxy 等常用此思路。

```text
三种哈希分区的对比

① 节点取余 hash(key) % 3
   node1 ← 余0    node2 ← 余1    node3 ← 余2
   扩容到 4 节点：hash(key) % 4  →  几乎所有 key 的归属都变
   ┌──────────────────────────────────────────────┐
   │ 迁移量 ≈ 全量   ✗ 在线业务不可接受            │
   └──────────────────────────────────────────────┘

② 一致性哈希（哈希环 + 顺时针）
              0
        ┌─────┴─────┐
      N1           N3
        │    key↘   │
        │           ↓
        └──── N2 ───┘
   增删节点只影响环上相邻区间的 key（迁移量小）
   痛点：节点少时分布不均；节点下线后负载全压给顺时针下一个
   补救：虚拟节点（每个物理节点在环上放若干点）

③ 虚拟槽分区（Redis Cluster 采用）
   key ──CRC16──> 0..16383 的 slot ──映射表──> node
   ┌────────────────────────────────────────────┐
   │ key → slot   固定算法，永不改变             │
   │ slot → node  可变映射，运维随时调整         │
   └────────────────────────────────────────────┘
   扩缩容只需搬迁部分 slot 的 key，迁移粒度可控
```

图解说明：

- 三者的核心差异在**扩缩容时的数据迁移量**：节点取余近乎全量，一致性哈希只影响相邻区间，虚拟槽按 slot 精确搬运。
- 一致性哈希的「环」是客户端维护的，Redis Cluster 的「槽表」是服务端维护的——这就是「客户端分片」与「服务端分片」的区别。
- 虚拟槽把 16384 个 slot 当作搬运单位，槽数远多于节点数，所以负载可以切得很细、迁移很平滑。
- 虚拟槽仍需要 key 层面重算归属吗？不需要——`key → slot` 是固定的，只是 `slot → node` 的归属变了。

#### 4. 虚拟槽分区

本文研究哈希分区之虚拟槽分区，因此下面单独来聊一聊。

## 三、哈希分区之虚拟槽分区

### 1、介绍

Redis Cluster 采用的就是虚拟槽分区。

虚拟槽分区巧妙地使用了哈希空间，使用分散度良好的哈希函数把所有的数据映射到一个固定范围内的整数集合，这些整数就定义为**槽（slot）**。

Redis Cluster 槽的范围是 0 ～ 16383，即一共 16384 个槽。

槽是集群内数据管理和迁移的基本单位。采用大范围的槽的主要目的是为了方便数据的拆分和集群的扩展，每个节点（redis 实例）负责一定数量的槽。

它的关键设计是把「**数据与节点的绑定**」拆成两层：`key → slot` 是固定算法（不会变），`slot → node` 是可变的映射（运维可以调整）。因此扩缩容时**只需要搬迁部分 slot 的数据**，而不需要重新计算所有 key 的归属——这就是虚拟槽相比节点取余的最大优势。

16384 这个数字是权衡后的结果：槽位用 bitmap 表示，16384 bit = 2KB，节点间心跳包携带它开销很小；同时槽数足够多，可以把负载切得比较细。

### 2、虚拟槽图解

（原文此处为一张示意图：key 经 CRC16(key) % 16384 得到 slot，slot 再映射到具体的 master 节点，每个 master 挂一个 slave 做冗余。）

```text
虚拟槽路由：key → slot → node 两层映射

   SET user:1001 "tom"
         │
         │ CRC16(key) % 16384        ← 固定算法，不随节点变化
         v
   slot = 1606
         │
         │ 查 slot→node 映射表        ← 可变，运维可迁移
         v
   ┌────────────────────────────┐
   │ 0-5460    → master 7000    │
   │ 5461-10922→ master 7001    │
   │ 10923-16383→ master 7002   │
   └────────────────────────────┘
         │
         v
   master 7002 写入 → 异步复制给 slave 7005

   16384 个槽的分布（3 主 3 从，典型分配）
   0 ................................ 16383
   ├──── 7000 负责 ────┼──── 7001 负责 ────┼──── 7002 负责 ────┤
   └─ 约 5461 个槽 ────┴─ 约 5461 个槽 ────┴─ 约 5462 个槽 ────┘
        │ 冗余                │ 冗余               │ 冗余
      slave 7003          slave 7004          slave 7005

   hash tag：{user100}:name 与 {user100}:age
             只对花括号内的 user100 做 CRC16 → 落在同一 slot
             → 多 key 操作（事务 / SUNION）才能执行
```

图解说明：

- 槽是**数据管理与迁移的基本单位**：扩容时搬的是若干个 slot，而不是逐个 key 重新计算归属。
- 16384 个槽用 bitmap 表示只需 2KB，节点间心跳携带槽位图的开销很小，这是槽数取 16384 的工程原因。
- 只有 key 参与槽计算，value 不参与；因此「同一个 value 存在不同 key 下」可能落到不同节点。
- hash tag 是为多 key 操作兜底的：把需要一起操作的 key 用 `{...}` 绑到同一槽，代价是这些 key 只能落在同一节点（可能造成热点）。

补充说明几个常被问到的点：

- **只有 key 参与槽计算，value 不参与**；
- 使用 **CRC16** 算法计算 key 的哈希值，再对 16384 取余得到 slot；
- **hash tag**：如果 key 中包含 `{...}`，则只对花括号内的部分做哈希，例如 `{user100}:name` 和 `{user100}:age` 会落到同一个 slot。这一特性用于实现「同一个用户的多条 key 必须落在同一节点」，从而支持跨 key 的事务、`SUNION` 等多 key 操作；
- 集群中**多 key 操作要求所有 key 在同一 slot**，否则报错 `CROSSSLOT Keys in request don't hash to the same slot`。

### 3、搭建 redis cluster

redis 支持多实例的功能，我们在单机演示集群搭建，需要 6 个实例，三个是主节点，三个是从节点，数量为 6 个节点才能保证高可用的集群。

为什么是 6 个？因为 Redis Cluster 的故障转移依赖**从节点**：master 挂了要由它的 slave 顶替。3 主 3 从是保证「每个主都有备份」的最小规模。如果只有 3 个主没有从节点，任意主挂掉，其负责的 slot 就没人接管，集群会进入 `cluster_state:fail` 状态并拒绝写入。

```text
3 主 3 从集群拓扑（单机构建时用 7000~7005 六个端口）

   客户端（必须使用支持 cluster 的客户端，带 -c）
        │
        │ 任意节点都能连；收到 MOVED 后自动重定向到正确节点
        v
   ┌───────────────┬───────────────┬───────────────┐
   │ master 7000   │ master 7001   │ master 7002   │
   │ slot 0-5460   │ slot 5461-10922│slot 10923-16383│
   └───────┬───────┴───────┬───────┴───────┬───────┘
           │ 异步复制      │ 异步复制      │ 异步复制
           v               v               v
   ┌───────────────┬───────────────┬───────────────┐
   │ slave 7003    │ slave 7004    │ slave 7005    │
   │ 备份 7000      │ 备份 7001      │ 备份 7002      │
   └───────────────┴───────────────┴───────────────┘

   节点间：Gossip 协议互相通信（ping/pong 携带槽位图与节点状态）

   集群可用性的底线：16384 个槽必须全部被分配且可用
   任一 master 挂了且无 slave 接管 → cluster_state:fail → 拒绝写入
```

图解说明：

- 每个 master 负责一段连续的槽（实际分配可能不连续），slave 只做备份与候选主，不负责槽。
- 节点之间通过 Gossip 协议交换状态，所以客户端连任意节点都能得到正确的路由信息（可能多一次 MOVED）。
- 集群「可用」的定义是硬的：16384 个槽必须全覆盖且没有 `fail` 槽，否则整体拒绝写入。
- 3 主 3 从是**最小可用规模**；生产上通常每个主配多个从，并跨机架/可用区部署，避免一台机器挂掉同时失去主从。

#### 1. 准备 6 个节点，用于存储数据，分配槽位

每个节点的配置如下，仅仅是端口的区别：

```conf
# redis-7000.conf配置
port 7000
daemonize yes
dir "/opt/redis/data"
logfile "7000.log"
dbfilename "dump-7000.rdb"
cluster-enabled yes
cluster-config-file nodes-7000.conf
```

其余 5 个配置跟上面一模一样，仅仅是端口的区别：

```conf
# redis-7001.conf配置
# redis-7002.conf配置
# redis-7003.conf配置
# redis-7004.conf配置
# redis-7005.conf配置
```

注意：要创建存放日志的文件夹 `mkdir -p /opt/redis/data`

两个集群专属配置项说明：

- `cluster-enabled yes`：开启集群模式。不开的话节点就是普通单机 Redis，不参与集群；
- `cluster-config-file nodes-7000.conf`：**集群的持久化配置文件**，由节点自动维护（记录集群节点列表、slot 分配、epoch 等）。**不需要手动创建，也不要手动编辑**，节点启动时若不存在会自动生成。注意它和 `dir` 目录相关，且**不是** `redis.conf`；
- 生产环境通常还会加上 `protected-mode no`（或正确配置 `requirepass`/`masterauth`）、`appendonly yes`（开启 AOF）、`cluster-node-timeout`（节点失联判定时间，默认 15000ms）等，具体取值以版本文档为准。

#### 2. 启动 6 个数据库实例

```bash
redis-server redis-7000.conf
redis-server redis-7001.conf
redis-server redis-7002.conf
redis-server redis-7003.conf
redis-server redis-7004.conf
redis-server redis-7005.conf
```

此时 6 个节点各自独立、尚未组成集群（`redis-cli -p 7000 cluster info` 会看到 `cluster_state:fail`，因为 slot 还没分配）。

#### 3. 开始分配 redis 集群状态，以及槽位分配

Redis Cluster 本身提供了自动将数据分散到 Redis Cluster 不同节点的能力，但是槽位的分配就比较麻烦了，当然了，如果你是大神，你完全可以自定义槽位的分配。

一些大神已经写好了槽位分配的工具或脚本了，例如豆瓣公司开源的 codis 工具，还有 ruby 语言的作者，写的 redsi.rb，因此我们可以使用一些工具帮我们进行 redis cluster 的搭建。

（注：Redis 5.0 起官方已经用 C 语言把集群管理功能内置进 `redis-cli`，不再需要 ruby 环境，下文会补充该方式。）

#### 4. 通过 ruby 脚本，一键创建 redis-cluster，进行槽位分配

#### 5. 准备 ruby 的编程环境

```bash
# 1,下载ruby的源码包
wget https://cache.ruby-lang.org/pub/ruby/2.3/ruby-2.3.1.tar.gz

# 2,解压缩ruby源码
tar -zxvf ruby-2.3.1.tar.gz

# 3,开始编译安装ruby（进入ruby源码包）
./configure --prefix=/opt/ruby/

# 4,开始编译且编译安装
make && make install
```

```bash
# 5,配置ruby的环境变量
vim /etc/profile
```

写入如下配置：

```bash
PATH=你原本的PATH:/opt/ruby/bin
```

```bash
source /etc/profile
```

> 说明：编译 ruby 之前通常需要先装好 gcc、make、openssl-devel、zlib-devel 等依赖（`yum install -y gcc make openssl-devel zlib-devel` 之类，包名以发行版为准），否则 `gem install` 时会因缺少 openssl/zlib 扩展而失败。Redis 3.x/4.x 时代的 `redis-trib.rb` 依赖 ruby，新版系统上也可以直接用系统自带的 ruby 包管理器安装。

#### 6. 安装 ruby 操作 redis 的模块

```bash
# 1,下载ruby操作redis的模块
wget http://rubygems.org/downloads/redis-3.3.0.gem

# 2,安装
gem install -l redis-3.3.0.gem

# 3,搜索创建redis集群的命令
find /opt  -name  redis-trib.rb
```

```text
/opt/redis-4.0.10/src/redis-trib.rb
```

#### 7. 一键创建 redis 集群

```bash
/opt/redis-4.0.10/src/redis-trib.rb create --replicas 1 127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002 127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005
```

参数解释：

- `--replicas` 进行身份授权；后面的 `1` 代表，每个主节点，只有一个从节点；
- 默认将 7000、7001、7002 设置为主库；
- 将 7003、7004、7005 设置为从库。

脚本执行后会打印 slot 分配计划（`M: <id>` 表示主节点、`S: <id>` 表示从节点、`slots:0-5460` 等），并提示 `Can I set the above configuration? (type 'yes' to accept)`，输入 `yes` 才开始真正创建。

**Redis 5.0+ 的替代方式（无需 ruby）**：

```bash
# 创建集群（等价于上面的 redis-trib.rb create）
redis-cli --cluster create 127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002 127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005 --cluster-replicas 1

# 检查集群
redis-cli --cluster check 127.0.0.1:7000

# 查看集群信息
redis-cli --cluster info 127.0.0.1:7000
```

#### 8. 检查集群状态

```bash
redis-cli -p 7000 cluster info
```

典型输出字段含义：

```text
cluster_enabled:1
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
cluster_known_nodes:6
cluster_size:3
```

- `cluster_state:ok`：只有当 **16384 个 slot 全部被分配且全部可用** 时才为 `ok`，否则为 `fail`（此时集群拒绝写入）；
- `cluster_slots_assigned:16384`：已分配的槽数，必须是 16384；
- `cluster_slots_pfail` / `cluster_slots_fail`：疑似下线 / 确认下线的槽数，正常应为 0；
- `cluster_known_nodes:6`：集群成员数；`cluster_size:3`：主节点数。

#### 9. 测试集群节点，看是否能正常写入数据

```bash
redis-cli -c -p 7000
```

- `-p` 指定数据库端口
- `-c` 指定开启集群模式

```
set age 18  # 设置一个key会自动分配槽位，重定向到槽位所在的节点即代表成功
```

在任意一个节点都可以 `get age`，会自动重定向到 age 所在的节点。

这里的「重定向」有两种返回形式：

- **`MOVED <slot> <ip>:<port>`**：该 slot 根本不在你连的节点上，客户端需要**重连**到目标节点。`-c` 参数的作用就是让 redis-cli 收到 MOVED 后自动重连并重发命令；
- **`ASK <slot> <ip>:<port>`**：slot 正在迁移中，本次请求需要**临时**去目标节点取，客户端发 `ASKING` 后再重试（ASK 是单次请求级别的，MOVED 是永久性的）。

不带 `-c` 时会看到明确的报错，例如 `MOVED 1606 127.0.0.1:7002`，这恰恰说明集群工作正常。

```mermaid
sequenceDiagram
    participant C as 客户端（支持 cluster）
    participant A as 节点 7000
    participant B as 节点 7002
    Note over C,B: 情况一：MOVED（槽永久不在 7000）
    C->>A: SET age 18
    A-->>C: MOVED 1606 127.0.0.1:7002
    Note over C: 更新本地槽表缓存
    C->>B: SET age 18
    B-->>C: OK
    Note over C,B: 情况二：ASK（槽正在从 7000 迁往 7002）
    C->>A: GET age
    A-->>C: ASK 1606 127.0.0.1:7002
    Note over C: 只对这一次请求临时跳转，不更新槽表
    C->>B: ASKING
    C->>B: GET age
    B-->>C: "18"
```

图解说明：

- `MOVED` 是**永久性**的：客户端应更新本地槽表缓存，之后同类 key 直接发给正确节点，不再多绕一跳。
- `ASK` 是**一次性**的：只针对当前请求，且必须先发 `ASKING`，因为目标节点默认还不认这个槽。
- 大量 `MOVED` 说明客户端没开集群模式或缓存失效，属于「能跑但慢」的典型症状。
- 迁移期间出现 `ASK` 是正常现象，迁移完成后就会变成 `MOVED`。

#### 10. redis-cluster 会默认将不同的 key，进行 CRC16 算法，进行分配到不同槽位

可以手动验证某个 key 属于哪个槽：

```bash
redis-cli -c -p 7000 cluster keyslot age      # 返回槽号，如 1606
redis-cli -c -p 7000 cluster countkeysinslot 1606
redis-cli -c -p 7000 cluster getkeysinslot 1606 10
```

#### 11. 数据正常重定向，即 redis 集群 ok

## 四、常见问题与注意事项

**1）Sentinel 与 Cluster 该选哪个？**

- Sentinel：数据量不大（单主内存够用）、只需要高可用，客户端愿意配合（从 Sentinel 拿主节点地址）。优点是简单、无 slot 概念、单机多 key 操作不受限；
- Cluster：需要水平扩展（数据量或并发超过单机上限）。代价是引入 slot 限制，多 key 操作需 hash tag 保证同槽，运维更复杂。

**2）Sentinel 的 quorum 与 Sentinel 节点数**

quorum 只是「判定 ODOWN」所需票数。真正执行 failover 还要在 Sentinel 之间选 leader（需要多数派同意），所以 2 个哨兵既不可靠也不满足多数派，通常**部署 3 个哨兵、quorum 设为 2**。哨兵应分散在不同机器/机架，避免一台机器挂掉同时失去多个哨兵。

**3）脑裂问题（split-brain）**

网络分区时，可能出现「旧 master 还在接受写入、Sentinel 已经选出新 master」的情况，导致两端都有写入、数据丢失。缓解手段是给 master 设置：

```conf
min-slaves-to-write 1      # 至少要有 1 个从节点在线才允许写
min-slaves-max-lag 10      # 且从节点延迟不超过 10 秒
```

（旧版本对应 `min-replicas-to-write` / `min-replicas-max-lag`。）注意这只是**降低**概率，不能完全消除。

**4）Sentinel 实验失败的最常见原因**

- 哨兵配置文件没删干净（残留自动生成的 known-slave/known-sentinel/epoch 行）；
- 多个哨兵的 `name` 不一致，互相无法发现；
- `sentinel monitor` 指向的端口写错；
- 防火墙/绑定地址导致哨兵之间、哨兵与数据节点之间不通；
- `sentinel_tilt:1`（进程曾被长时间阻塞）。

**5）Cluster 常见报错**

- `CLUSTERDOWN Hash slot not served`：16384 个槽未全部分配，集群处于 fail 状态；
- `CROSSSLOT Keys in request don't hash to the same slot`：多 key 操作跨槽，需用 `{tag}` 把相关 key 绑到同一槽；
- `MOVED` 大量出现但数据正常：客户端没开集群模式，需使用支持 cluster 的客户端（如 JedisCluster、Lettuce、redis-py 的 `RedisCluster`）；
- `cluster_state:fail` 但节点都在：往往是某个主节点挂了而它的从节点不可用，导致其 slot 无人接管。

**6）安全性**

生产环境务必设置 `requirepass` 与 `masterauth`（否则主从/集群内部复制会被拒），并关闭 `protected-mode` 的默认裸奔状态（要么设置密码，要么 `bind` 到内网地址）。不要把 6379/26379/7000-7005 端口暴露到公网。

**7）数据持久化**

只开 RDB 存在丢数据风险（主从切换可能丢掉最后一次快照之后的数据）。生产通常同时开启 AOF 与 RDB（`appendonly yes`、`appendfsync everysec`），并注意主从全量同步时对磁盘与网络的冲击。

**8）版本差异**

- `slaveof` → `replicaof`，`slave-*` → `replica-*`（5.0 起，语义不变）；
- `redis-trib.rb` 废弃 → `redis-cli --cluster`（5.0 起）;
- Redis 6.0 引入多线程 I/O 与 ACL，7.x 引入更多集群能力（如分片级多线程、function 等）。具体配置项名称与默认值**以所用版本文档为准**。

## 五、小结

1. **高可用靠 Sentinel**：Sentinel 以独立进程监控主从，通过 PING 探测、SDOWN → ODOWN 判定、Sentinel 间投票选 leader、自动改写配置完成无人值守的主从切换。它不存数据、不代理请求，客户端需要向它查询主节点地址。
2. **水平扩展靠 Cluster**：分区把数据集切分到多个节点；哈希分区中 Redis Cluster 选择了**虚拟槽分区**——用 CRC16(key) % 16384 把 key 映射到 0~16383 的槽，再把槽分配给各主节点。key→slot 固定、slot→node 可变，从而让扩缩容只需迁移部分槽。
3. **典型搭建路径**：
   - 一主两从 + 三个哨兵（26379/26380/26381，quorum=2）验证自动故障转移；
   - 6 节点（3 主 3 从，7000~7005）开启 `cluster-enabled yes`，用 `redis-trib.rb create --replicas 1`（或 `redis-cli --cluster create --cluster-replicas 1`）完成建群与槽分配；
   - 用 `cluster info` 看 `cluster_state:ok`，用 `redis-cli -c` 写入验证 MOVED 重定向，即告成功。
4. **运维要点**：实验重来要清干净哨兵状态文件；注意 quorum 与多数派；防脑裂要配 `min-replicas-to-write`；集群多 key 操作需要 hash tag；生产必须设密码、绑内网、开持久化。

（本文原始内容整理自 <https://www.bbsmax.com/A/ke5jRyMj5r/>，在其基础上补充了原理说明、输出字段解释、版本差异与常见问题。）

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
