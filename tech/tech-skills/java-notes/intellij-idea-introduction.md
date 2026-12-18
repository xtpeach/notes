---
title: IntelliJ IDEA<简介>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# IntelliJ IDEA<简介>

> **一句话**：IDEA 的核心竞争力是基于索引的全局代码理解，把补全、跳转、重构、调试、构建与版本控制整合进同一个窗口；所有操作都能用双击 `Shift` 搜到。

IntelliJ IDEA<简介>

IDEA全称IntelliJ IDEA

## 一、IDEA 是什么

是java语言开发的集成环境，IntelliJ在业界被公认为最好的java开发工具之一，尤其在智能代码助手，代码自动提示、重构、J2EE支持、Ant、JUnit、CSV整合、代码审查、创新的GUI设计等方面的功能可以说是超常的。IDEA是JetBrains公司的产品，这家公司总部位于捷克共和国的首都布拉格，开发人员以严谨著称的东欧程序员为主。

需要拆开两个概念：

IntelliJ Platform 与 JetBrains 全家桶的关系：

```mermaid
flowchart TD
    P["IntelliJ Platform<br/>可扩展 IDE 平台<br/>索引 / 补全 / 重构 / 调试 / VCS / 插件体系"]
    P --> IDEA["IntelliJ IDEA<br/>Java / Kotlin / 企业级"]
    P --> AS["Android Studio"]
    P --> PY["PyCharm"]
    P --> WS["WebStorm"]
    P --> GO["GoLand"]
    P --> CL["CLion"]
    P --> RD["Rider"]
    IDEA --> CE["Community 社区版<br/>免费开源 Apache 2.0"]
    IDEA --> UE["Ultimate 旗舰版<br/>商业授权"]
    P -.共享.-> S["一致的快捷键体系<br/>一致的索引与调试框架<br/>一致的插件市场"]
```

图解说明：

- IDEA 只是 IntelliJ Platform 上的一个产品，平台层共享索引、调试、版本控制与插件机制。
- 因此**学会一个基本等于学会一串**：从 IDEA 迁到 PyCharm/WebStorm 时，快捷键与操作心智几乎不用重学。
- Community 与 Ultimate 的差别不是「功能强弱」而是「支持的技术栈」：框架支持、数据库工具、Profiler、应用服务器部署集中在 Ultimate。
- 插件体系也是平台级的，所以「某个插件在哪个 IDE 可用」取决于该插件依赖的平台能力。



- **IntelliJ IDEA**：JetBrains 出品的 Java 集成开发环境，是一款具体产品；
- **IntelliJ Platform**：IDEA 背后的可扩展平台，Android Studio、PyCharm、WebStorm、GoLand、CLion 等产品都是在它之上构建的。因此 IDEA 的插件体系、快捷键、索引机制、调试框架在 JetBrains 全家桶里高度一致，学会一个基本等于学会一串。

## 二、JetBrains 对自己的定位

IntelliJ IDEA 在 2015 年 06 月官网主页是这样介绍自己的

> Excel at enterprise, mobile and web development with Java, Scala and Groovy, with all the latest modern technologies and frameworks available out of the box.

简明翻译：IntelliJ IDEA 主要用于支持 Java、Scala、Groovy 等语言的开发工具，同时具备支持目前主流的技术和框架，擅长于企业应用、移动应用和 Web 应用的开发。

IntelliJ IDEA 对自己的定义是很清晰的，对于新人来讲可能还不太理解，可能还会有误会，认为它博而不精，但是对于老用户来讲应该是非常认可上面这句话的。通过下面功能表格，新人对于 IntelliJ IDEA 所具备的功能会有一个新的认识。

如果用一句话来形容 IntelliJ IDEA，我会说：IntelliJ IDEA 是目前所有 IDE 中最具备沉浸式的 IDE，没有之一。

所谓「沉浸式」，指的是：**几乎所有日常操作都能不离开编辑器完成**——从补全、跳转、重构、运行、调试、测试、版本控制到数据库查询、终端命令，都有对应的快捷键和内嵌工具窗口，而不是频繁切出去开一堆外部程序。

## 三、集成开发环境（IDE, Integrated Development Environment）

集成开发环境（IDE, Integrated Development Environment）是把「编辑器 + 编译器 + 调试器 + 构建工具 + 版本控制 + 其他辅助工具」打包在一个软件里的开发工具。与之相对的是「编辑器 + 命令行」的工作方式（如 Vim/VS Code + javac + 终端）。

IDEA 的 IDE 属性体现在它自带：

- **代码理解**：静态分析 + 索引，能跨文件理解符号引用，支撑补全、跳转、查找用法、重构；
- **构建集成**：内置 Maven / Gradle 支持（也支持 Ant），可以在 IDE 里直接跑构建、跑测试；
- **运行与调试**：断点、条件断点、表达式求值、远程调试、线程/内存视图；
- **版本控制**：Git / SVN / Mercurial 等（具体以版本为准），内置 diff、merge、blame；
- **终端与数据库**：内置 Terminal、Database 工具窗口（Ultimate）；
- **插件生态**：通过插件市场扩展语言与框架支持。

两种工作方式的差别，本质是「工具之间要不要人来做胶水」：

```text
  「编辑器 + 命令行」方式                     「IDE」方式
  ┌────────┐  ┌────────┐  ┌────────┐      ┌──────────────────────────────┐
  │ 编辑器 │  │ javac  │  │ 调试器 │      │        IDEA 一个窗口          │
  │ 写代码 │  │ 编译   │  │ gdb    │      │  写代码 → 编译 → 运行 → 调试  │
  └────────┘  └────────┘  └────────┘      │  → 跑测试 → Git 提交          │
      │           │           │           │  → 数据库查询 → 终端命令      │
      ▼           ▼           ▼           └──────────────────────────────┘
   手动切窗口  手动敲命令  手动对路径              │
   报错要自己翻日志                              ▼
                                          统一索引 + 统一上下文
   优势：轻、启动快、内存小                优势：跨文件理解、跳转与重构安全
   劣势：跨文件理解靠人脑                  劣势：吃内存、启动慢、首次要建索引
```

图解说明：

- 「编辑器 + 命令行」把工具拼接的工作交给人，IDE 把这层胶水做掉了，代价是资源占用。
- IDE 的核心增益来自**索引**：只有把全工程符号关系建好，`Ctrl+B` 跳转与 `Shift+F6` 重命名才安全。
- 轻量编辑器适合「临时看代码」与「脚本类工作」，IDE 适合「长期维护一个大型工程」。
- 这不是替代关系：多数人两者都用，同一份代码在 IDEA 里写、在终端里跑构建脚本。

## 四、两个发行版本：Community 与 Ultimate

这是新手最常问的问题。IDEA 提供两个版本（以具体版本的官方对比表为准）：

| 维度 | Community（社区版） | Ultimate（旗舰版） |
| --- | --- | --- |
| 授权 | 免费、开源（Apache 2.0） | 商业授权（订阅制；学生/教师/开源项目可申请免费许可） |
| Java / Kotlin / Groovy 基础开发 | 支持 | 支持 |
| Maven / Gradle / Ant | 支持 | 支持 |
| Git / SVN 等 VCS | 支持 | 支持 |
| 调试、单元测试（JUnit、TestNG） | 支持 | 支持 |
| Java EE / Jakarta EE、Spring、JPA/Hibernate | 不支持（需靠插件，且多数插件同样要求 Ultimate） | 支持 |
| JavaScript / TypeScript / 前端框架 | 有限 | 支持 |
| 数据库工具、SQL 编辑、DataGrip 能力 | 无 | 支持 |
| Profiler、性能分析工具 | 无 | 支持 |
| 应用服务器（Tomcat、JBoss 等）部署 | 无 | 支持 |
| 远程开发 / 协作（Code With Me） | 部分能力 | 更完整 |

选型建议：

- 个人学习、算法练习、纯 Java SE / Kotlin / Gradle 项目 → **Community 足够**；
- 企业级 Java EE、Spring 全家桶、微服务、需要数据库工具和性能分析 → **Ultimate**；
- 在校学生可凭教育邮箱申请 JetBrains 教育授权（All Products Pack），合法使用 Ultimate。

选版本时可以按「项目用到什么能力」来倒推：

```mermaid
flowchart TD
    A[要装 IDEA] --> B{项目技术栈?}
    B -->|纯 Java SE / Kotlin / 算法练习| C[Community 足够]
    B -->|Maven / Gradle + Git + JUnit| C
    B -->|Spring / Java EE / Jakarta EE / JPA| D[Ultimate]
    B -->|需要内置数据库工具与 SQL| D
    B -->|需要 Profiler / 性能分析| D
    B -->|要在 IDE 里部署 Tomcat / JBoss| D
    B -->|前端 JS/TS + 框架深度支持| D
    C --> C1["免费开源 Apache 2.0<br/>无框架与数据库能力"]
    D --> D1["商业订阅；学生/教师/开源项目<br/>可申请免费授权"]
    C1 --> E{以后要用 Spring?}
    E -->|是| E1["升级到 Ultimate<br/>（别指望插件补齐框架支持）"]
    E -->|否| E2[继续用 Community]
```

图解说明：

- 判断标准是**能力**而不是价格：只要碰 Spring、数据库工具、Profiler 或应用服务器部署，就该用 Ultimate。
- Community 的框架缺口靠插件基本补不上（多数相关插件本身也要求 Ultimate），不要在这上面浪费时间。
- 在校学生可凭教育邮箱申请 All Products Pack，合法使用 Ultimate。
- 版本差异随时间变化，**以具体版本的官方对比表为准**。

## 五、界面与核心概念

### 1. 工程结构

IDEA 的项目模型是「Project → Module」两层结构：

```text
my-project/               # Project（工程根目录）
├── .idea/                # IDEA 的工程配置目录（XML 格式，不建议手工改）
├── out/ 或 build/        # 编译输出（build/ 多由 Maven/Gradle 管理）
├── src/main/java/        # 源码
├── src/main/resources/   # 资源
├── src/test/java/        # 测试源码
├── pom.xml 或 build.gradle
└── my-module/            # Module（模块，子工程）
```

要点：

- **`Project` 是 IDEA 的组织单位，一个窗口一个 Project**；一个 Project 可以包含多个 Module；
- 对 Maven/Gradle 项目，IDEA 会自动把构建文件映射成 Module，并尽量「跟随构建工具」而不是自己另起一套配置；
- `.idea/` 与 `*.iml` 属于 IDE 元数据，团队协作时一般**提交** `.idea/` 中的部分配置（如代码风格、运行配置）而忽略 `workspace.xml`（个人级状态），常用 `.gitignore` 处理；具体取舍以团队约定为准；
- **SDK 与语言级别**在 `Project Structure → Project` 中设置；模块可在 `Modules` 中单独设置 JDK 与编译级别。

把工程结构、构建工具映射与版本库策略叠在一起看：

```text
  my-project/                     ← Project（一个窗口一个 Project）
  ├── .idea/                      ← IDE 元数据（XML）
  │   ├── modules.xml               模块清单
  │   ├── misc.xml                  SDK 与语言级别
  │   ├── codeStyles/               代码风格（团队共享，常提交）
  │   ├── runConfigurations/        运行配置（团队共享，常提交）
  │   └── workspace.xml             个人状态（local history、窗口布局）→ 一般忽略
  ├── my-module.iml                ← 模块元数据（常被忽略）
  ├── pom.xml                      ← 构建工具是唯一事实来源
  └── my-module/                   ← Module（对应 Maven 子工程）
      ├── pom.xml
      └── src/
          ├── main/java/             源码根（Source Root）
          ├── main/resources/        资源根（Resource Root）
          ├── test/java/             测试源码根（Test Source Root）
          └── test/resources/

  三层概念的对应关系：
     IDEA 概念        构建工具概念            作用
     ─────────────────────────────────────────────────────
     Project     ↔   工程根目录 / 聚合 POM    一个窗口
     Module      ↔   Maven module / Gradle subproject  编译与依赖单元
     SDK         ↔   JDK                     编译与运行用的工具包
     Language Level ↔ maven-compiler release  允许的语法级别

  索引范围：只索引 Source Root；target/ build/ node_modules 应标记 Excluded
```

图解说明：

- `Project` 是窗口单位，`Module` 是编译与依赖单位；一个 Project 可以包含多个 Module。
- 对 Maven/Gradle 项目，IDEA 尽量「跟随构建工具」：模块结构、依赖、输出目录都从构建文件推导，不要手工往 Libraries 里塞 jar。
- `.idea/` 里的文件要区别对待：代码风格与运行配置适合团队共享提交，`workspace.xml` 与 `*.iml` 属于个人状态，一般加进 `.gitignore`。
- 只有 Source Root 会被索引，把 `target/`、`build/` 标记为 Excluded 能明显缩短索引时间。

### 2. 关键工具窗口

| 窗口 | 作用 |
| --- | --- |
| Project（`Alt+1`） | 工程目录树 |
| Structure（`Alt+7`） | 当前文件结构（方法/字段列表） |
| Version Control | Git/SVN 操作面板 |
| Run / Debug | 运行与调试输出 |
| Terminal | 内置命令行 |
| Maven / Gradle | 构建工具面板 |
| Database（Ultimate） | 数据库连接与 SQL 执行 |

界面布局与「焦点在哪」决定了操作效率：

```text
 ┌──────────────────────────────────────────────────────────────────────┐
 │ 菜单栏  File  Edit  View  Navigate  Code  Refactor  Build  Run  VCS   │
 ├──────────────┬───────────────────────────────────────┬───────────────┤
 │ Project      │                                       │ Maven/Gradle  │
 │ (Alt+1)      │            编辑器区域                  │ Database      │
 │              │                                       │ Structure     │
 │  my-project  │   1  public class Demo {              │  (Alt+7)      │
 │   ├─ src     │   2      public static void main(     │               │
 │   │  └─ main │   3          String[] args) {         │               │
 │   └─ pom.xml │   4          // 光标在这里             │               │
 │              │   5      }                            │               │
 │              │   6  }                                │               │
 ├──────────────┴───────────────────────────────────────┴───────────────┤
 │ Run / Debug 输出   |   Terminal   |   Version Control (Alt+9)         │
 │ [INFO] BUILD SUCCESS                                                  │
 └──────────────────────────────────────────────────────────────────────┘
   状态栏：右下角显示 Indexing / Scanning 进度

 焦点流转（靠 Esc 收口）：
     工具窗口 / 弹窗 ──Esc──► 回到编辑器（不关窗口）
     工具窗口 / 弹窗 ──Shift+Esc──► 回到编辑器（顺手关掉窗口）
     双击 Shift ──► Search Everywhere（任何时候都能用它找动作）
```

图解说明：

- 工具窗口围绕编辑器排布：左侧是工程树，右侧是构建与结构，底部是运行/终端/版本控制。
- `Esc` 与 `Shift+Esc` 是保持界面干净的利器：前者只把焦点拉回编辑器，后者还会关掉工具窗口。
- 右下角状态栏的 Indexing / Scanning 进度是判断「卡顿是索引还是真有性能问题」的第一依据。
- 窗口布局属于个人状态（存在 `workspace.xml`），所以团队协作时通常把它排除在版本库之外。

### 3. 核心机制：索引

IDEA 首次打开项目会做 **Indexing**（索引）。索引是它「快」的根本原因：类名、方法名、符号引用都被建好索引，所以 `Ctrl+N`、`Ctrl+Shift+Alt+N`、`Ctrl+B` 才能做到毫秒级跳转。

- 索引期间 CPU 占用高是正常现象，**不要强制关闭**；
- 可以在 `Settings → Directories` 把构建产物目录（`target/`、`build/`）标记为 `Excluded`，减少索引量；
- 索引损坏时可执行 `File → Invalidate Caches / Restart` 重建。

索引是「快」的来源，也是「卡」的来源：

```mermaid
flowchart TD
    A[打开或导入项目] --> B[扫描目录结构<br/>识别 Source Root / Excluded]
    B --> C[解析构建文件<br/>pom.xml / build.gradle]
    C --> D[拉取依赖到本地仓库<br/>写入工程类路径]
    D --> E[建立符号索引<br/>类 / 方法 / 字段 / 引用关系]
    E --> F{索引完成?}
    F -->|否| F1["右下角 Indexing 中<br/>CPU 高属正常，不要强关"]
    F -->|是| G["毫秒级跳转可用<br/>Ctrl+N / Ctrl+B / Ctrl+Shift+Alt+N"]
    F1 --> F
    G --> H{索引损坏或行为异常?}
    H -->|是| H1["File → Invalidate Caches / Restart<br/>重建索引"]
    H -->|否| I[日常增删改<br/>增量更新索引]
    B -.优化.-> J["把 target/ build/ node_modules<br/>标记 Excluded，减少索引量"]
    J --> E
```

图解说明：

- 索引是**一次性重投入、长期受益**的机制：建得慢，但建好之后所有跳转与补全都是毫秒级。
- 索引期间 CPU 高是正常现象，强制关闭往往会导致索引损坏，反而更慢。
- 最有效的优化不是加内存，而是**减少索引范围**：排除构建产物与依赖目录。
- 索引异常（跳转错乱、补全消失）时的标准动作是 `Invalidate Caches / Restart`，而不是重装 IDE。

## 六、常用工作流

### 1. 新建与运行

```text
New Project → 选择 JDK（SDK）→ 选择构建工具（Maven/Gradle）→ 生成工程
```

运行方式：

- 点击方法/类左侧的绿色三角，或 `Shift+F10`（Run）、`Shift+F9`（Debug）；
- 可编辑 Run Configuration（运行配置），设置 VM 参数、程序参数、工作目录、环境变量；
- Spring Boot 项目直接运行 `main` 方法即可，IDEA 会识别启动类并提供 profile、端口等面板（Ultimate 体验更完整）。

### 2. 调试

```text
在行号处点击打断点 → Shift+F9 启动 Debug →
F8 (Step Over) / F7 (Step Into) / Shift+F7 (Smart Step Into) / F8 或 F9 继续
```

进阶能力：条件断点、表达式求值（Evaluate Expression）、修改变量值、查看线程栈与堆栈帧、远程调试（配置 `Remote JVM Debug` 并在服务端加 JDWP 参数，参数以具体 JVM 版本为准）。**「调试时改值 + 重新求值」是排查分支逻辑的高效手段**。

### 3. 重构

IDEA 的重构（Refactor）是它的招牌能力，保证「改名/移动/抽取」后全工程引用同步更新：

```text
Shift+F6        重命名
Ctrl+Alt+V      引入变量
Ctrl+Alt+M      抽取方法
Ctrl+Alt+C      抽取常量
Ctrl+Alt+F      引入字段
F6              移动
```

这比手工全局替换安全得多——重命名会区分「该改的」和「不该改的同名标识符」。

### 4. 版本控制

```text
Ctrl+K   Commit（提交）
Ctrl+T   Update Project（拉取/更新）
Alt+9    打开 Version Control 窗口
```

IDEA 的 Git 集成支持 diff 视图、逐块暂存（partial commit）、冲突合并、blame、rebase 等操作。**建议在 IDE 里做提交/合并，因为冲突解决界面比命令行直观**；但复杂 rebase/filter-branch 之类仍建议命令行。

## 七、插件与扩展

插件市场在 `Settings → Plugins`，常见用途：

- 语言支持：Kotlin、Scala、Go、Python 等（很多 JetBrains 官方插件在 Ultimate 之外受限）；
- 框架支持：Spring、MyBatis、Lombok 等;
- 代码质量：CheckStyle、SpotBugs、SonarLint 等;
- 主题与体验：Material Theme UI、Rainbow Brackets、Translation 等;
- 效率工具：Key Promoter X（提示你「这个操作有快捷键」）、String Manipulation 等。

注意事项：

- **插件装得越多越慢**，只装高频使用的，定期清理；
- 插件与 IDEA 版本强相关，升级 IDE 前确认插件兼容性；
- 公司内网可能需要配置插件仓库代理。

## 八、性能与内存

参考同目录下的《IntelliJ IDEA<快捷键>》笔记中的内存优化小节：旧版通过 `bin\idea.exe.vmoptions` 配置（`-Xms64m`、`-Xmx256m`、`-XX:MaxPermSize=92m`、`-ea`、`-server`、`-Dsun.awt.keepWorkingSetOnMinimize=true`）；**现代版本应使用 `idea64.exe.vmoptions` 或 `Help → Edit Custom VM Options`，且 `-XX:MaxPermSize` 在 JDK 8 之后已失效**。

通用优化建议：

- 项目放 SSD，索引与搜索都会更快；
- 合理调大 `-Xmx`，但不要超过物理内存的一半；
- 排除大目录（`node_modules`、`target`、`build`、日志目录）以减少索引；
- 不要同时开多个大型 Project 窗口；
- 卡顿时先看右下角是否仍在 Indexing/Scanning，避免误判。

## 九、常见问题与注意事项

1. **第一次打开很慢**：在建立索引，属于正常现象；也可通过「共享索引（Shared Index）」插件减少重复索引成本（以具体版本能力为准）。
2. **找不到类/方法**：确认 JDK SDK 是否配置正确、依赖是否已下载（Maven/Gradle 面板里点刷新）、目录是否被误标为 Excluded。
3. **Lombok 不生效**：需要安装 Lombok 插件并开启 `Enable annotation processing`（`Settings → Build, Execution, Deployment → Compiler → Annotation Processors`）。
4. **Maven/Gradle 拉依赖失败**：配置镜像仓库、检查代理、确认本地仓库权限；IDEA 的 `Maven` 设置里可指定 `settings.xml` 与本地仓库路径。
5. **代码风格混乱**：设置 `Settings → Editor → Code Style`，并开启 `Actions on Save` 的自动格式化与自动优化导入。
6. **快捷键被占用**：输入法或即时通讯软件冲突，逐一排查后重绑 keymap。
7. **Community 版没有 Spring/Java EE 支持**：不要指望插件补齐，直接考虑 Ultimate 或改用其他方案。
8. **版本升级**：IDEA 采用年份+序号命名（如 2020.x、2021.x、2022.x …），跨大版本升级前先备份配置（`File → Manage IDE Settings → Export Settings`）。

## 十、与其他 IDE 的取舍

| 维度 | IntelliJ IDEA | Eclipse | VS Code |
| --- | --- | --- | --- |
| 定位 | 功能完备的 IDE | 功能完备的 IDE | 轻量编辑器 + 插件 |
| Java 支持深度 | 最深（索引、跨文件重构、框架感知） | 深，但重构与智能补全体验较弱 | 依赖插件，重构能力有限 |
| 启动与内存 | 重（需索引，内存占用高） | 中等 | 轻 |
| 插件生态 | 丰富，JetBrains 官方插件质量高 | 丰富，老插件多 | 极其丰富，但质量参差 |
| 多语言 | 全家桶覆盖 Java/Kotlin/Web/Python/Go 等 | 靠插件 | 靠插件，覆盖最广 |
| 适合人群 | 企业级 Java / Kotlin / Spring 项目 | 传统 Java 项目、嵌入式开发 | 前端、脚本、轻量编辑 |

选择建议：

- 主力做 Java / Kotlin / Spring，**优先 IDEA**；
- 机器内存紧张或只是临时看代码，VS Code + Java 插件包更轻；
- 团队已有 Eclipse 生态（大量自定义插件、构建配置），不必强推迁移，但新项目建议从 IDEA 起步。

## 十一、构建工具集成（Maven / Gradle）

IDEA 对 Maven 与 Gradle 都是「深度集成」而非「外挂」：

- **导入即识别**：打开含 `pom.xml` / `build.gradle` 的目录，IDEA 会自动识别为对应类型的项目并建立索引；
- **依赖同步**：右侧 `Maven` / `Gradle` 工具窗口可一键刷新（Reimport / Reload），把依赖下载到本地仓库后写入工程类路径；
- **任务即按钮**：Maven 的 `clean/compile/test/package`、Gradle 的 `build/test/run` 都能双击执行，输出进入 `Run` 窗口；
- **不要手工改构建文件之外的东西**：例如不要手动往 Module 的 Libraries 里加 jar，否则下次同步会被覆盖。依赖一律通过 `pom.xml` / `build.gradle` 声明；
- **离线排错**：依赖报红时，先刷新构建工具面板，再检查本地仓库路径、代理设置、仓库地址是否可达；
- **运行配置自动生成**：Spring Boot、Docker、Tomcat（Ultimate）等都有一键创建运行配置的入口。

## 十二、团队协作中的配置约定

为了让团队用同一套 IDEA 体验，常见做法是：

- 把代码风格（`Settings → Editor → Code Style`）导出为文件或用 EditorConfig 统一（`Settings → Editor → Code Style → Enable EditorConfig support`，以具体版本为准）；
- 统一 JDK 版本与 `Project language level`，避免有人用新语法有人用旧语法；
- `.gitignore` 忽略 `.idea/workspace.xml`、`*.iml`（个人级状态），保留团队共享的配置，具体取舍以团队约定为准；
- 用 `Settings → Tools → Actions on Save` 统一开启格式化与优化导入，配合 `Ctrl+Alt+L` 让代码风格不再进入 Code Review 的噪音区；
- 代码质量插件（CheckStyle、SpotBugs、SonarLint）在提交前本地跑一遍，减少 CI 失败。

## 十三、常见术语速查

| 术语 | 含义 |
| --- | --- |
| Project | IDEA 的工程（一个窗口一个 Project） |
| Module | 模块，Project 的组成单元，可对应 Maven/Gradle 子工程 |
| SDK | 开发工具包，Java 项目中即 JDK |
| Language Level | 语言级别，决定可用的语法特性（与 SDK 版本相关） |
| Indexing | 建立符号索引，IDEA「快」的根基 |
| Run Configuration | 运行配置，定义主类、参数、VM 选项、环境变量等 |
| Live Template | 代码模板，输入缩写 + `Tab` 展开 |
| Intention Action | 意图动作，`Alt+Enter` 给出的智能修改建议 |
| Plugin | 插件，扩展语言/框架/工具支持 |
| Keymap | 键位映射方案，决定每个动作的快捷键 |
| Scope | 搜索/检查/重构的作用范围，可自定义 |
| Facet | 框架支持配置（如 Spring、Web、JPA），Ultimate 使用较多 |

## 十四、给小白的上手路线

1. 安装 Community（或申请教育授权用 Ultimate），只装一两个插件；
2. 新建一个 Gradle/Maven 的 Java 工程，理解 Project / Module / SDK 三个概念；
3. 熟悉界面四大窗口：Project、Run/Debug、Terminal、Version Control；
4. 练「导航 + 生成 + 重构」三组快捷键（见同目录《IntelliJ IDEA<快捷键>》）；
5. 学会打断点、单步、`Evaluate Expression`，把调试变成日常习惯；
6. 学会用 Git 面板提交、拉取、解决冲突；
7. 再按需引入插件与框架支持，逐步形成自己的工作流。

不要一开始就试图「把 IDEA 所有功能学完」——它的功能密度极高，按需学习、边用边查才是正确姿势。

## 十五、小结

IntelliJ IDEA 是 JetBrains 的旗舰 Java IDE，基于 IntelliJ Platform 构建，提供 Community（免费开源）与 Ultimate（商业授权）两个版本。它最大的价值在于**基于索引的全局代码理解**——补全、跳转、重构、调试、版本控制、构建工具都被整合进同一个窗口，形成「沉浸式」体验。入门路径建议：先装 Community（学习与纯 Java 项目足够）→ 熟悉 Project/Module/SDK 概念 → 掌握导航与重构快捷键 → 用插件补齐框架支持 → 需要企业级能力时再上 Ultimate。记住一句：**所有操作都能用双击 Shift 搜到**，快捷键只是加速器。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
- [java-oracle](java-oracle.md)
