---
title: redis<集群>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<集群>

> **一句话**：「集群」在 Redis 里是一族方案——主从解决冗余与读扩展，哨兵加上自动切换，Cluster 再加上分片；先问「数据放得下吗、写扛得住吗」，再决定上到哪一层。

redis<集群>

复制（主从）

只需要在配置文件

## 一、概述：Redis 高可用与扩展的三种形态

单机 Redis 存在两个天然短板：一是**单点故障**，进程或机器挂了服务就中断；二是**单机容量与写入能力有限**，所有读写集中在一个实例上。为解决这两个问题，Redis 在演进中提供了三种层层递进的方式：

1. **复制（主从，Replication）**：一台主库（master）加一台或多台从库（replica/旧称 slave），主库写、从库读，从库是主库的完整副本。解决读扩展与数据冗余，但主库故障需要人工切换。
2. **哨兵（Sentinel）**：在主从复制之上增加一组独立的监控进程，自动完成故障检测与主从切换（failover）。解决自动高可用，但不解决写扩展与容量上限。
3. **集群（Cluster，Redis Cluster）**：把数据按槽（slot）分片到多个主节点，每个主节点再挂从节点，同时具备分片、复制与自动故障转移能力。是官方推出的「分布式 + 高可用」一体化方案。

三者不是互斥的：主从是基础，哨兵可以理解为「主从 + 自动切换」，集群可以理解为「分片版的主从 + 自动切换」。下文按演进顺序展开。

```mermaid
flowchart LR
    A[单机 Redis] -->|读不够/要冗余| B[主从复制]
    B -->|要自动切换| C[主从 + 哨兵]
    C -->|容量或写入超单机| D[Redis Cluster]
    B -.->|故障需人工<br/>REPLICAOF NO ONE| B1[可用性有缺口]
    C -.->|写仍集中在单主<br/>容量不变| C1[只解决高可用]
    D -.->|跨槽多key操作受限| D1[编程约束更多]
```

图解说明：

- 三层是「加能力也加复杂度」的关系：越往上可用性与容量越好，但客户端改造和运维成本越高。
- 主从的缺口是「主库挂了没人管」，哨兵补的正是这个缺口；但哨兵不改变「只有一个主库能写」这件事。
- Cluster 才真正把写压力和数据量分摊到多个主节点上，代价是多 key 操作、跨槽事务和 Lua 都受到限制。
- 选型顺序建议自下而上：能用主从 + 哨兵解决就不要上 Cluster。



## 二、复制（主从复制）

### 2.1 是什么

主从复制指从库通过**复制主库的数据与写命令**，与主库保持一致。主库可读写，从库默认只读（`replica-read-only yes`）。典型用途：

- 读写分离：读请求分流到从库，扩大读能力；
- 数据冗余：主库磁盘损坏、误删数据时从库仍有一份；
- 故障切换的基础：哨兵与集群都在复制机制之上工作；
- 为持久化兜底：可以让从库负责 BGSAVE，减轻主库压力（有取舍，见注意事项）。

### 2.2 怎么配：只需要在配置文件加一行

正如笔记要点所述——「只需要在配置文件」加一行 `replicaof`（旧版本为 `slaveof`），从库即开始复制对应主库：

```conf
# 从库 redis.conf 中（Redis 5.0+ 用 replicaof，旧版本用 slaveof，二者等价）
replicaof 192.168.1.10 6379
# 若主库设置了密码，需要配置主库认证密码
masterauth your-master-password
# 从库默认只读
replica-read-only yes
```

也可以不重启、在运行时用命令建立复制关系：

```bash
# 在从库上执行
127.0.0.1:6380> REPLICAOF 192.168.1.10 6379
OK
# 在从库上查看复制状态
127.0.0.1:6380> INFO replication
# Replication
role:replica
master_host:192.168.1.10
master_port:6379
master_link_status:up          # up 表示复制链路正常
master_repl_offset:123456
```

在主库上执行 `INFO replication` 可看到 `connected_slaves` 及每个从库的 IP、端口、状态（`online`）与复制偏移量。一个主库可以同时挂多个从库，从库也可以再挂从库（级联复制），用分层的办法减轻主库的同步压力。

### 2.3 工作机制

- **建立连接**：从库启动后（或收到 `REPLICAOF` 命令后）向主库发送 `PSYNC <replid> <offset>`，请求同步。首次复制时 replid 为 `?`、offset 为 `-1`，表示「我还没有数据」。
- **全量复制**：主库执行 `BGSAVE` 生成 RDB 快照发给从库，同时把生成期间的写命令暂存在复制缓冲区，RDB 加载完成后再补发。全量复制对主库 CPU、磁盘、网络都有明显压力，数据量大时应尽量避免频繁发生。
- **部分重同步**：主从各自维护复制 ID（replid）与偏移量（offset），并有一个环形复制积压缓冲区（`repl-backlog-size`）。短时间断线重连后，如果 offset 仍在缓冲区内，只需补发缺失的那段命令流，开销很小；缓冲区被冲掉才会退化为全量复制。
- **命令传播**：进入稳态后，主库把每条写命令异步发给从库，从库执行以保持一致。
- **无盘复制**：`repl-diskless-sync yes` 可让主库不落盘 RDB、直接通过 socket 发送，适合磁盘慢而网络好的场景。

### 2.4 注意事项

- 复制是**异步**的：主库写成功不代表从库已收到，主库故障时可能丢失最后少量写入（数据不一致窗口）。
- 主从模式下**主库故障不能自动切换**，需要人工执行 `REPLICAOF NO ONE` 把某台从库提升为主库，再把其他从库指向新主库，这正是哨兵要解决的问题。
- `repl-backlog-size` 默认约 1MB（以具体版本为准），写入高峰期断线重连容易退化成全量复制，生产环境通常按「写入速率 × 预期最长断线时间」调大。
- 读写分离下要接受「主从延迟」：刚写完立刻到从库读可能读不到，业务上要么读主库，要么容忍短暂不一致。
- 关闭主库持久化而只靠从库做 RDB 的做法有风险：主库重启后是空库，从库会跟着同步成空库（自动故障转移缺位时尤其危险），生产上主库一般保留 AOF 或 RDB。

## 三、哨兵（Sentinel）

### 3.1 是什么

Sentinel 是一组独立进程（`redis-sentinel`，本质是带 Sentinel 能力的 Redis 实例），职责是：

1. **监控**：持续 ping 主库、从库及其他 Sentinel；
2. **通知**：实例异常时通过发布订阅或脚本通知运维/应用；
3. **自动故障转移**：主库不可用时，选举领头 Sentinel，把某个从库提升为主库，并让其余从库改为复制新主库；
4. **配置中心**：客户端通过 Sentinel 查询当前主库地址（`SENTINEL get-master-addr-by-name`），主从切换后自动感知。

判定下线分两级：单个 Sentinel ping 超时判定为「主观下线（SDOWN）」；足够数量的 Sentinel（quorum）都认为下线才升级为「客观下线（ODOWN）」，随后由领头 Sentinel 执行切换。两级判定的目的都是避免网络抖动造成误切。

```mermaid
sequenceDiagram
    participant S1 as Sentinel 1
    participant S2 as Sentinel 2
    participant S3 as Sentinel 3
    participant M as 主库 master
    participant R as 从库 replica
    Note over S1,S3: 平时持续 PING + 通过发布订阅互相发现
    M--xS1: PING 超时（down-after-milliseconds）
    S1->>S1: 标记主观下线 SDOWN
    S1->>S2: 询问主库状态
    S1->>S3: 询问主库状态
    S2-->>S1: 我也认为下线
    S3-->>S1: 我也认为下线
    Note over S1,S3: 达到 quorum → 客观下线 ODOWN
    S1->>S2: 请求投票选自己为 Leader
    S2-->>S1: 同意
    S3-->>S1: 同意
    Note over S1: 获得多数票，成为领头 Sentinel
    S1->>R: REPLICAOF NO ONE（提升为新主库）
    S1->>R: 让其余从库改为复制新主库
    S1->>S1: 通过发布订阅广播新的主库地址
    Note over M,R: 旧主库恢复后被降级为从库
```

图解说明：

- 两级判定（SDOWN → ODOWN）+ Leader 选举两轮投票，都是为了用「多数派」对抗网络分区造成的误判和双主。
- 候选从库的选择顺序通常是优先级 → 复制偏移量（数据最新）→ runid 打破平局，所以从库的优先级配置会直接影响切换结果。
- 切换本身只是几条命令（`REPLICAOF NO ONE` 与让其他从库改挂），难点在于判定与投票。
- 整个过程需要数秒到十几秒，这段时间写请求会失败，应用必须做重试与幂等。



### 3.2 基本用法

Sentinel 需要部署奇数个（通常 3 个）且分布在不同机器上，因为「判定主库客观下线」与「选举领头 Sentinel」都需要多数派投票。配置示例：

```conf
# sentinel.conf，端口如 26379
sentinel monitor mymaster 192.168.1.10 6379 2
# 判定主观下线的超时时间（毫秒）
sentinel down-after-milliseconds mymaster 30000
# 故障转移时同时向新主库复制的从库数量（控制切换期间压力）
sentinel parallel-syncs mymaster 1
# 若主库有密码
sentinel auth-pass mymaster your-master-password
```

`monitor` 一行最后的 `2` 表示：至少 2 个 Sentinel 认为主库下线，才会启动故障转移（客观下线判定）。

```bash
# 启动 Sentinel
redis-sentinel /etc/redis/sentinel.conf
# 查看被监控主库的信息
redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster
# 查看该主库下的从库与其他 Sentinel（自动发现的结果）
redis-cli -p 26379 SENTINEL replicas mymaster
redis-cli -p 26379 SENTINEL sentinels mymaster
```

应用侧（以 Java 客户端 Jedis 为例）使用 Sentinel 时，连接的是 Sentinel 列表 + master name，而不是写死主库 IP，这样切换后客户端能自动跟随：

```java
Set<String> sentinels = Set.of("192.168.1.11:26379", "192.168.1.12:26379", "192.168.1.13:26379");
// JedisSentinelPool 会先向 Sentinel 查询主库地址，切换后自动重连新主库
try (JedisSentinelPool pool = new JedisSentinelPool("mymaster", sentinels)) {
    try (Jedis jedis = pool.getResource()) {
        jedis.set("k", "v");
    }
}
```

### 3.3 注意事项

- Sentinel 只解决高可用，**不解决容量与写扩展**：所有写仍集中在唯一主库上。
- 切换期间会有秒级到十秒级的写入中断，应用要有重试与幂等设计。
- Sentinel 本身的配置（已知主库与发现的从库、其他 Sentinel）会被自动改写进 sentinel.conf，迁移时注意。
- 单个 Sentinel 进程可以同时监控多组主从（多个 master name），但通常一组一套更清晰。
- 「切换后旧主库回来怎么办」不用人工操心：Sentinel 会把旧主库降级为新主库的从库。

## 四、Redis Cluster 集群

### 4.1 是什么

Redis Cluster 是 Redis 3.0 起官方提供的分布式方案，核心思想是「**分片 + 复制**」：

- 数据按 key 划分到 **16384 个哈希槽（hash slot）**。计算公式为 `slot = CRC16(key) mod 16384`，多 key 操作要求所有 key 落在同一个槽（可用 hash tag 强制，如 `{user1000}.profile` 与 `{user1000}.orders` 会取花括号内内容计算槽）。
- 每个**主节点**负责一部分槽，主节点可挂从节点；主节点故障时，集群把它的从节点提升为主节点，实现自动故障转移。
- 节点之间通过 gossip 协议（集群总线端口，一般为客户端端口 +10000）交换状态，无需中心代理，客户端可直连任意节点，节点不负责的 key 会返回 `MOVED`/`ASK` 重定向。

```text
16384 个哈希槽的分片示意（3 主 3 从的最小集群）

        slot = CRC16(key) mod 16384
                 │
     ┌───────────┼───────────┬───────────────┐
     ▼           ▼           ▼               ▼
  [0..5460]  [5461..10922] [10923..16383]  （共 16384 槽）
     │            │             │
  ┌──▼───┐     ┌──▼───┐      ┌──▼───┐
  │主 7000│     │主 7001│      │主 7002│   ← 每个主负责一段连续槽
  └──┬───┘     └──┬───┘      └──┬───┘
     │            │             │
  ┌──▼───┐     ┌──▼───┐      ┌──▼───┐
  │从 7003│     │从 7004│      │从 7005│   ← 每个主挂一个从，做故障转移
  └──────┘     └──────┘      └──────┘

  客户端 key 路由：
     key "foo" → CRC16 → 12182 → 落在 7002 → 直连 7002 写入
     连错节点 → 返回 MOVED 12182 127.0.0.1:7002 → 客户端重定向

  hash tag：{user1000}.profile / {user1000}.orders
            └ 花括号内内容相同 → 必然同槽 → 多 key 操作才可行
```

图解说明：

- 槽是「逻辑归属」而不是物理分区：客户端把 key 算成槽号，再查「槽 → 节点」映射决定发给谁。
- 16384 这个数字是固定的，不是节点数——加节点只是把槽重新划分，key 的槽号永远不变，所以扩容不需要改 key 设计。
- 智能客户端会缓存槽映射，直接发往正确节点；普通 `redis-cli` 需要 `-c` 才会自动跟随 `MOVED`。
- hash tag 是绕开「多 key 必须同槽」限制的官方手段，把需要一起操作的 key 用花括号包住同一段内容即可。



### 4.2 部署一个最小集群

最小生产规模是 3 主 3 从共 6 个节点。为每个节点准备一份配置：

```conf
# redis-cluster/7000/redis.conf，其余节点改端口即可
port 7000
cluster-enabled yes
cluster-config-file nodes.conf     # 集群自动维护的节点状态文件，勿手工编辑
cluster-node-timeout 5000
appendonly yes
```

创建集群（老版本需要 `redis-trib.rb` 脚本和 ruby 环境，Redis 5.0 起直接用 redis-cli）：

```bash
# 为 6 个节点（7000-7005）创建 3 主 3 从集群，自动分配槽与主从关系
redis-cli --cluster create \
  127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002 \
  127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005 \
  --cluster-replicas 1

# 检查集群状态
redis-cli -p 7000 cluster info
# cluster_enabled:1 / cluster_slots_ok:16384 表示槽已全部就绪
redis-cli -p 7000 cluster nodes

# 查看某 key 落在哪个槽、哪个节点
redis-cli -p 7000 cluster keyslot "user:1001"
```

集群模式下的典型交互：

```bash
$ redis-cli -c -p 7000          # -c 表示自动跟随重定向
127.0.0.1:7000> set foo bar
-> Redirected to slot [12182] located at 127.0.0.1:7002
OK
127.0.0.1:7002> get foo
"bar"
```

不带 `-c` 时，会收到 `(error) MOVED 12182 127.0.0.1:7002`，客户端需自行处理；智能客户端（如 JedisCluster、Lettuce）启动时会缓存「槽 → 节点」映射，直接把命令发往正确节点。`ASK` 重定向则出现在槽迁移过程中：它只对当前这一条命令生效，与 `MOVED` 的「永久改址」语义不同。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as 节点 A（不认识该槽）
    participant B as 节点 B（真正负责）
    Note over C,B: 情形一：槽已稳定归属 B → MOVED（永久改址）
    C->>A: GET foo（槽 12182）
    A-->>C: MOVED 12182 127.0.0.1:7002
    Note over C: 更新本地「槽→节点」缓存
    C->>B: GET foo
    B-->>C: "bar"
    Note over C,B: 情形二：槽正在从 A 迁往 B → ASK（仅本次生效）
    C->>A: GET foo（槽 12182 迁移中）
    A-->>C: ASK 12182 127.0.0.1:7002
    C->>B: ASKING
    C->>B: GET foo
    B-->>C: "bar"
    Note over C: 不更新缓存，下次仍先问 A
```

图解说明：

- `MOVED` 表示「这个槽归别人管了，以后别找我」，客户端应该刷新自己的槽映射缓存。
- `ASK` 表示「这个槽正在搬家中，就这一条命令去问 B」，所以要先发 `ASKING` 再发命令，且不能缓存。
- 两者的区别决定了客户端实现：把 `MOVED` 当成缓存失效，把 `ASK` 当成一次性重定向，混淆会造成持续的错误路由。
- 迁移期间同一个槽的 key 可能一部分在 A、一部分在 B，所以重定向必须逐条判断，这也是 `ASK` 存在的理由。



### 4.3 扩缩容

```bash
# 新节点加入集群
redis-cli --cluster add-node 127.0.0.1:7006 127.0.0.1:7000
# 为新节点分配槽（reshard 交互式输入迁移槽数量与目标）
redis-cli --cluster reshard 127.0.0.1:7000
# 查看均衡情况，可自动平衡各节点槽数
redis-cli --cluster rebalance 127.0.0.1:7000
# 缩容：先把目标节点的槽迁走，再移除节点
redis-cli --cluster del-node 127.0.0.1:7000 <node-id>
```

扩容即「加节点 → 迁移部分槽」，迁移过程中 key 的搬移对业务是渐进的；缩容则相反，先把槽迁走再删除节点。多 key 命令（如 `MGET`、事务、Lua）在跨槽时会失败，这也是集群使用中最大的编程约束。

```mermaid
flowchart TD
    A[add-node 新节点加入] --> B[新节点处于空槽状态<br/>尚未负责任何槽]
    B --> C[reshard 交互式指定<br/>从哪些节点各迁多少槽]
    C --> D[逐槽迁移：对每个槽遍历 key<br/>源节点 → 目标节点]
    D --> E{迁移过程中有请求?}
    E -->|key 还在源节点| F[源节点正常处理]
    E -->|key 已迁到目标节点| G[返回 ASK 重定向<br/>客户端去问目标节点]
    F --> H[槽内 key 全部搬完<br/>槽归属正式切换]
    G --> H
    H --> I[客户端收到 MOVED<br/>刷新槽映射缓存]
    I --> J{是扩容还是缩容?}
    J -->|扩容| K[rebalance 自动均衡各节点槽数]
    J -->|缩容| L[确认该节点已无槽<br/>再 del-node 移除]
```

图解说明：

- 迁移的最小单位是「槽」，一个槽内部按 key 逐个搬，所以对业务是渐进的，不会一次性卡住。
- 迁移中节点用 `ASK` 把已搬走的 key 指引到新节点，搬完后才用 `MOVED` 宣布正式改址——这是两者语义差异的实际来源。
- 缩容必须「先迁槽、后删节点」，直接删一个仍持有槽的节点会让那部分槽不可用。
- 跨槽的多 key 命令在迁移期间尤其容易出错（key 可能分处两个节点），设计上应尽量用 hash tag 把相关 key 固定在同一槽。



### 4.4 节点握手与 gossip

```mermaid
sequenceDiagram
    participant N1 as 节点 7000
    participant N2 as 节点 7001
    participant N3 as 节点 7002
    Note over N1,N3: 建集群时逐个 CLUSTER MEET（握手）
    N1->>N2: CLUSTER MEET 127.0.0.1 7001
    N2-->>N1: PONG（握手成功，互相记录 node id）
    N1->>N3: CLUSTER MEET 127.0.0.1 7002
    N3-->>N1: PONG
    Note over N1,N3: 之后靠 gossip 周期性互相传播已知节点与状态
    N1->>N2: PING + 携带自己知道的节点列表
    N2->>N3: PING + 携带自己知道的节点列表
    N3-->>N1: PONG + 传播新状态
    Note over N1,N3: 没有中心节点，任意两节点最终收敛到同一视图
```

图解说明：

- 集群没有配置中心：节点靠 `CLUSTER MEET` 握手认识彼此，再靠 gossip 把「我认识谁、谁是什么状态」传播出去。
- gossip 是最终一致的，所以刚建好集群或刚故障转移后，不同节点看到的视图可能短暂不一致。
- 节点间通信走集群总线端口（一般是客户端端口 +10000），部署时防火墙必须同时放行这两个端口。
- 因为每个节点只和部分节点定期通信，集群规模越大收敛越慢，这也是不建议把节点数搞得过多的原因之一。

### 4.5 故障检测与自动转移

```mermaid
flowchart TD
    A[各节点互相 PING] --> B{节点 N 长时间无响应?<br/>cluster-node-timeout}
    B -->|否| A
    B -->|是| C[标记 N 为 PFAIL<br/>疑似下线，仅本地判断]
    C --> D[通过 gossip 传播 PFAIL 状态]
    D --> E{多数主节点都标记 PFAIL?}
    E -->|否| A
    E -->|是| F[升级为 FAIL 客观下线]
    F --> G{该节点是主节点吗?}
    G -->|是从节点| H[无需转移，等主节点恢复]
    G -->|是主节点| I[由负责它的从节点发起选举<br/>向主节点们请求投票]
    I --> J{获得多数主节点投票?}
    J -->|否| K[等待后重试选举]
    J -->|是| L[从节点提升为新主<br/>接管原主负责的所有槽]
    L --> M[通过 gossip 广播新主与槽归属]
    M --> N[客户端收到 MOVED<br/>更新槽映射]
    H --> A
    K --> I
```

图解说明：

- 集群的故障检测和哨兵一样是「疑似 → 客观」两级，靠 gossip 传播并由多数主节点投票确认，避免误判。
- 只有主节点挂掉才需要转移：从节点挂掉只是少了一份冗余，等它恢复即可。
- 选举由该主的从节点发起，需要拿到多数主节点的票，所以主节点数建议为奇数且至少 3 个。
- 转移完成后客户端通过 `MOVED` 感知新主；若某段槽的主和从同时不可用且无法转移，该段槽就会不可用。

### 4.6 注意事项

- **功能约束**：多 key 操作、`SELECT` 多库（集群只支持 db 0）、跨槽事务/Lua 都受限；设计 key 时用 hash tag 把相关 key 放进同一槽。
- **最小规模**：集群至少要有 3 个主节点（gossip 投票与槽分布的前提），生产上每主至少 1 从。
- **可用性条件**：负责某段槽的主节点和它的从节点同时失效，且无法故障转移时，该段槽不可用；`cluster-require-full-coverage`（默认 yes）决定是否要求全部槽在线集群才提供服务，以具体版本为准。
- **与哨兵的取舍**：数据量单机能装下、主要是要高可用时，主从 + 哨兵更简单；数据量或写压力超出单机时，选 Cluster。

## 五、常见问题与排查

1. **从库 `master_link_status:down`**：检查网络连通性、主库 `requirepass` 与从库 `masterauth` 是否匹配、`bind` 与保护模式是否放行了从库 IP。
2. **断线后频繁全量复制**：调大 `repl-backlog-size`；检查是否有大量 key 同时过期或写入高峰。
3. **`MOVED` 循环或客户端报跨槽错误**：多 key 命令涉及不同槽，用 hash tag 聚合相关 key，或拆成多次单 key 操作。
4. **集群出现 `CLUSTERDOWN`**：说明有槽失去了所有负责节点（主与从都挂），恢复节点或临时降低 `cluster-require-full-coverage` 要求（注意风险）。
5. **误把从库当主库写**：从库只读会报错 `READONLY You can't write against a read only replica`，确认 `INFO replication` 中的 role 再操作。
6. **主库内存暴涨**：检查是否有从库频繁重连触发全量复制（复制缓冲区堆积），观察 `INFO clients` 与客户端缓冲区情况。
7. **Sentinel 集群脑裂担忧**：Sentinel 的多数派投票机制天然防止「双主」，但会牺牲少数派一侧的可用性；若担心旧主在隔离期间继续接收写入造成数据丢失，可配置 `min-replicas-to-write`/`min-replicas-max-lag` 限制无从库确认时的写入（以具体版本为准）。

## 六、三种形态速查对比

| 维度 | 主从复制 | 主从 + 哨兵 | Redis Cluster |
| --- | --- | --- | --- |
| 数据分布 | 全量副本 | 全量副本 | 按 16384 槽分片 |
| 写能力 | 仅主库 | 仅主库 | 多主并行写 |
| 故障转移 | 人工切换 | 自动切换 | 自动切换 |
| 额外组件 | 无 | Sentinel 进程（≥3 个） | 无（节点自治，但要求 ≥3 主） |
| 客户端接入 | 直连主库 | Sentinel 列表 + master name | 集群模式客户端 |
| 适用规模 | 学习/读多写少 | 单机容量够用、要求高可用 | 大数据量、高写入 |

选型时先问两个问题：**数据量单机放得下吗？写压力单机扛得住吗？** 都放得下，主从 + 哨兵是最省心的组合；任一超限，直接上 Cluster。

## 七、小结

Redis 的「集群」是一族方案：**主从复制**解决冗余与读扩展，配置只需一行 `replicaof`，但故障要人工切换；**哨兵**在复制之上加上自动故障转移与地址发现，适合单机容量够用的场景；**Redis Cluster** 用 16384 个槽把数据分片到多个主节点并自带故障转移，适合大数据量、高写入的场景。选型逻辑：先主从打底，可用性要求高加哨兵，容量/写入超限上 Cluster；无论哪种形态，都要牢记复制是异步的、多 key 操作受拓扑约束，业务设计要为这两点留出余地。

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
