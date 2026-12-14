---
title: JavaScript<简介>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<简介>

## 背景：JavaScript 是什么，为什么会有它

JavaScript 诞生于 1995 年。当时，它的主要目的是处理以前由服务器端语言（如 Perl）负责的一些输入验证操作。在 JavaScript 问世之前，必须把表单数据发送到服务器端才能确定用户是否没有填写某个必填域、是否输入了无效的值。Netscape Navigator 希望通过 JavaScript 来解决这个问题。在人们普遍使用电话拨号上网的年代，能够在客户端完成一些基本的验证任务绝对是令人兴奋的。毕竟，拨号上网的速度之慢，导致了与服务器的每一次数据交换事实上都成了对人们耐心的一次考验。

自此以后，JavaScript 逐渐成为市面上常见浏览器必备的一项特色功能。如今，JavaScript 的用途早已不再局限于简单的数据验证，而是具备了与浏览器窗口及其内容等几乎所有方面交互的能力。今天的 JavaScript 已经成为一门功能全面的编程语言，能够处理复杂的计算与交互，拥有了闭包、匿名函数（lambda，拉姆达）函数，甚至元编程等特性。作为 Web 的一个重要组成部分，JavaScript 的重要性是不言而喻的，就连手机浏览器，甚至那些专为残障人士设计的浏览器等非常规浏览器都支持它。当然，微软的例子更为典型：虽然有自己的客户端脚本语言 VBScript，但微软仍然在 Internet Explorer 的早期版本中加入了自己的 JavaScript 实现。

JavaScript 从一个简单的输入验证器发展成为一门强大的编程语言，完全出乎人们的意料。应该说，它既是一门非常简单的语言，又是一门非常复杂的语言。说它简单，是因为学会使用它只需片刻功夫；说它复杂，是因为要真正掌握它则需要数年时间。要想全面理解和掌握 JavaScript，关键在于弄清楚它的本质、历史和局限性。

## 一、JavaScript 简史

在 Web 日益流行的同时，人们对客户端脚本语言的需求也越来越强烈。那个时候，绝大多数因特网用户都使用速度仅为 28.8 kbit/s 的“猫”（调制解调器），但网页的大小和复杂性却不断增加。为完成简单的表单验证而频繁地与服务器交换数据只会加重用户的负担。想象一下：用户填写完一个表单，单击“提交”按钮，然后等待 30 秒钟，最终服务器返回消息说一个必填字段没有填好……当时走在技术革新最前沿的 Netscape 公司，决定着手开发一种客户端语言，用来处理这种简单的验证。

当时就职于 Netscape 公司的布兰登·艾奇（Brendan Eich），开始着手为计划于 1995 年 2 月发布的 Netscape Navigator 2 开发一种名为 LiveScript 的脚本语言——该语言将同时在浏览器和服务器中使用（它在服务器上的名字叫 LiveWire）。为了赶在发布日期前完成 LiveScript 的开发，Netscape 与 Sun 公司建立了一个开发联盟。在 Netscape Navigator 2 正式发布前夕，Netscape 为了打上媒体热炒 Java 的顺风车，临时把 LiveScript 改名为 JavaScript。

> 需要强调的一点：JavaScript 与 Java 在语法风格上有相似之处（都借鉴了 C 语言的语法形式），但两者在语言设计、类型系统、运行模型上几乎没有关系。名字上的相近纯粹是市场推广的产物，这个误解一直延续到今天。

由于 JavaScript 1.0 获得了巨大成功，Netscape Navigator 3 中又发布了 JavaScript 1.1。Web 虽然羽翼未丰，但用户关注度却屡创新高。在这样的背景下，Netscape 把自己定位为市场领袖型公司。与此同时，微软决定向与 Navigator 竞争的自家产品 Internet Explorer 浏览器投入更多资源。Netscape Navigator 3 发布后不久，微软就在其 Internet Explorer 3 中加入了名为 JScript 的 JavaScript 实现（命名为 JScript 是为了避开与 Netscape 有关的授权问题）。以现在的眼光来看，微软 1996 年 8 月为进入 Web 浏览器领域而实施的这个重大举措，是导致 Netscape 日后蒙羞的一个标志性事件。然而，这个重大举措同时也标志着 JavaScript 作为一门语言，其开发向前迈进了一大步。

微软推出其 JavaScript 实现意味着有了两个不同的 JavaScript 版本：Netscape Navigator 中的 JavaScript、Internet Explorer 中的 JScript。与 C 及其他编程语言不同，当时还没有标准规定 JavaScript 的语法和特性，两个不同版本并存的局面已经完全暴露了这个问题。随着业界担心的日益加剧，JavaScript 的标准化问题被提上议事日程。

1997 年，以 JavaScript 1.1 为蓝本的建议被提交给了欧洲计算机制造商协会（ECMA，European Computer Manufacturers Association）。该协会指定 39 号技术委员会（TC39，Technical Committee #39）负责“标准化一种通用、跨平台、供应商中立的脚本语言的语法和语义”。TC39 由来自 Netscape、Sun、微软、Borland 及其他关注脚本语言发展的公司的程序员组成，他们经过数月的努力完成了 ECMA-262——定义一种名为 ECMAScript（发音为“ek-ma-script”）的新脚本语言的标准。

第二年，ISO/IEC（International Organization for Standardization and International Electrotechnical Commission，国际标准化组织和国际电工委员会）也采用了 ECMAScript 作为标准（即 ISO/IEC 16262）。自此以后，浏览器开发商就开始致力于将 ECMAScript 作为各自实现的基础，也在不同程度上取得了成功。

## 二、JavaScript 的实现：三个组成部分

虽然 JavaScript 和 ECMAScript 通常都被人们用来表达相同的含义，但 JavaScript 的含义却比 ECMA-262 中规定的要多得多。一个完整的 JavaScript 实现应该由下列三个不同的部分组成：

- 核心（ECMAScript）
- 文档对象模型（DOM）
- 浏览器对象模型（BOM）

可以用一张简表来理解三者的分工：

| 部分 | 由谁定义 | 负责什么 | 与宿主的关系 |
| --- | --- | --- | --- |
| ECMAScript | ECMA-262 | 语言本身的语法、类型、语句、对象 | 与宿主无关 |
| DOM | W3C / WHATWG | 文档（HTML/XML）的节点树与操作接口 | 依赖宿主提供文档 |
| BOM | 无统一标准，HTML5 部分收录 | 浏览器窗口、地址栏、屏幕、弹窗等 | 强依赖浏览器 |

### 2.1 ECMAScript

由 ECMA-262 定义的 ECMAScript 与 Web 浏览器没有依赖关系。实际上，这门语言本身并不包含输入和输出定义。ECMA-262 定义的只是这门语言的基础，而在此基础之上可以构建更完善的脚本语言。我们常见的 Web 浏览器只是 ECMAScript 实现可能的宿主环境之一。宿主环境不仅提供基本的 ECMAScript 实现，同时也会提供该语言的扩展，以便语言与环境之间对接交互。而这些扩展——如 DOM，则利用 ECMAScript 的核心类型和语法提供更多更具体的功能，以便实现针对环境的操作。其他宿主环境包括 Node（一种服务端 JavaScript 平台）和 Adobe Flash。

既然 ECMA-262 标准没有参照 Web 浏览器，那它都规定了些什么内容呢？大致来说，它规定了这门语言的下列组成部分：

- 语法
- 类型
- 语句
- 关键字
- 保留字
- 操作符
- 对象

ECMAScript 就是对实现该标准规定的各个方面内容的语言的描述。JavaScript 实现了 ECMAScript，Adobe ActionScript 同样也实现了 ECMAScript。

#### 2.1.1 ECMAScript 的版本

ECMAScript 的不同版本又称为版次，以“第 x 版”表示（意即描述特定实现的 ECMA-262 规定的第 x 个版本）。原书写作时，ECMA-262 的最近一版是第 5 版，发布于 2009 年；而今天标准已经进入按年发布的节奏（ES2015 之后每年一版，统称 ES6+），具体以所用引擎与目标环境为准。

- **ECMA-262 第 1 版**：本质上与 Netscape 的 JavaScript 1.1 相同——只不过删除了所有针对浏览器的代码并做了一些小的改动：ECMA-262 要求支持 Unicode 标准（从而支持多语言开发），而且对象也变成了平台无关的（Netscape JavaScript 1.1 的对象在不同平台中的实现不一样，例如 Date 对象）。这也是 JavaScript 1.1 和 1.2 与 ECMA-262 第 1 版不一致的主要原因。
- **ECMA-262 第 2 版**：主要是编辑加工的结果。这一版中内容的更新是为了与 ISO/IEC 16262 保持严格一致，没有作任何新增、修改或删节处理。因此，一般不适用第 2 版来衡量 ECMAScript 实现的兼容性。
- **ECMA-262 第 3 版**：才是对该标准第一次真正的修改。修改的内容涉及字符串处理、错误定义和数值输出。这一版还新增了对正则表达式、新控制语句、try-catch 异常处理的支持，并围绕标准的国际化做出了一些小的修改。从各个方面综合来看，第 3 版标志着 ECMAScript 成为了一门真正的编程语言。
- **ECMA-262 第 4 版**：对这门语言进行了一次全面的检核修订。由于 JavaScript 在 Web 上日益流行，开发人员纷纷建议修订 ECMAScript，以使其能够满足不断增长的 Web 开发需求。作为回应，ECMA TC39 重新召集相关人员共同谋划这门语言的未来。结果，出台后的标准几乎在第 3 版基础上完全定义了一门新语言。
- **ECMAScript 3.1**：与此同时，TC39 下属的一个小组也提出了一个名为 ECMAScript 3.1 的替代性建议，该建议只对这门语言进行了较少的改进。这个小组认为第 4 版给这门语言带来的跨越太大了，因此建议对这门语言进行小幅修订，能够在现有 JavaScript 引擎基础上实现。最终，ES3.1 附属委员会获得的支持超过了 TC39，ECMA-262 第 4 版在正式发布前被放弃。
- **ECMA-262 第 5 版**：ECMAScript 3.1 成为 ECMA-262 第 5 版，并于 2009 年 12 月 3 日正式发布。第 5 版力求澄清第 3 版中已知的歧义并增添了新的功能。新功能包括原生 JSON 对象（用于解析和序列化 JSON 数据）、继承的方法和高级属性定义，另外还包含一种严格模式，对 ECMAScript 引擎解释和执行代码进行了补充说明。

在 ES5 之后，标准改为按年份命名（ES2015 即俗称的 ES6，引入了 let/const、箭头函数、类、模块、Promise、生成器等），此后每年发布一个小版本。今天在讨论“语言版本”时，一般以“ES5 / ES2015 / ES2017 …”或“ES6+”来表述；浏览器对某个特性的支持情况，应以实际运行环境为准，不要仅凭版本号推断。

#### 2.1.2 什么是 ECMAScript 兼容

ECMA-262 给出了 ECMAScript 兼容的定义。要想成为 ECMAScript 的实现，则该实现必须做到：

- 支持 ECMA-262 描述的所有“类型、值、对象、属性、函数以及程序语法和语义”；
- 支持 Unicode 字符标准；
- 添加 ECMA-262 没有描述的“更多类型、值、对象、属性和函数”。ECMA-262 所说的这些新增特性，主要是指该标准中没有规定的新对象和对象的新属性；
- 支持 ECMA-262 没有定义的“程序和正则表达式语法”（也就是说，可以修改和扩展内置的正则表达式语法）。

上述要求为兼容实现的开发人员基于 ECMAScript 开发一门新语言提供了广阔的空间和极大的灵活性，这也从另一个侧面说明了 ECMAScript 受开发人员欢迎的原因。

也正因为允许“扩展”，宿主环境与引擎之间的差异才会长期存在：JavaScript 语言层面能做的事（例如自定义对象）各引擎基本一致，但一旦涉及宿主提供的对象（DOM、网络、文件、进程），就必须回到具体环境的文档。

#### 2.1.3 Web 浏览器对 ECMAScript 的支持

1996 年，Netscape Navigator 3 捆绑发布了 JavaScript 1.1。而相同的 JavaScript 1.1 设计规范随后作为对新标准（ECMA-262）的建议被提交给 Ecma。伴随着 JavaScript 的迅速走红，Netscape 豪情满怀地着手开发 JavaScript 1.2。然而，问题是 Ecma 当时还没有接受 Netscape 的建议。

Netscape Navigator 3 发布后不久，微软也推出了 Internet Explorer 3。微软在 IE 的这一版中捆绑了 JScript 1.0，很多人都认为 JScript 1.0 与 JavaScript 1.1 应该是一样的。但是，由于没有文档依据，加之不适当的特性模仿，JScript 1.0 还是很难与 JavaScript 1.1 相提并论。

1997 年，内置 JavaScript 1.2 的 Netscape Navigator 4 发布；而到这一年年底，ECMA-262 第 1 版也接受并实现了标准化。结果，虽然 ECMAScript 被认为是基于 JavaScript 1.1 制定的，但 JavaScript 1.2 与 ECMAScript 的第 1 版并不兼容。

JScript 的升级版是 Internet Explorer 4 中内置的 JScript 3.0（随同微软 IIS 3.0 发布的 JScript 2.0 从来也没有移植到浏览器中）。微软通过媒体大肆宣传 JScript 3.0 是世界上第一个 ECMA 兼容的脚本语言，但当时的 ECMA-262 尚未定稿。于是，JScript 3.0 与 JavaScript 1.2 都遭遇了相同的尴尬局面——谁都没有按照最终的 ECMAScript 标准来实现。

Netscape 决定更新其 JavaScript 实现，即在 Netscape Navigator 4.06 中发布 JavaScript 1.3，从而做到了与 ECMA-262 的第一个版本完全兼容。在 JavaScript 1.3 中，Netscape 增加了对 Unicode 标准的支持，并在保留 JavaScript 1.2 新增特性的同时实现了所有对象的平台中立化。

在 Netscape 以 Mozilla 项目的名义开发其源代码时，预期 JavaScript 1.4 将随同 Netscape Navigator 5 一道发布。然而，一个激进的决定——彻底重新设计 Netscape 代码——打乱了原有计划。后来，JavaScript 1.4 只发布了针对 Netscape Enterprise Server 的服务器版，而没有内置于 Web 浏览器中。

到了 2008 年，五大主流 Web 浏览器（IE、Firefox、Safari、Chrome 和 Opera）全部做到了与 ECMA-262 兼容。IE8 是第一个着手实现 ECMA-262 第 5 版的浏览器，并在 IE9 中提供了完整的支持。Firefox 4 也紧随其后做到了兼容。今天，现代浏览器对 ES2015+ 的支持已经相当完善，但具体某个 API 是否可用，仍应以目标浏览器矩阵为准（可用特性查询表、构建期转译、运行时 Polyfill 三种手段配合）。

### 2.2 文档对象模型（DOM）

文档对象模型（DOM，Document Object Model）是针对 XML 但经过扩展用于 HTML 的应用程序编程接口（API，Application Programming Interface）。DOM 把整个页面映射为一个多层节点结构。HTML 或 XML 页面中的每个组成部分都是某种类型的节点，这些节点又包含着不同类型的数据。看下面这个 HTML 页面：

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>示例页面</title>
  </head>
  <body>
    <h1>Hello World</h1>
    <p>这是一段<strong>带强调</strong>的文字。</p>
  </body>
</html>
```

在 DOM 中，这个页面可以表示为一棵分层的节点树：

```text
document
└── html
    ├── head
    │   ├── meta
    │   └── title
    │       └── "示例页面"（文本节点）
    └── body
        ├── h1
        │   └── "Hello World"（文本节点）
        └── p
            ├── "这是一段"（文本节点）
            ├── strong
            │   └── "带强调"（文本节点）
            └── "的文字。"（文本节点）
```

通过 DOM 创建这个表示文档的树形图，开发人员获得了控制页面内容和结构的主动权。借助 DOM 提供的 API，开发人员可以轻松自如地删除、添加、替换或修改任何节点。

用代码观察这棵树：

```js
const h1 = document.querySelector('h1');
console.log(h1.nodeName);        // 输出 "H1"
console.log(h1.parentNode.nodeName); // 输出 "BODY"
console.log(h1.firstChild.nodeValue); // 输出 "Hello World"

// 修改节点内容
h1.textContent = '你好，DOM';
console.log(document.querySelector('h1').textContent); // 输出 "你好，DOM"
```

#### 2.2.1 为什么要使用 DOM

在 Internet Explorer 4 和 Netscape Navigator 4 分别支持的不同形式的 DHTML（Dynamic HTML）基础上，开发人员首次无需重新加载网页，就可以修改其外观和内容了。然而，DHTML 在给 Web 技术发展带来巨大进步的同时，也带来了巨大的问题。由于 Netscape 和微软在开发 DHTML 方面各持己见，过去那个只编写一个 HTML 页面就能够在任何浏览器中运行的时代结束了。

对开发人员而言，如果想继续保持 Web 跨平台的天性，就必须额外多做一些工作。而人们真正担心的是，如果不对 Netscape 和微软加以控制，Web 开发领域就会出现技术上两强割据、浏览器不兼容的局面。此时，负责制定 Web 通信标准的 W3C（World Wide Web Consortium，万维网联盟）开始着手规划 DOM。

#### 2.2.2 DOM 级别

DOM1 级（DOM Level 1）于 1998 年 10 月成为 W3C 的推荐标准。DOM1 级由两个模块组成：DOM 核心（DOM Core）和 DOM HTML。其中，DOM 核心规定的是如何映射基于 XML 的文档结构，以便简化对文档中任意部分的访问和操作。DOM HTML 模块则在 DOM 核心的基础上加以扩展，添加了针对 HTML 的对象和方法。

> 注意：DOM 并不只是针对 JavaScript 的，很多别的语言也都实现了 DOM。不过，在 Web 浏览器中，基于 ECMAScript 实现的 DOM 的确已经成为 JavaScript 这门语言的一个重要组成部分。

如果说 DOM1 级的目标主要是映射文档的结构，那么 DOM2 级的目标就要宽泛多了。DOM2 级在原来 DOM 的基础上又扩充了（DHTML 一直都支持的）鼠标和用户界面事件、范围、遍历（迭代 DOM 文档的方法）等细分模块，而且通过对象接口增加了对 CSS（Cascading Style Sheets，层叠样式表）的支持。DOM1 级中的 DOM 核心模块也经过扩展开始支持 XML 命名空间。

DOM2 级引入了下列新模块，也给出了众多新型和新接口的定义：

- **DOM 视图（DOM Views）**：定义了跟踪不同文档（例如，应用 CSS 之前和之后的文档）视图的接口；
- **DOM 事件（DOM Events）**：定义了事件和事件处理的接口；
- **DOM 样式（DOM Style）**：定义了基于 CSS 为元素应用样式的接口；
- **DOM 遍历和范围（DOM Traversal and Range）**：定义了遍历和操作文档树的接口。

DOM3 级则进一步扩展了 DOM，引入了以统一方式加载和保存文档的方法——在 DOM 加载和保存（DOM Load and Save）模块中定义；新增了验证文档的方法——在 DOM 验证（DOM Validation）模块中定义。DOM3 级也对 DOM 核心进行了扩展，开始支持 XML 1.0 规范，涉及 XML Infoset、XPath 和 XML Base。

> 注意：在阅读 DOM 标准的时候，可能会看到 DOM0 级（DOM Level 0）的字眼。实际上，DOM0 级标准是不存在的；所谓 DOM0 级只是 DOM 历史坐标中的一个参照点而已。具体说来，DOM0 级指的是 Internet Explorer 4.0 和 Netscape Navigator 4.0 最初支持的 DHTML。今天口语里说的“DOM0 事件”，通常指 `element.onclick = fn` 这种直接赋值的事件处理方式，以区别于 `addEventListener` 的“DOM2 事件”。

#### 2.2.3 其他 DOM 标准

除了 DOM 核心和 DOM HTML 接口之外，另外几种语言还发布了只针对自己的 DOM 标准。下面列出的语言都是基于 XML 的，每种语言的 DOM 标准都添加了特定语言相关的新方法和新接口：

- SVG（Scalable Vector Graphic，可伸缩矢量图）1.0；
- MathML（Mathematical Markup Language，数学标记语言）1.0；
- SMIL（Synchronized Multimedia Integration Language，同步多媒体集成语言）。

还有一些语言也开发了自己的 DOM 实现，例如 Mozilla 的 XUL（XML User Interface Language，XML 用户界面语言）。但是，只有上面列出的几种语言是 W3C 的推荐标准。

#### 2.2.4 Web 浏览器对 DOM 的支持

在 DOM 标准出现了一段时间之后，Web 浏览器才开始实现它。微软在 IE5 中首次尝试实现 DOM，但直到 IE5.5 才算是真正支持 DOM1 级。在随后的 IE6 和 IE7 中，微软都没有引入新的 DOM 功能，而到了 IE8 才对以前 DOM 实现中的 bug 进行了修复。

Netscape 直到 Netscape 6（Mozilla 0.6.0）才开始支持 DOM。在 Netscape 7 之后，Mozilla 把开发中心转向了 Firefox 浏览器。Firefox 3 完全支持 DOM1 级，几乎完全支持 DOM2 级，甚至还支持 DOM3 级的一部分。（Mozilla 开发团队的目标是构建与标准 100% 兼容的浏览器，而他们的努力也得到了回报。）

目前，支持 DOM 已经成为了浏览器开发商的首要目标，主流浏览器每次发布新版本都会改进对 DOM 的支持。

### 2.3 浏览器对象模型（BOM）

Internet Explorer 3 和 Netscape Navigator 3 有一个共同的特色，那就是支持可以访问和操作浏览器窗口的浏览器对象模型（BOM，Browser Object Model）。开发人员使用 BOM 可以控制浏览器显示的页面以外的部分。而 BOM 真正与众不同的地方（也是经常导致问题的地方），还是它作为 JavaScript 实现的一部分但却没有相关的标准。这个问题在 HTML5 中得到了解决，HTML5 致力于把很多 BOM 功能写入正式规范。HTML5 发布后，很多关于 BOM 的困惑烟消云散。

从根本上讲，BOM 只处理浏览器窗口和框架；但人们习惯上也把所有针对浏览器的 JavaScript 扩展算作 BOM 的一部分。下面就是一些这样的扩展：

- 弹出新浏览器窗口的功能；
- 移动、缩放和关闭浏览器窗口的功能；
- 提供浏览器详细信息的 navigator 对象；
- 提供浏览器所加载页面的详细信息的 location 对象；
- 提供用户显示器分辨率详细信息的 screen 对象；
- 对 cookies 的支持；
- 像 XMLHttpRequest 和 IE 的 ActiveXObject 这样的自定义对象。

由于没有 BOM 标准可以遵循，因此每个浏览器都有自己的实现。虽然也存在一些事实标准，例如要有 window 对象和 navigator 对象等，但每个浏览器都会为这两个对象乃至其他对象定义自己的属性和方法。现在有了 HTML5，BOM 实现的细节有望朝着兼容性越来越高的方向发展。

一个典型的 BOM 结构（层级关系）如下：

```text
window（全局对象，浏览器窗口）
├── document   —— 当前文档，属于 DOM 的入口
├── location   —— 当前 URL，可读写实现跳转
├── navigator  —— 浏览器/用户代理信息
├── screen     —— 显示器信息
├── history    —— 会话历史栈
├── frames     —— 框架集合
├── alert / confirm / prompt
└── setTimeout / setInterval / requestAnimationFrame
```

```js
// 读取当前位置并跳转
console.log(window.location.href);   // 例如 "https://example.com/a?b=1"
console.log(location.pathname);      // 例如 "/a"
location.assign('/login');           // 跳转到 /login，保留历史记录

// navigator 上的信息（现代浏览器中已不再用于可靠的能力判断）
console.log(navigator.userAgent);
console.log(navigator.language);     // 例如 "zh-CN"

// 历史记录后退（等价于点浏览器后退按钮）
history.back();
```

## 三、JavaScript 版本

作为 Netscape“继承人”的 Mozilla 公司，是目前唯一还在沿用最初的 JavaScript 版本编号序列的浏览器开发商。在 Netscape 将源代码交给开源的 Mozilla 项目的时候，JavaScript 在浏览器中的最后一个版本号是 1.3。（如前所述，1.4 版是只针对服务器的实现。）后来，随着 Mozilla 基金会继续开发 JavaScript，添加新的特性、关键字和语法，JavaScript 的版本号继续递增。

实际上，这套编号方案源自“Firefox 4 将内置 JavaScript 2.0”这一共识。因此，2.0 版本之前每个递增的版本号，表示的是相应实现与 JavaScript 2.0 开发目标还有多大的距离。虽然原计划是这样，但 JavaScript 的这种发展速度让这个计划不再可行。目前，JavaScript 2.0 还没有实现目标。

> 实践提示：在日常开发中，不要试图通过 `navigator.userAgent` 里的“JavaScript 1.x”版本号判断语言能力——它既不准确也不可靠。判断能力应采用特性检测（feature detection），例如 `if ('fetch' in window)`。

## 四、典型示例：特性检测与宿主环境探测

下面这段代码把 ECMAScript / DOM / BOM 三层的能力检测方式集中在一起示范：

```js
// 1) 语言层（ECMAScript）：判断语法/内置对象是否存在
const hasPromise = typeof Promise === 'function';
const hasMap = typeof Map === 'function';
console.log('Promise:', hasPromise, 'Map:', hasMap);

// 2) DOM 层：判断接口是否存在
const supportsQuerySelector = 'querySelector' in document;
const supportsClassList = 'classList' in document.createElement('div');
console.log('querySelector:', supportsQuerySelector,
            'classList:', supportsClassList);

// 3) BOM 层：判断宿主提供的对象是否存在
const supportsFetch = typeof fetch === 'function';
const supportsLocalStorage = (function () {
  try {
    const k = '__probe__';
    window.localStorage.setItem(k, '1');
    window.localStorage.removeItem(k);
    return true;
  } catch (e) {
    return false; // 隐私模式或被禁用时会抛异常
  }
})();
console.log('fetch:', supportsFetch, 'localStorage:', supportsLocalStorage);
```

输出示例（现代浏览器）：

```text
Promise: true Map: true
querySelector: true classList: true
fetch: true localStorage: true
```

说明：第 3 段对 `localStorage` 用 `try-catch` 包裹，是因为某些环境下访问存储对象本身就会抛异常，仅用 `'localStorage' in window` 判断不够稳妥。

## 五、常见问题与注意事项

1. **JavaScript 与 Java 无关**。名字相似是商业决策的结果，语言本身差异巨大，不要因为“会 Java”就把 JavaScript 当成 Java 的子集来写。
2. **“JavaScript 版本号”不能用来判断能力**。JavaScript 1.x 的版本序列属于历史遗留；判断特性请用特性检测，判断 DOM/BOM 支持请查目标浏览器兼容矩阵。
3. **ECMAScript 不等于 JavaScript**。ECMAScript 只是语言核心，DOM/BOM 是宿主附加的部分。Node.js 实现了 ECMAScript，但没有浏览器意义上的 DOM；浏览器里也没有 Node 的 `fs`、`process`（部分同名对象如 `process` 并不存在）。
4. **“DOM0”不是一个标准**。它是历史参照点，代码里不存在 `document.levels[0]` 这样的东西。
5. **标准版本以具体版本为准**。ES5 之后标准按年发布，某个 API（例如 `Array.prototype.flat`、`Object.fromEntries`、可选链 `?.`）在旧引擎上可能不可用，需要转译或 Polyfill，务必以实际目标环境验证。
6. **BOM 一直没有完整标准**。虽然 HTML5 收录了一部分，但仍有不少行为（如窗口尺寸字段、弹窗拦截策略）因浏览器而异，跨浏览器代码要做防御性处理。

## 六、小结

JavaScript 是一种专为与网页交互而设计的脚本语言，由下列三个不同的部分组成：

- ECMAScript，由 ECMA-262 定义，提供核心语言功能；
- 文档对象模型（DOM），提供访问和操作网页内容的方法和接口；
- 浏览器对象模型（BOM），提供与浏览器交互的方法和接口。

JavaScript 的这三个组成部分，在当前主流浏览器（IE、Firefox、Chrome、Safari 和 Opera）中得到了不同程度的支持。其中，所有浏览器对 ECMAScript 第 3 版的支持大体上都还不错，而对 ECMAScript 5 的支持程度越来越高，但对 DOM 的支持则彼此相差比较多。对已经正式纳入 HTML5 标准的 BOM 来说，尽管各浏览器都实现了某些众所周知的共同特性，但其他特性还是会因浏览器而异。

从历史角度看，JavaScript 的演进路线非常清晰：先是作为浏览器里的输入验证小工具，然后因为浏览器大战而分裂出 JavaScript 与 JScript 两个分支，接着由 ECMA 标准化为 ECMAScript 统一了语言核心，最后由 W3C 制定 DOM 标准、HTML5 收纳 BOM 特性，才逐步形成了今天“标准先行、实现跟进”的格局。理解这条脉络，有助于判断哪些 API 是“标准稳定、可以放心用”的，哪些是“历史遗留、需要小心对待”的。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax%20%E4%B8%8E%20comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom%20%E6%89%A9%E5%B1%95.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2%20%E5%92%8C%20dom3.md)
