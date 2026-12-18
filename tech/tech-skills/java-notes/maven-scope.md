---
title: Maven<scope>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<scope>

> **一句话**：scope 就是一张「准入表」——它决定一个 jar 在编译、测试、运行三套 classpath 里分别看不看得见、打不打包、传不传递给下游。

Maven 的依赖范围就是用来控制与编译、测试、运行三种 Classpath 的关系。

*一般来说不会去配置依赖范围，使用默认依赖范围，除非你有特殊的需要。

Maven 有以下几种依赖范围

---

Maven 项目中的所有依赖都需要在 pom.xml 中进行配置

## 一、什么是依赖范围（scope）

`scope` 是 `<dependency>` 元素下的一个子元素，它决定一个依赖在**哪些阶段可用**、**是否参与打包**、以及**是否向下游传递**。

要理解 scope，必须先理解 Maven 项目里有**三套 classpath**：

| Classpath | 什么时候用 | 典型内容 |
| --- | --- | --- |
| 编译 classpath | `mvn compile` 编译主代码时 | 主代码需要直接引用的类 |
| 测试 classpath | `mvn test` 编译并运行测试时 | 编译 classpath + 测试代码用的类 + 测试框架 |
| 运行 classpath | `mvn package` 后的产物运行时 / `java -jar`、`java -cp` 执行时 | 运行时真正需要的类 |

scope 就是这张"准入表"：控制某个 jar 在这三套 classpath 中分别是否出现。

```mermaid
flowchart TD
    P["pom.xml 里的一个 dependency"] --> S{"scope 是什么?"}
    S -->|compile 默认| C["进 编译 classpath"]
    S -->|provided| PV["进 编译 classpath<br/>运行时交给容器"]
    S -->|test| T["只进 测试 classpath"]
    S -->|runtime| R["只进 运行 classpath"]
    S -->|system| SY["进 编译 classpath<br/>路径写死在 systemPath"]
    C --> C2["测试 classpath ✔ / 运行 classpath ✔ / 打包 ✔ / 传递 ✔"]
    PV --> PV2["测试 ✔ / 运行 ✘ / 不打包 / 不传递"]
    T --> T2["编译 ✘ / 测试 ✔ / 不打包 / 不传递"]
    R --> R2["编译 ✘ / 测试 ✔ / 运行 ✔ / 打包 ✔ / 传递 ✔"]
    SY --> SY2["测试 ✔ / 运行 ✘ / 不打包 / 不传递"]
    C2 --> OUT["最终产物（jar / war / fat jar）"]
    R2 --> OUT
```

图解说明：

- 三套 classpath 是**嵌套关系**：测试 classpath ⊇ 编译 classpath；运行 classpath 与编译 classpath 并不重合（runtime 只在运行时出现）。
- 唯一「全都要」的是 compile，唯一「只要运行时」的是 runtime，唯一「只要测试」的是 test。
- provided 与 system 行为类似（编译期可见、不打包、不传递），差别只在 system 必须写死本地绝对路径。

```text
三套 classpath 的包含关系（示意）

  测试 classpath
    |- 编译 classpath
    |    |- compile 依赖
    |    |- provided 依赖
    |    `- system 依赖
    |- test 依赖（只在 src/test/java 下可见）
    `- runtime 依赖（编译期不可见，但测试运行时需要）

  运行 classpath = compile 依赖 + runtime 依赖
                  （provided / system / test 全部缺席）

  -> 所以「本地 java -jar 能跑」和「放进容器能跑」看到的是不同的 classpath
```

图解说明：

- 主代码 `import` 不到某个类，第一反应就应该是「它是不是 test 或 runtime scope」。
- provided 依赖在运行 classpath 里**不存在**，所以本地 `java -jar` 直接跑必然缺类，必须由容器提供。
- 打包插件（war / Spring Boot repackage）决定运行 classpath 最终落到哪里，scope 只管「算不算数」。

## 二、五种依赖范围

### 1. compile 的范围（*默认 scope 为 "compile"）

当依赖的 scope 为 compile 的时候，那么当前这个依赖的包，会在编译的时候将这个依赖加入进来，并且在打包（`mvn package`）的时候也会将这个依赖加进去。意思就是：编译范围有效，在编译与打包时都会存储进去。

- **编译 classpath**：可见
- **测试 classpath**：可见（测试 classpath 是编译 classpath 的超集）
- **运行 classpath**：可见，会被打进最终产物（jar/war）
- **传递性**：会传递给下游依赖你的项目

典型场景：业务逻辑里直接用到的三方库，例如 commons-lang、Jackson、Guava。

```xml
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.12.0</version>
    <!-- 不写 scope，等价于 <scope>compile</scope> -->
</dependency>
```

### 2. provided 的范围

当依赖的 scope 为 provided 的时候，在编译和测试的时候有效，在执行（`mvn package`）进行打包成 war 包的时候不会加入，比如：servlet-api，因为 servlet-api、tomcat 等 web 服务器中已经存在，如果在打包进去，那么包之间就会冲突。

- **编译 classpath**：可见
- **测试 classpath**：可见
- **运行 classpath**：**不可见，不打包**
- **传递性**：**不传递**给下游

核心语义是"编译时我需要它，但运行时由容器/JDK 提供"。典型场景：

- `javax.servlet-api` / `jakarta.servlet-api`：由 Servlet 容器（Tomcat、Jetty）提供
- `javaee-api`：由 Java EE 容器提供
- `lombok`：只在编译期生成代码，运行期不需要
- `maven-plugin-api` 之类的编译期工具

```xml
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <version>6.0.0</version>
    <scope>provided</scope>
</dependency>
```

如果把 provided 依赖错误地改成 compile，常见后果是：

- war 包体积变大；
- 与容器自带版本冲突，报 `ClassCastException`、`NoSuchMethodError`、`LinkageError`；
- 多个 war 部署在同一容器时类加载顺序踩坑。

### 3. test 的范围

当依赖的 scope 为 test 的时候，指的是在测试范围有效，在编译与打包的时候都不会使用这个依赖。

- **编译 classpath**：不可见（主代码里 import 会直接编译失败）
- **测试 classpath**：可见
- **运行 classpath**：不可见，不打包
- **传递性**：**不传递**

典型场景：JUnit、TestNG、Mockito、AssertJ、Spring Boot Test。

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.2</version>
    <scope>test</scope>
</dependency>
```

### 4. runtime 的范围

当依赖的 scope 为 runtime 的时候，在运行的时候才会依赖，在编译的时候不会依赖。

- **编译 classpath**：**不可见**
- **测试 classpath**：可见（测试运行也算运行时）
- **运行 classpath**：可见，会打包
- **传递性**：传递

典型场景：编译期只面向接口编程、运行期由实现提供。比如：

- JDBC 驱动：代码里只写 `java.sql.*` 接口，具体驱动（MySQL、PostgreSQL）在运行时才需要；
- SLF4J 的绑定实现（logback-classic、log4j-slf4j-impl）；
- 运行时动态加载的实现类。

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.3.0</version>
    <scope>runtime</scope>
</dependency>
```

### 5. system（系统范围）

system 范围依赖与 provided 类似，但是你必须显式的提供一个对于本地系统中 JAR 文件的路径。这么做是为了允许基于本地对象编译，而这些对象是系统类库的一部分。这样的构件应该是一直可用的，Maven 也不会在仓库中去寻找它。如果你将一个依赖范围设置成系统范围，你必须同时提供一个 `systemPath` 元素。注意该范围是不推荐使用的（你应该一直尽量去从公共或定制的 Maven 仓库中引用依赖）。

- **编译 classpath**：可见
- **测试 classpath**：可见
- **运行 classpath**：**不打包**
- **传递性**：不传递

```xml
<dependency>
    <groupId>com.sun</groupId>
    <artifactId>tools</artifactId>
    <version>1.8</version>
    <scope>system</scope>
    <!-- 必须是绝对路径，官方推荐用属性占位，例如 ${java.home} -->
    <systemPath>${java.home}/../lib/tools.jar</systemPath>
</dependency>
```

不推荐的原因：

1. **可移植性差**：绝对路径换台机器就失效，CI 环境常常构建失败。
2. **绕过仓库**：不受仓库与版本管理约束，无法保证团队成员用的是同一份 jar。
3. **与 Maven 的核心承诺相悖**：Maven 的价值就是"依赖可复现"，system 恰好破坏了这一点。

**替代方案**：把私有 jar 用 `mvn install:install-file` 装进私服（Nexus / Artifactory），或用公司内部仓库托管，然后以普通 compile/provided 依赖引用。

```bash
# 把本地 jar 安装到本地仓库，之后就能正常按坐标引用
mvn install:install-file \
  -Dfile=./lib/third-party-1.2.0.jar \
  -DgroupId=com.example \
  -DartifactId=third-party \
  -Dversion=1.2.0 \
  -Dpackaging=jar
```

注：在默认的情况下 scope 的范围是 compile。

## 三、五种范围对照速查表

| scope | 编译 classpath | 测试 classpath | 运行 classpath | 是否打包 | 是否传递 |
| --- | --- | --- | --- | --- | --- |
| compile（默认） | 是 | 是 | 是 | 是 | 是 |
| provided | 是 | 是 | 否 | 否 | 否 |
| test | 否 | 是 | 否 | 否 | 否 |
| runtime | 否 | 是 | 是 | 是 | 是 |
| system | 是 | 是 | 否 | 否 | 否 |

注：表中"是否传递"描述的是**依赖传递（transitivity）**行为。下游项目依赖你时，只有 compile 与 runtime 范围的依赖会被带过去；provided、test、system 都会被截断。

```text
scope 可见性矩阵（Y = 可见 / N = 不可见）

  scope      compile  test  runtime  package  transit   典型依赖
  -------------------------------------------------------------------
  compile      Y       Y      Y        Y        Y      commons-lang3 / Jackson
  provided     Y       Y      N        N        N      servlet-api / lombok
  test         N       Y      N        N        N      JUnit / Mockito
  runtime      N       Y      Y        Y        Y      JDBC 驱动 / SLF4J 绑定
  system       Y       Y      N        N        N      tools.jar（不推荐）

  记忆法：只有 compile 全绿；provided 少了「运行/打包/传递」；
          test 少了「编译/运行/打包/传递」；runtime 少了「编译」。
```

图解说明：

- 矩阵里「编译」一列最容易踩坑：test 与 runtime 在主代码里都是**不可见**的，`import` 会直接编译失败。
- 「打包」一列还要叠加打包方式的差异（普通 jar / war / Spring Boot fat jar），不是绝对结论。
- 「传递」一列决定了你的项目会不会把依赖污染给下游，provided / test / system 都会在边界处被截断。

## 四、依赖传递中的 scope 映射

实际项目里的依赖往往是"传递依赖"，最终生效的 scope 由**依赖路径上的 scope 共同决定**。Maven 的规则可以概括为：

- **第一直接依赖的 scope 决定基准**；
- **传递依赖的 scope 会被"降级"映射**：

| 直接依赖 scope ↓ / 传递依赖 scope → | compile | runtime | provided | test |
| --- | --- | --- | --- | --- |
| compile | compile | runtime | 忽略 | 忽略 |
| provided | provided | provided | 忽略 | 忽略 |
| runtime | runtime | runtime | 忽略 | 忽略 |
| test | test | test | 忽略 | 忽略 |

用一句话记：**传递依赖不会比直接依赖的 scope 更"强"**；provided 和 test 不传递。

```mermaid
flowchart LR
    A["项目 A"] -->|直接依赖<br/>scope = X| B["项目 B"]
    B -->|传递依赖<br/>scope = Y| C["项目 C"]
    X1["X = compile"] --> M1["Y=compile → compile<br/>Y=runtime → runtime<br/>Y=provided/test → 忽略"]
    X2["X = provided"] --> M2["Y=compile/runtime → provided<br/>Y=provided/test → 忽略"]
    X3["X = runtime"] --> M3["Y=compile/runtime → runtime<br/>Y=provided/test → 忽略"]
    X4["X = test"] --> M4["Y=compile/runtime → test<br/>Y=provided/test → 忽略"]
```

图解说明：

- 映射规则的本质是**取两者中更弱的那个**：直接依赖的 scope 是天花板，传递依赖不会突破它。
- provided / test 之所以被忽略，是因为它们在 B 里本来就「不打算随产物走」，自然也不该泄漏给 A。
- 实践中「A 缺类」的问题，十有八九是 B 把某个依赖声明成了 provided 或 optional，导致传递被截断。

### 示例

假设 A 依赖 B，B 依赖 C：

```xml
<!-- B 的 pom.xml -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>C</artifactId>
    <version>1.0</version>
    <scope>compile</scope>
</dependency>
```

```xml
<!-- A 的 pom.xml -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>B</artifactId>
    <version>1.0</version>
    <scope>provided</scope>
</dependency>
```

那么在 A 中，C 的最终生效 scope 是 **provided**（compile 被映射为 provided）。

再看一个"依赖被忽略"的例子：若 B 对 C 的 scope 是 `test`，而 A 依赖 B（compile），则 A **完全拿不到** C——这就是为什么 test 依赖不会污染生产 classpath。

## 五、典型示例与验证

### 5.1 验证打包结果

```bash
# 1. 查看依赖树，确认每个依赖的生效 scope
mvn dependency:tree

# 2. 只看 compile 范围的依赖
mvn dependency:tree -Dscope=compile

# 3. 分析依赖（含冲突与未声明依赖）
mvn dependency:analyze

# 4. 打包后检查产物里到底有没有某个 jar
mvn clean package
```

典型输出说明：

```text
[INFO] com.example:demo:jar:1.0-SNAPSHOT
[INFO] +- org.apache.commons:commons-lang3:jar:3.12.0:compile
[INFO] +- jakarta.servlet:jakarta.servlet-api:jar:6.0.0:provided
[INFO] +- com.mysql:mysql-connector-j:jar:8.3.0:runtime
[INFO] \- org.junit.jupiter:junit-jupiter:jar:5.10.2:test
```

冒号后的最后一段就是生效 scope：`compile` 会进 jar，`provided` / `test` 不会，`runtime` 会进 jar 但编译期不可见。

对于 Spring Boot 项目（jar 打包），可以用 `mvn dependency:build-classpath` 打印 classpath，或直接解压 fat jar 看 `BOOT-INF/lib` 目录里有哪些 jar。

### 5.2 一个完整 pom 片段

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>scope-demo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <dependencies>
        <!-- 编译 + 测试 + 运行 + 打包，传递 -->
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.12.0</version>
        </dependency>

        <!-- 编译 + 测试，不打包，由 Servlet 容器提供 -->
        <dependency>
            <groupId>jakarta.servlet</groupId>
            <artifactId>jakarta.servlet-api</artifactId>
            <version>6.0.0</version>
            <scope>provided</scope>
        </dependency>

        <!-- 只在测试期可见 -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.2</version>
            <scope>test</scope>
        </dependency>

        <!-- 运行期才需要，编译期不需要 -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>8.3.0</version>
            <scope>runtime</scope>
        </dependency>
    </dependencies>
</project>
```

对应行为：

- 主代码可以 `import org.apache.commons.lang3.StringUtils;`，也可以 `import jakarta.servlet.http.HttpServletRequest;`；
- 主代码 **不能** `import com.mysql.cj.jdbc.Driver;`（runtime 编译期不可见）；
- 主代码 **不能** `import org.junit.jupiter.api.Test;`（test 只在测试目录可用）；
- `mvn package` 之后，jar 里只有 commons-lang3 和 mysql-connector-j（取决于打包方式），没有 servlet-api 和 junit。

## 六、常见问题与注意事项

1. **"import 报找不到类"但依赖明明加了**：先看 scope。`test` 依赖在 `src/main/java` 下不可见；`runtime` 依赖编译期不可见。这是最高频的踩坑点。

2. **打包后运行报 `ClassNotFoundException` / `NoClassDefFoundError`**：多是把本该 compile 的依赖写成了 provided，或者打的是普通 jar（没有把依赖打进去）却按 fat jar 的方式运行。Spring Boot 需要用 `spring-boot-maven-plugin` 重新打包。

3. **provided 依赖在运行期"消失"是设计如此**：本地用 `java -jar` 直接跑而不是放进容器，就会缺类。解决办法是本地用内嵌容器（Spring Boot 打包成可执行 jar 时，provided 依赖会被打进去，**以具体版本与插件配置为准**），或临时把 scope 改成 compile。

4. **system 范围几乎总是错误答案**：优先把 jar 上传到私服。除非是极少数受许可证限制、无法分发的 jar。

5. **`mvn dependency:tree` 里出现同一个 jar 多个版本**：这是依赖冲突（就近原则），不是 scope 问题。用 `<exclusions>` 排除，或在 `<dependencyManagement>` 中统一锁定版本。

6. **test 依赖不会传递**：如果你写了一个被其他项目引用的基础库，测试辅助类（如测试基类）不会带给下游，下游需要自己声明。

7. **范围不影响版本选择**：scope 只决定"看不看得见、打不打包、传不传递"，版本由依赖调解规则（最近优先）决定。

8. **插件依赖也有 scope**：`maven-plugin` 自身的 `<dependencies>` 里同样可以写 scope，语义与项目依赖一致。

## 七、scope 与打包方式的配合

scope 的"是否打包"这一列，实际效果还取决于**打包方式**：

| 打包方式 | compile 依赖 | runtime 依赖 | provided 依赖 | test 依赖 |
| --- | --- | --- | --- | --- |
| `jar`（普通） | 不进 jar（只在 manifest 的 Class-Path 或外部 lib 目录） | 同左 | 不进 | 不进 |
| `war` | 进 `WEB-INF/lib` | 进 `WEB-INF/lib` | 不进（由容器提供） | 不进 |
| Spring Boot 可执行 jar（`spring-boot-maven-plugin` repackage） | 进 `BOOT-INF/lib` | 进 `BOOT-INF/lib` | 通常**会**进（内嵌容器需要） | 不进 |

```text
scope × 打包方式 → 依赖最终落在哪

  普通 jar（maven-jar-plugin）
    产物只含自己的 class；依赖靠 MANIFEST Class-Path 或 java -cp
    compile / runtime → 外部引用     provided / test → 完全没有

  war（maven-war-plugin）
    ├─ WEB-INF/classes   自己的 class
    ├─ WEB-INF/lib       compile + runtime 依赖 ✔
    └─ （无）             provided / test ✘，由容器提供

  Spring Boot fat jar（spring-boot-maven-plugin repackage）
    ├─ BOOT-INF/classes  自己的 class
    ├─ BOOT-INF/lib      compile + runtime + 通常含 provided ✔
    └─ （无）             test ✘
```

图解说明：

- 同一个 `provided` 依赖在 war 里不打包、在 Spring Boot fat jar 里却打包，是因为内嵌容器需要一个真实存在的 servlet-api。
- 这解释了「本地能跑、部署到容器就冲突」和「容器能跑、本地 `java -jar` 缺类」这两类相反的现象。
- 判断依据永远是「打开产物看目录」，而不是只看 scope。

关键差异：

- **普通 jar 本身不包含依赖**。`mvn package` 出来的 `demo-1.0.jar` 只有一个薄薄的 jar，依赖要么靠 `maven-assembly-plugin` / `maven-shade-plugin` 打成 fat jar，要么在 `MANIFEST.MF` 里写 `Class-Path`，要么运行时用 `java -cp` 显式指定。
- **war 是"依赖随包走"的典型**：依赖放进 `WEB-INF/lib`，容器加载时用应用自己的 ClassLoader。
- **Spring Boot 的 repackage 会把 provided 依赖也打进去**，因为内嵌 Tomcat 需要 servlet-api 在 classpath 上。这解释了"为什么同一个 `provided` 依赖在 war 项目里不打包、在 Spring Boot 项目里却打包了"。**具体行为由 `spring-boot-maven-plugin` 的配置决定，以具体版本为准。**

## 八、scope 与插件依赖

scope 不仅用于项目依赖，**插件自身的 `<dependencies>` 里同样可以写 scope**，语义与项目依赖一致：

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
    <dependencies>
        <!-- 给插件指定一个特定版本的依赖，仅影响该插件的类加载 -->
        <dependency>
            <groupId>org.apache.maven.surefire</groupId>
            <artifactId>surefire-junit-platform</artifactId>
            <version>3.2.5</version>
        </dependency>
    </dependencies>
</plugin>
```

这类依赖不会影响项目本身的 classpath，只在插件运行时由 Maven 的插件类加载器加载。**典型场景**：升级某个插件用到的库版本、给插件注入 JDBC 驱动（`maven-sql-plugin` 之类）。

## 九、实战排查案例

### 案例一：编译报错找不到类，但依赖明明声明了

```text
[ERROR] /src/main/java/com/example/Service.java:[5,29] package org.junit does not exist
```

排查步骤：

```bash
# 1. 确认依赖声明与生效 scope
mvn dependency:tree -Dincludes=org.junit.jupiter

# 2. 如果看到 :test，说明是 scope 写错
```

结论：把 junit 声明成了 `test`，主代码不能用。正确做法是把测试用到的公共工具类从 `src/test/java` 挪到 `src/main/java`，或新增一个 `test-jar` 依赖（用 `classifier` + `type`）。

### 案例二：本地能跑，打包后报 ClassNotFoundException

```text
java.lang.ClassNotFoundException: jakarta.servlet.http.HttpServletRequest
```

排查：

```bash
# 1. 看依赖树里这个依赖的 scope
mvn dependency:tree | grep servlet-api

# 2. 检查产物里有没有
unzip -l target/demo.war | grep servlet-api
```

结论：`provided` 依赖不打进 war，本地 `java -jar` 直接跑（或用 IDE 的 main 方式启动）时没有容器提供，于是缺类。解决办法：用内嵌容器，或本地临时改成 `compile`。

### 案例三：下游项目缺类

现象：项目 A 依赖项目 B，B 用了 `cglib`（scope 声明为 `provided` 或 `optional=true`），A 运行时报 `NoClassDefFoundError`。

排查：

```bash
# 在 A 的工程里看依赖树，确认 cglib 是否被截断
mvn dependency:tree -Dverbose | grep cglib
```

结论：`provided` 和 `optional=true` 都会阻断传递。A 需要显式声明对 `cglib` 的依赖。

## 十、常见框架中的 scope 惯例

```mermaid
flowchart TD
    A["现象：编译报 package does not exist"] --> B["mvn dependency:tree -Dincludes=该坐标"]
    B --> C{"树里出现这个依赖了吗?"}
    C -->|没有| D["根本不是 scope 问题<br/>查依赖是否声明 / 是否被 exclusions 排除"]
    C -->|有| E{"冒号后的 scope 是什么?"}
    E -->|test| F["主代码不可见<br/>把测试工具类挪出 src/test 或改 scope"]
    E -->|runtime| G["编译期不可见<br/>只面向接口编程时正确；<br/>若 import 了实现类则改 compile"]
    E -->|provided| H["编译期可见，运行期由容器提供<br/>本地 java -jar 会缺类"]
    E -->|compile| I["scope 正常<br/>查版本冲突 / 本地仓库缓存"]
    A2["现象：运行期 ClassNotFoundException"] --> B2["mvn dependency:tree + 解压产物检查"]
    B2 --> C2{"依赖在树里是 provided / optional 吗?"}
    C2 -->|是| D2["被截断或未打包<br/>改 scope / 显式声明 / 用内嵌容器"]
    C2 -->|否| E2["查打包方式是否把依赖打进去了"]
```

图解说明：

- 「编译找不到类」与「运行找不到类」是两类问题：前者看 scope 的编译列，后者看打包方式与运行列。
- `mvn dependency:tree` 里冒号后面那一段就是生效 scope，是排查的第一手证据。
- 依赖「不在树里」往往比「scope 写错」更常见——被 `exclusions` 排除、被 `dependencyManagement` 只声明未引入，都会造成这种假象。

| 依赖 | 惯用 scope | 原因 |
| --- | --- | --- |
| `jakarta.servlet-api` / `javax.servlet-api` | `provided` | 由 Servlet 容器提供 |
| `spring-boot-starter-web`（war 部署） | `provided` | 打包成 war 时容器已有 |
| `spring-boot-starter-tomcat` | `provided` | war 部署时排除内嵌容器 |
| `lombok` | `provided` | 只在编译期生成代码 |
| `junit` / `testng` / `mockito` / `assertj` | `test` | 只在测试期使用 |
| `spring-boot-starter-test` | `test` | 测试聚合包 |
| `mysql-connector-j` / `postgresql` | `runtime` | JDBC 接口在 JDK，驱动运行期加载 |
| `logback-classic`（SLF4J 绑定） | `runtime` | 编译期只面向 SLF4J API |
| `javax.annotation-api` | `provided` | 由容器或 JDK 提供 |
| `tools.jar`（JDK 内部） | `system`（不推荐） | 无法从仓库获取，现多用其他方案替代 |

**原则**：不确定时用默认的 `compile`。只有明确知道"运行时由别人提供"、"只在测试用"、"编译期看不到"这三种情况，才改 scope。

## 十一、scope 相关的常用命令与参数

排查 scope 问题时的标准动作：

```bash
# 1. 看完整依赖树（含生效 scope、冲突与被省略的节点）
mvn dependency:tree -Dverbose

# 2. 只看某个 groupId/artifactId 的传递路径
mvn dependency:tree -Dincludes=org.springframework:spring-core

# 3. 只看某个 scope 的依赖
mvn dependency:tree -Dscope=runtime

# 4. 打印最终生效的 classpath（编译/测试/运行）
mvn dependency:build-classpath -Dmdep.outputFile=cp.txt

# 5. 分析依赖：找出"用了没声明"（Used undeclared）和"声明了没用"（Unused declared）
mvn dependency:analyze

# 6. 查看最终生效的 POM（确认继承与 profile 合并后的真实配置）
mvn help:effective-pom
```

`mvn dependency:analyze` 的输出需要正确解读：

- **Used undeclared dependencies**：代码里 import 了某个类，但它来自传递依赖而非直接声明。**这是隐患**——上游一旦改依赖就会断。应在 pom.xml 里显式声明。
- **Unused declared dependencies**：声明了但代码里没直接引用。**不要盲目删除**——它可能通过反射、运行时加载、注解处理器使用，或是被测试代码、插件间接使用。

`dependency:build-classpath` 的输出形如：

```text
[INFO] Dependencies classpath:
D:\m2\repository\org\apache\commons\commons-lang3\3.12.0\commons-lang3-3.12.0.jar;D:\m2\repository\com\mysql\mysql-connector-j\8.3.0\mysql-connector-j-8.3.0.jar
```

注意：这条命令默认输出的是**运行期 classpath**，所以 `test` 与 `provided` 依赖不会出现。这本身就是验证 scope 是否符合预期的最直接手段。

## 十二、常见误区清单

把 scope 相关的典型误解集中列一遍，遇到问题时可以逐条对照：

1. **"加了依赖就能用"** —— 错。要看生效 scope。`test` 与 `runtime` 在主代码编译期不可见，`provided` 在运行时不可见。
2. **"dependencyManagement 会引入依赖"** —— 错。它只声明版本模板，必须在 `dependencies` 里再写一遍坐标。
3. **"provided 等于不用管"** —— 错。provided 依赖必须保证运行时环境真的有它，否则启动即 `ClassNotFoundException`。迁移容器、更换部署方式时最容易暴露。
4. **"system 可以替代仓库"** —— 错。system 依赖靠绝对路径，换机器、换 CI 环境必然失败，还会绕过版本管理。应把 jar 上传到私服后按普通依赖引用。
5. **"test 依赖会传给下游"** —— 错。test 不传递，测试辅助类（基类、工具类）若要给下游用，需要单独发布 `test-jar` 并用 `classifier` 引用。
6. **"optional=true 可以减少冲突"** —— 错。optional 只是阻断传递，不会解决版本冲突；冲突要靠 `exclusions` 或 `dependencyManagement`。
7. **"打包结果由 scope 决定"** —— 不完全对。是否打进产物还取决于打包方式（普通 jar、war、Spring Boot fat jar）。
8. **"runtime 依赖编译期完全用不到"** —— 说法本身正确，但要注意：如果代码里需要强转具体实现类或调用实现类特有 API，就不能声明成 runtime。
9. **"把 scope 改成 compile 最省事"** —— 短期省事，长期会带来包体积膨胀、容器冲突、依赖泄漏到下游等问题。应先想清楚"这个依赖在运行时由谁提供"。
10. **"日志框架用 runtime 就行"** —— 要看用法。只用 SLF4J API 时绑定实现可以是 runtime；若代码里直接 import 了实现类（如 `ch.qos.logback.classic.Logger`），就必须 compile。

## 十三、小结

- Maven 的依赖范围就是用来控制与编译、测试、运行三种 Classpath 的关系。
- 默认 scope 是 **compile**：编译、测试、运行、打包、传递全都占。
- **provided**：编译和测试可见，不打包、不传递——给容器/JDK 已经提供的能力用。
- **test**：只在测试期可见，不打包、不传递——给测试框架用。
- **runtime**：编译期不可见，测试和运行期可见，会打包——给"面向接口编程、运行期才加载实现"的库用。
- **system**：同 provided，但必须配 `systemPath` 指向本地绝对路径，**不推荐使用**，应改为上传到仓库。
- 一般来说不会去配置依赖范围，使用默认依赖范围，除非你有特殊的需要。
- 排查 scope 问题的第一步永远是 `mvn dependency:tree`，看冒号后面那个生效范围。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
