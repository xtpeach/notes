---
title: node.js<npm install>
notebook: 专业技能
section: node.js
source: OneNote 本地全文索引导出
---

# node.js<npm install>

## 一、背景：npm install 在做什么

`npm install` 是 Node.js 开发中最常敲的命令，也是最常出问题的命令。要真正排查它，需要先理解它背后做了什么。

npm 是 Node.js 自带的包管理器（Node Package Manager），负责：

- 从 registry（默认是 npm 官方 registry）下载包及其依赖；
- 解压到 `node_modules`；
- 处理版本解析与依赖冲突；
- 生成/更新 `package-lock.json`；
- 执行包中声明的生命周期脚本（`preinstall` / `install` / `postinstall`）。

一个 `node_modules` 目录之所以动辄几百 MB，是因为 npm 采用**扁平化依赖**：只要版本不冲突，就把依赖直接放在顶层 `node_modules`，冲突的才嵌套到子目录里。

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

### 2.2 `package-lock.json` 的作用

`package-lock.json` 记录**整棵依赖树的精确版本与完整性校验和**。它解决的是「`package.json` 写的是范围，每次 `npm install` 解析出的版本可能不同」的问题。

- 有 lock 文件时，`npm install` 会按 lock 中的精确版本安装，结果可复现；
- 无 lock 文件时，npm 会重新解析，可能装到更新版本，引入意外行为。

实践要点：**lock 文件必须提交到版本库**；CI 中建议使用 `npm ci` 而不是 `npm install`——前者严格按 lock 安装、依赖不一致会直接报错、并且会先删除 `node_modules`，更快更可复现。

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
npm cache clear --force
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

## 六、小结

- `npm install` 的本质是「解析依赖树 → 下载/取缓存 → 解压到 `node_modules` → 跑生命周期脚本 → 更新 lock」。
- **可复现性靠 `package-lock.json`**：必须提交；CI 用 `npm ci`。
- **生产部署**常用 `npm install --production --omit=dev`，在 root 容器中可能需要 `--unsafe-perm=true --allow-root`，但要意识到其权限风险。
- **依赖错乱的标准解法**：`rm -rf node_modules` →（必要时）`rm package-lock.json` → `npm cache clean --force` → `npm install`，代价是时间与版本漂移，先从最小改动试起。
- 遇到问题先看报错码（`EINTEGRITY` / `EACCES` / `ERESOLVE`），再配合 `npm ls`、`npm explain`、`--verbose` 定位；参数语义随 npm 版本变化，以具体版本为准。

## 相关笔记

- [chrome v8引擎介绍](chrome%20v8%E5%BC%95%E6%93%8E%E4%BB%8B%E7%BB%8D.md)
- [node.js 与 javascript 的关系](node.js%20%E4%B8%8E%20javascript%20%E7%9A%84%E5%85%B3%E7%B3%BB.md)
- [node.js-windows安装](node.js-windows%E5%AE%89%E8%A3%85.md)
- [node.js-环境配置](node.js-%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE.md)
