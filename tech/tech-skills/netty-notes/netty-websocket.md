---
title: Netty<Websocket>
notebook: 专业技能
section: Netty
source: OneNote 本地全文索引导出
---

# Netty<Websocket>

> **一句话**：WebSocket 用一次 HTTP 握手把连接升级为全双工长连接；在 Netty 里这件事只需要「HTTP 编解码器 + HttpObjectAggregator + WebSocketServerProtocolHandler」三件套，握手成功后 HTTP 编解码器会被自动换成帧编解码器。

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

三种「让服务端主动推数据」方案的对比：

```mermaid
flowchart LR
    subgraph P1["短轮询"]
        A1["客户端: 有新消息吗?"] --> A2["服务端: 没有"]
        A2 --> A3["等 1~5 秒再来"]
        A3 --> A1
    end
    subgraph P2["长轮询"]
        B1["客户端: 有新消息吗?"] --> B2["服务端: 挂住请求"]
        B2 --> B3["有数据或超时才返回"]
        B3 --> B1
    end
    subgraph P3["WebSocket"]
        C1["一次 HTTP 握手<br/>101 Switching Protocols"] --> C2["全双工长连接"]
        C2 --> C3["服务端随时 push 帧"]
        C2 --> C4["客户端随时 send 帧"]
        C3 --> C2
        C4 --> C2
    end
```

图解说明：

- 短轮询的问题是**实时性与开销成反比**：间隔短则请求风暴，间隔长则延迟高。
- 长轮询把「空转的请求」压到最少，但每次推送后仍要重新发起一次 HTTP 请求，头部开销与建连成本逃不掉。
- WebSocket 只在握手时付一次 HTTP 的代价，之后双方都可以随时发帧，没有请求-响应的轮次概念。
- 代价是连接长期驻留，必须自己处理心跳、代理超时、连接数上限与优雅关闭。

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

```mermaid
sequenceDiagram
    participant B as 浏览器 / 客户端
    participant S as Netty 服务端
    Note over B,S: 阶段一：HTTP 握手（走普通 HTTP pipeline）
    B->>S: GET /websocket HTTP/1.1<br/>Upgrade: websocket<br/>Connection: Upgrade<br/>Sec-WebSocket-Key: <随机 base64><br/>Sec-WebSocket-Version: 13
    S->>S: HttpServerCodec 解码 → HttpObjectAggregator 聚合<br/>→ WebSocketServerProtocolHandler 校验路径/版本/Key
    S->>S: Accept = Base64(SHA1(Key + GUID))
    S-->>B: HTTP/1.1 101 Switching Protocols<br/>Upgrade: websocket<br/>Connection: Upgrade<br/>Sec-WebSocket-Accept: <计算结果>
    B->>B: 校验 Accept 值，一致则握手成功
    Note over S: 触发 userEventTriggered(HANDSHAKE_COMPLETE)<br/>pipeline 中 HTTP 编解码器被替换为 WebSocket 帧编解码器
    Note over B,S: 阶段二：帧协议（全双工，随时互发）
    B->>S: TextWebSocketFrame("hello")
    S-->>B: TextWebSocketFrame("hello")
    S->>B: PingWebSocketFrame
    B-->>S: PongWebSocketFrame
    B->>S: CloseWebSocketFrame(1000)
    S-->>B: CloseWebSocketFrame(1000)
    Note over B,S: 连接关闭
```

图解说明：

- 阶段一完全是一次普通 HTTP 请求，所以 WebSocket 可以与普通 HTTP 服务共用同一个端口。
- `Sec-WebSocket-Accept` 是「客户端 Key + 固定 GUID → SHA-1 → Base64」的结果，作用是确认对端确实理解 WebSocket 协议，而不是随便一个 HTTP 服务器误应答。
- 握手完成的瞬间，服务端 pipeline 的编解码器被**原地替换**：此后 `FullHttpRequest` 不再出现，取而代之的是各种 `WebSocketFrame`。
- 阶段二的帧没有请求-响应关系，服务端可以在任何时刻 push 数据帧，也可以主动发 Ping 做保活。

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

WebSocket 帧的二进制布局（RFC 6455 的基本结构）：

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |                               |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
|     Extended payload length continued, if payload len == 127  |
+ - - - - - - - - - - - - - - - +-------------------------------+
|                               | Masking-key, if MASK set (4B) |
+-------------------------------+-------------------------------+
| Masking-key (continued)       |          Payload Data         |
+-------------------------------- - - - - - - - - - - - - - - - +
:                     Payload Data continued ...                :
+---------------------------------------------------------------+

opcode 常见取值：
  0x0  延续帧（Continuation）   0x1  文本帧（Text，UTF-8）
  0x2  二进制帧（Binary）        0x8  关闭帧（Close）
  0x9  Ping                      0xA  Pong
```

图解说明：

- 头部最小只有 2 字节：1 字节标志位（FIN + RSV + opcode）+ 1 字节（MASK 位 + 7 位长度）。
- 长度字段是**变长**的：小于 126 用 7 位直接表示，126 表示后跟 16 位长度，127 表示后跟 64 位长度。
- **客户端发往服务端的帧必须带掩码（MASK=1，多 4 字节 masking-key）**，服务端发往客户端的不带；Netty 的编码器会自动处理。
- 一条逻辑消息可以拆成多帧：首帧 opcode 为 1 或 2 且 FIN=0，后续帧 opcode=0，直到 FIN=1 结束——这正是需要 `WebSocketFrameAggregator` 的原因。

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

一条文本帧在 Netty 处理链上的完整旅程：

```mermaid
sequenceDiagram
    participant S as Socket
    participant C as HttpServerCodec / 帧编解码器
    participant A as HttpObjectAggregator / WebSocketFrameAggregator
    participant P as WebSocketServerProtocolHandler
    participant B as 业务 Handler
    S->>C: 原始字节
    C->>A: 解码后的对象（HTTP 消息或帧）
    A->>P: 聚合后的完整消息
    alt 握手阶段
        P->>P: 完成握手，替换编解码器
        P-->>B: userEventTriggered(HANDSHAKE_COMPLETE)
    else 帧阶段 - 文本/二进制帧
        P->>B: channelRead0(TextWebSocketFrame)
        B->>B: 业务逻辑（广播 / 回声 / 落库）
        B->>P: ctx.writeAndFlush(new TextWebSocketFrame(...))
        P->>C: 出站
        C->>S: 编码后的帧字节
    else 帧阶段 - Ping 帧
        P->>P: 自动回 PongWebSocketFrame
    else 帧阶段 - Close 帧
        P->>P: 完成关闭握手
        P->>S: 关闭 Channel
    end
```

图解说明：

- 分片帧在 `WebSocketFrameAggregator` 那一层被合并，业务 Handler 才能拿到一条完整消息。
- `WebSocketServerProtocolHandler` 是一个「分流器」：握手请求、Ping、Close 由它自己吞掉，只有业务帧才交给下游。
- 业务 Handler 用 `SimpleChannelInboundHandler<TextWebSocketFrame>` 时，方法返回后框架会自动释放该帧的 `ByteBuf`。
- 若业务要把帧内容存起来或交给异步线程处理，必须先 `retain()`，否则返回后引用计数已归零。

同时它会触发**用户事件**（`userEventTriggered`），典型事件是 `WebSocketServerProtocolHandler.ServerHandshakeStateEvent`（枚举值包括 `HANDSHAKE_COMPLETE`、`HANDSHAKE_TIMEOUT`、`HANDSHAKE_ERROR`），用来让业务感知“握手完成/失败”，在需要记录连接建立或做鉴权后处理时非常有用。

握手前后的 pipeline 变形过程：

```mermaid
stateDiagram-v2
    [*] --> 已连接: TCP 连接建立，pipeline 装配完成
    已连接 --> HTTP阶段: HttpServerCodec + HttpObjectAggregator 生效
    HTTP阶段 --> 握手成功: 收到 FullHttpRequest<br/>路径/版本/Key 校验通过<br/>回写 101
    HTTP阶段 --> 握手失败: 路径不匹配 / 版本不支持 / 解析错误<br/>回写 400 或 404
    握手成功 --> 帧阶段: 替换 HTTP 编解码器为 WebSocket 帧编解码器<br/>触发 HANDSHAKE_COMPLETE 事件
    握手失败 --> [*]: 关闭连接
    帧阶段 --> 帧阶段: TextWebSocketFrame / BinaryWebSocketFrame<br/>Ping → 自动回 Pong
    帧阶段 --> 关闭中: 收到或发出 CloseWebSocketFrame
    关闭中 --> [*]: 关闭握手完成，Channel 关闭
    note right of 握手成功
        业务 Handler 从这一刻起
        只会收到 WebSocketFrame 子类，
        不再出现 FullHttpRequest
    end note
```

图解说明：

- 同一个 `Channel` 的 pipeline 在生命周期内会**发生一次结构性变化**：HTTP 编解码器被移除，换成 WebSocket 帧编解码器。
- 变化点就在握手成功的瞬间，所以业务 Handler 里不该再出现处理 `FullHttpRequest` 的代码（除非你还要提供普通 HTTP 页面）。
- `HANDSHAKE_COMPLETE` 事件是记录连接、统计在线数、做鉴权后处理的最佳时机。
- 帧阶段里 Ping/Pong 与 Close 帧由 `WebSocketServerProtocolHandler` 自动处理，业务 Handler 只需要关心 Text / Binary 帧。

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
- [netty-介绍](netty-introduction.md)
- [netty-传输](netty-transport.md)
- [netty-异步和事件驱动](netty-async-event-driven.md)
- [netty-第一款 netty 应用程序](netty-first-application.md)
