---
title: TOF(TCP fast open)
notebook: 专业知识
section: 计算机网络
source: OneNote 本地全文索引导出
---

# TOF(TCP fast open)

> **一句话**：TCP Fast Open（TFO）让客户端在**第二次及以后**的连接里，把业务数据直接塞进 SYN 报文一起发出，省掉「先握手 1 个 RTT 再发数据」里的那 1 个 RTT；代价是数据要能容忍重放。

原文笔记里写的是「RTT: Route Trip Time（往返时延）」——准确的全称是 **Round Trip Time**，即往返时延。TFO 的全部价值就是省掉一个 RTT。

## 正常握手的时间账

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    Note over C,S: 普通 TCP：首字节要等 1 个 RTT
    C->>S: SYN
    S->>C: SYN+ACK
    C->>S: ACK
    C->>S: DATA（请求）
    S->>C: DATA（响应）
    Note over C: 从想发请求到发出请求 ≈ 1 RTT
```

图解说明：

- 普通 TCP 下，客户端必须先完成三次握手才能发业务数据，所以首请求天然慢 1 个 RTT。
- 如果是 HTTPS，还要再叠 TLS 握手（1~2 个 RTT），首屏延迟进一步放大。
- TFO 的目标是把这 1 个 RTT 从关键路径上砍掉。

## TFO 的两阶段流程

TFO 有一个「先换 cookie，再带数据」的引导过程，**第一次连接拿不到加速**。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    Note over C,S: 第一次连接：请求 cookie（无加速）
    C->>S: SYN + TFO Cookie Request（空 cookie）
    S->>C: SYN+ACK + TFO Cookie（服务端生成并签名）
    Note over C: 缓存 cookie<br/>key = (客户端IP, 服务端IP)
    C->>S: ACK
    C->>S: DATA
    S->>C: DATA
    Note over C,S: 第二次及以后连接：省 1 个 RTT
    C->>S: SYN + TFO Cookie + DATA（请求直接带上）
    Note over S: 验证 cookie 通过<br/>在握手完成前就把数据交给应用
    S->>C: SYN+ACK + ACK（确认数据）
    S->>C: DATA（响应，可以和 SYN+ACK 一起发）
    C->>S: ACK
```

图解说明：

- **Cookie Request** 只在 SYN 里放一个「空的 TFO 选项」，表示「我想要 cookie」；服务端在 SYN+ACK 里回一个真实 cookie。
- Cookie 由服务端用本地密钥加密生成，内容里绑定了客户端 IP 和签发时间，所以**不依赖服务端存状态**。
- 客户端把 cookie 按「对端 IP」维度缓存，下次连同一台服务器时带在 SYN 里。
- 服务端验证 cookie 通过后，会**在三次握手完成前**就把 SYN 里的数据交付给应用，响应也可以在握手完成前发出。

```text
TFO 选项（Kind = 34）

  Cookie Request（SYN 里）：
  +---------------+---------------+
  |   Kind = 34   |  Length = 2   |
  +---------------+---------------+

  Cookie Response / 带 cookie 的 SYN：
  +---------------+---------------+-------------------------------+
  |   Kind = 34   |  Length = 10  |      Cookie（8 字节）        |
  +---------------+---------------+-------------------------------+

  Cookie 的特点：
  - 服务端密钥加密生成，内容包含客户端 IP + 时间戳
  - 服务端不需要保存每个客户端的状态（无状态设计）
  - 有有效期，过期后客户端需重新申请
  - 绑定客户端 IP：换 IP（如切 WiFi/蜂窝）后 cookie 失效，退回普通握手
```

图解说明：

- Cookie 的 8 字节是固定长度，所以选项总长 10 字节，尾部按 4 字节对齐补 NOP。
- 「无状态」是关键：服务端不存 cookie 表，靠密钥解密验证，因此不会像 SYN 队列那样被撑爆。
- **绑定客户端 IP 是安全考虑也是局限**：NAT 后面的多台机器共用一个出口 IP，会共享同一份 cookie；服务端只能验证「这个 IP 有个合法 cookie」，无法区分具体是哪台机器。

## 核心风险：数据重放

```text
为什么 TFO 数据会被重放？

  客户端发出 SYN + DATA
        │
        ├─► 到达服务端，服务端已把 DATA 交给应用处理
        │
        ✕  SYN+ACK 在回程丢失（或 ACK 丢失）
        │
  客户端没收到确认 → 认为 SYN 丢了 → 重传 SYN + DATA
        │
        └─► 服务端又收到一份同样的 DATA
            → 同一个请求被处理了两次！

  结论：TFO 携带的数据**必须能容忍重复投递**，
        或者应用层自带去重（幂等 ID / 序列号）。
```

图解说明：

- 这是 TFO 最本质的约束：**SYN 里的数据不在三次握手保护之下**，服务端无法确认客户端是否真的收到了 SYN+ACK，所以必须假设它会重发。
- 因此 TFO 适合 **幂等请求**（GET、缓存查询、静态资源），不适合直接带「下单、转账」这类非幂等操作。
- 常见做法：TFO 的 SYN 里只放一个「预检/预热」请求（比如带 session id 拿预热数据），真正的业务请求等握手完成后正常发。

```mermaid
flowchart TD
    A[SYN 里带数据] --> B{服务端支持 TFO<br/>且 cookie 有效?}
    B -->|是| C[在握手完成前<br/>把数据交给应用]
    B -->|否| D[丢弃 SYN 里的数据<br/>回普通 SYN+ACK]
    C --> E{应用能容忍重放?}
    D --> F[客户端退回普通握手<br/>握手完成后重发数据]
    E -->|是| G[TFO 生效]
    E -->|否| H[应用层必须去重<br/>或只放幂等请求]
    F --> I[功能正常，只是没加速]
```

图解说明：

- 中间设备（老防火墙、某些 NAT、负载均衡）不认识带数据的 SYN，可能**直接丢弃**或剥离数据；因此 TFO 必须能优雅降级。
- 客户端如果收不到数据被确认的 ACK，会在握手完成后重传数据，连接功能不受影响——最坏情况只是没加速。
- 这也是 TFO 推不开的原因之一：中间件兼容性 + 应用需要改造（幂等/去重）。

## 收益到底有多大

```text
省下的时间 = 1 个 RTT

  场景 A：同机房 RTT = 0.5 ms
    → 省 0.5 ms，基本无感

  场景 B：跨地域 RTT = 50 ms
    → 首请求省 50 ms，显著

  场景 C：移动网络 RTT = 100~200 ms
    → 首请求省 100~200 ms，非常显著

  但注意：只对「短连接 + 首请求时延敏感」的场景有效
    - 短连接（每请求一条连接）：收益最大
    - 长连接/连接池：连接复用后握手次数很少，TFO 收益小
```

图解说明：

- TFO 的收益与 RTT 成正比，与连接复用程度成反比。
- 已经用好连接池的服务，TFO 带来的提升有限；频繁建连的短连接服务（DNS over TCP、某些 API 网关）收益明显。
- 因为必须先换 cookie，**第一次访问没有任何加速**，所以只对「老用户」有效。

## Linux 上怎么用

```text
# 全局开关（位掩码）
sysctl net.ipv4.tcp_fastopen
#   1 = 客户端启用（默认常见为 1）
#   2 = 服务端启用
#   4 = 客户端即使没有 cookie 也允许在 SYN 里带数据
#   常见生产配置：3 = 客户端 + 服务端都开

sysctl -w net.ipv4.tcp_fastopen=3

# 遇到中间件丢包时的黑洞探测时间（秒），0 表示关闭探测
sysctl net.ipv4.tcp_fastopen_blackhole_timeout_sec
```

```c
/* 服务端：listen 之前设置 fastopen 队列长度 */
int qlen = 5;
setsockopt(listen_fd, IPPROTO_TCP, TCP_FASTOPEN, &qlen, sizeof(qlen));
listen(listen_fd, backlog);

/* 客户端：正常 connect 即可，kernel 缓存 cookie。
   注意 Linux 上带数据的 TFO 一般通过 sendmsg + MSG_FASTOPEN 使用 */
sendto(fd, buf, len, MSG_FASTOPEN, (struct sockaddr *)&addr, addrlen);
```

图解说明：

- `tcp_fastopen` 是**位掩码**，不是布尔值：1 是客户端、2 是服务端，两个都要开才双向生效。
- 服务端必须显式 `setsockopt(TCP_FASTOPEN)` 并给一个队列长度，否则内核不会接受 SYN 里的数据。
- 客户端在 Linux 上通常要通过 `MSG_FASTOPEN` 配合 `sendto/sendmsg` 才能把数据放进 SYN；直接 `connect()` 后 `send()` 是走不到快速路径的。

### 常见误区

- **「TFO 第一次就能加速」**：不能，第一次只是换 cookie，没有数据加速。
- **「TFO 之后握手就只要两次了」**：握手报文数没变，变的是**数据可以搭 SYN 的车**。
- **「开了 TFO 就一定变快」**：中间设备可能丢带数据的 SYN；首次访问、换 IP 后都会退回普通握手。
- **「TFO 可以带任何数据」**：不行，数据必须能容忍重放，或应用自带去重。
- **「TFO 替代了长连接」**：不是，长连接/连接池省掉的是握手次数本身，TFO 省的是首请求的 1 个 RTT，二者互补。

## 相关笔记

- [exec 建立连接](exec-establish-connection.md)
- [tcp - udp](tcp-vs-udp.md)
- [tcp keep-alive](tcp-keep-alive.md)
- [tcp rtt 往返时延](tcp-rtt.md)
- [tcpdump -i any host 180.101.46.14](tcpdump-capture-host.md)
- [tcp握手/分手](tcp-handshake-and-teardown.md)
- [tcp报文时间戳](tcp-packet-timestamp.md)
