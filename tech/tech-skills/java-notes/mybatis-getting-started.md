---
title: Mybatis<入门>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Mybatis<入门>

> **一句话**：MyBatis 把 JDBC 的样板代码（建连、设参、读结果集）全部收走，只把 SQL 留给你自己写——用 `SqlSessionFactory → SqlSession → Mapper 代理 → Executor → JDBC` 这条链路把「对象 ↔ 关系表」的双向转换变成配置。

Mybatis<入门>

## 一、背景与官方资源

官方网址：http://www.mybatis.org/mybatis-3/

中文网址：http://www.mybatis.org/mybatis-3/zh/index.html

（站点地址随版本演进可能调整，以当前实际可访问的地址为准。）

### 什么是 MyBatis ？

MyBatis 是一款优秀的持久层框架，它支持定制化 SQL、存储过程以及高级映射。MyBatis 避免了几乎所有的 JDBC 代码和手动设置参数以及获取结果集。MyBatis 可以使用简单的 XML 或注解来配置和映射原生信息，将接口和 Java 的 POJOs（Plain Old Java Objects，普通的 Java 对象）映射成数据库中的记录。

理解这段定义要抓住两个关键词：

- **持久层框架**：它位于业务层与数据库之间，负责「对象 ↔ 关系表」的双向转换，并统一管理连接、事务与资源释放。
- **半自动（semi-automatic）ORM**：与 Hibernate 这类全自动 ORM 不同，MyBatis 不替你生成 SQL，而是让你自己写 SQL、由框架负责绑定参数与映射结果。好处是 SQL 可控、可优化、可 DBA 审查；代价是需要自己设计表与查询。

MyBatis 的核心执行链路可以粗略概括为：

```text
SqlSessionFactoryBuilder → SqlSessionFactory → SqlSession → Mapper 代理 → Executor → JDBC
        (一次性)                (应用级单例)        (请求级)     (方法级)     (语句级)
```

```mermaid
flowchart TD
    CFG["mybatis-config.xml<br/>+ mapper XML / 注解"] --> B["SqlSessionFactoryBuilder<br/>（一次性，方法级）"]
    B --> CONF["Configuration 对象<br/>数据源 / 事务 / 别名 / 插件 / 全部 MappedStatement"]
    CONF --> F["SqlSessionFactory<br/>（应用级单例）"]
    F --> S["SqlSession<br/>（请求/方法级，非线程安全）"]
    S --> M["Mapper 代理对象<br/>JDK 动态代理"]
    M --> EX["Executor<br/>SQL 调度 + 一级缓存"]
    EX --> ST["StatementHandler<br/>预编译 / 参数绑定"]
    ST --> JDBC["JDBC / 数据库驱动"]
    JDBC --> RS["ResultSet"]
    RS --> MH["ResultSetHandler<br/>结果映射成 POJO"]
    EX --> TX["Transaction<br/>commit / rollback"]
```

图解说明：

- 链路前半段（Builder → Factory → Configuration）属于**启动期**，只做一次；后半段（SqlSession → Mapper → Executor）属于**请求期**，每次请求都要重新走。
- `Configuration` 是 MyBatis 的「总账本」：数据源、事务管理器、类型别名、插件、全部 `MappedStatement`（`namespace + id`）都记在里面。
- `Executor` 负责缓存与语句调度，`StatementHandler` 负责预编译与参数绑定，`ResultSetHandler` 负责把结果集映射成对象——三层分工正是「半自动 ORM」的体现：SQL 你写，脏活它干。

```text
MyBatis 与全自动 ORM 的分工边界

  Hibernate / JPA（全自动）           MyBatis（半自动）
  ├─ 表 → 对象：框架生成 SQL          ├─ 表 → 对象：你自己写 SQL
  ├─ 复杂查询：HQL / Criteria          ├─ 复杂查询：手写 + 动态 SQL 标签
  └─ 调优手段：改配置 / 加索引          └─ 调优手段：直接改 SQL、DBA 可审查

  MyBatis 消除的是：建连、PreparedStatement 设参、ResultSet 遍历、类型转换、关闭资源
  MyBatis 不消除：SQL 本身、表结构设计、执行计划优化
```

图解说明：

- 「半自动」意味着 SQL 完全可控：能加索引提示、能写存储过程、能做 SQL 审查，这是它在互联网公司比全自动 ORM 更受欢迎的根本原因。
- 代价是表结构与查询必须自己设计，跨库/分表等场景也要自己兜底。
- 判断该用哪个的关键问题是：**你的查询是否大量依赖手写 SQL 与数据库特性**——是则 MyBatis，否则全自动 ORM 更省事。

## 二、安装

要使用 MyBatis，只需将 `mybatis-x.x.x.jar` 文件置于 classpath 中即可。

如果使用 Maven 来构建项目，则需将下面的 dependency 代码置于 pom.xml 文件中：

```xml
<dependency>
  <groupId>org.mybatis</groupId>
  <artifactId>mybatis</artifactId>
  <version>x.x.x</version>
</dependency>
```

补充说明：

- 只需要 `mybatis` 这一个依赖即可运行，它自带了对常见 JDBC 驱动的类型处理；数据库驱动（如 MySQL 的 `mysql-connector-j`、Oracle 的 `ojdbc`）需要另行引入。
- 日志框架（SLF4J / Log4j 等）不是必需，但生产环境强烈建议配置，否则看不到 SQL 与参数，排查问题困难。
- 版本选择上，尽量与 Spring / Spring Boot 的 `mybatis-spring` 版本保持兼容矩阵匹配（以具体版本为准）。

## 三、从 XML 中构建 SqlSessionFactory

### 3.1 构建链路

每个基于 MyBatis 的应用都是以一个 SqlSessionFactory 的实例为中心的。SqlSessionFactory 的实例可以通过 SqlSessionFactoryBuilder 获得。而 SqlSessionFactoryBuilder 则可以从 XML 配置文件或一个预先定制的 Configuration 的实例构建出 SqlSessionFactory 的实例。

从 XML 文件中构建 SqlSessionFactory 的实例非常简单，建议使用类路径下的资源文件进行配置。但是也可以使用任意的输入流（InputStream）实例，包括字符串形式的文件路径或者 file:// 的 URL 形式的文件路径来配置。MyBatis 包含一个名叫 Resources 的工具类，它包含一些实用方法，可使从 classpath 或其他位置加载资源文件更加容易。

```java
String resource = "org/mybatis/example/mybatis-config.xml";
InputStream inputStream = Resources.getResourceAsStream(resource);
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
```

这段代码做了三件事：① 用 `Resources` 从 classpath 读出配置文件的字节流；② `SqlSessionFactoryBuilder` 解析 XML，生成 `Configuration` 对象（包含数据源、事务管理器、类型别名、插件、全部 mapper 语句等）；③ 产出 `SqlSessionFactory`。**解析 XML 是整个应用启动阶段最耗时的操作之一，所以 SqlSessionFactory 绝不要重复构建。**

### 3.2 核心配置文件示例

XML 配置文件（configuration XML）中包含了对 MyBatis 系统的核心设置，包含获取数据库连接实例的数据源（DataSource）和决定事务作用域和控制方式的事务管理器（TransactionManager）。XML 配置文件的详细内容后面再探讨，这里先给出一个简单的示例：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-config.dtd">

<configuration>
  <environments default="development">
    <environment id="development">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="${driver}"/>
        <property name="url" value="${url}"/>
        <property name="username" value="${username}"/>
        <property name="password" value="${password}"/>
      </dataSource>
    </environment>
  </environments>

  <mappers>
    <mapper resource="org/mybatis/example/BlogMapper.xml"/>
  </mappers>
</configuration>
```

当然，还有很多可以在 XML 文件中进行配置，上面的示例指出的则是最关键的部分。要注意 XML 头部的声明，用来验证 XML 文档正确性。environment 元素体中包含了事务管理和连接池的配置。mappers 元素则是包含一组 mapper 映射器（这些 mapper 的 XML 文件包含了 SQL 代码和映射定义信息）。

配置要点：

| 元素 | 作用 | 常见取值 |
| --- | --- | --- |
| `environments` | 定义多套环境，`default` 指定启用哪套 | development / test / production |
| `transactionManager` | 事务管理方式 | `JDBC`（手动提交/回滚）、`MANAGED`（交给容器，如 Spring） |
| `dataSource` | 连接池实现 | `POOLED`（内置池）、`UNPOOLED`（每次新建）、`JNDI`（容器提供） |
| `mappers` | 注册映射器 | `resource`（类路径 XML）、`class`（接口）、`url`、`package`（批量扫描） |

`${driver}` 这类占位符由 `<properties>` 元素或外部 properties 文件提供，MyBatis 在解析时替换，属于启动期文本替换，不要与运行期 SQL 参数 `#{}` 混淆。

## 四、不使用 XML 构建 SqlSessionFactory

如果你更愿意直接从 Java 程序而不是 XML 文件中创建 configuration，或者创建你自己的 configuration 构建器，MyBatis 也提供了完整的配置类，提供所有和 XML 文件相同功能的配置项。

```java
DataSource dataSource = BlogDataSourceFactory.getBlogDataSource();
TransactionFactory transactionFactory = new JdbcTransactionFactory();
Environment environment = new Environment("development", transactionFactory, dataSource);
Configuration configuration = new Configuration(environment);
configuration.addMapper(BlogMapper.class);
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(configuration);
```

注意该例中，configuration 添加了一个映射器类（mapper class）。映射器类是 Java 类，它们包含 SQL 映射语句的注解从而避免了 XML 文件的依赖。不过，由于 Java 注解的一些限制加之某些 MyBatis 映射的复杂性，XML 映射对于大多数高级映射（比如：嵌套 Join 映射）来说仍然是必须的。有鉴于此，如果存在一个对等的 XML 配置文件的话，MyBatis 会自动查找并加载它（这种情况下，BlogMapper.xml 将会基于类路径和 BlogMapper.class 的类名被加载进来）。具体细节稍后讨论。

纯 Java 构建方式的适用场景：

- 配置来源本身是代码（多租户动态数据源、按环境拼装属性）。
- 单元测试中快速搭建一个最小配置，避免依赖 XML 资源文件。
- 需要在运行时编程式注册映射器。

## 五、从 SqlSessionFactory 中获取 SqlSession

既然有了 SqlSessionFactory，顾名思义，我们就可以从中获得 SqlSession 的实例了。SqlSession 完全包含了面向数据库执行 SQL 命令所需的所有方法。你可以通过 SqlSession 实例来直接执行已映射的 SQL 语句。例如：

```java
SqlSession session = sqlSessionFactory.openSession();
try {
  Blog blog = (Blog) session.selectOne("org.mybatis.example.BlogMapper.selectBlog", 101);
} finally {
  session.close();
}
```

诚然这种方式能够正常工作，并且对于使用旧版本 MyBatis 的用户来说也比较熟悉，不过现在有了一种更直白的方式。使用对于给定语句能够合理描述参数和返回值的接口（比如说 BlogMapper.class），你现在不但可以执行更清晰和类型安全的代码，而且还不用担心易错的字符串字面值以及强制类型转换。

例如：

```java
SqlSession session = sqlSessionFactory.openSession();
try {
  BlogMapper mapper = session.getMapper(BlogMapper.class);
  Blog blog = mapper.selectBlog(101);
} finally {
  session.close();
}
```

现在我们来探究一下这里到底是怎么执行的。

`getMapper` 返回的是 JDK 动态代理对象：MyBatis 根据接口方法名（`selectBlog`）在 `Configuration` 中找到 `namespace + id` 相同的 MappedStatement，再根据方法签名决定调用 `selectOne`/`selectList`/`insert`/`update`/`delete` 中的哪一个。**方法名必须与 XML 中语句的 id 一致**，这是接口绑定的唯一契约。

```mermaid
sequenceDiagram
    participant C as 业务代码
    participant S as SqlSession
    participant P as Mapper 代理对象
    participant CF as Configuration
    participant E as Executor
    participant DB as 数据库
    C->>S: session.getMapper(BlogMapper.class)
    S->>P: 生成 JDK 动态代理（实现 BlogMapper 接口）
    S-->>C: 返回代理实例
    C->>P: mapper.selectBlog(101)
    P->>CF: 按 "全限定名.方法名" 查 MappedStatement
    CF-->>P: 命中 namespace=BlogMapper, id=selectBlog
    P->>E: 按返回类型选择 selectOne / selectList
    E->>DB: PreparedStatement 预编译 + 绑定参数 101
    DB-->>E: ResultSet
    E-->>P: 映射成 Blog 对象（走一级缓存）
    P-->>C: 返回 Blog
```

图解说明：

- 代理对象里**没有任何 SQL**，它只是一个「跳板」：拦截方法调用 → 拼出 `namespace + id` → 去 `Configuration` 查语句。
- 查不到就抛 `BindingException`，这就是 `namespace` 或方法名写错时的典型报错。
- 返回类型决定走 `selectOne` 还是 `selectList`；返回 `List` 时 XML 里的 `resultType` 要写**元素类型**而不是 `List`。

## 六、探究已映射的 SQL 语句

现在，或许你很想知道 SqlSession 和 Mapper 到底执行了什么操作，而 SQL 语句映射是个相当大的话题，可能会占去文档的大部分篇幅。不过为了让你能够了解个大概，这里会给出几个例子。

### 6.1 XML 方式定义

在上面提到的两个例子中，一个语句应该是通过 XML 定义，而另外一个则是通过注解定义。先看 XML 定义这个，事实上 MyBatis 提供的全部特性可以利用基于 XML 的映射语言来实现，这使得 MyBatis 在过去的数年间得以流行。如果你以前用过 MyBatis，这个概念应该会比较熟悉。不过 XML 映射文件已经有了很多的改进，随着文档的进行会愈发清晰。这里给出一个基于 XML 映射语句的示例，它应该可以满足上述示例中 SqlSession 的调用。

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="org.mybatis.example.BlogMapper">
  <select id="selectBlog" resultType="Blog">
    select * from Blog where id = #{id}
  </select>
</mapper>
```

对于这个简单的例子来说似乎有点小题大做了，但实际上它是非常轻量级的。在一个 XML 映射文件中，你想定义多少个映射语句都是可以的，这样下来，XML 头部和文档类型声明占去的部分就显得微不足道了。文件的剩余部分具有很好的自解释性。在命名空间「org.mybatis.example.BlogMapper」中定义了一个名为「selectBlog」的映射语句，这样它就允许你使用指定的完全限定名「org.mybatis.example.BlogMapper.selectBlog」来调用映射语句，就像上面的例子中做的那样：

```java
Blog blog = (Blog) session.selectOne("org.mybatis.example.BlogMapper.selectBlog", 101);
```

你可能注意到这和使用完全限定名调用 Java 对象的方法是相似的，之所以这样做是有原因的。这个命名可以直接映射到在命名空间中同名的 Mapper 类，并将已映射的 select 语句中的名字、参数和返回类型匹配成方法。这样你就可以像上面那样很容易地调用这个对应 Mapper 接口的方法。不过让我们再看一遍下面的例子：

```java
BlogMapper mapper = session.getMapper(BlogMapper.class);
Blog blog = mapper.selectBlog(101);
```

第二种方法有很多优势，首先它不是基于字符串常量的，就会更安全；其次，如果你的 IDE 有代码补全功能，那么你可以在有了已映射 SQL 语句的基础之上利用这个功能。

### 6.2 命名空间（Namespaces）

**提示：命名空间的一点注释。** 命名空间（Namespaces）在之前版本的 MyBatis 中是可选的，这样容易引起混淆因此毫无益处。现在命名空间则是必须的，且意于简单地用更长的完全限定名来隔离语句。

命名空间使得你所见到的接口绑定成为可能，尽管你觉得这些东西未必用得上，你还是应该遵循这里的规定以防哪天你改变了主意。出于长远考虑，使用命名空间，并将它置于合适的 Java 包命名空间之下，你将拥有一份更加整洁的代码并提高了 MyBatis 的可用性。

命名解析：为了减少输入量，MyBatis 对所有的命名配置元素（包括语句，结果映射，缓存等）使用了如下的命名解析规则。

- 完全限定名（比如「com.mypackage.MyMapper.selectAllThings」）将被直接查找并且找到即用。
- 短名称（比如「selectAllThings」）如果全局唯一也可以作为一个单独的引用。如果不唯一，有两个或两个以上的相同名称（比如「com.foo.selectAllThings」和「com.bar.selectAllThings」），那么使用时就会收到错误报告说短名称是不唯一的，这种情况下就必须使用完全限定名。

### 6.3 注解方式定义

对于像 BlogMapper 这样的映射器类（Mapper class）来说，还有另一招来处理。它们的映射的语句可以不需要用 XML 来做，取而代之的是可以使用 Java 注解。比如，上面的 XML 示例可被替换如下：

```java
package org.mybatis.example;

public interface BlogMapper {
  @Select("SELECT * FROM blog WHERE id = #{id}")
  Blog selectBlog(int id);
}
```

对于简单语句来说，注解使代码显得更加简洁，然而 Java 注解对于稍微复杂的语句就会力不从心并且会显得更加混乱。因此，如果你需要做很复杂的事情，那么最好使用 XML 来映射语句。

选择何种方式以及映射语句的定义的一致性对你来说有多重要这些完全取决于你和你的团队。换句话说，永远不要拘泥于一种方式，你可以很轻松的在基于注解和 XML 的语句映射方式间自由移植和切换。

两种方式对比：

| 维度 | XML 映射 | 注解映射 |
| --- | --- | --- |
| 复杂 SQL（动态 SQL、嵌套映射） | 友好，可读性高 | 受限，字符串拼接可读性差 |
| 简单 CRUD | 稍显冗余 | 简洁 |
| 与接口的距离 | 需跨文件对照 | 就在方法上 |
| 动态 SQL | `<if>`/`<foreach>`/`<choose>` 完整支持 | 需借助 `<script>` 或 `@SelectProvider` |

工程实践常见做法：统一使用 XML（便于 SQL 审查与集中维护），或在简单项目里混用——简单查询用注解，复杂查询用 XML。

## 七、作用域（Scope）和生命周期

理解我们目前已经讨论过的不同作用域和生命周期类是至关重要的，因为错误的使用会导致非常严重的并发问题。

**提示：对象生命周期和依赖注入框架。** 依赖注入框架可以创建线程安全的、基于事务的 SqlSession 和映射器（mapper）并将它们直接注入到你的 bean 中，因此可以直接忽略它们的生命周期。如果对如何通过依赖注入框架来使用 MyBatis 感兴趣可以研究一下 MyBatis-Spring 或 MyBatis-Guice 两个子项目。

### 7.1 SqlSessionFactoryBuilder

这个类可以被实例化、使用和丢弃，一旦创建了 SqlSessionFactory，就不再需要它了。因此 SqlSessionFactoryBuilder 实例的最佳作用域是方法作用域（也就是局部方法变量）。你可以重用 SqlSessionFactoryBuilder 来创建多个 SqlSessionFactory 实例，但是最好还是不要让其一直存在以保证所有的 XML 解析资源开放给更重要的事情。

### 7.2 SqlSessionFactory

SqlSessionFactory 一旦被创建就应该在应用的运行期间一直存在，没有任何理由对它进行清除或重建。使用 SqlSessionFactory 的最佳实践是在应用运行期间不要重复创建多次，多次重建 SqlSessionFactory 被视为一种代码「坏味道（bad smell）」。因此 SqlSessionFactory 的最佳作用域是应用作用域。有很多方法可以做到，最简单的就是使用单例模式或者静态单例模式。

### 7.3 SqlSession

每个线程都应该有它自己的 SqlSession 实例。SqlSession 的实例不是线程安全的，因此是不能被共享的，所以它的最佳的作用域是请求或方法作用域。绝对不能将 SqlSession 实例的引用放在一个类的静态域，甚至一个类的实例变量也不行。也绝不能将 SqlSession 实例的引用放在任何类型的管理作用域中，比如 Servlet 架构中的 HttpSession。如果你现在正在使用一种 Web 框架，要考虑 SqlSession 放在一个和 HTTP 请求对象相似的作用域中。换句话说，每次收到的 HTTP 请求，就可以打开一个 SqlSession，返回一个响应，就关闭它。这个关闭操作是很重要的，你应该把这个关闭操作放到 finally 块中以确保每次都能执行关闭。下面的示例就是一个确保 SqlSession 关闭的标准模式：

```java
SqlSession session = sqlSessionFactory.openSession();
try {
  // do work
} finally {
  session.close();
}
```

在你的所有的代码中一致性地使用这种模式来保证所有数据库资源都能被正确地关闭。

```mermaid
stateDiagram-v2
    [*] --> 已创建: sqlSessionFactory.openSession()
    已创建 --> 查询中: selectOne / selectList / Mapper 方法
    查询中 --> 查询中: 同一会话内相同 SQL+参数命中一级缓存
    查询中 --> 变更中: insert / update / delete
    变更中 --> 待提交: 执行成功（autoCommit=false）
    待提交 --> 已提交: session.commit()
    待提交 --> 已回滚: session.rollback()
    查询中 --> 已关闭: session.close()（try-with-resources 自动触发）
    已提交 --> 已关闭: session.close()
    已回滚 --> 已关闭: session.close()
    已关闭 --> [*]: 连接归还连接池
    note right of 待提交
      忘记 commit 就 close
      → 写操作被静默回滚
    end note
```

图解说明：

- 一个 `SqlSession` 就是一次「事务边界 + 一级缓存边界」：跨会话的写操作彼此看不见，除非提交。
- `openSession()` 默认 `autoCommit=false`，写完必须 `commit()`；用 try-with-resources 只能保证 `close()`，不能保证提交。
- 一级缓存是会话级的：同一会话内相同 SQL + 相同参数会直接返回缓存对象，因此「改了数据却读到旧值」往往是会话没关或没提交。

补充：关于事务与提交。`openSession()` 默认不自动提交（autoCommit=false），执行完 insert/update/delete 必须显式 `session.commit()`，否则关闭时会回滚。`openSession(true)` 表示自动提交。`SqlSession` 内部持有一级缓存（本地缓存），同一个会话内相同 SQL + 相同参数会直接命中缓存，所以**跨会话的数据可见性问题**常由「忘记 commit」或「在别的会话改了数据」引起。

## 八、映射器实例（Mapper Instances）

```text
作用域阶梯（越往下生命周期越短、越不该被缓存）

  应用级 Application  ──  SqlSessionFactory
        │                全进程只建一次，重复构建 = 坏味道
        ▼
  请求级 Request      ──  SqlSession
        │                线程不安全，禁止放进静态/成员变量、HttpSession
        ▼
  方法级 Method       ──  Mapper 代理对象
        │                随用随取，无需显式关闭
        ▼
  一次性 One-shot     ──  SqlSessionFactoryBuilder
                         建完 Factory 即可丢弃，别长期持有

  违反代价：轻则连接泄漏、脏读；重则高并发下结果串号、连接被并发占用
```

图解说明：

- 阶梯每往下一层，生命周期更短、线程安全要求更宽松；越往上越必须做成单例。
- 最常见的错误是把 `SqlSession` 或 Mapper 存成成员变量——`SqlSession` **不是线程安全的**，多线程共享会直接导致数据错乱。
- 交给依赖注入框架（MyBatis-Spring）托管时，这些边界由容器保证，业务代码可以不管，但理解它有助于排查事务与缓存问题。

映射器是一个你创建来绑定你映射的语句的接口。映射器接口的实例是从 SqlSession 中获得的。因此从技术层面讲，任何映射器实例的最大作用域是和请求它们的 SqlSession 相同的。尽管如此，映射器实例的最佳作用域是方法作用域。也就是说，映射器实例应该在调用它们的方法中被请求，用过之后即可废弃。并不需要显式地关闭映射器实例，尽管在整个请求作用域（request scope）保持映射器实例也不会有什么问题，但是很快你会发现，像 SqlSession 一样，在这个作用域上管理太多的资源的话会难于控制。所以要保持简单，最好把映射器放在方法作用域（method scope）内。下面的示例就展示了这个实践：

```java
SqlSession session = sqlSessionFactory.openSession();
try {
  BlogMapper mapper = session.getMapper(BlogMapper.class);
  // do work
} finally {
  session.close();
}
```

## 九、典型完整示例

把前面的片段串成一个可运行的最小程序（省略 import 与包名）：

```java
// 1. 应用启动时构建一次 SqlSessionFactory（建议放在静态初始化或 IoC 容器里）
public class MyBatisDemo {
  private static final SqlSessionFactory FACTORY;

  static {
    try (InputStream in = Resources.getResourceAsStream("mybatis-config.xml")) {
      FACTORY = new SqlSessionFactoryBuilder().build(in);
    } catch (IOException e) {
      throw new ExceptionInInitializerError(e);
    }
  }

  public static void main(String[] args) {
    // 2. 每次请求/方法内打开一个 SqlSession
    try (SqlSession session = FACTORY.openSession()) {
      BlogMapper mapper = session.getMapper(BlogMapper.class);

      // 3. 查询
      Blog blog = mapper.selectBlog(101);
      System.out.println(blog.getTitle());

      // 4. 变更后必须提交
      Blog newBlog = new Blog();
      newBlog.setTitle("Hello MyBatis");
      mapper.insertBlog(newBlog);
      session.commit();
      // 自增主键已回填
      System.out.println("生成主键 = " + newBlog.getId());
    } // try-with-resources 自动 close()
  }
}
```

配套 Mapper 接口：

```java
package org.mybatis.example;

public interface BlogMapper {
  Blog selectBlog(int id);
  int insertBlog(Blog blog);
}
```

对应 mapper XML：

```xml
<mapper namespace="org.mybatis.example.BlogMapper">
  <select id="selectBlog" parameterType="int" resultType="Blog">
    select * from Blog where id = #{id}
  </select>

  <insert id="insertBlog" useGeneratedKeys="true" keyProperty="id">
    insert into Blog (title) values (#{title})
  </insert>
</mapper>
```

运行结果预期：先打印 id=101 的博客标题；再打印新插入记录的自增主键。控制台日志（开启 DEBUG 级别）会输出形如 `Preparing: select * from Blog where id = ?` 与 `Parameters: 101(Integer)` 两行——这正是 MyBatis「预编译 + 参数绑定」的可观测证据。

## 十、常见问题与注意事项

1. **`SqlSession` 未关闭 / 未提交**：忘记 `close()` 会导致连接泄漏；忘记 `commit()` 会让写操作静默丢失。优先使用 try-with-resources。
2. **把 `SqlSession` 或 Mapper 存进成员变量/静态变量**：线程不安全，高并发下会出现结果串号、连接被并发使用等问题。
3. **重复构建 `SqlSessionFactory`**：每次构建都要重新解析全部 XML，耗时且浪费连接池，应做成单例。
4. **`namespace` 与接口全限定名不一致**：`getMapper` 找不到对应语句，抛 `BindingException`。务必保持一致。
5. **方法名与语句 id 不一致**：同样抛 `BindingException`，且 IDE 不会提示——这是注解与 XML 分离带来的固有成本。
6. **配置文件放在 classpath 之外**：`Resources.getResourceAsStream` 找不到资源返回 null，后续报空指针；注意 Maven 下 `src/main/resources` 才是 classpath 根。
7. **`resultType` 写集合类型**：应写元素类型而不是 `List`；接口方法返回 `List<User>` 时 XML 里写 `resultType="User"`。
8. **DTD 校验导致联网失败**：DOCTYPE 中的 DTD 地址若无法访问，可能导致解析报错或变慢。MyBatis 通常先按本地 classpath 中的 DTD 解析（内置实体解析器），但仍建议保持 XML 声明与所用版本一致。
9. **`parameterType` 省略**：多数场景可省略，由 TypeHandler 推断；但当参数是 `Map` 且某属性为 null 时，应显式声明 `jdbcType`。
10. **不要在 XML 中写 `useGeneratedKeys` 却忘了 `keyProperty`**：主键不会回填到对象上，代码里读到的是默认值。

## 十一、小结

```mermaid
flowchart TD
    A["getMapper / 调用方法报 BindingException"] --> B{"namespace 与接口全限定名<br/>完全一致?"}
    B -->|否| C["改 mapper XML 的 namespace"]
    B -->|是| D{"方法名与语句 id 一致?"}
    D -->|否| E["改 id 或方法名<br/>（IDE 不会提示，需人工核对）"}
    D -->|是| F{"mapper 是否已注册到<br/>config 的 mappers?"}
    F -->|否| G["补 resource / class / package 注册"]
    F -->|是| H{"配置文件是否在 classpath 根?"}
    H -->|否| I["移到 src/main/resources<br/>或改 Resources 路径"]
    H -->|是| J["用 mvn help:effective-pom / 依赖树<br/>排查 mybatis 版本与冲突"]
```

图解说明：

- `BindingException` 的根因几乎总是「XML 与接口对不上」，按 namespace → id → 注册 → classpath 的顺序排查最快。
- 这类错误**编译期发现不了**（XML 不参与编译），所以把 XML 与接口放同一包、用 IDE 的 MyBatis 插件跳转能显著降低出错率。
- 注解方式（`@Select`）没有 id 契约问题，但复杂动态 SQL 又回到 XML，两者混用时务必约定好谁负责什么。

- MyBatis 是「SQL 优先」的半自动持久层框架：它消除的是 JDBC 样板代码与结果集映射，而不是 SQL 本身。
- 启动链路：`Resources` → `SqlSessionFactoryBuilder` → `SqlSessionFactory` → `SqlSession` → Mapper 代理。
- 配置文件（configuration XML）负责环境、数据源、事务管理器与映射器注册；mapper XML 负责 SQL 与结果映射；二者通过 `namespace` 与接口绑定。
- 作用域口诀：**Builder 方法级、Factory 应用级、Session 请求级、Mapper 方法级**。
- 语句定义可 XML、可注解，简单用注解、复杂用 XML，随时可以互相迁移。
- 生产中建议配合依赖注入框架（MyBatis-Spring / MyBatis-Guice）托管生命周期，把会话与事务边界交给容器管理。

版本提示：MyBatis 不同版本在注解功能、配置项默认值与 `Configuration` API 上存在差异，涉及版本敏感行为时以具体版本的官方文档为准。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
