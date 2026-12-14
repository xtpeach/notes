---
title: jvm组成
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# jvm组成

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

- [gradle 下载](gradle%20%E4%B8%8B%E8%BD%BD.md)
- [gradle环境变量配置](gradle%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E9%85%8D%E7%BD%AE.md)
- [intellij idea-快捷键](intellij%20idea-%E5%BF%AB%E6%8D%B7%E9%94%AE.md)
- [intellij idea-简介](intellij%20idea-%E7%AE%80%E4%BB%8B.md)
- [java-jvm 内存模型](java-jvm%20%E5%86%85%E5%AD%98%E6%A8%A1%E5%9E%8B.md)
