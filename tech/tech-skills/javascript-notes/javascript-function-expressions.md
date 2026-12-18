---
title: JavaScript<函数表达式>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<函数表达式>

> **一句话**：函数在 JavaScript 里是「值」，因此可以赋值、传参、返回、装进闭包；理解「函数何时被创建、它的作用域链上有什么、`this` 由谁决定」，就掌握了闭包、IIFE、模块模式这一整片高级特性。

函数表达式是 JavaScript 中的一个既强大又容易令人困惑的特性。定义函数的方式有两种：一种是函数声明，另一种就是函数表达式。函数声明的语法是这样的：

```javascript
function functionName(arg0, arg1, arg2) {
  // 函数体
}
```

首先是 `function` 关键字，然后是函数的名字，这就是指定函数名的方式。Firefox、Safari、Chrome 和 Opera 都给函数定义了一个非标准的 `name` 属性，通过这个属性可以访问到给函数指定的名字。这个属性的值永远等于跟在 `function` 关键字后面的标识符。

```javascript
// 早期只在 Firefox、Safari、Chrome 和 Opera 有效；现代规范已将其标准化
alert(functionName.name);   // "functionName"
```

关于函数声明，它的一个重要特征就是**函数声明提升（function declaration hoisting）**，意思是在执行代码之前会先读取函数声明。这就意味着可以把函数声明放在调用它的语句后面。

```javascript
sayHi();                 // 先调用

function sayHi() {      // 后声明
  alert("Hi!");
}
```

这个例子不会抛出错误，因为在代码执行之前会先读取函数声明。

第二种创建函数的方式是使用函数表达式。函数表达式有几种不同的语法形式。下面是最常见的一种形式：

```javascript
var functionName = function (arg0, arg1, arg2) {
  // 函数体
};
```

这种形式看起来好像是常规的变量赋值语句，即创建一个函数并将它赋值给变量 `functionName`。这种情况下创建的函数叫做**匿名函数（anonymous function）**，因为 `function` 关键字后面没有标识符。（匿名函数有时候也叫拉姆达函数。）匿名函数的 `name` 属性是空字符串。

函数表达式与其他表达式一样，在使用前必须先赋值。以下代码会导致错误：

```javascript
sayHi();   // 错误；函数还不存在

var sayHi = function () {
  alert("Hi!");
};
```

## 一、背景：函数是一等公民

在 JavaScript 中，函数不是“语法结构”，而是**一种值**：它可以被赋值给变量、作为参数传递、作为返回值返回、存储在数据结构里，甚至拥有自己的属性和方法。这门语言中的“函数是一等公民”是理解闭包、回调、模块模式等高级特性的前提。

创建函数对象主要有三种方式：

```javascript
// 1. 函数声明（有名字，会提升）
function add(a, b) { return a + b; }

// 2. 函数表达式（赋值给变量）
var subtract = function (a, b) { return a - b; };

// 3. 命名函数表达式（罕见但有特定用途，见第三节）
var multiply = function multiplyFn(a, b) { return a * b; };
```

此外还有 `Function` 构造函数（`new Function("a", "b", "return a + b")`）与箭头函数（`var f = (a, b) => a + b`），前者因为等价于 `eval`、性能差而极少使用，后者在现代代码中非常普遍。

```mermaid
mindmap
  root((函数是一等公民))
    创建方式
      函数声明 会提升
      函数表达式 赋值时创建
      命名函数表达式
      箭头函数
      Function 构造函数
    可以当作值
      赋给变量
      作为参数传入
      作为返回值返回
      存进数组与对象
    由此长出的特性
      回调
      闭包
      函数工厂
      模块模式
      防抖与节流
      记忆化
```

图解说明：

- 「一等公民」只有一个含义：**函数和数字、字符串一样，是可以自由传递的值**，没有任何特殊限制。
- 树上半部分讲「怎么造出来」，下半部分讲「造出来之后能干什么」——闭包、模块模式、防抖全都是从「函数能当返回值」这一条推出来的。
- 掌握这张图的顺序建议自上而下：先分清声明与表达式的创建时机，再理解闭包，最后才是模块模式这类组织代码的套路。

## 二、函数声明与函数表达式的区别

### 2.1 提升行为的差异

这是两者最核心、也是最容易踩坑的区别：

```javascript
// 函数声明：整个函数体被提升，可以在声明之前调用
console.log(typeof declared);      // "function"
function declared() {}

// 函数表达式：只有变量声明被提升，赋值发生在执行到该行时
console.log(typeof expressed);     // "undefined"
var expressed = function () {};
console.log(typeof expressed);     // "function"
```

可以这样理解：**函数声明在“进入作用域”时就被完整创建；函数表达式则是先创建变量（值为 `undefined`），等执行流走到赋值语句时才创建函数对象。**

```text
进入作用域（执行前）          执行到该行时
─────────────────────────────────────────────────────────
函数声明                        function declared(){}
  declared ──► [函数对象]              （早已存在，可直接调用）

函数表达式                      var expressed = function(){};
  expressed ──► undefined  ───► 走到这一行才赋值 ──► [函数对象]
                  │
                  └─► 此时调用 → TypeError: expressed is not a function
```

图解说明：

- 两条线的差别只发生在「进入作用域」那一刻：声明已经指向函数对象，表达式只有 `undefined`。
- 所以 `typeof declared === "function"` 而 `typeof expressed === "undefined"`，这是判断两者最直接的现场证据。
- 实践含义：把函数当成值来传递时用表达式（可以在条件分支里创建），需要「先调用后定义」时用声明。

### 2.2 何时使用哪种形式

- 需要在声明之前调用（或者希望代码自上而下可读）时，用**函数声明**。
- 需要把函数作为**值**使用时（赋值给变量、作为参数、作为返回值、立即执行），用**函数表达式**。
- 需要**条件性地创建函数**时，只能用函数表达式：

```javascript
// 函数声明在块中不推荐，行为在不同环境下不一致（以具体版本为准）
var fn;
if (isDebug) {
  fn = function () { console.log("调试模式"); };
} else {
  fn = function () { /* 什么都不做 */ };
}
```

> 提示：ES6 之后，块级作用域中的函数声明行为已经规范化，但在需要兼容旧环境的代码里仍然建议用函数表达式或 `const f = () => {}`。

### 2.3 语法识别技巧

判断一段代码是函数声明还是函数表达式，最简单的办法是看 `function` 关键字出现的位置：**出现在语句开头（期望语句的位置）就是声明，否则就是表达式**。

```javascript
// 函数声明
function foo() {}

// 函数表达式（赋值右边、参数位置、括号里都是表达式位置）
var bar = function () {};
setTimeout(function () {}, 100);
(function () {})();
!function () {}();
```

最后两行的 `!` 和括号不是为了“执行某种魔法”，而是为了**把函数声明的位置变成表达式位置**，这样后面的 `()` 才是调用而不是语法错误。

## 三、递归

递归函数是调用自身的函数，经典例子是阶乘：

```javascript
function factorial(num) {
  if (num <= 1) {
    return 1;
  } else {
    return num * factorial(num - 1);
  }
}

console.log(factorial(5));   // 120
```

### 3.1 arguments.callee 的陷阱

上面的写法有一个隐患：函数内部用**函数名**调用自己，如果函数名被重新赋值，递归就会失败：

```javascript
var trueFactorial = factorial;
factorial = function () {
  return 0;
};

console.log(trueFactorial(5));   // 0 而不是 120
```

经典解决方案是使用 `arguments.callee`，它指向当前正在执行的函数：

```javascript
function factorial(num) {
  if (num <= 1) {
    return 1;
  } else {
    return num * arguments.callee(num - 1);
  }
}

var trueFactorial = factorial;
factorial = function () { return 0; };
console.log(trueFactorial(5));   // 120，结果正确
```

**但 `arguments.callee` 在严格模式下被禁止使用**，访问它会抛出 `TypeError`。因此更推荐使用**命名函数表达式**：

```javascript
var factorial = (function f(num) {
  if (num <= 1) {
    return 1;
  } else {
    return num * f(num - 1);      // 用 f 而不是 factorial
  }
});

console.log(factorial(5));        // 120
```

命名函数表达式的名字 `f` 只在函数内部可见，外部无法访问；同时它不会随外部变量被覆盖而失效。

### 3.2 现代写法

在现代代码中，最简单、最安全的递归写法是**把递归函数放在 `const` 声明里**：

```javascript
const factorial = function (num) {
  return num <= 1 ? 1 : num * factorial(num - 1);
};
```

`const` 保证变量不会被重新赋值，因此递归引用天然安全，也不需要 `arguments.callee`。

```text
factorial(5) 的调用栈（每层都要保存现场，返回时逐层相乘）

  栈顶                                            栈底
  ┌──────────────┐
  │ factorial(1) │ → 命中终止条件 → return 1
  ├──────────────┤
  │ factorial(2) │ → 2 * 1  = 2
  ├──────────────┤
  │ factorial(3) │ → 3 * 2  = 6
  ├──────────────┤
  │ factorial(4) │ → 4 * 6  = 24
  ├──────────────┤
  │ factorial(5) │ → 5 * 24 = 120
  └──────────────┘
  ↑ 深度与 n 成正比；缺终止条件时栈一路向上顶 → RangeError
```

图解说明：

- 每一层栈帧都保存着自己的参数与「返回后要做的乘法」，所以递归的内存开销与深度成正比。
- 终止条件必须能在「每一层都可能被问到」的位置命中，否则栈会一直增长直到溢出。
- 这也解释了为什么递归的函数名必须稳定：每一层都靠同一个名字找到自己，名字被改写整条链就断了。

### 3.3 递归的工程注意事项

- **必须有终止条件**，否则会栈溢出（`RangeError: Maximum call stack size exceeded`）。
- 深度很大时考虑**尾递归优化**（是否生效以具体版本为准，主流引擎支持并不一致）或改写为循环。
- 递归返回后要记住“每个栈帧都要保存现场”，内存开销与深度成正比。

## 四、闭包

### 4.1 什么是闭包

**闭包（closure）是指有权访问另一个函数作用域中的变量的函数。** 创建闭包的常见方式是在一个函数内部创建另一个函数：

```javascript
function createComparisonFunction(propertyName) {
  // 内部函数引用了外部函数的参数 propertyName
  return function (object1, object2) {
    var value1 = object1[propertyName];
    var value2 = object2[propertyName];
    if (value1 < value2) {
      return -1;
    } else if (value1 > value2) {
      return 1;
    } else {
      return 0;
    }
  };
}

var compareByName = createComparisonFunction("name");
var result = compareByName({ name: "Bob" }, { name: "Alice" });
console.log(result);   // 1（"Bob" > "Alice"）
```

当内部函数被返回并在外部执行时，它**仍然可以访问 `createComparisonFunction` 的参数 `propertyName`**——即使那个函数早已执行完毕。这就是闭包。

### 4.2 作用域链与执行环境

要理解闭包为什么能记住变量，需要三层概念：

1. **执行环境（execution context）**：每个函数调用都会创建一个执行环境，其中保存了变量对象、作用域链和 `this`。
2. **作用域链（scope chain）**：函数创建时会保存一份**外部作用域的引用**，执行时把它与自己的变量对象拼成链。
3. **垃圾回收与引用**：只要还有函数引用着某个作用域，这个作用域的变量对象就不会被回收——这正是闭包既能保存数据、又可能造成内存泄漏的原因。

```javascript
var scope = "global";

function outer() {
  var scope = "outer";

  function inner() {
    console.log(scope);   // 沿作用域链向外查找
  }

  inner();
}

outer();   // 输出 "outer"，而不是 "global"
```

标识符解析总是**从最内层作用域开始逐层向外查找**，找到第一个就停止。因此内部变量会遮蔽外部同名变量。

```text
作用域链（查找 scope 时从内向外）

  inner 的执行环境
  ┌──────────────────────────┐
  │ 变量对象 inner           │  ← 先找这里
  │   （无 scope 声明）       │
  ├──────────────────────────┤
  │ 变量对象 outer           │  ← 找到 scope = "outer" 停止
  │   scope = "outer"        │
  ├──────────────────────────┤
  │ 变量对象 global          │  ← 被遮蔽，永远走不到
  │   scope = "global"       │
  └──────────────────────────┘

闭包的关键：outer() 执行完毕后，只要 inner 还被引用，
           「变量对象 outer」就不会被垃圾回收 —— inner 的作用域链仍指着它。
```

图解说明：

- 作用域链在函数**创建**时就已经确定了指向（保存的是外部作用域的引用），执行时只是把它和自己的变量对象拼起来。
- 查找是「由内向外、命中即停」，所以同名变量会遮蔽外层，而不是合并。
- 内存示意里最重要的一行：外部函数返回后，只要内部函数还活着，那一层的变量对象就一直被引用着——这既是闭包能记住数据的原理，也是泄漏的来源。

### 4.3 闭包与变量：一个经典陷阱

闭包保存的是**变量本身**，而不是创建那一刻的值。这是循环中创建闭包最常见的错误：

```javascript
function createFunctions() {
  var result = [];

  for (var i = 0; i < 10; i++) {
    result[i] = function () {
      return i;      // 引用的是同一个 i
    };
  }

  return result;
}

var funcs = createFunctions();
console.log(funcs[0]());   // 10
console.log(funcs[5]());   // 10
console.log(funcs[9]());   // 10
```

所有函数引用的都是**同一个 `i`**，而循环结束时 `i` 已经是 10，所以全部返回 10。经典修复方式是**再包一层函数，把当前值传进去**：

```mermaid
flowchart TD
    subgraph 错法[var i 只创建一个绑定]
      V[同一个变量 i] --> F1[funcs 0 读 i]
      V --> F2[funcs 5 读 i]
      V --> F3[funcs 9 读 i]
      V --> R[循环结束 i 变成 10<br/>三个函数全部返回 10]
    end
    subgraph 对法[每次迭代一个新绑定]
      N1[IIFE 参数 num 0] --> G1[funcs 0 返回 0]
      N2[IIFE 参数 num 5] --> G2[funcs 5 返回 5]
      N3[IIFE 参数 num 9] --> G3[funcs 9 返回 9]
      L[let i 每次迭代<br/>创建新的块级绑定] --> N1
      L --> N2
      L --> N3
    end
```

图解说明：

- 错法的根因不是「闭包」，而是 **`var` 只有一个绑定**：十个函数共享同一个变量，读取的永远是最新值。
- IIFE 修复的实质是「用参数把值复制一份」，每层 IIFE 都拥有独立的 `num`；`let` 则是由语言直接为每次迭代创建新绑定。
- 结论：闭包捕获的是**变量本身**，不是创建那一刻的值；想捕获值，要么复制一份（参数/`const`），要么用 `let`。

```javascript
function createFunctions() {
  var result = [];

  for (var i = 0; i < 10; i++) {
    result[i] = (function (num) {     // 立即执行，num 是每次的 i 副本
      return function () {
        return num;
      };
    })(i);
  }

  return result;
}

var funcs = createFunctions();
console.log(funcs[0]());   // 0
console.log(funcs[5]());   // 5
console.log(funcs[9]());   // 9
```

在现代代码中，用 `let` 就能彻底解决问题，因为 `let` 每次迭代都会创建一个新的块级绑定：

```javascript
function createFunctions() {
  var result = [];
  for (let i = 0; i < 10; i++) {     // let：每次迭代一个全新的 i
    result[i] = function () { return i; };
  }
  return result;
}
```

### 4.4 闭包中的 this

闭包里的 `this` 是最容易被误判的东西：**`this` 在函数被调用时才确定，与函数在哪里定义无关**（箭头函数除外）。

```javascript
var name = "The Window";
var object = {
  name: "My Object",

  getNameFunc: function () {
    // 这里的 this 是 object
    return function () {
      // 内部函数独立调用时，this 是全局对象（非严格模式）
      return this.name;
    };
  }
};

console.log(object.getNameFunc()());   // "The Window"
```

`object.getNameFunc()` 返回内部函数后，这行代码是以**普通函数方式**调用它的（`xxx()`），此时 `this` 指向全局对象，所以得到 "The Window"。

```mermaid
flowchart TD
    A[一个函数被调用] --> B{怎么调用的?}
    B -->|obj.method 形式| C[this = obj]
    B -->|普通函数 fn 形式| D[this = 全局对象<br/>严格模式下是 undefined]
    B -->|new Fn 形式| E[this = 新建的实例]
    B -->|call apply bind| F[this = 显式指定的对象]
    C --> G[与函数在哪里定义无关]
    D --> G
    E --> G
    F --> G
    H[箭头函数] --> I[不创建自己的 this<br/>直接沿用外层词法 this]
```

图解说明：

- 判定 `this` 的唯一依据是**调用方式**，而不是定义位置——闭包把函数带到别处执行，`this` 仍然由「谁调用它」决定。
- 内部函数被 `return` 出去后以 `xxx()` 形式调用，就落入「普通函数」这一格，`this` 变成全局对象（非严格模式）。
- 三种修复手段分别对应图上的三条边：存 `that = this`（把值提前固定）、箭头函数（走词法 this 这一格）、`bind`（显式指定）。

两种经典修复方式：

```javascript
// 方案一：把 this 存进闭包变量（经典写法）
var object = {
  name: "My Object",
  getNameFunc: function () {
    var that = this;              // 捕获当前的 this
    return function () {
      return that.name;
    };
  }
};
console.log(object.getNameFunc()());   // "My Object"

// 方案二：使用箭头函数（现代写法，this 词法绑定）
var object2 = {
  name: "My Object",
  getNameFunc: function () {
    return () => this.name;       // 箭头函数不创建自己的 this
  }
};
console.log(object2.getNameFunc()());   // "My Object"
```

**箭头函数没有自己的 `this`、`arguments`、`prototype`**，它直接使用外层作用域的 `this`。这一特性让回调中的 `this` 问题迎刃而解，是现代代码优先使用箭头函数的重要原因之一。

### 4.5 内存泄漏

闭包会持有外部作用域的引用，因此**比普通函数占用更多内存**。历史上最典型的问题发生在 IE8 及更早版本：DOM 元素与闭包互相引用时，垃圾回收无法回收这些对象。

```javascript
// 历史问题：闭包引用 DOM 元素，DOM 元素的处理程序又引用闭包
function assignHandler() {
  var element = document.getElementById("someElement");
  element.onclick = function () {
    console.log(element.id);       // 引用 element
  };
}
```

上面的代码在旧版 IE 中可能造成泄漏。常见的修复办法是在不需要时解除引用：

```javascript
function assignHandler() {
  var element = document.getElementById("someElement");
  var id = element.id;                 // 只保留需要的数据

  element.onclick = function () {
    console.log(id);                   // 不再引用 element
  };

  element = null;                      // 解除对 DOM 元素的引用
}
```

现代浏览器的垃圾回收器已经能处理这种循环引用，但**“不要让闭包无谓地持有大对象”依然是通用的性能准则**：只保留真正需要的值，必要时主动置 `null`。

### 4.6 闭包的合理用途

闭包不是“需要避免的坑”，而是函数式编程的基石：

- **数据私有化**：把变量藏在函数作用域里，只暴露受控的访问函数。
- **函数工厂**：根据参数生成不同行为的函数（`createComparisonFunction` 就是典型）。
- **模块模式**：用立即执行函数把一组状态和方法封装起来。
- **防抖与节流**：在返回的函数中保存计时器 ID 与上次执行时间。
- **记忆化（memoization）**：用闭包中的缓存对象保存计算结果。

## 五、模仿块级作用域

### 5.1 JavaScript 没有（传统意义上的）块级作用域

在 ES6 之前，JavaScript 只有**函数作用域**：`var` 声明的变量在整个函数内可见，块（`if`、`for` 的花括号）不产生新作用域。

```javascript
function outputNumbers(count) {
  for (var i = 0; i < count; i++) {
    console.log(i);       // 0 1 2
  }
  console.log(i);         // 3 —— i 依然可见！
}

outputNumbers(3);
```

`i` 在循环结束后仍然存在，这是很多初学者的第一个“意外”。

### 5.2 用立即执行函数模仿块级作用域

在 ES6 之前，用**匿名函数表达式 + 立即执行**（IIFE，Immediately Invoked Function Expression）可以模拟出块级作用域：

```javascript
function outputNumbers(count) {
  (function () {             // 匿名函数表达式，创建独立作用域
    for (var i = 0; i < count; i++) {
      console.log(i);
    }
  })();

  console.log(typeof i);      // "undefined" —— i 已经不存在了
}

outputNumbers(3);
```

在循环中用 IIFE 隔离变量也是经典做法（见 4.3 节的修复方案）。

### 5.3 IIFE 的写法与原理

```javascript
(function () { /* ... */ })();     // 最常见：括号包住函数表达式
(function () { /* ... */ }());     // 括号在调用处
!function () { /* ... */ }();      // 用一元运算符把声明位置变成表达式位置
void function () { /* ... */ }();
```

括号的作用是**告诉解析器“这是一个函数表达式而不是函数声明”**，否则 `function(){}()` 会报 `SyntaxError`。在模块化（ES Module / CommonJS）普及之前，IIFE 是避免全局变量污染的标准手段。

### 5.4 ES6 之后：直接用 let / const

```javascript
function outputNumbers(count) {
  for (let i = 0; i < count; i++) {
    console.log(i);
  }
  console.log(typeof i);      // "undefined"
}
```

`let` / `const` 提供了真正的块级作用域，并带来暂时性死区（TDZ）：在声明之前访问变量会抛 `ReferenceError`，而不是得到 `undefined`。**新代码应当直接使用 `let` / `const`，IIFE 只需在需要兼容旧环境或需要创建一个函数作用域（例如返回函数）时才使用。**

## 六、私有变量

### 6.1 问题的提出

JavaScript 的对象属性默认是公开的，没有语言级 `private` 关键字（较新的提案中已有 `#field` 私有字段，是否可用以具体版本为准）。但利用**函数作用域**，可以构造出外部无法直接访问的私有变量。

```javascript
function add(num1, num2) {
  var sum = num1 + num2;
  return sum;
}

console.log(add(1, 2));      // 3
console.log(sum);            // 报错或 undefined —— sum 是函数内部的
```

在函数内部可以创建**特权方法（privileged method）**：既访问私有变量、又对外暴露。

### 6.2 构造函数模式

```javascript
function Person(name) {
  // 私有变量：只能在函数内部访问
  var privateName = name;

  // 特权方法：闭包，可以访问私有变量
  this.getName = function () {
    return privateName;
  };
  this.setName = function (value) {
    privateName = value;
  };
}

var person = new Person("Nicholas");
console.log(person.getName());     // "Nicholas"
console.log(person.privateName);   // undefined —— 无法直接访问

person.setName("Greg");
console.log(person.getName());     // "Greg"
```

这种写法的问题是：**每个实例都要创建一份 `getName` / `setName`**，内存开销随实例数增长。

### 6.3 静态私有变量

为了避免每个实例都创建方法，可以把方法放在原型上，同时用**立即执行函数**把私有变量包起来：

```javascript
(function () {
  // 私有变量：所有实例共享
  var name = "";

  // 构造函数：通过全局变量（不加 var）暴露出去
  Person = function (value) {
    name = value;
  };

  // 特权方法定义在原型上，所有实例共用一份
  Person.prototype.getName = function () {
    return name;
  };
  Person.prototype.setName = function (value) {
    name = value;
  };
})();

var person1 = new Person("Nicholas");
console.log(person1.getName());     // "Nicholas"
console.log(person1.name);          // undefined

var person2 = new Person("Greg");
console.log(person1.getName());     // "Greg" —— 两个实例共享同一个 name
console.log(person2.getName());     // "Greg"
```

注意：`Person` 在 IIFE 内部**没有用 `var` 声明**，因此它成为全局变量，这是这种模式能对外暴露构造函数的唯一途径（严格模式下会报错，需要显式挂到 `window` 上）。

**取舍**：构造函数模式做到了“每个实例独立私有变量”，但方法不能共享；静态私有变量模式做到了“方法共享”，但所有实例共享同一份变量。需要哪种语义就选哪种。

### 6.4 模块模式（Module Pattern）

模块模式把“私有变量 + 特权方法”用到**单例对象**上：

```javascript
var singleton = (function () {
  // 私有变量与私有函数
  var components = [];
  var initialized = false;

  function initialize() {
    components = ["A", "B", "C"];
    initialized = true;
  }

  // 返回一个只暴露公开接口的对象
  return {
    getComponentCount: function () {
      if (!initialized) {
        initialize();          // 延迟初始化
      }
      return components.length;
    },

    registerComponent: function (component) {
      if (!initialized) {
        initialize();
      }
      components.push(component);
    }
  };
})();

console.log(singleton.getComponentCount());   // 3
singleton.registerComponent("D");
console.log(singleton.getComponentCount());   // 4
console.log(singleton.components);           // undefined —— 私有
```

模块模式的核心结构是：**立即执行函数返回一个对象**，对象上只包含需要公开的方法，其余一切留在函数作用域里。它的优点是：

```mermaid
flowchart LR
    O[外部代码] -->|只能看到| P[返回的公开接口对象<br/>getComponentCount registerComponent]
    O -.无法直接访问.-> S[函数作用域内的私有状态<br/>components initialized initialize]
    P -->|闭包引用| S
    S -.想改只能经由接口.-> P
```

图解说明：

- 私有状态与公开接口被**函数作用域这条边界**隔开，外部拿不到引用，因此也不存在「绕过接口改数据」的路径。
- 公开方法之所以能访问私有变量，靠的正是闭包：它们在同一个函数作用域内被创建。
- 这张图也说明了模块模式的两面性：封装很干净，但私有方法无法从外部扩展——需要追加时就得用增强模块模式。

- 私有化做得非常干净，外部无法绕开接口。
- 只暴露必要的方法，减少全局命名空间污染。
- 天然形成了一个“模块”的边界。

### 6.5 增强模块模式（Augmented Module Pattern）

如果模块需要在返回对象之后再添加方法，就用增强模块模式：

```javascript
var application = (function () {
  // 私有变量
  var components = [];

  // 私有函数
  function initializeComponent(name) {
    components.push(name);
  }

  // 先返回基础接口
  var app = {
    register: function (name) {
      initializeComponent(name);
    },
    getCount: function () {
      return components.length;
    }
  };

  // 再根据需要扩展公开接口
  app.getComponents = function () {
    return components.slice();     // 返回副本，避免外部直接修改私有数组
  };

  return app;
})();

application.register("Header");
console.log(application.getCount());        // 1
console.log(application.getComponents());   // ["Header"]
```

增强模块模式在大型代码库中很常见：先定义核心接口，再分模块地往同一个命名空间上追加方法，同时保持私有状态不被破坏。

### 6.6 现代替代方案

在今天，私有变量有三种更现代的写法：

```javascript
// 1. ES2015 类字段（是否支持以具体版本为准）
class Person {
  #name;                                   // 真正的私有字段，外部访问会报错
  constructor(name) { this.#name = name; }
  getName() { return this.#name; }
}

// 2. Symbol：外部拿不到 symbol 键就无法访问（并非真正私有）
const _name = Symbol("name");
const p = { [_name]: "Nicholas" };

// 3. 约定：下划线前缀（最弱，仅靠约定）
const q = { _name: "Nicholas" };
```

`#field` 是语言层面的私有字段，访问它会抛出语法错误，语义最清晰；但需要注意构建工具与旧浏览器的兼容情况，必要时用 TypeScript 编译降级。

## 七、典型示例：防抖函数与计数器

下面用两个例子把闭包、IIFE、私有变量的知识串起来。

### 7.1 防抖（debounce）

```javascript
/**
 * 防抖：事件停止触发 wait 毫秒后才真正执行一次
 * @param {Function} fn    要包装的函数
 * @param {number}   wait  等待时间（毫秒）
 */
function debounce(fn, wait) {
  var timer = null;          // 闭包中的私有状态，所有调用共享

  return function () {
    var ctx = this;          // 保存调用上下文
    var args = arguments;    // 保存参数

    clearTimeout(timer);     // 每次触发都取消上一次的定时器
    timer = setTimeout(function () {
      fn.apply(ctx, args);   // 时间到了才真正执行
      timer = null;
    }, wait);
  };
}

// 使用：输入框停止输入 300ms 后才发起搜索请求
var searchInput = document.getElementById("keyword");
var doSearch = debounce(function (event) {
  console.log("发起搜索：", event.target.value);
}, 300);

searchInput.addEventListener("input", doSearch);
```

输出说明：连续快速输入时控制台不会打印任何内容，只有停止输入 300 毫秒后才会打印一次搜索关键字。`timer` 保存在闭包中，外部无法访问，也不会被其他调用干扰。

### 7.2 带私有状态的计数器

```javascript
var counter = (function () {
  var count = 0;                       // 私有：外部无法直接修改

  function log(message) {              // 私有函数
    console.log("[counter] " + message);
  }

  return {
    increment: function () {
      count++;
      log("增加为 " + count);
      return count;
    },
    decrement: function () {
      count--;
      log("减少为 " + count);
      return count;
    },
    getCount: function () {
      return count;
    },
    reset: function () {
      count = 0;
      log("已重置");
    }
  };
})();

counter.increment();        // [counter] 增加为 1
counter.increment();        // [counter] 增加为 2
counter.decrement();        // [counter] 减少为 1
console.log(counter.getCount());   // 1
console.log(counter.count);        // undefined —— 私有变量不可见
counter.reset();            // [counter] 已重置
```

这个例子是模块模式的标准形态：`count` 与 `log` 完全私有，外部只能通过四个受控方法操作它。即使有人尝试 `counter.count = 100`，也只是在外层对象上新增了一个无关属性，不会影响内部计数。

## 八、常见问题与注意事项

1. **函数声明会被提升，函数表达式不会**。这是最容易导致 `TypeError: xxx is not a function` 的原因。
2. **不要在块中写函数声明**。行为在旧环境中不一致，条件性创建函数请用函数表达式。
3. **`arguments.callee` 在严格模式下不可用**，递归请用命名函数表达式或 `const` 声明。
4. **闭包捕获的是变量而不是值**，循环中创建闭包要用 IIFE 或 `let` 解决。
5. **闭包中的 `this` 取决于调用方式**，不是定义位置；需要外层 `this` 时用 `var that = this` 或箭头函数。
6. **闭包会延长作用域的生命周期**，不要无谓地持有 DOM 节点或大对象。
7. **IIFE 必须把函数变成表达式**，最稳妥的写法是用括号包裹整个函数表达式。
8. **在 IIFE 内不给变量加 `var` 会创建全局变量**，这既是“模块模式暴露构造函数”的手段，也是最常见的全局污染来源。
9. **静态私有变量被所有实例共享**，需要每个实例独立状态时请用构造函数模式。
10. **私有方法无法被外部扩展**，需要在模块返回后追加方法时使用增强模块模式。
11. **箭头函数不能当作构造函数**（没有 `prototype`，用 `new` 调用会抛错），也不能用作生成器。
12. **函数名 `name` 属性**：早期是非标准扩展，现代规范已标准化；匿名函数的 `name` 推断规则（从变量名推断）随版本变化，**以具体版本为准**，不要在依赖 `name` 做业务判断。
13. **不要把所有东西都塞进闭包**。过度使用闭包会显著增加内存占用，必要时改用普通对象或类。

## 九、小结

- **定义函数有两种方式**：函数声明（`function foo(){}`）与函数表达式（`var foo = function(){}`）。前者整体提升，后者只有变量声明被提升。
- **递归**要避免依赖外部函数名；`arguments.callee` 在严格模式下不可用，推荐命名函数表达式或 `const` 声明。
- **闭包**是“有权访问另一个函数作用域中变量的函数”，其本质是作用域链的延伸。理解三个关键点：闭包保存的是**变量**而非值、闭包中的 `this` 由**调用方式**决定、闭包会**延长变量生命周期**。
- **块级作用域**在 ES6 之前不存在，用**立即执行函数表达式（IIFE）**可以模拟；现代代码应直接使用 `let` / `const`。
- **私有变量**通过函数作用域实现：构造函数模式得到“每实例独立”，静态私有变量模式得到“方法共享”，模块模式与增强模块模式用于组织单例对象。
- 这四件事——**提升、递归、闭包、模块**——是 JavaScript 函数式编程的核心，也是理解框架、构建工具、响应式系统等现代前端基础设施的基础。掌握它们的关键不是背定义，而是**清楚地知道每个函数在什么时候被创建、它的作用域链上有什么、它的 `this` 由谁决定**。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
