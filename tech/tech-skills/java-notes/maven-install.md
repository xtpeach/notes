---
title: Maven<安装>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<安装>

> **一句话**：Maven 是「解压 + 配环境变量」就能用的构建工具，装它只需五步，真正容易出错的是 `JAVA_HOME`／`PATH` 的指向与版本匹配。

> 说明：本篇由 OneNote 骨架笔记整理扩写，保留原有全部步骤、路径、命令与输出样例。

## 一、背景：Maven 是什么，为什么要先安装

Apache Maven 是 Java 生态里最主流的**项目构建与依赖管理工具**。它用一份 `pom.xml`（Project Object Model）描述项目的坐标、依赖、构建生命周期与插件配置，然后完成编译、测试、打包、安装、部署等标准化工作。

Maven 的三个核心价值：

1. **统一的构建流程**：`mvn clean package` 在任何机器上含义一致，避免「在我机器上是好的」；
2. **自动化的依赖管理**：按 GAV 坐标从远程仓库（remote repository）拉取构件，并自动解析传递依赖；
3. **约定优于配置（convention over configuration）**：标准目录结构（`src/main/java`、`src/main/resources`、`src/test/java`、`target`）让项目和 IDE 都能零配置识别。

Maven 本身是一个**命令行程序**，没有图形界面，安装过程就是「解压 + 配置环境变量」。它不是 JDK 的一部分，需要单独下载，并且必须依赖已安装的 JDK。

```mermaid
flowchart LR
    P[pom.xml<br/>GAV 坐标 + 依赖 + 插件] --> M[mvn 命令行]
    M --> L[生命周期<br/>clean / compile / test / package / install / deploy]
    L --> PL[插件执行实际工作<br/>compiler / surefire / jar]
    PL --> R{构件在哪里?}
    R -->|本机已有| LR[本地仓库<br/>~/.m2/repository]
    R -->|本地没有| RR[远程仓库<br/>镜像 / Maven Central]
    RR --> LR
    LR --> T[target/ 产物]
```

图解说明：

- `pom.xml` 是唯一的输入：Maven 的一切行为都由它声明，命令只是触发某个生命周期阶段。
- 生命周期阶段本身不干活，真正编译、测试、打包的是**插件**，Maven 只是按阶段编排插件。
- 依赖永远「先查本地仓库，miss 才去远程拉」，所以第一次构建慢、之后快。

## 二、前置条件：JDK 与 JAVA_HOME

**确保已安装 JDK，并 "JAVA_HOME" 变量已加入到 Windows 环境变量。**

Maven 用 Java 编写，运行时需要 JDK（不是仅 JRE 的精简环境）。`JAVA_HOME` 指向 JDK 的安装根目录，例如 `D:\Program Files\Java\jdk1.8.0_40`。它的作用是让 Maven（以及其它 Java 工具）找到 `javac` 等可执行文件。

> 原文说明：操作要按上面数字顺序；本教程中安装的 JDK 是 JDK1.8，为了方便学习，建议你也安装使用 JDK1.8。

需要注意的是，**Maven 版本与 JDK 版本有对应要求**：较老的 Maven 3.3.x 能在 JDK 7/8 上运行；Maven 3.8.x 仍支持 JDK 7 起（3.8 要求 JDK 7+）；Maven 3.9.x 要求 JDK 8 以上；Maven 4.x 对 JDK 版本要求更高。实际搭配请以所下载 Maven 版本的官方说明为准——**版本敏感内容以具体版本为准**。

在 Windows 上配置 `JAVA_HOME`：

1. 右键「此电脑」→「属性」→「高级系统设置」→「环境变量」；
2. 在「系统变量」中新建 `JAVA_HOME`，值为 JDK 安装根目录（不含 `bin`）；
3. 在 `Path` 中追加 `%JAVA_HOME%\bin`。

验证：

```bash
java -version
javac -version
echo %JAVA_HOME%
```

预期能看到 JDK 版本号，且 `javac` 存在（只有 `java` 没有 `javac` 通常意味着装的是 JRE 或环境变量指向了错误目录）。

```text
三个变量是怎么串起来的

  JAVA_HOME ──► D:\Program Files\Java\jdk1.8.0_40   （JDK 根目录，不含 bin）
                     │
                     └──► %JAVA_HOME%\bin  ─┐
                                              ├─► PATH ──► 命令行直接敲 java / javac
  M2_HOME   ──► D:\software\...\apache-maven   │
                     │                        │
                     └──► %M2_HOME%\bin    ───┘
                                              └─► 命令行直接敲 mvn

  常见错法：
    ✗ JAVA_HOME = ...\jdk1.8.0_40\bin   （多写了一层 bin → 找不到 javac）
    ✗ M2_HOME   = ...\apache-maven\bin  （同上 → PATH 变成 %M2_HOME%\bin\bin）
    ✓ 变量指向根目录，bin 只出现在 PATH 里
```

图解说明：

- 三个变量是「根目录变量 + PATH 拼接」的关系：`JAVA_HOME` 让 Maven 找到 `javac`，`M2_HOME`/`MAVEN_HOME` 让你能拼出 `bin` 路径。
- 变量里**绝不能带 `bin`**，`bin` 只在 `PATH` 那一行出现；带错了就会拼出 `...\bin\bin` 这种不存在的路径。
- 排查口诀：`echo %JAVA_HOME%` 看变量、`where java` / `where mvn` 看实际生效的是哪个可执行文件。

## 三、Windows 安装步骤（原文 1～5 步）

```mermaid
flowchart TD
    A[1. 装 JDK] --> B[配置 JAVA_HOME<br/>指向 JDK 根目录]
    B --> C{java -version<br/>javac -version 通过?}
    C -->|否| B
    C -->|是| D[2. 下载 apache-maven-x.y.z-bin.zip]
    D --> E[解压到无空格无中文的目录<br/>不需要安装程序]
    E --> F[3. 新建 M2_HOME 与 MAVEN_HOME<br/>都指向 Maven 根目录]
    F --> G[4. PATH 追加 %M2_HOME%bin]
    G --> H[5. 重新打开命令行窗口]
    H --> I{mvn -version 正常?}
    I -->|否| J[where mvn 查实际路径<br/>核对 Maven home / Java home]
    J --> G
    I -->|是| K[安装完成]
```

图解说明：

- 顺序不能颠倒：第 3、4 步依赖第 2 步的解压路径，第 5 步依赖第 1 步的 JDK。
- 第 4 步做完**必须重开命令行窗口**，已开的窗口拿不到新环境变量，这是「配了却没生效」的头号原因。
- 验证不通过时看 `mvn -version` 输出的 `Maven home` 与 `Java home` 两行，它们直接告诉你到底用了哪个目录。

### 1. JDK 和 JAVA_HOME

见上一节：先装 JDK，再配置 `JAVA_HOME`。

### 2. 下载 Apache Maven

访问 Maven 官方网站，找到下载链接，下载 Maven 的 zip 文件，例如：`apache-maven-3.3.3-bin.zip`，将它解压到你要安装 Maven 的文件夹。

假设解压缩到文件夹：`D:\software\yiibai.com\apache-maven`

> 注意：在这一步，只是解压文件夹和文件，**不需要执行安装程序**（Maven 是绿色解压即用）。

下载时两个小建议：

- 优先选择 **bin** 包（已编译可直接运行），而不是 `src` 源码包；
- zip 包中的顶层目录就是 `apache-maven-<版本号>`，解压后建议保留版本号，便于后续并存多个版本和升级。

### 3. 添加 M2_HOME 和 MAVEN_HOME

添加 `M2_HOME` 和 `MAVEN_HOME` 环境变量到 Windows 环境变量，并将其指向你的 Maven 文件夹。

**`M2_HOME` 或 `MAVEN_HOME`**

> Maven 说只是添加 `M2_HOME`，但一些项目仍引用 Maven 的文件夹 `MAVEN_HOME`，因此，为了安全也把它添加进去。

历史上 Maven 2 使用 `M2_HOME`，Maven 3 使用 `MAVEN_HOME`；许多老项目的老脚本、老 IDE 配置仍在读 `M2_HOME`，所以两个都配上是最稳妥的做法。两个变量都指向同一个目录：

```text
M2_HOME    = D:\software\yiibai.com\apache-maven
MAVEN_HOME = D:\software\yiibai.com\apache-maven
```

### 4. 添加到环境变量 - PATH

更新 `PATH` 变量，添加 Maven 的 bin 文件夹到 `PATH` 的最后，如：`%M2_HOME%\bin`，这样就可以在命令中的任何目录下运行 Maven 命令了。

注意是追加**指向 bin 目录**，而不是 Maven 根目录。Windows 10 及以上建议用「新建」方式逐条添加，避免用分号拼接带来的空格问题。

### 5. 验证

完成上面的配置后，执行 `mvn -version` 验证（原文写作 `mvn –version`，注意命令行中应使用 ASCII 短横线 `-`）：

```bash
C:\Users\Administrator>mvn -version
Apache Maven 3.3.3 (7994120775791599e205a5524ec3e0dfe41d4a06; 2015-04-22T19:57:37+08:00)
Maven home: D:\software\yiibai.com\apache-maven
Java version: 1.8.0_40, vendor: Oracle Corporation
Java home: D:\Program Files\Java\jdk1.8.0_40
Default locale: zh_CN, platform encoding: GBK
OS name: "windows 7", version: "6.1", arch: "amd64", family: "dos"
```

**如果你看到类似消息，说明 Apache Maven 在 Windows 上已安装成功。**

这六行输出各自说明了什么，值得逐一读懂：

| 输出项 | 含义 | 排查价值 |
| --- | --- | --- |
| `Apache Maven 3.3.3 (...)` | Maven 版本 + 构建时间戳 | 确认生效的是不是你以为的版本 |
| `Maven home` | Maven 实际加载的安装目录 | 环境变量指错时一眼可见 |
| `Java version` / `vendor` | 运行时使用的 JDK 版本与厂商 | 版本不满足要求时这里会暴露 |
| `Java home` | 实际使用的 JDK 路径 | 判断 `JAVA_HOME` 是否被别的配置覆盖 |
| `Default locale` / `platform encoding` | 默认区域与平台编码 | 中文乱码、文件编码问题常看这里 |
| `OS name` / `arch` / `family` | 操作系统与架构 | 判断是否在 64 位环境运行 |

### Windows 上常见问题

- **`'mvn' 不是内部或外部命令`**：`PATH` 没加对，或修改环境变量后没有重新打开命令行窗口（已开的窗口不会自动刷新环境变量）。
- **指向了错误的 JDK**：`JAVA_HOME` 与 `Path` 里 `java` 的顺序不一致，必要时把 `%JAVA_HOME%\bin` 提到 `Path` 中其它 Java 条目之前。
- **权限问题**：不要把 Maven 解压到 `C:\Program Files` 下再尝试往里写仓库或插件，容易遇到权限拒绝。
- **GBK 平台编码**：中文 Windows 默认 GBK，控制台输出中文可能乱码；需要时可在 `MAVEN_OPTS` 中设置 `-Dfile.encoding=UTF-8`，但注意与具体 Maven/JDK 版本相关，以实际验证为准。

## 四、Linux 环境配置（原文第 6 步）

Linux 下同样是「解压 + 环境变量」，只是改为写 shell 配置：

```bash
# 1. 解压
tar -zxvf apache-maven-3.5.3-bin.tar.gz -C /home/

# 2. 配置环境变量（写入 ~/.bashrc 或 /etc/profile.d/maven.sh）
export MAVEN_HOME=/home/apache-maven-3.5.3
export PATH=$MAVEN_HOME/bin:$PATH

# 3. 使配置生效
source ~/.bashrc

# 4. 验证
mvn -version
```

要点：

- `PATH` 中写成 `$MAVEN_HOME/bin:$PATH`（**前置**），是为了保证新装的 Maven 优先于系统自带的老版本；这与 Windows 上「追加到 PATH 最后」的做法相反，是常见的版本覆盖陷阱。
- 变量名用 `MAVEN_HOME`；同样可以顺手补一个 `M2_HOME`，兼容老脚本。
- 多用户共用时可把配置写到 `/etc/profile.d/maven.sh`；只给自己用就写 `~/.bashrc`（bash）或 `~/.zshrc`（zsh）。
- 容器环境中通常不用手动配，而是在镜像构建时把 Maven 装进基础镜像，或直接使用官方 `maven:<版本>-<jdk>` 镜像。
- 也可用发行版包管理器安装（`apt install maven`、`yum install maven`），但版本往往偏旧，需要新版本时仍建议手动解压。

```mermaid
sequenceDiagram
    participant B as mvn 构建
    participant L as 本地仓库<br/>~/.m2/repository
    participant S as settings.xml 镜像
    participant C as Maven Central
    B->>L: 查找 GAV 构件
    alt 本地命中
        L-->>B: 直接使用（不走网络）
    else 本地 miss
        B->>S: 按 mirror 配置解析远端地址
        S->>C: 代理转发请求（配了镜像时）
        C-->>S: 返回 jar / pom
        S-->>B: 下载并校验
        B->>L: 写入本地仓库
    end
    Note over L,C: 之后同一构件全部命中本地，不再联网
```

图解说明：

- 本地仓库是**缓存也是离线包**：`~/.m2/repository` 里已有的构件永远优先，所以清空它等于强制全量重下。
- `settings.xml` 的镜像配置决定「miss 之后去哪儿拿」；配置位置在全局 `conf/settings.xml` 或用户 `~/.m2/settings.xml`，后者优先级更高。
- 下载慢或卡住时，先看是本地 miss 太多（首次构建）还是镜像不可达，用 `mvn -X` 能看到实际请求的仓库地址。

## 五、装完之后：本地仓库与 settings.xml

安装完成只是第一步，还有两处配置几乎每个国内开发者都会动：

**1. 本地仓库位置（local repository）**

默认在用户主目录下的 `.m2/repository`。C 盘空间紧张时可以改到其它盘：编辑 Maven 安装目录下 `conf/settings.xml`，找到 `<localRepository>`，例如改为 `D:\maven\repository`。也可以在命令行用 `-Dmaven.repo.local=...` 临时覆盖。

**2. 镜像仓库**

国内网络访问 Maven Central 可能不稳定，通常会配置镜像（详见「Maven<阿里云中央仓库>」一篇）。配置位置同样是 `conf/settings.xml`（全局）或 `~/.m2/settings.xml`（当前用户）。

**3. 版本校验**

```bash
mvn -v                  # 查看版本与 JDK 环境
mvn help:system         # 查看系统属性与生效的 settings（含本地仓库路径）
mvn -X -v               # 调试模式，排查启动与环境问题
```

> `mvn help:system`、`mvn -X` 等输出的具体字段随版本变化，以具体版本为准。

## 六、常见问题与注意事项

1. **不要把 Maven 解压到带空格或中文的路径**。虽然多数情况能跑，但部分插件和脚本对路径中的空格/非 ASCII 字符处理不佳，是潜在的坑。
2. **`M2_HOME` / `MAVEN_HOME` 不要指向 `bin`**。它们指向 Maven 根目录，`bin` 只出现在 `PATH` 里。
3. **多个 Maven 版本并存**。可以让环境变量指向某个版本，再用 `mvn -v` 确认；需要临时切换时直接用绝对路径调用，或者在 IDE 中单独指定 Maven 安装目录（IDE 常常自带一份 bundled Maven）。
4. **Maven 与 JDK 版本匹配**。新版 Maven 在老 JDK 上启动会直接报错，反过来老 Maven 跑在新 JDK 上也可能因字节码或模块系统问题失败。
5. **`mvn -version` 用 ASCII 减号**。笔记原文中的 `mvn –version` 是排版替换后的破折号，直接复制进终端会报错。
6. **首次执行命令会下载插件**。第一次 `mvn clean package` 往往很慢，是因为 Maven 要从远程仓库下载默认插件与依赖，属于正常现象；离线环境需提前准备本地仓库。
7. **升级 Maven 不会影响已有的本地仓库**，但新版本可能使用不同的默认插件版本，升级后建议重新验证构建。

## 七、补充：安装后的初始化与目录结构

### 7.1 Maven 安装目录里有什么

解压后的 Maven 目录结构（各版本大体一致，具体以实际包为准）：

```text
apache-maven/
├── bin/            ← 启动脚本：mvn、mvnDebug、mvn.cmd（Windows）
├── boot/           ← 启动所需的类加载器相关 jar
├── conf/           ← 全局配置：settings.xml、toolchains.xml、logging 配置
├── lib/            ← Maven 自身运行所需的 jar 与第三方库
└── LICENSE、NOTICE、README.txt
```

理解它的意义：

- **`conf/settings.xml` 是全局配置**，对该机器上所有用户生效；`~/.m2/settings.xml` 是当前用户配置，二者会合并；
- **`mvnDebug`** 是带调试参数的启动脚本（等待远程调试器连接），排查 Maven 自身问题时使用；
- **`lib/` 不要随意改动**，往里塞 jar 属于「污染 Maven 自身 classpath」，升级时会被覆盖，且可能引发难以定位的冲突。

### 7.2 首次使用前的初始化

装好之后建议按下面的顺序做一次初始化，避免第一次构建时集中下载一堆插件：

```bash
# 1. 确认环境
mvn -version

# 2. 查看生效的 settings 与本地仓库位置
mvn help:effective-settings

# 3. 预热本地仓库：下载常用生命周期插件（clean/compiler/surefire/jar/install）
mvn -q -B org.apache.maven.plugins:maven-help-plugin:help

# 4. 用一个最小项目验证完整生命周期
mvn archetype:generate -DgroupId=com.xtpeach -DartifactId=hello-maven \
    -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
cd hello-maven
mvn clean package
```

说明：

- `-q`（quiet）只输出错误与必要信息，`-B`（batch mode）关闭交互式输出，CI 上几乎必用；
- `archetype:generate` 是创建项目骨架的官方方式，命令参数与可用的 `archetype` 随插件版本变化，**以具体版本为准**；
- 如果执行 `mvn clean package` 成功并看到 `BUILD SUCCESS`，说明 JDK、环境变量、本地仓库与远程仓库整条链路都已打通。

### 7.3 卸载与多版本切换

Maven 没有「卸载程序」：删除解压目录、清掉 `M2_HOME`/`MAVEN_HOME`/`PATH` 中对应条目即可。保留多版本时，推荐做法是：

```bash
# Linux：把各版本放在统一目录，用软链接切换
ls /opt/maven/
# apache-maven-3.6.3  apache-maven-3.8.8  apache-maven-3.9.6
ln -sfn /opt/maven/apache-maven-3.9.6 /opt/maven/current
export MAVEN_HOME=/opt/maven/current
export PATH=$MAVEN_HOME/bin:$PATH
```

Windows 上可以用「环境变量指向不同目录」或写一个切换脚本；切换后务必用 `mvn -version` 确认实际生效的是哪个版本（注意 IDE 可能仍在使用它自己绑定的 Maven 安装目录，需要在 IDE 设置里单独调整）。

```mermaid
flowchart TB
    subgraph CLI["命令行环境"]
        C1[系统 PATH 里的 mvn]
        C2[conf/settings.xml 或 ~/.m2/settings.xml]
        C3[JAVA_HOME 指向的 JDK]
    end
    subgraph IDE["IDE 环境（可能完全不同）"]
        I1[bundled Maven 或手动指定的安装目录]
        I2[IDE 设置里选的 settings 文件]
        I3[项目 SDK / 模块编译级别]
    end
    CLI -.->|必须逐项对齐| IDE
    C1 --- I1
    C2 --- I2
    C3 --- I3
```

图解说明：

- 「命令行能编译、IDE 报错」的根因几乎都在这张图里：同一台机器上存在**两套 Maven + 两份 settings + 两个 JDK**。
- 三个变量只要有一个不同，构建结果就可能不同；排查时先在 IDE 设置页确认它实际用的 Maven 目录与 settings 路径。
- 最省事的收口方式是项目里带 **Maven Wrapper（`mvnw`）**，让本地与 CI 都用同一版本，绕开全局安装的差异。

## 八、补充：IDE 与命令行环境的一致性

很多「命令行能构建、IDE 里报错」或反之的问题，根源都是**两套 Maven 环境不一致**。需要重点核对的项：

1. **Maven 安装目录**：IDE（IntelliJ IDEA、Eclipse）常自带一份 Maven，默认不使用你手动安装的版本。应在 IDE 设置中显式指定 `MAVEN_HOME`，并确认「Use Maven wrapper」等选项的状态（选项名称以具体 IDE 版本为准）。
2. **settings.xml**：IDE 使用的 settings 文件可能不是你改的那份。IDE 配置页一般会显示当前使用的 settings 路径与本地仓库路径。
3. **JDK**：IDE 项目的 SDK / 模块编译级别必须与命令行一致，否则会出现「IDE 编译通过、`mvn package` 失败」或反之。
4. **编码**：项目应统一使用 UTF-8（`project.build.sourceEncoding`），避免 Windows 默认 GBK 平台编码导致的编译乱码与资源文件问题。
5. **Maven Wrapper**：现代项目常用 `mvnw`/`mvnw.cmd` 固定 Maven 版本，使本地与 CI 使用同一版本。若仓库中提供了 wrapper，建议直接使用它而不是全局 Maven。

### 环境变量的作用域

- 在 Windows「系统变量」中配置：对所有用户生效，需要管理员权限；
- 在「用户变量」中配置：只对当前用户生效，权限要求低，个人开发推荐；
- 修改后必须**重新打开**命令行窗口；已在运行的 IDE、终端都不会自动刷新；
- 若机器上有多个 JDK/Maven，变量名冲突时以 `Path` 中的顺序决定谁先生效，排错时用 `where mvn`、`where java`（Windows）或 `which mvn`（Linux）确认实际执行的是哪个文件。

## 九、补充：其它安装方式

除「官网下载解压」外，还有几种常见途径，各自的取舍如下：

- **包管理器**（`apt install maven`、`yum install maven`、`brew install maven`）：一条命令装好，但版本通常滞后于官方，且可能绑定发行版自带的 JDK；需要新版本时不建议使用。
- **容器镜像**：使用官方 `maven:<版本>-<jdk>` 镜像，CI 与本地环境天然一致，是现代流水线的主流做法；镜像体积与 JDK 版本的对应关系以官方标签为准。
- **版本管理器**（如 SDKMAN）：可在同一台机器上方便地安装与切换多个 Maven/JDK 版本，适合需要同时维护新老项目的开发者。
- **Maven Wrapper**（`mvnw`）：不是「安装」，而是随项目仓库提交的一组脚本，按项目指定版本下载并使用 Maven，能彻底消除「机器上 Maven 版本不一致」的问题，团队协作推荐。

无论采用哪种方式，最后都要用 `mvn -version` 确认版本、Maven home、Java home 三者符合预期。

## 十、小结

安装 Maven 的完整流程可以概括为五步：

1. **装 JDK 并配置 `JAVA_HOME`**（Maven 运行的前提）；
2. **下载并解压** `apache-maven-<版本>-bin.zip` 到目标目录，无需安装程序；
3. **配置 `M2_HOME` 与 `MAVEN_HOME`**，两者指向 Maven 根目录，同时配置是为了兼容老项目；
4. **把 `%M2_HOME%\bin` 加入 `PATH`**（Windows 追加到末尾，Linux 前置到开头）；
5. **执行 `mvn -version` 验证**，逐行核对 Maven 版本、Maven home、Java version/Java home、平台编码。

Linux 下对应 `export MAVEN_HOME=...` 与 `export PATH=$MAVEN_HOME/bin:$PATH`，再用 `source` 生效。装好后通常还要配置本地仓库位置与镜像仓库，并确认 Maven 与 JDK 的版本搭配符合要求——一切版本敏感行为以具体版本为准。

```mermaid
mindmap
  root((Maven 安装))
    前置
      装 JDK
      配 JAVA_HOME
      版本匹配以官方说明为准
    Windows
      解压 bin 包
      M2_HOME + MAVEN_HOME
      PATH 追加 bin
      重开命令行
      mvn -version 验证
    Linux
      tar 解压
      export MAVEN_HOME
      PATH 前置
      source 生效
    装完之后
      本地仓库位置
      镜像仓库
      help:system 核对
    排错
      不是内部或外部命令
      指向错误的 JDK
      路径含空格中文
      IDE 与命令行不一致
```

图解说明：

- 整篇笔记可以压缩成这张图：前置 → Windows/Linux 两条安装路径 → 装完后的仓库配置 → 排错清单。
- 左右两条安装路径的差别只有一处值得记：Windows 把 `bin` **追加**到 `PATH` 末尾，Linux **前置**到开头以覆盖系统老版本。
- 排错分支里的四条几乎覆盖了 90% 的安装失败场景，遇到问题按顺序对一遍即可。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
