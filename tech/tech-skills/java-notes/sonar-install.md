---
title: Sonar<安装>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Sonar<安装>

> **一句话**：SonarQube = 服务端 + 外部数据库 + 扫描器 + 插件四件套；装完服务端只是第一步，跑通一次扫描并接上质量门才算部署完成。

Sonar<安装>

## 一、背景：Sonar 是什么、为什么要装

Sonar（通常指 **SonarQube**，旧称 Sonar）是一套开源的代码质量管理平台。它通过静态代码分析（Static Code Analysis）扫描源代码，识别**代码异味（Code Smell）**、**缺陷（Bug）**、**安全漏洞（Vulnerability）**、**重复代码**、**复杂度超标**、**单元测试覆盖率不足**等问题，并按项目/版本把这些问题聚合到 Web 仪表盘上，配合「质量门（Quality Gate）」在持续集成（CI）流水线中做准入拦截。

核心架构由四个部分组成：

| 组件 | 职责 |
| --- | --- |
| **SonarQube Server** | 承载 Web 控制台、规则库、问题存储与质量门判定；含 Web 服务、计算引擎（Compute Engine）、搜索引擎 |
| **Database** | 存储规则、问题、快照、项目度量等元数据（生产环境必须用外部关系数据库） |
| **Scanner** | 运行在 CI/本地，执行扫描并把结果推给 Server（`sonar-scanner`、Maven 插件、Gradle 插件、Jenkins 插件等） |
| **插件** | 提供语言解析器与规则集（Java、C#、C++、JS、Python 等） |

本篇笔记记录的是**在 Windows 本地环境把 SonarQube 5.3 跑起来**的完整过程（使用 MySQL 作为外部数据库）。文末会说明新版本的差异。

四件套之间的关系画出来是这样的：

```mermaid
flowchart LR
    subgraph CLIENT["扫描侧（CI 节点 / 本地）"]
        direction TB
        SRC["项目源码<br/>src/main/java"] --> SC["Scanner<br/>sonar-scanner / mvn sonar:sonar"]
        SC --> PL["语言解析器插件<br/>Java / JS / C# / Python ..."]
        SC --> COV["覆盖率报告<br/>JaCoCo xml"]
    end
    subgraph SERVER["SonarQube Server"]
        direction TB
        WEB["Web 服务<br/>:9000 控制台"]
        CE["Compute Engine<br/>异步处理报告"]
        ES["搜索引擎<br/>ES 索引"]
        RULE["规则库<br/>Quality Profile"]
    end
    DB[("外部数据库<br/>MySQL / PostgreSQL<br/>规则、问题、快照、度量")]
    SC -->|上传分析报告| CE
    CE --> DB
    CE --> ES
    CE --> RULE
    WEB --> DB
    WEB --> ES
    WEB --> RULE
    WEB --> QG["质量门判定<br/>Quality Gate"]
    QG -->|通过/不通过| CI["CI 流水线<br/>waitForQualityGate"]
    QG --> DASH["项目仪表盘<br/>问题 / 重复率 / 覆盖率 / 复杂度"]
```

图解说明：

- 扫描器**只负责分析并上传报告**，真正的规则判定与入库在服务端的计算引擎里异步完成。
- 数据库是唯一的「事实来源」：规则、问题、快照、度量全在库里，备份只需要备份数据库。
- Web 与 CE 是两类角色：多实例部署时 Web 可以水平扩展，但只能有一个节点承担 CE。
- 质量门是连接 SonarQube 与 CI 的关键部件——它把「代码质量」翻译成流水线可以判断的通过/失败。



## 二、下载

sonar 下载地址：http://www.sonarqube.org/downloads/

下载页提供两种发行包：

- **SonarQube Server**：服务端（本笔记要装的就是它）。5.x 时代提供 zip 包，解压即用，**自带 Tomcat 容器**，无需额外安装应用服务器。
- **SonarQube Runner / Scanner**：客户端扫描器，负责分析代码并上报结果。

下载建议：选择与你的 JDK 版本、数据库版本相匹配的发行包。SonarQube 5.x 需要 **Java 8（1.8）** 运行环境；更高版本的 SonarQube 对 JDK 的要求各不相同（例如后续版本要求 JDK 11/17），**以具体版本官方文档的系统要求为准**。解压路径不要包含空格与中文，避免脚本解析路径出错。

本例解压路径为：`D:\sonar\sonarqube-5.3\sonarqube-5.3\`

## 三、配置

### 3.1 准备数据库

打开 mysql，新建一个数据库 sonar，用户/密码：sonar/sonar。

对应的建库建号语句（按实际环境调整权限范围）：

```sql
-- 1. 建库：字符集必须是 utf8，排序规则用 utf8_bin（SonarQube 官方要求）
CREATE DATABASE sonar CHARACTER SET utf8 COLLATE utf8_bin;

-- 2. 建用户并授权
CREATE USER 'sonar'@'%' IDENTIFIED BY 'sonar';
GRANT ALL PRIVILEGES ON sonar.* TO 'sonar'@'%';
FLUSH PRIVILEGES;
```

注意几个坑：

- **字符集必须是 utf8 + utf8_bin**。如果用 `utf8mb4` 或 `utf8_general_ci`，部分版本的 SonarQube 会在启动校验时报错或运行异常（以具体版本为准）。5.3 时代 SonarQube 自身会创建全部表结构，不需要你手工执行建表脚本。
- **存储引擎必须是 InnoDB**。MyISAM 不支持事务与行锁，会导致 SonarQube 启动检查失败。
- 授予的是 `sonar` 库的全部权限即可，不需要全局权限；应用只在启动迁移（migrate）与运行期读写该库。
- 远程数据库需要确认 MySQL 服务端监听地址（`bind-address`）与防火墙放通了 3306 端口。

### 3.2 修改 sonar.properties

打开 sonarqube 安装目录下的 `D:\sonar\sonarqube-5.3\sonarqube-5.3\conf\sonar.properties` 文件，配置数据库连接：

```properties
sonar.jdbc.url=jdbc:mysql://172.16.30.228:3306/qjfsonar?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance
sonar.jdbc.username=sonar
sonar.jdbc.password=sonar
sonar.sorceEncoding=UTF-8
sonar.login=admin
sonar.password=admin
```

逐项说明：

| 配置项 | 说明 |
| --- | --- |
| `sonar.jdbc.url` | JDBC 连接串。`useUnicode=true&characterEncoding=utf8` 保证中文不乱码；`rewriteBatchedStatements=true` 让驱动把多条 SQL 合并成批处理，显著提升 CE 批量入库性能；`useConfigs=maxPerformance` 启用 MySQL Connector/J 的性能优化预设。 |
| `sonar.jdbc.username` / `sonar.jdbc.password` | 数据库账号密码。 |
| `sonar.sorceEncoding` | 源码编码。原笔记此处为 `sonar.sorceEncoding`，**标准属性名是 `sonar.sourceEncoding`**，配置时以官方属性名为准。 |
| `sonar.login` / `sonar.password` | 旧版本（3.x/4.x 时期）用于自动登录的遗留属性。SonarQube 5.x 的默认管理员账号是 `admin`/`admin`，首次登录后应立即修改密码；这些遗留键是否生效**以具体版本为准**，建议优先使用 Web 界面管理凭据。 |

常见可选配置（同在 `sonar.properties` 中，按需启用）：

```properties
# 驱动类名：一般可省略，SonarQube 会根据 url 推断
# sonar.jdbc.driverClassName=com.mysql.jdbc.Driver

# Web 服务端口（默认 9000）与访问路径
# sonar.web.port=9000
# sonar.web.context=/sonar

# 计算引擎线程数、内存等 JVM 参数（调优时使用）
# sonar.ce.workerCount=1
# sonar.web.javaOpts=-Xmx1g -Xms128m -XX:MaxPermSize=256m -XX:+HeapDumpOnOutOfMemoryError
# sonar.ce.javaOpts=-Xmx1g -Xms128m -XX:MaxPermSize=256m -XX:+HeapDumpOnOutOfMemoryError
```

**生产环境提醒**：不要把明文密码提交到版本库。更好的做法是把 `sonar.jdbc.password` 留空，改由环境变量 `SONAR_JDBC_PASSWORD` 注入（SonarQube 支持把 `sonar.xxx` 属性映射为环境变量 `SONAR_XXX`），或用启动参数 `-Dsonar.jdbc.password=...` 传入。

### 3.3 验证配置是否正确

启动前建议先确认三件事，避免反复排错：

```bash
# 1. 确认 JDK 版本为 1.8（5.x 要求）
java -version

# 2. 确认数据库网络可达、账号可用
mysql -h 172.16.30.228 -P 3306 -u sonar -p -e "select version(); show databases like '%sonar%';"

# 3. 确认 9000 端口未被占用（Windows 下）
netstat -ano | findstr :9000
```

## 四、启动

选择相应操作系统的对应启动方式：

| 操作系统 | 启动脚本（位于安装目录 `bin/` 下） |
| --- | --- |
| Windows 64 位 | `bin\windows-x86-64\StartSonar.bat` |
| Windows 32 位 | `bin\windows-x86-32\StartSonar.bat` |
| Linux / macOS | `bin/linux-x86-64/sonar.sh start`（可加 `status`、`stop`、`restart`） |

Windows 下直接双击或命令行运行：

```bash
D:
cd D:\sonar\sonarqube-5.3\sonarqube-5.3\bin\windows-x86-64
StartSonar.bat
```

启动过程可以拆成几个必须依次通过的关卡，任何一关失败都会在控制台给出明确原因：

```mermaid
flowchart TD
    A[运行 StartSonar.bat / sonar.sh start] --> B{Wrapper 找到 JVM?<br/>JDK 版本是否符合要求}
    B -->|否| B1["失败：类加载/反射错误<br/>5.x 需 JDK 8，检查 JAVA_HOME"]
    B -->|是| C{读取 conf/sonar.properties<br/>JDBC 配置}
    C --> D{能连上数据库?}
    D -->|认证失败| D1["账号密码或权限不足<br/>检查 GRANT 与 bind-address"]
    D -->|库不存在| D2["CREATE DATABASE sonar"]
    D -->|字符集/引擎不符| D3["必须是 utf8 + utf8_bin + InnoDB"]
    D -->|连接超时| D4["网络/防火墙/3306 未放行"]
    D -->|是| E{首次启动 DB Migration}
    E -->|进行中| E1["自动建几十张表，耗时数分钟<br/>切勿中断"]
    E -->|完成| F{插件加载}
    F -->|异常| F1["看 sonar.log<br/>插件与版本不兼容"]
    F -->|正常| G{9000 端口可用?}
    G -->|被占用| G1["改 sonar.web.port"]
    G -->|可用| H[Web 服务就绪<br/>http://localhost:9000]
    H --> I[首次登录 admin/admin → 立即改密<br/>生成分析 Token]
```

图解说明：

- 启动是一条**串行校验链**：JVM → 配置 → 数据库连接 → 迁移 → 插件 → 端口，任何一步不过都会中断并给出原因。
- 数据库这一关失败原因最杂（认证、库不存在、字符集、引擎、网络），但报错信息通常足够定位。
- 首次启动的 DB Migration 耗时数分钟属正常，**中途关窗口会留下半成品数据库状态**。
- 登录后的三件事（改密、确认数据库类型不是 H2、生成 Token）是把演示环境变成可用环境的关键。

**启动过程观察要点：**

1. 控制台会先打印 SonarQube 版本与环境信息，随后通过 Wrapper 启动 JVM。
2. **首次启动会执行数据库迁移（DB Migration）**，自动在 `sonar` 库中创建几十张表，耗时可能数分钟，期间不要中断。
3. 若数据库连接失败，控制台会明确报出原因（认证失败 / 库不存在 / 字符集不符 / 连接超时），按提示回到第 3 步排查。
4. 启动完成后日志中会出现 Web 服务就绪的信息；Windows 下 `StartSonar.bat` 会前台运行，关闭该窗口即停止服务。

**访问地址：http://localhost:9000**

用默认管理员账号 `admin` / `admin` 登录（5.x 默认如此，**以具体版本为准**，新版本首次登录会强制改密）。登录后建议立即完成三件事：

- 修改 admin 密码；
- 确认「System → System Info」中数据库类型显示为 MySQL 而非内置的 H2；
- 创建项目并生成分析令牌（Token），后续 Scanner 用令牌而非账号密码认证。

## 五、典型使用流程：跑通第一次分析

服务装好后，验证「扫描 → 入库 → 看报告」这条链路是否通畅。以 Java 项目为例：

这条链路的完整时序（注意报告是**异步**入库的）：

```mermaid
sequenceDiagram
    participant D as 开发者 / CI
    participant S as Scanner
    participant W as SonarQube Web :9000
    participant C as Compute Engine
    participant DB as 数据库
    D->>S: 执行 sonar-scanner（或 mvn sonar:sonar）
    S->>W: 认证（Token）并拉取项目配置与 Quality Profile
    W-->>S: 返回规则集与项目 key 校验结果
    S->>S: 解析源码 → 匹配规则 → 计算度量
    S->>W: 上传分析报告（ANALYSIS SUCCESSFUL）
    W->>C: 报告进入 CE 队列
    Note over C: 异步处理，大项目需等待
    C->>DB: 写入 issues / snapshots / measures
    C->>C: 执行质量门判定
    C-->>W: 任务完成
    W-->>D: 仪表盘可查看；CI 侧 waitForQualityGate 拿到结果
    alt 质量门未通过
        W-->>D: 流水线中断（abortPipeline）
    end
```

图解说明：

- 扫描器先向服务端**拉取规则集**（Quality Profile）再分析，所以服务端没起来或还在启动时，扫描会卡在 `Load project quality profiles`。
- 上传成功（`ANALYSIS SUCCESSFUL`）不等于结果立即可见——CE 是异步处理队列，界面要等任务完成。
- 质量门判定发生在 CE 阶段，CI 里的 `waitForQualityGate` 必须阻塞等待，否则会拿到「还没算完」的空结果。
- 这条链路上任一环断开都有明确报错：401 是 Token，缺 projectKey 是参数，乱码是编码，卡在 Load profiles 是服务端未就绪。



```bash
# 1. 下载并解压 sonar-scanner，配置 conf/sonar-scanner.properties 指向服务端
#    sonar.host.url=http://localhost:9000
#    sonar.login=<上一步生成的 token>

# 2. 在项目根目录执行扫描（Maven 项目可用 mvn sonar:sonar）
sonar-scanner \
  -Dsonar.projectKey=demo-project \
  -Dsonar.projectName="Demo Project" \
  -Dsonar.projectVersion=1.0.0 \
  -Dsonar.sources=src/main/java \
  -Dsonar.tests=src/test/java \
  -Dsonar.java.binaries=target/classes \
  -Dsonar.sourceEncoding=UTF-8
```

预期输出（节选）：

```text
INFO: SonarQube Scanner 2.8
INFO: Load project repositories
INFO: Load project quality profiles
INFO: Execute project
INFO: Analysis report uploaded in 3s
INFO: ANALYSIS SUCCESSFUL, you can browse http://localhost:9000/dashboard/index/demo-project
```

分析完成后刷新 Web 控制台，进入项目仪表盘即可看到问题数、重复率、复杂度、覆盖率等指标。**常见报错与定位思路：**

| 现象 | 可能原因 |
| --- | --- |
| `Not authorized` / 401 | Token 无效或未传；服务端要求令牌认证 |
| `Project key is missing` | 未指定 `-Dsonar.projectKey` 或未在 `sonar-project.properties` 中声明 |
| 中文乱码 | 未设置 `sonar.sourceEncoding=UTF-8`，或数据库字符集不是 utf8 |
| 覆盖率为空 | 未接入覆盖率报告（Java 需 JaCoCo 报告，由构建插件注入 `sonar.coverage.jacoco.xmlReportPaths`） |
| 扫描卡在 `Load project quality profiles` | 服务端仍在启动或 CE 队列阻塞 |

扫描报错时的定位路径：

```mermaid
flowchart TD
    A[sonar-scanner 执行失败或结果异常] --> B{报什么?}
    B -->|Not authorized / 401| C[Token 无效或未传<br/>确认 sonar.login 用的是 Token]
    B -->|Project key is missing| D[未传 -Dsonar.projectKey<br/>或未写 sonar-project.properties]
    B -->|卡在 Load project quality profiles| E{服务端状态?}
    E -->|还在启动| E1[等 Web 就绪再扫]
    E -->|CE 队列阻塞| E2[看 ce.log，等任务处理完]
    B -->|中文乱码| F[sonar.sourceEncoding=UTF-8<br/>且数据库字符集为 utf8]
    B -->|覆盖率为空| G[未接入 JaCoCo 报告<br/>配 sonar.coverage.jacoco.xmlReportPaths]
    B -->|协议不兼容| H[Scanner 与 Server 主版本差距过大<br/>保持主版本一致]
    B -->|扫描成功但问题数突变| I[New Code 基线变化<br/>检查分支、目录与 projectKey]
```

图解说明：

- 报错信息本身就能定位八成问题：`401` 是凭据，`Project key is missing` 是参数，两者都与服务端状态无关。
- 「卡住」类问题要分清是服务端未就绪还是 CE 队列积压，前者等启动，后者看 `ce.log`。
- 覆盖率为空不是 SonarQube 的缺陷：Java 项目必须由构建插件先产出 JaCoCo 报告，再告诉 SonarQube 去哪读。
- 结果突然变化多半是基线问题而不是代码问题，先确认 New Code Period 与 `projectKey` 再去查规则。

## 六、常见问题与注意事项

1. **内置 H2 数据库只适合演示**。不配外部数据库时 SonarQube 会用内嵌 H2，升级与多实例都会受限，生产必须外接数据库。
2. **数据库兼容性随版本变化大**。SonarQube 5.3 支持 MySQL；但**后续版本逐步弃用 MySQL**（7.9 LTS 起标记为弃用，8.x 起不再支持），需要迁移到 PostgreSQL 或其他受支持数据库。新装请先查对应版本的「Requirements」页，**以具体版本为准**。
3. **MySQL 字符集与引擎**：库必须是 `utf8` / `utf8_bin`，表必须是 InnoDB，否则启动校验失败。
4. **端口冲突**：默认 9000 被占用时改 `sonar.web.port`；同时注意防火墙与 SELinux 放行。
5. **内存不足**：SonarQube 5.x 默认 Web/CE 各约 1G 堆；若服务器内存小于 2G 容易 OOM，需下调 `-Xmx`。
6. **JDK 版本不匹配**：5.x 需 JDK 8；用 JDK 11/17 启动会报类加载或反射错误。装多版本 JDK 时注意 `JAVA_HOME` 指向。
7. **配置文件改错位置**：`sonar.properties` 在 `conf/` 目录下；不要改 `bin/` 下的 wrapper 配置去改数据库参数。
8. **升级需走专用流程**：不能直接替换目录启动。升级前先停服务、备份数据库，再用新版自带的升级脚本（`bin/.../sonar.sh upgrade` 或 Web 端 Upgrade Center），跨大版本升级还需逐步迁移。
9. **账号密码安全**：明文密码不要入库；优先用环境变量或启动参数注入，Web 侧用 Token 代替账号。
10. **分析耗时与 CE 队列**：后台计算引擎异步处理报告，大项目提交后需要等待 CE 处理完成才在界面看到结果，属正常现象。
11. **删除项目后问题仍残留**：删除项目只标记为已删除，需要在「Administration → Projects → Management」的回收站中彻底清理；数据库体积不会立即下降。
12. **同一项目重复分析出现大量「新增问题」**：通常是因为换了分支或代码目录变化导致基线（New Code 基准）改变，需确认 `sonar.projectKey` 与新代码周期（New Code Period）设置是否符合预期。
13. **扫描器与服务端版本不匹配**：客户端 scanner 版本与服务端差距过大时可能出现协议不兼容，建议保持主版本一致。

## 七、进阶：目录结构、插件与 CI 集成

### 7.1 安装目录结构

解压后的目录中，值得了解的几个位置：

| 路径 | 内容 |
| --- | --- |
| `bin/` | 各平台启动脚本（`windows-x86-64`、`linux-x86-64`、`macosx-universal-64` 等） |
| `conf/` | `sonar.properties`（服务端主配置）与 `wrapper.conf`（JVM 与进程守护配置） |
| `data/` | 运行时数据：内置 H2 库（若未配外部库）、ES 索引、CE 临时文件 |
| `extensions/` | 插件目录，`plugins/` 下放 jar，`jdbc/` 下放数据库驱动 |
| `lib/` | 服务端核心 jar |
| `logs/` | 运行日志：`sonar.log`（主日志）、`web.log`、`ce.log`、`es.log`、`access.log` |

排错时的第一站是 `logs/sonar.log`：启动失败、数据库校验不通过、插件加载异常都会在其中留下明确堆栈。

目录树与「出问题看哪个日志」的对应关系：

```text
D:\sonar\sonarqube-5.3\sonarqube-5.3\
├── bin\
│   ├── windows-x86-64\StartSonar.bat   ← Windows 64 位启动
│   ├── windows-x86-32\StartSonar.bat
│   ├── linux-x86-64\sonar.sh           ← start / stop / status / restart
│   └── macosx-universal-64\
├── conf\
│   ├── sonar.properties                ← 服务端主配置（数据库、端口、CE 参数）
│   └── wrapper.conf                    ← JVM 与进程守护配置（别在这里改数据库参数）
├── data\
│   ├── es\                             ← 搜索索引（可重建）
│   └── ce\                             ← 计算引擎临时文件
├── extensions\
│   ├── plugins\                        ← 放语言/规则插件 jar
│   └── jdbc\                           ← 放数据库驱动
├── lib\                                ← 服务端核心 jar
└── logs\
    ├── sonar.log    ← 启动、数据库校验、插件加载   ★ 第一站
    ├── web.log      ← 页面、认证、接口
    ├── ce.log       ← 分析报告处理、质量门
    ├── es.log       ← 搜索索引
    └── access.log   ← 访问记录

  排错口诀：启动失败看 sonar.log，页面/登录看 web.log，
            扫描完没结果看 ce.log，搜索异常看 es.log。
```

图解说明：

- 改配置只改 `conf/sonar.properties`；`wrapper.conf` 管的是 JVM 与守护进程，改数据库参数要改 `sonar.properties`。
- 插件放 `extensions/plugins/`，驱动放 `extensions/jdbc/`，放错位置不会被加载。
- `data/` 里的 ES 索引可以由 SonarQube 自行重建，所以备份只需备份数据库。
- 日志分工明确：**启动与数据库问题看 `sonar.log`**，页面与认证看 `web.log`，分析结果处理看 `ce.log`。



### 7.2 安装插件

SonarQube 的语言解析能力来自插件。默认发行包已内置部分语言（如 Java、JavaScript、XML 等，具体随版本变化），其余需自行安装：

```text
安装方式一（Web 界面）：Administration → System → Update Center → Available，
找到插件后点击 Install，重启服务生效。

安装方式二（离线）：下载插件 jar，放入 extensions/plugins/ 目录，然后重启服务。
```

插件来源应使用官方 Marketplace 或可信渠道，避免引入来路不明的规则包。安装后可在「Administration → System → Update Center → Installed」确认版本，并检查「Rules」页中对应规则集是否已出现。

### 7.3 与 Maven / Jenkins 集成

**Maven 项目**不需要额外的 scanner，直接用插件：

```bash
mvn clean verify sonar:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=<token> \
  -Dsonar.projectKey=demo-project
```

**Jenkins 流水线**中通常用 `withSonarQubeEnv` 注入服务端地址与凭据，再调用 `mvn sonar:sonar` 或 `sonar-scanner`，最后用 `waitForQualityGate` 阻塞等待质量门结果，失败即中断构建。示意：

```groovy
stage('Sonar Analysis') {
  steps {
    script {
      def scannerHome = tool 'SonarScanner'
      withSonarQubeEnv('SonarQube') {
        sh "${scannerHome}/bin/sonar-scanner"
      }
    }
  }
}
stage('Quality Gate') {
  steps {
    timeout(time: 5, unit: 'MINUTES') {
      waitForQualityGate abortPipeline: true
    }
  }
}
```

**质量门（Quality Gate）** 是一组阈值条件，例如「新代码重复率 ≤ 3%」「新代码覆盖率 ≥ 80%」「新代码无阻断级问题」。只有满足条件才算通过，因此质量门是把「代码质量」变成「可执行流程约束」的关键部件，建议按团队实际水平逐步收紧，而不是一上来就设置过严阈值导致流水线全部失败。

规则、问题、新代码与质量门之间的关系：

```mermaid
flowchart TD
    R["规则库 Rules<br/>每条规则对应一种缺陷/异味/漏洞"] --> QP["质量配置文件<br/>Quality Profile<br/>决定启用哪些规则、严重级别"]
    QP --> SCAN["扫描时按 Profile 匹配源码"]
    SCAN --> ISS["产生问题 Issues<br/>Bug / Code Smell / Vulnerability"]
    SCAN --> MET["产生度量 Measures<br/>重复率 / 复杂度 / 覆盖率 / 行数"]
    ISS --> NEW{"属于新增代码?<br/>New Code 基准"}
    MET --> NEW
    NEW -->|是| NC["进入新代码指标"]
    NEW -->|否| OLD["计入历史债务<br/>不阻断流水线"]
    NC --> QG["质量门 Quality Gate<br/>一组阈值条件"]
    QG --> C1["新代码重复率 ≤ 阈值"]
    QG --> C2["新代码覆盖率 ≥ 阈值"]
    QG --> C3["新代码无阻断级问题"]
    QG --> C4["安全热点已审查 / 无高危漏洞"]
    C1 --> J{全部满足?}
    C2 --> J
    C3 --> J
    C4 --> J
    J -->|是| P[通过 → 流水线放行]
    J -->|否| F[不通过 → 流水线中断]
```

图解说明：

- 规则本身不直接作用于代码，必须先被**质量配置文件（Quality Profile）**启用，扫描器才会用它去匹配。
- 质量门通常只对**新增代码**设阈值，这是为了让历史债务不阻塞新提交，团队可以边写新代码边还旧债。
- 「换分支或改目录导致基线变化」会表现为突然冒出大量「新增问题」——先检查 New Code Period 与 `projectKey`。
- 阈值应逐步收紧：一上来设过严会让流水线全红，反而导致团队想办法绕过门禁。

### 7.4 备份与运维

- **数据库备份**是唯一必需的备份项（规则、问题、历史快照全在库里）；`data/` 目录中的 ES 索引可由 SonarQube 自行重建。
- 清理历史快照可在 Web 界面「Administration → Projects → Management」中操作，减少库体积；也可用 Web Service 接口批量删除旧版本。
- 多实例部署时，所有节点必须连同一个数据库，且仅有一个节点承担计算引擎（CE）角色，Web 节点可水平扩展（以具体版本与部署模式为准）。
- 建议把 SonarQube 放在 Nginx 之后做反向代理，统一 HTTPS 与路径前缀（`sonar.web.context`），避免直接暴露 9000 端口。

## 八、部署验收清单

安装完成后，按下面清单逐项确认，避免「服务起来了但不能用」的情况：

1. **进程层面**：启动脚本窗口无异常堆栈，`logs/sonar.log` 中出现服务启动完成的标志行；Linux 下 `sonar.sh status` 显示运行中。
2. **端口层面**：`netstat -ano | findstr :9000`（或 `ss -lntp | grep 9000`）能看到监听；本机 `curl -I http://localhost:9000` 返回 200。
3. **数据库层面**：MySQL 中 `use sonar; show tables;` 能看到数十张以 `projects`、`issues`、`snapshots`、`rules` 等命名的表；`select count(*) from schema_migrations;`（表名以实际版本为准）有迁移记录。
4. **Web 层面**：浏览器能打开控制台并用管理员账号登录；「System Info」中 Database 显示为 MySQL，Search Engine 状态为绿色。
5. **分析层面**：执行一次 `sonar-scanner` 后，控制台输出 `ANALYSIS SUCCESSFUL`，并在项目仪表盘中看到问题列表。
6. **质量门层面**：在项目「Quality Gates」中确认关联了默认质量门，能看到通过/未通过的判定结果。
7. **安全层面**：admin 密码已修改；数据库密码未提交进版本库；生产环境已置于反向代理之后并启用 HTTPS。

任一项不通过时，先看对应日志（`web.log` 查页面与认证问题、`ce.log` 查分析结果处理问题、`es.log` 查索引问题、`sonar.log` 查启动与数据库问题），再按「常见问题与注意事项」逐条比对。

## 九、小结

- SonarQube = 服务端 + 外部数据库 + 扫描器 + 插件四件套；装服务端只是第一步，跑通一次扫描才算部署完成。
- 安装三步：**下载解压 → 建库配账号并改 `conf/sonar.properties` → 运行对应平台的启动脚本**。
- 本例关键配置：`sonar.jdbc.url`（带 `useUnicode`/`rewriteBatchedStatements`/`useConfigs=maxPerformance` 参数）、`sonar.jdbc.username`、`sonar.jdbc.password`、源码编码 UTF-8；注意原笔记中的 `sonar.sorceEncoding` 应为 `sonar.sourceEncoding`。
- 启动后访问 `http://localhost:9000`，默认 `admin`/`admin` 登录并立刻改密；第一次启动会自动建表，耗时较久属正常。
- 版本敏感点：JDK 要求、数据库支持范围（MySQL 在后续版本被弃用）、默认认证方式，均**以具体版本官方文档为准**。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
