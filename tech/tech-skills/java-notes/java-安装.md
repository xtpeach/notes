---
title: Java<安装>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<安装>

## 一、背景与基本概念

搭建 Java 开发环境是学习 Java 的第一步。完整的环境由三部分组成：

- **JDK（Java Development Kit，Java 开发工具包）**：给开发者用，除了运行时还包含编译器 `javac`、打包工具 `jar`、调试工具 `jdb`、文档工具 `javadoc` 等；
- **JRE（Java Runtime Environment，Java 运行时环境）**：只给运行 Java 程序用，包含 JVM 和核心类库；
- **JVM（Java Virtual Machine，Java 虚拟机）**：真正执行字节码（`.class`）的程序，是「一次编写，到处运行」的关键。

三者的包含关系是 `JDK ⊃ JRE ⊃ JVM`。JDK 8 之后官方安装包默认不再单独提供 JRE 目录（改为在 JDK 内通过 `jlink` 按需裁剪运行时），所以配置路径时要以实际下载的包结构为准，**以具体版本为准**。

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

| 场景 | 建议 |
| --- | --- |
| 学习 / 本地开发 | 免安装 `.zip` / `.tar.gz`，解压即用，不污染系统 |
| Windows 日常开发 | `.exe` 安装版，可自动写注册表，但**安装路径中间不要有空格** |
| Linux 服务器 | `.tar.gz` 解压到 `/usr/local/` 或 `/opt/`，不要用系统自带 OpenJDK |
| 企业生产 | 与团队规定的发行版和版本号保持一致，最好统一基础镜像 |

## 三、Windows 环境变量配置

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

- [gradle 下载](gradle%20%E4%B8%8B%E8%BD%BD.md)
- [gradle环境变量配置](gradle%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E9%85%8D%E7%BD%AE.md)
- [intellij idea-快捷键](intellij%20idea-%E5%BF%AB%E6%8D%B7%E9%94%AE.md)
- [intellij idea-简介](intellij%20idea-%E7%AE%80%E4%BB%8B.md)
- [java-jvm 内存模型](java-jvm%20%E5%86%85%E5%AD%98%E6%A8%A1%E5%9E%8B.md)
