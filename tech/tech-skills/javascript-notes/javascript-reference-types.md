---
title: JavaScript<引用类型>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<引用类型>

> **一句话**：引用类型就是「值在堆上、变量存地址」的对象家族（Object / Array / Date / RegExp / Function / 三个基本包装类型），理解它们的内存模型和常用方法，就掌握了 JS 里一切「非原始值」的行为。

JavaScript<引用类型>

引用类型的值（对象）是引用类型的一个实例。在 ECMAScript 中，引用类型是一种数据结构，用于将数据和功能组织在一起。它也常被称为类，但这种称呼并不妥当。尽管 ECMAScript 从计数上讲是一门面向对象的语言，但它不具备传统的面向对象语言所支持的类和接口等基本结构。引用类型有时候也被称为对象定义，因为它们描述的是一类对象所具有的属性和方法。

```text
基本类型 vs 引用类型 —— 变量里到底存了什么

  基本类型（number / string / boolean / null / undefined / symbol / bigint）
  ┌──────────┬────────┐
  │ 变量 a   │  10    │   ← 变量直接持有值，赋值 = 拷贝值
  └──────────┴────────┘
  var b = a;   →  b 是另一份 10，改 b 不影响 a

  引用类型（object / array / function / date / regexp）
  ┌──────────┬──────────┐        堆内存
  │ 变量 obj ├────────┼───────► ┌───────────────────────┐
  └──────────┴──────────┘        │ { name: "Nicholas",   │
       │                          │   age: 29 }           │
       │ 栈：只存地址（指针）     └───────────────────────┘
       └─ 赋值 = 拷贝地址，两个变量指向同一个对象

  var o2 = obj;   →  o2 与 obj 指向同一块堆内存，改 o2.name 就是改 obj.name
  obj === o2      →  true（比较的是地址，不是内容）
```

图解说明：

- 基本类型的值直接存在变量里，复制变量就是复制值本身；引用类型的变量里只存一个**地址**，复制变量等于复制地址。
- 因此 `var o2 = obj` 之后改 `o2.name`，`obj.name` 也会变——它们本来就是同一个对象。
- `===` 比较引用类型时比的是**地址**：两个内容一模一样的对象字面量 `{} === {}` 结果是 `false`。
- 这也解释了为什么把对象传进函数后，函数内改属性会影响外部，而给形参重新赋值（`obj = {}`）却不会影响外部。

```mermaid
mindmap
  root((ECMAScript 引用类型))
    Object
      new Object()
      对象字面量
      所有类型的基类
    Array
      长度可变
      元素类型任意
      栈/队列/迭代/归并方法
    Date
      毫秒时间戳
      本地时间 vs UTC
    RegExp
      pattern + flags
      exec / test
    Function
      函数即对象
      函数名是指针
      arguments / this
    基本包装类型
      Boolean
      Number
      String
    单体内置对象
      Global
      Math
```

图解说明：

- 这张脑图就是本篇笔记的目录：先讲 Object（所有引用类型的公共基类），再依次展开 Array、Date、RegExp、Function。
- 最后两组比较特殊：三个**基本包装类型**让基本值也能调方法；Global 与 Math 是「不需 new 即可使用」的单体内置对象。
- 记住一条主线：**除了基本类型，其余一切都是对象**，连函数也是 Function 的实例。

*注意

--------------------------------------------------------------------------------

虽然引用类型于类看起来相似，但它们并不是相同的概念。为避免混淆，将不使用类这个概念。

若前所述，对象是某个特定引用类型的实例。新对象是使用 new 操作符后跟一个构造函数来创建的。构造函数本身就是一个函数，只不过该函数是出于创建新对象的目的而定义的。请看下面这行代码：

var person = new Object();

这行代码创建了 Object 引用类型的一个新实例，然后把该实例保存在了变量 person 中。使用的构造函数是 Object，它只为新对象定义了默认的属性和方法。ECMAScript 提供了很多原生引用类型（例如 Object），以便开发人员用以实现常见的计算任务。

Object 类型

--------------------------------------------------------------------------------

到目前为止，我们看到的大多数引用类型值都是 Object 类型的实例；而且，Object 也是 ECMAScript 中使用最多的一个类型。虽然 Object 的实例不具备多少功能，但对于在应用程序中存储和传输数据而言，它们确实是非常理想的选择。

创建 Object 实例的方式有两种。第一种是使用 new 操作符后跟 Object 构造函数，如下所示：

var person = new Object();

person.name = "Nicholas";

person.age = 29;

另一种方式是使用对象字面量表示法。对象字面量是对象定义的一种简写形式，目的在于简化创建包含大量属性的对象的过程。下面这个例子就使用了对象字面量语法定义了与前面那个例子中相同的 person 对象：

name : "Nicholas",

age : 29

var person = {

};

在这个例子中，左边的花括号（{）表示对象字面量的开始，因为它出现在了表达式上下文（expression context）中。ECMAScript 中的表达式上下文指的是能够返回一个值（表达式）。赋值操作符表示后面是一个值，所以左花括号在这里表示一个表达式的开始。同样的花括号，如果出现在一个语句上下文（statement context）中，例如跟在 if 语句的后面，则表示一个语句块的开始。

然后，我们定义了 name 属性，之后是一个冒号，再后面是这个属性的值。在对象字面量中，使用逗号分隔不同的属性，因此"Nicholas"后面是一个逗号。但是，在 age 属性的值29的后面不能添加逗号，因为 age 是这个对象的最后一个属性。在最后一个属性后面添加逗号，会在 IE7 及更早版本和 Opera 中导致错误。

在使用对象字面量语法时，属性名也可以使用字符串，如下面这个例子所示。

"name" : "Nicholas",

"age" : 29,

5 : true

var person = {

};

这个例子会创建一个对象，包含三个属性：name、age 和5。但这里的数值属性名会自动转换为字符串。

另外，使用对象字面量语法时，如果留空其花括号，则可以定义只包含默认属性和方法的对象，如下所示：

var person = {}; // 与 new Object()相同

person.name = "Nicholas";

person.age = 29;

这个例子与本节前面的例子是等价的，只不过看起来似乎有点奇怪。关于对象字面量语法，我们推荐只考虑对象属性名的可读性时使用。

*注意

--------------------------------------------------------------------------------

在通过对象字面量定义对象时，实际上不会调用 Object 构造函数（Firefox 2及更早版本会调用 Object 构造函数；但 Firefox 3之后就不会了）。

虽然可以使用前面介绍的任何一种方法来定义对象，但开发人员更青睐对象字面量语法，因为这种语法要求的代码量少，而且能够给人封装数据的感觉。实际上，对象字面量也是向函数传递大量可选参数的首选方式，例如：

var output = "";

output += "Name:" + args.name + "\n";

if(typeof args.name == "string"){

}

output += "Age:" + args.age + "\n";

if(typeof args.age == "number"){

}

alert(output);

function displayInfo(args){

}

name : "Nicholas",

age : 29

displayInfo({

});

name : "Greg"

displayInfo({

});

在这个例子中，函数 displayInfo()接受一个名为 args 的参数。这个参数可能带有一个名为 name 或 age 的属性，也可能这两个属性都有或者都没有。在这个函数内部，我们通过 typeof 操作符来检测每个属性是否存在，然后再基于相应的属性来构建一条要显示的消息。然后，我们调用了两次这个函数，每次都使用一个对象字面量来指定不同的数据。这两次调用传递的参数虽然不同，但函数都能正常执行。

*注意

--------------------------------------------------------------------------------

这种传递参数的模式是最适合需要向函数传入大量可选参数的情形。一般来讲，命名参数虽然容易处理，但在有多个可选参数的情况下就会显示不够灵活。最好的做法是对那些必需值使用命名参数，而使用对象字面量来封装多个可选参数。

一般来说，访问对象属性时使用的都是点表示法，这也是很多面向对象语言中通用的语法。不过，在 JavaScript 也可以使用方括号表示法来访问对象的属性。在使用方括号语法时，应该将要访问的属性以字符串的形式放在方括号中，如下面的例子所示。

alert(person["name"]); // "Nicholas"

alert(person.name); // "Nicholas"

从功能上看，这两种访问对象属性的方法没有任何区别。但方括号语法的主要优点是可以通过变量来访问属性，例如：

var propertyName = "name";

alert(person[propertyName]); // "Nicholas"

如果属性名中包含会导致语法错误的字符，或者属性名使用的是关键字或保留字，也可以使用方括号表示法。例如：

person["first name"] = "Nicholas";

由于"first name"中包含一个空格，所以不能使用点表示法来访问它。然而，属性名中是可以包含非字母非数字的，这时候就可以使用方括号表示法来访问它们。

通常，除非必须使用变量来访问属性，否则我们建议使用点表示法。

```text
浅拷贝 vs 深拷贝 —— 拷到第几层

  原始对象 obj = { name: "Nicholas", friends: ["Greg", "Tom"] }

  浅拷贝（只复制第一层属性）
  var shallow = { name: obj.name, friends: obj.friends }
      obj ────► { name:"Nicholas", friends ──┐
      shallow ► { name:"Nicholas", friends ──┼─► ["Greg","Tom"]  ← 共用同一个数组！
                                            └───────────────────
      shallow.friends.push("Bob")  →  obj.friends 也多了 "Bob"

  深拷贝（递归复制所有层级）
  var deep = { name: obj.name, friends: obj.friends.slice() }
      obj  ────► { name:"Nicholas", friends ─► ["Greg","Tom"] }
      deep ────► { name:"Nicholas", friends ─► ["Greg","Tom"] }  ← 两份独立数据
      deep.friends.push("Bob")     →  obj.friends 不受影响
```

图解说明：

- **浅拷贝**只复制对象自身的第一层属性；属性值如果是引用类型（对象、数组），拷过去的仍然是**同一个地址**。
- 所以改 `shallow.friends` 会连带改 `obj.friends`——这正是「赋值只是拷地址」在拷贝场景下的直接后果。
- **深拷贝**要求递归复制每一层嵌套结构，让两边彻底独立；嵌套里的函数、正则、Date 等特殊对象不能靠 `JSON.parse(JSON.stringify())` 完整还原。
- 常见坑：`Object.assign()`、`Array.prototype.slice()`、`concat()`、展开运算符 `{...obj}` **都只是浅拷贝**，嵌套层仍共享。

Array 类型

--------------------------------------------------------------------------------

除了 Object 之外，Array 类型恐怕是 ECMAScript 中最常用的类型了。而且，ECMAScript 中的数组与其他多数语言中的数组有着相当大的区别。虽然 ECMAScript 数组与其他语言中的数组都是数据的有序列表，但与其他语言不同的是，ECMAScript 数组的每一项可以保存任何类型的数据。也就是说，可以用数组的第一个位置来保存字符串，用第二个位置来保存数值，用第三个位置来保存对象，以此类推。而且，ECMAScript 数组的大小是可以动态调整的，即可以随着数据的添加自动增长以容纳新增数据。

创建数组的基本方式有两种。第一种是使用 Array 构造函数，如下面的代码所示。

var colors = new Array();

如果预先知道数组要保存的项目数量，也可以给构造函数传递该数量，而该数量会自动变成 length 属性的值。例如，下面的代码将创建 length 值为20的数组。

var colors = new Array(20);

也可以向 Array 构造函数传递数组中应该包含的项。以下代码创建了一个包含3个字符串值的数组：

var colors = new Array("red", "blue", "green");

当然，给构造函数传递一个值也可以创建数组。但这时候问题就复杂一点了，因为如果传递的是数值，则会按照该数值创建包含给定项数的数组；而如果传递的是其他类型的参数，则会创建包含那个值的只有一项的数组。下面就两个例子：

var colors = new Array(3); // 创建一个包含3项的数组

var names = new Array("Greg"); // 创建了一个包含1项，即字符串"Greg"的数组

另外，在使用 Array 构造函数时也可以省略 new 操作符。如下面的例子所示，省略 new 操作符的结果相同：

var colors = Array(3); // 创建一个包含3项的数组

var names = Array("Greg"); // 创建一个包含1项，即字符串"Greg"的数组

创建数组的第二种基本方法是使用数组字面量表示法。数组字面量由一对包含数组的方括号表示，多个数组项之间以逗号隔开，如下所示：

var colors = ["red", "blue", "green"]; // 创建一个包含3个字符串的数组

var names = []; // 创建一个空数组

var values = [1,2,]; // 不要这样！这样会创建一个包含2或3项的数组

var options = [,,,,,]; // 不要这样！这样会创建一个包含5或6项的数组

以上代码的第一行闯进了一个包含3个字符串的数组。第二行使用一对空方括号创建了一个空数组。第三行展示了在数组字面量的最后一项添加逗号的结果：在 IE 中，values 会成为一个包含3个项且每项的值分别为1、2和 undefined 的数组；在其他浏览器中，values 会成为一个包含2项且值分别为 1 和 2的数组。原因是 IE8 及之前版本中的 ECMAScript 实现在数组字面量方面存在 bug。由于这个 bug 导致的另一种情况如最后一行代码所示，该行代码可能会创建包含5项的数组（在 IE9+、Firefox、Opera、Safari 和 Chrome 中），也可能会创建包含6项的数组（在 IE8及更早版本中）。在像这种省略值的情况下，每一项都将获得 undefined 值；这个结果与调用 Array 构造函数时传递项数在逻辑上时相同的。但是由于 IE 的实现与其他浏览器不一致，因此我们强烈建议不要使用这种语法。

*注意

--------------------------------------------------------------------------------

与对象一样，在使用数组字面量表示法时，也不会调用 Array 构造函数（Friefox 3及更早版本除外）。

在读取和设置数组的值时，要使用方括号并提供相应值的基于0的数字索引，如下所示：

var colors = ["red", "blue", "green"]; // 定义一个字符串数组

alert(colors[0]); // 显示第一项

colors[2] = "black"; // 修改第三型

colors[3] = "brown"; // 新增第四项

方括号中的索引表示要访问的值。如果索引小于数组中的项数，则返回对应项的值，就像这个例子中的 colors[0]会显示"red"一样。设置数组的值也使用相同的语法，但会替换指定位置的值。如果设置某个值的索引超过了数组现有项数，如这个例子中的 colors[3]所示，数组就会自动增加到索引值加1的长度（就这个例子而言，索引是3，因此数组长度就是4）。

数组的项数保存在其 length 属性中，这个属性始终会返回0或更大的值，如下面这个例子所示：

var colors = ["red", "blue", "green"]; // 创建一个包含3个字符串的数组

var names = []; // 创建一个空数组

alert(colors.length); // 3

alert(names.length); // 0

数组的 length 属性很有特定——它不是只读的。因此，通过设置这个属性，可以从数组的末尾移除项或向数组中添加新项。请看下面的例子：

var colors = ["red", "blue", "green"]; // 创建一个包含3个字符串的数组

colors.length = 2;

alert(colors[2]); // undefined

这个例子中的数组 colors 一开始有3个值。将其 length 属性设置为2会移除最后一项（位置为2的那一项），结果再访问 colors[2]就会显示 undefined 了。如果将其 length 属性设置为大于数组项数的值，则新增的每一项都会取得 undefined 值，如下所示：

var colors = ["red", "blue", "green"]; // 创建一个包含3个字符串的数组

colors.length = 4;

alert(colors[3]); // undefined

在此，虽然 colors 数组包含3个项，但把它的 length 属性设置成了4。这个数组不存在位置3，所以访问这个位置的值就得到了特殊值 undefined。

利用 length 属性也可以方便地在数组末尾添加新项，如下所示：

var colors = ["red", "blue", "green"]; // 创建一个包含3个字符串的数组

colors[colors.length] = "black"; // （在位置3）添加一种颜色

colors[colors.length] = "brown"; // （在位置4）再添加一种颜色

由于数组最后一项的索引始终是 length-1，因此下一个新项的位置就是 length。每当在数组末尾添加一项后，其 length 属性都会自动更新以反应这一变化。换句话说，上面例子第二行中的 colors[colors.length]为位置3添加了一个值，最后一行的 colors[colors.length]则为位置4添加了一个值。当把一个值放在超出当前数组大小的位置上时，数组就会重新计算其长度值，即长度值等于最后一项的索引加1，如下面的例子所示：

var colors = ["red", "blue", "green"]; // 创建一个包含3个字符串的数值

colors[99] = "black"; //（在位置99）添加一种颜色

alert(colors.length); // 100

在这个例子中，我们向 colors 数组的位置99插入了一个值，结果数组新长度(length)就是100（99+1）。而位置3到位置98实际上都是不存在的，所以访问它们都将返回 undefined。

```text
length 的三种「脾气」

  1) length 是可写的 —— 截断
     colors = ["red","green","blue"];  colors.length = 2;
     索引:   0      1       2
           ┌─────┬───────┬───────┐
     之前  │ red │ green │ blue │   length = 3
           └─────┴───────┴───────┘
     之后  │ red │ green │  ✗   │   length = 2，"blue" 直接消失（不可恢复）
           └─────┴───────┴───────┘

  2) length 调大 —— 用空位（hole）补齐，读出来是 undefined
     colors.length = 4;   →  colors[3] === undefined（这个位置并不存在）

  3) 越界赋值 —— 自动把 length 拉到「最大索引 + 1」
     colors = ["red","green","blue"];  colors[99] = "black";
           ┌─────┬───────┬───────┬─────┬──────────────┬───────┐
     索引  │  0  │   1   │   2   │ 3~98│     99       │       │
           │ red │ green │ blue  │ 空位│    black     │       │
           └─────┴───────┴───────┴─────┴──────────────┴───────┘
     length = 100   ← 中间 96 个空位不占实际存储，但 length 照算

  追加项的惯用写法：colors[colors.length] = "newItem";
  （因为最后一项索引恒为 length-1，下一个空位正好是 length）
```

图解说明：

- `length` **不是只读属性**：改小会真的丢弃尾部元素（数据不可恢复），改大会制造「空位」而不是塞进 `undefined` 值。
- 空位（hole）和「值就是 undefined」看起来一样（读出来都是 `undefined`），但遍历时行为不同：`forEach`/`map`/`filter` 会跳过空位，`for` 循环和 `join` 不会。
- 越界赋值不会报错，只会让 `length` 瞬间变大——所以「稀疏数组」是性能陷阱，别拿数组当下标稀疏的哈希表用。
- 记忆口诀：**length 永远等于「最大已存在索引 + 1」**，手动设置则是直接覆盖这个规则。

*注意

--------------------------------------------------------------------------------

数组最多可以包含 4294967295 个项，这几乎已经能够满足任何变成需求了。如果想添加的项数超过了这个上限值，就会发生异常。而创建一个初始大小与这个上限值接近的数组，则可能会导致运行时间超长的脚本错误。

检测数组

--------------------------------------------------------------------------------

自从 ECMAScript3做出规定以后，就出现了确定某个对象是不是数组的经典问题。对于一个网页，或者一个全局作用域而言，适用 instanceof 操作符就能得到满意的结果：

// 对数组执行某些操作

if (value instanceof Array) {

}

instanceof 操作符的问题在于，它假定只有一个全局执行环境。如果网页中包含多个框架，那实际上就存在两个以上不同的全局执行环境，从而存在两个不同版本的 Array 构造函数。如果你从一个框架向另一个框架传入一个数组，那么传入的数组与第二个框架中原生的数组分别具有各自不同的构造函数。

为了解决这个问题，ECMAScript 5新增了 Array.isArray()方法。这个方法的目的是最终确定某个值到底是不是数组，而不管它是在哪个全局执行环境中创建的。这个方法的用法如下：

// 对数组执行某些操作

if(Array.isArray(value)){

}

支持 Array.isArray()方法的浏览器有 IE9+、Firefox 4+、Safari 5+、Opera 10.5+和 Chrome。

转换方法

--------------------------------------------------------------------------------

所有对象都具有 toLocaleString()、toString()和 valueOf()方法。其中，调用数组的 toString()方法会返回由数组中每个值的字符串形式拼接而成的一个以逗号分隔的字符串。而调用 valueOf()返回的还是数组。实际上，为了创建这个字符串会调用数组每一项 toString()方法。来看下面这个例子：

var colors = ["red", "blue", "green"]; // 创建一个包含3个字符串的数组

alert(colors.toString()); // red, blue, green

alert(colors.valueOf()); // red, blue, green

alert(colors);

在这里，我们首先显示地调用了 toString()方法，以便返回数组的字符串表示，每个值的字符串表示拼接成了一个字符串，中间以逗号分隔。接着调用 valueOf()方法，而最后一行代码直接将数组传递给了 alert()。由于 alert()要接受字符串参数，所以它会在后台调用 toString()方法，由于会得到与直接调用 toString()方法相同的结果。

另外，toLocaleString()方法经常会返回与 toString()和 valueOf()方法相同的值，但也不总是如此。当调用数组的 toLocaleString()方法时，它也会创建一个数组值的以逗号分隔得字符串。而与前两个方法唯一的不同之处在于，这一次为了取得每一项的值，调用的是每一项的 toLocaleString()方法，而不是 toString()方法。请看下面这个例子：

return "Nikolaos";

toLocaleString : function(){

},

return "Nicholas";

toString : function(){

}

var person1 = {

};

return "Grigorios";

toLocaleString : function(){

},

return "Greg";

toString : function(){

}

var person2 = {

};

var people = [person1, person2];

alert(people); // Nicholas, Greg

alert(people.toString()); // Nicholas,Greg

alert(people.toLocaleString()); // Nikolaos, Grigorios

我们在这里定义了两个对象：person1 和 person2。而且还分别为每个对象定义了一个 toString()方法和一个 toLocaleString()方法，这两个方法返回不同的值。然后，创建一个包含前面定义的两个对象的数组。在将数组传递给 alert()时，输出结果是"Nicholas, Greg"，因为调用了数组每一项的 toString()方法（同样，这与下一行显式调用 toString()方法得到的结果相同）。而当调用数组的 toLocaleString()方法时，输出结果是"Nikolaos, Grigorios"，原因是调用了数组每一项的 toLocaleString()方法。

数组继承的 toLocaleString()、toString()和 valueOf()方法，在默认情况下都会以逗号分隔的字符串的形式返回数组项。而如果适用 join()方法，则可以适用不同的分隔符来构建这个字符串。join()方法只接收一个参数，即用作分隔符的字符串，然后返回包含所有数组项的字符串。请看下面的例子：

var colors = ["red", "green", "blue"];

alert(colors.join(",")); // red,green,blue

alert(colors.join("||")); // red||green||blue

在这里，我们使用 join()方法重现了 toString()方法的输出。在传递逗号的情况下，得到了以逗号分隔的数组值。而在最后一行代码中，我们传递了双树线符号，结果就得到了字符串"red||green||blue"。如果不给 join()方法传入任何值，或者给它传入 undefined，则使用逗号作为分隔符。IE7及更早版本会错误的使用字符串"undefined"作为分隔符。

*注意

--------------------------------------------------------------------------------

如果数组中的某一项的值是 null 或者 undefined，那么该值在 join()、toLocaleString()、toString()和 valueOf()方法返回的结果中以空字符串表示。

栈方法

--------------------------------------------------------------------------------

ECMAScript 数组也提供了一种让数组的行为类似于其他数据结构的方法。具体来说，数组可以表现得就像栈一样，后者是一种可以限制插入和删除项的数据结构。栈是一种 LIFO（Last-In-First-Out，后进先出）的数据结构，也就是最新添加的项最早被移除。而栈中项的插入（叫做推入）和移除（叫做弹出），只发生在一个位置——栈的顶部。ECMAScript 为数组专门提供了 push()和 pop()方法，以便实现类以栈的行为。

push()方法可以接收任意数量的参数，把他们逐个添加到数组末尾，并返回修改后数组的长度。而 pop()方法则从数组末尾移除最后一项，减少数组的 length 值，然后返回移除的项。请看下面的例子：

var colors = new Array(); // 创建一个数组

var count = colors.push("red", green""); // 推入两项

alert(count); // 2

count = colors.push("black"); //推入另一项

alert(count); // 3

var item = colors.pop(); // 取得最后一项

alert(item); // "black"

alert(colors.length); // 2

以上代码中的数组可以看成是栈（代码本身没有任何区别，而 push()和 pop()都是以数组默认的方法）。首先，我们使用 push()将两个字符串推入数组的末尾，并将返回的结果保存在变量 count 中（值为2）。然后，再推入一个值，而结果仍然保存在 count 中。因为此时数组中包含3项，所以 push()返回3。在调用 pop()时，它会返回数组的最后一项，即字符串"black"。此后，数组中仅剩两项。

可以将栈方法与其他数组方法连用，像下面这个例子一样。

var colors = ["red", "blue"];

colors.push("brown"); // 添加另一项

colors[3] = "black"; // 添加一项

alert(colors.length); // 4

var item = colors.pop(); // 取得最后一项

alert(item); // "black"

在此，我们首先用两个值来初始化一个数组。然后，使用 push()添加第三个值，再通过直接在位置3上赋值来添加第四个值。而在调用 pop()时，该方法返回了字符串"black"，即最后一个添加到数组的值。

队列方法

--------------------------------------------------------------------------------

栈数据结构的访问规则是 LIFO（后进先出），而队列数据结构的访问规则是 FIFO（First-In-First-Out，先进先出）。队列在列表的末端添加项，从列表的前端移除项。由于 push()是向数组末端添加项的方法，因此要模拟队列只需一个从数组前端取得项的方法。实现这一操作的数组方法就是 shift()，它能够移除数组中的第一个项并返回该项，同时将数组长度减1。结合使用 shift()和 push()方法，可以像使用队列一样使用数组。

var colors = new Array(); // 创建一个数组

var count = colors.push("red", "green"); // 推入两项

alert(count); // 2

count = colors.push("black"); // 推入另一项

alert(count); // 3

var item = colors.shift(); // 取得第一项

alert(item); // "red"

alert(colors.length); // "2"

这个例子首先使用 push()方法创建了一个包含3中颜色名称的数组。代码中加粗的那一行使用 shift()方法从数组中取得了第一项，即"red"。在移除第一项之后，"green"就变成了第一项，而"black"则变成了第二项，数组也只包含两项了。

ECMAScript 还为数组提供了一个 unshift()方法。顾名思义，unshift()与 shift()的用途相反：它能在数组前端添加任意个项并返回新数组的长度。因此，同时使用 unshift()和 pop()方法，可以从相反的方向来模拟队列，即在数组的前端添加项，从数组末端移除项，如下面的例子所示。

var colors = new Array(); // 创建一个数组

var count = colors.unshit("red", "green"); // 推入两项

alert(count); // 2

count = colors.unshit("black"); // 推入另一项

alert(count); // 3

var item = colors.pop(); // 取得最后一项

alert(item); // "green"

alert(colors.length); // 2

这个例子创建了一个数组并使用 unshift()方法先后推入了3个值。首先是"red"和"green"，然后是"black"，数组中各项的顺序为"black"、"red"、"green"。在调用 pop()方法时，移除并返回的是最后一项，即"green"。

```text
四个方法 = 两组「进/出」，只是方向不同

                 数组前端 (index 0)              数组末端 (index length-1)
                        │                                  │
   shift()  ◄── 出 ─────┤                                  ├───── 进 ──►  push()
   unshift() ── 进 ────►│                                  │◄──── 出 ────  pop()
                        ▼                                  ▼

  push/pop      → 栈（LIFO，后进先出）：都只动末端，O(1)
  push/shift    → 队列（FIFO，先进先出）：一端进、另一端出
  unshift/pop   → 反向队列：前端进、末端出

  示例 1（栈）：
      push("red") → push("green") → push("black")
      ┌─────┬───────┬───────┐
      │ red │ green │ black │   pop() 取出 "black"（最后进的最先出）
      └─────┴───────┴───────┘

  示例 2（队列）：
      push("red") → push("green") → push("black")
      ┌─────┬───────┬───────┐
      │ red │ green │ black │   shift() 取出 "red"（最早进的最先出）
      └─────┴───────┴───────┘
      注意：shift() 会让后面每一项都向前挪一位，是 O(n) 操作
```

图解说明：

- 四个方法只有两个动作：**加**和**删**；区别只在动哪一头。
- `push`/`pop` 只动末端，效率高（O(1)）；`shift`/`unshift` 要搬动其余元素，数组越长越慢（O(n)）。
- 因此用数组模拟**队列**（`push` + `shift`）在数据量大时并不划算，需要频繁头部操作时应考虑链表或环形缓冲。
- 返回值也有讲究：`push`/`unshift` 返回**新长度**，`pop`/`shift` 返回**被移除的那一项**。

*注意

--------------------------------------------------------------------------------

IE7及更早版本对 JavaScript 的实现中存在一个偏差，其 unshift()方法总是返回 undefined 而不是数组的新长度。IE8在非兼容模式下会返回正确的长度值。

重排序方法

--------------------------------------------------------------------------------

数组中已经存在两个可以直接用来排序的方法：resverse()和 sort()。reverse()方法会反转数组项的顺序。请看下面例子：

var values = [1, 2, 3, 4, 5];

values.reverse();

alert(values); // 5, 4, 3, 2, 1

这里数组的初始值及顺序是1、2、3、4、5。而调用数组的 reverse()方法后，其值的顺序变成了5、4、3、2、1。这个方法的作用相当直观说明了，但不够灵活，因此才有了 sort()方法。

在默认情况下，sort()方法按升序排序数组项——即最小的值位于最前面，最大的值排在最后面。为了实现排序，sort()方法会调用每个数组项的 toString()转型方法，然后比较得到的字符串，以确定如何排序。即使数组中的每一项都是数值，sort()方法比较的也是字符串，如下所示：

var values = [0, 1, 5, 10, 15];

values.sort();

alert(values); // 0, 1, 10, 15, 5

可见，即使例子中值的顺序没有问题，但 sort()方法也会根据测试字符串的结果改变原来的顺序。因为数值5虽然小于10，但在进行字符串比较时，"10"则位于"5"的前面，于是数组的顺序就被修改了。不用说，这种排序方式在很多情况下都不是最佳方案。因此 sort()方法可以接收一个比较函数作为参数，以便我们指定哪个值位于哪个值得前面。

比较函数接收两个参数，如果第一个参数应该位于第二个之前则返回一个负数，如果两个参数相等则返回0，如果第一个参数应该位于第二个之后则返回一个正数。以下就是一个简单的比较函数：

return -1;

if(value1 < value2) {

return 1;

} else if (value1 > value2) {

return 0;

} else {

}

function compare(value1, value2) {

}

这个比较函数可以适用于大多数数据类型，只要将其作为参数传递给 sort()方法即可，如下面这个例子所示。

var values = [0, 1, 5, 10, 15];

values.sort(compare);

alert(values); // 0,1,5,10,15

在将比较函数传递到 sort()方法之后，数值仍然保持了正确的升序。当然，也可以通过比较函数产生降序排序的结果，只要交换比较函数返回的值即可。

return 1;

if (value1 < value2) {

return -1;

} else if (value1 > value2) {

return 0;

} else {

}

function compare(value1, value2) {

}

var values = [0, 1, 5, 10, 15];

values.sort(compare);

alert(values); // 15, 10, 5, 1, 0

在这个修改后的例子中，比较函数在第一个值应该位于第二个之后的情况下返回1，而在第一个值应该在第二个之前的情况下返回-1。交换返回值的意思是让更大的值排位更靠前，也就是对数组按照降序排序。当然，如果只想反转数组原来的顺序，使用 reverse()方法要更快一些。

*注意

--------------------------------------------------------------------------------

reverse()和 sort()方法的返回值是经过排序之后的数组。

对于数组类型或者其 valueOf()方法返回数值类型的对象类型，可以使用一个更简单的比较函数。这个函数只要用第二个值减第一个值即可。

return value2 - value1;

function compare(value1, value2) {

}

由于比较函数通过返回一个小于零、等于零或大于零的值来影响排序结果，因此减法操作就可以适当处理所有这些情况。

```mermaid
flowchart TD
    A["values.sort()"] --> B{传了比较函数?}
    B -->|没传| C[把每一项 toString 转成字符串]
    C --> C1[按字符编码逐位比较]
    C1 --> C2["[0,1,5,10,15] → [0,1,10,15,5]<br/>'10' 排在 '5' 前面"]
    B -->|传了| D["compare(a, b) 被反复调用"]
    D --> D1{返回值符号?}
    D1 -->|负数| E[a 排 b 前面]
    D1 -->|0| F[a 与 b 相对顺序不变]
    D1 -->|正数| G[a 排 b 后面]
    E --> H["升序：(a, b) => a - b"]
    G --> I["降序：(a, b) => b - a"]
```

图解说明：

- 不传比较函数时，`sort()` 的比较对象是**字符串**而不是原值，所以数值数组会排出 `0,1,10,15,5` 这种「反直觉」结果。
- 比较函数是排序算法的「裁判」：它只通过返回值的**符号**（负/零/正）表达「谁在前」，不需要真的算出差值。
- 对数值直接用 `(a, b) => a - b` 最省事；返回负数即 a 在前，正数即 b 在前，交换减法顺序就得到降序。
- 排序是**原地**进行的：`sort()`/`reverse()` 返回的就是原数组本身（同一个引用），不是新数组。

```text
sort 默认行为为什么坑：按字符串比，不是按数值比

  数值大小顺序 :  0 < 1 < 5 < 10 < 15
  字符串顺序   :  "0" < "1" < "10" < "15" < "5"     ← 逐字符比，"1" < "5"
                                ↑ "10" 跑到 "5" 前面去了

  正确做法（数值升序）
      [0, 1, 5, 10, 15].sort((a, b) => a - b)   →  [0, 1, 5, 10, 15]

  常见坑
      sort() 不传参对「数值数组」排序 —— 结果几乎总是错的
      比较函数里做字符串拼接再比大小 —— 同样退回字符串比较
      以为 sort() 返回新数组 —— 其实是原地修改原数组
```

图解说明：

- 根因是 `sort()` 无参时先 `toString()` 再比，而字符串比较是**逐字符**的，所以十位数会插到个位数前面。
- 只要数组里混了 `undefined`、对象等非数值项，减法写法就会得到 `NaN`，比较结果不稳定，必须自己写更严谨的比较函数。
- 稳定的排序语义是 ECMAScript 2019 之后才明确保证的；老引擎上相等元素的相对顺序不保证，别依赖它。

操作方法

--------------------------------------------------------------------------------

ECMAScript 为操作已经包含在数组中的项提供了很多方法。其中，concat()方法可以基于当前数组中的所有项创建一个新数组。具体来说，这个方法会先创建当前数组的一个副本，然后将接收到的参数添加到这个副本的末尾，最后返回新构建的数组。在没有给 concat()方法传递参数的情况下，它只是复制当前数组并返回副本。如果传递给 concat()方法的是一或多个数组，则该方法会将这些数组中的每一项都添加到结果数组中。如果传递的值不是数组，这些值就会被简单地添加到结果数组的末尾。下面来看一个例子。

var colors = ["red", "green", "blue"];

var colors2 = colors.concat("yellow", ["black", "brown"]);

alert(colors); // red, green, blue

alert(colors2); // red, green, blue, yellow, black, brown

以上代码开始定义了一个包含3个值得数组 colors。然后，基于 colors 调用了 concat()方法，并传入了字符串"yellow"和一个包含"black"和"brown"的数组。最终，结果数组 colors2中包含了"red"、"green"、"blue"、"yellow"、"black"和"brown"。至于原来的数组 colors，其值仍然保持不变。

下一个方法是 slice()，它能够基于当前数组中的一或多个项创建一个新数组。slice()方法可以接受一或两个参数，即要返回项的起始和结束位置。在只有一个参数的情况下，slice()方法返回从该参数指定位置开始到当前数组末尾的所有项。如果有两个参数，该方法返回起始和结束位置之间的项——但不包括结束位置的项。注意，slice()方法不会影响原始数组。请看下面的例子：

var colors = ["red", "green", "blue", "yellow", "purple"];

var colors2 = colors.slice(1);

var colors3 = colors.slice(1,4);

alert(colors2); // green,blue,yellow,purple

alert(colors3); // green,blue,yellow

在这个例子中，开始定义的数组 colors 包含5项。调用 slice()并传入1会得到一个包含4项的新数组；因为是从位置1开始复制，所以会包含"green"而不会包含"red"。这个新数组 colors2中包含的是"green"、"blue"、"yellow"和"purple"。接着，我们再次调用 slice()并传入了1和4，表示复制从位置1开始，到位置3结束。结果数组 colors3中包含了"green"、"blue"和"yellow"。

*注意

--------------------------------------------------------------------------------

如果 slice()方法的参数中有一个负数，则用数组长度加上该数来确定相应的位置。例如，在一个包含5项的数组上调用 slice(-2,-1)与调用 slice(3,4)得到的结果相同。如果结束位置小于起始位置，则返回空数组。

下面我们来介绍 splice()方法，这个方法恐怕要算是最强大的数组方法了，它有很多种用法。splice()的主要用途是向数组的中部插入项，但使用这种方法的方式则有如下3种。

· 删除：可以删除任意数量的项，只需指定2个参数：要删除的第一项的位置和要删除的项数。例如：splice(0,2)会删除数组中的前两项。

· 插入：可以向指定位置插入任意数量的项，只需提供3个参数：起始位置、0（要删除的项数）和要插入的项。如果要插入多个项，可以再传入第四、第五，以至任意多个项。例如，splice(2,0,"red","green")会从当前数组的位置2开始插入字符串"red"和"green"。

· 替换：可以向指定位置插入任意数量的项，且同时删除任意数量的项，只需指定3个参数：起始位置、要删除的项数和要插入的任意数量的项。插入的项数不必与删除的项数相等。例如 splice(2,1,"red","green")会删除当前位置2的项，然后再从位置2开始插入字符串"red"和"green"。

splice()方法始终都会返回一个数组，该数组中包含从原始数组中删除的项（如果没有删除任何项，则返回一个空数组）。下面的代码展示了上述3种使用 splice()方法的方式。

var colors = ["red", "green", "blue"];

var removed = colors.splice(0,1); // 删除第一项

alert(colors); // green, blud

alert(removed); // red，返回的数组中包含一项

removed = colors.splice(1,0,"yellow","orange"); // 从位置1开始插入两项

alert(colors); // green,yellow,orange,blue

alert(removed); // 返回的是一个空数组

removed = colors.splice(1, 1, "red", "purple"); // 插入两项，删除一项

alert(colors); // green,red,purple,orange,blue

alert(removed); // yellow，返回的数组中只包含一项

上面的例子首先定义了一个包含3项的数组 colors。第一次调用 splice()方法只是删除了这个数组的第一项，之后 colors 还包含"green"和"blue"两项。第二次调用 splice()方法时在位置1插入了两项，结果 colors 中包含"green"、"yellow"、"orange"和"blue"。这一次操作没有删除项，因此返回了一个空数组。最后一次调用 splice()方法删除了位置1处的一项，然后又插入了"red"和"purple"。在完成以上操作之后，数组 colors 中包含的是"green"、"red"、"purple"、"orange"和"blue"。

```text
concat / slice / splice —— 动原数组吗？返回什么？

  原数组 colors:  [ red | green | blue | yellow | purple ]   索引 0 1 2 3 4

  ① concat()  —— 不动原数组，返回「原项 + 新参数」的新数组
       colors.concat("white", ["black"])
       →  新数组 [ red green blue yellow purple | white | black ]
          colors 本身完全不变

  ② slice(start, end)  —— 不动原数组，返回「左闭右开」的截取副本
       colors.slice(1, 4)
       索引:      0     1       2      3       4
                 red [ green  blue  yellow ] purple
                        ↑start          ↑end（不含）
       →  新数组 [ green blue yellow ]，长度 = end - start = 3
       负数参数：slice(-2, -1) ≡ slice(3, 4)   （长度 + 负数）

  ③ splice(start, deleteCount, ...items)  —— 原地修改！返回「被删掉的项」
       colors.splice(1, 2, "X", "Y")
       删除:          [ green  blue ]        ← 2 项，返回值
       插入:              ↓  X     Y
       结果:  [ red | X | Y | yellow | purple ]
       splice(1, 0, "Z")  → 只插入不删除，返回空数组 []
```

图解说明：

- `concat()` 与 `slice()` 都是**非破坏性**的：返回新数组，原数组一个元素都不会少。
- `slice` 的区间是**左闭右开**（含 start、不含 end），长度恒等于 `end - start`；负数索引会先加上数组长度。
- `splice` 是**破坏性**的：它直接改原数组，返回值是「被删除项组成的数组」，没删任何项时返回空数组。
- 记忆口诀：**slice 切片（安全），splice 手术（会动刀）**；参数上 splice 的第二个参数是「删几项」而不是「到哪结束」。

位置方法

--------------------------------------------------------------------------------

ECMAScript 5为数组实例添加了两个位置方法：indexOf()和 lastIndexOf()。这两个方法都接收两个参数：要查找的项和（可选的）表示查找起点位置的索引。其中，indexOf()方法从数组的开头（位置0）开始向后查找，lastIndexOf()方法则从数组的末尾开始向前查找。

这两个方法都返回要查找的项在数组中的位置，或者在没找到的情况下返回-1。在比较第一个参数与数组中的每一项时，会使用全等操作符；也就是说，要求查找的项必须严格相等（就像使用===一样）。以下是几个例子。

var number2 = [1,2,3,4,5,4,3,2,1];

alert(number2.indexOf(4)); // 3

alert(numbers.lastIndexOf(4)); // 5

alert(numbers.indexOf(4,4)); // 5

alert(numbers.lastIndexOf(4,4)); // 3

var person = {name: "Nicholas"};

var people = [{name: "Nicholas"}];

var morePeople = [person];

alert(people.indecOf(person)); // -1

alert(morePeople.indexOf(person)); // 0

使用 indexOf()和 lastIndexOf()方法查找特定项在数组中的位置非常简单，支持它们的浏览器包括 IE9、Firefox2+、Safari3+、Opera9.5+和 Chrome。

迭代方法

--------------------------------------------------------------------------------

ECMAScript 5为数组定义了5个迭代方法。每个方法都接收两个参数：要在每一项上运行的函数和（可选的）运行该函数的作用域对象——影响 this 的值。传入这些方法中的函数会接收三个参数：数组项的值、该项在数组中的位置和数组对象本身。根据使用的方法不同，这个函数执行后的返回值可能会也可能不会影响方法的返回值。以下是这5个迭代方法的作用。

· every()：对数组中的每一项运行给定函数，如果该函数对每一项都返回 true，则返回 true。

· filter()：对数组中的每一项运行给定函数，返回该函数会返回 true 的项组成的数组。

· forEach()：对数组中的每一项运行给定函数。这个方法没有返回值。

· map()：对数组中的每一项运行给定函数，返回每次函数调用的结果组成的数组。

· some()：对数组中的每一项运行给定函数，如果该函数对任一项返回 true，则返回 true。

以上方法都不会修改数组中的包含的值。

```mermaid
mindmap
  root((数组迭代方法))
    条件判断
      every
        全部为 true 才 true
        短路：遇到 false 立刻停
      some
        任一为 true 就 true
        短路：遇到 true 立刻停
    产出新数组
      filter
        挑出返回 true 的项
        长度可能变短
      map
        一一映射成新值
        长度不变
    只做副作用
      forEach
        无返回值
        不能 break
    回调签名
      value
      index
      array
```

图解说明：

- 五个方法都接收**同一个形状的回调** `(value, index, array)`，区别只在「怎么用回调的返回值」。
- `every`/`some` 属于**归约成布尔值**（返回 true/false），且都能短路提前结束。
- `filter`/`map` 属于**产出新数组**：`filter` 可能变短，`map` 长度一定不变。
- `forEach` 只是循环的语法糖，**没有返回值也不能中途 break**，需要中断时应改用 `for`/`some`/`every`。

| 方法 | 回调返回值的用途 | 返回值 | 原数组是否被改 |
|---|---|---|---|
| every | 作为「是否继续且最终为 true」的判据 | boolean | 否 |
| some | 同上，方向相反 | boolean | 否 |
| filter | true 的项被保留 | 新数组（可能更短） | 否 |
| map | 返回值成为新数组的对应项 | 新数组（等长） | 否 |
| forEach | 被忽略 | undefined | 否（除非回调里自己改） |
| reduce / reduceRight | 累积成下一个 prev | 单一累积值 | 否 |

图解说明：

- 这张表是五个迭代方法 + 两个归并方法的速查：**全部都不修改原数组**。
- 只有 `forEach` 的返回值没有意义，其余方法都靠回调返回值驱动结果。
- 回调里直接改 `array` 参数虽然语法允许，但会让结果难以预测（尤其是 `filter`/`map` 中途改长度），实践中应避免。

在这些方法中，最相似的是 every()和 some()，它们都用于查询数组中的项是否满足某个条件。对 every()来说，传入的函数必须对每一项都返回 true，这个方法才返回 true；否则，它就返回 false。而 some()方法则是只要传入的函数对数组中的某一项返回 true，就会返回 true。请看以下例子。

var numbers = [1,2,3,4,5,4,3,2,1];

return (item > 2);

var everyResult = numbers.every(function(item, index, array){

});

alert(everyResult); // false

return (item > 2);

var someResult  = numbers.some(function(item, index, array){

});

alert(someResult); // true

以上代码调用了 every()和 some()，传入的函数只要给定项大于2就会返回true。对于 every()，它返回的是 false，因为只有部分数组项复合条件。对于 some()，结果就是 true，因为至少有一项是大于2的。

下面再看一看 filter()函数，它利用指定的函数确定是否再返回的数组中包含某一项。例如，要返回一个所有数值都大于2的数组，可以使用以下代码。

var numbers = [1,2,3,4,5,4,3,2,1];

return (item > 2);

var filterResult = numbers.filter(function(item, index, array){

});

alert(filterResult); // [3,4,5,4,3]

这里，通过调用 filter()方法创建并返回了3、4、5、4、3的数组，因为传入的函数对它们每一项都返回 true。这个方法对查询复合某些条件的所有数组项非常游用。

map()也返回一个数组，而这个数组的每一项都是在原始数组中的对应项上运行传入函数的结果。例如，可以给数组中的每一项乘以2，然后返回这些乘积组成的数组，如下所示。

var number2 = [1,2,3,4,5,4,3,2,1];

return item * 2;

var mapResult = number.map(function(item, index, array){

});

alert(mapResult); // [2,4,6,8,10,8,6,4,2]

以上代码返回的数组中包含给每个数乘以2之后的结果。这个方法适合创建包含的项与另一个数组一一对应的数组。

最后一个方法是 forEach()，它只是对数组中的每一项运行传入的函数。这个方法没有返回值，本质上与使用 for 循环迭代数组一样。来看一个例子。

var numbers = [1,2,3,4,5,4,3,2,1];

// 执行某些操作

numbers.forEach(function(item, index, array){

});

这些数组方法通过执行不同的操作，可以大大方便处理数组的任务。支持这些迭代方法的浏览器有 IE9+、Firefox2+、Safari3+、Opera9.5+和 Chrome。

归并方法

--------------------------------------------------------------------------------

ECMAScript 5还新增了两个归并数组的方法：reduce()和reduceRight()。这两个方法都会迭代数组的所有项，然后构建一个最终返回的值。其中，reduce()方法从数组的第一项开始，逐个遍历到最后。而 reduceRight()则从数组的最后一项开始，向前遍历到第一项。

这两个方法都接收两个参数：一个在每一项上调用的函数和（可选的）作为归并基础的初始值。传给 reduce()和 reduceRight()的函数接收4个参数：前一个值、当前值、项的索引和数组对象。这个函数返回的任何值都会作为第一个参数自动传给下一项。第一次迭代发生在数组的第二项上，因此第一个参数是数组的第一项，第二个参数就是数组的第二项。

使用 reduce()方法可以执行求数组中所有值之和的操作，比如：

var values = [1,2,3,4,5];

return prev + cur;

var sum = values.reduce(function(prev, cur, index, array){

});

alert(sum); // 15

第一次执行回调函数，prev 是1，cur 是2。第二次，prev 是3（1加2的结果），cur是3（数组的第三项）。这个过程会持续到把数组中的每一项都访问一遍，最后返回结果。

reduceRight()的作用类似，只不过方向相反而已。来看下面这个例子。

var values = [1,2,3,4,5];

return prev + cur;

var sum = values.reduceRight(function(prev, cur, index, array){

});

alert(sum); // 15

在这个例子中，第一次执行回调函数，prev 是5，cur是4。当然，最终结果相同，因为执行的都是简单相加的操作。

使用 reduce()还是 reduceRight()，主要取决于要从哪头开始遍历数组。除此之外，它们完全相同。

支持这两个归并函数的浏览器有 IE9+、Firefox3+、Safari4+、Opera10.5和 Chrome。

```text
reduce —— 把数组「折叠」成一个值

  values = [1, 2, 3, 4, 5]      回调签名 (prev, cur, index, array)

  不给初始值：第一次迭代从第 2 项开始，prev = 第 1 项
      prev=1  cur=2  → 3
      prev=3  cur=3  → 6
      prev=6  cur=4  → 10
      prev=10 cur=5  → 15        最终返回 15

  给了初始值 100：第一次迭代从第 1 项开始，prev = 100
      prev=100 cur=1 → 101
      prev=101 cur=2 → 103
      ...                → 115   最终返回 115

  reduceRight：只是方向反过来，从最后一项往前折
      [1,2,3,4,5].reduceRight((prev, cur) => prev + cur)  →  同样是 15
      但对「顺序敏感」的操作（如字符串拼接、扁平化）结果不同

  典型用途：求和、求最大值、数组转对象、数组扁平化、去重
```

图解说明：

- `reduce` 的核心是「**滚雪球**」：回调的返回值会变成下一次调用的 `prev`，最后吐出唯一的累积值。
- **不给初始值**时，数组第 1 项直接当初始 `prev`，所以回调只会执行 `length - 1` 次；空数组不传初始值会抛异常。
- **给了初始值**时，迭代从第 1 项开始、回调执行 `length` 次；空数组则直接返回初始值——这是防崩溃的常用写法。
- 回调的第 3、4 个参数（`index`、`array`）常被忽略，但在「按索引分组」「判断是否最后一项」时很有用。

Date类型

--------------------------------------------------------------------------------

ECMAScript 中的 Date 类型是在早期 Java 中的 java.util.Date 类的基础上构建的。为此，Date 类型使用自 UTC（Coordinated Universal Time，国际协调时间）1970年1月1日午夜（零时）开始经过的毫秒数来保存日期。在使用这种数据存储格式的条件下，Date 类型保存的日期能够精确到1970年1月1日之前或之后的285616年。

要创建一个日期对象，使用 new 操作符和 Date 构造函数即可，如下所示：

var now = new Date();

在调用 Date 构造函数而不传递参数的情况下，新创建的对象自动获得当前日期和时间。如果想根据特定的日期和时间创建日期对象，必须传入表示该日期的毫秒数（即从UTC时间1970年1月1日午夜起至该日期止经过的毫秒数）。为了简化这一计算过程，ECMAScript 提供了两个方法：Date.parse()和 Date.UTC()。

其中，Date.parse()方法接收一个表示日期的字符串参数，然后尝试根据这个字符串返回相应日期的毫秒数。ECMA-262没有定义 Date.parse()应该支持哪种日期格式，因此这个方法的行为因实现而异，而且通常是因地而异。将地区设置为美国的浏览器通常都接受下列日期格式：

· "月/日/年"，如6/13/2004；

· “英文月名 日,年”，如 January 12,2004；

· “英文星期几英文月名 日 年 时:分:秒 时区”，如 Tue May 25 2004 00:00:00 GMT-0700。

· ISO 8601 扩展格式 YYYY-MM-DDTHH:mm:ss sssZ（例如 2004-05-25T00:00:00）。只有兼容 ECMAScript 5的实现支持i这种格式。

例如，要为2004年5月25日创建一个日期对象，可以使用下面代码：

var someDate = new Date(Date.parse("May 25, 2004"));

如果传入 Date.parse()方法的字符串不能表示日期，那么它会返回 NaN。实际上，如果直接将表示日期的字符串传递给 Date 构造函数，也会在后台调用 Date.parse()。换句话说，下面的代码与前面的例子是等价的：

var someDate = new Date("May 25, 2004");

这行代码将会得到与前面相同的日期对象。

```mermaid
flowchart TD
    A[要造一个 Date 对象] --> B{手里有什么?}
    B -->|什么都不要| C["new Date()<br/>当前本地时间"]
    B -->|毫秒数| D["new Date(ms)<br/>按 UTC 1970-01-01 零点起算"]
    B -->|日期字符串| E["new Date('May 25, 2004')<br/>后台调 Date.parse()"]
    B -->|年月日时分秒数字| F["new Date(2005, 4, 5, 17, 55, 55)"]
    B -->|想要 UTC 基准| G["new Date(Date.UTC(2005, 4, 5))"]
    E --> E1{字符串能解析吗?}
    E1 -->|不能| E2["得到 Invalid Date<br/>getTime() 返回 NaN"]
    E1 -->|能| E3[各引擎解析规则不一致<br/>尽量用 ISO 8601]
    F --> F1[按本地时区解释<br/>月份从 0 开始!]
    G --> G1[按 GMT/UTC 解释]
```

图解说明：

- Date 内部只存一个数字：**自 UTC 1970-01-01 00:00:00 起经过的毫秒数**，所以它天然是「时间戳容器」而不是本地日历。
- `new Date(2005, 4, 5)` 里的 `4` 表示**五月**——月份是 0 基的，这是 Date 最常见的坑之一。
- 数字参数走**本地时区**，而 `Date.UTC()` 走 **GMT/UTC**；同一个参数组合，两者可能差出若干小时。
- 日期字符串解析在规范里没有强制统一格式，不同引擎/地区结果可能不同，跨平台代码应优先使用 ISO 8601（`YYYY-MM-DDTHH:mm:ss.sssZ`）。

```text
Date 的「两套时区」陷阱

  同一个时刻，UTC 与本地时间读数不同：

        UTC (GMT)                本地时间 (如 UTC+8)
      ┌──────────────┐        ┌──────────────┐
      │ 2005-05-05   │        │ 2005-05-05   │
      │ 09:55:55     │        │ 17:55:55     │
      └──────────────┘        └──────────────┘
              └───── 差 8 小时 ─────┘
        但它们的「毫秒时间戳」完全相同

  读的方法分两族：
      getFullYear / getMonth / getDate / getHours ...   → 按本地时区
      getUTCFullYear / getUTCMonth / getUTCHours ...    → 按 UTC

  写的方法同理：setHours 与 setUTCHours 改的是不同的「视图」
```

图解说明：

- Date 存的是**绝对时刻**，显示时才按某个时区「投影」成年月日时分秒——这就是两套 getter 存在的原因。
- `getMonth()` 返回 0~11、`getDay()` 返回 0~6（0 是周日），这类 0 基返回值是格式化日期时最容易写错的地方。
- 比较两个日期不要用 `==`（会触发对象转字符串），应统一转成时间戳：`a.getTime() > b.getTime()` 或 `+a > +b`。
- 解析失败得到的是 `Invalid Date`，它的 `getTime()` 返回 `NaN`，任何数值比较都为 false，错误会静默传播。

*注意

--------------------------------------------------------------------------------

日期对象及其在不同浏览器中的实现有许多奇怪的行为。其中有一种倾向是将超出范围的值替换成当前的值，以便生成输出。例如，在解析"January 32, 2007"时，有的浏览器会将其解释为"February 1,2007"。而 Opera 则倾向于插入当前月份的当前日期，返回 "January 当前日期，2007"。也就是说，如果在 2007年9月21日运行前面的代码，将会得到"January 21, 2007"（都是21日）。

Date.UTC()方法 同样也返回表示日期的毫秒数，但它与 Date.parse()在构建值时使用不同的信息。Date.UTC()的参数分别是年份、基于0的月份（一月是0，二月是1，以此类推）、月中的哪一天（1到31）、小时数（0到23）、分钟、秒以及毫秒数。在这些参数中，只有前两个参数（年和月）是必需的。如果没有提供月中的天数，则假设天数为1；如果省略其他参数，则统统假设为0。以下是两个使用 Date.UTC()方法的例子：

// GMT 时间 2000年1月1日午夜零时

var y2k = new Date(Date.UTC(2000, 0));

// GMT 时间2005年5月5日下午5:55:55

var allFives = new Date(Date.UTC(2005, 4, 5, 17, 55, 55));

这个例子创建了两个日期对象。第一个对象表示 GMT 时间2000年1月1日午夜零时，传入的值一个是表示年份的2000，一个是表示月份的0（即一月份）。因为其他参数是自动填充的（即月中的天数为1，其他所有参数均为0），所以结果就是该月第一天的午夜零时。第二个对象表示 GMT 时间2005年5月5日下午5:55:55，即使日期和时间中只包含5，也需要传入不一样的参数：月份必须是4（因为月份是基于0的）、小时必须设置为17（因为小时以0到23表示），剩下的参数就很直观了。

如同模仿 Date.parse()一样，Date 构造函数也会模仿 Date.UTC()，但有一点明显不同：日期和时间都基于本地时区而非 GMT 来创建。不过，Date 构造函数接收的参数仍然与 Date.UTC()相同。因此，如果第一个参数是数值，Date 构造函数就会假设该值是日期中的年份，而第二个参数是月份，一次类推。据此，可以将前面的例子重写如下：

// 本地时间2000年1月1日午夜零时

var y2k = new Date(2000, 0);

// 本地时间2005年5月5日下午5:55:55

var allFives = new Date(2005, 4, 5, 17, 55, 55);

以上代码创建了与前面例子中相同的两个日期对象，只不过这次的日期都是基于系统设置的本地时区创建的。

ECMAScript 5添加了 Date.now()方法，返回表示调用这个方法时的日期和时间的毫秒数。这个方法简化使用 Date 对象分析代码的工作。例如：

// 取得开始时间

var start = Date.now();

// 调用函数

doSomething();

// 取得停止时间

var stop = Date.now();

result = stop - start;

支持 Date.now()方法的浏览器包括 IE9+、Firefox3+、Safari3+、Opera10.5和 Chrome。在不支持它的浏览器中，使用+操作符把 Date 对象转换成字符串，也可以达到同样的目的。

// 取得开始时间

var start = +new Date();

// 调用函数

doSomething();

// 取得停止时间

var stop = +new Date(),

result = stop - start;

继承的方法

--------------------------------------------------------------------------------

与其他引用类型一样，Date 类型也重写了 toLocaleString()、toString()和 valueOf()方法；但这些方法返回的值与其他类型中的方法不同。Date 类型的 toLocaleString()方法会按照与浏览器设置的地区相适应的格式返回日期和时间。这大致意味着时间格式中会包含 AM 或 PM，但不会包含时区信息（当然，具体的格式会因浏览器而异）。而 toString()方法则通常返回带有时区的日期和时间，其中时间一般以军用时间（即小时的范围是0到23）表示。下面给出了在不同浏览器中调用 toLocaleString()和 toString()方法，输出 PST（Pacific Standard Time，太平洋标准时间）时间2007年2月1日午夜零时的结果。

Internet Explorer 8

toLocaleString()  —— Thursday, February 01, 2007 12:00:00 AM

toString() —— Thu Feb 1 00:00:00 PST 2007

Firefox 3.5

toLocaleString() —— Thursday, February 01, 2007 12:00:00 AM

toString() —— Thu Feb 01 2007 00:00:00 GMT-0800（Pacific Standard Time）

Safari 4

toLocaleString() —— Thursday, February 01, 2007 00:00:00

toString() —— Thu Feb 01 2007 00:00:00 GMT-0800（Pacific Standard Time）

Chrome 4

toLocaleString() —— Thu Feb 01 2007 00:00:00 GMT-0800（Pacific Standard Time）

toString() —— Thu Feb 01 2007 00:00:00 GMT-0800（Pacific Standard Time）

Opera 10

toLocaleString() —— 2/1/2007 12:00:00 AM

toString() —— Thu, 01 Feb 2007 00:00:00 GMT-0800

显然，这两个方法在不同的浏览器中返回的日期和时间格式可谓大相径庭。事实上，toLocaleString()和 toString()的这一差别仅在调试代码时比较有用，而在显示日期和时间时没有什么价值。

至于 Date 类型和 valueOf()方法，则根本不返回字符串，而是返回日期的毫秒表示。因此，可以方便使用比较操作符（大于或小于）来比较日期值。请看下面的例子。

var date1 = new Date(2007, 0, 1); // "January 1, 2007"

var date2 = new Date(2007, 1, 1); // "February 1, 2007"

alert(date1 < date2); // true

alert(date1 > date2); // false

从逻辑上讲，2007年1月1日要早于2007年2月1日，此时如果我们说前者小于后者比较符合常理。而表示2007年1月1日的毫秒值小于表示2007年2月1日的毫秒值，因此在首先使用小于操作符比较日期时，返回的结果是 true。这样，就为我们比较日期提供了极大方便。

日期格式化方法

--------------------------------------------------------------------------------

Date 类型还有一些专门用于将日期格式化为字符串的方法，这些方法如下：

· toDateString() —— 以特定于实现的格式显示星期几、月、日和年；

· toTimeString() —— 以特定于实现的格式显示时、分、秒和时区；

· toLocaleDateString() —— 以特定于地区的格式显示星期几、月、日和年；

· toLocaleTimeString() —— 以特定于实现的格式显示时、分、秒；

· toUTCString() —— 以特定于实现的格式完整的 UTC 日期。

与 toLocaleString()和 toString()方法一样，以上这些字符串格式方法的输出也是因浏览器而异的，因此没有哪一个方法能够用来在用户界面中显示一致的日期信息。

*注意

--------------------------------------------------------------------------------

除了前面介绍的方法之外，还有一个名叫 toGMTString()的方法，这是一个与 toUTCString()等价的方法，其存在目的在于确保向后兼容。不过，ECMAScript 推荐现在编写的代码一律使用 toUTCString()方法。

日期/时间组件方法

--------------------------------------------------------------------------------

到目前为止，剩下还未介绍的 Date 类型的方法（如下表所示），都是直接取得和设置日期值中特定部分的方法了。需要注意的是，UTC 日期指的是在没有时区偏差的情况下（将日期转换为 GMT 时间）的日期值。

方法

说明

getTime()

返回表示日期的毫秒数；与 valueOf()方法返回的值相同

setTime(毫秒)

以毫秒数设置日期，会改变整个日期

getFullYear()

取得4位数的年份（如2007而非07）

getUTCFullYear()

返回 UTC 日期的4位数年份

setFullYear(年)

设置日期的年份。传入的年份值必须是4位数字（如2007而非仅07）

setUTCFullYear(年)

设置 UTC 日期的年份。传入的年份值必须是4位数字（如2007而非仅07）

getMonth()

返回日期中的月份，其中0表示一月，11表示十二月

getUTCMonth()

返回 UTC 日期中的月份，其中0表示一月，11表示十二月

setMonth(月)

设置日期的月份。传入的月份值必须大于0，超过11则增加年份

setUTCMonth(月)

设置 UTC 日期的月份。传入的月份值必须大于0，超过11则增加年份

getDate()

返回日期月份中的天数（1到31）

getUTCDate()

返回 UTC 日期月份中的天数（1到31）

setDate(日)

设置日期月份中的天数。如果传入的值超过了该月中应有的天数，则增加月份

setUTCDate(日)

设置 UTC 日期月份中的天数。如果传入的值超过了该月中应用的天数，则增加月份

getDay()

返回日期中星期的星期几（其中0表示星期日，6表示星期六）

getUTCDay()

返回 UTC 日期中星期的星期几（其中0表示星期日，6表示星期六）

getHours()

返回日期中的小时数（0到23）

getUTCHours()

返回 UTC 日期中的小时数（0到23）

setHours(时)

设置日期中的小时数。传入的值超过了23则增加月份中的天数

setUTCHours(时)

设置 UTC 日期中的分钟数。传入的值超过了23则增加月份中的天数

getMinutes()

返回日期中的分钟数（0到59）

getUTCMinutes()

返回 UTC 日期中的分钟数（0到59）

setMinutes(分)

设置日期中的分钟数。传入的值超过59则增加小时数

setUTCMinutes(分)

设置 UTC 日期中的分钟数。传入的值超过59则增加小时数

getSeconds()

返回日期中的秒数（0到59）

getUTCSeconds()

返回 UTC 日期中的秒数（0到59）

setSeconds(秒)

设置日期中的秒数。传入的值超过了59会增加分钟数

setUTCSeconds(秒)

设置 UTC 日期中的秒数。传入的值超过了59会增加分钟数

getMilliseconds()

返回日期中的毫秒数

getUTCMilliseconds()

返回 UTC 日期中的毫秒数

setMilliseconds(毫秒)

设置日期中的毫秒数

setUTCMilliseconds(毫秒)

设置 UTC 日期中的毫秒数

getTimezoneOffset()

返回本地时间与 UTC 时间相差得分钟数。例如，美国东部标准时间返回300。在某地进入夏令时的情况下，这个值会有所变化。

RegExp 类型

--------------------------------------------------------------------------------

ECMAScript 通过 RegExp 类型来支持正则表达式。使用下面类似 Perl 的语法，就可以创建一个正则表达式。

var expression = / pattern / flags ;

其中的模式（pattern） 部分可以是任何简单或复杂的正则表达式，可以包含字符类、限定符、分组、向前查找以及反向引用。每个正则表达式都可带有一或多个标志（flags），用以标明正则表达式的行为。正则表达式的匹配模式支持下列3个标志。

· g：表示全局（global）模式，即模式将被应用于所有字符串，而非在发现第一个匹配项时立即停止；

· i：表示不区分大小写（case-insensitive）模式，即在确定匹配项时忽略模式于字符串的大小写；

· m：表示多行（multiline）模式，即在到达一行文本末尾时还会继续查找下一行中是否存在模式匹配的项。

因此，一个正则表达式就是一个模式与上述3个标志的组合体。不同组合产生不同结果，如下面的例子所示。

/*

* 匹配字符串中所有"at"的实例

*/

var pattern1 = /at/g;

/*

* 匹配第一个"bat"或"cat"，不区分大小写

*/

var pattern2 = /[bc]at/i;

/*

* 匹配所有以"at"结尾的3个字符的组合，不区分大小写

*/

var pattern3 = /.at/gi;

与其他语言中的正则表达式类似，模式中使用的所有元字符都必须转义。正则表达式中的元字符包括：

( [ { \ ^ $ | ) ? * + . ] }

这些元字符在正则表达式中都有一个或多种特殊用途，因此如果想要匹配字符串中包含的这些字符，就必须对它们进行转义。下面给出几个例子。

/*

* 匹配第一个"bat"或"cat"，不区分大小写

*/

var pattern1 = /[bc]at/i;

/*

* 匹配第一个"[bc]at"，不区分大小写

*/

var pattern2 = /\[bc\]at/i;

/*

* 匹配所有以"at"结尾的3个字符的组合，不区分大小写

*/

var pattern3 = /.at/gi;

/*

* 匹配所有".at"，不区分大小写

*/

var pattern4 = /\.at/gi;

在上面的例子中，pattern1匹配第一个"bat"或"cat"，不区分大小写。而想要直接匹配"[bc]at"的话，就需要像定义 pattern2一样，对其中的两个方括号进行转义。对于 pattern3来说，句点表示位于"at"之前的任意一个可以构成匹配项的字符。但如果想匹配".at"，则必须对句点本身进行转义，如 pattern4所示。

前面举的这些例子都是以字面量形式来定义的正则表达式。另一种创建正则表达式的方式是使用 RegExp 构造函数，它接收两个参数：一个是要匹配的字符串模式，另一个是可选的标志字符串。可以使用字面量定义的任何表达式，都可以使用构造函数来定义，如下面的例子所示。

/*

* 匹配第一个"bat"或"cat"，不区分大小写

*/

var pattern1 = /[bc]at/i;

/*

* 与 pattern1 相同，只不过是使用构造函数创建的

*/

var pattern2 = new RegExp("[bc]at", "i");

在此，pattern1和 pattern2是两个完全等价的正则表达式。要注意的是，传递给 RegExp 构造函数的两个参数都是字符串（不能把正则表达式字面量传递给 RegExp 构造函数）。由于 RegRxp 构造函数的模式参数是字符串，所以在某些情况下要对字符串进行双重转义。所有元字符都必须双重转义，那些已经转义过的字符也是如此，例如\n（字符\在字符串中通常被转义为\\，而在正则表达式字符串中就会变成\\\\）。下表给出了一些模式，左边是这些模式的字面量形式，右边是使用 RegExp 构造函数定义相同模式时使用的字符串。

字面量模式

等价的字符串

/\[bc]at/

"\\[bc]at"

/\.at/

"\\.at"

/name\age/

"name\\/age"

/\d.\d{1,2}/

"\\d.\\d{1,2}"

/\w\\hello\\123/

"\\w\\\\hello\\\\123"

使用正则表达式字面量和使用 RegExp 构造函数创建的正则表达式不一样。在 ECMAScript 3中，正则表达式字面量始终会共享同一个 RegExp 实例，而使用构造函数创建的每一个新 RegExp 实例都是一个新实例。来看下面的例子。

var re = null, i;

re = /cat/g;

re.test("catastrophe");

for(i = 0; i < 10; i ++){

}

re = new RegExp("cat", "g");

re.test("catastrophe");

for(i = 0; i < 10; i ++){

}

在第一个循环中，即使是循环中指定的，但实际上只为/cat/创建了一个 RegExp 实例。由于实例属性不会重置，所以在循环中再次调用 test()方法会失败。这是因为第一次调用 test()找到了"cat"，但第二次调用是从索引为3的字符开始的，所以就找不到它了。由于会测试到字符串末尾，所以下一次再调用 test()就又从头开始了。

第二个循环使用 RegExp 构造函数在每次循环中创建正则表达式。因为每次迭代都会创建一个新的 RegExp 实例，所以每次调用 test()都会返回 true。

ECMAScript 5明确规定，使用正则表达式字面量必须像直接调用 RegExp 构造函数一样，每次创建新的 RegExp 实例。IE9+、Firefox4+和 Chrome 都据此做出了修改。

RegExp 实例属性

--------------------------------------------------------------------------------

RegExp 的每个实例都具有下列属性，通过这些属性可以取得有关模式的各种信息。

· global：布尔值，表示是否设置了 g 标志。

· ignoreCase：布尔值，表示是否设置了 i 标志。

· lastIndex：整数，表示开始搜索下一个匹配项的字符位置，从0算起。

· multiline：布尔值，表示是否设置了 m 标志。

· source：正则表达式的字符串表示，按照字面量形式而非传入构造函数中的字符串模式返回。

通过这些属性可以获知一个正则表达式的各方面信息，但却没有多大用处，因为这些信息全都包含在模式生命中。例如：

var pattern1 = /\[bc\]at/i;

alert(pattern1.global); // false

alert(pattern1.ignoreCase); // true

alert(pattern1.multiline); // false

alert(pattern1.lastIndex); // 0

alert(pattern1.source); // "\[bc\]at"

var pattern2 = new RegExp("\\[bc\\]at",  "i");

alert(pattern2.global); // false

alert(pattern2.ignoreCase); // true

alert(pattern2.multiline); // false

alert(pattern2.lastIndex); // 0

alert(pattern2.source); // "\[bc\]at"

我们注意到，尽管第一个模式使用的是字面量，第二个模式使用了 RegExp 构造函数，但它们的 source 属性是相同的。可见，source 属性保存的是规范形式的字符串，即字面量形式所用的字符串。

RegExp 实例方法

--------------------------------------------------------------------------------

RegExp 对象的主要方法是 exec()，该方法是专门为捕获组而设计的。exec()接收一个参数，即要应用模式的字符串，然后返回包含第一个匹配项信息的数组；或者在没有匹配项的情况下返回 null。返回数组虽然是 Array 的实例，但包含两个额外的属性：index 和 input。其中，index 表示匹配项在字符串中的位置，而 input 表示应用正则表达式的字符串。在数组中，第一项是与整个模式匹配的字符串，其他项是与模式中的捕获组匹配的字符串（如果模式中没有捕获组，则该数组中包含一项）。请看下面的例子。

var text = "mom and dad and baby";

var pattern = /mom( and dad( and baby)?)?/gi;

var matches = pattern.exec(text);

alert(matches.index); // 0

alert(matches.input); // "mom and dad and baby"

alert(matches[0]); // "mom and dad and baby"

alert(matches[1]); // " and dad and baby"

alert(matches[2]); // " and baby"

这个例子中的模式包含两个捕获组。最内部的捕获组匹配"and baby"，而包含它的捕获组匹配"and dad"或者"and dad and baby"。当把字符串传入 exec()方法中之后，发现了一个匹配项。因为整个字符串本身与模式匹配，所以返回的数组 matchs 的 index 属性值为0。数组中的第一项是匹配的整个字符串，第二项包含于第一个捕获组匹配的内容，第三项包含于第二个捕获组匹配的内容。

对于 exec()方法而言，即使在模式中设置了全局标志（g），它每次也只会返回一个匹配项。在不设置全局标志的情况下，在同一个字符串上多次调用 exec()将始终返回第一个匹配项的信息。而在设置全局标志的情况下，每次调用 exec()则都会在字符串中继续查找新匹配项，如下面的例子所示。

var text = "cat, bat, sat, fat";

var pattern1 = /.at/;

var matches = pattern1.exec(text);

alert(matches.index); // 0

alert(matches[0]); // cat

alert(pattern1.lastIndex); // 0

matches = pattern1.exec(text);

alert(matches.index); // 0

alert(matches[0]); // cat

alert(pattern1.lastIndex); // 0

var pattern2 = /.at/g;

var matches = pattern2.exec(text);

alert(matches.index); // 0

alert(matches[0]); // cat

alert(pattern2.lastIndex); // 3

matches = pattern2.exec(text);

alert(matches.index); // 5

alert(matches[0]); // bat

alert(pattern2.lastIndex); // 8

这个例子中的第一个模式 pattern1不是全局模式，因此每次调用 exec()返回的都是第一个匹配项（"cat"）。而第二个模式 pattern2是全局模式，因此每次调用 exec()都会返回字符串中的下一个匹配项，直至搜索到字符串末尾为止。此外，还应该注意模式的 lastIndex 属性的变化情况。在全局匹配模式下，lastIndex 的值在每次调用 exec()后都会增加，而在非全局模式下则始终保持不变。

```mermaid
stateDiagram-v2
    [*] --> 初始: lastIndex = 0
    初始 --> 匹配中: exec(text) / test(text)
    匹配中 --> 找到匹配: 在 lastIndex 之后找到
    找到匹配 --> 更新游标: 全局模式(g)<br/>lastIndex = 匹配项末尾
    更新游标 --> 匹配中: 再次调用 exec()
    匹配中 --> 结束: 找不到
    结束 --> [*]: 返回 null<br/>lastIndex 重置为 0
    note right of 初始
        非全局模式（无 g）
        lastIndex 恒为 0
        每次都从头匹配
        永远返回第一个匹配项
    end note
```

图解说明：

- `lastIndex` 就是正则对象的**游标**：全局模式下每次 `exec()` 成功后把它推到匹配项末尾，下次从那里继续找。
- 没有 `g` 标志时游标不动，所以对同一字符串反复 `exec()` 永远拿到第一个匹配项——这是「为什么我的循环取不到第二个匹配」的根因。
- 找不到时返回 `null`，同时游标归零；因此 `while ((m = re.exec(s)) !== null)` 是遍历全部匹配的标准写法。
- `test()` 同样会推进 `lastIndex`（带 `g` 时），所以把同一个带 `g` 的正则反复用于 `test()` 会时真时假——复用一个正则对象做多次 `test` 时应去掉 `g` 或手动重置 `lastIndex`。

```text
exec() 返回值结构（以 /mom( and dad( and baby)?)?/gi 为例）

  text = "mom and dad and baby"

  matches = pattern.exec(text)
  ┌───────────────────────────────────────────────────────┐
  │ matches[0] = "mom and dad and baby"   ← 整个模式匹配 │
  │ matches[1] = " and dad and baby"      ← 第 1 个捕获组 │
  │ matches[2] = " and baby"              ← 第 2 个捕获组 │
  ├───────────────────────────────────────────────────────┤
  │ matches.index = 0          ← 匹配项在字符串中的起始位置 │
  │ matches.input = "mom and dad and baby"  ← 原字符串    │
  └───────────────────────────────────────────────────────┘
  它是 Array 的实例，但多了 index / input 两个属性

  没匹配到时：exec() 返回 null（不是空数组）
```

图解说明：

- 返回数组第 0 项是**整个模式**的匹配结果，第 1 项起依次对应模式里**从左到右**的捕获组（按左括号顺序编号）。
- 没写捕获组时数组只有 1 项；没匹配到时返回 `null`，直接访问 `.index` 会抛 TypeError。
- `index` 记录匹配起点、`input` 记录被搜索的原文，二者是 exec 相比 `String.match()` 额外给出的信息。
- 捕获组没参与匹配时（例如可选组 `(...)?` 未命中），对应数组项为 `undefined`。

*注意

--------------------------------------------------------------------------------

IE 的 JavaScript 实现在 lastIndex 属性上存在偏差，即使在非全局模式下，lastIndex 属性每次也会变化。

正则表达式的第二个方法是 test()，它接受一个字符串参数。在模式与该参数匹配的情况下返回 true；否则，返回 false。在只想知道目标字符串与某个模式是否匹配，但不需要知道其文本内容的情况下，使用这个方法非常方便。因此，test()方法经常被用在 if 语句中，如果下面的例子所示。

var test = "000-00-0000";

var pattern = /\d{3}-\d{2}-\d{4}/;

alert("The pattern was matches.");

if(pattern.test(text)){

}

在这个例子中，我们使用正则表达式来测试了一个数组序列。如果输入的文本与模式匹配，则显示一条消息。这种用法经常出现在验证用户输入的情况下，因为我们只想知道输入是不是有效，至于它为什么无效就无关紧要了。

RegExp 实例继承的 toLocaleString()和 toString()方法都会返回正则表达式的字面量，与创建正则表达式的方式无关。例如：

var pattern = new RegExp("\\[bc\\]at", "gi");

alert(pattern.toString()); // /\[bc\]at/gi

alert(pattern.toLocaleString); // /\[bc\]at/gi

即使上例中的模式是通过调用 RegExp 构造函数创建的，但 toLocaleString()和 toString()方法仍然会像它是字面量形式创建的一样显示其字符串表示。

*注意

--------------------------------------------------------------------------------

正则表达式的 valueOf()方法返回正则表达式本身。

RegExp构造函数属性

--------------------------------------------------------------------------------

RegExp 构造函数包含一些属性（这些属性在其他语言中被看成是静态属性）。这些属性适用于作用域中的所有正则表达式，并且基于所执行的最近一次正则表达式操作而变化。关于这些属性的另一个独特之处，就是可以通过两种方式访问它们。换句话说，这些属性分别有一个长属性名和一个短属性名（Opera 是例外，它不支持短属性名）。下表列出了 RegExp 构造函数的属性。

长属性名

短属性名

说明

input

$_

最近一次要匹配的字符串。Opera 未实现此属性

lastMatch

$&

最近一次的匹配项。Opera 为实现此属性

lastParen

$+

最近一次匹配的捕获组。Opera 未实现此属性

leftContext

$`

input 字符串中 lastMatch 之前的文本

multiline

$*

布尔值，表示是否所有表达式都使用多行模式。IE 和 Opera 为实现此属性

rightContext

$'

input 字符串中 lastMatch 之后的文本

使用这些属性可以从 exec()或 test()执行的操作中提取出更具体的信息。请看下面的例子。

var text = "this has been a short summer";

var pattern = /(.)hort/g;

/*

* 注意：Opera 不支持 input、lastMatch、lastParent 和 multiline 属性

* Internet Explorer 不支持 multiline 属性

*/

alert(RegExp.input); // this has been a short summer

alert(RegExp.leftContext); // this has been a

alert(RegExp.rightContext); // summer

alert(RegExp.lastMatch); // short

alert(RegExp.lastParen); // s

alert(RegExp.multiline); // false

if (pattern.test(text)) {

}

以上代码创建了一个模式，匹配任何一个字符后跟 hort，而且把第一个字符放在了一个捕获组中。RegExp 构造函数的各个属性返回了下列值：

· input 属性返回了原始字符串；

· leftContext 属性返回了单词 short 之前的字符串，而 rightContext 属性返回了 short 之后的字符串；

· lastMatch 属性返回最近一次与整个正则表达式匹配的字符串，即 short；

· lastParen 属性返回最近一次匹配的捕获组，即例子中的 s。

如前所述，例子使用的长属性名都可以用相应的短属性名来代替。只不过，由于这些短属性名大都不是有效的 ECMAScript 标识符，因此必须通过方括号语法来访问它们，如下所示。

var text = "this has been a shot summer";

var pattern = /(.)hort/g;

/*

* 注意：Opera 不支持 input、lastMatch、lastParen 和 multiline 属性

* internet Explorer 不支持 multiline 属性

*/

alert(RegExp.$_); // this has been a short summer

alert(RegExp["$`"]); // this has been a

alert(RegExp["$'"]); // summer

alert(RegExp["$&"]); // short

alert(RegExp["$+"]); // s

alert(RegExp["$*"]); // false

if(pattern.test(text)){

}

除了上面介绍的几个属性之外，还有多达9个用于存储捕获组的构造函数属性。访问这些属性的语法是 RegExp.$1、RegExp.$2…RegExp.$9，分别用于存储第一、第二……第九个匹配的捕获组。在调用 exec()或 test()方法时，这些属性会被自动填充。然后，我们就可以像下面这样来使用它们。

var text = "this has been a short summer";

var pattern = /(..)or(.)/g;

alert(RegExp.$1); // sh

alert(RegExp.$2); // t

if(pattern.test(text)){

}

这里创建了一个包含两个捕获组的模式，并用该模式测试了一个字符串。即使 test()方法只返回一个布尔值，但 RegExp 构造函数的属性$1和$2也会被匹配相应捕获组的字符串自动填充。

模式的局限性

--------------------------------------------------------------------------------

尽管 EMCAScript 中的正则表达式功能还是比较完备的，但仍然缺少某些语言（特别是 Perl）所支持的高级正则表达式特性。下面列出了 ECMAScript 正则表达式不支持的特性。

· 匹配字符串开始和结束的 \A 和 \Z 锚。

· 向后查找（lookbehind）

· 并集和交集类

· 原子组（atomic grouping）

· Unicode 支持（单个字符除外，如\uFFFF）

· 命名的捕获组

· s（single，单行）和 x（free-spacing，无间隔）匹配模式

· 条件匹配

· 正则表达式注释

即使存在这些限制，ECMAScript 正则表达式仍然是非常强大的，能够帮助我们完成绝大多数的模式匹配任务。

Function 类型

--------------------------------------------------------------------------------

说起来 ECMAScript 中什么最有意思，那莫过于函数了——而有意思的根源，则在于函数实际上是对象。每个函数都是 Function 类型的实例，而且都与其他引用类型一样具有属性和方法。由于函数是对象，因此函数名实际上也是一个指向函数对象的指针，不会与某个函数绑定。函数通常是使用函数声明语法定义的，如下面的例子所示。

return num1 + num2;

function sum(num1, num2) {

}

这与下面使用函数表达式定义函数的方式几乎相差无几。

return num1 + num2;

var sum = function(num1, num2) {

};

以下代码定义了变量 sum 并将其代码初始化为一个函数。function 关键字后面没有函数名。这是因为在使用函数表达式定义函数时，没有必要使用函数名——通过变量 sum 即可以引用函数。另外，还要注意函数末尾有一个分号，就像声明其他变量时一样。

最后一种定义函数的方式是使用 Function 构造函数。Function 构造函数可以接收任意数量的参数，但最后一个参数始终被看成是函数体，而前面的参数则枚举出了新函数的参数。看下面的例子：

var sum = new Function("num1", "num2", "return num1 + num2"); // 不推荐

从技术角度讲，这是一个函数表达式。但是，我们不推荐使用这种方法定义函数，因为这种语法会导致解析两次代码（第一次是解析常规 ECMAScript 代码，第二次是解析传入构造函数中的字符串），从而影响性能。不过，这种语法对于理解“函数是对象，函数名是指针”的概念倒是非常直观的。

由于函数名仅仅是指向函数的指针，因此函数名与包含对象指针的其他变量没有什么不同。换句话说，一个函数可能会有多个名字，如下面的例子所示。

return num1 + num2;

function sum (num1, num2){

}

alert(sum(10, 10)); // 20

var anotherSum = sum;

alert(anotherSum(10, 10)); //20

sum = null;

alert(anotherSum(10, 10)); // 20

以上代码首先定义了一个名为 sum()的函数，用于求两个值的和。然后，又声明了变量 anotherSum，并将其设置为与 sum 相等（将 sum 的值赋给 anotherSum）。注意，使用不带圆括号的函数名是访问函数指针，而非调用函数。此时，anotherSum 和 sum 就指向了同一个函数，因此 anotherSum()也可以被调用并返回结果。即使将 sum 设置为 null，让它与函数“断绝关系”，但仍然可以正常调用 anotherSum()。

```text
函数是对象，函数名只是指向它的指针

  堆上的函数对象（只有一份）
        ┌───────────────────────────────┐
        │  function(num1, num2){       │
        │      return num1 + num2;     │
        │  }                            │
        └───────────────────────────────┘
              ▲                ▲
              │                │
   变量 sum ──┘                └── 变量 anotherSum

  赋值        var anotherSum = sum;      → 复制指针，不复制函数体
  置空        sum = null;                → 只是拆掉 sum 这根线
  调用        anotherSum(10,10)          → 仍然 20（对象还活着）

  推论 1：同一个函数可以有多个名字（多个指针指向同一对象）
  推论 2：没有函数重载 —— 同名定义只是让指针改指向新对象
  推论 3：sum !== anotherSum 的比较比的是地址；带括号 sum() 才是调用
```

图解说明：

- **不带括号**的函数名是「取指针」，**带括号**才是「调用」；`var f = sum` 拷的是指针，`sum()` 才是执行。
- 因为函数名只是变量，所以重新赋值会「解绑」——这就是 JS 没有传统重载的根本原因。
- 函数对象在堆上独立存在，只有当**没有任何引用指向它**时才会被垃圾回收；`sum = null` 不会销毁函数，因为 `anotherSum` 还指着它。
- 由此还能推出：把函数作为参数/返回值传递时，传的也是这个指针，函数因此是「一等公民」。

没有重载（深入理解）

--------------------------------------------------------------------------------

将函数名想象为指针，也有助于理解为什么 ECMAScript 中没有函数重载的概念。看下面例子：

return num + 100;

function addSomeNumber(num){

}

return num + 200;

function addSomeNumber(num){

}

var result = addSomeNumber(100); // 300

显然，这个例子中声明了两个同名函数，而结果则是后面的函数覆盖了前面的函数。以上代码实际上与下面的代码没有什么区别。

return num + 100;

var addSomeNumber = function(num){

};

return num + 200;

addSomeNumber = function(num){

};

var result = addSomeNumber(100); // 300

通过观察重写之后的代码，很容易看清楚到底是怎么回事儿——在创建第二个函数时，实际上覆盖了引用第一个函数的变量 addSomeNumber。

函数声明与函数表达式

--------------------------------------------------------------------------------

实际上，解析器在向执行环境加载数据时，对函数声明和函数表达式并非一视同仁。解析器会率先读取函数声明，并使其在执行任何代码之前可用（可以访问）；至于函数表达式，则必须等到解析器执行到它所在的代码行，才会真正被解释执行。请看下面的例子：

alert(sum(10, 10));

return num1 + num2;

function sum(num1, num2){

}

以上代码完全可以正常运行。因为在代码开始执行之前，解析器已经通过一个名为函数声明提升（function declaraction hoisting）的过程，读取并将函数声明添加到执行环境中。对代码求值时，JavaScript 引擎也能把函数声明提升到顶部。如果像下面例子所示的，把上面的函数声明改为等价的函数表达式，就会在执行期间导致错误。

alert(sum(10, 10));

return num1 + num2;

var sum = function(num1, num2){

};

以上代码之所以会在运行期间产生错误，原因在于函数位于一个初始化语句中，而不是一个函数声明。换句话说，在执行到函数所在语句之前，变量 sum 中不会保存有对函数的引用；而且，由于第一行代码就会导致“unexpected identifier”（意外标识符）错误，实际上也不会执行到下一行。

除了什么时候可以通过变量访问函数这一点区别之外，函数声明与函数表达式的语法其实是等价的。

```mermaid
flowchart TD
    A[引擎进入作用域] --> B[第一步：收集声明<br/>函数声明 + var 变量声明]
    B --> C[函数声明<br/>连同函数体一起提升<br/>在执行前就可用]
    B --> D[var 变量声明<br/>只提升「名字」<br/>值是 undefined]
    C --> E[第二步：逐行执行代码]
    D --> E
    E --> F{读到函数表达式赋值?}
    F -->|是| G[此刻才创建函数对象<br/>并赋给变量]
    F -->|否| H[继续往下执行]
    G --> I[此后才能通过变量调用]
    I --> H
```

图解说明：

- 提升分两种：**函数声明**整体（含函数体）被提升，执行前就能调用；**var 变量**只提升名字，值仍是 `undefined`。
- 所以 `alert(sum(10,10))` 放在函数声明**之前**能跑通，换成 `var sum = function(){}` 就会报「sum is not a function」。
- 这也解释了「先调用后定义」只在**函数声明**上成立；函数表达式必须等执行到那一行才真正赋值。
- 实践建议：函数统一用声明式（或统一用 `const` + 箭头函数），别在块内混用，否则不同引擎对块级函数声明的处理历史上并不一致。

```text
提升的两种「时态」对比

  函数声明（整块提升）
      1  alert(sum(10,10));        ← 执行到这里时 sum 已经是函数
      2  function sum(a, b){ ... }

      执行顺序实际是：
          function sum(a,b){...}   ← 先被搬到顶部
          alert(sum(10,10));       ← 正常输出 20

  函数表达式（只提升 var 名字）
      1  alert(sum(10,10));        ← 执行到这里时 sum === undefined
      2  var sum = function(a,b){ ... };

      执行顺序实际是：
          var sum;                 ← 只提升声明，值为 undefined
          alert(sum(10,10));       ← TypeError: sum is not a function
          sum = function(a,b){...};
```

图解说明：

- 关键区别在于「**提升的是声明还是整个赋值**」：函数声明连体一起搬，函数表达式只搬变量名。
- 变量提升后值是 `undefined`，调用它得到的是 TypeError 而不是 ReferenceError——这个报错类型能帮你快速判断是不是踩了提升坑。
- 同理，`var x = 1` 之前访问 `x` 得到 `undefined`；而 `let`/`const` 声明前访问会直接抛错（暂时性死区）。

*注意

--------------------------------------------------------------------------------

也可以同时使用函数声明和函数表达式，例如 var sum = function sum(){}。不过，这种语法在 Safari 中会导致错误。

作为值的函数

--------------------------------------------------------------------------------

因为 ECMAScript 中的函数名本身就是变量，所以函数也可以作为值来使用。也就是说，不仅可以像传递参数一样把以合函数传递给另一个函数，而且可以将一个函数作为另一个函数的结果返回。来看一看下面的函数：

return someFunction(someArgument);

function callSomeFunction(someFunction, someArgument){

}

这个函数接受两个参数。第一个参数应该是一个函数，第二个参数应该是要传递给该函数的一个值。然后，就可以像下面的例子一样传递给函数了。

return num + 10;

function add10(num){

}

var result1 = callSomeFcuntion(add10, 10);

alert(result1); // 20

return "Hello, " + name;

function getGreeting(name){

}

var result2 = callSomeFunction(getGreeting, "Nicholas");

alert(result2); // "Hello, Nicholas"

这里的 callSomeFunction()函数是通用的，即无论第一个参数中传递进来的是什么函数，它都会返回执行第一个参数后的结果。要访问函数的指针而不执行函数的话，必须去掉函数名后面的那对圆括号。因此上面例子中传递给 callSomeFunction()的是 add10 和 getGreeting，而不是执行它们之后的结果。

当然，可以从一个函数中返回另一个函数，而且这也是极为有用的一种技术。例如，假设有一个对象数组，我们想要根据某个对象属性对数组进行排序。而传递给数组 sort()方法的比较函数要接收两个参数，即要比较的值。可是，我们需要一种方式来指明按照哪个属性来排序。要解决这个问题，可以定义一个函数，它接收一个属性名，然后根据这个属性名来创建一个比较函数，下面就是这个函数的定义：

var value1 = object1[propertyName];

var value2 = object2[propertyName];

return -1;

if (value1 < value2) {

return 1;

} else if (value1 > value2) {

return 0;

} else {

}

return function(object1, object2){

};

function createComparisonFunction(propertyName){

}

这个函数定义看起来有点复杂，但实际上无非就是在一个函数中嵌套了另一个函数，而且内部函数前面加了一个 return 操作符。在内部函数接收到 propertyName 参数后，它会使用方括号表示法来取得给定属性的值。取得了想要的属性值之后，定义比较函数就非常简单了。上面这个函数可以像在下面例子中这样使用：

var data = [{name: "Zachary", age: 28}, {name: "Nicholas", age: 29}];

data.sort(createComparisonFunction("name"));

alert(data[0].name); // Nicholas

data.sort(createComparisonFunction("age"));

alert(data[0].name); // Zachary

这里，我们创建了一个包含两个对象的数组 data。其中，每个对象都包含一个 name 属性和一个 age 属性。在默认情况下，sort()方法会调用每个对象的 toString()方法以确定它们的次序；但得到的结果往往并不符合人类的思维习惯。因此，我们调用 createComparisonFunction("name")方法创建了一个比较函数，以便按照每个对象的 name 属性值进行排序。而结果排在前面的第一项是 name 为"Nicholas"，age 是29的对象。然后，我们又使用了 createComparisonFunction("age")返回的比较函数，这次是按照对象的 age 属性排序。得到的结果是 name 值为"Zachary"，age 值是28的对象排在了第一位。

函数内部属性

--------------------------------------------------------------------------------

在函数内部，有两个特殊的对象：arguments 和 this。其中，arguments 是一类数组对象，包含着传入函数中的所有参数。虽然 arguments 的主要用途是保存函数参数，但这个对象还有一个名叫 callee 的属性，该属性是一个指针，指向拥有这个 arguments 对象的函数。请看下面这个阶乘函数：

return 1;

if(num <= 1){

return num * factorial(num - 1);

}else{

}

function factorial(num){

}

定义阶乘函数一般都要用到递归算法；如上面的代码所示，在函数有名字，而且名字以后也不会变得情况下，这样定义没有问题。但问题是这个函数的执行与函数名 factorial 紧紧耦合在了一起。为了消除这种紧密耦合的现象，可以像下面这样使用 arguments.callee：

return 1;

if(num <= 1){

return num * arguments.callee(num - 1);

}else{

}

function factorial(num){

}

在这个重写后的 factorical()函数的函数体内，没有再引用函数名 factorial。这样，无论引用函数时使用的是什么名字，都可以保证正常完成递归调用。例如：

var trueFactorial = factorial；

return 0;

factorial = function(){

};

alert(trueFactorial(5)); // 120

alert(factorial(5)); // 0

在此，变量 trueFactorial 获得了 factorial 的值，实际上是在另一个位置上保存了一个函数的指针。然后，我们又将一个简单地返回0的函数赋值给 factorial 变量。如果像原来的 factorial()那样不使用 arguments.callee，调用 trueFactorial()就会返回0。可是，在解除了函数体内的代码与函数名的耦合状态之后，trueFactorial()仍然能够正常地计算阶乘；至于 factorial()，它现在只是一个返回0的函数。

函数内部的另一个特殊对对象是 this，其行为与 Java 和 C#中的 this 大致类似。换句话说，this 引用的是函数据以执行的环境对象——或者也可以说是 this 值（当在网页的全局作用域中调用函数时，this 对象引用的就是 window）。来看下面的例子：

window.color = "red";

var o = {color: "blue"};

alert(this.color);

function sayColor(){

}

sayColor(); // "red"

o.sayColor = sayColor;

o.sayColor();

上面这个函数 sayColor()是在全局作用域中定义的，它引用了 this 对象。由于在调用函数之前，this 的值并不确定，因此 this 可能会在代码执行过程中引用不同的对象。当在全局作用域中调用 sayColor() 时，this 引用的是全局对象 window；换句话说，对 this.color 求值会转换成对 window.color 求值，于是结果就返回了 "red"。而当把这个函数赋给对象 o 并调用 o.sayColor()时，this 引用的是对象 o，因此对 this.color 求值会转换成对 o.color 求值，结果就返回了"blue"。

*注意

--------------------------------------------------------------------------------

请大家一定要牢记，函数的名字仅仅是一个包含指针的变量而已。因此，即使是在不同的环境中执行，全局的 sayColor()函数与 o.sayColor()指向的仍然是同一个函数。

ECMAScript 5 也规范了另一个函数对象的属性：caller。除了 Opera 的早期版本不支持，其他浏览器都支持这个 ECMAScript3并没有定义的属性。这个属性中保存着调用当前函数的函数的引用，如果是在全局作用域中调用当前函数，它的值为 null。例如：

inner();

function outer(){

}

alert(inner.caller);

function inner(){

}

outer();

以上代码会导致警告框中显示 outer()函数的源代码。因为 outer()调用了 inter()，所以 inner.caller 就指向 outer()。为了实现更松散的耦合，也可以通过 arguments.callee.caller 来访问相同的信息。

inner();

function outer(){

}

alert(arguments.callee.caller);

function inner(){

}

outer();

IE、Firefox、Chrome 和 Safari 的所有版本以及 Opera9.6都支持 caller 属性。

当函数在严格模式下运行时，访问 arguments.callee 会导致错误。ECMAScript5还定义了 arguments.caller 属性，但在严格模式下访问也会导致错误，而在非严格模式下这个属性始终是 undefined。定义这个属性是为了分清 arguments.caller 和函数的 caller 属性。以上变化都是为了加强这门语言的安全性，这样第三方代码就不能在相同的环境里窥视其他代码了。

严格模式还有一个限制：不能为函数的 caller 属性赋值，否则会导致错误。

函数属性和方法

--------------------------------------------------------------------------------

前面曾经提到过，ECMAScript 中的函数是对象，因此函数也有属性和方法。每个函数都包含两个属性：length 和 prototype。其中，length 属性表示函数希望接收的命名参数的个数，如下面的例子所示。

alert(name);

function sayName(name){

}

return num1 + num2;

function sum(num1, num2){

}

alert("hi");

function sayHi(){

}

alert(sayName.length); // 1

alert(sum.length); // 2

alert(sayHi.length); // 0

以上代码定义了3个函数，但每个函数接收的命名参数个数不同。首先，sayName()函数定义了一个参数，因此其 length 属性的值为1。类似地，sum()函数定义了两个参数，结果其 length 属性中保存的值为2。而 sayHi()没有命名参数，所以其 length 值为0。

在 ECMAScript 核心所定义的全部属性中，最耐人寻味的就要数 prototype 属性了。对于 ECMAScript 中的引用类型而言，prototype 是保存它们所有实例方法的真正所在。换句话说，诸如 toString() 和 valueOf()等方法实际上都保存在 prototype 名下，只不过是通过各自对象的实例访问罢了。在创建自定义引用类型以及实例继承时，prototype 属性的作用是极为重要的。在 ECMAScript5中，prototype 属性是不可以枚举的，因此使用 for-in 无法发现。

每个函数都包含两个非继承而来的方法：apply()和 call()。这两个方法的用途都是在特定的作用域中调用函数，实际上等于设置函数体内 this 对象的值。首先，apply()方法接收两个参数：一个是在其中运行函数的作用域，另一个是参数数组。其中，第二个参数可以是 Array 的实例，也可以是 arguments 对象。例如：

return num1 + num2;

function sum(num1, num2){

}

return sum.apply(this, arguments); // 传入 arguments 对象

function callSum1(num1, num2){

}

return sum.apply(this, [num1, num2]); // 传入数组

function callSum2(num1, num2){

}

alert(callSum1(10, 10)); // 20

alert(callSum2(10, 10)); // 20

在上面这个例子中，callSum1()在执行 sum()函数时传入了 this 作为 this 值（因为是全局作用域中调用的，所以传入的就是 window 对象）和 arguments 对象。而 callSum2 同样也调用了 sum()函数，但它传入的则是 this 和一个参数数组。这两个函数都会正常执行并返回正确的结果。

*注意

--------------------------------------------------------------------------------

在严格模式下，未指定环境对象而调用函数，则 this 值不会转型为 window。除非明确把函数添加到某个对象或者调用 apply()或 call()，否则 this 值将是 undefined。

call()方法与 apply()方法的作用相同，它们的区别仅在于接收参数的方式不同。对于 call()方法而言，第一个参数是 this 值没有变化，变化的是其余参数都直接传递给函数。换句话说，在使用 call()方法时，传递给函数的参数必须逐个列举出来，如下面的例子所示：

return num1 + num2;

function sum(num1, num2){

}

return sum.call(this, num1 ,num2);

function callSum(num1, num2){

}

alert(callSum(10, 10)); // 20

在使用 call()方法的情况下，callSum()必须明确地传入每一个参数。结果与使用 apply()没有什么不同。至于是使用 apply()还是 call()，完全取决于采用哪种给函数传递参数的方式最方便。如果打算直接传入 arguments 对象，或者包含函数中先接收到的也是一个数组，那么使用 apply()肯定更方便；否则，选择 call()可能更合适。（在不给函数传递参数的情况下，使用哪个方法都无所谓）。

事实上，传递参数并非 apply()和 call(0真正的用武之地；它们真正强大的地方是能够扩充函数赖以运行的作用域。下面来看一个例子：

window.color = "red";

var o = {color: "blue"};

alert(this.color);

function sayColor(){

}

sayColor(); // red

sayColor.call(this); // red

sayColor.call(window); // red

sayColor.call(o); // blue

这个例子是 this 对象的实例基础上修改而成的。这一次，sayColor()也是作为全局函数定义的，而且当在全局作用域中调用它时，它确实会显示"red"——因为对 this.color 的求值会转换成对 window.color 的求值。而 sayColor.call(this) 和 sayColor.call(window)，则是两种显式地在全局作用域中调用函数的方式，结果当然都会显示"red"。但是，当运行 sayColor.call(o)时，函数的执行环境就不一样了，因为此时函数体内的 this 对象指向了 o，于是结果显示的是"blue"。

使用 call()（或 apply()）来扩充作用域的最大坏处，就是对象不需要与方法有任何耦合关系。在前面例子的第一个版本中，我们是先将 sayColor()函数放到了对象 o 中，然后再通过 o 来调用它的；而在这里重写的例子中，就不需要先前那个多余的步骤了。

ECMAScript5还定义了一个方法：bind()。这个方法会创建一个函数的实例，其 this 值会被绑定到传给 bind()函数的值。例如：

window.color = "red";

var o = {color: "blue"};

alert(this.color);

function sayColor(){

}

var objectSayColor = sayColor.bind(o);

objectSayColor(); // blue

在这里，sayColor()调用 bind()并传入对象 o，创建了 objectSayColor()函数。object-SayColor()函数的 this 值等于 o，因此即使是在全局作用域中调用这个函数，也会看到"blue"。

支持 bind()方法的浏览器有 IE9+、Firefox4+、Safari5.1+、Opera12+和 Chrome。

每个函数继承的 toLocaleString()和 toString()方法始终都返回函数的代码。返回代码的格式则因浏览器而异——有的返回的代码与源代码种的函数代码一样，而有的则返回函数代码的内部表示，即由解析器删除了注释并对某些代码作了改动后的代码。由于存在这些差异，我们无法根据这两个方法返回的结果实现任何重要功能；不过，这些信息在调试代码时倒是很有用。另外一个继承的 valueOf()方法同样也只返回函数代码。

基本包装类型

--------------------------------------------------------------------------------

为了便于操作基本类型值，ECMAScript 还提供了3个特殊的引用类型：Boolean、Number 和 String。这些类型与其他引用类型相似，但同时也具有各自的基本类型相应的特殊行为。实际上，每当读取一个基本类型值的时候，后台就会创建一个对应的基本包装类型的对象，从而我们能够调用一些方法来操作这些数据。来看下面的例子：

var s1 = "some text";

var s2 = s1.substring(2);

这个例子中的变量 s1包含了一个字符串，字符串当然是基本类型值。而下一行调用了 s1的substring()方法，并将返回的结果保存在了 s2中。我们直到，基本类型值不是对象，因而 从逻辑上讲它们不应该有方法（尽管如我们所愿，它们确实有方法）。其实，为了让我们实现这种直观的操作，后台已经自动完成了一系列的处理。当第二行代码访问 s1时，访问过程处于一种读取模式，也就是要从内存中读取这个字符串的值。而在读取模式中访问字符串时，后台都会自动完成下列处理。

（1）创建 String 类型的一个实例；

（2）在实例上调用指定的方法；

（3）销毁这个实例。

可以将以上三个步骤想象成是执行了下列 ECMAScript 代码。

var s1 = new String("some text");

var s2 = s1.substring(2);

s1 = null;

经过此番处理，基本的字符串值就变得跟对象一样了。而且，上面这三个步骤也分别适用于 Boolean 和 Number 类型对应的布尔值和数字值。

```mermaid
sequenceDiagram
    participant C as 代码
    participant E as 引擎（后台）
    participant S as String 包装对象
    C->>E: var s1 = "some text" （基本值）
    Note over C,E: 下一行进入「读取模式」
    C->>E: s1.substring(2)
    E->>S: ① new String("some text")
    S-->>E: ② 调用 substring(2) → "me text"
    E->>S: ③ 销毁这个包装对象
    E-->>C: 返回 "me text" 赋给 s2
    Note over E,S: 包装对象只活一行代码的时间<br/>所以给基本值加属性是加不上的
```

图解说明：

- 所谓「基本类型也有方法」，其实是引擎在**读取模式**下偷偷做了 `new String()` → 调用方法 → 销毁对象三步。
- 包装对象的生命周期只有**一行代码**：因此 `s1.color = "red"` 挂的属性在下一行就已经随对象一起消失，再读是 `undefined`。
- 用 `typeof` 能区分二者：基本值是 `"string"`，`new String("x")` 是 `"object"`；`new String("x") === "x"` 也是 `false`。
- 也正因为包装对象是「真对象」，它在布尔表达式里恒为真——`new Boolean(false) && true` 得到 `true`，这是最经典的坑。

```text
三步生命周期 · 对照两种写法

  隐式（自动包装，几乎无感）
      var s1 = "some text";
      s1.color = "red";       ← ② 在临时对象上挂属性
      alert(s1.color);        ← ③ 临时对象已销毁，新对象没有 color
      → undefined

  显式（new 出来，永久存活）
      var s1 = new String("some text");
      s1.color = "red";
      alert(s1.color);        ← 同一个对象还在
      → "red"

  区分它们的两个探针
      typeof "abc"            → "string"    （基本类型）
      typeof new String("abc")→ "object"    （引用类型）
      "abc" === new String("abc") → false   （类型不同，全等失败）
```

图解说明：

- 想给字符串挂属性必须显式 `new String()`，但这样得到的就**不再是基本类型**了，比较、拼接、`typeof` 行为全变，通常得不偿失。
- `new Number(value)`（构造函数）与 `Number(value)`（转型函数）写法只差一个 `new`，结果却一个是对象一个是基本值。
- 判定「是不是基本类型」永远用 `typeof`，判定「是不是某个类的实例」用 `instanceof`，两者不要混用。
- 包装类型真正的价值不是「让基本值存属性」，而是提供了 `substring`、`toFixed` 这类操作方法。

引用类型与基本包装类型的主要区别就是对象的生存期。使用 new 操作符创建的引用类型的实例，在执行流离开当前作用域之前都一直保存在内存中。而自动创建的包装类型的对象，则只存在于一行代码的执行瞬间，然后立即被销毁。这意味着我们不能在运行时为基本类型值添加属性和方法。来看下面的例子：

var s1 = "some text";

s1.color = "red";

alert(s1.color); // undefined

在此，第二行代码视图为字符串 s1添加一个 color 属性。但是，当第三个代码再次访问 s1时，其 color 属性不见了。问题的原因就是第二行创建的 String 对象在执行第三行代码时已经被销毁了。第三行代码又创建自己的 String 对象，而该对象没有 color 属性。

当然，可以显示地调用 Boolean、Number 和 String 来创建基本包装类型的对象。不过，应该在绝对必要的情况下再这样做，因为这种做法很容易让人分不清自己是处理基本类型还是引用类型的值。对于基本包装类型的实例用 typeof 会返回"object"，而且所有基本包装类型的对象都会被转换为布尔值 true。

Object 构造函数也会像工厂方法一样，根据传入值的类型返回相应基本包装类型的实例。例如：

var obj = new Object("some text");

alert(obj instanceof String); // true

把字符串传给 Object 构造函数，就会创建 String 的实例；而传入数值参数会得到 Number 的实例，传入布尔值参数就会得到 Boolean 的实例。

要注意的是，使用 new 调用基本包装类型的构造函数，与直接调用同名的转型函数是不一样的。例如：

var value = "25";

var number = Number(value); // 转型函数

alert(typeof number); // "number"

var obj = new Number(value); // 构造函数

alert(typeof obj); // "object"

在这个例子中，变量 number 中保存的是基本类型的值25，而变量 obj 中保存的是 Number 的实例。

尽管我们不建议显示地创建基本包装类型的对象，但它们操作基本类型值的能力还是相当重要的。而每个基本包装类型都提供了操作相应值的便捷方法。

Boolean 类型

--------------------------------------------------------------------------------

Boolean 类型是布尔值对应的引用类型。要创建 Boolean 对象，可以像下面这样调用 Boolean 构造函数并传入 true 或 false 值。

var booleanObject = new Boolean(true);

Boolean 类型的实例重写了 valueOf()方法，返回基本类型值 true 或 false；重写了 toString()方法，返回字符串"true"和"false"。可是，Boolean 对象在 ECMAScript 中的用处不大，因为它经常会造成人们的误解。其中最常见的问题就是在布尔表达式中使用 Boolean 对象，例如：

var falseObject = new Boolean(false);

var result = falseObject && true;

alert(result); // true

var falseValue = false;

result = falseValue && true;

alert(result); // false

在这个例子中，我们使用 false 值创建了一个 Boolean 对象。然后，将这个对象与基本类型值 true 构成了逻辑与表达式。在布尔值运算中，false && true 等于 false。可是，示例中的这行代码是对 falseObject 而不是对它的值（false）进行求值。布尔表达式中的所有对象都会被转换为 true，因此 falseObject 对象在布尔表达式中代表的是 true。结果，true && true 当然就等于 true 了。

基本类型与引用类型的布尔值还有两个区别。首先，typeof 操作符对基本类型返回"boolean"，而对引用类型返回"object"。其次，由于 Boolean 对象是 Boolean 类型的示例，所以使用 instanceof 操作符测试 Boolean 对象会返回 true，而测试基本类型的布尔值则返回 false。例如：

alert(typeof falseObject); // object

alert(typeof falseValue); // boolean

alert(falseObject instanceof Boolean); // true

alert(falseValue instanceof Boolean); // false

理解基本类型的布尔值与 Boolean 对象之间的区别非常重要——当然，我们的建议是永远不要使用 Boolean 对象。

Number 类型

--------------------------------------------------------------------------------

Number 是与数字值对应的引用类型。要创建 Number 对象，可以在调用 Number 构造函数时向其中传递相应的数值。下面是一个例子：

var numberObject = new Number(10);

与 Boolean 类型一样，Number 类型也重写了 valueOf()、toLocaleString()和 toString()方法。重写后的 valueOf()方法返回对象表示的基本类型的数值，另外两个方法则返回字符串形式的数值。可以为 toString()方法传递一个表示基数的参数，告诉它返回几进制数值的字符串形式，如下面的例子所示：

var num = 10;

alert(num.toString()); // "10"

alert(num.toString(2)); // "1010"

alert(num.toString(8)); // "12"

alert(num.toString(10)); // "10"

alert(num.toString(16)); // "a"

除了继承的方法之外，Number 类型还提供了一些用于将数值格式化为字符串的方法。

其中，toFixed()方法会按照指定的小数位返回数值的字符串表示，例如：

var num = 10;

alert(num.toFixed(2)); // "10.00"

这里给 toFixed()方法传入了数值2，意思是显示几位效数。于是，这个方法返回了"10.00"，即以0填补了必要的小数位。如果数值本身包含的效数位比指定的还多，那么接近指定的最大小数位的值就会舍入，如下面的例子所示：

var num = 10.005;

alert(num.toFixed(2)); // "10.01"

能够自动舍入的特性，使得 toFixed()方法很适合处理货币值。但需要注意的是，不同浏览器给这个方法设定的舍入规则可能会有所不同。在给 toFixed()传入0的情况下，IE8及之前版本不能正确舍入范围在{(-0.94, -0.5],[0.5,0.94)}之间的值。对于这个范围内的值，IE会返回0，而不是-1或1；其他浏览器都能返回正确的值。IE9修复了这个问题。

*注意

--------------------------------------------------------------------------------

toFixed()方法可以表示带有0到20个小数位的数值。但这只是标准实现的范围，有些浏览器也可能支持更多位数。

另外可用于格式化数值的方法是 toExponential()，该方法返回以指数表示法（也称 e 表示法）表示的数值的字符串形式。与 toFixed()一样，toExponential()也接受一个参数，而且该参数同样也是指定输出结果中的小数位数。看下面的例子：

var num = 10;

alert(num.toExponential(1)); // "1.0e+1"

以上代码输出了"1.0e+1"；不过，这么小的数值一般不必使用 e 表示法。如果你想得到表示某个数值的最合适的格式，就应该使用 toPrecision()方法。

对于一个数值来说，toPrecision()方法可能会返回固定大小（fixed）格式，也可能返回指数（exponential）格式；具体规则是哪种格式最合适。这个方法接收一个参数，即表示数值的所有数字的位数（不包括指数部分）。请看下面例子：

var num = 99;

alert(num.toPrecision(1)); // "1e+2"

alert(num.toPrecision(2)); // "99"

alert(num.toPrecision(3)); // "99.0"

以上代码首先完成的任务是以一位数来表示99，结果是"1e+2"，即100。因为一位数无法准确地表示99，因此 toPrecision()就将它向上舍入为100，这样就可以使用一位数来表示它了。而接下来的用两位数表示99，当然还是"99"。最后，在想以三位数表示99时，toPrecision()方法返回了"99.0"。实际上，toPrecision()会根据要处理的数值决定到底调用 toFixed()还是调用 toExponential()。而这三个方法都可以通过向上或向下舍入，做到以最准确的形式来表示带有正确小数位的值。

*注意

--------------------------------------------------------------------------------

toPrecision()方法可以表现1到21为效数。某些浏览器支持的范围更大，但这是典型实现的范围。

与 Boolean 对象类似，Number 对象也以后台方式为数值提供了重要的功能。但于此同时，我们仍然不建议直接实例化 Number 类型，而原因与显示创建 Boolean 对象一样。具体来说，就是在使用 typeof 和 instanceof 操作符测试基本类型数值与引用类型数值时，得到的结果完全不同，如下面的例子所示：

var numberObject = new Number(10);

var numberValue = 10;

alert(typeof numberObject); // "object"

alert(typeof numberValue); // "number"

alert(numberObject instanceof Number); // true

alert(numberValue instanceof Number); // false

在使用 typeof 操作符测试基本类型数值时，始终会返回"number"，而在测试 Number 对象时，则会返回"object"。类似地，Number 对象是 Number 类型的实例，而基本类型的数值则不是。

String 类型

--------------------------------------------------------------------------------

String 类型是字符串的对象包装类型，可以像下面这样使用 String 构造函数来创建。

var stringObject = new String("hello world");

String 对象的方法也可以在所有基本的字符串值中访问到。其中，继承的 valueOf()、toLocaleString()和 toString()方法，都返回对象所表示的基本字符串值。

String 类型的每个实例都有一个 length 属性，表示字符串中包含多个字符。来看下面的例子：

var stringValue = "hello world";

alert(stringValue.length); // "11"

这个例子输出了字符串"hello world"中的字符数量，即"11"。应该注意的是，即使字符串中包含双字节字符（不是占一个字节的 ASCII 字符），每个字符串也仍然算一个字符。

String 类型提供了很多方法，用于辅助完成对 ECMAScript 中字符串的解析和操作。

```mermaid
flowchart LR
    A[String 方法] --> B[按位置取字符]
    A --> C[拼接/截取]
    A --> D[查找]
    A --> E[大小写/去空白]
    A --> F[模式匹配]
    A --> G[编码转换]
    B --> B1[charAt / charCodeAt / codePointAt]
    B --> B2["下标访问 s[i]（越界得到 undefined）"]
    C --> C1[concat]
    C --> C2["slice / substring / substr"]
    C --> C3[repeat / padStart / padEnd]
    D --> D1[indexOf / lastIndexOf]
    D --> D2[includes / startsWith / endsWith]
    E --> E1[toUpperCase / toLowerCase]
    E --> E2[trim / trimStart / trimEnd]
    F --> F1[match / search]
    F --> F2[replace / replaceAll]
    F --> F3[split]
    G --> G1[fromCharCode / codePointAt]
    G --> G2[localeCompare]
```

图解说明：

- 所有字符串方法都返回**新字符串或新值**——字符串是**不可变**的，任何「修改」本质都是重新生成。
- 截取三兄弟的区别要记牢：`slice` 支持负数、`substring` 会把负数当 0 并自动交换大小顺序、`substr` 的第二个参数是**个数**而不是结束位置。
- `split` 与数组的 `join` 互为逆操作，是「字符串 ↔ 数组」转换的常用搭档。
- `replace` 只替换第一个匹配（除非正则带 `g`），要全局替换需用 `replaceAll` 或带 `g` 的正则。

```text
字符串不可变 —— 所谓「改」都是新建

  var s = "hello";
  s[0] = "H";          ← 无效，静默失败（非严格模式不报错）
  s.toUpperCase();     ← 返回新串 "HELLO"，s 本身仍是 "hello"

  ┌───────────┐                      ┌───────────┐
  │ s: "hello"│  toUpperCase()       │ "HELLO"   │  ← 新对象
  └───────────┘  ──────────────►     └───────────┘
        │                                 ▲
        └──── s 依然指向 "hello"，没有变 ─┘（返回值必须接住才有意义）

  var t = s + " world";   ← 拼接也是新建，不是往原串尾巴上加
```

图解说明：

- 字符串不可变意味着**没有任何方法能原地修改它**，忘记接收返回值是「改了等于没改」的头号原因。
- 下标赋值 `s[0] = 'H'` 不会抛错也不会生效，因为字符串不是可写属性集合。
- 频繁拼接（如循环里 `s += x`）会不断产生中间字符串；现代引擎一般有优化，但大量拼接仍建议用数组 `push` + `join`。

1.字符方法

--------------------------------------------------------------------------------

两个用于访问字符串中特定字符额方法是：charAt()和 charCodeAt()。这两个方法都接收一个参数，即基于0的字符位置。其中，charAt()方法以单字符串的形式返回给定位置的那个字符（ECMAScript 中没有字符类型）。例如：

var stringValue = "hello world";

alert(stringValue.charAt(1)); // "e"

字符串"hello world"位置1处的字符是"e"，因此调用 charAt(1)就返回了"e"。如果你想得到的不是字符串而是字符编码，那么就要像下面这样使用 charCodeAt()了。

var stringValue = "hello world";

alert(stringValue.charCodeAt(1)); // 输出"101"

这个例子输出的是"101"，也就是小写字母"e"的字符编码。

ECMAScript5还定义了一个访问个别字符串的方法。在支持此方法的浏览器中，可以使用方括号加数字索引来访问字符串中的特定字符，如下面的例子所示：

var stringValue = "hello world";

alert(stringValue[1]); // "e"

使用方括号表示访问个别字符的语法得到了 IE8及 Firefox、Safari、Chrome 和 Opera 所有版本的支持。如果是在 IE7及更早版本中使用这种语法，会返回 undefined 值（尽管根本不是特殊的 undefined 值）。

2.字符串操作方法

--------------------------------------------------------------------------------

下面介绍于操作字符串有关的几个方法。第一个就是 concat()，用于将一或多个字符串拼接起来，返回拼接得到的新字符串。先来看一个例子：

var stringValue = "hello";

var result = stringValue.concat("world");

alert(result); // "hello world"

alert(stringValue); // "hello"

在这个例子中，通过 stringValue 调用 concat()方法返回的结果是"hello world"——但 stringValue 的值则保持不变。实际上，concat()方法可以接受任意多个参数，也就是说可以通过它拼接任意多个字符串。再看一个例子：

var stringValue = "hello";

var result = stringValue.concat("world", "!");

alert(result); // "hello world!"

alert(stringValue); // "hello"

这个例子将"world"和"!"拼接到了"hello"的末尾。虽然 concat()是专门用来拼接字符串的方法，但实践中使用更多的还是加号操作符（+）。而且，使用加号操作符在大多数情况下都比使用 concat()方法要简便易行（特别是在拼接多个字符串的情况下）。

ECMAScript 还提供了三个基于字符串创建新字符串的方法：slice()、substr()和 substring()。这三个方法都会返回被操作字符串的一个子字符串，而且也都能接受一或两个参数。第一个参数指定字符串的开始位置，第二个参数（在指定的情况下）表示字符串到哪里结束。具体来说，slice()和 substring()的第二个参数指定的是子字符串最后一个字符后面的位置。而 substr()的第二个参数指定的则是返回的字符个数。如果没有给这些方法传递第二个参数，则将字符串的长度作为结束位置。与 concat()方法一样，slice()、substr()和 substring()也不会修改字符串本身的值——它们只是返回一个基本类型的字符串值，对原始字符串没有任何影响。请看下面例子：

var stringValue = "hello world";

alert(stringValue.slice(3)); // "lo world"

alert(stringValue.substring(3)); // "lo world"

alert(stringValue.substr(3)); // "lo world"

alert(stringValue.slice(3, 7)); // "lo w"

alert(stringValue.substring(3, 7)); // "lo w"

alert(stringValue.substr(3, 7)); // "lo worl"

这个例子比较了相同方式调用 slice()、substr()和 substring()得到的结果，而且多数情况下的结果是相同的。在只指定一个参数3的情况下，这三个方法都返回"lo world"，因为"hello"种的第二个"1"处于位置3。而在指定两个参数3和7的情况下，slice()he substring()返回"lo w"（"world"种的"o"处于位置7，因此结果种不包含"o"），但 substr()返回"lo worl"，因为它的第二个参数指定的是要返回的字符串个数。

在传递给这些方法的参数是负值的情况下，它们的行为就不尽相同了。其中，slice()方法会将传入的负值与字符串的长度相加，substr()方法将负的第一个参数加上字符串的长度，而将负的第二个参数转换为0。最后，substring()方法会把所有负值参数都转换为0。下面来看这个例子：

var stringValue = "hello world";

alert(stringValue.slice(-3)); // "rld"

alert(stringValue.substring(-3)); // "hello world"

alert(stringValue.substr(-3)); // "rld"

alert(stringValue.slice(3, -4)); // "lo w"

alert(stringValue.substring(3, -4)); // "hel"

alert(stringValue.substr(3, -4)); // ""（空字符串）

这个例子清晰地展示了上述三个方法之间的不同行为。在给 slice()和 substr()传递一个负值参数时，它们的行为相同。这是因为-3会被转换为8（字符串长度加参数11+(-3)=8），实际上相当于调用了 slice(8)和 substr(8)。但 substring()方法则返回了全部字符串，因为它将-3转换成了0。

*注意

--------------------------------------------------------------------------------

IE 的 JavaScript 实现在处理向 substr()方法传递负值的情况时存在问题，它会返回原始的字符串。IE9修复了这个问题。

当第二个参数是负值时，这三个方法的行为各不相同。slice()方法会把第二个参数转换为7，这就相当于调用了 slice(3, 7)，因此返回"lo w"。substring()方法会把第二个参数转换为0，使调用变成了 substring(3, 0)，而由于这个方法会将较小的数作为开始位置，将较大的数作为结束位置，因此最终相当于调用了 substring(0, 3)。substr()也会将第二个参数转换为0，这也就意味着返回包含零个字符的字符串，也就是一个空字符串。

3.字符串位置方法

--------------------------------------------------------------------------------

有两个可以从字符串中查找子字符串的方法：indexOf()和 lastIndexOf()。这两个方法都是从一个字符串中搜索给定的子字符串，然后返子字符串的位置（如果没有找到子字符串，则返回-1）。这两个方法的区别在于：indexOf()方法从字符串的开头向后搜索子字符串，而 lastIndexOf()方法是从字符串的末尾向前搜索子字符串。看一个例子：

var stringValue = "hello world";

alert(stringValue.indexOf("o")); // 4

alert(stringValue.lastIndexOf("o")); // 7

子字符串"o"第一次出现的位置是4，即"hello"中的"o"；最后一次出现的位置是7，即"world"中的"o"。如果"o"在这个字符串中仅出现了一次，那么 indexOf()和 lastIndexOf()会返回相同的位置值。

这两个方法都可以接收可选的第二个参数，表示从字符串中的哪个位置开始搜索。换句话说， indexOf()会从该参数指定的位置向后搜索，忽略该位置之前的所有字符；而 lastIndexOf()则会从指定的位置向前搜索，忽略该位置之后的所有字符。看下面的例子。

var stringValue = "hello world";

alert(stringValue.indexOf("o", 6)); // 7

alert(stringValue.lastIndexOf("o", 6)); // 4

在将第二个参数6传递给这两个方法之后，得到了与前面例子相反的结果。这一次，由于 indexOf()是从位置6（字母"w"）开始向后搜索，结果在位置7找到了"o"，因此它返回7。而 lastIndexOf()是从位置6开始向前搜索。结果找到了"hello"中的"o"，因此它返回4。在使用第二个参数的情况下，可以通过循环使用 indexOf()或 lastIndexOf()来找到所匹配的字符串，如下面的例子所示：

var stringValue = "Lorem ipsum dolor sit amet, consectetur adipisicing elit";

var positions = new Array();

var pos = stringValue.indexOf("e");

positions.push(pos);

pos = stringValue.indexOf("e", pos + 1);

while(pos > -1){

}

alert(positions); // "3, 24, 32, 35, 52"

这个例子通过不断增加 indexOf()方法开始查找的位置，遍历了一个长字符串。在循环之外，首先找到了"e"在字符串中的位置；而进入循环后，则每次都给 indexOf()传递上一次的位置加1。这样，就确保了每次新搜索都从上一次找到的子字符串的后面开始。每次搜索返回的位置依次被保存在数组 position 中，以便将来使用。

4.trim()方法

--------------------------------------------------------------------------------

ECMAScript5为左右字符串定义了 trim()方法。这个方法会创建一个字符串的副本，删除前置及后缀的所有空格，然后返回结果。例如：

var stringValue = "    hello world    ";

var trimmedStringValue = stringValue.trim();

alert(stringValue); // "    hello world    "

alert(trimmedStringValue); // "hello world"

由于 trim()返回的是字符串的副本，所以原始字符串中的前置及后缀空格会保持不变。支持这个方法的浏览器有 IE9+、Firefox3.5+、Safari5+、Opera10.5和 Chrome。此外，Firefox3.5+、Safari5+和 Chrome8+还支持非标准的 trimLeft()和 trimRight()方法，分别用于删除字符串开头和末尾的空格。

5.字符串大小写转换方法

--------------------------------------------------------------------------------

ECMAScript 中涉及字符串大小写转换的方法有4个：toLowerCase()、toLocaleLowerCase()、toUpperCase()和 toLocaleUpperCase()。其中，toLowerCase()和 toUpperCase()是两个经典的方法，借鉴自 java.lang.String 中的同名方法。而 toLocaleLowerCase()和 toLocaleUpperCase()方法则是针对特定地区的实现。对有些地区来说，针对地区的方法与其通用方法得到的结果相同，但少数语言（如土耳其语）会为 Unicode 大小写转换应用特殊的规则，这时候就必须使用针对地区的方法来保证实现正确的转换。以下是几个例子：

var stringValue = "hello world";

alert(stringValue.toLocaleUpperCase()); // "HELLO WORLD"

alert(stringValue.toUpperCase()); // "HELLO WORLD"

alert(stringValue.toLocaleLowerCase()); // "hello world"

alert(stringValue.toLowerCase()); // "hello world"

以上代码调用的 toLocaleUpperCase()和 toUpperCase()都返回了"HELLO WORLD"，就像调用 toLocaleLowerCase()和 toLowerCase()都返回"hello world"一样。一般来说，在不知道自己的代码将在哪种语言环境中运行的情况下，还是使用针对地区的方法更稳妥一些。

6.字符串的模式匹配方法

--------------------------------------------------------------------------------

string 类型定义了几个用于在字符串中匹配模式的方法。第一个方法就是 match()，在字符串上调用这个方法，本质上与调用 RegExp 的 exec()方法相同。match()方法只接受一个参数，要么是一个正则表达式，要么是一个 RegExp 对象。来看下面的例子。

var text = "cat, bat, sat, fat";

var pattern = /.at/;

// 与 pattern.exec(text)相同

var matches = text.match(pattern);

alert(matches.index); // 0

alert(matches[0]); // "cat"

alert(pattern.lastIndex); // 0

本例中的 match()方法返回了一个数组；如果是调用 RegExp 对象的 exec()方法并传递本例中的字符串作为参数，那么也会得到与此相同的数组：数组的第一项是与整个模式匹配的字符串，之后的每一项（如果有）保存着与正则表达式中的捕获组匹配的字符串。

另一个用于查找模式的方法是 search()。这个方法的唯一参数与 match()方法的参数相同：由字符串或 RegExp 对象指定的一个正则表达式。search()方法返回的字符串中第一个匹配项的索引；如果没有找到匹配项，则返回-1。而且，search()方法始终是从字符串开头向后查找模式。看下面例子：

var text = "cat, bat, sat, fat";

var pos = text.search(/at/);

alert(pos); // 1

这个例子中的 search()方法返回1，即"at"在字符串中第一次出现的位置。

为了简化替换字符串的操作，ECMAScript 提供了 replace()方法。这个方法接受两个参数：第一个参数可以是一个 RegExp 对象或者一个字符串（这个字符串不会被转换成正则表达式），第二个参数可以是一个字符串或者一个函数。如果第一个参数是字符串，那么只会替换第一个字符串。要想替换所有子字符串，唯一的方法就是提供一个正则表达式，而且要指定全局（g）标志，如下所示：

var text = "cat, bat, sat, fat";

var result = text.replace("at", "ond");

alert(result); // "cond, bat, sat, fat"

result = text.replace(/at/g, "ond");

alert(result); // "cond, bond, sond, fond"

在这个例子中，首先传入 replace()方法的是字符串"at"和替换用的字符串"ond"。替换的结果是把"cat"变成了"cond"，但字符串中的其他字符并没有收到影响。然后，通过第一个参数修改为带有全局标志的正则表达式，就将全部"at"都替换成了"ond"。

如果第二个参数是字符串，那么还可以使用一些特殊的字符序列，将正则表达式操作得到的值插入到结果字符串中。下表列出了 ECMAScript 提供的这些特殊的字符序列。

字符序列

替换文本

$$

$

$&

匹配整个模式的子字符串。与 RegExp.LastMatch 的值相同

$'

匹配的子字符串之前的子字符串。与 RegExp.leftContext 的值相同

$`

匹配的子字符串之后的子字符串。与 RegExp.rightContext 的值相同

$n

匹配第 n 个捕获组的子字符串，其中 n 等于0~9。例如，$1是匹配第一个捕获组的子字符串，$2是匹配第二个捕获组的子字符串，以此类推。如果正则表达式中没有定义捕获组，则使用空字符串

$nn

匹配第 nn 个捕获组的子字符串，其中 nn 等于01~99。例如，$01是匹配第一个捕获组的子字符串，$02是匹配第二个捕获组的子字符串，以此类推。如果正则表达式中没有定义捕获组，则使用空字符串

通过这些特殊的字符序列，可以使用最近一次匹配结果中的内容，如下面的例子所示。

var text = "cat, bat, sat, fat";

result = text.replace(/(.at)/g, "word($1)");

alert(result); // word(cat), word(bat), word(sat), word(fat)

在此，每个以"at"结尾的单词都被替换了，替换结果是"word"后跟一对圆括号，而圆括号中是被字符序列$1所替换的单词。

replace()方法的第二个参数也可以是一个函数。在只有一个匹配项（即与模式匹配的字符串）的情况下，会向这个函数传递3个参数：模式的匹配项、模式匹配项在字符串中的位置和原始字符串。在正则表达式中定义了多个捕获组的情况下，传递给函数的参数依次是模式的匹配项、第一个捕获组的匹配项、第二个捕获组的匹配项……，但最后两个参数仍然分别是模式的匹配项在字符串中的位置和原始字符串。这个函数应该返回一个字符串，表示应该被替换的匹配项使用函数作为 replace()方法的第二个参数可以实现更加精细的替换操作，例如：

return "&lt;";

case "<":

return "&gt;";

case ">":

return "&amp";

case "\"":

return "&quot;";

casr "\"":

switch(match){

}

return text.replace(/[<>"&]/g, function(match, pos, originalText){

});

function htmlEscape(text){

}

alert(htmlEscape("<p class=\"greeting\">Hello world!</p>"));

// &lt;p class=&quot;greeting&quot;&gt;Hello world!&lt;/p&gt;

这里，我们为插入 HTML 代码定义了函数 htmlEscape()，这个函数能够转义4个字符：小于号、大于号、和号以及双引号。实现这种转义的最简单方式，就是使用正则表达式查找这几个字符，然后定义一个能够针对每个匹配的字符返回特定 HTML 实体的函数。

最后一个与模式匹配有关的方法是 split()，这个方法可以基于指定的分隔符将一个字符串分隔成多个子字符串，并将结果放在一个数组中。分隔符可以是字符串，也可以是一个 RegExp 对象（这个方法不会将字符串看成正则表达式）。split()方法可以接受可选的第二个参数，用于指定数组的大小，以便确保返回的数组不会超过既定大小。请看下面的例子：

var colorText = "red, blue, green, yellow";

var colors1 = colorText.split(","); // ["red", "blue", "green", "yellow"]

var colors2 = colorText.split(",", 2); // ["red", "blue"]

var colors3 = colorText.split(/[^\,]+/); // ["", ",", ",", ",", ""]

这个例子中，colorText 是逗号分隔的颜色名字符串。基于该字符串调用 split(",")会得到一个包含其中颜色名的数组，用于分割字符串的分隔符是逗号。为了将数组截短，让它只包含两项，可以为 split()方法传递第二个参数2。最后，通过使用正则表达式，还可以取得包含逗号字符串的数组。需要注意的是，在最后一次调用 split()返回的数组中，第一项和最后一项是两个空字符串。之所以会这样，是因为通过正则表达式指定的分隔符出现在了字符串的开头（即子字符串"red"）和末尾（即子字符串"yellow"）。

对 split()中正则表达式的支持因浏览器而异。尽管对于简单的模式没有什么差别，但对于未发现匹配项以及带有捕获组的模式，匹配的行为就大不相同了。以下是几种常见的差别。

对split()中正则表达式的支持因浏览器而异。尽管对于简单的模式没有什么差别，但对于未发现匹配项以及带有捕获的模式，匹配的行为就不大相同了。以下是几种常见的差别。

· IE8及之前版本会忽略捕获组。ECMA-262规定应该把捕获组拼接到结果数组中。IE9能正确地在结果中包含捕获组。

· Firefox3.6及之前版本在未找到匹配项时，会在结果数组中包含空字符串；ECMA-262规定没有匹配项的捕获组在结果数组中应该用 undefined 表示。

在正则表达式中使用捕获组时还有其他微妙的差别。在使用这种正则表达式时，一定要在各种浏览器下多做一些测试。

*注意

--------------------------------------------------------------------------------

要了解关于 split()方法以及捕获组的跨浏览器问题的更多讨论，请参考 Steven Levithan 的文章“JavaScript split bugs:Fixed!”（http://blog.stevenlevithan.com/archives/cross-browser-split）。

7.localeCompare()方法

--------------------------------------------------------------------------------

与操作字符串有关的最后一个方法是 localeCompare()，这个方法比较两个字符串，并返回下列值中的一个：

· 如果字符串在字母表中应该排在字符串参数之前，则返回一个负数（大多数情况下是-1，具体的值要视实现而定）；

· 如果字符串等于字符串参数，则返回0；

· 如果字符串在字母表中应该排在字符串参数之后，则返回一个正数（大多数情况下是1，具体的值同样要视实现而定）。

下面是几个例子：

var stringValue = "yellow";

alert(stringValue.localeCompare("brick")); //1

alert(stringValue.localeCompare("yellow")); // 0

alert(stringValue.localeCompare("zoo")); // -1

这个例子比较了字符串"yellow"和另外几个值："brick"、"yellow"和"zoo"。因为"brick"在字母表中排在"yellow"之前，所以 localeCompare()返回了1；而"yellow"等于"yellow"，所以localeCompare()返回了0；最后，"zoo"在字母表中排在"yellow"后面，所以最好是像下面例子所示的这样使用这个方法。

var result = stringValue.localeCompare(value);

alert("The string 'yellow' comes before the string '" + value + "'.");

if (result < 0) {

alert("The string 'yellow' comes after the string '" + value + "'.");

} else if (result > 0) {

alert("The string 'yellow' is equal to the string '" + value + "'.");

} else {

}

function determineOrder(value){

}

determineOrder("brick");

determineOrder("yellow");

determineOrder("zoo");

使用这种结构，就可以确保自己的代码在任何实现中都可以正确地运行了。

localeCompare()方法比较与众不同的地方，就是实现所支持的地区（国家和语言）决定了这个方法的行为。比如，美国与英语作为 ECMAScript 实现的标准语言，因此 localeCompare()就是区分大小写的，于是大写字母在字母表中排在小写字母前头就成为了一项决定性的比较规则。不过，在其他地区恐怕就不是这种情况了。

8.fromCharCode()方法

--------------------------------------------------------------------------------

另外，String 构造函数本身还有一个静态方法：fromCharCode()。这个方法的任务是接收一或多个字符编码，然后将它们转换成一个字符串。从本质上来看，这个方法与 实例方法 charCodeAt()执行的是想法的操作。来看一个例子：

alert(String.fromCharCode(104, 101, 108, 108, 111)); // "hello"

在这里，我们给 fromCharCode()传递的是字符串"hello"中每个字母的字符编码。

9.HTML 方法

--------------------------------------------------------------------------------

早期的 Web 浏览器提供商觉得觉察到了使用 JavaScript 动态格式化 HTML 的需求。于是，这些提供商就扩展了标注，实现了一些专门用于简化常见 HTML 格式化任务的方法。下表列出了这些 HTML 方法。不过，应该尽量不使用这些方法，因为它们创建的标记通常无法表达语义。

方法

输出结果

anchor(name)

<a name="name">string</a>

big()

<big>string</big>

bold()

<b>string</b>

fixed()

<tt>string</tt>

fontcolor(color)

<font color="color">string</font>

fontsize(size)

<font size="size">string</font>

italics()

<i>string</i>

link(url)

<i>string</i> link(url) <a href="url">string</a>

small()

<small>string</small>

strike()

<strike>string</strike>

sub()

<sub>string</sub>

sup()

<sup>string</sup>

单体内置对象

--------------------------------------------------------------------------------

ECMA-262 对内置对象的定义是：“由 ECMAScript 实现提供的、不依赖于宿主环境的对象在 ECMAScript 程序执行之前就已经存在了。”意思就是说，开发人员不必显示地实例化内置对象，因为他们已经实例化了。前面我们已经介绍了大多数内置对象，例如 Object、Array 和 String。ECMA-262还定义了两个单体内置对象：Global 和 Math。

Global 对象

--------------------------------------------------------------------------------

Global（全局）对象可以说是 ECMAScript 种最特别的一个对象了，因为不管你从什么角度上看，这个对象都是不存在的。ECMAScript 中的 Global 对象在某种意义上是作为一个终极的“兜底对象”来定义的。换句话说，不属于任何对象的属性和方法，最终都是它的属性和方法。事实上，没有全局变量或全局函数；所有在全局作用域中的属性或函数，都是 Global 对象的属性。诸如：isNaN()、isFinite()、parseInt()以及 parseFloat()，实际上全都是 Global 对象的方法。除此之外，Global 对象还包含其他一些方法。

URI 编码方法

--------------------------------------------------------------------------------

Global 对象的 encodeURI()和 encodeURIComponent()方法可以对 URI（Uniform Resource Identifiers，通用资源标识符）进行编码，以便发送给浏览器。有效的 URI 中不能包含某些字符，例如空格。而这两个 URI 编码方法就可以对 URI 进行编码，它们用特殊的 UTF-8 编码替换所有无效的字符，从而让浏览器能够接受和理解。

其中，encodeURI()主要用于整个 URI（例如，http://www.wrox.com/illegal value.htm）,而encode-URIComponent()主要用于对 URI 中的某一段（例如前面 URI 中的 illegal value.htm）进行编码。它们的主要区别在于，encodeURI()不会对本身属于 URI 的特殊字符进行编码，例如冒号、正斜杠、问好和井号；而 encodeURIComponent()则会对它发现的任何非标准字符进行编码。来看下面的例子：

var uri = "http://www.wrox.com/illegal value.htm#start";

//"http://www.wrox.com/illegal%20value.htm#start"

alert(encodeURI(uri));

//"http%3A%2F%2Fwww.wrox.com%2Fillegal%20value.htm%23start"

alert(encodeURIComponent(uri));

使用 encodeURI()编码后的结果是除了空格之外的其他字符都原封不动，只有空格被替换成了%20。而 encodeURIComponent()方法则会使用对应的编码替换所有非字母数字字符。这也正式可以对整个 URI 使用 encodeURI()，而只能对附加在现有 URI 后面的字符串使用 encodeURIComponent()的原因所在。

*注意

--------------------------------------------------------------------------------

一般来说，我们使用 encodeURIComponent()方法的时候要比使用 encodeURI()更多，因为在实践中更常见的是对查询字符串参数而不是对基础 URI 进行编码。

与 encodeURI()和 encodeURIComponent()方法对应的两个方法分别是 decodeURI()和decodeURIComponent()。其中，decodeURI()只能对使用 encodeURI()替换的字符进行解码。例如，它可将%20替换成一个空格，但不会对%23作任何处理，因为%23表示字号（#），而井字号不是使用 encodeURI()替换的。同样地，decodeURIComponent()能够解码使用 encodeURIComponent()编码的所有字符，即它可以解码任何特殊字符的编码。来看下面的例子：

var uri = ""http%3A%2F%2Fwww.wrox.com%2Fillegal%20value.htm%23start";

// http%3A%2F%2Fwww.wrox.com%2Fillegal value.htm%23start

alert(decodeURI(uri));

// http://www.wrox.com/illegal value.htm#start

alert(decodeURIComponent(uri));

这里，变量 uri 包含着一个由 encodeURIComponent()编码的字符串。在第一次调用 decodeURI()输出的结果中，只有%20被替换成了空格。而在第二次调用 decodeURIComponent()输出的结果中，所有特殊字符的编码都被替换成了原来的字符，得到了一个未经转义的字符串（但这个字符串并不是一个有效的 URI）。

*注意

--------------------------------------------------------------------------------

URI 方法 encodeURI()、encodeURIComponent()、decodeURI()和 decodeURIComponent()用于替代已经被 ECMA-262 第3版废弃的 escape()和 unescape()方法。URI 方法能够编码所有 Unicode 字符，而原来的方法只能正确地编码 ASCII 字符。因此在开发实践中，特别是在产品级的代码中，一定要使用 URI 方法，不要使用 escape()和 unescape()方法。

eval()方法

--------------------------------------------------------------------------------

在整个 ECMAScript 语言中最强大的一个方法：eval()。eval()方法就像是一个完整的 ECMAScript 解析器，它只接受一个参数，即要执行的 ECMAScript（或 javaScript）字符串。看下面的例子：

eval("alert('hi')");

这行代码的作用等价于下面这行代码：

alert("hi");

当解析器发现代码中调用 eval()方法时，它会将传入的参数当作实际的 ECMAScript 语句来解析，然后把执行结果插入到原位置。通过 eval()执行的代码被认为是包含该次调用的执行环境的一部分，因此被执行的代码具有与该执行环境相同的作用域链。这意味着通过 eval()执行的代码可以引用在包含环境中定义的变量，举个例子：

var msg = "hello world";

eval("alert(msg)"); // "hello world"

可见，变量 msg 实在 eval()调用的环境之外定义的，但其中调用的 alert()仍然能够显示"hello world"。这是因为上面第二行代码最终被替换成了一行真正的代码。同样地，我们也可以在 eval()调用中定义一个函数，然后再在该调用的外部代码中引用这个函数：

eval("function sayHi(){alert('hi');}");

sayHi();

显然，函数 sayHi()是在 eval()内部定义的。但由于对 eval()的调用最终会被替换成定义函数的实际代码，因此可以在下一行调用 sayHi()。对于变量也一样：

eval("var msg = 'hello world'; ");

alert(msg); // "hello world"

在 eval()中创建的任何变量或函数都不会被提升，因为在解析代码的时候，它们被包含在一个字符串中；它们只在 eval()执行的时候创建。

严格模式下，在外部访问不到 eval()中创建的任何变量或函数，因此前面两个例子都会导致错误。同样，在严格模式下，为 eval()赋值也会导致错误：

"use strict";

eval = "hi"; // causes error

*注意

--------------------------------------------------------------------------------

能够解释代码字符串的能力非常强大，但也非常危险。因此在使用 eval()时必须极为谨慎，特别是在用它执行用户输入数据的情况下。否则，可能会有恶意用户输入威胁你的站点或应用程序安全的代码（即所谓的代码注入）。

Global 对象属性

--------------------------------------------------------------------------------

Global 对象还包含一些属性，其中一部分属性已经在前面介绍过了，例如，特殊的值 undefined、NaN 以及 Infinity 都是 Global 对象的属性。此外，所有原生引用类型的构造函数，像 Object 和 Function，也都是 Global 对象的属性。下表列出了 Global 对象的所有属性。

属性

说明

undefined

特殊值 undefined

NaN

特殊值 NaN

Infinity

特殊值 Infinity

Object

构造函数 Object

Array

构造函数 Array

Function

构造函数 Function

Boolean

构造函数 Boolean

String

构造函数 String

Number

构造函数 Number

Date

构造函数 Date

RegExp

构造函数 RegExp

Error

构造函数 Error

EvalError

构造函数 EvalError

RangeError

构造函数 RangeError

ReferenceError

构造函数 ReferenceError

SyntaxError

构造函数 SyntaxError

TypeError

构造函数 TypeError

URIError

构造函数 URIError

ECMAScript 5明确禁止给 undefined、NaN 和 Infinity 赋值，这样做即使在非严格模式下也会导致错误。

window 对象

--------------------------------------------------------------------------------

ECMAScript 虽然没有指出如何直接访问 Global 对象，但 Web 浏览器都是讲这个全局对象作为 window 对象的一部分加以实现的。因此，在全局作用域中声明的所有变量和函数，就都成为了 window 对象的属性。来看下面的例子：

var color = "red";

alert(window.color);

function sayColor(){

}

window.sayColor(); // "red"

这里定义了一个名为 color 的全局变量和一个名为 sayColor()的全局函数。在 sayColor()内部，我们通过 window.color 来访问 color 变量，以说明全局变量是 window 对象的属性。然后，又使用 window.sayColor() 来直接通过 window 对象调用这个函数，结果显示在了警告框中。

*注意

--------------------------------------------------------------------------------

JavaScript 中的 window 对象除了扮演 ECMAScript 规定的 Global 对象的角色外，还承担了很多别的任务。

另一种取得 Global 对象的方法是使用以下代码：

return this;

var global = function(){

}();

以上代码创建了一个立即调用的函数表达式，返回 this 的值。如前所述，在没有给函数明确指定 this 值得情况下（无论是通过将函数添加为对象的方法，还是通过调用 call()或 apply()），this 值等于 Global 对象。而像这样通过简单地返回 this 来取得 Global 对象，在任何执行环境下都是可行的。

Math 对象

--------------------------------------------------------------------------------

ECMAScript 还为保存数学公式和信息提供了一个公共位置，即 Math 对象。与我们在 JavaScript 直接编写的计算功能相比，Math 对象提供的计算功能执行起来要快得多。Math 对象中还提供了完成这些计算的属性和方法。

Math 对象的属性

--------------------------------------------------------------------------------

Math 对象包含的属性大都是数学计算中可能会用到的一些特殊值。下表列出了这些属性：

属性

说明

Math.E

自然对数的底数，即常量e的值

Math.LN10

10的自然对数

Math.Ln2

2的自然对数

Math.LOG2E

以2为底 e 的对数

Math.LOG10E

以10为底 e 的对数

Math.PI

π的值

Math.SQRT1_2

1/2的平方根（即2的平方根的倒数）

Math.SQRT2

2的平方根

min()和 max()方法

--------------------------------------------------------------------------------

Math 对象还包含许多方法，用于辅助完成简单和复杂的数据计算。

其中，min()和 max()方法用于确定一组数值中的最小值和最大值。这两个方法都可以接收任意多个数值参数，如下面的例子所示：

var max = Math.max(3, 54, 32, 16);

alert(max);

var min = Math.min(3, 54, 32, 16);

alert(min);

对于3、54、32和16，Math.max()返回54，而 Math.min()返回3。这两个方法经常用于避免多余的循环和在 if 语句中确定一组数的最大值。

要找到数组中的最大或最小值，可以像下面这样使用 apply()方法：

var values = [1, 2, 3, 4, 5, 6, 7, 8];

var max = Math.max.apply(Math, values);

这个技巧的关键是把 Math 对象作为 apply()的第一个参数，从而正确地设置 this 值。然后，可以将任何数组作为第二个参数。

舍入方法

--------------------------------------------------------------------------------

将小数值舍入为整数的几个方法：Math.ceil()、Math.floor()和 Math.round()。这三个方法分别遵循下列舍入规则：

· Math.ceil()执行向上舍入，即它总是将数值向上舍入为最接近的整数；

· Math.floor()执行向下舍入，即它总是将数值向下舍入为最接近的整数；

· Math.round()执行标准舍入，即它总是将数值四舍五入为最接近的整数（这也是我们在数学课上学到的舍入规则）。

下面是使用这些方法的示例：

alert(Math.ceil(25.9)); // 26

alert(Math.ceil(25.5)); // 26

alert(Math.ceil(25.1)); // 26

alert(Math.round(25.9)); //26

alert(Math.round(25.5)); // 26

alert(Math.round(25.1)); // 25

alert(Math.floor(25.9)); // 25

alert(Math.floor(25.5)); // 25

alert(Math.floor(25.1)); // 25

对于所有介于 25和26（不包括26）之间的数值，Math.ceill()始终返回26，因为它执行的是向上舍入。Math.round()方法只在数值大于等于25.5时返回26；否则返回25。最后，Math.floor()对所有介于25和26（不包括26）之间的数值都返回25。

random()方法

--------------------------------------------------------------------------------

Math.random()方法返回大于等于0小于1的一个随机数。对于某些站点来说，这个方法非常实用，因为可以利用它来随机显示一些名人名言和新闻事件。套用下面的公式，就可以利用 Math.random()从某个整数范围内随机选择一个值。

值 = Math.floor(Math.random() * 可能值的总数 + 第一个可能的值)

公式中用到了 Math.floor()，这是因为 Math.random()总返回一个小数值。而用这个小数值乘以一个整数，然后再加上一个整数，最终结果仍然还是一个小数。举例来说，如果你想选择一个1到10之间的数值，可以像下面这样编写代码：

var num = Math.floor(Math.random() * 10 + 1);

总共有10个可能的值（1到10），而第一个可能的值是1。而如果想要选择一个介于2到10之间的值，就应该将上面的代码改成这样：

var num = Math.floor(Math.random() * 9 + 2);

从2数到10要数9个数，因此可能值的总数是9，而第一个可能的值就是2。多数情况下，其实都可以通过一个函数来计算可能值的总数和第一个可能的值，例如：

var choices = upperValue - lowerValue + 1;

return Math.floor(Math.random() * choices + lowerValue);

function selectFrom(lowerValue, upperValue){

}

var num = selectFrom(2, 10);

alert(num); // 介于2和10之间（包括2和10）的一个数值

函数 selectFrom()接收两个参数：应该返回的最小值和最大值。而用最大值减最小值再加1得到了可能值的总数，然后它又把这些数值套用到了前面的公式中。这样，通过调用 selectFrom(2,10)就可以得到一个介于2和10之间（包括2和10）的数值了。利用这个函数，可以方便地从数组中随机取出一项，例如：

var colors = ["red", "green", "blue", "yellow", "black", "purple", "brown"];

var color = colors[selectFrom(0, colors.length -1)];

alert(color); // 可能是数组中包含的任何一个字符串

在这个例子中，传递给 selectFrom()的第二个参数是数组的长度减1，也就是数组中最后一项的位置。

其它方法

--------------------------------------------------------------------------------

Math 对象中还包含其他一些与完成各种简单或复杂计算有关的方法：

Math.abs(num)

返回 num 的绝对值

Math.exp(num)

返回 Math.E 的 num 次幂

Math.log(num)

返回 num 的自然对数

Math.pow(num, power)

返回 num 的 power 次幂

Math.sqrt(num)

返回 num 的平方根

Math.acos(x)

返回 x 的反余弦值

Math.asin(x)

返回 x 的反正弦值

Math.atan(x)

返回 x 的反正切值

Math.atan2(y, x)

返回 y/x 的反正切值

Math.cos(x)

返回 x 的余弦值

Math.sin(x)

返回 x 的正弦值

Math.tan(x)

返回 x 的正切值

虽然 ECMA-262 规定了这些方法，但不同实现可能会对这些方法采用不同的算法。毕竟，计算某个值的正弦、余弦和正切的方式多种多样。也正因为如此，这些方法在不同的实现中可能会有不同的精度。

小结

--------------------------------------------------------------------------------

对象在 JavaScript 中被称为引用类型的值，而且有一些内置的引用类型可以用来创建特定的对象。简要总结如下：

· 引用类型与传统面向对象程序设计中的类相似，但实现不同；

· Object 是一个基础类型，其他所有类型都从 Object 继承了基本的行为；

· Array 类型是一组值得有序列表，同时还提供了操作和转换这些值的功能；

· Date 类型提供了有关日期和时间的信息，包括当前日期和时间以及相关的计算功能；

· RegExp 类型是 ECMAScript 支持正则表达式的一个接口，提供了最基本的和一些高级的正则表达式功能。

函数实际上是 Function 类型的示例，因此函数也是对象；而这一点正是 JavaScript 最有特色的地方。由于函数是对象，所以函数也拥有方法，可以用来增强其行为。

因为有了基本包装类型，所有 JavaScript 中的基本类型值可以被当作对象来访问。三种基本包装类型分别是：Boolean、Number 和 String。以下是他们共同的特征：

· 每个包装类型都映射到同名的基本类型；

· 在读取模式下访问基本类型值时，就会创建对应的基本包装类型的一个对象，从而方便了数据操作；

· 操作基本类型值的语句一经执行完毕，就会立即销毁新创建的包装对象。

在所有代码之前，作用域中就已经存在两个内置对象：Global 和 Math。在大多数 ECMAScript 实现中都不能直接访问 Global 对象；不过，Web 浏览器实现了承担该角色的 window 对象。全局变量和函数都是 Global 对象的属性。Math 对象提供了很多属性和方法，用于辅助完成复杂的数学计算任务。

```mermaid
classDiagram
    Object <|-- Array
    Object <|-- Date
    Object <|-- RegExp
    Object <|-- Function
    Object <|-- Boolean
    Object <|-- Number
    Object <|-- String
    class Object {
        +toString()
        +valueOf()
        +hasOwnProperty()
    }
    class Array {
        +length
        +push() / pop()
        +shift() / unshift()
        +slice() / splice()
        +map() / filter() / reduce()
        +indexOf()
    }
    class Date {
        +getTime()
        +getFullYear() / getMonth()
        +getUTCFullYear()
        +toISOString()
    }
    class RegExp {
        +lastIndex
        +exec()
        +test()
    }
    class Function {
        +length
        +prototype
        +call() / apply() / bind()
    }
    class Boolean {
        +valueOf()
    }
    class Number {
        +toFixed()
        +toPrecision()
    }
    class String {
        +length
        +charAt()
        +substring() / slice()
        +indexOf()
        +split()
        +replace()
    }
```

图解说明：

- 这张类图刻画的是「**原型继承链**」上的关系：所有引用类型最终都能追溯到 `Object`，因此都自带 `toString()`、`valueOf()` 等方法。
- `Array` 的 `length`、`Function` 的 `prototype`、`RegExp` 的 `lastIndex` 都是**实例自身的可写属性**，而不是方法——这一点常被误记。
- `Boolean`/`Number`/`String` 是三个基本包装类型：既能用 `new` 造对象，也能在读取基本值时被引擎隐式临时创建。
- 判断某个值属于哪一类：`instanceof` 查原型链、`typeof` 查基本类型、`Object.prototype.toString.call(x)` 最稳妥（能区分数组/日期/正则）。

| 类型 | 本质 | 创建方式 | 最易踩的坑 |
|---|---|---|---|
| Object | 万物基类 | `new Object()` / `{}` | 浅拷贝只拷一层；`===` 比的是地址 |
| Array | 有序列表 | `new Array(n)` / `[]` | `new Array(3)` 是长度不是元素；`sort()` 默认按字符串比 |
| Date | 时间戳容器 | `new Date()` / `new Date(ms)` / `new Date(y, m, d)` | 月份 0 基；数字参数走本地时区 |
| RegExp | 模式 + 标志 | `/pattern/flags` / `new RegExp()` | 带 `g` 时 `lastIndex` 会推进，`exec`/`test` 有状态 |
| Function | 函数对象 | 函数声明 / 函数表达式 / `new Function()` | 只提升声明不提升赋值；`this` 取决于调用方式 |
| Boolean/Number/String | 基本值的对象包装 | 隐式自动创建 / `new` 显式创建 | 包装对象恒为真值；`typeof` 返回 `"object"` |
| Global / Math | 单体内置对象 | 无需 `new`，直接使用 | 全局变量即 Global 属性；`eval` 有注入与性能风险 |

图解说明：

- 这张速查表把本篇所有类型压成一行：创建方式 + 一个最典型的坑，复习时只看这一张就够。
- 共同规律：**除了基本类型，一切皆对象**；对象之间的赋值、比较、传参全部走地址。
- 「最易踩的坑」那一列基本都源于同一类误解——把「对象」当成了「值」，或者把「隐式包装」当成了「真的变成了对象」。
- 遇到拿不准的行为，先回到内存模型（变量存地址、对象在堆上）去推一遍，绝大多数问题都能自洽。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
