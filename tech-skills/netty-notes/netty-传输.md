---
title: Netty<传输>
notebook: 专业技能
section: Netty
source: OneNote 本地全文索引导出
---

# Netty<传输>

## 传输是什么

流经网络的数据总是具有相同的类型：字节。这些字节是如何流动的主要取决于我们所说的网络传输——一个帮助我们抽象底层数据传输机制的概念。用户并不关心这些细节；他们只想确保他们的字节被可靠地发送和接收。

如果你有 Java 网络编程的经验，那么你可能已经发现，在某些时候，你需要支撑比预期多很多的并发连接。如果你随后尝试从阻塞传输切换到非阻塞传输，那么你可能会因为这两种网络 API 的截然不同而遇到问题。

然而，Netty 为它所有的传输实现提供了一个通用 API，这使得这种转换比你直接使用 JDK 所能够达到的简单得多。所产生的代码不会被实现的细节所污染，而你也不需要在你的整个代码库上进行广泛的重构。简而言之，你可以将时间花在其他更有成效的事情上。

## 案例研究：传输迁移

我们将从一个应用程序开始我们的对传输的学习，这个应用程序只简单地接受连接，向客户端写“Hi！”，然后关闭连接。

### 不通过 Netty 使用 OIO 和 NIO

我们将介绍使用 JDK API 的应用程序的阻塞（OIO）版本和异步（NIO）版本：

```java
// 阻塞（OIO）版本：直接使用 java.net
public void serve(int port) throws IOException {
    final ServerSocket socket = new ServerSocket(port);
    try {
        while (true) {
            final Socket clientSocket = socket.accept();      // 阻塞等待连接
            new Thread(() -> {
                try {
                    OutputStream out = clientSocket.getOutputStream();
                    out.write("Hi!\r\n".getBytes(Charset.forName("UTF-8")));
                    out.flush();
                    clientSocket.close();                     // 写完即关闭连接
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }).start();
        }
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

这段代码完全可以处理中等数量的并发客户端。但是随着应用程序变得流行起来，你会发现它并不能很好地伸缩到支撑成千上万的并发连入连接。你决定改用异步网络编程，但是很快就发现异步 API 是完全不同的，以至于现在你不得不重写你的应用程序：

```java
// 非阻塞（NIO）版本：直接使用 java.nio
public void serve(int port) throws IOException {
    ServerSocketChannel serverChannel = ServerSocketChannel.open();
    serverChannel.configureBlocking(false);
    serverChannel.socket().bind(new InetSocketAddress(port));

    Selector selector = Selector.open();
    serverChannel.register(selector, SelectionKey.OP_ACCEPT);   // 注册 ACCEPT 事件

    final ByteBuffer msg = ByteBuffer.wrap("Hi!\r\n".getBytes(Charset.forName("UTF-8")));
    while (true) {
        selector.select();                                       // 阻塞直到有就绪事件
        Iterator<SelectionKey> it = selector.selectedKeys().iterator();
        while (it.hasNext()) {
            SelectionKey key = it.next();
            it.remove();
            if (key.isAcceptable()) {                            // 新的连接
                ServerSocketChannel server = (ServerSocketChannel) key.channel();
                SocketChannel client = server.accept();
                client.configureBlocking(false);
                client.register(selector, SelectionKey.OP_WRITE); // 先注册写事件
            } else if (key.isWritable()) {                       // 可以写了
                SocketChannel client = (SocketChannel) key.channel();
                client.write(msg);
                if (!msg.hasRemaining()) {                        // 写完则关闭
                    client.close();
                }
            }
        }
    }
}
```

如上代码所作的事情与之前的版本完全相同，但是代码却截然不同。如果为了用于非阻塞 I/O 而重新实现这个简单的应用程序，都需要一次完全的重写的话，那么不难想象，移植真正复杂的应用程序需要付出什么样的努力。

### 通过 Netty 使用 OIO 和 NIO

使用 Netty 框架，编写这个应用程序的另一个阻塞版本：

```java
// Netty 的阻塞（OIO）版本
public class NettyOioServer {
    public void server(int port) throws InterruptedException {
        EventLoopGroup group = new OioEventLoopGroup();
        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(group)
             .channel(OioServerSocketChannel.class)             // ← 关键：OIO 传输
             .localAddress(new InetSocketAddress(port))
             .childHandler(new ChannelInitializer<SocketChannel>() {
                 @Override protected void initChannel(SocketChannel ch) {
                     ch.pipeline().addLast(new ChannelInboundHandlerAdapter() {
                         @Override
                         public void channelActive(ChannelHandlerContext ctx) {
                             ctx.writeAndFlush(Unpooled.copiedBuffer("Hi!\r\n",
                                     CharsetUtil.UTF_8))
                                .addListener(ChannelFutureListener.CLOSE);
                         }
                     });
                 }
             });
            ChannelFuture f = b.bind().sync();
            f.channel().closeFuture().sync();
        } finally {
            group.shutdownGracefully().sync();
        }
    }
}
```

#### 非阻塞的 Netty 版本

从阻塞（OIO）传输切换到非阻塞（NIO）传输需要做的所有变更：

```java
// 与 OIO 版本相比，只有两行不同
EventLoopGroup group = new NioEventLoopGroup();                  // ① OioEventLoopGroup → NioEventLoopGroup
...
.channel(NioServerSocketChannel.class)                           // ② OioServerSocketChannel → NioServerSocketChannel
```

因为 Netty 为每种传输的实现都暴露了相同的 API，所以无论选用哪一种传输的实现，你的代码都仍然几乎不受影响。在所有的情况下，传输的实现都依赖于 `interface Channel`、`ChannelPipeline` 和 `ChannelHandler`。

## 传输 API

传输 API 的核心是 `interface Channel`，它被用于所有的 I/O 操作。Channel 类的层次结构如下：

```
                    ┌─────────────────────┐
                    │   Channel (接口)     │
                    └──────────┬──────────┘
                               │  extends AttributeMap, Comparable<Channel>
                    ┌──────────▼──────────┐
                    │   AbstractChannel   │
                    └──────────┬──────────┘
          ┌────────────────────┼─────────────────────┬─────────────────────┐
          ▼                    ▼                     ▼                     ▼
AbstractNioChannel      LocalChannel         EmbeddedChannel      AbstractEpollChannel
          │                    │                     │                     │
NioSocketChannel /     LocalServerChannel   （测试用）           EpollSocketChannel
NioServerSocketChannel                                           EpollServerSocketChannel
```

如图所示，每个 Channel 都将会被分配一个 `ChannelPipeline` 和 `ChannelConfig`。`ChannelConfig` 包含了该 Channel 的所有配置设置，并且支持热更新。由于特定的传输可能具有独特的设置，所以它可能会实现一个 `ChannelConfig` 的子类型。

由于 Channel 是独一无二的，所以为了保证顺序将 Channel 声明为 `java.lang.Comparable` 的一个子接口。因此，如果两个不同的 Channel 实例都返回了相同的散列码，那么 `AbstractChannel` 中的 `compareTo()` 方法的实现将会抛出一个 `Error`。

`ChannelPipeline` 特有所有将应用于入站和出站数据以及事件的 `ChannelHandler` 实例，这些 `ChannelHandler` 实现了应用程序用于处理状态变化以及数据处理的逻辑。

`ChannelHandler` 的典型用途包括：

- 将数据从一种格式转换为另一种格式；
- 提供异常的通知；
- 提供 Channel 变为活动的或者非活动的通知；
- 提供当 Channel 注册到 EventLoop 或者从 EventLoop 注销时的通知；
- 提供有关用户自定义事件的通知。

### 拦截过滤器

`ChannelPipeline` 实现了一种常见的设计模式——拦截过滤器（Intercepting Filter）。UNIX 管道是另外一个熟悉的例子：多个命令被链接在一起，其中一个命令输出端将连接到命令行中下一个命令的输入端。

```bash
# UNIX 管道的类比：一个命令的输出是下一个命令的输入
cat access.log | grep "ERROR" | sort | uniq -c | sort -rn | head
```

你也可以根据需要通过添加或者移除 `ChannelHandler` 实例来修改 `ChannelPipeline`。通过利用 Netty 的这项能力可以构建出高度灵活的应用程序。例如，每当 STARTTLS 协议被请求时，你可以简单地通过向 `ChannelPipeline` 添加一个适当的 `ChannelHandler`（`SslHandler`）来按需地支持 STARTTLS 协议。

除了访问所分配的 `ChannelPipeline` 和 `ChannelConfig` 之外，也可以利用 Channel 的其他方法：

| 方法名 | 描述 |
| --- | --- |
| `eventLoop` | 返回分配给 Channel 的 EventLoop |
| `pipeline` | 返回分配给 Channel 的 ChannelPipeline |
| `isActive` | 如果 Channel 是活动的，则返回 true。活动的意义可能依赖于底层的传输。例如一个 Socket 传输一旦连接到了远程节点便是活动的，而一个 Datagram 传输一旦被打开便是活动的 |
| `localAddress` | 返回本地的 SocketAddress |
| `remoteAddress` | 返回远程的 SocketAddress |
| `write` | 将数据写到远程节点。这个数据将被传递给 ChannelPipeline，并且排队直到它被冲刷 |
| `flush` | 将之前写的数据冲刷到底层传输，如一个 Socket |
| `writeAndFlush` | 一个简便的方法，等同于调用 `write()` 并接着调用 `flush()` |

请记住，Netty 所提供的广泛功能只依赖于少量的接口。这意味着，你可以对你的应用程序逻辑进行重大的修改，而又无需大规模地重构你的代码库。

使用 `Channel.writeAndFlush()` 实现写数据并将其冲刷到远程节点：

```java
Channel channel = ...;
// writeAndFlush = write + flush
ChannelFuture future = channel.writeAndFlush(
        Unpooled.copiedBuffer("your data", CharsetUtil.UTF_8));
```

Netty 的 Channel 实现是线程安全的，因此你可以存储一个到 Channel 的引用，并且每当你需要向远程节点写数据时，都可以使用它，即使当时许多线程都在使用它。一个多线程写数据的简单例子：

```java
final Channel channel = ...;
// 多个线程同时向同一个 Channel 写数据是安全的
Runnable task = () -> channel.writeAndFlush(Unpooled.copiedBuffer(
        Thread.currentThread().getName() + " says hi", CharsetUtil.UTF_8));
for (int i = 0; i < 5; i++) {
    new Thread(task, "T" + i).start();
}
// 注意：线程安全指的是“写操作本身不会破坏 Channel 内部状态”，
// 出站消息仍然会按 pipeline 顺序串行通过 Handler。
```

## 内置的传输

Netty 内置了一些可开箱即用的传输。因为并不是它们所有的传输都支持每一种协议，所以你必须选择一个和你的应用程序所用的协议相容的传输。

| 名称 | 包 | 描述 |
| --- | --- | --- |
| NIO | `io.netty.channel.socket.nio` | 使用 `java.nio.channels` 包作为基础——基于选择器的方式 |
| Epoll | `io.netty.channel.epoll` | 有 JNI 驱动的 `epoll()` 和非阻塞 IO。这种传输支持只有在 Linux 上可用的多种特性，如 `SO_REUSEPORT`，比如 NIO 传输更快，而且是完全非阻塞的 |
| OIO | `io.netty.channel.socket.oio` | 使用 `java.net` 包作为基础——使用阻塞流 |
| Local | `io.netty.channel.local` | 可以在 VM 内部通过管道进行通信的本地传输 |
| Embedded | `io.netty.channel.embedded` | Embedded 传输，允许使用 ChannelHandler 而又不需要一个真正的基于网络的传输。这在测试你的 ChannelHandler 实现时非常有用 |

### NIO——非阻塞 I/O

NIO 提供了一个所有 I/O 操作的全异步的实现。它利用了自 NIO 子系统被引入 JDK 1.4 时便可用的基于选择器的 API。

选择器背后的基本概念是充当一个注册表，在那里你将可以请求在 Channel 的状态发生变化时得到通知。可能的状态变化有：

- 新的 Channel 已被接受并且就绪；
- Channel 连接已经完成；
- Channel 有已经就绪的可供读取的数据；
- Channel 可用于写数据。

选择器运行在一个检查状态变化并对其做出相应响应的线程上，在应用程序对状态的改变做出响应之后，选择器将会被重置，并将重复这个过程。

`class java.nio.channels.SelectionKey` 定义的位模式，一组应用程序正在请求通知的状态变化集：

| 名称 | 描述 |
| --- | --- |
| `OP_ACCEPT` | 请求在接受新连接创建 Channel 时获得通知 |
| `OP_CONNECT` | 请求在建立一个连接时获得通知 |
| `OP_READ` | 请求当数据已经就绪，可以从 Channel 中读取时获得通知 |
| `OP_WRITE` | 请求当可以向 Channel 中写更多的数据时获得通知。这处理了套接字缓冲区被完全填满的情况，这种情况通常发生在数据的发送速度比远程节点可处理的速度更快的时候 |

对于所有 Netty 的传输实现都共有的用户级别 API 完全地隐藏了这些 NIO 的内部细节：

```java
// 你在 Netty 里写的是这个（与传输无关）
b.group(new NioEventLoopGroup())
 .channel(NioServerSocketChannel.class);

// 而不是这个（JDK NIO 的底层细节，被 Netty 隐藏）
Selector selector = Selector.open();
serverChannel.register(selector, SelectionKey.OP_ACCEPT);
while (true) { selector.select(); /* 遍历 selectedKeys ... */ }
```

### 零拷贝

零拷贝（zero-copy）是一种目前只有在使用 NIO 和 Epoll 传输时才可使用的特性。它使你可以快速高效地将数据从文件系统移动到网络接口，而不需要将其内核空间复制到用户空间，其在像 FTP 或者 HTTP 这样的协议中可以显著地提升性能。但是，并不是所有的操作系统都支持这一特性。特别地，它对于实现了数据加密或者压缩的文件系统是不可用的——只能传输文件的原始内容。反过来说，传输已被加密的文件则不是问题。

```java
// 发送大文件时利用零拷贝（以具体版本的 API 为准）
File file = new File("bigfile.zip");
RandomAccessFile raf = new RandomAccessFile(file, "r");
ctx.writeAndFlush(new DefaultFileRegion(raf.getChannel(), 0, file.length()))
   .addListener(ChannelFutureListener.CLOSE);
```

### Epoll——用于 Linux 的本地非阻塞传输

正如我们之前所说的，Netty 的 NIO 传输基于 Java 提供的异步/非阻塞网络编程的通用抽象。虽然这保证了 Netty 的非阻塞 API 可以在任何平台上使用，但它也包含了相应的限制，因为 JDK 为了在所有系统上提供相同的功能，必须做出妥协。

Linux 作为高性能网络编程的平台，其重要性与日俱增，这催生了大量先进特性的开发，其中包括 epoll——一个高度可扩展的 I/O 事件通知特性。这个 API 自 Linux 内核版本 2.5.44（2002）被引入，提供了比旧 POSIX `select` 和 `poll` 系统调用更好的性能，同时现在也是 Linux 上非阻塞网络编程的事实标准。Linux JDK NIO API 使用了这些 epoll 调用。

Netty 为 Linux 提供了一组 NIO API，其以一种和它本身的设计更加一致的方式使用 epoll，并且以一种更加轻量的方式使用中断。如果你的应用程序旨在运行于 Linux 系统，那么请考虑利用这个版本的传输；你将发现在高负载下它的性能要优于 JDK 的 NIO 实现。

如使用 epoll 替代 NIO，只须要将 `NioEventLoopGroup` 替换为 `EpollEventLoopGroup`，并且将 `NioServerSocketChannel.class` 替换为 `EpollServerSocketChannel.class` 即可。

```java
// 仅在 Linux 上可用；需要 netty-transport-native-epoll 依赖
EventLoopGroup group = new EpollEventLoopGroup();
b.group(group).channel(EpollServerSocketChannel.class);
```

注意：epoll 传输需要引入额外的原生库依赖（`netty-transport-native-epoll`），并且在非 Linux 平台上会启动失败，部署前请确认运行环境。

### OIO——旧的阻塞 I/O

Netty 的 OIO 传输实现代表了一种折中：它可以通过常规的传输 API 使用，但是由于它是建立在 `java.net` 包的阻塞实现之上的，所以它不是异步的。但是，它仍然非常适合于某些用途。

例如，你可能需要移植使用了一些进行阻塞调用的库（如 JDBC）的遗留代码，而将逻辑转换为非阻塞的可能也是不切实际的。相反，你可以在短期内使用 Netty 的 OIO 传输，然后再将你的代码移植到纯粹的异步传输上。

在 `java.net` API 中，你通常会有一个用来接受到达正在监听的 `ServerSocket` 的新连接的线程。会创建一个新的和远程节点进行交互的套接字，并且会分配一个新的用于处理相应通信流量的线程。这是必需的，因为某个指定套接字上的任何 I/O 操作在任意的时间点上都可能会阻塞。使用单个线程来处理多个套接字，很容易导致一个套接字上的阻塞操作也捆绑了所有其他的套接字。

Netty 利用了 `SO_TIMEOUT` 这个 Socket 标志，它指定了等待一个 I/O 操作完成的最大毫秒数。如果操作在指定的时间间隔内没有完成，则将会抛出一个 `SocketTimeoutException`。Netty 将捕获这个异常并继续处理循环。在 EventLoop 下一次运行时，它将再次尝试。这实际上也是类似于 Netty 这样的异步框架能够支持 OIO 的唯一方式。

### 用于 JVM 内部通信的 Local 传输

Netty 提供了一个 Local 传输，用于在同一个 JVM 中运行的客户端和服务器程序之间的异步通信。同样，这个传输也支持对于所有 Netty 传输实现都共同的 API。

在这个传输中，和服务器 Channel 相关联的 `SocketAddress` 并没有绑定物理网络地址；相反，只要服务器还在运行，它就会被存储在注册表里，并在 Channel 关闭时注销。因为这个传输并不接受真正的网络流量，所以它并不能够和其他传输实现进行互操作。因此，客户端希望连接到（在同一个 JVM 中）使用了这个传输的服务器端时也必须使用它。除了这个限制，它的使用方式和其他的传输一模一样。

```java
// 服务端：绑定一个“本地地址”，不是真正的网络端口
ServerBootstrap sb = new ServerBootstrap();
sb.group(new DefaultEventLoopGroup())
  .channel(LocalServerChannel.class)
  .childHandler(...);
sb.bind(new LocalAddress("my-local-service")).sync();

// 客户端：必须同样使用 Local 传输
Bootstrap cb = new Bootstrap();
cb.group(new DefaultEventLoopGroup())
  .channel(LocalChannel.class)
  .handler(...);
cb.connect(new LocalAddress("my-local-service")).sync();
```

### Embedded 传输

Netty 提供了一种额外的传输，使得你可以将一组 `ChannelHandler` 作为帮助器类嵌入到其他的 `ChannelHandler` 内部。通过这种方式，你将可以扩展一个 `ChannelHandler` 的功能，而又不需要修改其内部代码。

不足为奇的是，Embedded 传输的关键是一个被称为 `EmbeddedChannel` 的具体的 Channel 实现。

```java
// 用 EmbeddedChannel 对 Handler 做单元测试
EmbeddedChannel channel = new EmbeddedChannel(new MyDecoderHandler());
// 写入入站数据，模拟网络收到的字节
channel.writeInbound(Unpooled.wrappedBuffer(new byte[]{0x01, 0x02}));
// 读取解码后的出站/入站结果
assertTrue(channel.finish());
```

`EmbeddedChannel` 常用方法（以具体版本为准）：

- `writeInbound(...)` / `readInbound()`：写入并读取入站消息；
- `writeOutbound(...)` / `readOutbound()`：写入并读取出站消息；
- `finish()`：结束测试并返回是否还有待处理的消息；
- `runPendingTasks()` / `runScheduledPendingTasks()`：手动推进任务执行；
- `checkException()`：抛出在处理过程中被吞掉的异常。

## 典型示例：把“Hi！”服务器从 OIO 迁移到 NIO 再到 Epoll

完整对比三套写法，体会“统一 API”的价值：

```java
public class TransportDemo {
    private static void start(EventLoopGroup boss, EventLoopGroup worker,
                              Class<? extends ServerChannel> channelClass, int port)
            throws InterruptedException {
        ServerBootstrap b = new ServerBootstrap();
        b.group(boss, worker)
         .channel(channelClass)                      // ← 唯一的差异点
         .childHandler(new ChannelInitializer<SocketChannel>() {
             @Override protected void initChannel(SocketChannel ch) {
                 ch.pipeline().addLast(new SimpleChannelInboundHandler<ByteBuf>() {
                     @Override protected void channelRead0(ChannelHandlerContext ctx, ByteBuf msg) {
                         ctx.writeAndFlush(msg.retain());          // 回声
                     }
                 });
             }
         });
        b.bind(port).sync().channel().closeFuture().sync();
    }

    public static void main(String[] args) throws Exception {
        // OIO 版本
        // start(new OioEventLoopGroup(), new OioEventLoopGroup(), OioServerSocketChannel.class, 9999);
        // NIO 版本
        start(new NioEventLoopGroup(1), new NioEventLoopGroup(), NioServerSocketChannel.class, 9999);
        // Epoll 版本（仅 Linux）
        // start(new EpollEventLoopGroup(1), new EpollEventLoopGroup(), EpollServerSocketChannel.class, 9999);
    }
}
```

验证：

```bash
# 启动后另开终端
nc 127.0.0.1 9999
hi
```

预期输出：服务端原样回送 `hi`，服务端控制台无异常。

## 常见问题与注意事项

1. **传输与协议必须相容。** NIO/Epoll/OIO 主要面向 TCP（也支持 UDP，需使用 `NioDatagramChannel` 等）；Local 只在 JVM 内可用；Embedded 不走网络。选错传输会导致连接根本建立不起来。
2. **OIO 不等于异步。** OIO 传输使用阻塞的 `java.net` API，Netty 通过 `SO_TIMEOUT` 把阻塞调用“切片”，使其表面行为与异步一致，但在高并发下伸缩性远不如 NIO/Epoll。只把它作为迁移过渡方案。
3. **Epoll 传输有平台与依赖限制。** 需要 Linux 环境与对应的 native 依赖；有些 Linux 发行版/内核不支持 `SO_REUSEPORT`，启用前请确认内核版本。
4. **`write()` 后忘记 `flush()`。** `write()` 只把消息放进出站缓冲（`ChannelOutboundBuffer`），不 flush 数据不会真正发出去。批量写可以多次 `write()` 后一次 `flush()`，兼顾吞吐与延迟。
5. **跨线程写同一个 Channel 是安全的，但顺序不保证。** Channel 内部状态线程安全，然而多个线程并发 `write()` 时，消息之间的相对顺序取决于它们到达 `EventLoop` 任务队列的先后。如果有顺序要求，请在同一个线程写，或在 Handler 内做排队。
6. **`ChannelConfig` 支持热更新，但不要在 I/O 线程外随意改。** 某些选项（如 `SO_RCVBUF`）修改后只对新连接生效，行为随传输实现而异，以具体版本为准。
7. **`compareTo()` 抛 Error 的坑。** Channel 实现了 `Comparable<Channel>`，其实现依赖 `hashCode()` 唯一性；如果两个 Channel 的散列码相同，`AbstractChannel.compareTo()` 会抛 `Error`。实践中不要依赖 Channel 的比较结果做业务排序。
8. **零拷贝的适用范围。** 只有 NIO 与 Epoll 传输支持；加密/压缩文件系统上不可用；而且零拷贝通常意味着只能传输原始内容，业务层无法在发送前做额外加工（因为数据不进入用户空间）。

## 小结

- **传输 = 字节如何在网络上流动的抽象**；Netty 用同一套 `Channel` / `ChannelPipeline` / `ChannelHandler` API 覆盖 NIO、Epoll、OIO、Local、Embedded 五种传输。
- 迁移传输时通常只需要改两处：`EventLoopGroup` 的实现类与 `channel()` 指定的 Channel 类型，业务 Handler 完全不用动。
- 选择建议：**Linux 生产环境优先 Epoll**（高负载性能更好、支持 `SO_REUSEPORT` 等特性）；**跨平台默认 NIO**；**遗留系统过渡用 OIO**；**单元测试用 Embedded**；**JVM 内通信用 Local**。
- 零拷贝是 NIO/Epoll 传输的额外加成，适合 FTP/HTTP 等大文件场景，但有平台与文件系统限制。

## 相关笔记

- [netty-bytebuf](netty-bytebuf.md)
- [netty-websocket](netty-websocket.md)
- [netty-介绍](netty-%E4%BB%8B%E7%BB%8D.md)
- [netty-异步和事件驱动](netty-%E5%BC%82%E6%AD%A5%E5%92%8C%E4%BA%8B%E4%BB%B6%E9%A9%B1%E5%8A%A8.md)
- [netty-第一款 netty 应用程序](netty-%E7%AC%AC%E4%B8%80%E6%AC%BE%20netty%20%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F.md)
