---
title: Maven<继承>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<继承>

> **一句话**：继承解决「配置复用」——把 `groupId`/`version`/`properties`/`dependencyManagement`/`pluginManagement` 提到父 POM（必须是 `packaging=pom`），子模块用 `<parent>` 一指就全部继承下来。

> 说明：本篇由 OneNote 骨架笔记整理扩写，保留原有全部要点（parent 标签写法、三条注意事项）。

## 一、背景：为什么需要继承

一个真实项目往往会被拆成多个模块：`user-core`（领域模型）、`user-log`（日志组件）、`user-service`（业务服务）、`webapp-demo`（Web 入口）。如果不加约束，每个模块的 `pom.xml` 都会重复地写一遍：

- 相同的 `groupId`、`version`；
- 相同的 `properties`（`maven.compiler.source`、`project.build.sourceEncoding`、`java.version` 等）；
- 相同的插件版本（`maven-compiler-plugin`、`maven-surefire-plugin`）；
- 相同的依赖版本（Spring、Jackson、JUnit 等）。

这种重复带来的问题是：改一个编译级别或升级一个插件版本，要手工同步 N 个文件；一旦漏改，就会出现模块之间行为不一致、难以排查的构建差异。

**Maven 中继承的概念与面向对象的继承概念是一致的，通过继承消除重复编码的行为。** 面向对象里子类复用父类的属性与方法；Maven 里子模块复用父 POM 中的配置。父 POM 把「公共的地方」提取出来，子模块通过 `<parent>` 继承。

与继承配合使用的是**聚合**（见「Maven<聚合>」一篇）：聚合解决「一次命令构建多个模块」，继承解决「多个模块共享配置」。工程实践中二者通常合二为一——父 POM 既声明 `<modules>` 做聚合，又作为子模块的 `<parent>`。

## 二、核心概念：POM 的继承关系

Maven 的每个 `pom.xml` 都是一个 `project` 对象，子 POM 通过 `<parent>` 元素指明父 POM，Maven 在解析时会**先解析父 POM，再把父 POM 的配置合并进子 POM**（这一过程称为 POM 继承 / inheritance assembly）。

几个关键事实：

- 父 POM 的打包类型**必须是 `pom`**（`<packaging>pom</packaging>`），否则它不能作为父。
- 父 POM 同样可以有父 POM，形成继承链，最终收敛到所有 Maven 项目都继承的「超级 POM」（Super POM），它提供了默认的 `build` 目录、`target` 输出目录、默认插件版本等默认值。
- 继承是**单向**的：子模块能看到父 POM 的配置，父 POM 不知道子模块存在（除了 `<modules>` 列表）。
- 父 POM 中被继承的元素有明确的清单（见下文「继承的规则」），不是所有元素都会被继承。

```mermaid
flowchart TD
    SUPER["超级 POM（Super POM）<br/>Maven 内置默认值"] --> CP["company-parent<br/>packaging=pom<br/>JDK 级别 / 插件版本 / 仓库"]
    CP --> PP["project-parent（webapp-demo）<br/>packaging=pom<br/>properties + dependencyManagement + pluginManagement"]
    PP --> M1["user-core<br/>packaging=jar<br/>只写 artifactId"]
    PP --> M2["user-log<br/>packaging=jar"]
    PP --> M3["user-service<br/>packaging=jar<br/>依赖 user-core"]
    PP -.->|"仅声明版本，不引入依赖"| DM["dependencyManagement"]
    PP ==>|"真实下发依赖"| DEP["dependencies"]
    DM --> M3
    DEP --> M1
    DEP --> M2
    DEP --> M3
```

图解说明：

- 继承链最终收敛到**超级 POM**，它提供了 `target` 目录、默认插件版本等基础默认值，所以任何模块的 effective POM 都会比源码里的长得多。
- 虚线与实线的区别是继承里最关键的一点：`dependencyManagement` 只传版本模板，`dependencies` 才是真把 jar 塞给每个子模块。
- 继承是**单向**的：子模块能看到父 POM，父 POM 除了 `<modules>` 之外不知道子模块的存在。

```mermaid
sequenceDiagram
    participant M as Maven
    participant S as 子模块 POM
    participant P as 父 POM
    participant SP as 超级 POM
    M->>S: 读取子模块 pom.xml
    M->>S: 解析 parent 元素（GAV 与 relativePath）
    M->>P: 按 relativePath 找本地文件
    alt 本地找到
        P-->>M: 使用本地父 POM
    else 本地没有
        M->>SP: 回退到本地/远程仓库按 GAV 查找
        SP-->>M: 使用仓库里的父 POM（可能是旧版本）
    end
    M->>SP: 继续向上解析，直到超级 POM
    M->>M: 合并：父 → 子覆盖，属性插值
    M-->>S: 得到 effective POM
```

图解说明：

- 合并是「父配置打底、子配置覆盖」，但要注意**属性插值发生在合并之后**——子模块覆盖 `spring.version` 会连带改变父 POM 里 `${spring.version}` 的引用结果。
- `relativePath` 找本地文件优先于仓库，这既是「本地改了父 POM 立即生效」的原因，也是「写错路径导致用到仓库旧版本」的坑。
- 排查继承问题永远看 `mvn help:effective-pom` 的输出，而不是自己脑补合并结果。

## 三、详细用法

### 3.1 父 POM 的写法

父 POM 的声明与平常一样，只是把公共部分提取出来：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.xtpeach</groupId>
    <artifactId>webapp-demo</artifactId>
    <version>1.0.1</version>
    <packaging>pom</packaging>   <!-- 父模块必须是 pom -->

    <name>webapp-demo</name>
    <description>父模块：统一管理版本、插件与公共依赖</description>

    <modules>
        <module>user-core</module>
        <module>user-log</module>
        <module>user-service</module>
    </modules>

    <properties>
        <java.version>1.8</java.version>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <spring.version>5.3.30</spring.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework</groupId>
                <artifactId>spring-core</artifactId>
                <version>${spring.version}</version>
            </dependency>
            <dependency>
                <groupId>junit</groupId>
                <artifactId>junit</artifactId>
                <version>4.13.2</version>
                <scope>test</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <!-- 所有子模块都要的依赖，写在这里 -->
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>1.7.36</version>
        </dependency>
    </dependencies>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.11.0</version>
                    <configuration>
                        <source>${maven.compiler.source}</source>
                        <target>${maven.compiler.target}</target>
                        <encoding>${project.build.sourceEncoding}</encoding>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

### 3.2 子模块继承父模块：`<parent>` 标签

**做法：子模块中加入 `parent` 标签进行继承。**

```xml
<!--parent-->
<parent>
    <!--parent groupid-->
    <groupId>com.xtpeach</groupId>
    <!--parent artifactid-->
    <artifactId>webapp-demo</artifactId>
    <!--parent version-->
    <version>1.0.1</version>
    <!--pom.xml location-->
    <relativePath>../pom.xml</relativePath>
</parent>

<artifactId>user-service</artifactId>
<packaging>jar</packaging>
```

各元素含义：

| 元素 | 含义 |
| --- | --- |
| `groupId` | 父 POM 的 groupId（必填） |
| `artifactId` | 父 POM 的 artifactId（必填） |
| `version` | 父 POM 的 version（必填） |
| `relativePath` | 父 POM 在**本地文件系统**中的相对路径，默认 `../pom.xml`；用于在父 POM 尚未安装到仓库时也能定位 |

`relativePath` 的解析逻辑值得单独说明：Maven 先按 `relativePath` 在文件系统中找父 POM；如果找不到，再退回到**本地仓库/远程仓库**按 GAV 坐标查找。把它显式写成 `../pom.xml` 可以让「本地源码目录里的父 POM」优先于「仓库里的旧版本父 POM」，避免出现「改了父 POM 却没生效」的问题。如果父 POM 来自外部依赖（例如公司内部的 `xxx-parent`），则应把 `relativePath` 置空：

```xml
<relativePath/>
```

```mermaid
flowchart TD
    A["子模块声明 <parent>"] --> B{"relativePath 怎么写?"}
    B -->|"默认 ../pom.xml 或显式路径"| C["先按相对路径在文件系统找"]
    B -->|"<relativePath/> 置空"| D["直接跳过文件系统"]
    C --> E{"本地找到 pom.xml ?"}
    E -->|是| F["用本地父 POM（改了立即生效）"]
    E -->|否| G["回退：按 GAV 到本地仓库 / 远程仓库找"]
    D --> G
    G --> H{"仓库里有吗?"}
    H -->|有| I["用仓库里的父 POM<br/>可能是旧版本 → 改了没效果"]
    H -->|没有| J["构建失败：Non-resolvable parent POM"]
    F --> K["合并生成 effective POM"]
    I --> K
```

图解说明：

- 显式写 `../pom.xml` 能保证「本地源码里的父 POM」优先于「仓库里的旧版本」，是避免「改了父 POM 却没生效」的第一道保险。
- 外部父 POM（公司级 parent、BOM）必须把 `relativePath` 置空，否则 Maven 会在错误的目录里白找一遍再回退仓库。
- 「改了没生效」几乎总是解析到了仓库里的旧父 POM，用 `mvn -X` 观察实际解析路径最快定位。

### 3.3 继承的规则：哪些会被继承，哪些不会

这是继承中最容易出错的部分。

**会被继承的主要元素**：

- `groupId`、`version`（子模块省略时自动继承）；
- `properties`（属性会被继承并可在子模块中覆盖）；
- `dependencies`（父 POM 的 `<dependencies>` 会**全部**下发给子模块）；
- `dependencyManagement`（只提供默认版本/scope/exclusions，不引入实际依赖）；
- `build` 中的 `pluginManagement`、部分 `build` 配置（如 `sourceDirectory` 之外的多数全局设置，具体以 POM 规范为准）；
- `profiles`（注意 profile 的激活与合并规则较复杂）；
- `reporting`、`distributionManagement` 等。

**不会被子模块继承/需要子模块自己声明的**：

- `artifactId`（必须由子模块自己写，见下文注意事项）；
- `packaging`（父 POM 是 `pom`，子模块按自身需要写 `jar`/`war`）；
- `modules`（子模块不会再继承模块列表）；
- `name`、`url`、`description` 等描述性元素在继承时会做合并或由子模块覆盖。

### 3.4 `dependencies` 与 `dependencyManagement` 在继承中的差别

父 POM 里的这两处配置，效果完全不同：

- 父 POM 的 `<dependencies>`：每个子模块**都会引入**这些依赖。适合「所有模块都要用」的依赖，如日志门面、统一测试框架。
- 父 POM 的 `<dependencyManagement>`：**只声明版本和 scope，不会引入依赖**。子模块仍需自己写 `<dependency>`，但可以省略 `<version>`（以及继承 scope/exclusions）。适合「部分模块用到，但版本必须统一」的依赖。

这是控制多模块版本一致性的主力手段：版本只在父 POM 出现一次，子模块只写 `groupId`/`artifactId`。

```text
父 POM 两种配置的效果差异

  [A] 父 POM <dependencies>（真引入）
      父 POM : dependencies -> slf4j-api 1.7.36
        |
        +--> user-core     : 有 slf4j
        +--> user-log      : 有 slf4j
        +--> user-service  : 有 slf4j        <-- 无条件全下发

  [B] 父 POM <dependencyManagement>（只管版本）
      父 POM : dependencyManagement -> spring-core, version 5.3.30
        |
        +--> user-core     : 没有 spring-core
        +--> user-log      : 没有 spring-core
        +--> user-service  : 自己写了 <dependency> 才真正引入，版本继承

  口诀：dependencies = 全员发；dependencyManagement = 谁要谁领，版本统一
```

图解说明：

- 把「多数模块用不到」的依赖写进父 POM 的 `dependencies`，会让所有子模块都背上它，这是最常见的依赖污染来源。
- `dependencyManagement` 不会引入任何 jar，但子模块声明时能省略 `<version>`、继承 `scope` 与 `exclusions`。
- 经验法则：**公共到所有模块必须有的才放 `dependencies`，其余一律走 `dependencyManagement` 或 BOM**。

### 3.5 属性与覆盖

父 POM 的 `properties` 会被子模块继承，子模块声明同名属性即可覆盖：

```xml
<!-- 父 POM -->
<properties>
    <java.version>1.8</java.version>
    <spring.version>5.3.30</spring.version>
</properties>

<!-- 子模块：个别模块需要更高版本 -->
<properties>
    <java.version>11</java.version>
</properties>
```

需要注意的是，属性是**就近生效**的：如果子模块覆盖了 `spring.version`，那么父 POM 中用 `${spring.version}` 声明的依赖版本在子模块的构建里也会随之变化（属性插值发生在合并后的 POM 上）。因此覆盖公共属性要谨慎，最好只覆盖确实只影响本模块的属性。

## 四、继承与聚合的关系

| 对比项 | 继承（inheritance） | 聚合（aggregation） |
| --- | --- | --- |
| 配置位置 | 子模块的 `<parent>` | 父 POM 的 `<modules>` |
| 解决的问题 | 配置复用、版本统一 | 一次命令构建多个模块 |
| 方向 | 子 → 父（子找父） | 父 → 子（父列子） |
| 是否必须父 POM 是 `pom` 类型 | 是 | 是（聚合模块本身通常也是 `pom`） |
| 是否可单独存在 | 可以（父 POM 只发布到仓库供继承） | 可以（聚合模块不作为 parent） |

实践中二者经常合并，但**不是必须绑定**：可以有一个纯聚合的 `aggregator` POM，同时所有模块都继承公司统一的 `company-parent`。

```text
继承与聚合的方向正好相反

  继承（inheritance）：子找父，配置向上流
        user-core ─┐
        user-log  ─┼──► <parent> webapp-demo
        user-svc  ─┘
        「我从哪拿配置？」

  聚合（aggregation）：父列子，构建向下展开
        webapp-demo ─┬──► <modules> user-core
                     ├──► user-log
                     └──► user-service
        「我一次构建谁？」

  三种常见组合：
    ① 根 POM 既是 parent 又是 aggregator（最常见）
    ② 纯聚合 POM + 外部 company-parent（模块各自继承公司 parent）
    ③ 纯 parent 只发布到仓库，不含 modules（供其他项目继承）
```

图解说明：

- 方向相反是理解两者的关键：继承回答「配置从哪来」，聚合回答「一次构建包含谁」。
- 二者合用时容易混淆「聚合模块要不要同时是 parent」——答案是都可以，取决于是否要统一配置。
- 使用继承后，parent 自己也要能被构建（加入 `<modules>` 或作为 reactor 根），否则子模块会取到仓库里的旧版本。

## 五、典型示例

### 示例 1：完整的多模块继承结构

目录结构：

```text
webapp-demo/
├── pom.xml              ← 父 POM（packaging=pom）
├── user-core/
│   └── pom.xml
├── user-log/
│   └── pom.xml
├── user-service/
│   └── pom.xml
└── webapp-demo-web/
    └── pom.xml
```

`user-core/pom.xml`：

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

    <!-- groupId / version 继承自父 POM，不写 -->
    <artifactId>user-core</artifactId>
    <packaging>jar</packaging>
</project>
```

`user-service/pom.xml`（依赖兄弟模块，版本由父 POM 的 dependencyManagement 统一）：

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

    <artifactId>user-service</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <!-- 兄弟模块：依赖反应堆（reactor）中的模块 -->
        <dependency>
            <groupId>com.xtpeach</groupId>
            <artifactId>user-core</artifactId>
            <version>${project.version}</version>
        </dependency>
        <!-- 版本由父 POM 的 dependencyManagement 提供 -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
        </dependency>
    </dependencies>
</project>
```

### 示例 2：验证继承是否生效

```bash
# 在子模块目录执行，查看合并继承后的最终 POM
mvn help:effective-pom

# 只想看依赖继承与版本仲裁结果
mvn dependency:tree

# 在父模块目录执行，一次构建全部模块
mvn clean install
```

`help:effective-pom` 的输出是排查继承问题的第一手材料：它会把父 POM、超级 POM 的配置全部合并并完成属性插值，输出的就是 Maven 真正使用的那份 POM。可以配合 `-Doutput=effective-pom.xml` 把结果写到文件里再细看（参数名以具体插件版本为准）。

## 六、注意事项（原文三条要点）

### 1. groupId 与 version 继承自父模块

> 子模块没有声明 `groupId` 和 `version`，这两个属性继承自父模块。但如果子模块有不同于父模块的 `groupId`、`version`，也可指定。

即：父 POM 中写了 `groupId`、`version` 后，子模块可以完全省略；需要时也可以显式覆盖为自己想要的值。覆盖 `groupId` 会让该模块的坐标变成另一组 GAV，需要谨慎（会影响下游对该模块的引用方式）。

### 2. 不应该继承 artifactId

> 不应该继承 `artifactId`；如果 `groupId`、`version`、`artifactId` 完全继承的话会造成坐标冲突；另外即使使用不同的 `groupId` 或 `version`，同样的 `artifactId` 也容易产生混淆。

`artifactId` 在 POM 规范中**不会**被子模块继承，每个模块必须自己声明。原因是显而易见的：如果连 `artifactId` 都继承，子模块与父模块的 GAV 完全相同，在仓库中会互相覆盖，造成坐标冲突（两个不同的构件抢同一个位置）；而即使通过不同的 `groupId`/`version` 规避了冲突，多个模块共用一个 `artifactId` 也会在依赖声明、日志、构建产物命名上产生混淆。

### 3. 使用继承后 parent 也必须加入到聚合模块中

> 使用继承后，parent 也必须像子模块一样加入到聚合模块中。

这里说的是聚合模块的完整性：既然父 POM 自己也参与构建（例如它需要被执行 `mvn install` 以便安装到本地仓库），就应当把它和所有子模块一起纳入构建范围。实践中通常有两种做法：

- 父 POM 作为聚合模块的**根**（即在根目录执行 `mvn clean install`，它本身就是 reactor 的一部分）；
- 如果聚合模块是另一个独立 POM，则需要在它的 `<modules>` 中显式列出父模块所在目录，例如：

```xml
<modules>
    <module>../webapp-demo</module>   <!-- parent 也必须加入聚合模块 -->
    <module>../webapp-demo/user-core</module>
    <module>../webapp-demo/user-service</module>
</modules>
```

否则父 POM 不会被构建，依赖它的子模块在一次聚合构建中可能取到仓库里的旧版本，造成「本地改了不生效」的典型问题。

## 七、常见问题与注意事项

1. **父 POM 必须是 `packaging=pom`**。否则子模块解析时会报「Invalid packaging for parent POM」之类的错误。

2. **`relativePath` 写错导致用到了仓库里的旧父 POM**。症状是「改了父 POM 完全没效果」。用 `mvn help:effective-pom` 或 `mvn -X` 观察实际解析到的父 POM 路径。

3. **父 POM 改了版本号，子模块要同步**。`<parent>` 中的 `version` 是必填项，不会自动跟着本地父 POM 变。常见做法是用占位符如 `${revision}`（CI Friendly Versions 特性）来避免大规模手改，具体支持情况以具体 Maven 版本为准。

4. **父 POM 的 `<dependencies>` 会无条件下发给所有子模块**。把一个「大多数模块用不到」的依赖放进父 POM 的 `<dependencies>`（而不是 `dependencyManagement`）会让所有模块都背上它，是常见的依赖污染来源。

5. **继承不是万能的**。`pluginManagement` 只管插件版本与默认配置；插件的 `<executions>` 若写在父 POM 的 `plugins` 中也会被继承，可能导致子模块重复执行绑定。对「只希望部分模块执行」的插件，应放进父 POM 的 `pluginManagement` 并由子模块显式声明。

6. **profile 与继承**。父 POM 中的 profile 不会自动激活到子模块的构建中，需要按合并后的激活条件判断，排查时同样以 `help:effective-pom` 为准。

7. **版本敏感行为**。POM 合并规则（元素继承清单、属性插值时机、profile 合并）在 Maven 3.x 与 4.x 之间有差异，涉及细节请以具体版本为准。

## 八、补充：继承的典型落地模式

### 8.1 三层结构：company-parent → project-parent → modules

大型组织里常见的做法是三层继承：

```text
company-parent（公司级：统一 JDK 级别、插件版本、仓库地址、编码）
└── project-parent（项目级：版本、依赖清单、业务公共配置；同时聚合 modules）
    ├── user-core
    ├── user-log
    └── user-service
```

- `company-parent` 通常以独立构件形式发布到公司私服，所有项目通过 `<parent>` + `<relativePath/>` 继承；
- `project-parent` 放在仓库根目录，既是 parent 又是 aggregator；
- 子模块只写 `artifactId`，其余继承。

这种结构的收益是「改一处、全公司生效」，代价是父 POM 的变更影响面很大，因此父 POM 的升级应当走版本化发布与灰度验证，而不是直接在主干上改。

### 8.2 用 BOM 代替继承做版本管理

当只需要统一依赖版本、不希望引入继承关系时，可以改用 BOM 导入：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>2.7.18</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

要点：`type` 必须是 `pom`，`scope` 必须是 `import`；导入后该 BOM 中的 `dependencyManagement` 会并入当前 POM，子模块再声明依赖时就可以省略版本。

### 8.3 继承带来的「隐式耦合」与对策

继承虽然省事，但也把子模块与父 POM 紧紧绑在一起：

- 父 POM 改动会影响所有子模块，父 POM 的回归成本高；
- 子模块无法自由选择与父 POM 不同的插件配置（需覆盖）；
- 继承链过深时，`mvn help:effective-pom` 的输出会变得冗长，排错难度上升。

对策是**克制**：只把真正全局一致的配置放到父 POM；模块特有的配置写在模块自己的 `pom.xml`；依赖版本用 `dependencyManagement` 或 BOM 管理，而不是在父 POM 的 `<dependencies>` 里堆一堆「也许用得到」的依赖。

## 九、小结

- Maven 继承与面向对象继承概念一致，目的是**消除重复配置**：把 `groupId`/`version`、`properties`、`dependencyManagement`、`pluginManagement` 等公共部分提取到父 POM。
- 子模块通过 `<parent>` 继承，需要写全父 POM 的 `groupId`/`artifactId`/`version`，并用 `<relativePath>` 指明父 POM 的本地路径（默认 `../pom.xml`；外部父 POM 写 `<relativePath/>`）。
- 父 POM 的打包类型必须是 `pom`；`artifactId` 不被继承，必须由子模块自己声明。
- 子模块可省略 `groupId`、`version`（继承父模块），也可显式覆盖为不同的值。
- 父 POM 的 `<dependencies>` 会被所有子模块继承（真引入），`<dependencyManagement>` 只统一版本/scope（不引入），这是多模块版本管控的关键。
- 继承（子找父）与聚合（父列子）经常合用，但可分离；使用继承后，parent 也应加入聚合模块的 `<modules>`，否则它不会被构建。
- 排查继承问题的首选工具是 `mvn help:effective-pom`，配合 `mvn dependency:tree` 看依赖与版本是否如预期。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
