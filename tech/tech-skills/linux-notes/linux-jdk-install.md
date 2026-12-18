---
title: Linux<jdk 安装>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<jdk 安装>

> **一句话**：手工装 JDK 只有两件事——把 tarball 解压到一个固定目录、把 `JAVA_HOME` 与 `PATH` 配好并 `source` 生效；真正的坑是「环境变量对 systemd 启动的服务不生效」和「JDK 8 的 `java.security` 路径在 9+ 已变」。

## JDK / JRE / JVM 的包含关系

```mermaid
flowchart TD
    subgraph JDK
      subgraph JRE
        JVM[JVM<br/>执行字节码的虚拟机]
        RT[运行时类库<br/>rt.jar 等]
        BIN1[java 启动器]
      end
      C[javac 编译器]
      T[开发与诊断工具<br/>jar / jps / jstack / jmap / jstat / jdeps]
      SRC[src.zip 源码]
    end
    APP[Java 应用 / Tomcat] --> JRE
    DEV[编译打包排障] --> JDK
    T -.->|线上 OOM 死锁高 CPU<br/>必须靠这些工具| OPS[运维排障]
```

图解说明：

- 三者是**包含**关系：JVM ⊂ JRE ⊂ JDK；只装 JRE 能跑不能编译，也没有 `jstack`/`jmap` 这些排障工具。
- 「服务器只需要 JRE」是个常见误区：线上遇到 OOM、线程死锁、高 CPU 时全靠 JDK 里的诊断工具，所以生产环境直接装 JDK。
- `jdeps` 也是 JDK 独有能力，升级 JDK 前用它静态检查应用是否引用了 JDK 内部 API，是评估升级风险的第一道关。

## 一、背景：为什么要在 Linux 上手工装 JDK

Java 应用的运行离不开 JVM（Java Virtual Machine，Java 虚拟机），而 JVM 来自 JDK/JRE 安装包。在 Linux 服务器上部署 Java 服务，常见的 JDK 获取方式有三种：

1. **发行版自带包**：`yum install java-1.8.0-openjdk` 或 `apt-get install openjdk-8-jdk`。优点是省事、可被包管理器升级；缺点是版本往往偏旧，且 OpenJDK 与 Oracle JDK 在个别特性（如字体、某些商业特性）上有差异。
2. **官方/发行商 tarball**：下载 `jdk-8-linux-x64.tar.gz` 之类压缩包，解压到任意目录，配置环境变量即可。这是本文记录的方式，优点是版本完全可控、不污染系统包依赖、可以多版本并存；缺点是升级和卸载要手工管理。
3. **第三方 JDK 发行版**：如 Eclipse Temurin、Azul Zulu、Amazon Corretto 等，提供的安装包形式与官方 tarball 类似。

手工 tarball 安装的核心只有两件事：**把文件放到一个稳定的位置**，**把环境变量配好**。下面按原文顺序展开。

## 二、核心概念

### 2.1 JDK、JRE、JVM 的关系

- **JVM**：执行字节码的虚拟机，是"运行 Java"这件事的最小充分条件。
- **JRE**（Java Runtime Environment）：JVM + 运行时类库（rt.jar 等）+ 启动器（`java`）。只能运行，不能编译。
- **JDK**（Java Development Kit）：JRE + 编译器（`javac`）+ 调试/打包/文档等开发工具（`jar`、`jstack`、`jmap`、`jstat` 等）。做开发和线上排障都必须装 JDK。

一个常见误区是"服务器上只需要 JRE"。实际上线上排查 OOM、线程死锁、高 CPU 时依赖 `jstack`、`jmap`、`jstat`，这些工具只在 JDK 里，因此生产环境建议直接装 JDK。

JDK 8 的目录结构大致如下：

```text
jdk1.8.0_161/
├── bin/            # java、javac、jps、jstack、jmap、jar 等可执行文件
├── jre/            # 内置的 JRE（运行时）
│   ├── bin/        # java 等运行时命令
│   └── lib/        # 运行时类库
│       └── security/java.security   # 安全与随机数相关配置
├── lib/            # 开发期类库（tools.jar 等）
├── db/             # JavaDB（Derby），JDK 8 附带
└── src.zip         # JDK 源码
```

### 2.2 环境变量的作用

| 变量 | 作用 | 谁在用 |
| --- | --- | --- |
| `JAVA_HOME` | JDK 安装根目录 | Tomcat、Maven、Gradle、各种启动脚本据此定位 JDK |
| `JRE_HOME` | JRE 根目录 | 部分老框架（Tomcat 的 `setenv.sh`、Eclipse）会读 |
| `CLASSPATH` | 类加载搜索路径 | JVM 启动时查找 class 的额外路径（JDK 6 以后一般不必显式配置） |
| `PATH` | 可执行文件搜索路径 | 让 `java`、`javac` 能直接敲命令而不必写全路径 |

其中真正必须的是 `JAVA_HOME` 和 `PATH`；`JRE_HOME`、`CLASSPATH` 属于"配了更兼容"。

关于 `CLASSPATH`：原文写的是 `export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib`。需要说明的是，JDK 8 以后 JVM 默认会加载 `$JAVA_HOME/lib` 下的核心类库，`CLASSPATH` 中的 `.`（当前目录）是重点——它保证在当前目录编译出的 class 文件能被找到（命令行下 `java Hello` 才能直接跑）。保留这个写法没有问题，属于传统习惯做法。

### 2.2.1 环境变量的加载链与「谁读不到」

```mermaid
flowchart TD
    A[登录 shell<br/>ssh 登录 / 终端登录] --> B[/etc/profile]
    B --> C[for i in /etc/profile.d/*.sh<br/>按文件名顺序加载]
    C --> D[~/.bash_profile → ~/.bashrc]
    D --> E[JAVA_HOME / PATH 生效]
    F[非登录交互 shell<br/>su 之后 / 脚本里] --> G[只读 ~/.bashrc<br/>不一定经过 /etc/profile]
    H[systemd 服务 / crontab] --> I[完全不读 shell 初始化脚本<br/>环境是干净的]
    I --> J[必须在 unit 里写 Environment=<br/>或启动脚本里 source jdk.sh]
    E --> K[java / javac 命令可用]
    G --> K
    J --> K
```

图解说明：

- `/etc/profile` 只对**登录 shell** 生效；`source /etc/profile` 只能让**当前终端**立刻生效，其他会话要重新登录。
- systemd 启动的服务、crontab 任务拿不到 shell 初始化里的变量，这是「手工配了但 Tomcat 起不来报找不到 JAVA_HOME」的最常见原因。
- 推荐做法是写在 `/etc/profile.d/jdk.sh`（一个软件一个文件，便于升级回滚），同时在 systemd unit 里显式 `Environment="JAVA_HOME=..."` 双保险。

### 2.3 为什么用 `/etc/profile`

`/etc/profile` 是**登录 shell** 的全局初始化脚本，对所有用户生效。常见的环境变量配置位置有：

- `/etc/profile`：全局，登录 shell 生效；
- `/etc/profile.d/*.sh`：全局，按文件名顺序被 `/etc/profile` 加载，**更推荐**，一个软件一个文件，便于维护；
- `~/.bash_profile`、`~/.bashrc`：单用户；
- `/etc/environment`：非 shell 方式读取的环境定义，不支持 `export`/变量展开。

注意：`/etc/profile` 只对**之后新开的登录会话**生效，当前会话需要手工 `source`。原文最后一步 `source /etc/profile` 做的就是这件事。

## 安装流程与 PATH 顺序

```mermaid
flowchart TD
    A[rpm -qa | grep java] --> B{有旧 JDK?}
    B -->|有且确认可删| B1[rpm -e 包名<br/>必要时 --nodeps]
    B -->|有但不敢删| B2[保留共存<br/>靠 JAVA_HOME 切换]
    B -->|无| C
    B1 --> C[tar -zxvf jdk-8-linux-x64.tar.gz]
    B2 --> C
    C --> D[mkdir -p /usr/java<br/>mv jdk1.8.0_161 /usr/java/]
    D --> E[写环境变量<br/>/etc/profile 或 /etc/profile.d/jdk.sh]
    E --> F[source 使当前会话生效]
    F --> G[echo $JAVA_HOME 确认路径]
    G --> H[which java 确认命中的是新 JDK]
    H --> I[java -version / javac -version<br/>两者版本应一致]
    I --> J[编译运行 Hello World 端到端验证]
    J --> K{跑 Tomcat 吗?}
    K -->|是| L[改 java.security 的 securerandom.source<br/>或加 -Djava.security.egd]
    K -->|否| M[完成]
```

图解说明：

- 「卸载旧 JDK」这一步要谨慎：加 `--nodeps` 强删可能连带破坏依赖它的系统工具，多数情况下让多版本共存更安全。
- 验证环节是**递进**的：变量值 → 命中的可执行文件 → 版本号一致性 → 真正编译运行一次，任何一层不对都说明前面有步骤没生效。
- 最后一步的 `java.security` 修改是可选优化，但升级 JDK 后必须重做，否则「启动加速」会静默失效。

PATH 顺序为什么重要：

```text
PATH=${JAVA_HOME}/bin:$PATH   ✓ 新 JDK 放最前

  命令查找顺序（从左到右，命中即止）
  ┌──────────────────────────┐
  │ /usr/java/jdk1.8.0_161/bin/java   ← 先命中，新版本生效 ✓
  │ /usr/bin/java                    ← 系统自带 OpenJDK
  │ /usr/local/bin/...
  └──────────────────────────┘

PATH=$PATH:${JAVA_HOME}/bin   ✗ 新 JDK 放最后

  ┌──────────────────────────┐
  │ /usr/bin/java                    ← 先命中，系统旧版本生效 ✗
  │ ...                              ← 永远不会走到这里
  │ /usr/java/jdk1.8.0_161/bin/java
  └──────────────────────────┘

排查命令：which -a java javac   ← 列出所有命中的路径，能看出 PATH 里到底有几个 JDK
```

图解说明：

- `PATH` 是「先到先得」的列表，新 JDK 放在最前面才能覆盖系统自带的 `/usr/bin/java`。
- 版本号不一致（`java` 是 1.8 而 `javac` 是 1.7）几乎总是因为 PATH 里混了多个 JDK，用 `which -a` 一次就能看出来。
- `JAVA_HOME` 不参与命令查找，它只给 Tomcat、Maven 等程序用来定位 JDK；两者要指向同一个目录才不会打架。

## 三、详细安装步骤

### 3.1 查看并卸载原来安装的 JDK

```bash
rpm -qa | grep java
```

- `rpm -qa` 列出所有通过 rpm 安装的软件包，`|` 管道给 `grep java` 过滤。
- 可能出现的条目形如 `java-1.8.0-openjdk-1.8.0.302-1.b08.el7_9.x86_64`、`java-1.7.0-openjdk-...`、`tzdata-java-...`。
- 如果系统里只有 `tzdata-java` 这类非 JDK 包，不必处理。

卸载：

```bash
rpm -e --nodeps xxxxx
```

- `rpm -e` 卸载（erase），`--nodeps` 表示**忽略依赖关系**强行卸载。
- `xxxxx` 是上一步查出来的完整包名。
- **风险提示**：`--nodeps` 是危险操作，会破坏依赖链。如果某个系统工具依赖该 OpenJDK，卸载后工具可能无法运行。建议顺序是：先尝试 `rpm -e 包名`（不加 `--nodeps`），只有在被依赖卡住且确认后果可控时才加 `--nodeps`；或者干脆不卸载，让多版本共存，靠 `JAVA_HOME`/`PATH` 指向新版本。
- 卸载后可用 `which java` / `java -version` 确认是否还有残留（例如解压安装的旧版本）。

### 3.2 解压缩 JDK 安装包

```bash
# 解压缩安装文件
tar -zxvf jdk-8-linux-x64.tar.gz
```

参数含义：`-z` gzip 解压，`-x` 解包，`-v` 显示过程，`-f` 指定文件。

```bash
# 把文件目录拷贝到/usr下
mv jdk1.8.0 /usr/java
```

这里有两点需要说明：

1. 原文的包名是 `jdk-8-linux-x64.tar.gz`，解压出来的目录名实际取决于下载的具体版本，通常是 `jdk1.8.0_161` 这类带更新号的目录名，而不是 `jdk1.8.0`。所以 `mv` 的源目录名要按实际解压结果写。
2. `/usr/java` 目录默认可能不存在。稳妥写法是：

```bash
sudo mkdir -p /usr/java
sudo mv jdk1.8.0_161 /usr/java/
```

这样解压后的最终路径是 `/usr/java/jdk1.8.0_161`，与后文 `JAVA_HOME` 保持一致。

另外建议：把 JDK 放到 `/usr/local/` 或 `/opt/` 下也是常见做法；`/usr` 一般留给发行版包管理器管理的文件，手工塞进去严格说不太规范，但只要不与系统包冲突，实际影响不大。

### 3.3 引入 PATH 以及 JAVA_HOME 环境变量

```bash
# 编辑/etc/profile文件
vi /etc/profile
```

```bash
# 在末尾添加下面两行
export JAVA_HOME=/usr/java/jdk1.8.0_161
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
```

要点：

- 原文注释写"下面两行"，实际是四行，按实际内容理解为四行 export 即可。
- `export` 使变量对子进程可见；不加 `export` 只在当前 shell 内有效，`java` 命令能被找到但 Tomcat 之类读 `JAVA_HOME` 的程序会取不到值。
- `PATH=${JAVA_HOME}/bin:$PATH` 中把新路径放在**最前面**，保证它优先于 `/usr/bin/java`（系统自带的 OpenJDK 往往在这里）。如果写成 `$PATH:${JAVA_HOME}/bin`，系统自带的会先被命中。
- 所有变量引用都加 `${}`，避免与相邻字符拼接出错，是好习惯。

更推荐的等价做法（单独文件，便于升级和回滚）：

```bash
sudo tee /etc/profile.d/jdk.sh > /dev/null <<'EOF'
export JAVA_HOME=/usr/java/jdk1.8.0_161
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
EOF
sudo chmod +x /etc/profile.d/jdk.sh
```

`/etc/profile` 末尾通常有一行 `for i in /etc/profile.d/*.sh; do ... done`，会自动加载这些脚本。

```bash
# 当前配置手动触发生效
source /etc/profile
```

`source`（bash 中等价于 `.`）在**当前 shell** 里执行脚本，使变量立即生效。说明两点：

- 只对当前终端窗口有效；其他已登录的会话、新开的窗口需要重新登录或各自 `source`。
- 通过 `sudo`/`su` 切换用户、或者由 systemd、`crontab` 启动的进程，**不会**读 `/etc/profile`。因此在 systemd unit 里通常要显式写 `Environment="JAVA_HOME=..."` 或在启动脚本里 `source /etc/profile.d/jdk.sh`。这是"手工配了环境变量但服务起不来"的常见原因。

编辑完后，你就可以看到 JAVA_HOME 的变量了：

```bash
echo $JAVA_HOME
```

期望输出：

```text
/usr/java/jdk1.8.0_161
```

如果输出为空，说明 `source` 没执行、文件没写对、或者当前 shell 不是登录 shell 走的 `/etc/profile`。可以先 `ls $JAVA_HOME` 验证目录确实存在。

### 3.4 查看安装是否成功

```bash
java -version
javac -version
```

期望输出类似：

```text
java version "1.8.0_161"
Java(TM) SE Runtime Environment (build 1.8.0_161-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.161-b12, mixed mode)

javac 1.8.0_161
```

判断要点：

1. `java -version` 输出的是**运行时**版本，`javac -version` 输出的是**编译器**版本。两者应该一致；如果 `java` 是 1.8 而 `javac` 是 1.7，说明 `PATH` 里有多个 JDK，需要用 `which -a java javac` 排查。
2. 注意 `java -version` 的输出走的是 **stderr**，所以 `java -version > file` 是抓不到内容的，要用 `2>&1`。这个细节在写脚本时经常踩坑。
3. 如果提示 `command not found`，说明 `PATH` 没生效，回到 3.3 检查。

可以再加一条综合验证：

```bash
# 确认命令实际命中的路径
which java
# 应输出 /usr/java/jdk1.8.0_161/bin/java

# 写个 Hello World 走一遍编译 + 运行
mkdir -p /tmp/hello && cd /tmp/hello
cat > Hello.java <<'EOF'
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, JDK " + System.getProperty("java.version"));
    }
}
EOF
javac Hello.java && java Hello
# 输出：Hello, JDK 1.8.0_161
```

能跑通就说明 JDK 的编译器和运行时都正常。

### 3.5 修改 security 文件使得 Tomcat 启动速度加快

```bash
vi $JAVA_HOME/jre/lib/security/java.security
```

在文件里找到 `securerandom.source` 这一项，把它改成：

```text
securerandom.source=file:/dev/./urandom
```

**原理说明**：

- Tomcat（以及很多 Java Web 容器）启动时需要生成 Session ID、加密密钥等随机数，底层依赖 `SecureRandom`。
- Linux 上 `SecureRandom` 默认使用 `/dev/random` 作为熵源。`/dev/random` 是**阻塞式**的：系统熵池不足时会一直等待，直到收集到足够的随机性（键盘、鼠标、磁盘中断、网络抖动等）。在一台没有交互输入、刚启动的服务器上，熵池可能长时间得不到补充，于是 Tomcat 卡在启动日志最后一行不动，典型表现是"启动极慢，要等好几分钟甚至几十分钟"。
- `/dev/urandom` 是**非阻塞**的：熵池不足时用伪随机算法继续输出，不等待。把它作为熵源可以让启动瞬间完成。
- 写法上的怪点是 `file:/dev/./urandom` 中间多了个 `/./`。这是历史上的一个**兼容性写法**：早期某些 JDK 版本内部会对路径做字符串处理，直接写 `file:/dev/urandom` 可能被解析成相对路径或被符号链接规则干扰，加 `/./` 能规避该问题。后来很多版本已不需要，但保留这个写法仍然兼容，属于业界沿用的惯用写法。

### 3.5.1 SecureRandom 阻塞导致启动慢的时序

```mermaid
sequenceDiagram
    participant T as Tomcat 启动
    participant S as SecureRandom
    participant R as /dev/random 阻塞式
    participant U as /dev/urandom 非阻塞
    Note over T: 生成 Session ID / 加密密钥
    T->>S: 请求随机数
    alt 默认：securerandom.source=file:/dev/random
        S->>R: 读取熵
        Note over R: 熵池不足（无键盘鼠标、刚开机）<br/>一直阻塞等待
        R-->>S: 迟迟不返回
        S-->>T: 启动日志停在最后一行<br/>「看起来卡死」，可能等数分钟到数十分钟
    else 改为 file:/dev/./urandom
        S->>U: 读取
        U-->>S: 熵不足时用伪随机继续输出，立即返回
        S-->>T: 启动瞬间完成
    end
```

图解说明：

- 症状特征很固定：启动日志停在最后一行不动、CPU 几乎为 0、没有报错——这不是死锁，是**在等熵**。
- `/dev/random` 阻塞、`/dev/urandom` 不阻塞是核心差别；现代内核（Linux 4.8 之后）两者熵池已合并，输出质量基本一致，所以改用 urandom 在绝大多数场景是安全且推荐的。
- 不想全局改文件时，用 `-Djava.security.egd=file:/dev/./urandom` 在应用层覆盖；或装 `rng-tools` 从根本补充熵池。

**安全权衡**：

- `/dev/urandom` 在密码学上并不"弱"，现代内核（Linux 4.8 之后）已经把 `/dev/random` 和 `/dev/urandom` 的熵池合并，两者的输出质量基本一致，`/dev/random` 的阻塞特性更多是历史遗留。所以这个修改在绝大多数场景是安全且推荐的。
- 风险只存在于极早期内核（大量数据被抽取后熵池枯竭）的场景。对普通 Web 应用而言完全可接受。
- 这个修改是**全局**的（对该 JDK 所有 Java 进程生效），在 JDK 升级（目录名变了，如 `jdk1.8.0_161` → `jdk1.8.0_301`）后需要重新修改，否则会"自动失效"。

**其他常见做法（补充）**：

- 通过 JVM 参数覆盖，不改文件：
  ```bash
  # 启动参数方式（Tomcat 的 CATALINA_OPTS）
  export CATALINA_OPTS="$CATALINA_OPTS -Djava.security.egd=file:/dev/./urandom"
  ```
  好处是只影响该应用，不影响其他 Java 进程。
- 安装 `rng-tools` 并启用 `rngd` 服务，通过硬件/中断补充熵池，从根本缓解熵不足问题。
- 检查熵池：`cat /proc/sys/kernel/random/entropy_avail`（数值长期接近 0 说明熵不足）。

## 四、常见问题与注意事项

1. **多版本 JDK 共存与切换**。如果既需要 JDK 8 又需要 JDK 11/17，不要卸载来卸载去。做法是都解压到 `/usr/java/`，通过切换 `/etc/profile.d/jdk.sh` 里的 `JAVA_HOME`（或用 `alternatives`/`update-alternatives` 管理）来切换。当前会话可用 `source` 立即生效。
2. **`update-alternatives` 方式**。Debian/Ubuntu 上还有一种系统级注册方式：
   ```bash
   sudo update-alternatives --install /usr/bin/java java /usr/java/jdk1.8.0_161/bin/java 1
   sudo update-alternatives --config java
   ```
   它能保证即使不配 `PATH` 也有 `java` 命令，但 `JAVA_HOME` 仍需单独设置。是否使用以团队约定为准。
3. **32 位 / 64 位**。`jdk-8-linux-x64.tar.gz` 中的 `x64` 表示 64 位；JDK 8 之后的版本官方不再提供 32 位 Linux 包。`uname -m` 输出 `x86_64` 才是 64 位。
4. **tarball 与 RPM 包的区别**。如果下载的是 `.rpm` 包，安装方式是 `rpm -ivh jdk-8u161-linux-x64.rpm`，它会自己写环境变量（通过 `/etc/profile.d/` 下的脚本）并用 `alternatives` 注册。tarball 方式则完全手工。
5. **权限问题**。解压到 `/usr/java` 需要 root；忘记加 sudo 会报 `Permission denied`。也可以把 JDK 放到普通用户有权限的目录（如 `/opt/jdk`），然后把 `JAVA_HOME` 指过去。
6. **目录名带下划线**。`jdk1.8.0_161` 中的下划线在 shell 里没问题，但要注意 `JAVA_HOME` 必须与实际目录**完全一致**（包括更新号），否则 Tomcat 启动会报 `Neither the JAVA_HOME nor the JRE_HOME environment variable is defined`。
7. **Tomcat 找不到 JAVA_HOME**。除了上面的目录名问题，另一个常见原因是 Tomcat 由 systemd 启动、环境变量未继承。解决办法是在 `setenv.sh` 里显式设置，或在 unit 文件里加 `Environment=`。
8. **不要把 JDK 放在会被清理的目录**。比如 `/tmp`、或经常被 CI 清理的工作目录，升级后 `JAVA_HOME` 会失效。
9. **JDK 8 与后续版本的差异**。JDK 9 引入模块化（JPMS）后，目录结构变化较大：不再有独立的 `jre/` 目录，`$JAVA_HOME/jre/lib/security/java.security` 这个路径在 JDK 11+ 上不存在（对应的是 `$JAVA_HOME/conf/security/java.security`）。因此 3.5 节的路径**仅适用于 JDK 8**，其他版本请以具体版本为准。
10. **JDK 8 的授权变化**。Oracle JDK 8 在 2019 年 1 月之后发布的更新版本商业用途需要付费订阅；生产环境如需长期支持，通常会转向 OpenJDK 发行版或付费订阅，这一点选型时需要留意。

### 4.11 多版本 JDK 共存时的切换做法

多版本共存时，最简单也最不容易出错的做法是"改一个文件 + 重新 source"：

```bash
# 每个版本一个独立的环境脚本
ls /etc/profile.d/
# jdk8.sh  jdk17.sh

# 切换：把当前版本脚本里的 JAVA_HOME 指向目标版本
sudo vi /etc/profile.d/jdk.sh
source /etc/profile.d/jdk.sh
java -version
```

如果团队习惯用命令行交互切换，可以写一个简单的切换脚本（思路示例，路径与版本号按实际调整）：

```bash
#!/bin/bash
# 用法：switch-jdk 8 | 17
set -e
VER="$1"
case "$VER" in
  8)  TARGET=/usr/java/jdk1.8.0_161 ;;
  17) TARGET=/usr/java/jdk-17.0.9+9 ;;
  *)  echo "未知版本：$VER"; exit 1 ;;
esac
[ -d "$TARGET" ] || { echo "目录不存在：$TARGET"; exit 1; }
sudo tee /etc/profile.d/jdk.sh >/dev/null <<EOF
export JAVA_HOME=$TARGET
export JRE_HOME=\${JAVA_HOME}/jre
export CLASSPATH=.:\${JAVA_HOME}/lib:\${JRE_HOME}/lib
export PATH=\${JAVA_HOME}/bin:\$PATH
EOF
echo "已切换到 $TARGET，新开的登录会话生效；当前会话请执行 source /etc/profile.d/jdk.sh"
```

要注意的是：这种切换只影响**之后启动的进程**。已经跑起来的 Java 服务不会因为改环境变量而换 JVM——必须重启服务，并且重启时用新的环境（systemd 场景下重新 `systemctl restart` 即可，因为 unit 启动时会重新读取 `Environment=` 或重新执行启动脚本）。

### 4.12 JDK 升级的标准流程

升级 JDK 比首次安装多几个"防踩坑"动作，建议按下面的顺序做：

1. **先确认应用对 JDK 版本的兼容范围**。老应用（尤其用了 `sun.misc.Unsafe`、反射访问 JDK 内部类、依赖特定 GC 参数）升级到 8 以上可能直接报错。可以先用 `jdeps` 做一次静态检查（JDK 8+ 自带）：
   ```bash
   jdeps -jdkinternals your-app.jar
   ```
   输出里会列出对 JDK 内部 API 的引用，这些是升级的高风险点。
2. **新版本解压到并列目录，不要覆盖旧目录**。这样随时可以回滚：只要把 `JAVA_HOME` 改回旧目录并重启服务即可。
3. **重新确认 `java.security` 的修改**。新版本目录下的配置文件是新的，第 3.5 节的 `securerandom.source` 修改需要重新做一遍，否则"启动加速"会失效。
4. **在测试环境完整回归**。包括启动日志、GC 日志、JNI 依赖库（`ldd` 检查）、字体与图形相关功能（JDK 8 以后的字体渲染行为有变化）。
5. **灰度上线**：先升级一台机器，观察一段时间（至少覆盖一个业务高峰），确认无异常再推广。
6. **保留旧版本至少一个迭代周期**，确认稳定后再删除。

### 4.13 权限与安全细节

- JDK 目录的权限建议保持 `root:root` + `755`，只读即可满足运行需求，避免应用目录被意外写入。
- 不要把 JDK 放在可被所有用户写入的目录（如 `/tmp`），否则可能被替换类文件或 `rt.jar` 造成提权风险。
- 若服务器开启了 SELinux，自定义目录下的 Java 进程可能因为安全上下文不匹配而无法读取文件（例如日志目录写入失败）。排查时先看 `/var/log/audit/audit.log`，必要时用 `chcon -R --reference=/usr/lib/jvm <你的JDK目录>` 参照系统 JDK 的上下文设置。是否需要调整取决于具体环境与策略，**以具体环境的策略为准**。
- 线上服务的启动脚本里建议显式校验 `JAVA_HOME`：
  ```bash
  if [ -z "$JAVA_HOME" ] || [ ! -x "$JAVA_HOME/bin/java" ]; then
    echo "错误：JAVA_HOME 未正确设置或 java 不可执行" >&2
    exit 1
  fi
  ```
  这类前置检查能把"环境变量没继承"的问题在启动第一秒就暴露出来，而不是等到应用启动一半才失败。

### 4.14 多版本切换与升级的决策

```mermaid
flowchart TD
    A[需要换 JDK 版本] --> B{只是临时切一下?}
    B -->|是| B1[改 /etc/profile.d/jdk.sh 的 JAVA_HOME<br/>source 后当前会话生效]
    B -->|否| C[评估应用兼容性<br/>jdeps -jdkinternals app.jar]
    C --> D{有内部 API 引用?}
    D -->|有| D1[先在测试环境改造<br/>不要直接升级生产]
    D -->|无| E[新版本解压到并列目录<br/>不要覆盖旧目录]
    E --> F[改 JAVA_HOME 指向新目录]
    F --> G[重做 java.security 修改]
    G --> H[测试环境完整回归<br/>启动日志 GC 日志 JNI 字体]
    H --> I{通过?}
    I -->|否| I1[改回旧 JAVA_HOME 重启<br/>并列目录保证秒级回滚]
    I -->|是| J[灰度升级一台<br/>观察一个业务高峰]
    J --> K[全量推广<br/>旧版本保留一个迭代周期]
```

图解说明：

- 多版本共存的关键是「并列目录 + 改一个变量」，永远不要覆盖旧目录，否则出问题没有回滚路径。
- 升级前用 `jdeps` 静态检查内部 API 引用，是成本最低的风险预判手段；`sun.misc.Unsafe`、反射访问内部类是高危信号。
- 已运行的 Java 进程不会因为改环境变量而换 JVM，必须重启服务；systemd 场景下重启时会重新读取 `Environment=`。

## 五、小结

- Linux 上手工装 JDK = **解压 tarball 到固定目录** + **配置 JAVA_HOME / PATH 等环境变量** + **验证**。
- 标准流程：`rpm -qa | grep java` 查看旧版本（必要时 `rpm -e --nodeps` 卸载）→ `tar -zxvf` 解压 → `mv` 到 `/usr/java` → 编辑 `/etc/profile`（推荐 `/etc/profile.d/jdk.sh`）写 `JAVA_HOME`/`JRE_HOME`/`CLASSPATH`/`PATH` → `source` 生效 → `java -version` / `javac -version` 验证。
- 三个关键细节：`PATH` 里新 JDK 放在最前；`source` 只对当前会话有效，systemd 进程不读 `/etc/profile`；`java -version` 输出在 stderr。
- Tomcat 启动慢的经典原因是 `SecureRandom` 阻塞在 `/dev/random` 上，把 `$JAVA_HOME/jre/lib/security/java.security` 中的 `securerandom.source` 改为 `file:/dev/./urandom` 即可；也可以用 `-Djava.security.egd=file:/dev/./urandom` 在应用层覆盖。该路径是 JDK 8 特有的，其他版本请以具体版本为准。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
- [linux-yum离线包](linux-yum-offline-packages.md)
