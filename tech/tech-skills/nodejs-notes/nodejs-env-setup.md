---
title: node.js<环境配置>
notebook: 专业技能
section: node.js
source: OneNote 本地全文索引导出
---

# node.js<环境配置>

> **一句话**：环境配置的本质是「让系统在任何目录都能找到 node 和 npm」；Windows 靠 PATH，Linux 靠环境变量或软链接——而 npm 因为依赖包内相对路径，比 node 本体更容易断链。

## 背景

Node.js 是基于 Chrome V8 引擎的 JavaScript 运行时，让 JS 脱离浏览器在服务器端执行。它由可执行文件 `node`（解释执行 JS 的运行时本体）和自带的包管理器 `npm` 组成，两者在安装目录下同生共息。与 Python 一样，装完 Node.js 之后要做的事本质上只有一件：让操作系统在任意目录都能找到 `node` 和 `npm` 这两个可执行文件——Windows 下靠配置 PATH 环境变量，Linux 下既可以配环境变量，也可以建软链接。本文记录 Windows 与 Linux 两个平台的配置方法，以及 Linux 下安装时一个典型的 `Cannot find module 'npmlog'` 故障的完整处理过程，并借此讲清 Node.js 安装包内部的目录结构。

Windows 平台最简单的安装方式是从官网下载 `.msi` 安装包，安装时勾选 "Add to PATH"，安装程序会自动把 Node.js 目录写入环境变量；`.zip` 免安装版则需要手工配置，方法见下节。Linux 平台常见三种安装途径：解压官方编译好的二进制包（形如 `node-vX.Y.Z-linux-x64.tar.xz`）、用发行版包管理器安装、用版本管理工具（如 nvm）安装。无论哪条途径，最终目标都一样：把可执行文件暴露进 PATH。

```mermaid
flowchart TD
    A["在终端敲 node / npm"] --> B{"操作系统去哪找?"}
    B --> C["查 PATH<br/>按顺序逐个目录尝试"]
    C --> D{"命中 node 可执行文件?"}
    D -->|是| E["执行 node"]
    D -->|否| F["command not found<br/>环境没配好"]
    E --> G{"npm 呢?"}
    G -->|走 bin/npm 包装脚本| H["脚本按相对路径<br/>../lib/node_modules/npm/..."]
    G -->|软链/改名后直接命中 npm-cli.js| I["相对路径仍然成立"]
    H --> J{"相对路径解析成功?"}
    J -->|是| K["npm 正常运行"]
    J -->|否| L["Cannot find module 'npmlog'<br/>相对结构被破坏"]
```

图解说明：

- 整条链的关键分叉在「node 本体」与「npm 入口」：**node 按绝对路径自足，npm 靠相对路径找依赖**。
- node 只要被 PATH 命中就能跑，npm 还要保证入口脚本与 `lib/node_modules/npm` 的相对位置成立。
- `Cannot find module 'npmlog'` 就是最后那个分支：命令找到了，但它引用的模块找不到。
- 理解这张图，两个平台的环境问题都能化归为同一个问题——"命令解析到哪里、它又去哪里找依赖"。

## Windows 配置

Windows 下需要把 Node.js 的安装目录追加到 PATH 环境变量。对安装（或解压）到 `D:\nodejs` 的情况，PATH 中需要追加的条目为：

```
path
D:\nodejs;
```

图形界面配置路径：此电脑 → 右键属性 → 高级系统设置 → 环境变量 → 在"系统变量"或"用户变量"中找到 `Path` → 编辑 → 新建条目 `D:\nodejs` → 确定。Windows 7 及更早版本是分号拼接的字符串，追加时注意先补分号再拼接。与 Python 环境配置一篇的注意事项相同：**配置后必须新开命令行窗口才生效**，从 explorer/IDE 派生的终端也要重启对应程序。个人开发机建议配在用户变量，权限要求低、影响范围小。

之所以只需加一个目录，是因为 `D:\nodejs` 目录下同时有 `node.exe` 和 npm 的入口文件（`npm` 与 `npm.cmd`），把这一个目录加入 PATH 后两个命令都可用。安装目录的结构值得记一下，理解它对后面排查 Linux 故障也有帮助：

- `node.exe`：运行时本体；
- `npm`、`npm.cmd`：npm 的入口脚本（前者供类 Unix 环境调用，后者供 cmd 调用）；
- `node_modules\npm`：npm 这个工具自身的代码与依赖（npm 是"用 Node 管理的 Node 工具"，它自己的依赖也装在 node_modules 里）；
- 全局安装的包（`npm install -g 包名`）默认也放进该目录下的 `node_modules`，其命令行入口生成在 `D:\nodejs` 本身，因此一般无需再配全局包路径；若用 `npm config set prefix` 自定义了全局目录，则要把该目录加入 PATH。

配置完成后执行以下命令验证：

```bash
node -v     # 输出 Node.js 版本号
npm -v      # 输出 npm 版本号
where node  # 确认解析到的是 D:\nodejs\node.exe
```

三条命令都有正常输出且 `where` 指向预期目录，配置即成功。

```text
为什么只加一个目录就够

  D:\nodejs\
   ├─ node.exe        ← 命令 node 的目标
   ├─ npm             ← 类 Unix 环境调用的入口脚本
   ├─ npm.cmd         ← cmd 调用的入口脚本
   ├─ npx.cmd
   └─ node_modules\
       ├─ npm\        ← npm 自身（它也是"装在 node_modules 里的包"）
       └─ <全局包>\   ← npm install -g 的产物

  PATH += D:\nodejs   →  node / npm / npx 全部可执行

  若改了 prefix（如 D:\nodejs\node_global）：
    全局包的命令入口落在新目录 → 新目录也要进 PATH
    否则 tsc / eslint 这类全局命令会"不是内部或外部命令"
```

图解说明：

- 因为 node 与 npm 的入口都在**同一个目录**下，所以 PATH 只需追加一条。
- Windows 上 npm 有两个入口文件（`npm` 与 `npm.cmd`），分别服务类 Unix 环境与 cmd。
- npm 自身也是"装在 node_modules 里的包"，这是它容易断链的结构性原因。
- 一旦自定义了 prefix，全局包入口就挪到了新目录，PATH 必须跟着追加新目录。

**安装方式的选择**：`.msi` 安装包适合大多数场景，装完即用、自动配 PATH、自带卸载入口；`.zip` 免安装版适合"绿色部署"——比如只想在某个项目目录里放一份 Node、或没有管理员权限的机器（解压到用户目录 + 手工配用户级 PATH 即可，不需要动系统设置）。两种方式的运行时本体完全一致，差异只在"谁来配环境变量"。无论哪种方式，都建议从官网下载并校验来源，不要使用来路不明的整合包。

## Linux 配置

### 方式一：解压二进制包 + 环境变量

把官方二进制包解压到某个目录（下文以 `/nodejs路径` 泛指），然后在 shell 配置文件（`~/.bashrc` 或 `~/.bash_profile`，全局可放 `/etc/profile`）中追加：

```bash
export NODE_HOME=/nodejs路径
export PATH=$PATH:$NODE_HOME/bin
export NODE_PATH=$NODE_HOME/lib/node_modules
```

三个变量的作用：

- `NODE_HOME`：指明 Node.js 的安装根目录，供其他配置引用，也便于日后升级时只改一处；
- `PATH`：把 `$NODE_HOME/bin` 加入命令搜索路径，使 `node`、`npm` 在任意目录可用。官方二进制包解压后的 `bin` 目录下放着 `node` 可执行文件和 `npm`、`npx` 等入口脚本；
- `NODE_PATH`：指向全局 `node_modules` 目录，供 `require()` 在解析模块时额外查找全局安装的包。注意：现代 Node.js 与 npm 生态已不推荐依赖 NODE_PATH 解析模块（全局包应优先通过 `npm link` 或在项目内安装使用），此处保留该变量作为老版本环境的配置方式，新项目不必照抄。

官方包解压后的目录结构是理解后续故障的关键，大致如下：

```
node-vX.Y.Z-linux-x64/
├── bin/            # node 可执行文件、npm/npm-cli 相关入口
├── lib/
│   └── node_modules/
│       └── npm/    # npm 工具自身，含其全部依赖（npmlog 等）
├── include/
├── share/
└── ...
```

`bin/npm` 这个入口脚本内部要按**相对路径**去引用 `lib/node_modules/npm` 下的代码。修改后执行 `source ~/.bashrc` 使配置对当前会话生效，然后 `node -v`、`npm -v` 验证。

```text
三个变量的分工

  NODE_HOME = /nodejs路径/node-vX.Y.Z-linux-x64
      │  根目录，升级时只改这一处
      │
      ├─ PATH += $NODE_HOME/bin
      │      → bin/ 里有 node 可执行文件 + npm/npx 入口脚本
      │      → 解决"命令能不能敲出来"
      │
      └─ NODE_PATH = $NODE_HOME/lib/node_modules
             → lib/node_modules/ 下放着 npm 自身与全局包
             → 解决"require() 能不能找到模块"
             → 新版生态不推荐依赖它，仅作老环境兜底
```

图解说明：

- `NODE_HOME` 是"锚点"：把它单独抽出来，升级时只需改一处，`PATH` 与 `NODE_PATH` 不用动。
- `PATH` 解决**命令**（node/npm 能否敲出来），`NODE_PATH` 解决**模块**（require 能否找到），两者层次不同。
- 注意 `NODE_PATH` 指的是 `lib/node_modules` 这一层，不是 `bin`。
- 现代项目应把依赖装在项目内，NODE_PATH 只是老环境的兼容写法。

### 方式二：软链接方式

不修改 PATH，也可以把可执行文件软链接到已在 PATH 中的目录（如 `/usr/local/bin`）。以下命令需要 root 权限（提示符 `#`）：

```bash
# ln -s /nodejs路径/node-v8.3.0-linux-x64/bin/node /usr/local/bin/node
# ln -s /nodejs路径/node-v8.3.0-linux-x64/bin/npm /usr/local/bin/npm
```

（如果链接建错了想重建，先 `rm /usr/local/bin/node` 删掉旧链接再重新 ln，ln 对已存在的目标会报错。）

`ln -s 源 目标` 创建指向源的符号链接。这种方式的好处是不动用户的 shell 配置、对所有用户生效；缺点是升级 Node 版本时要重建链接。软链接有两种指向方式：指向**链接目标本身**（如 node 可执行文件，它按绝对路径自足工作，怎么链都没问题），或指向**一个靠相对路径工作的入口脚本**（npm 的情况，见下）——后一种方式对"从哪里解析相对路径"敏感，这正是下文故障的温床。

还有第三种轻量做法：把 `$NODE_HOME/bin` 的内容整体复制（而非链接）到 `/usr/local/bin`，或用 `cp -r` 把解压目录搬到 /usr/local 下。复制方式彻底避免相对路径问题，但会占用双份磁盘且升级时要重新复制；实践中 node 用绝对路径软链、npm 出问题时改链 npm-cli.js，是最常见的组合。

验证软链接是否建对，可以用 `ls -l` 查看链接指向，用 `readlink -f 命令名` 追到最终的真实文件：

```mermaid
flowchart TD
    A["ln -s 源 目标"] --> B{"源是什么?"}
    B -->|"node 可执行文件<br/>（按绝对路径自足）"| C["怎么链都行<br/>✓ 稳定"]
    B -->|"bin/npm 包装脚本<br/>（靠相对路径找依赖）"| D{"相对结构还成立吗?"}
    D -->|"链接建在原 bin 目录内"| E["../lib/node_modules/npm 可达<br/>✓ 正常"]
    D -->|"链接建到别处 / 目录被移动"| F["相对路径落空<br/>✘ Cannot find module 'npmlog'"]
    F --> G["修复：在 bin 目录内<br/>ln -s ../lib/node_modules/npm/bin/npm-cli.js<br/>再 mv npm-cli.js npm"]
    C --> H["升级时重建链接即可"]
    E --> H
```

图解说明：

- 软链接本身很简单，**风险全在"源是不是靠相对路径工作"**：node 自足所以稳，npm 依赖包内结构所以脆。
- 链接建在原 `bin` 目录内时，`../lib/...` 能正确解析；建到别处或目录搬过就断了。
- 修复思路是绕过包装脚本，直接链到 npm 的真正入口 `npm-cli.js`，且**在 bin 目录内部建相对链接**。
- 升级 Node 时所有软链接都要重建，这是软链方案的主要维护成本。

### 故障排查：Cannot find module 'npmlog'

在 Linux 下解压安装某些版本的 Node.js 后，执行 `npm` 报错：

```
Error: Cannot find module 'npmlog'
```

**原因分析**：`/usr/local/bin/npm` 这类软链接指向的 `bin/npm` 入口脚本，运行时要按相对路径 `../lib/node_modules/npm/...` 去加载 npm 自身依赖的模块（npmlog 就是 npm 的一个内部依赖模块）。脚本解析相对路径时以自身文件所在目录为基准；一旦软链接建立的位置或方式导致这些相对路径落不到真正的 npm 目录上——比如链接指向了错误层级，或 npm 包目录被移动过、bin 与 lib 的相对结构被破坏——`npmlog` 等模块就找不到，报出 Cannot find module 错误。

**解决办法**是绕过 `bin/npm` 这个包装脚本，让命令直接指向 npm 真正的入口 `npm-cli.js`。步骤（以 `/home/TECS/nodejs/node-v6.11.1-linux-x64` 这类解压目录为例）：

```bash
cd 命令进入 /home/TECS/nodejs/node-v6.11.1-linux-x64/bin
```

然后执行如下命令，建立软连接：

```bash
ln -s ../lib/node_modules/npm/bin/npm-cli.js
```

这条命令在当前目录（bin 下）创建一个名为 `npm-cli.js` 的软链接，指向同目录树中 lib 下的 npm-cli.js。因为是**在 bin 目录内部**建立的相对链接，`../lib/...` 能正确解析到 npm 包的真实位置。

然后把生成的 npm-cli.js 软连接改名为 npm。原来的 npm 文件不要了：

```bash
mv npm-cli.js npm
```

（旧的 `npm` 入口脚本被覆盖替换。）此后再执行 `npm`，命令直接运行 npm-cli.js，不再经过有问题的包装脚本，npmlog 及其他依赖都能按 npm 包内的相对结构正常找到。如果 `/usr/local/bin` 下也建过指向旧入口的链接，记得一并更新为指向新的 npm 文件或 npm-cli.js。由于 bin 目录在 `$NODE_HOME/bin` 下且已在 PATH 中，改名后立即可用，`npm -v` 验证。

这个故障的通用教训有两条：**其一**，Node.js 官方包内 npm 的依赖按相对路径组织，链接/移动一旦破坏 bin 与 lib 的相对位置关系，就会找不到模块；**其二**，遇到 Cannot find module 类错误，先检查"入口文件"与"它引用的模块"之间的相对位置是否正确，而不是急着怀疑模块没安装。同类问题还有变体：有时报的是 `Cannot find module '../lib/utils'` 等其他路径，排查思路完全一致。

排查此类问题可以按下面的清单走：

1. 用 `which npm` 确认命中的 npm 在哪个目录，`ls -l` 看它是脚本还是软链接；
2. 用 `readlink -f` 追到真实文件，确认它位于解压目录的 bin 下；
3. 检查同目录树中 `lib/node_modules/npm` 是否完整（npmlog 等依赖目录存在与否）；
4. 若入口脚本依赖相对路径，确认其与 lib 的相对关系成立；不成立则改链 npm-cli.js。

```text
故障现场与修复后的对比

修复前（包装脚本 + 相对路径落空）
  /usr/local/bin/npm ──► 解压目录/bin/npm（包装脚本）
                              │ 运行时按 ../lib/node_modules/npm/... 找依赖
                              ▼
                         相对路径解析失败
                              ▼
                    Error: Cannot find module 'npmlog'

修复后（在 bin 目录内改链 npm-cli.js）
  bin/npm  ══► ../lib/node_modules/npm/bin/npm-cli.js
              （同目录树内的相对链接，结构必然成立）
                              │
                              ▼
                    npmlog 等依赖按包内结构正常加载 ✓

关键：相对链接建在 bin 目录"内部"，所以 ../lib 永远指向正确位置
```

图解说明：

- 修复前的问题不在 npm 本身，而在**入口脚本的相对路径解析基准被破坏了**。
- 修复动作的巧妙之处：不是去改路径，而是换成一个相对关系必然成立的链接（在 bin 内链 `../lib/...`）。
- 换上 `npm-cli.js` 后命令直接命中 npm 的真正入口，不再经过包装脚本，依赖路径自然正确。
- 排查清单的四步本质是「定位真实文件 → 确认依赖完整 → 确认相对关系」，任何 Cannot find module 都适用。

## 两种平台配置思路的对比

把 Windows 与 Linux 的配置并排看，会发现它们是同一个问题的两种解法：

| 维度 | Windows（PATH 环境变量） | Linux（环境变量或软链接） |
| --- | --- | --- |
| 配置对象 | 把安装目录写进 PATH | 写 shell 配置文件，或把可执行文件链进已在 PATH 的目录 |
| 生效范围 | 用户变量/系统变量两级 | 单用户（~/.bashrc）/全系统（/etc/profile、/usr/local/bin） |
| 升级成本 | 改 PATH 指向新目录即可（zip 版） | 重建软链接或改 NODE_HOME 一处 |
| 典型坑 | 配置后不重开终端、商店别名劫持 | 软链接破坏相对路径（npmlog 案例）、权限不足 |
| 多版本方案 | py 式启动器思路 / 手工切 PATH | nvm 按会话切换 |

一个值得记住的原则：**软链接/PATH 只是"找到入口"的手段，入口脚本内部的相对路径依赖才是稳定性的关键。** node 本体自足，怎么暴露都行；npm 依赖包内相对结构，暴露方式稍有不慎就断链。理解了这一点，两个平台的环境问题都能化归为同一个问题——"命令解析到哪里、它又去哪里找依赖"。

```mermaid
flowchart LR
    subgraph Windows
        W1["装 node"] --> W2["加一条 PATH<br/>D:\nodejs"]
        W2 --> W3["node + npm 都可用"]
        W3 --> W4["坑: 不重开终端<br/>商店别名劫持"]
    end
    subgraph Linux
        L1["解压二进制包"] --> L2{"选哪种暴露方式"}
        L2 -->|环境变量| L3["NODE_HOME + PATH<br/>（可选 NODE_PATH）"]
        L2 -->|软链接| L4["ln -s 到 /usr/local/bin"]
        L2 -->|复制| L5["cp 到 /usr/local/bin<br/>占双份磁盘"]
        L3 --> L6["坑: 忘记 source / 权限"]
        L4 --> L7["坑: 相对路径断链 npmlog"]
        L5 --> L8["坑: 升级要重新复制"]
    end
```

图解说明：

- 两个平台是**同一个问题的两种解法**：都是"让命令解析得到"，只是手段不同。
- Windows 只需一条 PATH（因为 node 与 npm 同目录），Linux 则有三种暴露方式各带各的坑。
- 软链接最省事但最容易断链（npmlog 案例），复制最稳但占空间且升级麻烦。
- 无论哪种方案，最后都要落到同一条原则：入口找到之后，它内部的相对路径依赖才是稳定性关键。

## 常用验证与后续配置

环境配置完成后，建议补两组验证：

```bash
node -e "console.log('ok')"   # 直接执行一段 JS，验证解释器可用
npm config get registry       # 查看当前 npm 源
```

国内环境访问 npm 官方源较慢时，可切换镜像（以镜像站当前公告为准）：

```bash
npm config set registry https://registry.npmmirror.com
```

npm 的全局配置文件是用户目录下的 `.npmrc`，项目级的 `.npmrc` 放在项目根目录，作用范围逐级覆盖。多版本需求（不同项目依赖不同 Node 版本）建议使用 nvm 类版本管理工具，它按 shell 会话自动管理各版本的 PATH 切换，避免手工维护软链接；具体安装方式以工具官方文档为准。

```text
验证三连 + 两条命令各自的意义

  node -v              版本号         → 命令能解析到
  npm -v               npm 版本       → npm 自身依赖链完整（能过 npmlog 这关）
  where/which node     实际路径       → 命中的是预期那份（排查多版本）

  node -e "console.log('ok')"        → 解释器真的能跑 JS（不只是 --version）
  npm config get registry           → 源配置正确（国内环境影响安装速度）

  五条都正常 = 环境配置完成
```

图解说明：

- `node -v` 与 `npm -v` 是最基础的验证，但 `npm -v` 更有价值：它能跑通说明 npm 的依赖链没断。
- `where`/`which` 用来确认命中的到底是哪一份 Node，多版本共存时必查。
- `node -e` 验证的是"解释器真能执行代码"，比只看版本号更进一步。
- 源配置虽不属于环境变量，但直接影响后续装包体验，配完顺手确认一下。

## 常见问题与注意事项

1. **配置不生效**：环境变量写进了配置文件但当前 shell 没有重新加载，执行 `source ~/.bashrc` 或重开终端；Windows 下同理要新开命令行窗口。
2. **权限问题**：全局安装（`npm install -g`）默认写入 Node.js 安装目录，装在系统目录（如 /usr/local）下时普通用户会报 EACCES 权限错误。可选方案：用版本管理器把 Node 装到用户可写目录；或修改 npm 的 prefix 到用户目录并把对应 bin 加入 PATH。不要图省事长期用 root 跑 npm——npm 包的安装脚本以 root 运行有安全风险。
3. **EACCES 之外的 Cannot find module 类错误**：优先怀疑软链接/目录结构被破坏（即本文 npmlog 案例）或安装包解压不完整（解压工具不支持 xz 格式导致文件缺失），重新用完整二进制包解压通常能解决。
4. **NODE_PATH 的定位**：它只是模块解析的兜底手段之一，新版 npm/Node 下全局包中的命令行工具能否运行取决于其 bin 入口是否在 PATH 中，而不是 NODE_PATH；不要把它当成万能的模块搜索配置，新环境不必再配它。
5. **npx 与 npm**：Node.js 较新版本自带 npx（临时执行包内命令的工具），它同样位于 bin 目录，配好 PATH 后自然可用。
6. **软链接用绝对路径还是相对路径**：`ln -s` 的源参数写绝对路径直观但目录搬家后失效；写相对路径则要求相对关系始终成立。本文故障的修复恰恰是利用了"在 bin 目录内建相对链接"的技巧，两种写法各有利弊，按场景选择。
7. **版本时效**：文中出现的 node-v6.11.1、node-v8.3.0 均为很老的版本，其目录结构与入口脚本形态和现在的新版本可能不同；现代 LTS 版本用 .msi/.tar.xz 官方包或 nvm 安装一般不会遇到 npmlog 这类问题。文中的具体版本号、目录名仅为示例，以实际使用版本为准。

```text
报错类型 → 首要怀疑对象

  command not found
      → PATH 没配 / 没 source / 没重开终端
      → 次要：装在了用户目录但配到了系统变量

  Cannot find module 'xxx'
      → 入口脚本的相对路径断了（本文 npmlog 案例）
      → 或安装包解压不完整（xz 格式不支持）

  EACCES
      → 全局安装目录无写权限
      → 修 prefix 归属或用 nvm，别长期用 root

  多版本行为诡异
      → which/where 看命中哪一份
      → 交给 nvm 按会话管理
```

图解说明：

- 四类报错各有**首要怀疑对象**，先按表定位再动手，比逐个试命令快。
- `Cannot find module` 的第一反应应该是"相对路径断了"而不是"模块没装"——这是本文案例给出的最重要教训。
- EACCES 的正解是修目录归属或用版本管理器，长期 root 跑 npm 会留下安全与权限隐患。
- 多版本场景一旦出现"行为诡异"，先查命中路径，其余都是猜测。

## 小结

Node.js 环境配置的核心是"把 node 与 npm 暴露进 PATH"：Windows 把安装目录（如 `D:\nodejs`）加入 PATH 即可，因为 node 与 npm 的入口都在这一个目录里；Linux 既可以用 `NODE_HOME` + `PATH`（可选 `NODE_PATH`）的环境变量方式，也可以用 `ln -s` 把 node、npm 软链到 /usr/local/bin。Linux 解压安装后若出现 `Cannot find module 'npmlog'`，根因是 npm 包装入口脚本的相对路径失效，处理办法是在 bin 目录内建立指向 `../lib/node_modules/npm/bin/npm-cli.js` 的软链接并改名为 npm，让命令直接命中 npm-cli.js。配置完成后用 `node -v`、`npm -v`、`node -e` 验证，源用 registry 配置管理，多版本场景交给 nvm。

## 相关笔记

- [chrome v8引擎介绍](chrome-v8-engine.md)
- [node.js 与 javascript 的关系](nodejs-and-javascript.md)
- [node.js-npm install](nodejs-npm-install.md)
- [node.js-windows安装](nodejs-install-windows.md)
