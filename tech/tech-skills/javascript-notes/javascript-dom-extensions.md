---
title: JavaScript<DOM 扩展>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<DOM 扩展>

> **一句话**：DOM 扩展走过「私有实现 → 事实标准 → 写入规范」三步，学习时要分清哪些已经标准化（`querySelector*`、`classList`、`dataset`）、哪些仍是带前缀或行为不一的私有实现（`document.all`、部分滚动 API）。

## 一、背景：为什么会有「DOM 扩展」

尽管 DOM 作为 API 已经非常完善了，但为了实现更多的功能，仍然会有一些标准或专有的扩展。2008 年之前，浏览器中几乎所有的 DOM 扩展都是专有的。此后，W3C 着手将一些已经成为事实标准的专有扩展标准化并写入规范当中。

这带来一个很现实的问题：**同一个功能，历史上各家浏览器各造各的 API，名字还不一样**。于是 DOM 扩展这部分内容的学习重点有两个：一是认识哪些扩展已经标准化、可以直接放心用；二是认识哪些扩展仍然是「带前缀的私有实现」，用的时候要做兼容。

可以把 DOM 扩展分成三大类：

| 类别 | 代表能力 | 状态 |
| --- | --- | --- |
| 选择符 API | `querySelector()`、`querySelectorAll()`、`matches()` | 已标准化 |
| 元素遍历 | `firstElementChild`、`nextElementSibling` 等 | 已标准化 |
| HTML5 扩展 | `getElementsByClassName()`、`classList`、`dataset`、`innerHTML` 等 | 已标准化 |
| 专有扩展 | `children`、`contains()`、`innerText`、`outerHTML`、`scrollIntoView()` 等 | 部分标准化、部分仍私有 |

```mermaid
flowchart LR
    A[某家浏览器先造一个私有 API<br/>可能带前缀] --> B{其他浏览器跟进吗?}
    B -->|是 形成事实标准| C[W3C 或 WHATWG 写入规范<br/>前缀被去掉 行为被统一]
    B -->|否| D[停留在私有<br/>只在特定浏览器可用]
    C --> E[可放心使用<br/>querySelector classList dataset]
    D --> F[需要兼容分支或避免依赖<br/>document.all scrollByLines]
    D -.部分后来被收编.-> C
```

图解说明：

- 这条链解释了 DOM 扩展的「出身」：今天用得最顺手的 API，几乎都是当年某家浏览器的私有实现。
- 走到「写入规范」这一格的可以放心用；停在「私有」那一格的要么写兼容分支，要么干脆别用。
- 判断某 API 处在哪一格，最实用的办法是查 MDN 的兼容表 + 在目标浏览器上实测，而不是看它名字像不像标准。

## 二、选择符 API（Selectors API）

选择符 API 的目标是：**让 JavaScript 能直接使用 CSS 选择器来查找元素**，而不再需要自己遍历 DOM 树或依赖 XPath。它建立在浏览器的 CSS 引擎之上，性能通常也优于手写遍历。

### 2.1 `querySelector()` 与 `querySelectorAll()`

```js
// 返回文档中第一个匹配的元素，没有则返回 null
var body = document.querySelector("body");
var myDiv = document.querySelector("#myDiv");
var selected = document.querySelector(".selected");
var img = document.querySelector("img.button");

// 返回所有匹配元素组成的 NodeList（静态集合），没有则返回空 NodeList
var pList = document.querySelectorAll("p");
var allDivs = document.querySelectorAll("div");
var selectedItems = document.querySelectorAll(".selected");
```

两者都可以接受**任意合法的 CSS 选择器**，包括组合选择器、属性选择器、伪类（`:first-child`、`:nth-child()` 等）：

```js
var strongs = document.querySelectorAll("p > strong");
var firstP = document.querySelector("p:first-child");
var links = document.querySelectorAll('a[href^="https://"]');
var odd = document.querySelectorAll("li:nth-child(odd)");
```

**两个关键差异**：

1. `querySelector()` 只返回**第一个**匹配元素；`querySelectorAll()` 返回**全部**匹配元素。
2. `querySelectorAll()` 返回的是**静态（static）NodeList**：它是对当时 DOM 的一次快照，之后文档再变化，这个集合**不会**跟着变。这与 `getElementsByTagName()` 返回的动态 NodeList 正好相反。

```js
var live = document.getElementsByTagName("li");   // 动态集合
var still = document.querySelectorAll("li");       // 静态集合

document.getElementById("list").appendChild(document.createElement("li"));

console.log(live.length);   // 比原来多 1
console.log(still.length);  // 与原来相同
```

**输出说明**：往列表里追加一个 `<li>` 之后，动态集合的长度加 1，静态集合的长度保持不变。这一特性让 `querySelectorAll()` 在「边遍历边修改」的场景下更安全。

```mermaid
flowchart TD
    A[查询一组元素] --> B{用哪种 API?}
    B -->|getElementsByTagName<br/>getElementsByClassName<br/>children| C[动态集合 HTMLCollection]
    B -->|querySelectorAll| D[静态集合 NodeList]
    C --> C1[内部只是一个查询条件<br/>每次读取都重新匹配 DOM]
    C1 --> C2[DOM 变化后 length 自动跟着变<br/>边遍历边删除会漏元素或死循环]
    D --> D1[查询瞬间的快照<br/>之后不再跟随 DOM]
    D1 --> D2[遍历时修改 DOM 是安全的<br/>但拿到的元素可能已经不在文档里]
```

图解说明：

- 动态集合「记的是查询条件」，静态集合「记的是查询结果」，这是两者一切差异的根源。
- 边遍历边删除元素时，动态集合的下标会错位（典型 bug：删不干净或跳项），静态集合则不会。
- 静态集合也不是万能的：元素被移除后引用仍在手里，访问它的属性要注意是否还有效。

**性能提示**：选择符 API 的底层是 CSS 引擎，对于「频繁查询同一个结果」的场景，最好把结果缓存起来；不要在循环里反复调用 `querySelectorAll()`。

**注意**：`querySelector()` 抛错的情况是选择器语法非法（会抛出 `SyntaxError`），而不是「没找到」；没找到时返回 `null`。另外，早期浏览器中 `querySelectorAll()` 对不认识的伪类（如早期的 `:scope`）行为不一致，编写复杂选择器时应以目标浏览器实测为准。

### 2.2 `matches()`：判断元素是否匹配选择器

这个方法用于「给定一个元素，它是否符合某个 CSS 选择器」，典型用途是在事件委托中判断事件目标。

```js
function matchesSelector(element, selector) {
  // 兼容各浏览器的带前缀版本
  if (element.matches) {
    return element.matches(selector);
  } else if (element.webkitMatchesSelector) {
    return element.webkitMatchesSelector(selector);
  } else if (element.msMatchesSelector) {
    return element.msMatchesSelector(selector);
  } else if (element.mozMatchesSelector) {
    return element.mozMatchesSelector(selector);
  } else {
    throw new Error("Not supported.");
  }
}

// 事件委托示例
document.getElementById("list").addEventListener("click", function (event) {
  var target = event.target;
  if (matchesSelector(target, "li.selected")) {
    console.log("点击了选中的列表项");
  }
});
```

**输出说明**：只有当被点击的元素自身匹配 `li.selected` 时才打印提示，否则什么都不做。

**版本说明**：该方法在旧浏览器中以 `webkitMatchesSelector`、`mozMatchesSelector`、`msMatchesSelector` 等前缀形式存在；现代浏览器统一为 `Element.prototype.matches()`。前缀写法已不再需要，但维护老代码时仍会见到。

## 三、元素遍历（Element Traversal）

DOM1 的 `childNodes`、`firstChild`、`nextSibling` 等属性会把**空白文本节点**也算进去，跨浏览器结果不一致（见 DOM 篇）。为了消除这个坑，Element Traversal 规范为元素节点补充了一组「只认元素」的关系属性：

| 属性 | 说明 | 对应旧属性 |
| --- | --- | --- |
| `childElementCount` | 子元素的个数 | `childNodes.length`（含文本） |
| `firstElementChild` | 第一个子元素 | `firstChild` |
| `lastElementChild` | 最后一个子元素 | `lastChild` |
| `previousElementSibling` | 前一个同胞元素 | `previousSibling` |
| `nextElementSibling` | 后一个同胞元素 | `nextSibling` |

```html
<ul id="list">
  <li>item 1</li>
  <li>item 2</li>
  <li>item 3</li>
</ul>
```

```js
var ul = document.getElementById("list");

console.log(ul.childNodes.length);        // 通常 7（含空白文本节点）
console.log(ul.childElementCount);        // 3

var first = ul.firstElementChild;
console.log(first.textContent);           // "item 1"
console.log(first.nextElementSibling.textContent);   // "item 2"
console.log(ul.lastElementChild.textContent);        // "item 3"
console.log(ul.lastElementChild.nextElementSibling); // null
```

**输出说明**：`childNodes.length` 因空白文本节点而偏大，`childElementCount` 精确等于 3；遍历到最后一项时 `nextElementSibling` 为 `null`，可作为循环终止条件。

**遍历所有子元素的推荐写法**：

```text
childNodes 与 children 看到的不是同一个世界

  <ul id="list">
    <li>item 1</li>
    <li>item 2</li>
    <li>item 3</li>
  </ul>

  childNodes（什么都算）          children / 元素遍历属性（只认元素）
  ┌──────────────────────┐       ┌──────────────────────┐
  │ #text "\n  "         │  ──►  │ （跳过）              │
  │ LI  item 1           │  ──►  │ LI  item 1           │
  │ #text "\n  "         │  ──►  │ （跳过）              │
  │ LI  item 2           │  ──►  │ LI  item 2           │
  │ #text "\n  "         │  ──►  │ （跳过）              │
  │ LI  item 3           │  ──►  │ LI  item 3           │
  │ #text "\n"           │  ──►  │ （跳过）              │
  └──────────────────────┘       └──────────────────────┘
     length = 7                      length = 3

  缩进换行 → 空白文本节点 → 长度随排版变化，这是无数「数量对不上」的来源
```

图解说明：

- 空白文本节点是 HTML 排版的副产品：同一份 DOM 逻辑结构，格式化方式不同，`childNodes.length` 就不同。
- `children`、`childElementCount`、`firstElementChild` 等「只认元素」的属性正是为了消掉这个不确定性。
- 判断是否到了末尾时用 `nextElementSibling === null`，比用 `childNodes` 下标可靠得多。

```js
var child = ul.firstElementChild;
while (child !== null) {
  console.log(child.tagName, child.textContent);
  child = child.nextElementSibling;
}
```

**兼容性说明**：这组属性在 IE9+ 及现代浏览器中均受支持；更早版本只能自行判断 `nodeType === 1` 过滤。日常开发中更推荐直接用 `children`（HTMLCollection）配合下标访问。

## 四、HTML5 扩展

HTML5 规范把一批「事实标准」的专有 DOM 扩展正式标准化，并对 DOM 做了大量补充。下面按用途分组说明。

### 4.1 与类相关的扩充

#### `getElementsByClassName()`

```js
// 返回包含所有 class 中含有 "username" 且含有 "current" 的元素的 NodeList
var allCurrentUsernames = document.getElementsByClassName("username current");

// 也可以在元素上调用，只查其后代
var selected = document.getElementById("myDiv").getElementsByClassName("selected");
```

**注意**：参数是**空格分隔的类名列表**，不是 CSS 选择器（不能写 `.a.b`）。它返回的是**动态 NodeList**。这是它与 `querySelectorAll('.a.b')` 的两个主要区别。

#### `classList` 属性

早期修改元素的 `class` 只能整体读写 `className` 字符串，非常笨拙。`classList` 提供了一组操作单个类名的方法：

| 方法 | 说明 |
| --- | --- |
| `add(...names)` | 添加一个或多个类名（已存在则忽略） |
| `remove(...names)` | 移除一个或多个类名（不存在则忽略） |
| `toggle(name[, force])` | 存在则移除、不存在则添加；传入 `force` 时强制添加（`true`）或移除（`false`） |
| `contains(name)` | 是否包含该类名 |
| `length` | 类名个数；可配合 `item(i)` 访问 |

```js
var div = document.getElementById("myDiv");

div.classList.add("current");
div.classList.remove("disabled");
console.log(div.classList.contains("current"));   // true
div.classList.toggle("expanded");                 // 添加
console.log(div.className);                       // "current expanded"
```

**输出说明**：控制台依次打印 `true` 与 `"current expanded"`，说明类名被正确增删。

**好处**：不需要自己解析字符串，也不会误伤其他类名。相比之下，`className = "a b c"` 这种整体赋值一旦拼接出错就可能覆盖掉原有类。

**注意**：`classList` 不支持 IE9 及更早版本；老代码中常见的写法是同时操作 `className` 字符串：

```js
// 兼容旧环境的写法：按空格拆分后增删
function addClass(element, name) {
  var classes = element.className.split(/\s+/);
  if (classes.indexOf(name) === -1) {
    classes.push(name);
    element.className = classes.join(" ");
  }
}
```

### 4.2 焦点管理

HTML5 新增了 `document.activeElement` 与 `document.hasFocus()`，用于判断页面焦点位置：

```js
var button = document.getElementById("myButton");

button.focus();
console.log(document.activeElement === button);   // true
console.log(document.hasFocus());                 // 页面获得焦点时为 true
```

- `document.activeElement`：始终指向当前获得焦点的元素。页面刚加载完还没有元素获得焦点时，它指向 `document.body`。
- `document.hasFocus()`：判断文档是否拥有焦点（用户切到别的标签页时为 `false`）。

**注意**：这两个 API 在部分旧浏览器（IE8 及更早）中没有；用 `focus()` 强制抢焦点也可能被浏览器忽略（例如页面在后台标签页中）。

### 4.3 `HTMLDocument` 的变化

#### `readyState`

```js
if (document.readyState === "complete") {
  // 文档已完全加载并解析完成
  initApp();
} else {
  // 监听状态变化
  document.addEventListener("readystatechange", function () {
    if (document.readyState === "complete") {
      initApp();
    }
  });
}
```

取值含义：

- `loading`：文档正在加载；
- `interactive`：文档已被解析，但图片、样式表等子资源仍在加载；
- `complete`：文档及所有子资源都已加载完成。

**提示**：`readyState` 与 `DOMContentLoaded`（解析完成时触发）、`load`（所有资源加载完成时触发）事件语义相近。`DOMContentLoaded` 不必等图片，所以是初始化交互逻辑的推荐时机。

#### `compatMode`

```js
console.log(document.compatMode);   // "CSS1Compat" 表示标准模式，"BackCompat" 表示混杂模式
```

**用途**：在读取视口尺寸等对模式敏感的属性之前，先判断页面处于哪种模式（见 BOM 篇）。

#### `head` 与字符集

```js
document.head;                     // 指向 <head> 元素（旧写法要 getElementsByTagName("head")[0]）
document.charset;                  // 文档使用的字符集（只读）
document.defaultCharset;           // 浏览器默认字符集（只读）
```

### 4.4 字符集属性

`document.charset` 表示文档实际使用的字符集，可以用来判断页面编码是否如预期；`document.defaultCharset` 则是浏览器默认编码。二者可能不同，排查中文乱码时先看它们。

### 4.5 自定义数据属性：`dataset`

HTML5 允许在元素上添加以 `data-` 开头的自定义特性，并通过 `element.dataset` 以对象形式读写：

```html
<div id="myDiv" data-appId="12345" data-myname="Nicholas"></div>
```

```js
var div = document.getElementById("myDiv");

console.log(div.dataset.appId);      // "12345"
console.log(div.dataset.myname);     // "Nicholas"

// 设置
div.dataset.appId = "67890";
div.dataset.myColor = "red";         // 会新增 data-my-color 特性

console.log(div.getAttribute("data-app-id"));  // "67890"
console.log(div.getAttribute("data-my-color"));// "red"
```

**关键映射规则**：特性名是**短横线命名（kebab-case）**，属性名是**驼峰命名（camelCase）**。`data-app-id` 对应 `dataset.appId`，`data-my-color` 对应 `dataset.myColor`。赋值给 `dataset` 的属性也会写回到 DOM 的特性上，因此 `getAttribute()` 能读到。

```text
dataset 的双向映射

  HTML 特性（kebab-case）        JS 属性（camelCase）
  ─────────────────────────  ──►  ─────────────────────────
  data-app-id                ◄──►  dataset.appId
  data-my-color              ◄──►  dataset.myColor
  data-created               ◄──►  dataset.created

  规则：去掉 data- 前缀 → 短横线后首字母大写 → 合并成驼峰
  反向：驼峰遇到大写字母 → 插入短横线并转小写 → 加回 data- 前缀

  三条约束
    1) 值永远是字符串：dataset.count 读出来是 "3" 不是 3
    2) 赋值会同步写回特性，getAttribute 能读到
    3) 内容出现在 HTML 源码里 → 不要放敏感信息
```

图解说明：

- 映射是**双向且自动**的，所以既可以直接写特性，也可以改 `dataset` 属性，两边保持一致。
- 值永远是字符串是常见坑：比较、运算前要自己 `Number()` / `parseInt()`。
- 它本质是「把数据挂在 DOM 上」，因此会随 HTML 一起被看到，不适合放密钥或用户隐私。

**注意**：`dataset` 的值始终是**字符串**；不要在 `data-` 里放敏感信息（它会出现在 HTML 源码里）；`dataset` 在 IE10 及更早版本不支持（IE11 起支持）。老代码常见做法是直接用 `getAttribute("data-xxx")`。

### 4.6 插入标记：`innerHTML`、`outerHTML`、`insertAdjacentHTML()`

这三个是 DOM 操作中最高频、也最容易出事的 API。

#### `innerHTML`

读：返回元素内部所有子节点的 HTML 字符串；写：把字符串解析为节点树并整体替换内部内容。

```js
var div = document.getElementById("myDiv");

console.log(div.innerHTML);        // 例如 "\n <p>Hello</p>\n"
div.innerHTML = "<p>Hello world!</p>";
console.log(div.childNodes.length); // 2（<p> 与文本）
```

**必须注意的三个问题**：

1. **性能**：设置 `innerHTML` 会把整个子树重新解析重建，频繁设置（例如每秒几十次）代价很高；局部更新应改为直接修改节点。
2. **事件丢失**：原有子节点上的事件处理程序会随节点被丢弃而丢失（内存中的引用若还持有则可能造成泄漏）。
3. **安全**：绝不能把用户输入或第三方数据直接拼进 `innerHTML`，否则会造成 **XSS**。安全做法是用 `textContent` 写入纯文本，或对内容做严格转义。

#### `outerHTML`

与 `innerHTML` 的区别是：它连**元素自身**一起读写。设置 `outerHTML` 时，元素会被替换掉，返回值也是新元素：

```js
var div = document.getElementById("myDiv");

console.log(div.outerHTML);        // "<div id="myDiv"><p>Hello</p></div>"
div.outerHTML = "<p>Hello world!</p>";  // 整个 div 被替换为 p

console.log(div.parentNode);       // null（原 div 已不在文档树中）
```

**注意**：`outerHTML` 是写操作中最容易踩坑的 API——替换后原元素的引用变为「孤儿」，后续对它做的操作都不会反映到页面上。旧版 IE 对 `outerHTML` 的支持不完整，使用前应实测。

#### `insertAdjacentHTML()`

当只需要**在某个位置插入**一段 HTML，而不想重写整个元素内容时，`insertAdjacentHTML()` 比 `innerHTML +=` 高效得多（后者要把整棵子树重新解析）。

```js
element.insertAdjacentHTML(position, htmlString);
```

`position` 的四个合法值：

| 值 | 插入位置 |
| --- | --- |
| `"beforebegin"` | 元素之前（作为前一个同胞） |
| `"afterbegin"` | 元素内部第一个子节点之前 |
| `"beforeend"` | 元素内部最后一个子节点之后 |
| `"afterend"` | 元素之后（作为后一个同胞） |

```html
<div id="myDiv"><p>原有内容</p></div>
```

```js
var div = document.getElementById("myDiv");

div.insertAdjacentHTML("beforebegin", "<p>之前</p>");
div.insertAdjacentHTML("afterbegin",  "<p>内部开头</p>");
div.insertAdjacentHTML("beforeend",   "<p>内部结尾</p>");
div.insertAdjacentHTML("afterend",    "<p>之后</p>");
```

**输出说明**：执行后 `#myDiv` 前后各多一个 `<p>`，内部在原有内容的前后各多一个 `<p>`，而原有的 `<p>原有内容</p>` 保持不变（`innerHTML` 写法会把原有内容整体重写）。

**同族方法**：`insertAdjacentElement(position, element)` 与 `insertAdjacentText(position, text)`，语义相同但插入的是元素节点 / 纯文本（后者天然避免 XSS）。

```text
insertAdjacentHTML 的四个落点（对照元素自身）

            beforebegin
                 │
        ┌────────▼─────────┐
        │     元素自身      │
        │  ┌─────────────┐ │
 afterbegin│  原有内容    │ │ beforeend
        │  └─────────────┘ │
        └──────────────────┘
                 │
             afterend

  beforebegin / afterend  → 作为元素的前后同胞，落在元素外面
  afterbegin / beforeend  → 落在元素内部的最前 / 最后
  四个位置都不会重写原有内容 —— 这正是它比 innerHTML += 高效的原因
```

图解说明：

- 四个位置围绕「元素自身」分成两类：带 `begin`/`end` 且指向外部的是同胞位置，指向内部的是子节点位置。
- 与 `innerHTML +=` 的本质差别：后者要把整棵子树重新解析再写回，前者只插入新增的一小段。
- 同样接收 HTML 字符串，因此**同样有 XSS 风险**；插入纯文本请改用 `insertAdjacentText()`。

### 4.7 滚动

#### `scrollIntoView()`

```js
// 让元素滚动到可见区域
document.getElementById("target").scrollIntoView(true);    // 顶部对齐（默认）
document.getElementById("target").scrollIntoView(false);   // 底部对齐

// 传入配置对象（现代写法）
document.getElementById("target").scrollIntoView({ behavior: "smooth", block: "center" });
```

- 参数为 `true`：元素顶部与视口顶部对齐（默认行为）；
- 参数为 `false`：元素底部与视口底部对齐；
- 现代浏览器支持传入选项对象（`behavior` / `block` / `inline`），旧浏览器会忽略对象参数。

**注意**：它是**一次性**的滚动操作，不带动画（旧浏览器）；调用后页面位置改变，可能影响用户的阅读位置，应避免滥用（比如用它在页面加载时自动跳到锚点，容易让用户困惑）。

#### `scrollTo()`、`scrollBy()`、`scroll`

```js
window.scrollTo(0, 500);      // 滚动到 (0, 500) 位置
window.scrollBy(0, 100);      // 再向下滚 100 像素
window.scroll(0, 0);          // 回到顶部
```

`scrollIntoView()` 操作的是**元素**，这三者操作的是**文档/窗口**。`scrollBy()` 是相对当前位置的增量，`scrollTo()` 是绝对坐标。现代写法常用 `window.scrollTo({ top: 0, behavior: 'smooth' })`。

## 五、专有扩展

这些扩展来自各家浏览器的私有实现，部分已被标准化（如 `children`、`innerText` 已进入 HTML 规范），部分至今仍存在差异。

### 5.1 文档模式与 `document.all`

`document.all` 是 IE 独有的「文档中所有元素」的集合，也是 IE 用来判断文档模式的关键。实践中一个著名的历史怪癖是：

```js
if (document.all) {
  // 早年被用来判断「是不是 IE」，但这是不可靠的
}
```

**为什么不可靠**：后来其他浏览器为了兼容「只给 IE 看的网页」，在 `document.all` 上做了「假值」处理（存在但 `== false`）。因此它既不能用 `typeof` 简单判断，也不能用 `!!` 判断。用它做浏览器检测会误判。今天不应再使用 `document.all`，判断 IE 应使用特性检测。

### 5.2 `children` 属性

`children` 是 `childNodes` 的「元素版」：返回一个**只包含元素子节点**的 HTMLCollection。

```html
<ul id="list">
  <li>item 1</li>
  <li>item 2</li>
</ul>
```

```js
var ul = document.getElementById("list");

console.log(ul.childNodes.length);   // 通常 5（3 个空白文本 + 2 个 li）
console.log(ul.children.length);     // 2
console.log(ul.children[0].textContent);   // "item 1"
```

**输出说明**：`children` 直接给出 2 个列表项，完全避开了空白文本节点的干扰，这是它在遍历中比 `childNodes` 好用的原因。

### 5.3 `contains()` 与 `compareDocumentPosition()`

`contains()` 判断一个节点是否是另一个节点的后代：

```js
console.log(document.documentElement.contains(document.body));   // true
console.log(document.body.contains(document.documentElement));   // false
```

`compareDocumentPosition()` 返回一个**位掩码**，描述两个节点的相对位置：

| 掩码值 | 含义 |
| --- | --- |
| 1 | 无关（disconnected） |
| 2 | 目标在参照节点之前 |
| 4 | 目标在参照节点之后 |
| 8 | 目标是参照节点的祖先 |
| 16 | 目标是参照节点的后代 |
| 32 | 浏览器专用（已废弃） |

```js
var result = document.body.compareDocumentPosition(document.getElementById("myDiv"));
if (result & 16) {
  console.log("myDiv 是 body 的后代");
}
```

**注意**：返回值是位掩码，必须用**按位与**判断，不要直接 `==` 比较。

**兼容写法**（同时兼容老 IE 的 `contains()` 缺失情况）：

```js
function contains(refNode, otherNode) {
  if (typeof refNode.contains === "function") {
    return refNode.contains(otherNode);
  } else if (typeof refNode.compareDocumentPosition === "function") {
    return !!(refNode.compareDocumentPosition(otherNode) & 16);
  } else {
    var node = otherNode.parentNode;
    do {
      if (node === refNode) return true;
      node = node.parentNode;
    } while (node !== null);
    return false;
  }
}
```

### 5.4 `innerText` 与 `textContent`

两者都用来读取/写入元素内的**纯文本**，但语义并不相同：

| 对比项 | `innerText` | `textContent` |
| --- | --- | --- |
| 是否依赖渲染 | 是，读取的是**视觉上呈现**的文本 | 否，返回 DOM 中所有文本节点内容 |
| `<script>` / `<style>` 内容 | 不包含 | 包含 |
| 空白与换行 | 会按样式折叠，并保留视觉换行 | 原样返回 |
| 写入时 | 会替换全部子节点 | 会替换全部子节点 |
| 标准化 | 已进入 HTML 规范，但行为以浏览器为准 | DOM 标准，早期仅 Firefox 支持 |

```html
<div id="d">Hello <b>world</b>
<script>var a = 1;</script></div>
```

```js
var d = document.getElementById("d");
console.log(d.textContent);   // "Hello world\nvar a = 1;"
console.log(d.innerText);     // "Hello world"（不含 script 内容）
```

**输出说明**：`textContent` 把 `<script>` 里的文本也一并返回，`innerText` 只返回渲染出来的文字。

**实践建议**：写入纯文本时优先用 `textContent`（性能好、语义清晰、无 XSS 风险）；需要「所见即所得」的文本提取时才用 `innerText`，并注意它在旧版 Firefox 中不支持，需要 `textContent` 兜底：

```mermaid
flowchart TD
    A[要往页面里写内容] --> B{内容来自用户或第三方?}
    B -->|是 不可信| C{需要保留 HTML 结构吗?}
    C -->|不需要| D[textContent 或 insertAdjacentText<br/>纯文本 天然无 XSS]
    C -->|需要| E[先做净化 白名单标签与属性<br/>再写入 innerHTML]
    B -->|否 自己生成的固定片段| F{只插入一小段还是整体替换?}
    F -->|只插入| G[insertAdjacentHTML<br/>不重写整棵子树]
    F -->|整体替换| H[innerHTML<br/>注意旧子节点事件与引用会丢]
    D --> I[不要用 innerHTML 拼用户输入]
    E --> I
```

图解说明：

- 这棵树的第一个分叉是**安全性**，而不是性能：不可信内容默认走纯文本路径，需要保留结构时必须先净化。
- `textContent` 与 `innerText` 的差别是「读的是 DOM 文本」还是「读的是渲染结果」，写入纯文本时优先选 `textContent`。
- `innerHTML` 插入的 `<script>` 不会执行，但 `onerror`、`onload` 之类的事件属性会执行——这是「为什么过滤了 script 标签还是被 XSS」的常见答案。

```js
function getInnerText(element) {
  return typeof element.textContent === "string" ?
      element.textContent : element.innerText;
}
```

### 5.5 滚动相关的专有扩展

除 `scrollIntoView()` 外，历史上还有 `scrollIntoViewIfNeeded()`（只在元素不可见时才滚动）以及 `window.scrollByLines()` / `scrollByPages()`（Firefox 独有）等。这些 API 未被标准化，跨浏览器不可用，**不应在生产代码中依赖**；需要「判断是否在视口内」时可用 `getBoundingClientRect()` 与视口尺寸自行计算。

## 六、典型示例：结合选择符 API + classList + dataset 实现「待办列表」

```html
<ul id="todo"></ul>
<button id="add">新增</button>
```

```js
var list = document.getElementById("todo");

// 1. 用选择符 API 定位容器，用 classList 切换状态
function addTodo(text) {
  var li = document.createElement("li");

  // 用 textContent 写入，避免 XSS
  li.appendChild(document.createTextNode(text));

  // 用 dataset 保存业务数据，dataset 特性名映射为驼峰
  li.dataset.created = String(Date.now());

  list.appendChild(li);
}

// 2. 事件委托 + matches()：只对列表项响应
list.addEventListener("click", function (event) {
  var target = event.target;
  if (target.matches("li")) {
    target.classList.toggle("done");       // 切换完成状态
    console.log("创建时间：", target.dataset.created);
  }
});

// 3. 点击按钮新增任务（insertAdjacentHTML 适用于「只插入、不重写原有内容」的场景，
//    但此处内容由脚本生成，用 createElement + appendChild 更合适，也避免 XSS）
document.getElementById("add").addEventListener("click", function () {
  addTodo("新任务 " + (list.children.length + 1));
});

addTodo("学习 querySelector");
addTodo("学习 classList");
console.log(list.children.length);   // 2
```

**输出说明**：控制台先打印 `2`（两个任务）。点击某个任务后，该项获得 `done` 类并打印其 `created` 时间戳；点击「新增」按钮会追加一个新任务，`list.children.length` 增加 1。

## 七、常见问题与注意事项

1. **`querySelectorAll()` 是静态集合**，与 `getElementsByTagName()` 的动态集合相反——两者的差异是无数「遍历时元素数量对不上」bug 的根源，务必分清。
2. **`getElementsByClassName()` 的参数是空格分隔的类名列表**，不是 CSS 选择器；`classList` 的方法只认单个类名。
3. **`innerHTML` 有 XSS 风险**，写入用户数据前必须转义，或改用 `textContent` / `insertAdjacentText()`。
4. **`outerHTML` 会替换元素自身**，替换后原引用成为孤儿，后续操作无效果。
5. **`innerHTML` 插入 `<script>` 不会执行**；需要动态加载脚本请用 `document.createElement('script')`。
6. **`dataset` 的命名映射**：特性 `data-my-color` ↔ 属性 `dataset.myColor`；值永远是字符串。
7. **`document.all` 不可用于浏览器检测**，它有「假值」历史怪癖。
8. **`compareDocumentPosition()` 返回位掩码**，必须用 `&` 判断，不能直接比较。
9. **`innerText` 与 `textContent` 不等价**：前者依赖渲染、忽略 `script`/`style`；后者是 DOM 文本的原样拼接。
10. **滚动 API 不做动画**：`scrollIntoView()` 的一次性跳转可能打断用户阅读；现代浏览器支持 `behavior: 'smooth'`，旧浏览器会忽略选项对象。
11. **版本差异**：本篇涉及的带前缀 `matchesSelector`、`dataset`（IE11+）、`classList`（IE10+）、`readyState`/`activeElement` 等的支持情况各不相同；老代码中的兼容分支多与此有关，升级目标浏览器时应重新评估这些判断是否还有必要——以具体版本的文档与实测为准。

## 八、小结

- DOM 扩展的脉络是「私有实现 → 事实标准 → 写入规范」，学习时要分清**已标准化**（`querySelector*`、元素遍历、`classList`、`dataset`、`innerHTML`）与**仍私有**（`document.all`、部分滚动 API）。
- 选择符 API 让 CSS 选择器成为 JS 的查询语言：`querySelector()` 返回首个、`querySelectorAll()` 返回静态集合、`matches()` 判断匹配。
- 元素遍历属性（`firstElementChild` / `nextElementSibling` 等）解决了空白文本节点的老大难问题。
- HTML5 扩展覆盖了类操作、焦点管理、文档状态、自定义数据、插入标记与滚动，是日常开发最常用的部分。
- 专有扩展中，`children`、`contains()`、`innerText` 已进入规范但行为仍有差异；`document.all`、`scrollByLines()` 之类应避免依赖。
- 记住两条安全与性能铁律：**不要把不可信内容拼进 `innerHTML`**；**不要在循环里反复查询 DOM 或重建整棵子树**。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
- [javascript-e4xa](javascript-e4xa.md)
