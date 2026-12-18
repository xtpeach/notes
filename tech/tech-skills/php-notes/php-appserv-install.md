---
title: Php<AppServ安装>
notebook: 专业技能
section: PHP
source: OneNote 本地全文索引导出
---

# Php<AppServ安装>

> **一句话**：AppServ 把 Apache + PHP + MySQL + phpMyAdmin 打成一路 `Next` 的安装包，安装本身不难，真正的坑全在**装到非 C 盘后脚本与注册表里写死的路径**。

## 一、背景：AppServ 是什么

在 Windows 上做 PHP 开发，最原始的做法是分别下载 Apache、PHP、MySQL 三个安装包，逐个安装，再手工改 `httpd.conf`、`php.ini`、`my.ini`，把三者串起来。这套流程对新手非常不友好：版本配对、模块加载路径、环境变量、端口冲突，任何一步错了都可能出现「Apache 起不来」「PHP 找不到 mysqli 扩展」这类问题，排查成本很高。

**AppServ** 就是为了消灭这个痛点而出现的一类「PHP 架站工具组合包」（WAMP 集成环境）。它由泰国的作者把网络上的免费架站资源重新整合，包装成一个带图形界面的安装程序，一次点击即可装好整套底层环境。

AppServ 所包含的软件有：

- **Apache**（含 **Apache Monitor** 托盘监视工具）
- **PHP**（PHP Hypertext Preprocessor，PHP 编译/解释程序）
- **MySQL**（MySQL database，数据库服务）
- **phpMyAdmin**（PHPMyadmin，数据库管理工具，新手推荐安装）

如果本地机器没有安装过 PHP、MySQL 等系统，那么用这个软件可以让你迅速搭建完整的底层环境。

同类产品还有 XAMPP、WampServer、phpStudy、laragon 等。AppServ 的特点是「装完就是一个完整可用的生产式目录结构」：Apache 配置、PHP 配置、MySQL 数据目录都集中在安装目录下，便于整体备份和迁移；缺点是版本更新相对滞后，具体捆绑的 Apache/PHP/MySQL 版本以你下载的那个安装包为准。

## 二、核心概念

理解 AppServ 的安装过程，需要先理解三个服务的协作关系：

1. **Apache** 负责监听 HTTP 端口（默认 80），接收浏览器请求；
2. 请求命中 `.php` 文件时，Apache 通过加载的 `php_module`（或 CGI/FastCGI 方式）把脚本交给 **PHP 解释器** 执行；
3. PHP 脚本里通过 `mysqli` / `pdo_mysql` 扩展，用 TCP 或 Unix Socket 连接 **MySQL** 服务，读写数据；
4. **phpMyAdmin** 本身就是一个用 PHP 写的 Web 应用，部署在 Apache 的站点目录下，因此它也是走「浏览器 → Apache → PHP → MySQL」这条链路——这解释了为什么 MySQL 服务没起来时，phpMyAdmin 也会报错。

由此可得一条重要的排查思路：**Web 层面报错要先分清是 Apache 层、PHP 层还是 MySQL 层**。页面完全打不开，多半是 Apache/端口/防火墙；页面能开但 PHP 报 500，多半是 PHP 扩展或语法；只有数据库相关操作报错，才是 MySQL 层的问题。

### 2.1 Apache + PHP + MySQL 请求链路

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant A as Apache (httpd)
    participant P as PHP 解释器
    participant M as MySQL 服务
    participant D as 磁盘上的数据目录

    B->>A: GET http://127.0.0.1:8080/phpmyadmin/
    A->>A: 查 httpd.conf 定位 DocumentRoot
    A->>A: 请求是 .php → 交给 php_module
    A->>P: 解析脚本并执行
    P->>M: mysqli / pdo_mysql 连接（TCP 或 socket）
    M->>D: 读 data/ 下的表文件
    D-->>M: 数据页
    M-->>P: 查询结果集
    P->>P: 生成 HTML
    P-->>A: 返回输出
    A-->>B: HTTP 响应（HTML）
    Note over B,M: 链路中任一环断了，页面就以不同形态报错
```

图解说明：

- 三层各管一段：Apache 管「请求找到谁、怎么交给 PHP」，PHP 管「业务逻辑与 SQL」，MySQL 管「数据本身」。
- 请求从 `.php` 后缀开始就切换到 PHP 解释器，`php_module` 没加载或版本不匹配，Apache 会直接返回 500。
- MySQL 挂了时 Apache 与 PHP 仍然正常响应，页面上只有「数据库相关操作」失败——这正是分层排查的依据。

## 三、安装前准备

- 操作系统：Windows（AppServ 8.0 及之前版本主要为 Windows 平台产品，后续是否提供其他平台以官网为准）。
- 建议关闭占用 80 端口的程序，典型如 IIS、Skype、迅雷等。
- 安装包获取：到 AppServ 官方网站下载安装包，或者到搜索引擎搜索「appserv 64位」。本文以 **AppServ 8.0** 为例进行讲解安装过程。
- **不要安装在系统盘（C 盘）**：C 盘重装系统或做系统还原时会清空该目录，届时集成环境和 MySQL 数据都会丢失。

## 四、详细安装步骤

### 0. 安装流程图

```mermaid
flowchart TD
    A[下载 AppServ 安装包] --> B["启动向导: Next → I Agree"]
    B --> C["选择安装目录<br/>建议 D:\AppServ，不要 C 盘"]
    C --> D[选择组件<br/>Apache + MySQL + PHP + phpMyAdmin]
    D --> E[配置 Apache<br/>Server Name / Email / 端口 8080]
    E --> F[配置 MySQL<br/>root 密码 / 字符集 UTF-8]
    F --> G[Install 开始安装<br/>写配置文件、注册服务]
    G --> H[Finish 自动启动<br/>Apache 与 MySQL 服务]
    H --> I{"浏览器打开 localhost:8080"}
    I -->|有欢迎页| J[Web 环境 OK<br/>建 info.php 再验证一次]
    I -->|打不开| K[查 Apache 端口占用<br/>error.log]
    J --> L[打开 phpMyAdmin<br/>root + 步骤 6 设的密码]
    L --> M{能登录?}
    M -->|能| N[环境完全可用<br/>建 testDB 测试]
    M -->|错误 2002| N1[MySQL 服务没起<br/>改注册表 ImagePath]
    M -->|错误 1045| N2[密码不对<br/>跑 resetpwd.php 提权重置]
    M -->|错误 1862| N3[密码过期<br/>命令行 SET PASSWORD]
    N1 --> L
    N2 --> L
    N3 --> L
```

图解说明：

- 前 8 步是安装向导，之后全是**验证与救火**；真正花时间的永远是右半边那三条错误分支。
- 三个错误码对应三个不同层次的根因：服务没起（路径）、密码不对（脚本路径）、密码过期（策略）。
- 端口改成 8080 是有意的：避开 IIS 的 80，减少一类与 PHP 无关的干扰。

### 1. 下载安装包

到 AppServ 官方网站下载安装包，或搜索「appserv 64位」获取对应位数的安装程序。本经验以 AppServ 8.0 为例。

### 2. 启动安装向导

点击 AppServ 安装程序，一路 `Next` → `I Agree`（同意许可协议）。

### 3. 选择安装目录

本文以 `D:\AppServ` 为例。**不推荐安装到 C 盘**，建议安装在 D 盘或 E 盘上。若安装到 C 盘，重装系统或是恢复系统，则这个 PHP 集成环境就要再重新安装了，严重的话，你在 MySQL 下的数据库也都会没掉。

### 4. 选择安装组件

全部选中，点击下一步，继续安装 AppServ。

各组件说明：

| 组件 | 作用 | 是否必选 |
| --- | --- | --- |
| Apache HTTP service | PHP 运行环境（Web 服务器） | 必选项 |
| MySQL database | MySQL 数据库 | 必选项 |
| PHP Hypertext Preprocessor | PHP 编译程序 | 必选项 |
| PHPMyadmin | 数据库管理工具 | 新手推荐安装 |

只装前三项就已经是完整的运行环境下限；phpMyAdmin 是可选的图形化管理界面，缺少它时可以用 `MySQL Command Line Client` 或其他客户端（如 Navicat、DBeaver）代替。

### 5. 配置 Apache 服务信息

配置 Apache 中的 **Server Name**、**Email** 以及 HTTP 服务的端口：

- Server Name 一般设置为 `localhost` 或者 `127.0.0.1`；
- HTTP 默认端口为 `80`，但**最好改成 81 或 8080**，以防止与原来安装的 IIS 的默认 80 端口冲突；
- HTTPS 的端口为默认 `443`。

> 提示：如果你本机确实没有 IIS 或其他占用 80 端口的服务，用 80 也可以，访问时可以省略端口号。端口冲突的典型现象是 Apache 服务启动后立刻停止，或日志里出现 `AH00072: make_sock: could not bind to address 0.0.0.0:80`。

### 6. 配置 MySQL 账户与字符集

配置 AppServ 中的 MySQL 服务用户名和密码：MySQL 服务数据库的**默认管理帐户为 `root`**，默认字符集为 **UTF-8**，可根据需要自行修改相关的字符集编码。填写完成点击 `Install` 开始安装。

**推荐使用 UTF-8 字符集**。字符集一旦选错（例如 latin1），后续写入中文会出现乱码，而且已经写入的数据难以无损修复，所以在安装阶段就要选对。

### 7. 开始安装

下一步后开始自动安装 AppServ，最后点击 `Finish`，AppServ 会自动启动 Apache 和 MySQL 服务。**建议设置为开机时自动启动**，避免每次重启后都要手工去服务面板拉起。

### 8. 验证 Web 环境

打开浏览器，在地址栏输入 `http://localhost:8080` 或 `http://127.0.0.1:8080`（这里的 8080 为你刚才安装时设置的端口号；如果是 80 的话，可以不用输入端口）。出现 AppServ 的欢迎界面即表示安装成功。

可以在站点根目录（`D:\AppServ\www`）下新建一个 `info.php` 做进一步验证：

```php
<?php
// 输出当前 PHP 的版本、扩展、配置路径等全部信息
phpinfo();
```

访问 `http://127.0.0.1:8080/info.php`，如果能看到 PHP 信息页，说明 Apache 与 PHP 已经正确打通。**验证完建议删除该文件**，因为 `phpinfo()` 会暴露服务器路径、扩展版本等敏感信息，生产环境绝不能留。

### 9. 管理 MySQL 数据库

要管理 MySQL 数据库，可以使用工具包自带的 phpMyAdmin：在浏览器地址栏输入 `http://127.0.0.1:8080/phpmyadmin`，输入帐号 `root`，密码为你刚才步骤 6 中所设定的密码。

## 五、目录结构说明

安装完成后，`D:\AppServ` 下大致是如下结构（具体子目录名随版本略有差异，以实际为准）：

```text
D:\AppServ\
├── Apache24\        # Apache 主程序、conf\httpd.conf 配置、logs\ 日志
├── MySQL\           # MySQL 程序（bin\）、数据（data\）、scripts\resetpwd.php
├── php5\ 或 php7\   # PHP 解释器与 php.ini、ext\ 扩展目录
├── www\             # 站点根目录，phpMyAdmin 也在其中
└── Uninstall.exe    # 卸载程序
```

三条最常用的排查入口：

- Apache 访问日志与错误日志：`Apache24\logs\access.log`、`Apache24\logs\error.log`
- Apache 配置：`Apache24\conf\httpd.conf`（改端口、改 DocumentRoot 都在这里）
- PHP 配置：`php\php.ini`（改上传大小、时区、扩展开关）

### 5.1 目录结构与「写死路径」分布

```text
D:\AppServ\
│
├── Apache24\
│   ├── bin\httpd.exe          ← Apache 主程序
│   ├── conf\httpd.conf        ← ★ Listen 端口、ServerName、DocumentRoot
│   ├── modules\mod_php.so     ← ★ php_module，DLL 方式加载 PHP
│   └── logs\
│       ├── access.log          ← 访问日志（看请求有没有到 Apache）
│       └── error.log           ← ★ 错误日志（端口冲突/模块加载失败都在这）
│
├── php7\
│   ├── php.ini                 ← ★ 扩展开关、上传大小、时区
│   ├── php.exe                 ← 命令行执行 PHP 脚本
│   └── ext\php_mysqli.dll      ← ★ 扩展目录，缺失则 PHP 无法连 MySQL
│
├── MySQL\
│   ├── bin\mysqld.exe          ← ★ 服务实际启动的二进制（路径写死的重灾区）
│   ├── bin\mysql.exe           ← 命令行客户端（改 root 密码用）
│   ├── my.ini                   ← ★ 端口、字符集、data 目录、密码过期策略
│   ├── data\                    ← ★ 数据库文件所在（备份重点）
│   └── scripts\resetpwd.php     ← ★ 密码重置脚本，里面 mysqld 路径写死
│
├── www\                         ← ★ 站点根目录 DocumentRoot
│   ├── index.php
│   ├── info.php                 ← 验证用，验完即删
│   └── phpmyadmin\              ← phpMyAdmin，本身就是个 PHP 应用
│
└── Uninstall.exe

注册表（系统级，同样指向安装目录）
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\mysql57
    ImagePath = "...\bin\mysqld --defaults-file=...\my.ini"
    ★ 装到 D 盘时这里若还写着 C:\AppServ，服务就起不来 → #2002
```

图解说明：

- 目录结构里带 ★ 的位置就是「非默认安装路径」时最容易出问题的地方：配置文件、模块路径、注册表 ImagePath、脚本内硬编码路径。
- 报 `#2002` 时先看注册表 `ImagePath` 与 `MySQL\bin\mysqld.exe` 实际位置是否一致；报 `#1045` 时看 `scripts\resetpwd.php` 里 exec 那行的盘符。
- `www\` 是唯一需要备份的业务目录，`MySQL\data\` 是唯一需要单独备份的数据目录，其余都是可再生的程序文件。

## 六、常见问题与排查（重点）

AppServ 安装到非 C 盘时，最容易踩的就是**路径写死**导致的连锁错误。以下按出现顺序逐一说明。

### 问题 1：`#2002` 无法连接，MySQL 服务没有正确启动

登录 phpMyAdmin 时如果出现如下错误：

```text
#2002 - ÓÉÓÚÄ¿±ê¼ÆËã»ú»ý¼«¾Ü¾ø£¬ÎÞ·¨Á¬½Ó¡£ <br />服务器没有响应（或本地服务器的套接字没有正确设置）。
```

> 那一串乱码是 GBK 编码的中文被按 Latin-1 解读的结果，原意即「由于目标计算机积极拒绝，无法连接」。它说明 **MySQL 服务没有正确启动**。如果没出现这个 #2002 错误，可以跳过本步骤。

排查与修复：

1. 点击「开始 → 运行」，输入 `services.msc`（原文写作 `service.msc`，Windows 实际命令为 `services.msc`），找到 mysql 开头的服务项，如 `mysql57` 服务项，右击，点「属性」。
2. 可以发现，MySQL 的启动项路径不对，并不是我们安装的 `D:\AppServ`。不用担心，只要修改一下服务启动项路径就可以了。
3. 点击「开始 → 运行」，输入 `regedit` 进入注册表编辑器，按 `F3` 查找错误的路径 `C:\AppServ`，找到服务项所对应的注册表内容后，鼠标右击该项，点「修改」。
4. 将注册表项中的错误路径 `C:\AppServ` 改为你的安装路径 `D:\AppServ`，**其余部分不变**，确认修改路径无误后点「确定」。
5. 修改后按 `F3` 键继续查找，直到**所有**错误路径都查找并修改为我们安装的路径。

> 注册表中 MySQL 服务的 ImagePath 一般位于 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\mysql57`（服务名随版本不同）。修改注册表前建议先导出该项备份；修改后需要重启服务才生效。

### 问题 2：`#1045 - Access denied for user 'root'@'localhost'`

用 phpMyAdmin 以 root 帐号登录，错误提示：

```text
#1045 - Access denied for user 'root'@'localhost' (using password: YES)
```

这也是很多网友安装 AppServ 遇到的问题。解决思路是使用 AppServ 自带的密码重置工具：

点击「开始 → 所有程序 → AppServ → Reset MySQL Root Password」，先输入简单密码 `12345678`，发现还是有错误——**又是路径问题**。AppServ 就是这样，如果按默认路径安装到 C 盘就不会有这个问题，但我们安装在了 D 盘，所以还要改一下。

1. 点击「开始 → 所有程序 → AppServ」，在「Reset MySQL Root Password」上右击鼠标，点「属性」，可以看到执行的是 `D:\AppServ\MySQL\scripts\resetpwd.php`。
2. 用记事本打开该文件，找到这一行：

```php
exec ('start /b C:\AppServ\MySQL\bin\mysqld.exe --skip-grant-tables --user=root');
```

3. 将 `C:\` 改为我们安装的盘符 `D:\`，保存退出。
4. 再次执行「AppServ → Reset MySQL Root Password」，重新输入 Root 的密码，正常的话，重置密码窗口正确执行后就自动关闭。

> 原理说明：`--skip-grant-tables` 让 mysqld 启动时跳过权限表校验，这样无需旧密码即可重设 root 密码。该模式仅用于本地救援，**不要在对外提供服务时使用**，重置完成后应正常重启 MySQL 服务。

### 问题 3：`#1862 - Your password has expired`

再次执行步骤 9，输入 root 帐号密码登录，还是不能登录，这次错误提示与刚才不同：

```text
#1862 - Your password has expired. To log in you must change it using a client that supports expired passwords.
```

意思是「密码已经过期，必须在客户端登录（并修改密码）」。解决办法：

点击「开始 → 所有程序 → AppServ → MySQL Command Line Client」，输入 Root 的密码后进入 MySQL 的命令提示符——**能进去说明我们输入的 Root 密码是正确的**，问题只在于密码过期策略。

在 MySQL Command Line Client 中输入命令：

```sql
SET PASSWORD = PASSWORD('rootpassword');
```

说明：这里是设置 root 的密码为 `rootpassword`，也可以修改 `('XXXX')` 里的部分，自己设置 root 密码。**命令行末尾的分号 `;` 一定不能少！**

出现提示：

```text
Query OK, 0 rows affected, 1 warning (0.00 sec)
```

说明执行成功。再次执行步骤 9，用浏览器打开 `http://127.0.0.1:8080/phpmyadmin/`，输入 root 帐号密码登录，这下终于进入 phpMyAdmin 工具的管理界面了。

> 补充：MySQL 5.7 起默认启用了 `default_password_lifetime`（默认 360 天）密码过期策略，因此「密码明明是对的却被拒绝」往往就是它导致的。可以在 `my.ini` 的 `[mysqld]` 段加上 `default_password_lifetime=0` 关闭过期策略（具体取值以实际 MySQL 版本为准），但更推荐保留策略、定期更换密码。

### 问题 4：端口冲突导致 Apache 无法启动

症状：服务面板里 Apache 启动后瞬间停止，或 `error.log` 中出现 `could not bind to address`。检查端口占用：

```bash
# 查看 8080 端口被哪个进程占用（Windows）
netstat -ano | findstr 8080
```

根据输出的 PID 到任务管理器「详细信息」中定位进程，或改用其他端口并同步修改 `httpd.conf` 中的 `Listen`。

### 问题 5：PHP 页面中文乱码

常见于文件编码、页面声明与数据库字符集三者不一致。排查顺序：

1. 源文件是否保存为 UTF-8（无 BOM）；
2. 页面是否声明 `<meta charset="utf-8">`；
3. 数据库与表是否为 `utf8` / `utf8mb4`；
4. 连接后是否设置了正确的字符集。

```php
<?php
// 面向过程写法：显式指定连接字符集，避免中文乱码
$link = mysqli_connect('127.0.0.1', 'root', 'rootpassword', 'testDB');
mysqli_set_charset($link, 'utf8mb4');
```

### 6.1 报错分诊决策树

```mermaid
flowchart TD
    A["打开 http://127.0.0.1:8080 异常"] --> B{页面完全打不开?}
    B -->|是| B1["Apache 层<br/>查 error.log: 端口占用?<br/>netstat -ano 查 8080 端口"]
    B -->|否, 页面能开| C{phpMyAdmin 能打开吗?}
    C -->|打不开, 500| C1[PHP 层<br/>php_module 未加载 / PHP 版本不匹配<br/>查 error.log 与 httpd.conf]
    C -->|能打开| D{登录时报什么码?}
    D -->|2002 服务器没有响应| D1[MySQL 服务没起<br/>查 services.msc 与注册表 ImagePath]
    D -->|1045 Access denied| D2[密码不对<br/>跑 AppServ → Reset MySQL Root Password<br/>注意脚本内盘符]
    D -->|1862 password expired| D3["密码过期<br/>MySQL Command Line Client 里<br/>SET PASSWORD = PASSWORD('xxx')"]
    D -->|登录成功| E[环境可用]
    B1 --> Z[修复后重测]
    C1 --> Z
    D1 --> Z
    D2 --> Z
    D3 --> Z
    E --> F{页面中文乱码?}
    F -->|是| F1["三处字符集对齐<br/>文件 UTF-8 无 BOM、页面 meta charset、<br/>连接时 mysqli_set_charset utf8mb4"]
    F -->|否| G[完成]
    F1 --> G
    Z --> B
```

图解说明：

- 分诊的第一刀是「页面打不开」还是「页面打得开但登录失败」——前者是 Apache 端口/服务问题，后者是 PHP 或 MySQL 问题。
- 三个 phpMyAdmin 错误码按 `2002 → 1045 → 1862` 是**排查的自然顺序**：先确认服务在跑，再确认密码对，最后才轮到密码策略。
- 乱码问题不在错误码里而是另一个分支：它是编码三方不一致，不是权限或路径问题。

## 七、注意事项

- **路径不要用中文和空格**：集成环境的部分脚本写死了路径，含空格或中文时容易出现难以定位的故障。
- **root 账号不要用于业务**：本地学习可以，线上项目应为应用单独创建最小权限账号。
- **MySQL 数据要单独备份**：数据库文件在 `MySQL\data` 目录，整体拷贝该目录是一种「冷备」方式，但更推荐用 `mysqldump` 做逻辑备份。
- **不要把集成环境直接当生产环境**：集成包默认配置偏向「开箱即用」，安全项（目录遍历、phpMyAdmin 对外暴露、默认账号）都没有加固，公网部署请单独评估。
- 版本差异：本文基于 AppServ 8.0 编写；不同版本捆绑的 Apache/PHP/MySQL 版本、目录名、服务名可能不同，**一切以具体版本的官方说明与实际安装结果为准**。

## 八、小结

AppServ 把 Apache + PHP + MySQL + phpMyAdmin 打成一个安装包，让 Windows 上的 PHP 开发环境从「手工拼装」变成「一路 Next」。安装本身很傻瓜，真正需要花时间的是**非默认路径带来的一系列连锁问题**：

1. 服务启动路径写死 → `#2002` 连接被拒，需要改注册表 ImagePath；
2. `resetpwd.php` 里 mysqld 路径写死 → 密码重置失败，需要改脚本里的盘符；
3. MySQL 5.7 密码过期策略 → `#1862`，需要用命令行 `SET PASSWORD` 重新设置。

把这三个坑的原理（**路径写死**、**skip-grant-tables 提权重置**、**密码生命周期**）理解清楚，之后换到 XAMPP、WampServer 乃至 Linux 手动搭建时，思路是相通的。

```text
「装到 D 盘」这一件事引发的连锁故障

  前提：安装目录选了 D:\AppServ，但部分脚本/注册表仍写 C:\AppServ
     │
     ├──► Windows 服务 ImagePath 指向 C:\AppServ\...\mysqld.exe
     │      └─► 服务起不来（文件不存在）
     │            └─► phpMyAdmin: #2002 服务器没有响应
     │                  └─► 改注册表 Services\mysql57 的 ImagePath
     │
     ├──► scripts\resetpwd.php 里 exec 的 mysqld 路径写死 C:\
     │      └─► 重置密码工具无效果
     │            └─► 改脚本里的盘符为 D:\  → 再执行重置
     │
     └──► MySQL 5.7+ default_password_lifetime 密码过期策略
            └─► #1862 Your password has expired
                  └─► MySQL Command Line Client 里 SET PASSWORD 改密

  共同根因：安装程序假定默认路径 C:\AppServ
  一劳永逸的做法：要么装在 C:\AppServ（放弃重装系统时的数据保全），
                   要么安装后全局搜索并修正所有写死的 C:\AppServ
```

图解说明：

- 三个看似独立的报错码，追到底是同一个前提造成的：安装程序把路径写死了，而安装时改了目录。
- 每个故障都发生在「前一环已修好」之后才会暴露，所以排查必须按 `2002 → 1045 → 1862` 顺序推进，不能跳步。
- 「全局搜索 `C:\AppServ` 逐个替换」是修复这类问题的通用手法，注册表与脚本文件都要过一遍。

经历过这么多错误，终于配置完成，真是不容易。我们可以创建一个数据库测试一下：点「新建」，数据库名填写 `testDB`，点「创建」按钮。

到此，搭建 APACHE + PHP + MYSQL 环境终于大功告成！

## 相关笔记

- [php-linux 环境安装](php-install-linux.md)
- [php-zend](php-zend.md)
- [php-项目安装](php-project-install.md)
