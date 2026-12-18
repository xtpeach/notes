---
title: Nginx<介绍>
notebook: 专业技能
section: Nginx
source: OneNote 本地全文索引导出
---

# Nginx<介绍>

> **一句话**：Nginx 是一个「master 管多个单线程 worker、worker 跑事件循环」的模块化服务器：既能直接提供静态资源，也能做反向代理、负载均衡、TLS 终结与四层/邮件代理。

Nginx<介绍>

## 〇、背景与定位

Nginx（读作 "engine x"）由俄罗斯程序员 Igor Sysoev 开发，最初是为大型门户站点的邮件代理与高并发 Web 接入而写。它用 C 语言实现，是一个**事件驱动、异步非阻塞**的高性能 HTTP 服务器、反向代理服务器，同时也能作为 IMAP/POP3/SMTP 邮件代理服务器，以及通用的 TCP/UDP（四层）代理。

它在架构里通常承担三种角色：

1. **接入层**：直接对外提供静态资源服务、TLS 终结、压缩、缓存、限流；
2. **反向代理**：把动态请求转发给后端应用服务器（PHP-FPM、Tomcat、uWSGI、Node.js 等）；
3. **负载均衡**：在多个后端之间分发流量并做故障隔离。

下面按原文的五个部分（HTTP 基础功能、其他 HTTP 功能、邮件代理、支持的操作系统、结构与扩展）逐一展开说明。

### 三种角色在同一套架构里的位置

```mermaid
flowchart LR
    C[客户端<br/>浏览器 / App / 爬虫] -->|HTTP/HTTPS| N[Nginx<br/>接入层]
    C2[邮件客户端] -->|IMAP/POP3/SMTP| N

    subgraph Nginx 内部
      N --> S1[静态资源<br/>sendfile + expires + gzip]
      N --> S2[TLS 终结<br/>证书 / SNI / 会话复用]
      N --> S3[限流与访问控制<br/>limit_req / allow / auth_basic]
      N --> S4[缓存<br/>proxy_cache / fastcgi_cache]
      N --> S5[四层/邮件代理<br/>stream / mail]
    end

    S1 --> D1[(磁盘文件)]
    S4 --> D2[(缓存目录)]
    N -->|proxy_pass| B1[应用服务器 1]
    N -->|proxy_pass| B2[应用服务器 2]
    N -->|fastcgi_pass| B3[PHP-FPM]
    N -->|uwsgi_pass| B4[uWSGI / Tomcat]
```

图解说明：

- 客户端只看到 Nginx 一个入口，真实后端被完全隐藏——这是「反向代理」的本质。
- 静态资源、TLS、限流、缓存这些「非业务」工作全部前移到 Nginx，应用服务器只负责业务逻辑。
- 右边一列后端可以任意扩缩容，Nginx 侧通过 `upstream` 统一管理，业务代码无感。
- 邮件代理与 `stream` 四层代理和 `http` 上下文并列，需要编译时启用，是同一套进程模型的不同用法。

---

## 一、HTTP 基础功能

### · 处理静态文件，索引文件以及自动索引

- **静态文件**：Nginx 直接从磁盘读取并返回文件，无需任何应用服务器参与。配合 `sendfile on;` 可走零拷贝路径，配合 `expires` 可让浏览器长期缓存，配合 `gzip` 可压缩文本类资源。
- **索引文件**：`index` 指令指定目录下的默认首页，例如 `index index.html index.htm index.php;`，按顺序尝试。
- **自动索引**：`autoindex on;` 时，若目录下没有索引文件，Nginx 会生成一个目录列表页面（类似 `ls`）。它适合内网文件共享，**不建议在生产环境开启**，因为会暴露目录结构与文件名。

### · 反向代理加速（无缓存），简单的负载均衡和容错

- **反向代理**：`proxy_pass` 把客户端请求转发给上游服务器（upstream），并把上游响应返回给客户端。客户端只感知到 Nginx，看不到后端。「加速」指的是 Nginx 高效的并发接入与静态资源处理能力；原文标注「无缓存」指的是这种最基础的代理不做响应缓存。
- **负载均衡**：多个后端通过 `upstream` 声明，Nginx 按轮询、权重、ip_hash、least_conn 等策略分发。
- **容错**：某个后端在 `fail_timeout` 时间内失败次数达到 `max_fails` 会被暂时摘除；`backup` 节点作为兜底。

### · FastCGI，简单的负载均衡和容错

原文对 CGI 与 FastCGI 的解释：

> CGI-Common Gateway Interface，HTTP 服务器与你的或其它机器上的程序进行"交谈"的一种工具，其程序一般运行在网络服务器上。CGI 可以用任何一种语言编写，只要这种语言具有标准输入、输出和环境变量。FastCGI 全称快速通用网关接口-FastCommonGatewayInterface。FastCGI 像是一个常驻（long-live）型的 CGI，它可以一直执行着，只要激活后，不会每次都要花费时间去 fork 一次。FastCGI 是语言无关的、可伸缩架构的 CGI 开放扩展，其主要行为是 CGI 解释器进程保持在内存中并因此获得较高的性能。

补充理解：

- **CGI** 的问题是「每个请求 fork 一个进程、请求结束就退出」，进程创建与初始化成本高，无法支撑高并发。
- **FastCGI** 把解释器进程常驻在内存中（进程池），请求通过 socket 复用进程，因此吞吐高得多。
- Nginx 通过 `fastcgi_pass` 把请求交给 FastCGI 进程（PHP 场景下即 PHP-FPM）。同一套机制也适用于 **uWSGI**（Python）、**SCGI**，语法相似。
- 「简单的负载均衡和容错」指的是可以用 `upstream` 声明多个 FastCGI 后端：

```nginx
upstream php_backend {
    server 127.0.0.1:9000;
    server 127.0.0.1:9001;
}

server {
    location ~ \.php$ {
        fastcgi_pass   php_backend;
        fastcgi_index  index.php;
        include        fastcgi.conf;
    }
}
```

### · CGI 与 FastCGI 的差别（补充图解）

```text
CGI —— 每个请求 fork 一个进程

  请求1 ──▶ 启动 cgi 进程 ──▶ 初始化解释器/加载库 ──▶ 处理 ──▶ 退出
  请求2 ──▶ 启动 cgi 进程 ──▶ 初始化解释器/加载库 ──▶ 处理 ──▶ 退出
  请求3 ──▶ 启动 cgi 进程 ──▶ 初始化解释器/加载库 ──▶ 处理 ──▶ 退出
            └──────── 每次都要付出创建+初始化+销毁成本 ────────┘
  高并发下：进程数暴涨、内存吃紧、创建/销毁开销压垮 CPU

FastCGI —— 进程常驻，请求通过 socket 复用进程

              ┌──────────── 常驻进程池 ────────────┐
  请求1 ─────▶│ 进程 A │ 进程 B │ 进程 C │ 进程 D   │
  请求2 ─────▶│ （已初始化，随时可接活）           │
  请求3 ─────▶└────────────────────────────────────┘
              └────── 只需一次初始化，之后反复复用 ──────┘
  高并发下：进程数可控（pm.max_children），无重复初始化
```

图解说明：

- CGI 的成本在「每次请求都要 fork + 初始化解释器 + 退出」，请求越多浪费越大。
- FastCGI 把解释器常驻在内存里，请求通过 socket 分配给池中进程，只做「传参数 → 拿结果」。
- `pm.max_children` 这类池大小参数直接决定并发上限，设太小会排队、设太大会吃光内存。
- Nginx 侧对应的就是 `fastcgi_pass`（PHP-FPM）、`uwsgi_pass`（Python）、`scgi_pass`，机制相同、语法相似。

### · 模块化的结构。过滤器包括 gzipping，byte ranges，chunked responses，以及 SSI-filter。在 SSI 过滤器中，到同一个 proxy 或者 FastCGI 的多个子请求并发处理

Nginx 的能力由模块拼装而成：核心模块负责事件循环与 HTTP 框架，功能模块（`ngx_http_gzip_module`、`ngx_http_rewrite_module`、`ngx_http_proxy_module`、`ngx_http_ssl_module`、`ngx_http_stub_status_module` 等）各自提供一组指令。**哪些模块可用取决于编译时的 `--with-*` 参数**，用 `nginx -V` 可以查看。

「过滤器（filter）」是 Nginx 处理链上的中间件概念。响应从后端读出后，会依次经过若干过滤器再发给客户端：

- **gzipping**：对响应体做 gzip 压缩（`gzip on;`）。
- **byte ranges**：支持 `Range` 请求与 `206 Partial Content`，浏览器可以断点续传、视频可以拖动进度；Nginx 静态文件默认就支持。
- **chunked responses**：分块传输编码，用于响应体长度未知的场景（如流式输出），由 Nginx 自动处理。
- **SSI（Server Side Includes）**：服务端包含，允许在 HTML 中嵌入 `<!--# include file="..." -->` 之类的片段，由 Nginx 在返回前拼装（`ssi on;`）。

「到同一个 proxy 或者 FastCGI 的多个子请求并发处理」是指 SSI 触发的多个子请求（subrequest）可以并行发往后端，而不是串行等待，从而缩短整体响应时间。

```text
响应从后端出来之后，还要经过一串「过滤器」才发给客户端

  后端/磁盘 ──▶ [响应头阶段] ──▶ [响应体阶段] ──▶ socket ──▶ 客户端
                   │                  │
                   │                  ├── gzip 过滤器      （压缩正文）
                   │                  ├── SSI 过滤器       （拼装片段）
                   │                  ├── addition         （追加内容）
                   │                  └── range 过滤器     （206 分段）
                   └── add_header / expires / charset（改响应头）

  没启用的过滤器不会出现在链上 → 不产生额外拷贝与 CPU 开销
```

图解说明：

- 过滤器是**链式中间件**，按固定顺序依次处理响应；启用哪些取决于配置与编译进来的模块。
- 响应头类（`add_header`、`expires`）在头阶段工作，正文类（gzip、SSI、range）在体阶段工作。
- 每个启用的过滤器都意味着一次额外的数据加工（可能打断 sendfile 零拷贝），所以不要无脑全开。
- SSI 触发的子请求可以**并行**发往后端，这是 Nginx 「多个子请求并发处理」的实现基础。

### · SSL 和 TLS（Transport Layer Security-传输层安全性协议） SNI（Server Name Indication，用来解决一个服务器拥有多个域名的情况） 支持

- **SSL/TLS**：Nginx 可以作为 TLS 终结点，负责证书管理、握手与加解密。需要编译时启用 `ngx_http_ssl_module`（`--with-http_ssl_module`）。
- **SNI**：一个 IP 上部署多个 HTTPS 域名时，客户端在握手阶段（`ClientHello`）就告诉服务器自己访问的域名，服务器据此选择对应证书。Nginx 的每个 `server` 块可以用自己的 `ssl_certificate`。浏览器、curl 等主流客户端都支持 SNI；极老的客户端（如老版 IE、某些嵌入式设备）不支持，此时 Nginx 会用默认虚拟主机的证书，可能导致域名不匹配报错。

---

## 二、其他 HTTP 功能

### · 基于 IP 和名称的虚拟主机服务

- **基于 IP**：一台机器配多个 IP，每个 `server` 块 `listen` 不同的 IP:端口。
- **基于名称**：同一 IP:端口上配置多个 `server` 块，用 `server_name` 区分，Nginx 依据请求头 `Host` 选择对应的虚拟主机。这是如今最常见的做法。
- 当 `Host` 与任何 `server_name` 都不匹配时，请求落到该监听端口的默认虚拟主机（`listen 80 default_server;`）。因此**建议显式声明一个默认 server 来兜底非法 Host**，避免把第一个 server 的内容意外暴露出去。

```mermaid
flowchart TD
    A[连接到达 80 端口] --> B[读取 Host 请求头]
    B --> C{精确匹配某个 server_name?}
    C -->|是| D[命中该虚拟主机]
    C -->|否| E{通配符匹配?<br/>*.example.com / mail.*}
    E -->|是| F[取最长通配符]
    E -->|否| G{正则 server_name 匹配?}
    G -->|是| H[取书写顺序第一个]
    G -->|否| I[落到 default_server<br/>或该端口第一个 server]
    F --> D
    H --> D
    I --> J[建议 server_name _ + return 444]
```

图解说明：

- 一台机器一个 IP 上可以挂多个站点，靠的就是 `Host` 头选 `server` 块，这就是「基于名称的虚拟主机」。
- 匹配优先级是「精确 > 最长通配 > 首个正则 > 默认」，只有在正则之间才讲究书写顺序。
- 没有兜底 server 时，非法 Host 会落到该端口的第一个 server，可能把内部站点暴露出去。
- `return 444` 是 Nginx 特有状态码：直接关闭连接且不返回任何响应，比返回 403 更省资源。

```nginx
# 兜底：任何未匹配的 Host 都直接关闭连接
server {
    listen 80 default_server;
    server_name _;
    return 444;      # Nginx 特有状态码，直接关闭连接且不返回响应
}
```

### · Memcached 的 GET 接口

`ngx_http_memcached_module` 允许 Nginx 直接向 Memcached 查询键值并把结果作为响应返回（`memcached_pass`、`memcached_key`）。它适用于「应用把渲染结果写进 Memcached、Nginx 直接读出来返回」的高性能缓存模式，查询不到时用 `error_page` 交给后端处理。

```nginx
location / {
    set            $memcached_key "$uri?$args";
    memcached_pass 127.0.0.1:11211;
    error_page     404 = @backend;   # 缓存未命中，走后端
}

location @backend {
    proxy_pass http://backend;
}
```

### · 支持 keep-alive 和管道连接

- **keep-alive（长连接）**：同一个 TCP 连接上可复用多次请求/响应，省去重复的三次握手与慢启动。`keepalive_timeout` 控制空闲多久后关闭。
- **管道连接（pipelining）**：客户端可以在收到上一个响应前连续发送多个请求。Nginx 能正确处理这类请求序列并按序返回响应。
- 反向代理场景下还有上游侧的 `keepalive`（写在 `upstream` 里）与 `proxy_http_version 1.1` + `proxy_set_header Connection ""`，用来复用 Nginx 与后端之间的连接。

### · 灵活简单的配置

配置文件是自有的指令式语法：简单指令以 `;` 结尾，块指令用 `{ }` 嵌套，形成 `main → events / http → server → location` 的层级。指令按所在上下文决定作用域，内层可覆盖外层。可以通过 `include` 把配置拆分到多个文件（如 `conf.d/*.conf`、`vhost/*.conf`），便于多站点管理。

常用工具：

```bash
nginx -t      # 语法检查，不启动
nginx -T      # 语法检查并打印展开 include 后的完整配置
nginx -V      # 查看版本与编译参数（确认模块是否编入）
```

### · 重新配置和在线升级而无须中断客户的工作进程

- **重新配置**：`nginx -s reload`（`SIGHUP`）时，master 先校验新配置，再启动新 worker，并让旧 worker 处理完存量请求后退出，客户端不会感到中断。
- **在线升级**：Nginx 支持在不停服的前提下替换可执行文件。原理是 master 收到 `USR2` 后用新二进制再起一个 master，新旧并存；随后用 `WINCH` 让旧 worker 优雅退出，确认无误后 `QUIT` 旧 master。操作需谨慎并先在测试环境演练，**具体信号序列与步骤以所使用版本的官方文档为准**。
- **注意**：reload 不会重新绑定已变化的监听地址/端口，也不会改变 `user`、`pid` 等启动期参数——这些需要完整重启。

```mermaid
sequenceDiagram
    participant O as 运维人员
    participant M as master（root）
    participant NW as 新 worker
    participant OW as 旧 worker

    O->>M: nginx -s reload（SIGHUP）
    M->>M: 校验新配置（相当于 nginx -t）
    alt 配置有误
        M-->>O: 记录错误，保持旧 worker 继续服务
    else 配置通过
        M->>NW: fork 一批新 worker（用新配置）
        NW-->>M: 开始 accept 新连接
        M->>OW: 通知优雅退出
        OW->>OW: 处理完手头请求后关闭
        OW-->>M: 退出
        Note over M,OW: 整个过程客户端无中断
    end
```

图解说明：

- reload 的关键在于**先校验再切换**：配置写错时旧 worker 继续服务，不会把线上搞挂。
- 旧 worker 不是被 kill 掉，而是「做完手上的请求再走」，所以正在传输的响应不会被掐断。
- 但长连接（WebSocket、长时间流式响应）会一直占着旧 worker，直到它自己结束——reload 后进程数可能短暂偏高。
- `user`、`pid`、监听端口的绑定属于启动期参数，reload 不会生效，这些必须完整重启。


### · 可定制的访问日志，日志写入缓存，以及快捷的日志回卷

- **可定制**：`log_format` 定义字段组合，Nginx 提供大量变量（`$remote_addr`、`$request`、`$status`、`$request_time`、`$upstream_response_time` 等），可以按站点、按 location 分别指定 `access_log`。
- **日志写入缓存**：`access_log ... buffer=32k flush=5s;` 可让访问日志先写进内存缓冲，减少磁盘 I/O；代价是极端崩溃时可能丢少量日志。
- **快捷的日志回卷**：`nginx -s reopen` 重新打开日志文件。配合 logrotate 时，`logrotate` 在 `postrotate` 钩子里执行 `nginx -s reopen`，即可在 `mv` 旧日志后让 Nginx 写入新文件，而不丢失句柄。

### · 4xx-5xx 错误代码重定向

`error_page` 可以把特定状态码的响应改为自定义页面或跳转到另一个 location（常用于把 404/502 导向友好页面，或把 5xx 导向备用服务）。

```nginx
error_page  404              /404.html;
error_page  500 502 503 504  /50x.html;
error_page  404 = @fallback;   # 内部跳转到命名 location
```

注意 `=` 的两种用法：`error_page 404 =200 /empty.gif;` 会把状态码改写成 200；`error_page 404 = /404.html;` 则保持原状态码。**只改响应体不改状态码**才是对爬虫和监控友好的做法。

### · 基于 PCRE 的 rewrite 重写模块

`ngx_http_rewrite_module` 使用 PCRE 正则实现 URL 重写，核心指令：

- `rewrite <regex> <replacement> [flag];`：按正则改写 URI；flag 可选 `last`（继续匹配后续 location）、`break`（停止 rewrite 指令）、`redirect`（302）、`permanent`（301）。
- `return code [text|url];`：直接返回状态码或跳转，比 `rewrite` 更高效，**能用 `return` 就别用 `rewrite`**。
- `if`、`set`、`break`：条件判断与变量赋值。

```nginx
# 旧地址永久跳转到新地址
rewrite ^/old/(.*)$ /new/$1 permanent;

# 强制 HTTPS
return 301 https://$host$request_uri;
```

编写 rewrite 时要留意正则顺序（多个 rewrite 按书写顺序执行）与循环重定向风险。

### · 基于客户端 IP 地址和 HTTP 基本认证的访问控制

- **IP 访问控制**：`allow` / `deny` 按顺序匹配（类似防火墙规则，先匹配先生效），没有匹配到时默认允许。

```nginx
location /admin/ {
    allow 192.168.1.0/24;
    allow 127.0.0.1;
    deny  all;
}
```

- **HTTP 基本认证**：`auth_basic` 设置提示信息，`auth_basic_user_file` 指向密码文件。密码文件用 `htpasswd` 工具生成（Apache 提供），**必须使用加密后的密码，不要写明文**。

```nginx
location /NginxStatus {
    stub_status on;
    auth_basic           "NginxStatus";
    auth_basic_user_file conf/htpasswd;
}
```

- 两者可叠加：先过 IP 白名单，再过密码校验。

### · PUT，DELETE 和 MKCOL 方法

除 GET/POST/HEAD 外，Nginx 支持把 `PUT`、`DELETE`、`MKCOL` 等方法**转发给后端**（WebDAV 相关方法）。注意：Nginx 自身并不实现这些方法的文件写入逻辑，真正执行的是上游应用；若要 Nginx 直接支持 WebDAV 写操作，需要额外的第三方模块（如 `nginx-dav-ext-module`）。

### · 支持 FLV（Flash 视频）

`ngx_http_flv_module` 支持 FLV 格式的点播（pseudo-streaming）：客户端带上 `?start=` 参数请求，Nginx 从指定字节偏移开始传输，配合 `flv` MIME 类型与 `location ~ \.flv$ { flv; }` 使用。它依赖 Flash 生态，现今 Flash 已停用，这类需求基本被 HLS/DASH 流媒体方案取代。

### · 带宽限制

限速能力有两个方向：

- **限制客户端下载速度**：`limit_rate 100k;`（每连接每秒字节数）、`limit_rate_after 1m;`（先全速传 1MB 再限速）。写文件下载、大视频场景常用。
- **限制连接数与请求频率**：`limit_conn_zone` + `limit_conn`（单 IP 并发连接数上限）、`limit_req_zone` + `limit_req`（请求速率与突发桶）。原文历史版本中的 `limit_zone` 已被 `limit_conn_zone` 取代，**以具体版本为准**。

```nginx
http {
    limit_req_zone  $binary_remote_addr zone=one:10m rate=10r/s;
    limit_conn_zone $binary_remote_addr zone=addr:10m;

    server {
        location /download/ {
            limit_rate       100k;
            limit_rate_after 1m;
            limit_conn       addr 5;
            limit_req        zone=one burst=20 nodelay;
        }
    }
}
```

被限流的请求会收到 `503 Service Temporarily Unavailable`（可用 `limit_req_status`/`limit_conn_status` 调整）。

```mermaid
flowchart TD
    A[请求进入 location] --> B{limit_conn<br/>该 IP 并发连接超上限?}
    B -->|是| X[拒绝 返回 503<br/>可用 limit_conn_status 改状态码]
    B -->|否| C{limit_req<br/>速率是否超 rate?}
    C -->|未超| D[放行 正常处理]
    C -->|超出但在 burst 内| E{带 nodelay?}
    E -->|是| D
    E -->|否| F[排队等待 匀速放行]
    F --> D
    C -->|超出 burst| X
    D --> G{limit_rate<br/>下载限速}
    G -->|配置了| H[先全速传 limit_rate_after<br/>再按 limit_rate 限速]
    G -->|未配置| I[全速传输]
```

图解说明：

- `limit_conn` 管「同时有多少条连接」，`limit_req` 管「每秒来多少次请求」，两者常配合使用。
- `burst` 是令牌桶的突发容量：允许短时间超过 `rate`，避免把正常用户的连续点击拦掉。
- `nodelay` 决定 burst 内的请求是「立即放行」还是「排队匀速放行」，排队能平滑流量但增加延迟。
- `limit_rate` / `limit_rate_after` 是另一维度：不限请求数，只限单连接的下载带宽，常用于大文件下载站。

---

## 三、IMAP/POP3 代理服务功能

- · 使用外部 HTTP 认证服务器重定向用户到 IMAP/POP3 后端；
- · 使用外部 HTTP 认证服务器认证用户后连接重定向到内部的 SMTP 后端；
- · 认证方法；
- · POP3：POP3 USER/PASS，APOP，AUTH LOGIN CRAM-MD5；
- · IMAP：IMAP LOGIN；
- · SMTP：AUTH LOGIN PLAIN CRAM-MD5；
- · SSL 支持；
- · 在 IMAP 和 POP3 模式下的 STARTTLS 和 STLS 支持。

工作原理：Nginx 在邮件协议端口上接听客户端连接，收到登录请求后把账号密码交给一个**外部 HTTP 认证服务**（`auth_http` 指向的内部接口）校验；校验通过后，Nginx 与后端真实的邮件服务器建立连接并做协议转发；校验失败则返回认证错误。这套「HTTP 认证 + 协议代理」的设计让身份管理集中在 Web 应用里，邮件服务器不需要自己维护用户表。

- **认证方法**覆盖了各协议常见的机制：`USER/PASS`（明文）、`APOP`（MD5 摘要，避免明文传密码）、`AUTH LOGIN`（Base64 编码的用户名/密码）、`CRAM-MD5`（质询-响应式摘要）、`PLAIN`（SMTP）。
- **SSL 支持**：可直接在 `listen` 上加 `ssl` 参数，Nginx 完成 TLS 终结。
- **STARTTLS / STLS**：在不加密的端口上通过命令「升级」为加密连接，是老端口兼容加密的常见做法。

> 提醒：邮件代理能力由独立的 `mail` 上下文与相应模块提供，需要编译时启用（`--with-mail`、`--with-mail_ssl_module`）。今天这类功能多被专业邮件网关取代，但在「统一认证入口」场景仍有价值。**指令细节以具体版本文档为准**。

---

## 四、支持的操作系统

原文列出的是 Nginx **早期版本**所支持的系统与内核版本，属于历史记录：

- · FreeBSD 3.x，4.x，5.x，6.x i386；FreeBSD 5.x，6.x amd64；
- · Linux 2.2，2.4，2.6 i386；Linux 2.6 amd64；
- · Solaris 8 i386；Solaris 9 i386 and sun4u；Solaris 10 i386；
- · MacOS X（10.4）PPC；

需要说明的是：**当代 Nginx 的支持范围已经远超这份清单**。它可以在主流的 Linux 发行版（x86_64、aarch64 等）、FreeBSD、OpenBSD、NetBSD、macOS、Solaris/illumos、AIX、HP-UX 上编译运行，Windows 也有官方构建（功能与性能受限，一般不推荐用于生产）。因此**具体支持哪些系统与架构，应以所用版本的官方文档为准**，不要直接套用上面的旧清单。

---

## 五、结构与扩展

### · 一个主进程和多个工作进程。工作进程是单线程的，且不需要特殊授权即可运行

```text
master（root）：读配置、fork worker、接收信号、管理生命周期，不处理业务请求
   ├── worker（www）：单线程事件循环，处理连接与请求
   ├── worker（www）：单线程事件循环
   └── worker（www）：单线程事件循环
```

- master 以 root 启动，负责特权操作（绑定 80/443 等低位端口、切换用户）；worker 以普通用户运行（`user` 指令），权限最小化。
- worker 单线程意味着没有锁竞争、没有线程切换开销；一个 worker 崩溃不会影响其他 worker，master 会重新 fork。
- `worker_processes auto;` 让 Nginx 按 CPU 核心数自动设置。

```mermaid
flowchart TD
    M[master 进程<br/>以 root 运行] -->|读配置 校验语法| C[nginx.conf]
    M -->|fork| W1[worker 1<br/>user www]
    M -->|fork| W2[worker 2<br/>user www]
    M -->|fork| W3[worker N<br/>user www]
    M -->|接收信号 SIGHUP/SIGTERM/SIGQUIT/USR2| SIG[信号处理<br/>reload / quit / 在线升级]
    W1 --> E1[自己的 epoll 事件循环<br/>单线程 不加锁]
    W2 --> E2[自己的 epoll 事件循环]
    W3 --> E3[自己的 epoll 事件循环]
    E1 --> SHM[(共享内存区<br/>缓存 / 限流计数 / session cache)]
    E2 --> SHM
    E3 --> SHM
    M -.->|worker 崩溃 → 重新 fork| W1
```

图解说明：

- master 只做管理（读配置、fork、收信号），**不处理任何业务请求**，所以它挂了才会真正中断服务。
- 每个 worker 有自己独立的 epoll 事件循环和内存，worker 之间不共享请求状态，也就没有锁竞争。
- 只有少量数据走共享内存区（缓存索引、限流计数、TLS session cache），这是 worker 之间唯一的协作点。
- worker 以低权限用户运行、崩溃后由 master 自动重建，这两点共同支撑了「7×24 稳定」的印象。

### 与 Apache 进程/线程模型的对比

```text
Apache（传统 prefork/worker MPM）—— 一个连接 = 一个进程/线程

  连接数:  1     100     1000     10000
          │      │        │         │
  进程:  [P1]  [P1..P100]  ...   [P1..P10000]
          └─ 每个连接都要一个进程/线程陪着
             内存 = 连接数 × (进程/线程开销)   → 线性增长，空闲连接也占内存
             上下文切换随连接数上升，调度成本吃 CPU

Nginx —— 少量单线程 worker + 事件循环

  连接数:  1     100     1000     10000
          └──────┴────────┴─────────┘
                    │
  worker:      [worker1] [worker2] [worker3]   ← 数量固定 = 核数
                    │
              每个 worker 的 epoll 里挂着一堆 fd
              只处理「已就绪」的事件，空闲连接几乎零成本
```

图解说明：

- 决定性差别是「**连接与执行资源的绑定关系**」：Apache 是一对一，Nginx 是多对一（一个线程管很多连接）。
- Apache 的内存随连接数线性增长，其中大量是「连着但不说话」的空闲连接（长轮询、IM、慢网、爬虫）。
- Nginx 的成本只与「同时活跃的请求数」相关，连接从 1000 涨到 100000 时事件循环处理的就绪事件数量并不线性增长。
- 这也解释了原文那句「10,000 个非活动 keep-alive 连接仅需约 2.5M 内存」——空闲连接在 Nginx 里只占一个结构体加缓冲区。


### · kqueue（FreeBSD 4.1+），epoll（Linux 2.6+），rt signals（Linux 2.2.19+），/dev/poll（Solaris 7 11/99+），select，以及 poll 支持

这是 Nginx 跨平台事件机制的可选清单：

- **kqueue**：FreeBSD 4.1+、OpenBSD、NetBSD、macOS 上的高效事件模型；
- **epoll**：Linux 2.6+ 的高效事件模型，Linux 上的默认选择；
- **rt signals**：Linux 2.2.19+ 上基于实时信号的异步事件通知；
- **/dev/poll**：Solaris 7 11/99+、HP-UX、IRIX、Tru64 UNIX 上的事件接口；
- **select / poll**：标准（可移植但低效）事件模型，仅在没有更优机制时使用。

Nginx 会在启动时自动挑选当前平台最优的模型，也可用 `use` 指令显式指定（写在 `events` 块里）：

```nginx
events {
    use epoll;                 # Linux；FreeBSD/BSD 上通常写 kqueue
    worker_connections 65535;
}
```

> 说明：`rt signals` 与早期 `/dev/poll` 相关支持在较新版本中已不再作为可选项，**以具体版本为准**。

```text
事件模型是「内核告诉 Nginx 哪些连接有数据可读/可写」的机制

  select / poll（标准模型，可移植但低效）
    每次调用都要把【全部 fd】从用户态拷进内核，内核再逐个检查
    10000 个连接 → 每次循环都要扫 10000 个 fd，O(n)

  epoll（Linux）/ kqueue（BSD、macOS）
    一次性 register：把 fd 注册进内核的红黑树
    之后每次只返回【已就绪】的 fd 列表，O(1) 拿到事件

    worker:  epoll_wait() ──▶ [fd 12 可读] [fd 88 可写] [fd 301 可读]
                              └── 只处理这 3 个，其余 9997 个不碰

  结论：连接总数决定「注册规模」，活跃请求数才决定「每轮工作量」
```

图解说明：

- 关键差别在复杂度：select/poll 是 O(n) 全量扫描，epoll/kqueue 是「注册 + 就绪列表」，连接越多差距越明显。
- 所以「10 万连接」对 Nginx 的压力主要落在内存（结构体与缓冲区），而不是事件循环本身。
- 事件模型一般不必显式指定，Nginx 启动时会自动挑当前平台最优的；写 `use epoll;` 只是更明确。
- kqueue 比 epoll 多了一批扩展语义（EV_CLEAR、EV_DISABLE、NOTE_LOWAT、EV_EOF 等），这是 BSD/macOS 上更顺手的原因。


### · kqueue 支持的不同功能包括 EV_CLEAR，EV_DISABLE（临时禁止事件），NOTE_LOWAT，EV_EOF，有效数据的数目，错误代码

kqueue 不只是「就绪通知」，它还提供了一批 epoll 所没有的扩展能力，Nginx 会利用它们优化：

- **EV_CLEAR**：事件被处理后自动清除状态，避免重复通知；
- **EV_DISABLE**：临时禁止某个事件（不想立刻销毁描述符时很有用）；
- **NOTE_LOWAT**：当发送缓冲区低于某个水位时才通知，用于控制写出节奏；
- **EV_EOF**：内核直接告知对端已关闭连接，无需额外 read 探测；
- **有效数据的数目**：一次事件里带出可读/可写字节数，减少无效的系统调用；
- **错误代码**：事件中直接携带错误信息，便于快速判定连接异常。

这也是「在 BSD/macOS 上跑 Nginx 也很舒服」的原因之一。

### · sendfile（FreeBSD 3.1+），sendfile（Linux 2.2+），sendfile64（Linux 2.4.21+），和 sendfilev（Solaris 8 7/01+）支持

`sendfile` 系列系统调用让内核直接把文件内容从磁盘描述符传输到 socket 描述符，数据不必经过用户态内存——这就是「零拷贝」的核心。

- `sendfile`（FreeBSD / Linux 各有一版）、`sendfile64`（支持超过 2GB 文件的 64 位变体）、`sendfilev`（Solaris 支持一次传多个缓冲区）。
- Nginx 通过 `sendfile on;` 启用；配合 `tcp_nopush on;` 可以把响应头与文件内容尽量合并在一次报文中发出。
- 适用前提是「响应体来自磁盘文件」。对于需要逐块修改响应体的场景（例如 gzip 压缩），零拷贝路径会被打断，因为数据必须回到用户态加工。
- 磁盘 I/O 特别重的下载服务，有时会**关闭** sendfile 来平衡磁盘与网络的 I/O，这属于调优取舍。

### · 输入过滤（FreeBSD 4.1+）以及 TCP_DEFER_ACCEPT（Linux 2.4+）支持

- **输入过滤**：Nginx 的过滤器链机制在 FreeBSD 上有更高效的实现路径（kqueue 配合 filter）。
- **TCP_DEFER_ACCEPT**（Nginx 指令为 `listen ... deferred`）：让内核在连接上「真正有数据到达」时才通知应用进程接受连接，从而避免为大量只完成三次握手却迟迟不发数据的连接（典型如扫描器、恶意探测）分配资源。

### · 10,000 非活动的 HTTP keep-alive 连接仅需要 2.5M 内存

这个数字直观体现了事件驱动模型的内存优势：**空闲连接几乎不占内存**。传统进程/线程模型下，10,000 个连接往往意味着 10,000 个线程，光线程栈就可能消耗数百 MB 到数 GB。

### · 最小化的数据拷贝操作

Nginx 在数据通路上尽量减少拷贝次数：

- 静态文件：`sendfile` 零拷贝；
- 反向代理：上游响应写进缓冲区后直接交给下游 socket，避免逐段复制；
- 过滤器链按需工作，没启用 gzip、SSI、addition 等过滤器时不会产生额外拷贝；
- 缓冲区与内存池复用（request 级别的内存池，请求结束整体释放），减少 `malloc/free` 次数与内存碎片。

这三点合起来，解释了为什么 Nginx 在高并发下 CPU 与内存占用都明显低于传统模型。

---

## 六、常见问题与注意事项

1. **「功能清单里的某项用不了」**
   多数功能依赖编译期启用的模块。先看 `nginx -V` 的 `configure arguments`，确认 `--with-http_ssl_module`、`--with-http_stub_status_module`、`--with-mail` 等是否存在；预编译包与源码编译的结果不同。

2. **历史清单不要直接照搬**
   操作系统与内核版本那一节是早期版本的记录。部署前请核对所选版本的官方支持矩阵。

3. **`autoindex on` 泄露目录结构**
   内网文件共享可以用，生产站点应关闭。

4. **rewrite 造成循环跳转**
   多个 `rewrite` 互相触发，或 `permanent` 跳转规则与路由规则冲突。用 `curl -IL` 观察跳转链，发现 `301` 循环立刻停用。

5. **`error_page` 误改状态码**
   `error_page 404 =200 /xxx;` 会把 404 变成 200，搜索引擎与监控会误判。要保留原状态码就别写 `=`。

6. **限流参数过严导致正常用户被拦**
   `limit_req`/`limit_conn` 的 zone 内存与 rate 要按业务峰值设置，并用 `burst` 吸收突发；配合 `limit_req_status` 与日志观察被拦的请求。

7. **SNI 不兼容的极老客户端**
   在同一 IP 上部署多个 HTTPS 域名时，不支持 SNI 的客户端会拿到默认虚拟主机的证书而报错。若必须兼容，只能为老客户端单独分配 IP。

8. **基本认证不等于安全**
   `auth_basic` 的密码是 Base64 编码（等同明文），必须配合 HTTPS 使用；密码文件要用 `htpasswd` 生成加密值，并限制文件权限。

9. **日志回卷没生效**
   `mv` 之后忘记 `nginx -s reopen`，Nginx 仍在写旧文件句柄，磁盘空间不释放。

10. **指令随版本演进**
    `limit_zone`、`ssl on`、`listen ... default` 等在较新版本中被取代或移除。**任何配置都以你所用版本的文档为准**，升级前用 `nginx -t` 与测试环境回归验证。

---

## 七、小结

- Nginx 是一个**模块化、事件驱动**的服务器软件：一个 master 管多个单线程 worker，worker 以最小权限运行。
- **HTTP 基础能力**：静态文件与自动索引、反向代理与负载均衡、FastCGI 接入、过滤器链（gzip / byte ranges / chunked / SSI）、SSL/TLS 与 SNI。
- **其他 HTTP 能力**：基于 IP/名称的虚拟主机、Memcached 接口、keep-alive 与管道连接、灵活配置与热重载/在线升级、可定制日志与回卷、错误码重定向、PCRE rewrite、IP 与基本认证访问控制、PUT/DELETE/MKCOL 转发、FLV 点播、带宽限制。
- **邮件代理能力**：通过外部 HTTP 认证服务器驱动 IMAP/POP3/SMTP 接入，支持多种认证方法、SSL 以及 STARTTLS/STLS。
- **结构与扩展**：跨平台事件模型（kqueue / epoll / rt signals / /dev/poll / select / poll）、kqueue 的扩展事件语义、sendfile 系列零拷贝、输入过滤与 TCP_DEFER_ACCEPT、极低的空闲连接内存占用与最小化数据拷贝。
- 上述清单中操作系统与内核版本部分属于早期版本的记录，**当前版本的支持范围与指令语法请以官方文档为准**。

## 相关笔记

- [nginx-https](nginx-https.md)
- [nginx-linux安装配置](nginx-linux-install-config.md)
- [nginx-为什么选择 nginx](nginx-why-choose-nginx.md)
- [nginx-配置](nginx-configuration.md)
- [nginx-配置文件详解](nginx-config-file-explained.md)
