---
title: Netty<第一款 Netty 应用程序>
notebook: 专业技能
section: Netty
source: OneNote 本地全文索引导出
---

# Netty<第一款 Netty 应用程序>

> **一句话**：写一个 Echo（回声）客户端/服务器，串起 Netty 的三件核心装备——**Bootstrap 引导、ChannelPipeline 责任链、ChannelHandler 业务逻辑**，这是理解一切 Netty 程序的最小骨架。

Netty<第一款 Netty 应用程序>

应用程序很简单：客户端将消息发送给服务器，而服务器再将消息回送给客户端。但是这个练习很重要，原因有两个。

首先，它会提供一个测试台，用于设置和验证你的开发工具和环境，如果你打算通过对示例代码的练习来为自己将来的开发工作做准备，那么它将是必不可少的。

其次，你将获得关于 Netty 的一个关键方面的实践经验，即通过 ChannelHandler 来构建应用程序的逻辑。这能让你对 Netty API 的深入学习做好准备。

设置开发环境

--------------------------------------------------------------------------------

要编译和运行示例，需要 JDK 和 Apache Maven 这两样工具，它们都是可以免费下载的。

Netty 客户端/服务器概览

--------------------------------------------------------------------------------

从高层次上展示了一个你将要编写的 Echo 客户端和服务器应用程序。虽然你的主要关注点可能是编写基于 Web 的用于被浏览器访问的应用程序，但是通过同时实现客户端和服务器，你一定能更加全面地理解 Netty 的 API。

虽然我们已经谈及到了客户端，但是上图展示的是多个客户端同时连接到一台服务器。所能够支持的客户端数量，在理论上，仅受限于系统的可用资源（以及所使用的 JDK  版本可能会施加的限制）。

```mermaid
flowchart LR
    C1[客户端 1] -->|TCP 连接| S
    C2[客户端 2] -->|TCP 连接| S
    C3[客户端 N] -->|TCP 连接| S
    S[Echo 服务器<br/>监听 9999 端口]
    S -->|原样回送消息| C1
    S -->|原样回送消息| C2
    S -->|原样回送消息| C3
```

图解说明：

- 一台服务器同时接受 N 个客户端连接，N 的上限只取决于系统资源（文件句柄、内存、线程），不是 Netty 本身的限制。
- 每个连接在服务器端对应一个**子 Channel**，各自拥有独立的 ChannelPipeline，互不干扰。
- Echo 的语义是「原样回送」：客户端发什么，服务器就写回什么，所以它是最小可验证的请求-响应模型。

```mermaid
sequenceDiagram
    participant C as Echo 客户端
    participant S as Echo 服务器
    C->>S: connect(localhost:9999)
    S-->>C: 连接建立, channelActive
    C->>S: "Netty rocks!"
    S->>S: channelRead 收到并回写
    S-->>C: "Netty rocks!" (writeAndFlush)
    C->>C: channelRead0 打印收到
    C->>S: close()
```

图解说明：

- 整个交互只有 4 步：建连 → 发消息 → 服务器回送 → 客户端关闭。
- 服务器的回送是异步的 `writeAndFlush`，所以客户端的 `channelRead0` 一定晚于它自己的 `channelActive`。
- 排查这类程序时，按这条时序逐段看日志最快定位：连不上看建连，收不到看回送，收到一半看拆包。

Echo 客户端和服务器之间的交互是非常简单的；在客户端建立一个连接之后，它会向服务器发送一个或多个消息，反过来，服务器又会将每个消息回送给客户端。虽然它本身看起来好像用处不大，但它充分地体现了客户端/服务器系统中典型的请求-响应交互模式。

编写 Echo 服务器

--------------------------------------------------------------------------------

所有的 Netty 服务器都需要一下两部分：

· 至少一个 ChannelHandler——该组件实现了服务器对从客户端接收的数据的处理，即它的业务逻辑。

· 引导——这是配置服务器的启动代码。至少，它将服务器绑定到它要监听连接请求的端口上。

ChannelHandler 和业务逻辑

--------------------------------------------------------------------------------

ChannelHandler 是一个接口族的父接口，它的实现负责接收并响应事件通知。在 Netty 应用程序中，所有的数据处理逻辑都包含在这些核心抽象的实现中。

因为你的 Echo 服务器会响应传入的消息，所以它需要实现 ChannelInboundHandler 接口，用来定义响应入站事件的方法。这个简单的应用程序只需要用少量的这些方法，所以继承 ChannelInBoundlerAdapter 类也就足够了，它提供了 ChannelInboundHandler 的默认实现。

我们感兴趣的方法是：

· channelRead()——对于每个传入的消息都要调用；

· chanelReadComplete——通知 ChannelInboundHandler 最后一次对 channelRead()的调用是当前批量读取中的最后一条消息；

· exceptionCaught()——在读取操作期间，有异常抛出时会调用。

```mermaid
flowchart TD
    A[ChannelInboundHandler 事件] --> B[channelRegistered]
    B --> C[channelActive]
    C --> D[channelRead<br/>每条入站消息调用一次]
    D --> E[channelReadComplete<br/>本批读取结束]
    E --> F[channelInactive]
    F --> G[channelUnregistered]
    D -.异常.-> X[exceptionCaught]
    E -.异常.-> X
    F -.异常.-> X
    X --> Y[记录日志 + close 关闭连接]
```

图解说明：

- 入站事件按「注册 → 激活 → 读取 → 读取完成 → 失活 → 注销」的顺序触发，方法名就是生命周期钩子。
- `channelRead` 与 `channelReadComplete` 是**多次与一次**的关系：一次批量读取可能触发多次 `channelRead`，最后只触发一次 `channelReadComplete`。
- `exceptionCaught` 是贯穿全链路的兜底回调，任何环节抛异常都会走到它；不实现它就没人兜底。

```mermaid
classDiagram
    class ChannelHandler {
        <<interface>>
    }
    class ChannelInboundHandler {
        <<interface>>
        +channelActive()
        +channelRead()
        +channelReadComplete()
        +channelInactive()
        +exceptionCaught()
    }
    class ChannelOutboundHandler {
        <<interface>>
        +write()
        +flush()
        +bind()
        +close()
    }
    class ChannelInboundHandlerAdapter {
        默认空实现, 按需重写
    }
    class SimpleChannelInboundHandler~I~ {
        channelRead0(I msg)
        自动释放 msg 引用
    }
    class EchoServerHandler {
        重写 channelRead
        重写 exceptionCaught
    }
    class EchoClientHandler {
        重写 channelActive
        重写 channelRead0
    }
    ChannelHandler <|-- ChannelInboundHandler
    ChannelHandler <|-- ChannelOutboundHandler
    ChannelInboundHandler <|.. ChannelInboundHandlerAdapter
    ChannelInboundHandler <|.. SimpleChannelInboundHandler
    ChannelInboundHandlerAdapter <|-- EchoServerHandler
    SimpleChannelInboundHandler <|-- EchoClientHandler
```

图解说明：

- `ChannelInboundHandler`（入站）与 `ChannelOutboundHandler`（出站）是一对方向性接口，入站管「读到」，出站管「写出/绑定/关闭」。
- `ChannelInboundHandlerAdapter` 提供全部方法的默认实现，**不自动释放消息**，适合还要把消息写回去的服务器端。
- `SimpleChannelInboundHandler` 是泛型类，用 `channelRead0` 替代 `channelRead`，并且在方法返回后**自动释放 ByteBuf**，适合处理完就丢弃消息的客户端。
- 选错父类最典型的后果是内存泄漏（该释放的没释放）或引用计数错误（提前释放）。

该 Echo 服务器的 ChannelHandler 实现是 EchoServerHandler，如下所示：

ChannelInBoundHandlerAdapter 有一个直观的 API，并且它的每个方法都可以被重写以挂钩到事件生命周期的恰当点上。因为需要处理所有接收到的数据，所以你重写了 channelRead()方法。在这个服务器应用程序中，你将数据简单地回送给了远程节点。

重写 exceptionCaught()方法允许你对 Throwable 的任何子类型做出反应，在这里你记录了异常并关闭了连接。虽然一个更加完善的应用程序也许会尝试从异常中恢复，但在这个场景下，只是通过简单地关闭连接来通知远程节点发生了错误。

如果不捕获异常，会发生什么呢？

--------------------------------------------------------------------------------

每个 Channel 都拥有一个与之相关联的 ChannelPipeline，其持有一个 ChannelHandler 的实例链。在默认的情况下，ChannelHandler 会把对它的方法的调用转发给链中的下一个 ChannelHandler。因此，如果 exceptionCaught()方法没有被该链中的某处实现，那么所接收的异常将会被传递到 ChannelPipeline 的尾端并被记录。为此，你的应用程序应该提供至少有一个实现了 exceptionCaught()方法的 ChannelHandler。

```text
ChannelPipeline —— 责任链，入站从 head 流向 tail

   head ────────────────────────────────────────────────► tail
    │  ┌──────────┐   ┌──────────┐   ┌──────────────┐    │
    │  │ 解码器   │ → │ 解码器   │ → │ EchoServer   │    │
    │  │ Decoder  │   │ Decoder  │   │ Handler      │    │
    │  └──────────┘   └──────────┘   └──────────────┘    │
    │   ◄───────────── 出站事件反向流动 ◄──────────────    │
    │  ┌──────────┐   ┌──────────┐                       │
    │  │ 编码器   │ ← │ 编码器   │ ←  writeAndFlush()     │
    │  │ Encoder  │   │ Encoder  │                       │
    │  └──────────┘   └──────────┘                       │
    └────────────────────────────────────────────────────┘

   入站（读）：head → ... → tail    事件类型 channelRead 等
   出站（写）：tail → ... → head    事件类型 write / flush 等
```

图解说明：

- 责任链是**双向**的：入站事件从 head 往 tail 走，出站事件从 tail 往 head 走，所以编码器通常放在靠近 head 的位置。
- 链上的每个 Handler 都可以选择「处理并继续转发」或「处理后截断」，这是协议编解码、分流、鉴权能层层叠加的原因。
- 异常同样沿链传播：如果链上没有任何 Handler 实现 `exceptionCaught`，异常会一路走到 tail 被默认记录，连接可能就这样挂着不断开。

```mermaid
stateDiagram-v2
    [*] --> 已创建
    已创建 --> 已注册: 注册到 EventLoop
    已注册 --> 活跃: 连接建立 channelActive
    活跃 --> 活跃: channelRead / writeAndFlush
    活跃 --> 失活: 对端关闭 channelInactive
    失活 --> 已注销: 从 EventLoop 摘除
    已注销 --> [*]
    活跃 --> 已关闭: close() 主动关闭
    已关闭 --> 已注销
```

图解说明：

- Channel 的生命周期是 `创建 → 注册 → 活跃 → 失活 → 注销`，客户端 `connect()` 与服务器 `bind()` 之后的路径相同。
- 只有处于「活跃」状态才能读写数据；`channelActive` 是客户端发送首条消息的恰当时机。
- `channelInactive` 触发后应清理会话状态（如连接池归还、心跳超时标记），不要等到 `exceptionCaught` 才处理断开。

除了 ChannelInboundHandlerAdapter 之外，还有很多需要学习的 ChannelHandler 的子类型和实现，请记住下面的这些关键点：

· 针对不同类型的事件来调用 ChannelHandler；

· 应用程序通过实现或者扩展 ChannelHandler 来挂钩到事件的生命周期，并且提供自定义的应用程序逻辑；

· 在架构上，ChannelHandler 有助于保持业务逻辑于网络处理代码的分离。这简化了开发过程，因为代码必须不断地演化以响应不断变化的需求。

引导服务器

--------------------------------------------------------------------------------

在讨论过由 EchoServerHandler 实现的核心业务逻辑之后，我们现在可以讨论引导服务器本身的过程了，具体步骤以下内容：

· 绑定到服务器将在其上监听并接受传入连接请求的端口；

· 配置 Channel，以将有关的入站消息通知给 EchoServerHandler 实例。

传输

--------------------------------------------------------------------------------

在网络协议的标准多层视图中，传输层提供了端到端的或者主机到主机的通信服务。

因特网通信是建立在 TCP 传输之上的。除了一些由 Java NIO 实现提供的服务器端性能增强之外，NIO 传输大多数时候指的就是 TCP 传输。

在②处，创建了一个 ServerBootstrap 实例。因为你正在使用的是 NIO 传输，所以你指定了 NioEventLoopGroup①来接受和处理新的连接，并且将 Channel 的类型指定为 NioServerSocketChannel③。在此之后，你将本地地址设置为一个具有选定端口的 InetSocketAddress④。服务器将绑定到这个地址以监听新的连接请求。

在⑤处，你使用了一个特殊的类——ChannelInitializer。这是关键。当一个新的连接被接受时，一个新的子 Channel 将会被创建，而 ChannelInitializer 将会把一个你的 EchoServerHandler 的实例添加到该 Channel 的 ChannelPipeline 中。正如我们之前所解释的，这个 ChannelHandler 将会收到有关入站消息的通知。

虽然 NIO 是可伸缩的，但是其适当的尤其是关于多线程处理的配置并不简单。Netty 的设计封装了大部分的复杂性。

接下来你绑定了服务器⑥，并等待绑定完成。（对 sync()方法的调用将导致当前 Thread 阻塞，一直到绑定的操作完成为止）。在⑦处，该应用程序会阻塞等待直到服务器的 Channel 关闭（因为你在 Channel 的 CloseFuture 上调用了 sync()方法）。然后，你将可以关闭 EventLoopGroup，并释放所有的资源，包括所有被创建的线程⑧。

```mermaid
flowchart TD
    A[main 启动] --> B[创建 bossGroup<br/>NioEventLoopGroup<br/>接受新连接]
    B --> C[创建 workerGroup<br/>NioEventLoopGroup<br/>读写与业务]
    C --> D[new ServerBootstrap]
    D --> E[group boss, worker]
    E --> F[channel NioServerSocketChannel]
    F --> G[childHandler: ChannelInitializer<br/>给每个子 Channel 装 Handler]
    G --> H[bind InetSocketAddress 端口]
    H --> I[channelFuture.sync<br/>阻塞直到绑定完成]
    I --> J[closeFuture.sync<br/>阻塞等待服务器关闭]
    J --> K[group.shutdownGracefully<br/>释放线程与资源]
```

图解说明：

- 引导的顺序是固定的：**先有 EventLoopGroup，再有 Bootstrap，再逐项装配，最后 bind**，顺序写反会在运行时才报错。
- `sync()` 是把异步 Future 转成同步阻塞的桥梁，主线程靠它「停在这里等结果」，不用自己写回调。
- 收尾的 `shutdownGracefully()` 不能省，否则 EventLoop 线程池不退出，进程会挂着不退。

```text
服务器端两个 EventLoopGroup 的分工

        ┌──────────────── bossGroup（1 个线程通常够用）
        │  职责：只负责 accept 新连接
        │  ServerSocketChannel ──► 注册到 boss 的 EventLoop
        └───────────────┬───────────────────────────────
                        │ accept 成功后创建子 Channel
                        ▼
        ┌──────────────── workerGroup（N 个线程，N ≈ CPU 核数 × 2）
        │  职责：读写 Socket + 执行业务 Handler
        │  每个子 Channel 绑定到其中 1 个 EventLoop
        │  一个 EventLoop 可托管 成千上万个 子 Channel
        └───────────────────────────────────────────────

  关键约束：一个 Channel 的所有事件永远由同一个 EventLoop 线程处理
           → Handler 内部通常不需要加锁（单线程串行）
```

图解说明：

- bossGroup 只干「接连接」这一件事，线程数通常设为 1；真正吃 CPU 的是 workerGroup。
- 一个子 Channel 从注册起就固定在一个 EventLoop 线程上，所以同一个连接内的事件天然串行，Handler 里一般无需加锁。
- 但跨 Channel 共享的组件（如全局连接池、计数器）仍需同步——**单线程保证只在单 Channel 内成立**。

```mermaid
flowchart LR
    subgraph 传输可选
        N[NIO<br/>NioEventLoopGroup<br/>NioServerSocketChannel]
        O[OIO<br/>OioEventLoopGroup<br/>OioServerSocketChannel]
        E[Epoll<br/>Linux 原生<br/>EpollEventLoopGroup]
        L[Local<br/>JVM 内通信]
    end
    A[业务代码<br/>ChannelHandler] --> B[Bootstrap 抽象层]
    B --> N
    B --> O
    B --> E
    B --> L
```

图解说明：

- 传输层是可替换的：业务 Handler 完全不变，只换 Bootstrap 上的 `group()` 与 `channel()` 参数。
- NIO 传输适用于绝大多数场景，是默认推荐；OIO（阻塞式）仅用于特殊兼容需求，Epoll 仅在 Linux 上可用但性能更好。
- 这种「业务与传输解耦」正是 Netty 相比裸写 NIO 的核心价值：换传输不需要改一行业务代码。

这个示例使用了 NIO，因为得益于它的可扩展性和彻底的异步性，它是目前使用最广泛的传输。但是也可以使用一个不同的传输实现。如果你想要在自己的服务器中使用 OIO 传输，将需要制定 OioServerSocketChannel 和 OioEventLoopGroup。

与此同时，下面这些是服务器的主要代码组件：

· EchoServerHandler 实现了业务逻辑；

· main()方法引导了服务器；

引导过程中所需要的步骤如下：

· 创建一个 ServerBootstrap 的实例以引导和绑定服务器；

· 创建并分配一个 NioEventLoopGroup 实例以进行事件的处理，如接受新连接以及读/写数据；

· 指定服务器绑定的本地的 InetSocketAddress；

· 使用一个 EchoServerHandler 的实例初始化每一个新的 Channel；

· 调用 ServerBootstrap.bind()方法以绑定服务器。

在这个时候，服务器已经初始化，并且已经就绪能被使用了。

编写 Echo 客户端

--------------------------------------------------------------------------------

Echo 客户端将会：

（1）连接到服务器；

（2）发送一个或多个消息；

（3）对于每个消息，等待并接收从服务器发回的相同的消息；

（4）关闭连接。

编写客户端所涉及的两个主要代码部分也是业务逻辑和引导，和你在服务器中看到的一样。

通过 ChannelHandler 实现客户端逻辑

--------------------------------------------------------------------------------

如同服务器，客户端将拥有一个用来处理数据的 ChannelInBoundHandler。在这个场景下，你将扩展 SimpleChannelInBoundHandler 类以处理所有必须的任务，如下所示：

· channelActive()——在到服务器的连接已经建立之后将被调用；

· channelRead0()——当从服务器接收到一条消息时被调用；

· exceptionCaught()——在处理过程中引发异常时被调用。

首先，你重写了 channelActive()方法，其将在一个连接建立时被调用。这确保了数据将会被尽可能快地写入服务器，其在这个场景下是一个编码了字符串"Netty rocks!"的字节缓冲区。

接下来，你重写了 channelRead0()方法。每当接收数据时，都会调用这个方法。需要注意的是，由服务器发送的消息可能会被分块接收。也就是说，如果服务器发送了5个字节，那么不能保证这5字节会被一次性接收。即使是对于这么少量的数据，channelRead0()方法也可能会被调用两次，第一次使用一个持有3个字节的 ByteBuf（Netty 的字节容器），第二次使用一个持有2字节的 ByteBuf。作为一个面向流的协议，TCP 保证了字节数组将会按照发送它们的顺序被接收。

重写的第三个方法是 exceptionCaught()。如同在 EchoServerHandler 中所示，记录 Throwable，关闭 Channel，在这个场景下，终止到服务器的连接。

SimpleChannelInboundHandler 与 ChannelInboundHandler

--------------------------------------------------------------------------------

为什么在客户端使用 SimpleChannelIboundHandler，而不是在 EchoServerHandler 中所使用的 ChannelInboundHandlerAdapter 呢？这和两个因素的相互作用有关：业务逻辑如何处理消息以及 Netty 如何管理资源。

在客户端，当 channelRead()方法完成时，你已经有了传入消息，并且已经处理完它了。当该方法返回时，SimpleChannelInboundHandler 负责释放指向保存该消息的 ByteBuf 的内存引用。

在 EchoServerHandler 中，你仍然需要将传入消息送给发送者，而 write()操作是异步的，直到 channelRead()方法返回后可能仍然没有完成。为此，EchoServerHandler 扩展了 ChannelInboundHandlerAdapter，其在这个时间点上不会释放消息。

消息在 EchoServerHandler 的 channelReadComplete()方法中，当 writeAndFlush()方法被调用时释放。

```text
同一份入站消息，两种 Handler 的引用计数走向

客户端 —— SimpleChannelInboundHandler
  channelRead(msg)  →  channelRead0(msg)
                          │ 处理完，方法返回
                          ▼
                   自动 ReferenceCountUtil.release(msg)
                   ✔ 用完即弃，不会泄漏

服务器 —— ChannelInboundHandlerAdapter
  channelRead(msg)  →  ctx.writeAndFlush(msg)  【异步，未完成】
                          │
                          ▼
                   方法已返回，但写操作还在排队
                   ✘ 不能在这里 release，否则写出时数据已被回收
  channelReadComplete() → flush 完成 → 才释放
```

图解说明：

- 判据只有一条：**方法返回时这份消息是否还会被后续异步操作使用**。会 → 用 Adapter；不会 → 用 Simple。
- 服务器之所以不能用 Simple，是因为 `writeAndFlush` 是异步的，方法返回不代表写出完成，提前释放会让写出的 ByteBuf 引用计数归零。
- 用错方向的典型症状：服务端用 Simple 导致回写的数据是乱码或抛 `IllegalReferenceCountException`；客户端用 Adapter 导致 ByteBuf 泄漏告警。

引导客户端

--------------------------------------------------------------------------------

引导客户端类似于引导服务器，不同的是，客户端是使用主机和端口参数来连接远程地址，也就是这里的 Echo 服务器的地址，而不是绑定到一个一直被监听的端口。

和之前一样，使用了 NIO 传输。注意，你可以在客户端和服务器上分别使用不同的传输。例如，在服务器端使用 NIO 传输，而在客户端使用 OIO 传输。

*要点

--------------------------------------------------------------------------------

· 为初始化客户端，创建了一个 Bootstrap 实例：

· 为进行事件处理分配了一个 NioEventLoopGroup 实例，其中事件处理包括创建新的连接以及处理入站和出站数据；

· 为服务器连接创建了一个 InetSocketAddress 实例；

· 当连接被建立时，一个 EchoClientHandler 实例会被安装到（该 Channel 的）ChannelPipeline 中；

· 在一切都设置完成后，调用 Bootstrap.connect()方法连接到远程节点；

```text
ServerBootstrap 与 Bootstrap 的对称差异

                    ServerBootstrap              Bootstrap
  用途               监听端口，被动接受连接        主动发起连接
  线程组             需要两个（boss + worker）     只需一个 EventLoopGroup
  关键方法           bind(本地地址)                connect(远程地址)
  Channel 类型       NioServerSocketChannel        NioSocketChannel
  Handler 挂载       childHandler（给子 Channel）   handler（给自身 Channel）
  端点语义           一直监听，服务长驻            连一次用一次，可长可短
```

图解说明：

- 两者 API 高度相似但**不能混用**：用 Bootstrap 调 `bind()` 或用 ServerBootstrap 调 `connect()` 都不成立。
- 服务器因为要处理「监听 Channel」和「每个连接 Channel」两层对象，所以需要两个 EventLoopGroup 和 `childHandler`。
- 客户端只有一个 Channel，所以一个 Group + 一个 `handler` 就够，这是最容易记混的地方。

```mermaid
flowchart TD
    A[运行 mvn exec:java 客户端] --> B{是否抛出<br/>java.net.ConnectException?}
    B -->|是| C{服务器进程还在吗?}
    C -->|已 Ctrl+C 停止| D[正常现象<br/>exceptionCaught 记录并 close]
    C -->|在运行| E[检查端口是否一致<br/>是否 9999]
    B -->|否| F{客户端控制台<br/>打印出回送消息?}
    F -->|是| G[全链路正常]
    F -->|否| H{服务器控制台<br/>有 Server received 吗?}
    H -->|没有| I[请求没到达<br/>查防火墙/地址/端口]
    H -->|有| J[回写没生效<br/>查 writeAndFlush 是否调用<br/>是否 flush]
```

图解说明：

- 第一条分叉就是本例自带的故障演练：停掉服务器再跑客户端，必然得到 `ConnectException`，这说明 `exceptionCaught` 生效了。
- 「服务器收到了但客户端没打印」几乎总是出站链路问题——通常是忘了 `flush`，数据还停在出站缓冲里。
- 「两边都没动静」优先怀疑网络层（防火墙、端口写错、绑定地址不对），而不是业务 Handler。

运行构建

--------------------------------------------------------------------------------

要构建 Echo 客户端和服务器，请进入到代码示例根目录下的 chapter2目录执行以下命令：

mvn clean package

下面是前面的构建日志中记录的主要步骤：

· Maven 确定了构建顺序：首先是父 pom.xml，然后是各个模块（子工程）；

· 如果在用户的本地存储库中没有找到 Netty 构建，Maven 将从公共的 Maven 存储库中下载它们（此处未显示）；

· 运行了构建生命周期中的 clean 和 compile；

· 最后执行了 maven-jar-plugin

Maven Reactor 的摘要显示所有的项目都已经成功地构建。两个子工程的目标目录的文件列表应如下：

运行 Echo 服务器和客户端

--------------------------------------------------------------------------------

要运行这些应用程序组件，可以直接使用 Java 命令。但是在 POM 文件中，已经为你配置好了 exec-maven-plugin 来做这个。

并排打开两个控制台窗口，一个进到 chapter2\Server 目录中，另一个进到 chapter2\Client 目录中。

在服务器的控制台中执行这个命令：

mvn exec:java

应该会看到类似于下面的内容：

服务器现在已经启动并准备好接受连接。现在在客户端的控制台中执行同样的命令：

mvn exec:java

应该会看到下面的内容：

同时在服务器的控制台中，应该会看到这个：

Server received: Netty rocks!

每次运行客户端时，在服务器的控制台中你都能看到这条语句。

下面是发生的事：

（1）一旦客户端建立连接，它就发送它的消息——Netty rocks!；

（2）服务器报告接收到的消息，并将其回送给客户端；

（3）客户端报告返回的消息并退出。

你说看到的都是预期的行为，现在让我们看看故障时如何被处理的。服务器应该还在运行，所以在服务器的控制台中按下 Ctrl+C 来停止该进程。一旦它停止，就再次使用下面的命令启动客户端：

mvn exec:java

客户端视图连接服务器，其预期运行在 localhost:9999 上。但是连接失败了（和预期的一样），因为服务器在这之前就已经停止了，所以在客户端导致了一个 java.net.ConnectException。这个异常触发了 EchoClientHandler 的 exceptionCaught()方法，打印出了栈跟踪并关闭了 Channel。

小结

--------------------------------------------------------------------------------

虽然只是一个简单的应用程序，但是它可以伸缩到支持数千并发连接——每秒可以比普通的基于套接字的 Java 应用程序处理多得多的消息。

## 相关笔记

- [netty-bytebuf](netty-bytebuf.md)
- [netty-websocket](netty-websocket.md)
- [netty-介绍](netty-introduction.md)
- [netty-传输](netty-transport.md)
- [netty-异步和事件驱动](netty-async-event-driven.md)
