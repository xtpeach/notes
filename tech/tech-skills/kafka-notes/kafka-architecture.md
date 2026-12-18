---
title: Kafka基础架构
notebook: 专业技能
section: Kafka
source: OneNote 本地全文索引导出
---

# Kafka基础架构

> **一句话**：Kafka 就是一段段「能分区、能复制、能按 offset 反复读」的追加写日志——生产端往里追加，消费端按位移拉取，所有扩展能力都是分区、副本、消费者组这三个维度叠出来的。

Kafka基础架构

## 一、背景与整体视图

Kafka 的架构可以用一句话概括：**生产者（Producer）把消息写入 Broker 上的 Topic 分区（Partition），消费者（Consumer）以消费者组（Consumer Group）的形式从分区中按顺序拉取（pull）消息，消息在磁盘上以追加写（append-only）的日志形式保存，并按保留策略或位移提交进度被清理。**

与传统的消息队列（ActiveMQ、RabbitMQ）相比，Kafka 的架构设计有三个鲜明取向：

1. **面向磁盘而非内存**：消息落盘后由操作系统页缓存（Page Cache）负责读写加速，Kafka 自身不做业务级别的缓存，这使它能在廉价机器上承载海量堆积。
2. **面向顺序写与批量**：分区内消息严格有序，生产端攒批（batch）压缩后一次发送，消费端一次拉一批，整体吞吐优先于单条延迟。
3. **面向分区横向扩展**：Topic 的读写能力、存储能力都随分区数线性扩展；同一分区只能被组内一个消费者消费，所以"扩展消费能力"等价于"增加分区 + 增加消费者"。

下面按"集群—主题—分区—副本—生产者—消费者—元数据管理"逐层展开。

### 1.1 全景关系图

```mermaid
flowchart TB
    subgraph P[生产者侧]
        P1[Producer 1]
        P2[Producer 2]
    end
    subgraph C[消费者侧]
        G1["Consumer Group A<br/>订单系统"]
        G2["Consumer Group B<br/>积分系统"]
    end
    subgraph K[Kafka 集群]
        B1[Broker 1]
        B2[Broker 2]
        B3[Broker 3]
        B1 --- T[Topic: order-events]
        B2 --- T
        B3 --- T
        T --> PA[Partition 0<br/>Leader: B1]
        T --> PB[Partition 1<br/>Leader: B2]
        T --> PC[Partition 2<br/>Leader: B3]
    end
    P1 --> PA
    P2 --> PB
    P1 --> PC
    PA --> G1
    PB --> G1
    PC --> G2
    PA --> G2
    PB --> G2
```

图解说明：

- Topic 是逻辑名，物理上被切成若干 Partition，Partition 才是真正落盘、真正并行的单位。
- 一个 Partition 在同一时刻只被某个消费者组里的一个消费者消费，所以**组内是分摊、组间是广播**。
- 消费者组 A 只分到 P0/P1，说明它只有两个成员在干活——想提升消费能力要么加消费者、要么加分区。
- 生产者不关心某个分区在哪台 Broker，它只从元数据里拿到「该分区的 Leader 是谁」，然后直连。

### 1.2 分区、副本、位移的三层坐标

```text
Topic（逻辑）
 └── Partition 0（物理目录 order-events-0）
      ├── 副本链：Leader(Broker1) ──同步──> Follower(Broker2)、Follower(Broker3)
      └── 日志内容（offset 单调递增，箭头为追加写方向）
          0 ── 1 ── 2 ── 3 ── 4 ── 5 ── 6 ── 7  ← LEO = 8（下一条待写入）
                              ▲           ▲
                              │           └── HW = 7（消费者只能读到 7 之前）
                              └── Consumer Group 提交的 offset = 3（下次从 3 读）
          └────────── 已提交区 ──────────┘└─ 未提交区（Follower 还没追上）
```

图解说明：

- 一条消息有三个坐标：**哪个 Topic、哪个 Partition、哪个 offset**，三者合起来才能唯一定位。
- LEO 是「写到哪里了」，HW 是「同步到哪里了」，消费者只看得到 HW 之前的数据——这就是「已提交」的定义。
- 消费位移（Consumer Offset）与日志偏移量（Log Offset）是两回事：前者存在 `__consumer_offsets`，后者是消息在分区里的位置。
- LAG = LEO − 已提交 offset，就是图中「待消费区」的长度，是积压的唯一度量。

## 二、集群层：Broker 与 Controller

### 2.1 Broker

**Broker** 是 Kafka 的服务进程，一台机器通常部署一个 Broker 实例，多个 Broker 共同组成集群。每个 Broker 负责：

- 承载若干 Topic 的若干分区（Leader 或 Follower 副本）；
- 处理来自 Producer 的写入请求（Append to log）；
- 处理来自 Consumer 的拉取请求（Fetch）；
- 执行日志分段（Log Segment）滚动、过期清理、压缩（compaction）；
- 参与副本同步、Leader 选举与集群元数据的传播。

Broker 的身份由 `broker.id` 决定（集群内唯一）。日常运维中，我们用命令行查看集群里有哪些 Broker：

```bash
# 查看集群 Broker 列表（需指定 bootstrap-server，不能再用 --zookeeper）
kafka-broker-api-versions.sh --bootstrap-server localhost:9092

# 查看 Topic 详情，输出中会显示每个分区的 Leader、Replicas、Isr
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic order-events
```

`--describe` 的典型输出形如：

```text
Topic: order-events	PartitionCount: 3	ReplicationFactor: 3
	Topic: order-events	Partition: 0	Leader: 1	Replicas: 1,2,3	Isr: 1,2,3
	Topic: order-events	Partition: 1	Leader: 2	Replicas: 2,3,1	Isr: 2,3,1
	Topic: order-events	Partition: 2	Leader: 3	Replicas: 3,1,2	Isr: 3,1,2
```

含义是：该 Topic 有 3 个分区、3 个副本；分区 0 的 Leader 是 Broker 1，副本分布在 1/2/3 三台机器上，**ISR**（In-Sync Replicas，同步副本集合）目前是全部三个副本，说明三台都跟得上。

### 2.2 Controller

集群中任意时刻只有**一个** Broker 充当 **Controller**（控制器）。它不是独立组件，而是由某个 Broker 兼任的职责，负责：

- 分区 Leader 的选举与切换（某分区 Leader 宕机时从 ISR 中挑一个 Follower 提升）；
- 分区副本的重新分配（扩缩容、`kafka-reassign-partitions.sh` 后台执行）；
- Topic 的创建、删除、分区扩容等元数据变更；
- 触发 Preferred Leader Election（优先副本选举）以恢复负载均衡。

早期版本中 Controller 的选举依赖 ZooKeeper 的临时节点 + Watch；较新的版本引入 **KRaft** 模式（Kafka Raft），用内置的 Raft 共识协议管理元数据，不再需要外部 ZooKeeper。两者在架构上的差别是：ZooKeeper 模式下元数据存在 ZK，Controller 挂掉要重新选主并从 ZK 全量加载元数据，集群规模大时恢复偏慢；KRaft 模式下元数据以内部 Topic `__cluster_metadata` 的形式由 Raft 组持久化，选主更快、元数据一致性由 Raft 保证。**是否支持 KRaft、KRaft 在各版本中的成熟度，以具体版本为准**（生产上升级前务必阅读对应版本的官方文档）。

查看当前 Controller：

```bash
# ZooKeeper 模式
kafka-run-class.sh kafka.tools.ZooKeeperMainWrapper ...   # 较老方式，实际多用下面的命令
kafka-metadata-quorum.sh --bootstrap-server localhost:9092 describe --status
```

后者在 KRaft 模式下可以输出当前的 quorum 状态（Leader 是谁、有哪些 Voter）。

### 2.3 元数据管理：ZooKeeper 模式 vs KRaft 模式

```mermaid
flowchart LR
    subgraph ZK["ZooKeeper 模式（传统）"]
        Z1[Broker 1] --> ZC[(ZooKeeper 集群)]
        Z2[Broker 2<br/>兼任 Controller] --> ZC
        Z3[Broker 3] --> ZC
        ZC -->|临时节点 + Watch| Z2
    end
    subgraph KR["KRaft 模式（较新）"]
        K1[Broker 1] --> KM[内部 Topic<br/>__cluster_metadata]
        K2[Broker 2<br/>Controller = Raft Leader] --> KM
        K3[Broker 3] --> KM
    end
    ZK -.->|架构演进| KR
```

图解说明：

- ZK 模式下元数据在外部 ZooKeeper，Controller 由某个 Broker 兼任；Controller 挂掉要重新选主并**从 ZK 全量加载元数据**，集群规模大时恢复偏慢。
- KRaft 模式把元数据变成内部日志 `__cluster_metadata`，由内置 Raft 组复制与选主，不再依赖外部组件。
- 两种模式下「同一时刻只有一个 Controller」这条不变——**分区 Leader 选举只能有一个决策者**，否则会出现双主写入。
- 升级路径：是否支持 KRaft、KRaft 在各版本的成熟度差异较大，升级前务必读对应版本的官方文档。

## 三、主题层：Topic 与 Partition

### 3.1 Topic

**Topic** 是消息的逻辑分类，相当于数据库里的"表"或传统 MQ 里的"队列名"。业务上通常一个业务事件流对应一个 Topic，例如 `order-events`、`user-behavior`、`payment-result`。

Topic 是逻辑概念，物理上它被切分为若干 **Partition**。创建 Topic 时必须指定分区数与副本数：

```bash
# 创建 3 分区、2 副本的 Topic
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic order-events \
  --partitions 3 --replication-factor 2

# 调整分区数（只能增加，不能减少）
kafka-topics.sh --bootstrap-server localhost:9092 \
  --alter --topic order-events --partitions 6
```

> 注意：分区数只能增加不能减少，因为分区减少意味着要丢弃或迁移已写入的数据，Kafka 不提供这一能力。分区数一旦改变，**按 key 的路由结果就会变化**，依赖"同 key 同分区"做顺序保证的业务要特别小心。

### 3.2 Partition

**Partition** 是 Kafka 并行能力与顺序能力的共同基础：

- **顺序性**：消息在分区内严格按写入顺序排列，每条消息都有唯一的、单调递增的 **offset**（位移）。因此"全局有序"做不到，Kafka 只保证**分区内有序**。
- **并行性**：不同分区可以由不同 Broker、不同线程并发读写，吞吐随分区数线性增长。
- **路由**：Producer 决定消息落到哪个分区。默认策略是：有 key 时对 key 做哈希（murmur2）后对分区数取模；无 key 时采用粘性分区（Sticky Partitioner，批次内尽量集中以提升批量效率）。

### 3.3 Offset

offset 是消息在分区内的序号，从 0 开始递增。Kafka 的 offset 有两套含义，容易混淆：

- **日志偏移量（Log Offset / LEOM）**：下一条待写入消息的 offset，即分区日志的末端；
- **消费位移（Consumer Offset）**：消费者组在某个分区上消费到了哪里，存放在内部 Topic `__consumer_offsets` 中。

查看消费进度：

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group order-consumer

# 输出列：GROUP TOPIC PARTITION CURRENT-OFFSET LOG-END-OFFSET LAG
```

`LAG = LOG-END-OFFSET - CURRENT-OFFSET`，是衡量消费积压的核心指标。

### 3.4 消息的物理结构：Segment

一个分区在磁盘上是一个目录，目录名形如 `order-events-0`，内部由若干**日志分段（Log Segment）**组成：

```text
order-events-0/
├── 00000000000000000000.log     # 消息数据
├── 00000000000000000000.index   # 稀疏索引：offset -> 物理位置
├── 00000000000000000000.timeindex# 时间索引：时间戳 -> offset
├── 00000000000000000123.log     # 下一个分段，文件名是该分段第一条消息的 offset
└── leader-epoch-checkpoint
```

- `.log` 存消息本体，顺序追加；
- `.index` 是**稀疏索引**，不为每条消息建索引，而是每隔若干字节建一条，查找时先在 index 里二分定位到大致位置，再顺序扫描 `.log`；
- `.timeindex` 支持按时间戳定位（`--offset-by-timestamp`、按时间重置消费位点）；
- 分段滚动的触发条件由 `log.segment.bytes`（默认 1GB）和 `log.roll.ms`/`log.roll.hours` 决定；
- 删除时以 Segment 为最小单位，所以一条消息的实际存活时间会略长于保留期。

这种"分段 + 稀疏索引 + 顺序写"的结构，使 Kafka 的写入接近磁盘顺序写性能，读取时依赖操作系统 Page Cache 命中，磁盘读通常只在缓存未命中时发生。

## 四、副本层：Replication、Leader/Follower 与 ISR

### 4.1 副本

每个分区可以配置多个副本（`replication-factor`），同一时刻只有一个副本是 **Leader**，其余为 **Follower**。副本的分布遵循"尽量分散到不同 Broker"，以避免单机故障造成不可用。

- **读写都走 Leader**：Producer 只向 Leader 写，Consumer 只从 Leader 读（Follower 只做同步，不对外提供读）；
- **Follower 主动拉取**：Follower 不断向 Leader 发送 Fetch 请求拉取新消息，与 Producer 的 push 模型相反，这种 pull 设计让同步速度由 Follower 自己控制，避免被 Leader 压垮。

### 4.2 ISR 与同步机制

**ISR（In-Sync Replicas）** 是"当前与 Leader 保持同步的副本集合"。Follower 落后的判定条件与两个配置有关：

- `replica.lag.time.max.ms`：Follower 超过该时间没有跟上（未发送 fetch 或落后的 offset 追不上），就被移出 ISR；
- 早期版本还有 `replica.lag.max.messages`（按条数判定），后来被移除，因为条数阈值在批量场景下极易误判。

Kafka 维护两个关键偏移量：

- **LEO（Log End Offset）**：每个副本各自日志的末端；
- **HW（High Watermark，高水位）**：所有 ISR 副本都已同步到的最小 LEO。**消费者只能读到 HW 之前的数据**，这是 Kafka 承诺"已提交消息不丢失"的基础。

```text
            Leader 日志        Follower-2 日志     Follower-3 日志（落后）
            ┌─┬─┬─┬─┬─┬─┐    ┌─┬─┬─┬─┬─┬─┐    ┌─┬─┬─┬─┐
消息 offset │0│1│2│3│4│5│    │0│1│2│3│4│5│    │0│1│2│3│
            └─┴─┴─┴─┴─┴─┘    └─┴─┴─┴─┴─┴─┘    └─┴─┴─┴─┘
LEO             = 6               = 6               = 4
                         └─────── min(6,6,4) = 4 ───────┘
HW（可读边界）   = 4  →  消费者只能读到 offset 0..3

   ▲ offset 4、5 已写入 Leader，但 Follower-3 还没追上
     → 这两条对消费者不可见，Leader 此刻宕机也不会造成"已读数据丢失"
     → 若 Follower-3 长时间追不上（超过 replica.lag.time.max.ms），被移出 ISR
```

图解说明：

- HW 取的是 **所有 ISR 副本 LEO 的最小值**，落后副本会把可读边界往下拉。
- 图中 Follower-3 只到 offset 3，所以 HW=4，消费者看不到 4 和 5——即使 Leader 已经把它们写进本地日志。
- 这条规则正是「已提交消息不丢」的物理保障：能被消费者读到的消息，必然已被多数副本持有。
- 副本落后时先被移出 ISR（不影响可用性，只影响 HW 推进速度），追上后重新加入。

### 4.2.1 写入与确认流程（acks 的差别）

```mermaid
sequenceDiagram
    participant P as Producer
    participant L as Leader 副本
    participant F as Follower 副本
    participant C as Consumer
    P->>L: Produce(batch, acks=1)
    L->>L: 追加写本地 .log，更新 LEO
    L-->>P: ACK（acks=1：写到 Leader 即返回）
    F->>L: Fetch（主动拉取，非 Leader 推送）
    L-->>F: 返回新消息
    F->>F: 写入本地，更新自己的 LEO
    L->>L: 推进 HW = min(各 ISR 的 LEO)
    P->>L: Produce(batch, acks=all)
    L->>L: 追加写
    L-->>F: 等待 ISR 全部确认
    F-->>L: 已同步
    L-->>P: ACK（acks=all：ISR 全确认才返回）
    C->>L: Fetch(from HW)
    L-->>C: 返回 HW 之前的数据
```

图解说明：

- `acks=1` 在「Leader 写完本地日志」时就返回，Follower 还没跟上——此刻 Leader 宕机就丢数据。
- `acks=all` 要等 ISR 全部确认，代价是延迟更高，但配合 `min.insync.replicas` 才能真正保证不丢。
- Follower 是**主动 Fetch** 的（与生产者 push 相反），同步节奏由 Follower 自己控制，避免被 Leader 压垮。
- 消费者只能 Fetch 到 HW 之前的数据，所以「读到的消息」天然等于「已提交的消息」。

### 4.3 acks 与数据可靠性

Producer 的 `acks` 参数直接决定可靠性与吞吐的取舍：

| acks 取值 | 含义 | 风险 |
| --- | --- | --- |
| `0` | 不等待 Broker 确认即认为成功 | 丢消息风险最高，吞吐最高 |
| `1` | Leader 写入本地日志后即确认 | Leader 立刻宕机且 Follower 未同步时会丢数据 |
| `all`（`-1`） | 所有 ISR 副本确认后才算成功 | 可靠性最高，配合 `min.insync.replicas` 生效 |

`acks=all` 必须配合 `min.insync.replicas`（Topic 级或 Broker 级）才有意义：例如副本数 3、`min.insync.replicas=2`，则至少要有 2 个同步副本确认才算成功；否则 Kafka 会抛出 `NotEnoughReplicasException`。常见的生产组合是 **副本数 3 + min.insync.replicas=2 + acks=all**，可容忍单台 Broker 故障而不丢数据。

### 4.4 副本失效与恢复

- Leader 宕机：Controller 从 ISR 中选出一个 Follower 提升为新 Leader，旧 Leader 恢复后作为 Follower 追日志，追上后重新进入 ISR；
- Follower 落后太多：被移出 ISR，追上后重新加入；
- 若 ISR 全部不可用且 `unclean.leader.election.enable=false`（默认），分区会保持不可写直到 Leader 恢复——这是"宁可不可用也不丢数据"的取舍；若设为 true，则允许从非同步副本中选主，可用性提高但可能丢数据。

## 五、生产者层

Producer 是消息的写入端，核心流程为：**序列化（Serializer）→ 分区选择（Partitioner）→ 攒批（RecordAccumulator）→ 发送线程（Sender）批量压缩并发出→ Broker 响应 → 回调/重试**。

关键配置：

| 参数 | 作用 | 常见取值/说明 |
| --- | --- | --- |
| `bootstrap.servers` | Broker 地址列表 | 只需部分节点，客户端会自动发现全量元数据 |
| `key.serializer` / `value.serializer` | 序列化器 | `StringSerializer`、`ByteArraySerializer`、自定义 |
| `acks` | 确认级别 | 0 / 1 / all |
| `retries` | 重试次数 | 配合 `delivery.timeout.ms` 使用 |
| `enable.idempotence` | 幂等生产者 | 开启后避免重试造成重复写入 |
| `max.in.flight.requests.per.connection` | 单连接未确认请求数 | 幂等 + 有序时一般保持 ≤5 |
| `linger.ms` / `batch.size` | 攒批等待时间与批次大小 | 调大可提升吞吐、增加延迟 |
| `compression.type` | 压缩算法 | none / gzip / snappy / lz4 / zstd |
| `buffer.memory` | 客户端缓冲大小 | 满了会阻塞 `send()` |

Java 侧最小示例：

```java
Properties props = new Properties();
props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
props.put(ProducerConfig.ACKS_CONFIG, "all");
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");

try (Producer<String, String> producer = new KafkaProducer<>(props)) {
    ProducerRecord<String, String> record =
        new ProducerRecord<>("order-events", "order-1001", "{\"status\":\"created\"}");
    // 异步发送，回调中处理结果
    producer.send(record, (metadata, exception) -> {
        if (exception != null) {
            // 记录失败日志或写入重试/死信 Topic
            exception.printStackTrace();
        } else {
            System.out.printf("写入成功 topic=%s partition=%d offset=%d%n",
                metadata.topic(), metadata.partition(), metadata.offset());
        }
    });
    producer.flush(); // 确保缓冲区的消息全部发出
}
```

**幂等与事务**：`enable.idempotence=true` 时，Broker 端通过 Producer ID + 分区内序号去重，保证"重试不产生重复消息"；在此基础上再开启事务（`transactional.id`），可以实现跨分区、跨 Topic 的"读-改-写"原子性（`sendOffsetsToTransaction` 把消费位移也纳入事务），这正是"恰好一次（Exactly Once）"语义的实现方式。注意 EOS 会带来额外的开销与性能损耗，且要求消费端也配置 `isolation.level=read_committed`。

## 六、消费者层

### 6.1 消费者组与订阅分配

Consumer 以**组**为单位工作：同一组内，一个分区只会被一个消费者消费；不同组之间互不影响，各自维护自己的消费位移。因此：

- **同一组扩容** → 提高并行度（上限是分区数，多出的消费者会空闲）；
- **不同组** → 实现广播/多业务方独立消费。

分区分配策略由 `partition.assignment.strategy` 决定，常见内置实现：

- **Range**：按 Topic 逐个分配，容易在多 Topic 场景下倾斜；
- **RoundRobin**：所有分区轮询分配，更均衡；
- **Sticky**：尽量保持上一次分配结果，减少再均衡时的分区迁移；
- **CooperativeSticky**：增量式再均衡（Incremental Cooperative Rebalancing），避免"全局停止—重新分配"的停顿，是较新版本中推荐的默认方向。

### 6.2 再均衡（Rebalance）

组内成员变化（消费者加入、退出、心跳超时、Topic 分区数变化）会触发再均衡，重新分配分区。传统再均衡过程中所有分区会被回收（stop-the-world），期间消费暂停；增量式再均衡只迁移必要的分区，显著降低影响。

相关参数：

- `session.timeout.ms`：消费者与 Group Coordinator 的会话超时，超时即判定下线；
- `heartbeat.interval.ms`：心跳间隔，一般设为 session timeout 的 1/3；
- `max.poll.interval.ms`：两次 `poll()` 的最大间隔，处理一批消息耗时过久会触发主动离组；
- `max.poll.records`：单次 poll 的最大条数，控制单批处理时长，避免超过 `max.poll.interval.ms`。

**经典坑**：单批数据处理很慢 → 超过 `max.poll.interval.ms` → 被踢出组 → 触发再均衡 → 重新拉取同一批 → 又超时，形成"再均衡风暴"。解决办法是调小 `max.poll.records`、把重活异步化，或者改用后台线程处理 + 手动提交。

#### 再均衡的状态机

```mermaid
stateDiagram-v2
    [*] --> Joining: 消费者启动 subscribe()
    Joining --> PreparingRebalance: Coordinator 决定再均衡
    PreparingRebalance --> CompletingRebalance: 选出 Leader 计算分配方案
    CompletingRebalance --> Stable: 各成员收到 Assignment
    Stable --> PreparingRebalance: 成员加入/退出/心跳超时/分区数变化
    Stable --> PreparingRebalance: max.poll.interval.ms 超时（主动离组）
    PreparingRebalance --> Dead: 成员被踢出且未重新加入
    Dead --> [*]
    note right of PreparingRebalance
        传统再均衡：所有分区先全部回收（stop-the-world）
        增量式再均衡：只回收需要迁移的那部分分区
    end note
```

图解说明：

- 一个消费者组一生就在 `Stable`（正常消费）和 `PreparingRebalance`（重新分配）两个状态之间来回跳。
- 传统再均衡期间**所有分区被回收**，整组停止消费；`CooperativeSticky` 的增量式再均衡只迁移必要分区，停顿显著更短。
- 触发源有四类：成员加入、成员退出/崩溃、心跳超时、`max.poll.interval.ms` 超时；Topic 分区数变化也会触发。
- 再均衡完成后各成员拿到新的 Assignment，从上次提交的位移继续拉取——所以未提交的那批会被重复消费，这就是「下游必须幂等」的根因。

#### 分区分配的直观示意

```text
Topic 有 4 个分区 P0..P3

情况一：消费者数 < 分区数（并行度吃不满分区）
  C1 ── P0, P1, P2
  C2 ── P3

情况二：消费者数 = 分区数（最理想，一对一）
  C1 ── P0    C2 ── P1    C3 ── P2    C4 ── P3

情况三：消费者数 > 分区数（多出来的消费者纯空闲）
  C1 ── P0    C2 ── P1    C3 ── P2    C4 ── P3
  C5 ── （无分区，闲置等待，别的成员挂了它才接手）

再均衡时（Sticky 策略）：
  变化前  C1[P0,P1]  C2[P2,P3]
  C3 加入 → 只从 C1、C2 各迁一个分区给 C3，P1/P2 保持不动
```

图解说明：

- 分区数是消费并行度的**硬上限**，消费者加到超过分区数就只是白占资源。
- Sticky 策略的核心是「尽量少动」：只迁移必要的分区，避免全量重新分配带来的抖动与重复消费窗口。
- 分配结果由组内 Leader 消费者算出，再由 Coordinator 下发，所以**分配策略是客户端配置**，改动后要重启消费者才生效。

### 6.3 位移提交

Kafka 默认**自动提交**（`enable.auto.commit=true`，`auto.commit.interval.ms` 默认 5 秒），在每次 `poll()` 时提交上一次 poll 到的位移。自动提交简单但语义是"最多一次或至少一次"之间的灰色地带：先提交后处理会丢消息，先处理后提交在崩溃时会重复。

推荐生产实践是**关闭自动提交 + 手动提交**：

```java
Properties props = new Properties();
props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ConsumerConfig.GROUP_ID_CONFIG, "order-consumer");
props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");

try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props)) {
    consumer.subscribe(Collections.singletonList("order-events"));
    while (true) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(1000));
        for (ConsumerRecord<String, String> record : records) {
            // 业务处理：此处应尽量幂等，以容忍重复消费
            System.out.printf("partition=%d offset=%d value=%s%n",
                record.partition(), record.offset(), record.value());
        }
        // 处理完再提交：at-least-once 语义
        consumer.commitSync();
    }
}
```

位移提交方式的差别：

- `commitSync()`：同步阻塞，失败会重试（可传入超时），可靠但慢；
- `commitAsync()`：异步不阻塞，失败不重试（重试可能因位移已前进而提交错位），适合高频提交；
- 也可提交指定分区与位移（`commitSync(Map<TopicPartition, OffsetAndMetadata>)`），实现"处理到哪提交到哪"的精细控制；
- **提交位移 ≠ 提交事务**：`sendOffsetsToTransaction` 属于事务 API，用于 EOS 场景。

### 6.4 位移重置

当消费者组第一次消费某个分区，或已提交的位移已超出保留范围（消息被删了），Kafka 需要决定从哪里开始读，由 `auto.offset.reset` 控制：

- `earliest`：从最早可用消息开始（会重复消费历史数据）；
- `latest`（默认）：从最新消息开始（会丢掉未消费的历史数据）；
- `none`：不重置，直接抛异常。

也可以手动指定：

```bash
# 重置到最早 / 最新 / 指定位移 / 指定时间
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group order-consumer \
  --topic order-events --reset-offsets --to-earliest --execute
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group order-consumer \
  --topic order-events --reset-offsets --to-offset 1000 --execute
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group order-consumer \
  --topic order-events --reset-offsets --to-datetime 2024-01-01T00:00:00.000 --execute
```

> 重置位移要求该消费者组当前**没有活跃消费者**，否则会报错。

## 七、完整数据流串联

把一次生产—消费的全链路串起来：

1. Producer 从 `bootstrap.servers` 中任一 Broker 拉取集群元数据（Topic 有哪些分区、各分区 Leader 是谁）；
2. 业务调用 `send()`，消息被序列化、按 key 路由到目标分区，放入 `RecordAccumulator` 攒批；
3. Sender 线程把批次（可压缩）发送给该分区的 Leader Broker；
4. Leader 追加写本地日志，更新 LEO，Follower 通过 Fetch 拉取；Leader 推进 HW；
5. Leader 按 `acks` 配置返回响应：acks=1 立即返回，acks=all 等 ISR 全部确认后返回；
6. Consumer 组内某个成员被分配到该分区，向 Leader 发送 Fetch 请求，读取 HW 之前的数据；
7. 业务处理完成后提交位移到 `__consumer_offsets`；
8. 后台线程按保留策略（时间/大小/日志压缩）清理过期 Segment。

## 八、常见问题与注意事项

1. **分区数怎么定？** 经验公式是"目标吞吐 ÷ 单分区吞吐"，同时考虑消费者并行上限与 Leader 均衡。分区不是越多越好：每个分区都有索引文件、文件句柄和内存开销，分区数上万后元数据与选举压力会明显上升。
2. **副本数能不能等于 Broker 数？** 副本数不能超过 Broker 数，否则 `--create` 会失败。生产上一般 3 副本。
3. **`__consumer_offsets` 的 `replication.factor`**：默认 3，在 Broker 少于 3 台的测试环境创建 Topic 会失败，需要显式调小（`offsets.topic.replication.factor=1`）。
4. **消息顺序如何保证？** 只有分区内有序。需要"同 key 有序"就把业务主键作为 key；需要"全局有序"只能单分区（牺牲吞吐）。同时开启幂等 + `max.in.flight.requests.per.connection ≤ 5` 可避免重试打乱顺序。
5. **为什么消费不到数据？** 依次排查：消费者组是否订阅了正确的 Topic、是否有活跃成员、LAG 是否为 0（数据已消费完）、`auto.offset.reset` 是否把位移放到了 latest、消费端是否因为处理太慢被踢出组。
6. **磁盘写满？** 检查保留策略（`log.retention.hours`/`log.retention.bytes`）、是否开启了日志压缩、是否有某个 Topic 异常堆积（通常意味着消费端故障）。
7. **监控要点**：Broker 的 CPU、磁盘 IO、网络、请求队列；Topic 级别的写入/读取速率；消费者 LAG；ISR 频繁抖动（说明副本同步不稳定，多与网络或磁盘有关）。

## 九、小结

Kafka 的基础架构可以归纳为"**一个日志、两个角色、三个扩展维度**"：

- **一个日志**：分区就是一段可顺序追加、可分段、可按策略清理的持久化日志，offset 是唯一坐标；
- **两个角色**：Leader 负责读写，Follower 负责同步，ISR 与 HW 共同构成"已提交"的定义，acks 决定可靠性与吞吐的折中；
- **三个扩展维度**：分区数扩展吞吐与并行度，副本数扩展可靠性，消费者组扩展消费能力。

理解了这三件事，Kafka 的绝大多数配置项（`replication-factor`、`min.insync.replicas`、`acks`、分配策略、提交方式）就都能归到"可靠性 / 吞吐 / 有序性"这张三角权衡图上定位。生产落地时，建议先用默认 3 副本 + `acks=all` + 手动提交位移 + 幂等消费打底，再根据监控数据逐步调优吞吐参数。

## 相关笔记

- [kafka定义](kafka-definition.md)
- [kafka消息队列模式](kafka-message-queue-patterns.md)
- [kafka默认保留天数](kafka-default-retention-days.md)
- [rocketmq 安装与部署](../rocketmq-notes/rocketmq-install-deploy.md)
- [windows下rocketmq安装部署](../rocketmq-notes/rocketmq-install-windows.md)
