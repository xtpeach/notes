---
title: 高性能web容器
notebook: 专业路线
section: 架构师技术栈 / 分布式架构
source: OneNote 本地全文索引导出
---

# 高性能web容器

> **一句话**：Web 容器的性能上限由「线程模型 + I/O 模型」决定——阻塞 I/O 一请求一线程会被线程数和上下文切换拖死，Reactor + NIO 用少量线程驱动海量连接，再叠加零拷贝把 CPU 从内存拷贝里解放出来。

## 从 BIO 到 NIO：三次演进

```mermaid
flowchart TD
    A[BIO 阻塞式<br/>一连接一线程] --> A1[线程数 = 连接数<br/>内存与切换开销爆炸]
    A1 --> B[线程池化 BIO]
    B --> B1[连接数仍受限<br/>空闲连接也占线程]
    B1 --> C[NIO 多路复用<br/>Selector + 非阻塞 Channel]
    C --> C1[一个线程监听成千上万连接<br/>就绪才处理]
    C1 --> D[Reactor 模式<br/>事件驱动 + 线程职责分离]
    D --> D1[主从 Reactor<br/>accept 与 read/write 分离]
    D1 --> E[AIO / 异步回调<br/>内核完成后直接回调]
    E --> E1[Linux 上收益有限<br/>实际仍多用 epoll 模拟]
```

图解说明：

- BIO 的问题不在「慢」而在「贵」：每个连接一个线程，线程栈内存 + 上下文切换在万级连接下就是灾难。
- 线程池化只是缓解，空闲连接（长连接、慢客户端）依然占着线程不放，线程池很快被打满。
- NIO 的关键是**多路复用**：把「等数据就绪」和「读写数据」解耦，一个 Selector 线程可以同时盯上万个 Channel。
- AIO 在 Linux 上几乎没有收益，因为底层实现仍基于 epoll 加线程池模拟，且编程模型复杂，Netty 因此放弃了它。

### 线程模型对比

| 维度 | 阻塞 BIO（每连接一线程） | 单 Reactor 单线程 | 主从 Reactor 多线程 |
|---|---|---|---|
| 并发连接上限 | 受线程数限制（千级） | 受单线程 CPU 限制 | 万级及以上 |
| CPU 利用率 | 线程切换开销大 | 单核，浪费多核 | 多核充分利用 |
| 阻塞敏感度 | 极高（一次阻塞只影响一个连接） | 极高（一次阻塞全体卡住） | 中（业务需自行投递到业务线程池） |
| 典型实现 | 早期 Tomcat | Redis（单线程事件循环） | Netty、Tomcat NIO、Nginx |
| 适用场景 | 连接少、请求重 | 纯内存操作、无阻塞调用 | 通用 RPC / 网关 |

图解说明（表格）：

- 「阻塞敏感度」是选型时最容易忽略的一列：单线程 Reactor 性能很高，但只要有一个操作阻塞（比如同步查数据库），整个服务就停摆。
- Redis 用单线程 Reactor 是因为它**只做内存操作且无阻塞调用**，这样避免了锁竞争；换成任何带网络 I/O 的业务都不能照抄。
- 主从 Reactor 把 accept（快、不阻塞）和 read/write（慢、可能阻塞）分给不同的线程池，是目前工业界的事实标准。
- 「多线程」不等于「每个请求一个线程」，主从 Reactor 里 I/O 线程通常只有几个（等于核数），业务耗时操作要显式投递到业务线程池。

## Reactor 模式详解

### 主从 Reactor 结构

```text
                        ┌─────────────────────────────┐
   新连接 ───────────►  │  mainReactor (1 个线程)      │
                        │  Selector 只监听 OP_ACCEPT    │
                        └──────────────┬──────────────┘
                                       │ 注册到 subReactor
            ┌──────────────────────────┼──────────────────────────┐
            ▼                          ▼                          ▼
   ┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐
   │ subReactor-1    │        │ subReactor-2    │        │ subReactor-N    │
   │ Selector        │        │ Selector        │        │ Selector        │
   │ OP_READ/WRITE   │        │ OP_READ/WRITE   │        │ OP_READ/WRITE   │
   │ 绑定若干 Channel │        │ 绑定若干 Channel │        │ 绑定若干 Channel │
   └────────┬────────┘        └────────┬────────┘        └────────┬────────┘
            │  耗时业务                  │                          │
            ▼                            ▼                          ▼
   ┌──────────────────────────────────────────────────────────────────┐
   │              业务线程池 (EventExecutor / Worker)                  │
   │   解析协议 → 调用业务方法 → 生成响应 → 写回 ChannelFuture          │
   └──────────────────────────────────────────────────────────────────┘
```

图解说明：

- 上半部分是**I/O 层**：mainReactor 专职 accept，subReactor 专职读写，职责单一所以不容易成为瓶颈。
- 每个 Channel 从注册起就固定绑定一个 subReactor 线程，这个线程负责该连接的所有读写事件——**因此 Channel 的 handler 里不需要加锁**，这是 Netty 高性能的重要来源。
- 下半部分是**业务层**：一旦要做阻塞操作（查库、查缓存、调用下游），必须切换到业务线程池，否则会卡住同线程上的其他连接。
- 常见调优点：subReactor 线程数一般设为 CPU 核数（2 倍），业务线程池按任务类型分（CPU 密集 / IO 密集），两者不要混用。

### 一次请求在 Reactor 里的生命周期

```mermaid
sequenceDiagram
    participant C as 客户端
    participant M as mainReactor
    participant S as subReactor
    participant W as 业务线程池
    C->>M: TCP 三次握手完成
    M->>M: OP_ACCEPT 就绪 → accept()
    M->>S: 把新 Channel 注册到 subReactor
    Note over S: 后续该连接所有事件都由这个 subReactor 处理
    C->>S: 发送 HTTP 请求
    S->>S: OP_READ 就绪 → 读入 ByteBuf
    S->>S: pipeline 依次执行解码器
    S->>W: 投递完整请求到业务线程池
    W->>W: 业务处理（可能阻塞）
    W->>S: 返回响应对象
    S->>S: 编码 → 写入 socket 缓冲区
    S-->>C: 响应数据
```

图解说明：

- 整条链路里只有「业务处理」这一步允许阻塞，其余都在 I/O 线程上完成且必须无阻塞。
- 解码器（decoder）是 pipeline 里的关键：它负责解决 TCP 粘包/拆包，把字节流切成完整消息，否则业务层拿到的可能是半个请求。
- 「投递到业务线程池」这一步是性能分水岭：如果业务处理很快（纯内存计算），留在 I/O 线程反而更快（省一次线程切换）。
- 响应写回是异步的（ChannelFuture），写失败（对端已关闭）要在监听器里处理，否则异常会被静默吞掉。

## Netty 的核心抽象

```mermaid
classDiagram
    class EventLoopGroup {
        +register(Channel)
        +shutdownGracefully()
    }
    class EventLoop {
        +execute(Runnable)
        +schedule(Runnable, delay)
        +inEventLoop() bool
    }
    class Channel {
        +writeAndFlush(Object) ChannelFuture
        +pipeline() ChannelPipeline
        +close() ChannelFuture
    }
    class ChannelPipeline {
        +addLast(ChannelHandler)
        +addFirst(ChannelHandler)
    }
    class ChannelHandler {
        <<interface>>
        +handlerAdded()
        +handlerRemoved()
    }
    class ChannelInboundHandler {
        <<interface>>
        +channelRead(ctx, msg)
        +channelReadComplete(ctx)
        +exceptionCaught(ctx, cause)
    }
    class ChannelOutboundHandler {
        <<interface>>
        +write(ctx, msg, promise)
        +flush(ctx)
    }
    EventLoopGroup "1" *-- "many" EventLoop : 包含
    EventLoop "1" *-- "many" Channel : 绑定
    Channel "1" *-- "1" ChannelPipeline : 拥有
    ChannelPipeline "1" *-- "many" ChannelHandler : 链式组织
    ChannelHandler <|.. ChannelInboundHandler
    ChannelHandler <|.. ChannelOutboundHandler
```

图解说明：

- EventLoopGroup 是「一组 EventLoop」的容器；一个 EventLoop 本质是一个单线程的事件循环（Selector + 任务队列）。
- EventLoop 与 Channel 是**一对多且绑定不变**的关系：Channel 注册到哪个 EventLoop，终生就由它处理，这消除了并发写 Channel 的锁。
- ChannelPipeline 是双向链表，入站事件（读）从 head 向 tail 传播，出站事件（写）从 tail 向 head 传播。
- Inbound 和 Outbound 是两套接口，写自己的编解码器时要分清方向：解码是 Inbound，编码是 Outbound。
- `inEventLoop()` 用于判断当前是否在该 EventLoop 线程上，跨线程操作要靠它来决定是直接执行还是 `execute()` 投递。

### 堆内内存 vs 直接内存

```text
堆内缓冲区 (HeapByteBuf)
  分配在 JVM 堆上 → GC 可见，受 GC 压力
  优点：创建快，回收由 GC 负责，业务代码不易泄漏
  缺点：socket 写入前需拷贝到临时直接内存（多一次 copy）

直接缓冲区 (DirectByteBuf)
  分配在堆外内存 → 零拷贝写入 socket
  优点：写 socket 无需中转拷贝，I/O 性能更好
  缺点：分配/释放成本高（走 unsafe + Cleaner），需要引用计数管理

Netty 的选择：池化 + 引用计数（ReferenceCounted）
  ┌──────────────────────────────────────────────┐
  │ PooledByteBufAllocator                     │
  │  按大小分级缓存（Small / Normal / Huge）      │
  │  线程本地缓存 ThreadLocal → 减少锁竞争        │
  └──────────────────────────────────────────────┘
  refCnt: 1 → retain() → 2 → release() → 1 → release() → 0 回收
  忘记 release → 堆外内存泄漏
  多 release  → IllegalReferenceCountException
```

图解说明：

- 堆内内存的好处是「好管」，坏处是写入 socket 前 JVM 必须把数据先拷到一块堆外临时缓冲区——因为 GC 可能会移动堆内对象，而内核不能读会移动的内存。
- 直接内存省掉这次拷贝，但代价是分配和回收都要走 JNI/unsafe，比堆分配慢得多，所以必须**池化**才能真正划算。
- 引用计数是 Netty 的内存管理核心：`release()` 把计数减到 0 才归还池子。这不是 GC，而是**手动管理**，所以要严格遵循「谁最后用谁释放」。
- 排查堆外内存泄漏的常用手段是开启 Netty 的泄漏检测级别（SIMPLE/ADVANCED/PARANOID），它会在对象被 GC 后报告未释放的缓冲区及访问栈。

## 零拷贝

零拷贝不是说「完全不拷贝」，而是**减少用户态与内核态之间、以及内核内部的数据拷贝次数**。

### 传统 I/O 的拷贝路径

```text
传统 read + write（4 次拷贝 + 4 次上下文切换）

  用户空间            内核空间                    硬件
┌──────────┐      ┌──────────────┐          ┌─────────┐
│ 应用缓冲 │      │ 读缓冲区     │          │  磁盘   │
│          │      │ (Page Cache) │          │  网卡   │
└──────────┘      └──────────────┘          └─────────┘
     │ ④ write: 用户 → 内核 socket 缓冲
     │ ③ read : 内核 → 用户缓冲
     ▼                  ▲                       ▲
                        │ ② 内核读: DMA 磁盘→PageCache
                        │ ① 内核读: DMA 磁盘→PageCache

  ①② 磁盘→PageCache（DMA）
  ③   PageCache→用户缓冲（CPU 拷贝）  ← 可省
  ④   用户缓冲→Socket 缓冲（CPU 拷贝）  ← 可省
  ⑤   Socket 缓冲→网卡（DMA）

sendfile 优化后（2 次拷贝 + 2 次切换）
  磁盘 →(DMA)→ PageCache →(DMA)→ 网卡
  数据完全不进用户空间，用户态只传描述符（fd、偏移量、长度）

mmap + write（3 次拷贝）
  用户空间与 PageCache 共享同一块内存，省掉「PageCache→用户」这次拷贝
  但多一次缺页中断开销，且写时仍需拷到 socket 缓冲
```

图解说明：

- 传统路径里第 ③ ④ 两次拷贝是**纯浪费**：数据只是路过用户空间，应用并没有修改它。
- `sendfile` 是最彻底的方案：用户态只传文件描述符和范围，内核直接完成 PageCache → 网卡的数据搬运。
- `mmap` 是折中：把 PageCache 映射到用户地址空间，省一次拷贝，但**涉及缺页中断和内存映射开销**，小文件未必比 read 更快。
- 需要注意的是 `sendfile` 的两个前提：数据不需要在用户态加工（否则必须拷出来），以及内核支持 `splice`/`sendfile`。
- Java 里的对应物是 `FileChannel.transferTo()`（底层 sendfile）和 `MappedByteBuffer`（底层 mmap）。

### Netty 的零拷贝

Netty 说的零拷贝是**广义**的，主要有三层：

| 层次 | 手段 | 消除的拷贝 |
|---|---|---|
| 内核层 | `FileRegion` / `transferTo` | 数据不经过用户态 |
| 内存层 | `CompositeByteBuf` | 合并多个缓冲区时只维护引用，不搬数据 |
| 序列化层 | `ByteBuf` 直接读写基本类型 | 避免 byte[] ↔ 对象 的中间数组 |

```text
CompositeByteBuf 合并示意（不发生真实内存搬移）

  组件 1: [Header 128B]  ─┐
                          ├─► CompositeByteBuf（逻辑上连续）
  组件 2: [Body 64KB]   ─┘      readIndex / writeIndex 统一管理
                                 读取时按顺序从组件里取
                                 write 时若组件容量不够才真正复制
```

图解说明：

- `CompositeByteBuf` 的价值在于「协议头 + 消息体」这种场景：两者在不同缓冲区里，合并时不必申请新内存再拷一遍。
- 它带来一个陷阱：一旦写入的数据超过已有组件的容量，就会退化成一次真实拷贝，所以要在 `addComponents` 前预留好空间。
- Netty 的 `ByteBuf` 支持直接读写 int/long 等基本类型，序列化时不需要先转成 `byte[]`，这在 RPC 框架里是标准做法。
- 真正的「零拷贝」宣传要理性看待：只要数据要在用户态被修改，就一定需要拷贝，能做的是**减少次数**而不是消灭。

## Tomcat 的线程模型演进

```mermaid
stateDiagram-v2
    [*] --> BIO: 阻塞式
    BIO --> NIO: 引入 Connector 协议
    NIO --> NIO2: 异步 Servlet 3.0+
    NIO2 --> APR: JNI + 本地库
    APR --> [*]
    note right of BIO
        一请求一线程
        线程池被打满即拒绝
    end note
    note right of NIO
        Poller 线程多路复用
        读写就绪后交给 Worker
    end note
    note right of APR
        性能最好但依赖本地库
        部署维护成本高
    end note
```

图解说明：

- 这张状态图是 Tomcat Connector 协议的演进史：协议名在 `server.xml` 的 `<Connector protocol>` 里配置，实际行为差别很大。
- NIO 是目前最常用的选择：少量 Poller 线程负责事件监听，读写就绪后把任务丢给 Worker 线程池（`maxThreads`）。
- NIO2 基于 Java 的异步通道，但生态适配不如 NIO 成熟，生产上用得少。
- APR（Apache Portable Runtime）用 JNI 调本地库，能用到更底层的系统能力，但需要额外部署 `.so`/`.dll`，在容器化环境下不友好。

### Tomcat NIO 的组件分工

```text
  客户端
    │
    ▼
┌───────────────────────────────────────────────────────────┐
│  Acceptor (1~2 线程)                                       │
│   阻塞 accept()，拿到 SocketChannel 后交给 Poller           │
└───────────────────────────┬───────────────────────────────┘
                            ▼
┌───────────────────────────────────────────────────────────┐
│  Poller (线程数 = min(核数, 2) 之类)                       │
│   Selector 循环 select()，把就绪的 SocketProcessor 放入队列   │
└───────────────────────────┬───────────────────────────────┘
                            ▼
┌───────────────────────────────────────────────────────────┐
│  Worker 线程池 (maxThreads)                                │
│   解析 HTTP → 过滤器链 → Servlet → 写回响应                 │
│   业务阻塞操作就发生在这里                                   │
└───────────────────────────────────────────────────────────┘

  关键参数：
    maxConnections  同一时刻可接受的最大连接数（超了排队或拒绝）
    maxThreads      工作线程上限（业务耗时长 → 调大；CPU 密集 → 调小）
    acceptCount     连接队列长度（acceptCount = maxConnections 时不排队直接拒绝）
    connectionTimeout  连接空闲多久回收
```

图解说明：

- Tomcat 的三层结构与 Netty 的主从 Reactor 是同一个思路，只是名字不同：Acceptor ≈ mainReactor，Poller ≈ subReactor，Worker ≈ 业务线程池。
- `maxThreads` 是最常被调错的参数：把它盲目调大会让 CPU 在上下文切换上浪费，而且业务下游（数据库连接池）才是真瓶颈。
- 线程池满时新请求排队，排队久了上游超时，就会出现「用户看到超时、但服务端还在排队处理」的放大现象，所以队列要有界。
- 经验法则：**线程数 ≈ 核数 × (1 + 等待时间/计算时间)**，IO 等待占比高的服务线程数要更多，但上限受内存和数据库连接数约束。

## 常见误区

- **「NIO 一定比 BIO 快」**：连接数少、请求处理重的场景下，BIO 代码简单、无回调地狱，反而更省心；NIO 的优势在**高并发连接**。
- **「零拷贝 = 没有拷贝」**：零拷贝是减少拷贝次数与用户态/内核态切换，不是消灭拷贝；需要改数据就一定要拷贝。
- **「线程越多吞吐越高」**：超过 CPU 处理能力后线程只是增加切换开销和排队延迟。
- **「用了直接内存就一定更快」**：直接内存分配成本高，不池化时反而更慢；而且泄漏排查比堆内存困难得多。
- **「Tomcat 调参只调 maxThreads」**：`maxConnections`、`acceptCount`、连接超时、keepAlive 策略一起决定实际表现。

## 相关笔记

- [分布式协调服务](distributed-coordination-service.md)
- [分布式实战](distributed-practice.md)
- [分布式导论](distributed-introduction.md)
- [分布式并发编程](distributed-concurrent-programming.md)
- [分布式搜索引擎](distributed-search-engine.md)
- [分布式通信架构](distributed-communication-architecture.md)
- [分布式治理服务](distributed-governance-service.md)
