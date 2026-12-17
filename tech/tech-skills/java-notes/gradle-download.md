---
title: Gradle 下载
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Gradle 下载

> **一句话**：Gradle 是解压即用的绿色软件，下载 `-bin.zip`、解压到无空格无中文的路径、校验 SHA-256、用 `gradle -v` 验证即可；正式项目一律用项目内 Wrapper 锁定版本。

Gradle 下载

下载地址：  https://gradle.org/releases/

下载之后解压：

## 一、背景：为什么需要单独下载 Gradle

Gradle 是目前 Java 生态里最主流的构建工具之一（Maven 的主要替代方案），同时也被 Android 官方指定为标准构建系统。它由 Gradle 公司（Gradle Inc.）主导开发，以 Groovy / Kotlin 编写的 DSL（Domain Specific Language，领域特定语言）作为构建脚本语言，支持增量构建、构建缓存、多项目构建、依赖管理、任务编排等能力。

很多人第一次接触 Gradle 是通过 Android Studio 或 IntelliJ IDEA 里的项目：项目根目录下有 `build.gradle`、`settings.gradle`、`gradlew` 等文件，这说明项目已经自带了 Gradle Wrapper（包装器），此时**并不需要**在系统里手工安装 Gradle 也能构建。但以下场景仍然需要单独下载并安装一份 Gradle：

- 手工创建新工程，需要用 `gradle init` 初始化项目骨架；
- 需要离线环境下首次构建（Wrapper 首次运行也要下载发行包）；
- 本地要调试构建脚本、编写自定义 Plugin、跑 `gradle` 命令行工具链；
- CI（持续集成）环境里希望预置固定版本的 Gradle，减少每次构建的网络开销。

## 二、版本与发行版类型（Distribution Type）

在动手下载之前，先弄清楚「为什么有多种下载方式」：Gradle 的发行包只是一个压缩包，它不修改系统、不需要管理员权限，但它的**运行依赖 JDK**，并且构建过程中要联网拉取依赖。理解这三点，就能解释后面所有的坑：装不上（缺 JDK）、构建慢（依赖要下载）、团队不一致（版本没锁定）。

顺便对比一下与 Maven 的差异，这也是很多人转向 Gradle 的原因：

- **配置方式**：Maven 用 XML（`pom.xml`），声明式但冗长；Gradle 用 Groovy/Kotlin DSL，脚本化、表达力强；
- **构建速度**：Gradle 支持增量构建、构建缓存与并行执行，大型多模块工程上通常更快；
- **依赖管理**：两者坐标体系兼容（都可使用 Maven 仓库），Gradle 支持更灵活的版本规则与依赖替换；
- **约定优于配置**：两者都提供默认目录结构与标准生命周期，Gradle 的任务模型更自由；
- **学习成本**：Gradle 的「脚本即代码」既是优势也是门槛，配置阶段与执行阶段的区别需要花时间理解。

选择建议：新项目尤其 Android/Kotlin 项目一般选 Gradle；维护老项目则跟随既有构建工具，不要为了「流行」而迁移。

### 版本与发行版类型


Gradle 采用「主版本号.次版本号.修订号」的形式，例如 `8.5`、`7.6.4`。官方在 releases 页面会区分两类版本：

- **Current（当前稳定版）**：推荐用于新项目；
- **Nightly / Snapshot（快照版）**：每晚构建，可能不稳定，只用于尝鲜；
- **Release Candidate（RC，候选版）**：功能冻结、仅修 bug，用于预验证。

每个版本通常提供三种发行包（以具体版本页面为准）：

| 发行包 | 文件名后缀 | 内容 | 适用场景 |
| --- | --- | --- | --- |
| binary-only | `-bin.zip` | 仅 Gradle 运行时与脚本，不含文档和源码 | **绝大多数用户选它**，体积小、下载快 |
| complete | `-all.zip` | 运行时 + 文档 + 源码 | 需要离线查阅 API 文档、调试 Gradle 源码 |
| sources | `-src.zip` | Gradle 自身源码 | 研究/二次开发 Gradle |

如果只是构建项目，选 `-bin.zip` 即可；IDE 在生成 Wrapper 时若希望带离线文档，可指定 `--distribution-type all`。

### 下载决策路径

```mermaid
flowchart TD
    A[需要一份 Gradle] --> B{项目里已有 gradlew 吗?}
    B -->|有| C[直接 ./gradlew build<br/>不用装系统 Gradle]
    B -->|没有| D{要做什么?}
    D -->|新建工程骨架 gradle init<br/>调试构建脚本/写插件| E[需要本机装一份]
    D -->|只是构建别人给的项目| C
    E --> F{网络环境?}
    F -->|可直连 services.gradle.org| G[官网下载 -bin.zip]
    F -->|国内网络| H[镜像站下载<br/>下载后务必校验 SHA-256]
    F -->|内网/离线| I[自建 Nexus/Nginx 分发<br/>或包管理器 + 预置缓存]
    G --> J[解压到无空格无中文路径]
    H --> J
    I --> J
    J --> K[gradle -v 验证版本与 JVM]
    K --> L[生成 Wrapper 锁定项目版本]
```

图解说明：

- 判定的第一刀不是「装不装」，而是「项目是否已经自带 Wrapper」——自带的话装系统 Gradle 反而可能引入版本不一致。
- 镜像站只是换下载地址，**校验步骤不能省**，因为镜像同步未完成时会拿到截断的包。
- 无论从哪条路拿到安装包，最后一步都应该是「生成 Wrapper」，把版本固定在项目里。


## 三、下载渠道

### 1. 官网（最权威）

下载地址：https://gradle.org/releases/

页面中每个版本都带有「Download: binary-only / complete」的链接，同时附带 `.sha256` / `.sha512` 校验文件。文件实际托管在 `services.gradle.org/distributions/` 下，URL 形如：

```text
https://services.gradle.org/distributions/gradle-8.5-bin.zip
https://services.gradle.org/distributions/gradle-8.5-bin.zip.sha256
```

注意：不要写成 `gradle-8.5.zip`（无 `-bin`/`-all` 后缀），官方发行包里没有这个名字的文件。**具体版本号与文件名以官网 releases 页面为准。**

### 2. 国内镜像（加速）

国内网络直连 `services.gradle.org` 有时较慢，可以改用镜像站。常见做法是在 Gradle Wrapper 配置或下载脚本中替换域名：

```bash
# 常见镜像形式（示例，实际可用性以镜像站公告为准）
https://mirrors.cloud.tencent.com/gradle/gradle-8.5-bin.zip
https://mirrors.aliyun.com/gradle/distributions/gradle-8.5-bin.zip
```

需要说明的是：镜像站的目录结构、可用版本和同步频率各不相同，且随时可能调整，**不要盲信某一条写死的地址**，使用前先确认该地址确实存在对应版本的包，再决定是否放入自动化脚本。

### 3. 包管理器（推荐给开发机）

如果不想手工管理解压目录，用包管理器安装更省心：

```bash
# macOS / Linux：Homebrew
brew install gradle

# Linux / macOS：SDKMAN（可多版本共存、可切换）
sdk install gradle 8.5
sdk use gradle 8.5

# Windows：Chocolatey
choco install gradle

# Windows：winget
winget install Gradle.Gradle
```

包管理器安装的 Gradle 通常是当前最新稳定版，版本切换不如手工解压 + SDKMAN 灵活。

### 4. 命令行直接下载（Linux / macOS）

```bash
# 下载并解压到 /opt
cd /opt
sudo curl -LO https://services.gradle.org/distributions/gradle-8.5-bin.zip
sudo unzip -d /opt gradle-8.5-bin.zip
ls /opt/gradle-8.5
```

输出说明：解压后会得到一个以版本号命名的目录，目录内含 `bin/`、`lib/`、`init.d/`、`LICENSE`、`NOTICE` 等。

Windows 下用 PowerShell 或资源管理器解压即可，解压路径建议**不要包含空格和中文**（例如不要放在 `C:\Program Files\` 或带中文的用户目录下），否则后续配置 `GRADLE_HOME`、编写脚本时容易出问题。解压后典型结构如下：

```text
gradle-8.5/
├── bin/            # gradle、gradle.bat 启动脚本
├── lib/            # Gradle 运行时 jar
├── init.d/         # 全局初始化脚本（可选）
├── media/          # 文档资源（-all 才有）
└── src/            # 源码（-all 才有）
```

四条获取渠道的定位：

```mermaid
mindmap
  root((Gradle 获取渠道))
    官网 releases
      services.gradle.org/distributions
      版本最全 权威
      附带 sha256/sha512
    国内镜像
      腾讯云 / 阿里云等
      加速 但需自行校验
      目录结构与同步频率会变
    包管理器
      brew / sdkman / choco / winget
      省心 自动链接 PATH
      版本切换不如手工灵活
    项目内 Wrapper
      gradlew + gradle-wrapper.properties
      团队协作最佳实践
      distributionUrl 可改内网地址
```

图解说明：

- 四条渠道不是互斥的：常见组合是「开发机用 SDKMAN 装一份 + 项目里用 Wrapper 锁定版本」。
- 只有官网与镜像属于「下载压缩包」，包管理器与 Wrapper 都是「自动帮你下载并管理」的方式。
- 内网环境下最终都会收敛到「改 `distributionUrl` 指向内部仓库」这一种做法。

## 四、校验完整性

企业内网或镜像下载时，务必校验 SHA-256，避免包被截断或篡改：

```bash
# Linux / macOS
shasum -a 256 gradle-8.5-bin.zip
# 对比官网给出的 sha256 值；二者一致即为完整

# Windows PowerShell
Get-FileHash .\gradle-8.5-bin.zip -Algorithm SHA256
```

输出说明：命令会打印一行 `hash  文件名`，把 hash 与官网 `.sha256` 文件内容比对；不一致则重新下载。

## 五、验证是否可用

解压后先不配环境变量，直接用绝对路径试跑一次：

```bash
# Linux / macOS
/opt/gradle-8.5/bin/gradle -v

# Windows（cmd）
D:\gradle-6.2.2\bin\gradle.bat -v
```

典型输出（版本号以实际安装为准）：

```text
------------------------------------------------------------
Gradle 8.5
------------------------------------------------------------

Build time:   ...
Revision:     ...

Kotlin:       ...
Groovy:       ...
Ant:          ...
JVM:          17.0.x (Eclipse Adoptium ...)
OS:           Windows 11 10.0 amd64
```

`gradle -v` 会同时打印 Gradle 版本和它所使用的 JVM 版本。**Gradle 运行在 JVM 之上**，不同 Gradle 版本对 JDK 有最低要求（例如较新的版本要求更高的 JDK），若报错或提示不支持，请升级 JDK；兼容性矩阵以对应版本的官方说明为准。

## 六、强烈推荐：使用 Gradle Wrapper

团队协作时，**不要要求所有人安装相同版本的 Gradle**，正确做法是使用 Wrapper。Wrapper 是随项目提交的脚本与一个很小的 jar，它会根据 `gradle/wrapper/gradle-wrapper.properties` 中的 `distributionUrl` 自动下载并使用指定版本：

```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.5-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

生成 / 升级 Wrapper：

```bash
# 用本机已安装的 Gradle 生成 Wrapper
gradle wrapper

# 指定版本与发行包类型
gradle wrapper --gradle-version 8.5 --distribution-type bin

# 升级已有 Wrapper 的版本
gradle wrapper --gradle-version 8.5
```

命令说明：`gradle wrapper` 会在项目根目录生成 `gradlew`（Unix）、`gradlew.bat`（Windows）以及 `gradle/wrapper/` 下的 `gradle-wrapper.jar` 与 `gradle-wrapper.properties`。之后所有构建都用 `./gradlew`（Windows 用 `gradlew.bat`）执行：

```bash
./gradlew build          # 构建
./gradlew tasks          # 列出可用任务
./gradlew --version      # 查看本次实际使用的 Gradle 版本
./gradlew --offline build  # 离线构建（依赖需已在缓存中）
```

Wrapper 的首次运行到底发生了什么：

```mermaid
sequenceDiagram
    participant U as 开发者
    participant W as gradlew / gradlew.bat
    participant P as gradle-wrapper.properties
    participant H as GRADLE_USER_HOME/wrapper/dists
    participant S as services.gradle.org 或内网镜像
    U->>W: ./gradlew build
    W->>P: 读取 distributionUrl / distributionPath
    W->>H: 检查该发行包是否已缓存
    alt 已缓存
        H-->>W: 直接使用解压好的 Gradle
    else 首次运行
        W->>S: 下载 gradle-x.y-bin.zip
        S-->>W: zip 包
        W->>H: 解压并写入缓存（目录名为 URL 的哈希）
        H-->>W: 可用的 Gradle 发行版
    end
    W->>W: 用该版本 Gradle 执行 build
    W-->>U: BUILD SUCCESSFUL
```

图解说明：

- Wrapper 的本质是「一个脚本 + 一个很小的 jar + 一份 properties」，真正干活的是它按 `distributionUrl` 取回来的那份 Gradle。
- 发行包缓存目录名是 URL 的哈希值，所以**不要手工往里塞文件**，改 `distributionUrl` 才是正确姿势。
- 首次运行慢（要下载发行版 + 依赖），之后命中缓存就很快；CI 上把这个目录持久化能省掉每次的下载。

若内网环境无法访问 `services.gradle.org`，可以把 `distributionUrl` 改成内网 Nexus / 镜像地址；也可以预先把 zip 放到 `GRADLE_USER_HOME/wrapper/dists/` 对应目录（目录名是 URL 的哈希值，不建议手工拼，直接改 URL 更稳妥）。

## 七、常见问题与注意事项

1. **下载慢 / 超时**：换镜像或包管理器；也可先在有网机器下载 `-bin.zip` 再拷贝到目标机器。
2. **路径带空格或中文**：`GRADLE_HOME`、Wrapper 脚本、CI 路径都可能因此出错，建议统一放在 `D:\gradle-8.5`、`/opt/gradle` 这类简洁路径。
3. **多个 Gradle 版本共存**：可以解压多份，切换时改环境变量；更推荐用 Wrapper 绑定项目版本，或者用 SDKMAN 管理。
4. **不要把安装目录当项目目录**：Gradle 安装目录只放运行时，项目工程建在别处。
5. **校验失败**：多见于镜像同步未完成或网络中断，重新下载并校验。
6. **JDK 不匹配**：`gradle -v` 报错或构建失败时先确认 JDK 版本；新版 Gradle 对旧 JDK 的支持有限。
7. **升级策略**：升级 Gradle 前先跑 `./gradlew wrapper --gradle-version X`，再逐步对照官方升级说明检查废弃 API（Deprecated）警告，不要直接跨大版本硬升。

## 八、安装之后的第一次构建（示例与输出）

下载、解压、配好环境变量（见同目录《Gradle环境变量配置》）之后，先用一个小工程确认整条链路是通的。

```bash
# 1. 查看版本，确认安装成功
gradle -v

# 2. 创建一个空目录并初始化 Java 应用工程（交互式提问可直接回车用默认值）
mkdir hello-gradle && cd hello-gradle
gradle init --type java-application

# 3. 执行构建（编译 + 测试 + 打包）
gradle build
```

`gradle build` 的典型输出（任务名与顺序以实际版本为准）：

```text
> Task :compileJava
> Task :processResources NO-SOURCE
> Task :classes
> Task :jar
> Task :assemble
> Task :compileTestJava
> Task :processTestResources NO-SOURCE
> Task :testClasses
> Task :test
> Task :check
> Task :build

BUILD SUCCESSFUL in 4s
7 actionable tasks: 7 executed
```

输出说明：

- `> Task :xxx` 表示执行的任务；`NO-SOURCE` 表示该任务没有输入文件被跳过（例如没有 `resources` 目录）；
- `BUILD SUCCESSFUL` 是构建成功的标志；失败时会有 `> Task :xxx FAILED` 并在后面跟异常栈，**从第一个 FAILED 任务往下看**，后面大量任务会被标记为 `SKIPPED`，无需逐一排查；
- 结尾的 `actionable tasks: N executed` 告诉你实际执行了多少任务。**第二次执行同样的命令时，Gradle 会显示 `UP-TO-DATE`**，这就是增量构建——输入没变的任务不会重复执行。

任务状态与「失败后往哪看」：

```mermaid
stateDiagram-v2
    [*] --> 待执行
    待执行 --> 执行中: 依赖任务已完成
    待执行 --> SKIPPED: 前置任务失败
    待执行 --> UP-TO-DATE: 输入输出未变化
    待执行 --> NO-SOURCE: 没有输入文件
    执行中 --> 成功
    执行中 --> FAILED: 抛出异常
    成功 --> [*]
    UP-TO-DATE --> [*]
    NO-SOURCE --> [*]
    SKIPPED --> [*]
    FAILED --> [*]
```

图解说明：

- `UP-TO-DATE` 与 `NO-SOURCE` 都不是失败：前者是增量构建跳过，后者是「没有 `resources` 目录」这类无输入情况。
- 出现 `FAILED` 时，后面大量任务会被标为 `SKIPPED`，**只有第一个 `FAILED` 才是根因**，不要逐个排查被跳过的任务。
- 加 `--stacktrace` / `--info` 只对定位第一个失败任务有意义；先看失败任务名，再决定是编译、测试还是依赖解析问题。

再试几个常用命令，建立对 Gradle 的直觉：

```bash
gradle tasks            # 列出当前工程可用的任务（分组显示）
gradle help --task build   # 查看某个任务的用法说明
gradle build --info     # 输出详细日志，排查构建问题
gradle build --stacktrace  # 打印异常堆栈
gradle build --offline  # 离线构建，不访问网络仓库
```

## 九、离线与内网环境下的分发

企业内网通常无法直连 `services.gradle.org`，常见做法是**在 Nexus / Artifactory / Nginx 上自建 Gradle 发行包镜像**：

1. 在有网机器下载 `gradle-8.5-bin.zip` 并校验 SHA-256；
2. 上传到内部文件服务器或仓库，得到一个内网 URL；
3. 把项目里 `gradle/wrapper/gradle-wrapper.properties` 的 `distributionUrl` 改成内网地址（注意其中的 `:` 需要转义为 `\:`，这是 properties 文件的转义规则）；
4. 让所有开发机与 CI 都走内网地址，既快又可控。

示例：

```properties
distributionUrl=https\://nexus.internal.example.com/repository/gradle-distributions/gradle-8.5-bin.zip
```

CI 上还可以**预先把发行包放进缓存目录**（`GRADLE_USER_HOME/wrapper/dists/`），或者在镜像构建阶段先跑一次 `./gradlew --version` 把发行包与依赖缓存烤进基础镜像，从而让后续流水线完全离线（`--offline`）。

## 十、版本选择的实用建议

Gradle 升级有时会引入不兼容变更（尤其跨大版本），选版本时可以遵循：

- **新项目**：选当前稳定版（Current），不要选 RC / Nightly；
- **老项目**：先保持 Wrapper 锁定的版本，等 CI 稳定后再单独升级，一次只跨一个小版本，逐步修复 Deprecated 警告；
- **配合 JDK**：确认该 Gradle 版本支持的 JDK 范围（运行 Gradle 本身所需），以及构建脚本里 `sourceCompatibility` / `targetCompatibility`（或 `toolchain`）指向的 Java 版本；
- **配合插件**：Spring Boot Gradle Plugin、Protobuf、Kotlin 等插件各自有 Gradle 版本区间要求，升级前先核对插件文档；
- **统一团队**：把版本写进 Wrapper，而不是靠每个人本机装的版本。

## 十一、卸载与清理

Gradle 是绿色软件，卸载很简单：

- 删除解压目录（例如 `D:\gradle-6.2.2`）与对应的环境变量；
- 若想彻底清缓存，删除 `GRADLE_USER_HOME`（默认 `~/.gradle`）——注意这会连同**依赖缓存、Wrapper 下载的发行包、全局 init 脚本**一并删除，下次构建需要重新下载；
- 只想清依赖缓存时，删 `GRADLE_USER_HOME/caches/` 即可；缓存损坏（报「cache entry」相关错误）时这是标准修复动作。

## 十二、顺便认识 Gradle 的核心模型

下载安装只是第一步，理解它的基本概念能让你更快上手：

- **Project（工程）**：一个构建对应一个 Project（多模块工程由 `settings.gradle` 声明多个 Project）；
- **Task（任务）**：构建的最小执行单元，例如 `compileJava`、`test`、`jar`。每个 Task 都有自己的输入、输出与动作（Action）;
- **Build Script（构建脚本）**：即 `build.gradle`，用 Groovy 或 Kotlin DSL 编写，本质是「配置 Project 与注册 Task」的代码；
- **生命周期**：Gradle 的构建分为「初始化 → 配置 → 执行」三个阶段。配置阶段会执行所有构建脚本（此时还没有任何 Task 真正跑），所以**不要在脚本顶层写耗时操作**，应写在 `doLast {}` 或任务动作里；
- **依赖管理**：`dependencies {}` 声明依赖，`repositories {}` 声明仓库，依赖解析结果会缓存到 `GRADLE_USER_HOME/caches/modules-2/`；
- **增量构建与构建缓存**：输入未变的任务显示 `UP-TO-DATE`；开启构建缓存（`org.gradle.caching=true`）后，相同输入的结果还能跨机器复用。

构建生命周期与依赖解析：

```mermaid
flowchart TD
    A[gradle build] --> B[初始化阶段<br/>读 settings.gradle<br/>确定参与构建的 Project]
    B --> C[配置阶段<br/>执行全部 build.gradle<br/>注册 Task 及其依赖关系<br/>此时没有任务真正执行]
    C --> D[生成任务执行图 DAG]
    D --> E[执行阶段<br/>按拓扑序执行 Task]
    E --> F{输入是否变化?}
    F -->|否| F1[UP-TO-DATE 跳过]
    F -->|是| F2[执行 Action<br/>doFirst / doLast]
    F1 --> G
    F2 --> G[BUILD SUCCESSFUL / FAILED]
    C -.解析依赖.-> H[repositories 声明仓库]
    H --> I[GRADLE_USER_HOME/caches/modules-2<br/>命中缓存则不联网]
    I --> J[未命中则下载<br/>校验后写入缓存]
    J --> E
```

图解说明：

- 配置阶段会**执行所有构建脚本**，所以顶层写耗时操作（网络请求、大循环）会让每次构建都变慢，应放进 `doLast {}`。
- 执行阶段的顺序由 Task 之间的依赖关系决定，不是书写顺序；`gradle build` 之所以能跑编译、测试、打包，是因为 `build` 依赖 `check` 与 `assemble`。
- `UP-TO-DATE` 来自增量构建：Gradle 比较任务的输入输出快照，输入没变就不重复执行——这也是「第二次构建特别快」的原因。

Java 插件的任务依赖关系（ASCII 版）：

```text
                       ┌──────────┐
                       │  build   │
                       └────┬─────┘
              ┌─────────────┴─────────────┐
              ▼                           ▼
        ┌──────────┐                ┌──────────┐
        │ assemble │                │  check   │
        └────┬─────┘                └────┬─────┘
             ▼                           ▼
        ┌──────────┐                ┌──────────┐
        │   jar    │                │   test   │
        └────┬─────┘                └────┬─────┘
             ▼                           ▼
        ┌──────────┐                ┌──────────────┐
        │ classes  │                │ testClasses  │
        └────┬─────┘                └──────┬───────┘
             ├──────────────┬───────────────┤
             ▼              ▼               ▼
       ┌────────────┐ ┌────────────────┐ ┌──────────────────┐
       │compileJava │ │processResources│ │compileTestJava   │
       └────────────┘ └────────────────┘ └──────────────────┘
             │                                  │
             └──────────► 依赖解析 ◄────────────┘
                    repositories {} → caches/modules-2
```

图解说明：

- `build` 本身不干活，它只是把 `assemble`（产出物）和 `check`（校验）两条链拉起来。
- `classes` 是「编译 + 处理资源」的聚合任务，`testClasses` 同理，所以 `gradle classes` 能快速只跑主代码编译。
- 依赖解析发生在真正需要 classpath 的任务之前，解析结果缓存在 `caches/modules-2/`，`--offline` 就是强制只用缓存。

一个最小构建脚本示例：

```groovy
// build.gradle（Groovy DSL）
plugins {
    id 'java'
}

repositories {
    mavenCentral()          // 依赖仓库
}

dependencies {
    testImplementation 'junit:junit:4.13.2'   // 测试期依赖
}

task hello {
    doLast {
        println 'Hello Gradle'
    }
}
```

```bash
gradle hello
# 输出：
# > Task :hello
# Hello Gradle
# BUILD SUCCESSFUL in 1s
```

输出说明：`> Task :hello` 说明该任务被执行，随后打印 `Hello Gradle`，最后 `BUILD SUCCESSFUL`。注意 `doLast {}` 是「执行阶段」才运行的，而 `task hello { ... }` 顶层代码在「配置阶段」就已执行——这是新手最常见的坑之一。

## 十三、常见错误与提示对照

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 下载的 zip 解压后没有 `bin/` | 下载错文件（如源码包） | 确认文件名带 `-bin` 或 `-all` |
| `gradle -v` 报找不到 java | 未装 JDK 或 `JAVA_HOME` 未配 | 安装 JDK 并配置 `JAVA_HOME`、`PATH` |
| `Unsupported class file major version` | JDK 版本高于该 Gradle 支持范围 | 升级 Gradle 或降低 JDK（以兼容矩阵为准） |
| Wrapper 一直卡在下载 | 网络不通 / 需要代理 | 换镜像、设代理，或预置发行包到 `wrapper/dists` |
| 校验值不一致 | 下载被截断或镜像未同步完整 | 重新下载并复校 |
| 构建报依赖找不到 | 仓库不可达或依赖坐标写错 | 检查 `repositories {}`、网络与坐标 |
| 首次构建极慢 | 需要下载依赖与建立缓存 | 属于正常现象，可做缓存预热 |

## 十四、小结

Gradle 的获取方式有三条主线：官网 `https://gradle.org/releases/` 手动下载解压（最通用、版本最全）、包管理器安装（最省事）、项目内 Wrapper（团队协作最佳实践）。手工安装时优先选 `-bin.zip`，解压到不含空格与中文的路径，校验 SHA-256 后用 `gradle -v` 验证；正式项目一律用 `./gradlew` 保证「一个项目一个 Gradle 版本」，从而让本地与 CI 的构建结果保持一致。

## 相关笔记

- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
- [java-oracle](java-oracle.md)
