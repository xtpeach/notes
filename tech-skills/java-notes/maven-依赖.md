---
title: Maven<依赖>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<依赖>

> 说明：本篇由 OneNote 骨架笔记整理扩写，保留原有全部要点（依赖特性、选择性依赖、排除依赖）。

## 一、背景：为什么需要依赖管理

在 Maven 出现之前，Java 项目引入第三方库的方式通常是「手工下载 jar 包，丢进 `lib` 目录，再手工配置 classpath」。这种方式有几个明显的问题：

- jar 包来源不统一，同一个库可能从不同网站下载到不同版本，团队成员之间难以对齐；
- 第三方库自身还会依赖别的库（传递依赖），手工补齐这条链条非常痛苦；
- 版本冲突难以排查：`ClassNotFoundException`、`NoSuchMethodError`、`NoClassDefFoundError` 往往到运行期才暴露；
- 仓库（repository）中的构件没有统一的坐标描述，无法被工具自动检索。

Maven 的依赖管理（dependency management）就是为解决这些问题而设计的：每个构件用一组**坐标**（coordinate）唯一标识，依赖关系写在 `pom.xml` 中，由 Maven 自动解析传递依赖、下载构件并构建 classpath，同时提供一套**依赖调解**（dependency mediation）规则来决定最终使用哪个版本。

## 二、依赖的基本声明

依赖声明写在 `<dependencies>` 元素下，每个依赖用一个 `<dependency>` 元素描述：

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>5.3.30</version>
        <type>jar</type>       <!-- 构件类型，默认 jar，可省略 -->
        <scope>compile</scope> <!-- 依赖范围，默认 compile，可省略 -->
        <optional>false</optional>
        <exclusions>
            <exclusion>
                <groupId>commons-logging</groupId>
                <artifactId>commons-logging</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
</dependencies>
```

其中 `groupId`（组织/项目组）、`artifactId`（构件名）、`version`（版本）三者合称 **GAV**，是 Maven 仓库中定位一个构件的最小坐标；`packaging` 常见为 `jar`，也可能是 `pom`、`war`、`bundle` 等。

### 依赖范围（scope）

`scope` 决定依赖在哪个阶段进入 classpath，以及是否参与传递：

| scope | 编译期 classpath | 测试期 classpath | 运行期 classpath | 是否可传递 | 典型用途 |
| --- | --- | --- | --- | --- | --- |
| compile（默认） | 是 | 是 | 是 | 是 | 业务核心依赖 |
| provided | 是 | 是 | 否 | 否 | 容器已提供的 API，如 `servlet-api`、`lombok` |
| runtime | 否 | 是 | 是 | 是 | 运行期才需要的实现，如 JDBC 驱动 |
| test | 否 | 是 | 否 | 否 | JUnit、Mock 等 |
| system | 是 | 是 | 否 | 否 | 本地磁盘 jar，需配合 `systemPath`，不推荐 |
| import | —— | —— | —— | —— | 只能出现在 `dependencyManagement` 中，用于导入 BOM |

`import` 是唯一「不引入实际依赖」的 scope，它的作用是把另一个 POM 中的 `dependencyManagement` 配置导入当前 POM，常见于 Spring Boot、Spring Cloud 等以 BOM（Bill of Materials）方式统一管理版本的场景。

### dependencyManagement 与 dependencies 的区别

初学者最容易混淆的两处配置：

- `<dependencies>`：声明的是**真正会被引入**的依赖，会进入 classpath，并可传递给下游。
- `<dependencyManagement>`：只声明**默认的版本、scope、exclusions**，本身不引入任何构件。只有当某个 `dependency`（直接声明的或上游传递过来的）出现时，Maven 才用这里配置去补全它缺失的版本信息。

它是「版本仲裁的集中控制点」，在父 POM 或 BOM 中统一声明版本，子模块只写 `groupId`/`artifactId`，即可避免到处写死版本号。

## 三、依赖特性：依赖调解（版本冲突仲裁）

### 3.1 依赖冲突从哪来

传递依赖会让依赖图变成一张**有向图**，而不是一棵树。同一份 `pom.xml` 里，不同的上游可能依赖同一个库的不同版本，Maven 必须挑选一个版本进入 classpath——这就是**依赖调解**（dependency mediation）。

Maven 的调解规则是业界熟知的两条（原文要点）：

**1. 路径最近者优先（nearest-wins）**

`c -> b -> a`，c 依赖 b，b 依赖 a。c 到 a 的路径长度是 2，而 c 到 b 的路径长度是 1，因此 **c 会优先用 b 的 jar 包**（准确地说是 c 直接声明的 b 优先于 b 传递进来的 a）。再抽象一点：如果同一个构件有多个引入路径，路径最短的那条路径上声明的版本胜出。

**2. 路径相同，配置最前者优先（first-declared-wins）**

`c -> b`、`c -> a`，c 依赖 b，c 也依赖 a，b 与 a 到 c 的路径长度都是 1。这时就要看 **b、a 在 c 中哪个先声明**，优先使用先声明的 jar 包——即 `pom.xml` 中 `<dependencies>` 列表里书写顺序靠前的那个胜出。

> 注：依赖调解的两条规则在 Maven 2.0.9 之后才稳定为今天的行为（此前的版本在同路径情况下可能出现不确定结果）。实际仲裁结果请以所用 Maven 版本的输出为准。

### 3.2 两条规则怎么配合

两条规则是「先比距离，距离相同再比声明顺序」。注意几个容易踩的细节：

- 「最近」是**深度优先**的层级概念，不是「是否直接依赖」。直接声明的依赖永远深度为 1，一定胜出。
- 一旦某个版本被选中，其它路径上引入的同 `groupId:artifactId` 版本会被**直接丢弃**，不会做版本兼容检查，也不会把两个版本都放进 classpath。
- 依赖调解只针对 `groupId` + `artifactId` 相同的构件；不同 `artifactId`（哪怕名字很像，例如 `commons-lang` 与 `commons-lang3`）不会互相替代，会同时存在于 classpath 中，这正是很多「看起来版本一样却还是冲突」问题的根源。

### 3.3 用 dependency:tree 验证仲裁结果

`maven-dependency-plugin` 提供了查看依赖树的手段：

```bash
# 输出完整依赖树
mvn dependency:tree

# 把结果写入文件，便于提交到代码评审
mvn dependency:tree -DoutputFile=deps.txt

# 只关心某个构件从哪条路径进来
mvn dependency:tree -Dincludes=org.springframework:spring-core

# 显示被调解掉（omitted）的冲突节点
mvn dependency:tree -Dverbose
```

典型输出形如：

```text
[INFO] com.xtpeach:webapp-demo:jar:1.0.1
[INFO] +- com.xtpeach:user-service:jar:1.0.1:compile
[INFO] |  \- com.xtpeach:user-core:jar:1.0.1:compile
[INFO] |     \- commons-logging:commons-logging:jar:1.1.1:compile
[INFO] \- org.springframework:spring-core:jar:5.3.30:compile
[INFO]    \- commons-logging:commons-logging:jar:1.2:compile
```

从输出可以看到 `commons-logging` 有两条引入路径，此时要看被 Maven 标记为 omitted 的那一支是被谁挤掉的。`-Dverbose` 在较新的 `maven-dependency-plugin`（3.x）中对输出格式做过调整，具体展示形式以实际版本为准。

## 四、选择性依赖：`<optional>`

有些依赖只在当前项目的某个功能里用到，并且不希望它传递给下游。这时可以用 `<optional>` 直接去除这种依赖传递的特性：

> 如果别的项目引用了设置了此依赖的项目，这个 `commons-logging` 不会被依赖到。例如在项目 A 中配置 `commons-logging` 的依赖并标记为 optional，如果项目 B 依赖项目 A，那么此时项目 B 中不会依赖 `commons-logging`。

```xml
<dependency>
    <groupId>commons-logging</groupId>
    <artifactId>commons-logging</artifactId>
    <version>1.1.1</version>
    <optional>true</optional>
</dependency>
```

要点：

- `optional` 的语义是「本项目需要，但不向使用方传递」。它**不是**「可选地下载」，该 jar 依然会被下载并进入本项目的 classpath。
- optional 依赖对直接下游（A → B）不传递；但如果 B 自己也声明了 `commons-logging`，则 B 会按自己声明的版本引入。
- 常用于「多实现/多方言」类库，例如某个中间件同时支持多种日志实现或多种序列化框架，通过 optional 让使用方自行选择。
- `optional` 与 scope 组合时容易产生误解：`provided` 本身就不传递，再加 optional 没有额外收益；`runtime` + optional 则表示「运行时需要，但不传给下游」。

## 五、排除依赖：`<exclusions>`

如果第三方的 jar 包没有用 `<optional>` 去除依赖的传递性，那么可以在当前项目中使用 `<exclusion>` 元素声明排除依赖：

> 例如，项目 A 中配置了 `spring-core` 的依赖，如果项目 B 需要引用项目 A，但是同时又不需要 `commons-logging` 的包，这个时候使用 `<exclusion>` 元素排除即可，这种用法可以立刻解决包版本冲突的问题。

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <version>5.3.30</version>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

要点：

- `<exclusions>` 写在具体的 `<dependency>` 下，作用于**该依赖整条传递链**上的指定构件；一个 `<exclusion>` 只需 `groupId` + `artifactId`，不需要也不能写 `version`（要排除的就是所有版本）。
- 排除只对**传递依赖**生效，不能用来排除当前项目自己直接声明的依赖——要删直接依赖，直接删 `<dependency>` 即可。
- 排除后的构件确实不会出现在 classpath 中，因此下游代码若仍引用了它，就会得到 `ClassNotFoundException`。排除之后通常需要自己显式补一个想要的版本，这就是「排除 + 显式声明」的经典组合。
- `<exclusion>` 可以写多个，用来一次性砍掉一串不需要的传递依赖；排除也会影响依赖调解（被排除的路径不参与仲裁）。

## 六、典型示例：一次完整的冲突排查与修复

假设 `webapp-demo` 的依赖树里同时出现了 `commons-logging:1.1.1`（来自内部模块）与 `commons-logging:1.2`（来自 `spring-core`），而代码依赖 1.2 的 API。常见处理方式有三种，按推荐程度排列：

**方式一：在 dependencyManagement 中统一版本（最推荐）**

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
            <version>1.2</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

`dependencyManagement` 的优先级高于依赖调解，因此整棵依赖树里的 `commons-logging` 都会被统一成 1.2，且不需要逐个依赖去改。

**方式二：把需要的版本声明为直接依赖**

```xml
<dependency>
    <groupId>commons-logging</groupId>
    <artifactId>commons-logging</artifactId>
    <version>1.2</version>
</dependency>
```

依据「路径最近者优先」，直接依赖（深度 1）必定胜出。这是最直观的做法，但会让依赖树显得「不干净」，且每处都要写版本号。

**方式三：排除 + 显式声明**

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <version>5.3.30</version>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>commons-logging</groupId>
    <artifactId>commons-logging</artifactId>
    <version>1.2</version>
</dependency>
```

适用于「上游传进来的版本不能用，且不想让它参与仲裁」的场景。

验证方式：

```bash
mvn dependency:tree -Dincludes=commons-logging:commons-logging
# 确认只剩一个版本，并且版本号符合预期

mvn dependency:analyze
# 检查「使用了但未声明」和「声明了但未使用」的依赖
```

`dependency:analyze` 的两条告警很有价值：

- `Used undeclared dependencies`：代码里用了，但 `pom.xml` 没声明——靠传递依赖「蹭」来的，非常脆弱，一旦上游不再传递就会编译失败，应当补成直接依赖。
- `Unused declared dependencies`：声明了但代码没直接用——可能是运行期/反射用到（如 JDBC 驱动），需要人工判断，不能盲目删除。

## 七、常见问题与注意事项

1. **版本冲突的表现不一定是编译错误**。很多时候两个版本共存于 classpath（因为 `artifactId` 不同或被 shade 重命名），运行期才抛 `NoSuchMethodError`、`NoClassDefFoundError`。遇到这类错误，第一反应应该是看 `mvn dependency:tree`，而不是怀疑代码。

2. **`optional` 不等于「不下载」**。它只影响传递性，构件仍会进入本项目 classpath，也仍会占本地仓库空间。

3. **排除的是「构件」，不是「版本」**。`<exclusion>` 不带 `version`，排除后该构件的所有版本都不会从这条路径进来；如果多个上游都传了它，必须逐个排除，或改用 `dependencyManagement` 统一。

4. **不同 artifactId 的同名库不会互相仲裁**。`commons-lang` 与 `commons-lang3`、`log4j:log4j` 与 `org.apache.logging.log4j:log4j` 是不同构件，会同时存在。

5. **`system` scope 慎用**。它依赖 `systemPath` 指向本地磁盘绝对路径，无法通过仓库分发，会让构建失去可移植性；在 Maven 3.9+ 中使用 `system` scope 会产生警告，具体行为以具体版本为准。

6. **依赖传递与 scope 的组合**。传递依赖的 scope 会由 Maven 重新计算：例如 A(compile) → B(test) → C，那么 C 对 A 而言不传递；A(compile) → B(runtime) → C(compile)，C 会以 runtime 传给 A。表格之外的行为以实际版本为准。

7. **快照版本（`-SNAPSHOT`）的更新**。`SNAPSHOT` 依赖会被周期性重新检查，团队内应尽量避免在生产依赖中引入内部 SNAPSHOT。

8. **依赖声明顺序会影响结果**。由于「同路径先声明者优先」，调整 `pom.xml` 中依赖顺序有可能改变最终生效的版本，升级依赖后出现「行为莫名变化」时要想到这一点。

## 八、补充：与依赖相关的其它常用配置

### 8.1 版本范围与版本锁定

`<version>` 除了写确定版本，还可以写版本范围（如 `[1.0,2.0)`、`[1.0,)`），Maven 会在范围内挑选最高版本。这种写法在可复现构建上风险较大，**生产项目一般不推荐使用版本范围**，因为同样的 `pom.xml` 在不同时间解析出的版本可能不同。版本范围的具体解析规则以所用 Maven 版本为准。

### 8.2 `type` 与 `classifier`

```xml
<dependency>
    <groupId>com.xtpeach</groupId>
    <artifactId>user-core</artifactId>
    <version>1.0.1</version>
    <type>jar</type>            <!-- 构件打包类型，默认 jar -->
    <classifier>sources</classifier>  <!-- 附加分类器，如 sources / javadoc / linux-x86_64 -->
</dependency>
```

`classifier` 用于区分同一坐标下不同用途或不同平台的产物，典型场景是引入源码包（`sources`）或带平台后缀的本地库。依赖调解对带不同 `classifier` 的构件视作**不同构件**，不会互相仲裁。

### 8.3 可选依赖与运行期缺类的排查思路

因为 optional 依赖不会传递给下游，下游项目如果直接使用了 optional 依赖里的类，就会得到 `ClassNotFoundException`/`NoClassDefFoundError`。排查方法：

1. `mvn dependency:tree -Dincludes=<缺失构件>`，确认它是否根本不在依赖树里；
2. 如果上游确实标了 optional，则在下游**显式声明**该依赖（推荐做法，把「用到了什么」写清楚）；
3. 如果上游的 optional 标记其实是误用，可与上游协商改用 `<scope>provided</scope>` 或调整设计。

### 8.4 依赖树与构建可复现性

为保证团队成员与 CI 得到相同的 classpath，实践上建议：

- 父 POM 或 BOM 统一锁定所有依赖版本；
- 避免使用版本范围与 SNAPSHOT；
- 提交 `mvn dependency:tree` 的输出或使用依赖锁定插件（不同插件名称与用法以具体项目为准），在 CI 中校验依赖树未发生非预期变化。

## 九、小结

- Maven 用 GAV 坐标唯一定位构件，用 `scope` 控制依赖在编译/测试/运行期的可见性与传递性。
- 传递依赖会产生冲突，仲裁规则是：**路径最近者优先；路径相同则声明顺序靠前者优先**。
- `<optional>true</optional>` 让依赖「本项目要、下游不继承」，是选择性依赖。
- `<exclusions>/<exclusion>` 用于在当前项目里砍掉上游传进来的构件，是解决版本冲突的即时手段；它只作用于传递依赖，且不带 `version`。
- 解决冲突的长期方案是 `dependencyManagement`（或 BOM + `scope=import`）集中管控版本，配合 `mvn dependency:tree`、`mvn dependency:analyze` 定期体检。

## 相关笔记

- [gradle 下载](gradle%20%E4%B8%8B%E8%BD%BD.md)
- [gradle环境变量配置](gradle%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E9%85%8D%E7%BD%AE.md)
- [intellij idea-快捷键](intellij%20idea-%E5%BF%AB%E6%8D%B7%E9%94%AE.md)
- [intellij idea-简介](intellij%20idea-%E7%AE%80%E4%BB%8B.md)
- [java-jvm 内存模型](java-jvm%20%E5%86%85%E5%AD%98%E6%A8%A1%E5%9E%8B.md)
