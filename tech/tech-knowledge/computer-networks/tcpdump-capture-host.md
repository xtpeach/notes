---
title: tcpdump -i any host 180.101.46.14
notebook: 专业知识
section: 计算机网络
source: OneNote 本地全文索引导出
---

# tcpdump -i any host 180.101.46.14

> **一句话**：tcpdump 是网络排障的第一现场工具——先用 BPF 过滤条件把噪音压到最小，再用 `-nn` 关掉名字解析看清数字，最后按「抓 → 存 → 读」的顺序分析；`-i any` 能抓所有网卡但会丢失链路层细节。

## 原笔记里的三条命令

```bash
tcpdump -i any host 180.101.46.14

tcpdump -i any host 180.101.49.14

tcpdump -nn -i eth0 port 80
```

## 参数逐个拆解

```text
tcpdump  -i any      host 180.101.46.14
   │        │        └─ BPF 过滤表达式：只抓与该 IP 相关的包
   │        └────────── 指定监听接口；any 是「所有接口」的伪设备
   └─────────────────── 命令本身（通常需要 root 或 CAP_NET_RAW）

tcpdump  -nn   -i eth0    port 80
   │        │        │       └─ 只抓端口 80 的流量（源或目的任一）
   │        │        └───────── 指定具体网卡
   │        └────────────────── 两个 n：不做「端口→服务名」和「IP→域名」解析
```

图解说明：

- `-i any` 抓的是 Linux 的「any」伪设备，它能覆盖本机所有网卡（包括回环、容器 veth、隧道），代价是**抓到的包是 cooked（SLL）格式，没有真实的源/目的 MAC**。
- **`-nn` 几乎应该成为肌肉记忆**：默认 tcpdump 会把 80 显示成 `http`、把 443 显示成 `https`，甚至反向查 DNS 造成额外延迟和噪音；`-nn` 全部显示数字，输出稳定可读。
- `host X` 同时匹配**源和目的**，等价于 `src host X or dst host X`；只想看一侧就写 `src host X` / `dst host X`。

### 常用参数速查

| 参数 | 作用 | 什么时候用 |
|---|---|---|
| `-i <if>` | 指定接口 | 必填；`-i any` 抓全部 |
| `-nn` | 不解析域名和端口名 | 排查时默认加上 |
| `-c N` | 抓 N 个包后停止 | 防止刷屏 |
| `-s 0` | 抓完整包（不截断） | 默认只抓前 262144 字节，旧版本默认值更小 |
| `-w file.pcap` | 存成 pcap 文件 | 事后分析 |
| `-r file.pcap` | 读 pcap 文件 | 离线分析 |
| `-A` | 以 ASCII 打印载荷 | 看 HTTP 文本 |
| `-X` / `-XX` | 十六进制 + ASCII | 看二进制协议 |
| `-v` / `-vv` / `-vvv` | 更详细（含 IP/TCP 选项） | 看 TTL、窗口、时间戳选项 |
| `-e` | 打印链路层头（MAC） | 二层排查 |
| `-S` | 显示绝对序号 | 排查序号相关问题 |
| `-tt` / `-ttt` / `-tttt` | 时间格式：绝对 / 相对间隔 / 可读 | 计算 RTT 用 `-ttt` |
| `-q` | 少打信息 | 只关心有没有包 |
| `-nnn` | 连协议名也不解析 | 极端精简 |

图解说明：

- **`-s 0` 很重要**：老版本 tcpdump 默认只抓每个包的前 96 字节，抓包分析 HTTP 体或 TLS 握手时会截断；`-s 0` 表示「抓完整长度」。
- **`-A` 只适合文本协议**（HTTP、SMTP、Redis、Memcached）；二进制协议用 `-X` 或直接存 pcap 用 Wireshark 看。
- **`-ttt`（相邻包时间差）** 是手算 RTT 最方便的格式：抓一个请求和它的 ACK，两行的差值就是往返时间。

## BPF 过滤表达式

```text
BPF = Berkeley Packet Filter，在内核里做过滤，效率远高于抓完再筛

  关键字组合（and / or / not 与 && / || / ! 等价）：
    host 1.2.3.4                 源或目的是该 IP
    src host 1.2.3.4             源是该 IP
    dst host 1.2.3.4             目的是该 IP
    net 192.168.1.0/24           整个网段
    port 80                     源或目的端口 80
    src port 1024 and dst port 80
    portrange 8000-9000          端口范围

  协议：
    tcp / udp / icmp / arp / ip / ip6
    ether host aa:bb:cc:dd:ee:ff  按 MAC 过滤（需 -e 才看得到）

  组合：
    tcp and port 80
    host 1.2.3.4 and (port 80 or port 443)
    not port 22                  排除 SSH
    tcp and not host 10.0.0.1

  按 TCP 标志位（按字节偏移取位）：
    'tcp[tcpflags] & tcp-syn != 0'        只抓 SYN
    'tcp[tcpflags] & tcp-fin != 0'        只抓 FIN
    'tcp[tcpflags] & tcp-rst != 0'        只抓 RST
    'tcp[tcpflags] & (tcp-syn|tcp-ack) == (tcp-syn|tcp-ack)'  只抓 SYN+ACK
    'tcp[tcpflags] & tcp-ack != 0 and tcp[tcpflags] & tcp-syn == 0'  纯 ACK

  按长度：
    'greater 1400'   大包（看分片/大帧）
    'less 100'       小包（看心跳、keep-alive 探测）

  按 IP 头字段：
    'ip[8] = 1'      TTL = 1（traceroute 探测包）
    'icmp[icmptype] = icmp-echo'  只抓 ping 请求
```

图解说明：

- BPF 在**内核态**过滤，没命中的包根本不会复制到用户态，所以写好过滤条件能显著降低抓包对系统的影响（尤其高流量机器）。
- `tcp[tcpflags] & tcp-syn != 0` 这类表达式按**固定偏移取位**，要求 TCP 头位置固定，所以必须同时限定 `tcp and ...`，且在没有 VLAN 标签的普通链路上使用。
- 排除 SSH 流量（`not port 22`）能避免自己远程操作产生的包把输出刷满，这是远程抓包时的常用技巧。

## 输出怎么读

```text
典型 TCP 行：

  12:00:01.123456 IP 10.0.0.5.54321 > 180.101.46.14.80: Flags [S], seq 1234567, win 64240, options [mss 1460,sackOK,TS val 1000 ecr 0,nop,wscale 7], length 0
  │              │  │       │       │          │         │              │                                    │
  │              │  │       │       │          │         │              │                                    └─ 应用数据长度
  │              │  │       │       │          │         │              └─ TCP 选项：MSS/SACK/时间戳/窗口缩放
  │              │  │       │       │          │         └─ 窗口大小（未乘窗口缩放系数前）
  │              │  │       │       │          └─ 序号（默认是相对序号）
  │              │  │       │       └─ Flags 标志位
  │              │  │       └─ 目的 IP.端口
  │              │  └─ 源 IP.端口
  │              └─ 协议
  └─ 时间戳

  Flags 常见组合：
    [S]    SYN
    [S.]   SYN + ACK（. 表示 ACK）
    [.]    纯 ACK
    [P.]   PSH + ACK（有数据要立刻交给应用）
    [F.]   FIN + ACK
    [R]    RST
    [FP.]  FIN + PSH + ACK
    [R.]   RST + ACK
```

图解说明：

- **`.` 就是 ACK 位的简写**，`[S.]` = SYN+ACK，`[.]` = 纯 ACK；这是读 tcpdump 输出必须掌握的第一个约定。
- **`length` 是应用数据长度**，不含头部；`length 0` 的包就是纯控制包（握手、纯 ACK、FIN）。
- **默认显示的是相对序号**（从 1 开始），加上 `-S` 才显示真实 32 位序号；分析重传时两者都可以，但跨抓包文件对比必须用 `-S`。

```mermaid
flowchart TD
    A["开始抓包"] --> B{"目的：确认有无流量"}
    B -->|"只想看有没有"| C["tcpdump -nn -c 20 host X<br/>快速看是否通"]
    B -->|"分析握手/挥手"| D["tcpdump -nn -S -i eth0 'tcp and host X'"]
    B -->|"看应用层内容"| E["tcpdump -nn -A -s 0 -c 50 'tcp port 80'"]
    B -->|"长时间留存"| F["tcpdump -nn -s 0 -w /tmp/cap.pcap 'host X'"]
    C --> G["结论：有无包、延迟"]
    D --> H["结论：SYN/SYN-ACK/ACK 是否正常、序号窗口"]
    E --> I["结论：请求响应内容、状态码"]
    F --> J["离线 tcpdump -r 或 Wireshark 分析"]
```

图解说明：

- 抓包前**先想清楚要回答什么问题**，否则在流量大的机器上会淹没在输出里。
- 「存成 pcap 再分析」是正解：现场只需保证抓到完整数据（`-s 0`），分析时可以用更宽松的过滤条件反复筛。
- `-c 20` 之类的限制在不确定流量大小的场景下能救命，避免 Ctrl+C 之前刷了几万行。

## 一个完整的握手排查示例

```bash
# 1. 抓握手与挥手（只看控制包，过滤掉大包数据）
tcpdump -nn -S -i eth0 -s 0 'tcp and host 180.101.46.14 and (tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0)'

# 2. 看有没有重传 / 重复 ACK（相对序号更容易读）
tcpdump -nn -i eth0 'tcp and host 180.101.46.14' | grep -i retrans

# 3. 存包事后分析
tcpdump -nn -s 0 -w /tmp/baidu.pcap 'host 180.101.46.14'
#   分析时：
tcpdump -nn -r /tmp/baidu.pcap 'tcp port 80'
tcpdump -nn -A -r /tmp/baidu.pcap 'tcp port 80 and greater 200'
```

图解说明：

- 第一条用 `tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0` 只保留握手挥手包，输出极简，非常适合确认「三次握手是否完成、四次挥手是否干净」。
- 「重传」在 tcpdump 文本输出里表现为**同一个 seq 出现两次**（抓包文件里 Wireshark 还会明确标 `[TCP Retransmission]`）。
- 存 pcap 后可以随时换过滤条件重新看，不需要重抓；`tcpdump -r` 与实时抓包用同样的 BPF 语法。

## `-i any` 的坑

```text
具体网卡（-i eth0）：          any 伪设备（-i any）：
  抓到的包有完整的             抓到的包是 Linux cooked capture（SLL）格式
  以太网帧头（含真实 MAC）      没有真实源/目的 MAC
  用 -e 能看到 MAC             用 -e 看到的是链路类型和协议号

影响：
  - 二层排查（MAC、VLAN、广播）不要用 -i any，必须指定具体网卡
  - 容器/隧道流量用 -i any 更全，能看到 veth、docker0、br-xxx
  - 用 Wireshark 打开 -i any 的 pcap 时，「链路层」那一栏内容会是 SLL 而不是 Ethernet II
```

图解说明：

- `-i any` 的价值是**不漏接口**：容器网络、VPN 隧道、多网卡机器上，很容易只抓了 eth0 却漏了流量实际走的接口。
- 但 `-i any` 不能替代具体网卡：需要 MAC 或 VLAN 信息时必须指定物理接口。
- 先用 `ip link` 或 `ip route get <目标IP>` 确认**出口网卡**，再决定抓哪个接口，这一步比乱用 `any` 更高效。

### 常见误区

- **「tcpdump 能改包」**：不能，它是只读抓包工具。
- **「不加 -nn 也能看」**：能看，但域名和端口名解析会让输出变得不稳定（DNS 变化、解析失败），排障时应加 `-nn`。
- **「抓不到包就是网络不通」**：先确认网卡选对（`ip route get`）、权限够（`sudo`）、过滤条件没写错（先去掉过滤试一次）。
- **「-s 0 可以省略」**：现代版本默认抓取长度已足够大，但老环境或部分发行版默认值较小，稳妥起见显式写上。
- **「在服务端抓到的包就代表客户端发了」**：服务端抓包受内核影响，可能已经丢弃了非法包；要判断「客户端到底发没发」必须在**客户端**抓。

## 相关笔记

- [exec 建立连接](exec-establish-connection.md)
- [tcp - udp](tcp-vs-udp.md)
- [tcp keep-alive](tcp-keep-alive.md)
- [tcp rtt 往返时延](tcp-rtt.md)
- [tcp报文时间戳](tcp-packet-timestamp.md)
- [tcp握手/分手](tcp-handshake-and-teardown.md)
- [TCP流量控制](tcp-flow-control.md)
- [链路层](link-layer.md)
