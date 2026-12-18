---
title: GC 参数设置
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# GC 参数设置

GC 参数设置

> **一句话**：GC 参数不是「把某个值调大」，而是按「定资源边界 → 划分堆结构 → 选收集器 → 开日志 → 依数据迭代」的顺序做决策，顺序不能颠倒。

## 一、背景：为什么 GC 参数值得单独调

Java 把内存管理交给了垃圾收集器（Garbage Collector，GC），开发者不用手动 `free`。代价是：GC 的行为完全由 JVM 参数决定，而默认值是**通用折中**的产物——它要在「启动快、内存省、吞吐高、停顿短」之间找一个平衡点，不为任何一种具体业务优化。

线上 Java 应用常见的 GC 相关故障，几乎都能追溯到参数：

- 频繁 `Full GC` 导致服务周期性卡顿，TP999 抖动；
- 堆太小导致 `java.lang.OutOfMemoryError: Java heap space`；
- 元空间太小导致 `java.lang.OutOfMemoryError: Metaspace`；
- 代码缓存被 JIT 填满导致性能断崖式下降；
- 容器环境下 JVM 读到宿主机内存而非 cgroup 限制，导致被 OOM Killer 直接杀掉（容器本身没报 OOM）。

所以 GC 参数设置的目标不是「把某个参数调大」，而是：**先让 JVM 感知正确的资源边界 → 划分堆结构 → 选合适的收集器 → 打开足够的日志 → 依据数据迭代**。顺序不能颠倒。

下面按原笔记的四组分类，把每个参数的含义、作用机理、取值建议和风险点展开。

```mermaid
mindmap
  root((GC 参数))
    划内存
      InitialHeapSize / MaxHeapSize
      NewSize / MaxNewSize / -Xmn
      SurvivorRatio / NewRatio
      MetaspaceSize / MaxMetaspaceSize
      ReservedCodeCacheSize
    选收集器
      新生代 ParNew / Parallel Scavenge
      老年代 CMS / Serial Old
      G1 / ZGC / Shenandoah
      ParallelGCThreads / ConcGCThreads
    控行为
      CMSInitiatingOccupancyFraction
      UseCMSCompactAtFullCollection
      CMSFullGCsBeforeCompaction
      CMSClassUnloadingEnabled
      ExplicitGCInvokesConcurrent
      MaxTenuringThreshold
    开日志
      PrintGCDetails / 时间戳
      PrintHeapAtGC
      PrintTenuringDistribution
      PrintGCApplicationStoppedTime
      -Xlog:gc* 统一日志
    省内存
      UseCompressedOops
      UseCompressedClassPointers
```

图解说明：

- 五个分支对应调优的五个阶段：**划内存 → 选收集器 → 控行为 → 开日志 → 省内存**，前两步是地基，后三步是微调。
- 「开日志」虽然排在第四，但**实际动手顺序必须提前**——没有日志就不知道该动哪个参数。
- 「省内存」这一支最容易被忽略：堆一旦 ≥ 32 GB，压缩指针自动关闭，同样的业务内存占用会明显上涨。

```mermaid
flowchart LR
    A[拿到一台机器 / 一个容器] --> B{"JVM 版本是否<br/>支持容器感知?"}
    B -->|"JDK 8u191 之前"| C["手动设 -Xmx<br/>或 UnlockExperimentalVMOptions<br/>+ UseCGroupMemoryLimitForHeap"]
    B -->|"JDK 8u191+ / 11+"| D["UseContainerSupport + MaxRAMPercentage"]
    C --> E["定堆上限：<br/>容器内存 × 70%~75%"]
    D --> E
    E --> F["-Xms = -Xmx 固定堆"]
    F --> G["NewSize = MaxNewSize 定新生代"]
    G --> H["SurvivorRatio 定 Eden/Survivor"]
    H --> I["必设 MaxMetaspaceSize"]
    I --> J[选收集器并开日志]
```

图解说明：

- 第一步永远是**让 JVM 感知到正确的内存边界**，否则后面所有比例都是按错误的分母算的。
- 容器里最危险的默认值不是堆太小，而是堆**按宿主机内存推导**——容器被 OOM Killer 杀掉时 Java 层看不到任何异常。
- `-Xms` = `-Xmx`、`NewSize` = `MaxNewSize` 这两条「固定大小」原则，目的是让分代边界和 GC 策略在运行期不漂移。

## 二、内存大小分配

### 2.1 堆大小

```bash
-XX:InitialHeapSize=5368709120
-XX:MaxHeapSize=5368709120
```

- `-XX:InitialHeapSize`：堆的初始大小（等价于 `-Xms`）。上面 5368709120 字节 = 5 GiB。
- `-XX:MaxHeapSize`：堆的最大值（等价于 `-Xmx`）。同样 5 GiB。

**关键建议：两者设为相同值。**

原因是：`-Xms` 与 `-Xmx` 不一致时，堆会在运行期反复扩缩容。每次扩容都要向操作系统申请内存（涉及 `mmap`/页表操作），并且堆大小变化会直接影响**分代大小的重新计算**（新生代、老年代的边界都要跟着变），进而导致 GC 策略在运行期漂移。把两者设成一样，JVM 启动时一次性分配好，运行期堆大小恒定，分代比例稳定，GC 行为可预测。

另外一个常被忽略的收益：**避免启动期的「锯齿」。** 很多应用启动后先加载大量类、初始化缓存，这段时间分配速率极高。如果堆从小慢慢长大，会在启动阶段就触发多轮 GC，拖慢启动；预留好足够堆可以显著缩短启动时间。

取值参考：

- 经验上，单个 JVM 的堆不宜超过物理机（或容器）可用内存的 50%~75%，要给 JVM 自身（Metaspace、CodeCache、线程栈、直接内存、GC 数据结构）留余量。
- 具体大小要看**存活对象量**而不是总内存：存活集（Live Set）过 2~3 倍的堆才有足够空间让 GC 高效工作（尤其分代/复制算法需要「空一半」的空间）。
- 堆过大也有代价：GC 扫描的根更多、复制/整理成本更高，Full GC 的停顿时间通常随堆增大而增长（CMS/G1 这类并发收集器能缓解但不能消除）。

### 2.2 新生代大小

```bash
-XX:NewSize=2684354560
-XX:MaxNewSize=2684354560
```

- `-XX:NewSize`：新生代初始大小。2684354560 字节 = 2.5 GiB。
- `-XX:MaxNewSize`：新生代最大值。

`NewSize`/`MaxNewSize` 是**绝对值**；`-Xmn` 是**同时设置两者**的简写，例如 `-Xmn2560m` 等价于 `-XX:NewSize=2560m -XX:MaxNewSize=2560m`。如果同时给出 `-Xmn` 和 `-XX:NewRatio`，`NewRatio` 会被忽略。

同样建议两者设成相同值，避免运行期新生代边界浮动。

**新生代该多大？** 这是调优里最值得动手的参数之一，原因是新生代 GC（Minor GC / Young GC）的频率几乎完全由「新生代大小 ÷ 分配速率」决定：

```text
Minor GC 间隔 ≈ 新生代可用空间 / 应用分配速率
```

新生代太小 → Minor GC 太频繁，每次回收的存活对象少，复制成本高但回收量也少，**晋升（promotion）速率上升**，老年代很快被填满 → Full GC 频繁。

新生代太大 → 老年代被压缩，老年代空间不足，Full GC 变频繁；同时 Survivor 区过大导致对象在年轻代滞留过久（复制成本上升），而对象「熬」不到晋升年龄。

**常用做法：让 Minor GC 的间隔明显大于应用对停顿的容忍度。** 假设分配速率 500 MB/s，期望 Minor GC 间隔 2 秒，则新生代约 1 GB。注意这里算的是「Eden 大小」而不是新生代总大小，因为 Survivor 不参与常规分配。

原笔记其它地方给出的经验是「新生代设为整个堆的 1/3 或 1/4」，这是一个通用的起点，实际值以 GC 日志观测为准。

### 2.3 Survivor 大小

```bash
-XX:SurvivorRatio=4
```

`-XX:SurvivorRatio` 的定义是「**Eden 区与一个 Survivor 区的比值**」。注意分母是**一个** Survivor，不是两个 Survivor 之和。

```text
SurvivorRatio = 4  =>  Eden : From : To = 4 : 1 : 1
                    =>  Eden 占新生代的 4/6 ≈ 66.7%
                    =>  每个 Survivor 占新生代的 1/6 ≈ 16.7%
```

如果新生代是 2.5 GiB（`NewSize` 上面给的），`SurvivorRatio=4` 时：Eden ≈ 1.67 GiB，每个 Survivor ≈ 417 MiB。

HotSpot 默认值是 8，即 `Eden : Survivor = 8 : 1`。默认 8 的依据是「**弱分代假说**」——绝大多数对象朝生夕死，一次 Minor GC 后存活下来的通常不足 10%，所以只要 Survivor 能装下这 10% 就不必提前晋升。调到 4 意味着 Eden 变小、Survivor 变大，适合「存活率偏高」（比如应用里有一批生命周期中等的对象）的场景：对象能在 Survivor 多熬几轮，**减少提前晋升到老年代**，从而降低 Full GC 频率。

代价是：Eden 变小 → Minor GC 频率上升；Survivor 变大 → 存活对象被反复复制的次数增加（复制算法成本）。

**重要细节：`-XX:SurvivorRatio` 对应的 Survivor 大小有下限。** 如果算出的 Survivor 太小（不足某个阈值），HotSpot 会自动调整 Eden/Survivor 比例，此时日志里的实际比例可能与设置的 `SurvivorRatio` 不一致。这是「我明明设了 SurvivorRatio=8，为什么日志里 Eden 不是 8/10」这类困惑的常见来源。观测方式是打开 `-XX:+PrintHeapAtGC` 看实际数值。

```text
新生代（SurvivorRatio=8，默认）

  ┌──────────────────────────┬─────────┬─────────┐
  │        Eden  (8/10)      │ From 1/10│ To 1/10 │
  │   新对象都在这里分配      │ 有存活对象│  始终空 │
  └──────────────────────────┴─────────┴─────────┘
                 │ Eden 写满
                 ▼  触发 Minor GC（复制算法，STW）
  ┌──────────────────────────┬─────────┬─────────┐
  │        Eden  清空         │  清空    │ 存活对象│
  │                          │         │ 复制过来 │
  └──────────────────────────┴─────────┴─────────┘
                 │ 交换角色（From ⇄ To）
                 ▼
  ┌──────────────────────────┬─────────┬─────────┐
  │        Eden  清空         │ 存活对象│  始终空 │
  │      继续接收新对象       │ 年龄 +1 │         │
  └──────────────────────────┴─────────┴─────────┘

  两条「逃逸」路径：
    ① 年龄 >= 晋升阈值（MaxTenuringThreshold，动态下调）
    ② To 区装不下 / 同年龄对象总大小超过 Survivor 一半（动态年龄判定）
        └─► 直接晋升老年代（分配担保）
```

图解说明：

- 每一轮 Minor GC 后，**总有一个 Survivor 是空的**，这是复制算法的硬性要求，也是「只浪费 10% 空间」的代价。
- 对象每熬过一轮 GC 年龄 +1，晋升有两条路：**年龄到阈值**，或**To 区装不下**（提前晋升）。
- 「To 区装不下」是线上最常见的晋升元凶——它意味着 Survivor 太小（调大 `SurvivorRatio` 的分母）或存活对象太多（调大新生代）。

```mermaid
flowchart TD
    A["Eden 写满 → Minor GC 开始"] --> B["从 GC Roots 出发标记存活对象"]
    B --> C["Eden 存活对象 → 复制到 To"]
    C --> D{"From 中对象年龄<br/>是否达到晋升阈值?"}
    D -->|是| E["晋升到老年代"]
    D -->|否| F["复制到 To，年龄 +1"]
    F --> G{"To 区装得下?"}
    G -->|装不下| E
    G -->|装得下| H["Eden / From 整体清空"]
    E --> H
    H --> I["From ⇄ To 交换角色"]
    I --> J["To 保持为空，Eden 继续分配"]
```

图解说明：

- 复制算法只搬运**存活对象**，所以新生代 GC 的成本与「存活量」成正比，与「垃圾量」无关。
- 晋升（箭头指向老年代的那条线）是年轻代垃圾进入老年代的唯一通道，也是 Full GC 的主要推手。
- 整个过程是 STW 的，停顿时间 ≈ 存活对象复制时间，所以「存活少 → 停顿短」是新生代调优的核心直觉。

### 2.4 方法区大小（元空间）

```bash
-XX:MetaspaceSize=134217728
-XX:MaxMetaspaceSize=268435456
```

- `-XX:MetaspaceSize`：**元空间的初始阈值**，不是「初始大小」。134217728 = 128 MiB。
- `-XX:MaxMetaspaceSize`：元空间上限。268435456 = 256 MiB。

元空间（Metaspace）是 JDK 8 起取代永久代（Perm Gen）的结构，位于**堆外（本地内存）**，存放类的元数据（类结构、方法表、常量池、注解等）。它的回收条件是「类卸载（class unloading）」，而类卸载的前提是**该类的 ClassLoader 被回收**且没有任何实例和 `Class` 对象引用。

**为什么强调 `MetaspaceSize` 是「阈值」：** 元空间默认不受 `-Xmx` 约束，可以一直增长到进程可用内存。JVM 的策略是「首次触发 Full GC（并发类卸载）的阈值从 `MetaspaceSize` 开始，之后按动态策略调整（按类加载量和回收效率自动上浮或下探）」。所以它是一个**触发时机参数**而不是容量参数。把它调大能减少因类元数据增长触发的 Full GC 次数。

`MaxMetaspaceSize` 则是硬上限，超过即抛：

```text
java.lang.OutOfMemoryError: Metaspace
```

**一定要设 `MaxMetaspaceSize`**，否则在容器里元空间会一路吃到被 OOM Killer 干掉，而且日志里看不到任何 Java 异常，排查极其痛苦。

常见元空间溢出原因：

- 动态生成类过多：大量使用 CGLIB / Javassist / ByteBuddy / 反射 `Proxy` 生成代理类（Spring AOP、MyBatis、ORM 的延迟加载）；
- `ClassLoader` 泄漏：应用反复热部署（Tomcat 的 webapp 重复 reload、OSGi 热插拔）时旧 ClassLoader 被某个静态集合、ThreadLocal、`JDBC Driver` 注册表、监听器列表持有；
- 脚本引擎反复编译（如 Nashorn/Groovy 每请求编译新脚本）。

排查手段：`-XX:+TraceClassLoading`（JDK 8 及更早）/ `-Xlog:class+load=info`（JDK 9+）看加载了多少类；`-XX:+TraceClassUnloading` / `-Xlog:class+unload=info` 看卸载情况；再配合堆 dump 找 `ClassLoader` 泄漏链。

### 2.5 堆外与容器相关的「隐藏内存」

调堆时容易只算 `-Xmx`，忽略其余部分。一个 JVM 进程的内存占用大致是：

```text
进程常驻内存 ≈ 堆（-Xmx）
             + 元空间（MaxMetaspaceSize）
             + 代码缓存（ReservedCodeCacheSize）
             + 线程栈（线程数 × -Xss）
             + 直接内存（MaxDirectMemorySize，NIO/Netty）
             + GC 自身开销（G1 的 Remembered Set、CMS 的 Card Table 等，通常占堆的 5%~20%）
             + JVM 自身代码段、符号表、JNI 库占用
```

典型经验值：`Xmx` 不要超过容器/物理内存的 70%~75%，否则加上其它部分就会触发 OOM Killer。具体比例需结合实际线程数、是否用 Netty 等直接内存大户来定。

## 三、垃圾回收器

```mermaid
flowchart TD
    A[选收集器] --> B{"JDK 版本?"}
    B -->|"JDK 8 及更早"| C{"首要目标?"}
    C -->|吞吐优先| D["Parallel Scavenge + Parallel Old<br/>-XX:+UseParallelGC"]
    C -->|停顿优先| E["ParNew + CMS<br/>-XX:+UseParNewGC<br/>-XX:+UseConcMarkSweepGC"]
    C -->|内存很小 / 单核| F["Serial + Serial Old<br/>-XX:+UseSerialGC"]
    B -->|"JDK 9 ~ 13"| G["G1（JDK 9+ 默认）<br/>-XX:+UseG1GC<br/>CMS 已废弃"]
    B -->|"JDK 14+"| H{"堆大小与停顿要求?"}
    H -->|"堆 < 数十 GB，停顿可接受"| G
    H -->|"大堆 + 停顿极低"| I["ZGC / Shenandoah<br/>-XX:+UseZGC"]
    E -.->|"CMS 在 JDK 14 已移除<br/>必须迁移"| G
```

图解说明：

- 收集器选择的第一约束是 **JDK 版本**：CMS 在 JDK 9 废弃、JDK 14 移除，指定会直接启动失败。
- 「吞吐优先」和「停顿优先」是两条互斥路线：Parallel 系用停顿换吞吐，CMS/G1/ZGC 用 CPU 与内存换停顿。
- 选错收集器时，后面的细粒度参数调优基本是白费力气——所以**收集器要先于参数确定**。

### 3.0 常见组合对比

| 组合 | 适用 JDK | 目标 | 主要代价 |
| --- | --- | --- | --- |
| Serial + Serial Old | 全版本 | 内存最小、实现最简单 | 单线程，停顿长 |
| Parallel Scavenge + Parallel Old | JDK 8 默认 | 吞吐量最高 | 停顿不可控 |
| ParNew + CMS | JDK 8 及更早（CMS 于 JDK 14 移除） | 停顿短 | CPU 敏感、内存碎片、Concurrent Mode Failure |
| G1 | JDK 9+ 默认 | 可预测停顿 + 大堆友好 | 额外内存（Remembered Set），小堆下未必优于 Parallel |
| ZGC / Shenandoah | JDK 15+（ZGC 转正） | 极低停顿 | CPU 与内存开销更高，生态成熟度随版本演进 |

> 表中「适用 JDK」为业界普遍情况，具体可用性以目标 JDK 版本文档为准。

### 3.1 新生代：ParNew

```bash
-XX:+UseParNewGC
```

ParNew 是**并行**的新生代收集器，本质是 Serial 收集器的多线程版本，使用**复制算法**。它存在的核心理由是：**它是 CMS 的「官方搭档」**。CMS 只负责老年代，HotSpot 中与 CMS 组合的新生代收集器就是 ParNew（`-XX:+UseConcMarkSweepGC` 在服务端配置下会自动启用 ParNew）。

注意：

- ParNew 是 `-XX:+UseParallelGC`（Parallel Scavenge）的近亲，但**目标不同**：ParNew 为与 CMS 配合而优化（停顿可控、有机会配合并发阶段），Parallel Scavenge 为**吞吐量**优化（自适应调节新生代大小、Survivor 比例、晋升阈值）。
- **不要同时指定 `-XX:+UseParNewGC` 和 `-XX:+UseParallelGC`**。历史上这两个参数一起给会直接让 JVM 启动失败（`Multiple garbage collectors selected`）。
- 并行度由 `-XX:ParallelGCThreads` 控制。ParNew 的线程数逻辑上取自 `ParallelGCThreads`；CMS 场景下还有一个 `-XX:ConcGCThreads` 控制并发线程。
- 「并行（parallel）」指多个 GC 线程同时工作但**暂停用户线程**；「并发（concurrent）」指 GC 线程与用户线程**同时运行**。这两个词的区别是理解收集器的关键。

### 3.2 老年代：CMS

```bash
-XX:+UseConcMarkSweepGC
```

CMS（Concurrent Mark Sweep，并发标记清除）是 JDK 5 引入、以**缩短停顿**为目标的老年代收集器。它的完整工作流程分四个阶段：

```text
[1] 初始标记 (Initial Mark)      STW，很快，只标记 GC Roots 直接关联的对象
[2] 并发标记 (Concurrent Mark)   并发，从初始标记的对象开始做可达性分析（最耗时）
[3] 重新标记 (Remark)            STW，修正并发标记期间因用户线程运行导致标记变动
[4] 并发清除 (Concurrent Sweep)  并发，清除死亡对象（不整理，留下内存碎片）
```

```mermaid
sequenceDiagram
    participant U as 用户线程
    participant G as GC 线程（CMS）
    Note over U,G: 老年代占用达到 CMSInitiatingOccupancyFraction
    G->>U: [1] 初始标记 Initial Mark（STW，很短）
    Note over U,G: 应用暂停，仅标记 GC Roots 直接关联对象
    U-->>G: 恢复运行
    G->>G: [2] 并发标记 Concurrent Mark（最耗时，与应用并发）
    U-->>G: 并发期间修改引用 → 记入脏卡 Dirty Card Queue
    G->>U: [3] 重新标记 Remark（STW，修正标记）
    Note over U,G: 可配合 CMSScavengeBeforeRemark 先清年轻代
    U-->>G: 恢复运行
    G->>G: [4] 并发清除 Concurrent Sweep（不整理，留下碎片）
    Note over U,G: 若期间老年代被填满 → Concurrent Mode Failure → 退化为 Serial Old 全堆 STW
```

图解说明：

- 四个阶段里只有 **①初始标记** 和 **③重新标记** 需要暂停用户线程，②④ 都与业务并发执行，这是 CMS 停顿短的全部秘密。
- ③重新标记的耗时取决于「并发期间应用改了多少引用」——脏卡越多越慢，所以常配 `-XX:+CMSScavengeBeforeRemark` 先清空年轻代。
- ④并发清除**不移动对象**，因此留下内存碎片；碎片导致大对象分配失败（promotion failed），只能靠 Full GC 时的压缩来治。

CMS 的核心优势：把最耗时的「标记」和「清除」都做成并发的，只有初始标记和重新标记需要暂停用户线程，因此停顿时间远低于 Serial Old / Parallel Old。

CMS 的核心代价：

1. **对 CPU 敏感**。并发阶段要占用 CPU，与应用争抢核心数，CPU 少（< 4 核）时反而可能降低吞吐量。
2. **产生内存碎片**。CMS 用「标记-清除」而非「标记-整理」，不移动对象。碎片会导致大对象分配失败，即使老年代总空闲空间足够。这叫**晋升失败（promotion failed）**。
3. **需要预留空间**。CMS 在老年代还没填满时就要启动（由 `CMSInitiatingOccupancyFraction` 控制），因为并发阶段应用还在分配。如果预留空间被耗尽，CMS 来不及回收，就会发生 **Concurrent Mode Failure**，此时 JVM 退化到 Serial Old（单线程、全堆、STW）做一次 Full GC——停顿时间通常是灾难性的。
4. **JDK 9 起被标记为废弃（deprecated），JDK 14 起被移除**。新项目应优先考虑 G1（JDK 9+ 的默认收集器）、ZGC（JDK 15 转正）、Shenandoah。CMS 相关的调优经验仍有价值（很多老系统仍在跑 CMS），但不要在新系统上主动选择它。

### 3.3 CMS 详细参数

#### 3.3.1 并发标记与重新标记

```bash
-XX:+CMSParallelRemarkEnabled
```

允许在**重新标记（Remark）阶段使用多线程并行**执行，缩短 Remark 的 STW 时间。原注释写的「允许并发标记，降低标记过程的停顿」意思接近；严格地说，这个参数加速的是 Remark 阶段（`Initial Mark` 阶段的并行由 `-XX:+CMSParallelInitialMarkEnabled` 控制）。

Remark 阶段之所以可能很慢，是因为它要处理「并发标记期间发生的引用变化」。CMS 用**卡表（Card Table）+ Dirty Card Queue** 记录这些变化，Remark 时要扫描这些脏卡。如果应用在此期间修改引用极多，脏卡数量巨大，Remark 就会很慢。

配合 `-XX:+CMSScavengeBeforeRemark`，可以在 Remark 之前先做一次 Minor GC，把年轻代清干净——既减少了 Remark 要扫描的年轻代对象数量，也减少了**跨代引用（老年代对象引用年轻代对象）**造成的扫描成本，是 CMS 调优的常用组合。

#### 3.3.2 并发线程数

```bash
-XX:ConcGCThreads=8
```

设置 CMS **并发阶段**使用的线程数（初始标记、并发标记、重新标记、并发清除等）。

- 默认值是由 `ParallelGCThreads` 和 CPU 核数推导出来的（通常是 `ParallelGCThreads` 的 1/4 左右，具体算法随版本变化，以具体版本为准）。
- 并发线程太少 → 并发阶段变慢 → 老年代被填满前回收不完 → Concurrent Mode Failure。
- 并发线程太多 → 与应用争 CPU，应用吞吐下降。
- 8 线程通常意味着机器有 16 核以上的算力余量。取值需要结合 CPU 核数与应用的 CPU 使用率来定。

#### 3.3.3 触发阈值

```bash
-XX:CMSInitiatingOccupancyFraction=80
```

老年代占用达到 **80%** 时启动 CMS 回收。

这个值是「预留空间」思路的直接体现：CMS 要给并发阶段期间的应用分配留出缓冲。设得太高（比如 95）→ 缓冲不足，容易 Concurrent Mode Failure；设得太低（比如 50）→ CMS 回收太频繁，CPU 浪费，甚至可能出现「上一轮还没回收完，下一轮又被触发」的白费力气（称为 CMS 抖动）。

原注释中提到的那张「CMS 是可以和 Serial Old 联合使用的，后者作为备选方案」的图，说的正是这个退化路径：

```text
CMS 正常流程：  Initial Mark → Concurrent Mark → Remark → Concurrent Sweep   （停顿短）
                                    │
                    老年代被填满 / 分配失败
                                    ▼
Concurrent Mode Failure → 退化到 Serial Old 做 Full GC（单线程、STW、停顿长）
```

配合 `-XX:+UseCMSInitiatingOccupancyOnly` 可以让 JVM **严格只按** `CMSInitiatingOccupancyFraction` 触发，而不启用自适应阈值（HotSpot 默认会根据运行时统计自动调整触发阈值）。生产上通常建议两者成对出现，让触发时机可预测。

#### 3.3.4 碎片整理

```bash
-XX:+UseCMSCompactAtFullCollection
-XX:CMSFullGCsBeforeCompaction=0
```

- `-XX:+UseCMSCompactAtFullCollection`：在 Full GC 时开启**内存碎片整理（压缩）**，把存活对象移动到一端，合并空闲空间。合并过程**无法并发**，所以停顿时间较长。
- `-XX:CMSFullGCsBeforeCompaction=9`（原 JVM 参数笔记中的值）或 `0`（本笔记中的值）：**执行多少次不压缩的 Full GC 之后做一次压缩整理**。设为 0 表示每次 Full GC 都压缩。

两者是配套使用的：`UseCMSCompactAtFullCollection` 是总开关，`CMSFullGCsBeforeCompaction` 是频率。

权衡逻辑：

- `0`（每次都压缩）：碎片治理最彻底，但每次 Full GC 停顿最长。适合 Full GC 极少发生的场景。
- `9`（每 10 次压缩一次）：碎片慢慢积累，压缩成本被摊薄，但第 10 次 Full GC 会特别慢（出现周期性的长停顿毛刺）。
- 关闭压缩（`-XX:-UseCMSCompactAtFullCollection`）：Full GC 快，但碎片会让大对象分配失败 → 频繁 promotion failed，反而更糟。

补充：CMS 还有 `-XX:+CMSCompactOnConcurrentFailure`（在并发失败后做压缩）之类的相关开关，具体可用性以 JDK 版本为准。

#### 3.3.5 类卸载

```bash
-XX:+CMSClassUnloadingEnabled
```

让 CMS 对**永久代/元空间进行回收**，即允许卸载不再使用的类。

在 JDK 8 之前，CMS 默认不卸载类（`CMSClassUnloadingEnabled` 默认关闭），大量动态生成类的应用会因此撑爆永久代。JDK 8 之后元空间在堆外，类卸载默认行为随版本演进（`ClassUnloading` 相关开关的默认值随版本变化，以具体版本为准），但在 CMS 上显式打开仍是稳妥做法。

配合 `-XX:+CMSClassUnloadingEnabled` 常一起给的还有 `-XX:+CMSPermGenSweepingEnabled`（JDK 7 及更早，控制永久代的清扫），JDK 8 之后随永久代移除而失效。

#### 3.3.6 显式 GC 与并发

```bash
-XX:+ExplicitGCInvokesConcurrent
```

允许触发 Full GC 时**走并发路径**（在 CMS 下即并发 GC），而不是单线程 STW 的 Full GC。

背景：很多 NIO 框架（典型如 Netty）使用**堆外内存（Direct Memory）**。堆外内存不受 GC 直接管理，通常靠 `java.nio.DirectByteBuffer` 的 `Cleaner` 在**对象被 GC 回收时**释放。如果应用直接内存用得多、堆内压力小，GC 可能迟迟不触发，导致堆外内存一直无法释放，最终 `OutOfMemoryError: Direct buffer memory`。Netty 等框架为此会**显式调用 `System.gc()`** 来推动回收。

- 如果禁用显式 GC（`-XX:+DisableExplicitGC`）：`System.gc()` 被完全忽略，堆外内存可能长期不释放 → 直接内存 OOM。
- 如果启用但不并发（默认）：每次 `System.gc()` 都是一次 STW Full GC，NIO 框架频繁调用会严重影响服务性能。
- 启用 `ExplicitGCInvokesConcurrent`：显式 GC 走并发路径，停顿短得多，是折中方案。

生产建议：**`-XX:+ExplicitGCInvokesConcurrent` 与 `-XX:+DisableExplicitGC` 不要同时开**，后者会直接把前者架空。选哪个取决于是否用了大量堆外内存。

### 3.4 关于 PLAB

原笔记有如下记录：

> 疑问，听说过 TLAB，没听过 PLAB，PLAB 是晋升本地分配缓冲，是垃圾回收清理数据时基于线程分配的分区，应更是用于提升 CMS 效率的一个参数，进阶调优知识

```bash
-XX:OldPLABSize=16
```

下面把 TLAB 与 PLAB 的关系讲清楚：

- **TLAB（Thread Local Allocation Buffer，线程本地分配缓冲）**：属于**堆内年轻代（Eden）**。JVM 给每个线程在 Eden 区划一小块私有空间，线程分配对象时在自己的 TLAB 里做指针碰撞（bump-the-pointer），不需要加锁，避免多线程分配时的同步开销。默认开启（`-XX:+UseTLAB`），大小由 `-XX:TLABSize`（初始值）、`-XX:MinTLABSize`、`-XX:TLABWasteTargetPercent` 等控制。TLAB 用完再申请新的。

- **PLAB（Promotion Local Allocation Buffer，晋升本地分配缓冲）**：属于**老年代**，只在 **GC 线程**之间使用。年轻代 GC 时，存活的年轻对象要**晋升**到老年代。如果多个 GC 线程都直接往老年代的全局分配指针上申请空间，会有同步竞争。PLAB 的做法是：每个 GC 线程先从老年代申请一块私有的缓冲（默认 1024 字节量级），晋升对象时先写进自己的 PLAB，用完再申请下一块。这样把竞争降到了「申请新块」的频率上。

所以原笔记里「基于线程分配的分区」的理解方向是对的，只是 TLAB 服务**应用线程的分配**，PLAB 服务**GC 线程的晋升**。

- `-XX:OldPLABSize`：老年代 PLAB 的**初始大小**（单位是**字长 word**，不是字节；32 位 JVM 一个 word 4 字节，64 位 8 字节）。设置为 16 即 16 words。
- 相关参数还有 `-XX:MinOldPLABSize`（动态调整的下限）、`-XX:MaxOldPLABSize`（上限）。PLAB 大小会在上下限之间动态调整。
- 这是典型的**进阶调优参数**：只有在 GC 日志显示晋升竞争严重、对象晋升速率极高时才需要碰。日常调优先从堆大小、新生代比例、收集器选择入手，不要一上来就调 PLAB。

## 四、打印控制（GC 日志）

没有日志的调优是盲人摸象。上面所有内存与收集器参数的效果，都必须通过 GC 日志验证。

### 4.1 基本控制

```bash
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
-XX:+PrintGCTimeStamps
```

- `-XX:+PrintGCDetails`：打印 GC 详情。JDK 8 及更早使用；JDK 9+ 用统一日志框架 `-Xlog:gc*` 替代（`-XX:+PrintGCDetails` 在新版本中被映射到等效的 `-Xlog` 配置，或被忽略/移除，具体行为以具体版本为准）。
- `-XX:+PrintGCDateStamps`：日志带**绝对日期时间**（如 `2026-01-01T12:00:00.123+0800`），便于与业务日志对齐。
- `-XX:+PrintGCTimeStamps`：日志带**相对 JVM 启动的秒数**（如 `12345.678:`），便于看间隔与趋势。

一般三个一起开。JDK 8 下典型输出：

```text
2026-01-01T12:00:00.123+0800: 12345.678: [GC (Allocation Failure) [ParNew: 1747624K->20480K(1900544K), 0.0134567 secs] 1747624K->171234K(5067776K), 0.0135445 secs] [Times: user=0.05 sys=0.00, real=0.01 secs]
```

读法：

- `ParNew: 1747624K->20480K(1900544K)`：新生代「回收前 → 回收后（新生代容量）」，耗时 0.013 秒。
- `1747624K->171234K(5067776K)`：**整个堆**「回收前 → 回收后（堆容量）」。差值 3570K 就是**晋升到老年代的量**。
- `[Times: user=0.05 sys=0.00, real=0.01 secs]`：user 是所有 GC 线程的 CPU 时间之和，real 是墙钟时间。`user > real` 说明用了多线程；`user` 远大于 `real` 的倍数超过线程数就要留意。

### 4.2 堆信息（before / after）

```bash
-XX:+PrintHeapAtGC
```

在每次 GC 前后各打印一次**各内存区域的详细占用**（Eden、From、To、老年代、元空间/永久代、容量、使用率）。这是定位「哪个区域在涨」的第一手资料。

JDK 8 典型输出：

```text
{Heap before GC invocations=120 (full 3):
 par new generation   total 1900544K, used 1747624K [0x00000006c0000000, 0x0000000740000000, 0x0000000740000000)
  eden space 1696768K, 100% used [0x00000006c0000000, 0x0000000727800000, 0x0000000727800000)
  from space 203776K,  25% used [0x0000000727800000, 0x0000000733c00000, 0x0000000740000000)
  to   space 203776K,   0% used [0x0000000734000000, 0x0000000734000000, 0x0000000740000000)
 concurrent mark-sweep generation total 3167232K, used 1294828K [...]
 Metaspace       used 43210K, capacity 45000K, committed 45440K, reserved 1064960K
}
{Heap after GC invocations=121 (full 3):
 ...
}
```

关注点：

- `invocations=120 (full 3)`：GC 总次数与 Full GC 次数。Full GC 次数快速上涨是危险信号。
- `eden ... 100% used`：Eden 打满触发 Minor GC 属正常（Allocation Failure）。但如果 Eden 长期不满却有 GC，说明触发了别的机制（如 `System.gc()`）。
- `Metaspace used/capacity/committed/reserved`：used 接近 capacity 就要警惕元空间不足。

> 日志量大，生产环境要注意磁盘与 IO 开销，一般配合日志轮转（见 JVM 参数设置笔记中的 `-XX:+UseGCLogFileRotation`）。

### 4.3 年代分布

```bash
-XX:+PrintTenuringDistribution
```

显示每次 Minor GC 时 **Survivor 区中各个年龄段的对象大小**，以及本轮的**晋升阈值**（Desired survivor size / tenuring threshold）。这是调 `MaxTenuringThreshold` 和 `SurvivorRatio` 的直接依据。

JDK 8 典型输出：

```text
Desired survivor size 104857600 bytes, new threshold 5 (max threshold 15)
- age   1:    1234568 bytes,    1234568 total
- age   2:     234567 bytes,    1469135 total
- age   3:      45678 bytes,    1514813 total
```

读法：

- `Desired survivor size 104857600`：Survivor 的**目标容量**（= Survivor 容量 × `TargetSurvivorRatio`，默认 50%）。所有年龄段对象的总大小不应超过它，否则**晋升阈值会被提前降低**。
- `new threshold 5`：本轮实际使用的晋升阈值是 5（受 `MaxTenuringThreshold` 上限约束）。如果某年龄段的 total 超过了 `Desired survivor size`，JVM 会**自动下调** threshold，让对象更早晋升——这就是「我设了 MaxTenuringThreshold=15，为什么对象 5 岁就晋升了」的原因。
- `- age N: xxx bytes, yyy total`：年龄 N 的对象大小与累计大小。

调优用法：如果观察到 threshold 总是被自动下调，说明 Survivor 太小（应调大 `SurvivorRatio`）或存活对象太多（应调大新生代）。

### 4.4 安全点（停顿）

```bash
-XX:+PrintGCApplicationConcurrentTime
-XX:+PrintGCApplicationStoppedTime
```

这两个参数分别打印：

- `PrintGCApplicationConcurrentTime`：**应用线程连续运行**的时间（两次 GC 之间的运行时长）。
- `PrintGCApplicationStoppedTime`：**应用线程被暂停**的总时长及原因。

典型输出：

```text
Total time for which application threads were stopped: 0.0135445 seconds, Stopping threads took: 0.0001234 seconds
```

`Stopping threads took` 这一项非常关键：它是**从 JVM 发出暂停信号到所有线程真正停下**的时间。如果这个值很大（几十毫秒以上），说明存在**安全点（Safepoint）进入困难**：某些线程长时间不响应暂停信号，常见元凶是：

- 超长循环且循环体内没有 safepoint poll（历史上 `-XX:+UseCountedLoopSafepoints` 相关问题）；
- 大数组 `System.arraycopy`、长 `fill`/`copyOf`；
- JNI 调用长时间不返回（进入 native 的线程无法被暂停）；
- 页面错误（swap 被换出）导致线程被阻塞；
- 超大对象的分配与初始化。

安全点停顿过长往往表现为「GC 日志里 GC 本身很短，但应用却卡了 100ms」，此时看 `Stopping threads took` 就能定位。

### 4.5 JDK 9+ 的统一日志

JDK 9 起引入了 JEP 158 的统一日志（Unified JVM Logging），老参数逐步被替代。常用写法：

```bash
# 等效于 PrintGCDetails + 时间戳
-Xlog:gc*:file=/var/log/gc.log:time,uptime,level,tags:filecount=5,filesize=5m

# 只看 GC 概要
-Xlog:gc

# 详细 GC + 安全点
-Xlog:gc*,safepoint

# 类加载/卸载（排查 Metaspace 溢出）
-Xlog:class+load=info,class+unload=info
```

格式：`-Xlog[:[what][:[output][:[decorators][:output-options]]]]`。具体 tag 名与可用性以具体 JDK 版本为准。

## 五、其它

### 5.1 压缩指针

```bash
-XX:+UseCompressedClassPointers
-XX:+UseCompressedOops
```

这两个参数是**64 位 JVM 的内存优化**手段。

**背景**：对象引用在 64 位 JVM 上天然是 8 字节，而 32 位只有 4 字节。64 位下对象头从 32 位的 8 字节涨到 16 字节（Mark Word 8 + Klass Pointer 8），引用本身也翻倍，整体内存占用比 32 位多约 20%~50%，同时 CPU 缓存能装的对象变少，命中率下降。

**压缩普通对象指针（Compressed OOPs）**

- `-XX:+UseCompressedOops`：把对象引用从 8 字节压成 4 字节。
- 原理是**指针移位**：引用不直接存地址，而是存「地址 >> 3」（按 8 字节对齐，对象地址低 3 位必为 0）。解引用时左移 3 位还原。3 位移位支持 2³ × 2³² = 2³⁵ = **32 GB** 的堆寻址范围。
- 编码方式：`0` 表示 null；正常对象指针存 `(addr >> 3) | 0`；`1` 表示**窄 NULL（narrow NULL）**；高位为 1 表示指向**堆外对象（未压缩）**，这是堆外对象（如 `DirectByteBuffer`）能被压缩指针体系兼容的原因。
- 自动启用：堆 **< 32 GB** 时 HotSpot 默认开启。**堆 ≥ 32 GB 时自动关闭**（因为移位不够了），这是「32 GB 堆有时比 36 GB 堆更省内存、更快」的由来。

**压缩类指针（Compressed Class Pointers）**

- `-XX:+UseCompressedClassPointers`：把**对象头里的 Klass Pointer**（指向方法区/元空间中类元数据的指针）从 8 字节压成 4 字节，对象头从 16 字节降到 12 字节。
- 它需要一个额外的间接层：对象头里存的是**压缩类空间（Compressed Class Space）**中的偏移量，而不是直接指向元空间。压缩类空间是元空间里一块**独立分配的连续区域**，默认上限 1 GB（`-XX:CompressedClassSpaceSize`）。
- 依赖关系：`UseCompressedClassPointers` 通常依赖 `UseCompressedOops`。历史上可以独立开启，JDK 15 起随着 ZGC 支持压缩类指针等演进，两者的独立配置能力有变化，**具体行为以具体版本为准**。
- 关闭它意味着每个对象多 4 字节，百万级对象的堆会明显变大，同时压缩类空间也不必再分配。

**实践建议**

```bash
# 堆 < 32GB：保持默认开启（不要显式关闭）
# 堆 >= 32GB：自动关闭；此时若想继续压缩，需缩小堆或接受内存上涨
```

判断是否生效：

```bash
java -XX:+PrintFlagsFinal -version | grep -i compress
```

输出会显示 `bool UseCompressedOops = true`、`bool UseCompressedClassPointers = true` 及其实际取值。

## 六、完整示例：一份 CMS 时代的生产配置

把上面所有参数组装成一个完整示例（CMS 时代典型配置，仅作示例，数值需按机器规格调整）：

```bash
java \
  # ===== 堆 =====
  -XX:InitialHeapSize=5368709120 \
  -XX:MaxHeapSize=5368709120 \
  -XX:NewSize=2684354560 \
  -XX:MaxNewSize=2684354560 \
  -XX:SurvivorRatio=4 \
  # ===== 元空间 =====
  -XX:MetaspaceSize=134217728 \
  -XX:MaxMetaspaceSize=268435456 \
  # ===== 收集器 =====
  -XX:+UseParNewGC \
  -XX:+UseConcMarkSweepGC \
  -XX:+CMSParallelRemarkEnabled \
  -XX:ConcGCThreads=8 \
  -XX:CMSInitiatingOccupancyFraction=80 \
  -XX:+UseCMSCompactAtFullCollection \
  -XX:CMSFullGCsBeforeCompaction=0 \
  -XX:+CMSClassUnloadingEnabled \
  -XX:+ExplicitGCInvokesConcurrent \
  -XX:OldPLABSize=16 \
  # ===== 日志 =====
  -XX:+PrintGCDetails \
  -XX:+PrintGCDateStamps \
  -XX:+PrintGCTimeStamps \
  -XX:+PrintHeapAtGC \
  -XX:+PrintTenuringDistribution \
  -XX:+PrintGCApplicationConcurrentTime \
  -XX:+PrintGCApplicationStoppedTime \
  -Xloggc:/var/log/gc.log \
  -XX:+UseGCLogFileRotation \
  -XX:NumberOfGCLogFiles=5 \
  -XX:GCLogFileSize=5M \
  # ===== 其它 =====
  -XX:+UseCompressedClassPointers \
  -XX:+UseCompressedOops \
  -jar app.jar
```

> 注意：以上 `bash` 注释在 `\` 续行写法中并不可靠（`#` 注释会阻断续行），实际脚本里应把注释单独成行或放到变量里。这里仅为分组说明。

检查参数是否被接受、是否有被覆盖的：

```bash
java -XX:+PrintFlagsFinal -version | grep -iE "heap|new|survivor|metaspace|concgc|cms|compress"
java -XX:+PrintCommandLineFlags -version
```

`-XX:+PrintCommandLineFlags` 会输出 JVM 最终生效的关键参数（包含默认推导值），是「参数到底生效没有」的最快验证方式。

## 七、常见问题与注意事项

1. **把 `-Xmx` 当成进程内存上限**
   - 只限制了堆。堆外（元空间、直接内存、线程栈、CodeCache、GC 自身结构）都在 `-Xmx` 之外。容器里必须按进程总内存留余量。
2. **CMS 时代参数用在 JDK 9+ / 11 / 17 上**
   - `-XX:+UseConcMarkSweepGC` 在 JDK 9 被标记废弃，**JDK 14 已被移除**，指定会直接启动失败（`Unrecognized VM option`）。JDK 9+ 的默认收集器是 G1；大堆低停顿可选 ZGC（JDK 15 正式支持）。迁移前务必核对目标 JDK 版本。
3. **`-XX:+UseParNewGC` 与 `-XX:+UseParallelGC` 同时给**
   - 会导致启动失败。选其一，或干脆不指定让 JVM 自动组合。
4. **`SurvivorRatio` 实际比例与预期不符**
   - Survivor 有最小值限制；且 Survivor 过小触发提前晋升。要看日志确认。
5. **元空间不设上限**
   - 默认可以无限增长到进程内存，容器里表现为被 OOM Killer 杀掉且无 Java 异常。务必设 `MaxMetaspaceSize`。
6. **`PrintTenuringDistribution` 显示阈值远小于 `MaxTenuringThreshold`**
   - 正常现象：Survivor 装不下时 JVM 会自动下调阈值。说明 Survivor 太小或存活对象太多。
7. **GC 日志把磁盘写满**
   - `PrintHeapAtGC` + `PrintTenuringDistribution` 输出量很大，务必配轮转或接到日志采集。
8. **压缩指针的 32 GB 边界**
   - 堆一旦 ≥ 32 GB，压缩指针自动关闭，内存占用与缓存命中率都会变差。需要大堆时，优先评估 G1/ZGC 下的实际表现，而不是单纯加大堆。
9. **参数调优没有数据支撑**
   - 改参数前先开日志观察 1~2 个完整业务周期；改完再对比同一周期。没有基线的调优是运气。
10. **不要依赖「默认值一定最优」**
    - 默认值随 JDK 版本变化（JDK 8 默认 Parallel，JDK 9+ 默认 G1，容器感知策略也在演进）。升级 JDK 后应重新评估 GC 配置，**以具体版本为准**。

## 八、小结

GC 参数设置可以归纳为四条主线：

- **划内存**：`InitialHeapSize`/`MaxHeapSize` 设成一样避免运行期扩缩容；`NewSize`/`MaxNewSize` 决定 Minor GC 频率；`SurvivorRatio` 决定对象在年轻代的「缓冲池」大小；`MetaspaceSize` 是触发阈值、`MaxMetaspaceSize` 是硬上限。
- **选收集器**：新生代 ParNew 与老年代 CMS 是经典组合，CMS 的并发标记/清除换来短停顿，代价是 CPU 敏感、内存碎片和 Concurrent Mode Failure 风险。围绕 CMS 的关键旋钮是 `CMSInitiatingOccupancyFraction`（预留空间）、`UseCMSCompactAtFullCollection` + `CMSFullGCsBeforeCompaction`（碎片整理）、`CMSClassUnloadingEnabled`（类卸载）、`ExplicitGCInvokesConcurrent`（显式 GC 走并发）。PLAB 属于 GC 线程的晋升缓冲，是进阶参数。
- **开日志**：`PrintGCDetails` + 时间戳看总量，`PrintHeapAtGC` 看区域分布，`PrintTenuringDistribution` 看年龄结构，`PrintGCApplicationStoppedTime` 定位安全点停顿。这是所有调优的基础。
- **省内存**：`UseCompressedOops` / `UseCompressedClassPointers` 在 32 GB 堆以内默认生效，是 64 位 JVM 抵消内存膨胀的关键手段。

调优的通用方法论始终是：**先定资源边界 → 打开日志 → 找出瓶颈（哪个区域在涨、停顿在哪）→ 一次只改一个参数 → 观察对比**。参数名与默认值在不同 JDK 版本间会变化，遇到版本敏感的内容，务必以目标 JDK 的 `-XX:+PrintFlagsFinal` 输出为准。

## 相关笔记

- [class文件中的各组成字段简单说明](class-file-fields.md)
- [jvm内存划分](jvm-memory-layout.md)
- [jvm参数设置](jvm-parameters.md)
- [jvm类运行机制](jvm-class-loading.md)
- [jvm虚拟机20-内存区域详解(eden space、survivor space、old gen、code cache和perm gen)](jvm-memory-regions-detail.md)
