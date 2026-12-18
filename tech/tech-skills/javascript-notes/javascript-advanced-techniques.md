---
title: JavaScript<高级技巧>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<高级技巧>

> **一句话**：本篇的技巧有一个共同主线——**把一次性成本和重复成本分开**：能提前探测的不重复探测，能共享的不重复创建，能解耦的不硬编码。

## 一、背景与定位

JavaScript 是一种极其灵活的语言，具有多种使用风格。一般来说，编写 JavaScript 要么使用过程方式，要么使用面向对象方式。然而，由于它天生的动态属性，这种语言还能使用更为复杂和有趣的模式。这些技巧要利用 ECMAScript 的语言特点、BOM 扩展和 DOM 功能来获得强大的效果。

本篇整理的是《JavaScript 高级程序设计》中「高级技巧」一章所覆盖的几种模式。它们的共同点是：**不依赖任何第三方库**，只靠语言自身的能力，解决「写得更快」「跑得更稳」「对象更安全」「模块之间更解耦」这几类工程问题。

本篇包含五个部分：

1. **高级函数**：安全类型检测、作用域安全的构造函数、惰性载入函数、函数绑定、函数柯里化、部分函数应用与动态函数；
2. **防篡改对象**：不可扩展、密封、冻结三个级别；
3. **高级定时器**：定时器精度、重复定时器的陷阱、数组分块与函数节流；
4. **自定义事件**：用观察者模式解耦模块；
5. **拖放**：用鼠标事件 + 坐标计算实现可复用的拖拽交互。

```mermaid
mindmap
  root((高级技巧))
    高级函数
      安全类型检测
      作用域安全的构造函数
      惰性载入函数
      函数绑定 bind
      柯里化
      部分函数应用
      动态函数 new Function
    防篡改对象
      preventExtensions 禁新增
      seal 再禁删除
      freeze 再禁写值
    高级定时器
      不早于语义
      setInterval 堆积
      数组分块
      节流与防抖
    自定义事件
      观察者模式
      混入 mixin
      DOM 原生 CustomEvent
    拖放
      mousedown / mousemove / mouseup
      偏移量 diffX diffY
      HTML5 原生拖放
```

图解说明：

- 五个部分分别解决五类工程问题：**写得更准**（函数）、**对象更安全**（防篡改）、**跑得更稳**（定时器）、**模块更解耦**（自定义事件）、**交互可复用**（拖放）。
- 前三部分偏语言机制，后两部分偏架构与交互，难度和收益的曲线并不相同。
- 全篇不依赖任何第三方库，这也是「无依赖小型页面」场景下这些技巧仍有价值的原因。

> 涉及版本敏感内容时以具体版本为准。本篇以 ES5 为基准描述，因为本章的大部分技巧正是在 ES5 时代成型的；ES6 及之后提供的 `Function.prototype.bind`、`Object.assign`、Promise 等，可以视作这些技巧的标准化版本。

---

## 二、高级函数

函数是 JavaScript 中最灵活的一等公民（first-class citizen）：它可以被赋值给变量、作为参数传递、作为返回值返回，甚至在运行时被重新定义。高级函数技巧正是建立在这些能力之上。

### 2.1 安全类型检测

JavaScript 的内置类型检测长期不够可靠：

```js
typeof null;            // "object"  ← 历史遗留缺陷
typeof [];              // "object"
typeof new Date();      // "object"
typeof /re/;            // 在部分旧实现中返回 "object"
```

`typeof` 只能区分基本类型与函数，无法区分对象的具体类型。`instanceof` 则依赖原型链，在**跨 iframe / 跨 realm**（例如 iframe 中的数组或对象）时会失效，因为不同执行环境有各自独立的 `Array`、`Object` 构造函数。

更安全的做法是借助 `Object.prototype.toString()`，它会返回形如 `[object Xxx]` 的内部 `[[Class]]` 字符串：

```js
function isArray(value) {
  return Object.prototype.toString.call(value) === "[object Array]";
}

function isFunction(value) {
  return Object.prototype.toString.call(value) === "[object Function]";
}

function isRegExp(value) {
  return Object.prototype.toString.call(value) === "[object RegExp]";
}

isArray([]);              // true
isArray(new Date());      // false
isFunction(function () {}); // true
isRegExp(/a/);            // true
```

**注意**：必须用 `.call()` 借用 `Object.prototype.toString`，不能直接 `value.toString()`——后者可能被对象自身或原型链上的同名方法覆盖（`Array.prototype.toString`、`Date.prototype.toString` 都有各自的行为）。

现代环境（ES5+）已经提供了 `Array.isArray()`，它是检测数组的首选：

```js
Array.isArray([]);   // true
```

```mermaid
flowchart TD
    A["要判断 value 的类型"] --> B{"是基本类型还是对象?"}
    B -->|基本类型| C["typeof value<br/>最快，但 null 会返回 'object'"]
    C --> C1{"结果是 'object'?"}
    C1 -->|是且可能为 null| C2["补一次 value === null 判断"]
    C1 -->|否| C3["直接用 typeof 结果"]
    B -->|对象| D{"是数组?"}
    D -->|是| E["Array.isArray(value)<br/>首选，跨 realm 也可靠"]
    D -->|否| F{"需要判断具体类型?"}
    F -->|是| G["Object.prototype.toString.call(value)<br/>得到 '[object Xxx]'"]
    F -->|否| H["instanceof<br/>注意跨 iframe / 跨 realm 失效"]
    G --> G1["必须用 call 借用，不能 value.toString()"]
```

图解说明：

- `typeof` 只适合判断基本类型与函数；它分不清 `null`、数组、日期、正则。
- `instanceof` 依赖原型链，跨 iframe / 跨 realm 会失效，所以安全检测要用 `Object.prototype.toString.call()`。
- 数组有标准答案 `Array.isArray()`，其余具体类型才轮到 `toString.call()` 出场。

> `typeof` 仍然是检测基本类型的最快方式。对于 `null`，请直接用 `value === null` 判断，不要用 `typeof`。

### 2.2 作用域安全的构造函数

构造函数最常见的问题，是调用时**忘记加 `new`**。此时 `this` 指向全局对象（严格模式下为 `undefined`，赋值会直接抛 `TypeError`），属性会被挂到全局，污染全局命名空间。

作用域安全的构造函数（scope-safe constructor）在构造函数内部检测调用方式，必要时自行纠正：

```js
function Person(name, age, job) {
  // 判断 this 是否为当前构造函数的实例
  if (this instanceof Person) {
    this.name = name;
    this.age = age;
    this.job = job;
  } else {
    // 忘记 new 时补一次
    return new Person(name, age, job);
  }
}

var person1 = new Person("Nicholas", 29, "Software Engineer");
var person2 = Person("Greg", 27, "Doctor");   // 没有 new，但仍然正常工作

alert(person1.name);   // "Nicholas"
alert(person2.name);   // "Greg"
```

**局限**：一旦构造函数被**继承**（子类原型被替换为父类实例），`this instanceof Person` 在子类实例上也会为真，此时「忘记 new」将不会被纠正，反而会让 `this` 指向错误的实例。要彻底避免这个问题，建议在严格模式下编写构造函数，或直接使用 ES6 的 `class`——`class` 构造函数不经 `new` 调用会直接抛出 `TypeError`。

### 2.3 惰性载入函数

惰性载入（lazy loading）的思路是：把「环境探测 / 特性检测」这类**每次调用都要重复做、但结果永不改变**的工作，挪到第一次调用时执行一次，然后**用包含正确逻辑的新函数替换掉原函数**。后续调用直接命中新函数，不再有分支判断。

```js
function createXHR() {
  if (typeof XMLHttpRequest !== "undefined") {
    createXHR = function () {
      return new XMLHttpRequest();
    };
  } else if (typeof ActiveXObject !== "undefined") {
    createXHR = function () {
      return new ActiveXObject("Microsoft.XMLHTTP");
    };
  } else {
    createXHR = function () {
      throw new Error("No XHR object available.");
    };
  }
  return createXHR();   // 首次调用要用新函数执行一次
}

var xhr1 = createXHR();   // 第一次：走分支判断
var xhr2 = createXHR();   // 以后：直接走新函数，零判断开销
```

```text
惰性载入：把「每次都要判断」变成「只判断一次」

  第一次调用  createXHR()
     ├─ 检测 XMLHttpRequest  ──▶ 命中
     ├─ 用新函数覆盖变量 createXHR = function(){ return new XMLHttpRequest(); }
     └─ return createXHR()    ← 首次调用要手动走一遍新函数
            │
            ▼
  第二次调用  createXHR()  ──▶ 直接执行新函数，零分支判断

  对比普通写法：每次调用都要重新跑一遍 if / else if 链
  注意：保存了旧引用的代码（var f = createXHR）仍走旧实现
```

图解说明：

- 惰性载入的本质是**用空间换时间**：多创建一个函数对象，换掉后续所有调用的分支判断。
- 关键机制是「函数是引用类型」，覆盖变量名后所有后续调用都会命中新实现。
- 它只适用于「分支代价明显且调用次数很多」的场景，否则自修改带来的调试成本更高。

要点：

- 函数是引用类型，把一个新函数赋值给变量 `createXHR` 后，**所有后续通过该变量名的调用**都会走新实现；如果有代码保存了旧的函数引用（`var f = createXHR`），则仍然走旧实现。
- 惰性载入会让函数「自修改」，调试时断点位置可能不直观，且使函数不再是纯函数。**只有当分支代价明显、调用次数很多时才值得使用**。

另一种更常见的变体是**立即执行**（在函数定义时而不是首次调用时确定分支），适用于需要立即知道结果的场景，但会损失一点启动性能。

### 2.4 函数绑定

函数绑定（function binding）指的是把函数与一个固定的 `this` 值绑定在一起，得到一个新函数。这是回调场景中的高频需求：把方法作为回调传给定时器、事件监听器或 `Promise.then` 时，`this` 会丢失。

先看问题：

```js
var handler = {
  message: "Event handled",
  handleClick: function (event) {
    alert(this.message);
  }
};

var btn = document.getElementById("my-btn");
// 这里传入的是 handleClick 函数本身，而不是 handler.handleClick()
btn.addEventListener("click", handler.handleClick);   // this 变成了 btn，this.message 为 undefined
```

ES5 之前的**手写绑定**（经典的 `bind` 实现）：

```js
function bind(fn, context) {
  return function () {
    return fn.apply(context, arguments);
  };
}

var boundHandler = bind(handler.handleClick, handler);
btn.addEventListener("click", boundHandler);   // this 始终是 handler
```

注意 `return fn.apply(context, arguments)` 这句：既绑定了 `this`，又把**调用时**收到的实参原样透传给了原函数，所以事件对象不会丢。

ES5 把这个模式标准化为 `Function.prototype.bind()`，应优先使用它：

```js
var boundHandler = handler.handleClick.bind(handler);
```

`bind()` 的两个特点：

- **柯里化参数**：`fn.bind(context, a, b)` 会在调用新函数时把 `a`、`b` 预置到参数列表最前面。
- **不能直接绑定 `this`**：`bind` 的第一个参数就是 `this`，这一点与手写实现一致。

```js
function sum(a, b) {
  return a + b;
}
var add5 = sum.bind(null, 5);   // 预置第一个参数
add5(3);   // 8
```

**性能提示**：`bind()` 会创建一个新函数，如果写在高频调用的循环体或渲染循环里，会产生大量临时函数对象并可能破坏引擎优化。稳妥做法是在循环**外部**先绑定一次，复用同一个绑定后的函数。

### 2.5 函数柯里化

**柯里化（currying）**是把接受多个参数的函数，变换成一系列接受单个（部分）参数的函数的过程。每传一部分参数，就返回一个新函数，直到参数凑齐才真正求值。

```js
// 通用柯里化工具
function curry(fn) {
  var args = Array.prototype.slice.call(arguments, 1);   // 已预置的参数

  return function () {
    var innerArgs = Array.prototype.slice.call(arguments);
    var finalArgs = args.concat(innerArgs);

    // 参数凑齐时执行，否则继续返回新函数
    return finalArgs.length >= fn.length ? fn.apply(null, finalArgs) : curry(fn, finalArgs);
  };
}
```

一个更贴近业务的例子——通用的「加法」与「绑定参数」：

```js
function add(num1, num2) {
  return num1 + num2;
}

// 经典柯里化写法
function curriedAdd(num2) {
  return add(5, num2);
}
alert(curriedAdd(3));   // 8

// 用通用工具实现
var curried = curry(add);
curried(2)(3);   // 5
```

柯里化的**核心价值**不是「把函数拆成多次调用」，而是**延迟求值 + 参数复用**：

```js
// 复用同一组基础参数，派生出一族函数
function request(method, url, data) {
  // 省略具体实现
}

// 手工柯里化：先固定 method / url，再传入 data
function post(url) {
  return function (data) {
    return request("POST", url, data);
  };
}

var postUser = post("/api/user");
postUser({ name: "Nicholas" });
postUser({ name: "Greg" });   // url 无需重复书写
```

```text
柯里化 vs 部分应用 vs bind：三者都在「预置参数」

  原函数            f(a, b, c)
                     │
  柯里化            f(a)(b)(c)      每次只收一个参数，直到凑齐才求值
                     │
  部分应用          f(a)(b, c)      一次固定住前面若干参数，剩余参数一次传完
                     │
  bind              f.bind(ctx, a)  绑定 this + 预置参数，返回新函数

  参数流向（以 partial 为例）
     已固定：[a, b]  ──┐
                       ├──▶ fn.apply(null, args.concat(innerArgs))
     调用时：[c]     ──┘

  典型用途：延迟求值、参数复用（post("/api/user")）、给日志预置模块名
  共同代价：多一层函数包装，堆栈更深，可读性下降
```

图解说明：

- 三者形式相近但粒度不同：柯里化一次一个参数，部分应用一次固定一批，`bind` 还额外绑定 `this`。
- 真正产生收益的场景是**同一组参数被反复复用**（固定 method/url、固定模块名），否则只是增加间接层。
- 实践中 `Function.prototype.bind` 已覆盖绝大部分需求，标准实现优先于手写工具。

### 2.6 部分函数应用

部分函数应用（partial application）与柯里化经常被混用。严格来说：

- **柯里化**：把 `f(a, b, c)` 变成 `f(a)(b)(c)`，每次只收一个参数；
- **部分函数应用**：一次性固定住**前面的一部分**参数，返回一个接收剩余参数的函数，形如 `f(a)(b, c)`。

部分函数应用的一个实用变体是「**预设参数**」：

```js
// 通用部分应用工具
function partial(fn) {
  var args = Array.prototype.slice.call(arguments, 1);
  return function () {
    var innerArgs = Array.prototype.slice.call(arguments);
    return fn.apply(null, args.concat(innerArgs));
  };
}

function sayHello(firstName, lastName, greeting) {
  return greeting + ", " + firstName + " " + lastName;
}

var greetNicholas = partial(sayHello, "Nicholas", "Zakas");
greetNicholas("Hello");   // "Hello, Nicholas Zakas"
```

**部分函数应用的典型场景**：

- 绑定 `this` 并预设参数（本质就是 `bind`）；
- 给一组相似调用预置「上下文」参数，比如日志函数预先绑定模块名：
  ```js
  function log(level, moduleName, message) { /* ... */ }
  var debugLog = partial(log, "DEBUG", "OrderService");
  debugLog("order created");   // 等价于 log("DEBUG", "OrderService", "order created")
  ```

**注意事项**：

- ES5 中 `bind()` 已经能覆盖绝大部分部分应用需求，`Function.prototype.bind` 比手写 `partial` 更规范、性能更好，应优先使用。
- 不要为了「看起来高级」而柯里化。层层嵌套的返回函数会显著降低可读性，也让错误堆栈更难定位。**在参数复用确实能消除重复、且调用点足够多时**才引入。

### 2.7 动态函数

动态函数指的是用 `Function` 构造函数在**运行时**创建函数：

```js
var sayHi = new Function("name", "alert('Hello, ' + name);");
sayHi("Nicholas");   // "Hello, Nicholas"

// 等价于
var sayHi2 = function (name) {
  alert("Hello, " + name);
};
```

`new Function(...)` 的参数都是字符串，最后一个参数是函数体，前面的都是形参名。它与普通函数声明的关键区别：

- **作用域**：`Function` 构造函数创建的函数，其作用域链**只包含全局对象**，不包含定义它的那一层作用域，因此**无法形成闭包**。
  ```js
  function outer() {
    var secret = 42;
    var dynamic = new Function("return typeof secret;");
    return dynamic();
  }
  outer();   // "undefined" —— 访问不到 outer 的局部变量
  ```
- **性能**：每次调用都要解析字符串，比函数声明/表达式慢得多，且无法被引擎预编译优化。
- **安全**：如果参数字符串来自用户输入，就等价于 `eval`，会带来代码注入风险。

**结论**：`new Function()` 在常规业务开发中几乎不应该出现。它主要出现在模板引擎、规则引擎、序列化库等「必须动态生成代码」的基础设施中。使用前务必确认输入可控，并做好异常兜底。

---

## 三、防篡改对象

JavaScript 的对象默认是「完全开放」的：任何拿到引用的代码都可以增删改它的属性。在多人协作或对接第三方脚本时，这往往意味着数据可能被意外破坏。ECMAScript 5 提供了一组方法，把对象锁定到三个递增的**保护级别**。

```mermaid
flowchart LR
    N["普通对象<br/>增删改全开放"] --> A["不可扩展<br/>Object.preventExtensions()<br/>禁新增"]
    A --> B["密封<br/>Object.seal()<br/>再禁删除、禁改属性类型"]
    B --> C["冻结<br/>Object.freeze()<br/>再禁修改属性值"]
    C --> D["（浅层！）嵌套对象仍可改<br/>需自行 deepFreeze 递归"]
    A -.->|检测| A1["Object.isExtensible()"]
    B -.->|检测| B1["Object.isSealed()"]
    C -.->|检测| C1["Object.isFrozen()"]
```

图解说明：

- 三个级别是**层层包含**关系：冻结 ⊃ 密封 ⊃ 不可扩展，每升一级多禁一类操作。
- 全部是浅层操作，嵌套对象需要自己递归冻结（并防循环引用）。
- 非严格模式下违规操作会静默失败，所以使用这组 API 的代码应开启严格模式。

### 3.1 不可扩展对象（non-extensible）

**不可扩展**意味着：不能给对象**新增**属性或方法，但**已有的属性仍可修改和删除**。

```js
var person = { name: "Nicholas" };

Object.preventExtensions(person);

person.age = 29;
alert(person.age);          // undefined（非严格模式静默失败）

delete person.name;
alert(person.name);         // undefined —— 已有属性仍可删除

alert(Object.isExtensible(person));   // false
```

- `Object.preventExtensions(obj)`：把对象设为不可扩展。
- `Object.isExtensible(obj)`：检测对象是否可扩展。

### 3.2 密封对象（sealed）

**密封** = 不可扩展 + **不可删除**已有属性 + **不可把数据属性改成访问器属性**（反之亦然）。属性的**值仍然可以修改**。

```js
var person = { name: "Nicholas" };
Object.seal(person);

person.age = 29;            // 无效
alert(person.age);          // undefined

delete person.name;         // 无效
alert(person.name);         // "Nicholas"

person.name = "Greg";       // 有效！密封不阻止修改值
alert(person.name);         // "Greg"

alert(Object.isSealed(person));   // true
```

注意：密封只是**浅层**的。属性值如果是对象，那个嵌套对象仍可自由修改：

```js
var obj = { inner: { count: 1 } };
Object.seal(obj);
obj.inner.count = 2;   // 完全有效
```

### 3.3 冻结对象（frozen）

**冻结** = 密封 + **所有数据属性变为只读**（`[[Writable]]` 为 `false`）。这是最高的保护级别。

```js
var person = { name: "Nicholas" };
Object.freeze(person);

person.name = "Greg";       // 无效（非严格模式）/ 抛 TypeError（严格模式）
alert(person.name);         // "Nicholas"

alert(Object.isFrozen(person));   // true
```

三个级别对照表：

| 操作 | 普通对象 | 不可扩展 | 密封 | 冻结 |
| --- | --- | --- | --- | --- |
| 新增属性 | 允许 | 禁止 | 禁止 | 禁止 |
| 删除已有属性 | 允许 | 允许 | 禁止 | 禁止 |
| 修改数据属性值 | 允许 | 允许 | 允许 | 禁止 |
| 数据属性 ↔ 访问器属性 | 允许 | 允许 | 禁止 | 禁止 |
| 修改嵌套对象内部 | 允许 | 允许 | 允许 | 允许 |
| 检测方法 | `isExtensible` | `isExtensible` | `isSealed` | `isFrozen` |

### 3.4 使用要点与陷阱

1. **都是浅层操作**。要深度冻结，需要自己递归处理：
   ```js
   function deepFreeze(obj) {
     if (typeof obj !== "object" || obj === null) return obj;
     Object.freeze(obj);
     Object.keys(obj).forEach(function (key) {
       deepFreeze(obj[key]);
     });
     return obj;
   }
   ```
   注意递归时要防**循环引用**，否则会栈溢出。

2. **只在严格模式下才会抛错**。非严格模式下，违反规则的操作会**静默失败**——赋值「看起来成功了」但值没变，这是最难排查的一类 bug。**强烈建议涉及防篡改对象的代码开启严格模式**（文件顶部 `"use strict";` 或使用 ES 模块）。

3. **访问器属性不受冻结影响**。冻结只把数据属性的 `[[Writable]]` 置为 `false`。如果属性是访问器属性，且提供了 setter，冻结后调用 setter 仍然有效；只有 getter 没有 setter 时才是天然只读。

4. **冻结后仍可修改原型**（除非连原型一起冻结）。`Object.freeze(obj)` 不会冻结 `Object.getPrototypeOf(obj)`，攻击者仍可通过修改原型影响对象的行为。

5. **对原生对象要谨慎**。冻结 `window`、`document` 或某个第三方库传入的全局对象，会导致依赖它的代码大面积报错。冻结更适合用于「只读配置对象」「常量表」「不可变数据快照」。

6. **与类字段 / `Object.defineProperty` 的关系**。冻结是把已有属性的特性改掉，而不是新增属性；因此冻结后调用 `Object.defineProperty()` 修改已有属性会抛 `TypeError`。

---

## 四、高级定时器

JavaScript 是单线程的：所有代码都在一个线程上执行，**同一时刻只能有一段代码在跑**。`setTimeout` 和 `setInterval` 只是「在未来的某个时刻把一段代码排进任务队列」，并不能真正并行，也不能保证精确的触发时刻。

### 4.1 定时器的实际行为

```js
setTimeout(function () { /* ... */ }, 1000);
```

这行代码的含义是「**至少** 1 秒后执行」，而不是「恰好 1 秒后执行」：

- 回调函数要等主线程上正在执行的代码执行完、轮到它时才真正执行；如果主线程忙（比如有一个耗时 3 秒的循环），回调会被推迟。
- 回调是**异步**的：注册定时器后，当前同步代码立刻继续执行。
- 浏览器对嵌套定时器的最小间隔有限制（HTML 规范要求嵌套超过 5 层的定时器最小间隔不低于 4ms），并且会对后台标签页做节流。所以「用定时器实现 1ms 级高精度计时」是不可靠的。

### 4.2 重复定时器的陷阱

`setInterval(fn, 100)` 假设「每隔 100ms 执行一次 fn」。但如果 `fn` 本身执行时间超过 100ms，或者主线程被占用，就会出现**回调堆积**（前一个还没执行完，后一个已经排进队列）：

```js
// 危险写法
setInterval(function () {
  doHeavyWork();   // 如果偶尔耗时 > 100ms，回调会越积越多
}, 100);
```

更稳妥的做法是**用 `setTimeout` 链式调度**——每次回调执行完，再安排下一次：

```js
function loop() {
  doHeavyWork();
  setTimeout(loop, 100);   // 保证两次执行之间至少间隔 100ms
}
setTimeout(loop, 100);
```

```text
setInterval 堆积（间隔 100ms，任务偶尔耗时 150ms）

  时间轴  0ms    100ms   200ms   300ms   400ms
  队列    [fn1]  [fn2]   [fn3]   [fn4]   ...
  执行    fn1──────────▶(150ms)
                 fn2 排队中… fn3 排队中… → 越积越多，页面卡死

链式 setTimeout（每次执行完再排下一次）

  时间轴  0ms    100ms   250ms   350ms   500ms
  队列    [fn1]
  执行    fn1──────────▶(150ms)  → 执行完才 setTimeout(loop, 100)
                                     下一轮 250ms 开始 → 永不堆积
```

图解说明：

- `setInterval` 按**固定时间点**排队，不看上一次是否执行完，因此任务变慢时必然堆积。
- 链式 `setTimeout` 按**固定间隔**调度，保证两次执行之间至少隔开指定时间，代价是整体节奏被拉长。
- 无论哪种写法，组件销毁时都要 `clearTimeout` / `clearInterval`，否则闭包持有的引用会一直存活。

区别：

- `setInterval`：按固定**时间点**触发，可能堆积、可能丢帧。
- 链式 `setTimeout`：按固定**间隔**触发，绝不堆积；代价是如果任务耗时很长，整体节奏会被拉长。

另外，组件销毁时务必 `clearTimeout` / `clearInterval`，否则闭包持有的 DOM 引用和定时器会一直存活，造成内存泄漏。

### 4.3 数组分块（array chunking）

要在页面上处理一个超大数组（比如 10 万条数据）时，一次性跑完会阻塞主线程，导致页面「卡死」无响应。**数组分块**的思路是：把大任务切成小块，每块之间把控制权交还给浏览器。

```js
function chunk(array, process, context) {
  setTimeout(function () {
    // 取出下一块并处理
    var item = array.shift();
    process.call(context, item);

    // 队列里还有数据，就再排一次
    if (array.length > 0) {
      setTimeout(arguments.callee, 100);
    }
  }, 100);
}

// 用法
var data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
function printValue(item) {
  console.log(item);
}
chunk(data, printValue);
```

```text
数组分块：把长任务切碎，把控制权还给浏览器

  不分块（一次跑完）
  主线程 ██████████████████████████████████████  10 万条
          ↑ 期间页面无法响应任何输入、无法重绘 → 「卡死」

  分块（每批之间让出主线程）
  主线程 ██  ░░  ██  ░░  ██  ░░  ██  ░░  ██  ░░  ...
          批   空闲 批   空闲 批   空闲
          ↑ 空闲窗口内浏览器可以处理输入、滚动、渲染
```

图解说明：

- 分块解决的是**响应性**问题而不是总耗时问题：总工作量不变，但中间可以穿插用户交互与渲染。
- 间隔值是「喘息时间」与「吞吐」的取舍，间隔越长页面越流畅、任务跑得越慢。
- 只是为了不阻塞 UI 时，优先考虑 `requestAnimationFrame`（与渲染帧同步）或 Web Worker（真正并行）。

要点：

- 每次只处理一个（或几个）元素，`100ms` 的间隔既给浏览器喘息时间，也限制了脚本对 CPU 的占用。
- `array.shift()` 会**修改原数组**；如果不想改动入参，应先复制一份，或改用索引游标：
  ```js
  function chunkByIndex(array, process, context) {
    var index = 0;
    var step = 10;   // 每批处理 10 个
    setTimeout(function () {
      var end = Math.min(index + step, array.length);
      for (; index < end; index++) {
        process.call(context, array[index]);
      }
      if (index < array.length) {
        setTimeout(arguments.callee, 100);
      }
    }, 100);
  }
  ```
- `arguments.callee` 在严格模式下不可用，ES5+ 应改用具名函数表达式。

**现代替代方案**：如果只是「不阻塞 UI」，优先考虑 `requestAnimationFrame`（与渲染帧同步）或 Web Worker（真正的多线程）。分块处理仍然适用于「需要与用户交互穿插进行」的批处理场景。

### 4.4 函数节流（throttling）

某些事件会在极短时间内**连续、大量**触发：`mousemove`、`scroll`、`resize`、`keydown`、`touchmove`。如果每次触发都执行重逻辑（DOM 查询、布局计算、网络请求），页面会明显卡顿。

**函数节流**的思想是：设定一个时间阈值，在阈值时间内**最多执行一次**。

```js
function throttle(method, context) {
  clearTimeout(method.tId);          // 取消上一次未执行的定时器
  method.tId = setTimeout(function () {
    method.call(context);            // 延迟执行
  }, 100);
}

function resizeDiv() {
  var div = document.getElementById("myDiv");
  div.style.height = div.offsetWidth + "px";
}

window.onresize = function () {
  throttle(resizeDiv);
};
```

这个实现属于**防抖（debounce）**：只有事件停止触发 100ms 后才执行一次。两种策略的区别：

| | 防抖（debounce） | 节流（throttle） |
| --- | --- | --- |
| 触发方式 | 事件**停止**后延迟执行一次 | 固定间隔内**最多执行一次** |
| 典型场景 | 搜索框输入联想、表单校验、窗口 resize 结束后重算 | 滚动加载、拖拽跟随、滚动进度条 |
| 连续触发时的表现 | 一直不执行，直到停下来 | 按固定节奏执行 |

按固定节奏执行的节流写法：

```js
function throttleByTime(fn, wait) {
  var last = 0;
  return function () {
    var now = Date.now();
    if (now - last >= wait) {
      last = now;
      fn.apply(this, arguments);
    }
  };
}
```

两者也可以组合（先节流保证有反馈、再防抖保证最终状态正确），具体看业务需要。

---

## 五、自定义事件

自定义事件（custom event）的核心是**观察者模式（observer pattern）**：一个对象（发布者）维护一份订阅列表，订阅者把回调注册进来；当「某件事发生」时，发布者遍历列表并逐个通知订阅者。

它的价值在于**解耦**：模块 A 不需要知道模块 B、C、D 的存在，只需要「喊一声」，感兴趣的人自己来听。

### 5.1 手写实现

```js
function EventTarget() {
  this.handlers = {};   // 事件名 → 回调数组
}

EventTarget.prototype = {
  constructor: EventTarget,

  // 订阅
  addHandler: function (type, handler) {
    if (typeof this.handlers[type] === "undefined") {
      this.handlers[type] = [];
    }
    this.handlers[type].push(handler);
  },

  // 发布
  fire: function (event) {
    if (!event.target) {
      event.target = this;
    }
    if (!event.type) {
      throw new Error("Event object missing 'type' property.");
    }
    var handlers = this.handlers[event.type];
    if (handlers instanceof Array) {
      for (var i = 0, len = handlers.length; i < len; i++) {
        handlers[i](event);
      }
    }
  },

  // 取消订阅
  removeHandler: function (type, handler) {
    if (this.handlers[type] instanceof Array) {
      var handlers = this.handlers[type];
      for (var i = 0, len = handlers.length; i < len; i++) {
        if (handlers[i] === handler) {
          break;
        }
      }
      handlers.splice(i, 1);
      return;
    }
  }
};
```

使用示例：

```js
function handleMessage(event) {
  alert("Message received: " + event.message);
}

// 创建目标对象
var target = new EventTarget();

// 注册事件
target.addHandler("message", handleMessage);

// 触发事件
target.fire({ type: "message", message: "Hello world!" });
// 弹出 "Message received: Hello world!"

// 移除事件
target.removeHandler("message", handleMessage);
target.fire({ type: "message", message: "Hello world!" });
// 这次什么也不会发生
```

`fire()` 中对 `event.target` 的补全是关键设计：它让订阅者知道「是谁发出的事件」，而无需把发布者引用传进来。

```mermaid
sequenceDiagram
    participant P as 发布者 EventTarget
    participant H as handlers 订阅表
    participant S1 as 订阅者 A
    participant S2 as 订阅者 B
    S1->>H: addHandler("message", fnA)
    S2->>H: addHandler("message", fnB)
    P->>P: fire({ type: "message", message })
    P->>P: 补全 event.target = this
    P->>H: 取出 handlers["message"] 数组
    H->>S1: fnA(event)
    H->>S2: fnB(event)
    Note over P,S2: 发布者不知道谁在听；订阅者靠 event.target 知道是谁发的
```

图解说明：

- 观察者模式的全部状态就是那张「事件名 → 回调数组」的表，复杂度低但解耦效果明显。
- `fire()` 里补全 `event.target` 是关键设计：订阅者不需要拿到发布者引用也能知道事件来源。
- 三个必须注意的点：注销要传同一个函数引用、遍历时不要 `splice`、回调抛异常会中断后续通知。

### 5.2 混入与继承

为了让普通对象也拥有事件能力，可以把事件能力**混入**（mixin）到目标对象上：

```js
function mixin(target, source) {
  for (var key in source) {
    if (Object.prototype.hasOwnProperty.call(source, key)) {
      target[key] = source[key];
    }
  }
}

function Person(name) {
  this.name = name;
}

var person = new Person("Nicholas");
mixin(person, EventTarget.prototype);

person.addHandler("message", handleMessage);
person.fire({ type: "message", message: "Hello world!" });
```

### 5.3 使用 DOM 原生事件机制

浏览器本身也提供了创建和派发自定义事件的 API（DOM Level 2 事件规范）：

```js
var div = document.getElementById("myDiv");

div.addEventListener("myevent", function (event) {
  alert("Custom event: " + event.detail);
});

// 创建事件
var event = document.createEvent("CustomEvent");
event.initCustomEvent("myevent", true, false, "Hello world!");
div.dispatchEvent(event);
```

`initCustomEvent(type, canBubble, cancelable, detail)` 的四个参数分别是：事件名、是否冒泡、是否可取消、附加数据。

现代浏览器中更推荐用 `CustomEvent` 构造函数（IE 不支持，需要兼容时请用 `document.createEvent`）：

```js
var event = new CustomEvent("myevent", {
  bubbles: true,
  cancelable: false,
  detail: { id: 1 }
});
div.dispatchEvent(event);
```

> 具体可用方式以目标浏览器版本为准。在现代项目中，更常见的选择是使用成熟的发布订阅库，或在 React / Vue 等框架中直接使用它们自带的事件机制；手写实现主要用于「无依赖的小型页面」或「框架之外的基础设施」。

### 5.4 注意事项

- **取消订阅必须保留同一个函数引用**。`removeHandler(type, handler)` 用的是 `===` 比较，如果注册的是匿名函数或每次调用都返回新函数的绑定（`fn.bind()`），就永远移除不掉。正确做法是把回调存成变量再注册。
- **在 `fire` 过程中修改订阅列表**要小心：用索引遍历时 `splice` 会导致跳过元素。
- **回调里抛异常会中断后续订阅者的通知**。稳妥做法是把每个回调包在 `try/catch` 里，或用 `setTimeout` 让回调异步执行。

---

## 六、拖放

拖放（drag and drop）是「自定义事件」的一个经典应用场景：把「按下—移动—松开」的鼠标事件翻译成有业务含义的「开始拖动 / 正在拖动 / 放下」三个自定义事件。

基本流程：

1. `mousedown`：记录起始坐标，创建拖动标记，设置「正在拖动」状态；
2. `mousemove`：如果处于拖动状态，计算位移，更新被拖动元素的位置；
3. `mouseup`：清除拖动标记，触发「放下」事件，让订阅者做后续处理。

```js
var DragDrop = (function () {
  var dragging = null;
  var diffX = 0;
  var diffY = 0;

  function handleEvent(event) {
    event = event || window.event;
    var target = event.target || event.srcElement;

    switch (event.type) {
      case "mousedown":
        if (target.className.indexOf("draggable") > -1) {
          dragging = target;
          diffX = event.clientX - target.offsetLeft;
          diffY = event.clientY - target.offsetTop;
        }
        break;

      case "mousemove":
        if (dragging !== null) {
          // 订阅者可以在这里做边界检查
          dragging.style.left = (event.clientX - diffX) + "px";
          dragging.style.top = (event.clientY - diffY) + "px";
        }
        break;

      case "mouseup":
        dragging = null;
        break;
    }
  }

  return {
    enable: function () {
      document.addEventListener("mousedown", handleEvent);
      document.addEventListener("mousemove", handleEvent);
      document.addEventListener("mouseup", handleEvent);
    },
    disable: function () {
      document.removeEventListener("mousedown", handleEvent);
      document.removeEventListener("mousemove", handleEvent);
      document.removeEventListener("mouseup", handleEvent);
    }
  };
})();

DragDrop.enable();
```

```mermaid
stateDiagram-v2
    [*] --> 空闲
    空闲 --> 拖动中: mousedown 命中 .draggable<br/>记录 diffX / diffY
    拖动中 --> 拖动中: mousemove<br/>left = clientX - diffX<br/>top = clientY - diffY
    拖动中 --> 空闲: mouseup<br/>dragging = null（可触发『放下』事件）
    空闲 --> 空闲: mousemove 被忽略（dragging === null）
    note right of 拖动中
        mousemove 必须挂在 document 上
        否则鼠标快于元素时会丢事件
    end note
```

图解说明：

- 拖放的本质是一个只有两个状态的小状态机：是否持有 `dragging` 引用决定 `mousemove` 是否生效。
- `diffX` / `diffY` 记录鼠标与元素左上角的偏移，不处理的话按下瞬间元素会「跳」到鼠标位置。
- `mousemove` 挂在 `document` 上而不是被拖元素上，因为鼠标移动速度可能超过元素跟随速度。

实现要点：

- **`diffX` / `diffY` 记录的是「鼠标位置与元素左上角的偏移」**。如果不做这个处理，元素左上角会在按下瞬间「跳」到鼠标位置。
- **`mousemove` 挂在 `document` 上而不是被拖元素上**。鼠标移动速度可能超过元素跟随速度，挂在元素上会「丢事件」。
- 建议在 `mousedown` 时调用 `event.preventDefault()`，防止浏览器默认的文本选中行为干扰拖动。
- **现代替代方案**：HTML5 原生拖放 API（`draggable="true"`、`dragstart` / `dragover` / `drop` 事件、`dataTransfer`）已经能在主流浏览器中使用，且支持跨窗口、跨应用的拖放；而**触摸设备**需要用 Pointer Events（`pointerdown` / `pointermove` / `pointerup`）或 Touch Events 另行适配。具体支持情况以目标浏览器版本为准。

---

## 七、常见问题与注意事项

1. **不要为了「技巧」牺牲可读性**。惰性载入、柯里化、手写 `bind` 这类模式会让代码路径变得隐晦。**先写清楚，再优化**，并且在必要时加注释说明为什么这样写。

2. **`this` 丢失是最高频的问题**。回调场景中 `this` 指向的不是你期望的对象。优先使用 `Function.prototype.bind()` 或箭头函数（箭头函数没有自己的 `this`，会捕获定义时的外层 `this`），不要随手写 `var self = this`（能用但会到处传递，容易漏）。

3. **手写 `bind` / `partial` 不要再用了**。ES5 起 `Function.prototype.bind` 是标准实现，语义一致且有引擎优化；只有兼容极老环境时才考虑手写版本。

4. **防篡改对象必须配合严格模式**，否则违规操作会静默失败，调试成本极高。

5. **冻结是浅层的**。需要深度不可变时自己递归，并处理循环引用。

6. **`setInterval` 可能堆积**。长任务场景改用链式 `setTimeout`；组件卸载时清理定时器。

7. **高频事件必须节流或防抖**。`scroll`、`resize`、`mousemove` 上直接挂重逻辑是页面卡顿的常见原因。

8. **`typeof` 不能用来判断对象的具体类型**。用 `Object.prototype.toString.call()` 或 `Array.isArray()`。

9. **`new Function` / `eval` 慎用**。性能差、作用域受限、且有代码注入风险。

10. **自定义事件要管理好订阅生命周期**。注册了不注销会让被订阅者无法被垃圾回收；批量注销时注意 `splice` 导致的遍历跳过问题。

---

## 八、小结

- **高级函数**：安全类型检测（`Object.prototype.toString.call`）解决跨环境类型判断；作用域安全的构造函数防御「忘记 `new`」；惰性载入把特性检测的成本降到一次；函数绑定（`bind`）解决回调中的 `this` 丢失；柯里化与部分函数应用用于参数复用与延迟求值；`new Function` 只在必须动态生成代码时使用。
- **防篡改对象**：不可扩展（禁新增）→ 密封（再禁删除与类型转换）→ 冻结（再禁写值），三者都是浅层的，且在非严格模式下违规操作静默失败。
- **高级定时器**：定时器只能保证「不早于」指定时间触发；`setInterval` 有堆积风险，长任务改用链式 `setTimeout`；大数据量处理用数组分块；高频事件用节流或防抖。
- **自定义事件**：本质是观察者模式，用发布订阅解耦模块；手写实现要注意注销时保留同一函数引用、遍历时修改列表的坑。
- **拖放**：自定义事件的典型应用，用「mousedown / mousemove / mouseup + 偏移量」实现；现代项目优先考虑 HTML5 原生拖放 API 与 Pointer Events。

这些技巧的共同点，是**利用 JavaScript 的动态性把「一次性成本」和「重复成本」分开**：能提前算好的不重复算，能共享的不重复创建，能解耦的不硬编码。掌握它们的前提，是先把对象、原型、闭包、`this`、事件循环这些基础机制理解透彻。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
