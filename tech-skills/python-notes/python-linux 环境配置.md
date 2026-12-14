---
title: Python<Linux 环境配置>
notebook: 专业技能
section: Python
source: OneNote 本地全文索引导出
---

# Python<Linux 环境配置>

## 一、背景与适用场景

在 Linux 上「配置 Python 环境」这件事，看起来只是装个解释器，实际牵涉到四个彼此独立又相互影响的层面：

1. **解释器本身**：装哪个版本、装到哪里、怎么调用；
2. **包管理**：`pip` 是否可用、用什么镜像源、装到哪个 `site-packages`；
3. **项目隔离**：不同项目依赖不同版本的第三方库，如何互不污染；
4. **与系统的关系**：系统自带的 Python 往往被 `yum`、`apt` 等系统工具依赖，能不能动、怎么动。

原始笔记只留下了一条要点和一个地址：

```text
1.下载安装

Python安装包下载地址

https://www.python.org/downloads/
```

即：**从 Python 官网下载安装包**。本篇就以这个起点为主线，把 Linux 上安装与配置 Python 的完整图景补齐。

需要先明确一点：**Python 官方在 Linux 上只提供源码包，不提供预编译的通用安装包**。官网下载页上能直接下的 `.exe`、`.pkg` 是给 Windows / macOS 用的；Linux 用户下载的是 `Python-x.y.z.tgz` 或 `Python-x.y.z.tar.xz`，需要自己编译（见下文与同目录的「环境升级」笔记）。如果只是想要一个可用的 Python，更省事的做法是用发行版自带的包管理器。

> 版本说明：Python 各版本的生命周期（是否仍处于安全维护期）随时间变化，**具体版本的支持状态以 python.org 的版本说明页为准**。

## 二、核心概念

### 2.1 Linux 上 Python 的几种来源

| 来源 | 典型命令 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 系统自带 | 已预装 | 零成本、与系统工具兼容 | 版本往往偏老 |
| 包管理器 | `yum install python3` / `apt install python3` | 一条命令、可回滚、依赖自动解决 | 版本受仓库限制 |
| 源码编译 | `./configure && make && make install` | 任意版本、可定制优化参数 | 步骤长、依赖多、易踩坑 |
| 版本管理工具 | `pyenv`、`conda` | 多版本共存、切换方便 | 需要额外学习与配置 |
| 容器镜像 | `python:3.12-slim` | 环境完全可复现、不污染宿主机 | 需要容器运行时 |

选择的判断标准很简单：**如果系统自带版本够用，就别动它**；需要新版本时，优先看发行版仓库有没有；仓库没有再考虑版本管理工具；只有在需要非常具体的版本或定制编译选项时才走源码编译。

### 2.2 解释器版本号与命名

Linux 上常见的可执行文件名有：

- `python`：通常是 Python 2 的入口（CentOS 7），也可能指向 Python 3（较新的发行版）；
- `python2` / `python2.7`；
- `python3`：Python 3 的通用入口；
- `python3.x`：带具体小版本号的入口，例如 `python3.9`、`python3.11`。

之所以会出现这么多名字，是因为 `python` 这个名字在 Linux 上**没有统一含义**。因此在脚本、Shebang、CI 配置中，**建议一律使用带版本号的名字**（如 `#!/usr/bin/env python3.11`），避免「换个机器就跑不起来」。

查看系统里到底有哪些：

```bash
ls -l /usr/bin/python* /usr/local/bin/python* 2>/dev/null
which -a python python3      # 列出 PATH 中所有同名可执行文件
```

`which -a` 特别有用：当 `python3` 指向了你不预期的那个时，往往是 `PATH` 里有多个候选。

### 2.3 `pip` 与 `site-packages`

`pip` 是 Python 的官方包安装工具，负责从 PyPI（Python Package Index）下载并安装第三方包。安装位置由 `site-packages` 目录决定，每个解释器版本有自己独立的一份：

```bash
python3 -m pip --version
# 典型输出：pip 23.x from /usr/lib/python3/dist-packages/pip (python 3.9)
```

输出里的路径和括号里的 `python 3.9` 明确告诉你「这个 pip 属于哪个解释器」。**一条非常重要的实践是：永远用 `python3 -m pip install xxx` 而不是裸 `pip install xxx`**，这样能保证包被装进你指定的那个解释器里，避免「装了却 import 不到」。

查看某个包实际装在哪：

```bash
python3 -c "import requests; print(requests.__file__)"
```

### 2.4 虚拟环境（venv）

虚拟环境是 Python 项目依赖隔离的标准方案。它的原理是：创建一个目录，里面放一份指向（或复制自）指定解释器的可执行文件，以及一个独立的 `site-packages`；激活该环境后，`python` 与 `pip` 都指向这份副本，装包只影响这个目录。

```bash
# 创建（Python 3.3+ 内置 venv 模块，无需额外安装）
python3 -m venv .venv

# 激活
source .venv/bin/activate      # bash / zsh
# 退出
deactivate
```

激活后命令行提示符通常会多出 `(.venv)` 前缀，此时：

```bash
python -V              # 虚拟环境里的版本
which python           # 指向 .venv/bin/python
pip install requests   # 装到 .venv/lib/python3.x/site-packages
```

在无网络或需要复现的场景，用 `requirements.txt`：

```bash
pip freeze > requirements.txt    # 导出当前环境依赖及精确版本
pip install -r requirements.txt  # 按文件恢复
```

### 2.5 PATH 与环境变量

决定「敲 `python` 时跑的是哪个」的就是 `PATH` 环境变量。`PATH` 是一个以冒号分隔的目录列表，shell 按**从左到右**的顺序查找，找到第一个就停下。

```bash
echo $PATH
# /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

按照 FHS（Filesystem Hierarchy Standard）约定，`/usr/local/bin` 排在 `/usr/bin` 之前，所以**手工安装的软件只要放进 `/usr/local/bin` 就会优先于系统包**，而无需覆盖系统文件。这正是「源码安装 Python 后不破坏系统」的基础。

其他与 Python 相关、偶尔会用到环境变量：

| 变量 | 作用 |
| --- | --- |
| `PYTHONPATH` | 追加模块搜索路径，**不建议长期使用**，容易造成依赖混乱 |
| `PYTHONHOME` | 覆盖解释器安装前缀，设置不当会导致标准库找不到 |
| `PIP_INDEX_URL` | 指定 pip 镜像源 |
| `PIP_REQUIRE_VIRTUALENV` | 禁止在虚拟环境外执行 `pip install`，防止污染系统 |

## 三、详细用法

### 3.1 方式一：使用系统自带 / 包管理器安装

这是最省事、最不容易出问题的方式。

**RHEL / CentOS / Rocky 系：**

```bash
# 查看可用版本
yum list available python3
yum info python3

# 安装
yum install -y python3 python3-pip
```

较新的 RHEL 系版本（RHEL 8/9、Rocky 8/9）还提供按版本命名的包，例如 `python39`、`python311`，可以并存：

```bash
yum install -y python39 python39-pip
python3.9 -V
```

**Debian / Ubuntu 系：**

```bash
apt-get update
apt-cache policy python3        # 查看候选版本
apt-get install -y python3 python3-pip python3-venv
```

Debian / Ubuntu 上系统 Python 被系统工具深度依赖，因此**官方明确不建议用 `pip` 直接往系统 Python 装包**（可能与 `apt` 管理的包冲突），推荐一律走虚拟环境，或使用 `--break-system-packages` 之外的合规做法（具体策略随 pip 版本变化，**以具体版本为准**）。

### 3.2 方式二：源码编译安装

当包管理器提供的版本不满足需求时使用。完整流程：

```bash
# 1. 安装编译依赖（缺少会编译出「残缺」的 Python）
yum install -y gcc gcc-c++ make openssl openssl-devel zlib zlib-devel \
               bzip2 bzip2-devel libffi-devel readline-devel sqlite-devel \
               xz-devel ncurses-devel

# 2. 从官网下载源码包（地址即原始笔记给出的 https://www.python.org/downloads/）
cd /usr/local/src
wget https://www.python.org/ftp/python/3.11.9/Python-3.11.9.tar.xz
tar -xf Python-3.11.9.tar.xz
cd Python-3.11.9

# 3. 配置 + 编译 + 安装
./configure --prefix=/usr/local/python3
make -j$(nproc) && make install

# 4. 建立便捷入口（不覆盖系统 python）
ln -sf /usr/local/python3/bin/python3.11 /usr/local/bin/python3.11
```

几个要点：

- `--prefix` 指定安装根目录，决定了 `bin/`、`lib/`、`include/` 的位置；
- **不要**把新 Python 链接成 `/usr/bin/python`，否则 `yum` 等系统工具会因语法不兼容而失效；
- 编译结束后务必自检关键 C 扩展是否齐全：

```bash
/usr/local/python3/bin/python3.11 -c "import ssl, zlib, bz2, lzma, sqlite3, readline; print('deps ok')"
```

任何一项报 `ModuleNotFoundError`，说明对应 `-devel` 包缺失，应补装后 `make distclean` 再重新 `configure` 与 `make install`。源码编译中常见的 `zipimport.ZipImportError: can't decompress data; zlib not available` 就属于这一类问题的典型表现。

### 3.3 方式三：版本管理工具

需要多版本共存、频繁切换时使用。以 pyenv 为例（安装方式随项目演进，**以 pyenv 官方仓库说明为准**）：

```bash
# 安装 pyenv 后
pyenv versions            # 列出已安装版本
pyenv install 3.11.9      # 编译安装指定版本（pyenv 会自动准备依赖）
pyenv global 3.11.9       # 设置全局默认版本
pyenv local 3.9.18        # 为当前目录设置版本（写入 .python-version）
```

pyenv 的工作原理是「在自己的 `~/.pyenv/versions` 目录下存放多个版本，再通过 `shims` 目录插到 `PATH` 最前面」，因此**不会修改任何系统文件**，这是它相对源码编译最大的优势。

conda / mamba 则是另一条路线：它同时管理 Python 版本与二进制依赖（特别适合科学计算、CUDA 场景），代价是体积较大、依赖解析较慢。

### 3.4 配置 pip 镜像源

国内网络直连 PyPI 可能较慢，可配置镜像源（可用镜像及稳定性**以实际情况为准**，下面是常见写法）：

**方式一：命令行参数（一次性）**

```bash
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple requests
```

**方式二：环境变量（当前会话）**

```bash
export PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple
```

**方式三：写入配置文件（持久）**

```bash
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
pip config list          # 查看当前配置
```

Linux 上 pip 配置文件的查找顺序大致是：命令行参数 → 环境变量 → 用户级 `~/.config/pip/pip.conf`（或 `~/.pip/pip.conf`）→ 全局 `/etc/pip.conf`。**具体优先级与路径以所用 pip 版本为准。**

> 提醒：镜像源只影响下载速度与稳定性，不影响包的内容。使用第三方镜像时应选择可信来源，并尽量启用 HTTPS。

### 3.5 升级 pip 与常用命令

```bash
python3 -m pip install --upgrade pip        # 升级 pip 自身
python3 -m pip install requests==2.31.0     # 指定精确版本
python3 -m pip install "requests>=2.28,<3"  # 指定版本区间
python3 -m pip list                         # 列出已安装包
python3 -m pip show requests                # 查看包详情
python3 -m pip freeze > requirements.txt    # 导出依赖
python3 -m pip uninstall requests           # 卸载
python3 -m pip download requests -d ./pkg   # 只下载不安装（离线准备）
python3 -m pip install --no-index --find-links=./pkg -r requirements.txt  # 离线安装
```

### 3.6 验证环境是否配置正确

```bash
# 1. 版本与路径
python3 -V
which -a python3

# 2. pip 归属哪个解释器
python3 -m pip --version

# 3. 关键模块可用性
python3 -c "import ssl, zlib, sqlite3; print('stdlib ok')"

# 4. 网络与 pip 能否工作
python3 -m pip install --dry-run requests

# 5. 模块搜索路径
python3 -c "import sys; print('\n'.join(sys.path))"

# 6. site-packages 位置
python3 -c "import site; print(site.getsitepackages())"
```

这六条基本能覆盖「环境是否健康」的判断：版本对不对、pip 挂没挂错解释器、C 扩展全不全、能不能联网装包、模块从哪加载、第三方包装到哪。

## 四、典型示例

### 4.1 从零配置一个项目的标准流程

```bash
# 1. 确认系统已有的 Python
python3 -V

# 2. 进入项目目录并创建虚拟环境
cd /opt/projects/myapp
python3 -m venv .venv

# 3. 激活
source .venv/bin/activate

# 4. 升级 pip 并安装依赖
python -m pip install --upgrade pip
pip install -r requirements.txt      # 或 pip install requests flask

# 5. 运行
python app.py

# 6. 退出虚拟环境
deactivate
```

输出与现象说明：

- 激活后提示符变成 `(.venv)`，`which python` 输出 `/opt/projects/myapp/.venv/bin/python`；
- `pip install` 的输出中 `Installing collected packages` 后面会列出实际安装的包，`Successfully installed ...` 表示成功；
- `deactivate` 后 `which python` 恢复为 `/usr/bin/python`。

### 4.2 一键脚本：安装指定版本并自检

```bash
#!/usr/bin/env bash
set -euo pipefail

VERSION="${1:-3.11.9}"
PREFIX="/usr/local/python${VERSION}"

# 依赖
yum install -y gcc gcc-c++ make openssl openssl-devel zlib zlib-devel \
               bzip2 bzip2-devel libffi-devel readline-devel sqlite-devel xz

# 下载与编译
cd /usr/local/src
wget "https://www.python.org/ftp/python/${VERSION}/Python-${VERSION}.tar.xz"
tar -xf "Python-${VERSION}.tar.xz"
cd "Python-${VERSION}"
./configure --prefix="${PREFIX}"
make -j"$(nproc)" && make install

# 自检：任何一项失败都会因 set -e 中止脚本
"${PREFIX}/bin/python3" -c "import ssl, zlib, bz2, lzma, sqlite3, readline; print('deps ok')"

# 便捷入口（不覆盖系统 python）
ln -sf "${PREFIX}/bin/python3" "/usr/local/bin/python${VERSION%.*}"
echo "安装完成：$(${PREFIX}/bin/python3 -V)"
```

说明：

- `set -euo pipefail` 让脚本在任何一步失败时立即退出，避免带着错误继续往下跑；
- `${VERSION%.*}` 把 `3.11.9` 截成 `3.11`，用于生成 `python3.11` 这个链接名；
- 自检命令放在安装之后，是为了让「缺依赖」这类问题在脚本阶段就暴露，而不是等到线上 import 失败。

### 4.3 在容器中使用 Python

如果项目已经容器化，最省心的方式是基于官方镜像：

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
CMD ["python", "app.py"]
```

要点：

- `python:3.11-slim` 是精简版官方镜像，体积小；需要编译依赖时可选 `python:3.11`（完整版）；
- `--no-cache-dir` 避免把 pip 缓存留在镜像层里，减小镜像体积；
- 容器里的 Python 与宿主机完全隔离，**不存在破坏系统 Python 的风险**，这也是「环境配置」最干净的答案。

## 五、常见问题与注意事项

1. **`python` 命令不存在，只有 `python3`**。很多新发行版不再提供 `python` 这个名字。可以自己建链接（`ln -s /usr/bin/python3 /usr/local/bin/python`），但**不要动 `/usr/bin/python`**，以免影响系统工具。
2. **`pip: command not found`**。要么没装 `python3-pip`，要么 pip 的可执行目录不在 `PATH`。优先用 `python3 -m pip` 规避。
3. **`ModuleNotFoundError: No module named 'xxx'`，但明明装了**。最常见原因是「装到了另一个解释器里」。用 `python3 -m pip --version` 与 `python3 -c "import sys; print(sys.executable)"` 对照，确认是同一个。
4. **`Permission denied` 装包失败**。在系统 Python 上装包需要 root。可以加 `--user` 装到用户目录，但**更推荐用虚拟环境**。
5. **系统工具（yum / apt 脚本）报错**。几乎都是因为 `/usr/bin/python` 被替换成了不兼容的版本。原则：**不覆盖系统 Python**；真出问题了，改脚本 shebang 或把文件还原。
6. **源码编译后 `import ssl` 失败**。缺 `openssl-devel`，或 OpenSSL 版本低于目标 Python 的最低要求。补装后必须重新 `configure`。
7. **编译安装后 `pip` 不可用**。多为 zlib / ssl 缺失导致 `ensurepip` 失败，同上。
8. **`PATH` 里出现多个 python**。用 `which -a python3` 排查，按需调整 `PATH` 顺序或使用显式版本名。
9. **`PYTHONPATH` 污染**。把项目目录塞进 `PYTHONPATH` 能「临时解决」import 问题，但会造成跨项目依赖混乱，长期方案是做成包或用 `pip install -e .`。
10. **虚拟环境不可迁移**。`.venv` 里记录了绝对路径，整个目录拷到别的机器或别的路径会失效，需要重新 `python3 -m venv .venv`。
11. **依赖版本漂移**。`pip install requests` 每次装到的都是当时最新版本；生产项目应使用 `requirements.txt` 或 `pip freeze` 锁定精确版本。
12. **发行版差异**。RHEL 系用 yum/dnf、Debian 系用 apt；包名（`python3-pip` vs `python3-venv`）、默认版本、是否预装 pip 都不同。**所有包名与版本以具体发行版和版本为准。**

## 六、小结

- Python 官方下载页 `https://www.python.org/downloads/` 是所有安装包的唯一权威来源；Linux 上拿到的是**源码包**，需要编译。
- Linux 上配置 Python 的四条路：**系统自带 → 包管理器 → 源码编译 → 版本管理工具 / 容器**，按「够用就不动」的原则逐级升级。
- 编译安装的三个关键点：装齐 `-devel` 依赖、用 `--prefix` 指定独立目录、装完 `import ssl, zlib, bz2, lzma, sqlite3` 自检。
- **不要覆盖 `/usr/bin/python`**，把新版本放在 `/usr/local/bin` 并用带版本号的名字调用，避免 `yum`、`apt` 等系统工具失效。
- `pip` 要用 `python3 -m pip` 的形式，确保包进入正确的解释器。
- 虚拟环境（`python3 -m venv .venv`）是项目隔离的标准做法，配合 `requirements.txt` 实现依赖可复现。
- 镜像源可通过 `-i`、`PIP_INDEX_URL` 或 `pip config set` 配置；第三方镜像需谨慎选择。
- 版本支持周期、包名、配置文件路径都与具体版本相关，**以具体版本为准**。

## 相关笔记

- [python 发送钉钉消息](python%20%E5%8F%91%E9%80%81%E9%92%89%E9%92%89%E6%B6%88%E6%81%AF.md)
- [python-linux 环境升级-2](python-linux%20%E7%8E%AF%E5%A2%83%E5%8D%87%E7%BA%A7-2.md)
- [python-linux 环境升级](python-linux%20%E7%8E%AF%E5%A2%83%E5%8D%87%E7%BA%A7.md)
- [python-windows 环境配置](python-windows%20%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE.md)
