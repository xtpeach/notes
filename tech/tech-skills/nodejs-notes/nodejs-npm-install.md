---
title: node.js<npm install>
notebook: 专业技能
section: node.js
source: OneNote 本地全文索引导出
---

# node.js<npm install>

> **一句话**：`npm install` = 解析依赖树 → 取缓存或下载 → 解压到 node_modules → 跑生命周期脚本 → 更新 lock；可复现性靠 `package-lock.json`，CI 用 `npm ci`。

## 一、背景：npm install 在做什么

`npm install` 是 Node.js 开发中最常敲的命令，也是最常出问题的命令。要真正排查它，需要先理解它背后做了什么。

npm 是 Node.js 自带的包管理器（Node Package Manager），负责：

- 从 registry（默认是 npm 官方 registry）下载包及其依赖；
- 解压到 `node_modules`；
- 处理版本解析与依赖冲突；
- 生成/更新 `package-lock.json`；
- 执行包中声明的生命周期脚本（`preinstall` / `install` / `postinstall`）。

一个 `node_modules` 目录之所以动辄几百 MB，是因为 npm 采用**扁平化依赖**：只要版本不冲突，就把依赖直接放在顶层 `node_modules`，冲突的才嵌套到子目录里。

### 1.1 安装七步流程

```mermaid
flowchart TD
    A["npm install"] --> B["1. 读 package.json<br/>+ 现有 package-lock.json"]
    B --> C["2. 构建依赖树<br/>解析 semver 范围 / 处理冲突 / 尽量扁平"]
    C --> D{"3. 本地缓存命中?<br/>~/.npm/_cacache"}
    D -->|命中| E["直接取缓存"]
    D -->|未命中| F["从 registry 下载 tarball<br/>校验完整性"]
    E --> G["4. 解压到 node_modules<br/>对应位置"]
    F --> G
    G --> H["5. 执行生命周期脚本<br/>preinstall / install / postinstall"]
    H --> I["6. 写回 package-lock.json<br/>（除非 --no-save）"]
    I --> J["7. 完成"]
```

图解说明：

- 第 2 步「构建依赖树」是最复杂的一环：要把一堆 semver 范围解析成确定的版本树，并尽量扁平化。
- 第 3 步决定了快慢：缓存命中时完全不走网络，所以第二次装同版本通常很快。
- 第 5 步是**安全风险点**：`postinstall` 会执行第三方代码，来源不明的包要加 `--ignore-scripts`。
- 有 lock 文件时第 2 步几乎不用解析，直接按 lock 的精确版本装——这就是可复现性的来源。

### 1.2 扁平化依赖树长什么样

```text
扁平化之前（嵌套）                扁平化之后（npm 实际结果）
project/                          project/
└─ node_modules/                  ├─ node_modules/
   ├─ a/                             ├─ a/
   │  └─ node_modules/               ├─ b/          ← 提到顶层（无冲突）
   │     ├─ b/                       ├─ c@1.0.0/    ← 提到顶层（多数用这个版本）
   │     └─ c/                       └─ d/
   └─ d/                                └─ node_modules/
      └─ node_modules/                     └─ c@2.0.0/  ← 冲突，嵌套在 d 内部
         └─ c/

规则：版本不冲突 → 提到顶层共享
     版本冲突   → 留在需要它的那个包内部嵌套
好处：减少重复、node_modules 层级浅
代价：同层只有一个版本，多版本时仍会嵌套
```

图解说明：

- 扁平化的目标是**减少重复**：不冲突的依赖全部提到顶层共享。
- 冲突时无法共享（同一层只能有一个版本），于是把其中一个版本嵌套到需要它的那个包内部。
- 这解释了为什么 `node_modules` 里会出现"同一个包两个版本"——不是坏了，是冲突下的正常结果。
- 也解释了为什么 `node_modules` 动辄几百 MB：深层嵌套加上多版本并存。

## 二、核心概念

### 2.1 `package.json` 与语义化版本

`package.json` 是项目清单：

```json
{
  "name": "demo",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.19.2"
  },
  "devDependencies": {
    "eslint": "^9.0.0"
  },
  "scripts": {
    "start": "node index.js",
    "build": "tsc"
  }
}
```

版本号形如 `主版本.次版本.修订号`（semver）：

- `^1.2.3`：允许 `>=1.2.3 <2.0.0`（不改变主版本）；
- `~1.2.3`：允许 `>=1.2.3 <1.3.0`（只允许修订号变化）；
- `1.2.3`：严格锁定；
- `*` / `latest`：最宽松，生产环境不推荐。

`dependencies` 是运行时依赖，`devDependencies` 只在开发/构建阶段需要（测试、lint、打包器）。

```text
版本号:  主版本 . 次版本 . 修订号
          1  .  2  .  3
          │     │     └─ 修订号：修 bug，向后兼容
          │     └─────── 次版本：加功能，向后兼容
          └───────────── 主版本：破坏性变更（不兼容）

范围写法覆盖的版本区间（假设当前最新为 1.2.3 / 1.3.0 / 2.0.0）
  ^1.2.3  →  [1.2.3, 2.0.0)   可升 1.3.0，不可升 2.0.0
  ~1.2.3  →  [1.2.3, 1.3.0)   只能升修订号
  1.2.3   →  只有 1.2.3
  *       →  任意版本（生产禁用）

注意：^0.x.y 语义特殊 —— 0.x 阶段视同不稳定，^0.2.3 只允许 <0.3.0
```

图解说明：

- 三段版本号各代表一类变更：主版本=破坏性、次版本=新功能、修订号=修 bug。
- `^` 与 `~` 的区别就是**允许升到哪一档**：`^` 不跨主版本，`~` 连次版本也不跨。
- `^0.x.y` 是容易忽略的特例：0.x 阶段被当作不稳定，`^0.2.3` 实际只允许修订号升级。
- 范围写得太松（`*`）会让不同时间安装得到不同版本，所以必须配合 lock 文件使用。

### 2.2 `package-lock.json` 的作用

`package-lock.json` 记录**整棵依赖树的精确版本与完整性校验和**。它解决的是「`package.json` 写的是范围，每次 `npm install` 解析出的版本可能不同」的问题。

- 有 lock 文件时，`npm install` 会按 lock 中的精确版本安装，结果可复现；
- 无 lock 文件时，npm 会重新解析，可能装到更新版本，引入意外行为。

实践要点：**lock 文件必须提交到版本库**；CI 中建议使用 `npm ci` 而不是 `npm install`——前者严格按 lock 安装、依赖不一致会直接报错、并且会先删除 `node_modules`，更快更可复现。

```text
package.json 说"范围"，package-lock.json 说"确切"

  package.json:   "express": "^4.19.2"        ← 范围，会随时间变化
  package-lock:   "express": {
                    "version": "4.19.2",       ← 精确版本
                    "resolved": "https://...", ← 下载地址
                    "integrity": "sha512-..."  ← 校验和，防篡改
                  }

  有 lock：npm install 按 4.19.2 装 → 每次结果一致
  无 lock：npm install 重新解析 → 可能装到 4.20.x

  npm install vs npm ci
  ┌──────────────┬────────────────────┬────────────────────────┐
  │              │ npm install        │ npm ci                 │
  ├──────────────┼────────────────────┼────────────────────────┤
  │ 是否读 lock  │ 优先读，可更新     │ 严格按 lock，忽略范围 │
  │ 依赖不一致   │ 尽力调整           │ 直接报错退出           │
  │ node_modules │ 增量修改           │ 先整个删掉再装         │
  │ 会改 lock    │ 会                 │ 不会                   │
  │ 适用场景     │ 本地开发           │ CI / 部署              │
  └──────────────┴────────────────────┴────────────────────────┘
```

图解说明：

- 上面一段说明两个文件的分工：`package.json` 表达意图（范围），lock 记录事实（精确版本 + 校验和）。
- `integrity` 校验和是安全防线：包被篡改或代理返回不一致内容时能立刻发现。
- 表格里最关键的两行是「依赖不一致直接报错」与「先删 node_modules 再装」——这正是 CI 用 `npm ci` 的原因。
- lock 必须提交版本库；删掉它等于放弃可复现性，会让所有人的依赖版本漂移。

### 2.3 依赖解析与安装流程

`npm install` 的大致步骤：

1. 读取 `package.json` 与现有 `package-lock.json`；
2. 构建依赖树（解析 semver 范围、处理冲突、尽量扁平化）；
3. 检查本地缓存（`~/.npm/_cacache`），命中则直接用；
4. 未命中的从 registry 下载 tarball，校验完整性；
5. 解压到 `node_modules` 对应位置；
6. 按顺序执行生命周期脚本；
7. 写回 `package-lock.json`（若无 `--no-save`）。

## 三、详细用法与参数

### 3.1 常用形式

```bash
# 安装项目全部依赖（依据 package.json + lock）
npm install

# 安装指定包并写入 dependencies
npm install express
npm install express@4.19.2          # 指定精确版本
npm install express@latest          # 最新版

# 安装到开发依赖
npm install eslint --save-dev       # 等价于 npm install -D eslint

# 全局安装（命令行工具类）
npm install express -g              # -g 代表 global 全局安装

# 卸载
npm uninstall express
npm uninstall eslint -g

# 查看已安装 / 过期 / 树形依赖
npm ls
npm ls -g --depth=0
npm outdated
```

```text
安装位置对照

  npm install express          → 写入 dependencies      项目运行需要
  npm install eslint -D        → 写入 devDependencies   开发/构建需要
  npm install typescript -g    → 写入全局 prefix        命令行工具

  dependencies      生产环境也要装（npm ci --omit=dev 会跳过 dev）
  devDependencies   测试、lint、打包器，部署时通常不装
  全局包             跨项目共用的命令行工具，版本不随项目走
```

图解说明：

- 三种安装位置对应三种用途：运行时依赖、开发依赖、跨项目命令行工具。
- 判断标准很简单：部署后还要不要它？要 → `dependencies`；只在开发/构建时用 → `devDependencies`。
- 全局包版本不随项目走，容易造成"我机器上好好的"问题，所以项目依赖不要装全局。
- `-D` 与 `--save-dev` 等价，`-g` 是 global 的缩写。

### 3.2 生产环境安装

```bash
npm install --production --unsafe-perm=true --allow-root
```

逐项解释：

- `--production`：只安装 `dependencies`，跳过 `devDependencies`（用于部署阶段）。在较新的 npm 中已推荐使用 `npm install --omit=dev`，`--production` 属于旧写法，以具体版本为准。
- `--unsafe-perm=true`：默认情况下，npm 会把以 root 身份运行的脚本降权到包目录属主执行；设为 `true` 表示**不降权**，让脚本以当前用户（常为 root）身份运行。某些包的安装脚本需要 root 权限（如编译原生模块、写入系统目录）时会用到。
- `--allow-root`：允许以 root 身份运行 npm/脚本。在容器与 CI 中以 root 运行时常见。

三者组合是典型的**容器化/Docker 部署场景**配置：在 root 用户的基础镜像里安装生产依赖并允许原生模块编译脚本正常执行。

> 安全提醒：`--unsafe-perm=true` 与 `--allow-root` 会放大安装脚本的权限（npm 安装时会执行第三方包的 `install` 脚本）。只在受信任的依赖和受控环境中使用，不要在日常开发机上常态化开启。生产环境更推荐用多阶段构建，在非 root 用户下完成安装。

### 3.3 彻底重装：清理四连

这是解决「依赖状态错乱」最常用的手段：

```bash
rm -rf node_modules
rm package-lock.json
npm cache clean --force
npm install
```

各步含义：

1. `rm -rf node_modules`：删掉已安装的依赖树，清除可能残留的损坏文件、错误版本的嵌套目录。
2. `rm package-lock.json`：删掉锁文件，让 npm 重新解析所有依赖版本（**注意**：这会放弃可复现性，可能装到比之前更新的版本，团队协作时要谨慎，通常先试不删 lock 的方案）。
3. `npm cache clear --force`：清理 npm 本地缓存。新版 npm 中等价写法是 `npm cache clean --force`（`clear` 是别名，以具体版本为准）；缓存损坏（`EINTEGRITY`、`EACCES`、校验和不匹配）时需要这一步。`--force` 是因为 npm 默认拒绝清理缓存。
4. `npm install`：重新下载安装。

Windows 下 `rm -rf` 等价于 PowerShell 的 `Remove-Item -Recurse -Force node_modules`，或 CMD 的 `rd /s /q node_modules`。

**使用场景**：`npm install` 报 `EEXIST`、`EINTEGRITY`、`Cannot find module 'xxx'`、`node_modules` 被中断安装搞坏、切换分支后依赖不一致、升级 Node 大版本后原生模块不兼容。

**代价**：需要重新下载全部依赖，慢；并且删掉 lock 意味着依赖版本可能整体漂移。建议先只做第 1、4 步（保留 lock），不行再删 lock。

```mermaid
flowchart TD
    A["npm install 报错"] --> B{"报错类型?"}
    B -->|EEXIST / Cannot find module<br/>切换分支后不一致| C["方案一（最小改动）<br/>rm -rf node_modules<br/>+ npm install<br/>保留 lock"]
    B -->|EINTEGRITY / 校验和不匹配| D["方案二<br/>npm cache clean --force<br/>+ rm -rf node_modules<br/>+ npm install"]
    B -->|ERESOLVE peer 冲突| E["读清冲突链<br/>升级依赖 或<br/>--legacy-peer-deps"]
    B -->|原生模块编译失败| F["装 Python/C++ 工具链<br/>或临时 --ignore-scripts"]
    C --> G{解决?}
    D --> G
    G -->|否| H["方案三（彻底）<br/>连 package-lock.json 一起删<br/>重新解析全部版本"]
    H --> I["注意：版本可能整体漂移<br/>团队协作要谨慎"]
    G -->|是| J["完成"]
```

图解说明：

- 这张决策图的核心思想是**先做最小改动**：绝大多数问题只删 `node_modules` 重装即可。
- 校验和错误（EINTEGRITY）才需要动缓存，因为那说明缓存内容与 registry 声明不一致。
- 删 lock 是最后手段，会让依赖版本整体漂移，团队协作中要提前打招呼。
- `ERESOLVE` 与编译失败不属于"状态错乱"，重装解决不了，要对症处理。

### 3.4 其他实用参数

```bash
npm install --no-save            # 安装但不写入 package.json / lock
npm install --force              # 强制接受冲突并重新下载（慎用）
npm install --legacy-peer-deps   # 忽略 peerDependencies 冲突（npm 7+ 默认严格）
npm install --omit=dev           # 不装 devDependencies（等价旧写法 --production）
npm install --ignore-scripts     # 不执行安装脚本（安全、也用于绕过编译失败）
npm ci                           # 按 lock 严格安装，用于 CI
npm install --prefer-offline     # 优先使用缓存，减少网络请求
npm install --registry=https://registry.npmmirror.com   # 临时切换镜像源
```

关于 `--legacy-peer-deps`：npm 7 起会自动安装 peerDependencies 并在冲突时报 `ERESOLVE`，这是很多老项目升级 npm 后报错的原因。加该参数可回退到 npm 6 的宽松行为，但不建议在新建项目中使用。

### 3.5 镜像源与网络

国内网络下默认 registry 可能很慢或超时，可配置镜像：

```bash
# 查看当前源
npm config get registry

# 设置为镜像源（示例，实际可用源请自行确认）
npm config set registry https://registry.npmmirror.com

# 只对当前项目生效
npm config set registry https://registry.npmmirror.com --location=project
```

配置文件位置：项目内 `.npmrc`、用户级 `~/.npmrc`、全局 `npmrc`。优先级为「命令行 > 项目 .npmrc > 用户 .npmrc > 全局」。

```text
.npmrc 优先级链（从高到低）

  命令行参数  --registry=...
      ↓ 覆盖
  项目 .npmrc  （放在项目根目录，随仓库提交）
      ↓ 覆盖
  用户 ~/.npmrc（npm config set 默认写这里）
      ↓ 覆盖
  全局 npmrc   （安装目录下的 npmrc）
      ↓ 覆盖
  npm 内置默认值

实用技巧：
  团队统一源 → 项目 .npmrc 提交进仓库
  个人临时切换 → 命令行 --registry
  验证当前源 → npm config get registry
```

图解说明：

- 四层配置自上而下覆盖，**越靠近项目越优先**，这让"团队统一源"和"个人临时切换"可以共存。
- 项目级 `.npmrc` 随仓库提交，是让整个团队用同一个源的推荐做法。
- 命令行参数优先级最高，适合一次性临时切换，不影响他人。
- 排查"为什么源不对"时，先跑 `npm config get registry` 看实际生效值，再逐层检查。

## 四、典型示例

### 4.1 从零开始一个项目

```bash
mkdir demo && cd demo
npm init -y                        # 生成 package.json（-y 表示全部用默认值）
npm install express                # 安装并写入 dependencies
npm install nodemon -D             # 开发期热重载工具，写入 devDependencies
cat package.json                   # 查看结果
```

```bash
node -e "console.log(require('express/package.json').version)"
# 输出示例：4.19.2
```

### 4.2 部署到服务器 / Docker

```bash
# 常规服务器部署
cd /srv/app
rm -rf node_modules
npm ci --omit=dev
npm start
```

```dockerfile
# Dockerfile（多阶段构建示例）
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev --unsafe-perm=true --allow-root
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/index.js"]
```

要点：**先只拷贝 `package*.json` 再 `npm ci`**，这样依赖层可以被 Docker 缓存，源码改动不会触发重新装包。

```mermaid
flowchart TD
    A["COPY package*.json ./"] --> B["RUN npm ci<br/>依赖层可被 Docker 缓存"]
    B --> C["COPY . .<br/>源码改动不影响依赖层"]
    C --> D["RUN npm run build<br/>产出 dist"]
    D --> E["--- 第二阶段 ---"]
    E --> F["COPY package*.json ./"]
    F --> G["RUN npm ci --omit=dev<br/>只装生产依赖"]
    G --> H["COPY --from=builder /app/dist<br/>只拷构建产物"]
    H --> I["CMD node dist/index.js"]
```

图解说明：

- 多阶段构建的目的是让最终镜像**只包含运行时必需的东西**：生产依赖 + 构建产物。
- `COPY package*.json` 必须放在 `COPY . .` 之前，这样改源码不会让依赖层缓存失效。
- 第二阶段用 `--omit=dev` 装依赖，避免把 eslint、typescript 这类开发依赖带进生产镜像。
- 每一层都是上一层的缓存键，理解这一点才能写出构建快的 Dockerfile。

### 4.3 排查依赖冲突

```bash
npm ls                       # 查看依赖树，标出 invalid / missing
npm explain express          # 查看某个包为什么被安装
npm ls --all | grep express  # 粗略定位多层版本
npm outdated                 # 列出可升级的包
npm audit                    # 检查已知安全漏洞
npm audit fix                # 自动尝试修复（可能引入破坏性升级，先跑测试）
```

### 4.4 全局包与 `npx`

```bash
npm install -g typescript
npm ls -g --depth=0          # 查看全局装了哪些
tsc -v                       # 全局命令直接可用

npx create-react-app my-app  # 不全局安装，临时下载执行
```

`npx` 是 npm 5.2+ 自带的执行器，能避免把一次性工具装到全局造成版本污染，是当前更推荐的用法。

```text
全局安装 vs npx vs 项目内安装

  npm install -g typescript
    ✓ 命令全局可用（tsc）
    ✘ 版本固定在机器上，多项目不同版本会打架
    → 适合：几乎天天用、版本要求不敏感的工具

  npx create-react-app my-app
    ✓ 临时下载执行，不污染全局
    ✓ 可指定版本：npx pkg@1.2.3
    ✘ 每次可能重新下载（有缓存）
    → 适合：一次性脚手架、偶尔用的工具

  npm install -D typescript（项目内）
    ✓ 版本随项目走，CI 可复现
    ✓ 团队所有人版本一致
    → 适合：项目依赖与构建工具
```

图解说明：

- 三种方式的取舍核心是**版本管理粒度**：全局是机器级、npx 是临时级、项目内是项目级。
- 全局安装最大的问题是版本污染：A 项目要 TS 4，B 项目要 TS 5，全局只能有一个。
- npx 是现代推荐做法：既不污染全局，又能按需指定版本。
- 项目的构建工具（typescript、eslint、vite）应该装在项目内，版本随 lock 走。

## 五、常见问题与注意事项

1. **`npm install` 卡住不动**：多为网络问题。先看是否配置了可达的 registry，再试 `npm install --verbose` 观察卡在哪一步；必要时配镜像或代理。
2. **`EINTEGRITY` / 校验和不匹配**：缓存损坏或 registry 返回不一致。执行 `npm cache clean --force` 后重装；仍失败则检查源是否被代理篡改。
3. **`EACCES` 权限错误（Linux/macOS）**：全局安装目录无权限。**不要习惯性 `sudo npm install -g`**，更稳妥的做法是修正 npm 全局目录归属或用 `nvm` 管理 Node 版本。
4. **`ERESOLVE` peer 依赖冲突**：先读清冲突链，判断是升级依赖还是临时加 `--legacy-peer-deps`。
5. **`Cannot find module 'xxx'`**：包没装上，或装在了别处。检查 `node_modules/xxx` 是否存在、`npm ls xxx` 是否标记为 missing；也可能是全局包路径未在 `NODE_PATH`/`PATH` 中。
6. **原生模块编译失败**：需要 Python、C++ 编译工具链（Windows 上通常是 node-gyp 所需的 Build Tools）。临时可加 `--ignore-scripts`，但会跳过必要编译步骤，不适合长期方案。
7. **Windows 上删除 `node_modules` 报「路径太长」**：可用 `rd /s /q node_modules`，或借助 `rimraf` 之类的工具。
8. **不要随意提交 `node_modules`**：应加入 `.gitignore`；只提交 `package.json` 与 `package-lock.json`。
9. **删除 lock 文件有风险**：团队协作中删 lock 会让所有人的依赖版本漂移。除非确实需要重新解析，否则保留 lock。
10. **参数与行为随版本变化**：npm 6/7/8/9/10 之间行为差异明显（例如 peer 依赖自动安装、`--production` 与 `--omit=dev` 的推荐写法、`cache clear` 与 `cache clean` 的别名）。**以具体版本为准**，可用 `npm help install` 或 `npm config list` 确认。
11. **安全**：安装包会执行第三方脚本（`postinstall`）。对来源不明的包，优先 `--ignore-scripts` 并审查源码；定期 `npm audit`。

```text
报错码速查

  EINTEGRITY   校验和不匹配 → 缓存损坏或源被篡改
               npm cache clean --force 后重装

  EACCES       权限不足 → 全局目录无写权限
               改 prefix 归属或用 nvm，别习惯性 sudo

  ERESOLVE    peer 依赖冲突（npm 7+ 严格）
               读冲突链 → 升级依赖 或 --legacy-peer-deps

  EEXIST       文件已存在 → node_modules 状态错乱
               删 node_modules 重装

  Cannot find module 'xxx'
               包没装上或装错位置 → npm ls xxx 看是否 missing

  编译失败（node-gyp）
               缺 Python/C++ 工具链 → 装 Build Tools 或换预编译包
```

图解说明：

- 报错码是排查的起点：**先认码，再定位**，比盲试参数高效得多。
- EINTEGRITY 与 EEXIST 都属于"状态损坏"，前者还要额外清缓存。
- EACCES 的正解是修目录权限或用版本管理器，长期 `sudo npm install -g` 会留下 root 拥有的文件，之后更麻烦。
- ERESOLVE 是 npm 7+ 的行为变化，老项目升级 npm 后集中爆发，需要对症而非重装。

## 六、小结

- `npm install` 的本质是「解析依赖树 → 下载/取缓存 → 解压到 `node_modules` → 跑生命周期脚本 → 更新 lock」。
- **可复现性靠 `package-lock.json`**：必须提交；CI 用 `npm ci`。
- **生产部署**常用 `npm install --production --omit=dev`，在 root 容器中可能需要 `--unsafe-perm=true --allow-root`，但要意识到其权限风险。
- **依赖错乱的标准解法**：`rm -rf node_modules` →（必要时）`rm package-lock.json` → `npm cache clean --force` → `npm install`，代价是时间与版本漂移，先从最小改动试起。
- 遇到问题先看报错码（`EINTEGRITY` / `EACCES` / `ERESOLVE`），再配合 `npm ls`、`npm explain`、`--verbose` 定位；参数语义随 npm 版本变化，以具体版本为准。

## 相关笔记

- [chrome v8引擎介绍](chrome-v8-engine.md)
- [node.js 与 javascript 的关系](nodejs-and-javascript.md)
- [node.js-windows安装](nodejs-install-windows.md)
- [node.js-环境配置](nodejs-env-setup.md)
