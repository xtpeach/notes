---
title: 分布式协调服务
notebook: 专业路线
section: 架构师技术栈 / 分布式架构
source: OneNote 本地全文索引导出
---

# 分布式协调服务

> **一句话**：协调服务解决的是「多台机器对同一件事达成一致」的问题——谁是主、配置是什么、锁归谁、某个节点还活着吗。ZooKeeper 用一个**树形内存数据模型 + ZAB 广播协议 + 临时节点与 watch 机制**，把这四件事统一成了一套读写原语。

## 协调服务要解决什么

```mermaid
mindmap
  root((协调服务职责))
    选主 Leader Election
      只有一个节点执行定时任务
      主挂掉后自动选出新主
    配置管理
      配置集中存储
      变更推送到所有客户端
    分布式锁
      临时顺序节点
      会话结束自动释放
    服务注册发现
      临时节点表示存活
      watch 感知上下线
    成员管理
      集群节点列表
      扩容缩容感知
    分布式队列与屏障
      顺序节点天然排队
      屏障等待全部到齐
```

图解说明：

- 这六件事的共同点是：**都需要一个「所有节点都能看到、且强一致」的元数据存储**，且数据量极小、读多写少。
- 正因为数据量小，协调服务可以完全放在内存里，把持久化简化成「顺序写事务日志 + 定期快照」。
- 协调服务**不是**用来存业务数据的：它的写入吞吐有限（每次写都要走共识），塞业务数据会把集群拖垮。
- 常见实现：ZooKeeper（Hadoop 生态）、etcd（云原生/K8s）、Consul（服务网格）、Nacos（配置+注册，国内常用）。

## ZooKeeper 数据模型

### Znode 的四种类型

```text
/                        根节点
├── /config              持久节点（Persistent）—— 存配置
│   ├── db.url
│   └── db.pool.size
├── /services            持久节点
│   └── order-service    持久节点
│       ├── 192.168.1.1:8080   临时节点（Ephemeral）—— 实例存活标记
│       └── 192.168.1.2:8080   临时节点
├── /master              临时节点 —— 抢占即选主
└── /locks               持久节点
    ├── lock-0000000001  临时顺序节点
    └── lock-0000000002  临时顺序节点

四种组合：
  持久 PERSISTENT              创建后一直存在，直到主动删除
  临时 EPHEMERAL               与会话绑定，会话断开自动删除；不能有子节点
  持久顺序 PERSISTENT_SEQUENTIAL   名字自动追加单调递增序号
  临时顺序 EPHEMERAL_SEQUENTIAL     临时 + 序号，分布式锁/选主的核心
```

图解说明：

- **临时节点是「存活信号」**：创建它的客户端会话断开（进程崩溃、网络断、长时间 GC），节点自动消失——这是 ZK 实现选主、锁、服务发现的基石。
- 临时节点**不能有子节点**，因为父节点消失时子节点的归属会变得没有意义。
- 顺序节点的序号是**全局单调递增**的（由父节点的 cversion 控制），因此可以用来排序实现公平锁。
- 每个 Znode 还能存少量数据（默认上限 1MB，实际建议远小于此），并带 stat 元信息：版本号、创建时间、修改时间、子节点数等。

### Znode 的 stat 结构与乐观并发

```text
stat 结构（每个 znode 都有）
  czxid       创建时的事务 ID
  mzxid       最后修改时的事务 ID
  ctime       创建时间
  mtime       最后修改时间
  version     数据版本号（每次 setData +1）
  cversion    子节点版本号（子节点增删 +1）
  aversion    ACL 版本号
  ephemeralOwner  临时节点的会话 ID（持久节点为 0）
  dataLength  数据长度
  numChildren 子节点数量

乐观并发控制：
  setData(path, data, expectedVersion)   ← version 不匹配抛 BadVersionException
  delete(path, expectedVersion)
  ⇒ 无需加锁，天然避免丢失更新
```

图解说明：

- `zxid`（事务 ID）是 ZK 的**全局全序时钟**：任何两个事务的 zxid 可以直接比大小，这就是 ZAB 保证顺序的依据。
- `version` 实现了无锁的乐观并发：多客户端同时改同一个节点，只有一个成功，其余收到 BadVersionException 后重新读取重试。
- `ephemeralOwner` 记录了创建者的会话 ID，ZK 正是靠它判断「这个临时节点该由谁负责清理」。
- 读 stat 能拿到「谁在什么时候改了什么」的基础信息，排查问题很有用。

## ZAB 协议

ZAB（ZooKeeper Atomic Broadcast）是 ZK 的核心：**保证所有事务按同一顺序广播并被所有节点应用**。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant L as Leader
    participant F1 as Follower1
    participant F2 as Follower2
    Note over L,F2: 阶段一：发现（Fast Leader Election）
    F1->>L: 投票（epoch, zxid, sid）
    L->>F1: 投票结果汇总，达成多数派
    Note over L,F2: 阶段二：同步（数据对齐）
    L->>F1: 发送 DIFF / TRUNC / SNAP 让其对齐到 Leader 状态
    Note over L,F2: 阶段三：广播（正常读写）
    C->>L: setData 请求
    L->>L: 生成事务，分配递增 zxid
    L->>F1: PROPOSAL (zxid)
    L->>F2: PROPOSAL (zxid)
    F1-->>L: ACK
    F2-->>L: ACK
    Note over L: 收到多数派 ACK → 提交
    L->>F1: COMMIT (zxid)
    L->>F2: COMMIT (zxid)
    L-->>C: 返回成功
```

图解说明：

- ZAB 分两个阶段运行：**选举/同步阶段**（集群启动或 Leader 崩溃后）和**广播阶段**（正常服务期）。
- 广播阶段是典型的两阶段提交：Leader 提议、Follower 写本地日志并 ACK、Leader 收到**多数派** ACK 后发 COMMIT。
- 与 Raft 的关键差异：ZK 的 zxid 由 Leader 单调生成，**同一任期内不允许多个 Leader 并发提案**；这让顺序性证明比较简单。
- 事务先落本地事务日志（预写），再应用到内存数据库，因此即使节点宕机也能通过重放日志恢复。
- Leader 崩溃后，选举规则是「优先选 zxid 最大的节点」，因为它拥有最多已提交的数据，能保证不丢已提交的事务。

### 节点角色与状态

```mermaid
stateDiagram-v2
    [*] --> LOOKING: 启动 / 与 Leader 失联
    LOOKING --> LEADING: 选举胜出
    LOOKING --> FOLLOWING: 选举落败
    LEADING --> LOOKING: 与多数派失联 / 收到更高 epoch
    FOLLOWING --> LOOKING: Leader 断开 / 服务关闭
    FOLLOWING --> LEADING: 再次选举胜出
    LEADING --> [*]
    FOLLOWING --> [*]
    note right of LOOKING
        投票中，不处理客户端请求
    end note
    note right of LEADING
        处理写请求，广播事务
        读请求可由各节点直接返回
    end note
```

图解说明：

- ZK 集群的节点角色是动态的：Leader 挂了会重新选举，任何 FOLLOWING 都可能变成 LEADING。
- `epoch`（任期）是 ZAB 的任期编号，每次新 Leader 上任都会 +1，用来隔离旧 Leader 的残留提案。
- **读请求不经过 Leader**：Follower 用本地内存数据直接响应，所以读可以线性扩展；但代价是可能读到旧数据（Follower 尚未收到最新 COMMIT）。
- 需要强读时可以用 `sync` 命令让 Follower 追上 Leader 的最新状态后再读，这会牺牲性能。

### 集群规模为什么是奇数

```text
容错能力对比（n 台节点可容忍 f 台故障，f = (n-1)/2）

  节点数    多数派    可容忍故障    说明
    1        1          0          单点
    2        2          0          需 2 票，不容忍任何故障 —— 反而比单点差
    3        2          1          最小可用集群
    4        3          1          与 3 台相同容错，但多一台成本
    5        3          2          常用生产规模
    6        4          2          与 5 台相同容错，多一台成本
    7        4          3          大集群上限，再多选举耗时明显上升

结论：偶数台没有额外收益，5 台是性价比最高的常见选择
      超过 7 台后，Leader 广播和选举的网络开销上升明显
```

图解说明：

- 偶数台不如奇数台划算：4 台和 3 台的容错能力一样（都只能挂 1 台），但多付一台机器的成本。
- 5 台容忍 2 台故障，是大多数生产环境的推荐规模；跨机房部署时 5 台可按 2+2+1 分布在三个机房。
- 集群规模不宜过大：因为每次写都要**多数派**确认，节点越多，写延迟的尾部分布越差（等最慢的那个）。
- 「多数派」也意味着：**少数派分区完全不可用**，这正是 ZK 是 CP 系统的体现。

## Watch 机制

Watch 是 ZK 的**一次性事件通知**：客户端在读操作上注册监听，数据或子节点变化时服务端推送一次通知。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: getData("/config/db.url", watch=true)
    S-->>C: 返回数据 + 记录 watch
    Note over S: 某个客户端修改了该节点
    S->>C: NodeDataChanged 事件
    C->>C: 收到事件，再次 getData 获取最新值
    C->>S: getData("/config/db.url", watch=true)
    S-->>C: 返回新数据 + 重新注册 watch
    Note over C: watch 是一次性的，触发后必须重新注册
```

图解说明：

- Watch 通知**只告诉你「变了」，不告诉你「变成了什么」**，客户端必须再读一次才能拿到新值。
- 一次性：触发后自动失效，客户端必须在回调里重新注册，否则会漏掉后续变更。
- Watch 事件是**有序的**：客户端收到的事件顺序与服务端事务顺序一致，不会有乱序。
- 局限：连接断开期间的变更收不到（Watch 不持久化），所以客户端重连后要主动全量读一次；这也意味着**不能把 Watch 当成可靠的消息队列**。
- 大量客户端同时 watch 同一个热点节点会产生「羊群效应」，需要靠业务拆分或临时顺序节点来缓解。

## 典型应用

### 选主（Leader Election）

```text
方案一：抢占 /master 临时节点（简单）
  所有候选者 create("/master", EPHEMERAL)
  创建成功者成为 Leader；创建失败者 watch /master
  Leader 崩溃 → 节点消失 → watch 触发 → 候选者重新抢占
  问题：非公平 + 惊群（所有候选者同时去抢）

方案二：临时顺序节点（推荐）
  候选者 create("/election/n-", EPHEMERAL_SEQUENTIAL)
  取 /election 下所有子节点，若自己是最小 → 成为 Leader
  否则 watch **前一个**节点（避免惊群）
  前一个节点消失 → 被唤醒 → 重新判断自己是否最小

Leader 的职责与交接：
  Leader 上任后往往要「接管状态」（读共享存储里的进度、恢复任务）
  旧 Leader 可能「以为自己还是 Leader」→ 需要 fencing token 防护
```

图解说明：

- 方案一是「抢椅子」，方案二是「排队」，两者都依赖临时节点随会话自动清理。
- 方案二的关键优化是**只 watch 前一个节点**：这样每次只有一个人被唤醒，而不是全体惊群。
- 无论哪种方案都要处理「脑裂」：旧 Leader 在网络分区里可能还在执行任务，新 Leader 已经选出。解决办法是给每次任期一个编号（epoch / fencing token），让下游拒绝旧编号的写入。
- Leader 选举出来后通常还要「监听自己的健康」——如果自己卡死（长时间 GC）而会话还没超时，要主动释放 Leadership。

### 配置中心

```mermaid
flowchart LR
    A[管理员/发布系统] --> B[写入 /config/app/db.url]
    B --> C[ZooKeeper 集群]
    C -->|NodeDataChanged| D[客户端1<br/>刷新本地缓存]
    C -->|NodeDataChanged| E[客户端2<br/>刷新本地缓存]
    C -->|NodeDataChanged| F[客户端N<br/>刷新本地缓存]
    D --> G[应用热更新配置]
    E --> G
    F --> G
    H[应用启动] --> I[全量读取配置<br/>存入本地内存]
    I --> J[注册 watch]
    J --> C
```

图解说明：

- 客户端**启动时全量拉取 + 之后靠 watch 增量更新**，本地内存里始终有一份配置副本，所以 ZK 短暂不可用不会让应用立刻崩。
- 配置变更的推送是「最终一致」的：不同客户端收到通知的时间略有先后，所以配置变更要设计成**向后兼容**（先加字段再改代码）。
- 大配置要拆分到多个 znode，避免单个节点数据过大影响广播效率。
- 配置中心还要考虑**权限**（ACL）与**历史版本**（ZK 本身不存历史，需要上层发布系统记录）。

### 服务注册与发现

```text
服务提供者启动
  → create("/services/order-service/192.168.1.1:8080", EPHEMERAL)
  → 写入自己的元数据（协议、权重、版本）

服务消费者启动
  → getChildren("/services/order-service", watch=true) 拿到实例列表
  → 缓存到本地，按负载均衡算法选一个调用
  → 收到 NodeChildrenChanged 事件 → 重新拉取列表

故障感知
  → 提供者进程崩溃 → 会话断开 → 临时节点删除
  → 消费者收到 watch 事件 → 剔除该实例
  → 关键：ZK 的会话超时决定了「多久发现故障」，通常设为几秒到几十秒

注意：
  CP 语义 → 分区时少数派不提供服务注册，可能导致注册信息写不进去
  → 对注册中心而言，AP（如 Eureka）往往比 CP 更合适
```

图解说明：

- 用临时节点表示实例存活，会话超时就是故障发现时间，这是 ZK 注册中心与 Eureka 的核心差异。
- ZK 做注册中心的弱点是 **CP 带来的可用性损失**：网络分区时少数派机房既不能注册也不能续约，可能导致健康实例被误摘。
- 因此很多公司转向 AP 模型的注册中心（Eureka、Nacos 的临时实例模式）。
- 消费者本地缓存是必须的：既降低 ZK 读压力，也能在 ZK 不可用时继续用旧列表工作（配合熔断和重试）。

## 常见问题与调优

### 会话与心跳

```text
会话（Session）
  客户端连接时创建，会话 ID 全局唯一
  心跳（ping）保持会话活跃
  sessionTimeout 时间内收不到心跳 → 服务端判定会话过期 → 清理其临时节点

参数权衡：
  sessionTimeout 太小 → 网络抖动/GC 停顿导致误判，实例被误摘
  sessionTimeout 太大 → 真实故障发现慢，选主切换慢
  tickTime        会话超时的最小粒度（超时会被取整到 tickTime 的倍数）

典型做法：
  心跳间隔 ≈ sessionTimeout / 3
  客户端捕获 Disconnected 事件后做降级（用本地缓存），而不是立刻自杀
  服务端 GC 停顿要监控，长停顿会导致大面积会话过期（雪崩）
```

图解说明：

- 会话超时是「可用性与故障发现速度」的直接权衡，没有万能值，要按业务容忍度调。
- 客户端监听到 `Disconnected`（连接断开但会话还在）和 `Expired`（会话过期，临时节点已被删）要区别处理：前者继续用缓存等待重连，后者必须重新注册。
- 服务端 GC 停顿过长是 ZK 集群的经典事故源：一个长停顿会让所有客户端同时判定会话过期并重新注册，产生雪崩。
- 客户端重连是**自动**的，ZK 客户端库会处理重试，但业务层的重连回调要写得健壮（幂等重新注册）。

### 性能与容量

| 维度 | 特点 | 建议 |
|---|---|---|
| 写性能 | 每写一次都要多数派确认，延迟高于普通存储 | 不要用它存业务数据 |
| 读性能 | 各节点内存直接返回，可扩展 | 热点读要靠客户端缓存 |
| Znode 数量 | 内存存储，数量过多会抬高快照与加载时间 | 定期清理过期节点 |
| 单节点数据量 | 有上限（默认 1MB） | 保持 KB 级 |
| watch 数量 | 热点节点 watch 过多会产生羊群 | 拆分热点、避免全量 watch |

图解说明（表格）：

- ZK 的定位是**低频写入的元数据存储**，写 QPS 的经验上限远低于 Redis，不要把它当缓存用。
- Znode 数量影响的是**快照生成和重启加载时间**：百万级节点会让恢复变慢，需要定期清理或分集群。
- watch 是「服务端主动推送 + 客户端缓存」的组合，热点节点的 watch 数量要控制。
- 生产上建议**按业务域拆多套 ZK 集群**，而不是把所有东西塞进一套：故障隔离，也避免容量互相挤占。

## 常见误区

- **「ZK 读也是强一致的」**：默认读可能返回旧数据（Follower 本地读），需要强读要显式 `sync`。
- **「Watch 是可靠的变更通知」**：Watch 一次性、连接断开期间会丢，只适合做「提示」，关键流程要靠全量读 + 版本号校验。
- **「集群节点越多越可靠」**：超过 7 台收益递减，且写延迟会因为要等更多节点而变差。
- **「临时节点删除 = 立刻删除」**：要等会话超时，通常是秒级到十秒级，不是实时的。
- **「ZK 能当分布式锁的完美方案」**：会话超时期间旧持有者可能还在跑，重要写入要配 fencing token 校验。

## 相关笔记

- [分布式实战](distributed-practice.md)
- [分布式导论](distributed-introduction.md)
- [分布式并发编程](distributed-concurrent-programming.md)
- [分布式搜索引擎](distributed-search-engine.md)
- [分布式日志监控](distributed-log-monitoring.md)
- [分布式缓存技术](distributed-cache-technology.md)
- [分布式治理服务](distributed-governance-service.md)
- [分布式架构基础](distributed-architecture-basics.md)
