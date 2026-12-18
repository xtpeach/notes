---
title: JVM参数设置
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# JVM参数设置

JVM参数设置

> **一句话**：JVM 参数是控制虚拟机行为的唯一外部手段；写之前先确认「它属于哪一类、当前 JDK 版本还认不认、写在 `-jar` 之前还是之后」，再动手。

## 一、背景与参数分类

JVM 参数是控制虚拟机行为的唯一外部手段。一个应用的性能表现，很大程度上由启动参数决定。理解参数的第一步是搞清楚**参数的种类**与**书写位置**。

### 1.1 四类参数

| 类型 | 格式 | 说明 | 备注 |
| --- | --- | --- | --- |
| 标准参数 | `-<name>` | 所有 JVM 都支持，向后兼容 | `-version`、`-classpath`、`-D`、`-server`、`-jar` |
| 非标准参数 | `-X<name>` | 仅 HotSpot 支持，可能变化 | `-Xms`、`-Xmx`、`-Xmn`、`-Xss`、`-Xloggc` |
| 高级参数 | `-XX:<name>=<value>` | HotSpot 专有，最不稳定 | 布尔用 `-XX:+/-`，键值用 `-XX:<name>=<value>` |
| 实验性参数 | `-XX:+UnlockExperimentalVMOptions` 之后 | 需先解锁 | `-XX:+UseCGroupMemoryLimitForHeap`、`-XX:G1MaxNewSizePercent` 等 |

原笔记里的 `-XX:+UnlockExperimentalVMOptions` 正是第四类的开关，说明它后面跟着的参数是实验性的。

```mermaid
flowchart TD
    A["java [参数] -jar app.jar"] --> B{"参数前缀?"}
    B -->|"-name"| C["标准参数<br/>所有 JVM 支持，向后兼容<br/>-version / -classpath / -D / -jar"]
    B -->|"-Xname"| D["非标准参数<br/>仅 HotSpot<br/>-Xms / -Xmx / -Xmn / -Xss / -Xloggc"]
    B -->|"-XX:name=value"| E["高级参数<br/>HotSpot 专有，最不稳定<br/>-XX:+PrintGCDetails / -XX:MaxHeapSize=..."]
    C --> F{"是否 -D ?"}
    F -->|是| G["Java 系统属性<br/>System.getProperty(name)"]
    F -->|否| H[启动器 / JVM 行为]
    E --> I{"参数类别标签?"}
    I -->|product| J[直接可用]
    I -->|experimental| K["需先 -XX:+UnlockExperimentalVMOptions"]
    I -->|diagnostic| L["需先 -XX:+UnlockDiagnosticVMOptions"]
    I -->|develop| M["仅调试版 JVM 支持"]
```

图解说明：

- 四类参数的**稳定性递减**：标准参数几乎不变，`-X` 可能变，`-XX` 随版本增删（CMS 相关参数在 JDK 14 被整体移除就是例子）。
- `experimental` / `diagnostic` 必须先「解锁」，否则 JVM 直接报 `Unrecognized VM option` 启动失败——所以参数顺序上解锁开关必须在前面。
- `-D` 虽然写在 JVM 参数区，但设置的是 **Java 系统属性**，读它的是 `System.getProperty`，不是虚拟机内部逻辑。

### 1.2 `-XX` 布尔与键值

```bash
-XX:+PrintGCDetails        # 开启（+）
-XX:-PrintGCDetails        # 关闭（-）
-XX:MaxHeapSize=5368709120 # 键值（单位是字节！也接受 k/m/g 后缀）
```

注意 `-XX` 键值参数的**单位通常是字节**，可以写 `k`/`m`/`g`（不区分大小写，如 `256m`、`5M`、`1g`）。但也有例外（PLAB 用 word，`-XX:MaxTenuringThreshold` 是次数，`-XX:SurvivorRatio` 是比值），以具体参数文档为准。

### 1.3 书写位置

```bash
# 命令行
java -Xmx2g -jar app.jar

# 环境变量（容器/脚本常用）
export JAVA_OPTS="-Xms2g -Xmx2g"
java $JAVA_OPTS -jar app.jar

# JDK 9+ 启动时读文件
java @options.txt -jar app.jar
```

参数必须写在 `-jar app.jar`（或主类名）**之前**，写在之后会被当成应用参数传给 `main`。

### 1.4 排查参数是否生效

```bash
# 打印 JVM 最终生效的关键参数（含默认推导值）
java -XX:+PrintCommandLineFlags -version

# 打印全部参数（含默认值、是否被修改）
java -XX:+PrintFlagsFinal -version | grep -i heap

# 打印初始参数
java -XX:+PrintFlagsInitial -version
```

`-XX:+PrintFlagsFinal` 的输出格式：

```text
[Global flags]
     bool UseCompressedOops                        = true      {lp64_product}
     bool UseCompressedClassPointers               = true      {lp64_product}
     uintx MaxHeapSize                            := 5368709120 {product}
   size_t MetaspaceSize                            = 134217728 {product}
```

- `=` 表示**未修改，用的是默认值**；`:=` 表示**被命令行或 JVM 自身逻辑改过**。
- `{product}` / `{experimental}` / `{diagnostic}` / `{develop}` 表示参数类别。`{experimental}` 的必须先 `UnlockExperimentalVMOptions`，`{diagnostic}` 的要先 `UnlockDiagnosticVMOptions`。

## 二、系统属性（`-D`）

原笔记记录了以下 `-D` 参数：

```bash
-Duser.timezone=Asia/Shanghai
-Dclient.encoding.override=UTF-8
-Dfile.encoding=UTF-8
-Djava.security.egd=file:/dev/./urandom
```

`-D<name>=<value>` 设置的是 **Java 系统属性（System Property）**，不是 JVM 内部参数。它通过 `System.getProperty(name)` 读取，JVM 会用它初始化一些全局行为。

### 2.1 `-Duser.timezone=Asia/Shanghai`

设置 JVM 默认时区。不设置时，JVM 会取**操作系统时区**（Linux 上读 `/etc/localtime`，容器里往往变成 UTC）。设成 `Asia/Shanghai` 后，所有 `Date`/`Calendar`/日志时间戳的默认时区都是东八区。

为什么重要：

- 容器镜像基础镜像通常 UTC，日志时间与业务时间差 8 小时，排查问题时极其痛苦；
- 数据库连接、`@Scheduled` 定时任务、`SimpleDateFormat` 的默认时区都受影响；
- JDK 8 之后可用 `-Djava.time.zone.DefaultZoneRulesProvider` 或直接 `TimeZone.setDefault()`，但 `-Duser.timezone` 是最简单的方式。

注意：`user.timezone` **只影响默认时区**，不影响时间戳（epoch millis）本身。跨系统传时间应始终传 epoch 或带时区的 ISO 8601 字符串。

### 2.2 `-Dfile.encoding=UTF-8`

设置 **JVM 默认字符集**（`Charset.defaultCharset()`）。JDK 18 之前，它默认取**操作系统 locale 的编码**：

- Windows 中文环境默认是 `GBK`；
- Linux 容器里因为 `LANG` 未设或为 `POSIX`，默认可能是 `ANSI_X3.4-1968`（即 ASCII）；
- 这会导致中文乱码、日志乱码、文件读写乱码。

**JDK 18 之前强烈建议显式设置**（JEP 400 在 JDK 18 把默认字符集统一成了 UTF-8，`-Dfile.encoding` 的必要性下降，但仍可用于覆盖）。

### 2.3 `-Dclient.encoding.override=UTF-8`

控制**客户端（控制台/终端）I/O 编码**。在 JDK 8 及更早，它是 `sun.jnu.encoding` 的替代/补充，影响 `System.out`/`System.in` 的编码。JDK 9+ 引入了 `-Dsun.stdout.encoding` 与 `-Dsun.stderr.encoding` 两个更明确的参数。

设置它的场景：程序在 Windows 控制台输出中文、日志写入标准输出但被容器日志采集器按 UTF-8 解析。**Windows 控制台默认是 GBK**，如果不覆盖，输出的 UTF-8 中文会变成乱码。

三者配合的效果：

```bash
-Dfile.encoding=UTF-8            # 内部默认字符集（字符串与文件）
-Dclient.encoding.override=UTF-8 # 控制台 I/O 编码
-Dsun.stdout.encoding=UTF-8      # JDK 9+，标准输出编码
-Dsun.stderr.encoding=UTF-8      # JDK 9+，标准错误编码
```

### 2.4 `-Djava.security.egd=file:/dev/./urandom`

这个参数与**随机数生成**有关，值得讲清背景。

Java 的 `SecureRandom` 需要熵源。默认情况下，它使用 `/dev/random` 作为熵源。而 `/dev/random` 是**阻塞式**的：当系统熵池（entropy pool）不足时，读操作会**一直阻塞**直到收集到足够噪声。服务器启动阶段（尤其是没有键盘鼠标输入的虚拟机/容器），熵池增长很慢，容易出现：

- Tomcat/应用启动卡住几十秒到几分钟（卡在 `SecureRandom` 初始化）；
- 大量使用随机数（UUID、会话 ID、TLS 握手、数据库连接池初始化）时频繁阻塞。

`/dev/urandom` 是**非阻塞**的：它复用熵池，用伪随机算法扩展，即使熵池不足也立即返回。所以：

```bash
-Djava.security.egd=file:/dev/./urandom
```

- `java.security.egd` 指定 `SecureRandom` 的熵源路径；
- 值写作 `file:/dev/./urandom`（带 `/./`）是历史兼容写法：早期 JDK 对路径解析有差异，加 `./` 可绕过某些版本的 bug，社区约定俗成沿用至今；
- 在 JDK 8 中还可以用 `-Djava.security.egd=file:/dev/urandom`（不加 `./`）或改 `java.security` 文件里的 `securerandom.source`；
- JDK 11+ 的默认实现已经更倾向于非阻塞源，该参数的必要性下降，但保留无害。

**安全权衡**：`/dev/urandom` 在熵池不足时输出是伪随机的，理论上可预测性略高。对绝大多数业务（会话 ID、UUID）完全足够；对**生成长期密钥**（如 TLS 私钥、密钥派生）应谨慎，实际部署中多数系统仍选择 `urandom` 以避免启动卡死，具体取舍看安全等级要求。

补充排查手段：`cat /proc/sys/kernel/random/entropy_avail` 看熵池；安装 `haveged`/`rng-tools` 提高熵供给。

## 三、容器与内存相关参数

```bash
-XX:+UnlockExperimentalVMOptions
-XX:+UseCGroupMemoryLimitForHeap
-XX:MaxRAMFraction=1
```

### 3.1 背景：容器化的 JVM 内存感知问题

容器（Docker/Kubernetes）通过 **cgroup** 限制内存。但老版本 JVM（**JDK 8u191 之前**）在读取可用内存时，用的是 `sysconf(_SC_PHYS_PAGES)` —— 那是**宿主机**的物理内存，而不是 cgroup 限制。于是：

- 宿主机 64 GB，容器 limit 2 GB；
- JVM 读到 64 GB，按默认策略把堆设成 64/4 = 16 GB；
- 容器用满 2 GB 就被 **OOM Killer** 杀掉，日志里**看不到任何 Java 异常**，`dmesg` 里能看到 `Out of memory: Kill process`。

这是容器化 Java 应用最经典的问题。

```mermaid
flowchart LR
    A["容器启动，cgroup limit = 2GB"] --> B["JVM 读取可用内存"]
    B --> C{"是否具备容器感知?"}
    C -->|"JDK 8u191 之前<br/>读 sysconf 物理内存"| D["读到宿主机 64GB"]
    D --> E["默认堆 = 64GB / 4 = 16GB"]
    E --> F["容器用到 2GB 即被 OOM Killer 杀掉<br/>Java 层无任何异常"]
    C -->|"UseContainerSupport<br/>或 UseCGroupMemoryLimitForHeap"| G["读到 cgroup limit 2GB"]
    G --> H["堆 = 2GB × MaxRAMPercentage(75%) = 1.5GB"]
    H --> I["堆外留 0.5GB 余量<br/>进程内存可控"]
    F -.->|"根本解：升级 JDK<br/>或显式设 -Xmx"| I
```

图解说明：

- 症状的辨识特征是「**容器被杀但没有 Java 异常**」，要去看 `dmesg` 里的 `Out of memory: Kill process`。
- 容器感知只是让 JVM 读对分母，真正安全的做法仍然是**显式设置 `-Xmx`** 或 `-XX:MaxRAMPercentage`。
- `MaxRAMFraction=1` 把容器内存全给堆，堆外（Metaspace、Code Cache、线程栈、直接内存）就没余量了，是典型的事故配置。

```text
容器内存 8GB 的两种分配方式

  错误：MaxRAMFraction=1（堆吃掉全部）
  ┌──────────────────────────────────────────────────────┐
  │                    堆 -Xmx 8GB                        │ ← 堆外无余量
  └──────────────────────────────────────────────────────┘
     元空间 / CodeCache / 线程栈 / 直接内存  → 只能挤占或直接 OOM Killer

  正确：MaxRAMPercentage=75（堆 6GB，堆外 2GB）
  ┌───────────────────────────────────┬──────────────────┐
  │           堆 6GB (75%)            │  堆外 2GB (25%)  │
  │  年轻代 2GB │ 老年代 4GB          │ 元空间 256MB     │
  │  Eden 1.6G │ From 0.2G │ To 0.2G │ CodeCache 240MB  │
  │                                   │ 线程栈 N × 1MB   │
  │                                   │ 直接内存 / GC 开销│
  └───────────────────────────────────┴──────────────────┘
```

图解说明：

- `-Xmx` 只管堆，进程内存 = 堆 + 元空间 + Code Cache + 线程栈 + 直接内存 + GC 自身结构，容器配额必须按**总和**算。
- 堆内部分再按新生代/老年代、Eden/Survivor 细分，图中比例只是示意，实际要看 GC 日志里的存活集。
- 线程栈这一项容易被低估：`线程数 × -Xss`，1000 个线程 × 1 MB 就是 1 GB。

### 3.2 三个参数的分工

- `-XX:+UnlockExperimentalVMOptions`：解锁实验性参数。`UseCGroupMemoryLimitForHeap` 在老版本属于实验性，必须先解锁。

- `-XX:+UseCGroupMemoryLimitForHeap`：让 JVM **读取 cgroup 的内存限制**作为可用内存，而不是宿主机物理内存。JDK 8u191+ 开始默认开启（JDK 8u191 之后该选项为默认 true，且被标记为 product）。

- `-XX:MaxRAMFraction=1`：JVM 用「可用内存 × 1/MaxRAMFraction」作为**堆的最大值**。`MaxRAMFraction=1` 表示**把 cgroup 限制的内存全部给堆**（默认是 4，即 1/4）。

**危险点**：`MaxRAMFraction=1` 会把容器限制的内存全部分给堆，堆外（元空间、Code Cache、线程栈、直接内存）就没有余量了。实际生产中不建议设为 1，通常：

```bash
# JDK 8u191 之后 / JDK 11 之前常用
-XX:+UseContainerSupport
-XX:MaxRAMPercentage=75.0
-XX:InitialRAMPercentage=75.0
```

JDK 11+ 提供了更直观的百分比参数（JDK 8u191+ 也已回移植）：

```bash
-XX:MaxRAMPercentage=75.0     # 堆最大 = 容器内存 × 75%
-XX:InitialRAMPercentage=75.0 # 堆初始 = 容器内存 × 75%
-XX:MinRAMPercentage=50.0     # 容器内存很小时的下限比例
```

- `-XX:+UseContainerSupport`（JDK 8u191+/JDK 10+）是容器感知的总开关，默认开启。
- `-XX:MaxRAMPercentage` 取代 `MaxRAMFraction`，取值更直观；`MaxRAMFraction` 在新版本中被保留但不再推荐。
- **百分比取多少**：需给堆外留空间，经验上 70%~80%，具体取决于是否用 Netty（直接内存）、线程数（线程栈）、是否大量动态类（元空间）。

### 3.3 版本对照

| 版本 | 容器感知能力 |
| --- | --- |
| JDK 8u191 之前 | 无。需手动 `-Xmx` 或用 `-XX:+UseCGroupMemoryLimitForHeap`（实验性） |
| JDK 8u191 ~ 8u212 | `-XX:+UseContainerSupport` 默认开启，`MaxRAMFraction` 可用 |
| JDK 11 | `UseContainerSupport` 默认开启，引入 `MaxRAMPercentage` |
| JDK 17 / 21 | 同上，且对 cgroup v2 支持完善 |

**结论：涉及容器参数时务必以具体 JDK 版本为准。** 最稳妥的做法是**显式设置 `-Xmx`**，不依赖自动推导。

## 四、堆与分代参数

原笔记用括号分组记录了几组参数，逐组展开。

### 4.1 基础堆配置

```bash
-Xms1024m -Xmx1024m -Xmn400m -Xss1M -XX:MetaspaceSize=256M -XX:MaxMetaspaceSize=256M
```

- `-Xms1024m`：堆初始 1024 MB。`InitialHeapSize` 的简写。
- `-Xmx1024m`：堆最大 1024 MB。`MaxHeapSize` 的简写。
- **`-Xms` 与 `-Xmx` 相同**：避免运行期堆扩缩容（每次扩容都要向 OS 申请内存，且分代边界会重算，GC 策略漂移）。
- `-Xmn400m`：新生代 400 MB（同时设置 `NewSize` 与 `MaxNewSize`）。占堆的 400/1024 ≈ 39%。经验上新生代占堆的 1/3~1/2。
  - 注意：**`-Xmn` 会让 `-XX:NewRatio` 失效**。
- `-Xss1M`：每个线程的栈 1 MB。影响递归深度与线程总内存。
- `-XX:MetaspaceSize=256M`：元空间**触发 Full GC 的初始阈值**（不是「初始大小」，容易误解）。
- `-XX:MaxMetaspaceSize=256M`：元空间上限。**必须设置**，否则在容器里会一直涨到被 OOM Killer 杀掉。

### 4.2 分代比例与晋升

```bash
-XX:SurvivorRatio=8
-XX:MaxTenuringThreshold=5
-XX:PretenureSizeThreshold=1M
```

- `-XX:SurvivorRatio=8`：**Eden 与一个 Survivor 的比值**。8 意味着 `Eden : From : To = 8 : 1 : 1`，Eden 占新生代 8/10。HotSpot 默认值就是 8。

  在 `-Xmn400m` 下：Eden = 320 MB，每个 Survivor = 40 MB。

```text
-Xms1024m -Xmx1024m -Xmn400m -XX:SurvivorRatio=8  的堆布局

  堆 1024 MB
  ┌─────────────────────────────────┬────────────────────────────────────┐
  │        新生代 400 MB (39%)       │         老年代 624 MB (61%)         │
  ├──────────────┬────────┬─────────┤                                    │
  │  Eden 320MB  │From 40 │ To 40   │   存放熬过多轮 GC 的对象            │
  │  (8/10)      │ (1/10) │ (1/10)  │   与 PretenureSizeThreshold 大对象  │
  └──────────────┴────────┴─────────┴────────────────────────────────────┘

  线程栈 -Xss1M × 线程数   →  堆外，不在 1024 MB 之内
  元空间 256 MB            →  堆外，MaxMetaspaceSize 硬上限
```

图解说明：

- `-Xmn400m` 一旦给出，`-XX:NewRatio` 就失效；两者不要同时写。
- SurvivorRatio 的分母是**一个** Survivor，所以 Eden 占新生代的 `8/(8+1+1)` 而不是 `8/9`。
- 堆外那两块（线程栈、元空间）不在 `-Xmx` 之内，容量预算时必须单独算。

```mermaid
flowchart TD
    A["new 一个对象"] --> B{"逃逸分析判定未逃逸?"}
    B -->|是| C["栈上分配 / 标量替换<br/>根本不进堆"]
    B -->|否| D{"大小 > PretenureSizeThreshold ?"}
    D -->|是，且收集器是 Serial/ParNew| E["直接进老年代"]
    D -->|否| F["进入线程的 TLAB"]
    F --> G["TLAB 用完 → 在 Eden 指针碰撞分配"]
    G --> H{"Eden 满 → Minor GC"}
    H --> I{"年龄 >= 晋升阈值<br/>或 To 区装不下?"}
    I -->|是| J["晋升老年代"]
    I -->|否| K["复制到 Survivor，年龄 +1"]
    K --> H
```

图解说明：

- 「对象不一定从 Eden 分配」：栈上分配、TLAB、大对象直入老年代是三条例外路径。
- `PretenureSizeThreshold` **只对 Serial / ParNew 生效**，Parallel Scavenge 与 G1 忽略它（G1 用 Humongous Region）。
- 晋升有两条触发条件：年龄达标，或 Survivor 装不下（动态年龄判定）——后者是线上「对象莫名其妙提前变老」的常见原因。

- `-XX:MaxTenuringThreshold=5`：对象在 Survivor 区每熬过一次 Minor GC 年龄 +1，**年龄达到 5 就晋升到老年代**。默认最大 15（因为对象头 Mark Word 里年龄字段只有 4 bit，0~15）。

  调小（5）→ 对象更快晋升 → 老年代涨得快、Full GC 频繁，但年轻代复制成本低；
  调大（15）→ 对象在 Survivor 多熬几轮 → 复制成本高，但能过滤掉「中等寿命」的垃圾，避免污染老年代。

  **CMS 下有隐含约束**：CMS 的 `MaxTenuringThreshold` 实际会被限制在一个较小值（CMS 版本的实现与 Parallel 不同），且**动态阈值**会根据 Survivor 容量自动下调。真实阈值要看 `-XX:+PrintTenuringDistribution` 的输出。

- `-XX:PretenureSizeThreshold=1M`：**大对象直接分配到老年代**，跳过年轻代。超过 1 MB 的对象不再进 Eden。

  为什么要这样做：大对象（长数组、大 String）如果在年轻代，Minor GC 时复制成本很高（复制算法要搬移整块数据），且很可能直接撑爆 Survivor。直接进老年代可以避免这种浪费。

  **重要限制**：`-XX:PretenureSizeThreshold` **只对 Serial 和 ParNew 收集器生效**，Parallel Scavenge / G1 忽略它（G1 有自己的大对象机制 Humongous Region）。所以这个参数要跟 `-XX:+UseParNewGC` 搭配才有意义——原笔记正是这样配置的。

  另一个更严格的说法：「朝生夕死的大对象」直接进老年代反而会加速老年代填满（因为大对象很快死掉，却占着老年代空间要等 Full GC）。所以这个参数应该**谨慎使用**，只有在日志证实「大对象是长寿对象」时才调。

### 4.3 软引用与异常栈

```bash
(-XX:SoftRefLRUPolicyMSPerMB=0)
(-XX:-OmitStackTraceInFastThrow)
(-XX:ParallelGCThreads=4)
(-XX:+DisableExplicitGC)
```

**`-XX:SoftRefLRUPolicyMSPerMB`**：软引用（`SoftReference`）的回收策略。

JVM 的规则是：**空闲堆内存每多 1 MB，软引用对象多存活 1 毫秒**（按「LRU 最近最少使用」判断）。公式：

```text
软引用存活时间(ms) = SoftRefLRUPolicyMSPerMB × 空闲堆内存(MB)
```

- 默认值 1000（1 秒/MB）。空闲堆 1 GB → 软引用能活约 1000 秒 ≈ 16 分钟。
- 设为 **0** → 软引用对象在 GC 时**立即被清除**，等价于弱引用。这用于「内存敏感」场景：让软引用缓存不留恋，宁可重新构建也不占内存。
- 调大 → 软引用缓存存活更久，缓存命中率高，但可能占用更多内存。
- 软引用常用于**本地缓存**（Guava Cache 的 `softValues()`、MyBatis 缓存），理解这个参数有助于解释「缓存时好时坏」的现象。

**`-XX:-OmitStackTraceInFastThrow`**：关闭「快速抛异常时省略堆栈」。

背景：HotSpot 为了性能，对**反复抛出的同一类异常**（NPE、ArrayIndexOutOfBounds、ClassCastException、ArithmeticException 等）做了优化——当同一位置同一类型异常被抛出次数超过阈值后，JIT 会**省略异常栈信息**（stack trace 变成空的），因为构造完整栈帧的成本很高。

这会导致排查极其困难：

```text
java.lang.NullPointerException        ← 没有任何 at xxx 行信息
```

`-XX:-OmitStackTraceInFastThrow` 关闭这个优化，**保留完整堆栈**。

- **生产环境不建议开**：有性能损失（构造异常栈要遍历栈帧，代价高）。
- **排查线上问题时临时开启**：必须配合**压测或流量复制**验证性能影响。
- 更常见的替代方案：加 `-XX:+PreserveFramePointer`（对 perf 分析有用）或用 `-XX:MaxJavaStackTraceDepth` 保留深度。

**`-XX:ParallelGCThreads=4`**：并行 GC 线程数（ParNew、Parallel Young、CMS 的部分阶段）。

- 默认值由 CPU 核数推导（HotSpot 规则大致是：核数 ≤ 8 时等于核数，> 8 时为 `8 + (N-8)*5/8`；具体算法**以具体版本为准**）。
- 容器里如果 JVM 读错 CPU 数（老版本读宿主机的），会创建过多 GC 线程，浪费内存并增加调度开销。新版本通过 `UseContainerSupport` 修正。
- 4 线程意味着 4 核或刻意限制的 CPU 配额。

**`-XX:+DisableExplicitGC`**：**完全忽略 `System.gc()`**。

- 好处：防止第三方库（尤其 NIO 框架）乱调 `System.gc()` 引起 Full GC。
- 风险：堆外内存（Direct Memory）回收依赖 GC 触发 `Cleaner`。禁用后 Netty 等框架的堆外内存可能长期不释放 → `OutOfMemoryError: Direct buffer memory`。

原笔记同时列出了 `-XX:+DisableExplicitGC` 和 `-XX:+ExplicitGCInvokesConcurrent`，**这两个是互斥的**：后者要求显式 GC 走并发路径，而前者直接忽略显式 GC。实际使用时二选一：

```bash
# 方案 A：用 NIO/Netty 的应用（推荐）
-XX:+ExplicitGCInvokesConcurrent

# 方案 B：不用堆外内存、想彻底屏蔽 System.gc()
-XX:+DisableExplicitGC
```

## 五、收集器参数（CMS 组合）

原笔记给出的收集器组合是 **ParNew + CMS**：

```bash
-XX:+ScavengeBeforeFullGC
-XX:+UseParNewGC
-XX:+UseConcMarkSweepGC
-XX:+UseCMSCompactAtFullCollection
-XX:CMSFullGCsBeforeCompaction=9
(-XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=92)
-XX:+CMSScavengeBeforeRemark
-XX:+CMSParallelInitialMarkEnabled
-XX:+CMSParallelRemarkEnabled
(-XX:+CMSClassUnloadingEnabled)
```

### 5.1 收集器选择

- `-XX:+UseParNewGC`：新生代用 ParNew（并行、复制算法）。它是 CMS 的官方搭档，指定 `-XX:+UseConcMarkSweepGC` 时服务端会自动启用 ParNew。
- `-XX:+UseConcMarkSweepGC`：老年代用 CMS（并发标记清除）。以**缩短停顿**为目标。

**版本提醒**：CMS 在 **JDK 9 被标记为 deprecated，JDK 14 已被移除**。JDK 9+ 默认 G1；大堆低停顿可用 ZGC（JDK 15 转正）。这组参数只适用于 JDK 8 及更早（或 JDK 9~13）。

### 5.2 Full GC 前先做 Minor GC

- `-XX:+ScavengeBeforeFullGC`：在 Full GC **之前先执行一次 Young GC（Scavenge）**，清空年轻代。

  为什么有用：Full GC 会扫描**整个堆**，包括年轻代。如果年轻代里堆满了朝生夕死的对象，Full GC 的工作量会大得多。先做一次 Minor GC 把它们清掉，Full GC 就只需要处理老年代的存活对象，**显著缩短 Full GC 停顿**。该参数默认开启。

- `-XX:+CMSScavengeBeforeRemark`：CMS 的**重新标记（Remark）阶段之前**先做一次 Minor GC。

  Remark 是 STW 阶段，需要处理并发标记期间的引用变化（脏卡），还要扫描年轻代。先清空年轻代能：
  1. 减少 Remark 要扫描的年轻代对象；
  2. 减少跨代引用（老年代 → 年轻代）导致的额外扫描。

  **这是 CMS 调优最有效的开关之一**，原笔记把它放在这个位置是对的。

### 5.3 CMS 启动阈值

```bash
-XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=92
```

- `-XX:CMSInitiatingOccupancyFraction=92`：老年代占用达到 **92%** 时启动 CMS。
- `-XX:+UseCMSInitiatingOccupancyOnly`：**严格只用这个阈值**触发，不启用自适应。

**92 是一个偏激进的取值**。CMS 需要预留空间给并发阶段期间的分配，92% 意味着只有 8% 的缓冲，容易触发 **Concurrent Mode Failure**（CMS 来不及回收，老年代被填满）→ 退化为 Serial Old 的 Full GC，停顿时间从几十毫秒变成几秒。

什么时候 92 是合理的：老年代增长缓慢、分配速率低、堆有充足余量（堆远大于存活集）。什么时候不该用：如果日志里出现过 `concurrent mode failure`，应该**下调**到 70~80。

不使用 `UseCMSInitiatingOccupancyOnly` 时，HotSpot 会**自适应调整**阈值（根据历次回收的效率）。自适应通常更稳，但行为不可预测；两者搭配是生产常见做法（固定值 + 只用固定值）。

### 5.4 碎片整理

```bash
-XX:+UseCMSCompactAtFullCollection
-XX:CMSFullGCsBeforeCompaction=9
```

- `-XX:+UseCMSCompactAtFullCollection`：Full GC 时开启压缩（整理碎片）。CMS 用标记-清除，不移动对象，会留下大量碎片；碎片导致大对象分配失败（promotion failed）。
- `-XX:CMSFullGCsBeforeCompaction=9`：执行 **9 次不压缩的 Full GC 后做 1 次压缩**。压缩不能并发，停顿长；摊薄成本但会周期性出现长停顿毛刺。

取值权衡：

- `0`（每次都压缩）：碎片治理彻底，但每次 Full GC 都慢。
- `9`：压缩成本摊薄，但碎片会积累。
- 关闭 `-XX:-UseCMSCompactAtFullCollection`：Full GC 快，但碎片让大对象分配失败，反而更糟。

### 5.5 并行标记

- `-XX:+CMSParallelInitialMarkEnabled`：初始标记阶段使用多线程。初始标记只标记 GC Roots 直接关联的对象，本身很快，并行收益有限。
- `-XX:+CMSParallelRemarkEnabled`：重新标记阶段使用多线程。Remark 是 CMS 里**最长的 STW 阶段**，并行化收益明显。

### 5.6 类卸载

- `-XX:+CMSClassUnloadingEnabled`：让 CMS 回收永久代/元空间中的**废弃类**。动态类生成多的应用（Spring AOP、CGLIB、MyBatis）需要开启。

  JDK 8 之前的 CMS 默认不卸载类，容易 `PermGen space` OOM。JDK 8+ 元空间在堆外，相关默认行为随版本变化，**以具体版本为准**。

### 5.7 显式 GC 走并发

```bash
-XX:+ExplicitGCInvokesConcurrent
```

`System.gc()` 触发时走**并发 GC**（CMS 下是并发标记清除），停顿远短于 STW Full GC。适用于用 Netty/NIO 堆外内存的框架（它们会显式调 `System.gc()` 来推动 `Cleaner` 回收堆外内存）。

**与 `-XX:+DisableExplicitGC` 互斥**，见 4.3 节。

## 六、OOM 与堆转储

```mermaid
flowchart TD
    A["收到 OOM / 进程被杀"] --> B{"报错文本?"}
    B -->|Java heap space| C["堆满<br/>HeapDumpOnOutOfMemoryError<br/>→ MAT 看 Dominator Tree"]
    B -->|GC overhead limit exceeded| D["GC 占了绝大部分时间却回收不了<br/>本质是堆太小或泄漏"]
    B -->|Metaspace / PermGen space| E["类元数据撑爆<br/>查 ClassLoader 泄漏与类卸载日志"]
    B -->|Direct buffer memory| F["堆外直接内存满<br/>查 MaxDirectMemorySize 与 Cleaner 回收"]
    B -->|requested ... for Chunk::new| G["Code Cache 满<br/>调 ReservedCodeCacheSize，不是 -Xmx"]
    B -->|unable to create new native thread| H["线程栈 / 系统资源耗尽<br/>查线程数 × -Xss 与 ulimit"]
    B -->|无 Java 异常，容器被杀| I["看 dmesg<br/>JVM 未感知 cgroup 限额"]
    C --> J{"Full GC 后老年代是否回落?"}
    J -->|不回落| K["内存泄漏：找 GC Roots 引用链"]
    J -->|回落| L["堆确实太小 / 分配速率过高"]
```

图解说明：

- 不同的 OOM 文本对应**完全不同的内存区域**，调 `-Xmx` 只能治「Java heap space」这一种。
- 判断堆问题是「泄漏」还是「太小」的唯一标准：**Full GC 之后老年代使用率是否回落**。
- 「容器被杀但没有 Java 异常」必须去看 `dmesg`，这类问题在 JVM 参数层面往往无迹可寻。

```bash
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/HeapDumpOnOutOfMemoryError/
```

### 6.1 堆转储（Heap Dump）

- `-XX:+HeapDumpOnOutOfMemoryError`：发生 OOM 时**自动导出堆快照**（hprof 文件）。这是排查内存泄漏最重要的一手资料。
- `-XX:HeapDumpPath`：导出路径。可以是**目录**（文件名自动生成 `java_pid<pid>.hprof`）或**具体文件**。原笔记给的是目录，注意**该目录必须存在且 JVM 进程有写权限**，否则 dump 会失败（只打印警告）。

### 6.2 注意事项

1. **Dump 文件大小 ≈ 堆的已用大小**。`-Xmx10g` 且用了 9g，dump 就是 9 GB 左右。要预留磁盘空间。
2. **Dump 过程会暂停应用**（HotSpot 在安全点做 dump），可能持续数秒到数十秒。生产上要有心理预期。
3. **一次 OOM 只 dump 一次**。多个 OOM 不会覆盖之前的文件。
4. **OOM 后 JVM 仍会退出**，但 dump 之前会先写。

### 6.3 手动 dump

```bash
# 不影响应用继续运行（JDK 8+ jmap 会触发一次 Full GC，注意！用 -no选项可跳过）
jmap -dump:format=b,file=/tmp/heap.hprof <pid>

# 不触发 Full GC 的 dump（推荐生产使用）
jmap -dump:live,format=b,file=/tmp/heap.hprof <pid>   # live 会先做 Full GC
jcmd <pid> GC.heap_dump /tmp/heap.hprof               # JDK 9+

# 导出的文件用 Eclipse MAT / JProfiler / VisualVM 分析
```

`jmap -dump:live` 会**先触发一次 Full GC** 再 dump，得到的是「存活对象」的快照——这更利于定位泄漏（垃圾被清掉了），但会暂停应用。生产上务必先评估。

### 6.4 分析工具

- **Eclipse MAT**：首选。`Dominator Tree` 看谁占内存最多，`Leak Suspects` 自动给泄漏报告，`Path to GC Roots` 看引用链。
- **JProfiler** / **YourKit**：商业，功能更强。
- **VisualVM**：JDK 自带（`jvisualvm`），够用。
- **在线**：JDK 自带 `jhat`（JDK 9 已移除，性能差，不推荐）。

## 七、GC 日志参数

```bash
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
-XX:+PrintGCTimeStamps
-XX:+PrintHeapAtGC
-XX:+PrintTenuringDistribution
-XX:+PrintGCApplicationConcurrentTime
-XX:+PrintGCApplicationStoppedTime
-XX:+UseGCLogFileRotation
-Xloggc:/var/log/gc.log
-XX:NumberOfGCLogFiles=5
-XX:GCLogFileSize=5M
```

### 7.1 基础三件套

- `-XX:+PrintGCDetails`：打印 GC 详情（各区域回收前后大小、耗时、收集器名）。
- `-XX:+PrintGCDateStamps`：绝对日期时间（`2026-01-01T12:00:00.123+0800`），与业务日志对齐。
- `-XX:+PrintGCTimeStamps`：相对 JVM 启动的秒数（`12345.678:`），看间隔趋势。

### 7.2 详细诊断

- `-XX:+PrintHeapAtGC`：每次 GC 前后打印**各区域详细占用**（Eden/From/To/老年代/元空间 的 capacity/used/free）。定位「哪个区域在涨」的第一手资料。
- `-XX:+PrintTenuringDistribution`：每次 Minor GC 打印 **Survivor 各年龄段对象大小**与**实际晋升阈值**。调 `SurvivorRatio` 和 `MaxTenuringThreshold` 的直接依据。

典型输出：

```text
Desired survivor size 41943040 bytes, new threshold 5 (max threshold 5)
- age   1:    1234568 bytes,    1234568 total
- age   2:     234567 bytes,    1469135 total
```

`Desired survivor size` = Survivor 容量 × `TargetSurvivorRatio`（默认 50%）。当累计 total 超过它时，JVM 会**自动下调** `new threshold`，让对象提前晋升。这就是「设了 `MaxTenuringThreshold=5` 但对象 3 岁就晋升了」的原因。

- `-XX:+PrintGCApplicationConcurrentTime`：应用线程**连续运行**的时间。
- `-XX:+PrintGCApplicationStoppedTime`：应用线程**被暂停**的时长与原因。输出形如：

```text
Total time for which application threads were stopped: 0.0135445 seconds, Stopping threads took: 0.0001234 seconds
```

`Stopping threads took` 大说明**安全点进入困难**（某些线程迟迟不响应暂停信号），常见元凶：长循环无 safepoint poll、大数组 `arraycopy`、JNI 长时间不返回、swap 换页。

### 7.3 日志文件与轮转

- `-Xloggc:/var/log/gc.log`：把 GC 日志写入文件（不写则输出到 stdout）。
- `-XX:+UseGCLogFileRotation`：开启**日志轮转**。不开的话日志会一直增长，把磁盘写满。
- `-XX:NumberOfGCLogFiles=5`：保留 5 个文件。
- `-XX:GCLogFileSize=5M`：单个文件 5 MB。

合计最多 5 × 5 MB = 25 MB，日志被轮转覆盖。注意：**轮转会丢失历史**，如果需要长期分析，应配合日志采集（Filebeat/Fluentd）实时收集。

轮转后的文件名形如 `gc.log.0`、`gc.log.1`、...、`gc.log.4.current`。

### 7.4 JDK 9+ 的统一日志

JDK 9 起引入 JEP 158 统一日志，上述参数逐步被 `-Xlog` 取代：

```bash
-Xlog:gc*:file=/var/log/gc.log:time,uptime,level,tags:filecount=5,filesize=5m
```

语法：`-Xlog[:[what][:[output][:[decorators][:output-options]]]]`

```bash
-Xlog:gc                        # 只看 GC 概要
-Xlog:gc*                       # 所有 GC 相关 tag（含 gc+heap、gc+age 等）
-Xlog:gc*,safepoint             # 加安全点
-Xlog:class+load=info           # 类加载
-Xlog:class+unload=info         # 类卸载（排查 Metaspace 泄漏）
-Xlog:gc+age=debug              # 等效 PrintTenuringDistribution
```

**涉及日志参数时务必以具体 JDK 版本为准**；`-XX:+PrintGCDetails` 在 JDK 9+ 会被映射或忽略。

## 八、完整示例：一份 CMS 时代的生产启动脚本

把原笔记所有参数组装起来（示例，数值需按机器规格调整）：

```bash
#!/bin/bash
# 目标：JDK 8、ParNew + CMS、容器 8GB 内存

JAVA_OPTS=""
# ===== 系统属性 =====
JAVA_OPTS="$JAVA_OPTS -Duser.timezone=Asia/Shanghai"
JAVA_OPTS="$JAVA_OPTS -Dclient.encoding.override=UTF-8"
JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=UTF-8"
JAVA_OPTS="$JAVA_OPTS -Djava.security.egd=file:/dev/./urandom"

# ===== 容器感知 =====
JAVA_OPTS="$JAVA_OPTS -XX:+UnlockExperimentalVMOptions"
JAVA_OPTS="$JAVA_OPTS -XX:+UseCGroupMemoryLimitForHeap"
JAVA_OPTS="$JAVA_OPTS -XX:MaxRAMFraction=1"

# ===== 堆 =====
JAVA_OPTS="$JAVA_OPTS -Xms1024m -Xmx1024m -Xmn400m -Xss1M"
JAVA_OPTS="$JAVA_OPTS -XX:MetaspaceSize=256M -XX:MaxMetaspaceSize=256M"
JAVA_OPTS="$JAVA_OPTS -XX:SurvivorRatio=8"
JAVA_OPTS="$JAVA_OPTS -XX:MaxTenuringThreshold=5"
JAVA_OPTS="$JAVA_OPTS -XX:PretenureSizeThreshold=1M"
JAVA_OPTS="$JAVA_OPTS -XX:SoftRefLRUPolicyMSPerMB=0"

# ===== 异常与线程 =====
JAVA_OPTS="$JAVA_OPTS -XX:-OmitStackTraceInFastThrow"
JAVA_OPTS="$JAVA_OPTS -XX:ParallelGCThreads=4"

# ===== 收集器 =====
JAVA_OPTS="$JAVA_OPTS -XX:+UseParNewGC"
JAVA_OPTS="$JAVA_OPTS -XX:+UseConcMarkSweepGC"
JAVA_OPTS="$JAVA_OPTS -XX:+ScavengeBeforeFullGC"
JAVA_OPTS="$JAVA_OPTS -XX:+CMSScavengeBeforeRemark"
JAVA_OPTS="$JAVA_OPTS -XX:+CMSParallelInitialMarkEnabled"
JAVA_OPTS="$JAVA_OPTS -XX:+CMSParallelRemarkEnabled"
JAVA_OPTS="$JAVA_OPTS -XX:+UseCMSInitiatingOccupancyOnly"
JAVA_OPTS="$JAVA_OPTS -XX:CMSInitiatingOccupancyFraction=92"
JAVA_OPTS="$JAVA_OPTS -XX:+UseCMSCompactAtFullCollection"
JAVA_OPTS="$JAVA_OPTS -XX:CMSFullGCsBeforeCompaction=9"
JAVA_OPTS="$JAVA_OPTS -XX:+CMSClassUnloadingEnabled"
JAVA_OPTS="$JAVA_OPTS -XX:+ExplicitGCInvokesConcurrent"

# ===== OOM =====
JAVA_OPTS="$JAVA_OPTS -XX:+HeapDumpOnOutOfMemoryError"
JAVA_OPTS="$JAVA_OPTS -XX:HeapDumpPath=/var/log/HeapDumpOnOutOfMemoryError/"

# ===== GC 日志 =====
JAVA_OPTS="$JAVA_OPTS -XX:+PrintGCDetails"
JAVA_OPTS="$JAVA_OPTS -XX:+PrintGCDateStamps"
JAVA_OPTS="$JAVA_OPTS -XX:+PrintGCTimeStamps"
JAVA_OPTS="$JAVA_OPTS -XX:+PrintHeapAtGC"
JAVA_OPTS="$JAVA_OPTS -XX:+PrintTenuringDistribution"
JAVA_OPTS="$JAVA_OPTS -XX:+PrintGCApplicationConcurrentTime"
JAVA_OPTS="$JAVA_OPTS -XX:+PrintGCApplicationStoppedTime"
JAVA_OPTS="$JAVA_OPTS -XX:+UseGCLogFileRotation"
JAVA_OPTS="$JAVA_OPTS -Xloggc:/var/log/gc.log"
JAVA_OPTS="$JAVA_OPTS -XX:NumberOfGCLogFiles=5"
JAVA_OPTS="$JAVA_OPTS -XX:GCLogFileSize=5M"

exec java $JAVA_OPTS -jar /app/app.jar
```

**验证参数是否生效：**

```bash
# 1. 打印 JVM 实际生效的关键参数
java $JAVA_OPTS -XX:+PrintCommandLineFlags -version

# 2. 检查是否有不识别的参数（会直接启动失败）
java $JAVA_OPTS -version

# 3. 运行中查看
jcmd <pid> VM.flags
jcmd <pid> VM.command_line
jcmd <pid> VM.info
```

`jcmd <pid> VM.flags` 会输出运行时生效的全部 VM 参数，是「参数有没有真的被吃掉」的最可靠验证。

## 九、常见问题与注意事项

1. **参数写在 `-jar` 之后**
   - `-jar app.jar -Xmx2g` 里的 `-Xmx2g` 会成为 `main` 的参数，JVM 完全不生效。必须写在 `-jar` 之前。

2. **`-Xmn` 与 `-XX:NewRatio` 冲突**
   - 同时给时 `-Xmn` 生效，`NewRatio` 被忽略。不要两处都写。

3. **`MaxRAMFraction=1` 在容器里是危险配置**
   - 堆会吃掉全部 cgroup 内存，堆外（元空间、Code Cache、线程栈、直接内存）没有余量 → 容器 OOM Killer。推荐 `MaxRAMPercentage=75.0`。

4. **`ExplicitGCInvokesConcurrent` 与 `DisableExplicitGC` 同时开**
   - 后者直接忽略显式 GC，前者形同虚设。二选一。

5. **`-XX:PretenureSizeThreshold` 对 G1/Parallel 无效**
   - 只对 Serial/ParNew 生效。G1 用 Humongous Region 处理大对象。

6. **CMS 参数在 JDK 14+ 直接报错**
   - `-XX:+UseConcMarkSweepGC` 在 JDK 14 已被移除，指定会 `Unrecognized VM option` 启动失败。JDK 9+ 应评估 G1/ZGC。

7. **`HeapDumpPath` 目录不存在**
   - dump 静默失败，只在日志里警告。部署前确保目录存在且可写。

8. **`PrintGCDetails` 把磁盘写满**
   - `PrintHeapAtGC` + `PrintTenuringDistribution` 输出量大，必须配 `UseGCLogFileRotation`。

9. **老版本 JVM 在容器里读宿主机内存**
   - JDK 8u191 之前没有容器感知。要么显式设 `-Xmx`，要么用 `UseCGroupMemoryLimitForHeap`。升级 JDK 是根本解。

10. **`-Dfile.encoding` 在 JDK 18+ 语义变化**
    - JEP 400 把默认字符集统一为 UTF-8，该参数在 JDK 18+ 用于**覆盖**默认值。跨版本部署时注意行为差异。

11. **`-XX:-OmitStackTraceInFastThrow` 有性能代价**
    - 关闭异常栈省略后，高频抛异常的场景会明显变慢。只在排查问题时开。

12. **参数调优必须以数据为依据**
    - 先开日志跑一个完整业务周期拿到基线，一次只改一个参数，改完再对比。无基线的调优是运气。

13. **不同 JDK 版本参数差异大**
    - 永久代 → 元空间（JDK 8）、CMS 移除（JDK 14）、`-Xlog` 取代 `PrintGC*`（JDK 9）、容器感知（8u191）、默认字符集（JDK 18）。**涉及版本敏感内容时务必以具体版本为准**，并用 `java -XX:+PrintFlagsFinal -version` 核对。

## 十、小结

JVM 参数设置可以按「**环境 → 内存 → 收集器 → 可观测性 → 兜底**」五步来组织：

- **环境（`-D` 与容器）**：`user.timezone` 定时区，`file.encoding`/`client.encoding.override` 定编码（避免容器/Windows 中文乱码），`java.security.egd=file:/dev/./urandom` 避免启动卡在熵池；容器环境下用 `UseContainerSupport` + `MaxRAMPercentage`（老版本用 `UnlockExperimentalVMOptions` + `UseCGroupMemoryLimitForHeap` + `MaxRAMFraction`）让 JVM 感知 cgroup 限制。
- **内存**：`-Xms` = `-Xmx` 避免扩缩容；`-Xmn` 定新生代；`-Xss` 定栈深与线程内存；`MetaspaceSize`（触发阈值）+ `MaxMetaspaceSize`（硬上限，必设）；`SurvivorRatio` 定 Eden/Survivor 比例；`MaxTenuringThreshold` 定晋升年龄；`PretenureSizeThreshold` 让大对象直接进老年代（仅 Serial/ParNew）；`SoftRefLRUPolicyMSPerMB` 控制软引用缓存存活时间。
- **收集器**：ParNew + CMS 组合下，`ScavengeBeforeFullGC`/`CMSScavengeBeforeRemark` 在关键阶段前先清年轻代，`CMSParallelInitialMarkEnabled`/`CMSParallelRemarkEnabled` 缩短 STW，`UseCMSInitiatingOccupancyOnly` + `CMSInitiatingOccupancyFraction` 固定触发阈值，`UseCMSCompactAtFullCollection` + `CMSFullGCsBeforeCompaction` 治理碎片，`CMSClassUnloadingEnabled` 回收类元数据，`ExplicitGCInvokesConcurrent` 让显式 GC 走并发。
- **可观测性**：`PrintGCDetails` + 时间戳看总量，`PrintHeapAtGC` 看区域分布，`PrintTenuringDistribution` 看年龄结构与实际阈值，`PrintGCApplication*` 定位安全点停顿；`-Xloggc` + `UseGCLogFileRotation` 落盘轮转。JDK 9+ 优先用 `-Xlog`。
- **兜底**：`HeapDumpOnOutOfMemoryError` + `HeapDumpPath` 是排查内存泄漏的救命参数，务必在生产开启。

最后强调两条通用原则：**参数一定要写在 `-jar`/主类名之前**；**所有参数名、默认值与可用性都随 JDK 版本变化**，落地前用 `-XX:+PrintFlagsFinal -version` 和 `jcmd <pid> VM.flags` 验证，以具体版本为准。

## 相关笔记

- [class文件中的各组成字段简单说明](class-file-fields.md)
- [gc 参数设置](gc-parameters.md)
- [jvm内存划分](jvm-memory-layout.md)
- [jvm类运行机制](jvm-class-loading.md)
- [jvm虚拟机20-内存区域详解(eden space、survivor space、old gen、code cache和perm gen)](jvm-memory-regions-detail.md)
