---
title: JavaScript<面向对象的程序设计>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<面向对象的程序设计>

> **一句话**：JavaScript 没有类，只有「对象 + 原型链」；弄懂属性描述符、`new` 的四个步骤和原型链查找顺序，就掌握了它全部的「面向对象」。

## 一、背景：ECMAScript 里的「对象」到底是什么

面向对象（Object-Oriented，OO）的语言有一个标志，那就是它们都有类的概念，而通过类可以创建多个具有相同属性和方法的对象。ECMAScript 中没有类的概念，因此它的对象也与基于类的语言中的对象有所不同。

ECMA-262 把对象定义为：「无序属性的集合，其属性可以包含基本值、对象或者函数」。严格来讲，这就相当于说对象是一组没有特定顺序的值。对象的每个属性或方法都有一个名字，而每个名字都映射到一个值。正因为这样，可以把 ECMAScript 的对象想象成散列表（hash table）：无非就是一组名值对，其中值可以是数据或函数。

每个对象都是基于一个引用类型（reference type）创建的，这个引用类型可以是原生类型（Object、Array、Date 等），也可以是开发人员定义的类型。

所以，在 JavaScript 中讨论「面向对象」，讨论的并不是「类怎么写」，而是三件事：

1. 对象上有哪些属性、这些属性具有什么样的行为特征；
2. 用什么方式批量地创建结构相同的对象（创建对象的各种模式）；
3. 对象与对象之间如何共享属性和方法（原型与继承）。

> 说明：本篇按《JavaScript 高级程序设计》的知识体系组织，代码以 ES5 语法为主，因为属性描述符、原型链、继承这些机制在 ES5 中描述得最清晰；文末会补充 ES6 `class` 与这些机制的关系。凡涉及引擎实现差异的内容，请以具体版本为准。

---

## 二、理解对象

### 2.1 两种最基础的创建方式

创建自定义对象的最简单方式就是创建一个 `Object` 的实例，然后再为它添加属性和方法，如下所示：

```js
var person = new Object();
person.name = "Nicholas";
person.age = 29;
person.job = "Software Engineer";

person.sayName = function () {
  alert(this.name);
};
```

上面的例子创建了一个名为 `person` 的对象，并为它添加了三个属性（`name`、`age` 和 `job`）和一个方法（`sayName()`）。其中，`sayName()` 方法用于显示 `this.name`（将被解析为 `person.name`）的值。早期的 JavaScript 开发人员经常使用这个模式创建新对象。几年后，对象字面量成为创建这种对象的首选模式。前面的例子用对象字面量语法可以写成这样：

```js
var person = {
  name: "Nicholas",
  age: 29,
  job: "Software Engineer",

  sayName: function () {
    alert(this.name);
  }
};
```

这个例子中的 `person` 对象与前面例子中的 `person` 对象是一样的，都有相同的属性和方法。这些属性在创建时都带有一些特征值（characteristic），JavaScript 通过这些特征值来定义它们的行为——这就是下面要讲的「属性类型」。

### 2.2 对象的属性、方法与 this

- 对象的属性可以是基本值、另一个对象，或者是一个函数；当属性值是函数时，通常把它称为对象的方法。
- 方法内的 `this` 在调用时动态绑定：`person.sayName()` 中 `this` 指向 `person`，若把函数单独取出来调用（`var f = person.sayName; f();`），`this` 就变成全局对象（非严格模式）或 `undefined`（严格模式）。
- 对象是「名值对」的集合，属性名是字符串（ES6 起还支持 Symbol），属性值可以是任意类型。
- 属性没有固定顺序的说法：`for-in` 的遍历顺序由引擎实现决定，实测中整数型键会按升序排在字符串键之前，但这一行为不应作为业务逻辑依据。

---

## 三、属性类型

ECMA-262 第 5 版在定义只有内部才用的特性（attribute）时，描述了属性（property）的各种特征。ECMA-262 定义这些特性是为了实现 JavaScript 引擎用的，因此在 JavaScript 中不能直接访问它们。为了表示特性是内部值，该规范把它们放在了两对方括号中，例如 `[[Enumerable]]`。

ECMAScript 中有两种属性：**数据属性**和**访问器属性**。

### 3.1 数据属性

数据属性包含一个数据值的位置。在这个位置可以读取和写入值。数据属性有 4 个描述其行为的特性：

- `[[Configurable]]`：表示能够通过 `delete` 删除属性从而重新定义属性，能否修改属性的特性，或者能否把属性修改为访问器属性。像前面例子中那样直接在对象上定义的属性，它们的这个特性默认值为 `true`。
- `[[Enumerable]]`：表示能否通过 `for-in` 循环返回属性。像前面例子中那样直接在对象上定义的属性，它们的这个特性默认值为 `true`。
- `[[Writable]]`：表示能否修改属性的值。像前面例子中那样直接在对象上定义的属性，它们的这个特性默认值为 `true`。
- `[[Value]]`：包含这个属性的数据值。读取属性值的时候，从这个位置读；写入属性值的时候，把新值保存在这个位置。这个特性的默认值为 `undefined`。

对于像前面例子中那样直接在对象上定义的属性，它们的 `[[Configurable]]`、`[[Enumerable]]` 和 `[[Writable]]` 特性都被设置为 `true`，而 `[[Value]]` 特性被设置为指定的值。例如：

```js
var person = {
  name: "Nicholas"
};
```

这里创建了一个名为 `name` 的属性，为它指定的值是 `"Nicholas"`。也就是说，`[[Value]]` 特性将被设置为 `"Nicholas"`，而对这个值的任何修改都将反映在这个位置。

要修改属性默认的特性，必须使用 ECMAScript 5 的 `Object.defineProperty()` 方法。这个方法接收三个参数：属性所在的对象、属性的名字和一个描述符对象。其中，描述符（descriptor）对象的属性必须是：`configurable`、`enumerable`、`writable` 和 `value`。设置其中的一或多个值，可以修改对应的特性值。例如：

```js
var person = {};
Object.defineProperty(person, "name", {
  writable: false,
  value: "Nicholas"
});

alert(person.name);   // "Nicholas"
person.name = "Greg";
alert(person.name);   // "Nicholas"
```

这个例子创建了一个名为 `name` 的属性，它的值 `"Nicholas"` 是只读的。这个属性的值是不可修改的，如果尝试为它指定新值，则在非严格模式下，赋值操作将被忽略；在严格模式下，赋值操作将会导致抛出错误。

类似的规则也适用于不可配置的属性。例如：

```js
var person = {};
Object.defineProperty(person, "name", {
  configurable: false,
  value: "Nicholas"
});

alert(person.name);   // "Nicholas"
delete person.name;
alert(person.name);   // "Nicholas"
```

把 `configurable` 设置为 `false`，表示不能从对象中删除属性。如果对这个属性调用 `delete`，则在非严格模式下什么也不会发生，而在严格模式下会导致错误。而且，一旦把属性定义为不可配置的，就不能再把它变回可配置了。此时，再调用 `Object.defineProperty()` 方法修改除 `writable` 之外的特性，都会导致错误：

```js
var person = {};
Object.defineProperty(person, "name", {
  configurable: false,
  value: "Nicholas"
});

// 抛出错误
Object.defineProperty(person, "name", {
  configurable: true,
  value: "Nicholas"
});
```

也就是说，可以多次调用 `Object.defineProperty()` 方法修改同一个属性，但在把 `configurable` 特性设置为 `false` 之后就会有限制了。

在调用 `Object.defineProperty()` 方法时，如果不指定，`configurable`、`enumerable` 和 `writable` 特性的默认值都是 `false`。多数情况下，可能都没有必要利用 `Object.defineProperty()` 方法提供的这些高级功能。不过，理解这些概念对理解 JavaScript 对象却非常有用。

> **注意**
>
> IE8 是第一个实现 `Object.defineProperty()` 方法的浏览器版本。然而，这个版本的实现存在诸多限制：只能在 DOM 对象上使用这个方法，而且只能创建访问器属性。由于实现不彻底，建议读者不要在 IE8 中使用 `Object.defineProperty()` 方法。

补充一条实践要点：`Object.defineProperty()` 描述符里的字段是「全有或全有」的关系——**数据描述符**（`value`/`writable`）与**访问器描述符**（`get`/`set`）不能混用，同时出现会抛出 `TypeError`。另外，给一个已存在的不可配置属性重复定义同名属性，即使描述符完全相同，也会抛错。

```text
两种属性 × 四个特性

  数据属性（存一个值）                 访问器属性（存一对函数）
  ┌────────────────────────┐          ┌────────────────────────┐
  │ [[Value]]      实际值  │          │ [[Get]]   读时调用     │
  │ [[Writable]]  能否改值 │          │ [[Set]]   写时调用     │
  │ [[Enumerable]] 能否枚举│          │ [[Enumerable]] 能否枚举│
  │ [[Configurable]] 能否删│          │ [[Configurable]] 能否删│
  └────────────────────────┘          └────────────────────────┘
        ▲                                     ▲
        └── 只能二选一，同一个描述符里混用 → TypeError

  默认值对照（最容易踩的坑）
  ┌──────────────────┬───────────────┬───────────────────────┐
  │ 特性             │ 直接赋值创建  │ defineProperty 不写   │
  ├──────────────────┼───────────────┼───────────────────────┤
  │ configurable     │ true          │ false（不可逆！）     │
  │ enumerable       │ true          │ false                 │
  │ writable         │ true          │ false                 │
  │ value / get / set│ 指定的值      │ undefined             │
  └──────────────────┴───────────────┴───────────────────────┘
```

图解说明：

- 四个特性里 `[[Configurable]]` 是**单向门**：一旦设为 `false`，就再也改不回 `true`，只能把 `writable` 从 `true` 改成 `false`（不能反向）。
- 「直接赋值」与「`defineProperty`」的默认值**完全相反**，这是 `Object.defineProperty` 最大的坑：不写 `enumerable` 就等于不可枚举，`for-in`/`Object.keys()` 里直接消失。
- 数据描述符和访问器描述符是互斥的两套字段，同时出现 `value` 和 `get` 会直接抛 `TypeError`。
- 判别属性类型用 `Object.getOwnPropertyDescriptor(obj, "prop")`，返回的对象里有 `value`/`writable` 就是数据属性，有 `get`/`set` 就是访问器属性。

### 3.2 访问器属性

访问器属性不包含数据值；它们包含一对 getter 和 setter 函数（不过，这两个函数都不是必需的）。在读取访问器属性时，会调用 getter 函数，这个函数负责返回有效的值；在写入访问器属性时，会调用 setter 函数并传入新值，这个函数负责决定如何处理数据。访问器属性有如下 4 个特性：

- `[[Configurable]]`：表示能否通过 `delete` 删除属性从而重新定义属性，能否修改属性的特性，或者能否把属性修改为数据属性。对于直接在对象上定义的属性，这个特性的默认值为 `true`。
- `[[Enumerable]]`：表示能否通过 `for-in` 循环返回属性。对于直接在对象上定义的属性，这个特性的默认值为 `true`。
- `[[Get]]`：在读取属性时调用的函数。默认值为 `undefined`。
- `[[Set]]`：在写入属性时调用的函数。默认值为 `undefined`。

访问器属性不能直接定义，必须使用 `Object.defineProperty()` 来定义。请看下面的例子。

```js
var book = {
  _year: 2004,
  edition: 1
};

Object.defineProperty(book, "year", {
  get: function () {
    return this._year;
  },
  set: function (newValue) {
    if (newValue > 2004) {
      this._year = newValue;
      this.edition += newValue - 2004;
    }
  }
});

book.year = 2005;
alert(book.edition);   // 2
```

以上代码创建了一个 `book` 对象，并给它定义两个默认的属性：`_year` 和 `edition`。`_year` 前面的下划线是一种常用的记号，用于表示只能通过对象方法访问的属性。而访问器属性 `year` 则包含一个 getter 函数和一个 setter 函数。getter 函数返回 `_year` 的值，setter 函数通过计算来确定正确的版本。因此，把 `year` 属性修改为 2005 会导致 `_year` 变成 2005，而 `edition` 变成 2。这是使用访问器属性的常见方式，即设置一个属性的值会导致其他属性发生变化。

不一定非要同时指定 getter 和 setter。只指定 getter 意味着属性是只读的，尝试写入属性会被忽略；在严格模式下，尝试写入只指定了 getter 函数的属性会抛出错误。类似地，只指定 setter 函数的属性也不能读，否则在非严格模式下会返回 `undefined`，而在严格模式下会抛出错误。

支持 ECMAScript 5 这个方法的浏览器有 IE9+（IE8 只是部分实现）、Firefox 4+、Safari 5+、Opera 12+ 和 Chrome。在这个方法之前，要创建访问器属性，一般都使用两个非标准的方法：`__defineGetter__()` 和 `__defineSetter__()`。这两个方法最初是由 Firefox 引入的，后来 Safari 3、Chrome 1 和 Opera 9.5 也给出了相同的实现。使用这两个遗留的方法，可以像下面这样重写前面的例子。

```js
var book = {
  _year: 2004,
  edition: 1
};

// 定义访问器的旧有方法
book.__defineGetter__("year", function () {
  return this._year;
});

book.__defineSetter__("year", function (newValue) {
  if (newValue > 2004) {
    this._year = newValue;
    this.edition += newValue - 2004;
  }
});
```

在不支持 `Object.defineProperty()` 方法的浏览器中不能修改 `[[Configurable]]` 和 `[[Enumerable]]`。

> 补充：ES5 之后，对象字面量也支持直接书写 `get`/`set` 语法（同样是 ES5 引入的字面量扩展）：
>
> ```js
> var book = {
>   _year: 2004,
>   edition: 1,
>   get year() { return this._year; },
>   set year(v) { if (v > 2004) { this._year = v; this.edition += v - 2004; } }
> };
> ```
>
> 这种写法定义出的 `year` 依然是访问器属性，同样可以被 `Object.getOwnPropertyDescriptor()` 观察到 `get`/`set`。

### 3.3 定义多个属性

由于为对象定义多个属性的可能性很大，ECMAScript 5 又多定义了一个 `Object.defineProperties()` 方法。利用这个方法可以通过描述符一次定义多个属性。这个方法接收两个对象参数：第一个对象是要添加和修改其属性的对象，第二个对象的属性与第一个对象中要添加或修改的属性一一对应。例如：

```js
var book = {};

Object.defineProperties(book, {
  _year: {
    value: 2004
  },

  edition: {
    value: 1
  },

  year: {
    get: function () {
      return this._year;
    },
    set: function (newValue) {
      if (newValue > 2004) {
        this._year = newValue;
        this.edition += newValue - 2004;
      }
    }
  }
});
```

以上代码在 `book` 对象上定义了两个数据属性（`_year` 和 `edition`）和一个访问器属性（`year`）。最终的对象与上一节中定义的对象相同。唯一的区别是这里的属性都是在同一个时间创建的。

支持 `Object.defineProperties()` 方法的浏览器有 IE9+、Firefox 4+、Safari 5+、Opera 12+ 和 Chrome。

### 3.4 读取属性的特性

使用 ECMAScript 5 的 `Object.getOwnPropertyDescriptor()` 方法，可以取得给定属性的描述符。这个方法接收两个参数：属性所在的对象和要读取其描述符的属性名称。返回值是一个对象，如果是访问器属性，这个对象的属性有 `configurable`、`enumerable`、`get` 和 `set`；如果是数据属性，这个对象的属性有 `configurable`、`enumerable`、`writable` 和 `value`。例如：

```js
var book = {};

Object.defineProperties(book, {
  _year: { value: 2004 },
  edition: { value: 1 },
  year: {
    get: function () { return this._year; },
    set: function (newValue) {
      if (newValue > 2004) {
        this._year = newValue;
        this.edition += newValue - 2004;
      }
    }
  }
});

var descriptor = Object.getOwnPropertyDescriptor(book, "_year");
alert(descriptor.value);          // 2004
alert(descriptor.configurable);   // false
alert(typeof descriptor.get);     // "undefined"

var yearDescriptor = Object.getOwnPropertyDescriptor(book, "year");
alert(yearDescriptor.value);          // undefined
alert(yearDescriptor.enumerable);     // false
alert(typeof yearDescriptor.get);     // "function"
```

对于数据属性 `_year`，`value` 等于最初的值，`configurable` 是 `false`，而 `get` 等于 `undefined`。对于访问器属性 `year`，`value` 等于 `undefined`，`enumerable` 是 `false`，而 `get` 是一个指向 getter 函数的指针。

在 JavaScript 中，可以针对任何对象——包括 DOM 和 BOM 对象，使用 `Object.getOwnPropertyDescriptor()` 方法。支持这个方法的浏览器有 IE9+、Firefox 4+、Safari 5+、Opera 12+ 和 Chrome。

> 补充：`Object.getOwnPropertyDescriptor()` 只能读取**自有属性**（own property）。原型链上继承来的属性需要先找到定义它的那个对象再取描述符。ES2017 引入了 `Object.getOwnPropertyDescriptors()`，一次取回一个对象的全部自有属性描述符，常用于「浅拷贝 + 保留 getter/setter」的场景。

### 3.5 属性枚举相关的常用方法

与「属性是否可枚举」直接相关的还有几个方法，实际开发中经常和描述符一起使用：

| 方法 | 作用 |
| --- | --- |
| `Object.keys(obj)` | 返回对象**自有且可枚举**的字符串键数组 |
| `Object.getOwnPropertyNames(obj)` | 返回对象**全部自有**字符串键（含不可枚举，如 `length`、数组索引等） |
| `for-in` | 遍历自有 + 继承来的**可枚举**属性（不含 Symbol 键） |
| `Object.prototype.hasOwnProperty(key)` | 判断是否为自有属性，配合 `for-in` 过滤原型上的属性 |

```js
var obj = { a: 1 };
Object.defineProperty(obj, "b", { value: 2, enumerable: false });

Object.keys(obj);                    // ["a"]
Object.getOwnPropertyNames(obj);     // ["a", "b"]
```

---

## 四、创建对象

虽然 `Object` 构造函数或对象字面量都可以用来创建单个对象，但这些方式有个明显的缺点：使用同一个接口创建很多对象，会产生大量的重复代码。为解决这个问题，人们开始使用工厂模式的一种变体。

### 4.1 工厂模式

工厂模式（factory pattern）是软件工程领域一种广为人知的设计模式，这种模式抽象了创建具体对象的过程。考虑到在 ECMAScript 中无法创建类，开发人员就发明了一种函数，用函数来封装以特定接口创建对象的细节，如下所示：

```js
function createPerson(name, age, job) {
  var o = new Object();
  o.name = name;
  o.age = age;
  o.job = job;
  o.sayName = function () {
    alert(this.name);
  };
  return o;
}

var person1 = createPerson("Nicholas", 29, "Software Engineer");
var person2 = createPerson("Greg", 27, "Doctor");
```

函数 `createPerson()` 能够根据接收的参数来构建一个包含所有必要信息的 Person 对象。可以无数次地调用这个函数，而每次它都会返回一个包含三个属性一个方法的对象。工厂模式虽然解决了创建多个相似对象的问题，但却没有解决对象识别的问题（即怎样知道一个对象的类型）。随着 JavaScript 的发展，又一个新模式出现了。

### 4.2 构造函数模式

ECMAScript 中的构造函数可用来创建特定类型的对象。像 `Object` 和 `Array` 这样的原生构造函数，在运行时会自动出现在执行环境中。此外，也可以创建自定义构造函数，从而定义自定义对象类型的属性和方法。例如，可以使用构造函数模式将前面的例子重写如下：

```js
function Person(name, age, job) {
  this.name = name;
  this.age = age;
  this.job = job;
  this.sayName = function () {
    alert(this.name);
  };
}

var person1 = new Person("Nicholas", 29, "Software Engineer");
var person2 = new Person("Greg", 27, "Doctor");
```

在这个例子中，`Person()` 函数取代了 `createPerson()` 函数。我们注意到，`Person()` 中的代码除了与 `createPerson()` 中相同的部分外，还存在以下不同之处：

- 没有显式地创建对象；
- 直接将属性和方法赋给了 `this` 对象；
- 没有 `return` 语句。

此外，还应该注意到函数名 `Person` 使用的是大写字母 P。按照惯例，构造函数始终都应该以一个大写字母开头，而非构造函数则应该以一个小写字母开头。这个做法借鉴自其他 OO 语言，主要是为了区别于 ECMAScript 中的其他函数；因为构造函数本身也是函数，只不过可以用来创建对象而已。

要创建 `Person` 的新实例，必须使用 `new` 操作符。以这种方式调用构造函数实际上会经历以下 4 个步骤：

1. 创建一个新对象；
2. 将构造函数的作用域赋给新对象（因此 `this` 就指向了这个新对象）；
3. 执行构造函数中的代码（为这个新对象添加属性）；
4. 返回新对象。

```mermaid
flowchart TD
    A["new Person('Nicholas', 29)"] --> B["1. 创建一个空对象 obj"]
    B --> C["2. obj.[[Prototype]] = Person.prototype"]
    C --> D["3. this 指向 obj<br/>绑定构造函数作用域"]
    D --> E["4. 执行函数体<br/>this.name = 'Nicholas' ..."]
    E --> F{"构造函数 return 了吗?"}
    F -->|没 return 或 return 基本值| G["返回 obj（忽略基本值返回值）"]
    F -->|return 一个对象| H["返回那个对象（obj 被丢弃）"]
    G --> I["person1.constructor === Person<br/>person1 instanceof Person"]
    H --> I2["instanceof Person 为 false<br/>（寄生构造函数模式）"]
```

图解说明：

- `new` 做的第一件事不是「调用函数」，而是**造一个空对象并把它的原型指向 `Person.prototype`**——这就是实例与构造函数原型之间那条唯一的连线。
- `this` 只是被「借来」指向这个新对象，所以构造函数里所有 `this.xxx = ...` 都是往新对象上挂自有属性。
- **返回值规则很反直觉**：`return` 基本值会被忽略（仍返回新对象），只有 `return` 一个对象才会顶替新对象——这正是 4.6 寄生构造函数模式能成立的原因。
- 忘记 `new` 时，步骤 2、3 全部失效，`this` 变成全局对象或 `undefined`，属性就写到全局去了。


在前面例子的最后，`person1` 和 `person2` 分别保存着 `Person` 的一个不同的实例。这两个对象都有一个 `constructor`（构造函数）属性，该属性指向 `Person`，如下所示：

```js
alert(person1.constructor == Person);   // true
alert(person2.constructor == Person);   // true
```

对象的 `constructor` 属性最初是用来标识对象类型的。但是，提到检测对象类型，还是 `instanceof` 操作符要更可靠一些。这个例子中创建的所有对象既是 `Object` 的实例，同时也是 `Person` 的实例，这一点通过 `instanceof` 操作符可以得到验证。

```js
alert(person1 instanceof Object);   // true
alert(person1 instanceof Person);   // true
alert(person2 instanceof Object);   // true
alert(person2 instanceof Person);   // true
```

创建自定义的构造函数意味着将来可以将它的实例标识为一种特定的类型；而这正是构造函数模式胜过工厂模式的地方。在这个例子中，`person1` 和 `person2` 之所以同时是 `Object` 实例，是因为所有对象均继承自 `Object`。

> **注意**
>
> 以这种方式定义的构造函数是定义在 Global 对象（在浏览器中是 `window` 对象）中的。

#### 4.2.1 将构造函数当作函数

构造函数与其他函数的唯一区别，就在于调用它们的方式不同。不过，构造函数毕竟也是函数，不存在定义构造函数的特殊语法。任何函数，只要通过 `new` 操作符来调用，那它就可以作为构造函数；而任何函数，如果不通过 `new` 操作符来调用，那它跟普通函数也不会有什么两样。例如，前面例子中定义的 `Person()` 函数可以通过下列任何一种方式来调用。

```js
// 当作构造函数使用
var person = new Person("Nicholas", 29, "Software Engineer");
person.sayName();   // "Nicholas"

// 作为普通函数调用
Person("Greg", 27, "Doctor");   // 属性和方法被添加到 window
window.sayName();               // "Greg"

// 在另一个对象的作用域中调用
var o = new Object();
Person.call(o, "Kristen", 25, "Nurse");
o.sayName();   // "Kristen"
```

这个例子中的前两行代码展示了构造函数的典型用法，即使用 `new` 操作符来创建一个新对象。接下来的两行代码展示了不使用 `new` 操作符调用 `Person()` 会出现什么结果：属性和方法都添加给 `window` 对象了。当在全局作用域中调用一个函数时，`this` 对象总是指向 Global 对象（在浏览器中就是 `window` 对象）。因此，在调用完函数之后，可以通过 `window` 对象来调用 `sayName()` 方法，并且还返回了 `"Greg"`。最后，也可以使用 `call()`（或者 `apply()`）在某个特殊对象的作用域中调用 `Person()` 函数。这里是在对象 `o` 的作用域中调用的，因此调用后 `o` 就拥有了所有属性和 `sayName()` 方法。

> 实践提示：忘记 `new` 是构造函数模式最常见的坑。常见防御手段是在构造函数开头判断 `this instanceof Person`，不成立时补一次 `new` 调用（作用域安全的构造函数）；ES6 的 `class` 从语言层面解决了这个问题——不经 `new` 调用 `class` 构造函数会直接抛 `TypeError`。

#### 4.2.2 构造函数的问题

构造函数模式虽然好用，但也并非没有缺点。使用构造函数的主要问题，就是每个方法都要在每个实例上重新创建一遍。在前面的例子中，`person1` 和 `person2` 都有一个名为 `sayName()` 的方法，但那两个方法不是同一个 `Function` 的实例。不要忘了——ECMAScript 中的函数是对象，因此每定义一个函数，也就是实例化了一个对象。从逻辑角度讲，此时的构造函数也可以这样定义。

```js
function Person(name, age, job) {
  this.name = name;
  this.age = age;
  this.job = job;
  this.sayName = new Function("alert(this.name)");   // 与声明函数在逻辑上是等价的
}
```

从这个角度上看构造函数，更容易明白每个 `Person` 实例都包含一个不同的 `Function` 实例（以显示 `name` 属性）的本质。说明白些，以这种方式创建函数，会导致不同的作用域链和标识符解析，但创建 `Function` 新实例的机制仍然是相同的。因此，不同实例上的同名函数是不相等的，以下代码可以证明这一点。

```js
alert(person1.sayName == person2.sayName);   // false
```

然而，创建两个完成同样任务的 `Function` 实例的确没有必要；况且有 `this` 对象在，根本不用在执行代码前就把函数绑定到特定对象上面。因此，大可像下面这样，通过把函数定义转移到构造函数外部来解决这个问题。

```js
function Person(name, age, job) {
  this.name = name;
  this.age = age;
  this.job = job;
  this.sayName = sayName;
}

function sayName() {
  alert(this.name);
}

var person1 = new Person("Nicholas", 29, "Software Engineer");
var person2 = new Person("Greg", 27, "Doctor");
```

在这个例子中，我们把 `sayName()` 函数的定义转移到了构造函数外部。而在构造函数内部，我们将 `sayName` 属性设置成等于全局的 `sayName` 函数。这样一来，由于 `sayName` 包含的是一个指向函数的指针，因此 `person1` 和 `person2` 对象就共享了在全局作用域中定义的同一个 `sayName()` 函数。这样做确实解决了两个函数做同一件事的问题，可是新问题来了：在全局作用域中定义的函数实际上只能被某个对象调用，这让全局作用域有点名不副实。而更让人无法接受的是：如果对象需要定义很多方法，那么就要定义很多个全局函数，于是我们这个自定义的引用类型就丝毫没有封装性可言了。好在，这些问题可以通过使用原型模式来解决。

### 4.3 原型模式

我们创建的每个函数都有一个 `prototype`（原型）属性，这个属性是一个指针，指向一个对象，而这个对象的用途是包含可以由特定类型的所有实例共享的属性和方法。如果按照字面量意思来理解，那么 `prototype` 就是通过调用构造函数而创建的那个对象实例的原型对象。使用原型对象的好处是可以让所有对象实例共享它所包含的属性和方法。换句话说，不必在构造函数中定义对象实例的信息，而是可以将这些信息直接添加到原型对象中，如下面所示：

```js
function Person() {
}

Person.prototype.name = "Nicholas";
Person.prototype.age = 29;
Person.prototype.job = "Software Engineer";
Person.prototype.sayName = function () {
  alert(this.name);
};

var person1 = new Person();
person1.sayName();   // "Nicholas"

var person2 = new Person();
person2.sayName();   // "Nicholas"

alert(person1.sayName == person2.sayName);   // true
```

在此，我们将 `sayName()` 方法和所有属性直接添加到了 `Person` 的 `prototype` 属性中，构造函数变成了空函数。即使如此，也仍然可以通过调用构造函数来创建对象，而且新对象还会具有相同的属性和方法。但与构造函数模式不同的是，新对象的这些属性和方法是由所有实例共享的。换句话说，`person1` 和 `person2` 访问的都是同一组属性和同一个 `sayName()` 函数。要理解原型模式的工作原理，必须先理解 ECMAScript 中原型对象的性质。

#### 4.3.1 理解原型对象

无论什么时候，只要创建了一个新函数，就会根据一组特定的规则为该函数创建一个 `prototype` 属性，这个属性指向函数的原型对象。在默认情况下，所有原型对象都会自动获得一个 `constructor`（构造函数）属性，这个属性包含一个指向 `prototype` 属性所在函数的指针。就拿前面的例子来说，`Person.prototype.constructor` 指向 `Person`。而通过这个构造函数，我们还可继续为原型对象添加其他属性和方法。

创建了自定义的构造函数之后，其原型对象默认只会取得 `constructor` 属性；至于其他方法，则都是从 `Object` 继承而来的。当调用构造函数创建一个新实例后，该实例的内部包含一个指针（内部属性），指向构造函数的原型对象。ECMA-262 第 5 版中管这个指针叫 `[[Prototype]]`。虽然在脚本中没有标准的方式访问 `[[Prototype]]`，但 Firefox、Safari 和 Chrome 在每个对象上都支持一个属性 `__proto__`；而在其他实现中，这个属性对脚本则是完全不可见的。不过，要明确的真正重要的一点就是，这个连接存在于**实例与构造函数的原型对象之间**，而不是存在于实例与构造函数之间。

以前面使用 `Person` 构造函数和 `Person.prototype` 创建实例的代码为例，各对象之间的关系可以描述为：

```
                    ┌──────────────────────────┐
                    │        Person            │
                    │  (构造函数)              │
                    │  prototype ─────────┐    │
                    └─────────────────────┼────┘
                                          ▼
                    ┌──────────────────────────────┐
                    │      Person.prototype        │
                    │  constructor ──► Person      │
                    │  name / age / job / sayName  │
                    └──────────────────────────────┘
                          ▲                ▲
              [[Prototype]]│                │[[Prototype]]
                    ┌─────┴─────┐    ┌─────┴─────┐
                    │  person1  │    │  person2  │
                    └───────────┘    └───────────┘
```

`Person.prototype` 指向了原型对象，而 `Person.prototype.constructor` 又指回了 `Person`。原型对象中除了包含 `constructor` 属性之外，还包括后来添加的其他属性。`Person` 的每个实例——`person1` 和 `person2` 都包含一个内部属性，该属性仅仅指向了 `Person.prototype`；换句话说，它们与构造函数没有直接的关系。此外，要格外注意的是，虽然这两个实例都不包含属性和方法，但我们却可以调用 `person1.sayName()`。这是通过查找对象属性的过程来实现的。

虽然在所有实现中都无法访问到 `[[Prototype]]`，但可以通过 `isPrototypeOf()` 方法来确定对象之间是否存在这种关系。从本质上讲，如果 `[[Prototype]]` 指向调用 `isPrototypeOf()` 方法的对象（`Person.prototype`），那么这个方法就返回 `true`，如下所示：

```js
alert(Person.prototype.isPrototypeOf(person1));   // true
alert(Person.prototype.isPrototypeOf(person2));   // true
```

这里，我们用原型对象的 `isPrototypeOf()` 方法测试了 `person1` 和 `person2`。因为它们内部都有一个指向 `Person.prototype` 的指针，因此都返回了 `true`。

ECMAScript 5 增加了一个新方法，叫 `Object.getPrototypeOf()`，在所有支持的实现中，这个方法返回 `[[Prototype]]` 的值。例如：

```js
alert(Object.getPrototypeOf(person1) == Person.prototype);   // true
alert(Object.getPrototypeOf(person1).name);                 // "Nicholas"
```

#### 4.3.2 原型属性、实例属性与属性查找顺序

对象的属性在读取时遵循如下查找规则：

1. 先在对象自身（自有属性）中查找，找到即返回；
2. 找不到则沿着 `[[Prototype]]` 指针到原型对象上找；
3. 依此类推，直到 `Object.prototype`；仍找不到则返回 `undefined`。

这个过程是**读时穿透、写时自建**：如果给实例赋值一个与原型同名的属性，值会被写到**实例**上，原型上的同名属性不会被修改（除非属性是只读的访问器属性）。

```js
function Person() {}
Person.prototype.name = "Nicholas";

var p1 = new Person();
var p2 = new Person();

p1.name = "Greg";        // 在实例上新建自有属性，遮蔽原型属性
alert(p1.name);          // "Greg"
alert(p2.name);          // "Nicholas"（原型上的值不受影响）
alert(p1.hasOwnProperty("name"));   // true
alert(p2.hasOwnProperty("name"));   // false

delete p1.name;          // 删除实例属性后，重新「露出」原型属性
alert(p1.name);          // "Nicholas"
```

`hasOwnProperty()` 只在属性属于实例自身时才返回 `true`，可以用来区分「实例属性」和「原型属性」。

```mermaid
flowchart TD
    A["读取 obj.prop"] --> B{实例自有属性有吗?}
    B -->|有| C[返回实例上的值]
    B -->|没有| D{是访问器属性吗?}
    D -->|是| E[调用 getter]
    D -->|否| F["沿 [[Prototype]] 找原型对象"]
    F --> G{原型上有吗?}
    G -->|有| H[返回原型上的值]
    G -->|没有| I{原型是 Object.prototype 吗?}
    I -->|否| F
    I -->|是| J{Object.prototype 上有吗?}
    J -->|有| K[返回 Object.prototype 上的值]
    J -->|没有| L["返回 undefined"]
    M["写入 obj.prop = v"] --> N{原型上有同名访问器且只有 getter?}
    N -->|是| O["写入被忽略 / 严格模式抛错"]
    N -->|否| P["在实例上新建自有属性<br/>原型的同名属性不受影响"]
```

图解说明：

- **读是「沿链上溯」**，所以原型上后来加的方法立刻能被已有实例调用（原型的动态性）；**写是「就地自建」**，永远不会改到原型上。
- 因为写是自建，所以「给实例赋值同名属性」等于给原型属性**遮蔽**了一层，`delete` 掉实例属性后原型属性会重新露出来。
- 唯一的例外是**原型上的同名属性是只读访问器或 `writable: false`**：此时赋值会失败（严格模式抛 `TypeError`），而不会创建实例属性。
- `in` 操作符走的是「读」这条路（原型链上找得到就 `true`），`hasOwnProperty()` 只看实例自身——两者组合才能区分属性来源。



#### 4.3.3 理解属性删除与 in 操作符

`delete` 只能删除**自有属性**，对原型上的属性无效。而 `in` 操作符只要属性能通过原型链访问到就返回 `true`：

```js
alert("name" in p1);     // true（哪怕是原型上的）

function hasPrototypeProperty(obj, name) {
  return (name in obj) && !obj.hasOwnProperty(name);
}
```

#### 4.3.4 更简单的原型语法

可以用对象字面量一次性重写原型，代码更紧凑：

```js
function Person() {}

Person.prototype = {
  name: "Nicholas",
  age: 29,
  job: "Software Engineer",
  sayName: function () {
    alert(this.name);
  }
};

var friend = new Person();
alert(friend instanceof Person);        // true
alert(friend.constructor == Person);    // false  ← 注意
```

这里有一个副作用：`Person.prototype` 被整体替换后，`constructor` 属性不再指向 `Person`，而是指向 `Object`（字面量的原型）。如果 `constructor` 对代码有意义，需要手动补回：

```js
Person.prototype = {
  constructor: Person,   // 补回，但这样写的后果是 enumerable 变成 true
  name: "Nicholas",
  // ...
};
```

更好的做法是用 `Object.defineProperty()` 补回，使其与默认原型一样**不可枚举**：

```js
Object.defineProperty(Person.prototype, "constructor", {
  enumerable: false,
  value: Person
});
```

#### 4.3.5 原型的动态性

由于在原型中查找值的过程是一次搜索，因此对原型对象的任何修改都能立刻从实例上反映出来——无论是先创建实例还是后创建实例：

```js
var friend = new Person();
Person.prototype.sayHi = function () {
  alert("hi");
};
friend.sayHi();   // "hi" —— 可以立即调用
```

但如果**整体替换**了原型对象（`Person.prototype = {...}`），就切断了已有实例与新原型之间的联系，因为实例内部保存的仍是**旧原型对象**的引用：

```js
function Person() {}
var friend = new Person();

Person.prototype = { name: "Greg" };   // 整体替换

alert(friend.name);   // undefined —— 旧实例仍指向旧原型
```

#### 4.3.6 原生对象的原型

原型模式不仅用于自定义类型，所有原生引用类型（`Object`、`Array`、`String` 等）都通过原型提供方法。例如 `Array.prototype` 上的 `sort()`、`slice()`，`String.prototype` 上的 `substring()`、`indexOf()`。

```js
alert(typeof Array.prototype.sort);        // "function"
alert(typeof String.prototype.substring);  // "function"
```

原理上可以给原生原型追加方法（这叫「猴子补丁 monkey patching」），但**强烈不建议**在生产代码中这样做：它会污染全局、可能与后续标准实现或第三方库冲突，也不利于读者理解。更好的做法是写一个工具函数，接收目标值作为参数。

#### 4.3.7 原型对象的问题

原型模式最大的问题是：**所有实例共享原型上的属性**。对于基本值属性，由于「写时自建」，问题不大；但如果原型属性是**引用类型**（对象、数组），实例上的修改会直接落到原型上，从而影响所有实例：

```js
function Person() {}
Person.prototype.name = "Nicholas";
Person.prototype.friends = ["Shelby", "Court"];   // 引用类型放在原型上

var person1 = new Person();
var person2 = new Person();

person1.friends.push("Van");
alert(person1.friends);   // "Shelby,Court,Van"
alert(person2.friends);   // "Shelby,Court,Van" ← 被污染
alert(person1.friends === person2.friends);   // true
```

```text
引用类型放在原型上 → 所有实例指向同一份数据

  Person.prototype.friends = ["Shelby", "Court"];   ← 只有这一份数组
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
   person1.friends         person2.friends
   （无自有属性，读时穿透）  （无自有属性，读时穿透）
        │                       │
        └──────► 同一个数组对象 ◄┘

  person1.friends.push("Van")  →  改的是那唯一的一份
  → person2.friends 也变成 "Shelby,Court,Van"

  反之，基本值没问题：
  person1.name = "Greg"  →  在 person1 上新建自有属性，遮蔽原型
  → person2.name 仍是 "Nicholas"

  组合模式的解法：把 friends 放进构造函数
  ┌────────────────────────────┐   ┌────────────────────────────┐
  │ person1                    │   │ person2                    │
  │  name (自有)               │   │  name (自有)               │
  │  friends → ["Shelby","Court"]│  │  friends → ["Shelby","Court"]│
  └────────────────────────────┘   └────────────────────────────┘
        两个独立数组，互不影响；方法仍共享在原型上
```

图解说明：

- 规则只有一条：**原型上放方法和不变化的基本值，引用类型放构造函数**。
- 基本值之所以安全，是因为写入会在实例上新建自有属性（遮蔽原型），而不会回写原型；引用类型之所以危险，是因为 `push`/`obj.x = ...` 这类操作**没有触发写入**，直接改了共享的那一份。
- 区分「改内容」和「换引用」很关键：`person1.friends = [...]` 是换引用（安全），`person1.friends.push(...)` 是改内容（污染）。
- 同理，`Date`、`RegExp`、嵌套对象放在原型上都会共享，需要各自一份的都必须进构造函数。

### 4.4 组合使用构造函数模式和原型模式

解决上述问题的标准答案是**组合模式**：实例属性（每个实例各不相同的）放在构造函数中，共享的方法和不变的属性放在原型中：

```js
function Person(name, age, job) {
  this.name = name;
  this.age = age;
  this.job = job;
  this.friends = ["Shelby", "Court"];
}

Person.prototype = {
  constructor: Person,
  sayName: function () {
    alert(this.name);
  }
};

var person1 = new Person("Nicholas", 29, "Software Engineer");
var person2 = new Person("Greg", 27, "Doctor");

person1.friends.push("Van");
alert(person1.friends);   // "Shelby,Court,Van"
alert(person2.friends);   // "Shelby,Court" ← 不再互相影响
```

这是 ES5 时代创建自定义类型**最常见、最推荐**的方式：构造函数定义实例属性，原型定义共享的方法和属性。

### 4.5 动态原型模式

如果希望「构造函数是唯一的入口、又能享受原型的共享」，可以采用动态原型模式——在构造函数内按需初始化原型：

```js
function Person(name, age, job) {
  // 属性
  this.name = name;
  this.age = age;
  this.job = job;

  // 方法：只在第一次调用时添加到原型
  if (typeof this.sayName !== "function") {
    Person.prototype.sayName = function () {
      alert(this.name);
    };
  }
}

var friend = new Person("Nicholas", 29, "Software Engineer");
friend.sayName();
```

要点：条件判断只能用 `typeof this.sayName !== "function"`，**不能**写成 `if (!this.sayName)`——后者在原型已被初始化后仍会重复执行（`this.sayName` 读到的是原型上的函数，值为真）。

### 4.6 寄生构造函数模式

寄生构造函数（parasitic constructor）模式的思想是：创建一个函数，作用只是封装创建对象的代码，然后返回新创建的对象——除了使用 `new` 调用外，本质上就是工厂模式：

```js
function Person(name, age, job) {
  var o = new Object();
  o.name = name;
  o.age = age;
  o.job = job;
  o.sayName = function () {
    alert(this.name);
  };
  return o;
}

var friend = new Person("Nicholas", 29, "Software Engineer");
friend.sayName();   // "Nicholas"
```

典型用途：在不改动原型的前提下给原生类型扩展方法。例如创建一个带 `toPipedString()` 方法的数组：

```js
function SpecialArray() {
  var values = new Array();
  values.push.apply(values, arguments);
  values.toPipedString = function () {
    return this.join("|");
  };
  return values;
}

var colors = new SpecialArray("red", "blue", "green");
alert(colors.toPipedString());   // "red|blue|green"
```

注意事项：这样创建的对象与构造函数之间**没有原型关系**，`instanceof` 无法识别其类型（`colors instanceof SpecialArray` 为 `false`，`colors instanceof Array` 为 `true`）。返回的对象类型与构造函数无关，因此除非确实无法用其他模式实现，否则不推荐这种模式。

### 4.7 稳妥构造函数模式

稳妥对象（durable object）指的是**没有公共属性、其方法也不引用 `this`** 的对象，适合在禁止使用 `this`、`new` 的安全环境（如某些沙箱）中，以及防止数据被其他代码修改的场景。

```js
function Person(name, age, job) {
  // 创建要返回的对象
  var o = new Object();

  // 可以在这里定义私有变量和函数

  // 添加方法
  o.sayName = function () {
    alert(name);   // 注意：引用的是参数 name（闭包），而不是 this.name
  };

  // 返回对象
  return o;
}

var friend = Person("Nicholas", 29, "Software Engineer");
friend.sayName();   // "Nicholas"
```

要点：

- 除了 `sayName()`，没有其他办法可以访问 `name` 的值——没有公共属性，也没有 `this`。
- 创建实例时**不使用 `new`**（用了也无害，构造函数显式返回对象）。
- 这种模式下对象的类型同样无法通过 `instanceof` 识别。

```mermaid
flowchart TD
    A[要批量创建相似对象] --> B{需要 instanceof 识别类型?}
    B -->|不需要| C[工厂模式<br/>createPerson 返回普通对象]
    B -->|需要| D{需要安全沙箱 / 私有数据?}
    D -->|是| E[稳妥构造函数模式<br/>不用 new 不引用 this]
    D -->|否| F{能给原生类型加方法?}
    F -->|是| G[寄生构造函数模式<br/>new 调用但 return 其他对象]
    F -->|否| H[组合模式<br/>构造函数放属性 原型放方法]
    H --> I{希望构造函数是唯一入口?}
    I -->|是| J[动态原型模式]
    I -->|否| K[组合模式即可<br/>ES5 最常用]
    H -. 只用原型 .-> L[原型模式<br/>引用类型会共享污染]
    H -. 只用构造函数 .-> M[构造函数模式<br/>方法每实例重复创建]
```

图解说明：

- 判断主线只有两条：**要不要类型识别**（`instanceof`）、**要不要隔离引用类型**。
- 工厂模式最简单但对象没有类型；构造函数模式有类型却重复创建方法；原型模式省内存却共享引用类型——**组合模式把三者的优点合在了一起**。
- 动态原型模式只是把「原型初始化」搬进构造函数，用 `typeof this.sayName !== "function"` 做一次性守卫，工程价值有限但面试常问。
- 寄生构造函数与稳妥构造函数属于「特殊场景专用」，日常几乎用不到；前者给原生类型扩展方法，后者做私有数据封装。

| 模式 | 类型识别（`instanceof`） | 方法是否共享 | 引用类型是否隔离 | 典型用途 |
| --- | --- | --- | --- | --- |
| 工厂模式 | ✗ | ✗ | ✓ | 简单脚本、无需类型 |
| 构造函数模式 | ✓ | ✗ | ✓ | 需要类型的简单对象 |
| 原型模式 | ✓ | ✓ | ✗ | 方法多、属性少且不变 |
| **组合模式** | ✓ | ✓ | ✓ | **ES5 首选** |
| 动态原型模式 | ✓ | ✓ | ✓ | 想把初始化收进构造函数 |
| 寄生构造函数模式 | ✗ | ✗ | ✓ | 给原生类型扩展方法 |
| 稳妥构造函数模式 | ✗ | ✗ | ✓ | 禁用 `this`/`new` 的安全环境 |

---

## 五、继承

许多 OO 语言都支持两种继承方式：**接口继承**（只继承方法签名）和**实现继承**（继承实际的方法）。由于 ECMAScript 中没有函数签名，因此无法实现接口继承，**只支持实现继承**，而实现继承主要依靠**原型链**来完成。

### 5.1 原型链

原型链的基本思想是：让**子类型的原型对象**等于**父类型的实例**，于是子类型实例可以沿着原型链找到父类型原型上的属性和方法。

```js
function SuperType() {
  this.property = true;
}

SuperType.prototype.getSuperValue = function () {
  return this.property;
};

function SubType() {
  this.subproperty = false;
}

// 继承：用 SuperType 的实例重写 SubType 的原型
SubType.prototype = new SuperType();

SubType.prototype.getSubValue = function () {
  return this.subproperty;
};

var instance = new SubType();
alert(instance.getSuperValue());   // true
alert(instance.getSubValue());     // false
```

查找链为：`instance` → `SubType.prototype`（即一个 `SuperType` 实例） → `SuperType.prototype` → `Object.prototype`。

```text
原型链继承的连线图（SubType.prototype = new SuperType()）

  ┌───────────────────────┐
  │  instance             │  ← new SubType()
  │  subproperty = false  │  （自有属性只有这一条）
  └───────────┬───────────┘
              │ [[Prototype]]
              ▼
  ┌───────────────────────────────────┐
  │  SubType.prototype                │  ← 它其实是一个 SuperType 实例
  │  property = true   （父类实例属性）│
  │  getSubValue()                    │
  └───────────┬───────────────────────┘
              │ [[Prototype]]
              ▼
  ┌───────────────────────────────────┐
  │  SuperType.prototype              │
  │  constructor → SuperType          │
  │  getSuperValue()                  │
  └───────────┬───────────────────────┘
              │ [[Prototype]]
              ▼
  ┌───────────────────────────────────┐
  │  Object.prototype                 │  ← 所有引用类型的默认终点
  │  toString() valueOf() hasOwnProperty() ...
  └───────────┬───────────────────────┘
              │ [[Prototype]] = null  ← 链到此为止

  读取 instance.getSuperValue 的过程：
    instance ✗ → SubType.prototype ✗ → SuperType.prototype ✓ 命中
  写入 instance.property = false：
    只在 instance 上新建自有属性，遮蔽链上同名的 property
```

图解说明：

- 继承的关键动作只有一句：**把子类型的原型对象换成一个父类型的实例**，于是「父类实例属性 + 父类原型方法」整条链都挂在了子类型下面。
- 副作用也在这里：`property = true` 这类**父类实例属性被放到了 `SubType.prototype` 上**，所有子类实例共享它——引用类型就因此互相污染。
- 因为链的终点是 `Object.prototype`，所以任何自定义类型都自带 `toString()`、`valueOf()`、`hasOwnProperty()`。
- `instanceof` 和 `isPrototypeOf()` 都是「沿着这条链找一遍」，所以 `instance instanceof SuperType` 为 `true` 并不是因为构造函数，而是因为链上出现了 `SuperType.prototype`。



#### 5.1.1 别忘记默认的原型

所有引用类型默认都继承了 `Object`，原因是所有函数的默认原型都是 `Object` 的实例：`SuperType.prototype` 本身是一个对象，因此它的 `[[Prototype]]` 指向 `Object.prototype`。所以所有自定义类型都继承了 `toString()`、`valueOf()` 等方法。

#### 5.1.2 确定原型和实例的关系

```js
alert(instance instanceof Object);        // true
alert(instance instanceof SuperType);     // true
alert(instance instanceof SubType);       // true

alert(Object.prototype.isPrototypeOf(instance));      // true
alert(SuperType.prototype.isPrototypeOf(instance));   // true
alert(SubType.prototype.isPrototypeOf(instance));     // true
```

#### 5.1.3 谨慎地定义方法

子类型重写父类型方法时，必须在**替换原型之后**再定义，否则会被覆盖掉；而如果重写了 `Object.prototype` 上的方法（如 `toString()`），则会屏蔽整个原型链上的同名方法：

```js
SubType.prototype = new SuperType();
SubType.prototype.getSubValue = function () { /* ... */ };

// 重写父类型的方法
SubType.prototype.getSuperValue = function () {
  return false;
};
```

> 实践提醒：给原型添加方法时不要使用对象字面量整体重写，否则会切断原型链。

#### 5.1.4 原型链的问题

1. **引用类型属性被共享**。原型链继承中，父类型实例上的属性会被所有子类型实例共享，引用类型（如数组）互相污染：

```js
function SuperType() {
  this.colors = ["red", "blue", "green"];
}
function SubType() {}
SubType.prototype = new SuperType();

var instance1 = new SubType();
instance1.colors.push("black");
var instance2 = new SubType();
alert(instance2.colors);   // "red,blue,green,black" ← 被污染
```

2. **无法在不影响所有实例的情况下给父类型构造函数传参**。创建子类型原型时调用父构造函数，只能传一个「固定值」，而所有子类型实例都会继承这个值。

### 5.2 借用构造函数

**借用构造函数**（constructor stealing，也称伪造对象或经典继承）通过在子类型构造函数内部用 `call()`/`apply()` 调用父类型构造函数，让每个实例都拥有自己的一份属性：

```js
function SuperType(name) {
  this.name = name;
  this.colors = ["red", "blue", "green"];
}

function SubType(name) {
  // 继承 SuperType，同时还可以传递参数
  SuperType.call(this, name);
}

var instance1 = new SubType("Nicholas");
instance1.colors.push("black");
alert(instance1.colors);   // "red,blue,green,black"

var instance2 = new SubType("Greg");
alert(instance2.colors);   // "red,blue,green" ← 互不影响
```

优点：解决了引用类型共享问题，且可以向父类型构造函数传参。缺点：函数都在构造函数中定义，每个实例各有一份，**无法复用函数**；而且父类型原型上的方法对子类型不可见。因此，借用构造函数很少单独使用。

### 5.3 组合继承

组合继承（combination inheritance，也称伪经典继承）把**原型链**（复用方法）和**借用构造函数**（隔离实例属性）结合起来，是 ES5 时代最常用的继承模式：

```js
function SuperType(name) {
  this.name = name;
  this.colors = ["red", "blue", "green"];
}

SuperType.prototype.sayName = function () {
  alert(this.name);
};

function SubType(name, age) {
  // 第二次调用 SuperType：继承实例属性
  SuperType.call(this, name);
  this.age = age;
}

// 第一次调用 SuperType：建立原型链，继承方法
SubType.prototype = new SuperType();
SubType.prototype.constructor = SubType;
SubType.prototype.sayAge = function () {
  alert(this.age);
};

var instance1 = new SubType("Nicholas", 29);
instance1.colors.push("black");
alert(instance1.colors);   // "red,blue,green,black"
instance1.sayName();       // "Nicholas"
instance1.sayAge();        // 29

var instance2 = new SubType("Greg", 27);
alert(instance2.colors);   // "red,blue,green"
instance2.sayName();       // "Greg"
instance2.sayAge();        // 27
```

缺点：无论什么情况下，都会**调用两次父类型构造函数**——一次在创建子类型原型时，一次在子类型构造函数内部。子类型原型上会多出一份多余的父类型属性（`name`、`colors`），被实例上的同名自有属性遮蔽。

### 5.4 原型式继承

原型式继承（prototypal inheritance）借助一个中间函数，把一个对象作为另一个对象的基础，本质是**浅复制**：

```js
function object(o) {
  function F() {}
  F.prototype = o;
  return new F();
}

var person = {
  name: "Nicholas",
  friends: ["Shelby", "Court"]
};

var anotherPerson = object(person);
anotherPerson.name = "Greg";
anotherPerson.friends.push("Van");

var yetAnotherPerson = object(person);
yetAnotherPerson.name = "Linda";
alert(yetAnotherPerson.friends);   // "Shelby,Court,Van" ← 引用类型仍然共享
```

适用场景：只想让一个对象与另一个对象保持类似关系，且不需要新建构造函数。ES5 把这个模式规范化为了 `Object.create()`：

```js
var anotherPerson = Object.create(person);
// 也可以传第二个参数：属性描述符
var anotherPerson2 = Object.create(person, {
  name: { value: "Greg" }
});
```

`Object.create()` 的第一个参数为 `null` 时，可以创建出一个**原型为 `null`** 的「纯净字典对象」（没有 `toString`、`hasOwnProperty` 等继承方法），在作为键值表使用时更安全。

### 5.5 寄生式继承

寄生式继承（parasitic inheritance）在原型式继承的基础上，用一个函数封装继承过程，并在返回前**增强**对象：

```js
function createAnother(original) {
  var clone = object(original);   // 通过调用函数创建新对象（ES5 后可写 Object.create）
  clone.sayHi = function () {     // 以某种方式来增强这个对象
    alert("hi");
  };
  return clone;                   // 返回这个对象
}

var person = { name: "Nicholas", friends: ["Shelby", "Court"] };
var anotherPerson = createAnother(person);
anotherPerson.sayHi();   // "hi"
```

缺点与构造函数模式类似：函数无法复用，每个对象都有一份独立的 `sayHi`。在考虑性能时不适合大量使用。

### 5.6 寄生组合式继承

寄生组合式继承（parasitic combination inheritance）通过**借用构造函数**继承属性、通过**原型链**继承方法，并用「复制父类型原型」的方式避免调用两次父类型构造函数，被认为是 ES5 中**最理想的继承范式**：

```js
function inheritPrototype(subType, superType) {
  var prototype = Object.create(superType.prototype);   // 创建对象
  prototype.constructor = subType;                      // 增强对象
  subType.prototype = prototype;                        // 指定对象
}

function SuperType(name) {
  this.name = name;
  this.colors = ["red", "blue", "green"];
}

SuperType.prototype.sayName = function () {
  alert(this.name);
};

function SubType(name, age) {
  SuperType.call(this, name);   // 只调用一次父类型构造函数
  this.age = age;
}

inheritPrototype(SubType, SuperType);

SubType.prototype.sayAge = function () {
  alert(this.age);
};

var instance = new SubType("Nicholas", 29);
instance.sayName();   // "Nicholas"
instance.sayAge();    // 29
```

为什么更好：父类型构造函数只在子类型构造函数内部被调用一次；子类型原型上不再有多余的父类型实例属性；原型链保持不变，`instanceof` 与 `isPrototypeOf()` 均正常工作。

> ES5 之前的写法可用 `function F(){}; F.prototype = superType.prototype; subType.prototype = new F();` 代替 `Object.create`，效果等价。

```mermaid
flowchart LR
    subgraph 原型链继承
        A1["SubType.prototype = new SuperType()"] --> A2["✓ 方法复用<br/>✗ 引用属性共享<br/>✗ 无法传参"]
    end
    subgraph 借用构造函数
        B1["SuperType.call(this, name)"] --> B2["✓ 属性独立 可传参<br/>✗ 方法无法复用<br/>✗ 看不到父类原型方法"]
    end
    subgraph 组合继承
        C1["call 借属性 + 原型链借方法"] --> C2["✓ 属性独立 ✓ 方法复用<br/>✗ 父构造函数调用两次"]
    end
    subgraph 寄生组合继承
        D1["call 借属性 + Object.create 借原型"] --> D2["✓ 属性独立 ✓ 方法复用<br/>✓ 父构造函数只调用一次"]
    end
    A2 --> C1
    B2 --> C1
    C2 --> D1
```

图解说明：

- 演进路线很清晰：**原型链**解决方法复用 → **借用构造函数**解决属性隔离与传参 → **组合继承**把两者叠加 → **寄生组合**去掉重复调用。
- 判断一种继承好不好，看三点：父类引用类型属性是否隔离、父类原型方法能否复用、父类构造函数被调用几次。
- 组合继承唯一的浪费是「多出的一份父类实例属性」，它们被子类实例的自有属性遮蔽，不影响正确性，只影响内存与性能。
- 寄生组合继承用 `Object.create(superType.prototype)` 造一个「没有实例属性」的原型，链保持完整而父构造函数只跑一次。

| 继承方式 | 引用类型属性 | 父类原型方法 | 父构造函数调用次数 | 能否传参 | 评价 |
| --- | --- | --- | --- | --- | --- |
| 原型链继承 | 共享（污染） | ✓ 可见 | 1（创建原型时） | ✗ 只能固定值 | 基础，缺陷明显 |
| 借用构造函数 | 各自独立 | ✗ 不可见 | 1（每次 new 子类） | ✓ | 很少单独使用 |
| 组合继承 | 各自独立 | ✓ 可见 | **2** | ✓ | ES5 常用 |
| 原型式继承 | 共享（浅复制） | ✓ 可见 | 0 | ✗ | `Object.create()`，适合单对象 |
| 寄生式继承 | 共享（浅复制） | ✓ 可见 | 0 | ✗ | 方法不可复用 |
| **寄生组合式继承** | 各自独立 | ✓ 可见 | **1** | ✓ | **ES5 最理想** |

---

## 六、ES6 的 class 与这套机制的关系

ES6 引入了 `class` 关键字，但它**不是**一套新的继承模型，而是原型机制的语法糖：

```js
class Person {
  constructor(name) {
    this.name = name;          // 实例属性
  }
  sayName() {                  // 相当于 Person.prototype.sayName
    alert(this.name);
  }
  static create(name) {        // 静态方法，挂在构造函数本身
    return new Person(name);
  }
}

class Student extends Person {
  constructor(name, grade) {
    super(name);               // 相当于 Person.call(this, name)
    this.grade = grade;
  }
}

var s = new Student("Nicholas", 3);
s.sayName();                                   // "Nicholas"
alert(s instanceof Person);                    // true
alert(Object.getPrototypeOf(Student) === Person);   // true（静态方法也被继承）
```

需要知道的差异：

- `class` 声明**不会提升**（存在暂时性死区），且**必须**用 `new` 调用。
- `class` 体内部默认是严格模式。
- 原型上的方法**不可枚举**（`Object.keys(Person.prototype)` 为空数组），而用 `Person.prototype.sayName = ...` 定义的属性是可枚举的。
- 类的原型方法**不可被 `new` 调用**（没有 `[[Construct]]`）。
- 子类原型与父类原型之间通过 `[[Prototype]]` 连接（`Object.getPrototypeOf(Student.prototype) === Person.prototype`），因此子类会继承父类的静态方法。
- 用 `class` 定义的「私有字段」（`#field`）是真正的语言级私有，外部无法通过任何手段访问——这与本书时代的「下划线约定」或闭包模拟不同。

以具体版本为准：老旧环境（IE 系列）不支持 `class`，实际项目中通常需要通过 Babel 等工具转译；转译后的代码正是上面几节讲的组合继承 / 寄生组合继承。

```mermaid
classDiagram
    direction LR
    class Person {
        prototype
        create(name)
    }
    class PersonProto {
        constructor
        sayName()
    }
    class Student {
        prototype
    }
    class StudentProto {
        constructor
    }
    class studentInstance {
        name
        grade
    }
    class ObjectProto {
        toString()
        hasOwnProperty()
    }
    Person --> PersonProto : prototype 指向
    PersonProto --> Person : constructor 指回
    Student --> StudentProto : prototype 指向
    StudentProto --> Student : constructor 指回
    studentInstance --> StudentProto : 原型指针
    StudentProto --> PersonProto : 原型指针（extends）
    PersonProto --> ObjectProto : 原型指针
```

图解说明：

- `class Person {}` 在运行时只产生**两个对象**：构造函数 `Person` 本身，和 `Person.prototype`；`sayName()` 挂在后者上，所以所有实例共享同一份方法。
- 实例 `s` 与 `Student` 构造函数之间**没有任何连线**，它只指向 `Student.prototype`——这与 ES5 时代的原型模型完全一致。
- `extends` 建立的是 `Student.prototype → Person.prototype` 的连线，同时 `Object.getPrototypeOf(Student) === Person` 让静态方法也被继承（构造函数之间的「第二条链」）。
- `super(name)` 在运行时就是一次 `Person.call(this, name)`；`class` 只是把这套原型操作包装成了更易读的语法。



---

## 七、常见问题与注意事项

1. **忘记 `new`**。构造函数被当普通函数调用时，`this` 指向全局对象（严格模式下为 `undefined`，赋值会直接抛错），属性会污染全局。防御方式见 4.2.1。

2. **引用类型放在原型上导致共享污染**。数组、对象、日期等放在原型上，一个实例修改会波及全部实例。正确做法：引用类型放构造函数（组合模式），原型上只放方法和不变化的基本值。

3. **整体替换原型会切断已有实例**。`Person.prototype = {...}` 之后，之前创建的实例仍指向旧原型对象。要么在创建实例之前完成原型定义，要么使用 `Object.create()` 之外的方式谨慎处理。

4. **替换原型后 `constructor` 丢失**。对象字面量重写原型会让 `constructor` 指向 `Object`。若依赖它，需要手动补回（推荐用 `Object.defineProperty` 保持不可枚举）。

5. **`for-in` 会遍历原型链上的可枚举属性**。遍历自有属性请用 `Object.keys()`，或 `for-in` 配合 `hasOwnProperty()` 过滤。

6. **`defineProperty` 的默认值陷阱**。`configurable`/`enumerable`/`writable` 不写时默认是 `false`，这与直接赋值创建的属性（默认都是 `true`）恰好相反——很容易意外创建出不可枚举、只读的属性。

7. **`writable: false` 与严格模式**。非严格模式下写入静默失败；严格模式下抛 `TypeError`。调试时这类问题往往表现为「赋值没生效但也不报错」，建议涉及只读属性时开启严格模式。

8. **`instanceof` 依赖原型链而非构造函数名**。整体替换原型后，旧实例的 `instanceof` 结果会变化；跨 iframe / 跨 realm 的对象（如另一个窗口的 `Array`）`instanceof` 也可能返回 `false`，这类场景用 `Array.isArray()` 或 `Object.prototype.toString.call()` 更稳妥。

9. **`__proto__` 是非标准遗留属性**。虽然现代引擎普遍支持（后来被写进规范作为访问器），但生产代码应优先使用 `Object.getPrototypeOf()` / `Object.setPrototypeOf()`，且**不要**在性能敏感的代码里频繁调用 `Object.setPrototypeOf()`，它可能让引擎放弃对对象形状的优化。

10. **不要污染原生原型**。给 `Array.prototype`、`Object.prototype` 添加方法会影响全局所有代码，且可能与未来标准冲突。

---

## 八、小结

- ECMAScript 的对象是「无序属性的集合」，可以理解为名值对构成的散列表；每个对象都基于某个引用类型创建。
- 属性分**数据属性**和**访问器属性**，各自有 4 个内部特性；用 `Object.defineProperty()` / `Object.defineProperties()` 定义与修改，用 `Object.getOwnPropertyDescriptor()` 读取。
- 创建对象有多种模式：工厂模式（无类型标识）、构造函数模式（有类型标识、但方法重复创建）、原型模式（共享但引用类型互相污染）、**组合模式**（最常用）、动态原型模式、寄生构造函数模式、稳妥构造函数模式。
- 原型对象默认只有 `constructor` 属性；实例通过内部指针 `[[Prototype]]` 指向构造函数的原型对象，**而不是**指向构造函数。`isPrototypeOf()`、`Object.getPrototypeOf()` 可用于验证这种关系。
- 属性查找沿原型链进行：先实例、后原型，再 `Object.prototype`；读写规则不同——读取会穿透原型链，写入只在实例上创建自有属性。
- 继承只有**实现继承**，依赖原型链：原型链继承（方法共享但引用属性共享、无法传参）、借用构造函数（属性独立但方法无法复用）、**组合继承**（常用，但调用两次父构造函数）、原型式继承（`Object.create()`）、寄生式继承、**寄生组合式继承**（最理想）。
- ES6 的 `class` 是原型机制的语法糖，理解上述原理有助于理解 `class` 的行为边界与转译产物。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
