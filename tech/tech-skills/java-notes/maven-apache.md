---
title: Maven<Apache>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<Apache>

> **一句话**：Maven 用 `pom.xml`（POM）+ 坐标 + 仓库 + 生命周期四件套，把「找 jar、编代码、跑测试、打包」标准化成一条命令；出问题第一反应永远是 `mvn dependency:tree`。

Maven 是 Apache 基金会下的 Java 项目管理与构建工具，几乎是现代 Java 工程的事实标准。本文从"是什么、为什么、怎么装、目录长什么样、常用命令、约定优于配置"六个方面系统梳理 Maven。

## 1. Maven 相关网址

---

| 用途 | 地址 |
| --- | --- |
| Home Page | https://maven.apache.org/ |
| Downloads | https://maven.apache.org/download.html |
| Release Notes | https://maven.apache.org/docs/history.html |
| Mailing Lists | https://maven.apache.org/mail-lists.html |
| Source Code | https://git-wip-us.apache.org/repos/asf/maven.git |
| Issue Tracking | https://issues.apache.org/jira/browse/MNG |
| Wiki | https://cwiki.apache.org/confluence/display/MAVEN/ |
| Available Plugins | https://maven.apache.org/plugins/index.html |
| Maven repository | https://www.mvnrepository.com |

说明：

- 官方文档与下载以 **maven.apache.org** 为准。
- 查依赖坐标（groupId / artifactId / version）常用 **mvnrepository.com**；它是第三方索引站，不是 Maven 官方仓库，**实际下载仍走你配置的远程仓库**。
- 仓库地址（`https://repo.maven.apache.org/maven2/`）与仓库浏览站点（`https://search.maven.org/`）是不同用途，**具体可用地址以官方说明为准**。

## 2. Maven 是什么？（n.<美口>专家，内行）

---

Maven 是一个项目管理和整合的工具。Maven 为开发者提供了一套完整的构建生命周框架。开发团队基本上不用花多少时间就能自动完成工程构建配置，因为 Maven 使用了一个标准的目录结构和一个默认的构建生命周期。在创建报告、检查、构建和测试自动配置时，Maven 可以让开发者的工作变得更简单。

### 2.1 三个核心概念

四个核心概念的关系可以先建立一张总览图，后面的细节都是它的展开：

```mermaid
mindmap
  root((Maven 核心))
    POM
      pom.xml 唯一事实来源
      坐标 / 依赖 / 插件 / 构建
      父 POM 继承 + modules 聚合
    坐标
      groupId 组织
      artifactId 模块
      version 版本
      packaging + classifier
    仓库
      本地 ~/.m2/repository
      远程 中央仓库 / 私服 / 镜像
      先本地 再远程 下载后回写本地
    生命周期
      clean
      default 编译测试打包安装部署
      site
      阶段有序 执行后者必先跑前者
    插件
      阶段上绑定 goal
      maven-compiler-plugin
      maven-jar-plugin
      maven-surefire-plugin
```

图解说明：

- POM 是「配置」，坐标是「身份」，仓库是「物流」，生命周期是「流水线」，插件是「流水线上的工位」——五者缺一不可。
- 插件不直接被调用，而是**绑定在生命周期的阶段上**；`mvn package` 能打出 jar，是因为 `package` 阶段默认绑定了 `maven-jar-plugin:jar`。
- 命令行里写 `mvn jar:jar` 是**绕过生命周期直接调 goal**，这是它与 `mvn package` 的本质区别。

**（1）项目对象模型（POM，Project Object Model）**

Maven 的一切配置都集中在 `pom.xml` 里。这个文件描述项目坐标、依赖、插件、构建流程。理解 POM 就是理解 Maven。

**（2）坐标（Coordinates）**

Maven 用三个字段唯一标识一个构件（artifact）：

```text
groupId    : 组织/公司标识，通常是反向域名，如 org.springframework
artifactId : 项目/模块名，如 spring-core
version    : 版本，如 5.3.30
```

再加上可选的 `packaging`（jar/war/pom）与 `classifier`（如 sources、javadoc），就能定位到仓库里一个具体文件：

```text
本地仓库路径 = ${groupId 把 . 换成 /}/${artifactId}/${version}/${artifactId}-${version}.jar

例：org/springframework/spring-core/5.3.30/spring-core-5.3.30.jar
```

**（3）仓库（Repository）**

| 仓库类型 | 说明 |
| --- | --- |
| 本地仓库（Local） | 默认在 `~/.m2/repository`，缓存下载过的构件 |
| 远程仓库（Remote） | 中央仓库、公司私服（Nexus / Artifactory）、第三方公共镜像 |
| 镜像（Mirror） | 在 `settings.xml` 的 `<mirrors>` 中配置，把对某个仓库的请求全部重定向到另一个地址（国内常用阿里云镜像加速） |

依赖解析顺序：**先查本地仓库 → 没有则查远程仓库 → 下载后写入本地仓库**。

一次依赖解析的完整查找路径（含 `settings.xml` 镜像与私服的介入点）：

```mermaid
flowchart TD
    A["pom.xml 声明依赖<br/>groupId:artifactId:version"] --> B{"本地仓库<br/>~/.m2/repository<br/>有对应 jar + pom 吗?"}
    B -->|有| C[直接使用<br/>不联网]
    B -->|没有| D{"settings.xml<br/>配了 mirror 吗?"}
    D -->|mirrorOf 命中| E[请求改写到镜像地址]
    D -->|未命中| F[按 pom 声明的仓库顺序<br/>profile / repositories]
    E --> G[访问远程仓库<br/>中央仓库 / 私服 Nexus]
    F --> G
    G --> H{找到吗?}
    H -->|找到| I["下载 jar + pom<br/>写入本地仓库"]
    H -->|找不到| J["报错<br/>Could not resolve dependencies"]
    I --> C
    J --> K{"若是 SNAPSHOT<br/>或上次失败留了 .lastUpdated?"}
    K -->|是| L["加 -U 强制更新<br/>或删掉该目录"]
    C --> M["解析传递依赖<br/>递归回到第一步"]
```

图解说明：

- 本地仓库命中就**完全不联网**，这是「第二次构建特别快」的原因；`mvn -o` 就是强制只走这一步。
- 镜像（mirror）是在「本地仓库没命中之后」才介入的，它只改变**去哪个地址找**，不改变本地缓存的内容。
- 解析是**递归**的：拿到一个 jar 的 pom 后还要解析它的依赖，所以依赖树可能比声明的依赖深好几层——这正是版本冲突的来源。
- 找不到时如果目录里残留 `*.lastUpdated`，Maven 会认为「上次问过了，没有」，此时必须 `-U` 或手工删除该目录。

**（4）构建生命周期（Build Lifecycle）**

Maven 把构建抽象成"阶段（phase）"的有序序列，最常用的 **default 生命周期**主要阶段：

```text
validate → initialize → generate-sources → process-sources
→ generate-resources → process-resources（资源复制到 target/classes）
→ compile（编译主代码）
→ process-classes → generate-test-sources → process-test-sources
→ generate-test-resources → process-test-resources
→ test-compile（编译测试代码）→ test（运行单元测试）
→ prepare-package → package（打成 jar/war）
→ pre-integration-test → integration-test → post-integration-test
→ verify
→ install（装到本地仓库）→ deploy（发布到远程仓库）
```

关键规则：**执行某个阶段时，它之前的所有阶段都会按顺序先执行**。所以 `mvn package` 实际会先跑 compile、test 等。

生命周期是一条单向流水线，执行任意阶段都要先把它前面的全部跑完：

```mermaid
flowchart LR
    subgraph CL["clean 生命周期"]
        direction TB
        CL1[pre-clean] --> CL2[clean] --> CL3[post-clean]
    end
    subgraph DF["default 生命周期（主线）"]
        direction TB
        D1[validate] --> D2[initialize]
        D2 --> D3["process-resources<br/>复制资源到 target/classes"]
        D3 --> D4["compile<br/>编译主代码"]
        D4 --> D5["process-test-resources"]
        D5 --> D6["test-compile<br/>编译测试代码"]
        D6 --> D7["test<br/>跑单元测试"]
        D7 --> D8["package<br/>打 jar / war"]
        D8 --> D9["verify<br/>集成测试与检查"]
        D9 --> D10["install<br/>装进本地仓库"]
        D10 --> D11["deploy<br/>推到远程仓库"]
    end
    subgraph ST["site 生命周期"]
        direction TB
        S1[pre-site] --> S2[site] --> S3[post-site] --> S4[site-deploy]
    end
    CL2 -.mvn clean package<br/>两个生命周期串行.-> D1
    D7 -.跳过执行<br/>-DskipTests.-> D8
```

图解说明：

- 三个生命周期**互相独立**，命令行写 `mvn clean package` 时是「先跑完 clean 生命周期，再从 default 的头跑到 package」，不是把两条线合并。
- 日常最常用的三个入口：`mvn compile`（到 D4）、`mvn test`（到 D7）、`mvn package`（到 D8）；`install`/`deploy` 会产生**副作用**（污染本地仓库 / 发布到远程），不要随手执行。
- 阶段本身不含逻辑，真正的动作来自**绑定在该阶段上的插件 goal**；同一个阶段在不同 `packaging` 下绑定的 goal 不同（jar 与 war 的 `package` 绑的不是同一个插件）。

另外两个常用生命周期：

- `clean`：`pre-clean → clean → post-clean`，删除 `target` 目录。
- `site`：`pre-site → site → post-site → site-deploy`，生成项目站点文档。

## 3. Maven 好处

---

管理项目更容易，构建项目更快，项目的体积会变小，因为使用了仓库概念去管理 jar，所以在用 git 或者是 svn 的时候，存储项目的体积会更小。

展开说：

1. **依赖管理自动化**：不用手工下载 jar、放进 `lib` 目录、手工维护版本。声明坐标即可，传递依赖自动解析。
2. **仓库概念让工程变轻**：jar 不进版本库，仓库里只存源码和 `pom.xml`，git/svn 仓库体积大幅缩小，clone/pull 更快，合并冲突更少。
3. **标准化的构建流程**：`mvn clean package` 在任何机器、任何项目上都是同一套语义，CI 集成成本低。
4. **约定优于配置**：目录结构、源码位置、输出位置都有默认值，新人上手快。
5. **插件生态丰富**：编译、测试、打包、代码检查、站点生成、部署都有成熟插件。
6. **多模块管理**：父 POM + `<modules>` 天然支持大型工程的拆分与统一构建。

## 4. apache-maven 文件夹

---

下载解压后的 Maven 发行包（`apache-maven-x.x.x/`）目录结构：

```text
apache-maven-3.9.x/
├── bin/                          运行入口（你在 CMD 里敲的 mvn 就是它）
│   ├── mvn                       Unix / Linux / macOS 脚本
│   ├── mvn.cmd                   Windows 脚本（新版主推）
│   ├── mvnDebug                  带调试参数的启动脚本
│   └── m2.conf                    启动配置
├── boot/
│   └── plexus-classworlds-x.x.x.jar   类加载框架，隔离 Maven 自身依赖
├── conf/                         全局配置（影响本机所有项目）
│   ├── settings.xml              localRepository / mirrors / servers / profiles / proxy
│   ├── toolchains.xml            多 JDK 工具链（需自行启用）
│   └── logging/                  Maven 自身日志配置
├── lib/                          Maven 运行时依赖的全部 jar
├── LICENSE
├── NOTICE.txt
└── README.txt

外部（不在安装包里，但同样重要）
~/.m2/                            用户级目录
├── settings.xml                  用户级配置，优先级高于 conf/settings.xml
└── repository/                   本地仓库（下载过的构件都在这）
```

图解说明：

- 安装包是「程序」，`~/.m2` 是「数据」：**升级 Maven 只需换安装包，本地仓库不用动**；反过来清缓存只删 `~/.m2/repository`。
- `conf/settings.xml` 是全局默认，`~/.m2/settings.xml` 是个人覆盖；**个人配置应写用户级**，否则每次升级 Maven 都会被覆盖掉。
- `boot/plexus-classworlds` 的作用是让 Maven 用自己的一套类加载器加载 `lib/` 下的 jar，避免和项目 classpath 互相污染。



### bin

Maven 的运行脚本。`mvn.bat` 是基于 windows 的脚本。在 CMD 中每次输入一条 MVN 的命令都是在调用并执行这些脚本。

- `mvn`：Unix/Linux/macOS 脚本
- `mvn.cmd` / `mvn.bat`：Windows 脚本（**新版 Maven 主要提供 `mvn.cmd`，具体以发行包为准**）
- `mvnDebug`：带调试参数的启动脚本
- `m2.conf`：Maven 启动配置

### boot

该条目录只有一个文件 `plexus-classworlds-x.x.x.jar`。它是一个类加载器的框架，相对于 JDK 中的类加载器，它提供了更丰富的语法以方便配置，Maven 使用该框架加载自己的类库。

Maven 本身是一个 Java 程序，它需要一套独立于应用 classpath 的类加载机制来隔离自己的依赖，`plexus-classworlds` 就是干这个的（`plexus-classworlds-*.jar` 的具体版本号随 Maven 版本变化）。

### conf

该目录包含了一个非常重要的文件 `setting.xml`。配置该文件就能在 Project 中定制 Maven 的行为。

- `settings.xml`：全局配置，影响本机所有 Maven 项目。常见配置项：
  - `<localRepository>`：本地仓库路径
  - `<mirrors>`：镜像
  - `<servers>`：远程仓库/私服的账号密码（**密码不要提交到版本库**）
  - `<profiles>`：全局 profile
  - `<proxy>`：代理
- `toolchains.xml`：多 JDK 版本切换工具链配置（需要时自行启用）
- `logging/`：Maven 自身日志配置

**优先级**：用户级 `~/.m2/settings.xml` 会覆盖全局 `conf/settings.xml` 中同名配置。建议个人配置写用户级，不要直接改安装目录下的全局文件（升级 Maven 会被覆盖）。

### lib

包含了所有 Maven 运行时需要的 Java 类库以及用到的第三方类库。

### LICENSE

软件许可证。

### NOTICE.txt

所包含的第三方软件。

### README.txt

包含了 Maven 的简介。

## 5. Maven 常用命令

---

### 5.1 基础命令

| 用途 | 命令 |
| --- | --- |
| 创建 Java 工程 | `mvn archetype:generate` |
| 清理（原文写作"编译源代码"，实为清理构建产物） | `mvn clean` |
| 生成站点目录 | `mvn site` |
| 安装当前工程的输出文件到本地仓库 | `mvn install` |
| 打包 | `mvn package` |
| 先清除再打包 | `mvn clean package` |
| 打成 jar 包 | `mvn jar:jar` |

说明：

- `mvn clean` 的作用是删除 `target` 目录，属于 `clean` 生命周期，**不编译任何代码**。原笔记把它标注为"编译源代码"应为笔误。
- `mvn jar:jar` 是**直接调用 `maven-jar-plugin` 的 `jar` 目标**（goal），不是生命周期阶段。它不会触发 compile/test 等前置阶段；只想打包时通常用 `mvn package`，需要跳测试用 `mvn package -DskipTests`（只跳过执行，仍会编译测试代码）或 `-Dmaven.test.skip=true`（连编译都跳过）。
- `mvn install` 与 `mvn deploy` 的区别：install 装到**本地仓库**（本机其他项目可引用），deploy 推到**远程仓库**（团队共享，需配置 `distributionManagement`）。

### 5.2 archetype:generate 参数

```bash
mvn archetype:generate -DgroupId=com.mycompany.app \
                       -DartifactId=my-app \
                       -DarchetypeArtifactId=maven-archetype-quickstart \
                       -DinteractiveMode=false
```

| 参数 | 说明 |
| --- | --- |
| `-DgroupId` | 公司名（组织标识） |
| `-DartifactId` | 项目名称（构件标识） |
| `-DarchetypeArtifactId` | 利用 archetypeArtifactId 模型（骨架） |
| `-DinteractiveMode` | 是否使用交互模式 |

指定 ArchetypeId：`maven-archetype-quickstart`，创建一个 Java Project；`maven-archetype-webapp`，创建一个 Web Project。

补充（通用惯例，**参数可用性以具体版本为准**）：

| 参数 | 说明 |
| --- | --- |
| `-Dpackage` | 生成源码的包名，默认取 `groupId` |
| `-DarchetypeGroupId` | 骨架所在的 groupId，`maven-archetype-*` 官方骨架通常不需要指定 |
| `-DarchetypeVersion` | 骨架版本 |
| `-Dversion` | 项目版本，默认 `1.0-SNAPSHOT` |

交互模式下的典型过程（省略中间提示）：

```text
$ mvn archetype:generate
[INFO] Scanning for projects...
[INFO] Generating project in Interactive mode
Define value for property 'groupId': com.example
Define value for property 'artifactId': demo
Define value for property 'version' 1.0-SNAPSHOT: :
Define value for property 'package' com.example: :
Confirm properties configuration:
groupId: com.example
artifactId: demo
version: 1.0-SNAPSHOT
package: com.example
 Y: :
[INFO] ----------------------------------------------------------------------------
[INFO] Using following parameters for creating project from Old (1.x) Archetype: maven-archetype-quickstart:1.0
[INFO] Parameter: groupId = com.example
[INFO] Parameter: artifactId = demo
[INFO] ----------------------------------------------------------------------------
[INFO] BUILD SUCCESS
```

生成的项目结构：

```text
demo
├── pom.xml
└── src
    ├── main
    │   └── java
    │       └── com/example/App.java
    └── test
        └── java
            └── com/example/AppTest.java
```

### 5.3 其他高频命令

```bash
# 查看依赖树（排查冲突必备）
mvn dependency:tree

# 分析依赖：找出"用了但没声明"和"声明了但没用"的依赖
mvn dependency:analyze

# 跳过测试打包
mvn clean package -DskipTests

# 只编译
mvn compile

# 只跑测试
mvn test

# 跑指定测试类/方法
mvn test -Dtest=DemoTest
mvn test -Dtest=DemoTest#shouldWork

# 离线构建（不联网，只用本地仓库）
mvn -o clean package

# 强制更新快照
mvn -U clean package

# 调试模式，打印完整错误栈
mvn -X clean package

# 指定 settings 文件
mvn -s /path/to/settings.xml clean package

# 跳过某个模块（多模块工程）
mvn clean package -pl module-a

# 构建某个模块及其依赖模块
mvn clean package -pl module-a -am
```

### 5.4 命令行参数通用规则

- `-Dkey=value`：定义系统属性，插件通过 `${key}` 读取。
- `-PprofileId`：激活 profile。
- `-ff` / `-rf`：从失败处继续 / 从指定模块继续（**具体选项以具体版本为准**）。
- 多个 goal/phase 可以连写，按声明顺序执行：`mvn clean install`。

## 6. 约定优于配置

---

Maven 使用约定而不是配置，意味着开发者不需要再自己创建构建过程。

当创建 Maven 工程时，Maven 会创建默认的工程结构，开发者只需要合理的放置配置文件而在 pom.xml 中无需做任何配置。

### 6.1 标准目录结构

| 目录 | 内容 |
| --- | --- |
| `src/main/java` | Application/Library sources（主源码） |
| `src/main/resource` | Application/Library resources（主资源） |
| `src/main/filters` | Resource filter files（资源过滤文件） |
| `src/main/assembly` | Assembly descriptors（装配描述符） |
| `src/main/config` | Configuration files（配置文件） |
| `src/test/java` | Test sources（测试源码） |
| `src/test/resource` | Test resources（测试资源） |
| `src/test/filters` | Test resource filter files（测试资源过滤文件） |
| `src/site` | Site（站点文档） |
| `LICENSE.txt` | Project's license |
| `README.txt` | Project's readme |

补充：`src/main/webapp` 是 Web 项目的约定目录（存放 WEB-INF、静态资源），`target` 是构建输出目录（不应提交到版本库）。

### 6.2 约定的默认值

这些默认值都可以在 pom.xml 的 `<build>` 中覆盖，但绝大多数项目不需要改：

| 配置项 | 默认值 |
| --- | --- |
| `sourceDirectory` | `src/main/java` |
| `testSourceDirectory` | `src/test/java` |
| `resources` 目录 | `src/main/resources` |
| `testResources` 目录 | `src/test/resources` |
| `outputDirectory` | `target/classes` |
| `testOutputDirectory` | `target/test-classes` |
| `directory`（构建输出根） | `target` |
| `finalName` | `${artifactId}-${version}` |

### 6.3 为什么要"约定"

1. **降低沟通成本**：任何 Maven 项目打开都是同一套目录，新人不用问"测试代码放哪"。
2. **减少配置量**：不改目录就零配置，构建脚本即插即用。
3. **工具友好**：IDE、CI、代码扫描工具可以假设目录结构，集成成本低。
4. **反过来约束**：团队可以强制统一结构，避免各写各的。

## 7. 常见问题与注意事项

1. **不要把 `target/` 提交到 git/svn**：它是构建产物，应加入 `.gitignore`（`target/`、`*.iml`、`.idea/` 等）。
2. **依赖冲突**：`mvn dependency:tree` 查看，同一构件多版本时按"最短路径优先、路径相同则先声明优先"调解；用 `<exclusions>` 或 `<dependencyManagement>` 解决。
3. **SNAPSHOT 与 RELEASE**：`-SNAPSHOT` 是开发中的不稳定版本，Maven 会定期检查更新；正式发布必须用 RELEASE 版本号，且**不允许覆盖已发布的 RELEASE**（仓库通常会禁止）。
4. **私服账号密码不要提交**：`settings.xml` 里的 `<server>` 密码属于敏感信息，应放在用户级 `~/.m2/settings.xml` 或用环境变量/Maven 加密机制（**具体机制以具体版本为准**）。
5. **`mvn install` 会污染本地仓库**：本地调试很方便，但不要指望它解决团队依赖问题，跨机器必须靠 deploy 到远程仓库。
6. **构建慢**：常见原因是每次都联网检查 SNAPSHOT、测试全量跑。用 `-o` 离线、`-DskipTests`、配置增量编译（**具体参数以具体插件版本为准**）缓解。
7. **Maven 版本与 JDK 版本相关**：新版 Maven 对 JDK 有最低要求（如 Maven 3.9 需要 JDK 8+），**具体要求以官方说明为准**。
8. **不要在 pom.xml 里写死绝对路径**：会破坏可移植性，CI 上会失败。
9. **`mvn archetype:generate` 很慢**：默认会去远程仓库拉骨架列表；可加 `-DinteractiveMode=false` 并指定完整参数避免交互，也可配置镜像加速。

## 7. 安装与环境变量

### 7.1 安装步骤

Maven 是绿色软件，解压即用（需要本机已装 JDK）。

```bash
# Linux / macOS
tar -zxvf apache-maven-3.9.x-bin.tar.gz -C /opt/
export MAVEN_HOME=/opt/apache-maven-3.9.x
export PATH=$MAVEN_HOME/bin:$PATH

# Windows（PowerShell）
# 解压到 C:\tools\apache-maven-3.9.x
# 新增系统环境变量：
#   MAVEN_HOME = C:\tools\apache-maven-3.9.x
#   PATH 中追加 %MAVEN_HOME%\bin
```

验证：

```bash
mvn -v
```

典型输出：

```text
Apache Maven 3.9.6 (bc0240f3c744dd6b6ec2920b3cd08dcc295161ae)
Maven home: C:\tools\apache-maven-3.9.6
Java version: 17.0.8, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-17.0.8
Default locale: zh_CN, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

如果 `mvn -v` 报 "JAVA_HOME is not set"，需要先配好 `JAVA_HOME`。**Maven 版本与 JDK 的最低要求随版本变化，以官方说明为准。**

### 7.2 关键环境变量与参数

| 名称 | 作用 |
| --- | --- |
| `JAVA_HOME` | Maven 启动需要的 JDK 目录 |
| `MAVEN_HOME` / `M2_HOME` | Maven 安装目录（新版推荐 `MAVEN_HOME`） |
| `MAVEN_OPTS` | 传给 Maven 自身 JVM 的参数，如 `-Xmx1g -Dfile.encoding=UTF-8` |
| `MAVEN_ARGS` | 传给 mvn 命令行的默认参数（**较新版本支持，以具体版本为准**） |
| `-Dmaven.repo.local` | 指定本地仓库路径 |
| `-s` / `--settings` | 指定 settings.xml |

### 7.3 settings.xml 常用配置示例

用户级配置文件位于 `~/.m2/settings.xml`（Windows 为 `%USERPROFILE%\.m2\settings.xml`），不存在时从 `conf/settings.xml` 复制一份。

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0">
    <!-- 本地仓库路径 -->
    <localRepository>D:/maven/repository</localRepository>

    <!-- 镜像：把对中央仓库的请求全部转发到国内镜像 -->
    <mirrors>
        <mirror>
            <id>aliyunmaven</id>
            <mirrorOf>central</mirrorOf>
            <name>阿里云公共仓库</name>
            <url>https://maven.aliyun.com/repository/public</url>
        </mirror>
    </mirrors>

    <!-- 私服账号密码：不要提交到版本库 -->
    <servers>
        <server>
            <id>company-releases</id>
            <username>deployer</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>
    </servers>

    <!-- 全局 profile：统一配置仓库 -->
    <profiles>
        <profile>
            <id>company</id>
            <repositories>
                <repository>
                    <id>company-releases</id>
                    <url>https://nexus.internal/repository/releases/</url>
                    <releases><enabled>true</enabled></releases>
                    <snapshots><enabled>false</enabled></snapshots>
                </repository>
                <repository>
                    <id>company-snapshots</id>
                    <url>https://nexus.internal/repository/snapshots/</url>
                    <releases><enabled>false</enabled></releases>
                    <snapshots><enabled>true</enabled></snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>company-plugins</id>
                    <url>https://nexus.internal/repository/plugins/</url>
                </pluginRepository>
            </pluginRepositories>
        </profile>
    </profiles>

    <activeProfiles>
        <activeProfile>company</activeProfile>
    </activeProfiles>
</settings>
```

`<mirrorOf>` 常见取值：

| 值 | 含义 |
| --- | --- |
| `central` | 只镜像中央仓库 |
| `*` | 镜像所有仓库（**谨慎使用，会覆盖私服配置**） |
| `external:*` | 镜像所有外部仓库，不含 localhost / file:// |
| `*,!company-releases` | 镜像除指定仓库外的所有 |

### 7.4 Maven Wrapper（mvnw）

为了让团队成员无需手工安装 Maven、且版本完全一致，可以在项目里加入 Maven Wrapper：

```bash
# 由已有 Maven 生成 wrapper 文件
mvn -N wrapper:wrapper

# 之后直接用项目自带脚本
./mvnw clean package        # Linux / macOS
mvnw.cmd clean package      # Windows
```

生成的文件（`.mvn/wrapper/maven-wrapper.properties`、`mvnw`、`mvnw.cmd`）应提交到版本库。CI 环境只需有 JDK 即可构建，**wrapper 会自动下载指定版本的 Maven**（首次需要联网；也可配置指向内部仓库地址，**具体配置以具体版本为准**）。

## 8. 多模块工程与依赖管理

中大型项目通常拆成多个模块：一个父 POM 负责统一版本与公共配置，各子模块负责具体功能。

### 8.1 目录结构

```text
demo-parent/
├── pom.xml                 # packaging = pom，聚合 + 继承
├── demo-api/               # 对外接口、DTO
│   ├── pom.xml
│   └── src/main/java
├── demo-service/           # 业务实现，依赖 demo-api
│   ├── pom.xml
│   └── src/main/java
└── demo-web/               # 启动入口与 Controller，依赖 demo-service
    ├── pom.xml
    └── src/main/java
```

### 8.2 父 POM

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>demo-parent</artifactId>
    <version>1.0.0</version>
    <!-- 父工程必须是 pom 类型 -->
    <packaging>pom</packaging>

    <!-- 聚合：声明子模块 -->
    <modules>
        <module>demo-api</module>
        <module>demo-service</module>
        <module>demo-web</module>
    </modules>

    <!-- 统一属性 -->
    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <spring.version>5.3.30</spring.version>
    </properties>

    <!-- 只声明版本，不引入依赖 -->
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework</groupId>
                <artifactId>spring-context</artifactId>
                <version>${spring.version}</version>
            </dependency>
            <!-- 内部模块也要登记，保证版本一致 -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>demo-api</artifactId>
                <version>${project.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- 只声明插件版本与默认配置 -->
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
                <configuration>
                    <release>${maven.compiler.release}</release>
                    <encoding>${project.build.sourceEncoding}</encoding>
                </configuration>
            </plugin>
        </plugins>
    </pluginManagement>

    <!-- 所有子模块都会引入的公共依赖 -->
    <dependencies>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>2.0.13</version>
        </dependency>
    </dependencies>
</project>
```

### 8.3 子模块

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <!-- 继承父 POM，groupId/version 可省略 -->
    <parent>
        <groupId>com.example</groupId>
        <artifactId>demo-parent</artifactId>
        <version>1.0.0</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>demo-service</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <!-- 内部模块：版本来自父 POM 的 dependencyManagement -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>demo-api</artifactId>
        </dependency>
        <!-- 第三方库：只需写坐标 -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- 只写 artifactId，版本与配置继承 pluginManagement -->
            <plugin>
                <artifactId>maven-compiler-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### 8.4 依赖冲突的调解规则

当同一个构件出现多个版本时，Maven 按以下顺序裁决：

1. **最短路径优先（Nearest Wins）**：从当前项目出发，路径跳数少的版本胜出。
2. **路径相同时，先声明优先（First Declaration Wins）**：在同一个 `pom.xml` 里先写的那个胜出。

```text
demo-web ──> demo-service ──> spring-core:5.2.0     (2 跳)
demo-web ──> spring-core:5.3.30                       (1 跳)  ← 胜出
```

依赖树展开与仲裁过程：

```mermaid
flowchart TD
    W["demo-web<br/>当前项目"] --> S["demo-service"]
    W --> C1["spring-core:5.3.30<br/>直接依赖 · 深度 1"]
    S --> C2["spring-core:5.2.0<br/>传递依赖 · 深度 2"]
    C1 --> J{"同一 groupId:artifactId<br/>出现多个版本"}
    C2 --> J
    J -->|规则一| K1["最短路径优先 Nearest Wins<br/>深度 1 胜出 → 5.3.30"]
    J -->|规则二| K2["路径相同 → 先声明优先<br/>同 pom 内先写的胜出"]
    K1 --> R["最终 classpath 只保留一个版本<br/>另一个被 omitted for conflict"]
    K2 --> R
    R --> X{版本符合预期吗?}
    X -->|否| Y1["exclusions 排除传递依赖"]
    X -->|否| Y2["dependencyManagement 强制锁定"]
    X -->|否| Y3["import BOM 统一版本"]
    X -->|是| Z["OK"]
```

图解说明：

- Maven 不会让同一个构件的两个版本同时进 classpath，冲突时**只留一个**，被淘汰的版本在 `dependency:tree -Dverbose` 里显示为 `omitted for conflict with X`。
- 「最短路径优先」很容易被误解成「最新版优先」——它只看**跳数**，不看版本号大小，所以直接依赖的旧版本会盖掉传递依赖的新版本。
- 三种解法的定位不同：`exclusions` 断掉某条边，`dependencyManagement` 强行指定版本，BOM 则是把一整套版本声明导入进来。

依赖树里 `scope` 的传递规则（最容易被忽略的一半）：

```text
第一列 = 直接依赖声明的 scope，第二列 = 传递后实际生效的 scope

  compile    → compile     （全部传递）
  provided   → 不传递       （编译测试期由容器/JDK 提供，如 servlet-api）
  runtime    → runtime     （传递，但编译期不可见，如 JDBC 驱动）
  test       → 不传递       （只在本项目测试期用，如 junit）
  system     → 不传递       （配合 systemPath 用本地路径，已不推荐）

  表格形式（行 = 直接依赖 scope，列 = 传递依赖 scope）：
                compile   provided   runtime   test
    compile      compile     -        runtime    -
    provided     provided    -        provided   -
    runtime      runtime     -        runtime    -
    test         test        -        test       -
```

图解说明：

- 左下角的 `provided` / `test` / `system` 属于「不往下传」的一类，这是它们名字的由来——它们只对**当前项目**有意义。
- 最常见的坑是把 `servlet-api` 写成 `compile` 打包进 war，运行期与容器里的同名 jar 冲突；正确写法是 `provided`。
- `runtime` 的典型代表是 JDBC 驱动：代码里只出现 `java.sql.*` 接口，编译不需要它，但运行必须有它。

解决办法：

```xml
<!-- 方法一：在直接依赖里排除 -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>demo-service</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<!-- 方法二：用 dependencyManagement 强制锁定版本（推荐） -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>5.3.30</version>
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- 方法三：引入 BOM（一份 import 类型的 dependencyManagement） -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.5</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

`scope=import` 是 `dependencyManagement` 独有的特殊 scope，用于**导入另一份 POM 的依赖版本声明**（即 BOM，Bill of Materials），是 Spring Boot、Spring Cloud、Jackson 等生态统一版本的常见做法。

### 8.5 多模块常用命令

```bash
# 构建全部模块
mvn clean install

# 只构建指定模块
mvn clean install -pl demo-web

# 构建指定模块及其依赖的上游模块
mvn clean install -pl demo-web -am

# 跳过指定模块
mvn clean install -pl '!demo-web'

# 从失败的那个模块继续构建
mvn install -rf demo-service

# 并行构建（线程数建议接近 CPU 核数）
mvn clean install -T 4

# 快速失败：遇到第一个失败就停（默认行为），或忽略失败继续
mvn clean install --fail-never
```

Maven 会在构建前按模块间依赖关系做**拓扑排序**（reactor 排序），所以不必担心"先编了依赖它的模块"。**具体选项名称与行为以具体版本为准。**

聚合（modules）与继承（parent）是两件不同的事：

```mermaid
flowchart TD
    P["demo-parent<br/>packaging=pom"] -->|"modules 聚合<br/>决定一起构建哪些模块"| A[demo-api]
    P -->|"modules 聚合"| S[demo-service]
    P -->|"modules 聚合"| W[demo-web]
    P -.->|"parent 继承<br/>传递 dependencyManagement / pluginManagement / properties"| A
    P -.-> S
    P -.-> W
    A -->|"依赖"| S
    S -->|"依赖"| W
    A -.reactor 排序.-> O["构建顺序<br/>parent → api → service → web"]
    S -.-> O
    W -.-> O
```

图解说明：

- 实线是**聚合**：父 POM 的 `<modules>` 只决定「这次构建包含哪些模块」，与代码继承无关，理论上可以由一个纯 `pom` 工程聚合一堆互不相关的模块。
- 虚线是**继承**：子模块通过 `<parent>` 拿到父 POM 的版本、属性、`dependencyManagement`、`pluginManagement`，从而只写 `groupId:artifactId` 不写版本。
- 实际顺序由**模块之间的依赖**决定（api → service → web），不是书写顺序；`-am`（also make）就是把「被依赖的上游模块」也拉进本次构建。
- `-pl demo-web` 只构建 web，若 api/service 尚未 install 到本地仓库就会失败，所以配 `-am` 才是安全用法。

`-T 4` 并行构建时的依赖约束：

```text
串行（默认）                      并行（-T 4）
  parent                            parent
    ↓                                 ↓
   api        ← 必须先完成           api  ┐
    ↓                                 ↓  │ 同一线程链
  service                           service ┘
    ↓                                 ↓
   web                             web

并行只发生在「互相没有依赖关系的模块之间」。
本例中 api/service/web 是一条链，并行度收益有限；
如果工程里有多个互不依赖的业务模块（常见于大型单体），-T 才真正见效。
```

图解说明：

- 并行的前提是模块间无依赖；`-T 4` 不会破坏顺序，它只是在依赖图上找可并行的分支。
- 因此「模块拆得越扁平、依赖越少」的项目，并行加速越明显——这是模块划分时值得考虑的一个隐性收益。
- `mvn -T 4 clean package` 建议先不加并行跑通再开，因为并行时日志会交错，排查第一个失败任务更困难。


## 9. Maven 与 IDE、CI 的协作

### 9.1 与 IDE 集成

主流 IDE（IntelliJ IDEA、Eclipse、VS Code + Java 插件）都内置了 Maven 支持：

- **导入**：选择 `pom.xml` 打开，IDE 会自动解析依赖、下载到本地仓库、建立模块结构。
- **依赖同步**：改了 pom.xml 后，IDEA 右上角会提示刷新；命令行执行 `mvn -U dependency:resolve` 也能强制重新解析。
- **本地仓库共用**：IDE 默认使用 `~/.m2/repository`，与命令行一致，所以"命令行能编、IDE 报错"通常不是仓库问题，而是 IDE 索引未刷新或模块未重新导入。
- **生成的 IDE 配置**：可以用 `mvn idea:idea` 或 `mvn eclipse:eclipse` 生成 IDE 工程文件（较新 IDEA 直接支持导入 pom，不再需要）。
- **不要把 IDE 个人配置提交到版本库**：`.idea/`、`.iml`、`.classpath`、`.project`、`.settings/` 应加入 `.gitignore`，团队统一以 `pom.xml` 为唯一事实来源。

### 9.2 与 CI/CD 集成

CI 流水线里的标准三步：

```bash
# 1. 编译 + 测试 + 打包
mvn -B clean package

# 2. 质量检查（可选）
mvn -B checkstyle:check spotbugs:check

# 3. 发布到私服（仅在 release 分支）
mvn -B clean deploy -Pprod
```

要点：

- **`-B`（batch mode）**：关闭交互、关闭彩色与进度条输出，日志更干净，适合 CI。
- **本地仓库缓存**：CI 环境每次都是全新容器，依赖全量下载很慢。应该把 `~/.m2/repository` 做成缓存（GitLab CI Cache、GitHub Actions Cache、Docker 层缓存），能显著缩短构建时间。
- **离线构建**：依赖预热到缓存后，用 `mvn -o clean package` 避免每次联网检查 SNAPSHOT 更新。
- **凭据注入**：私服账号通过 CI 的环境变量注入 `settings.xml`（用 `-s ci-settings.xml`），**绝不要把密码写进版本库**。
- **构建产物**：`mvn package` 之后用 `mvn -B deploy` 或直接把 `target/*.jar` 作为 artifact 上传。
- **并行与跳过**：`mvn -T 4 clean package` 加速多模块构建；临时跳过测试用 `-DskipTests`，但**正式流水线不建议长期跳过测试**。

### 9.3 常见报错速查

| 报错 | 常见原因 | 排查方向 |
| --- | --- | --- |
| `Could not resolve dependencies ... was cached in the local repository` | 本地仓库里有上次失败的 `*.lastUpdated` 标记 | 加 `-U` 强制更新，或删掉对应目录 |
| `Non-resolvable parent POM` | 父 POM 找不到 | 检查 `relativePath`、父 POM 是否已 install/deploy |
| `COMPILATION ERROR: package does not exist` | 依赖缺失或 scope 不对 | `mvn dependency:tree` 查生效 scope |
| `The POM for X is missing, no dependency information available` | 传递依赖的 POM 下载失败 | 加 `-U`、检查网络与镜像 |
| `Some problems were encountered while building the effective model` | 插件未指定版本等模型问题 | 按警告提示逐条修 |
| `Duplicate classes` / `Overlapping classes` | 依赖重复引入 | `mvn dependency:tree -Dverbose` 找冲突，`exclusions` 排除 |
| `Permission denied` 写 `target/` | 目标目录被占用（Windows 上常见于进程未退出） | 结束占用进程后重试 |
| `OutOfMemoryError` 构建期间 | Maven 自身 JVM 内存不足 | 调大 `MAVEN_OPTS` 的 `-Xmx` |

## 10. 小结

- Maven = 项目管理 + 构建自动化 + 依赖管理，核心是 **POM、坐标、仓库、生命周期**。
- 好处：管理更容易、构建更快、**工程体积更小**（jar 交给仓库，git/svn 只存源码）。
- 目录：`bin`（运行脚本）、`boot`（plexus-classworlds 类加载框架）、`conf`（`settings.xml`）、`lib`（运行时类库）、`LICENSE`/`NOTICE.txt`/`README.txt`。
- 常用命令：`mvn clean`、`mvn compile`、`mvn test`、`mvn package`、`mvn clean package`、`mvn install`、`mvn deploy`、`mvn site`、`mvn jar:jar`、`mvn archetype:generate`。
- 生命周期阶段**顺序执行**，执行后面阶段会先跑前面所有阶段。
- 约定优于配置：标准目录结构（`src/main/java`、`src/main/resources`、`src/test/java` …）+ 默认构建流程，绝大多数项目零配置。
- 排查问题的第一工具是 `mvn dependency:tree`；构建慢先看是否在联网拉 SNAPSHOT。**版本相关的参数与行为请以具体版本为准。**

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
