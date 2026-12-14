---
title: Java<Java编程思想：第一章 对象导论>
notebook: 专业技能
section: Java-Think in Java
source: OneNote 本地全文索引导出
---

# Java<Java编程思想：第一章 对象导论>

## 一、说明

本笔记对应《Java 编程思想》（Think in Java，Bruce Eckel 著）第一章"对象导论（Introduction to Objects）"的学习整理。原笔记摘录了本章开篇的两段话：

> "我们之所以将自然界分解，组织成各种概念，并按其含义分类，主要是因为我们是整个口语交流社会共同遵守的协定的参与者，这个协定以语言的形式固定下来……除非赞成这个协定中规定的有关语言信息的组织和分类，否则我们根本无法交流。"

> 计算机革命起源于机器，因此，编程语言的产生也始于对机器的模仿。

这两段话是全章的引子：前者点出"抽象与分类是人类语言的固有机制，编程语言只是这种机制的延伸"；后者点出"编程语言的发展史就是抽象层级不断提高的历史"。下面按原书脉络，把第一章的核心内容整理成完整的读书笔记。

## 二、抽象的进步：为什么要面向对象

所有编程语言都提供**抽象（abstraction）**机制。抽象的层次决定了语言的表达能力：

1. **机器语言/汇编**：直接操作底层机器（寄存器、内存地址），抽象在"机器"层面。人必须以机器的方式思考。
2. **过程式语言（如 C）**：抽象到"汇编语言的低级参考结构"，解决的是"跨平台汇编"，但程序员仍然要在"计算机结构"与"待解决问题"之间建立关联，程序由"在计算机上执行的指令"构成。
3. **面向对象语言（OOP）**：把抽象层次再提高一级，允许程序员**在问题空间（problem space）的元素与解空间（solution space）的对象之间建立一对一的映射**——即"程序是一组对象之间相互发送消息的集合"。

Alan Kay 总结的 Smalltalk 五个基本特征，可以看作纯粹的 OOP 定义：

1. **万物皆对象**：把问题空间中的概念（狗、账单、服务）表示为程序中的对象。
2. **程序是对象的集合**：对象之间通过发送消息来协作，告知彼此要做什么。
3. **每个对象都有自己的、由其他对象构成的存储**：通过封装（组合）现有对象来构造新对象，而不是从零开始。
4. **每个对象都有其类型（type）**："每个对象都是某个类的实例"，类是类型的同义词，最重要的区别是"类"强调实现、"类型"强调接口。
5. **某一特定类型的所有对象都可以接收相同的消息**：这是理解 OOP 的关键——可替代性（substitutability）。圆形对象、方形对象都可以接收"画自己"的消息，代码无需区分具体类型（这正是多态的基础）。

对象的三要素可以概括为：**状态（state，成员变量/域）、行为（behavior，方法）、标识（identity，内存中唯一的地址）**。

## 三、对象导论中的核心概念

### 3.1 接口（Interface）与实现（Implementation）

- **接口**确定了对象能够发出的**请求（request）**集合，即"你能对这个对象做什么"。
- **实现**则是满足这些请求的**代码与隐藏数据**，即"这个对象实际怎么做"。
- 类型与接口的关系：类 = 数据 + 行为，对外暴露的抽象边界是接口；使用者和实现者因此被分离——使用者只依赖接口，实现者可以自由修改内部实现（只要接口不变）。这就是封装（information hiding，信息隐藏）带来的价值。

### 3.2 封装、复用：组合与继承

代码复用是 OOP 的基本动机之一，复用的两种基本方式：

- **组合（composition）**：把现有类作为新类的成员变量，"has-a"（有一个）关系，最常用、最灵活。
- **继承（inheritance）**：以现有类为基础克隆出新类并修改/扩展，"is-a"（是一个）关系。新类包含父类的所有成员（private 成员被隐藏但确实存在）。

继承中最关键的问题：**新类与基类的"接口"如何处理**，有三种选择：

1. **完全覆写（override）**：子类完全替换父类方法的实现，此时可以是完全的"is-a"关系。
2. **添加新方法（extends）**：子类在父类接口基础上增加新接口，形成"is-like-a"（像一个）关系，但子类无法被当作纯父类使用。
3. **同时覆写与添加**：上述两者结合。

### 3.3 多态：Java 的三大特性之一

封装（encapsulation）、继承（inheritance）、多态（polymorphism）通常被称为 OOP 三大特性：

- **封装**：把数据与方法绑定在类中，控制访问级别，隐藏实现细节。
- **继承**：建立类型层次，实现代码复用与"可替代性"。
- **多态（动态绑定/后期绑定，late binding）**：把一个对象当作它的基类对待时，调用被覆写的方法，实际执行的仍是**具体类型**的版本。这一机制在编译期无法确定，只能在运行期确定，故称动态绑定。

```java
// 多态示例：面向基类编程，新增形状时无需修改 doSomething()
class Shape {
    void draw() { System.out.println("Shape.draw()"); }
}
class Circle extends Shape {
    @Override void draw() { System.out.println("Circle.draw()"); }
}
class Square extends Shape {
    @Override void draw() { System.out.println("Square.draw()"); }
}

public class Demo {
    // 方法接受 Shape，实际传入 Circle/Square 都可以（可替代性）
    static void doSomething(Shape s) { s.draw(); }
    public static void main(String[] args) {
        doSomething(new Circle()); // 输出：Circle.draw()
        doSomething(new Square()); // 输出：Square.draw()
    }
}
```

输出说明：`doSomething()` 接收的形参是 `Shape`，但运行时通过动态绑定调用了各自子类的 `draw()`。这就是"某一特定类型的所有对象都可以接收相同的消息"带来的可扩展性——增加新类型不改调用方代码（与设计模式中的开闭原则一脉相承）。

### 3.4 单根继承结构与容器

Java 与 C++ 等语言的一个重要区别：

- **单根继承结构（single rooted hierarchy）**：Java 中所有类最终都继承自单一基类 `Object`。好处是：所有对象都具备一组基本能力（`toString()`、`equals()`、`hashCode()` 等）；容器（集合）可以放心地持有任何对象；垃圾回收的实现也因统一的类型信息而简单得多。
- **容器/集合（collections）**：在不知道对象数量与生命周期时，用容器（List、Map、Set 等）动态持有对象。不同容器有不同开销与行为（如 ArrayList 与 LinkedList 的插入/随机访问性能差异），应根据需求选择；泛型（generics，Java 5 引入）让容器在编译期指定元素类型，把类型错误从运行期提前到编译期。

### 3.5 对象的生命周期：创建与销毁

- **创建**：Java 采用动态内存分配，对象用 `new` 在**堆（heap）**上创建，生命周期可以超出创建它的作用域（作用域内可以传递引用）。
- **销毁与垃圾回收（Garbage Collection，GC）**：Java 程序员不直接释放内存。GC 的基本逻辑是：从存活对象引用出发追溯，发现"死对象"（不可达对象）就回收其内存。GC 的存在大幅降低了内存泄漏与悬空指针一类的问题，这是 Java 与 C++（需手工 `delete`，或依赖智能指针）的重要差异。
- 另一方面，对象占用的**非内存资源**（文件句柄、数据库连接、套接字等）GC 不负责，需要程序员显式释放（如 `close()`，配合 try-with-resources）。

### 3.6 异常处理

异常（exception）把"错误发生后怎么办"从主逻辑中剥离出来：

- 异常是一种对象，从出错地点被"抛出（throw）"，由恰当的异常处理器"捕获（catch）"。
- 异常提供了一条从错误发生点可靠传播到处理点的通道，使错误处理代码不再与正常流程纠缠，也不依赖各种返回值检查约定。
- Java 强制检查型异常（checked exception）必须声明或捕获，这是它与 C++ 异常模型的重要差别。

## 四、程序结构与 Java 技术栈

第一章还交代了 Java 程序的组织方式与技术版图：

- **类与源文件**：Java 源代码存放在 `.java` 文件中，编译后生成 `.class`（字节码）文件；一个 `.java` 文件中只能有一个与文件同名的 public 类。
- **包（package）**：用包名组织类库，形成命名空间，避免类名冲突；约定包名用域名倒序（如 `com.example.util`）保证全球唯一。
- **构建与复用单元**：类库的复用与分发以 JAR（Java ARchive）为单位，导入类时使用 `import` 语句。
- **Java 技术体系**：JVM（Java 虚拟机，"一次编写、到处运行"的基础）、JDK（开发工具包）、JRE（运行环境）、JIT（即时编译器，把热点字节码编译为本地机器码提升性能）等概念在后续章节展开，第一章只建立整体印象。
- **C/S 与 Web 编程**：传统客户端/服务器架构中，服务器负责集中管理与数据存储；Web 演进出"瘦客户端"模式，浏览器成为通用客户端，服务端系统（ servlet/JSP 时代到今天的各种框架）承接业务逻辑——这些是 Java 在企业级市场长盛的背景。

## 五、阅读第一章的收获与思考

1. **第一章不教语法，教"世界观"**：它的任务是回答"OOP 为什么长成这样"——把语言的每个设计（单根继承、GC、动态绑定、异常）都放在"提高抽象层级、降低复杂度"的框架下解释。
2. **开篇引文的含义**：语言（自然语言也好，编程语言也好）本质是共同体约定的"分类协定"。面向对象编程之所以自然，是因为"分类"本就是人类思维的原生方式；面向对象只是把这种分类能力正式化到了程序语言里。
3. **"计算机革命起源于机器，编程语言始于对机器的模仿"**：这句点出了抽象演进的起点——早期语言服务于机器，现代语言服务于问题域。每学一门新语言，都可以问一句：它把抽象提高到了哪一层？它让程序员不再操心什么？
4. **面向接口思考**：从"对对象发消息"的视角设计程序（先想清楚"请求集合"即接口，再考虑实现），是贯穿全书乃至整个 Java 生态（接口驱动、依赖注入、面向切面）的思想底色。

## 六、概念对照练习：用第一章概念分析一段真实代码

为把概念落到代码上，下面用一段贴近业务的小程序对照第一章的各个概念：

```java
import java.util.ArrayList;
import java.util.List;

// 1. 接口：定义"请求集合"——对支付对象能做什么
interface Payment {
    void pay(int amountCents);   // 金额用"分"避免浮点误差
}

// 2. 实现：接口背后的"实现与隐藏数据"
class AliPay implements Payment {
    @Override
    public void pay(int amountCents) {
        System.out.println("AliPay: " + amountCents + " 分");
    }
}

class WechatPay implements Payment {
    @Override
    public void pay(int amountCents) {
        System.out.println("WechatPay: " + amountCents + " 分");
    }
}

// 3. 组合（has-a）：订单"有一个"支付渠道
class Order {
    private final Payment payment;                 // 面向接口编程
    private final List<String> items = new ArrayList<>(); // 容器持有对象
    Order(Payment payment) { this.payment = payment; }    // 依赖注入雏形
    void checkout(int cents) { payment.pay(cents); }      // 消息传递
}

public class App {
    public static void main(String[] args) {
        Order a = new Order(new AliPay());
        Order b = new Order(new WechatPay());
        a.checkout(9900);  // 输出：AliPay: 9900 分
        b.checkout(5800);  // 输出：WechatPay: 5800 分
    }
}
```

输出说明：`Order` 只认识 `Payment` 接口，运行时通过动态绑定分别执行 `AliPay`/`WechatPay` 的实现——这正是第一章"可替代性"与多态的日常形态。

对照关系：

| 第一章概念 | 代码中的体现 |
| --- | --- |
| 万物皆对象 | 渠道、订单都被建模为对象 |
| 程序是对象间发消息 | `checkout()` 调用 `payment.pay()` |
| 组合（has-a） | `Order` 持有 `Payment` 成员 |
| 接口与实现分离 | `Payment` 定义请求集合，两个类各自实现 |
| 多态/动态绑定 | 同一行 `payment.pay()` 执行不同版本 |
| 容器 | `List<String> items` 动态持有对象 |
| 单根继承 | 一切类最终都是 `Object` 的子类 |

这段代码也说明了第一章思想的当代延续：**依赖注入框架、面向接口的分层架构，本质上都是"接口与实现分离 + 多态可替代"的工程化放大**。

## 七、小结

- 第一章《对象导论》是全书的纲领：编程语言的历史是**抽象层级不断提高**的历史，OOP 允许在问题空间与解空间之间建立直观映射。
- 纯粹 OOP 的五个特征（万物皆对象、程序即对象协作、对象由对象组合而成、对象有类型、同类型对象接收相同消息）是理解 Java 一切机制的起点。
- 核心概念链：**接口决定"能做什么"，实现决定"怎么做"，封装隐藏实现；组合（has-a）与继承（is-a/is-like-a）支撑复用；动态绑定实现多态；单根继承（Object）与容器、泛型、垃圾回收、异常处理共同构成 Java 的安全网**。
- 学习建议：读完第一章不必急于抠细节，先建立"程序 = 一组相互发消息的服务对象"的心智模型，后续章节（一切皆对象、初始化与清理、复用、多态、接口）都是对这章概念的展开与落实。

## 相关笔记

- [java-java编程思想](think-in-java.md)
- [jvm-远程监控](../java-notes/jvm-remote-monitoring.md)
- [jvm字节码指令集](../java-notes/jvm-bytecode-instructions.md)
- [jvm组成](../java-notes/jvm-components.md)
- [class文件中的各组成字段简单说明](../jvm-notes/class-file-fields.md)
