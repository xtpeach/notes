---
title: 运行时数据区
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# 运行时数据区

> **一句话**：运行时数据区是《Java 虚拟机规范》给出的抽象划分——线程私有（pc 寄存器、虚拟机栈、本地方法栈）与线程共享（堆、方法区及其中的运行时常量池），规范只定用途，不定实现。

## 一、背景与总览

Java 虚拟机在执行 Java 程序时，会把它所管理的内存划分为若干个区域，这些区域统称为**运行时数据区（Run-Time Data Areas）**。这套划分来自《Java 虚拟机规范》（JVMS 第 2.5 节），是**规范级概念**：规范只规定每个区域的用途、线程归属和生命周期，不规定具体实现，所以不同虚拟机（HotSpot、J9、GraalVM 等）的内存布局可以不同。

先看整体结构：

```text
                          JVM 进程内存
 ┌──────────────────────────────────────────────────────────────┐
 │  线程私有（每条线程一份，随线程创建/销毁）                     │
 │   ├─ pc 寄存器（Program Counter Register）                    │
 │   ├─ Java 虚拟机栈（JVM Stack）→ 栈帧                          │
 │   └─ 本地方法栈（Native Method Stack）                        │
 ├──────────────────────────────────────────────────────────────┤
 │  线程共享（随虚拟机启动创建，虚拟机关闭时释放）                │
 │   ├─ Java 堆（Heap）                                           │
 │   └─ 方法区（Method Area）                                    │
 │        └─ 运行时常量池（Run-Time Constant Pool）              │
 ├──────────────────────────────────────────────────────────────┤
 │  非规范区域（HotSpot 常见，但不属于 JVMS 定义）               │
 │   └─ 直接内存（Direct Memory / Native Memory）                 │
 └──────────────────────────────────────────────────────────────┘
```

之所以要划分成"线程私有"和"线程共享"，根本原因是并发：共享区域（堆、方法区）是所有线程都能访问的，因此需要同步、锁、内存屏障等机制来保证线程安全；私有区域（pc、栈）天然不存在竞争，访问无需同步，速度快。

```mermaid
flowchart TD
    A["JVM 进程内存"] --> B["线程私有<br/>随线程创建 / 销毁"]
    A --> C["线程共享<br/>随虚拟机启动 / 关闭"]
    A --> D["非规范区域<br/>HotSpot 常见"]
    B --> B1["pc 寄存器<br/>当前字节码指令地址<br/>native 方法时 undefined"]
    B --> B2["Java 虚拟机栈<br/>栈帧：局部变量表 + 操作数栈<br/>+ 动态链接 + 返回地址"]
    B --> B3["本地方法栈<br/>native 方法执行栈<br/>HotSpot 中与 B2 合并"]
    C --> C1["Java 堆<br/>对象实例与数组<br/>GC 主战场"]
    C --> C2["方法区<br/>类结构 / 字节码 / 特殊方法"]
    C2 --> C3["运行时常量池<br/>字面量 + 符号引用"]
    D --> D1["直接内存 Direct Memory<br/>NIO / JNI"]
    D --> D2["Code Cache<br/>JIT 机器码"]
    B2 -.->|StackOverflowError| E["异常"]
    C1 -.->|Java heap space| E
    C2 -.->|Metaspace / PermGen space| E
    D1 -.->|Direct buffer memory| E
```

图解说明：

- 私有区域**不需要同步**，所以访问极快；共享区域必须靠锁、内存屏障、TLAB 等机制保证安全，这也是并发开销的来源。
- 每块区域对应的异常类型基本固定：**栈 → StackOverflowError，堆 → Java heap space，方法区 → Metaspace，线程数 → unable to create new native thread**。
- 规范之外的直接内存与 Code Cache 不在六大区域内，但同样决定进程的实际内存占用，排查时不能漏。

## 二、pc 寄存器

原文要点：

> Java 虚拟机可以支持多条线程同时执行，每一条 Java 虚拟机线程都有自己的 pc 寄存器。在任意时刻，一条 Java 虚拟机线程只会执行一个方法的代码，这个正在被线程执行的方法称为该线程的当前方法。如果这个方法不是 native 的，那 pc 寄存器就保存 Java 虚拟机正在执行的字节码指令地址，如果该方法是 native 的，那 pc 寄存器的值是 undefined。pc 寄存器的容量至少应当能保存一个 returnAddress 类型的数据或者一个与平台相关的本地指针的值。

### 2.1 核心机制

- **作用**：记录"当前线程下一条要执行的字节码指令地址"。它和本目录《中间语言翻译》里讲的 CPU 的 `CS:IP` 是同一类东西——虚拟机层面的"程序计数器"。
- **为什么线程私有**：CPU 线程切换后要能恢复执行现场，所以每条线程必须有自己的 pc。
- **native 方法时 undefined**：因为 native 方法执行的是本地机器码，其执行位置由本地 CPU 寄存器记录，JVM 的 pc 无法（也不需要）表达。
- **容量**：至少能放下一个 `returnAddress`（早期字节码 `jsr`/`ret` 使用的返回地址类型）或一个平台相关的本地指针。

### 2.2 为什么必须理解 pc

`javap -c` 输出里左侧那列数字就是字节码偏移，等价于 pc 的取值范围；调试器的"当前行"、异常栈的"位置"，本质上都是 pc + 行号表（LineNumberTable）的映射结果。理解 pc 才能理解：

- **字节码级调试**：单步执行就是"读 pc → 执行 → 改 pc"；
- **方法返回**：正常返回时 pc 被设置为调用者的返回地址；
- **异常跳转**：抛出异常时 pc 被改为异常表（Exception Table）匹配到的 handler 起始地址；
- **JIT 的 OSR（栈上替换）**：需要在方法执行中途把解释执行切换为编译执行，必须精确知道 pc 位置。

## 三、Java 虚拟机栈

原文要点：

> 每一条 Java 虚拟机线程都有自己私有的 Java 虚拟机栈（Java Virtual Machine stack），这个栈与线程同时创建，用于存储栈帧。Java 虚拟机栈的作用与传统语言中的栈非常类似，用于存储局部变量与一些尚未算好的结果。另外，它在方法调用和返回中也扮演了很重要的角色。因为除了栈帧的出栈和入栈之外，Java 虚拟机栈不会再受其他因素的影响，所以栈帧可以在堆中分配，Java 虚拟机栈所使用的内存不需要保证是连续的。

### 3.1 栈帧（Stack Frame）

每一次**方法调用**都会在虚拟机栈上压入一个栈帧，方法返回时弹出。栈帧中包含：

| 组成 | 说明 |
| --- | --- |
| 局部变量表（Local Variable Table） | 存放方法参数与方法体内定义的局部变量，以 **slot（变量槽）** 为单位；`long`/`double` 占两个 slot，其余类型占一个；slot 可复用 |
| 操作数栈（Operand Stack） | 存放字节码指令的中间结果，与《中间语言翻译》中栈式指令集直接对应；最大深度在编译期由 `max_stack` 决定 |
| 动态链接（Dynamic Linking） | 指向运行时常量池中该方法所属的符号引用，运行时解析为直接引用 |
| 方法返回地址（Return Address） | 正常返回时恢复调用者的 pc；异常退出则不恢复，由异常表处理 |
| 附加信息 | 调试信息、栈帧缓存信息等（规范未强制） |

栈帧的大小在**编译期**就已经基本确定（局部变量表与操作数栈的最大深度由编译器算好，写入 `Code` 属性的 `max_locals`、`max_stack`），这也是为什么 `javap -c` 能看到这些数字。

```mermaid
sequenceDiagram
    participant M as main 栈帧
    participant A as foo 栈帧
    participant B as bar 栈帧
    Note over M: 压入 main 栈帧，pc 指向 main 的字节码
    M->>M: 准备参数并压入操作数栈
    M->>A: invokevirtual → 压入 foo 栈帧<br/>保存返回地址
    Note over A: pc 改为 foo 的字节码<br/>main 栈帧保留现场
    A->>B: invokestatic → 压入 bar 栈帧
    Note over B: bar 内部抛异常
    B-->>A: 查 bar 异常表 → 无匹配 handler → 栈帧出栈
    A-->>M: 查 foo 异常表 → 匹配 → pc 跳到 handler_pc
    Note over M: 若一路无 handler，异常逃出 main → 线程终止
```

图解说明：

- 方法调用就是**压栈帧**，返回就是**弹栈帧**；每个栈帧自带返回地址与异常表，所以异常可以沿调用链逐层回溯。
- 「异常表匹配不到就出栈、把异常抛给上层」这条规则，正是 Java 异常栈信息（`at ...`）的生成方式。
- 规范允许栈帧分配在堆上、栈内存不连续，因此「栈」只是逻辑概念——这个自由度让 OSR（栈上替换）成为可能。

### 3.2 栈的操作与异常

- 线程请求的栈深度超过虚拟机允许的最大深度 → 抛出 `StackOverflowError`（典型场景：无限递归）；
- 虚拟机栈动态扩展时申请不到足够内存 → 抛出 `OutOfMemoryError`；
- 栈容量用 `-Xss` 控制（默认大小依平台与 JDK 版本而定，通常在 512 KB 到 1 MB 量级，**以具体版本为准**）。

HotSpot 的栈大小与线程数成反比关系：线程越多，每条线程的栈越小。生产上常见的"线程数暴涨导致 OOM"与栈大小直接相关。

### 3.3 规范中一个容易被忽略的细节

原文最后一句值得强调：**"栈帧可以在堆中分配，Java 虚拟机栈所使用的内存不需要保证是连续的"**。规范认为栈只是"逻辑上的栈"，不要求物理上是一段连续内存。这个自由度让实现者可以把栈帧放在堆上、做栈帧缓存复用、或者做**栈上替换（OSR）**——把解释执行的栈帧换成编译后的栈帧，而不必改动底层内存布局。

## 四、Java 堆

原文要点：

> 在 Java 虚拟机中，堆（heap）是可供各个线程共享的运行时内存区域，也是供所有类实例和数组对象分配内存的区域。Java 堆在虚拟机启动的时候就被创建，它存储了被自动内存管理系统（gc）所管理的各种对象，这些受管理的对象无需也无法显式地销毁。

### 4.1 核心特性

- **线程共享**，是虚拟机管理内存中最大的一块（通常）；
- **所有对象实例和数组**都在这里分配（"几乎所有"，因为逃逸分析可能让某些对象被标量替换或栈上分配，详见 4.4）；
- **随虚拟机启动创建**，随虚拟机关闭释放；
- 由**自动内存管理系统（GC）**管理，对象"无需也无法显式销毁"——`Object.finalize()` 只是"建议回收"的钩子，不可依赖。

### 4.2 堆的内存布局（实现相关）

规范不规定堆的内部结构。HotSpot 的堆布局随垃圾收集器而变：

```text
经典分代（Serial / Parallel / CMS，JDK 8 之前主流）
 ┌─────────────────────────────┬──────────────────────────────────┐
 │ 新生代 Young（约 1/3 堆）   │ 老年代 Old（约 2/3 堆）           │
 │  Eden : From : To = 8:1:1   │                                  │
 └─────────────────────────────┴──────────────────────────────────┘

G1（JDK 9 起默认收集器）
 ┌────┬────┬────┬────┬────┬────┬────┬────┐
 │ R  │ R  │ R  │ R  │ R  │ R  │ H  │ H  │   R=Region（默认约 2048 个，按堆大小自动划分）
 └────┴────┴────┴────┴────┴────┴────┴────┘   H=Humongous（超过半个 Region 的大对象）

ZGC / Shenandoah
 ┌──────────────────────────────────────────┐
 │  Region 化 + 染色指针 / 并发整理          │
 └──────────────────────────────────────────┘
```

常用参数（**各收集器支持的参数不同，请以具体版本为准**）：

| 参数 | 含义 |
| --- | --- |
| `-Xms` | 堆初始大小 |
| `-Xmx` | 堆最大大小（生产上常与 `-Xms` 设成相同，避免运行时扩缩容抖动） |
| `-Xmn` | 新生代大小（分代收集器适用） |
| `-XX:NewRatio` | 老年代与新生代的比例 |
| `-XX:SurvivorRatio` | Eden 与单个 Survivor 的比例 |
| `-XX:+HeapDumpOnOutOfMemoryError` | OOM 时自动导出堆转储 |
| `-XX:HeapDumpPath` | 堆转储输出路径 |
| `-XX:+UseG1GC` / `-XX:+UseZGC` / `-XX:+UseParallelGC` | 指定收集器 |

### 4.3 堆上的异常

堆无法满足分配请求时抛出 `OutOfMemoryError`。常见类型：

- `java.lang.OutOfMemoryError: Java heap space`：堆已满，且回收后仍无可用空间；
- `java.lang.OutOfMemoryError: GC overhead limit exceeded`：GC 占用时间比例过高（HotSpot 特有策略）；
- `java.lang.OutOfMemoryError: Requested array size exceeds VM limit`：数组长度超限。

### 4.4 逃逸分析与栈上分配

规范说"对象在堆上分配"，但实现可以做优化：HotSpot 的**逃逸分析（Escape Analysis）**判断对象是否"逃逸"出方法或线程：

- 未逃逸 → 可能**栈上分配**（对象生命周期与方法栈帧一致，随栈帧弹出而消亡）；
- 未逃逸且可拆分 → **标量替换（Scalar Replacement）**，把对象拆成若干个基本类型字段直接放进寄存器/局部变量表，对象本身根本不存在；
- 未逃逸 → 同步消除（把锁去掉，如 `StringBuffer` 的局部使用）。

逃逸分析由 `-XX:+DoEscapeAnalysis` 控制（JDK 6u23 起默认开启）。它带来的直接好处是减少 GC 压力——临时对象不再进入堆。

## 五、方法区

原文要点：

> 在 Java 虚拟机中，方法区是可供各个线程共享的运行时内存区域。方法区与传统语言中的编译代码存储区或者操作系统进程的正文段的作用非常类似，它存储了每一个类的结构信息，例如，运行时常量池、字段和方法数据、构造函数和普通方法的字节码内容，还包括一些在类、实例、接口初始化时用到的特殊方法。

### 5.1 存储内容

方法区是"类级别"的元数据仓库：

- 类的完整结构信息（类名、访问标志、父类、接口、字段表、方法表）；
- **运行时常量池**（见第六节）;
- 字段与方法数据、**字节码内容**（即 `Code` 属性）;
- 类初始化用的特殊方法：`<clinit>`（类/接口静态初始化器）、`<init>`（实例初始化器/构造函数）；
- JIT 编译后的代码缓存（HotSpot 的 Code Cache，物理上常单独划分，但语义上属于"已编译代码"）。

它与 C/C++ 中的"编译代码存储区"或操作系统进程的**正文段（text segment）**作用类似——只读性强、生命周期长。

### 5.2 方法区的实现演进（重要）

**方法区是规范概念，不是实现**。HotSpot 的实现路径：

| JDK 版本 | 实现 | 内存来源 | 相关参数 |
| --- | --- | --- | --- |
| JDK 7 及之前 | **永久代（Permanent Generation）** | JVM 堆内 | `-XX:PermSize` / `-XX:MaxPermSize` |
| JDK 8 及之后 | **元空间（Metaspace）** | **本地内存**（不受 `-Xmx` 限制） | `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize` |

JDK 7 已经把**字符串常量池**从永久代移到了堆中；JDK 8 彻底移除了永久代，把方法区实现改为元空间。使用元空间的直接好处：不再容易出现永久代 OOM，类元数据大小受本地内存与操作系统限制，而不是受堆大小限制。

```mermaid
flowchart LR
    S["规范：方法区 Method Area<br/>类结构 + 字节码 + 运行时常量池"] --> P["JDK 7 及之前<br/>永久代 Perm Gen<br/>堆内，-XX:MaxPermSize"]
    S --> M["JDK 8 及之后<br/>元空间 Metaspace<br/>本地内存，-XX:MaxMetaspaceSize"]
    P --> P1["字符串常量池（JDK 7 起迁入堆）"]
    P --> P2["静态变量（JDK 7 起迁入堆）"]
    P -.->|"溢出报错"| E1["OutOfMemoryError: PermGen space"]
    M -.->|"溢出报错"| E2["OutOfMemoryError: Metaspace"]
    M --> M1["MaxMetaspaceSize 默认不限制<br/>生产必须显式设置"]
    M --> M2["MetaspaceSize 是首次触发 Full GC 的阈值<br/>不是初始大小"]
```

图解说明：

- 「方法区」是**规范名词**，永久代与元空间都是 HotSpot 的实现，其他虚拟机（J9、JRockit）的实现方式各不相同。
- 元空间搬到本地内存后，容量上限从 `-Xmx` 变成了物理内存，所以不设 `MaxMetaspaceSize` 等于放弃了这块的安全边界。
- `MetaspaceSize` 最容易被误解：它是**触发 Full GC 的阈值**（动态调整的高水位线），不是「初始分配多少」。

注意事项：

- `-XX:MaxMetaspaceSize` **默认不限制**，理论上可以一直申请直到本地内存耗尽，生产环境建议显式设置；
- `-XX:MetaspaceSize` 不是初始大小，而是"首次触发 Full GC 的元空间阈值"（动态调整的高水位线）；
- JDK 8 之后**不要再使用** `-XX:MaxPermSize`，会得到警告甚至启动失败；
- 方法区并非只有"溢出"一种问题：类加载器泄漏（ClassLoader Leak）会让类元数据不断累积，这是生产环境常见的元空间 OOM 原因。

### 5.3 方法区的异常

- 元空间不足： `java.lang.OutOfMemoryError: Metaspace`（JDK 8+）；
- 永久代不足（JDK 7 及之前）：`java.lang.OutOfMemoryError: PermGen space`；
- 类加载失败/格式错误：`NoClassDefFoundError`、`ClassFormatError`、`VerifyError`、`UnsupportedClassVersionError`（后两者与 class 文件 major version 相关）。

## 六、运行时常量池

原文要点：

> 运行时常量池是 class 文件中每一个类或接口的常量池表的运行时表示形式，它包括了若干种不同的常量，从编译期可知的数值字面量到必须在运行期解析后才能获得的方法或字段引用。运行时常量池类似于传统语言中的符号表，不过它存储数据的范围比通常意义上的符号表要更为广泛。

### 6.1 常量池里有什么

class 文件常量池表（Constant Pool Table）中常见的条目类型：

| 类型 | 内容 |
| --- | --- |
| `CONSTANT_Utf8` | UTF-8 编码字符串（类名、字段名、方法名、描述符等） |
| `CONSTANT_Integer` / `Long` / `Float` / `Double` | 数值字面量 |
| `CONSTANT_Class` / `Fieldref` / `Methodref` / `InterfaceMethodref` | 类、字段、方法的**符号引用** |
| `CONSTANT_String` | 字符串字面量（指向一个 `CONSTANT_Utf8`） |
| `CONSTANT_MethodHandle` / `MethodType` / `InvokeDynamic` | Java 7 引入，服务于 `invokedynamic` 与 lambda |
| `CONSTANT_NameAndType` / `Module` / `Package` | 名称与类型描述符、模块与包信息 |

**符号引用（symbolic reference）vs 直接引用（direct reference）**：

- 符号引用：用"类名 + 方法名 + 描述符"描述一个目标，与内存地址无关（可以在任何 class 文件中通用）；
- 直接引用：指向目标的内存地址、偏移量或句柄。

class 文件被加载后，符号引用在运行时常量池中被**解析（resolution）**为直接引用。这个解析是**惰性**的：第一次使用某个方法/字段时才解析（`invokevirtual` 首次执行时），这也是"类第一次使用才加载"这一行为的实现基础。

```mermaid
flowchart TD
    A["class 文件常量池<br/>（静态，全部是名字与描述符）"] --> B["加载进方法区<br/>变成运行时常量池"]
    B --> C["符号引用条目<br/>类名 + 方法名 + 描述符"]
    C --> D{"是否已被解析?"}
    D -->|"是（缓存命中）"| E["直接使用已缓存的直接引用"]
    D -->|"否（首次执行到调用点）"| F["按全限定名找到目标类"]
    F --> G{"类 / 方法 / 字段存在?"}
    G -->|否| H["NoClassDefFoundError<br/>NoSuchMethodError / NoSuchFieldError"]
    G -->|是| I{"访问权限允许?"}
    I -->|否| J["IllegalAccessError"]
    I -->|是| K["写入直接引用<br/>（地址 / 偏移量 / vtable 槽位）"]
    K --> E
    B --> L["运行时可动态添加常量<br/>String.intern() / invokedynamic"]
```

图解说明：

- 常量池是 class 文件的**静态**表示，运行时常量池是它的**动态**表示，后者比前者多了「已解析的直接引用」与「运行时新增的常量」。
- 解析是**惰性且可缓存**的：第一次执行到调用点才解析，结果写回常量池条目，之后同一调用点不再重复查找。
- 这一步也是 `NoSuchMethodError` / `NoClassDefFoundError` / `IllegalAccessError` 的产地——它们都是**链接错误**，而非加载错误。

### 6.2 为什么说它"比符号表范围更广"

传统符号表（symbol table）只存标识符与地址的映射；运行时常量池除了标识符，还存字面量、字符串对象、动态生成的类型信息（`MethodType`、`MethodHandle`），并且是**可变的**——运行时可以向里面添加常量（例如 `String.intern()` 会把字符串放入字符串常量池；`LambdaMetafactory` 动态生成的实现类其常量也落在运行时常量池里）。规范也明确：运行时常量池的分配与回收由虚拟机实现决定，方法区回收的收益通常很低。

### 6.3 字符串常量池

`String` 不可变（immutable），因此可以做池化：

- 字符串字面量在**编译期**进入 class 文件常量池，运行期驻留在字符串常量池中；
- `String.intern()`：若池中已有 `equals` 相等的字符串，返回池中实例；否则把当前字符串放入池并返回（JDK 7 起，池在堆中，`intern` 的行为与 JDK 6 不同——**以具体版本为准**）；
- 相同字面量的 `==` 比较为 `true`，因为指向同一个池化实例；
- `new String("abc")` 会创建新对象，与字面量不是同一个实例（`==` 为 `false`，`equals` 为 `true`）。

## 七、本地方法栈

原文要点：

> Java 虚拟机实现可能会使用到传统的栈来支持 native 方法的执行，这个栈就是本地方法栈。当 Java 虚拟机使用其他语言来实现指令集解释器时，也可以使用本地方法栈。如果 Java 虚拟机不支持 native 方法，或是本身不依赖传统栈，那么可以不提供本地方法栈，如果支持本地方法栈，那这个栈一般会在线程创建的时候按线程分配。

### 7.1 核心机制

- 为 `native` 方法（用 C/C++/Rust 等实现的本地代码）提供执行时的栈空间；
- 也可用于"用其他语言实现的指令集解释器"——即解释器本身跑在本地方法栈上；
- **规范不强制提供**：不支持 native 方法、或实现不依赖传统栈的虚拟机可以省略；
- 若提供，一般**按线程分配**，与 Java 虚拟机栈一样是线程私有的。

### 7.2 与 Java 虚拟机栈的关系

HotSpot 把两者**合二为一**：一条线程只有一个栈，Java 方法帧与 native 方法帧共用同一个栈空间。这一点可以从 JNI 调用过程看出：

```text
Java 方法 foo()  →  调用 native 方法 bar()
 ┌──────────────┐   ← Java 栈帧（pc 指向字节码）
 ├──────────────┤   ← 本地方法栈帧（pc 为 undefined）
 └──────────────┘
```

调用 native 方法时，虚拟机的 pc 变为 `undefined`（规范原文），实际执行位置由本地 CPU 的寄存器维护；native 方法返回后 pc 恢复为调用点之后的字节码地址。

```mermaid
sequenceDiagram
    participant J as Java 线程（Java 栈帧）
    participant N as native 方法（本地方法栈帧）
    participant C as 本地 CPU 寄存器
    Note over J: pc 指向字节码偏移 X
    J->>J: 把参数压入操作数栈
    J->>N: 通过 JNI 调用 native 方法 → 压入本地方法栈帧
    Note over J: pc 变为 undefined
    N->>C: 执行位置由本地 IP/RIP 寄存器维护
    C-->>N: 取指、执行、返回
    N-->>J: native 方法返回 → 本地栈帧出栈
    Note over J: pc 恢复为调用点之后的字节码地址
    J->>J: 继续执行后续字节码
```

图解说明：

- HotSpot 把 Java 栈与本地方法栈**合二为一**，所以一条线程只有一个栈，Java 帧与 native 帧共用同一段栈空间。
- native 方法执行期间 **pc 是 undefined**：JVM 的 pc 只能表达字节码位置，本地机器码的执行位置由 CPU 自己的寄存器记录。
- 因为共用一个栈，JNI 里的深度递归同样会表现为 `StackOverflowError`；而进入 native 的线程**无法响应安全点暂停信号**，这也是长 JNI 调用会拖慢 GC 的原因。

### 7.3 异常

本地方法栈的异常与 Java 虚拟机栈一致：

- 栈深度超限 → `StackOverflowError`；
- 扩展时内存不足 → `OutOfMemoryError`；
- 线程创建过多（每个线程都要栈）→ 常见 `OutOfMemoryError: unable to create new native thread`，这通常不是堆问题，而是线程/栈/系统资源（如 `ulimit -u`、容器 cgroup 限制）问题。

## 八、补充：直接内存（不属于规范，但很重要）

规范没有定义"直接内存"，但 HotSpot 生态里它是 OOM 的常见来源：

- **来源**：NIO 的 `ByteBuffer.allocateDirect()`、`FileChannel.map()`、JNI 里的 `malloc`，以及 JDK 内部的 `Unsafe.allocateMemory`；
- **特点**：不在堆内，不受 `-Xmx` 限制，由 `-XX:MaxDirectMemorySize` 控制上限（默认通常与堆最大值一致，**以具体版本为准**）；
- **回收**：靠 `Cleaner`/`PhantomReference` 在对象被 GC 后释放，回收时机滞后，容易造成"堆很空但进程内存很高"；
- **典型症状**：NIO 程序出现 `OutOfMemoryError: Direct buffer memory`，或者容器因 RSS 超限被 OOM Killer 杀掉。

## 九、典型示例

### 9.1 观察各区域的分配

```java
// MemoryDemo.java
import java.nio.ByteBuffer;
import java.util.ArrayList;
import java.util.List;

public class MemoryDemo {
    private static final List<Object> KEEP = new ArrayList<>();  // 防止 GC 回收，用于演示堆增长

    static int depth = 0;

    // 栈：递归深度 = 栈帧数量
    static void recurse() {
        long local = depth;                     // 局部变量表
        depth++;
        if (depth % 1000 == 0) {
            System.out.println("stack depth = " + depth + ", local = " + local);
        }
        recurse();                             // 继续压栈
    }

    public static void main(String[] args) throws Exception {
        // 1. 堆：大量小对象
        for (int i = 0; i < 100_000; i++) {
            KEEP.add(new byte[1024]);           // 每次约 1KB
        }
        System.out.println("heap objects = " + KEEP.size());

        // 2. 元空间/方法区：动态生成类
        for (int i = 0; i < 10_000; i++) {
            java.lang.reflect.Proxy.getProxyClass(
                    MemoryDemo.class.getClassLoader(),
                    new Class<?>[]{Runnable.class});
        }
        System.out.println("proxy classes generated");

        // 3. 直接内存
        ByteBuffer direct = ByteBuffer.allocateDirect(16 * 1024 * 1024);
        System.out.println("direct buffer = " + direct.capacity() + " bytes");

        // 4. 栈：递归直到 StackOverflowError
        try {
            recurse();
        } catch (StackOverflowError e) {
            System.out.println("StackOverflowError at depth = " + depth);
        }
    }
}
```

编译运行（请在测试机上执行，并按需调小数值）：

```bash
javac MemoryDemo.java
java -Xms64m -Xmx64m -Xss256k -XX:MaxMetaspaceSize=64m -XX:MaxDirectMemorySize=32m MemoryDemo
```

输出（数量级示意，实际以机器与 JDK 版本为准）：

```text
heap objects = 100000
proxy classes generated
direct buffer = 16777216 bytes
stack depth = 1000, local = 999
...
StackOverflowError at depth = 1853
```

从输出可以直观对应：

- `-Xmx64m` 控制**堆**；
- `-Xss256k` 决定递归到多少次会 `StackOverflowError`（栈越深越早触发）；
- `-XX:MaxMetaspaceSize=64m` 限制**元空间**，动态生成的代理类会被计入；
- `-XX:MaxDirectMemorySize=32m` 限制**直接内存**，`allocateDirect(16MB)` 可以成功。

### 9.2 制造并定位各类 OOM

```bash
# 堆 OOM，并自动导出堆转储
java -Xms20m -Xmx20m -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=./heapdump.hprof HeapOomDemo

# 元空间 OOM（JDK 8+）
java -XX:MetaspaceSize=8m -XX:MaxMetaspaceSize=8m MetaspaceOomDemo

# 栈溢出
java -Xss128k StackOverflowDemo

# 直接内存 OOM
java -XX:MaxDirectMemorySize=8m DirectOomDemo
```

对应的错误信息（实际措辞以具体 JDK 版本为准）：

```text
java.lang.OutOfMemoryError: Java heap space
java.lang.OutOfMemoryError: Metaspace
java.lang.OutOfMemoryError: Direct buffer memory
Exception in thread "main" java.lang.StackOverflowError
java.lang.OutOfMemoryError: unable to create new native thread
```

### 9.3 运行时诊断命令

```bash
# 查看进程：jps 列出 JVM 进程
jps -l

# 堆与各代使用情况（JDK 8 可用；JDK 9+ 建议改用 jcmd）
jstat -gcutil <pid> 1000

# 导出堆转储
jmap -dump:live,format=b,file=heap.hprof <pid>

# 线程栈快照（排查死锁、栈溢出、线程数问题）
jcmd <pid> Thread.print
# 或
jstack <pid>

# 虚拟机与内存概览
jcmd <pid> VM.info
jcmd <pid> GC.heap_info
```

说明：`jmap -heap`、`jstat` 等命令在 JDK 9 之后的行为与可用性有变化（`jhsdb` 取代了部分功能），**请以目标 JDK 版本文档为准**。分析堆转储可用 MAT（Eclipse Memory Analyzer）或 JDK 自带工具。

## 十、常见问题与注意事项

1. **"方法区 = 永久代"是错的。** 方法区是规范概念，永久代是 HotSpot 在 JDK 7 及之前的实现；JDK 8 起实现为元空间。不同虚拟机实现方式不同（BEA JRockit、IBM J9 的方法区都在堆中），所以"方法区"不能直接等同于某块物理内存。
2. **JDK 8 之后不要用 `-XX:MaxPermSize`。** 它已失效，JVM 会忽略或报错。
3. **元空间 OOM 通常是类加载器泄漏。** 特征：反复热部署、动态生成大量类、`ClassLoader` 被长生命周期对象（ThreadLocal、静态集合）持有。用 `jcmd <pid> VM.classloader_stats` 或堆转储分析。
4. **`-Xmx` 不等于进程内存。** 进程内存 = 堆 + 元空间 + 各线程栈 + Code Cache + 直接内存 + JVM 自身开销 + 本地库。容器化部署时只设 `-Xmx` 很容易导致容器 OOM（Pod 被杀），需按经验比例预留（常见做法是 `-Xmx` 取容器内存的 50%~75%，具体以实测为准）。
5. **线程数与栈大小互相牵制。** 线程过多 + 每线程栈过大，会先耗尽本地内存，表现为 `unable to create new native thread`。
6. **栈大小不能想当然。** `-Xss` 默认值随平台和 JDK 版本变化；深递归、ORM/Spring 深层调用、大量方法参数都可能需要更大栈。
7. **本地方法栈与 Java 栈在 HotSpot 中合一。** 因此 JNI 深度递归也可能表现为 `StackOverflowError`。
8. **`finalize()` 不可靠。** 堆上的对象由 GC 管理，不要依赖 `finalize` 做资源释放；需要确定性释放时用 `try-with-resources` 或显式 `close()`。
9. **`String.intern()` 的行为有版本差异。** JDK 6 与 JDK 7+ 字符串常量池位置不同（永久代 vs 堆），`intern` 返回值与内存影响不同，迁移代码时务必重新验证。
10. **直接内存回收滞后。** 高频 NIO 场景建议复用 `ByteBuffer`（池化），不要在循环里反复 `allocateDirect`。

## 十一、小结

- 运行时数据区是 JVMS 的规范划分：线程私有（pc 寄存器、Java 虚拟机栈、本地方法栈）与线程共享（Java 堆、方法区及其中的运行时常量池）。
- **pc 寄存器**记录当前线程下一条字节码指令地址，native 方法时为 `undefined`，容量至少能存一个 `returnAddress` 或本地指针。
- **Java 虚拟机栈**存栈帧（局部变量表、操作数栈、动态链接、返回地址），`-Xss` 控制大小，溢出抛 `StackOverflowError` / `OutOfMemoryError`；规范允许栈帧在堆中分配、栈内存不连续。
- **Java 堆**是所有对象实例与数组的分配地，由 GC 管理，布局随收集器（分代 / Region）而变，`-Xms`/`-Xmx` 控制大小；逃逸分析可让未逃逸对象栈上分配或被标量替换。
- **方法区**存类结构、字节码、`<clinit>`/`<init>` 等；HotSpot 从永久代（JDK 7-）演进到元空间（JDK 8+，本地内存）。
- **运行时常量池**是 class 常量池表的运行时表示，包含字面量、符号引用（运行时惰性解析为直接引用）、动态常量，比传统符号表范围更广。
- **本地方法栈**为 native 方法（或用其他语言实现的解释器）提供栈，HotSpot 中与 Java 栈合并，按线程分配。
- 另需关注规范之外的**直接内存**与 **Code Cache**，它们同样决定 JVM 进程的实际内存占用。
- 排查内存问题的基本路径：先用 `jps`/`jstat`/`jcmd` 定位区域，再用堆转储（MAT）与线程栈快照定位对象与引用链。

## 相关笔记

- [class文件中的各组成字段简单说明](class-file-fields.md)
- [gc 参数设置](gc-parameters.md)
- [jvm内存划分](jvm-memory-layout.md)
- [jvm参数设置](jvm-parameters.md)
- [jvm类运行机制](jvm-class-loading.md)
