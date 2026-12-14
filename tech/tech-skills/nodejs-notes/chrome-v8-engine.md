---
title: Chrome V8引擎介绍
notebook: 专业技能
section: node.js
source: OneNote 本地全文索引导出
---

# Chrome V8引擎介绍

## 一、背景：V8 是什么

V8 是 Google 开源的、高性能的 JavaScript 引擎。V8 是由 C++ 编写，并用在 Google 开源浏览器 Chrome 中。

Google 的 V8 项目旨在帮助那些 C ++ 开发者在他们的应用程序中使用 V8，以及对 V8 的设计和性能感兴趣的人。本文及其后的文章将介绍 V8，和如何在你的代码中使用 V8，并提供一套 JavaScript benchmarks 来测量 V8 的性能。

一句话概括：**V8 负责把 JavaScript 源码变成能在 CPU 上跑的机器指令，并尽可能快地跑完**。它是 Chrome 的 JS 引擎，也是 Node.js 的 JS 引擎（Node.js 就是「V8 + libuv + 基础模块」的组合），此外还被用于 MongoDB 的 JS 查询支持、Deno、Electron、CouchDB 等大量项目，是目前业界使用最广的 JavaScript 引擎之一。

理解 V8 的价值在于：它决定了 JavaScript 代码的**启动速度、运行速度、内存占用**，也决定了我们在写 JS 时哪些写法是「快写法」、哪些是「慢写法」（例如隐藏类不稳定导致的去优化、闭包与内存泄漏等）。

## 二、V8 的前世今生

V8 是 JavaScript 渲染引擎（更准确地说，是 JavaScript 引擎），第一个版本随着 Chrome 的发布而发布（具体时间为 2008 年 9 月 2 日）。在运行 JavaScript 之前，相比其它的 JavaScript 的引擎转换成字节码或解释执行，V8 将其编译成原生机器码（IA-32, x86-64, ARM, or MIPS CPUs），并且使用了如内联缓存（inline caching）等方法来提高性能。V8 可以独立运行，也可以嵌入到 C++ 应用程序中运行。

随着 Web 技术的快速发展，JavaScript 所要承担的工作也越来越多，早就超越了「表单验证」的范畴，这就更需要快速的解析和执行 JavaScript 脚本。V8 引擎就是为解决这一问题而生，在 Node 中也采用该引擎来解析 JavaScript。

V8 的演进可以粗略分成几个阶段（各阶段的具体版本号以具体版本为准）：

- **早期（2008 年起）**：没有字节码，直接把 AST 编译成机器码（当时称为 Full-codegen + Crankshaft），启动快、运行快，但内存占用高。
- **引入字节码（2017 年前后）**：Ignition 解释器登场，源码先编译成紧凑的 Ignition 字节码，再由 TurboFan 做优化编译，内存占用大幅下降。
- **分层编译（Tiering）**：Sparkplug（基线编译器，非优化）、Maglev（中端优化编译器）、TurboFan（高端优化编译器）逐级接力，兼顾启动速度与峰值性能。
- **现代**：Ignition + Sparkplug + Maglev + TurboFan 的多级流水线成为默认配置，并持续在 GC、并发编译、指针压缩等方面优化。

> 注意：原文提到「V8 放弃了生成字节码阶段的性能优化」——这描述的是 V8 **早期**的设计取向（直接 AST → 机器码）。现在的 V8 早已重新引入了字节码（Ignition），原因是「全量生成机器码」在移动端内存开销过大。阅读老资料时要留意这一点。

## 三、渲染引擎与 WebKit 结构

### 3.1 什么是渲染引擎

渲染引擎：能够将 HTML/CSS/JavaScript 文本及相应的资源文件转换成图像结果。渲染引擎的主要作用是将资源文件转化为用户可见的结果。在浏览器的发展过程中，不同的厂商开发了不同的渲染引擎，如 Trident（IE）、Gecko（FF）、WebKit（Safari、Chrome、Android 浏览器）等。

> 说明：原文中的「Tridend」是 Trident（IE 内核）的笔误，「FF」指 Firefox，「Andriod」是 Android 的笔误。

WebKit 是由苹果 2005 年发起的一个开源项目，引起了众多公司的重视，几年间被很多公司所采用，在移动端更占据了垄断地位。更有甚者，开发出了基于 WebKit 的支持 HTML5 的 web 操作系统（如：Chrome OS、Web OS）。

需要补充的是：Chrome 从早期开始就使用 WebKit 作为渲染引擎的起点，但 2013 年前后 Chrome 将 WebKit 分叉为 **Blink**，此后 Chrome/Edge（Chromium 内核）使用的是 Blink，而 Safari 仍使用 WebKit。

### 3.2 WebKit 的大致结构

WebKit 自下而上大致由以下几层组成：

**操作系统**：是管理和控制计算机硬件与软件资源的计算机程序，是直接运行在「裸机」上的最基本的系统软件，任何其他软件都必须在操作系统的支持下才能运行。WebKit 也是在操作系统上工作的。

**第三方库**：为了 WebKit 提供支持，如图形库、网络库、视频库等。

**WebCore**：是各个浏览器使用的共享部分，包括 HTML 解析器、CSS 解析器、DOM 和 SVG 等。**JavaScriptCore** 是 WebKit 的默认引擎，在谷歌系列产品中被替换为 V8 引擎。**WebKit Ports** 是 WebKit 中的非共享部分，由于平台差异、第三方库和需求的不同等原因，不同的移植导致了 WebKit 不同版本行为不一致，它是不同浏览器性能和功能差异的关键部分。

**WebKit 嵌入式编程接口**：供浏览器调用，与移植密切相关，不同的移植有不同的接口规范。

**测试用例**：包括布局测试用例和性能测试用例，用来验证渲染结果的正确性。

上图中实线框内模块是所有移植的共有部分，虚线框内不同的厂商可以自己实现。

可以把这一层关系记成一张「同心圆」：越靠近内层越通用（WebCore 所有人共享），越靠外越平台相关（Ports 各自实现）。同一个网页在不同浏览器上表现不一致，绝大多数原因都出在 Ports 层以及各自的 JS 引擎上。

## 四、网页渲染流程

上面介绍了渲染引擎的各个模块，那么一张网页，要经历怎样的过程，才能抵达用户面前？

首先是网页内容，输入到 HTML 解析器，HTML 解析器解析，然后构建 DOM 树，在这期间如果遇到 JavaScript 代码则交给 JavaScript 引擎处理；如果来自 CSS 解析器的样式信息，构建一个内部绘图模型。该模型由布局模块计算模型内部各个元素的位置和大小信息，最后由绘图模块完成从该模型到图像的绘制。在网页渲染的过程中，大致可分为下面 3 个阶段。

### 4.1 阶段一：从输入 URL 到生成 DOM 树

- 地址栏输入 URL，WebKit 调用资源加载器加载相应资源；
- 加载器依赖网络模块建立连接，发送请求并接收答复；
- WebKit 接收各种网页或者资源数据，其中某些资源可能同步或异步获取；
- 网页交给 HTML 解析器转变为词语（Token）；
- 解释器根据词语构建节点，形成 DOM 树；
- 如果节点是 JavaScript 代码，调用 JavaScript 引擎解释并执行；
- JavaScript 代码可能会修改 DOM 树结构；
- 如果节点依赖其他资源，如图片、视频等，调用资源加载器加载它们，但这些是异步加载的，不会阻碍当前 DOM 树继续创建；如果是 JavaScript 资源 URL（没有标记异步方式），则需要停止当前 DOM 树创建，直到 JavaScript 加载并被 JavaScript 引擎执行后才继续 DOM 树的创建。

这一阶段里，**阻塞点**是关键：普通 `<script src>` 会阻塞解析（因为脚本可能 `document.write` 改写文档），因此工程上常见的优化手段是把脚本放到 `</body>` 前，或者加上 `defer` / `async` 属性，让下载与解析并行。

### 4.2 阶段二：从 DOM 树到构建 WebKit 绘图上下文

- CSS 文件被 CSS 解释器解释成内部表示（StyleSheet）；
- CSS 解释器完成工作后，在 DOM 树上附加样式信息，生成 RenderObject 树；
- RenderObject 节点在创建的同时，WebKit 会根据网页层次结构构建 RenderLayer 树，同时构建一个虚拟绘图上下文。

换句话说，DOM 树只描述「有什么」，而 RenderObject 树描述「怎么画」：每个需要参与渲染的 DOM 节点对应一个 RenderObject，随后布局（Layout/Reflow）阶段为每个盒子计算出位置和尺寸。

### 4.3 阶段三：绘图上下文内容并呈现图像内容

- 绘图上下文是一个与平台无关的抽象类，它将每个绘图操作桥接到不同的具体实现类，也就是绘图具体实现类；
- 绘图实现类也可能有简单的实现，也可能有复杂的实现，软件渲染、硬件渲染、合成渲染等；
- 绘图实现类将 2D 图形库或者 3D 图形库绘制结果保存，交给浏览器界面进行展示。

现代浏览器还会把图层交给合成线程（Compositor），在主线程不参与的情况下完成滚动、动画等合成操作，这就是为什么 `transform` / `opacity` 动画通常比改 `top` / `left` 更流畅。

## 五、JavaScript 引擎与 V8 的核心机制

### 5.1 为什么 JS 引擎难做

JavaScript 本质上是一种解释型语言，与编译型语言不同的是它需要一边执行一边解析，而编译型语言在执行时已经完成编译。那么对于 JavaScript 这种解释性语言来讲，如何提高解析速度就是当务之急。

为了提高性能，JavaScript 引入了 Java 虚拟机和 C++ 编译器中的众多技术。而一个完整 JavaScript 引擎的执行过程大致流程如下：

```text
源代码 → 抽象语法树（AST）→ 字节码 → JIT → 本地代码
```

一个典型的抽象语法树（AST）就是源码的树形结构表示，例如 `a + b * c` 会被解析为「加法节点（a, 乘法节点（b, c））」，后续所有优化都基于这棵树而不是原始文本。

为了节约将抽象语法树通过 JIT 技术转换成本地代码的时间，V8 放弃了生成字节码阶段的性能优化（早期设计），而通过 Profiler 采集一些信息，来优化本地代码。

### 5.2 V8 的分层编译流水线

现代 V8 的执行路径可以概括为：

```text
JS 源码
  └─ Parser / Scanner → AST
       └─ Ignition（解释器）→ 字节码（Bytecode）       ← 立即可执行，启动最快
            ├─ Sparkplug（基线编译）→ 机器码          ← 快速、几乎不做优化
            ├─ Maglev（中端优化编译）→ 机器码
            └─ TurboFan（高端优化编译）→ 高度优化机器码 ← 依赖类型反馈
```

引擎通过**类型反馈（Type Feedback）**决定是否把某段热点代码交给上层编译器：运行时若发现某函数总是接收数字参数，就会按「数字」特化生成机器码；如果后来传入了字符串，假设被打破，引擎会触发**去优化（Deoptimization）**，丢弃优化代码、退回字节码解释执行。

这解释了一条重要的实践规则：**保持函数参数/对象形状稳定**。例如同一个构造函数不要一会儿加属性一会儿不加，否则隐藏类会分裂，优化编译的收益会不断被去优化吃掉。

### 5.3 内联缓存与隐藏类

- **隐藏类（Hidden Class / Shape / Map）**：V8 不是给每个对象存一份属性字典，而是把「属性名 + 偏移量」的结构描述抽成共享的隐藏类。结构相同的对象共享同一个隐藏类，属性访问就能直接按偏移量读内存，而不是查哈希表。
- **内联缓存（Inline Caching，IC）**：在属性访问、函数调用等位置记住上一次的实际类型，下次直接走快速路径。若 IC 记录的类型与实际不符，则进入慢路径并更新反馈。

两者配合，让动态语言也能获得接近静态语言的访问速度。这也是为什么「先在构造函数里把所有属性初始化好，再逐个添加」通常比「到处随机 `obj.x = ...`」更快。

### 5.4 内存管理与垃圾回收

V8 采用分代式垃圾回收，堆大致分为：

- **新生代（New Space）**：存放刚创建的小对象，用 Scavenge（复制算法）快速回收，存活对象会晋升到老生代。
- **老生代（Old Space）**：存放存活时间长的对象，用标记-清除（Mark-Sweep）与标记-整理（Mark-Compact），并配合增量标记（Incremental Marking）与并发标记减少停顿。

关键实践结论：**短生命周期对象很便宜，长生命周期对象很贵**。频繁创建大对象、保留不必要的引用（全局数组、未清理的闭包、事件监听未移除）都会触发更频繁的 GC，表现为应用周期性卡顿。

### 5.5 嵌入与隔离

V8 的嵌入模型建立在几个概念上（具体 API 以具体版本为准）：

- **Isolate（隔离区）**：一个独立的 V8 虚拟机实例，拥有自己的堆和垃圾回收器。多线程下通常一线程一 Isolate。
- **Context（上下文）**：一个全局对象与内建对象的容器，同一个 Isolate 中可以有多个 Context（类似浏览器的同源隔离）。
- **Handle Scope（句柄作用域）**：GC 会移动对象，因此 C++ 侧不能直接持有裸指针，必须通过句柄引用，句柄作用域负责批量释放。
- **Template / Extension**：用于把 C++ 函数和对象注入到 JS 世界，实现双向互操作。

## 六、典型示例

### 6.1 在 Node.js 中观察 V8

```bash
# 查看当前 Node.js 内置的 V8 版本
node -p "process.versions.v8"
# 输出示例：11.3.244.8  （数值随 Node 版本变化）

# 查看 V8 支持的命令行开关
node --v8-options | head -50
```

`--v8-options` 会列出大量以 `--` 开头的 V8 开关，它们用于调试与性能诊断，日常开发中较少使用，具体开关集合以具体版本为准。

### 6.2 用 `--trace-opt` / `--trace-deopt` 观察编译行为

```bash
node --trace-opt --trace-deopt demo.js
```

```js
// demo.js
function add(a, b) {
  return a + b;
}

for (let i = 0; i < 100000; i++) {
  add(i, i); // 一直是数字 → 会被 TurboFan 优化
}

add('x', 'y'); // 类型突变 → 触发去优化（deopt）
console.log('done');
```

运行后输出中会出现类似 `[marking ... for optimization]`、`[completed optimizing ...]`、`[bailout (kind: deopt-soft, reason: ...)]` 的日志（具体措辞随版本变化）。这正是「类型稳定才快」的直观证据。

### 6.3 用 d8 做引擎级实验

V8 自带一个命令行 shell 叫 `d8`（随 V8 源码构建产物提供），可以执行 JS 并使用引擎内部开关：

```bash
# 打印生成的字节码
d8 --print-bytecode demo.js

# 打印优化/去优化轨迹
d8 --trace-opt --trace-deopt demo.js

# 打印 GC 事件
d8 --trace-gc demo.js
```

`d8` 一般只在自编译 V8 或使用引擎调试构建时才有，普通业务开发用 Node.js 的对应开关即可。

### 6.4 内存问题排查

```bash
# 调整老生代上限（单位 MB），具体可用范围以具体版本为准
node --max-old-space-size=4096 app.js

# 打印 GC 日志
node --trace-gc app.js
```

## 七、常见问题与注意事项

1. **「V8 是不是把所有代码都编译成机器码？」** 不是。现代 V8 是解释 + 分层 JIT 的组合，只有热点代码才会被高度优化。
2. **为什么同样的代码第二次跑更快？** 第一次执行时引擎还在收集类型反馈、填充内联缓存；第二次可能已经命中优化代码。此外 JIT 的预热（warm-up）也意味着**基准测试必须预热**，否则测的是解释器速度。
3. **`delete obj.prop` 为什么慢？** 它会破坏对象的隐藏类结构，通常导致对象变成字典模式（慢属性）。实践中用 `obj.prop = undefined` 或直接置空结构体替代。
4. **性能调优不要凭直觉。** 先用 `--prof` / `--cpu-prof`、Chrome DevTools Performance 面板或 `clinic` 等工具定位热点，再动手改。
5. **不要迷信「V8 魔法」。** 微优化（位运算代替乘除、`for` 代替 `forEach`）在绝大多数业务场景收益可忽略；真正影响性能的是 I/O、算法复杂度、内存分配频率与 DOM 操作。
6. **浏览器兼容性**：不同浏览器 JS 引擎不同（V8 / JavaScriptCore / SpiderMonkey），引擎层面的行为（性能、GC 暂停）差异明显，但语义必须遵循 ECMAScript 规范；测试时不要只在 Chrome 上验证。
7. **老资料要交叉验证**：V8 内部实现变化极快，本文涉及的编译器名称、开关、默认值均可能随版本变化，实际使用请以具体版本为准。

## 八、小结

- V8 是 Google 用 C++ 编写的高性能 JavaScript 引擎，2008 年随 Chrome 首发，现服务于 Chrome、Node.js、Deno、Electron 等大量项目。
- 在浏览器里，渲染引擎负责把 HTML/CSS/JS 变成图像，WebKit 由操作系统、第三方库、WebCore、JavaScriptCore（或 V8）、WebKit Ports、嵌入式接口与测试用例构成；网页渲染分为「URL → DOM 树 → 绘图上下文 → 图像」三个阶段。
- JS 引擎的执行链路是「源码 → AST → 字节码 → JIT → 本地代码」，V8 用 Ignition/Sparkplug/Maglev/TurboFan 分层编译，配合隐藏类、内联缓存与分代 GC 获得高性能。
- 写高性能 JS 的核心原则是：**保持类型与对象形状稳定、减少长生命周期引用、热点逻辑才值得优化**，并且始终先测量再优化。

## 相关笔记

- [node.js 与 javascript 的关系](nodejs-and-javascript.md)
- [node.js-npm install](nodejs-npm-install.md)
- [node.js-windows安装](nodejs-install-windows.md)
- [node.js-环境配置](nodejs-env-setup.md)
