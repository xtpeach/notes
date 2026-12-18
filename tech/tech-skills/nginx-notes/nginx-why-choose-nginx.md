---
title: Nginx<为什么选择 Nginx>
notebook: 专业技能
section: Nginx
source: OneNote 本地全文索引导出
---

# Nginx<为什么选择 Nginx>

> **一句话**：选 Nginx 的理由是架构——master/worker + 单线程事件循环 + epoll/kqueue 就绪通知，让它在海量连接下保持低内存与低上下文切换开销；但它不执行应用代码，定位是接入层，边界同样清晰。

Nginx<为什么选择 Nginx>

Nginx 是一个高性能的 Web 和反向代理服务器，它具有很多非常优越的特性：

1. 作为 Web 服务器：相比 Apache，Nginx 使用更少的资源，支持更多的并发连接，体现更高的效率，这点使 Nginx 尤其受到虚拟主机提供商的欢迎。能够支持高达 50,000 个并发连接数的响应，感谢 Nginx 为我们选择了 epoll and kqueue 作为开发模型。

2. 作为负载均衡服务器：Nginx 既可以在内部直接支持 Rails 和 PHP，也可以支持作为 HTTP 代理服务器对外进行服务。Nginx 用 C 编写，不论是系统资源开销还是 CPU 使用效率都比 Perlbal 要好的多。

3. 作为邮件代理服务器：Nginx 同时也是一个非常优秀的邮件代理服务器（最早开发这个产品的目的之一也是作为邮件代理服务器），Last.fm 描述了成功并且美妙的使用经验。

4. Nginx 安装非常的简单，配置文件非常简洁（还能够支持 perl 语法），Bugs 非常少的服务器，Nginx 启动特别容易，并且几乎可以做到 7*24 不间断运行，即使运行数个月也不需要重新启动。你还能够在不间断服务的情况下进行软件版本的升级。

---

## 〇、背景：为什么会有「选哪个 Web 服务器」这个问题

在 Nginx 出现之前，Apache 几乎是 Linux 上 Web 服务器的默认答案。Apache 的经典模型（prefork / worker MPM）是「一个连接对应一个进程或线程」：每个新连接都要付出进程/线程的创建与上下文切换成本，内存占用随连接数线性增长。当站点以静态文件为主、并发不高时这不是问题；但一旦遇到海量并发连接——尤其是大量「连着但不说话」的连接（长轮询、IM、慢速网络、爬虫）——Apache 的内存和调度开销会迅速失控。

Nginx 走的是另一条路：**事件驱动 + 异步非阻塞 I/O + 少量单线程 worker 进程**。它不为每个连接创建进程或线程，而是用 epoll（Linux）/ kqueue（FreeBSD、BSD、macOS）这类就绪通知机制，在单个线程里轮流处理成千上万个连接上「已经就绪」的事件。这正是原文第 1 点所说的「epoll and kqueue 开发模型」。

> 需要先明确一个边界：Nginx 强在**高并发连接处理与静态资源吞吐**，但它本身不是应用容器——PHP、Python、Java 的业务逻辑必须交给后端（PHP-FPM、uWSGI、Tomcat 等）。因此在真实的架构里，Nginx 通常站在最前面做「接入层 + 静态资源 + 反向代理 + 负载均衡」，这也是它被广泛采用的原因。

---

## 一、作为 Web 服务器：更少的资源、更多的并发

### 1.1 原文要点回顾

- 相比 Apache，Nginx 使用更少的资源，支持更多的并发连接，体现更高的效率；
- 这点使 Nginx 尤其受到虚拟主机提供商的欢迎；
- 能够支持高达 50,000 个并发连接数的响应，得益于 epoll / kqueue 事件模型。

关于「50,000 并发」：这是一个**典型量级而非保证值**。实际能撑多少取决于 worker 进程数、`worker_connections`、系统文件描述符上限（`ulimit -n`）、内存大小、网卡与业务特征（静态文件 vs 反向代理、是否启用 TLS、请求体大小）。单机十万级连接在合理调优下是常见说法，但必须实测，不能照抄。

### 1.2 主进程 / 工作进程模型

```text
                ┌──────────────────────────────┐
   master 进程  │ 读取配置、fork worker、       │
   (root 权限)  │ 管理 worker、接收信号(SIGHUP) │
                └───────────┬──────────────────┘
                            │ fork
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
   worker 进程          worker 进程          worker 进程
   (www 用户)           (www 用户)           (www 用户)
   单线程 + 事件循环     单线程 + 事件循环     单线程 + 事件循环
   各自持有一份 epoll    各自持有一份 epoll    各自持有一份 epoll
```

```mermaid
flowchart TD
    U[客户端请求] --> L[监听 socket<br/>由 master 启动时 bind]
    L --> M[master 进程<br/>root 权限<br/>读配置 / fork worker / 处理信号]
    M -->|fork| W1[worker 1<br/>www 用户 单线程]
    M -->|fork| W2[worker 2<br/>www 用户 单线程]
    M -->|fork| W3[worker N<br/>www 用户 单线程]
    W1 --> E1[epoll 实例<br/>事件循环]
    W2 --> E2[epoll 实例<br/>事件循环]
    W3 --> E3[epoll 实例<br/>事件循环]
    E1 --> R1[处理已就绪事件<br/>读请求 / 查文件 / 转发后端]
    E2 --> R2[处理已就绪事件]
    E3 --> R3[处理已就绪事件]
    R1 --> S[响应客户端]
    R2 --> S
    R3 --> S
    M -.->|worker 崩溃| M2[自动 fork 新 worker<br/>服务不中断]
    M -.->|SIGHUP reload| M3[校验新配置<br/>新 worker 上线 / 旧 worker 退出]
```

图解说明：

- master 只做管理（读配置、fork、收信号），**不处理任何业务请求**，所以它几乎不消耗 CPU。
- worker 才是真正干活的：单线程 + 事件循环，各自持有一份 epoll 实例，彼此不共享内存（除共享内存区外），因此没有锁竞争。
- 一个 worker 崩溃只影响它自己，master 会立刻补一个新 worker，整体服务不中断——这是「稳定」的直接来源。
- `worker_processes` 一般设为 CPU 核心数或 `auto`：多了只是增加调度开销，少了用不满多核。

- **master** 以 root 启动，负责读配置、启动/管理 worker、监听信号（`reload`/`reopen`/`quit`）。它不处理业务请求。
- **worker** 由 master fork 出来，运行在低权限用户下（`user` 指令指定），**单线程**，各自独立跑事件循环，彼此不共享内存（除了共享内存区，如缓存、限流计数、session cache）。
- 一个 worker 崩溃不会拖垮整个服务：master 会重新 fork 一个新的 worker。
- 这种模型天然利用多核（`worker_processes` 一般设为 CPU 核心数或 `auto`），又没有线程锁竞争。

两种并发模型的直观对比：

```text
Apache（进程/线程 per connection）

  连接 C1 ──> 进程/线程 T1 ──> 阻塞在 read()  ← 空闲时也占一份栈与 PCB
  连接 C2 ──> 进程/线程 T2 ──> 阻塞在 read()
  连接 C3 ──> 进程/线程 T3 ──> 阻塞在 read()
  ...
  连接 Cn ──> 进程/线程 Tn ──> 阻塞在 read()

  内存 ≈ 连接数 ×（进程/线程固定开销）      → 近似线性增长
  调度开销 ≈ 连接数 × 上下文切换

Nginx（单线程事件循环 + epoll）

  连接 C1 ─┐
  连接 C2 ─┼─> 注册进 epoll ─> 事件循环 ─> 只处理「已就绪」的事件
  连接 C3 ─┤        ↑                │
  ...      │        └── 内核返回就绪列表 ┘
  连接 Cn ─┘

  内存 ≈ 连接数 ×（一个结构体 + 读写缓冲区）  → 增长平缓
  调度开销 ≈ 就绪事件数（而非连接总数）

关键差异：10000 个空闲 keep-alive 连接
  Apache 侧：10000 个进程/线程在阻塞等待
  Nginx  侧：10000 个结构体躺在 epoll 里，无任何进程在等待它们
```

图解说明：

- 差异的根源是「**谁来等**」：Apache 让一个进程/线程去等每个连接，Nginx 让内核替你等，应用只在有事可做时才被唤醒。
- 空连接（长轮询、IM、慢速网络、爬虫）是拉开差距最明显的场景——它们不传数据却要持续占资源。
- Nginx 侧的成本与「就绪事件数」相关而不是「连接总数」，所以连接数从一千涨到十万，事件循环的实际负载并不线性增长。
- 这也解释了为什么原文强调「10,000 个非活动 keep-alive 连接仅需约 2.5M 内存」。

### 1.3 为什么 epoll / kqueue 这么省资源

- 传统模型下，每个连接阻塞在 read 上，需要一个进程/线程陪着它；连接空闲时这个进程/线程也在占内存。
- epoll / kqueue 把「注册过的连接」交给内核，只返回**已经就绪**的连接，应用不必逐一轮询。连接数从 1,000 涨到 100,000，事件循环里实际被处理的就绪事件数量通常并不随之线性增长。
- 每个连接在用户态只占一个结构体 + 读写缓冲区（数量级远小于一个进程的 PCB/线程栈）。原文另一处给出的参考是「10,000 个非活动 HTTP keep-alive 连接仅需约 2.5M 内存」，可见空闲连接的成本极低。

### 1.4 零拷贝与静态文件吞吐

处理静态文件时，Nginx 可借助 `sendfile`（以及 `sendfile64`、`sendfilev` 等平台变体）让内核直接把文件数据从磁盘送到网卡缓冲区，避免「内核 → 用户态 → 内核」的重复拷贝，配合 `tcp_nopush` 还能把响应头与文件内容合并发送。这是 Nginx 在静态资源场景吞吐高的直接原因之一。

### 1.5 与 Apache 的取舍（避免一味贬低）

| 维度 | Nginx | Apache |
| --- | --- | --- |
| 并发模型 | 事件驱动、异步非阻塞 | 进程/线程 per connection（传统 MPM） |
| 内存开销 | 低，随连接数增长平缓 | 较高，随连接数近似线性增长 |
| 静态资源 | 强项，sendfile 零拷贝 | 可以，但同并发下效率通常不如 Nginx |
| 动态内容 | 需交给后端（FastCGI/uWSGI/proxy） | 可用 mod_php 等模块在进程内直接执行 |
| 配置 | 指令式、层级上下文 | 指令式 + `.htaccess` 目录级覆盖 |
| 模块生态 | 精简，第三方模块需编译 | 极其丰富，动态加载方便 |
| 热部署 | 支持不间断 reload、在线升级二进制 | 支持 reload；在线升级不如 Nginx 方便 |

选择建议：

- 静态资源为主、并发高、需要反向代理/负载均衡/SSL 终结 → Nginx；
- 依赖某个只有 Apache 模块能提供的功能（如特定的老 mod_*）→ Apache；
- 现实中最常见的组合是 **Nginx 在前、Apache 或应用服务器在后**。

```mermaid
flowchart TD
    A[要选一个 Web 服务器] --> B{主要跑静态资源<br/>且并发高?}
    B -->|是| C[Nginx<br/>sendfile + 事件驱动]
    B -->|否| D{需要反向代理<br/>负载均衡 / SSL 终结?}
    D -->|是| C
    D -->|否| E{依赖只有 Apache 模块<br/>能提供的功能?}
    E -->|是| F[Apache<br/>或 Nginx 在前 + Apache 在后]
    E -->|否| G{需要目录级 .htaccess<br/>由非管理员自助配置?}
    G -->|是| F
    G -->|否| H{应用代码在哪跑?}
    H -->|PHP mod_php 进程内| F
    H -->|PHP-FPM / uWSGI / Tomcat| C
    C --> I[典型架构: Nginx 接入层<br/>+ 静态资源 + 后端应用]
    I --> J[注意: Nginx 不执行应用代码<br/>边界要划清]
```

图解说明：

- 判断顺序是「静态与并发 → 反向代理需求 → 独有模块依赖 → 配置自助需求 → 应用运行时」，按这个顺序问下来基本不会选错。
- 「Nginx 不执行应用代码」是选型时最容易忽略的边界：PHP/Java/Python 的业务逻辑必须交给后端。
- `.htaccess` 目录级覆盖是 Apache 的独有优势，迁移到 Nginx 意味着 URL 重写规则要重新设计。
- 现实中最常见的不是二选一，而是 **Nginx 在前做接入层 + 后端应用服务器**，两者能力互补。

---

## 二、作为负载均衡服务器

### 2.1 原文要点回顾

- Nginx 既可以在内部直接支持 Rails 和 PHP，也可以支持作为 HTTP 代理服务器对外进行服务；
- Nginx 用 C 编写，不论是系统资源开销还是 CPU 使用效率都比 Perlbal 要好的多。

「内部直接支持」指的是通过 FastCGI/uWSGI/SCGI 等协议把请求转给 Ruby（Passenger/Rails）、Python（uWSGI）、PHP（PHP-FPM）这类应用进程，Nginx 负责并发接入与静态资源，应用进程专注业务。「作为 HTTP 代理服务器对外服务」指的是 `proxy_pass` 反向代理——这是 Nginx 目前最主流的用法。

### 2.2 upstream 与负载均衡策略

```nginx
http {
    upstream backend {
        # 轮询（默认）：按时间顺序逐一分配，后端挂掉自动剔除
        server 192.168.80.121:80 weight=3;
        server 192.168.80.122:80 weight=2;
        server 192.168.80.123:80 weight=3;
    }

    server {
        listen 80;
        server_name www.example.com;

        location / {
            proxy_pass       http://backend;
            proxy_set_header Host              $host;
            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        }
    }
}
```

常用分配策略：

- **轮询（默认）**：请求依次分发；后端不可用时自动剔除。
- **weight**：按权重分配，适合后端性能不均。
- **ip_hash**：按客户端 IP 哈希，保证同一访客落到同一后端，可用于会话保持。
- **least_conn**（新版内置）：优先分给当前连接数最少的后端。
- **hash / url_hash**（新版内置 `hash $request_uri`）：按 URI 哈希，适合后端是缓存服务器的场景。原文提到的 `fair`、`url_hash` 属于第三方模块，老版本需自行编译，**当前版本是否已内置、语法是否相同，以具体版本为准**。

后端状态参数：`down`（暂时不参与负载）、`weight=N`（权重）、`max_fails`（允许失败次数）、`fail_timeout`（失败后暂停时间）、`backup`（备用机，仅当其他节点都不可用时启用）。

### 2.3 健康检查与容错

Nginx 通过被动健康检查工作：某个后端在 `fail_timeout` 时间内累计失败达到 `max_fails` 次，就会被临时标记为不可用并暂停使用，之后再试探性地恢复。主动健康检查在开源版中需要第三方模块或在新版本中按 `health_check` 指令配置，**以具体版本为准**。

配合 `proxy_next_upstream` 可以指定「遇到哪些错误时换一个后端重试」，例如 `error timeout http_502 http_503 http_504`。

一个请求在 Nginx 里的完整生命周期：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant W as worker（事件循环）
    participant K as 内核 epoll
    participant F as 磁盘 / 静态文件
    participant B as 后端（PHP-FPM / Tomcat）
    C->>K: TCP 连接 + HTTP 请求
    K-->>W: 通知「该连接可读」
    W->>W: 解析请求行与请求头
    W->>W: 匹配 server_name → 选 server 块
    W->>W: 匹配 location（优先级见配置文件详解）
    alt 静态资源
        W->>F: 打开文件（open_file_cache 命中则省掉）
        W->>F: sendfile 零拷贝
        F-->>C: 内核直接把文件数据送到网卡
        Note over W,C: 不经过用户态拷贝，CPU 开销极低
    else 动态请求
        W->>B: proxy_pass / fastcgi_pass 转发
        Note over W,B: 转发期间 worker 不阻塞<br/>该连接只是「等待可读事件」
        B-->>K: 响应数据到达
        K-->>W: 通知「该连接可读」
        W-->>C: 缓冲后转发给客户端
    end
    W->>W: 记录 access_log
    Note over C,W: keep-alive 连接保持，等待下一次事件
```

图解说明：

- 整个过程 worker **从不阻塞在任何一个连接上**：等后端、等磁盘、等网络都只是「等 epoll 通知」，期间可以处理其他连接。
- 静态资源走 `sendfile`，数据从磁盘直接到网卡缓冲区，省掉「内核 → 用户态 → 内核」两次拷贝，这是静态吞吐高的直接原因。
- 动态请求转发后 worker 就放手了，后端回数据时内核会再次通知，所以一个慢后端不会拖住其他请求。
- `location` 匹配决定了走哪条分支（静态直返还是转发后端），这也是「动静分离」能成立的机制基础。

### 2.4 动静分离

Nginx 最典型的用法之一：静态资源（图片、JS、CSS）由自己直接返回并加 `expires` 缓存，动态请求（`.jsp`、`.php`、`/api/`）才转给后端。

```nginx
# 动态请求交给应用服务器
location ~ \.(jsp|jspx|do)$ {
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass http://127.0.0.1:8080;
}

# 静态资源由 Nginx 直接读取，并设置浏览器缓存
location ~ .*\.(gif|jpg|jpeg|png|bmp|swf|js|css)$ {
    expires 15d;
}
```

这样做的收益是：应用服务器不必参与静态文件 I/O，可以把 CPU 全部用于业务逻辑；静态资源还能被 CDN 缓存。

---

## 三、作为邮件代理服务器

### 3.1 原文要点回顾

- Nginx 同时也是一个非常优秀的邮件代理服务器（最早开发这个产品的目的之一也是作为邮件代理服务器）；
- Last.fm 描述了成功并且美妙的使用经验。

Nginx 的作者 Igor Sysoev 最初就是为俄罗斯一家大型门户做邮件代理而写的 Nginx，邮件代理因此是它的「原生功能」。相关能力由 `ngx_mail_core_module` 等模块提供，包括：

- 使用外部 HTTP 认证服务器重定向用户到 IMAP/POP3 后端；
- 使用外部 HTTP 认证服务器认证用户后，把连接重定向到内部 SMTP 后端；
- 认证方法支持：POP3 的 USER/PASS、APOP、AUTH LOGIN、CRAM-MD5；IMAP 的 LOGIN；SMTP 的 AUTH LOGIN、PLAIN、CRAM-MD5；
- SSL 支持，以及 IMAP/POP3 模式下的 STARTTLS 与 STLS 支持。

典型场景是：对外只暴露一台 Nginx 作为邮件入口，它先用一个 HTTP 接口（通常是内部认证服务）校验用户账号密码，校验通过后再把连接转发到后端真正的邮件服务器（Courier、Dovecot、Postfix 等）。好处是把认证逻辑集中在一处，后端邮件服务器不必直接面对公网。

配置骨架（示意，指令细节以具体版本文档为准）：

```nginx
mail {
    server_name mail.example.com;
    auth_http   http://127.0.0.1:8000/auth;   # 外部 HTTP 认证服务
    pop3_capabilities "TOP" "USER";
    imap_capabilities "IMAP4rev1" "UIDPLUS";

    server {
        listen     110;
        protocol   pop3;
        proxy_pass_error_message on;
    }

    server {
        listen     143;
        protocol   imap;
    }

    server {
        listen     25;
        protocol   smtp;
    }
}
```

> 说明：`mail` 块属于四层代理范畴，需要在编译时启用相应的邮件模块，且不与 `http` 块共用上下文。今天这项能力用得比 Web 场景少得多，但在「统一认证入口」这类需求下仍有价值。

---

## 四、易用性：安装简单、配置简洁、运行稳定

### 4.1 安装简单

Nginx 的源码编译只需 `configure → make → make install` 三步，依赖仅 PCRE、zlib、OpenSSL（`--with-http_ssl_module` 才需要）；包管理器安装更是一条命令。体积小、无运行时虚拟机，启动是秒级的。

### 4.2 配置文件简洁（关于「支持 perl 语法」的澄清）

原文说配置文件「还能够支持 perl 语法」，这里需要准确理解：**Nginx 的配置文件本身并不是 Perl**。它的语法是自有的指令式语法——由简单指令（`worker_processes 2;`）和块指令（`events { ... }`、`http { ... }`、`server { ... }`、`location { ... }`）组成，每条指令以分号结尾，块用花括号嵌套。之所以说它「像 perl」，是因为它的一些特性（变量以 `$` 开头、正则匹配操作符 `~`/`~*`、支持 `if` 判断）让人联想到 Perl 的写法。

如果确实想在配置里写 Perl 逻辑，需要编译启用 `ngx_http_perl_module`（`--with-http_perl_module`），它允许在配置中嵌入 Perl 代码片段、访问请求对象。这个模块属于可选扩展，并非默认开启，**可用性与用法以具体版本为准**。

配置简洁的另一个体现是**层级上下文**：同一个指令在不同层级有不同作用域（`http` → `server` → `location`），内层未显式声明时继承外层的值。这既让常见配置很短，也让排查时必须注意「实际生效的是哪一层」。

```nginx
# 一个极简但完整的静态站点
user www www;
worker_processes auto;
events { worker_connections 1024; }

http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile      on;

    server {
        listen       80;
        server_name  www.example.com;
        root         /data/www/example;
        index        index.html;

        location / {
            try_files $uri $uri/ /index.html;
        }
    }
}
```

### 4.3 稳定、Bug 少、7×24 运行

Nginx 以稳定性著称，这与其架构直接相关：

- worker 单线程、无锁，规避了多线程编程中最常见的数据竞争问题；
- 事件循环不阻塞在任何一个连接上，单个慢连接不会拖慢其他请求；
- master 只做管理，某个 worker 异常退出时会被自动拉起；
- 资源占用可预测，长时间运行内存不涨（前提是配置合理，如正确设置各类缓冲区与缓存上限）。

因此原文说「几乎可以做到 7×24 不间断运行，即使运行数个月也不需要重新启动」——这不是宣传语，而是运维实践中的普遍体验：Nginx 常见的状态是「启动之后忘了它的存在」。

### 4.4 不间断服务下的配置重载与版本升级

**平滑重载（`nginx -s reload`）**：
master 进程收到 `SIGHUP` 后先校验新配置；通过则启动一批新 worker，同时通知旧 worker 退出；旧 worker 处理完手头的请求后关闭。这意味着**配置变更期间不会出现连接被强制掐断**。注意两点：

- reload 不会重新读取某些启动时一次性确定的东西，例如 `pid` 文件路径、`user`、监听端口的绑定——改这些需要完整重启；
- 长连接（如 WebSocket、`proxy` 长时间流）上的请求会一直占着旧 worker，直到它结束。

```mermaid
stateDiagram-v2
    [*] --> 运行中: nginx 启动<br/>master + N 个 worker
    运行中 --> 校验新配置: SIGHUP（nginx -s reload）
    校验新配置 --> 运行中: 配置非法<br/>保持旧 worker，reload 失败
    校验新配置 --> 新旧并存: 配置通过
    新旧并存 --> 运行中: 旧 worker 处理完请求后退出
    运行中 --> 新旧master并存: USR2（在线升级二进制）
    新旧master并存 --> 旧master排空: WINCH（旧 master 关掉 worker）
    旧master排空 --> 运行中: QUIT（旧 master 退出，升级完成）
    旧master排空 --> 回滚: 新版本有问题
    回滚 --> 运行中: 保留旧 master，丢弃新 master
    运行中 --> 排空中: SIGQUIT（nginx -s quit）
    排空中 --> [*]: 处理完存量请求后退出
    运行中 --> [*]: SIGTERM（nginx -s stop，立即）
```

图解说明：

- `reload` 与「在线升级」的共同点是**新旧并存过渡**，所以两者都能做到不掐断已有连接。
- `reload` 失败时旧 worker 原封不动继续服务，这是它安全的原因；但它不会重新读取 `pid`/`user`/监听端口这类启动期一次性确定的东西。
- 在线升级比 reload 多一步：先让旧 master 优雅关掉 worker（WINCH），确认无误再让旧 master 退出（QUIT），中间发现问题还能回滚。
- `quit` 与 `stop` 的差别就是「排空」这一步，停机应优先用 `quit`。

**在线升级二进制**：
Nginx 支持在不停止服务的情况下替换可执行文件并升级版本，原理是：master 进程在收到 `USR2` 信号后以新二进制启动一个新 master，新旧 master 并存；随后向旧 master 发 `WINCH` 让它优雅地关掉 worker；确认无误后向旧 master 发 `QUIT` 让其退出。操作上要特别小心、提前备份、并在测试环境演练。**具体信号序列与步骤以官方文档和具体版本为准**。原文所说的「在间断服务的情况下进行软件版本的升级」指的就是这项能力。

---

## 五、常见问题与注意事项（选型与使用误区）

1. **「Nginx 能替代 Apache 的一切」是误解**
   Nginx 不执行 PHP/Java/Python 代码，只做接入与转发。如果你的应用重度依赖 Apache 独有的模块或 `.htaccess` 目录级配置，迁移到 Nginx 需要重新设计 URL 重写规则。

2. **高并发不等于高吞吐**
   50,000 并发连接主要说明「连接开销低」。真正的吞吐还取决于后端处理能力、磁盘 I/O、网络带宽与 TLS 运算。压测要面向真实业务模型。

3. **不要照抄调优参数**
   `worker_connections 65535`、`worker_rlimit_nofile 65535` 这类值必须与系统 `ulimit -n`、内存、进程数配合。盲目放大可能毫无效果（系统上限没提），或导致内存被过度占用。

4. **`proxy_pass` 的斜杠陷阱**
   `proxy_pass http://backend;`（末尾无 URI）与 `proxy_pass http://backend/;`（末尾有 `/`）对路径的处理不同：前者原样转发请求 URI，后者会把 location 匹配掉的前缀替换为 `/`。写错会导致 404。

5. **后端拿不到真实客户端 IP**
   Nginx 必须显式透传 `X-Real-IP` / `X-Forwarded-For`，后端应用也要相应配置读取这些头；若前面还有 CDN/LB，需要 `realip` 模块（`--with-http_realip_module`）并设置 `set_real_ip_from`。

6. **正则 location 的匹配顺序容易误判**
   Nginx 的 location 匹配优先级是：精确匹配 `=` → 最长前缀匹配 `^~` → 正则（按书写顺序，先匹配到先用）→ 普通前缀匹配最长。多个正则同时能匹配时，**书写顺序决定结果**，不是「更长更精确」。

7. **第三方模块需要自行编译**
   很多功能（主动健康检查、Lua 脚本、某些鉴权）来自第三方模块；引入前要评估维护活跃度、与当前版本的兼容性。

8. **版本差异**
   指令会随版本演进：例如 `ssl on;` 已废弃、`limit_zone` 被 `limit_conn_zone`/`limit_req_zone` 取代、`listen` 的 `default` 被 `default_server` 取代。**任何调参前都应以所使用版本的官方文档为准**，用 `nginx -V` 确认编译进来的模块。

9. **别把 Nginx 当数据库或缓存用**
   它有缓存能力（`proxy_cache`）与限流能力，但定位是接入层。缓存要设置合理的 key、过期与清理策略，否则会缓存脏数据或撑爆磁盘。

---

## 六、小结

Nginx 的能力与边界：

```mermaid
mindmap
  root((Nginx))
    强项
      master/worker 架构
      单线程事件循环 无锁
      epoll/kqueue 就绪通知
      sendfile 零拷贝
      低内存 空连接成本极低
      reload 与在线升级
    典型角色
      Web 服务器 静态资源
      反向代理 proxy_pass
      负载均衡 upstream
      SSL 终结
      动静分离
      邮件代理 IMAP/POP3/SMTP
    明确的边界
      不执行应用代码
      模块生态不如 Apache
      第三方模块需自行编译
      指令随版本演进
      调优参数不能照抄
    常见误区
      5 万并发是量级不是承诺
      高并发不等于高吞吐
      proxy_pass 斜杠陷阱
      后端拿不到真实 IP
      location 正则顺序决定结果
```

图解说明：

- 强项全部来自同一个架构选择（事件驱动 + 单线程 worker），不是零散的功能堆砌。
- 「典型角色」都是接入层职责：接请求、分发、终结 TLS、返回静态内容，业务逻辑一律交给后端。
- 边界同样要记住：不执行应用代码、模块生态不如 Apache、第三方模块需自行编译、指令随版本变化。
- 常见误区里的每一条都对应一次线上事故，尤其是 `proxy_pass` 末尾斜杠和 location 正则顺序。

- 选 Nginx 的核心理由是**架构**：master/worker + 单线程事件循环 + epoll/kqueue 就绪通知，让它在海量连接下依然保持低内存、低上下文切换开销。
- 作为 **Web 服务器**，它靠 `sendfile` 零拷贝与异步 I/O 提供优秀的静态资源吞吐，资源占用远低于传统进程/线程模型的服务器；「5 万并发」是典型量级而非承诺，实测为准。
- 作为 **反向代理/负载均衡器**，它支持轮询、权重、ip_hash、least_conn、hash 等策略，配合 `max_fails`/`fail_timeout`/`backup` 做被动容错，还能做动静分离与 SSL 终结。
- 作为 **邮件代理服务器**，它提供基于外部 HTTP 认证的 IMAP/POP3/SMTP 接入与 SSL/STARTTLS 支持——这是它最初的用途之一。
- 作为 **运维对象**，它安装简单、配置简洁（自有的指令式语法，所谓「perl 语法」应理解为风格相似或启用 Perl 模块）、Bug 少、可长期稳定运行，并支持不中断服务的 `reload` 与在线版本升级。
- 它的边界同样清晰：**不执行应用代码**、模块生态不如 Apache 丰富、第三方模块需自行编译、指令随版本演进。把它放在接入层，把业务交给后端，才是它最擅长的位置。

## 相关笔记

- [nginx-https](nginx-https.md)
- [nginx-linux安装配置](nginx-linux-install-config.md)
- [nginx-介绍](nginx-introduction.md)
- [nginx-配置](nginx-configuration.md)
- [nginx-配置文件详解](nginx-config-file-explained.md)
