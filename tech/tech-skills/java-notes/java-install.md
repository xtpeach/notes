---
title: Java<安装>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<安装>

> **一句话**：装 JDK 只有三件事要做对——版本与架构选对、`JAVA_HOME` 指向 JDK 根目录、`%JAVA_HOME%\bin` 排在 `Path` 最前面。

## 一、背景与基本概念

搭建 Java 开发环境是学习 Java 的第一步。完整的环境由三部分组成：

- **JDK（Java Development Kit，Java 开发工具包）**：给开发者用，除了运行时还包含编译器 `javac`、打包工具 `jar`、调试工具 `jdb`、文档工具 `javadoc` 等；
- **JRE（Java Runtime Environment，Java 运行时环境）**：只给运行 Java 程序用，包含 JVM 和核心类库；
- **JVM（Java Virtual Machine，Java 虚拟机）**：真正执行字节码（`.class`）的程序，是「一次编写，到处运行」的关键。

三者的包含关系是 `JDK ⊃ JRE ⊃ JVM`。JDK 8 之后官方安装包默认不再单独提供 JRE 目录（改为在 JDK 内通过 `jlink` 按需裁剪运行时），所以配置路径时要以实际下载的包结构为准，**以具体版本为准**。

三者从外到内的嵌套关系，以及各自负责什么，可以用一张图表示：

```mermaid
flowchart TB
    subgraph JDK["JDK（开发工具包）—— 开发者用"]
        direction TB
        T["bin: javac / jar / javadoc / jdb / jps / jstack"]
        subgraph JRE["JRE（运行时环境）—— 运行用"]
            direction TB
            L["核心类库 lib: java.* / javax.*"]
            subgraph JVM["JVM（虚拟机）—— 执行字节码"]
                direction TB
                C["类加载器"]
                E["执行引擎: 解释器 + JIT"]
                M["运行时数据区: 堆 / 栈 / 方法区"]
            end
        end
    end
    SRC[".java 源码"] -->|javac 编译| CLS[".class 字节码"]
    CLS -->|java 命令加载| JVM
```

图解说明：

- 三层是**包含**关系：JDK ⊃ JRE ⊃ JVM。装了 JDK 就等于同时拥有 JRE 与 JVM，不需要另外下载。
- 分界线在「要不要写代码」：只要跑别人的 jar，JRE 就够；要自己编译，就必须有 JDK（`javac` 只存在于 JDK 的 `bin`）。
- `javac` 负责把 `.java` 编译成与平台无关的 `.class`，`java` 负责启动 JVM 加载并执行它——所以 `java -version` 与 `javac -version` 是两套独立命令，版本不一致就说明环境配错了。
- JDK 9 之后官方安装包通常不再单独提供 `jre/` 目录，运行时由 `jlink` 按需裁剪，**以实际下载的包结构为准**。

在动手安装前，建议先明确两件事：

1. **装哪个版本**。长期支持（LTS）版本有 JDK 8、11、17、21。JDK 8 存量项目最多；新项目一般推荐 17 或 21。Oracle JDK 商业许可较严格，生产环境通常用 OpenJDK 发行版（如 Eclipse Temurin、Adoptium、Azul Zulu、亚马逊 Corretto 等），它们的安装流程与下文一致。
2. **要不要多版本共存**。一台机器上同时装 JDK 8 和 JDK 17 很常见，靠 `JAVA_HOME` 切换；更省事的做法是用 SDKMAN（Linux/macOS）或直接在 IDE 里为每个项目指定 SDK。

## 二、JDK 下载

### 1. 官方渠道

> 登陆 Oracle jdk-downloads 页面，点击 Accept「接受」，之后点击需要下载的 jdk 版本。

```text
http://www.oracle.com/technetwork/java/javase/downloads/index.html
```

说明：

- 这是 Oracle 官方下载页的历史地址，Oracle 会把入口重定向到当前版本页面；具体页面布局与下载地址会随时间变化，**以实际访问到的页面为准**；
- 下载前需要勾选接受许可协议（Accept License Agreement），否则下载链接不生效；
- 必须按操作系统选对安装包：Windows 选 `.exe`（安装版）或 `.zip`（免安装版），Linux 选 `.tar.gz` 或 `.rpm`，macOS 选 `.dmg` 或 `.tar.gz`；
- 还要区分架构：x64（Intel/AMD）与 aarch64（Apple Silicon / ARM 服务器）。装错架构会无法运行。

### 2. 版本与安装包形态怎么选

常见的 OpenJDK 发行版（安装流程一致，差别主要在许可与支持周期，**具体支持策略以各发行版官网为准**）：

| 发行版 | 特点 | 适用场景 |
| --- | --- | --- |
| Eclipse Temurin（Adoptium） | 社区广泛使用，提供多种平台安装包 | 通用首选 |
| Amazon Corretto | 亚马逊维护，长期支持 | AWS 环境、容器基础镜像 |
| Azul Zulu | 平台覆盖广，含 ARM 版本 | 需要冷门平台时 |
| Oracle JDK | 商业许可较严格 | 有明确 Oracle 支持合同时 |
| 系统自带 OpenJDK | 版本落后、补丁节奏随发行版 | 仅临时验证，不建议生产使用 |

### 3. 安装包形态怎么选

| 场景 | 建议 |
| --- | --- |
| 学习 / 本地开发 | 免安装 `.zip` / `.tar.gz`，解压即用，不污染系统 |
| Windows 日常开发 | `.exe` 安装版，可自动写注册表，但**安装路径中间不要有空格** |
| Linux 服务器 | `.tar.gz` 解压到 `/usr/local/` 或 `/opt/`，不要用系统自带 OpenJDK |
| 企业生产 | 与团队规定的发行版和版本号保持一致，最好统一基础镜像 |

## 三、Windows 环境变量配置

先看整条安装链路，后面每一步都是其中一环：

```mermaid
flowchart TD
    A[确定版本与发行版<br/>LTS: 8 / 11 / 17 / 21] --> B{操作系统与架构?}
    B -->|Windows| C1[.exe 安装版 / .zip 免安装版]
    B -->|Linux| C2[.tar.gz 解压到 /opt 或 /usr/local]
    B -->|macOS| C3[.dmg / .tar.gz]
    C1 --> D[装到无空格无中文的目录<br/>如 D:\Java\jdk1.8.0_31]
    C2 --> D2[先 rpm -qa 清理系统自带 JDK<br/>再 tar 解压 + ln 软链接]
    C3 --> D
    D --> E[配置 JAVA_HOME<br/>指向 JDK 根目录]
    D2 --> E2[写 /etc/profile<br/>export JAVA_HOME + PATH]
    E --> F[Path 追加 %JAVA_HOME%\bin<br/>放在其它 Java 之前]
    E2 --> F2["export PATH=${JAVA_HOME}/bin:$PATH<br/>（切勿整体覆盖 PATH）"]
    F --> G[重开终端 / 重启 IDE]
    F2 --> G
    G --> H{验证}
    H -->|java -version 与 javac -version 一致| I[环境可用]
    H -->|版本不一致 / 命令找不到| J[查 where java / which -a java<br/>调 Path 顺序]
    J --> F
```

图解说明：

- 整条链路上真正容易出错只有三处：**装错架构**、**路径带空格或中文**、**`Path` 顺序把别的 Java 排在前面**。
- Windows 与 Linux 的差别只在「配置写在哪里」：Windows 写系统环境变量，Linux 写 `/etc/profile`（全局）或 `~/.bashrc`（当前用户）。
- 验证这一步不能省。`java -version` 与 `javac -version` 必须**同时**看，只看一个会漏掉「JRE 排在 JDK 前面」的错配。
- 「重开终端」是硬性要求：环境变量在进程启动时快照，已开着的 cmd／IDE 不会自动刷新。



Windows 上建议使用**系统变量**（对所有用户生效）而不是用户变量。

### 1. JAVA_HOME

新建系统变量 `JAVA_HOME`，指向自己的 Java 安装路径：

```text
JAVA_HOME
D:\Java\jdk1.8.0_31
```

**大坑：JAVA_HOME 路径中间不要有空格。** 这是历史上非常常见的问题——默认安装路径是 `C:\Program Files\Java\jdk1.8.0_xxx`，其中 `Program Files` 有一个空格，很多构建脚本（尤其是老版本的批处理、Maven 插件、Tomcat 的 `catalina.bat`）用 `%JAVA_HOME%` 拼路径时没有加引号，遇到空格就被截断成两个参数，报出莫名其妙的错误。因此推荐安装到 `D:\Java\jdk1.8.0_31` 这样**不含空格、不含中文**的目录。

另外两个建议：

- **路径里不要出现中文**，某些工具链在非 UTF-8 环境下处理中文路径会出问题；
- **不要把 `JAVA_HOME` 指向 `jre` 目录**，`JAVA_HOME` 应当指向 JDK 根目录，否则 `javac` 找不到。

### 2. Classpath

```text
CLASSPATH
%JAVA_HOME%\lib
```

新建系统变量，指向自己的 Java 安装路径的 `lib` 文件夹。

需要澄清的是：**JDK 9 以后基本不需要手工配置 `CLASSPATH`**。原因有两个：

- 早期版本需要 `CLASSPATH` 指向 `lib` 目录，是为了让 JVM 找到核心类库（如 `rt.jar`）；
- JDK 9 引入了模块化系统（JPMS），核心类库以模块形式由引导类加载器加载，不再依赖 `CLASSPATH`。

手工配置 `CLASSPATH` 还有一个副作用：如果把 `.` 漏掉了，当前目录下的类就加载不到；如果在里面写了 `*` 通配符，可能意外加载到冲突的 jar。因此**现代做法是不设 `CLASSPATH`**，把依赖交给构建工具（Maven/Gradle）管理。若因老项目需要保留，务必确认包含当前目录 `.`。

### 3. Path

编辑系统变量 `Path`，添加 Java 安装路径的 `bin` 文件夹和 `jre\bin` 路径：

```text
%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;
```

说明：

- `%JAVA_HOME%\bin` 提供 `java`、`javac`、`jar`、`javadoc` 等命令，这是**必需**的；
- `%JAVA_HOME%\jre\bin` 是 JDK 8 及更早版本的 JRE 目录，主要用于老版本中 `appletviewer`、部分桌面程序或 Tomcat 找 JVM。JDK 9 以后通常没有独立的 `jre` 目录，这一项可以省略，**以具体版本为准**；
- 在 Windows 的图形界面里编辑 Path，Win10 以后是一行一行添加的，尽量**不要把多个路径挤在一行用分号分隔**，否则改动时容易误删；
- **不要把 JDK 的 `bin` 和 JRE 的 `bin` 顺序搞反**。如果系统里另有 JRE，`java` 可能被解析到别的版本上，出现「`java -version` 显示 1.8，`javac -version` 显示 17」这种典型错配。

三个变量之间的关系，以及命令是怎么被找到的：

```text
JAVA_HOME = D:\Java\jdk1.8.0_31            ← 纯路径，无空格、无中文、末尾无分隔符
      │
      ├── %JAVA_HOME%\bin        → java / javac / jar / jps / jstack ...
      ├── %JAVA_HOME%\jre\bin    → JDK 8 及更早才有；JDK 9+ 通常无此目录
      └── %JAVA_HOME%\lib        → 核心类库（老版本手工配 CLASSPATH 才需要）

在 cmd 里敲 java 时，Windows 的查找顺序：
   ① 当前目录
   ② Path 变量里从上到下逐条匹配 java.exe
   ③ 第一个命中的胜出，后面的永远不会被执行

   Path 示例（顺序很重要）：
     D:\Java\jdk1.8.0_31\bin        ← 期望的 JDK 排最前
     C:\Program Files\...\jre\bin    ← 若它排在前面，java 就会被解析成 JRE
     C:\Windows\system32
     ...
   错配症状：java -version 显示 1.8，javac -version 显示 17
```

图解说明：

- `JAVA_HOME` 只是**一个字符串变量**，它自己不会让 `java` 命令可用；真正起作用的是 `Path` 里那行 `%JAVA_HOME%\bin`。
- `Path` 是「从上到下、第一个命中即停」的，所以多版本共存时**顺序决定一切**，`where java` 列出的第一个路径就是实际生效的那个。
- 把 JDK 的 `bin` 与 JRE 的 `bin` 顺序弄反，就会出现「`java` 是旧版、`javac` 是新版」的经典错配。
- `CLASSPATH` 与 `Path` 无关：前者告诉 JVM 去哪找 `.class`，后者告诉操作系统去哪找 `.exe`。JDK 9 以后前者一般不用配。

### 4. Windows 配置步骤（图形界面）

1. 右键「此电脑」→ 属性 → 高级系统设置 → 环境变量；
2. 在「系统变量」区域点「新建」，变量名 `JAVA_HOME`，变量值 `D:\Java\jdk1.8.0_31`；
3. 再次「新建」，变量名 `CLASSPATH`（可选，老项目才需要）；
4. 选中系统变量 `Path` → 编辑 → 新建，添加 `%JAVA_HOME%\bin`（以及需要时的 `%JAVA_HOME%\jre\bin`）；
5. 确定保存后，**必须重新打开命令提示符**（已经开着的 cmd 不会自动刷新环境变量）；
6. 验证：

```bash
java -version
javac -version
echo %JAVA_HOME%
where java
```

其中 `where java` 能列出所有被解析到的 `java.exe` 路径，若第一个不是预期版本，说明 Path 顺序有问题。

## 四、Linux 环境配置

### 1. 先删除系统自带的 JDK

> Linux 先删除系统自带安装的 jdk。

用 `rpm` 系（RHEL / CentOS / Rocky）发行版自带了 OpenJDK，直接在上面装自己的版本容易产生冲突，建议先卸掉：

```bash
# 列出已安装的 java 相关包
rpm -qa | grep java

# 卸载（--nodeps 忽略依赖关系，慎用，确认不会影响其他软件）
rpm -e --nodeps <上一步列出的包名>
```

注意：

- `--nodeps` 会跳过依赖检查，可能导致依赖该包的其他软件（如某些系统工具）失效，**执行前先确认这些包没有被系统关键组件依赖**；
- Debian/Ubuntu 系用 `dpkg -l | grep jdk` 和 `apt remove <包名>`，命令不同但思路一致；
- 也可以不卸载，而是用 `update-alternatives --config java` 在多个版本之间选择。

### 2. 解压安装

```bash
# 把下载的 tar.gz 解压到 /opt 或 /usr/local
tar -zxvf jdk-8u171-linux-x64.tar.gz -C /opt/

# 建议做一个不带版本号的软链接，方便以后升级
ln -s /opt/jdk1.8.0_171 /opt/jdk
```

### 3. 配置 /etc/profile

编辑 `/etc/profile`（对所有用户生效），在文件末尾追加：

```bash
export JAVA_HOME=/home/jdk1.8.0_171
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
```

要点：

- `CLASSPATH` 里的 `.:` 不要漏掉，`.` 代表当前目录；
- `PATH` 中把 `${JAVA_HOME}/bin` 放在 `$PATH` **前面**，保证它优先于系统自带的 `java`；
- 如果只想对当前用户生效，可以改 `~/.bash_profile` 或 `~/.bashrc`；
- 改完执行 `source /etc/profile` 立即生效，或者重新登录。

### 4. 经典坑：配完 profile 后基础命令都用不了

> 有的些时候配完上述 profile 添加就不能使用基础命令了。

原因是 `PATH` 被**整体覆盖**了。如果写成下面这样（少了 `$PATH`）：

```bash
# 错误示范：把系统默认路径弄丢了
export PATH=${JAVA_HOME}/bin
```

那么 `ls`、`cd`（内建命令除外）、`vi`、`rpm` 等所有依赖 PATH 查找的可执行文件都会报 `command not found`。修复办法是**把系统默认路径显式补回来**：

```bash
export PATH=${JAVA_HOME}/bin:/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/root/bin
```

也可以不覆盖而是前置追加（推荐）：`export PATH=${JAVA_HOME}/bin:$PATH`。如果已经把自己锁在门外了，可以用绝对路径来抢救，例如 `/bin/vi /etc/profile` 或 `/usr/bin/vi /etc/profile`。

### 5. 验证

```bash
java -version
javac -version
echo $JAVA_HOME
which java
```

预期输出形如：

```text
java version "1.8.0_171"
Java(TM) SE Runtime Environment (build 1.8.0_171-b11)
Java HotSpot(TM) 64-Bit Server VM (build 25.171-b11, mixed mode)
```

## 五、典型示例：从零装一个 JDK 17 并跑 Hello World

```bash
# 1. 假设已下载 jdk-17_linux-x64_bin.tar.gz
sudo mkdir -p /opt/java
sudo tar -zxvf jdk-17_linux-x64_bin.tar.gz -C /opt/java

# 2. 写环境变量（不要覆盖 PATH）
cat >> /etc/profile.d/java.sh <<'EOF'
export JAVA_HOME=/opt/java/jdk-17.0.9
export PATH=$JAVA_HOME/bin:$PATH
EOF
source /etc/profile.d/java.sh

# 3. 验证
java -version
javac -version

# 4. 写一个最小程序
mkdir -p /tmp/hello && cd /tmp/hello
cat > Hello.java <<'EOF'
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, " + System.getProperty("java.version"));
        System.out.println("JAVA_HOME = " + System.getenv("JAVA_HOME"));
    }
}
EOF

# 5. 编译并运行
javac Hello.java     # 生成 Hello.class
java Hello
```

输出说明：

```text
Hello, 17.0.9
JAVA_HOME = /opt/java/jdk-17.0.9
```

`javac` 把 `.java` 源码编译成与平台无关的字节码 `.class`，`java` 命令启动 JVM 加载并执行它；如果 `java Hello` 报 `ClassNotFoundException`，通常是没在 `Hello.class` 所在目录执行，或 `CLASSPATH` 设置有误。

## 六、常见问题与注意事项

1. **`javac` 找不到，但 `java` 正常**：说明 `PATH` 里只有 JRE 的 `bin`（或系统 JRE），没有 JDK 的 `bin`。检查 `JAVA_HOME` 是否指向 JDK 根目录。
2. **`java -version` 与 `javac -version` 版本不一致**：多半是机器上装了多个 JDK，Path 里另一个版本排在前面。用 `where java`（Windows）或 `which -a java`（Linux）定位，把期望版本移到最前。
3. **改了环境变量不生效**：已经打开的终端 / IDE 进程不会自动刷新，需要重开窗口，或重启 IDE。
4. **路径含空格 / 中文导致脚本失败**：把 JDK 装到不含空格、中文的目录，老项目尤其要注意。
5. **`JAVA_HOME` 末尾多了分号或斜杠**：有些脚本会拼成 `D:\Java\jdk1.8.0_31;\bin`，导致找不到命令。保持值为纯路径，不要以分隔符结尾。
6. **Linux 下 `sudo` 找不到 java**：因为 `/etc/profile` 对非登录 shell（如 `sudo` 启动的子进程）不一定生效。可以把路径写到 `/etc/environment`、在 `/etc/sudoers` 里 `secure_path` 加进去，或直接用 `sudo env "PATH=$PATH" <命令>`。
7. **卸载不干净**：`rpm -e --nodeps` 之后再装新版本，先用 `rpm -qa | grep java` 确认没有残留，否则可能仍然命中旧版本。
8. **生产环境别用系统自带 OpenJDK**：发行版仓库里的版本往往落后且打补丁节奏不同，升级 JDK 需要走运维流程，升级成本高。建议统一用基础镜像内置的固定版本。
9. **版本敏感内容**：JDK 9+ 无独立 `jre` 目录；`CLASSPATH` 默认不必配置；`java -version` 的输出格式在 JDK 9 以后从 `1.8.0_171` 变成 `17.0.9`；模块化、废弃 API 等差异都**以具体版本为准**，升级前务必查看对应发行说明。

把上面 9 条压缩成一棵决策树，敲命令前先照着走一遍：

```mermaid
flowchart TD
    A[敲 java 或 javac 报错] --> B{命令完全找不到?<br/>not recognized / command not found}
    B -->|是| C{where java / which -a java<br/>有输出吗?}
    C -->|没有| D[Path 里没有 %JAVA_HOME%\bin<br/>→ 补上并重开终端]
    C -->|有| E[装的是 JRE 或目录写错<br/>→ 核对 JAVA_HOME 指向]
    B -->|否| F{java 与 javac 版本一致?}
    F -->|不一致| G[多版本共存，Path 顺序问题<br/>→ 把期望版本 bin 提到最前]
    F -->|一致| H{命令能跑但脚本报错?}
    H -->|找不到文件/路径被截断| I[JAVA_HOME 含空格或中文<br/>或末尾多了分号斜杠]
    H -->|找不到类| J[CLASSPATH 漏了 .<br/>或不在 class 所在目录执行]
    H -->|sudo 找不到 java| K[/etc/profile 对非登录 shell 不生效<br/>→ 写 /etc/environment 或 secure_path]
    H -->|改了不生效| L[终端/IDE 进程未刷新<br/>→ 重开窗口或重启 IDE]
```

图解说明：

- 第一刀切在「命令到底存不存在」，它决定了是 `Path` 问题还是别的问题，能一次排除一半情况。
- 「版本不一致」几乎总是多版本共存导致，用 `where java`／`which -a java` 列出**全部**候选路径，比反复改 `JAVA_HOME` 更快定位。
- 「改了不生效」是最高频的假故障：环境变量是进程启动时快照的，必须重开终端或重启 IDE。
- 路径里出现空格、中文、末尾多余分隔符，是老构建脚本（批处理、Tomcat `catalina.bat`）里最难查的一类错，因为报错信息完全不指向真正原因。

## 六、IDE 中的 JDK 配置

命令行装好 JDK 只是第一步，IDE 也需要正确关联：

**IntelliJ IDEA**

1. `File → Project Structure → Project`，把 *Project SDK* 选成已安装的 JDK；
2. `Platform Settings → SDKs` 里可以新增多个 JDK，常见做法是同时添加 8 / 17 / 21；
3. 每个模块可以在 `Modules → Sources → Language level` 单独指定语法级别；
4. `Settings → Build, Execution, Deployment → Build Tools → Maven → Runner` 里可以指定 Maven 使用的 JRE（建议与项目一致）；
5. 如果命令行能用 `java` 但 IDEA 报错，优先检查 IDEA 读到的 `JAVA_HOME` 与系统是否一致（IDEA 从启动它的环境变量继承配置）。

**Eclipse**

1. `Window → Preferences → Java → Installed JREs`，添加 JDK 根目录（**注意要选 JDK 而不是 JRE**，否则 Eclipse 无法编译）；
2. `Java → Compiler` 里设置编译级别；
3. `Java → Installed JREs → Execution Environments` 里可以把项目绑定到具体环境。

**Maven / Gradle 的 JDK** 与 IDE 的 JDK 是两套配置，容易不一致。Maven 运行时用哪个 JDK，取决于启动 `mvn` 的终端里的 `JAVA_HOME`；Gradle 可以在 `gradle.properties` 中用 `org.gradle.java.home` 指定。排查「本地能编译、CI 编译失败」时，这是首先要核对的地方。

## 七、多版本共存与切换

一台机器上同时维护多个 JDK 版本是常态，常见做法：

多版本共存的本质是「**同一个 `java` 命令名，指向不同的物理目录**」，切换方式只是改了哪一层指向：

```mermaid
flowchart LR
    subgraph WIN["Windows"]
        W1["改系统变量 JAVA_HOME<br/>D:\Java\jdk-17.0.9"] --> W2["Path 里写 %JAVA_HOME%\bin<br/>一处改动全局生效"]
        W3["或直接改 Path<br/>把需要的 bin 提到最前"] --> W4["不推荐：多行 Path 易误删"]
    end
    subgraph LNX["Linux / macOS"]
        L1["软链接 /opt/jdk → /opt/jdk-17.0.9"] --> L2["换版本 = 重做链接"]
        L3["update-alternatives --config java"] --> L4["注册多版本，交互选择"]
        L5["SDKMAN: sdk use java 17.0.9-tem"] --> L6["可按目录自动切换"]
    end
    W2 --> M[实际生效的 java.exe / java]
    W4 --> M
    L2 --> M
    L4 --> M
    L6 --> M
    M --> N["注意：IDE 与 Maven/Gradle<br/>各自独立读 JAVA_HOME<br/>切换后要分别确认"]
```

图解说明：

- 推荐用 `JAVA_HOME` + `%JAVA_HOME%\bin` 的组合，因为 `Path` 里只出现**一处** Java 路径，切换版本时不会漏改。
- Linux 下的软链接方案等价于「可变的 `JAVA_HOME`」，升级 JDK 时只需把链接指到新目录，脚本里写的 `/opt/jdk` 完全不用改。
- SDKMAN 的优势是「按目录自动切换」：进入某个项目目录就自动用项目要求的版本，适合同时维护多个老项目。
- 无论哪种切换方式，都只影响**新启动的进程**；已经跑着的终端、IDE、Maven 守护进程仍用旧值，这是「切了没反应」的原因。


**Windows**

```text
# 需要哪个版本，就把 JAVA_HOME 改成对应路径，或直接把需要的 bin 提到 Path 最前
set JAVA_HOME=D:\Java\jdk-17.0.9
set PATH=%JAVA_HOME%\bin;%PATH%
```

用批处理做成快捷切换脚本（如 `use8.bat` / `use17.bat`）是最简单的方式。

**Linux / macOS**

- 用软链接集中管理：`ln -sfn /opt/jdk-17.0.9 /opt/jdk`，切换只需重做链接；
- 或用 `update-alternatives --install /usr/bin/java java /opt/jdk/bin/java 1` 注册多版本，再用 `update-alternatives --config java` 选择；
- 或使用 SDKMAN（Linux/macOS）：`sdk list java`、`sdk install java 17.0.9-tem`、`sdk use java 17.0.9-tem`，可按目录自动切换。

**容器场景**下则推荐把 JDK 固化进基础镜像，避免宿主机版本漂移。

## 八、卸载与清理

- **Windows**：控制面板卸载安装版；免安装版直接删除目录，并清理 `JAVA_HOME`、`Path` 中对应条目。
- **Linux（rpm 系）**：`rpm -qa | grep java` 查看、`rpm -e --nodeps <包名>` 卸载；解压版直接 `rm -rf` 目录并删除 `/etc/profile` 中的配置。
- 确认清理干净：`java -version` 应报「未找到命令」或指向新版本；`which -a java` 不应再列出旧路径。

## 九、验证清单

装完之后按这个清单逐项确认，能排除绝大多数环境问题：

1. `java -version` 与 `javac -version` 版本一致且符合预期；
2. `echo %JAVA_HOME%`（Windows）或 `echo $JAVA_HOME`（Linux）指向 JDK 根目录，路径无空格、无中文、末尾无多余分隔符；
3. `where java` / `which -a java` 列出的第一个路径正是预期版本；
4. 写一个 Hello World 能编译（`javac`）并运行（`java`）；
5. IDE 的 Project SDK 与命令行版本一致；
6. `mvn -v` 显示的 Java 版本与项目要求一致。

## 十、JDK 目录结构与常用命令

安装完成后，认识一下 JDK 目录（不同版本略有差异，**以具体版本为准**）：

| 目录 | 内容 |
| --- | --- |
| `bin/` | 可执行命令：`java`、`javac`、`jar`、`javadoc`、`jps`、`jstack`、`jmap`、`jstat`、`jcmd` 等 |
| `lib/` | 核心类库与工具模块（JDK 8 中是 `tools.jar`、`rt.jar` 等） |
| `jre/` | 仅 JDK 8 及更早版本存在，内含运行时；JDK 9+ 通常没有此目录 |
| `include/` | JNI 所需的 C/C++ 头文件 |
| `conf/` | JDK 9+ 的配置文件目录（如 `logging.properties`） |
| `release` | 纯文本，记录当前 JDK 的版本、构建号与模块信息 |

把它画成目录树，再加上「哪一层对应哪个变量」就一目了然：

```text
D:\Java\jdk1.8.0_31\            ← JAVA_HOME 指向这里（JDK 根目录，不是 jre）
├── bin\                        ← Path 里要加 %JAVA_HOME%\bin
│   ├── java.exe                  启动 JVM，运行 .class
│   ├── javac.exe                 编译器：.java → .class
│   ├── jar.exe                   打包 / 解包
│   ├── javadoc.exe               生成 API 文档
│   └── jps / jstack / jmap / jstat / jcmd   线上排障工具集
├── lib\                        ← 核心类库与工具模块（JDK 8 有 tools.jar、rt.jar）
├── jre\                        ← 仅 JDK 8 及更早版本存在；JDK 9+ 通常没有
│   └── bin\                      老版本的 %JAVA_HOME%\jre\bin
├── include\                    ← JNI 所需的 C/C++ 头文件
├── conf\                       ← JDK 9+ 的配置（如 logging.properties）
├── db\                         ← JDK 9+ 自带 Derby（部分发行版有）
└── release                     ← 纯文本：版本号、构建号、模块信息

命令行工具的分工（排障时最常用）：
   jps        ── 有哪些 Java 进程、主类是什么
   jstack     ── 线程堆栈：死锁、CPU 飙高
   jmap       ── 堆配置与使用情况、堆转储
   jstat      ── GC 统计采样
   jcmd       ── 万能入口，如 VM.flags 看启动参数
```

图解说明：

- `JAVA_HOME` 必须指向**根目录**而不是 `jre`；指向 `jre` 时 `javac` 不存在，编译会直接失败。
- JDK 8 的 `jre\bin` 里没有 `javac`，只有运行时命令——这是「`java` 能用但 `javac` 找不到」的根因。
- JDK 9 以后 `jre\` 目录消失、`lib\` 变成模块化结构，所以**配置路径前先看一眼实际目录**，不要照抄旧教程。
- `bin` 下的诊断命令（`jps`/`jstack`/`jstat`/`jcmd`）是「环境装好后立刻会用到的」，其余命令日常基本用不到。

环境装好后，排查线上问题最常用的几条命令：

```bash
java -version           # 版本与虚拟机信息
javac -version          # 编译器版本，与 java -version 不一致说明环境错配
jps -l                  # 列出当前用户的所有 Java 进程及其主类
jstack <pid>            # 打印线程堆栈，排查死锁、CPU 飙高
jmap -heap <pid>        # 查看堆内存配置与使用情况
jstat -gcutil <pid> 1000 5   # 每秒采样一次 GC 统计，共 5 次
jcmd <pid> VM.flags     # 查看虚拟机启动参数
```

`jstack` 与 `jstat` 是定位「CPU 100%」「内存涨不停」这两类问题的第一手工具；`jps` 能快速确认服务是否真的跑在预期的 JDK 上（多版本共存环境下尤其有用）。

另外还有几个与安装相关的参数值得记住：

- `JAVA_TOOL_OPTIONS`：JVM 启动时自动附加的参数（任何 Java 进程都会读取），CI 或容器环境里常用它统一注入配置；
- `-Dfile.encoding`：指定默认字符集。JDK 18 起默认统一为 UTF-8（JEP 400），早期版本依赖平台，**以具体版本为准**；
- `java -XshowSettings:properties -version`：打印 JVM 实际生效的配置项，比翻配置文件可靠。

## 十一、小结

安装 JDK 的核心是三件事：**下载与操作系统、架构匹配的正确版本**；**把 `JAVA_HOME` 指向 JDK 根目录（路径不含空格与中文）**；**把 `%JAVA_HOME%\bin` 放进 `Path` 且排在其他 Java 前面**。`CLASSPATH` 在 JDK 9 以后可以不管，依赖交给 Maven/Gradle。Linux 下额外注意两点：先用 `rpm -qa | grep java` 清掉系统自带 JDK，以及配置 `PATH` 时用 `export PATH=${JAVA_HOME}/bin:$PATH` 而不要整体覆盖，否则基础命令会全部失效。装完用 `java -version` / `javac -version` 双双验证，确认版本一致后再开始写代码。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
