---
title: node.js<Windows安装>
notebook: 专业技能
section: node.js
source: OneNote 本地全文索引导出
---

# node.js<Windows安装>

## 一、背景与版本选择

Windows 下安装 Node.js 最省事的方式是使用官方 MSI 安装包，一次点击即可完成 Node.js 本体、npm 以及环境变量的配置。本篇按「下载 → 安装 → 校验 → 环境变量配置 → 测试」的顺序完整走一遍，并把每一步背后的道理说清楚。

### 1.1 下载安装包

访问地址：

https://nodejs.org/en/download/

选择 LTS 版本，选择偶数的 Node.js 版本，例如：8、10，因为偶数是长期稳定版本，有较好的兼容性。Node.js 迭代版本太快了，选择偶数版本即使是 8.0 版本也没有问题，据说一般长达 18 个月的维护以及拓展。奇数的版本号据说则是偶数稳定版本前的开发版本。

补充说明（以具体版本为准）：

- Node.js 的发布线分为 **LTS（Long Term Support，长期支持）**、**Current（当前主线）** 与已停止维护的旧版本。LTS 线通常维护 30 个月左右（含 Active 与 Maintenance 两个阶段），但**具体时长随版本而异**，不能再一概按「18 个月」来记。
- 早期版本号确实是「偶数为稳定线、奇数为开发线」，但自 Node.js 12 之后官方已不再按奇偶区分，**应以官网页面上标注的 LTS / Current 为准**，而不是自己数奇偶。
- 生产环境一律选 **LTS**；需要尝鲜新特性时才选 Current。
- 下载页提供 **Windows Installer (.msi)**（推荐，含 npm 与环境变量配置）、**Windows Binary (.zip)**（免安装，解压即用，但需自己配 PATH）与版本管理器等选项。新手直接选 `.msi` 的 x64 版本即可。

### 1.2 其他安装方式（可选）

- **版本管理器**：`nvm-windows`、`volta`、`fnm` 等，可在一台机器上并存多个 Node 版本并随时切换，适合需要同时维护老项目的场景。使用方式以各工具文档为准。
- **包管理器**：`winget install OpenJS.NodeJS.LTS`、`choco install nodejs-lts`、`scoop install nodejs-lts`。方便批量装机，但版本可能滞后于官网。
- **Docker**：若项目已容器化，可直接在 `node:*-alpine` 镜像中运行，无需本机安装。

## 二、安装步骤

### 2.1 运行安装包

鼠标双击运行安装包。

安装向导要点：

1. **欢迎页**：直接下一步。
2. **许可协议**：勾选接受。
3. **安装路径**：默认是 C 盘，我这里选择了 D 盘（例如 `D:\NodeJS`）。建议路径中**不要包含空格与中文**，避免后续脚本、构建工具出现转义与编码问题。
4. **自定义安装项**：默认就好。默认会安装 Node.js 运行时、npm 包管理器、添加到 PATH，并可勾选是否安装「Tools for Native Modules」（需要联网下载 Python 与 Visual Studio Build Tools，用于编译原生模块 `node-gyp`，不勾选也能正常使用）。
5. **开始安装**：等待进度条走完，点击完成。

### 2.2 校验版本

Win + R，输入 cmd，打开 DOS 命令行，输入 `node -v` 查看 Node.js 版本号。

```bash
node -v
# 输出示例：v20.11.0

npm -v
# 输出示例：10.2.4

where node
# 输出示例：D:\NodeJS\node.exe
```

`node -v` 能正常输出版本号，说明 **PATH 环境变量已生效**（MSI 安装包会自动把安装目录写入系统 Path）。如果提示「不是内部或外部命令」，说明 PATH 没配好，需要手动把 `D:\NodeJS` 加入 Path。

打开安装目录查看文件夹：

```text
D:\NodeJS\
├─ node.exe            # Node.js 可执行文件
├─ npm.cmd             # npm 命令入口
├─ npx.cmd            # npx 命令入口
├─ node_modules\npm\   # npm 自身
└─ ...
```

（新版的 Node.js 已自带 npm，安装 Node.js 时会一起安装，npm 的作用就是对 Node.js 依赖的包进行管理，也可以理解为用来安装/卸载 Node.js 需要装的东西）

补充：现代 Node.js 在 Windows 上还带有 **Corepack**（用于按项目声明启用 pnpm / yarn），可以通过 `corepack enable` 打开；具体行为以具体版本为准。

## 三、环境变量配置

### 3.1 为什么要配置

环境配置主要配置的是 npm 安装的全局模块所在的路径，以及缓存 cache 的路径，之所以要配置，是因为以后在执行类似：`npm install express [-g]`（后面的可选参数 `-g`，g 代表 global 全局安装的意思）的安装语句时，会将安装的模块安装到【C:\Users\用户名\AppData\Roaming\npm】路径中，占 C 盘空间。

默认情况下 npm 的两个关键目录是：

- **全局包目录（prefix）**：`C:\Users\<用户名>\AppData\Roaming\npm`
- **缓存目录（cache）**：`C:\Users\<用户名>\AppData\Local\npm-cache`

两者都落在 C 盘用户目录下。问题在于：长期开发会不断累积全局包与缓存，**C 盘空间被持续吃掉**；重装系统或清理用户目录时还可能连带丢失。因此推荐把这两个目录改到 Node.js 安装目录或专门的盘符下。

### 3.2 创建目录

例如：我希望将全局模块所在路径和缓存路径放在我 node.js 安装的文件夹中，则在我安装的文件夹【D:\nodejs】下创建两个文件夹【node_global】及【node_cache】如下图：

```text
D:\NodeJS\
├─ node_global\    # 全局包安装目录（prefix）
└─ node_cache\     # npm 缓存目录（cache）
```

### 3.3 设置 npm 配置

在当前文件夹，长按 Shift + 鼠标右键 打开 cmd 命令行，输入以下命令设置：

```bash
npm config set prefix "D:\NodeJS\node_global"
npm config set cache "D:\NodeJS\node_cache"
```

说明：

- 这两条命令会写入用户级 `.npmrc`（通常位于 `C:\Users\<用户名>\.npmrc`），永久生效。
- 可用 `npm config get prefix`、`npm config get cache` 验证，或用 `npm config list` 查看全部配置。
- 反向操作（恢复默认）：`npm config delete prefix`、`npm config delete cache`。
- 注意路径要用引号包裹，尤其是含空格时。

### 3.4 配置系统环境变量

设置环境变量，关闭 cmd 窗口，「我的电脑」-右键-「属性」-「高级系统设置」-「高级」-「环境变量」。

进入环境变量对话框：

- 在【系统变量】下新建【NODE_PATH】，输入 `D:\NodeJS\node_global\node_modules`；
- 将【用户变量】下的【Path】修改为 `D:\NodeJS\node_global`。

> 提醒：修改 Path 时**不要删掉原有内容**，应该「新建」或「编辑」追加。直接把 Path 整条改成单一路径会导致其他命令（git、java、python 等）全部失效。Windows 10/11 的图形界面支持逐条编辑，比老版本的单行编辑安全得多。

两个变量的作用区别：

| 变量 | 作用 |
| --- | --- |
| `NODE_PATH` | 让 `require()` 在标准查找路径之外，额外到该目录找模块（Node.js 中 `NODE_PATH` 为空则表示无额外路径） |
| `Path`（用户变量） | 让系统能在任意目录执行全局安装包暴露的命令行工具（如 `express`、`tsc`、`eslint`） |

也就是说：**改了 prefix 之后，全局包的命令入口落在 `D:\NodeJS\node_global`，如果不把它加进 Path，`npm install xxx -g` 装的命令就找不到**；模块本身在 `node_global\node_modules`，需要 `NODE_PATH` 才能让老式 `require` 直接找到它。

配置完成后**必须重新打开 cmd 窗口**（甚至注销/重启）才会生效，因为环境变量只在进程启动时读取一次。

## 四、测试

配置完后，安装个 module 测试下，我们就安装最常用的 express 模块，打开 cmd 窗口，输入如下命令，进行模块的全局安装：

```bash
npm install express -g     # -g 是全局安装的意思
```

验证：

```bash
# 1. 查看全局安装目录
npm root -g
# 输出示例：D:\NodeJS\node_global\node_modules

# 2. 确认包已安装
npm ls -g --depth=0
# 输出示例：
# D:\NodeJS\node_global
# └── express@4.19.2

# 3. 确认目录结构
dir D:\NodeJS\node_global
# 应能看到 node_modules 目录，以及 express 提供的命令入口（如 express.cmd / express.ps1）
```

再用一段代码验证 Node 本身工作正常：

```js
// hello.js
const express = require('express');
const app = express();

app.get('/', (req, res) => res.send('Hello Express'));

app.listen(3000, () => console.log('http://localhost:3000'));
```

```bash
node hello.js
# 输出：http://localhost:3000
# 浏览器访问可见 Hello Express
```

如果 `require('express')` 报 `Cannot find module 'express'`，说明 `NODE_PATH` 未生效（检查是否重启了 cmd、路径是否写错、是否写成了 `node_global` 而不是 `node_global\node_modules`）。

> 补充建议：express 这类**项目依赖**其实应该用项目内安装（`npm install express`，不带 `-g`），全局安装主要用于命令行工具（`typescript`、`eslint`、`nodemon`、`pm2`、`@vue/cli`）。项目内安装的好处是版本随项目走、互不干扰、CI 可复现。

## 五、常见问题与注意事项

1. **`node -v` 提示不是内部或外部命令**：PATH 未配置或未生效。检查「环境变量 → Path」中是否包含 `D:\NodeJS`，并重新打开 cmd。MSI 安装一般会自动配置，zip 免安装包则必须手动加。
2. **全局命令找不到（`'tsc' 不是内部或外部命令`）**：改了 prefix 但没把 `D:\NodeJS\node_global` 加进用户 Path；或改完没重开终端。
3. **`NODE_PATH` 写错层级**：应指向 `node_global\node_modules`（放包的那一层），而不是 `node_global`。
4. **权限问题**：安装到 `C:\Program Files` 时写文件可能被 UAC 拦截，装到 D 盘自定义目录可规避。命令行提示权限不足时，不要盲目以管理员运行所有命令。
5. **不要手动改 Path 覆盖原内容**：只追加，不替换。
6. **版本冲突**：一台机器上装了多个 Node（MSI + nvm + 便携包）时，`where node` 会列出多个路径，PATH 中靠前的生效。排查时先看 `where node` 与 `node -v`。
7. **升级/卸载**：MSI 安装的 Node 可在「控制面板 → 程序和功能」中卸载；升级直接运行新版安装包覆盖即可；用 nvm 管理则用其切换命令。
8. **缓存清理**：换源或缓存损坏时执行 `npm cache clean --force`；C 盘紧张时先看 `npm config get cache` 指向何处，再决定是否清理。
9. **Windows 特有坑**：路径分隔符是 `\`，但 Node.js API 中应写 `/` 或用 `path.join` 处理，避免转义问题；文件名大小写不敏感，跨平台项目若在 Windows 上开发、Linux 上部署，可能出现 `require('./Utils')` 在 Linux 上找不到的问题，建议统一用小写文件名。
10. **原生模块编译**：部分包（如 `node-sass`、老版本 `bcrypt`）安装时需要 Python 与 C++ 编译工具。安装向导中勾选 Tools for Native Modules，或提前安装 Build Tools；新项目优先选择提供预编译二进制的替代包。
11. **版本敏感内容**：安装界面选项、默认目录、Corepack、npm 版本随 Node.js 版本变化较大，**以具体版本为准**，遇到差异以官方下载页与 `node -v` / `npm -v` 实际输出为准。

## 六、小结

- Windows 下推荐从官网下载 **LTS 版的 `.msi` 安装包**，一路默认即可，Node.js 与 npm 一并装好。
- 校验三连：`node -v`、`npm -v`、`where node`，都正常即安装成功。
- **环境变量配置的目的是把 npm 的全局包目录与缓存目录从 C 盘挪到自定义位置**：`npm config set prefix`、`npm config set cache` 各一条命令，再把 `node_global` 加入用户 Path、把 `node_global\node_modules` 设为 `NODE_PATH`。
- 改完环境变量必须**重新打开命令行**才生效；改 Path 时只追加不覆盖。
- 最后用 `npm install express -g` 验证全局安装链路通畅；日常项目依赖仍建议项目内安装，版本随项目走更可控。

## 相关笔记

- [chrome v8引擎介绍](chrome%20v8%E5%BC%95%E6%93%8E%E4%BB%8B%E7%BB%8D.md)
- [node.js 与 javascript 的关系](node.js%20%E4%B8%8E%20javascript%20%E7%9A%84%E5%85%B3%E7%B3%BB.md)
- [node.js-npm install](node.js-npm%20install.md)
- [node.js-环境配置](node.js-%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE.md)
