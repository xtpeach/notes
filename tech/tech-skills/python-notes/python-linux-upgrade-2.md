---
title: Python<Linux 环境升级>
notebook: 专业技能
section: Python
source: OneNote 本地全文索引导出
---

# Python<Linux 环境升级>

> **一句话**：源码升级 Python 的骨架只有四步——**装 `-devel` 依赖 → 解包 → `./configure --prefix` + `make && make install` → 建软链接**；其中 `--prefix` 与 `ln -s` 的路径必须严格一致，否则得到一个指向不存在文件的悬空链接，而覆盖 `/usr/bin/python` 还会连带把 yum 等系统工具打挂。

## 一、背景与适用场景

Linux 发行版（尤其是 CentOS 7 这类生命周期较长的企业级系统）自带的 Python 通常是 2.7 或较老的 3.x 版本，版本落后会带来两个现实问题：

1. **新语法与新库不可用**：类型注解、`asyncio` 新特性、`match/case`（3.10）、海象运算符（3.8）等特性无法使用；许多第三方库已经放弃老版本。
2. **安全维护期结束**：Python 3.6 及更早版本已停止官方安全更新，长期停留在这些版本意味着运行环境的漏洞不再被修复。

因此在服务器上「升级 Python」是运维和后端开发的高频操作。需要注意的是，**系统自带的 Python 往往被系统工具（yum、dnf、ansible、部分系统脚本）深度依赖**，直接替换 `/usr/bin/python` 很容易把系统搞坏。原始笔记给出的思路是「源码编译安装到独立目录 + 移动旧文件 + 建立软链接」，这是一条可行但需要谨慎的路线，本篇在保留原文要点的前提下把每个环节的原理和坑讲清楚。

原始笔记留下的要点：

```bash
yum install -y gcc gcc-c++ oepnssl opensll-devel zlib*
tar -xf
./configure --prefix=/usr/local/python
mv /usr/bin/python /usr/bin/python_old
ln -s /usr/local/python3/bin/python3.10 /usr/bin/python
ln -s /usr/local/python3/bin/pip3.10 /usr/bin/pip
```

这六行里藏着本次升级的完整骨架：装编译依赖 → 解包源码 → 指定安装前缀编译安装 → 备份系统 Python → 用软链接把新版本「顶」到系统路径上。下面逐条展开。

```mermaid
flowchart TD
    subgraph 阶段一 准备
        A1[yum install gcc gcc-c++ openssl-devel zlib*]
        A2[python -V / which python<br/>确认起点与被 mv 的对象]
    end
    subgraph 阶段二 编译安装
        B1[tar -xf 源码包]
        B2[./configure --prefix=/usr/local/python]
        B3[make && make install]
        B4[体检 import ssl zlib bz2 lzma sqlite3]
    end
    subgraph 阶段三 切换
        C1[mv /usr/bin/python<br/>/usr/bin/python_old]
        C2[ln -s 新 python3.10<br/>到 /usr/bin/python]
        C3[ln -s 新 pip3.10<br/>到 /usr/bin/pip]
    end
    subgraph 阶段四 收尾
        D1[python -V / pip -V / which python]
        D2[修 yum 的 shebang 或整体回滚]
    end
    A1 --> A2 --> B1 --> B2 --> B3 --> B4 --> C1 --> C2 --> C3 --> D1 --> D2
    B4 -.体检不通过.-> A1
    D1 -.系统工具异常.-> D2
```

图解说明：

- 四个阶段之间是**严格串行**的，但只有阶段二存在「回头路」——体检失败可以回到阶段一补依赖重编，其余阶段一旦执行就难以无损撤销。
- 阶段三的两步顺序不能颠倒：先 `mv` 备份再 `ln -s`，反了会把新链接直接覆盖掉或者建出一个指向自己的循环链接。
- 虚线是两条最常见的返工路径：**体检不过回补依赖**、**系统工具异常走修复或回滚**。原文只记录了成功路径，返工路径才是实际耗时的大头。

## 二、核心概念

### 2.1 为什么必须装编译依赖

CPython 的标准库并不是纯 Python 实现的，其中不少模块是 C 扩展，需要在编译阶段生成 `.so` 动态库。如果缺少对应的开发包（`-devel`），`configure` 会检测不到头文件，最终**跳过该模块的编译**，安装出来的 Python 看似正常，实则缺少功能，而且往往在运行时才报错——这类「隐性缺失」是源码安装最麻烦的地方。

- `gcc` / `gcc-c++`：C 与 C++ 编译器，编译 CPython 本体及扩展的必需品。
- `openssl` / `openssl-devel`：`ssl`、`hashlib`、`cryptography` 相关能力依赖它。缺少 `openssl-devel` 会导致 `_ssl` 模块构建失败，进而 `import ssl`、`pip` 联网（需要 TLS）全部不可用。
- `zlib*`：`zlib` 模块依赖它，缺少会出现 `zipimport.ZipImportError: can't decompress data; zlib not available`，导致 pip 也无法正常工作（pip 的引导过程需要解包 zip）。

> 原文命令中 `oepnssl` 与 `opensll-devel` 是明显的拼写笔误，正确的包名是 `openssl` 与 `openssl-devel`。在 yum 中拼错包名会直接报 `No package available`，命令整体失败。

常见的补充依赖（视发行版与目标版本而定，**以具体版本为准**）：

```bash
# CentOS / RHEL / Rocky
yum install -y gcc gcc-c++ make openssl openssl-devel zlib zlib-devel \
               bzip2 bzip2-devel libffi-devel readline-devel sqlite-devel \
               xz-devel ncurses-devel tk-devel gdbm-devel

# Debian / Ubuntu
apt-get install -y build-essential zlib1g-dev libssl-dev libffi-dev \
                   libbz2-dev libreadline-dev libsqlite3-dev liblzma-dev \
                   libncursesw5-dev tk-dev libgdbm-dev
```

装完依赖后，强烈建议先确认 `make`、`gcc` 可用：

```bash
gcc --version
make --version
```

「隐性缺失」的时间线值得单独画出来——它解释了为什么问题总在很久以后才暴露：

```mermaid
sequenceDiagram
    participant S as 系统
    participant C as configure
    participant M as make / make install
    participant R as 运行期（业务代码）
    Note over S,R: 缺 openssl-devel 的情况
    S->>C: 环境里没有 openssl 头文件
    C->>C: 探测失败，_ssl 标记为「跳过」
    C-->>M: 生成 Makefile（不含 _ssl）
    M->>M: 编译其余模块
    M-->>R: 安装完成，python -V 一切正常
    Note over R: 此时看起来完全成功
    R->>R: import ssl
    R-->>S: ModuleNotFoundError（几天后才发现）
    Note over R: 或者 pip 联网时报证书错误
```

图解说明：

- 整条链路上**没有任何一步会主动报错**：configure 只是「跳过」，make 只是「不编译」，install 只是「装了个残缺品」。
- 唯一暴露时机是运行期 `import`，而那通常发生在业务代码里，因此「装的时候好好的，跑起来挂了」是源码安装最典型的体验。
- 破解办法只有一个：**装完立刻自检**（`import ssl, zlib, bz2, lzma, sqlite3`），把问题挡在交付之前，而不是等到线上。

### 2.2 源码包与解包

Python 官方源码包有两种常见压缩格式：`Python-x.y.z.tgz`（gzip）和 `Python-x.y.z.tar.xz`（xz）。原文只写了 `tar -xf`，没有给出具体参数，这是最安全也最通用的写法——`tar` 会根据文件后缀自动选择解压器（前提是系统已安装 `xz-utils` / `bzip2`）。

```bash
tar -xf Python-3.10.x.tar.xz
```

其他常见写法：

```bash
tar zxvf Python-3.10.x.tgz      # gzip 格式，z = gzip，v = 显示过程，f = 指定文件
tar xvf Python-3.10.x.tar.xz    # xz 格式
```

如果解包时报 `tar (child): xz: Cannot exec: No such file or directory`，说明缺少 `xz` 工具，用 `yum install -y xz` 补上即可。

### 2.3 `--prefix` 的含义与软链接策略

`./configure --prefix=/usr/local/python` 中的 `--prefix` 指定**安装根目录**。安装完成后：

- 可执行文件落在 `<prefix>/bin/`，例如 `/usr/local/python/bin/python3.10`；
- 标准库落在 `<prefix>/lib/python3.10/`；
- 头文件落在 `<prefix>/include/python3.10/`；
- 第三方包默认安装到 `<prefix>/lib/python3.10/site-packages/`。

**关键点：`--prefix` 一旦指定，`make install` 就不会往 `/usr/bin`、`/usr/lib` 这些系统目录写任何东西**，新 Python 与系统 Python 互不干扰。

`--prefix` 决定的一棵目录树，以及它与系统目录的关系：

```text
--prefix=/usr/local/python3
        │
        ├── bin/          python3.10  python3  pip3.10  pip3  pip
        │                    ▲           ▲      ▲
        │                    │           │      └── ln -s 建的同目录链接
        │                    │           └───────── 同上
        │                    └───────────────────── 真实二进制（带小版本号）
        ├── lib/python3.10/          标准库
        │        └── site-packages/  第三方包落点（pip install 写这里）
        └── include/python3.10/      头文件（编译 C 扩展时用）

系统目录（完全不受影响）
  /usr/bin/python      ← 系统原版 Python 2.7.5（本次不覆盖）
  /usr/lib/python2.7/  ← 系统包与 yum 依赖的模块

        ┌──────────────────────────────────────────────┐
        │ 只有显式执行 ln -s 才会跨目录建立指向关系      │
        │ /usr/bin/python ──► /usr/local/python3/bin/… │
        └──────────────────────────────────────────────┘
```

图解说明：

- `--prefix` 的作用边界非常清晰：**装的东西全在树里，一行都不写进系统目录**。这正是「源码安装不破坏系统」的根本原因。
- 真正把两个世界连起来的是后面手工执行的 `ln -s`，也就是风险全部来自这一步，而不是编译本身。
- 注意编译产物的真实文件名带小版本号（`python3.10`），`python3`、`pip` 之类的通用名都是链接。`ln -s` 时写错目标名就会得到悬空链接。

之后通过软链接让系统在命令行敲 `python` 时找到新版本：

```bash
mv /usr/bin/python /usr/bin/python_old
ln -s /usr/local/python3/bin/python3.10 /usr/bin/python
ln -s /usr/local/python3/bin/pip3.10 /usr/bin/pip
```

这里的行为是：

- `mv /usr/bin/python /usr/bin/python_old`：把系统原版可执行文件「挪走并改名」。之所以不直接删除，是为了**可回滚**——一旦新版本出问题，`mv` 改回来即可恢复。**这是整个升级过程中最需要先备份的一步。**
- `ln -s 源 目标`：创建符号链接（symbolic link），`/usr/bin/python` 只是一个指向真实二进制的指针，不占额外空间，也不改动原文件。

> **原文中的路径不一致需要注意**：`configure` 阶段写的是 `--prefix=/usr/local/python`，而软链接阶段引用的是 `/usr/local/python3/bin/python3.10`。这两处前缀不同，说明原文是两次不同操作的记录拼接。要么把 `configure` 改成 `--prefix=/usr/local/python3`，要么把软链接改成 `/usr/local/python/bin/python3.10`，**两者必须保持一致**，否则 `ln -s` 会创建一个指向不存在路径的「悬空链接」，此时执行 `python` 会报 `No such file or directory`。

悬空链接是怎么产生的：

```text
情况 A：前缀不一致（原文的问题）
  configure --prefix=/usr/local/python      → 真实文件在 /usr/local/python/bin/python3.10
  ln -s /usr/local/python3/bin/python3.10   → 指向一个不存在的路径
        │
        ▼
  /usr/bin/python ──► /usr/local/python3/bin/python3.10   ✗ 不存在
        │
        ▼
  $ python
  bash: /usr/bin/python: No such file or directory

情况 B：前缀一致（正确）
  configure --prefix=/usr/local/python3     → 真实文件在 /usr/local/python3/bin/python3.10
  ln -s /usr/local/python3/bin/python3.10   → 指向真实存在的文件
        │
        ▼
  /usr/bin/python ──► /usr/local/python3/bin/python3.10   ✓ 存在
        │
        ▼
  $ python -V
  Python 3.10.x

情况 C：文件名写错（同样悬空）
  真实文件名是 python3.10，却写成 ln -s .../bin/python  →  ✗
  或目标本该是 bin/python3.10，却写成 bin/python3.1      →  ✗
```

图解说明：

- `ln -s` **不会校验目标是否存在**——它只负责把箭头画上去，所以命令执行成功不代表链接可用，这是最容易误判的一点。
- 报错信息 `No such file or directory` 出现在 `/usr/bin/python` 上，而不是链接指向的路径，容易让人以为 `/usr/bin` 出问题；实际要 `ls -l /usr/bin/python` 看箭头、再 `ls /usr/local/python3/bin/` 核对真实文件名。
- 预防办法：建链接前先执行一次 `ls /usr/local/python3/bin/`，把真实文件名复制粘贴进 `ln -s`，不要凭记忆敲。

### 2.4 为什么不推荐直接覆盖系统 Python

`/usr/bin/python` 在不少发行版上是被系统工具硬编码引用的，例如：

- CentOS 7 的 `/usr/bin/yum` 首行是 `#!/usr/bin/python`，而 yum 本身是用 Python 2 语法写的；
- 部分系统脚本（`firewalld`、`tuned`、`subscription-manager` 等）同样写死了解释器路径。

把 `/usr/bin/python` 指向 Python 3 后，这些工具会因为语法不兼容直接报 `SyntaxError` 而失效。因此更稳妥的做法是：

- **不改 `/usr/bin/python`**，把新版本留在 `/usr/local/bin`（该目录通常在 `PATH` 中优先于 `/usr/bin`），通过 `python3.10` 这样的显式名称调用；
- 或者用 `alternatives`（RHEL 系）/ `update-alternatives`（Debian 系）注册多版本并切换，保留回滚能力；
- 或者干脆用 `pyenv`、`conda` 等版本管理工具，把版本选择权交给项目。

原文的 `mv + ln -s` 方案属于「简单粗暴但有效」的类型，**适合能接受系统工具失效、且知道如何手工修复的测试环境**，生产环境请优先考虑非侵入式方案。

```mermaid
flowchart LR
    subgraph 侵入式
        I1[mv /usr/bin/python 备份] --> I2[ln -s 到 /usr/bin/python]
        I2 --> I3[系统工具全部改走新解释器]
        I3 --> I4[yum / firewalld / ansible<br/>可能 SyntaxError]
        I4 --> I5[手工改 shebang 或回滚]
    end
    subgraph 非侵入式
        N1[不动 /usr/bin/python] --> N2[ln -sf 新版本<br/>到 /usr/local/bin/python3.10]
        N2 --> N3[显式用 python3.10 调用]
        N3 --> N4[yum 等系统工具完全不受影响]
    end
    subgraph 版本管理
        P1[alternatives 注册多版本] --> P2[update-alternatives 切换]
        P2 --> P3[可随时切回<br/>切换有全局影响]
    end
    subgraph 虚拟环境
        V1[python3.10 -m venv .venv] --> V2[项目内 PATH 前置]
        V2 --> V3[只影响当前项目<br/>最推荐的日常方案]
    end
```

图解说明：

- 四种方案的影响面从大到小：**覆盖系统 python > alternatives 全局切换 > /usr/local/bin 便捷链接 > 项目级 venv**。生产环境应尽量往右选。
- 非侵入式之所以安全，是因为 `/usr/local/bin` 虽在 `PATH` 中优先，但只要不建名为 `python` 的链接，系统脚本写死的 `/usr/bin/python` 就永远指向原版。
- venv 是日常开发的默认答案：它连「哪个 python」这个问题都交给项目自己回答，彻底消除多版本打架。

## 三、详细操作流程

### 3.1 准备阶段：确认现状

```bash
python -V            # 查看当前默认 python 版本（Python 2.x 时用 -V 或 --version 均可）
python3 -V           # 查看 python3 版本
which python         # 确认当前 python 的真实路径
ls -l /usr/bin/python*  # 查看系统里有哪些 python 可执行文件
cat /etc/os-release  # 确认发行版与版本，决定用 yum 还是 apt
```

`which python` 的输出非常重要：它告诉你即将被 `mv` 备份的到底是哪个文件。有些系统上 `/usr/bin/python` 本身就是一个指向 `python2` 的软链接，这时直接 `mv` 会把链接移走而原文件仍在，需要留意后续影响。

### 3.2 安装编译依赖

```bash
yum install -y gcc gcc-c++ make openssl openssl-devel zlib zlib-devel \
               bzip2 bzip2-devel libffi-devel readline-devel sqlite-devel
```

`-y` 表示自动回答 yes，避免交互阻塞；`zlib*` 这种带通配符的写法会匹配所有以 `zlib` 开头的包（`zlib`、`zlib-devel`、`zlib-static` 等），好处是不易漏包，坏处是可能装入不必要的组件，**建议改用明确包名**。

### 3.3 下载与解包

```bash
cd /usr/local/src
wget https://www.python.org/ftp/python/3.10.14/Python-3.10.14.tar.xz
tar -xf Python-3.10.14.tar.xz
cd Python-3.10.14
```

> 版本号请替换为实际需要的版本，下载地址格式为 `https://www.python.org/ftp/python/<版本>/Python-<版本>.tar.xz`。具体版本是否仍在维护、是否提供源码包，**以 python.org 当前页面为准**。

### 3.4 配置与编译安装

```bash
mkdir -p /usr/local/python3                 # 可选：make install 会自动创建
./configure --prefix=/usr/local/python3    # 与后续软链接路径保持一致
make && make install                        # 编译并安装，耗时可能数分钟到数十分钟
```

`configure` 结束时建议**仔细阅读输出的结尾部分**，它会列出被跳过的模块，例如：

```text
The necessary bits to build these optional modules were not found:
_bz2                  _curses               _curses_panel
_gdbm                 _lzma                 _tkinter
readline              _sqlite3
```

出现这一段说明对应功能缺失，需要回头补装对应的 `-devel` 包后重新 `configure`。也可以用 `make distclean` 清理后重配。

想加速编译可以加上 `--enable-optimizations`（启用 PGO，编译时间明显变长）和 `make -j$(nproc)`（并行编译）。是否启用优化、启用哪一级（`--with-lto` 等）会显著影响编译时长，**以具体版本与机器资源为准**。

### 3.5 验证安装结果

```bash
ls /usr/local/python3/bin/
```

典型输出包含 `python3.10`、`python3`、`pip3.10`、`pip3`、`pip` 等（具体命名取决于 CPython 与 pip 的版本，**以实际输出为准**）。

```bash
/usr/local/python3/bin/python3.10 -V
/usr/local/python3/bin/python3.10 -c "import ssl, zlib, bz2, lzma, sqlite3; print('ok')"
```

第二条命令是一次有效的「完整性体检」：能成功 `import` 说明 `openssl-devel`、`zlib-devel`、`bzip2-devel`、`xz-devel`、`sqlite-devel` 都已生效。任何一个报 `ModuleNotFoundError`，都说明对应依赖缺失，应当补装后重编译，而不是将就使用。

体检命令与其覆盖面的对照：

```text
import ssl       ← openssl-devel     缺失 → pip 无法联网（TLS）、hashlib 不完整
import zlib      ← zlib-devel        缺失 → zipimport 报错、pip 无法引导
import bz2       ← bzip2-devel       缺失 → 无法解压 .tar.bz2 类归档
import lzma      ← xz-devel          缺失 → 无法处理 .tar.xz（源码包常用格式）
import sqlite3   ← sqlite-devel      缺失 → Django/Flask 默认内置库不可用
import readline  ← readline-devel    缺失 → 交互式解释器没有方向键历史
import ctypes    ← libffi-devel      缺失 → 部分 C 绑定库安装/运行失败
import _tkinter  ← tk-devel          缺失 → GUI 相关脚本报错

输出 "deps ok"  →  上面这些依赖全部就位
任何一条 ModuleNotFoundError  →  记下模块名，补对应 -devel 后重走 configure
```

图解说明：

- 这条命令的价值在于**一次覆盖多个扩展**，避免「装完以为成功、线上逐个爆雷」。加进部署脚本配合 `set -e` 效果最好。
- 顺序上建议把 `ssl`、`zlib` 放最前，它们影响 `pip` 本身——缺了它们连补依赖都做不到。
- `readline`、`_tkinter` 属于「不影响服务端运行但影响开发体验」的扩展，是否必须取决于用途；`ssl`、`zlib`、`sqlite3` 则基本是刚需。

### 3.6 备份旧版本并建立软链接

```bash
mv /usr/bin/python /usr/bin/python_old          # 备份系统 python
ln -s /usr/local/python3/bin/python3.10 /usr/bin/python
ln -s /usr/local/python3/bin/pip3.10 /usr/bin/pip
```

建链接前先确认目标是否已存在：

```bash
ls -l /usr/bin/python /usr/bin/pip
```

如果 `/usr/bin/pip` 已存在，`ln -s` 会失败并提示 `File exists`；若确实要替换，需要先 `mv /usr/bin/pip /usr/bin/pip_old`，或使用 `ln -sf`（`-f` 强制覆盖，**风险较高，务必确认覆盖对象**）。

验证：

```bash
python -V          # 期望输出 Python 3.10.x
pip -V             # 期望输出 pip <版本> from /usr/local/python3/lib/python3.10/site-packages/pip (python 3.10)
which python       # 期望输出 /usr/bin/python
ls -l /usr/bin/python   # 期望看到 python -> /usr/local/python3/bin/python3.10
```

### 3.7 回滚

如果升级后系统异常（例如 `yum` 报错），可以立刻回滚：

```bash
rm -f /usr/bin/python
mv /usr/bin/python_old /usr/bin/python
```

注意：`rm -f /usr/bin/python` 删除的只是软链接本身，不会影响 `/usr/local/python3` 下的真实文件，数据安全。

## 四、典型示例

### 4.1 完整的非侵入式升级（推荐做法）

不触碰 `/usr/bin/python`，让新版本通过 `python3.10` 显式调用：

```bash
# 1. 依赖
yum install -y gcc gcc-c++ make openssl openssl-devel zlib zlib-devel \
               bzip2 bzip2-devel libffi-devel readline-devel sqlite-devel xz

# 2. 源码
cd /usr/local/src
wget https://www.python.org/ftp/python/3.10.14/Python-3.10.14.tar.xz
tar -xf Python-3.10.14.tar.xz
cd Python-3.10.14

# 3. 编译安装
./configure --prefix=/usr/local/python3
make -j$(nproc) && make install

# 4. 体检
/usr/local/python3/bin/python3.10 -c "import ssl, zlib, bz2, lzma, sqlite3; print('deps ok')"

# 5. 建一个便捷链接到 /usr/local/bin（该目录通常优先于 /usr/bin）
ln -sf /usr/local/python3/bin/python3.10 /usr/local/bin/python3.10
```

输出说明：

- `configure` 阶段会刷屏并最终打印 `checking for ...` 汇总，若末尾列出 `The necessary bits to build these optional modules were not found`，说明有模块被跳过；
- `make` 阶段最耗时，机器核数越多 `-j` 并行收益越大；
- `make install` 结尾若出现 `Successfully installed pip-xx.x setuptools-xx.x`，说明 pip 引导成功；
- 体检命令打印 `deps ok` 代表关键 C 扩展齐全。

### 4.2 原文做法的完整版（替换系统 python）

```bash
# 假设已编译安装到 /usr/local/python3
mv /usr/bin/python /usr/bin/python_old
ln -s /usr/local/python3/bin/python3.10 /usr/bin/python
ln -s /usr/local/python3/bin/pip3.10 /usr/bin/pip
python -V
```

如果随后发现 `yum` 不可用（典型报错 `SyntaxError: invalid syntax`，因为 yum 是 Python 2 语法），需要把 yum 的解释器指回旧版本：

```bash
vi /usr/bin/yum
# 把首行的 #!/usr/bin/python 改成 #!/usr/bin/python_old
```

同时检查 `/usr/bin/yum-config-manager`、`/usr/libexec/urlgrabber-*` 等相关脚本是否也需要同样处理。

## 五、常见问题与注意事项

先给一张按症状定位的决策树：

```mermaid
flowchart TD
    A[升级后出问题] --> B{执行的命令报什么?}
    B -->|python: No such file or directory| C[ls -l /usr/bin/python<br/>看箭头指向]
    C --> C1[指向不存在路径<br/>= 悬空链接]
    C1 --> C2[核对 --prefix 与 ln -s<br/>核对真实文件名是否带版本号]
    B -->|configure 报找不到 openssl| D[只装了 openssl<br/>没装 openssl-devel]
    D --> D1[补 -devel 后重新 configure]
    B -->|ZipImportError zlib not available| E[缺 zlib-devel]
    E --> E1[补装后必须重新 configure<br/>只重跑 make install 无效]
    B -->|pip 报 SSL 证书错误| F[_ssl 缺失或 OpenSSL 版本过低]
    F --> F1[补 openssl-devel 后重编译]
    B -->|yum 报 SyntaxError| G[系统 python 被换成 3.x]
    G --> G1[改 /usr/bin/yum 首行 shebang<br/>或直接回滚]
    B -->|装包权限不足| H[非 root 执行 make install / ln -s]
    H --> H1[加 sudo 或改用用户级方案]
    B -->|敲 python 跑的不是预期版本| I[which -a python<br/>看 PATH 中所有候选]
    I --> I1[调整 PATH 顺序<br/>或改用显式版本名]
```

图解说明：

- 每个分支都对应「**一条命令就能验证**」的判据：`ls -l` 看链接、`which -a` 看候选、`php -m` 式的 `import` 体检看扩展。
- 悬空链接与 PATH 抢占是两类「命令成功了但结果不对」的问题，最需要先建立「用 `ls -l` / `which -a` 追指针」的排查习惯。
- 编译期问题几乎全部归到「`-devel` 没装齐」，而**补完之后必须重新 configure**，这一点是源码安装里最容易做错的动作。



1. **`ln -s` 之后执行 `python` 报 `No such file or directory`**。这是典型的悬空链接：源路径不存在。用 `ls -l /usr/bin/python` 看箭头指向，再 `ls /usr/local/python3/bin/` 核对真实文件名。注意**编译安装出的二进制名是带版本号的**（`python3.10`），不是 `python`。
2. **`configure` 报找不到 `openssl`**。多半是只装了 `openssl` 而没装 `openssl-devel`，后者提供头文件。
3. **`make install` 报 `zipimport.ZipImportError: can't decompress data; zlib not available`**。缺 zlib 开发包。补装 `zlib-devel` 后需要重新 `configure` 与 `make install`（不是只重跑 `make install`）。
4. **pip 报 `SSL: CERTIFICATE_VERIFY_FAILED` 或无法联网**。`_ssl` 模块缺失或 OpenSSL 版本不满足目标 Python 的最低要求，补装/升级 `openssl-devel` 后重编译。
5. **`yum` 报错 `SyntaxError`**。系统 python 被换成 3.x 而 yum 依赖 python2，按上文改 shebang 或直接回滚。
6. **权限问题**。`make install`、`mv`、`ln -s` 涉及系统目录，需要 root 或 `sudo`。
7. **磁盘空间**。源码包解压加编译产物可能占用数百 MB，`/usr/local` 分区较小时要留意。
8. **不要同时改 `python` 和 `python3` 两个名字**。很多系统脚本显式调用 `python3`，只替换 `python` 相对安全，但仍需评估。
9. **PATH 优先级陷阱**。即使不动 `/usr/bin`，若 `/usr/local/bin` 中存在另一个 `python` 且在 `PATH` 中排在前面，实际生效的可能是它。用 `which -a python` 查看所有候选。
10. **多版本共存与虚拟环境**。升级系统 Python 不等于项目依赖就绪。每个项目应使用 `python3.10 -m venv .venv` 建立独立环境，避免 `site-packages` 相互污染。
11. **发行版差异**。CentOS 7 默认 Python 2.7，CentOS 8/Rocky 9 默认 Python 3.6/3.9；Debian/Ubuntu 用 apt 且包名不同；容器镜像通常已预装较新版本。**具体包名与可装版本以具体发行版和版本为准。**
12. **可重复性**。源码编译步骤多、耗时长，建议把整套命令写进脚本或 Ansible playbook，并记录版本号，便于在多台机器上复现。

## 六、小结

- 源码升级 Python 的四步：**装依赖 → 解包 → `./configure --prefix` + `make && make install` → 建软链接**。
- `--prefix` 决定安装根目录，决定了 `bin/`、`lib/`、`include/` 的位置；`configure` 与 `ln -s` 的路径**必须一致**，否则产生悬空链接。
- `mv /usr/bin/python /usr/bin/python_old` 是备份而非删除，回滚就靠它。
- `gcc`、`openssl-devel`、`zlib-devel` 是最容易漏、后果最隐蔽的三类依赖；装完务必 `import ssl, zlib, bz2, lzma, sqlite3` 自检。
- 覆盖 `/usr/bin/python` 会连带影响 `yum` 等系统工具；生产环境优先采用 `/usr/local/bin` + 显式版本名或 `alternatives` 的非侵入式方案。
- 所有版本号、包名、模块支持情况都与发行版及 Python 版本相关，**以具体版本为准**。

## 相关笔记

- [python 发送钉钉消息](python-send-dingtalk-message.md)
- [python-linux 环境升级](python-linux-upgrade.md)
- [python-linux 环境配置](python-linux-setup.md)
- [python-windows 环境配置](python-windows-setup.md)
