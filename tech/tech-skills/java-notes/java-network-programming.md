---
title: Java<网络编程>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<网络编程>

> **一句话**：`java.net` 提供 TCP/UDP 两套通信原语，BIO/NIO/AIO 则是「谁来等 IO 完成」的四种组合；无论用哪种，消息边界、超时、资源释放、字符编码、并发上限这五件事都必须自己兜住。

## 一、背景与基本概念

**网络编程是指编写运行在多个设备（计算机）的程序，这些设备都通过网络连接起来。**

`java.net` 包中 J2SE 的 API 包含有类和接口，它们提供了低层的通信细节。你可以直接使用这些类和接口，来专注于解决问题，而不用关注通信细节。

`java.net` 包中提供了两种常见的网络协议的支持：

- **TCP**：TCP 是传输控制协议的缩写，它保障了两个应用程序之间的可靠通信。通常用于互联网协议，被称 TCP/IP。
- **UDP**：UDP 是用户数据报协议的缩写，一个无连接的协议。提供了应用程序之间要发送的数据的数据包。

两者对比：

| 特性 | TCP | UDP |
| --- | --- | --- |
| 连接 | 面向连接（三次握手） | 无连接 |
| 可靠性 | 保证按序到达、丢包重传 | 不保证到达、不保证顺序 |
| 数据边界 | 字节流，无消息边界 | 数据报，保留消息边界 |
| 开销 | 较大（连接状态、确认机制） | 小，无状态 |
| 典型场景 | HTTP、数据库连接、文件传输 | DNS、实时音视频、游戏状态同步 |

### IP 地址与端口

- **IP 地址**定位网络中的一台主机（`InetAddress` 表示）；
- **端口号**（0~65535）定位主机上的一个进程，其中 0~1023 为知名端口（80 HTTP、443 HTTPS、22 SSH、3306 MySQL 等）；
- `Socket` = IP + 端口，是操作系统分配给进程的一个通信端点。

### 同步与异步、阻塞与非阻塞

**同步和异步是针对应用程序和内核的交互而言**，同步指的是用户进程触发 IO 操作并等待或者轮询的去查看 IO 操作是否就绪，而异步是指用户进程触发 IO 操作以后便开始做自己的事情，而当 IO 操作已经完成的时候会得到 IO 完成的通知。

以银行取款为例：

- **同步**：自己亲自出马持卡去银行取钱（使用同步 IO 时，Java 自己处理 IO 读写）；
- **异步**：委托一小弟拿银行卡到银行取钱，然后给你（使用异步 IO 时，Java 将 IO 读写委托给 OS 处理，需要将数据缓冲区地址和大小传给 OS（银行卡和密码），OS 需要支持异步 IO 操作 API）；

**阻塞和非阻塞是针对进程在访问数据的时候，根据 IO 操作的就绪状态来采取的不同方式**，说白了是一种读取或者写入操作的方式的实现方式，阻塞方式下读取或者写入函数一直等待，而非阻塞方式下，读取或者写入方法会立即返回一个状态值。

以银行取款为例：

- **阻塞**：ATM 排队取款，你只能等待（使用阻塞 IO 时，Java 调用会一直阻塞到读写完成才返回）。
- **非阻塞**：柜台取款，取个号，然后坐再椅子上做其他事，等号广播会通知你办理，没到号你就不能去，你可以不断问大堂经理到了没有，大堂经理如果说还没到你就不能去（使用非阻塞 IO 时，如果不能读写 Java 调用会马上返回，当 IO 时间分发器通知可读写时再继续进行读写，不断循环直到读写完成）。

这两组概念**互相独立**，组合起来就是四种 IO 模型：

| | 阻塞 | 非阻塞 |
| --- | --- | --- |
| 同步 | BIO（Java 传统 Socket） | NIO（Selector 多路复用） |
| 异步 | — | AIO（AsynchronousChannel） |

两组概念组合成四种模型，其中「同步 + 阻塞」「同步 + 非阻塞」「异步」三条线是 Java 里真实存在的：

```mermaid
flowchart LR
    subgraph S["同步（应用自己等 IO 就绪）"]
        direction TB
        S1["阻塞 BIO<br/>read 一直不返回<br/>线程被挂起"]
        S2["非阻塞 NIO<br/>read 立即返回 0<br/>Selector 轮询就绪事件"]
    end
    subgraph A["异步（内核做完再通知应用）"]
        A1["AIO<br/>read 立即返回<br/>完成后回调 CompletionHandler"]
    end
    S1 --> R1["线程数 ≈ 连接数<br/>并发上限低"]
    S2 --> R2["一个线程管上千连接<br/>编程复杂"]
    A1 --> R3["线程数与连接数解耦<br/>Linux 上仍由 epoll 模拟"]
```

图解说明：

- 判断一个模型看两个问题：**数据没就绪时调用返不返回**（阻塞 / 非阻塞），**IO 完成由谁来确认**（同步 / 异步）。
- 「异步 + 阻塞」在 Java 网络编程里没有对应实现（异步必然非阻塞），所以表格里那一格是空的。
- BIO 的成本是「线程数随连接数线性增长」，NIO 的成本是「要自己写状态机与粘包处理」，AIO 的成本是「平台实现不成熟」。

---

## 二、Socket 编程

### 2.1 TCP 连接建立的过程

套接字使用 TCP 提供了两台计算机之间的通信机制。客户端程序创建一个套接字，并尝试连接服务器的套接字。

当连接建立时，服务器会创建一个 Socket 对象。客户端和服务器现在可以通过对 Socket 对象的写入和读取来进行通信。

`java.net.Socket` 类代表一个套接字，并且 `java.net.ServerSocket` 类为服务器程序提供了一种来监听客户端，并与他们建立连接的机制。

以下步骤在两台计算机之间使用套接字建立 TCP 连接时会出现：

1. 服务器实例化一个 `ServerSocket` 对象，表示通过服务器上的端口通信。
2. 服务器调用 `ServerSocket` 类的 `accept()` 方法，该方法将一直等待，直到客户端连接到服务器上给定的端口。
3. 服务器正在等待时，一个客户端实例化一个 `Socket` 对象，指定服务器名称和端口号来请求连接。
4. `Socket` 类的构造函数试图将客户端连接到指定的服务器和端口号。如果通信被建立，则在客户端创建一个 `Socket` 对象能够与服务器进行通信。
5. 在服务器端，`accept()` 方法返回服务器上一个新的 socket 引用，该 socket 连接到客户端的 socket。

连接建立后，通过使用 I/O 流在进行通信，每一个 socket 都有一个输出流和一个输入流，客户端的输出流连接到服务器端的输入流，而客户端的输入流连接到服务器端的输出流。

TCP 是一个全双向的通信协议，因此数据可以通过两个数据流在同一时间发送。以下是一些类提供的一套完整的有用的方法来实现 socket。

整个过程用时序图表示：

```mermaid
sequenceDiagram
    participant C as 客户端 GreetingClient
    participant K as 内核（协议栈）
    participant S as 服务端 GreetingServer
    Note over S: new ServerSocket(6066)<br/>绑定端口 + listen
    S->>S: accept() 阻塞等待
    C->>K: new Socket(host, 6066)<br/>发起 connect
    K->>S: 三次握手完成，放入已完成连接队列
    S->>S: accept() 返回<br/>得到对端 Socket
    Note over C,S: 连接建立，双工通道打开
    C->>S: out.writeUTF("Hello from ...")<br/>客户端输出流 → 服务端输入流
    S->>S: in.readUTF() 读到请求
    S->>C: out.writeUTF("谢谢连接我 ...")<br/>服务端输出流 → 客户端输入流
    C->>C: in.readUTF() 读到响应
    C->>C: close()
    C->>S: FIN（四次挥手）
    S->>S: read 返回 -1 / null，break 退出循环
```

图解说明：

- 服务端的 `accept()` 与客户端的 `new Socket(...)` 是同一件事的两端：握手由内核完成，`accept()` 只是从**已完成连接队列**里取一个出来。
- 客户端构造 `Socket` 的那一刻就已经在建连了，所以它必须放在 `try` 里并捕获 `IOException`（连不上直接抛）。
- 顺序上「先写后读」是对称的：一方写出的字节进入另一方的输入流，谁先 `read` 谁先阻塞。

两条流的方向关系（最容易搞反的地方）：

```text
        客户端进程                          服务端进程
  +--------------------+              +--------------------+
  | Socket client      |              | Socket server      |
  |                    |              | (accept() 的返回值) |
  |  getOutputStream() |=============>| getInputStream()   |
  |   写：out.write    |  字节流 →    |   读：in.read      |
  |                    |              |                    |
  |  getInputStream()  |<=============| getOutputStream()  |
  |   读：in.read      |  ← 字节流    |   写：out.write    |
  +--------------------+              +--------------------+

  记忆：输出流对输出流不相干，只有「我的输出流 ↔ 你的输入流」这一种配对。
  两条通道彼此独立，可以同时收发（全双工），互不影响。
```

图解说明：

- 图里两条横线是**两条独立的通道**，不是一条来回的线；TCP 的全双工指的就是这个。
- 常见错误是「服务端拿自己的输入流去 write」——输入流只有 `read`，要写必须拿 `getOutputStream()`。
- 因为是全双工，读写可以放在两个线程里同时进行；但同一个流被两个线程同时写会破坏数据，必须自己加锁或用队列。

### 2.2 ServerSocket 类的方法

服务器应用程序通过使用 `java.net.ServerSocket` 类以获取一个端口，并且侦听客户端请求。

ServerSocket 类有四个构造方法：

| 序号 | 方法描述 |
| --- | --- |
| 1 | `public ServerSocket(int port) throws IOException` 创建绑定到特定端口的服务器套接字 |
| 2 | `public ServerSocket(int port, int backlog) throws IOException` 利用指定的 backlog 创建服务器套接字并将其绑定到指定的本地端口号 |
| 3 | `public ServerSocket(int port, int backlog, InetAddress address) throws IOException` 使用指定的端口、侦听 backlog 和要绑定到的本地 IP 地址创建服务器 |
| 4 | `public ServerSocket() throws IOException` 创建非绑定服务器套接字 |

创建非绑定服务器套接字。如果 `ServerSocket` 构造方法没有抛出异常，就意味着你的应用程序已经成功绑定到指定的端口，并且侦听客户端请求。

> `backlog` 是内核为该端口维护的**已完成连接队列**的长度上限。队列满了之后新连接会被拒绝（客户端收到 `Connection refused`）或超时。取值过大可能被系统上限截断，具体上限与操作系统有关。

一些 ServerSocket 类的常用方法：

| 序号 | 方法描述 |
| --- | --- |
| 1 | `public int getLocalPort()` 返回此套接字在其上侦听的端口 |
| 2 | `public Socket accept() throws IOException` 侦听并接受到此套接字的连接 |
| 3 | `public void setSoTimeout(int timeout)` 通过指定超时值启用/禁用 SO_TIMEOUT，以毫秒为单位 |
| 4 | `public void bind(SocketAddress host, int backlog)` 将 ServerSocket 绑定到特定地址（IP 地址和端口号） |

> `setSoTimeout` 的语义要特别注意：它作用于 `accept()`。设为 0 表示永不超时；设为正数后，`accept()` 在超时时间内没有连接到来就抛 `SocketTimeoutException`。它**不影响**已建立连接上的读写。

### 2.3 Socket 类的方法

`java.net.Socket` 类代表客户端和服务器都用来互相沟通的套接字。客户端要获取一个 Socket 对象通过实例化，而服务器获得一个 Socket 对象则通过 `accept()` 方法的返回值。

Socket 类有五个构造方法：

| 序号 | 方法描述 |
| --- | --- |
| 1 | `public Socket(String host, int port) throws UnknownHostException, IOException` 创建一个流套接字并将其连接到指定主机上的指定端口号 |
| 2 | `public Socket(InetAddress host, int port) throws IOException` 创建一个流套接字并将其连接到指定 IP 地址的指定端口号 |
| 3 | `public Socket(String host, int port, InetAddress localAddress, int localPort) throws IOException` 创建一个套接字并将其连接到指定远程主机上的指定远程端口 |
| 4 | `public Socket(InetAddress host, int port, InetAddress localAddress, int localPort) throws IOException` 创建一个套接字并将其连接到指定远程低地址上的指定远程端口 |
| 5 | `public Socket()` 通过系统默认类型的 SocketImpl 创建未连接套接字 |

当 Socket 构造方法返回，并没有简单的实例化了一个 Socket 对象，它实际上会尝试连接到指定的服务器和端口。

下面列出了一些感兴趣的方法，注意客户端和服务器端都有一个 Socket 对象，所以无论客户端还是服务端都能够调用这些方法。

| 序号 | 方法描述 |
| --- | --- |
| 1 | `public void connect(SocketAddress host, int timeout) throws IOException` 将此套接字连接到服务器，并指定一个超时值 |
| 2 | `public InetAddress getInetAddress()` 返回套接字连接的地址 |
| 3 | `public int getPort()` 返回此套接字连接到的远程端口 |
| 4 | `public int getLocalPort()` 返回此套接字绑定到的本地端口 |
| 5 | `public SocketAddress getRemoteSocketAddress()` 返回此套接字连接的端点的地址、如果未连接则返回 null |
| 6 | `public InputStream getInputStream() throws IOException` 返回此套接字的输入流 |
| 7 | `public OutputStream getOutputStream() throws IOException` 返回此套接字的输出流 |
| 8 | `public void close() throws IOException` 关闭此套接字 |

> 补充几个工程上非常重要的方法：
>
> - `setSoTimeout(int)`：设置**读超时**，单位毫秒。0 表示无限等待。读不到数据超过该时间会抛 `SocketTimeoutException`。
> - `setTcpNoDelay(boolean)`：关闭 Nagle 算法，小包立即发送，对 RPC、游戏等低延迟场景很关键。
> - `setKeepAlive(boolean)`：启用 TCP 保活探测，用于发现对端异常下线。
> - `setReuseAddress(boolean)`：允许端口复用，用于服务快速重启时避免 `Address already in use`。
> - `shutdownInput()` / `shutdownOutput()`：半关闭，只关闭一个方向。

### 2.4 InetAddress 类的方法

这个类表示互联网协议（IP）地址，下面列出了 Socket 编程时比较有用的方法：

| 序号 | 方法描述 |
| --- | --- |
| 1 | `static InetAddress getByAddress(byte[] addr)` 在给定原始 IP 地址的情况下，返回 InetAddress 对象 |
| 2 | `static InetAddress getByAddress(String host, byte[] addr)` 根据提供的主机名和 IP 地址创建 InetAddress |
| 3 | `static InetAddress getByName(String host)` 在给定主机名的情况下确定主机的 IP 地址 |
| 4 | `String getHostAddress()` 返回 IP 地址的主机名（实际返回的是点分十进制形式的 IP 字符串） |
| 5 | `String getHostName()` 获取此 IP 地址的主机名 |
| 6 | `static InetAddress getLocalHost()` 返回本地主机 |
| 7 | `String toString()` 将此 IP 地址转换为 String |

> 精确的方法名是 `getByName`（注意大写 N，原始笔记中写作 `getByname`）。

> `getByName` 会触发 DNS 解析，可能阻塞较久，且解析结果通常被缓存。生产环境如果每次请求都做主机名解析，会成为性能瓶颈，建议在客户端配置里写死 IP 列表（配合 DNS 轮询或注册中心刷新）。

### 2.5 Socket 客户端实例

如下的 GreetingClient 是一个客户端程序，该程序通过 socket 连接到服务器并发送一个请求，然后等待一个相应。

GreetingClient.java 文件代码：

```java
// 文件名 GreetingClient.java
import java.net.*;
import java.io.*;

public class GreetingClient {
    public static void main(String[] args) {
        String serverName = args[0];
        int port = Integer.parseInt(args[1]);
        try {
            System.out.println("连接到主机：" + serverName + "，端口号：" + port);
            Socket client = new Socket(serverName, port);
            System.out.println("远程主机地址：" + client.getRemoteSocketAddress());

            // 写出：客户端输出流 → 服务器端输入流
            OutputStream outToServer = client.getOutputStream();
            DataOutputStream out = new DataOutputStream(outToServer);
            out.writeUTF("Hello from " + client.getLocalSocketAddress());

            // 读入：服务器端输出流 → 客户端输入流
            InputStream inFromServer = client.getInputStream();
            DataInputStream in = new DataInputStream(inFromServer);
            System.out.println("服务器响应：" + in.readUTF());

            client.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### 2.6 Socket 服务器实例

如下的 GreetingServer 程序是一个服务器端应用程序，使用 Socket 来监听一个指定的端口：

GreetingServer.java 文件代码：

```java
// 文件名 GreetingServer.java
import java.net.*;
import java.io.*;

public class GreetingServer extends Thread {
    private ServerSocket serverSocket;

    public GreetingServer(int port) throws IOException {
        serverSocket = new ServerSocket(port);
        serverSocket.setSoTimeout(10000);   // accept() 10 秒无连接则超时
    }

    public void run() {
        while (true) {
            try {
                System.out.println("等待远程连接，端口号为：" + serverSocket.getLocalPort() + "…");
                Socket server = serverSocket.accept();
                System.out.println("远程主机地址：" + server.getRemoteSocketAddress());

                DataInputStream in = new DataInputStream(server.getInputStream());
                System.out.println(in.readUTF());

                DataOutputStream out = new DataOutputStream(server.getOutputStream());
                out.writeUTF("谢谢连接我：" + server.getLocalSocketAddress() + "\nGoodbye!");

                server.close();
            } catch (SocketTimeoutException e) {
                System.out.println("Socket timed out!");
                break;
            } catch (IOException e) {
                e.printStackTrace();
                break;
            }
        }
    }

    public static void main(String[] args) {
        int port = Integer.parseInt(args[0]);
        try {
            Thread t = new GreetingServer(port);
            t.start();   // 注意：应调用 start() 而非 run()
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

编译以上两个 java 文件代码，并执行以下命令来启动服务，使用端口号为 6066：

```bash
$ javac GreetingServer.java
$ java GreetingServer 6066
等待远程连接，端口号为：6066…
```

新开一个命令窗口，执行以上命令开启客户端：

```bash
$ javac GreetingClient.java
$ java GreetingClient localhost 6066
```

客户端输出：

```text
连接到主机：localhost，端口号：6066
远程主机地址：localhost/127.0.0.1:6066
服务器响应：谢谢连接我：/127.0.0.1:6066

Goodbye!
```

服务器端输出：

```text
等待远程连接，端口号为：6066…
远程主机地址：/127.0.0.1:54567
Hello from /127.0.0.1:54567
```

要点说明：

- `DataOutputStream.writeUTF` / `DataInputStream.readUTF` 是**带长度前缀**的字符串协议，跨语言不通用（用的是 Java 特有的 modified UTF-8 编码），仅适用于 Java 对 Java 的场景；跨语言建议用 JSON、Protobuf 或纯文本行协议；
- 示例里 `run()` 中超时一次就 `break` 退出，属于演示写法；实际服务端应持续循环并为每个连接分配线程或交给线程池；
- 示例用 `extends Thread` 只是为了演示，**更推荐用 `Runnable` + 线程池**，避免每次都新建线程；
- `writeUTF` 之后如果马上 `close()`，可能丢失缓冲数据（`DataOutputStream` 会立即 flush 到 socket，但要注意 flush 时机）。

---

## 三、BIO / NIO / AIO 三种 IO 模型

三种模型的本质差别在于「线程与连接怎么配对」：

```mermaid
flowchart TD
    subgraph BIO["BIO：一连接一线程"]
        direction LR
        B0["accept()"] --> B1["线程 1 ← 连接 1"]
        B0 --> B2["线程 2 ← 连接 2"]
        B0 --> B3["线程 N ← 连接 N"]
        B1 -.读阻塞.-> B4["线程被挂起<br/>无数据时也占着"]
    end
    subgraph NIO["NIO：一个线程管所有连接"]
        direction LR
        N0["accept()"] --> N1["Selector<br/>注册所有 Channel"]
        N1 --> N2["select() 阻塞<br/>有事件才返回"]
        N2 --> N3["只对就绪的连接<br/>开线程处理"]
    end
    subgraph AIO["AIO：回调驱动"]
        direction LR
        A0["read(buf, handler)"] --> A1["立即返回<br/>线程去做别的事"]
        A1 --> A2["OS 完成后<br/>回调 completed()"]
    end
```

图解说明：

- BIO 的代价藏在「无数据时线程也占着」这一格：连接数一多，线程栈内存与上下文切换成本同步爆炸。
- NIO 的关键动作是 `select()`——线程平时阻塞在「有没有事件」上，而不是阻塞在「这条连接有没有数据」上。
- AIO 把「谁去等」这件事交给内核，但 Linux 上仍是 epoll + 线程池模拟，所以生产环境几乎没有性能优势。

### 3.1 BIO 编程

**Blocking IO：同步阻塞的编程方式**

BIO 编程方式通常是在 JDK1.4 版本之前常用的编程方式。编程实现过程为：首先在服务端启动一个 ServerSocket 来监听网络请求，客户端启动 Socket 发起网络请求，默认情况下 ServerSocket 会建立一个线程来处理此请求，如果服务端没有线程可用，客户端则会阻塞等待或遭到拒绝。

且建立好的连接，在通讯过程中，是同步的。在并发处理效率上比较低。同步并阻塞，服务器实现模式为**一个连接一个线程**，即客户端有连接请求时服务器就需要启动一个线程进行处理，如果这个连接不做任何事情会造成不必要的线程开销，当然可以通过线程池机制改善。

BIO 方式适用于连接数目比较小且固定的架构，这种方式对服务器资源要求比较高，并发局限于应用中，JDK1.4 以前的唯一选择，但程序直观简单易理解。

### 3.2 NIO 编程：Unblocking IO（New IO）同步非阻塞的编程方式

NIO 本身是基于事件驱动思想来完成的，其主要想解决的是 BIO 的大并发问题，NIO 基于 Reactor，当 socket 有流可读或可写入 socket 时，操作系统会相应的通知应用程序进行处理，应用程序再将流读取到缓冲区或写入操作系统。也就是说，这个时候，已经不是一个连接就要对应一个处理线程了，而是**有效的请求，对应一个线程**，当连接没有数据时，是没有工作线程来处理的。

NIO 的最重要的地方是当一个连接创建后，不需要对应一个线程，这个连接会被注册到多路复用器上面，所以所有的连接只需要一个线程就可以搞定，当这个线程中的多路复用器进行轮询的时候，发现连接上有请求的话，才开启一个线程进行处理，也就是**一个请求一个线程模式**。

在 NIO 的处理方式中，当一个请求来的话，开启线程进行处理，可能会等待后端应用的资源（JDBC 连接等），其实这个线程就被阻塞了，当并发上来的话，还是会有 BIO 一样的问题。

NIO 的核心组件（`java.nio` 包）：

- **Channel（通道）**：双向的读写通道，如 `SocketChannel`、`ServerSocketChannel`、`FileChannel`，对应 BIO 的流；
- **Buffer（缓冲区）**：数据必须先读进 Buffer 再处理。核心是 `ByteBuffer` 的三个指针：`position`（当前位置）、`limit`（可读/写边界）、`capacity`（容量），配合 `flip()`（写转读）、`clear()`（重置）使用；
- **Selector（选择器 / 多路复用器）**：把多个 Channel 注册进来，用 `select()` 阻塞等待「至少有一个 Channel 就绪」，把「一个连接一个线程」变成「一个线程管所有连接」。

Buffer 的三个指针是 NIO 最容易搞错的地方（以 `ByteBuffer.allocate(10)` 为例）：

```text
【刚 allocate 完：写模式】
 0    1    2    3    4    5    6    7    8    9
 +----+----+----+----+----+----+----+----+----+----+
 |    |    |    |    |    |    |    |    |    |    |
 +----+----+----+----+----+----+----+----+----+----+
  ^                         ^                      ^
 position=0              limit=10              capacity=10
 可写区域 = [position, limit)

【put 了 4 个字节后：仍是写模式】
 +----+----+----+----+----+----+----+----+----+----+
 | A  | B  | C  | D  |    |    |    |    |    |    |
 +----+----+----+----+----+----+----+----+----+----+
                       ^                      ^
                   position=4              limit=10
   remaining() = limit - position = 6   ← 还能再写 6 字节

【flip() 之后：切到读模式】
 +----+----+----+----+----+----+----+----+----+----+
 | A  | B  | C  | D  |    |    |    |    |    |    |
 +----+----+----+----+----+----+----+----+----+----+
  ^                   ^
 position=0        limit=4                    capacity=10
   remaining() = 4  ← 只能读到刚写入的那 4 字节，不会读到后面的垃圾

【clear() 之后：回到写模式（数据不清空，只是指针复位）】
 +----+----+----+----+----+----+----+----+----+----+
 | A  | B  | C  | D  |    |    |    |    |    |    |   ← 旧数据仍在，只是被「遗忘」
 +----+----+----+----+----+----+----+----+----+----+
  ^                                        ^
 position=0                            limit=10 = capacity
   再次 put 会直接覆盖旧数据
```

图解说明：

- `flip()` 只做一件事：`limit = position; position = 0`，把「写了多少」变成「能读多少」，它不移动任何数据。
- 忘记 `flip()` 是 NIO 新手最高频的 bug：读的时候从 `position=4` 往后读，读到的是上一轮残留的垃圾数据。
- `clear()` **不会清零缓冲区**，只是复位指针；真要擦除数据得用 `put((byte)0)` 或 `Arrays.fill`，敏感数据（密钥、口令）尤其要注意。
- 配套还有 `compact()`（把没读完的挪到头部再转写模式）与 `rewind()`（只把 `position` 归零，用于重读）。

Selector 的事件循环时序：

```mermaid
sequenceDiagram
    participant T as 事件循环线程
    participant S as Selector
    participant C1 as Channel A（空闲）
    participant C2 as Channel B（有数据）
    Note over T: 所有 Channel 都是非阻塞模式
    T->>S: register(ch, OP_READ / OP_ACCEPT)
    T->>S: select() 阻塞
    C1-->>S: 无事件
    C2->>S: 数据到达 → OP_READ 就绪
    S-->>T: 返回就绪 key 集合
    T->>C2: ch.read(buf)
    T->>T: buf.flip() → 处理业务
    Note over T: 必须 it.remove()<br/>否则同一 key 下次又被处理
    T->>S: 再次 select()
```

图解说明：

- `select()` 阻塞的是「有没有任何连接就绪」，而不是「某一条连接有没有数据」——这是 NIO 省线程的全部秘密。
- 事件循环里**必须调用 `it.remove()`**，因为 `selectedKeys()` 返回的是累积集合，不移除会重复处理同一个 key。
- Channel 必须先 `configureBlocking(false)`，否则 register 会抛 `IllegalBlockingModeException`。

```java
// NIO 服务端骨架（演示用，实际工程建议用 Netty）
ServerSocketChannel ssc = ServerSocketChannel.open();
ssc.configureBlocking(false);                 // 必须设为非阻塞
ssc.bind(new InetSocketAddress(6066));

Selector selector = Selector.open();
ssc.register(selector, SelectionKey.OP_ACCEPT);

while (true) {
    selector.select();                       // 阻塞直到有事件就绪
    Iterator<SelectionKey> it = selector.selectedKeys().iterator();
    while (it.hasNext()) {
        SelectionKey key = it.next();
        if (key.isAcceptable()) {
            SocketChannel ch = ssc.accept();
            ch.configureBlocking(false);
            ch.register(selector, SelectionKey.OP_READ);
        } else if (key.isReadable()) {
            ByteBuffer buf = ByteBuffer.allocate(1024);
            int n = ch.read(buf);
            if (n > 0) {
                buf.flip();                  // 切换为读模式
                byte[] data = new byte[buf.remaining()];
                buf.get(data);
                System.out.println(new String(data, StandardCharsets.UTF_8));
            }
        }
        it.remove();                         // 必须移除，否则下次重复处理
    }
}
```

### 3.3 AIO 编程：Asynchronous IO 异步非阻塞的编程方式

与 NIO 不同，当进行读写操作时，只须直接调用 API 的 read 或 write 方法即可。这两种方法均为异步的，对于读操作而言，当有流可读取时，操作系统会将可读的流传入 read 方法的缓冲区，并通知应用程序；对于写操作而言，当操作系统将 write 方法传递的流写入完毕时，操作系统主动通知应用程序。即可以理解为，read/write 方法都是异步的，完成后会主动调用回调函数。在 JDK1.7 中，这部分内容被称作 NIO.2，主要在 `java.nio.channels` 包下增加了下面四个异步通道：

- `AsynchronousSocketChannel`
- `AsynchronousServerSocketChannel`
- `AsynchronousFileChannel`
- `AsynchronousDatagramChannel`

```java
// AIO 读示例：传入 CompletionHandler，回调式完成
AsynchronousFileChannel channel = AsynchronousFileChannel.open(
        Paths.get("data.txt"), StandardOpenOption.READ);
ByteBuffer buf = ByteBuffer.allocate(1024);
channel.read(buf, 0, null, new CompletionHandler<Integer, Object>() {
    @Override
    public void completed(Integer result, Object attachment) {
        buf.flip();
        System.out.println("读到 " + result + " 字节");
    }
    @Override
    public void failed(Throwable exc, Object attachment) {
        exc.printStackTrace();
    }
});
```

> 实践中的重要补充：Linux 上的 AIO 实现长期不够成熟，NIO.2 的异步通道在 Linux 上实际仍由 `epoll` + 线程池模拟，并不比 NIO 快。因此**工业界主流的高性能网络框架（Netty、Mina）全部基于 NIO/Selector**，AIO 用得很少。理解三者的模型差异比「用哪个」更重要。

### 3.4 三者对比与选型

| | BIO | NIO | AIO |
| --- | --- | --- | --- |
| 模型 | 同步阻塞 | 同步非阻塞（多路复用） | 异步非阻塞 |
| 线程与连接 | 一个连接一个线程 | 一个线程管多个连接 | 回调驱动 |
| 适用场景 | 连接数少且固定 | 连接数多、每个连接数据量小 | 理论上连接数多且读写大 |
| 编程复杂度 | 低 | 高（需自行处理粘包、状态机） | 中 |
| 代表框架 | 原生 Socket + 线程池 | Netty、Mina | — |

同一次「读 100 字节」在三种模型下的调用形态：

```text
BIO（同步阻塞）
  线程:  read() ──────────── 一直不返回 ────────────► 拿到 100 字节
         [线程被挂起，CPU 让给别人，但线程本身还占着栈内存]

NIO（同步非阻塞）
  线程:  read() → 返回 0（没数据）
         select() 阻塞等待事件 …… 某个连接就绪
         read() → 返回 100
         [线程平时只挂在 select() 上，一个线程能看管上千条连接]

AIO（异步非阻塞）
  线程:  read(buf, 0, null, handler) → 立即返回，线程继续干别的
         ……
         OS 读完后回调 handler.completed(100, null)
         [线程从头到尾没有为这次 IO 等待过]
```

图解说明：

- 三段代码的差别只在「**谁在等**」：BIO 的业务线程等，NIO 的事件线程等（等的是「就绪」而非「完成」），AIO 干脆不等。
- NIO 的 `read()` 返回 0 是**正常现象**而不是错误，表示当前没有数据；因此每次读都要能处理「读到一部分」的情况。
- 判定 `read()` 返回值是所有网络代码的基本功：`-1` 表示对端关闭（EOF），`0` 表示暂时没数据（NIO），`>0` 才是真正读到字节。

选型决策：

```mermaid
flowchart TD
    A[要写网络服务] --> B{连接数规模?}
    B -->|几十个以内<br/>内部工具 / 教学| C[BIO + 有界线程池<br/>代码最直观]
    B -->|成百上千<br/>长连接 / 网关| D[NIO<br/>建议直接用 Netty]
    B -->|单机内部通信<br/>可接受 HTTP| E[用现成 RPC 框架<br/>不必自己写 Socket]
    C --> F["注意: 有界队列 + 拒绝策略<br/>设 SO_TIMEOUT"]
    D --> G["注意: 粘包拆包 / 心跳 / 背压<br/>这些 Netty 已处理好"]
    E --> H["注意: 连接池与超时配置"]
```

图解说明：

- 现实里「自己从零写 Socket」的场景极少，绝大多数情况是「选一个成熟框架并配好超时与池大小」。
- BIO 并不可耻：连接数确定且很小时，它反而最不容易出并发 bug。
- 真正决定稳定性的是**超时、队列上限、拒绝策略**这三个参数，而不是 BIO 还是 NIO。

---

## 四、完整示例：BIO 服务端与客户端

### 4.1 BIO 示例（server）

```java
import java.io.*;
import java.net.*;
import java.util.concurrent.*;

public class Server {
    public static void main(String[] args) {
        int port = genPort(args);

        ServerSocket server = null;
        ExecutorService service = Executors.newFixedThreadPool(50);

        try {
            server = new ServerSocket(port);
            System.out.println("server started!");
            while (true) {
                Socket socket = server.accept();
                // 每个连接交给线程池处理，避免「一连接一线程」耗尽资源
                service.execute(new Handler(socket));
            }
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            if (server != null) {
                try {
                    server.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
            server = null;
        }
    }

    static class Handler implements Runnable {
        Socket socket = null;

        public Handler(Socket socket) {
            this.socket = socket;
        }

        @Override
        public void run() {
            BufferedReader reader = null;
            PrintWriter writer = null;
            try {
                // 显式指定 UTF-8，避免平台默认编码导致乱码
                reader = new BufferedReader(
                        new InputStreamReader(socket.getInputStream(), "UTF-8"));
                writer = new PrintWriter(
                        new OutputStreamWriter(socket.getOutputStream(), "UTF-8"));
                String readMessage = null;
                while (true) {
                    System.out.println("server reading ");
                    if ((readMessage = reader.readLine()) == null) {
                        break;   // 对端关闭连接
                    }
                    System.out.println(readMessage);
                    writer.println("server recive : " + readMessage);
                    writer.flush();   // 必须 flush，否则数据留在缓冲区
                }
            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                if (socket != null) {
                    try {
                        socket.close();
                    } catch (IOException e) {
                        e.printStackTrace();
                    }
                }
                socket = null;
                if (reader != null) {
                    try {
                        reader.close();
                    } catch (IOException e) {
                        e.printStackTrace();
                    }
                }
                reader = null;
                if (writer != null) {
                    writer.close();
                }
                writer = null;
            }
        }
    }

    private static int genPort(String[] args) {
        if (args.length > 0) {
            try {
                return Integer.parseInt(args[0]);
            } catch (NumberFormatException e) {
                return 9999;
            }
        } else {
            return 9999;
        }
    }
}
```

关键点说明：

- **`Executors.newFixedThreadPool(50)`** 限制了并发处理上限，但它的任务队列是无界的（`LinkedBlockingQueue`），任务无限堆积会 OOM。按开发规范应改用 `ThreadPoolExecutor` 显式指定有界队列与拒绝策略；
- **`readLine()` 返回 null** 表示对端关闭了输出流（`shutdownOutput` 或 `close`），循环据此退出；
- **`writer.flush()`** 是必须的，`PrintWriter` 默认带缓冲，不 flush 客户端会一直等；
- `finally` 中按「socket → reader → writer」顺序关闭。关闭 socket 会同时关闭其上的流，重复 close 是幂等的，但显式关闭流更清晰；
- **`genPort`** 对命令行参数做了容错：参数非法时退回默认端口 9999；
- 这个服务端只能处理**一行一条**的文本协议，`readLine` 依赖 `\n` 分隔，因此客户端必须用 `println` 发送。

### 4.2 BIO 示例（client）

```java
import java.io.*;
import java.net.*;
import java.util.*;

public class Client {
    public static void main(String[] args) {
        String host = null;
        int port = 0;
        if (args.length > 2) {
            host = args[0];
            port = Integer.parseInt(args[1]);
        } else {
            host = "127.0.0.1";
            port = 9999;
        }

        Socket socket = null;
        BufferedReader reader = null;
        PrintWriter writer = null;
        Scanner s = new Scanner(System.in);
        try {
            socket = new Socket(host, port);
            String message = null;

            reader = new BufferedReader(
                    new InputStreamReader(socket.getInputStream(), "UTF-8"));
            writer = new PrintWriter(socket.getOutputStream(), true);  // autoFlush=true
            while (true) {
                message = s.nextLine();
                if (message.equals("exit")) {
                    break;
                }
                writer.println(message);
                writer.flush();
                System.out.println(reader.readLine());
            }
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            if (socket != null) {
                try {
                    socket.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
            socket = null;
            if (reader != null) {
                try {
                    reader.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
            reader = null;
            if (writer != null) {
                writer.close();
            }
            writer = null;
        }
    }
}
```

### 4.3 运行与预期输出

```bash
# 终端 1：启动服务端
$ javac Server.java Client.java
$ java Server 9999
server started!
server reading
```

```bash
# 终端 2：启动客户端并输入
$ java Client 127.0.0.1 9999
hello
server recive : hello
world
server recive : world
exit
```

输出说明：

- 服务端打印 `server reading` 表示该连接的线程阻塞在 `readLine()` 上等待数据；
- 客户端输入一行后立即收到回显 `server recive : xxx`，因为服务端在读到一行后立刻 `println` + `flush` 写回；
- 输入 `exit` 后客户端跳出循环，`finally` 关闭连接；服务端 `readLine()` 返回 `null`，线程正常结束。

---

## 五、常见问题与注意事项

1. **TCP 是字节流，没有消息边界。** 发送方 `write` 三次，对端可能一次 `read` 全部读到，也可能读两次。这就引出**粘包与拆包**问题。解决方案有三种：
   - **定长消息**：每条消息固定长度，简单但浪费空间；
   - **分隔符**：用 `\n`、`\r\n` 等结尾，配合 `readLine`（上面的 BIO 示例就是这种）；
   - **长度前缀**：先写 4 字节长度再写内容，接收方先读长度再读够字节（工业界最常用，Netty 提供 `LengthFieldBasedFrameDecoder`）。

   粘包与拆包到底长什么样，以及三种方案怎么切：

   ```text
   发送方连续 write 三次：  [msg1][msg2][msg3]

   【粘包】接收方一次 read 拿到多帧
     read() ──► [msg1][msg2][msg3]        一帧都不完整？其实是三帧粘一起

   【拆包】接收方一次 read 只拿到半帧
     read() ──► [msg1][ms      ]          半帧
     read() ──► [g2][msg3     ]          另一半 + 下一帧

   根本原因：TCP 只保证「字节按序到达」，不保证「write 与 read 一一对应」。

   ─────────────── 三种定界方案 ───────────────

   ① 定长消息（每帧固定 N 字节）
      | AAAAAAAA | BBBBBBBB | CCCCCCCC |
      接收方：满 N 字节就切一刀。
      优点：实现最简单   缺点：短消息浪费空间，长消息塞不下

   ② 分隔符（\n / \r\n / 自定义）
      | hello\n | world\n | exit\n |
      接收方：读到 \n 才算一帧（BufferedReader.readLine 就是干这个）。
      优点：可读性好，文本协议友好   缺点：正文里出现分隔符必须转义

   ③ 长度前缀（工业界主流）
      | len=5 | hello | len=5 | world |
      接收方：先读 4 字节拿长度 L，再阻塞读满 L 字节才算一帧。
      优点：正文可含任意字节、无浪费   缺点：要处理「长度字段本身被拆开」的极端情况
      Netty 对应：LengthFieldBasedFrameDecoder
   ```

   图解说明：

   - 「粘包」和「拆包」是同一个问题的两面：**没有消息边界**，所以接收方只能自己定义边界。
   - 无论哪种方案，接收方都必须能处理「一次 `read` 拿到半帧」——所以缓冲区里要保留**未消费完的残留数据**，这是最容易漏写的一步。
   - UDP 不存在这个问题（数据报天然有边界），但代价是丢包与分片。

2. **一定要设置超时。** 不设 `SO_TIMEOUT` 时 `read()` 永久阻塞，一个恶意或异常的对端就能占住线程不放（慢速攻击）。连接超时用 `socket.connect(addr, timeout)`，读超时用 `setSoTimeout`。

3. **资源必须关闭。** Socket 不关闭会导致文件描述符泄漏，最终报 `Too many open files`。JDK 7+ 推荐 `try-with-resources`：

   ```java
   try (Socket socket = new Socket("127.0.0.1", 6066);
        DataInputStream in = new DataInputStream(socket.getInputStream());
        DataOutputStream out = new DataOutputStream(socket.getOutputStream())) {
       out.writeUTF("hi");
       System.out.println(in.readUTF());
   } catch (IOException e) {
       e.printStackTrace();
   }
   ```

4. **显式指定字符集。** `new InputStreamReader(in)` 不带编码参数时使用平台默认编码，Windows 与 Linux 结果不同，跨环境必出乱码。统一用 `StandardCharsets.UTF_8`。

5. **端口占用。** 服务启动报 `java.net.BindException: Address already in use` 时，先用 `netstat -ano | findstr 6066`（Windows）或 `ss -ltnp | grep 6066`（Linux）找到占用进程；重启服务前设置 `setReuseAddress(true)` 可避免 TIME_WAIT 导致的绑定失败。

6. **注意 `localhost` 与 `0.0.0.0` 的区别。** 服务端绑 `localhost` 时外部机器无法连接；绑 `0.0.0.0` 才监听所有网卡。生产环境要注意暴露面，必要时配合防火墙。

7. **不要在服务端为每个连接新建线程。** 线程创建开销大、上下文切换成本高。至少用线程池，连接数大时改用 NIO / Netty。

8. **`close()` 与 `shutdownOutput()` 的区别。** `close()` 同时关闭读写两个方向并释放资源；`shutdownOutput()` 只是告诉对端「我发完了」，仍可继续读对端数据（半关闭），是优雅关闭协议的正确方式。

9. **UDP 用 `DatagramSocket` + `DatagramPacket`。** 无连接、不保证可靠，发送前要自行处理分片与重传；单包大小受 MTU 限制（一般建议不超过 1472 字节），大消息必须自行分片。

10. **不要自己从零写网络框架。** 生产环境的网络代码应基于 Netty 等成熟框架，它已经处理好了粘包拆包、心跳、连接池、内存池、背压等问题。

## 六、小结

Java 网络编程的知识结构可以分成三层：

- **基础层**：`java.net` 包提供 `ServerSocket`（服务端监听）、`Socket`（双向通信端点）、`InetAddress`（IP 地址抽象）以及基于流的读写；TCP 连接建立是「服务端 `accept()` 阻塞等待 → 客户端 `new Socket(host, port)` 发起连接 → 服务端 `accept()` 返回对端 Socket」的过程，之后双方各自通过输入流/输出流全双工通信。
- **模型层**：同步/异步描述「谁来等 IO 完成」，阻塞/非阻塞描述「数据没就绪时调用是否返回」。BIO 是同步阻塞、一个连接一个线程；NIO 是同步非阻塞、基于 Selector 多路复用，一个线程管成百上千连接；AIO 是异步非阻塞、由操作系统回调通知，但在 Linux 上实现不成熟，实际应用远少于 NIO。
- **工程层**：无论用哪种模型，都必须处理**消息边界（粘包拆包）、超时、资源释放、字符编码、并发上限**这五件事。示例中的 BIO 服务端已经用线程池替代了「一连接一线程」，但任务队列无界、缺少超时与优雅关闭，仍然只是教学级代码；真实系统请用 Netty，或至少使用有界线程池 + 明确的应用层协议。

最后记住一条判断准则：**连接数少、逻辑简单用 BIO；连接数多、每个连接流量小用 NIO（或 Netty）；AIO 了解原理即可。**

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
