---
title: Maven<聚合>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<聚合>

> **一句话**：聚合解决「一次命令构建多个模块」——把根 POM 声明为 `packaging=pom`，用 `<modules>` 把模块目录列出来，Maven 会按依赖关系做拓扑排序（reactor）后依次构建。

> 说明：本篇由 OneNote 骨架笔记整理扩写，保留原有全部要点（聚合的作用、父 POM 的 packaging=pom、`<modules>` 列表）。

## 一、背景：为什么需要聚合

**一个项目往往由多个模块构成的，在进行编译时，针对每个模块都进行构建命令是一件非常繁琐又容易出错的事情，所以 Maven 的聚合功能能够替我们完成进行一次构建命令完成全部模块的构建。**

具体痛点包括：

- 需要手工 `cd` 进每个模块目录，重复执行 `mvn clean package`，模块一多就容易漏；
- 模块之间存在依赖关系（`user-service` 依赖 `user-core`），手工构建必须自己排好顺序；
- 一次构建可能因为某个模块没被重新安装，导致下游模块用到了仓库里的**旧版本**——这类问题往往到运行期才暴露；
- CI 脚本要维护一长串模块路径与构建顺序，模块增删时脚本也要跟着改。

Maven 的**聚合**（aggregation，也称 multi-module）就是为解决这个问题而生：通过一个「聚合模块」（aggregator）把要构建的模块整合起来，在聚合模块的目录下执行一次 `mvn clean install`，Maven 会自动解析模块间的依赖顺序并依次构建全部模块。

## 二、核心概念

### 2.1 聚合模块与 `<modules>`

**Maven 的聚合功能可以通过一个父模块将所有的要构建的模块整合起来，将父模块的打包类型声明为 POM，通过 `<modules>` 将各模块集中到父 POM 中。**

```xml
<modules>
    <module>user-core</module>
    <module>user-log</module>
    <module>user-service</module>
</modules>
```

关键事实：

- 聚合模块的 `<packaging>` **必须是 `pom`**。它本身不产出 jar/war，只承担「组织者」角色。
- `<module>` 的值是**相对于聚合 POM 所在目录的路径**，可以是目录名，也可以是带路径的目录（如 `../common-lib` 或 `modules/user-core`）。
- 模块列表中的路径指向的是**目录**，目录里必须有 `pom.xml`；不能直接写 `user-core/pom.xml`。
- 聚合模块通常同时也是各子模块的 `<parent>`（见「Maven<继承>」一篇），但二者并非强制绑定：纯聚合模块完全可以不被任何子模块继承。

```mermaid
flowchart TD
    ROOT["webapp-demo（聚合 POM）<br/>packaging=pom<br/>&lt;modules&gt; 列出各模块目录"] --> C["user-core<br/>jar"]
    ROOT --> L["user-log<br/>jar"]
    ROOT --> S["user-service<br/>jar"]
    S -->|依赖 user-core| C
    S -->|依赖 user-log| L
    ROOT -.->|"可同时作为 parent<br/>提供统一配置"| C
    ROOT -.->|"parent"| L
    ROOT -.->|"parent"| S
    C --> R["Reactor 构建顺序<br/>webapp-demo → user-core → user-log → user-service"]
    L --> R
    S --> R
```

图解说明：

- 聚合模块只负责「组织」，`packaging=pom` 的它不产出 jar/war；子模块的 `packaging` 由自己声明。
- 实线是**构建范围**（`<modules>`），虚线是**配置来源**（`<parent>`），两条线可以完全重合也可以分离。
- 模块之间是否互相依赖由 `<dependencies>` 决定，**列入 `<modules>` 不会自动产生依赖**——这是最常见的误解。

### 2.2 构建顺序是怎么决定的：反应堆（Reactor）

Maven 在执行一次聚合构建时，会把所有参与构建的模块放进一个称为**反应堆**（reactor）的集合中，并按依赖关系做**拓扑排序**：

1. 收集 `<modules>` 中声明的全部模块；
2. 读取每个模块的 POM，解析它们之间的依赖关系（包括模块间的相互依赖、插件依赖，以及继承关系）；
3. 按依赖关系排序：被依赖的模块先构建（上游先于下游）；
4. 依次对每个模块执行生命周期阶段（phase）。

排序的直观结论：

- **声明顺序不能保证构建顺序**。把 `user-service` 写在 `user-core` 前面，Maven 仍然会先构建 `user-core`，因为 `user-service` 依赖它。
- 若模块间存在**循环依赖**，Maven 无法排序，会直接报错（`The projects in the reactor contain a cyclic reference`）。这通常说明模块职责划分有问题，应当通过拆分公共部分来打破环。
- 构建顺序由**已声明的依赖关系**决定，而不是由目录层级决定；层级关系不参与排序。

```mermaid
flowchart TD
    A["执行 mvn clean install"] --> B["收集 <modules> 声明的全部模块"]
    B --> C["读取每个模块 POM，解析依赖 / 插件依赖 / 继承关系"]
    C --> D{"能拓扑排序吗?"}
    D -->|"存在循环依赖"| E["报错：The projects in the reactor<br/>contain a cyclic reference"]
    D -->|能| F["生成 Reactor Build Order<br/>被依赖者在前"]
    F --> G["依次对每个模块执行生命周期阶段"]
    G --> H["输出 Reactor Summary<br/>SUCCESS / FAILURE / SKIPPED"]
    H --> I{"有模块失败?"}
    I -->|是| J["BUILD FAILURE<br/>后续模块 SKIPPED<br/>可用 -rf 从失败点恢复"]
    I -->|否| K["BUILD SUCCESS"]
```

图解说明：

- 排序依据是**声明的依赖关系**，与 `<module>` 的书写顺序、目录层级都无关。
- 循环依赖无法拓扑排序，Maven 直接报错——这通常说明模块职责划分有问题，应提取公共部分打破环。
- 失败模块之后的模块会被标记 `SKIPPED`，所以看到一大片失败时要先找**第一个** FAILURE。

### 2.3 聚合与继承的区别

两者都常出现在同一个 POM 中，但解决的问题不同：

| 对比项 | 聚合（aggregation） | 继承（inheritance） |
| --- | --- | --- |
| 配置元素 | 聚合 POM 中的 `<modules>` | 子模块中的 `<parent>` |
| 解决的问题 | 一次命令构建多个模块（构建范围） | 配置复用、版本统一（配置来源） |
| 方向 | 父 → 子（父列出子） | 子 → 父（子指向父） |
| 必要性 | 聚合模块必须是 `packaging=pom` | 父 POM 必须是 `packaging=pom` |
| 可否单独存在 | 可以（纯聚合模块不被继承） | 可以（父 POM 来自仓库，不做聚合） |

常见组合是「根 POM 既是聚合模块又是 parent」，这样既统一构建入口，又统一版本与依赖管理。

```text
聚合与继承：一个管「构建范围」，一个管「配置来源」

  聚合（aggregation）：父列子 —— 「我一次构建谁？」
      webapp-demo (packaging=pom)
        |- <module> user-core
        |- <module> user-log
        `- <module> user-service
      构建范围：父 -> 子

  继承（inheritance）：子找父 —— 「我从哪拿配置？」
      user-core    --<parent>--> webapp-demo
      user-log     --<parent>--> webapp-demo
      user-service --<parent>--> webapp-demo
      配置来源：子 -> 父（properties / dependencyManagement / pluginManagement）

  三种常见组合：
    (1) 根 POM 既是 parent 又是 aggregator（最常见）
    (2) 纯聚合 POM + 外部 company-parent（模块各自继承公司 parent）
    (3) 纯 parent 只发布到仓库、不含 modules（供其他项目继承）

  关键区别：聚合写父 POM 里，继承写子 POM 里；方向相反、可以分离
```

图解说明：

- 两条线方向相反：聚合从父指向子（决定构建范围），继承从子指向父（决定配置来源）。
- 聚合模块必须是 `packaging=pom`；父 POM 也必须是 `packaging=pom`——两个要求常常落在同一个文件上，容易误以为它们是同一件事。
- 纯聚合模块（不作为 parent）完全合法，例如只负责把几个已有模块编进一次构建。

## 三、详细用法

### 3.1 一个完整的聚合 POM

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.xtpeach</groupId>
    <artifactId>webapp-demo</artifactId>
    <version>1.0.1</version>
    <!-- 聚合模块（同时也是 parent）必须是 pom 打包 -->
    <packaging>pom</packaging>

    <name>webapp-demo</name>

    <modules>
        <module>user-core</module>
        <module>user-log</module>
        <module>user-service</module>
    </modules>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
</project>
```

对应目录结构：

```text
webapp-demo/                 ← 聚合 POM（packaging=pom）
├── pom.xml
├── user-core/
│   ├── pom.xml
│   └── src/main/java/...
├── user-log/
│   ├── pom.xml
│   └── src/main/java/...
└── user-service/
    ├── pom.xml
    └── src/main/java/...
```

### 3.2 子模块的写法

子模块通过 `<parent>` 指向聚合/父 POM，并声明自己的 `artifactId` 与 `packaging`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.xtpeach</groupId>
        <artifactId>webapp-demo</artifactId>
        <version>1.0.1</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>user-core</artifactId>
    <packaging>jar</packaging>
</project>
```

`user-service` 依赖 `user-core` 时，声明的正是兄弟模块的坐标：

```xml
<dependency>
    <groupId>com.xtpeach</groupId>
    <artifactId>user-core</artifactId>
    <version>${project.version}</version>
</dependency>
```

在聚合构建中，Maven 发现这个依赖对应的是 reactor 里的 `user-core`，会**直接使用刚构建出来的产物**，而不必从仓库下载——这就是聚合相对逐模块构建的核心优势之一。

### 3.3 聚合模块可以嵌套

聚合模块本身可以是另一个聚合模块的子模块，形成多级结构：

```xml
<!-- 根 POM -->
<modules>
    <module>platform</module>
    <module>apps</module>
</modules>

<!-- apps/pom.xml -->
<modules>
    <module>app-a</module>
    <module>app-b</module>
</modules>
```

Maven 会递归展开所有层级的 `<modules>`，全部纳入同一个 reactor。

### 3.4 构建命令与常用选项

```bash
# 一次构建全部模块（install 让本地产物可被下游模块使用）
mvn clean install

# 只构建到打包阶段
mvn clean package

# 跳过测试
mvn clean install -DskipTests

# 并行构建（注意模块间依赖与线程安全，具体线程数取决于版本）
mvn -T 1C clean install
mvn -T 4 clean install

# 只构建指定模块及其上游依赖 / 下游依赖
mvn -pl user-service -am clean install    # -am: also make 上游依赖
mvn -pl user-core -amd clean install      # -amd: also make dependents 下游
mvn -pl user-core,user-log clean install  # 构建多个指定模块

# 从指定模块开始继续构建（常用于某个模块失败后恢复）
mvn -rf user-service clean install

# 离线构建
mvn -o clean install
```

> 说明：`--resume-from`（`-rf`）、`--projects`（`-pl`）、`--also-make`（`-am`）、`--also-make-dependents`（`-amd`）、`-T` 等选项在不同 Maven 版本上的行为细节（尤其是并行构建与 `-am` 的交互）可能存在差异，**以具体版本为准**，升级后建议重新验证。

```text
构建范围裁剪（假设 user-service 依赖 user-core）

  全量：mvn clean install
      [webapp-demo] → [user-core] → [user-log] → [user-service]

  -pl user-service            只构建它自己
      [user-service]                     ⚠ 依赖不在 reactor，会去仓库找

  -pl user-service -am        同时构建上游依赖
      [webapp-demo] → [user-core] → [user-service]      ✔ 常用

  -pl user-core -amd          同时构建下游依赖者
      [webapp-demo] → [user-core] → [user-service]

  -rf user-service            从失败模块继续
      （跳过前面的模块，适合失败后恢复）

  -T 1C / -T 4                并行构建
      ⚠ 模块间无依赖时收益大；写同一位置文件的插件会出问题
```

图解说明：

- `-pl` 只裁剪**构建范围**，不改变依赖解析：裁掉的模块会从仓库取，仓库里没有就会失败。
- `-am`（also make）是增量构建的默认搭档：改了 `user-service` 就把它依赖的上游一起重建，避免用到旧产物。
- `-rf` 适合「某模块失败后不想全量重跑」；`-T` 提速但要先验证插件是否线程安全。

### 3.5 与 CI/CD 的配合

- CI 上通常在**根目录**执行 `mvn clean install`（或 `mvn clean deploy`），一次覆盖全部模块；
- 需要加快反馈时配合 `-T` 并行与 `-DskipTests`（后者仅限非验证场景，合并前应跑完整测试）；
- 缓存本地仓库（`~/.m2/repository`）是加速 CI 的关键；
- 模块越多，reactor 越大，**构建顺序与失败恢复**就越重要：某个模块失败后，用 `-rf <模块>` 从失败点继续，而不是全量重跑。

## 四、典型示例

### 示例 1：一次聚合构建的输出

在根目录执行：

```bash
mvn clean install
```

输出节选（简化）：

```text
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO]
[INFO] webapp-demo                                                        [pom]
[INFO] user-core                                                          [jar]
[INFO] user-log                                                           [jar]
[INFO] user-service                                                       [jar]
[INFO]
[INFO] ---------------------< com.xtpeach:webapp-demo >---------------------
[INFO] Building webapp-demo 1.0.1                                         [1/4]
[INFO] --------------------------------[ pom ]-----------------------------
[INFO] ... (父 POM 不产出 jar，仅 install pom)
[INFO] --- maven-install-plugin:...:install (default-install) @ webapp-demo ---
[INFO] Installing ...\webapp-demo\pom.xml to ~/.m2/repository/com/xtpeach/webapp-demo/1.0.1/webapp-demo-1.0.1.pom
[INFO]
[INFO] ----------------------< com.xtpeach:user-core >-----------------------
[INFO] Building user-core 1.0.1                                           [2/4]
[INFO] --------------------------------[ jar ]-----------------------------
[INFO] --- maven-compiler-plugin:...:compile (default-compile) @ user-core ---
[INFO] --- maven-jar-plugin:...:jar (default-jar) @ user-core ---
[INFO] Building jar: ...\user-core\target\user-core-1.0.1.jar
[INFO] --- maven-install-plugin:...:install (default-install) @ user-core ---
[INFO]
[INFO] --------------------< com.xtpeach:user-service >---------------------
[INFO] Building user-service 1.0.1                                        [4/4]
[INFO] --------------------------------[ jar ]-----------------------------
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for webapp-demo 1.0.1:
[INFO]
[INFO] webapp-demo ....................................... SUCCESS [  0.512 s]
[INFO] user-core ......................................... SUCCESS [  3.221 s]
[INFO] user-log .......................................... SUCCESS [  1.874 s]
[INFO] user-service ...................................... SUCCESS [  4.960 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] Total time:  10.569 s
```

输出解读：

- **Reactor Build Order** 列出的是排序后的构建顺序，括号里的 `[pom]`/`[jar]` 是各模块的打包类型；
- 父 POM（`webapp-demo`）排在最前，因为它被所有子模块继承/依赖；
- `user-core` 先于 `user-service`，因为后者依赖前者；
- 末尾的 **Reactor Summary** 给出每个模块的成败与耗时，是定位失败模块的第一入口；某个模块失败时，它与后续模块会标记为 `SKIPPED`，且整次构建结果为 `BUILD FAILURE`。

### 示例 2：只改了一个模块时加快构建

```bash
# 只构建 user-service，并把它的上游依赖 user-core 一起构建
mvn -pl user-service -am clean install
```

输出中的 Reactor Build Order 只会包含 `webapp-demo`、`user-core`、`user-service`，`user-log` 不在其中。

### 示例 3：在模块内部单独构建

```bash
cd user-core
mvn clean install
```

此时 reactor 里只有 `user-core` 一个项目，父 POM 通过 `<relativePath>../pom.xml</relativePath>` 从文件系统解析。但如果 `user-core` 依赖兄弟模块 `user-log`，而它尚未安装到本地仓库，单独构建就会失败——所以**推荐在根目录做聚合构建**。

## 五、常见问题与注意事项

1. **聚合模块必须 `packaging=pom`**。写成 `jar` 时，子模块仍可构建，但聚合模块会被当作普通项目处理并试图打包，通常会报「no main manifest」之类的错误或产生无意义的空 jar。

2. **`<module>` 写的是目录，不是 `pom.xml` 文件**。写成 `<module>user-core/pom.xml</module>` 会找不到项目。

3. **循环依赖会让构建直接失败**。表现为 reactor 排序失败（cyclic reference）。解决方式是提取公共代码到独立模块，或合并职责过度耦合的模块。

4. **模块没被加入 `<modules>` 就不会参与聚合构建**。常见症状：新增了模块目录，却忘了在父 POM 里登记，导致下游引用它时从仓库拉到了旧版本。

5. **聚合 ≠ 依赖**。仅仅把模块列入 `<modules>`，并不会让它们之间产生依赖；依赖仍需在 `<dependencies>` 中显式声明。反过来，模块间声明依赖也不保证它会在同一次 reactor 中（必须先加入 `<modules>`）。

6. **父 POM 改动后子模块没生效**。多见于父 POM 未被安装到本地仓库、而 `relativePath` 又写错。检查方式：在根目录执行 `mvn -X clean install` 观察父 POM 的解析路径，或用 `mvn help:effective-pom` 看合并结果。

7. **并行构建（`-T`）的风险**。并行能提速，但若插件/脚本向同一位置写文件，或模块间通过非 Maven 声明的方式共享资源，可能出现难以复现的失败。开启前务必验证，且生产 CI 建议先串行跑通。

8. **`-DskipTests` 与 `-Dmaven.test.skip=true` 的区别**：前者仍会编译测试代码，只是跳过执行；后者连测试编译都跳过。具体行为以所用插件版本为准。

9. **使用继承后，parent 也必须像子模块一样加入到聚合模块中**，否则父 POM 不会被构建（详见「Maven<继承>」一篇）。

10. **IDE 的识别**。IntelliJ IDEA / Eclipse 导入聚合项目时应选择**根目录的 `pom.xml`**，这样 IDE 才会把全部模块识别为一个整体并正确解析模块间依赖；只导入单个子模块目录容易出现依赖找不到。

## 六、补充：聚合项目的模块划分与产物管理

### 6.1 模块该怎么拆

聚合只是构建层面的组织手段，模块划分是否合理决定了它是否好用。常见的划分维度：

- **按职责分层**：`*-api`（对外接口与 DTO）、`*-core`（领域模型与公共工具）、`*-service`（业务实现）、`*-web`（控制器与启动类）；
- **按业务域**：一个业务域一个模块，域内再细分；
- **按可复用性**：把跨项目复用的部分独立成模块或独立仓库。

判断划分是否合理的几个信号：

- 是否存在循环依赖（有则必须调整）；
- 改一个功能是否需要同时改很多模块（说明耦合过强）；
- 单独构建一个模块是否频繁失败（说明对兄弟模块的隐式依赖过重）。

### 6.2 产物与版本管理

聚合构建中，模块之间的依赖默认使用 reactor 中刚产出的产物，但**跨项目/跨仓库**依赖仍需从仓库下载。为了让版本可控，实践中建议：

- 统一用 `${project.version}` 引用同项目内模块，避免手写版本号导致不一致；
- 父 POM 的 `dependencyManagement` 统一声明外部依赖版本；
- 发布时用 `mvn clean deploy` 一次性发布全部模块，避免「部分模块发版、部分还是旧版本」；
- 若需要在模块间共享构建产物而不想走仓库，可在模块中使用构建目录引用等非常规做法，但这会削弱可移植性，通常不推荐。

### 6.3 聚合项目与持续集成的目录约定

为了让 CI 脚本稳定，建议固定如下约定：

```text
仓库根目录 = 聚合 POM 所在目录
构建命令    = mvn -B clean install（或 deploy）
缓存目录    = ~/.m2/repository
日志级别    = 默认 INFO，失败时用 -X 重跑
```

配合 `-pl/-am` 做增量构建时，要注意 CI 缓存与本地仓库状态的一致性，否则可能出现「缓存里是旧版本产物」的误判。构建参数的可用性与行为以具体 Maven 版本为准。

## 七、补充：聚合构建的排查清单

```mermaid
flowchart TD
    A["聚合构建失败"] --> B["看 Reactor Summary"]
    B --> C{"哪个模块 FAILURE?"}
    C --> D{"报错类型?"}
    D -->|"无法解析依赖 xxx"| E["上游模块没进 <modules><br/>或坐标 / 顺序写错"]
    D -->|"找不到父 POM"| F["parent 没被构建<br/>或 relativePath 写错"]
    D -->|"cyclic reference"| G["模块间循环依赖<br/>提取公共部分打破环"]
    D -->|"编译 / 测试失败"| H["正常代码问题<br/>用 -pl 失败模块 -am 单独复现"]
    E --> I["mvn help:effective-pom 核对合并结果"]
    F --> I
    G --> I
    H --> I
    I --> J["区分缓存与代码：<br/>mvn -o 判断是否依赖网络，-U 强制更新，必要时清本地仓库"]
```

图解说明：

- 排查顺序固定：先定位**第一个** FAILURE 模块，再按报错类型分类，最后才动手改配置。
- 「无法解析依赖」在聚合项目里绝大多数是**模块没登记进 `<modules>`**，而不是网络或仓库问题。
- `help:effective-pom` 能一次性把继承、profile、属性覆盖的结果摊开，是判断「配置到底生效成什么样」的最快手段。

遇到聚合构建失败时，按下面顺序排查通常最快：

1. **看 Reactor Summary**：确认哪个模块 `FAILURE`、哪些 `SKIPPED`；失败模块之后的模块被跳过是正常现象；
2. **区分「模块自身失败」与「依赖缺失」**：报「无法解析依赖 xxx」时，多半是上游模块没有被纳入 `<modules>`，或顺序/坐标写错；
3. **确认父 POM 是否被构建**：使用继承后，parent 也必须像子模块一样加入聚合模块，否则它不会被构建，子模块可能取到仓库里的旧版本；
4. **用 `-X` 或 `help:effective-pom` 核对实际生效的配置**：继承、`profiles`、`properties` 覆盖都可能在合并后与预期不符；
5. **区分本地缓存问题与代码问题**：用 `mvn -o`（离线）判断是否依赖网络；用 `-U` 强制更新；必要时清理本地仓库中对应构件目录；
6. **收敛构建范围**：先 `-pl <失败模块> -am` 单独构建失败链路，再回到全量构建。

## 八、小结

- 聚合解决「多模块项目一次命令构建」的问题：把父模块打包类型声明为 `pom`，用 `<modules>` 把各模块集中到父 POM 中。
- `<module>` 写的是相对路径目录；可嵌套，reactor 会递归展开。
- 构建顺序由 reactor 按依赖关系做拓扑排序决定，**不是声明顺序**；存在循环依赖时构建会直接失败。
- 常用命令：`mvn clean install`（全量）、`-pl/-am/-amd`（按模块裁剪）、`-rf`（从失败点恢复）、`-T`（并行）、`-o`（离线）。
- 聚合与继承经常合用但可分离：聚合管「构建范围」，继承管「配置复用」。
- 排错先看 Reactor Build Order 与 Reactor Summary，再用 `mvn help:effective-pom`、`mvn dependency:tree` 核对配置与依赖是否如预期；涉及选项细节时以具体 Maven 版本为准。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
