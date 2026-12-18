---
title: RabbitMQ<介绍>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# RabbitMQ<介绍>

> **一句话**：RabbitMQ 在生产者和队列之间多加了一层**交换机**，用「Exchange + Binding + Routing Key」把「发消息」和「收消息」彻底解耦，路由灵活是它最大的卖点。

## 一、RabbitMQ 是什么

RabbitMQ 即一个消息队列，主要是用来实现应用程序的异步和解耦，同时也能起到消息缓冲，消息分发的作用。

消息中间件在互联网公司的使用中越来越多，刚才还看到新闻阿里将 RocketMQ 捐献给了 Apache，当然了今天的主角还是讲 RabbitMQ。消息中间件最主要的作用是解耦，中间件最标准的用法是生产者生产消息传送到队列，消费者从队列中拿取消息并处理，生产者不用关心是谁来消费，消费者不用关心谁在生产消息，从而达到解耦的目的。在分布式的系统中，消息队列也会被用在很多其它的方面，比如：分布式事务的支持，RPC 的调用等等。

以前一直使用的是 ActiveMQ，在实际的生产使用中也出现了一些小问题，在网络查阅了很多的资料后，决定尝试使用 RabbitMQ 来替换 ActiveMQ，RabbitMQ 的高可用性、高性能、灵活性等一些特点吸引了我们，查阅了一些资料整理出此文。

### 1.1 为什么需要消息队列

在同步调用模型中，服务 A 直接调用服务 B，B 又调用 C，任何一环变慢都会拖慢整条链路，而且流量高峰时下游直接被压垮。引入消息队列后：

- **异步**：A 把消息丢进队列就返回，耗时操作由消费者慢慢做，接口响应时间大幅缩短；
- **解耦**：A 只知道"发到某个交换机"，不需要知道谁在消费；新增下游时 A 无需改动；
- **削峰填谷**：瞬时流量先堆积在队列中，消费者按自身处理能力匀速消费，保护下游数据库；
- **消息分发**：一条消息可以被多个不同的业务方各自消费（订单创建 → 积分、短信、报表各消费一次）；
- **可靠性**：消息持久化 + 确认机制 + 镜像/仲裁队列，可以在节点故障时尽量不丢消息。

「削峰填谷」是 MQ 最直观的价值，用图看：

```text
不用 MQ：流量洪峰直接打到下游
  请求量  │      ╱╲
          │     ╱  ╲          ╱╲
          │    ╱    ╲   ╱╲   ╱  ╲
          │───╱──────╲─╱──╲─╱────╲───  下游处理能力（水平线）
          │  ╱        ╲╱    ╲╱      ╲
          └──────────────────────────> 时间
             ↑ 超出处理能力的部分直接失败/超时

用了 MQ：洪峰先堆在队列里，消费端匀速处理
  请求量  │      ╱╲
          │     ╱  ╲          ╱╲
          │    ╱    ╲   ╱╲   ╱  ╲      ← 洪峰进入队列（缓冲区）
          │───╱──────╲─╱──╲─╱────╲───
          │  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒  ← 队列中堆积，逐步消化
          │ ════════════════════════  ← 消费速率（平稳，不超下游能力）
          └──────────────────────────> 时间
```

图解说明：

- 上半张图里，**洪峰高度 = 下游压力**：超出处理能力的请求只能失败、超时甚至把数据库打挂。
- 下半张图里，MQ 把「瞬时峰值」转成「持续均值」：生产者照常写队列，消费者按自己的节奏匀速取，**峰值被时间摊平**。
- 代价是**延迟**：一条消息可能要在队列里排队很久，所以对实时性敏感的核心链路不能无脑套 MQ。
- 削峰能力取决于队列能堆多少（内存/磁盘）与消费者处理速度，堆积超限同样会触发告警甚至阻塞生产者。

代价也要清楚：引入了一致性延迟（最终一致而非强一致）、需要处理消息重复与丢失、需要额外的运维监控，所以不是所有场景都该上 MQ。

## 二、RabbitMQ 介绍

1.RabbitMQ 介绍

---

RabbitMQ 是实现 AMQP（高级消息队列协议）的消息中间件的一种，最初起源于金融系统，用于在分布式系统中存储转发消息，在易用性、扩展性、高可用性等方面表现不俗。RabbitMQ 主要是为了实现系统之间的双向解耦而实现的。当生产者大量产生数据时，消费者无法快速消费，那么需要一个中间层。保存这个数据。

AMQP，即 Advanced Message Queuing Protocol，高级消息队列协议，是应用层协议的一个开放标准，为面向消息的中间件设计。消息中间件主要用于组件之间的解耦，消息的发送者无需知道消息使用者的存在，反之亦然。AMQP 的主要特征是面向消息、队列、路由（包括点对点和发布/订阅）、可靠性、安全。

RabbitMQ 是一个开源的 AMQP 实现，服务器端用 Erlang 语言编写，支持多种客户端，如：Python、Ruby、.NET、Java、JMS、C、PHP、ActionScript、XMPP、STOMP 等，支持 AJAX。用于在分布式系统中存储转发消息，在易用性、扩展性、高可用性等方面表现不俗。

### 2.1 技术特性

- **语言与并发模型**：服务端用 Erlang 编写，Erlang 的 Actor 模型与"let it crash"理念让 RabbitMQ 在高并发与故障恢复上表现突出；
- **协议支持**：核心是 AMQP 0-9-1，同时通过插件支持 STOMP、MQTT（物联网常用）、HTTP、WebSocket 等；
- **客户端生态**：官方维护 Java、.NET、Python、Ruby、Go、PHP 等客户端，Java 侧常用 `com.rabbitmq:amqp-client` 与 Spring AMQP（`RabbitTemplate`/`@RabbitListener`）；
- **灵活的路由**：通过四种交换机类型 + 绑定 + 路由键，可以表达点对点、广播、按规则订阅等多种分发模型；
- **可靠性机制**：消息确认（Publisher Confirm、Consumer Ack）、持久化（Exchange/Queue durable、消息 persistent）、镜像队列与仲裁队列、死信队列、事务（性能差，一般不用）；
- **管理界面**：内置 Management 插件（默认端口 15672）可以图形化查看队列、交换机、绑定、连接、信道与吞吐曲线。

### 2.2 默认端口与账号

```text
5672   AMQP 协议端口（客户端连接）
15672  Management 管理界面（HTTP）
25672  集群内部通信端口（Erlang distribution）
4369   EPMD（Erlang Port Mapper Daemon，节点发现）
```

默认账号密码是 `guest` / `guest`，**且默认只允许本机（localhost）登录**。生产环境必须新建账号、删除或禁用 guest，并通过 `rabbitmqctl set_permissions` 授予最小权限。

## 三、相关概念

2.相关介绍

---

通常我们谈到队列服务, 会有三个概念：发消息者、队列、收消息者，RabbitMQ 在这个基本概念之上, 多做了一层抽象, 在发消息者和队列之间, 加入了交换器 (Exchange). 这样发消息者和队列就没有直接联系, 转而变成发消息者把消息给交换器, 交换器根据调度策略再把消息再给队列。

·左侧 P 代表 生产者，也就是往 RabbitMQ 发消息的程序。

·中间即是 RabbitMQ，其中包括了 交换机 和 队列。

*那么，其中比较重要的概念有 4 个，分别为：虚拟主机，交换机，队列，和绑定。

·右侧 C 代表 消费者，也就是往 RabbitMQ 拿消息的程序。

·虚拟主机：一个虚拟主机持有一组交换机、队列和绑定。为什么需要多个虚拟主机呢？很简单，RabbitMQ 当中，用户只能在虚拟主机的粒度进行权限控制。 因此，如果需要禁止 A 组访问 B 组的交换机/队列/绑定，必须为 A 和 B 分别创建一个虚拟主机。每一个 RabbitMQ 服务器都有一个默认的虚拟主机"/"。

*这里有一个比较重要的概念：路由键 。消息到交换机的时候，交互机会转发到对应的队列中，那么究竟转发到哪个队列，就要根据该路由键。

·交换机：Exchange 用于转发消息，但是它不会做存储 ，如果没有 Queue bind 到 Exchange 的话，它会直接丢弃掉 Producer 发送过来的消息。

·绑定：也就是交换机需要和队列相绑定，这其中如上图所示，是多对多的关系。

### 3.1 消息流转全链路

```text
生产者 P ──(routing_key)──> Exchange ──(binding key 匹配)──> Queue ──> 消费者 C
                              │                                 │
                         路由决策                          消息暂存/Ack
```

把「交换机 + 绑定 + 队列」的多对多关系展开成图：

```mermaid
flowchart LR
    P1["生产者 P1<br/>routing_key=order.pay.created"] --> EX["Exchange<br/>order_topic（topic 类型）"]
    P2["生产者 P2<br/>routing_key=order.pay.refund"] --> EX
    EX -->|"binding: order.*.created"| Q1["Queue: sms_queue"]
    EX -->|"binding: order.#"| Q2["Queue: risk_queue"]
    EX -->|"binding: order.pay.*"| Q3["Queue: finance_queue"]
    EX -.->|"无匹配绑定 → 消息被丢弃"| X["（无队列）"]
    Q1 --> C1["消费者 C1<br/>短信通知"]
    Q2 --> C2["消费者 C2<br/>风控审核"]
    Q3 --> C3["消费者 C3<br/>财务记账"]
```

图解说明：

- **生产者永远只发给交换机**，从不直接发给队列；交换机自己**不存消息**，它的唯一职责是按规则做「转发决策」。
- 绑定（Binding）是交换机与队列之间的连线，连线上挂着**绑定键**；消息的路由键与绑定键匹配，这条连线就被选中。
- 图中 `order.pay.created` 会同时命中 `order.*.created`（`*` 匹配一个词）和 `order.#`（`#` 匹配零或多个词），于是**一条消息被复制成两份**分别进两个队列——这就是「一条消息多方消费」的实现方式。
- `order.pay.refund` 只匹配 `order.#`，所以只有 `risk_queue` 收到；若一条消息匹配不到任何绑定，它会被**静默丢弃**（除非开 `mandatory` 或配备用交换机）。
- 交换机与队列是**多对多**的：一个交换机可以连多个队列（广播/订阅），一个队列也可以被多个交换机绑定（聚合多来源）。

关键点：

1. 生产者**只把消息发给交换机**，从不直接发给队列；
2. 交换机根据自身的类型与路由键（Routing Key）决定把消息转发到哪些队列；
3. **交换机不存储消息**：如果没有任何队列与它绑定，或者消息的路由键匹配不到任何绑定，消息会被直接丢弃（开启 mandatory 参数或备份交换机可以避免"静默丢失"）；
4. 队列才真正存储消息，等待消费者拉取；
5. 消费者处理完成后发送 ack，消息才从队列中移除；未 ack 的消息在连接断开时会重新回到队列。

### 3.2 四个核心概念详解

**虚拟主机（Virtual Host，vhost）**：一个 vhost 持有一组交换机、队列和绑定，是权限与隔离的最小单位。用户只有在 vhost 粒度上才能做权限控制，因此如果需要禁止 A 组访问 B 组的交换机/队列/绑定，必须为 A 和 B 分别创建 vhost。每个 RabbitMQ 服务器都有一个默认 vhost `"/"`。生产实践通常是"每个业务系统或每个环境一个 vhost"。

**交换机（Exchange）**：消息的入口，负责按规则把消息路由到队列，本身不存储消息。类型决定路由行为：

| 类型 | 路由规则 | 典型场景 |
| --- | --- | --- |
| direct | 路由键与绑定键完全相等 | 点对点、精确投递 |
| fanout | 忽略路由键，广播给所有绑定队列 | 广播通知、缓存刷新 |
| topic | 按通配符匹配（`*` 匹配一个词，`#` 匹配零或多个词） | 按业务维度订阅，如 `order.*.created` |
| headers | 按消息 headers 键值对匹配（x-match 为 all/any），不看路由键 | 较少用，路由逻辑复杂时 |

四种交换机类型的路由判定可以画成一条决策链：

```mermaid
flowchart TD
    A["消息到达 Exchange<br/>携带 routing_key 与 headers"] --> B{"交换机类型?"}
    B -->|direct| C["routing_key 与 binding key<br/>完全相等才转发"]
    B -->|fanout| D["忽略 routing_key<br/>转发到所有绑定队列"]
    B -->|topic| E{"通配符匹配?"}
    B -->|headers| F["不看 routing_key<br/>比较消息 headers"]
    E -->|"* 匹配恰好一个词"| E1["order.*.created<br/>匹配 order.pay.created"]
    E -->|"# 匹配零或多个词"| E2["order.#<br/>匹配 order、order.pay、order.pay.created"]
    E -->|都不匹配| X["丢弃"]
    F --> F1["x-match=all：全部键值对都要匹配<br/>x-match=any：任一匹配即可"]
```

图解说明：

- 选交换机类型的本质是**选路由语义**：要精确投递用 direct，要广播用 fanout，要按业务维度订阅用 topic，要按消息属性组合判断用 headers。
- topic 的两个通配符最易混淆：`*` 是「恰好一个词」，`#` 是「零或多个词」，所以 `order.#` 连 `order` 本身都能匹配到。
- fanout **完全忽略路由键**，写什么 routing_key 都一样，所以它实现的是「纯广播」，与 topic 的「按规则订阅」有本质区别。
- headers 类型用消息头里的键值对做判断，`x-match` 决定是「全部满足」还是「任一满足」，适合路由条件无法用字符串表达的场合。

默认交换机（Default Exchange，名称为空字符串）是一个 direct 类型的匿名交换机，每个新建队列都会自动以队列名作为绑定键绑定到它，因此"直接往队列发消息"其实是发给了默认交换机。常见的小技巧是用 `reply_to` + 默认交换机实现 RPC。

**队列（Queue）**：消息的实际存储处。重要属性：

- `durable`：队列是否持久化（重启后是否还在）；
- `exclusive`：是否独占（连接关闭即删除），常用于临时队列；
- `auto_delete`：最后一个消费者断开后是否自动删除；
- `x-message-ttl`：消息存活时间；`x-expires`：队列空闲多久自动删除；
- `x-max-length` / `x-max-length-bytes`：队列长度上限，超限会丢弃最老消息（可配合死信交换机）；
- `x-dead-letter-exchange` / `x-dead-letter-routing-key`：死信转发目标，用于重试与延迟队列；
- `x-max-priority`：优先级队列（10）；
- `x-queue-type`：队列类型，`classic`（经典队列）或 `quorum`（仲裁队列，基于 Raft，3.8+ 引入，官方推荐用于需要高可用的场景）。

**绑定（Binding）**：交换机与队列之间的关联关系，包含一个绑定键（Binding Key）。**交换机与队列是多对多关系**：一个交换机可以绑定多个队列（一份消息多方消费），一个队列也可以绑定多个交换机（聚合多种来源）。绑定关系可以在声明时创建，也可以在运行时动态增删，这正是 RabbitMQ"灵活性"的重要来源。

**路由键（Routing Key）**：生产者发送消息时指定的一个字符串，交换机据此决定转发目标。direct 与 topic 类型会用到它；fanout 会忽略它；headers 类型则改用消息头。

### 3.3 消息可靠性的三道防线

一条消息要真正「不丢」，必须连过三关，任何一关缺失都会丢：

```mermaid
sequenceDiagram
    participant P as Producer
    participant E as Exchange
    participant Q as Queue（durable）
    participant C as Consumer
    Note over P,E: 第一关：发布确认
    P->>E: basicPublish（persistent 消息）
    E->>Q: 路由到队列
    Q-->>P: Publisher Confirm（ack）
    Note over P: 未收到 confirm → 重发
    Note over Q: 第二关：持久化
    Q->>Q: 写磁盘（durable 队列 + persistent 消息）
    Note over Q,C: 第三关：消费确认
    C->>Q: basicConsume（autoAck=false）
    Q-->>C: 推送消息（受 basicQos 限流）
    C->>C: 业务处理
    alt 处理成功
        C->>Q: basicAck
        Q->>Q: 消息从队列移除
    else 处理失败
        C->>Q: basicNack / basicReject
        Q->>Q: requeue=true 重新入队<br/>requeue=false 进入死信交换机
    end
```

图解说明：

- 三关分别是**投递确认（生产端）→ 持久化（存储端）→ 手动 ack（消费端）**，消息在任意一关「掉链子」都会丢，且现象往往一模一样（消息莫名消失）。
- 第一关的 Confirm 是**异步**的：发送不等结果，靠回调通知，所以性能远好于事务；没收到 confirm 时由业务决定是否重发。
- 第二关的持久化只是「尽量不丢」：写盘需要时间，节点在刷盘前崩溃仍会丢，所以高可靠场景要叠加镜像/仲裁队列。
- 第三关必须 `autoAck=false` 才有意义；`autoAck=true` 时消息一投递就被移除，处理失败即永久丢失。
- `basicQos`（prefetch）在图中体现为「限流推送」：不让 Broker 把队列一次性全推给消费者，避免消费者内存被打爆。

**生产者侧：Publisher Confirm**

```java
// 开启发布确认（Spring AMQP 中为 publisher-confirm-type: correlated）
channel.confirmSelect();
channel.basicPublish("", QUEUE_NAME, null, message.getBytes());
// 异步监听确认结果
channel.addConfirmListener((deliveryTag, multiple) -> {
    System.out.println("消息已确认投递");
}, (deliveryTag, multiple) -> {
    System.out.println("消息投递失败，需重发");
});
```

**队列与消息侧：持久化**

```java
// 队列持久化（第二个参数 durable = true）
channel.queueDeclare(QUEUE_NAME, true, false, false, null);

// 消息持久化（MessageProperties.PERSISTENT_TEXT_PLAIN）
channel.basicPublish("", QUEUE_NAME, MessageProperties.PERSISTENT_TEXT_PLAIN, message.getBytes());
```

注意：持久化只是"尽量不丢"——消息写入磁盘也需要时间，节点在刷盘前崩溃仍可能丢失；真正的高可靠需要持久化 + 确认 + 镜像/仲裁队列 + 集群共同保证。

**消费者侧：手动 Ack 与限流**

```java
// 关闭自动 ack（autoAck = false），处理成功后再手动确认
channel.basicConsume(QUEUE_NAME, false, new DefaultConsumer(channel) {
    @Override
    public void handleDelivery(String consumerTag, Envelope envelope,
                               AMQP.BasicProperties properties, byte[] body) throws IOException {
        try {
            process(new String(body, StandardCharsets.UTF_8));
            channel.basicAck(envelope.getDeliveryTag(), false);   // 确认，可批量
        } catch (Exception e) {
            // 拒绝并选择是否重新入队；不重回队列则可进入死信队列
            channel.basicNack(envelope.getDeliveryTag(), false, false);
        }
    }
});

// 限流：一次最多预取 10 条未确认消息，避免消费者被打爆
channel.basicQos(10);
```

`basicQos`（prefetch）非常关键：默认不限制时，Broker 会把队列里的消息一次性全推给消费者，容易造成消费者内存溢出与负载不均。

### 3.4 死信队列与延迟队列

消息在以下情况会变成"死信"（Dead Letter）：被 `basicNack`/`basicReject` 且 `requeue=false`、消息 TTL 到期、队列长度超限被丢弃。配置死信交换机后，死信会被转发到指定队列，从而实现：

- **统一异常处理**：把处理失败的消息集中到死信队列，人工排查或告警；
- **重试机制**：死信队列再绑定回原队列（配合 TTL 实现阶梯式重试）；
- **延迟队列**：利用 TTL + 死信交换机实现"延迟 N 秒消费"（也可使用社区延迟插件，注意版本兼容性）。

死信从产生到被处理的完整流转，以及用它实现延迟队列的原理：

```mermaid
stateDiagram-v2
    [*] --> 正常队列: 消息入队
    正常队列 --> 正常队列: 消费者 nack 且 requeue=true
    正常队列 --> 死信交换机: nack/reject 且 requeue=false
    正常队列 --> 死信交换机: TTL 到期
    正常队列 --> 死信交换机: 队列长度超限被丢弃
    死信交换机 --> 死信队列: 按 x-dead-letter-routing-key 路由
    死信队列 --> 人工排查: 集中告警与补偿
    人工排查 --> [*]
    note right of 正常队列
        延迟队列 = 正常队列（设 TTL，不消费）
        + 死信交换机 + 真正消费的队列
    end note
```

图解说明：

- 变成死信只有三条路径：**被拒绝且不重入队**、**TTL 到期**、**队列超长被挤出**，三者最终都汇向同一个死信交换机。
- 死信交换机本身也是普通交换机，需要有队列绑定它，否则死信同样会被丢弃——这是配置死信时最容易漏的一步。
- 「延迟队列」不是内置能力，而是**用「正常队列 TTL + 死信转发」拼出来的**：消息先在一个不消费的队列里躺到 TTL 到期，再被转到真正的业务队列。
- 这种拼法有个已知坑：TTL 是**队列级**的，同一队列里所有消息过期时间一致；若要任意延迟，需用社区延迟插件或按延迟档位分多个队列。

### 3.5 集群与高可用

- **普通集群**：多个节点通过 Erlang Cookie 组成集群，队列元数据在所有节点可见，但**队列数据只存在于声明它的那个节点**（classic 队列），因此单节点故障会导致该队列不可用；
- **镜像队列（Mirrored Queue）**：把队列数据同步到多个节点，主节点故障后从节点提升为主；3.x 之后官方已不推荐，4.x 中经典镜像队列已被移除，**以具体版本为准**；
- **仲裁队列（Quorum Queue）**：基于 Raft 的一致性队列，只要多数节点存活即可读写，是官方推荐的高可用方案；
- **负载均衡**：客户端连接任意节点即可，但高可用通常配合 HAProxy/Nginx 做故障转移，或使用客户端的节点发现能力。

```text
普通集群（classic 队列）—— 元数据全网可见，数据只在本地
   node1（队列 Q 在此）        node2                 node3
   ┌──────────────┐        ┌──────────────┐     ┌──────────────┐
   │  Q 的数据     │        │ 只有元数据    │     │ 只有元数据    │
   │  Q 的消息     │        │ 无 Q 的消息   │     │ 无 Q 的消息   │
   └──────────────┘        └──────────────┘     └──────────────┘
        ↑ node1 挂掉 → Q 不可用（消息读不到）

镜像队列（Mirrored Queue）—— 主节点数据同步到镜像节点
   node1（Leader）  ──同步──>  node2（Mirror）  ──同步──>  node3（Mirror）
   ┌──────────────┐          ┌──────────────┐         ┌──────────────┐
   │ Q 完整数据    │          │ Q 副本        │         │ Q 副本        │
   └──────────────┘          └──────────────┘         └──────────────┘
        ↑ Leader 挂掉 → 镜像提升为主（官方已不推荐，4.x 移除）

仲裁队列（Quorum Queue）—— 基于 Raft，多数派存活即可读写
   node1（Leader）  <──Raft 日志复制──>  node2（Follower）
        │                                    │
        └────────────> node3（Follower） <────┘
   ┌──────────────┐          ┌──────────────┐         ┌──────────────┐
   │  Q（Leader）  │          │  Q（Follower）│         │  Q（Follower）│
   └──────────────┘          └──────────────┘         └──────────────┘
        ↑ 挂掉任意 1 个节点，剩余 2 个仍构成多数派，服务不中断
```

图解说明：

- 三张图对应三种「你以为的高可用」：**普通集群只是元数据共享**（队列数据仍在单节点，该节点挂了队列就不可用），这是最常见的误解。
- 镜像队列把数据同步到多个节点，主挂后镜像升主，但它的一致性与故障恢复行为在新版本中已被官方弃用。
- 仲裁队列基于 Raft，只要**多数派存活**就能继续读写，因此节点数必须是奇数（通常 3 或 5），且对节点故障的容忍度是「挂掉少数派」。
- 无论哪种，客户端通常都要配合 HAProxy/Nginx 或客户端节点发现做**连接层故障转移**——队列可用不等于客户端连得上。

## 四、典型示例

### 4.1 Java 原生客户端：direct 直连

```java
import com.rabbitmq.client.*;
import java.nio.charset.StandardCharsets;

public class DirectDemo {
    private static final String QUEUE = "hello";

    public static void main(String[] args) throws Exception {
        // 1. 建立连接（生产环境应复用 Connection，Channel 线程不安全、应每线程一个）
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        factory.setPort(5672);
        factory.setUsername("app_user");
        factory.setPassword("app_pass");
        try (Connection conn = factory.newConnection();
             Channel channel = conn.createChannel()) {

            // 2. 声明队列：durable=true 持久化，exclusive=false 非独占，autoDelete=false
            channel.queueDeclare(QUEUE, true, false, false, null);

            // 3. 发送消息（发送到默认交换机，路由键=队列名）
            String msg = "Hello RabbitMQ";
            channel.basicPublish("", QUEUE,
                    MessageProperties.PERSISTENT_TEXT_PLAIN,
                    msg.getBytes(StandardCharsets.UTF_8));
            System.out.println("已发送: " + msg);

            // 4. 消费消息：autoAck=false 手动确认，basicQos 限流
            channel.basicQos(1);
            channel.basicConsume(QUEUE, false, new DefaultConsumer(channel) {
                @Override
                public void handleDelivery(String tag, Envelope env,
                                           AMQP.BasicProperties props, byte[] body) throws java.io.IOException {
                    String text = new String(body, StandardCharsets.UTF_8);
                    System.out.println("收到: " + text);
                    channel.basicAck(env.getDeliveryTag(), false);  // 处理成功再确认
                }
            });

            Thread.sleep(5000);  // 演示用，等待消费；实际项目由框架托管
        }
    }
}
```

### 4.2 topic 订阅模型示例

```java
// 声明 topic 交换机
channel.exchangeDeclare("order_topic", BuiltinExchangeType.TOPIC, true);

// 不同业务方各自建队列并用通配符绑定
channel.queueDeclare("sms_queue", true, false, false, null);
channel.queueBind("sms_queue", "order_topic", "order.*.created");   // 匹配 order.pay.created 等

channel.queueDeclare("risk_queue", true, false, false, null);
channel.queueBind("risk_queue", "order_topic", "order.#");          // 匹配所有 order 开头

// 发送
channel.basicPublish("order_topic", "order.pay.created", null, "订单已支付".getBytes());
```

输出说明：`sms_queue` 与 `risk_queue` 都会收到这条消息，而路由键为 `order.pay.refund` 的消息只有 `risk_queue` 收到。

### 4.3 常用运维命令

```bash
# 查看服务状态、队列、交换机、绑定
rabbitmqctl status
rabbitmqctl list_queues name messages consumers
rabbitmqctl list_exchanges
rabbitmqctl list_bindings

# 用户与权限（最小权限原则）
rabbitmqctl add_user app_user app_pass
rabbitmqctl set_permissions -p / app_user ".*" ".*" ".*"
rabbitmqctl set_user_tags app_user monitoring
rabbitmqctl delete_user guest          # 生产环境建议删除默认 guest

# 虚拟主机
rabbitmqctl add_vhost /shop
rabbitmqctl list_vhosts

# 插件管理
rabbitmq-plugins list
rabbitmq-plugins enable rabbitmq_management
```

## 五、常见问题与注意事项

1. **消息丢失**：分别检查生产者确认、交换机/队列/消息持久化、消费者手动 ack 三段；任意一段缺失都会丢。
2. **消息重复消费**：生产者重试、消费者 ack 失败或超时都会导致重复投递。业务侧必须做**幂等**（唯一业务单号 + 去重表或 Redis 标记）。
3. **消息堆积**：先看是消费者挂了还是消费慢；处理手段包括增加消费者实例、开启 prefetch 限流、排查消费逻辑里的慢 IO、必要时先"扩容消费者 + 临时跳过历史消息"。
4. **交换机不存消息**：没有队列绑定时消息直接丢弃；用 `mandatory=true` + ReturnListener 或备用交换机（alternate-exchange）兜底。
5. **顺序性**：一个队列有多个消费者时无法保证顺序；需要顺序时使用单消费者（`x-single-active-consumer`）或按业务键拆分队列。
6. **自动 ack 的风险**：`autoAck=true` 时消息一投递就被移除，消费者处理失败就永久丢失。核心业务务必手动 ack。
7. **prefetch 设置**：默认不限流，容易把消费者打爆；建议按"处理耗时 × 目标并发"设定一个合理值。
8. **不要用事务（txSelect/txCommit）**：性能极差，用 Publisher Confirm 替代。
9. **权限粒度只在 vhost**：跨业务隔离必须靠 vhost，不能只靠用户名区分。
10. **经典镜像队列已不推荐**：新版本应使用仲裁队列；集群方案与可用特性随版本变化，**以具体版本为准**。
11. **连接与信道**：Connection 建立成本高应复用；Channel 线程不安全，不要多线程共用一个 Channel。
12. **监控**：关注队列深度（messages ready）、未确认消息数、消息流入流出速率、消费者数量；这些在 Management 界面与 Prometheus 插件中都能拿到。

## 六、小结

RabbitMQ 是一个基于 AMQP 0-9-1、由 Erlang 实现的开源消息中间件，它在"生产者—交换机—队列—消费者"的模型中多了一层**交换机**抽象，从而把"发消息"和"收消息"彻底解耦：生产者只管投递到交换机并给出路由键，交换机按 direct/fanout/topic/headers 四种规则分发到通过**绑定**关联的队列，**虚拟主机**则提供了多租户级别的权限隔离。

它解决的核心问题是**异步、解耦、削峰与分发**，但代价是需要额外处理可靠性（确认 + 持久化 + ack + 仲裁队列）、重复消费（幂等）、顺序性与堆积监控。用好 RabbitMQ 的关键不在于 API，而在于**根据业务特点选对交换机类型与绑定设计**，并把可靠性三段（生产、存储、消费）都落到配置上。版本方面，队列类型与集群方案的演进较快（如镜像队列向仲裁队列的过渡），具体行为请以所使用版本的官方文档为准。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-introduction-2.md)
- [elasticsearch-介绍](elasticsearch-introduction.md)
- [elasticsearch-安装](elasticsearch-install.md)
- [mongodb-介绍](mongodb-introduction.md)
- [mongodb-安装](mongodb-install.md)
