---
title: JavaScript<DOM2 和 DOM3>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<DOM2 和 DOM3>

> **一句话**：DOM1 只解决了「怎么把文档表示成一棵树」，DOM2/DOM3 则是在这棵树上叠加的能力层——命名空间、事件模型、样式读写、几何度量、遍历与范围、序列化；它们不推翻 DOM1，只是叠加。

## 一、背景：DOM1 之后还缺什么

DOM1 级主要定义的是 HTML 和 XML 文档的底层结构。DOM2 和 DOM3 级则在这个结构的基础上引入了更多的交互能力，也支持了更高级的 XML 特性。为此，DOM2 和 DOM3 级分为许多模块（模块之间具有某种关联），分别描述了 DOM 的某个非常具体的子集。这些模块如下：

- **DOM2 级核心（DOM Level 2 Core）**：在 1 级核心基础上构建，为节点添加了更多方法和属性。
- **DOM2 级视图（DOM Level 2 Views）**：为文档定义了基于样式信息的不同视图。
- **DOM2 级事件（DOM Level 2 Events）**：说明了如何使用事件与 DOM 文档交互。
- **DOM2 级样式（DOM Level 2 Style）**：定义了如何以编程方式来访问和改变 CSS 样式信息。

除了上面这几块，DOM2 之后陆续补充的模块还有：

- **DOM2 级遍历和范围（DOM Level 2 Traversal and Range）**：提供按顺序遍历节点树的迭代器，以及对文档片段做「范围操作」的能力。
- **DOM2 级 HTML（DOM Level 2 HTML）**：为 HTML 文档提供专用的对象与方法（例如表格、样式、`offsetWidth` 等几何属性）。
- **DOM3 级核心（DOM Level 3 Core）**：进一步补充核心接口，如 `isEqualNode()`、`normalizeDocument()`、`adoptNode()`、`textContent` 等。
- **DOM3 级加载与保存（DOM Level 3 Load and Save）**：定义把文档序列化为 XML 字符串（`XMLSerializer`）以及从字符串解析出文档（`DOMParser`）的统一方式。

**理解这个分层的关键**：DOM1 解决「怎么表示一棵树」，DOM2/3 解决「怎么更方便地遍历、度量、设置样式、处理事件、序列化这棵树」。它们不是推翻 DOM1，而是叠加。

**版本敏感提示**：DOM2/DOM3 的很多接口（尤其是遍历、范围、XML 命名空间、加载与保存）主要服务于 XML 场景，在 HTML 开发中用得很少；现代开发中更常用的是 `querySelectorAll()`、`getComputedStyle()`、`getBoundingClientRect()`、`classList` 等已被 HTML 规范吸收的能力。各浏览器对上述模块的支持程度差异较大，使用前应以目标浏览器当前版本的文档与实测为准。

```mermaid
flowchart TD
    D1[DOM1 核心与 HTML<br/>把文档表示成节点树] --> D2[DOM2 叠加的能力层]
    D2 --> M1[Core 命名空间与 importNode]
    D2 --> M2[Views defaultView]
    D2 --> M3[Events 捕获 目标 冒泡]
    D2 --> M4[Style 内联 计算样式 CSSOM]
    D2 --> M5[Traversal and Range]
    D2 --> M6[HTML 几何属性 offset client scroll]
    D1 --> D3[DOM3 再叠加]
    D3 --> N1[Core isEqualNode textContent adoptNode]
    D3 --> N2[Load and Save XMLSerializer DOMParser]
    D3 --> N3[Validation]
```

图解说明：

- 整张图是「叠加」关系：DOM2/DOM3 的每个模块都建立在 DOM1 的节点树之上，没有哪一块是替换或重写。
- 日常使用率最高的是 **Style** 与 **HTML 几何** 两支（样式读写、计算样式、offset/client/scroll），事件模块则是事件委托的基础。
- Traversal/Range、命名空间、加载与保存主要服务 XML 场景，HTML 开发里用得少，现代项目多数时候可以直接跳过。

## 二、DOM2 级核心：命名空间与节点操作

### 2.1 命名空间（Namespace）

XML 中可能出现同名但属于不同命名空间的元素（例如 XHTML 与 SVG 混排），DOM2 核心为此增加了命名空间相关的属性与方法：

| 属性 / 方法 | 说明 |
| --- | --- |
| `node.namespaceURI` | 节点的命名空间 URI（未指定时为 `null`） |
| `node.localName` | 不带前缀的本地名 |
| `node.prefix` | 命名空间前缀 |
| `document.createElementNS(ns, tagName)` | 按命名空间创建元素 |
| `document.createAttributeNS(ns, name)` | 按命名空间创建特性 |
| `element.getAttributeNS(ns, localName)` | 按命名空间读取特性 |
| `element.setAttributeNS(ns, name, value)` | 按命名空间设置特性 |
| `element.removeAttributeNS(ns, localName)` | 按命名空间移除特性 |
| `element.getElementsByTagNameNS(ns, localName)` | 按命名空间与本地名查找后代元素 |

```js
// 创建一个带命名空间的元素
var svgNS = "http://www.w3.org/2000/svg";
var circle = document.createElementNS(svgNS, "circle");
circle.setAttributeNS(null, "r", "40");
document.body.appendChild(circle);

console.log(circle.namespaceURI);   // "http://www.w3.org/2000/svg"
console.log(circle.localName);      // "circle"
```

**输出说明**：`namespaceURI` 返回 SVG 命名空间 URI，`localName` 返回不带前缀的 `circle`。使用命名空间可以避免「不同词汇表里的同名标签被混淆」的问题，典型场景是 XHTML 文档里内嵌 SVG 或 MathML。

### 2.2 其他核心补充

DOM2 核心还为节点补充了若干方法，其中和日常 HTML 开发关系较大的有：

- `document.importNode(node, deep)`：从**另一个文档**引入节点。引入的节点成为当前文档的一部分但**还没有父节点**，需要再插入；事件处理程序**不会**被一并引入。
- `document.implementation.createDocument(ns, rootName, doctype)`：用代码创建一个新的 XML 文档。
- `Node.isSupported(feature, version)`：检测当前实现是否支持某特性（与 `hasFeature()` 一样，实践中**不可靠**，应做具体 API 的能力检测）。

```js
// 把另一个文档中的节点引入当前文档
var imported = document.importNode(otherDoc.documentElement, true);   // 深引入
document.body.appendChild(imported);
```

**注意**：不同文档的节点不能直接插入，必须先 `importNode()`（或 DOM3 的 `adoptNode()`）。这是「从 iframe / 模板 / 解析出的文档里拿节点」时的必做步骤。

## 三、DOM2 级视图

DOM2 级视图模块只定义了一个接口 `DocumentView`，其核心是 `document.defaultView` 属性：它指向**文档所在的窗口对象**（在浏览器中即 `window`）。这个属性有两个常见用途：

```js
console.log(document.defaultView === window);   // true
console.log(document.defaultView.innerWidth);   // 通过视图取视口宽度
```

**为什么有用**：当代码需要在「文档」与「窗口」之间建立联系时（尤其是拿到文档对象却不确定其宿主窗口时），`defaultView` 是标准途径。另外 `getComputedStyle()` 就是通过 `document.defaultView.getComputedStyle()` 调用的。

## 四、DOM2 级事件

DOM2 级事件模块定义了**标准的事件模型**：事件从 `window` 向下**捕获**到目标元素，再**冒泡**回 `window`。它取代了 IE 早期的 `attachEvent` / `detachEvent` 私有模型。

```js
var btn = document.getElementById("myBtn");

function handler(event) {
  console.log("类型：", event.type);
  console.log("目标：", event.target);          // 实际被点击的元素
  console.log("当前：", event.currentTarget);   // 绑定处理程序的元素
  console.log("阶段：", event.eventPhase);      // 1 捕获 / 2 目标 / 3 冒泡
}

// 第三个参数：true 表示在捕获阶段触发，false（默认）在冒泡阶段
btn.addEventListener("click", handler, false);

// 移除时必须传入同一个函数引用与相同的阶段参数
btn.removeEventListener("click", handler, false);
```

**输出说明**：点击按钮后依次打印事件类型 `click`、目标元素、绑定元素与事件阶段（2 表示处于目标阶段）。

事件对象的常用属性与方法：

| 成员 | 说明 |
| --- | --- |
| `type` | 事件类型名（如 `"click"`） |
| `target` | 事件实际发生的目标元素 |
| `currentTarget` | 当前正在执行处理程序的元素（`this` 通常等于它） |
| `eventPhase` | 1 捕获阶段、2 目标阶段、3 冒泡阶段 |
| `bubbles` / `cancelable` | 事件是否冒泡 / 是否可以取消默认行为 |
| `preventDefault()` | 阻止默认行为（如表单提交、链接跳转） |
| `stopPropagation()` | 阻止事件继续传播（不再冒泡/捕获） |
| `stopImmediatePropagation()` | 阻止传播并阻止同一元素上剩余处理程序执行 |

**要点**：

- DOM2 级事件模型的三大支柱是「**捕获—目标—冒泡**」三阶段、「`addEventListener` 可为同一事件注册多个处理程序」、「`preventDefault` 与 `stopPropagation` 职责分离」。
- 事件委托（把处理程序绑在父元素上，通过 `event.target` 判断来源）正是建立在冒泡机制之上，它能显著减少处理程序数量并自动覆盖动态新增的元素。
- IE8 及更早版本不支持 `addEventListener`，需使用 `attachEvent` / `detachEvent`（事件类型带 `on` 前缀、事件对象挂在 `window.event` 上），跨浏览器代码要写兼容分支；现代项目基本无需考虑。

```mermaid
sequenceDiagram
    participant W as window
    participant D as document
    participant P as 父元素
    participant T as 目标元素
    Note over W,T: 捕获阶段 eventPhase 1 自上而下
    W->>D: 捕获处理程序 第三个参数 true
    D->>P: 捕获处理程序
    Note over P,T: 目标阶段 eventPhase 2
    P->>T: 目标上的处理程序
    Note over T,W: 冒泡阶段 eventPhase 3 自下而上
    T->>P: 冒泡处理程序 可在此做事件委托
    P->>D: 冒泡处理程序
    D->>W: 冒泡处理程序
```

图解说明：

- 传播方向是「先自上而下捕获、再在目标触发、最后自下而上冒泡」，`eventPhase` 的 1/2/3 正好对应这三段。
- 事件委托建立在冒泡之上：把处理程序绑在父元素，用 `event.target` 判断来源，动态新增的子元素天然被覆盖。
- `preventDefault()` 与 `stopPropagation()` 职责分离：前者只阻止默认行为（提交、跳转），后者才阻断传播；`stopImmediatePropagation()` 还会拦下同一元素上剩余的处理程序。

## 五、DOM2 级样式

这是 DOM2/DOM3 中**日常开发使用率最高**的部分：如何用代码读写样式、读取计算后的样式、以及操作样式表。

### 5.1 行内样式：`element.style`

每个元素都有一个 `style` 属性，它是一个 `CSSStyleDeclaration` 对象，**只反映元素 `style` 特性中写的内联样式**，不含样式表中的规则。

```js
var div = document.getElementById("myDiv");

// 方式一：直接给属性赋值（属性名用驼峰）
div.style.backgroundColor = "red";
div.style.width = "100px";
div.style.border = "1px solid black";

// 方式二：通过 getPropertyValue / setProperty（属性名用 CSS 短横线写法）
div.style.setProperty("background-color", "blue");
console.log(div.style.getPropertyValue("background-color"));   // "blue"
div.style.removeProperty("background-color");

// 整体读写
console.log(div.style.cssText);   // 全部内联样式的文本形式
div.style.cssText = "width: 200px; height: 200px;";
```

**输出说明**：`getPropertyValue("background-color")` 返回 `blue`；`cssText` 返回元素当前全部内联样式拼接成的字符串。

**必须记住的规则**：

1. **驼峰命名**：`background-color` → `style.backgroundColor`；带前缀的私有属性写作 `style.webkitTransform` 之类（具体前缀以浏览器为准）。
2. **`float` 是保留字**：必须用 `style.cssFloat`（标准写法）或 `style.styleFloat`（IE）。
3. **数值必须带单位**：写 `div.style.width = 100` 无效，必须 `"100px"`。
4. **复合属性 vs 单个属性**：`style.background = "red"` 会覆盖全部背景相关子属性；只想改颜色应写 `style.backgroundColor`。

```js
// 读取到的值是"计算前"的内联值，例如没写宽度时
var div2 = document.getElementById("other");
console.log(div2.style.width);   // ""（空字符串，因为没有内联宽度）
```

### 5.2 计算样式：`getComputedStyle()`

要读取「元素最终呈现出来的样式」（包含样式表、继承、默认值），必须用计算样式：

```js
var div = document.getElementById("myDiv");

// 标准写法（第二个参数为伪元素，如 "::before"，不需要则传 null）
var computed = document.defaultView.getComputedStyle(div, null);

console.log(computed.width);            // 例如 "100px"
console.log(computed.backgroundColor);  // 例如 "rgb(0, 0, 255)"
console.log(computed.display);          // 例如 "block"
```

**输出说明**：返回的 `CSSStyleDeclaration` 是**只读**的，值是浏览器计算后的结果（颜色通常规范化为 `rgb(...)` 形式，尺寸带 `px`）。

**IE8 及更早版本**没有 `getComputedStyle()`，需要使用元素的 `currentStyle` 属性：

```js
function getComputedStyleCompat(element) {
  if (typeof window.getComputedStyle === "function") {
    return window.getComputedStyle(element, null);
  } else if (element.currentStyle) {
    return element.currentStyle;   // IE8-
  }
  return null;
}
```

**注意**：`getComputedStyle()` 返回的是**计算值**而非内联值，且不同浏览器对某些属性（百分比宽度、`auto`、颜色格式、带单位与否）的返回形式存在差异；读取到的值可能随布局变化而变化（如 `width` 会是像素值）。因此不要假设返回字符串的精确格式，必要时做解析。

```text
样式从哪里来（三条读写通道，读取范围完全不同）

  ① 样式表规则 CSSOM          document.styleSheets
     <style> / 外链 CSS  ──►  sheet.cssRules  ──► rule.style
     可 insertRule / deleteRule，但跨域样式表读 cssRules 会抛 SecurityError

  ② 内联样式                  element.style
     <div style="...">  ──►  CSSStyleDeclaration（只含写在内联里的属性）
     没写内联宽度时：element.style.width === ""   ← 注意是空字符串

  ③ 计算样式                  getComputedStyle(element, null)
     样式表 + 继承 + 浏览器默认值  ──►  只读，计算后的最终结果
     width 可能是 "100px"、颜色是 "rgb(0, 0, 255)"  ← 格式不要硬编码假设
```

图解说明：

- 三条通道读的是**三种不同的东西**：规则原文、内联声明、最终呈现值，混用会得到「为什么读出来是空」这类困惑。
- 想知道「页面现在看起来是什么」必须用计算样式；想「改一改」则通常改内联或改 CSSOM 规则。
- 计算样式是只读的，且返回格式不统一（`auto`、百分比、颜色写法因浏览器而异），解析时不要假设固定格式。

### 5.3 操作样式表

除了改内联样式，还可以直接读写**样式表规则**：

```js
var sheets = document.styleSheets;       // StyleSheetList，包含页面所有样式表
console.log(sheets.length);

var sheet = sheets[0];
console.log(sheet.type);        // "text/css"
console.log(sheet.href);        // 外链样式表的地址（内联为 null）
console.log(sheet.disabled);    // 是否被禁用

// 遍历规则
var rules = sheet.cssRules || sheet.rules;   // IE8- 使用 rules
for (var i = 0; i < rules.length; i++) {
  var rule = rules[i];
  if (rule.type === 1 /* CSSStyleRule */) {
    console.log(rule.selectorText);      // 如 "body"
    console.log(rule.style.backgroundColor);
  }
}
```

**增删规则**：

```js
// 标准方法
sheet.insertRule("body { background-color: silver }", 0);   // 插入到第 0 条
sheet.deleteRule(0);

// IE8- 使用 addRule / removeRule
// sheet.addRule("body", "background-color: silver", 0);
// sheet.removeRule(0);
```

**输出说明**：插入规则后页面样式立即生效，`deleteRule` 之后恢复原样。

**注意**：

- `cssRules` / `insertRule()` 等操作的是样式表内部结构，属于 CSSOM。它们可以用于「动态主题切换」「生成主题色」等场景，但**会覆盖 CSS 优先级**，修改后不易追踪，滥用容易造成样式难以维护。
- **跨域样式表不可读**：读取非同源外链 CSS 的 `cssRules` 会抛出安全错误（`SecurityError`）。这是浏览器防止跨站信息泄漏的机制。
- 规则对象除了 `CSSStyleRule`（`type === 1`），还有 `CSSImportRule`、`CSSMediaRule` 等类型，`cssRules` 中可能混入非样式规则，遍历时应判断类型。

### 5.4 元素的几何信息：偏移量、客户区大小、滚动大小

DOM2 级 HTML 模块为元素补充了一组度量属性，它们是**布局相关的只读信息**，在实现吸顶、懒加载、虚拟列表时非常有用：

| 属性 | 说明 |
| --- | --- |
| `offsetWidth` / `offsetHeight` | 元素在页面中占用的**可见大小**（含边框、内边距，不含外边距） |
| `offsetLeft` / `offsetTop` | 元素**边框外沿**相对于 `offsetParent` 的偏移 |
| `offsetParent` | 定位参照元素（最近的有定位的祖先，若无则为 `body`） |
| `clientWidth` / `clientHeight` | 内容区 + 内边距（不含边框与滚动条） |
| `clientLeft` / `clientTop` | 边框宽度（左、上） |
| `scrollWidth` / `scrollHeight` | 内容可滚动的总大小（含溢出部分） |
| `scrollLeft` / `scrollTop` | 已滚动的距离（**可写**，赋值即滚动） |

```js
var div = document.getElementById("myDiv");

console.log(div.offsetWidth, div.offsetHeight);   // 例如 200 200
console.log(div.clientWidth, div.clientHeight);   // 例如 198 198（去掉边框）
console.log(div.scrollWidth, div.scrollHeight);   // 内容超出时大于 clientHeight

// 滚动到指定位置
div.scrollTop = 100;
```

**输出说明**：`offsetWidth` 含边框因此略大于 `clientWidth`；当内容溢出时 `scrollHeight` 会明显大于 `clientHeight`，`scrollTop` 赋值后元素内容向上滚动 100 像素。

**与 `getBoundingClientRect()` 的区别**：`offsetLeft/offsetTop` 是**相对于 `offsetParent`** 的值，需要逐层累加才能得到页面坐标；而 `getBoundingClientRect()` 直接给出元素相对于**视口**的 `left/top/right/bottom/width/height`，配合 `window.scrollY` 即可换算成文档坐标。实际开发中更推荐后者。

**注意**：这些属性会**强制浏览器同步布局（reflow）**，在循环中频繁读取会造成明显的性能问题。应尽量把读取集中起来（先读后写），避免「读—写—读—写」交替。

```text
盒模型上的四组度量（以外框向内看）

  ┌──────────── offsetWidth / offsetHeight ────────────┐
  │  ┌───────── clientWidth / clientHeight ─────────┐  │
  │  │  ┌───── scrollWidth / scrollHeight ─────┐   │  │
  │  │  │                                       │   │  │
  │  │  │   内容（可超出可视区，上下滚动）      │   │  │
  │  │  │                                       │   │  │
  │  │  └───────────────────────────────────────┘   │  │
  │  │   内边距 padding                             │  │
  │  └───────────────────────────────────────────────┘  │
  │   边框 border + 滚动条   clientLeft/Top = 边框宽度   │
  └─────────────────────────────────────────────────────┘
   外边距 margin 不计入任何一组

  offsetLeft / offsetTop  → 相对 offsetParent（最近的有定位祖先）
  getBoundingClientRect() → 相对视口，换算页面坐标更方便
  scrollTop / scrollLeft  → 唯一可写的一组，赋值即滚动
```

图解说明：

- 四组数字是**嵌套关系**：offset ⊇ client ⊇ scroll，越往里越接近「内容本身」。
- 排查「为什么读到的宽度比预期大」，先分清要的是含边框的 `offsetWidth` 还是不含边框的 `clientWidth`。
- 位置类属性有两套坐标系：`offsetLeft/Top` 相对 `offsetParent`（需逐层累加），`getBoundingClientRect()` 直接给视口坐标——实际开发优先用后者。

### 5.5 遍历：NodeIterator 与 TreeWalker

当需要「按文档顺序」遍历一棵树时，DOM2 级遍历模块提供了两个迭代器。它们比手写 `childNodes` 循环更强大：可以**过滤**节点类型、**跳过**子树。

**NodeFilter 常量**（`whatToShow` 参数，位掩码）：

| 常量 | 含义 |
| --- | --- |
| `NodeFilter.SHOW_ALL` | 显示所有节点 |
| `NodeFilter.SHOW_ELEMENT` | 只显示元素节点 |
| `NodeFilter.SHOW_TEXT` | 只显示文本节点 |
| `NodeFilter.SHOW_COMMENT` | 只显示注释节点 |
| `NodeFilter.SHOW_DOCUMENT` | 只显示文档节点 |
| `NodeFilter.SHOW_DOCUMENT_FRAGMENT` | 只显示文档片段节点 |

过滤器返回值：

| 常量 | 行为 |
| --- | --- |
| `NodeFilter.FILTER_ACCEPT` | 接受该节点（迭代器会返回它） |
| `NodeFilter.FILTER_REJECT` | 拒绝该节点，且**跳过其子树** |
| `NodeFilter.FILTER_SKIP` | 跳过该节点，但**继续遍历其子树** |

**NodeIterator 示例**：

```js
var div = document.getElementById("content");

// 参数：根节点、要显示的节点类型、过滤器、是否展开实体引用
var iterator = document.createNodeIterator(
  div,
  NodeFilter.SHOW_ELEMENT,
  null,
  false
);

var node = iterator.nextNode();
while (node !== null) {
  console.log(node.tagName);
  node = iterator.nextNode();
}
```

**输出说明**：按文档顺序依次打印 `#content` 下所有元素的标签名，直到 `nextNode()` 返回 `null`（遍历结束）。用 `previousNode()` 可以反向遍历。

**带过滤器的写法**（只接受 `<p>` 元素）：

```js
var filter = {
  acceptNode: function (node) {
    return node.tagName === "P" ?
        NodeFilter.FILTER_ACCEPT : NodeFilter.FILTER_SKIP;
  }
};

var it = document.createNodeIterator(div, NodeFilter.SHOW_ELEMENT, filter, false);
```

**TreeWalker** 是功能更强的版本，除了 `nextNode()` / `previousNode()`，还提供「相对于当前节点」的移动：

```js
var walker = document.createTreeWalker(div, NodeFilter.SHOW_ELEMENT, null, false);

console.log(walker.firstChild().tagName);   // 第一个子元素
console.log(walker.nextSibling().tagName);  // 下一个同胞元素
walker.parentNode();                        // 回到父元素
console.log(walker.currentNode.tagName);    // 当前所在节点
```

**注意**：`NodeIterator` 与 `TreeWalker` 是**有状态**的（内部维护当前位置），多线程/重入场景下状态会乱；并且它们在现代开发中基本被 `querySelectorAll()` + 静态集合取代，仅在需要「遍历过程中动态跟随 DOM 变化」或「按条件剪枝」时才显现优势。

```mermaid
flowchart TD
    A[迭代器遇到一个节点] --> B[whatToShow 位掩码<br/>是否属于要显示的类型?]
    B -->|不属于| C[直接跳过 不进过滤器]
    B -->|属于| D[调用过滤器 acceptNode]
    D --> E{返回值}
    E -->|FILTER_ACCEPT| F[迭代器返回该节点<br/>遍历继续深入其子树]
    E -->|FILTER_SKIP| G[不返回该节点<br/>但继续遍历其子树]
    E -->|FILTER_REJECT| H[不返回该节点<br/>且整棵子树被剪掉]
    F --> I[nextNode 移到下一个]
    G --> I
    H --> I
```

图解说明：

- 遍历是「先按类型筛、再让过滤器裁决」两步，`whatToShow` 负责粗筛、过滤器负责精筛。
- `FILTER_SKIP` 与 `FILTER_REJECT` 的唯一区别是**是否跳过子树**：前者继续深入，后者整棵剪掉。
- 两个迭代器都是有状态的（内部维护当前位置），同一实例被多处共用会互相干扰；因此现代代码多数直接用 `querySelectorAll()` 的静态集合。

### 5.6 范围（Range）

范围（Range）用于表示**文档中的一个连续片段**，它不是节点，而是「起止点」构成的区间：`(startContainer, startOffset)` 到 `(endContainer, endOffset)`。

```js
var range = document.createRange();

// 常用属性
// range.startContainer / range.startOffset
// range.endContainer   / range.endOffset
// range.commonAncestorContainer

// 选中整个元素 / 选中元素内部内容
range.selectNode(document.getElementById("myDiv"));
range.selectNodeContents(document.getElementById("myDiv"));

// 精确设置起止点
range.setStart(p.firstChild, 2);     // 从 <p> 第一个文本节点的第 2 个字符开始
range.setEnd(p.firstChild, 6);       // 到第 6 个字符结束

console.log(range.toString());       // 取出范围覆盖的文本
```

**范围操作方法**：

| 方法 | 说明 |
| --- | --- |
| `deleteContents()` | 删除范围覆盖的内容 |
| `extractContents()` | 把范围内容**从文档取出**并返回（DocumentFragment） |
| `cloneContents()` | 复制范围内容并返回（不影响原文档） |
| `insertNode(node)` | 在范围的起始位置插入节点 |
| `surroundContents(node)` | 用一个节点包裹范围内容 |
| `collapse(toStart)` | 把范围折叠到一个点（`true` 折叠到起点） |
| `compareBoundaryPoints(how, sourceRange)` | 比较两个范围的边界位置 |
| `cloneRange()` | 复制范围 |
| `detach()` | 释放范围（现代规范已废弃该方法） |

**典型示例：高亮选中内容**：

```js
var range = document.createRange();
var p = document.getElementById("content");

// 选中 <p> 内的第 0 到第 5 个字符
range.setStart(p.firstChild, 0);
range.setEnd(p.firstChild, 5);

// 用 <mark> 包裹这段内容
var mark = document.createElement("mark");
try {
  range.surroundContents(mark);     // 若范围跨越元素边界会抛错
} catch (ex) {
  console.log("范围跨越了元素边界，无法直接包裹");
}

console.log(p.innerHTML);           // "<mark>Hello</mark> world!"
```

**输出说明**：成功时 `<p>` 的前 5 个字符被 `<mark>` 包裹；由于 `surroundContents()` 要求范围不跨越元素边界，跨越时会抛出异常，需要改用 `extractContents()` + 插入新节点的方案。

**范围与选区**：用户的选择由 `window.getSelection()` 表示（`Selection` 对象），可以读取或设置选区：

```js
var selection = window.getSelection();
console.log(selection.toString());          // 当前选中的文本

selection.removeAllRanges();                // 清空选区
selection.addRange(range);                  // 把范围加入选区
```

**注意**：范围操作直接改动文档树，属于「重」的 API；做富文本编辑器时才需要深入使用，日常交互应优先考虑 DOM 节点操作。跨浏览器（尤其旧 IE）对 Range 与 Selection 的支持差异较大，需按目标环境实测。

```text
Range 不是节点，而是「起止点」构成的区间

  <p id="content">Hello world!</p>
             └─ 文本节点
   索引:      0 1 2 3 4 5 6 7 8 9 10 11

  setStart(textNode, 0)  → 起点落在 "H" 之前
  setEnd  (textNode, 5)  → 终点落在第 5 个字符之后
  覆盖范围 = "Hello"   （终点偏移按字符计，不是按字节）

  常用动作
    toString()          取出覆盖文本
    deleteContents()    删除范围内容
    extractContents()   取出并从文档移除 → DocumentFragment
    cloneContents()     复制一份，不动原文档
    surroundContents(n) 用节点包裹（范围跨元素边界时会抛错）

  Selection 与 Range 的关系
    window.getSelection()  →  用户当前的选区
    selection.addRange(r)  →  把某个 Range 显示成选中态
    selection.removeAllRanges() → 清空选区
```

图解说明：

- Range 描述的是「从哪个节点的第几个偏移，到哪个节点的第几个偏移」，所以它可以跨越多个元素。
- `surroundContents()` 要求范围不跨元素边界，跨了就抛异常——此时应改用 `extractContents()` 取出再插入。
- `Selection` 是「用户看到的高亮」，`Range` 是「一段逻辑区间」；把 Range 加进 Selection 才能让用户看见。

## 六、DOM3 级：其他补充

DOM3 级核心在 DOM2 基础上继续补充：

| 成员 | 说明 |
| --- | --- |
| `node.isEqualNode(other)` | 两个节点**结构与内容**是否相等（深度比较） |
| `node.isSameNode(other)` | 两个引用是否指向**同一个节点** |
| `node.textContent` | 读取/设置节点及其后代的全部文本（写入时替换所有子节点） |
| `document.adoptNode(node)` | 把另一个文档的节点**直接收编**到当前文档（节点从原文档移除） |
| `document.normalizeDocument()` | 规范化整个文档（合并相邻文本节点、移除空节点） |
| `document.renameNode(node, ns, name)` | 重命名元素或特性 |

```js
var a = document.createElement("div");
var b = document.createElement("div");
console.log(a.isEqualNode(b));   // true（结构相同）
console.log(a.isSameNode(b));    // false（不是同一个节点）

var p = document.getElementById("content");
console.log(p.textContent);                 // 取出全部文本
p.textContent = "纯文本，会替换所有子节点";
```

**`textContent` 与 `innerText`**：`textContent` 是 DOM3 核心的「取文本」方式，它返回节点树中所有文本节点的内容（**包含** `<script>`、`<style>` 里的文本，不做空白折叠）；`innerText` 则依赖渲染结果。两者的差异详见「DOM 扩展」篇。

**加载与保存（Load and Save）**：DOM3 定义了序列化与解析 XML 的标准方式：

```js
// 把 DOM 序列化为字符串
var serializer = new XMLSerializer();
var xml = serializer.serializeToString(document);

// 把字符串解析为文档
var parser = new DOMParser();
var doc = parser.parseFromString("<root><item/></root>", "text/xml");

// 解析失败时，不同浏览器会在文档中插入 parsererror 元素，需自行检查
var err = doc.getElementsByTagName("parsererror");
if (err.length > 0) {
  console.log("XML 解析失败");
}
```

**注意**：`DOMParser` 解析的是 **XML**，不要用它解析 HTML（`text/html` 支持情况以浏览器为准）；解析失败时各浏览器报错方式不一致（有的插入 `parsererror` 元素，有的抛异常），必须做兼容检查。

## 七、典型示例：读取计算样式 + 度量元素 + 动态插入规则

```html
<style id="theme">#box { width: 300px; padding: 10px; border: 2px solid #333; }</style>
<div id="box">内容</div>
```

```js
var box = document.getElementById("box");

// 1. 计算样式（宽度包含内容区 + 内边距 + 边框）
var computed = document.defaultView.getComputedStyle(box, null);
console.log("计算宽度：", computed.width);        // "300px"

// 2. 度量属性
console.log("offsetWidth：", box.offsetWidth);    // 324（300 + 2*10 + 2*2）
console.log("clientWidth：", box.clientWidth);    // 320（300 + 2*10，不含边框）
console.log("视口内位置：", box.getBoundingClientRect().top);

// 3. 动态插入一条规则：主题色
var sheet = document.getElementById("theme").sheet;
sheet.insertRule("#box { background-color: #eef; }", sheet.cssRules.length);
console.log("规则总数：", sheet.cssRules.length); // 2
```

**输出说明**：计算宽度为 `300px`（内容区）；`offsetWidth` 因内边距与边框而变大，`clientWidth` 只含内边距；插入新规则后规则总数变为 2，页面背景色立即变化。

## 八、常见问题与注意事项

1. **`style` 只反映内联样式**：要读取最终呈现的样式必须用 `getComputedStyle()`；IE8- 用 `element.currentStyle`。
2. **CSS 属性名在 JS 中要转驼峰**，数值要带单位，`float` 要写成 `cssFloat` / `styleFloat`。
3. **`getComputedStyle()` 的返回值格式不统一**（颜色、`auto`、百分比、带不带单位），解析时不要假设固定格式。
4. **跨域样式表不可读**：`cssRules` 访问非同源 CSS 会抛 `SecurityError`。
5. **偏移量/客户区属性会触发同步布局**：不要在循环中「读—写—读—写」交替，应先集中读取再集中写入。
6. **`offsetLeft/offsetTop` 是相对 `offsetParent` 的**，换算页面坐标建议直接用 `getBoundingClientRect()`。
7. **`NodeIterator` / `TreeWalker` 有状态**：重入或多处共用会互相干扰；`FILTER_REJECT` 与 `FILTER_SKIP` 的区别是「是否跳过子树」。
8. **`surroundContents()` 要求范围不跨越元素边界**，否则抛异常。
9. **`hasFeature()` / `isSupported()` 不可靠**，请直接检测具体 API 是否存在。
10. **`DOMParser` 解析 XML 失败时的报错方式不统一**，需同时检查 `parsererror` 与异常。
11. **版本差异**：DOM2/DOM3 的多数模块在现代浏览器中已被 HTML 规范吸收或被更好的 API 取代；本篇涉及的老 IE 兼容分支（`currentStyle`、`rules`、`addRule`、`attachEvent`）在今天通常可以删除，但具体取舍仍应以目标浏览器为准。

## 九、小结

- DOM2/DOM3 是在 DOM1 的节点结构之上叠加的「能力层」，按模块划分：核心、视图、事件、样式，以及遍历与范围、HTML、DOM3 的核心与加载保存。
- **核心**解决命名空间与跨文档节点（`createElementNS`、`importNode`、`adoptNode`）。
- **视图**只提供一个 `defaultView`，用于建立文档与窗口的联系。
- **事件**提供了捕获—目标—冒泡三阶段模型与 `addEventListener`，是事件委托的基础。
- **样式**是使用率最高的部分：`element.style`（内联）、`getComputedStyle()`（计算值）、`document.styleSheets`（CSSOM 规则），以及 `offset*/client*/scroll*` 几何属性。
- **遍历与范围**提供了带过滤的迭代器与文档片段区间操作，是富文本与 XML 处理的利器。
- 实战中记住三条：**能用标准 API 就别用私有兼容分支**、**读取样式与几何信息要集中读、避免强制重排**、**直接操作 CSSOM 规则要谨慎**。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-e4xa](javascript-e4xa.md)
