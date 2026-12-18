---
title: Netty<介绍>
notebook: 专业技能
section: Netty
source: OneNote 本地全文索引导出
---

# Netty<介绍>

> **一句话**：Netty 把 JDK NIO 的复杂性包装成 `Channel` / `EventLoop` / `ChannelPipeline` / `ChannelHandler` / `ByteBuf` 五个抽象，让你在享受非阻塞高并发的同时，还能用「搭积木」的方式实现任意协议。

## 什么是 Netty？

Netty 是一个利用 Java 的高级网络的能力，隐藏其背后的复杂性而提供一个易于使用的 API 的客户端/服务器框架。

Netty 是一个广泛使用的 Java 网络编程框架（Netty 在 2011 年获得了 Duke's Choice Award）。它活跃和成长于用户社区，像大型公司 Facebook 和 Instagram 以及流行开源项目如 Infinispan、HornetQ、Vert.x、Apache Cassandra 和 Elasticsearch 等，都利用其强大的对于网络抽象的核心代码。

用一句话概括 Netty 的定位：**它是一个基于事件驱动、异步非阻塞模型的网络应用框架，同时也是一个可以直接用来实现自定义协议的编解码（codec）与业务处理的“网络编程工具箱”**。它既不是 Web 容器，也不是应用服务器，而是一个更底层的网络通信框架。

从职责上看，Netty 主要解决三件事：

1. **连接与 I/O 管理**：屏蔽阻塞/非阻塞、Selector、epoll 等操作系统与 JDK 层面的差异，统一成 `Channel`、`EventLoop` 这套抽象。
2. **协议编解码**：提供 `ByteBuf` + `ChannelHandler` 的流水线（pipeline），把字节流切成帧、解析成 Java 对象。
3. **线程模型与资源管理**：通过 EventLoop 单线程绑定 Channel 的模型，避免业务代码里到处加锁；通过池化缓冲区降低 GC 压力。

Netty 的整体分层架构：

```mermaid
flowchart TD
    subgraph APP["应用层（你的代码）"]
        A1["Bootstrap / ServerBootstrap"]
        A2["自定义 ChannelHandler"]
        A3["业务线程池（可选）"]
    end
    subgraph CORE["Netty 核心抽象层"]
        B1["Channel<br/>连接的抽象"]
        B2["ChannelPipeline<br/>Handler 编排"]
        B3["EventLoop / EventLoopGroup<br/>线程模型"]
        B4["ChannelFuture / ChannelPromise<br/>异步通知"]
        B5["ByteBuf / ByteBufAllocator<br/>数据容器与池化"]
    end
    subgraph CODEC["协议与编解码层"]
        C1["FrameDecoder 系列<br/>粘包拆包"]
        C2["HttpServerCodec / WebSocket"]
        C3["SslHandler / TLS"]
        C4["Protobuf / 自定义编解码"]
    end
    subgraph TRANS["传输层"]
        D1["NIO（Selector）"]
        D2["Epoll（Linux 原生）"]
        D3["OIO（阻塞）"]
        D4["Local / Embedded"]
    end
    subgraph OS["操作系统"]
        E1["Socket / epoll / sendfile"]
    end
    APP --> CORE
    CORE --> CODEC
    CODEC --> TRANS
    TRANS --> OS
```

图解说明：

- 自上而下，越往下越接近操作系统；**你写的代码只碰最上面两层**，下面三层由 Netty 负责。
- 「核心抽象层」是 Netty 的骨架，也是所有传输、协议实现共享的同一套 API。
- 「协议与编解码层」全部是可插拔的 `ChannelHandler`，按需 `addLast` 到 pipeline 里；不用的协议就不装。
- 「传输层」的切换只影响最下面两行，上面的 Handler 与业务逻辑完全不用改——这是「统一 API」的直接收益。

### Netty 的典型应用场景

- **RPC 框架的网络层**：Dubbo、gRPC-Java 生态中的诸多实现、以及大量自研 RPC 框架都基于 Netty。
- **消息队列与中间件**：RocketMQ、Kafka（部分版本的自研网络层之外）、Elasticsearch 的节点间通信等。
- **长连接与推送**：IM、推送服务、WebSocket 网关、游戏服务器。
- **HTTP 网关与代理**：自研网关、反向代理、API 网关的底层通信层。
- **物联网与工控协议**：MQTT、Modbus、各种私有二进制协议的自定义编解码。

## Netty 和 Tomcat 有什么不同？

Netty 和 Tomcat 最大的区别就在于通信协议，Tomcat 是基于 Http 协议的，他的实质是一个基于 http 协议的 web 容器，但是 Netty 不一样，他能通过编程自定义各种协议，因为 netty 能够通过 codec 自己来编码/解码字节流，完成类似 redis 访问的功能，这就是 netty 和 tomcat 最大的不同。

有人说 netty 的性能就一定比 tomcat 性能高，其实不然，tomcat 从 6.x 开始就支持了 nio 模式，并且后续还有 APR 模式——一种通过 jni 调用 apache 网络库的模式，相比于旧的 bio 模式，并发性能得到了很大提高，特别是 APR 模式，而 netty 是否比 tomcat 性能更高，则要取决于 netty 程序作者的技术实力了。

可以把两者的关系理解为：

| 维度 | Tomcat | Netty |
| --- | --- | --- |
| 定位 | Servlet 容器 / Web 服务器 | 通用网络通信框架 |
| 协议 | 主要围绕 HTTP/1.1、HTTP/2、WebSocket | 任意协议，靠 `ChannelHandler` 自行编解码 |
| 使用方式 | 部署 war 包 / 内嵌启动，遵守 Servlet 规范 | 写 `ChannelHandler` + `ServerBootstrap`，完全由代码控制 |
| 线程模型 | 由容器管理线程池与连接器 | `EventLoopGroup` + `EventLoop`，单线程驱动多个 Channel |
| 是否可以直接跑业务 | 可以，直接写 Servlet/Filter | 业务逻辑需自行组织，通常与 Spring 等整合 |

实际上，**Tomcat 的 NIO 连接器本身就与 Netty 解决的是同一类问题（基于 Selector 的非阻塞 I/O）**，只是 Tomcat 把这一层封装在了容器内部、对外暴露的是 Servlet API。所以“Netty 一定比 Tomcat 快”这个结论不成立：真实的吞吐取决于协议实现、业务逻辑、线程模型配置、对象分配情况等。Netty 的优势在于它把网络层完全交还给你，让你可以针对协议做精细优化。

## 为什么 Netty 受欢迎？

1. 并发高
2. 传输快
3. 封装好

这三点是 Netty 被广泛采用的直接原因，下面分别展开。

## Netty 为什么并发高？

Netty 是一款基于 NIO（Nonblocking I/O，非阻塞 IO）开发的网络通信框架，对比于 BIO（Blocking I/O，阻塞 IO），他的并发性能得到了很大提高。

### 阻塞 IO 的通信方式

在 BIO 中，一个典型的服务端模型是“**一连接一线程**”：

```java
// 典型的 BIO 服务端骨架（简化示意）
ServerSocket serverSocket = new ServerSocket(8080);
while (true) {
    Socket socket = serverSocket.accept();          // 阻塞，直到有连接建立
    new Thread(() -> {
        try (BufferedReader in = new BufferedReader(
                new InputStreamReader(socket.getInputStream()));
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true)) {
            String line;
            while ((line = in.readLine()) != null) { // 阻塞，直到读到一行
                out.println("echo: " + line);
            }
        } catch (IOException e) {
            // 处理异常
        }
    }).start();
}
```

在 BIO 中，等待客户端发数据这个过程是阻塞的，这样就造成了一个线程只能处理一个请求的情况，而机器能支持的最大线程数是有限的，这就是为什么 BIO 不能支持高并发的原因。

具体来说，BIO 模型的瓶颈有三处：

- **线程与连接 1:1**：连接数上去了，线程数也必须跟着上去，而线程本身是有成本的（每个线程的调用栈默认 64KB～1MB，取决于操作系统）。
- **大量线程处于休眠**：这些线程并不在干活，只是在等 `read()` 返回，属于纯粹的内存与调度浪费。
- **上下文切换开销**：即使 JVM 物理上能创建非常多的线程，远在达到极限之前，上下文切换就会拖垮系统。经验上到 10000 个连接时，问题就已经很明显了。

### 非阻塞 IO 的通信方式

而 NIO 中，当一个 Socket 建立好之后，Thread 并不会阻塞去接收这个 Socket，而是将这个请求交给 Selector，Selector 会不断的去遍历所有的 Socket，一旦又一个 Socket 建立完成，他会通知 Thread，然后 Thread 处理完数据再返回给客户端——这个过程是阻塞的，这样就能让一个 Thread 处理更多的请求了。

可以看出 NIO 的单线程能处理连接的数量比 BIO 要高出很多，因为 NIO 中出现了 Selector。

更准确地说，`Selector` 是 Java NIO 的“**事件通知注册表**”：你把非阻塞的 `SocketChannel` 注册到 Selector 上并声明感兴趣的事件（`OP_ACCEPT`、`OP_CONNECT`、`OP_READ`、`OP_WRITE`），然后调用 `select()`，它会返回当前已经就绪的通道集合。应用线程只处理“就绪”的那些通道，而不是挨个去阻塞等待。

下面两张图是基于 BIO 的处理流程和 netty 的处理流程：

BIO 的处理流程：

```
主线程 while(true)
   └─ accept()  阻塞
        └─ 为每个连接 new Thread()
              └─ read() 阻塞 → 业务处理 → write() → 继续 read() 阻塞
```

NIO 的处理流程：

```
主线程 while(true)
   └─ selector.select()   // 阻塞，但一次可能返回多个就绪事件
        └─ 遍历 selectedKeys
              ├─ OP_ACCEPT  → 注册新 Channel，继续监听
              ├─ OP_READ    → 读数据（此时读不会阻塞）→ 业务处理 → 写回
              └─ OP_WRITE   → 继续写缓冲区中剩余数据
```

Netty 在此之上又做了三件让“并发高”真正落地的事：

1. **把 Selector 的事件循环封装成 `EventLoop`**，一个 `EventLoop` 就是一个线程，可以管理成百上千个 Channel；一组 `EventLoop` 构成 `EventLoopGroup`。
2. **主从线程组分离**：`bossGroup` 只负责 `accept`，`workerGroup` 负责读写与业务处理，避免 accept 与读写互相干扰。
3. **任务队列**：`EventLoop` 除了处理 I/O 事件，还可以执行你提交的任务（`eventLoop.execute(...)`、`schedule(...)`），这样连业务中的耗时操作也能被纳入同一套线程模型。

## Netty 为什么传输快？

Netty 的传输快其实也是依赖了 NIO 的一个特性——零拷贝。

Java 的内存有堆内存、栈内存和字符串常量池等等，其中堆内存是占用内存空间最大的一块，也是 Java 对象存放的地方，一般我们的数据如果需要从 IO 读取到堆内存，中间需要经过 Socket 缓冲区，也就是说一个数据会被拷贝两次才能到达他的终点，如果数据量大，就会造成不必要的资源浪费。

Netty 针对这种情况，使用了 NIO 中的另一大特性——零拷贝，当他需要接收数据的时候，他会再堆内存之外开辟一块内存，数据就直接从 IO 读到了那块内存中去，在 netty 里面通过 ByteBuf 可以直接对这些数据进行直接操作，从而加快了传输速度。

传统数据拷贝：

```
网卡 → 内核 Socket 缓冲区 → (copy) → 堆外/堆内临时缓冲 → (copy) → 堆内 byte[]
```

零拷贝：

```
网卡 → 内核 Socket 缓冲区 → (copy) → 堆外内存(DirectBuffer)
                                        └─ Netty ByteBuf 直接在此之上操作
```

需要强调的是：**Netty 语境下的“零拷贝”有两层含义**，容易混淆：

- **广义零拷贝（减少用户态拷贝次数）**：把数据直接读到堆外内存（direct buffer），业务通过 `ByteBuf` 在这块内存上原地操作，避免再拷贝到 `byte[]`。严格说这次从内核到用户态的拷贝仍然是存在的。
- **真正的内核级零拷贝（`sendfile` / `FileRegion` / `transferTo`）**：发送文件时，`Channel.writeAndFlush(new DefaultFileRegion(file, 0, length))` 或基于 `FileChannel.transferTo()`，可以让数据直接从文件系统缓冲移动到网卡缓冲区，不经过用户空间。Netty 的 NIO 与 Epoll 传输支持这一特性，但并非所有操作系统都支持，而且**对已加密或已压缩的文件系统不可用**（只能传输原始内容）；反过来说，传输一个本身已被加密的文件则没有问题。

此外，Netty 在缓冲区层面还有两个提速手段：

- **复合缓冲区（`CompositeByteBuf`）**：把多个 `ByteBuf` 逻辑上合并成一个，发送时不需要把多段数据拼成一块连续内存再写出。
- **缓冲区池化（`PooledByteBufAllocator`）**：复用已分配的缓冲区，减少 `malloc/free`（堆外内存分配/释放）的系统调用开销与 GC 压力。

## 典型示例：一个最小的 Netty 服务端

下面给出一个可以直接跑起来的骨架，演示“Netty 到底长什么样”。依赖以具体版本为准，建议使用 Maven 中央仓库上的最新稳定版：

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-all</artifactId>
    <!-- 版本以具体版本为准，这里仅作占位 -->
    <version>4.1.x</version>
</dependency>
```

```java
public class EchoServer {
    public static void main(String[] args) throws InterruptedException {
        // bossGroup：只负责接受新连接
        EventLoopGroup bossGroup = new NioEventLoopGroup(1);
        // workerGroup：负责已建立连接的读写与业务处理
        EventLoopGroup workerGroup = new NioEventLoopGroup();

        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
             .channel(NioServerSocketChannel.class)          // 指定 NIO 传输
             .childHandler(new ChannelInitializer<SocketChannel>() {
                 @Override
                 protected void initChannel(SocketChannel ch) {
                     ch.pipeline().addLast(new EchoServerHandler());
                 }
             })
             .option(ChannelOption.SO_BACKLOG, 128)
             .childOption(ChannelOption.SO_KEEPALIVE, true);

            // bind() 是异步的，sync() 等待绑定完成
            ChannelFuture f = b.bind(8080).sync();
            System.out.println("Server started on 8080");
            // 阻塞直到服务端 Channel 关闭
            f.channel().closeFuture().sync();
        } finally {
            // 优雅关闭，释放线程与缓冲区资源
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }
}

class EchoServerHandler extends ChannelInboundHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        // 把收到的数据原样写回；writeAndFlush = write + flush
        ctx.writeAndFlush(msg);
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        cause.printStackTrace();
        ctx.close();   // 关闭连接
    }
}
```

运行与验证：

```bash
# 启动服务端
mvn -q compile exec:java -Dexec.mainClass=EchoServer

# 另开一个终端，用 telnet 或 nc 测试
nc 127.0.0.1 8080
hello
```

预期输出：客户端输入 `hello` 后，会立即收到服务端原样回送的 `hello`；服务端控制台会打印 `Server started on 8080`。

这段代码里体现了 Netty 的几个核心概念：`ServerBootstrap`（引导）、`EventLoopGroup`（线程模型）、`NioServerSocketChannel`（传输）、`ChannelInitializer`（为每个新连接装配 pipeline）、`ChannelInboundHandlerAdapter`（业务逻辑）。

## 常见问题与注意事项

1. **不要在 EventLoop 线程里做阻塞操作。** `ChannelHandler` 的回调都运行在 `EventLoop` 线程上，一个耗时的数据库查询或同步 RPC 调用会阻塞该 `EventLoop` 上所有其他连接。正确做法是把耗时任务丢到独立业务线程池，或者使用 `ctx.executor().execute(...)` / `eventLoop.schedule(...)`（若该操作本身是异步的）。
2. **ByteBuf 的引用计数必须正确释放。** 堆外内存不受 GC 直接管理，`ByteBuf` 采用引用计数（reference counting）。原则上“谁最后使用谁释放”：入站消息在 `SimpleChannelInboundHandler` 中由框架自动释放；若使用 `ChannelInboundHandlerAdapter` 并持有消息引用，必须手动 `ReferenceCountUtil.release(msg)` 或在 `channelReadComplete()` 中释放，否则会造成内存泄漏。生产环境建议开启泄漏检测（`ResourceLeakDetector.setLevel(...)`）。
3. **`write()` 与 `flush()` 的区别。** `write()` 只是把数据放进出站缓冲，`flush()` 才会真正推到底层传输。批量写场景下可以多次 `write()` 最后一次 `flush()`，以减少系统调用。
4. **TCP 是字节流协议，没有消息边界。** 不能假设“一次 `channelRead` 正好收到一个完整业务包”，必须使用LengthFieldBasedFrameDecoder、DelimiterBasedFrameDecoder 等拆包器，或自定义协议并在编解码器里处理半包/粘包。
5. **线程数怎么配。** `NioEventLoopGroup` 默认线程数是 `Runtime.getRuntime().availableProcessors() * 2`（以具体版本为准）。`bossGroup` 通常 1 个线程即可；`workerGroup` 在纯 I/O 密集场景可按 CPU 核数 2 倍设置，若业务较重则应把业务处理放到独立线程池，避免与 I/O 线程抢时间。
6. **堆内 vs 堆外缓冲区的取舍。** 堆外缓冲区（direct）适合 I/O 传输（少一次拷贝），但分配/释放成本高、且需要自己管引用计数；堆内缓冲区由 JVM 管理，适合生命周期短、数据量小的场景。Netty 默认使用池化的堆外缓冲区。
7. **版本差异。** Netty 4.x 与 5.x 的 API 与内部实现有差异（5.x 长期处于 alpha 且已不再活跃维护），生产上建议使用 4.1.x 系列的稳定版本；具体 API 细节以具体版本为准。

## 小结

- Netty 是一个**异步、事件驱动、非阻塞**的 Java 网络编程框架，通过 `Channel`、`EventLoop`、`ChannelPipeline`、`ChannelHandler`、`ByteBuf` 这几个核心抽象，把 JDK NIO 的复杂性隐藏起来。
- 它与 Tomcat 的本质区别在于**协议是否可自定义**：Tomcat 是 HTTP/Servlet 容器，Netty 是通用网络框架。
- “并发高”来自 NIO 的 Selector 模型 + Netty 的 EventLoop 线程模型；“传输快”来自堆外内存、复合缓冲区、池化以及内核级零拷贝；“封装好”来自统一的 API 与丰富的开箱即用 `ChannelHandler`。
- 用好 Netty 的关键不在于记住 API，而在于**遵守它的线程模型与内存模型**：不在 I/O 线程里阻塞、不泄漏 ByteBuf、正确处理半包粘包。

延伸阅读可参考本目录下的《Netty<异步和事件驱动>》《Netty<传输>》《Netty<ByteBuf>》《Netty<第一款 Netty 应用程序>》《Netty<Websocket>》几篇笔记。

## 相关笔记

- [netty-bytebuf](netty-bytebuf.md)
- [netty-websocket](netty-websocket.md)
- [netty-传输](netty-transport.md)
- [netty-异步和事件驱动](netty-async-event-driven.md)
- [netty-第一款 netty 应用程序](netty-first-application.md)
