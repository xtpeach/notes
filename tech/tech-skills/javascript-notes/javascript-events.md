---
title: JavaScript<事件>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<事件>

> **一句话**：事件是浏览器把「用户做了什么」通知给 JavaScript 的机制；搞懂「事件流三阶段 + 事件对象 + 事件委托」这三件事，剩下的都只是查文档。

JavaScript 与 HTML 之间的交互是通过事件实现的。事件，就是文档或浏览器窗口中发生的一些特定的交互瞬间。可以使用侦听器（或处理程序）来预定事件，以便事件发生时执行相应的代码。这种在传统软件工程中被称为观察员的模型，支持页面的行为（JavaScript 代码）与页面的外观（HTML 与 CSS 代码）之间的松散耦合。

事件最早是在 IE3 和 Netscape Navigator 2 中出现的，当时是作为分担服务器运算负载的一种手段。在 IE4 和 Navigator 4 发布时，这两种浏览器都提供了相似但不相同的 API，这些 API 并存经过了好几个主要版本。DOM 2 级规范开始尝试以一种符合逻辑的方式来标准化 DOM 事件。IE9、Firefox、Opera、Safari 和 Chrome 全都已经实现了“DOM 2 级事件”模块的核心部分。IE8 是最后一个仍然使用其专有事件系统的主要浏览器。

浏览器的事件系统相对比较复杂。尽管所有主要浏览器已经实现了“DOM 2 级事件”，但这个规范本身并没有涵盖所有事件类型。浏览器对象模型（BOM）也支持一些事件，这些事件与文档对象模型（DOM）事件之间的关系并不十分清晰，因为 BOM 事件长期没有规范可以遵循（HTML5 后来给出了详细的说明）。随着 DOM 3 级的出现，增强后的 DOM 事件 API 变得更加繁琐。使用事件有时相对简单，有时则非常复杂，难易程度会因你的需求而不同。不过，有关事件的一些核心概念是一定要理解的。

## 一、事件流

当浏览器发展到第四代时（IE4 及 Netscape Communicator 4），浏览器开发团队遇到了一个很有意思的问题：页面的哪一部分会拥有某个特定的事件？要明白这个问题问的是什么，可以想象画在一张纸上的一组同心圆。如果你把手指放在圆心上，那么你的手指指向的不是一个圆，而是纸上的所有圆。两家公司的浏览器开发团队在看浏览器事件方面还是一致的：如果你单击了某个按钮，他们都认为单击使事件不仅仅发生在按钮上。换句话说，在单击按钮的同时，你也单击了按钮的容器元素，甚至也单击了整个页面。

事件流描述的是从页面中接收事件的顺序。但有意思的是，IE 和 Netscape 开发团队竟然提出了差不多是完全相反的事件流的概念。IE 的事件流是事件冒泡流，而 Netscape Communicator 的事件流是事件捕获流。

```text
把页面想象成一组同心圆（DOM 树就是嵌套的同心圆）

            ┌──────────────────────── document ────────────────────────┐
            │  ┌──────────────────── <html> ────────────────────────┐  │
            │  │  ┌───────────────── <body> ────────────────────┐  │  │
            │  │  │  ┌─────────── <div> ──────────┐            │  │  │
            │  │  │  │        ● 手指（单击）       │            │  │  │
            │  │  │  └────────────────────────────┘            │  │  │
            │  │  └────────────────────────────────────────────┘  │  │
            │  └──────────────────────────────────────────────────┘  │
            └────────────────────────────────────────────────────────┘

你点的是最内层的圆，但你同时也「点中」了它外面的每一层圆。
问题只是：这四层谁先收到通知？ → 冒泡：由内向外；捕获：由外向内。
```

图解说明：

- 「事件流」讨论的不是事件发生在哪个元素上（那是确定的，最内层），而是**通知的传递顺序**。
- 同心圆模型解释了为什么祖先元素也能收到 click：目标元素被包在祖先的「圆」里。
- 冒泡与捕获的分歧只在方向，两者最终都要经过目标元素本身。

### 1.1 事件冒泡

IE 的事件流叫做事件冒泡（event bubbling），即事件开始时由最具体的元素（文档中嵌套层次最深的那个节点）接收，然后逐级向上传播到较为不具体的节点（文档）。以下面的 HTML 页面为例：

```html
<!DOCTYPE html>
<html>
<head>
  <title>Event Bubbling Example</title>
</head>
<body>
  <div id="myDiv">Click Me</div>
</body>
</html>
```

如果你单击了页面中的 `<div>` 元素，那么这个 click 事件会按照如下顺序传播：

1. `<div>`
2. `<body>`
3. `<html>`
4. `document`

也就是说，click 事件首先在 `<div>` 元素上发生，而这个元素就是我们单击的元素。然后，click 事件沿 DOM 树向上传播，在每一级节点上都会发生，直至传播到 document 对象。

所有现代浏览器都支持事件冒泡，但在具体实现上还是有一些差别。IE5.5 及更早版本中的事件冒泡会跳过 `<html>` 元素（从 `<body>` 直接跳到 document）。IE9、Firefox、Chrome 和 Safari 则将事件一直冒泡到 window 对象。

### 1.2 事件捕获

Netscape Communicator 团队提出的另一种事件流叫做事件捕获（event capturing）。事件捕获的思想是不太具体的节点应该更早接收到事件，而最具体的节点应该最后接收到事件。事件捕获的用意在于在事件到达预定目标之前捕获它。如果仍以前面的 HTML 页面作为演示事件捕获的例子，那么单击 `<div>` 元素就会以下列顺序触发 click 事件：

1. `document`
2. `<html>`
3. `<body>`
4. `<div>`

在事件捕获过程中，document 对象首先接收到 click 事件，然后事件沿 DOM 树依次向下，一直传播到事件的实际目标，即 `<div>` 元素。

虽然事件捕获是 Netscape Communicator 唯一支持的事件流模型，但 IE9、Safari、Chrome、Opera 和 Firefox 目前也都支持这种事件流模型。尽管“DOM 2 级事件”规范要求事件应该从 document 对象开始传播，但这些浏览器都是从 window 对象开始捕获事件的。

由于老版本的浏览器不支持，因此很少有人使用事件捕获。建议放心使用事件冒泡，在有特殊需要时再使用事件捕获。

```mermaid
flowchart LR
    subgraph 冒泡["事件冒泡（IE）由内向外"]
        B1["&lt;div&gt; 目标"] --> B2["&lt;body&gt;"] --> B3["&lt;html&gt;"] --> B4[document] --> B5[window]
    end
    subgraph 捕获["事件捕获（Netscape）由外向内"]
        C1[window] --> C2[document] --> C3["&lt;html&gt;"] --> C4["&lt;body&gt;"] --> C5["&lt;div&gt; 目标"]
    end
```

图解说明：

- 两条链路的方向完全相反，但**经过的节点集合是同一批**，只是顺序颠倒。
- 冒泡是「事后通知祖先」，祖先能对已经发生的交互做出反应；捕获是「事先拦截」，常用于在事件到达目标之前做统一预处理。
- 实际开发中绝大多数监听器都注册在冒泡阶段，因为捕获阶段的兼容性历史包袱更重。

### 1.3 DOM 事件流

“DOM 2 级事件”规定的事件流包括三个阶段：事件捕获阶段、处于目标阶段和事件冒泡阶段。首先发生的是事件捕获，为截获事件提供了机会。然后是实际的目标接收到事件。最后一个阶段是冒泡阶段，可以在这个阶段对事件作出响应。以前面简单的 HTML 页面为例，单击 `<div>` 元素会按照如下顺序触发事件：

```text
window → document → <html> → <body>   （捕获阶段，eventPhase = 1）
                        → <div>       （处于目标阶段，eventPhase = 2）
        → <body> → <html> → document  （冒泡阶段，eventPhase = 3）
```

```mermaid
flowchart TD
    S["用户单击 &lt;div&gt;"] --> P1["① 捕获阶段 eventPhase = 1<br/>window → document → html → body"]
    P1 --> P2["② 处于目标阶段 eventPhase = 2<br/>&lt;div&gt;（目标上的处理程序在此运行）"]
    P2 --> P3["③ 冒泡阶段 eventPhase = 3<br/>body → html → document → window"]
    P1 -.->|注册时 capture = true| H1["捕获监听器被调用"]
    P2 -.->|目标元素自身| H2["目标监听器被调用<br/>this = currentTarget = target"]
    P3 -.->|注册时 capture = false| H3["冒泡监听器被调用"]
    P3 --> E["事件流结束，event 对象销毁"]
```

图解说明：

- 三个阶段是**同一次事件传播的三个连续步骤**，不是三个不同的事件。
- 捕获阶段的监听器只有把 `addEventListener()` 的第三个参数设为 `true` 才会被调用；默认的 `false` 对应冒泡阶段。
- `eventPhase` 在目标阶段恒为 2，即使处理程序是按冒泡方式注册的，这是最容易误判的一点。

在 DOM 事件流中，实际的目标（`<div>` 元素）在捕获阶段不会接收到事件。这意味着在捕获阶段，事件从 document 到 `<html>` 再到 `<body>` 后就停止了。下一个阶段是“处于目标”阶段，于是事件在 `<div>` 上发生，并在事件处理中被看成冒泡阶段的一部分。然后，冒泡阶段发生，事件又传播回文档。

多数支持 DOM 事件流的浏览器都实现了一种特定的行为；即使“DOM 2 级事件”规范明确要求捕获阶段不会涉及事件目标，但 IE9、Safari、Chrome、Firefox 和 Opera 9.5 及更高版本都会在捕获阶段触发事件对象上的事件。结果，就是有两个机会在目标对象上面操作事件。

> **注意**：IE9、Opera、Firefox、Chrome 和 Safari 都支持 DOM 事件流；IE8 及更早版本不支持 DOM 事件流。

## 二、事件处理程序

事件就是用户或浏览器自身执行的某种动作。诸如 click、load 和 mouseover，都是事件的名字。而响应某个事件的函数就叫做事件处理程序（或事件侦听器）。事件处理程序的名字以“on”开头，因此 click 事件的事件处理程序就是 onclick，load 事件的事件处理程序就是 onload。为事件指定处理程序的方式有好几种。

```mermaid
flowchart TD
    A["要给元素绑定事件"] --> B{"需要支持 IE8 及更早?"}
    B -->|是| C{"element.addEventListener 存在?"}
    C -->|是| D["DOM 2 级：addEventListener(type, fn, false)"]
    C -->|否| E{"element.attachEvent 存在?"}
    E -->|是| F["IE：attachEvent('on' + type, fn)<br/>注意 this === window"]
    E -->|否| G["DOM 0 级：element['on' + type] = fn<br/>同一事件只能有一个处理程序"]
    B -->|否| D
    D --> H["现代推荐写法<br/>可注册多个处理程序、可精确移除"]
```

图解说明：

- 这张图就是本节 `EventUtil` 的能力检测骨架：先问有没有 `addEventListener`，再退到 `attachEvent`，最后退到 DOM 0 级。
- 三种方式在 `this` 指向、可注册数量、可移除性上都有差别，跨浏览器封装的意义就是把这些差别关进一个函数里。
- 现代项目基本只会走到 `addEventListener` 这一条分支，但理解退化路径有助于看懂老代码。

### 2.1 HTML 事件处理程序

某个元素支持的每种事件，都可以使用一个与相应事件处理程序同名的 HTML 特性来指定。这个特性的值应该是能够执行的 JavaScript 代码。例如，要在按钮被单击时执行一些 JavaScript，可以像下面这样编写代码：

```html
<input type="button" value="Click Me" onclick="alert('Clicked')" />
```

当单击这个按钮时，就会显示一个警告框。这个操作是通过指定 onclick 特性并将一些 JavaScript 代码作为它的值来定义的。由于这个值是 JavaScript，因此不能在其中使用未经转义的 HTML 语法字符，例如和号（`&`）、双引号（`"`）、小于号（`<`）或大于号（`>`）。为了避免使用 HTML 实体，这里使用了单引号。如果想使用双引号，那么就要将代码改写成如下所示：

```html
<input type="button" value="Click Me" onclick="alert(&quot;Clicked&quot;)" />
```

在 HTML 中定义的事件处理程序可以包含要执行的具体动作，也可以调用在页面其他地方定义的脚本，如下面的例子所示：

```html
<script type="text/javascript">
  function showMessage() {
    alert("Hello world!");
  }
</script>
<input type="button" value="Click Me" onclick="showMessage()" />
```

在这个例子中，单击按钮就会调用 `showMessage()` 函数。这个函数是在一个独立的 `<script>` 元素中定义的，当然也可以被包含在一个外部文件中。事件处理程序中的代码在执行时，有权访问全局作用域中的任何代码。

这样指定事件处理程序具有一些独到之处。首先，这样会创建一个封装着元素属性值的函数。这个函数中有一个局部变量 `event`，也就是事件对象：

```html
<input type="button" value="Click Me" onclick="alert(event.type)" />
```

通过 `event` 变量，可以直接访问事件对象，你不用自己定义它，也不用从函数的参数列表中读取。在这个函数内部，`this` 值等于事件的目标元素，例如：

```html
<!-- 输出 "Click Me" -->
<input type="button" value="Click Me" onclick="alert(this.value)" />
```

关于这个动态创建的函数，另一个有意思的地方是它扩展作用域的方式。在这个函数内部，可以像访问局部变量一样访问 document 及该元素本身的成员。这个函数使用 `with` 像下面这样扩展作用域（示意代码，实际由浏览器自动生成）：

```javascript
// 元素属性值
function () {
  with (this) {          // 元素自身
    with (document) {    // document
      // 这里才是特性里的代码
    }
  }
}
```

如此一来，事件处理程序要访问自己的属性就简单得多了。下面这行代码与前面的例子效果相同：

```html
<!-- 输出 "Click Me" -->
<input type="button" value="Click Me" onclick="alert(value)" />
```

如果当前元素是一个表单输入元素，则作用域中还会包含访问表单元素（父元素）的入口，这个函数就变成了如下所示：

```javascript
// 元素属性值
function () {
  with (this.form) {     // 表单元素
    with (this) {        // 元素自身
      with (document) {  // document
        // 这里才是特性里的代码
      }
    }
  }
}
```

实际上，这样扩展作用域的方式，无非就是想让事件处理程序无需引用表单元素就能访问其他表单字段。例如：

```html
<form method="post">
  <input type="text" name="username" value="" />
  <input type="button" value="Echo Username" onclick="alert(username.value)" />
</form>
```

在这个例子中，单击按钮会显示文本框中的文本。值得注意的是，这里直接引用了 `username` 元素。

不过，在 HTML 中指定事件处理程序有两个缺点。首先，存在一个**时差问题**。因为用户可能会在 HTML 元素一出现在页面上就触发相应的事件，但当时的事件处理程序有可能尚不具备执行条件。以前面的例子来说明，假设 `showMessage()` 函数是在按钮下方、页面的最底部定义的。如果用户在页面解析到 `showMessage()` 函数之前就单击了按钮，就会引发错误。为此，很多 HTML 事件处理程序都会被封装在一个 `try-catch` 块中，以便错误不会浮出水面，如下面的例子所示：

```html
<input type="button" value="Click Me" onclick="try{showMessage();} catch(ex){}" />
```

这样，如果在 `showMessage()` 函数有定义之前单击了按钮，用户将不会看到 JavaScript 错误，因为在浏览器有机会处理错误之前，错误就被捕获了。

另一个缺点是，这样扩展事件处理程序的作用域链在不同浏览器中会导致不同结果。不同 JavaScript 引擎遵循的标识符解析规则略有差异，很可能会在访问非限定对象成员时出错。

通过 HTML 指定事件处理程序的最后一个缺点是 **HTML 与 JavaScript 代码紧密耦合**。如果要更换事件处理程序，就要改动两个地方：HTML 代码和 JavaScript 代码。而这正是许多开发人员摒弃 HTML 事件处理程序，转而使用 JavaScript 指定事件处理程序的原因所在。

### 2.2 DOM 0 级事件处理程序

通过 JavaScript 指定事件处理程序的传统方式，就是将一个函数赋值给一个事件处理程序属性。这种为事件处理程序赋值的方法是在第四代 Web 浏览器中出现的，而且至今仍然为所有浏览器所支持。原因一是简单，二是具有跨浏览器的优势。要使用 JavaScript 指定事件处理程序，首先必须取得一个要操作的对象的引用。

每个元素（包括 window 和 document）都有自己的事件处理程序属性，这些属性通常全部小写，例如 `onclick`。将这种属性的值设置为一个函数，就可以指定事件处理程序，如下所示：

```javascript
var btn = document.getElementById("myBtn");
btn.onclick = function () {
  alert("Clicked");
};
```

在此，我们通过文档对象取得了一个按钮的引用，然后为它指定了 onclick 事件处理程序。但要注意，在这些代码运行以前不会指定事件处理程序，因此如果这些代码在页面中位于按钮后面，就有可能在一段时间内怎么单击都没有反应。

使用 DOM 0 级方法指定的事件处理程序被认为是元素的方法。因此，这时候的事件处理程序是在元素的作用域中运行；换句话说，程序中的 `this` 引用当前元素。例子：

```javascript
var btn = document.getElementById("myBtn");
btn.onclick = function () {
  alert(this.id);   // "myBtn"
};
```

单击按钮显示的是元素的 ID，这个 ID 是通过 `this.id` 取得的。不仅仅是 ID，实际上可以在事件处理程序中通过 `this` 访问元素的任何属性和方法。以这种方式添加的事件处理程序在事件流冒泡阶段被处理。

也可以删除通过 DOM 0 级方法指定的事件处理程序，只要像下面这样将事件处理程序属性的值设置为 `null` 即可：

```javascript
btn.onclick = null;   // 删除事件处理程序
```

将事件处理程序设置为 `null` 之后，再单击按钮将不会有任何动作发生。

> **注意**：如果你使用 HTML 指定事件处理程序，那么 `onclick` 属性的值就是一个包含着在同名 HTML 特性中指定的代码的函数。而将相应的属性设置为 `null`，也可以删除以这种方式指定的事件处理程序。

DOM 0 级的另一个限制是：**同一个元素、同一种事件只能有一个处理程序**，后赋的值会覆盖先赋的值。

### 2.3 DOM 2 级事件处理程序

“DOM 2 级事件”定义了两个方法，用于处理指定和删除事件处理程序的操作：`addEventListener()` 和 `removeEventListener()`。所有 DOM 节点中都包含这两个方法，并且它们都接受 3 个参数：要处理的事件名、作为事件处理程序的函数和一个布尔值。最后这个布尔值参数如果是 `true`，表示在捕获阶段调用事件处理程序；如果是 `false`，表示在冒泡阶段调用事件处理程序。

要在按钮上为 click 事件添加事件处理程序，可以使用下列代码：

```javascript
var btn = document.getElementById("myBtn");
btn.addEventListener("click", function () {
  alert(this.id);
}, false);
```

上面的代码为一个按钮添加了 onclick 事件处理程序，而且该事件会在冒泡阶段触发（因为最后一个参数是 `false`）。与 DOM 0 级方法一样，这里添加的事件处理程序也是在其依附的元素的作用域中运行。使用 DOM 2 级方法添加事件处理程序的主要好处是可以添加多个事件处理程序。来看下面的例子：

```javascript
var btn = document.getElementById("myBtn");

btn.addEventListener("click", function () {
  alert(this.id);
}, false);

btn.addEventListener("click", function () {
  alert("Hello world!");
}, false);
```

这里为按钮添加了两个事件处理程序。这两个事件处理程序会按照添加它们的顺序触发，因此首先会显示元素的 ID，其次会显示 "Hello world!" 消息。

通过 `addEventListener()` 添加的事件处理程序只能使用 `removeEventListener()` 来移除；移除时传入的参数与添加处理程序时使用的参数相同。这也意味着通过 `addEventListener()` 添加的匿名函数将无法移除，如下面的例子所示：

```javascript
var btn = document.getElementById("myBtn");

btn.addEventListener("click", function () {
  alert(this.id);
}, false);

// 这里省略了其他代码

btn.removeEventListener("click", function () {   // 没有用！
  alert(this.id);
}, false);
```

在这个例子中，我们使用 `addEventListener()` 添加了一个事件处理程序。虽然调用 `removeEventListener()` 时看似使用了相同的参数，但实际上，第二个参数与传入 `addEventListener()` 中的那一个是完全不同的函数。而传入 `removeEventListener()` 中的事件处理程序函数必须与传入 `addEventListener()` 中的相同，如下面的例子所示：

```javascript
var btn = document.getElementById("myBtn");

var handler = function () {
  alert(this.id);
};

btn.addEventListener("click", handler, false);

// 这里省略了其他代码

btn.removeEventListener("click", handler, false);   // 有效！
```

重写后的这个例子没有问题，是因为在 `addEventListener()` 和 `removeEventListener()` 中使用了相同的函数。

大多数情况下，都是将事件处理程序添加到事件流的冒泡阶段，这样可以最大限度地兼容各种浏览器。最好只在需要在事件到达目标之前截获它的时候将事件处理程序添加到捕获阶段。如果不是特别需要，我们不建议在事件捕获阶段注册事件处理程序。

> **注意**：IE9、Firefox、Safari、Chrome 和 Opera 支持 DOM 2 级事件处理程序。

现代浏览器中 `addEventListener()` 的第三个参数也可以是一个选项对象（`{ capture, once, passive, signal }`），这是后续规范扩展的内容，以具体版本为准。

### 2.4 IE 事件处理程序

IE 实现了与 DOM 中类似的两个方法：`attachEvent()` 和 `detachEvent()`。这两个方法接受相同的两个参数：事件处理程序名称与事件处理程序函数。由于 IE8 及更早版本只支持事件冒泡，所以通过 `attachEvent()` 添加的事件处理程序都会被添加到冒泡阶段。

要使用 `attachEvent()` 为按钮添加一个事件处理程序，可以使用以下代码：

```javascript
var btn = document.getElementById("myBtn");
btn.attachEvent("onclick", function () {
  alert("Clicked");
});
```

注意，`attachEvent()` 的第一个参数是 `"onclick"`，而非 DOM 的 `addEventListener()` 方法中的 `"click"`。

在 IE 中使用 `attachEvent()` 与使用 DOM 0 级方法的主要区别在于事件处理程序的作用域。在使用 DOM 0 级方法的情况下，事件处理程序会在其所属元素的作用域内运行；在使用 `attachEvent()` 方法的情况下，事件处理程序会在全局作用域中运行，因此 `this` 等于 `window`。来看下面的例子：

```javascript
var btn = document.getElementById("myBtn");
btn.attachEvent("onclick", function () {
  alert(this === window);   // true
});
```

在编写跨浏览器的代码时，牢记这一区别非常重要。

与 `addEventListener()` 类似，`attachEvent()` 方法也可以用来为一个元素添加多个事件处理程序。来看下面的例子：

```javascript
var btn = document.getElementById("myBtn");

btn.attachEvent("onclick", function () {
  alert("Clicked");
});

btn.attachEvent("onclick", function () {
  alert("Hello world!");
});
```

这里调用了两次 `attachEvent()`，为同一个按钮添加了两个不同的事件处理程序。不过，与 DOM 方法不同的是，这些事件处理程序不是以添加它们的顺序执行，而是以相反的顺序被触发。单击这个例子中的按钮，首先看到的是 "Hello world!"，然后才是 "Clicked"。

使用 `attachEvent()` 添加的事件可以通过 `detachEvent()` 来移除，条件是必须提供相同的参数。与 DOM 方法一样，这也意味着添加的匿名函数将不能被移除。不过，只要能够将对相同函数的引用传给 `detachEvent()`，就可以移除相应的事件处理程序。例如：

```javascript
var btn = document.getElementById("myBtn");

var handler = function () {
  alert("Clicked");
};

btn.attachEvent("onclick", handler);

// 这里省略了其他代码

btn.detachEvent("onclick", handler);
```

这个例子将保存在变量 `handler` 中的函数作为事件处理程序。因此，后面的 `detachEvent()` 可以使用相同的函数来移除事件处理程序。

> **注意**：支持 IE 事件处理程序的浏览器有 IE 和 Opera。

### 2.5 跨浏览器的事件处理程序

为了以跨浏览器的方式处理事件，不少开发人员会使用能够隔离浏览器差异的 JavaScript 库，还有一些开发人员会自己开发最合适的事件处理的方法。自己编写代码其实也不难，只要恰当地使用能力检测即可。要保证处理事件的代码能在大多数浏览器下一致地运行，只需关注冒泡阶段。

第一个要创建的方法是 `addHandler()`，它的职责是视情况分别使用 DOM 0 级方法、DOM 2 级方法或 IE 方法来添加事件。这个方法属于一个名叫 `EventUtil` 的对象，我们将使用这个对象来处理浏览器间的差异。`addHandler()` 方法接受 3 个参数：要操作的元素、事件名称和事件处理程序函数。

与 `addHandler()` 对应的方法是 `removeHandler()`，它也接受相同的参数。这个方法的职责是移除之前添加的事件处理程序——无论该事件处理程序是采取什么方式添加到元素中的，如果其他方法无效，默认采用 DOM 0 级方法。

`EventUtil` 的用法如下所示：

```javascript
var EventUtil = {
  addHandler: function (element, type, handler) {
    if (element.addEventListener) {
      element.addEventListener(type, handler, false);
    } else if (element.attachEvent) {
      element.attachEvent("on" + type, handler);
    } else {
      element["on" + type] = handler;
    }
  },

  removeHandler: function (element, type, handler) {
    if (element.removeEventListener) {
      element.removeEventListener(type, handler, false);
    } else if (element.detachEvent) {
      element.detachEvent("on" + type, handler);
    } else {
      element["on" + type] = null;
    }
  }
};
```

这两个方法首先都会检测传入的元素中是否存在 DOM 2 级方法。如果存在 DOM 2 级方法，则使用该方法：传入事件类型、事件处理程序函数和第三个参数 `false`（表示冒泡阶段）。如果存在的是 IE 的方法，则采用第二种方案。注意，为了在 IE8 及更早版本中运行，此时的事件类型必须加上 `"on"` 前缀。最后一种可能就是使用 DOM 0 级方法（在现代浏览器中，应该不会执行这里的代码）。此时，我们使用的是方括号语法来将属性名指定为事件处理程序，或者将属性设置为 `null`。

可以像下面这样使用 `EventUtil` 对象：

```javascript
var btn = document.getElementById("myBtn");

var handler = function () {
  alert("Clicked");
};

EventUtil.addHandler(btn, "click", handler);

// 这里省略了其他代码

EventUtil.removeHandler(btn, "click", handler);
```

`addHandler()` 和 `removeHandler()` 没有考虑到所有的浏览器问题，例如在 IE 中的作用域问题。不过，使用它们添加和移除事件处理程序还是足够了。此外还要注意，DOM 0 级对每个事件只支持一个事件处理程序。好在，只支持 DOM 0 级的浏览器已经没有那么多了，因此这对你而言应该不是什么问题。

> 在今天的工程实践中，`attachEvent()` / `detachEvent()` 只需作为历史知识了解；但**这种“用能力检测封装差异”的思路仍然是编写健壮代码的基本功**，只是现代版本要封装的对象变成了 `addEventListener()` 的选项参数、`PointerEvent`、`IntersectionObserver` 等新接口。

## 三、事件对象

在触发 DOM 上的某个事件时，会产生一个事件对象 `event`，这个对象中包含着所有与事件有关的信息。包括导致事件的元素、事件的类型以及其他与特定事件相关的信息。例如，鼠标操作导致的事件对象中，会包含鼠标位置的信息，而键盘操作导致的事件对象中，会包含与按下的键有关的信息。所有浏览器都支持 `event` 对象，但支持方式不同。

### 3.1 DOM 中的事件对象

兼容 DOM 的浏览器会将一个 `event` 对象传入到事件处理程序中。无论指定事件处理程序时使用什么方法（DOM 0 级或 DOM 2 级），都会传入 `event` 对象。来看下面的例子：

```javascript
var btn = document.getElementById("myBtn");

btn.onclick = function (event) {
  alert(event.type);   // "click"
};

btn.addEventListener("click", function (event) {
  alert(event.type);   // "click"
}, false);
```

这个例子中的两个事件处理程序都会弹出一个警告框，显示由 `event.type` 属性表示的事件类型。这个属性始终都会包含被触发的事件类型，例如 `"click"`（与传入 `addEventListener()` 和 `removeEventListener()` 中的事件类型一致）。

在通过 HTML 特性指定事件处理程序时，变量 `event` 中保存着 `event` 对象。请看下面的例子：

```html
<input type="button" value="Click Me" onclick="alert(event.type)" />
```

以这种方式提供 `event` 对象，可以让 HTML 特性事件处理程序与 JavaScript 函数执行相同的操作。

`event` 对象包含与创建它的特定事件有关的属性和方法。触发的事件类型不一样，可用的属性和方法也不一样。不过，所有事件都会有下表列出的成员：

| 属性/方法 | 类型 | 读/写 | 说明 |
| --- | --- | --- | --- |
| `bubbles` | Boolean | 只读 | 表明事件是否冒泡 |
| `cancelable` | Boolean | 只读 | 表明是否可以取消事件的默认行为 |
| `currentTarget` | Element | 只读 | 其事件处理程序当前正在处理事件的那个元素 |
| `defaultPrevented` | Boolean | 只读 | 为 `true` 表示已经调用了 `preventDefault()`（DOM 3 级事件中新增） |
| `detail` | Integer | 只读 | 与事件相关的细节信息 |
| `eventPhase` | Integer | 只读 | 调用事件处理程序的阶段：1 表示捕获阶段，2 表示“处于目标”，3 表示冒泡阶段 |
| `preventDefault()` | Function | 只读 | 取消事件的默认行为。如果 `cancelable` 是 `true`，则可以使用这个方法 |
| `stopImmediatePropagation()` | Function | 只读 | 取消事件的进一步捕获或冒泡，同时阻止任何事件处理程序被调用（DOM 3 级事件中新增） |
| `stopPropagation()` | Function | 只读 | 取消事件的进一步捕获或冒泡。如果 `bubbles` 为 `true`，则可以使用这个方法 |
| `target` | Element | 只读 | 事件的目标 |
| `trusted` | Boolean | 只读 | 为 `true` 表示事件是浏览器生成的。为 `false` 表示事件是由开发人员通过 JavaScript 创建的（DOM 3 级事件中新增） |
| `type` | String | 只读 | 被触发的事件的类型 |
| `view` | AbstractView | 只读 | 与事件关联的抽象视图。等同于发生事件的 window 对象 |

```text
事件对象里最常用的四组成员

  ┌─────────────────────────── event ───────────────────────────┐
  │  身份类： type（事件名）   bubbles（是否冒泡）                │
  │           cancelable（能否阻止默认行为）  trusted（是否浏览器产生）│
  │  位置类： target（事件的实际目标，只读，不随传播改变）       │
  │           currentTarget（当前正在处理事件的元素 == this）    │
  │           eventPhase（1 捕获 / 2 目标 / 3 冒泡）             │
  │  控制类： preventDefault()  阻止默认行为（需 cancelable）     │
  │           stopPropagation() 停止继续传播                    │
  │           stopImmediatePropagation() 连同节点上后续处理程序一起停 │
  │  视图类： view（= window）  detail（自定义事件携带的数据）    │
  └──────────────────────────────────────────────────────────────┘

  target 始终指向「被点中的那个元素」，currentTarget 随事件流动而变化：

     document.body.onclick = fn   （监听器注册在 body 上）
     用户点击 <button id="btn">
       target         ──▶ <button id="btn">   （谁被点中）
       currentTarget  ──▶ <body>              （谁在处理）
       this           ──▶ <body>              （与 currentTarget 恒等）
```

图解说明：

- 判断「谁被点了」永远用 `target`，判断「谁在处理」永远用 `currentTarget` / `this`，两者只有在监听器直接注册在目标上时才相等。
- `preventDefault()` 管的是**浏览器的默认动作**（跳转、提交、滚动），`stopPropagation()` 管的是**事件继续流动**，二者互不影响。
- `event` 对象只在处理程序执行期间存在，异步回调里必须先把需要的值取出来存进局部变量。

在事件处理程序内部，对象 `this` 始终等于 `currentTarget` 的值，而 `target` 则只包含事件的实际目标。如果直接将事件处理程序指定给了目标元素，则 `this`、`currentTarget` 和 `target` 包含相同的值。来看下面的例子：

```javascript
var btn = document.getElementById("myBtn");
btn.onclick = function (event) {
  alert(event.currentTarget === this);   // true
  alert(event.target === this);          // true
};
```

这个例子检测了 `currentTarget` 和 `target` 与 `this` 的值。由于 click 事件的目标是按钮，因此这三个值是相等的。如果事件处理程序存在于按钮的父节点中（例如 `document.body`），那么这些值是不相同的。再看下面的例子：

```javascript
document.body.onclick = function (event) {
  alert(event.currentTarget === document.body);              // true
  alert(this === document.body);                             // true
  alert(event.target === document.getElementById("myBtn"));  // true
};
```

当单击这个例子中的按钮时，`this` 和 `currentTarget` 都等于 `document.body`，因为事件处理程序是注册到这个元素上的。然而，`target` 元素却等于按钮元素，因为它是 click 事件真正的目标。由于按钮上并没有注册事件处理程序，结果 click 事件就冒泡到了 `document.body`，在那里事件才得到了处理。

在需要通过一个函数处理多个事件时，可以使用 `type` 属性。例如：

```javascript
var btn = document.getElementById("myBtn");

var handler = function (event) {
  switch (event.type) {
    case "click":
      alert("Clicked");
      break;
    case "mouseover":
      event.target.style.backgroundColor = "red";
      break;
    case "mouseout":
      event.target.style.backgroundColor = "";
      break;
  }
};

btn.onclick = handler;
btn.onmouseover = handler;
btn.onmouseout = handler;
```

这个例子定义了一个名为 `handler` 的函数，用于处理 3 种事件：click、mouseover 和 mouseout。当单击按钮时，会出现一个与前面例子中一样的警告框。当鼠标移动到按钮上面时，背景颜色应该会变成红色，而当鼠标移出按钮的范围时，背景颜色应该会恢复为默认值。这里通过检测 `event.type` 属性，让函数能够确定发生了什么事件，并执行相应的操作。

### 3.2 阻止默认行为与停止传播

要阻止特定事件的默认行为，可以使用 `preventDefault()` 方法。例如，链接的默认行为就是在被单击时会导航到其 `href` 特性指定的 URL。如果你想阻止链接导航这一默认行为，那么通过链接的 onclick 事件处理程序可以取消它，如下面的例子所示：

```javascript
var link = document.getElementById("myLink");
link.onclick = function (event) {
  event.preventDefault();
};
```

只有 `cancelable` 属性设置为 `true` 的事件，才可以使用 `preventDefault()` 来取消其默认行为。

另外，`stopPropagation()` 方法用于立即停止事件在 DOM 层次中的传播，即取消进一步的事件捕获或冒泡。例如，直接添加到一个按钮的事件处理程序可以调用 `stopPropagation()`，从而避免触发注册在 `document.body` 上面的事件处理程序，如下面的例子所示：

```javascript
var btn = document.getElementById("myBtn");

btn.onclick = function (event) {
  alert("Clicked");
  event.stopPropagation();
};

document.body.onclick = function (event) {
  alert("Body clicked");
};
```

对于这个例子而言，如果不调用 `stopPropagation()`，就会在单击按钮时出现两个警告框。可是，由于 click 事件根本不会传播到 `document.body`，因此就不会触发注册在这个元素上的 onclick 事件处理程序。

`stopPropagation()` 与 `stopImmediatePropagation()` 的区别在于：前者只阻止事件继续向下一个节点传播，**同一个节点上其余的处理程序仍然会执行**；后者则连同一节点上后续注册的处理程序也一并阻止。判断当前处理程序之后还有没有别的处理程序，可以借助 `event.cancelBubble`（旧式）与“是否在捕获阶段注册”等信息，但最可靠的做法是不要滥用这两个方法。

### 3.3 eventPhase

事件对象的 `eventPhase` 属性，可以用来确定事件当前正位于事件流的哪个阶段。如果是在捕获阶段调用的事件处理程序，那么 `eventPhase` 等于 1；如果事件处理程序处于目标对象上，则 `eventPhase` 等于 2；如果在冒泡阶段调用的事件处理程序，`eventPhase` 等于 3。这里要注意的是，尽管“处于目标”发生在冒泡阶段，但 `eventPhase` 仍然一直等于 2。来看下面的例子：

```javascript
var btn = document.getElementById("myBtn");

btn.onclick = function (event) {
  alert(event.eventPhase);   // 2
};

document.body.addEventListener("click", function (event) {
  alert(event.eventPhase);   // 1
}, true);

document.body.onclick = function (event) {
  alert(event.eventPhase);   // 3
};
```

当单击这个例子中的按钮时，首先执行的事件处理程序是在捕获阶段触发的添加到 `document.body` 中的那一个，结果会弹出一个警告框显示表示 `eventPhase` 的 1。接着，会触发在按钮上注册的事件处理程序，此时的 `eventPhase` 值为 2。最后一个被触发的事件处理程序，是在冒泡阶段执行的添加到 `document.body` 上的那一个，显示 `eventPhase` 的值为 3。而当 `eventPhase` 等于 2 时，`this`、`target` 和 `currentTarget` 始终都是相等的。

> **注意**：只有在事件处理程序执行期间，`event` 对象才会存在；一旦事件处理程序执行完成，`event` 对象就会被销毁。因此在处理程序里把 `event` 存到外部变量、或者在异步回调里读取 `event` 的属性时要格外小心，需要提前把需要的值取出来。

### 3.4 IE 中的事件对象

IE8 及更早版本的事件对象与 DOM 有明显差异，跨浏览器代码需要额外处理：

- 使用 DOM 0 级方法时，`event` 作为 `window.event` 存在，而不是作为参数传入。
- 使用 `attachEvent()` 时，`event` 既作为参数传入，也可通过 `window.event` 访问。
- `target` 对应 IE 的 `srcElement`。
- `preventDefault()` 对应 `returnValue = false`。
- `stopPropagation()` 对应 `cancelBubble = true`。
- `type` 属性在 IE 中与 DOM 相同。

把两种模型统一起来的典型写法：

```javascript
// 兼容 DOM 与 IE 的事件对象获取
function getEvent(event) {
  return event ? event : window.event;
}

function getTarget(event) {
  return event.target || event.srcElement;
}

function preventDefault(event) {
  if (event.preventDefault) {
    event.preventDefault();
  } else {
    event.returnValue = false;
  }
}

function stopPropagation(event) {
  if (event.stopPropagation) {
    event.stopPropagation();
  } else {
    event.cancelBubble = true;
  }
}
```

## 四、事件类型

“DOM 2 级事件”规范定义了一组标准事件类型，但浏览器还实现了大量规范之外的事件。下面按类别梳理最常用的部分。

```mermaid
mindmap
  root((事件类型))
    UI 事件
      load / unload
      resize / scroll 高频
      error / abort
    焦点事件
      focus / blur 不冒泡
      focusin / focusout 冒泡
    鼠标事件
      click / dblclick
      mousedown / mouseup
      mousemove 高频
      mouseover / mouseout
      mouseenter / mouseleave 不冒泡
      wheel
    键盘事件
      keydown
      keyup
      keypress 已废弃
    HTML5 事件
      DOMContentLoaded
      beforeunload
      hashchange
      pageshow / pagehide
      contextmenu
      readystatechange
    触摸与指针
      touchstart / touchmove / touchend
      pointerdown / pointermove / pointerup
    设备事件
      devicemotion
      deviceorientation
      orientationchange
    DOM 变动
      MutationObserver 替代
      Mutation Events 已废弃
```

图解说明：

- 记住一条主线即可：**UI → 焦点 → 鼠标 → 键盘 → HTML5 → 触摸/指针 → 设备 → DOM 变动**，本节正是按这个顺序展开。
- 标了「高频」「不冒泡」「已废弃」的三类最容易踩坑：高频事件要节流防抖，不冒泡事件不能委托，废弃事件要换新 API。
- 鼠标、触摸、指针三套模型有重叠，现代开发优先用 Pointer Events 统一处理。

### 4.1 UI 事件

UI 事件指的是那些不一定与用户操作直接相关的事件：

- `load`：页面或图像等资源完全加载完成后在 `window`（或图像元素）上触发。注意 `window.onload` 意味着图片、iframe 等资源也都加载完毕。
- `unload`：文档被卸载时触发，常用于清理（现代浏览器中更推荐用 `pagehide` 或 `visibilitychange`）。
- `abort`：用户停止加载过程时触发。
- `error`：脚本错误或资源加载失败时触发。
- `resize`：窗口大小变化时在 `window` 上触发，触发频率很高，回调里应避免重计算。
- `scroll`：滚动时触发，同样是高频事件。

### 4.2 焦点事件

- `focus`：元素获得焦点时触发，**不冒泡**。
- `blur`：元素失去焦点时触发，**不冒泡**。
- `focusin` / `focusout`：与上面两个对应，但**会冒泡**，因此可以委托到祖先元素上。

`focus` / `blur` 不冒泡是事件委托中的常见障碍，需要委托时应使用 `focusin` / `focusout`（以具体版本为准的支持情况需要确认）。

### 4.3 鼠标事件

- `click`：`mousedown` 与 `mouseup` 依次在同一元素上触发后才会触发 `click`。
- `dblclick`：双击。
- `mousedown` / `mouseup`：按下与释放。
- `mousemove`：鼠标移动，高频事件。
- `mouseover` / `mouseout`：移入与移出，会在父元素与子元素之间反复触发。
- `mouseenter` / `mouseleave`：移入与移出，**不冒泡**，且不会在进入子元素时重复触发，语义更干净。
- `wheel`：滚轮事件，提供 `deltaX` / `deltaY` / `deltaZ`。

鼠标事件对象上的坐标属性：

| 属性 | 含义 |
| --- | --- |
| `clientX` / `clientY` | 相对于**视口**（viewport）的坐标 |
| `pageX` / `pageY` | 相对于**页面**（含滚动距离）的坐标 |
| `screenX` / `screenY` | 相对于**屏幕**的坐标 |
| `offsetX` / `offsetY` | 相对于**事件目标元素**的坐标（具体实现以具体版本为准） |

其他常用属性：`button`（0 主键、1 中键、2 右键，具体取值在跨浏览器场景下有差异）、`shiftKey` / `ctrlKey` / `altKey` / `metaKey`（是否按住修饰键）、`relatedTarget`（`mouseover` / `mouseout` 中与之相关的另一个元素）。鼠标事件只有在属于同一事件的目标上才能触发 `click`，这是判断“是否为有效点击”的常见依据。

### 4.4 键盘事件

- `keydown`：按下任意键时触发，按住会重复触发。
- `keypress`：按下**字符键**时触发（已废弃，新代码不要再依赖）。
- `keyup`：释放键时触发。
- `textInput`（已废弃）：在文本被输入到可编辑区域前触发。

键盘事件对象上可以读取：`key`（字符值，如 `"a"`、`"Enter"`）、`code`（物理键位，如 `"KeyA"`、`"Enter"`）、`keyCode` / `charCode` / `which`（旧式数值编码，已不推荐在新代码中使用）、以及 `shiftKey` / `ctrlKey` / `altKey` / `metaKey`。

```javascript
document.addEventListener("keydown", function (event) {
  if (event.key === "Enter") {
    console.log("按下了回车");
  }
  if (event.ctrlKey && event.key.toLowerCase() === "s") {
    event.preventDefault();          // 阻止浏览器默认的“保存页面”
    console.log("自定义保存逻辑");
  }
});
```

`key` / `code` 是较新规范引入的属性，如果需要兼容非常老的浏览器，还得回退到 `keyCode`，具体取值表以具体版本为准。

### 4.5 变动事件

变动事件（Mutation Events）用于监听 DOM 变化：`DOMSubtreeModified`、`DOMNodeInserted`、`DOMNodeRemoved`、`DOMNodeInsertedIntoDocument`、`DOMNodeRemovedFromDocument`、`DOMAttrModified`、`DOMCharacterDataModified`。

**这类事件已经被废弃**：它们在执行时会阻塞页面、且与大范围 DOM 改动叠加时性能极差。现代替代方案是 `MutationObserver`：

```javascript
var observer = new MutationObserver(function (mutations) {
  mutations.forEach(function (record) {
    console.log("类型：" + record.type, "目标：", record.target);
  });
});

observer.observe(document.getElementById("list"), {
  childList: true,     // 监听子节点增删
  subtree: true,       // 包含后代节点
  attributes: true     // 监听属性变化
});

// 需要时调用 observer.disconnect() 停止观察
```

### 4.6 HTML5 事件

- `contextmenu`：右击或按下菜单键时触发，可用于自定义右键菜单（调用 `preventDefault()` 阻止默认菜单）。
- `beforeunload`：页面卸载前触发，可以通过设置 `event.returnValue` 提示用户确认离开。
- `DOMContentLoaded`：DOM 树构建完成后立即触发，**不需要等待图片等资源**，因此比 `load` 更早，是初始化脚本的理想时机。
- `readystatechange`：文档 `readyState` 变化时触发，状态包括 `loading`、`interactive`、`complete`。
- `pageshow` / `pagehide`：页面显示与隐藏时触发，`pageshow` 的 `event.persisted` 表示是否来自往返缓存（bfcache）。
- `hashchange`：URL 哈希变化时触发，`event.oldURL` / `event.newURL` 给出变化前后的地址。

```javascript
document.addEventListener("DOMContentLoaded", function () {
  console.log("DOM 已就绪，可以开始绑定事件了");
});
```

### 4.7 触摸事件

移动端浏览器实现了触摸事件：

- `touchstart`：手指接触屏幕。
- `touchmove`：手指在屏幕上移动。
- `touchend`：手指离开屏幕。
- `touchcancel`：系统中断触摸（例如弹出系统手势）。

触摸事件对象提供三个触摸列表：`touches`（当前屏幕上所有手指）、`targetTouches`（起始于当前元素的所有手指）、`changedTouches`（本次事件中发生变化的手指）。每个 `Touch` 对象包含 `clientX` / `clientY`、`pageX` / `pageY`、`screenX` / `screenY`、`identifier`、`target`。

```javascript
var el = document.getElementById("pad");

el.addEventListener("touchstart", function (event) {
  var touch = event.changedTouches[0];
  console.log("起点：", touch.clientX, touch.clientY);
}, { passive: true });

el.addEventListener("touchmove", function (event) {
  // 在需要阻止页面滚动时才调用 preventDefault()
  var touch = event.changedTouches[0];
  console.log("移动到：", touch.clientX, touch.clientY);
}, { passive: false });
```

现代开发中更推荐统一的 **Pointer Events**（`pointerdown` / `pointermove` / `pointerup` / `pointercancel`），它把鼠标、触摸、手写笔统一成一套模型，使用 `pointerType` 区分输入设备。

### 4.8 设备事件

部分设备提供了方向与运动事件，如 `orientationchange`、`devicemotion`（加速度）、`deviceorientation`（倾角）。这些事件依赖硬件支持，且出于隐私考虑在多数现代浏览器中需要安全上下文（HTTPS）与用户授权，具体能力以具体版本为准。

## 五、内存与性能

事件处理程序多了之后，会带来内存与性能两个层面的问题。

### 5.1 事件委托

事件委托（event delegation）利用事件冒泡：只在共同的祖先元素上注册一个处理程序，通过 `event.target` 判断实际目标，从而用**一个**处理程序覆盖**大量**子元素。

```html
<ul id="list">
  <li data-id="1">苹果</li>
  <li data-id="2">香蕉</li>
  <li data-id="3">橙子</li>
</ul>
```

```javascript
var list = document.getElementById("list");

list.addEventListener("click", function (event) {
  var item = event.target.closest("li");   // 向上找到真正的 li
  if (!item || !list.contains(item)) {
    return;                                 // 点在空白处
  }
  console.log("点击了：" + item.textContent + "，id=" + item.dataset.id);
});
```

```mermaid
sequenceDiagram
    participant U as 用户
    participant L as ul#list（唯一监听器）
    participant B as 浏览器
    Note over L: 只在 ul 上注册一个 click 处理程序
    U->>B: 单击某个 <li>
    B->>L: click 事件从 li 冒泡到 ul
    L->>L: event.target.closest("li") 找到真正的 li
    alt 命中 li
        L->>L: 读取 dataset.id 执行业务逻辑
    else 点在空白处
        L->>L: return，什么都不做
    end
    Note over U,B: 新插入的 <li> 无需重新绑定，天然生效
```

图解说明：

- 事件委托的本质是**把 N 个监听器换成 1 个**，代价是要在处理程序里多一次 `closest()` 判断。
- 处理程序里的 `event.target` 是被点中的元素（可能是 `li` 内部的 `span`），必须用 `closest()` 向上归一化，不能假设它就是 `li`。
- 因为监听器挂在不会被替换的祖先上，所以用 `innerHTML` 重绘子元素也不会产生「遗留监听器」导致的内存泄漏。

事件委托的三大好处：

1. **减少内存占用**：不需要给每个子元素单独注册处理程序。
2. **动态元素自动生效**：后插入的 `<li>` 无需重新绑定。
3. **代码集中**：所有同类交互集中在一处，便于维护。

局限：并非所有事件都冒泡（`focus`、`blur`、`mouseenter`、`mouseleave`、`load` 等不冒泡）；目标层级过深时需要 `closest()` 之类的向上查找；另外，在需要阻止默认行为或停止传播的场景中要格外小心，避免误伤。

### 5.2 移除不再使用的事件处理程序

遗留的事件处理程序是内存泄漏的常见来源，典型场景是 `innerHTML` 替换内容：

```javascript
var container = document.getElementById("container");
container.onclick = function () { console.log("old"); };

// 危险：被替换掉的旧子元素仍被处理程序引用，无法回收
container.innerHTML = "<button id='new'>新的按钮</button>";
```

正确做法是：**在移除元素之前先解除事件绑定**，或者改用事件委托（事件注册在不会被替换的祖先上）。

```javascript
// 方案一：先解绑再替换
container.removeEventListener("click", handler);
container.innerHTML = "<button id='new'>新的按钮</button>";

// 方案二：委托到不会被替换的容器上（推荐）
```

同样，单页应用中路由切换时应当清理掉组件内部注册的全局监听（`resize`、`scroll`、`keydown` 等），否则每次切换都会多出一份监听器。

### 5.3 高频事件的节流与防抖

`scroll`、`resize`、`mousemove`、`touchmove` 这类事件一秒内可以触发几十上百次，回调里做重计算或频繁改 DOM 会明显卡顿。两种基本应对手段：

```javascript
// 节流（throttle）：固定间隔内最多执行一次
function throttle(fn, wait) {
  var last = 0;
  return function () {
    var now = Date.now();
    if (now - last >= wait) {
      last = now;
      fn.apply(this, arguments);
    }
  };
}

// 防抖（debounce）：停止触发一段时间后才执行一次
function debounce(fn, wait) {
  var timer = null;
  return function () {
    var ctx = this, args = arguments;
    clearTimeout(timer);
    timer = setTimeout(function () {
      fn.apply(ctx, args);
    }, wait);
  };
}

window.addEventListener("resize", debounce(function () {
  console.log("窗口大小稳定后重新计算布局");
}, 200));
```

```text
原始高频触发（resize 每 16ms 一次）
  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓   停止
  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

节流 throttle（wait = 100ms）：固定间隔执行一次
  ↓                 ↓                 ↓
  1                 2                 3
  → 均匀地执行，首尾各丢一次；适合「持续更新」如滚动位置

防抖 debounce（wait = 100ms）：停止后 100ms 才执行一次
  ↓                                      ↓
  1（多次触发只算最后一次）
  → 只在稳定后执行一次；适合「算完再提交」如搜索框联想、resize 重排
```

图解说明：

- 判据：**「过程重要」用节流，「结果重要」用防抖**。滚动进度条要节流，搜索请求要防抖。
- 两种写法都必须在 `fn.apply(this, arguments)` 上保持上下文与参数，否则包装后 `this` 与事件对象会丢。
- 真实项目还要考虑 `leading` / `trailing`（首次是否立即执行、尾部是否补一次），需求不同取舍不同。

## 六、模拟事件

有时需要在不依赖用户操作的情况下触发事件，例如测试、自动化操作或自定义组件通信。

标准方式是 `document.createEvent()` + `dispatchEvent()`：

```javascript
var btn = document.getElementById("myBtn");

// 创建事件：类型字符串取决于事件家族，例如 "MouseEvents"、"Events"、"HTMLEvents"
var event = document.createEvent("MouseEvents");

// 用 initEvent(type, bubbles, cancelable) 初始化
event.initEvent("click", true, true);

// 触发事件
btn.dispatchEvent(event);   // btn 上注册的 click 处理程序会被调用
```

现代浏览器提供了更简洁的构造函数：

```javascript
// 现代写法：Event / MouseEvent / KeyboardEvent / CustomEvent
btn.dispatchEvent(new MouseEvent("click", { bubbles: true, cancelable: true }));

// 自定义事件并携带数据
var custom = new CustomEvent("item:selected", {
  bubbles: true,
  detail: { id: 1, name: "苹果" }
});
document.getElementById("list").dispatchEvent(custom);
```

```mermaid
sequenceDiagram
    participant P as 发布方（列表组件）
    participant D as document（事件总线）
    participant S1 as 订阅方 A（统计）
    participant S2 as 订阅方 B（埋点）
    P->>P: new CustomEvent("list:changed", { bubbles: true, detail })
    P->>D: dispatchEvent(event)
    D->>S1: 触发监听器，读取 event.detail.count
    D->>S2: 触发监听器，记录一次变更
    Note over P,S2: 发布方完全不知道有谁在监听，天然解耦
```

图解说明：

- 自定义事件是「观察者模型」在 DOM 上的现成实现：发布方只管 `dispatchEvent`，订阅方各自 `addEventListener`。
- `bubbles: true` 决定了事件能否沿 DOM 树向上传播到 `document`，跨组件通信时几乎总是要打开。
- 事件名建议带命名空间（如 `list:changed`），避免与浏览器原生事件或第三方库的事件重名。

自定义事件与 `event.detail` 是实现组件间松散通信的重要手段：发布方无需知道谁在监听，订阅方各自处理，天然符合“观察者模型”。

IE8 及更早版本使用 `document.createEventObject()` 与 `fireEvent()`，属于历史写法。

## 七、典型示例：综合运用

下面这个例子把事件委托、事件对象、默认行为阻止、键盘事件和自定义事件串在一起：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8" />
  <title>事件综合示例</title>
</head>
<body>
  <input id="keyword" type="text" placeholder="输入关键字后按回车添加" />
  <ul id="list"></ul>

  <script>
    var list = document.getElementById("list");
    var input = document.getElementById("keyword");

    // 1. 回车添加条目：键盘事件 + 阻止默认行为
    input.addEventListener("keydown", function (event) {
      if (event.key !== "Enter") return;

      var text = input.value.trim();
      if (text === "") return;

      var li = document.createElement("li");
      li.textContent = text;              // 用 textContent，避免 HTML 注入
      li.dataset.done = "false";
      list.appendChild(li);

      input.value = "";

      // 2. 通知外部：派发自定义事件
      list.dispatchEvent(new CustomEvent("list:changed", {
        bubbles: true,
        detail: { count: list.children.length }
      }));
    });

    // 3. 事件委托：整个列表只有一个 click 处理程序，新增的 li 自动生效
    list.addEventListener("click", function (event) {
      var item = event.target.closest("li");
      if (!item) return;

      var done = item.dataset.done === "true";
      item.dataset.done = String(!done);
      item.style.textDecoration = done ? "none" : "line-through";

      console.log("当前元素：", event.target.nodeName,
                  " | this：", this.id,
                  " | eventPhase：", event.eventPhase);
    });

    // 4. 监听自定义事件
    document.addEventListener("list:changed", function (event) {
      console.log("列表已变化，当前条目数：", event.detail.count);
    });
  </script>
</body>
</html>
```

输出说明：输入文字后按回车，列表新增一项并触发 `list:changed`，控制台打印当前条目数；单击任意一项会在“已完成/未完成”之间切换样式，控制台输出 `LI`、容器 id 与 `eventPhase` 值（点击 li 时为 2，因为处理程序注册在目标上）。所有 li 共用同一个处理程序，新增条目无需重新绑定。

## 八、常见问题与注意事项

1. **不要在 HTML 里写事件处理程序**。它把行为与结构耦合在一起，还存在加载时差与作用域差异问题，应改用 `addEventListener()`。
2. **`addEventListener()` 注册的匿名函数无法移除**。需要解绑时必须保存函数引用。
3. **`removeEventListener()` 的参数必须与添加时完全一致**，包括 `capture` 标志（以及选项对象中的相关字段）。
4. **`this` 取决于注册方式**。DOM 0 级与 `addEventListener()` 中 `this` 是元素；IE 的 `attachEvent()` 中 `this` 是 `window`。
5. **默认行为与传播是两件事**。`preventDefault()` 阻止默认行为，`stopPropagation()` 阻止传播，互不影响。
6. **`event` 对象只在处理程序执行期间有效**。异步回调里要先取出需要的值。
7. **事件委托不是万能的**。不冒泡的事件（`focus`、`blur`、`mouseenter`、`load`）无法委托，需要用 `focusin` / `focusout` 等替代或直接绑定。
8. **高频事件必须节流或防抖**，否则容易造成页面卡顿。
9. **移除元素前先解绑**，否则容易造成内存泄漏，尤其是用 `innerHTML` 批量替换内容时。
10. **捕获阶段很少使用**。除非确实需要在事件到达目标之前截获它，否则统一注册在冒泡阶段。
11. **不要滥用 `stopPropagation()`**。它会让依赖冒泡的第三方代码（包括埋点、弹层关闭逻辑）失效，通常用 `event.target` 判断更安全。
12. **变动事件已废弃**，监听 DOM 变化请用 `MutationObserver`。
13. **`keypress` 与 `keyCode` 已废弃**，新代码应使用 `key` / `code`。
14. **模拟事件要选对构造函数**。`new Event()` 不携带坐标等鼠标信息，需要坐标时应使用 `new MouseEvent()`。
15. **跨浏览器代码靠能力检测**。用 `if (element.addEventListener)` 而不是判断浏览器版本。

## 九、小结

- **事件是 JavaScript 与页面交互的基础**，它采用“观察者模型”，让行为（JS）与外观（HTML/CSS）保持松散耦合。
- **事件流**有冒泡与捕获两种模型，“DOM 2 级事件”把两者统一为捕获 → 处于目标 → 冒泡三个阶段，`eventPhase` 可以反映当前阶段。
- **指定事件处理程序有四种方式**：HTML 特性、DOM 0 级属性赋值、DOM 2 级 `addEventListener()`、IE 的 `attachEvent()`。现代开发应统一使用 `addEventListener()`，并通过能力检测封装差异。
- **事件对象**携带事件上下文：目标用 `target`，当前处理者用 `currentTarget`（与 `this` 相等），类型用 `type`，`preventDefault()` 取消默认行为，`stopPropagation()` / `stopImmediatePropagation()` 控制传播。
- **事件类型**涵盖 UI、焦点、鼠标、键盘、HTML5、触摸等几大类；不同类型可用的属性不同，版本敏感部分以具体版本为准。
- **性能与内存**是事件使用的核心工程问题：优先事件委托、及时解绑、对高频事件节流或防抖。
- 理解了“事件流 + 事件对象 + 事件类型”这三件事，剩下的就是查文档确认某个具体事件的细节。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
