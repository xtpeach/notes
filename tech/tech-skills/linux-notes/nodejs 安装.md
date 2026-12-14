---
title: Nodejs 安装
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Nodejs 安装

Nodejs 安装

我们在window上是直接下载exe，双击安装就可以了，而在linux上不太一样。我们先打开nodejs下载页面：http://nodejs.cn/download/，选择合适的linux版本编译包

选择linux二进制编译包

点击下载就可以了，这里提供两种方式，第一种是下载到window本机，然后通过pscp.exe上传到服务器，第二种是直接在linux服务器上使用wget下载，推荐使用第二种

如前面拿到下载地址为：https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz

wget   -c   https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz

我们远程linux，输入（putty工具右键直接粘贴复制的内容）

即可下载，如

使用wget下载文件

ls

查看一下文件

ls

发现目标文件以及下载完成了，接着我们就要解压文件了

解压编译包

前面也说到，软件就是文件和目录的一个集合，所以我们下载的node-v10.13.0-linux-x64.tar.xz解压后就可以正常执行了，当然了，目录也不要随便放，不好维护。

tar    -xvf    node-v10.13.0-linux-x64.tar.xz

首先我们解压文件到当前目录

解压文件

（PS：说一个小tip，在关于路径和文件名时，主要输入了前面几个字符后，按一下tap键，系统会自动补全，这在window的cmd和一些代码编辑器上也是通用的）

很愉快就把文件解压到了当前目录（/root/），可是我们的软件需要放到合适的地方才好，就像在window下安装软件的时候我们一般都不装在C盘一个意思，所以我们现在把这个文件夹复制或者剪切到另一个目录下。

在linux下有一个目录是专门拿来放软件的，那就是/usr/，注意不是/user/，如果我们去查看它的文件结构我们会注意下面又有几个比较特殊的文件夹，分别是/bin、/local、/sbin等。

查看/usr/目录结构

/usr/bin    系统预设的可执行文件，如开关机在这里，优先级最高

/usr/local/bin   用户本身相关的可执行文件，如自己安装的软件推荐放在这里，会提升到全局

/usr/sbin    基本同上

这几个特殊目录下都是放一下可执行文件的，如

可以把我们刚刚的文件放到/usr/local/bin下，这样就可以直接全局使用，而且不用设置软连接，不过我这里由于习惯问题，我会把文件放到/usr/sbin文件夹下，具体流程是一样的。

cd   ~

mv   node-v10.13.0-linux-x64   nodejs

我们还是回到刚刚下载解压的文件那里，为了方便，我们先把文件重命名成nodejs

重命名nodejs

linux下的重命名命令是（mv   源文件路径   新文件路径），和移动文件move的命令一样

当然机智的你肯定是用tap键自动补全命令的，不要一个字母一个字母这样敲

重命名后我们查看一下nodejs的bin文件夹有什么可执行文件

ls

可以看到有npm、node和npx三个，这三个都是可执行文件

mv    /root/nodejs/     /usr/sbin/

那么重头戏来了，我们需要把/root/nodejs文件夹移动到/usr/sbin/目录下

移动

推荐使用绝对路径，而不是相对路径。执行完成后root路径下的nodejs文件夹会被移动到/usr/sbin/下。

配置软链接

为了使nodejs能够全局使用，我们需要配置一下软链接（类似于快捷方式，如果安装的路径在/usr/local/bin/下不需要这一步操作），当然也是软连接到用户目录下/usr/local/bin/

ln -s  /usr/sbin/nodejs/bin/node    /usr/local/bin/

ln -s  /usr/sbin/nodejs/bin/npm    /usr/local/bin/

软链接的命令很简单： ln    -s   源文件   目标路径

上面两句命令就是把node和npm可执行文件链接到/usr/local/bin/目录下，相当在全局环境中加了两个快捷方式（也可以理解成系统变量）

检查安装结果

node  -v

npm   -version

配置了这么久，我们看一下效果怎么样。因为前面我们配的是全局路径，所以应该在任意一个路径执行node或者npm都应该是可行的，我们可以试一下下面两句命令

---

## 一、背景：为什么 Linux 上的安装方式和 Windows 不一样

原文开篇就点出了关键差异：

> 我们在window上是直接下载exe，双击安装就可以了，而在linux上不太一样。

这个"不一样"背后有三个原因：

1. **Windows 有统一的安装器约定**。`.exe`/`.msi` 安装程序会做三件事：把文件拷到 `C:\Program Files`、写注册表、把可执行文件目录加进系统 `PATH`。用户不需要关心细节。
2. **Linux 没有统一的"安装"概念**。Linux 上"软件"本质上就是**一组文件和目录**（原文的说法："软件就是文件和目录的一个集合"）。所谓"安装"，通常只是"把文件放到合适的位置，并让系统能找到它"。这个"合适的位置"和"能找到它"的机制（`PATH`、软链接、ldconfig）需要使用者自己处理。
3. **Node.js 官方为 Linux 提供的不是安装器，而是预编译二进制包**。官方发布的是 `.tar.xz`（老版本也有 `.tar.gz`）压缩包，解压后里面就有 `bin/node`、`bin/npm`、`bin/npx`，直接可用，不需要编译。

所以原文整篇的流程，本质上是 Linux 上**手动安装二进制软件的标准套路**：

> **下载 → 解压 → 放到规范目录 → 让系统找得到（软链接或 PATH）→ 验证**

这个套路适用于任何"官方只给二进制包"的软件（Node.js、Go、JDK、Redis、Maven 等），掌握一次即可迁移。

### 1.1 Node.js 的组成

解压后的 Node.js 目录结构大致如下：

```text
node-v10.13.0-linux-x64/
├── bin/              # 可执行文件：node、npm、npx（及软链接）
├── include/          # C/C++ 头文件（node.h 等，供编写原生模块用）
├── lib/              # 库文件、node_modules（npm 自身依赖）
├── share/            # 文档、man 手册等
├── CHANGELOG.md
├── LICENSE
└── README.md
```

三个可执行文件：

| 命令 | 作用 |
| --- | --- |
| `node` | Node.js 运行时，执行 JS 文件、REPL |
| `npm` | Node Package Manager，Node.js 的包管理器 |
| `npx` | npm 5.2+ 引入，执行本地或远程包中的命令（免全局安装） |

## 二、核心概念

### 2.1 二进制包、源码包与包管理器

在 Linux 上获取 Node.js 有四条路径，各有适用场景：

| 方式 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| **二进制包（本文方式）** | 下载官方 `.tar.xz`，解压即用 | 版本完全可控、干净、跨发行版通用、不需要编译 | 不自动管理升级与依赖，需要手动做软链接/PATH |
| **源码编译** | 下载 `.tar.gz` 源码，`./configure && make && make install` | 可自定义编译选项 | 耗时很长（几十分钟）、依赖多、易出错 |
| **发行版包管理器** | `yum install nodejs` / `apt-get install nodejs` | 一条命令装好、自动管依赖与升级 | **版本往往很旧**（RHEL 7 源里的 Node.js 可能还是 6.x 时代），升级受发行版节奏限制 |
| **版本管理器（nvm）** | 用 nvm 安装并切换多个 Node.js 版本 | 多版本共存、切换方便、最常用 | 需要额外安装 nvm；每个用户独立安装 |

**原文选择的是第一种**，这是"我要某个特定版本"时最直接的方式，也是理解 Linux 软件安装机制的最佳入门案例。

### 2.2 `/usr` 目录结构与"软件该放哪"

原文对目录做了说明：

> 在linux下有一个目录是专门拿来放软件的，那就是/usr/，注意不是/user/

**是 `/usr`，不是 `/user`** —— 这是初学者最容易写错的路径。`/usr` 历史上来自 "Unix System Resources"（也有说法是 "User"，但**不是** "user" 目录，用户家目录在 `/home/<用户名>`）。

`/usr` 下几个关键子目录（原文提到的三个）：

| 目录 | 用途 | 原文说明 |
| --- | --- | --- |
| `/usr/bin` | 系统预设的可执行文件 | "系统预设的可执行文件，如开关机在这里，优先级最高" |
| `/usr/local/bin` | 用户自己安装的可执行文件 | "用户本身相关的可执行文件，如自己安装的软件推荐放在这里，会提升到全局" |
| `/usr/sbin` | 系统管理类可执行文件（面向 root） | "基本同上" |

需要补充的 Linux 惯例（**FHS，Filesystem Hierarchy Standard**）：

| 目录 | 用途 |
| --- | --- |
| `/bin`、`/sbin` | 早期存放基本命令；现代系统多为指向 `/usr/bin`、`/usr/sbin` 的符号链接 |
| `/usr/bin` | 发行版包管理器安装的可执行文件 |
| `/usr/sbin` | 发行版安装的系统管理命令（通常需 root） |
| `/usr/local/` | **本地手工安装的软件**，与发行版包管理解耦 |
| `/usr/lib` | 库文件 |
| `/usr/share` | 与架构无关的数据（文档、man 手册） |
| `/opt` | 第三方独立软件包，**适合放 Node.js 这类自带完整目录树的软件** |

**实践建议**：

- 原文选择了把 Node.js 放在 `/usr/sbin/nodejs`，并把可执行文件软链接到 `/usr/local/bin`。这样能工作，但 `/usr/sbin` 按惯例是"发行版安装的系统管理命令"，放第三方软件不太规范。
- **更规范的两种做法**：
  - 整个目录放 `/opt/nodejs`，再软链接 `bin/node`、`bin/npm`、`bin/npx` 到 `/usr/local/bin`；
  - 或放 `/usr/local/nodejs`，同样软链接到 `/usr/local/bin`。
- 为什么不直接把 `node` 拷贝进 `/usr/local/bin`？因为 `node` 运行时还需要 `lib/`、`include/` 等同级目录，单拷一个文件会找不到依赖资源。**软链接保留了"可执行文件与它的同级目录在一起"的关系**，这是关键。

### 2.3 `PATH` 与"全局可用"

原文最后说：

> 因为前面我们配的是全局路径，所以应该在任意一个路径执行node或者npm都应该是可行的

这里的"全局路径"指的就是 **`PATH` 环境变量**。

`PATH` 是一串用冒号分隔的目录列表，shell 执行命令时**按顺序**在这些目录里查找同名可执行文件：

```bash
echo $PATH
# 输出示例：
# /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin
```

原文说 `/usr/bin` "优先级最高"，从默认 `PATH` 的排列看，`/usr/local/sbin` 和 `/usr/local/bin` 排在更前面 —— 实际优先级取决于具体环境的 `PATH` 顺序，**以 `echo $PATH` 的实际输出为准**。

理解 `PATH` 后，就能明白软链接为什么有效：`/usr/local/bin` 在 `PATH` 里，而 `/usr/local/bin/node` 指向 `/usr/sbin/nodejs/bin/node`，所以在任意目录敲 `node` 都能找到。

**软链接与改 `PATH` 的对比**：

| 方案 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 软链接（原文方案） | `ln -s /opt/nodejs/bin/node /usr/local/bin/` | 全局生效、不改环境变量、所有用户可用 | 每多一个命令就要加一条链接；升级版本要重做链接 |
| 改 `PATH` | `export PATH=/opt/nodejs/bin:$PATH` 写入 `/etc/profile.d/` | 一次配置，`bin` 下所有命令都可用 | 需要写环境变量脚本；`node_modules` 之外的命令也会被暴露 |
| 改 `/etc/profile.d` | 新建 `/etc/profile.d/nodejs.sh` | 全局生效且易维护、可回滚 | 需要 root |

### 2.4 软链接（symbolic link）

原文对软链接的说明：

> 配置一下软链接（类似于快捷方式，如果安装的路径在/usr/local/bin/下不需要这一步操作）

> 软链接的命令很简单： ln    -s   源文件   目标路径

> 上面两句命令就是把node和npm可执行文件链接到/usr/local/bin/目录下，相当在全局环境中加了两个快捷方式（也可以理解成系统变量）

`ln -s` 的语义：创建一个新的文件（软链接），其内容是"目标路径"这个字符串；访问软链接时系统自动跳转到目标。

```bash
ln -s 源文件 目标路径
```

三种写法对比：

```bash
# 1. 目标只给目录：链接建在目录内，名字与源文件同名（原文用的就是这种）
ln -s /usr/sbin/nodejs/bin/node /usr/local/bin/
# 等价于：
ln -s /usr/sbin/nodejs/bin/node /usr/local/bin/node

# 2. 目标给完整路径：链接名字可以自定义
ln -s /usr/sbin/nodejs/bin/node /usr/local/bin/node10

# 3. 相对路径链接（不推荐，依赖链接所在目录）
ln -s ../nodejs/bin/node /usr/local/bin/node
```

**必须用绝对路径**，否则移动链接或切换工作目录后会失效。

查看与诊断：

```bash
ls -l /usr/local/bin/node
# 输出示例：lrwxrwxrwx 1 root root 26 Mar 26 20:16 /usr/local/bin/node -> /usr/sbin/nodejs/bin/node

readlink /usr/local/bin/node         # 输出目标路径
readlink -f /usr/local/bin/node     # 解析到最终真实文件
file /usr/local/bin/node            # 识别为 symbolic link
```

**常见坑**：

- 目标不存在时会创建**悬空链接**（dangling link），`ls` 显示红色/闪烁，`node -v` 报 `command not found`。
- 目标目录不存在时 `ln -s` 直接报错 `No such file or directory`。
- 已存在同名文件时 `ln -s` 报 `File exists`，需要先删或用 `ln -sf` 强制覆盖。
- 删除链接用 `rm /usr/local/bin/node`（**不要加 `-r`，不要加结尾斜杠**）；加结尾斜杠 `rm /usr/local/bin/node/` 会被当作删除目录，报错但通常不会真删。

## 三、详细用法（原文流程逐步展开）

### 3.1 第一步：选择合适的二进制包

原文：

> 我们先打开nodejs下载页面：http://nodejs.cn/download/，选择合适的linux版本编译包
> 选择linux二进制编译包

需要明确几个关键点：

**（1）版本选择：LTS 还是 Current？**

Node.js 有两条发布线：

- **LTS（Long Term Support，长期支持）**：偶数主版本（如 10、12、14、16、18、20、22），进入 LTS 后有 12 个月活跃支持 + 18 个月维护支持，**生产环境应选 LTS**。
- **Current（当前版）**：奇数主版本（如 11、13、15、17、19、21），生命周期短（通常 6 个月后即停止维护），用于尝鲜与测试。

原文下载的是 **v10.13.0**，属于 Node.js 10 LTS 系列。**注意**：Node.js 10 已于 2021 年 4 月结束生命周期，不再接收安全更新；实际项目请选择仍在维护的 LTS 版本。**各版本的生命周期以 Node.js 官方发布页为准。**

**（2）架构选择**

| 架构 | 标识 | 常见场景 |
| --- | --- | --- |
| x86-64 | `x64` | 绝大多数服务器、PC |
| ARM64 | `arm64` | 鲲鹏、飞腾、Apple Silicon（Linux 虚拟机）、AWS Graviton |
| ARMv7 | `armv7l` | 树莓派等嵌入式设备 |
| 32 位 x86 | `x86` | 老旧系统，新版本已不提供 |

查看当前机器架构：

```bash
uname -m
# 输出 x86_64 → 选 linux-x64
# 输出 aarch64 → 选 linux-arm64
```

**（3）glibc 版本要求**

Node.js 官方二进制包依赖较新的 glibc。在老系统（如 CentOS 6/7）上可能报：

```text
node: /lib64/libstdc++.so.6: version `GLIBCXX_3.4.20' not found
node: /lib64/libc.so.6: version `GLIBC_2.17' not found
```

检查方法：

```bash
ldd --version | head -1      # 查看 glibc 版本
strings /usr/lib64/libstdc++.so.6 | grep GLIBCXX | tail -1   # 查看 libstdc++ 最高版本
ldd bin/node                 # 查看 node 的动态库依赖是否都能满足
```

如果 glibc 太旧，有三种出路：升级系统、换用更老的 Node.js 版本、或改用源码编译。**具体版本的 glibc 要求以官方发行说明为准。**

**（4）下载地址**

原文给出的地址是：`https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz`

> **注意**：淘宝 npm 镜像的域名和路径已经变更，`npm.taobao.org` 已不再是当前的镜像站地址；且镜像站地址会随运营调整。**当前可用的下载地址请以 Node.js 官方站点与镜像站公告为准**，不要直接照搬旧链接。

官方发布地址的命名规律是稳定的（结构上），可以在官方站点确认后使用：

```text
https://nodejs.org/dist/<版本号>/node-<版本号>-linux-x64.tar.xz
```

另外较新的 Node.js 版本（16+）官方还提供 `.tar.gz` 格式，体积略大但压缩解压更快。

### 3.2 第二步：把包下载到服务器

原文：

> 点击下载就可以了，这里提供两种方式，第一种是下载到window本机，然后通过pscp.exe上传到服务器，第二种是直接在linux服务器上使用wget下载，推荐使用第二种

> 如前面拿到下载地址为：https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz

> wget   -c   https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz

> 我们远程linux，输入（putty工具右键直接粘贴复制的内容）

**方式一（原文不推荐）：Windows 下载 + pscp 上传**

```bash
# 在 Windows 的 cmd 中执行（需要 PuTTY 的 pscp.exe）
pscp.exe node-v10.13.0-linux-x64.tar.xz root@192.168.1.100:/root/

# 也可以用 scp（Windows 10+ 自带 OpenSSH）
scp node-v10.13.0-linux-x64.tar.xz root@192.168.1.100:/root/

# 或用图形工具：WinSCP、FileZilla、MobaXterm 的 SFTP 面板拖拽
```

缺点：多一次中转、传大文件时 Windows 与服务器之间的链路成为瓶颈、需要额外工具。

**方式二（原文推荐）：服务器上直接 wget**

```bash
# 原文命令
wget -c https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz

# 等价写法
wget -c https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz -O node.tar.xz
```

`wget` 常用参数：

| 参数 | 含义 |
| --- | --- |
| `-c` | continue，断点续传（**原文用的就是它**，网络中断后可续传） |
| `-O FILE` | 指定输出文件名 |
| `-P DIR` | 指定保存目录 |
| `-b` | 后台下载 |
| `-q` | 安静模式 |
| `--no-check-certificate` | 跳过证书校验（有安全风险，谨慎使用） |
| `--limit-rate=1m` | 限速 |
| `-i urls.txt` | 从文件批量读取 URL |

下载完成后原文用 `ls` 确认：

```bash
ls
# 输出示例：
# node-v10.13.0-linux-x64.tar.xz

ls -lh
# 输出示例：
# -rw-r--r-- 1 root root 12M Mar 26 20:16 node-v10.13.0-linux-x64.tar.xz
```

**校验完整性**（下载大包后的好习惯）：

```bash
# 官方通常会发布 SHA256SUMS 文件
sha256sum node-v10.13.0-linux-x64.tar.xz
# 与官方公布的哈希比对
```

**PuTTY 粘贴小技巧**：PuTTY 中**右键即粘贴**（不是 Ctrl+V）。原文提到"putty工具右键直接粘贴复制的内容"。另外常用配置：

- 右键粘贴（默认）
- 鼠标中键粘贴
- `Shift+Insert` 粘贴
- 选中即复制（自动复制到 Windows 剪贴板）
- 开启 `Change the number of rows/columns` 与 `Window → Lines of scrollback` 便于回看输出

### 3.3 第三步：解压二进制包

原文：

> 前面也说到，软件就是文件和目录的一个集合，所以我们下载的node-v10.13.0-linux-x64.tar.xz解压后就可以正常执行了，当然了，目录也不要随便放，不好维护。

> tar    -xvf    node-v10.13.0-linux-x64.tar.xz

> 首先我们解压文件到当前目录

> （PS：说一个小tip，在关于路径和文件名时，主要输入了前面几个字符后，按一下tap键，系统会自动补全，这在window的cmd和一些代码编辑器上也是通用的）

**关于 `tar -xvf` 解 `.tar.xz`**：

原文用的是 `tar -xvf`（没有 `-J`）。GNU tar（1.15 之后）会**自动探测**压缩格式，所以 `tar -xvf` 对 `.tar.xz` 通常有效。但：

- **显式写 `-J` 更可靠**：`tar -xJvf node-v10.13.0-linux-x64.tar.xz`。
- 某些精简环境（busybox tar、极老的 tar）不支持 xz 自动识别，会报错 `tar: Archive contains unrecognized header`。

```bash
# 显式指定 xz（推荐）
tar -xJvf node-v10.13.0-linux-x64.tar.xz

# 或用管道（最通用，不依赖 tar 的格式识别）
xz -dc node-v10.13.0-linux-x64.tar.xz | tar -xvf -

# 若是 .tar.gz
tar -xzvf node-v10.13.0-linux-x64.tar.gz
```

`tar` 参数回顾：

| 参数 | 含义 |
| --- | --- |
| `-x` | extract，解压 |
| `-v` | verbose，显示过程（文件多时可省略 `-v`，输出会很长） |
| `-f` | 指定归档文件名（必须紧跟文件名） |
| `-J` | xz |
| `-z` | gzip |
| `-C DIR` | 解压到指定目录 |

**解压前先看结构**（好习惯）：

```bash
tar -tf node-v10.13.0-linux-x64.tar.xz | head -5
# 输出示例：
# node-v10.13.0-linux-x64/
# node-v10.13.0-linux-x64/bin/
# node-v10.13.0-linux-x64/bin/node
# node-v10.13.0-linux-x64/bin/npm
# node-v10.13.0-linux-x64/bin/npx
```

**Tab 键补全**（原文的小 tip）：

- 输入路径前几个字符后按 `Tab`，shell 自动补全；若有多于一个候选，再按一次 `Tab` 会列出所有候选。
- 补全适用于：命令名（按 `PATH` 找）、文件名/目录名、用户名（`~` 之后）、主机名（`@` 之后）、变量名（`$` 之后）。
- 补全能显著减少拼写错误 —— 长文件名如 `node-v10.13.0-linux-x64.tar.xz` 手敲极易出错。
- **注意**：`Tab` 补全行为受 shell 决定，bash 与 zsh 的补全能力不同（zsh 更强，可加插件）。

### 3.4 第四步：重命名并放到规范目录

原文：

> 很愉快就把文件解压到了当前目录（/root/），可是我们的软件需要放到合适的地方才好，就像在window下安装软件的时候我们一般都不装在C盘一个意思，所以我们现在把这个文件夹复制或者剪切到另一个目录下。

> 可以把我们刚刚的文件放到/usr/local/bin下，这样就可以直接全局使用，而且不用设置软连接，不过我这里由于习惯问题，我会把文件放到/usr/sbin文件夹下，具体流程是一样的。

> cd   ~
> mv   node-v10.13.0-linux-x64   nodejs

> linux下的重命名命令是（mv   源文件路径   新文件路径），和移动文件move的命令一样

> 重命名后我们查看一下nodejs的bin文件夹有什么可执行文件
> ls

> 可以看到有npm、node和npx三个，这三个都是可执行文件

> mv    /root/nodejs/     /usr/sbin/

> 推荐使用绝对路径，而不是相对路径。执行完成后root路径下的nodejs文件夹会被移动到/usr/sbin/下。

逐条理解：

**（1）`cd ~` 回到主目录**

`~` 代表当前用户的主目录（root 是 `/root`，普通用户是 `/home/<用户名>`）。原文在 `/root/` 下载并解压，所以先 `cd ~` 确保位置正确。

```bash
cd ~        # 回到主目录
pwd         # 确认：/root
```

**（2）`mv` 既是重命名也是移动**

```bash
mv node-v10.13.0-linux-x64 nodejs
```

`mv 源 新`：当"新"是**同一目录下的新名字**时是重命名；当"新"是**另一个目录的路径**时是移动。两者底层是同一个操作：把目录项指向新的位置。

```bash
# 重命名
mv oldname newname

# 移动（目标只给目录）
mv nodejs /usr/sbin/            # 移动到 /usr/sbin/，保持名字 nodejs

# 移动并改名
mv nodejs /usr/sbin/nodejs

# 常用参数
mv -i a b        # 覆盖前确认
mv -f a b        # 强制覆盖
mv -n a b        # 不覆盖已存在文件
mv -v a b        # 显示过程
mv -u a b        # 仅当源更新时移动
```

**为什么用绝对路径**（原文特别强调）：相对路径依赖"当前所在目录"，一旦目录状态与预期不符（比如之前 `cd` 到了别处），就可能移错位置或报"文件不存在"。在脚本和运维操作中，**绝对路径更可靠、更易读、更容易复现**。

**（3）查看 `bin` 目录**

```bash
ls nodejs/bin
# 输出示例：
# node  npm  npx

ls -l nodejs/bin
# 输出示例：
# -rwxr-xr-x 1 root root 42110855 Dec  6 2018 node
# lrwxrwxrwx 1 root root       38 Dec  6 2018 npm -> ../lib/node_modules/npm/bin/npm-cli.js
# lrwxrwxrwx 1 root root       38 Dec  6 2018 npx -> ../lib/node_modules/npm/bin/npx-cli.js
```

注意 `npm` 和 `npx` 通常是**指向 `../lib/node_modules/npm/bin/` 下 JS 脚本的软链接**，它们的执行依赖同级的 `node` 与 `lib/` 目录 —— 这就是**不能把 `npm` 单独拷到别处**的原因。

**（4）移动到目标目录**

```bash
mv /root/nodejs/ /usr/sbin/
```

执行后目录树变为：

```text
/usr/sbin/nodejs/
├── bin/
│   ├── node
│   ├── npm
│   └── npx
├── include/
├── lib/
└── share/
```

验证：

```bash
ls /usr/sbin/nodejs/bin
ls -l /usr/sbin/nodejs/bin/node
```

> **更规范的做法**（原文放在 `/usr/sbin` 只是个人习惯）：把软件目录放 `/opt/nodejs` 或 `/usr/local/nodejs`，可执行文件软链接到 `/usr/local/bin`。这样不会与发行版包管理器管理的 `/usr/sbin` 混淆，回滚也更容易（删一个目录即可）。

### 3.5 第五步：配置软链接

原文：

> 为了使nodejs能够全局使用，我们需要配置一下软链接（类似于快捷方式，如果安装的路径在/usr/local/bin/下不需要这一步操作），当然也是软连接到用户目录下/usr/local/bin/

> ln -s  /usr/sbin/nodejs/bin/node    /usr/local/bin/
> ln -s  /usr/sbin/nodejs/bin/npm    /usr/local/bin/

> 软链接的命令很简单： ln    -s   源文件   目标路径

> 上面两句命令就是把node和npm可执行文件链接到/usr/local/bin/目录下，相当在全局环境中加了两个快捷方式（也可以理解成系统变量）

`/usr/local/bin` 已在默认 `PATH` 中，所以链接到这里即可全局使用。

**补充：`npx` 也应该链接**（原文只链接了 `node` 和 `npm`）：

```bash
ln -s /usr/sbin/nodejs/bin/npx /usr/local/bin/
```

**如果已存在同名文件**：

```bash
# 报 File exists 时
ln -sf /usr/sbin/nodejs/bin/node /usr/local/bin/     # -f 强制覆盖
# 或先删除
rm /usr/local/bin/node
ln -s /usr/sbin/nodejs/bin/node /usr/local/bin/
```

**验证链接是否正确**：

```bash
ls -l /usr/local/bin/node /usr/local/bin/npm /usr/local/bin/npx
# 输出示例：
# lrwxrwxrwx 1 root root 26 Mar 26 20:16 /usr/local/bin/node -> /usr/sbin/nodejs/bin/node
# lrwxrwxrwx 1 root root 25 Mar 26 20:16 /usr/local/bin/npm  -> /usr/sbin/nodejs/bin/npm

# 确认 /usr/local/bin 在 PATH 中
echo $PATH | tr ':' '\n' | grep -n '/usr/local/bin'

# 确认 shell 能解析到
command -v node
# 输出示例：/usr/local/bin/node
```

**替代方案：改 PATH 而非软链接**

如果不想逐个链接命令，可以把整个 `bin` 目录加入 `PATH`：

```bash
# 创建全局环境变量脚本
cat > /etc/profile.d/nodejs.sh <<'EOF'
export NODE_HOME=/usr/sbin/nodejs
export PATH=$NODE_HOME/bin:$PATH
EOF

chmod 644 /etc/profile.d/nodejs.sh

# 使其立即生效
source /etc/profile.d/nodejs.sh

# 验证
echo $NODE_HOME
command -v node
```

`/etc/profile.d/` 下的 `.sh` 文件在用户登录时会被自动加载（**前提是使用 login shell；非 login shell 是否加载取决于发行版与 PAM 配置**）。这种做法的好处是版本升级时只需改一个文件。

### 3.6 第六步：检查安装结果

原文：

> node  -v
> npm   -version

> 配置了这么久，我们看一下效果怎么样。因为前面我们配的是全局路径，所以应该在任意一个路径执行node或者npm都应该是可行的，我们可以试一下下面两句命令

```bash
# 1. 版本检查（原文命令）
node -v
# 输出示例：v10.13.0

npm -version
# 输出示例：6.4.1
# （也可写 npm -v）

# 2. 确认路径解析正确
which node
# 输出示例：/usr/local/bin/node
which npm
# 输出示例：/usr/local/bin/npm

# 3. 换一个目录再试，验证"全局可用"
cd /tmp && node -v && npm -version
# 输出示例：
# v10.13.0
# 6.4.1

# 4. 确认链接指向
readlink -f $(command -v node)
# 输出示例：/usr/sbin/nodejs/bin/node

# 5. 确认动态库依赖都能满足
ldd /usr/sbin/nodejs/bin/node | grep -i 'not found'
# 无输出 = 依赖齐全

# 6. 跑一个最小脚本验证运行时
node -e "console.log(process.version, process.platform, process.arch)"
# 输出示例：v10.13.0 linux x64

# 7. 进入 REPL 交互模式（退出用 .exit 或 Ctrl+D 两次）
node
# > 1 + 1
# 2
# > .exit

# 8. 确认 npx 可用
npx --version
```

**版本对应关系**：Node.js 10.x 自带 npm 6.x（`npm -v` 显示 6.4.1 属正常）；不同 Node.js 主版本捆绑的 npm 版本不同，**以实际输出为准**。

## 四、典型示例

### 示例 1：按原文流程完整执行（Node.js 10，CentOS 7）

```bash
# 1. 确认架构
uname -m
# 输出：x86_64

# 2. 下载（地址以实际可用的镜像/官方地址为准）
cd ~
wget -c https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz
# 输出示例：
# --2020-03-26 20:16:00--  https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz
# Resolving ... connected.
# Saving to: 'node-v10.13.0-linux-x64.tar.xz'
# 100%[===================>] 12,345,678  1.23MB/s    in 10s
# 'node-v10.13.0-linux-x64.tar.xz' saved [12345678/12345678]

# 3. 确认文件已下载
ls
# 输出：node-v10.13.0-linux-x64.tar.xz

# 4. 解压
tar -xJvf node-v10.13.0-linux-x64.tar.xz
# 输出（部分）：
# node-v10.13.0-linux-x64/
# node-v10.13.0-linux-x64/bin/
# node-v10.13.0-linux-x64/bin/node
# node-v10.13.0-linux-x64/bin/npm
# node-v10.13.0-linux-x64/bin/npx
# ...

# 5. 重命名
mv node-v10.13.0-linux-x64 nodejs

# 6. 查看 bin
ls nodejs/bin
# 输出：node  npm  npx

# 7. 移动到目标目录
mv /root/nodejs/ /usr/sbin/

# 8. 配置软链接
ln -s /usr/sbin/nodejs/bin/node /usr/local/bin/
ln -s /usr/sbin/nodejs/bin/npm  /usr/local/bin/
ln -s /usr/sbin/nodejs/bin/npx  /usr/local/bin/

# 9. 验证
node -v
# 输出：v10.13.0
npm -version
# 输出：6.4.1
```

### 示例 2：更规范的安装（/opt + PATH）

```bash
# 1. 下载
cd /tmp
wget -c <下载地址>/node-v20.11.1-linux-x64.tar.xz

# 2. 校验（可选但推荐）
sha256sum node-v20.11.1-linux-x64.tar.xz

# 3. 解压到 /opt，并直接命名为 nodejs
tar -xJf node-v20.11.1-linux-x64.tar.xz -C /opt
mv /opt/node-v20.11.1-linux-x64 /opt/nodejs

# 4. 写环境变量脚本
cat > /etc/profile.d/nodejs.sh <<'EOF'
export NODE_HOME=/opt/nodejs
export PATH=$NODE_HOME/bin:$PATH
EOF
chmod 644 /etc/profile.d/nodejs.sh
source /etc/profile.d/nodejs.sh

# 5. 验证
node -v && npm -v
which node
# 输出：/opt/nodejs/bin/node

# 6. 升级时只需替换目录并改脚本
#    回滚时删掉 /opt/nodejs 与脚本即可，干净彻底
```

### 示例 3：配置 npm 镜像源

默认 npm 源在境外，国内服务器访问慢。配置镜像：

```bash
# 查看当前源
npm config get registry

# 临时使用镜像安装
npm install express --registry=https://registry.npmmirror.com

# 永久设置（写入 ~/.npmrc）
npm config set registry https://registry.npmmirror.com

# 确认
npm config get registry
# 输出：https://registry.npmmirror.com

# 恢复官方源
npm config set registry https://registry.npmjs.org/
```

> **注意**：镜像站地址会随运营调整，**以镜像站官方公告为准**。企业内网建议自建私有源（如 Nexus、Verdaccio）。

```bash
# 相关配置
npm config list                    # 查看所有配置
npm config get prefix             # 全局包安装目录
npm root -g                       # 全局 node_modules 路径
npm config set cache /data/npm-cache   # 修改缓存目录（避免占满根分区）
```

### 示例 4：部署一个最小 Node.js 服务并常驻

```bash
# 1. 创建项目目录
mkdir -p /opt/app && cd /opt/app

# 2. 初始化项目
npm init -y
# 生成 package.json

# 3. 写一个最小 HTTP 服务
cat > app.js <<'EOF'
const http = require('http');
const port = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
  res.end(`hello, ${process.version}\n`);
});

server.listen(port, () => {
  console.log(`listening on ${port}`);
});
EOF

# 4. 启动验证
node app.js &
# 输出：listening on 3000

curl http://127.0.0.1:3000
# 输出：hello, v10.13.0

# 5. 用 systemd 托管（生产环境推荐）
cat > /etc/systemd/system/myapp.service <<'EOF'
[Unit]
Description=My Node App
After=network.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/app
ExecStart=/opt/nodejs/bin/node /opt/app/app.js
Restart=on-failure
RestartSec=5
Environment=NODE_ENV=production
Environment=PORT=3000

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now myapp
systemctl status myapp

# 6. 查看日志
journalctl -u myapp -f
```

用 systemd 托管比 `nohup node app.js &` 可靠得多：崩溃自动重启、开机自启、日志统一、便于监控。

### 示例 5：用 nvm 管理多版本（对比方案）

```bash
# 1. 安装 nvm（需先装 git 与 curl；安装脚本地址以 nvm 官方仓库为准）
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# 2. 使其生效
source ~/.bashrc

# 3. 查看可用版本
nvm ls-remote --lts | tail -5

# 4. 安装并切换
nvm install 18        # 安装 18 的最新补丁版
nvm install 20
nvm use 18
nvm alias default 20  # 设置默认版本

# 5. 查看当前
nvm current
node -v
```

nvm 的特点：每个用户独立安装（装在 `~/.nvm`），不影响系统全局；切换版本只需一条命令；适合开发机与多项目共存场景。**缺点**：需要为每个用户单独安装，CI/CD 与生产环境要额外处理；`systemd` 服务里要写明完整路径。

### 示例 6：卸载与回滚

```bash
# 1. 删除软链接
rm /usr/local/bin/node /usr/local/bin/npm /usr/local/bin/npx

# 2. 删除软件目录
rm -rf /usr/sbin/nodejs

# 3. 若用了 PATH 方案，删除脚本
rm /etc/profile.d/nodejs.sh

# 4. 确认已清理
command -v node || echo "node 已卸载"
ls /usr/sbin/nodejs 2>/dev/null || echo "目录已删除"

# 5. 重新登录（或 source 相关文件）使环境变量变更生效
```

## 五、常见问题与注意事项

1. **`node: command not found`**
   排查顺序：
   - 链接是否创建成功：`ls -l /usr/local/bin/node`
   - 目标是否存在：`ls -l /usr/sbin/nodejs/bin/node`
   - 是否是悬空链接：`readlink -f /usr/local/bin/node` 无输出即悬空
   - `PATH` 是否包含 `/usr/local/bin`：`echo $PATH`
   - 是否需要重新登录使 `/etc/profile.d` 生效
   - 是否用 root 装、却用普通用户登录（普通用户的 `PATH` 可能不含 `/usr/local/bin` 的情况较少，但自定义 profile 可能覆盖）

2. **软链接报 `File exists`**
   目标位置已有同名文件（可能是之前装过的旧版本）。用 `ln -sf` 强制覆盖，或先 `rm` 再建。

3. **`ln -s` 报 `No such file or directory`**
   两种可能：源文件路径写错（注意 `/usr/sbin/nodejs/bin/node` 是否存在），或**目标目录不存在**（`/usr/local/bin` 一定存在，但自定义目录要先 `mkdir`）。

4. **`tar: Archive contains unrecognized header`**
   当前 `tar` 不支持 xz 自动识别。改用 `tar -xJvf`，或用管道 `xz -dc xxx.tar.xz | tar -xvf -`。确保系统装了 `xz-utils`（`which xz`）。

5. **`/lib64/libstdc++.so.6: version 'GLIBCXX_3.4.20' not found` 或 `GLIBC_2.17 not found`**
   系统太旧（CentOS 6/7 常见）。解决办法：换更老的 Node.js 版本、升级系统、或源码编译。**不要试图单独替换系统 glibc/libstdc++，极易把系统搞坏。**

6. **`npm: command not found` 但 `node` 可用**
   只链接了 `node`，忘了链接 `npm`。补上 `ln -s /usr/sbin/nodejs/bin/npm /usr/local/bin/`（以及 `npx`）。

7. **`npm install` 报权限错误 `EACCES`**
   全局安装（`npm install -g`）时写入系统目录。两种解法：
   - 改全局安装目录到用户可写位置：`npm config set prefix ~/.npm-global`，并把 `~/.npm-global/bin` 加入 `PATH`；
   - 或直接用普通用户 + `sudo`（**不推荐**，会导致权限混乱）；
   - 更推荐的做法：项目内本地安装依赖（`npm install` 不带 `-g`），只有少数 CLI 工具才全局安装。

8. **版本过旧引发安全问题**
   原文的 v10.13.0 属于 Node.js 10 LTS，该系列已结束维护，不再有安全补丁。**新项目请选择仍在维护期的 LTS 版本**；各版本生命周期以 Node.js 官方公告为准。

9. **用 root 身份运行 Node.js 服务**
   存在权限放大风险：一旦应用被攻破，攻击者直接拿到 root。生产环境应创建专用普通用户（如 `appuser`），只给应用目录必要权限，并在 systemd 单元里用 `User=` 指定。

10. **路径命名不要带版本号**
    目录命名为 `nodejs`（原文做法）比 `node-v10.13.0-linux-x64` 更好：升级时只需替换目录，软链接或 PATH 都不用改。若目录名含版本号，每次升级都要改所有链接与脚本。

11. **`/usr/sbin` 不适合放第三方软件**
    `/usr/sbin` 按惯例由发行版包管理器管理，混入手工安装的软件在系统升级时可能冲突。推荐 `/opt/nodejs` 或 `/usr/local/nodejs`。

12. **下载中断**
    原文 `wget -c` 就是为此准备的：中断后重新执行同一条命令即可续传。若镜像站不支持 Range 请求，可能需要重下。

13. **镜像地址失效**
    原文的 `npm.taobao.org` 已不是当前镜像域名。**下载地址与镜像地址会随运营调整**，遇到 `404`/`403` 时先确认官方当前地址，不要直接照搬旧链接。

14. **多个 Node.js 版本冲突**
    机器上已有发行版安装的 `nodejs` 包时，`PATH` 顺序决定用哪个。用 `which -a node` 查看所有同名命令，用 `command -v node` 确认实际生效的那个。必要时卸载发行版包（`yum remove nodejs`）以避免混淆。

15. **SELinux 与防火墙**
    CentOS 7 上若启用了 SELinux，放到非标准目录的可执行文件可能被拦截（`audit` 日志中可见 `execve` 拒绝）。端口监听还需放行防火墙（`firewall-cmd --add-port=3000/tcp --permanent && firewall-cmd --reload`）。**SELinux 策略细节以实际环境为准**，一般推荐保持 `/opt`、`/usr/local` 这类标准位置即可正常执行。

16. **升级 Node.js 的注意事项**
    Node.js 升级到新 LTS 时，npm 版本、默认行为（如 TLS 版本、`--openssl-legacy-provider` 需求）都会变化。升级前：
    - 在测试环境验证应用能正常运行；
    - 重新执行 `npm install`（原生模块需重新编译）；
    - 保留旧目录，异常时回滚。

## 六、小结

- **Windows 与 Linux 的安装差异**：Windows 靠 `.exe` 安装器处理一切；Linux 上软件就是"文件和目录的集合"，需要手动完成**下载 → 解压 → 放到规范目录 → 让系统找得到 → 验证**。
- **原文完整流程**：
  1. 从下载页选择合适的 **Linux 二进制编译包**（注意架构与 LTS/Current）；
  2. 推荐直接在服务器上 `wget -c <地址>` 下载（`-c` 断点续传），也可先下到 Windows 再用 `pscp.exe`/`scp` 上传；
  3. `tar -xvf node-v10.13.0-linux-x64.tar.xz` 解压（显式 `-J` 更可靠）；
  4. `mv node-v10.13.0-linux-x64 nodejs` 重命名；
  5. `mv /root/nodejs/ /usr/sbin/` 用**绝对路径**移动到目标目录；
  6. `ln -s /usr/sbin/nodejs/bin/node /usr/local/bin/`、`ln -s /usr/sbin/nodejs/bin/npm /usr/local/bin/` 配置软链接（`npx` 也别漏）；
  7. `node -v`、`npm -version` 验证，在任意目录执行都应可用。
- **关键概念**：`/usr`（不是 `/user`）是放软件的地方；`/usr/bin`、`/usr/local/bin`、`/usr/sbin` 都存放可执行文件；`/usr/local/bin` 在 `PATH` 中，链接到这里即"全局可用"。
- **`ln -s 源文件 目标路径`** 创建软链接，相当于快捷方式；必须用绝对路径，避免悬空链接。
- **两种"全局可用"的方案**：软链接到 `/usr/local/bin`（原文方案），或把 `bin` 目录写入 `/etc/profile.d/` 的 `PATH` 脚本（更适合维护）。
- **目录命名建议**用 `nodejs` 而非带版本号的全名，升级时只需替换目录；位置推荐 `/opt/nodejs` 或 `/usr/local/nodejs`，比 `/usr/sbin` 更规范。
- **其他安装方式对比**：发行版包管理器版本偏旧；源码编译耗时易错；nvm 适合多版本开发场景。
- **安全与运维要点**：选仍在维护期的 LTS 版本、不要用 root 跑服务、`npm install -g` 注意权限问题、用 systemd 托管服务、下载后校验哈希、升级前先在测试环境验证。
- **版本敏感内容**（镜像地址、LTS 生命周期、glibc 要求、tar 参数支持）**请以官方文档与实际环境为准**，不要照搬旧笔记中的固定链接。

## 相关笔记

- [curl 安装](curl%20%E5%AE%89%E8%A3%85.md)
- [linux-jdk 安装](linux-jdk%20%E5%AE%89%E8%A3%85.md)
- [linux-nginx安装](linux-nginx%E5%AE%89%E8%A3%85.md)
- [linux-redis安装和部署](linux-redis%E5%AE%89%E8%A3%85%E5%92%8C%E9%83%A8%E7%BD%B2.md)
- [linux-svn 安装启动](linux-svn%20%E5%AE%89%E8%A3%85%E5%90%AF%E5%8A%A8.md)
