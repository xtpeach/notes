---
title: Nginx<Linux安装配置>
notebook: 专业技能
section: Nginx
source: OneNote 本地全文索引导出
---

# Nginx<Linux安装配置>

> **一句话**：源码安装 Nginx = 装依赖（工具链 + PCRE + zlib + OpenSSL）→ `configure` 定模块与路径 → `make && make install` → 建低权限用户 → 写配置 → `nginx -t` → 启动；日常口诀是「改配置 → `-t` → `-s reload`」。

Nginx<Linux安装配置>

Nginx（"engine x"）是一款由俄罗斯的程序设计师 Igor Sysoev 所开发高性能的 Web 和 反向代理 服务器，也是一个 IMAP/POP3/SMTP 代理服务器。在高连接并发的情况下，Nginx 是 Apache 服务器不错的替代品。

## 〇、背景与两种安装路线

在 Linux 上装 Nginx 有两条路：

| 方式 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 包管理器 | `yum`/`dnf`/`apt` 直接安装 | 快、升级省心、自带 systemd 单元 | 模块由发行版决定，版本通常偏旧 |
| 源码编译 | 下载源码 `./configure && make && make install` | 模块与参数完全可控，可按需裁剪 | 步骤多，依赖要自己装，升级需重编译 |

两条路线与依赖对应关系：

```mermaid
flowchart TD
    A[在 Linux 上装 Nginx] --> B{选哪条路?}
    B -->|包管理器| C[yum / dnf / apt install nginx]
    C --> C1[快、自带 systemd 单元、依赖自动解决]
    C --> C2[模块与版本由发行版决定，通常偏旧]
    B -->|源码编译| D[准备依赖]
    D --> D1[编译工具链<br/>gcc / make / libtool]
    D --> D2[PCRE<br/>提供 rewrite 正则]
    D --> D3[zlib<br/>提供 gzip 压缩]
    D --> D4[OpenSSL<br/>提供 HTTPS]
    D1 --> E[./configure --prefix=... --with-xxx]
    D2 --> E
    D3 --> E
    D4 --> E
    E --> F[make]
    F --> G[make install]
    G --> H[建 www 用户/组]
    H --> I[写 nginx.conf]
    I --> J[nginx -t 语法检查]
    J -->|syntax is ok| K[启动 nginx]
    J -->|报错| I
    K --> L[ps / curl -I / ss -lntp 验证]
```

图解说明：

- 两条路线的差别只在「谁决定模块与版本」：包管理器由发行版决定，源码编译由你的 `configure` 参数决定。
- 三个依赖各管一项能力：没有 PCRE 就没有 `rewrite`，没有 zlib 就没有 gzip，没有 OpenSSL 就无法配 HTTPS（会报 `the "ssl" parameter requires ngx_http_ssl_module`）。
- `configure` 是唯一一个「决定一切」的步骤：安装路径、启用模块、依赖位置都在这一步定死，之后用 `nginx -V` 回看。
- `nginx -t` 是启动前的最后一道闸：它只做检查不启动服务，通过了再启动才安全。

本篇笔记记录的是**源码编译安装**的完整过程，这是最贴近底层理解的一条路：它能让你看清 Nginx 到底依赖了什么、开启了哪些模块、配置文件装在哪里。原文使用的版本（PCRE 8.35、Nginx 1.6.2）是当时的版本，**实际使用时请换成当前稳定版本**，具体行为与可选项以对应版本为准。

编译安装要准备三样东西：

- **编译工具链**：gcc、make、libtool；
- **PCRE**：让 Nginx 支持 `rewrite` 等正则功能（新版 Nginx 也可选 PCRE2）；
- **zlib**：让 Nginx 支持 gzip 压缩；
- **OpenSSL**：让 Nginx 支持 HTTPS（`--with-http_ssl_module`）。

---

## 1. 安装编译工具及库文件

```bash
yum -y install make zlib zlib-devel gcc-c++ libtool  openssl openssl-devel
```

说明：

- `make`、`gcc-c++`、`libtool` 是编译工具链；
- `zlib` / `zlib-devel` 提供压缩库，供 gzip 模块使用；
- `openssl` / `openssl-devel` 提供加密库，供 SSL 模块使用；
- 如果要启用 rewrite，还需要 PCRE 的开发包（`pcre-devel`）；原文选择**单独源码编译 PCRE**，下面第 2 步即为此。
- 在 Debian/Ubuntu 上对应的包名不同（`build-essential`、`zlib1g-dev`、`libpcre3-dev`/`libpcre2-dev`、`libssl-dev`），`apt-get install` 即可。

---

## 2. 首先要安装 PCRE（PCRE 作用是让 Nginx 支持 Rewrite 功能）

### （1）下载 PCRE 安装包

下载地址：`http://downloads.sourceforge.net/project/pcre/pcre/8.35/pcre-8.35.tar.gz`

```bash
[root@bogon src]# wget http://downloads.sourceforge.net/project/pcre/pcre/8.35/pcre-8.35.tar.gz
```

> 提示：老版本源码包的下载地址可能已经失效或被重定向，实际操作时建议从 PCRE 官方站点获取当前版本。较新的 Nginx 也支持 PCRE2（`--with-pcre2`），具体以版本为准。

### （2）解压安装包

```bash
[root@bogon src]# tar zxvf pcre-8.35.tar.gz
```

`tar zxvf` 中 `z` 表示 gzip 压缩、`x` 表示解压、`v` 显示过程、`f` 指定文件。新版 tar 通常可以省略 `z`，会自动识别压缩格式。

### （3）进入安装包目录

```bash
[root@bogon src]# cd pcre-8.35
```

### （4）编译安装

```bash
[root@bogon pcre-8.35]# ./configure
[root@bogon pcre-8.35]# make && make install
```

这是经典的「configure → make → make install」三步：

- `./configure` 检查系统环境、生成 Makefile；
- `make` 编译源码；
- `make install` 把产物安装到系统目录（默认前缀 `/usr/local`）。

`&&` 表示前一条成功才执行后一条，避免编译失败还继续安装。

### （5）查看 pcre 版本

```bash
[root@bogon pcre-8.35]# pcre-config --version
```

能正常输出版本号，说明 PCRE 安装成功、Nginx 后续能通过 `--with-pcre` 找到它。

> 补充：如果只是想让 Nginx 支持 rewrite，直接 `yum -y install pcre pcre-devel` 通常就够了，不必源码编译；源码编译 PCRE 的价值在于需要指定特定版本或做定制裁剪时。

---

## 3. 安装 Nginx

### （1）下载 Nginx

下载地址：`http://nginx.org/download/nginx-1.6.2.tar.gz`

```bash
[root@bogon src]# wget http://nginx.org/download/nginx-1.6.2.tar.gz
```

### （2）解压安装包

```bash
[root@bogon src]# tar zxvf nginx-1.6.2.tar.gz
```

### （3）进入安装包目录

```bash
[root@bogon src]# cd nginx-1.6.2
```

### （4）编译安装

```bash
[root@bogon nginx-1.6.2]# ./configure --prefix=/usr/local/nginx --with-http_stub_status_module --with-http_ssl_module --with-pcre=/home/pcre-8.35
[root@bogon nginx-1.6.2]# make
[root@bogon nginx-1.6.2]# make install
```

各参数含义：

- `--prefix=/usr/local/nginx`：安装根目录。配置文件在 `conf/`，二进制在 `sbin/`，日志在 `logs/`，默认站点在 `html/`。
- `--with-http_stub_status_module`：启用状态统计模块，配置 `stub_status on;` 后可以通过一个 URL 查看连接数、请求数等指标（运维监控常用）。
- `--with-http_ssl_module`：启用 SSL/TLS 模块，没有它就无法配置 HTTPS（会报 `the "ssl" parameter requires ngx_http_ssl_module`）。
- `--with-pcre=/home/pcre-8.35`：指向 **PCRE 源码目录**（注意是源码目录，不是安装目录）。如果 PCRE 已通过系统包安装，这项通常可以省略。

```text
--prefix=/usr/local/nginx 决定的安装目录树

  /usr/local/nginx/                     ← --prefix（安装根）
  ├── conf/                             ← 配置文件
  │   ├── nginx.conf                    ← 主配置（user / events / http）
  │   ├── mime.types                    ← 扩展名 → Content-Type 映射
  │   ├── fastcgi.conf                  ← fastcgi_param 定义
  │   ├── fastcgi_params
  │   └── (include 进来的其他 .conf)
  ├── sbin/
  │   └── nginx                         ← 二进制（启动 / -t / -V / -s 都在这）
  ├── logs/
  │   ├── access.log                    ← 访问日志
  │   ├── error.log                     ← 错误日志（级别由 error_log 决定）
  │   └── nginx.pid                    ← 主进程 PID（kill / systemd 用）
  └── html/
      ├── index.html                    ← 默认首页
      └── 50x.html                      ← 默认错误页

  注意：正文配置里写的是 /usr/local/webserver/nginx（另一份资料的路径），
        与 --prefix 的 /usr/local/nginx 不一致 —— 实际部署时必须统一为一个前缀。
```

图解说明：

- `--prefix` 决定整棵目录树的位置，日志、PID、站点目录全都挂在它下面，所以前缀写错会导致「配置指向不存在的目录」。
- `conf/` 是唯一需要日常修改的地方；`sbin/nginx` 是所有命令行操作的入口。
- `logs/nginx.pid` 是 `kill -HUP $(cat nginx.pid)` 这类操作的前提，路径必须与 `pid` 指令一致。
- 原文里 `--prefix` 与配置文件路径不一致（`/usr/local/nginx` vs `/usr/local/webserver/nginx`），是拼接资料留下的痕迹，部署时务必统一。

configure 结束后会打印一份摘要（路径、日志位置、启用的模块），留意其中是否出现错误或「not found」，有问题应先解决再 `make`。`make` 结束后可以检查 `objs/nginx` 是否生成；`make install` 会创建 `--prefix` 指定的目录树。

### （5）查看 nginx 版本

```bash
[root@bogon nginx-1.6.2]# /usr/local/nginx/sbin/   ./nginx -v
```

> 原文命令里 `sbin/` 后面多写了 `./`（写作 `sbin/   ./nginx`），实际执行时写 `/usr/local/nginx/sbin/nginx -v` 即可。

两个容易混淆的选项：

```bash
nginx -v   # 只输出版本号，例如 nginx/1.6.2
nginx -V   # 大写 V：版本号 + 编译器版本 + configure arguments（所有编译参数与模块）
```

`nginx -V` 是排查「模块到底有没有编进去」的标准手段，后续要补模块时也要先看它。

### 补充：常用 configure 参数

除原文用到的几个，实际生产中常见的还有：

```text
--user=www --group=www        指定运行用户/组（也可在 nginx.conf 里用 user 指令）
--with-http_gzip_static_module  支持预压缩静态文件
--with-http_realip_module     支持从 X-Forwarded-For 还原真实客户端 IP（前面有 CDN/LB 时必备）
--with-http_v2_module         支持 HTTP/2（较新版本；老版本是 --with-http_spdy_module）
--with-http_stub_status_module 状态统计
--with-http_ssl_module        HTTPS
--with-pcre-jit               利用 PCRE JIT 提升正则性能
--with-stream                 四层（TCP/UDP）代理能力
--add-module=/path/to/module  编译第三方模块
```

---

## 4. Nginx 配置

### 创建 Nginx 运行使用的用户 www

```bash
[root@bogon conf]# /usr/sbin/groupadd www
[root@bogon conf]# /usr/sbin/useradd -g www www
```

为什么不用 root 直接跑 Nginx？主进程以 root 启动后，会把 worker 进程降权到 `user` 指令指定的用户（这里是 `www`）。这样即使 Web 层出现漏洞，攻击者拿到的也只是低权限用户，无法直接控制整机。`-g www` 指定该用户的主组为 www。

> 提示：很多发行版上 `groupadd`/`useradd` 直接在 PATH 里即可调用，无需写全路径；`useradd` 建议加上 `-s /sbin/nologin`（或 `/usr/sbin/nologin`）与 `-M`（不建家目录），让这个账号只能被程序使用、不能登录。

### 配置 nginx.conf

将 `/usr/local/webserver/nginx/conf/nginx.conf` 替换为以下内容：

```bash
[root@bogon conf]#  cat /usr/local/webserver/nginx/conf/nginx.conf
```

```nginx
user www www;
worker_processes 2; #设置值和CPU核心数一致
error_log /usr/local/webserver/nginx/logs/nginx_error.log crit; #日志位置和日志级别
pid /usr/local/webserver/nginx/nginx.pid;
#Specifies the value for maximum file descriptors that can be opened by this process.
worker_rlimit_nofile 65535;
events
{
  use epoll;
  worker_connections 65535;
}
http
{
  include mime.types;
  default_type application/octet-stream;
  log_format main  '$remote_addr - $remote_user [$time_local] "$request" '
               '$status $body_bytes_sent "$http_referer" '
               '"$http_user_agent" $http_x_forwarded_for';

  #charset gb2312;

  server_names_hash_bucket_size 128;
  client_header_buffer_size 32k;
  large_client_header_buffers 4 32k;
  client_max_body_size 8m;

  sendfile on;
  tcp_nopush on;
  keepalive_timeout 60;
  tcp_nodelay on;
  fastcgi_connect_timeout 300;
  fastcgi_send_timeout 300;
  fastcgi_read_timeout 300;
  fastcgi_buffer_size 64k;
  fastcgi_buffers 4 64k;
  fastcgi_busy_buffers_size 128k;
  fastcgi_temp_file_write_size 128k;
  gzip on;
  gzip_min_length 1k;
  gzip_buffers 4 16k;
  gzip_http_version 1.0;
  gzip_comp_level 2;
  gzip_types text/plain application/x-javascript text/css application/xml;
  gzip_vary on;

  #limit_zone crawler $binary_remote_addr 10m;
  #下面是server虚拟主机的配置
  server
  {
    listen 80;#监听端口
    server_name localhost;#域名
    index index.html index.htm index.php;
    root /usr/local/webserver/nginx/html;#站点目录
      location ~ .*\.(php|php5)?$
    {
      #fastcgi_pass unix:/tmp/php-cgi.sock;
      fastcgi_pass 127.0.0.1:9000;
      fastcgi_index index.php;
      include fastcgi.conf;
    }
    location ~ .*\.(gif|jpg|jpeg|png|bmp|swf|ico)$
    {
      expires 30d;
  # access_log off;
    }
    location ~ .*\.(js|css)?$
    {
      expires 15d;
   # access_log off;
    }
    access_log off;
  }

}
```

```text
上面这份 nginx.conf 的层级结构（指令从外到内逐层继承）

  全局（main 上下文）
  │  user www www;              ← worker 运行身份
  │  worker_processes 2;        ← worker 数（≈ CPU 核心数）
  │  error_log ... crit;        ← 错误日志路径 + 级别
  │  pid .../nginx.pid;         ← 主进程 PID 文件
  │  worker_rlimit_nofile 65535;← 单 worker 文件描述符上限（配合 ulimit -n）
  │
  ├── events {                  ← 事件模型与连接上限
  │      use epoll;             ← Linux 2.6+ 用 epoll，BSD 用 kqueue
  │      worker_connections 65535;
  │    }
  │
  └── http {                    ← 所有 HTTP 相关配置
       │  include mime.types;   ← 扩展名 → Content-Type
       │  default_type ...;
       │  log_format main ...;  ← 定义访问日志格式
       │  sendfile / tcp_nopush / tcp_nodelay / keepalive_timeout
       │  client_*_buffer_size / client_max_body_size   ← 请求头与请求体上限
       │  fastcgi_*            ← 与 PHP-FPM 协作的超时与缓冲
       │  gzip_*               ← 压缩开关、级别、类型
       │
       └── server {             ← 一个虚拟主机
            │  listen 80;
            │  server_name localhost;
            │  root .../html;   ← 站点根目录
            │  index ...;       ← 默认首页
            │  access_log off;
            │
            ├── location ~ .*\.(php|php5)?$ {   ← 正则：PHP 交给 FastCGI
            │      fastcgi_pass 127.0.0.1:9000;
            │      include fastcgi.conf;
            │    }
            ├── location ~ .*\.(gif|jpg|...)$ {  ← 正则：图片缓存 30d
            │      expires 30d;
            │    }
            └── location ~ .*\.(js|css)?$ {     ← 正则：JS/CSS 缓存 15d
                   expires 15d;
                 }
  }

  并发上限估算: worker_processes × worker_connections
              = 2 × 65535 ≈ 13 万（理论值，实际受 fd 上限与内存限制）
```

图解说明：

- 层级是 `全局 → events / http → server → location`，内层没写的指令继承外层的值，所以排查时要问「实际生效的是哪一层」。
- `events` 块管的是**单个 worker 怎么接连接**，`http` 块管的是**请求怎么处理**，两者是并列关系而非嵌套。
- `location` 用正则按扩展名分流：PHP 交给 FastCGI，静态资源直接由 Nginx 返回并加 `expires`，这就是最简单的动静分离。
- `worker_connections` 是「每 worker」的连接数，不是整机总数；理论并发上限要乘以 `worker_processes`，且必须与系统 `ulimit -n` 对齐。

逐块解读：

**全局块**

- `user www www;`：worker 进程运行的用户与组，对应上面创建的账号。
- `worker_processes 2;`：worker 进程数，一般设为 CPU 核心数；也可以写 `auto` 让 Nginx 自动探测。
- `error_log ... crit;`：错误日志路径与级别。级别从低到高为 `debug < info < notice < warn < error < crit < alert < emerg`，级别越高记录越少。`crit` 意味着只记录严重错误，排查问题时通常临时调低到 `info` 或 `warn`。
- `pid ...`：主进程 PID 文件路径，systemd、`kill`、平滑重启脚本都会用到。
- `worker_rlimit_nofile 65535;`：单个 worker 可打开的文件描述符上限，需与系统的 `ulimit -n` 协调（`ulimit -n` 也要相应调大，否则该项不生效）。

**events 块**

- `use epoll;`：指定事件模型。Linux 2.6+ 用 epoll，FreeBSD/BSD 用 kqueue。Nginx 通常会自动选择最优模型，显式写只是更明确。
- `worker_connections 65535;`：单个 worker 的最大连接数。理论并发上限 ≈ `worker_processes × worker_connections`，但受文件描述符与内存限制。

**http 块**

- `include mime.types;` + `default_type application/octet-stream;`：按扩展名映射 Content-Type，未知类型按二进制流下发。
- `log_format main ...`：定义名为 `main` 的访问日志格式。字段含义见下表。
- `server_names_hash_bucket_size 128;`：保存 `server_name` 的哈希表桶大小，域名多或很长时需要调大，否则启动会报 `could not build server_names_hash`。
- `client_header_buffer_size 32k;` / `large_client_header_buffers 4 32k;`：请求头缓冲区。前者用于普通请求头，后者用于超长请求头（例如带很长 Cookie 或超长 URL）。常见错误 `414 Request-URI Too Large`、`400 Bad Request` 就与它们有关。
- `client_max_body_size 8m;`：允许上传的最大请求体。超过会返回 `413 Request Entity Too Large`，上传大文件时必须调大。
- `sendfile on;`：使用零拷贝方式发送文件，减少内核态/用户态数据拷贝，静态文件服务必开。
- `tcp_nopush on;` / `tcp_nodelay on;`：前者让响应头与文件内容尽量在一次报文中发出（配合 sendfile），后者禁用 Nagle 算法以降低小包延迟。两者同时开启是常见组合。
- `keepalive_timeout 60;`：长连接保持时间（秒），避免频繁三次握手。
- `fastcgi_*`：与 PHP-FPM 协作的超时与缓冲参数。`fastcgi_connect_timeout` 是连接超时，`send`/`read` 是发送与读取超时；`fastcgi_buffers` 是读取响应的缓冲区数量与大小，`busy_buffers_size` 是繁忙时的缓冲上限，`temp_file_write_size` 是写临时文件时的大小。
- `gzip_*`：压缩配置。`gzip_min_length 1k` 表示小于 1KB 不压缩（压缩收益低）；`gzip_comp_level 2` 是压缩级别（1–9，级别越高体积越小但越耗 CPU）；`gzip_types` 指定要压缩的 MIME 类型（注意 gzip 默认已包含 `text/html`，不必重复写）；`gzip_vary on` 会在响应头加 `Vary: Accept-Encoding`，让 CDN/代理正确缓存压缩与未压缩两份副本。
- `#limit_zone crawler $binary_remote_addr 10m;`：注释掉的限流配置。`limit_zone` 是老版本的指令，新版本已被 `limit_conn_zone` / `limit_req_zone` 取代，**以具体版本为准**。

**server 块（虚拟主机）**

- `listen 80;`、`server_name localhost;`、`root .../html;`、`index ...`：监听端口、域名、站点根目录与默认首页。
- `location ~ .*\.(php|php5)?$`：正则匹配 PHP 请求，交给 FastCGI。注意 `?` 让扩展名可省略，语义较宽；更精确的写法是 `location ~ \.php$`。
- `fastcgi_pass 127.0.0.1:9000;`（或 unix socket）：指向 PHP-FPM。走 Unix socket 性能更好但需权限正确；走 TCP 便于跨机。
- `include fastcgi.conf;`：引入 FastCGI 参数文件（定义了 `fastcgi_param`，如 `SCRIPT_FILENAME`）。
- 图片、JS/CSS 的 `location` 里用 `expires 30d;` / `15d;` 设置浏览器缓存（对应响应头 `Expires` 与 `Cache-Control: max-age=`），能显著减少重复请求。
- `access_log off;`：关闭该虚拟主机的访问日志；调试时建议先打开以确认请求命中情况。

**log_format 中的变量**

| 变量 | 含义 |
| --- | --- |
| `$remote_addr` | 客户端 IP |
| `$remote_user` | 客户端用户名（基本认证时才有值） |
| `$time_local` | 本地时间 |
| `$request` | 请求行（方法 + URI + 协议） |
| `$status` | 响应状态码 |
| `$body_bytes_sent` | 响应体字节数（不含响应头） |
| `$http_referer` | 来源页面 |
| `$http_user_agent` | 客户端 UA |
| `$http_x_forwarded_for` | 代理链上记录的真实客户端 IP |

### 检查配置文件 nginx.conf 的正确性

```bash
[root@bogon conf]# /usr/local/webserver/nginx/sbin/nginx -t
```

`nginx -t` 只做语法与语义检查、不会真正启动服务。输出 `syntax is ok` 与 `test is successful` 才算通过。若报错，会给出文件路径与行号，按提示修正即可。**修改配置后务必先 `-t` 再 reload**，这是避免线上事故的第一道防线。

---

## 5. 启动 Nginx

Nginx 启动命令如下：

```bash
[root@bogon conf]# /usr/local/webserver/nginx/sbin/nginx
```

启动后建议立刻验证：

```bash
# 检查进程是否存在
ps aux | grep nginx
# 本机请求
curl -I http://127.0.0.1/
# 查看监听端口
ss -lntp | grep 80        # 或 netstat -lntp | grep 80
```

正常情况下能看到 1 个 master 进程和 N 个 worker 进程，80 端口处于 LISTEN，`curl -I` 返回 `HTTP/1.1 200 OK`。

---

## 6. Nginx 其他命令

```bash
/usr/local/webserver/nginx/sbin/nginx -s reload             # 重新载入配置文件
/usr/local/webserver/nginx/sbin/nginx -s reopen            # 重启 Nginx
/usr/local/webserver/nginx/sbin/nginx -s stop                 # 停止 Nginx
```

关于这三个信号：

- `reload`：**平滑重载**。主进程读取新配置并启动新的 worker，同时让旧 worker 处理完手头请求后退出，客户端无感。前提是新配置通过 `nginx -t`。
- `reopen`：重新打开日志文件（不是「重启」）。它常用于日志轮转：`mv access.log access.log.1 && nginx -s reopen` 之后 Nginx 会写新文件，旧文件句柄被释放。
- `stop`：立即停止，不等待存量请求完成，属于「快停」。

```mermaid
sequenceDiagram
    participant U as 运维
    participant M as master 进程
    participant W1 as 旧 worker
    participant W2 as 新 worker
    Note over U,W2: 改完配置后的标准动作
    U->>M: nginx -t （只检查，不启动）
    M-->>U: syntax is ok / test is successful
    U->>M: nginx -s reload （= kill -HUP pid）
    M->>M: 校验新配置
    M->>W2: fork 一批新 worker
    M->>W1: 通知优雅退出
    W1-->>M: 处理完手头请求后退出
    Note over W1,W2: 期间新旧 worker 并存，客户端连接不中断
    Note over U,W2: 其他信号
    U->>M: nginx -s reopen （= USR1）
    M->>M: 重新打开日志文件（配合 mv 做日志轮转）
    U->>M: nginx -s quit （= SIGQUIT 优雅停止）
    U->>M: nginx -s stop （= SIGTERM 立即停止）
```

图解说明：

- `reload` 的本质是「新旧 worker 并存过渡」：新配置由新 worker 承载，旧 worker 把手头的请求做完再退出，所以客户端无感。
- `reload` 不会重新读取启动时一次性确定的东西（`pid` 路径、`user`、监听端口绑定），改这些必须完整重启。
- `reopen` 不是「重启」，而是重新打开日志文件句柄——`mv access.log access.log.1 && nginx -s reopen` 是标准的日志轮转做法。
- `quit`（优雅）与 `stop`（立即）的区别就是「等不等存量请求」；停机应优先用 `quit`。

另外两个常用信号：

```bash
nginx -s quit     # 优雅停止：处理完当前请求后退出（推荐用于停机）
nginx -s reload   # 等价于 kill -HUP <master_pid>
```

`stop` 与 `quit` 的区别：`stop` 是 `SIGTERM`（立即），`quit` 是 `SIGQUIT`（优雅）。发信号也可以直接用 `kill`：`kill -HUP $(cat /usr/local/nginx/nginx.pid)`。

常用命令汇总：

| 命令 | 作用 |
| --- | --- |
| `nginx` | 启动 |
| `nginx -t` | 检查配置语法 |
| `nginx -T` | 检查配置并把完整配置打印出来（排查 include 展开后的实际配置） |
| `nginx -v` / `-V` | 版本 / 版本 + 编译参数 |
| `nginx -s reload` | 平滑重载配置 |
| `nginx -s reopen` | 重新打开日志 |
| `nginx -s quit` | 优雅停止 |
| `nginx -s stop` | 立即停止 |
| `nginx -c /path/nginx.conf` | 指定配置文件启动 |

---

## 七、常见问题与注意事项

报错与症状归类速查：

```mermaid
flowchart TD
    A[启动 / 访问异常] --> B{发生在哪个阶段?}
    B -->|启动时报 emerg| C{报错关键词?}
    C -->|getpwnam www failed| C1[user 指令指向的账号不存在<br/>groupadd / useradd 或改 user]
    C -->|could not build server_names_hash| C2[域名太多或太长<br/>调大 server_names_hash_bucket_size]
    C -->|bind to 0.0.0.0:80 failed<br/>Address already in use| C3[端口被占<br/>ss -lntp 找到占用进程并停掉]
    B -->|启动正常，访问报错| D{HTTP 状态码?}
    D -->|403 Forbidden| D1[目录/文件对 www 无 r/x 权限<br/>或缺 index 且未开 autoindex]
    D -->|502 Bad Gateway| D2[上游没起来<br/>PHP-FPM 状态 / 端口 socket 不一致 / 权限]
    D -->|413 Request Entity Too Large| D3[超过 client_max_body_size<br/>注意 http/server/location 三层取最内层]
    D -->|414 / 400| D4[请求头或 URI 过长<br/>调 client_header_buffer_size / large_client_header_buffers]
    B -->|配置改了不生效| E[忘了 reload / 被 include 覆盖 / 浏览器缓存]
    E --> E1[nginx -T 看最终生效的完整配置]
    D2 --> F[看 error.log 里的 connect failed 具体信息]
```

图解说明：

- 先按「启动阶段 / 运行阶段」分流：启动期的 `emerg` 报错都是配置或环境问题，运行期才看 HTTP 状态码。
- 三个启动期报错各有唯一原因，修法都很确定，不需要反复试。
- `403` 在 Nginx 场景下**九成是权限而非配置**，因为 worker 跑在 `www` 用户下，用 `ls -ld` 逐级检查父目录的 `x` 权限。
- 「改了不生效」最有效的手段是 `nginx -T`：它会打印 include 展开后的完整配置，直接看实际生效的是哪一份。

1. **`nginx: [emerg] getpwnam("www") failed`**
   配置里的 `user www www;` 对应的系统用户不存在。执行第 4 步的 `groupadd`/`useradd`，或把 `user` 改成已有用户。

2. **`could not build server_names_hash, you should increase server_names_hash_bucket_size`**
   `server_name` 太长或数量太多，调大 `server_names_hash_bucket_size`（如 128、512）。

3. **`bind() to 0.0.0.0:80 failed (98: Address already in use)`**
   端口被占用。`ss -lntp | grep 80` 找到占用进程（可能是 Apache、旧 Nginx 实例），停掉后再启动。

4. **`403 Forbidden`**
   最常见是权限问题：站点目录及其父目录对 `www` 用户没有 `x` 权限，或文件没有 `r` 权限；也可能是缺少 `index` 文件且未开启 `autoindex`。用 `ls -ld` 逐级检查，或临时 `chmod -R 755` 验证。

5. **`502 Bad Gateway`（PHP 场景）**
   PHP-FPM 没启动、端口/ socket 不一致、socket 权限不足。检查 `php-fpm` 状态与 `fastcgi_pass` 是否对应；`error_log` 里会给出更具体的 `connect() failed` 信息。

6. **`413 Request Entity Too Large`**
   上传文件超过 `client_max_body_size`。注意该指令可以出现在 `http`/`server`/`location` 三层，越靠内层优先级越高；还要留意反向代理后端（Tomcat、PHP 自身 `upload_max_filesize`）的限制。

7. **改了配置不生效**
   忘了 `reload`；或配置被 `include` 的其他文件覆盖；或浏览器缓存了旧的静态资源。用 `nginx -T` 看最终生效的完整配置。

8. **权限与安全**
   `user` 不要用 root；日志与站点目录属主应与运行用户匹配；`nginx.conf` 中的 `pid`、日志路径要可写；不要把 `autoindex on` 留在生产环境（会暴露目录结构）。

9. **版本老旧**
   原文的 1.6.2 已是十年前的版本，不应直接用于生产。请选用当前稳定版，并关注安全公告；升级时注意部分指令已改名或废弃（例如 `limit_zone` → `limit_conn_zone`/`limit_req_zone`），**以具体版本的官方文档为准**。

10. **路径不一致**
    原文里同时出现了 `/usr/local/nginx`（`--prefix`）与 `/usr/local/webserver/nginx`（配置文件里的路径），这是从不同资料拼接留下的痕迹。实际部署时请统一为同一个前缀，否则日志、PID、站点目录都会指错地方。

---

## 八、小结

- Nginx 源码安装的依赖是：编译工具链 + PCRE（rewrite）+ zlib（gzip）+ OpenSSL（HTTPS）。原文用 `yum` 装工具库，再单独编译 PCRE。
- 安装流程固定为：`wget` 下载 → `tar zxvf` 解压 → `cd` 进目录 → `./configure`（带 `--prefix`、`--with-http_ssl_module` 等参数）→ `make` → `make install` → `nginx -v` 验证。
- `--prefix` 决定安装位置；`nginx -V` 可回看所有编译参数，是排查「模块有没有编进去」的标准手段。
- 运行时先创建 `www` 用户，worker 以低权限运行；`worker_processes` 一般等于 CPU 核心数，`worker_connections` 与 `worker_rlimit_nofile` 共同决定并发上限。
- `http` 块里的 `sendfile`、`tcp_nopush`、`tcp_nodelay`、`keepalive_timeout`、`gzip_*`、`client_max_body_size`、各类 `*_buffer_size` 是性能与稳定性的关键旋钮；`expires` 用来做静态资源缓存。
- 日常操作口诀：**改配置 → `nginx -t` → `nginx -s reload`**；停机用 `quit`；日志轮转用 `reopen`；版本与模块用 `-v` / `-V`。

## 相关笔记

- [nginx-https](nginx-https.md)
- [nginx-为什么选择 nginx](nginx-why-choose-nginx.md)
- [nginx-介绍](nginx-introduction.md)
- [nginx-配置](nginx-configuration.md)
- [nginx-配置文件详解](nginx-config-file-explained.md)
