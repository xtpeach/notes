---
title: IntelliJ IDEA<简介>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# IntelliJ IDEA<简介>

IntelliJ IDEA<简介>

IDEA全称IntelliJ IDEA

## 一、IDEA 是什么

是java语言开发的集成环境，IntelliJ在业界被公认为最好的java开发工具之一，尤其在智能代码助手，代码自动提示、重构、J2EE支持、Ant、JUnit、CSV整合、代码审查、创新的GUI设计等方面的功能可以说是超常的。IDEA是JetBrains公司的产品，这家公司总部位于捷克共和国的首都布拉格，开发人员以严谨著称的东欧程序员为主。

需要拆开两个概念：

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

### 3. 核心机制：索引

IDEA 首次打开项目会做 **Indexing**（索引）。索引是它「快」的根本原因：类名、方法名、符号引用都被建好索引，所以 `Ctrl+N`、`Ctrl+Shift+Alt+N`、`Ctrl+B` 才能做到毫秒级跳转。

- 索引期间 CPU 占用高是正常现象，**不要强制关闭**；
- 可以在 `Settings → Directories` 把构建产物目录（`target/`、`build/`）标记为 `Excluded`，减少索引量；
- 索引损坏时可执行 `File → Invalidate Caches / Restart` 重建。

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

- [gradle 下载](gradle%20%E4%B8%8B%E8%BD%BD.md)
- [gradle环境变量配置](gradle%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E9%85%8D%E7%BD%AE.md)
- [intellij idea-快捷键](intellij%20idea-%E5%BF%AB%E6%8D%B7%E9%94%AE.md)
- [java-jvm 内存模型](java-jvm%20%E5%86%85%E5%AD%98%E6%A8%A1%E5%9E%8B.md)
- [java-oracle](java-oracle.md)
