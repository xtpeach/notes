---
title: 搭建邮件服务
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# 搭建邮件服务

> **一句话**：用 Mailu + Docker 搭邮件服务，「把容器跑起来」只占一半工作量；另一半是 DNS（A / MX / SPF / DKIM / DMARC / PTR）——没有这些，邮件能发出去但进不了收件箱。

搭建邮件服务

参考资料：https://blog.csdn.net/weixin_52270081/article/details/124614060

## 一：简介

Mailu.io 是一款免费开源且性能强大、功能丰富的域名邮箱系统。它基于 Docker，具有部署简单，可移植性高，备份方便等多种优势。

主要的功能：

- **基本的邮件服务器**：IMAP、IMAP+、SMTP（收发与中继）
- **进阶电子邮件功能**：别名，域别名，自定义路由
- **Web 访问**：多个 Webmail 管理界面
- **用户功能**：别名，自动回复，自动转发，获取帐户
- **管理员功能**：全局管理员，公告，每域配额
- **安全**：强制启用 TLS，Let's Encrypt！，DKIM，防病毒扫描程序
- **反垃圾邮件**：自主学习，灰名单，DMARC 和 SPF

### 为什么选 Docker 化的方案

自建邮件服务涉及组件非常多：MTA（Postfix 负责 SMTP 收发）、MDA/LDA（Dovecot 负责 IMAP 存取）、反垃圾（SpamAssassin / rspamd）、防病毒（ClamAV）、DKIM 签名、Webmail、数据库、Web 管理端，再加上一套 SSL 证书。手工逐个安装配置需要几天，而 Mailu 把这些全部容器化，用一份 `docker-compose.yml` + 一份 `mailu.env` 描述完整拓扑，升级就是改镜像 tag，备份就是打包数据卷。

```text
Mailu 容器拓扑（docker-compose -p mailu up -d 后的样子）

                 公网                      宿主机
   ┌──────────────────────────┐   ┌───────────────────────────────────────┐
   │  别人的 MTA（发信方）     │   │  docker-proxy / 端口映射              │
   │  别人的 IMAP 客户端       │   │   25  465 587  993  80  443           │
   │  浏览器（Webmail/Admin）  │   └───────┬───────────────────────────────┘
   └────────────┬─────────────┘           │
                │                         ▼
                │            ┌──────────────────────────────────────┐
                └───────────►│ front（nginx：TLS 终结 + 反向代理）  │
                             └───┬─────────┬─────────┬────────────┘
              ┌──────────────────┘         │         └──────────────┐
              ▼                            ▼                        ▼
     ┌─────────────────┐        ┌───────────────────┐      ┌────────────────┐
     │ smtp（Postfix） │        │ imap（Dovecot）   │      │ web / webmail  │
     │ 收发 + 中继     │        │ 存取 + LDA 投递   │      │ 后台 / 网页邮箱 │
     └────┬───────┬────┘        └─────────┬─────────┘      └───────┬────────┘
          │       │                       │                        │
          ▼       ▼                       │                        │
  ┌───────────┐ ┌───────────┐             │               ┌────────▼───────┐
  │ antispam  │ │ antivirus │◄────────────┤               │ admin（flask） │
  │ rspamd    │ │ ClamAV    │             │               │ 管理 API/CLI   │
  └───────────┘ └───────────┘             │               └────────┬───────┘
                                          │                        │
                             ┌────────────▼────────────────────────▼───────┐
                             │ redis（缓存/队列）  +  数据存储（sqlite 等）  │
                             └──────────────────────────────────────────────┘

  数据落盘位置（备份就打包这里）：
    /mailu/  （docker-compose.yml、mailu.env、dkim 密钥）
    /var/lib/docker/volumes/  （邮件正文、数据库）
```

图解说明：

- `front` 是唯一对公网暴露的一层：它负责 TLS 终结与分发，smtp / imap / web 都挂在它后面。
- `antispam` 与 `antivirus` 是可选组件但很吃内存——低配机器不要勾选 ClamAV。
- `admin` 容器里的 `flask mailu` 命令是管理入口，创建管理员、重置密码都靠它。
- 备份边界很清晰：配置与密钥在 `/mailu`，邮件正文与数据库在数据卷，两处都要打包。

### 自建邮件的核心难点

邮件能不能「送出去并进收件箱」不只取决于服务本身，还取决于外部世界对你的信任度。主要有五道关卡：

1. **25 端口**：发信靠 SMTP 对端直连，云厂商默认封禁。
2. **IP 信誉**：新 IP 没有历史记录，容易被判定为垃圾源。
3. **PTR（反向 DNS）**：对方会反查发信 IP 的主机名，名字对不上会扣分或直接拒收。
4. **SPF**：DNS 里声明「哪些 IP 允许以我的域名发信」。
5. **DKIM / DMARC**：邮件签名与对齐校验，证明内容未被篡改且确实来自该域。

本篇的 DNS 配置部分，讲的就是把这几关逐个打通过去。

```mermaid
flowchart TD
    A[一封邮件从我的服务器发到 Gmail] --> B{出方向 25 通吗?}
    B -->|云厂商封禁| C[申请解封 25 端口<br/>或换实体服务器]
    B -->|通| D{对方查我的 PTR<br/>反向解析对得上吗?}
    C --> D
    D -->|无 PTR 或不匹配| E[扣分 容易进垃圾箱<br/>向 VPS 商申请 PTR]
    D -->|匹配 mail.域名| F{SPF 通过吗?}
    E --> F
    F -->|fail| G[对方判定伪造<br/>直接拒收或进垃圾箱]
    F -->|pass| H{DKIM 验签通过吗?}
    H -->|fail| I[无法证明未被篡改<br/>查 TXT 分段引号问题]
    H -->|pass| J{DMARC 对齐通过吗?}
    J -->|fail| K[按 p= 策略处置<br/>none/quarantine/reject]
    J -->|pass| L{IP 在黑名单里吗?}
    L -->|是| M[申请移除 SBL 等列表]
    L -->|否| N[进入收件箱 ✓]
    I --> O[修 DNS 记录后重发]
    G --> O
    K --> O
    M --> O
    O --> F
```

图解说明：

- 这是一条**串联**的关卡：任何一关不过，邮件要么被拒收、要么进垃圾箱，所以必须逐项 `dig` 验证。
- 前两关（25 端口、PTR）是「物理条件」，只能靠向云厂商/运营商申请；后三关（SPF/DKIM/DMARC）是自己写 DNS 就能解决的。
- 收件方原始邮件头里的 `Authentication-Results` 会同时给出 `spf=` / `dkim=` / `dmarc=` 三个结果，是判断卡在哪一关的最直接证据。

## 二：安装之前的准备

### 1：首先，你要确保你的服务器开启了 25 端口

测试方式：

```bash
telnet smtp.google.com 25    # 谷歌邮箱地址
```

或者

```bash
telnet smtp.qq.com 25        # 腾讯 qq 邮箱
```

没有屏蔽显示如下：

```text
root@mail:~# telnet smtp.qq.com 25
Trying 43.129.255.54
Connected to smtp.qq.com.
Escape character is '^]'.
220 newxmesmtplogicsvrsza9.qq.com XMail Esmtp QQ Mail Server.
```

**输出解读**：

- `Trying <IP>`：DNS 解析与 TCP 连接开始。
- `Connected to smtp.qq.com.`：三次握手成功，端口是通的。
- `Escape character is '^]'`：telnet 提示用 `Ctrl+]` 退出交互，用 `quit` 结束会话。
- `220 ...`：对端返回的 SMTP 欢迎横幅，`220` 表示服务就绪。这一行出现就说明链路完全正常。

屏蔽显示如下，一直在连接：

```text
root@mail:~$ telnet smtp.qq.com 25
Trying 203.205.232.7
```

一直停在 `Trying` 直到超时，说明出方向的 25 端口被丢弃（云厂商在网络层直接封禁，不会有任何回应）。

> 注：目前绝大多数云服务器基本都屏蔽了 25 端口，除非实体服务器，运营商基本不会屏蔽 25 端口的。

绝大多数云服务器，也可以申请解封 25 端口，我就是申请然后解封的。

当然，如果你作为营销每天发广告用的，估计也不会给你解封。如果要做广告营销，可以用实体服务器，数量上基本没有限制。

**补充说明**：云厂商封禁 25 的原因是防止垃圾邮件滥用；他们通常保留 465（隐式 TLS 的 SMTP 提交端口）和 587（STARTTLS 提交端口）用于「客户端发信」。但自建邮件服务器要**直接向对方 MX 投递**，必须用 25，这是硬性限制——所以只能申请解封。

其他几项同源的准备：

- **入方向 25**：别人给你发信时连你的 25 端口，同样要放开。
- **IP 信誉**：刚申请的云 IP 可能仍在某些黑名单里，测试一下；被列入 SBL 等列表时需要申请移除。
- **主机名一致性**：本机 hostname、PTR 记录、`mail.<域名>` 的 A 记录三处应当一致。

### 2：安装 docker 和 docker-compose

相对简单，自行安装即可。

确认方式：

```bash
docker version
docker-compose version     # 旧版独立命令
docker compose version     # 新版作为 docker 子命令
```

注意新版 Docker Compose V2 用 `docker compose`（空格），旧版是 `docker-compose`（连字符）。本笔记记录的命令用的是 `docker-compose`，若你的环境只有 V2，把命令里的连字符换成空格即可。

### 3：设置 DNS

将 `mail.YourDomain`（本人：`mail.ywbj.cc`）设置 A 记录到你的服务器 IP。

设置 mx 记录，`YourDomain` 指向 `mail.YourDomain`。如下图，我的 domain 是 `ywbj.cc`。

也就是说：

| 记录类型 | 主机名（Name） | 值（Value / Target） | 作用 |
| --- | --- | --- | --- |
| A | `mail` | 服务器公网 IP | 让 `mail.ywbj.cc` 能被解析 |
| MX | `@`（根域） | `mail.ywbj.cc` | 告诉全世界本域的邮件服务器在哪 |

要点：

- **MX 记录的值必须是主机名，不能是 IP**。所以必须先有 A 记录。
- MX 记录里的主机名**不要写成根域自身**（`ywbj.cc`），否则容易形成「MX 指向自己」的空循环。
- MX 可以设置优先级（priority），数字越小越优先。主备邮件服务器时配多条。
- 设置完成后用以下命令确认解析已生效（DNS 有 TTL，可能需要等几分钟）：

```bash
dig +short A mail.ywbj.cc
dig +short MX ywbj.cc
```

### 4：修改主机名（选用）

设置好主机名（服务器名，Hostname）是所有邮件服务器必不可少的一步，否则在发信时将会遇到各种错误。当然，不是很严谨也可以，一般不会出错。

```bash
vim /etc/hostname
# 添加自己的域名服务器
mail.ywbj.cc
```

改完 `/etc/hostname` 后建议同步 `/etc/hosts`，否则某些程序解析本机名会失败：

```bash
# /etc/hosts
127.0.1.1   mail.ywbj.cc mail
```

也可以用命令设置：

```bash
hostnamectl set-hostname mail.ywbj.cc
hostname -f       # 确认完整域名
```

主机名在邮件场景里之所以重要，是因为 MTA 会把它作为 SMTP 会话中 `EHLO` / `HELO` 报出的身份，对方会校验这个身份与反向 DNS 是否对得上。

## 三：Mailu 配置获取

官方自动生成 `docker-compose.yaml` 文件。

打开网站：https://setup.mailu.io/

**第一步**：选择 compose 方式。

**第二步**：设置路径与域名信息（主要邮箱域名和服务器显示名称）中应该填写您的根域名。

在 Linked Website URL 中填写邮件服务器主机名，我这里为 `mail.ywbj.cc`。

一定要勾选 **Enable the admin UI (and path to the admin UI)**，不然不会安装 Web 控制页面。

**第三步**：选择网页邮箱的面板。这里可以选择 Roundcube 和 Rainloop，您可以根据个人偏好来选择，我这里选择 Rainloop，Rainloop 支持中文显示。下面的三个选项分别是杀毒、WebDAV、邮件代收，您可以根据自己的需要来勾选。服务器配置较低，不建议勾选杀毒服务，也就是第一个。配置很低，可以都不选择。

> 说明：Mailu 较新的版本里网页邮箱选项已发生变化（Rainloop 的维护状态与替代方案随版本调整），可选面板与名称以你打开 setup 页面时实际看到的为准。

**第四步**：在 IP4 加上你服务器地址，在 public hostnames 加上自己的邮箱域名即可。`192.168` 这个是 docker 内部 IP，默认即可。

数据库选择：支持 Sqlite、MySQL 和 PostgreSQL。

PostgreSQL 支持自动部署，而 MySQL 需要手动部署，我这里默认 sqlite 即可。

最后 setup mailu 生成配置文件即可。

### 下载配置文件

生成后，会提示步骤，在服务器上，按步骤添加下载配置文件即可。

```bash
# 创建目录
mkdir /mailu

# 进入目录
cd /mailu

# 下载配置文件
wget https://setup.mailu.io/1.9/file/3e320eca-4b9d-46cd-9268-98e4a4f9ede7/docker-compose.yml
wget https://setup.mailu.io/1.9/file/3e320eca-4b9d-46cd-9268-98e4a4f9ede7/mailu.env
```

> 上面两个 URL 中的 UUID 是 setup 页面为你的那一次配置生成的，**只能用于你自己的那份配置**，请以页面上给出的实际地址为准。路径里的 `1.9` 是当时生成配置所用的 Mailu 版本。

下载完成后，在 mailu 目录启动即可，注：需要用到 80 端口。

```bash
# 启动
docker-compose -p mailu up -d
```

启动后，需设置密码 `123456` 为自己设置的密码。

```bash
docker-compose -p mailu exec admin flask mailu admin admin ywbj.cc 123456
```

**命令解读**：

- `-p mailu`：指定 compose 项目名为 `mailu`，容器名会带这个前缀。
- `up -d`：创建并后台启动所有服务。
- `exec admin`：在名为 `admin` 的服务容器里执行命令。
- `flask mailu admin <用户名> <域名> <密码>`：Mailu 的命令行管理工具，创建管理员账户，等价于 `docker-compose -p mailu exec admin flask mailu admin ...`。

**密码安全提醒**：示例里的 `123456` 只是占位符，实际部署请用强密码，且不要把带真实密码的命令留在 shell 历史里（可用 `history -d` 或用变量传入）。

### 启动后的检查

```bash
docker-compose -p mailu ps          # 看各服务状态
docker-compose -p mailu logs -f     # 跟随日志
ss -lntp | grep -E ':25|:465|:587|:993|:80|:443'
```

应当能看到 25（SMTP）、465 / 587（提交）、993（IMAPS）、80 / 443（Web）端口在监听。**缺任何一个都要查原因**，尤其是 25 与 443。

```text
端口与数据流：谁在什么时候连哪个端口

  发信（我的服务器 → 对方）  走 25，必须直连对方 MX
  ┌──────────┐  SMTP:25   ┌──────────────┐
  │ mailu    │───────────►│ 对方 MX 服务器│   ← 云厂商常封，必须申请解封
  │ smtp     │            │ (gmail/qq)   │
  └──────────┘            └──────────────┘

  收信（对方 → 我的服务器）  对方查我域名的 MX 记录后连我的 25
  ┌──────────────┐  SMTP:25   ┌──────────┐
  │ 对方 MTA     │───────────►│ mailu    │   ← 入方向 25 也要放行
  └──────────────┘            │ smtp     │
                              └──────────┘

  客户端提交（邮件客户端 → 我的服务器）  不走 25
  ┌──────────┐  465 隐式 TLS   ┌──────────┐
  │ Foxmail/ │───────────────►│ mailu    │   465 = 一连上就是 TLS
  │ 手机邮箱 │───────────────►│ front    │   587 = STARTTLS 升级
  └──────────┘  587 STARTTLS  └──────────┘

  客户端读信
  ┌──────────┐  993 IMAPS     ┌──────────┐
  │ 客户端   │───────────────►│ imap     │   IMAP over TLS
  └──────────┘                └──────────┘

  Web
  ┌──────────┐  80 / 443      ┌──────────┐
  │ 浏览器   │───────────────►│ front    │   80 还承担 Let's Encrypt 验证
  └──────────┘                └──────────┘

  端口速记：25 = 服务器之间对投（硬性依赖）；465/587 = 客户端提交；
            993 = 客户端读信；80/443 = 网页 + 证书签发
```

图解说明：

- **只有 25 是不可替代的**：服务器之间的投递只能用它，这也是云厂商封禁后必须申请解封的原因；465/587 只是给客户端用的提交端口，替代不了。
- 80 端口有两个用途：既是 HTTP 访问入口，也是 Let's Encrypt HTTP 验证的必要通道，缺了它证书签不下来。
- 「能发不能收」几乎总是入方向 25 没放行，或 MX 记录没生效——用 `dig +short MX 域名` 与 `ss -lntp | grep :25` 两边一对照就能定位。

## 四：Mailu 的 email 相关配置

### 1：登录

上面设置的 admin 账户，所有邮箱账户为 `admin@ywbj.cc`，密码为 `123456`，选择登录 admin 即可，因为还需要一些配置。webmail 为网页版邮箱。

访问入口：

- 管理后台：`https://mail.ywbj.cc/admin`
- 网页邮箱：`https://mail.ywbj.cc/webmail`

### 2：查看 DNS 及生成密钥

至于为什么要设置这些，因为不设置的话，虽然可以发邮箱，但是你的邮件基本都会进入别人的垃圾邮件，所以需要设置这些。让自己的邮箱更正规，更安全。可以顺利到达对方的邮箱。

在 **邮件域 > 详细**，查看 DNS 记录，右上角有生成密钥选项，同时生成密钥。

**这些记录各自的作用**：

| 记录 | 作用 | 不配的后果 |
| --- | --- | --- |
| SPF（TXT） | 声明哪些 IP 可用本域发信 | 对方可能判定伪造，直接拒收或进垃圾箱 |
| DKIM（TXT） | 用私钥给邮件签名，对端用 DNS 里的公钥验签 | 无法证明邮件未被篡改与来源真实 |
| DMARC（TXT） | 规定 SPF/DKIM 校验失败时如何处理，并提供报告地址 | 缺乏对齐声明，信誉分降低 |
| MX | 指明本域邮件服务器 | 别人无法给你发信 |
| A / PTR | 正向与反向解析一致 | 反向解析不匹配，多数收件方会扣分甚至拒收 |

**SPF 的写法示意**（以 Mailu 页面给出的实际值为准）：

```text
v=spf1 mx a:mail.ywbj.cc -all
```

- `v=spf1`：版本标识。
- `mx` / `a:mail.ywbj.cc`：允许 MX 记录指向的服务器和该主机名的 A 记录发信。
- `-all`：硬失败，其他 IP 一律不算本域授权。`-all` 比 `~all`（软失败）更严格，建议确认所有发信源都已列入后再用。

**DKIM 的机制**：Mailu 生成的密钥对里，私钥留在服务器用于给每封外发邮件的指定头部（`From`、`To`、`Subject`、`Date` 等）做哈希签名，把签名放进 `DKIM-Signature` 头；公钥以 TXT 记录发布到 DNS，对端取公钥验签。签名还包含时间戳与 `h=` 字段列表，因此邮件在传输中被改动会验签失败。

**DMARC 的写法示意**：

```text
v=DMARC1; p=quarantine; rua=mailto:dmarc@ywbj.cc
```

- `p=`：策略，`none`（只报告）/ `quarantine`（进垃圾箱）/ `reject`（拒收）。建议从 `none` 起步观察一段时间，确认没有漏配的发信源后再收紧。
- `rua=`：聚合报告接收地址。

### 3：在域名管理上设置 DNS 及密钥

我这里用的 cloudflare 管理的，所以在 cloudflare 添加即可。

需要注意一点，DNS DKIM 条目，中间有个 `""`，需要去掉，然后和上面连接到一起。

**这是一个很常见的坑**：DKIM 的公钥很长，某些 DNS 服务商会把它拆成多段字符串并用双引号包裹（例如 `"v=DKIM1; k=rsa; " "p=MIGfMA0..."`），而在 TXT 记录语义里这些引号只是分片标记，**合并后必须连成一个连续字符串**。如果在 Cloudflare 里粘贴了带引号的分段内容，解析出来的值就会包含多余字符，导致验签失败。正确做法是去掉引号、把内容首尾相接。

另外两点 Cloudflare 相关注意：

- **MX 记录不能用 Cloudflare 的代理（橙色云朵）**。邮件走 SMTP 协议，不是 HTTP，代理不适用；MX 与 mail 子域的 A 记录都应设为「仅 DNS」（灰色云朵）。
- **TTL**：改 DNS 前可以先把 TTL 调低（如 300 秒），稳定后再调回。

添加完，大概如下：

```text
类型   名称                      内容                                   TTL
A      mail                      <服务器公网IP>                          自动
MX     @                         mail.ywbj.cc  (优先级 10)               自动
TXT    @                         v=spf1 mx a:mail.ywbj.cc -all           自动
TXT    _dmarc                    v=DMARC1; p=quarantine; rua=mailto:...  自动
TXT    <selector>._domainkey     v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3...    自动
```

验证是否生效：

```bash
dig +short TXT ywbj.cc                    # SPF
dig +short TXT _dmarc.ywbj.cc              # DMARC
dig +short TXT <selector>._domainkey.ywbj.cc   # DKIM，selector 见 Mailu 页面
dig +short MX ywbj.cc
```

### 4：邮件发送测试

点击网页邮箱，或者 `https://mail.ywbj.cc/webmail` 访问网页版。

测试发送谷歌邮箱。

登录谷歌邮箱查看并回复。

收到邮件。

如果邮件进了垃圾箱，点开「显示原始邮件」查看 `Authentication-Results` 头，理想情况是：

```text
Authentication-Results: mx.google.com;
  dkim=pass header.i=@ywbj.cc;
  spf=pass (google.com: domain of admin@ywbj.cc designates <你的IP> as permitted sender);
  dmarc=pass header.from=ywbj.cc
```

三项都是 `pass` 才算配置到位。哪一项 `fail` 或 `neutral`，就对应去查哪一条 DNS 记录。

### 5：测试垃圾邮件匹配度

打开网址：https://www.mail-tester.com/ ，发送一封到提示的邮件地址。

发送后确认即可。

查看扣分的选项。

扣分的这两点：

1. 邮件内容，我随便打了一串字母，所以识别不到正规内容，如果正规内容，这是可以避免的。
2. 反向 DNS，这个需要在 VPS 供应商或者实体服务器的电信运营商设置，可以自己联系让他们设置。

当然，这样已经可以，不影响正常发送邮箱服务，除非对方邮箱设置非常严格已经机密。

到这里，mailu 邮件搭建完成。

**补充：反向 DNS（PTR）**。反向解析不是你的 DNS 服务商能设置的，而是由**拥有该 IP 的机构**（VPS 供应商 / 运营商）设置，路径通常是「VPS 控制台 → 网络 → 反向 DNS」，或者提交工单请对方把 `你的IP` 的 PTR 指向 `mail.ywbj.cc`。自查：

```bash
dig +short -x <你的服务器公网IP>
# 期望输出 mail.ywbj.cc
```

只有正向（`mail.ywbj.cc` → IP）与反向（IP → `mail.ywbj.cc`）**两个方向都一致**，才能通过最严格的 FCrDNS（Forward-Confirmed Reverse DNS）检查。

## 五、完整部署流程示例

```mermaid
sequenceDiagram
    participant O as 运维
    participant D as DNS 服务商
    participant S as 服务器
    participant M as Mailu 容器组
    participant G as Gmail（验证方）
    O->>S: telnet smtp.qq.com 25 自检出方向
    S-->>O: 220 横幅 = 25 通；停在 Trying = 被封
    O->>D: 配 A 记录 mail → 公网 IP
    O->>D: 配 MX 记录 @ → mail.域名
    O->>D: dig +short A / MX 确认生效
    O->>S: hostnamectl set-hostname mail.域名
    O->>S: mkdir /mailu && cd /mailu
    O->>S: wget docker-compose.yml + mailu.env
    O->>M: docker-compose -p mailu up -d
    M-->>O: Creating mailu_xxx ... done（9 个服务）
    O->>M: exec admin flask mailu admin admin 域名 密码
    O->>S: ss -lntp 确认 25/465/587/993/80/443
    O->>D: 后台生成 DKIM 密钥，填 SPF/DKIM/DMARC TXT
    O->>G: webmail 发一封测试邮件
    G-->>O: Authentication-Results 三项 pass？
    O->>O: mail-tester.com 打分，定位扣分项（常见是 PTR）
```

图解说明：

- 顺序很重要：**先确认 25 端口与 DNS，再启动容器**；反过来做会陷入「装好了却发不出去」的死胡同。
- 部署阶段结束的标志不是容器全 `done`，而是 `ss -lntp` 里六个端口齐全 + 三条 `dig` 都能查到预期值。
- 发信验证要看收件方的原始邮件头，而不是「我这边没报错」——`Authentication-Results` 三项 `pass` 才是配置到位的证据。

把上面的步骤串成一份从零到可用的命令清单：

```bash
# ---------- 0) 端口与 DNS 自检 ----------
$ telnet smtp.qq.com 25
Trying 43.129.255.54
Connected to smtp.qq.com.
Escape character is '^]'.
220 newxmesmtplogicsvrsza9.qq.com XMail Esmtp QQ Mail Server.
# （若一直停在 Trying，说明 25 被封，去云厂商控制台申请解封）

$ dig +short A mail.ywbj.cc
203.0.113.25
$ dig +short MX ywbj.cc
10 mail.ywbj.cc.

# ---------- 1) 主机名 ----------
$ vim /etc/hostname            # 写入 mail.ywbj.cc
$ hostnamectl set-hostname mail.ywbj.cc
$ hostname -f
mail.ywbj.cc

# ---------- 2) 环境 ----------
$ docker version --format '{{.Server.Version}}'
24.0.7
$ docker-compose version
docker-compose version 1.29.2, build 5becea4c

# ---------- 3) 拉取配置并启动 ----------
$ mkdir /mailu && cd /mailu
$ wget https://setup.mailu.io/1.9/file/3e320eca-4b9d-46cd-9268-98e4a4f9ede7/docker-compose.yml
--2026-12-14 10:00:01--  https://setup.mailu.io/1.9/file/3e320eca-.../docker-compose.yml
Saving to: 'docker-compose.yml'
docker-compose.yml          100%[====>]   4.21K  --.-KB/s    in 0s

$ wget https://setup.mailu.io/1.9/file/3e320eca-4b9d-46cd-9268-98e4a4f9ede7/mailu.env

$ docker-compose -p mailu up -d
Creating network "mailu_default" with the default driver
Creating mailu_antispam ... done
Creating mailu_antivirus ... done
Creating mailu_admin ... done
Creating mailu_redis ... done
Creating mailu_webmail ... done
Creating mailu_front ... done
Creating mailu_smtp ... done
Creating mailu_imap ... done
Creating mailu_web ... done

# ---------- 4) 创建管理员 ----------
$ docker-compose -p mailu exec admin flask mailu admin admin ywbj.cc 123456
Creating admin user admin@ywbj.cc
Password: 123456

# ---------- 5) 检查端口 ----------
$ ss -lntp | grep -E ':25|:465|:587|:993|:80|:443'
LISTEN 0  128  0.0.0.0:25    0.0.0.0:*  users:(("docker-proxy",...))
LISTEN 0  128  0.0.0.0:465   0.0.0.0:*
LISTEN 0  128  0.0.0.0:587   0.0.0.0:*
LISTEN 0  128  0.0.0.0:993   0.0.0.0:*
LISTEN 0  128  0.0.0.0:80    0.0.0.0:*
LISTEN 0  128  0.0.0.0:443   0.0.0.0:*

# ---------- 6) DNS 生效确认 ----------
$ dig +short TXT ywbj.cc
"v=spf1 mx a:mail.ywbj.cc -all"
$ dig +short TXT _dmarc.ywbj.cc
"v=DMARC1; p=quarantine; rua=mailto:dmarc@ywbj.cc"
$ dig +short -x 203.0.113.25
mail.ywbj.cc.
```

之后在浏览器打开 `https://mail.ywbj.cc/admin` 登录后台，在「邮件域 → 详细」里查看并补齐 DNS 记录、生成 DKIM 密钥，再到 `https://mail.ywbj.cc/webmail` 发一封测试邮件到 Gmail，最后用 mail-tester.com 打分。

**输出说明**：

- `Creating mailu_xxx ... done`：每个服务一个容器，全部 `done` 才算启动成功；有 `ERROR` 要看 `docker-compose -p mailu logs <服务名>`。
- `ss -lntp` 里出现 25/465/587/993/80/443 说明监听正常；只有 80 而没有 443 说明证书还没签发成功（Let's Encrypt 需要 80 端口做 HTTP 验证）。
- 三条 `dig` 分别确认 SPF、DMARC、PTR 已生效；DKIM 那条要按实际 selector 查询。

## 六、常见问题与注意事项

```mermaid
flowchart TD
    A[邮件服务出问题] --> B{现象是什么?}
    B -->|容器起不来/反复重启| C[docker-compose -p mailu ps<br/>logs --tail=100 front/smtp]
    B -->|能发不能收| D{入方向 25 通吗?}
    B -->|全进垃圾箱| E[看收件方原始邮件头<br/>Authentication-Results]
    B -->|证书签发失败| F[Let's Encrypt 需 80 公网可达]
    B -->|发信被直接拒收| G[对方返回 4xx/5xx<br/>看 SMTP 响应码]
    C --> C1{日志里是什么?}
    C1 -->|Address already in use :80| C2[nginx/apache 占用 80<br/>ss -lntp | grep :80]
    C1 -->|mailu.env 域名/密钥错误| C3[重新生成配置]
    C1 -->|OOM / 内存不足| C4[关掉 antivirus<br/>ClamAV 很吃内存]
    D --> D1[查安全组 + firewalld<br/>确认 MX 记录已生效]
    E --> E1{哪一项不是 pass?}
    E1 -->|spf=fail| E2[查 TXT @ 的 v=spf1 记录]
    E1 -->|dkim=fail| E3[查 selector._domainkey<br/>注意去掉分段引号]
    E1 -->|dmarc=fail| E4[查 _dmarc TXT<br/>确认与 From 域对齐]
    E1 -->|三项 pass 仍进垃圾箱| E5[PTR / IP 黑名单 / 邮件内容]
    F --> F1[确认 Cloudflare 代理已关<br/>A 记录指向本机 + 放行 80/443]
```

**1. 容器起不来 / 反复重启**

图解说明：

- 先按**现象**分类，再往日志和 DNS 两侧下钻，比一上来就重装容器快得多。
- 「全进垃圾箱」是最需要耐心的一类：必须看收件方的原始邮件头，由 `spf=` / `dkim=` / `dmarc=` 三项结果决定查哪条 DNS。
- 三项全 `pass` 仍进垃圾箱时，问题就不在 DNS 而在**信誉**（PTR、IP 黑名单、内容质量），这类只能靠向供应商申请或长期养 IP。

```bash
docker-compose -p mailu ps
docker-compose -p mailu logs --tail=100 front
docker-compose -p mailu logs --tail=100 smtp
```

常见原因：80 端口被 nginx / apache 占用（`ss -lntp | grep :80`）、`mailu.env` 里的域名或密钥写错、内存不足（勾了杀毒的 ClamAV 很吃内存，建议 2GB 以上）。

**2. 证书签发失败**

Let's Encrypt 需要 80 端口从公网可达。确认：域名 A 记录已指向本机、云厂商安全组放行 80 / 443、本机防火墙（firewalld / ufw）放行、Cloudflare 代理已关闭。

**3. 能发不能收**

对方连不上你的 25 端口。检查安全组与防火墙是否放行**入方向** 25，并确认 MX 记录已生效。

**4. 发出去全进垃圾箱**

按顺序排查：SPF / DKIM / DMARC 是否 `pass`（看收件方原始邮件头）→ PTR 是否与 `mail.<域名>` 一致 → IP 是否在黑名单（可用 mail-tester 的评分项定位）→ 邮件内容是否正常（纯乱码会被内容过滤器扣分）。

**5. Cloudflare 代理导致收信失败**

MX 与 mail 的 A 记录必须设为「仅 DNS」，橙色云朵只对 HTTP 生效。

**6. DKIM TXT 记录带引号**

见 4.3 节，去掉分段引号后首尾相连。

**7. 忘记管理员密码**

重新执行创建命令即可重置（同名用户会被更新）：

```bash
docker-compose -p mailu exec admin flask mailu admin admin ywbj.cc <新密码>
```

**8. 数据备份**

Mailu 的数据都在数据卷或挂载目录里，备份就是打包它：

```bash
docker-compose -p mailu stop
tar -czf mailu-backup-$(date +%F).tar.gz /mailu /var/lib/docker/volumes
docker-compose -p mailu start
```

停止期间收发的邮件会在恢复后重新投递（对方会重试），但停机时间越短越好。定期备份是必须做的——自建邮件服务没有任何「云端容灾」。

**9. 升级 Mailu**

改 `docker-compose.yml` 里的镜像 tag，然后 `docker-compose -p mailu pull && docker-compose -p mailu up -d`。**大版本升级前务必先备份并读对应版本的发行说明**，Mailu 各版本的配置项与服务编排有过较大变动。

**10. 别用自建邮件发营销邮件**

新 IP 信誉为零，批量投递极易被封 IP、进黑名单，之后正常邮件也发不出去。原笔记也提到：如果要做广告营销，可以用实体服务器，数量上基本没有限制。事务性邮件（注册验证、通知）才是自建邮服的合理场景。

**11. 其他端口别漏**

除了 25，客户端提交邮件用 465（隐式 TLS）或 587（STARTTLS），读信用 993（IMAPS）。如果只用网页邮箱，这些端口可以不对外开放，但对外提供客户端接入时必须都放行。

## 七、小结

自建邮件服务的本质是**「搭服务」+「建信任」两件事**，前者 Docker 帮你解决了九成，后者只能自己一步步做：

- **准备**：确认 25 端口未被封（`telnet smtp.qq.com 25`），安装 docker / docker-compose，配好 A 与 MX 记录，设好 hostname。
- **部署**：用 https://setup.mailu.io/ 生成 `docker-compose.yml` 与 `mailu.env`，放进 `/mailu`，`docker-compose -p mailu up -d` 启动，再用 `flask mailu admin` 创建管理员。
- **建信任**：在后台查看 DNS 记录并生成 DKIM 密钥，把 SPF、DKIM、DMARC 填进域名解析（DKIM 记得去掉分段引号），申请 PTR 反向解析。
- **验证**：webmail 发信到 Gmail 看 `Authentication-Results` 是否三项 `pass`，再用 https://www.mail-tester.com/ 打分定位扣分项。

最后一句经验：**邮件能发出去 ≠ 能进收件箱**。技术部署半天就能完成，信誉与 DNS 记录才是决定成败的地方，其中 PTR（反向 DNS）和 IP 信誉只能靠向供应商申请获得，最容易被忽略。

## 相关笔记

- [docker run转 docker-compose](docker-run-to-docker-compose.md)
- [docker 基础概念](docker-basic-concepts.md)
- [docker 安装(linux)](docker-install-linux.md)
- [docker 执行容器内命令](docker-exec-in-container.md)
- [docker 装 sonar](docker-install-sonar.md)
