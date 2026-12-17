---
title: exec 建立连接
notebook: 专业知识
section: 计算机网络
source: OneNote 本地全文索引导出
---

# exec 建立连接

> **一句话**：`exec 8<> /dev/tcp/host/port` 是 bash 的「网络重定向」——不借助 curl/nc，直接让一个文件描述符连上远端 TCP 端口，之后写 fd 就是发数据、读 fd 就是收数据，是排障和写小脚本的瑞士军刀。

## 原笔记里的四行

```bash
exec 8<> /dev/tcp/www.baidu.com/80

echo -e "GET / HTTP/1.0\n" >& 8

cat <& 8

exec 8<& -
```

## 逐行拆解

```text
exec 8<> /dev/tcp/www.baidu.com/80
 │    │ │  └─ 特殊路径：/dev/tcp/<主机>/<端口>，bash 内建的网络伪设备
 │    │ └──── < 表示可读、> 表示可写，<> 合起来就是「读写双向」
 │    └────── 文件描述符编号，8 是习惯值（0/1/2 已被占用）
 └─────────── exec 表示「在当前 shell 里执行」，这样 fd 会留在当前 shell 有效
             （如果写成 `bash -c 'exec 8<> ...'`，fd 只在那个子 shell 里存在）

echo -e "GET / HTTP/1.0\n" >& 8
              └─ -e 让 echo 解释 \n 换行；HTTP/1.0 不强制要求 Host 头
                          └─ >& 8 把标准输出重定向到 fd 8（= 往 socket 写）

cat <& 8
      └─ <& 8 把 fd 8 接到 cat 的标准输入（= 从 socket 读，直到 EOF/连接关闭）

exec 8<& -
       └─ 关闭 fd 8 的读端；严格来说写端也要关：exec 8>&-
```

图解说明：

- **`/dev/tcp/host/port` 不是真实文件**，是 bash 在编译时启用网络重定向后提供的伪设备；`ls /dev/tcp` 会报错，但重定向时可用。
- **`exec` 是关键**：不带 `exec` 的话重定向只作用于那一条命令，fd 用完就没了；带 `exec` 才能把 fd 留在当前 shell 供后续命令反复使用。
- **`exec 8<& -` 关闭的是读方向**。因为是 `<>` 打开的双向 fd，完整关闭应同时 `exec 8>&-`（写端）和 `exec 8<&-`（读端），否则可能对端收不到 FIN、连接挂住。

```mermaid
sequenceDiagram
    participant Sh as 当前 shell
    participant FD as fd 8
    participant K as 内核 TCP
    participant S as www.baidu.com:80
    Sh->>K: exec 8<> /dev/tcp/... （触发 socket()+connect()）
    K->>S: SYN
    S->>K: SYN+ACK
    K->>S: ACK
    K-->>Sh: fd 8 就绪（ESTABLISHED）
    Sh->>FD: echo "GET / HTTP/1.0\r\n" >& 8
    FD->>S: 应用数据
    S->>FD: HTTP/1.0 200 OK + 响应体
    Sh->>FD: cat <& 8
    FD-->>Sh: 读出响应直到连接关闭
    Sh->>K: exec 8<&- ; exec 8>&- （close → FIN）
    K->>S: FIN
```

图解说明：

- `exec 8<> ...` 这一行会**阻塞直到三次握手完成**（或失败），所以它本质是 `connect()` 的脚本版。
- `cat <& 8` 读到 EOF（对端关闭）才返回，这也是为什么 HTTP/1.0（响应完就断连）配 `cat` 特别合适。
- 关闭 fd 才会发 FIN；忘记关闭会让连接一直挂着，`ss -tn` 里能看到一堆 CLOSE_WAIT。

## 一个更完整的写法

```bash
# 完整关闭读写两端 + 超时保护
exec 8<>/dev/tcp/www.baidu.com/80 || { echo "connect failed"; exit 1; }

printf 'GET / HTTP/1.0\r\nHost: www.baidu.com\r\nConnection: close\r\n\r\n' >& 8

# 读取响应（服务器发完会关闭连接，cat 读到 EOF 退出）
timeout 10 cat <& 8

exec 8<&-
exec 8>&-
```

图解说明：

- HTTP 报文行尾必须是 **CRLF（`\r\n`）**，不是 `\n`；`printf` 比 `echo -e` 更可控，能明确写出 `\r\n`。
- `Connection: close` 明确要求服务端发完就断连，`cat` 才能读到 EOF 返回；否则 HTTP/1.1 默认长连接，`cat` 会一直等。
- 用 `timeout 10 cat` 包一层，避免对端不发数据时脚本永远卡住——这是实际写脚本时最容易忘的一条。

### 为什么原笔记用 HTTP/1.0

| 版本 | 是否强制 Host 头 | 默认连接 | 对本技巧的影响 |
|---|---|---|---|
| HTTP/1.0 | 不强制 | 响应后关闭 | `cat` 能自然读到 EOF |
| HTTP/1.1 | **强制**（缺 Host 返回 400） | 默认 Keep-Alive | `cat` 会一直等，需 `Connection: close` |

图解说明：

- 现在几乎所有服务器都支持 HTTP/1.0，但会返回 301/302 跳 HTTPS，所以原笔记的写法在今天多半只能看到「301 Moved Permanently」这类响应头。
- 想拿真实内容就该用 HTTP/1.1 + `Host` 头 + `Connection: close`。
- 如果目标站点只开 443（HTTP/2 + TLS），纯 `/dev/tcp` 拿不到明文 HTTP，需要用 `openssl s_client` 或 curl。

## /dev/udp 与其他用法

```text
/dev/tcp/<host>/<port>   —— TCP，流式，可读写
/dev/udp/<host>/<port>   —— UDP，报文式，可读写（不保证送达、不保证连接）

常见组合：
  # 快速探测端口是否开放（TCP）
  (exec 3<>/dev/tcp/1.2.3.4/8080) 2>/dev/null && echo OPEN || echo CLOSED

  # 一行版端口扫描
  for p in 22 80 443 3306; do
    (exec 3<>/dev/tcp/127.0.0.1/$p) 2>/dev/null && echo "$p open" || echo "$p closed"
    exec 3<&- 2>/dev/null; exec 3>&- 2>/dev/null
  done

  # 把整个 shell 的输出接到远端
  exec 3<>/dev/tcp/1.2.3.4/9999
  echo "hello" >&3
  exec 3<&-; exec 3>&-
```

图解说明：

- 端口探测的原理是 `connect()` 成功与否：TCP 端口没人监听时内核回 RST，`connect` 立刻失败；被防火墙 DROP 时会**一直卡到超时**，所以务必加 `timeout`。
- `( ... ) 2>/dev/null` 用子 shell 是为了不让 fd 污染当前 shell，同时屏蔽 bash 的错误输出。
- `/dev/udp` **不做三次握手**，所以用它探测端口没有意义（永远「成功」），只能用于实际收发。

```mermaid
flowchart TD
    A["exec N<>/dev/tcp/host/port"] --> B{DNS 解析成功?}
    B -->|否| C["报错：Temporary failure in name resolution"]
    B -->|是| D{端口有监听?}
    D -->|是| E["fd N 可读写<br/>ESTABLISHED"]
    D -->|拒绝| F["connect 立即失败<br/>Connection refused"]
    D -->|被防火墙 DROP| G["一直阻塞到超时"]
    E --> H["读写 fd N = 收发数据"]
    H --> I["exec N<&- ; exec N>&-<br/>发 FIN 关闭"]
```

图解说明：

- 三个失败模式要分清：**DNS 失败**（域名问题）、**Connection refused**（RST，没人监听）、**超时**（被丢弃或路由不可达）。
- `exec 8<>/dev/tcp/...` 在失败时会返回非 0 并打印错误，所以脚本里必须 `|| exit 1`。
- 排障时先 `getent hosts www.baidu.com` 或 `dig +short` 确认 DNS，再判断是端口问题还是网络问题。

## 注意事项与限制

```text
1. 只有 bash 支持
   /dev/tcp、/dev/udp 是 bash 扩展；sh / dash / POSIX sh 没有
   → 脚本第一行必须是 #!/bin/bash，且该 bash 编译时启用了网络重定向

2. 不做 TLS
   只能发明文协议（HTTP、FTP、SMTP、Redis 等），HTTPS 需要 openssl s_client

3. 不支持超时
   exec 重定向没有内置超时，全靠外部 timeout 或 read -t

4. 没有连接复用/并发
   一个 fd 一条连接；要多条连接就开多个 fd（8、9、10…）

5. 读阻塞
   cat <& 8 会一直阻塞直到 EOF；对端不关连接就得用 read -t 或 timeout

6. 部分容器/精简环境不可用
   极少数精简 bash 构建移除了 net redirections；可用 nc / socat 替代
```

图解说明：

- 「只用 bash」这一条限制最实际：Debian/Ubuntu 的 `/bin/sh` 是 dash，写 `sh script.sh` 时 `/dev/tcp` 会直接报「No such file or directory」。
- 没有超时是最大的坑：`exec 8<>/dev/tcp/1.2.3.4/9999` 遇到被 DROP 的端口能卡几分钟，脚本里必须包 `timeout 5 bash -c '...'`。
- 需要 TLS、HTTP 细节、并发、重试、Cookie 时，别硬写 `/dev/tcp`，直接用 curl；这个技巧的定位是**快速验证和应急排障**。

### 相关命令对照

| 目的 | /dev/tcp 写法 | 常规工具 |
|---|---|---|
| 探测端口 | `(exec 3<>/dev/tcp/h/p) 2>/dev/null` | `nc -zv h p` |
| 发一行请求 | `echo "..." >& 8` | `curl -d` |
| 读响应 | `cat <& 8` | `curl -v` |
| 交互式会话 | `exec 3<>/dev/tcp/h/p; cat <&3 & cat >&3` | `nc h p` / `socat - TCP:h:p` |
| TLS 站点 | 不支持 | `openssl s_client -connect h:443` |

图解说明：

- 表格的用意是「**什么时候该用哪个**」：`/dev/tcp` 胜在零依赖（纯 bash 镜像里也能用），`nc`/`socat` 胜在功能完整。
- 交互式会话（一边读一边写）用 `/dev/tcp` 需要把 `cat <&3` 放后台，句式别扭，实际还是 `nc`/`socat` 好用。
- 容器里没有 curl/nc 但有 bash 时，`/dev/tcp` 是唯一选择——这就是它值得学的理由。

## 相关笔记

- [tcp - udp](tcp-vs-udp.md)
- [tcp keep-alive](tcp-keep-alive.md)
- [tcp rtt 往返时延](tcp-rtt.md)
- [tcpdump -i any host 180.101.46.14](tcpdump-capture-host.md)
- [tcp报文时间戳](tcp-packet-timestamp.md)
- [tcp握手/分手](tcp-handshake-and-teardown.md)
- [计算机网络分层](computer-network-layering.md)
