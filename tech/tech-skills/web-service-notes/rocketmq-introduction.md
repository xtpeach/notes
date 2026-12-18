---
title: RocketMq<介绍>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# RocketMq<介绍>

> **一句话**：RocketMQ 用「NameServer 路由 + Broker 存储 + Topic/MessageQueue 分片」这套模型，把同步调用变成可削峰、可重试、可回查的异步消息投递。

## 一、背景：为什么要用消息队列

在单体应用里，调用是同步的：A 调用 B，B 调用 C，一次请求串行跑到底。这种模型的问题很直接：

- **耦合**：调用方必须知道被调方的接口与地址；
- **阻塞**：下游慢或挂了，上游就跟着卡住；
- **峰值冲击**：流量洪峰直接打到下游（数据库、第三方接口），容易雪崩；
- **不可重放**：请求失败后难以重试。

**消息队列（Message Queue，MQ）**把这些同步调用改成"发消息 + 异步处理"：生产者只负责把消息投递到 Broker，消费者按自己的节奏取走处理。带来的收益是：

| 能力 | 说明 |
| --- | --- |
| 解耦 | 生产者不关心谁消费、有几个消费者 |
| 削峰填谷 | 洪峰先堆在 Broker，消费端按能力匀速处理 |
| 异步提速 | 核心链路只发消息，非核心逻辑异步完成 |
| 失败重试 | 消费失败可重试，超过次数进死信队列 |
| 广播/多订阅 | 一条消息被多个业务方各自消费 |

```mermaid
flowchart LR
    subgraph S1["改造前：同步串行调用"]
        A1["订单服务"] -->|同步| A2["库存服务"]
        A2 -->|同步| A3["积分服务"]
        A3 -->|同步| A4["短信服务"]
        A4 --> A5["接口返回<br/>耗时 = 各段之和"]
    end
    subgraph S2["改造后：发消息 + 异步消费"]
        B1["订单服务"] -->|发消息 立即返回| B2["Broker<br/>消息堆积缓冲"]
        B2 -->|按能力匀速拉取| B3["库存服务"]
        B2 -->|按能力匀速拉取| B4["积分服务"]
        B2 -->|按能力匀速拉取| B5["短信服务"]
    end
```

图解说明：

- 左图是一条「串联链路」，任何一环变慢或挂掉，整条链路的响应时间与可用性都被拉低；下游越多，耦合越重。
- 右图把链路从「串行」改成「并行 + 缓冲」：订单服务只负责把消息投递到 Broker 就返回，响应时间与下游数量无关。
- Broker 承担了两个角色：**缓冲池**（削峰填谷，洪峰先堆在这里）和**解耦点**（新增下游只需加一个消费者，生产者零改动）。
- 代价是引入了一致性延迟（最终一致）、重复投递（需消费端幂等）与额外的运维监控成本。

**Apache RocketMQ** 是阿里开源的分布式消息中间件，源自内部项目 MetaQ，2016 年对外开源，2017 年成为 Apache 顶级项目（TLP）。它定位为"低延迟、高并发、高可用、强一致的分布式消息与流处理平台"，在电商、金融、实时数据等场景被广泛使用。

## 二、核心概念

### 2.1 角色

| 角色 | 英文 | 职责 |
| --- | --- | --- |
| 生产者 | Producer | 发送消息。同一 ProducerGroup 内各实例行为一致，可用于事务消息回查 |
| 消费者 | Consumer | 消费消息。同一 ConsumerGroup 内实例共同分担（集群消费）或各自全量消费（广播消费） |
| 名称服务器 | NameServer | 注册中心。Broker 启动时向所有 NameServer 注册元数据；客户端定时拉取路由。**无状态、无选举、各节点完全对等** |
| 代理服务器 | Broker | 实际存储与转发消息的节点。主从架构（Master/Slave）提供高可用 |
| 主题 | Topic | 消息的逻辑分类，一条消息必须属于某个 Topic |
| 标签 | Tag | 同一 Topic 下的二级分类，用于消费过滤 |
| 消息队列 | MessageQueue | Topic 的物理分片。Topic 被拆成多个 MessageQueue 分散在多个 Broker 上 |
| 偏移量 | Offset | 消费位点。消费者以此记录"消费到哪了" |
| 消费组 | ConsumerGroup | 一组行为一致的消费者实例，位点按组维护 |
| 集群 | Cluster | 一组 Broker 节点，分主备与多主多从部署 |

### 2.2 架构图

```text
            ┌───────────────┐        ┌───────────────┐
            │  NameServer 1 │        │  NameServer 2 │   （无状态，通常部署 2~3 台）
            └───────▲───────┘        └───────▲───────┘
                    │ 注册/心跳              │ 注册/心跳
                    │                        │
   ┌────────────────┴────────────────────────┴────────────────┐
   │                    Broker 集群                            │
   │   ┌─────────────────────┐      ┌─────────────────────┐    │
   │   │ Broker-a (Master)   │      │ Broker-b (Master)   │    │
   │   │  TopicA Queue0      │      │  TopicA Queue2      │    │
   │   │  TopicA Queue1      │      │  TopicA Queue3      │    │
   │   │        ↓ 同步/异步  │      │        ↓            │    │
   │   │ Broker-a (Slave)    │      │ Broker-b (Slave)    │    │
   │   └─────────────────────┘      └─────────────────────┘    │
   └──────────────▲──────────────────────────▲─────────────────┘
                  │ 发送                      │ 拉取
        ┌─────────┴─────────┐      ┌─────────┴─────────┐
        │ Producer Group    │      │ Consumer Group    │
        │ (P1 P2 P3)        │      │ (C1 C2 C3)        │
        └───────────────────┘      └───────────────────┘
```

图解说明：

- 图中自上而下分三层：**NameServer 层**（无状态注册中心）、**Broker 层**（主从存储）、**客户端层**（生产者组 / 消费者组）。
- NameServer 之间**没有任何连线**——这正是它「无状态、无选举、彼此不通信」的直接体现，也意味着它只能做到 AP（可用性优先），路由一致性靠心跳与客户端定时刷新。
- Broker 层的每个 Master 下挂一个 Slave，同一 Topic 的队列被**打散到不同 Master** 上，这样单机故障只影响部分队列。
- 客户端与 Broker 之间是「发送 / 拉取」的直连关系，NameServer 只在启动和定时刷新时提供路由，**不在消息的收发路径上**，所以它挂了不会中断已有连接。

**工作流程**：

1. Broker 启动后向**所有** NameServer 注册自己的 Topic 路由与队列信息，并定时发送心跳；
2. Producer 启动时向 NameServer 拉取 Topic 路由，据此选择 MessageQueue 发送；
3. Consumer 启动时同样拉取路由，并定时向 Broker 上报消费进度（Offset）；
4. NameServer 彼此**不通信**、无数据同步；任一台 NameServer 挂掉，客户端会自动切到其他节点。

这套设计是典型的 **AP 型注册中心**（可用性优先），代价是路由一致性依赖心跳与定时刷新，客户端可能有短暂的路由滞后（官方建议 NameServer 至少部署两台，跨机房更好）。

### 2.3 Topic 与 MessageQueue

一个 Topic 的消息不是存在一台机器上，而是被切分成多个 MessageQueue（队列）分布在多个 Broker 上：

```text
Topic: ORDER_TOPIC（默认 4 个队列）
  ┌──────────────┬──────────────┬──────────────┬──────────────┐
  │ Broker-a Q0  │ Broker-a Q1  │ Broker-b Q2  │ Broker-b Q3  │
  └──────────────┴──────────────┴──────────────┴──────────────┘
        ↑ 生产者按轮询/自定义策略选队列
```

图解说明：

- Topic 是**逻辑概念**，MessageQueue 才是**物理存在**：一个 Topic 被切成 N 个队列，分散到多个 Broker 上，从而把单机的写入与存储压力摊开。
- 图中 4 个队列分别落在 broker-a（Q0/Q1）与 broker-b（Q2/Q3），任意一台 Broker 宕机只损失它上面那两个队列，其余队列照常读写。
- 生产者视角是「选一个队列写」，消费者视角是「按队列分配」，所以**队列数是并发上限的硬约束**——它同时决定了生产端的并行度和消费端最多能起几个有效实例。
- 队列数在 Topic 创建后基本固定（扩容需新建 Topic 或用 mqadmin 调整），因此要在建 Topic 时按峰值规模规划。

- 生产者默认**轮询**队列发送，也可以按 `SelectMessageQueueByHash`（按 key 哈希）实现分区有序；
- 消费者组内实例按**队列数**做负载均衡（默认策略是平均分配，另有环形平均 `MessageQueueSelector` 相关策略），一个队列同一时刻只被组内一个实例消费；
- 队列数是**扩容的关键限制**：消费者实例数超过队列数，多出来的实例会空闲。因此 Topic 队列数要按峰值消费者实例数规划（常见做法是 4、8、16）。

## 三、消息模型与消费方式

### 3.1 发布/订阅

RocketMQ 采用**发布/订阅（Pub/Sub）**模型：生产者按 Topic 发布，消费者按 Topic 订阅。一个 Topic 可被多个消费组各自订阅，各组之间互不影响（每个组有独立的消费位点）。

一条消息从生产到消费的完整链路如下（以 4.x Push 消费者为例）：

```mermaid
sequenceDiagram
    participant P as Producer
    participant NS as NameServer
    participant B as Broker
    participant C as Consumer
    Note over P,NS: 启动阶段：拉取路由（之后定时刷新）
    P->>NS: 拉取 Topic 路由
    NS-->>P: 返回 Broker 列表 + 队列分布
    C->>NS: 拉取 Topic 路由
    NS-->>C: 返回 Broker 列表 + 队列分布
    Note over P,C: 发送阶段
    P->>P: 按轮询/哈希选一个 MessageQueue
    P->>B: 发送消息（Topic + Tag + Key + Body）
    B->>B: 顺序写 CommitLog，异步分发到 ConsumeQueue
    B-->>P: 返回 SendResult（SEND_OK / 超时等）
    Note over B,C: 消费阶段（长轮询）
    C->>B: 拉取请求（队列 + 位点）
    B-->>C: 有消息则立即返回；无消息则挂起等待
    C->>C: 业务处理（务必幂等）
    C->>B: 返回 CONSUME_SUCCESS / RECONSUME_LATER
    C->>B: 提交消费位点 Offset
```

图解说明：

- NameServer 只出现在**启动与定时刷新**阶段，消息收发全程是 Producer/Consumer 与 Broker 的直连，所以 NameServer 短暂不可用不会打断已有链路。
- 发送是「选队列 → 写 CommitLog → 返回 SendResult」三步；CommitLog 顺序写是 RocketMQ 高吞吐的根源。
- 消费侧画的是**长轮询**：请求挂起在 Broker 上，有消息立刻返回，所以 API 看起来像 push、底层其实是拉。
- 最后两步是可靠性的关键：业务处理成功才确认，位点提交后 Broker 才知道「这条消费过了」；任一步失败都会导致消息被重新投递，这就是**至少一次**语义的来源。

### 3.2 集群消费 vs 广播消费

| 模式 | 配置 | 行为 | 典型场景 |
| --- | --- | --- | --- |
| 集群消费 | `MessageModel.CLUSTERING`（默认） | 同一 ConsumerGroup 内各实例**分担**队列，每条消息只被组内一个实例消费 | 订单处理、任务分发 |
| 广播消费 | `MessageModel.BROADCASTING` | 每个实例都收到**全量**消息 | 配置刷新、缓存失效通知 |

```text
集群消费（CLUSTERING）—— 一条消息只被组内一个实例处理
  队列 Q0 ──> C1
  队列 Q1 ──> C2      4 个队列 / 3 个实例 → C3 空闲（拿不到队列）
  队列 Q2 ──> C2      消费位点存在 Broker，按组维护
  队列 Q3 ──> C1

广播消费（BROADCASTING）—— 每个实例都收到全量消息
  队列 Q0 ──┬─> C1
  队列 Q1 ──┼─> C2      每条消息被消费 3 次（每个实例一次）
  队列 Q2 ──┼─> C3      消费位点存在各实例本地，重启可能重放
  队列 Q3 ──┘
```

图解说明：

- 集群消费是「**分摊**」：队列与消费者实例是一对一绑定，天然实现负载均衡与水平扩容，但**实例数不能超过队列数**。
- 广播消费是「**复制**」：每个实例都要把每个队列从头到尾读一遍，适合配置刷新、缓存失效这类「人人都要收到」的通知。
- 位点存放位置不同是两者最容易被忽视的差异：集群模式位点在 Broker（重启续消费、有重试与死信），广播模式位点在本地（重启可能重放、失败要自己兜底）。
- 生产环境绝大多数场景用集群消费；广播模式只在「通知类、无需重试、允许重放」时使用。

注意：

- **广播模式下消费位点保存在消费者本地**（不交给 Broker），重启会从头消费（除非自己做持久化）；
- 广播模式**不支持重试与死信队列**（没有服务端重试），失败需自行处理；
- 集群模式下的重试、死信、堆积告警都依赖 Broker 的位点管理，生产环境更常用。

### 3.3 推模式与拉模式

RocketMQ 提供的"推"和"拉"不是网络层面的 push/pull：

- **Push 模式**（`DefaultMQPushConsumer`，4.x 常用）：客户端 SDK 内部用**长轮询**向 Broker 拉取消息——有消息立即返回，没消息就挂起请求一段时间；用户只需注册监听器。这是"API 上像推，底层是拉"。
- **Pull 模式**：4.x 有 `DefaultMQPullConsumer`（需自行管理队列与位点），之后引入了 `LitePullConsumer`；5.x 统一为 `SimpleConsumer`（按需拉取并主动 ack）。
- 选择建议：大多数场景用 Push（省心）；需要精确控制流量、批量拉取、与自研调度集成时用 Pull/LitePull/SimpleConsumer。**具体类名与 API 以所用客户端版本为准。**

### 3.4 消息过滤

1. **Tag 过滤**：订阅时写 `subscribe("TopicTest", "TagA || TagB")`，Producer 在消息上打 Tag。Broker 端按 Tag 做简单匹配，减少无效传输。
2. **SQL92 过滤**：消息带自定义属性（key-value），消费端用 SQL 表达式过滤，如 `a > 5 AND b = 'abc'`。**需要在 Broker 开启** `enablePropertyFilter=true`（4.x 配置项，5.x 以具体版本为准），否则会报不支持。

## 四、高级特性

### 4.1 顺序消息

RocketMQ 只保证**分区顺序（局部有序）**，不保证全局顺序。实现要点：

- **生产端**：用 `MessageQueueSelector` 把同一业务键（如订单号）的消息发送到**同一个 MessageQueue**；
- **消费端**：使用 `MessageListenerOrderly`，对队列加锁，保证同一队列串行消费（会降低吞吐）。

```text
订单 1001 的消息 → Q0 → 顺序消费（创建 → 支付 → 发货）
订单 1002 的消息 → Q2 → 顺序消费
```

图解说明：

- 图里画的是「**不同订单之间并行、同一订单内部串行**」——RocketMQ 只保证这种分区顺序，不保证全局顺序。
- 实现的关键在生产端：`MessageQueueSelector` 用订单号取模选队列，保证同一订单的「创建 → 支付 → 发货」始终落在同一个队列。
- 消费端用 `MessageListenerOrderly` 对队列加锁，同一队列同一时刻只有一个线程在处理，代价是**吞吐下降**。
- 顺序与并发的取舍：想要顺序就得放弃单队列并发，所以队列数要多，靠「多队列并行 + 队列内有序」来兼顾。

注意：顺序消费失败会阻塞该队列，务必设置好重试与告警；一次消费卡住可能拖慢整个队列。

### 4.2 延迟消息（定时消息）

- **4.x**：支持**固定 18 个延迟级别**，不能任意指定：

  ```text
  1s 5s 10s 30s 1m 2m 3m 4m 5m 6m 7m 8m 9m 10m 20m 30m 1h 2h
  ```
  发送时设置 `message.setDelayTimeLevel(level)`（level 从 1 开始对应上表），`0` 表示不延迟。Broker 内部用内部 Topic `SCHEDULE_TOPIC_XXXX` 的 18 个队列 + 时间轮实现。

- **5.x**：支持**任意精度定时消息**（`setDeliverTime` 指定投递时间戳），并且改为基于时间轮的定时消息实现。**以具体版本为准。**

### 4.3 事务消息

RocketMQ 的事务消息实现的是**最终一致性**，核心是"半消息 + 回查"：

```text
Producer                    Broker                    本地业务
   │  1. 发送半消息(half)      │                          │
   │────────────────────────>│ （对消费者不可见）        │
   │<────────────────────────│ 2. 返回半消息发送成功      │
   │  3. 执行本地事务 ───────────────────────────────────>│
   │  4. commit / rollback   │                          │
   │────────────────────────>│ 5. 提交 → 消息对消费者可见；回滚 → 丢弃
   │                         │                          │
   │  6. 若长时间未收到结果，Broker 主动回查 Producer      │
   │<────────────────────────│                          │
   │  7. 查询本地事务状态并再次 commit/rollback           │
```

用时序图再看一遍「半消息 → 本地事务 → 提交/回滚 → 回查」这条链路：

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant DB as 本地业务库
    Note over P,B: 1. 先发半消息（消费者不可见）
    P->>B: 发送 half message
    B-->>P: 写入成功（存内部 Topic）
    Note over P,DB: 2. 执行本地事务
    P->>DB: 开启事务并执行业务
    alt 本地事务成功
        P->>B: commit
        B->>B: 半消息转正，对消费者可见
    else 本地事务失败
        P->>B: rollback
        B->>B: 丢弃半消息
    else Producer 崩溃/网络中断
        Note over B: 3. 超过回查间隔仍未收到结果
        B->>P: 主动回查 checkLocalTransaction
        P->>DB: 查询本地事务状态
        DB-->>P: 已提交 / 已回滚 / 未知
        P->>B: 再次 commit / rollback
        Note over B: 回查有次数上限，超过默认回滚
    end
```

图解说明：

- 顺序是**先发半消息、再做本地事务**，而不是反过来——这样即使本地事务执行到一半进程崩溃，Broker 手里也已经有了一条待确认的记录，可以靠回查收敛。
- 半消息存放在内部 Topic（`RMQ_SYS_TRANS_HALF_TOPIC`），对普通消费者不可见，所以下游不会读到「还没确定要不要执行」的消息。
- 回查是这套机制的兜底：Producer 实现了 `checkLocalTransaction` 后，Broker 会按间隔反复询问，直到得到明确答案或达到次数上限。
- 它保证的是**生产端本地事务与发消息的最终一致**，不保证消费端数据库与生产端数据库的强一致——消费端仍然要自己处理幂等与对账。

要点：

- 半消息对消费者**不可见**，存在内部 Topic `RMQ_SYS_TRANS_HALF_TOPIC`；
- Producer 需要实现 `TransactionListener`（`executeLocalTransaction` + `checkLocalTransaction`）；
- 回查次数有上限（4.x 默认 15 次，**以具体版本为准**），超过后默认回滚；
- 它解决的是"本地事务与发消息"的一致性，**不保证**消费端与生产端数据库之间的强一致。

### 4.4 重试与死信队列

- 集群消费模式下，消费失败（抛异常或返回 `RECONSUME_LATER`）消息进入**重试队列**，按递增延迟重新投递，**默认重试 16 次**（4.x，`messageDelayLevel` 复用 18 级延迟）；达到上限后进入**死信队列（Dead Letter Queue）**，Topic 名为 `%DLQ%<consumerGroup>`；
- 重试期间该消息**对同一消费组不可见**，不影响后续消息消费（并发消费模式下）；
- 死信消息需要人工或脚本处理（用 `%DLQ%` Topic 订阅，或 `mqadmin` 查看），不会自动消失；
- 顺序消费模式下失败会阻塞队列，行为与并发模式不同。

一条消息从「正常」到「重试」再到「死信」的状态流转：

```mermaid
stateDiagram-v2
    [*] --> 已投递: 消费者拉到消息
    已投递 --> 消费成功: 返回 CONSUME_SUCCESS
    已投递 --> 重试队列: 抛异常 / RECONSUME_LATER
    重试队列 --> 已投递: 按递增延迟重新投递
    重试队列 --> 死信队列: 重试次数达到上限
    消费成功 --> [*]: 位点提交，消息可被清理
    死信队列 --> 人工处理: 订阅 %DLQ%消费组 或 mqadmin 排查
    人工处理 --> [*]
```

图解说明：

- 只有**集群消费**才有这套服务端重试链路；广播模式下失败即失败，位点在本地、Broker 不管。
- 重试期间消息对同一消费组**不可见**，所以一条「毒消息」不会阻塞后续消息（并发消费模式下）；但顺序消费模式不同，失败会卡住整个队列。
- 重试延迟是递增的（复用 18 级延迟级别），目的是给下游恢复时间，避免无效的立即重试把下游打垮。
- 死信队列（`%DLQ%<consumerGroup>`）里的消息**不会自动消失**，必须人工或脚本处理，这是「不丢消息」的最后一道保险。

### 4.5 存储模型（Broker 内部）

RocketMQ 的存储是自研的，核心三个文件：

| 文件 | 内容 | 特点 |
| --- | --- | --- |
| **CommitLog** | 所有消息**顺序追加**写入的物理日志 | 顺序写，吞吐高；所有 Topic 共用 |
| **ConsumeQueue** | 逻辑队列索引：按 Topic+Queue 记录消息在 CommitLog 中的偏移量、大小、Tag 哈希 | 消费时先读它，体积小，可全部载入页缓存 |
| **IndexFile** | 按消息 key/时间戳建立的哈希索引 | 用于按 key 或时间范围查消息 |

```text
Producer ──顺序追加──> CommitLog（磁盘，顺序写）
                         │
                         ├─ 分发线程 ─> ConsumeQueue（TopicA-Q0: [offset,size,tagHash] ...）
                         └─ 分发线程 ─> IndexFile（key → offset）
Consumer ──读 ConsumeQueue → 按 offset 读 CommitLog──> 消息
```

图解说明：

- 写入路径只有一条：**所有 Topic 的消息都顺序追加到同一个 CommitLog**。顺序写盘比随机写快得多，这是吞吐高的物理基础。
- 读路径靠**异步分发**出来的索引：分发线程把 CommitLog 的位置信息整理成 ConsumeQueue（按 Topic+Queue 组织，体积小、可全量进页缓存）和 IndexFile（按 key/时间戳的哈希索引）。
- 消费时先读 ConsumeQueue 拿到 offset，再回 CommitLog 取消息体——「**顺序写 + 索引读**」的组合兼顾了写入吞吐与读取效率。
- 零拷贝（mmap 映射 ConsumeQueue、sendfile 搬运消息体）让数据尽量不经过用户态，进一步降低 CPU 与内存带宽开销。

关键优化：

- **零拷贝**：ConsumeQueue 靠 **mmap** 映射，消费读取靠 **sendfile**（内核态直接搬运），减少用户态/内核态拷贝；
- **刷盘策略**（`flushDiskType`）：`SYNC_FLUSH`（同步刷盘，返回前落盘，更安全、更慢）与 `ASYNC_FLUSH`（异步刷盘，性能好，宕机可能丢少量消息）；
- **主从同步**（`brokerRole`）：`SYNC_MASTER`（同步复制，Master 与 Slave 都写成功才返回，**强一致、不丢消息**）与 `ASYNC_MASTER`（异步复制，性能高，Master 宕机可能丢消息）；
- **Dledger**（4.5+ 起可选）：基于 Raft 实现主从选举与数据强一致同步，用 `enableDLegerCommitLog` 开启（配置项与可用版本以官方文档为准）。

## 五、部署形态与高可用

```mermaid
flowchart TD
    A["要部署 RocketMQ"] --> B{用途是什么?}
    B -->|本地开发 / 功能验证| C["单 Master<br/>无 Slave，最省资源"]
    B -->|测试环境 / 允许短暂不可用| D["多 Master 无 Slave<br/>单机故障只影响部分队列"]
    B -->|生产环境| E["多 Master 多 Slave<br/>每个 Master 配一个 Slave"]
    C --> C1["机器挂了消息不可访问<br/>生产不可用"]
    D --> D1["宕机期间该 Broker 队列不可用<br/>是否丢数据取决于刷盘策略"]
    E --> F{能容忍丢消息吗?}
    F -->|不能| G["SYNC_MASTER 同步复制<br/>强一致，RT 略高"]
    F -->|能| H["ASYNC_MASTER 异步复制<br/>性能好，Master 宕机可能丢"]
    G --> I["需要自动选主?<br/>考虑 Dledger / Raft 方案"]
    H --> I
```

图解说明：

- 三种形态是一条「可用性与成本」的递进线：单 Master 最便宜但没有任何容错；多 Master 靠队列打散降低爆炸半径；多主多从才是生产形态。
- 图中最后一次分叉是**一致性与性能**的取舍：`SYNC_MASTER` 要主备都写成功才返回，代价是 RT；`ASYNC_MASTER` 快但 Master 宕机会丢未同步的数据。
- 无论哪种形态，**NameServer 都要至少两台**——它无状态、互不通信，但客户端只连其中一台，单台就是单点。
- 4.x 普通主从模式下 **Slave 不会自动升主**，所以「多主多从」不等于「自动高可用」，切换流程与告警要提前设计。

### 5.1 单 Master

只有一台 Master，无 Slave。开发测试可用，生产**不可用**——机器挂了消息就不可访问。

### 5.2 多 Master（无 Slave）

多台 Master，Topic 队列分散。优点：单台挂了不影响整个集群（该 Broker 上的队列暂时不可用），无同步延迟。缺点：宕机期间该 Broker 上的消息无法消费，且刷盘策略决定是否丢数据。

### 5.3 多 Master 多 Slave（常见生产形态）

- **同步复制（SYNC_MASTER）**：主备都写成功才返回客户端，数据不丢，但 RT 略高、有主备同时故障的极端风险；
- **异步复制（ASYNC_MASTER）**：性能好，Master 宕机可能丢失未同步数据。

典型部署：

```text
Broker-a(M) ──> Broker-a(S)
Broker-b(M) ──> Broker-b(S)
Broker-c(M) ──> Broker-c(S)
NameServer × 2~3（无状态，可与 Broker 同机，也可独立部署）
```

要点：Slave 只读（不可写），但可以**读**（`brokerId` 非 0 的节点支持从节点读，需客户端配置）；Master 宕机后 Slave 不会自动升主（4.x 普通主从模式下），需要人工或用 Dledger/Raft 方案。

### 5.4 5.x 的变化

RocketMQ 5.x 引入了 **Proxy 模式**：客户端先连 Proxy，Proxy 再访问 Broker，屏蔽了 NameServer 与 Broker 的拓扑差异；同时把 Topic 的消息类型（普通、顺序、延迟、事务）作为 Topic 属性固化下来，并把 API 简化为 `SimpleConsumer`/`OrderConsumer` 等。5.x 的部署形态、配置项与客户端 API 与 4.x 有较大差异，**升级或新建时请以对应版本的官方文档为准**。

## 六、与常见消息中间件对比

下表是行业普遍认知的概括，**具体能力随版本演进，请以各自官方文档为准**：

| 维度 | RocketMQ | Kafka | RabbitMQ |
| --- | --- | --- | --- |
| 注册中心 | NameServer（自研，无状态） | ZooKeeper（老版本）/ KRaft（新版本） | 无（Erlang 分布式） |
| 消息模型 | Topic + MessageQueue，Pub/Sub | Topic + Partition，Pub/Sub | Exchange + Queue，路由灵活 |
| 事务消息 | 支持（半消息 + 回查） | 支持（Producer 事务，较弱语义） | 不支持 |
| 延迟消息 | 4.x 固定 18 级；5.x 任意时间 | 原生不支持（需外部组件） | 支持（延迟交换机插件） |
| 顺序消息 | 分区顺序（队列级） | 分区内有序 | 单队列有序 |
| 消息过滤 | Tag / SQL92（Broker 端） | 需消费端处理 | Routing Key / Headers |
| 适用场景 | 业务事务、延迟、顺序、事务型消息 | 海量日志、流式数据、埋点 | 复杂路由、低吞吐业务解耦 |

选型提示：日志/大数据流处理优先 Kafka；需要事务消息、延迟消息、Broker 端过滤、业务语义（重试/死信）优先 RocketMQ；路由规则复杂、规模不大优先 RabbitMQ。

## 七、典型示例

### 7.1 生产者（4.x 客户端 API）

依赖（Maven，版本以实际为准）：

```xml
<dependency>
    <groupId>org.apache.rocketmq</groupId>
    <artifactId>rocketmq-client</artifactId>
    <version>4.9.x</version>
</dependency>
```

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.client.producer.SendResult;
import org.apache.rocketmq.common.message.Message;

public class ProducerDemo {
    public static void main(String[] args) throws Exception {
        // 生产组名：同组实例行为一致，事务消息回查也按组寻址
        DefaultMQProducer producer = new DefaultMQProducer("order_producer_group");
        // NameServer 地址，多个用分号分隔
        producer.setNamesrvAddr("127.0.0.1:9876");
        producer.start();   // 启动：拉取路由、初始化线程池

        for (int i = 0; i < 10; i++) {
            String body = "order message " + i;
            // 参数：Topic、Tag、消息唯一 Key（便于按 key 查询与排查）、消息体
            Message msg = new Message("ORDER_TOPIC", "TagA", "order_" + i, body.getBytes("UTF-8"));
            // 可选：自定义属性，供 SQL92 过滤
            msg.putUserProperty("orderAmount", String.valueOf(i * 100));

            SendResult result = producer.send(msg);   // 同步发送
            System.out.printf("%s%n", result);
        }

        producer.shutdown();   // 优雅关闭
    }
}
```

输出示例：

```text
SendResult [sendStatus=SEND_OK, msgId=7F0000013E5C18B4AAC26B3F00000000, offsetMsgId=C0A8010A00002A9F0000000000000000, messageQueue=MessageQueue [topic=ORDER_TOPIC, brokerName=broker-a, queueId=0], queueOffset=0]
```

关键字段说明：

- `sendStatus`：发送结果。`SEND_OK` 表示已写入 Broker（含刷盘/同步策略的结果）；也可能是 `FLUSH_DISK_TIMEOUT`（刷盘超时）、`FLUSH_SLAVE_TIMEOUT`（主从同步超时）、`SLAVE_NOT_AVAILABLE`（从节点不可用）；
- `msgId`：全局唯一消息 ID（客户端生成）；
- `offsetMsgId`：Broker 侧物理位置（IP + CommitLog 偏移）；
- `queueOffset`：在该 MessageQueue 中的逻辑位点。

异步发送与单向发送：

```java
// 异步发送：注册回调，不阻塞当前线程
producer.send(msg, new SendCallback() {
    @Override public void onSuccess(SendResult sendResult) { System.out.println("ok: " + sendResult.getMsgId()); }
    @Override public void onException(Throwable e)            { e.printStackTrace(); }
});

// 单向发送（oneway）：不等结果、不保证可靠，用于日志等可丢场景
producer.sendOneway(msg);
```

顺序发送（同一订单进同一队列）：

```java
producer.send(msg, new MessageQueueSelector() {
    @Override
    public MessageQueue select(List<MessageQueue> mqs, Message msg, Object arg) {
        long orderId = (Long) arg;              // 业务键
        return mqs.get((int) (orderId % mqs.size()));
    }
}, orderId);
```

### 7.2 消费者（4.x 集群并发消费）

```java
import org.apache.rocketmq.client.consumer.DefaultMQPushConsumer;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerConcurrently;
import org.apache.rocketmq.common.consumer.ConsumeFromWhere;
import org.apache.rocketmq.common.message.MessageExt;

import java.util.List;

public class ConsumerDemo {
    public static void main(String[] args) throws Exception {
        DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("order_consumer_group");
        consumer.setNamesrvAddr("127.0.0.1:9876");
        // 从哪开始消费：FIRST_OFFSET 从最早消息开始（注意会重放历史数据）
        consumer.setConsumeFromWhere(ConsumeFromWhere.CONSUME_FROM_FIRST_OFFSET);
        consumer.setConsumeThreadMin(5);
        consumer.setConsumeThreadMax(20);

        // 订阅 Topic，并按 Tag 过滤（"*" 表示不过滤）
        consumer.subscribe("ORDER_TOPIC", "TagA || TagB");

        consumer.registerMessageListener(new MessageListenerConcurrently() {
            @Override
            public ConsumeConcurrentlyStatus consumeMessage(List<MessageExt> msgs,
                                                           ConsumeConcurrentlyContext context) {
                for (MessageExt msg : msgs) {
                    System.out.printf("收到: topic=%s tag=%s key=%s body=%s%n",
                            msg.getTopic(), msg.getTags(), msg.getKeys(),
                            new String(msg.getBody()));
                }
                // CONSUME_SUCCESS：确认成功；RECONSUME_LATER：稍后重试
                return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
            }
        });

        consumer.start();
        System.out.println("consumer started");
        // 常驻进程
    }
}
```

输出示例：

```text
consumer started
收到: topic=ORDER_TOPIC tag=TagA key=order_0 body=order message 0
收到: topic=ORDER_TOPIC tag=TagA key=order_1 body=order message 1
```

要点：

- 监听器**返回 `RECONSUME_LATER` 或抛异常**才会触发重试；
- `ConsumeFromWhere` 只对**该消费组第一次启动**（无位点记录）生效，之后按已提交位点继续；
- 广播模式：`consumer.setMessageModel(MessageModel.BROADCASTING)`；
- 顺序消费：改用 `MessageListenerOrderly`（返回 `ConsumeOrderlyStatus`）。

### 7.3 运维命令（mqadmin）

```bash
# 进入 bin 目录
cd /opt/rocketmq/bin

# 查看集群
sh mqadmin clusterList -n 127.0.0.1:9876

# 查看 Topic 列表与详情
sh mqadmin topicList -n 127.0.0.1:9876
sh mqadmin topicRoute -n 127.0.0.1:9876 -t ORDER_TOPIC
sh mqadmin topicStatus -n 127.0.0.1:9876 -t ORDER_TOPIC

# 消费进度与堆积（排查消息堆积最常用）
sh mqadmin consumerProgress -n 127.0.0.1:9876
sh mqadmin consumerStatus -n 127.0.0.1:9876 -g order_consumer_group

# Broker 状态
sh mqadmin brokerStatus -n 127.0.0.1:9876 -b 127.0.0.1:10911

# 查看与重置消费位点
sh mqadmin resetOffsetByTime -n 127.0.0.1:9876 -g order_consumer_group -t ORDER_TOPIC -s <时间戳>
```

输出说明：`consumerProgress` 的 `Diff` 列即**消息堆积量**，`Total` 为消息总量，`Consumed` 为已消费量。堆积持续增长就说明消费能力不足（消费逻辑慢、消费者实例太少、或队列数不够）。

**重置位点要极其谨慎**：会把已消费的消息重新投递（造成重复处理），务必先停止消费者并评估幂等能力。

## 八、常见问题与注意事项

1. **消息重复消费**：RocketMQ 保证的是**至少一次（at-least-once）**投递，不保证精确一次。生产者重试、Broker 主从切换、消费者位点未及时提交都会导致重复。**消费端必须做幂等**（按业务唯一键去重、状态机、乐观锁）。
2. **消息堆积**：先看 `consumerProgress` 的 Diff；再判断是消费慢（优化逻辑、增加线程/实例）还是队列数不足（扩 Topic 队列数后新队列才被分配，历史堆积仍在旧队列）。严重堆积时可用 `mqadmin resetOffsetByTime` 跳过历史消息（会丢数据，需业务确认）。
3. **消费者实例数 > 队列数**：多出来的实例拿不到队列，等于浪费。扩容消费者前先确认 Topic 队列数。
4. **顺序消费会阻塞**：某条消息消费失败会卡住整个队列。要设置合理的重试次数与告警，避免"一条毒消息拖垮一个队列"。
5. **广播模式没有服务端重试与死信**：失败要自己处理，位点在本地，重启可能重放。
6. **延迟级别 4.x 只有 18 级**：需要任意时间请用 5.x 或自己实现延迟（业务侧调度 + 定时任务）。
7. **SQL92 过滤需 Broker 开启 `enablePropertyFilter`**：客户端用 SQL 订阅但 Broker 未开启会直接报错。
8. **NameServer 至少两台**：单台挂掉会丢路由。客户端只连一台 NameServer，所以要配多个地址（分号分隔）。
9. **同步刷盘/同步复制的性能代价**：强一致要付出 RT 代价，生产上要按业务对丢消息的容忍度选择。
10. **Slave 不能自动升主（4.x 普通主从）**：Master 宕机需要人工介入或使用 Dledger/Raft 方案；架构设计时要考虑切换流程与告警。
11. **自动创建 Topic（`autoCreateTopicEnable`）不要在生产开启**：会导致 Topic 队列数、权限不可控。生产应关闭并用 `mqadmin updateTopic` 预先建好。
12. **客户端版本与服务端版本要匹配**：4.x 与 5.x 的客户端 API、部署形态差别大，混用可能出现协议或行为差异，**以官方兼容说明为准**。
13. **消息大小限制**：默认单条消息上限较小（4.x 默认约 4 MB，由 `maxMessageSize` 控制），大对象应拆分或改用对象存储。

## 九、小结

- RocketMQ 是阿里开源、Apache 顶级项目的分布式消息中间件，核心角色是 **Producer、Consumer、NameServer、Broker**，按 **Topic → MessageQueue** 组织消息。
- **NameServer 无状态**（AP 型注册中心，客户端定时拉路由），Broker 采用**主从架构**；生产推荐多 Master 多 Slave + 多 NameServer。
- 消费有**集群消费**（默认，分担队列、有重试与死信）与**广播消费**（每实例全量、无服务端重试）；"Push"底层是长轮询拉取。
- 高级特性：**顺序消息**（分区顺序，靠同一队列 + Orderly 监听器）、**延迟消息**（4.x 固定 18 级，5.x 任意时间）、**事务消息**（半消息 + 回查，最终一致）、**Tag/SQL92 过滤**、**重试与死信队列**（默认重试 16 次后进 `%DLQ%`）。
- 存储靠 **CommitLog（顺序写）+ ConsumeQueue（逻辑索引）+ IndexFile（key 索引）**，配合 mmap/sendfile 零拷贝；可用**同步/异步刷盘**与**同步/异步复制**在性能与一致性间权衡。
- 关键工程实践：**消费端必须幂等**（至少一次投递）、**队列数决定消费并发上限**、**堆积靠 `mqadmin consumerProgress` 监控**、**生产关闭自动创建 Topic**、**重置位点务必谨慎**。
- 4.x 与 5.x 差异较大（Proxy 模式、Topic 类型、SimpleConsumer、任意定时消息），**升级与新建系统请以对应版本的官方文档为准**。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-introduction-2.md)
- [elasticsearch-介绍](elasticsearch-introduction.md)
- [elasticsearch-安装](elasticsearch-install.md)
- [mongodb-介绍](mongodb-introduction.md)
- [mongodb-安装](mongodb-install.md)
