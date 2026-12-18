---
title: Netty<组件和设计>
notebook: 专业技能
section: Netty
source: OneNote 本地全文索引导出
---

# Netty<组件和设计>

> **一句话**：Netty 把网络编程拆成五个各司其职的抽象——Channel 描述连接、EventLoop 以单线程驱动事件、ChannelHandler 承载业务、ChannelPipeline 组织编排顺序、Bootstrap 负责装配启动；理解它们的约束，就理解了 Netty 的全部「玄学」。

从高层次的角度来看，Netty 解决了两个相应的关注领域，我们可将其大致标记为技术的和体系结构的。首先，它的基于 Java NIO 的异步的和事件驱动的实现，保证了高负载下应用程序性能的最大化和可伸缩性。其次，Netty 也包含了一组设计模式，将应用程序逻辑从网络层解耦，简化了开发过程，同时也最大限度地提高了可测试性、模块化以及代码的可重用性。

换句话说，Netty 并不仅仅是一个「把 Java NIO 包装得好用一点」的库，它同时提供了两层价值：

- **技术层**：基于 Java NIO（准确说是基于 Selector / epoll / kqueue 等多路复用机制）的异步、事件驱动模型，避免了传统「一连接一线程」的阻塞式 BIO 模型在高并发下的线程上下文切换开销与内存占用。
- **体系结构层**：通过 Channel / EventLoop / ChannelHandler / ChannelPipeline 等一组经过验证的设计模式，把「网络传输的细节」与「业务逻辑」彻底分离。业务代码只关心「收到一个解码后的对象，回复一个对象」，而不必关心字节序、粘包拆包、线程安全、连接生命周期。

本篇笔记按照《Netty 权威指南》/《Netty in Action》的经典脉络，逐层拆解 Netty 的核心组件，并说明它们之间的协作关系。

## 一、Channel、EventLoop 和 ChannelFuture

Netty 的网络抽象被精简为三个核心接口：

- **Channel**——Socket；
- **EventLoop**——控制流、多线程处理、并发；
- **ChannelFuture**——异步通知。

这三者构成了 Netty 整个运行时模型的骨架：Channel 负责「描述一个连接以及它的读写能力」，EventLoop 负责「以单线程的方式串行执行这个连接上的所有事件」，ChannelFuture 负责「把异步操作的结果通知给业务方」。

```mermaid
flowchart LR
    subgraph G["EventLoopGroup（线程池）"]
        E1["EventLoop A<br/>绑定 Thread-1"]
        E2["EventLoop B<br/>绑定 Thread-2"]
        E3["EventLoop C<br/>绑定 Thread-3"]
    end
    C1["Channel 1<br/>（NioSocketChannel）"] --> E1
    C2["Channel 2"] --> E1
    C3["Channel 3"] --> E2
    C4["Channel 4"] --> E3
    E1 --> F1["ChannelFuture<br/>异步结果通知"]
    E2 --> F2["ChannelFuture"]
    E3 --> F3["ChannelFuture"]
```

图解说明：

- 一个 `EventLoop` 在生命周期内只绑定一个线程；一个 `EventLoop` 可以服务多个 `Channel`（图中的 EventLoop A 同时托管 Channel 1 和 Channel 2）。
- 但一个 `Channel` 只属于一个 `EventLoop`，且注册后不再迁移——这就是「Handler 内不用加锁」的根源。
- 每次 I/O 操作返回的 `ChannelFuture` 由该 `EventLoop` 线程完成并回调监听器，所以回调里同样不能阻塞。

### Channel 接口

基本的 I/O 操作（`bind()`、`connect()`、`read()` 和 `write()`）依赖于底层网络传输所提供的原语。在基于 Java 的网络编程中，其基本的构造是 `class Socket`。Netty 的 Channel 接口所提供的 API，大大地降低了直接使用 Socket 类的复杂性。此外，Channel 也是拥有许多预定义的、专门化实现的广泛类层次结构的根，下面是一个简短的部份清单：

- `EmbeddedChannel`——不占用真实网络资源、直接在内存中投递事件的 Channel，单元测试专用；
- `LocalServerChannel`——基于 JVM 内部本地传输（local transport）的服务端 Channel，用于同进程内的通信；
- `NioDatagramChannel`——基于 NIO 的 UDP（无连接）Channel；
- `NioSctpChannel`——基于 NIO 的 SCTP 协议 Channel；
- `NioSocketChannel`——基于 NIO 的 TCP 客户端 Channel。

常见的还有 `NioServerSocketChannel`（服务端监听 Channel）、`EpollServerSocketChannel` / `EpollSocketChannel`（Linux 上基于 epoll 的原生传输）、`OioSocketChannel`（旧的阻塞式实现，现已不推荐使用）等。

使用 `EmbeddedChannel` 做单元测试的典型写法如下：

```java
// 构造一个内嵌 Channel，并装配待测的 Handler
EmbeddedChannel channel = new EmbeddedChannel(new MyMessageDecoder(), new MyBusinessHandler());

// 直接投递入站字节，模拟网络收到的数据（无需真正建立连接）
ByteBuf inbound = Unpooled.wrappedBuffer(new byte[]{0x01, 0x02, 0x03});
channel.writeInbound(inbound);

// 断言解码后的业务对象
MyMessage msg = channel.readInbound();
assertNotNull(msg);

// 释放资源
channel.finishAndReleaseAll();
```

因为所有事件都在当前调用线程里同步派发，所以测试是确定性的、不依赖端口和时序，这也是 Netty 强调「可测试性」的具体体现。

### EventLoop 接口

EventLoop 定义了 Netty 的核心抽象，用于处理连接的生命周期中所发生的事件。Channel、EventLoop、Thread 以及 EventLoopGroup 之间的关系可以归纳为以下几条规则：

- 一个 EventLoopGroup 包含一个或者多个 EventLoop；
- 一个 EventLoop 在它的生命周期内只和一个 Thread 绑定；
- 所有由 EventLoop 处理的 I/O 事件都将在它专有的 Thread 上被处理；
- 一个 Channel 在它的生命周期内注册于一个 EventLoop；
- 一个 EventLoop 可能会分配给一个或多个 Channel。

注意，在这种设计中，一个给定 Channel 的 I/O 操作都是由相同的 Thread 执行的，实际上消除了对于同步的需要。也就是说：**Channel 的线程安全是「单线程串行」保证的，而不是靠锁**。你在 `channelRead` 里直接操作 Channel 关联的共享数据（并且这些数据只被该 Channel 的 Handler 访问）时，不需要加锁；但如果数据被多个 Channel 共享，仍然需要自行同步。

实际工程中还要注意几个常被忽视的点：

1. **EventLoop 线程不能被阻塞**。如果在 `channelRead` 里执行同步数据库查询、远程 RPC、文件 IO，就会阻塞该 EventLoop 上所有其他 Channel 的读写。正确做法是把耗时任务派发到业务线程池（`ctx.executor().parent()` 之外的 `EventExecutorGroup`，或自定义 `DefaultEventExecutorGroup`）。
2. **EventLoop 的数量由 `EventLoopGroup` 决定**。默认值是 `Runtime.getRuntime().availableProcessors() * 2`，即 CPU 核数的两倍；这个默认值是为 IO 密集型场景设计的，纯计算型负载可以根据实测调小。
3. **Channel 一旦注册到某个 EventLoop 就不会再迁移**，所以「绑定线程」是连接生命周期内不变的。

EventLoop 线程内部就是一个不间断的事件循环：

```text
EventLoop 线程（单线程）
┌──────────────────────────────────────────────────────────┐
│  while (!shutdown) {                                      │
│     1. select()  ──► 找出就绪的 I/O 事件（可能 0 个）        │
│     2. processSelectedKeys() ──► 派发到对应 Channel 的      │
│                                   Pipeline → 你的 Handler   │
│     3. runAllTasks()  ──► 执行任务队列中的普通任务          │
│     4. runScheduledTasks() ──► 执行到期的定时任务           │
│  }                                                        │
└──────────────────────────────────────────────────────────┘
        ▲                                        │
        │  execute() / schedule() 提交任务        │ 线程内串行
        └──────────────  业务代码  ───────────────┘
```

图解说明：

- 第 2 步是「你的代码」唯一被调用的地方——Handler 的回调全在这个线程上、串行执行。
- 第 3、4 步是 `eventLoop.execute(...)` / `schedule(...)` 提交的任务，它们和 I/O 事件**共用同一个线程**，所以任务里同样不能长时间阻塞。
- 一旦某一步卡住（比如第 2 步里做了同步 DB 查询），该 EventLoop 上**所有** Channel 的读写都会一起停摆——这就是「CPU 很低但 RT 很高」的典型成因。

### ChannelFuture 接口

正如我们已经解释过的那样，Netty 中所有 I/O 操作都是异步的。因为一个操作可能不会立即返回，所以我们需要一种用于在之后的某个事件点确定结果的方法。为此，Netty 提供了 ChannelFuture 接口，其 `addListener()` 方法注册了一个 ChannelFutureListener，以便在某个操作完成时（无论是否成功）得到通知。

典型用法：

```java
ChannelFuture future = channel.connect(new InetSocketAddress("127.0.0.1", 9000));
future.addListener(new ChannelFutureListener() {
    @Override
    public void operationComplete(ChannelFuture f) {
        if (f.isSuccess()) {
            System.out.println("连接建立成功");
        } else {
            // 连接失败时释放资源
            f.cause().printStackTrace();
            f.channel().close();
        }
    }
});
```

现代写法一般使用 lambda：

```java
channel.writeAndFlush(msg).addListener(f -> {
    if (!f.isSuccess()) {
        log.error("发送失败", f.cause());
    }
});
```

需要区分两个容易混淆的接口：

- `ChannelFuture` —— 只表示写操作等已经「提交」，不保证数据已经到达对端；它的 `sync()` / `await()` 会阻塞直到完成。
- `ChannelPromise` —— `ChannelFuture` 的可写子接口，用于在 Handler 内部回填结果（例如编码器在编码完成后调用 `promise.setSuccess()` 或 `promise.setFailure(cause)`）。

`ChannelFutureListener` 提供了 `fireExceptionCaught()` 等静态工具方法，在出错时把异常转发给 `exceptionCaught` 事件，是官方推荐的做法。另一个要点是：`addListener` 的回调同样在 EventLoop 线程上执行，因此回调里也不能做耗时操作。

一个 Channel 从创建到销毁的生命周期，以及对应的 Handler 回调：

```mermaid
stateDiagram-v2
    [*] --> 已创建: new NioSocketChannel()
    已创建 --> 已注册: register() 到 EventLoop<br/>触发 channelRegistered
    已注册 --> 连接中: connect() 返回 ChannelFuture
    连接中 --> 活动: 连接建立<br/>触发 channelActive
    连接中 --> 关闭: 连接失败 / 超时
    活动 --> 活动: 读事件 → channelRead<br/>写事件 → write/flush
    活动 --> 活动: 空闲超时 → userEventTriggered(IdleStateEvent)
    活动 --> 非活动: 对端关闭 / close()<br/>触发 channelInactive
    非活动 --> 已注销: deregister()<br/>触发 channelUnregistered
    关闭 --> 已注销
    已注销 --> [*]: 释放资源
```

图解说明：

- `channelRegistered` 与 `channelActive` 不是一回事：前者表示「绑上了 EventLoop」，后者才表示「TCP 连接真正可用」。服务端子 Channel 的 `channelActive` 在 accept 完成之后触发。
- 「活动 ↔ 非活动」之间会反复读写，任何一次异常都会走 `exceptionCaught` 分支。
- 断连一定要走到 `channelInactive`，这是清理会话、移除 `ChannelGroup` 成员、释放业务侧资源的唯一可靠钩子。
- 理想情况下 `channelUnregistered` 之后资源才被回收；如果泄漏检测报警，问题几乎都出在「活动」阶段有人拿走了消息引用却没有 `release()`。

## 二、ChannelHandler 接口

从应用程序开发人员的角度来看，Netty 的主要组件是 ChannelHandler，它充当了所有处理入站和出站数据的应用程序逻辑的容器。这是可行的，因为 ChannelHandler 的方法是由网络事件（其中术语「事件」的使用非常广泛）触发的。事实上，ChannelHandler 可专门用于几乎任何类型的动作，例如将数据从一种格式转换为另外一种格式，或者处理转换过程中抛出的异常。

举例来说，ChannelInboundHandler 是一个你将会经常实现的子接口。这种类型的 ChannelHandler 接收入站事件和数据，这些数据随后将会被你的应用程序的业务逻辑所处理。当你要给连接的客户端发送响应时，也可以从 ChannelInboundHandler 冲刷数据。你的应用程序业务逻辑通常驻留在一个或者多个 ChannelInboundHandler 中。

常用的入站回调方法（均定义在 `ChannelInboundHandler`）：

| 方法 | 触发时机 |
| --- | --- |
| `channelRegistered` | Channel 注册到 EventLoop 时 |
| `channelActive` | 连接建立/可用时（服务端是 accept 完成之后） |
| `channelRead` | 从对端读取到一条消息 |
| `channelReadComplete` | 本轮读操作完成（可用来 `flush`） |
| `channelInactive` | 连接断开 |
| `channelWritabilityChanged` | 写缓冲区水位变化（做背压时使用） |
| `userEventTriggered` | 自定义或 `IdleStateEvent` 等用户事件 |
| `exceptionCaught` | 处理链中任意位置抛出异常 |

对应的出站方法（`ChannelOutboundHandler`）包括 `bind`、`connect`、`disconnect`、`close`、`deregister`、`write`、`flush`、`read`。

```mermaid
classDiagram
    class ChannelHandler {
        <<interface>>
        +handlerAdded(ctx)
        +handlerRemoved(ctx)
        +exceptionCaught(ctx, cause)
        +isSharable()
    }
    class ChannelInboundHandler {
        <<interface>>
        +channelRegistered(ctx)
        +channelActive(ctx)
        +channelRead(ctx, msg)
        +channelReadComplete(ctx)
        +channelInactive(ctx)
        +userEventTriggered(ctx, evt)
    }
    class ChannelOutboundHandler {
        <<interface>>
        +bind(ctx, addr, promise)
        +connect(ctx, addr, promise)
        +write(ctx, msg, promise)
        +flush(ctx)
        +close(ctx, promise)
    }
    class ChannelDuplexHandler
    class ChannelInboundHandlerAdapter
    class ChannelOutboundHandlerAdapter
    class ByteToMessageDecoder
    class MessageToByteEncoder
    class SimpleChannelInboundHandler~T~
    class ChannelHandlerAdapter

    ChannelHandler <|-- ChannelInboundHandler
    ChannelHandler <|-- ChannelOutboundHandler
    ChannelHandler <|.. ChannelHandlerAdapter
    ChannelHandlerAdapter <|-- ChannelInboundHandlerAdapter
    ChannelHandlerAdapter <|-- ChannelOutboundHandlerAdapter
    ChannelInboundHandler <|.. ChannelInboundHandlerAdapter
    ChannelOutboundHandler <|.. ChannelOutboundHandlerAdapter
    ChannelInboundHandlerAdapter <|-- ChannelDuplexHandler
    ChannelOutboundHandlerAdapter <|-- ChannelDuplexHandler
    ChannelInboundHandlerAdapter <|-- ByteToMessageDecoder
    ChannelOutboundHandlerAdapter <|-- MessageToByteEncoder
    ChannelInboundHandlerAdapter <|-- SimpleChannelInboundHandler
```

图解说明：

- 继承树只有三层：`ChannelHandler`（根）→ 入站 / 出站两个子接口 → 各自的 Adapter 抽象基类 → 你写的具体 Handler。
- **Adapter 类的意义是「默认帮你把事件转发给下一个 Handler」**，所以你只需重写感兴趣的方法，不必实现接口的全部方法。
- `ChannelDuplexHandler` 同时实现入站与出站，适合做需要双向拦截的逻辑（如统计、限流）；编码器/解码器则是单向的。
- `SimpleChannelInboundHandler<T>` 比 `ChannelInboundHandlerAdapter` 多了「自动释放消息」，是业务 Handler 的默认首选。

## 三、ChannelPipeline 接口

ChannelPipeline 提供了 ChannelHandler 链的容器，并定义了用于在该链上传播入站和出站事件流的 API。当 Channel 被创建时，它会被自动地分配到它专属的 ChannelPipeline。

ChannelHandler 安装到 ChannelPipeline 中的过程如下所示：

- 一个 `ChannelInitializer` 的实现被注册到了 `ServerBootstrap` 中；
- 当 `ChannelInitializer.initChannel()` 方法被调用时，ChannelInitializer 将在 ChannelPipeline 中安装一组自定义的 ChannelHandler；
- ChannelInitializer 将它自己从 ChannelPipeline 中移除。

ChannelHandler 是专门支持广泛的用途而设计的，可以将它看作是处理往来 ChannelPipeline 事件（包括数据）的任何代码的通用容器。ChannelHandler 派生出 `ChannelInboundHandler` 和 `ChannelOutboundHandler` 两个主要子接口。

使得事件流经 ChannelPipeline 是 ChannelHandler 的工作，它们是在应用程序的初始化或者引导阶段被安装的。这些对象接收事件、执行它们所实现的处理逻辑，并将数据传递给链中的下一个 ChannelHandler。它们的执行顺序是由它们被添加的顺序所决定的。实际上，被我们称为 ChannelPipeline 的是这些 ChannelHandler 的编排顺序。

```mermaid
flowchart LR
    S["Socket<br/>（网络层）"] --> H["Head"]
    H --> D["Decoder<br/>入站：字节→对象"]
    D --> A["Aggregator<br/>入站：半包→完整帧"]
    A --> B["BusinessHandler<br/>入站：业务逻辑"]
    B --> E["Encoder<br/>出站：对象→字节"]
    E --> T["Tail"]
    T -.->|出站事件反向流回| E
    E -.->|write / flush| H
    H -.-> S
```

图解说明：

- 实线是**入站方向**：数据从 Socket 进入，经 Head → 各入站 Handler → Tail，一路由 `addLast()` 的添加顺序决定先后。
- 虚线是**出站方向**：写操作从 Tail 一侧发起，逆着添加顺序穿过所有出站 Handler，最后由 Head 交给 Socket。
- 图中 `BusinessHandler` 位于 `Encoder` 之前（靠近 Head），因此 `ctx.writeAndFlush()` 能走到 Encoder；如果业务 Handler 用 `channel.writeAndFlush()`，消息从 Tail 出发则同样能经过它——差别只在于**出发点**。
- Head 与 Tail 是 Netty 自动加入的两个内部 Handler：Head 负责真正的 I/O 调用，Tail 负责丢弃无人处理的消息并打警告日志。

### 入站与出站数据流

从一个客户端应用程序的角度来看，如果事件的运动方向是从客户端到服务器端，那么我们称这些事件为出站的，反之则称为入站的。

入站和出站 ChannelHandler 可以被安装到同一个 ChannelPipeline 中。如果一个消息或者任何其他的入站事件被读取，那么它会从 ChannelPipeline 的头部开始流动，并被传递给第一个 ChannelInboundHandler。这个 ChannelHandler 不一定会实际地修改数据，具体取决于它的具体功能，在这之后，数据将会被传递给链中的下一个 ChannelInboundHandler。最终，数据将会到达 ChannelPipeline 的尾端，届时，所有处理就都结束了。

数据的出站运动（即正在被写的数据）在概念上也是一样的。在这种情况下，数据将从 ChannelOutboundHandler 链的尾端开始流动，直到它到达链的头部为止。在这之后，出站数据将会到达网络传输层，这里显示为 Socket。通常情况下，这将触发一个写操作。

用一个直观的模型来记：

```text
入站（Inbound） :  Socket ──▶ Head ──▶ H1(in) ──▶ H2(in) ──▶ H3(in) ──▶ Tail
出站（Outbound）:  Socket ◀── Head ◀── H1(out)◀── H2(out)◀── H3(out)◀── Tail
```

也就是说：**入站从头向尾流，出站从尾向头流**。因此 `addLast()` 添加的入站 Handler 按添加顺序执行；而出站 Handler 则按添加顺序的逆序执行。

一个常用的推荐装配顺序是：

```java
ch.pipeline()
  .addLast("decoder",  new MyDecoder())          // 入站：字节 → 对象
  .addLast("encoder",  new MyEncoder())          // 出站：对象 → 字节
  .addLast("aggregator", new MyAggregator())     // 入站：聚合成完整帧
  .addLast("handler",  new MyBusinessHandler()); // 入站：业务逻辑
```

### 关于入站和出站 ChannelHandler 的更多讨论

通过使用作为参数传递到每个方法的 ChannelHandlerContext，事件可以被传递给当前 ChannelHandler 链中的下一个 ChannelHandler。因为你有时会忽略那些不感兴趣的事件，所以 Netty 提供了抽象基类 `ChannelInboundHandlerAdapter` 和 `ChannelOutboundHandlerAdapter`。通过调用 ChannelHandlerContext 上的对应方法，每个都提供了简单地将事件传递给下一个 ChannelHandler 的方法的实现。随后，你可以通过重写你所感兴趣的那些方法来扩展这些类。

当 ChannelHandler 被添加到 ChannelPipeline 时，它将被分配一个 ChannelHandlerContext，其代表了 ChannelHandler 和 ChannelPipeline 之间的绑定。虽然这个对象可以被用于获取底层的 Channel，但是它主要还是被用于写出站数据。

在 Netty 中，有两种发送消息的方式。你可以直接写到 Channel 中，也可以写到和 ChannelHandler 相关联的 ChannelHandlerContext 对象中。前一种方式将会导致消息从 ChannelPipeline 的尾端开始流动，而后者将导致消息从 ChannelPipeline 中的下一个 ChannelHandler 开始流动。

这是一个非常容易踩坑的差别：

```java
// 从 Channel 写：消息从 Pipeline 尾部出发，会流经所有出站 Handler（含编码器）
ctx.channel().writeAndFlush(msg);

// 从 Context 写：消息从「当前 Handler 的前一个」出站位置出发，
// 因此本 Handler 之前（靠近 tail 方向）添加的编码器可能不会被执行
ctx.writeAndFlush(msg);
```

如果你的编码器被 `addLast` 在业务 Handler 之后，那么从 Channel 写是安全的；如果编码器在业务 Handler 之前，就必须用 `ctx.writeAndFlush`。记忆口诀：**从 Channel 写走全链，从 Context 写走半链**。

一次完整「读入 → 处理 → 写回」在 pipeline 上的传播时序：

```mermaid
sequenceDiagram
    participant N as Socket
    participant H as Head
    participant D as Decoder
    participant B as BusinessHandler
    participant E as Encoder
    participant T as Tail
    N->>H: 读就绪，拿到 ByteBuf
    H->>D: fireChannelRead(buf)
    D->>D: decode() 字节 → POJO
    D->>B: fireChannelRead(pojo)
    B->>B: 业务逻辑，构造响应对象
    B->>E: ctx.writeAndFlush(resp) 从当前位置出发
    E->>E: encode() POJO → 字节
    E->>H: 继续向前的出站调用
    H->>N: flush() 写入 Socket
    Note over B,E: 若用 channel.writeAndFlush，则从 Tail 重新走一遍出站链
```

图解说明：

- 入站阶段每一步都是**显式转发**的结果：Decoder 处理完必须 `ctx.fireChannelRead(...)`，否则事件在它那里就断了。
- 出站阶段从业务 Handler 的 `ctx` 出发，只会经过**比它更靠近 Head 的出站 Handler**——这就是「走半链」的准确含义。
- 全程发生在同一个 `EventLoop` 线程上，因此入站处理与出站写回之间天然串行、不需要加锁。
- 若中途任一 Handler 抛出异常，事件会转为 `exceptionCaught` 沿入站方向传播，所以链上最好有一个兜底的 `exceptionCaught` 实现。

## 四、更加深入地了解 ChannelHandler

有许多不同类型的 ChannelHandler，它们各自的功能主要取决于它们的超类。Netty 以适配器类的形式提供了大量默认的 ChannelHandler 实现，其旨在简化应用程序处理逻辑的开发过程。ChannelPipeline 中的每个 ChannelHandler 将负责把事件转发到链中的下一个 ChannelHandler。这些适配器类（及它们的子类）将自动执行这个操作，所以你可以只重写那些你想要特殊处理的方法和事件。

### 为什么需要适配器类

有一些适配器类可以将编写自定义的 ChannelHandler 所需要的努力降到最低限度，因为它们提供了定义在对应接口中的方法的默认实现。

列举一些编写自定义 ChannelHandler 时经常会用到的适配器类：

- `ChannelHandlerAdapter`
- `ChannelInboundHandler`（其适配器实现为 `ChannelInboundHandlerAdapter`）
- `ChannelOutboundHandlerAdapter`
- `ChannelDuplexHandler`

下面重点研究 3 个 ChannelHandler 的子类型：编码器、解码器和 `SimpleChannelInboundHandler<T>`——`ChannelInboundHandlerAdapter` 的一个子类。

### 编码器和解码器

当你通过 Netty 发送或者接收一个消息的时候，就将会发生一次数据转换。入站消息会被解码；也就是说，从字节转换为另一种格式，通常是一个 Java 对象。如果是出站消息，则会发生相反方向的转换：它将从它的当前格式被编码为字节。这两种方向的转换的原因很简单：网络数据总是一系列的字节。

对应于特定的需要，Netty 为编码器和解码器提供了不同类型的抽象类。例如，你的应用程序可能使用了一种中间格式，而不需要立即将消息转换成字节。你将仍然需要一个编码器，但是它将派生自一个不同的超类。为了确定合适的编码器类型，你可以应用一个简单的命名约定。

通常来说，这些基类的名称将类似于 `ByteToMessageDecoder` 或 `MessageToByteEncoder`。对于特殊的类型，你可能会发现类似于 `ProtobufEncoder` 和 `ProtobufDecoder` 这样的名称——预置的用来支持 Google 和 Protocol Buffers。

命名约定可以这样记：

| 方向 | 抽象基类 | 含义 |
| --- | --- | --- |
| 入站 | `ByteToMessageDecoder` | 字节流 → 消息对象 |
| 入站 | `MessageToMessageDecoder<I>` | 一种消息 → 另一种消息 |
| 出站 | `MessageToByteEncoder<I>` | 消息对象 → 字节流 |
| 出站 | `MessageToMessageEncoder<I>` | 一种消息 → 另一种消息 |

严格地说，其他的处理器也可以完成编码器和解码器的功能。但是，正如有用来简化 ChannelHandler 的创建的适配器类一样，所有由 Netty 提供的编码器/解码器适配器类都实现了 `ChannelOutboundHandler` 或者 `ChannelInboundHandler` 接口。

你将会发现对于入站数据来说，`channelRead` 方法/事件已经被重写了。对于每个从入站 Channel 读取的消息，这个方法都将会被调用。随后，它将调用由预置解码器所提供的 `decode()` 方法，并将已解码的字节转发给 ChannelPipeline 中的下一个 ChannelInboundHandler。

出站消息的模式是相反方向的：编码器将消息转换为字节，并将它们转发给下一个 ChannelOutboundHandler。

一个最简解码器示例（按行切分 + 长度前缀都可以按此模式扩展）：

```java
public class SimpleIntDecoder extends ByteToMessageDecoder {
    @Override
    protected void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) {
        // 半包保护：不足 4 字节时直接返回，等更多数据到达后会被再次调用
        if (in.readableBytes() < 4) {
            return;
        }
        // 读取一个 4 字节整数并向下游传递
        out.add(in.readInt());
    }
}
```

要点：`decode()` 可能会被调用多次、每次传入一段可读字节，因此必须自行判断「数据是否足够」，不满足时直接 `return`，**不要移动 readerIndex**，否则会造成数据丢失。这正是 Netty 解决「TCP 粘包/拆包」的基本机制之一。

关于消息对象的所有权，还有两个务必记住的规则：

1. `ByteToMessageDecoder` / `ByteToMessageEncoder` 中产出的 `ByteBuf` 要么 `out.add()` 传递下去，要么手动 `release()`，否则会内存泄漏（可通过 `-Dio.netty.leakDetection.level=advanced` 排查）。
2. 编码器 `MessageToByteEncoder` 默认会在 `encode` 成功后释放传入的消息对象（`ReferenceCountUtil.release(msg)`），所以不要在 `encode` 之后再使用它，也不要重复释放。

### 抽象类 SimpleChannelInboundHandler

最常见的情况是，你的应用程序会利用一个 ChannelHandler 来接收解码消息，并对该数据应用业务逻辑。要创建一个这样的 ChannelHandler，你只需要扩展基类 `SimpleChannelInboundHandler<T>`，其中 T 是你要处理的消息的 Java 类型。在这个 ChannelHandler 中，你将需要重写基类的一个或者多个方法，并且获取一个到 ChannelHandlerContext 的引用，这个引用将作为输入参数传递给 ChannelHandler 的所有方法。

在这种类型的 ChannelHandler 中，最重要的方法是 `channelRead0(ChannelHandlerContext, T)`。除了要求不要阻塞当前的 I/O 线程之外，其具体实现完全取决于你。

`SimpleChannelInboundHandler` 相比 `ChannelInboundHandlerAdapter` 的额外好处是：**它会在 `channelRead0` 执行完毕后自动释放消息引用**（前提是消息是 `ReferenceCounted` 且 `autoRelease` 为 true）。因此业务代码不必关心 `ByteBuf` 的释放，极大降低了内存泄漏风险。

```java
public class OrderHandler extends SimpleChannelInboundHandler<OrderRequest> {
    @Override
    protected void channelRead0(ChannelHandlerContext ctx, OrderRequest req) {
        // 这里拿到的是已经解码好的业务对象，可以直接做业务处理
        OrderResponse resp = new OrderResponse();
        resp.setOrderId(req.getOrderId());
        resp.setStatus("OK");
        // 从 ctx 写出，走本 Handler 之前的出站链
        ctx.writeAndFlush(resp);
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        log.error("处理订单失败", cause);
        ctx.close(); // 出现异常时关闭连接，避免半开连接堆积
    }
}
```

注意：如果业务对象还需要被其它线程异步处理（引用被延后使用），就必须重写 `channelRead` 并自行调用 `retain()`，否则异步处理时数据可能已经被释放。

## 五、引导（Bootstrap）

Netty 的引导类型为应用程序的网络层配置提供了容器，这涉及将一个进程绑定到某个指定的端口，或者将一个进程链接到另一个运行在某个指定主机的指定端口上的进程。

通常来说，我们把前面的用例称作引导一个服务器，后面的用例称作引导一个客户端。虽然这个术语简单方便，但是它略微掩盖了一个重要的事实，即「服务器」和「客户端」实际上表示了不同的网络行为；换句话说，是监听传入的连接还是建立到一个或者多个进程的连接。

### 面向连接的协议

请记住，严格来说，「连接」这个术语仅适用于连接的协议，如 TCP，其保证了两个连接端点之间消息的有序传递。对于 UDP 这类无连接协议，Netty 同样使用 `Bootstrap`（配合 `NioDatagramChannel`），但它并不存在「连接建立」这个阶段，每个数据报独立处理。

因此，有两种类型的引导：一种用于客户端（简单地称为 `Bootstrap`），而另一种（`ServerBootstrap`）用于服务器。无论你的应用程序使用哪种协议或者处理哪种类型的数据，唯一决定它使用哪种引导类的是它是作为一个客户端还是作为一个服务器。

| 类别 | Bootstrap | ServerBootstrap |
| --- | --- | --- |
| 网络编程中的作用 | 连接到远程主机和端口 | 绑定到一个本地端口 |
| EventLoopGroup 的数量 | 1 | 2 |

实际上，`ServerBootstrap` 类也可以只使用一个 EventLoopGroup，此时其将两个场景共用同一个 EventLoopGroup。

`ServerBootstrap` 将绑定到一个端口，因为服务器必须要监听连接，而 `Bootstrap` 则是想要连接到远程节点的客户端应用程序所使用的。

第二个区别可能更加明显。引导一个客户端只须要一个 EventLoopGroup，但是一个 ServerBootstrap 则需要两个（也可以是同一个实例）。

因为服务器需要两组不同的 Channel。第一组将只包含一个 ServerChannel，代表服务器自身的已绑定到某个本地端口的正在监听的套接字。而第二组将包含所有已创建的用来处理传入客户端连接（对于每个服务器已经接受的连接都有一个）的 Channel。

与 ServerChannel 相关联的 EventLoopGroup 将分配一个负责为传入连接请求创建 Channel 的 EventLoop。一旦连接被接受，第二个 EventLoopGroup 就会给它的 Channel 分配一个 EventLoop。

服务端从启动到处理一条消息的完整引导流程：

```mermaid
flowchart TD
    A["new NioEventLoopGroup(1)<br/>bossGroup"] --> C
    B["new NioEventLoopGroup()<br/>workerGroup"] --> C
    C["new ServerBootstrap()"] --> D["group(boss, worker)"]
    D --> E["channel(NioServerSocketChannel.class)"]
    E --> F["option(SO_BACKLOG) 作用于监听 Channel"]
    F --> G["childOption(SO_KEEPALIVE) 作用于子 Channel"]
    G --> H["childHandler(ChannelInitializer)"]
    H --> I["bind(port) 返回 ChannelFuture"]
    I --> J["sync() 等待绑定完成"]
    J --> K{"bossGroup 的 EventLoop<br/>select 到 OP_ACCEPT"}
    K -->|是| L["创建子 Channel<br/>NioSocketChannel"]
    L --> M["ChannelInitializer.initChannel()<br/>装配 pipeline"]
    M --> N["子 Channel 注册到 workerGroup<br/>的某个 EventLoop"]
    N --> O["触发 channelActive / channelRead<br/>业务 Handler 开始工作"]
    K -->|否| K
    O --> P["closeFuture().sync()<br/>主线程阻塞等待关闭"]
    P --> Q["shutdownGracefully()<br/>释放线程与缓冲区"]
```

图解说明：

- 前 7 步都是**一次性装配**，只在启动时执行；`option` 与 `childOption` 的作用域差异在第 5、6 步体现得最清楚。
- `bind()` 之后 `bossGroup` 才开始它的 select 循环，专门处理 `OP_ACCEPT`；第 8 步之后每来一个新连接都会重复第 9～12 步。
- `ChannelInitializer` 在 `initChannel()` 执行完**把自己从 pipeline 中移除**，所以它只是一个「一次性装配器」，不会留在链上拦截后续事件。
- 最后两步是优雅停机的骨架：`closeFuture().sync()` 让主线程挂住，`shutdownGracefully()` 负责把线程和缓冲资源回收干净。

用一张图来描述这个分工：

```text
bossGroup   ──▶  只负责 ServerChannel 上的 accept 事件
                   │  每 accept 一个连接，就创建一个子 Channel
                   ▼
workerGroup ──▶  每个子 Channel 被注册到这里的某个 EventLoop，
                  之后该连接的所有读写事件都由该 EventLoop 线程处理
```

为什么要分成两组？因为 accept 是「一次性的、轻量的」，而连接上的读写是「长期、高频、可能耗时」的。把它们分开，可以避免某个连接上的一次慢操作影响新连接的接入；用同一个 Group 则可以节省线程资源，但隔离性会变差。

### 服务端引导示例

```java
// 1. 准备两个 EventLoopGroup
EventLoopGroup bossGroup = new NioEventLoopGroup(1);      // 只负责 accept
EventLoopGroup workerGroup = new NioEventLoopGroup();     // 负责已建立连接的读写

try {
    ServerBootstrap b = new ServerBootstrap();
    b.group(bossGroup, workerGroup)
     .channel(NioServerSocketChannel.class)                // 指定 Channel 类型
     .option(ChannelOption.SO_BACKLOG, 1024)               // 作用于 ServerChannel 自身
     .childOption(ChannelOption.SO_KEEPALIVE, true)        // 作用于每个子 Channel
     .childHandler(new ChannelInitializer<SocketChannel>() {
         @Override
         protected void initChannel(SocketChannel ch) {
             ch.pipeline()
               .addLast(new LengthFieldBasedFrameDecoder(1024, 0, 4, 0, 4))
               .addLast(new LengthFieldPrepender(4))
               .addLast(new MyCodec())
               .addLast(new MyBusinessHandler());
         }
     });

    // 2. 绑定端口并同步等待结果
    ChannelFuture f = b.bind(9000).sync();
    System.out.println("服务端已启动，监听端口 9000");
    // 3. 阻塞等待服务端 Channel 关闭（优雅停机时从别处 close）
    f.channel().closeFuture().sync();
} finally {
    // 4. 优雅释放线程池
    bossGroup.shutdownGracefully();
    workerGroup.shutdownGracefully();
}
```

### 客户端引导示例

```java
EventLoopGroup group = new NioEventLoopGroup();
try {
    Bootstrap b = new Bootstrap();
    b.group(group)
     .channel(NioSocketChannel.class)
     .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000)
     .handler(new ChannelInitializer<SocketChannel>() {
         @Override
         protected void initChannel(SocketChannel ch) {
             ch.pipeline().addLast(new MyCodec(), new MyClientHandler());
         }
     });

    ChannelFuture f = b.connect("127.0.0.1", 9000).sync();
    f.channel().writeAndFlush(request).sync();
    f.channel().closeFuture().sync();
} finally {
    group.shutdownGracefully();
}
```

注意客户端用的是 `handler()` 而不是 `childHandler()`——因为客户端没有「子 Channel」的概念。

## 六、常见问题与注意事项

1. **在 EventLoop 线程里做阻塞操作**。这是最常见的性能事故。表现为：单条连接的慢查询拖慢整个服务，CPU 很低但 RT 很高。排查时可用 `jstack` 观察 `nioEventLoopGroup-x-y` 线程栈。解决方式是把耗时逻辑提交到独立的业务线程池。

2. **`ByteBuf` 内存泄漏**。表现为堆外内存持续增长、最终 OOM。使用 `ResourceLeakDetector` 开启检测，生产环境一般用 `simple`/`disabled`，测试环境用 `paranoid` 或 `advanced`。核心原则：谁消费谁释放，不确定就交给 `SimpleChannelInboundHandler`。

3. **粘包/拆包处理不当**。TCP 是字节流协议，没有消息边界。必须使用 `LengthFieldBasedFrameDecoder`、`DelimiterBasedFrameDecoder`、`LineBasedFrameDecoder` 或自定义协议头。绝不能假设「一次 read 就等于一条完整消息」。

4. **`ctx.write` 与 `channel.write` 混用导致编码丢失**。参见前文的「走全链 / 走半链」差异。

5. **`option` 与 `childOption` 用错**。`SO_BACKLOG`、`SO_REUSEADDR` 等属于监听套接字，应配在 `option()`；`SO_KEEPALIVE`、`TCP_NODELAY` 等属于连接套接字，应配在 `childOption()`（客户端则统一用 `option()`）。

6. **忽略写缓冲区水位导致 OOM**。当对端消费慢于本端生产时，`ChannelOutboundBuffer` 会不断膨胀。应监听 `channelWritabilityChanged`，在 `!channel.isWritable()` 时暂停生产数据。

7. **优雅停机遗漏**。直接 `kill -9` 会让连接方看到 RST。正确做法是先 `close()` 监听 Channel，停止接收新连接，等待存量连接处理完毕，再 `shutdownGracefully()`。

8. **Handler 里的线程安全误解**。「单 Channel 单线程」只保证同一 Channel 内串行；跨 Channel 的共享状态（如全局计数器、连接表）仍需同步或使用并发容器。

## 七、小结

Netty 的核心可以浓缩成一句话：**Channel 描述连接，EventLoop 以单线程串行驱动事件，ChannelHandler 承载业务逻辑，ChannelPipeline 组织 Handler 的编排顺序，Bootstrap 负责把这一切装配并启动**。

理解了这五个概念及其相互约束（一个 Channel 绑定一个 EventLoop、一个 EventLoop 服务多个 Channel、入站从头到尾、出站从尾到头），Netty 的大部分「玄学」行为都能被解释：为什么不需要加锁、为什么不能阻塞、为什么编码器会「找不到」、为什么释放要成对。而所有调优与排障，本质上都是回到这张图上定位问题发生在哪一层。

需要注意的是，Netty 不同版本（尤其是 4.x 与 5.x）之间 API 存在差异，部分类与参数在具体版本上可能已被废弃或改名，实际开发时以所使用版本为准。

## 相关笔记

- [netty-bytebuf](netty-bytebuf.md)
- [netty-websocket](netty-websocket.md)
- [netty-介绍](netty-introduction.md)
- [netty-传输](netty-transport.md)
- [netty-异步和事件驱动](netty-async-event-driven.md)
