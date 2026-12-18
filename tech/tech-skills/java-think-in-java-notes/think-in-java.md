---
title: Java<Java编程思想>
notebook: 专业技能
section: Java-Think in Java
source: OneNote 本地全文索引导出
---

# Java<Java编程思想>

> **一句话**：《Java 编程思想》真正想传达的不是 API 清单，而是一条主线——**用对象与类型建模问题域，用访问控制与多态隔离变化，用异常与泛型保证正确性，用容器与并发应对规模**。

《Java 编程思想》（Thinking in Java，Bruce Eckel 著）是 Java 领域最具影响力的入门与进阶读物之一。本篇笔记按原书章节顺序，记录每一章的核心命题与作者想要传达的思想，作为通读全书时的索引与复盘提纲。后面各章的详细笔记会另开篇章。

> 说明：原书有多个版本（第二版基于 JDK 1.4 之前、第四版基于 Java 5/6，英文第五版（On Java 8）基于 Java 8）。涉及具体语法特性（如泛型、注解、枚举、Lambda）时，**以具体版本为准**。

## 全书脉络

全书大体可以分成四个层次：

1. **语言基础**（第 1～7 章）：对象导论、一切都是对象、操作符、控制执行流程、初始化与清理、访问权限控制、复用类。目标是建立面向对象的思维模型并掌握 Java 的基本语法。
2. **面向对象核心**（第 8～10 章）：多态、接口、内部类。核心命题是"把接口与实现分离"。
3. **语言设施与类库**（第 11～20 章）：持有对象、异常处理、字符串、类型信息、泛型、数组、容器深入研究、Java I/O 系统、枚举类型、注解。
4. **高级主题**（第 21～22 章）：并发、图形化用户界面。

贯穿全书的有一条主线：**用对象、类型、接口来组织代码，用访问控制与多态来控制变化，用异常与泛型来保证正确性，用容器与并发来应对规模**。

```mermaid
mindmap
  root((Thinking in Java))
    语言基础 1-7
      1 对象导论
      2 一切都是对象
      3 操作符
      4 控制执行流程
      5 初始化与清理
      6 访问权限控制
      7 复用类
    面向对象核心 8-10
      8 多态
      9 接口
      10 内部类
    语言设施与类库 11-20
      11 持有对象
      12 异常处理
      13 字符串
      14 类型信息
      15 泛型
      16 数组
      17 容器深入研究
      18 Java I/O 系统
      19 枚举类型
      20 注解
    高级主题 21-22
      21 并发
      22 图形化用户界面
```

图解说明：

- 四个层次是**递进**而非并列：前 7 章建立对象思维，8～10 章给出隔离变化的手段，11～20 章是工程设施，最后两章处理规模与界面。
- 每一层都在回答同一个问题的不同侧面：「怎么把会变的部分和不变的部分分开」。
- 遇到具体问题时可以按图索骥：语法层面查 3～5 章，设计层面查 6～10 章，类库层面查 11～20 章。

```mermaid
flowchart TD
    A[读第 1 章 对象导论<br/>建立 OOP 直觉] --> B[第 2~5 章<br/>对象 / 操作符 / 流程 / 初始化]
    B --> C[第 6~7 章<br/>访问控制 + 复用类]
    C --> D[第 8~10 章<br/>多态 / 接口 / 内部类]
    D --> E[第 11~13 章<br/>容器 / 异常 / 字符串]
    E --> F[第 14~15 章<br/>类型信息 + 泛型]
    F --> G[第 16~20 章<br/>数组 / 容器深入 / I/O / 枚举 / 注解]
    G --> H[第 21~22 章<br/>并发 / GUI]
    D -.->|急用可先跳| E
    F -.->|可与 17 章对照读| G
```

图解说明：

- 推荐顺序就是原书顺序：先有对象模型（1～2 章），再学语法（3～5 章），最后才谈设计与复用（6～10 章）。
- 有实际项目经验的人可以从第 6 章切入，直接读访问控制、多态与接口，再回头补 3～5 章的语法细节。
- 第 15 章泛型与第 17 章容器深入建议对照读：泛型解释「容器为什么安全」，容器深入解释「容器怎么实现」。

---

## 第一章 对象导论

本章介绍的是背景性的和补充性的材料。许多人在没有了解面向对象程序设计的全貌之前，感觉无法轻松自在地从事此类编程。因此，此处将引入许多概念，用以帮助扎实了解 OOP。然而，还有些人可能在看到具体结构之前，无法了解面向对象程序设计的全貌，这些人如果没有代码在手，就会陷入困境并迷失方向。如果渴望尽快获得 Java 语言的细节，那么可以先越过本章，并不会妨碍你编写程序和学习语言。

要点提炼：

- 面向对象程序设计（Object-Oriented Programming，OOP）不是语法特性，而是一整套看待问题域的方式。
- 本章引入的抽象、封装、继承、多态、复用、对象生命周期、异常、并发等概念，会在后续章节逐一展开。
- 阅读建议：先建立"万物皆对象"的直觉，再进入语法细节。

---

## 第二章 一切都是对象

Java 语言假设我们只进行面向对象的程序设计。也就是说，在开始使用 Java 进行设计之前，必须将思想转换到面向对象的世界中来。这个入门基本功，可以使你具备这样一种编程语言编程的能力，这种语言学习起来更简单，也比许多其他 OOP 语言更易用。

要点提炼：

- Java 中一切都被视为对象（基本类型除外，为性能保留了 8 种基本类型），对象通过**引用（reference）**来操作。
- 对象在堆（heap）上创建，由垃圾回收器负责回收；基本类型与引用本身在栈（stack）中。
- 一切皆对象意味着"数据与操作数据的方法封装在一起"，程序由对象之间的消息传递构成。
- 用 `new` 创建对象，用 `.` 调用成员；基本类型有默认值，但局部变量必须显式初始化。

---

## 第三章 操作符

Java 是建立在 C++ 基础之上的，所以 C 和 C++ 程序员应该非常熟悉 Java 的大多数操作符。当然，Java 也做了一些改进与简化。

要点提炼：

- 算术、关系、逻辑、位、移位、赋值、条件（三元）等操作符与 C/C++ 基本一致。
- 改进之处：`+` 可以用于字符串拼接；`>>>` 是无符号右移；不存在 C++ 的运算符重载（除字符串的 `+`）。
- `==` 与 `equals()` 的区别：基本类型比较值，对象 `==` 比较引用；想比较内容需覆写 `equals()`。
- 整数除法会截断；浮点数不能直接 `==` 比较。
- 提升规则：小类型参与运算时会自动提升为 `int`，所以 `byte + byte` 结果是 `int`。

---

## 第四章 控制执行流程

Java 使用了 C 的所有流程控制语句，所以如果读者以前用过 C 或 C++ 编程，那么应该非常熟悉了。大多数过程型语言都具有某些形式的控制语句，它们通常在各种语言间是交迭的。在 Java 中，涉及的关键字包括 if-else、while、do-while、for、return、break 以及选择语句 switch。然而，Java 并不支持 goto 语句（该语句引起许多反对意见，但它们是解决某些特殊问题的最便利的方法）。在 Java 中，仍然可以进行类似 goto 那样的跳转，但比起典型的 goto，有了很多限制。

要点提炼：

- 选择：`if-else`、`switch`（注意 `switch` 的 `case` 穿透与 `default` 的位置；Java 7 起 `case` 支持字符串，Java 14 起支持箭头语法的 `switch` 表达式——以具体版本为准）。
- 循环：`while`、`do-while`、`for`，以及增强 `for`（foreach），后者只能用于数组与 `Iterable`。
- 跳转：`return`、`break`、`continue`，以及带标签的 `break`/`continue`——这就是"受限的 goto"，只能跳出或继续到指定的外层循环。
- Java 没有 `goto` 关键字，`goto` 被保留但未使用。

---

## 第五章 初始化与清理

随着计算机革命的发展，"不安全"的编程方式已逐渐称为编程代价高昂的主因之一。

初始化和清理（cleanup）正是涉及安全的两个问题。许多 C 程序的错误都源于程序员忘记初始化变量。特别是在使用程序库时，如果用户不知道如何初始化库的构件（或者用户必须进行初始化的其他东西），更是如此。清理也是一个特殊问题，当使用完一个元素时，它对你也就不会有什么影响了，所以很容易把它忘记。这样一来，这个元素占用的资源就会一直得不到释放，结果是资源（尤其是内存）用尽。

C++ 引入了构造器（constructor）的概念，这是一个在创建对象时被自动调用的特殊方法。Java 中也采用了构造器，并额外提供了"垃圾收集器"。对于不再使用的内存资源，垃圾回收器能自动将其释放。

要点提炼：

- 构造器保证对象创建时即被正确初始化；构造器名与类名相同，无返回值。
- 方法重载（overloading）允许同名方法拥有不同参数列表；`this` 可以在构造器中调用另一个构造器（必须放在第一句）。
- 成员变量有默认初始化值，局部变量没有，编译器会强制要求先赋值。
- 垃圾回收器只回收内存，不回收外部资源（文件句柄、Socket、数据库连接），这些必须显式关闭——Java 7 起推荐使用 try-with-resources。
- `finalize()` 已被废弃（Java 9 起标记 deprecated），不应依赖它做清理；清理逻辑放在 `close()` / `AutoCloseable` 中。

---

## 第六章 访问权限控制

访问权限控制的等级，从最大权限到最小权限依次为：public、protected、包访问权限（没有关键词）和 private。

要点提炼：

- `public`：任何包中的任何类都可访问。
- `protected`：本类、同包类，以及**子类**可访问（跨包时只能通过子类引用访问）。
- 包访问权限（package-private，默认）：仅本包内可见。
- `private`：仅本类内部可见。
- 访问控制的目的不是"防止别人破坏"，而是**把不该被依赖的实现细节隐藏起来**，从而降低模块之间的耦合，让改动局限在包内。
- 包的命名习惯使用反转域名，`import` 只是把名字引入当前命名空间，并不会真的"拷贝"代码。
- 类的访问权限只有 `public` 与包访问权限两种；一个编译单元（`.java` 文件）最多有一个 `public` 类，且文件名必须与之一致。

---

## 第七章 复用类

复用代码是 Java 众多引人注目的功能之一。但要想成为极具革命性的语言，仅仅能够复制代码并对之加以改变是不够的，它还必须能够做更多的事情。

要点提炼：

- 两种复用方式：**组合**（在新类中持有已有类的对象）与**继承**（新类扩展已有类）。
- 判断标准：需要"是一个（is-a）"关系且需要向上转型时用继承；只是"有一个（has-a）"或需要复用功能而不暴露其类型时用组合。**优先使用组合**。
- 继承中的初始化顺序：先递归初始化父类（静态 → 非静态 → 构造器），再初始化子类。
- `final` 关键字：修饰数据表示不可变，修饰方法表示不可覆写，修饰类表示不可继承。
- 代理（delegation）介于组合与继承之间：持有对象并暴露与被代理类相同的接口。
- 继承是"白盒复用"，组合是"黑盒复用"；前者耦合更强。

---

## 第八章 多态

多态通过分离做什么和怎么做，从另一角度将接口和实现分离开来。多态不但能够改善代码的组织结构和可读性，还能够创建可扩展的程序——即无论在项目最初创建时还是需要添加新功能时都可以"生长"的程序。

要点提炼：

- 多态的三个必要条件：继承（或接口实现）、方法覆写、向上转型。**方法调用与实际对象类型绑定**（动态绑定 / 后期绑定）。
- Java 中除 `static`、`final`（含 `private`）方法外，其余方法都是动态绑定的。
- 字段与静态方法**不具有多态性**：字段访问在编译期按引用类型决定。
- 构造器内调用被覆写方法很危险，此时子类字段尚未初始化。
- 协变返回类型（Java 5 起）允许覆写方法返回更具体的子类型。
- 多态让调用方只依赖基类/接口，新增实现类无需修改调用方代码——这就是"可扩展"的来源。

---

## 第九章 接口

接口和内部类为我们提供了一种将接口与实现分离的更加结构化的方法。

这种机制在编程语言中并不通用。例如，C++ 对这些概念只有间接的支持。在 Java 中存在语言关键字这个事实表明人们认为这些思想是很重要的，以至于要提供对它们的直接支持。

要点提炼：

- `interface` 是一组方法声明的集合，本身不能直接实例化；实现类用 `implements` 声明。
- 一个类可以实现多个接口（弥补了单继承的不足），但只能继承一个类。
- 接口中的方法默认是 `public abstract`，字段默认是 `public static final`（即常量）。
- "完全解耦"：接口可以出现在参数、返回值、字段等任何"类型"出现的位置，从而把使用方与实现方彻底分开。
- 接口是理想的"策略"载体：把会变化的行为抽成接口，运行时注入不同实现。
- Java 8 起接口可以有 `default` 与 `static` 方法（Java 9 起还有 `private` 方法）；Java 17 起支持 `sealed` 接口限定实现类集合——以具体版本为准。

---

## 第十章 内部类

可以将一个类的定义放在另一个类的定义内部，这就是内部类。

内部类是一种非常有用的特性，因为它允许你把一些逻辑相关的类组织在一起，并控制位于内部的类的可视性。然后必须要了解，内部类与组合是完全不同的概念，这一点很重要。

要点提炼：

- 内部类（inner class）能访问外围类（outer class）的所有成员，**包括 `private` 成员**；这是内部类最大的价值。
- 非静态内部类（成员内部类）隐式持有一个外围类对象的引用，因此**创建它之前必须先有外围类实例**。
- 静态嵌套类（`static class`）不持有外围类引用，行为上等同普通顶层类，只是命名空间被收拢。
- 局部内部类在方法内定义，匿名内部类常用于"一次性"的接口实现（Java 8 起常被 Lambda 取代）。
- 内部类可用于实现"工厂方法"、迭代器、事件监听器等场景；它与组合不同：组合是"有一个对象"，内部类是"类定义被嵌套"，访问权限与作用域完全不同。

---

```mermaid
classDiagram
    class Shape {
        <<abstract>>
        +area() double
    }
    class Circle {
        -double r
        +area() double
    }
    class Rect {
        -double w
        -double h
        +area() double
    }
    class Drawable {
        <<interface>>
        +draw() void
    }
    class Canvas {
        -List~Drawable~ items
        +add(Drawable d) void
    }
    Shape <|-- Circle
    Shape <|-- Rect
    Drawable <|.. Circle
    Drawable <|.. Rect
    Canvas o-- Drawable : 组合（has-a）
    note for Canvas "调用方只依赖 Drawable 接口<br/>新增图形无需改 Canvas —— 这就是可扩展"
```

图解说明：

- 这张图把第 6～10 章串成一体：访问控制决定字段对谁可见，继承与接口决定类型关系，组合决定对象之间怎么协作。
- **多态**体现在 `Canvas` 只持有 `Drawable`：运行时实际调用哪个 `draw()` 由对象真实类型决定，调用方代码不需要改。
- **组合优于继承**体现在 `Canvas` 用「有一个」而非「是一个」：想复用绘制能力不需要继承 `Drawable` 的实现，耦合更弱。

## 第十一章 持有对象

通常，程序只有在运行时才知道要创建新对象。在此之前，不会知道所需要对象的数量，甚至不知道确切的类型。为解决这个普遍的编程问题，需要在任意时刻和任意位置创建任意数量的对象。所以，就不能依靠创建命名的引用来持有一个对象，因为你不知道实际上会需要多少这样的引用。

要点提炼：

- Java 容器类库（Collections Framework）分为两大类：`Collection`（`List`、`Set`、`Queue`）与 `Map`（键值对，不属于 `Collection`）。
- `List`：按插入顺序保存，可重复（`ArrayList` 随机访问快，`LinkedList` 增删快）。
- `Set`：元素唯一（`HashSet`、`LinkedHashSet`、`TreeSet` 排序）。
- `Map`：键唯一（`HashMap`、`LinkedHashMap`、`TreeMap`、`ConcurrentHashMap`）。
- `Queue` / `Deque`：先进先出 / 双端队列，`PriorityQueue` 按优先级出队。
- 迭代器（`Iterator`）统一了遍历方式，把"容器结构"与"遍历算法"解耦。
- **泛型与类型安全**：容器应始终指定泛型参数，避免 `Object` 带来的强制转换与运行时错误（Java 5 起）。
- 遗留容器（`Vector`、`Hashtable`、`Stack`）是同步的但性能较差，新代码应优先使用 `java.util.concurrent` 中的并发容器。

---

```mermaid
classDiagram
    class Iterable~T~ {
        <<interface>>
        +iterator() Iterator~T~
    }
    class Collection~T~ {
        <<interface>>
    }
    class List~T~ {
        <<interface>>
    }
    class Set~T~ {
        <<interface>>
    }
    class Queue~T~ {
        <<interface>>
    }
    class Map~K,V~ {
        <<interface>>
    }
    class ArrayList~T~
    class LinkedList~T~
    class HashSet~T~
    class TreeSet~T~
    class HashMap~K,V~
    class TreeMap~K,V~
    Iterable~T~ <|-- Collection~T~
    Collection~T~ <|-- List~T~
    Collection~T~ <|-- Set~T~
    Collection~T~ <|-- Queue~T~
    List~T~ <|.. ArrayList~T~
    List~T~ <|.. LinkedList~T~
    Set~T~ <|.. HashSet~T~
    Set~T~ <|.. TreeSet~T~
    Queue~T~ <|.. LinkedList~T~
    Map~K,V~ <|.. HashMap~K,V~
    Map~K,V~ <|.. TreeMap~K,V~
    note for Map~K,V~ "Map 不属于 Collection<br/>是独立的键值对体系"
```

图解说明：

- 容器框架的分层很清晰：`Iterable` → `Collection` → `List`/`Set`/`Queue` 三支，`Map` 因为不提供「集合语义」而独立在体系之外。
- 选型只需问三个问题：要顺序吗（`List`）、要唯一吗（`Set`）、要按键取值吗（`Map`），再叠加排序/插入顺序/并发等需求。
- 泛型参数贯穿整张图（`List<T>`），它把类型错误从运行期提前到编译期，是第 15 章泛型的直接应用场景。

## 第十二章 通过异常处理错误

发现错误的理想时机是在编译阶段，也就是在你试图运行程序之前。然而，编译期间并不能找出所有的错误，余下的问题必须在运行期间解决。这就需要错误源能通过某种方式，把适当的信息传递给某个接收者——该接收者将知道如何正确处理这个问题。

要点提炼：

- Java 的异常处理是语言级机制：抛出（`throw`）、捕获（`try-catch`）、声明（`throws`）、finally 清理。
- 异常体系：所有异常都继承自 `Throwable`，下分 `Error`（JVM 级严重错误，通常不捕获）与 `Exception`；`Exception` 又分为受检异常（checked）与非受检异常（`RuntimeException` 及其子类）。
- **受检异常**必须在编译期处理（catch 或 throws），适合"调用方有合理恢复手段"的场景；**非受检异常**用于编程错误（空指针、越界、非法参数）。
- 只在真正能处理问题的地方 catch；不要用 `catch (Exception e)` 吞掉异常后什么都不做。
- 异常链（`initCause` / 带 cause 的构造器）保留原始异常信息，是排查根因的关键。
- Java 7 起支持多重 catch（`catch (A | B e)`）与 try-with-resources 自动关闭；`finally` 中的 `return` 会吞掉异常，应避免。

---

```text
异常体系与「要不要 catch」的判断

                    Throwable
                    /       \
              Error            Exception
         (JVM 级严重错误)      /        \
         OutOfMemoryError   受检异常    RuntimeException（非受检）
         StackOverflowError  IOException   ├─ NullPointerException
                             SQLException  ├─ IndexOutOfBoundsException
                             (必须 catch   ├─ ClassCastException
                              或 throws)   └─ IllegalArgumentException

  编译期强制处理？   ✗ 不强制          ✓ 强制            ✗ 不强制
  典型处理方式      不捕获，直接崩     catch 或 throws   修代码，而不是 catch
```

图解说明：

- 判断「该不该 catch」先看分支：**Error 不捕获**（通常无恢复手段），**受检异常必须处理**（调用方有恢复能力），**非受检异常应修代码**。
- 吞异常（`catch (Exception e) {}`）会让根因丢失，必须处理时至少保留异常链（`initCause` 或带 cause 的构造器）。
- `finally` 中写 `return` 会吞掉 try 块里抛出的异常，是常见但极隐蔽的坑；资源关闭应交给 try-with-resources。

## 第十三章 字符串

可以证明，字符串操作是计算机程序设计中最常见的行为。尤其是在 Java 大展拳脚的 Web 系统中更是如此。

要点提炼：

- `String` 对象**不可变（immutable）**，所有"修改"方法都返回新对象。这带来了安全性、缓存（字符串常量池）与线程安全。
- `StringBuilder`（非线程安全）与 `StringBuffer`（线程安全）用于频繁拼接，避免大量中间 `String` 对象。
- 不可变带来的代价：每次 `+` 拼接都可能产生新对象，循环内拼接务必使用 `StringBuilder`。
- `String.format()` / `printf()` 用于格式化输出；Java 15 起提供 `formatted()`、`String.strip()`、`repeat()` 等增强方法（以具体版本为准）。
- 正则表达式（`java.util.regex`）通过 `Pattern` + `Matcher` 使用；`String.matches`、`split`、`replaceAll` 是便捷入口。
- `String.intern()` 把字符串放入常量池，多用于减少重复字符串的内存占用。

---

## 第十四章 类型信息

运行时类型信息使得你可以在程序运行时发现和使用类型信息。它使你从只能在编译期执行面向类型的操作的禁锢中解脱了出来，并且可以使用某些非常强大的程序。主要通过两种方式：一种是"传统的"RTTI，它假定我们在编译时已经知道了所有的类型；另一种是"反射"机制，它允许我们在运行时发现和使用类的信息。

要点提炼：

- **RTTI（Run-Time Type Identification）**：`instanceof`、`getClass()`、向下转型，编译器已知道类型层次。
- **反射（Reflection）**：`Class` 对象、`Method`、`Field`、`Constructor`，可在运行时加载类、创建对象、调用方法、读写字段。
- `Class` 对象是类型的运行时表示，通过 `Class.forName()`、`obj.getClass()`、`Type.class` 三种方式获取。
- 反射是框架（IoC、AOP、序列化、ORM、测试工具）的基石，但代价较高：失去编译期检查、性能较差、容易绕过访问控制。
- `Class.forName()` 与类加载器（`ClassLoader`）密切相关：`ClassLoader` 负责把字节码读入 JVM，是"热加载""隔离部署"的基础。
- 动态代理（`java.lang.reflect.Proxy` / `InvocationHandler`，以及 CGLIB 字节码生成）是 AOP 的典型实现方式。

---

## 第十五章 泛型

泛型实现了参数化类型的概念，使代码可以应用于多种类型。"泛型"这个术语的意思是："适用于许多许多的类型"。泛型在编程语言中出现时，其最初的目的是希望类或方法能够具备最广泛的表达能力。如何做到这一点呢，正是通过解耦类或方法与所使用的类型之间的约束。

要点提炼：

- 泛型（Java 5 起）把类型作为参数传递：`List<String>` 声明"只能放 String"，把类型错误从运行期提前到编译期。
- **类型擦除（type erasure）**：Java 泛型只在编译期存在，运行时被擦除为上界（默认 `Object`），因此 `List<String>` 与 `List<Integer>` 运行时是同一个类。
- 擦除带来的限制：不能 `new T()`、不能 `T[]` 直接创建、不能对泛型参数做 `instanceof`、静态字段不能用类型参数。
- 通配符：`? extends T`（上界，生产者/只读）、`? super T`（下界，消费者/只写），即 PECS 原则（Producer Extends, Consumer Super）。
- 泛型方法独立于类的泛型参数，可以是静态的；类型推断让调用更简洁。
- 泛型让"容器"与"算法"真正做到与具体类型解耦，是现代 Java 集合框架与函数式编程的基础。

---

## 第十六章 数组

数组与其他类型的容器之间的区别有三方面：效率、类型和保存基本类型的能力。在 Java 中，数组是一种效率最高的存储和随机访问对象引用序列的方式。数组就是一个简单的线性序列，这使得元素访问非常快速。但是为这种速度所付出的代价是数组对象的大小被固定，并且在其生命周期中不可改变。

要点提要：

- 数组是**固定长度**的线性序列，索引从 0 开始，越界抛 `ArrayIndexOutOfBoundsException`。
- 数组是对象：`.length` 是字段而非方法；数组变量是引用，可为 `null`。
- 多维数组其实是"数组的数组"，各行长度可以不同。
- 数组可以保存基本类型（`int[]`），而泛型容器只能保存对象（需装箱），这是数组相对容器的一大优势。
- `Arrays` 工具类提供 `sort`、`fill`、`copyOf`、`asList`、`toString`、`deepToString` 等静态方法；`System.arraycopy()` 用于高效复制。
- `Arrays.asList()` 返回的是固定长度的视图，不能增删；`Collections.addAll()` 往容器批量添加更常用。

---

## 第十七章 容器深入研究

在对容器有了更加完备的了解之后，你将学习散列机制是如何工作的，以及在使用散列容器时怎样编写 hashCode() 和 equals() 方法。你还将学习为什么某些容器会有不同版本的实现，以及怎样在它们之间进行选择。

要点提炼：

- **散列（hash）**：把对象映射到桶位。`HashMap`/`HashSet` 依赖 `hashCode()` 定位桶、`equals()` 判定同一元素。
- 覆写 `equals()` 必须同时覆写 `hashCode()`，且满足：相等对象哈希值必须相等；不相等对象哈希值最好不同（减少冲突）。
- `hashCode()` 计算不应太慢，也应避免随对象可变状态变化（放进 `HashMap` 的键若改变参与哈希的字段，将可能"找不到"）。
- 容量与负载因子（load factor）决定扩容时机；JDK 8 起 `HashMap` 在桶冲突严重时会把链表转为红黑树。
- 选择容器：需要随机访问 → `ArrayList`；需要有序 → `TreeMap`/`TreeSet`；需要插入顺序 → `LinkedHashMap`；需要并发 → `ConcurrentHashMap`/`CopyOnWriteArrayList`；需要阻塞 → `BlockingQueue`。
- `Collections` 工具类提供 `unmodifiableList`（不可变视图）、`synchronizedList`（同步包装）、`emptyList`、`singletonList` 等。

---

## 第十八章 Java I/O 系统

Java 类库的设计者通过创建大量的类来解决输入/输出（I/O）的难题。一开始，可能会对 Java I/O 系统提供了如此多的类而感到不知所措（具有讽刺意味的是，Java I/O 设计的初衷是为了避免过多的类）。

要点提炼：

- I/O 分为**字节流**（`InputStream`/`OutputStream`，处理二进制）与**字符流**（`Reader`/`Writer`，处理文本，内部处理字符编码）。
- "装饰器模式"是 I/O 设计的核心：用一个类包裹另一个类以附加能力（如 `BufferedInputStream` 加缓冲、`DataInputStream` 加基本类型读写）。
- **适配器**：`InputStreamReader` / `OutputStreamWriter` 把字节流转换成字符流（并指定字符集）。
- 缓冲区（`BufferedReader.readLine()`、`BufferedWriter`）能显著减少系统调用次数，是性能优化的第一步。
- `java.nio`（New I/O）提供 `Channel`、`Buffer`、`Selector`，支持非阻塞与多路复用，是高性能网络编程的基础；Java 7 起 NIO.2 引入 `Path`/`Files` 与 `FileVisitor`，让文件操作更简洁。
- 务必显式指定字符集（`StandardCharsets.UTF_8`），不要依赖平台默认编码；用 try-with-resources 保证流被关闭。

---

## 第十九章 枚举类型

关键字 enum 可以将一组具名的值的有限集合创建为一种新的类型，而这些具名的值可以作为常规的程序组件使用。这是一种非常有用的功能。

要点提炼：

- `enum` 编译后是一个继承 `java.lang.Enum` 的 `final` 类，每个枚举常量都是该类的静态实例；`values()`、`ordinal()`、`name()`、`valueOf()` 是内建方法。
- 枚举类型是类型安全的常量，天然支持 `switch`（Java 14 之前的传统 `switch` 中 `case` 写枚举常量名即可）。
- 枚举可以有自己的构造器、字段和方法，也可以为每个常量覆写方法（常量特定方法）。
- `EnumSet` / `EnumMap` 是针对枚举优化的高性能容器。
- 枚举是实现**单例**的最简洁安全方式（序列化安全、反射安全）。
- 相比 `public static final int` 常量，枚举可读性更好、可附加元信息、编译器可做穷尽性检查。

---

## 第二十章 注解

注解（也被称为元数据）为我们在代码中添加信息提供了一种形式化的方法，使我们可以在稍后某个时刻非常方便地使用这些数据。

要点提炼：

- 注解本身不直接改变程序行为，需要**注解处理器**（编译期，如 Lombok、MapStruct）或**反射**（运行期，如 Spring、JPA）读取并处理它。
- 标准元注解：`@Target`（作用位置）、`@Retention`（保留策略：`SOURCE`/`CLASS`/`RUNTIME`）、`@Documented`、`@Inherited`、`@Repeatable`（Java 8 起）。
- Java 5 起内置 `@Override`、`@Deprecated`、`@SuppressWarnings`；Java 7 起有 `@SafeVarargs`；Java 8 起有 `@FunctionalInterface`。
- 定义注解用 `@interface`，成员以"无参方法"形式声明，可设默认值。
- 注解是"把框架约定写进代码"的方式：把散落在 XML/配置中的元信息内聚到代码里，同时保持可声明式编程。

---

## 第二十一章 并发

编程问题中相当大的一部分都可以通过使用顺序编程来解决。然而，对于某些问题，如果能够并行地执行程序中的多个部分，则会变得非常方便甚至非常必要，因为这些部分要么看起来在并发地执行，要么多处理器环境下可以同时执行。

要点提炼：

- 区分**并发（concurrency，同时应对多件事）**与**并行（parallelism，同时做多件事）**。
- 线程基本操作：`Thread`/`Runnable`、启动与终止、优先级、守护线程（daemon）、`join()`、`ThreadLocal`。
- 共享资源竞争需要同步：`synchronized`（内置锁/监视器）、`volatile`（可见性，不保证原子性）、`Lock`（`ReentrantLock`）、原子类（`AtomicInteger` 等）。
- 线程状态与协作：`wait()`/`notify()`/`notifyAll()`、`Condition`、`CountDownLatch`、`CyclicBarrier`、`Semaphore`。
- `Executor` 框架与线程池（`Executors`、拒绝策略、`ThreadPoolExecutor` 参数）是生产环境的推荐做法；`Future`/`CompletableFuture` 用于异步结果（Java 8 起）。
- 并发容器（`ConcurrentHashMap`、`BlockingQueue`、`CopyOnWriteArrayList`）优于"容器 + synchronized"。
- 并发的核心难点是**原子性与可见性**以及**死锁**；应尽量减少共享可变状态（不可变对象、线程封闭）。

---

```mermaid
flowchart LR
    subgraph T["线程基本操作"]
        A1[Thread / Runnable]
        A2[守护线程 daemon]
        A3[join / ThreadLocal]
    end
    subgraph S["共享资源安全"]
        B1[synchronized 内置锁]
        B2[volatile 可见性]
        B3[Lock / ReentrantLock]
        B4[AtomicXxx 原子类]
    end
    subgraph C["线程协作"]
        C1[wait / notify]
        C2[Condition]
        C3[CountDownLatch / CyclicBarrier / Semaphore]
    end
    subgraph P["规模化"]
        D1[Executor 线程池]
        D2[Future / CompletableFuture]
        D3[并发容器 ConcurrentHashMap / BlockingQueue]
    end
    T --> S --> C --> P
    P -.->|优先用高层抽象| T
```

图解说明：

- 学习顺序是自底向上的：先会创建线程，再解决竞争，再处理协作，最后才用线程池把前两层的复杂度封装掉。
- 生产环境的推荐做法是**直接用 `Executor` 与并发容器**，手写 `wait/notify` 与「容器 + synchronized」已不划算。
- 三个核心难点始终是原子性、可见性与死锁；减少共享可变状态（不可变对象、线程封闭）比加锁更有效。

## 第二十二章 图形化用户界面

设计中要遵循一条基本原则是："让简单的事情变得容易，让困难的事情变得可行。"

要点提炼：

- Java GUI 的两条技术路线：AWT（依赖本地组件，重量级）与 Swing（纯 Java 绘制，轻量级、跨平台一致）；Java 8 起还引入了 JavaFX。
- Swing 的核心概念是**组件（Component）**与**容器（Container）**，布局管理器（`FlowLayout`、`BorderLayout`、`GridLayout`、`GridBagLayout`）负责决定组件摆放。
- 事件模型是"观察者/监听器"模式：注册 `Listener`，由 EDT（事件分发线程）回调。
- **所有界面更新都应在 EDT 上执行**；耗时操作要放到工作线程，否则界面会卡死（SwingWorker 是常用方案）。
- 现代 Java 服务端开发中，Swing/AWT 更多用于桌面工具与可视化程序，Web 前端已成为主流；但理解其事件驱动模型对学习响应式编程很有帮助。

---

## 小结

《Java 编程思想》的价值不在于罗列 API，而在于反复强调几条设计原则：

1. **一切都是对象**：用对象与类型建模问题域。
2. **接口与实现分离**：通过访问控制、接口、多态把"会变的"和"不变的"隔开。
3. **组合优于继承**：优先用组合与接口，谨慎使用继承实现复用。
4. **让编译器帮你**：用泛型、枚举、注解把错误提前到编译期。
5. **显式处理错误与资源**：异常不是控制流，但必须被认真处理；资源必须被关闭。
6. **按需选型**：容器、I/O、并发各有多种实现，理解其原理才能选对。

后续各章的详细笔记将围绕这些主线展开。

---

## 常见问题与注意事项

- **版本差异**：原书第四版对应 Java 5/6，与现在的 Java 8/11/17/21 有明显差异。阅读时注意：泛型擦除、`@Override` 规则、接口默认方法、Lambda、`var`、`switch` 表达式、`sealed`、`record` 等特性需以具体版本为准。
- **示例代码不要照抄**：原书部分示例（如 `new Integer()`、`finalize()`、无泛型的容器）已不推荐，甚至在新版本中被废弃。
- **原书的"陷阱"章节依然有效**：操作符优先级、自动类型提升、构造器内调用多态方法、异常吞掉等问题至今仍是常见 bug 来源。
- **建议配合官方文档与 JDK 源码**一起读，尤其是容器与并发章节，直接看 `HashMap`、`ThreadPoolExecutor` 的实现收获更大。

## 相关笔记

- [java-java编程思想-第一章 对象导论](think-in-java-ch1-object-introduction.md)
- [jvm-远程监控](../java-notes/jvm-remote-monitoring.md)
- [jvm字节码指令集](../java-notes/jvm-bytecode-instructions.md)
- [jvm组成](../java-notes/jvm-components.md)
- [class文件中的各组成字段简单说明](../jvm-notes/class-file-fields.md)
