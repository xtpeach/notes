---
title: Linux<Nginx安装>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<Nginx安装>

> **一句话**：源码编译 Nginx 的本质是「先用 configure 决定功能与路径，再 make 出二进制」，依赖链是 openssl → pcre → zlib → nginx；编译期没开的模块后面加不回来。

## 安装全景图

```mermaid
flowchart TD
    A[准备编译环境<br/>gcc make] --> B{依赖用系统 devel 包<br/>还是源码编译?}
    B -->|推荐| C[yum install openssl-devel<br/>pcre-devel zlib-devel]
    B -->|离线/定制| D[源码编译 openssl<br/>pcre zlib 到独立前缀]
    C --> E[./configure 决定功能与路径]
    D --> E
    E --> F[make 编译]
    F --> G[make install 安装到 prefix]
    G --> H[nginx -V 看编译参数]
    H --> I[nginx -t 查语法]
    I --> J[启动 / 写 systemd unit]
    J --> K[ps + ss + curl 三重验证]
    K --> L{需要 HTTPS?}
    L -->|是且未开 ssl| M[重新 configure 加<br/>--with-http_ssl_module 重编]
    L -->|否| N[上线]
```

图解说明：

- 整条链路里只有 `./configure` 这一步是「做决定」的，其余都是执行；决定错了只能回头重编。
- 依赖走系统 `-devel` 包还是源码编译，是全流程第一个岔路口，直接决定后面要不要处理 `ldconfig`、CVE 修补等麻烦。
- 验证环节 `nginx -V` / `nginx -t` / `ps + ss + curl` 缺一不可：`-V` 证明模块编进去了，`-t` 证明配置能读，进程与端口证明真的起来了。

## 一、背景：为什么要源码编译 Nginx

Nginx（读作 "engine x"）是一款高性能的 HTTP 服务器与反向代理服务器，同时也常被用作负载均衡器、API 网关、静态资源服务器和 TCP/UDP 代理。它由 Igor Sysoev 于 2002 年开始开发，2004 年发布首个公开版本，采用事件驱动、异步非阻塞的架构，在高并发场景下的内存与 CPU 开销远低于传统的"一请求一线程/进程"模型（如 Apache 的 prefork）。

Nginx 在 Linux 上的安装方式主要有两种：

1. **包管理器安装**：`yum install nginx`（CentOS/RHEL 系）或 `apt-get install nginx`（Debian/Ubuntu）。简单、快速、自带 systemd 单元文件，**绝大多数场景都应优先采用**。
2. **源码编译安装**：本文记录的方式。适用于以下情况：
   - 需要包管理器版本没有提供的模块（如第三方模块 `nginx-rtmp-module`、`headers-more-nginx-module`、`ngx_http_lua_module`）；
   - 需要开启/关闭特定编译参数（如 `--with-http_ssl_module`、`--with-http_v2_module`、`--with-stream`）；
   - 离线环境无法访问 yum 源，但可以拷贝源码包；
   - 需要精确控制安装路径、运行用户、编译选项，以便做成统一的部署基线。

需要说明的是：**从 Nginx 1.9.11 起官方开始提供预编译包**（nginx.org 的 yum/apt 仓库），其中的 `nginx` 包已经内置 SSL、HTTP/2 等常用模块，所以现在"为了 SSL 而源码编译"的需求已经基本消失。源码编译的价值主要在于自定义模块和可控性。

## 二、核心概念与依赖

### 2.1 Nginx 的模块化与编译期决定

Nginx 是**编译期决定功能**的：每个模块（HTTP SSL、gzip、stream、第三方 lua 等）需要在 `./configure` 阶段显式开启（`--with-xxx`）或指定（`--add-module=xxx`）。编译完成后，模块无法动态添加（这一点与 Apache 的 DSO 动态加载机制不同）。因此编译前必须想清楚要哪些能力，否则改需求就要重新编译。

### 2.2 三个经典依赖

原文的编译顺序是 **openssl → pcre → zlib → nginx**，这是 Nginx 源码编译的经典前置依赖顺序：

| 依赖 | 全称/作用 | 为什么 Nginx 需要 |
| --- | --- | --- |
| **OpenSSL** | TLS/SSL 密码学库 | 提供 HTTPS（`http_ssl_module`）、SNI、TLS 1.2/1.3 支持 |
| **PCRE** | Perl Compatible Regular Expressions，兼容 Perl 的正则表达式库 | Nginx 的 `location`、`rewrite`、`server_name` 等指令大量依赖正则匹配 |
| **zlib** | 通用压缩库 | 支撑 `gzip` 压缩响应体、gzip 静态资源传输 |

它们各自的作用与版本注意事项：

**OpenSSL**

- 提供 `libssl`/`libcrypto`，是 HTTPS 的基础。
- 原文使用的是 `openssl-fips-2.0.10`。FIPS 是美国联邦信息处理标准（Federal Information Processing Standards），`openssl-fips` 是面向 OpenSSL 1.0.x 系列的 FIPS 140-2 验证模块，用于构建"符合 FIPS 校验"的加密实现。**这个包只对老版本 OpenSSL（1.0.x）有意义**；OpenSSL 1.1.0 之后 FIPS 支持改为需要商业订阅的 `openssl-fips-2.0.x` 补丁或 OpenSSL 3.x 的 FIPS provider，形态完全不同。因此如果只是要 HTTPS，现代做法是直接用系统自带的 OpenSSL 开发包（`openssl-devel`），不要单独编 `openssl-fips`。具体是否需要 FIPS 取决于合规要求，请以具体版本为准。
- Nginx 的 `--with-http_ssl_module` 需要 OpenSSL 的头文件与库。**默认 `./configure` 不会开启 SSL 模块**，必须显式加 `--with-http_ssl_module`。

**PCRE**

- Nginx 用它做 URI 匹配与重写。
- PCRE 有 8 位和 16 位两个 ABI 体系，Nginx 在较新版本中对 PCRE2 也有支持（具体从哪个版本开始请以具体版本为准）。如果系统已有 `pcre-devel`，通常不必重新编译。
- 缺失时 configure 会报：`./configure: error: the HTTP rewrite module requires the PCRE library.`

**zlib**

- 用于响应体 gzip 压缩。
- 缺失时 configure 会报：`./configure: error: the HTTP gzip module requires the zlib library.`

### 2.2.1 依赖链与「谁依赖谁」

```mermaid
flowchart LR
    subgraph 底层库
      O[OpenSSL<br/>libssl / libcrypto]
      P[PCRE<br/>正则引擎]
      Z[zlib<br/>压缩库]
    end
    subgraph Nginx 编译期探测
      C[./configure]
    end
    O -->|--with-http_ssl_module<br/>或 --with-openssl| C
    P -->|rewrite / location<br/>正则匹配| C
    Z -->|gzip 压缩响应体| C
    C --> M[nginx 二进制<br/>模块已固化]
    M --> R1[https 监听 443]
    M --> R2[location 正则路由]
    M --> R3[gzip on]
```

图解说明：

- 三条依赖是**并列**的底层库，各自对应 Nginx 的一类能力；所谓「顺序」只是编译安装时的先后习惯，不是技术依赖层级。
- `configure` 阶段会逐个探测头文件与库，缺哪个就报哪条 error（PCRE 报 rewrite、zlib 报 gzip），报错信息本身就是在告诉你缺哪个 `-devel` 包。
- 编译产物是**固化**的：二进制里没有的模块，配置文件里写了对应指令就是 `unknown directive`。

### 2.3 用系统开发包还是源码编译依赖

这是实践中最值得先想清楚的问题：

- **推荐**：用系统包管理器的 `-devel` 包，例如 CentOS 上：
  ```bash
  sudo yum install -y gcc make openssl-devel pcre-devel zlib-devel
  ```
  这些包提供的头文件和库在标准路径，Nginx 的 `./configure` 会自动找到，且随系统安全更新一起升级（OpenSSL 的 CVE 修复非常重要，自己编译的 OpenSSL 很容易忘记打补丁）。
- **需要源码编译依赖的场景**：系统太老、依赖版本不满足 Nginx 要求、离线环境、或者确实需要 FIPS 等特殊构建。

原文走的是源码编译依赖的路线，下面完整保留并扩写。

## 三、详细安装过程

### 3.1 准备编译环境

```bash
# 安装编译器与构建工具（CentOS/RHEL）
sudo yum groupinstall -y "Development Tools"
# 或最小化安装
sudo yum install -y gcc make gcc-c++ automake autoconf libtool

# Debian/Ubuntu
sudo apt-get install -y build-essential
```

通常把源码包统一放到 `/usr/local/src`（原文的提示符 `[root@localhost src]#` 说明当时就在 `src` 目录下）：

```bash
mkdir -p /usr/local/src && cd /usr/local/src
```

### 3.2 OpenSSL 安装

```bash
[root@localhost src]# tar zxvf openssl-fips-2.0.10.tar.gz

省略安装内容
[root@localhost src]# cd openssl-fips-2.0.10
[root@localhost openssl-fips-2.0.10]# ./config && make && make install
```

说明：

- `tar zxvf` 等价于 `tar -zxvf`，老写法省略短横线仍可用。
- 这里用的是 `./config`（不是 `./configure`）。OpenSSL 自带的 `config` 脚本更"聪明"，会自动探测平台并选择合适的配置目标（target），这是 OpenSSL 的惯例。
- `&&` 串联三条命令：**前一条成功才执行下一条**。这比写成三行更安全——如果 `./config` 失败，不会继续 `make` 出错乱的产物。
- 安装路径由 `config` 决定（通过 `--prefix` 指定）。不指定时，OpenSSL 1.0.x 的默认前缀是 `/usr/local/ssl`（不同版本可能不同，以具体版本为准）。
- 重要提醒：**不要用自编译的 OpenSSL 覆盖系统 OpenSSL**。系统里大量工具（ssh、yum、curl、python）都链接系统的 `libssl`/`libcrypto`，覆盖后可能让整个系统无法远程登录。安全的做法是装到独立前缀（如 `/opt/openssl-fips`），Nginx 编译时用 `--with-openssl=/opt/openssl-fips` 指向它。

验证：

```bash
# 看二进制与版本
/usr/local/ssl/bin/openssl version
# 典型输出
OpenSSL 1.0.2k-fips  26 Jan 2017
```

如果只想用系统 OpenSSL，跳过这一步，安装 `openssl-devel` 即可（现代环境更推荐）。

### 3.3 PCRE 安装

```bash
[root@localhost src]# tar zxvf pcre-8.40.tar.gz

省略安装内容
[root@localhost src]# cd pcre-8.40
[root@localhost pcre-8.40]# ./configure && make && make install
```

说明：

- PCRE 使用标准的 autoconf 流程，默认前缀 `/usr/local`。
- 可以加 `--prefix=/opt/pcre` 隔离，安装 Nginx 时用 `--with-pcre=/opt/pcre` 指向源码目录（注意：Nginx 的 `--with-pcre` 指向的是 **PCRE 源码目录**而不是安装目录，因为它会在 Nginx 编译过程中一并编译 PCRE）。
- 安装完成后库在 `/usr/local/lib`，头文件在 `/usr/local/include`。若出现共享库找不到的问题，同样需要 `ldconfig` 刷新缓存（见下文）。

验证：

```bash
ls /usr/local/lib/libpcre*
ls /usr/local/include/pcre.h
```

### 3.4 zlib 安装

```bash
[root@localhost src]# tar zxvf zlib-1.2.11.tar.gz

省略安装内容
[root@localhost src]# cd zlib-1.2.11
[root@localhost zlib-1.2.11]# ./configure && make && make install
```

说明：

- zlib 1.2.11 之后出现了 1.2.12、1.2.13、1.3.x 等版本，其中 1.2.12/1.2.13 修复过安全与内存问题。生产环境应选当前维护版本，**以具体版本为准**。
- zlib 同样用 `--prefix` 指定安装目录，Nginx 编译时用 `--with-zlib=/path/to/zlib-src` 指向源码目录。
- zlib 的 `./configure` 支持 `--static`（只编静态库）等选项；Nginx 通常会把 zlib 静态链接进去。

### 3.5 Nginx 安装

```bash
[root@localhost src]# tar zxvf nginx-1.10.2.tar.gz

省略安装内容
[root@localhost src]# cd nginx-1.10.2
[root@localhost nginx-1.10.2]# ./configure && make && make install
```

**这里有一个非常关键的点**：原文的 `./configure` **没有带任何参数**。这意味着：

1. 安装前缀是默认的 `/usr/local/nginx`；
2. **没有编译 SSL 模块**（`--with-http_ssl_module` 未开启）。这样的 Nginx 无法配置 HTTPS，遇到 `ssl` 指令会直接报 `unknown directive "ssl"`。如果你的目标是 HTTPS，必须加上 `--with-http_ssl_module`（并保证 OpenSSL 可用）。
3. 也没有开启 stub_status（`--with-http_stub_status_module`）等监控模块。

更完整的编译命令示例（按需取舍，参数名以具体版本的 `./configure --help` 为准）：

```bash
./configure \
  --prefix=/usr/local/nginx \
  --user=nginx \
  --group=nginx \
  --with-http_ssl_module \
  --with-http_v2_module \
  --with-http_gzip_static_module \
  --with-http_stub_status_module \
  --with-http_realip_module \
  --with-stream \
  --with-pcre=../pcre-8.40 \
  --with-zlib=../zlib-1.2.11 \
  --with-openssl=/usr/local/ssl
```

参数含义速查：

| 参数 | 作用 |
| --- | --- |
| `--prefix` | 安装根目录，默认 `/usr/local/nginx` |
| `--user` / `--group` | worker 进程运行身份 |
| `--with-http_ssl_module` | 启用 HTTPS |
| `--with-http_v2_module` | 启用 HTTP/2 |
| `--with-http_gzip_static_module` | 支持直接发送 `.gz` 预压缩文件 |
| `--with-http_stub_status_module` | 暴露 `/nginx_status` 监控端点 |
| `--with-http_realip_module` | 从 `X-Forwarded-For` 还原真实客户端 IP |
| `--with-stream` | 启用 TCP/UDP 四层代理 |
| `--with-pcre` / `--with-zlib` | 指向 PCRE / zlib 的**源码目录** |
| `--with-openssl` | 指向 OpenSSL 的**源码目录**或安装目录（以版本为准） |
| `--add-module` | 加入第三方模块源码目录 |

编译耗时通常几十秒到几分钟，取决于机器。`make install` 需要 root 权限。

三步各自在做什么：

```text
源码目录 nginx-1.10.2/
├── auto/          configure 用到的探测脚本
├── src/           C 源码（core / event / http / mail / stream）
├── objs/          【make 后才有】中间产物与最终二进制
│   ├── ngx_auto_config.h    ← configure 生成的开关宏
│   ├── *.o                  ← make 编译出的目标文件
│   └── nginx                ← 链接好的可执行文件
└── conf/          示例配置，install 时拷到 prefix/conf

./configure  → 只做「探测 + 生成 Makefile 和 ngx_auto_config.h」，不编译
               产出：Makefile、objs/ngx_auto_config.h
               失败即终止（依赖缺失、参数写错都在这一步暴露）

make          → 按 Makefile 把 src/ 编成 objs/*.o 再链接成 objs/nginx
               失败常见：头文件找不到（-I 路径错）、库找不到（-L 路径错）

make install  → 按 prefix 把二进制、conf、html 拷到目标目录
               默认 prefix=/usr/local/nginx，需要 root
```

图解说明：

- `configure` 不产生任何可执行代码，它只回答「这台机器上有什么、我要开哪些模块」，并把答案写进 `ngx_auto_config.h` 和 Makefile。
- `make` 的产物留在源码目录的 `objs/` 下；`make install` 只是「按 prefix 拷贝 + 建目录」，所以源码目录删掉不影响已安装的 Nginx。
- 用 `&&` 串联三步的意义在于：configure 失败时不会产生半成品 Makefile，也不会继续跑 make 出一堆报错。

### 3.5.1 启动后的进程模型

```mermaid
flowchart TD
    M[master 进程<br/>root 身份<br/>读配置、管 worker] -->|fork| W1[worker 1]
    M -->|fork| W2[worker 2]
    M -->|fork| W3[worker N<br/>worker_processes 决定]
    W1 --> E[epoll 事件循环<br/>非阻塞处理多连接]
    W2 --> E
    W3 --> E
    E --> C[client 连接]
    S[nginx -s reload/quit/stop] -->|读 logs/nginx.pid 发信号| M
```

图解说明：

- master 以 root 启动（为了绑 80 端口、读配置），worker 以 `--user` 指定的普通用户运行，这是 Nginx 权限隔离的基本模型。
- worker 数量由 `worker_processes` 决定，每个 worker 单线程跑 epoll 事件循环，一个 worker 就能同时扛住成千上万连接。
- `-s` 系列命令本质是「读 pid 文件 → 给 master 发信号」，所以 pid 文件丢失或主进程已死时会报 `invalid PID number`。

### 3.6 目录结构与验证

安装完成后 `/usr/local/nginx` 的典型结构：

```text
/usr/local/nginx/
├── sbin/nginx            # 可执行文件
├── conf/                 # 配置文件
│   ├── nginx.conf        # 主配置
│   ├── mime.types        # MIME 映射
│   └── ...               # fastcgi、proxy 等示例配置
├── html/                 # 默认站点根目录（index.html、50x.html）
├── logs/                 # access.log、error.log、nginx.pid
└── modules/              # 动态模块目录（较新版本）
```

验证：

```bash
# 查看版本
/usr/local/nginx/sbin/nginx -V
# -V（大写）会输出 configure arguments，能确认 SSL 等模块是否编入
```

典型输出（示意）：

```text
nginx version: nginx/1.10.2
built by gcc 4.8.5 20150623 (Red Hat 4.8.5-39) (GCC)
built with OpenSSL 1.0.2k-fips  26 Jan 2017
TLS SNI support enabled
configure arguments: --prefix=/usr/local/nginx --with-http_ssl_module
```

关键看两行：`built with OpenSSL ...` 说明 SSL 可用；`configure arguments` 确认模块是否如预期。

```bash
# 检查配置文件语法（不会真正启动）
/usr/local/nginx/sbin/nginx -t
# 期望输出
nginx: the configuration file /usr/local/nginx/conf/nginx.conf syntax is ok
nginx: configuration file /usr/local/nginx/conf/nginx.conf test is successful
```

注意：`-t` 必须先有可读的配置文件；`nginx -t` 不会绑定端口，但**会尝试创建 pid 文件和打开日志文件**，权限不足时会报错。

### 3.7 启动、停止、重载

```bash
# 启动（默认读 /usr/local/nginx/conf/nginx.conf）
/usr/local/nginx/sbin/nginx

# 指定配置文件启动
/usr/local/nginx/sbin/nginx -c /usr/local/nginx/conf/nginx.conf

# 重新加载配置（平滑，不断连接）
/usr/local/nginx/sbin/nginx -s reload

# 优雅停止（处理完当前请求后退出）
/usr/local/nginx/sbin/nginx -s quit

# 立即停止
/usr/local/nginx/sbin/nginx -s stop

# 重新打开日志文件（配合 logrotate）
/usr/local/nginx/sbin/nginx -s reopen
```

`-s` 的信号会发给 pid 文件里记录的主进程。如果报 `invalid PID number`，检查 `logs/nginx.pid` 是否存在、主进程是否还在。

验证是否启动成功：

```bash
ps -ef | grep nginx
# 应看到 1 个 master 进程 + 若干 worker 进程

ss -lntp | grep 80     # 或 netstat -lntp | grep 80

curl -I http://127.0.0.1/
# 期望：HTTP/1.1 200 OK
```

### 3.7.1 启动与验证的排查顺序

```mermaid
flowchart TD
    A[/usr/local/nginx/sbin/nginx/] --> B{启动报错?}
    B -->|invalid PID number| B1[logs/nginx.pid 不存在或主进程已死<br/>先 ps -ef 看进程]
    B -->|Permission denied 绑 80| B2[非 root 绑 1024 以下端口<br/>改 8080 或加 CAP_NET_BIND_SERVICE]
    B -->|Address already in use| B3[ss -lntp 查占用者<br/>多半是 Apache 或另一个 nginx]
    B -->|无报错| C[ps -ef 看 master + worker]
    C --> D{进程在?}
    D -->|否| D1[看 logs/error.log]
    D -->|是| E[ss -lntp 查 80 是否 LISTEN]
    E --> F{端口在?}
    F -->|否| F1[配置 listen 写错或被 SELinux 拦]
    F -->|是| G[curl -I http://127.0.0.1/]
    G --> H{返回 200?}
    H -->|否| H1[看 logs/access.log 与 error.log<br/>403 多半是 root 路径/权限问题]
    H -->|是| I[启动成功]
```

图解说明：

- 这条链是「进程 → 端口 → 协议」三层递进，缺哪一层就说明问题出在哪一层之前。
- 启动报错要分清是**绑定失败**（权限/占用）还是**配置失败**（先跑 `nginx -t` 就能把后者提前暴露）。
- `ps` 有进程但 `curl` 不通，最常见的是 `server` 块里 `listen` 端口与实际访问端口不一致，或者 `root` 指向的目录没有 index 文件。

### 3.8 做成 systemd 服务（生产必备）

源码安装的 Nginx 没有自带服务单元，需要自己写 `/etc/systemd/system/nginx.service`：

```ini
[Unit]
Description=nginx - high performance web server
After=network-online.target
Wants=network-online.target

[Service]
Type=forking
PIDFile=/usr/local/nginx/logs/nginx.pid
ExecStartPre=/usr/local/nginx/sbin/nginx -t
ExecStart=/usr/local/nginx/sbin/nginx
ExecReload=/usr/local/nginx/sbin/nginx -s reload
ExecStop=/usr/local/nginx/sbin/nginx -s quit
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

`ExecStartPre` 先做语法检查，配置写错时不会把服务搞挂，这是很实用的保护。然后：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

### 3.8.1 systemd 托管下的服务状态流转

```mermaid
stateDiagram-v2
    [*] --> inactive
    inactive --> active: systemctl start<br/>先跑 ExecStartPre=nginx -t
    active --> active: systemctl reload<br/>= nginx -s reload 平滑
    active --> inactive: systemctl stop<br/>= nginx -s quit 优雅退出
    active --> failed: 进程崩溃 / ExecStartPre 语法检查失败
    failed --> inactive: systemctl reset-failed
    inactive --> [*]: disable 后重启不再拉起
```

图解说明：

- `ExecStartPre=/usr/local/nginx/sbin/nginx -t` 的作用是把「配置写错」拦在启动之前：语法不过就直接 failed，不会把已经在跑的进程搞挂。
- `Type=forking` 表示 systemd 等待 master fork 出 worker 后就认为启动成功，因此必须配 `PIDFile`，否则 systemd 找不到主进程。
- `active → active` 的 reload 是热更新：老 worker 处理完手头请求再退出，客户端无感知，这是 Nginx 相对其他服务器的重要优势。

### 3.9 最小配置示例

`conf/nginx.conf` 里一个典型的静态站点 + 反向代理配置：

```nginx
# 运行身份（需先创建用户：useradd -s /sbin/nologin nginx）
user  nginx;
# worker 进程数，通常设为 CPU 核数
worker_processes  auto;

# 全局错误日志
error_log  logs/error.log warn;
pid        logs/nginx.pid;

events {
    worker_connections  1024;   # 单 worker 最大连接数
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    # 日志格式（比默认多一个真实客户端 IP）
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    access_log  logs/access.log main;

    sendfile        on;
    keepalive_timeout  65;
    gzip  on;

    server {
        listen       80;
        server_name  localhost;

        # 静态资源
        location / {
            root   html;
            index  index.html index.htm;
        }

        # 反向代理到后端应用
        location /api/ {
            proxy_pass         http://127.0.0.1:8080/;
            proxy_set_header   Host             $host;
            proxy_set_header   X-Real-IP        $remote_addr;
            proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
        }

        # 错误页
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }
}
```

如果编译时开了 SSL，还要在 `server` 块里加：

```nginx
listen 443 ssl;
server_name  example.com;
ssl_certificate     /etc/nginx/ssl/server.crt;      # 证书（公钥）
ssl_certificate_key /etc/nginx/ssl/server.key;      # 私钥
ssl_protocols       TLSv1.2 TLSv1.3;
ssl_ciphers         HIGH:!aNULL:!MD5;
```

注意 `ssl_certificate` 指向的是**证书链**（服务器证书 + 中间证书，通常是 fullchain），只放服务器证书会导致部分客户端校验失败。配置改完务必 `nginx -t` 再 `nginx -s reload`。

### 3.10 日志切割

Nginx 不会自动切割日志。跑得久了 `logs/access.log` 会涨到几十 GB，把磁盘写满。两种常见做法：

**做法一：logrotate（推荐，系统级）**

创建 `/etc/logrotate.d/nginx`：

```text
/usr/local/nginx/logs/*.log {
    daily               # 每天切割
    rotate 14           # 保留 14 份
    missingok           # 文件不存在不报错
    notifempty          # 空文件不切割
    compress            # 压缩旧日志
    delaycompress       # 延迟一轮再压缩（避免仍在写入）
    sharedscripts
    postrotate
        /usr/local/nginx/sbin/nginx -s reopen
    endscript
}
```

关键点是 `postrotate` 里的 `nginx -s reopen`：logrotate 把文件改名后，Nginx 进程还握着旧文件的句柄，继续往旧文件里写；必须发 `reopen` 信号让它重新打开新文件名，否则切割"看起来成功但实际没用"。

**做法二：脚本 + `mv` + `reopen`**

```bash
#!/bin/bash
LOG_DIR=/usr/local/nginx/logs
DATE=$(date +%Y%m%d)
mv "$LOG_DIR/access.log" "$LOG_DIR/access.$DATE.log"
mv "$LOG_DIR/error.log"  "$LOG_DIR/error.$DATE.log"
/usr/local/nginx/sbin/nginx -s reopen
# 清理 30 天前的旧日志
find "$LOG_DIR" -name "*.log" -mtime +30 -delete
```

用 `crontab -e` 加一行 `0 0 * * * /usr/local/bin/nginx-logrotate.sh` 即可定时执行。

### 3.11 监控与性能基线

如果编译时加了 `--with-http_stub_status_module`，可以在 `server` 块里开一个只允许本机访问的状态端点：

```nginx
location /nginx_status {
    stub_status;
    allow 127.0.0.1;
    deny  all;
}
```

访问它：

```bash
curl http://127.0.0.1/nginx_status
```

典型输出：

```text
Active connections: 291
server accepts handled requests
 16630948 16630948 31070465
Reading: 6 Writing: 179 Waiting: 106
```

各行含义：

- `Active connections`：当前活跃连接数（含 Reading/Writing/Waiting）；
- `accepts`：已接受的连接总数；`handled`：已处理的连接数（两者差值不为 0 说明有连接被丢弃，通常是 worker_connections 不足）；`requests`：已处理的请求数（请求数远大于连接数说明 keepalive 复用率高）；
- `Reading`：正在读取请求头的连接数；`Writing`：正在写响应的连接数；`Waiting`：keepalive 等待中的空闲连接数。

把这段数据采集进 Prometheus / Zabbix，就得到最基础的 Nginx 监控。

几条通用的性能基线建议（具体数值要结合业务压测确定）：

- `worker_processes auto;` 设为 CPU 核数；
- `worker_connections` 常见值 1024～65535，必须同步调大 `LimitNOFILE`；
- 静态资源服务开启 `sendfile on;` 与 `tcp_nopush on;`；
- 文本类响应开启 `gzip on;`（注意不要对图片、视频等已压缩资源再 gzip）；
- 反向代理设置合理的 `proxy_connect_timeout` / `proxy_read_timeout` / `proxy_send_timeout`，避免后端慢时把 worker 拖死；
- 隐藏版本号：`server_tokens off;`（减少指纹暴露，但要注意它不是安全措施本身）；
- 关闭默认的 `location /` 目录列表，避免暴露文件结构。

## 四、常见问题与注意事项

```mermaid
flowchart TD
    A[遇到问题] --> B{报错出现在哪个阶段?}
    B -->|configure 阶段| C{报错关键词}
    C -->|requires the PCRE library| C1[装 pcre-devel<br/>或 --with-pcre 指向源码目录]
    C -->|requires the zlib library| C2[装 zlib-devel<br/>或 --with-zlib 指向源码目录]
    C -->|openssl/ssl.h not found| C3[装 openssl-devel<br/>或 --with-openssl 指对路径]
    B -->|启动阶段| D{报错关键词}
    D -->|unknown directive ssl| D1[没编 --with-http_ssl_module<br/>只能重新 configure + make]
    D -->|Permission denied| D2[非 root 绑特权端口]
    D -->|Address already in use| D3[端口被占<br/>ss -lntp 查占用者]
    D -->|invalid PID number| D4[pid 文件缺失/主进程已死]
    B -->|运行阶段| E{现象}
    E -->|error while loading shared libraries| E1[ldconfig 刷新<br/>或改静态链接]
    E -->|访问 403| E2[root 路径/权限/无 index 文件]
    E -->|访问 502| E3[后端 proxy_pass 不通<br/>看 error.log upstream 报错]
    E -->|连接数上不去| E4[调大 worker_connections<br/>并同步 LimitNOFILE]
```

图解说明：

- 按「configure → 启动 → 运行」三个阶段切分，能把 12 类常见问题迅速定位到一小类里，避免乱试。
- configure 阶段的报错几乎都是「依赖没找到」，而 `--with-pcre`/`--with-zlib` 指向**源码目录**这一点是最常见的理解偏差。
- 运行阶段的问题优先看 `logs/error.log`，Nginx 的报错信息通常很具体（含 upstream 地址、文件路径、errno）。



1. **`unknown directive "ssl"`**。最典型的问题，原因是编译时没加 `--with-http_ssl_module`。用 `nginx -V` 确认 `configure arguments` 里是否有该参数；没有就必须重新编译。
2. **`error: the HTTP rewrite module requires the PCRE library`**。缺 `pcre-devel`（`yum install pcre-devel`）或 `--with-pcre` 路径指错。`--with-pcre` 指向的是源码目录，不是安装目录。
3. **`error: the HTTP gzip module requires the zlib library`**。缺 `zlib-devel`，或 `--with-zlib` 路径不对。
4. **`make` 报 `openssl/ssl.h: No such file or directory`**。OpenSSL 头文件没装或路径未通过 `--with-openssl` 告知。
5. **启动报 `bind() to 0.0.0.0:80 failed (13: Permission denied)`**。非 root 用户绑 1024 以下端口被拒。生产上建议用 systemd 的 `AmbientCapabilities=CAP_NET_BIND_SERVICE`，或让 Nginx 监听 8080 由前端转发。
6. **启动报 `bind() to 0.0.0.0:80 failed (98: Address already in use)`**。端口被占用（常见是 Apache 或另一个 Nginx）。用 `ss -lntp | grep :80` 找占用者。
7. **worker 进程数与连接数**。`worker_processes` 建议等于 CPU 核数（`auto` 会自动探测）；`worker_connections` 受 `ulimit -n` 限制，连接数过高时需要先调大文件描述符上限（systemd unit 里加 `LimitNOFILE=65535`）。
8. **共享库找不到**。自编译的 PCRE/zlib/OpenSSL 装到非标准路径后，可能出现 `error while loading shared libraries`。解决：把路径写入 `/etc/ld.so.conf.d/` 后执行 `ldconfig -v`，或用 `--with-pcre`/`--with-zlib` 让 Nginx 静态链接。
9. **不要覆盖系统 OpenSSL**。前文已强调，这是自编译依赖最大的风险点。
10. **安全更新**。自编译的软件不会随 `yum update` 升级。Nginx 的 CVE、OpenSSL 的 CVE 都需要手工重新编译修复，因此要么建立定期重新编译的流程，要么优先使用官方仓库的预编译包。
11. **Nginx 版本老旧**。原文的 1.10.2 发布于 2016 年，已停止维护。当前稳定主线请以 nginx.org 为准；不同版本支持的指令（如 `listen ... http2`、`ssl_conf_command`）差异较大，**遇到行为不一致时以具体版本的官方文档为准**。
12. **平滑升级**。Nginx 支持热升级：把旧二进制改名，新二进制放回原位，发 `USR2` 给主进程，再发 `WINCH` 让旧 worker 优雅退出，最后发 `QUIT` 给旧主进程。细节建议参考官方文档，不要凭记忆操作生产。

## 五、小结

```mermaid
mindmap
  root((Nginx 源码安装))
    依赖
      OpenSSL → HTTPS
      PCRE → rewrite/location 正则
      zlib → gzip
      优先用系统 -devel 包
    编译三步
      configure 决定功能
      make 编译
      make install 拷贝
    关键参数
      --prefix
      --with-http_ssl_module
      --with-pcre 指向源码目录
      --with-zlib 指向源码目录
      --add-module 第三方模块
    运维四件套
      nginx -V 看模块
      nginx -t 查语法
      nginx -s reload 平滑
      systemd unit 托管
    生产落地
      专用非 root 用户
      logrotate + reopen 切割
      stub_status 监控
      定期重新编译修 CVE
```

图解说明：

- 五个分支对应本笔记的五条主线：依赖、编译、参数、命令、生产化，复习时按分支回忆即可。
- 「关键参数」与「运维四件套」是最高频的两块，前者决定能不能用，后者决定出问题能不能查。
- 最后一支提醒源码编译的隐性成本：不受包管理器升级管理，必须自建重编流程。



- Nginx 源码编译的经典依赖链是 **openssl → pcre → zlib → nginx**，顺序不能乱：先有库，Nginx 的 `./configure` 才能探测到。
- 三步走：`./configure`（决定功能与路径）→ `make` → `make install`。`&&` 串联可以让失败时及时停下。
- **默认 `./configure` 不含 SSL 模块**，要 HTTPS 必须加 `--with-http_ssl_module`；`--with-pcre` / `--with-zlib` 指向源码目录。
- 安装后三个动作：`nginx -V` 看编译参数、`nginx -t` 查语法、`nginx -s reload` 平滑生效。
- 生产落地要补两件事：写 systemd unit（含 `ExecStartPre` 语法检查）、建立安全更新机制。优先使用包管理器或官方预编译包，源码编译只为自定义模块。
- `openssl-fips` 这类包仅对老版本 OpenSSL 有意义，现代环境用系统 `openssl-devel` 即可；FIPS 相关需求请以具体版本的官方说明为准。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
- [linux-yum离线包](linux-yum-offline-packages.md)
