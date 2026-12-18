---
title: Php<Linux 环境安装>
notebook: 专业技能
section: PHP
source: OneNote 本地全文索引导出
---

# Php<Linux 环境安装>

> **一句话**：Linux 上装 PHP 不是装「一个软件」，而是把 Nginx、PHP-FPM、MySQL 三个独立组件用配置连成一条链路——故障定位也按层来：打不开看 Nginx，502 看 FPM，PHP 报错看扩展，数据库报错看账号与字符集。

## 一、背景：为什么要单独讲 Linux 上的 PHP 环境

Windows 上可以用 AppServ、XAMPP 这类集成包一键搞定，但在服务器领域，**Linux 才是 PHP 的主战场**。原因有三：

1. 生产环境绝大多数是 Linux（CentOS/RHEL、Ubuntu/Debian、Alibaba Cloud Linux 等），本地和线上环境一致可以避免「本地能跑、上线就挂」；
2. Linux 上可以用包管理器按需安装组件，版本、扩展、配置都能精确控制；
3. 主流 PHP 框架（Symfony、Laravel、ThinkPHP、Yii）的部署文档、CI 镜像、容器基础镜像基本都基于 Linux。

与集成包不同，Linux 上的 PHP 环境是**分组件安装**的，组件之间通过配置串起来，因此必须理解每个组件的职责和它们之间的通信方式。

## 二、核心概念与原理

### 1. 三种经典组合

| 组合 | 构成 | 说明 |
| --- | --- | --- |
| **LAMP** | Linux + Apache + MySQL/MariaDB + PHP | 最传统，`mod_php` 方式，Apache 直接内置 PHP 模块 |
| **LEMP** | Linux + Nginx + MySQL/MariaDB + PHP | 目前最主流，Nginx 通过 FastCGI 协议调用 PHP-FPM |
| **LNMP** | Linux + Nginx + MySQL + PHP | LEMP 的另一种叫法（E = Nginx 的发音） |

### 2. PHP 的几种运行方式（SAPI）

这是理解 Linux PHP 环境的关键。PHP 以什么方式被 Web 服务器调用，称为 SAPI（Server API）：

- **mod_php（Apache 模块）**：PHP 作为 Apache 的模块加载，Apache 进程内直接执行 PHP 脚本。配置简单，但请求多时内存开销大，且与 Apache 生命周期绑定。
- **CGI**：每个请求启动一个 PHP 进程，执行完销毁。性能差，基本被淘汰。
- **FastCGI / PHP-FPM（FastCGI Process Manager）**：PHP 以独立进程池运行，Web 服务器通过 FastCGI 协议把请求转发过去。**这是目前推荐的做法**，优点是 PHP 与 Web 服务器解耦、可以独立扩缩容、进程数可控。
- **CLI**：命令行模式，`php -r`、`php script.php` 用的就是它，与 Web 无关。
- **PHP 内置服务器**：`php -S`，仅用于本地开发调试，不可用于生产。

> 重要认知：**PHP-FPM 是一个独立的服务**（进程名通常是 `php-fpm` 或 `php-fpm8.1` 之类），它默认监听 `127.0.0.1:9000`（TCP 方式）或一个 Unix Socket 文件（`/run/php/php-fpm.sock` 之类）。Nginx 配置里的 `fastcgi_pass` 必须和 FPM 的 `listen` 配置严格一致，**两者对不上是最经典的 502 错误来源**。

### 2.1 请求链路与分层定位

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant N as Nginx (:80)
    participant F as PHP-FPM 进程池 (:9000 或 socket)
    participant P as PHP 脚本
    participant M as MySQL (:3306)

    B->>N: GET /index.php
    N->>N: 命中 location 中匹配 php 文件的规则
    N->>F: FastCGI 请求（fastcgi_pass 指定的地址）
    alt fastcgi_pass 与 listen 不一致
        F--xN: 无响应
        N-->>B: 502 Bad Gateway
    else 正常
        F->>F: 从 pm 池中取一个子进程
        F->>P: 执行脚本
        P->>M: PDO / mysqli 查询
        M-->>P: 结果集
        P-->>F: 输出
        F-->>N: FastCGI 响应
        N-->>B: HTTP 200 + HTML
    end
```

图解说明：

- 这条链有四个可独立出问题的环节：Nginx 监听与路由、FPM 的监听地址与进程池、PHP 扩展与配置、MySQL 账号与字符集。
- 502 的含义非常具体：**Nginx 活着，但它联系不上 FPM**——问题一定在中间那一环，不在 PHP 代码里。
- 静态资源（图片、JS、CSS）根本不经过 FPM，由 Nginx 直接返回，这也是「图片能出但 PHP 报 500」这类现象的原因。

### 3. 扩展（extension）

PHP 核心只提供基础能力，数据库、图像、压缩、加密等能力都要靠扩展。扩展以动态库形式存在（`.so` 文件），由 `php.ini` 中的 `extension=` 指令加载。常见扩展：

- `pdo`、`pdo_mysql` / `mysqli`：数据库访问
- `mbstring`：多字节字符串处理（中文必备）
- `gd`：图像处理
- `curl`：HTTP 客户端
- `openssl`：加密与 HTTPS
- `xml` / `simplexml` / `dom`：XML 解析
- `zip`：压缩包处理
- `intl`：国际化
- `opcache`：字节码缓存（生产环境强烈建议开启）

### 4. 配置文件体系

Linux 上 PHP 的配置是分层的，容易搞混：

```text
/etc/php.ini                     # 主配置（部分发行版位置不同）
/etc/php.d/*.ini 或 conf.d/*.ini # 扩展与附加配置，目录名随发行版/版本变化
/etc/php-fpm.conf                # FPM 主配置
/etc/php-fpm.d/www.conf          # FPM 进程池配置（listen、pm.* 等）
```

> 具体路径与文件名**随发行版和 PHP 版本而变**，务必用下面「验证」一节的命令查出来，不要凭记忆改文件。

### 4.1 配置的分层与「改哪个文件生效在哪」

```text
PHP 运行时读的配置文件（php --ini 输出）

  Scan for additional .ini files in:      ← 扩展配置目录（可多目录，逗号分隔）
      /etc/php/8.1/fpm/conf.d/           ← FPM 用
      /etc/php/8.1/cli/conf.d/           ← CLI 用
  Loaded Configuration File:             ← 主配置
      /etc/php/8.1/fpm/php.ini           ← ★ CLI 和 FPM 可能是两份不同的文件！

  ┌────────────────────┬──────────────────────┬──────────────────┐
  │ 影响对象            │ 改哪里               │ 生效方式          │
  ├────────────────────┼──────────────────────┼──────────────────┤
  │ 命令行 php -v/-m   │ CLI 的 php.ini       │ 立即生效          │
  │ FPM 跑的 Web 脚本   │ FPM 的 php.ini       │ restart php-fpm  │
  │ 扩展是否加载        │ conf.d/*.ini         │ restart php-fpm  │
  │ 进程池(pm.*)/超时   │ php-fpm.d/www.conf   │ restart php-fpm  │
  │ 监听地址 listen     │ php-fpm.d/www.conf   │ restart php-fpm  │
  │ 静态文件/路由/上传  │ nginx.conf          │ nginx -s reload  │
  │ 数据库连接与字符集   │ my.cnf + 应用代码     │ 改配置需重启服务   │
  └────────────────────┴──────────────────────┴──────────────────┘

  验证手段：
    php --ini          → 看 CLI 实际读哪几个文件
    phpinfo() 页面     → 看 FPM 实际读哪几个文件（★ 判断 FPM 侧只能靠它）
```

图解说明：

- 最容易踩的坑是「改了 `php.ini` 却没生效」：CLI 和 FPM 常常各有一份 `php.ini`，你改的可能不是 FPM 在读的那份。
- `conf.d/*.ini` 是扩展加载的地方——扩展没装包、没写 `extension=`、或 `.so` 不在 `extension_dir`，三者任一都会导致扩展缺失。
- 记住三条生效方式：**PHP 配置要重启 FPM，Nginx 配置只要 reload，MySQL 配置要重启数据库**。

## 三、详细安装：包管理器方式（推荐）

绝大多数场景用发行版自带源就够了，稳定性好、升级方便。

### 0. 安装流程图

```mermaid
flowchart TD
    A[确定发行版与版本<br/>cat /etc/os-release] --> B{安装方式}
    B -->|包管理器| C[yum/apt 安装<br/>nginx php-fpm php-cli<br/>+ mysql/gd/curl/xml/zip/opcache]
    B -->|源码编译| C2[见第四节：依赖 → configure<br/>→ make → make install]
    C --> D[systemctl enable --now<br/>nginx 与 php-fpm]
    C2 --> D2[★ 需手工写 systemd unit<br/>源码包不自动创建]
    D --> E[安装数据库<br/>mariadb/mysql-server<br/>+ mysql_secure_installation]
    D2 --> E
    E --> F[创建业务库与最小权限账号<br/>utf8mb4 + appuser]
    F --> G[配置 FPM 进程池 www.conf<br/>user / listen / pm.max_children]
    G --> H["配置 Nginx server 块<br/>root + location 匹配 php 文件<br/>fastcgi_pass 必须与 listen 一致"]
    H --> I[nginx -t 语法检查<br/>nginx -s reload]
    I --> J{验证}
    J -->|php -v / php -m / php --ini| K[CLI 侧正常]
    J -->|info.php 出 PHP 信息页| L[Web 链路打通]
    J -->|dbtest.php 连接成功| M[数据库链路打通]
    K --> N[删除 info.php / dbtest.php 探针]
    L --> N
    M --> N
```

图解说明：

- 流程分成「装三件套 → 建账号 → 配 FPM → 配 Nginx → 三重验证」五段，每段都有明确的产出物。
- 最容易出错的是 G→H 之间：`fastcgi_pass` 与 FPM 的 `listen` 必须逐字符一致，这是 502 的头号来源。
- 验证分三层做（CLI、HTTP、数据库），哪一层不通就回到哪一段去查，不要混着试。

### 1. 安装 Web 服务器与 PHP

**CentOS / RHEL 系：**

```bash
# 安装 Nginx 与 PHP-FPM 及常用扩展
yum -y install nginx php-fpm php-cli php-common \
    php-mysqlnd php-mbstring php-gd php-curl php-xml php-zip php-opcache

# 启动并设置开机自启
systemctl enable --now nginx
systemctl enable --now php-fpm
```

**Ubuntu / Debian 系：**

```bash
# 更新索引
apt update

# 安装 Nginx、PHP-FPM 与常用扩展（php-fpm 包名随版本变化，如 php8.1-fpm）
apt install -y nginx php-fpm php-cli php-mysql php-mbstring \
    php-gd php-curl php-xml php-zip php-opcache

systemctl enable --now nginx
systemctl enable --now php-fpm
```

> 版本说明：发行版仓库里的 PHP 版本通常偏保守（如 CentOS 7 默认 PHP 5.4，已停止维护）。需要较新版本时，应使用发行版官方提供的 SCL/模块流或可信第三方源（如 Remi、ondrej PPA），**具体可用版本、启用方式以对应源的官方文档为准**，不要混用来源不明的仓库。

### 2. 安装数据库

```bash
# CentOS/RHEL 一般装 MariaDB 或 MySQL 社区版
yum -y install mariadb-server
systemctl enable --now mariadb

# 初始化安全设置：设置 root 密码、移除匿名用户、禁止 root 远程登录
mysql_secure_installation
```

```bash
# Ubuntu/Debian
apt install -y mysql-server
systemctl enable --now mysql
mysql_secure_installation
```

`mysql_secure_installation` 会依次询问是否设置 root 密码、是否移除匿名用户、是否禁止 root 远程登录、是否删除 test 库，**生产环境建议全部按安全建议执行**。

### 3. 为应用创建独立数据库与账号

不要用 root 跑业务，创建最小权限账号：

```sql
-- 创建数据库，指定字符集为 utf8mb4（兼容 emoji，MySQL 5.5.3+ 支持）
CREATE DATABASE testDB DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

-- 创建应用账号并授权（示例密码，请替换为强密码）
CREATE USER 'appuser'@'127.0.0.1' IDENTIFIED BY 'StrongPassword_123';
GRANT SELECT, INSERT, UPDATE, DELETE ON testDB.* TO 'appuser'@'127.0.0.1';

-- 刷新权限使其立即生效
FLUSH PRIVILEGES;
```

## 四、详细安装：源码编译方式（需要定制时）

需要指定特殊编译参数、开启非常规扩展或追求极致性能时，才走源码编译路线。编译耗时较长，且**依赖包、参数名随 PHP 版本变化，一切以目标版本的官方安装文档为准**。

### 编译依赖关系图

```text
                        ┌───────────────────────────┐
                        │  编译器与构建工具          │
                        │  gcc  gcc-c++  make       │
                        │  autoconf                 │
                        └────────────┬──────────────┘
                                     │ 缺一不可，缺了 configure 直接停
        ┌────────────────────────────┼────────────────────────────┐
        │                            │                            │
        ▼                            ▼                            ▼
 ┌──────────────┐            ┌──────────────┐            ┌──────────────┐
 │ 基础库 -devel │            │ 协议/加密     │            │ 图像/压缩     │
 │ libxml2-devel │            │ openssl-devel│            │ libjpeg-devel│
 │ libcurl-devel│            │ oniguruma    │            │ libpng-devel │
 │ readline-dev  │            │ (mbstring)   │            │ freetype-dev │
 │ sqlite-devel  │            │              │            │ libzip-devel │
 │ libxslt-devel │            │              │            │ bzip2-devel  │
 └──────┬───────┘            └──────┬───────┘            └──────┬───────┘
        │                            │                            │
        └────────────────┬───────────┴───────────┬────────────────┘
                         ▼                       ▼
                  ┌──────────────────────────────────┐
                  │       ./configure                 │
                  │  --prefix=/usr/local/php          │
                  │  --enable-fpm                     │
                  │  --with-mysqli --with-pdo-mysql   │
                  │  --enable-mbstring --with-curl     │
                  │  --enable-opcache ...             │
                  └────────────────┬─────────────────┘
                                   │
                                   ▼
                     ┌───────────────────────────┐
                     │  make -j 4 && make install │
                     │  → /usr/local/php/bin/php  │
                     │  → sbin/php-fpm             │
                     └───────────┬───────────────┘
                                 │
                                 ▼
                     ┌───────────────────────────┐
                     │ 手工配置 systemd unit      │
                     │ （源码包不自动创建服务文件） │
                     └───────────────────────────┘

  缺依赖时的典型报错：
    error: Package requirements (libxml2 >= 2.7.0) were not met
    error: Package requirements (libcurl >= 7.10.0) were not met
    → 对应的 -devel 包没装（或装了但 pkg-config 找不到）
```

图解说明：

- 依赖是分层的三块：构建工具、基础库、协议/图像库，任何一块缺失都会让 `configure` 直接失败而不是编译中途报错。
- 报错里的 `Package requirements (...) were not met` 就是一张「缺什么包」的清单，照着装 `-devel` 版本即可。
- `--with-fpm-user` 指定的运行用户必须在编译前就存在，否则编译能过、服务却起不来——这是「装完才发现 FPM 不动」的常见原因。

```bash
# 1. 安装编译依赖（CentOS/RHEL 系示例，具体包名以版本为准）
yum -y install gcc gcc-c++ make autoconf libxml2-devel openssl-devel \
    bzip2-devel libcurl-devel libjpeg-devel libpng-devel freetype-devel \
    libxslt-devel sqlite-devel readline-devel libzip-devel oniguruma-devel

# 2. 下载并解压源码（版本号请替换为目标版本）
wget https://www.php.net/distributions/php-8.1.0.tar.gz
tar -zxvf php-8.1.0.tar.gz
cd php-8.1.0

# 3. 配置编译参数
./configure --prefix=/usr/local/php \
    --with-config-file-path=/usr/local/php/etc \
    --enable-fpm \
    --with-fpm-user=nginx \
    --with-fpm-group=nginx \
    --with-mysqli --with-pdo-mysql \
    --enable-mbstring --with-curl --with-openssl \
    --enable-opcache --enable-sockets --enable-bcmath

# 4. 编译并安装（-j 后跟 CPU 核数可加速）
make -j 4
make install

# 5. 复制配置文件模板（视版本提供哪些模板而定）
cp php.ini-production /usr/local/php/etc/php.ini
cp sapi/fpm/php-fpm.conf.default /usr/local/php/etc/php-fpm.conf
```

编译期常见坑：

- 缺少开发包（`-devel` 结尾的包），`configure` 会报 `error: Package requirements ... were not met`；
- `--with-fpm-user` 指定的用户必须已存在，否则 FPM 启动失败；
- 编译安装**不会**自动创建 systemd 服务文件，需要手工写 unit 或用 init 脚本，官方源码树中一般提供 `sapi/fpm/php-fpm.service` 之类的模板（是否存在以实际版本为准）。

## 五、把 Nginx 与 PHP-FPM 串起来

这是整件事最关键的一步。Nginx 本身不会解析 PHP，它只负责把 `.php` 请求转给 FPM。

```nginx
server {
    listen       80;
    server_name  localhost;

    # 站点根目录，需与 FPM 的权限一致
    root   /usr/share/nginx/html;
    index  index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # 把 .php 请求交给 PHP-FPM
    location ~ \.php$ {
        # 指向 FPM 实际监听的地址，必须与 www.conf 中的 listen 完全一致
        fastcgi_pass   127.0.0.1:9000;
        # 若 FPM 用 Unix Socket，则写成：
        # fastcgi_pass unix:/run/php/php-fpm.sock;

        fastcgi_index  index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }
}
```

配置完记得检查并重载：

```bash
# 语法检查，返回 successful 说明配置无误
nginx -t

# 平滑重载（不中断现有连接）
nginx -s reload
```

FPM 进程池（`www.conf`）中最值得关注的几个参数：

| 参数 | 含义 |
| --- | --- |
| `user` / `group` | FPM 进程运行身份，需能读写站点目录 |
| `listen` | 监听地址（`127.0.0.1:9000` 或 socket 路径） |
| `listen.owner` / `listen.group` / `listen.mode` | socket 方式下，Nginx 才有权限访问该 socket |
| `pm` | 进程管理方式：`static`、`dynamic`、`ondemand` |
| `pm.max_children` | 最大子进程数，**过小会 502，过大会 OOM** |
| `pm.start_servers` / `pm.min_spare_servers` / `pm.max_spare_servers` | 动态模式下的进程池水位 |
| `pm.max_requests` | 每个子进程处理多少请求后重启，缓解内存泄漏 |

> `pm.max_children` 的经验估算法：`可用内存 / 单个 PHP 进程内存占用`。先压测观察实际占用再调整，不要照抄别人的数值。

## 六、验证环境是否正常

```bash
# 1. PHP CLI 是否可用及版本
php -v

# 2. 已加载的扩展，确认 mysqli/pdo_mysql/mbstring 在列表里
php -m

# 3. 配置文件路径（Loaded Configuration File、Scan this dir）
php --ini

# 4. FPM 语法检查与状态
php-fpm -t
systemctl status php-fpm

# 5. 端口监听情况，确认 80 与 9000 在监听
ss -lntp | grep -E ':80|:9000'
```

再写一个探针页面：

```php
<?php
// info.php：临时用于确认 Web 侧 PHP 正常执行
phpinfo();
```

访问 `http://<服务器IP>/info.php`，能出 PHP 信息页即说明 Nginx → FPM → PHP 全链路打通。**验证完毕务必删除该文件**，否则会泄露服务器路径、扩展版本等敏感信息。

数据库连通性验证：

```php
<?php
// dbtest.php：验证 PHP 能否连上 MySQL
$dsn = 'mysql:host=127.0.0.1;dbname=testDB;charset=utf8mb4';
try {
    $pdo = new PDO($dsn, 'appuser', 'StrongPassword_123', [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION, // 出错抛异常，便于定位
    ]);
    echo "连接成功\n";
} catch (PDOException $e) {
    // 只输出错误信息，不要把完整堆栈暴露给外部用户
    echo "连接失败: " . $e->getMessage() . "\n";
}
```

## 七、常见问题与排查

### 1. 502 Bad Gateway

Nginx 连不上 FPM，是最常见的问题。按顺序排查：

```bash
# FPM 是否真的在跑
systemctl status php-fpm

# 9000 端口/ socket 是否存在
ss -lntp | grep 9000
ls -l /run/php/ 2>/dev/null

# 看错误日志定位真实原因
tail -n 50 /var/log/nginx/error.log
tail -n 50 /var/log/php-fpm/error.log
```

高频原因：

- `fastcgi_pass` 与 `listen` 不一致（一个写 `127.0.0.1:9000`，另一个用 socket）；
- FPM 进程数打满（`pm.max_children` 太小，日志里会有 `server reached pm.max_children setting`）；
- socket 权限问题，Nginx 用户无权访问 socket 文件；
- SELinux 拦截，测试环境可临时 `setenforce 0` 验证，正式环境应配置正确策略而非直接关闭。

### 2. 403 Forbidden

通常是目录权限问题。Nginx/FPM 的运行用户需要对站点目录有读权限（PHP 写缓存还需写权限）：

```bash
# 查 Nginx 的运行用户
ps aux | grep nginx | head -3

# 调整站点目录属主（按实际用户与目录调整）
chown -R nginx:nginx /usr/share/nginx/html
chmod -R 755 /usr/share/nginx/html
```

另外检查 `nginx.conf` 中的 `user` 指令是否被注释，以及是否有 `.htaccess`/目录索引相关配置冲突（**注意：Nginx 不支持 `.htaccess`**，这是从 Apache 迁移时的高频坑）。

### 3. 上传大文件失败

需要三处一起调，否则只改一处无效：

- `php.ini`：`upload_max_filesize`、`post_max_size`（后者需 ≥ 前者）、`max_execution_time`、`memory_limit`
- `www.conf`：FPM 侧另有 `request_terminate_timeout` 等超时限制
- Nginx：`client_max_body_size`（Nginx 侧默认限制较小，超限会直接返回 413）

```bash
# 改完重启 FPM 生效
systemctl restart php-fpm
nginx -t && nginx -s reload
```

### 4. 时区不对导致时间差 8 小时

```ini
; php.ini 中设置
date.timezone = Asia/Shanghai
```

系统时区也要一致：`timedatectl set-timezone Asia/Shanghai`。

### 5. 扩展未生效

改了 `php.ini` 却没生效，常见于：

- 改错了文件（CLI 和 FPM 可能用**不同的 php.ini**，`php --ini` 查的是 CLI 的）；
- 扩展 `.so` 不在 `extension_dir` 指向的目录；
- 忘记重启 FPM（`php -m` 只能验证 CLI）。

验证 FPM 实际加载了什么扩展，用 `phpinfo()` 页面看，而不是看命令行。

### 6. 安全提醒

- **不要把 phpMyAdmin 暴露在公网**；必须用时限制 IP、放到非默认路径并加强口令。
- `display_errors = Off`（生产环境），错误写日志而不是回显给用户。
- 数据库端口 3306 不要对公网开放。
- `disable_functions` 可按需禁用 `exec`、`system`、`passthru` 等命令执行函数（注意可能影响 composer、图像处理等正常功能）。

### 7.1 常见失败原因决策树

```mermaid
flowchart TD
    A[Linux PHP 环境异常] --> B{页面完全打不开?}
    B -->|是| B1["查 Nginx: systemctl status nginx<br/>nginx -t 语法检查<br/>端口 80 是否被占<br/>防火墙/安全组"]
    B -->|否| C{502 Bad Gateway?}
    C -->|是| C1{Nginx 能连上 FPM 吗?}
    C1 -->|fastcgi_pass 与 listen 不一致| C2["改成完全一致<br/>TCP 127.0.0.1:9000 或 socket 路径"]
    C1 -->|socket 权限不足| C3[listen.owner/group/mode<br/>保证 nginx 用户可访问]
    C1 -->|pm.max_children 打满| C4[调大 pm.max_children<br/>注意别超内存]
    C1 -->|SELinux 拦截| C5[临时 setenforce 0 验证<br/>正式环境配策略不关 SELinux]
    C -->|否| D{403 Forbidden?}
    D -->|是| D1["目录权限: chown/chmod 站点目录<br/>查 nginx.conf 的 user 指令"]
    D -->|否| E{PHP 500 / 扩展报错?}
    E -->|是| E1[php -m 看扩展是否加载<br/>php --ini 查 CLI 用的哪个 ini<br/>★ FPM 侧改完要重启]
    E -->|否| F{上传大文件 413/失败?}
    F -->|是| F1["三处一起调: php.ini 上传限制<br/>+ www.conf 超时 + nginx client_max_body_size"]
    F -->|否| G{数据库连接失败?}
    G -->|是| G1[账号 host 是否匹配 127.0.0.1<br/>密码对不对 / 字符集 utf8mb4]
    G -->|否| H{时间差 8 小时?}
    H -->|是| H1[php.ini 的 date.timezone<br/>+ timedatectl 系统时区]
    H -->|否| I[逐层用 info.php / dbtest.php 探针定位]
```

图解说明：

- 树的分支顺序就是排查成本从低到高的顺序：先看服务状态与配置语法，再看链路连接，最后才看应用层细节。
- 502 分支的四个原因覆盖了绝大多数情况，`fastcgi_pass` 与 `listen` 不一致是第一位。
- 「改了 php.ini 没生效」的根因是 **CLI 与 FPM 可能读不同的 php.ini**，而 `php -m` 只验证 CLI——所以判断 FPM 侧的真实状态必须看 `phpinfo()` 页面。

## 八、小结

Linux 上搭建 PHP 环境的本质是**把 Web 服务器、PHP 解释器、数据库三个独立组件用配置连起来**：

1. Web 服务器（Nginx/Apache）监听 80 端口，处理静态资源；
2. 遇到 `.php` 请求，通过 FastCGI 交给 PHP-FPM 进程池；
3. PHP 脚本通过 `pdo_mysql`/`mysqli` 扩展连接数据库读写数据。

理解这条链路后，所有故障都能归到某一层去定位：**打不开看 Nginx/端口/防火墙，502 看 FPM，PHP 报错看扩展与 php.ini，数据库报错看 MySQL 账号与字符集**。

工程实践上再记三点：优先用包管理器安装（省去编译的依赖地狱）、生产环境开启 OPcache、验证用的 `phpinfo()` 探针用完即删。

最后再次强调：**文中涉及的包名、配置路径、指令名称随发行版与 PHP 版本而变化，一切以你所使用的具体版本的官方文档和 `php --ini`、`php -v` 的实际输出为准。**

## 相关笔记

- [php-appserv安装](php-appserv-install.md)
- [php-zend](php-zend.md)
- [php-项目安装](php-project-install.md)
