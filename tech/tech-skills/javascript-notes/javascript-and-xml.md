---
title: JavaScript<JavaScript 与 XML>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<JavaScript 与 XML>

> **一句话**：浏览器端的 XML 处理只有三件事——`DOMParser` 把字符串变文档、`XMLSerializer` 把文档变回字符串、`document.evaluate()` 用 XPath 查节点；传输层早已让位给 JSON，但读老系统、解析 RSS/Office 文档仍然离不开它。

曾几何时，XML 一度称为存储和通过因特网传输结构化数据的标准。透过 XML 的发展，能够清晰地看到 Web 技术发展的轨迹。DOM 规范的制定，不仅是为了方便在 Web 浏览器中使用 XML，也是为了在桌面及服务器应用程序中处理 XML 数据。此前，由于浏览器无法解析 XML 数据，很多开发人员都要动手编写自己的 XML 解析器。而自从 DOM 出现后，所有浏览器都内置了对 XML 的原生支持（XML DOM），同时也提供了一系列相关的技术支持。

## 一、背景：为什么浏览器要懂 XML

在 2000 年前后，XML 是企业级应用交换数据的默认选择：SOAP Web Service、RSS/Atom 订阅、配置文件、Office 文档格式（OOXML）都建立在 XML 之上。于是“浏览器能不能直接处理 XML”变成了一个刚需问题。

早期浏览器的做法各不相同：

- **IE**：很早就通过 ActiveX 控件（`Microsoft.XMLDOM`、`MSXML2.DOMDocument`）提供 XML 文档对象，并且额外提供了 `selectNodes()`、`selectSingleNode()`、`transformNode()` 这类 IE 专有方法。
- **其他浏览器**：走 W3C DOM 路线，通过 `document.implementation.createDocument()` 创建 XML 文档，通过 `DOMParser` 解析字符串，通过 `XMLSerializer` 序列化回字符串。

W3C 随后把 XPath 与 XSLT 也纳入 DOM 规范（DOM Level 3 XPath、DOM Level 3 XSLT），现代浏览器基本都实现了 `document.evaluate()` 与 `XSLTProcessor`。

需要提前说明的是：**在 Web 传输层面，XML 已经基本让位给 JSON**（详见同目录的 JSON 笔记）。但 XML DOM、XPath、XSLT 在以下场景仍然有用：处理第三方系统返回的 XML（银行、政务、老旧 Web Service）、解析 RSS/Atom、解析 Office 文档、读取 SVG 与 XHTML 等 XML 家族文档。因此这部分知识并未过时，只是使用频率下降了。

## 二、浏览器对 XML DOM 的支持

### 2.1 XML 文档对象的结构

XML 文档与 HTML 文档共享同一套 DOM 接口：`document` 仍然是根节点（`nodeType` 为 9），其下有唯一的 `documentElement`（根元素），元素节点、文本节点、注释节点的处理方式与 HTML 完全一致。区别在于：

- XML 文档没有“隐式”元素，必须显式声明命名空间。
- XML 文档中的空白文本节点（换行、缩进）通常会被保留，因此遍历时必须过滤 `nodeType === 3 && nodeValue.trim() === ""` 的节点。
- 查询时不能使用 `getElementById()` 之外的 HTML 专有便利方法（早期部分实现甚至不支持 `getElementById`），一般用 `getElementsByTagName()` 或 XPath。

```javascript
// 创建一个空的 XML 文档
// 参数一：命名空间 URI（无命名空间传 null）
// 参数二：根元素的限定名
// 参数三：文档类型声明（通常传 null）
var doc = document.implementation.createDocument(null, "root", null);

var root = doc.documentElement;          // <root/>
var child = doc.createElement("item");   // 创建元素
child.appendChild(doc.createTextNode("第一条"));
root.appendChild(child);

console.log(root.tagName);               // "root"
console.log(root.firstChild.nodeValue);  // "第一条"
```

```text
一份 XML 文档对应的 DOM 树（含容易忽略的空白文本节点）

document (nodeType = 9)
└─ documentElement: <root> (nodeType = 1)
     ├─ #text  "\n  "                (nodeType = 3, 缩进产生的空白)
     ├─ <item id="1"> (nodeType = 1)
     │    ├─ @id = "1"                (特性节点, 通过 getAttribute 读)
     │    └─ #text "苹果"             (nodeType = 3)
     ├─ #text  "\n  "                (nodeType = 3)
     └─ <item id="2"> (nodeType = 1)
          ├─ @id = "2"
          └─ #text "香蕉"

childNodes  → 上面所有节点（含 #text 空白）
children    → 只有 <item> 两个元素（XML 文档支持情况以具体版本为准）
XPath //item → 只有 <item> 两个元素，天然跳过空白
```

图解说明：

- XML 文档与 HTML 文档共用同一套 DOM 接口，差别在于 XML 保留了换行缩进产生的空白文本节点，遍历时必须自己过滤。
- 特性（`@id`）不是元素的子节点，它挂在元素的属性集合上，所以 `childNodes` 里看不到它。
- 这张树也解释了为什么 XPath 比 `getElementsByTagName()` 好用：路径表达式天然只匹配元素，不会被空白节点干扰。

### 2.2 解析字符串：DOMParser

要把一段 XML 字符串变成文档对象，标准做法是使用 `DOMParser`：

```javascript
var parser = new DOMParser();
var xml = '<root><item id="1">苹果</item><item id="2">香蕉</item></root>';

// 第二个参数是 MIME 类型，处理 XML 一般写 "text/xml"
var doc = parser.parseFromString(xml, "text/xml");

var items = doc.getElementsByTagName("item");
console.log(items.length);              // 2
console.log(items[0].textContent);      // "苹果"
console.log(items[1].getAttribute("id")); // "2"
```

**解析失败怎么办？** 当字符串不是合法 XML 时，`parseFromString()` 不会抛异常，而是返回一个包含 `<parsererror>` 元素的文档（不同浏览器的错误元素命名空间可能不同），所以必须自己检查：

```javascript
var doc = new DOMParser().parseFromString("<root><item></root>", "text/xml");

var err = doc.getElementsByTagName("parsererror");
if (err.length > 0) {
  console.error("XML 解析失败：", err[0].textContent);
} else {
  console.log("解析成功");
}
```

在 IE8 及更早版本中没有 `DOMParser`，需要使用 ActiveX 对象：

```javascript
// 仅 IE8 及更早版本需要
function parseXMLInOldIE(xml) {
  var doc = new ActiveXObject("Microsoft.XMLDOM"); // 也可能是 "MSXML2.DOMDocument"
  doc.async = false;                                // 同步加载
  doc.loadXML(xml);
  // 加载完成后通过 readyState 与 onreadystatechange 判断
  if (doc.readyState === 4) {
    if (doc.parseError.errorCode !== 0) {
      throw new Error("XML 解析失败：" + doc.parseError.reason);
    }
    return doc;
  }
}
```

`loadXML()` 是 IE 专有的同步加载方法，标准浏览器中不存在，写跨浏览器代码时用能力检测区分即可。

```mermaid
flowchart TD
    A[拿到 XML 字符串] --> B{来源可靠吗?}
    B -->|网络/用户输入| C[先看 Content-Type 与前若干字符]
    B -->|本地可信| D[new DOMParser]
    C --> D
    D --> E[parseFromString str, 'text/xml']
    E --> F{抛异常了吗?}
    F -->|抛了| G[按异常处理]
    F -->|没抛| H{文档里有 parsererror 元素吗?}
    H -->|有| I[解析失败: 读 parsererror 文本]
    H -->|没有| J[解析成功: 拿 documentElement]
    J --> K[用 getElementsByTagName 或 XPath 查询]
    K --> L[遍历并渲染, 输出用 textContent]
```

图解说明：

- `parseFromString()` **不抛异常**是最大的坑：失败时返回的仍是一个合法文档，只是里面塞了个 `<parsererror>`，不检查就会拿到「看起来正常、实际没数据」的文档。
- 所以判断解析成败的唯一可靠手段是查 `getElementsByTagName("parsererror")`（不同浏览器该元素的命名空间可能不同）。
- 流程末端的 `textContent` 是安全底线：XML 来自外部时，把内容当 HTML 插入等于开了一个注入入口。

```text
XML 处理的完整往返

   字符串                                  文档对象
'<root>...</root>'  ──DOMParser──>   document
                     parseFromString      │
                                          │ getElementsByTagName
                                          │ document.evaluate (XPath)
                                          │ createElement / appendChild
                                          ▼
'<root>...</root>'  <──XMLSerializer──  修改后的 document
                     serializeToString
       │
       └── 注意: 序列化只忠实还原节点树, 不做缩进美化,
           也不保证属性顺序与原文一致
```

图解说明：

- 浏览器端 XML 处理就是一个「字符串 ⇄ 文档树」的往返，`DOMParser` 与 `XMLSerializer` 是两个方向上的唯一标准入口。
- 文档树上的所有操作（查询、增删改）都发生在中间那段，序列化只是把结果写回字符串。
- 序列化不会美化输出，也不会保留原文的书写风格，需要美观输出时应交给专门的格式化工具。

### 2.3 序列化：XMLSerializer

反向操作是把文档对象写回字符串：

```javascript
var doc = document.implementation.createDocument(null, "root", null);
var root = doc.documentElement;

var item = doc.createElement("item");
item.setAttribute("id", "1");
item.appendChild(doc.createTextNode("苹果"));
root.appendChild(item);

var serializer = new XMLSerializer();
var xml = serializer.serializeToString(doc);
console.log(xml);
// 输出形如：<root><item id="1">苹果</item></root>
```

序列化结果会带有命名空间声明（如果元素设置了 `xmlns`），并且不保证格式美观——它只是忠实地还原节点树，不会做缩进。需要美化输出时，应交给专门的格式化工具或模板引擎。

### 2.4 遍历 XML 节点树的通用写法

拿到 XML 文档后，最常见的操作是递归遍历。下面这段代码演示了如何正确处理元素节点、文本节点与空白节点，这也是理解 XML DOM 与 HTML DOM 差异的最佳切入点：

```javascript
function walk(node, depth) {
  // 只处理元素节点与有内容的文本节点，忽略注释、空白与文档节点
  if (node.nodeType === 1) {                       // ELEMENT_NODE
    console.log("  ".repeat(depth) + "<" + node.nodeName + ">");
    for (var i = 0; i < node.attributes.length; i++) {
      var attr = node.attributes[i];
      console.log("  ".repeat(depth + 1) + "@" + attr.name + "=" + attr.value);
    }
  } else if (node.nodeType === 3) {                // TEXT_NODE
    var text = node.nodeValue.trim();
    if (text !== "") {
      console.log("  ".repeat(depth) + text);
    }
  }

  // 递归处理子节点
  var children = node.childNodes;
  for (var j = 0; j < children.length; j++) {
    walk(children[j], depth + 1);
  }
}

var doc = new DOMParser().parseFromString(
  '<root><item id="1">苹果</item></root>', "text/xml"
);
walk(doc.documentElement, 0);
// 输出：
// <root>
//   <item>
//     @id=1
//     苹果
```

三个关键点：`nodeType` 区分节点种类（元素为 1、文本为 3、注释为 8、文档为 9）；`childNodes` 是**所有**子节点（含文本），而 `children` 只包含元素子节点（XML 文档上的支持情况以具体版本为准）；文本节点必须 `trim()` 后判断是否为空，否则缩进会产生大量空行。

### 2.5 加载外部 XML 文件

除了字符串，常见的来源是服务器上的 XML 文件。在现代浏览器中，直接用 `fetch()` / `XMLHttpRequest` 取回文本再用 `DOMParser` 解析是推荐做法：

```javascript
fetch("data.xml")
  .then(function (res) { return res.text(); })
  .then(function (text) {
    var doc = new DOMParser().parseFromString(text, "text/xml");
    console.log(doc.getElementsByTagName("item").length);
  });
```

在 IE 的 ActiveX 方案中则是 `doc.load("data.xml")`，它会异步加载，因此必须等 `readyState` 变为 4 或监听 `onreadystatechange` 后再读取数据。无论哪种方式，**跨域加载 XML 都会受到同源策略限制**，需要服务端配置 CORS。

## 三、XPath：在 XML 中查询节点

### 3.1 XPath 是什么

XPath（XML Path Language）是一种在 XML 文档中定位节点的查询语言，它用路径表达式描述节点之间的关系，比 `getElementsByTagName()` 强大得多。常用表达式：

| 表达式 | 含义 |
| --- | --- |
| `/root/item` | 根元素下名为 item 的子元素（绝对路径） |
| `//item` | 文档中任意位置的 item 元素（后代搜索） |
| `//item[@id="1"]` | 带属性过滤 |
| `//item[1]` | 第一个 item（XPath 索引从 1 开始） |
| `//item/text()` | item 的文本节点 |
| `//*[@class="x"]` | 任意元素名，属性匹配 |
| `count(//item)` | 节点数量 |
| `/root/item[position() < 3]` | 位置过滤 |

除了路径与谓词，XPath 还提供了一批内置函数和“轴（axis）”，它们决定了表达式能走多远、能做什么判断：

| 类别 | 示例 | 含义 |
| --- | --- | --- |
| 节点函数 | `name(.)`、`local-name(.)` | 当前节点的名字（带/不带命名空间前缀） |
| 字符串函数 | `concat(a, b)`、`contains(a, b)`、`substring()` | 字符串拼接、包含判断、截取 |
| 数值函数 | `count(//item)`、`sum(//price)`、`floor()`、`ceiling()` | 计数、求和、取整 |
| 布尔函数 | `not(.)`、`true()`、`false()` | 逻辑取反与常量 |
| 轴 | `ancestor::`、`descendant::`、`following-sibling::`、`preceding::` | 按节点关系方向定位 |

其中 `sum()` 与 `contains()` 在实际报表类需求中非常实用，例如 `//item[contains(name, "果")]` 可以做模糊匹配，`sum(//price)` 可以直接求总价。注意这些函数都属于 XPath 1.0，浏览器实现也是 1.0，**不支持 XPath 2.0 的序列、循环等高级特性**。

```text
用同一份文档看 XPath 路径「匹配到谁」

<root>                          ← /  (文档根)
  <item id="1">苹果</item>       ← /root/item[1]
  <item id="2">香蕉</item>       ← /root/item[2]
  <order>
    <item id="3">榴莲</item>     ← //item 也能匹配到（后代）
  </order>
</root>

/root/item        只匹配前两个（直接子元素）        → 2 个
//item            匹配全部三个（任意深度）          → 3 个
//item[@id="2"]   带谓词过滤                        → 1 个
//item[1]         注意: 谓词位置 = 该父节点下的第 1 个
                  /root/item[1] → 苹果
                  //item[1]     → 每层各自取第 1 个，可能返回多个！
//item/text()     取文本节点而不是元素
count(//item)     返回数字 3
```

图解说明：

- `/` 是绝对路径（从文档根出发），`//` 是后代搜索（任意深度），这是两者最容易被混淆的差别。
- `[1]` 这类位置谓词的作用域是「当前父节点下」，所以 `//item[1]` 往往返回不止一个节点，与「全局第一个」直觉相反。
- 索引从 1 开始是 XPath 的约定，`//item[0]` 匹配不到任何东西——这是从 JavaScript 数组转过来最常见的错误。

```mermaid
flowchart LR
    A[XPath 表达式] --> B{想拿到什么?}
    B -->|一个节点| C[FIRST_ORDERED_NODE_TYPE<br/>读 singleNodeValue]
    B -->|一组节点, 要边遍历边改文档| D[ORDERED_NODE_SNAPSHOT_TYPE<br/>snapshotLength + snapshotItem]
    B -->|一组节点, 只读遍历| E[ORDERED_NODE_ITERATOR_TYPE<br/>iterateNext]
    B -->|数量| F[NUMBER_TYPE<br/>读 numberValue]
    B -->|文本| G[STRING_TYPE<br/>读 stringValue]
    B -->|真/假| H[BOOLEAN_TYPE<br/>读 booleanValue]
    C --> I[命名空间? 第三个参数传 nsResolver]
    D --> I
    E --> I
```

图解说明：

- 结果类型选错会直接读不到值：例如用快照类型去读 `singleNodeValue` 得到的是 `undefined`。
- 只要需要修改文档就必须用快照类型，迭代器在遍历过程中被修改会抛异常。
- 命名空间解析器是第三个参数，文档带默认 `xmlns` 时不传就什么都匹配不到——这是 XPath 头号坑。

### 3.2 document.evaluate()

DOM Level 3 XPath 定义了 `document.evaluate()`，它是现代浏览器中的标准入口：

```javascript
var doc = new DOMParser().parseFromString(
  '<root><item id="1">苹果</item><item id="2">香蕉</item></root>',
  "text/xml"
);

// 参数依次为：XPath 表达式、上下文节点、命名空间解析器、结果类型、已有结果
var result = doc.evaluate("//item", doc, null, XPathResult.ORDERED_NODE_SNAPSHOT_TYPE, null);

console.log(result.snapshotLength);          // 2
for (var i = 0; i < result.snapshotLength; i++) {
  var node = result.snapshotItem(i);         // 取第 i 个节点
  console.log(node.getAttribute("id"), node.textContent);
}
// 输出：
// 1 苹果
// 2 香蕉
```

`XPathResult` 常用的结果类型常量（值为整数）：

| 常量 | 值 | 说明 |
| --- | --- | --- |
| `ANY_TYPE` | 0 | 由实现自动选择合适类型 |
| `NUMBER_TYPE` | 1 | 数字 |
| `STRING_TYPE` | 2 | 字符串 |
| `BOOLEAN_TYPE` | 3 | 布尔值 |
| `UNORDERED_NODE_ITERATOR_TYPE` | 4 | 无序节点迭代器 |
| `ORDERED_NODE_ITERATOR_TYPE` | 5 | 有序节点迭代器 |
| `UNORDERED_NODE_SNAPSHOT_TYPE` | 6 | 无序节点快照 |
| `ORDERED_NODE_SNAPSHOT_TYPE` | 7 | 有序节点快照 |
| `ANY_UNORDERED_NODE_TYPE` | 8 | 任意单个节点 |
| `FIRST_ORDERED_NODE_TYPE` | 9 | 第一个节点 |

取单个节点或标量结果时用对应属性：

```javascript
// 单个节点：singleNodeValue
var first = doc.evaluate("//item[@id='2']", doc, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null);
console.log(first.singleNodeValue.textContent);   // "香蕉"

// 计数：numberValue
var count = doc.evaluate("count(//item)", doc, null, XPathResult.NUMBER_TYPE, null);
console.log(count.numberValue);                   // 2

// 字符串：stringValue
var text = doc.evaluate("string(//item[1])", doc, null, XPathResult.STRING_TYPE, null);
console.log(text.stringValue);                    // "苹果"
```

迭代器类型（4、5）通过 `iterateNext()` 逐个取节点，**迭代过程中不能修改文档**，否则会抛出异常；需要边遍历边修改时应当使用快照类型（6、7）。

### 3.3 命名空间问题

当 XML 使用了默认命名空间时，`//item` 这样的表达式匹配不到任何东西——XPath 匹配的是“本地名 + 命名空间 URI”，而默认命名空间不属于任何前缀。解决办法是提供命名空间解析器（第三个参数）：

```javascript
var xml =
  '<root xmlns="http://example.com/ns"><item>苹果</item></root>';
var doc = new DOMParser().parseFromString(xml, "text/xml");

// 第三个参数是一个函数：接收前缀，返回命名空间 URI
function nsResolver(prefix) {
  if (prefix === "ns") {
    return "http://example.com/ns";
  }
  return null;
}

var result = doc.evaluate(
  "//ns:item", doc, nsResolver, XPathResult.FIRST_ORDERED_NODE_TYPE, null
);
console.log(result.singleNodeValue.textContent);  // "苹果"
```

浏览器还提供了 `document.createNSResolver(node)` 来生成解析器，但在默认命名空间场景下通常需要手动构造。命名空间是 XPath 最容易踩坑的地方，写表达式前先确认文档是否带 `xmlns`。

```text
默认命名空间为什么会「查不到东西」

文档:  <root xmlns="http://example.com/ns"><item>苹果</item></root>

节点的真实身份 = 命名空间 URI + 本地名
  <item> 的身份 = ( "http://example.com/ns", "item" )

不带前缀的 XPath 表达式，命名空间是「空」
  //item  →  想找 ( "", "item" )        ✗ 匹配不到任何节点
  //ns:item → 想找 ( URI, "item" )      ✓ 必须靠 nsResolver 把 ns 映射到 URI

  nsResolver("ns") ──> "http://example.com/ns"
```

图解说明：

- XPath 匹配的是「URI + 本地名」这一对，而不是眼睛看到的标签名，所以默认命名空间下的元素永远匹配不上无前缀表达式。
- 默认命名空间没有前缀可写，必须自己造一个前缀并在第三个参数里把它映射到真实 URI。
- 排查「XPath 一直返回 0 个」的顺序是：先看文档有没有 `xmlns`，再看前缀映射对不对，最后才怀疑表达式本身。

### 3.4 IE 的专有写法

IE8 及更早版本不支持 `document.evaluate()`，但提供了两个非常好用的方法：

```javascript
// 仅 IE8 及更早版本
var doc = new ActiveXObject("Microsoft.XMLDOM");
doc.loadXML('<root><item id="1">苹果</item></root>');

var nodes = doc.selectNodes("//item");            // 返回节点集合
var node = doc.selectSingleNode("//item[@id='1']"); // 返回单个节点

console.log(nodes.length);                        // 1
console.log(node.text);                           // "苹果"（IE 用 text 而非 textContent）
```

由于 `selectNodes()` 比早期 DOM 标准的 XPath 接口更简洁，很多老代码都直接用它；跨浏览器代码里则需要同时实现两套分支。

## 四、XSLT：把 XML 转换成其他格式

### 4.1 XSLT 是什么

XSLT（Extensible Stylesheet Language Transformations）用于把一份 XML 文档转换成另一份文档（通常是 HTML，也可以是另一份 XML 或纯文本）。它的工作方式是“模板匹配”：在样式表里写若干 `<xsl:template match="...">`，引擎自上而下扫描源文档，匹配到节点就套用模板。

一份最小的样式表：

```xml
<?xml version="1.0"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:output method="html"/>

  <!-- 匹配根节点，生成 HTML 骨架 -->
  <xsl:template match="/">
    <html>
      <body>
        <h2>水果清单</h2>
        <ul>
          <!-- 对所有 item 元素套用下面的模板 -->
          <xsl:apply-templates select="root/item"/>
        </ul>
      </body>
    </html>
  </xsl:template>

  <!-- 匹配 item 元素 -->
  <xsl:template match="item">
    <li><xsl:value-of select="."/></li>
  </xsl:template>
</xsl:stylesheet>
```

`match="/"` 表示匹配文档根节点，这是必须写的入口模板；`<xsl:value-of select="."/>` 输出当前节点的字符串值。

### 4.2 在浏览器中使用 XSLTProcessor

现代浏览器实现了 DOM Level 3 XSLT，核心是 `XSLTProcessor`：

```javascript
// 1. 准备源文档与样式表文档
var xmlDoc = new DOMParser().parseFromString(
  '<root><item>苹果</item><item>香蕉</item></root>', "text/xml"
);
var xslDoc = new DOMParser().parseFromString(xslText, "text/xml");

// 2. 导入样式表
var processor = new XSLTProcessor();
processor.importStylesheet(xslDoc);

// 3a. 转换成完整文档
var resultDoc = processor.transformToDocument(xmlDoc);

// 3b. 或者转换成文档片段，便于直接插入页面
var fragment = processor.transformToFragment(xmlDoc, document);
document.getElementById("container").appendChild(fragment);
```

`XSLTProcessor` 还提供 `setParameter(namespaceURI, localName, value)`、`getParameter()`、`removeParameter()`、`clearParameters()`、`reset()` 等方法，用于在运行时向样式表传参。参数的具体写法与 `xsl:param` 的命名空间有关，使用时以具体版本为准。

```mermaid
flowchart TD
    A[源 XML 文档] --> C[XSLTProcessor]
    B[XSLT 样式表<br/>xsl:stylesheet] --> D[importStylesheet]
    D --> C
    C --> E[引擎自上而下扫描源文档]
    E --> F{节点匹配哪个 xsl:template?}
    F -->|match='/'| G[生成 HTML 骨架]
    F -->|match='item'| H[生成 li, 用 value-of 取值]
    G --> I[apply-templates 递归套用子模板]
    I --> H
    H --> J{用哪种输出?}
    J -->|完整文档| K[transformToDocument<br/>返回 Document]
    J -->|片段插入页面| L[transformToFragment<br/>返回 DocumentFragment]
    K --> M[需要再序列化成字符串才能写入页面]
    L --> N[直接 appendChild 到容器]
```

图解说明：

- XSLT 是「模板匹配」驱动而不是「顺序执行」驱动：引擎扫描源文档，碰到哪个节点就套用对应的 `xsl:template`。
- `match="/"` 是必须写的入口模板，缺了它整份样式表就没有起点。
- 选 `transformToFragment` 可以省掉序列化再插入的一步，实际项目里更常用。

```mermaid
flowchart LR
    A[今天要处理 XML?] --> B{是接口数据交换?}
    B -->|是| C[用 JSON, 别用 XML]
    B -->|否| D{数据源是?}
    D -->|RSS/Atom 订阅| E[DOMParser + XPath]
    D -->|老 SOAP/银行接口| E
    D -->|Office 文档 OOXML| E
    D -->|SVG / XHTML| F[当普通 DOM 操作即可]
    D -->|配置文件| G{需要注释/命名空间?}
    G -->|需要| H[保留 XML]
    G -->|不需要| C
    E --> I[解析后立刻查 parsererror]
```

图解说明：

- XML 今天的定位是「对接既有 XML 系统」和「解析文档型格式」，凡是新做的数据交换接口都应优先选 JSON。
- RSS、SOAP、OOXML 这三类是仍然必须读 XML 的典型场景，且它们的命名空间往往都不为空。
- 无论走哪条分支，「解析后立刻检查 `parsererror`」都是不可省的一步。

### 4.3 IE 的专有写法

IE8 及更早版本没有 `XSLTProcessor`，但提供了一步到位的 `transformNode()`：

```javascript
// 仅 IE8 及更早版本
var xmlDoc = new ActiveXObject("Microsoft.XMLDOM");
xmlDoc.loadXML('<root><item>苹果</item></root>');

var xslDoc = new ActiveXObject("Microsoft.XMLDOM");
xslDoc.load("style.xsl");

var html = xmlDoc.transformNode(xslDoc);   // 返回转换后的字符串
document.getElementById("container").innerHTML = html;
```

由于浏览器间 API 差异巨大，实际项目里做 XSLT 转换通常有两种选择：要么在服务端完成转换（更常见，也更容易保证一致性），要么在浏览器端引入统一封装的库。

### 4.4 现实中的定位

必须强调：**XSLT 在现代前端开发中已经很少使用**。原因有三：

1. 主流数据交换格式变成了 JSON，JSON 转视图有大量成熟的模板/框架方案。
2. XSLT 的学习成本高、调试困难，浏览器实现之间差异不小。
3. XSLT 1.0 功能有限（不支持自定义函数、日期处理等），而 XSLT 2.0/3.0 在浏览器中基本没有落地。

因此本节的价值主要在于“读懂老系统的代码”和“必要时能在浏览器里完成一次性转换”，不建议在新项目里主动选择它。

## 五、综合示例：解析并渲染一份商品清单

把前面的知识点串起来，下面是一个“取 XML → 解析 → 用 XPath 查询 → 渲染成表格”的完整流程。示例中的错误处理、来源校验和空白节点过滤都是真实项目里必须写的部分。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8" />
  <title>XML 解析示例</title>
</head>
<body>
  <table id="list">
    <thead><tr><th>ID</th><th>名称</th><th>价格</th></tr></thead>
    <tbody></tbody>
  </table>

  <script>
    var tbody = document.querySelector("#list tbody");

    function showError(message) {
      // 用 textContent 而不是 innerHTML，避免把外部内容当 HTML 解析
      var row = document.createElement("tr");
      var cell = document.createElement("td");
      cell.colSpan = 3;
      cell.textContent = message;
      row.appendChild(cell);
      tbody.appendChild(row);
    }

    function render(doc) {
      // 1. 检查解析错误
      if (doc.getElementsByTagName("parsererror").length > 0) {
        showError("XML 格式有误，无法解析");
        return;
      }

      // 2. 用 XPath 取出所有 price 大于 10 的 item，按文档顺序返回快照
      var result = doc.evaluate(
        "//item[price > 10]", doc, null, XPathResult.ORDERED_NODE_SNAPSHOT_TYPE, null
      );

      if (result.snapshotLength === 0) {
        showError("没有符合条件的商品");
        return;
      }

      // 3. 遍历快照生成表格行
      for (var i = 0; i < result.snapshotLength; i++) {
        var item = result.snapshotItem(i);
        var row = document.createElement("tr");

        var cells = [
          item.getAttribute("id"),
          item.getElementsByTagName("name")[0].textContent,
          item.getElementsByTagName("price")[0].textContent
        ];

        cells.forEach(function (text) {
          var td = document.createElement("td");
          td.textContent = text;      // 同样使用 textContent
          row.appendChild(td);
        });

        tbody.appendChild(row);
      }
    }

    // 4. 取回文本并解析
    var xml =
      '<root>' +
      '  <item id="1"><name>苹果</name><price>8</price></item>' +
      '  <item id="2"><name>榴莲</name><price>35</price></item>' +
      '  <item id="3"><name>蓝莓</name><price>25</price></item>' +
      '</root>';

    render(new DOMParser().parseFromString(xml, "text/xml"));
  </script>
</body>
</html>
```

输出说明：表格中只出现“榴莲 35”和“蓝莓 25”两行，“苹果 8”因为价格未超过 10 而被 XPath 表达式过滤掉。

这个例子体现了几条实践原则：**解析后立刻检查错误**、**用快照而不是迭代器以便安全遍历**、**用 `textContent` 输出外部数据以避免注入**、以及**把查询逻辑（XPath）与渲染逻辑（DOM 操作）分开**，这样即使数据源换成 JSON，渲染部分也不用改。

## 六、常见问题与注意事项

1. **解析失败不会抛异常**。`DOMParser.parseFromString()` 返回的是带 `<parsererror>` 的文档，必须显式检查，否则会拿到一个“看起来正常、实际上没有数据”的文档。
2. **默认命名空间会让 XPath 全部落空**。表达式里的前缀必须通过命名空间解析器映射到真实 URI。
3. **空白文本节点**。XML 中缩进和换行会变成文本节点，遍历时用 `nodeType` 过滤，或用 XPath 精确匹配元素。
4. **IE 专有 API 不要在现代浏览器里使用**。`selectNodes()`、`transformNode()`、`loadXML()` 都只在旧版 IE 的 ActiveX 对象上存在，务必配合能力检测。
5. **`textContent` 与 `text`**。标准 DOM 用 `textContent`，IE 的 XML 文档对象用 `text` 属性，跨浏览器代码需要兼容两者。
6. **XPath 索引从 1 开始**。`//item[0]` 匹配不到任何东西，与 JavaScript 数组的 0 基索引不同。
7. **迭代器结果不能边遍历边修改**。需要修改文档时请使用快照类型（`ORDERED_NODE_SNAPSHOT_TYPE`）。
8. **跨域限制**。加载远程 XML 同样受同源策略约束，需要服务端配合（代理或 CORS）。
9. **XML 解析器与 HTML 解析器不同**。把 HTML 字符串交给 `DOMParser` 用 `"text/xml"` 解析会因为未闭合标签等原因直接失败；解析 HTML 请用 `"text/html"`（现代浏览器支持）或 `innerHTML`。
10. **安全风险**。不要把不可信来源的 XML 直接 `innerHTML` 到页面，XSLT 样式表同样应当来自可信源。

## 七、小结

- 浏览器对 XML 的支持来自 W3C DOM 规范：**`document.implementation.createDocument()`** 创建文档，**`DOMParser`** 解析字符串，**`XMLSerializer`** 序列化回字符串；三者构成了浏览器端 XML 处理的基本闭环。
- **XPath** 提供了远比 `getElementsByTagName()` 强大的查询能力，标准入口是 **`document.evaluate()`**，结果类型由 `XPathResult` 常量决定；旧版 IE 使用 `selectNodes()` / `selectSingleNode()`。
- **XSLT** 用样式表把 XML 转换成 HTML 或其他格式，标准入口是 **`XSLTProcessor`**（`importStylesheet()` + `transformToDocument()` / `transformToFragment()`），旧版 IE 使用 `transformNode()`。
- 这些技术诞生于 XML 时代，今天更多用于兼容老系统、解析 RSS/Office 文档等场景；**新项目的数据交换请优先选择 JSON**。
- 实际编写跨浏览器 XML 代码时，最需要注意的三点是：解析错误检测、命名空间、以及 IE 专有 API 的隔离。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
