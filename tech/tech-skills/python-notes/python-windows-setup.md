---
title: Python<Windows 环境配置>
notebook: 专业技能
section: Python
source: OneNote 本地全文索引导出
---

# Python<Windows 环境配置>

> **一句话**：Windows 上配 Python 环境本质上只解决两个查找问题——**操作系统如何找到解释器（靠 PATH）**与**解释器如何找到第三方库（靠 site-packages）**；把主目录和 `Scripts` 目录写进 PATH、重开终端、再用 `where python` / `python --version` 验证，剩下的多版本与依赖隔离交给 `py` 启动器和 venv。

## 背景：为什么需要专门配置 Windows 下的 Python 环境

Python 是一门解释型的高级编程语言，官方原生支持的"一等公民"平台是 Linux 和 macOS。在 Windows 上使用 Python，本质上是把解释器（python.exe）、标准库（Lib 目录）和包管理工具（pip 及其所在的 Scripts 目录）安装到本地磁盘，然后通过 Windows 的 **PATH 环境变量** 把它们暴露出来，使得在任何目录下打开命令行都能直接调用 `python` 和 `pip`。

理解这一点后再看配置工作就会非常清晰：所谓"环境配置"，配置的就是"操作系统如何找到解释器"以及"解释器如何找到第三方库"这两个查找问题。前者靠 PATH 环境变量解决，后者靠 Python 自身的库搜索机制（site 模块、sys.path）解决。一次完整的 Windows 环境配置通常包含三步：**下载安装 → 配置环境变量 → 验证与调优**。下面按这个顺序展开。

```mermaid
flowchart TD
    A[下载安装] --> A1{选哪种安装包?}
    A1 -->|executable installer| A2[离线完整包<br/>推荐，双击即装]
    A1 -->|web-based installer| A3[小引导包<br/>安装时联网拉组件]
    A1 -->|embeddable zip| A4[解压即用<br/>无 pip、不写注册表]
    A2 --> B[配置环境变量]
    A3 --> B
    A4 --> B1[需手工改 ._pth 启用 site<br/>再用 get-pip.py 装 pip]
    B1 --> B
    B --> B2[PATH 追加两条:<br/>D:\Python37\ 与 D:\Python37\Scripts\]
    B2 --> C[验证与调优]
    C --> C1[新开终端<br/>旧窗口不刷新环境变量]
    C1 --> C2[where python / where pip<br/>python --version / pip --version]
    C2 --> D{结果正常?}
    D -->|是| E[多版本用 py 启动器<br/>依赖用 venv 隔离]
    D -->|否| F[按第六节常见问题排查]
    F --> C1
```

图解说明：

- 三步是严格串行的，但**验证必须在全新终端里做**——已经打开的 cmd/PowerShell 不会感知环境变量的变更，这是「明明配好了却不生效」的头号原因。
- 三种安装包最终产物一致，差别只在获取方式：`executable` 最省心，`web-based` 依赖网络，`embeddable` 需要自己补 pip 和 site 机制。
- 最后一步的两个支线（py 启动器、venv）不是可选项而是必需项：多版本共存与依赖隔离是迟早会撞上的问题。

## 一、下载安装

Python 安装包下载地址：

https://www.python.org/downloads/windows/

进入该页面后可以看到，同一个 Python 版本下往往挂着多个不同形式的安装文件，其中最常见的有三种：

- **web-based installer（基于网络连接的安装程序）**：体积非常小（通常只有几百 KB 到几 MB），它本身只是一个"引导程序"（stub），运行时才联网下载真正要安装的组件。优点是下载安装包快，适合网络环境好、想节省下载时间的用户；缺点是安装过程完全依赖网络，网络不通或网速差时安装会失败或非常慢。
- **executable installer（可执行安装程序）**：完整的离线安装程序，所有组件都打包在安装包内，双击即可完成安装，不依赖网络。这是绝大多数 Windows 用户的首选方式，也是本文推荐的下载形式。
- **embeddable zip file（可嵌入压缩文件）**：免安装的压缩包，解压即用。它主要面向"把 Python 解释器嵌入到自己的应用程序中随软件一起分发"的场景，体积最小、最精简，默认不带 pip，不写注册表，也不自动配置任何环境变量，一般不作为日常开发环境使用。用它需要额外手工补齐 pip 等工具链，对新手不友好。

三种后缀文件最终效果一致，下载安装方式不一样。换句话说，无论选哪一种，最终得到的都是一套可用的 Python 解释器和标准库，区别只在于获取和落盘的方式：web-based 走"小包+在线拉取"，executable 走"大包离线装"，embeddable 走"解压即用"。

安装时（以 executable installer 为例）有几个关键选项需要注意：

1. 首个界面上的 **"Add Python 3.x to PATH"** 复选框：勾选后安装程序会自动把 Python 主目录和 Scripts 目录追加到用户 PATH 中，可以省去下文手工配置环境变量的步骤。默认不勾选，建议勾选。
2. **Install launcher for all users (py.exe)**：安装 Python 启动器，用于多版本共存场景，详见第三节。
3. **Customize installation**：可自定义勾选 pip、tcl/tk and IDLE、py launcher 等组件，并在 Advanced Options 中选择安装位置（例如改成 `D:\Python37`）、选择是否为所有用户安装。不同版本的安装界面选项名称略有差异，以安装界面实际显示为准。
4. **安装路径**：默认安装在用户 AppData 目录（仅当前用户）或 Program Files（所有用户）。选择"所有用户 + Program Files"会带来权限问题：pip 全局安装第三方包、某些工具写入 site-packages 时需要管理员权限。选择自定义到用户可写的目录（如 `D:\Python37`）可以规避大量权限麻烦，也是本文示例采用 `D:\Python37` 的原因。

对于 embeddable zip file，解压到某个目录（例如 `D:\Python37`）后即可直接运行其中的 python.exe。如果需要 pip，要先编辑包内的 `._pth` 文件（如 `python37._pth`，按具体版本命名），把其中 `#import site` 一行的注释去掉以启用 site 相关机制，再配合官方的 get-pip.py 脚本安装 pip。具体步骤随版本有变化，以官方文档为准。

安装完成后，可以大致了解一下安装目录的结构，这有助于理解环境变量的作用：

- 主目录（如 `D:\Python37`）下有 `python.exe`（解释器）、`pythonw.exe`（无控制台窗口的版本，供 GUI 程序用）、`Scripts`（工具目录）、`Lib`（标准库与 site-packages）、`DLLs` 等；
- `Scripts` 目录下有 `pip.exe` 及其他第三方包提供的命令行工具；
- `Lib\site-packages` 是 pip 安装第三方包的默认落点。

把目录结构和「哪两条要进 PATH」画在一起：

```text
D:\Python37\                          ← ① 必须进 PATH（提供 python.exe）
├── python.exe        解释器（带控制台窗口）
├── pythonw.exe       解释器（无控制台，供 GUI 程序）
├── python3.dll / *.dll  运行时库
├── DLLs\             第三方 C 扩展的 .pyd
├── Lib\              标准库
│   ├── os.py, json\ ...
│   └── site-packages\   ← pip install 的落点（第三方包都在这）
├── Scripts\          ← ② 必须进 PATH（提供 pip.exe 等命令行工具）
│   ├── pip.exe
│   ├── pip3.exe
│   └── <第三方包提供的命令，如 flask.exe>
└── include\          头文件（编译 C 扩展时用）

PATH 里为什么要两条：
  D:\Python37\Scripts\   →  敲 pip 能找到 pip.exe
  D:\Python37\           →  敲 python 能找到 python.exe
  只配一条的后果：
    只配主目录  →  pip 报「不是内部或外部命令」
    只配 Scripts →  python 报「不是内部或外部命令」
```

图解说明：

- `Scripts` 是 Windows 版特有的目录（Linux 上对应的是 `bin`），它存放 pip 以及第三方包注册的命令行入口，**必须单独加进 PATH**。
- `site-packages` 决定「包装到哪」，`PATH` 决定「命令从哪来」，两条查找主线在目录结构上正好对应 `Lib\site-packages` 与 `Scripts`。
- 交互式运行时若发现方向键/历史失效、`import` 某些标准库失败，问题往往出在 `DLLs` 或 `Lib` 目录被误删——所以安装后不要随意移动安装目录。

## 二、环境变量配置

### 2.1 原理

Windows 命令行执行 `python` 时，会按 **PATH 环境变量中目录的排列顺序** 逐个查找名为 python.exe 的可执行文件，找到第一个就执行。因此把 Python 安装目录写进 PATH，是"在任意位置都能直接敲 python"的前提；如果 PATH 里同时有多个 Python 目录，排在前面的会优先命中。这就是多版本共存时"版本打架"问题的根源，也是后文 py 启动器存在的意义。

环境变量分两级：**用户变量**只对当前登录用户生效，**系统变量**对所有用户生效。个人开发机配置在用户变量即可，权限要求低、影响范围小；服务器或多人共用的机器才考虑系统变量。

```mermaid
flowchart LR
    A[在 cmd 敲 python] --> B[shell 读 PATH<br/>按目录顺序逐个查找]
    B --> C{当前目录有 python.exe?}
    C -->|有| H[命中执行]
    C -->|无| D[PATH 第 1 项]
    D --> D1{有?}
    D1 -->|有| H
    D1 -->|无| E[PATH 第 2 项]
    E --> E1{有?}
    E1 -->|有| H
    E1 -->|无| F[...继续往后]
    F --> G{全部找完?}
    G -->|都没有| X[报错: python 不是内部或外部命令]
    H --> I[where python 列出全部候选<br/>第一行 = 实际命中]
```

图解说明：

- 查找是**顺序敏感、命中即停**的，所以「装了 A 版本却跑成 B 版本」几乎总是 PATH 里有多个 Python 目录且顺序不符合预期。
- `where python` 是 Windows 上定位这类问题的首选命令：它按 PATH 顺序列出所有 `python.exe`，**第一行才是真正生效的那个**。
- 「不是内部或外部命令」与「弹 Microsoft Store」是两种不同的失败：前者说明 PATH 里根本没找到，后者说明找到了系统自带的应用执行别名 stub。

### 2.2 需要添加的路径

对本文示例的安装位置 `D:\Python37`，PATH 中需要追加两条目录：

```
path
D:\Python37\Scripts\;D:\Python37\;
```

说明：

- `D:\Python37\` 是解释器和标准库所在的主目录，提供 `python.exe`；
- `D:\Python37\Scripts\` 是 pip 等第三方命令行工具所在目录，配置它之后才能在任意位置直接敲 `pip`；
- 两条目录在 Windows 中用英文分号 `;` 拼接成一个 PATH 值（Windows 10 起编辑器会按行展示，视觉上像多行，存储上仍以分号分隔）。顺序上无强制要求，但若机器上有多个 Python，把希望默认命中的那组放在前面。

### 2.3 图形界面配置方法

1. 在"此电脑"上右键 → 属性 → 高级系统设置 → 环境变量；
2. 在"用户变量"（仅当前用户生效）或"系统变量"（对所有用户生效）中找到 `Path`，点击编辑；
3. Windows 10/11 的编辑器是逐行列表，点"新建"分别加入 `D:\Python37\Scripts\` 和 `D:\Python37\`；
4. Windows 7 及更早版本是分号拼接的字符串，直接在原值末尾追加 `;D:\Python37\Scripts\;D:\Python37\;`。注意原值末尾可能没有分号，要先补一个分号再拼接，避免两个目录粘连成一个无效路径——这是老系统配环境变量最常见的翻车点；
5. 一路"确定"保存。**已经打开的命令行窗口不会自动刷新环境变量，必须新开一个窗口配置才生效**；资源管理器、IDE 等由 explorer 派生的进程同样要重启才能拿到新变量，这是"明明配好了却还是不生效"的最常见原因。

### 2.4 命令行配置方法

也可以用 `setx` 永久写入用户级 PATH：

```bash
setx PATH "%PATH%;D:\Python37\Scripts\;D:\Python37\;"
```

注意事项：

- `setx` 写入的是**注册表中的持久值**，对当前窗口不生效，需要重开窗口；
- `setx` 有一个著名的限制：写入内容过长时会被截断（约 1024 字符），并且它直接**覆盖**整个变量。PATH 通常已经很长，用 `setx` 改 PATH 有丢失既有条目的风险，操作前应先用 `echo %PATH%` 把现值完整备份；
- 更稳妥的做法是用 PowerShell 读取-拼接-写回：

```powershell
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";D:\Python37\Scripts\;D:\Python37\", "User")
```

最后一个参数指明写入用户级（"User"）还是系统级（"Machine"，需管理员权限）。同样，写回后要新开终端才能生效。

`setx` 的风险可以用一句话概括——**它是覆盖而不是追加**：

```text
当前 PATH（假设已有 900 字符）
  C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;...;D:\Tools\bin

执行 setx PATH "%PATH%;D:\Python37\Scripts\;D:\Python37\;"
        │
        ├─ 读取 %PATH%（当前窗口的值）
        ├─ 拼接新条目 → 总长超过 1024 字符
        └─ 写入注册表时被截断 ✗
              │
              ▼
        注册表里的 PATH 变成残缺的一段
        → 之前靠 PATH 找到的工具全部失效
        → 且原值已被覆盖，难以恢复

安全做法
  1. 先备份：  echo %PATH% > path_backup.txt
  2. 优先用图形界面编辑（逐行列表，不会截断）
  3. 或用 PowerShell 读-拼-写回：
     [Environment]::SetEnvironmentVariable("Path", $env:Path + ";...", "User")
  4. 无论哪种，写完必须新开终端才生效
```

图解说明：

- `setx` 的两个坑是**覆盖写**与**长度截断**，两者叠加可能让一整台机器的工具链瞬间失效，因此操作前备份 PATH 是硬性要求。
- PowerShell 的写法之所以更安全，是因为它读的是进程内的 `$env:Path`，拼接后整体写回，不经过 `setx` 的长度限制。
- 「配置完必须新开终端」这条在图形界面、`setx`、PowerShell 三种方式下都成立——它们写的都是持久值，当前窗口的环境变量不会被刷新。

### 2.5 验证

新开一个 cmd 或 PowerShell 窗口，依次执行：

```bash
where python
where pip
python --version
pip --version
```

`where python` 用于确认命令解析到的是 `D:\Python37\python.exe` 而不是其他位置的同名程序（如果输出多行，说明 PATH 里有多处 python，第一行是实际命中的）；后两条分别输出解释器版本和 pip 版本及其绑定的解释器路径。四条命令都有正常输出且指向同一套目录，说明环境变量配置成功。

## 三、多版本共存与 py 启动器

实际工作中经常需要在一台机器上并存多个 Python 版本（老项目要 3.7，新项目要 3.12）。Windows 版安装包默认会安装 **Python Launcher for Windows**（即 `py.exe`，位于系统目录），专门用来管理这种情况：

```bash
py -0             # 列出本机已安装的所有 Python 版本（带星号的是默认版本）
py -3.7 demo.py   # 用指定版本运行脚本
py -3 demo.py     # 用默认的 Python 3 运行脚本
py -3.7 -m pip install 包名   # 给指定版本的解释器装包
```

它还能识别脚本首行的 shebang 风格注释（如 `#! python3`）来选择解释器。推荐的习惯是：PATH 里可以只保留一个"顺手敲命令"的版本，其余版本靠 `py -版本号` 精确调用，避免目录顺序互相覆盖。

```text
不用 py 启动器（靠 PATH 顺序，脆弱）
  PATH = D:\Python37;  D:\Python312;  C:\Windows\System32; ...
           │
           ├─ 敲 python        → 命中 Python 3.7（排第一）
           ├─ 敲 pip           → 命中 3.7 的 pip
           └─ 想用 3.12         → 必须写全路径，或手工调 PATH 顺序
                                一旦有人改了顺序，全盘错乱

用 py 启动器（靠注册表，精确）
  py.exe 位于系统目录，读取注册表里登记的所有 Python 安装
        │
        ├─ py -0            列出全部版本（带 * 的是默认）
        │                     -3.7-32
        │                     -3.12-64  *
        ├─ py -3.7 demo.py  精确用 3.7 跑
        ├─ py -3 demo.py    用「最新的 Python 3」跑
        ├─ py -3.7 -m pip install X   给 3.7 装包
        └─ 脚本首行 #! python3.7       py 读 shebang 自动选版本

  PATH 里只留一个"顺手"的版本即可
  其余版本完全不受 PATH 顺序影响
```

图解说明：

- `py.exe` 与 PATH 是**两套互不相干的解析机制**：`py` 查注册表，`python` 查 PATH。用 `py -版本号` 就绕开了「谁排在前面」这个不确定因素。
- 多版本下最容易出的错是「**用 3.12 的 pip 装了包，却用 3.7 的 python 去 import**」，所以装包也应写成 `py -3.7 -m pip install ...`，让 pip 与解释器绑定到同一个版本。
- `py -0` 是排查多版本现状的第一条命令：它告诉你机器上到底装了几套 Python、哪套是默认。

如果不使用 py 启动器，也可以把多个版本目录都放进 PATH 靠顺序控制，或写全路径调用，但这容易互相覆盖、解析到意料之外的版本——这正是"明明装了 A 版本，敲 python 却运行 B 版本"的常见原因，可以用 `where python` 排查 PATH 中到底有几处 python.exe、谁排在前面，再调整 PATH 中条目的上下顺序。

此外，Windows 10/11 系统自带"应用执行别名"，其中有两个指向 Microsoft Store 的 `python.exe` / `python3.exe` 重定向程序。如果 PATH 没配好，在 cmd 里敲 `python` 可能不报错而是弹出应用商店，让新手一头雾水。可在"设置 → 应用 → 高级应用设置 → 应用执行别名"中把这两个别名关掉。

## 四、pip 使用与国内镜像

pip 是 Python 官方的包管理器，用于从 PyPI（Python Package Index）安装第三方库。常用命令：

```bash
python -m pip --version                    # 查看 pip 版本（推荐写法，见下）
pip install requests                       # 安装最新版
pip install requests==2.31.0               # 安装指定版本
pip install "requests>=2.20,<3.0"          # 安装满足版本区间的包
pip install -U requests                    # 升级到最新版
pip uninstall requests                     # 卸载
pip list                                   # 列出已安装的包
pip show requests                          # 查看某个包的详细信息（版本、依赖、位置）
pip freeze > requirements.txt              # 导出依赖清单
pip install -r requirements.txt            # 按清单安装依赖
```

推荐使用 `python -m pip ...` 的形式而不是直接敲 `pip`：前者保证 pip 一定服务于当前这个 python 解释器，可以避免"装了包却 import 不到"（包被装进了另一个解释器）的问题。多版本共存时也可以用 `py -3.7 -m pip install 包名` 精确指定。

国内访问 PyPI 官方源较慢时，可以临时用 `-i` 参数指定国内镜像，例如清华源：

```bash
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple requests
```

也可以配置为全局默认源：

```bash
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

配置会写入用户目录下的 pip.ini（Windows）。国内镜像站除清华外还有阿里云、中科大等多家，可用地址以其当前公告为准，不必拘泥于本文示例。临时反悔想用官方源时加 `-i https://pypi.org/simple` 覆盖即可。

## 五、虚拟环境（venv）

不同项目可能依赖同一个库的不同版本，全部装进全局环境会互相冲突，也难以把项目的依赖清单交付给别人。Python 3.3 起标准库内置了 `venv` 模块，可以为每个项目创建独立、隔离的运行环境：

```bash
python -m venv D:\projects\demo\venv       # 在项目目录下创建虚拟环境
D:\projects\demo\venv\Scripts\activate.bat # cmd 下激活
# PowerShell 下为：venv\Scripts\Activate.ps1
```

激活成功后命令行提示符前会出现 `(venv)` 标记，此时 `python`、`pip` 都指向虚拟环境内部，安装的包只影响该环境；`deactivate` 退出。venv 的工作原理并不神秘：它在环境目录里放了一套指向真实解释器的启动脚本和一个独立的 site-packages，激活脚本把环境目录临时排到 PATH 最前面，从而"劫持" python 和 pip 的解析结果。

```mermaid
flowchart TD
    A[python -m venv D:\projects\demo\venv] --> B[创建环境目录]
    B --> B1[venv\Scripts\python.exe<br/>指向真实解释器]
    B --> B2[venv\Scripts\pip.exe<br/>本环境专用 pip]
    B --> B3[venv\Lib\site-packages<br/>本项目专属包目录]
    B --> B4[venv\Scripts\activate.bat / Activate.ps1]
    B1 --> C[执行激活脚本]
    B2 --> C
    B3 --> C
    B4 --> C
    C --> D[把 venv\Scripts 插到<br/>PATH 最前面]
    D --> E[提示符出现 venv 标记]
    E --> F[python → venv 里的解释器]
    E --> G[pip install → 写进 venv\Lib\site-packages]
    F --> H[全局环境完全不受影响]
    G --> H
    H --> I[deactivate<br/>还原 PATH]
```

图解说明：

- venv 的隔离靠的是 **PATH 劫持**而不是复制解释器：`venv\Scripts` 排到最前，`python`/`pip` 的解析结果就整体切换了。
- 因为是 PATH 层面的机制，**每个终端窗口都要单独激活**；在 IDE 里则是通过选择解释器路径达到同样效果。
- `deactivate` 只是把 PATH 还原，不删除任何已装的包——重新激活即可回到原状态。

venv 之外还有 virtualenv、conda 等工具，团队按需选择即可；但"一项目一环境、依赖入 requirements.txt 管理、环境目录不进版本库"是通用实践。

PowerShell 激活脚本如遇执行策略报错，应按所在组织的安全策略处理（可仅对当前用户放宽到 RemoteSigned），不要图省事直接把执行策略放开到 Unrestricted。

## 六、常见问题与注意事项

按症状定位根因：

```mermaid
flowchart TD
    A[Windows 上 Python 异常] --> B{什么现象?}
    B -->|python 不是内部或外部命令| C[where python 有输出吗?]
    C -->|没有| C1[PATH 里确实没配<br/>回到 2.3 重新配置]
    C -->|有| C2[配了但没生效<br/>多半是没重开终端]
    B -->|敲 python 弹出 Microsoft Store| D[系统应用执行别名 stub]
    D --> D1[设置 → 应用 → 高级应用设置<br/>→ 应用执行别名，关掉两个 python]
    B -->|pip 装的包 import 不到| E[多版本：pip 与 python 不是同一个]
    E --> E1[改用 python -m pip install<br/>并核对 IDE 选的解释器]
    B -->|pip 报不是内部或外部命令| F[只配了主目录<br/>漏了 Scripts]
    F --> F1[补 D:\Python37\Scripts\]
    B -->|全局安装权限不足| G[装在 Program Files 下]
    G --> G1[改装到用户可写目录<br/>或一律用 venv]
    B -->|移动过安装目录后报错| H[注册表与 py 记录的路径失效]
    H --> H1[修正 PATH 或重装<br/>不要直接剪切文件夹]
    B -->|中文/空格路径下工具报错| I[个别老工具链不兼容]
    I --> I1[项目路径改用全英文无空格]
```

图解说明：

- 前两条（命令找不到、弹商店）都指向「PATH 没配好或被系统 stub 抢先」，`where python` 一条命令就能区分。
- 「装了却 import 不到」在 Windows 上几乎总是多版本问题，`python -m pip` 是最有效的规避手段，因为它强制 pip 服务于当前解释器。
- 权限类问题的最优解不是提权，而是**换安装位置或改用 venv**，从根上避免写 `Program Files`。



1. **提示"python 不是内部或外部命令"**：PATH 未配置或配置后没有重开窗口；用 `where python` 定位问题。若 `where` 也找不到，说明 PATH 里确实没有相关目录，回到 2.3 重新配置。
2. **敲 python 弹出 Microsoft Store**：系统"应用执行别名"中的商店重定向 stub 在起作用，按第三节方法关闭别名并检查 PATH。
3. **pip 装的包 import 不到**：本机存在多个 Python，pip 绑定的解释器与运行代码的解释器不是同一个；改用 `python -m pip install 包名`，并检查 IDE 里选择的解释器是否是预期的那个。
4. **全局安装需要管理员权限**：安装时若勾选 "for all users"，默认装到 `C:\Program Files\` 下，pip 全局安装可能因权限失败。可自定义安装到用户可写目录（如 `D:\Python37`），或一律使用虚拟环境，避免污染全局。
5. **安装后移动了 Python 目录**：注册表、py 启动器记录的路径会失效，需要修正 PATH 或重装，不要直接剪切文件夹了事。
6. **中文路径问题**：把项目放在含中文或空格的路径下，个别老工具链会出问题，习惯上项目路径用全英文、不含空格。
7. **版本时效性**：本文目录示例沿用 Python 3.7 时代的命名（`D:\Python37`）。Python 3.7 已于 2023 年 6 月停止官方支持，不同小版本的安装界面选项、embeddable 包内容均有差异，生产环境请选用仍在支持周期内的版本，具体行为以所用版本为准。

## 小结

Windows 下配置 Python 环境的核心是三件事：从官网选择合适形式的安装包（日常开发推荐 executable installer）完成安装；把解释器主目录和 Scripts 目录写入 PATH（图形界面或命令行均可，注意重开终端生效）；用 `where python`、`python --version`、`pip --version` 验证。在此之上，多版本用 py 启动器管理，依赖用 pip 配合国内镜像安装，项目用 venv 隔离，依赖清单用 requirements.txt 沉淀。理解"PATH 决定命令怎么找到、site-packages 决定包放在哪里"这两条查找主线，Windows 上的绝大多数 Python 环境问题都能自行定位解决。

## 相关笔记

- [python 发送钉钉消息](python-send-dingtalk-message.md)
- [python-linux 环境升级-2](python-linux-upgrade-2.md)
- [python-linux 环境升级](python-linux-upgrade.md)
- [python-linux 环境配置](python-linux-setup.md)
