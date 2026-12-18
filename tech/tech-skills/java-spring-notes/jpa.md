---
title: JPA
notebook: 专业技能
section: Java-Spring
source: OneNote 本地全文索引导出
---

# JPA

> 本篇笔记整理自 OneNote 导出稿，主题是 **JPA / Hibernate 的主键生成策略**，重点是 `@GeneratedValue`（JPA 标准）与 `@GenericGenerator`（Hibernate 扩展）。笔记保留原文全部 13 种 Hibernate 生成策略的名称、参数与代码，并补充语义澄清、适用数据库与版本差异说明。

---

## 一、背景：JPA 与主键生成

### 1.1 JPA 是什么

**JPA（Java Persistence API，Java 持久化 API）** 是 Java 平台上的一套 **ORM 规范**（不是实现）。它定义了实体（`@Entity`）、主键（`@Id`）、主键生成（`@GeneratedValue`）、关联映射、JPQL 查询、事务与持久化上下文等标准 API，具体的实现由第三方提供：

| 实现 | 说明 |
| --- | --- |
| **Hibernate** | 最主流的 JPA 实现，Spring Data JPA 默认底层就是它 |
| EclipseLink | Eclipse 基金会出品，Java EE 参考实现 |
| OpenJPA | Apache 出品 |
| Spring Data JPA | 不是 JPA 实现，而是基于 JPA 的 Repository 抽象层 |

**包名变化（重要）**：JPA 从 Java EE 5 开始进入 `javax.persistence` 包；Jakarta EE 9（2020）起包名迁移为 `jakarta.persistence`。因此：

- Spring Boot 2.x / Spring 5 / Hibernate 5 → `javax.persistence.*`
- Spring Boot 3.x / Spring 6 / Hibernate 6 → `jakarta.persistence.*`

**具体以所用版本为准。**

### 规范与实现的分层

```mermaid
flowchart TD
    A[业务代码<br/>Repository / EntityManager] --> B[JPA 规范 API<br/>javax.persistence → jakarta.persistence]
    B --> C{实现由第三方提供}
    C --> C1[Hibernate<br/>最主流，Spring Data JPA 默认底层]
    C --> C2[EclipseLink<br/>Java EE 参考实现]
    C --> C3[OpenJPA<br/>Apache]
    C1 --> D[JDBC / DataSource]
    C2 --> D
    C3 --> D
    D --> E[(关系型数据库)]
    S[Spring Data JPA] -.不是实现，是 Repository 抽象层.-> B
```

图解说明：

- JPA 只是**接口规范**（注解 + API），真正干活的 ORM 实现是 Hibernate / EclipseLink / OpenJPA 之一。
- Spring Data JPA 站在更上面一层：它帮你生成 Repository 实现，底层仍然调用 JPA 的 `EntityManager`。
- 换实现理论上只需换依赖和方言配置，但 `@GenericGenerator` 这类 Hibernate 专有注解会把你锁死在 Hibernate 上。

### 一个实体长什么样（映射关系示意）

```mermaid
erDiagram
    ORDER ||--o{ ORDER_ITEM : "1 对多"
    ORDER ||--|| ORDER_ACCOUNT : "共享主键 1 对 1"
    CUSTOMER ||--o{ ORDER : "1 对多"
    ORDER {
        Long id PK "IDENTITY / SEQUENCE / uuid"
        String orderNo "assigned 业务主键"
        Long customerId FK
        BigDecimal amount
    }
    ORDER_ITEM {
        Long id PK
        Long orderId FK
        String sku
        Integer quantity
    }
    ORDER_ACCOUNT {
        Long id PK "foreign 策略，取自 ORDER.id"
        String accountNo
    }
    CUSTOMER {
        Long id PK
        String name
    }
```

图解说明：

- 实体类上的 `@Entity` / `@Table` / `@Id` / `@Column` 就是把这张 ER 图「翻译」成 Java 类；ORM 再把它翻译回 SQL。
- 关联关系（`@OneToMany` / `@ManyToOne` / `@OneToOne`）对应图中的连线，`mappedBy` 决定哪一侧是「外键持有方」。
- 主键列的类型与生成策略必须匹配：`uuid`/`assigned` 常用 `String`，`identity`/`sequence` 用 `Long`。

### 1.2 为什么主键生成策略值得单独讲

主键（Primary Key）是实体的唯一标识，它的设计直接决定了：

- **插入性能**：自增主键是追加写，索引局部性好；UUID 是随机写，B+ 树页分裂严重。
- **存储成本**：32 位十六进制字符串的 UUID 占用 16~36 字节，比 8 字节的 `BIGINT` 大不少。
- **分布式与分库分表**：单库自增在分片后无法保证全局唯一，需要号段、雪花算法、UUID 等方案。
- **ORM 的 ID 回填**：`IDENTITY` 策略会强制 Hibernate 在 `INSERT` 后立刻执行查询拿回主键，从而打断"批量插入"（JDBC batching）。

所以"用哪种主键生成策略"是每个 JPA 项目都要做的决策，而 JPA 标准只给了 4 个枚举值，真正丰富的能力来自 Hibernate 的 `@GenericGenerator`。

### 1.3 两套注解的关系

```text
@GeneratedValue  （JPA 标准，javax/jakarta.persistence）
   ├─ strategy  : GenerationType 枚举（TABLE / SEQUENCE / IDENTITY / AUTO）
   └─ generator : String，指定主键生成器的名称（默认 ""）

@GenericGenerator（Hibernate 扩展，org.hibernate.annotations）
   ├─ name       : 生成器名称，必须与 @GeneratedValue(generator = "...") 一致
   ├─ strategy   : Hibernate 注册的生成策略短名（uuid / hilo / assigned / ...）
   └─ parameters : @Parameter(name = "...", value = "...")，策略的额外参数
```

**关键约束**：`@GeneratedValue` 中的 `generator` 属性值，必须与 `@GenericGenerator` 中的 `name` 属性一致，否则 Hibernate 找不到生成器，启动或首次持久化时会报异常。

### 注解配对关系（写错就启动失败）

```mermaid
flowchart LR
    A["@GeneratedValue<br/>generator = paymentableGenerator"] -->|按名称查找| B["@GenericGenerator<br/>name = paymentableGenerator<br/>strategy = uuid"] --> C{策略注册表里<br/>有这个名字吗?}
    C -->|有| D[实例化对应生成器<br/>并按 parameters 配置]
    C -->|没有| E[抛 MappingException /<br/>UnknownIdentifierGeneratorException]
    D --> F[persist 时生成主键]
```

图解说明：

- 两处名称必须**逐字符一致**，这是最常见的报错来源之一。
- `strategy` 短名要在 Hibernate 的策略注册表里存在（Hibernate 6 起可用策略有变化），拼错同样会抛异常。
- `parameters` 是给具体策略传参的通道：`sequence` 传序列名、`foreign` 传属性名、`select` 传 key 列名。

### 主键什么时候拿到？（决定 SQL 形态与批量插入能力）

```text
A. 插入前就确定（预取号）
   sequence / hilo / seqhilo / uuid / assigned / increment
   ┌──────────────┐   ┌────────────────────┐   ┌──────────────┐
   │ 生成主键值    │──►│ insert ... values   │──►│ 事务提交      │
   └──────────────┘   └────────────────────┘   └──────────────┘
     ↑ select nextval(...) 或内存计算
   → Hibernate 知道 ID，JDBC batching 可用

B. 插入后才能确定（数据库回填）
   identity / select / guid / sequence-identity
   ┌──────────────┐   ┌────────────────────┐   ┌──────────────┐
   │ insert ...   │──►│ 取回自增/触发器/函数 │──►│ 事务提交      │
   └──────────────┘   └────────────────────┘   └──────────────┘
                        ↑ getGeneratedKeys / 再发一条 select
   → 每条 insert 必须单独执行才能拿回 ID，批量插入被打断
```

图解说明：

- 判断一个策略能不能批量插入，只看一件事：**主键是在 `INSERT` 之前还是之后确定的**。
- A 类策略可以在内存里攒一批 SQL 再一起 flush；B 类策略必须一条一条执行并立刻取回主键。
- 这就是 `IDENTITY` 在大批量写入时明显慢于 `sequence` 的根本原因，与数据库性能无关。

---

## 二、`@GenericGenerator`：Hibernate 自定义主键生成器

`@GenericGenerator` 注解是 Hibernate 所提供的自定义主键生成策略生成器，由 `GenericGenerator` 实现多种预定义的策略。它要配合 `@GeneratedValue` 一起使用：`@GeneratedValue` 注解中的 `generator` 属性要与 `@GenericGenerator` 注解中的 `name` 属性一致，`strategy` 属性表示 Hibernate 的主键生成策略。

Hibernate 的策略注册表（`StandardIdentifierGeneratorFactory` / `IdentifierGeneratorFactory` 的 `GENERATORS` Map）里一共注册了 13 种短名策略，下面逐一说明。

### 2.1 `uuid`

```java
GENERATORS.put("uuid", UUIDHexGenerator.class);
```

采用 128 位的 UUID 算法生成主键，UUID 被编码为一个 32 位十六进制数字的字符串。占用空间大（字符串类型）。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "uuid")
```

**要点**：

- 优点：全局唯一，不依赖数据库，天然适合分布式/分库分表。
- 缺点：字符串类型索引效率低；随机分布导致 B+ 树页分裂、插入随机 IO；占空间。
- 版本提示：Hibernate 5 中 `uuid` 映射到 `UUIDHexGenerator`（返回 32 位十六进制字符串）；Hibernate 6 中 `uuid` 策略的行为有调整（可返回 `java.util.UUID`），并且 `@GenericGenerator` 已被标记为 deprecated。**以具体版本为准。**

### 2.2 `hilo`

```java
GENERATORS.put("hilo", TableHiLoGenerator.class);
```

`hilo` 要在数据库中建立一张额外的表，默认表名为 `hibernate_unique_key`，默认字段为 `integer` 类型，名称是 `next_hi`（比较少用）。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "hilo")
```

**原理（hi/lo 算法）**：Hibernate 在内存中维护一个"高段位"值（hi），每次从表里读取一次 `next_hi` 并自增，落库的 ID 由 `hi` 和一个"低段位"计数器 lo 组合而成。这样一次数据库访问可以换回一大段 ID，减少了数据库往返。

**要点**：需要额外的表和一次加锁更新；集群下多个应用实例并发读写 `next_hi`，有热点行锁；属于历史方案，现在更推荐 JPA 标准的 `@TableGenerator` 或数据库序列。

### 2.3 `assigned`

```java
GENERATORS.put("assigned", Assigned.class);
```

`assigned` 在插入数据的时候主键由程序处理（很常用），这是 `<generator>` 元素没有指定时的默认生成策略。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "assigned")
```

> **原文澄清**：原文写"等同于 JPA 中的 AUTO"，这一说法并不准确。Hibernate 的 `assigned` 语义是"**主键完全由应用程序赋值**，Hibernate 不做任何生成"；而 JPA 的 `GenerationType.AUTO` 是"**由持久化提供方自动选择**一种合适的策略"。两者语义相反，不能等同。
>
> 真正与 `assigned` 语义接近的是 JPA 的 `@Id` + 无 `@GeneratedValue`（完全手工赋值）。Hibernate 的 `AUTO` 在 5.x 中实际会按方言解析成 `identity` 或 `sequence`。

**适用场景**：主键是业务上有意义的值（如订单号、身份证号），或主键由外部系统（如雪花算法发号器、MQ 消息 ID）产生。

### 2.4 `identity`

```java
GENERATORS.put("identity", IdentityGenerator.class);
```

`identity` 使用 SQL Server 和 MySQL 的自增字段，这个方法不能放到 Oracle 中，Oracle 不支持自增字段，要设定 sequence（MySQL 和 SQL Server 中很常用）。等同于 JPA 中的 `IDENTITY`。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "identity")
```

**要点**：

- 依赖数据库自增列（MySQL `AUTO_INCREMENT`、SQL Server `IDENTITY`、PostgreSQL 的 `serial`/`GENERATED BY DEFAULT AS IDENTITY`）。
- Hibernate 必须在 `INSERT` 之后才能拿到主键，因此会**禁用该表的 JDBC 批量插入**（batching），大批量写入时性能明显受影响。
- 简单直观，是单机/单库场景最常用的选择。

### 2.5 `select`

```java
GENERATORS.put("select", SelectGenerator.class);
```

`select` 使用触发器生成主键（主要用于早期的数据库主键生成机制，少用）。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "select", strategy = "select",
        parameters = { @Parameter(name = "key", value = "idstoerung") })
```

**要点**：`key` 参数指定"触发器在插入后回填主键所用的那个唯一键列名"。Hibernate 会在 `INSERT` 之后再发一条 `SELECT` 把主键查回来，本质上与 `identity` 一样会打断批量插入。

### 2.6 `sequence`

```java
GENERATORS.put("sequence", SequenceGenerator.class);
```

`sequence` 调用数据库的序列来生成主键，要设定序列名，不然 Hibernate 无法找到。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "sequence",
        parameters = { @Parameter(name = "sequence", value = "seq_payablemoney") })
```

**要点**：

- 支持数据库：Oracle、PostgreSQL、DB2、H2 等（MySQL 5.7 及以前不支持序列；MySQL 8.0 起支持）。
- Hibernate 在 `INSERT` **之前**就能取到主键，因此**不打断 JDBC 批量插入**，大批量写入优于 `identity`。
- 序列的 `increment`/`allocationSize` 需要与数据库侧定义一致，否则会出现主键空洞甚至"主键耗尽/唯一冲突"。

### 2.7 `seqhilo`

```java
GENERATORS.put("seqhilo", SequenceHiLoGenerator.class);
```

`seqhilo` 通过 hilo 算法实现，但是主键历史保存在 Sequence 中，适用于支持 Sequence 的数据库，如 Oracle（比较少用）。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "seqhilo",
        parameters = { @Parameter(name = "max_lo", value = "5") })
```

**要点**：`max_lo` 表示每个高段位可以本地发放的低段位数量。把 hi 段存在序列里而不是表里，避免了额外建表；同样是历史方案。

### 2.8 `increment`

```java
GENERATORS.put("increment", IncrementGenerator.class);
```

`increment` 插入数据的时候 Hibernate 会给主键添加一个自增的主键，但是一个 Hibernate 实例就维护一个计数器，所以在多个实例运行的时候不能使用这个方法。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "increment")
```

**要点（重要风险）**：Hibernate 启动时会 `SELECT max(id)` 初始化计数器，之后在内存里自增。**多实例/集群部署时两个实例会生成重复主键**，只能用于单进程的开发/测试环境。生产环境请勿使用。

### 2.9 `foreign`

```java
GENERATORS.put("foreign", ForeignGenerator.class);
```

```java
@GeneratedValue(generator = "idGenerator")
@GenericGenerator(name = "idGenerator", strategy = "foreign",
        parameters = { @Parameter(name = "property", value = "employee") })
```

**要点**：用于**共享主键的一对一关联**（`@OneToOne` + `@PrimaryKeyJoinColumn`），子实体的主键直接取自 `property` 参数指定的关联实体的主键。典型场景：`Employee` 与 `EmployeeAccount` 共用同一个主键值。

```java
@Entity
public class EmployeeAccount {
    @Id
    @GeneratedValue(generator = "idGenerator")
    @GenericGenerator(name = "idGenerator", strategy = "foreign",
            parameters = @Parameter(name = "property", value = "employee"))
    private Long id;

    @OneToOne
    @PrimaryKeyJoinColumn
    private Employee employee;   // property 指向这里
    // getter / setter
}
```

### 2.10 `guid`

```java
GENERATORS.put("guid", GUIDGenerator.class);
```

`guid` 采用数据库底层的 GUID 算法机制，对应 MySQL 的 `uuid()` 函数、SQL Server 的 `newid()` 函数、Oracle 的 `rawtohex(sys_guid())` 函数等。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "guid")
```

**要点**：主键在**数据库端**生成（每次 `INSERT` 前调用数据库函数），因此同样会打断批量插入；不同数据库的返回值类型（字符串/字节）需要与实体字段类型匹配。

### 2.11 `uuid.hex`（已废弃）

```java
GENERATORS.put("uuid.hex", UUIDHexGenerator.class); //uuid.hex is deprecated
```

`uuid.hex` 同 `uuid`，建议用 `uuid` 替换。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "uuid.hex")
```

### 2.12 `sequence-identity`

```java
GENERATORS.put("sequence-identity", SequenceIdentityGenerator.class);
```

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "sequence-identity",
        parameters = { @Parameter(name = "sequence", value = "seq_payablemoney") })
```

**要点**：一种混合策略——**优先用序列取号，序列不可用时退化为 identity**（主要为了兼容 Oracle 12c 之前的某些场景）。同样因为需要数据库回填主键而无法批量插入。

### 2.13 `native`

```java
// 13. native
```

`native` 对于 Oracle 采用 Sequence 方式，对于 MySQL 和 SQL Server 采用 identity（自增主键生成机制）。`native` 就是将主键的生成工作交给数据库本身，Hibernate 不管（很常用）。

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "paymentableGenerator", strategy = "native")
```

**要点**：`native` 不是一个具体的生成器，而是"**按方言（Dialect）自动选择**"的元策略——有序列的数据库用 `sequence`，有自增列的数据库用 `identity`。好处是切换数据库时无需改映射。

### 2.14 13 种策略速查表

| 策略 | 生成器类 | 是否需要 DB 对象 | 是否打断批量插入 | 集群安全 | 常用度 |
| --- | --- | --- | --- | --- | --- |
| `uuid` | `UUIDHexGenerator` | 否 | 否 | 是 | 高 |
| `hilo` | `TableHiLoGenerator` | 需额外表 | 否 | 较安全（有行锁） | 低 |
| `assigned` | `Assigned` | 否 | 否 | 取决于程序 | 高 |
| `identity` | `IdentityGenerator` | 自增列 | **是** | 是 | 高 |
| `select` | `SelectGenerator` | 触发器 | **是** | 是 | 很低 |
| `sequence` | `SequenceGenerator` | 序列 | 否 | 是 | 高 |
| `seqhilo` | `SequenceHiLoGenerator` | 序列 | 否 | 较安全 | 低 |
| `increment` | `IncrementGenerator` | 否 | 否 | **否** | 低（仅测试） |
| `foreign` | `ForeignGenerator` | 否 | 否 | 是 | 低（共享主键） |
| `guid` | `GUIDGenerator` | DB 函数 | **是** | 是 | 低 |
| `uuid.hex` | `UUIDHexGenerator` | 否 | 否 | 是 | 已废弃 |
| `sequence-identity` | `SequenceIdentityGenerator` | 序列/自增 | **是** | 是 | 低 |
| `native` | 按方言选择 | 视方言 | 视方言 | 是 | 高 |

### 13 种策略的分类脑图（按「号从哪来」分）

```mermaid
mindmap
  root((Hibernate 主键生成策略))
    内存生成
      uuid 字符串全局唯一
      uuid.hex 已废弃
      increment 集群不安全
    数据库序列
      sequence
      seqhilo
      sequence-identity
    数据库自增列
      identity
      native 按方言自动选
    辅助表
      hilo 需额外表
      TableGenerator JPA 标准
    数据库函数
      guid MySQL uuid / SQL Server newid
    触发器
      select
    程序赋值
      assigned
    关联取值
      foreign 共享主键
```

图解说明：

- 分类维度只有一个：**ID 到底是谁算出来的**——内存、序列、自增列、辅助表、数据库函数、触发器，还是你的程序。
- 越靠「数据库端」越依赖数据库特性（影响可移植性），越靠「内存端」越灵活但要自己考虑分布式唯一性。
- 面试/选型时记住三档：**单库简单用 identity，批量写入用 sequence，分布式用 uuid 或外部发号器 + assigned**。

### 选型决策树

```mermaid
flowchart TD
    A[要选主键生成策略] --> B{需要分库分表<br/>或全局唯一?}
    B -->|是| C{主键要有业务含义吗?}
    C -->|是| C1[assigned + 雪花算法/发号器]
    C -->|否| C2[uuid 或 uuid 主键]
    B -->|否| D{数据库支持序列吗?<br/>Oracle / PostgreSQL / MySQL 8+}
    D -->|支持| E{大批量写入?}
    E -->|是| E1[sequence + 大 allocationSize]
    E -->|否| E2[sequence 简单配置]
    D -->|不支持| F{能接受禁用批量插入?}
    F -->|可以| F1[identity]
    F -->|不可以| F2[uuid 或 TABLE 策略]
    C2 --> G[注意索引页分裂与存储成本]
    E1 --> H[allocationSize 必须与<br/>数据库 INCREMENT BY 一致]
```

图解说明：

- 先问「要不要全局唯一」，再问「数据库给不给序列」，最后才问「批量插入能不能妥协」——顺序不能反。
- 分布式场景选 `uuid` 时要接受它的代价：随机分布导致 B+ 树页分裂、字符串索引更费空间。
- 走 `sequence` 这条路时，**`allocationSize` 与数据库 `INCREMENT BY` 必须一致**，否则主键快速耗尽撞车。

> **版本提示**：Hibernate 6.x 起 `@GenericGenerator` 被标记为 `@Deprecated`，部分策略（如 `hilo`、`seqhilo`、`sequence-identity`、`select`、`guid`）的可用性与行为也有调整。Hibernate 官方推荐迁移到 JPA 标准注解（`@GeneratedValue` + `@TableGenerator` / `@SequenceGenerator`）或自定义 `@IdGeneratorType`。**实际可用策略请以具体 Hibernate 版本的 `StandardIdentifierGeneratorFactory` 注册表为准。**

---

## 三、`@GeneratedValue`：JPA 通用策略生成器

`@GeneratedValue` 属于一个 JPA 接口（从 Java EE 5 开始，存在于 `javax.persistence` 包下；Jakarta EE 9 起为 `jakarta.persistence`）。

`@GeneratedValue` 注解——JPA 通用策略生成器。其接口下包含了两个抽象的参数：

1. `GenerationType` 类型的 `strategy`
2. `String` 类型的 `generator`

`GenerationType` 同样也位于 `javax.persistence` 包下，并且还继承了 `Enum` 枚举类，然后 `strategy` 有 4 个值供我们使用：

| 枚举值 | 说明 |
| --- | --- |
| `TABLE`（table） | 使用一个特定的数据库表格来保存主键。 |
| `SEQUENCE`（sequence） | 根据底层数据库的序列来生成主键，条件是数据库支持序列。这个值要与 `generator` 一起使用，`generator` 指定生成主键使用的生成器（可能是 Oracle 中自己编写的序列）。 |
| `IDENTITY`（identity） | 主键由数据库自动生成（主要是支持自动增长的数据库，如 MySQL）。 |
| `AUTO`（auto） | 主键由程序控制，也是 `GenerationType` 的默认值。 |

其中 `generator` 属性的值是一个字符串，默认为 `""`，其声明了主键生成器的名称（对应于同名的主键生成器，如 `@GenericGenerator` 的 `name`、`@TableGenerator` 的 `name`、`@SequenceGenerator` 的 `name`）。

> **原文澄清**：原文说 `AUTO` 是"主键由程序控制"，这一说法不准确。JPA 规范中 `AUTO` 的语义是"**由持久化提供方（Provider）自动选择**合适的主键生成策略"，实际选择结果由 Hibernate 与数据库方言决定（常见是 `sequence`，没有序列时退化为 `identity`/`table`）。"由程序控制"对应的是 Hibernate 的 `assigned` 策略或根本不加 `@GeneratedValue`。
>
> 另外，`SEQUENCE` 并不强制要求与 `generator` 一起使用——`generator` 不写时会使用默认序列名（通常为 `hibernate_sequence`）。写 `generator` 的目的是指定自定义的 `@SequenceGenerator`。

### 3.1 标准用法示例

**AUTO（默认）**：

```java
@Entity
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;
}
```

**IDENTITY（MySQL 常用）**：

```java
@Entity
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
}
```

**SEQUENCE（Oracle / PostgreSQL 常用）**：

```java
@Entity
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_seq")
    @SequenceGenerator(name = "order_seq", sequenceName = "seq_order", allocationSize = 50)
    private Long id;
}
```

`allocationSize` 非常关键：Hibernate 会一次从序列取 `allocationSize` 个号放在内存里（默认 50），减少数据库往返。如果数据库侧序列的 `INCREMENT BY` 与 `allocationSize` 不一致，会出现主键空洞甚至违反唯一约束。

**TABLE（不依赖数据库特性）**：

```java
@Entity
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.TABLE, generator = "order_gen")
    @TableGenerator(name = "order_gen", table = "id_generator",
            pkColumnName = "gen_name", valueColumnName = "gen_value",
            pkColumnValue = "order_id", allocationSize = 50)
    private Long id;
}
```

`TABLE` 策略会在 `id_generator` 表里用一行记录保存当前主键值，用 `UPDATE ... SET gen_value = gen_value + ?` 的方式取号。因为涉及行锁，并发高时是热点；好处是**跨数据库可移植**。

---

## 四、典型示例：完整实体与运行结果

### 4.1 示例一：UUID 主键（分布式友好）

```java
import org.hibernate.annotations.GenericGenerator;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "t_payable_money")
public class PayableMoney {

    @Id
    @GeneratedValue(generator = "paymentableGenerator")
    @GenericGenerator(name = "paymentableGenerator", strategy = "uuid")
    private String id;          // 32 位十六进制字符串

    private String name;
    private Long amount;

    // getter / setter
}
```

**保存与输出**：

```java
PayableMoney money = new PayableMoney();
money.setName("测试");
money.setAmount(1000L);
entityManager.persist(money);

System.out.println(money.getId());
// 输出示例：402881f26f4b8f7e016f4b8f8a1c0001
```

注意：UUID 在 `persist()` 之后立刻可用，因为它是 Hibernate 在内存里算出来的，不需要等数据库返回。

### 4.2 示例二：数据库序列（可批量插入）

```java
@Entity
@Table(name = "t_payable_money")
public class PayableMoney {

    @Id
    @GeneratedValue(generator = "paymentableGenerator")
    @GenericGenerator(name = "paymentableGenerator", strategy = "sequence",
            parameters = { @Parameter(name = "sequence", value = "seq_payablemoney") })
    private Long id;

    // ……
}
```

对应的 DDL（Oracle / PostgreSQL）：

```sql
CREATE SEQUENCE seq_payablemoney START WITH 1 INCREMENT BY 1;
```

保存后输出示例：

```text
Hibernate: select nextval ('seq_payablemoney')
Hibernate: insert into t_payable_money (amount, name, id) values (?, ?, ?)
```

先 `select nextval` 再 `insert`——主键在 `INSERT` 之前就确定了，所以批量插入不受影响。

### 4.3 示例三：共享主键的一对一（`foreign`）

```java
@Entity
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToOne(mappedBy = "employee", cascade = CascadeType.ALL)
    private EmployeeAccount account;
    // ……
}

@Entity
public class EmployeeAccount {
    @Id
    @GeneratedValue(generator = "idGenerator")
    @GenericGenerator(name = "idGenerator", strategy = "foreign",
            parameters = @Parameter(name = "property", value = "employee"))
    private Long id;

    @OneToOne
    @PrimaryKeyJoinColumn
    private Employee employee;

    private String accountNo;
    // ……
}
```

保存时先持久化 `Employee`，`EmployeeAccount` 的 `id` 直接取 `employee.getId()`。

### 4.4 示例四：业务主键（`assigned` + 程序发号）

```java
@Entity
public class Order {

    @Id
    @GeneratedValue(generator = "orderNoGenerator")
    @GenericGenerator(name = "orderNoGenerator", strategy = "assigned")
    private String orderNo;   // 业务单号，如 ORD202612140001

    // ……
}
```

使用：

```java
Order order = new Order();
order.setOrderNo(snowflake.nextIdStr());   // 由程序赋值
entityManager.persist(order);
```

如果忘记 `setOrderNo`，Hibernate 会因为主键为 `null` 而抛 `IdentifierGenerationException`——这正是 `assigned` 策略的典型报错。

---

## 五、常见问题与注意事项

### 5.1 `generator` 与 `name` 不匹配

```java
@GeneratedValue(generator = "paymentableGenerator")
@GenericGenerator(name = "otherName", strategy = "uuid")   // ← 名称不一致
```

现象：启动时或首次 `persist` 时抛 `MappingException` / `UnknownIdentifierGeneratorException`。**排查方法**：全局搜索 `generator = "xxx"`，确认存在同名 `name = "xxx"` 的生成器定义。

### 5.2 字段类型与策略不匹配

- `uuid` / `uuid.hex` → 主键字段应是 `String`（Hibernate 5）；用 `Long` 会报类型转换异常。
- `identity` / `sequence` / `hilo` / `increment` → 主键字段应是 `Long` / `Integer` / `BigInteger` 等数值类型。
- `guid` → 数据库函数返回字符串或二进制，字段类型需与之对齐。

### 5.3 主键生成策略与批量插入

`IDENTITY`、`select`、`guid`、`sequence-identity` 这类**需要数据库回填主键**的策略，Hibernate 无法提前知道主键，因此会禁用 JDBC 批量插入。大批量写入时：

- 优先选 `sequence`（配合较大的 `allocationSize`）或 `uuid`；
- 或显式配置 `hibernate.jdbc.batch_size`，并确认 `IDENTITY` 没把 batching 关掉。

### 5.4 `increment` 在集群下重复主键

多实例部署时，每个 Hibernate 实例各自维护计数器，会生成相同主键并触发唯一约束冲突。**生产环境不要用 `increment`**。

### 5.5 序列 `allocationSize` 与数据库 `INCREMENT BY` 不一致

```sql
CREATE SEQUENCE seq_order START WITH 1 INCREMENT BY 1;
```

```java
@SequenceGenerator(name = "order_seq", sequenceName = "seq_order", allocationSize = 50)
```

数据库每次只加 1，而 Hibernate 以为每次加 50 → 主键快速"耗尽"并撞车。**两者必须一致**。

### 5.6 `AUTO` 在不同数据库上行为不同

同一段 `@GeneratedValue(strategy = GenerationType.AUTO)` 代码，在 MySQL 上可能落到 `identity`（不能批量插入），在 Oracle/PostgreSQL 上落到 `sequence`（可以批量插入）。**对性能敏感的项目应显式指定策略**，不要依赖 `AUTO`。

### 5.7 Jakarta 迁移

Spring Boot 3.x / Hibernate 6 使用 `jakarta.persistence.*`。老项目升级时需要批量替换 import：

```text
javax.persistence.Entity       → jakarta.persistence.Entity
javax.persistence.GeneratedValue → jakarta.persistence.GeneratedValue
```

同时 `@GenericGenerator` 在 Hibernate 6 中已 deprecated，建议改用标准注解或 `@IdGeneratorType` 自定义生成器。

### 5.8 自增主键在分库分表下不适用

单库自增在分片后无法保证全局唯一，需要改用：号段模式（`TABLE` 策略 + 分段表）、Snowflake 类雪花算法、UUID、或独立发号服务。

---

## 六、补充：持久化上下文、缓存与事务（主键策略之外的 ORM 主线）

主键生成只是 ORM 的一环。要真正理解「为什么 `persist()` 之后没写库」「为什么改个字段就自动 `update`」，需要补上持久化上下文（Persistence Context）这一课。

### 6.1 实体在持久化上下文中的四种状态

```mermaid
stateDiagram-v2
    [*] --> 瞬时态: new 对象
    瞬时态 --> 托管态: persist / merge
    托管态 --> 持久态: flush / 提交事务
    托管态 --> 脱管态: detach / 事务结束 / clear
    脱管态 --> 托管态: merge
    脱管态 --> 瞬时态: remove 之后
    托管态 --> 瞬时态: remove
    持久态 --> [*]: 数据库中已落库
```

图解说明：

- **瞬时态（Transient）**：只是普通 Java 对象，容器不认识它，也没有主键。
- **托管态（Managed）**：进了持久化上下文，容器会**自动比对快照**，属性变了就在 flush 时生成 `UPDATE`——这就是「脏检查」。
- **脱管态（Detached）**：主键还在但脱离了上下文，改它不会自动落库，必须 `merge()` 回来。
- `persist` 只让对象进上下文，**真正的 SQL 通常在事务提交（flush）时才发**——这解释了「persist 之后立刻查库可能查不到」的困惑。

### 6.2 一次 persist 到底产生了什么 SQL

```mermaid
sequenceDiagram
    participant U as 业务代码
    participant EM as EntityManager<br/>持久化上下文
    participant ID as 主键生成器
    participant DB as 数据库
    U->>EM: persist(order)
    EM->>ID: 取主键
    alt 预取号（sequence / uuid / assigned）
        ID->>DB: select nextval(...) 或内存计算
        ID-->>EM: 返回 ID
        EM->>EM: 登记快照，标记待插入
    else 数据库回填（identity / guid）
        EM->>DB: insert 立即执行
        DB-->>EM: 返回自增 ID
    end
    Note over U,DB: 后续 setter 改动 → 脏检查标记
    U->>EM: 事务提交 / flush
    EM->>DB: 按 action queue 发 insert / update / delete
    DB-->>U: 事务提交完成
```

图解说明：

- 「持久化上下文」本质是一个**带快照的 Map**：key 是实体，value 是加载/保存时的属性快照，用来判断是否需要 `UPDATE`。
- 预取号策略下 `persist()` 之后立刻就能拿到 ID（因为已经取过号了），回填类策略则必须等 `INSERT` 执行完。
- 提交时的 SQL 顺序不是代码顺序，而是 Hibernate 按 action queue 排序（通常 insert → update → delete），以尽量满足外键约束。

### 6.3 一级缓存、二级缓存与事务的关系

```text
查询链路（越靠左越快，越靠右越慢）

  业务代码 getById(1)
     │
     ▼
  ┌───────────────────────────┐
  │ 一级缓存（持久化上下文）    │  作用域 = 当前 EntityManager / 事务
  │  命中 → 直接返回，零 SQL     │  必然存在，同一事务内查两次只有一条 SQL
  └───────────────────────────┘
     │ 未命中
     ▼
  ┌───────────────────────────┐
  │ 二级缓存（SessionFactory级）│  作用域 = 整个应用，需显式开启 + 配置缓存插件
  │  命中 → 返回缓存副本         │  跨事务共享，存在脏读/失效风险
  └───────────────────────────┘
     │ 未命中
     ▼
  ┌───────────────────────────┐
  │ 数据库                     │  发 select
  └───────────────────────────┘

事务边界与缓存的关系
  事务开始 ──► 一级缓存生效 ──► 提交/回滚 ──► 一级缓存清空
  回滚后：实体退回脱管态，缓存里的修改全部作废
```

图解说明：

- **一级缓存必然存在**且与事务同生共死：这就是「同一事务内两次 `find` 同一条记录只发一条 SQL」的原因。
- 二级缓存跨事务共享，必须显式配置缓存实现并处理失效策略，否则容易读到过期数据。
- 缓存与主键策略的关系：主键一旦确定（预取号策略），实体就能在 `INSERT` 之前进入一级缓存；回填类策略则要等数据库返回。

### 6.4 与主键策略相关的缓存/事务坑

| 场景 | 现象 | 原因 |
| --- | --- | --- |
| `IDENTITY` + 批量 persist | 批量插入失效 | 每条 insert 必须立刻执行以取回主键 |
| `increment` + 多实例 | 主键重复、唯一约束冲突 | 每个实例各自 `SELECT max(id)` 初始化内存计数器 |
| `allocationSize` 与序列 `INCREMENT BY` 不一致 | 主键空洞、撞车 | Hibernate 以为一次取 N 个，数据库一次只加 1 |
| `assigned` 忘记赋值 | `IdentifierGenerationException` | Hibernate 不负责生成，null 主键直接报错 |
| 事务回滚后读取实体 | 读到的是内存对象而非库中数据 | 一级缓存里的对象在回滚后已脱管 |

---

## 七、小结

- **两套注解**：`@GeneratedValue`（JPA 标准，4 个枚举：`TABLE` / `SEQUENCE` / `IDENTITY` / `AUTO`）+ `generator` 名称；`@GenericGenerator`（Hibernate 扩展，`name` / `strategy` / `parameters`）。二者通过 `generator` ↔ `name` 配对使用。
- **13 种 Hibernate 策略**：`uuid`、`hilo`、`assigned`、`identity`、`select`、`sequence`、`seqhilo`、`increment`、`foreign`、`guid`、`uuid.hex`（废弃）、`sequence-identity`、`native`。
- **选型建议**：
  - 单库、追求简单 → `IDENTITY`（MySQL）。
  - 需要批量插入 / 高并发写入 → `sequence` + 合理 `allocationSize`（Oracle / PostgreSQL）。
  - 分布式、分库分表 → `uuid` 或外部发号器 + `assigned`。
  - 共享主键一对一 → `foreign`。
  - 跨库可移植且不能依赖序列/自增 → `TABLE`。
- **三个必须记住的坑**：`increment` 不能用于集群；`IDENTITY` 类策略会禁用批量插入；`allocationSize` 必须与序列 `INCREMENT BY` 一致。
- **版本敏感**：Hibernate 6 起 `@GenericGenerator` 已 deprecated，部分策略行为有变；包名从 `javax.persistence` 迁移到 `jakarta.persistence`。**一切以具体版本为准。**

## 相关笔记

- [https-mp.weixin.qq.com-s-krzj7hbrpkgw2h2ncdbyea](https-mp-weixin-article.md)
- [spring-framework](spring-framework.md)
- [spring-ioc](spring-ioc.md)
- [spring核心概念](spring-core-concepts.md)
- [jvm-远程监控](../java-notes/jvm-remote-monitoring.md)
