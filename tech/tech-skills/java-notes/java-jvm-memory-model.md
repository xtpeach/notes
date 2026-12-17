---
title: Java<JVM 内存模型>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<JVM 内存模型>

Java<JVM 内存模型>

> **一句话**：JMM 是「线程与主存如何交互」的规则集合，它管的是并发可见性/有序性/原子性，而不是 JVM 把内存划成哪几块——两件事经常被混为一谈。

> 说明：原笔记中有若干「如下图所示」「下图中」的引用，对应 OneNote 中的插图，导出时图片未随文字保留，此处以文字描述代替。

## 一、从物理机说起：CPU、内存与缓存

计算机 CPU 和内存的交互是最频繁的，内存是我们的高速缓存区，用于磁盘和 CPU 的交互，而 CPU 运转速度越来越快，磁盘远远跟不上 CPU 的读写速度，才设计了内存，用于缓冲用户 IO 等待导致 CPU 的等待成本，但是随着 CPU 的发展，内存的读写速度也远远跟不上 CPU 的读写速度，因此，为了解决这一纠纷，CPU 厂商在每颗 CPU 上加入了高速缓存，用来缓解这种症状，因此，现在 CPU 同内存交互就变成了下面的样子。

根据摩尔定律，我们知道单核 CPU 的主频不可能无限制的增长，要想很多的提升新能，需要多个处理器协同工作，Intel 总裁的贝瑞特单膝下跪事件标志着多核时代的到来。

基于高速缓存的存储交互很好的解决了处理器与内存之间的矛盾，也引入了新的问题：缓存一致性问题。在多处理器系统中，每个处理器有自己的高速缓存，而他们又共享同一块内存（下文称主存，main memory 主要内存），当多个处理器运算都涉及到同一块内存区域的时候，就有可能发生缓存不一致的现象。为了解决这一问题，需要各个处理器运行时都遵循一些协议，在运行时需要将这些协议保证数据的一致性。这类协议包括MSI、MESI、MOSI、Synapse、Firely、DragonProtocol 等。如下图所示

用一句话概括这段历史：**硬件为了性能引入了「多级缓存 + 多核」，代价是必须自己解决「一致性问题」；JVM 的内存模型就是把这件事在语言层面重新定义了一遍。**

```text
物理机视角：多核 + 多级缓存 + 共享主存

   CPU0                         CPU1
  +-------+                   +-------+
  | 寄存器 |                   | 寄存器 |
  +-------+                   +-------+
      |                           |
  +-------+                   +-------+
  | L1 缓存|                   | L1 缓存|     <- 每核独占，速度最快，容量最小
  +-------+                   +-------+
      |                           |
  +-------+                   +-------+
  | L2 缓存|                   | L2 缓存|
  +-------+                   +-------+
      \          +---------+     /
       \-------->|  L3 缓存  |<---/        <- 多核共享
                 +---------+
                      |
                 +---------+
                 | 主存 RAM |                <- 全体共享，容量大，速度慢
                 +---------+
                      |
                 +---------+
                 | 磁盘     |
                 +---------+

  箭头方向 = 数据流动方向；越靠上越快越贵越小
  缓存一致性协议（MESI 等）要解决的问题：
    CPU0 改了 x=1 并缓存在 L1，CPU1 的 L1 里还是 x=0
    → 必须有协议规定「什么时候把缓存写回主存、什么时候让别人的缓存失效」
```

图解说明：

- 每一级缓存都比下一级快一个数量级左右，所以 CPU 才愿意容忍「多拷贝」带来的复杂度。
- 缓存一致性协议（MESI/MOSI 等）本质上是在硬件层面规定**「谁在什么时候把数据写回主存、谁的缓存副本要失效」**。
- JMM 做的事情几乎一模一样，只是把「CPU 核」换成了「线程」，把「L1/L2 缓存」换成了「工作内存」——所以理解物理机是理解 JMM 的最短路径。

Java 虚拟机内存模型中定义的访问操作与物理计算机处理的基本一致！

下图中“线程引擎”可理解为上图中的 CPU 区域，图中主存中的变量图画会干扰理解，可以忽略，线程引擎也占用存储空间。

Java 中通过多线程机制使得多个任务同时执行处理，所有的线程共享JVM内存区域main memory，而每个线程又单独的有自己的工作内存，当线程与内存区域进行交互时，数据从主存拷贝到工作内存，进而交由线程处理（操作码+操作数）。

```text
JMM 视角：线程 + 工作内存 + 共享主内存

   线程 A                                线程 B
+--------------------+            +--------------------+
| 线程引擎（执行）    |            | 线程引擎（执行）    |
|   use  /  assign   |            |   use  /  assign   |
|         ^  |       |            |         ^  |       |
|   load /  store    |            |   load /  store    |
|         ^  |       |            |         ^  |       |
|  工作内存（副本）   |            |  工作内存（副本）   |
|   shared = false   |            |   shared = false   |
+--------------------+            +--------------------+
         |  read / write                    |  read / write
         v                                  v
+------------------------------------------------------------+
|                    主内存 Main Memory                      |
|        shared = false   （所有线程共享同一份）             |
+------------------------------------------------------------+

  读路径：主存 --read--> 工作内存 --load--> 副本 --use--> 引擎
  写路径：引擎 --assign--> 副本 --store--> 工作内存 --write--> 主存
  关键：线程改的是「自己副本」，什么时候同步回主存、别人什么时候看到，
        由 JMM 规则（lock/unlock/volatile/happens-before）说了算
```

图解说明：

- 线程与线程之间**不能直接通信**，只能通过主内存中转——这是 JMM 最核心的模型假设。
- 读和写都被拆成了「两跳」（`read`+`load`、`store`+`write`），中间存在时间窗口，这就是可见性问题的物理来源。
- 所谓「工作内存」只是抽象概念，具体实现可能是寄存器、CPU 缓存或编译器优化后的临时变量，不同 JVM 实现不必一致。

```mermaid
flowchart LR
    subgraph Main["主内存 Main Memory"]
        V["共享变量 shared"]
    end
    subgraph T1["线程 A 工作内存"]
        A1["副本 shared"]
    end
    subgraph T2["线程 B 工作内存"]
        B1["副本 shared"]
    end
    V -->|read + load| A1
    A1 -->|use| EA["线程 A 执行引擎"]
    EA -->|assign| A1
    A1 -->|store + write| V
    V -->|read + load| B1
    B1 -->|use| EB["线程 B 执行引擎"]
    EB -->|assign| B1
    B1 -->|store + write| V
```

图解说明：

- 注意图中**没有任何一条从「线程 A 副本」直接指向「线程 B 副本」的箭头**：副本之间永远隔离。
- `read/load` 与 `store/write` 成对出现，规范要求这两对操作必须顺序执行（且中间不插入其他同类操作），但**并不保证连续执行**。
- 因此「A 已经 assign 了」不等于「B 已经 load 到新值」，中间隔着两次跨内存边界搬运。

## 二、Java 内存模型（JMM）核心概念

JMM（Java Memory Model）规范定义的是**「线程与主存之间如何交互」**，它并不描述 JVM 的运行时数据区划分（那是《Java 虚拟机规范》的另一部分）。两件事经常被混为一谈，必须分清：

| 概念 | 关注点 |
| --- | --- |
| JMM（Java Memory Model） | 多线程下共享变量的读写规则、可见性、有序性、原子性 |
| 运行时数据区 | JVM 把内存划分成哪几块、每块存什么、什么情况下抛什么异常 |

JMM 定义的 8 种基本操作（作用于主存变量与工作内存变量之间）：

| 操作 | 作用对象 | 语义 |
| --- | --- | --- |
| `lock`（锁定） | 主存变量 | 把变量标识为线程独占 |
| `unlock`（解锁） | 主存变量 | 释放锁定状态 |
| `read`（读取） | 主存变量 | 从主存读出变量值，准备传给工作内存 |
| `load`（载入） | 工作内存变量 | 把 `read` 得到的值放入工作内存的变量副本 |
| `use`（使用） | 工作内存变量 | 把工作内存的值交给执行引擎 |
| `assign`（赋值） | 工作内存变量 | 把执行引擎的结果赋给工作内存变量 |
| `store`（存储） | 工作内存变量 | 把工作内存的值传出，准备写回主存 |
| `write`（写入） | 主存变量 | 把 `store` 传来的值写回主存 |

```mermaid
flowchart TD
    L["lock（锁定主存变量）"] --> R1["read（主存 → 传送）"]
    R1 --> LD["load（放入工作内存副本）"]
    LD --> U["use（交给执行引擎）"]
    U --> AS["assign（引擎结果写回副本）"]
    AS --> S["store（副本值传出）"]
    S --> W["write（写回主存）"]
    W --> UL["unlock（解锁主存变量）"]
    L -.->|加锁期间<br/>其他线程被排斥| UL
```

图解说明：

- 8 种操作构成一条闭环：`lock → read/load → use/assign → store/write → unlock`，前两个与后两个成对。
- `lock`/`unlock` 作用于**主存变量**，是 `synchronized` 语义的底层映射；一个变量同一时刻只能被一个线程 lock。
- `use`/`assign` 只在**工作内存副本**上打转，不碰主存——所以不加同步手段的普通写操作，其他线程未必看得见。

```mermaid
sequenceDiagram
    participant M as 主内存 shared
    participant A as 线程 A（写）
    participant B as 线程 B（读，busy loop）
    Note over A,B: 场景：running = true，B 在 while(running) 空转
    M->>B: read+load：副本 running = true
    B->>B: use：一直读到 true，循环不退出
    Note over A: A 执行 running = false
    A->>A: assign：副本 running = false
    Note over A,M: 无 volatile / 无锁<br/>可能长期不 store+write
    A--xM: 写回时机不确定
    Note over B: B 的副本仍是 true<br/>→ 循环永不结束（可见性问题）
```

图解说明：

- 时间线上的关键一格是「**写回时机不确定**」：没有同步手段时，线程 A 的修改可能一直躺在它自己的工作内存里。
- 线程 B 的 busy loop 会被 JIT 优化成「寄存器里读一次 `running` 就一直用」，从而彻底看不到后续修改。
- 加上 `volatile` 后，`assign` 之后必须立刻 `store+write` 回主存，且 B 每次 `use` 前都必须重新 `read+load`，可见性才得以保证。

JMM 要保证的三大特性：

- **原子性（Atomicity）**：基本类型读写是原子的（`long`/`double` 在 32 位平台的非原子问题由规范另行规定），更复杂的操作需要 `synchronized` 或 `java.util.concurrent` 的原子类；
- **可见性（Visibility）**：一个线程修改共享变量，其他线程能及时看到——`volatile`、`synchronized`、`final` 都提供可见性保证；
- **有序性（Ordering）**：程序看起来按代码顺序执行——`volatile` 提供「禁止指令重排序」，`synchronized` 提供「一个时刻只有一个线程进入临界区」。

经典示例：

```java
public class VisibilityDemo {
    // 不加 volatile 时，循环可能永远不结束（工作内存副本未刷新）
    private static volatile boolean running = true;

    public static void main(String[] args) throws InterruptedException {
        new Thread(() -> { while (running) { /* busy loop */ } }).start();
        Thread.sleep(100);
        running = false; // 期望：另一个线程看到变化并退出循环
        System.out.println("main end");
    }
}
```

输出说明：加上 `volatile` 时，线程会正常退出；若去掉 `volatile`，JIT 优化后循环条件可能被提到循环外，导致线程永远不退出——这就是「可见性」问题的典型表现。

### happens-before：JMM 给程序员的「可见性承诺」

JMM 并不规定具体实现，而是给出一组 **happens-before** 规则——如果操作 A happens-before 操作 B，那么 A 的结果对 B 可见。常见规则如下：

```mermaid
flowchart TD
    R1["程序次序规则<br/>单线程内按代码顺序<br/>（重排序后仍保持 as-if-serial）"]
    R2["监视器锁规则<br/>unlock 先行发生于<br/>后续对同一锁的 lock"]
    R3["volatile 规则<br/>对 volatile 的写<br/>先行发生于后续读"]
    R4["线程启动规则<br/>Thread.start() 先行于<br/>该线程内的任何操作"]
    R5["线程终止规则<br/>线程内所有操作<br/>先行于 Thread.join() 返回"]
    R6["中断规则<br/>interrupt() 先行于<br/>被中断线程检测到中断"]
    R7["对象终结规则<br/>构造函数执行完成<br/>先行于 finalize()"]
    R8["传递性<br/>A→B 且 B→C<br/>则 A→C"]
    R1 --> R8
    R2 --> R8
    R3 --> R8
    R4 --> R8
    R5 --> R8
    R6 --> R8
    R7 --> R8
```

图解说明：

- happens-before 是**偏序关系**，只保证「前面对后面的可见」，不保证两者在时间上真的先后执行（重排序仍可发生）。
- 实际开发中最常用来「搭桥」的是**传递性**：`volatile` 写 → 读 建立了 happens-before，于是普通变量的修改也能顺带变得可见。
- 面试常考的一句话：**「volatile 变量的读和写之间构成 happens-before，因此它前面的普通写对后续线程可见」**——这正是双重检查锁（DCL）里必须加 `volatile` 的原因之一。

```text
happens-before 的「搭桥」效果（volatile 读写的传递性）

  线程 A                              线程 B
  ------                              ------
  int a = 1;              (1) 普通写
  flag = true;            (2) volatile 写  ──┐
                                              │  volatile 规则
                                              │  (2) → (3)
  --------------------------------------------│------------------
                                              │
  if (flag) {              (3) volatile 读 ◄──┘
      assert a == 1;       (4) 读普通变量
  }

  程序次序规则：(1) → (2)，(3) → (4)
  传递性：(1) → (2) → (3) → (4)
  结论：B 一定能看到 a == 1

  反例：把 flag 的 volatile 去掉
  → (2) 与 (3) 之间没有 happens-before 关系
  → B 可能读到 flag == true 但 a == 0（指令重排或副本未刷新）
```

图解说明：

- 这张图解释了「为什么一个 volatile 变量能顺带保护它旁边的普通变量」：靠的是程序次序规则 + volatile 规则 + 传递性的组合。
- 反例是 DCL 单例里 `instance` 不加 `volatile` 时出现「拿到非 null 但对象还没初始化完」的根因。
- 记忆口诀：**volatile 是「边界」**——边界之前的写，对边界之后的读全部可见。

## 三、JVM 逻辑内存模型：运行时数据区

JVM的逻辑内存模型如下：

| 区域 | 线程私有/共享 | 存放内容 | 可能异常 |
| --- | --- | --- | --- |
| 程序计数器 | 线程私有 | 当前字节码指令地址 | 无 OOM |
| Java 虚拟机栈 | 线程私有 | 栈帧（局部变量表、操作数栈、动态链接、方法出口） | StackOverflowError / OutOfMemoryError |
| 本地方法栈 | 线程私有 | Native 方法栈帧 | StackOverflowError / OutOfMemoryError |
| Java 堆 | 线程共享 | 对象实例与数组 | OutOfMemoryError |
| 方法区 | 线程共享 | 类信息、常量、静态变量、JIT 代码 | OutOfMemoryError |
| 运行时常量池 | 线程共享（方法区的一部分） | 字面量、符号引用、动态常量 | OutOfMemoryError |
| 直接内存 | 不属于运行时数据区 | 堆外内存（DirectByteBuffer） | OutOfMemoryError |

```mermaid
mindmap
  root((JVM 运行时数据区))
    线程私有
      程序计数器
        当前字节码地址
        唯一不 OOM 的区域
      虚拟机栈
        栈帧
          局部变量表
          操作数栈
          动态链接
          方法出口
        SOE / OOM
      本地方法栈
        Native 栈帧
        HotSpot 中与虚拟机栈合并
    线程共享
      Java 堆
        新生代
          Eden
          From Survivor
          To Survivor
        老年代
        TLAB
        OOM
      方法区
        类信息
        静态变量
        JIT 代码
        运行时常量池
        永久代 → 元空间
    规范之外
      直接内存
        DirectByteBuffer
        不受 -Xmx 约束
```

图解说明：

- 先按「线程私有 / 线程共享」切一刀，再按「存什么 / 抛什么异常」记，比死记五个名字好记得多。
- 只有**程序计数器**是规范中明确不会 OOM 的区域；栈类区域优先抛 `StackOverflowError`，堆与方法区抛 `OutOfMemoryError`。
- 「直接内存」在规范之外但照样会 OOM，且不计入 `-Xmx`，是容器环境里最容易被漏算的一块。

### 1. 程序计数器

程序计数器（Program Counter Register）是一块较小的内存空间，它的作用可以看做是当前线程所执行的字节码的行号指示器。在虚拟机的概念模型里（仅是概念模型，各种虚拟机可能会通过一些更高效的方式去实现），字节码解释器工作时就是通过改变这个计数器的值来选取下一条需要执行的字节码指令，分支、循环、跳转、异常处理、线程恢复等基础功能都需要依赖这个计数器来完成。由于 Java 虚拟机的多线程是通过线程轮流切换并分配处理器执行时间的方式来实现的，在任何一个确定的时刻，一个处理器（对于多核处理器来说是一个内核）只会执行一条线程中的指令。因此，为了线程切换后能恢复到正确的执行位置，每条线程都需要有一个独立的程序计数器，各条线程之间的计数器互不影响，独立存储，我们称这类内存区域为“线程私有”的内存。如果线程正在执行的是一个Java 方法，这个计数器记录的是正在执行的虚拟机字节码指令的地址；如果正在执行的是Natvie 方法，这个计数器值则为空（Undefined）。此内存区域是唯一一个在Java 虚拟机规范中没有规定任何OutOfMemoryError 情况的区域。

要点补充：

- 程序计数器是**唯一一个既不会 OOM 也不会 SOE** 的区域；
- 它是理解「线程切换后如何恢复执行位置」的关键，面试常问。

### 2. Java 虚拟机栈

与程序计数器一样，Java 虚拟机栈（Java Virtual Machine Stacks）也是线程私有的，它的生命周期与线程相同。虚拟机栈描述的是 Java 方法执行的内存模型：每个方法被执行的时候都会同时创建一个栈帧（Stack Frame ①）用于存储局部变量表、操作栈、动态链接、方法出口等信息。每一个方法被调用直至执行完成的过程，就对应着一个栈帧在虚拟机栈中从入栈到出栈的过程。经常有人把Java 内存区分为堆内存（Heap）和栈内存（Stack），这种分法比较粗糙，Java 内存区域的划分实际上远比这复杂。这种划分方式的流行只能说明大多数程序员最关注的、与对象内存分配关系最密切的内存区域是这两块。其中所指的“堆”在后面会专门讲述，而所指的“栈”就是现在讲的虚拟机栈，或者说是虚拟机栈中的局部变量表部分。

局部变量表存放了编译期可知的各种基本数据类型（boolean、byte、char、short、int、float、long、double）、对象引用（reference 类型，它不等同于对象本身，根据不同的虚拟机实现，它可能是一个指向对象起始地址的引用指针，也可能指向一个代表对象的句柄或者其他与此对象相关的位置）和returnAddress 类型（指向了一条字节码指令的地址）。其中64 位长度的long 和double 类型的数据会占用2 个局部变量空间（Slot），其余的数据类型只占用1 个。局部变量表所需的内存空间在编译期间完成分配，当进入一个方法时，这个方法需要在帧中分配多大的局部变量空间是完全确定的，在方法运行期间不会改变局部变量表的大小。

在Java 虚拟机规范中，对这个区域规定了两种异常状况：如果线程请求的栈深度大于虚拟机所允许的深度，将抛出StackOverflowError 异常；如果虚拟机栈可以动态扩展（当前大部分的Java 虚拟机都可动态扩展，只不过Java 虚拟机规范中也允许固定长度的虚拟机栈），当扩展时无法申请到足够的内存时会抛出OutOfMemoryError 异常。

栈帧（Stack Frame）四部分的职责：

| 组成部分 | 作用 |
| --- | --- |
| 局部变量表 | 存放基本类型、reference、returnAddress；`long`/`double` 占 2 个 Slot |
| 操作数栈 | 字节码指令执行时的「计算工作区」，与局部变量表配合完成运算 |
| 动态链接 | 指向运行时常量池中该栈帧所属方法的符号引用，支撑「运行时解析调用」 |
| 方法出口 | 记录方法正常返回或异常退出时，调用者应恢复的执行位置 |

验证 StackOverflowError 的最小示例：

```java
public class StackOverflowDemo {
    private int depth = 0;

    public void recurse() {
        depth++;
        recurse(); // 无终止条件，栈帧不断入栈
    }

    public static void main(String[] args) {
        StackOverflowDemo d = new StackOverflowDemo();
        try {
            d.recurse();
        } catch (StackOverflowError e) {
            System.out.println("stack depth = " + d.depth);
            e.printStackTrace();
        }
    }
}
```

输出说明：会打印一个远大于默认栈容量的递归深度后抛出 `StackOverflowError`；用 `-Xss256k` 缩小栈容量，深度会明显变小。**注意不要在生产代码里捕获 StackOverflowError 后继续执行，栈已满，继续操作风险很大。**

### 3. 本地方法栈

本地方法栈（Native Method Stacks）与虚拟机栈所发挥的作用是非常相似的，其区别不过是虚拟机栈为虚拟机执行 Java 方法（也就是字节码）服务，而本地方法栈则是为虚拟机使用到的 Native 方法服务。虚拟机规范中对本地方法栈中的方法使用的语言、使用方式与数据结构并没有强制规定，因此具体的虚拟机可以自由实现它。甚至有的虚拟机（譬如 Sun HotSpot 虚拟机）直接就把本地方法栈和虚拟机栈合二为一。与虚拟机栈一样，本地方法栈区域也会抛出 StackOverflowError 和 OutOfMemoryError 异常。

### 4. Java 堆

对于大多数应用来说，Java 堆（Java Heap）是Java 虚拟机所管理的内存中最大的一块。Java 堆是被所有线程共享的一块内存区域，在虚拟机启动时创建。此内存区域的唯一目的就是存放对象实例，几乎所有的对象实例都在这里分配内存。这一点在Java 虚拟机规范中的描述是：所有的对象实例以及数组都要在堆上分配①，但是随着JIT 编译器的发展与逃逸分析技术的逐渐成熟，栈上分配、标量替换②优化技术将会导致一些微妙的变化发生，所有的对象都分配在堆上也渐渐变得不是那么“绝对”了。Java 堆是垃圾收集器管理的主要区域，因此很多时候也被称做“GC 堆”（Garbage Collected Heap，幸好国内没翻译成“垃圾堆”）。如果从内存回收的角度看，由于现在收集器基本都是采用的分代收集算法，所以Java 堆中还可以细分为：新生代和老年代；再细致一点的有Eden 空间、From Survivor 空间、To Survivor 空间等。如果从内存分配的角度看，线程共享的Java 堆中可能划分出多个线程私有的分配缓冲区（Thread Local Allocation Buffer，TLAB）。不过，无论如何划分，都与存放内容无关，无论哪个区域，存储的都仍然是对象实例，进一步划分的目的是为了更好地回收内存，或者更快地分配内存。在本章中，我们仅仅针对内存区域的作用进行讨论，Java 堆中的上述各个区域的分配和回收等细节将会是下一章的主题。根据Java 虚拟机规范的规定，Java 堆可以处于物理上不连续的内存空间中，只要逻辑上是连续的即可，就像我们的磁盘空间一样。在实现时，既可以实现成固定大小的，也可以是可扩展的，不过当前主流的虚拟机都是按照可扩展来实现的（通过-Xmx 和-Xms 控制）。如果在堆中没有内存完成实例分配，并且堆也无法再扩展时，将会抛出 OutOfMemoryError 异常。

补充理解：

- **堆是 GC 的主战场**，堆大小由 `-Xms`（初始）与 `-Xmx`（最大）控制；两者相等可以减少扩容带来的停顿；
- **分代收集**：新生代（Eden + 两个 Survivor）、老年代。对象先在 Eden 分配，Minor GC 后存活对象进入 Survivor，超过一定「年龄」晋升老年代；
- **TLAB** 是线程私有的分配缓冲区，减少多线程分配对象时的锁竞争；
- **逃逸分析**：若 JIT 判定对象未逃逸出方法，可能做栈上分配或标量替换，从而让「对象一定在堆上」不再绝对。

堆 OOM 的最小示例：

```java
import java.util.ArrayList;
import java.util.List;

public class HeapOomDemo {
    public static void main(String[] args) {
        List<byte[]> list = new ArrayList<>();
        int i = 0;
        try {
            while (true) {
                list.add(new byte[1024 * 1024]); // 每次 1MB，持续持有
                i++;
            }
        } catch (OutOfMemoryError e) {
            System.out.println("allocated ~" + i + " MB before OOM");
        }
    }
}
```

运行方式与输出说明：

```bash
java -Xms20m -Xmx20m -XX:+HeapDumpOnOutOfMemoryError HeapOomDemo
```

会输出已分配的大致 MB 数，然后抛出 `java.lang.OutOfMemoryError: Java heap space`；`-XX:+HeapDumpOnOutOfMemoryError` 会在退出时生成 `.hprof` 快照，可用 Eclipse MAT / VisualVM 分析是哪个对象占满了堆。

### 5. 方法区

方法区（Method Area）与 Java 堆一样，是各个线程共享的内存区域，它用于存储已被虚拟机加载的类信息、常量、静态变量、即时编译器编译后的代码等数据。虽然 Java 虚拟机规范把方法区描述为堆的一个逻辑部分，但是它却有一个别名叫做 Non-Heap（非堆），目的应该是与Java 堆区分开来。对于习惯在 HotSpot 虚拟机上开发和部署程序的开发者来说，很多人愿意把方法区称为“永久代”（Permanent Generation），本质上两者并不等价，仅仅是因为 HotSpot 虚拟机的设计团队选择把GC 分代收集扩展至方法区，或者说使用永久代来实现方法区而已。对于其他虚拟机（如 BEA JRockit、IBM J9 等）来说是不存在永久代的概念的。即使是 HotSpot 虚拟机本身，根据官方发布的路线图信息，现在也有放弃永久代并“搬家”至 Native Memory 来实现方法区的规划了。Java 虚拟机规范对这个区域的限制非常宽松，除了和 Java 堆一样不需要连续的内存和可以选择固定大小或者可扩展外，还可以选择不实现垃圾收集。相对而言，垃圾收集行为在这个区域是比较少出现的，但并非数据进入了方法区就如永久代的名字一样“永久”存在了。这个区域的内存回收目标主要是针对常量池的回收和对类型的卸载，一般来说这个区域的回收“成绩”比较难以令人满意，尤其是类型的卸载，条件相当苛刻，但是这部分区域的回收确实是有必要的。在 Sun 公司的 BUG 列表中，曾出现过的若干个严重的BUG 就是由于低版本的 HotSpot 虚拟机对此区域未完全回收而导致内存泄漏。根据 Java 虚拟机规范的规定，当方法区无法满足内存分配需求时，将抛出 OutOfMemoryError 异常。

版本演进提示（以具体版本为准）：

- JDK 7 及以前：HotSpot 用**永久代（Permanent Generation）**实现方法区，由 `-XX:PermSize` / `-XX:MaxPermSize` 控制；
- JDK 8 起：永久代被移除，方法区改由**元空间（Metaspace）**实现，使用**本地内存（Native Memory）**，由 `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize` 控制；
- 因此「永久代」与「方法区」是**实现与规范**的关系，不等价；
- 方法区仍可能 OOM，典型场景是动态生成大量类（CGLIB 代理、反射、动态编译）导致 Metaspace 溢出，报 `OutOfMemoryError: Metaspace`。

### 6. 运行时常量池

运行时常量池（Runtime Constant Pool）是方法区的一部分。Class 文件中除了有类的版本、字段、方法、接口等描述等信息外，还有一项信息是常量池（Constant PoolTable），用于存放编译期生成的各种字面量和符号引用，这部分内容将在类加载后存放到方法区的运行时常量池中。Java 虚拟机对Class 文件的每一部分（自然也包括常量池）的格式都有严格的规定，每一个字节用于存储哪种数据都必须符合规范上的要求，这样才会被虚拟机认可、装载和执行。但对于运行时常量池，Java 虚拟机规范没有做任何细节的要求，不同的提供商实现的虚拟机可以按照自己的需要来实现这个内存区域。不过，一般来说，除了保存 Class 文件中描述的符号引用外，还会把翻译出来的直接引用也存储在运行时常量池中。运行时常量池相对于 Class 文件常量池的另外一个重要特征是具备动态性，Java 语言并不要求常量一定只能在编译期产生，也就是并非预置入 Class 文件中常量池的内容才能进入方法区运行时常量池，运行期间也可能将新的常量放入池中，这种特性被开发人员利用得比较多的便是 String 类的 intern() 方法。既然运行时常量池是方法区的一部分，自然会受到方法区内存的限制，当常量池无法再申请到内存时会抛出 OutOfMemoryError 异常。

示例（`intern()` 的行为）：

```java
String a = new String("hello"); // 堆上新建对象，池中另有字面量 "hello"
String b = a.intern();          // 返回池中 "hello" 的引用
System.out.println(a == b);     // false：a 在堆，b 在池
System.out.println(b == "hello"); // true：字面量也在池中
```

输出说明：第一行 `false` 说明 `new String(...)` 创建的是堆对象；第二行 `true` 说明 `intern()` 返回的是池中已有对象的引用。**注意 `intern()` 的具体行为在不同 JDK 版本有差异（例如字符串常量池在 JDK 7 后被移到堆中），以具体版本为准。**

### 7. 直接内存

直接内存（Direct Memory）并不是虚拟机运行时数据区的一部分，也不是 Java 虚拟机规范中定义的内存区域，但是这部分内存也被频繁地使用，而且也可能导致 OutOfMemoryError 异常出现。在 JDK 1.4 中新加入了 NIO（New Input/Output）类，引入了一种基于通道（Channel）与缓冲区（Buffer）的 I/O 方式，它可以使用Native 函数库直接分配堆外内存，然后通过一个存储在 Java 堆里面的 DirectByteBuffer 对象作为这块内存的引用进行操作。这样能在一些场景中显著提高性能，因为避免了在 Java 堆和 Native 堆中来回复制数据。显然，本机直接内存的分配不会受到 Java 堆大小的限制，但是，既然是内存，则肯定还是会受到本机总内存（包括 RAM 及 SWAP 区或者分页文件）的大小及处理器寻址空间的限制。服务器管理员配置虚拟机参数时，一般会根据实际内存设置-Xmx 等参数信息，但经常会忽略掉直接内存，使得各个内存区域的总和大于物理内存限制（包括物理上的和操作系统级的限制），从而导致动态扩展时出现 OutOfMemoryError 异常。

示例：

```java
import java.nio.ByteBuffer;

public class DirectMemoryDemo {
    public static void main(String[] args) {
        // 分配 64MB 堆外内存；实际分配发生在 Native 侧，Java 堆里只有一个很小的 DirectByteBuffer 对象
        ByteBuffer buffer = ByteBuffer.allocateDirect(64 * 1024 * 1024);
        buffer.putInt(42);
        System.out.println("direct buffer capacity = " + buffer.capacity());
        System.out.println("isDirect = " + buffer.isDirect());
    }
}
```

输出说明：会打印容量与 `isDirect = true`。注意堆外内存**不受 `-Xmx` 约束**，只能通过 `-XX:MaxDirectMemorySize` 单独限制（以具体版本为准），且堆外内存只能依赖 Cleaner/显式释放或 GC 回收 `DirectByteBuffer` 对象时顺带释放，因此**大量堆外内存 + GC 不频繁**是常见的「进程 RSS 高但堆不大」的原因。

## 四、对象是怎么被访问的：句柄 vs 直接指针

逻辑内存模型我们已经看到了，那当我们建立一个对象的时候是怎么进行访问的呢？在 Java 语言中，对象访问是如何进行的？对象访问在 Java 语言中无处不在，是最普通的程序行为，但即使是最简单的访问，也会却涉及 Java 栈、Java 堆、方法区这三个最重要内存区域之间的关联关系，如下面的这句代码：Object obj = new Object();假设这句代码出现在方法体中，那“Object obj”这部分的语义将会反映到 Java 栈的本地变量表中，作为一个 reference 类型数据出现。而“new Object()”这部分的语义将会反映到 Java 堆中，形成一块存储了 Object 类型所有实例数据值（Instance Data，对象中各个实例字段的数据）的结构化内存，根据具体类型以及虚拟机实现的对象内存布局（Object Memory Layout）的不同，这块内存的长度是不固定的。另外，在 Java 堆中还必须包含能查找到此对象类型数据（如对象类型、父类、实现的接口、方法等）的地址信息，这些类型数据则存储在方法区中。由于 reference 类型在 Java 虚拟机规范里面只规定了一个指向对象的引用，并没有定义这个引用应该通过哪种方式去定位，以及访问到 Java 堆中的对象的具体位置，因此不同虚拟机实现的对象访问方式会有所不同，主流的访问方式有两种：使用句柄和直接指针。如果使用句柄访问方式，Java 堆中将会划分出一块内存来作为句柄池，reference 中存储的就是对象的句柄地址，而句柄中包含了对象实例数据和类型数据各自的具体地址信息，如下图所示：

```text
【句柄方式】
Java 栈 (reference) ──► 句柄池 (句柄) ──┬──► 实例数据（堆）
                                          └──► 类型数据（方法区）
```

如果使用直接指针访问方式，Java 堆对象的布局中就必须考虑如何放置访问类型数据的相关信息，reference 中直接存储的就是对象地址，如下图所示：

```text
【直接指针方式】
Java 栈 (reference) ──► 对象（堆）──► 对象头中含类型数据指针 ──► 类型数据（方法区）
```

这两种对象的访问方式各有优势，使用句柄访问方式的最大好处就是 reference 中存储的是稳定的句柄地址，在对象被移动（垃圾收集时移动对象是非常普遍的行为）时只会改变句柄中的实例数据指针，而 reference 本身不需要被修改。使用直接指针访问方式的最大好处就是速度更快，它节省了一次指针定位的时间开销，由于对象的访问在 Java 中非常频繁，因此这类开销积少成多后也是一项非常可观的执行成本。

补充：HotSpot 采用**直接指针**方式，所以对象头里需要存放类型指针；同时 GC 把对象移动位置（如复制/整理算法）后，必须同步修正所有指向它的 reference。这也是「GC 停顿」与「写屏障」开销的一部分来源。

## 五、典型排查命令与工具

```bash
# 启动时指定内存与诊断参数
java -Xms512m -Xmx1g -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=./heap.hprof -jar app.jar

# 查看进程与参数（jcmd 需与目标 JVM 同版本）
jcmd                      # 列出本机 Java 进程
jcmd <pid> VM.flags       # 查看该进程的启动参数
jcmd <pid> GC.heap_info   # 查看堆使用概况
jcmd <pid> Thread.print   # 打印线程栈（等价于 jstack）

# 经典工具（部分工具在 JDK 9+ 不再随 JDK 分发，需单独下载）
jstack <pid>              # 线程栈快照，排查死锁、阻塞
jmap -heap <pid>          # 堆使用详情
jstat -gcutil <pid> 1000  # 每秒打印一次 GC 与内存使用率
```

输出说明：`jcmd <pid> Thread.print` 会输出每个线程的名字、状态与调用栈；`jstat -gcutil` 的列包含新生代/老年代使用率与 GC 次数与耗时，用于判断是否频繁 Full GC。**具体参数与字段含义以具体 JDK 版本为准。**

## 六、常见问题与注意事项

1. **把「JMM」和「JVM 内存区域」混着讲**：前者是并发可见性规则，后者是内存划分，面试与实践中要分清。
2. **`OutOfMemoryError` 的位置不一样，原因也不一样**：`Java heap space`（堆）、`Metaspace`（方法区/元空间）、`Direct buffer memory`（堆外）、`unable to create native thread`（线程过多/内存不足）、`GC overhead limit exceeded`（GC 过于频繁但回收效果差）。
3. **`StackOverflowError` 几乎都是无限递归**；深递归场景可考虑改写成循环或显式栈，或调大 `-Xss`（但线程数 × 栈大小会吃掉大量内存）。
4. **只调 `-Xmx` 不够**：还要考虑元空间、直接内存、线程栈与 JVM 自身开销，容器环境下尤其要注意「容器内存上限 < JVM 估算的最大内存」导致进程被 OOM Killer 杀掉。
5. **堆越大越好吗**：不是。堆过大导致 GC 停顿时间变长、内存占用成本高；应根据数据量与延迟要求设定。
6. **字符串常量池位置随版本变化**：JDK 7 起移到堆中，`intern()` 行为与内存占用需按实际版本判断。
7. **看到 RSS 很高但堆很小时**：优先怀疑堆外内存（DirectByteBuffer、NIO、Netty、JNI、线程栈），用 NMT（Native Memory Tracking）或 `jcmd <pid> VM.native_memory` 观察（参数以具体版本为准）。
8. **不要用 `System.gc()` 解决问题**：它只是建议，行为依赖收集器与参数；排查 OOM 的正确姿势是保留现场（dump）后离线分析。

## 七、小结

从物理机的「CPU 多级缓存 + 缓存一致性协议」出发，Java 在语言层面抽象出了 JMM：线程共享主存、各自持有工作内存，通过 `lock/unlock/read/load/use/assign/store/write` 八种操作定义交互规则，并保证原子性、可见性、有序性（`volatile`/`synchronized`/`final` 是主要手段）。而在 JVM 内部，内存被划分为**程序计数器、虚拟机栈、本地方法栈、Java 堆、方法区（含运行时常量池）**五大运行时数据区，另有规范之外的**直接内存**。各区域的线程归属、存放内容与异常类型各不相同（PC 无 OOM；栈可能 SOE/OOM；堆、方法区、直接内存可能 OOM）。对象访问则有两种主流实现：**句柄（reference 稳定）** 与 **直接指针（更快）**，HotSpot 采用后者。掌握这张「区域 + 异常 + 工具」对照表，基本可以覆盖绝大多数 JVM 内存相关的定位与分析工作。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-oracle](java-oracle.md)
