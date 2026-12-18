---
title: jvm组成
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# jvm组成

> **一句话**：JVM 是一台由「类加载子系统 + 运行时数据区 + 执行引擎 + JNI/本地方法库」拼成的虚拟计算机，线上问题基本都能归到这五个部件中的某一个。

JVM（Java Virtual Machine，Java 虚拟机）是 Java 平台"一次编写，到处运行"（Write Once, Run Anywhere）的核心。它并不是一个神秘的黑盒，而是一台由 **类加载子系统、运行时数据区、执行引擎、本地方法接口、本地方法库** 五大部件构成的"虚拟计算机"。理解这五个部件各自的职责与协作方式，是排查 `OutOfMemoryError`、`StackOverflowError`、GC 停顿、类加载冲突等生产问题的基础。

需要说明的是，本文按《Java 虚拟机规范》（Java Virtual Machine Specification）的**逻辑结构**来描述。具体实现（HotSpot、OpenJ9、GraalVM 等）在物理存储上可能与逻辑划分不完全一致，且不同 JDK 版本之间存在差异（例如 JDK 8 之前方法区以永久代实现，JDK 8 起改为元空间）。涉及版本敏感的内容，本文会明确标注"以具体版本为准"。

## 一、JVM 整体结构

一个标准的 JVM 逻辑上可以画成下面这张图：

```text
                    +---------------------------+
   .java 源文件 --> |  javac（前端编译器）       |
                    +---------------------------+
                                 |
                            .class 字节码
                                 |
   +-----------------------------v--------------------------------+
   |                          JVM 进程                             |
   |                                                              |
   |  +------------------+        +---------------------------+   |
   |  | 类加载子系统      | -----> |      运行时数据区          |   |
   |  | (Class Loader)   |        |  方法区/元空间  堆         |   |
   |  +------------------+        |  虚拟机栈  本地方法栈       |   |
   |                              |  程序计数器                |   |
   |                              +---------------------------+   |
   |                                        |                     |
   |                                        v                     |
   |  +------------------------------------------------+          |
   |  | 执行引擎：解释器 + JIT 即时编译器 + 垃圾回收器    |          |
   |  +------------------------------------------------+          |
   |                        |                                     |
   |  +---------------------v---------+   +-------------------+  |
   |  | 本地方法接口（JNI）            |-->| 本地方法库（C/C++）|  |
   |  +-------------------------------+   +-------------------+  |
   +--------------------------------------------------------------+
```

用一句话概括数据流：**类加载子系统** 把字节码读进来变成运行时数据结构放进 **运行时数据区**；**执行引擎** 反复从运行时数据区取出指令执行，执行过程中产生的垃圾由执行引擎里的 **垃圾回收器** 回收；执行引擎碰到需要调用 C/C++ 实现的能力时，通过 **本地方法接口（JNI）** 进入 **本地方法库**。

```mermaid
flowchart TD
    SRC[".java 源文件"] --> JAVAC["javac 前端编译器"]
    JAVAC --> CLS[".class 字节码"]
    CLS --> CL["类加载子系统<br/>加载 / 链接 / 初始化"]
    CL -->|生成运行时数据结构| MDA["运行时数据区"]
    MDA --> EE["执行引擎"]
    EE --> INT["解释器<br/>启动快、跑得慢"]
    EE --> JIT["JIT 即时编译器<br/>C1 / C2 / 分层编译"]
    EE --> GC["垃圾回收器<br/>回收堆中不可达对象"]
    GC -->|回收| MDA
    EE -->|遇到 native 方法| JNI["本地方法接口 JNI"]
    JNI --> LIB["本地方法库 C/C++"]
```

图解说明：

- 这张图与上面的 ASCII 图是同一件事的两种画法：横向看是「源码 → 字节码 → JVM」，纵向看是 JVM 内部五大部件的协作。
- 执行引擎是「三合一」的：解释器负责冷启动，JIT 负责热点提速，GC 负责回收——三者都围绕运行时数据区转。
- JNI 是唯一一条**离开 JVM 托管内存**的出口，也是本地内存泄漏与进程直接崩溃的来源。

```mermaid
sequenceDiagram
    participant App as Java 代码
    participant CL as 类加载子系统
    participant MA as 方法区/元空间
    participant Heap as 堆
    participant EE as 执行引擎
    App->>CL: 请求加载 com.example.Foo
    CL->>CL: 读取 .class 字节流
    CL->>MA: 生成类型信息、运行时常量池
    CL->>Heap: 生成 java.lang.Class 对象
    EE->>MA: 取字节码指令
    EE->>Heap: 取操作数、创建对象
    EE->>EE: 解释执行 / JIT 编译执行
    EE->>Heap: 产生垃圾对象
    EE->>EE: GC 可达性分析 + 回收
```

图解说明：

- 一次类加载会**同时**在方法区（元空间）留下类型信息、在堆里留下 `Class` 对象——这是「同一个类在堆和方法区都有痕迹」的原因。
- 执行引擎的每一次取指令、取操作数都要回到运行时数据区，所以内存区域布局直接决定执行效率。
- GC 也挂在执行引擎这条线上：它读的是堆里的引用关系，写回的是回收后的堆布局。

## 二、类加载子系统（Class Loader Subsystem）

### 2.1 职责

类加载子系统负责把 `.class` 文件（也可能来自网络、动态生成的字节码）读入 JVM，并完成：

1. **加载（Loading）**：通过类的全限定名获取二进制字节流，并在方法区中生成运行时数据结构，同时在堆中生成一个 `java.lang.Class` 对象作为访问入口。
2. **链接（Linking）**，细分为三步：
   - **验证（Verification）**：校验字节码格式、语义是否合法，防止恶意或损坏的字节码破坏 JVM 自身。这一步是 Java 平台安全性的重要屏障。
   - **准备（Preparation）**：为类变量（static 字段）分配内存并设置**零值**。注意此时还不会执行代码里的初始化语句，例如 `static int a = 5;` 在准备阶段 `a` 的值是 `0` 而不是 `5`。
   - **解析（Resolution）**：把常量池中的符号引用（Symbolic Reference）替换为直接引用（Direct Reference）。解析可以在初始化之前或之后进行，取决于具体实现。
3. **初始化（Initialization）**：真正执行类构造器 `<clinit>()` 方法，即执行 `static` 代码块和 static 字段的赋值语句。JVM 规范保证类的初始化是线程安全的。

### 2.2 类的生命周期

```text
加载 --> 验证 --> 准备 --> 解析 --> 初始化 --> 使用 --> 卸载
        \______ 链接 ______/
```

注意"解析"阶段的位置在规范中是弹性的，某些实现会把它推迟到首次使用某个符号引用时（惰性解析）。

```mermaid
stateDiagram-v2
    [*] --> 加载
    加载 --> 验证: 链接开始
    验证 --> 准备: 字节码合法
    准备 --> 解析: 静态变量已置零值
    解析 --> 初始化: 符号引用 → 直接引用
    初始化 --> 使用: 执行 &lt;clinit&gt;()
    使用 --> 卸载: 类加载器不可达且无实例
    卸载 --> [*]
    note right of 准备
      static int a = 5
      此阶段 a == 0
    end note
    note right of 初始化
      真正执行 static 块
      JVM 保证线程安全
    end note
```

图解说明：

- 「准备」只给静态变量分配内存并置**零值**，赋值语句留到「初始化」阶段的 `<clinit>()` 才执行——这是面试最常考的细节。
- 「解析」在规范中位置弹性，实现可以推迟到首次用到某个符号引用时才做（惰性解析）。
- 「卸载」条件极苛刻：类加载器本身不可达、堆中无该类的实例、也没有其他地方引用它；只要类加载器泄漏，它加载的所有类都卸不掉。

### 2.3 双亲委派模型（Parents Delegation Model）

JVM 的类加载器形成一棵层次树：

| 类加载器 | 负责加载的内容 | 说明 |
| --- | --- | --- |
| 引导类加载器（Bootstrap ClassLoader） | `JAVA_HOME/lib` 下的核心类库，如 `java.lang.*` | 由 C/C++ 实现，是 JVM 的一部分，Java 代码中拿不到它的引用（`getClassLoader()` 返回 `null`） |
| 扩展类加载器（Extension ClassLoader） | `JAVA_HOME/lib/ext` 目录或 `java.ext.dirs` 指定的目录 | JDK 9 之后逐步被模块化机制取代 |
| 应用程序类加载器（Application / System ClassLoader） | `-classpath`、`-cp` 或 `CLASSPATH` 指定的路径 | 加载我们自己写的类和第三方 jar，是默认的类加载器 |
| 自定义类加载器 | 任意来源（网络、加密字节码、热部署目录） | 继承 `java.lang.ClassLoader` 实现 |

**双亲委派**的含义是：当一个类加载器收到加载请求时，它**不会自己先加载**，而是先把请求委派给父加载器；父加载器加载不到（在自己的搜索范围内找不到），才由子加载器自己尝试加载。

这样做有两个核心好处：

1. **保证类的唯一性**：同一个类（如 `java.lang.Object`）无论从哪个类加载器发起请求，最终都由引导类加载器加载，得到的是同一个 `Class` 对象，避免"同一个类被加载多次导致类型不兼容"。
2. **保证安全性**：防止用户自定义的 `java.lang.String` 之类同名类覆盖核心类库。

```java
public class ClassLoaderDemo {
    public static void main(String[] args) {
        // 打印类加载器层次
        ClassLoader cl = ClassLoaderDemo.class.getClassLoader();
        while (cl != null) {
            System.out.println(cl.getClass().getName());
            cl = cl.getParent();
        }
        System.out.println("引导类加载器: " + String.class.getClassLoader()); // null
    }
}
```

典型输出（不同 JDK 版本类名可能不同）：

```text
jdk.internal.loader.ClassLoaders$AppClassLoader
jdk.internal.loader.ClassLoaders$PlatformClassLoader
引导类加载器: null
```

`getParent()` 返回 `null` 表示父加载器是引导类加载器，因为引导类加载器不是 Java 对象。

**打破双亲委派**的典型场景：JDBC 的 SPI（`java.sql.Driver` 由引导类加载器加载，但实现类在应用 classpath 中）、Tomcat 的 WebAppClassLoader（每个 Web 应用一套类加载器实现应用隔离与热部署）、OSGi 的网状类加载模型。

```mermaid
sequenceDiagram
    participant App as 业务代码
    participant AC as 应用程序类加载器
    participant EC as 扩展/平台类加载器
    participant BC as 引导类加载器
    App->>AC: loadClass("com.example.Foo")
    AC->>EC: 先委派给父加载器
    EC->>BC: 继续向上委派
    BC--xEC: 找不到（不在核心类库）
    EC--xAC: 我也找不到
    AC->>AC: 自己加载（classpath 命中）
    AC-->>App: 返回 Class 对象
    Note over App,BC: 委派是「自下而上」，加载是「自上而下」<br/>父加载器加载不到才轮到子加载器
```

图解说明：

- 委派方向与加载方向**相反**：请求自下而上传递，真正的加载动作自上而下落地。
- 好处是同一个全限定名最终只会由「最顶层能加载它的那一级」加载，保证 `java.lang.Object` 全局唯一、防止核心类被覆盖。
- 打破双亲委派的本质是**让子加载器优先于父加载器**（或让加载顺序变成网状），代价是必须自己处理类重复加载与类型不兼容问题。

```text
双亲委派树形结构（逻辑示意）

                [ 引导类加载器 Bootstrap ]
                 加载 java.lang.* 等核心类
                   getClassLoader() == null
                            |
                            v
              [ 扩展 / 平台类加载器 Extension ]
                 加载 lib/ext 或模块路径下的类
                            |
                            v
            [ 应用程序类加载器 Application ]
                 加载 -classpath / -cp 上的类
                            |
                            v
                [ 自定义类加载器 Custom ]
                 网络 / 加密字节码 / 热部署目录

  向上：委派请求（"爸你先来"）
  向下：加载失败后回退（"爸不行我自己上"）
```

图解说明：

- 树中每一层都只在自己负责的搜索范围内找类，找不到就往下回退——所以「找不到」是一个正常的回退信号，不是错误。
- 引导类加载器不是 Java 对象（由 C/C++ 实现），因此 `getParent()` 拿到的是 `null`，`String.class.getClassLoader()` 也返回 `null`。
- Tomcat 的 WebAppClassLoader 是在「应用程序类加载器」下面再挂一层，且**优先自己加载**（先看 WEB-INF/classes 与 WEB-INF/lib），这样才能做到应用隔离与热部署。

### 2.4 常用诊断命令

```bash
# 查看某个类的加载来源
java -verbose:class com.example.Demo
# 查看类加载树与类加载器层次（JDK 自带）
java -Xlog:class+load=info com.example.Demo
# jcmd 查看已加载类统计（需要进程 PID）
jcmd <pid> VM.classloader_stats
jcmd <pid> VM.class_hierarchy
```

具体输出格式与可用选项随 JDK 版本变化，**以具体版本为准**。

## 三、运行时数据区（Runtime Data Areas）

这是 JVM 最核心的部分，也是面试和调优的重点。

```mermaid
flowchart TD
    subgraph SHARED["线程共享（随 JVM 生命周期）"]
        HEAP["堆 Heap<br/>对象实例与数组<br/>-Xms / -Xmx / -Xmn"]
        MA["方法区 / 元空间<br/>类型信息、常量、静态变量、JIT 代码缓存<br/>-XX:MaxMetaspaceSize"]
    end
    subgraph PRIVATE["线程私有（随线程生灭）"]
        PC["程序计数器 PC<br/>当前字节码指令地址"]
        STACK["虚拟机栈<br/>栈帧：局部变量表 / 操作数栈 / 动态链接 / 返回地址<br/>-Xss"]
        NSTACK["本地方法栈<br/>为 native 方法服务"]
    end
    HEAP --> GC["垃圾回收器<br/>只在堆与方法区动手"]
    MA --> GC
    STACK -->|引用指向对象| HEAP
    PC -->|取指令| MA
```

图解说明：

- 「线程共享 / 线程私有」是这块最实用的分类：共享区出问题影响整个进程（OOM），私有区出问题只影响单条线程（StackOverflow）。
- 栈帧里的引用是**指向堆中对象的指针**，所以栈上不存对象本体，只存句柄或引用——这决定了栈溢出和堆溢出的表现完全不同。
- 垃圾回收器的战场是堆与方法区（回收不再使用的类与常量），**程序计数器是唯一规范里没有规定 OOM 的区域**。

```text
运行时数据区（逻辑示意）

  [ 线程共享：随 JVM 进程生灭 ]
    堆 Heap
      |- 新生代 Young : Eden | Survivor From | Survivor To
      `- 老年代 Old / Tenured
    方法区 / 元空间（JDK 8 起使用本地内存）
      `- 类型信息 · 运行时常量池 · 静态变量 · JIT 代码缓存

  [ 线程私有：随线程生灭 ]
    虚拟机栈   : 栈帧 1 -> 栈帧 2 -> 栈帧 3（栈顶）
    本地方法栈 : native 调用链
    程序计数器 : 当前字节码指令地址（执行 native 时为空）

  数据流向：栈帧里的引用 ──► 指向堆中对象
            执行引擎      ──► 从方法区取指令
```

图解说明：

- 共享区决定「进程会不会被 OOM 打死」，私有区决定「这条线程还能不能继续跑」。
- 堆与方法区在逻辑上是两块，物理上元空间（JDK 8 起）用的是**本地内存**，所以 `-Xmx` 管不到它。
- 栈是「后进先出」的，方法调用链越深栈帧越多；递归失控时爆的是栈而不是堆。

### 3.1 程序计数器（Program Counter Register）

- **线程私有**，每条线程独立一份。
- 记录当前线程正在执行的**字节码指令地址**（如果执行的是本地方法，计数器值为空/Undefined）。
- 它是 JVM 规范中**唯一没有规定任何 `OutOfMemoryError` 情况**的区域。
- 作用：线程切换回来后能恢复执行位置；分支、循环、跳转、异常处理、线程恢复都依赖它。

### 3.2 虚拟机栈（Java Virtual Machine Stack）

- **线程私有**，生命周期与线程相同。
- 每调用一个 Java 方法，就会创建一个**栈帧（Stack Frame）** 压入虚拟机栈；方法返回时栈帧弹出。
- 每个栈帧包含四个部分：
  1. **局部变量表（Local Variable Table）**：存放方法参数和局部变量，以 slot 为单位；`long`/`double` 占两个 slot，其余类型占一个。
  2. **操作数栈（Operand Stack）**：字节码指令的工作台，指令从这里取操作数并把结果压回。
  3. **动态链接（Dynamic Linking）**：指向运行时常量池中该栈帧所属方法的引用，用于支持方法调用。
  4. **方法返回地址（Return Address）**：方法正常或异常返回后要继续执行的位置。
- 异常：
  - 栈深度超过 `-Xss` 限制抛 `StackOverflowError`。
  - 栈动态扩展时内存不足抛 `OutOfMemoryError`（HotSpot 的栈容量固定，通常表现为 `StackOverflowError`）。

```java
public class StackOverflowDemo {
    static int depth = 0;
    static void recurse() {
        depth++;
        recurse(); // 无限递归
    }
    public static void main(String[] args) {
        try {
            recurse();
        } catch (StackOverflowError e) {
            System.out.println("栈深度约为: " + depth);
        }
    }
}
```

典型输出（数值随 `-Xss` 与 JDK 版本变化）：

```text
栈深度约为: 18742
```

```text
虚拟机栈与栈帧（一次方法调用 = 一个栈帧）

  线程的虚拟机栈（-Xss 限制总深度）

    栈帧 3  recurse()      <-- 栈顶，当前正在执行
        局部变量表  [this][depth]      （long/double 占两个 slot）
        操作数栈    []                 （字节码指令的工作台）
        动态链接    -> 运行时常量池中该方法的引用
        返回地址    -> 调用点之后的那条指令
    栈帧 2  recurse()
    栈帧 1  main()

  压栈 = 调用方法；弹栈 = 方法返回或抛异常
  无限递归 -> 栈帧无限压入 -> 超过 -Xss -> StackOverflowError
```

图解说明：

- 局部变量表以 slot 为单位，`long`/`double` 占两个 slot，其余占一个；它的大小在编译期就确定了。
- 操作数栈是字节码指令的「工作台」：`iadd` 从这里弹两个操作数、压回一个结果。
- 动态链接让栈帧知道「我调的是常量池里的哪个方法」，返回地址保证方法结束后能回到调用点——两者是栈帧能自洽运行的关键。

### 3.3 本地方法栈（Native Method Stack）

- **线程私有**，与虚拟机栈作用类似，区别是它为 **native 方法**（C/C++ 实现）服务。
- HotSpot 中本地方法栈与虚拟机栈**合二为一**，用同一个 `-Xss` 参数控制（**以具体版本为准**）。

### 3.4 堆（Heap）

- **线程共享**，JVM 中最大的一块内存，几乎所有对象实例和数组都在堆上分配。
- **垃圾回收的主战场**。
- 从分代视角，经典 HotSpot 堆划分为：
  - **新生代（Young Generation）**：又分 **Eden 区** 和两个 **Survivor 区（From/To）**，默认比例 `8:1:1`（可用 `-XX:SurvivorRatio` 调整）。
  - **老年代（Old / Tenured Generation）**：存放长期存活的对象。
- **JDK 8 起永久代被移除，元空间（Metaspace）改为使用本地内存**，因此堆的参数 `-Xmx` 不再约束元空间。
- 常用参数：

```bash
-Xms512m          # 堆初始大小
-Xmx2g            # 堆最大大小（生产建议 Xms 与 Xmx 设为相同，避免运行时扩缩堆）
-Xmn512m          # 新生代大小
-XX:SurvivorRatio=8     # Eden:Survivor 比例
-XX:MaxTenuringThreshold=15  # 对象晋升老年代的年龄阈值
```

- 异常：堆无法扩展时抛 `OutOfMemoryError: Java heap space`；堆转储可用 `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=./dump.hprof` 配置。

```text
分代堆布局（经典 HotSpot 模型）

  新生代 Young
    +------------+-----------------+----------------+
    |   Eden     | Survivor From   |  Survivor To   |
    +------------+-----------------+----------------+
       默认 8          默认 1            默认 1

  老年代 Old / Tenured
    长期存活对象、大对象（如长数组）
    回收用标记-清除 / 标记-整理，频率低但耗时长（Major / Full GC）

  流转：新对象在 Eden 分配
        -> Minor GC 存活者复制到 Survivor
        -> 年龄达到 -XX:MaxTenuringThreshold 或 Survivor 装不下 -> 晋升老年代

  -Xmn 控制新生代大小；-XX:SurvivorRatio 控制 Eden : Survivor 比例
```

图解说明：

- 分代的前提假设是「绝大多数对象朝生夕死」，所以新生代用**复制算法**（快、但要留一半空间做 Survivor），老年代用标记-清除/标记-整理。
- Minor GC 只扫新生代，因此便宜；一旦对象晋升到老年代，回收成本陡增，这也是「避免大对象 / 避免过早晋升」的由来。
- 现代回收器（G1/ZGC）已不再严格按这种物理分代布局，而是把堆切成 Region，但「弱分代假设」仍是调优思路的基础。

### 3.5 方法区（Method Area）

- **线程共享**，存放已被虚拟机加载的**类型信息、常量、静态变量、即时编译器编译后的代码缓存**等。
- 规范层面称为"方法区"，但**它只是逻辑概念**：
  - JDK 7 及之前：HotSpot 用**永久代（Permanent Generation）** 实现方法区，参数 `-XX:PermSize` / `-XX:MaxPermSize`。
  - JDK 8 起：永久代被移除，改用**元空间（Metaspace）**，使用**本地内存**，参数 `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize`。
- **运行时常量池（Runtime Constant Pool）** 是方法区的一部分，存放编译期生成的字面量与符号引用，运行时也可以往里放（如 `String.intern()`）。
- 异常：`-XX:MaxMetaspaceSize` 限制下可能出现 `OutOfMemoryError: Metaspace`，常见于动态生成大量类（反射、CGLIB、字节码增强）的场景。

### 3.6 内存区域异常速查

| 区域 | 线程私有 | 典型异常 | 常见参数 |
| --- | --- | --- | --- |
| 程序计数器 | 是 | 规范未规定 OOM | 无 |
| 虚拟机栈 | 是 | `StackOverflowError` | `-Xss` |
| 本地方法栈 | 是 | `StackOverflowError` | `-Xss`（HotSpot 共用） |
| 堆 | 否 | `OutOfMemoryError: Java heap space` | `-Xms` / `-Xmx` / `-Xmn` |
| 方法区 / 元空间 | 否 | `OutOfMemoryError: Metaspace` | `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize` |
| 直接内存 | 否 | `OutOfMemoryError: Direct buffer memory` | `-XX:MaxDirectMemorySize` |

## 四、执行引擎（Execution Engine）

执行引擎负责把字节码指令真正"跑"起来。

### 4.1 解释器（Interpreter）

逐条读取字节码并解释执行。优点是**启动快、无需额外编译内存**；缺点是执行速度慢（每条指令都要走解释分派流程）。

### 4.2 即时编译器（JIT Compiler）

为了让热点代码跑得接近原生速度，HotSpot 引入了 JIT：

- **C1（Client Compiler）**：编译速度快，优化较少，适合短生命周期应用。
- **C2（Server Compiler）**：编译耗时长但优化激进，适合长期运行的服务端应用。
- **分层编译（Tiered Compilation）**：`-XX:+TieredCompilation`，JDK 8 起默认开启。代码先由解释器执行，热点方法依次经过 C1、C2 编译，实现启动速度与峰值吞吐的平衡。
- 热点探测依据主要是**方法调用计数器**和**回边计数器**（循环回边次数），相关参数 `-XX:CompileThreshold`（**具体默认值随 JDK 版本与编译模式变化，以具体版本为准**）。

JIT 常见优化：

- **方法内联（Inlining）**：把被调用方法体直接嵌入调用点，减少调用开销。
- **逃逸分析（Escape Analysis）**：判断对象是否逃逸出方法/线程，衍生出**栈上分配**、**标量替换**、**同步消除**等优化。
- **循环展开**、**公共子表达式消除**、**空值检查消除**等。

```bash
# 查看 JIT 编译情况（诊断用，输出量大）
-XX:+PrintCompilation
# 关闭 JIT（仅用于排查问题，会严重降低性能）
-Xint
# 强制使用 C2
-XX:TieredStopAtLevel=4
```

### 4.3 垃圾回收器（Garbage Collector）

GC 负责自动回收堆中不再被引用的对象，核心思想是**可达性分析**（从 GC Roots 出发，遍历引用链，不可达的对象即可回收），而不是引用计数（引用计数无法处理循环引用）。

**分代收集理论**的基础假设：绝大多数对象"朝生夕死"，少数对象长期存活。据此新生代用**复制算法**（Eden + 两个 Survivor），老年代用**标记-清除**或**标记-整理**算法。

```mermaid
flowchart LR
    R1["GC Roots<br/>栈帧局部变量"] --> A["对象 A"]
    R1 --> B["对象 B"]
    A --> C["对象 C"]
    C --> A
    B --> D["对象 D"]
    E["对象 E"] --> F["对象 F"]
    F --> E
    G["对象 G<br/>无任何引用指向它"]
    A -.->|不可达| X["可回收"]
    E -.->|整条环无人可达| X
    G -.->|不可达| X
```

图解说明：

- 可达性分析从 **GC Roots**（栈帧局部变量、静态变量、JNI 引用等）出发沿引用链遍历，走不到的即为垃圾。
- 上面 `E ↔ F` 互相引用但没有任何 Roots 能走到它，**引用计数法会判它活着，可达性分析能正确回收**——这正是 Java 不用引用计数的原因。
- 「标记」只是第一步，真正回收还要看算法：标记-清除会产生碎片，标记-整理会移动对象（STW 成本高），复制算法快但要预留空间。

```text
三种经典回收算法（内存条示意）

  标记-清除      [A][ ][B][ ][ ][C]  →  [ ][ ][B][ ][ ][ ]   产生碎片
  标记-整理      [A][ ][B][ ][ ][C]  →  [B][ ][ ][ ][ ][ ]   无碎片，但要移动对象
  复制算法       [A][B][C][ ][ ][ ]  →  另一半区 [A][B][C]    快，但浪费一半空间
```

图解说明：

- 标记-清除实现简单但会留下**内存碎片**，导致大对象分配失败而提前触发 GC。
- 标记-整理消除了碎片，代价是要搬动存活对象并修正所有引用，STW 时间更长。
- 复制算法只适合「存活率低」的区域（新生代），因为存活对象多时复制成本会远超收益。

常见垃圾回收器（不同 JDK 版本默认可用性不同，**以具体版本为准**）：

| 回收器 | 特点 | 适用场景 |
| --- | --- | --- |
| Serial | 单线程，STW（Stop The World）时间长 | 小内存、客户端应用 |
| ParNew | Serial 的多线程版本 | 配合 CMS 使用 |
| Parallel Scavenge / Parallel Old | 吞吐量优先，可并行 | 后台批处理 |
| CMS | 并发标记清除，低停顿，但有浮动垃圾与内存碎片 | 早期响应敏感应用（JDK 9 起已废弃，JDK 14 移除） |
| G1 | 区域化（Region）堆，可预测停顿，`-XX:MaxGCPauseMillis` | JDK 9 起的默认回收器 |
| ZGC | 染色指针 + 读屏障，停顿时间与堆大小无关（亚毫秒级） | 大堆、低延迟（JDK 15 起转正） |
| Shenandoah | 独立于 G1 的低延迟回收器 | 低延迟场景 |

```bash
# 指定垃圾回收器
-XX:+UseSerialGC
-XX:+UseParallelGC
-XX:+UseG1GC
-XX:+UseZGC

# GC 日志（JDK 9 起的统一日志格式）
-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m

# JDK 8 之前的旧式参数
-XX:+PrintGCDetails -XX:+PrintGCTimeStamps -Xloggc:gc.log
```

## 五、本地方法接口（JNI）与本地方法库

- **JNI（Java Native Interface）** 是 Java 代码与 C/C++ 代码之间的标准接口。
- 通过 `native` 关键字声明的方法由本地方法库实现，JVM 调用时通过 JNI 跳到原生代码执行。
- 典型用途：访问操作系统底层能力（文件、网络、图形）、复用已有的 C/C++ 库、性能敏感的热点计算。
- 代价：跨语言边界调用有额外开销；内存管理脱离 JVM 托管，容易造成本地内存泄漏；`native` 方法崩溃会直接导致整个进程退出。

```java
public class NativeDemo {
    // 声明本地方法，具体实现由 C/C++ 提供
    public native void printHello();

    static {
        System.loadLibrary("native-demo"); // 加载名为 native-demo 的动态库
    }

    public static void main(String[] args) {
        new NativeDemo().printHello();
    }
}
```

## 六、常见问题与注意事项

1. **"堆是唯一会被 GC 的区域"是误解**：方法区/元空间也会发生回收（主要回收不再使用的类与常量），只是回收条件更苛刻。
2. **`OutOfMemoryError` 不一定都是堆溢出**：要区分 `Java heap space`、`Metaspace`、`Direct buffer memory`、`unable to create native thread` 等不同报错，它们对应完全不同的调优方向。
3. **`StackOverflowError` 通常是无限递归或调用链过深**，调大 `-Xss` 只是缓解，根本上应修复递归逻辑。
4. **`-Xmx` 不是越大越好**：堆越大，GC 一次扫描成本越高；应结合回收器与停顿目标综合确定。
5. **元空间默认不设上限**，生产环境建议显式配置 `-XX:MaxMetaspaceSize`，否则动态类加载泄漏可能把机器内存吃满。
6. **类加载器泄漏**是容器化/热部署场景的常见坑：只要某个类加载器还能被引用，它加载的所有类都无法卸载，最终导致 Metaspace OOM。
7. **不同 JDK 版本默认参数差异大**（默认 GC、是否分层编译、元空间实现）。跨版本迁移时不要照抄旧参数，务必重新压测验证。

## 七、小结

JVM 由五大部件构成，各司其职：

- **类加载子系统**：加载 → 链接（验证/准备/解析）→ 初始化，双亲委派保证类的唯一性与安全性。
- **运行时数据区**：程序计数器、虚拟机栈、本地方法栈（线程私有）；堆、方法区/元空间（线程共享）。每一块区域的异常类型与调优参数各不相同。
- **执行引擎**：解释器负责启动，JIT 负责热点提速，垃圾回收器负责内存回收。
- **JNI 与本地方法库**：把 Java 的能力边界扩展到操作系统与原生生态。

掌握这张结构图之后，遇到线上问题时就能快速定位"是内存区域的问题，还是执行引擎的问题，还是类加载的问题"，再配合 `jcmd`、`jstat`、`jmap`、`jstack` 等工具做定量分析，而不是盲目调参。**所有参数默认值与可用回收器都与 JDK 版本强相关，实际使用时请以具体版本为准。**

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
