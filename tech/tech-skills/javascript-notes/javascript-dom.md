---
title: JavaScript<DOM>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<DOM>

> **一句话**：DOM 就是浏览器把 HTML 解析成的一棵「对象树」，JavaScript 通过改这棵树来改页面；难点不在 API 本身，而在**动态集合**与**性能**。

## 一、背景：DOM 是什么

DOM（文档对象模型）是针对 HTML 和 XML 文档的一个 API（应用程序编程接口）。DOM 描绘了一个层次化的节点树，允许开发人员添加、移除和修改页面的某一部分。DOM 脱胎于 Netscape 及微软公司创始的 DHTML（动态 HTML），但现在它已经成为表现和操作页面标记的真正的跨平台、语言中立的方式。

1998 年 10 月，DOM1 级规范成为 W3C 的推荐标准，为基本的文档结构及查询提供了接口。IE、Firefox、Safari、Chrome 和 Opera 都非常完善地实现了 DOM。

**注意**：IE 中的所有 DOM 对象都是以 COM 对象的形式实现的。这意味着 IE 中的 DOM 对象与原生 JavaScript 对象的行为或活动特点并不一致（例如 NodeList 无法用 `Array.prototype.slice` 转换、节点常量无法访问等）。

一句话理解 DOM：**浏览器把 HTML 文档解析成一棵由对象组成的树，JavaScript 通过操作这棵树来改变页面**。DOM 不是语言，而是与语言无关的接口；同一个 DOM 可以被 JavaScript、Java、Python 等不同语言操作。

## 二、节点层次

DOM 可以将任何 HTML 或 XML 文档描绘成一个由多层节点构成的结构。节点分为几种不同的类型，每种类型分别表示文档中不同的信息及（或）标记。每个节点都拥有各自的特点、数据和方法，另外也与其他节点存在某种关系。节点之间的关系构成了层次，而所有页面标记则表现为一个以特定节点为根节点的树形结构。以下面的 HTML 为例：

```html
<html>
  <head>
    <title>Sample Page</title>
  </head>
  <body>
    <p>Hello World!</p>
  </body>
</html>
```

```text
上面的 HTML 被解析成的节点树（括号内是 nodeType / nodeName）

                        Document（9，#document）
                              │
                        <html>（1，HTML）
                       ╱                    ╲
             <head>（1，HEAD）          <body>（1，BODY）
                  │                          │
         <title>（1，TITLE）             <p>（1，P）
                  │                          │
        Text（3，#text）             Text（3，#text）
          "Sample Page"                 "Hello World!"

  每一层都是「父 → 子」关系；换行缩进产生的空白也是 Text 节点（IE8- 除外）。
```

图解说明：

- 树根是 Document 节点，它唯一的元素子节点 `<html>` 叫**文档元素**，其余内容都挂在它下面。
- 元素节点负责结构，文本节点负责内容；元素可以有子节点，文本节点和注释节点没有子节点。
- 空白字符是否生成文本节点在老浏览器里不一致，这是 `childNodes` 长度对不上的主要原因，遍历时应过滤 `nodeType === 1`。

文档节点是每个文档的根节点。在这个例子中，文档节点只有一个子节点，即 `<html>` 元素，我们称之为**文档元素**。文档元素是文档的最外层元素，文档中的其他所有元素都包含在文档元素中。每个文档只能有一个文档元素。在 HTML 页面中，文档元素始终都是 `<html>` 元素；在 XML 中，没有预定义的元素，因此任何元素都可能成为文档元素。

每一段标记都可以通过树中的一个节点来表示：HTML 元素通过**元素节点**表示，特性（attribute）通过**特性节点**表示，文档类型通过**文档类型节点**表示，而注释则通过**注释节点**表示。总共有 12 种节点类型，这些类型都继承自一个基类型。

### 2.1 Node 类型

DOM1 级定义了一个 Node 接口，该接口将由 DOM 中的所有节点类型实现。这个 Node 接口在 JavaScript 中是作为 Node 类型实现的；除了 IE 之外，在其他所有浏览器中都可以访问到这个类型。JavaScript 中的所有节点类型都继承自 Node 类型，因此所有节点类型都共享着相同的基本属性和方法。

每个节点都有一个 `nodeType` 属性，用于表明节点的类型。节点类型由在 Node 类型中定义的下列 12 个数值常量表示，任何节点类型必居其一：

- `Node.ELEMENT_NODE` (1)
- `Node.ATTRIBUTE_NODE` (2)
- `Node.TEXT_NODE` (3)
- `Node.CDATA_SECTION_NODE` (4)
- `Node.ENTITY_REFERENCE_NODE` (5)
- `Node.ENTITY_NODE` (6)
- `Node.PROCESSING_INSTRUCTION_NODE` (7)
- `Node.COMMENT_NODE` (8)
- `Node.DOCUMENT_NODE` (9)
- `Node.DOCUMENT_TYPE_NODE` (10)
- `Node.DOCUMENT_FRAGMENT_NODE` (11)
- `Node.NOTATION_NODE` (12)

```mermaid
mindmap
  root((12 种节点类型<br/>都继承自 Node))
    常用
      ELEMENT_NODE 1 元素
      TEXT_NODE 3 文本
      DOCUMENT_NODE 9 文档
      COMMENT_NODE 8 注释
    结构类
      ATTRIBUTE_NODE 2 特性
      DOCUMENT_TYPE_NODE 10 文档类型
      DOCUMENT_FRAGMENT_NODE 11 文档片段
      PROCESSING_INSTRUCTION_NODE 7 处理指令
    仅 XML
      CDATA_SECTION_NODE 4
      ENTITY_REFERENCE_NODE 5
      ENTITY_NODE 6
      NOTATION_NODE 12
```

图解说明：

- 12 种类型里，日常开发真正会碰到的只有元素、文本、文档、注释四种，其余大多只在 XML 文档中才有意义。
- 判定类型的最稳做法是比较数字（`nodeType === 1`），因为老 IE 不暴露 `Node` 构造函数，常量写法会报错。
- 判断「能不能有子节点」看类型：Element / Document / DocumentFragment 可以，Text / Comment / Attr 不行。

通过比较上面这些常量，可以很容易地确定节点的类型，例如：

```js
if (someNode.nodeType == Node.ELEMENT_NODE) {   // 在 IE 中无效
  alert("Node is an element.");
}
```

这个例子比较了 `someNode.nodeType` 与 `Node.ELEMENT_NODE` 常量。如果二者相等，则意味着 `someNode` 确实是一个元素。然而，由于 IE 没有公开 Node 类型的构造函数，因此上面的代码在 IE 中会导致错误。为了确保跨浏览器兼容，最好还是将 `nodeType` 属性与数字值进行比较，如下所示：

```js
if (someNode.nodeType == 1) {   // 适用于所有浏览器
  alert("Node is an element.");
}
```

并不是所有节点类型都受到 Web 浏览器的支持。开发人员最常用的就是元素节点和文本节点。

### 2.2 nodeName 和 nodeValue 属性

要了解节点的具体信息，可以使用 `nodeName` 和 `nodeValue` 这两个属性。这两个属性的值完全取决于节点的类型。在使用这两个值以前，最好是像下面这样先检测一下节点的类型：

```js
if (someNode.nodeType == 1) {
  value = someNode.nodeName;   // nodeName 的值是元素的标签名
}
```

在这个例子中，首先检查节点类型，看它是不是一个元素。如果是，则取得并保存 `nodeName` 的值。对于元素节点，`nodeName` 中保存的始终都是元素的标签名，而 `nodeValue` 的值则始终为 `null`。

### 2.3 节点关系

文档中所有的节点之间都存在这样或那样的关系。节点间的各种关系可以用传统的家族关系来描述，相当于把文档树比喻成家族谱。在 HTML 中，可以将 `<body>` 元素看成是 `<html>` 元素的子元素；相应地，也就可以将 `<html>` 元素看成是 `<body>` 元素的父元素。而 `<head>` 元素，则可以看成是 `<body>` 元素的同胞元素，因为它们都是一个父元素 `<html>` 的直接子元素。

每个节点都有一个 `childNodes` 属性，其中保存着一个 NodeList 对象。NodeList 是一种类数组对象，用于保存一组有序的节点，可以通过位置来访问这些节点。请注意，虽然可以通过方括号语法来访问 NodeList 的值，而且这个对象也有 `length` 属性，但它并不是 Array 的实例。NodeList 对象的独特之处在于，它实际上是基于 DOM 结构动态执行查询的结果，因此 DOM 结构的变化能够自动反映在 NodeList 对象中。我们常说，NodeList 是有生命、有呼吸的对象，而不是我们第一次访问它们的某个瞬间拍摄下来的一张快照。

下面的例子展示了如何访问保存在 NodeList 中的节点——可以通过方括号，也可以使用 `item()` 方法：

```js
var firstChild = someNode.childNodes[0];
var secondChild = someNode.childNodes.item(1);
var count = someNode.childNodes.length;
```

无论使用方括号还是使用 `item()` 方法都没有问题，但使用方括号语法看起来与访问数组相似，因此颇受一些开发人员的青睐。另外，要注意 `length` 属性表示的是访问 NodeList 的那一刻，其中包含的节点数量。对 `arguments` 对象使用 `Array.prototype.slice()` 方法可以将其转换为数组。而采用同样的方法，也可以将 NodeList 对象转换为数组。例如：

```js
// 在 IE 8 及之前版本中无效
var arrayOfNodes = Array.prototype.slice.call(someNode.childNodes, 0);
```

除了 IE8 及更早版本之外，这行代码能在任何浏览器中运行。由于 IE8 及更早版本将 NodeList 实现为一个 COM 对象，而我们不能像使用 JScript 对象那样使用这种对象，因此上面的代码会导致错误。要想在 IE 中将 NodeList 转换为数组，必须手动枚举所有成员。下列代码在所有浏览器中都可以运行：

```js
function convertToArray(nodes) {
  var array = null;
  try {
    array = Array.prototype.slice.call(nodes, 0);   // 针对非 IE 浏览器
  } catch (ex) {
    array = new Array();
    for (var i = 0, len = nodes.length; i < len; i++) {
      array.push(nodes[i]);
    }
  }
  return array;
}
```

这个 `convertToArray()` 函数首先尝试了创建数组的最简单方式。如果导致了错误（说明是在 IE8 及更早版本中），则通过 try-catch 块来捕获错误，然后手动创建数组。这是另一种「检测怪癖」的形式。

每个节点都有一个 `parentNode` 属性，该属性指向文档中的父节点。包含在 `childNodes` 列表中的所有节点都具有相同的父节点，因此它们的 `parentNode` 属性都指向同一个节点。此外，包含在 `childNodes` 列表中的每个节点相互之间都是同胞节点。通过使用列表中每个节点的 `previousSibling` 和 `nextSibling` 属性，可以访问同一列表中的其他节点。列表中第一个节点的 `previousSibling` 属性值为 `null`，而列表中最后一个节点的 `nextSibling` 属性的值同样也为 `null`，如下面的例子所示：

```js
if (someNode.nextSibling == null) {
  alert("Last node in the parent's childNodes list.");
} else if (someNode.previousSibling === null) {
  alert("First node in the parent's childNodes list.");
}
```

当然，如果列表中只有一个节点，那么该节点的 `nextSibling` 和 `previousSibling` 都为 `null`。

父节点与其第一个和最后一个子节点之间也存在特殊关系。父节点的 `firstChild` 和 `lastChild` 属性分别指向其 `childNodes` 列表中的第一个和最后一个节点。其中，`someNode.firstChild` 的值始终等于 `someNode.childNodes[0]`，而 `someNode.lastChild` 的值始终等于 `someNode.childNodes[someNode.childNodes.length - 1]`。在只有一个节点的情况下，`firstChild` 和 `lastChild` 指向同一个节点。如果没有子节点，那么 `firstChild` 和 `lastChild` 的值均为 `null`。明确这些关系能够对我们查找和访问文档结构中的节点提供极大的便利。

在反映这些关系的所有属性当中，`childNodes` 属性与其他属性相比更方便一些，因为只须使用简单的关系指针，就可以通过它访问文档树中的任何节点。另外，`hasChildNodes()` 也是一个非常有用的方法，这个方法在节点包含一或多个子节点的情况下返回 `true`；应该说，这是比查询 `childNodes` 列表的 `length` 属性更简单的方法。

所有节点都有的最后一个属性是 `ownerDocument`，该属性指向表示整个文档的文档节点。这种关系表示的是任何节点都属于它所在的文档，任何节点都不能同时存在于两个或更多个文档中。通过这个属性，我们可以不必在节点层次中通过层层回溯到达顶端，而是可以直接访问文档节点。

**注意**：虽然所有节点类型都继承自 Node，但并不是每种节点都有子节点（例如 Text、Comment、Attr 节点的 `childNodes.length` 为 0）。

```text
节点关系指针一览（以 ul 的三个 li 为例）

                    <ul>  parentNode / ownerDocument = document
                     │
        firstChild ──┼─────────────────── lastChild
                     ▼
   previousSibling ◀▶ [li#1] ◀▶ [li#2] ◀▶ [li#3] ◀▶ nextSibling
                          ▲           ▲
                          └── childNodes（动态 NodeList，length = 3）

  头节点 previousSibling === null；尾节点 nextSibling === null
  只有 li#1 时，firstChild === lastChild；没有子节点时两者都是 null
  往上：parentNode / ownerDocument；往下：childNodes / firstChild / lastChild
```

图解说明：

- 横向靠 `previousSibling` / `nextSibling`，纵向靠 `parentNode` / `childNodes`，斜向靠 `firstChild` / `lastChild`。
- 这些指针**全部是只读的**，所以改结构必须走 `appendChild()` 之类的操作方法。
- `childNodes` 是动态查询结果，DOM 一变它就跟着变；需要稳定快照时应先转成数组。

### 2.4 操作节点

因为关系指针都是只读的，所以 DOM 提供了一些操作节点的方法。其中，最常用的方法是 `appendChild()`，用于向 `childNodes` 列表的末尾添加一个节点。添加节点后，`childNodes` 的新增节点、父节点及以前的最后一个子节点的关系指针都会相应地得到更新。更新完成后，`appendChild()` 返回新增的节点。例子：

```js
var returnedNode = someNode.appendChild(newNode);
alert(returnedNode == newNode);        // true
alert(someNode.lastChild == newNode);  // true
```

如果传入到 `appendChild()` 中的节点已经是文档的一部分了，那结果就是将该节点从原来的位置转移到新位置。即使可以将 DOM 树看成是由一系列指针连接起来的，但任何 DOM 节点也不能同时出现在文档中的多个位置上。因此，如果在调用 `appendChild()` 时传入了父节点的第一个子节点，那么该节点就会成为父节点的最后一个子节点，例子：

```js
// someNode 有多个子节点
var returnedNode = someNode.appendChild(someNode.firstChild);
alert(returnedNode == someNode.firstChild);   // false
alert(returnedNode == someNode.lastChild);    // true
```

如果需要把节点放在 `childNodes` 列表中某个特定的位置上，而不是放在末尾，那么可以使用 `insertBefore()` 方法。这个方法接受两个参数：要插入的节点和作为参照的节点。插入节点后，被插入的节点会变成参照节点的前一个同胞节点（`previousSibling`），同时被方法返回。如果参照节点是 `null`，则 `insertBefore()` 与 `appendChild()` 执行相同的操作，如下面的例子所示：

```js
// 插入后成为最后一个子节点
returnedNode = someNode.insertBefore(newNode, null);
alert(newNode == someNode.lastChild);   // true

// 插入后成为第一个子节点
var returnedNode = someNode.insertBefore(newNode, someNode.firstChild);
alert(returnedNode == newNode);         // true
alert(newNode == someNode.firstChild);  // true

// 插入到最后一个子节点前面
returnedNode = someNode.insertBefore(newNode, someNode.lastChild);
alert(newNode == someNode.childNodes[someNode.childNodes.length - 2]);   // true
```

前面介绍的 `appendChild()` 和 `insertBefore()` 方法都只插入节点，不会移除节点。而下面要介绍的 `replaceChild()` 方法接受的两个参数是：要插入的节点和要替换的节点。要替换的节点将由这个方法返回并从文档树中被移除，同时由要插入的节点占据其位置。例子：

```js
// 替换第一个子节点
var returnedNode = someNode.replaceChild(newNode, someNode.firstChild);

// 替换最后一个子节点
returnedNode = someNode.replaceChild(newNode, someNode.lastChild);
```

在使用 `replaceChild()` 插入一个节点时，该节点的所有关系指针都会从被它替换的节点复制过来。尽管从技术上讲，被替换的节点仍然还在文档中，但它在文档中已经没有了自己的位置。

如果只想移除而非替换节点，可以使用 `removeChild()` 方法。这个方法接受一个参数，即要移除的节点。被移除的节点将成为方法的返回值，如下面的例子所示：

```js
// 移除第一个子节点
var formerFirstChild = someNode.removeChild(someNode.firstChild);

// 移除最后一个子节点
var formerLastChild = someNode.removeChild(someNode.lastChild);
```

与使用 `replaceChild()` 方法一样，通过 `removeChild()` 移除的节点仍然为文档所有，只不过在文档中已经没有了自己的位置。

前面介绍的四个方法操作的都是某个节点的子节点，也就是说，要使用这几个方法必须先取得父节点（使用 `parentNode` 属性）。另外，并不是所有类型的节点都有子节点，如果在不支持子节点的节点上调用了这些方法，将会导致错误发生。

```mermaid
flowchart TD
    A["要改 DOM 结构"] --> B{"要做什么?"}
    B -->|新增到末尾| C["parent.appendChild(new)"]
    B -->|新增到指定位置| D["parent.insertBefore(new, ref)<br/>ref 为 null 时等价于 appendChild"]
    B -->|替换| E["parent.replaceChild(new, old)<br/>返回被替换掉的 old"]
    B -->|删除| F["parent.removeChild(node)<br/>必须通过父节点调用"]
    C --> G{"节点已在文档中?"}
    G -->|是| H["效果是『移动』而非复制"]
    G -->|否| I["插入成功，返回该节点"]
    D --> H
    E --> J["被替换的节点仍在内存里<br/>但已无位置，成为游离节点"]
    F --> K["被移除的节点同样游离<br/>仍可重新 appendChild"]
    B -->|复制| L["node.cloneNode(deep)<br/>副本是孤儿，需自行插入"]
```

图解说明：

- 四个操作方法的共同前提是**先拿到父节点**，因为它们都是「对某个节点的子节点」下手。
- 传入一个已在文档中的节点时，`appendChild` / `insertBefore` 做的是移动，同一节点不能同时出现在两处。
- `replaceChild` / `removeChild` 之后节点并未销毁，只是脱离文档树，仍可重新插入或解除引用。

### 2.5 其他方法

有两个方法是所有类型的节点都有的。第一个就是 `cloneNode()`，用于创建调用这个方法的节点的一个完全相同的副本。`cloneNode()` 方法接受一个布尔值参数，表示是否执行深复制。在参数为 `true` 的情况下，执行深复制，也就是复制节点及其整个子节点树；在参数为 `false` 的情况下，执行浅复制，即只复制节点本身。复制后返回的节点副本属于文档所有，但并没有为它指定父节点。因此，这个节点副本就成为了一个“孤儿”，除非通过 `appendChild()`、`insertBefore()` 或 `replaceChild()` 将它添加到文档中。例如，假设有下面的 HTML 代码：

```html
<ul>
  <li>item 1</li>
  <li>item 2</li>
  <li>item 3</li>
</ul>
```

如果我们已经将 `<ul>` 元素的引用保存在了变量 `myList` 中，那么通常下列代码就可以看出使用 `cloneNode()` 方法的两种模式：

```js
var deepList = myList.cloneNode(true);
alert(deepList.childNodes.length);      // 3（IE<9）或 7（其他浏览器）

var shallowList = myList.cloneNode(false);
alert(shallowList.childNodes.length);   // 0
```

在这个例子中，`deepList` 中保存着一个对 `myList` 执行深复制得到的副本。因此，`deepList` 中包含 3 个列表项，每个列表项中都包含文本。而变量 `shallowList` 中保存着对 `myList` 执行浅复制得到的副本，因此它不包含子节点。`deepList.childNodes.length` 中的差异主要是因为 IE8 及更早版本与其他浏览器处理空白字符的方式不一样：IE9 之前的版本不会为空白符创建节点。

**注意**：`cloneNode()` 方法不会复制添加到 DOM 节点中的 JavaScript 属性，例如事件处理程序等。这个方法只复制特性、（在明确指定的情况下也复制）子节点，其他一切都不会复制。IE 在此存在一个 bug，即它会复制事件处理程序，所以我们建议在复制之前最好先移除事件处理程序。

`normalize()`，这个方法唯一的作用就是处理文档树中的文本节点。由于解析器的实现或 DOM 操作等原因，可能会出现文本节点不包含文本，或者接连出现两个文本节点的情况。当在某个节点上调用这个方法时，就会在该节点的后代节点中查找上述两种情况。如果找到了空文本节点，则删除它；如果找到相邻的文本节点，则将它们合并为一个文本节点。

## 三、Document 类型

JavaScript 通过 Document 类型标识文档。在浏览器中，`document` 对象是 HTMLDocument（继承自 Document 类型）的一个实例，表示整个 HTML 页面。而且，`document` 对象是 window 对象的一个属性，因此可以将其作为全局对象来访问。Document 节点具有下列特征：

- `nodeType` 的值为 9；
- `nodeName` 的值为 `"#document"`；
- `nodeValue` 的值为 `null`；
- `parentNode` 的值为 `null`；
- `ownerDocument` 的值为 `null`；
- 其子节点可能是一个 DocumentType（最多一个）、Element（最多一个）、ProcessingInstruction 或 Comment。

Document 类型可以表示 HTML 页面或者其他基于 XML 的文档。不过，最常见的应用还是作为 HTMLDocument 实例的 `document` 对象。通过这个文档对象，不仅可以取得与页面有关的信息，而且还能操作页面的外观及其底层结构。

**注意**：在 Firefox、Safari、Chrome 和 Opera 中，可以通过脚本访问 Document 类型的构造函数和原型。但在所有浏览器中都可以访问 HTMLDocument 类型的构造函数和原型，包括 IE8 及后续版本。

### 3.1 文档的子节点

虽然 DOM 标准规定 Document 节点的子节点可以是 DocumentType、Element、ProcessingInstruction 或 Comment，但还有两个内置的访问其子节点的快捷方式。第一个就是 `documentElement` 属性，该属性始终指向 HTML 页面中的 `<html>` 元素。另一个就是通过 `childNodes` 列表访问文档元素，但通过 `documentElement` 属性则能更快捷、更直接地访问该元素。以下面这个简单的页面为例：

```html
<html>
  <body>
  </body>
</html>
```

其访问方式如下：

```js
document.documentElement;        // 指向 <html>
document.childNodes[0];          // 通常也是 <html>（视注释/文档类型位置而定）
document.body;                   // 指向 <body>
document.doctype;                // 指向文档类型节点（若有）
```

### 3.2 文档信息

`document` 对象还提供了一些与页面整体相关的只读信息：

```js
document.title;         // 页面标题，可写：document.title = "新标题"
document.URL;           // 当前页面完整 URL（只读）
document.domain;        // 域名；可写，但只能改为更宽松的父域
document.referrer;      // 链接到当前页面的那个页面的 URL
```

其中 `domain` 是唯一可写的，它主要用来解决**跨子域**访问受限的问题：例如 `a.example.com` 与 `b.example.com` 的页面各自执行 `document.domain = "example.com"` 后，就可以互相访问对方的 DOM 了。注意 `domain` 只能向更宽松（更短）的域名设置，不能反向设置；并且随着 `postMessage` 与 CORS 的普及，这种做法已不推荐。

### 3.3 查找元素

DOM1 提供了三个查找方法，它们是所有选择器操作的基础：

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `getElementById(id)` | 单个元素或 `null` | 按 `id` 特性查找，全文档唯一 |
| `getElementsByTagName(tag)` | NodeList（HTML 中为 HTMLCollection） | 按标签名查找，传入 `"*"` 表示所有元素 |
| `getElementsByName(name)` | NodeList | 按 `name` 特性查找，主要用于单选按钮 |

```html
<div id="main" class="box">主内容</div>
<input type="radio" name="color" value="red">
<input type="radio" name="color" value="blue">
```

```js
var main = document.getElementById("main");           // 找到 <div>
var divs = document.getElementsByTagName("div");       // 只有一个
var all = document.getElementsByTagName("*");          // 文档中所有元素
var radios = document.getElementsByName("color");      // 2 个 <input>
alert(radios.length);                                  // 2
```

**输出说明**：前两行分别取得元素引用，第三个返回包含全部元素的集合，最后一个返回 2 个单选按钮。

```mermaid
flowchart LR
    A["要查元素"] --> B{"按什么查?"}
    B -->|id| C["getElementById(id)<br/>返回单个元素或 null<br/>大小写敏感"]
    B -->|标签名| D["getElementsByTagName(tag)<br/>传 '*' 取全部元素<br/>返回动态集合"]
    B -->|name 特性| E["getElementsByName(name)<br/>主要用于单选按钮组"]
    C --> F["静态结果：只查一次"]
    D --> G["动态集合：DOM 一改，结果跟着变"]
    E --> G
    G --> H["遍历前先缓存 length<br/>需要边遍历边改时先转数组"]
```

图解说明：

- 只有 `getElementById` 返回单个元素，其余两个返回**动态集合**，两者在用法上不能混。
- 动态集合意味着「取到的集合对象」和「集合里的元素」会随 DOM 变化而变，这是遍历时增删元素出 bug 的根源。
- 现代开发中，`querySelector` / `querySelectorAll` 更通用；注意 `querySelectorAll` 返回的是**静态** NodeList。

**注意**：`getElementsByTagName()` 返回的集合是**动态的**——后续 DOM 变化会反映到同一个集合对象上。循环中边遍历边增删元素是典型 bug 来源。另外，`getElementById()` 的参数必须与元素的 `id` 特性**严格区分大小写**（HTML 中 `id` 值是大小写敏感的），且页面上出现重复 `id` 时返回第一个，行为不可靠。

### 3.4 DOM 一致性检测

由于 DOM 规范分模块实现，可以通过 `document.implementation` 查询浏览器对某一模块的支持情况：

```js
var isSupported = document.implementation.hasFeature("XML", "1.0");
```

**注意**：`hasFeature()` 在历史上被证明不可靠（很多浏览器为了「兼容」对几乎所有特性都返回 `true`），因此**不要把它当作能力检测的唯一依据**；应直接检测具体 API 是否存在（`typeof document.querySelectorAll === 'function'`）。该方法在现代规范中已被废弃。

### 3.5 文档写入

`document` 提供了四个输出流写入方法：

```js
document.write("<p>在文档解析过程中写入</p>");
document.writeln("<p>带换行</p>");
document.open();
document.close();
```

它们只能在文档**解析过程中**使用（例如外部脚本同步执行时），用于向页面追加内容；如果在文档加载完成后调用 `document.write()`，会**清空整个文档**再写入，属于破坏性操作。现代开发中几乎不使用它们，应改用 DOM 节点操作。

## 四、Element 类型

Element 类型用于表示 XML 或 HTML 元素，提供了对元素标签名、子节点及特性的访问。元素节点的特征：

- `nodeType` 的值为 1；
- `nodeName` 的值为元素的标签名；
- `nodeValue` 的值为 `null`；
- `parentNode` 可能是 Document 或 Element；
- 其子节点可能是 Element、Text、Comment、ProcessingInstruction、CDATASection 或 EntityReference。

### 4.1 标签名

```js
var div = document.getElementById("main");
alert(div.tagName);     // "DIV"
alert(div.nodeName);    // "DIV"（与 tagName 相同）
```

在 HTML 中，`tagName` 始终返回**大写**形式；在 XML 中则按文档中的原始大小写返回。因此比较标签名时推荐统一转换：

```js
if (element.tagName.toLowerCase() == "div") { /* ... */ }
```

### 4.2 特性（attribute）操作

每个元素都有一组可读写的特性相关方法：

| 方法 / 属性 | 说明 |
| --- | --- |
| `getAttribute(name)` | 取得特性值，不存在时返回 `null` |
| `setAttribute(name, value)` | 设置特性值（会体现在 HTML 标记上） |
| `removeAttribute(name)` | 移除特性 |
| `hasAttribute(name)` | 是否存在该特性 |
| `attributes` | NamedNodeMap，包含元素所有特性节点 |

```js
var div = document.getElementById("main");

div.setAttribute("data-role", "panel");
alert(div.getAttribute("data-role"));   // "panel"
alert(div.hasAttribute("id"));          // true
div.removeAttribute("id");              // 移除 id
```

**特性（attribute）与属性（property）的区别**：特性是 HTML 标记上写的东西，属性是 DOM 对象上的成员。多数情况下二者同步，但并非全部：例如 `<input value="abc">` 的 `value` 特性只是初始值，用户输入后 `input.value` 属性会改变而特性不变；又如 `checked`、`selected`、`disabled` 这类布尔特性只关心「有无」。因此判断「有没有某个特性」应使用 `hasAttribute()` 或 `getAttribute() === null`，而不是判断属性是否为 `false`。

```text
特性（attribute，标记上写的） vs 属性（property，DOM 对象上的）

  HTML 标记：<input id="ipt" value="abc" disabled>
                      │              │
       特性（attribute）│              │属性（property）
       getAttribute()   ▼              ▼  input.value
       "abc"（初始值，永不变）        "abc" → 用户输入后变成 "xyz"
                                      disabled: true（布尔，只看有无）

  多数情况二者同步：改 attribute 会反映到 property，反之亦然
  不同步的典型：value / checked / selected / disabled 这类与「状态」相关的

  判断有没有这个特性：hasAttribute() 或 getAttribute() === null
  千万别用：if (el.disabled) 这类判断去推断特性是否存在（状态可能被脚本改过）
```

图解说明：

- 特性是**初始声明**，属性是**当前状态**；一旦用户开始输入，属性就可能与特性分道扬镳。
- 布尔特性只关心「有没有」，所以 `getAttribute("disabled")` 得到空字符串而不是 `"true"`。
- `data-*` 自定义特性通过 `dataset` 读写，是唯一被规范正式承认的自定义特性形式。

**自定义特性**：为了不与未来的标准特性冲突，HTML5 规定自定义特性应以 `data-` 开头，并且可以通过 `element.dataset` 方便地读写。

### 4.3 attributes 集合

`attributes` 属性是一个 NamedNodeMap，与 NodeList 类似也是动态集合，但访问方式略有不同：

```js
var div = document.getElementById("main");
var attr = div.attributes[0];              // 按位置访问
var idAttr = div.attributes["id"];         // 按名称访问
var idAttr2 = div.attributes.getNamedItem("id");  // 按名称访问（推荐）
div.attributes.removeNamedItem("id");
```

NamedNodeMap 中的每一项是一个 Attr 节点（`nodeType == 2`），具有 `name`、`value`、`specified` 等属性。日常开发中直接用 `getAttribute`/`setAttribute` 更直观。

### 4.4 创建元素

```js
var div = document.createElement("div");
div.id = "newDiv";
div.className = "panel";
div.setAttribute("data-role", "panel");

// 尚未加入文档树，页面无变化
document.body.appendChild(div);
```

`document.createElement()` 只创建游离节点，必须再插入文档树才会渲染。也可以一次性设置特性：`document.createElement("div")` 之后逐个赋值即可；更复杂的结构通常用「创建元素 + 创建文本节点 + 逐层 appendChild」组装。

## 五、Text 类型

文本节点由 Text 类型表示，包含纯文本内容（可以包含转义后的 HTML 字符，但不解析为标记）。其特征：

- `nodeType` 的值为 3；
- `nodeName` 的值为 `"#text"`；
- `nodeValue` 的值为节点所包含的文本；
- `parentNode` 是一个 Element；
- **不支持子节点**。

### 5.1 创建与操作文本节点

```js
var element = document.createElement("div");
var textNode = document.createTextNode("Hello world!");
element.appendChild(textNode);
document.body.appendChild(element);

alert(element.childNodes.length);   // 1
alert(element.firstChild.nodeValue); // "Hello world!"
```

文本节点的方法：

| 方法 | 说明 |
| --- | --- |
| `appendData(text)` | 追加文本 |
| `deleteData(offset, count)` | 删除指定位置起若干字符 |
| `insertData(offset, text)` | 在指定位置插入文本 |
| `replaceData(offset, count, text)` | 替换指定位置起若干字符 |
| `substringData(offset, count)` | 取得子串 |

```js
var tn = element.firstChild;
tn.appendData(" 你好");
alert(tn.nodeValue);              // "Hello world! 你好"
tn.replaceData(0, 5, "Hi");
alert(tn.nodeValue);              // "Hi world! 你好"
```

### 5.2 合并与拆分

- `element.normalize()`：合并相邻文本节点、删除空文本节点（见 2.5 节）。
- `textNode.splitText(offset)`：从指定位置把一个文本节点拆成两个，返回后一个节点。常用于「在光标处插入内容」这类编辑场景。

```js
var tn = element.firstChild;               // "Hello world!"
var newTn = tn.splitText(5);
alert(tn.nodeValue);                       // "Hello"
alert(newTn.nodeValue);                    // " world!"
alert(element.childNodes.length);          // 2
```

### 5.3 空白字符节点

浏览器解析 HTML 时，会把元素间的换行与缩进也当作文本节点。例如：

```html
<ul>
  <li>item 1</li>
  <li>item 2</li>
</ul>
```

`ul.childNodes.length` 通常是 5（3 个 `<li>` + 元素之间的空白文本节点），而在 IE8 及更早版本中则只有 2。**这是 DOM 遍历中最常见的「幽灵节点」问题**。解决办法：

- 使用 `firstElementChild` / `nextElementSibling` 等「元素版」关系属性（IE9+ 支持）；
- 使用 `children`（HTMLCollection，只含元素）；
- 使用 `querySelectorAll()` 之类按选择器查询的方法；
- 遍历时显式判断 `nodeType === 1`。

## 六、Comment、CDATASection 与 DocumentFragment

- **Comment**：`nodeType` 为 8，`nodeName` 为 `"#comment"`，`nodeValue` 为注释内容；可通过 `document.createComment()` 创建，不支持子节点。
- **CDATASection**：`nodeType` 为 4，`nodeName` 为 `"#cdata-section"`，仅在 XML 文档中有效，HTML 中不会出现。
- **DocumentFragment**：`nodeType` 为 11，`nodeName` 为 `"#document-fragment"`，是一种**轻量级的容器**。它可以包含节点，但在文档树中没有位置，因此**不会触发重排/重绘**；把组装好的片段一次性 `appendChild()` 到文档，能显著减少 DOM 操作次数。

```js
// 用 DocumentFragment 批量插入
var fragment = document.createDocumentFragment();
var ul = document.getElementById("list");

for (var i = 0; i < 100; i++) {
  var li = document.createElement("li");
  li.appendChild(document.createTextNode("item " + (i + 1)));
  fragment.appendChild(li);       // 先放进片段，不触发渲染
}

ul.appendChild(fragment);         // 一次性插入文档树
```

```mermaid
flowchart LR
    subgraph 慢["逐次插入文档（100 次重排）"]
        A1["createElement"] --> A2["appendChild 到文档"] --> A3["触发布局计算"] --> A4["渲染"] --> A1
    end
    subgraph 快["先放进 DocumentFragment（0 次中间渲染）"]
        B1["createElement"] --> B2["appendChild 到 fragment"] --> B1
        B2 --> B3["一次性 appendChild 到文档"] --> B4["只触发 1 次布局与渲染"]
    end
```

图解说明：

- DocumentFragment 是「没有位置的容器」，往里塞节点不会触发任何渲染开销。
- 真正的收益不是省了多少次 DOM 调用，而是**把 N 次布局/重绘合并成 1 次**。
- 同样的思路还有：先 `removeChild` 脱离文档树 → 批量修改 → 再插回，以及用 `innerHTML` 一次拼好字符串。

**输出说明**：循环结束后页面只发生一次结构更新，`#list` 中出现 100 个列表项。相比「每循环一次就 appendChild 到文档」，片段方案避免了 100 次中间的布局计算。

## 七、Attr 类型

Attr 节点用于表示元素的特性：`nodeType` 为 2，`nodeName` 是特性名，`nodeValue` 是特性值，`parentNode` 为 `null`，不支持子节点。虽然 Attr 也是一种节点，但**一般不推荐直接创建和使用 Attr 节点**（`document.createAttribute()` + `element.setAttributeNode()`），因为它的行为不如 `getAttribute`/`setAttribute` 直观，且容易与属性混淆。

## 八、DOM 操作技术

### 8.1 动态脚本

在页面加载完成后，可以用脚本动态创建 `<script>` 元素来加载外部 JS：

```js
function loadScript(url) {
  var script = document.createElement("script");
  script.type = "text/javascript";
  script.src = url;
  document.body.appendChild(script);
}

loadScript("client.js");
```

**注意**：用 `innerHTML` 插入 `<script>` 元素时，脚本**不会被执行**（这是浏览器出于安全与性能考虑的设计），必须用 DOM 方法创建并插入。

### 8.2 动态样式

```js
function loadStyles(url) {
  var link = document.createElement("link");
  link.rel = "stylesheet";
  link.type = "text/css";
  link.href = url;
  document.getElementsByTagName("head")[0].appendChild(link);
}

loadStyles("theme.css");
```

同样，`<style>` 元素也可以动态创建并向其文本节点写入 CSS 规则。注意 CSS 的加载会阻塞渲染，动态插入样式时要考虑「闪烁」（FOUC）问题。

### 8.3 操作表格

表格的 DOM 结构（`<table>` → `<thead>`/`<tbody>` → `<tr>` → `<td>`）如果纯手工创建会非常啰嗦，DOM 为表格元素提供了一组专用属性与方法：

```js
var table = document.createElement("table");
table.border = 1;
table.width = "100%";

// 创建表头行
var tbody = document.createElement("tbody");
table.appendChild(tbody);
var row = tbody.insertRow(0);
var cell1 = row.insertCell(0);
cell1.appendChild(document.createTextNode("姓名"));
var cell2 = row.insertCell(1);
cell2.appendChild(document.createTextNode("年龄"));

document.body.appendChild(table);
```

**输出说明**：页面出现一个 1 像素边框、宽度 100% 的表格，第一行两个单元格分别是「姓名」与「年龄」。

表格元素的其他便捷 API：

- 属性：`rows`、`tBodies`、`tHead`、`tFoot`、`caption`；
- 方法：`createCaption()`、`deleteCaption()`、`createTHead()`、`deleteTHead()`、`createTFoot()`、`deleteTFoot()`；
- `<tbody>`：`rows`、`insertRow(pos)`、`deleteRow(pos)`；
- `<tr>`：`cells`、`insertCell(pos)`、`deleteCell(pos)`。

使用这些方法比逐层 `createElement` + `appendChild` 简洁得多，但要注意：**直接向 `<table>` 里 `appendChild` 一个 `<tr>` 是不规范的**，应先放进 `<tbody>`。

### 8.4 使用 NodeList 时注意性能

NodeList 与 NamedNodeMap 是**动态集合**：每次访问 `length` 或下标都可能触发一次查询。因此下面这种写法性能很差：

```js
// 不好：每次循环都重新读取 length 并可能触发查询
for (var i = 0; i < document.getElementsByTagName("div").length; i++) {
  // ...
}

// 好：先缓存
var divs = document.getElementsByTagName("div");
for (var i = 0, len = divs.length; i < len; i++) {
  // ...
}
```

| 对比项 | NodeList | HTMLCollection |
| --- | --- | --- |
| 来源 | `childNodes`、`querySelectorAll()` | `children`、`getElementsByTagName()`、`document.forms` 等 |
| 内容 | 任意节点（元素 + 文本 + 注释） | 仅元素节点 |
| 是否动态 | `childNodes` 动态；`querySelectorAll()` **静态** | 始终动态 |
| 访问方式 | 下标、`item(i)` | 下标、`item(i)`，还支持按 `id`/`name` 取项 |
| 常用场景 | 遍历所有子节点 | 遍历元素子节点（避开空白文本节点） |

```text
同一段 HTML 下两种集合的差异

  <ul id="list">
    <li>a</li>
    <li>b</li>
  </ul>

  list.childNodes  →  [Text("\n "), li, Text("\n "), li, Text("\n")]  length = 5
  list.children    →  [li, li]                                          length = 2

  遍历子元素时优先用 children / firstElementChild / nextElementSibling
  必须遍历全部节点时才用 childNodes，并自行判断 nodeType
```

图解说明：

- 最常见的困惑来源是 `childNodes` 里的空白文本节点：想遍历元素就该用 `children` 系列。
- 「NodeList 一定是动态的」是错误印象：`querySelectorAll()` 返回的就是静态快照，改 DOM 后它不会变。
- 动态集合的每一次 `length` / 下标访问都可能重新查询，所以循环里要先缓存。

更稳妥的做法是：如果集合需要被「边遍历边修改」，先用 `Array.prototype.slice.call(divs, 0)` 复制成静态数组再操作。

## 九、典型示例：实现一个简单的元素插入/移动/删除工具

```js
// 目标：在指定容器中「把某个子元素移到最前」「删除某个子元素」「深拷贝后追加」
var container = document.getElementById("list");

// 1. 移动：appendChild 传入已有节点即为移动
function moveToFront(node) {
  container.insertBefore(node, container.firstChild);
}

// 2. 删除：必须通过父节点调用
function remove(node) {
  if (node.parentNode) {
    node.parentNode.removeChild(node);
  }
}

// 3. 深拷贝并追加（注意先移除事件处理程序，避免 IE 的复制 bug）
function duplicate(node) {
  var clone = node.cloneNode(true);
  container.appendChild(clone);
  return clone;
}

var first = container.firstElementChild;  // 用元素版属性避开空白文本节点
moveToFront(first);
console.log(container.firstElementChild === first);  // true
```

**输出说明**：控制台打印 `true`，说明原先的第一个子元素已被移到列表最前。`remove` 与 `duplicate` 可用于后续操作。

## 十、常见问题与注意事项

1. **`childNodes` 包含空白文本节点**：跨浏览器结果不一致（IE8- 不为空白建节点），遍历时应判断 `nodeType === 1` 或改用 `children` / `firstElementChild`。
2. **NodeList 是动态的**：缓存 `length`、避免在遍历时增删元素，必要时先转成数组。
3. **`appendChild` 会移动而非复制**：传入已存在于文档的节点相当于移动；需要复制应使用 `cloneNode()`。
4. **`cloneNode` 不复制事件**：它只复制特性与（深复制时的）子节点。事件应重新绑定。
5. **`innerHTML` 插入的 `<script>` 不会执行**；且直接拼接不受信任的字符串会造成 XSS。
6. **`document.write` 在页面加载完成后会清空文档**，谨慎使用。
7. **`getAttribute` 与属性不可混用**：布尔特性、`value` 等属性与特性的值可能不同。
8. **频繁操作 DOM 很慢**：合并多次插入为一次（DocumentFragment），减少查询次数（缓存引用），必要时先脱离文档树再改。
9. **跨文档的节点不能混用**：节点属于 `ownerDocument`，从其他文档拿来的节点必须先 `document.importNode()` / `adoptNode()`。
10. **版本差异**：本篇涉及的 IE8 及更早版本的怪癖（NodeList 不可 slice、不为空白建节点、Node 常量不可访问、`cloneNode` 复制事件）都属于历史遗留；现代环境可直接使用标准 API，但向下兼容时仍需按目标浏览器实测。

## 十一、小结

- DOM 把文档表示成节点树，12 种节点类型都继承自 Node；最常用的是元素节点与文本节点。
- 节点关系靠 `childNodes`、`parentNode`、`previousSibling`/`nextSibling`、`firstChild`/`lastChild`、`ownerDocument` 描述；集合是动态的。
- 修改结构靠四个方法：`appendChild()`、`insertBefore()`、`replaceChild()`、`removeChild()`；辅助方法有 `cloneNode()`、`normalize()`。
- `document` 是入口：取文档元素、查元素（`getElementById` / `getElementsByTagName` / `getElementsByName`）、读页面信息、创建节点。
- `Element` 负责特性（`getAttribute` / `setAttribute` / `removeAttribute` / `attributes`）与标签名；`Text`、`Comment`、`DocumentFragment`、`Attr` 各有专用场景。
- 性能与正确性并重：缓存 NodeList、使用 DocumentFragment 批量插入、警惕空白节点与动态集合，是写好 DOM 代码的三条基本功。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
- [javascript-e4xa](javascript-e4xa.md)
