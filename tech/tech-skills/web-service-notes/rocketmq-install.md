---
title: RocketMq<安装>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# RocketMq<安装>

> **一句话**：RocketMQ 装起来就三件事——**JDK 要对、路径别带空格、NameServer 先于 Broker 启动**，剩下的报错基本都能归到这三类。

> 原文记录的部署环境为 **Windows + RocketMQ 4.2.0 + JDK 1.8**。本篇在完整保留原文步骤与命令的基础上，补充原理说明、Linux 部署、验证方法与常见问题。**涉及参数、脚本名、默认值的部分，请以实际下载的版本与官方文档为准。**

## 一、预备环境

### 1.1 系统

原文：**Windows**。

补充说明：

- Windows 适合本地开发与功能验证；生产环境建议 Linux（RocketMQ 的脚本、权限、文件句柄与页缓存行为在 Linux 上更成熟）；
- Linux 下建议使用 64 位发行版（CentOS/Rocky/Alma、Ubuntu 等），并关闭或放行相关端口的防火墙限制。

### 1.2 环境

原文：**JDK1.8、Maven、Git**。

| 组件 | 是否必需 | 用途 |
| --- | --- | --- |
| **JDK 1.8** | 必需 | 运行 NameServer、Broker、Console 都是 Java 进程。4.x 以 JDK 8 为主；5.x 也有对应 JDK 要求，**以具体版本为准** |
| **Maven** | 编译控制台时必需 | 只有从源码编译 rocketmq-console / rocketmq-dashboard 才需要 |
| **Git** | 拉源码时必需 | `git clone` 控制台源码仓库 |

三个组件的依赖关系与用途：

```mermaid
flowchart TD
    A["准备部署 RocketMQ"] --> B["JDK 1.8（必需）"]
    A --> C["Maven（可选）"]
    A --> D["Git（可选）"]
    B --> B1["NameServer 进程"]
    B --> B2["Broker 进程"]
    B --> B3["Console 控制台进程"]
    C --> C1["编译 rocketmq-console / dashboard"]
    D --> D1["git clone 控制台源码"]
    C1 --> B3
    D1 --> C1
    B1 --> E["必须先启动<br/>监听 9876"]
    E --> B2
    B2 --> F["客户端收发消息<br/>10911 / 10909 / 10912"]
```

图解说明：

- **JDK 是唯一的硬依赖**：NameServer、Broker、控制台都是 Java 进程，版本不对会在类加载阶段就报错。
- Maven 与 Git 只在「从源码编译控制台」时才需要；直接用官方 Binary 包部署 RocketMQ 本体不需要它们。
- 图中下方的箭头是**启动顺序约束**：Broker 启动时要向 NameServer 注册，所以必须 NameServer 先起，否则 Broker 注册失败、客户端拿不到路由。
- 这条链路也解释了后面「控制台能开但看不到数据」的原因——控制台连的是 NameServer，NameServer 或 Broker 没起来它就是空的。

安装后自检：

```bash
java -version
mvn -v
git --version
```

预期会打印各自的版本号。注意 `java -version` 要显示 1.8（或目标版本），且确认 `JAVA_HOME` 已配置、`%JAVA_HOME%\bin`（Linux 为 `$JAVA_HOME/bin`）在 `Path` 中。

> **重要**：JDK 必须与 RocketMQ 版本匹配。若 `JAVA_HOME` 指向错误版本，启动脚本会在加载类时报错。

## 二、RocketMQ 部署

### 2.1 下载

原文要点：

> 1.1 地址：http://rocketmq.apache.org/release_notes/release-notes-4.2.0/
>
> 1.2 选择'Binary'进行下载
>
> 1.3 解压已下载工程

补充说明：

- 官网的 Release Notes 页面会列出各版本的下载项，**要选 "Binary"（二进制包）而不是 "Source"（源码包）**——源码包需要自己编译，体积大且耗时；Binary 包解压即用；
- 4.2.0 是较早的版本，包含 `bin`（启动脚本）、`conf`（配置模板）、`lib`（依赖 jar）、`benchmark` 等目录；
- 解压路径**不要包含空格与中文**，否则 Windows 脚本容易出问题。建议如 `D:\rocketmq` 或 Linux 下的 `/opt/rocketmq`；
- 新版本（5.x）下载包结构与启动方式有差异（多了 Proxy 组件），**请以对应版本文档为准**。

目录结构（4.x 二进制包）：

```text
rocketmq-all-4.2.0-bin-release/
├── bin/          启动与运维脚本（mqnamesrv、mqbroker、mqadmin、runserver、runbroker...）
├── conf/         配置模板（broker.conf、logback_*.xml 等）
├── lib/          依赖 jar
└── benchmark/    压测脚本
```

图解说明：

- `bin/` 是**操作入口**：`mqnamesrv`/`mqbroker` 负责启动，`mqadmin` 负责运维查询，真正的 JVM 参数在 `runserver`/`runbroker` 里——所以报「找不到主类」要改的是 `runserver.cmd`/`runbroker.cmd`，不是 `mqnamesrv.cmd`。
- `conf/` 放配置模板，生产部署用 `-c ..\conf\broker.conf` 显式指定，避免依赖脚本里的默认值。
- `lib/` 是全部依赖 jar，也是 `CLASSPATH` 拼接的来源——路径带空格时这里最先出问题。
- `benchmark/` 是压测脚本，日常部署用不到，可以忽略。

### 2.2 配置

原文要点：

> 2.1 系统环境变量配置
>
> 变量名：ROCKETMQ_HOME
>
> 变量值：MQ解压路径\MQ文件夹名
>
> 2.2 重启服务器

补充说明：

- `ROCKETMQ_HOME` 指向**解压后的根目录**（即包含 `bin`、`conf`、`lib` 的那一层），不是 `bin` 目录；
- 启动脚本（`mqnamesrv.cmd`、`mqbroker.cmd`、`.sh`）依赖这个变量定位 `conf` 与 `lib`；
- **"重启服务器"的目的是让新环境变量在所有进程中生效**。实际上更轻量的做法是：重新打开一个 cmd 窗口（旧窗口的环境变量不会刷新），或重启资源管理器；重启机器是最稳妥的做法；
- 也可以不配环境变量，直接在启动时用 `-c` 指定配置文件（见下文），但配 `ROCKETMQ_HOME` 更省心。

Windows 配置示意：

```text
变量名：ROCKETMQ_HOME
变量值：D:\rocketmq\rocketmq-all-4.2.0-bin-release
```

验证：

```bash
echo %ROCKETMQ_HOME%     # Windows cmd
echo $ROCKETMQ_HOME      # Linux bash
```

### 2.3 启动

原文要点：

> 3.1 启动 NAMESERVER
>
> Cmd 命令框执行进入至'MQ文件夹\bin'下，然后执行'start mqnamesrv.cmd'，启动 NAMESERVER。成功后会弹出提示框，此框勿关闭。
>
> 3.2 启动 BROKER
>
> Cmd 命令框执行进入至'MQ文件夹\bin'下，然后执行'start mqbroker.cmd -n 127.0.0.1:9876 autoCreateTopicEnable=true'，启动 BROKER。成功后会弹出提示框，此框勿关闭。
>
> 假如弹出提示框提示'错误: 找不到或无法加载主类 xxxxxx'。打开 runbroker.cmd，然后将'%CLASSPATH%'加上英文双引号。保存并重新执行 start 语句。

整个启动过程是一条**有先后顺序**的链路，顺序错了就会「启动了但用不了」：

```mermaid
flowchart TD
    A["解压到无空格路径<br/>D:\rocketmq"] --> B["配置 ROCKETMQ_HOME<br/>指向解压根目录"]
    B --> C["重开 cmd 窗口<br/>（或重启机器）让变量生效"]
    C --> D["cd %ROCKETMQ_HOME%\bin"]
    D --> E["start mqnamesrv.cmd"]
    E --> F{"日志出现<br/>Name Server boot success ?"}
    F -->|否| F1["检查 JAVA_HOME / 端口 9876 占用"]
    F -->|是| G["start mqbroker.cmd -n 127.0.0.1:9876"]
    G --> H{"日志出现<br/>broker boot success ?"}
    H -->|否| H1["找不到主类 → 给 %CLASSPATH% 加双引号<br/>内存不足 → 调小 runbroker 的 -Xmx"]
    H -->|是| I["可选：启动控制台<br/>java -jar rocketmq-console-ng-1.0.0.jar"]
    I --> J["浏览器访问 http://127.0.0.1:8080"]
    J --> K["mqadmin clusterList 验证注册成功"]
```

图解说明：

- 顺序是**环境变量 → NameServer → Broker → 控制台 → 验证**，每一步都依赖上一步的产物，跳步就会出现「进程在但没数据」。
- 图中两个判断框对应两类最高频报错：NameServer 起不来多半是 JDK 或端口问题；Broker 起不来多半是 `CLASSPATH` 空格或堆内存不足。
- Windows 下 `start` 会开新窗口，**关窗口等于杀进程**，这是「昨天好好的今天连不上」的常见原因。
- 最后一步用 `mqadmin clusterList` 确认 Broker 已注册到 NameServer，比只看「窗口没报错」可靠得多。

#### 2.3.1 NameServer

```bash
cd %ROCKETMQ_HOME%\bin
start mqnamesrv.cmd
```

- `start` 是 Windows 的命令，作用是**在新窗口中启动进程**，这样 NameServer 独立运行、日志可见；
- **"此框勿关闭"**：关闭窗口即终止 NameServer 进程，服务不可用；
- NameServer 默认监听 **9876** 端口（`listenPort`，可在配置中修改）；
- 启动成功后日志会打印 `The Name Server boot success. serializeType=JSON` 之类的提示（措辞以具体版本为准）；
- 也可以**前台运行**（不弹新窗口）便于看日志：`mqnamesrv.cmd`。

#### 2.3.2 Broker

```bash
cd %ROCKETMQ_HOME%\bin
start mqbroker.cmd -n 127.0.0.1:9876 autoCreateTopicEnable=true
```

参数说明：

| 参数 | 含义 |
| --- | --- |
| `-n 127.0.0.1:9876` | NameServer 地址，多个用**分号**分隔（如 `-n 192.168.1.1:9876;192.168.1.2:9876`） |
| `autoCreateTopicEnable=true` | 允许自动创建 Topic（发送/订阅不存在的 Topic 时自动建）。**仅适合开发测试**；生产应关闭，改用 `mqadmin updateTopic` 显式创建 |

补充：

- 4.x 的 `mqbroker.cmd` 支持 `-c` 指定配置文件（推荐生产使用），例如：
  ```bash
  start mqbroker.cmd -n 127.0.0.1:9876 -c ..\conf\broker.conf
  ```
  部分版本脚本会提示"请使用 `-c` 指定配置文件"，**以具体版本脚本提示为准**；
- Broker 默认端口：**10911**（客户端通信）、**10909**（VIP 通道 / fastremoting）、**10912**（HA 主从同步），以及 NameServer 的 9876，都需要在防火墙放行；
- Broker 启动成功日志会打印 `The broker[brokerName, brokerId] boot success.`（措辞以具体版本为准）。

#### 2.3.3 经典报错：找不到或无法加载主类

原文给出的解法：

> 打开 runbroker.cmd，然后将'%CLASSPATH%'加上英文双引号。保存并重新执行 start 语句。

这个报错的机理用图看最直观——问题不在 jar，而在**命令行被空格拆成了几段**：

```text
ROCKETMQ_HOME = C:\Program Files\rocketmq      ← 路径里有空格

修改前：java -cp %CLASSPATH% Main
  实际展开：java -cp C:\Program Files\rocketmq\lib\a.jar;C:\Program Files\... Main
  JVM 看到：-cp C:\Program        ← 被空格截断
            Files\rocketmq\lib\a.jar;C:\Program   ← 被当成主类名
            Files\...                              ← 又一个主类名
  结果：    错误: 找不到或无法加载主类

修改后：java -cp "%CLASSPATH%" Main
  JVM 看到：-cp "C:\Program Files\rocketmq\lib\a.jar;C:\Program Files\..."
  结果：    整段被当作一个 classpath 字符串，正常启动
```

图解说明：

- `cmd` 用**空格**切分命令行参数，它不理解「路径里也可以有空格」这件事，于是 `C:\Program Files\...` 被拆成 `C:\Program` 和 `Files\...` 两段。
- 加上英文双引号后，shell 会把引号内的内容整体当作一个参数传给 JVM，classpath 就不再被截断。
- 更彻底的解法是**换掉带空格的路径**（如 `D:\rocketmq`），这样连 `runserver.cmd`、`mqadmin.cmd` 里的同类问题一并消失。
- 注意必须是**英文双引号**，中文引号在 cmd 里不生效；另外 `runserver.cmd`（NameServer 用）有完全相同的问题，要一起改。

原因分析：

- `runbroker.cmd`（以及 `runserver.cmd`）在拼接 `CLASSPATH` 时，如果 `ROCKETMQ_HOME` 路径中**含有空格**（例如 `C:\Program Files\...`），`java -cp %CLASSPATH%` 会把路径拆成多段，导致 JVM 找不到主类；
- 修复方式是把 `%CLASSPATH%` 用**英文双引号**括起来：

```bat
rem 修改前（示意）
java -server -Xms8g -Xmx8g ... -cp %CLASSPATH% org.apache.rocketmq.broker.BrokerStartup %*

rem 修改后（示意）
java -server -Xms8g -Xmx8g ... -cp "%CLASSPATH%" org.apache.rocketmq.broker.BrokerStartup %*
```

更彻底的规避方法：

1. **把 RocketMQ 解压到不含空格的路径**（如 `D:\rocketmq`），从根上避免；
2. 同样检查 `runserver.cmd`（NameServer 用）、`mqadmin.cmd` 是否有相同问题；
3. 确认 `JAVA_HOME` 正确且 `java` 在 `Path` 中。

## 三、RocketMQ 插件部署（管理控制台）

RocketMQ 本身没有自带 Web 控制台，需要额外部署一个可视化工具。原文使用的是 `rocketmq-externals` 里的 `rocketmq-console`。

> **版本提示**：`rocketmq-externals` 仓库中的 `rocketmq-console` 已不再活跃维护，社区目前推荐使用 **`rocketmq-dashboard`**（独立仓库）。原文步骤保留用于复现旧环境；新项目建议改用 rocketmq-dashboard，配置项与启动方式**以该仓库 README 为准**。

控制台不是 RocketMQ 自带的，需要「拉源码 → 改配置 → 编译 → 运行」四步：

```mermaid
flowchart LR
    A["git clone<br/>rocketmq-externals"] --> B["进入 rocketmq-console<br/>src/main/resources"]
    B --> C["改 application.properties<br/>server.port=8080<br/>rocketmq.config.namesrvAddr=127.0.0.1:9876"]
    C --> D["mvn clean package<br/>-Dmaven.test.skip=true"]
    D --> E["target/rocketmq-console-ng-1.0.0.jar"]
    E --> F["java -jar ...jar"]
    F --> G["浏览器 http://127.0.0.1:8080"]
    C -.->|"配置被打进 jar<br/>改完必须重新编译"| D
```

图解说明：

- 这是一条**编译链**而不是安装链：`application.properties` 在 `src/main/resources` 下，会被打进最终的 jar，所以**改完配置必须重新 `mvn package`**，直接改 target 里的文件不生效。
- 首次构建要联网下载大量依赖，内网环境需先配好 Maven 镜像，否则会卡在依赖解析上。
- `-Dmaven.test.skip=true` 同时跳过测试的编译与执行，比 `-DskipTests`（只跳过执行）更快。
- 控制台本质是一个连 NameServer 的 Spring Boot 应用，所以它能否看到数据，取决于 NameServer/Broker 是否存活、`namesrvAddr` 是否配对。

### 3.1 下载

原文要点：

> 地址：https://github.com/apache/rocketmq-externals.git
>
> 下载完成之后，进入'rocketmq-externals\rocketmq-console\src\main\resources'文件夹，打开'application.properties'进行配置。
>
> server.port=8080
>
> rocketmq.config.namesrvAddr=127.0.0.1:9876

补充说明：

```bash
# 方式一：git clone
git clone https://github.com/apache/rocketmq-externals.git
cd rocketmq-externals/rocketmq-console

# 方式二：直接下载 zip 后解压（无需 Git）
```

`application.properties` 配置说明：

| 配置项 | 含义 |
| --- | --- |
| `server.port=8080` | 控制台 Web 服务端口（Spring Boot） |
| `rocketmq.config.namesrvAddr=127.0.0.1:9876` | 要连接的 NameServer 地址，多个用分号分隔 |
| `rocketmq.config.dataPath`（可选） | 控制台自身数据（消费位点等）存放路径 |
| `rocketmq.config.isVIPChannel`（可选） | 是否使用 VIP 通道（`false` 可规避某些环境下连接 10909 端口的问题） |

注意：`application.properties` 在 `src/main/resources` 下，编译后会被打进 jar；**改完配置要重新编译打包**才会生效。

### 3.2 编译启动

原文要点：

> 进入'\rocketmq-externals\rocketmq-console'文件夹，执行'mvn clean package -Dmaven.test.skip=true'，编译生成。
>
> 编译成功之后，Cmd 进入'target'文件夹，执行'java -jar rocketmq-console-ng-1.0.0.jar'，启动'rocketmq-console-ng-1.0.0.jar'。

```bash
cd rocketmq-externals/rocketmq-console
mvn clean package -Dmaven.test.skip=true
```

参数说明：

- `clean`：清理上次构建产物；
- `package`：编译 + 打包（生成可执行 jar）；
- `-Dmaven.test.skip=true`：跳过测试编译与执行（注意：`-DskipTests` 只跳过执行不跳过编译，`-Dmaven.test.skip=true` 两者都跳过，后者更快）；
- 首次构建会下载大量依赖，需要联网且耗时较长；内网环境要配置 Maven 镜像。

构建产物：

```text
rocketmq-console/target/rocketmq-console-ng-1.0.0.jar
```

（jar 名称与版本号取决于你拉到的源码版本，**以实际构建结果为准**。）

启动：

```bash
cd target
java -jar rocketmq-console-ng-1.0.0.jar
```

启动成功后日志会打印 Spring Boot 的 `Started ... in X seconds`，并提示访问地址。生产部署建议加 JVM 参数并后台运行：

```bash
# Linux 后台运行并输出日志
nohup java -Xms512m -Xmx512m -jar rocketmq-console-ng-1.0.0.jar > console.log 2>&1 &
```

### 3.3 测试

原文要点：

> 浏览器中输入'127.0.0.1：配置端口'，成功后即可查看。

即访问：

```text
http://127.0.0.1:8080
```

如果配置了 `server.port=8080`，就用 8080；改了端口就用新端口。控制台能看到：

- **集群（Cluster）**：Broker 列表、主从关系、版本、启动时间；
- **主题（Topic）**：各 Topic 的队列数、消息量、状态；
- **消费者（Consumer）**：各消费组的连接、堆积量（Diff）、消费进度；
- **消息（Message）**：按 msgId / key / 时间范围查询消息详情与轨迹；
- **运维（Ops）**：在线运维命令（如重置位点、更新 Topic 配置）。

## 四、Linux 部署（补充）

生产环境更推荐 Linux，流程与 Windows 一致，但用 shell 脚本。

### 4.1 安装 JDK 与解压

```bash
# 安装 JDK 8（以 apt 系为例；rpm 系请用 yum/dnf）
sudo apt-get update
sudo apt-get install -y openjdk-8-jdk
java -version

# 上传并解压二进制包
sudo mkdir -p /opt/rocketmq
sudo tar -zxvf rocketmq-all-4.2.0-bin-release.tar.gz -C /opt/rocketmq
cd /opt/rocketmq/rocketmq-all-4.2.0-bin-release
```

### 4.2 配置环境变量

```bash
# /etc/profile.d/rocketmq.sh
export ROCKETMQ_HOME=/opt/rocketmq/rocketmq-all-4.2.0-bin-release
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$PATH:$ROCKETMQ_HOME/bin:$JAVA_HOME/bin
```

```bash
source /etc/profile.d/rocketmq.sh
echo $ROCKETMQ_HOME
```

### 4.3 调整 JVM 内存（重要）

4.x 的 `runserver.sh`（NameServer）默认堆较小，`runbroker.sh`（Broker）默认堆较大（常见为 8g 量级，**以实际脚本为准**）。测试机内存不足时会直接启动失败（报 `Could not reserve enough space for object heap`），需要改小：

```bash
# 编辑 bin/runbroker.sh，修改其中的 -Xms / -Xmx / -Xmn
vi $ROCKETMQ_HOME/bin/runbroker.sh
```

例如把 Broker 堆改为 1g（示例值，按机器内存调整）：

```bash
# 修改前（示意）：-Xms8g -Xmx8g -Xmn4g
# 修改后：
JAVA_OPT="${JAVA_OPT} -server -Xms1g -Xmx1g -Xmn512m"
```

同样可按需调整 `runserver.sh`（NameServer，4.x 默认常为 512m 量级）。**改动前请先备份脚本。**

### 4.4 启动与验证

```bash
# 前台启动 NameServer（可看日志，Ctrl+C 停止）
sh bin/mqnamesrv

# 后台启动 NameServer
nohup sh bin/mqnamesrv > $ROCKETMQ_HOME/logs/namesrv.log 2>&1 &

# 后台启动 Broker（指定 NameServer 与配置文件）
nohup sh bin/mqbroker -n 127.0.0.1:9876 -c conf/broker.conf > $ROCKETMQ_HOME/logs/broker.log 2>&1 &

# 查看 Java 进程：应能看到 NamesrvStartup 与 BrokerStartup
jps

# 查看日志
tail -f $ROCKETMQ_HOME/logs/namesrv.log
tail -f $ROCKETMQ_HOME/logs/broker.log

# 停止（先 Broker 后 NameServer）
sh bin/mqshutdown broker
sh bin/mqshutdown namesrv
```

```text
RocketMQ 启动后的进程与端口视图（单节点本地部署）

  客户端 / 控制台
        │
        ├──> 9876   NameServer   NamesrvStartup   ← 注册中心，Broker 与客户端都连它
        │              │
        │              │ Broker 启动时注册路由 + 定时心跳
        │              ▼
        └──> 10911  Broker        BrokerStartup    ← 客户端收发消息主端口
               10909  Broker                        ← VIP / fastremoting 通道
               10912  Broker                        ← HA 主从同步端口

  数据落盘位置
        $ROCKETMQ_HOME/store/
          ├── commitlog/     所有消息顺序追加
          ├── consumequeue/  各 Topic 队列的逻辑索引
          ├── index/         按 key / 时间戳的哈希索引
          └── config/        Topic、订阅关系等元数据
```

图解说明：

- **9876 只管「找路」，10911 才是「走数据」**：客户端先从 NameServer 拿到 Broker 地址，再直连 10911 收发消息，所以防火墙要放行的是这四个端口而不是只有 9876。
- 10912 是主从同步专用端口，单机部署用不到；集群里 Slave 靠它从 Master 拉数据。
- `store/` 是唯一需要备份与监控容量的目录，磁盘写满会导致 Broker 无法写入；`fileReservedTime` 决定消息保留多久。
- 容器/NAT 环境最容易踩的坑是：Broker 向 NameServer 上报的地址是 `127.0.0.1`，客户端拿到后连不上——这要靠 `brokerIP1` 显式指定。

`jps` 预期输出：

```text
1234 NamesrvStartup
5678 BrokerStartup
```

### 4.5 常用 broker.conf 关键项

```properties
brokerClusterName=DefaultCluster
brokerName=broker-a
brokerId=0                      # 0 表示 Master，非 0 表示 Slave
brokerIP1=192.168.1.10          # 客户端可见地址（多网卡/容器环境必须正确设置）
listenPort=10911
namesrvAddr=192.168.1.10:9876;192.168.1.11:9876
deleteWhen=04                   # 何时清理过期文件（凌晨 4 点）
fileReservedTime=48             # 消息保留时长（小时）
brokerRole=ASYNC_MASTER         # ASYNC_MASTER / SYNC_MASTER
flushDiskType=ASYNC_FLUSH       # ASYNC_FLUSH / SYNC_FLUSH
autoCreateTopicEnable=false     # 生产务必关闭
# storePathRootDir=/data/rocketmq/store
```

**`brokerIP1` 非常关键**：客户端从 NameServer 拿到的就是 Broker 上报的地址，容器/NAT/多网卡环境下若上报成 `127.0.0.1` 或内网地址，客户端会连不上。

### 4.6 集群部署要点

- **NameServer**：至少 2 台（建议 3 台，跨机房更好），各节点无状态、彼此不通信；
- **Broker**：多 Master 多 Slave，每个 Master 配一个 Slave；不同 Master 的 `brokerName` 必须不同（如 `broker-a`/`broker-b`），`brokerId=0` 为 Master；
- **从节点**：在 Slave 上设置 `brokerId=1`（或更大）、`brokerRole=SLAVE`，并指向同一个 `namesrvAddr`；
- **同步方式**：`SYNC_MASTER`（强一致，主备都写成功才返回）vs `ASYNC_MASTER`（性能高，可能丢消息）；
- **Dledger**（4.5+ 可选）：`enableDLegerCommitLog=true` 开启 Raft 选主与强一致同步（配置项与可用版本以官方文档为准）；
- **5.x**：需要额外部署 **Proxy** 组件，部署形态与 4.x 不同，**以对应版本文档为准**。

## 五、验证部署是否成功

```mermaid
flowchart TD
    A["部署完成"] --> B["jps 看进程<br/>NamesrvStartup + BrokerStartup"]
    B --> C{"两个进程都在吗?"}
    C -->|否| C1["看 logs/namesrv.log 与 broker.log<br/>排查 JDK / 端口 / 内存"]
    C -->|是| D["mqadmin clusterList -n 127.0.0.1:9876"]
    D --> E{"能列出 Broker<br/>地址与 TPS 吗?"}
    E -->|否| E1["Broker 未注册成功<br/>检查 -n 参数与网络"]
    E -->|是| F["mqadmin topicList / topicRoute"]
    F --> G["跑 quickstart 示例<br/>Producer + Consumer"]
    G --> H{"消息能发出并被消费吗?"}
    H -->|否| H1["检查 autoCreateTopicEnable<br/>或先 updateTopic 建 Topic"]
    H -->|是| I["打开控制台看 Topic 与消费进度<br/>部署验证通过"]
```

图解说明：

- 验证是**由内向外**逐层确认的：进程 → 注册 → 路由 → 实际收发 → 可视化，每一层失败都有明确的排查方向。
- 只看「窗口没报错」是不够的：Broker 进程活着但没注册到 NameServer 时，客户端同样拿不到路由。
- 示例 Producer 默认发到 `TopicTest` 并依赖 `autoCreateTopicEnable=true`；生产关闭自动创建后，必须先用 `mqadmin updateTopic` 建好 Topic。
- 最后一步用控制台看消费进度（Diff 列即堆积量），既能确认功能可用，也顺便验证了监控链路。

### 5.1 命令行验证

```bash
# 集群与 Broker 列表
sh bin/mqadmin clusterList -n 127.0.0.1:9876

# Topic 列表与路由
sh bin/mqadmin topicList -n 127.0.0.1:9876
sh bin/mqadmin topicRoute -n 127.0.0.1:9876 -t TopicTest

# Broker 状态
sh bin/mqadmin brokerStatus -n 127.0.0.1:9876 -b 127.0.0.1:10911
```

`clusterList` 能看到 Broker 地址、版本、`InTPS`、`OutTPS`、消息量，说明注册与心跳正常。

### 5.2 用示例生产者/消费者验证

4.x 二进制包自带示例类（`org.apache.rocketmq.example.quickstart.Producer/Consumer`），可以直接用脚本运行：

```bash
# 设置 NameServer 地址环境变量（示例脚本会读取 NAMESRV_ADDR）
export NAMESRV_ADDR=127.0.0.1:9876

# 生产者
sh bin/tools.sh org.apache.rocketmq.example.quickstart.Producer

# 消费者（另开终端）
sh bin/tools.sh org.apache.rocketmq.example.quickstart.Consumer
```

Windows 下：

```bash
set NAMESRV_ADDR=127.0.0.1:9876
call bin\tools.cmd org.apache.rocketmq.example.quickstart.Producer
call bin\tools.cmd org.apache.rocketmq.example.quickstart.Consumer
```

生产者输出示例（会打印 `SendResult [sendStatus=SEND_OK, ...]`），消费者输出示例：

```text
Consumer Started.
Recv Message: ... body=Hello RocketMQ 0
Recv Message: ... body=Hello RocketMQ 1
...
```

看到消息能正常发出并被消费，说明 NameServer + Broker + 客户端全链路打通。

> 提示：示例 Producer 默认会发送到 `TopicTest` 并依赖 `autoCreateTopicEnable=true`；若关闭了自动创建，需先用 `mqadmin updateTopic` 建好 Topic。

### 5.3 端口连通性

```bash
# Linux
ss -lntp | grep -E '9876|10911|10909|10912'

# Windows
netstat -ano | findstr 9876
netstat -ano | findstr 10911

# 从客户端机器测试
telnet 127.0.0.1 9876
telnet 127.0.0.1 10911
```

## 六、常见问题与注意事项

1. **"找不到或无法加载主类"**：最常见原因是路径含空格导致 `CLASSPATH` 被拆分。按原文给 `%CLASSPATH%` 加英文双引号，或把 RocketMQ 放到无空格路径。**同时检查 `runserver.cmd` / `mqadmin.cmd`。**
2. **启动即退出 / 内存不足**：Broker 默认堆较大，测试机内存不够会报 `Could not reserve enough space for object heap`。调小 `runbroker.sh`/`runbroker.cmd` 中的 `-Xms -Xmx -Xmn`。
3. **JDK 版本不对**：`JAVA_HOME` 指向错误版本会报类加载错误或 `UnsupportedClassVersionError`。用 `java -version` 确认。
4. **Broker 启动后客户端连不上**：检查 `brokerIP1` 是否为客户端可达的地址、端口 10911/10909 是否被防火墙拦截、NameServer 地址是否正确（分号分隔）。
5. **端口冲突**：9876 / 10911 / 10909 / 10912 被占用会导致启动失败，先排查端口占用。
6. **窗口被关闭**：Windows 下 `start` 弹出的窗口即进程，关闭即停止服务。生产建议用服务化/守护进程管理。
7. **自动创建 Topic**：`autoCreateTopicEnable=true` 只适合开发。生产关闭后用 `mqadmin updateTopic -n ... -t ... -c ...` 显式创建，并规划好队列数（队列数决定消费并发上限）。
8. **控制台编译失败**：多为网络/Maven 仓库问题或 JDK 版本不匹配。加 `-Dmaven.test.skip=true` 加速；必要时配置镜像仓库；`rocketmq-console` 已不活跃维护，建议改用 `rocketmq-dashboard`。
9. **控制台能开但看不到数据**：检查 `rocketmq.config.namesrvAddr` 是否正确、NameServer/Broker 是否存活、端口是否可达。
10. **日志在哪**：4.x 默认在 `$ROCKETMQ_HOME/logs/`（`namesrv.log`、`broker.log`）；Windows 下同样在 `logs` 目录或用户目录。
11. **数据目录与清理**：`storePathRootDir`（默认在 `$ROCKETMQ_HOME/store`）存放 CommitLog/ConsumeQueue；磁盘满会导致 Broker 无法写入，`fileReservedTime` 控制消息保留时长（默认 48 小时量级，**以具体版本为准**）。
12. **升级与迁移**：升级前备份 `store` 目录与配置文件；4.x 与 5.x 差异大（Proxy、Topic 类型、客户端 API），**跨大版本升级务必按官方文档操作**。
13. **不要用 root 直接跑生产服务**：建议用独立用户，并保证 store 目录权限正确。
14. **时间同步**：集群各节点应启用 NTP，时钟漂移会影响延迟消息、定时任务与监控数据。

## 七、小结

- **环境**：JDK 1.8（必需）、Maven（编译控制台用）、Git（拉源码用）。
- **部署四步**：下载 Binary 包并解压到**无空格路径** → 配置 `ROCKETMQ_HOME` 并**重启（或重开终端）** → `start mqnamesrv.cmd` 启 NameServer（9876）→ `start mqbroker.cmd -n 127.0.0.1:9876 autoCreateTopicEnable=true` 启 Broker（10911），**弹出的窗口不要关闭**。
- **典型报错**："错误: 找不到或无法加载主类" → 打开 `runbroker.cmd`，给 `%CLASSPATH%` 加**英文双引号**，保存后重新执行。
- **控制台**：`git clone https://github.com/apache/rocketmq-externals.git` → 改 `rocketmq-console/src/main/resources/application.properties`（`server.port=8080`、`rocketmq.config.namesrvAddr=127.0.0.1:9876`）→ `mvn clean package -Dmaven.test.skip=true` → `java -jar rocketmq-console-ng-1.0.0.jar` → 浏览器访问 `http://127.0.0.1:8080`。新项目建议改用 `rocketmq-dashboard`。
- **Linux 生产**：调整 `runbroker.sh` 的堆大小、用 `-c conf/broker.conf` 启动、关闭 `autoCreateTopicEnable`、正确设置 `brokerIP1`、NameServer 至少两台、Master/Slave 用 `brokerId` 区分。
- **验证**：`jps` 看进程 → `mqadmin clusterList/topicList` 看注册 → 用 quickstart 示例 Producer/Consumer 实际收发一条消息 → 在控制台观察 Topic 与消费进度。
- 涉及版本差异（4.x vs 5.x、脚本参数、默认值、仓库维护状态）时，**以实际版本与官方文档为准**。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-introduction-2.md)
- [elasticsearch-介绍](elasticsearch-introduction.md)
- [elasticsearch-安装](elasticsearch-install.md)
- [mongodb-介绍](mongodb-introduction.md)
- [mongodb-安装](mongodb-install.md)
