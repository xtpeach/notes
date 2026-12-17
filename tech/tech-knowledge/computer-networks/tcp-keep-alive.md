---
title: TCP keep-alive
notebook: 专业知识
section: 计算机网络
source: OneNote 本地全文索引导出
---

# TCP keep-alive

> **一句话**：TCP keep-alive 是内核层「默认关闭的保活探测」，唯一作用是发现对端已经消失的半开连接；它**不保证**业务链路可用，HTTP 层的 Keep-Alive 是完全不同的东西，二者别混。

## 先厘清三个同名不同物

| 名字 | 所在层 | 谁实现 | 目的 |
|---|---|---|---|
| TCP keep-alive（SO_KEEPALIVE） | 传输层 | 内核 | 发现死掉的半开连接，回收 fd/内存 |
| HTTP Keep-Alive（Connection: keep-alive） | 应用层 | Web 服务器/客户端 | 复用连接，省掉重复的三次握手 |
| TCP Fast Open | 传输层 | 内核 | 握手时顺带发数据，省 1 个 RTT |
| 应用层心跳（业务 ping/pong） | 应用层 | 自己写 | 判断对端**进程**是否还活着且能处理业务 |

```mermaid
flowchart TD
    A["连接空闲了"] --> B{你想解决什么问题?}
    B -->|"对端主机崩溃/断网<br/>想回收资源"| C["TCP keep-alive<br/>SO_KEEPALIVE"]
    B -->|"每次请求都重新握手<br/>想省时延"| D["HTTP Keep-Alive<br/>长连接/连接池"]
    B -->|"对端进程假死<br/>想立刻摘掉"| E["应用层心跳<br/>ping/pong + 超时"]
    B -->|"首次请求就快"| F["TCP Fast Open"]
    C --> C1["缺点：默认关闭、<br/>周期长、粒度粗"]
    E --> E1["缺点：要自己写"]
```

图解说明：

- TCP keep-alive **默认是关闭的**，必须应用显式 `setsockopt(SO_KEEPALIVE, 1)` 才会启用。
- 它的探测周期由内核参数控制（常见默认值是 2 小时空闲后才发第一个探测），粒度非常粗，不适合秒级故障发现。
- 「长连接」和「keep-alive」在口语里常被混用，但 HTTP 长连接的核心是**连接复用**，和 TCP 保活探测没有因果关系。

## 探测是怎么工作的

```mermaid
sequenceDiagram
    participant A as 本端（开了 keep-alive）
    participant B as 对端
    Note over A,B: 连接空闲超过 tcp_keepalive_time
    A->>B: 探测报文（ACK，seq=已发最大序号-1 或当前 snd_nxt-1）
    Note over A: 启动重传定时器 tcp_keepalive_intvl
    alt 对端正常
        B->>A: ACK（正常确认）
        Note over A: 探测成功，计时器清零
    else 对端无响应
        A->>B: 探测 #2
        A->>B: 探测 #3
        Note over A: 共 tcp_keepalive_probes 次
        Note over A: 全部超时 → 认为连接已死
        A->>A: 关闭连接，通知应用 ETIMEDOUT
    end
```

图解说明：

- 探测包本质上是一个**序号刻意落在「已确认过的旧位置」的 ACK**，目的是诱导对端回一个 ACK，从而证明对端协议栈还活着。
- 连续失败次数达到 `tcp_keepalive_probes`（默认常见为 9）后，内核判定连接死亡并主动关闭。
- 关键点：探测成功只能证明**对端内核协议栈**在响应，证明不了**对端应用进程**还有能力处理业务。进程假死时，探测会一直成功。

```text
三个时间参数（Linux）

  tcp_keepalive_time   空闲多久后开始探测      常见默认 7200s（2 小时）
  tcp_keepalive_intvl  探测间隔                常见默认 75s
  tcp_keepalive_probes 探测几次后放弃          常见默认 9 次

  总发现时间 ≈ time + probes × intvl
             ≈ 7200 + 9 × 75 ≈ 7875 秒（2 小时 11 分）

  → 靠默认值做故障发现，等 2 小时是不可接受的
```

图解说明：

- 实际总时长 = 空闲时间 + 探测次数 × 间隔，默认配置下是两小时级别，只能用来兜底回收资源。
- 需要更快发现，就必须调小这三个值；**但不要把全局默认值改得很激进**，会影响所有连接。
- 更精细的做法是在 `setsockopt` 里用 `TCP_KEEPIDLE` / `TCP_KEEPINTVL` / `TCP_KEEPCNT` 按连接单独设置，不动全局。

### 完整代码示例

```c
int fd = socket(AF_INET, SOCK_STREAM, 0);
connect(fd, ...);

int on = 1;
setsockopt(fd, SOL_SOCKET, SO_KEEPALIVE, &on, sizeof(on));

#ifdef TCP_KEEPIDLE   /* Linux */
int idle  = 60;   /* 空闲 60 秒后开始探测 */
int intvl = 10;   /* 每 10 秒一次 */
int cnt   = 3;    /* 3 次失败就断开 */
setsockopt(fd, IPPROTO_TCP, TCP_KEEPIDLE,  &idle,  sizeof(idle));
setsockopt(fd, IPPROTO_TCP, TCP_KEEPINTVL,  &intvl, sizeof(intvl));
setsockopt(fd, IPPROTO_TCP, TCP_KEEPCNT,   &cnt,   sizeof(cnt));
#endif

/* macOS / BSD 用 TCP_KEEPALIVE 表示空闲时间（秒） */
```

图解说明：

- Linux 上的三个选项名是 `TCP_KEEPIDLE`、`TCP_KEEPINTVL`、`TCP_KEEPCNT`；macOS/BSD 上只有 `TCP_KEEPALIVE`（空闲秒数），接口不统一，写跨平台代码要分支。
- 必须先 `SO_KEEPALIVE` 打开，再设置其余参数，否则可能被忽略。
- 配合 `TCP_USER_TIMEOUT` 可以控制「数据发出去多久没被确认就放弃」，它和 keep-alive 管的是两件事（一个管空闲、一个管在途数据）。

## keep-alive 解决不了什么

```text
场景一：中间设备静默丢包 / NAT 表项老化

  A ────► [NAT/防火墙] ────► B
  长时间无数据 → NAT 把映射条目删掉
  A 以为连着，B 也以为连着
  keep-alive 探测发出 → 被 NAT 直接丢弃
  → 多次失败后 A 断开
  → 好处：至少发现了，不会永远挂着
  → 坏处：如果探测周期太长，中间件早就把连接清了

场景二：进程假死（死循环 / 死锁 / 线程池打满）

  A ────► B（内核正常，进程卡住不 read）
  keep-alive 探测 → B 的内核直接回 ACK
  → 探测永远成功，连接永远不释放
  → 必须靠应用层心跳 + 业务超时来发现

场景三：网络分区（partition）

  A ────✕ 网络断了 ✕────► B
  A 的探测超时 → 断开
  B 完全不知道，它的 keep-alive 周期还没到
  → B 上留下半开连接，等它自己的探测周期到了才发现
```

图解说明：

- keep-alive 最大的价值是**兜底回收**死连接，防止 fd、内存、端口泄漏。
- 它对「进程假死」完全无效——因为 TCP 探测是内核自动回的，不经过应用。
- 分布式系统里真正可靠的做法是**应用层心跳**（业务 ping/pong）+ 超时，keep-alive 只是最后一道防线。

## 应用层心跳 vs TCP keep-alive

| 维度 | TCP keep-alive | 应用层心跳 |
|---|---|---|
| 谁响应 | 内核协议栈 | 应用进程 |
| 默认开启 | 否 | 自己实现 |
| 周期 | 小时级默认，可调 | 通常秒级 |
| 能发现进程假死 | 不能 | 能 |
| 能发现依赖不可用（DB/缓存） | 不能 | 能（心跳里可以带检查） |
| 开销 | 极小 | 每周期一条业务报文 |
| 实现成本 | 一行 setsockopt | 需要设计协议与超时 |

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    Note over C,S: 应用层心跳（双向）
    C->>S: PING, id=101
    S->>C: PONG, id=101
    Note over C: 收到 PONG，续期
    C->>S: PING, id=102
    S--xC: （无响应）
    Note over C: 超时，重试 2 次
    C->>S: PING, id=103
    S--xC: （无响应）
    Note over C: 判定连接不可用<br/>主动关闭并重建
    Note over S: 服务端也有自己的<br/>读超时，会清理对端
```

图解说明：

- 心跳必须是**双向的**：两端各自维护「对方最后一次响应时间」，各自独立超时清理，避免只有一端知道连接坏了。
- 心跳间隔通常取「故障发现时间 / 探测次数」，例如要求 30 秒内发现、探测 3 次，则间隔 10 秒。
- 心跳报文中带递增 id 是为了识别「迟到的旧 PONG」，防止把过期响应误当作最新心跳。

## 典型配置参考

```text
# 查看当前默认值
sysctl net.ipv4.tcp_keepalive_time
sysctl net.ipv4.tcp_keepalive_intvl
sysctl net.ipv4.tcp_keepalive_probes

# 按连接单独设置（推荐），不动全局：
#   SO_KEEPALIVE + TCP_KEEPIDLE/INTVL/CNT

# 调全局（影响所有连接，谨慎）：
sysctl -w net.ipv4.tcp_keepalive_time=600
sysctl -w net.ipv4.tcp_keepalive_intvl=30
sysctl -w net.ipv4.tcp_keepalive_probes=3
```

图解说明：

- 调全局参数会影响本机所有开启 keep-alive 的连接，包括你不了解的后台服务，生产环境建议改用 per-socket 设置。
- 探测越频繁，连接保活越可靠，但空闲连接多了之后探测包总量也不容忽视，需要按规模估算。
- 观察手段：用 `tcpdump -nn 'tcp[tcpflags] & tcp-ack != 0 and len < 100'` 之类过滤抓包，或直接看 `ss -o` 输出里的 `timer:(keepalive,...)`。

### 常见误区

- **「keep-alive 能保证连接不断」**：不能，它只是**检测**死连接并清理，检测到之后照样会断开。
- **「HTTP Keep-Alive 就是 TCP keep-alive」**：不是，前者是应用层连接复用，后者是传输层死连接探测。
- **「默认就开着」**：默认是关的，需要 `SO_KEEPALIVE` 显式启用。
- **「有了 keep-alive 就不用心跳」**：进程假死、依赖挂掉它都发现不了，心跳不可省。

## 相关笔记

- [exec 建立连接](exec-establish-connection.md)
- [tcp - udp](tcp-vs-udp.md)
- [tcp rtt 往返时延](tcp-rtt.md)
- [tcpdump -i any host 180.101.46.14](tcpdump-capture-host.md)
- [tcp报文时间戳](tcp-packet-timestamp.md)
- [tcp握手/分手](tcp-handshake-and-teardown.md)
- [TCP流量控制](tcp-flow-control.md)
