---
title: Niginx 性能调优
notebook: 专业技能
section: Nginx
source: OneNote 本地全文索引导出
---

# Niginx 性能调优

> **一句话**：Nginx 调优不是「抄一份万能配置」，而是「压测定基线 → 定位瓶颈层 → 单点改一类参数 → 再压测对比」的闭环。

## 一、背景与调优思路

Nginx 以事件驱动、非阻塞 I/O 的架构著称，单机轻松支撑数万并发连接。但"天生高性能"不代表"随便配都能跑满"，默认配置是面向通用场景的保守值，真实业务下往往存在明显浪费。

调优前应先建立**基线**和**瓶颈判断**：

```bash
# 查看 CPU 核数
nproc
grep ^processor /proc/cpuinfo | wc -l

# 查看当前连接数与状态分布
ss -s
ss -tan | awk 'NR>1{print $1}' | sort | uniq -c

# 实时观察进程与 CPU
top        # 按 1 可展开查看每个核的使用率

# 压测（常见工具）
ab -n 100000 -c 1000 http://127.0.0.1/
wrk -t 8 -c 1000 -d 30s http://127.0.0.1/
```

通用原则：

1. **先定位瓶颈再改参数**：CPU 打满、内存不足、磁盘 I/O 阻塞、网卡带宽打满、后端慢，调优方向完全不同。
2. **一次只改一类参数**，改完压测对比，避免多变量叠加导致无法归因。
3. **不要照抄"万能配置"**：下列参数值是常见参考值，必须结合机器规格与业务特征调整。
4. **注意版本差异**：部分指令随版本变化，配置上线前用 `nginx -t` 验证。

### 调优维度全景

```mermaid
mindmap
  root((Nginx 性能调优))
    进程与事件模型
      worker_processes
      worker_cpu_affinity
      use epoll
      worker_connections
      multi_accept
      worker_rlimit_nofile
    传输效率
      sendfile
      tcp_nopush
      tcp_nodelay
      gzip
      open_file_cache
    连接与资源保护
      keepalive_timeout
      client_*_timeout
      client_max_body_size
      reset_timedout_connection
      server_tokens
    后端对接
      fastcgi_* 缓冲与超时
      proxy_* 缓冲与超时
      fastcgi_cache
      proxy_cache
    客户端缓存与安全
      expires
      防盗链 valid_referers
    操作系统层
      ulimit -n / limits.conf
      LimitNOFILE
      sysctl 内核参数
```

图解说明：

- 六个分支就是本篇的六个层次，**由近及远**：越靠上越贴近 Nginx 自身，越靠下越依赖操作系统与硬件。
- 调优必须先判断瓶颈落在哪一枝：CPU 打满看「传输效率 / gzip」，连接数上不去看「进程与事件模型 + 操作系统层」，502/504 看「后端对接」。
- 同一层的参数往往互相牵制（`worker_connections` 受 `worker_rlimit_nofile` 与 `ulimit -n` 制约），改一处要回头看同层其他项。

### 调优闭环

```mermaid
flowchart LR
    A[现状] --> B[压测定基线<br/>ab / wrk 记录 QPS 与 RT]
    B --> C{瓶颈在哪一层?}
    C -->|CPU 满| D[进程/传输效率]
    C -->|连接数上不去| E[文件描述符/内核参数]
    C -->|RT 高 后端慢| F[fastcgi_*/proxy_* 与缓存]
    C -->|带宽满| G[gzip / expires / sendfile]
    D --> H[一次只改一类参数]
    E --> H
    F --> H
    G --> H
    H --> I[nginx -t 校验]
    I --> J[重新压测对比]
    J --> K{有提升?}
    K -->|是| L[保留 记录变更]
    K -->|否| M[回滚 换方向]
    L --> C
    M --> C
```

图解说明：

- 整个流程的入口是**基线**：没有基线就没有「提升」的定义，改完只能靠感觉。
- 「一次只改一类参数」是归因的前提；同时改 5 个参数，就算变快也不知道是哪个起的作用。
- 「回滚」和「记录变更」同样重要——生产环境的每次调参都应该可回退。

## 二、Nginx 运行工作进程数量

`worker_processes` 决定启动多少个 worker 进程。常见做法是设置为 CPU 核数或核数 × 2。可以用 `top` 后按 `1` 看出核数，也可以直接查看 `/proc/cpuinfo`：

```bash
grep ^processor /proc/cpuinfo | wc -l
```

修改配置：

```bash
[root@lx~]# vi /usr/local/nginx1.10/conf/nginx.conf
```

```nginx
worker_processes 4;
```

重载并验证：

```bash
[root@lx~]# /usr/local/nginx1.10/sbin/nginx -s reload
[root@lx~]# ps -aux | grep nginx | grep -v grep
root  9834  0.0 0.0 47556 1948 ?  Ss 22:36 0:00 nginx: master process nginx
www  10135  0.0 0.0 50088 2004 ?  S  22:58 0:00 nginx: worker process
www  10136  0.0 0.0 50088 2004 ?  S  22:58 0:00 nginx: worker process
www  10137  0.0 0.0 50088 2004 ?  S  22:58 0:00 nginx: worker process
www  10138  0.0 0.0 50088 2004 ?  S  22:58 0:00 nginx: worker process
```

说明：`worker_processes` 设为 `auto` 时会自动按 CPU 核数创建 worker，这是较新的版本中推荐的写法。worker 数量超过核数通常不会更快，反而增加上下文切换开销。

## 三、CPU 亲和力（worker_cpu_affinity）

默认情况下，操作系统会把 worker 进程调度到任意 CPU 上，进程可能在核之间迁移，造成缓存失效。`worker_cpu_affinity` 可以把 worker 绑定到指定 CPU，减少切换开销。

4 核配置：

```nginx
worker_processes 4;
worker_cpu_affinity 0001 0010 0100 1000;
```

8 核配置：

```nginx
worker_processes 8;
worker_cpu_affinity 00000001 00000010 00000100 00001000 00010000 00100000 01000000 10000000;
```

原笔记的经验是：`worker_processes` 最多开启 8 个，8 个以上性能提升不会再明显，稳定性反而变差，所以 8 个进程够用。这一经验与"worker 数等于核数"的原则一致——真正决定上限的是核数，不是进程数。

> 注意：现代 Nginx（1.9.10 及以后）提供了 `worker_cpu_affinity auto;`，可以自动按核数绑定，优先考虑使用。绑定 CPU 后要留意是否还有网卡多队列（RSS）、中断绑核等其他需要一起规划的环节，绑定不当可能适得其反。

### 绑核与不绑核的差别

```text
不绑核（默认，OS 自由调度）
  时间轴 ──▶
  CPU0: [w1]      [w3]   [w1][w2]
  CPU1:    [w2] [w1]        [w3]
  CPU2: [w3]      [w2]
  CPU3:    [w1][w3]   [w2]
  → worker 在核之间来回迁移，L1/L2 缓存频繁失效，进程被抢占时还有上下文切换

绑核（worker_cpu_affinity 0001 0010 0100 1000）
  CPU0: [w1][w1][w1][w1][w1][w1]      ← 掩码 0001 = 只允许跑在 0 号核
  CPU1: [w2][w2][w2][w2][w2][w2]      ← 掩码 0010 = 只允许跑在 1 号核
  CPU2: [w3][w3][w3][w3][w3][w3]      ← 掩码 0100 = 只允许跑在 2 号核
  CPU3: [w4][w4][w4][w4][w4][w4]      ← 掩码 1000 = 只允许跑在 3 号核
  → 每个 worker 独占一个核，缓存常驻、无迁移、无抢占
```

图解说明：

- 掩码从右往左数第 N 位为 1，表示「允许跑在第 N-1 号核上」；`0001` 即只允许 0 号核，位数要等于核数。
- 绑核的收益来自「缓存局部性」与「零抢占」，在 worker 数 = 核数时收益最明显；worker 数超过核数时绑核反而会互相抢核。
- 绑核后要考虑网卡中断与多队列（RSS）的落点：如果所有软中断都落在 CPU0，它会与 worker1 抢同一个核，此时应把中断也分散到各核。

## 四、最大打开文件数

```nginx
worker_rlimit_nofile 65535;
```

这个指令限定单个 nginx 进程可以打开的最大文件描述符数。理论值应该是系统最大打开文件数（`ulimit -n`）除以 worker 进程数，但由于 Nginx 分配请求并不均匀，所以最好直接与 `ulimit -n` 保持一致。

**只改 Nginx 是不够的**，系统层面的限制必须同步放开。文件资源限制可以在 `/etc/security/limits.conf` 中设置，针对 root / 具体用户或用 `*` 代表所有用户：

```text
*   soft nofile   65535
*   hard nofile   65535
```

修改后需要用户重新登录才生效，用 `ulimit -n` 验证。

> 补充：部分新版本系统还需检查 `/etc/systemd/system/nginx.service` 中的 `LimitNOFILE`，用 systemd 启动的服务不受 `limits.conf` 影响。

## 五、事件处理模型

```nginx
events {
    use epoll;
    worker_connections 65535;
    multi_accept on;
}
```

- `use epoll`：Nginx 采用 epoll 事件模型，处理效率高。epoll 是 Linux 上的高效多路复用机制；其他平台对应 `kqueue`（BSD/macOS）。该指令通常不必显式指定，Nginx 会自动选择当前平台最优的模型。
- `worker_connections`（原文写作 work_connections）：单个 worker 进程允许的最大客户端连接数，这个数值一般根据服务器性能和内存来制定，理论最大并发 = worker 进程数 × `worker_connections`。
- 实际我们填入一个 65535，足够了，这些都算并发值，一个网站的并发达到这么大的数量，也算一个大站了。实际还要受 `worker_rlimit_nofile` 和系统 `ulimit -n` 制约：单进程连接数不可能超过它能打开的文件描述符上限。

关于 `multi_accept`，原笔记的解释是：告诉 Nginx 收到一个新连接通知后接受尽可能多的连接，默认为 off（以具体版本为准）。开启后，多个 worker 按**串行**方式处理连接，也就是一个连接只有一个 worker 被唤醒，其他的处于休眠状态；关闭后，多个 worker 按**并行**方式处理连接，也就是一个连接会唤醒所有的 worker，直到连接分配完毕，没有取得连接的继续休眠。当服务器连接数不多时，开启这个参数会让负载有一定降低；但当吞吐量很大时，为了效率，可以关闭这个参数。

### 连接数到底能开多大（三个上限取最小）

```mermaid
flowchart TD
    A[客户端发起连接] --> B[内核接受 连接进入 accept 队列]
    B --> C[worker 从队列取走连接<br/>占用 1 个文件描述符]
    C --> D{worker_connections<br/>单 worker 连接数上限}
    D -->|已达上限| X1[新连接被丢弃/拒绝]
    D -->|未达| E{worker_rlimit_nofile<br/>单进程 fd 上限}
    E -->|已达| X2[报 too many open files]
    E -->|未达| F{系统 ulimit -n /<br/>fs.file-max / LimitNOFILE}
    F -->|已达| X2
    F -->|未达| G{反向代理场景?}
    G -->|是| H[还要再占 1 个 fd<br/>连接上游后端]
    G -->|否| I[连接建立 正常处理]
    H --> J{后端连接池/上游上限}
    J -->|可达| I
    J -->|不可达| X3[502/504]
```

图解说明：

- 真正生效的是**木桶最短的那块板**：`worker_connections`、`worker_rlimit_nofile`、系统 `ulimit -n` / `fs.file-max` / systemd `LimitNOFILE` 取最小值。
- 理论并发 ≈ `worker_processes × worker_connections`，但这只是「不报错」的上限，实际还受内存、网卡、后端处理能力约束。
- **反向代理要乘 2**：一个客户端请求同时占用「下游连接 + 上游连接」两个描述符，所以纯代理场景下可用连接数大约打对折。
- 出现 `too many open files` 时，三处都要查（见第十四节第 2 条），只改 Nginx 配置通常不生效。

```text
一个 worker 进程持有的文件描述符（示意）

  fd 0   stdin
  fd 1   stdout
  fd 2   stderr
  fd 3   监听 socket（listen 80）
  fd 4   监听 socket（listen 443）
  fd 5   客户端 A 的连接 ──┐
  fd 6   客户端 B 的连接   │ 下游：worker_connections 主要数的是这些
  fd 7   客户端 C 的连接 ──┘
  fd 8   到后端 1 的连接   ─┐
  fd 9   到后端 2 的连接    │ 上游：反向代理时额外消耗
  fd 10  日志文件 access.log
  fd 11  日志文件 error.log
  fd 12  open_file_cache 缓存的静态文件句柄
  ...
  → 全部加起来不能超过 worker_rlimit_nofile 与 ulimit -n
```

图解说明：

- 文件描述符是**进程级**的共享资源池：监听套接字、客户端连接、后端连接、日志、缓存文件句柄全部从同一个池里取。
- 很多人把 `worker_connections 65535` 理解成「能接 65535 个客户端」，忽略了日志文件和 `open_file_cache` 也占 fd，实际可用值要打折。
- `open_file_cache max=N` 的 N 也要计入 fd 预算——它缓存的正是已经打开的文件句柄。

## 六、开启高效传输模式

```nginx
http {
    include       mime.types;
    default_type  application/octet-stream;
    ……
    sendfile      on;
    tcp_nopush    on;
    ……
}
```

- `include mime.types`：媒体类型（Content-Type）映射表，`include` 只是一个在当前文件中包含另一个文件内容的指令。
- `default_type application/octet-stream`：默认媒体类型，足够用。
- `sendfile on`：开启高效文件传输模式。`sendfile` 指令指定 Nginx 是否调用 `sendfile` 函数来输出文件。对于普通应用设为 `on`；如果用来进行下载等磁盘 I/O 重负载应用，可设置为 `off`，以平衡磁盘与网络 I/O 处理速度，降低系统负载。注意：如果图片显示不正常，把这个改成 `off`。
- `tcp_nopush on`：必须在 `sendfile` 开启模式下才有效，用于防止网络阻塞，积极地减少网络报文段的数量（将响应头和正文的开始部分一起发送，而不是一个接一个地发送）。

`sendfile` 的原理是让内核直接把文件内容从页缓存拷贝到网卡缓冲区，省去用户态与内核态之间的数据拷贝和上下文切换，因此对静态文件服务提升非常明显。

```text
sendfile off（传统路径）—— 4 次上下文切换，2~4 次拷贝

  磁盘 ──read()──▶ [内核页缓存] ──copy_to_user──▶ [用户态缓冲]
                                                    │ write()
                                                    ▼
  网卡 ◀──copy_from_user── [内核 socket 缓冲] ◀──────┘

sendfile on（零拷贝）—— 数据不回用户态

  磁盘 ──▶ [内核页缓存] ══sendfile()══▶ [内核 socket 缓冲] ──▶ 网卡
                 ↑ 只有一次系统调用，文件内容从未进入用户态
```

图解说明：

- 传统路径要 `read` 一次、`write` 一次，每次都发生「用户态 ↔ 内核态」切换，数据在用户态缓冲里中转一遍。
- `sendfile` 把两次系统调用合成一次，数据全程留在内核，CPU 拷贝次数与上下文切换次数都明显下降。
- 前提是**响应体直接来自磁盘文件**；一旦启用 gzip、SSI 等会修改响应体的过滤器，数据必须回到用户态加工，零拷贝路径被打断。
- 图片显示异常时把它改成 `off`，正是在排除「零拷贝 + 文件系统/网卡 offload」组合带来的兼容问题。

## 七、连接超时时间

主要目的是保护服务器资源（CPU、内存），控制连接数，因为建立连接也是需要消耗资源的。

```nginx
keepalive_timeout 60;
tcp_nodelay on;

client_header_buffer_size 4k;

open_file_cache max=102400 inactive=20s;
open_file_cache_valid 30s;
open_file_cache_min_uses 1;

client_header_timeout 15;
client_body_timeout   15;
reset_timedout_connection on;
send_timeout 15;

server_tokens off;
```

- `keepalive_timeout`：客户端连接保持会话的超时时间，超过这个时间，服务器断开这个连接。
- `tcp_nodelay`：也是防止网络阻塞，不过要包含在 keepalive 参数下才有效（对长连接上的小响应及时发送，避免 Nagle 算法引入延迟）。
- `client_header_buffer_size 4k`：客户端请求头部的缓冲区大小。可以根据系统分页大小来设置，一般一个请求头的大小不会超过 1k，但由于系统分页通常大于 1k，所以这里设置为分页大小。分页大小可以用命令 `getconf PAGESIZE` 取得。
- `open_file_cache max=102400 inactive=20s`：为打开的文件指定缓存，默认未启用。`max` 指定缓存数量，建议与打开文件数一致；`inactive` 指经过多长时间文件没被请求后删除缓存。
- `open_file_cache_valid 30s`：多长时间检查一次缓存的有效信息。
- `open_file_cache_min_uses 1`：`open_file_cache` 指令中 `inactive` 参数时间内文件的最少使用次数，如果超过这个数字，文件描述符一直是在缓存中打开的；如上例，如果有一个文件在 `inactive` 时间内一次都没被使用，它将被移除。
- `client_header_timeout`：设置请求头的超时时间。可以设置低些，如果超过这个时间没有发送任何数据，Nginx 将返回 `request time out` 的错误。
- `client_body_timeout`：设置请求体的超时时间。同样可以设置低些，超过这个时间没有发送任何数据，错误提示与上面一样。
- `reset_timedout_connection`（原笔记写作 `reset_timeout_connection`）：告诉 Nginx 关闭不响应的客户端连接，这将会释放那个客户端所占有的内存空间。
- `send_timeout`：响应客户端超时时间，这个超时时间仅限于**两个活动之间**的时间，如果超过这个时间客户端没有任何活动，Nginx 关闭连接。
- `server_tokens`：并不会让 Nginx 执行得更快，但它可以关闭错误页面中的 Nginx 版本数字，对安全性有好处。

上传文件大小限制：

```nginx
client_max_body_size 10m;
```

超过该值时 Nginx 会直接返回 413 Request Entity Too Large。默认值较小（通常为 1m，以具体版本为准），需要上传大文件的站点必须显式调大。

### 各个 timeout 分别管哪一段

```text
客户端                                                            Nginx
  │                                                                │
  ├── TCP 三次握手 ───────────────────────────────────────────────▶│
  │        ↑ connect 阶段（内核层面，不是 proxy_connect_timeout）   │
  │                                                                │
  ├── 发送请求头 ──────────────── client_header_timeout ──────────▶│  超过没发完 → 408
  ├── 发送请求体 ──────────────── client_body_timeout ────────────▶│  超过没发完 → 408
  │                                                                │
  │                              ┌── 等待/返回数据，间隔不能超过 ────┐
  │◀─────────────────────────────┤   send_timeout（两次写之间）     │
  │                              └─────────────────────────────────┘
  │                                                                │
  │        ║  keepalive：空闲超过 keepalive_timeout 就关连接 ║
  │◀───────╨────────────────────────────────────────────────╨──────│
  │                                                                │
  └─ 任何阶段超过阈值且 reset_timedout_connection on → 直接 RST 释放内存

  反向代理时，Nginx 侧还有一组对应的超时：
    proxy_connect_timeout   —— 与后端建连
    proxy_send_timeout      —— 向后端写，两次写之间
    proxy_read_timeout      —— 从后端读，两次读之间
```

图解说明：

- 注意 `client_header_timeout` / `client_body_timeout` 是「**等客户端**把数据发完」的时间，属于防慢速攻击（Slowloris）的前沿。
- `send_timeout` 与 `proxy_read_timeout` 的语义都不是「总时长上限」，而是「**两次操作之间的最长间隔**」——只要有数据持续流动就不算超时。
- 这正是把超时设成 1 秒会误杀慢接口的原因：一个需要 3 秒、中间不吐任何数据的报表接口，会被 read_timeout 掐断。
- `reset_timedout_connection on` 决定超时后是正常四次挥手还是直接 RST，后者能更快释放内核与 Nginx 侧资源。

## 八、FastCGI 调优

```nginx
fastcgi_connect_timeout 600;
fastcgi_send_timeout    600;
fastcgi_read_timeout    600;

fastcgi_buffer_size 64k;
fastcgi_buffers 4 64k;
fastcgi_busy_buffers_size 128k;
fastcgi_temp_file_write_size 128k;

fastcgi_temp_path /usr/local/nginx1.10/nginx_tmp;
fastcgi_intercept_errors on;
```

- `fastcgi_connect_timeout 600`：指定连接到后端 FastCGI 的超时时间。
- `fastcgi_send_timeout 600`：向 FastCGI 传送请求的超时时间。
- `fastcgi_read_timeout 600`：指定接收 FastCGI 应答的超时时间。
- `fastcgi_buffer_size 64k`：指定读取 FastCGI 应答第一部分（响应头）需要多大的缓冲区。默认值与 `fastcgi_buffers` 指令中的每块大小相关，可以将这个值设置得更小。
- `fastcgi_buffers 4 64k`：指定本地需要用多少和多大的缓冲区来缓冲 FastCGI 的应答。如果一个 PHP 脚本所产生的页面大小为 256KB，那么会分配 4 个 64KB 的缓冲区来缓存；如果页面大小大于 256KB，那么大于 256KB 的部分会缓存到 `fastcgi_temp_path` 指定的路径中。但这并不是好方法，因为内存中的数据处理速度要快于磁盘。一般这个值应取站点中 PHP 脚本所产生页面大小的中间值，例如大部分页面为 256KB，可以设置为 `8 32k` 或 `4 64k`。
- `fastcgi_busy_buffers_size 128k`：建议设置为 `fastcgi_buffers` 的两倍，是繁忙时候的 buffer。
- `fastcgi_temp_file_write_size 128k`：写入 `fastcgi_temp_path` 时将使用多大的数据块，默认值是 `fastcgi_buffers` 的两倍；该数值设置过小时，负载上来可能报 502 Bad Gateway。
- `fastcgi_temp_path`：缓存临时目录。
- `fastcgi_intercept_errors on`：指定是否传递 4xx 和 5xx 错误信息到客户端，或者允许 Nginx 使用 `error_page` 处理错误信息。注：静态文件不存在会返回 404 页面，但 PHP 页面则可能返回空白页。
- `fastcgi_pass`：指定 FastCGI 服务器监听端口与地址，可以是本机或者其它。

### FastCGI 缓存

```nginx
fastcgi_cache_path /usr/local/nginx1.10/fastcgi_cache levels=1:2 keys_zone=cache_fastcgi:128m inactive=1d max_size=10g;
fastcgi_cache cache_fastcgi;
fastcgi_cache_valid 200 302 1h;
fastcgi_cache_valid 301 1d;
fastcgi_cache_valid any 1m;
fastcgi_cache_min_uses 1;
fastcgi_cache_key http://$host$request_uri;
```

- `fastcgi_cache_path`：FastCGI 缓存目录。可以设置目录层级，比如 `1:2` 会生成 16 × 256 个子目录；`cache_fastcgi` 是这个缓存空间的名字；`128m` 是用多少内存（热门内容直接放内存，提高访问速度）；`inactive` 表示默认失效时间，如果缓存数据在失效时间内没有被访问，将被删除；`max_size` 表示最多用多少硬盘空间。
- `fastcgi_cache cache_fastcgi`：开启 FastCGI 缓存并为其指定一个名称。开启缓存非常有用，可以有效降低 CPU 负载，并且防止 502 错误发生。名称要与 `fastcgi_cache_path` 创建的缓存区名称一致。
- `fastcgi_cache_valid 200 302 1h`：指定应答代码的缓存时间，上例表示将 200 和 302 应答缓存一小时，要和 `fastcgi_cache` 配合使用。
- `fastcgi_cache_valid 301 1d`：将 301 应答缓存一天。
- `fastcgi_cache_valid any 1m`：将其他应答缓存 1 分钟。
- `fastcgi_cache_min_uses 1`：设置经过多少次请求的相同 URL 才被缓存。
- `fastcgi_cache_key http://$host$request_uri`：设置 Web 缓存的 Key 值，Nginx 根据 Key 值做 md5 哈希存储。一般根据 `$host`（域名）、`$request_uri`（请求路径）等变量组合而成。

### 两种缓存的对比总结

- `proxy_cache` 的作用是缓存后端服务器的内容，可能是任何内容，包括静态的和动态的。
- `fastcgi_cache` 的作用是缓存 FastCGI 生成的内容，很多情况是 PHP 生成的动态内容。
- `proxy_cache` 缓存减少了 Nginx 与后端通信的次数，节省了传输时间和后端带宽。
- `fastcgi_cache` 缓存减少了 Nginx 与 PHP 通信的次数，更减轻了 PHP 和数据库（MySQL）的压力。
- Nginx 的缓存功能主要有：`proxy_cache` / `fastcgi_cache`。

> 使用缓存必须同时考虑**缓存击穿、缓存过期与更新策略**。动态内容缓存一定要把 `fastcgi_cache_key` 设计得足够精确，否则不同用户可能拿到同一个缓存副本，造成串号等严重问题。带 Cookie 或登录态的页面通常不应缓存，或在 key 中加入用户标识。

## 九、gzip 调优

使用 gzip 压缩功能，可以节约带宽、加快传输速度、有更好的体验，也节约成本，是性能优化的重点项。

Nginx 启用压缩功能需要 `ngx_http_gzip_module` 模块，Apache 使用的是 `mod_deflate`。

一般需要压缩的内容有：文本、js、html、css；对于图片、视频、flash 等不压缩（它们本身已是压缩格式，再压几乎无收益）。同时也要注意，使用 gzip 是需要消耗 CPU 的！

```nginx
gzip on;
gzip_min_length 2k;
gzip_buffers   4 32k;
gzip_http_version 1.1;
gzip_comp_level 6;
gzip_types text/plain text/css text/javascript application/json application/javascript application/x-javascript application/xml;
gzip_vary on;
gzip_proxied any;
```

- `gzip_min_length 1k`：设置允许压缩的页面最小字节数，页面字节数从响应头的 `Content-Length` 中获取，默认值是 0（不管页面多大都压缩）。建议设置成大于 1K，如果小于 1K 可能会越压越大。
- `gzip_buffers 4 32k`：压缩缓冲区大小，表示申请 4 个单位为 32K 的内存作为压缩结果流缓存；默认值是申请与原始数据大小相同的内存空间来存储 gzip 压缩结果。
- `gzip_http_version 1.1`：压缩版本，用于设置识别 HTTP 协议版本，默认是 1.1。目前大部分浏览器已经支持 gzip 解压，使用默认即可。
- `gzip_comp_level 6`：压缩比例。1 压缩比最小、处理速度最快；9 压缩比最大、传输速度快，但处理慢，也比较消耗 CPU 资源。6 是常见的折中值。
- `gzip_types`：压缩类型，按 MIME 类型匹配进行压缩。不能用通配符 `text/*`；`text/html` 默认已经压缩（无论是否指定）；设置哪些文本文件可压缩可参考 `conf/mime.types`。默认值只有 `text/html`（即默认不对 js/css 文件压缩）。
- `gzip_vary on`：Vary header 支持，该选项可以让前端的缓存服务器缓存经过 gzip 压缩的页面，例如用 Squid 缓存经过 Nginx 压缩的数据。
- `gzip_proxied any`：对来自代理请求的响应也启用压缩（配合 `gzip_vary` 使用）。
- `gzip on;`：开启压缩功能。

> 注意事项：gzip 本身可能成为 CPU 热点，高并发场景建议用 `gzip_static` 预生成压缩文件，或把压缩下推到 CDN/网关层。另外，gzip 与 SSL 同时使用时存在 CRIME/BREACH 类风险（压缩内容中混入攻击者可控数据），对含敏感动态内容的页面应谨慎开启。

### 一个响应到底会不会被 gzip

```mermaid
flowchart TD
    A[后端/文件产出响应] --> B{gzip on?}
    B -->|off| Z[原样发送]
    B -->|on| C{响应类型在 gzip_types 中?<br/>text/html 默认已包含}
    C -->|否| Z
    C -->|是| D{Content-Length<br/>大于 gzip_min_length?}
    D -->|否| Z
    D -->|是| E{客户端 Accept-Encoding<br/>含 gzip?}
    E -->|否| Z
    E -->|是| F{请求是否来自代理?<br/>gzip_proxied}
    F -->|不允许| Z
    F -->|允许| G[按 gzip_comp_level 压缩<br/>占用 gzip_buffers]
    G --> H[gzip_vary on → 加 Vary: Accept-Encoding]
    H --> I[发送 Content-Encoding: gzip]
```

图解说明：

- 判断链上有 5 道关卡，任何一道不满足就原样发送；`gzip_min_length` 存在的意义是「太小的响应压完反而更大」。
- `gzip_vary on` 是给 CDN/代理看的：让它们知道同一 URL 有压缩与未压缩两份副本，避免把 gzip 内容发给不支持的客户端。
- `gzip_comp_level` 是 CPU 与体积的权衡：1 最快最省 CPU、9 压缩率最高最费 CPU，6 是常见折中。
- 不要压缩图片/视频等已压缩格式——收益接近零，CPU 白白消耗。

## 十、expires 缓存调优

缓存主要针对于图片、css、js 等更改机会比较少的元素使用。特别是图片，占用带宽大，完全可以设置图片在浏览器本地缓存 365d，css、js、html 可以缓存 10 来天，这样用户第一次打开加载慢一点，第二次就非常快了。缓存的时候需要把要缓存的扩展名列出来。Expires 缓存配置在 `server` 字段里面：

```nginx
location ~* \.(ico|jpe?g|gif|png|bmp|swf|flv)$ {
    expires 30d;
    #log_not_found off;
    access_log off;
}

location ~* \.(js|css)$ {
    expires 7d;
    log_not_found off;
    access_log off;
}
```

注：`log_not_found off;` 表示是否在 error_log 中记录"文件不存在"的错误，默认是开启（on）。

总结：

- `expires` 可以降低网站购买的带宽，节约成本；
- 同时提升用户访问体验；
- 减轻服务的压力，节约服务器成本，是 Web 服务非常重要的功能。

原笔记中关于"优点/缺点"的表述对应关系如下（原文顺序有错位，按语义还原）：

**expires 功能的优点**：节省带宽、提升访问体验、减轻服务端压力。

**expires 功能的缺点**：被缓存的页面或数据更新了，用户看到的可能还是旧的内容，反而影响用户体验。

**解决办法**：

1. 缩短缓存时间，例如 1 天，但不彻底，除非更新频率大于 1 天；
2. 对缓存的对象改名（文件名加版本号 / hash，如 `app.a1b2c3.js`），这是更彻底的做法。

**不希望被缓存的内容**：

- 网站流量统计工具（否则统计不准）；
- 更新频繁的文件（例如 Google 的 logo）。

## 十一、防盗链

防止别人直接从你的网站引用图片等链接，消耗你的资源和网络流量。解决办法有几种：

1. 水印、品牌宣传（你的带宽、服务器足够时）；
2. 防火墙，直接控制，前提是你知道 IP 来源；
3. 防盗链策略，下面这种方法直接给予 404 的错误提示。

```nginx
location ~* ^.+\.(jpg|gif|png|swf|flv|wma|wmv|asf|mp3|mmf|zip|rar)$ {
    valid_referers none blocked www.benet.com benet.com;
    if ($invalid_referer) {
        #return 302 http://www.benet.com/img/nolink.jpg;
        return 404;
        break;
    }
    access_log off;
}
```

`valid_referers` 参数含义：

- `none`：意思是不存在的 Referer 头（表示空的，也就是直接访问，比如直接在浏览器打开一个图片）。
- `blocked`：意为根据防火墙伪装 Referer 头，如 `Referer: XXXXXXX`。
- `server_names`：为一个或多个服务器的列表，较早的版本以后可以在名称中使用 `*` 通配符（版本细节以具体版本为准）。

也可以不返回 404，而是重定向到一张提示图（注释掉的那行 `return 302 ...`），但重定向会额外消耗流量，效果不如直接 404。

> 注意：Referer 可以被伪造，`valid_referers` 只能防君子，防不了刻意盗链的爬虫。对高价值资源应结合签名 URL（带时间戳与 token）、IP 限流或 CDN 鉴权。浏览器隐私策略与 HTTPS→HTTP 的跳转也会导致 Referer 丢失，配置 `none` 时要评估是否放行。

### 缓存与防盗链串起来看

```text
浏览器拿到一个静态资源的完整链路

  浏览器 ──GET /static/app.a1b2c3.js──▶ Nginx
     │                                    │
     │  ① 有 expires 缓存且未过期？        │  ② valid_referers 校验 Referer
     │     → 直接用本地缓存，不发请求       │     不合法 → return 404 / 302
     │                                    │
     │  ③ 命中 open_file_cache             ▼
     │     → 省掉 open()/stat() 系统调用   读取文件
     │                                    │
     │  ④ sendfile 零拷贝写出              │
     │◀── 200 + Cache-Control: max-age=… ──┘
     │
     └── ⑤ 浏览器存下副本，直到 max-age 到期才重新请求
```

图解说明：

- 收益最大的永远是第 ① 步：命中浏览器缓存时**一个字节都不用传**，所以文件名加版本号（`app.a1b2c3.js`）比缩短过期时间更彻底。
- `expires` 与 `valid_referers` 的位置都在 Nginx「读文件之前」：防盗链拦得越早，被盗链消耗的带宽越少。
- `open_file_cache` 省的是系统调用而不是网络流量，对小文件多、并发高的场景收益明显。
- 这条链路上任何一环配错，表现都是「打开慢」或「图片显示不正常」，排查时按 ①→④ 的顺序逐个排除。

## 十二、内核参数优化

### 单项说明

- `fs.file-max = 999999`：表示进程（比如一个 worker 进程）可以同时打开的最大句柄数，这个参数直接限制最大并发连接数，需根据实际情况配置。
- `net.ipv4.tcp_max_tw_buckets = 6000`：表示操作系统允许 TIME_WAIT 套接字数量的最大值，如果超过这个数字，TIME_WAIT 套接字将立刻被清除并打印警告信息。该参数默认值较大（以具体内核版本为准），过多的 TIME_WAIT 套接字会使 Web 服务器变慢。注：主动关闭连接的一端会产生 TIME_WAIT 状态的连接。
- `net.ipv4.ip_local_port_range = 1024 65000`：允许系统打开的端口范围。
- `net.ipv4.tcp_tw_recycle = 1`：启用 timewait 快速回收。
- `net.ipv4.tcp_tw_reuse = 1`：开启重用，允许将 TIME-WAIT sockets 重新用于新的 TCP 连接。这对服务器很有意义，因为服务器上总会有大量 TIME-WAIT 状态的连接。
- `net.ipv4.tcp_keepalive_time = 30`：表示当 keepalive 启用时，TCP 发送 keepalive 消息的频度，默认是 2 小时，若设置得小一些，可以更快地清理无效的连接。
- `net.ipv4.tcp_syncookies = 1`：开启 SYN Cookies，当出现 SYN 等待队列溢出时，启用 cookies 来处理。
- `net.core.somaxconn = 40960`：Web 应用中 `listen` 函数的 backlog 默认受内核参数限制。
- `net.core.somaxconn`：默认值为 128，而 Nginx 定义的 `NGX_LISTEN_BACKLOG` 默认为 511，所以有必要调整这个值。注：对于一个 TCP 连接，Server 与 Client 需要通过三次握手来建立网络连接；当三次握手成功后，端口状态由 LISTEN 转变为 ESTABLISHED，接着这条链路上就可以开始传送数据了。每一个处于监听（Listen）状态的端口都有自己的监听队列，监听队列的长度与 `somaxconn` 参数和使用该端口的程序中 `listen()` 函数有关。`somaxconn` 定义了系统中每一个端口最大的监听队列长度，这是个全局参数，默认值为 128（以具体内核版本为准），对于一个经常处理新连接的高负载 Web 服务环境来说，默认的 128 太小了，大多数环境建议增加到 1024 或者更多。大的侦听队列对防止拒绝服务（DoS）攻击也会有所帮助。
- `net.core.netdev_max_backlog = 262144`：每个网络接口接收数据包的速率比内核处理这些包的速率快时，允许送到队列的数据包的最大数目。
- `net.ipv4.tcp_max_syn_backlog = 262144`：标示 TCP 三次握手建立阶段接受 SYN 请求队列的最大长度，默认为 1024，设置得大一些可以使出现 Nginx 繁忙来不及 accept 新连接的情况时，Linux 不至于丢失客户端发起的连接请求。
- `net.ipv4.tcp_rmem = 10240 87380 12582912`：定义 TCP 接收缓存（用于 TCP 接收滑动窗口）的最小值、默认值、最大值。
- `net.ipv4.tcp_wmem = 10240 87380 12582912`：定义 TCP 发送缓存（用于 TCP 发送滑动窗口）的最小值、默认值、最大值。
- `net.core.rmem_default = 6291456`：内核套接字接收缓存区默认的大小。
- `net.core.wmem_default = 6291456`：内核套接字发送缓存区默认的大小。
- `net.core.rmem_max = 12582912`：内核套接字接收缓存区的最大大小。
- `net.core.wmem_max = 12582912`：内核套接字发送缓存区的最大大小。
- `net.ipv4.tcp_syncookies = 1`：该参数与性能无关，用于解决 TCP 的 SYN 攻击。

### 完整内核优化设置

```ini
fs.file-max = 999999
net.ipv4.ip_forward = 0
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.default.accept_source_route = 0
kernel.sysrq = 0
kernel.core_uses_pid = 1
net.ipv4.tcp_syncookies = 1
kernel.msgmnb = 65536
kernel.msgmax = 65536
kernel.shmmax = 68719476736
kernel.shmall = 4294967296
net.ipv4.tcp_max_tw_buckets = 6000
net.ipv4.tcp_sack = 1
net.ipv4.tcp_window_scaling = 1
net.ipv4.tcp_rmem = 10240 87380 12582912
net.ipv4.tcp_wmem = 10240 87380 12582912
net.core.wmem_default = 8388608
net.core.rmem_default = 8388608
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.core.netdev_max_backlog = 262144
net.core.somaxconn = 40960
net.ipv4.tcp_max_orphans = 3276800
net.ipv4.tcp_max_syn_backlog = 262144
net.ipv4.tcp_timestamps = 0
net.ipv4.tcp_synack_retries = 1
net.ipv4.tcp_syn_retries = 1
net.ipv4.tcp_tw_recycle = 1
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_mem = 94500000 915000000 927000000
net.ipv4.tcp_fin_timeout = 1
net.ipv4.tcp_keepalive_time = 30
net.ipv4.ip_local_port_range = 1024 65000
```

执行 `sysctl -p` 使内核修改生效。常用查看命令：

```bash
sysctl -a | grep somaxconn
sysctl -p /etc/sysctl.conf
```

> **重要提醒**：
> - `net.ipv4.tcp_tw_recycle` 在较新的内核中已被移除（且在开启 `tcp_timestamps` 的环境下与 NAT 场景存在兼容问题，可能导致连接异常丢包），新系统上不要再配置该项，具体以当前内核版本为准。
> - `net.ipv4.tcp_fin_timeout = 1`、`tcp_syn_retries = 1` 这类极小值是原笔记的激进配置，实际生产中应按业务特征设定，过于激进可能导致弱网客户端连接异常。
> - `net.ipv4.tcp_mem` 的三个值必须以"页"为单位并与机器内存规模匹配，照抄到小内存机器上会导致内存计算异常。
> - 内核参数属于系统级改动，务必在测试环境验证，并记录变更以便回滚。

## 十三、系统连接数的优化

Linux 默认值 `open files` 为 1024。查看当前系统值：

```bash
# ulimit -n
1024
```

说明 server 只允许同时打开 1024 个文件。使用 `ulimit -a` 可以查看当前系统的所有限制值，使用 `ulimit -n` 可以查看当前的最大打开文件数。

新装的 Linux 默认只有 1024，当作负载较大的服务器时，很容易遇到 `error: too many open files`。因此需要将其改大，在 `/etc/security/limits.conf` 最后增加：

```text
*    soft    nofile    65535
*    hard    nofile    65535
*    soft    noproc    65535
*    hard    noproc    65535
```

验证方式：

```bash
ulimit -n          # 查看当前 shell 的限制
ulimit -Hn         # hard limit
ulimit -Sn         # soft limit
# 临时调整（仅当前会话）
ulimit -n 65535
# 查看进程实际生效值
cat /proc/$(cat /var/run/nginx.pid)/limits | grep "Max open files"
```

注意：

1. 修改 `limits.conf` 后需要重新登录（新建会话）才生效，已经在运行的进程不会自动获得新限制。
2. 用 systemd 管理 Nginx 时，`limits.conf` 可能不生效，需要在 service 文件中设置 `LimitNOFILE=65535`，然后 `systemctl daemon-reload && systemctl restart nginx`。
3. `ulimit -n` 只影响当前 shell 及其子进程，不能替代持久化配置。

## 十四、常见问题与注意事项

1. **调优后性能反而下降**：常见原因是照抄了别人的配置（如 `worker_processes` 远大于核数、绑核不当、超时设置过小导致大量重试）。压测对比是唯一可靠的判断依据。
2. **`too many open files`**：三处都要检查——`worker_rlimit_nofile`、`ulimit -n`/`limits.conf`、systemd 的 `LimitNOFILE`。
3. **`worker_connections` 填了也不生效**：受限于 `worker_rlimit_nofile` 与系统级限制，取最小值。
4. **图片显示异常 / 下载文件损坏**：先尝试 `sendfile off`，排除零拷贝与文件系统/网卡 offload 相关的问题。
5. **gzip 后 CPU 飙升**：降低 `gzip_comp_level`、缩小 `gzip_types` 范围，或改用 `gzip_static`。
6. **缓存导致用户看到旧内容**：缩短 `expires`、或对文件名加版本号；动态内容缓存要特别小心 Key 设计。
7. **FastCGI 报 502**：重点检查 `fastcgi_buffers` / `fastcgi_busy_buffers_size` / `fastcgi_temp_file_write_size` 的配比，以及后端进程是否存活、是否被 `pm.max_children` 限制。
8. **内核参数直接上生产**：如前所述，`tcp_tw_recycle` 等参数在新内核上已废弃或存在兼容问题，务必核对内核版本并灰度验证。
9. **版本敏感指令**：`worker_cpu_affinity auto`、`multi_accept` 默认值、`gzip` 相关行为等都可能随版本变化，遇到与文档不符时以 `nginx -V` 与对应版本官方文档为准。

### 调优后出问题的排查路径

```mermaid
flowchart TD
    A[调优后出现异常] --> B{现象是什么?}
    B -->|QPS 反而下降| C[回滚到基线配置<br/>确认是哪一类参数引起]
    B -->|too many open files| D[查三处<br/>worker_rlimit_nofile / ulimit -n / LimitNOFILE]
    B -->|worker_connections 不生效| E[取最小值<br/>受 fd 上限与内存约束]
    B -->|图片异常 / 下载损坏| F[先试 sendfile off<br/>排除零拷贝与网卡 offload]
    B -->|CPU 飙升| G{gzip 是否开启?}
    B -->|502 Bad Gateway| H[查 fastcgi_buffers 配比<br/>与后端进程是否存活]
    B -->|用户看到旧内容| I[缩短 expires / 文件名加版本号<br/>检查缓存 key 设计]
    G -->|是| J[降低 gzip_comp_level<br/>缩小 gzip_types 或改 gzip_static]
    G -->|否| K[看 top 定位热点进程<br/>检查是否绑核不当]
    C --> L[一次只改一类参数 重压测]
    D --> L
    E --> L
    F --> L
    J --> L
    K --> L
    H --> L
    I --> L
```

图解说明：

- 第一原则仍是**回滚**：先确认问题确实由本次调参引起，再谈修复。
- 右侧每条分支都对应第十四节的一条注意事项，本质都是「参数互相牵制」或「抄了不适配本机的值」。
- 排查完再进入「一次只改一类参数 + 重压测」的闭环，避免在已经出问题的配置上继续叠加修改。

## 十五、小结

性能调优的层次从近到远依次是：

1. **进程与事件模型**：`worker_processes`、`worker_cpu_affinity`、`use epoll`、`worker_connections`、`multi_accept`、`worker_rlimit_nofile`；
2. **传输效率**：`sendfile`、`tcp_nopush`、`tcp_nodelay`、`gzip`、`open_file_cache`；
3. **连接与资源保护**：各类 `*_timeout`、`reset_timedout_connection`、`client_max_body_size`、`server_tokens`；
4. **后端对接**：`fastcgi_*` 与 `proxy_*` 的超时与缓冲区、`fastcgi_cache` / `proxy_cache`；
5. **客户端缓存与安全**：`expires`、防盗链；
6. **操作系统层**：文件描述符限制与 `sysctl` 内核参数。

调优的顺序建议是：先做基线压测 → 定位瓶颈层 → 单点调整 → 再次压测对比。参数本身没有"最优值"，只有"适合当前机器与业务的值"，并且要随业务增长持续复盘。

## 相关笔记

- [nginx-https](nginx-https.md)
- [nginx-linux安装配置](nginx-linux-install-config.md)
- [nginx-为什么选择 nginx](nginx-why-choose-nginx.md)
- [nginx-介绍](nginx-introduction.md)
- [nginx-配置](nginx-configuration.md)
