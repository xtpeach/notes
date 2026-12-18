---
title: Linux<yum离线包>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<yum离线包>

> **一句话**：离线装包的三条路都是「先在有网机器上把 rpm 连同依赖捞全，再搬到内网用 yum 做本地安装」，难点只有一个——依赖的完整性。

## 一、背景：为什么要"离线包"

yum（Yellowdog Updater, Modified）是 RHEL/CentOS 系列发行版的包管理器，它解决的核心问题是**依赖关系**：安装一个包时，自动找出并安装它所依赖的库与其他包。这种便利的前提是**能访问软件源（repository）**。

但在很多真实场景里，机器是**没有外网**的：

- 生产环境的安全合规要求（等保、行业监管）禁止服务器直连互联网；
- 内网隔离的金融、军工、电力系统，只有一台跳板机/摆渡机可以联网；
- 需要在完全相同的环境里重复部署（离线交付给客户）；
- 内网 yum 源未搭建、或者搭建成本高，临时需要装几个包；
- 要审计"这个版本到底装了什么 rpm"，需要把 rpm 文件归档留底。

"离线包"的做法就是：**在有网的机器上把 rpm 包（含依赖）下载下来 → 拷贝到目标机器 → 在目标机器上本地安装**。本文记录三种主流做法，并说明各自适用场景。

需要说明的前提：

- **最佳实践仍然是搭建内网 yum 源**（把下载的 rpm 做成一个本地 repository，客户端配 `baseurl` 指向它）。这样后续升级、装新包都不需要每次搬文件，比逐个 `localinstall` 干净得多。
- 逐个 `localinstall` 的问题是依赖不全：如果目标机器上缺少某些依赖，安装会失败，需要反复回补。
- 用下载的 rpm 直接 `rpm -ivh` 更危险——它完全不做依赖解析，缺依赖就报错，需要自己手工排序。
- CentOS 8 起默认包管理器换成了 **dnf**（YUM v4），命令大体兼容但有差异（如 `dnf download`）；CentOS 7 及更早是 yum v3。本文以 yum 为主，dnf 差异在第 5 节说明。**具体行为请以具体版本为准**。

## 二、核心概念

### 2.1 rpm 包与依赖

一个 rpm 包（`xxx-1.2.3-4.el7.x86_64.rpm`）文件名里包含：包名（`xxx`）、版本（`1.2.3`）、发布号（`4.el7`）、架构（`x86_64`）。它内部除了二进制文件，还带有元数据（metadata）：

- `Provides`：本包提供什么能力；
- `Requires`：本包依赖什么能力；
- `Obsoletes` / `Conflicts`：与哪些包冲突或被替代。

yum 的依赖解析就是根据仓库的元数据做**可满足性求解**：找到一个包集合，使所有 `Requires` 都被满足且没有 `Conflicts`。理解这一点很重要——**依赖是能力（capability）而不是具体的包名**，所以同一个依赖可能由不同包提供。

```mermaid
flowchart TD
    A[yum install httpd] --> B[读取各仓库 repodata 元数据]
    B --> C[取 httpd 的 Requires 列表]
    C --> D{每个能力是否已满足?}
    D -->|已满足| E[跳过 不下载]
    D -->|未满足| F[在元数据里找 Provides 匹配它的包]
    F --> G{找到的包自己有新的 Requires?}
    G -->|有| C
    G -->|没有| H[加入待安装集合]
    E --> I{还剩未解析的能力?}
    H --> I
    I -->|是| C
    I -->|否| J[检查 Conflicts / Obsoletes]
    J --> K[得到最终事务：装哪些包]
    K --> L[下载 rpm → 调 rpm 安装]
```

图解说明：

- 这是一个**递归展开**的过程：每拉进来一个新包，它自己的 `Requires` 又变成新的待解析项，直到整棵树闭合。
- `D` 那个判断正是离线场景最容易翻车的地方——「已满足」是按**当前这台机器**的已装状态判断的，源机器装过的东西，目标机器未必装过。
- `Provides` 匹配的是能力（如 `libcurl.so.4()(64bit)`），不是包名，所以同一条依赖可能由不同的包满足，解析结果也就会因仓库不同而不同。

### 2.2 软件源与元数据缓存

yum 仓库的元数据（包列表、版本、依赖关系）存放在 `repodata/` 目录下。客户端执行 `yum install` 时的流程是：

1. 下载并缓存各仓库的 `repodata`（缓存到 `/var/cache/yum`）；
2. 在缓存的元数据里求解依赖，得到要装的包列表；
3. 下载这些 rpm 文件（**默认也缓存到 `/var/cache/yum`**）；
4. 调用 rpm 安装；
5. **默认清理掉刚下载的 rpm**（由 `keepcache=0` 控制）。

第 5 步正是方法三的切入点：把 `keepcache` 改成 1，rpm 文件就留在缓存目录里，可以直接拿去离线使用。

```text
/var/cache/yum/                       ← yum 的本地缓存根目录
└── x86_64/                           ← 架构
    └── 7/                            ← 发行版大版本
        ├── base/                     ← 仓库名（对应 yum.repos.d 里的 [base]）
        │   ├── repodata/             ← 仓库元数据（包列表/依赖），从远端同步而来
        │   │   ├── repomd.xml        ← 元数据索引
        │   │   └── *-primary.xml.gz  ← 每个包的 Provides/Requires
        │   └── packages/             ← 下载下来的 rpm（keepcache=0 时装完即删）
        │       ├── httpd-2.4.6-97.el7.centos.x86_64.rpm
        │       └── httpd-tools-2.4.6-97.el7.centos.x86_64.rpm
        ├── updates/
        └── epel/

一次 yum install 的读/写路径：
  远端 repodata ──下载──> 本地 repodata ──求解──> 待装包列表
                                                     │
                              下载 rpm ──────────────┘
                                     │
                        ┌────────────┴────────────┐
                  keepcache=0                keepcache=1
                  装完即删 rpm            rpm 留在 packages/ ← 方法三从这里捞
```

图解说明：

- 目录是四层结构 `<架构>/<发行版版本>/<仓库名>/{repodata,packages}`，所以不同仓库的缓存互不干扰。
- `repodata` 是**元数据**（谁依赖谁），`packages` 是**实体文件**；离线搬运只需要后者，前者由 `createrepo` 重新生成。
- `keepcache` 决定的是最后一步「删不删 packages 里的 rpm」，这也是方法三能成立的全部依据。

### 2.3 三种方法的定位

| 方法 | 工具 | 是否自动带依赖 | 适用场景 |
| --- | --- | --- | --- |
| 方法一 | `downloadonly` 插件 | 是（会解析依赖并一起下载） | 想要"装什么就下载什么"，行为与真实安装一致 |
| 方法二 | `yumdownloader`（yum-utils） | 默认否；加 `--resolve` 才带依赖 | 灵活，最常用 |
| 方法三 | yum 缓存 `keepcache` | 是 | 已经在联网机器上装过了，直接从缓存捞 |

```mermaid
flowchart TD
    A[要在离线机器上装 X] --> B{源机器是否干净<br/>与目标机环境一致?}
    B -->|一致| C{是否只装一两次?}
    B -->|不一致/全新环境| D[repotrack X<br/>拉完整依赖闭包]
    C -->|是| E[yum --downloadonly<br/>或 yumdownloader --resolve]
    C -->|否 反复装| F[createrepo 做成内网源]
    D --> G[搬运到目标机]
    E --> G
    G --> H{目标机装了哪些?}
    H -->|少量包 一次性| I[yum localinstall *.rpm]
    H -->|多台机器 长期| F
    F --> J[yum install X<br/>回到标准流程]
    I --> K[装完 rpm -qa 验证]
    J --> K
```

图解说明：

- 「源机器是否干净」是选工具的第一分叉：源机器装得越满，`--resolve` 漏包越多，`repotrack` 越保险。
- 装一两次走 `localinstall` 就够了；要反复装或给多台机器装，越早做成内网源越省事，因为之后的升级也回到标准 yum 流程。
- 决策树里没有 `rpm -ivh` 的位置——它只在依赖已经确认齐全、只需要绕开版本冲突时才作为兜底。

## 三、三种方法详解

### 方法一：downloadonly 插件

#### 1. 安装插件

```bash
yum -y install yum-download
```

**关于这个包名的重要说明**：原文写的 `yum-download` 是**旧版（CentOS 5/6 时代）的包名**。在 CentOS 7 / RHEL 7 上，`downloadonly` 插件已经并入 `yum-utils` 包，对应的包名是 `yum-plugin-downloadonly`。因此在 CentOS 7 上正确写法是：

```bash
# CentOS 7 / RHEL 7
sudo yum -y install yum-plugin-downloadonly

# CentOS 6 或更早（原文写法）
sudo yum -y install yum-downloadonly
```

注：此方法实测阿里云 CentOS 7.3 未找到安装包，可能镜像源没有。

**重要补充**：即使不装这个插件，yum 本身在 CentOS 7 上**已经内置支持 `--downloadonly`**（yum 3.2.28 及以后）。也就是说 `--downloadonly` 参数本身不一定需要额外安装插件。是否需要安装、插件包叫什么名字，**以具体版本为准**，最稳妥的验证方式是直接执行一次看是否报 `Command line error: no such option: --downloadonly`。

#### 2. 下载 httpd 软件包到当前文件夹内

```bash
yum -y install httpd --downloadonly --downloaddir=./
```

要点：

- 原文写的是 `-downloadonly -downloaddir=./`（单短横线）。**规范写法是双短横线** `--downloadonly`、`--downloaddir`，单短横线在 yum 里会被解析成错误的选项。这是一个需要修正的细节。
- `--downloadonly`：只下载不安装。
- `--downloaddir=DIR`：指定下载目录，不指定时默认放在 `/var/cache/yum/.../packages/`。
- 因为命令里保留了 `install` 关键字，yum 会**完整执行依赖求解**，把 httpd 及其所有**尚未安装的依赖**都下载下来（已安装的依赖不会重复下载）。这正是它的优势：下载结果与"真的安装"所需的包集合完全一致。
- `-y` 表示自动回答 yes，避免交互提示。

典型输出：

```text
Loaded plugins: fastestmirror, langpacks
Resolving Dependencies
--> Running transaction check
---> Package httpd.x86_64 0:2.4.6-97.el7.centos will be installed
--> Processing Dependency: httpd-tools = 2.4.6-97.el7.centos for package: httpd-2.4.6-97.el7.centos.x86_64
--> Finished Dependency Resolution

Dependencies Resolved
================================================================================
 Package              Arch            Version                    Repository     Size
================================================================================
Installing:
 httpd                x86_64          2.4.6-97.el7.centos        base          2.7 M
Installing for dependencies:
 httpd-tools          x86_64          2.4.6-97.el7.centos        base           90 k
 mailcap              noarch          2.1.41-2.el7               base           31 k

Transaction Summary
================================================================================
Install  1 Package (+2 Dependent packages)

Total download size: 2.8 M
Installed size: 3.7 M
Background downloading packages, then exiting:
(1/3): httpd-tools-2.4.6-97.el7.centos.x86_64.rpm         |  90 kB  00:00
(2/3): mailcap-2.1.41-2.el7.noarch.rpm                    |  31 kB  00:00
(3/3): httpd-2.4.6-97.el7.centos.x86_64.rpm               | 2.7 MB  00:01
exiting because "Download Only" specified
```

最后一行 `exiting because "Download Only" specified` 说明它确实只下载没安装。下载完查看：

```bash
ls -l ./
# httpd-2.4.6-97.el7.centos.x86_64.rpm
# httpd-tools-2.4.6-97.el7.centos.x86_64.rpm
# mailcap-2.1.41-2.el7.noarch.rpm
```

```mermaid
sequenceDiagram
    participant U as 运维
    participant Y as yum（有网机器）
    participant R as 远端仓库
    participant D as 本地目录 ./
    U->>Y: yum -y install httpd --downloadonly --downloaddir=./
    Y->>R: 拉取 repodata 元数据
    R-->>Y: 包列表 + Provides/Requires
    Note over Y: 完整依赖求解（与真装完全一致）
    Y->>R: 下载 httpd / httpd-tools / mailcap
    R-->>D: 写入 rpm 文件
    Y-->>U: exiting because "Download Only" specified
    Note over D: 只下载 不调 rpm 安装
```

图解说明：

- 因为命令行里保留了 `install` 关键字，yum 走的是**和真实安装一模一样的求解路径**，所以下载结果就等于「真装一次需要的所有包」。
- 已安装的依赖不会重复下载——这既是优点（包少、体积小），也是与 `repotrack` 的核心差异。
- 最后一行 `exiting because "Download Only" specified` 是判断「确实只下载没安装」的标志；若看到 `Installed:` 字样说明 `--downloadonly` 没生效。

### 方法二：yum-utils 中的 yumdownloader

#### 1. 安装 yum-utils

```bash
yum -y install yum-utils
```

`yum-utils` 是一个工具包，包含 `yumdownloader`、`repotrack`、`repoquery`、`package-cleanup`、`needs-restarting` 等多个实用命令。**这是离线场景最常用的工具包，强烈建议常备。**

#### 2. 使用 yumdownloader 下载软件包 httpd

```bash
yumdownloader httpd
```

注：此方法下载的 rpm 在当前目录下，也可以根据包名进行 find 命令查找：

```bash
find / -name "httpd-*.rpm" 2>/dev/null
```

**关键区别**：`yumdownloader` 默认**只下载指定包本身，不下载依赖**。所以只执行上面这条命令，得到的只有一个 `httpd-xxx.rpm`，拿到离线机器上会因缺依赖而安装失败。

#### 3. 下载包以及其依赖包

```bash
sudo yumdownloader ffmpeg-devel --resolve --destdir=/home/ffmpeg
```

参数说明：

- `--resolve`：解析并**同时下载依赖包**。这是离线场景的关键参数。
- `--destdir=DIR`：指定存放目录，目录需提前存在（`mkdir -p /home/ffmpeg`）。
- 注意一个细节：`--resolve` 在解析依赖时会参考**当前机器上已安装的包**，因此已安装的依赖可能不会被下载。这在"源机器与目标机器环境一致"时是合理的，但若目标机器更干净，就会缺包。保险做法是在一台**尽量接近目标环境**（同发行版、同版本、同样精简）的机器上下载，或配合 `repotrack`（见下）。

常用组合：

```bash
# 下载多个包
yumdownloader --resolve httpd php mysql

# 重新下载（覆盖已存在的文件）
yumdownloader --resolve --destdir=/tmp/rpms httpd

# 只下载源码包
yumdownloader --source httpd
```

**`repotrack`：更彻底的全依赖下载**

如果需要"完整的依赖树"（不管目标机器上装没装），用 `repotrack`：

```bash
# 下载 ffmpeg-devel 及其所有递归依赖
repotrack ffmpeg-devel

# 指定目录（需要 -p）
repotrack -p /home/ffmpeg ffmpeg-devel
```

`yumdownloader --resolve` 与 `repotrack` 的差别：前者倾向于"相对当前系统需要新增的包"，后者倾向于"完整依赖闭包"。做离线交付时通常用 `repotrack` 更保险。

```text
依赖树（★ = 源机器上已安装，○ = 未安装）

                    httpd
                   /     \
            httpd-tools   mailcap
               /   \          \
        libapr-1   libaprutil-1  /etc/mime.types(能力)
           /  \        /
      glibc★  libuuid★  expat★

yumdownloader --resolve   →  只下「相对本机新增」的层：
                             httpd, httpd-tools, mailcap
                             （★ 的部分因为本机已装而被跳过）

repotrack                  →  整棵依赖闭包全下：
                             httpd, httpd-tools, mailcap,
                             libapr-1, libaprutil-1, glibc, libuuid, expat
                             （不管本机装没装）

→ 源机器越「脏」，两者差距越大；目标机器越「干净」，越必须用 repotrack。
```

图解说明：

- 图中带 ★ 的节点就是 `--resolve` 会漏掉的部分：解析器看到本机已满足就不再下载。
- 目标机是全新最小化安装时，这些 ★ 包恰恰是最缺的，漏了就会在安装时报 `Failed dependencies`。
- 结论不是「永远用 repotrack」——它会多下一堆目标机已有的包、体积更大；关键是**在尽量接近目标环境的机器上下载**。

### 方法三：利用 yum 的缓存功能

默认情况下，yum 在安装软件包后会自动清理软件包，修改配置，使 yum 不再清理软件包：

```bash
vim /etc/yum.conf
```

把其中的：

```text
keepcache = 0
```

改为：

```text
keepcache = 1
```

然后：

```bash
/etc/init.d/yum-updatesd restart

yum -y install httpd
```

这时软件包已经安装下载，目录为 `/var/cache/yum`。

**关于 `/etc/init.d/yum-updatesd restart` 的说明**：这是**旧版本（CentOS 6 及更早）**的做法。`yum-updatesd` 是当时的一个后台服务，负责自动检查更新。**CentOS 7 起这个服务已被移除**，取而代之的是 `yum-cron`（需要单独安装并启用：`yum install yum-cron && systemctl enable --now yum-cron`）。因此在 CentOS 7+ 上这一步通常不需要执行——`keepcache` 是 yum 每次运行时读配置文件，改完直接 `yum install` 就生效。

找到缓存的 rpm：

```bash
ls /var/cache/yum/
# 形如 x86_64/7/base/packages/ ... 的多级目录

find /var/cache/yum -name "*.rpm"
```

目录结构说明：`/var/cache/yum/<架构>/<发行版版本>/<仓库名>/packages/`，例如 `/var/cache/yum/x86_64/7/base/packages/httpd-2.4.6-97.el7.centos.x86_64.rpm`。

**这个方法的局限**：

- 只能拿到**本机曾经下载过**的包；没装过的包还得先装一遍（有点本末倒置）。
- 缓存会被 `yum clean all` 清掉。
- 缓存里的包可能是旧版本（仓库更新后元数据变了，但旧 rpm 还在）。
- 适合"装完顺手留一份备份"的场景，不如方法二可控。

## 四、拿到 rpm 之后：离线安装

下载好的 rpm 需要搬到目标机器（scp / U 盘 / 摆渡机 / 内网文件服务器）：

```bash
# 从联网机器拷贝到目标机器
scp /home/ffmpeg/*.rpm user@192.168.1.20:/tmp/rpms/
```

在目标机器上安装，有三种方式，**推荐程度递减**：

### 4.1 推荐：`yum localinstall`（或 `yum install ./xxx.rpm`）

```bash
cd /tmp/rpms
yum localinstall *.rpm
# CentOS 7+ 也可以直接
yum install ./*.rpm
```

优点：yum 会做依赖检查与事务处理，缺依赖会明确报出来（`Error: Package: xxx requires yyy but none of the providers can be installed`），并且能正确处理版本冲突。**这是最安全的方式。**

### 4.2 备选：`rpm -ivh`（不推荐）

```bash
rpm -ivh httpd-2.4.6-97.el7.centos.x86_64.rpm
```

- `rpm` **不做依赖解析**，缺依赖直接失败，需要自己按依赖顺序一个个装。
- 依赖顺序不对时会反复失败，非常痛苦。
- 如果必须用，可以先 `rpm -ivh --test` 做一次空跑看缺什么，或用 `rpm -Uvh`（升级）。
- 遇到循环依赖时，`rpm -ivh a.rpm b.rpm c.rpm` 一次传多个包可以解决（rpm 会一起解析）。

### 4.3 最佳实践：做成内网 yum 源

如果离线包会反复使用，建议直接做成一个本地仓库：

```bash
# 1. 把所有 rpm 放到一个目录
mkdir -p /opt/localrepo
cp /tmp/rpms/*.rpm /opt/localrepo/

# 2. 生成仓库元数据（需要 createrepo 工具）
yum -y install createrepo
createrepo /opt/localrepo/

# 会生成 /opt/localrepo/repodata/ 目录
```

然后在客户端（可以就是这台机器）配置 `/etc/yum.repos.d/local.repo`：

```text
[local]
name=Local Offline Repository
baseurl=file:///opt/localrepo
enabled=1
gpgcheck=0
```

如果要用 HTTP 供多台机器访问，可以配合 httpd 或 nginx 暴露 `/opt/localrepo`，`baseurl` 改成 `http://192.168.1.10/localrepo`。

之后就是标准的：

```bash
yum clean all
yum repolist          # 确认能看到 local 源
yum install httpd     # 从本地源安装
```

如果 rpm 包带了 GPG 签名而你希望校验，需要导入公钥：

```bash
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
# 或针对自定义包
rpm --import /path/to/RPM-GPG-KEY-xxx
```

`gpgcheck=0` 关闭校验只是为了省事，正式环境建议保持校验（`gpgcheck=1` + `gpgkey=file:///...`）。

```mermaid
flowchart LR
    A[联网机 repotrack<br/>拿到全部 rpm] --> B[scp / 摆渡机<br/>拷到内网]
    B --> C[mkdir -p /opt/localrepo<br/>cp *.rpm 进去]
    C --> D[createrepo /opt/localrepo]
    D --> E[生成 repodata/]
    E --> F{给谁用?}
    F -->|只有本机| G[baseurl=file:///opt/localrepo]
    F -->|多台机器| H[nginx/httpd 暴露目录]
    H --> I[baseurl=http://内网IP/localrepo]
    G --> J[写 /etc/yum.repos.d/local.repo]
    I --> J
    J --> K[yum clean all && yum repolist]
    K --> L[yum install httpd<br/>回到标准流程]
```

图解说明：

- `createrepo` 是整条链的关键：它把「一堆散落的 rpm」变成「带依赖元数据的仓库」，没有它 yum 无法做解析。
- `file://` 与 `http://` 只是分发方式不同，元数据格式完全一样；一旦走 HTTP，几十台机器共用一份源就成了可能。
- 之后追加新包只需把 rpm 丢进目录再跑一次 `createrepo`（或 `--update`），客户端 `yum clean all` 后即可看到，不需要再逐台搬文件。

### 4.4 离线安装排错清单

在离线机器上安装失败时，按下面的顺序排查效率最高：

```bash
# 1. 先空跑一次，看清缺什么（不真正安装）
rpm -ivh --test ./*.rpm

# 2. 看某个包到底依赖哪些能力
rpm -qpR httpd-2.4.6-97.el7.centos.x86_64.rpm

# 3. 看某个已安装包提供了什么能力（对比是否被满足）
rpm -q --provides httpd-tools

# 4. 看当前系统已装了哪些版本，判断是否冲突
rpm -qa | grep -i httpd

# 5. 用 yum 复现完整的依赖报错（信息比 rpm 更详细）
yum localinstall ./*.rpm

# 6. 确认 rpm 文件本身没坏、架构正确
rpm -K httpd-2.4.6-97.el7.centos.x86_64.rpm    # 校验签名与摘要
file httpd-2.4.6-97.el7.centos.x86_64.rpm       # 确认是 RPM 归档而非损坏文件
```

`rpm -qpR`（`-q` 查询、`-p` 指定未安装的包文件、`-R` 列出依赖）是最常用的"看依赖"命令，配合 `rpm -q --provides` 就能判断某个依赖到底由哪个包提供。带着这组命令，基本可以应对绝大多数离线安装失败。

```mermaid
flowchart TD
    A[离线安装失败] --> B{报错长什么样?}
    B -->|Failed dependencies<br/>requires xxx| C[rpm -qpR 看缺什么能力]
    B -->|NOKEY / 签名错误| D[rpm --import 导入公钥<br/>或临时 --nogpgcheck]
    B -->|is not intended for<br/>this architecture| E[架构不匹配<br/>uname -m 核对]
    B -->|conflicts with / 已装旧版| F[rpm -qa 查旧版本<br/>用 rpm -Uvh 升级]
    B -->|文件损坏 / unexpected EOF| G[rpm -K 校验摘要<br/>重新传输]
    C --> H{该能力由谁提供?}
    H -->|目标机已有同名包| F
    H -->|完全缺失| I[回联网机补下该包<br/>或改用 repotrack]
    E --> J[yumdownloader --archlist 指定架构<br/>在同架构机器重下]
    D --> K{来源是否可信?}
    K -->|可信| L[导入公钥 保持 gpgcheck=1]
    K -->|不可信| M[停止 别用 --nogpgcheck]
    I --> N[yum localinstall ./*.rpm 复现完整报错]
    F --> N
    G --> N
    J --> N
    L --> N
```

图解说明：

- 先按**报错文本**分类，比一上来就重下整批 rpm 效率高得多；不同报错指向完全不同的根因。
- 缺依赖这一支最常见，解决动作不是「在目标机上硬装」，而是**回到联网机补包**（或干脆换成 `repotrack`）。
- 遇到签名/校验类问题时，`--nogpgcheck` 只是排查手段；来源不可信时应直接停止，因为 rpm 包里的脚本会以 root 身份执行。

## 五、dnf 时代的差异（CentOS 8+ / RHEL 8+ / Rocky / AlmaLinux）

dnf 是 yum v4 的下一代实现，绝大多数命令兼容，但下载相关有专门子命令：

```bash
# 只下载不安装
dnf download httpd

# 下载并带依赖
dnf download --resolve httpd

# 下载完整依赖闭包
dnf download --alldeps httpd

# 指定目录
dnf download --resolve --destdir=/home/ffmpeg ffmpeg-devel

# 本地安装
dnf localinstall ./*.rpm
dnf install ./*.rpm
```

说明：`dnf` 的 `download` 子命令比 `yumdownloader` 更统一，`--resolve` / `--alldeps` 两个参数正好对应上面说的两种依赖范围。yum-utils 在 dnf 时代对应的是 `dnf-plugins-core`（提供 `dnf download`）。**不同版本的参数细节请以 `dnf download --help` 为准。**

## 六、常见问题与注意事项

1. **只下了主包，缺依赖**。`yumdownloader` 默认不带依赖，务必加 `--resolve` 或改用 `repotrack`。
2. **`--resolve` 漏掉已安装的依赖**。因为它参考当前机器已装状态。源机器和目标机器环境差异大时，优先用 `repotrack`，或在干净环境下载。
3. **包名/版本对不上**。离线机器上的 `rpm` 数据库里可能有同名旧版本，导致冲突。必要时先 `rpm -e --nodeps 旧包` 或用 `rpm -Uvh` 升级（**`--nodeps` 谨慎使用**）。
4. **镜像源里没有该包**（原文阿里云 CentOS 7.3 的情况）。检查 `yum repolist` 看有哪些源可用；可能需要启用 `epel`（`yum install epel-release`）或 `extras` 源。
5. **`--downloadonly` 报 `no such option`**。yum 版本太老，需要先装 `yum-plugin-downloadonly` / `yum-utils`。
6. **`--downloaddir` 目录不存在**。部分版本不会自动创建目录，先 `mkdir -p`。
7. **缓存被清空**。`yum clean all` 会删掉 `/var/cache/yum` 下的一切，`keepcache=1` 也救不了已清理的包。
8. **架构不匹配**。在 64 位机器上下 32 位包（或反过来）会导致安装失败。`uname -m` 确认架构；`yumdownloader` 默认下载当前架构的包，可加 `--archlist=x86_64` 指定。
9. **GPG 校验失败**。`yum localinstall` 时报 `NOKEY` 或签名错误，可以先 `rpm --import` 导入公钥，或临时 `--nogpgcheck`（仅限确认来源可信时）。
10. **版本锁定**。如果仓库里有多版本，下载到的可能不是你要的。可用 `yum list available <包名>` 查看全部版本，再用 `yumdownloader <包名>-<版本>` 精确下载。
11. **别忘了文档与配置文件**。离线安装后建议确认 `/etc/<服务>/` 下的配置是否被覆盖（rpm 会保留 `.rpmnew` / `.rpmsave`）。
12. **合规与许可**。离线分发 rpm 到客户环境时，注意遵循各包的许可协议（GPL/LGPL/商业授权），尤其是带商业授权的组件。
13. **系统版本差异**。CentOS 7（yum v3）、CentOS 8（dnf）、RHEL 9（dnf）的工具包名与参数不完全一致；`yum-updatesd` 在 CentOS 7 已移除。**遇到行为不一致，请以具体版本的 `yum --help` / 官方文档为准。**

## 七、小结

- 离线安装的本质：**联网机器下载 rpm（含依赖）→ 拷贝到离线机器 → 用 yum 做本地安装**。
- 三种下载方法：
  1. `yum -y install <包> --downloadonly --downloaddir=<目录>`——依赖与真实安装一致，需 `yum-plugin-downloadonly`（或 yum 本身已内置）；
  2. `yumdownloader <包>` / `yumdownloader <包> --resolve --destdir=<目录>` / `repotrack -p <目录> <包>`——最灵活常用，**默认不带依赖，别忘 `--resolve`**；
  3. 改 `/etc/yum.conf` 的 `keepcache = 1` 后正常 `yum install`，rpm 留在 `/var/cache/yum`——适合顺手备份。
- 原文的 `yum -y install yum-download` 与 `-downloadonly`（单短横线）均需按实际环境修正：CentOS 7 上包名是 `yum-plugin-downloadonly`，选项应为 `--downloadonly` / `--downloaddir`；`/etc/init.d/yum-updatesd restart` 在 CentOS 7 起已不再适用。
- 拿到 rpm 后优先用 `yum localinstall *.rpm`（或 `yum install ./*.rpm`）安装，避免 `rpm -ivh` 逐个踩依赖。
- **长期方案是做成内网 yum 源**：`createrepo <目录>` 生成元数据 + 客户端配 `baseurl`，之后所有操作都回到标准 yum 流程。
- CentOS 8+ 用 dnf，下载用 `dnf download [--resolve|--alldeps] --destdir=<目录>`；具体参数以具体版本为准。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
