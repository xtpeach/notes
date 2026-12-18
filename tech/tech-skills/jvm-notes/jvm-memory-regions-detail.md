---
title: JVM虚拟机20：内存区域详解（Eden Space、Survivor Space、Old Gen、Code Cache和Perm Gen）
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# JVM虚拟机20：内存区域详解（Eden Space、Survivor Space、Old Gen、Code Cache和Perm Gen）

JVM虚拟机20：内存区域详解（Eden Space、Survivor Space、Old Gen、Code Cache和Perm Gen）

> **一句话**：JVM 按「弱分代假说」把堆切成 Eden + 两个 Survivor + 老年代，让朝生夕死的对象在年轻代被复制算法廉价地清掉；堆外则是 Code Cache、方法区实现（Perm Gen → Metaspace）与两块线程栈。

## 一、背景与内存区域划分

根据之前介绍的垃圾收集算法，主流商用虚拟机基本都采用**分代收集算法（Generational Collection）**进行垃圾回收。其核心依据是一个经验法则——**弱分代假说**：绝大多数对象都是朝生夕死的。据此，JVM 根据对象生命周期的不同将内存划分为几块，然后根据各块的特点采用最适当的收集算法：大批对象死去、少量对象存活的（年轻代），使用**复制算法**，复制成本低；对象存活率高、没有额外空间进行分配担保的（老年代），采用**标记-清除**算法或者**标记-整理**算法。

从整体结构上看，JVM 运行时内存可分为两大类：**heap 区（堆）**和**非 heap 区（非堆）**。

1. heap 区又分为：
   - **Eden Space（伊甸园区）**
   - **Survivor Space（幸存者区）**（from / to 两个）
   - **Old Gen（老年代）**

2. 非 heap 区又分：
   - **Code Cache（代码缓存区）**
   - **Perm Gen（永久代）**（JDK 1.8 之后被元空间 Metaspace 替代）
   - **JVM Stack（Java 虚拟机栈）**
   - **Local Method Stack（本地方法栈，Native Method Stack）**

补充说明（与运行时数据区规范的关系）：JVM 规范中定义的「方法区」是一个逻辑概念，Perm Gen 是 HotSpot 对方法区的一种实现；JDK 1.8 起改为元空间（Metaspace），使用本地内存。此外，JDK 1.8+ 还有一块与 NIO 相关的直接内存（Direct Memory，受 `-XX:MaxDirectMemorySize` 限制），不属堆但同样受物理内存约束，排查内存问题时也要纳入视野。程序计数器（Program Counter Register）是唯一不会 OOM 的区域，也不参与 GC，本文不展开。

```text
JVM 内存区域的「堆 / 非堆」两分

  ┌───────────────────────────── 堆 heap（-Xms ~ -Xmx）─────────────────────────────┐
  │                                                                                  │
  │  年轻代 Young（默认约 1/3 堆）                老年代 Old（默认约 2/3 堆）          │
  │  ┌──────────────────┬─────────┬─────────┐    ┌───────────────────────────────┐  │
  │  │  Eden（8/10）     │ From 1/10│ To 1/10│    │  熬过多轮 GC 的对象            │  │
  │  │  新对象在此分配    │ 有存活   │ 始终空 │    │  大对象（PretenureSizeThreshold）│  │
  │  │  TLAB 也在 Eden    │          │        │    │  晋升对象 / 担保对象           │  │
  │  └──────────────────┴─────────┴─────────┘    └───────────────────────────────┘  │
  │   → 复制算法，Minor GC，停顿短、频率高         → 标记-清除 / 标记-整理，Full GC    │
  └──────────────────────────────────────────────────────────────────────────────────┘

  ┌───────────────────────────── 非堆 non-heap（不受 -Xmx 约束）─────────────────────┐
  │  Code Cache        JIT 编译后的机器码（-XX:ReservedCodeCacheSize）                │
  │  Perm Gen / 元空间  方法区实现：类元数据、运行时常量池（JDK 8+ 迁到本地内存）       │
  │  JVM Stack         每线程一个栈帧序列（-Xss）                                     │
  │  Native Method Stack 本地方法栈（HotSpot 与 JVM Stack 合并）                      │
  │  Direct Memory     NIO / Netty 堆外缓冲（-XX:MaxDirectMemorySize）                │
  │  程序计数器          唯一不会 OOM 的区域，不参与 GC                                 │
  └──────────────────────────────────────────────────────────────────────────────────┘
```

图解说明：

- 堆是 GC 的主战场，按「对象寿命」分代；非堆各区各有独立参数，**`-Xmx` 一个都管不到**。
- 年轻代用复制算法（存活少、复制便宜），老年代用标记-清除/整理（存活多、移动代价高）。
- 排查内存问题时必须把非堆那几块一起纳入视野，否则会出现「堆很空但进程内存很高」的现象。

## 二、年轻代（Young Generation）

### 2.1 结构：一个 Eden + 两个 Survivor

HotSpot JVM 把年轻代分为了三部分：**1 个 Eden 区和 2 个 Survivor 区**（分别叫 from 和 to）。默认比例为 **Eden : from : to = 8 : 1 : 1**（由 `-XX:SurvivorRatio=8` 控制），为啥默认会是这个比例？因为年轻代对象 80% 以上朝生夕死，10% 的 Survivor 空间通常就够容纳每次 GC 的幸存者，用 10% 的空间浪费换取复制算法的简洁，性价比最高。一般情况下，新创建的对象都会被分配到 Eden 区（一些大对象特殊处理——超过 `-XX:PretenureSizeThreshold` 阈值的大对象在 Serial/ParNew 等收集器下会直接进入老年代，避免在 Eden 与 Survivor 之间来回复制），这些对象经过第一次 Minor GC 后如果仍然存活，将会被移到 Survivor 区。对象在 Survivor 区中每熬过一次 Minor GC，**年龄就会增加 1 岁**，当它的年龄增加到一定程度时，就会被移动到老年代中。

因为年轻代中的对象基本都是朝生夕死的（80% 以上），所以年轻代的垃圾回收使用的是**复制算法**。复制算法的基本思想就是将内存分为两块，每次只用其中一块，当这一块内存用完，就将还活着的对象复制到另外一块上面。它的好处是不会产生内存碎片，代价是可用内存缩小为总空间的一部分（这也是 Survivor 只占年轻代 10% 而不是 50% 的原因——HotSpot 用「Eden + 两块小 Survivor」的变体优化了纯复制算法的空间利用率）。Minor GC 的触发条件通常是 Eden 区分配满，它停顿短、频率高，是「日常保洁」；Full GC 才是「大扫除」，要尽量避免。

### 2.2 Minor GC 的完整流程

在 GC 开始的时候，对象只会存在于 **Eden 区**和名为 **From** 的 Survivor 区，Survivor 区 **To 是空的**。紧接着进行 GC：

1. Eden 区中所有存活的对象都会被复制到 To；
2. From 区中仍存活的对象会根据他们的**年龄值**来决定去向：年龄达到一定值（年龄阈值，可以通过 `-XX:MaxTenuringThreshold` 来设置）的对象会被**晋升到老年代**；没有达到阈值的对象会被复制到 To 区域；
3. 经过这次 GC 后，Eden 区和 From 区已被整体清空。这个时候，From 和 To 会**交换他们的角色**——新的 To 就是上次 GC 前的 From，新的 From 就是上次 GC 前的 To。不管怎样，都会保证名为 **To 的 Survivor 区域是空的**；
4. Minor GC 会一直重复这样的过程，直到 To 区被填满后触发更大规模的回收/晋升——对象在 Survivor 中辗转的目的，就是用几次 GC 的时间窗口把「短命鬼」自然淘汰掉，只让真正长命的对象付出进入老年代的代价。

注意两个边界情况：其一，如果某次 Minor GC 后存活对象太多，To 区装不下（或同年龄对象总大小超过 Survivor 一半，即「动态年龄判定」），对象会通过**担保机制**直接进入老年代，这也是复制算法需要老年代做「分配担保」的原因；其二，Minor GC 前老年代需要确认能装下可能晋升的对象，装不下会先触发 Full GC。

```mermaid
sequenceDiagram
    participant E as Eden
    participant F as Survivor From
    participant T as Survivor To
    participant O as 老年代
    Note over E,T: GC 前：存活对象在 Eden + From，To 为空
    E->>E: Eden 写满，触发 Minor GC（STW）
    E->>T: ① Eden 存活对象复制到 To
    F->>O: ② From 中年龄达阈值的对象晋升老年代
    F->>T: ② 其余存活对象复制到 To，年龄 +1
    Note over E,F: ③ Eden 与 From 整体清空
    T->>F: ④ From ⇄ To 交换角色
    Note over E,T: GC 后：To 重新为空，Eden 继续接收新对象
    O-->>E: 若 To 装不下 → 存活对象直接晋升（分配担保）
```

图解说明：

- 复制算法只搬**存活对象**，所以 Minor GC 的成本与存活量成正比、与垃圾量无关——这是年轻代 GC 快的原因。
- 每一轮结束后**总有一个 Survivor 为空**，这是复制算法「需要一块空闲空间」的硬性要求。
- 「To 装不下 → 直接晋升」这条路径是年轻代垃圾污染老年代的主通道，也是 Full GC 变频繁的常见起点。

### 2.3 有关年轻代的 JVM 参数

1. **`-XX:NewSize` 和 `-XX:MaxNewSize`**：用于设置年轻代的（初始）大小与（最大）大小，建议设为整个堆大小的 1/3 或者 1/4，两个值设为一样大（固定年轻代大小，避免伸缩抖动）。也可用 `-Xmn` 一次性等价设置。
2. **`-XX:SurvivorRatio`**：用于设置 Eden 和其中一个 Survivor 的比值（默认 8，即 8:1:1），这个值也比较重要。调大可减少浪费但幸存者空间变小，容易提前晋升；与它相对的还有 `-XX:NewRatio`（老年代与年轻代的比值，默认 2），两种思路二选一即可。
3. **`-XX:+PrintTenuringDistribution`**：这个参数用于显示每次 Minor GC 时 Survivor 区中各个年龄段的对象的大小，是调优年龄阈值的核心观测手段（JDK 8 可用；JDK 9+ 统一日志后改为 `-Xlog:gc+age=trace`，以具体版本为准）。
4. **`-XX:InitialTenuringThreshold` 和 `-XX:MaxTenuringThreshold`**：用于设置晋升到老年代的对象年龄的（初始）最小值和最大值，每个对象在坚持过一次 Minor GC 之后，年龄就加 1。`MaxTenuringThreshold` 在 Parallel 收集器下最大为 15（对象头中年龄字段只有 4 位），以具体版本为准。

### 2.4 观测示例

```bash
# JDK 8：观察年轻代布局与年龄分布
java -Xms512m -Xmx512m -Xmn170m \
     -XX:SurvivorRatio=8 \
     -XX:+PrintGCDetails -XX:+PrintTenuringDistribution \
     -jar app.jar

# GC 日志中的典型片段（JDK 8）：
# Desired survivor size 17825792 bytes, new threshold 1 (max threshold 15)
# - age   1:    3565152 bytes,    3565152 total
# - age   2:     1048576 bytes,    4613728 total
```

第一行说明本次 GC 后 Survivor 期望容纳约 17MB，动态年龄判定后下一次晋升阈值调整为 1（最大 15）；下面按年龄列出各年龄段对象的字节数与累计值。若发现大量对象 age 1 就被晋升，说明 Survivor 太小或存在大量中等生命周期对象，需要调整 SurvivorRatio 或堆布局。另一个直观工具是 `jstat`：

```bash
jstat -gc <pid> 1000   # 每秒打印各区容量与使用量、GC 次数与耗时
# 输出列中 E=Eden, O=Old, S0/S1=两个 Survivor，YGC/FGC 为 GC 次数
```

## 三、老年代（Old Gen）

老年代，用于存放新生代中**经过多次垃圾回收仍然存活的对象**，也有可能是新生代分配不了内存的**大对象**直接进入老年代。经过多次垃圾回收都没有被回收的对象，这些对象的年代已经足够 old 了，就会放入到老年代。

当老年代被放满之后，虚拟机会进行垃圾回收，称之为 **Major GC**。由于 Major GC（除并发 GC 外）均需对整个堆进行扫描和回收，因此又常与 **Full GC** 混称。严格来说 Full GC 是对整个堆（年轻代 + 老年代）+ 方法区的回收，触发时机包括：老年代空间不足、担保失败、`System.gc()` 调用（默认）、元空间不足等。Full GC 的停顿通常远高于 Minor GC，生产调优的很大一部分工作就是**减少 Full GC 频率**——常见抓手有：调大老年代或控制晋升速度、排查内存泄漏（老年代使用率在 Full GC 后不降）、避免一次性加载超大集合等。

heap 区即堆内存，**整个堆大小 = 年轻代大小 + 老年代大小**。堆内存的伸缩策略：默认堆初始大小为物理内存的 1/64（<1GB 物理内存时）；默认**空余堆内存小于 40% 时，JVM 就会增大堆直到 -Xmx 的最大限制**，可以通过 **MinHeapFreeRatio** 参数进行调整；默认**空余堆内存大于 70% 时，JVM 会减少堆直到 -Xms 的最小限制**，可以通过 **MaxHeapFreeRatio** 参数进行调整。生产上通常把 `-Xms` 与 `-Xmx` 设为相同，避免堆伸缩带来的额外开销与抖动。

```mermaid
flowchart TD
    A["对象创建"] --> B{"大小超过 PretenureSizeThreshold ?"}
    B -->|是| C["直接进入老年代"]
    B -->|否| D["Eden / TLAB 分配"]
    D --> E["Minor GC 后存活 → Survivor，年龄 +1"]
    E --> F{"年龄 >= MaxTenuringThreshold ?"}
    F -->|是| C
    F -->|否| G{"To 区装得下 ?<br/>（动态年龄判定）"}
    G -->|装不下| C
    G -->|装得下| E
    C --> H{"老年代空间不足 ?"}
    H -->|是| I["触发 Full GC<br/>（老年代不足 / 担保失败 / System.gc() / 元空间不足）"]
    H -->|否| J["正常运行"]
    I --> K{"Full GC 后老年代使用率回落 ?"}
    K -->|是| L["不是泄漏：堆太小或晋升太快"]
    K -->|否| M["内存泄漏：堆 dump 追 GC Roots 引用链"]
```

图解说明：

- 进入老年代只有**三条路**：大对象直入、年龄达标晋升、Survivor 装不下被担保晋升。
- Full GC 的触发条件不止「老年代满」，还包括**担保失败、`System.gc()`、元空间不足**，排查时要逐一排除。
- 「Full GC 后老年代是否回落」是区分「泄漏」与「容量不足」的唯一可靠标准。

```bash
# 常用堆参数组合示例（JDK 8）
java -Xms2g -Xmx2g \                # 堆初始=最大 2GB，避免伸缩
     -XX:NewRatio=2 \               # 老年代:年轻代 = 2:1
     -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=/data/dump/ \ # OOM 时自动转储堆快照
     -jar app.jar

# 运行期查看各区占用
jstat -gcutil <pid> 1000   # 每秒打印各代使用率百分比与 GC 次数/耗时
jmap -heap <pid>           # 查看堆配置与各区使用（JDK 8）
jmap -dump:live,format=b,file=heap.hprof <pid>   # 手工转储堆快照
```

拿到 heap.hprof 后用 MAT（Memory Analyzer Tool）或 VisualVM 分析，按「支配树 + GC Root 引用链」定位泄漏源头，这是老年代问题排查的标准路径。

## 四、Code Cache（代码缓存区）

它主要用于存放 **JIT（Just-In-Time）编译器所编译的热点代码**——即被 JIT 编译成本地机器码的方法与动态生成的 stub。HotSpot 通过热点探测（方法调用计数器、回边计数器）识别热点代码，由 C1/C2 编译器编译后缓存于此，之后调用直接执行本地码，不再解释执行——这正是 Java 「先解释执行、热路径逐级编译」分层编译体系的核心一环。

Code Cache 大小在 **client 模式下默认最大是 32m，在 server 模式下默认是 48m**（经典 JDK 8 之前的数值；JDK 8 起分层编译下通常为 240MB，以具体版本为准），这个值也是可以设置的，对应的 JVM 参数为 **ReservedCodeCacheSize** 和 **InitialCodeCacheSize**，可以通过如下的方式来为 Java 程序设置：

```bash
java -XX:ReservedCodeCacheSize=128m -XX:InitialCodeCacheSize=32m -jar app.jar
```

Code Cache 缓存区是**可能被充满**的，当 Code Cache 满时，后台会收到 CodeCache is full 的警告信息，并且后续的 JIT 编译会被关闭，应用退化为解释执行，性能明显下降。典型报错如下所示：

```text
"CompilerThread0" java.lang.OutOfMemoryError: requested 2854248 bytes for Chunk::new. Out of swap space?
```

排查时可通过 `-XX:+PrintCodeCache`（JVM 退出时打印）或 `jcmd <pid> Compiler.codecache`、JFR 事件查看使用情况；大量动态生成类/代理（如 Groovy、反射密集框架、脚本引擎）的应用要适当调大。JDK 9 起还可启用 `-XX:+SegmentedCodeCache` 分段管理（非方法代码、分层编译各占一段），减少碎片与相互影响。

```text
字节码 → 本地机器码的三个去处（都落在 Code Cache）

  字节码（.class 的 Code 属性）
        │
        ├─ 解释执行 ──► 模板解释器的机器码片段（不占 Code Cache 配额的主体）
        │
        ├─ 热点探测：方法调用计数器 + 回边计数器
        │        │
        │        ├─ 达到 C1 阈值 ──► C1 编译（快、优化少）
        │        │                        │
        │        │                        └─ 继续变热 ──► C2 编译（内联/逃逸分析/向量化）
        │        │
        │        └─ OSR：循环执行中途把解释栈帧换成编译栈帧
        │
        └─ 编译产物 ──► Code Cache（-XX:ReservedCodeCacheSize）
                          ├─ C1 代码段
                          ├─ C2 代码段
                          └─ 非方法代码（stub / adapter）
                          满 → "CodeCache is full" → 关闭 JIT → 退化为解释执行
```

图解说明：

- Code Cache 里放的是**已经编译好的本地机器码**，调用时直接跳过去执行，不再经过解释器。
- Code Cache 满不会抛堆 OOM，而是**关闭后续 JIT 编译**，应用退化为解释执行，表现为性能断崖式下降。
- 因此 `requested ... bytes for Chunk::new` 这类报错要调 `ReservedCodeCacheSize`，调大 `-Xmx` 毫无作用。

## 五、Perm Gen（永久代）—— JDK 1.8 之后被元空间替代

Perm Gen 全称是 **Permanent Generation space**，称之为永久代，其实指的就是**方法区**。不过方法区和「PermGen space」又有着本质的区别：**前者是 JVM 的规范，而后者则是 JVM 规范的一种实现**，并且只有 HotSpot 才有「PermGen space」，而对于其他类型的虚拟机，如 JRockit（Oracle）、J9（IBM）并没有「PermGen space」。这也是 HotSpot 把 Perm Gen 移除、与 JRockit 合并技术路线时改用 Metaspace 的原因之一——统一为规范中「方法区」的其他实现方式。

永久代存储的内容：类的元信息（Class 元数据）、方法字节码、运行时常量池、静态变量等（不同 JDK 版本略有差异，如 JDK 7 起字符串常量池与静态变量已移入堆）。由于方法区主要存储**类的相关信息**，Class 在被 Load 进入这个区域后，如果应用程序 LOAD 很多 Class 的话，就很可能会出现 PermGen space 错误，比如对于**动态生成类**的情况（CGLIB 代理、脚本引擎、热部署反复重载类）比较容易出现永久代的内存溢出。它的默认大小为物理内存的 1/64（早期版本行为，实际受 `-XX:PermSize`/`-XX:MaxPermSize` 控制，以具体版本为准），相关报错形如：

```text
java.lang.OutOfMemoryError: PermGen space
```

**JDK 1.8 起永久代被移除，改用元空间（Metaspace）**：类的元数据改存到**本地内存（Native Memory）**，不再受堆上限约束，默认只受物理内存限制，可用 `-XX:MetaspaceSize`（首次触发元空间 GC 的阈值）与 `-XX:MaxMetaspaceSize`（上限，建议显式设置以防类加载失控吃光内存）调节。替代的溢出报错为 `java.lang.OutOfMemoryError: Metaspace`。注意：JDK 8 中 `-XX:MaxPermSize` 已无效果并会给出警告，排查老文章里的 Perm Gen 调参经验时务必先确认 JDK 版本。另外，热部署类加载器泄漏（Class 被 Old Gen 的 ClassLoader 引用而无法卸载）在元空间时代同样会发生，表现为 Metaspace 缓慢增长且 Full GC 后不回落。

```mermaid
flowchart LR
    A["方法区（规范概念）<br/>类元数据 / 方法字节码 / 运行时常量池"] --> B["HotSpot JDK 7 及更早<br/>Perm Gen 永久代（堆内）"]
    A --> C["HotSpot JDK 8+<br/>Metaspace 元空间（本地内存）"]
    B --> B1["-XX:PermSize / -XX:MaxPermSize<br/>大小固定，难调优"]
    B --> B2["溢出：OutOfMemoryError: PermGen space"]
    C --> C1["-XX:MetaspaceSize（触发 GC 阈值）<br/>-XX:MaxMetaspaceSize（硬上限，必设）"]
    C --> C2["溢出：OutOfMemoryError: Metaspace"]
    B -.->|"JDK 8 移除，-XX:MaxPermSize 失效并告警"| C
    D["动态生成类 / ClassLoader 泄漏"] --> B2
    D --> C2
```

图解说明：

- 方法区是**规范**，Perm Gen 与 Metaspace 是 HotSpot 的两代实现；JRockit、J9 根本没有「永久代」这个概念。
- 元空间搬到堆外后，容量上限变成物理内存，**不设 `MaxMetaspaceSize` 等于没有边界**，容器里会被 OOM Killer 静默杀掉。
- 元空间 OOM 的根因通常不是「类加载得多」，而是「**类卸载不了**」——ClassLoader 被长生命周期对象持有，类元数据只增不减。

## 六、常见问题与注意事项

1. **Minor GC 与 Full GC 的区别**：Minor GC 只回收年轻代，频繁且停顿短；Full GC 涉及整个堆，停顿长。频繁 Full GC 的常见原因是老年代被晋升过快（Survivor 太小、大对象多）或内存泄漏，用 `jstat -gcutil` 观察老年代使用率（O 列）是否在 Full GC 后持续攀升。
2. **SurvivorRatio 调参的两难**：Survivor 太小会提前晋升污染老年代，太大会浪费年轻代空间。经验做法是结合 `PrintTenuringDistribution` 观察，让多数对象在预期年龄内自然晋升，而不是拍脑袋给一个大数。
3. **Code Cache 满 vs 堆满**：`requested ... bytes for Chunk::new` 类 OOM 与堆无关，不要调大 `-Xmx` 来「治」它，应该调 `ReservedCodeCacheSize`。
4. **堆外内存也会 OOM**：Direct Memory、线程栈（`-Xss` × 线数）、Metaspace 都不占堆，`-Xmx` 设得再大也不等于安全，物理内存总量才是真正的边界；容器化部署时还要注意 JVM 识别 cgroup 限额的问题（老版本 JDK 需要显式参数，新版本默认感知，以具体版本为准）。
5. **对象并非只从 Eden 分配**：栈上分配（标量替换）、TLAB（线程本地分配缓冲）、大对象直入老年代都是例外路径；理解这些例外才能解释「为什么堆看起来没满却触发了晋升」。
6. **版本差异提醒**：本文比例与默认值以 HotSpot 经典版本（JDK 7/8）为准；JDK 8 移除 Perm Gen，JDK 9+ 统一日志、G1 成为默认收集器后年轻代概念被 Region 化（Eden/Survivor/Old 都是 Region 的逻辑分类，不再是连续物理区域），参数与日志形态都有变化，具体以所用 JDK 版本文档为准。

## 七、小结

JVM 内存按「堆 / 非堆」两分：堆内是分代的世界——Eden 承接新生对象，两个 Survivor 以复制算法来回倒腾并给对象记龄，熬过 `-XX:MaxTenuringThreshold` 次数 Minor GC 或装不下的对象晋升 Old Gen；堆外则是 Code Cache（JIT 产物）、方法区实现（Perm Gen → Metaspace）与两块线程栈。理解各区域的角色、默认比例（8:1:1、堆 = 年轻代 + 老年代）与关键参数（NewSize/MaxNewSize、SurvivorRatio、TenuringThreshold、ReservedCodeCacheSize、MetaspaceSize），再配合 `jstat`、GC 日志、堆转储做观测，就掌握了 JVM 内存模型的主干；剩下的调优工作，本质都是在这条主干上做「让对象死在它该死的区域」的引导。

## 相关笔记

- [class文件中的各组成字段简单说明](class-file-fields.md)
- [gc 参数设置](gc-parameters.md)
- [jvm内存划分](jvm-memory-layout.md)
- [jvm参数设置](jvm-parameters.md)
- [jvm类运行机制](jvm-class-loading.md)
