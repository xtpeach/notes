---
title: JavaScript<高级程序设计>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<高级程序设计>

> **一句话**：这本书把 JavaScript 拆成「语言机制」（第 1～7 章）与「浏览器宿主」（第 8～25 章）两条线；前者决定代码上限，后者决定能不能真正和页面打交道。

## 一、背景与定位

本篇是对《JavaScript 高级程序设计》（Professional JavaScript for Web Developers）全书知识体系的整理。原始笔记按章节顺序记录了每一章的简介，本篇在此基础上把全书串成一条完整的学习主线，并补充每章的核心概念、关键 API 与实践要点，作为查漏补缺和复习的索引。

这本书的定位是：**面向已经会写 JavaScript、但希望把语言原理和浏览器机制真正搞清楚的开发者**。它不是入门教程，而是一本「把零散经验系统化」的参考书。全书围绕两条主线展开：

- **语言本身**：语法、类型、作用域、引用类型、面向对象、函数表达式、闭包、继承；
- **宿主环境**：BOM、DOM、事件、表单、Canvas、HTML5 API、Ajax、客户端存储。

```mermaid
flowchart TD
    A["浏览器中的 JavaScript"] --> B["ECMAScript<br/>语言规范（ECMA-262）"]
    A --> C["DOM<br/>W3C 标准：文档节点树"]
    A --> D["BOM<br/>无统一标准：window / location / navigator / history"]
    B --> B1["语法与类型"]
    B --> B2["作用域与内存"]
    B --> B3["引用类型"]
    B --> B4["对象、原型、继承"]
    B --> B5["函数表达式与闭包"]
    C --> C1["Node 节点层次"]
    C --> C2["Document / Element / Text"]
    C --> C3["DOM2/DOM3 扩展"]
    D --> D1["与浏览器自身交互"]
    D --> D2["各浏览器实现差异大"]
```

图解说明：

- 「JavaScript = ECMAScript + DOM + BOM」是全书的地基：ECMAScript 讲语言，DOM 讲文档，BOM 讲浏览器窗口。
- DOM 有 W3C 标准可依，BOM 长期没有规范，所以浏览器兼容性问题主要出在 BOM 一侧。
- 这张图同时也是全书章节的索引：第 1～7 章对应左边的语言分支，第 8～25 章对应右边的宿主分支。

涉及版本敏感内容时以具体版本为准。书中以 ES3/ES5 为基准描述，部分章节（E4X、XML、XSLT）所依赖的技术在现代浏览器中已经边缘化，复习时应把重点放在语言原理与仍在广泛使用的宿主 API 上。

---

## 二、第一部分：语言基础（第 1～5 章）

### 第一章「JavaScript 简介」

讲述了 JavaScript 的起源：因何而生，如何发展，现状如何。设计的概念主要有 JavaScript 与 ECMAScript 之间的关系、DOM（Document Object Model，文档对象模型）、BOM（Browser Object Model，浏览器对象模型）。此外，还将讨论 ECMA（European Computer Manufacturer's Association，欧洲计算机制造协会）和 W3C（World Wide Web Consortium，万维网联盟）制定的一些相关标准。

要点：

- **JavaScript ≠ ECMAScript**。ECMAScript 是语言规范（由 ECMA-262 定义），JavaScript 是其最主流的实现之一；浏览器中的 JavaScript = ECMAScript + DOM + BOM。
- **DOM** 由 W3C 制定，把 HTML/XML 文档映射成一棵节点树，脚本通过这棵树读写文档结构、内容和样式。
- **BOM** 没有统一标准，主要描述 `window`、`navigator`、`location`、`screen`、`history` 等与浏览器自身交互的对象，因此各浏览器实现差异较大。
- 早期各浏览器各自为政，催生了「浏览器兼容性」这个长期困扰前端的问题，也是后面「客户端检测」一章存在的原因。

### 第二章「在 HTML 中使用 JavaScript」

介绍如何在 HTML 中使用 JavaScript 创建动态网页。这一章不仅展示了在网页中嵌入 JavaScript 的各种方式，还讨论了 JavaScript 内容类型（content-type）及其与 `<script>` 元素的关系。

要点：

- `<script>` 元素的主要属性：`src`（外部文件 URL）、`type`（内容类型，默认可省略）、`defer`（延迟到文档解析完成后按顺序执行）、`async`（下载完立即异步执行，不保证顺序）。
- 脚本放在 `<head>` 中会阻塞页面渲染，因此通常建议放在 `<body>` 末尾，或配合 `defer` 使用。
- 内联脚本与外部脚本的取舍：外部脚本可缓存、可维护、可并行下载，通常优先。
- `<noscript>` 用于在浏览器不支持或禁用脚本时给出替代内容。

```html
<!-- 推荐：外部脚本 + defer -->
<script src="app.js" defer></script>

<!-- 需要尽早独立执行的统计/广告脚本 -->
<script src="analytics.js" async></script>
```

### 第三章「基本概念」

讨论了 JavaScript 语言的基本概念，包括语法和流控制语句。这一章也分析了 JavaScript 与其他基于 C 的语言在语法上的相同和不同之处，还介绍了内置操作符的类型转换问题。

要点：

- **语法基础**：区分大小写、标识符规则、语句以分号结尾（ASI 自动分号插入机制会在特定位置补分号，是常见的隐蔽 bug 来源）、严格模式 `"use strict"`。
- **数据类型**：`Undefined`、`Null`、`Boolean`、`Number`、`String`、`Object`（ES6 起还有 `Symbol` 与 `BigInt`）。`typeof` 用于检测基本类型，`null` 的 `typeof` 结果是 `"object"`，属于历史遗留。
- **数值**：`NaN` 参与任何比较都返回 `false`，判断必须用 `isNaN()`；浮点数存在精度问题（如 `0.1 + 0.2 !== 0.3`）。
- **类型转换**：`Number()`、`parseInt()`（ES5 起支持第二个参数指定进制）、`parseFloat()`、`String()`、`toString()`；`null`/`undefined` 没有 `toString()` 方法。
- **操作符与流控制**：算术、位、关系、相等（`==` 会做类型转换，`===` 不转换）、赋值、条件、逗号；`if`、`do-while`、`while`、`for`、`for-in`、`label`、`break`/`continue`、`switch`（条件用全等比较）。
- **函数**：参数通过 `arguments` 对象访问（类数组、非数组），不存在函数重载（后定义的同名函数覆盖先定义的）；ES6 起支持默认参数、剩余参数与解构。

### 第四章「变量、作用域和内存问题」

探讨了 JavaScript 如何处理其松散类型的变量。这一章还讨论了原始值和引用值之间的差别，以及与变量有关的执行环境的相应内容。最后，通过介绍 JavaScript 的垃圾收集机制，解释了变量在退出作用域时释放其内存的问题。

要点：

- **基本类型值**（`Undefined`、`Null`、`Boolean`、`Number`、`String`、`Symbol`）按值访问，**引用类型值**按引用访问；复制时基本类型复制一份副本，引用类型复制的是指针。
- **执行环境（execution context）**与**作用域链（scope chain）**：内部环境可以访问外部环境的变量，反之不行；`with` 与 `try-catch` 的 `catch` 块会延长作用域链。
- **变量提升**：`var` 声明会被提升到函数顶部（声明提升但赋值不提升）；`let`/`const`（ES6）存在暂时性死区（TDZ）。
- **垃圾收集**：主流策略是**标记清除（mark-and-sweep）**，早期还有**引用计数（reference counting）**（无法处理循环引用）。管理内存的实践原则：解除不再使用的引用、避免意外的全局变量、及时解除事件监听器与定时器、避免闭包长期持有大对象。

### 第五章「引用类型」

详尽介绍了 JavaScript 内置的所有引用类型，如 `Object` 和 `Array`。这一章对 ECMA-262 规范中描述的每一种引用类型既做了理论上的阐释，又从浏览器实现的角度给出了介绍。

要点：

- **`Object`**：对象字面量、`new Object()`、`Object.keys()`、`hasOwnProperty()`、访问属性的点号与方括号表示法。
- **`Array`**：`Array.isArray()`、`length` 的可写特性、栈/队列方法（`push`/`pop`/`shift`/`unshift`）、重排序（`sort` 默认按字符串比较）、操作方法（`concat`/`slice`/`splice`）、位置方法（`indexOf`/`lastIndexOf`）、迭代方法（`every`/`filter`/`forEach`/`map`/`some`）、归并（`reduce`/`reduceRight`）。
- **`Date`**：`Date.now()`、`getFullYear()` 等取值方法、`Date.parse()` 与 `Date.UTC()`。
- **`RegExp`**：字面量与构造函数两种创建方式、`exec()`（返回带 `index` 的数组）与 `test()`、`lastIndex` 与全局标志 `g` 的副作用。
- **基本包装类型**：`Boolean`、`Number`、`String`——每当读取基本类型值时，后台会自动创建对应的包装对象，这就是为什么 `"abc".length` 可用；**不要**显式用 `new String()` 等创建对象（`typeof` 会变成 `"object"`，比较也会出问题）。
- **单体内置对象**：`Global`（`encodeURI`/`encodeURIComponent`、`eval`）与 `Math`（`min`/`max`/`round`/`random` 等）。

```js
// sort 默认按字符串比较，必须提供比较函数
var nums = [10, 1, 5, 20];
nums.sort();                          // [1, 10, 20, 5]  ← 按字符串
nums.sort(function (a, b) { return a - b; });   // [1, 5, 10, 20]
```

---

```mermaid
flowchart LR
    C1["第 1 章 简介<br/>JS = ES + DOM + BOM"] --> C2["第 2 章 在 HTML 中使用<br/>&lt;script&gt; / defer / async"]
    C2 --> C3["第 3 章 基本概念<br/>语法、类型、操作符、语句"]
    C3 --> C4["第 4 章 变量、作用域与内存<br/>值模型、作用域链、GC"]
    C4 --> C5["第 5 章 引用类型<br/>Object / Array / Date / RegExp / 包装类型"]
    C5 --> C6["第 6 章 面向对象<br/>属性、原型、继承"]
    C6 --> C7["第 7 章 函数表达式<br/>闭包、this、模块模式"]
    C3 -.->|贯穿全书的坑| X["类型转换、== 与 ===、ASI"]
    C4 -.->|闭包与 GC 的前提| C7
```

图解说明：

- 前五章是严格递进的：不懂类型与作用域，第五章的引用类型和第七章的闭包就只是背概念。
- 第 3 章的隐式类型转换与第 4 章的变量提升是「日常 bug 两大来源」，值得反复回看。
- 第四章的作用域链是第七章闭包的前置知识，两章最好连着复习。

## 三、第二部分：面向对象与函数（第 6～7 章）

### 第六章「面向对象的程序设计」

讲述了在 JavaScript 中如何实现面向对象的程序设计。由于 JavaScript 没有类的概念，因此这一章从对象创建和继承的层面上展示了一些流行的技术。此外，这一章还讲解了函数原型的概念，并对函数原型与整个面向对象方法的关系进行了探讨。

要点：

- **理解对象**：属性类型——数据属性（`[[Configurable]]`/`[[Enumerable]]`/`[[Writable]]`/`[[Value]]`）与访问器属性（`[[Get]]`/`[[Set]]`）；`Object.defineProperty()`、`Object.defineProperties()`、`Object.getOwnPropertyDescriptor()`。
- **创建对象**：工厂模式、构造函数模式（`new` 的四个步骤、`constructor` 与 `instanceof`）、原型模式（`prototype`、`[[Prototype]]`、`isPrototypeOf()`、`Object.getPrototypeOf()`、原型动态性、原生对象原型）、组合模式、动态原型模式、寄生构造函数模式、稳妥构造函数模式。
- **继承**：原型链、借用构造函数、组合继承、原型式继承（`Object.create()`）、寄生式继承、寄生组合式继承。
- **ES6 的 `class`** 是原型机制的语法糖，不引入新的继承模型。

```text
原型链：属性查找沿 [[Prototype]] 一路上溯

  var p = new Person("Nicholas");

  p                ──▶ Person.prototype ──▶ Object.prototype ──▶ null
  │  [[Prototype]]      │  constructor ──▶ Person（函数）
  │  name: "Nicholas"   │  sayName: fn
  │  （实例自有属性）    │
  └─ 读 p.sayName → 本对象没有 → 沿 [[Prototype]] 找到 Person.prototype

  写 p.name = "Greg" → 只在实例上新增/覆盖属性，不会改原型（读是委托，写是遮蔽）

  六种继承方式（由弱到强）：
    原型链 → 借用构造函数 → 组合继承 → 原型式 → 寄生式 → 寄生组合式（最常用）
```

图解说明：

- 「读属性」是沿原型链逐级委托查找，「写属性」只作用于实例本身，这是原型机制最容易混淆的一点。
- 组合继承与寄生组合式继承的差别在于「是否重复调用父构造函数」，后者避免了多余的实例属性。
- ES6 的 `class` 只是这套机制的语法糖，底层仍是 `[[Prototype]]` 委托。

### 第七章「函数表达式」

集中介绍了 JavaScript 中最为强大的一个特性——函数表达式。相关的内容涉及闭包、`this` 对象的角色、模块模式和创建私有对象成员等。

要点：

- **函数声明与函数表达式**：声明会提升，表达式不会（变量名提升但值为 `undefined`）；递归用命名函数表达式，避免使用 `arguments.callee`（严格模式下禁用）。
- **闭包（closure）**：指有权访问另一个函数作用域中变量的函数。闭包会把外部函数的变量对象保留在内存中，因此**过度使用可能导致内存占用上升**。
- **`this` 对象**：`this` 在**调用时**绑定，取决于调用方式——全局调用指向全局对象、方法调用指向该对象、构造函数调用指向新实例、`call`/`apply`/`bind` 显式指定。闭包中的 `this` 不会自动继承外层函数的 `this`（除非使用箭头函数），这是最常见的坑。
- **模仿块级作用域**（IIFE）：`(function () { /* ... */ })();`，用立即执行函数避免污染全局。
- **私有变量**：函数参数与局部变量天然是私有的；对外暴露的特权方法通过闭包访问它们。
- **模块模式（module pattern）**：把私有变量、函数与特权方法封装在一个立即执行函数里，只返回需要公开的接口。
- **模块增强模式**：在模块模式基础上对返回对象再增强，适合需要先创建对象再扩展的场景。

```js
// 模块模式：计数器，count 是私有的
var counter = (function () {
  var count = 0;

  return {
    increment: function () { return ++count; },
    decrement: function () { return --count; },
    getCount:  function () { return count; }
  };
})();

counter.increment();   // 1
counter.count;         // undefined —— 外部无法直接访问
```

---

## 四、第三部分：浏览器环境（第 8～15 章）

### 第八章「BOM」

介绍 BOM（Browser Object Model，浏览器对象模型），即负责处理与浏览器自身有关的交互操作的对象集合。这一章全面介绍了每一个 BOM 对象，包括 `window`、`document`、`location`、`navigator` 和 `screen`。

要点：

- **`window`**：既是全局对象也是浏览器窗口实例；`window.open()` / `close()`、`setTimeout` / `setInterval` / `clearTimeout` / `clearInterval`、`alert` / `confirm` / `prompt`。
- **`location`**：`href`（完整 URL）、`protocol`、`host`、`hostname`、`port`、`pathname`、`search`、`hash`；`assign()` / `replace()` / `reload()`。
- **`navigator`**：`userAgent`、`platform`、`plugins` 等，主要用于客户端检测（现代开发中应优先做特性检测）。
- **`screen`**：屏幕尺寸与颜色深度信息，用得较少。
- **`history`**：`go()`、`back()`、`forward()`、`length`，以及 HTML5 的 `pushState()` / `replaceState()`（见第十六章）。

```mermaid
flowchart TD
    W["window（全局对象 + 浏览器窗口）"] --> D["document<br/>文档，DOM 入口"]
    W --> L["location<br/>URL 解析与跳转"]
    W --> N["navigator<br/>userAgent / platform / plugins"]
    W --> S["screen<br/>屏幕尺寸与色深"]
    W --> H["history<br/>go / back / forward / pushState"]
    W --> T["定时器<br/>setTimeout / setInterval"]
    W --> DLG["对话框<br/>alert / confirm / prompt"]
    L --> L1["href / protocol / host / pathname / search / hash"]
    L --> L2["assign() 跳转 / replace() 替换 / reload() 重载"]
    H --> H1["pushState / replaceState → SPA 路由基础"]
```

图解说明：

- `window` 是 BOM 的根：既是全局对象，又是浏览器窗口实例，其余 BOM 对象几乎都是它的属性。
- `location` 管「当前地址」，`history` 管「地址的历史」，单页应用路由正是靠这两者配合 `popstate` 实现。
- `navigator.userAgent` 属于「能查到但不可靠」的信息，第九章因此强调优先做能力检测。

### 第九章「客户端检测」

讨论了检测客户端机器及其支持特性的各种手段，包括特性检测及用户代理字符串检测的不同技术。这一章还就每种手段的优缺点及适用情形给出了详细说明。

要点：

- **能力检测（特性检测）**：先判断对象/方法是否存在再使用，是**最优先**的策略。
- **怪癖检测（quirks detection）**：识别浏览器实现中的已知缺陷并绕开。
- **用户代理检测**：解析 `navigator.userAgent`，是最不可靠的一环，只应在能力检测无法解决时作为兜底。
- 现代工程实践中通常借助构建工具自动注入 polyfill，避免手写检测逻辑。

```js
// 能力检测优于 UA 检测
if (typeof window.localStorage !== "undefined") {
  // 可以安全使用 localStorage
}
```

### 第十章「DOM」

介绍 DOM（Document Object Model，文档对象模型），即 DOM1 规定的 JavaScript 中的 DOM 对象。这一章也简要介绍了 XML 及其与 DOM 的关系，为深入探讨所有 DOM 规范及其定义的操作网页的方式奠定了基础。

要点：

- **节点类型**：`Node.ELEMENT_NODE`、`TEXT_NODE`、`COMMENT_NODE`、`DOCUMENT_NODE` 等，`nodeType` / `nodeName` / `nodeValue` 的取值含义。
- **节点关系**：`parentNode`、`childNodes`（NodeList，动态集合）、`children`（Element 集合）、`firstChild`/`lastChild`/`previousSibling`/`nextSibling`。
- **节点操作**：`appendChild()`、`insertBefore()`、`replaceChild()`、`removeChild()`、`cloneNode(deep)`、`normalize()`。
- **`Document`**：`getElementById()`、`getElementsByTagName()`、`getElementsByName()`、`createElement()`、`createTextNode()`、`documentElement`、`body`、`title`、`URL`、`domain`、`cookie`。
- **`Element`**：`getAttribute()` / `setAttribute()` / `removeAttribute()`、`className`、`id`、`innerHTML`（含 XSS 风险）、`textContent` / `innerText`。
- **动态脚本与样式**：通过创建节点动态插入 `<script>` / `<link>`。

### 第十一章「DOM 扩展」

介绍了其他 API 以及浏览器本身为 DOM 添加的各种功能。涉及内容包括 Selectors API、Element Traversal API 和 HTML5 扩展。

要点：

- **Selectors API**：`querySelector()`、`querySelectorAll()`、`matches()`（旧称 `matchesSelector()`），按 CSS 选择器查找元素。
- **Element Traversal API**：`firstElementChild`、`lastElementChild`、`previousElementSibling`、`nextElementSibling`、`childElementCount`，跳过空白文本节点。
- **HTML5 扩展**：`getElementsByClassName()`、`classList`（`add`/`remove`/`toggle`/`contains`）、`dataset`（`data-*` 自定义属性）、`innerHTML` / `outerHTML` / `insertAdjacentHTML()`、`scrollIntoView()`、`document.activeElement`、`document.readyState`。
- 注意 `innerHTML` 会解析并执行其中的 `<script>`（部分情况），插入用户内容前必须转义，否则会导致 XSS。

### 第十二章「DOM2 和 DOM3」

在前两章的基础上继续探讨了 DOM2 和 DOM3 中新增的 DOM 属性、方法和对象。这一章还讨论了 IE 与其他浏览器的兼容性问题。

要点：

- **样式**：`style` 对象（`cssText`、驼峰属性名、`getPropertyValue()`）、`getComputedStyle()` 与 `currentStyle`、样式表（`document.styleSheets`、`CSSRule`、`insertRule()` / `deleteRule()`）。
- **遍历**：`NodeIterator` 与 `TreeWalker`，按深度优先顺序遍历节点。
- **范围（Range）**：`createRange()`、`selectNode()`、`setStart()`/`setEnd()`、`deleteContents()`、`extractContents()`、`cloneContents()`、`insertNode()`、`surroundContents()`、`collapse()`。
- **DOM3 的比较与文本处理**：`compareDocumentPosition()`、`isSameNode()`、`isEqualNode()`；`textContent` 与 `innerText` 的差异。

### 第十三章「事件」

解释了 JavaScript 中事件的本质，对遗留机制的支持，以及 DOM 对事件机制的重新定义。这一章讨论了多种设备，包括 Wii 和 iPhone。

要点：

- **事件流**：事件冒泡（IE 提出的自下而上）与事件捕获（自上而下）；DOM 事件流分三阶段：捕获 → 目标 → 冒泡。
- **事件处理程序**：HTML 事件处理程序（不推荐，耦合标记与逻辑）、DOM0 级（`element.onclick = fn`）、DOM2 级（`addEventListener` / `removeEventListener`，可为同一事件注册多个处理程序）、IE 专有的 `attachEvent` / `detachEvent`。
- **事件对象**：`type`、`target` / `currentTarget`（IE 中为 `srcElement`）、`eventPhase`、`preventDefault()`、`stopPropagation()`、`cancelBubble`、`returnValue`。
- **事件类型**：UI 事件（`load`/`unload`/`resize`/`scroll`）、焦点事件、鼠标事件（`clientX`/`pageX`/`screenX`、修饰键 `shiftKey`/`ctrlKey` 等）、键盘事件（`keyCode`/`which`、`key`/`code`）、文本事件、变动事件（已废弃）、HTML5 事件（`contextmenu`/`beforeunload`/`DOMContentLoaded`/`pageshow`）、触摸与手势事件。
- **内存与性能**：移除不再需要的事件处理程序（尤其在元素被删除前），对高频事件做**事件委托**（利用冒泡把处理程序挂到祖先元素上）与**节流**。

```js
// 事件委托：一个处理程序处理所有子项
document.getElementById("list").addEventListener("click", function (event) {
  var target = event.target;
  if (target && target.tagName === "LI") {
    console.log("点击了：", target.textContent);
  }
});
```

### 第十四章「表单脚本」

讲述如何使用 JavaScript 增强表单的交互性，突破浏览器局限性。这一章的讨论主要围绕单个表单元素如文本框、选择框，以及围绕数据验证和操作展开。

要点：

- **表单基础**：`form.submit()`、`form.reset()`、`form.elements`、提交与重置事件；注意 `submit()` 不会触发 `submit` 事件。
- **文本框**：`value`、选择（`select()`、`setSelectionRange()`、`selectionStart`/`selectionEnd`）、`input` 与 `change` 事件、输入过滤与自动切换焦点。
- **选择框**：`options` 集合、`selectedIndex`、`value`、添加/移除选项（`add()`/`remove()`）、级联选择框。
- **表单序列化**与**客户端校验**：`required`、`pattern` 等 HTML5 约束校验 API；自定义校验要同时给出清晰的错误提示，且**服务端必须再次校验**（客户端校验可被绕过）。

### 第十五章「使用 Canvas 绘图」

讨论了 `<canvas>` 标签以及如何通过它来动态绘图。不仅涵盖 2D 上下文，也将讨论 WebGL（3D）上下文，可以为创建动画和游戏夯实基础。

要点：

- **基础**：`<canvas id="c" width="300" height="150">`；通过 `getContext("2d")` 获取绘图上下文；先设置 `width`/`height` 属性再画，否则画布会被重置。
- **2D 上下文**：坐标系统原点在左上角；路径（`beginPath`/`moveTo`/`lineTo`/`arc`/`rect`/`closePath`/`stroke`/`fill`）、矩形（`fillRect`/`strokeRect`/`clearRect`）、文本（`fillText`/`strokeText`/`measureText`）、变换（`rotate`/`scale`/`translate`/`transform`）、阴影、渐变（`createLinearGradient`/`createRadialGradient`）、图像（`drawImage`）、合成（`globalAlpha`、`globalCompositeOperation`）。
- **图像数据**：`getImageData()` / `putImageData()`（注意同源策略，跨域图片会污染画布）。
- **WebGL**：3D 上下文，API 较底层，通常配合 Three.js 等库使用；需要显卡加速支持。

```js
var canvas = document.getElementById("c");
var ctx = canvas.getContext("2d");

ctx.fillStyle = "#3498db";
ctx.fillRect(10, 10, 100, 50);          // 实心矩形

ctx.beginPath();
ctx.arc(150, 60, 30, 0, Math.PI * 2);  // 圆形路径
ctx.strokeStyle = "#e74c3c";
ctx.lineWidth = 2;
ctx.stroke();
```

---

```text
Canvas 2D 坐标系统：原点左上角，y 轴向下

   (0,0) ────────────────────────────────▶ x
     │  ┌───────────────────────────────┐
     │  │ fillRect(10,10,100,50)        │  ← x 向右、y 向下
     │  │                               │
     │  │              (150,60) 圆心     │
     │  │                ◯ r=30         │
     │  │                               │
     │  └───────────────────────────────┘
     ▼ y
   先设 width/height 再画，否则画布被重置；变换（translate/rotate/scale）会叠加到后续所有绘制

   绘制流程：beginPath → moveTo/lineTo/arc/rect → closePath → stroke() 或 fill()
```

图解说明：

- 坐标系与数学直觉相反：**y 轴向下**，所以「往上画」要用负的 y。
- 路径必须显式 `beginPath()` 开启，否则会连到上一次的路径上，这是常见的「多出一条线」的原因。
- 修改 `width` / `height` 会重置整个画布（包括已绘制的图像），因此尺寸要先定好再绘制。

## 五、第四部分：HTML5 能力与数据通信（第 16～23 章）

### 第十六章「HTML5 脚本编程」

介绍了 HTML5 规定的 JavaScript API，涉及跨文档传递消息、拖放 API 和以编程方式控制 `<audio>` 和 `<video>` 元素，以及管理历史状态。

要点：

- **跨文档消息传递**：`postMessage(message, targetOrigin)` 与 `message` 事件（`event.data`、`event.origin`、`event.source`）。**必须校验 `origin`**，否则任何窗口都能向你的页面注入消息。
- **原生拖放**：`draggable="true"`、`dragstart` / `drag` / `dragend` / `dragenter` / `dragover` / `dragleave` / `drop`；`dataTransfer` 对象（`setData`/`getData`、`dropEffect`/`effectAllowed`）；`dragover` 中必须 `preventDefault()` 才允许放下。
- **媒体元素**：`play()` / `pause()`、`currentTime`、`duration`、`volume`、`muted`、`canPlayType()`，以及 `play`/`pause`/`timeupdate`/`loadeddata`/`ended` 等事件。
- **历史状态管理**：`history.pushState(state, title, url)`、`replaceState()`、`popstate` 事件（`event.state`）。这是单页应用（SPA）路由的基础。

```js
// 跨文档通信：接收方必须校验来源
window.addEventListener("message", function (event) {
  if (event.origin !== "https://trusted.example.com") return;   // 关键校验
  console.log("收到消息：", event.data);
});
```

### 第十七章「错误处理与调试」

讨论了浏览器如何处理 JavaScript 代码错误，并展示了一些处理错误的方式。这一章针对每种浏览器分别讨论了相应的调试工具和技术，还给出了简化调试工作的建议。

要点：

- **错误类型**：`Error`、`EvalError`、`RangeError`、`ReferenceError`、`SyntaxError`、`TypeError`、`URIError`；自定义错误可通过继承 `Error` 实现（`instanceof` 判定）。
- **`try-catch-finally`** 与 **`throw`**：`finally` 中的 `return` 会覆盖 `try`/`catch` 的返回值（常见陷阱）；`catch` 得到的对象主要用 `message` 和 `name`。
- **错误事件**：`window.onerror`（全局未捕获错误）、`unhandledrejection`（未处理的 Promise 拒绝）。
- **调试技巧**：`console` 系列（`log`/`info`/`warn`/`error`/`dir`/`table`/`time`/`timeEnd`/`trace`/`assert`/`count`）、断点与条件断点、`debugger` 语句、`console.trace()` 打印调用栈。
- 建议在关键路径上统一错误上报，区分「可恢复错误」与「致命错误」。

### 第十八章「JavaScript 与 XML」

展示了 JavaScript 中用于读取和操作 XML（eXtensible Markup Language，可扩展标记语言）的特性。这一章分析了不同浏览器提供的 XML 支持和对象的差异，给出了编写跨浏览器代码的简易方法。此外，这一章还介绍了用于在客户端转换 XML 数据的 XSLT（eXtensible Stylesheet Language Transformations，可扩展样式表语言转换）技术。

要点：

- 早期浏览器对 XML 文档的创建与解析支持不一致（`ActiveXObject`、`DOMParser`、`XMLSerializer` 等），跨浏览器代码需要做适配。
- **XPath**：在 XML 文档中按路径表达式查询节点。
- **XSLT**：把 XML 转换为其他格式（通常是 HTML）供展示，需要浏览器支持 XSLT 处理器。
- 现实提示：现代前端几乎已不再在客户端处理 XML；需要 XML 的场景通常发生在与服务端交互或解析第三方接口时，优先考虑 JSON。

### 第十九章「E4X」

讨论了 E4X（ECMAScript for XML，ECMAScript 中的 XML 扩展）；涉及 E4X 的出发点是简化 XML 处理任务。这一章讨论了在处理 XML 时，使用 E4X 与使用 DOM 相比有哪些优势。

要点：

- E4X 试图把 XML 作为**原生数据类型**引入 ECMAScript，让开发者能像操作普通对象一样操作 XML（点号访问、`for each` 遍历、`XMLList` 等）。
- 优势：代码更简洁，不需要构造 DOM 节点。
- 现实提示：E4X 已被废弃，主流浏览器基本不再支持（曾主要由 Firefox 实现），现代项目不应采用。

### 第二十章「JSON」

介绍了作为 XML 替代格式的 JSON，包含浏览器原生支持的 JSON 解析和序列化，以及使用 JSON 时要注意的安全问题。

要点：

- **语法**：对象、数组、字符串、数值、`true`/`false`/`null`；**不支持**函数、`undefined`、日期（会被序列化为字符串）、循环引用。
- **`JSON.stringify(value, replacer, space)`**：`replacer` 可用于过滤或转换属性（数组形式表示白名单），`space` 控制缩进。
- **`JSON.parse(text, reviver)`**：`reviver` 可在解析后逐个处理属性。
- **安全问题**：早期曾用 `eval` 解析 JSON，会导致代码执行风险；应始终使用 `JSON.parse()`，并对不可信来源的数据做校验。不要把敏感数据直接塞进 JSON 里下发到前端。

```js
var book = { title: "JS", authors: ["A", "B"], year: 2011 };

var text = JSON.stringify(book, null, 2);
var obj = JSON.parse(text);

JSON.stringify({ a: 1, b: undefined, c: function () {} });   // '{"a":1}'
```

### 第二十一章「Ajax 与 Comet」

讲解了常用的 Ajax 技术，包括使用 `XMLHttpRequest` 对象及 CORS（Cross-Origin Resource Sharing，跨来源资源共享）API 实现跨域 Ajax 通信。这一章展示了浏览器在实现与支持方面存在的差异，同时也给出了一些使用建议。

要点：

- **`XMLHttpRequest`**：`open(method, url, async)`、`send(data)`、`setRequestHeader()`、`readyState`（0～4）、`status`、`responseText`/`responseXML`/`response`；`abort()`；进度事件 `loadstart`/`progress`/`load`/`error`/`loadend`。
- **同源策略**：协议、域名、端口三者必须一致，否则请求会被浏览器拦截。
- **跨域方案**：CORS（服务端返回 `Access-Control-Allow-Origin` 等响应头，简单请求与预检请求）、JSONP（利用 `<script>` 标签，只支持 GET）、图片 Ping、`postMessage`。
- **Comet**：服务器推送技术，包括长轮询（long polling）与 HTTP 流（SSE，`EventSource`）；WebSocket 提供全双工通信。
- **现代替代**：`fetch()` + Promise + `async/await` 已成为主流；`AbortController` 用于取消请求；请求失败、超时、取消都应有明确处理。

```js
// 现代写法：fetch + async/await
async function loadUser(id) {
  try {
    const res = await fetch("/api/user/" + id);
    if (!res.ok) throw new Error("HTTP " + res.status);
    return await res.json();
  } catch (e) {
    console.error("加载失败：", e);
    return null;
  }
}
```

```mermaid
sequenceDiagram
    participant P as 页面脚本
    participant B as 浏览器（同源策略）
    participant S as 服务器
    P->>B: fetch("/api/user/1") / xhr.open + send
    B->>B: 同源检查（协议 + 域名 + 端口）
    alt 跨域：先发预检
        B->>S: OPTIONS 预检请求
        S-->>B: Access-Control-Allow-Origin 等响应头
    end
    B->>S: 实际请求
    S-->>B: 200 + 响应体
    B-->>P: res.json() / responseText
    Note over P,S: 失败、超时、取消（AbortController）都要有明确分支
```

图解说明：

- 浏览器是同源策略的**执行者**，跨域请求能否成功取决于服务端返回的 CORS 响应头，而不是前端代码。
- 预检请求（OPTIONS）只在「非简单请求」时出现，会额外多一次往返，设计接口时应尽量用简单请求。
- 无论用 `XMLHttpRequest` 还是 `fetch`，都必须显式处理失败与超时，否则问题会被静默吞掉。

### 第二十二章「高级技巧」

深入讲解了一些 JavaScript 中较为复杂的模式，包括函数柯里化（currying）、部分函数应用和动态函数。这一章还讨论了如何创建自定义的事件框架和使用 ECMAScript 5 创建防篡改对象。

要点：

- **高级函数**：安全类型检测（`Object.prototype.toString.call()`）、作用域安全的构造函数、惰性载入函数、函数绑定（`bind`）、函数柯里化、部分函数应用、动态函数（`new Function`）。
- **防篡改对象**：`Object.preventExtensions()` / `Object.seal()` / `Object.freeze()` 及对应的 `isExtensible` / `isSealed` / `isFrozen`。
- **高级定时器**：定时器精度与「不早于」语义、重复定时器的堆积问题、数组分块、函数节流与防抖。
- **自定义事件**：用观察者模式解耦模块；拖放是其典型应用。
- 详细内容见本目录下的《JavaScript<高级技巧>》笔记。

### 第二十三章「离线应用与客户端存储」

讨论了如何检测应用离线以及在客户端机器中存储数据的各种技术。先从受到最广泛支持的特性 cookie 谈起，继而介绍了新兴的客户端存储技术，如 Web Storage 和 IndexedDB。

要点：

- **离线检测**：`navigator.onLine`、`online` / `offline` 事件；应用缓存（AppCache，**已废弃**，现代方案是 Service Worker + Cache Storage）。
- **cookie**：`document.cookie` 读写、名称/值/过期时间/路径/域/安全标志（`Secure`、`HttpOnly`、`SameSite`）；每次请求都会随 HTTP 头发送，因此**体积要小**，且不适合存敏感数据。
- **Web Storage**：`localStorage`（持久化，跨会话保留）与 `sessionStorage`（会话级，标签页关闭即清空）；只能存字符串，存对象需自行 JSON 序列化；容量通常约 5MB（以具体浏览器为准）；是**同步** API。
- **IndexedDB**：浏览器内置的键值/对象数据库，异步、容量大、支持事务与索引；适合离线应用与本地缓存。

```js
// Web Storage 存取对象
localStorage.setItem("user", JSON.stringify({ name: "Nicholas", age: 29 }));
var user = JSON.parse(localStorage.getItem("user"));

// 读取时务必做异常与空值处理
var raw = localStorage.getItem("user");
var data = raw ? JSON.parse(raw) : null;
```

---

| 维度 | cookie | localStorage | sessionStorage | IndexedDB |
| --- | --- | --- | --- | --- |
| 生命周期 | 可设过期时间 | 持久化，需手动清 | 标签页关闭即清 | 持久化 |
| 作用域 | 域 + 路径 | 同源 | 同源 + 同标签页 | 同源 |
| 容量 | 很小（约 4KB 量级） | 较大（常见约 5MB 量级） | 同 localStorage | 很大 |
| 数据类型 | 字符串 | 字符串（需自行 JSON） | 字符串（需自行 JSON） | 结构化对象 |
| 是否随请求发送 | 是（放 HTTP 头） | 否 | 否 | 否 |
| 读写方式 | 同步 | 同步 | 同步 | 异步、支持事务与索引 |

```text
选择思路

  要随请求自动带上（会话标识）        → cookie（配 Secure / HttpOnly / SameSite）
  存少量偏好设置，跨会话保留          → localStorage
  只在当前标签页有效的临时状态        → sessionStorage
  大量结构化数据、离线缓存            → IndexedDB（异步，不阻塞主线程）

  共同底线：以上都是「客户端可见」的存储，敏感数据不要直接放进来
```

图解说明：

- 四种存储的差别主要在**生命周期**、**是否随请求发送**和**同步/异步**三点，按这三点选基本不会错。
- cookie 每次请求都会带上，体积直接计入网络开销，所以只适合放极小的会话标识。
- Web Storage 是同步 API，容量大或频繁读写会卡主线程；数据量大时应当用 IndexedDB。

## 六、第五部分：工程化（第 24～25 章）

### 第二十四章「最佳实践」

探讨了在企业级环境中使用 JavaScript 的各种方式。其中，着眼于提高可维护性的内容包括编码技巧、格式化和通用编程实践。这一章还介绍了改善代码执行性能及速度优化的一些技术。最后讨论了部署问题，包括如何创建构建过程。

要点：

- **可维护性**：命名规范（变量名用名词、函数名用动词）、一致的缩进与注释风格、变量声明集中且初始化、避免隐式全局变量、把函数职责收窄、模块化与松耦合。
- **性能优化**：
  - 减少 DOM 操作与重排重绘，批量修改后一次性插入；
  - 缓存查询结果（把 `getElementById` 等查询提到循环外）；
  - 高频事件做节流/防抖；
  - 避免 `with`、`eval`、不必要的闭包与全局变量；
  - 长时间计算拆分到多帧或 Web Worker。
- **部署**：代码压缩与合并（减少 HTTP 请求与体积）、Gzip、缓存控制（文件名带内容哈希）、构建流程自动化、Source Map 便于线上调试。

```js
// 反例：循环内反复查询 DOM 并触发重排
for (var i = 0; i < 100; i++) {
  document.getElementById("list").innerHTML += "<li>" + i + "</li>";
}

// 正例：先缓存容器，拼接字符串后一次性写入
var list = document.getElementById("list");
var html = "";
for (var i = 0; i < 100; i++) {
  html += "<li>" + i + "</li>";
}
list.innerHTML = html;
```

### 第二十五章「新兴的 API」

介绍了为增强浏览器中的 JavaScript 而创建的新 API。虽然这些 API 还没有得到完整或全面的支持，但它们已经崭露头角，有些浏览器也已经部分地实现了这些 API。这一章的内容主要是 Web 计时和文件 API。

要点：

- **Web 计时**：`performance.now()` 提供高精度时间戳；`PerformanceTiming`（`performance.timing`）暴露导航各阶段耗时；`PerformanceNavigationTiming`、`PerformanceObserver` 用于性能监控。
- **文件 API**：`File` / `FileList` / `Blob`、`FileReader`（`readAsText` / `readAsDataURL` / `readAsArrayBuffer`）、`<input type="file">` 的 `files` 属性、`FormData` 上传、`URL.createObjectURL()`。
- **后续演进**：Service Worker（离线缓存与后台同步）、Web Audio、WebRTC、WebAssembly、Geolocation、Notification、Web Speech 等。**这些 API 的支持情况差异很大，使用前应查证目标浏览器的实现状态**。

---

## 七、全书知识地图与学习路线

把 25 章按依赖关系归类，可以得到如下学习顺序：

| 阶段 | 章节 | 目标 |
| --- | --- | --- |
| ① 语言地基 | 1～5 | 语法、类型、作用域、引用类型——能读懂并写出正确的代码 |
| ② 对象与函数 | 6～7 | 原型、继承、闭包、`this`、模块模式——能组织大型代码 |
| ③ 宿主环境 | 8～15 | BOM、DOM、事件、表单、Canvas——能与页面真正交互 |
| ④ 数据与能力 | 16～23 | HTML5 API、JSON、Ajax、存储——能做出完整应用 |
| ⑤ 工程化 | 24～25 | 最佳实践、性能、部署、新兴 API——能交付可维护的产品 |

```mermaid
flowchart TD
    S1["① 语言地基 1～5 章<br/>语法 / 类型 / 作用域 / 引用类型"] --> S2["② 对象与函数 6～7 章<br/>原型 / 继承 / 闭包 / this"]
    S2 --> S3["③ 宿主环境 8～15 章<br/>BOM / DOM / 事件 / 表单 / Canvas"]
    S3 --> S4["④ 数据与能力 16～23 章<br/>HTML5 / JSON / Ajax / 存储"]
    S4 --> S5["⑤ 工程化 24～25 章<br/>最佳实践 / 性能 / 部署 / 新 API"]
    S1 -.->|"内功，任何时候复习都不亏"| S1
    S3 -.->|"依赖浏览器实现，先查兼容性"| S3
    S4 -.->|"最易过时：E4X / AppCache / IE 方案"| S4
    S5 --> MOD["现代补充<br/>ES6+ / TypeScript / 构建工具 / 框架"]
```

图解说明：

- 这条路线是**依赖顺序**而不是难度顺序：跳着学会反复卡在「为什么这里拿不到变量」这类问题上。
- ①② 是内功，决定代码上限；③ 依赖浏览器实现，写之前应先查兼容性；④⑤ 最容易过时，需要按今天的标准重筛。
- 全书没有覆盖的 ES6+、TypeScript 与现代工具链，必须在读完之后另行补上。

实践建议：

1. **①② 是内功**，任何时候复习都不亏；它们决定了代码上限。
2. **③ 依赖浏览器实现**，很多 API 存在兼容性差异，应养成「先查 MDN / 兼容性表，再写代码」的习惯。
3. **④⑤ 最易过时**，书中的 E4X、AppCache、IE 相关兼容方案在今天基本用不上；重点应放在仍在使用的 JSON、Ajax、Storage 与工程化实践上。
4. **现代学习补充**：ES6+ 语法（`let`/`const`、箭头函数、解构、模板字符串、模块、Promise、`async/await`、可选链、空值合并）、TypeScript、构建工具与框架，都是本书成书之后才普及的，需要另行学习。

---

## 八、常见问题与注意事项

1. **不要把「会背 API」当成「会 JavaScript」**。本书真正的价值在于解释机制（原型链、作用域链、事件流、同源策略），这些机制不会随版本更替而失效。

2. **兼容性描述以具体版本为准**。书中大量出现的「IE9+」「Firefox 4+」等表述反映的是成书年代的情况，现在应查证最新的浏览器支持矩阵。

3. **DOM 操作是性能瓶颈的常见来源**。频繁读写布局属性（`offsetTop`、`clientHeight` 等）会强制同步布局，务必批量处理。

4. **`innerHTML` / `eval` / `new Function` / 未经转义的用户输入是 XSS 与注入的入口**，任何不可信数据都必须转义或校验。

5. **跨域通信必须校验来源**（`postMessage` 的 `origin`、CORS 的响应头），不要假设「能收到消息就是安全的」。

6. **客户端校验不可信**。表单校验、权限判断在前端都只是体验优化，服务端必须重复校验。

7. **事件处理程序与定时器是内存泄漏的主要来源**，组件销毁或节点移除时必须清理。

8. **不要直接扩展原生原型**（`Array.prototype`、`Object.prototype`），会污染全局并可能与第三方库冲突。

9. **性能优化要基于测量**。使用 `performance.now()`、`PerformanceObserver` 或浏览器 DevTools 的 Performance 面板定位瓶颈，不要凭感觉优化。

10. **客户端存储不是安全存储**。`localStorage`、cookie 对用户脚本和扩展都是可见的，敏感信息（令牌、隐私数据）应妥善处理，必要时使用 `HttpOnly` cookie 或服务端会话。

---

## 九、小结

- 《JavaScript 高级程序设计》把 JavaScript 拆成**语言**（1～7 章）与**宿主环境**（8～25 章）两条线：前者讲 ECMAScript 的机制，后者讲浏览器提供的 API。
- **语言部分**的核心是引用类型、作用域与内存、对象与原型、闭包与 `this`；它们是写出可维护代码的基础。
- **宿主部分**的核心是 BOM、DOM、事件模型与表单脚本；再往上是 Canvas、HTML5 API、JSON、Ajax 与客户端存储。
- **工程部分**关注可维护性、性能与部署，以及仍在演进的新 API。
- 本书所依赖的浏览器环境已经发生巨大变化，部分章节（E4X、XML/XSLT、AppCache、IE 兼容）已经边缘化；**学习时应以机制理解为重点，以具体版本文档为准**，并补充 ES6+ 与现代工程化工具链的知识。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
