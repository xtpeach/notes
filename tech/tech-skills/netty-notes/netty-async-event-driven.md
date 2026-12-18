---
title: Netty<异步和事件驱动>
notebook: 专业技能
section: Netty
source: OneNote 本地全文索引导出
---

# Netty<异步和事件驱动>

> **一句话**：异步 + 事件驱动 = 「操作立即返回，完成时再通知你」+「用少量线程监听大量连接上的事件」，两者结合才让 Netty 能以任意顺序响应任意时刻产生的事件。

## 背景：Java 网络编程的演进

早期的网络编程开发人员，需要花费大量的时间去学习复杂的 C 语言套接字库，去处理它们在不同操作系统上出现的古怪问题。虽然最早的 Java（1995——2002）引入了足够多的面向对象 façade（门面）来隐藏一些棘手的细节问题，但是创建一个复杂的客户端/服务器协议仍然需要大量的样板代码（以及相当多的底层研究才能使它整个流畅地运行起来）。

那些最早期的 Java API（`java.net`）只支持由本地系统套接字库提供的所谓的阻塞函数。

以下是最重要的几点：

1. `ServerSocket` 上的 `accept()` 方法将会一直阻塞到一个连接建立①，随后返回一个新的 `Socket` 用于客户端和服务器之间的通信。该 `ServerSocket` 将继续监听传入的连接。

2. `BufferedReader` 和 `PrintWriter` 都衍生自 `Socket` 的输入输出流②。前者从一个字符输入流中读取文本，后者打印对象的格式化的表示到文本输出流。

3. `readLine()` 方法将会阻塞，直到在③处一个由行符或者回车符结尾的字符串被读取。

4. 客户端的请求已经被处理④。

对应的阻塞式服务端代码骨架大致如下：

```java
// 阻塞式服务端：一次只能处理一个连接
ServerSocket serverSocket = new ServerSocket(9999);
Socket clientSocket = serverSocket.accept();          // ① 阻塞，直到连接建立
BufferedReader in = new BufferedReader(
        new InputStreamReader(clientSocket.getInputStream()));  // ② 源自 Socket 的输入流
PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true);
String request, response;
while ((request = in.readLine()) != null) {          // ③ 阻塞，直到读到一行
    if ("Done".equals(request)) break;
    response = processRequest(request);               // ④ 处理客户端请求
    out.println(response);
}
```

这段代码片段将只能同时处理一个连接，要管理多个并发客户端，需要为每个新的客户端 `Socket` 创建一个新的 `Thread`，如下图所示：

```
        ┌───────────────┐
        │  ServerSocket │
        │   accept()    │
        └───┬───────┬───┘
            │       │
      new Thread  new Thread   ...（一连接一线程）
         │            │
      Socket      Socket
      read()      read()   ← 线程大量时间处于阻塞等待
```

让我们考虑一下这种方案的影响。第一，在任何时候都可能有大量的线程处于休眠状态，只是等待输入或者输出数据就绪，这可能算是一种资源浪费。第二，需要为每个线程的调用栈都分配内存，其默认值大小区间为 64KB 到 1MB，具体取决于操作系统。第三，即使 Java 虚拟机（JVM）在物理上可以支持非常大数量的线程，但是远在到达该极限之前，上下文切换所带来的开销就会带来麻烦，例如，在达到 10000 个连接的时候。

```mermaid
flowchart LR
    subgraph BIO["阻塞 I/O：一连接一线程"]
        A1["ServerSocket.accept()"] --> A2["Thread-1<br/>read() 阻塞等待"]
        A1 --> A3["Thread-2<br/>read() 阻塞等待"]
        A1 --> A4["Thread-N<br/>read() 阻塞等待"]
    end
    subgraph NIO["非阻塞 I/O：一个线程管多个连接"]
        B1["Selector.select()"] --> B2["就绪集合"]
        B2 --> B3["Thread-1 依次处理<br/>就绪的 Channel"]
        B4["Channel 1..N<br/>全部注册在同一个 Selector"] --> B1
    end
    BIO -.->|线程数 = 连接数<br/>大量线程空转休眠| C["内存 + 上下文切换开销"]
    NIO -.->|线程数 ≪ 连接数<br/>只处理就绪者| D["资源利用率高，可支撑十万级连接"]
```

图解说明：

- 左边 BIO 的每个线程绝大部分时间停在 `read()` 上「等数据」，既占内存（每线程调用栈）又不干活。
- 右边 NIO 的线程只在 `select()` 返回就绪集合后被唤醒，只对**已经就绪**的 Channel 做读写。
- 线程数与连接数解耦，是 NIO 能支撑十万级连接的根本原因，而不是「NIO 的 read 更快」。
- 代价是编程模型变复杂：必须写成状态机 + 回调，这就是 Netty 帮你封装的部分。

虽然这种并发方案对于支撑中小数量的客户端来说还算可以接收，但是为了支撑 100000 或者更多的并发连接所需要的资源使得它很不理想。幸运的是，还有一种方案。

## Java NIO

除了上面底层的阻塞系统调用之外，本地套接字库很早就提供了非阻塞调用，其为网络资源的利用率提供了相当多的控制：

- 可以使用 `setsockopt()` 方法配置套接字，以便读/写调用在没有数据的时候立即返回，也就是说，如果一个阻塞调用应该已经被阻塞了；
- 可以使用操作系统的事件通知 API 注册一组非阻塞套接字，以确定它们中是否有任何的套接字已经有数据可供读写。

Java 对于非阻塞 I/O 的支持是在 2002 年引入的，位于 JDK 1.4 的 `java.nio` 包中。

### 新的还是非阻塞的

NIO 最开始是新的输入/输出（New Input/Output）的英文缩写，但是，该 Java API 已经出现足够长的时间了，不再是“新的”了，因此，如今大多数的用户认为 NIO 代表非阻塞 I/O（Non-blocking I/O），而阻塞 I/O（blocking I/O）是旧的输入/输出（old input/output，OIO）。你也可能遇到它被成为普通 I/O（plain I/O）的时候。

### 选择器

下图展示了一个非阻塞设计，其实际上消除了上面所说的 OIO 的弊端：

```
        ┌──────────────────────────────┐
        │   单个线程 + Selector         │
        │  while(true) {               │
        │     select()  // 返回就绪集合 │
        │     遍历就绪 Channel 处理     │
        │  }                           │
        └──────────────────────────────┘
              ▲      ▲       ▲
              │      │       │
           Chan1  Chan2   Chan3 ...（成百上千个非阻塞连接）
```

`class java.nio.channels.Selector` 是 Java 的非阻塞 I/O 实现的关键。它使用了事件通知 API 以确定在一组非阻塞套接字中有哪些已经就绪能够进行 I/O 相关的操作。因为可以在任何的时间检查任意的读操作或者写操作的完成状态，一个单一的线程便可以处理多个并发的连接。

带来的好处是：

- 使用较少的线程便可以处理许多连接，因此也减少了内存管理和上下文切换所带来的开销；
- 当没有 I/O 操作需要处理的时候，线程也可以被用于其他任务。

总体看来，与阻塞 I/O 模型相比，这种模型提供了更好的资源管理：

| 对比项 | 阻塞 I/O（OIO） | 非阻塞 I/O（NIO） |
| --- | --- | --- |
| 线程与连接 | 1:1 | 1:N |
| 线程状态 | 大量时间阻塞等待 | 仅在有就绪事件时工作 |
| 内存开销 | 每线程调用栈 64KB～1MB | 线程数与连接数解耦 |
| 伸缩性 | 到万级连接即明显恶化 | 可支撑十万级连接 |
| 编程复杂度 | 低（顺序、同步） | 高（状态机、事件回调） |

尽管已经有许多直接使用 Java NIO API 的应用程序被构建了，但是要做到如此正确和安全并不容易。特别是，在高负载下可靠和高效地处理和调用 I/O 操作是一项繁琐而且容易出错的任务，最好留给高性能的网络编程专家——Netty。

## Netty 简介

以前，支持成千上万的并发客户端，还被认定为不可能的。然而今天，作为系统用户，我们将这种能力视为理所当然；同时作为开发人员，我们期望将水平线提得更高。因为我们知道，总会有更高的吞吐量和可扩展性的要求——在更低的成本的基础上进行交付。

不要低估了这最后一点的重要性。我们已经从漫长的痛苦经历中学到：直接使用底层的 API 暴露了复杂性，并且引入了对往往供不应求的技能的关键性依赖。这也就是，面向对象的基本概念：用较简单的抽象隐藏底层实现的复杂性。

这一原则也催生了大量框架的开发，它们为常见的编程任务封装了解决方案，其中的许多都和分布式系统的开发密切相关。我们可以确定地说：所有专业的 Java 开发人员都至少对它们熟知一二。对于我们许多人来说，它们已经变得不可或缺，因为它们既能满足我们的技术需求，又能满足我们的时间表。

在网络编程领域，Netty 是 Java 的卓越框架。它驾驭了 Java 高级 API 的能力，并将其隐藏在一个易于使用的 API 之后。Netty 使你可以专注于自己真正感兴趣的——你的应用程序的独一无二的价值。

### Netty 的特性总结

| 分类 | Netty 的特性 |
| --- | --- |
| 设计 | 统一的 API，支持多种传输类型，阻塞和非阻塞的 |
| | 简单而强大的线程模型 |
| | 真正的无连接数据报套接字支持 |
| | 链接逻辑组件以支持复用 |
| 易于使用 | 详实的 Javadoc 和大量的示例集 |
| | 不需要超过 JDK 1.6+ 的依赖。（一些可选的特性可能需要 Java 1.7+ 和/或额外的依赖） |
| 性能 | 拥有比 Java 的核心 API 更高的吞吐量以及更低的延迟 |
| | 得益于池化和复用，拥有更低的资源消耗 |
| | 最少的内存复制 |
| 健壮性 | 不会因为慢速、快速或者超载的连接而导致 OutOfMemoryError |
| | 消除在高速网络中 NIO 应用程序常见的不公平读/写比率 |
| 安全性 | 完整的 SSL/TLS 以及 StartTLS 支持 |
| | 可用于受限环境下，如 Applet 和 OSGI |
| 社区驱动 | 发布快速而且频繁 |

需要说明的是，上表中的依赖版本是 Netty 4.0/4.1 早期文档的描述，**新版本对 JDK 的最低要求可能已经提高，具体以具体版本为准**（请查阅对应版本的官方 README / pom）。

### 谁在使用 Netty

Netty 拥有一个充满活力并且不断壮大的用户社区，其中不乏大型公司，如 Apple、Twitter、Facebook、Google、Square 和 Instagram，还有流行的开源项目，如 Infinispan、HornetQ、Vert.x、Apache Cassandra 和 Elasticsearch，它们所有的核心代码都利用了 Netty 强大的网络抽象。在初创企业中，Firebase 和 Urban Airship 也在使用 Netty，前者用来做 HTTP 长连接，而后者用来支持各种各样的推送通知。

每当你使用 Twitter，你便是在使用 Finagle，它们基于 Netty 的系统间通信框架。Facebook 在 Nifty 中使用了 Netty，它们的 Apache Thrift 服务。可伸缩性和性能对这两家公司来说至关重要，他们也经常为 Netty 贡献代码。

反过来，Netty 也已经从这些项目中受益，通过实现 FTP、SMTP、HTTP 和 WebSocket 以及其他的基于二进制和基于文本的协议，Netty 扩展了它的应用范围以及灵活性。

## 异步和事件驱动

因为我们要大量地使用“异步”这个词，所以现在是一个澄清上下文的好时机。异步（也就是非同步）事件肯定大家都熟悉。考虑一下电子邮件：你可能会也可能不会收到你已经发出去的电子邮件对应的回复，或者你也可能会在正在发送一封电子邮件的时候收到一个意外的消息。异步事件也可以具有某种有序的关系。通常，你只有在已经问了一个问题之后才会得到一个和它对应的答案，而在你等待它的同时你也可以做点别的事情。

在日常的生活中，异步自然而然地就发生了，所以你可能没有对它考虑过多少。但是让一个计算机程序以相同的方式工作就会产生一些非常特殊的问题。本质上，一个既是异步的又是事件驱动的系统表现出一种特殊的、对我们来说极具价值的行为：**它可以以任意的顺序响应在任意的时间点产生的事件**。

这种能力对于实现最高级别的可伸缩性至关重要，定义为：“一种系统、网络或者进程在需要处理的工作不断增长时，可以通过某种可行的方式或者扩大它的处理能力来适应这种增长的能力。”

异步和可伸缩性之间的联系又是什么呢？

- 非阻塞网络调用使得我们可以不必等待一个操作的完成。完全是异步的 I/O 正是基于这个特性构建的，并且更进一步：异步方法会立即返回，并且在它完成时，会直接或者在稍后的某个时间点通知用户。
- 选择器使得我们能够通过较少的线程便可监视许多连接上的事件。

将这些元素结合在一起，与使用阻塞 I/O 来处理大量事件相比，使用非阻塞 I/O 来处理更快、更经济。从网络编程的角度来看，这是构建我们理想系统的关键，而且你会看到，这也是 Netty 的设计底蕴的关键。

## Netty 的核心组件

- Channel；
- 回调；
- Future；
- 事件和 ChannelHandler。

这些构建块代表了不同类型的构造：资源、逻辑以及通知。你的应用程序将使用它们来访问网络以及流经网络的数据。

```mermaid
mindmap
  root((Netty 核心组件))
    资源
      Channel
        NioSocketChannel
        NioServerSocketChannel
        EpollSocketChannel
        EmbeddedChannel
      ByteBuf
        堆内 / 堆外
        引用计数与池化
    通知
      回调
        ChannelHandler 回调方法
      Future
        ChannelFuture
        ChannelPromise
        ChannelFutureListener
    逻辑
      ChannelHandler
        入站 Inbound
        出站 Outbound
      ChannelPipeline
        入站：头 → 尾
        出站：尾 → 头
    线程模型
      EventLoop
        单线程
        任务队列
      EventLoopGroup
        bossGroup 接受连接
        workerGroup 读写业务
```

图解说明：

- 四个组件分别回答四个问题：**连接是什么**（Channel）、**谁来处理**（ChannelHandler + Pipeline）、**什么时候好了**（回调 / Future）、**在哪个线程上跑**（EventLoop）。
- 「通知」这一支有两条互补路径：回调是「框架主动调你的方法」，Future 是「你拿到一个句柄，等它完成后被通知」。
- Pipeline 是唯一把「逻辑」组织起来的东西，它决定事件的先后顺序。
- `ByteBuf` 虽不在原文的四要素里，但它是数据的载体，生命周期由引用计数管理，和「通知」机制一起构成了 Netty 的内存模型。

对于每个组件来说，我们都将提供一个基本的定义，并且在适当的情况下，还会提供一个简单的示例代码来说明它的用法。

### Channel

Channel 是 Java NIO 的一个基本构造。

它代表一个实体（如一个硬件设备、一个文件、一个网络套接字或者一个能够执行一个或者多个不同的 I/O 操作的程序组件）的开放连接，如读操作和写操作。

目前，可以把 Channel 看作是传入（入站）或者传出（出站）数据的载体。因此，它可以被打开或者被关闭，连接或者断开连接。

Netty 在 `java.nio.channels.Channel` 的基础上提供了自己的 `io.netty.channel.Channel` 接口，常见的重要方法包括：

| 方法 | 说明 |
| --- | --- |
| `eventLoop()` | 返回分配给该 Channel 的 `EventLoop` |
| `pipeline()` | 返回该 Channel 的 `ChannelPipeline` |
| `isActive()` | Channel 是否处于活动状态（语义随传输而定） |
| `localAddress()` / `remoteAddress()` | 本地/远程 `SocketAddress` |
| `write()` / `flush()` / `writeAndFlush()` | 出站写操作 |
| `close()` / `closeFuture()` | 关闭连接 / 等待关闭完成的 `ChannelFuture` |

### 回调

一个回调其实就是一个方法，一个指向已经被提供给另外一个方法的方法的引用。这使得后者可以在适当的时候调用前者。回调在广泛的编程场景中都有应用，而且也是在操作完成通知相关方最常见的方式之一。

Netty 在内部使用了回调来处理事件；当一个回调被触发时，相关的事件可以被一个 interface —— `ChannelHandler` 的实现处理。如下面例子所展示的一样：当一个新的连接已经被建立时，`ChannelHandler` 的 `channelActive()` 回调方法将会被调用，并将打印出一条信息。

```java
// 回调示例：连接建立时打印日志
public class ConnectHandler extends ChannelInboundHandlerAdapter {
    @Override
    public void channelActive(ChannelHandlerContext ctx) throws Exception {
        System.out.println("Channel " + ctx.channel() + " is active");
        // 注意：需要把事件继续向后传播时，应调用 super.channelActive(ctx)
        super.channelActive(ctx);
    }
}
```

### Future

Future 提供了另一种在操作完成时通知应用程序的方式。这个对象可以看作是一个异步操作的结果的占位符；它将在未来的某个时刻完成，并提供对其结果的访问。

JDK 预置了 `interface java.util.concurrent.Future`，但是其所提供的实现，只允许手动检查对应的操作是否已经完成，或者一直阻塞直到它完成。这是非常繁琐的，所以 Netty 提供了它自己的实现——`ChannelFuture`，用于在执行异步操作的时候使用。

`ChannelFuture` 提供了几种额外的方法，这些方法使得我们能够注册一个或者多个 `ChannelFutureListener` 实例。监听器的回调方法 `operationComplete()`，将会在对应的操作完成时被调用。然后监听器可以判断该操作是成功地完成了还是出错了。如果是后者，我们可以检索产生的 `Throwable`。简而言之，由 `ChannelFutureListener` 提供的通知机制消除了手动检查对应的操作是否完成的必要。

每个 Netty 的出站 I/O 操作都将返回一个 `ChannelFuture`；也就是说，它们都不会阻塞。正如我们前面所提到过的一样，Netty 完全是异步和事件驱动的。

如下展示了一个 `ChannelFuture` 作为一个 I/O 操作的一部分返回的例子。这里，`connect()` 方法将会直接返回，而不会阻塞，该调用将会在后台完成。这究竟什么时候会发生则取决于若干的因素，但这个关注点已经从代码中抽象出来了。因为线程不用阻塞以等待对应的操作完成，所以它可以同时做其他的工作，从而更加有效地利用资源。

```java
// ChannelFuture + ChannelFutureListener 的典型用法
Channel channel = ...;
ChannelFuture future = channel.connect(new InetSocketAddress("127.0.0.1", 9999));

// 方式一：注册监听器（推荐，完全不阻塞当前线程）
future.addListener(new ChannelFutureListener() {
    @Override
    public void operationComplete(ChannelFuture f) {
        if (f.isSuccess()) {
            // 连接成功：写入数据
            f.channel().writeAndFlush(Unpooled.copiedBuffer("Hi!", CharsetUtil.UTF_8));
        } else {
            // 失败：取出异常
            Throwable cause = f.cause();
            cause.printStackTrace();
        }
    }
});

// 方式二：阻塞等待结果（仅在引导阶段等确实需要同步的地方使用）
// future.sync();
```

以上代码显示了如何利用 `ChannelFutureListener`。首先，要连接到远程节点上。然后，要注册一个新的 `ChannelFutureListener` 到对 `connect()` 方法的调用所返回的 `ChannelFuture` 上。当该监听器被通知连接已经建立的时候，要检查对应的状态。如果该操作是成功的，那么将数据写到该 Channel。否则，要从 `ChannelFuture` 中检索对应的 `Throwable`。

需要注意的是，对错误的处理完全取决于你、目标，当然也包括目前任何对于特定类型的错误加以的限制。例如，如果连接失败，你可以尝试重新连接或者建立一个到另一个远程节点的连接。

如果你把 `ChannelFutureListener` 看作是回调的一个更加精细的版本，那么你是对的。事实上，回调和 Future 是相互补充的机制；它们相互结合，构成了 Netty 本身的关键构建块之一。

`ChannelFuture` / `ChannelPromise` 的生命周期是一个典型的状态机：

```mermaid
stateDiagram-v2
    [*] --> 未完成: 发起异步操作（connect / write / bind）
    未完成 --> 未完成: addListener() 追加监听器（可多次）
    未完成 --> 未完成: await() / sync() 阻塞等待
    未完成 --> 成功: setSuccess() / 操作正常完成
    未完成 --> 失败: setFailure(cause) / 抛出异常
    成功 --> [*]: 依次回调所有监听器 operationComplete()
    失败 --> [*]: 回调监听器，可用 cause() 取异常
    note right of 未完成
        未完成状态下：
        · isDone() = false
        · sync() 会阻塞当前线程
        · 在 EventLoop 线程里 sync() 可能死锁
    end note
```

图解说明：

- 一个 `ChannelFuture` 只有三种终局：成功、失败、被取消；未完成态可以反复追加监听器。
- 监听器**只会被调用一次**，因此在回调里判断 `isSuccess()` 是标准写法。
- `ChannelPromise` 是可写版本，Handler 内部用它回填结果（`setSuccess()` / `setFailure()`），普通业务代码只读 `ChannelFuture`。
- `sync()` / `await()` 是阻塞的，只应在引导阶段使用；在 Handler 回调里对未完成的 future 调用 `sync()` 极易死锁，因为完成它的正是当前线程。

### 事件和 ChannelHandler

Netty 使用不同的事件来通知我们状态的改变或者是操作的状态。这使得我们能够基于已经发生的事件来触发适当的动作。这些动作可能是：

- 记录日志；
- 数据转换；
- 流控制；
- 应用程序逻辑。

Netty 是一个网络编程框架，所以事件是按照它们与入站或出站数据流的相关性进行分类的。

可能由入站数据或者相关的状态更改而触发的事件包括：

- 连接已被激活或者连接失活（`channelActive` / `channelInactive`）；
- 数据读取（`channelRead` / `channelReadComplete`）；
- 用户事件（`userEventTriggered`）；
- 错误事件（`exceptionCaught`）。

出站事件是将来将会触发的某个动作的操作结果，这些动作包括：

- 打开或者关闭到远程节点的连接（`connect` / `bind` / `close`）；
- 将数据写到或者冲刷到套接字（`write` / `flush`）。

每个事件都可以被分给 `ChannelHandler` 类中的某个用户实现的方法。这是一个很好的将事件驱动范式直接转换为应用程序构件块的例子。下图展示了一个事件是如何被一个这样的 `ChannelHandler` 链处理的：

```
入站事件（read）
   │
   ▼
┌───────────────────┐
│ 解码器 Decoder    │  ByteBuf → POJO
├───────────────────┤
│ 业务 Handler A    │
├───────────────────┤
│ 业务 Handler B    │
└───────────────────┘
   │
   ▼
出站事件（write）反向流经 pipeline
```

Netty 的 `ChannelHandler` 为处理器提供了基本的抽象，我们会在适当的时候对 `ChannelHandler` 进行更多的说明，但是目前你可以认为每个 `ChannelHandler` 的实例都类似于一种为了响应特定事件而被执行的回调。

一条入站消息在 pipeline 上的完整事件传播时序：

```mermaid
sequenceDiagram
    participant S as Socket / Selector
    participant EL as EventLoop 线程
    participant H1 as Decoder
    participant H2 as 业务 Handler
    participant H3 as 后续 Handler
    S->>EL: select() 返回「读就绪」
    EL->>H1: fireChannelRead(ByteBuf)
    H1->>H1: 解码：字节 → POJO
    H1->>H2: fireChannelRead(POJO)
    H2->>H2: 业务逻辑处理
    alt 需要向下游继续传递
        H2->>H3: fireChannelRead(POJO)
        H3-->>H2: 处理完毕
    else 业务就地消费
        H2->>H2: 释放消息引用（或交给 SimpleChannelInboundHandler 自动释放）
    end
    EL->>H1: fireChannelReadComplete()
    H1->>H2: fireChannelReadComplete()
    H2->>EL: 可在此统一 flush()
    Note over EL,H3: 全程在同一个 EventLoop 线程上串行执行
```

图解说明：

- 传播的每一步都靠 Handler **显式调用** `ctx.fireXxx(...)`（或 `super.xxx(ctx)`）完成，忘了调用事件就此中断。
- `channelReadComplete` 表示「本轮批量读取结束」，是统一 `flush()` 的最佳时机，能减少系统调用次数。
- 整条链在同一个 `EventLoop` 线程上串行执行，所以链上的 Handler 之间共享状态不需要加锁。
- 某个 Handler 抛异常时，事件会转成 `exceptionCaught` 沿链继续传播，因此链上最好有兜底实现。

Netty 提供了大量预定义的可以开箱即用的 `ChannelHandler` 实现，包括用于各种协议（如 HTTP 和 SSL/TLS）的 `ChannelHandler`。在内部，`ChannelHandler` 自己也使用了事件和 Future，使得它们也成为了你的应用程序将使用的相同抽象的消费者。

### 1. Future、回调和 ChannelHandler

Netty 的异步编程模型是建立在 Future 和回调的概念之上的，而将事件派发到 `ChannelHandler` 的方法则发生在更深的层次上。结合在一起，这些元素就提供了一个处理环境，使你的应用程序逻辑可以独立于任何网络操作相关的顾虑而独立地演变。这也是 Netty 的设计方式的一个关键目标。

拦截操作以及高速地转换入站数据和出站数据，都只须要你提供回调或者利用操作所返回的 Future。这使得链接操作变得既简单又高效，并且促进了可重用的通用代码的编写。

### 2. 选择器、事件和 EventLoop

Netty 通过触发事件将 Selector 从应用程序中抽象出来，消除了所有本来将需要手动编写的派发代码。在内部，将会为每个 Channel 分配一个 `EventLoop`，用以处理所有事件，包括：

- 注册感兴趣的事件；
- 将事件派发给 `ChannelHandler`；
- 安排进一步的动作。

`EventLoop` 本身只由一个线程驱动，其处理了一个 Channel 的所有 I/O 事件，并且在该 `EventLoop` 的整个生命周期内都不会改变。这个简单而强大的设计消除了你可能有的在 `ChannelHandler` 实现中需要进行同步的任何顾虑，因此，你可以专注于提供正确的逻辑，用来在有感兴趣的数据要处理的时候执行。如同我们在详细探讨 Netty 的线程模型时将会看到的，该 API 是简单而紧凑的。

从网卡到一个字节被业务代码处理，中间经过的全部环节：

```text
  网卡
   │  ① 内核协议栈收到数据，放入 Socket 接收缓冲区
   ▼
  Selector / epoll
   │  ② 事件通知：某个 fd 读就绪（Netty 把它封装成 EventLoop 的一轮循环）
   ▼
  EventLoop 线程
   │  ③ 从 Socket 读出字节到 ByteBuf（堆外内存，池化分配）
   ▼
  ChannelPipeline
   │  ④ fireChannelRead(buf)：入站方向，头 → 尾
   ├──► Decoder       字节 → POJO（同时解决粘包/拆包）
   ├──► Aggregator    半包 → 完整消息
   └──► BusinessHandler   业务逻辑（你的代码在这里）
          │
          │ ⑤ ctx.writeAndFlush(resp)：出站方向，尾 → 头
          ▼
        Encoder       POJO → 字节
          ▼
        Head → Socket 发送缓冲区 → 网卡
```

图解说明：

- 第 ① 步在操作系统内核里完成，应用层完全无感知；第 ② 步是「什么时候有活干」的通知机制。
- 第 ③～⑤ 步全部发生在**同一个 EventLoop 线程**上，串行、不需要锁，这也是 `ByteBuf` 能安全传递的前提。
- 第 ④ 步的「头 → 尾」与第 ⑤ 步的「尾 → 头」方向相反，是 pipeline 最容易记混的地方。
- 业务 Handler 是唯一「只关心业务」的一层，其余各层都是 Netty 提供的可复用组件。

一个最小的 `EventLoopGroup` 使用示意：

```java
// bossGroup 负责 accept；workerGroup 负责已建立连接的读写与业务
EventLoopGroup bossGroup = new NioEventLoopGroup(1);
EventLoopGroup workerGroup = new NioEventLoopGroup();
try {
    ServerBootstrap b = new ServerBootstrap();
    b.group(bossGroup, workerGroup)
     .channel(NioServerSocketChannel.class)
     .childHandler(new ChannelInitializer<SocketChannel>() {
         @Override protected void initChannel(SocketChannel ch) {
             ch.pipeline().addLast(new LoggingHandler());
         }
     });
    ChannelFuture f = b.bind(9999).sync();
    f.channel().closeFuture().sync();
} finally {
    bossGroup.shutdownGracefully();
    workerGroup.shutdownGracefully();
}
```

## 常见问题与注意事项

1. **回调与监听器不要混用阻塞调用。** `ChannelFuture.sync()` / `await()` 会阻塞当前线程，如果你在 `EventLoop` 线程内（比如在 `ChannelHandler` 的回调里）对一个尚未完成的 future 调用 `sync()`，很可能直接死锁。经验法则：**引导阶段可以 sync，运行期一律用 listener**。
2. **`ChannelHandler` 的回调运行在 `EventLoop` 线程上。** 意味着同一 `EventLoop` 上的所有 Channel 共享一个线程，任何耗时操作都会拖累其他连接。CPU 密集或阻塞型任务请提交到独立线程池。
3. **同一个 Channel 的回调天然串行。** 因为一个 Channel 固定绑定一个 `EventLoop`，所以在 `ChannelHandler` 中访问该 Channel 的成员变量通常不需要加锁；但**不同 Channel 之间共享的对象仍然需要考虑并发**。
4. **区分入站与出站 Handler。** `ChannelInboundHandler` 处理入站事件，`ChannelOutboundHandler` 处理出站事件。编码器（`MessageToByteEncoder` 等）是出站，解码器（`ByteToMessageDecoder` 等）是入站，装错方向会导致事件不被触发。
5. **事件传播需要显式转发。** 在 `ChannelInboundHandlerAdapter` 中重写方法后，如果希望事件继续传给下一个 handler，必须调用 `super.xxx(ctx, ...)` 或 `ctx.fireXxx(...)`；同理出站用 `ctx.write()` 而不是 `ctx.channel().write()`（后者会从 pipeline 尾部重新走一遍）。
6. **`SimpleChannelInboundHandler` 与 `ChannelInboundHandlerAdapter` 的选择。** 前者会在 `channelRead0()` 返回后自动释放消息引用计数；后者需要你自行管理 `ByteBuf` 的释放。
7. **`@Sharable` 标注的 Handler 必须保证线程安全。** 不带 `@Sharable` 的 Handler 实例不能被多个 pipeline 共享（会抛异常），因为它可能在多个 `EventLoop` 线程上被并发调用。
8. **版本差异。** 文中提到的 JDK 依赖版本、部分类名与行为在不同 Netty 版本间可能变化，具体以具体版本为准。

## 小结

以上介绍了 Netty 框架的背景知识，包括 Java 网络编程 API 的演变过程，阻塞和非阻塞网络操作之间的区别，以及异步 I/O 在高容量、高性能的网络编程中的优势。

然后，我们概述了 Netty 的特性、设计和优点，其中包括 Netty 异步模型的底层机制，包括回调、Future 以及它们的结合使用。我们还谈到了事件是如何产生的以及如何拦截和处理它们。

一句话总结：**Netty 用 `Channel` 表示连接资源，用 `EventLoop` 承载线程与事件循环，用回调与 `ChannelFuture` 做异步通知，用 `ChannelHandler` + `ChannelPipeline` 组织业务逻辑**。理解这四者的关系，就理解了 Netty 的骨架。

## 相关笔记

- [netty-bytebuf](netty-bytebuf.md)
- [netty-websocket](netty-websocket.md)
- [netty-介绍](netty-introduction.md)
- [netty-传输](netty-transport.md)
- [netty-第一款 netty 应用程序](netty-first-application.md)
