---
title: Nginx<配置>
notebook: 专业技能
section: Nginx
source: OneNote 本地全文索引导出
---

# Nginx<配置>

> **一句话**：Nginx 的行为几乎全由配置文件决定，而配置最大的三个坑是「层级作用域」「匹配顺序不是书写顺序」「指令随版本演进」。

Nginx<配置>

## 〇、背景：Nginx 的配置为什么值得单独一讲

Nginx 的行为几乎完全由配置文件决定——它没有图形界面，也没有「运行中随手改参数」的管理端口（除了商业版与部分第三方模块）。一台 Nginx 表现得好不好，八成取决于配置写得对不对。

Nginx 配置有三个特点，也是最容易踩坑的地方：

1. **层级上下文**：同一条指令写在 `http`、`server`、`location` 里的含义和作用域不同，内层默认继承外层，也可以覆盖外层。排查问题必须先确认「实际生效的是哪一层」。
2. **匹配顺序而非书写顺序**：`location` 的选择有自己的优先级算法，`server_name` 的匹配也有规则，不是「写在前面就优先」。
3. **版本演进**：指令会随版本被新增、废弃、移除（`ssl on;`、`limit_zone`、`listen ... default` 都是例子）。**任何配置都应以你所用版本的官方文档为准**，用 `nginx -v` / `nginx -V` 确认版本与已编译模块。

本篇按「文件结构 → 指令语法 → 全局块 → events 块 → http 块 → server 块 → location 块 → 常用组合示例 → 排错方法 → 注意事项」的顺序完整梳理一遍。

---

## 一、配置文件在哪、长什么样

### 1.1 位置

- 源码编译安装：`<prefix>/conf/nginx.conf`，其中 `prefix` 是 `--prefix` 指定的目录（默认 `/usr/local/nginx`）。
- 发行版包安装：常见为 `/etc/nginx/nginx.conf`，站点配置放在 `/etc/nginx/conf.d/*.conf` 或 `/etc/nginx/sites-enabled/`。
- 启动时可用 `nginx -c /path/to/nginx.conf` 指定其他路径。

相对路径（如 `include mime.types;`、`access_log logs/access.log;`）是相对于 **prefix** 目录解析的，而不是相对于当前配置文件所在目录。这是最常见的「文件明明在那儿却报找不到」的原因。

### 1.2 整体骨架

```nginx
# main 上下文（全局）：不需要花括号
user              www www;
worker_processes  auto;
error_log         logs/error.log warn;
pid               logs/nginx.pid;

events {
    worker_connections  10240;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile      on;
    keepalive_timeout 65;

    upstream backend {
        server 127.0.0.1:8080;
    }

    server {
        listen       80;
        server_name  www.example.com;
        root         /data/www/example;
        index        index.html index.htm;

        location / {
            try_files $uri $uri/ /index.html;
        }

        location /api/ {
            proxy_pass http://backend;
        }
    }
}
```

**上下文层级**：

```text
main（全局，user/worker_processes/error_log/pid）
├── events（事件模型与连接数）
├── http（HTTP 相关的一切）
│   ├── upstream（后端池，供 proxy_pass / fastcgi_pass 引用）
│   ├── server（一个虚拟主机）
│   │   └── location（URI 匹配规则）
│   └── server ...
└── mail（四层邮件代理，可选，需编译启用）
```

几条硬性约束：

- `events` 块**必须**存在且只能有一个；
- `http` 块可以没有（纯 TCP 代理场景用 `stream` 块代替），但一个 `http` 块里可以有多个 `server`；
- `location` 只能写在 `server`（或嵌套的 `location`）里；
- 块指令后面跟 `{ }`，简单指令以 `;` 结尾，**漏掉分号是最常见的语法错误**。

### 配置文件结构树

```text
nginx.conf（main 全局上下文，无花括号）
├── user / worker_processes / error_log / pid / worker_rlimit_nofile
│
├── events { … }              ← 必须有且只能有一个
│   ├── use epoll
│   ├── worker_connections
│   └── multi_accept
│
├── http { … }                ← 可多个 server；可 include 拆分成多文件
│   ├── include mime.types
│   ├── log_format / access_log / sendfile / gzip_* / client_max_body_size
│   │
│   ├── upstream backend { … }   ← 后端池，与 server 同级
│   │   └── server 127.0.0.1:8080 weight=3;
│   │
│   └── server { … }             ← 一个虚拟主机
│       ├── listen / server_name / root / index / error_page / access_log
│       │
│       ├── location / { … }             ← URI 匹配规则（可多个、可嵌套）
│       ├── location ^~ /static/ { … }
│       ├── location ~ \.php$ { … }
│       └── location @backend { … }      ← 命名 location（try_files/error_page 兜底）
│
├── stream { … }              ← 四层 TCP/UDP 代理（可选）
└── mail { … }                ← 邮件代理（可选，需编译启用）
```

图解说明：

- 树越往左越「全局」，越往右越「具体」；一条指令写在哪个层级决定了它影响哪些请求。
- `upstream` 与 `server` 是**兄弟**关系（都在 `http` 里），不能把 `upstream` 写进 `server` 内部。
- `location` 只能出现在 `server`（或嵌套的 `location`）里，是最内层的匹配单元。
- `events` 块必须存在且唯一，这是新手最容易漏掉导致启动失败的一项。

### 一次请求穿过配置的路径

```mermaid
sequenceDiagram
    participant C as 客户端
    participant N as Nginx
    participant U as upstream 后端
    C->>N: GET http://www.example.com/api/list?page=2
    N->>N: ① 按 listen 端口 + Host 选 server<br/>(server_name 匹配规则)
    N->>N: ② 按 URI 选 location<br/>(= → 最长前缀/^~ → 正则顺序 → 普通前缀)
    N->>N: ③ 执行 server/location 里的 rewrite / return
    alt 静态资源（root 命中文件）
        N->>N: ④ root 拼路径 + try_files，sendfile 输出
    else 反向代理
        N->>U: ④ proxy_pass 转发（upstream 选节点）
        U-->>N: 响应
        N->>N: ⑤ 过滤器链：gzip / expires / add_header
    end
    N-->>C: 200 + 响应体
    N->>N: ⑥ 写 access_log（$request_time / $upstream_response_time）
```

图解说明：

- 「选 server」和「选 location」是两次独立的匹配，各有各的优先级规则，写错一处就会命中意料之外的块。
- 动态请求与静态请求在这里分叉：静态走 `root`/`sendfile`，动态走 `proxy_pass`/`fastcgi_pass`。
- 响应返回前会经过过滤器链（gzip、expires、add_header），**响应头是在这一层才加上的**。
- 最后写日志：把 `$request_time` 与 `$upstream_response_time` 同时记下来，才能判断慢在接入层还是后端。

---

## 二、指令语法与通用规则

### 2.1 语法形式

```nginx
简单指令:  指令名 参数1 参数2 ... ;      # 以分号结尾
块指令:    指令名 参数 { ... }            # 以花括号包裹，内部可嵌套
```

- 指令名与参数用空格分隔；
- 参数可以是数字（可带单位：`10s`、`5m`、`1024k`、`1g`）、字符串（带空格的用单引号或双引号）、正则（`~`、`~*` 开头）、变量（`$name`）；
- `#` 开头到行尾是注释；
- 支持 `include 文件或通配符;` 把外部文件原样插入当前位置，这是拆分配置的基础。

### 2.2 继承与覆盖

多数指令遵循「内层没有就继承外层，内层写了就覆盖外层」：

```nginx
http {
    client_max_body_size 8m;          # 全局默认

    server {
        # 未声明，继承 http 的 8m
        location /upload/ {
            client_max_body_size 200m; # 该 location 覆盖为 200m
        }
    }
}
```

但要注意**三类例外**：

1. **数组型指令是「追加」而不是「覆盖」**：`add_header`、`proxy_set_header`、`access_log`、`listen` 等在内层出现时，会与外层的同名指令**并存**（除非内层使用了特殊参数）。例如在 `server` 里写 `add_header X-A 1;` 并不会覆盖 `http` 里的 `add_header X-B 2;`，两者都会生效；但如果在 `location` 里写了 `add_header X-C 3;`，该 location 下**所有**外层 `add_header` 都会失效（这是 Nginx 的历史行为，容易踩坑）。
2. **只能用在一个上下文的指令**：例如 `worker_processes` 只能在 `main`，`worker_connections` 只能在 `events`，`server_name` 只能在 `server`。放错位置会直接报 `directive is not allowed here`。
3. **有些指令的继承规则特殊**：如 `root` 在 `location` 里写了就完全替换外层；`proxy_pass` 不继承。

### 指令作用域与继承

```mermaid
flowchart TD
    M[main 全局<br/>user / worker_processes / error_log] --> E[events<br/>worker_connections]
    M --> H[http<br/>sendfile / gzip / client_max_body_size / log_format]
    H --> S[server<br/>listen / server_name / root / index / error_page]
    H --> UP[upstream<br/>server 节点 / 负载策略]
    S --> L[location<br/>proxy_pass / try_files / expires / add_header]
    L --> L2[嵌套 location]

    H -.->|内层没写 → 继承外层值| S
    S -.->|内层写了 → 覆盖外层| L
    H -.->|数组型指令 add_header/access_log/listen → 并存| L
```

图解说明：

- 实线是「包含关系」，虚线是「值的流动方向」：默认值从外层流向内层，内层写了就挡住。
- **覆盖型**（如 `client_max_body_size`、`root`）：内层写了就完全替换外层，外层值在该内层失效。
- **并存型**（如 `add_header`、`access_log`、`listen`）：内层写了会与外层同时生效；但 `add_header` 是个例外陷阱——location 里一旦写了 `add_header`，外层所有 `add_header` 在该 location 下全部失效。
- 排查「配置明明写了却不生效」，第一步永远是确认「实际生效的是哪一层」，用 `nginx -T` 展开 include 后再看。

```text
覆盖 vs 并存（同一个请求看到的最终结果）

  http   { client_max_body_size 8m;  add_header X-B 2; }
    server {
             add_header X-A 1;                 ← 与外层 X-B 并存
             location /upload/ {
                 client_max_body_size 200m;    ← 覆盖外层的 8m
                 add_header X-C 3;             ← ⚠ 外层 X-A、X-B 在此 location 全部失效
             }
    }

  结果：
    location /other/   →  body 上限 8m，响应头 X-A + X-B
    location /upload/  →  body 上限 200m，响应头只有 X-C
```

图解说明：

- 覆盖型指令的规则简单：「最近的那一层说了算」，写在内层只为局部例外。
- 并存型指令最容易误判：以为内层会覆盖，实际是追加，所以 `add_header` 的失效行为才显得「神秘」。
- 应对办法：在内层 location 里把需要保留的外层响应头**重新写一遍**，或干脆把公共头只写在最外层、内层不写。

### 2.3 变量

Nginx 变量以 `$` 开头，来源有三类：

- **请求相关**：`$uri`（规范化后的 URI，不含参数）、`$request_uri`（原始请求行里的 URI，含参数）、`$args`（查询串）、`$arg_xxx`（某个查询参数）、`$host`、`$request_method`、`$scheme`、`$https`、`$remote_addr`、`$remote_port`、`$http_xxx`（请求头，如 `$http_user_agent`）。
- **响应相关**：`$status`、`$body_bytes_sent`、`$sent_http_xxx`（响应头）。
- **配置定义**：`set $var value;` 自定义；`map` / `geo` 块批量映射。

```nginx
# 自定义变量并用于日志
set $backend_id "unknown";
log_format custom '$remote_addr $request [$status] backend=$backend_id rt=$request_time';
```

`$uri` 与 `$request_uri` 的区别极其重要：`rewrite` 会改写 `$uri`，但 `$request_uri` 永远是客户端原始发出的值；做「把任意请求回跳到原地址」这类逻辑时要用 `$request_uri`。

`map` 是条件赋值的利器，比 `if` 更安全：

```nginx
# 根据 User-Agent 决定是否走移动端目录
map $http_user_agent $mobile_root {
    default        /data/www/pc;
    ~*android|iphone  /data/www/mobile;
}
```

---

## 三、main（全局）块

```nginx
user                www www;                  # worker 运行的用户与组
worker_processes    auto;                    # worker 数量，一般等于 CPU 核心数
error_log           logs/error.log warn;     # 错误日志路径与级别
pid                 logs/nginx.pid;          # 主进程 PID 文件
worker_rlimit_nofile 65535;                  # 单 worker 可打开的文件描述符上限
```

- `user`：master 以 root 启动后把 worker 降权到该用户。**生产环境不要用 root**。包管理器安装通常已设为 `nginx`/`www-data`。
- `worker_processes`：`auto` 会按 CPU 核心数自动设置，是推荐写法；也可写具体数字。
- `error_log` 级别从低到高：`debug < info < notice < warn < error < crit < alert < emerg`。排查问题时临时调到 `info`/`warn`（`debug` 需编译时开启 `--with-debug`）。
- `worker_rlimit_nofile`：需要与系统 `ulimit -n` 协调。系统上限没调大时，写再大的值也不生效；可用 `cat /proc/<pid>/limits` 验证实际生效值。

---

## 四、events 块

```nginx
events {
    use             epoll;        # 事件模型；通常省略，让 Nginx 自动选择
    worker_connections 10240;    # 单 worker 最大连接数
    multi_accept    on;           # 一次接受多个新连接（可选）
}
```

- `use`：Linux 用 `epoll`，FreeBSD/BSD/macOS 用 `kqueue`，Solaris 用 `/dev/poll` 或 `eventport`。**现代 Nginx 会自动选择最优模型**，一般不必显式写。
- `worker_connections`：单个 worker 能同时处理的连接数。理论并发上限 ≈ `worker_processes × worker_connections`，但反向代理场景下一个客户端请求会占用「下游连接 + 上游连接」两个描述符，实际可用值要打折。
- `multi_accept on;`：允许 worker 一次接受多个新连接，高并发短连接场景可能略有收益；默认值与效果**以具体版本为准**。

---

## 五、http 块：公共配置

http 块是「全局默认值」所在的位置，常写以下几类指令。

### 5.1 类型与编码

```nginx
include       mime.types;                  # 扩展名 → Content-Type 映射
default_type  application/octet-stream;    # 未匹配到类型时的默认值
charset       utf-8;                       # 追加到 Content-Type 的字符集（可选）
```

没有 `include mime.types;` 时，浏览器可能把 CSS/JS 当成 `text/plain` 而拒绝执行。

### 5.2 日志

```nginx
log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                '$status $body_bytes_sent "$http_referer" '
                '"$http_user_agent" "$http_x_forwarded_for" '
                'rt=$request_time uct="$upstream_connect_time" '
                'uht="$upstream_header_time" urt="$upstream_response_time"';

access_log  logs/access.log  main buffer=32k flush=5s;
```

- `log_format` 只能写在 `http` 块里，定义一个名字供各处 `access_log` 引用。
- `$request_time` 是请求总耗时，`$upstream_response_time` 是后端耗时，两者对比就能快速判断「慢在 Nginx 接入层还是慢在后端」。这是排障最常用的一组变量。
- `buffer`/`flush` 参数让日志先写内存缓冲，降低磁盘 I/O，代价是进程异常退出时可能丢少量日志。

### 5.3 性能与传输

```nginx
sendfile        on;      # 零拷贝发送静态文件
tcp_nopush      on;      # 配合 sendfile，响应头与内容尽量合并发送
tcp_nodelay     on;      # 禁用 Nagle，降低小包延迟
keepalive_timeout  65;  # 长连接空闲超时（秒）
```

### 5.4 请求大小与缓冲区

```nginx
client_header_buffer_size    4k;        # 普通请求头缓冲
large_client_header_buffers  4 16k;     # 超长请求头缓冲（数量 + 单个大小）
client_max_body_size         10m;       # 请求体上限（上传文件大小）
client_body_buffer_size      128k;      # 请求体内存缓冲
```

- 请求行/请求头过长会返回 `414 Request-URI Too Large` 或 `400 Bad Request`；
- 请求体过大返回 `413 Request Entity Too Large`；
- 这些值可以按 `server`/`location` 分别覆盖（上传接口调大即可）。

### 5.5 压缩

```nginx
gzip              on;
gzip_min_length   1k;      # 小于 1KB 不压缩
gzip_comp_level   5;       # 1-9，压缩率与 CPU 开销的权衡
gzip_vary         on;       # 添加 Vary: Accept-Encoding
gzip_types        text/plain text/css application/javascript application/json application/xml image/svg+xml;
```

- gzip 默认已包含 `text/html`，**不必重复写**；
- 不要压缩图片/视频等已压缩格式，收益低且耗 CPU；
- `gzip_vary on` 让代理/CDN 正确区分压缩与未压缩副本。

### 5.6 upstream

```nginx
upstream backend {
    # 负载策略（默认轮询）：weight 权重、ip_hash 会话保持、least_conn 最少连接
    server 127.0.0.1:8080  weight=3;
    server 127.0.0.1:8081  weight=1;
    server 127.0.0.1:8082  backup;        # 兜底节点

    # 与后端保持长连接（配合 proxy_http_version 1.1 + Connection ""）
    keepalive 32;
}
```

- `max_fails` / `fail_timeout` 控制被动健康检查；
- `backup` 节点只在其他节点都不可用时接管；
- 需要负载策略的内置支持情况**以具体版本为准**（`ip_hash`、`least_conn`、`hash` 是常见内置项；历史上的 `fair`/`url_hash` 来自第三方模块）。

### 5.7 拆分配置

```nginx
http {
    include conf.d/*.conf;     # 每站点一个文件
    include vhost/*.conf;
}
```

`include` 支持通配符，展开顺序按文件名排序。**拆分后要清楚同名指令的合并关系**（见 2.2 的数组型指令说明）。

---

## 六、server 块：虚拟主机

```nginx
server {
    listen       80;
    listen       [::]:80;                 # IPv6
    server_name  www.example.com example.com;
    root         /data/www/example;
    index        index.html index.htm;

    error_page   404  /404.html;
    error_page   500 502 503 504  /50x.html;

    access_log   logs/example.access.log main;
}
```

### 6.1 listen

- `listen 80;`、`listen *:80;`、`listen 0.0.0.0:80;` 等价；
- `listen 127.0.0.1:8080;` 只监听回环地址（适合内部服务）；
- `default_server`（旧写法 `default`）指定该端口的默认虚拟主机；同一端口只能有一个；
- `ssl` 表示该端口按 TLS 处理：`listen 443 ssl;`；
- HTTP/2：`listen 443 ssl http2;` 是长期写法，**较新版本改用独立的 `http2 on;` 指令**，以具体版本为准；
- `server_name` 不匹配任何虚拟主机时，请求由默认虚拟主机处理，**建议显式配置一个兜底 server**（如 `server_name _;` + `return 444;`）避免意外暴露其他站点内容。

### 6.2 server_name 匹配规则

优先级从高到低：

1. **精确匹配**：`server_name www.example.com;`
2. **最长的通配符**：`* .example.com`（前缀通配，`*.example.com` 匹配任意子域）、`mail.*`（后缀通配）
3. **第一个匹配的正则**：`server_name ~^(?<user>.+)\.example\.net$;`（正则按书写顺序，首个匹配生效）
4. **默认虚拟主机**（`default_server` 或该端口上的第一个 server）

命名捕获组 `(?<name>...)` 捕获到的值可以在后面用 `$name` 引用。

```mermaid
flowchart TD
    A[请求到达 携带 Host: mail.a.example.com] --> B{有精确匹配的 server_name?}
    B -->|是| C[命中该 server]
    B -->|否| D{有通配符匹配?<br/>*.example.com / mail.*}
    D -->|是| E[取最长通配符的那个]
    D -->|否| F{有正则 server_name 匹配?}
    F -->|是| G[取书写顺序上第一个匹配的正则]
    F -->|否| H[落到 default_server<br/>或该端口第一个 server]
    E --> C
    G --> C
    H --> I[建议 server_name _ + return 444 兜底]
```

图解说明：

- 四级优先级从高到低：精确 > 最长通配 > 首个正则 > 默认虚拟主机，注意它与书写顺序**只在正则之间**有关。
- 通配符是「选最长的」：同时有 `*.example.com` 与 `mail.*` 时，谁匹配的部分更长谁赢。
- 正则是「先写先赢」：多个正则都能匹配时，写在前面的胜出，调整顺序就能改变结果。
- 兜底 server 非常重要：没有它时，非法 Host 会落到该端口的第一个 server，可能把内部站点内容暴露出去。

### 6.3 root 与 index

- `root /data/www/example;` 决定请求 URI 映射到文件系统的哪个目录：访问 `/a/b.html` 对应 `/data/www/example/a/b.html`；
- `index` 指定目录请求时依次尝试的首页文件；
- `root` 可写在 `http`/`server`/`location` 三层，越靠内越优先。

---

## 七、location 块：URI 匹配

### 7.1 四种语法

```nginx
location =  /exact        { ... }   # 精确匹配
location ^~ /prefix/      { ... }   # 前缀匹配，且命中后不再检查正则
location ~  \.php$        { ... }   # 正则匹配（区分大小写）
location ~* \.(gif|jpg)$  { ... }   # 正则匹配（不区分大小写）
location /  { ... }                 # 普通前缀匹配（最长匹配优先）
```

### 7.2 匹配算法（务必记牢）

Nginx 的处理顺序是：

1. **精确匹配 `=`**：若命中，立即使用该 location，不再看别的；
2. **前缀匹配**：在所有前缀 location（含 `^~` 与普通前缀）中找出**最长**的那个；
3. 若这个最长前缀 location 带 `^~`，直接使用它，**跳过正则**；
4. 否则**按书写顺序**依次尝试正则 location（`~` / `~*`），**第一个匹配的立即生效**；
5. 若没有任何正则匹配，则使用第 2 步找到的最长前缀 location。

由此得到几个实践结论：

- **正则 location 之间是「先写先赢」**，不是「更精确的赢」。多个正则并存时顺序决定一切；
- 需要「前缀优先、排除正则」时用 `^~`；典型场景是静态资源目录：`location ^~ /static/ { ... }` 避免被某个宽泛的正则（如 `~ \.(js|css)$`）截走；
- `location /` 是兜底项，任何请求最终都能匹配到它；
- `=` 精确匹配因为跳过其余流程，开销最小，适合高频的固定路径（如 `location = /health`）。

```mermaid
flowchart TD
    A[请求 URI: /static/js/app.js] --> B{存在 location = 精确匹配?}
    B -->|命中| Z1[立即使用 流程结束]
    B -->|未命中| C[在所有前缀 location 中<br/>找出匹配最长的那个]
    C --> D{这个最长前缀带 ^~ ?}
    D -->|是| Z2[使用它 跳过所有正则]
    D -->|否| E[按书写顺序逐个尝试<br/>正则 location ~ / ~*]
    E --> F{有正则匹配?}
    F -->|是 第一个| Z3[使用该正则 location]
    F -->|否| Z4[回到第 2 步找到的<br/>最长前缀 location]
```

图解说明：

- 决策只有三层：**精确 `=` → 最长前缀（带 `^~` 则止步）→ 正则按书写顺序 → 回退到最长前缀**。
- 「最长前缀」决定的是候选者，`^~` 只是给候选者加一个「别再往下看正则」的开关。
- 正则之间**不看长短只看顺序**：把宽泛的正则写在前面会截走本该由前缀处理的请求。
- `location /` 永远存在（作为兜底），任何请求最终都能匹配到它，所以它里面的规则会影响全站。

```text
举例：请求 /static/js/app.js

  location =  /health            → 精确匹配？ 否（跳过）
  location ^~ /static/           → 前缀匹配 ✓，长度 8
  location ~  \.php$             → 正则，未匹配
  location ~* \.(js|css)$        → 正则，匹配 ✓
  location /                     → 前缀匹配，长度 1

  第 2 步取最长前缀 → ^~ /static/（长度 8 > 1）
  它带 ^~ → 直接使用，**不再检查 ~* \.(js|css)$**
  ⇒ 命中 location ^~ /static/   （如果去掉 ^~，则会被正则截走）
```

图解说明：

- 这个例子说明了 `^~` 的真正用途：**保护一段前缀路径不被某个宽泛的正则抢走**。
- 如果同时存在 `location /static/`（不带 `^~`）与 `location ~* \.(js|css)$`，静态资源会被正则截走，导致 expires、root 等配置失效。
- 实践口诀：静态目录一律用 `^~ /static/`，PHP 用 `~ \.php$`，健康检查用 `= /health`，其余交给 `location /` 兜底。

### 7.3 root 与 alias

```nginx
location /img/ {
    alias /data/images/;     # URI 中的 /img/ 被替换为 /data/images/
}

location /img/ {
    root  /data;             # 实际路径为 /data/img/...
}
```

区别：`root` 是「把 URI 追加到 root 后面」，`alias` 是「用 alias 替换掉 location 匹配的那段前缀」。

易错点：

- `alias` 后面**建议带斜杠**，且 location 也带斜杠，两边保持一致，否则容易路径错乱；
- 在 `alias` 内部使用 `try_files` 时要格外小心（历史上存在过路径拼接的坑），**尽量用 `root` 替代**；
- `alias` 只能用于前缀 location，在正则 location 里用 alias 需要捕获组。

```text
root —— 把 URI 整段「追加」到 root 后面

  location /img/ {  root /data;  }
  请求 /img/a.png   →  /data  +  /img/a.png   = /data/img/a.png
                       └── root 路径 ──┘└──── URI 原样保留 ────┘

alias —— 用 alias 的值「替换掉」location 匹配到的那段前缀

  location /img/ {  alias /data/images/;  }
  请求 /img/a.png   →  /data/images/  +  a.png   = /data/images/a.png
                       └── 替换掉 /img/ ──┘└─ 剩余部分 ─┘
```

图解说明：

- 一句话记法：`root` 是「URI 前面加前缀」，`alias` 是「把匹配到的前缀换成别的目录」。
- `alias` 要求 location 与 alias 的斜杠配对（都带或都不带），否则会拼出 `/data/imagesa.png` 这类错路径。
- `root` 可写在 `http`/`server`/`location` 三层并被继承，`alias` 只能写在 location 里；**能用 `root` 就别用 `alias`**，尤其避免在 alias 里配合 `try_files`。

### 7.4 try_files

```nginx
location / {
    try_files $uri $uri/ /index.html;      # SPA 常见：找不到就回首页
}

location / {
    try_files $uri $uri/ @backend;        # 回退到命名 location
}

location / {
    try_files $uri $uri/ =404;            # 明确返回 404
}
```

语义：按顺序检查「文件是否存在（相对于 root）→ 目录是否存在 → 最后一个参数」。最后一个参数如果是 URI，会触发一次**内部重定向**（重新走 location 匹配）；如果是 `@name`，则跳到命名 location；如果是 `=code`，则返回该状态码。

### 7.5 动静分离示例

```nginx
# 静态资源：直接由 Nginx 返回并长缓存
location ^~ /static/ {
    root    /data/www/example;
    expires 30d;
    access_log off;
}

# 动态请求：反向代理到后端
location / {
    proxy_pass       http://backend;
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_connect_timeout 5s;
    proxy_read_timeout    60s;
}
```

### 7.6 rewrite 与 return

```nginx
# 推荐：能 return 就不 rewrite
location /old/ {
    return 301 /new/;
}

# 需要正则改写时才用 rewrite
location / {
    rewrite ^/article/(\d+)\.html$ /article?id=$1 last;
}

# 强制 HTTPS
server {
    listen 80;
    server_name www.example.com;
    return 301 https://$host$request_uri;
}
```

`rewrite` 的 flag：

- `last`：改写后重新匹配 location（内部重定向，URL 不变）；
- `break`：停止当前 location 内后续的 rewrite 指令，URI 保持改写后的值；
- `redirect`：302 临时重定向；
- `permanent`：301 永久重定向。

**注意**：`rewrite` 只能改 URI，不能改查询串；想追加参数要在替换串里自己拼上 `$args`（或用 `?` 结尾保留原参数）。`if` 指令（仅 `if ($var)` 形式是安全的）存在大量坑，官方文档专门有「If is Evil」的说明，**能用 `return`/`try_files`/`map` 就不要用 `if`**。

### 7.7 反向代理关键参数

```nginx
location /api/ {
    proxy_pass        http://backend;
    proxy_http_version 1.1;
    proxy_set_header  Connection "";              # 与 upstream keepalive 配合
    proxy_set_header  Host $host;
    proxy_set_header  X-Real-IP $remote_addr;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header  X-Forwarded-Proto $scheme;

    proxy_connect_timeout 5s;      # 与后端建连超时
    proxy_send_timeout    60s;     # 向后端发送超时
    proxy_read_timeout    60s;     # 等待后端响应超时
    proxy_next_upstream   error timeout http_502 http_503 http_504;
}
```

- **`proxy_pass` 的斜杠陷阱**：`proxy_pass http://backend;`（无 URI）会原样转发请求 URI；`proxy_pass http://backend/;`（带 `/`）则会把 location 匹配到的前缀替换成 `/`。两者行为不同，写错就会 404。**在正则 location 里使用带 URI 的 proxy_pass 是不被允许的**。
- 超时三个要分开看：建连、发送、读取；`proxy_read_timeout` 常被误解为「后端处理超时」，它实际是「两次读之间的最长间隔」。
- `X-Forwarded-For` 用 `$proxy_add_x_forwarded_for` 而非 `$remote_addr`，这样才能在多级代理下保留完整的客户端 IP 链。
- WebSocket 需要 `proxy_http_version 1.1` + `proxy_set_header Upgrade $http_upgrade;` + `proxy_set_header Connection "upgrade";`。

```text
proxy_pass 末尾带不带斜杠 —— 转发给后端的 URI 不同

  location /api/ {
      proxy_pass http://backend;      ← 无 URI
  }
  请求 /api/user?id=1  →  后端收到 /api/user?id=1     （原样转发）

  location /api/ {
      proxy_pass http://backend/;     ← 有 URI（只有一个 /）
  }
  请求 /api/user?id=1  →  后端收到 /user?id=1         （/api/ 被替换成 /）

  典型错误：后端路由其实是 /api/user，配置却写成带斜杠 → 全部 404
```

图解说明：

- 判断依据是 `proxy_pass` 后面**有没有跟 URI 部分**（哪怕只是一个 `/`），而不是域名后有没有路径。
- 无 URI 时 Nginx 原样透传原始 URI，最不容易出错，也是推荐写法。
- 有 URI 时会把 location 匹配到的前缀替换掉；**在正则 location 里不允许写带 URI 的 proxy_pass**，会直接报配置错误。
- 排查 404 时先 `curl` 后端确认它期望的路径，再对照这一条判断斜杠写错没有。

```text
三个超时分别卡在哪一段（Nginx → 后端）

  Nginx ──①connect──▶ 后端
         │  proxy_connect_timeout   建连失败/超时 → 换节点（error）
         │
  Nginx ──②send──▶ 后端
         │  proxy_send_timeout      两次写之间没进展 → timeout
         │
  Nginx ◀──③read─── 后端
            proxy_read_timeout      两次读之间没进展 → timeout
                                    ⚠ 不是「响应总时长上限」

  失败后按 proxy_next_upstream 决定是否换下一个节点重试
  受 proxy_next_upstream_tries / proxy_next_upstream_timeout 收敛
```

图解说明：

- `proxy_read_timeout` 最常被误解：它是**两次读操作之间的间隔上限**，后端只要持续吐数据就不算超时；把它设成 1 秒会误杀慢接口。
- `proxy_next_upstream` 定义「什么算失败」，默认值 `error timeout`；加上 `http_502 http_503 http_504` 才会对上游返回的 5xx 换节点。
- 重试必须考虑幂等性：POST 下单、支付回调被重试会造成重复数据，非幂等请求默认不会被重试。
- `proxy_next_upstream_tries` / `proxy_next_upstream_timeout` 是防「重试风暴」的闸门，后端整体变慢时尤其重要。

---

## 八、典型配置示例

### 8.1 静态站点 + HTTPS + 强制跳转

```nginx
# 80 端口只做跳转
server {
    listen 80;
    listen [::]:80;
    server_name www.example.com example.com;
    return 301 https://www.example.com$request_uri;
}

# 443 端口：真正的站点
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name www.example.com;

    ssl_certificate     /etc/nginx/ssl/example.fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/example.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 10m;

    root  /data/www/example;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ^~ /static/ {
        expires 30d;
        access_log off;
    }

    error_page 404 /404.html;
}
```

输出说明：访问 `http://www.example.com/a?b=1` 会收到 `301`，`Location` 为 `https://www.example.com/a?b=1`（`$request_uri` 保留了路径与查询串）；访问 `https://www.example.com/static/app.js` 会在响应头看到 `Expires`/`Cache-Control: max-age=2592000`。

### 8.2 PHP + 动静分离

```nginx
server {
    listen 80;
    server_name www.example.com;
    root  /data/www/example;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  index.php;
        include        fastcgi.conf;      # 或 fastcgi_params
    }

    location ~* \.(gif|jpg|jpeg|png|ico|css|js)$ {
        expires 7d;
        access_log off;
    }
}
```

### 8.3 反向代理 + 负载均衡

```nginx
upstream app {
    server 10.0.0.11:8080 weight=3;
    server 10.0.0.12:8080 weight=1;
    server 10.0.0.13:8080 backup;
    keepalive 64;
}

server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass         http://app;
        proxy_http_version 1.1;
        proxy_set_header   Connection "";
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_connect_timeout 3s;
        proxy_send_timeout    30s;
        proxy_read_timeout    30s;
        proxy_next_upstream   error timeout http_502;
    }

    location = /health {
        access_log off;
        return 200 "ok\n";
    }
}
```

验证输出：

```bash
$ curl -I http://app.example.com/health
HTTP/1.1 200 OK
Content-Type: text/plain
Content-Length: 3
```

### 8.4 限制与限流

```nginx
http {
    # 按客户端 IP 限制请求速率：平均 10 请求/秒
    limit_req_zone  $binary_remote_addr zone=req_one:10m rate=10r/s;
    # 按客户端 IP 限制并发连接数
    limit_conn_zone $binary_remote_addr zone=conn_one:10m;

    server {
        location /login {
            limit_req  zone=req_one burst=5 nodelay;
            limit_conn conn_one 3;
            proxy_pass http://backend;
        }

        # 只允许内网访问管理后台
        location /admin/ {
            allow 192.168.0.0/16;
            allow 127.0.0.1;
            deny  all;
            proxy_pass http://backend;
        }
    }
}
```

说明：`$binary_remote_addr` 比 `$remote_addr` 更省内存（4 字节 vs 字符串）；`burst` 吸收突发流量；`nodelay` 表示突发额度内的请求立即放行而不是排队。

---

## 九、配置验证与排错方法

```bash
nginx -t            # 语法与语义检查，不启动服务
nginx -T            # 检查并打印 include 展开后的完整配置
nginx -v            # 版本
nginx -V            # 版本 + 编译参数（确认模块是否编入）
nginx -s reload     # 平滑重载
nginx -s reopen     # 重新打开日志文件（配合日志轮转）
nginx -s quit       # 优雅停止
nginx -s stop       # 立即停止
```

排错流程建议固定为：

1. **改完先 `nginx -t`**。报错会给出文件名与行号，常见错误是漏分号、括号不配对、指令放错上下文、引用了不存在的变量。
2. **确认实际生效的配置**：`nginx -T` 把 include 展开后的全文打印出来，比逐个文件翻找可靠。
3. **看 error_log**：把级别临时调成 `info` 或 `warn`，重放请求后看具体原因（如 `Permission denied`、`upstream timed out`、`no live upstreams`）。
4. **看 access_log**：加上 `$request_time`、`$upstream_response_time`、`$upstream_addr`、`$upstream_status`，一次请求的「谁处理的、慢在哪」一目了然。
5. **确认文件权限**：`user` 指定的账号要对站点目录有 `x`（穿越）与 `r`（读取）权限，对日志与缓存目录有写权限。
6. **确认模块可用**：`nginx -V` 里没有 `--with-http_ssl_module` 就配不了 HTTPS，reload 会直接失败。

```mermaid
flowchart TD
    A[改完配置 行为不符合预期] --> B[nginx -t]
    B -->|报错| C[按文件+行号修<br/>漏分号 / 括号 / 指令放错上下文]
    B -->|通过| D[nginx -s reload]
    C --> B
    D --> E[nginx -T 打印展开 include 后的完整配置]
    E --> F{问题类型?}
    F -->|不生效| G[确认是否被后加载的 include 覆盖<br/>或数组型指令并存]
    F -->|404| H[查 root/alias 路径<br/>proxy_pass 斜杠 / 文件权限]
    F -->|403| I[user 对站点目录缺 x/r 权限]
    F -->|413| J[调大 client_max_body_size<br/>注意内层覆盖]
    F -->|502/504| K[看 error_log<br/>后端存活 / 超时设置]
    G --> L[看 error_log 临时调 info/warn]
    H --> L
    I --> L
    J --> L
    K --> L
    L --> M[access_log 加 $request_time<br/>$upstream_response_time 复现定位]
```

图解说明：

- `nginx -t` 是第一道闸门，任何改动都必须先过它再 reload，避免把线上配置改坏。
- `nginx -T` 解决「我以为生效的配置」与「实际生效的配置」不一致的问题，尤其是多文件 include 的场景。
- 状态码是分类器：404 查路径、403 查权限、413 查大小限制、502/504 查后端与超时。
- 最后一步永远是日志：`$request_time` 与 `$upstream_response_time` 的差值能直接回答「慢在 Nginx 还是慢在后端」。

---

## 十、常见问题与注意事项

1. **改了配置不生效**
   最常见是忘了 `nginx -s reload`；其次是配置被后加载的 `include` 文件覆盖（数组型指令会并存），或浏览器/CDN 缓存了旧资源。

2. **404 而文件确实存在**
   多半是 `root`/`alias` 路径拼错、root 相对路径解析到了 prefix 目录之外，或权限不足（权限问题通常返回 403，但也可能表现为 404）。

3. **`proxy_pass` 末尾斜杠**
   无 URI 与带 `/` 的转发行为不同（见 7.7），这是反向代理最高频的坑。

4. **后端拿不到真实 IP**
   需要显式 `proxy_set_header X-Real-IP $remote_addr;` 与 `X-Forwarded-For`；若 Nginx 前面还有 CDN/LB，要启用 `realip` 模块并配置 `set_real_ip_from` / `real_ip_header`。

5. **`add_header` 在 location 里「神秘消失」**
   内层 location 一旦写了自己的 `add_header`，外层（http/server）的 `add_header` 在该 location 下全部失效，需要把需要保留的头在内层重新写一遍。

6. **正则 location 顺序**
   多个正则并存时「先写先赢」。把宽泛的正则（如 `~ \.(js|css)?$`）写在前面会截走本该由前缀处理的请求。

7. **上传大文件 413**
   调大 `client_max_body_size`；同时注意内层 location 覆盖问题，以及后端应用自身的限制（如 PHP 的 `upload_max_filesize`、`post_max_size`）。

8. **`if` 指令的坑**
   只在 `if ($variable)` 形式下相对安全；`if` 里用 `proxy_pass`、`try_files`、`add_header` 等常产生意外结果。**优先用 `return`、`try_files`、`map`、`error_page`**。

9. **`autoindex on` 泄露目录**
   只在内网文件共享场景使用，生产站点关闭。

10. **指令的版本差异**
    `ssl on;`（已废弃/移除）、`listen 443 default ssl;` 中的 `default`（被 `default_server` 取代）、`limit_zone`（被 `limit_conn_zone`/`limit_req_zone` 取代）、`listen ... http2`（较新版本改用 `http2 on;`）等。**升级前务必对照目标版本的官方文档**，并在测试环境回归验证。

11. **生产环境少写「聪明」的规则**
    每多一条 rewrite、每个 if 都增加排障成本。配置要可读、可继承、可回滚；多站点用 `include` 拆分，公共部分放 `http` 块。

---

## 十一、小结

- 配置文件由 **main / events / http（→ upstream、server → location）** 四层上下文构成；`events` 必须有，`location` 只能写在 `server` 里，相对路径相对 **prefix** 解析。
- 指令分简单指令（`;` 结尾）与块指令（`{ }`）；多数指令「内层覆盖外层」，但 `add_header`、`access_log`、`listen` 等数组型指令是「并存」，`add_header` 在内层出现时还会让外层失效。
- 变量以 `$` 开头；`$uri`（规范化、可被 rewrite 改写）与 `$request_uri`（原始值）的区别是高频坑；`map` 比 `if` 更安全。
- `location` 匹配顺序：**精确 `=` → 最长前缀（带 `^~` 则止步）→ 正则按书写顺序首个命中 → 普通前缀最长**。
- `root` 追加 URI、`alias` 替换前缀；`try_files` 做「文件 → 目录 → 兜底」；`proxy_pass` 末尾斜杠决定是否替换前缀。
- 性能相关旋钮集中在 http 块：`sendfile`/`tcp_nopush`/`tcp_nodelay`/`keepalive_timeout`/各类 `*_buffer_size`/`client_max_body_size`/`gzip_*`；并发上限 ≈ `worker_processes × worker_connections`，且受 `worker_rlimit_nofile` 与系统 `ulimit -n` 制约。
- 操作铁律：**改配置 → `nginx -t` → `nginx -s reload`**；排障用 `nginx -T` 看最终配置、看 `error_log`（临时调低级别）、在 `access_log` 里加 `$request_time` 与 `$upstream_response_time`。
- 指令随版本演进，任何参数都**以你所用版本的官方文档为准**，升级时先在测试环境回归验证。

## 相关笔记

- [nginx-https](nginx-https.md)
- [nginx-linux安装配置](nginx-linux-install-config.md)
- [nginx-为什么选择 nginx](nginx-why-choose-nginx.md)
- [nginx-介绍](nginx-introduction.md)
- [nginx-配置文件详解](nginx-config-file-explained.md)
