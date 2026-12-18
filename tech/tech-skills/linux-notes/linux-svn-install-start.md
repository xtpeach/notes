---
title: Linux<svn 安装启动>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<svn 安装启动>

> **一句话**：SVN 服务端搭建只有三步——装 subversion、`svnadmin create` 建库、改 `conf/` 下三个配置文件后 `svnserve -d -r` 启动；三个配置文件必须**顶格写**且路径段要对，否则「配了不生效」。

## 集中式 vs 分布式

```mermaid
flowchart LR
    subgraph SVN 集中式
      S1[中心版本库<br/>全部历史] -->|checkout| C1[工作副本 A]
      S1 -->|checkout| C2[工作副本 B]
      C1 -->|commit 必须联网| S1
      C2 -->|commit 必须联网| S1
    end
    subgraph Git 分布式
      G1[远程仓库] -->|clone| L1[本地完整仓库]
      L1 -->|本地 commit 离线可用| L1
      L1 -->|push| G1
    end
```

图解说明：

- SVN 的版本号是**全局递增整数**，所以「r123」在整个版本库内唯一，日志、diff 都用它做定位；Git 用哈希。
- SVN 的历史只在服务器上，断网就提交不了；但好处是权限可以精确到目录（authz 路径级授权），这正是很多企业保留它的原因。
- 工作副本只是「当前版本的一份拷贝」，不是完整仓库，这也是 SVN 分支用目录复制实现的原因。

## 一、背景：SVN 是什么，为什么还在用

Subversion（简称 SVN）是一款集中式的版本控制系统，由 CollabNet 于 2000 年发起，用来替代 CVS。它采用 **集中式（centralized）** 模型：所有版本历史存放在一台中心服务器上的**版本库（repository）**里，开发者把工作副本（working copy）检出（checkout）到本地，修改后提交（commit）回服务器。SVN 在 2005–2012 年前后是企业界最主流的版本控制工具，目前在金融、嵌入式、部分传统软件企业中仍有大量存量项目。

和 Git 的关键差异：

| 维度 | SVN | Git |
| --- | --- | --- |
| 模型 | 集中式，单一中心版本库 | 分布式，人人都是完整仓库 |
| 分支 | 目录复制（`svn copy`），轻量但需网络 | 指针式分支，本地秒建 |
| 历史 | 只在服务器，本地只有工作副本 | 本地即完整历史，可离线提交 |
| 权限 | 目录级细粒度控制（authz） | 仓库级为主，路径级需额外方案 |
| 原子性 | 提交是原子的（要么全成要么全败） | 提交是原子的 |

SVN 的核心优势在于**路径级权限控制**：可以对 `/trunk`、`/branches/x`、`/tags/y` 分别授权，这对需要"只让某供应商看到某个子目录"的场景非常方便，这也是很多企业保留 SVN 的原因。

在 Linux 上搭建 SVN 服务，最常用的方式是 `svnserve`（SVN 自带的轻量级服务器，使用 `svn://` 协议，默认端口 3690）。它不需要 Apache + mod_dav_svn，配置简单、内存占用低，适合中小团队。另一种方式是 HTTP/HTTPS 协议（Apache + mod_dav_svn），适合需要走 80/443 端口穿透防火墙或需要和 LDAP 集成的场景。本文记录的是 `svnserve` 方式。

## 二、核心概念

### 2.1 版本库（repository）与版本号

版本库是存放所有历史数据的地方，本质上是一个带版本管理能力的数据库目录。SVN 的版本号是**全局递增的整数**（从 0 开始）：每次提交让整个版本库的版本号 +1，而不是像 Git 那样用哈希。所以 SVN 里"r123"指的就是第 123 次提交，且这个版本号在整个版本库内唯一。

### 2.2 `svnadmin` 与 `svn` 的分工

- `svnadmin`：服务端工具，用于**创建/维护版本库**（`create`、`dump`、`load`、`hotcopy`、`verify`）。只在服务器上用。
- `svn`：客户端工具，用于检出、提交、更新、查看日志等。客户端和服务端都会装。
- `svnserve`：SVN 服务器进程，提供 `svn://` 访问。
- `svnversion`：报告工作副本的版本状态（已修改、混合版本等）。原文用 `svnversion --version` 来确认安装成功，但它**不是**最直观的验证方式——用 `svn --version` 更合适（见下文）。

### 2.3 版本库目录结构

`svnadmin create` 之后会在目录下生成这样一批文件：

```text
/var/svn/svnrepository/
├── conf/          # 配置文件目录（本文重点）
│   ├── authz           # 权限控制文件
│   ├── passwd          # 账号密码文件
│   └── svnserve.conf   # SVN 服务主配置
├── db/            # 版本化数据（实际的历史内容都在这里）
│   ├── revs/           # 各版本内容
│   ├── revprops/       # 各版本属性（作者、时间、日志）
│   └── ...
├── format         # 版本库格式版本号
├── hooks/         # 钩子脚本（pre-commit、post-commit 等）
├── locks/         # 锁数据
└── README.txt
```

三个配置文件的职责：

| 文件 | 作用 |
| --- | --- |
| `passwd` | 定义用户名与明文密码（账号文件） |
| `authz` | 定义"哪个用户对哪个路径有什么权限"（权限文件） |
| `svnserve.conf` | 服务主配置：是否允许匿名、账号文件与权限文件指向哪、认证域叫什么 |

### 2.3.1 三个配置文件怎么串起来

```mermaid
flowchart TD
    S[svnserve.conf 主配置] -->|anon-access| A1[匿名用户权限<br/>none / read / write]
    S -->|auth-access| A2[已认证用户权限]
    S -->|password-db = passwd| P[passwd 账号文件<br/>[users] 帐号=密码]
    S -->|authz-db = authz| Z[authz 权限文件<br/>[groups] + [路径] 段]
    S -->|realm| R[认证域<br/>客户端凭据缓存的键]
    C[客户端 svn://host/] --> S
    P -->|验证用户名密码| C
    Z -->|判断该用户对该路径的 r/rw| C
    R --> C
```

图解说明：

- `svnserve.conf` 是入口，它决定「匿名能不能进」「认证用哪个账号文件」「授权用哪个权限文件」。
- `passwd` 只回答「你是谁」，`authz` 才回答「你能干什么」，两者职责分离，改权限不用动密码。
- `realm` 不参与权限判断，它只是客户端缓存凭据时的名字空间；多版本库时给不同 realm 能避免「换库后权限不对」。

### 2.4 authz 的权限模型

`authz` 的语法有三个层次：

1. `[groups]` 段：定义用户组，`组名 = 用户1, 用户2`；
2. 路径段：`[版本库名:路径]` 或简写 `[路径]`，如 `[repos:/trunk]`、`[/]`、`[/branches/secret]`；
3. 授权行：`用户或组 = 权限`，权限可写 `r`（只读）、`rw`（读写）、空（无权限）。

其中 `*` 是匿名用户的通配符，`@组名` 表示引用组。路径段里的 `[/]` 表示**该版本库的根目录**；如果配置的是多版本库，需要写成 `[版本库名:/]` 这种带库名的形式。原文用的是简写形式 `[/]`，在 `svnserve -r` 指向单个版本库时可用。

授权行之间有**覆盖关系**：越具体的路径段优先级越高。也就是说，`[/]` 给 `dan=rw`，`[/branches/secret]` 给 `dan=`（空，即无权限），那么 dan 对 `/branches/secret` 就没有权限。

### 2.4.1 authz 路径段的覆盖关系

```text
[groups]
dev = dan, alice
ops = w

[/]                      ← 根路径段（多库时写 [svnrepository:/]）
dan = rw                 dan 对根可读写
w   = r                  w 只读
*   =                    匿名无权限

[/branches/secret]       ← 更具体的路径段，完全覆盖 [/] 的授权
@dev = rw                只有 dev 组可读写
*    =                   其余全部无权限（dan 如果不在 dev 组也进不来）

[/trunk]                 ← 单独声明的子目录，不会继承 [/] 的授权
alice = r                alice 在此只读
dan   = rw               必须在此重新写一遍，否则 dan 在 trunk 无权限

匹配规则（从上到下理解）：
  1. 找到「路径段」——选与请求路径最匹配的那一段，而不是逐行合并
  2. 在该段内找「用户行」或「@组行」，找到即用
  3. 段内重复授权同一用户时，以后面的行为准
  4. 段内既无用户行也无 * 行 → 看 svnserve.conf 的 anon-access / auth-access
```

图解说明：

- authz 不是「逐层继承 + 叠加」，而是「**选中最具体的一段，整段生效**」，这是权限配错的头号原因。
- 给子目录单独写了路径段后，父目录的授权不会自动延伸过来，必须在该段里把需要的用户补齐。
- `* =` 是显式拒绝匿名的常用写法；不写 `*` 行时，匿名权限由 `svnserve.conf` 的 `anon-access` 决定。

### 2.5 认证域（realm）

`realm` 是认证时使用的"名字空间"，客户端在认证成功后会缓存这个 realm 对应的凭据（默认存在 `~/.subversion/auth/`）。它的值本身不影响权限，只是用于区分不同版本库的身份缓存。习惯上写成版本库所在目录路径，这样多个版本库之间不会串凭据。

## 安装与启动流程

```mermaid
flowchart TD
    A[yum install subversion] --> B[rpm -ql subversion<br/>svn --version 确认 ra_svn]
    B --> C[svnadmin create /var/svn/svnrepository<br/>目录须不存在或为空]
    C --> D[cd conf/]
    D --> E[vi passwd<br/>[users] 帐号=密码]
    E --> F[vi authz<br/>[路径] 用户=rw/r/空]
    F --> G[vi svnserve.conf<br/>anon-access / auth-access<br/>password-db / authz-db / realm]
    G --> G1{配置行顶格了吗?<br/>去掉 # 了吗?}
    G1 -->|否| G
    G1 -->|是| H[svnserve -d -r /var/svn/svnrepository]
    H --> I[ps -ef 看进程<br/>ss -lntp 看 3690]
    I --> J[firewall-cmd 放行 3690/tcp]
    J --> K[客户端 svn checkout svn://host/]
    K --> L{报什么错?}
    L -->|E170013 连不上| L1[服务没起 / 防火墙 / -r 与 URL 不匹配]
    L -->|E170001 授权失败| L2[用户名密码错或 authz 路径段没给权限]
    L -->|E200014 路径不存在| L3[URL 写错或 -r 指向不对]
    L -->|成功| M[svn add + commit<br/>版本号递增即验证通过]
```

图解说明：

- 流程里唯一的「静默失败点」是 `svnserve.conf`：**行首多一个空格配置项就被忽略**，不会报错，表现为「明明配了却不生效」。
- `svnadmin create` 要求目标目录不存在或为空，所以先 `mkdir -p` 再 create 只有在空目录时才成立。
- 三种常见错误码正好对应三类原因，记住它们比背命令更省时间：E170013=网络/服务，E170001=账号权限，E200014=路径。

## 三、详细安装与启动步骤

安装步骤如下：

### 3.1 安装 Subversion

```bash
yum install subversion
```

说明：

- CentOS/RHEL 7 的 base 源里就带 subversion（1.7.x 之类的版本），一般不需要额外配源。CentOS 8+ / Rocky / AlmaLinux 可能需要先启用 `AppStream` 仓库；**具体版本以实际发行版为准**。
- Debian/Ubuntu 上是 `apt-get install -y subversion`。
- 如果系统版本太老需要新版本，可以考虑从源码编译或使用第三方源，但通常没必要——SVN 客户端与服务端跨版本兼容性较好。
- 建议安装后确认 `svnserve` 可执行文件存在。

### 3.2 确认安装位置与版本

```bash
rpm -ql subversion
```

`rpm -ql <包名>` 列出该包安装的所有文件路径。输出会包含：

```text
/etc/subversion/config
/etc/subversion/servers
/usr/bin/svn
/usr/bin/svnadmin
/usr/bin/svndumpfilter
/usr/bin/svnlook
/usr/bin/svnserve
/usr/bin/svnversion
/usr/bin/svnsync
...
```

可以看到 svn 在 bin 目录下生成了几个二进制文件。

再输入：

```bash
/usr/bin/svnversion --version
```

就可以查看 svn 的版本，这样就说明 svn 安装成功。

典型输出（示意）：

```text
svnversion, version 1.7.14 (r1542130)
   compiled Apr 12 2018, 12:00:00
```

补充说明：`svnversion` 的本职工作是报告工作副本的版本状态，用它验证安装只是借用它带 `--version`。更直观的验证是：

```bash
svn --version
svnserve --version
svnadmin --version
```

`svn --version` 输出里的 `The following repository access (RA) modules are available:` 一段最值得关注，它会列出支持的协议模块，例如：

```text
* ra_svn : Module for accessing a repository using the svn network protocol.
  - with Cyrus SASL authentication
* ra_local : Module for accessing a repository on local disk.
* ra_serf : Module for accessing a repository via WebDAV protocol using serf.
  - handles 'http' scheme
  - handles 'https' scheme
```

只要有 `ra_svn` 就说明 `svn://` 客户端能力可用。

### 3.3 创建 svn 版本库目录

```bash
mkdir -p /var/svn/svnrepository
```

`-p` 表示递归创建父目录。`/var/svn` 是习惯上的存放位置（`/var` 存放可变数据），也可以用 `/opt/svn`、`/data/svn` 等。

这里有个需要理清的点：原文先用 `mkdir -p` 创建目录，又用 `svnadmin create` 在**同一个路径**上创建版本库。实际上 `svnadmin create` 本身就要求目标目录**不存在或是空目录**，所以：

- 如果想在这个路径直接放版本库，**不需要先 `mkdir`**，`svnadmin create /var/svn/svnrepository` 会自动创建；
- 如果想在一个目录下放多个版本库（多库模式），应该这样：
  ```bash
  mkdir -p /var/svn
  svnadmin create /var/svn/project-a
  svnadmin create /var/svn/project-b
  # 启动时把 -r 指向父目录
  svnserve -d -r /var/svn
  ```
  此时客户端 URL 是 `svn://host/project-a`。

原文的做法（先 `mkdir -p` 再 `svnadmin create`）在目录为空时是可以成功的，保留了原写法。

### 3.4 创建版本库

```bash
svnadmin create /var/svn/svnrepository
```

执行了这个命令之后会在 `/var/svn/svnrepository` 目录下生成上面第 2.3 节列出的那些文件（`conf/`、`db/`、`hooks/`、`locks/`、`format`、`README.txt`）。

注意原文里写的是"在 `/var/svn/svnrepos` 目录下生成"——这个目录名与实际命令中的 `svnrepository` 不一致，应以命令中的 `svnrepository` 为准。

可选的创建参数（按需）：

```bash
# 指定版本库格式版本（兼容性考虑）
svnadmin create --compatible-version 1.8 /var/svn/svnrepository

# 使用 fsfs 存储后端（默认）
svnadmin create --fs-type fsfs /var/svn/svnrepository
```

FSFS 是默认也是推荐的存储格式（早期的 Berkeley DB 后端已基本淘汰）。版本库创建后可以先做一次完整性检查：

```bash
svnadmin verify /var/svn/svnrepository
```

### 3.5 进入 conf 目录（该 svn 版本库配置文件）

```bash
cd /var/svn/svnrepository/conf
```

目录下三个文件：

- `authz` 文件是权限控制文件
- `passwd` 是帐号密码文件
- `svnserve.conf` SVN 服务配置文件

**重要提示**：这三个文件默认都带 `#` 注释，`svnserve.conf` 里的关键行是**被注释掉的**。修改时必须去掉行首的 `#`，并且**行首不能有空格**——SVN 的配置文件解析要求配置项顶格书写。前面多一个空格会导致该行被静默忽略，这是 SVN 配置最常见的坑之一（表现是"明明配了却不生效"）。

### 3.6 设置帐号密码

```bash
vi passwd
```

在 `[users]` 块中添加用户和密码，格式：`帐号=密码`，如：

```text
[users]
dan = dan
w = w
# 也可写成不带空格的形式
# alice=alice123
```

示例内容：

```text
### This file is an example password file for svnserve.
### Its format is similar to that of svnserve.conf. As shown in the
### example below it contains one section labelled [users].
### The name and password for each user follow, one account per line.

[users]
# harry = harryssecret
# sally = sallyssecret
dan = dan
w = w
```

注意事项：

- 密码是**明文**存储的，必须限制文件权限：`chmod 600 passwd`，并确保属主是运行 `svnserve` 的用户。
- `=` 两侧有无空格都能被解析，但建议统一成一种风格。
- 用户名区分大小写。

### 3.7 设置权限

```bash
vi authz
```

在末尾添加如下代码：

```text
[/]
dan = rw
w = r
```

意思是版本库的根目录 dan 对其有读写权限，w 只有读权限。

更完整的 `authz` 示例（含用户组与路径级控制）：

```text
[groups]
# 定义用户组
dev = dan, alice
ops = w

[/]
# 根目录：dan 可读写，w 只读
dan = rw
w = r
# 匿名用户无权限
* =

[/branches/secret]
# 这个分支只有 dev 组可读写，其他所有人（含 dan）无权限
@dev = rw
* =

[/trunk]
# 追加授权：alice 对 trunk 只读（如果上面已给 rw，这里不生效，因为同路径段内后面的行不覆盖前面的）
```

要点：

- `[/]` 是根路径简写；多版本库场景下要写成 `[svnrepository:/]`。
- `* =` 表示匿名用户无权限，不写 `*` 行时匿名用户权限取决于 `svnserve.conf` 中的 `anon-access`。
- 权限只在**所在路径段**内生效；父目录授权不会自动延伸到明确声明了权限的子目录段（该子目录段会完全覆盖）。
- 授权是"取该路径段内的匹配行"，同一路径段内重复给同一用户授权时以最后的为准。

### 3.8 修改 svnserve.conf 文件

```bash
vi svnserve.conf
```

打开下面的几个注释：

```text
anon-access = read          # 匿名用户可读
auth-access = write         # 授权用户可写
password-db = passwd        # 使用哪个文件作为账号文件
authz-db = authz            # 使用哪个文件作为权限文件
realm = /var/svn/svnrepository   # 认证空间名，版本库所在目录
```

逐项说明：

| 配置项 | 取值 | 含义 |
| --- | --- | --- |
| `anon-access` | `none` / `read` / `write` | 匿名用户权限。原文 `read` 表示不登录也能读（代码可被任何人拉走） |
| `auth-access` | `none` / `read` / `write` | 已认证用户权限，`write` 才能提交 |
| `password-db` | 文件名或绝对路径 | 账号文件，相对路径相对于版本库的 `conf` 目录 |
| `authz-db` | 文件名或绝对路径 | 权限文件 |
| `realm` | 任意字符串 | 认证域名称，建议用版本库路径以区分 |

注意事项：

- `anon-access = read` 意味着**任何人都能拉取全部代码**。内网环境可以接受；如果是敏感项目，强烈建议改为 `anon-access = none`，强制所有客户端登录。
- `password-db = passwd` 是相对路径，等价于 `conf/passwd`。也可用绝对路径 `/var/svn/svnrepository/conf/passwd`。
- `realm` 的值只是字符串，不参与路径解析。
- 还有一个常见配置项 `force-username-case = lower`（统一用户名大小写）和 `[sasl]` 段（用 Cyrus SASL 做认证，`svn --version` 里看到 `with Cyrus SASL authentication` 说明编译时支持），需要时再启用。

一个更安全的完整示例：

```text
[general]
anon-access = none
auth-access = write
password-db = passwd
authz-db = authz
realm = /var/svn/svnrepository
```

### 3.9 启动 svn 版本库

```bash
svnserve -d -r /var/svn/svnrepository
```

参数说明：

- `-d`（`--daemon`）：以守护进程方式在后台运行。不加则前台运行，占住终端。
- `-r`（`--root`）：指定版本库的**根目录**。客户端 URL 会相对于这个目录来解析。
  - 若 `-r /var/svn/svnrepository` 指向的就是那个版本库本身，客户端访问 `svn://host/`；
  - 若 `-r /var/svn` 指向父目录，客户端访问 `svn://host/svnrepository`。
- 常见搭配：`-d -r /var/svn --listen-port=3690` 指定端口（默认 3690）。

启动后验证：

```bash
# 看进程
ps -ef | grep svnserve
# 看端口
ss -lntp | grep 3690      # 或 netstat -lntp | grep 3690
# 客户端探测（服务端也可以装客户端）
svn info svn://127.0.0.1/
svn ls svn://127.0.0.1/
```

防火墙放行（CentOS 7 firewalld）：

```bash
sudo firewall-cmd --permanent --add-port=3690/tcp
sudo firewall-cmd --reload
```

### 3.9.1 `-r` 指向哪里，决定客户端 URL 长什么样

```text
单库模式：-r 指向版本库本身
  svnserve -d -r /var/svn/svnrepository
  /var/svn/svnrepository/          ← 里面有 conf/ db/ hooks/
  客户端 URL：svn://192.168.1.10/
                            └─ 根就是版本库

多库模式：-r 指向父目录
  svnserve -d -r /var/svn
  /var/svn/
  ├── project-a/   (conf/ db/ hooks/)
  └── project-b/   (conf/ db/ hooks/)
  客户端 URL：svn://192.168.1.10/project-a
                            └─ 库名成为 URL 的一段
  此时 authz 路径段必须带库名：[project-a:/]，写 [/] 不生效

端口：默认 3690/tcp（--listen-port 可改）
```

图解说明：

- 「连不上」里有相当一部分其实是 `-r` 与 URL 不匹配：服务端把根设在父目录，客户端却按单库 URL 访问，就会拿到 E200014。
- 多库模式下 `authz` 的路径段必须写 `[库名:/]`，这是与单库模式最容易混淆的差异。
- 改端口时客户端 URL 要带端口：`svn://host:端口/库名`，并且防火墙要放行对应端口。

### 3.10 客户端检出与提交（完整验证）

在另一台机器（或本机）上：

```bash
# 检出（首次会提示输入用户名密码，realm 对应的凭据会被缓存）
svn checkout svn://192.168.1.10/ mywork --username dan

# 进入工作副本，添加文件
cd mywork
echo "hello svn" > hello.txt
svn add hello.txt

# 提交（必须写日志，否则可能被 pre-commit 钩子拒绝）
svn commit -m "add hello.txt"

# 再次更新确认版本号递增
svn update
svn info
```

典型输出：

```text
Checked out revision 0.
A         hello.txt
Adding          hello.txt
Transmitting file data .
Committed revision 1.
```

如果凭据输错或没有权限，会看到：

```text
svn: E170013: Unable to connect to a repository at URL 'svn://192.168.1.10/'
svn: E170001: Authorization failed
```

### 3.10.1 一次 checkout 背后的认证与授权

```mermaid
sequenceDiagram
    participant C as 客户端 svn
    participant S as svnserve 3690
    participant P as conf/passwd
    participant Z as conf/authz
    C->>S: 连接 svn://192.168.1.10/
    S-->>C: 提示认证域 realm
    C->>S: 提交用户名 dan + 密码
    S->>P: 查 [users] 校验密码
    alt 账号不存在或密码错
        P-->>S: 校验失败
        S-->>C: E170001 Authorization failed
    else 校验通过
        P-->>S: 通过
        S->>Z: 查 dan 对请求路径的权限
        alt 该路径段无 dan 行也无 @组行
            Z-->>S: 无权限
            S-->>C: E170001 Authorization failed
        else 有权限
            Z-->>S: r 或 rw
            S-->>C: 返回目录列表 / 文件内容
            Note over C,S: commit 时还会校验 auth-access=write<br/>以及 hooks/pre-commit 是否放行
        end
    end
```

图解说明：

- 认证（你是谁）与授权（你能干什么）分两次查询，`passwd` 通过不代表 `authz` 一定通过，所以 E170001 既可能是密码错也可能是路径没授权。
- `realm` 决定了客户端把凭据缓存到哪个名字空间；多库共用同一个 realm 时容易出现「换库后权限不对」。
- 提交比检出多两道关卡：`auth-access` 必须是 `write`，以及 `hooks/pre-commit` 钩子（很多团队用它强制要求写提交日志）。

### 3.11 做成 systemd 服务

`svnserve -d` 是手工启动，机器重启后不会自动拉起。生产上建议写 unit 文件：

```ini
# /etc/systemd/system/svnserve.service
[Unit]
Description=Subversion protocol daemon
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/svnserve --foreground --root=/var/svn
Restart=on-failure
User=svn
Group=svn

[Install]
WantedBy=multi-user.target
```

注意这里用 `--foreground`（长选项形式）而不是 `-d`：systemd 的 `Type=simple` 期望进程在前台运行，由 systemd 负责后台化。用 `-d` 会让 systemd 误判服务"已退出"。同理，把 `--root` 写成长选项更清晰。

启用：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now svnserve
sudo systemctl status svnserve
```

建议先建专用用户并调整权限：

```bash
sudo useradd -r -s /sbin/nologin svn
sudo chown -R svn:svn /var/svn
```

### 3.12 备份与恢复

SVN 的版本库就是普通目录，备份方式：

```bash
# 在线热备份（推荐，不会阻塞写入）
svnadmin hotcopy /var/svn/svnrepository /backup/svnrepository-$(date +%F)

# 导出为可移植的 dump 格式（跨版本迁移用）
svnadmin dump /var/svn/svnrepository > repo.dump

# 从 dump 恢复
svnadmin create /var/svn/newrepo
svnadmin load /var/svn/newrepo < repo.dump

# 完整性校验
svnadmin verify /var/svn/svnrepository
```

直接 `cp -r` 拷贝 `db/` 目录在拷贝期间有写入时不安全，可能得到损坏的版本库——请用 `hotcopy` 或先停服务再拷贝。

## 四、常见问题与注意事项

1. **配了却完全不生效**。最常见原因：`svnserve.conf` 里去掉 `#` 后**行首留了空格**，或配置项写在 `[general]` 段之外。检查方法：`grep -n '^[^#]' svnserve.conf` 看有效行是否顶格。
2. **`svn: E170001: Authorization failed`**。用户名密码错、`passwd` 里没这个用户、或 `authz` 里没给该路径权限。注意 `authz` 的路径段写错（比如多库模式下写成 `[/]` 而实际要 `[svnrepository:/]`）。
3. **`svn: E170013: Unable to connect to a repository at URL`**。服务没启动、端口被防火墙拦截、或 `-r` 路径与 URL 不匹配。用 `ss -lntp | grep 3690` 和 `svn info svn://host/...` 逐步排查。
4. **`svn: E200014: Path not found`**。URL 路径写错，或 `-r` 指向的位置不对。先在服务器上 `svn ls file:///var/svn/svnrepository`（本地协议）确认版本库本身可读。
5. **改了配置不生效**。`svnserve` 启动时读取配置，之后改 `passwd`/`authz`/`svnserve.conf` **通常不需要重启**（SVN 会在每次认证/授权时重新读取文件），但为了确定，建议重启一次服务排除干扰。
6. **明文密码与网络传输**。`svn://` 协议默认是明文传输（除非启用 SASL），密码也是明文存储。在不受信任网络上应改用 `https://`（Apache + mod_dav_svn）或走 SSH 隧道（`svn+ssh://`）。
7. **匿名可读的风险**。`anon-access = read` 会让任何人拉走全部代码。生产环境建议 `anon-access = none`。
8. **提交必须写日志**。很多团队会在 `hooks/pre-commit` 里拒绝空日志提交。如果无法提交且提示日志为空，写 `-m "描述"`。
9. **不要用 root 跑 svnserve**。一旦客户端上传的文件名或路径存在漏洞（历史上有过路径穿越类问题），风险会被放大。用专用低权限用户，并保持软件更新。
10. **版本库不要放在可能被清理的目录**。`/tmp`、`/var/tmp` 会被系统清理脚本删除。
11. **权限继承的坑**。在 `authz` 里给子目录单独写了路径段后，父目录的授权**不会**自动继承到该子目录，记得在该段里补齐需要的用户。
12. **多版本库与 `realm`**。同一台服务器多个版本库时，给每个库不同的 `realm`，否则客户端会复用缓存的凭据导致"换库后权限不对"。
13. **版本差异**。不同发行版自带的 subversion 版本差异较大（1.7、1.8、1.10、1.14 等），工作副本格式（`.svn` 目录布局）和部分参数有区别。遇到行为不一致请以具体版本的 `svn help <子命令>` 为准。

## 五、小结

```mermaid
mindmap
  root((SVN 服务搭建))
    安装
      yum install subversion
      rpm -ql 看文件
      svn --version 看 ra_svn
    建库
      svnadmin create
      目录须空或不存在
      svnadmin verify 校验
    conf 三文件
      passwd 账号明文 chmod 600
      authz 路径级权限
      svnserve.conf 主配置
      配置行必须顶格
    启动
      svnserve -d -r
      默认端口 3690
      防火墙放行
      systemd 用 --foreground
    高频坑
      行首空格静默忽略
      路径段写错 → E170001
      anon-access=read 泄露代码
      多库 realm 凭据串味
    运维
      专用非 root 用户
      hotcopy 在线备份
      dump/load 迁移
      verify 定期校验
```

图解说明：

- 六条分支对应「装 → 建 → 配 → 启 → 排错 → 运维」的完整闭环，前四条是操作，后两条是长期成本。
- 「高频坑」这一支的三个问题占实际故障的绝大多数：静默忽略、路径段错、匿名可读。
- 运维一支的重点是备份：`hotcopy` 在线安全，直接 `cp -r db/` 在有写入时可能拷出损坏的版本库。



- Linux 搭建 SVN 服务三步：**`yum install subversion` → `svnadmin create <目录>` 创建版本库 → 改 `conf/` 下三个配置文件后 `svnserve -d -r <目录>` 启动**。
- `conf/` 三个文件职责：`passwd` 存账号密码（明文，`[users]` 段 `帐号=密码`），`authz` 做路径级权限（`[路径]` 段 + `用户=rw|r|空`），`svnserve.conf` 是服务主配置（`anon-access`、`auth-access`、`password-db`、`authz-db`、`realm`）。
- 客户端访问地址由 `-r` 决定：`-r` 指向版本库本身则 `svn://host/`；指向父目录则 `svn://host/<库名>`。默认端口 3690，需要放行防火墙。
- 三个高频坑：`svnserve.conf` 配置行**必须顶格**、路径段写错导致 Authorization failed、`anon-access = read` 造成代码可被匿名拉走。
- 生产落地补齐：systemd unit（用 `--foreground` 而非 `-d`）、专用非 root 用户、文件权限 `chmod 600`、定期 `svnadmin hotcopy` 备份与 `svnadmin verify` 校验。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-yum离线包](linux-yum-offline-packages.md)
