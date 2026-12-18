---
title: JavaScript<E4Xa>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<E4Xa>

> **一句话**：E4X 把 XML 提升为语言的原生类型，让「写 XML 像写对象字面量、查 XML 像读属性」；它是 ECMA-357 的可选扩展，今天几乎无人支持，但作为「语言级文档模型」的设计案例仍然值得理解。

## 一、背景：E4X 是怎么来的

2002 年，由 BEA Systems 为首的几家公司建议为 ECMAScript 增加一项扩展，以便在这门语言中添加原生的 XML 支持。2004 年 6 月，E4X（ECMAScript for XML）以 ECMA-357 标准的形式发布；2005 年 12 月又发布了修订版。E4X 本身不是一门语言，它只是 ECMAScript 语言的可选扩展。就其本身而言，E4X 为处理 XML 定义了新的语法，也定义了特定于 XML 的对象。

在 E4X 之前，JavaScript 处理 XML 只有两条路：

1. **通过 DOM**：`XMLHttpRequest.responseXML` 拿到文档后，用 `getElementsByTagName()`、`childNodes` 逐层遍历。这套 API 冗长、面向节点而不是面向数据，写一个「取第三个订单的金额」要写好几层循环。
2. **把 XML 当字符串**：`responseText` 加正则或字符串切割。这种做法脆弱、容易出错，还要自己处理转义与实体。

E4X 的思路是**把 XML 提升为语言的原生类型**：像写对象字面量一样写 XML，像访问属性一样访问元素与特性，像数组一样遍历结果。

```js
// E4X：直接用字面量创建 XML，并像访问对象属性一样访问节点
var order = <order id="1001">
              <item name="book" price="59"/>
              <item name="pen" price="5"/>
            </order>;

order.item[0].@name;        // "book"
order.item.length();        // 2
order.item.(@price > 10);   // 过滤出 price > 10 的条目
```

**与 JSON 的定位差异**：JSON 解决的是「数据交换」，E4X 解决的是「XML 文档的编程模型」。今天前后端交互几乎都用 JSON，E4X 的价值主要体现在**历史系统、配置文档、SOAP/RSS 等以 XML 为一等公民的场景**，以及理解「把文档结构内建到语言里」这一设计思路。

## 二、核心概念与原理

### 2.1 三种新类型

E4X 为 ECMAScript 引入了三个与 XML 相关的类型：

| 类型 | 含义 |
| --- | --- |
| `XML` | **单个** XML 节点（元素、文本、注释、处理指令、特性等都是 XML 对象） |
| `XMLList` | **一组** XML 对象的有序列表（结果集） |
| `Namespace` | 命名空间对象 |
| `QName` | 带命名空间的限定名对象 |

关键点：**XMLList 与 XML 并不是「集合 vs 元素」那么简单**。在 E4X 中，「一个元素」与「只有一个元素的列表」在行为上非常接近——访问 `x.item` 得到 XMLList，即使只有一个匹配项；而 `x.item[0]` 才是单个 XML。这一点在写判断时要格外小心：

```js
var doc = <root><item>only one</item></root>;

typeof doc.item;          // "xml"
doc.item.length();        // 1（XMLList 的长度）
doc.item[0].toString();   // "only one"
```

**输出说明**：`typeof` 对 XML 与 XMLList 都返回 `"xml"`，所以不能靠 `typeof` 区分二者；判断数量要用 `length()`，取单个要用下标。

```mermaid
flowchart TD
    A[一段 E4X 代码里的值] --> B{typeof 是什么?}
    B -->|总是 "xml"| C{instanceof 谁?}
    C -->|XMLList| D["一组节点<br/>length() 看数量<br/>可 for each 遍历"]
    C -->|XML| E["单个节点<br/>nodeKind() 看种类"]
    D --> F{有几项?}
    F -->|0 项| G[空列表: 取下标得到 undefined]
    F -->|1 项| H[仍然要写 [0] 才是 XML]
    F -->|多项| I[下标或谓词再筛选]
    E --> J{是元素吗?}
    J -->|是| K[有子元素 / 特性 / 文本]
    J -->|不是| L[可能是 text / comment<br/>processing-instruction / attribute]
    H --> M[只有下标取值才落到单个 XML]
```

图解说明：

- `typeof` 对两者都返回 `"xml"`，这是 E4X 最反直觉的一点：区分只能靠 `instanceof` 和「有没有 `length()` 语义」。
- `x.item` 永远是 XMLList，哪怕只有一个匹配项，所以「取第一个」必须写成 `x.item[0]`。
- 单个节点内部再靠 `nodeKind()` 区分元素、文本、注释、处理指令与特性。

### 2.2 字面量语法

E4X 的 XML 字面量直接写在代码里，不需要引号：

```js
// 元素字面量
var book = <book><title>JavaScript</title></book>;

// 带特性
var item = <item id="1" qty="3"/>;

// 文本内容
var greeting = <msg>Hello, world!</msg>;

// 注释、处理指令与 CDATA
var misc = <root>
             <!-- 这是注释 -->
             <?pi target?>
             <![CDATA[ 原始文本 <不解析> ]]>
           </root>;
```

**规则与注意点**：

- 字面量中的内容由 XML 解析器按 XML 规则解析，特殊字符需按 XML 实体转义（`&lt;`、`&amp;` 等）；
- 表达式可以嵌入到字面量中，用大括号包裹：

```js
var name = "Nicholas";
var greeting = <msg>Hello, {name}!</msg>;
greeting.toString();     // "Hello, Nicholas!"
```

- 字面量是**编译期**构造的，因此书写非法 XML（如标签不匹配）会导致脚本**语法错误**（无法通过解析），而不是运行时异常。

```text
一份 XML 字面量在引擎眼里是什么

源码:   var order = <order id="1001">
                       <item name="book" price="59"/>
                       <item name="pen"  price="5"/>
                     </order>;

编译期: XML 解析器按 XML 规则解析这段「无引号代码」
        ├─ 标签必须匹配, 特殊字符要写实体 (&lt; &amp; ...)
        ├─ 不合法 → 直接语法错误, 脚本根本不执行
        └─ 合法   → 生成 XML 对象, 挂到变量 order 上

运行时对象:
  order            ──> XML  (nodeKind = "element", name = order)
    ├─ @id         ──> XML  (nodeKind = "attribute", 值 "1001")
    ├─ item        ──> XMLList (2 项)
    │    ├─ [0]    ──> XML  <item name="book" price="59"/>
    │    │    ├─ @name  "book"
    │    │    └─ @price "59"
    │    └─ [1]    ──> XML  <item name="pen" price="5"/>
    │         ├─ @name  "pen"
    │         └─ @price "5"
    └─ (空白文本节点是否保留, 由 XML.ignoreWhitespace 决定)

嵌入表达式:
  <msg>Hello, {name}!</msg>   →  花括号内按 JS 求值后写回文档
```

图解说明：

- 字面量里的内容走的是 XML 规则而不是 JS 规则，所以实体转义、标签闭合都按 XML 要求来，非法写法在**编译期**就失败。
- 特性（`@id`）与子元素（`item`）在对象模型里是并列的访问入口，这就是为什么 `order.@id` 和 `order.item` 语法形式一致。
- `{表达式}` 是字面量与普通 JS 代码之间的桥，动态内容靠它注入；但用户输入直接拼进来会破坏文档结构。

### 2.3 访问元素、特性与后代

E4X 的访问语法与对象属性访问高度统一：

| 语法 | 含义 |
| --- | --- |
| `x.item` | 所有名为 `item` 的**直接子元素**（XMLList） |
| `x.*` | 所有直接子元素（通配符） |
| `x..item` | 所有名为 `item` 的**后代元素**（含子、孙……） |
| `x..*` | 所有后代元素 |
| `x.@id` | 名为 `id` 的**特性** |
| `x.@*` | 所有特性 |
| `x.child("item")` | 等价于 `x.item`，按名称取子元素 |
| `x.children()` | 全部子节点（含文本、注释等） |

```js
var doc = <root>
            <user id="1"><name>张三</name></user>
            <user id="2"><name>李四</name></user>
          </root>;

doc.user.length();          // 2
doc.user[0].@id;            // "1"
doc.user[0].name.toString();// "张三"
doc..name.length();         // 2（后代遍历）
doc..name[1].toString();    // "李四"
doc.user[0].@*.length();    // 1（该元素上所有特性的数量）
```

**输出说明**：依次得到 2、`1`、`张三`、2、`李四`、1。注意 `doc..name` 用的是「后代」操作符 `.`，它把整棵子树都算上，这正是 E4X 相比 DOM 最省事的地方。

```text
访问语法与「在树上走多远」的对照

文档:  <root>
         <user id="1"><name>张三</name></user>
         <user id="2"><name>李四</name></user>
       </root>

语法            走多远            匹配结果
---------------------------------------------------------------
doc.user        直接子元素        2 个 <user>
doc.*           全部直接子元素    2 个 <user>(通配)
doc..name       全部后代          2 个 <name>(跨层!)
doc..*          全部后代元素      4 个
doc.user[0].@id 特性              "1"
doc.user[0].@*  该元素全部特性    1 个
doc.child("item") 等价于 doc.item  按名取子元素
doc.children()  全部子节点        含文本/注释, 不只是元素

DOM 里要写递归才能做到的事, E4X 一行:
  「找出所有 name 元素的文本」 →  doc..name
  「找出 id=1 的 user」        →  doc.user.(@id == "1")
```

图解说明：

- `.` 与 `..` 的差别就是「直接子」与「任意后代」，等价于 XPath 的 `/` 与 `//`。
- `@` 前缀专用于特性，`@*` 一次取全部特性，这是它与 XPath 最像也最顺手的地方。
- `children()` 返回的是**全部子节点**（含文本与注释），与只含元素的 `x.*` 不同，做「数一数有几个元素」时别用错。

### 2.4 节点类型与内容判断

`nodeKind()` 返回节点的种类，用于区分同一个对象到底是元素、文本还是注释：

```js
var node = <root>text</root>;
node.nodeKind();              // "element"
node.children()[0].nodeKind();// "text"

var c = <root><!-- hi --></root>;
c.children()[0].nodeKind();   // "comment"

var p = <root><?target data?></root>;
p.children()[0].nodeKind();   // "processing-instruction"
```

常见的 `nodeKind()` 返回值：`"element"`、`"text"`、`"comment"`、`"processing-instruction"`、`"attribute"`。

与之配套的判断方法还有：

- `hasSimpleContent()`：是否只包含文本（无子元素）；
- `hasComplexContent()`：是否包含子元素；
- `contains(other)`：是否包含某个节点；
- `copy()`：返回深拷贝。

### 2.5 字符串化：`toString()` 与 `toXMLString()`

这两个方法的区别是初学者最容易踩的坑：

```js
var xml = <root><item>Hello</item></root>;

xml.toString();       // "Hello"（只取文本内容，忽略标记）
xml.toXMLString();    // "<root><item>Hello</item></root>"（完整序列化）
```

- `toString()`：返回 XML 对象的**字符串值**（对元素而言，是其所有文本内容拼接的结果）；
- `toXMLString()`：返回**完整的 XML 序列化文本**（包含标签与特性）。

当 XML 对象被用在需要字符串的上下文（如字符串拼接、`alert()`）时会自动调用 `toString()`，因此很容易在「想输出标记」的地方得到「只有文本」的结果。要输出完整 XML，务必显式调用 `toXMLString()`。

```text
toString() 与 toXMLString() —— 以及 XML / XMLList 的差异

对象                    toString()              toXMLString()
-------------------------------------------------------------
<root><item>Hello</item></root>
  (单个 XML)            "Hello"                 "<root><item>Hello</item></root>"

<item>a</item><item>b</item>
  (XMLList)             "ab"(各项文本拼接)       "<item>a</item><item>b</item>"

<root/>  空元素         ""                      "<root/>"

上下文自动转换:
  alert(xml)            → 走 toString()   → 只有文本, 标记全丢
  "" + xml              → 走 toString()   → 同上
  JSON.stringify?       → 取决于序列化实现, 不要指望

记住: 想要「带标签的完整文本」永远显式写 toXMLString()
```

图解说明：

- 两个方法名字接近但语义完全不同：一个是「字符串值」（文本），一个是「序列化结果」（标记）。
- XMLList 的 `toString()` 会把各项文本直接拼接起来，既不是 JSON 数组也不是完整文档，最容易产生意外输出。
- 隐式字符串转换无处不在（拼接、`alert`、模板字符串），所以「输出标记」这件事必须显式声明，不能靠上下文。

### 2.6 命名空间

XML 命名空间用于区分同名但属于不同词汇表的元素。E4X 提供了字面量声明与 `default xml namespace` 指令：

```js
// 在字面量中声明命名空间
var doc = <root xmlns="http://example.com/ns">
            <item>value</item>
          </root>;

doc.namespace().uri;   // "http://example.com/ns"

// 访问带前缀的元素
var x = <ns:root xmlns:ns="http://example.com/ns"><ns:item/></ns:root>;
x.ns::item;            // 用 "前缀::名称" 访问
```

**命名空间相关的成员**：

| 成员 | 说明 |
| --- | --- |
| `name()` | 返回节点的 QName |
| `localName()` | 本地名（不含前缀） |
| `prefix()` | 前缀 |
| `uri()` | 命名空间 URI |
| `namespace()` | 命名空间对象 |
| `setName(qname)` | 修改节点名 |
| `setNamespace(ns)` | 修改命名空间 |
| `setLocalName(name)` | 修改本地名 |
| `addNamespace(ns)` / `removeNamespace(ns)` | 增删命名空间声明 |

**注意**：命名空间一旦参与比较，「同名」就变成了「同 URI + 同本地名」。直接按 `localName` 比较会忽略命名空间差异，在混合词汇表文档中可能取到意外节点；编写选择逻辑时应使用带命名空间的匹配（`ns::name`）或显式判断 `uri()`。

### 2.7 过滤（谓词）

这是 E4X 最有表达力的部分：在访问路径上直接写过滤条件。

```js
var doc = <orders>
            <order id="1" total="120"/>
            <order id="2" total="30"/>
            <order id="3" total="200"/>
          </orders>;

// 按特性过滤
var big = doc.order.(@total > 100);
big.length();                 // 2
big[0].@id;                   // "1"

// 按子元素内容过滤
var names = <root><user><name>张三</name></user><user><name>李四</name></user></root>;
var found = names.user.(name.toString() == "李四");
found.length();               // 1

// 下标过滤
doc.order[0].@id;             // "1"
```

**输出说明**：第一个过滤按 `total > 100` 取出两条订单；第二个按子元素 `name` 的文本取出唯一匹配项。

**注意**：过滤表达式里的比较是**按 XML 规范定义的比较规则**进行的，特性值是字符串，与数字比较时会发生类型转换；写复杂条件时要明确期望的类型，必要时用 `Number()`、`parseInt()` 显式转换，避免「`"100" > 90`」这类难以察觉的陷阱。

### 2.8 遍历

E4X 扩展了 `for each...in` 循环，用于**遍历值**（而 `for...in` 遍历的是**键名**）：

```js
var doc = <root><item>a</item><item>b</item></root>;

// 遍历值
for each (var it in doc.item) {
  console.log(it.toString());     // "a"、"b"
}

// 遍历键名
for (var key in doc.item) {
  console.log(key);               // "0"、"1"
}
```

**输出说明**：第一个循环打印 `a`、`b`；第二个打印下标字符串 `0`、`1`。

### 2.9 修改 XML

XML 对象是可变的，常用修改方式：

```js
var doc = <root><item id="1"/></root>;

// 修改特性
doc.item[0].@id = "2";

// 追加子元素
doc.appendChild(<item id="3"/>);

// 在指定位置插入
doc.insertChildBefore(<item id="0"/>, doc.item[0]);

// 替换 / 删除
doc.replace("item", <item id="9"/>);     // 用新节点替换全部名为 item 的子元素
delete doc.item[0];                      // 删除第 0 个 item

// 整体替换子节点
doc.setChildren(<newContent/>);

doc.toXMLString();                        // 查看结果
```

**要点**：

- 赋值给特性或元素时，E4X 会自动创建缺失的中间结构（例如给不存在的子元素赋值会自动创建它）；
- `delete` 删除的是节点而不是置空；
- 修改是**就地生效**的，不需要像 DOM 那样手动插入回文档树——这也是它相对 DOM 的巨大便利。

### 2.10 类型判断与转换

```js
var x = <root/>;

typeof x;                  // "xml"
x instanceof XML;          // true
x instanceof XMLList;      // false

var list = <item/><item/>;
list instanceof XMLList;   // true
list.length();             // 2

// 从字符串构造 XML
var fromStr = new XML("<root><a/></root>");
var fromStr2 = XML("<root/>");           // 不带 new 也可以

// XMLList 构造函数
var empty = new XMLList();
```

**输出说明**：`typeof` 对 XML 一律返回 `"xml"`，区分 XML 与 XMLList 要靠 `instanceof`。

**其他全局函数**：`isXMLName(str)` 用于判断一个字符串是否是合法的 XML 名称（用于动态构造节点名时的合法性校验）。

### 2.11 全局设置

`XML` 构造函数的静态属性用于控制解析与序列化行为：

| 属性 | 作用 |
| --- | --- |
| `XML.ignoreComments` | 解析时是否忽略注释 |
| `XML.ignoreProcessingInstructions` | 解析时是否忽略处理指令 |
| `XML.ignoreWhitespace` | 解析时是否忽略空白文本节点 |
| `XML.prettyPrinting` | 序列化时是否美化输出（换行缩进） |
| `XML.prettyIndent` | 美化输出的缩进字符数 |

```js
XML.ignoreWhitespace = true;
var doc = <root>
            <item/>
          </root>;
doc.children().length();    // 忽略空白后只剩 1 个子元素
```

**注意**：这些是**全局**设置，会影响整个脚本中所有 XML 的解析与序列化，应在初始化阶段统一设置，不要在业务逻辑中途随意改动。

### 2.12 与 DOM 操作的对照

把同一件事用 DOM 与 E4X 两种方式写出来，能直观看出 E4X 的表达力优势：

| 操作 | DOM 写法 | E4X 写法 |
| --- | --- | --- |
| 取第一个 `item` 的 `id` 特性 | `doc.getElementsByTagName("item")[0].getAttribute("id")` | `doc.item[0].@id` |
| 取所有 `item` | `doc.getElementsByTagName("item")` | `doc.item` |
| 取所有后代 `name` | 需要手写递归遍历 | `doc..name` |
| 按条件过滤 | 需要自己循环 + 判断 + 收集数组 | `doc.item.(@price > 10)` |
| 追加子元素 | `parent.appendChild(document.createElement("item"))` 并逐个设置特性 | `doc.appendChild(<item id="3"/>)` |
| 输出完整 XML | `new XMLSerializer().serializeToString(doc)` | `doc.toXMLString()` |

**关键差异**：

- DOM 面向**节点**（Node），E4X 面向**数据**（XML / XMLList）；前者更通用（可用于 HTML），后者在 XML 场景下更简洁。
- DOM 的查询是「先取集合、再逐个判断」，E4X 的查询是「把条件写进路径」；因此 E4X 的过滤天然可组合，例如 `doc.order.(@total > 100).item` 可以直接链式书写。
- DOM 修改节点必须手动插入文档树，E4X 修改就地生效，不需要「插入」这一步。
- 反过来，DOM 的优势在于**所有环境都支持**、且与 HTML 页面共用同一套 API；E4X 只能作用于 XML，且引擎支持极为有限。

```mermaid
flowchart LR
    A[同一个需求<br/>取 price>10 的条目] --> B[DOM 写法]
    A --> C[E4X 写法]
    B --> B1[getElementsByTagName 拿集合]
    B1 --> B2[for 循环遍历]
    B2 --> B3[getAttribute 转数字判断]
    B3 --> B4[push 进结果数组]
    B4 --> B5[再遍历结果数组渲染]
    C --> C1["doc.item.(@price > 10)"]
    C1 --> C2[直接得到 XMLList]
    C2 --> C3[for each 遍历渲染]
    D[修改节点] --> E[DOM: 创建 + 设置 + appendChild<br/>必须手动插入文档树]
    D --> F[E4X: doc.item[0].@id = '2'<br/>就地生效]
```

图解说明：

- DOM 的思路是「先取集合、再逐个判断、最后自己收集」，E4X 的思路是「把条件写进路径」，表达力差距主要体现在这一步。
- DOM 的修改必须手动把节点插回文档树，E4X 的赋值就地生效，这省掉了大量样板代码。
- 但 DOM 换来的是通用性：同一套 API 能处理 HTML 文档，且所有现代环境都支持——工程上这一点远胜过表达力。

## 三、典型示例：处理一份订单 XML

```js
var order = <order id="1001" customer="张三">
              <item sku="A1" qty="2" price="59.00"/>
              <item sku="B2" qty="1" price="5.00"/>
              <item sku="C3" qty="10" price="1.50"/>
            </order>;

// 1. 基本访问
console.log("订单号：", order.@id);              // "1001"
console.log("条目数：", order.item.length());     // 3

// 2. 过滤：数量大于 1 的条目
var bulk = order.item.(@qty > 1);
console.log("大宗条目数：", bulk.length());       // 2
for each (var it in bulk) {
  console.log(it.@sku, "数量", it.@qty);
}

// 3. 计算总额
var total = 0;
for each (var it in order.item) {
  total += Number(it.@qty) * Number(it.@price);
}
console.log("总额：", total.toFixed(2));          // "138.00"

// 4. 修改：给订单加一个备注节点
order.appendChild(<note>加急</note>);
console.log(order.toXMLString());

// 5. 序列化输出
console.log(order.toXMLString());
```

**输出说明**：依次打印订单号 `1001`、条目数 `3`、大宗条目数 `2` 及两条明细（`A1` 数量 2、`C3` 数量 10）、总额 `138.00`（2×59.00 + 1×5.00 + 10×1.50 = 118 + 5 + 15 = 138），最后打印包含 `<note>加急</note>` 的完整 XML 文本。

## 四、E4X 的支持现状与替代方案

### 4.1 支持现状

- E4X 是 **ECMAScript 的可选扩展**，不是核心语言的一部分，因此实现它的引擎不多；
- **Firefox** 曾长期提供 E4X 支持（自 Firefox 1.5 起），但后续版本已将其移除，具体移除版本以 Mozilla 官方发布说明为准；
- **ActionScript 3**（Flash/Flex）实现了 E4X，这使它在富客户端与 Flex 时代广泛使用；
- 其他主流浏览器（Chrome、Safari 等）基本未提供 E4X 支持，具体以各引擎的文档与实测为准；
- 部分服务端 JS 引擎（如历史上的 Rhino）也曾提供支持，但整体上该特性已进入「历史」阶段。

**结论**：**不要在新项目中依赖 E4X**。若维护老代码遇到 `xml` 字面量语法，需要在支持 E4X 的引擎中运行，或改写为下列替代方案。

### 4.2 现代替代方案

| 需求 | 替代方案 |
| --- | --- |
| 解析 XML 字符串 | `new DOMParser().parseFromString(str, "text/xml")` |
| 序列化 XML | `new XMLSerializer().serializeToString(doc)` |
| 查询节点 | `querySelector()` / `querySelectorAll()`、或 XPath `document.evaluate()` |
| 遍历与修改 | 标准 DOM API（`childNodes`、`setAttribute`、`appendChild`） |
| 数据交换 | 优先使用 JSON（`JSON.parse()` / `JSON.stringify()`） |

```js
// 现代写法：DOMParser + querySelectorAll
var parser = new DOMParser();
var doc = parser.parseFromString(xmlString, "text/xml");

var items = doc.querySelectorAll("item");
items.forEach(function (item) {
  console.log(item.getAttribute("sku"), item.getAttribute("qty"));
});

// 解析失败检查（各浏览器报错形式不一致，需兼容处理）
if (doc.getElementsByTagName("parsererror").length > 0) {
  console.error("XML 解析失败");
}
```

**输出说明**：与 E4X 版本相比，DOM 版本更冗长，但它是所有现代浏览器都支持的标准方案。

```mermaid
mindmap
  root((E4X 的今天))
    曾支持过
      Firefox 早期版本
      ActionScript 3 / Flex
      部分服务端引擎如 Rhino
    现实约束
      ECMA-357 可选扩展
      不支持引擎里直接语法错误
      必须与普通脚本拆分文件
      现代浏览器基本移除
    替代方案
      解析 → DOMParser
      序列化 → XMLSerializer
      查询 → querySelectorAll / XPath
      遍历修改 → 标准 DOM API
      数据交换 → JSON
    保留价值
      语言级文档模型的设计案例
      读懂老代码与 Flex 遗留项目
```

图解说明：

- E4X 的「退出历史」不是技术失败，而是「XML 不再是 Web 传输主角」与「可选扩展维护成本」共同作用的结果。
- 它在不支持的引擎里表现为**语法错误**而非运行时失败，这意味着混用时必须把含字面量的代码拆到独立文件。
- 替代方案的映射是一一对应的：E4X 的每个便利操作都有标准 DOM 的等价物，只是更冗长。

## 五、常见问题与注意事项

1. **E4X 不是 ECMAScript 核心特性**：写含 XML 字面量的脚本在不支持的引擎中会直接**语法错误**，而不是运行时失败——这意味着代码无法通过解析阶段，混用时必须拆分到独立文件。
2. **`toString()` 与 `toXMLString()` 不要混用**：前者只给文本，后者给完整标记。
3. **`x.item` 得到的是 XMLList**：即使只有一个匹配项，判断「有没有」应看 `length()`，取单个要下标。
4. **命名空间会改变「同名」的含义**：比较时要用限定名或同时比较 `uri()`。
5. **特性值都是字符串**：做数值运算必须显式转换。
6. **全局设置（`XML.ignoreWhitespace` 等）影响全脚本**：应在初始化时统一设定。
7. **字面量中的非法 XML 会导致语法错误**：动态拼接 XML 时应先校验，或改用 `new XML(str)`（运行时解析，失败时抛异常，可捕获）。
8. **动态构造节点名**要校验合法性，可用 `isXMLName()`。
9. **不要把用户输入直接拼进 XML 字面量或字符串**：会破坏文档结构，造成注入风险；应通过 DOM 或转义处理。
10. **现代浏览器不支持**：跨环境运行前必须确认引擎支持情况，以具体版本的文档与实测为准。
11. **XMLList 与 XML 的方法大多同名**：`length()`、`toString()`、`toXMLString()` 在两者上都存在，但语义略有差异（例如列表的 `toString()` 会把各项的文本拼接起来），切换类型时要注意观察实际输出。
12. **不要把 E4X 当作 HTML 操作工具**：它只处理 XML 文档；要在页面里增删 HTML 元素，仍应使用标准 DOM API。

## 六、小结

- E4X 是 2002 年提出、2004 年 6 月以 ECMA-357 标准发布、2005 年 12 月修订的 ECMAScript **可选扩展**，目的是给这门语言加上原生的 XML 支持。
- 它引入了 `XML`、`XMLList`、`Namespace`、`QName` 等类型与 XML 字面量语法，让「创建、查询、过滤、修改、序列化 XML」像操作普通对象一样自然。
- 核心语法要点：字面量、`x.item` / `x.*` / `x..item` / `x.@id`、谓词过滤 `x.item.(@price > 10)`、`for each...in` 遍历、`toXMLString()` 序列化。
- 命名空间、类型判断（`typeof` 均为 `"xml"`，区分靠 `instanceof`）、全局解析设置是需要重点理解的机制。
- 支持面很窄（历史上主要是 Firefox 与 ActionScript 3），现代浏览器已不再提供；**新项目请使用 `DOMParser` + DOM/选择符 API，或直接采用 JSON**。
- 把它当作「语言级文档模型」的一个经典设计案例来理解，仍然有价值：它展示了把领域数据结构内建进语言能换来多大的表达力。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
