---
title: JavaScript<JSON>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<JSON>

> **一句话**：JSON 是 JavaScript 对象字面量的严格子集——解析用 `JSON.parse`（必须包 try-catch）、序列化用 `JSON.stringify`（要清楚哪些值会被静默丢掉），大整数用字符串传、不要拿它当通用深拷贝。

曾经有一段时间，XML 是互联网上传输结构化数据的事实标准。Web 服务的第一次浪潮很大程度上都是建立在 XML 之上的，突出的特点是服务器与服务器间通信。然而，业界一直不乏质疑 XML 的声音。不少人认为 XML 过于烦琐、冗长。为解决这个问题，也涌现了一些方案。不过，Web 的发展方向已经改变了。

## 一、背景：JSON 是如何取代 XML 的

早期 Web Service 大量使用 XML（SOAP、WSDL、RSS），一份数据要写成 `<name>张三</name>` 这样成对出现的标签，传输体积大、解析成本高。开发者社区提出过若干替代方案（例如 YAML、协议缓冲区、以及基于 HTTP 的轻量 RPC），但最终胜出的是 JSON。

JSON（JavaScript Object Notation，JavaScript 对象表示法）由 Douglas Crockford 在 2001 年前后提出，它的设计目标非常直接：

1. **语法是 JavaScript 对象字面量的子集**，因此浏览器端解析它几乎是零成本。
2. **足够简单**，任何语言都能在几百行代码内实现解析器。
3. **文本格式**，可以直接用于 HTTP 传输与人工阅读。

2006 年前后，JSON 正式成为 IETF 规范（RFC 4627），后来由 RFC 8259 取代并成为 ECMA-404 标准。今天，JSON 已经是 REST API、前端与后端通信、配置文件（`package.json`、`tsconfig.json` 等）以及日志格式的默认选择。

与 XML 相比，JSON 的优势在于体积小、解析快、无需额外命名空间等复杂机制；劣势是缺少注释、缺少 Schema 校验能力（需要 JSON Schema 等外部规范补充）、对数字精度没有明确约束。

| 维度 | XML | JSON |
| --- | --- | --- |
| 表达同一份数据 | 标签成对出现，体积大 | 键值对，体积小 |
| 解析方式 | 需要 XML 解析器（DOM/SAX） | `JSON.parse()`，浏览器原生支持 |
| 属性与元素 | 支持属性、混合内容 | 只有键值对 |
| 命名空间 | 完整支持 | 不支持（用嵌套键或前缀约定） |
| 注释 | 支持 | 不支持 |
| Schema 校验 | DTD / XSD | 依赖 JSON Schema 等外部规范 |
| 查询能力 | XPath | 无（需转成对象后自行遍历） |
| 典型场景 | 文档、配置、Office 文件、老系统 | 接口数据、前后端通信、配置文件 |

**取舍结论**：传输结构化数据优先用 JSON；需要表达文档结构、混合内容、命名空间，或必须与既有 XML 系统对接时才用 XML。两者并不互斥，一个系统里同时出现（例如 JSON 接口 + XML 配置文件）是常见现象。

## 二、JSON 语法

### 2.1 三类结构

JSON 的值只有六种形态，且不包含任何 JavaScript 特有的运行时特性：

- **简单值**：字符串（必须用双引号）、数值、布尔值（`true` / `false`）、`null`。
- **对象**：`{ "键": 值 }` 的无序集合，键必须是**双引号字符串**，键与值之间用冒号分隔，成员之间用逗号分隔。
- **数组**：`[ 值, 值 ]` 的有序列表，元素可以是任意 JSON 值。

```json
{
  "name": "张三",
  "age": 30,
  "isMember": true,
  "nickname": null,
  "tags": ["JavaScript", "前端"],
  "address": {
    "city": "北京",
    "zip": "100000"
  },
  "orders": [
    { "id": 1, "amount": 99.5 },
    { "id": 2, "amount": 120 }
  ]
}
```

```text
JSON 的语法结构（只有六种值，两种容器）

                    value
        ┌─────────────┴──────────────┐
     简单值                        容器
  ┌────┼────┬────┬────┐         ┌───┴────┐
string number true false null  object   array
  │       │                    │        │
"..."   123/1.5/-2e3       { "键": value }  [ value, value ]

object: 键必须是双引号字符串, 成员用逗号分隔, 键值用冒号
array : 元素是任意 value, 有序, 用逗号分隔

上面那份示例的树形展开:

{ } 根对象
├─ "name"     : string   "张三"
├─ "age"      : number   30
├─ "isMember" : boolean  true
├─ "nickname" : null     null
├─ "tags"     : array    [ "JavaScript", "前端" ]
├─ "address"  : object   { "city": "北京", "zip": "100000" }
└─ "orders"   : array
                 ├─ { "id": 1, "amount": 99.5 }
                 └─ { "id": 2, "amount": 120 }
```

图解说明：

- JSON 的全部值只有六种形态：字符串、数值、`true`、`false`、`null`，加上对象与数组两个容器。
- 对象是「无序键值对」，数组是「有序列表」，二者可以任意嵌套，这就是 JSON 能表达一切树形数据的原因。
- 树形展开图也说明了为什么深度嵌套的 JSON 难读——值可以嵌套在任何一层，写解析器时也必须递归处理。

### 2.2 严格的书写规则

JSON 的语法比 JavaScript 对象字面量严格得多，以下每一条都是解析器会直接报错的点：

1. **键必须加双引号**。`{ name: "张三" }` 是合法的 JS，但**不是**合法的 JSON。
2. **字符串必须用双引号**，单引号不合法。
3. **不能有多余的逗号**（尾逗号不合法）。`[1, 2, 3,]` 会报错。
4. **不支持注释**，JSON 中没有 `//` 或 `/* */`。
5. **不支持 `undefined`、函数、Symbol、Date 对象**（Date 会被序列化成字符串）。
6. **数值不能有前导零**（`01` 非法）、不能是 `NaN` 或 `Infinity`，也不能带十六进制前缀。
7. **只有一个根值**，不能写 `{...}{...}`。

```text
「合法 JS」≠「合法 JSON」对照表

写法                          JS 对象字面量   JSON.parse
--------------------------------------------------------
{ name: "张三" }              ✓ 合法          ✗ 键必须双引号
{ 'name': '张三' }            ✓ 合法          ✗ 单引号不合法
{ "name": "张三", }           ✓ 合法          ✗ 尾逗号
[1, 2, 3,]                    ✓ 合法          ✗ 尾逗号
{ a: 1, /* 说明 */ b: 2 }     ✓ 合法          ✗ 不支持注释
{ v: undefined }              ✓ 合法          ✗ undefined 非法
{ v: NaN }                    ✓ 合法          ✗ NaN / Infinity 非法
{ v: 0x1F }                   ✓ 合法          ✗ 十六进制不合法
{ v: 01 }                     ✓ 合法          ✗ 前导零不合法
{ "v": new Date() }           ✓ 合法          ✗ 没有 Date 类型
{ "f": function(){} }         ✓ 合法          ✗ 没有函数类型
{ "v": "a\nb"(真实换行) }      ✗ 字符串不能跨行  ✗ 必须写 \n
{...}{...}                    —               ✗ 只能有一个根值

结论: JSON 是 JS 字面量的「真子集」, 多出来的自由一律不认
```

图解说明：

- 记住方向很重要：合法的 JS 对象字面量不一定是合法 JSON，反过来合法 JSON 一定可以当 JS 字面量用（但仍建议用 `JSON.parse`）。
- 最容易忽略的是尾逗号与注释——这两样在 JS 里完全合法，交给 `JSON.parse` 会立刻抛 `SyntaxError`。
- 数值规则也比 JS 严格：前导零、十六进制、`NaN`、`Infinity` 在 JSON 里全部非法。

### 2.3 字符串中的转义

JSON 字符串支持与 JavaScript 基本相同的转义序列：`\"`、`\\`、`\/`、`\b`、`\f`、`\n`、`\r`、`\t`，以及 `\uXXXX` 形式的 Unicode 转义。

```json
{
  "quote": "他说：\"你好\"",
  "path": "C:\\temp\\note.txt",
  "multiline": "第一行\n第二行",
  "unicode": "\u4e2d\u6587"
}
```

注意 JSON 中不能出现未转义的真实换行，跨行字符串必须写成 `\n`。

## 三、解析：JSON.parse()

### 3.1 基本用法

浏览器原生提供 `JSON.parse(text)`，把 JSON 字符串解析成 JavaScript 值：

```javascript
var text = '{"name":"张三","age":30,"tags":["JS","前端"]}';
var obj = JSON.parse(text);

console.log(obj.name);        // "张三"
console.log(obj.age);         // 30
console.log(obj.tags[0]);     // "JS"
console.log(typeof obj);      // "object"
```

如果字符串不合法，会抛出 `SyntaxError`：

```javascript
try {
  JSON.parse("{'name':'张三'}");   // 键和值用了单引号
} catch (ex) {
  console.log("解析失败：" + ex.message);
  // 形如：Unexpected token ' in JSON at position 1（具体文案以浏览器版本为准）
}
```

**任何来自网络或用户输入的 JSON 都必须用 `try...catch` 包起来**，否则一个格式异常就能让整个脚本中断。

### 3.2 第二个参数：reviver 还原函数

`JSON.parse()` 支持第二个参数 `reviver`，它在解析完成后自底向上逐个处理属性值，可用于数据清洗、类型转换或剔除字段：

```javascript
var text = '{"name":"张三","birthday":"1995-06-01","age":"30","secret":"x"}';

var obj = JSON.parse(text, function (key, value) {
  if (key === "birthday") {
    return new Date(value);          // 字符串转成 Date 对象
  }
  if (key === "age") {
    return Number(value);            // 字符串转成数字
  }
  if (key === "secret") {
    return undefined;                // 返回 undefined 表示删除该属性
  }
  return value;                      // 其他值原样返回
});

console.log(obj.age);                // 30（number 类型）
console.log(obj.birthday instanceof Date); // true
console.log("secret" in obj);        // false
```

`reviver` 的两个要点：

- 它**先处理最内层的叶子节点**，再处理父节点；父节点收到的是已经处理过的子值。
- 返回 `undefined` 会导致该属性被删除；最后处理根值时返回 `undefined` 会让整个结果变成 `undefined`。

```text
reviver 的调用顺序：自底向上（先叶子，后父节点）

源:  {"name":"张三","birthday":"1995-06-01","age":"30","secret":"x"}

        root ""          ← 最后调用（key 是空字符串）
          │
    ┌─────┼──────┬────────────┬──────────┐
  name  birthday   age        secret    (各自独立)
   │       │        │           │
  "张三" "1995-…"  "30"        "x"
   │       │        │           │
   └───────┴────────┴───────────┘
        先被处理（叶子优先）

调用序列:
  1. ("name",     "张三")        → 原样返回
  2. ("birthday", "1995-06-01")  → new Date(...)      ← 叶子先转换
  3. ("age",      "30")          → Number("30") = 30  ← 叶子先转换
  4. ("secret",   "x")           → undefined → 删除该属性
  5. ("",         整个对象)       → 返回最终结果

要点: 父节点拿到的是「已处理过的子值」, 所以在 root 层能看到
      birthday 已经是 Date、age 已经是 number、secret 已消失
```

图解说明：

- 「自底向上」意味着叶子节点先被转换，父节点看到的是转换后的值，因此可以在根节点上做整体校验。
- 返回 `undefined` 是 reviver 唯一的「删除」手段，常用于剔除非预期字段。
- 根节点的 key 是空字符串，如果这一层也返回 `undefined`，整个解析结果就是 `undefined`。

### 3.3 解析时常见的三种错误

实际项目里 `JSON.parse()` 抛错的原因高度集中，值得单独列出来对照排查：

```javascript
// 错误一：键用了单引号或没加引号
JSON.parse("{name: '张三'}");        // SyntaxError

// 错误二：出现尾逗号
JSON.parse('[1, 2, 3,]');            // SyntaxError

// 错误三：响应体根本不是 JSON（多半是错误页 HTML）
JSON.parse('<html><body>502</body></html>');  // SyntaxError
```

第三种在实战中最常见：网关或反向代理出错时返回的是 HTML 错误页，而代码却按 JSON 解析，报错信息往往指向 `position 0`（因为第一个字符 `<` 就非法）。**判断办法是先看 `Content-Type` 响应头是否为 `application/json`，或者在解析失败时把响应体前若干字符打印出来**。

```mermaid
flowchart TD
    A[拿到一个响应体字符串] --> B{Content-Type 是 application/json 吗?}
    B -->|不是| C{是 text/html 吗?}
    C -->|是| D[多半是网关错误页<br/>打印前若干字符确认]
    C -->|不是| E[可能是纯文本/二进制<br/>确认接口约定]
    B -->|是| F["try { JSON.parse }"]
    F --> G{抛 SyntaxError?}
    G -->|否| H[解析成功 → 校验业务字段]
    G -->|是| I[打印 err.message 与 position]
    I --> J{position 是 0 吗?}
    J -->|是| K[第一个字符就非法<br/>检查是否 HTML / 空串 / BOM]
    J -->|否| L[定位 position 附近字符<br/>常见: 单引号 / 尾逗号 / 未转义换行]
    H --> M{需要还原类型吗?}
    M -->|Date / 数字 / 剔除字段| N[用 reviver 第二个参数]
    M -->|不需要| O[直接使用]
    E --> P[先和后端确认契约]
    D --> P
```

图解说明：

- `position 0` 是最典型的「响应根本不是 JSON」信号，比任何错误文案都可靠。
- 先看 `Content-Type` 再解析，能把大部分「网关返回 HTML 错误页」的情况挡在 `JSON.parse` 之前。
- 解析成功后仍要校验业务字段（`data` 是否为数组、必需字段是否存在），解析成功不等于数据可用。

另外需要知道：`JSON.parse()` 遇到**重复键**时不会报错，而是后者覆盖前者；遇到 `__proto__` 这样的键名时，不同环境的处理曾存在差异，因此**不要把不可信 JSON 直接深合并（deep merge）到已有对象上**，应当先做白名单字段校验。

### 3.4 为什么不用 eval()

JSON 的语法是 JavaScript 的子集，因此历史上确实有人用 `eval()` 解析 JSON：

```javascript
// 危险写法，禁止在生产代码中使用
var obj = eval("(" + text + ")");
```

必须加括号是因为 `eval("{...}")` 会被当作**代码块**而不是对象字面量解析（`{}` 在语句位置是块语句）。

但 `eval()` 会执行任意 JavaScript 代码：如果 `text` 来自服务器被篡改、或者来自不可信输入，攻击者就能注入代码。**现代代码中应当一律使用 `JSON.parse()`**，`eval()` 解析 JSON 属于必须杜绝的反模式。

## 四、序列化：JSON.stringify()

### 4.1 基本用法

`JSON.stringify(value)` 把 JavaScript 值序列化成 JSON 字符串：

```javascript
var obj = {
  name: "张三",
  age: 30,
  isMember: true,
  nickname: null,
  tags: ["JS", "前端"],
  address: { city: "北京" }
};

var json = JSON.stringify(obj);
console.log(json);
// {"name":"张三","age":30,"isMember":true,"nickname":null,"tags":["JS","前端"],"address":{"city":"北京"}}
```

### 4.2 哪些值会被丢掉

这是使用 `JSON.stringify()` 最需要注意的地方。**不属于 JSON 数据类型的东西会被静默丢弃或转换**：

```javascript
var obj = {
  name: "张三",
  birthday: new Date("1995-06-01"),   // Date 有 toJSON()，转成 ISO 字符串
  sayHi: function () { return "hi"; }, // 函数被忽略
  nickname: undefined,                // undefined 被忽略
  score: NaN,                         // NaN / Infinity 变成 null
  big: 1e21,                          // 保持原样
  nested: { fn: function () {}, list: [1, undefined, function () {}] }
};

console.log(JSON.stringify(obj));
// {"name":"张三","birthday":"1995-06-01T00:00:00.000Z","score":null,"big":1e+21,"nested":{"list":[1,null,null]}}
```

要点总结：

- **对象属性**中值为 `undefined`、函数或 Symbol 的会被**忽略**。
- **数组元素**中值为 `undefined`、函数或 Symbol 的会被转成 `null`（因为数组长度必须保持）。
- `NaN`、`Infinity`、`-Infinity` 一律变成 `null`。
- `Date` 对象调用自身的 `toJSON()`，结果是 ISO 8601 字符串；反序列化后**不会自动变回 Date**，需要 reviver 手动还原。
- **循环引用**会直接抛出 `TypeError`，需要自己设计数据结构或做去引用处理。

```text
JSON.stringify 的「值命运表」

输入值                  作为对象属性        作为数组元素
----------------------------------------------------------
string / number / bool  原样输出            原样输出
null                    原样输出 "null"     原样输出 "null"
undefined               ✗ 属性被忽略         → 变成 null
function                ✗ 属性被忽略         → 变成 null
Symbol                  ✗ 属性被忽略         → 变成 null
NaN / Infinity          → 变成 null          → 变成 null
Date                    → toJSON() 得 ISO 串  → toJSON() 得 ISO 串
BigInt                  ✗ 直接抛 TypeError   ✗ 直接抛 TypeError
循环引用                 ✗ 直接抛 TypeError   ✗ 直接抛 TypeError
含 toJSON() 的对象       → 用 toJSON() 返回值  → 用 toJSON() 返回值

为什么对象和数组待遇不同:
  对象的键可以「不存在」→ 忽略即可
  数组必须保持长度与下标 → 只能填 null 占位

最常见的现场:
  { id: 1, name: user.name }   ← user.name 是 undefined
  → 序列化后 name 字段直接消失, 后端拿到的是「缺字段」而不是「字段为 null」
```

图解说明：

- 对象属性与数组元素对「不可序列化值」的处理不同，前者直接忽略、后者填 `null`——根本原因是数组必须保持长度。
- `undefined` 被忽略是「字段不见了」的头号原因，排查时先确认值是不是 `undefined`。
- `Date` 走 `toJSON()` 输出 ISO 字符串，反序列化时**不会**自动变回 `Date`，需要 reviver 或手工 `new Date()`。
- `BigInt` 与循环引用不是「丢数据」，而是直接抛异常，属于必须提前设计好数据结构的类型。

```javascript
var a = { name: "a" };
a.self = a;

try {
  JSON.stringify(a);
} catch (ex) {
  console.log("序列化失败：" + ex.message);  // Converting circular structure to JSON
}
```

### 4.3 第二个参数：replacer 过滤函数或数组

`replacer` 可以是**函数**或**数组**：

```javascript
var obj = {
  name: "张三",
  age: 30,
  password: "secret",
  tags: ["JS", "前端"]
};

// 形式一：函数，行为与 reviver 类似，返回 undefined 表示忽略该属性
var json1 = JSON.stringify(obj, function (key, value) {
  if (key === "password") {
    return undefined;          // 敏感字段不输出
  }
  return value;
});
console.log(json1);
// {"name":"张三","age":30,"tags":["JS","前端"]}

// 形式二：数组，只保留列出的属性名（对嵌套对象同样生效）
var json2 = JSON.stringify(obj, ["name", "tags"]);
console.log(json2);
// {"name":"张三","tags":["JS","前端"]}
```

注意数组形式只对**对象**的键做白名单过滤，数组元素不受影响。函数形式的第一个调用参数是键名为空字符串的根值。

### 4.4 第三个参数：缩进

第三个参数控制输出的缩进，用于生成便于人阅读的 JSON（配置文件、调试日志）：

```javascript
var obj = { name: "张三", tags: ["JS", "前端"], address: { city: "北京" } };

// 数字表示每层缩进的空格数（最大 10）
console.log(JSON.stringify(obj, null, 2));
// {
//   "name": "张三",
//   "tags": [
//     "JS",
//     "前端"
//   ],
//   "address": {
//     "city": "北京"
//   }
// }

// 字符串表示用该字符串缩进
console.log(JSON.stringify(obj, null, "\t"));
```

### 4.5 自定义序列化：toJSON()

如果对象定义了 `toJSON()` 方法，`JSON.stringify()` 会调用它并用其返回值代替原对象，这为“自定义某类对象如何序列化”提供了统一的扩展点：

```javascript
function Person(name, birthday) {
  this.name = name;
  this.birthday = birthday;
}

Person.prototype.toJSON = function () {
  // 只输出需要的字段，并把日期格式化成 "YYYY-MM-DD"
  var d = this.birthday;
  var pad = function (n) { return (n < 10 ? "0" : "") + n; };
  return {
    name: this.name,
    birthday: d.getFullYear() + "-" + pad(d.getMonth() + 1) + "-" + pad(d.getDate())
  };
};

var p = new Person("张三", new Date(1995, 5, 1));
console.log(JSON.stringify(p));
// {"name":"张三","birthday":"1995-06-01"}
```

`toJSON()` 的返回值会继续被序列化，因此它可以返回任意值（字符串、数字、对象、数组）。`Date.prototype.toJSON` 就是内置实现，浏览器里 `JSON.stringify(new Date())` 得到 ISO 字符串正是它的功劳。

```mermaid
flowchart TD
    A["JSON.stringify(value, replacer, space)"] --> B{value 有 toJSON 方法吗?}
    B -->|有| C["调用 toJSON()<br/>用返回值代替原对象"]
    B -->|没有| D[按类型处理]
    C --> D
    D --> E{是对象还是数组?}
    E -->|对象| F[逐个属性处理<br/>replacer 函数/数组在这里生效]
    E -->|数组| G[逐个元素处理<br/>replacer 数组白名单对元素无效]
    F --> H{replacer 返回 undefined?}
    H -->|是| I[跳过该属性]
    H -->|否| J[写入键值对]
    G --> K{元素可序列化?}
    K -->|否| L[写入 null 占位]
    K -->|是| M[写入元素]
    J --> N{有循环引用 / BigInt?}
    M --> N
    N -->|有| O[抛 TypeError]
    N -->|没有| P{space 参数?}
    P -->|数字| Q[每层缩进该数量空格, 上限 10]
    P -->|字符串| R[用该字符串缩进]
    P -->|无| S[紧凑单行输出]
    Q --> T[输出字符串]
    R --> T
    S --> T
```

图解说明：

- `toJSON()` 是「自定义序列化」的唯一标准扩展点，它的返回值会继续走同一套序列化流程，因此可以嵌套。
- `replacer` 函数对对象属性生效，数组白名单形式则只过滤对象键、不过滤数组元素。
- `space` 只影响可读性不影响内容，数字缩进上限为 10，超出会被截断。
- 整条链路上只有两处会抛异常：循环引用与 `BigInt`，其余「不可序列化」的值都是静默丢弃或转换。

### 4.6 序列化与“深拷贝”

网上流传着一个“深拷贝快捷写法”：

```javascript
// 只适用于纯数据对象
var copy = JSON.parse(JSON.stringify(original));
```

它确实能生成一份互不影响的副本，而且实现简单，但代价是**丢掉所有 JSON 无法表达的东西**：函数、`undefined`、Symbol、原型链（类实例会退化成普通对象）、`Date`（变字符串）、正则（变空对象）、`Map` / `Set`（变空对象）、`BigInt`（直接抛错）。因此：

- 处理来自接口的纯数据（配置、列表、树形结构）时，这个写法简洁好用。
- 处理类实例、含函数的对象、含 `Date` 的业务对象时，应改用结构化克隆 `structuredClone()`（现代浏览器支持）或专门的深拷贝库。

判断标准很简单：**如果对象里没有任何 JSON 表达不了的成员，用它没问题；否则不要用**。

```mermaid
mindmap
  root((JSON 深拷贝快捷写法的代价))
    丢失的成员
      function 消失
      undefined 消失
      Symbol 消失
    变质的成员
      Date 变 ISO 字符串
      正则变空对象
      Map / Set 变空对象
      NaN / Infinity 变 null
    结构性的损失
      原型链丢失, 类实例退化成普通对象
      不可枚举属性丢失
      getter 被求值成普通值
    直接报错
      BigInt 抛 TypeError
      循环引用抛 TypeError
    可接受的场景
      接口返回的纯数据
      配置 / 列表 / 树形结构
    应改用
      structuredClone
      专门的深拷贝库
```

图解说明：

- 这个「深拷贝快捷写法」的问题不在于不准确，而在于**静默丢失**——不会报错，只会让你在后面某处读到 `undefined` 或空对象。
- 判断标准是「对象里有没有 JSON 表达不了的成员」，只要有一个（函数、`Date`、`Map`、原型链）就不要用。
- 需要完整保留类型时应使用 `structuredClone()`（现代浏览器支持），它基于结构化克隆算法，能保留 `Date`、`Map`、`Set` 等类型。

### 4.7 序列化顺序

`JSON.stringify()` 的属性输出顺序并不保证与添加顺序完全一致：整数形式的键（数组索引式的键名）会**按数值升序排在前面**，其余字符串键按插入顺序排列。这一点在需要对输出做字符串比对或签名时尤其重要，必要时应改用数组存储有序数据。

## 五、典型示例：与服务器交换数据

下面演示一个完整的“发请求 → 解析 → 处理 → 序列化提交”的流程：

```javascript
// 1. 拉取数据：响应体通常就是 JSON 字符串
fetch("https://example.com/api/users/1", { method: "GET" })
  .then(function (response) {
    if (!response.ok) {
      throw new Error("HTTP 状态码：" + response.status);
    }
    // response.json() 等价于 response.text().then(JSON.parse)，内部已处理解析错误
    return response.json();
  })
  .then(function (user) {
    console.log("用户：" + user.name);        // 例如 "张三"

    // 2. 修改数据
    user.lastLogin = new Date();

    // 3. 序列化后提交：请求体必须是字符串
    return fetch("https://example.com/api/users/1", {
      method: "PUT",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(user)             // 自动调用 Date.prototype.toJSON
    });
  })
  .then(function (response) {
    console.log("提交结果：" + response.status);
  })
  .catch(function (err) {
    // 解析失败、网络失败、HTTP 错误都汇总到这里
    console.error("请求出错：", err.message);
  });
```

输出说明：第一次请求成功后控制台打印用户名；修改后的对象经 `JSON.stringify()` 变成字符串并作为请求体提交，其中 `Date` 字段被序列化为 ISO 字符串；任何环节的失败都会被最后一个 `catch` 捕获。

如果不想依赖 `response.json()`，也可以手工解析：

```javascript
fetch("https://example.com/api/users/1")
  .then(function (res) { return res.text(); })
  .then(function (text) {
    try {
      var user = JSON.parse(text);
      console.log(user.name);
    } catch (ex) {
      console.error("服务器返回的不是合法 JSON：", text.slice(0, 100));
    }
  });
```

这种手工方式的好处是可以在解析失败时打印原始响应体，定位问题更方便。

## 六、常见问题与注意事项

1. **不要用 `eval()` 解析 JSON**。`JSON.parse()` 既安全又高效，只有极老的运行环境才不支持它。
2. **解析必须包在 `try...catch` 里**。网络数据不可控，一个逗号缺失就会抛 `SyntaxError`。
3. **`undefined`、函数、Symbol 会被静默丢弃**，这是最常见的“字段不见了”原因。排查时先确认字段值不是 `undefined`。
4. **数字精度问题**。JSON 数值是双精度浮点，超过 `2^53 - 1` 的整数（如雪花 ID、64 位时间戳）会丢精度。解决办法是让服务端把大整数序列化成字符串，前端用字符串处理。
5. **`Date` 序列化后变成字符串**，反序列化不会自动还原，需要 `reviver` 或手动 `new Date(str)`。
6. **循环引用会导致 `JSON.stringify()` 抛异常**。复杂对象图应先做裁剪，或改用专门的序列化库。
7. **`toJSON()` 是有副作用的**。它会改变对象在所有序列化场景下的表现（包括深拷贝的某些实现），只在确有必要时使用。
8. **JSON 不支持注释**。需要写说明的配置文件可以使用 JSON5、YAML，或约定一个 `"_comment"` 字段。
9. **HTTP 请求要设置 `Content-Type: application/json`**，否则服务端可能按普通表单解析。
10. **属性顺序不保证稳定**，需要稳定输出时（签名、快照测试）要显式排序或改用数组。
11. **`JSON.parse()` 遇到重复键时行为是“后者覆盖前者”**，不同实现都如此，但不应依赖它——重复键属于数据质量问题。
12. **深拷贝的快捷写法** `JSON.parse(JSON.stringify(obj))` 虽然方便，但会丢失函数、`undefined`、`Date`、正则、Map/Set 等类型，只适合纯数据对象。

## 七、小结

- **JSON 是 JavaScript 对象字面量语法的子集**，只支持对象、数组、字符串、数值、`true`、`false`、`null`，语法严格：键必须双引号、不能有尾逗号、不能有注释。
- **解析**用 `JSON.parse(text, reviver)`；`reviver` 自底向上处理属性，返回 `undefined` 即删除该属性。**永远不要用 `eval()` 解析 JSON**。
- **序列化**用 `JSON.stringify(value, replacer, space)`：`replacer` 可以是过滤函数或白名单数组，`space` 用于缩进美化。
- **被丢弃或转换的值**：`undefined` / 函数 / Symbol 在对象中忽略、在数组中变 `null`；`NaN` 与 `Infinity` 变 `null`；`Date` 通过 `toJSON()` 变 ISO 字符串；循环引用直接抛错。
- **自定义序列化**通过为类型定义 `toJSON()` 实现，浏览器内置的 `Date.prototype.toJSON` 就是典型例子。
- 工程实践中三条最重要的纪律：**解析必须捕获异常**、**大整数用字符串传输**、**不要把 `JSON.parse(JSON.stringify())` 当成通用深拷贝**。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
