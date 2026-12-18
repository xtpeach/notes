---
title: Maven<pom.xml>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<pom.xml>

`pom.xml`（Project Object Model，项目对象模型）是 Maven 工程的**唯一配置文件**：项目坐标、依赖、插件、构建流程、发布位置全都在这里声明。理解 pom.xml 的元素结构，就是理解 Maven 本身。

需要先说明一点：原笔记是 OneNote 导出的元素清单，**顺序是乱的、层级是散的**（同一个元素会重复出现多次，闭合标签也有错位）。本文按 POM 的**真实层级**重新组织，把原笔记中出现的每一个元素和注释全部保留并归位，同时补齐语法与用法说明。涉及版本敏感的行为会标注"以具体版本为准"。

## 0. 文件骨架

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>demo</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>demo-maven</name>
    <url>http://maven.apache.org</url>
    <description>A maven project to study maven.</description>
</project>
```

- `xmlns` / `xmlns:xsi`：XML 命名空间声明，POM 4.0.0 的命名空间是 `http://maven.apache.org/POM/4.0.0`。
- `xsi:schemaLocation`：声明遵循哪个 XSD，用于 IDE 校验与自动补全。

一个更完整的骨架（多模块 + 构建 + 依赖 + profile）见文末第 17 节。

### 0.1 POM 整体结构树（先有全局观）

```text
<project>  ← 根元素，所有内容都在它下面
├── modelVersion                POM 模型版本，固定 4.0.0
├── parent                      父 POM 坐标（继承的入口）
├── GAV 坐标
│   ├── groupId                 仓库目录层级（com.example → com/example）
│   ├── artifactId              构件名
│   ├── version                 版本（SNAPSHOT = 开发中）
│   └── packaging               jar / war / pom / maven-plugin … 决定默认生命周期
├── 元信息（给人看的，文档用）
│   ├── name / url / description / inceptionYear
│   ├── organization / licenses / developers / contributors
│   └── issueManagement / ciManagement / scm / mailingLists
├── properties                  自定义属性（${} 引用的来源）
│── 依赖相关
│   ├── dependencyManagement    版本模板（只声明，不引入）
│   ├── dependencies            实际引入的依赖
│   └── repositories            依赖仓库
├── build                       构建配置（最复杂的一块）
│   ├── 目录类                   sourceDirectory / outputDirectory / finalName …
│   ├── resources               主资源 + filtering
│   ├── testResources           测试资源
│   ├── pluginManagement        插件模板（只声明，不执行）
│   ├── plugins                 实际执行的插件 → executions/execution → goals
│   └── extensions              构建扩展
├── pluginRepositories          插件仓库
├── modules                     聚合的子模块（packaging=pom 时用）
├── profiles                    环境差异化构建（内含 build / dependencies / properties …）
├── reporting                   mvn site 报表
└── distributionManagement      发布位置（release / snapshot / site）
```

图解说明：

- 这棵树就是全文的目录：**坐标 → 元信息 → 属性 → 依赖 → 构建 → 仓库 → 模块 → profile → 发布**。
- 三组「模板 vs 生效」最容易混：`dependencyManagement`/`dependencies`、`pluginManagement`/`plugins`、`properties`/实际引用。
- 画成树是为了强调**层级不可乱**：XSD 规定了兄弟元素的先后顺序，写反了 Maven 会直接拒绝解析。
- 真正决定构建行为的是 `build` 这一支，其余大多是「声明信息」，不影响编译打包。

## 1. 坐标与基本信息

### 1.1 modelVersion

```xml
<!-- 声明项目描述符遵循哪一个POM模型版本。模型本身的版本很少改变，虽然如此，但它仍然是必不可少的，
     这是为了当Maven引入了新的特性或者其他模型变更的时候，确保稳定性。 -->
<modelVersion>4.0.0</modelVersion>
```

目前固定写 `4.0.0`。Maven 2.x/3.x 都使用这个模型版本；它**与 Maven 自身版本无关**。

### 1.2 groupId

```xml
<!-- 项目的全球唯一标识符，通常使用全限定的包名区分该项目和其他项目。并且构建时生成的路径也是由此生成，
     如com.mycompany.app生成的相对路径为：/com/mycompany/app -->
<groupId>com.mycompany.app</groupId>
```

groupId 决定了构件在仓库中的**目录层级**：把 `.` 换成 `/` 就是仓库路径前缀。

### 1.3 artifactId

```xml
<!-- 构件的标识符，它和group ID一起唯一标识一个构件。换句话说，你不能有两个不同的项目拥有同样的artifact ID
     和groupID；在某个特定的group ID下，artifact ID也必须是唯一的。构件是项目产生的或使用的一个东西，Maven
     为项目产生的构件包括：JARs，源码，二进制发布和WARs等。 -->
<artifactId>demo</artifactId>
```

坐标（GAV）如何变成仓库里的一个文件：

```text
GAV 三段式                              本地/远程仓库中的路径
groupId    = com.mycompany.app   →   com/mycompany/app
artifactId = demo                 →   demo
version    = 1.0-SNAPSHOT         →   1.0-SNAPSHOT
packaging  = jar                  →   .jar

最终坐标路径：
  ~/.m2/repository/com/mycompany/app/demo/1.0-SNAPSHOT/demo-1.0-SNAPSHOT.jar
  └─────── groupId ───────┘└─art─┘└── version ──┘└─── artifactId-version ───┘

同一坐标下可以有多个产物，靠 classifier 区分：
  demo-1.0-SNAPSHOT.jar
  demo-1.0-SNAPSHOT-sources.jar     ← classifier=sources
  demo-1.0-SNAPSHOT-javadoc.jar     ← classifier=javadoc
  demo-1.0-SNAPSHOT-tests.jar       ← classifier=tests
```

图解说明：

- 坐标不是「名字」而是「地址」：把 groupId 的 `.` 换成 `/`、拼上 artifactId 和 version，就是仓库里的目录结构。
- `classifier` 用来放同一坐标的不同产物（源码包、文档包、测试包），它不参与依赖唯一性之外的其他计算。
- SNAPSHOT 版本在仓库里会带时间戳/构建号后缀，所以「同名文件会被覆盖」的感觉来自 SNAPSHOT，正式 RELEASE 版本不允许覆盖。
- 找 jar 找不着时，直接按这条路径去本地仓库看目录是否存在，是排查依赖问题的第一步。

### 1.4 packaging

```xml
<!-- 项目产生的构件类型，例如jar、war、ear、pom。插件可以创建他们自己的构件类型，所以前面列的不是全部构件类型 -->
<packaging>jar</packaging>
```

`packaging` **同时影响默认生命周期绑定的插件**：jar 走 `maven-jar-plugin`，war 走 `maven-war-plugin`，pom 走 `maven-site-plugin` 等。常见取值：`jar`（默认）、`war`、`pom`（父工程/聚合工程）、`maven-plugin`、`ear`。

### 1.5 version

```xml
<!-- 项目当前版本，格式为:主版本.次版本.增量版本-限定版本号 -->
<version>1.0-SNAPSHOT</version>
```

- `-SNAPSHOT`：开发中的不稳定版本，Maven 会定期到远程仓库检查更新。
- 正式版本不要带 `-SNAPSHOT`，且**已发布的 RELEASE 版本不允许覆盖**。

### 1.6 name / url / description

```xml
<!-- 项目的名称, Maven产生的文档用 -->
<name>demo-maven</name>

<!-- 项目主页的URL, Maven产生的文档用 -->
<url>http://maven.apache.org</url>

<!-- 项目的详细描述, Maven 产生的文档用。 当这个元素能够用HTML格式描述时（例如，CDATA中的文本会被解析器忽略，
     就可以包含HTML标签）， 不鼓励使用纯文本描述。如果你需要修改产生的web站点的索引页面，你应该修改你自己的
     索引页文件，而不是调整这里的文档。 -->
<description>A maven project to study maven.</description>
```

### 1.7 inceptionYear

```xml
<!-- 项目创建年份，4位数字。当产生版权信息时需要使用这个值。 -->
<inceptionYear>2020</inceptionYear>
```

## 2. parent（继承）

```xml
<parent>
    <!-- 被继承的父项目的构件标识符 -->
    <artifactId>xxx</artifactId>
    <!-- 被继承的父项目的全球唯一标识符 -->
    <groupId>xxx</groupId>
    <!-- 被继承的父项目的版本 -->
    <version>xxx</version>
    <!-- 父项目的pom.xml文件的相对路径。相对路径允许你选择一个不同的路径。默认值是../pom.xml。
         Maven首先在构建当前项目的地方寻找父项目的pom，其次在文件系统的这个位置（relativePath位置），
         然后在本地仓库，最后在远程仓库寻找父项目的pom。 -->
    <relativePath>../pom.xml</relativePath>
</parent>
```

原笔记说明：**父项目的坐标。如果项目中没有规定某个元素的值，那么父项目中的对应值即为项目的默认值。坐标包括 group ID、artifact ID 和 version。**

继承下来的内容主要包括：`groupId`/`version`（可省略不写）、`dependencies`、`dependencyManagement`、`build`（含 `pluginManagement`）、`properties`、`profiles`、`repositories`、`distributionManagement` 等。注意 **`artifactId`、`name`、`url` 等不会继承**（部分元素如 `url` 会被子项目覆盖）。

典型 Spring Boot 项目：

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.5</version>
    <relativePath/>
</parent>
```

`<relativePath/>`（空值）表示**不查本地相对路径，直接去仓库找父 POM**。

父 POM 的查找顺序与继承结果：

```mermaid
flowchart TD
    A[子模块 pom.xml 声明 parent] --> B{relativePath 指向的文件存在?}
    B -->|存在| C[直接用本地父 POM]
    B -->|不存在 或 写了空 relativePath| D{本地仓库有父 POM?}
    D -->|有| E[用本地仓库的父 POM]
    D -->|没有| F[去远程仓库下载父 POM]
    C --> G[合并出 effective-pom]
    E --> G
    F --> G
    G --> H[groupId / version 省略则取父值<br/>properties / dependencies / build 全部继承]
    G --> I[artifactId 必须自己写<br/>name / url 等文档信息不继承]
```

图解说明：

- 查找顺序是「本地相对路径 → 本地仓库 → 远程仓库」，`relativePath` 默认 `../pom.xml`，所以多模块工程不用写也能找到。
- Spring Boot 官方 parent 常用 `<relativePath/>`，意思就是「别去本地目录找，直接从仓库解析」，避免本地残留的同名 pom 干扰。
- 继承只是**给默认值**：子模块没写就拿父的，写了就覆盖；`artifactId` 例外，它永远必须自己写。
- 父 POM 不存在或版本写错时，报错通常是 `Non-resolvable parent POM`，本质就是上面三条路径全都没找到。

顺带区分一对最常被搞混的概念：**继承（`<parent>`）是「拿配置」，聚合（`<modules>`）是「一起构建」**。两者没有任何依赖关系，可以只继承不聚合（用远端 BOM 父 POM），也可以只聚合不继承（聚合工程的 pom 里不写 parent）。同一个 `packaging=pom` 的父工程同时写两者，只是最常见的习惯写法。

## 3. prerequisites

```xml
<!-- 描述了这个项目构建环境中的前提条件。 -->
<prerequisites>
    <!-- 构建该项目或使用该插件所需要的Maven的最低版本 -->
    <maven>3.6.3</maven>
</prerequisites>
```

注：`prerequisites` 元素**主要对 maven-plugin 类型的项目有意义**，普通项目一般用 `maven-enforcer-plugin` 来强制版本约束。**具体行为以具体版本为准。**

## 4. issueManagement（问题管理）

```xml
<!-- 项目的问题管理系统(Bugzilla, Jira, Scarab,或任何你喜欢的问题管理系统)的名称和URL，本例为 jira -->
<issueManagement>
    <!-- 问题管理系统（例如jira）的名字 -->
    <system>jira</system>
    <!-- 该项目使用的问题管理系统的URL -->
    <url>http://jira.baidu.com/banseon</url>
</issueManagement>
```

`system` 常见取值：`jira`、`bugzilla`、`github`、`gitlab` 等。

## 5. ciManagement（持续集成）

```xml
<ciManagement>
    <!-- 持续集成系统的名字，例如continuum -->
    <system></system>
    <!-- 该项目使用的持续集成系统的URL（如果持续集成系统有web接口的话）。 -->
    <url></url>

    <!-- 构建完成时，需要通知的开发者/用户的配置项。包括被通知者信息和通知条件（错误，失败，成功，警告） -->
    <notifiers>
        <notifier>
            <!-- 配置一种方式，当构建中断时，以该方式通知用户/开发者 -->
            <!-- 传送通知的途径 -->
            <type></type>
            <!-- 发生错误时是否通知 -->
            <sendOnError></sendOnError>
            <!-- 构建失败时是否通知 -->
            <sendOnFailure></sendOnFailure>
            <!-- 构建成功时是否通知 -->
            <sendOnSuccess></sendOnSuccess>
            <!-- 发生警告时是否通知 -->
            <sendOnWarning></sendOnWarning>
            <!-- 不赞成使用。通知发送到哪里 -->
            <address></address>
            <!-- 扩展配置项 -->
            <configuration></configuration>
        </notifier>
    </notifiers>
</ciManagement>
```

## 6. mailingLists（邮件列表）

```xml
<!-- 该元素描述了项目相关的所有邮件列表。自动产生的网站引用这些信息。 -->
<mailingLists>
    <mailingList>
        <!-- 邮件的名称 -->
        <name>Demo</name>
        <!-- 发送邮件的地址或链接，如果是邮件地址，创建文档时，mailto: 链接会被自动创建 -->
        <post>banseon@126.com</post>
        <!-- 订阅邮件的地址或链接，如果是邮件地址，创建文档时，mailto: 链接会被自动创建 -->
        <subscribe>banseon@126.com</subscribe>
        <!-- 取消订阅邮件的地址或链接，如果是邮件地址，创建文档时，mailto: 链接会被自动创建 -->
        <unsubscribe>banseon@126.com</unsubscribe>
        <!-- 你可以浏览邮件信息的URL -->
        <archive>http:/hi.baidu.com/banseon/demo/dev/</archive>
    </mailingList>
</mailingLists>
```

## 7. developers 与 contributors

### 7.1 developers（开发者列表）

```xml
<!-- 项目开发者列表 -->
<developers>
    <!-- 某个项目开发者的信息 -->
    <developer>
        <!-- SCM里项目开发者的唯一标识符 -->
        <id>HELLO WORLD</id>
        <!-- 项目开发者的全名 -->
        <name>banseon</name>
        <!-- 项目开发者的email -->
        <email>banseon@126.com</email>
        <!-- 项目开发者的主页的URL -->
        <url></url>
        <!-- 项目开发者在项目中扮演的角色，角色元素描述了各种角色 -->
        <roles>
            <role>Project Manager</role>
            <role>Architect</role>
        </roles>
        <!-- 项目开发者所属组织 -->
        <organization>demo</organization>
        <!-- 项目开发者所属组织的URL -->
        <organizationUrl>http://hi.baidu.com/xxx</organizationUrl>
        <!-- 项目开发者属性，如即时消息如何处理等 -->
        <properties>
            <dept>No</dept>
        </properties>
        <!-- 项目开发者所在时区， -11到12范围内的整数。 -->
        <timezone>-5</timezone>
    </developer>
</developers>
```

### 7.2 contributors（其他贡献者）

```xml
<!-- 项目的其他贡献者列表 -->
<contributors>
    <!-- 项目的其他贡献者。参见developers/developer元素 -->
    <contributor>
        <!-- 项目贡献者的全名 -->
        <name></name>
        <!-- 项目贡献者的email -->
        <email></email>
        <!-- 项目贡献者的主页的URL -->
        <url></url>
        <!-- 项目贡献者所属组织 -->
        <organization></organization>
        <!-- 项目贡献者所属组织的URL -->
        <organizationUrl></organizationUrl>
        <!-- 项目贡献者在项目中扮演的角色，角色元素描述了各种角色 -->
        <roles>
            <role>Project Manager</role>
            <role>Architect</role>
        </roles>
        <!-- 项目贡献者属性，如即时消息如何处理等 -->
        <properties>
            <dept>No</dept>
        </properties>
        <!-- 项目贡献者所在时区， -11到12范围内的整数。 -->
        <timezone></timezone>
    </contributor>
</contributors>
```

`contributor` 与 `developer` 元素结构相同，区别是 contributor **没有 `id` 元素**。

## 8. licenses

```xml
<!-- 该元素描述了项目所有License列表。 应该只列出该项目的license列表，不要列出依赖项目的 license列表。
     如果列出多个license，用户可以选择它们中的一个而不是接受所有license。 -->
<licenses>
    <!-- 描述了项目的license，用于生成项目的web站点的license页面，其他一些报表和validation也会用到该元素。 -->
    <license>
        <!-- license用于法律上的名称 -->
        <name>Apache 2</name>
        <!-- 官方的license正文页面的URL -->
        <url>http://www.baidu.com/banseon/LICENSE-2.0.txt</url>
        <!-- 项目分发的主要方式： repo，可以从Maven库下载 manual， 用户必须手动下载和安装依赖 -->
        <distribution>repo</distribution>
        <!-- 关于license的补充信息 -->
        <comments>A business-friendly OSS license</comments>
    </license>
</licenses>
```

## 9. scm（源码管理）

```xml
<!-- SCM(Source Control Management)标签允许你配置你的代码库，供Maven web站点和其它插件使用。 -->
<scm>
    <!-- SCM的URL,该URL描述了版本库和如何连接到版本库。欲知详情，请看SCMs提供的URL格式和列表。该连接只读。 -->
    <connection>scm:svn:http://svn.baidu.com/banseon/maven/banseon/banseon-maven2-trunk(dao-trunk)</connection>
    <!-- 给开发者使用的，类似connection元素。即该连接不仅仅只读 -->
    <developerConnection>scm:svn:http://svn.baidu.com/banseon/maven/banseon/dao-trunk</developerConnection>
    <!-- 当前代码的标签，在开发阶段默认为HEAD -->
    <tag></tag>
    <!-- 指向项目的可浏览SCM库（例如ViewVC或者Fisheye）的URL。 -->
    <url>http://svn.baidu.com/banseon</url>
</scm>
```

`connection` 与 `developerConnection` 使用 `scm:<provider>:<provider-specific>` 格式，常见 provider：`git`、`svn`、`cvs`、`hg`。Git 示例：

```xml
<scm>
    <connection>scm:git:https://github.com/example/demo.git</connection>
    <developerConnection>scm:git:git@github.com:example/demo.git</developerConnection>
    <tag>HEAD</tag>
    <url>https://github.com/example/demo</url>
</scm>
```

## 10. organization（组织）

```xml
<!-- 描述项目所属组织的各种属性。Maven产生的文档用 -->
<organization>
    <!-- 组织的全名 -->
    <name>demo</name>
    <!-- 组织主页的URL -->
    <url>http://www.baidu.com/banseon</url>
</organization>
```

## 11. build（构建项目需要的信息）

`<build>` 是 pom.xml 中最复杂的元素，下面分小节说明。

### 11.1 目录配置

```xml
<build>
    <!-- 该元素设置了项目源码目录，当构建项目的时候，构建系统会编译目录里的源码。该路径是相对
         于pom.xml的相对路径。 -->
    <sourceDirectory></sourceDirectory>

    <!-- 该元素设置了项目脚本源码目录，该目录和源码目录不同：绝大多数情况下，该目录下的内容会
         被拷贝到输出目录(因为脚本是被解释的，而不是被编译的)。 -->
    <scriptSourceDirectory></scriptSourceDirectory>

    <!-- 该元素设置了项目单元测试使用的源码目录，当测试项目的时候，构建系统会编译目录里的源码。
         该路径是相对于pom.xml的相对路径。 -->
    <testSourceDirectory></testSourceDirectory>

    <!-- 被编译过的应用程序class文件存放的目录。 -->
    <outputDirectory></outputDirectory>

    <!-- 被编译过的测试class文件存放的目录。 -->
    <testOutputDirectory></testOutputDirectory>

    <!-- 构建产生的所有文件存放的目录 -->
    <directory></directory>

    <!-- 产生的构件的文件名，默认值是${artifactId}-${version}。 -->
    <finalName></finalName>

    <!-- 当filtering开关打开时，使用到的过滤器属性文件列表 -->
    <filters></filters>

    <!-- 当项目没有规定目标（Maven2 叫做阶段）时的默认值 -->
    <defaultGoal></defaultGoal>
</build>
```

对应默认约定值（不改就不需要写）：

| 元素 | 默认值 |
| --- | --- |
| `sourceDirectory` | `src/main/java` |
| `scriptSourceDirectory` | `src/main/scripts` |
| `testSourceDirectory` | `src/test/java` |
| `outputDirectory` | `${project.build.directory}/classes`（即 `target/classes`） |
| `testOutputDirectory` | `${project.build.directory}/test-classes` |
| `directory` | `${project.basedir}/target` |
| `finalName` | `${artifactId}-${version}` |

「约定优于配置」下的目录全景（不改默认时完全不用写这些元素）：

```text
my-app/
├── pom.xml                       ← 唯一配置文件
├── src/
│   ├── main/
│   │   ├── java/                 sourceDirectory      → 编译
│   │   ├── resources/            resources            → 拷贝（可 filtering）
│   │   └── scripts/              scriptSourceDirectory→ 拷贝不编译
│   └── test/
│       ├── java/                 testSourceDirectory  → 编译
│       └── resources/            testResources        → 拷贝
└── target/                       directory（构建输出根）
    ├── classes/                  outputDirectory      ← main 的 class + 资源
    ├── test-classes/             testOutputDirectory  ← test 的 class + 资源
    ├── generated-sources/        注解处理器/代码生成产物
    ├── maven-archiver/
    └── my-app-1.0-SNAPSHOT.jar   ← finalName + packaging 决定
```

图解说明：

- 左边 `src/` 是**输入**（源码 + 资源），右边 `target/` 是**输出**；`<build>` 里的目录元素就是在改这两侧的路径。
- `resources` 只是「拷贝」，不做编译；`filtering=true` 时拷贝途中还会把 `${}`/`@@` 占位符替换成属性值。
- `outputDirectory` 里的内容就是最终打进 jar 的内容——**资源没进包，99% 是 resources 配置写错或被 includes/excludes 排除了**。
- `target/` 可以整个删掉重跑（`mvn clean` 就是干这个），所以它必须在版本控制之外。


### 11.2 extensions（构建扩展）

```xml
<!-- 使用来自该项目的一系列构建扩展 -->
<extensions>
    <!-- 描述使用到的构建扩展。 -->
    <extension>
        <!-- 构建扩展的groupId -->
        <groupId></groupId>
        <!-- 构建扩展的artifactId -->
        <artifactId></artifactId>
        <!-- 构建扩展的版本 -->
        <version></version>
    </extension>
</extensions>
```

典型用途：引入 wagon（部署到特殊协议）、`maven-archetype` 的打包类型扩展等。

### 11.3 resources（主资源）

```xml
<!-- 这个元素描述了项目相关的所有资源路径列表，例如和项目相关的属性文件，这些资源被包含在
     最终的打包文件里。 -->
<resources>
    <!-- 这个元素描述了项目相关或测试相关的所有资源路径 -->
    <resource>
        <!-- 描述了资源的目标路径。该路径相对target/classes目录（例如${project.build.outputDirectory}）。 -->
        <targetPath></targetPath>
        <!-- 是否使用参数值代替参数名。参数值取自properties元素或者文件里配置的属性，文件在filters元素
             里列出。 -->
        <filtering></filtering>
        <!-- 描述存放资源的目录，该路径相对POM路径 -->
        <directory></directory>
        <!-- 包含的模式列表，例如**/*.xml. -->
        <includes>
            <include></include>
        </includes>
        <!-- 排除的模式列表，例如**/*.xml -->
        <excludes>
            <exclude></exclude>
        </excludes>
    </resource>
</resources>
```

原笔记提示：举个例子，如果你想资源在特定的包里（`org.apache.maven.messages`），你就必须该元素设置为 `org/apache/maven/messages`。然而，如果你只是想把资源放到源码目录结构里，就不需要该配置。

实用示例（多资源目录 + 过滤 + 排除）：

```xml
<resources>
    <!-- 默认资源目录，开启 filtering 以便替换 ${} 占位符 -->
    <resource>
        <directory>src/main/resources</directory>
        <filtering>true</filtering>
        <excludes>
            <exclude>**/*.raw</exclude>
        </excludes>
    </resource>
    <!-- 额外资源目录，不开启 filtering -->
    <resource>
        <directory>src/main/resources-static</directory>
        <filtering>false</filtering>
        <includes>
            <include>**/*.xml</include>
        </includes>
    </resource>
</resources>
```

**注意**：开启 `filtering` 后，资源文件里的 `${...}` 会被替换成 Maven 属性值；如果文件里本来就有 `${}`（如 Spring 的占位符），需要用 `@@` 或 `resource.delimiter` 规避，**具体配置方式以具体插件版本为准**。

### 11.4 testResources（测试资源）

```xml
<!-- 这个元素描述了单元测试相关的所有资源路径，例如和单元测试相关的属性文件。 -->
<testResources>
    <!-- 这个元素描述了测试相关的所有资源路径，参见build/resources/resource元素的说明 -->
    <testResource>
        <!-- 描述了测试相关的资源的目标路径。该路径相对target/classes目录（例如${project.build.outputDirectory}）。 -->
        <targetPath></targetPath>
        <!-- 是否使用参数值代替参数名。参数值取自properties元素或者文件里配置的属性，文件在filters元素
             里列出。 -->
        <filtering></filtering>
        <!-- 描述存放测试相关的资源的目录，该路径相对POM路径 -->
        <directory></directory>
        <!-- 包含的模式列表，例如**/*.xml. -->
        <includes>
            <include></include>
        </includes>
        <!-- 排除的模式列表，例如**/*.xml -->
        <excludes>
            <exclude></exclude>
        </excludes>
    </testResource>
</testResources>
```

默认目录为 `src/test/resources`。

### 11.5 plugins（插件）

```xml
<build>
    <!-- 该项目使用的插件列表 。 -->
    <plugins>
        <!-- plugin元素包含描述插件所需要的信息。 -->
        <plugin>
            <!-- 插件在仓库里的group ID -->
            <groupId></groupId>
            <!-- 插件在仓库里的artifact ID -->
            <artifactId></artifactId>
            <!-- 被使用的插件的版本（或版本范围） -->
            <version></version>

            <!-- 是否从该插件下载Maven扩展（例如打包和类型处理器），由于性能原因，只有在真需要下载时，该
                 元素才被设置成enabled。 -->
            <extensions>true/false</extensions>

            <!-- 在构建生命周期中执行一组目标的配置。每个目标可能有不同的配置。 -->
            <executions>
                <!-- execution元素包含了插件执行需要的信息 -->
                <execution>
                    <!-- 执行目标的标识符，用于标识构建过程中的目标，或者匹配继承过程中需要合并的执行目标 -->
                    <id></id>
                    <!-- 绑定了目标的构建生命周期阶段，如果省略，目标会被绑定到源数据里配置的默认阶段 -->
                    <phase></phase>
                    <!-- 配置的执行目标 -->
                    <goals>
                        <goal></goal>
                    </goals>
                    <!-- 配置是否被传播到子POM -->
                    <inherited>true/false</inherited>
                    <!-- 作为DOM对象的配置 -->
                    <configuration></configuration>
                </execution>
            </executions>

            <!-- 项目引入插件所需要的额外依赖 -->
            <dependencies>
                <!-- 参见dependencies/dependency元素 -->
                <dependency></dependency>
            </dependencies>

            <!-- 任何配置是否被传播到子项目 -->
            <inherited>true/false</inherited>

            <!-- 作为DOM对象的配置 -->
            <configuration></configuration>
        </plugin>
    </plugins>
</build>
```

要点：

- **`groupId` 可省略**：官方插件（`org.apache.maven.plugins`）是默认值，第三方插件必须写。
- **`version` 强烈建议写死**：Maven 3 会给出警告（"Some problems were encountered while building the effective model"），因为不写版本会导致构建结果不可复现。
- `<configuration>` 写在 `<plugin>` 下对**该插件所有 execution 生效**；写在 `<execution>` 下只对**这次执行生效**，后者优先级更高。
- `<executions>` 可以把某个 goal 绑定到指定 phase，实现"自定义构建步骤"。

实用示例（编译插件指定 JDK 版本 + 打包时跳过测试）：

```xml
<plugins>
    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.13.0</version>
        <configuration>
            <release>17</release>
            <encoding>UTF-8</encoding>
        </configuration>
    </plugin>

    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
        <configuration>
            <skipTests>false</skipTests>
            <argLine>-Xmx512m</argLine>
        </configuration>
        <executions>
            <!-- 额外在 integration-test 阶段跑一遍 IT 测试 -->
            <execution>
                <id>run-it</id>
                <phase>integration-test</phase>
                <goals>
                    <goal>test</goal>
                </goals>
                <configuration>
                    <includes>
                        <include>**/*IT.java</include>
                    </includes>
                </configuration>
            </execution>
        </executions>
    </plugin>
</plugins>
```

### 11.6 pluginManagement（插件管理）

```xml
<!-- 子项目可以引用的默认插件信息。该插件配置项直到被引用时才会被解析或绑定到生命周期。给定插件的任何本
     地配置都会覆盖这里的配置 -->
<build>
    <pluginManagement>
        <!-- 使用的插件列表 。 -->
        <plugins>
            <!-- plugin元素包含描述插件所需要的信息。 -->
            <plugin>
                <!-- 插件在仓库里的group ID -->
                <groupId></groupId>
                <!-- 插件在仓库里的artifact ID -->
                <artifactId></artifactId>
                <!-- 被使用的插件的版本（或版本范围） -->
                <version></version>
                <!-- 是否从该插件下载Maven扩展（例如打包和类型处理器），由于性能原因，只有在真需要下载时，该
                     元素才被设置成enabled。 -->
                <extensions>true/false</extensions>
                <executions>
                    <execution>
                        <id></id>
                        <phase></phase>
                        <goals>
                            <goal></goal>
                        </goals>
                        <inherited>true/false</inherited>
                        <configuration></configuration>
                    </execution>
                </executions>
                <dependencies>
                    <dependency></dependency>
                </dependencies>
                <inherited>true/false</inherited>
                <configuration></configuration>
            </plugin>
        </plugins>
    </pluginManagement>
</build>
```

**`pluginManagement` 与 `plugins` 的核心区别**：

| | 是否实际生效 | 作用 |
| --- | --- | --- |
| `<plugins>` | 是，立即生效 | 声明本项目要执行的插件 |
| `<pluginManagement>` | **否**，仅作模板 | 集中声明插件的版本与默认配置，子模块引用同名插件时自动套用 |

典型用法：父 POM 的 `pluginManagement` 里统一锁定所有插件版本，子模块的 `<plugins>` 里只写 `artifactId` 即可继承版本与配置。

插件到底什么时候跑——生命周期（phase）与插件目标（goal）的绑定关系：

```mermaid
flowchart LR
    subgraph C["clean 生命周期"]
        C1[pre-clean] --> C2[clean] --> C3[post-clean]
    end
    subgraph D["default 生命周期（节选）"]
        D1[validate] --> D2[compile]
        D2 --> D3[test-compile]
        D3 --> D4[test]
        D4 --> D5[package]
        D5 --> D6[verify]
        D6 --> D7[install]
        D7 --> D8[deploy]
    end
    subgraph S["site 生命周期"]
        S1[pre-site] --> S2[site] --> S3[post-site] --> S4[site-deploy]
    end
    C2 -.->|maven-clean-plugin:clean| X[删除 target]
    D2 -.->|maven-compiler-plugin:compile| Y[src/main/java → target/classes]
    D4 -.->|maven-surefire-plugin:test| Z[跑单元测试]
    D5 -.->|按 packaging 绑定<br/>jar / war / pom| W[产出构件]
    D7 -.->|maven-install-plugin:install| V[装进本地仓库]
    D8 -.->|maven-deploy-plugin:deploy| U[推到 distributionManagement]
```

图解说明：

- **phase 是「时间点」，goal 是「动作」**；`<execution>` 的作用就是把某个 goal 钉到某个 phase 上。
- 执行 `mvn package` 会**按顺序跑完它之前的所有 phase**（validate → compile → test → package），这就是「只写一个命令却干了一堆事」的原因。
- 默认绑定由 `packaging` 决定（jar 绑 jar 插件，war 绑 war 插件），`pluginManagement` 改不了绑定的 phase，只能改版本与配置。
- 三个生命周期彼此独立：`mvn clean package` 是先跑完 clean 生命周期，再从 default 的 validate 跑到 package。



## 12. modules（多模块）

```xml
<!-- 模块（有时称作子项目） 被构建成项目的一部分。列出的每个模块元素是指向该模块的目录的
     相对路径 -->
<modules>
    <!--子项目相对路径 -->
    <module>module-api</module>
    <module>module-service</module>
    <module>module-web</module>
</modules>
```

- 聚合工程（Aggregator）通常把 `packaging` 设为 `pom`。
- 模块路径是**相对父 POM 的目录路径**，可以嵌套（如 `module-a/sub-b`）。
- 模块之间可以相互依赖，Maven 会按依赖关系自动排序构建顺序（**reactor 排序**）。
- 常用命令：`mvn -pl module-a -am clean install`（只构建某模块及其依赖模块）。

## 13. repositories 与 pluginRepositories

### 13.1 repositories（依赖仓库）

```xml
<!-- 发现依赖和扩展的远程仓库列表。 -->
<repositories>
    <!-- 包含需要连接到远程仓库的信息 -->
    <repository>
        <!-- 远程仓库唯一标识符。可以用来匹配在settings.xml文件里配置的远程仓库 -->
        <id>banseon-repository-proxy</id>
        <!-- 远程仓库名称 -->
        <name>banseon-repository-proxy</name>
        <!-- 远程仓库URL，按protocol://hostname/path形式 -->
        <url>http://192.168.1.169:9999/repository/</url>
        <!-- 用于定位和排序构件的仓库布局类型-可以是default（默认）或者legacy（遗留）。Maven 2为其仓库提供了一个默认
             的布局；然而，Maven 1.x有一种不同的布局。我们可以使用该元素指定布局是default（默认）还是legacy（遗留）。 -->
        <layout>default</layout>

        <!-- 如何处理远程仓库里发布版本的下载 -->
        <releases>
            <!-- true或者false表示该仓库是否为下载某种类型构件（发布版，快照版）开启。 -->
            <enabled></enabled>
            <!-- 该元素指定更新发生的频率。Maven会比较本地POM和远程POM的时间戳。这里的选项是：always（一直），
                 daily（默认，每日），interval：X（这里X是以分钟为单位的时间间隔），或者never（从不）。 -->
            <updatePolicy></updatePolicy>
            <!-- 当Maven验证构件校验文件失败时该怎么做：ignore（忽略），fail（失败），或者warn（警告）。 -->
            <checksumPolicy></checksumPolicy>
        </releases>

        <!-- 如何处理远程仓库里快照版本的下载。有了releases和snapshots这两组配置，POM就可以在每个单独的仓库中，
             为每种类型的构件采取不同的策略。例如，可能有人会决定只为开发目的开启对快照版本下载的支持。参见
             repositories/repository/releases元素 -->
        <snapshots>
            <enabled></enabled>
            <updatePolicy></updatePolicy>
            <checksumPolicy></checksumPolicy>
        </snapshots>
    </repository>
</repositories>
```

### 13.2 pluginRepositories（插件仓库）

```xml
<!-- 发现插件的远程仓库列表，这些插件用于构建和报表 -->
<pluginRepositories>
    <!-- 包含需要连接到远程插件仓库的信息.参见repositories/repository元素 -->
    <pluginRepository>
        <releases>
            <enabled></enabled>
            <updatePolicy></updatePolicy>
            <checksumPolicy></checksumPolicy>
        </releases>
        <snapshots>
            <enabled></enabled>
            <updatePolicy></updatePolicy>
            <checksumPolicy></checksumPolicy>
        </snapshots>
        <id></id>
        <name></name>
        <url></url>
        <layout></layout>
    </pluginRepository>
</pluginRepositories>
```

`pluginRepository` 与 `repository` 结构完全一致，只是解析的是**插件**而非依赖。

**实践建议**：仓库配置优先写在 `settings.xml` 的 `<mirrors>` / `<profiles>` 里，而不是每个 pom.xml 重复写；写进 pom.xml 会让所有下游项目都继承这个仓库地址，容易造成"依赖投毒"路径扩散。

## 14. dependencies（依赖）

```xml
<!-- 该元素描述了项目相关的所有依赖。 这些依赖组成了项目构建过程中的一个个环节。它们自动从项目定义的
     仓库中下载。要获取更多信息，请看项目依赖机制。 -->
<dependencies>
    <!-- 参见dependencies/dependency元素 -->
    <dependency>
        <!-- 依赖的group ID -->
        <groupId>org.apache.maven</groupId>
        <!-- 依赖的artifact ID -->
        <artifactId>maven-artifact</artifactId>
        <!-- 依赖的版本号。 在Maven 2里, 也可以配置成版本号的范围。 -->
        <version>3.8.1</version>

        <!-- 依赖类型，默认类型是jar。它通常表示依赖的文件的扩展名，但也有例外。一个类型可以被映射成另外一个扩展
             名或分类器。类型经常和使用的打包方式对应，尽管这也有例外。一些类型的例子：jar，war，ejb-client和test-jar。
             如果设置extensions为 true，就可以在plugin里定义新的类型。所以前面的类型的例子不完整。 -->
        <type>jar</type>

        <!-- 依赖的分类器。分类器可以区分属于同一个POM，但不同构建方式的构件。分类器名被附加到文件名的版本号后面。例如，
             如果你想要构建两个单独的构件成JAR，一个使用Java 1.4编译器，另一个使用Java 6编译器，你就可以使用分类器来生
             成两个单独的JAR构件。 -->
        <classifier></classifier>

        <!-- 依赖范围。在项目发布过程中，帮助决定哪些构件被包括进来。欲知详情请参考依赖机制。
             - compile ：默认范围，用于编译
             - provided：类似于编译，但支持你期待jdk或者容器提供，类似于classpath
             - runtime: 在执行时需要使用
             - test: 用于test任务时使用
             - system: 需要外在提供相应的元素。通过systemPath来取得
             - systemPath: 仅用于范围为system。提供相应的路径
             - optional: 当项目自身被依赖时，标注依赖是否传递。用于连续依赖时使用 -->
        <scope>test</scope>

        <!-- 仅供system范围使用。注意，不鼓励使用这个元素，并且在新的版本中该元素可能被覆盖掉。该元素为依赖规定了文件
             系统上的路径。需要绝对路径而不是相对路径。推荐使用属性匹配绝对路径，例如${java.home}。 -->
        <systemPath></systemPath>

        <!-- 当计算传递依赖时， 从依赖构件列表里，列出被排除的依赖构件集。即告诉maven你只依赖指定的项目，不依赖项目的
             依赖。此元素主要用于解决版本冲突问题 -->
        <exclusions>
            <exclusion>
                <artifactId>spring-core</artifactId>
                <groupId>org.springframework</groupId>
            </exclusion>
        </exclusions>

        <!-- 可选依赖，如果你在项目B中把C依赖声明为可选，你就需要在依赖于B的项目（例如项目A）中显式的引用对C的依赖。
             可选依赖阻断依赖的传递性。 -->
        <optional>true</optional>
    </dependency>
</dependencies>
```

要点：

- **GAV 是必须的**（`groupId`/`artifactId`/`version`），其他都可省略。
- `type` 决定解析的扩展名与生命周期映射，常见 `jar`、`war`、`pom`、`test-jar`、`maven-plugin`。
- `classifier` 常见取值：`sources`、`javadoc`、`tests`、`linux-x86_64` 等。
- `<exclusions>` 里只需写 `groupId` + `artifactId`，**不能写 version**。
- `<optional>true</optional>` 阻断传递：下游若需要，必须自己显式声明。

依赖解析与版本仲裁的全过程：

```mermaid
flowchart TD
    A[读 pom.xml 的 dependencies] --> B[合并 parent 与 dependencyManagement<br/>补全 version / scope / exclusions]
    B --> C[递归展开传递依赖<br/>BFS 逐层收集]
    C --> C1{某依赖 optional=true?}
    C1 -->|是| C2[丢弃，不向下传递]
    C1 -->|否| C3{在 exclusions 里?}
    C3 -->|是| C2
    C3 -->|否| D[加入依赖图]
    C2 --> E[遍历下一层]
    D --> E
    E --> F{同一个 groupId:artifactId 出现多个版本?}
    F -->|否| G[直接采用]
    F -->|是| H[仲裁：路径最近者胜]
    H --> H1{两条路径一样近?}
    H1 -->|是| H2[声明顺序靠前者胜]
    H1 -->|否| H3[取最近那一层的版本]
    H2 --> I[最终 classpath]
    H3 --> I
    G --> I
    I --> J[按 scope 过滤：test 只在测试期可见<br/>provided 不打包]
```

图解说明：

- 仲裁规则只有两条：**最短路径优先**；路径一样长时**声明顺序优先**（先声明的赢）。它不看版本号大小，所以「高版本一定赢」是错的。
- `dependencyManagement` 是**强制**生效的：只要在里面声明了版本，它会直接压过传递依赖带进来的版本，这是统一版本最稳的手段。
- `optional` 和 `exclusions` 是两个方向的「断链」：前者是「我不给你」，后者是「我不要它的」。
- 排查冲突的标准动作是 `mvn dependency:tree -Dverbose`，它会把被仲裁掉的版本也打印出来（标注为 omitted for conflict）。

排除冲突的实用示例：

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>heavy-lib</artifactId>
    <version>2.1.0</version>
    <exclusions>
        <!-- 排除它带进来的旧版 commons-logging，统一用自己的版本 -->
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

## 15. dependencyManagement（依赖管理）

```xml
<!-- 继承自该项目的所有子项目的默认依赖信息。这部分的依赖信息不会被立即解析,而是当子项目声明一个依赖
     （必须描述group ID和artifact ID信息），如果group ID和artifact ID以外的一些信息没有描述，则通过
     group ID和artifact ID匹配到这里的依赖，并使用这里的依赖信息。 -->
<dependencyManagement>
    <dependencies>
        <!-- 参见dependencies/dependency元素 -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>5.3.30</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**`dependencyManagement` 与 `dependencies` 的区别**：

| | 是否引入依赖 | 作用 |
| --- | --- | --- |
| `<dependencies>` | 是 | 声明本项目实际使用的依赖 |
| `<dependencyManagement>` | **否** | 集中声明版本/范围/排除，子模块引用同名依赖时自动套用 |

典型用法（父 POM 统一版本）：

```xml
<!-- 父 POM -->
<properties>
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
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>${spring.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

```xml
<!-- 子模块：只需 groupId + artifactId，版本自动来自父 POM -->
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
    </dependency>
</dependencies>
```

## 16. profiles（构建 profile）

```xml
<!-- 在列的项目构建profile，如果被激活，会修改构建处理 -->
<profiles>
    <!-- 根据环境参数或命令行参数激活某个构建处理 -->
    <profile>
        <!-- 构建配置的唯一标识符。即用于命令行激活，也用于在继承时合并具有相同标识符的profile。 -->
        <id></id>

        <!-- 自动触发profile的条件逻辑。Activation是profile的开启钥匙。profile的力量来自于它能够
             在某些特定的环境中自动使用某些特定的值；这些环境通过activation元素指定。activation元
             素并不是激活profile的唯一方式。 -->
        <activation>
            <!-- profile默认是否激活的标志 -->
            <activeByDefault>true/false</activeByDefault>

            <!-- 当匹配的jdk被检测到，profile被激活。例如，1.4激活JDK1.4，1.4.0_2，而!1.4激活所有版本
                 不是以1.4开头的JDK。 -->
            <jdk>jdk版本，如:1.7</jdk>

            <!-- 当匹配的操作系统属性被检测到，profile被激活。os元素可以定义一些操作系统相关的属性。 -->
            <os>
                <!-- 激活profile的操作系统的名字 -->
                <name>Windows XP</name>
                <!-- 激活profile的操作系统所属家族(如 'windows') -->
                <family>Windows</family>
                <!-- 激活profile的操作系统体系结构 -->
                <arch>x86</arch>
                <!-- 激活profile的操作系统版本 -->
                <version>5.1.2600</version>
            </os>

            <!-- 如果Maven检测到某一个属性（其值可以在POM中通过${名称}引用），其拥有对应的名称和值，Profile
                 就会被激活。如果值字段是空的，那么存在属性名称字段就会激活profile，否则按区分大小写方式匹
                 配属性值字段 -->
            <property>
                <!-- 激活profile的属性的名称 -->
                <name>mavenVersion</name>
                <!-- 激活profile的属性的值 -->
                <value>2.0.3</value>
            </property>

            <!-- 提供一个文件名，通过检测该文件的存在或不存在来激活profile。missing检查文件是否存在，如果不存在则激活
                 profile。另一方面，exists则会检查文件是否存在，如果存在则激活profile。 -->
            <file>
                <!-- 如果指定的文件存在，则激活profile。 -->
                <exists>/usr/local/hudson/hudson-home/jobs/maven-guide-zh-to-production/workspace/</exists>
                <!-- 如果指定的文件不存在，则激活profile。 -->
                <missing>/usr/local/hudson/hudson-home/jobs/maven-guide-zh-to-production/workspace/</missing>
            </file>
        </activation>

        <!-- 构建项目所需要的信息。参见build元素 -->
        <build>
            <defaultGoal />
            <resources>
                <resource>
                    <targetPath></targetPath>
                    <filtering></filtering>
                    <directory></directory>
                    <includes><include></include></includes>
                    <excludes><exclude></exclude></excludes>
                </resource>
            </resources>
            <testResources>
                <testResource>
                    <targetPath></targetPath>
                    <filtering></filtering>
                    <directory></directory>
                    <includes><include></include></includes>
                    <excludes><exclude></exclude></excludes>
                </testResource>
            </testResources>
            <directory></directory>
            <finalName></finalName>
            <filters></filters>

            <!-- 参见build/pluginManagement/plugins/plugin元素 -->
            <pluginManagement>
                <plugins>
                    <plugin>
                        <groupId></groupId>
                        <artifactId></artifactId>
                        <version></version>
                        <extensions>true/false</extensions>
                        <executions>
                            <execution>
                                <id></id>
                                <phase></phase>
                                <goals><goal></goal></goals>
                                <inherited>true/false</inherited>
                                <configuration></configuration>
                            </execution>
                        </executions>
                        <dependencies>
                            <dependency></dependency>
                        </dependencies>
                        <inherited>true/false</inherited>
                        <configuration></configuration>
                    </plugin>
                </plugins>
            </pluginManagement>

            <plugins>
                <!-- 参见build/pluginManagement/plugins/plugin元素 -->
                <plugin>
                    <groupId></groupId>
                    <artifactId></artifactId>
                    <version></version>
                    <extensions>true/false</extensions>
                    <executions>
                        <execution>
                            <id></id>
                            <phase></phase>
                            <goals><goal></goal></goals>
                            <inherited>true/false</inherited>
                            <configuration></configuration>
                        </execution>
                    </executions>
                    <dependencies>
                        <dependency></dependency>
                    </dependencies>
                    <goals></goals>
                    <inherited>true/false</inherited>
                    <configuration></configuration>
                </plugin>
            </plugins>
        </build>

        <!-- 模块（有时称作子项目） 被构建成项目的一部分。列出的每个模块元素是指向该模块的目录的相对路径 -->
        <modules>
            <module></module>
        </modules>

        <!-- 发现依赖和扩展的远程仓库列表。 -->
        <repositories>
            <repository>
                <releases>
                    <enabled></enabled>
                    <updatePolicy></updatePolicy>
                    <checksumPolicy></checksumPolicy>
                </releases>
                <snapshots>
                    <enabled></enabled>
                    <updatePolicy></updatePolicy>
                    <checksumPolicy></checksumPolicy>
                </snapshots>
                <id></id>
                <name></name>
                <url></url>
                <layout></layout>
            </repository>
        </repositories>

        <!-- 发现插件的远程仓库列表，这些插件用于构建和报表 -->
        <pluginRepositories>
            <!-- 包含需要连接到远程插件仓库的信息.参见repositories/repository元素 -->
            <pluginRepository></pluginRepository>
        </pluginRepositories>

        <!-- 该元素描述了项目相关的所有依赖。 这些依赖组成了项目构建过程中的一个个环节。它们自动从项目定义的
             仓库中下载。 要获取更多信息，请看项目依赖机制。 -->
        <dependencies>
            <!-- 参见dependencies/dependency元素 -->
            <dependency></dependency>
        </dependencies>

        <!-- 不赞成使用. 现在Maven忽略该元素. -->
        <reports></reports>

        <!-- 该元素描述使用报表插件产生报表的规范。当用户执行“mvn site”，这些报表就会运行。
             在页面导航栏能看到所有报表的链接。 -->
        <reporting></reporting>

        <!-- 参见dependencyManagement元素 -->
        <dependencyManagement>
            <dependencies>
                <dependency></dependency>
            </dependencies>
        </dependencyManagement>

        <!-- 参见distributionManagement元素 -->
        <distributionManagement></distributionManagement>

        <!-- 参见properties元素 -->
        <properties />
    </profile>
</profiles>
```

### 16.1 激活 profile 的方式

```bash
# 1. 命令行显式激活（最常用，可同时激活多个）
mvn clean package -Pdev,swagger

# 2. 通过系统属性激活（对应 <activation><property>）
mvn clean package -Denv=prod

# 3. settings.xml 的 activeProfiles
```

注意：`<activation>` 里多个条件之间是 **AND** 关系。

```mermaid
flowchart TD
    A[开始构建] --> B{命令行有 -P xxx?}
    B -->|有| C[显式激活这些 profile<br/>覆盖 activeByDefault]
    B -->|没有| D{settings.xml 的 activeProfiles?}
    D -->|有| C
    D -->|没有| E[逐个检查每个 profile 的 activation]
    E --> F{jdk 条件满足?}
    F -->|是| G{os 条件满足?}
    F -->|否| H{property 条件满足?}
    G -->|是| I{file 条件满足?}
    G -->|否| H
    I -->|是| J[激活]
    I -->|否| H
    H -->|是| J
    H -->|否| K{有 activeByDefault 的 profile?}
    K -->|有| L[激活默认 profile]
    K -->|没有| M[不激活任何 profile]
    C --> N[把激活 profile 的配置<br/>合并进 effective-pom]
    J --> N
    L --> N
    M --> N
```

图解说明：

- **显式激活优先级最高**：只要用了 `-P`，所有 `activeByDefault` 的 profile 立刻失效，这是最经典的「我明明设了默认 dev 怎么变成别的了」。
- 自动激活的多个条件是 **AND**：写了 `<jdk>` 又写 `<os>`，必须同时满足；条件之间是「或」的话要拆成多个 profile。
- profile 里能放的东西几乎覆盖整个 POM（`build` / `dependencies` / `properties` / `repositories` / `distributionManagement`），所以它本质是「按环境重写 POM」。
- 验证到底激活了谁：`mvn help:active-profiles`；验证合并结果：`mvn help:effective-pom`。

### 16.2 实用示例：多环境打包

```xml
<profiles>
    <!-- 开发环境：默认激活 -->
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <env.name>dev</env.name>
            <db.url>jdbc:mysql://127.0.0.1:3306/demo</db.url>
        </properties>
    </profile>

    <!-- 生产环境：命令行动态激活 -->
    <profile>
        <id>prod</id>
        <properties>
            <env.name>prod</env.name>
            <db.url>jdbc:mysql://db.internal:3306/demo</db.url>
        </properties>
        <build>
            <finalName>${project.artifactId}-${project.version}-prod</finalName>
        </build>
    </profile>

    <!-- 只在 JDK 17 下激活 -->
    <profile>
        <id>jdk17</id>
        <activation>
            <jdk>17</jdk>
        </activation>
        <build>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <configuration>
                        <release>17</release>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    </profile>
</profiles>
```

配合资源过滤使用：

```xml
<!-- src/main/resources/application.properties -->
spring.profiles.active=@env.name@
spring.datasource.url=@db.url@
```

用 `@...@` 作为分隔符（Spring Boot 官方推荐，避免与 Spring 自己的 `${}` 冲突），然后 `mvn clean package -Pprod` 即可生成对应环境的配置。

## 17. reporting（报表）

```xml
<!-- 不赞成使用. 现在Maven忽略该元素. -->
<reports></reports>

<!-- 该元素包括使用报表插件产生报表的规范。当用户执行“mvn site”，这些报表就会运行。 在页面导航栏能看
     到所有报表的链接。参见reporting元素 -->
<reporting>
    <!-- true，则，网站不包括默认的报表。这包括“项目信息”菜单中的报表。 -->
    <excludeDefaults />

    <!-- 所有产生的报表存放到哪里。默认值是${project.build.directory}/site。 -->
    <outputDirectory />

    <!-- 使用的报表插件和他们的配置。 -->
    <plugins>
        <!-- plugin元素包含描述报表插件需要的信息 -->
        <plugin>
            <!-- 报表插件在仓库里的group ID -->
            <groupId></groupId>
            <!-- 报表插件在仓库里的artifact ID -->
            <artifactId></artifactId>
            <!-- 被使用的报表插件的版本（或版本范围） -->
            <version></version>
            <!-- 任何配置是否被传播到子项目 -->
            <inherited>true/false</inherited>
            <!-- 报表插件的配置 -->
            <configuration></configuration>

            <!-- 一组报表的多重规范，每个规范可能有不同的配置。一个规范（报表集）对应一个执行目标 。例如，
                 有1，2，3，4，5，6，7，8，9个报表。1，2，5构成A报表集，对应一个执行目标。2，5，8构成B报
                 表集，对应另一个执行目标 -->
            <reportSets>
                <!-- 表示报表的一个集合，以及产生该集合的配置 -->
                <reportSet>
                    <!-- 报表集合的唯一标识符，POM继承时用到 -->
                    <id></id>
                    <!-- 产生报表集合时，被使用的报表的配置 -->
                    <configuration></configuration>
                    <!-- 配置是否被继承到子POMs -->
                    <inherited>true/false</inherited>
                    <!-- 这个集合里使用到哪些报表 -->
                    <reports></reports>
                </reportSet>
            </reportSets>
        </plugin>
    </plugins>
</reporting>
```

生成站点：

```bash
mvn site            # 生成到 target/site
mvn site:deploy     # 部署（需配 distributionManagement/site）
```

## 18. distributionManagement（发布管理）

```xml
<!-- 项目分发信息，在执行mvn deploy后表示要发布的位置。有了这些信息就可以把网站部署到远程服务器或者
     把构件部署到远程仓库。 -->
<distributionManagement>
    <!-- 部署项目产生的构件到远程仓库需要的信息 -->
    <repository>
        <!-- 是分配给快照一个唯一的版本号（由时间戳和构建流水号）？还是每次都使用相同的版本号？参见
             repositories/repository元素 -->
        <uniqueVersion />
        <id>banseon-maven2</id>
        <name>banseon maven2</name>
        <url>file://${basedir}/target/deploy</url>
        <layout></layout>
    </repository>

    <!-- 构件的快照部署到哪里？如果没有配置该元素，默认部署到repository元素配置的仓库，参见
         distributionManagement/repository元素 -->
    <snapshotRepository>
        <uniqueVersion />
        <id>banseon-maven2</id>
        <name>Banseon-maven2 Snapshot Repository</name>
        <url>scp://svn.baidu.com/banseon:/usr/local/maven-snapshot</url>
        <layout></layout>
    </snapshotRepository>

    <!-- 部署项目的网站需要的信息 -->
    <site>
        <!-- 部署位置的唯一标识符，用来匹配站点和settings.xml文件里的配置 -->
        <id>banseon-site</id>
        <!-- 部署位置的名称 -->
        <name>business api website</name>
        <!-- 部署位置的URL，按protocol://hostname/path形式 -->
        <url>scp://svn.baidu.com/banseon:/var/www/localhost/banseon-web</url>
    </site>

    <!-- 项目下载页面的URL。如果没有该元素，用户应该参考主页。使用该元素的原因是：帮助定位
         那些不在仓库里的构件（由于license限制）。 -->
    <downloadUrl />

    <!-- 如果构件有了新的group ID和artifact ID（构件移到了新的位置），这里列出构件的重定位信息。 -->
    <relocation>
        <!-- 构件新的group ID -->
        <groupId></groupId>
        <!-- 构件新的artifact ID -->
        <artifactId></artifactId>
        <!-- 构件新的版本号 -->
        <version></version>
        <!-- 显示给用户的，关于移动的额外信息，例如原因。 -->
        <message></message>
    </relocation>

    <!-- 给出该构件在远程仓库的状态。不得在本地项目中设置该元素，因为这是工具自动更新的。有效的值
         有：none（默认），converted（仓库管理员从Maven 1 POM转换过来），partner（直接从伙伴Maven 2
         仓库同步过来），deployed（从Maven 2实例部署），verified（被核实时正确的和最终的）。 -->
    <status></status>
</distributionManagement>
```

### 18.1 与 settings.xml 的配合

`<repository>` / `<snapshotRepository>` / `<site>` 里的 `<id>` 必须与 `settings.xml` 中 `<servers>` 的 `<id>` 一致，认证信息才生效：

```xml
<!-- ~/.m2/settings.xml -->
<servers>
    <server>
        <id>banseon-maven2</id>
        <username>deployer</username>
        <password>${env.NEXUS_PASSWORD}</password>
    </server>
</servers>
```

**密码不要写进 pom.xml**（pom.xml 会进版本库）。推荐用环境变量或 Maven 的加密机制（`mvn --encrypt-password`，**具体用法以具体版本为准**）。

发布命令：

```bash
mvn clean deploy          # 发布 RELEASE
mvn clean deploy -Pprod   # 配合 profile 指定仓库
```

## 19. properties（属性）

```xml
<!-- 以值替代名称，Properties可以在整个POM中使用，也可以作为触发条件（见settings.xml配置文件里
     activation元素的说明）。格式是<name>value</name>。 -->
<properties>
    <name>value</name>
</properties>
```

自定义属性用 `${name}` 引用，可以消除重复并集中管理版本号：

```xml
<properties>
    <!-- 基础属性 -->
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    <maven.compiler.release>17</maven.compiler.release>

    <!-- 依赖版本集中管理 -->
    <spring.version>5.3.30</spring.version>
    <junit.version>5.10.2</junit.version>
</properties>
```

除自定义属性外，Maven 还内置大量只读属性（**具体可用属性以具体版本为准**）：

| 属性 | 含义 |
| --- | --- |
| `${project.groupId}` / `${pom.groupId}` | 项目 groupId |
| `${project.artifactId}` | 项目 artifactId |
| `${project.version}` | 项目版本 |
| `${project.basedir}` / `${basedir}` | pom.xml 所在目录 |
| `${project.build.directory}` | 构建输出根目录（默认 `target`） |
| `${project.build.outputDirectory}` | 主类输出目录（默认 `target/classes`） |
| `${project.build.finalName}` | 产物文件名 |
| `${project.build.sourceEncoding}` | 源码编码 |
| `${settings.localRepository}` | 本地仓库路径 |
| `${user.home}` | 用户主目录 |
| `${java.home}` | JDK 安装目录 |
| `${env.XXX}` | 环境变量 |

## 20. 完整综合示例

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <!-- 父 POM -->
    <parent>
        <groupId>com.example</groupId>
        <artifactId>demo-parent</artifactId>
        <version>1.0.0</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <!-- 坐标 -->
    <groupId>com.example</groupId>
    <artifactId>demo-service</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <!-- 元信息 -->
    <name>demo-service</name>
    <url>http://maven.apache.org</url>
    <description>A maven project to study maven.</description>
    <inceptionYear>2020</inceptionYear>

    <organization>
        <name>demo</name>
        <url>http://www.baidu.com/banseon</url>
    </organization>

    <licenses>
        <license>
            <name>Apache 2</name>
            <url>https://www.apache.org/licenses/LICENSE-2.0.txt</url>
            <distribution>repo</distribution>
            <comments>A business-friendly OSS license</comments>
        </license>
    </licenses>

    <scm>
        <connection>scm:git:https://github.com/example/demo.git</connection>
        <developerConnection>scm:git:git@github.com:example/demo.git</developerConnection>
        <tag>HEAD</tag>
        <url>https://github.com/example/demo</url>
    </scm>

    <issueManagement>
        <system>jira</system>
        <url>http://jira.baidu.com/banseon</url>
    </issueManagement>

    <mailingLists>
        <mailingList>
            <name>Demo</name>
            <post>banseon@126.com</post>
            <subscribe>banseon@126.com</subscribe>
            <unsubscribe>banseon@126.com</unsubscribe>
        </mailingList>
    </mailingLists>

    <developers>
        <developer>
            <id>HELLO WORLD</id>
            <name>banseon</name>
            <email>banseon@126.com</email>
            <roles>
                <role>Project Manager</role>
                <role>Architect</role>
            </roles>
            <organization>demo</organization>
            <organizationUrl>http://hi.baidu.com/xxx</organizationUrl>
            <timezone>-5</timezone>
        </developer>
    </developers>

    <!-- 属性 -->
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
        <maven.compiler.release>17</maven.compiler.release>
        <junit.version>5.10.2</junit.version>
    </properties>

    <!-- 依赖管理（只定义版本，不引入） -->
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework</groupId>
                <artifactId>spring-core</artifactId>
                <version>5.3.30</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- 实际依赖 -->
    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
        </dependency>

        <dependency>
            <groupId>org.apache.maven</groupId>
            <artifactId>maven-artifact</artifactId>
            <version>3.8.1</version>
            <type>jar</type>
            <scope>provided</scope>
            <exclusions>
                <exclusion>
                    <groupId>org.springframework</groupId>
                    <artifactId>spring-core</artifactId>
                </exclusion>
            </exclusions>
        </dependency>

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
            <optional>true</optional>
        </dependency>
    </dependencies>

    <!-- 构建 -->
    <build>
        <finalName>${project.artifactId}-${project.version}</finalName>

        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <filtering>true</filtering>
                <excludes>
                    <exclude>**/*.raw</exclude>
                </excludes>
            </resource>
        </resources>

        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.13.0</version>
                </plugin>
            </plugins>
        </pluginManagement>

        <plugins>
            <plugin>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <release>${maven.compiler.release}</release>
                    <encoding>${project.build.sourceEncoding}</encoding>
                </configuration>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
                <executions>
                    <execution>
                        <id>run-it</id>
                        <phase>integration-test</phase>
                        <goals>
                            <goal>test</goal>
                        </goals>
                        <configuration>
                            <includes>
                                <include>**/*IT.java</include>
                            </includes>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

    <!-- 环境 profile -->
    <profiles>
        <profile>
            <id>dev</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <env.name>dev</env.name>
            </properties>
        </profile>
        <profile>
            <id>prod</id>
            <activation>
                <property>
                    <name>env</name>
                    <value>prod</value>
                </property>
            </activation>
            <properties>
                <env.name>prod</env.name>
            </properties>
        </profile>
    </profiles>

    <!-- 发布 -->
    <distributionManagement>
        <repository>
            <id>banseon-maven2</id>
            <name>banseon maven2</name>
            <url>https://nexus.internal/repository/releases/</url>
        </repository>
        <snapshotRepository>
            <id>banseon-maven2</id>
            <name>Banseon-maven2 Snapshot Repository</name>
            <url>https://nexus.internal/repository/snapshots/</url>
        </snapshotRepository>
    </distributionManagement>
</project>
```

## 21. 常见问题与注意事项

1. **元素顺序不是随意的**：POM 的 XSD 定义了元素顺序，`<dependencies>` 必须在 `<build>` 之前、`<build>` 必须在 `<profiles>` 之前。顺序错了 IDE 会报错，Maven 可能直接拒绝解析。**写之前建议先看 XSD 或让 IDE 自动格式化。**

2. **版本号不写的后果**：依赖不写 `version` 会走依赖传递或 `dependencyManagement`；插件不写 `version` 在 Maven 3 会警告，且不同环境可能解析到不同版本，构建不可复现。

3. **`<dependencyManagement>` 不会引入依赖**：这是最常见的误解。它只是"版本声明模板"，子模块仍需在 `<dependencies>` 里写 `groupId` + `artifactId`。

4. **`<pluginManagement>` 同理**：不写进 `<plugins>` 就不会执行。

5. **`<optional>true</optional>` 阻断传递**：下游要自己声明，否则运行时 `ClassNotFoundException`。

6. **repository 配在 pom.xml 会扩散**：所有下游项目都会继承这个仓库地址。仓库/镜像优先配 `settings.xml`。

7. **密码不要进 pom.xml**：仓库密码写 `settings.xml` 的 `<servers>`，且用环境变量或加密。

8. **profile 激活条件是 AND 关系**；`-P` 显式激活会**覆盖** `activeByDefault`。

9. **`activeByDefault` 的坑**：一旦任何其他 profile 被显式激活，所有 `activeByDefault` 的 profile 都会失效。

10. **resource filtering 的 `${}` 冲突**：Spring 的 `${}` 占位符会被 Maven 过滤掉。改用 `@@` 分隔符或对特定目录关闭 `filtering`。

11. **`finalName` 不带扩展名**：它只决定文件名前缀，扩展名由 `packaging` 决定。

12. **多模块父 POM 的 `packaging` 必须是 `pom`**，否则 `mvn install` 会失败。

13. **XML 转义**：`<`、`>`、`&` 在文本内容里必须转义（`&lt;`、`&gt;`、`&amp;`），或用 `<![CDATA[ ... ]]>` 包裹。

14. **不同 Maven 版本对未知元素的容忍度不同**：不要依赖"写了不报错"，用 `mvn help:effective-pom` 查看最终生效的 POM。

## 22. POM 元素速查总表

常用标签关系脑图（按「谁管谁」分组）：

```mermaid
mindmap
  root((pom.xml 常用标签))
    坐标与继承
      modelVersion
      groupId / artifactId / version
      packaging / classifier
      parent
        relativePath
      modules
    版本与属性
      properties
      dependencyManagement
        dependency 版本模板
      pluginManagement
        plugin 版本模板
      BOM 导入 scope=import
    依赖
      dependencies
        dependency
          scope
          optional
          exclusions
          type / classifier
      repositories
      pluginRepositories
    构建
      build
        sourceDirectory / outputDirectory
        finalName
        resources / testResources
          filtering / includes / excludes
        extensions
        plugins
          execution
            id / phase / goals
            configuration
    环境与发布
      profiles
        activation
          activeByDefault / jdk / os / property / file
      distributionManagement
        repository / snapshotRepository / site
      reporting
    元信息
      name / url / description
      developers / contributors
      licenses / organization
      scm / issueManagement / ciManagement
```

图解说明：

- 脑图按**职责**分组而非按 XML 顺序：坐标、版本、依赖、构建、环境、元信息六块。
- 三条最容易记混的线：`dependencyManagement` → 版本模板；`pluginManagement` → 插件模板；`properties` → 值替换。
- `execution` 的 `id` 是合并的唯一键，`profile` 的 `id` 同理，写不同 id 等于新增一条而不是覆盖。
- `distributionManagement` 只是「发布到哪」，真正上传的动作仍由 `deploy` 阶段绑定插件完成，且 `id` 要和 `settings.xml` 的 `<servers>` 对上。

按"从外到内"的层级列出 POM 4.0.0 的主要元素（**完整清单以官方 XSD 为准**）：

| 层级路径 | 说明 |
| --- | --- |
| `project` | 根元素 |
| `project/modelVersion` | POM 模型版本，固定 `4.0.0` |
| `project/parent` | 父 POM 坐标与 `relativePath` |
| `project/groupId` `artifactId` `version` `packaging` | 项目坐标与类型 |
| `project/name` `url` `description` `inceptionYear` | 项目元信息（文档用） |
| `project/organization` | 所属组织（`name` / `url`） |
| `project/licenses/license` | 许可证（`name` / `url` / `distribution` / `comments`） |
| `project/developers/developer` | 开发者（`id` / `name` / `email` / `url` / `roles` / `organization` / `organizationUrl` / `properties` / `timezone`） |
| `project/contributors/contributor` | 贡献者（结构同 developer，无 `id`） |
| `project/mailingLists/mailingList` | 邮件列表（`name` / `post` / `subscribe` / `unsubscribe` / `archive`） |
| `project/issueManagement` | 问题管理系统（`system` / `url`） |
| `project/ciManagement` | 持续集成（`system` / `url` / `notifiers/notifier`） |
| `project/scm` | 源码管理（`connection` / `developerConnection` / `tag` / `url`） |
| `project/prerequisites/maven` | 构建所需的最低 Maven 版本 |
| `project/properties` | 自定义属性 |
| `project/dependencyManagement/dependencies/dependency` | 依赖版本模板（不引入依赖） |
| `project/dependencies/dependency` | 实际依赖 |
| `project/repositories/repository` | 依赖仓库（`id` / `name` / `url` / `layout` / `releases` / `snapshots`） |
| `project/pluginRepositories/pluginRepository` | 插件仓库（结构同上） |
| `project/build` | 构建配置 |
| `project/build/sourceDirectory` | 主源码目录 |
| `project/build/scriptSourceDirectory` | 脚本源码目录 |
| `project/build/testSourceDirectory` | 测试源码目录 |
| `project/build/outputDirectory` | 主类输出目录 |
| `project/build/testOutputDirectory` | 测试类输出目录 |
| `project/build/directory` | 构建输出根目录 |
| `project/build/finalName` | 产物文件名（不含扩展名） |
| `project/build/filters/filter` | 过滤属性文件 |
| `project/build/defaultGoal` | 未指定目标时的默认目标 |
| `project/build/resources/resource` | 主资源（`targetPath` / `filtering` / `directory` / `includes` / `excludes`） |
| `project/build/testResources/testResource` | 测试资源（结构同上） |
| `project/build/extensions/extension` | 构建扩展（`groupId` / `artifactId` / `version`） |
| `project/build/pluginManagement/plugins/plugin` | 插件版本与配置模板 |
| `project/build/plugins/plugin` | 实际执行的插件（含 `executions/execution`、`dependencies`、`configuration`、`inherited`、`extensions`） |
| `project/modules/module` | 聚合的子模块路径 |
| `project/profiles/profile` | 构建 profile（含 `activation` / `build` / `modules` / `dependencies` / `repositories` / `dependencyManagement` / `distributionManagement` / `properties` / `reporting`） |
| `project/profiles/profile/activation` | 激活条件（`activeByDefault` / `jdk` / `os` / `property` / `file`） |
| `project/reporting` | 站点报表（`excludeDefaults` / `outputDirectory` / `plugins/plugin/reportSets/reportSet`） |
| `project/distributionManagement` | 发布管理（`repository` / `snapshotRepository` / `site` / `downloadUrl` / `relocation` / `status`） |

### 22.1 dependency 元素完整字段

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `groupId` | 是 | 依赖的组织标识 |
| `artifactId` | 是 | 依赖的构件标识 |
| `version` | 通常必填 | 版本；可由 `dependencyManagement` 或传递依赖提供 |
| `type` | 否 | 默认 `jar`，决定解析的扩展名与生命周期映射 |
| `classifier` | 否 | 区分同版本的不同产物，如 `sources`、`javadoc`、`tests` |
| `scope` | 否 | 默认 `compile`；取值 `compile`/`provided`/`runtime`/`test`/`system`/`import` |
| `systemPath` | system 专用 | 本地绝对路径，不推荐使用 |
| `exclusions/exclusion` | 否 | 排除传递依赖（只能写 `groupId` + `artifactId`） |
| `optional` | 否 | `true` 时阻断传递，下游须显式声明 |

### 22.2 plugin 元素完整字段

| 字段 | 说明 |
| --- | --- |
| `groupId` | 插件组织标识；官方插件（`org.apache.maven.plugins`）可省略 |
| `artifactId` | 插件构件标识 |
| `version` | 插件版本，**强烈建议写死** |
| `extensions` | `true` 表示引入该插件提供的打包类型/生命周期扩展 |
| `executions/execution` | 把 goal 绑定到 phase（`id` / `phase` / `goals` / `configuration` / `inherited`） |
| `dependencies` | 插件自身运行时需要的额外依赖 |
| `configuration` | 插件级配置，对所有 execution 生效 |
| `inherited` | 配置是否传播到子模块，默认 `true` |

## 23. 继承与合并规则

### 23.1 哪些会继承

| 元素 | 是否继承 | 说明 |
| --- | --- | --- |
| `groupId` / `version` | 是（可省略） | 子模块可只写 `artifactId` |
| `properties` | 是 | 父 POM 属性在子模块可用 |
| `dependencies` | 是 | 父 POM 的依赖会进入所有子模块 |
| `dependencyManagement` | 是 | 提供版本模板 |
| `build`（含 `pluginManagement`） | 是 | 插件版本与默认配置 |
| `repositories` / `pluginRepositories` | 是 | 仓库地址 |
| `distributionManagement` | 是 | 发布位置 |
| `profiles` | 是 | 父 POM 的 profile 会作用于子模块 |
| `artifactId` | 否 | 必须自己写 |
| `name` / `url` / `description` | 否（会被子模块覆盖） | 文档类信息 |
| `prerequisites` | 否 | 不继承 |
| `developers` / `contributors` / `mailingLists` / `licenses` | 否 | 项目元信息不继承 |

### 23.2 合并规则

当父 POM 与子 POM 都声明了同一个元素时：

1. **标量元素（`finalName`、`sourceDirectory` 等）**：子 POM 覆盖父 POM。
2. **列表元素（`dependencies`、`plugins`、`executions`）**：按**元素标识**合并，而不是简单覆盖。
   - `dependency` 以 `groupId:artifactId:type:classifier` 为标识；
   - `plugin` 以 `groupId:artifactId` 为标识；
   - `execution` 以 `id` 为标识（`id` 相同才会合并，不同时两者共存）。
3. **`dependencies` 会被追加**：父 POM 声明的依赖，子 POM 天然拥有；子 POM 再声明同名依赖会覆盖其版本与配置。
4. **`pluginManagement` 不参与合并进 `plugins`**：它只是模板，子 POM 必须在 `<plugins>` 里引用同名插件才会生效。
5. **profile 内的配置只在激活时参与合并**。

一个容易踩的点：**`execution` 的 `id` 决定合并行为**。如果父 POM 有一个 `id=default` 的 execution，子 POM 写了 `id=my-run`，结果是**两个 execution 都会执行**（一个继承、一个新增），而不是覆盖。

### 23.3 验证合并结果

```bash
# 查看最终生效的 POM（含继承、profile、属性替换后的结果）
mvn help:effective-pom

# 输出到文件便于比对
mvn help:effective-pom -Doutput=effective-pom.xml

# 查看生效的 settings（确认镜像、仓库、本地仓库）
mvn help:effective-settings

# 打印所有生效的属性
mvn help:evaluate -Dexpression=project.version -q -DforceStdout
```

这是排查"为什么我的配置没生效"的最直接手段——**永远以 `effective-pom` 为准，而不是看你手写的那份 pom.xml。**

## 24. 版本号与属性管理实践

### 24.1 版本号命名规范

Maven 版本号的一般格式是：

```text
主版本 . 次版本 . 增量版本 - 限定版本号
1      . 2      . 3        - SNAPSHOT
```

| 段 | 含义 | 变化时机 |
| --- | --- | --- |
| 主版本（Major） | 不兼容的 API 变更 | 破坏性改造 |
| 次版本（Minor） | 向下兼容的功能新增 | 加功能 |
| 增量版本（Patch） | 向下兼容的问题修复 | 修 bug |
| 限定版本号 | 预发布标记 | `SNAPSHOT`、`alpha`、`beta`、`rc`、`release` |

Maven 对版本号大小比较有一套自己的规则（ComparableVersion），会按"数字段 > 限定符"的顺序解析，例如 `1.0-alpha-1 < 1.0-beta-1 < 1.0-rc1 < 1.0 < 1.0-sp1`。**具体排序规则较复杂，实际以 Maven 的 ComparableVersion 实现为准**，不要依赖自己手工比较。

### 24.2 版本集中管理的三种方式

**方式一：`properties` + 引用**（最简单）

```xml
<properties>
    <spring.version>5.3.30</spring.version>
    <jackson.version>2.17.0</jackson.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>${spring.version}</version>
    </dependency>
</dependencies>
```

**方式二：`dependencyManagement` 逐个声明**（适合多模块）

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>5.3.30</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>5.3.30</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**方式三：导入 BOM**（适合生态级统一）

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.fasterxml.jackson</groupId>
            <artifactId>jackson-bom</artifactId>
            <version>2.17.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

三种方式的取舍：

| 方式 | 优点 | 缺点 |
| --- | --- | --- |
| `properties` | 直观，同一库多模块改一处 | 需要每处都写 `${}` 引用 |
| `dependencyManagement` | 子模块完全不用写版本 | 父 POM 要逐个登记 |
| BOM 导入 | 一次引入整个生态的版本 | 引入额外 BOM 依赖，需注意其与自身版本的兼容 |

### 24.3 插件版本为什么必须写死

```xml
<!-- 不推荐：不写 version -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
</plugin>
```

不写版本时，Maven 会：

1. 先在 `pluginManagement` 里找；
2. 找不到就用**当前 Maven 版本内置的默认版本**（由 super POM 决定）；
3. Maven 3 会打印 `Some problems were encountered while building the effective model` 警告。

后果是**构建结果不可复现**：不同开发者、不同 CI 机器上的 Maven 版本不同，就可能用不同版本的插件，出现"我这里好的、你那里挂了"。正确做法是在父 POM 的 `pluginManagement` 里集中锁定所有插件版本。

### 24.4 版本范围（慎用）

Maven 支持用区间声明版本：

```xml
<version>[1.0,2.0)</version>   <!-- 大于等于 1.0，小于 2.0 -->
<version>[1.0]</version>       <!-- 精确 1.0 -->
<version>(,1.0]</version>      <!-- 小于等于 1.0 -->
```

语法：`(` / `[` 表示开/闭区间，`(,x)` 表示无上界，`(x,)` 表示无下界。

**强烈不建议在生产项目中使用版本范围**，原因：

- 每次构建都可能解析到不同版本，破坏可复现性；
- 解析结果不可预测，容易在不知情时引入破坏性变更；
- 会让 `mvn dependency:tree` 的结果随时间漂移。

版本范围主要用于插件或框架内部，**业务项目应固定版本或使用 BOM**。

## 25. 小结

- `pom.xml` 是 Maven 的唯一配置入口，核心是 **坐标（GAV）+ 依赖 + 构建 + 发布** 四块。
- **坐标**：`groupId`（仓库目录层级）、`artifactId`（构件名）、`version`（版本）、`packaging`（类型，影响默认生命周期）、`classifier`（区分同版本不同产物）。
- **继承与聚合**：`<parent>` 继承配置，`<modules>` 聚合构建，两者常写在同一个 `packaging=pom` 的父工程里。
- **依赖**：`<dependencies>` 声明实际依赖，`<dependencyManagement>` 集中声明版本；`scope` 控制 classpath 可见性，`exclusions` 解决冲突，`optional` 阻断传递。
- **构建**：`<build>` 下可配源码/输出目录、资源过滤、插件；`<plugins>` 立即生效，`<pluginManagement>` 只作模板。
- **仓库**：`<repositories>`（依赖）与 `<pluginRepositories>`（插件），各自可对 releases / snapshots 设定 `enabled`、`updatePolicy`、`checksumPolicy`。
- **profile**：`activation`（`activeByDefault` / `jdk` / `os` / `property` / `file`）实现环境差异化构建，命令行 `-P` 显式激活。
- **发布**：`<distributionManagement>` 配 `repository` / `snapshotRepository` / `site` / `downloadUrl` / `relocation` / `status`，`id` 需与 `settings.xml` 的 `<servers>` 对应。
- 排查配置问题先跑 **`mvn help:effective-pom`**（看最终生效配置）和 **`mvn dependency:tree`**（看依赖来源与冲突）。**元素可用性与默认行为以具体 Maven 版本为准。**

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
