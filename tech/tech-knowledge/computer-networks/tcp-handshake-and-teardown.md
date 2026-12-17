---
title: TCP握手/分手
notebook: 专业知识
section: 计算机网络
source: OneNote 本地全文索引导出
---

# TCP握手/分手

> **一句话**：三次握手是为了让双方都确认「我能发、我能收、你知道我能发、你知道我能收」，四次挥手是因为关闭是单向的、两个方向要各自关闭一次，而主动关闭方要付出 TIME_WAIT 的代价。

## 为什么要三次而不是两次

三次握手的本质是**两次序号同步 + 一次确认**。每个方向都要一个初始序号（ISN），而且对方必须确认它。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    Note over C,S: 握手 1 个 RTT
    C->>S: SYN, seq=x, (MSS, WS, SACK_PERM, TSopt)
    Note over S: 进入 SYN_RCVD<br/>占用半连接队列
    S->>C: SYN+ACK, seq=y, ack=x+1
    Note over C: 进入 ESTABLISHED
    C->>S: ACK, seq=x+1, ack=y+1
    Note over S: 进入 ESTABLISHED<br/>移到全连接队列等 accept()
```

图解说明：

- SYN 和 FIN 都**占用一个序号**，所以 SYN 的 ACK 是 `x+1` 而不是 `x`；纯 ACK 不占序号。
- 客户端第三个 ACK 之后就可以立刻发数据（可携带数据），这就是握手只需 1 个 RTT 的原因。
- 服务端收到 ACK 才知道「我的 SYN 被收到了」，如果只有两次，服务端无从确认客户端的接收能力，也无法处理旧的重复 SYN。

### 如果是两次握手会怎样

```text
场景：历史连接中滞留了一个旧的 SYN（网络延迟/重传）

两次握手版本：
  C ─── 旧 SYN (seq=x) ──────────────► S
  S ◄── SYN+ACK, seq=y, ack=x+1 ─────  S 认为连接已建立！
  S 开始为这个「连接」分配资源、等待数据
  C 收到 SYN+ACK 但早已不认这个 seq → 忽略
  → 服务端长时间挂着一条死连接，资源被白白占用

三次握手版本：
  同样的旧 SYN 到达服务端
  S 回 SYN+ACK
  C 发现 ack=x+1 对不上当前连接 → 回 RST
  S 收到 RST，立刻释放半连接
  → 旧连接被干净地终止
```

图解说明：

- 三次握手给了客户端一个「否决」机会：第三次可以发 RST 明确拒绝不认识的连接。
- 这也是 RST 存在的意义之一——**拒绝/中止**一个不存在的连接，而不是假装建立。
- 客户端第三步发 RST 时需要注意：RST 的 seq 必须落在对方窗口内，否则会被当作无效报文丢掉。

### 序号是怎么选的

```text
初始序号 ISN 不是从 0 开始的

  ISN = f(本机时钟, 连接四元组)  ← 概念示意，实际由内核随机化

  目的：
  1. 防止旧连接的延迟报文被新连接误收（PAWS/时间戳进一步加固）
  2. 防止攻击者预测序号伪造数据注入连接
  3. 避免不同连接之间的序号空间互相污染

  约束：
  - 每次新连接 ISN 必须与上一次不同（即使同一四元组）
  - 序号回绕周期在高速网络下可能很短，需要 PAWS 保护
```

图解说明：

- ISN 递增或随机，各家内核实现不同，但都要求「同一四元组的先后连接序号不回退」。
- ISN 是**字节序号**的起点，之后每发一个字节序号加 1，和报文数量无关。
- 序号空间是 2^32，约 4GB；在 10Gbps 链路上十几秒就能回绕一次，所以必须有 PAWS 机制（见「tcp报文时间戳」笔记）。

## 连接状态机

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: 服务端 listen()
    CLOSED --> SYN_SENT: 客户端 connect()
    LISTEN --> SYN_RCVD: 收到 SYN 回 SYN+ACK
    SYN_SENT --> ESTABLISHED: 收到 SYN+ACK 回 ACK
    SYN_RCVD --> ESTABLISHED: 收到 ACK
    SYN_SENT --> SYN_RCVD: 同时打开（收到 SYN）
    ESTABLISHED --> FIN_WAIT_1: close() 发 FIN
    ESTABLISHED --> CLOSE_WAIT: 收到 FIN 回 ACK
    FIN_WAIT_1 --> FIN_WAIT_2: 收到 ACK
    FIN_WAIT_1 --> CLOSING: 收到 FIN（同时关闭）
    FIN_WAIT_1 --> TIME_WAIT: 收到 FIN+ACK
    FIN_WAIT_2 --> TIME_WAIT: 收到 FIN 回 ACK
    CLOSING --> TIME_WAIT: 收到 ACK
    CLOSE_WAIT --> LAST_ACK: close() 发 FIN
    LAST_ACK --> CLOSED: 收到 ACK
    TIME_WAIT --> CLOSED: 等待 2MSL
    SYN_SENT --> CLOSED: 超时或收到 RST
    SYN_RCVD --> CLOSED: 收到 RST
    ESTABLISHED --> CLOSED: 收到 RST
```

图解说明：

- 主动关闭方走 `FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT`，被动关闭方走 `CLOSE_WAIT → LAST_ACK → CLOSED`。
- **`CLOSE_WAIT` 堆积是最常见的线上故障信号**：说明应用收到了 FIN 却迟迟没调 `close()`，通常是代码里漏了关闭或被长任务阻塞。
- **同时关闭**（双方同时 close）会进入 `CLOSING` 状态，最后也是主动发 FIN 的那一方进 TIME_WAIT。

## 四次挥手：为什么比握手多一次

TCP 是**全双工**的，关闭要按方向分别进行。收到对方的 FIN 只表示「对方不再发数据了」，我方还可以继续发，所以 ACK 和 FIN 通常不能合并成一次。

```mermaid
sequenceDiagram
    participant C as 主动关闭方
    participant S as 被动关闭方
    Note over C: close()
    C->>S: FIN, seq=u
    Note over C: FIN_WAIT_1
    S->>C: ACK, ack=u+1
    Note over C: FIN_WAIT_2
    Note over S: CLOSE_WAIT<br/>可能还有数据要发
    S->>C: DATA（半关闭期间仍可传输）
    S->>C: FIN, seq=v
    Note over S: LAST_ACK
    C->>S: ACK, ack=v+1
    Note over C: TIME_WAIT 等待 2MSL
    Note over S: CLOSED
    Note over C: 2MSL 后 CLOSED
```

图解说明：

- 中间那段是**半关闭（half-close）**状态：一方已经不发数据，但另一方还能发，`shutdown(SHUT_WR)` 就是专门用它的。
- 如果被动关闭方没有待发数据，Linux 等实现会把 ACK 和 FIN **合并成一个报文**，看起来就像三次挥手。
- FIN 同样占一个序号，所以对 FIN 的 ACK 是 `u+1`。

## TIME_WAIT：为什么等 2MSL

```text
MSL = Maximum Segment Lifetime，报文在网络中的最大存活时间

TIME_WAIT = 2 × MSL 的两个理由：

  1. 保证最后的 ACK 能重传
     ┌──────────┐                    ┌──────────┐
     │ 主动关闭方 │─── ACK（可能丢）───►│ 被动关闭方 │
     └──────────┘                    └──────────┘
     被动关闭方没收到 ACK → 重发 FIN
     主动关闭方必须在 TIME_WAIT 内还留着这条连接的记录，
     才能识别这个 FIN 并重发 ACK。
     如果已经 CLOSED，重发的 FIN 会得到 RST，
     被动关闭方会收到一个「连接不存在」的错误。

  2. 让旧连接的滞留报文全部消亡
     TIME_WAIT 期间，四元组被占用，新连接不能用同一四元组，
     所以上一个连接在网络里残留的报文不会串进新连接。
     2MSL = MSL（报文从主动方到被动方）+ MSL（重传的 ACK 再回来）
     恰好覆盖一个来回。
```

图解说明：

- 2MSL 的时长取决于实现：常见实现里 MSL 取 30 秒左右，于是 TIME_WAIT 约 60 秒；也有实现按 RFC 早期建议取更长。**不要背具体数字，以自己环境的内核配置为准。**
- TIME_WAIT 由**主动关闭方**承担，谁先 `close()` 谁付这个代价，所以高并发短连接服务容易堆出大量 TIME_WAIT。
- TIME_WAIT 占用的是「四元组」而不是端口本身，所以不用太担心端口耗尽——真正容易耗尽的是**主动发起方**的临时端口（`ip_local_port_range`）。

### 应对 TIME_WAIT 过多的手段

| 手段 | 做法 | 风险/注意 |
|---|---|---|
| 长连接 | 用连接池，减少建连/断连次数 | 最推荐，治本 |
| SO_REUSEADDR | 允许绑定处于 TIME_WAIT 的本地端口 | 常用，服务端重启时必须 |
| SO_REUSEPORT | 多进程监听同一端口，内核做负载均衡 | 需应用配合 |
| `tcp_tw_reuse` | 允许复用 TIME_WAIT 连接发起新连接 | 依赖时间戳，安全 |
| 调小 MSL | 缩短 TIME_WAIT | 违背协议假设，慎用 |

图解说明：

- `SO_REUSEADDR` 和 `SO_REUSEPORT` 是**两回事**：前者解决「重启时端口被 TIME_WAIT 占用」，后者解决「多进程共享监听端口」。
- 老参数 `tcp_tw_recycle` 因为和 NAT 环境下的时间戳冲突，已在较新内核中被移除，不要再依赖它。
- 正确姿势永远是先问「为什么断开这么频繁」，而不是先调内核参数。

## 异常情况：RST、同时打开、半开连接

```mermaid
flowchart TD
    A[收到一个报文] --> B{匹配到已建立连接?}
    B -->|是| C[正常处理]
    B -->|否| D{有监听端口?}
    D -->|有| E[回 RST 拒绝<br/>例如访问未监听的端口]
    D -->|无| F[回 RST 或静默丢弃]
    C --> G{序号/窗口是否合法?}
    G -->|不合法| H[回 ACK 让对方重发<br/>不回 RST]
    G -->|合法| I[推进状态]
    C --> J{对端崩溃?}
    J -->|是| K[半开连接<br/>我方以为还连着]
    K --> L[靠 keep-alive 探测发现]
```

图解说明：

- **RST** 出现在三种典型场景：访问没有监听的端口、连接被应用强制中止（`SO_LINGER=0` + close）、序号对不上。
- **半开连接（half-open）**：一方崩溃没发 FIN，另一方以为连接还在，会一直等——这正是 TCP keep-alive 要解决的问题。
- 对不合法序号，标准做法是**回一个 ACK**（带当前期望序号），而不是 RST；这样能让对端重新同步，而不是把连接直接打断。

### 三次握手的队列

```text
服务端有两级队列：

  SYN 到达
     │
     ▼
  ┌─────────────────────────┐
  │  半连接队列 (SYN Queue)   │  存放 SYN_RCVD 状态的连接
  │  收到 ACK 后移出         │  容量由 backlog 与 tcp_max_syn_backlog 决定
  └─────────────────────────┘
     │ 收到第三次 ACK
     ▼
  ┌─────────────────────────┐
  │  全连接队列 (Accept Queue)│  存放 ESTABLISHED 的连接
  │  等应用 accept() 取出    │  容量 = min(backlog, somaxconn)
  └─────────────────────────┘
     │ accept()
     ▼
  应用的 fd

  溢出后果：
  - 半连接队列满：启用 syncookies（默认），否则丢弃 SYN
  - 全连接队列满：丢弃客户端的 ACK，客户端会重发
    → 表现为「连接时好时坏、偶发超时」
```

图解说明：

- 「全连接队列满」的表现很隐蔽：客户端三次握手成功，但 `accept()` 迟迟拿不到连接，服务端表现为处理延迟。
- 排查用 `ss -lnt`，看 `Send-Q` 列——对监听 socket 来说，`Send-Q` 就是全连接队列当前长度，`Recv-Q` 是队列容量。
- 队列太小（backlog 设得很低）会让突发流量下大量连接被丢，高并发服务要记得把 `net.core.somaxconn` 和应用层 backlog 一起调大。

### 常见误区

- **「四次挥手一定是四次」**：不一定，ACK 与 FIN 可以合并，Linux 在无待发数据时就会这么做。
- **「TIME_WAIT 是 bug」**：不是，是协议必需的设计；代价是资源，收益是可靠和干净。
- **「CLOSE_WAIT 是网络问题」**：不是，一定是本机应用没有及时 `close()`。
- **「connect() 返回就代表服务端应用收到了」**：不是，只代表握手完成（进了全连接队列），应用 `accept()` 之后才算真正对接。

## 相关笔记

- [exec 建立连接](exec-establish-connection.md)
- [tcp - udp](tcp-vs-udp.md)
- [tcp keep-alive](tcp-keep-alive.md)
- [tcp rtt 往返时延](tcp-rtt.md)
- [tcpdump -i any host 180.101.46.14](tcpdump-capture-host.md)
- [TCP流量控制](tcp-flow-control.md)
- [TOF(TCP fast open)](tcp-fast-open.md)
- [tcp报文时间戳](tcp-packet-timestamp.md)
