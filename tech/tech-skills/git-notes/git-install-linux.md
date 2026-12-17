---
title: Git 环境安装（Linux）
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# Git 环境安装（Linux）

> **一句话**：能用包管理器就用包管理器（一条命令、随系统升级），版本不满足需求时再源码编译（装全依赖 → `make prefix=... all` → `make install` → 把 `bin` 目录前置进 PATH 并 `source` 生效）。

## 零、先看图：两条安装路线

### 0.1 路线选择

```mermaid
flowchart TD
    A[需要在 Linux 上装 Git] --> B{发行版仓库里的版本够用吗?}
    B -->|够用| C[yum -y install git]
    B -->|不够用 / 需要新特性| D{能接受多版本共存?}
    C --> C1[装到 /usr/bin/git<br/>子命令在 /usr/libexec/git-core]
    C1 --> C2[随 yum update 升级<br/>省心但版本由发行版决定]
    D -->|是，推荐| E[源码编译到 /usr/local/git<br/>PATH 前置，不卸载系统版]
    D -->|否| F[yum -y remove git<br/>再源码编译]
    E --> G[装依赖 curl-devel expat-devel<br/>gettext-devel openssl-devel<br/>zlib-devel gcc perl-ExtUtils-MakeMaker]
    F --> G
    G --> H[make prefix=/usr/local/git all]
    H --> I[make prefix=/usr/local/git install]
    I --> J[export PATH=/usr/local/git/bin:$PATH<br/>写入 /etc/profile 或 ~/.bash_profile]
    J --> K[source /etc/profile]
    K --> L[which git + git --version 验证]
    C2 --> L
```

图解说明：

- 第一个分叉「发行版版本够不够」是本篇存在的全部理由：`yum` 一步到位但版本偏旧（如老 CentOS 7 上是 1.8.3.1），缺 `git switch`/`git restore`、部分克隆、`safe.directory` 等能力。
- 源码路线的关键三步是**装全依赖**、**带 `prefix` 编译安装**、**把 `bin` 放进 PATH**；这三步任何一步漏了都表现为"`git: command not found`"或"还在用旧版"。
- 分叉「能不能多版本共存」是实战中最容易忽略的：卸载系统 git 有风险（有些系统脚本依赖它），更稳的是保留系统版、把新版本 PATH **前置**。
- 无论走哪条路，最后都必须用 `which git` + `git --version` 验证——只看 `git --version` 会误判，因为旧版可能仍排在 PATH 前面。

### 0.2 PATH 查找顺序：为什么"装了新版却还在用旧版"

```text
错误写法（原文追加在末尾）：
    export PATH=$PATH:/usr/local/git/bin

    目录顺序：  /usr/local/sbin : /usr/local/bin : /usr/sbin : /usr/bin : ... : /usr/local/git/bin
                              ↑ 系统 git 在这里，先命中                     ↑ 新版排在最后，永远轮不到

    $ which git
    /usr/bin/git                ← 仍然是旧版

正确写法（前置）：
    export PATH=/usr/local/git/bin:$PATH

    目录顺序：  /usr/local/git/bin : /usr/local/sbin : /usr/local/bin : /usr/sbin : /usr/bin : ...
                 ↑ 新版排最前，先命中

    $ which git
    /usr/local/git/bin/git      ← 命中新版
```

图解说明：

- Shell 解析命令时**从左到右**扫描 PATH，找到第一个匹配就停止，所以"追加"与"前置"的结果完全相反。
- 判断当前生效的是哪个 git，**唯一可靠的方法是 `which git`**（或 `type -a git` 看全部候选），而不是凭印象。
- `type -a git` 会列出所有命中项，例如先 `/usr/local/git/bin/git` 再 `/usr/bin/git`，能直观看出是否有旧版残留。
- 改完 PATH 必须 `source`（或 `.`）一次才在当前会话生效；其他已打开的终端、其他用户的会话需要重新登录。

### 0.3 装完之后 Git 的目录结构

```text
包管理器安装（yum）
    /usr/bin/git                  ← 用户敲的 git 可执行文件（体积小，只做分发）
    /usr/libexec/git-core/        ← 子命令实现（git-commit / git-rm ... 或多合一硬链接）
        ├── git-commit
        ├── git-rm
        ├── git-add
        └── ...
    /usr/share/git-core/          ← 模板、hooks、perllib
    /usr/lib64/ 或 /usr/lib/       ← 依赖的动态库

源码编译安装（prefix=/usr/local/git）
    /usr/local/git/
    ├── bin/            # git、git-shell、git-cvsserver 等
    │   └── git
    ├── libexec/git-core/   # 子命令
    ├── share/          # 文档、模板、gitweb、perllib
    └── etc/

/usr/bin/git 如何找到子命令？
    git --exec-path   →  /usr/libexec/git-core
    （环境变量 GIT_EXEC_PATH 可覆盖；也可用 git --exec-path=[path] 临时指定）
```

图解说明：

- `git` 本身是个"总控"：它根据 `exec-path` 去子命令目录里找对应实现。这也是原文"装到 `/usr/libexec/git-core`"说法的由来——**可执行入口是 `/usr/bin/git`，子命令实现才是 `/usr/libexec/git-core`**。
- 用 `git --exec-path` 可以确认当前生效的子命令目录；如果它指向的不是你期望的路径，说明 PATH 里命中了另一个 git。
- 两套安装的目录完全独立：包管理器管 `/usr/{bin,libexec}`，源码安装管 `/usr/local/git`，互不覆盖，所以可以共存。
- **不要手动改 `/usr/libexec/git-core` 里的文件**——那是包管理器管理的目录，下次 `yum update` 会被覆盖。

## 一、背景：为什么在 Linux 上装 Git 值得单独记一篇

Git 是目前最流行的分布式版本控制工具（version control system）。在 Linux 服务器上，它既是日常开发工具，也是 CI/CD、自动化部署的基础依赖。

Linux 上装 Git 有两条主流路线：

1. **包管理器安装**（yum / dnf / apt）：一条命令搞定，快、稳、易升级，但**版本由发行版仓库决定，通常偏旧**。
2. **源码编译安装**：从官方发布页下载源码，自己编译安装。步骤多、耗时久，但**可以精确控制版本**，用上最新的特性与安全修复。

本文记录这两种方式的完整过程（以 CentOS / RHEL 系的 yum 为例，其他发行版见“常见问题”一节）。

---

## 二、方式一：yum 安装

### 2.1 一条命令完成

```bash
yum -y install git
```

说明：

- `-y` 表示对所有确认提示自动回答 yes（等价于 `--assumeyes`），非交互环境下必需。
- 需要 root 权限；非 root 用户请用 `sudo yum -y install git`。
- 在较新的 RHEL 8 / CentOS 8 及后续版本上，`yum` 实际是 `dnf` 的软链接，命令完全兼容；也可以直接用 `dnf -y install git`。

### 2.2 验证

```bash
git --version
```

输出示例（不同发行版版本不同）：

```text
git version 1.8.3.1
```

能正常输出版本号，就说明安装成功。

### 2.3 装到了哪里

原文记录：yum 安装的 git 被安装在 `/usr/libexec/git-core` 目录下。

补充说明（这是理解很多“找不到命令 / 找不到 git-core”的关键）：

- `git` 这个可执行文件本身通常在 `/usr/bin/git`。
- `/usr/libexec/git-core` 里放的是 Git 的**子命令实现**（`git-commit`、`git-rm` 等，或以 `git` 硬链接形式存在的多合一二进制）。
- `/usr/bin/git` 通过 `exec-path` 找到这个目录。可以用下面的命令确认：

```bash
# 可执行文件位置
which git
# 常见输出：/usr/bin/git

# Git 的 exec-path（子命令所在目录）
git --exec-path
# 常见输出：/usr/libexec/git-core

# 查看 git 完整安装信息
git version --build-options
```

### 2.4 优缺点

优点：一条命令、依赖自动解决、后续可随系统一起 `yum update` 升级、安全补丁由发行版维护。

缺点（也是方式二存在的原因）：

- **版本不好控制**。发行版为了兼容性，往往长期停留在某个旧版本，例如老 CentOS 7 上是 1.8.3.1（2013 年的版本）。
- 旧版本缺少很多现在习以为常的能力：`git switch` / `git restore`（2.23）、部分克隆 `--filter`（2.19）、更好的安全默认值（如 2.35.2 起对 `safe.directory` 的处理、禁止旧版协议）等。
- 某些 CI 工具、pre-commit 钩子、IDE 插件对 Git 版本有最低要求。

---

## 三、方式二：从 GitHub 下载最新源码编译安装

### 3.1 为什么要编译

原文写得很直白：`yum` 安装这么简单，为什么还要学编译？因为 `git --version` 看到的是 1.8.3.1，这个版本蛮旧的。**yum 安装的缺点就是版本不好控制**。想要最新版，就得自己下载源码编译。

适用场景：

- 需要新版本才有的特性或安全修复。
- 发行版仓库没有 Git，或版本实在太旧。
- 需要自定义安装路径、多版本共存。

### 3.2 步骤 1：找到发布页，选定版本

进入 Git 在 GitHub 上的发布版本页面：

```text
https://github.com/git/git/releases
```

这个页面列出所有已发布版本，选择最新版的 `tar.gz` 包。

补充：**源码包也可以从官方内核.org 镜像获取**（`https://www.kernel.org/pub/software/scm/git/`），国内网络访问 GitHub 不稳定时可以用作替代。两者内容一致，校验和以官方发布信息为准。

### 3.3 步骤 2：下载并上传到服务器

原文做法：把 tar.gz 下载到本地电脑，利用 WinSCP 工具将压缩包上传至 Linux 服务器的 `/usr` 目录下。

也可以直接在服务器上下载（推荐，省去上传）：

```bash
cd /usr
# 下载指定版本（版本号与文件名以实际为准）
curl -LO https://github.com/git/git/archive/refs/tags/v2.22.0.tar.gz
# 或
wget https://github.com/git/git/archive/refs/tags/v2.22.0.tar.gz
```

如果确实在本地下载再上传，上传后确认文件完整：

```bash
ls -lh /usr/*.tar.gz
```

### 3.4 步骤 3：解压

```bash
tar -zxvf git-2.22.0.tar.gz
```

参数含义：`-z` gzip 解压、`-x` 解包、`-v` 显示过程、`-f` 指定文件名。

注意：不同来源的包解压出来的目录名不同——官方 `git-2.22.0.tar.gz` 解压出 `git-2.22.0/`，GitHub 的 archive 包可能解压出 `git-2.22.0/` 或 `git-git-2.22.0/`。用 `ls` 确认后进入实际目录。

### 3.5 步骤 4：进入解压后的目录

```bash
cd git-2.22.0
```

### 3.6 步骤 5：安装编译所需的依赖

```bash
yum install curl-devel expat-devel gettext-devel openssl-devel zlib-devel gcc perl-ExtUtils-MakeMaker
```

各依赖的作用：

| 依赖 | 作用 |
| --- | --- |
| `curl-devel` | libcurl 开发头文件，用于 HTTP(S) 远程传输 |
| `expat-devel` | XML 解析库，Git 内部部分功能依赖 |
| `gettext-devel` | 国际化（i18n）与消息翻译支持 |
| `openssl-devel` | TLS/SSL 加密通道（现代 HTTPS 必需） |
| `zlib-devel` | zlib 压缩（packfile 压缩、对象存储） |
| `gcc` | C 编译器 |
| `perl-ExtUtils-MakeMaker` | Perl 模块构建工具，Git 源码用 `Makefile.PL` 生成 `Makefile` |

耐心等待安装完成，中途出现提示时输入 `y` 并按回车（非交互可加 `-y`）。

补充（**以具体版本为准**）：

- Git 2.25 之后（具体版本有差异）还需要 `libpcre2-devel`（PCRE2 正则）；若提示缺 PCRE，请安装 `pcre2-devel`。
- 部分版本需要 `make`、`tar`、`perl` 本身；精简系统可一并安装。
- RHEL 8/9 上包名基本一致（`openssl-devel`、`zlib-devel` 等），但 `perl-ExtUtils-MakeMaker` 可能已随 perl 提供。

### 3.7 步骤 6：卸载被依赖自动带上的旧版 git

原文提示：安装编译依赖时，yum 会自动帮你安装（一个旧版）git，这时需要先卸载这个旧版 git。

```bash
yum -y remove git
```

说明：

- 这是因为 `gettext-devel` 等依赖在部分发行版上会关联到 `git` 包，yum 顺手装了。
- 卸载的是**包管理器安装的那个 git**（`/usr/bin/git`），不影响我们接下来要装到 `/usr/local/git` 的新版。
- 卸载后 `git --version` 会提示 `command not found`，属正常现象。
- 更稳妥的做法是**不卸载**，直接用环境变量把新版本放到 PATH 前面（见步骤 9 的说明），这样两版可共存。

### 3.8 步骤 7：编译源码

```bash
make prefix=/usr/local/git all
```

`prefix` 指定安装前缀，`all` 是默认构建目标（编译全部）。编译耗时通常在几分钟到十几分钟，取决于机器性能。

要点：

- **必须在源码根目录执行**（`Makefile` 所在处）。
- 若编译中断，先看最后几行报错，多半是缺依赖或编译器版本过低。
- 只想加快速度可以并行：`make -j$(nproc) prefix=/usr/local/git all`（`-j` 指定并发任务数）。
- 可选：先执行 `./configure --prefix=/usr/local/git`（源码包里带有 `configure` 时），再 `make`；两种方式都能达到目的，**以源码包实际提供的构建脚本为准**。

### 3.9 步骤 8：安装到 /usr/local/git

```bash
make prefix=/usr/local/git install
```

安装完成后，目录结构大致是：

```text
/usr/local/git/
├── bin/            # git、git-shell、git-cvsserver 等
│   └── git
├── libexec/git-core/   # 子命令
├── share/          # 文档、模板、gitweb、perllib
└── etc/
```

确认：

```bash
ls /usr/local/git/bin
# 输出包含 git
```

### 3.10 步骤 9：配置环境变量

```bash
vi /etc/profile
```

在文件底部加上：

```bash
export PATH=$PATH:/usr/local/git/bin
```

（输入 `:wq!` 保存修改）

说明：

- `/etc/profile` 是**全局**配置，对所有用户、所有登录 shell 生效。
- 只想对当前用户生效，可以改 `~/.bash_profile` 或 `~/.bashrc`。
- 原文写法是**追加**到 PATH 末尾（`$PATH:/usr/local/git/bin`）。如果系统里还残留其他 git（`/usr/bin/git`），旧的会优先命中。想让新版本优先，应写成**前置**：

```bash
export PATH=/usr/local/git/bin:$PATH
```

验证哪个生效：

```bash
which git
git --version
# 期望：/usr/local/git/bin/git 与新版本号
```

### 3.11 步骤 10：刷新环境变量

```bash
source /etc/profile
```

注意：`source`（或 `.`）**只影响当前 shell 会话**。已经打开的其他终端、其他用户的会话需要重新登录，或各自 `source` 一次。

### 3.12 步骤 11：验证安装

```bash
git --version
```

输出版本号即安装成功。至此，从 GitHub 下载最新源码编译安装 git 完成。

---

## 四、典型示例：一次完整的编译安装脚本

把上面的步骤串起来（示例版本号 2.22.0，路径与版本以实际为准）：

```bash
#!/bin/bash
set -e   # 任一步失败即中断，避免“半成品”继续执行

GIT_VER=2.22.0
PREFIX=/usr/local/git

# 1. 装依赖（-y 免交互）
yum install -y curl-devel expat-devel gettext-devel \
               openssl-devel zlib-devel gcc perl-ExtUtils-MakeMaker

# 2. 下载并解压
cd /usr
wget https://github.com/git/git/archive/refs/tags/v${GIT_VER}.tar.gz
tar -zxvf v${GIT_VER}.tar.gz
cd git-${GIT_VER}

# 3. 编译并安装（并行加速）
make -j"$(nproc)" prefix=${PREFIX} all
make prefix=${PREFIX} install

# 4. 环境变量
echo "export PATH=${PREFIX}/bin:\$PATH" >> /etc/profile
source /etc/profile

# 5. 验证
git --version
```

预期最后一行输出类似：

```text
git version 2.22.0
```

---

## 五、装完之后：最小必要配置

安装只是第一步，Git 需要知道“你是谁”，否则提交里没有作者信息：

```bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"

# 查看配置
git config --list
```

其他常见初始化：

```bash
# 默认分支名（Git 2.28+ 支持自定义，-m 指定初始分支）
git config --global init.defaultBranch main

# 中文文件名不再显示为八进制转义
git config --global core.quotepath false

# 换行符策略（Linux 上一般保持默认；Windows 跨平台协作常设 autocrlf=true）
git config --global core.autocrlf input
```

---

## 六、常见问题与注意事项

1. **yum 装的版本太旧**：这正是编译安装的动因。老版本缺少 `git switch`/`git restore`（2.23）、部分克隆（2.19）、`safe.directory` 保护（2.35.2 起）等，**以具体版本为准**。
2. **`git: command not found`（编译完却用不了）**：`PATH` 没生效。检查 `/etc/profile` 写法是否正确、是否已 `source`、当前 shell 是否是登录 shell。
3. **PATH 顺序导致仍在用旧版**：`export PATH=$PATH:/usr/local/git/bin` 追加在末尾时，`/usr/bin/git` 优先。改为前置，或先 `yum -y remove git`。
4. **编译报错缺依赖**：认真读最后几行错误，缺什么装什么（`pcre2-devel`、`libcurl-devel`、`make` 等），装完重新 `make`。
5. **卸载系统 git 有风险**：有些系统脚本依赖 `git` 包。生产机上更推荐保留系统版，用 PATH 前置或绝对路径 `/usr/local/git/bin/git` 调用新版。
6. **版本升级**：源码安装的 Git 不会随 `yum update` 升级，需要重复“下载 → 编译 → 安装”流程覆盖同一 `prefix`，或换一个新 `prefix` 再改 PATH（便于回滚）。
7. **多版本共存**：可以为每个版本建独立目录（`/usr/local/git-2.22.0`、`/usr/local/git-2.45.0`），用软链接切换：`ln -sfn /usr/local/git-2.45.0 /usr/local/git`。
8. **其他发行版的安装方式**：
   ```bash
   # Debian / Ubuntu
   sudo apt update && sudo apt install -y git

   # RHEL 8+ / CentOS 8+ / Fedora
   sudo dnf install -y git

   # SUSE / openSUSE
   sudo zypper install -y git

   # Alpine
   apk add git
   ```
   这些命令同样存在“版本由发行版决定”的问题，需要新版时仍可源码编译。
9. **网络受限**：GitHub 下载慢或失败时，可换用 `kernel.org` 镜像、配置代理，或从内网制品库取包。
10. **不要在生产机上随意编译安装**（缺少发行版的安全补丁跟踪），除非确有必要。
11. **不要手动改动 `/usr/libexec/git-core` 里的文件**，那是包管理器管理的目录，改动会在下次升级时被覆盖。
12. **源码包名与目录名**：注意 `git-2.22.0.tar.gz` 与 GitHub archive 包解压后的目录名可能不同，`cd` 前先 `ls` 确认。

---

## 六点五、排错决策树：装完不能用怎么办

```mermaid
flowchart TD
    A[git --version 报错或版本不对] --> B{报 command not found?}
    B -->|是| C[检查 PATH 是否写入正确文件]
    C --> C1[/etc/profile 全局生效<br/>~/.bash_profile 或 ~/.bashrc 仅当前用户]
    C1 --> C2{执行过 source 或重新登录了吗?}
    C2 -->|没有| C3[source /etc/profile]
    C2 -->|有| C4[which git 看命中哪个路径]
    B -->|否，版本还是旧的| D[which git 看命中路径]
    D --> D1{命中 /usr/bin/git?}
    D1 -->|是| D2[PATH 顺序问题<br/>改成前置 /usr/local/git/bin:$PATH]
    D1 -->|否| D3[命中路径正确但版本不对<br/>确认 prefix 与实际安装目录一致]
    A2[make 阶段失败] --> E[看最后几行报错]
    E --> E1{提示缺头文件?}
    E1 -->|是| E2[补装对应 -devel 包<br/>pcre2-devel / libcurl-devel / make]
    E1 -->|否| E3{编译器版本过低?}
    E3 -->|是| E4[升级 gcc 或换机器]
    E3 -->|否| E5[确认在源码根目录执行<br/>即 Makefile 所在处]
    C4 --> F[git --exec-path 二次确认子命令目录]
    D2 --> F
    D3 --> F
    C3 --> F
    F --> G[git --version 验证通过]
```

图解说明：

- 排错第一步永远是 **`which git`**，它同时回答了"命令找不找得到"和"命中的是哪一个"两个问题。
- `command not found` 几乎总是 PATH 问题；版本不对几乎总是**顺序**问题（追加 vs 前置）。这两类占了实战故障的绝大多数。
- `make` 失败的报错信息都在**最后几行**，前面几百行正常输出不必逐行看；缺依赖就按提示补 `-devel` 包。
- `git --exec-path` 是终极交叉验证：它告诉你当前这个 git 从哪个目录找子命令，与 `which git` 配合可以确认"入口"和"实现"是否配套。

## 七、小结

| 维度 | yum 安装 | 源码编译安装 |
| --- | --- | --- |
| 命令 | `yum -y install git` | 下载 tar.gz → 装依赖 → `make` → `make install` |
| 耗时 | 秒级 | 数分钟到数十分钟 |
| 版本 | 由发行版决定，通常偏旧 | 自己指定，可用最新 |
| 路径 | `/usr/bin/git` + `/usr/libexec/git-core` | `/usr/local/git/bin/git` |
| 升级 | `yum update` | 重新编译安装 |
| 适用 | 日常开发、版本够用 | 需要新特性 / 安全修复 / 精确控版本 |

核心结论：**能用包管理器就用包管理器；版本不满足需求时再源码编译**。编译安装的关键三步是——**装全依赖**（`curl-devel expat-devel gettext-devel openssl-devel zlib-devel gcc perl-ExtUtils-MakeMaker`）、**指定 `prefix` 编译安装**、**把 `/usr/local/git/bin` 正确加入 PATH 并 `source /etc/profile` 刷新**，最后用 `git --version` 验证。所有参数与依赖包名都会随版本变化，**以具体版本为准**。

## 相关笔记

- [git clone 失败](git-clone-failure.md)
- [git 删除文件](git-delete-file.md)
- [git使用教程](git-tutorial.md)
- [git工作常用命令](git-work-commands.md)
- [git常用命令](git-common-commands.md)
