---
title: Php<项目安装>
notebook: 专业技能
section: PHP
source: OneNote 本地全文索引导出
---

# Php<项目安装>

> **一句话**：经典 PHP 项目的安装本质是一个「**检查环境 → 临时放开写权限 → 配置数据库 → 完成后回收权限**」的循环；四步曲是「上传程序 → 目录授权 → 建库授权 → Web 向导」，真正会被忽略的是最后一步——**删除 install 目录、收紧配置权限、清理探针文件**。

## 一、背景

本笔记记录 PHP 项目（尤其是经典 PHP 论坛/社区类项目）的安装流程与注意事项。原笔记的要点是：

- **论坛下载地址：http://www.comsenz.com/**

Comsenz（康盛创想）是国内早期最著名的 PHP 社区产品公司，其代表产品 **Discuz!** 论坛程序曾支撑了国内绝大多数论坛站点（此外还有 UCenter、UCenter Home、SupeSite 等产品线）。Comsenz 后被腾讯收购，Discuz! 现由戴志康创始团队背景的社区与官方论坛（Discuz! 官方站 discuz.net）继续维护。需要说明的是，上述域名地址属于历史信息，站点是否仍可访问以实际网络环境为准；如今获取 Discuz! 程序包一般通过其官方站点或 GitHub 上的开源仓库。

下面以"LNMP/LAMP 环境下安装一个 PHP 论坛项目"为主线，整理完整的安装方法论，适用于 Discuz! 及其他经典 PHP 项目（如 phpwind、WordPress 等，流程大同小异）。

## 二、环境准备

### 2.1 基础组件

经典 PHP 项目运行所需的 LAMP/LNMP 环境：

| 组件 | 作用 | 说明 |
| --- | --- | --- |
| Linux | 操作系统 | CentOS/Ubuntu 均可 |
| Nginx 或 Apache | Web 服务器 | Nginx + php-fpm 或 Apache + mod_php |
| PHP | 解释执行 PHP 程序 | 版本需与项目匹配，Discuz! X3.x 支持 PHP 5.3~7.x 区间，具体以官方兼容表为准 |
| MySQL / MariaDB | 数据库 | 存储帖子、用户等数据 |
| 必需 PHP 扩展 | — | 常见如 `mysqlnd`/`mysqli`/`pdo_mysql`、`gd`（图片验证码/水印）、`mbstring`、`curl`、`xml`、`json` 等 |

### 2.2 检查环境是否就绪

```bash
# 查看 PHP 版本与已加载扩展
php -v
php -m

# 确认 Web 服务与数据库服务已启动（服务管理命令以系统版本为准）
systemctl status nginx
systemctl status php-fpm
systemctl status mysqld

# 新建一个探针文件确认 PHP 能被 Web 服务器正确解析
echo '<?php phpinfo();' > /var/www/html/info.php
# 浏览器访问 http://服务器IP/info.php，能看到 phpinfo 页面即说明 PHP 运行正常；
# 确认完毕后务必删除该文件，避免泄露服务器信息
```

### 2.3 一次请求走过的完整链路

搞清链路层次，排错时才能快速定位是哪一环出的问题：

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant N as Nginx/Apache<br/>:80
    participant F as php-fpm<br/>(或 mod_php)
    participant P as PHP 脚本<br/>index.php
    participant D as MySQL/MariaDB
    B->>N: GET /bbs/forum.php
    N->>N: 匹配 location ~ .php$
    N->>F: FastCGI 转发<br/>SCRIPT_FILENAME=/var/www/html/bbs/forum.php
    F->>F: 检查运行用户能否读取该文件<br/>（403/404 多半出在这里）
    F->>P: 解释执行 PHP
    P->>P: 加载扩展 mysqli / gd / mbstring
    P->>D: 建立连接并执行 SQL
    D-->>P: 返回结果集
    P->>P: 渲染模板 → HTML
    P-->>F: 输出响应
    F-->>N: FastCGI 响应
    N-->>B: 200 OK + HTML
```

图解说明：

- 链路上每一跳都有独立的失败方式：**Nginx 找不到文件 → 404**、**FPM 连不上 → 502**、**权限不足 → 403**、**扩展缺失 → 500 且日志里有明确报错**、**数据库连不上 → 页面报 SQL 错误**。
- 排错第一步永远是**看错误日志**（Nginx error.log + php-fpm error.log），因为 PHP 的 `display_errors` 在生产环境通常是关的，页面上只会给一个空白的 500。
- 这条链路也是「安装向导能跑起来」的前提：向导本身就是一个 PHP 脚本，它要能写配置文件、要能连数据库，缺任何一项都会在向导第一步的环境检测里被拦下。

## 三、安装流程（以 Discuz! 类论坛项目为例）

经典 PHP 论坛项目的安装基本都遵循"上传程序 → 建库授权 → 运行安装向导 → 收尾加固"四步。

```mermaid
flowchart TD
    A[获取程序包<br/>官方站点 / GitHub] --> B[上传并解压到 Web 根目录]
    B --> C[把 upload/ 放到站点目录 bbs/]
    C --> D[chmod/chown 放开<br/>config、data、uc_server/data 等]
    D --> E[建库 + 建专用账号授权]
    E --> F[浏览器访问 /bbs/install/]
    F --> G{环境检测全通过?}
    G -->|否| G1[按提示补扩展<br/>补目录写权限]
    G1 --> F
    G -->|是| H[填写数据库信息<br/>地址/库名/账号/表前缀]
    H --> I[设置管理员强密码]
    I --> J{安装演示数据?}
    J -->|测试环境| J1[勾选]
    J -->|生产环境| J2[不勾]
    J1 --> K[安装完成]
    J2 --> K
    K --> L[收尾加固]
    L --> L1[删除 install 目录]
    L --> L2[配置文件改 644 只读]
    L --> L3[删除 info.php 探针]
    L1 --> M[登录后台验证<br/>UCenter 通信正常]
    L2 --> M
    L3 --> M
```

图解说明：

- 整个流程里**只有一步有回环**：环境检测不通过时回到「补扩展/补权限」。其余步骤都是一次性的，做错了通常要重来。
- 权限是「**先放开、后收紧**」的：安装期必须可写，否则向导写不了配置；安装完必须收紧，否则配置与上传目录长期暴露。
- 收尾三件事（删 install、收紧配置、删探针）**一条都不能省**——忘删 install 目录是最危险也最常见的疏漏，攻击者可以借此重装并把管理员密码改成自己的。

### 3.1 第一步：获取并上传程序

```bash
# 从官方渠道下载程序包（历史地址为 www.comsenz.com，现以官方站点发布渠道为准）
# 上传到 Web 根目录并解压
cd /var/www/html
unzip Discuz_X3.*.zip
# 解压后得到 upload/ 目录（论坛程序主体）、utility/（转换工具）、readme/（说明文档）

# 把程序主体放到站点目录
mv upload/* bbs/   # 或者直接使用 upload 目录名，按个人习惯
```

要点：Web 服务器应指向包含 `index.php` 的目录；`upload/` 这种命名是 Discuz! 的惯例（程序文件都在其中），不是指"上传附件目录"。

### 3.2 第二步：设置目录权限

安装向导需要写入配置文件与缓存，必须先给相关目录可写权限（以 Discuz! 为例）：

```bash
cd /var/www/html/bbs

# 需要可写的目录：配置文件、缓存、附件上传目录等
chmod -R 755 config config/config_global_default.php config/config_ucenter_default.php data uc_server/data uc_client/data
# 实际以安装向导检测页面提示为准，向导会列出所有不可写目录，按提示逐一处理即可
```

要点：不要偷懒对整个站点 `chmod -R 777`，这样会把敏感文件暴露给任意写权限；正确做法是只对安装向导检测出的目录开放写权限，且目录所有者应为 php-fpm 运行用户（如 `www` 或 `nginx`）。

站点目录的权限矩阵可以这样理解：

```text
/var/www/html/bbs/                 属主: nginx(或 www)   安装期    安装后
├── index.php  forum.php ...        脚本文件        644       644   ← 只读即可
├── admin.php                       后台入口        644       644   ← 建议改名/加 IP 白名单
├── install/                        安装向导        需可执行   删除!  ← 最危险
├── config/
│   ├── config_global.php           数据库凭据      需可写    644   ← 安装完必须收紧
│   └── config_ucenter.php          UCenter 密钥    需可写    644
├── data/                           缓存/附件
│   ├── cache/                      缓存目录        755 可写   755   ← 需持续可写
│   ├── attachment/                 上传附件        755 可写   755   ← 必须禁 PHP 解析!
│   └── log/                        日志            755 可写   755
├── uc_server/data/                 UCenter 缓存    755 可写   755
├── uc_client/data/                 客户端缓存      755 可写   755
└── template/                       模板文件        644       644

两条铁律
  1. 目录属主 = php-fpm 运行用户（否则 PHP 写不进去）
  2. 上传目录(data/attachment) 必须在 Nginx 里禁止执行 PHP（否则上传木马即可 RCE）
```

图解说明：

- 「安装期」与「安装后」两列的差异就是权限回收的全部内容：**配置类文件从可写降到 644，install 目录直接删掉**，其余保持不变。
- 属主比权限位更关键：`chmod 755` 给了「同组/其他用户读执行」，但如果目录属主不是 php-fpm 用户，PHP 进程依然写不进去——这是「权限看着对却报不可写」的常见原因。
- 上传目录必须**可写但不可执行 PHP**，两个要求看似矛盾，靠 Nginx 的 `location` 规则实现：`deny all` 掉 `.php` 请求即可。

### 3.3 第三步：创建数据库与账号

```bash
mysql -u root -p
```

```sql
-- 创建论坛数据库（utf8 编码，避免中文乱码；字符集选择以项目要求为准）
CREATE DATABASE discuz DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;

-- 创建专用账号并授权，避免直接使用 root
CREATE USER 'discuz'@'localhost' IDENTIFIED BY '强密码';
GRANT ALL PRIVILEGES ON discuz.* TO 'discuz'@'localhost';
FLUSH PRIVILEGES;
```

### 3.4 第四步：运行 Web 安装向导

1. 浏览器访问 `http://域名或IP/bbs/install/`（不同项目路径可能不同，如 `install/index.php`）。
2. 向导会先做**环境检测**（PHP 版本、必需扩展、目录可写性），全部通过后才允许继续。
3. 填写数据库信息：地址（本机为 `localhost`）、库名、账号密码、表名前缀（默认 `pre_`，多应用共库时用于区分）。
4. 填写管理员账号密码（务必使用强密码，且与数据库密码不同）。
5. 安装完成前，向导通常提供"安装演示数据"选项，测试环境可勾选，生产环境一般不勾。

### 3.5 第五步：安装后收尾（重要）

```bash
# 1. 删除或锁定安装目录，防止被他人重新安装覆盖数据
rm -rf /var/www/html/bbs/install
# Discuz! 会在安装后自动改名 install 为 install.lock 之类，但保险起见应确认

# 2. 修改关键文件权限为只读（配置文件安装后不再需要写）
chmod 644 config/config_global.php config/config_ucenter.php

# 3. 删除探针/测试文件
rm -f /var/www/html/info.php
```

收尾后登录后台（Discuz! 后台路径为 `admin.php`），检查站点信息、缓存更新，并进入"站长 → UCenter"确认应用通信状态正常（多应用整合时 UCenter 通信失败是高频问题，多为密钥或 IP 配置不一致所致）。

## 四、典型问题排查

### 4.1 命令行安装方式（可选）

部分运维场景不便使用浏览器，可用 MySQL 直接导入初始 SQL 的方式部署，再手工修改配置文件。Discuz! 的配置文件为：

```php
// config/config_global.php 核心片段（示意）
$_config['db']['1']['dbhost'] = 'localhost';
$_config['db']['1']['dbuser'] = 'discuz';
$_config['db']['1']['dbpw']   = '强密码';
$_config['db']['1']['dbname'] = 'discuz';
$_config['db']['1']['tablepre'] = 'pre_';
```

手工部署即：导入程序包内 `utility/` 或安装包附带的初始数据 SQL → 复制 `config_global_default.php` 为 `config_global.php` 并填写上述参数 → 确认 `data/` 目录可写。具体文件名与流程以程序包内 readme 为准。

### 4.2 常见错误与注意事项

1. **页面空白/500 错误**：多为 PHP 版本不兼容（老项目在 PHP 7+ 上常见因函数废弃而报错）。先看 php-fpm/Apache 错误日志，再对照项目要求的 PHP 版本。
2. **中文乱码**：数据库、连接、页面三者编码不一致。建库时统一 utf8（项目明确支持时可用 utf8mb4），检查 MySQL 的 `character_set_server` 与连接参数。
3. **安装向导提示目录不可写**：`chown -R www:www <目录>` 并给足 755/对应文件 644，注意 SELinux（CentOS）可能拦截写操作，可用 `setenforce 0` 快速验证是否为 SELinux 问题。
4. **无法连接数据库**：核对 `dbhost`（容器环境下常为容器名或 IP 而非 localhost）、账号密码、以及 MySQL 是否允许该主机连接。
5. **忘记删除 install 目录**：这是最危险也最常见的疏漏，攻击者可通过重新安装把管理员密码改成自己的，安装后必须删除或锁定。
6. **历史下载地址失效**：原笔记记录的 `www.comsenz.com` 属于历史信息，Comsenz 品牌已被腾讯收购多年，程序包请从 Discuz! 官方站（discuz.net）或官方 GitHub 仓库获取，**不要使用来路不明的"整合包"**，以免带入后门代码。
7. **安全加固**：后台入口改名或加 IP 白名单、上传目录禁执行 PHP（Nginx 对 `data/attachment` 等目录配置 `location ~ .*\.(php)?$ { deny all; }` 一类的禁解析规则）、定期升级补丁。

按页面症状定位问题层次：

```mermaid
flowchart TD
    A[访问站点异常] --> B{页面表现是什么?}
    B -->|完全打不开/连接超时| C[Nginx/Apache 层]
    C --> C1[服务没起 / 端口没监听]
    C --> C2[防火墙或安全组拦了]
    B -->|502 Bad Gateway| D[Web 服务器连不上 php-fpm]
    D --> D1[fastcgi_pass 与 listen 不一致]
    D --> D2[php-fpm 进程打满或没起]
    B -->|403 Forbidden| E[权限层]
    E --> E1[目录属主不是 php-fpm 用户]
    E --> E2[目录没有 x 权限无法穿越]
    E --> E3[SELinux 拦截]
    B -->|500 或页面空白| F[PHP 层]
    F --> F1[PHP 版本不兼容<br/>老项目常见函数废弃]
    F --> F2[缺扩展 gd/mbstring 等]
    F --> F3[看 php-fpm 错误日志定位]
    B -->|页面正常但功能报错| G{哪类功能?}
    G -->|数据库相关| G1[dbhost/账号/授权<br/>容器里不是 localhost]
    G -->|中文乱码| G2[库/连接/页面三方编码不一致]
    G -->|上传失败| G3[upload_max_filesize<br/>client_max_body_size]
    G -->|UCenter 通信失败| G4[密钥或 IP 配置不一致]
```

图解说明：

- 这棵树按「**链路层次**」切分：越靠上越是基础设施问题（网络、端口），越靠下越是应用问题（PHP 版本、编码、配置）。
- 500/空白页是信息量最少的一类症状，**必须去翻 php-fpm 错误日志**——真实原因（缺扩展、语法不兼容、函数废弃）全在日志里。
- 「页面能开但某个功能报错」说明链路是通的，问题集中在配置与数据层，优先核对数据库地址（容器环境尤其）与字符集。

## 五、完整安装脚本示例

把前述流程压缩成一份可复用的 LNMP 环境部署脚本骨架（CentOS 风格示意，包管理命令与路径按实际系统调整）：

```bash
#!/bin/bash
# install_bbs.sh：经典 PHP 论坛（Discuz! 类）部署骨架
set -e

WEB_ROOT=/var/www/html
SITE_DIR=$WEB_ROOT/bbs
PKG=/tmp/discuz.zip

# 1. 基础环境（版本按项目要求固定）
yum install -y nginx php-fpm php-mysqlnd php-gd php-mbstring php-xml mariadb-server unzip
systemctl enable --now nginx php-fpm mariadb

# 2. 获取程序（渠道见正文，此处省略下载步骤）
unzip -q $PKG -d $WEB_ROOT
mv $WEB_ROOT/upload $SITE_DIR

# 3. 目录属主与权限：交给 php-fpm 运行用户
chown -R nginx:nginx $SITE_DIR
chmod -R 755 $SITE_DIR

# 4. 建库建号（密码请替换为强密码，勿入库入仓）
mysql -e "CREATE DATABASE IF NOT EXISTS discuz DEFAULT CHARACTER SET utf8;
CREATE USER IF NOT EXISTS 'discuz'@'localhost' IDENTIFIED BY 'CHANGE_ME_STRONG_PWD';
GRANT ALL PRIVILEGES ON discuz.* TO 'discuz'@'localhost'; FLUSH PRIVILEGES;"

echo "基础部署完成，请访问 http://<服务器IP>/bbs/install/ 完成安装向导，"
echo "并务必在安装后删除 install 目录、收紧配置文件权限（见正文收尾章节）。"
```

输出说明：脚本执行完只完成"环境 + 程序落位 + 数据库就绪"，最后一步 Web 向导必须由人工完成（填写数据库与管理员信息），因此脚本结尾给出人工操作提示。`set -e` 保证任一步失败立即中止，避免半成品环境。

对应 Nginx 站点配置骨架（关键在单入口与上传目录禁 PHP 解析）：

```nginx
server {
    listen 80;
    server_name bbs.example.com;
    root /var/www/html/bbs;
    index index.php index.html;

    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9000;   # php-fpm 监听地址
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # 附件/数据目录禁止执行 PHP，阻断上传木马
    location ~* ^/(data|uc_server/data|config)/ {
        location ~ .*\.(php)?$ { deny all; }
    }
}
```

## 六、不同部署形态的差异说明

同一套安装流程，部署形态不同时细节差别很大，下表对照三种常见形态：

| 环节 | 传统单机/虚拟机 | Docker 容器 | 宝塔等面板 |
| --- | --- | --- | --- |
| 环境安装 | 手工 yum/apt | 镜像自带 | 面板一键 |
| 目录权限 | `chown` 到 php-fpm 用户 | 容器内用户与挂载卷配合 | 面板自动设为 www |
| 数据库地址 | `localhost` | 容器名或服务名（如 `mysql`） | `localhost` |
| PHP 版本切换 | 重装/多版本共存 | 换镜像 tag | 面点多版本切换 |
| install 目录清理 | 手工删 | 不应打进镜像 | 手工删 |

### 6.1 容器化部署的要点

```bash
# 以 docker compose 思维示意（伪编排，重在字段含义）
services:
  web:
    image: nginx:stable
    volumes:
      - ./bbs:/var/www/html/bbs     # 程序目录挂载
  php:
    image: php:7.4-fpm              # 版本按项目兼容表选择
    volumes:
      - ./bbs:/var/www/html/bbs
  mysql:
    image: mysql:5.7
    environment:
      MYSQL_DATABASE: discuz
      MYSQL_ROOT_PASSWORD: CHANGE_ME
```

容器化时注意三点：**数据库 host 不再是 localhost**（填服务名）；**程序目录若以只读方式挂载，安装向导会因无法写配置而失败**，可在安装阶段放开读写、安装完成后再收紧；**install 目录与 data 目录的处理要写进编排或初始化脚本**，避免每次重建容器都重做一遍。

### 6.2 迁移与备份

已上线论坛的迁移本质上把"安装"反过来做一遍：

```bash
# 1. 备份程序与数据
tar czf bbs_code_$(date +%F).tgz -C /var/www/html bbs
mysqldump --single-transaction discuz | gzip > discuz_$(date +%F).sql.gz

# 2. 新机恢复：解压程序 → 导库 → 核对 config_global.php 中的数据库信息
gunzip < discuz_2026-01-01.sql.gz | mysql -u discuz -p discuz
```

输出说明：`--single-transaction` 对 InnoDB 表做一致性快照，导出期间不锁业务写；恢复后第一步应登录后台确认"UCenter 通信成功"与附件目录可写，这两处是论坛迁移失败率最高的地方。

迁移本质上是「安装反过来做一遍」，但多了数据一致性这一层：

```mermaid
flowchart TD
    A[旧机] --> B[tar 打包程序目录<br/>bbs_code_日期.tgz]
    A --> C[mysqldump --single-transaction<br/>导出数据库并 gzip]
    B --> D[传到新机]
    C --> D
    D --> E[新机解压到相同路径<br/>或同步修改配置中的路径]
    E --> F[导库: gunzip + mysql 导入]
    F --> G[核对 config_global.php<br/>dbhost/账号/库名/表前缀]
    G --> H[恢复目录属主与权限<br/>data 与 attachment 可写]
    H --> I[登录后台检查]
    I --> J{UCenter 通信成功?}
    J -->|否| J1[核对 UCenter 密钥与 IP]
    J1 --> I
    J -->|是| K{附件可上传/可访问?}
    K -->|否| K1[检查 attachment 目录权限<br/>与 Nginx 禁解析规则]
    K1 --> I
    K -->|是| L[切换 DNS / 流量<br/>旧机保留观察期]
```

图解说明：

- 迁移比安装多出两个环节：**数据一致性**（靠 `--single-transaction` 保证不锁表）与**跨机配置差异**（数据库地址、绝对路径、UCenter 记录的 IP）。
- 验证的两处（UCenter 通信、附件可写）恰好是最容易漏的：程序能打开、帖子能看，但用户传不了头像、UCenter 整合失效，属于「看起来成功实际没成功」。
- 切换后旧机**不要立刻下线**，保留一段观察期以便随时回切——这是迁移期最便宜的保险。

## 七、PHP 环境本身的三种安装方式

项目安装的前置是环境安装，这里补充 PHP 运行环境的三种典型装法与取舍。

### 7.1 包管理器直装

```bash
# Debian/Ubuntu
apt update && apt install -y php-fpm php-mysql php-gd php-mbstring php-xml php-curl
# CentOS/RHEL（需要 EPEL/Remi 源获取多版本）
yum install -y epel-release
yum install -y https://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum install -y php74-php-fpm php74-php-mysqlnd   # Remi 源按版本前缀装 7.4
```

特点：省心、随系统升级，但版本受发行版仓库限制，多版本共存要靠 Remi 一类多版本仓库或手动编译。

### 7.2 多版本共存（编译/多版本仓库）

老项目常需要"一台机器多个 PHP 版本"，常见做法是为每个版本编译独立安装到 `/usr/local/php74`、`/usr/local/php56` 等前缀，各起一个 php-fpm 实例监听不同端口/sock，Nginx 按站点指向不同的 fastcgi_pass：

```bash
# 编译三要素（示意，依赖库与选项以官方 INSTALL 为准）
./configure --prefix=/usr/local/php74 --with-fpm-user=www \
  --enable-fpm --with-mysqli --with-pdo-mysql --with-gd --enable-mbstring
make && make install
# 随后复制 php.ini 与 php-fpm.conf 到 prefix 下并按需修改
```

特点：完全掌控版本与扩展，代价是编译依赖多、升级维护靠手工；用 Remi/SCL 多版本包可替代手工编译，按团队习惯选择。

### 7.3 容器化

PHP 版本、扩展全部固化进镜像（基础镜像 `php:7.4-fpm` + Dockerfile 里 `docker-php-ext-install` 安装扩展），环境即代码，"换台机器行为不一致"的问题被根除。代价是镜像构建与 CI 流程的维护成本，以及排障时多一层容器抽象（日志要引出来、`php.ini` 调整要重新构建或挂载）。

### 7.4 选型建议

- **临时验证/单机小站**：包管理器直装最快；
- **存量多版本老项目混跑**：多版本仓库或编译前缀隔离；
- **有 CI/CD 的团队**：一律容器化，把本文的安装步骤固化进 Dockerfile 与初始化脚本，让"项目安装"变成 `docker compose up` 一条命令。

## 八、安装后的基线检查清单

安装完成不代表可以交付使用，上线前按下面的清单做一次基线检查，能挡住绝大多数后续事故。

### 8.1 功能与数据

1. **注册/登录/发帖/回帖/上传附件**五条主链路各走一遍，附件上传重点看大文件与中文文件名（老程序常在中文文件名上出乱码或丢失）。
2. **伪静态/SEO 链接**：若开启伪静态，确认 Nginx 的 rewrite 规则与程序设置一致（404 或样式丢失多为规则缺失）。
3. **邮件发送**：找回密码依赖邮件时，配置 SMTP 后实际触发一次"发验证邮件"，邮件功能是论坛类系统安装后最容易"看起来正常实际不通"的一环。

### 8.2 安全与权限

1. **install 目录已删除**、`config` 目录不可从 Web 直接访问（浏览器访问 `http://站点/config/config_global.php` 应为 403/404 而不是空白或报错暴露路径）。
2. **phpinfo/探针类文件已清理**，全站搜索 `phpinfo(` 确认无残留。
3. **数据库账号最小化**：论坛专用账号只对论坛库有权限，未使用 root 连库。
4. **HTTPS**：登录态站点建议强制 HTTPS（证书与跳转配置），同时把站点 URL 设置同步改为 https，否则资源混用会引发告警与 Cookie 问题。

### 8.3 运维基线

1. **定时任务**：论坛程序的每日统计/缓存重建类任务（Discuz! 为 `cron` 相关功能，配合系统 crontab 触发 `php forum.php` 一类的入口，具体以程序说明为准）确认已配置。
2. **备份**：数据库每日备份（`mysqldump` + 异机存放）、附件目录定期同步，备份恢复演练至少做过一次。
3. **日志与监控**：php-fpm 慢日志（`slowlog` 配置）开启，Web 访问日志接入分析，站点可用性纳入拨测监控。

```mermaid
mindmap
  root((上线前<br/>基线检查))
    功能与数据
      注册登录发帖回帖
      附件上传含中文名
      伪静态与 SEO 链接
      邮件发送实测一次
    安全与权限
      install 目录已删
      config 不可直接访问
      phpinfo 探针已清理
      数据库账号最小权限
      强制 HTTPS
    运维基线
      定时任务已配置
      数据库每日备份
      备份恢复演练过
      慢日志与访问日志
      站点可用性拨测
```

图解说明：

- 三类检查对应三种失效模式：**功能没通（用户投诉）**、**权限没收（安全事故）**、**运维没配（数据丢失）**，缺任何一类都会在上线后付出代价。
- 安全项里「install 目录已删」与「config 不可直接访问」是两条硬性红线，可用 `curl -I http://站点/config/config_global.php` 直接验证返回码。
- 运维项中最容易被跳过的是**备份恢复演练**——备份文件存在不等于能恢复，只有真正导回去一次才知道备份是有效的。

## 九、小结

- 经典 PHP 论坛项目（Discuz! 等）安装四步曲：**上传程序 → 目录授权 → 建库授权 → Web 向导安装**，最后务必**删除 install 目录并收紧权限**。
- Comsenz（康盛创想）是 Discuz! 论坛的出品公司，历史下载地址为 `www.comsenz.com`；如今应以 Discuz! 官方站/GitHub 为准获取程序，避免使用不明整合包。
- 排错三板斧：看错误日志定位 PHP 报错、统一三方编码解决乱码、按向导检测清单补齐目录写权限；数据库连接问题优先排查主机地址（尤其容器/远程部署场景）。
- 通用方法论可以迁移到其他 PHP 项目：任何"安装向导"型 PHP 应用的安装，本质上都是"检查环境 → 解除写权限限制 → 配置数据库 → 完成后回收权限"这一循环。

## 相关笔记

- [php-appserv安装](php-appserv-install.md)
- [php-linux 环境安装](php-install-linux.md)
- [php-zend](php-zend.md)
