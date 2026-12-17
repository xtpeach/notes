---
title: Gradle环境变量配置
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Gradle环境变量配置

> **一句话**：Gradle 环境变量只解决「找得到」——`GRADLE_HOME` 指向解压根目录、`GRADLE_USER_HOME` 指向缓存仓库、`bin` 进 `Path`；构建行为本身由 `gradle.properties` 与 init 脚本决定。

Gradle环境变量配置

Windows

GRADLE_HOME

D:\gradle-6.2.2

GRADLE_USER_HOME

D:\gradle-repository

Linux or Mac OS

export PATH=$PATH:/opt/gradle/gradle-5.2.1/bin

## 一、背景与两个核心变量

Gradle 是「绿色软件」——解压即用，不写注册表、不需要安装器。但要让它在任意目录下都能直接敲 `gradle` 命令，并把下载的依赖放到指定位置，就需要配置环境变量。实践中涉及两个变量：

| 变量 | 作用 | 是否必需 |
| --- | --- | --- |
| `GRADLE_HOME` | 指向 Gradle **安装目录**（解压后的根目录，里面有 `bin/`、`lib/`） | 可选（部分脚本/IDE 会读取），但建议设置 |
| `GRADLE_USER_HOME` | 指向 Gradle 的**用户目录**（缓存、依赖、init 脚本、Wrapper 发行包都放这里） | 可选，默认 `~/.gradle` |

要点：

- **`GRADLE_HOME` 指向安装包，指向「解压根目录」，不是 `bin` 目录。** 常见错误是写成 `D:\gradle-6.2.2\bin`。
- **`GRADLE_USER_HOME` 指向「仓库/缓存目录」，用来把 C 盘或用户目录里的缓存搬家。** 很多人把依赖仓库和本地 Maven 仓库混为一谈，需要区分：
  - Gradle 依赖缓存默认在 `GRADLE_USER_HOME/caches/` 下；
  - 如果使用 `mavenLocal()`，那读取的是 Maven 的本地仓库 `~/.m2/repository`（可用 `MAVEN_HOME`/`settings.xml` 另行配置），两者不是同一个地方。
- 把 `GRADLE_USER_HOME` 指向独立盘符（如 `D:\gradle-repository`）是 Windows 上的常见做法，可以避免 C 盘被依赖缓存占满。

`PATH` 是让命令行能找到可执行文件：`gradle` / `gradle.bat` 位于 `%GRADLE_HOME%\bin`（Windows）或 `$GRADLE_HOME/bin`（Unix）。

### 三个变量的分工（一张图看清）

```mermaid
flowchart TD
    A[在任意目录敲 gradle build] --> B{PATH 里有 bin 吗?}
    B -->|没有| B1[command not found<br/>where/which 查不到]
    B -->|有| C[启动脚本 gradle / gradle.bat]
    C --> D{脚本怎么定位安装目录?}
    D -->|读 GRADLE_HOME| E[GRADLE_HOME=D:\gradle-6.2.2<br/>必须指向解压根目录]
    D -->|脚本自身位置推导| E2[Wrapper 场景<br/>不受环境变量影响]
    E --> F{缓存/依赖写到哪里?}
    F -->|读 GRADLE_USER_HOME| G[GRADLE_USER_HOME=D:\gradle-repository]
    F -->|未设置| G2[默认 ~/.gradle<br/>通常在 C 盘]
    G --> H[caches/ 依赖缓存<br/>daemon/ 守护进程<br/>wrapper/dists/ 发行包<br/>init.d/ 全局初始化脚本]
    G2 --> H
    C --> I{运行需要 JVM}
    I --> J[JAVA_HOME 指向 JDK 根目录]
```

图解说明：

- 三个变量各管一段：`PATH` 管「能不能敲命令」，`GRADLE_HOME` 管「用哪套安装包」，`GRADLE_USER_HOME` 管「缓存写到哪」。
- `GRADLE_HOME` 与 `PATH` 必须配套修改——只改一个就会出现「`gradle` 找不到」或「版本没切换」。
- 走 Gradle Wrapper 时，发行版由项目里的 `gradle-wrapper.properties` 决定，环境变量基本不参与，这也是团队协作推荐 Wrapper 的原因。

### `GRADLE_USER_HOME` 里到底放什么

```text
GRADLE_USER_HOME（例如 D:\gradle-repository）
├── caches/                     依赖缓存与元数据
│   ├── modules-2/              解析后的依赖（按 group/artifact/version 分层）
│   ├── <gradle-version>/       脚本编译缓存、构建缓存条目
│   └── journal-1/              文件快照与变更日志（增量构建依据）
├── daemon/                     守护进程日志与注册信息
├── wrapper/dists/              Wrapper 自动下载的 Gradle 发行包
├── notifications/              构建通知（init 脚本可写）
├── init.d/*.gradle             全局初始化脚本（每个构建开始时执行）
└── gradle.properties           全局配置（优先级低于项目级同名文件）

对比：Maven 的本地仓库 ~/.m2/repository —— 与 Gradle 缓存是两套目录，
     只有在 build.gradle 里显式写了 mavenLocal() 才会去读它。
```

图解说明：

- `caches/modules-2/` 是「依赖仓库」的真实位置，删掉它等于清空依赖缓存，下次构建要重新下载。
- `wrapper/dists/` 存的是 Wrapper 拉下来的 Gradle 发行包，内网环境可以预先把它放进去实现离线首次构建。
- `init.d/*.gradle` 是统一改仓库地址、注入版本号的最常用位置，属于「机器级」配置，不进版本库。

## 二、Windows 配置

### 1. 界面方式

1. 右键「此电脑」→ 属性 → 高级系统设置 → 环境变量；
2. 在「用户变量」（只对当前用户生效，推荐）或「系统变量」（对所有用户生效）里新建：
   - 变量名 `GRADLE_HOME`，变量值 `D:\gradle-6.2.2`（换成你实际解压的版本目录）；
   - 变量名 `GRADLE_USER_HOME`，变量值 `D:\gradle-repository`;
3. 编辑 `Path`，新增一条 `%GRADLE_HOME%\bin`;
4. **确定保存后必须重新打开** CMD / PowerShell / IDE 终端，旧窗口不会读到新变量。

注意：用户变量与系统变量同名时，用户变量优先；`Path` 中 `%GRADLE_HOME%\bin` 必须写成变量引用形式才能随版本目录变化自动生效。

### 2. 命令行方式（PowerShell / CMD）

```powershell
# 永久写入「用户级」环境变量（PowerShell）
[Environment]::SetEnvironmentVariable("GRADLE_HOME", "D:\gradle-6.2.2", "User")
[Environment]::SetEnvironmentVariable("GRADLE_USER_HOME", "D:\gradle-repository", "User")

# Path 追加（注意是追加，不能覆盖原有内容）
$p = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$p;%GRADLE_HOME%\bin", "User")
```

```cmd
REM CMD 下用 setx（注意 setx 有长度截断风险，超长 Path 慎用）
setx GRADLE_HOME "D:\gradle-6.2.2"
setx GRADLE_USER_HOME "D:\gradle-repository"
```

`setx` 的坑：它会**覆盖**变量而非追加，且对超过约 1024 字符的 `Path` 会被截断，所以**改 Path 优先用界面或 PowerShell 的追加写法**，不要直接 `setx Path ...`。

### 3. 验证

```cmd
echo %GRADLE_HOME%
echo %GRADLE_USER_HOME%
where gradle
gradle -v
```

输出说明：

- `echo %GRADLE_HOME%` 应打印 `D:\gradle-6.2.2`；若原样打印 `%GRADLE_HOME%` 说明变量未生效（新开窗口再试）。
- `where gradle` 打印可执行文件的完整路径，例如 `D:\gradle-6.2.2\bin\gradle.bat`；若提示找不到，检查 `Path`。
- `gradle -v` 打印版本、JVM、OS 信息；同时会显示 `Gradle user home` 相关路径，可用来确认 `GRADLE_USER_HOME` 是否生效。

## 三、Linux / macOS 配置

Unix 下不常用 `GRADLE_HOME`（因为直接把 `bin` 加进 `PATH` 就能用），但设上更利于脚本引用。原笔记给出的写法是：

```bash
export PATH=$PATH:/opt/gradle/gradle-5.2.1/bin
```

这是**临时生效**（只对当前 shell 会话有效）。要永久生效，需要写进 shell 配置文件：

```bash
# ~/.bashrc（bash）或 ~/.zshrc（zsh）
export GRADLE_HOME=/opt/gradle/gradle-5.2.1
export GRADLE_USER_HOME=$HOME/.gradle
export PATH=$PATH:$GRADLE_HOME/bin
```

```bash
# 写入后立即生效
source ~/.bashrc
# 验证
echo $GRADLE_HOME
which gradle
gradle -v
```

其他注意点：

- 放在 `/opt` 下通常需要 `sudo` 解压；用 `sudo chown -R $(whoami) /opt/gradle-5.2.1` 把目录归属改成当前用户，避免更新时权限报错。
- macOS 用 Homebrew 安装时（`brew install gradle`）通常已自动链接到 `/usr/local/bin`，无需再手工配 `PATH`。
- 用 SDKMAN 安装时不要手工设 `GRADLE_HOME`（SDKMAN 会自动管理），否则切版本会失效。
- 全局 init 脚本放在 `$GRADLE_USER_HOME/init.d/*.gradle`，所有构建都会执行，常用于统一配置内部仓库。

## 四、IDEA / Android Studio 中的环境变量

IDE 可能不继承你在终端里设置的环境变量（尤其在 Windows/macOS 的 GUI 应用场景）。如果 IDE 内构建用的 Gradle 找不到或用了错误版本：

- 使用 **Gradle Wrapper**（推荐）时，IDE 会读取项目里的 `gradle/wrapper/gradle-wrapper.properties`，与环境变量无关，最省事；
- 使用 **local installation** 时，需要在 `Settings → Build, Execution, Deployment → Build Tools → Gradle` 中把 Gradle 路径指到解压目录（或让 IDE 使用 `GRADLE_HOME`）；
- `Gradle user home` 一栏也可以在这里改，效果等同 `GRADLE_USER_HOME`。

## 五、典型示例：从零配置并跑通一次构建

```bash
# 1. Linux：解压并设置环境变量
sudo unzip -d /opt gradle-5.2.1-bin.zip
sudo chown -R $(whoami) /opt/gradle-5.2.1
echo 'export PATH=$PATH:/opt/gradle/gradle-5.2.1/bin' >> ~/.bashrc
source ~/.bashrc

# 2. 验证版本
gradle -v
# 输出示例：Gradle 5.2.1 / JVM ... / OS ...

# 3. 初始化一个 Java 项目
mkdir demo && cd demo
gradle init --type java-application
# 交互式选择后生成 build.gradle、settings.gradle、src/ 等

# 4. 构建
gradle build
# 输出示例：
# > Task :compileJava
# > Task :processResources NO-SOURCE
# > Task :classes
# > Task :jar
# > Task :assemble
# > Task :compileTestJava
# > Task :test
# > Task :build
# BUILD SUCCESSFUL in 3s
```

`BUILD SUCCESSFUL` 表示全部任务成功；`BUILD FAILED` 时向上翻看 `> Task :xxx FAILED` 的位置，那里是真正失败的第一个任务。

Windows 上把上面命令换成 `gradle.bat` 或 `gradlew.bat`，其余流程一致。

## 六、常见问题与注意事项

1. **`gradle` 命令找不到**：99% 是 `Path` 没加 `bin` 目录，或窗口没重开；用 `where gradle` / `which gradle` 定位。
2. **`GRADLE_HOME` 指到了 `bin`**：导致 `%GRADLE_HOME%\bin` 变成 `...\bin\bin`，必然找不到。
3. **改了变量但没生效**：必须新开终端；IDE 需要重启。CMD 中可用 `set GRADLE` 查看当前会话可见的变量。
4. **依赖下到 C 盘**：设置 `GRADLE_USER_HOME`（如 `D:\gradle-repository`）并迁移旧缓存；迁移后如果构建报「缓存损坏」，删掉新目录下的 `caches/` 让其重建。
5. **`GRADLE_USER_HOME` 指向的目录权限不足**：会报无法写入缓存；在 Unix 下检查目录属主，Windows 下检查当前用户是否有写权限。
6. **`setx` 截断 Path**：改 Path 不要用 `setx`，用界面或 PowerShell 追加。
7. **多版本共存**：改 `GRADLE_HOME` 与 `Path` 只能「整体切换」；项目级差异请用 Wrapper，机器级多版本用 SDKMAN。
8. **代理/内网**：环境变量只解决「路径」问题，拉依赖还需要在 `build.gradle` 的 `repositories {}` 或 init 脚本里配置内部仓库地址，并配置 `gradle.properties` 的代理参数（`systemProp.http.proxyHost` 等）。具体键名以对应 Gradle 版本的说明为准。

## 七、配套变量：`JAVA_HOME`、`GRADLE_OPTS` 与 `gradle.properties`

### 1. `JAVA_HOME`（Gradle 的前置依赖）

Gradle 本身跑在 JVM 上，所以 `JAVA_HOME` 必须正确：

```bash
# Linux / macOS
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
export PATH=$PATH:$JAVA_HOME/bin:$GRADLE_HOME/bin

# Windows
JAVA_HOME=C:\Program Files\Java\jdk-17
```

- `JAVA_HOME` 指向 **JDK 根目录**（含 `bin/javac`），不是 `bin`，也不是 `jre`；
- 若机器上有多套 JDK，建议用 `JAVA_HOME` + `PATH` 引用，保证 Gradle、Maven、IDE 使用同一套；
- 若 Gradle 启动报「Could not determine java version」或「Unsupported class file major version」，通常就是 `JAVA_HOME` 指向的 JDK 与该 Gradle 版本不兼容。

### 2. `GRADLE_OPTS`（给 Gradle 自身 JVM 的参数）

注意区分两种 JVM 参数：

| 参数位置 | 作用对象 |
| --- | --- |
| `GRADLE_OPTS` | **Gradle 自身进程**（构建工具自己的 JVM） |
| `org.gradle.jvmargs`（`gradle.properties`） | 守护进程（Daemon）的 JVM 参数，效果与 `GRADLE_OPTS` 类似但更规范 |
| `test { jvmArgs ... }` / `application { applicationDefaultJvmArgs }` | **被构建的应用/测试进程** |

```bash
export GRADLE_OPTS="-Xmx2g -Dfile.encoding=UTF-8"
```

大工程构建慢时，适当加大 Gradle 守护进程的堆（常见做法是在 `gradle.properties` 里写 `org.gradle.jvmargs=-Xmx2g -XX:MaxMetaspaceSize=512m`）。**具体键名与含义以对应 Gradle 版本为准。**

### 3. `gradle.properties` 与 init 脚本

环境变量解决「找得到」，而构建行为更多由配置文件决定：

- `GRADLE_USER_HOME/gradle.properties`：**全局**配置（对当前用户所有构建生效）；
- 项目根目录 `gradle.properties`：**项目级**配置，优先级高于全局；
- `GRADLE_USER_HOME/init.d/*.gradle`：**全局初始化脚本**，在每个构建开始时执行，常用于统一替换仓库地址、注入版本号、禁用某项检查。

配置来源的优先级（从低到高，越靠下越能覆盖上面）：

```mermaid
flowchart TD
    A[GRADLE_USER_HOME/gradle.properties<br/>用户级全局] --> B[项目根目录 gradle.properties<br/>项目级]
    B --> C[GRADLE_USER_HOME/init.d/*.gradle<br/>全局初始化脚本，可改写仓库与版本]
    C --> D[命令行 -Dkey=value / -g -p<br/>本次执行临时覆盖]
    D --> E[最终生效配置]
    F[环境变量 GRADLE_OPTS<br/>只影响 Gradle 自身 JVM 内存参数] -.不覆盖配置项.-> E
    G[被构建应用的 test.jvmArgs<br/>applicationDefaultJvmArgs] -.另一个进程.-> H[应用/测试 JVM]
```

图解说明：

- 环境变量解决「找得到」，`gradle.properties` 与 init 脚本解决「怎么构建」，两者不是替代关系。
- init 脚本在**每个构建开始时**执行，因此它能改写项目里已经声明的仓库地址——这是内网统一替换镜像的标准做法。
- 命令行参数优先级最高，排查「到底用的是哪套配置」时，用 `-g` / `-p` / `-D` 临时覆盖是最快的手段。

示例（`gradle.properties`）：

```properties
org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
```

这些键名在不同版本间基本稳定，但**新增/废弃项请以具体版本文档为准**；不要把仓库账号密码写进版本库，必要时用环境变量注入（`System.getenv("REPO_USER")`）。

## 八、不同环境下的设置方式

先看一张「变量从哪来」的对照图，再看各环境的具体写法：

```mermaid
flowchart LR
    subgraph W[Windows 桌面]
        W1[注册表 HKCU/HKLM<br/>Environment] --> W2[新开的 CMD/PowerShell]
        W1 -.已启动进程不刷新.-> W3[旧窗口 / 未重启的 IDE]
    end
    subgraph U[Linux / macOS]
        U1[~/.bashrc 或 ~/.zshrc] --> U2[之后启动的交互式 shell]
        U1 -.读不到.-> U3[双击启动的 GUI 应用<br/>如 IDEA]
    end
    subgraph C[CI / 容器]
        C1[流水线 env / Dockerfile ENV] --> C2[构建进程<br/>最可控]
    end
    W2 --> G[gradle 构建]
    U2 --> G
    U3 --> G2[改用 Wrapper 或 IDE 指定路径]
    G2 --> G
    C2 --> G
```

图解说明：

- 三类环境里，**CI/容器最可控**（显式声明，不依赖任何用户配置）；**GUI 应用最容易漏**（不经过 shell，读不到 `~/.bashrc`）。
- Windows 的坑在「进程启动时拷贝环境快照」，所以改完必须新开窗口；Unix 的坑在「写错配置文件」，交互式 shell 与登录 shell 加载的文件不同。
- 凡是「终端能用、IDE 不行」，基本都可以用 Gradle Wrapper 一次性绕开。


### 1. CI（Jenkins / GitLab CI / GitHub Actions）

CI 里通常不写「系统环境变量」，而是在流水线里声明：

```yaml
# GitHub Actions 片段（示意）
env:
  JAVA_HOME: /opt/jdk-17
  GRADLE_USER_HOME: ${{ github.workspace }}/.gradle
steps:
  - uses: actions/checkout@v4
  - run: ./gradlew build
```

要点：

- 把 `GRADLE_USER_HOME` 指到工作区并做**缓存**，能显著缩短后续构建时间；
- 构建用 `./gradlew` 而不是系统 `gradle`，保证与开发机一致；
- CI 上建议关掉守护进程（`-Dorg.gradle.daemon=false`）或允许它常驻，视 Runner 类型而定（以具体版本参数为准）。

### 2. Docker / 容器

容器里不要依赖交互式 shell 的 `~/.bashrc`，应在镜像或启动命令里显式声明：

```dockerfile
ENV JAVA_HOME=/opt/jdk-17 \
    GRADLE_HOME=/opt/gradle-8.5 \
    GRADLE_USER_HOME=/home/gradle/.gradle
ENV PATH=$JAVA_HOME/bin:$GRADLE_HOME/bin:$PATH
```

再配合把 `GRADLE_USER_HOME` 挂成卷（或用 `--mount=type=cache`），依赖就不会每次重建镜像时重下。

### 3. WSL

Windows 上的 WSL 与宿主 Windows 是两个环境：**环境变量不会自动互通**。在 WSL 里使用 Gradle 时，需要在 WSL 发行版内单独安装并配置（`~/.bashrc`），同时注意文件系统差异——把工程放在 WSL 的 Linux 文件系统（如 `~/project`）通常比放在 `/mnt/d/...` 构建更快。

### 4. macOS 的特殊性

macOS 的 GUI 应用（IDEA）启动时不加载 `~/.bashrc`/`~/.zshrc`，所以在终端里能用的 `gradle`，IDE 里可能找不到。解决方式：改用 Wrapper，或在 IDE 的 Gradle 设置里直接指定本地安装路径。

## 九、迁移缓存目录的完整步骤（Windows 示例）

把默认的 `C:\Users\<用户>\.gradle` 迁到 `D:\gradle-repository`：

1. 关闭所有 IDE 与正在运行的 Gradle 构建（先在任务管理器里确认没有 `java.exe` 守护进程）；
2. 复制（而非剪切）`C:\Users\<用户>\.gradle` 到 `D:\gradle-repository`；
3. 设置用户环境变量 `GRADLE_USER_HOME=D:\gradle-repository`；
4. 新开终端执行 `gradle -v`，确认 `Gradle user home` 指向新目录；
5. 跑一次 `gradle build` 验证依赖可用；确认无误后再删除旧目录。

如果迁移后构建报缓存损坏，删除新目录下的 `caches/` 子目录让其重建即可。

## 十、常见问题与注意事项（补充）

- **变量名大小写**：Windows 上环境变量名不区分大小写，但 Unix 上区分，脚本里请严格写 `GRADLE_HOME`；
- **`Path` 顺序**：多个工具都提供 `java`/`gradle` 时，`Path` 中靠前的目录优先；排查时用 `where`（Windows）/ `which`（Unix）确认实际命中哪个；
- **不要把 `GRADLE_USER_HOME` 指向网络盘**：缓存读写频繁，网络盘会显著拖慢构建，还可能因文件锁问题报错；
- **不要放在 OneDrive/网盘同步目录**：同步进程会抢占文件、产生大量 IO，同步冲突还可能损坏缓存；
- **不要用中文路径**：历史版本的启动脚本对非 ASCII 路径兼容性较差，容易出现难以定位的编码问题；
- **环境变量不会让「已打开的 IDE」生效**：改完后重启 IDE；
- **只改 `GRADLE_HOME` 不改 `Path`**：`gradle` 仍找不到；两者必须配套修改。

## 十一、配置完成后的自检清单

配完环境变量，建议按下面的清单逐项确认（每一步都能给出明确结论）：

```bash
# 1. 变量是否可见
echo $GRADLE_HOME        # Linux / macOS   |   echo %GRADLE_HOME%   （Windows CMD）
echo $GRADLE_USER_HOME

# 2. 可执行文件是否命中预期目录
which gradle             # Linux / macOS   |   where gradle         （Windows CMD）
ls -l $(which gradle)    # 确认软链接指向的版本目录

# 3. 版本与 JVM 是否正确
gradle -v                # 输出中的 Gradle 版本、JVM 版本、OS、Gradle user home

# 4. 缓存目录是否开始写入
ls $GRADLE_USER_HOME     # 首次构建后应出现 caches/、daemon/、wrapper/ 等目录
```

判定标准：

- 第 1、2 步输出为空或报错 → 变量/`Path` 未生效，重开终端或重新检查拼写；
- 第 3 步 `Gradle user home` 不是你设的目录 → `GRADLE_USER_HOME` 未生效，或被 IDE/脚本里的其他配置覆盖；
- 第 4 步目录为空 → 还没跑过任何构建，或者缓存被写到别处（检查是否有用 `-g` 命令行参数或 `gradle.properties` 覆盖）。

命令行也可以临时覆盖这些变量，而不改系统配置：

```bash
# 临时指定用户目录（只影响本次执行）
gradle -g /tmp/gradle-home build

# 临时指定 Gradle 发行版目录（仅在未使用 Wrapper 时有意义）
/opt/gradle/gradle-5.2.1/bin/gradle -p ./my-project build
```

`-g`（`--gradle-user-home`）与 `-p`（`--project-dir`）是排查「到底用的是哪套配置」时最实用的两个开关，**具体参数名以对应版本为准**。

## 十二、常见现象与根因对照

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| `gradle` 命令不存在 | `Path` 未包含 `bin` 目录 | 追加 `%GRADLE_HOME%\bin` 或 `$GRADLE_HOME/bin` |
| `JAVA_HOME` 相关报错 | 未设置或指向 `bin` / `jre` | 指向 JDK 根目录并重开终端 |
| 版本没切换 | 只改了 `Path`，没改 `GRADLE_HOME` | 两者必须同步修改 |
| 依赖还是下到 C 盘 | `GRADLE_USER_HOME` 未生效或被覆盖 | 检查变量、IDE 设置与 `-g` 参数 |
| 构建报缓存损坏 | 缓存目录迁移/磁盘异常 | 删除 `caches/` 后重建 |
| IDE 里找不到 gradle | GUI 应用不读取 shell 配置 | 改用 Wrapper 或在 IDE 设置中指定路径 |
| CI 上每次都重下依赖 | 未持久化 `GRADLE_USER_HOME` | 做缓存目录挂载/缓存 |
| WSL 里构建很慢 | 工程放在 `/mnt/c`、`/mnt/d` 下 | 迁到 WSL 本地文件系统 |

## 十三、环境变量的生效机制（为什么改完不生效）

理解机制能省掉大量「我明明配了」的困惑：

- **Windows**：环境变量持久化在注册表中（用户级 `HKCU\Environment`，系统级 `HKLM\...\Session Manager\Environment`）。修改后系统会广播 `WM_SETTINGCHANGE` 消息，**已经运行的进程不会自动更新自己的环境块**——它们在启动时拷贝了一份快照。所以改完必须新开 CMD/PowerShell，IDE 也要重启。
- **Unix shell**：变量是进程属性，`export` 只影响当前 shell 及其子进程。写在 `~/.bashrc` / `~/.zshrc` 里，只有**之后启动的交互式 shell** 才会加载；`~/.bash_profile` / `~/.profile` 一般在登录时加载一次。因此「终端里能用、但非登录 shell 的脚本里用不了」这类问题，通常是写错了文件。
- **GUI 应用**：在 macOS/Linux 上，双击启动的 GUI 程序不一定经过 shell，因此读不到 shell 配置里的变量；这是「终端能用、IDE 不行」的根因。
- **CI / 容器**：变量由流水线或镜像显式声明，不依赖任何用户配置文件，反而最可控。

排查顺序建议：**先确认变量是否可见（`echo`）→ 再确认命令命中哪个文件（`which`/`where`）→ 再确认该文件的版本（`gradle -v`）→ 最后确认缓存目录（`GRADLE_USER_HOME`）**。四步走完，绝大多数环境问题都能定位。

Windows 上「改完不生效」的时间线：

```mermaid
sequenceDiagram
    participant U as 用户
    participant R as 注册表 Environment
    participant O as 已打开的 CMD / IDE
    participant N as 新开的 CMD
    U->>R: 图形界面或 setx 写入 GRADLE_HOME
    R-->>O: 广播 WM_SETTINGCHANGE
    Note over O: 忽略！进程启动时已拷贝环境快照<br/>echo %GRADLE_HOME% 仍为空
    U->>N: 重新打开终端 / 重启 IDE
    N->>R: 启动时读取最新环境块
    R-->>N: GRADLE_HOME / GRADLE_USER_HOME / Path
    N->>N: where gradle 命中 %GRADLE_HOME%\bin
    N-->>U: gradle -v 输出正确版本与 user home
```

图解说明：

- Windows 进程的环境块是**启动时的一份快照**，系统广播的 `WM_SETTINGCHANGE` 只是通知，不会强制已运行进程刷新。
- 所以「改了没生效」几乎总是「新开窗口 / 重启 IDE」没做，而不是配置写错。
- Unix 上对应的是「`export` 只影响当前 shell 及子进程」，写进配置文件后同样只有**之后启动**的 shell 才会加载。

四步排查法的判定路径：

```mermaid
flowchart TD
    A[gradle 行为不符合预期] --> B{1. echo 变量有值吗?}
    B -->|无| B1[变量未生效<br/>新开终端 / 检查拼写 / 写错文件]
    B -->|有| C{2. where/which 命中预期目录?}
    C -->|否| C1[Path 顺序或条目有问题<br/>把 %GRADLE_HOME%\bin 提前]
    C -->|是| D{3. gradle -v 版本与 JVM 正确?}
    D -->|否| D1[JAVA_HOME 与 Gradle 版本不兼容<br/>或 Path 里另一个 gradle 抢先]
    D -->|是| E{4. Gradle user home 是你设的目录?}
    E -->|否| E1[被 IDE 设置 / -g 参数 / gradle.properties 覆盖]
    E -->|是| F[环境变量没问题<br/>去看依赖仓库与网络配置]
```

图解说明：

- 四步是一条**单向收敛**的链路：上一步不通过就不要看下一步，否则会在错误的层面浪费时间。
- 第 3 步是分水岭：版本或 JVM 不对，说明「找得到但用错了」；第 4 步不对，说明配置被更高优先级的来源覆盖了。
- 四步全过还出问题，基本可以判定问题不在环境变量，而在 `repositories {}`、代理或依赖坐标。



## 十四、小结

Gradle 环境变量配置就三件事：**`GRADLE_HOME` 指向解压根目录**、**`GRADLE_USER_HOME` 指向缓存仓库目录**、**把 `bin` 目录加入 `Path`**。Windows 用图形界面或 PowerShell 设置后记得重开终端；Linux/macOS 把 `export PATH=$PATH:/opt/gradle/gradle-5.2.1/bin` 写入 `~/.bashrc`/`~/.zshrc` 并 `source`。配好后用 `gradle -v` 验证，再配合项目内 Wrapper 保证团队版本一致。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
- [java-oracle](java-oracle.md)
