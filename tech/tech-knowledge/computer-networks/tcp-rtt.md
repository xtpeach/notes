---
title: TCP RTT 往返时延
notebook: 专业知识
section: 计算机网络
source: OneNote 本地全文索引导出
---

# TCP RTT 往返时延

> **一句话**：RTT 是「一个报文从发出到收到确认」的时间，它是 TCP 一切时间维度的基准——超时重传定时器（RTO）、拥塞窗口的增长节奏、吞吐量上限（BDP）全都由它决定。

## RTT 由哪几段构成

```text
RTT = A（去程）+ B（回程）

  A（去程）                         B（回程）
  ┌────────┬────────┬────────┐      ┌────────┬────────┬────────┐
  │ 传输时延 │ 传播时延 │ 排队时延 │      │ 排队时延 │ 传播时延 │ 传输时延 │
  │ 序列化  │ 光纤/距离 │ 路由器队列│      │ 路由器队列│ 光纤/距离 │ 序列化  │
  └────────┴────────┴────────┘      └────────┴────────┴────────┘
   网卡把比特发出去                    对端把 ACK 发回来

  传输时延 = 报文长度 / 链路带宽
           → 大包、小带宽 → 更长
  传播时延 = 距离 / 传播速度
           → 光纤约 5 微秒/公里，跨洋天然几十毫秒
  排队时延 = 路由器队列等待
           → **不可预测**，是 RTT 抖动的主要来源
  处理时延 = 协议栈/中间设备处理，通常很小
```

图解说明：

- 传播时延是**物理下限**，优化不掉：北京到广州的往返光速延迟就在几十毫秒量级。
- 排队时延是 RTT 抖动的来源：当 RTT 突然变大，几乎总是网络某处排队或链路切换，不是物理距离变了。
- 传输时延在大带宽高链路上占比很小，但「小包高频率」场景下仍需考虑。

```mermaid
flowchart LR
    A[应用 write] --> B[协议栈处理]
    B --> C[网卡排队<br/>qdisc]
    C --> D[链路传输]
    D --> E[中间路由器<br/>排队]
    E --> F[对端网卡]
    F --> G[对端内核处理]
    G --> H[对端回 ACK]
    H --> I[反向路径…]
    I --> J[本端收到 ACK]
    B -.->|起点| K[RTT 计时起点]
    J -.->|终点| K
```

图解说明：

- RTT 的计时起点是报文**交给协议栈发出**的时刻，终点是收到**对应 ACK** 的时刻，所以它包含了双方向的全部延迟。
- 图中「网卡排队」这一段常被忽略：Linux 的 qdisc 队列、TLS 加密计算、网卡中断合并都会在这里贡献可观测的延迟。
- 排查 RTT 抖动时，要顺着这条链逐段定位：ping 看网络、qdisc/队列看本机、`ss -ti` 看协议栈。

## TCP 怎么测 RTT

### 采样

```mermaid
sequenceDiagram
    participant S as 发送方
    participant R as 接收方
    S->>R: DATA seq=1..1000, TSval=1000
    R->>S: ACK=1001, TSecr=1000
    Note over S: RTT 样本 = 现在 - 发出 seq=1000 的时刻
    S->>R: DATA seq=1001..2000
    Note over S: 该报文丢了…
    S->>R: DATA seq=1001..2000（重传）
    R->>S: ACK=2001
    Note over S: ⚠ 歧义：这个 ACK 确认的是哪一次发送？<br/>→ Karn 算法：重传报文不采样
```

图解说明：

- **重传歧义**是核心难题：收到 ACK 时无法判断它确认的是首次发送还是重传，如果采到错误的时刻，RTT 会被严重高估或低估。
- **Karn 算法**：凡是被重传过的报文，其 ACK 一律**不用于 RTT 采样**。简单但代价是丢包多时采样变少。
- **时间戳选项**（见「tcp报文时间戳」笔记）彻底解决了这个歧义：ACK 的 `TSecr` 明确回显了它确认的是哪个发送时刻，所以可以在重传后继续采样。

### 平滑：SRTT 与 RTTVAR

单次 RTT 样本噪声很大，TCP 用两个平滑量来跟踪：

```text
首次采样（第一个 RTT 样本 R）：
    SRTT   = R
    RTTVAR = R / 2

每次新样本 R：
    RTTVAR = (1 - β) × RTTVAR + β × |SRTT - R|     β = 1/4
    SRTT   = (1 - α) × SRTT   + α × R              α = 1/8

RTO = SRTT + max(G, 4 × RTTVAR)      G = 系统时钟粒度
```

图解说明：

- **SRTT**（Smoothed RTT）是带指数加权的移动平均，α=1/8 意味着新样本只占 12.5% 权重，历史占 87.5%，所以它对突发抖动不敏感。
- **RTTVAR**（RTT Variation）跟踪的是**抖动幅度**，不是平均值；RTT 越不稳定，RTTVAR 越大，RTO 留的余量越多。
- 系数 α=1/8、β=1/4 是 RFC 6298 的推荐值，理由是「能容忍偶发抖动，又不会让 RTO 长期偏高」。

```text
RTT 采样示例（假设 α=1/8, β=1/4）

  样本    R     SRTT      RTTVAR     RTO = SRTT + 4*RTTVAR
  ─────────────────────────────────────────────────────
  #1     100    100.0     50.0       300.0
  #2     110    101.25    37.8       252.4
  #3     100    101.09    28.3       214.4
  #4      95    100.33    21.8       187.5
  #5     400    137.79    79.7       456.7   ← 一次抖动
  #6     105    133.82    60.8       377.0
  #7     100    129.59    46.3       314.8
  …
  → 抖动过后，SRTT 和 RTTVAR 都缓慢回落，不会立刻回到 100

  RTO 有下限（常见实现 200ms~1s）与上限，初始 RTO 通常取 1 秒
```

图解说明：

- 表中能看到：一次 400ms 的抖动会把 SRTT 拉高 37ms、把 RTO 拉到 450ms 左右，之后要几十个正常样本才能降回来——这就是「RTT 抖动会导致超时重传」的机制。
- RTO 有**下限**（防止样本极小时 RTO 短到疯狂重传）和**初始值**（连接刚建立、还没样本时，通常取 1 秒）。
- RTO 到期后重传会做**指数退避**：RTO 翻倍（1s → 2s → 4s → 8s…），直到上限，避免网络拥塞时雪上加霜。

## RTT 决定吞吐量

带宽时延积 BDP = 带宽 × RTT，它表示「在途数据量」；窗口必须不小于 BDP 才能把管道填满。

```text
BDP = 带宽 × RTT

  100 Mbps × 10 ms  = 125 KB      → 窗口 ≥ 125KB 即可跑满
  1 Gbps   × 10 ms  = 1.25 MB     → 窗口 ≥ 1.25MB
  1 Gbps   × 100 ms = 12.5 MB     → 需要 Window Scale 放大窗口
  10 Gbps  × 100 ms = 125 MB      → 光窗口就要 125MB

  实际吞吐 ≈ min(cwnd, rwnd) / RTT
```

图解说明：

- 窗口不够大时，吞吐上限就是 `窗口 / RTT`，和带宽无关——这就是「高延迟链路跑不满带宽」的根源。
- 跨地域链路（RTT 100ms+）要想跑满千兆，窗口必须放大到十几 MB，这就依赖 **Window Scale 选项**在握手时协商。
- 反过来，RTT 固定时加大带宽收益会递减，除非同步把窗口和缓冲区加大。

```mermaid
flowchart TD
    A[链路 RTT = 100ms<br/>带宽 1Gbps] --> B{发送窗口多大?}
    B -->|64KB（无缩放）| C["吞吐 ≈ 64KB/100ms<br/>≈ 5.1 Mbps<br/>带宽利用率 0.5%"]
    B -->|1MB| D["≈ 84 Mbps<br/>利用率 8%"]
    B -->|12.5MB（=BDP）| E["跑满 1Gbps<br/>利用率 100%"]
    B -->|50MB| F["仍是 1Gbps<br/>多出的窗口无收益"]
```

图解说明：

- 64KB 窗口在 100ms 链路上只能跑约 5Mbps，这是最经典的「明明带宽够但下载很慢」的原因。
- 窗口达到 BDP 后收益饱和，再加大只是多占缓冲区内存。
- 实际排查要同时看 `ss -ti` 里的 `cwnd`、`rtt`、`rcv_space`，确认瓶颈在 cwnd 还是 rwnd。

## 怎么测量 RTT

```text
# 1. 网络层 RTT（ICMP）
ping -c 10 1.2.3.4
#   输出里的 time=xx ms 就是往返时间；rtt min/avg/max/mdev 一行是汇总
#   注意：很多服务器禁 ping，此时测不到

# 2. TCP 层 RTT（更贴近真实业务路径）
curl -w "time_connect: %{time_connect}\ntime_appconnect: %{time_appconnect}\ntime_starttransfer: %{time_starttransfer}\n" -o /dev/null -s https://example.com
#   time_connect     ≈ 建连完成耗时（含 1 个 RTT）
#   time_appconnect  ≈ TLS 握手完成（额外 1~2 个 RTT）
#   time_starttransfer ≈ 拿到首字节

# 3. 已建立的连接，看内核估计值
ss -ti dst 1.2.3.4
#   输出含 rtt:123.4/56.7 ms  →  rtt = SRTT / RTTVAR
#   也含 cwnd:、send、pacing_rate 等关键指标

# 4. 抓包手算
tcpdump -nn -S -tt -i eth0 'tcp and host 1.2.3.4'
#   对比 DATA 发出时刻与对应 ACK 到达时刻
```

图解说明：

- `ping` 测的是 **ICMP 往返**，路径和丢包优先级可能与 TCP 不同（比如 ICMP 被限速），不能完全代表业务 RTT。
- `ss -ti` 的 `rtt` 字段是内核维护的 **SRTT/RTTVAR**，是 TCP 自己拿来做 RTO 决策的那个值，最有参考意义。
- `curl -w` 的几个时间差能直接反映「1 个 RTT = 建连」「TLS 再加 1~2 个 RTT」的账，适合快速定位首包慢。

## RTT 与相关机制

| 机制 | 怎么用 RTT |
|---|---|
| 超时重传 RTO | RTO = SRTT + 4×RTTVAR，到期后指数退避 |
| 快速重传 | 不等 RTO，3 个重复 ACK 就重传（依赖 RTT 短到能攒够 dup ACK） |
| 慢启动 | 每个 RTT cwnd 翻倍，RTT 越长爬升越慢 |
| 拥塞避免 | 每 RTT cwnd +1 MSS |
| 早期重传 / TLP | 靠 RTT 判断是否该发尾丢包探测 |
| BBR 拥塞控制 | 用 min-RTT 建模管道时延，区分「排队」与「传播」 |
| TIME_WAIT | 2MSL 与 RTT 无关，是报文存活时间 |
| TCP Fast Open | 省掉 1 个 RTT 的握手等待 |

图解说明：

- 「RTT 短」几乎对所有 TCP 机制都有利：慢启动爬得快、超时重传判定快、BDP 小不需要大窗口。
- BBR 之所以用 **min-RTT** 而不是 SRTT，是为了估计**纯传播时延**（不含排队），从而判断队列是否在膨胀。
- 高延迟链路上，「3 个重复 ACK 才快速重传」也不够快，所以有 TLP（Tail Loss Probe）在 RTO 之前主动探测尾丢包。

### 常见误区

- **「RTT 就是 ping 值」**：ping 走 ICMP，路径和 QoS 可能不同；真实业务 RTT 要看 `ss -ti` 或抓包。
- **「RTT 高说明带宽低」**：两件事。RTT 主要由**距离和排队**决定，带宽由链路速率决定。
- **「调大 RTO 能减少重传」**：会让丢包恢复变慢；RTO 是计算出来的，不该手工固定。
- **「RTT 抖动无所谓」**：抖动会推高 RTTVAR，进而推高 RTO，导致不必要的超时重传和吞吐下降。

## 相关笔记

- [exec 建立连接](exec-establish-connection.md)
- [tcp keep-alive](tcp-keep-alive.md)
- [tcpdump -i any host 180.101.46.14](tcpdump-capture-host.md)
- [tcp报文时间戳](tcp-packet-timestamp.md)
- [tcp握手/分手](tcp-handshake-and-teardown.md)
- [TCP流量控制](tcp-flow-control.md)
- [TOF(TCP fast open)](tcp-fast-open.md)
- [tcp - udp](tcp-vs-udp.md)
