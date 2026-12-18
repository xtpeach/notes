---
title: Curl 安装
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Curl 安装

> **一句话**：源码装 curl 本身只有 `configure → make → make install` 三步，真正的坑在装完之后——`libcurl.so.4` 不在动态链接器搜索路径里，`curl --version` 直接报找不到共享库。

工作中用到，记录一下。

## 一、背景：curl 是什么

curl（client URL）是一个命令行工具，同时也是一个跨平台的库（libcurl），用于通过 URL 语法在客户端与服务器之间传输数据。它由 Daniel Stenberg 于 1998 年前后发起，目前是世界上使用最广泛的网络传输工具之一，几乎所有 Linux 发行版都会预装它。

curl 的几个关键特性：

- **协议覆盖面广**：支持 HTTP、HTTPS、FTP、FTPS、SFTP、SCP、TFTP、DICT、FILE、LDAP、POP3、SMTP、IMAP 等多种协议，其中 HTTP/HTTPS 是日常使用最多的部分。
- **库 + 命令双形态**：底层是 libcurl（C 语言实现），提供了丰富的 C API，被 PHP、Python（pycurl）、Go、Java 等大量语言绑定；命令行工具只是 libcurl 的一个前端。因此很多"软件装不上"的问题，本质上是 libcurl 缺失或版本不满足要求。
- **无界面、可脚本化**：curl 不依赖图形界面，输出与退出码都可被脚本捕获，非常适合写进 Shell 脚本做健康检查、接口调用、文件下载、故障排查。
- **默认行为需要留意**：curl 默认把响应体写到标准输出（stdout），而把进度信息写到标准错误（stderr）；它**不会**自动跟随 HTTP 重定向（需要 `-L`），也**不会**默认保存 Cookie。

在实际工作里，curl 主要承担三类角色：下载安装包与文件、调试 HTTP 接口（查看请求头/响应头/状态码）、在脚本中做服务可用性探测。

### 什么时候需要自己编译安装

大多数场景下，直接用包管理器安装即可：

```bash
# CentOS / RHEL / Rocky / AlmaLinux
sudo yum install -y curl libcurl-devel

# Debian / Ubuntu
sudo apt-get install -y curl libcurl4-openssl-dev
```

但在下面这些情况下需要源码编译安装：

1. 系统自带的 curl 版本太旧，缺少某些协议支持（例如老版本不支持 HTTP/2、不支持某些 TLS 扩展）。
2. 需要开启包管理器没有提供的编译特性（如指定版本的 OpenSSL、nghttp2、brotli、libssh2 等）。
3. 目标机器没有外网，也没有配置可用的 yum/apt 源，只能离线安装。
4. 需要把 curl 装到自定义前缀目录（如 `/usr/local`），避免与系统自带版本冲突。

本文记录的就是第 3、4 类场景下的源码安装流程。

## 二、核心概念与原理

### 2.1 源码包的经典三步走

curl 官方发布的是 tarball（`.tar.gz`）源码包，安装遵循 autoconf 体系的标准三步：

| 步骤 | 命令 | 作用 |
| --- | --- | --- |
| 配置 | `./configure` | 探测编译器、头文件、库是否存在，生成 `Makefile` |
| 编译 | `make` | 把源码编译成目标文件并链接成二进制 |
| 安装 | `make install` | 把二进制、库、头文件、man 手册复制到安装前缀目录 |

`./configure` 的默认安装前缀（prefix）是 `/usr/local`，所以：

- 二进制落在 `/usr/local/bin/curl`
- 库落在 `/usr/local/lib/libcurl.so*`
- 头文件落在 `/usr/local/include/curl/`

可用 `--prefix=/opt/curl` 之类的方式改前缀。

### 2.2 动态链接与共享库查找

编译出来的 curl 默认是**动态链接**的，运行时会去加载 `libcurl.so.4`（版本号随 curl 主版本变化，curl 7.x 系列常见为 `libcurl.so.4`）。Linux 上动态链接器（`ld-linux.so`）按下面的顺序查找共享库：

1. 环境变量 `LD_LIBRARY_PATH` 中列出的目录；
2. 缓存文件 `/etc/ld.so.cache`（由 `/etc/ld.so.conf` 及 `/etc/ld.so.conf.d/*.conf` 生成）；
3. 默认的系统搜索路径，如 `/lib`、`/lib64`、`/usr/lib`、`/usr/lib64`。

源码安装到 `/usr/local/lib` 时，如果这个目录不在上述搜索路径里，就会出现原文里那个经典报错：

```text
error while loading shared libraries: libcurl.so.4: cannot open shared object file: No such file or directory
```

意思不是文件不存在，而是**动态链接器找不到它**。解决办法有两种思路：把路径登记到 `/etc/ld.so.conf` 并刷新缓存（原文做法），或者临时用 `LD_LIBRARY_PATH` 兜底。

```text
执行 /usr/local/bin/curl 时的动态库查找顺序

  curl 二进制
      │  ELF 头里记着：NEEDED libcurl.so.4
      ▼
  ┌──────────────────────────────────────────────────────────┐
  │ ① LD_LIBRARY_PATH 环境变量里列出的目录                  │  ← 临时/局部生效
  └──────────────────────────────────────────────────────────┘
      │ 没找到
      ▼
  ┌──────────────────────────────────────────────────────────┐
  │ ② /etc/ld.so.cache（二进制缓存，加速查找）               │
  │    由 ldconfig 依据 /etc/ld.so.conf + ld.so.conf.d/*.conf │
  │    扫描生成 —— /usr/local/lib 不在里面，所以查不到       │  ← 原文报错的根因
  └──────────────────────────────────────────────────────────┘
      │ 没找到
      ▼
  ┌──────────────────────────────────────────────────────────┐
  │ ③ 默认系统路径 /lib /lib64 /usr/lib /usr/lib64           │
  └──────────────────────────────────────────────────────────┘
      │ 还是没找到
      ▼
  error while loading shared libraries: libcurl.so.4:
  cannot open shared object file: No such file or directory

  修复 = 把 /usr/local/lib 塞进 ② 的来源，然后 ldconfig 重建缓存
  应急 = 用 ① LD_LIBRARY_PATH=/usr/local/lib curl --version
```

图解说明：

- 报错说「cannot open shared object file」时，文件多半是**存在的**，只是没登记到链接器的搜索路径里。
- 正常情况下查找在第 ② 步就命中（缓存），根本轮不到 ③；`/usr/local/lib` 恰好不在缓存来源里，所以必须手工登记。
- `ld.so.cache` 是**预编译的缓存**，改了 `ld.so.conf` 却不跑 `ldconfig` 相当于没改——这是最常见的「我明明加了路径」误判。

### 2.3 curl 的常用选项模型

curl 的选项分两类：

- **短选项**：单短横线 + 单字符，如 `-o`、`-x`、`-D`、`-b`，多个短选项可以合并（`-sSL` 等价于 `-s -S -L`）。
- **长选项**：双短横线 + 完整单词，如 `--output`、`--proxy`、`--dump-header`、`--cookie`，语义更清晰，脚本里更推荐。

常见约定：选项后面带值时，短选项通常写 `-o file`，长选项通常写 `--output file`（也可以 `--output=file`）。

## 三、详细安装过程（源码编译）

```mermaid
flowchart TD
    A[下载 curl-x.y.z.tar.gz] --> B[sha256sum 校验完整性]
    B --> C[tar -xzvf 解压]
    C --> D[cd curl-x.y.z]
    D --> E[./configure 探测环境]
    E --> F{configure 报错?}
    F -->|缺 gcc/make| G[yum groupinstall Development Tools]
    F -->|no acceptable C compiler| G
    F -->|找不到 OpenSSL| H[yum install openssl-devel<br/>或 apt libssl-dev]
    F -->|要 HTTP/2| I[装 nghttp2 开发包]
    F -->|通过| J[看 Summary 里的 SSL support]
    G --> E
    H --> E
    I --> E
    J --> K{SSL support 是 no?}
    K -->|是| L[装出来的 curl 不能访问 https<br/>回头补 OpenSSL]
    K -->|否| M[make 编译]
    L --> E
    M --> N[sudo make install<br/>写入 /usr/local]
    N --> O[curl --version 验证]
    O --> P{版本对吗?}
    P -->|还是旧版本| Q[which -a curl 查 PATH 顺序]
    P -->|报找不到 libcurl.so.4| R[见第四节 ldconfig 修复]
    P -->|正确| S[安装完成]
    Q --> T[调整 PATH 或删旧版本]
```

图解说明：

- `configure` 是整条链里信息量最大的一步：它报错说明缺依赖，它通过但 Summary 里 `SSL support: no` 说明装出来的 curl 用不了 https。
- 验证不只看「有没有输出」，要同时确认版本号、`Protocols` 里有 `https`、`Features` 里有 `SSL` 三件事。
- 三条失败分支（版本不对、库找不到、权限不足）对应完全不同的处置，别混在一起排查。

### 3.1 下载源码包

官方下载地址为 <https://curl.haxx.se/download/>，页面上会列出各版本 tarball。原文使用 7.59.0：

```bash
wget https://curl.haxx.se/download/curl-7.59.0.tar.gz
```

说明：

- 7.59.0 是较老的版本，发布日期在 2018 年。生产环境建议选择当前受支持的稳定版本，具体版本号与下载链接以官网列表为准。
- 如果机器上没有 wget，可以直接用浏览器下载后通过 scp/sftp 传上去，或者用系统自带的 curl 下载（`curl -LO <url>`，`-L` 表示跟随重定向）。
- 下载后建议校验完整性，官方发布页通常提供对应的校验值（SHA-256 等），`sha256sum curl-7.59.0.tar.gz` 对比即可。

### 3.2 解压缩

```bash
tar -xzvf curl-7.59.0.tar.gz
```

参数含义：`-x` 解包（extract），`-z` 处理 gzip 压缩，`-v` 显示过程（verbose），`-f` 指定文件名（file，必须放在最后）。

### 3.3 进入安装目录

```bash
cd curl-7.59.0
```

### 3.4 编译

```bash
./configure
make
make install
```

`make install` 通常需要 root 权限（因为要写 `/usr/local`），如果当前不是 root，需要写成 `sudo make install` 或先 `su -`。

编译前的依赖准备（`./configure` 报错时最常见的原因）：

- 编译器与构建工具：`gcc`、`make`（CentOS 上可 `yum groupinstall -y "Development Tools"`）；
- 若要 HTTPS 支持，需要 OpenSSL 开发包：`openssl-devel`（yum）或 `libssl-dev`（apt）；
- 若要 HTTP/2，需要 nghttp2 开发包；版本要求以具体版本为准。

`./configure` 结束后会打印一份 Summary，重点关注是否识别到 SSL 库。若显示 `SSL support: no`，说明装出来的 curl 无法访问 `https://` 站点。

常用 configure 参数（按需添加，未验证的请以该版本 `./configure --help` 为准）：

```bash
# 指定安装前缀
./configure --prefix=/usr/local

# 指定 OpenSSL 路径（OpenSSL 也是源码装在非标准目录时）
./configure --with-ssl=/usr/local/ssl

# 编译 libcurl 静态库
./configure --enable-static
```

### 3.5 验证安装是否成功

```bash
curl --version
```

能查看到版本，则 curl 安装成功。典型输出形如：

```text
curl 7.59.0 (x86_64-pc-linux-gnu) libcurl/7.59.0 OpenSSL/1.1.1k zlib/1.2.11
Release-Date: 2018-03-14
Protocols: dict file ftp ftps gopher http https imap imaps pop3 pop3s rtsp scp sftp smb smbs smtp smtps telnet tftp
Features: AsynchDNS IPv6 Largefile NTLM NTLM_WB SSL libz UnixSockets
```

需要确认三件事：

1. 版本号是否是新装的那个（而不是系统自带的旧版本）；如果版本不对，说明 `PATH` 里系统目录排在前面，可用 `which curl` 确认实际命中的路径。
2. `Protocols` 里是否有 `https`。
3. `Features` 里是否有 `SSL`。

## 四、常见问题：共享库找不到

### 4.1 现象

执行 `curl --version` 时报错：

```text
error while loading shared libraries: libcurl.so.4: cannot open shared object file: No such file or directory
```

### 4.2 原因

二进制在 `/usr/local/bin/curl`，而它依赖的 `libcurl.so.4` 在 `/usr/local/lib`；`/usr/local/lib` 不在动态链接器的搜索路径里。

### 4.3 解决步骤（原文做法）

**第 1 步：查找文件地址**

```bash
find -name *libcurl.so*
```

注意这条命令在 shell 里不加引号时，`*` 会被当前目录展开，可能导致结果不准确甚至报错。更稳妥的写法是：

```bash
find / -name "libcurl.so*" 2>/dev/null
```

或者直接用 `ldd` 看它到底在找什么：

```bash
ldd /usr/local/bin/curl | grep "not found"
```

**第 2 步：将文件路径添加到 `/etc/ld.so.conf`**

```bash
# 方式一：直接编辑主文件
vi /etc/ld.so.conf
# 在末尾追加一行
/usr/local/lib

# 方式二（更推荐）：在 /etc/ld.so.conf.d/ 下新建一个独立文件
echo "/usr/local/lib" | sudo tee /etc/ld.so.conf.d/local.conf
```

说明：`/etc/ld.so.conf` 里通常只有一行 `include ld.so.conf.d/*.conf`，也就是它会把 `ld.so.conf.d` 目录下的所有 `.conf` 都纳入。独立文件便于后续维护和回滚。

**第 3 步：执行生效**

```bash
/sbin/ldconfig -v
```

`ldconfig` 会读取配置目录，扫描其中的共享库并重建 `/etc/ld.so.cache`。`-v` 表示输出详细过程，可以看到它确实扫描到了 `/usr/local/lib`。

**第 4 步：重新验证 curl 安装**

```bash
curl --version
```

### 4.4 临时验证的替代方案

如果只是想先验证一下，不想改全局配置，可以用环境变量：

```bash
LD_LIBRARY_PATH=/usr/local/lib curl --version
```

这种方式只对当前命令（当前进程）生效，适合排查问题；正式环境仍建议用 `ld.so.conf` + `ldconfig`。

```mermaid
flowchart TD
    A[curl --version 报找不到 libcurl.so.4] --> B[ldd /usr/local/bin/curl<br/>看哪些是 not found]
    B --> C{库文件到底在哪?}
    C -->|find / -name libcurl.so* 找得到| D[路径没登记到链接器]
    C -->|根本找不到| E[make install 没成功<br/>或装到了别的前缀]
    E --> E1[检查 --prefix 与 make install 输出]
    D --> F{想临时验证还是长期生效?}
    F -->|临时| G[LD_LIBRARY_PATH=/usr/local/lib curl --version]
    F -->|长期| H[写 /etc/ld.so.conf.d/local.conf]
    H --> I[/sbin/ldconfig -v 重建缓存]
    I --> J[curl --version 复验]
    G --> J
    J --> K{仍然报错?}
    K -->|是| L[排查：ldconfig -v 输出里有没有 /usr/local/lib<br/>是否有多份 libcurl 冲突]
    K -->|否| M[修复完成]
```

图解说明：

- `ldd` 是第一步：它直接告诉你**哪个库**没找到，比 `find` 满盘搜快得多，也更能区分「文件不存在」和「路径没登记」。
- 临时方案（`LD_LIBRARY_PATH`）与长期方案（`ld.so.conf` + `ldconfig`）互不冲突，排查时先用前者确认假设，再落后者。
- 如果机器上同时存在系统包管理的 `/usr/lib64/libcurl.so.4` 和源码装的 `/usr/local/lib/libcurl.so.4`，改 `ld.so.conf` 顺序时要小心，别把系统版本挤掉导致 yum、git 等依赖它的程序异常。

## 五、curl 基本使用

```mermaid
mindmap
  root((curl 选项))
    输出控制
      -o 写文件
      -O 用远端文件名
      -s 静默
      -S 显示错误
      -w 输出统计
      -I 只取响应头
    请求构造
      -X 指定方法
      -H 自定义头
      -d POST 表单
      -F multipart 上传
      -u Basic 认证
      -A User-Agent
      --compressed 请求压缩
    跟随与代理
      -L 跟随重定向
      -x 指定代理
      -U 代理认证
    Cookie
      -D 转储响应头
      -c 保存 cookie jar
      -b 带上 Cookie
    排查与健壮性
      -v 详细输出
      -k 忽略证书
      --connect-timeout
      --max-time
      --retry
```

图解说明：

- 按「用途」分组记比按字母顺序记有用得多：写脚本时最常用的是「输出控制 + 排查与健壮性」，手工调试时最常用「请求构造 + 排查」。
- 脚本里的黄金组合是 `-sS -o /dev/null -w "%{http_code}" --max-time N`：静默、保留错误、只取状态码、防止挂死。
- `-k` 属于排查手段不是解决方案——它跳过证书校验，长期使用等于放弃服务端身份验证。

### 5.1 保存网页到文件：`-o`

```bash
curl -o page.html www.sina.com
```

- `-o`（`--output`）把响应体写入指定文件，而不是打印到屏幕。
- 不带 `-o` 时，curl 会把网页内容直接刷到终端，HTML 源码会糊满屏幕。
- 如果只想要"远程文件名"，可以用 `-O`（大写，`--remote-name`），它会取 URL 最后一段作为本地文件名。
- `-s`（`--silent`）可以关闭进度条，配合 `-S`（`--show-error`）保留错误输出，脚本里常用 `-sS`。
- 注意：`www.sina.com` 这种不带协议前缀的写法，curl 会按 HTTP 处理并自动补上 `http://`。

示例与输出说明：

```bash
curl -sS -o page.html -w "%{http_code} %{size_download}\n" www.sina.com
# 输出示例：200 136473
```

`-w`（`--write-out`）用于在结束后按格式输出一些传输信息，`%{http_code}` 是状态码，`%{size_download}` 是下载字节数。这在脚本里做断言很有用。

### 5.2 指定代理服务器：`-x`

```bash
curl -x <ip:n> www.sina.com
```

- `-x`（`--proxy`）指定 HTTP 访问所使用的代理服务器及端口，占位符 `<ip:n>` 写成 `host:port` 形式，例如 `10.0.0.1:8080`。
- 也可以用协议前缀显式声明：`http://10.0.0.1:8080`、`socks5://10.0.0.1:1080`。
- 代理也可以通过环境变量设置：`http_proxy`、`https_proxy`、`no_proxy`；命令行 `-x` 的优先级高于环境变量。
- 如果代理需要认证，可用 `-U user:pass`（`--proxy-user`）。

查看走代理时的完整过程，可以加 `-v`（verbose）：

```bash
curl -v -x 10.0.0.1:8080 www.sina.com
```

`-v` 会输出请求行、请求头、响应头以及连接过程，是排查"到底连到哪台机器"的最直接手段。配合 `-sS` 使用可以在出错时仍有输出。

### 5.3 保存 Cookie 信息：`-D`

```bash
curl -x ip:n -o page.html -D cookie001.txt www.sina.com
```

- `-D`（`--dump-header`）把服务器返回的**响应头**写入指定文件。
- 服务器通过响应头里的 `Set-Cookie` 下发 Cookie，因此这个文件里能看到 Cookie 的原始形态。
- 这条命令同时做了三件事：走代理（`-x`）、把网页正文存到 `page.html`（`-o`）、把响应头存到 `cookie001.txt`（`-D`）。

打开 `cookie001.txt` 会看到类似内容：

```text
HTTP/1.1 200 OK
Server: nginx
Date: Fri, 13 Dec 2024 09:00:00 GMT
Content-Type: text/html; charset=UTF-8
Set-Cookie: U_TRS1=000000a1.abc123; path=/; expires=...
Connection: keep-alive
```

如果还想把 Cookie 存成 curl 自己能识别的格式（只保留 `name=value` 行），应该用 `-c`（`--cookie-jar`）：

```bash
curl -c cookie_jar.txt -o page.html www.sina.com
```

`-D` 与 `-c` 的区别值得记清：`-D` 是"原始响应头转储"，包含状态行和全部头字段；`-c` 是"Netscape cookie jar 格式"，只包含 Cookie。

### 5.4 访问时添加 Cookie：`-b`

```bash
curl -x ip:n -o page.html -D cookie001.txt -b cookie001.txt www.sina.com
```

- `-b`（`--cookie`）有两种用法：
  - `-b file`：从文件中读取 Cookie（文件可以是 cookie jar 格式，也可以是包含 `Set-Cookie` 的响应头转储，curl 会自行解析）；
  - `-b "name=value"`：直接传一个 Cookie 字符串。
- 上面这条命令演示了"先拿 Cookie、再带 Cookie 访问"：`-D` 把新下发的响应头存下来，`-b` 又把这个文件作为 Cookie 来源传回去。
- 需要注意：把 `-D` 产出的响应头文件直接喂给 `-b` 是可行的（curl 会从 `Set-Cookie` 行里提取 name=value），但更规范的做法是用 `-c` 生成 jar 再用 `-b` 读取，这样文件更小、语义更明确：

```bash
# 第一步：登录并保存 cookie jar
curl -c cookie_jar.txt -d "user=dan&pass=secret" https://example.com/login

# 第二步：带上 cookie 访问受保护页面
curl -b cookie_jar.txt -o profile.html https://example.com/profile
```

```mermaid
sequenceDiagram
    participant U as 运维（curl）
    participant S as 服务器
    Note over U,S: 第一步：登录
    U->>S: POST /login  -d "user=dan&pass=secret"
    S-->>U: 200 OK + Set-Cookie: session=abc; path=/
    Note over U: -D cookie001.txt 把整段响应头原样存下<br/>-c cookie_jar.txt 只抽出 name=value 存成 jar
    Note over U,S: 第二步：带 Cookie 访问受保护页
    U->>S: GET /profile  -b cookie_jar.txt → Cookie: session=abc
    S-->>U: 200 OK  正文写入 profile.html（-o）
    Note over U: -b 也接受 -D 产出的响应头转储<br/>curl 会自己从 Set-Cookie 行里提取
```

图解说明：

- 服务器是靠**响应头里的 `Set-Cookie`** 下发凭据的，所以 `-D` 存下来的响应头文件天然包含 Cookie 原始形态。
- `-c` 与 `-D` 的差别在于产物格式：前者是 Netscape cookie jar（只含 `name=value` 及域/路径/过期时间），后者是完整响应头（含状态行与所有头字段）。
- 「先拿后带」是会话保持的通用套路：`-c` 存、`-b` 取，中间隔多少次请求都可以，只要 jar 文件还在。

### 5.5 其他高频选项速查

| 选项 | 含义 | 典型用法 |
| --- | --- | --- |
| `-I` | 只取响应头（HEAD 请求） | `curl -I www.sina.com` |
| `-L` | 跟随重定向（3xx） | `curl -L http://example.com` |
| `-v` | 详细输出，排查用 | `curl -v https://example.com` |
| `-H` | 自定义请求头 | `curl -H "Content-Type: application/json" ...` |
| `-X` | 指定请求方法 | `curl -X DELETE https://api.example.com/x` |
| `-d` | 发送 POST 表单体 | `curl -d "a=1&b=2" https://example.com` |
| `-F` | 发送 multipart/form-data（文件上传） | `curl -F "file=@a.txt" https://example.com` |
| `-u` | HTTP Basic 认证 | `curl -u user:pass https://example.com` |
| `-k` | 忽略证书校验（不推荐用于生产） | `curl -k https://self-signed.example.com` |
| `--connect-timeout` | 连接超时（秒） | `curl --connect-timeout 5 ...` |
| `--max-time` | 整体超时（秒） | `curl --max-time 30 ...` |
| `--retry` | 失败重试次数 | `curl --retry 3 ...` |
| `-A` | 自定义 User-Agent | `curl -A "MyBot/1.0" ...` |
| `--compressed` | 请求压缩响应 | `curl --compressed https://example.com` |
| `-w` | 输出传输统计信息 | `curl -w "%{http_code}\n" -o /dev/null ...` |

在脚本里做健康检查的常见写法：

```bash
code=$(curl -s -o /dev/null -w "%{http_code}" --max-time 5 http://127.0.0.1:8080/health)
if [ "$code" = "200" ]; then
  echo "服务正常"
else
  echo "服务异常，状态码：$code"
  exit 1
fi
```

`-o /dev/null` 把正文丢掉，`-w "%{http_code}"` 只取状态码，`--max-time` 防止卡死。

## 六、常见问题与注意事项

1. **装的不是同一个 curl**。源码装完后 `curl --version` 仍显示旧版本，多半是 `PATH` 顺序问题。用 `which -a curl` 列出所有同名命令，确认命中的是 `/usr/local/bin/curl`；必要时在 `/etc/profile.d/` 下加一行 `export PATH=/usr/local/bin:$PATH`。
2. **同时存在多份 libcurl**。系统包管理装的 `/usr/lib64/libcurl.so.4` 和源码装的 `/usr/local/lib/libcurl.so.4` 可能并存。修改 `ld.so.conf` 时要注意顺序，避免把系统版本挤掉导致 yum、git 等依赖系统 libcurl 的程序异常。稳妥做法是：要么全程用系统包，要么源码装到独立前缀（如 `/opt/curl-7.x`）并只通过 `PATH`/`LD_LIBRARY_PATH` 局部生效。
3. **不要轻易 `--remove` 系统 curl**。在 CentOS 上 curl 是很多系统组件的依赖，卸载可能连带卸载 yum 自身。
4. **`make install` 权限**。写入 `/usr/local` 需要 root；忘记加 sudo 时会报 Permission denied。
5. **编译产物不纳入包管理**。源码安装的软件不受 yum/apt 管控，升级、卸载都要手工处理（卸载可执行 `make uninstall`，前提是源码目录还在且 Makefile 支持）。
6. **HTTPS 证书校验失败**。常见错误是 `SSL certificate problem: unable to get local issuer certificate`，通常是系统 CA 证书包缺失或过期（`ca-certificates` 包），而不是 curl 本身的问题。用 `-k` 只是临时绕过，不应作为长期方案。
7. **超时一定要设**。在脚本中调用 curl 而不设 `--connect-timeout` / `--max-time`，一旦目标不可达就会一直挂着。生产脚本建议两个都设。
8. **代理只对当前协议生效**。`-x` 指定的是通用代理，但 `https_proxy`/`http_proxy` 环境变量是分协议的；用环境变量方式时要两个都配。
9. **输出被重定向吞掉**。`curl url > file` 也能保存正文，但进度条会混在 stderr；需要干净的输出时用 `-s -o file`。
10. **版本差异**。不同时期 curl 的选项、默认 TLS 版本、支持协议会有差别（例如是否支持 HTTP/3、默认是否验证证书等），本文涉及的具体行为请以具体版本为准，`curl --help all` 或 `man curl` 是最权威的本地参考。

## 七、小结

- curl = 命令行工具 + libcurl 库，是 Linux 上最常用的网络传输与 HTTP 调试工具。
- 源码安装四步：下载 tarball → 解压 → `./configure && make && make install` → `curl --version` 验证。
- 编译安装最常见的坑是动态库找不到（`libcurl.so.4: cannot open shared object file`），解决思路是 `find` 定位 → 写入 `/etc/ld.so.conf`（或 `ld.so.conf.d/`）→ `ldconfig -v` 刷新缓存 → 重新验证。
- 日常四个核心选项：`-o` 保存正文、`-x` 走代理、`-D` 保存响应头（拿 Cookie）、`-b` 带上 Cookie 访问；配合 `-v`、`-L`、`-sS`、`-w`、`--max-time` 基本可以覆盖绝大多数排查场景。
- 优先使用包管理器安装；只有版本或特性不满足时才源码编译，并尽量装到独立前缀目录，避免污染系统库。

---

版权声明：本文为CSDN博主「wanwanmom」的原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接及本声明。

原文链接：https://blog.csdn.net/wanwanmom/article/details/80018882

## 相关笔记

- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
- [linux-yum离线包](linux-yum-offline-packages.md)
