---
title: node.js 与 JavaScript 的关系
notebook: 专业技能
section: node.js
source: OneNote 本地全文索引导出
---

# node.js 与 JavaScript 的关系

## 一、背景：一句话定义

node.js 是一个基于 Chrome V8 引擎的 JavaScript 运行时环境。

这句话里有三个关键词：**基于 Chrome V8 引擎**、**JavaScript**、**运行时环境**。理解它们之间的关系，就是理解 Node.js 的全部定位。

- **JavaScript** 是一门编程语言，标准由 ECMAScript（ECMA-262）规范定义。
- **V8** 是执行这门语言的引擎，负责把源码变成机器指令。
- **Node.js** 不是语言，也不是新语法，而是一个**让 JavaScript 能在浏览器之外运行的宿主环境（host）**。

历史上 JavaScript 只能跑在浏览器里，能力被沙箱严格限制（不能读写文件、不能监听端口、不能起子进程）。Node.js 的出现，把 JavaScript 从「网页脚本」解放成了**通用服务端语言**：同一门语言既能写前端，也能写后端、命令行工具、桌面应用（Electron）、爬虫、构建工具链（Webpack/Vite/ESLint 全是 Node 写的）。

## 二、核心概念：语言、引擎、运行时、宿主

### 2.1 ECMAScript 与 JavaScript 的关系

日常说的「JavaScript」其实包含两部分：

- **语言本身**：由 ECMAScript 规范定义，包括语法、类型、运算符、对象模型、`Promise`、模块等。ES5、ES2015（ES6）、ES2020 等指的是规范的版本。
- **宿主提供的 API**：浏览器提供 DOM、BOM、WebGL、`fetch`、定时器；Node.js 提供 `fs`、`path`、`http`、`net`、`child_process`、`crypto` 等。

也就是说，**语言能力由规范决定，能做什么由宿主决定**。`document.getElementById` 在 Node.js 里不存在，`require('fs')` 在浏览器里（无打包工具时）也不存在，这都不是语言问题，而是宿主问题。

### 2.2 V8 的角色

V8 只负责「执行语言」这一件事：解析、编译、优化、垃圾回收。它不提供文件、网络、定时器等能力。Node.js 把 V8 嵌入进来，再叠加 libuv（事件循环、异步 I/O、线程池）和一层 C++ 绑定（把操作系统能力暴露成 JS API），才构成完整的运行时。

可以粗略地写成：

```text
JavaScript 源码
      │
      ▼
   V8 引擎  ← 语法/执行/内存管理
      │
      ▼
   Node.js 绑定层（C++）  ← fs / net / http / crypto 等 API
      │
      ▼
   libuv  ← 事件循环、异步 I/O、线程池、跨平台封装
      │
      ▼
   操作系统
```

### 2.3 运行时环境（Runtime）到底加了什么

Node.js 在 V8 之上额外提供：

1. **模块系统**：CommonJS（`require` / `module.exports`）以及 ES Modules（`import` / `export`，需 `.mjs` 或 `package.json` 中设置 `type: "module"`，具体行为以具体版本为准）。
2. **核心模块**：`fs`、`path`、`os`、`http`、`https`、`net`、`stream`、`events`、`crypto`、`zlib`、`child_process`、`worker_threads` 等。
3. **事件循环**：由 libuv 驱动的异步模型，是 Node 高并发能力的来源。
4. **进程与系统能力**：`process` 全局对象、环境变量、信号、工作目录、退出码等。
5. **二进制与 Buffer**：`Buffer` 用来处理原始字节，弥补 JS 字符串只适合文本的短板。
6. **npm 生态**：世界上最大的包仓库之一，几乎所有需求都有现成包。

### 2.4 「Node.js 是 JS 吗」——常见的身份误解

- Node.js **不是** JavaScript 的一个版本或方言。写 `node app.js` 时，被执行的仍是标准 JavaScript，只是宿主换成了 Node。
- Node.js **不是**「V8 的封装」那么简单。V8 只管执行，I/O 与事件循环完全由 Node 自己实现，这部分是 Node 的核心价值。
- Node.js **不是**「单线程」那么简单：JS 主线程是单线程，但 libuv 内部有线程池处理文件 I/O、DNS、加密等阻塞操作；`worker_threads` 还能真正起多线程；`child_process` 则直接开子进程。

## 三、详细机制

### 3.1 同一段 JS，两种宿主

下面这段代码在浏览器和 Node.js 中的结果完全不同：

```js
console.log(typeof window);      // 浏览器: "object"；Node.js: "undefined"
console.log(typeof document);    // 浏览器: "object"；Node.js: "undefined"
console.log(typeof process);     // 浏览器: "undefined"；Node.js: "object"
console.log(typeof require);     // Node.js (CommonJS): "function"；浏览器原生 ESM 下: "undefined"
```

这说明：**同一个语言、同一套语法，在不同宿主中可用的全局对象不同**。判别当前宿主常用的写法：

```js
const isNode =
  typeof process !== 'undefined' &&
  process.versions != null &&
  process.versions.node != null;
```

### 3.2 Node.js 的全局对象不是 `window`

浏览器里全局对象是 `window`（等价于 `globalThis`），Node.js 里是 `global`（也等价于 `globalThis`）。此外 Node 顶层作用域是**模块作用域**而非全局作用域：用 `var` 声明的变量不会挂到 `global` 上，这在写通用库时是个常见的坑。

```js
// a.js
var x = 1;
console.log(global.x); // undefined（var 在模块作用域内，不是全局属性）
console.log(globalThis.x); // undefined
```

### 3.3 模块系统差异

CommonJS 是 Node.js 长期以来的默认模块格式：

```js
// math.js
function add(a, b) { return a + b; }
module.exports = { add };

// app.js
const { add } = require('./math');
console.log(add(1, 2)); // 3
```

ES Modules 则是规范标准，Node.js 也支持：

```js
// math.mjs
export function add(a, b) { return a + b; }

// app.mjs
import { add } from './math.mjs';
console.log(add(1, 2)); // 3
```

两者关键差别：

| 维度 | CommonJS | ES Modules |
| --- | --- | --- |
| 关键字 | `require` / `module.exports` | `import` / `export` |
| 加载时机 | 运行时同步加载 | 静态分析、异步加载 |
| `this` 顶层 | 模块对象 `module.exports` | `undefined` |
| 严格模式 | 默认非严格 | 默认严格 |
| 文件扩展名 | `.js` | `.mjs`，或 `package.json` 中 `"type": "module"` 的 `.js` |

两者可以互操作（ESM 中 `import` CJS 模块通常可行，反过来需要动态 `import()`），具体边界行为以具体版本为准。

### 3.4 事件循环：Node.js 的「独门武器」

Node.js 靠事件循环在单线程上实现高并发。一次 I/O 的大致流程：

```text
JS 调用 fs.readFile
   → 交给 libuv（文件 I/O 走线程池）
   → 主线程继续执行后续代码
   → I/O 完成，libuv 把回调放进事件队列
   → 事件循环在合适的阶段取出回调，执行
```

事件循环的阶段（简化版，顺序按 libuv 规范）：

1. **timers**：执行 `setTimeout` / `setInterval` 到期的回调；
2. **pending callbacks**：执行上一轮遗留的某些系统回调；
3. **poll**：取 I/O 完成回调，无回调时按需阻塞等待；
4. **check**：执行 `setImmediate` 回调；
5. **close callbacks**：执行 `socket.on('close')` 之类。

在每个阶段切换之间，Node.js 还会清空微任务队列（`process.nextTick` 与 `Promise.then`）。因此：

```js
setTimeout(() => console.log('1 timer'), 0);
setImmediate(() => console.log('2 immediate'));
Promise.resolve().then(() => console.log('3 microtask'));
process.nextTick(() => console.log('4 nextTick'));
```

典型输出（顺序的前两项在文件主模块中是不确定的，取决于启动耗时）：

```text
4 nextTick
3 microtask
1 timer
2 immediate
```

要点：**`process.nextTick` 优先于 Promise 微任务，两者都优先于宏任务**；`setTimeout(0)` 与 `setImmediate` 的先后在主模块中不确定，在 I/O 回调内 `setImmediate` 通常先执行。

### 3.5 异步编程的三个阶段

Node.js 的写法经历了「回调 → Promise → async/await」的演进，但三者底层仍是同一套事件循环：

```js
const fs = require('fs');

// 1. 回调（callback）
fs.readFile('a.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log('回调:', data);
});

// 2. Promise
const p = new Promise((resolve, reject) => {
  fs.readFile('a.txt', 'utf8', (err, data) => (err ? reject(err) : resolve(data)));
});
p.then((data) => console.log('Promise:', data)).catch(console.error);

// 3. async/await（推荐）
async function main() {
  try {
    const data = await fs.promises.readFile('a.txt', 'utf8');
    console.log('await:', data);
  } catch (e) {
    console.error(e);
  }
}
main();
```

Node.js 现代版本提供了 `fs.promises` 版本的 API（如 `fs.promises.readFile`），让回调 API 不用手写 Promise 包装。

## 四、典型示例

### 4.1 环境自检

```bash
node -v          # 查看 Node.js 版本，如 v20.11.0
npm -v           # 查看 npm 版本
node -p "process.versions"   # 打印 Node/V8/openssl 等依赖版本
node -p "process.platform"   # win32 / linux / darwin
```

输出中的 `v8` 字段就是内置 V8 引擎的版本，这体现了「Node.js 基于 V8」。

### 4.2 同一门语言，前后端复用

前端校验逻辑（浏览器）：

```js
export function isValidEmail(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

后端校验逻辑（Node.js）完全相同，直接 import 同一个文件即可。这种**同构（isomorphic）代码**是 Node.js 生态最重要的收益之一：数据模型、校验规则、工具函数只写一份。

### 4.3 一个最小的 HTTP 服务

```js
// server.js
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
  res.end('Hello from Node.js\n');
});

server.listen(3000, () => {
  console.log('服务已启动: http://localhost:3000');
});
```

```bash
node server.js
# 输出：服务已启动: http://localhost:3000
# 浏览器访问可见 Hello from Node.js
```

注意：这段代码里**没有任何「多线程」**，但它能同时处理成千上万个连接——这是事件循环 + 非阻塞 I/O 的功劳。

### 4.4 同步 vs 异步的性能差异

```js
const fs = require('fs');

console.time('sync');
for (let i = 0; i < 100; i++) fs.readFileSync('a.txt'); // 阻塞主线程
console.timeEnd('sync');

console.time('async');
let done = 0;
for (let i = 0; i < 100; i++) {
  fs.readFile('a.txt', () => {
    if (++done === 100) console.timeEnd('async');
  });
}
```

同步版本会卡死主线程，期间无法处理任何其他请求；异步版本把 I/O 丢给线程池，主线程始终可响应。除启动脚本、CLI 工具外，**服务端代码应一律使用异步 API**。

## 五、常见问题与注意事项

1. **「Node.js 就是 V8？」** 不是。V8 只负责执行 JS，Node.js 负责 I/O、事件循环、模块与生态。
2. **「Node.js 是单线程，不适合 CPU 密集型？」** 对也不对。JS 执行是单线程，CPU 密集任务会阻塞事件循环；但可用 `worker_threads`、`child_process` 或把计算交给原生扩展来绕开。不要在主线程里做长时同步计算。
3. **「为什么浏览器里能跑的代码在 Node 里报错？」** 通常是用了 DOM/BOM API（`window`、`document`、`localStorage`）。Node 里对应能力要用 `fs`、全局对象、`fs/promises` 等替代；前端库在 Node 中运行往往需要 jsdom 这类模拟环境。
4. **「为什么 Node 里不能直接用 `import`？」** 取决于模块配置：需要 `.mjs` 扩展名或在 `package.json` 设置 `"type": "module"`；`.js` 默认按 CommonJS 处理（以具体版本为准）。
5. **版本与 API 差异**：Node.js 版本迭代快，部分 API（如 `fs` 的 promisify 形式、`node:` 前缀模块、实验性特性）随版本变化。生产环境建议用 LTS 版本，并在升级前跑一遍测试。判断 API 是否可用，可查阅对应版本文档或用 `node -p "process.versions.node"` 确认后核对。
6. **不要阻塞事件循环**：避免在请求处理路径上使用 `*Sync` 系列 API（`fs.readFileSync`、`crypto.pbkdf2Sync` 等）和大循环；否则所有并发请求都会被拖慢。
7. **Node.js 与浏览器仍存在规范差异**：例如 `EventTarget`/`fetch`/`AbortController` 在较新 Node.js 版本中已可用，但具体实现与浏览器不完全一致；跨端代码要做条件判断与测试。
8. **命名**：官方写法是 Node.js（早期写作 NodeJS），社区口语常直接说 node；npm 是 Node.js 自带的包管理器，不是 Node.js 的一部分，而是配套工具。

## 六、小结

- Node.js 是**基于 Chrome V8 引擎的 JavaScript 运行时环境**，让 JavaScript 可以在浏览器之外运行。
- 三层关系要分清：**ECMAScript 定义语言** → **V8 执行语言** → **Node.js 提供宿主 API、模块系统与事件循环**。
- 语法与语言特性在两端通用；DOM/BOM 是浏览器的能力，`fs`/`http`/`process` 是 Node.js 的能力。
- Node.js 的高性能来自 libuv 事件循环与异步 I/O，代价是「主线程不能被阻塞」这条铁律。
- 实践建议：用 LTS 版本、优先 async/await、避免同步阻塞 API、做 CPU 密集任务时考虑 worker 或子进程，跨端代码注意宿主差异。

## 相关笔记

- [chrome v8引擎介绍](chrome%20v8%E5%BC%95%E6%93%8E%E4%BB%8B%E7%BB%8D.md)
- [node.js-npm install](node.js-npm%20install.md)
- [node.js-windows安装](node.js-windows%E5%AE%89%E8%A3%85.md)
- [node.js-环境配置](node.js-%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE.md)
