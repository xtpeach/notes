---
title: Netty<Websocket>
notebook: 专业技能
section: Netty
source: OneNote 本地全文索引导出
---

# Netty<Websocket>

## 背景：为什么需要 WebSocket

HTTP 是典型的“请求-响应”协议：客户端发起请求，服务器返回响应，交互就结束了。如果服务器有新的数据要主动推给客户端，传统的 HTTP 只能靠以下几种变通手段：

- **短轮询（polling）**：客户端定时发请求问“有新消息吗”。实时性差、请求开销大。
- **长轮询（long polling）**：客户端发请求后服务器先挂住，直到有数据或超时才返回。比短轮询好，但每次仍要重建请求与响应。
- **HTTP 长连接 + SSE（Server-Sent Events）**：服务端可以单向持续推送文本，但客户端到服务端仍是普通请求，且不能高效承载二进制与双向高频交互。

**WebSocket** 是为了解决这类场景而设计的协议：它复用一次 HTTP 握手，把连接从“半双工的请求-响应”升级（Upgrade）为“全双工的长连接”。握手完成后，双方都可以随时向对方发送数据帧，连接保持打开，直到一方主动关闭。

WebSocket 的主要特点：

- **全双工**：客户端和服务端可同时发送数据。
- **单条长连接**：一次握手，之后所有消息复用同一连接，避免重复建连与 HTTP 头开销。
- **帧（frame）协议**：消息被拆分为文本帧、二进制帧、延续帧，并内置 ping/pong 保活与关闭帧。
- **与 HTTP 同端口**：握手阶段就是 HTTP 请求，可以通过 `Upgrade: websocket` 与普通 HTTP 服务共存。
- **浏览器原生支持**：现代浏览器都提供 `new WebSocket(url)` API。

典型应用场景：IM/在线客服、实时行情与交易看板、协同编辑、在线游戏、消息推送、监控大屏。

## 核心概念

### 握手（Handshake）

WebSocket 连接从一个 HTTP 请求开始，客户端带上关键头：

```http
GET /websocket HTTP/1.1
Host: localhost:8080
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

服务端校验后返回 `101 Switching Protocols`：

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

其中 `Sec-WebSocket-Accept` 是由客户端的 `Sec-WebSocket-Key` 与固定 GUID 拼接后做 SHA-1、再 Base64 编码得到的，客户端会用同样的算法校验，防止非 WebSocket 服务器误响应。`Sec-WebSocket-Version` 目前事实标准是 13（RFC 6455）。

握手成功后，这条 TCP 连接上跑的就不再是 HTTP，而是 WebSocket 的二进制帧协议。

### 帧类型

Netty 在 `io.netty.handler.codec.http.websocketx` 包中提供了对应的消息类型（类名以具体版本为准）：

| Netty 类型 | 说明 |
| --- | --- |
| `TextWebSocketFrame` | 文本帧，UTF-8 编码 |
| `BinaryWebSocketFrame` | 二进制帧 |
| `ContinuationWebSocketFrame` | 分片消息的延续帧 |
| `PingWebSocketFrame` | 保活探测帧，对端应回 Pong |
| `PongWebSocketFrame` | 对 Ping 的响应 |
| `CloseWebSocketFrame` | 关闭帧，携带状态码与原因 |
| `WebSocketFrame` | 以上类型的父类 |

对应的处理方式通常是：`TextWebSocketFrame` 走业务逻辑；`PingWebSocketFrame` 直接 `ctx.writeAndFlush(new PongWebSocketFrame(frame.content().retain()))`；`CloseWebSocketFrame` 关闭连接。

### Netty 中的关键组件

| 组件 | 作用 |
| --- | --- |
| `HttpServerCodec` | HTTP 编解码，是握手阶段的基础 |
| `HttpObjectAggregator` | 把 HTTP 消息分段聚合成 `FullHttpRequest`（握手需要完整请求） |
| `WebSocketServerProtocolHandler` | 一站式处理握手、ping/pong、关闭帧，并触发用户事件 |
| `WebSocketFrameAggregator` | 把多个分片帧聚合成完整消息 |
| `WebSocketServerHandshakerFactory` / `WebSocketServerHandshaker` | 手写握手流程时使用 |
| `WebSocketClientHandshakerFactory` / `WebSocketClientHandshaker` | 客户端握手 |
| `WebSocketFrame` 及其子类 | 帧消息载体 |

## 详细机制

### 服务端 pipeline 的装配

一个完整的 WebSocket 服务端 pipeline 通常是：

```
HttpServerCodec            → HTTP 编解码（握手用）
   ↓
HttpObjectAggregator(64K)  → 聚合成 FullHttpRequest / FullHttpResponse
   ↓
WebSocketServerProtocolHandler("/websocket")  → 处理握手 + 帧协议
   ↓
（可选）WebSocketFrameAggregator(1M)          → 聚合分片帧
   ↓
业务 Handler                → 处理 TextWebSocketFrame / BinaryWebSocketFrame
```

装配代码：

```java
ServerBootstrap b = new ServerBootstrap();
b.group(bossGroup, workerGroup)
 .channel(NioServerSocketChannel.class)
 .childHandler(new ChannelInitializer<SocketChannel>() {
     @Override
     protected void initChannel(SocketChannel ch) {
         ChannelPipeline p = ch.pipeline();
         p.addLast(new HttpServerCodec());
         p.addLast(new HttpObjectAggregator(65536));
         // 第二个参数是握手路径；支持子协议与最大帧长等配置
         p.addLast(new WebSocketServerProtocolHandler("/websocket", null, true, 65536));
         p.addLast(new WebSocketFrameAggregator(1024 * 1024));
         p.addLast(new TextWebSocketFrameHandler());
     }
 });
```

`WebSocketServerProtocolHandler` 的构造参数在 4.1.x 中常见形式为 `(String websocketPath, String subprotocols, boolean allowExtensions, int maxFramePayloadLength, boolean allowMaskMismatch)`，不同版本的重载略有差异，**以具体版本为准**。它做三件事：

1. 收到 `FullHttpRequest` 时完成握手，握手成功后**自动把 pipeline 中的 HTTP 编解码器替换为 WebSocket 帧编解码器**（这是握手机制的核心）；
2. 对 `PingWebSocketFrame` 自动回复 `PongWebSocketFrame`；
3. 对 `CloseWebSocketFrame` 完成关闭握手并关闭连接。

同时它会触发**用户事件**（`userEventTriggered`），典型事件是 `WebSocketServerProtocolHandler.ServerHandshakeStateEvent`（枚举值包括 `HANDSHAKE_COMPLETE`、`HANDSHAKE_TIMEOUT`、`HANDSHAKE_ERROR`），用来让业务感知“握手完成/失败”，在需要记录连接建立或做鉴权后处理时非常有用。

```java
@Override
public void userEventTriggered(ChannelHandlerContext ctx, Object evt) {
    if (evt instanceof WebSocketServerProtocolHandler.ServerHandshakeStateEvent) {
        WebSocketServerProtocolHandler.ServerHandshakeStateEvent e =
                (WebSocketServerProtocolHandler.ServerHandshakeStateEvent) evt;
        if (e == WebSocketServerProtocolHandler.ServerHandshakeStateEvent.HANDSHAKE_COMPLETE) {
            System.out.println("握手完成：" + ctx.channel().remoteAddress());
        }
    }
}
```

### 手写握手（了解原理）

在 `WebSocketServerProtocolHandler` 出现之前（也常用于理解原理），握手是手写的：

```java
public class WebSocketServerHandler extends SimpleChannelInboundHandler<FullHttpRequest> {
    private static final String WEBSOCKET_PATH = "/websocket";
    private WebSocketServerHandshaker handshaker;

    @Override
    protected void channelRead0(ChannelHandlerContext ctx, FullHttpRequest req) {
        // 1. 握手请求：路径匹配 + Upgrade 头正确 + GET 方法
        if (!req.decoderResult().isSuccess()) {
            sendHttpResponse(ctx, req, new DefaultFullHttpResponse(
                    HttpVersion.HTTP_1_1, HttpResponseStatus.BAD_REQUEST));
            return;
        }
        if (!"websocket".equals(req.headers().get(HttpHeaderNames.UPGRADE))) {
            // 非 WebSocket 请求：可以返回普通 HTTP 页面
            sendHttpResponse(ctx, req, new DefaultFullHttpResponse(
                    HttpVersion.HTTP_1_1, HttpResponseStatus.BAD_REQUEST));
            return;
        }

        // 2. 创建并执行握手
        WebSocketServerHandshakerFactory wsFactory = new WebSocketServerHandshakerFactory(
                getWebSocketLocation(req), null, false, 65536);
        handshaker = wsFactory.newHandshaker(req);
        if (handshaker == null) {
            // 客户端版本不支持
            WebSocketServerHandshakerFactory.sendUnsupportedVersionResponse(ctx);
        } else {
            handshaker.handshake(ctx.channel(), req);
        }
    }
    // ...
}
```

握手成功后，后续收到的消息就是 `WebSocketFrame`，`WebSocketServerHandshaker` 负责把帧反向编码回字节。

### 客户端握手

客户端需要显式发起握手：

```java
URI webSocketURL = new URI("ws://localhost:8080/websocket");
WebSocketClientHandshakerFactory wsFactory = new WebSocketClientHandshakerFactory(
        webSocketURL, WebSocketVersion.V13, null, false, new DefaultHttpHeaders());
WebSocketClientHandshaker handshaker = wsFactory.newHandshaker();
Bootstrap b = new Bootstrap();
b.group(group).channel(NioSocketChannel.class)
 .handler(new ChannelInitializer<SocketChannel>() {
     @Override protected void initChannel(SocketChannel ch) {
         ch.pipeline().addLast(
             new HttpClientCodec(),
             new HttpObjectAggregator(8192),
             new WebSocketClientHandler(handshaker));
     }
 });
Channel channel = b.connect(webSocketURL.getHost(), webSocketURL.getPort()).sync().channel();
// 握手是异步的，在 handler 里调用 handshaker.handshake(channel) 并注册监听器
handshaker.handshake(channel).sync();
```

客户端 Handler 中判断 `handshaker.isHandshakeComplete()`，握手完成后才允许发送帧。**注意：客户端发送的帧必须按协议要求掩码（mask），`WebSocketFrame` 的编码器会自动处理。**

### 心跳与保活

WebSocket 协议内置 ping/pong：服务端可定期发送 `PingWebSocketFrame`，客户端（浏览器）会自动回 Pong；反之浏览器也可能在空闲时发 ping，服务端需要响应 pong（`WebSocketServerProtocolHandler` 已内置该行为）。

如果中间有 Nginx 等反向代理，务必放行 `Upgrade` 与 `Connection` 头，并调大 `proxy_read_timeout`，否则长连接会在空闲时被代理层断开：

```nginx
location /websocket {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}
```

## 典型示例：完整的 WebSocket 聊天/回声服务端

下面给出一个可以直接运行的骨架：浏览器访问 `/` 返回一个测试页面，`/websocket` 提供 WebSocket 服务，收到文本帧后原样回送（并追加时间戳）。

```java
public class WebSocketServer {
    public static void main(String[] args) throws InterruptedException {
        EventLoopGroup bossGroup = new NioEventLoopGroup(1);
        EventLoopGroup workerGroup = new NioEventLoopGroup();
        try {
            ServerBootstrap b = new ServerBootstrap();
            b.group(bossGroup, workerGroup)
             .channel(NioServerSocketChannel.class)
             .option(ChannelOption.SO_BACKLOG, 128)
             .childOption(ChannelOption.SO_KEEPALIVE, true)
             .childHandler(new ChannelInitializer<SocketChannel>() {
                 @Override
                 protected void initChannel(SocketChannel ch) {
                     ChannelPipeline p = ch.pipeline();
                     p.addLast(new HttpServerCodec());
                     p.addLast(new HttpObjectAggregator(65536));
                     p.addLast(new WebSocketServerProtocolHandler("/websocket"));
                     p.addLast(new TextWebSocketFrameHandler());
                 }
             });

            Channel ch = b.bind(8080).sync().channel();
            System.out.println("WebSocket server started on http://localhost:8080/");
            ch.closeFuture().sync();
        } finally {
            bossGroup.shutdownGracefully();
            workerGroup.shutdownGracefully();
        }
    }
}

// 业务 Handler：处理文本帧
class TextWebSocketFrameHandler extends SimpleChannelInboundHandler<TextWebSocketFrame> {

    // 保存所有活跃连接，用于广播
    private static final ChannelGroup channels =
            new DefaultChannelGroup(GlobalEventExecutor.INSTANCE);

    @Override
    public void channelActive(ChannelHandlerContext ctx) {
        channels.add(ctx.channel());          // 新连接加入组
        System.out.println("上线：" + ctx.channel().remoteAddress()
                + "，当前在线 " + channels.size());
    }

    @Override
    public void channelInactive(ChannelHandlerContext ctx) {
        System.out.println("下线：" + ctx.channel().remoteAddress()
                + "，当前在线 " + channels.size());
    }

    @Override
    protected void channelRead0(ChannelHandlerContext ctx, TextWebSocketFrame msg) {
        String text = msg.text();             // 取出文本内容（UTF-8）
        System.out.println("收到：" + text);
        // 广播给所有连接；写回用 TextWebSocketFrame
        for (Channel ch : channels) {
            ch.writeAndFlush(new TextWebSocketFrame(text));
        }
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        cause.printStackTrace();
        ctx.close();
    }
}
```

**运行与验证**：

```bash
# 启动服务端
mvn -q compile exec:java -Dexec.mainClass=WebSocketServer
```

浏览器打开 `http://localhost:8080/`，在控制台执行：

```javascript
// 浏览器端测试代码
const ws = new WebSocket("ws://localhost:8080/websocket");
ws.onopen    = () => { console.log("connected"); ws.send("Netty rocks!"); };
ws.onmessage = (e) => console.log("received:", e.data);
ws.onclose   = () => console.log("closed");
```

预期输出：

- 浏览器控制台依次打印 `connected` 与 `received: Netty rocks!`；
- 服务端控制台打印 `上线：/127.0.0.1:xxxxx，当前在线 1` 与 `收到：Netty rocks!`；
- 打开多个浏览器标签页，可看到广播效果，服务端在线数随之变化。

**说明**：`ChannelGroup`（`DefaultChannelGroup` + `GlobalEventExecutor.INSTANCE`）是 Netty 提供的“线程安全的 Channel 集合”，`writeAndFlush` 会自动遍历组内所有 Channel，常用于广播/群聊场景；连接关闭时它会自动把 Channel 移除。

## 常见问题与注意事项

1. **握手失败返回 400/404。** 常见原因：pipeline 里缺少 `HttpObjectAggregator`（拿不到 `FullHttpRequest`）、握手路径与客户端 URL 不一致、反向代理没有转发 `Upgrade`/`Connection` 头、客户端用 `wss://` 而服务端未配 TLS。
2. **必须先有 HTTP 编解码器。** 握手是 HTTP 请求；握手完成后 `WebSocketServerProtocolHandler` 会自动把 HTTP 编解码器替换为 WebSocket 编解码器，业务代码不要再自己处理 `FullHttpRequest`（除非你要提供普通 HTTP 页面）。
3. **消息类型别搞混。** 收到的是 `TextWebSocketFrame` 还是 `BinaryWebSocketFrame`，handler 的泛型必须匹配，否则消息会一路传到 pipeline 尾部被丢弃并打印告警。
4. **分片帧需要聚合。** 一条逻辑消息可能被拆成多个帧（含 `ContinuationWebSocketFrame`），需要 `WebSocketFrameAggregator` 才能拿到完整消息。
5. **最大帧长度要设置。** 默认值可能小于你的业务包大小，超过后连接会被关闭。`WebSocketServerProtocolHandler` 的 `maxFramePayloadLength` 与 `WebSocketFrameAggregator` 的 `maxContentLength` 要按业务设定，**具体默认值以具体版本为准**。
6. **不要在 EventLoop 线程里做阻塞操作。** `channelRead0` 运行在 I/O 线程上，耗时操作会拖慢该线程上所有连接。
7. **手动释放 ByteBuf。** 如果继承 `SimpleChannelInboundHandler`，框架会在方法返回后自动释放；如果你自己把 frame 的 `content()` 取出来存起来或异步处理，必须 `retain()`。
8. **优雅关闭。** 服务端主动关闭时应先发 `CloseWebSocketFrame`，等待对端响应后再关闭 Channel；直接 `ctx.close()` 会让浏览器端看到异常断开（状态码 1006）。
9. **心跳策略。** 依赖代理/负载均衡时，空闲超时是常见的掉线原因。建议服务端定时发 Ping，或在应用层定义自己的心跳消息（JSON `{"type":"ping"}`）。
10. **跨域与鉴权。** 浏览器 WebSocket 握手不会自动带上自定义 Header（无法像 XHR 那样加 `Authorization`），常见做法是把 token 放在 URL 查询参数里，或在握手事件（`HANDSHAKE_COMPLETE`）里做校验；注意 URL 中的 token 会进入访问日志。
11. **版本差异。** WebSocket 相关的类、构造参数、`ServerHandshakeStateEvent` 的枚举值在不同 Netty 版本间有差异，**以具体版本为准**，升级时请核对。

## 小结

- WebSocket 通过一次 HTTP 握手把连接升级为**全双工长连接**，解决了 HTTP 请求-响应模型下服务端主动推送困难的问题。
- Netty 的 WebSocket 支持位于 `io.netty.handler.codec.http.websocketx` 包，核心是 **HTTP 编解码器 + `HttpObjectAggregator` + `WebSocketServerProtocolHandler`** 这套 pipeline。
- 握手成功后 HTTP 编解码器会被自动替换为 WebSocket 帧编解码器，业务 Handler 只需处理 `TextWebSocketFrame` / `BinaryWebSocketFrame` 等帧类型。
- 生产落地要点：**握手路径与代理配置正确、帧长度上限按业务设置、做好心跳保活、避免在 I/O 线程阻塞、注意 ByteBuf 的释放**。
- 广播/群聊可用 `ChannelGroup`；握手完成/失败可通过 `userEventTriggered` 监听 `ServerHandshakeStateEvent`。

## 相关笔记

- [netty-bytebuf](netty-bytebuf.md)
- [netty-介绍](netty-%E4%BB%8B%E7%BB%8D.md)
- [netty-传输](netty-%E4%BC%A0%E8%BE%93.md)
- [netty-异步和事件驱动](netty-%E5%BC%82%E6%AD%A5%E5%92%8C%E4%BA%8B%E4%BB%B6%E9%A9%B1%E5%8A%A8.md)
- [netty-第一款 netty 应用程序](netty-%E7%AC%AC%E4%B8%80%E6%AC%BE%20netty%20%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F.md)
