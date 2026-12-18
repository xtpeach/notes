---
title: JVM内存划分
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# JVM内存划分

JVM内存划分

> **一句话**：回答「JVM 内存怎么划分」必须先分清三种视角——规范视角（运行时数据区）、实现视角（HotSpot 的分代与元空间）、排错视角（OOM 报的是哪块），三者混着说就一定会乱。

## 一、原笔记的核心要点

原文记录了两条要点：

> JVM内存分为操作数栈、局部变量表、Java堆、常量池、方法区

> 常量池是Java字节码文件中比较重要的概念，是整个Java类的核心所在，因为常量池中记录了一个Java类的所有成员变量、成员方法和静态方法、构造函数等全部信息，包括变量名、方法名、访问标识、类型信息等。

这两条要点方向正确，但分类维度需要澄清：**操作数栈和局部变量表不是「JVM 内存区域」**，它们是**栈帧（Stack Frame）的组成部分**，位于「Java 虚拟机栈」这个内存区域之内，是线程私有的、方法调用级别的数据结构。JVM 规范的「运行时数据区」（Run-Time Data Areas）划分是另一套体系。下面把两个维度都讲清楚，并说明它们之间的对应关系。

## 二、背景：什么是「JVM 内存划分」

「JVM 内存划分」这个问题在面试和实践中被问得最多，但之所以容易答乱，是因为**不同的人说的「内存」不是同一个东西**。至少有三种常见视角：

| 视角 | 关注点 | 代表概念 |
| --- | --- | --- |
| **规范视角**（JVM Spec） | 抽象的运行时数据区 | 程序计数器、虚拟机栈、本地方法栈、堆、方法区 |
| **实现视角**（HotSpot） | 物理内存怎么落地 | 年轻代（Eden/Survivor）、老年代、元空间、代码缓存 |
| **排错视角** | OOM 报哪个区域 | Heap space、Metaspace、GC overhead limit exceeded、Direct buffer memory、unable to create native thread |

要回答清楚，必须先按**规范视角**定性（哪些区域线程私有、哪些共享、哪些会 OOM），再按**实现视角**落地（HotSpot 里具体叫什么、怎么配），最后用**排错视角**反向验证。

```mermaid
flowchart TD
    A["JVM 内存划分"] --> B["规范视角<br/>JVMS 定义"]
    A --> C["实现视角<br/>HotSpot 落地"]
    A --> D["排错视角<br/>OOM 报错"]
    B --> B1["程序计数器（线程私有）"]
    B --> B2["Java 虚拟机栈（线程私有）"]
    B --> B3["本地方法栈（线程私有）"]
    B --> B4["Java 堆（线程共享）"]
    B --> B5["方法区 + 运行时常量池（线程共享）"]
    C --> C1["年轻代 Eden / Survivor From / To"]
    C --> C2["老年代 Old Gen"]
    C --> C3["元空间 Metaspace（JDK 8+）"]
    C --> C4["Code Cache / 线程栈 / 直接内存"]
    D --> D1["Java heap space"]
    D --> D2["Metaspace / PermGen space"]
    D --> D3["Direct buffer memory"]
    D --> D4["unable to create native thread"]
    B4 --> C1
    B4 --> C2
    B5 --> C3
    C1 --> D1
    C2 --> D1
    C3 --> D2
    C4 --> D3
    B2 --> D4
```

图解说明：

- 三种视角是**同一件事的三个投影**：规范视角定性（谁私有、谁共享），实现视角定量（怎么配参数），排错视角反查（报错了看哪块）。
- 规范里的「方法区」在 HotSpot 里有两次落地：JDK 7 及更早的永久代（堆内）与 JDK 8+ 的元空间（堆外）。
- 排错视角是最实用的入口：**看到 OOM 文本 → 反推区域 → 找对应参数**，这条链路比死记区域列表更有用。

此外还有三个容易混淆的「内存」需要单独说明：

- **直接内存（Direct Memory）**：堆外内存，通过 `ByteBuffer.allocateDirect` 或 JNI 分配，不属于 JVM 运行时数据区，但受 `-XX:MaxDirectMemorySize` 约束，OOM 表现为 `Direct buffer memory`。
- **代码缓存（Code Cache）**：存放 JIT 编译后的本地机器码，HotSpot 中属于非堆区域。
- **JVM 自身开销**：GC 数据结构、符号表、字符串表、JIT 编译器本身的内存，都不在 `-Xmx` 里。

## 三、规范视角：运行时数据区

### 3.1 总览

```text
                    ┌─────────────────────────────────────────┐
                    │           JVM 进程内存                   │
                    ├───────────────────┬─────────────────────┤
   线程私有（每线程一份） │  程序计数器 PC      │                     │
                    │  Java 虚拟机栈     │  线程共享             │
                    │  本地方法栈       │  堆（Heap）           │
                    ├───────────────────┤  方法区（元空间）      │
                    │  （JDK 7-：永久代）  │                     │
                    └───────────────────┴─────────────────────┘
   堆外 / 非堆：直接内存、Code Cache、JVM 内部结构
```

### 3.2 程序计数器（Program Counter Register）

- **线程私有**，每个线程一份，生命周期与线程相同。
- 作用：记录当前线程正在执行的**字节码指令地址**（行号）。如果正在执行的是 **native 方法**，计数器值为空（undefined）。
- 这是唯一一个**规范中没有任何 `OutOfMemoryError` 情况**的区域（因为它只占一个 int 大小）。
- 为什么必须线程私有：JVM 的多线程是靠**时间片轮转 + 线程切换**实现的，切换后要能恢复到切换前的执行位置，就必须每个线程独立保存 PC。
- 实践意义：理解它有助于理解 `synchronized` 的偏向/轻量级锁（Mark Word 里存的是线程 ID，不是 PC）。

### 3.3 Java 虚拟机栈（Java Virtual Machine Stack）

- **线程私有**，生命周期与线程相同。
- **每次方法调用创建一个栈帧（Stack Frame）**，方法返回时栈帧出栈销毁。
- 栈深度有限：`-Xss` 控制每个线程的栈大小（默认值因平台与 JDK 版本而异，常见 512KB~1MB，**以具体版本为准**）。
- 异常：
  - 栈深度超过上限 → `java.lang.StackOverflowError`（典型：无限递归）。
  - 栈动态扩展时申请不到内存 → `OutOfMemoryError`（HotSpot 中栈大小固定，一般不出现这个，更多是创建线程失败：`unable to create native thread`）。

#### 栈帧的组成（这就是原笔记里「操作数栈、局部变量表」的归属）

```text
栈帧 Stack Frame
├── 局部变量表 Local Variable Table    ← 存参数与局部变量
├── 操作数栈 Operand Stack             ← 字节码运算的工作区
├── 动态链接 Dynamic Linking           ← 指向运行时常量池中本方法的符号引用
├── 方法返回地址 Return Address        ← 调用方 PC，异常时用异常表
└── 附加信息（调试信息等）
```

**（1）局部变量表（Local Variable Table）**

- 一个**槽位数组**，每个槽位（slot）在 32 位 JVM 上是 4 字节，64 位上是 8 字节。
- 存放：方法参数（`this` 隐式参数占 0 号槽，实例方法才有）、方法内定义的局部变量、以及**基本类型值与对象引用**（注意：存的是引用不是对象本身）。
- **slot 复用**：槽位数是 `max_locals`（编译期确定的），编译器会复用已离开作用域的变量的槽位。所以「局部变量表大小」不等于「源码里的变量个数」。
- **long 与 double 占两个槽位**（因为是 8 字节），这是 slot 复用的经典坑。
- 槽位编号示例：

```java
public int foo(int a, long b, String c) {
    int d = 1;
    // 槽位分配（实例方法）：
    // 0: this
    // 1: a (int)
    // 2-3: b (long，占两个槽)
    // 4: c (String 引用)
    // 5: d (int)
    return a + d;
}
```

```text
foo(int a, long b, String c) 的局部变量表（64 位 JVM，slot = 8 字节）

  slot 0 │ this      （实例方法隐式参数，静态方法没有这一项）
  slot 1 │ a  (int)  ──► 存的是 int 值本身
  slot 2 │ b  (long) ──► 占两个 slot（slot 2 + slot 3）
  slot 3 │ ↑（b 的高/后半部分）
  slot 4 │ c  (String) ──► 存的是引用（指向堆里的对象），不是对象本身
  slot 5 │ d  (int)

  操作数栈（同一个栈帧内，max_stack 由编译期确定）
  ┌───────────────┐
  │   栈顶  ▲     │  iadd / invokevirtual 从这里弹操作数
  │               │  运算结果压回这里
  │   栈底        │
  └───────────────┘
```

图解说明：

- 局部变量表是**编号的存储**，操作数栈是**匿名的临时存储**，两者同属一个栈帧，共同构成字节码的执行现场。
- `long` / `double` 占两个 slot 是 slot 复用的经典坑——算 `max_locals` 时必须按两个算。
- 局部变量表里存的是**引用**，对象本身在堆里；但只要引用还在，对象就是 GC Roots 可达的，不能被回收。

- **垃圾回收关联**：局部变量表是 GC Roots 的重要来源。局部变量持有一个对象引用，方法没返回前对象不可回收。这解释了为什么「方法内的局部变量会让对象提前晋升」——**逃逸分析**判定对象未逃逸时，JIT 可能做标量替换（把对象拆成字段分配到寄存器/栈上），从而完全避免堆分配。

**（2）操作数栈（Operand Stack）**

- 一个**后进先出（LIFO）**的栈，深度由编译期确定的 `max_stack` 决定。
- 作用：字节码指令的**工作区**。所有算术运算、方法传参、返回值传递都经过它。
- 例如 `int a = 1 + 2;`：

```text
iconst_1     // 压入 1        栈: [1]
iconst_2     // 压入 2        栈: [1, 2]
iadd         // 弹出两数相加  栈: [3]
istore_1     // 弹出存入槽1   栈: []
```

- 方法调用时：调用方把参数**依次压入操作数栈**，`invokevirtual`/`invokestatic` 等指令从栈顶弹出参数，被调用方法从自己的局部变量表读取；返回值再压回调用方的操作数栈。
- **操作数栈不是「内存区域」，而是栈帧里的数据结构**。它与局部变量表的关系是：局部变量表是「**命名/编号的存储**」，操作数栈是「**匿名的临时存储**」。

**（3）动态链接（Dynamic Linking）**

- 每个栈帧持有**指向运行时常量池中本方法所属符号引用的引用**。
- 作用：支持**动态链接（dynamic linking）**——方法调用指令里的符号引用（如 `#25 // Method java/io/PrintStream.println:(Ljava/lang/String;)V`）在运行期被解析为直接引用（方法入口地址或 vtable/itable 槽位）。
- 解析结果会**缓存**，所以同一个调用点在第二次调用时不需要重新查找。

**（4）方法返回地址（Return Address）**

- 正常返回：保存调用方调用点的下一条指令地址，方法执行 `return` 系列指令时恢复。
- 异常返回：栈帧里有**异常表（Exception Table）**，指明 `[start_pc, end_pc)` 范围内发生某类异常时跳到哪个 `handler_pc`。找不到处理器则栈帧出栈，把异常抛给上层调用者。

#### `-Xss` 的取值与影响

- 太小 → 递归深度浅，容易 `StackOverflowError`；**深递归算法**（树遍历、JSON 序列化、图搜索）需要调大。
- 太大 → 每个线程多占内存，线程数多时总内存爆炸（`-Xss1M` × 10000 线程 = 10 GB）。这是「创建大量线程导致 OOM」的常见原因。
- 注意 `-Xss` 只影响**新建线程**，已存在的线程不受影响，所以改参数必须重启。
- HotSpot 还有 `-XX:ThreadStackSize` 与 `-Xss` 等价的别名。

### 3.4 本地方法栈（Native Method Stack）

- **线程私有**，为 **native 方法**（用 C/C++ 写的，通过 JNI 调用）服务。
- 规范允许与虚拟机栈合二为一，**HotSpot 就是把两者合并成一个栈**的。所以 `-Xss` 对两者都生效。
- 一些 JVM（如 Sun Classic）用「C 栈」实现本地方法栈。
- OOM/StackOverflow 与虚拟机栈类似。

### 3.5 Java 堆（Heap）

- **线程共享**，JVM 中**最大**的一块内存，在虚拟机启动时创建。
- 作用：存放**所有对象实例和数组**（规范原话："The heap is the run-time data area from which memory for all class instances and arrays is allocated."）。
- **GC 的主战场**，也称「GC 堆」。
- 规范不要求堆在物理上连续，只要求**逻辑上连续**。
- 参数：`-Xms`（初始）、`-Xmx`（最大）、`-Xmn`（新生代）、`-XX:SurvivorRatio` 等。
- 异常：堆无法扩展时 → `java.lang.OutOfMemoryError: Java heap space`。

**HotSpot 的分代结构（实现视角）**：

```text
堆 Heap（-Xms ~ -Xmx）
├── 年轻代 Young Generation（-Xmn 或 -XX:NewRatio）
│   ├── Eden Space           默认占年轻代 8/10
│   ├── Survivor From        默认占年轻代 1/10
│   └── Survivor To          默认占年轻代 1/10
└── 老年代 Old Generation（Tenured）
```

（详见「JVM虚拟机20：内存区域详解」那篇笔记。）

```text
一个普通对象在堆里的内存布局（64 位 HotSpot，开启压缩指针）

  ┌──────────────────────────────────────────────────────────┐
  │ 对象头 Object Header                                       │
  │  ┌──────────────────────────┬──────────────────────────┐ │
  │  │ Mark Word（8 字节）        │ Klass Pointer（4 字节）  │ │
  │  │ 哈希码 / GC 年龄(4bit)     │ 指向元空间里的类元数据    │ │
  │  │ 锁状态 / 偏向线程 ID       │ 压缩后 4 字节，未压缩 8   │ │
  │  └──────────────────────────┴──────────────────────────┘ │
  ├──────────────────────────────────────────────────────────┤
  │ 实例数据 Instance Data                                     │
  │   int 字段 4 字节 / long、double 8 字节 / 引用 4 字节      │
  │   字段顺序会被 JVM 重排以减少填充（字段重排）              │
  ├──────────────────────────────────────────────────────────┤
  │ 对齐填充 Padding                                           │
  │   补齐到 8 字节的整数倍（对象大小必须是 8 的倍数）          │
  └──────────────────────────────────────────────────────────┘

  数组对象多一个 4 字节的「数组长度」字段，紧跟在对象头之后
```

图解说明：

- Mark Word 是**复用**的同一块空间：存哈希码、GC 年龄、锁标志位、偏向线程 ID 中的某一组，取决于对象当前状态。
- 对象头大小决定了「小对象内存膨胀」的程度：未开压缩指针时对象头 16 字节，开压缩后 12 字节。
- 「对象大小是 8 的倍数」这条约束，正是压缩指针能靠「地址 >> 3」省掉 3 位的根本原因。

- **为什么分代**：基于**弱分代假说**——绝大多数对象朝生夕死（创建后很快不可达），少数对象生命周期很长。分代后可以对「死亡率高的区域」用复制算法（成本低），对「存活率高的区域」用标记-整理/清除算法，效率远高于全堆统一处理。
- **分代的代价**：跨代引用（老年代对象引用年轻代对象）需要额外记录（HotSpot 用**卡表 Card Table**），回收年轻代时必须扫描这些老年代引用，否则会漏标。这也是为什么「老年代持有了本该消亡的年轻对象」会让对象提前晋升。

### 3.6 方法区（Method Area）

- **线程共享**，逻辑上属于堆的一部分，但规范允许**不实现垃圾回收**（"may choose not to either garbage collect or compact it"）。
- 作用：存放**类信息**（类名、访问修饰符、父类、接口、字段表、方法表）、**运行时常量池**、**静态变量**（JDK 7 之前；JDK 7 起静态变量与字符串常量池被移到了堆中）、**即时编译器编译后的代码缓存**（部分实现）。
- 异常：方法区无法满足分配需求 → `OutOfMemoryError`（规范要求；HotSpot 报 `Metaspace` 或 JDK 7 及更早报 `PermGen space`）。

**方法区 ≠ 永久代 ≠ 元空间**（这是最常见的混淆点）：

| 概念 | 层次 | 说明 |
| --- | --- | --- |
| 方法区（Method Area） | **JVM 规范**的抽象概念 | 所有 JVM 都要有 |
| 永久代（Perm Gen） | **HotSpot** 在 JDK 7 及更早的实现 | 在堆内（`-XX:MaxPermSize`），用 `-XX:PermSize`/`-XX:MaxPermSize` 控制 |
| 元空间（Metaspace） | **HotSpot** 在 JDK 8 及之后的实现 | 在**堆外本地内存**（`-XX:MetaspaceSize`/`-XX:MaxMetaspaceSize`） |

其它 JVM 实现（如 IBM J9、Oracle JRockit）**没有「永久代」这个概念**，它们有各自的方法区实现。所以「永久代溢出」只是 HotSpot 的问题。

**为什么从永久代改成元空间**：

1. 永久代大小固定（`MaxPermSize`），难以调优，动态类生成多的应用很容易 `PermGen space` OOM。
2. 永久代在堆内，会干扰堆的 GC 策略（`CMSPermGenSweepingEnabled` 之类的参数非常别扭）。
3. 元空间在堆外，可以动态扩展，**默认只受本地内存限制**，把「容量问题」从 JVM 转移给了操作系统。
4. 为后续的字符串去重、类卸载优化铺路。

**JDK 7 → JDK 8 的变化总结**：

```text
JDK 7 及更早：  方法区 = 永久代（在堆内）
                字符串常量池 = 永久代
                静态变量 = 永久代

JDK 8 及之后：  方法区 = 元空间（在堆外）
                字符串常量池 = 堆（StringTable）
                静态变量 = 堆
```

```mermaid
flowchart LR
    subgraph J7["JDK 7 及更早"]
        A1["永久代 Perm Gen<br/>在堆内，-XX:MaxPermSize"]
        A2["字符串常量池"]
        A3["静态变量"]
        A1 --- A2
        A1 --- A3
    end
    subgraph J8["JDK 8 及之后"]
        B1["元空间 Metaspace<br/>堆外本地内存"]
        B2["StringTable（在堆中）"]
        B3["静态变量（在堆中）"]
    end
    A1 -->|"永久代移除<br/>类元数据迁到本地内存"| B1
    A2 -->|"JDK 7 起已迁入堆"| B2
    A3 -->|"JDK 7 起已迁入堆"| B3
    A1 -.->|"溢出报错变化"| B1
    B1 -.->|"PermGen space → Metaspace"| C["OOM 报错文本"]
```

图解说明：

- 方法区是**规范概念**，永久代与元空间是 HotSpot 的两代实现，其他 JVM（JRockit、J9）从来没有「永久代」。
- 迁移到堆外之后，类元数据的容量上限从 `-Xmx` 变成了**物理内存**，所以 `MaxMetaspaceSize` 必须显式设置。
- 字符串常量池迁到堆之后，`intern()` 的行为在 JDK 6 与 JDK 7+ 之间出现了差异，迁移老代码时要重新验证。

JDK 7 已经把**字符串常量池**（`StringTable`）和**静态变量**从永久代挪到了堆，`intern()` 的行为随之改变：

```java
// JDK 7+：intern() 把字符串放到堆里的 StringTable
// JDK 6：intern() 把字符串复制一份到永久代
String s1 = new String("ab");   // 堆上的新对象
String s2 = "ab";               // 常量池引用
s1.intern() == s2;              // JDK 7+ 返回 true（同一对象），JDK 6 可能返回 false
```

### 3.7 运行时常量池（Runtime Constant Pool）

- 是**方法区的一部分**，但单独拿出来讲，因为它太重要。
- 作用：class 文件的**常量池（Constant Pool）在运行时的表示**。
- 存放：**字面量**（字符串、数值）与**符号引用**（类/接口的全限定名、字段名与描述符、方法名与描述符）。
- **动态性**：规范允许运行时向常量池添加新常量。典型例子是 `String.intern()`（向字符串常量池注册字符串）和 `invokedynamic` 动态添加的**引导方法约束**。

**这就是原笔记第二段要说的核心**：

> 常量池是Java字节码文件中比较重要的概念，是整个Java类的核心所在，因为常量池中记录了一个Java类的所有成员变量、成员方法和静态方法、构造函数等全部信息，包括变量名、方法名、访问标识、类型信息等。

更精确地表述：

- 常量池里存的是**符号引用**（名字 + 描述符 + 访问标志），是「类的元数据索引」；
- `fields` 表与 `methods` 表里的每个成员，都通过 `name_index`、`descriptor_index` 指向常量池里的 `CONSTANT_Utf8`；类的 `this_class`/`super_class` 指向 `CONSTANT_Class`；
- 也就是说，**没有常量池，字段表和方法表就只是一堆空的索引**。常量池是整个 class 文件的「符号表」和「名字仓库」。

用一个具体的例子说明：

```java
public class User {
    private String name;
    public String getName() { return name; }
}
```

常量池（节选）：

```text
#1  = Methodref      #3.#15   // java/lang/Object."<init>":()V
#2  = Fieldref       #16.#17  // User.name:Ljava/lang/String;
#3  = Class          #18      // java/lang/Object
#4  = Class          #19      // User
#5  = Utf8           name
#6  = Utf8           Ljava/lang/String;
#7  = Utf8           getName
#8  = Utf8           ()Ljava/lang/String;
#9  = Utf8           <init>
#10 = Utf8           ()V
#11 = Utf8           Code
...
#16 = Class          #19      // User
#17 = NameAndType    #5:#6    // name:Ljava/lang/String;
```

- `#2 = Fieldref #16.#17` → 类 `User`（#16 → #19 `Utf8 "User"`）+ 名称与类型 `name:Ljava/lang/String;`（#17 → #5 `name` + #6 `Ljava/lang/String;`）。
- 整条引用链**全是名字**，没有内存地址——这就是「符号引用」的字面含义。地址要到**解析阶段**才填上。

**常量池与 OOM 的关系**：

- 常量池在方法区（元空间），所以大量动态生成类或大量 `intern()` 字符串会撑爆元空间；
- JDK 7+ 字符串常量池在堆，所以 `intern()` 过多会报 `OutOfMemoryError: Java heap space`；
- `StringTable` 是**固定桶数**的哈希表（`-XX:StringTableSize`，JDK 7 默认 60013，JDK 8 默认 60013，JDK 11 调整为 65536，**以具体版本为准**），桶数少而字符串多会导致链表变长、`intern()` 变慢。可以用 `-XX:+PrintStringTableStatistics` 观察。

## 四、实现视角：HotSpot 的物理内存布局

把上面「规范区域」对应到 HotSpot 的物理实现：

```text
JVM 进程（HotSpot，64 位）
│
├── 堆 Heap  [-Xms ~ -Xmx]           ← 线程共享，GC 主战场
│   ├── 年轻代  Eden / Survivor From / Survivor To
│   └── 老年代
│   └── （JDK 8+）字符串常量池 StringTable、静态变量
│
├── 元空间 Metaspace  [-XX:MaxMetaspaceSize]   ← 线程共享，堆外，存类元数据
│   └── 压缩类空间 Compressed Class Space  [-XX:CompressedClassSpaceSize]
│
├── 代码缓存 Code Cache  [-XX:ReservedCodeCacheSize]  ← 堆外，存 JIT 机器码
│
├── 线程栈 Thread Stacks  [-Xss × 线程数]  ← 每线程私有
│   └── 栈帧（局部变量表 + 操作数栈 + 动态链接 + 返回地址）
│
├── 直接内存 Direct Memory  [-XX:MaxDirectMemorySize]  ← 堆外，NIO/Netty
│
└── JVM 内部开销（GC 数据结构、符号表、字符串表、编译器本身）
```

用命令验证（不同 JDK 版本输出格式不同）：

```bash
# JDK 8：查看各区域使用情况（需 jmap）
jmap -heap <pid>

# JDK 9+：推荐用 jcmd
jcmd <pid> VM.native_memory summary    # 需加 -XX:NativeMemoryTracking=summary 启动
jcmd <pid> GC.heap_info
```

`-XX:NativeMemoryTracking=summary` 启动后 `jcmd <pid> VM.native_memory summary` 会给出 Total / Heap / Class / Thread / Code / GC / Internal / Arena 等分项，是排查「进程内存远超 -Xmx」的最佳工具。

## 五、典型示例

### 5.1 用 jmap 看内存划分（JDK 8）

```bash
jps                         # 找到 Java 进程 pid
jmap -heap <pid>
```

典型输出（示意）：

```text
Attaching to process ID 12345, please wait...
Debugger attached successfully.
Server compiler detected.
JVM version is 25.292-b10

using thread-local object allocation.
Parallel GC with 8 thread(s)

Heap Configuration:
   MinHeapFreeRatio         = 40
   MaxHeapFreeRatio         = 70
   MaxHeapSize              = 5368709120 (5120.0MB)
   NewSize                  = 2684354560 (2560.0MB)
   MaxNewSize               = 2684354560 (2560.0MB)
   OldSize                  = 2684354560 (2560.0MB)
   NewRatio                 = 2
   SurvivorRatio            = 4
   MetaspaceSize            = 134217728 (128.0MB)
   CompressedClassSpaceSize = 1073741824 (1024.0MB)
   MaxMetaspaceSize         = 268435456 (256.0MB)
   G1HeapRegionSize         = 0 (0.0MB)

Heap Usage:
PS Young Generation
Eden Space:
   capacity = 1786773504 (1704.0MB)
   used     = 1234567896 (1177.4MB)
   free     = 552205608 (526.6MB)
   69.1% used
From Space:
   capacity = 446955520 (426.3MB)
   used     = 12345678 (11.8MB)
   free     = 434609842 (414.5MB)
   2.8% used
To Space:
   capacity = 446955520 (426.3MB)
   used     = 0 (0.0MB)
   free     = 446955520 (426.3MB)
   0.0% used
PS Old Generation
   capacity = 2684354560 (2560.0MB)
   used     = 987654321 (942.0MB)
   free     = 1696700239 (1618.1MB)
   36.8% used

26971 interned Strings occupying 2654321 bytes.
```

读法：

- `Eden 69.1% used` + `From 2.8% used`：年轻代在正常工作（Eden 满就触发 Minor GC）。
- `Old Generation 36.8% used`：**老年代是否持续上涨**是判断有没有内存泄漏的核心指标。应该在多次采样间保持平稳（锯齿状），如果单调上涨到接近 100%，基本可以断定有泄漏。
- `26971 interned Strings`：字符串常量池条目数，占用 2.6 MB（因为在堆里）。

### 5.2 触发各区域 OOM 的最小代码

**（1）堆溢出**

```java
import java.util.*;

/**
 * 演示 java.lang.OutOfMemoryError: Java heap space
 * 启动参数：-Xms20m -Xmx20m -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=./heap.hprof
 */
public class HeapOomDemo {
    public static void main(String[] args) {
        List<byte[]> list = new ArrayList<>();
        while (true) {
            // 每次分配 1MB；list 强引用，不会被回收
            list.add(new byte[1024 * 1024]);
        }
    }
}
```

输出：

```text
Exception in thread "main" java.lang.OutOfMemoryError: Java heap space
	at HeapOomDemo.main(HeapOomDemo.java:9)
```

排查：`-XX:+HeapDumpOnOutOfMemoryError` 生成 hprof，用 **Eclipse MAT** 或 **JProfiler** 打开，看 **Dominator Tree** 找出谁持有了最多的内存（这里是 `ArrayList` 的 `elementData`）。

**（2）栈溢出**

```java
/**
 * 演示 java.lang.StackOverflowError
 * 启动参数：-Xss256k
 */
public class StackOomDemo {
    private int depth = 0;

    void recurse() {
        depth++;          // 每次调用都压一个栈帧
        recurse();        // 无终止条件
    }

    public static void main(String[] args) {
        StackOomDemo d = new StackOomDemo();
        try {
            d.recurse();
        } catch (StackOverflowError e) {
            System.out.println("递归深度约：" + d.depth);
            e.printStackTrace();
        }
    }
}
```

输出（深度取决于 `-Xss`）：

```text
递归深度约：10546
java.lang.StackOverflowError
	at StackOomDemo.recurse(StackOomDemo.java:6)
	...
```

`depth` 的值随 `-Xss` 变小而变小，这直观体现了栈大小与递归深度的关系。

**（3）元空间溢出**

```java
import java.lang.reflect.Proxy;
import java.net.URL;
import java.net.URLClassLoader;
import java.util.*;

/**
 * 演示 java.lang.OutOfMemoryError: Metaspace
 * 启动参数：-XX:MaxMetaspaceSize=64m
 */
public class MetaspaceOomDemo {
    public static void main(String[] args) {
        List<ClassLoader> loaders = new ArrayList<>();
        try {
            while (true) {
                // 每个类加载器都会独立加载 Proxy 类，生成新的类元数据
                // 保留引用 → ClassLoader 不可回收 → 类无法卸载
                ClassLoader cl = new URLClassLoader(new URL[0]);
                Class<?> c = Proxy.getProxyClass(cl, Runnable.class);
                loaders.add(cl);
                System.out.println(c);
            }
        } catch (OutOfMemoryError e) {
            System.out.println("已创建类加载器数：" + loaders.size());
            throw e;
        }
    }
}
```

输出：

```text
...
Exception in thread "main" java.lang.OutOfMemoryError: Metaspace
	at java.lang.Class.getProxyClass0(...)
```

**关键点**：不是「加载的类多」就会溢出，而是「**类加载器泄漏导致类无法卸载**」。同样的代码如果把 `loaders` 去掉（让 ClassLoader 变成不可达），类会被卸载，元空间不会涨。

**（4）直接内存溢出**

```java
import java.nio.ByteBuffer;
import java.util.*;

/**
 * 演示 java.lang.OutOfMemoryError: Direct buffer memory
 * 启动参数：-XX:MaxDirectMemorySize=64m
 */
public class DirectOomDemo {
    public static void main(String[] args) {
        List<ByteBuffer> list = new ArrayList<>();
        while (true) {
            // 每次分配 1MB 堆外内存；list 强引用 Cleaner 不触发
            list.add(ByteBuffer.allocateDirect(1024 * 1024));
        }
    }
}
```

输出：

```text
Exception in thread "main" java.lang.OutOfMemoryError: Direct buffer memory
	at java.nio.Bits.reserveMemory(Bits.java:...)
	at java.nio.DirectByteBuffer.<init>(DirectByteBuffer.java:...)
```

`-XX:MaxDirectMemorySize` **不设时默认等于 `-Xmx`**，所以堆内没满也可能先把它撑爆。这也是为什么用 Netty 的应用必须显式设置这个值。

```mermaid
flowchart TD
    A["进程内存异常 / OOM"] --> B{"报错文本是什么?"}
    B -->|Java heap space| C["堆满 → HeapDumpOnOutOfMemoryError<br/>MAT 看 Dominator Tree 与 GC Roots"]
    B -->|Metaspace| D["元空间满 → 查 ClassLoader 泄漏<br/>-Xlog:class+unload=info"]
    B -->|PermGen space| E["JDK 7 及更早的永久代<br/>升级 JDK 或调 MaxPermSize"]
    B -->|Direct buffer memory| F["直接内存 → MaxDirectMemorySize<br/>复用 ByteBuffer，别循环 allocateDirect"]
    B -->|StackOverflowError| G["栈深超限 → 调大 -Xss 或改递归为迭代"]
    B -->|unable to create native thread| H["线程栈耗尽 → 线程数 × -Xss<br/>看 ulimit -u 与 cgroup 限制"]
    B -->|无异常，容器被杀| I["dmesg 看 OOM Killer<br/>JVM 未感知 cgroup 限额"]
    C --> J{"Full GC 后老年代使用率回落?"}
    J -->|是| K["不是泄漏，堆太小或分配太快"]
    J -->|否| L["内存泄漏，追引用链"]
```

图解说明：

- 第一步永远是**看 OOM 文本定位区域**，不同区域对应完全不同的参数与排查手段。
- 判断堆是「泄漏」还是「太小」只有一个标准：**Full GC 之后老年代是否回落**。
- 「容器被杀但没有 Java 异常」这一支必须查 `dmesg`，在 JVM 参数层面看不到任何线索。

### 5.3 观察内存变化的常用命令

```bash
# 每 2 秒输出一次堆各代使用量（JDK 8：jstat -gcutil；JDK 9+ 同样支持）
jstat -gcutil <pid> 2000

# 输出字段含义（列顺序）：
#  S0     S1     E      O      M      CCS    YGC    YGCT   FGC    FGCT   GCT
#  S0/S1  Survivor 使用率   E=Eden 使用率   O=老年代使用率
#  M=元空间使用率  CCS=压缩类空间使用率
#  YGC/YGCT 年轻代 GC 次数/总耗时
#  FGC/FGCT Full GC 次数/总耗时   GCT=GC 总耗时
```

示例输出：

```text
  S0     S1     E      O      M      CCS    YGC     YGCT    FGC    FGCT     GCT
  2.81   0.00  69.11  36.82  97.72  96.55    120    1.612     3    0.891    2.503
  0.00  12.30  45.20  37.01  97.72  96.55    121    1.630     3    0.891    2.521
```

关注点：`O`（老年代）与 `M`（元空间）是否单调上涨；`FGC` 次数增长速率；`GCT` 占运行时间的比例（一般应 < 5%，严苛场景 < 1%）。

```bash
# 查看线程栈（排查死锁、StackOverflow、线程数暴涨）
jstack <pid> > /tmp/thread.txt

# 统计线程数
jstack <pid> | grep -c '"'

# 查看元空间/类加载统计（JDK 8：jstat -gcmetacapacity；JDK 11+：jcmd VM.metaspace）
jstat -gcmetacapacity <pid> 2000
jcmd <pid> VM.metaspace
jcmd <pid> VM.classloader_stats
```

## 六、常见问题与注意事项

```mermaid
flowchart LR
    R["GC Roots"] --> R1["虚拟机栈中的引用<br/>局部变量表 / 操作数栈"]
    R --> R2["本地方法栈中 JNI 引用"]
    R --> R3["方法区中静态属性引用的对象"]
    R --> R4["方法区中常量引用的对象"]
    R1 --> O1["堆中的对象实例"]
    R2 --> O1
    R3 --> O1
    R4 --> O1
    O1 --> O2["对象之间互相引用"]
    O2 -.->|"可达 = 存活"| G["不被回收"]
    O1 -.->|"从 Roots 不可达"| D["可回收"]
```

图解说明：

- 可达性分析只认 **GC Roots 集合**，对象之间互相引用成环也照样会被回收——这是它优于引用计数的地方。
- 局部变量表是 Roots 的重要来源，所以「方法没返回，对象就不会被回收」，也是内存泄漏最常见的入口之一。
- 排查泄漏时做的「Path to GC Roots」，就是把上面这张图从对象反向走回某个 Root。

1. **「操作数栈和局部变量表是内存区域」的说法不严谨**
   - 它们是**栈帧的组成部分**，属于「Java 虚拟机栈」这个内存区域。按规范划分的六大区域是：程序计数器、虚拟机栈、本地方法栈、堆、方法区、（以及 JDK 7+ 的直接内存不属于规范区域）。
2. **「方法区 = 永久代 = 元空间」是错的**
   - 方法区是**规范**概念，永久代与元空间是 **HotSpot 的两种实现**（JDK 7 及更早 / JDK 8 及之后）。JRockit、J9 没有永久代。
3. **`OutOfMemoryError: PermGen space` 只在 JDK 7 及更早出现**
   - JDK 8+ 变成了 `Metaspace`。看到 `PermGen space` 就说明代码或文档针对的是老版本。
4. **静态变量与字符串常量池的位置变化**
   - JDK 7 起从永久代移到堆。所以 `intern()` 相关代码在 JDK 6 与 JDK 7+ 行为不同。
5. **`-Xmx` 不等于进程内存**
   - 元空间、Code Cache、线程栈、直接内存、GC 结构都在 `-Xmx` 之外。容器内存限制必须按**进程总内存**算。
6. **`-Xss` 设太大会在创建线程时 OOM**
   - 10000 线程 × 1 MB = 10 GB。报错往往是 `unable to create native thread`，而不是堆 OOM。
7. **常量池不是「类的全部信息」**
   - 常量池存的是**符号引用**（名字、描述符）；字段/方法的结构（访问标志、属性）存在 `fields`/`methods` 表里，但它们都要通过索引指向常量池。两者配合才构成完整的类描述。
8. **元空间溢出不等于「类加载得多」**
   - 关键看**类能否卸载**。ClassLoader 泄漏才是元空间 OOM 的典型根因。
9. **GC Roots 的四个来源要记清**
   - 虚拟机栈中引用的对象（**局部变量表**、操作数栈中的引用）；
   - 本地方法栈中 JNI 引用的对象；
   - 方法区中**静态属性**引用的对象；
   - 方法区中**常量**引用的对象。
   - 局部变量表作为 GC Roots 的一部分，是「方法没返回，对象就不能回收」的根本原因。
10. **不同 JDK 版本区域划分在变**
    - 永久代 → 元空间（JDK 8）、字符串常量池位置（JDK 7）、Code Cache 调整、压缩类指针行为变化等。涉及版本敏感内容，务必**以具体版本为准**，并用 `java -XX:+PrintFlagsFinal -version` 核对。

## 七、小结

**规范视角**的六大区域：

| 区域 | 线程 | 存什么 | 典型异常 |
| --- | --- | --- | --- |
| 程序计数器 | 私有 | 当前字节码指令地址 | 无 OOM |
| Java 虚拟机栈 | 私有 | **栈帧**（局部变量表 + 操作数栈 + 动态链接 + 返回地址） | StackOverflowError |
| 本地方法栈 | 私有 | native 方法栈帧 | StackOverflowError / OOM |
| 堆 | 共享 | 对象实例、数组 | Java heap space |
| 方法区 | 共享 | 类信息、运行时常量池 | Metaspace（JDK 8+）/ PermGen（JDK 7-） |
| 运行时常量池 | 共享（方法区的一部分） | 字面量 + 符号引用 | 同方法区 |

**实现视角**的 HotSpot 落地：堆分为年轻代（Eden + 两个 Survivor）与老年代；方法区在 JDK 7 及更早是永久代（堆内），JDK 8 及之后是元空间（堆外）；字符串常量池与静态变量自 JDK 7 起在堆中；Code Cache 存放 JIT 机器码；直接内存与线程栈在堆外。

**原笔记要点的准确表述**：

- 操作数栈、局部变量表是**栈帧**的组成，位于虚拟机栈内，线程私有、方法调用级别；
- Java 堆、方法区是**线程共享**的内存区域，堆是 GC 主战场，方法区存类元数据与运行时常量池；
- 常量池（class 文件的常量池 → 运行时常量池）是**类元数据的符号索引中心**：类的全限定名、字段名与方法名、描述符、访问标识都要通过它索引，所以它是「整个 Java 类的核心所在」这一说法成立；更准确地说，它是类结构的「名字仓库」，字段表与方法表通过索引指向它。

理解这套划分的实践价值在于：看到一条 `OutOfMemoryError` 就能立刻定位到具体区域，再按区域的分配特征（堆=对象量、方法区=类元数据、直接内存=堆外缓冲、栈=递归/线程）反推根因。

## 相关笔记

- [class文件中的各组成字段简单说明](class-file-fields.md)
- [gc 参数设置](gc-parameters.md)
- [jvm参数设置](jvm-parameters.md)
- [jvm类运行机制](jvm-class-loading.md)
- [jvm虚拟机20-内存区域详解(eden space、survivor space、old gen、code cache和perm gen)](jvm-memory-regions-detail.md)
