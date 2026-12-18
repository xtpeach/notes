---
title: Java<Oracle>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<Oracle>

> **一句话**：Java 起源于 1990 年底的 Green 计划（Oak），1995 年 5 月 23 日以 Java 之名发布并提出「一次编写，到处运行」；2009 年 Oracle 收购 Sun 后 Java 商标归 Oracle，而语言与平台的演进由 JCP 通过 JSR 流程管理。

Java<Oracle>

## 一、Java 是什么

Java 是由Sun Microsystems公司于1995年5月推出的高级程序设计语言。

Java可运行于多个平台，如Windows, Mac OS，及其他多种UNIX版本的系统。

Sun 公司于2009年04月20日，以74亿美元，被Oracle公司收购。

Java语言之父-詹姆斯•高斯林

补充几个基础事实：

- **Java 不只是一门语言**，它由三部分组成：**Java 语言规范（Language Specification）**、**Java 虚拟机（JVM）** 与 **Java 类库 API**。其中 JVM 是「一次编写，到处运行（Write Once, Run Anywhere）」的技术基础——编译器把源码编译成与平台无关的字节码（`.class`），由各平台的 JVM 负责解释/编译执行。
- **Java 商标与规范归属**：Java 商标归 Oracle 所有；语言与平台的演进由 **JCP（Java Community Process）** 通过 JSR（Java Specification Request）流程管理，Oracle 是主导者但并非唯一参与者。
- **OpenJDK**：自 JDK 7 起，Sun/Oracle 逐步开源 JDK，OpenJDK 成为事实上的参考实现；如今主流发行版（Oracle JDK、Eclipse Temurin、Amazon Corretto、Azul Zulu 等）大多基于 OpenJDK 源码。

「一次编写，到处运行」到底是怎么落地的：

```mermaid
flowchart LR
    subgraph SRC["开发期"]
        A["Hello.java<br/>源码"] --> B["javac 编译器<br/>前端检查 + 类型检查"]
        B --> C["Hello.class<br/>字节码，与平台无关"]
    end
    C --> D{"分发 / 拷贝"}
    subgraph RT["运行期（各平台不同）"]
        direction TB
        E1["Windows JVM"] --> F1["类加载器 → 字节码校验器<br/>→ 解释器 + JIT"]
        E2["Linux JVM"] --> F2["类加载器 → 字节码校验器<br/>→ 解释器 + JIT"]
        E3["macOS JVM"] --> F3["类加载器 → 字节码校验器<br/>→ 解释器 + JIT"]
    end
    D --> E1
    D --> E2
    D --> E3
    F1 --> G1["Windows 机器码"]
    F2 --> G2["Linux 机器码"]
    F3 --> G3["macOS 机器码"]
```

图解说明：

- 平台无关的**不是源码也不是机器码，而是中间那层字节码**——`.class` 文件格式由规范固定，任何平台的 JVM 都认。
- 真正「因平台而异」的只有两样：JVM 实现本身，以及它最终生成的机器码；这两样由各平台提供，不需要开发者干预。
- 字节码校验器是安全性的第一道关：它在类被真正执行前检查类型、操作数栈、分支跳转是否合法，这也是 Java 能安全加载「网络上下载来的代码」的原因。

从语言到平台的层次关系：

```text
                 ┌──────────────────────────────┐
                 │   Java 语言规范 JLS           │  ← 语法与语义
                 │  （类、接口、泛型、Lambda…）   │     由 JCP/JSR 维护
                 └──────────────┬───────────────┘
                                │
        ┌───────────────────────┴────────────────────────┐
        │                                                │
┌───────▼────────┐                              ┌────────▼─────────┐
│ Java 类库 API   │                              │ JVM 规范 JVMS     │
│ java.lang       │  ← 标准包名，编译器与运行时都认  │ 字节码指令集        │
│ java.util       │                              │ 类文件格式         │
│ java.io / nio   │                              │ 运行时数据区       │
│ java.sql (JDBC) │                              │ 类加载与执行引擎    │
└─────────────────┘                              └────────┬─────────┘
                                                        │
                                          ┌─────────────▼──────────────┐
                                          │ 具体 JVM 实现（HotSpot 等）  │
                                          │ 解释器 + C1/C2 JIT + GC     │
                                          └────────────────────────────┘

「Java 平台」= 语言规范 + 类库 API + JVM 规范；JVM 只是其中一环。
```

图解说明：

- 三者可以独立演进：语言特性（如 Lambda）需要规范、类库、字节码指令三边同时配合，这也是 JSR 流程存在的原因。
- `java.sql`（JDBC）正是 JDK 1.1 引入的那层**与数据库无关的标准接口**，各数据库厂商提供驱动实现——「一套 API，多种数据库」与「一次编写，到处运行」是同一种思路的两种应用。
- HotSpot 是 JVM 的一个实现，不是 JVM 本身；JRockit、J9、GraalVM 等是另外的实现。

## 二、Java 的标准划分

Java 的版本演进到 Java2，根据不同层面的应用进行了细化，Java 2平台被分为三种版本。

| 版本 | 描述 | 其他 |
| --- | --- | --- |
| J2EE | 企业版，适用于服务器，目前已成为企业运算、电子商务等领域的热门技术 | Enterprise edition |
| J2SE | 标准版，适用于一般计算机，开发PC机上的应用软件 | Standard edition |
| J2ME | 微信版，适用于手持设备，如手机游戏、名片管理等 | Micro edition |

> 注：表中「微信版」应为「微型版」的笔误；另外「J2EE/J2SE/J2ME」这一命名在 JDK 6 起已被 **Java EE / Java SE / Java ME** 取代（见下文历史部分），而 Java EE 规范后来又更名为 **Jakarta EE**（由 Eclipse 基金会接管，命名空间从 `javax.*` 迁到 `jakarta.*`，以具体版本为准）。

三者的定位与今天的对应关系：

| 名称 | 面向场景 | 典型 API / 生态 | 现状 |
| --- | --- | --- | --- |
| Java SE（标准版） | 通用桌面与基础库 | 集合、并发、I/O、NIO、JVM 语言特性 | 所有 Java 项目的基石，JDK 主体 |
| Java EE / Jakarta EE（企业版） | 服务器端企业应用 | Servlet、JSP、JPA、EJB、CDI 等 | 规范由 Eclipse 基金会 Jakarta EE 维护 |
| Java ME（微型版） | 嵌入式/功能机 | CLDC、MIDP 等 | 已被 Android 等移动平台取代，存在感很低 |

三个版本的定位与各自的归属演进：

```mermaid
mindmap
  root((Java 三大版本))
    Java SE 标准版
      面向通用桌面与基础库
      集合 / 并发 / IO / NIO / JVM 特性
      所有 Java 项目的基石
      JDK 主体
    Java EE → Jakarta EE 企业版
      服务器端企业应用
      Servlet / JSP / JPA / EJB / CDI
      2017 年捐赠给 Eclipse 基金会
      命名空间 javax.* → jakarta.*
    Java ME 微型版
      嵌入式与功能机
      CLDC / MIDP
      已被 Android 等移动平台取代
      存在感很低
    命名沿革
      J2SE / J2EE / J2ME（JDK 1.2 ~ 1.5）
      Java SE 6 起去掉 J2 前缀
      Java EE 移交后改名 Jakarta EE
```

图解说明：

- 三个版本**不是三个不同的语言**，而是同一门语言 + 不同的类库集合与运行时环境，核心语法完全一致。
- 「Java EE → Jakarta EE」的更名不只是改标签：包名从 `javax.*` 变成 `jakarta.*`，老项目升级时必须同步改 import，这是迁移中最机械也最容易漏的一步。
- 今天绝大多数服务端开发用的是 **Java SE + 某个应用框架（Spring 等）**，Java EE 规范更多以「Servlet 容器 / Jakarta EE 容器」的形态出现在底层。

## 三、Java 的历史：从 Green 计划到 Java

### 1. 起源：内部项目与 Oak

Java 平台和语言最开始只是SUN公司在1990年12月开始研究的一个内部项目。SUN公司的一个叫做帕特里克·诺顿的工程师被自己开发的C和C语言编译器搞得焦头烂额，因为其中的API极其难用。帕特里克决定改用 NeXT，同时他也获得了研究公司的一个叫做“stealth 计划”的项目的机会。

“Stealth 计划”后来改名为“Green 计划”，JGosling（詹姆斯·高斯林）和麦克·舍林丹也加入了帕特里克的工作小组。他们和其他几个工程师一起在加利福尼亚州门洛帕克市沙丘路的一个小工作室里面研究开发新技术，瞄准下一代智能家电（如微波炉）的程序设计，SUN 公司预料未来将在家用电器领域大显身手。团队最初考虑使用 C 语言，但是很多成员包括SUN的首席科学家比尔·乔伊，发现 C 和可用的API在某些方面存在很大问题。

工作小组使用的是内嵌类型平台，可以用的资源极其有限。很多成员发现 C 太复杂以至很多开发者经常错误使用。他们发现 C 缺少垃圾回收系统，还有可移植的安全性、分布程序设计、和多线程功能。最后，他们想要一种易于移植到各种设备上的平台。

根据可用的资金，比尔·乔伊决定开发一种集 C 语言和 Mesa 语言搭成的新语言，在一份报告上，乔伊把它叫做“未来”，他提议 SUN 公司的工程师应该在 C 的基础上，开发一种面向对象的环境。最初，高斯林试图修改和扩展 C 的功能，他自己称对这种新语言为 C-，但是后来他放弃了。他将要创造出一种全新的语言，被他命名为“Oak”（橡树），以他的办公室外的树而命名。

### 2. 转向：机顶盒与失败

就像很多开发新技术的秘密的工程一样，工作小组没日没夜地工作到了1992年的夏天，他们能够演示新平台的一部分了，包括Green操作系统，Oak的程序设计语言，类库，和其硬件。最初的尝试时面向一种类PDA设备，被命名为Star7，这种设备有鲜艳的图形界面和被称为“Duke”的智能代理来帮助用户。1992年12月3日，这台设备进行了展示。

同年11月，Green 计划被转化成了“FirstPerson 有限公司”，一个SUN公司的全资子公司，团队也被重新安排到了帕洛阿尔托。FirstPerson 团队对建造一种高度互动的设备感兴趣，当时代华纳发布了一个关于电视机盒的征求提议书时（Request for proposal），FirstPerson改变了他们的目标，作为对征求意见书的响应，提出了一个机顶盒平台的提议。但是有线电视业界觉得 FirstPerson 的平台给予用户过多地控制权，因此FirstPerson的投标败给了SGI。与3DO公司的另外一笔关于机顶盒的交易也没有成功，由于他们的平台不能在电视工业产生任何效益，公司再并回SUN公司。

### 3. 转折：万维网与 Java 之名

Java应用1994年6月、7月间，在经历了一场历时三天的头脑风暴的讨论之后，约翰·盖吉、詹姆斯·高斯林、比尔·乔伊、帕特里克·诺顿、韦恩·罗斯因和埃里克·斯库米，团队决定再一次改变努力的目标，这次他们决定将该技术应用于万维网。他们认为随着 Mosaic 浏览器的到来，因特网正在向同样的高度互动的远景演变，而这一远景正是他们在有线电视网中看到的。作为原型，帕特里克·诺顿写了一个小型万维网浏览器，WebRunner，后来改名为 HotJava。同年，Oak 改名为 Java。商标搜索显示 Oak 已被一家显卡制造商注册，因此团队找到了一个新名字。这个名字是在很多成员常去的本地咖啡店中杜撰出来的。名字是不是首字母缩写还不清楚，很大程度上来说不是。虽然有人声称是开发人员名字的组合：James Gosling（詹姆斯·高斯林）Arthur Van Hoff（阿瑟·凡·霍夫）Andy Bechtolsheim（安迪·贝克托克姆），或“Just Another Vague Acronym”（只是另外一个含糊的缩写）。还有一种比较可信的说法是这个名字出于对咖啡的喜爱，所以以Java咖啡来命名。类文件的前四个字节如果用十六进制阅读的话，分别为CA FE BA BE，就会拼出两个单词“CAFF BABE”（咖啡宝贝）。

1994年10月，HotJava和Java平台为公司高层进行演示。1994年，Java 1.0a版本已经可以提供下载，但是 Java 和 HotJava 浏览器的第一次公开发布却是在1995年5月23日 SunWorld 大会上进行的。SUN公司的科学家指导约翰·盖吉宣告 Java 技术。这个发布是与网景公司的执行副总裁马克·安德森的惊人发布一起进行的，宣布网景将在其浏览器中包含对 Java 的支持。1996年1月，SUN 公司成立了 Java 业务集团，专门开发 Java 技术。

> 小贴士：用十六进制查看任意 `.class` 文件的前 4 个字节，都能看到 `CA FE BA BE`（Java 虚拟机的魔数 `0xCAFEBABE`），这是判断一个文件是否为 class 文件的最快方式。

三次「目标转向」串起了整段起源史：

```mermaid
flowchart TD
    A["1990.12 Green 计划启动<br/>目标：智能家电（微波炉）"] --> B["语言：Oak<br/>高斯林主导<br/>弃用 C++，引入 GC / 平台无关"]
    B --> C{"1992 Star7 演示<br/>商业化尝试"}
    C -->|1993 机顶盒投标失败<br/>SGI 与 3DO 都没成| D["FirstPerson 并回 Sun<br/>消费电子路线宣告失败"]
    D --> E{"1994.06 三天头脑风暴"}
    E -->|转向万维网<br/>Mosaic 浏览器带来机会| F["1994 WebRunner → HotJava 浏览器<br/>Oak 更名 Java（Oak 商标已被注册）"]
    F --> G["1995.05.23 SunWorld 大会<br/>Java 1.0 正式发布<br/>网景宣布浏览器内置 Java"]
    G --> H["1996.01 Java 业务集团成立<br/>JDK 1.0 发布"]
    H --> I["2009.04.20<br/>Oracle 以 74 亿美元收购 Sun"]
    I --> J["Java 商标归 Oracle<br/>语言与平台由 JCP/JSR 管理"]
```

图解说明：

- 这段历史的核心是**两次失败换来一次成功**：家电市场没起来、机顶盒订单丢掉，团队才被迫转向正在兴起的万维网。
- Oak 改名 Java 是被迫的——商标检索发现 Oak 已被一家显卡厂商注册；名字来源众说纷纭（咖啡店、成员首字母、Just Another Vague Acronym），**并未有官方定论**。
- 关键判断在于：Java 最初设计的诉求（资源受限设备上的可移植性与安全性）恰好也是浏览器小程序的诉求，所以转型成本很低——这是「失败」没有变成「废弃」的技术原因。

## 四、Java 发展历史事件（详细）

Java ：由于 Sun Microsystems 公司于1995年5月推出的 Java 程序设计语言和 Java 平台的总称。Java 语言是一种可以撰写跨平台应用软件的面向对象的程序设计语言，由当时任职太阳微系统的詹姆斯·高斯林（James Gosling）等人于1990年代初开发，它最初被命名为 Oak。Java 伴随着互联网的迅猛发展而发展，逐渐成为重要的网络编程语言。

Java 从第一个版本诞生到现在已经有十九年的时间了。时间若白驹过隙，转瞬即逝。弹指间19年过去了，我们看到JDK已经发展到了1.8版。在这19年里还诞生了无数和Java相关的产品、技术和标准。现在让我们走入时间隧道，从孕育Java语言的时代开始，回顾一下 Java 的发展轨迹和历史变迁。

1991年4月，由 James Gosling 博士领导的绿色计划（Green Project）开始启动，此计划的目的是开发一种能够在各种消费性电子产品（如机顶盒、冰箱、收音机等）上运行的程序框架。这个计划的产品就是 Java 语言的前身：Oak（橡树）。Oak 当时在消费品市场上并不算成功，但随着1995年互联网潮流的兴起，Oak 迅速找到了最适合自己发展的市场定位并蜕变成为了 Java 语言。

1992年3月，由于 Oak 已被用作另一种已存在的变成语言名称，因此必须选一个新的名字——它就是Java，灵感来源于咖啡。

1993年2月，电视机顶盒，FirstPerson试图从时代华纳获得一个电视机顶盒交互系统的一揽子订单。在那时，由于绿色计划不是很成功，随即失去了时代华纳的订单。于是开发的重心从家庭消费电子产品转到了电视机顶盒相关的平台上。

1995年5月23日，Oak 语言改名为 Java，并且在 SunWorld 大会上正式发布 Java 1.0版本。Java 语言第一次提出了“Write Once, Run Anywhere”的口号。

1996年1月23日，JDK 1.0发布，Java 语言有了第一个正式版本的运行环境。JDK  1.0提供了一个纯解释执行的 Java 虚拟机实现（Sun Classic VM）。JDK 1.0版本的代表技术包括：Java 虚拟机、Applet、AWT 等。

1996年4月，10个最主要的操作系统供应商申明将在其产品中嵌入 Java 技术。同年9月，已有大约8.3万个网页应用了 Java 技术来制作。在1996年5月底，Sun 公司于美国旧金山举行了首届 JavaOne 大会，从此 JavaOne 成为全世界数百万 Java 语言开发者每年一度的技术盛会。

1997年2月19日，Sun公司发布了 JDK 1.1，Java 技术的一些最基础的支撑点（如 JDBC 等）都是在 JDK 1.1 版本中发布的，JDK 1.1版的技术代表有：JAR 文件格式、JDBC、JavaBeans、RMI。Java 语法也有了一定的发展，如内部类（Inner Class）和反射（Reflection）都是在这个时候出现的。

直到1999年4月8日，JDK 1.1一共发布了1.1.0 ~ 1.1.8九个版本。从1.1.4之后，每个 JDK  版本都有一个自己的名字（工程代号），分别为：JDK 1.1.4 - Sparkler（宝石）、JDK 1.1.5 - Pumpkin（南瓜）、JDK 1.1.6 - Abigail（阿比盖尔，女子名）、JDK 1.1.7 - Brutus（布鲁图，古罗马政治家和将军）和 JDK 1.1.8 - Chelsea（切尔西，城市名）。

1998年12月4日，JDK 迎来了一个里程碑式的版本 JDK 1.2，工程代号为 Playground（竞技场），Sun 在这个版本中把 Java 技术体系拆分为3个方向，分别是面向桌面应用开发的 J2SR（Java 2 Platform, Standard Edition）、面向企业级开发的 J2EE（Java 2 Platform, Enterprise Edition）和面向手机等移动终端开发的 J2ME（Java 2 Platform, Micro Edition）。在这个版本中出现的代表性技术非常多，如 EJB、Java Plug-in、Java IDL、Swing 等，并且这个版本中Java虚拟机第一次内置了 JIT（Just In Time）编译器（JDK 1.2中曾并存过3个虚拟机，Classic VM、HotSpot VM 和 Exact VM，其中 Exact VM 只在 Solaris 平台出现过；后面两个虚拟机都是内置JIT编译器的，而之前版本所带的 Classic VM 只能以外挂的形式使用 JIT 编译器）。在语言和 API 级别上，Java 添加了 strictfp 关键字与现在 Java 编码之中极为常用的一系列 Collections 集合类。

> 注：上文中「J2SR」为原文笔误，对应英文已给出的是 Standard Edition，即 **J2SE**。

在1999年3月和7月，分别有 JDK 1.2.1和 JDK 1.2.2两个小版本发布。

1999年4月27日，HotSpot 虚拟机发布，HotSpot 最初由一家名为“Longview Technologies”的小公司开发，因为 HotSpot 的优异表现，这家公司在1997年被 Sun 公司收购了。HotSpot 虚拟机发布时是作为 JDK 1.2的附加程序提供的，后来它成为了JDK 1.3及之后所有版本的 Sun JDK 的默认虚拟机。

2000年5月8日，工程代号为 Kestrel（美洲红隼）的 JDK 1.3发布，JDK 1.3相对于 JDK 1.2的改进主要表现在一些类库上（如数学运算和新的 Timer API等），JNDI 服务从 JDK 1.3开始被作为一项平台级服务提供（以前 JNDI 仅仅是一项扩展），使用 CORBA IIOP 来实现 RMI 的通信协议，等等。这个版本还对 Java 2D做了很多改进，提供了大量新的 Java 2D API，并且新添加了 JavaSound 类库。JDK 1.3有1个修正版本 JDK 1.3.1，工程代号为 Ladybird（瓢虫），于2001年5月17日发布。

自从JDK 1.3开始，Sun 维持了一个习惯：大约每隔两年发布一个 JDK 的主版本，以动物命名，期间发布的各个修正版本则以昆虫作为工程名称。

2002年2月13日，JDK 1.4发布，工程代号为 Merlin（灰背隼）。JDK 1.4是 Java 真正走向成熟的一个版本，Compaq、Fujitsu、SAS、Symbian、IBM 等著名公司都有参与甚至实现自己独立的 JDK 1.4。哪怕是在十多年后的今天，仍然有许多主流应用（Spring、Hibernate、Struts 等）能直接运行在 JDK 1.4之上，或者继续发布能运行在 JDK 1.4上的版本。JDK 1.4同样发布了很多新的技术特性，如正则表达式、异常链、NIO、日志类、XML 解析器和 XSLT 转换器等。

JDK 1.4有两个后续修正版：

2002年9月16日发布的工程代号为Grasshopper（蚱蜢）的JDK 1.4.1

2003年6月26日发布的工程代号为Mantis（螳螂）的JDK 1.4.2。

2002年前后还发生了一件与Java没有直接关系，但事实上对Java的发展进程影响很大的事件，那就是微软公司的.NET Framework发布了。这个无论是技术实现上还是目标用户上都与Java有很多相近之处的技术平台给Java带来了很多讨论、比较和竞争，.NET平台和Java平台之间声势浩大的孰优孰劣的论战到目前为止都在继续。

2004年9月30日，JDK 1.5发布，工程代号Tiger（老虎）。从JDK 1.2以来，Java在语法层面上的变换一直很小，而JDK 1.5在Java语法易用性上做出了非常大的改进。例如，自动装箱、泛型、动态注解、枚举、可变长参数、遍历循环（foreach循环）等语法特性都是在JDK 1.5中加入的。在虚拟机和API层面上，这个版本改进了Java的内存模型（Java Memory Model，JMM）、提供了java.util.concurrent并发包等。另外，JDK 1.5是官方声明可以支持Windows 9x平台的最后一个JDK版本。

2006年12月11日，JDK 1.6发布，工程代号Mustang（野马）。在这个版本中，Sun终结了从JDK 1.2开始已经有8年历史的J2EE、J2SE、J2ME的命名方式，启用Java SE 6、Java EE 6、Java ME 6的命名方式。JDK 1.6的改进包括：提供动态语言支持（通过内置Mozilla Java Rhino引擎实现）、提供编译API和微型HTTP服务器API等。同时，这个版本对Java虚拟机内部做了大量改进，包括锁与同步、垃圾收集、类加载等方面的算法都有相当多的改动。

在2006年11月13日的JavaOne大会上，Sun公司宣布最终会将Java开源，并在随后的一年多时间内，陆续将JDK的各个部分在GPL v2（GNU General Public License v2）协议下公开了源码，并建立了OpenJDK组织对这些源码进行独立管理。除了极少量的产权代码（Encumbered Code，这部分代码大多是Sun本身也无权限进行开源处理的）外，OpenJDK几乎包括了Sun JDK的全部代码，OpenJDK的质量主管曾经表示，在JDK 1.7中，Sun JDK和OpenJDK除了代码文件头的版权注释之外，代码基本上完全一样，所以OpenJDK 7与Sun JDK 1.7本质上就是同一套代码库开发的产品。

JDK 1.6发布以后，由于代码复杂性的增加、JDK开源、开发JavaFX、经济危机及Sun收购案等原因，Sun在JDK发展以外的事情上耗费了很多资源，JDK的更新没有再维持两年发布一个主版本的发展速度。JDK 1.6到目前为止一共发布了37个Update版本，最新的版本为Java SE 6 Update 37，于2012年10月16日发布。

2009年2月19日，工程代号为Dolphin（海豚）的JDK 1.7完成了其第一个里程碑版本。根据JDK 1.7的功能规划，一共设置了10个里程碑。最后一个里程碑版本原计划于2010年9月9日结束，但由于各种原因，JDK 1.7最终无法按计划完成。

从JDK 1.7最开始的功能规划来看，它本应是一个包含许多重要改进的JDK版本，其中的Lambda项目（Lambda表达式、函数式编程）、Jigsaw项目（虚拟机模块化支持）、动态语言支持、GarbageFirst收集器和Coin项目（语言细节进化）等子项目对于Java业界都会产生深远的影响。在JDK 1.7开发期间，Sun公司由于相继在技术竞争和商业竞争中都陷入泥潭，公司的股票市值跌至仅有高峰时期的3%，已无力推动JDK 1.7的研发工作按正常计划进行。为了尽快结束JDK 1.7长期“跳票”的问题，Oracle公司收购Sun公司后不久便宣布将实行“B计划”，大幅裁剪了JDK 1.7预定目标，以便保证JDK 1.7的正式版能够于2011年7月28日准时发布。“B计划”把不能按时完成的Lambda项目、Jigsaw项目和Coin项目的部分改进延迟到JDK 1.8之中。最终，JDK 1.7的主要改进包括：提供新的G1收集器（G1在发布时依然处于Experimental状态，直至2012年4月的Update 4中才正式“转正”）、加强对非Java语言的调用支持（JSR-292，这项特性到目前为止依然没有完全实现定型）、升级类加载架构等。

到目前为止，JDK 1.7已经发布了9个Update版本，最新的Java SE 7 Update 9于2012年10月16日发布。从Java SE 7 Update 4起，Oracle开始支持Mac OS X操作系统，并在Update 6中达到完全支持的程度，同时，在Update 6中还对ARM指令集架构提供了支持。至此，官方提供的JDK可以运行于Windows（不含Windows 9x）、Linux、Solaris和Mac OS平台上，支持ARM、x86、x64和Sparc指令集架构类型。

2009年4月20日，Oracle公司宣布正式以74亿美元的价格收购Sun公司，Java商标从此正式归Oracle所有（Java语言本身并不属于哪间公司所有，它由JCP组织进行管理，尽管JCP主要是由Sun公司或者说Oracle公司所领导的）。由于此前Oracle公司已经收购了另外一家大型的中间件企业BEA公司，在完成对Sun公司的收购之后，Oracle公司分别从BEA和Sun中取得了目前三大商业虚拟机的其中两个：JRockit和HotSpot，Oracle公司宣布在未来1～2年的时间内，将把这两个优秀的虚拟机互相取长补短，最终合二为一。可以预见在不久的将来，Java虚拟机技术将会产生相当巨大的变化。

2011年7月28日，Oracle公司发布Java SE 1.7

2014年3月18日，Oracle公司发表Java SE 1.8

## 五、时间线一览表

最后来看张表格：

| 时间 | 事件 |
| --- | --- |
| 1991年1月 | Sun公司成立了Green项目小组,专攻智能家电的嵌入式控制系统 |
| 1991年2月 | 放弃C++,开发新语言，命名为“Oak” |
| 1991年6月 | JamesGosling开发了Oak的解释器 |
| 1992年1月 | Green完成了Green操作系统、Oak语言、类库等开发 |
| 1992年11月 | Green计划转化成“FirstPerson”，一个Sun公司的全资母公司 |
| 1993年2月 | 获得时代华纳的电视机顶盒交互系统的订单，于是开发的重心从家庭消费电子产品转到了电视盒机顶盒的相关平台上 |
| 1994年6月 | FirstPerson公司倒闭，员工都合并到Sun公司。Liveoak计划启动了，目标是使用Oak语言设计出一个操作系统 |
| 1994年7月 | 第一个Java语言的Web浏览器WebRunner（后来改名为HotJava），Oak更名为Java |
| 1994年10月 | VanHoff编写的Java编译器用于Java语言 |
| 1995年3月 | 在SunWorld大会，Sun公司正式介绍了Java和HotJava |
| 1996年1月 | JDK1.0发布 |
| 1997年2月 | J2SE1.1发布 |
| 1998年12月 | J2SE1.2发布 |
| 1999年6月 | 发布Java的三个版本：J2SE、J2EE、J2ME |
| 2000年5月 | J2SE1.3发布 |
| 2001年9月 | J2EE1.3发布 |
| 2002年2月 | J2SE1.4发布 |
| 2004年9月 | J2SE1.5发布，将J2SE1.5改名JavaSE5.0 |
| 2005年6月 | JavaSE6.0发布,J2EE更名为JavaEE，J2SE更名为JavaSE，J2ME更名为JavaME |
| 2006年12月 | JRE6.0发布 |
| 2006年12月 | JavaSE6发布 |
| 2009年12月 | JavaEE6发布 |
| 2009年4月 | Oracle收购Sun |
| 2011年7月 | JavaSE7发布 |
| 2014年3月 | JavaSE8发布 |

> 注：本表是原笔记整理的版本，其中个别日期（如「2005年6月 JavaSE6.0发布」）与上文正文的「2006年12月11日 JDK 1.6 发布」不一致，属于不同资料来源造成的差异，**以官方发布公告为准**；此外「JavaEE6发布」的年份在多数资料中为 2009 年 12 月，与表中一致。

## 六、Java 语言的特点

Java语言有下面一些特点 :简单、面向对象、分布式、解释执行、鲁棒、安全、体系结构中立、可移植、高性能、多线程以及动态性。

逐项展开：

| 特点 | 含义 | 支撑机制 |
| --- | --- | --- |
| 简单 | 语法接近 C/C++，去掉指针、多重继承、运算符重载等易错特性 | 引用代替指针、接口代替多继承、GC 自动回收 |
| 面向对象 | 一切皆对象（基本类型有包装类） | 类/对象/封装/继承/多态、接口 |
| 分布式 | 天然支持网络编程与远程方法调用 | Socket、HTTP 客户端、RMI、JNDI 等 |
| 解释执行 | 源码先编译为字节码，再由 JVM 解释/编译执行 | 类加载器 + 解释器 + JIT |
| 鲁棒（健壮） | 强类型、编译期检查、异常处理、自动内存管理 | 编译器类型检查、GC、异常机制 |
| 安全 | 字节码校验、沙箱、权限控制 | 类文件校验器、`SecurityManager`（在新版本中已逐步废弃） |
| 体系结构中立 | 字节码与硬件/操作系统无关 | `.class` 文件格式、JVM 规范 |
| 可移植 | 「一次编写，到处运行」 | 平台无关的类型定义（如 `int` 恒为 32 位） |
| 高性能 | JIT 即时编译、逃逸分析、内联等优化 | HotSpot 的 C1/C2 编译器、运行时优化 |
| 多线程 | 语言内置线程与同步原语 | `Thread`、`synchronized`、`java.util.concurrent` |
| 动态性 | 运行时加载/反射/动态代理/字节码生成 | 反射、ClassLoader、`java.lang.invoke` |

这些特点其实分属三条主线，记「为什么会有这个特点」比记名字有用得多：

```mermaid
mindmap
  root((Java 语言特点))
    降低出错率
      简单
        去掉指针 / 多重继承 / 运算符重载
      鲁棒
        强类型 + 编译期检查
        异常机制 + 自动 GC
      安全
        字节码校验 + 沙箱
        SecurityManager 已逐步废弃
    换来可移植
      体系结构中立
        字节码与硬件无关
      可移植
        int 恒为 32 位等平台无关类型
      分布式
        Socket / RMI / JNDI 天然支持网络
    追求运行时能力
      解释执行
        编译成字节码再由 JVM 解释
      高性能
        JIT 即时编译 C1 / C2
        逃逸分析 / 内联
      多线程
        Thread + synchronized
        java.util.concurrent
      动态性
        反射 / ClassLoader / 动态代理
        java.lang.invoke
    语言范式
      面向对象
        类 对象 封装 继承 多态
        基本类型有包装类
```

图解说明：

- 「简单 / 鲁棒 / 安全」本质是同一个诉求——**减少程序员能犯的错**：去掉指针去掉的是悬垂引用，GC 去掉的是内存泄漏，字节码校验去掉的是非法内存访问。
- 「体系结构中立 / 可移植」是「一次编写，到处运行」的两面：前者说的是中间表示（字节码）平台无关，后者说的是语言层面的类型定义平台无关。
- 「解释执行」与「高性能」并不矛盾：早期确实靠解释器起步，但 HotSpot 引入 JIT 后热点代码会被编译成本地机器码，实际性能由 JIT 决定。

## 七、Oracle 之后：现代 Java 的演进（版本敏感）

上面历史写到 Java 8（2014 年 3 月）。此后 Java 的发布节奏与授权方式都发生了重大变化，以下要点**以具体版本的官方说明为准**：

- **发布节奏改为「六个月一次」**：从 2017 年的 Java 9 开始，Java 采用时间驱动的发布模型，每年 3 月、9 月各发布一个特性版本（Java 9、10、11…），并指定 **LTS（Long Term Support，长期支持）** 版本，常被提及的 LTS 包括 **Java 8、Java 11、Java 17、Java 21**（后续 LTS 依次每两年一个，具体以官方路线图为准）。
- **模块化（Jigsaw）**：Java 9 引入模块系统（`module-info.java`、`jlink`），JDK 自身被拆成 `java.base`、`java.sql` 等模块。
- **重要特性里程碑**：
  - Java 8：Lambda 表达式、Stream API、默认方法、新的日期时间 API（`java.time`）；
  - Java 9：模块系统、JShell、接口私有方法；
  - Java 11（LTS）：`var` 已在 Java 10 引入，HTTP Client 标准化、移除部分废弃模块；
  - Java 17（LTS）：密封类（sealed classes）、record、模式匹配（switch 模式匹配的正式化在后续版本）、文本块等；
  - Java 21（LTS）：虚拟线程（Virtual Threads）、记录模式与 switch 模式匹配等。
  以上特性分布**请以对应版本的发行说明为准**。
- **GC 的演进**：G1 成为默认收集器之后，ZGC、Shenandoah 等低延迟收集器逐步成熟；具体默认收集器与可用参数以具体版本为准。
- **授权**：Oracle JDK 的授权条款（BCL、OTN、NFTC 等）多次调整，个人学习与商业生产使用的条件不同；**生产环境务必核对当前官方条款**，或改用 OpenJDK 发行版（Temurin、Corretto、Zulu 等，GPLv2 + Classpath Exception）。
- **Java EE → Jakarta EE**：2017 年 Oracle 将 Java EE 捐赠给 Eclipse 基金会，2019 年 Jakarta EE 8 起使用 `jakarta.*` 命名空间，升级老项目时需注意 `javax.*` → `jakarta.*` 的迁移。

发布模型与版本选型的关系：

```mermaid
flowchart LR
    subgraph OLD["JDK 1.x 时代（1996-2014）"]
        direction TB
        O1["特征版本<br/>间隔 1~2 年<br/>代码量巨大、跳票"] --> O2["JDK 1.7 的 B 计划<br/>裁剪 Lambda / Jigsaw<br/>延期到 1.8"]
    end
    subgraph NEW["时间驱动模型（2017 起）"]
        direction TB
        N1["每 6 个月一个特性版本<br/>3 月 / 9 月"] --> N2{"是否为 LTS?"}
        N2 -->|是| N3["长期支持<br/>常见：8 / 11 / 17 / 21<br/>适合生产环境"]
        N2 -->|否| N4["支持期短<br/>只到下一个版本发布<br/>适合尝鲜 / 验证兼容"]
    end
    O2 -.2017 年 Java 9<br/>切换发布模型.-> N1
    N3 --> X["生产选型首选 LTS"]
    N4 --> Y["升级频繁<br/>需自动化验证"]
```

图解说明：

- 旧模型的问题是「一个版本攒太多特性」，结果就是跳票（Java 7 拖了两年多，最后靠 Oracle 的「B 计划」砍功能才发布）。
- 新模型把**特性迭代**与**长期支持**解耦：任何版本都可能引入新语法，但只有 LTS 版本值得生产环境长期绑定。
- 这也解释了「为什么很多项目还停在 Java 8」：它既是最后一个 `1.x` 命名的主流 LTS，又是大量框架长期支持的最低版本。

## 八、典型示例：安装与验证

```bash
# Linux / macOS：解压安装包后配置环境变量
tar -xzf jdk-17_linux-x64_bin.tar.gz -C /opt
export JAVA_HOME=/opt/jdk-17
export PATH=$PATH:$JAVA_HOME/bin

# 验证
java -version      # 运行 java 程序所需
javac -version     # 编译所需（JRE 中没有 javac，JDK 才有）
```

输出示例（版本号以实际安装为准）：

```text
openjdk version "17.0.x" 202x-xx-xx
OpenJDK Runtime Environment (build 17.0.x+xx)
OpenJDK 64-Bit Server VM (build 17.0.x+xx, mixed mode, sharing)
```

理解三个概念：

- **JVM（Java Virtual Machine）**：执行字节码的虚拟机，是 JRE 的核心；
- **JRE（Java Runtime Environment）** = JVM + 核心类库，**只能运行** Java 程序；
- **JDK（Java Development Kit）** = JRE + 编译器（`javac`）与开发工具（`jar`、`javadoc`、`jcmd`、`jstack` 等）。

三者的包含关系（判断「某个命令属于哪一层」的依据）：

```text
┌───────────────────────────────────────────────────────────┐
│ JDK（开发工具包）                                          │
│  bin/javac  bin/jar  bin/javadoc  bin/jcmd  bin/jstack     │
│  bin/javap  bin/jmap  bin/jstat  bin/jshell …              │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ JRE（运行环境）                                      │  │
│  │  bin/java   bin/keytool                              │  │
│  │                                                     │  │
│  │  ┌───────────────────────────────────────────────┐  │  │
│  │  │ 核心类库 rt / java.base 等模块                   │  │  │
│  │  │ java.lang  java.util  java.io  java.sql …      │  │  │
│  │  │                                               │  │  │
│  │  │  ┌─────────────────────────────────────────┐  │  │  │
│  │  │  │ JVM（虚拟机）                            │  │  │  │
│  │  │  │ 类加载器 + 字节码校验 + 解释器 + JIT + GC  │  │  │  │
│  │  │  └─────────────────────────────────────────┘  │  │  │
│  │  └───────────────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘

判断方法：能编译（javac 在）就是 JDK；只能跑（只有 java）就是 JRE。
现代发行版通常不再单独分发 JRE，需要什么就直接装完整 JDK。
```

图解说明：

- 嵌套关系是「JDK ⊃ JRE ⊃ JVM」；区分它们的现实意义在于**服务器要不要装编译器**：只跑程序不需要 `javac`，但现在很多镜像为了省事直接装 JDK。
- JVM 不包含任何类库——`java.lang.String` 这些属于 JRE 层，所以「只装 JVM」跑不了任何程序。
- 排查内存与线程问题的工具（`jcmd`、`jstack`、`jmap`）都在 JDK 层，生产容器如果是精简 JRE 镜像，需要额外安装或用 `jattach`/Arthas 之类的外部工具。

class 文件的开头长什么样（判断「是不是 class 文件」的最快方法）：

```text
用十六进制打开任意 .class 文件的前 16 字节：

  偏移   00 01 02 03 04 05 06 07   08 09 0A 0B 0C 0D 0E 0F
  0000   CA FE BA BE 00 00 00 3D   00 1B 0A 00 06 00 0F 09
         └────┬────┘ └───┬───┘ └───┬───┘ └───┬───┘
          魔数 0xCAFEBABE │         │         │
          （"CAFE BABE"） │         │         └─ 常量池表项…
                          │         └─ 常量池条目数量
                          └─ 次版本号 00 00 / 主版本号 00 3D

  主版本号对照（数字越大要求的 JVM 越新）：
    45 = JDK 1.0.2 / 1.1     46 = 1.2        47 = 1.3      48 = 1.4
    49 = 5                    50 = 6          51 = 7        52 = 8
    53 = 9                    54 = 10         55 = 11       56 = 12
    57 = 13                   58 = 14         59 = 15       60 = 16
    61 = 17                   62 = 18         63 = 19       64 = 20
    65 = 21                   （后续版本依次 +1，具体以官方说明为准）

  用 javap -v Hello.class 可以直接看到 major version 字段。
  报 "Unsupported class file major version" 就是这里对不上。
```

图解说明：

- 前 4 个字节 `CA FE BA BE` 是固定魔数，文件管理器、类加载器都靠它快速识别文件类型，不依赖扩展名。
- 「主版本号」是升级 JDK 后最常踩的坑：**高版本 javac 编出的 class 不能在低版本 JVM 上跑**，跨环境交付时用 `--release` 指定目标版本。
- `javap -v` 是排查这类问题最直接的工具，它会把 major/minor version、常量池、字节码指令全部列出来。

一个最小的「一次编写，到处运行」示例：

```java
// Hello.java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

```bash
javac Hello.java     # 编译：生成 Hello.class（字节码）
java Hello           # 运行：由 JVM 解释/编译执行
# 输出：Hello, Java!
```

说明：`javac` 产生的是与平台无关的 `.class` 文件，把它拷到任何装有对应 JRE/JDK 的平台（Windows、macOS、Linux）都能直接 `java Hello` 运行，这就是「Write Once, Run Anywhere」的落地形态。

## 九、常见问题与注意事项

1. **JDK 与 JRE 分不清**：开发机必须装 JDK（`javac` 只在 JDK 里）；服务器只跑程序时 JRE 足够，但现代 JDK 发行版通常直接提供完整 JDK。
2. **多版本共存**：用 `JAVA_HOME` 切换，不要只改 `PATH`；可用 `update-alternatives`（Debian 系）或手动改软链接。
3. **`java -version` 与 `javac -version` 不一致**：说明 `PATH` 里混了多个 JDK，检查 `which java`、`which javac`。
4. **升级到新版本后编译失败**：常见原因是模块化后 `javax.*` 缺失、`Unsafe`/`SecurityManager` 等内部 API 受限、旧字节码版本不被接受（可用 `--release` 指定目标版本，具体参数以版本为准）。
5. **`javax` 与 `jakarta`**：Spring Boot 2.x 之前用 `javax`，Spring Boot 3.x / Jakarta EE 9+ 用 `jakarta`，迁移时不要混用。
6. **授权风险**：生产环境使用 Oracle JDK 前必须确认当前条款；需要长期免费方案优先选 OpenJDK 发行版。
7. **历史时间点存在出入**：不同资料对 JDK 6 发布年份、JavaEE 6 发布时间等记载不一，**以官方公告为准**。
8. **不要把「Java 版本」与「Servlet/Jakarta EE 版本」混为一谈**：前者是语言平台，后者是规范；JDK 17 上跑 Jakarta EE 9 应用是常见组合。

## 十、小结

Java 起源于 1990 年底 Sun 的内部项目（Green 计划），最初为智能家电设计，语言前身是 **Oak**；因机顶盒等商业化尝试失败，1994 年团队转向万维网，Oak 更名 **Java**，1995 年 5 月 23 日在 SunWorld 大会正式发布 Java 1.0，并提出 **Write Once, Run Anywhere**。1996 年 JDK 1.0、1997 年 JDK 1.1（JAR/JDBC/JavaBeans/RMI）、1998 年 JDK 1.2（J2SE/J2EE/J2ME 拆分、内置 JIT）、2000 年 JDK 1.3、2002 年 JDK 1.4（NIO、正则、日志）、2004 年 JDK 1.5（泛型、注解、枚举、并发包）、2006 年 JDK 1.6（改名 Java SE 6，并启动 OpenJDK 开源）、2011 年 JDK 1.7（G1、「B 计划」裁剪）、2014 年 JDK 1.8（Lambda、Stream）——这条主线构成了 Java 的技术积累。**2009 年 4 月 20 日 Oracle 以 74 亿美元收购 Sun**，Java 商标归 Oracle，语言与平台则由 JCP 通过 JSR 流程管理。此后 Java 转为六个月一次的发布节奏，并以 LTS 版本（8、11、17、21 等）作为长期支持节点，模块化、Lambda、record、虚拟线程等特性持续演进。理解这段历史，能帮我们解释今天 Java 的很多「怪现象」：为什么有 `javax` 与 `jakarta` 两套命名空间、为什么存在永久代与元空间的差异、为什么 Oracle JDK 的授权条款会反复调整。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
