---
title: Mybatis<XML 映射配置文件>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Mybatis<XML 映射配置文件>

> **一句话**：MyBatis 把 SQL 当一等公民——SQL 你自己写，框架只替你干三件苦力活：**参数绑定**、**结果集到对象的映射**、**资源与事务管理**；mapper XML 就是这三件事的声明处。

Mybatis<XML 映射配置文件>

## 一、背景与定位

MyBatis 的真正强大在于它的映射语句，也是它的魔力所在。由于它的异常强大，映射器的 XML 文件就显得相对简单。如果拿它跟具有相同功能的 JDBC 代码进行对比，你会立即发现省掉了将近 95% 的代码。MyBatis 就是针对 SQL 构建的，并且比普通的方法做的更好。

换句话说，MyBatis 并不试图用一套对象查询语言（例如 HQL、JPQL）去屏蔽 SQL，而是把 SQL 本身当作一等公民：SQL 由你自己写、由你优化，MyBatis 只负责三件苦力活——**参数绑定**、**结果集到对象的映射**、**资源与事务管理**。因此「XML 映射配置文件」（mapper XML）就是 MyBatis 的核心资产：它既是 SQL 的存放处，也是结果映射规则的声明处。

本篇笔记按「语句定义 → 参数 → 结果映射」的顺序，系统梳理 mapper XML 中各顶级元素的用法。

## 二、SQL 映射文件的顶级元素

SQL 映射文件有很少的几个顶级元素（按照它们应该被定义的顺序）：

| 顺序 | 元素 | 说明 |
| --- | --- | --- |
| 1 | `cache` | 给定命名空间的缓存配置。 |
| 2 | `cache-ref` | 其他命名空间缓存配置的引用。 |
| 3 | `resultMap` | 是最复杂也是最强大的元素，用来描述如何从数据库结果集中来加载对象。 |
| 4 | `sql` | 可被其他语句引用的可重用语句块。 |
| 5 | `insert` | 映射插入语句。 |
| 6 | `update` | 映射更新语句。 |
| 7 | `delete` | 映射删除语句。 |
| 8 | `select` | 映射查询语句。 |

注意「顺序」这件事是有约束力的：`resultMap`、`sql` 等被引用的元素必须出现在引用它们的语句之前，否则 MyBatis 在解析 XML 阶段就会报「引用不到」的错（不同版本对同一文件内前向引用的容忍度不同，为稳妥起见始终按上表顺序书写）。一个 mapper 文件只有一个 `mapper` 根元素，`namespace` 属性是必填的，命名规则见后文「常见问题」。

标签关系脑图（谁定义、谁引用、谁嵌套谁）：

```mermaid
mindmap
  root((mapper XML))
    根元素 mapper
      namespace 必填 唯一
      引用规则 被引用者先定义
    缓存
      cache 本命名空间二级缓存
      cache-ref 引用别的命名空间
    结果映射
      resultMap
        constructor / idArg / arg
        id 主键列 去重关键
        result 普通列
        association 一对一
        collection 一对多
        discriminator / case 多态
    可复用片段
      sql 定义片段
      include 引用 refid
        property 解析期替换
    语句
      select
        resultType 简单自动映射
        resultMap 复杂映射
      insert
        useGeneratedKeys + keyProperty
        selectKey
          order BEFORE / AFTER
      update
      delete
    动态 SQL
      if / choose-when-otherwise
      where / set / trim
      foreach 批量
      bind
    参数写法
      #{} 预编译占位符 安全
      ${} 字符串替换 需白名单
      javaType / jdbcType / typeHandler / mode
```

图解说明：

- 整份文件只有两条主线：**定义**（`resultMap` / `sql` / `cache`）和**使用**（`select` / `insert` / `update` / `delete`），使用方必须写在定义方之后。
- 结果映射那一支是全文件最复杂的部分，`id` 子元素是嵌套去重的关键，漏写就会出现重复对象。
- 动态 SQL 不是独立顶级元素，而是嵌在语句内部的子标签，用来拼 WHERE 条件和批量 VALUES。
- 参数写法只有两种：`#{}` 走预编译（默认首选），`${}` 走文本替换（只用于表名/列名等标识符，且必须白名单）。

## 三、select：查询语句

### 3.1 为什么查询最重要

查询语句是 MyBatis 中最常用的元素之一，光能把数据存到数据库中价值并不大，如果还能重新取出来才有用，多数应用也都是查询比修改要频繁。对每个插入、更新或删除操作，通常对应多个查询操作。这是 MyBatis 的基本原则之一，也是将焦点和努力放到查询和结果映射的原因。

简单查询的 `select` 元素是非常简单的。比如：

```xml
<select id="selectPerson" parameterType="int" resultType="hashmap">
  SELECT * FROM PERSON WHERE ID = #{id}
</select>
```

这个语句被称作 `selectPerson`，接受一个 int（或 Integer）类型的参数，并返回一个 HashMap 类型的对象，其中的键是列名，值便是结果行中的对应值。

### 3.2 `#{id}` 到底做了什么

**注意参数符号：`#{id}`。** 这就告诉 MyBatis 创建一个预处理语句参数，通过 JDBC，这样的一个参数在 SQL 中会由一个「?」来标识，并被传递到一个新的预处理语句中，就像这样：

```java
// Similar JDBC code, NOT MyBatis…
String selectPerson = "SELECT * FROM PERSON WHERE ID=?";
PreparedStatement ps = conn.prepareStatement(selectPerson);
ps.setInt(1, id);
```

当然，这需要很多单独的 JDBC 的代码来提取结果并将它们映射到对象中，这就是 MyBatis 节省时间的地方。我们需要深入了解参数和结果映射。

`#{}` 的价值在于：SQL 文本在 MyBatis 启动时被解析成模板并缓存，运行期只替换占位符，因此**同一形态的 SQL 只需要数据库解析和编译一次**，既安全又能复用数据库端执行计划。

一条 mapper 语句从接口调用到返回对象的完整链路：

```mermaid
sequenceDiagram
    participant A as 业务代码
    participant P as Mapper 代理
    participant S as SqlSession
    participant E as Executor
    participant H as TypeHandler
    participant D as JDBC / 数据库
    A->>P: userMapper.selectPerson(1)
    P->>S: 按 namespace + id 找到 MappedStatement
    S->>E: 交给 Executor 执行
    E->>E: 先查一级缓存（SqlSession 级）
    E->>E: 动态 SQL 求值（if/foreach）拼出最终 SQL
    E->>H: 参数对象 → JDBC 类型（javaType/jdbcType）
    H->>D: PreparedStatement 绑定 ? 参数
    D-->>H: 返回 ResultSet
    H->>E: 按 resultType / resultMap 逐行映射成对象
    E->>E: 写回一级缓存，按 useCache 决定是否进二级缓存
    E-->>S: 返回对象 / List
    S-->>P: 提交 / 关闭（事务边界）
    P-->>A: 结果对象
```

图解说明：

- 入口是**Mapper 接口的动态代理**：方法名对应 XML 里的 `id`，接口全限定名对应 `namespace`，两者必须一致。
- 「解析」与「执行」是分离的：XML 在启动时被解析成 `MappedStatement` 并缓存，运行期只做参数绑定和结果映射，所以拼 SQL 的开销不在每次调用上。
- 参数和结果都靠 **TypeHandler** 转换：Java 类型 → JDBC 类型（`setXxx`），JDBC 类型 → Java 类型（`getXxx`），自定义类型处理也插在这一环。
- 缓存分两级：一级缓存绑定 SqlSession（默认开启、随会话结束失效），二级缓存是命名空间级（需显式配 `<cache>`，跨会话共享）。

### 3.3 select 元素的全部属性

select 元素有很多属性允许你配置，来决定每条语句的作用细节。

```xml
<select
  id="selectPerson"
  parameterType="int"
  parameterMap="deprecated"
  resultType="hashmap"
  resultMap="personResultMap"
  flushCache="false"
  useCache="true"
  timeout="10000"
  fetchSize="256"
  statementType="PREPARED"
  resultSetType="FORWARD_ONLY">
```

Select Attributes：

| 属性 | 描述 |
| --- | --- |
| `id` | 在命名空间中唯一的标识符，可以被用来引用这条语句。 |
| `parameterType` | 将会传入这条语句的参数类的完全限定名或别名。这个属性是可选的，因为 MyBatis 可以通过 TypeHandler 推断出具体传入语句的参数，默认值为 unset。 |
| `resultType` | 从这条语句中返回的期望类型的类的完全限定名或别名。注意如果是集合情形，那应该是集合可以包含的类型，而不能是集合本身。使用 `resultType` 或 `resultMap`，但不能同时使用。 |
| `resultMap` | 外部 resultMap 的命名引用。结果集的映射是 MyBatis 最强大的特性，对其有一个很好的理解的话，许多复杂的映射情形都能迎刃而解。使用 `resultMap` 或 `resultType`，但不能同时使用。 |
| `flushCache` | 将其设置为 true，任何时候只要语句被调用，都会导致本地缓存和二级缓存都被清空，默认值：false。 |
| `useCache` | 将其设置为 true，将会导致本条语句的结果被二级缓存，默认值：对 select 元素为 true。（原笔记此处写作 `userCache`，属笔误，属性名以 `useCache` 为准。） |
| `timeout` | 这个设置是在抛出异常之前，驱动程序等待数据库返回请求结果的秒数。默认值为 unset（依赖驱动）。 |
| `fetchSize` | 这是尝试影响驱动程序每次批量返回的结果行数和这个设置相等。默认值为 unset（依赖驱动）。 |
| `statementType` | STATEMENT，PREPARED 或 CALLABLE 的一个。这会让 MyBatis 分别使用 Statement，PreparedStatement 或 CallableStatement，默认值：PREPARED。 |
| `resultSetType` | FORWARD_ONLY，SCROLL_SENSITIVE 或 SCROLL_INSENSITIVE 中的一个，默认值为 unset（依赖驱动）。 |
| `databaseId` | 如果配置了 databaseIdProvider，MyBatis 会加载所有的不带 databaseId 或匹配当前 databaseId 的语句；如果带或者不带的语句都有，则不带的会被忽略。 |
| `resultOrdered` | 这个设置仅针对嵌套结果 select 语句适用：如果为 true，就是假设包含了嵌套结果集或是分组了，这样的话当返回一个主结果行的时候，就不会发生有对前面结果集的引用的情况。这就使得在获取嵌套的结果集的时候不至于导致内存不够用。默认值：false。 |
| `resultSets` | 这个设置仅对多结果集的情况适用，它将列出语句执行后返回的结果集并每个结果集给一个名称，名称是逗号分隔的。 |

补充理解要点：

- `parameterMap` 是历史遗留属性，官方文档标注为 deprecated，新代码不要使用，改用 `parameterType` 加内联 `jdbcType`。
- `resultType` 与 `resultMap` **互斥**。写集合返回时，`resultType` 填的是元素类型（例如 `User`），MyBatis 在接口方法返回 `List<User>` 时会自动包装成列表，不要写成 `java.util.List`。
- `fetchSize` 只是一个「建议」，驱动是否采纳与实现相关（MySQL 驱动需要配合 `useCursorFetch` 之类的连接参数才真正生效，具体以驱动与版本为准）。
- `timeout` 的单位在官方文档中表述为「秒」，但其实际透传给 JDBC `Statement.setQueryTimeout()`，而后者同样是秒，语义一致。

## 四、insert、update 和 delete

### 4.1 三者的属性骨架

数据变更语句 insert，update 和 delete 的实现非常接近：

```xml
<insert
  id="insertAuthor"
  parameterType="domain.blog.Author"
  flushCache="true"
  statementType="PREPARED"
  keyProperty=""
  keyColumn=""
  useGeneratedKeys=""
  timeout="20">

<update
  id="updateAuthor"
  parameterType="domain.blog.Author"
  flushCache="true"
  statementType="PREPARED"
  timeout="20">

<delete
  id="deleteAuthor"
  parameterType="domain.blog.Author"
  flushCache="true"
  statementType="PREPARED"
  timeout="20">
```

Insert, Update, Delete's Attributes：

| 属性 | 描述 |
| --- | --- |
| `id` | 命名空间中的唯一标识符，可被用来代表这条语句。 |
| `parameterType` | 将要传入语句的参数的完全限定类名或别名。这个属性是可选的，因为 MyBatis 可以通过 TypeHandler 推断出具体传入语句的参数，默认值为 unset。 |
| `flushCache` | 将其设置为 true，任何时候只要语句被调用，都会导致本地缓存和二级缓存都会被清空，默认值：true（对应插入、更新和删除语句）。 |
| `timeout` | 这个设置是在抛出异常之前，驱动程序等待数据库返回请求结果的秒数。默认值为 unset（依赖驱动）。 |
| `statementType` | STATEMENT，PREPARED 或 CALLABLE 的一个。这会让 MyBatis 分别使用 Statement，PreparedStatement 或 CallableStatement，默认值：PREPARED。 |
| `useGeneratedKeys` | （仅对 insert 和 update 有用）这会令 MyBatis 使用 JDBC 的 getGeneratedKeys 方法来取出由数据库内部生成的主键（比如：像 MySQL 和 SQL Server 这样的关系数据库管理系统的自动递增字段），默认值：false。 |
| `keyProperty` | （仅对 insert 和 update 有用）唯一标记一个属性，MyBatis 会通过 getGeneratedKeys 的返回值或者通过 insert 语句的 selectKey 子元素设置它的键值，默认：unset。如果希望得到多个生成的列，也可以是逗号分隔的属性名称列表。 |
| `keyColumn` | （仅对 insert 和 update 有用）通过生成的键值设置表中的列名，这个设置仅在某些数据库（像 PostgreSQL）是必须的，当主键列不是表中的第一列的时候需要设置。如果希望得到多个生成的列，也可以是逗号分隔的属性名称列表。 |
| `databaseId` | 如果配置了 databaseIdProvider，MyBatis 会加载所有的不带 databaseId 或匹配当前 databaseId 的语句；如果带或者不带的语句都有，则不带的会被忽略。 |

注意 `flushCache` 的默认值与 select 相反：变更语句默认为 true，即任何写操作都会让二级缓存失效，避免读到脏数据。

### 4.2 基础示例

下面就是 insert，update 和 delete 语句的实例：

```xml
<insert id="insertAuthor">
  insert into Author (id,username,password,email,bio)
  values (#{id},#{username},#{password},#{email},#{bio})
</insert>

<update id="updateAuthor">
  update Author set
    username = #{username},
    password = #{password},
    email = #{email},
    bio = #{bio}
  where id = #{id}
</update>

<delete id="deleteAuthor">
  delete from Author where id = #{id}
</delete>
```

三个变更语句在接口层分别对应 `int`（受影响行数）返回值，也可以声明为 `boolean`（受影响行数大于 0 即 true）或 `void`，MyBatis 会做适配。

### 4.3 主键回填：useGeneratedKeys

如前所述，插入语句的配置规则更加丰富，在插入语句里面有一些额外的属性和子元素用来处理主键的生成，而且有多种生成方式。

首先，如果你的数据库支持自动生成主键的字段（比如 MySQL 和 SQL Server），那么你可以设置 `useGeneratedKeys="true"`，然后再把 `keyProperty` 设置到目标属性上就 OK 了。例如，如果上面的 Author 表已经对 id 使用了自动生成的列类型，那么语句可以修改为：

```xml
<insert id="insertAuthor" useGeneratedKeys="true"
    keyProperty="id">
  insert into Author (username,password,email,bio)
  values (#{username},#{password},#{email},#{bio})
</insert>
```

执行效果：数据库生成自增主键 → JDBC `getGeneratedKeys()` 取回 → MyBatis 把值写回传入的 `Author` 对象的 `id` 字段。于是 Java 代码在 `mapper.insertAuthor(author)` 之后可以直接读取 `author.getId()`，无需再查一次库。

如果你的数据库还支持多行插入，你也可以传入一个 Authors 数组或集合，并返回自动生成的主键。

```xml
<insert id="insertAuthor" useGeneratedKeys="true"
    keyProperty="id">
  insert into Author (username, password, email, bio) values
  <foreach item="item" collection="list" separator=",">
    (#{item.username}, #{item.password}, #{item.email}, #{item.bio})
  </foreach>
</insert>
```

多行插入时 `keyProperty` 仍然写外层属性名（这里是 `id`），MyBatis 会按顺序把每一行生成的主键回填到集合中对应元素的属性里。`foreach` 的 `collection` 取值约定：当方法只有一个参数且类型是 `List` 时写 `list`，是数组时写 `array`，多参数时建议用 `@Param` 显式命名（以具体版本与用法为准）。

### 4.4 主键回填：selectKey

对于不支持自动生成类型的数据库或可能不支持自动生成主键的 JDBC 驱动，MyBatis 有另外一种方法来生成主键。

这里有一个简单（甚至很傻）的示例，它可以生成一个随机 ID（你最好不要这么做，但这里展示了 MyBatis 处理问题的灵活性及其所关心的广度）：

```xml
<insert id="insertAuthor">
  <selectKey keyProperty="id" resultType="int" order="BEFORE">
    select CAST(RANDOM()*1000000 as INTEGER) a from SYSIBM.SYSDUMMY1
  </selectKey>
  insert into Author
    (id, username, password, email,bio, favourite_section)
  values
    (#{id}, #{username}, #{password}, #{email}, #{bio}, #{favouriteSection,jdbcType=VARCHAR})
</insert>
```

在上面的示例中，selectKey 元素将会首先运行，Author 的 id 会被设置，然后插入语句会被调用。这给你了一个和数据库中来处理自动生成的主键类似的行为，避免了使 Java 代码变得复杂。

selectKey 元素描述如下：

```xml
<selectKey
  keyProperty="id"
  resultType="int"
  order="BEFORE"
  statementType="PREPARED">
```

selectKey Attributes：

| 属性 | 描述 |
| --- | --- |
| `keyProperty` | selectKey 语句结果应该被设置的目标属性。如果希望得到多个生成的列，也可以是逗号分隔的属性名称列表。 |
| `keyColumn` | 匹配属性的返回结果集中的列名称。如果希望得到多个生成的列，也可以是逗号分隔的属性名称列表。 |
| `resultType` | 结果的类型。MyBatis 通常可以推算出来，但是为了更加确定写上也不会有什么问题。MyBatis 允许任何简单类型用作主键的类型，包括字符串。如果希望作用于多个生成的列，则可以使用一个包含期望属性的 Object 或一个 Map。 |
| `order` | 这可以被设置为 BEFORE 或 AFTER。如果设置为 BEFORE，那么它会首先选择主键，设置 keyProperty 然后执行插入语句。如果设置为 AFTER，那么先执行插入语句，然后是 selectKey 元素 —— 这和像 Oracle 的数据库相似，在插入语句内部可能有嵌入索引调用。 |
| `statementType` | 与前面相同，MyBatis 支持 STATEMENT，PREPARED 和 CALLABLE 语句的映射类型，分别代表 PreparedStatement 和 CallableStatement 类型。 |

典型场景：Oracle 序列取号用 `order="BEFORE"` + `select seq.nextval from dual`；MySQL 用 `order="AFTER"` + `select last_insert_id()`（不过 MySQL 更推荐直接用 `useGeneratedKeys`）。注意 `selectKey` 的 SQL 会作为独立语句执行，因此如果放在事务外或连接池配置不当，可能与主语句不在同一连接上——默认情况下 MyBatis 在同一个 SqlSession 内复用同一连接，一般无需担心。

两种主键回填方式的选择：

```mermaid
flowchart TD
    A[插入后需要拿到主键] --> B{数据库/驱动支持自增主键吗?}
    B -->|支持 MySQL / SQL Server| C[useGeneratedKeys=true<br/>keyProperty=id]
    C --> C1[insert 执行 → JDBC getGeneratedKeys<br/>→ 回填到参数对象属性]
    B -->|不支持 Oracle 序列等| D[selectKey]
    D --> E{主键在插入前还是插入后确定?}
    E -->|之前 序列取号| F["order=BEFORE<br/>select seq.nextval from dual"]
    E -->|之后 取回自增值| G["order=AFTER<br/>select last_insert_id()"]
    F --> H[先执行 selectKey → 写入 keyProperty → 再执行 insert]
    G --> I[先执行 insert → 再执行 selectKey → 写入 keyProperty]
    C1 --> J[Java 侧直接 author.getId 即可]
    H --> J
    I --> J
```

图解说明：

- `useGeneratedKeys` 依赖数据库与驱动的自增能力，一次往返搞定，是首选；`selectKey` 是通用兜底，但会**多发一条 SQL**。
- `order` 决定执行顺序：`BEFORE` 适合序列（先取号再插入），`AFTER` 适合自增回取（先插入再查）。
- 两条路最终都把值写进**传入的参数对象**（`keyProperty` 指定的属性），所以 Java 代码不需要再查一次库。
- `selectKey` 是独立语句，务必保证它与主语句在同一 SqlSession / 事务内，否则可能落到不同连接上取到错误的值。

## 五、sql：可重用的 SQL 片段

这个元素可以被用来定义可重用的 SQL 代码段，可以包含在其他语句中。它可以被静态地（在加载参数）参数化。不同的属性值通过包含的实例变化。比如：

```xml
<sql id="userColumns"> ${alias}.id,${alias}.username,${alias}.password </sql>
```

这个 SQL 片段可以被包含在其他语句中，例如：

```xml
<select id="selectUsers" resultType="map">
  select
    <include refid="userColumns"><property name="alias" value="t1"/></include>,
    <include refid="userColumns"><property name="alias" value="t2"/></include>
  from some_table t1
    cross join some_table t2
</select>
```

属性值也可以被用在 include 元素的 refid 属性里（`<include refid="${include_target}"/>`）或 include 内部语句中（`${prefix}Table`），例如：

```xml
<sql id="sometable">
  ${prefix}Table
</sql>

<sql id="someinclude">
  from
    <include refid="${include_target}"/>
</sql>

<select id="select" resultType="map">
  select
    field1, field2, field3
  <include refid="someinclude">
    <property name="prefix" value="Some"/>
    <property name="include_target" value="sometable"/>
  </include>
</select>
```

要点理解：

- `include` 上的 `<property>` 只在**解析阶段**做文本替换，属于「加载参数」而非运行期参数，所以这里用的是 `${}` 而不是 `#{}`。
- `refid` 默认按当前命名空间解析；跨文件引用要写全限定名（`com.xxx.SomeMapper.userColumns`），或使用 `${}` 动态拼接（但要注意 `refid` 不支持运行期参数，只能是 XML 里写死或由 property 传入的字符串）。
- `sql` 片段常见用途：公共列清单、动态条件片段（配合 `if`/`where`）、分表前缀。但要克制——过度抽取会显著降低 SQL 的可读性与可调试性，SQL 报错行号会指向 mapper 文件而不是直观的位置。

## 六、参数（Parameters）

前面的所有语句中你所见到的都是简单参数的例子，实际上参数是 MyBatis 非常强大的元素，对于简单的做法，大概 90% 的情况参数都很少，比如：

```xml
<select id="selectUsers" resultType="User">
  select id, username, password
  from users
  where id = #{id}
</select>
```

上面的这个示例说明了一个非常简单的命名参数映射。参数类型被设置为 int，这样这个参数就可以被设置成任何内容。原生的类型或简单数据类型（比如整型和字符串）因为没有相关属性，它会完全用参数值来替代。然而，如果传入一个复杂的对象，行为就会有一点不同了。比如：

```xml
<insert id="insertUser" parameterType="User">
  insert into users (id, username, password)
  values (#{id}, #{username}, #{password})
</insert>
```

如果 User 类型的参数对象传递到了语句中，id、username 和 password 属性将会被查找，然后将它们的值传入预处理语句的参数中。

这点相对于向语句中传参是比较好的，而且又简单，不过参数映射的功能远不止于此。

### 6.1 指定 javaType / jdbcType / typeHandler

首先，像 MyBatis 的其他部分一样，参数也可以指定一个特殊的数据类型：

```text
#{property,javaType=int,jdbcType=NUMERIC}
```

像 MyBatis 的剩余部分一样，javaType 通常可以由参数对象确定，除非该对象是一个 HashMap。这时所使用的 TypeHandler 应该明确指明 javaType。

**注意：如果一个列允许 null 值，并且会传递值 null 的参数，就必须要指定 JDBC Type。** 阅读 `PreparedStatement.setNull()` 的 JavaDocs 文档来获取更多信息。

这条规则的实践意义：向可空列插入 null 时，若不写 `jdbcType`，部分驱动（典型如 Oracle）会抛出「无效的列类型」异常。稳妥做法是对所有可空列统一显式声明，例如 `#{remark,jdbcType=VARCHAR}`；MySQL 驱动通常能推断，但显式声明没有坏处。

为了以后定制类型处理方式，你也可以指定一个特殊的类型处理器类（或别名），比如：

```text
#{age,javaType=int,jdbcType=NUMERIC,typeHandler=MyTypeHandler}
```

尽管看起来配置变得越来越繁琐，但实际上，很少需要去设置它们。

对于数值类型，还有一个小数保留位数的设置，来确定小数点后保留的位数：

```text
#{height,javaType=double,jdbcType=NUMERIC,numericScale=2}
```

### 6.2 mode：IN / OUT / INOUT 与存储过程

最后，mode 属性允许你指定 IN，OUT 或 INOUT 参数。如果参数为 OUT 或 INOUT，参数对象属性的真实值将会被改变，就像你在获取输出参数时所期望的那样。如果 mode 为 OUT（或 INOUT），而且 jdbcType 为 CURSOR（也就是 Oracle 的 REFCURSOR），你必须指定一个 resultMap 来映射结果集 ResultMap 到参数类型。要注意这里的 javaType 属性是可选的，如果留空并且 jdbcType 是 CURSOR，它会被自动地被设为 ResultMap。

```text
#{department, mode=OUT, jdbcType=CURSOR, javaType=ResultSet, resultMap=departmentResultMap}
```

MyBatis 也支持很多高级的数据类型，比如结构体，但是当注册 out 参数时你必须告诉它语句类型名称。比如（再次提示，在实际中要像这样不能换行）：

```text
#{middleInitial, mode=OUT, jdbcType=STRUCT, jdbcTypeName=MY_TYPE, resultMap=departmentResultMap}
```

这类用法都配合 `statementType="CALLABLE"` 的存储过程调用：

```xml
<select id="callProcedure" statementType="CALLABLE" parameterType="map">
  {call my_proc(
      #{inParam, mode=IN, jdbcType=VARCHAR},
      #{outParam, mode=OUT, jdbcType=INTEGER}
  )}
</select>
```

执行完成后，`outParam` 的值会被回写到传入的 Map 中，Java 侧直接 `map.get("outParam")` 即可。

### 6.3 实践建议

尽管所有这些选项很强大，但大多时候你只须简单地指定属性名，其他的事情 MyBatis 会自己去推断，顶多要为可能为空的列指定 jdbcType。

```text
#{firstName}
#{middleInitial,jdbcType=VARCHAR}
#{lastName}
```

参数绑定在底层到底发生了什么：

```text
源码写法                          解析结果（启动期）              运行期动作
#{id}                        →  属性名 id，类型靠推断     →  TypeHandler.setParameter(ps, 1, value, jdbcType)
#{age,javaType=int,
  jdbcType=NUMERIC}          →  显式声明类型              →  ps.setInt / ps.setNull(NUMERIC)
#{height,javaType=double,
  jdbcType=NUMERIC,
  numericScale=2}            →  保留两位小数              →  ps.setBigDecimal / setDouble
#{middleInitial,
  jdbcType=VARCHAR}          →  可空列必须写 jdbcType      →  传 null 时 ps.setNull(1, VARCHAR)
#{department,mode=OUT,
  jdbcType=CURSOR,
  resultMap=...}             →  存储过程出参              →  cs.registerOutParameter(...)，执行后回写属性

  Java 对象                     MyBatis                    JDBC
 ┌──────────────┐         ┌──────────────┐        ┌──────────────────┐
 │ User {        │  读属性 │ TypeHandler  │  setXxx│ PreparedStatement│
 │   id=1,       │ ──────▶ │ javaType →   │ ─────▶ │  1: ?  ← 1       │
 │   name="tom"  │         │ jdbcType     │        │  2: ?  ← "tom"   │
 │ }             │         └──────────────┘        └──────────────────┘
 └──────────────┘            ↑ 这一环决定 null、精度、枚举、自定义类型怎么落到 JDBC
```

图解说明：

- `#{}` 里的名字是**参数对象的属性名**（或 Map 的 key、`@Param` 起的名字），不是列名；MyBatis 靠它找到值再交给 TypeHandler。
- `javaType` 基本总能推断出来，真正必须手写的是**可空列的 `jdbcType`**——传 null 时部分驱动（典型是 Oracle）会报「无效的列类型」。
- `typeHandler` 是扩展点：枚举、JSON、加密字段都靠自定义 TypeHandler 落地，业务代码无需感知。
- `mode=OUT/INOUT` 只在 `statementType="CALLABLE"` 的存储过程场景有意义，执行完会把出参回写到参数对象里。

## 七、字符串替换（`${}`）

默认情况下，使用 `#{}` 格式的语法会导致 MyBatis 创建 PreparedStatement 参数并安全地设置参数（就像使用 ? 一样）。这样做更安全，更迅速，通常也是首选做法，不过有时你就是想直接在 SQL 语句中插入一个不转义的字符串。比如，像 ORDER BY，你可以这样来使用：

```sql
ORDER BY ${columnName}
```

这里 MyBatis 不会修改或转义字符串。

**注意：用这种方式接受用户的输入，并将其用于语句中的参数是不安全的，会导致潜在的 SQL 注入攻击，因此要么不允许用户输入这些字段，要么自行转义并检验。**

工程上常见的折中做法：在 Java 侧做白名单校验，只允许列名取自一个固定的枚举集合，再把枚举值传入 `${}`，这样既保留动态排序的灵活性，又把注入面收敛为零。也可以在 SQL 中用 `CASE WHEN` 把白名单枚举映射回列名，从而完全避免 `${}`。

```xml
<!-- 危险：columnName 直接来自前端 -->
<select id="bad" resultType="map">
  select * from users order by ${columnName}
</select>

<!-- 较安全：Java 侧用枚举/白名单校验后再传入 -->
<select id="better" resultType="map">
  select * from users
  order by
  <choose>
    <when test="sort == 'name'">user_name</when>
    <when test="sort == 'age'">age</when>
    <otherwise>id</otherwise>
  </choose>
</select>
```

顺带一提：`${}` 也常用于动态表名、动态库名等无法参数化的位置，同样必须白名单化。

`#{}` 与 `${}` 在 SQL 文本上的差别（决定安全性的根本原因）：

```text
#{} —— 预编译占位符
  模板： select * from users where id = #{id}
  实际： select * from users where id = ?          ← SQL 文本固定，值走参数通道
  绑定： ps.setInt(1, 1)
  攻击者传  1 or 1=1  →  只是把「1 or 1=1」当成一个 id 值比较，注入无效
  优点： 安全 + 同一模板可复用数据库执行计划

${} —— 文本替换
  模板： select * from users order by ${columnName}
  实际： select * from users order by user_name     ← 直接拼进 SQL 文本
  攻击者传  user_name; drop table users --  →  拼出多语句，注入成立
  缺点： 不安全；每次 SQL 文本都不同，数据库要重新解析

结论：
  值（where 条件、insert 值、limit 数量）  →  一律 #{}
  标识符（表名、列名、order by 方向）    →  只能 ${}，但必须 Java 侧白名单
  白名单做法：enum 校验 → 传入；或用 <choose><when> 枚举所有合法列名
```

图解说明：

- 差别不在「写法」，而在**值是走参数通道还是拼进 SQL 文本**：前者数据库无法把它当语法解析，后者可以。
- `${}` 唯一正当的用途是**不能参数化的位置**：表名、列名、`ORDER BY` 的排序方向等，值的位置永远用 `#{}`。
- 常见误区是「我用 `${}` 只是为了动态排序，不会有事」——只要参数来自前端，注入面就等于零门槛。
- 最稳的做法是把合法取值写成 `<choose><when>` 分支，让 SQL 文本在 XML 里就固定下来，前端只能选分支。

## 八、Result Maps

resultMap 元素是 MyBatis 中最重要最强大的元素。它可以让你从 90% 的 JDBC ResultSets 数据提取代码中解放出来，并在一些情形下允许你做一些 JDBC 不支持的事情。实际上，在对复杂语句进行联合映射的时候，它很可能可以代替数千行的同等功能的代码。ResultMap 的设计思想是，简单的语句不需要明确的结果映射，而复杂一点的语句只需要描述它们的关系就行了。

### 8.1 简单映射：resultType

你已经见过简单映射语句的示例了，但没有明确的 resultMap。比如：

```xml
<select id="selectUsers" resultType="map">
  select id, username, hashedPassword
  from some_table
  where id = #{id}
</select>
```

上述语句只是简单地将所有的列映射到 HashMap 的键上，这由 resultType 属性指定。虽然在大部分情况下都够用，但是 HashMap 不是一个很好的领域模型。你的程序更可能会使用 JavaBean 或 POJO（Plain Old Java Objects，普通 Java 对象）作为领域模型。MyBatis 对两者都支持。看看下面这个 JavaBean：

```java
package com.someapp.model;

public class User {
  private int id;
  private String username;
  private String hashedPassword;

  public int getId() {
    return id;
  }
  public void setId(int id) {
    this.id = id;
  }
  public String getUsername() {
    return username;
  }
  public void setUsername(String username) {
    this.username = username;
  }
  public String getHashedPassword() {
    return hashedPassword;
  }
  public void setHashedPassword(String hashedPassword) {
    this.hashedPassword = hashedPassword;
  }
}
```

基于 JavaBean 的规范，上面这个类有 3 个属性：id、username 和 hashedPassword。这些属性会对应到 select 语句中的列名。

这样的一个 JavaBean 可以被映射到 ResultSet，就像映射到 HashMap 一样简单。

```xml
<select id="selectUsers" resultType="com.someapp.model.User">
  select id, username, hashedPassword
  from some_table
  where id = #{id}
</select>
```

类型别名是你的好帮手。使用它们，你就可以不用输入类的完全限定名称了。比如：

```xml
<!-- In mybatis-config.xml file -->
<typeAlias type="com.someapp.model.User" alias="User"/>

<!-- In SQL Mapping XML file -->
<select id="selectUsers" resultType="User">
  select id, username, hashedPassword
  from some_table
  where id = #{id}
</select>
```

这些情况下，MyBatis 会在幕后自动创建一个 ResultMap，再基于属性名来映射列到 JavaBean 的属性上。如果列名和属性名没有精确匹配，可以在 SELECT 语句中对列使用别名（这是一个基本的 SQL 特性）来匹配标签。比如：

```xml
<select id="selectUsers" resultType="User">
  select
    user_id             as "id",
    user_name           as "userName",
    hashed_password     as "hashedPassword"
  from some_table
  where id = #{id}
</select>
```

这里隐含了 MyBatis 的「自动映射」机制：列名转成驼峰属性名（是否开启取决于全局 `mapUnderscoreToCamelCase` 设置，默认关闭，以具体版本为准），能匹配就自动注入，无需逐列声明。

### 8.2 显式 resultMap

ResultMap 最优秀的地方在于，虽然你已经对它相当了解了，但是根本就不需要显式地用到他们。上面这些简单的示例根本不需要下面这些繁琐的配置。出于示范的原因，让我们来看看最后一个示例中，如果使用外部的 resultMap 会怎样，这也是解决列名不匹配的另外一种方式。

```xml
<resultMap id="userResultMap" type="User">
  <id property="id" column="user_id" />
  <result property="username" column="user_name"/>
  <result property="password" column="hashed_password"/>
</resultMap>
```

引用它的语句使用 resultMap 属性就行了（注意我们去掉了 resultType 属性）。比如：

```xml
<select id="selectUsers" resultMap="userResultMap">
  select user_id, user_name, hashed_password
  from some_table
  where id = #{id}
</select>
```

如果世界总是这么简单就好了。

两种处理列名不匹配的方式对比：

| 方式 | 优点 | 缺点 |
| --- | --- | --- |
| SQL 列别名（`as`） | 无需额外 resultMap，语句自解释 | 别名散落在各条 SQL 中，字段改名时要逐条改 |
| 显式 `resultMap` | 映射集中维护，多语句复用 | 需要额外声明，简单查询略显啰嗦 |

一般经验：单表 CRUD 且列名规整，用 `resultType`；涉及多表关联、嵌套对象、需要复用映射或构造器注入时，用 `resultMap`。

结果映射的两条路径：

```text
路径一：resultType（自动映射）
  ResultSet 行                      目标对象
 ┌───────────────────────┐        ┌──────────────────┐
 │ user_id   = 1          │        │ id = 1           │
 │ user_name = "tom"      │ ─────▶ │ userName = "tom" │
 │ hashed_password = "x"  │        │ password = "x"   │
 └───────────────────────┘        └──────────────────┘
   靠 ① SQL 写 as 别名对齐属性名
      ② 或全局 mapUnderscoreToCamelCase=true 自动把 user_name → userName
   匹配不上 → 属性保持默认值（null/0），不报错，所以「值没进来」要靠测试发现

路径二：resultMap（显式映射）
  <resultMap id="userResultMap" type="User">
    <id     property="id"       column="user_id"/>       ← 标记主键列
    <result property="username" column="user_name"/>
    <result property="password" column="hashed_password"/>
  </resultMap>
  → 映射规则集中一处，多条 SQL 复用；改字段只改一处

注意：resultType 与 resultMap 互斥，同时写会报错
```

图解说明：

- 自动映射的失败方式是**静默的**：列名对不上就是属性拿不到值，编译期和启动期都不报错，所以必须配单元测试验证。
- `resultType` 写的是**元素类型**不是集合类型：接口返回 `List<User>` 时，XML 里写 `User`。
- 显式 `resultMap` 的成本是多写一段声明，收益是映射集中、复用、可处理关联与构造器注入。
- 两者的选择标准是「列名是否规整、是否需要关联」：规整单表用 `resultType`，其余用 `resultMap`。

## 九、高级结果映射

### 9.1 问题的来源

MyBatis 创建的一个想法是：数据库不可能永远是你所想或所需的那个样子。我们希望每个数据库都具备良好的第三范式或 BCNF 范式，可惜它们不总都是这样。如果有一个独立且完美的数据库映射模式，所有应用程序都可以使用它，那就太好了，但可惜也没有。ResultMap 就是 MyBatis 对这个问题的答案。

比如，我们如何映射下面这个语句？

```xml
<!-- Very Complex Statement -->
<select id="selectBlogDetails" resultMap="detailedBlogResultMap">
  select
       B.id as blog_id,
       B.title as blog_title,
       B.author_id as blog_author_id,
       A.id as author_id,
       A.username as author_username,
       A.password as author_password,
       A.email as author_email,
       A.bio as author_bio,
       A.favourite_section as author_favourite_section,
       P.id as post_id,
       P.blog_id as post_blog_id,
       P.author_id as post_author_id,
       P.created_on as post_created_on,
       P.section as post_section,
       P.subject as post_subject,
       P.draft as draft,
       P.body as post_body,
       C.id as comment_id,
       C.post_id as comment_post_id,
       C.name as comment_name,
       C.comment as comment_text,
       T.id as tag_id,
       T.name as tag_name
  from Blog B
       left outer join Author A on B.author_id = A.id
       left outer join Post P on B.id = P.blog_id
       left outer join Comment C on P.id = C.post_id
       left outer join Post_Tag PT on PT.post_id = P.id
       left outer join Tag T on PT.tag_id = T.id
  where B.id = #{id}
</select>
```

你可能想把它映射到一个智能的对象模型，这个对象表示了一篇博客，它由某位作者所写，有很多的博文，每篇博文有零或多条的评论和标签。我们来看看下面这个完整的例子，它是一个非常复杂的 ResultMap（假设作者、博客、博文、评论和标签都是类型的别名）。不用紧张，我们会一步一步来说明。虽然它看起来令人望而生畏，但其实非常简单。

```xml
<!-- 超复杂的 Result Map -->
<resultMap id="detailedBlogResultMap" type="Blog">
  <constructor>
    <idArg column="blog_id" javaType="int"/>
  </constructor>
  <result property="title" column="blog_title"/>
  <association property="author" javaType="Author">
    <id property="id" column="author_id"/>
    <result property="username" column="author_username"/>
    <result property="password" column="author_password"/>
    <result property="email" column="author_email"/>
    <result property="bio" column="author_bio"/>
    <result property="favouriteSection" column="author_favourite_section"/>
  </association>
  <collection property="posts" ofType="Post">
    <id property="id" column="post_id"/>
    <result property="subject" column="post_subject"/>
    <association property="author" javaType="Author"/>
    <collection property="comments" ofType="Comment">
      <id property="id" column="comment_id"/>
    </collection>
    <collection property="tags" ofType="Tag" >
      <id property="id" column="tag_id"/>
    </collection>
    <discriminator javaType="int" column="draft">
      <case value="1" resultType="DraftPost"/>
    </discriminator>
  </collection>
</resultMap>
```

### 9.2 resultMap 的概念视图

resultMap 元素有很多子元素和一个值得讨论的结构。下面是 resultMap 元素的概念视图：

```text
resultMap
  · constructor  - 用于在实例化类时，注入结果到构造方法中
      · idArg    - ID 参数；标记出作为 ID 的结果可以帮助提高整体性能
      · arg      - 将被注入到构造方法的一个普通结果
  · id           – 一个 ID 结果；标记出作为 ID 的结果可以帮助提高整体性能
  · result       – 注入到字段或 JavaBean 属性的普通结果
  · association  – 一个复杂类型的关联；许多结果将包装成这种类型
      · 嵌套结果映射 – 关联可以指定为一个 resultMap 元素，或者引用一个
  · collection   – 一个复杂类型的集合
      · 嵌套结果映射 – 集合可以指定为一个 resultMap 元素，或者引用一个
  · discriminator – 使用结果值来决定使用哪个 resultMap
      · case     – 基于某些值的结果映射
          · 嵌套结果映射 – 一个 case 也是一个映射它本身的结果，因此可以包含很多相同的元素，或者它可以参照一个外部的 resultMap。
```

图解说明：

- 这棵树的层级就是**书写顺序**：构造器参数 → 主键 → 普通列 → 关联 → 集合 → 鉴别器，越靠前越先被处理。
- `id` / `idArg` 不只是语义标记，MyBatis 用它判断「这一行是不是已经创建过的对象」，是嵌套结果能正确去重的关键。
- `association`（一对一）与 `collection`（一对多）都可以「内联子映射」或「引用外部 resultMap」，后者用于复用。
- `discriminator` 是多态入口：先按某列取值选 `case`，再决定用哪套映射，典型场景是「草稿/正式」这类同表不同类型。

### 9.3 resultMap 的属性列表

| 属性 | 描述 |
| --- | --- |
| `id` | 当前命名空间中的一个唯一标识，用于标识一个 result map。 |
| `type` | 类的完全限定名，或者一个类型别名（内置的别名可以参考官方文档的别名表）。 |
| `autoMapping` | 如果设置这个属性，MyBatis 将会为这个 ResultMap 开启或者关闭自动映射。这个属性会覆盖全局的属性 autoMappingBehavior。默认值为：unset。 |

### 9.4 各子元素详解

- **`constructor` / `idArg` / `arg`**：用于没有无参构造函数的类。MyBatis 会按 `arg`/`idArg` 声明顺序匹配构造函数参数（新版还支持 `name` 属性按参数名匹配，需要编译时保留参数名）。使用构造器映射的类通常是不可变对象（immutable），适合值对象。
- **`id`**：标识「主键列」。作用不只是语义——MyBatis 在处理嵌套结果（association/collection）时，靠 id 列来判断「这一行是否属于已经创建过的同一个对象」，从而正确地做结果去重与合并。所以**嵌套映射中必须正确声明 id，否则会出现对象数量爆炸或覆盖错误**。
- **`result`**：普通列到属性的映射，支持 `property`、`column`、`javaType`、`jdbcType`、`typeHandler` 等属性。
- **`association`**：一对一/多对一关系。两种用法：① 嵌套结果（直接在本处写子映射，SQL 用 join 一次查出）；② 嵌套查询（`select="xxx"` + `column="author_id"`，会额外发一条 SQL，即 N+1 查询的来源）。
- **`collection`**：一对多关系。同样支持嵌套结果与嵌套查询；嵌套查询时可用 `column` 传多列（写成 `{prop1=col1,prop2=col2}`）。
- **`discriminator` / `case`**：鉴别器。根据某一列的值（例如 `draft=1`）选择不同的结果类型或 resultMap，相当于面向对象的多态映射。

### 9.5 嵌套结果 vs 嵌套查询的选择

| 维度 | 嵌套结果（join 一次查完） | 嵌套查询（select 引用） |
| --- | --- | --- |
| SQL 次数 | 1 次 | 1 + N 次（N 为主行数） |
| 网络往返 | 少 | 多 |
| SQL 复杂度 | join 多，列名需加前缀区分 | 每条 SQL 简单 |
| 适用场景 | 关联层数少、数据量可控 | 关联深度大、按需加载 |

若必须用嵌套查询，务必配合 `lazyLoadingEnabled`（延迟加载）与 `aggressiveLazyLoading` 等全局开关，并注意一级/二级缓存对重复查询的抵消作用，具体行为以所用版本为准。

两种关联加载方式的 SQL 行为对比：

```mermaid
flowchart TD
    subgraph N["嵌套结果：一条 join 查完"]
        N1["select B.*, A.*, P.* from Blog B<br/>left join Author A ... left join Post P ..."]
        N2["返回宽表（列名加前缀区分）"]
        N3["MyBatis 按 id 列去重合并<br/>一次装配出 Blog→Author→Posts"]
        N1 --> N2 --> N3
    end
    subgraph Q["嵌套查询：1 + N 条 SQL"]
        Q1["select * from Blog where id = ?"]
        Q2["对每个 Blog：select * from Author where id = ?"]
        Q3["对每个 Post：select * from Comment where post_id = ?"]
        Q1 --> Q2 --> Q3
    end
    N3 --> R["网络往返 1 次<br/>SQL 复杂、列名要加前缀"]
    Q3 --> S["网络往返 1 + N 次（N+1 问题）<br/>每条 SQL 简单、可按需延迟加载"]
    R --> T["选择：关联层数少、数据量可控 → 嵌套结果"]
    S --> T2["选择：关联深、只需部分数据 → 嵌套查询 + 延迟加载"]
```

图解说明：

- N+1 问题的本质是**把「关联」翻译成了「循环查询」**：主表 N 行就多发 N 条子查询，数据量一大直接打爆数据库。
- 嵌套结果用一条 join 换掉 N 次往返，代价是 SQL 变复杂、同名列必须加前缀（否则后出现的列会覆盖前者）。
- 嵌套查询的唯一优势是**可延迟加载**（配 `lazyLoadingEnabled`）与 SQL 简单、便于复用，但必须确认缓存能抵消重复查询。
- 折中做法：主列表用嵌套结果一次拿完，详情页再用嵌套查询按需加载深层关联。

### 9.6 最佳实践

**最佳实践：最好一步步地建立结果映射。** 单元测试可以在这个过程中起到很大帮助。如果你尝试一次创建一个像上面示例那样的巨大的结果映射，那么很可能会出现错误而且很难去使用它来完成工作。从最简单的形态开始，逐步进化。而且别忘了单元测试！使用框架的缺点是有时候它们看上去像黑盒子（无论源代码是否可见）。为了确保你实现的行为和想要的一致，最好的选择是编写单元测试。提交 bug 的时候它也能起到很大的作用。

## 十、常见问题与注意事项

1. **`resultType` 与 `resultMap` 同时写** → 启动或调用时报错，二者只能选一。
2. **XML 特殊字符**：SQL 中的 `<`、`>`、`&` 必须转义（`&lt;`、`&gt;`、`&amp;`），或整体包在 `<![CDATA[ ... ]]>` 中；建议只在含 `<`/`>` 的片段上局部使用 CDATA，避免影响 XML 解析器的空白与格式化。
3. **`#{}` 与 `${}` 混用** → 所有「值」的位置用 `#{}`；只有标识符位置（表名、列名、排序方向）才考虑 `${}`，且必须白名单校验。
4. **可空列未指定 `jdbcType`** → 传 null 时个别数据库驱动报「无效列类型」，尤其是 Oracle。
5. **嵌套映射漏写 `id`** → 集合元素无法正确去重，出现重复对象或属性被后行覆盖。
6. **列名重复**：多表 join 时若列名相同且未加别名前缀，后出现的列会覆盖前者，导致属性拿到错误值——这就是上面示例里每列都加 `blog_`、`author_`、`post_` 前缀的原因。
7. **`flushCache` 与二级缓存**：select 默认 `flushCache=false`、`useCache=true`；变更语句默认 `flushCache=true`。若手工配置了 `<cache>`，务必确认查询语句没有误设 `useCache="false"`，否则缓存形同虚设。
8. **`timeout` / `fetchSize` 依赖驱动**：二者都是「建议值」，不同数据库驱动实现差异大，不能当作可靠的超时保障；真正的兜底应在连接池与数据库侧配置。
9. **id 冲突**：同一 `namespace` 内语句 id 必须唯一，重复会直接导致启动失败。
10. **namespace 写法**：推荐使用 Mapper 接口的完全限定名，这样接口绑定与 XML 命名天然一致，避免「短名称不唯一」的报错。

## 十一、小结

- mapper XML 只有 8 个顶级元素，按 `cache → cache-ref → resultMap → sql → insert → update → delete → select` 的顺序定义即可覆盖全部场景。
- 语句层面：select 负责查询，insert/update/delete 负责变更；变更语句通过 `useGeneratedKeys`/`keyProperty` 或 `selectKey` 解决主键回填问题。
- 参数层面：`#{}` 走预编译占位符（安全、推荐），`${}` 走字符串替换（危险、需白名单）；可空列建议显式写 `jdbcType`；存储过程用 `mode=IN/OUT/INOUT`。
- 结果层面：简单场景交给 `resultType` 自动映射，复杂关联交给 `resultMap`；`id` 元素是嵌套映射正确性的关键，`association`/`collection`/`discriminator` 分别对应一对一、一对多与多态。
- 实践上：增量式地构建 resultMap，配合单元测试验证映射行为；优先用嵌套结果减少查询次数，谨慎使用嵌套查询以规避 N+1。

版本提示：MyBatis 各版本在属性支持（如 `name` 构造参数、注解增强）上略有差异，涉及版本敏感行为时以具体版本的官方文档为准。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
