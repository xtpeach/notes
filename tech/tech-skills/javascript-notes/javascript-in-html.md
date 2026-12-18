---
title: JavaScript<在 HTML 中使用 JavaScript>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<在 HTML 中使用 JavaScript>

> **一句话**：`<script>` 的核心问题只有一个——**脚本什么时候下载、什么时候执行、会不会挡住页面解析**；`defer` / `async` / `type="module"` 就是三种不同的答案。

只要一提到把 JavaScript 放到网页中，就不得不涉及 Web 的核心语言——HTML。在当初开发 JavaScript 的时候，Netscape 要解决的一个重要问题就是如何做到让 JavaScript 既能与 HTML 页面共存，又不影响那些页面在其他浏览器中的呈现效果。经过尝试、纠错和争论，最终的决定就是为 Web 增加统一的脚本支持。而 Web 诞生早期很多做法也保留了下来，并被正式纳入 HTML 规范当中。

## 背景：`<script>` 元素的由来

JavaScript 最初是为浏览器设计的脚本语言，它必须和 HTML 标记共存于同一个文档中。早期浏览器对脚本的支持并不统一，因此设计上必须保证两点：

1. **支持脚本的浏览器**能把脚本和标记区分开，正确解析并执行；
2. **不支持脚本的浏览器**不会因为看不懂 `<script>` 而把脚本源码直接渲染到页面上破坏布局。

为了让这两点同时成立，HTML 规范给 `<script>` 元素定义了专门的解析规则（内部内容按脚本而非标记解析），并配合 `<noscript>` 提供降级内容。早期为了让不支持脚本的浏览器隐藏代码，还出现过「用 HTML 注释包裹脚本」的写法——这些历史痕迹至今仍能在老代码中见到。

```text
为什么需要「特殊解析规则」+ <noscript>

  支持脚本的浏览器                     不支持脚本的浏览器
  ┌────────────────────────┐          ┌────────────────────────┐
  │ <script>               │          │ <script>               │
  │   function sayHi(){}   │  ───▶    │   function sayHi(){}   │
  │ </script>              │  解析    │ </script>              │
  └────────────────────────┘          └────────────────────────┘
     内容按脚本执行 ✓                     若无特殊规则，源码会被
                                         当成普通文本渲染出来 ✗
                                              │
                                              ▼
                                   需要 <noscript> 提供降级内容

  历史包袱：用 <!-- 注释包裹脚本，让老浏览器隐藏代码（今天已无必要）
```

图解说明：

- `<script>` 的内容必须按「脚本」而不是「标记」解析，这是它区别于普通元素的地方。
- 早期的注释包裹写法、`language` / `charset` 属性，都是围绕「兼容不支持脚本的浏览器」产生的历史痕迹。
- 现代代码只需关心两件事：脚本怎么加载（`src`）、什么时候执行（`defer` / `async` / `module`）。

## 一、`<script>` 元素

向 HTML 页面中插入 JavaScript 的主要方法，就是使用 `<script>` 元素。这个元素由 Netscape 创造并在 Netscape Navigator 2 中首先实现。后来，这个元素被加入到正式的 HTML 规范中。HTML 4.01 为 `<script>` 定义了下列 6 个属性。

| 属性 | 是否必需 | 含义与说明 |
| --- | --- | --- |
| `async` | 可选 | 表示应该立即下载脚本，但不应妨碍页面中的其他操作，比如下载其他资源或等待加载其他脚本。只对外部脚本文件有效。 |
| `charset` | 可选 | 表示通过 `src` 属性指定的代码的字符集。由于大多数浏览器会忽略它的值，因此这个属性很少有人用。 |
| `defer` | 可选 | 表示脚本可以延迟到文档完全被解析和显示之后再执行。只对外部脚本文件有效。IE7 及更早版本嵌入脚本也支持这个属性。 |
| `src` | 可选 | 表示包含要执行代码的外部文件。 |
| `type` | 可选 | 可以看成是 `language` 的替代属性；表示编写代码使用的脚本语言的内容类型（也称为 MIME 类型）。 |
| `language` | 已废弃 | 原来用于表示编写代码的脚本语言（如 JavaScript、JavaScript1.2 或 VBScript）。大多数浏览器会忽略这个属性，因此也没有必要再用了。 |

关于 `type` 的取值，补充说明：

- 虽然 `text/javascript` 和 `text/ecmascript` 都已经不被推荐使用，但人们一直依赖使用的还是 `text/javascript`。
- 服务器在传送 JavaScript 文件时使用的 MIME 类型通常是 `application/x-javascript`，但在 `type` 中设置这个值却可能导致脚本被忽略。
- 在非 IE 浏览器中还可以使用以下值：`application/javascript` 和 `application/ecmascript`。
- 考虑到约定俗成和最大限度的浏览器兼容性，目前 `type` 属性的值依旧还是 `text/javascript`。
- 不过，这个属性并不是必需的，如果没有指定这个属性，则其默认值仍然为 `text/javascript`。

> 版本提示：现代 HTML 规范中 `type` 还可以取 `module`（表示 ES 模块脚本），其行为与普通脚本有明显差异（见下文「模块脚本」小节）。`charset` 与 `language` 属于历史遗留属性，新代码不建议使用。**具体行为以具体版本为准。**

```mermaid
flowchart TD
    A["要引入一段 JavaScript"] --> B{"代码量小且只属于本页?"}
    B -->|是| C["内联 &lt;script&gt;...&lt;/script&gt;<br/>注意不能出现 &lt;/script&gt; 字面量"]
    B -->|否| D["外部文件 &lt;script src='x.js'&gt;<br/>可缓存、可复用、可测试"]
    D --> E{"需要按顺序执行 / 依赖 DOM?"}
    E -->|是| F["defer（推荐）<br/>解析完成后按书写顺序执行"]
    E -->|否| G{"是否独立无依赖?"}
    G -->|是| H["async<br/>下载完立即执行，顺序不保证"]
    G -->|否| I["普通同步脚本<br/>放 &lt;body&gt; 末尾"]
    D --> J{"使用 ES 模块?"}
    J -->|是| K["type='module'<br/>默认延迟、严格模式、独立作用域、CORS"]
```

图解说明：

- 内联脚本的判断标准是「是否只服务本页且代码很短」，否则外部文件在缓存与可维护性上全面占优。
- 需要顺序保证或要操作 DOM 时选 `defer`；互不依赖的统计/监控脚本选 `async`。
- ES 模块是「另一种脚本」，默认延迟执行、自动严格模式、有独立作用域，跨域还受 CORS 约束。

使用 `<script>` 元素的方式有两种：**直接在页面中嵌入 JavaScript 代码**，和**包含外部 JavaScript 文件**。

### 1.1 嵌入脚本

在使用 `<script>` 元素嵌入 JavaScript 代码时，只须为 `<script>` 指定 `type` 属性。然后，像下面这样把 JavaScript 代码直接放在元素内部即可：

```html
<script type="text/javascript">
    function sayHi(){
        alert("Hi!");
    }
</script>
```

包含在 `<script>` 元素内部的 JavaScript 代码将被从上至下一次解释。就拿前面这个例子来说，解释器会解释一个函数的定义，然后将该定义保存在自己的环境当中。在解释器对 `<script>` 元素内部的所有代码求值完毕以前，页面中的其余内容都不会被浏览器加载或显示。

在使用 `<script>` 嵌入 JavaScript 代码时，记住**不要在代码中的任何地方出现 `</script>` 字符串**。例如，浏览器在加载下面所示的代码时就会产生一个错误：

```html
<!-- 错误写法：字符串中的 </script> 会被当成结束标签 -->
<script type="text/javascript">
    function sayScript(){
        alert("</script>");
    }
</script>
```

因为按照解析嵌入式代码的规则，当浏览器遇到字符串 `</script>` 时，就会认为那是结束的 `</script>` 标签。而通过转义字符 `\` 可以解决这个问题：

```html
<!-- 正确写法：转义斜杠 -->
<script type="text/javascript">
    function sayScript(){
        alert("<\/script>");
    }
</script>
```

这样写代码浏览器可以接受，因而也不会导致错误了。`<\/script>` 与 `</script>` 在字符串中是完全等价的（`\/` 就是 `/`），只是不会触发 HTML 解析器的结束标签识别。

### 1.2 外部脚本

如果要通过 `<script>` 元素来包含外部 JavaScript 文件，那么 `src` 属性就是必需的。这个属性的值是一个指向外部 JavaScript 文件的链接，例如：

```html
<script type="text/javascript" src="example.js"></script>
```

在这个例子中，外部文件 `example.js` 将被加载到当前页面中。外部文件只须包含通常要放在开始的 `<script>` 和结束的 `</script>` 之间的那些 JavaScript 代码即可。与解析嵌入式 JavaScript 代码一样，在解析外部 JavaScript 文件（包括下载该文件）时，页面的处理也会暂时停止。

如果是在 XHTML 文档中，也可以省略前面示例代码中结束的 `</script>` 标签，例如：

```html
<script type="text/javascript" src="example.js" />
```

但是，**不能在 HTML 文档使用这种语法**。原因是这种语法不符合 HTML 规范，而且也得不到某些浏览器（尤其是 IE）的正确解析。

> **注意：** 按照惯例，外部 JavaScript 文件带有 `.js` 扩展名。但这个扩展名不是必需的，因为浏览器不会检查包含 JavaScript 的文件的扩展名。这样一来，使用 JSP、PHP 或其他服务器端语言动态生成 JavaScript 代码也就成为了可能。但是，服务器通常还是需要看扩展名决定为响应应用哪种 MIME 类型。如果不能使用 `.js` 扩展名，请确保服务器能返回正确的 MIME 类型。

需要注意的是，**带有 `src` 属性的 `<script>` 元素不应该在其 `<script>` 和 `</script>` 标签之间包含额外的 JavaScript 代码**。如果包含了嵌入的代码，则只会下载并执行外部脚本文件，嵌入的代码会被忽略：

```html
<script type="text/javascript" src="example.js">
    alert("这段代码永远不会被执行");   // 被忽略
</script>
```

另外，通过 `<script>` 元素的 `src` 属性还可以包含来自外部域的 JavaScript 文件。这一点既让 `<script>` 元素倍显强大，又让它备受争议。在这一点上，`<script>` 与 `<img>` 元素非常相似，即它的 `src` 属性可以指向当前 HTML 页面所在域之外的某个域中的完整 URL，例如：

```html
<script type="text/javascript" src="http://www.somewhere.com/afile.js"></script>
```

这样，位于外部域中的代码也会被加载和解析，就像这些代码位于加载它们的页面中一样。利用这一点可以在必要时通过不同的域来提供 JavaScript 文件。不过，在访问自己不能控制的服务器上的 JavaScript 文件时则要多家小心。如果不幸遇到了怀有恶意的程序员，那它们随时都可能替换该文件中的代码。因此，如果要包含来自不同域的代码，则要么你是那个域的所有者，要么那个域的所有者值得信赖。

### 1.3 执行顺序

无论如何包含代码，**只要不存在 `defer` 和 `async` 属性**，浏览器都会按照 `<script>` 元素在页面中出现的先后顺序对它们依次进行解析。换句话说，在第一个 `<script>` 元素包含的代码解析完成后，第二个 `<script>` 包含的代码才会被解析，然后才是第三个、第四个……

这种「阻塞式顺序解析」是 Web 早期形成的行为，它保证了脚本之间的依赖关系（后一个脚本可以依赖前一个脚本定义的全局变量），代价是页面渲染被阻塞。

```text
同步脚本的阻塞时序（无 defer / async）

  时间 ──▶
  解析器  │ 解析 head │▶ 遇到 script1：暂停解析 ◀─────────▶│ 解析 body │ 渲染 │
  下载                     │ 下载 example1.js │
  执行                     │   执行 script1   │
                                              ▲ 这段时间页面一片空白（白屏）

  规则：解析器遇到同步 <script> 就「停下」——先下载、再执行，全部完成后才继续解析后面的标记。
  结论：同步脚本放在哪，页面就白到哪。
```

图解说明：

- 阻塞发生在**解析**阶段：下载和执行期间解析器原地等待，页面后面内容既不解析也不渲染。
- 这就是「为什么 `<head>` 里的同步脚本会造成白屏」的根本原因。
- 脚本之间的顺序依赖正是靠这种阻塞换来的，一旦改用 `async` 就必须自己保证无依赖。

## 二、标签的位置

按照传统的做法，所有 `<script>` 元素都应该放在页面的 `<head>` 元素中，例如：

```html
<!DOCTYPE html>
<html>
<head>
    <title>Example HTML Page</title>
    <script type="text/javascript" src="example1.js"></script>
    <script type="text/javascript" src="example2.js"></script>
</head>
<body>
    <!-- 这里放内容 -->
</body>
</html>
```

这种做法的目的就是把所有外部文件（包括 CSS 文件和 JavaScript 文件）的引用都放在相同的地方。可是，在文档的 `<head>` 元素中包含所有 JavaScript 文件，意味着必须等到全部 JavaScript 代码都被下载、解析和执行完成以后，才能开始呈现页面的内容（浏览器在遇到 `<body>` 标签时才开始呈现内容）。对于那些需要很多 JavaScript 代码的页面来说，这无疑会导致浏览器在呈现页面时出现明显的延迟，而延迟期间的浏览器窗口中将是一片空白。

为了避免这个问题，现代 Web 应用程序一般都把全部 JavaScript 引用放在 `<body>` 元素中页面内容的后面，如下例所示：

```html
<!DOCTYPE html>
<html>
<head>
    <title>Example HTML Page</title>
</head>
<body>
    <!-- 这里放内容 -->
    <script type="text/javascript" src="example1.js"></script>
    <script type="text/javascript" src="example2.js"></script>
</body>
</html>
```

这样，在解析包含的 JavaScript 代码之前，页面的内容将完全呈现在浏览器中。而用户也会因为浏览器窗口显示空白页面的时间缩短而感到打开页面的速度加快了。

```text
脚本位置对首屏的影响

  放在 <head>                      放在 <body> 末尾
  ─────────────                    ───────────────
  下载 JS ████████                 解析 body ████  渲染首屏 ✓
  执行 JS ████                     下载 JS  ████
  解析 body ████                   执行 JS  ██
  渲染首屏 ✓                       （首屏已先可见）

  白屏时间 = 全部 JS 的下载 + 执行      白屏时间 = 仅文档解析 + 首屏渲染
```

图解说明：

- 放到底部并不能让脚本「更早」执行，只是把脚本的执行**排到内容渲染之后**。
- 好处是用户先看到内容，坏处是脚本要等整份文档解析完才开始下载，首屏交互会稍晚可用。
- 折中做法是 `<head>` + `defer`：提前并行下载、延后按序执行，兼顾首屏与交互。

> 补充：把脚本放在页面底部仍然是最简单可靠的优化手段。今天的常见做法是把 `<script>` 放在 `<head>` 中并加上 `defer`（或 `async`），效果与「放到底部」接近但更便于管理依赖。

## 三、延迟脚本（defer）

HTML 4.01 为 `<script>` 标签定义了 `defer` 属性。这个属性的用途是表明脚本在执行时不会影响页面的构造。也就是说，脚本会被延迟到整个页面都解析完毕后再运行。因此，在 `<script>` 元素中设置 `defer` 属性，相当于告诉浏览器**立即下载，但延迟执行**。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Example HTML Page</title>
    <script type="text/javascript" defer="defer" src="example1.js"></script>
    <script type="text/javascript" defer="defer" src="example2.js"></script>
</head>
<body>
    <!-- 这里放内容 -->
</body>
</html>
```

在这个例子中，虽然我们把 `<script>` 元素放在了文档的 `<head>` 元素中，但其中包含的脚本将延迟到浏览器遇到 `</html>` 标签后再执行。HTML5 规范要求脚本按照它们出现的先后顺序执行，因此第一个延迟脚本会先于第二个延迟脚本执行，而这两个脚本会先于 `DOMContentLoaded` 事件执行。在现实当中，延迟脚本并不一定会按照顺序执行，也不一定会在 `DOMContentLoaded` 事件触发前执行，因此最好只包含一个延迟脚本。

前面提到过，`defer` 属性只适用于外部脚本文件。这一点在 HTML5 中已经明确规定，因此支持 HTML5 的实现会忽略给嵌入脚本设置的 `defer` 属性。IE4~IE7 还支持对嵌入脚本的 `defer` 属性，但 IE8 及之后版本完全支持 HTML5 规定的行为。

IE4、Firefox 3.5、Safari 5 和 Chrome 是最早支持 `defer` 属性的浏览器。其他浏览器会忽略这个属性，像平常一样处理脚本。为此，把延迟脚本放在页面底部仍然是最佳选择。

> **注意：** 在 XHTML 文档中，要把 `defer` 属性设置为 `defer="defer"`（即必须写全属性值）。

## 四、异步脚本（async）

HTML5 为 `<script>` 元素定义了 `async` 属性。这个属性与 `defer` 属性类似，都用于改变处理脚本的行为。同样与 `defer` 类似，`async` 只适用于外部脚本文件，并告诉浏览器立即下载文件。但与 `defer` 不同的是，**标记为 `async` 的脚本不保证按照指定它们的先后顺序执行**。例如：

```html
<!DOCTYPE html>
<html>
<head>
    <title>Example HTML Page</title>
    <script type="text/javascript" async src="example1.js"></script>
    <script type="text/javascript" async src="example2.js"></script>
</head>
<body>
    <!-- 这里放内容 -->
</body>
</html>
```

在以上代码中，第二个脚本文件可能会在第一个脚本文件之前执行。因此，确保两者之间互不依赖非常重要。指定 `async` 属性的目的是不让页面等待两个脚本下载和执行，从而异步加载页面其他内容。为此，建议异步脚本不要在加载期间修改 DOM。

异步脚本一定会在页面的 `load` 事件前执行，但可能会在 `DOMContentLoaded` 事件触发之前或之后执行。支持异步脚本的浏览器有 Firefox 3.6、Safari 5 和 Chrome。

> **注意：** 在 XHTML 文档中，要把 `async` 属性设置为 `async="async"`。

```mermaid
sequenceDiagram
    participant P as 解析器
    participant N as 网络下载
    participant E as 脚本执行
    Note over P,E: 同步脚本：下载 + 执行都阻塞解析
    P->>N: 遇到 script1
    N-->>E: 下载完成
    E->>P: 执行完毕才继续解析
    Note over P,E: defer：并行下载，解析完成后按序执行
    P->>N: 遇到 defer 脚本，立即开始下载（不阻塞）
    P->>P: 继续解析文档直到 </html>
    N-->>E: 解析完成后按书写顺序依次执行
    Note over P,E: async：并行下载，下载完立即执行（会打断解析）
    P->>N: 遇到 async 脚本，立即开始下载（不阻塞）
    N-->>E: 谁先下载完谁先执行，顺序不保证
    E->>P: 执行时会打断当前解析
```

图解说明：

- `defer` 与 `async` 都把**下载**移出解析流程，区别只在**何时执行、是否保序**。
- `defer` 的执行点在文档解析完成后、`DOMContentLoaded` 之前，因此可以安全操作 DOM 且顺序有保证。
- `async` 下载完就执行，可能打断解析，也可能落在 `DOMContentLoaded` 前后，所以只适合互不依赖的独立脚本。

### 4.1 defer 与 async 的对比

| 特性 | 默认（无属性） | `defer` | `async` |
| --- | --- | --- | --- |
| 下载是否阻塞解析 | 是 | 否 | 否 |
| 执行是否阻塞解析 | 是 | 否（在文档解析完成后执行） | 是（下载完立即执行） |
| 执行顺序 | 按出现顺序 | 规范要求按出现顺序 | **不保证顺序** |
| 与 `DOMContentLoaded` 的关系 | 在之前 | 规范要求在之前 | 可能在前也可能在后 |
| 适用场景 | 有依赖、必须顺序执行 | 有依赖、需等 DOM 就绪 | 无依赖的独立脚本（如统计） |

### 4.2 模块脚本（现代补充）

ES 模块脚本使用 `type="module"`：

```html
<script type="module" src="app.js"></script>
```

它的主要行为特征：

- **默认延迟执行**：模块脚本在行为上等同于带 `defer`，不会阻塞解析。
- **自动使用严格模式**。
- **模块有独立作用域**：模块顶层的 `var`/`function` 不会成为全局变量，不会污染 `window`。
- **依赖需要显式导入导出**：通过 `import` / `export` 组织依赖。
- **跨域加载受 CORS 约束**：与普通外部脚本不同，模块脚本跨域加载需要服务器返回正确的 CORS 头。

```text
普通脚本 vs 模块脚本

  普通脚本 <script src="a.js">        模块脚本 <script type="module" src="a.js">
  ────────────────────────────      ─────────────────────────────────
  同步执行，阻塞解析                   默认延迟执行（等同 defer）
  顶层 var/function 成为全局           模块有独立作用域，不污染 window
  非严格模式（除非自己写）             自动严格模式
  跨域加载不受 CORS 约束               跨域加载需要正确的 CORS 响应头
  依赖靠全局变量约定                   依赖靠 import / export 显式声明

  依赖关系：
     普通脚本：  a.js 定义全局 → b.js 读到全局（隐式、脆弱）
     模块脚本：  a.js export → b.js import（显式、可静态分析）
```

图解说明：

- 模块脚本在加载时机上像 `defer`，在作用域上却完全不同：它不会向 `window` 挂任何东西。
- 显式 `import` / `export` 让依赖关系可被工具静态分析，这是现代构建工具与 Tree Shaking 的基础。
- 模块跨域加载要过 CORS 这一关，因此不能像普通脚本那样随便引一个 CDN 上的第三方文件。

具体行为（是否支持 `importmap`、顶层 `await` 等）**以具体版本为准**。

## 五、在 XHTML 中的用法

可扩展超文本标记语言，即 XHTML（Extensible HyperText Markup Language），是将 HTML 作为 XML 的应用而重新定义的一个标准。编写 XHTML 代码的规则要比编写 HTML 严格得多，而且直接影响到是否在嵌入 JavaScript 代码时使用 `<script/>` 标签。以下面的代码块为例，虽然它们在 HTML 中是有效的，但在 XHTML 中则是无效的：

```html
<!-- 在 HTML 中有效，在 XHTML 中无效 -->
<script type="text/javascript">
    function compare(a, b) {
        if (a < b) {
            alert("A is less than B");
        } else if (a > b) {
            alert("A is greater than B");
        } else {
            alert("A is equal to B");
        }
    }
</script>
```

在 HTML 中，有特殊的规则用以确定 `<script>` 元素中的哪些内容可以被解析，但这些特殊的规则在 XHTML 中不适用。这里比较语句 `a < b` 中的小于号（`<`）在 XHTML 中将被当作开始一个新标签来解析。但是作为标签来讲，小于号后面不能跟空格，因此就会导致语法错误。

避免在 XHTML 中出现类似语法错误的方法有两个。

**方法一：用相应的 HTML 实体（`&lt;`）替换代码中所有小于号（`<`）**，替换后的代码类似如下所示：

```html
<script type="text/javascript">
    function compare(a, b) {
        if (a &lt; b) {
            alert("A is less than B");
        } else if (a > b) {
            alert("A is greater than B");
        } else {
            alert("A is equal to B");
        }
    }
</script>
```

虽然这样可以让代码在 XHTML 中正常运行，但却导致代码不好理解了。为此，我们可以考虑采用另一个方法。

**方法二：用一个 CDATA 片段来包含 JavaScript 代码**。在 XHTML（XML）中，CDATA 片段是文档中的一个特殊区域，这个区域中可以包含不需要解析的任意格式的文本内容。因此，在 CDATA 片段中就可以使用任意字符——小于号当然也没有问题，而且不会导致语法错误。引入 CDATA 片段后的 JavaScript 代码块如下所示：

```html
<script type="text/javascript"><![CDATA[
    function compare(a, b) {
        if (a < b) {
            alert("A is less than B");
        } else if (a > b) {
            alert("A is greater than B");
        } else {
            alert("A is equal to B");
        }
    }
]]></script>
```

在兼容 XHTML 的浏览器中，这个方法可以解决问题。但实际上，还有不少浏览器不兼容 XHTML，因而不支持 CDATA 片段。怎么办呢？再使用 JavaScript 注释将 CDATA 标记注释掉就可以了：

```html
<script type="text/javascript">
//<![CDATA[
    function compare(a, b) {
        if (a < b) {
            alert("A is less than B");
        } else if (a > b) {
            alert("A is greater than B");
        } else {
            alert("A is equal to B");
        }
    }
//]]>
</script>
```

这种格式在所有现代浏览器中都可以正常使用。虽然有几分 hack 的味道，但它能通过 XHTML 验证，而且对 XHTML 之前的浏览器也会平稳退化（不支持 CDATA 的浏览器会把 `//<![CDATA[` 和 `//]]>` 当作 JS 单行注释忽略）。

> **注意：** 在将页面的 MIME 类型指定为 `application/xhtml+xml` 的情况下会触发 XHTML 模式。并不是所有浏览器都支持以这种方法提供 XHTML 文档。

## 六、不推荐使用的语法

在最早引入 `<script>` 元素的时候，该元素与传统 HTML 的解析规则是有冲突的。由于要对这个元素应用特殊的解析规则，因此在那些不支持 JavaScript 的浏览器（最典型的是 Mosaic）中就会导致问题。具体来说，不支持 JavaScript 的浏览器会把 `<script>` 元素的内容直接输出到页面中，因而会破坏页面的布局和外观。

Netscape 与 Mosaic 协商并提出了一个解决方案，让不支持 `<script>` 元素的浏览器能够隐藏嵌入的 JavaScript 代码。这个方案就是把 JavaScript 代码包含在一个 HTML 注释中，像下面这样：

```html
<script><!--
    function sayHi(){
        alert("Hi!");
    }
//--></script>
```

给脚本加上 HTML 注释后，Mosaic 等浏览器就会忽略 `<script>` 标签中的内容；而那些支持 JavaScript 的浏览器在遇到这种情况时，则必须进一步确认其中是否包含需要解析的 JavaScript 代码。

虽然这种注释 JavaScript 代码的格式得到了所有浏览器的认可，也能被正确解释，但由于所有浏览器已经支持 JavaScript，因此也就没有必要再使用这种格式了。在 XHTML 模式下，因为脚本包含在 XML 注释中，所以脚本会被忽略。

## 七、嵌入代码与外部文件

在 HTML 中嵌入 JavaScript 代码虽然没有问题，但一般认为最好的做法还是尽可能使用外部文件来包含 JavaScript 代码。不过，并不存在必须使用外部文件的硬性规定，但支持使用外部文件的人多会强调如下优点：

- **可维护性**：遍及不同 HTML 页面的 JavaScript 会造成维护问题。但把所有 JavaScript 文件都放在一个文件夹中，维护起来就轻松多了。而且开发人员因此也能够在不触及 HTML 标记的情况下，集中精力编辑 JavaScript 代码。
- **可缓存**：浏览器能够根据具体的设置缓存链接的所有外部 JavaScript 文件。也就是说，如果有两个页面使用同一个文件，那么这个文件只须要下载一次。因此，最终结果就是能够加快页面加载的速度。
- **适应未来**：通过外部文件来包含 JavaScript 无须使用前面提到的 XHTML 或注释 hack。HTML 和 XHTML 包含外部文件的语法是相同的。

除此之外，外部文件还带来一个隐性好处：**可测试性与可复用性更好**——同一份脚本可以被多个页面、被构建工具、被单元测试直接引用。

## 八、文档模式

IE5.5 引入了文档模式的概念，而这个概念是通过使用文档类型（doctype）切换实现的。最初的两种文档模式是：**混杂模式（quirks mode）**和**标准模式（standards mode）**。混杂模式会让 IE 的行为与（包含非标准特性的）IE5 相同，而标准模式则让 IE 的行为更接近标准行为。虽然这两种模式主要影响 CSS 内容的呈现，但在某些情况下也会影响到 JavaScript 的解释执行。这里主要讨论文档模式对 JavaScript 执行的影响。

在 IE 引入文档模式的概念后，其他浏览器也纷纷效仿。在此之后，IE 又提出一种所谓的**准标准模式（almost standards mode）**。这种模式下的浏览器特性有很多都是符合标准的，但也不尽然。不标准的地方主要体现在处理图片间隙的时候（在表格中使用图片时问题最明显）。

如果在文档开始处没有发现文档类型声明，则所有浏览器都会默认开启混杂模式。但采用混杂模式不是什么值得推荐的做法，因为不同浏览器在这种模式下的行为差异非常大，如果不使用某些 hack 技术，跨浏览器的行为根本就没有一致性可言。

对于标准模式，可以通过使用下面任何一种文档类型来开启：

```html
<!-- HTML 4.01 -->
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">

<!-- XHTML 1.0 -->
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">

<!-- HTML 5 -->
<!DOCTYPE html>
```

而对于混杂模式（原文写作「标准模式」，按上下文应为非标准模式），则可以通过使用过渡型（transitional）或框架集型（frameset）文档类型来触发，如下所示：

```html
<!-- HTML 4.01 过渡型 -->
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">

<!-- HTML 4.01 框架集型 -->
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Frameset//EN" "http://www.w3.org/TR/html4/frameset.dtd">

<!-- XHTML 1.0 过渡型 -->
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<!-- XHTML 1.0 框架集型 -->
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Frameset//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-frameset.dtd">
```

准标准模式与非标准模式非常接近，它们的差异可以忽略不计。因此，当有人提到「标准模式」时，有可能是指这两种模式中的任何一种。而且，检测文档模式时也不会发现什么不同。标准模式指的是除混杂模式之外的其他模式。

```mermaid
flowchart TD
    A["文档开头写了什么 DOCTYPE?"] --> B{"有 &lt;!DOCTYPE&gt; 声明?"}
    B -->|没有| C["混杂模式 quirks mode<br/>各浏览器行为差异最大"]
    B -->|有| D{"是哪一种?"}
    D -->|"&lt;!DOCTYPE html&gt; 或 strict"| E["标准模式 standards mode"]
    D -->|transitional / frameset| C
    E --> F["document.compatMode === 'CSS1Compat'"]
    C --> G["document.compatMode === 'BackCompat'"]
    F --> H["布局 API（offsetHeight / clientWidth 等）按标准盒模型计算"]
    G --> I["布局 API 按混杂盒模型计算，同一段代码得出不同数值"]
```

图解说明：

- 文档模式由 DOCTYPE 决定，而它不只影响 CSS，也会让 `offsetHeight` 这类布局 API 算出不同的值。
- 混杂模式是「没有声明时的默认结果」，不同浏览器的实现差异最大，应当始终写 `<!DOCTYPE html>` 规避。
- 判断当前模式用 `document.compatMode`：`CSS1Compat` 是标准模式，`BackCompat` 是混杂模式。

文档模式对 JavaScript 的影响体现在：

- **盒模型与尺寸计算**不同，导致 `offsetHeight`、`clientWidth` 等布局相关值不同；
- **`document.compatMode`** 可用来判断当前模式：混杂模式返回 `"BackCompat"`，标准模式返回 `"CSS1Compat"`；
- 部分 DOM 特性的可用性与行为在不同模式下有差异。

```js
// 检测当前文档模式
var mode = document.compatMode;
if (mode === "CSS1Compat") {
    console.log("标准模式");
} else if (mode === "BackCompat") {
    console.log("混杂模式");
}
```

## 九、`<noscript>` 元素

早期浏览器都面临一个特殊问题，即当浏览器不支持 JavaScript 时如何让页面平稳地退化。对这个问题的最终解决方案就是创造一个 `<noscript>` 元素，用以在不支持 JavaScript 的浏览器中显示替代的内容。这个元素可以包含能够出现在文档 `<body>` 中的任何 HTML 元素——`<script>` 元素除外。包含在 `<noscript>` 元素中的内容只有在下列情况下才会显示出来：

- 浏览器不支持脚本；
- 浏览器支持脚本，但脚本被禁用。

符合上述任何一个条件，浏览器都会显示 `<noscript>` 中的内容。而在除此之外的其他情况下，浏览器不会呈现 `<noscript>` 中的内容。

请看下面这个简单的例子：

```html
<html>
<head>
    <title>Example HTML Page</title>
    <script type="text/javascript" defer="defer" src="example1.js"></script>
    <script type="text/javascript" defer="defer" src="example2.js"></script>
</head>
<body>
    <noscript>
        <p>本页面需要浏览器支持（启用）JavaScript</p>
    </noscript>
</body>
</html>
```

这个页面会在脚本无效的情况下向用户显示一条消息。而在启用了脚本的浏览器中，用户永远也不会看到它——尽管它是页面的一部分。

## 十、典型示例

### 示例 1：一份「推荐结构」的 HTML 骨架

把前面的知识点组合起来，得到一份现代实践中常见的页面骨架：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <title>示例页面</title>

    <!-- 必须先执行的、且不依赖 DOM 的小脚本：放在 head 中 -->
    <script>
        // 内联脚本：不要出现 </script> 字面量
        window.__PAGE_START__ = Date.now();
    </script>

    <!-- 有依赖关系、需要 DOM 就绪后才运行的脚本：defer -->
    <script defer src="js/vendor.js"></script>
    <script defer src="js/app.js"></script>

    <!-- 与其他脚本无依赖的独立脚本（统计、监控）：async -->
    <script async src="js/analytics.js"></script>
</head>
<body>
    <h1>页面内容</h1>

    <!-- 降级提示 -->
    <noscript>
        <p>本页面需要浏览器支持（启用）JavaScript。</p>
    </noscript>
</body>
</html>
```

输出与行为说明：

- `vendor.js` 与 `app.js` 会**按书写顺序**在文档解析完成后依次执行，且在 `DOMContentLoaded` 之前执行，因此 `app.js` 可以安全地依赖 `vendor.js` 导出的全局对象。
- `analytics.js` 下载完成后**立即执行**，与前两者没有顺序保证，因此它不能依赖 `vendor.js`/`app.js`。
- 若浏览器禁用了脚本，页面顶部不会出现任何脚本内容，`<noscript>` 中的提示会显示出来。
- 因为声明了 `<!DOCTYPE html>`，页面处于标准模式，`document.compatMode === "CSS1Compat"`。

### 示例 2：验证加载顺序

```html
<!DOCTYPE html>
<html>
<head><title>加载顺序验证</title></head>
<body>
    <p id="p1">内容一</p>
    <script>
        console.log("A：同步脚本，解析到此立即执行");
        console.log("DOM 是否已就绪：", document.readyState);
    </script>
    <p id="p2">内容二</p>
    <script defer src="deferred.js"></script>
    <script>
        console.log("B：同步脚本，仍然先于 defer 脚本执行");
    </script>
    <script>
        document.addEventListener("DOMContentLoaded", function () {
            console.log("C：DOMContentLoaded 触发");
        });
    </script>
</body>
</html>
```

```mermaid
sequenceDiagram
    participant B as 浏览器解析器
    participant S as 同步脚本
    participant D as defer 脚本
    participant E as DOMContentLoaded
    B->>S: 解析到 <p id="p1"> 后遇到同步脚本 → 立即执行
    S-->>B: 输出 A（readyState 仍为 loading）
    B->>B: 继续解析 <p id="p2">，开始并行下载 deferred.js
    B->>S: 遇到第二个同步脚本 → 立即执行
    S-->>B: 输出 B
    B->>B: 文档解析完成
    B->>D: 按书写顺序执行 deferred.js
    D-->>B: 输出 defer 脚本中的内容
    B->>E: 触发 DOMContentLoaded
    E-->>B: 输出 C
```

图解说明：

- 同步脚本「解析到就执行」，因此 A、B 都发生在文档尚未解析完（`readyState` 为 `loading`）的时候。
- `defer` 脚本虽然早就写在了文档中，却一定等到解析完成后才执行，并且排在 `DOMContentLoaded` 之前。
- 这张时序图正好验证了示例 2 的结论：`A → B → defer 输出 → C`。

控制台输出顺序为：`A` → `B` → `deferred.js` 中的输出 → `C`。这直观验证了「同步脚本按顺序立即执行、延迟脚本在解析完成后按顺序执行、且早于 `DOMContentLoaded`」这一模型。

## 十一、常见问题与注意事项

1. **嵌入脚本中不能出现 `</script>`**。即使它出现在字符串或正则里也会截断脚本，用 `<\/script>` 规避。
2. **`src` 与内联代码互斥**。带 `src` 的 `<script>` 中的内联代码会被忽略，不要指望它们「都执行」。
3. **HTML 中不要用自闭合写法**。`<script src="x.js" />` 只在 XHTML 中合法，HTML 中会导致后面的内容被吞进脚本。
4. **外部脚本不保证 MIME 类型**。用动态生成的脚本时，确保服务器返回正确的 MIME 类型，否则可能被拒绝执行。
5. **`defer` / `async` 只对外部脚本有效**。给内联脚本加这两个属性在现代浏览器中不生效。
6. **跨域脚本是安全风险**。引入外部域的脚本等于把页面控制权交给对方，务必确认来源可信；可用 `integrity`（SRI，子资源完整性）校验，**支持情况以具体版本为准**。
7. **混杂模式是历史遗留**。始终在文档开头写 `<!DOCTYPE html>`，否则不同浏览器的行为差异会让人抓狂。
8. **不要依赖 `async` 脚本的顺序**。需要顺序就用 `defer` 或把脚本放到页面底部。
9. **`<noscript>` 中不能放 `<script>`**。它只能包含普通 HTML 内容。
10. **模块脚本与普通脚本不能混用同一套依赖假设**。模块有独立作用域，依赖必须显式 `import`。

## 十二、小结

把 JavaScript 插入到 HTML 页面中要使用 `<script>` 元素。使用这个元素可以把 JavaScript 嵌入到 HTML 页面中，让脚本与标记混合在一起；也可以包含外部的 JavaScript 文件。而我们需要注意的地方有：

- 在包含外部 JavaScript 文件时，必须将 `src` 属性设置为指向相应文件的 URL。而这个文件既可以是与包含它的页面位于同一个服务器上的文件，也可以是其他任何域中的文件。
- 所有 `<script>` 元素都会按照它们在页面中出现的先后顺序依次被解析。在不使用 `defer` 和 `async` 属性的情况下，只有在解析完前面 `<script>` 元素中的代码之后，才会开始解析后面 `<script>` 元素中的代码。
- 由于浏览器会先解析完不使用 `defer` 属性的 `<script>` 元素中的代码，然后再解析后面的内容，所以一般应该把 `<script>` 元素放在页面最后，即主要内容后面，`</body>` 标签前面。
- 使用 `defer` 属性可以让脚本在文档完全呈现之后再执行。延迟脚本总是按照指定它们的顺序执行。
- 使用 `async` 属性可以表示当前脚本不必等待其他脚本，也不必阻塞文档呈现。不能保证异步脚本按照它们在页面中出现的顺序执行。

另外，使用 `<noscript>` 元素可以指定在不支持脚本的浏览器中显示的替代内容。但在启用了脚本的情况下，浏览器不会显示 `<noscript>` 元素中的任何内容。文档模式（混杂模式 / 标准模式 / 准标准模式）由文档类型声明决定，它不仅影响 CSS 呈现，也会影响 JavaScript 中布局相关 API 的结果，务必始终声明 `<!DOCTYPE html>`。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
