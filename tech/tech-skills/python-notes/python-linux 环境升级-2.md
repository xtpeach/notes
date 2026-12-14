---
title: Python<Linux 环境升级>
notebook: 专业技能
section: Python
source: OneNote 本地全文索引导出
---

# Python<Linux 环境升级>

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

### 2.4 为什么不推荐直接覆盖系统 Python

`/usr/bin/python` 在不少发行版上是被系统工具硬编码引用的，例如：

- CentOS 7 的 `/usr/bin/yum` 首行是 `#!/usr/bin/python`，而 yum 本身是用 Python 2 语法写的；
- 部分系统脚本（`firewalld`、`tuned`、`subscription-manager` 等）同样写死了解释器路径。

把 `/usr/bin/python` 指向 Python 3 后，这些工具会因为语法不兼容直接报 `SyntaxError` 而失效。因此更稳妥的做法是：

- **不改 `/usr/bin/python`**，把新版本留在 `/usr/local/bin`（该目录通常在 `PATH` 中优先于 `/usr/bin`），通过 `python3.10` 这样的显式名称调用；
- 或者用 `alternatives`（RHEL 系）/ `update-alternatives`（Debian 系）注册多版本并切换，保留回滚能力；
- 或者干脆用 `pyenv`、`conda` 等版本管理工具，把版本选择权交给项目。

原文的 `mv + ln -s` 方案属于「简单粗暴但有效」的类型，**适合能接受系统工具失效、且知道如何手工修复的测试环境**，生产环境请优先考虑非侵入式方案。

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

- [python 发送钉钉消息](python%20%E5%8F%91%E9%80%81%E9%92%89%E9%92%89%E6%B6%88%E6%81%AF.md)
- [python-linux 环境升级](python-linux%20%E7%8E%AF%E5%A2%83%E5%8D%87%E7%BA%A7.md)
- [python-linux 环境配置](python-linux%20%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE.md)
- [python-windows 环境配置](python-windows%20%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE.md)
