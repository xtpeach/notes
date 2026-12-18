---
title: Kafka默认保留天数
notebook: 专业技能
section: Kafka
source: OneNote 本地全文索引导出
---

# Kafka默认保留天数

> **一句话**：Kafka 的消息删不删与消费与否毫无关系，只由「保留策略」决定——默认按时间保留 7 天，清理的最小单位是日志段而不是单条消息。

## 一、结论速览

- Kafka 消息（日志段）的默认保留时间为 **7 天**（168 小时），由 broker 端参数 `log.retention.hours=168` 决定。
- 原笔记要点：**kafka 默认保存 7 天；生产环境建议 3 天**。这是从磁盘容量与业务时效性权衡出发的经验值：生产环境消息量大、磁盘有限，若不需要长期回放，可缩短保留时间以控制成本。
- 除按时间保留外，Kafka 还支持按日志大小保留（`log.retention.bytes`）以及按日志起始位移（log start offset）保留，多条件同时生效时以先触发者为准。

## 二、背景：Kafka 的消息生命周期模型

Kafka 与传统消息队列（如点对点模式下"消费即删除"的队列）有一个本质区别：**Kafka 的消息不会因为被消费而删除**。Broker 把消息当作一个 Append-Only（追加写）的日志来保存，消费者通过 offset 自己记录消费进度，读完之后消息仍然留在磁盘上。这样做的好处是：

- 同一个消费者组可以重置 offset 回放历史消息，用于故障恢复、数据补算。
- 新的消费者组可以随时加入并从头（earliest）或从最新（latest）开始消费。

但磁盘不可能无限增长，因此 Kafka 必须有一套"到期清理"的机制，这就是**日志保留（Log Retention）**策略。保留策略决定了每条消息在磁盘上实际存活多久，也就回答了"Kafka 默认保留几天"这个问题。

### 2.1 两条完全独立的生命周期

```mermaid
flowchart LR
    P[Producer 写入] --> L[(分区日志<br/>append-only)]
    L --> C[Consumer 读取<br/>记录自己的 offset]
    C --> O[__consumer_offsets<br/>消费进度]
    L --> R{保留策略判定<br/>时间 / 大小 / 起始位移}
    R -->|到期| D[删除整个日志段]
    R -->|未到期| L
    O -.->|两者互不影响| L
```

图解说明：

- 上面一条链是「读」：消费者只是移动自己的 offset，**日志本身一点不变**。
- 下面一条链是「删」：完全由 Broker 后台线程按保留策略决定，跟有没有人读过毫无关系。
- 因此「消息还在但进度没了」（offset 先过期）和「进度还在但消息没了」（消息先被清理）都会发生，需要分别规划。
- 这也解释了为什么 Kafka 可以随时新增消费者组从最早数据读起——只要数据还没被清理。

### 2.2 传统队列 vs Kafka 的删除时机

```text
传统点对点队列（消费即删）
  生产 → [队列 m0 m1 m2] → 消费者取走 m0 → 队列里只剩 m1 m2
  ✓ 磁盘占用小    ✗ 无法回放、无法新增订阅者补读历史

Kafka（按保留策略删）
  生产 → [m0 m1 m2 m3 m4 m5 m6 m7]  ← 追加写，消费不改日志
         ▲                ▲
         │ offset=2       └── 最新消息
         └── 消费者 A 读到这里；消费者 B 还能从 0 重新读
  保留 7 天后：最旧的段整体删除 → [m4 m5 m6 m7]
  ✓ 可回放、可重复消费、可多组独立消费    ✗ 磁盘占用大
```

图解说明：

- 传统队列把「消息被消费」当作删除信号，队列是缓冲区；Kafka 把「时间/大小到期」当作删除信号，日志是数据源。
- Kafka 的做法本质是把**存储成本换成灵活性**：磁盘便宜，回放与多订阅者能力更值钱。
- 也正因为如此，Kafka 需要保留策略、容量测算与磁盘监控，这是传统队列不需要操心的部分。

## 三、核心概念与原理

### 3.1 日志分段（Log Segment）

Kafka 每个 Partition 在物理上对应一个日志目录，日志被切分为多个**日志段文件**（`.log` 文件，默认每 1GB 或达到 `log.roll.hours`/`log.roll.ms` 规定的时间就滚动生成新段，数值以版本配置为准）。保留策略的清理粒度是**日志段**而不是单条消息：

- Kafka 从最旧的日志段开始检查，判断整个段是否满足删除条件。
- 活跃段（正在写入的最新段）不会被删除。

这意味着实际保留时间可能略大于配置值：例如保留 7 天，最后写入的这段数据要等所在的段滚动关闭并到期后才会被清理，实际可用时间介于 7 天到 8 天之间。

```text
时间轴（保留 7 天，段每 1GB 或每 24h 滚动）

  ←─── 已清理 ───→←────────── 仍在磁盘上，可被消费 ──────────→←─ 活跃段 ─→
  ──┬────────┬────────┬────────┬────────┬────────┬────────┬────────┬──▶ 时间
    │ seg A  │ seg B  │ seg C  │ seg D  │ seg E  │ seg F  │ seg G  │ seg H(写入中)
    └────────┴────────┴────────┴────────┴────────┴────────┴────────┘
    ↑ 整段删除的最小单位                                  ↑ 最后一段不能删
    │
    └── 判据：该段「最大时间戳」是否早于（now − retention）

  推论：某条消息的真实存活时间 = 保留时间 + 它所在段的剩余滚动周期 + 检查间隔
        所以「配 7 天」实际能读到 7 天 ~ 8 天的数据
```

图解说明：

- 清理的最小单位是**整个日志段**，不是单条消息，所以最旧一条消息往往能多活一段时间。
- 活跃段（正在写入的最新段）永不参与删除判定，这是硬规则。
- 判据用的是段内**最大时间戳**（约等于段末消息的时间），而不是文件修改时间。
- 「配了 7 天却能读到 8 天数据」是正常现象，不是配置没生效。

### 3.2 三种保留维度

Kafka 支持以下保留配置（broker 端全局参数，同时支持在 Topic 级别覆盖，Topic 级参数名为 `retention.ms`、`retention.bytes` 等，具体以版本文档为准）：

| 维度 | broker 参数 | 默认值 | 说明 |
| --- | --- | --- | --- |
| 按时间 | `log.retention.hours` | 168（即 7 天） | 最常用；也提供 `log.retention.minutes`、`log.retention.ms`，精度更高的配置优先 |
| 按大小 | `log.retention.bytes` | -1（不限制） | 指**每个分区**的日志总大小上限，超过后从最旧的段开始删 |
| 按位移 | log start offset 推进 | — | 消费者组删除、Compact 场景等推进日志起始位移后，更早的段可被清理 |

删除检查由后台调度线程周期性执行（相关参数如 `log.retention.check.interval.ms`，默认 5 分钟，以版本为准），因此实际删除时间会有数分钟的延迟。

### 3.3 删除策略与压实策略

Topic 级别的清理策略由 `cleanup.policy` 决定：

- `delete`（默认）：按时间/大小删除整个过期日志段，对应普通消息保留语义。
- `compact`：日志压实，对每个 Key 只保留最新的一条消息，适用于状态型数据（如 KTable、`__consumer_offsets` 内部主题就采用 compact 策略）。
- `compact,delete`：两者结合（较新版本支持）。

```mermaid
flowchart TB
    A[后台检查线程唤醒] --> B[遍历各分区的日志段]
    B --> C{cleanup.policy = ?}
    C -->|delete| D{该段最大时间戳<br/>早于 now − retention?}
    D -->|是| E[标记为过期段]
    D -->|否| F[保留]
    C -->|compact| G[按 Key 压实<br/>每个 Key 只留最新一条]
    C -->|compact,delete| H[先压实<br/>再按时间删过期段]
    E --> I[改名为 .deleted<br/>不再对外可读]
    I --> J[等待删除宽限期]
    J --> K[物理删除，释放磁盘]
    K --> L[推进日志起始位移]
    G --> K
```

图解说明：

- 三种清理策略走三条不同的分支：`delete` 按时间/大小整段删，`compact` 按 Key 保留最新值，`compact,delete` 两者叠加。
- 删除不是一步完成的：先改名 `.deleted`（对外不可见），过宽限期再物理删除，这就是「改了配置磁盘却没立刻降」的原因。
- 磁盘空间释放后，日志起始位移（earliest offset）才会前移——这是验证清理是否生效最直接的观测点。
- 压实后的段同样以段为单位处理，活跃段不参与压实，空间回收是异步、粗粒度的。

## 四、详细配置方法

### 4.1 broker 全局配置（server.properties）

```properties
# 按时间保留：默认 168 小时 = 7 天
log.retention.hours=168

# 也可以用分钟/毫秒表达，精度更高的配置优先生效
# log.retention.minutes=
# log.retention.ms=

# 按大小保留：每个分区日志总大小上限，-1 表示不限制
# 例如限制每分区 50GB
# log.retention.bytes=53687091200

# 段滚动大小与时间：影响清理粒度和实际保留时长的"尾巴"
# log.segment.bytes=1073741824
# log.roll.hours=168

# 保留策略检查周期，默认 5 分钟
# log.retention.check.interval.ms=300000
```

修改后需重启 Broker 才能生效（部分参数支持动态生效，以版本为准）。

### 4.2 Topic 级别覆盖（推荐做法）

Topic 级配置会覆盖 broker 全局值，适合对个别主题做差异化保留：

```mermaid
flowchart LR
    B["broker 全局<br/>server.properties<br/>log.retention.hours=168"] --> E{Topic 是否显式配置?}
    E -->|是| T["Topic 级配置<br/>retention.ms / retention.bytes<br/>优先级更高"]
    E -->|否| B2[沿用 broker 全局值]
    T --> S[最终生效的保留策略]
    B2 --> S
    S --> C1[按时间：retention.ms]
    S --> C2[按大小：retention.bytes]
    S --> C3[按起始位移]
    C1 --> D{哪个先触发?}
    C2 --> D
    C3 --> D
    D -->|先到者生效| X[开始删除过期段]
```

图解说明：

- 优先级只有一层：**Topic 级 > Broker 级**，没有例外；Topic 级没配才回落到全局值。
- 三个维度（时间/大小/位移）不是「三选一」，而是**同时生效、谁先触发听谁的**。
- 精度更高的配置优先：`log.retention.ms` > `log.retention.minutes` > `log.retention.hours`，不要同时配多个造成困惑。
- 改 broker 级参数通常需要重启，改 Topic 级参数可用 `kafka-configs.sh --alter` 在线生效——差异化的保留策略优先走 Topic 级。

```bash
# 创建时指定保留 3 天（3 天 = 259200000 毫秒）
bin/kafka-topics.sh --create \
  --topic app-log \
  --partitions 6 \
  --replication-factor 2 \
  --config retention.ms=259200000 \
  --bootstrap-server localhost:9092

# 对已有主题修改保留时间
bin/kafka-configs.sh --alter \
  --topic app-log \
  --add-config retention.ms=259200000 \
  --bootstrap-server localhost:9092

# 查看主题当前生效的配置
bin/kafka-configs.sh --describe \
  --topic app-log \
  --bootstrap-server localhost:9092
```

### 4.3 生产环境建议 3 天的实践含义

原笔记"生产环境建议 3 天"是一条经验性建议，背后逻辑：

1. **磁盘成本**：日志类 Topic 吞吐量大（例如每秒几十 MB），保留 7 天可能占用数 TB 磁盘；缩短到 3 天可显著节省成本。
2. **时效性**：多数业务问题（消费积压、程序 bug）会在几小时到一两天内发现并处理，3 天的回放窗口通常够用。
3. **灵活分域**：一般做法是——业务事件类 Topic 用默认或较短保留；需要长期归档的数据不应依赖 Kafka，而是通过 Sink Connector 等方式落到数据仓库/对象存储，Kafka 只作传输管道。

注意：**是否缩短、缩短到几天，应结合消息量、磁盘容量和回放需求测算**，不要照搬。若下游有"T+1 离线数仓"依赖 Kafka 中的当天数据，须保证保留时间覆盖离线作业的补数窗口。

## 五、常见问题与注意事项

1. **"消费完就删"是误解**：Kafka 中消息删除只与保留策略有关，与是否被消费无关。即使没有任何消费者，7 天后消息照样被清理；反之只要没到期，消息一直可被重复消费。
2. **实际保留时间略大于配置值**：由于清理以日志段为单位且检查周期性执行，最后一段数据的实际存活时间是"保留时间 + 最多一个段的滚动周期 + 检查间隔"。
3. **`retention.bytes` 是每分区上限**：配置 50GB 指单分区 50GB，分区数为 6 的 Topic 最多可占 300GB，容量规划时要乘以分区数和副本数（副本也在各 Broker 上占磁盘）。
4. **改小保留时间不会立刻释放磁盘**：需要等下一次保留检查触发且目标段满足条件，磁盘空间才会下降。
5. **0.10.0 之前版本时间戳语义差异**：早期版本按日志段的"文件修改时间"判断过期，后来改为按消息自带的时间戳（`LogAppendTime`/`CreateTime`）判断，跨版本迁移或回放旧数据时需留意，具体行为以版本为准。
6. **无限保留的代价**：把 `retention.ms` 设为极大值或 `log.retention.bytes` 长期为 -1，等于把 Kafka 当存储用，一旦磁盘写满 Broker 会拒绝写入（相关行为参数如 `log.dirs` 所在磁盘的保留阈值配置，以版本为准），务必监控磁盘使用率。

## 六、配置示例场景：按业务域差异化保留

下面用一个实际业务场景串一遍保留策略的配置思路。假设一个中大型系统有四类 Topic：

| Topic | 消息性质 | 建议策略 |
| --- | --- | --- |
| `user-events`（埋点事件） | 量大、下游有实时计算 | 保留 3 天，落数仓后无需回放 |
| `order-events`（订单事件） | 量中等、出错需排查 | 保留 7 天（默认），覆盖排查窗口 |
| `payment-events`（支付事件） | 强合规、对账要求 | 保留 30 天，并同步外落归档 |
| `__consumer_offsets` 等内部主题 | Kafka 自管 | 默认 compact，勿手工改动 |

对应操作（示例值按上表，命令以版本为准）：

```bash
# 埋点事件：3 天
bin/kafka-configs.sh --alter --topic user-events \
  --add-config retention.ms=259200000 \
  --bootstrap-server localhost:9092

# 支付事件：30 天（30 天 = 2592000000 毫秒）
bin/kafka-configs.sh --alter --topic payment-events \
  --add-config retention.ms=2592000000 \
  --bootstrap-server localhost:9092
```

配套的容量测算方法（粗估）：

```text
单分区每日消息量 ≈ 平均消息大小 × 每日消息条数
集群磁盘占用 ≈ 单分区每日量 × 分区数 × 副本数 × 保留天数 × (1 + 冗余系数)
```

举例：平均 1KB、每天 1 亿条、6 分区 2 副本、保留 3 天，则磁盘占用约为 1KB × 10^8 × 6 × 2 × 3 ≈ 3.6TB（再乘压缩率与冗余系数），由此即可倒推保留天数与磁盘预算的平衡点。压缩（compression.type 配置，如 lz4/gzip/snappy）能显著降低实际占用，同样应纳入测算。

## 七、日志段删除的执行过程与观测

### 7.1 一次"到期删除"在 Broker 内部发生了什么

把清理流程展开成步骤，有助于理解磁盘释放为什么有延迟：

1. 后台保留检查线程按 `log.retention.check.interval.ms` 周期醒来，遍历各分区的日志段列表。
2. 从最旧的**非活跃段**开始，取该段的"最大时间戳"（约等于段内最后一条消息的时间戳），与当前时间比较，判断是否超过保留时长；按大小保留时则累计各段大小，直到超过 `log.retention.bytes` 的部分都标记为过期。
3. 把过期段先改名为 `.deleted` 后缀（此时不再对外提供消费），等待下一次清理轮次真正从文件系统删除（存在 `log.segment.delete.delay.ms` 的宽限期，默认 60 秒左右，以版本为准）。
4. 删除完成后释放磁盘空间，相关分区的新日志起始位移随之推进。

推论：**"改小保留时间"和"磁盘空间下降"之间至少隔着一个检查周期加一个删除宽限期**，运维做磁盘紧急回收时不要改完配置就盯着看，应先确认检查周期的量级。

```mermaid
sequenceDiagram
    participant OP as 运维
    participant CFG as 配置（Topic 级）
    participant CK as 保留检查线程
    participant FS as 文件系统
    OP->>CFG: kafka-configs.sh --alter retention.ms=259200000
    Note over CFG: 立即生效（Topic 级配置支持动态修改）
    Note over CK: 线程仍在睡（log.retention.check.interval.ms 周期未到）
    CK->>CK: 周期到达，遍历各分区段列表
    CK->>CK: 取最旧非活跃段的「最大时间戳」与 now 比较
    CK->>FS: 过期段改名为 xxx.log.deleted
    Note over FS: 此时已不可消费，但磁盘空间尚未释放
    CK->>FS: 等待删除宽限期后物理删除
    FS-->>OP: 磁盘使用率下降，earliest offset 前移
```

图解说明：

- 从「改配置」到「磁盘下降」要跨过三段等待：检查周期、段到期判定、删除宽限期。
- 改名 `.deleted` 之后消息就已经读不到了，所以**可用时间窗比磁盘释放时间更早收缩**。
- 运维做紧急回收时，先确认检查周期量级，再决定要不要临时调小 `log.retention.check.interval.ms`。
- 验证是否真的清理成功，不要只看磁盘曲线，要看 earliest offset 是否前移。

### 7.2 如何验证保留配置生效

```bash
# 1. 查看主题级配置是否已生效
bin/kafka-configs.sh --describe --topic user-events --bootstrap-server localhost:9092

# 2. 观察分区日志目录：过期段会先带上 .deleted 后缀，随后被物理删除
ls /tmp/kafka-logs/user-events-0/

# 3. 观察新日志起始位移（ Older 数据被清理后，earliest offset 会前移）
bin/kafka-run-class.sh kafka.tools.GetOffsetShell \
  --topic user-events --time -2 --bootstrap-server localhost:9092
# 输出说明：--time -2 表示查询各分区的 earliest offset，
# 与创建之初的 0 对比，若已前移说明旧数据确实被清理
```

### 7.3 与消费者位移保留的区别

一个易混点：`offsets.retention.minutes`（消费组位移的保留时间，历史上默认 1 天，后延长为 7 天，具体以版本为准）与本文的主题消息保留是两回事。前者决定"一个不再活跃的消费组，它的消费进度在 Kafka 里保留多久"，过期后该组的位移记录被清理、组元数据被删除；后者决定"业务消息本体保留多久"。如果位移先于消息过期，重新激活的消费组将找不到历史位移，需按 `auto.offset.reset`（earliest/latest）重新定位。容量与时效规划时应把两个时间放在一起核对，避免"消息还在、进度没了"的错位。

### 7.4 监控建议

生产环境对保留机制的监控至少包括三类：

1. **磁盘水位**：监控各 broker 数据目录使用率，并确认 Kafka 自身的磁盘阈值告警（超过保留上限时的行为参数以版本为准），防止"写满拒写"。
2. **清理任务健康度**：Broker 日志中保留检查报错（如文件被占用、IO 异常）会阻碍清理，应纳入日志告警关键字。
3. **实际保留时长**：用 earliest/latest offset 差值与消息时间戳估算实际可消费时间窗，验证它是否符合预期的保留天数——它应略大于配置值，若明显偏离需排查检查线程或时钟问题。

## 八、延伸：日志压实（compact）与"永久保留"的关系

讨论保留天数时还有一个常被一起问到的场景：**"Kafka 能不能让某些 Topic 永不过期？"** 答案分两层。

### 8.1 compact 策略的保留语义

把 Topic 的 `cleanup.policy` 配置为 `compact` 后，Kafka 不再按时间删除消息，而是改为**按 Key 压实**：

- 每个 Key 在日志中保留**最新的一条**消息，同一 Key 更早的版本在压实后消失；
- 从未被更新的 Key 会永久保留（因此严格说 compact 也不是"全量永久"，而是"每个 Key 最新值的永久"）；
- 压实还保留了"墓碑机制"：写入值为空的记录表示删除该 Key，压实后该 Key 连最新值一并移除。

适用场景是**状态还原**：把数据库每行的最新状态按主键作为 Key 发到 compact Topic，下游从中重建全量状态快照（Kafka Streams 的 KTable、变更数据捕获管道都依赖这一机制）。`__consumer_offsets` 这个内部主题也是 compact 的——每个"消费组 + 分区"就是一个 Key，永远只需要最新的位移。

### 8.2 delete 与 compact 的选择口诀

- 关心"每个事件"（订单流转、埋点流水）→ `delete` + 保留天数，过期即清；
- 关心"每个实体的最新状态"（配置表镜像、主键维表）→ `compact`，与天数无关；
- 两者都要（既留近期明细又要最新状态）→ 部分版本支持 `compact,delete` 组合策略，或用两个 Topic 分担两种职责。

```text
delete（事件流）—— 关心「每个事件」
  压实前: [k1:v1] [k2:v1] [k1:v2] [k3:v1] [k2:v2] [k1:v3]
  到期后: 整段删除，最旧的数据先消失
  用途: 订单流转、埋点流水、操作日志

compact（状态流）—— 关心「每个实体的最新值」
  压实前: [k1:v1] [k2:v1] [k1:v2] [k3:v1] [k2:v2] [k1:v3]
  压实后: [k3:v1] [k2:v2] [k1:v3]        ← 每个 Key 只留最新一条
  墓碑:   写入 [k2:null] → 压实后 k2 整条消失（表示删除）
  用途: 配置表镜像、主键维表、__consumer_offsets

容量估算方式也不同：
  delete  按「每天消息量 × 保留天数」估
  compact 按「唯一 Key 总量 × 单条大小」估（Key 基数极大时体积接近全量）
```

图解说明：

- `delete` 的容量随**时间**增长，`compact` 的容量随**唯一 Key 数**增长——两者的容量模型完全不同，测算方式不能混用。
- compact 保留了「墓碑机制」：写入空值代表删除该 Key，压实后连最新值一起移除。
- compact 从未更新的 Key 会永久保留，所以它不是「全量永久」，而是「每个 Key 最新值的永久」。
- `__consumer_offsets` 用 compact 正是这个道理：每个「消费组 + 分区」是一个 Key，永远只需要最新位移。

需要注意 compact 的清理同样以日志段为单位且依赖"活跃段不参与压实"，压实后段内出现空洞，空间回收同样是异步、粗粒度的；Key 基数极大（海量唯一 Key）时 compact Topic 的体积会接近全量数据，容量规划时按"唯一 Key 总量"而不是"每天消息量"估算。相关参数（压实频率、最小脏数据比例等）各版本差异较大，配置前以所用版本的官方文档为准。

## 九、小结

- Kafka 默认按时间保留消息，默认值为 **7 天**（`log.retention.hours=168`），这是"Kafka 默认保留天数"的直接答案。
- 消息删除与消费行为无关，只由保留策略（时间/大小/位移、delete/compact）决定，清理粒度是日志段。
- 生产环境常见做法是把大流量日志类 Topic 的保留时间缩短到 **3 天左右**以控制磁盘成本，但必须结合消息量、副本数、回放与补数需求测算；需要长期保存的数据应外落到数仓或对象存储，而不是无限拉长 Kafka 保留期。
- 配置优先级：Topic 级 `retention.ms`/`retention.bytes` 覆盖 broker 级 `log.retention.*`；改动后注意生效时机与磁盘释放延迟。涉及具体默认值时，应以所使用 Kafka 版本的官方配置文档为准。

## 相关笔记

- [kafka基础架构](kafka-architecture.md)
- [kafka定义](kafka-definition.md)
- [kafka消息队列模式](kafka-message-queue-patterns.md)
- [rocketmq 安装与部署](../rocketmq-notes/rocketmq-install-deploy.md)
- [windows下rocketmq安装部署](../rocketmq-notes/rocketmq-install-windows.md)
