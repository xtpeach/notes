---
title: jvisualvm安装Visual GC插件
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# jvisualvm安装Visual GC插件

> **一句话**：Visual GC 的安装只有一条硬规则——**插件更新中心地址必须与 VisualVM 主程序版本严格匹配**；装好之后它负责看各内存分区的趋势，配合 Heap Dump 才能定位泄漏根因。

## 1. 背景：为什么要装 Visual GC

`jvisualvm`（VisualVM）是 JDK 自带／独立发布的可视化监控与故障诊断工具，能同时查看 CPU、内存、线程、类加载、GC、JIT 编译等维度，并支持堆转储（Heap Dump）分析与抽样性能剖析（Profiler）。

但 VisualVM 本体默认只提供「概述（Overview）」「监视（Monitor）」「线程（Threads）」「抽样器（Sampler）」「Profiler」等基础标签页，**GC 细节默认不显示**。要实时看到新生代（Eden、Survivor From/To）、老年代（Old）、元空间（Metaspace／PermGen）的大小与占用变化、GC 次数与耗时曲线，需要安装 **Visual GC** 插件。

Visual GC 的典型用途：

- 判断内存泄漏属于「对象晋升过快」还是「老年代持续增长」；
- 观察一次 GC 前后的各分区变化，验证 `-Xmn`、`-XX:SurvivorRatio`、`-XX:MaxTenuringThreshold` 等参数的调整效果；
- 识别 GC 过于频繁、停顿过长的现场。

```mermaid
flowchart LR
    subgraph V["VisualVM 进程（监控端）"]
        T1[Overview 概述]
        T2[Monitor 监视]
        T3[Threads 线程]
        T4[Sampler / Profiler]
        T5[Visual GC 插件<br/>需要额外安装]
    end
    subgraph J["被监控 JVM（目标进程）"]
        M1[GC 相关 MBean]
        M2[堆分区 Eden / Survivor / Old / Metaspace]
        M3[线程 / 类加载 MBean]
    end
    V -->|本地: 进程发现 + 附着| J
    V -->|远程: JMX 连接| J
    M1 --> T5
    M2 --> T5
    M3 --> T2
    M3 --> T3
```

图解说明：

- VisualVM 本体只提供 Overview／Monitor／Threads／Sampler／Profiler，**GC 细节必须靠 Visual GC 插件补上**，这就是本篇要装它的原因。
- 插件不自己采集数据，它只是把目标 JVM 暴露的 GC 相关 MBean 拉出来画成曲线，所以连接方式不对时标签页会无数据。
- 本地进程靠「进程发现 + 附着」，远程必须走 JMX 且被监控 JVM 要开 JMX 参数——这是「远程看不到 Visual GC」的根本原因。

## 2. VisualVM 与 JDK 版本的关系（安装前必读）

这一点是本篇笔记最容易被忽略、却最影响能否装成功的前提：

- **JDK 8 及更早版本**（Oracle JDK / 一些 OpenJDK 发行版）自带 `jvisualvm`，位于 `JAVA_HOME/bin/jvisualvm`（Windows 为 `jvisualvm.exe`）。
- **JDK 9 及以后**，VisualVM 已从 JDK 中移除，需要**单独下载独立版 VisualVM**（自带启动器与其捆绑运行环境）。
- 独立版 VisualVM 与 JDK 内置版的**插件中心（Update Center）地址不同**。如果按 JDK 8 的地址去给独立版 2.x 装插件，会出现「可用插件列表为空」或「插件版本不兼容」。

因此，安装插件前必须先确认两件事：**VisualVM 的版本号**，以及**与该版本对应的更新中心地址**。**版本对应关系以官方插件中心页面为准**，不要照抄网上的旧地址。

```mermaid
flowchart TD
    A[先确认本机 VisualVM 版本<br/>Help → About] --> B{JDK 8 或更早?}
    B -->|是| C[用 JAVA_HOME/bin/jvisualvm<br/>JDK 自带]
    B -->|否 JDK 9+| D[从 visualvm.github.io<br/>下载独立版 VisualVM]
    C --> E[到 Plugins 页面找<br/>与该版本匹配的 updates.xml 地址]
    D --> E
    E --> F[工具 → 插件 → 设置<br/>把 URL 改成该地址]
    F --> G[重新加载目录]
    G --> H{可用插件列表出来了吗?}
    H -->|空| I[地址/版本不匹配<br/>或网络被代理拦截]
    I --> E
    H -->|有| J[勾选 Visual GC 安装]
```

图解说明：

- 第一步永远是**确认版本**，不是先抄地址：JDK 8 自带版与独立版 2.x 的更新中心地址完全不同。
- 插件会校验依赖版本，跨版本混装会直接报「插件不兼容」，所以「按 JDK 版本找地址」实质是「按 VisualVM 版本找地址」。
- 列表为空是最常见的失败形态，按「地址不匹配 → 网络/代理 → 地址写错（空格、http）」三项逐个排查。

## 3. 步骤一：找到新的更新地址

VisualVM 新访问地址：https://visualvm.github.io/index.html

进入 **Plugins**（插件）页面，找到对应自己 JDK（更准确说是对应自己 VisualVM 版本）的更新地址。

操作建议：

1. 打开上面主页，进入 Plugins 页面，通常会看到若干个按版本划分的更新中心条目，每个条目给出一个形如 `updates.xml` 的地址（地址里包含版本号）。
2. 记下与本机 VisualVM 版本匹配的那个地址。
3. **确认本机版本**：启动 VisualVM，在「帮助（Help）」→「关于（About）」中查看版本号；或者看窗口标题栏。

说明：VisualVM 的插件必须与主程序版本严格匹配（插件会校验依赖版本），跨版本混装通常会报「插件不兼容」或「无法安装」。所以「按 JDK 版本找地址」这种说法，实质上是「按 VisualVM 版本找地址」。

## 4. 步骤二：进入 jvisualvm 的插件管理

启动 VisualVM 后，通过菜单 **「工具」→「插件」**（Tools → Plugins）打开插件管理窗口。

该窗口一般有如下标签页：

| 标签页 | 作用 |
| --- | --- |
| 已安装（Installed） | 查看已装插件，可勾选后更新或卸载 |
| 可用插件（Available Plugins） | 从更新中心拉取的可安装插件列表 |
| 已下载（Downloaded） | 离线方式添加 `.nbm` 插件包 |
| 设置（Settings） | **配置更新中心地址** |
| 更新（Updates） | 已有插件的可用更新 |

在 **「设置」** 中修改 URL 地址为刚才我们在 GitHub 上找到的对应我们 JDK 版本的地址。

具体操作：

1. 切到「设置」标签页。
2. 选中默认的更新中心条目，点「编辑（Edit）」，把「URL」字段替换为上一步记下的地址。
3. 点「确定／保存」，必要时点「立即检查（Check for Newest）」或「重新加载目录」让 VisualVM 重新拉取索引。

**修改成功后，可用插件即可刷新出来**——切到「可用插件」标签页，应该能看到一批带分类的插件（Profile、GUI、Tools、Probes 等），而不是空白或只有一两条。

如果刷新后仍为空，常见原因：

- 地址与 VisualVM 版本不匹配；
- 网络被代理／防火墙拦截，索引拉取失败；
- 填地址时多带了空格或用了 `http://` 而非 `https://`；
- 公司内网需要先配置 HTTP 代理（VisualVM 启动参数可加 `-J-Dhttp.proxyHost=... -J-Dhttp.proxyPort=...`，具体参数以所用版本文档为准）。

## 5. 步骤三：安装 Visual GC 插件

在「可用插件」列表中，勾选 **Visual GC**（分类通常在 Profiler／Tools 之类下，具体位置随版本不同），然后点「安装（Install）」。

安装向导会展示三步：

1. **确认要安装的插件**：列出 Visual GC 及其依赖插件（Visual GC 依赖部分基础插件，通常会自动勾选）。
2. **许可协议**：勾选同意后继续。
3. **下载与校验**：逐个下载 `.nbm` 包并校验签名，进度条走完后提示安装成功。

**注意**：整个过程必须保持 VisualVM 主窗口处于打开状态，**不要在安装过程中关闭程序**，否则可能留下半安装状态的插件目录（表现为启动时报插件加载错误，需要手工删除插件目录里的残留）。

## 6. 步骤四：重启即可看到 Visual GC

**重启即可看到 Visual GC。**

重启后连接一个 Java 进程（左侧 Applications 树中双击本地 JVM，或添加远程 JMX 连接），主界面标签页栏会多出 **Visual GC**。点开后可以看到：

- **Spaces** 面板：Eden、Survivor From/To、Old、Metaspace（或老版本的 PermGen）各自的容量与已用大小，实时变化；
- **Graphs** 面板：各分区大小的曲线图、GC 次数曲线、GC 耗时曲线；
- **GC 活动表格**：各收集器的累计次数与累计耗时（如 Young GC、Full GC、Concurrent GC 的次数与时间）。

读图要点：

- **Eden 呈锯齿状**：对象正常分配 → Young GC 清空，属于健康形态。
- **Survivor 长期被占满且 Old 持续上升**：晋升过快或存在泄漏，需要 dump 分析。
- **Old 曲线只升不降**：说明老年代回收不掉，典型内存泄漏。
- **GC 次数频繁但耗时短**：新生代过小，可适当调大 `-Xmn`。
- **Full GC 频繁且耗时长**：老年代压力过大，需要排查泄漏或调整收集器。

```text
堆分区与 Visual GC 面板的对应关系

  ┌──────────────────────── 堆 (Heap) ────────────────────────┐
  │ 新生代 Young (-Xmn)                老年代 Old              │
  │ ┌──────────┬─────────┬─────────┐  ┌───────────────────┐  │
  │ │  Eden    │ Surv F  │ Surv T  │  │                   │  │
  │ │ (新对象) │  (熬过) │  (熬过) │  │  长期存活 / 大对象 │  │
  │ └──────────┴─────────┴─────────┘  └───────────────────┘  │
  └──────────────────────────────────────────────────────────┘
  ┌──────────── 堆外（本地内存）────────────┐
  │ Metaspace（JDK 8 起取代 PermGen，类元数据）│
  └────────────────────────────────────────┘

  SurvivorRatio=8 时：Eden : Survivor : Survivor = 8 : 1 : 1
```

图解说明：

- Visual GC 的 Spaces 面板就是上面这张图的实时数字版：每个分区的「已用 / 容量」随时间变化。
- 对象在 Eden 出生，熬过 Young GC 就进 Survivor，累计到年龄阈值（或 Survivor 放不下）就晋升 Old。
- Metaspace 在堆外，存放类元数据；它持续增长往往指向动态生成类过多（反射、动态代理、热部署），而不是堆泄漏。

```text
两条曲线读出两种结论

  健康的 Eden（锯齿）
  已用 │      ╱╲    ╱╲    ╱╲    ╱╲
       │     ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲
       │    ╱    ╲╱    ╲╱    ╲╱    ╲
       └────────────────────────────► 时间
        每次 Young GC 把 Eden 清空 → 正常

  泄漏的 Old（只升不降）
  已用 │                    ╱───────  ← Full GC 后也不回落
       │              ╱────╯
       │        ╱────╯
       │   ╱───╯
       └───╯───────────────────────► 时间
        调参无效，必须 Heap Dump 找持有者

  GC 耗时曲线：柱子越密 = 越频繁；柱子越高 = 停顿越长
  「频繁但短」→ 新生代太小；「少但很长」→ 老年代压力或收集器不当
```

图解说明：

- 判断健康与否看**形状**而不是绝对值：锯齿 = 有回收，单调上升 = 回收不掉。
- Eden 锯齿周期极短说明分配速率高或新生代太小；Old 只升不降才是内存泄漏的典型信号。
- Full GC 频繁且耗时长通常意味着老年代压力过大，此时先排查泄漏，再考虑换收集器。

## 7. 典型示例：一次完整的排查流程

```bash
# 1. 确认 JDK 自带 jvisualvm（JDK 8 及更早）
ls $JAVA_HOME/bin/jvisualvm
"$JAVA_HOME/bin/jvisualvm" &

# 2. 启动被观察的 Java 应用（建议开启 GC 日志，便于与 Visual GC 曲线对照）
java -Xms512m -Xmx512m -Xmn256m \
     -XX:SurvivorRatio=8 \
     -Xloggc:gc.log -XX:+PrintGCDetails \
     -jar demo.jar
```

上面两个 GC 日志参数是 JDK 8 时代的写法；JDK 9 及以后应改用统一日志选项（如 `-Xlog:gc*:file=gc.log:time,uptime,level,tags`），**具体语法以所用 JDK 版本为准**。

在 VisualVM 中双击左侧的 `demo.jar` 进程 → 打开 Visual GC 标签页。持续产生对象后观察：

```
Eden:      200M / 256M  (锯齿状波动)
Survivor:  ~10M  /  32M
Old:       180M /  256M (缓慢上升)
Metaspace: 45M
```

若发现 Old 单调上升、Full GC 后也不回落，下一步在「监视（Monitor）」标签页点击 **Heap Dump**，生成堆转储文件，然后用「类（Classes）」视图按实例数或占用大小排序，定位到可疑的集合类（如某个 `static Map` 持续增长）。这个「Visual GC 看趋势 → Heap Dump 定位对象」的组合，是内存泄漏排查的标准套路。

## 8. 常见问题与注意事项

1. **更新中心地址换了**：老教程里常见的 `java.net` 系地址早已失效，VisualVM 迁到 GitHub，**新地址必须从 https://visualvm.github.io/ 查**。这也是本篇笔记「第一步就是找新地址」的原因。
2. **「可用插件」列表为空**：几乎都是地址与版本不匹配，或网络不通。按第 4 节逐项排查。
3. **提示插件不兼容／依赖缺失**：VisualGC 版本与主程序版本必须一致；依赖插件也要一并安装，离线安装时最容易漏依赖。
4. **离线／内网安装**：在可联网机器上从插件中心下载对应版本的 `.nbm` 包（Visual GC 及其依赖），拷贝到目标机，在「工具 → 插件 → 已下载」标签页点「添加插件」，选择文件后安装。
5. **升级 VisualVM 后插件失效**：主程序升级通常需要同步换更新中心地址并重装插件。
6. **远程进程看不到 Visual GC**：远程连接必须走 JMX，且被监控 JVM 需开启 JMX 参数；Visual GC 依赖 JVM 暴露的 GC 相关 MBean，连接方式不对时该标签页可能不可用或无数据。远程监控的参数配置见同目录的《JVM<远程监控>》笔记。
7. **Visual GC 本身有开销**：它会频繁拉取 GC 相关信息，在生产环境长时间开启可能带来额外开销，排查完成后建议断开连接。
8. **JDK 9+ 没有 jvisualvm**：不要在 `JAVA_HOME/bin` 里找，直接下载独立版 VisualVM。
9. **替代方案**：JDK 自带的命令行工具（`jstat -gcutil <pid> 1000`、`jstat -gc <pid>`）可以完成同样的分区与 GC 观测，且无需图形界面；`jconsole` 也能看内存分区。**具体支持的参数以所用 JDK 版本为准**（`jstat` 的选项随版本扩展）。

## 9. Visual GC 面板解读与调参对照

Visual GC 的读图结论最终要落到 JVM 参数上，下面是常见形态与对应思路（具体参数含义与默认值随 JDK 版本和收集器不同而变化，**以实际环境为准**）：

| 观察到的现象 | 可能原因 | 调整方向 |
| --- | --- | --- |
| Eden 锯齿周期极短，Young GC 极其频繁 | 新生代太小，或对象分配速率过高 | 调大 `-Xmn`／`-XX:NewRatio`；先排查是否有高频分配 |
| Survivor 长期接近满，Old 稳步上升 | 对象晋升过快 | 调大 Survivor（调小 `-XX:SurvivorRatio`）、调大 `-XX:MaxTenuringThreshold` |
| Old 只升不降，Full GC 后不回落 | 内存泄漏 | Heap Dump 定位持有者，而非调参 |
| Full GC 次数少但单次停顿很长 | 老年代对象多、收集器不合适 | 评估更换收集器或减小老年代压力 |
| Metaspace 持续增长 | 动态生成类过多（反射、动态代理、频繁热部署） | 排查类加载泄漏，必要时设 `-XX:MaxMetaspaceSize` 上限 |
| Old 占用不高但频繁 Full GC | 元空间／直接内存不足，或显式调用 `System.gc()` | 排查堆外内存、关闭显式 GC（`-XX:+DisableExplicitGC`，慎用） |

需要注意，**参数调优只是手段**，Visual GC 的价值在于快速判断「是内存泄漏还是参数不当」——前者调参无效，必须靠 dump 与代码分析。

```mermaid
flowchart TD
    A[Visual GC / jstat 看趋势] --> B{曲线形状?}
    B -->|锯齿正常| C[无需处理<br/>或微调 -Xmn 等参数]
    B -->|Old 只升不降| D[怀疑内存泄漏]
    B -->|GC 频繁但耗时短| E[新生代偏小<br/>调大 -Xmn / NewRatio]
    B -->|Metaspace 持续增长| F[排查类加载泄漏<br/>必要时设 MaxMetaspaceSize]
    D --> G[Monitor → Heap Dump]
    G --> H[类视图按实例数/占用排序<br/>定位可疑集合类]
    H --> I[修改代码或参数]
    E --> I
    F --> I
    I --> J[再用 Visual GC 验证效果]
    J --> A
```

图解说明：

- 这是一个**闭环**：Visual GC 负责看趋势和验证，Heap Dump 负责定位对象级根因，两者不可互相替代。
- 判断分叉点是「曲线形状」：锯齿说明回收正常，单调上升说明回收不掉——后者的唯一出路是 dump 与代码分析，调参无效。
- 调完参数一定要回到 Visual GC 复测，否则无法确认改动是否真的生效。

## 10. 与其他诊断手段的配合

| 工具 | 优势 | 局限 |
| --- | --- | --- |
| Visual GC（jvisualvm 插件） | 分区与 GC 趋势一目了然，适合调参验证 | 需要图形界面与插件，远程需 JMX |
| `jstat -gcutil` | 命令行、无需插件、可脚本化 | 只有文本输出，无曲线 |
| `jconsole` | JDK 自带，内存分区可直接看 | 功能较基础，剖析能力弱 |
| JFR / JMC | 低开销、可长期录制、含分配与锁事件 | 需要额外学习成本 |
| Heap Dump + MAT | 对象级定位泄漏根因 | 文件大、分析慢，属于离线手段 |

实践中的推荐顺序：**先看 Visual GC／`jstat` 判断趋势 → 确认是泄漏后做 Heap Dump → 用对象级工具定位根因 → 修改代码或参数 → 再用 Visual GC 验证效果**。形成闭环，才算真正用好了这个插件。

## 11. 卸载与回退

插件装错或与主程序冲突时，可以在「工具 → 插件 → 已安装」中勾选对应插件点「卸载」，然后重启 VisualVM。若界面无法打开插件管理，也可以直接删除插件目录下的对应文件（独立版通常在 VisualVM 安装目录下的 `visualvm/<版本>/modules/` 或用户目录下，**具体路径随安装方式与版本而异**）。手工删除属于兜底手段，操作前建议先备份该目录。

## 12. 为什么 VisualVM 不再随 JDK 发行

VisualVM 曾经是 JDK 自带工具（位于 `JAVA_HOME/bin/jvisualvm`），但从 JDK 9 起已从 JDK 发行包中移除，转为独立项目维护。原因是它的演进节奏与 JDK 解耦更合适：VisualVM 需要跟随自身插件生态与 NetBeans 平台升级，而 JDK 的发布周期与兼容性要求会拖慢它。

对使用者的直接影响有两点：

- **JDK 9 及以后没有 `jvisualvm` 可用**，必须从 https://visualvm.github.io/ 下载独立版；
- **旧教程里的插件中心地址失效**，必须按独立版的版本号重新查找更新中心地址——这正是本笔记第一步强调「找到新的更新地址」的根本原因。

如果所在团队不方便安装独立版工具，可以退而使用 JDK 自带的命令行工具：`jstat`（分区与 GC 统计）、`jcmd`（诊断命令，含 `GC.heap_info`、`Thread.print` 等）、`jmap`（堆转储与直方图）。**各命令支持的子命令随 JDK 版本扩展，具体以所用版本为准。**

## 13. 术语速查

| 术语 | 含义 |
| --- | --- |
| VisualVM | 可视化 JVM 监控与诊断工具，JDK 8 及更早自带，JDK 9+ 需单独下载 |
| Plugin Center（Update Center） | 插件索引服务，提供 `updates.xml`，版本必须与主程序匹配 |
| `.nbm` | NetBeans Module，VisualVM 插件的打包格式，离线安装时使用 |
| Visual GC | 展示各内存分区大小与 GC 活动的插件 |
| Eden / Survivor | 新生代的两个部分：Eden 存放新对象，Survivor 存放熬过若干次 Young GC 的对象 |
| Old（老年代） | 存放长期存活或大对象，回收代价高 |
| Metaspace（元空间） | JDK 8 起取代永久代，存放类元数据，默认使用本地内存 |
| Young GC / Full GC | 新生代回收 / 全堆回收，后者停顿通常更长 |
| Heap Dump | 某一时刻堆内存快照，用于对象级泄漏分析 |
| JMX | Java 管理扩展，远程监控的底层通道 |

## 13. 小结

安装 Visual GC 插件的完整链路是：**确认 VisualVM 版本 → 从 https://visualvm.github.io/ 的 Plugins 页面找到匹配版本的更新中心地址 → 打开「工具 → 插件」，在「设置」中把 URL 改为该地址 → 「可用插件」列表刷新后勾选 Visual GC 安装 → 重启 VisualVM，出现 Visual GC 标签页**。

核心原理只有一条：**插件与主程序版本严格对应**，地址错了就什么都装不上。装好之后，Visual GC 用来观察各分区的锯齿／单调趋势，配合 Heap Dump 做对象级定位，是 Java 内存问题排查里性价比最高的组合。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
