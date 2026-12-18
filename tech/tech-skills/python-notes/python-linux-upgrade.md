---
title: Python<Linux 环境升级>
notebook: 专业技能
section: Python
source: OneNote 本地全文索引导出
---

# Python<Linux 环境升级>

> **一句话**：源码升级 Python 的三段式是 `configure → make → make install`，真正会咬人的是两端——**编译期缺 `-devel` 依赖导致扩展缺失**（典型是 zlib），以及**切换 `/usr/bin/python` 软链接后系统工具集体失效**（典型是 yum）。本篇用一次 CentOS 上的真实故障把这条链路完整走一遍。

## 一、背景与适用场景

本篇记录的是一次**在 CentOS 上用源码编译方式把 Python 升级到 3.6.1** 的完整过程，以及过程中遇到的两个经典故障：

1. 编译安装阶段报 `zipimport.ZipImportError: can't decompress data; zlib not available`；
2. 升级完成后 `yum` 不可用，报 `SyntaxError: invalid syntax`。

这两个故障几乎所有第一次在 CentOS 上编译 Python 的人都会碰到，前者源于**缺少 zlib 开发包**，后者源于**系统工具写死了 `/usr/bin/python` 而 yum 本身是 Python 2 语法**。把它们连同原始命令一起整理清楚，对理解「源码升级 Python 的风险点」非常有价值。

原始笔记记录的完整命令序列：

```bash
# python -V    # 查看python 版本
# cd /home/centos/Downloads    # 进入存放目录
# wget https://www.python.org/ftp/python/3.6.1/Python-3.6.1.tar.xz    # 获取新版的 python
# tar xvf Python-3.6.1.tar.xz    # 解压文件
# cd ./Python-3.6.1     # 进入解压后的文件目录
# mkdir /usr/local/python3    # 创建编译安装目录
# ./configure --prefix=/usr/local/python3    # 配置编译安装目录
# make && make install    # 编译安装
```

以及随后的报错与处理：

```text
zipimport.ZipImportError: can't decompress data; zlib not available
```

```bash
# cd /home/centos/Downloads/
# tar zxvf zlib-1.2.11.tar.gz
# cd zlib-1.2.11
# ./configure
# make && make install
```

```bash
# cd /home/centos/Downloads/Python-3.6.1
# ./configure -- prefix=/usr/local/python3
# make && make install
# mv /usr/bin/python /usr/bin/python_old    # 备份旧的python
# ln -s /usr/local/python3/bin/python3 /usr/bin/python    # 把新的 python3 链接到 python
# python
Python 3.6.1 (default, May 30 2017, 18:13:28)
# yum search    # 安装完后导致 yum 不可用
File "/usr/bin/yum", line 30
    except KeyboardInterrupt, e:
                            ^
SyntaxError: invalid syntax
```

```bash
# vi /usr/bin/yum
#!/usr/bin/python    改成：    #!/usr/bin/python_old
# yum search
```

> 版本说明：Python 3.6.1 属于历史版本，早已结束官方维护（3.6 系列整体已 EOL）。本笔记保留原命令是为了还原故障现场，**新环境请选择仍在维护的版本**，具体可用版本以 python.org 当前页面为准。

### 1.1 全过程鸟瞰

把上面这一串命令连同两次失败画成一张图，就能看清「哪一步埋雷、哪一步爆炸」：

```mermaid
flowchart TD
    A[python -V<br/>确认起点 Python 2.7.5] --> B[wget 下载源码包]
    B --> C[tar xvf 解压<br/>cd Python-3.6.1]
    C --> D[mkdir /usr/local/python3]
    D --> E[./configure --prefix=/usr/local/python3]
    E --> F[make && make install]
    F --> G{编译期缺 zlib-devel?}
    G -->|是| H[ZipImportError<br/>zlib not available]
    H --> I[装 zlib<br/>源码编译或 yum install zlib-devel]
    I --> J[make distclean 清理残留]
    J --> E
    G -->|否| K[安装完成<br/>/usr/local/python3/bin/python3]
    K --> L[mv /usr/bin/python<br/>/usr/bin/python_old]
    L --> M[ln -s 新 python3<br/>到 /usr/bin/python]
    M --> N[python 验证<br/>Python 3.6.1]
    N --> O[yum search]
    O --> P{SyntaxError?}
    P -->|是| Q[改 /usr/bin/yum 首行<br/>shebang 指向 python_old]
    Q --> R[yum 恢复正常]
```

图解说明：

- 图里有两个回环：**缺依赖 → 补依赖 → 重新 configure**（注意必须重新 configure，只重跑 `make install` 无效），以及**切链接 → 系统工具炸 → 改 shebang**。
- 第一处失败发生在**编译/安装阶段**，第二处发生在**切换之后**，两者性质完全不同：前者是环境不全，后者是主动替换带来的副作用。
- 整条链路的危险区只有两段：`make install`（产物可能残缺却装成功了）与 `mv + ln -s`（一旦执行就不可逆地影响全局）。其余步骤都是可重来的。

## 二、核心概念

### 2.1 源码编译安装的基本模型

Python 官方只发布**源码包**和 **Windows 安装包**，Linux 上「装新版本」通常有三条路：

| 方式 | 特点 | 适用 |
| --- | --- | --- |
| 系统包管理器（yum/apt） | 简单、可回滚，但版本受仓库限制 | 版本要求不高的场景 |
| 源码编译安装 | 任意版本、可定制，但依赖多、步骤长 | 需要特定版本的老系统 |
| 版本管理工具（pyenv 等） | 多版本共存，切换方便 | 多项目、多版本 |

原始笔记走的是第二条。它的流程本质是标准的 GNU Autotools 三段式：

1. `./configure`：探测系统环境（编译器、头文件、库），生成 `Makefile`；
2. `make`：按 `Makefile` 编译，产出可执行文件与 C 扩展；
3. `make install`：把产物按 `--prefix` 复制到目标目录。

理解这三段，就能明白为什么「缺依赖 → configure 检测不到 → 编译时跳过模块 → 运行时才炸」这条链路会成立。

### 2.2 `--prefix` 与安装目录布局

`--prefix=/usr/local/python3` 指定安装根目录。安装后的典型布局：

```text
/usr/local/python3/
├── bin/        # python3、python3.6、pip3、pip3.6 等可执行文件
├── lib/        # python3.6/ 标准库与 site-packages
├── include/    # python3.6m/ 头文件，供编译 C 扩展使用
└── share/
```

原文先用 `mkdir /usr/local/python3` 手工建了目录。这一步其实是**可选的**——`make install` 会自动创建缺失的目录；手工创建的好处是能提前确认权限与磁盘空间，坏处是如果目录属主不对，后续安装会报权限错误。

注意 `/usr/local` 是 FHS（Filesystem Hierarchy Standard）中「管理员手工安装的软件」的标准位置，**不覆盖系统包**，因此把新 Python 装在这里是规范做法。

安装完成后，名字与真实文件之间是一串指针关系：

```text
/usr/local/python3/bin/
   ├── python3.6      ← 真实二进制（带小版本号，编译产物）
   ├── python3   ─────► python3.6    （make install 建的同目录软链接）
   ├── pip3.6         ← 真实脚本
   ├── pip3      ─────► pip3.6
   └── pip       ─────► pip3

/usr/bin/
   ├── python_old     ← 原系统 Python 2.7.5（被 mv 改名保留，可回滚）
   └── python    ─────► /usr/local/python3/bin/python3
                        （手工 ln -s 建的跨目录软链接）

命令行敲 python 时的解析过程：
   PATH 找到 /usr/bin/python
        → 是软链接，解析到 /usr/local/python3/bin/python3
        → 又是软链接，解析到 python3.6
        → 真正被执行的文件
```

图解说明：

- 一条 `python` 命令背后经过**两层软链接**，因此 `ls -l /usr/bin/python` 只显示第一跳，排查「到底跑的是哪个文件」要一路 `ls -l` 追到底。
- 原文链接的是 `bin/python3` 而不是 `bin/python3.6`，好处是未来若重装同主版本的新小版本，链接不用改；坏处是链路更长、排查时更容易看错。
- `python_old` 一定要留着——它既是回滚的唯一凭据，也是修复 yum 时 shebang 要指向的对象。删掉它就等于放弃了退路。

### 2.3 `zipimport` 与 zlib 的关系

`zipimport` 是 CPython 内置的模块，作用是**直接从 zip 文件里 import 模块**，不需要先解压。CPython 的「免安装版」和 pip 的引导过程（`ensurepip`）都依赖它：Python 安装包里的标准库被打包成 `python36.zip` 之类的归档文件，解释器启动时需要从里面解出 `os`、`encodings` 等核心模块。

而 zip 压缩依赖 **zlib**。如果编译时没有找到 zlib 的头文件和库（`zlib-devel`），`_zlib` 这个 C 扩展就不会被编译进去，于是 `zipimport` 在需要解压时报错：

```text
zipimport.ZipImportError: can't decompress data; zlib not available
```

这就是原文第一个故障的完整因果链：**编译时缺 `zlib-devel` → 没有 `_zlib` 扩展 → 运行时 `zipimport` 无法解压 → `make install` 失败**。

```mermaid
flowchart LR
    A[系统只有 zlib 运行库<br/>没有 zlib-devel 头文件] --> B[./configure 探测<br/>找不到 zlib.h]
    B --> C[Makefile 中 _zlib<br/>被标记为跳过]
    C --> D[make 阶段<br/>不编译 _zlib.so]
    D --> E[解释器能启动<br/>但没有解压能力]
    E --> F[make install 引导标准库<br/>zipimport 要解 python36.zip]
    F --> G[ZipImportError<br/>can't decompress data]
    G --> H[安装中断<br/>pip 也起不来]

    I[补装 zlib-devel] --> J[make distclean<br/>清掉缓存的探测结论]
    J --> K[重新 ./configure<br/>这次能找到 zlib.h]
    K --> L[make && make install<br/>_zlib 编入]
    L --> M[zipimport 正常]
```

图解说明：

- 关键在**「configure 缓存了探测结论」**：补完依赖后如果不重新 `configure`，`Makefile` 里 `_zlib` 仍被标记为跳过，重跑 `make install` 依然失败。这就是为什么必须 `make distclean` 或重新 `./configure`。
- 报错发生在 `make install` 而不是 `make`，所以很多人误以为「编译成功了、只是安装脚本有问题」，从而把精力放错地方。
- 这条链路是**所有源码安装依赖问题的通用模板**：缺头文件 → configure 跳过 → 扩展不编译 → 运行时才炸。换成 `openssl-devel`、`libffi-devel` 缺失时，症状是 `import ssl` 失败、`pip` 无法联网，机理完全一样。

原文采取的解决方式是「从 zlib 官网下源码自己编译安装」：

```bash
# cd /home/centos/Downloads/
# tar zxvf zlib-1.2.11.tar.gz
# cd zlib-1.2.11
# ./configure
# make && make install
```

这是可行的，但**在 CentOS 上更简单的做法是直接用包管理器装开发包**：

```bash
yum install -y zlib zlib-devel
```

两者对比：

- 源码编译 zlib：需要额外下载与编译，且默认装到 `/usr/local`，如果 Python 的 `configure` 找不到它，还需要用 `CPPFLAGS` / `LDFLAGS` 指定路径，复杂度高；
- `yum install zlib-devel`：一条命令搞定，包与系统其他组件版本一致，**推荐优先使用**。

只有当系统仓库里的 zlib 版本过低、不满足目标 Python 的最低要求时，才考虑源码编译。原文记录的是「zlib 官网 + 源码编译」这条路线，下载地址原文写的是 `http://www.zlib.net/`，**该地址是否仍然有效请以实际访问为准**。

同一套机理套到其他依赖上，就得到一张「依赖 → 扩展 → 症状」对照图：

```mermaid
flowchart TD
    subgraph 依赖包
        D1[zlib-devel]
        D2[openssl-devel]
        D3[libffi-devel]
        D4[bzip2-devel]
        D5[sqlite-devel]
        D6[readline-devel]
        D7[xz-devel]
    end
    subgraph 生成的 C 扩展
        E1[_zlib]
        E2[_ssl / _hashlib]
        E3[_ctypes]
        E4[_bz2]
        E5[_sqlite3]
        E6[readline]
        E7[_lzma]
    end
    subgraph 缺失时的症状
        S1[ZipImportError<br/>pip 无法引导]
        S2[import ssl 失败<br/>pip 联网报证书错误]
        S3[import ctypes 失败<br/>部分库安装失败]
        S4[import bz2 失败]
        S5[import sqlite3 失败]
        S6[交互式解释器无方向键历史]
        S7[import lzma 失败]
    end
    D1 --> E1 --> S1
    D2 --> E2 --> S2
    D3 --> E3 --> S3
    D4 --> E4 --> S4
    D5 --> E5 --> S5
    D6 --> E6 --> S6
    D7 --> E7 --> S7
```

图解说明：

- 三列是同一条因果链的三段：**装了 `-devel` 才有头文件 → 才有 `.so` 扩展 → 才有对应模块可用**。缺任何一段，症状都出现在最右边。
- 编译安装最大的风险是「**装成功了但是残缺的**」：`python` 能启动、`-V` 也对，只有 `import` 某个模块时才报错。所以必须用一条自检命令覆盖关键扩展。
- 对照表也解释了为什么建议一次性把 `-devel` 依赖装齐——每缺一个就要重走一遍 `distclean → configure → make`，代价远高于一次装全。

### 2.4 为什么升级后 `yum` 会失效

这是本次升级代价最大的坑。`/usr/bin/yum` 是一个 Python 脚本，首行写死了解释器路径：

```python
#!/usr/bin/python
```

CentOS 7 的 yum 是用 **Python 2** 语法写的，其中大量使用 `except SomeError, e:` 这种 Python 2 独有的语法（Python 3 要求写成 `except SomeError as e:`）。当原文执行：

```bash
mv /usr/bin/python /usr/bin/python_old
ln -s /usr/local/python3/bin/python3 /usr/bin/python
```

之后，`/usr/bin/python` 变成了 Python 3.6.1，yum 启动时就会由 Python 3 解释器去解析 Python 2 源码，于是在第一处不兼容语法处直接抛出语法错误：

```text
File "/usr/bin/yum", line 30
    except KeyboardInterrupt, e:
                            ^
SyntaxError: invalid syntax
```

**报错发生在 `line 30` 且错误类型是 `SyntaxError`（语法错误，而非运行时异常），这几乎就是「用错了 Python 版本解释脚本」的典型特征。**

```text
升级前（一切正常）
  /usr/bin/yum  首行 #!/usr/bin/python
        │
        ▼
  /usr/bin/python  =  Python 2.7.5（真实文件）
        │
        ▼
  用 Python 2 语法解析 except KeyboardInterrupt, e:
        │
        ▼
  合法 → yum 正常运行

升级后（炸了）
  /usr/bin/yum  首行 #!/usr/bin/python
        │
        ▼
  /usr/bin/python  →  /usr/local/python3/bin/python3  →  python3.6
        │
        ▼
  用 Python 3 语法解析 except KeyboardInterrupt, e:
        │
        ▼
  Python 3 中逗号形式非法 → SyntaxError（编译期就失败，脚本一行都没跑）

修复后
  /usr/bin/yum  首行 #!/usr/bin/python_old
        │
        ▼
  /usr/bin/python_old  =  Python 2.7.5（被 mv 保留的原文件）
        │
        ▼
  合法 → yum 恢复正常
```

图解说明：

- `SyntaxError` 是**编译期**错误，意味着 Python 3 解释器连脚本的第一行都没执行就退出了——这正是「版本不兼容」区别于「逻辑 bug」的判据。
- 修复的本质不是改 yum，而是**绕开被替换的 `/usr/bin/python`**，让脚本直接指向 `mv` 备份下来的原版解释器。
- 同一台机器上可能还有 `yum-config-manager`、`urlgrabber-ext-down`、`firewalld`、`tuned`、`ansible` 等脚本写死了同样的 shebang，`head -1 /usr/bin/yum*` 之类的批量检查不能省。

修复思路也很直接：把 yum 的解释器指回被备份的旧版本。原文做法是：

```bash
# vi /usr/bin/yum
#!/usr/bin/python    改成：    #!/usr/bin/python_old
# yum search
```

改完后 `yum search` 恢复正常。

### 2.5 `python -V` 的注意点

原文第一条命令是 `python -V`，用来查看当前版本。这里有个细节：

- Python 2 与 Python 3 都支持 `-V` 和 `--version`，但**只有 Python 2 的 `-V` 是大写**，Python 3 的 `-V` 同样可用（两种写法都支持），输出格式为 `Python x.y.z`；
- Python 2 的 `--version` 会把版本信息打到 **stderr**，Python 3 打到 **stdout**，在写脚本做版本判断时会有差别。

## 三、详细操作流程（还原原文全过程）

### 3.1 查看当前版本

```bash
python -V
```

典型输出（CentOS 7）：`Python 2.7.5`。这一步的目的是确认「起点」，也顺便确认 `python` 这个名字当前指向哪个文件，可配合 `which python`、`ls -l /usr/bin/python*` 一起看。

### 3.2 下载源码包

```bash
cd /home/centos/Downloads        # 进入存放目录
wget https://www.python.org/ftp/python/3.6.1/Python-3.6.1.tar.xz
```

- 官方源码包地址格式固定：`https://www.python.org/ftp/python/<版本号>/Python-<版本号>.tar.xz`；
- 建议下载后校验 `md5sum` / `sha256sum`（官方下载页会给出校验值），避免网络传输损坏或被篡改；
- 如果目标机器不能出公网，可以在本地下载后用 `scp` / `rz` 传上去。

### 3.3 解压并进入源码目录

```bash
tar xvf Python-3.6.1.tar.xz       # 解压文件
cd ./Python-3.6.1                 # 进入解压后的文件目录
```

`tar xvf` 中：`x` = extract 解压，`v` = verbose 显示过程，`f` = file 指定文件名。`.tar.xz` 需要系统有 `xz` 支持，缺失时执行 `yum install -y xz`。

### 3.4 创建安装目录并配置

```bash
mkdir /usr/local/python3                    # 创建编译安装目录
./configure --prefix=/usr/local/python3     # 配置编译安装目录
```

`configure` 会输出大量 `checking for ...`，重点看两处：

1. 是否提示 `no acceptable C compiler found`（缺 gcc）；
2. 结尾的 `The necessary bits to build these optional modules were not found:` 列表，列出的模块就是被跳过的功能。

原文在这一步之后就已经埋下了隐患：环境里没有 `zlib-devel`。

### 3.5 编译安装（首次，失败）

```bash
make && make install
```

`&&` 表示前一条成功才执行后一条。`make` 阶段通常耗时几分钟；`make install` 阶段在把标准库打包、安装、引导 pip 的过程中触发了 zlib 缺失的问题：

```text
zipimport.ZipImportError: can't decompress data; zlib not available
```

此时安装**中断**，新 Python 尚未完全就绪。

### 3.6 修复 zlib

原文的路线（源码编译 zlib）：

```bash
# 1. 下载源码：http://www.zlib.net/
cd /home/centos/Downloads/
tar zxvf zlib-1.2.11.tar.gz
cd zlib-1.2.11
./configure
make && make install
```

说明：

- zlib 的默认 `--prefix` 是 `/usr/local`，安装后头文件在 `/usr/local/include/zlib.h`，库在 `/usr/local/lib`；
- 如果后续 Python 的 `configure` 仍然找不到它，可以显式指定搜索路径：

```bash
CPPFLAGS="-I/usr/local/include" LDFLAGS="-L/usr/local/lib" ./configure --prefix=/usr/local/python3
```

更推荐的做法（CentOS）：

```bash
yum install -y zlib zlib-devel
```

### 3.7 重新编译安装 Python

原文：

```bash
cd /home/centos/Downloads/Python-3.6.1
./configure -- prefix=/usr/local/python3
make && make install
```

> **注意这条命令里的笔误**：`-- prefix=/usr/local/python3` 中 `--` 与 `prefix` 之间**多了一个空格**。这会让 `configure` 把 `prefix` 当成一个独立的位置参数而不是选项，实际安装位置回落到默认的 `/usr/local`（即装成 `/usr/local/bin/python3`），与后面 `ln -s /usr/local/python3/bin/python3` 的路径不一致。正确写法是 `--prefix=/usr/local/python3`（中间无空格）。这是从原始笔记中保留下来的一处真实故障隐患，务必在实操时纠正。

重新编译前**建议先清理**上一次的配置与产物，避免残留影响：

```bash
make distclean      # 清理 configure 产物与已编译对象
./configure --prefix=/usr/local/python3
make && make install
```

如果只是补装了 `-devel` 包而没有改 `--prefix`，理论上也可以只重跑 `make && make install`，但 `make distclean` 后重配更稳妥，尤其在 `configure` 缓存了「找不到 zlib」结论的情况下。

### 3.8 备份旧 Python 并建立软链接

```bash
mv /usr/bin/python /usr/bin/python_old              # 备份旧的python
ln -s /usr/local/python3/bin/python3 /usr/bin/python  # 把新的 python3 链接到 python
```

两步的含义：

- `mv`：把系统原版 `python` 改名为 `python_old`。**这是可回滚的关键**，出问题可以随时改回去；
- `ln -s`：创建符号链接，让 `/usr/bin/python` 指向新装的 Python 3.6.1。

注意原文链接的是 `bin/python3`（无版本号），而不是 `bin/python3.6`。`make install` 会同时创建 `python3`、`python3.6` 以及不带版本的软链接，指向 `python3` 更通用。

### 3.9 验证新版本

```bash
python
```

原文记录的输出：

```text
Python 3.6.1 (default, May 30 2017, 18:13:28)
```

直接敲 `python` 进入交互式解释器，退出可输入 `exit()` 或按 `Ctrl+D`。括号里的 `default` 表示这是自编译版本，`May 30 2017, 18:13:28` 是编译时间戳，可用于确认这确实是新装的那一份。

更简洁的验证方式：

```bash
python -V                 # Python 3.6.1
which python              # /usr/bin/python
ls -l /usr/bin/python     # python -> /usr/local/python3/bin/python3
```

### 3.10 修复 yum

```bash
yum search        # 安装完后导致 yum 不可用
```

报错：

```text
File "/usr/bin/yum", line 30
    except KeyboardInterrupt, e:
                            ^
SyntaxError: invalid syntax
```

修复：

```bash
vi /usr/bin/yum
# 首行 #!/usr/bin/python  改成  #!/usr/bin/python_old
yum search
```

`vi` 中修改首行的操作方式：按 `i` 进入插入模式，把 `#!/usr/bin/python` 改成 `#!/usr/bin/python_old`，按 `Esc` 退出插入模式，输入 `:wq` 保存并退出。

需要一并检查的同类脚本（视系统而定）：

```bash
head -1 /usr/bin/yum*
head -1 /usr/bin/yum-config-manager 2>/dev/null
head -1 /usr/libexec/urlgrabber-ext-down 2>/dev/null
```

凡是以 `#!/usr/bin/python` 开头、且是 Python 2 语法的系统脚本，都要改成 `#!/usr/bin/python_old`。

## 四、典型示例

### 4.1 用「备份 + 链接 + 改 shebang」的最小闭环

```bash
# 0. 起点确认
python -V                         # Python 2.7.5

# 1. 装依赖（比原文更完整，避免走 zlib 源码编译的弯路）
yum install -y gcc gcc-c++ make zlib zlib-devel openssl openssl-devel \
               bzip2 bzip2-devel libffi-devel readline-devel sqlite-devel xz

# 2. 编译安装
cd /home/centos/Downloads
wget https://www.python.org/ftp/python/3.6.1/Python-3.6.1.tar.xz
tar xvf Python-3.6.1.tar.xz
cd ./Python-3.6.1
mkdir -p /usr/local/python3
./configure --prefix=/usr/local/python3
make && make install

# 3. 切换
mv /usr/bin/python /usr/bin/python_old
ln -s /usr/local/python3/bin/python3 /usr/bin/python
python -V                         # Python 3.6.1

# 4. 修复 yum
sed -i '1s|#!/usr/bin/python|#!/usr/bin/python_old|' /usr/bin/yum
yum search                        # 恢复正常
```

输出说明：

- 装完依赖后重新 `configure`，末尾不应再出现关于 `_zlib` 的缺失提示；
- `make install` 不再抛 `ZipImportError`，说明 zlib 生效；
- `python -V` 显示 3.6.1，证明软链接切换成功；
- `sed -i '1s|...|...|'` 只替换第一行（shebang），比手工 `vi` 更适合批量与自动化；`1s` 表示只对第 1 行做替换，避免误伤脚本正文。

### 4.2 彻底回滚

```bash
rm -f /usr/bin/python              # 删除软链接（不影响 /usr/local/python3）
mv /usr/bin/python_old /usr/bin/python
python -V                         # 回到 Python 2.7.5
```

如果已经改过 `/usr/bin/yum` 的 shebang，回滚后建议改回 `#!/usr/bin/python`，保持系统一致性。

整个升级过程其实是一台「可回滚性逐渐降低」的状态机：

```mermaid
stateDiagram-v2
    [*] --> S0: 起点 /usr/bin/python = Python 2.7.5
    S0 --> S1: 装依赖 / 编译安装到 /usr/local/python3
    S1 --> S1: 反复 configure+make（可无限重来）
    S1 --> S2: make install 成功
    S2 --> S3: mv 备份旧 python
    S3 --> S4: ln -s 切到新版本
    S4 --> S5: 改 yum 等脚本的 shebang

    note right of S1
        完全可重来
        删掉 /usr/local/python3 即可
    end note
    note right of S3
        可回滚点：python_old 还在
        rm 链接 + mv 改回即可
    end note
    note right of S5
        回滚要同步把 shebang
        改回 #!/usr/bin/python
    end note

    S5 --> S4: 继续排错
    S4 --> S3: 失败回退
    S3 --> S0: rm -f 链接 + mv 还原
    S5 --> S0: 完整回滚（含 shebang）
    S0 --> [*]
```

图解说明：

- 越往后走，回滚要撤销的东西越多：早期只需删目录，中期要还原 `mv` 与软链接，后期还要把改过的 shebang 一个个改回去。
- **`mv` 备份是整套方案里唯一的退路**，所以它必须发生在 `ln -s` 之前，且 `python_old` 在确认稳定前绝不能删。
- 真正安全的做法是根本不走这条状态机：把新版本留在 `/usr/local/bin` 并用带版本号的名字调用（见 4.3），系统 Python 全程不动。

### 4.3 不影响系统的做法

```bash
# 只把新版本放进 /usr/local/bin，通过 python3.6 显式调用
ln -sf /usr/local/python3/bin/python3.6 /usr/local/bin/python3.6
python3.6 -V
yum search                        # 完全不受影响
```

`/usr/local/bin` 在多数发行版的 `PATH` 中排在 `/usr/bin` 之前，但**只要不新建名为 `python` 的链接**，系统工具就仍然使用 `/usr/bin/python`，从根上避免 yum 失效问题。

## 五、常见问题与注意事项

先给一棵「按报错找根因」的决策树：

```mermaid
flowchart TD
    A[升级过程中遇到问题] --> B{报错出现在哪个阶段?}
    B -->|configure 阶段| C{报什么?}
    C -->|no acceptable C compiler| C1[缺 gcc/gcc-c++]
    C -->|necessary bits not found 列表| C2[对应 -devel 包缺失<br/>先记下模块名再补装]
    B -->|make 阶段| D[编译失败<br/>看第一条 error<br/>通常是缺头文件]
    B -->|make install 阶段| E{ZipImportError?}
    E -->|是| E1[缺 zlib-devel<br/>补装后 distclean 重配]
    E -->|否| E2[看 pip 是否引导成功<br/>缺 ssl 也会导致失败]
    B -->|切换软链接后| F{什么现象?}
    F -->|python: No such file or directory| F1[软链接悬空<br/>ls -l 核对箭头与 --prefix]
    F -->|yum 报 SyntaxError| F2[改 /usr/bin/yum 首行<br/>指向 python_old]
    F -->|No module named yum| F3[python_old 不是原版<br/>或存在其他 Python 2 残留]
    F -->|其他系统工具报错| F4[逐个检查 shebang]
    B -->|python 版本不对| G{ls -l /usr/bin/python 指向哪?}
    G -->|指向 python_old| G1[ln -s 没生效或被覆盖]
    G -->|指向 /usr/local 下| G2[确认 --prefix 与链接路径一致]
```

图解说明：

- **按阶段切分**是排查源码安装问题最快的方式：configure 阶段的问题看探测结论，make 阶段看第一条 error，install 阶段基本就是 zlib/ssl。
- 「软链接悬空」与「版本不对」这两类最隐蔽——命令都执行成功了，报错却指向别处，必须靠 `ls -l` 把指针链追到底。
- `No module named yum` 说明解释器换了但模块路径没跟上，通常是 `python_old` 并非当初被 `mv` 走的那个原件，或者系统里还有另一份 Python 2 在抢路径。



1. **`zipimport.ZipImportError: can't decompress data; zlib not available`**。缺 `zlib-devel`。补装后需 `make distclean` → 重新 `configure` → `make && make install`。
2. **`configure` 报 `-- prefix` 无效或安装位置不对**。原文中的空格笔误，务必写成 `--prefix=`。
3. **`yum` 报 `SyntaxError: invalid syntax` 且指向 `except XXX, e:`**。这是 Python 2 脚本被 Python 3 解释器解析，改 shebang 指向 `python_old` 即可。
4. **yum 修复后仍报错 `No module named yum`**。说明旧 Python 的 `site-packages` 里有 yum 依赖的模块（如 `rpm` 相关），而改回的解释器不是原装那个；确认 `python_old` 就是被 `mv` 备份的原文件，且系统没有其他 Python 2 残留。
5. **只装 `zlib` 不装 `zlib-devel`**。运行时库和开发头文件是两个包，编译需要后者。
6. **软链接悬空**。`ln -s` 的源路径写错（例如 `--prefix` 与链接路径不一致）会导致 `python: No such file or directory`。用 `ls -l` 核对箭头指向。
7. **`mv` 之后系统工具大面积报错**。除 yum 外，Ansible、`firewalld`、`tuned` 等也可能受影响，逐个检查 shebang。
8. **Python 3.6.1 已停止维护**。本笔记中的版本号仅用于还原历史过程；新环境请选仍在维护的版本，**具体版本支持周期以 python.org 公告为准**。
9. **编译耗时与资源**。可加 `make -j$(nproc)` 并行编译；`--enable-optimizations` 会启用 PGO，编译时间显著变长但运行性能略有提升，是否使用视场景而定。
10. **不要在生产机上直接操作 `/usr/bin/python`**。优先用非侵入式方案（`/usr/local/bin` + 显式版本名、`alternatives`、pyenv、容器镜像），把系统 Python 留在原位。
11. **权限**。`make install`、`mv`、`ln -s`、修改 `/usr/bin/yum` 都需要 root。
12. **下载来源**。源码包只从 python.org 官方 FTP 获取；第三方镜像或网盘来源存在被篡改风险，下载后建议校验哈希。

## 六、小结

- 源码升级三段式：`./configure --prefix=...` → `make` → `make install`；`--prefix` 决定安装位置，不覆盖系统目录。
- `zipimport.ZipImportError ... zlib not available` 的根因是编译期缺少 `zlib-devel`，导致 `_zlib` 扩展未生成；补装后需**重新 configure 并重新编译**，而不是只重跑 `make install`。
- 修复 zlib 的两条路：源码编译（原文做法，复杂）或 `yum install -y zlib-devel`（推荐）。
- `mv /usr/bin/python /usr/bin/python_old` + `ln -s` 是「替换系统 Python」的经典做法，`mv` 保证了可回滚，但会连带影响系统工具。
- yum 失效的本质是 **Python 2 脚本被 Python 3 解释器解析**，报 `SyntaxError`；把 `/usr/bin/yum` 首行 shebang 改为 `#!/usr/bin/python_old` 即可恢复。
- 原文中的 `-- prefix`（带空格）是笔误，必须写成 `--prefix`。
- 稳妥原则：优先非侵入式安装，系统 Python 能不动就不动；所有版本与包名**以具体版本为准**。

## 相关笔记

- [python 发送钉钉消息](python-send-dingtalk-message.md)
- [python-linux 环境升级-2](python-linux-upgrade-2.md)
- [python-linux 环境配置](python-linux-setup.md)
- [python-windows 环境配置](python-windows-setup.md)
