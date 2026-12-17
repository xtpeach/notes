---
title: 分布式通信架构
notebook: 专业路线
section: 架构师技术栈 / 分布式架构
source: OneNote 本地全文索引导出
---

# 分布式通信架构

> **一句话**：分布式通信要解决三个问题——**用什么协议**（TCP 自定义 / HTTP / gRPC）、**怎么编码**（序列化）、**怎么保证传输可靠又高效**（连接管理、粘包拆包、异步 IO）。这三者决定了调用链的延迟下限。

## 通信协议的选择

```mermaid
flowchart TD
    A[选择通信协议] --> B{需要跨语言?}
    B -->|是| C{性能敏感?}
    C -->|是| D[gRPC<br/>HTTP/2 + Protobuf]
    C -->|否| E[REST + JSON<br/>最通用]
    B -->|否| F{是 Java 生态<br/>且要丰富治理?}
    F -->|是| G[Dubbo<br/>自定义 TCP]
    F -->|否| H{需要流式传输?}
    H -->|是| D
    H -->|否| I{调试友好优先?}
    I -->|是| E
    I -->|否| J[自定义 TCP + 二进制序列化]
```

图解说明：

- 决策的第一层是**是否跨语言**：跨语言时 Protobuf/gRPC 几乎是唯一正确答案，因为 IDL 天然定义了接口契约。
- 第二层是**性能要求**：文本协议（JSON）的序列化开销和体积都明显大于二进制。
- 第三层是**是否需要流式**（双向流、服务端推送、大文件传输）：gRPC 基于 HTTP/2，天然支持流。
- 自定义 TCP 协议性能最好但要自己实现所有东西（编解码、连接管理、服务发现、负载均衡），一般只在自研 RPC 框架里用。

### 协议对比

| 维度 | REST/HTTP1.1 + JSON | gRPC（HTTP/2 + Protobuf） | 自定义 TCP 二进制 |
|---|---|---|---|
| 序列化 | JSON（文本） | Protobuf（二进制） | 自选 |
| 多路复用 | 无（需连接池） | 有（HTTP/2 帧） | 需自实现 |
| 流式 | 需 SSE/WebSocket | 原生支持四种流模式 | 需自实现 |
| 跨语言 | 极好 | 好（需生成代码） | 差（要每语言实现） |
| 调试 | 极好（curl 即可） | 中（需 grpcurl） | 差（需专门工具） |
| 浏览器直连 | 可以 | 需 gRPC-Web 代理 | 不行 |
| 性能 | 中 | 高 | 最高 |
| 生态治理 | 依赖网关/Spring Cloud | 依赖服务网格或自配 | 完全自建 |

图解说明（表格）：

- JSON 最大的优势是**可调试性和通用性**：浏览器、移动端、任何语言都能直接调。
- gRPC 的 HTTP/2 多路复用解决了 HTTP/1.1 的队头阻塞，一条连接上并发多个请求。
- 自定义 TCP 性能最高但**每种语言都要实现一遍编解码和框架**，维护成本极高。
- 实际项目常见组合：**对外网关用 REST，内部服务间用 gRPC/Dubbo**。

## 序列化

### 常见序列化对比

| 方案 | 类型 | 体积 | 速度 | 跨语言 | 可读性 | 兼容性 |
|---|---|---|---|---|---|---|
| JSON | 文本 | 大 | 慢 | 极好 | 极好 | 好 |
| Protobuf | 二进制 | 小 | 快 | 好 | 差 | 好（字段编号） |
| Thrift | 二进制 | 小 | 快 | 好 | 差 | 好 |
| Kryo | 二进制 | 小 | 很快 | 差（Java） | 差 | 差（类结构敏感） |
| Hessian | 二进制 | 中 | 中 | 中 | 差 | 中 |
| Java 原生序列化 | 二进制 | 大 | 慢 | 差 | 差 | 差 |

图解说明（表格）：

- **Protobuf 的兼容性最好**：靠字段编号做向前向后兼容，加字段不破坏旧客户端。
- **Kryo 速度最快但最危险**：它依赖 Java 类结构，类字段增删改都可能导致反序列化失败，且不支持跨语言。
- **Java 原生序列化基本不要用**：体积大、慢、有安全隐患（反序列化漏洞）、不支持跨语言。
- JSON 的体积和速度劣势在内部高频调用下会被放大，所以内部 RPC 倾向二进制。

### 为什么 Protobuf 又小又快

```text
JSON（文本）
  {"user_id":12345,"name":"张三","age":30}
  每个字段名都要传输，数字要转成字符，括号引号都是开销
  ⇒ 约 45 字节，且解析要逐字符扫描

Protobuf（二进制）
  message User { int64 user_id = 1; string name = 2; int32 age = 3; }
  编码结果（示意）：
    08 39      → 字段 1 (user_id) varint 12345
    12 06 E5 BC A0 E4 B8 89  → 字段 2 (name) 长度 6 + UTF-8 字节
    18 1E      → 字段 3 (age) varint 30
  ⇒ 约 15 字节，字段名不传输（只传编号），数字用 varint 压缩

关键机制：
  1. Tag = (字段编号 << 3) | wire type  → 字段名不占空间
  2. Varint 编码：小数字占 1 字节，大数字才占多字节
  3. 定长/变长选择：fixed32/64 用于大数值更高效
  4. 未知字段跳过：解析器遇到不认识的编号可按 wire type 跳过 → 向前兼容
```

图解说明：

- Protobuf 省空间的第一招是**只传字段编号不传字段名**，第二招是 **varint 变长编码**（小数值只占 1~2 字节）。
- **wire type** 让解析器在不认识字段时也能按类型跳过，这是向前兼容（老客户端读新消息）的基础。
- 代价是**不可读**：排查问题必须用工具解码，不能直接看日志。
- 另一个容易忽略的坑：Protobuf 里 `int32` 默认不编码负数（用 varint 会占 10 字节），负数要用 `sint32`/`sint64`。

### 序列化的安全与兼容

```text
兼容性问题（版本演进）
  加字段：旧版本客户端会跳过未知字段 ✓（要求新字段是 optional 或有默认值）
  删字段：要用 reserved 保留编号，防止编号被复用导致解析错乱
  改类型：不兼容（wire type 变了）✗
  改字段名：Protobuf 不受影响（认编号），JSON 会出问题 ✗

安全问题
  反序列化漏洞：攻击者构造恶意字节流触发任意代码执行
  ✓ 禁止使用 Java 原生序列化（ObjectInputStream）
  ✓ 反序列化前做长度校验、白名单类型限制
  ✓ Kryo 要注册类白名单（setRegistrationRequired）
  ✓ JSON 库要防深度嵌套导致的栈溢出
```

图解说明：

- 字段编号**一旦发布就绝不能复用**：用 `reserved` 关键字标记已删除的编号和名字。
- Java 原生反序列化是最著名的漏洞来源（Log4Shell 之外的历史案例一大半来自它）。
- Kryo 默认不要求注册类，这意味着可以反序列化任意类——必须显式开启注册要求。
- JSON 的深度嵌套攻击（嵌套一万层对象）会让递归解析器栈溢出，库层面要有限制。

## 网络层设计

### TCP 粘包拆包

TCP 是字节流，没有消息边界，所以任何自定义协议都必须自己定边界。

```text
三种定界方式

1. 定长消息
   ┌────────┐┌────────┐┌────────┐
   │  16B   ││  16B   ││  16B   │
   └────────┘└────────┘└────────┘
   ✓ 实现最简单  ✗ 不灵活，浪费空间

2. 分隔符
   ┌───────────────┐┌───────────────┐
   │  消息体        ││  消息体        │
   └───────────────┘└───────────────┘
   （消息末尾紧跟分隔符，例如换行符或特定字节序列）
   ✓ 灵活  ✗ 消息体里出现分隔符要转义，解析慢（要逐字节找）

3. 长度前缀（最常用）
   ┌──────┬──────────┬──────────────┐
   │ 魔数  │ 长度字段  │   消息体      │
   │ 2B   │ 4B       │   N B        │
   └──────┴──────────┴──────────────┘
   ✓ 解析快、灵活  ✗ 长度字段必须可靠（要防恶意大长度）

长度前缀协议的完整头：
   magic(2) + version(1) + type(1) + requestId(8) + length(4) + body
   ✓ magic 用于快速校验（非法连接立即断开）
   ✓ version 支持协议演进
   ✓ requestId 支持异步响应匹配（多路复用）
   ✓ length 要设最大上限，防 OOM 攻击
```

图解说明：

- **长度前缀是工业界主流**：Dubbo、gRPC（HTTP/2 帧）、Kafka、Redis RESP 变体都用了类似思路。
- 长度字段是安全边界：必须校验**最大长度**，否则攻击者发一个 length=2GB 的包会让服务端申请巨大内存直接 OOM。
- `requestId` 是实现**异步多路复用**的关键：一条连接上可以并发多个请求，靠 requestId 把响应和请求对上。
- `magic` 让服务端能快速识别非法协议（比如 HTTP 请求打到自定义端口）并立即关闭连接。

### Netty 的编解码

```mermaid
classDiagram
    class ByteToMessageDecoder {
        <<abstract>>
        +decode(ctx, in, out)
    }
    class LengthFieldBasedFrameDecoder {
        +maxFrameLength
        +lengthFieldOffset
        +lengthFieldLength
        +lengthAdjustment
        +initialBytesToStrip
    }
    class MessageToByteEncoder~T~ {
        <<abstract>>
        +encode(ctx, msg, out)
    }
    class MessageToMessageDecoder {
        <<abstract>>
        +decode(ctx, msg, out)
    }
    ByteToMessageDecoder <|-- LengthFieldBasedFrameDecoder
    ByteToMessageDecoder <|-- MessageToMessageDecoder
    class ChannelPipeline {
        +addLast(handlers)
    }
    ChannelPipeline "1" *-- "many" ByteToMessageDecoder
    ChannelPipeline "1" *-- "many" MessageToByteEncoder
```

```text
Netty pipeline 中的解码链（入站方向）

  socket ──► [LengthFieldBasedFrameDecoder] ──► [自定义解码器] ──► [业务 Handler]
              按长度切出完整帧                  字节 → 业务对象      业务处理

  出站方向（反向）

  [业务 Handler] ──► [自定义编码器] ──► [LengthFieldPrepender] ──► socket
                     业务对象 → 字节      加长度头

  四个关键参数（LengthFieldBasedFrameDecoder）：
    lengthFieldOffset   长度字段从第几个字节开始
    lengthFieldLength   长度字段占几个字节
    lengthAdjustment    长度值是否需要修正（是否含头部）
    initialBytesToStrip 解码后跳过前几个字节（通常跳过整个头）
```

图解说明：

- `LengthFieldBasedFrameDecoder` 是 Netty 内置的长度前缀解码器，四个参数覆盖了绝大多数协议格式。
- 解码器必须**能处理半个包**：数据不够时 `decode` 直接 return，等下次数据到来继续（Netty 会累积缓冲区）。
- 出站要配对使用 `LengthFieldPrepender`（自动加长度头）或在自定义编码器里自己写。
- 解码链可以叠加多层：先切帧、再反序列化、再做协议版本分发。

### 连接管理

```text
长连接 vs 短连接
  短连接：每次请求建连 + 挥手
    ✗ 每次多 1~2 个 RTT，TIME_WAIT 堆积
    ✓ 简单，无连接状态管理
  长连接：连接复用
    ✓ 摊薄建连成本，适合高频调用
    ✗ 需要心跳保活、连接池、故障重连

连接池设计要点：
  1. 每个目标实例一条（或几条）长连接
  2. 心跳检测死连接（应用层 ping/pong）
  3. 空闲连接回收，避免资源泄漏
  4. 写失败/读超时 → 关闭并重连
  5. 上游/下游都要设置 socket 超时（SO_TIMEOUT）

多路复用：
  一条连接上并发多个请求，靠 requestId 匹配响应
  ✓ 大幅减少连接数
  ✗ TCP 层队头阻塞仍在（一个包丢失会阻塞所有请求）
  ⇒ HTTP/2 用帧 + 流缓解，但 TCP 层的队头阻塞无法消除
    ⇒ QUIC（HTTP/3）在 UDP 上彻底解决
```

图解说明：

- 长连接是 RPC 的必然选择，但**必须有应用层心跳**：TCP 的 keepalive 默认 2 小时才探测，根本来不及发现死连接。
- 连接池的关键是「每个实例几条连接」：太少无法并发，太多浪费文件描述符，通常按 CPU 核数配置。
- 多路复用减少连接数很有效，但 **TCP 队头阻塞是协议层面的限制**：丢一个包会让整条连接上所有流都等待。
- 这是 HTTP/3（QUIC）存在的核心理由：把重传和流隔离做在传输层，每个流独立。

### 异步与背压

```mermaid
sequenceDiagram
    participant C as 客户端
    participant P as 客户端线程池
    participant N as Netty IO 线程
    participant S as 服务端
    Note over C,N: 同步调用：业务线程阻塞等待
    C->>P: 提交请求
    P->>N: 写请求
    N->>S: 网络传输
    S-->>N: 响应
    N-->>P: 回调唤醒
    P-->>C: 返回结果
    Note over C,N: 异步调用：返回 Future/回调
    C->>N: 写请求，立即返回 Future
    C->>C: 继续做别的事
    N->>S: 网络传输
    S-->>N: 响应
    N->>C: 回调 complete(future)
```

```text
背压（Backpressure）
  问题：生产者快于消费者 → 缓冲区无限增长 → OOM

  防御层次：
    1. 应用层限流（令牌桶）—— 最直接
    2. Netty Channel.isWritable() / 水位线 —— 写入过快时暂停
    3. 有界队列 + 拒绝策略 —— 满了就快速失败
    4. 消息中间件的堆积告警 —— 异步链路的背压
```

图解说明：

- 同步调用的本质是「业务线程被阻塞在等响应上」，线程池大小决定了并发上限。
- 异步调用把等待时间还给了业务线程，同一线程可以处理多个请求，**吞吐更高但编程更复杂**（回调地狱、异常处理分散）。
- 背压是异步系统最容易忽略的问题：没有背压，慢下游会把上游的内存撑爆。
- Netty 的 `isWritable()` 是 IO 层的背压信号：写入超过高水位时变成 false，业务要暂停写入直到恢复。
- 实践建议：**同步优先**，只有明确存在高并发等待时才上异步。

## gRPC 详解

### 四种调用模式

```text
1. Unary（一元）：一问一答
   client ──request──► server
   client ◄─response── server
   最常用，等价于普通 RPC

2. Server Streaming：一次请求，多次响应
   client ──request──► server
   client ◄─stream──── server   （持续推送，如订阅、导出）
   适用：分批返回大结果集、实时推送

3. Client Streaming：多次请求，一次响应
   client ──stream────► server   （持续上传）
   client ◄─response── server
   适用：批量上传、聚合统计

4. Bidirectional Streaming：双向流
   client ◄══stream══► server
   适用：实时聊天、协同编辑、游戏状态同步
```

图解说明：

- Unary 覆盖 80% 的场景；流式模式是 gRPC 相对普通 RPC 框架的最大差异点。
- Server Streaming 适合「结果集很大但不想一次传完」或者「服务端主动推送」。
- Client Streaming 适合客户端分批上传，最后服务端汇总返回（比单个大请求更省内存）。
- 双向流让两端都可以随时发消息，是长连接类业务（IM、协同）的理想模型。
- 流式模式下要特别注意**流控和超时**：流可能长时间不关闭，要设置 deadline 和最大消息大小。

### gRPC 的关键特性

```text
Deadline / Timeout（请求级超时传播）
  客户端设置 deadline → 通过 HTTP/2 header 传给服务端
  → 服务端在处理过程中能检查 "ctx.isCancelled()"
  ⇒ 避免「客户端早超时了，服务端还在干活」
  这是分布式调用链超时收敛的正确做法

Metadata（元数据）
  相当于 HTTP header，传递 traceId、鉴权 token、灰度标记

Interceptor（拦截器）
  客户端/服务端两侧都有，对应普通框架的 Filter
  用于：鉴权、日志、链路追踪、限流、重试

负载均衡
  gRPC 默认用「子通道」机制，连接是长连接
  ⇒ 简单的轮询 LB 在连接建立时就固定了后端，后续请求都发到同一后端
  ⇒ 需要客户端侧负载均衡（配合服务发现），或用 L7 代理（Envoy）
```

图解说明：

- **Deadline 传播是 gRPC 的杀手级特性**：它让超时能在整条调用链上逐层收敛，这正是防止重试风暴的基础。
- Metadata 是分布式治理的通用载体：traceId、灰度标记、租户 ID 都通过它传递。
- gRPC 的长连接特性让**服务端负载均衡失效**（请求不会重新分发），这是实践中踩坑最多的点，必须用客户端 LB 或 L7 代理。
- 拦截器要双向都装：客户端拦截器做 traceId 注入和重试，服务端拦截器做鉴权和日志。

## HTTP 与 REST 的位置

```text
REST 仍然是最合适的场景：
  ✓ 对外开放 API（浏览器、移动端、第三方）
  ✓ 需要 CDN 缓存（HTTP 语义天然支持缓存）
  ✓ 调试和运维友好（curl、浏览器、网关日志）
  ✓ 无需客户端代码生成，任何语言都能调

REST 的性能优化手段：
  1. HTTP/2（多路复用、头部压缩）
  2. 连接池 + Keep-Alive
  4. gzip 压缩响应体（JSON 压缩率很高）
  5. 精简字段（用 ?fields= 控制返回字段）
  6. 用 Protobuf + gRPC-Gateway 兼得 REST 与 gRPC
```

图解说明：

- REST 的价值不在性能而在**通用性和可缓存性**，这是它长期无法被 gRPC 取代的原因。
- gRPC-Gateway 是常见折中：内部用 gRPC，对外自动生成 REST 接口（通过注解转换）。
- JSON 压缩率很高（通常能压到 1/5~1/10），所以压缩是 REST 最划算的优化。
- CDN 缓存只能用于 GET + 无状态接口，这是 REST 的天然优势，gRPC 做不到。

## 通信可靠性

```text
超时设计（逐层收敛）
  网关 3000ms > 服务A 2000ms > 服务B 1000ms > DB 500ms
  ✗ 上游 1s、下游 3s → 下游白干活且占用资源

重试
  只重试「可重试」错误：连接拒绝、超时、503
  不重试：4xx、参数错误、业务异常
  必须带幂等（否则重试造成重复）
  必须带退避抖动（避免惊群）
  必须有重试预算（全局重试比例上限）

熔断（下游持续失败时快速失败）
  错误率/慢调用率超阈值 → 打开熔断器
  熔断期间直接返回降级结果
  半开状态放少量请求试探恢复

降级
  返回兜底数据（默认值、缓存旧值、静态页）
  关闭非核心功能保核心
```

图解说明：

- 超时收敛是通信可靠性最基础也最有效的手段，配置时一定要**从外到内递减**。
- 重试的三个前提缺一不可：幂等、可重试错误判断、退避抖动；缺任何一条都会放大故障。
- 熔断是「主动放弃」的艺术：与其让线程都卡在超时的下游上，不如立刻失败让上游走降级。
- 降级要**提前准备兜底数据**：没有兜底数据的降级等于直接返回错误。

## 常见误区

- **「gRPC 一定比 REST 快」**：内部高频调用下优势明显，但对外 API、缓存友好场景 REST 更合适。
- **「序列化格式越快越好」**：Kryo 最快但兼容性最差、跨语言无能力，选型要看演进需求。
- **「用了长连接就无需心跳」**：TCP keepalive 探测间隔太长，必须有应用层心跳。
- **「多路复用能解决队头阻塞」**：HTTP/2 缓解了应用层的队头阻塞，但 TCP 层的队头阻塞依然存在。
- **「超时设大一点更安全」**：超时太长会让调用方线程被长期占用，最终拖垮整个服务。

## 相关笔记

- [分布式协调服务](distributed-coordination-service.md)
- [分布式实战](distributed-practice.md)
- [分布式导论](distributed-introduction.md)
- [分布式并发编程](distributed-concurrent-programming.md)
- [分布式搜索引擎](distributed-search-engine.md)
- [高性能web容器](high-performance-web-container.md)
- [分布式架构基础](distributed-architecture-basics.md)
- [分布式治理服务](distributed-governance-service.md)
- [分布式消息中间件](distributed-message-middleware.md)
