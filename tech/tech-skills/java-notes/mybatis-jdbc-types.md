---
title: MyBatis<JDBC类型>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# MyBatis<JDBC类型>

> **一句话**：JDBC 类型是 Java 与数据库之间的中立类型层，MyBatis 用 `jdbcType` 声明「这一列/这个参数按哪种 JDBC 类型处理」，再由 TypeHandler 完成实际转换——显式写清 `javaType` + `jdbcType`，就能把隐式推断变成显式契约。

> 说明：本篇由 OneNote 骨架笔记整理扩写，保留原有全部要点（JDBCType 枚举清单、JDBC Type → Java Type → Oracle → MySQL 对照表）。

## 一、背景：JDBC 类型为什么重要

Java 是强类型语言，而关系数据库是按自己的类型系统存储数据的，两者之间必须做**类型映射**（type mapping）。这层映射由 JDBC 规范定义成一套与数据库无关的**标准类型常量**（`java.sql.Types`），各数据库驱动（driver）负责把标准类型翻译成自己数据库的具体类型。

在 MyBatis 中，这层映射进一步由 **TypeHandler**（类型处理器）负责：读取结果集时把 `ResultSet` 中的 JDBC 类型转成 Java 对象，写入参数时把 Java 对象转成 `PreparedStatement` 能接受的 JDBC 类型。而 **jdbcType** 就是告诉 MyBatis/驱动「这个参数/字段在数据库里应该按哪种 JDBC 类型处理」的显式声明。

它之所以成为常见坑点，原因有三：

- 插入 `null` 时必须显式指定 `jdbcType`，否则驱动不知道该用什么类型（在 Oracle 上尤其致命）；
- 同一个 Java 类型在不同数据库里对应的列类型不同（`boolean` 在 MySQL 可能是 `tinyint(1)`，在 Oracle 可能是 `NUMBER(1)`）；
- 精度、时区、字符集相关的问题（`DATE`/`TIMESTAMP`、`NUMBER` 精度、`CLOB`/`BLOB`）都源于类型映射不当。

一次读写的完整转换链路（看清 `jdbcType` 到底卡在哪一环）：

```mermaid
flowchart LR
    subgraph J["Java 侧"]
        O["Java 对象<br/>String / Integer / BigDecimal / LocalDate"]
    end
    subgraph M["MyBatis 层"]
        T["TypeHandler<br/>类型处理器"]
        R["jdbcType 声明<br/>JdbcType.VARCHAR 等"]
    end
    subgraph D["JDBC 标准层"]
        PS["PreparedStatement.setXxx<br/>ResultSet.getXxx"]
        TY["java.sql.Types<br/>中立类型常量"]
    end
    subgraph DB["数据库侧"]
        DRV["驱动 Driver<br/>厂商实现"]
        COL["具体列类型<br/>Oracle NUMBER / MySQL tinyint(1)"]
    end
    O -->|"setNonNullParameter"| T
    R -->|"决定调用哪个 setXxx"| T
    T --> PS
    PS --> TY
    TY --> DRV
    DRV --> COL
    COL -->|"getNullableResult"| DRV
    DRV --> T
    T --> O
```

图解说明：

- **`jdbcType` 只作用在 MyBatis ↔ JDBC 这一段**，它不会改变数据库的列类型（列类型由 DDL 决定），只是告诉 TypeHandler 与驱动「按哪种标准类型解释」。
- `java.sql.Types` 是**中立层**：Java 代码永远只面对它，Oracle 的 `NUMBER`、MySQL 的 `tinyint(1)` 都由驱动翻译成同一个常量——这是 JDBC 能做到「一套 API 多种数据库」的关键。
- 读与写走的是**同一条链的反方向**：写入用 `setNonNullParameter`，读取用 `getNullableResult`；两者必须成对实现，否则会出现「写进去读出来不一样」的往返（round-trip）问题。

## 二、MyBatis 的 JdbcType 枚举（原文清单）

MyBatis 用 `org.apache.ibatis.type.JdbcType` 枚举包装了 JDBC 标准类型。原文记录的清单如下（保持原顺序）：

```text
BIT          FLOAT        CHAR         TIMESTAMP    OTHER
UNDEFINED    TINYINT      REAL         VARCHAR      BINARY
BLOB         NVARCHAR     SMALLINT     DOUBLE       LONGVARCHAR
VARBINARY    CLOB         NCHAR        INTERGER     NUMERIC
DATE         LONGVARBINARY BOOLEAN     BCLOB        BIGINT
DECIMAL      TIME         NULL         CURSOR       ARRAY
```

> 原文导出时有两处笔误：`INTERGER` 应为 **`INTEGER`**，`BCLOB` 应为 **`NCLOB`**。这两处在 MyBatis 的 `JdbcType` 枚举中确实存在（`INTEGER`、`NCLOB`），而 `INTERGER`/`BCLOB` 并不是合法枚举名。

这些枚举值大致可以分成几组：

| 分组 | 枚举值 |
| --- | --- |
| 字符/文本 | `CHAR`、`VARCHAR`、`LONGVARCHAR`、`NCHAR`、`NVARCHAR`、`CLOB`、`NCLOB` |
| 二进制 | `BINARY`、`VARBINARY`、`LONGVARBINARY`、`BLOB` |
| 整数 | `TINYINT`、`SMALLINT`、`INTEGER`、`BIGINT` |
| 浮点/定点 | `REAL`、`FLOAT`、`DOUBLE`、`NUMERIC`、`DECIMAL` |
| 布尔 | `BIT`、`BOOLEAN` |
| 日期时间 | `DATE`、`TIME`、`TIMESTAMP` |
| 其他/特殊 | `NULL`、`OTHER`、`UNDEFINED`、`CURSOR`、`ARRAY` |

按「值域 / 长度阶梯」记比按字母表记快得多：

```text
【整数家族】宽度递增，Java 侧类型跟着变宽
   TINYINT ──► SMALLINT ──► INTEGER ──► BIGINT
     byte        short         int         long
   （MySQL 有）  （两家都有）  （两家都有）  （Java long）

【定点 / 浮点家族】精度与可表示范围是两条不同的轴
   精确（十进制）                近似（二进制）
   NUMERIC / DECIMAL            REAL → FLOAT → DOUBLE
        ↓                           ↓
   java.math.BigDecimal      float → double → double
   （金额、利率必须用这边）    （有精度误差，别存钱）

【字符家族】定长 → 变长 → 超长；N 前缀 = Unicode
   CHAR      （定长，不足补空格）
   VARCHAR   （变长）          ← 最常用
   LONGVARCHAR（超长，老类型）
   NCHAR / NVARCHAR / NCLOB    ← N = National，Unicode 字符
   CLOB      （大文本）

【二进制家族】结构与字符家族一一对应
   BINARY → VARBINARY → LONGVARBINARY → BLOB
   全部映射到 byte[]

【日期时间家族】三者语义完全不同，别混用
   DATE       → java.sql.Date       只到「日」
   TIME       → java.sql.Time       只到「时:分:秒」
   TIMESTAMP  → java.sql.Timestamp  日期 + 时间 + 纳秒
   （注：Oracle 的 DATE 列本身含时分秒，这是跨库迁移的头号坑）

【兜底 / 特殊】
   UNDEFINED  未指定 jdbcType
   NULL       显式 SQL NULL
   OTHER      驱动不认识的类型 → 配自定义 TypeHandler
   CURSOR / ARRAY  游标与数组（数据库特有，依赖驱动支持）
```

图解说明：

- 记住「阶梯」方向就够用：整数看**宽度**（byte→long），字符/二进制看**定长→变长→超大**，浮点看**精确 vs 近似**。
- `N` 前缀（`NCHAR`/`NVARCHAR`/`NCLOB`）表示 Unicode 字符集，在多语言场景与 `CLOB` 区分开；Oracle 的 `NVARCHAR2`、MySQL 的 `utf8mb4` 都属于这一类的具体实现。
- 「兜底三兄弟」区分方式：`UNDEFINED` = 我没写，`NULL` = 我明确要传 SQL NULL，`OTHER` = 驱动不认识、需要自定义 TypeHandler 接管。

其中 `OTHER`、`UNDEFINED`、`NULL` 属于「兜底」类型：`OTHER` 常用于驱动无法识别的自定义类型（配合自定义 `TypeHandler`），`NULL` 表示显式的 SQL `NULL`，`UNDEFINED` 表示未指定 jdbcType。

## 三、JDBC Type → Java Type → Oracle → MySQL 对照表（原文表格）

下表按原文记录整理，共四列；原文留空的单元格保持为空。

| JDBC Type | Java Type | Oracle | MySQL |
| --- | --- | --- | --- |
| CHAR | String | CHAR | CHAR |
| VARCHAR | String | VARCHAR | VARCHAR |
| LONGVARCHAR | String | LONG | VARCHAR |
| NUMERIC | java.math.BigDecimal | NUMERIC\NUMBER | NUMERIC |
| DECIMAL | java.math.BigDecimal | DECIMAL | DECIMAL |
| BIT | boolean | BIT | |
| BOOLEAN | boolean | | |
| TINYINT | byte | TINYINT | |
| SMALLINT | short | SMALLINT | SMALLINT |
| INTEGER | int | INTEGER | INTEGER |
| BIGINT | long | BIGINT | |
| REAL | float | REAL | REAL |
| FLOAT | double | FLOAT | FLOAT |
| DOUBLE | double | NUMBER | DOUBLE |
| BINARY | byte[] | | |
| VARBINARY | byte[] | | |
| LONGVARBINARY | byte[] | | |
| DATE | java.sql.Date | DATE | DATE |
| TIME | java.sql.Time | | |
| TIMESTAMP | java.sql.Timestamp | TIMESTAMP | TIMESTAMP\DATATIME |
| CLOB | Clob | CLOB | CLOB |
| BLOB | Blob | BLOB | BLOB |
| ARRAY | array | | |
| DISTINCT | mapping of underlying type | | |
| STRUCT | Struct | | |
| REF | Ref | | |
| DATALINK | java.net.URL | | |

> 备注：
> 1. `TIMESTAMP\DATATIME` 是原文导出时把「TIMESTAMP / DATETIME」合并成了一行，并且 `DATATIME` 是 `DATETIME` 的笔误；MySQL 中常见的是 `DATETIME` 与 `TIMESTAMP` 两种列类型。
> 2. `DATALINK` 行末的 `[color=red][/color]` 是 OneNote 的样式残留标记，不是内容。
> 3. `DISTINCT` 在 JDBC 规范中的含义是「映射到底层类型」（mapping of underlying type），即它本身不是一个独立的物理类型。
> 4. 这张表是**常用对应关系**的速查，不是严格的一一映射；实际映射由**驱动**、**MyBatis 版本**、**数据库版本**共同决定，遇到边界情况请以实际验证为准（**版本敏感内容以具体版本为准**）。

### 3.1 读懂这张表的几个关键点

- **`NUMERIC` / `DECIMAL` 对应 `java.math.BigDecimal`**。凡是涉及金额、利率等需要精确计算的场景，都应使用 `BigDecimal` + `DECIMAL/NUMERIC`，不要用 `float`/`double`（二进制浮点会有精度误差）。
- **`FLOAT` → `double`、`REAL` → `float`**：JDBC 规范中 `FLOAT` 的 Java 映射是 `double`，`REAL` 才是 `float`，这与数据库里 `FLOAT` 的直观印象不同，容易写错。
- **Oracle 用 `NUMBER` 覆盖了大量数值类型**。`NUMBER` 可以表示整数、小数、定点数，所以 Oracle 中 `double`/`BigDecimal` 常落到 `NUMBER`；Oracle 没有独立的 `BOOLEAN` 列类型（在早期版本中），布尔值通常用 `NUMBER(1)` 或 `CHAR(1)` 存储。
- **MySQL 的 `BOOLEAN` 是 `tinyint(1)` 的别名**。所以 MySQL 里 `boolean` 字段读出来可能是 `Integer`/`Boolean`，取决于驱动与 MyBatis 的 TypeHandler 配置。
- **日期时间三者不是一回事**：`DATE`（日期）、`TIME`（时间）、`TIMESTAMP`（日期+时间）对应 Java 的 `java.sql.Date`、`java.sql.Time`、`java.sql.Timestamp`，它们都是 `java.util.Date` 的子类，但语义不同；日常开发中更推荐用 Java 8 的 `LocalDate`/`LocalTime`/`LocalDateTime`（MyBatis 3.4.5 及以上内置了对应 TypeHandler，具体支持情况以版本为准）。
- **`CLOB` / `BLOB` 对应 `java.sql.Clob` / `java.sql.Blob`**。实际开发中更常用 `String` / `byte[]` 映射大字段，MyBatis 会自动处理读写；直接用 `Clob`/`Blob` 对象操作更灵活但代码更复杂。

这张表为什么「不是一一映射」——三列之间是**多对多**关系：

```mermaid
flowchart LR
    subgraph JAVA["Java 类型（一个 Java 类型可对应多个 JDBC 类型）"]
        J1["String"]
        J2["BigDecimal"]
        J3["byte[]"]
        J4["java.sql.Date"]
    end
    subgraph JDBC["JDBC 标准类型（中立层）"]
        K1["CHAR / VARCHAR / LONGVARCHAR<br/>NCHAR / NVARCHAR / CLOB"]
        K2["NUMERIC / DECIMAL"]
        K3["BINARY / VARBINARY<br/>LONGVARBINARY / BLOB"]
        K4["DATE"]
        K5["TIMESTAMP"]
    end
    subgraph ORA["Oracle 列类型"]
        O1["CHAR / VARCHAR2 / LONG / CLOB"]
        O2["NUMBER（一个类型覆盖<br/>整数 / 小数 / 定点）"]
        O3["RAW / BLOB"]
        O4["DATE（含时分秒！）"]
        O5["TIMESTAMP"]
    end
    subgraph MY["MySQL 列类型"]
        M1["CHAR / VARCHAR / TEXT"]
        M2["DECIMAL / NUMERIC"]
        M3["BINARY / VARBINARY / BLOB"]
        M4["DATE（只到日）"]
        M5["DATETIME / TIMESTAMP"]
    end
    J1 --> K1
    J2 --> K2
    J3 --> K3
    J4 --> K4
    J4 --> K5
    K1 --> O1
    K1 --> M1
    K2 --> O2
    K2 --> M2
    K3 --> O3
    K3 --> M3
    K4 --> O4
    K4 --> M4
    K5 --> O5
    K5 --> M5
    O2 -.同一个 NUMBER<br/>Java 侧可能是 BigDecimal / Long / Double.-> J2
```

图解说明：

- 「多对多」有两层含义：一是**一个 Java 类型对应多个 JDBC 类型**（`String` 可以是 `VARCHAR` 也可以是 `CLOB`），二是**同一个数据库类型对应多个 Java 类型**（Oracle `NUMBER` 读出来可能是 `BigDecimal`、`Long` 或 `Double`，取决于列的精度/标度）。
- 所以「不写 `javaType`/`jdbcType`」时 MyBatis 只能猜，猜错的典型表现是 `NUMBER` 读成 `BigDecimal` 而你期望 `Long`。
- 最容易跨库踩坑的一格是 `DATE`：Oracle 的 `DATE` **含时分秒**，MySQL 的 `DATE` **只到日**——同一份 DDL 语义、同一个 JDBC 常量，行为却不同。

## 四、详细用法：jdbcType 在 MyBatis 中出现在哪里

### 4.1 在 `<resultMap>` 中指定列的 JDBC 类型

```xml
<resultMap id="UserMap" type="com.xtpeach.domain.User">
    <id     column="ID"        property="id"        jdbcType="INTEGER"/>
    <result column="USER_NAME" property="userName"  jdbcType="VARCHAR"/>
    <result column="BALANCE"   property="balance"   jdbcType="DECIMAL"
            javaType="java.math.BigDecimal"/>
    <result column="BIRTHDAY"  property="birthday"  jdbcType="DATE"
            javaType="java.time.LocalDate"/>
    <result column="IS_ACTIVE" property="active"    jdbcType="BIT"
            javaType="java.lang.Boolean"/>
    <result column="REMARK"    property="remark"    jdbcType="CLOB"/>
</resultMap>
```

- `javaType` 描述**属性**的 Java 类型，`jdbcType` 描述**列**的 JDBC 类型；两者都写可以让 MyBatis 更准确地挑选 TypeHandler，也便于排查问题。
- `column` 是结果集中的列名（不是表字段名），`property` 是 Java 属性名。

### 4.2 在参数占位符中指定 jdbcType（插入 null 的关键）

```xml
<insert id="insertUser" parameterType="com.xtpeach.domain.User">
    INSERT INTO T_USER (ID, USER_NAME, BALANCE, BIRTHDAY, REMARK)
    VALUES (
        #{id,        jdbcType=INTEGER},
        #{userName,  jdbcType=VARCHAR},
        #{balance,   jdbcType=DECIMAL, javaType=java.math.BigDecimal},
        #{birthday,  jdbcType=DATE},
        #{remark,    jdbcType=CLOB}
    )
</insert>
```

为什么必须写 `jdbcType`：`PreparedStatement.setNull(index, sqlType)` 需要一个类型参数。如果属性为 `null` 而没有声明 `jdbcType`，MyBatis 默认按 `UNDEFINED`/对象类型处理，驱动可能抛异常。典型报错（Oracle）：

```text
org.springframework.jdbc.UncategorizedSQLException:
  Error setting null parameter.  Most JDBC drivers require that the JdbcType
  for all null parameters be specified for PreparedStatement.setNull.
```

这正是「给可能为 null 的字段补上 jdbcType」这条最佳实践的由来。

同一个 `null` 参数，两条截然不同的路径：

```text
【写了 jdbcType】#{balance, jdbcType=DECIMAL}
   参数值 = null
       ↓
   MyBatis 已知目标类型 DECIMAL
       ↓
   调用 PreparedStatement.setNull(index, Types.DECIMAL)
       ↓
   驱动按 DECIMAL 告诉数据库「这是一个空的十进制值」
       ↓
   插入成功 ✔

【没写 jdbcType】#{balance}
   参数值 = null
       ↓
   MyBatis 只能按 javaType 推断；推断不出就退到 UNDEFINED / ObjectTypeHandler
       ↓
   调用 PreparedStatement.setNull(index, Types.NULL 或 Types.OTHER)
       ↓
   驱动不知道该用什么类型
       ↓
   Oracle 抛「Error setting null parameter」✘
   （MySQL 多数情况能容忍，Oracle 通常不行 —— 所以这是跨库迁移最隐蔽的坑）

【非 null 情况】#{balance, jdbcType=DECIMAL}
   参数值 = 12.34
       ↓
   TypeHandler.setNonNullParameter → ps.setBigDecimal(index, 12.34)
       ↓
   jdbcType 不再起作用（setNull 才是它唯一必须的场合）
```

图解说明：

- `jdbcType` 的**唯一强制场景就是传 `null`**：非 null 时 TypeHandler 能从 Java 对象本身确定该调哪个 `setXxx`，null 时则完全无从判断。
- 这解释了为什么「测试时都是非 null 值、一上线就报 `Error setting null parameter`」——问题在数据而不是代码。
- 建议：**所有可能为 null 的字段一律写 `jdbcType`**，成本极低（多几个字符），收益是彻底消除这类线上事故。

### 4.3 `javaType` 与 `jdbcType` 与 TypeHandler 的关系

MyBatis 查找 TypeHandler 的优先级大致是：

1. `resultMap`/参数上显式指定的 `typeHandler`；
2. 按 `javaType` + `jdbcType` 精确匹配注册的 TypeHandler；
3. 按 `javaType` 匹配；
4. 兜底使用 `ObjectTypeHandler`/`UnknownTypeHandler`。

查找过程是一条「由精确到模糊」的降级链：

```mermaid
flowchart TD
    A["拿到一个映射任务<br/>javaType=J / jdbcType=K"] --> B{"第 1 级<br/>result / 参数上<br/>显式写了 typeHandler?"}
    B -->|是| C["直接用它<br/>最精确，不受全局注册影响"]
    B -->|否| D{"第 2 级<br/>按 javaType + jdbcType<br/>二维精确匹配"}
    D -->|命中| E["用该 TypeHandler<br/>如 String + VARCHAR → StringTypeHandler"]
    D -->|未命中| F{"第 3 级<br/>只按 javaType 匹配"}
    F -->|命中| G["用该 TypeHandler<br/>忽略 jdbcType 差异"]
    F -->|未命中| H["第 4 级 兜底<br/>ObjectTypeHandler / UnknownTypeHandler"]
    H --> I["行为不可控<br/>可能读出意料之外的 Java 类型"]
    E --> J["执行 setNonNullParameter<br/>或 getNullableResult"]
    G --> J
    C --> J
```

图解说明：

- 降级链越往后越「不精确」：第 3 级只看 Java 类型，同一类型在不同列上会走同一个处理器；第 4 级基本等于「交给驱动自己猜」。
- 排查「读出来的类型不对」时，**优先怀疑落在第 3/4 级**：把 `javaType` + `jdbcType` 显式写全，看问题是否消失。
- 全局注册（`mybatis-config.xml` 的 `<typeHandlers>`）会影响所有同类型字段，属于第 2/3 级，会被第 1 级的局部指定覆盖——所以「只想改一个字段」时不要全局注册。

常用内置 TypeHandler（均位于 `org.apache.ibatis.type` 包）：

| TypeHandler | 处理类型 |
| --- | --- |
| `StringTypeHandler` | `String` ↔ `VARCHAR/CHAR` |
| `IntegerTypeHandler` / `LongTypeHandler` | `Integer`/`Long` ↔ 整型 |
| `BigDecimalTypeHandler` | `BigDecimal` ↔ `NUMERIC/DECIMAL` |
| `BooleanTypeHandler` | `Boolean` ↔ `BIT/BOOLEAN` |
| `DateTypeHandler` / `LocalDateTypeHandler` | 日期类型 |
| `BlobTypeHandler` / `ClobTypeHandler` | 大字段 |
| `EnumTypeHandler` / `EnumOrdinalTypeHandler` | 枚举 |
| `ObjectTypeHandler` / `UnknownTypeHandler` | 兜底 |

自定义 TypeHandler 的典型写法：

```java
@MappedJdbcTypes(JdbcType.VARCHAR)   // 声明该处理器负责的 JDBC 类型
@MappedTypes(String.class)           // 声明该处理器负责的 Java 类型
public class MaskedStringTypeHandler extends BaseTypeHandler<String> {
    @Override
    public void setNonNullParameter(PreparedStatement ps, int i, String parameter,
                                    JdbcType jdbcType) throws SQLException {
        ps.setString(i, parameter);
    }

    @Override
    public String getNullableResult(ResultSet rs, String columnName) throws SQLException {
        String v = rs.getString(columnName);
        return v == null ? null : mask(v);
    }

    // getNullableResult(ResultSet, int) / getNullableResult(CallableStatement, int) 需一并实现
    private String mask(String v) {
        return v.length() <= 4 ? "****" : v.substring(0, 2) + "****";
    }
}
```

然后在 `mybatis-config.xml` 中注册：

```xml
<typeHandlers>
    <typeHandler handler="com.xtpeach.handler.MaskedStringTypeHandler"
                 javaType="java.lang.String" jdbcType="VARCHAR"/>
</typeHandlers>
```

也可以直接在 `<result>` 上用 `typeHandler="..."` 指定。**注意**：不同 MyBatis 版本对 `typeHandlers` 的注册与 `jdbcType` 解析细节有差异，行为以具体版本为准。

### 4.4 常见类型处理注意事项

**日期时间**

- `java.sql.Date` 只保留日期，`java.sql.Time` 只保留时间，`java.sql.Timestamp` 保留日期+时间（带纳秒）。把 `Timestamp` 存到 `DATE` 列会丢失时间部分。
- 优先使用 `LocalDate`/`LocalDateTime` 等 JSR-310 类型，避免 `java.util.Date` 的可变性、时区与格式化陷阱。
- Oracle 的 `DATE` 类型**包含时分秒**（与 MySQL 的 `DATE` 语义不同），这一点非常容易造成跨库迁移的坑。
- MySQL 的 `TIMESTAMP` 会做时区换算，`DATETIME` 不做；跨时区部署时选择不同。
- Oracle 对 `DATE`/`TIMESTAMP` 的 jdbcType 选择有讲究：MyBatis 在 Oracle 上曾要求 `jdbcType="DATE"` 而非 `TIMESTAMP`，否则可能报 `ORA-01861` 等错误——具体取决于驱动版本与 Oracle 版本，**以实际验证为准**。

**字符串与空串**

- **Oracle 把空字符串 `''` 当作 `NULL`**。在 Oracle 上 `#{remark}` 传入 `""` 会存成 `NULL`，查询时用 `= ''` 也永远查不到。这是 Oracle 的固有行为，不是 MyBatis 的 bug。
- Oracle 中 `VARCHAR2` 最大长度有限，超长文本应使用 `CLOB`；MySQL 的 `TEXT` 系列同理。

**数值**

- `BigDecimal` 参与比较和计算时注意 `compareTo` 与 `equals` 的区别（`equals` 会比较标度）。
- Oracle `NUMBER` 无精度声明时可能产生 `BigDecimal`，而 MySQL 的 `DECIMAL(10,2)` 则是确定精度。

**布尔**

- MySQL 的 `BOOLEAN`/`tinyint(1)` 映射为 `Boolean` 或 `Integer` 取决于驱动与配置；MyBatis 提供 `BooleanTypeHandler`，也可自定义 `tinyint → Boolean` 的映射。
- Oracle 无原生布尔列类型（较早版本），常用 `NUMBER(1)`/`CHAR(1)`，并用自定义 TypeHandler 统一转成 `Boolean`。

## 五、典型示例

### 示例 1：插入含 null 字段的记录

Mapper 接口：

```java
public interface UserMapper {
    int insertUser(User user);
    User selectById(@Param("id") Long id);
}
```

`UserMapper.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.xtpeach.mapper.UserMapper">

    <resultMap id="UserMap" type="com.xtpeach.domain.User">
        <id     column="ID"        property="id"       jdbcType="INTEGER"/>
        <result column="USER_NAME" property="userName" jdbcType="VARCHAR"/>
        <result column="BALANCE"   property="balance"  jdbcType="DECIMAL"/>
        <result column="BIRTHDAY"  property="birthday" jdbcType="DATE"/>
        <result column="REMARK"    property="remark"   jdbcType="CLOB"/>
    </resultMap>

    <!-- 参数全部标注 jdbcType，避免 null 引发异常 -->
    <insert id="insertUser" parameterType="com.xtpeach.domain.User"
            useGeneratedKeys="true" keyProperty="id" keyColumn="ID">
        INSERT INTO T_USER (USER_NAME, BALANCE, BIRTHDAY, REMARK)
        VALUES (
            #{userName, jdbcType=VARCHAR},
            #{balance,  jdbcType=DECIMAL, javaType=java.math.BigDecimal},
            #{birthday, jdbcType=DATE},
            #{remark,   jdbcType=CLOB}
        )
    </insert>

    <select id="selectById" resultMap="UserMap">
        SELECT ID, USER_NAME, BALANCE, BIRTHDAY, REMARK
        FROM T_USER
        WHERE ID = #{id, jdbcType=INTEGER}
    </select>
</mapper>
```

调用：

```java
User u = new User();
u.setUserName("xtpeach");
u.setBalance(null);     // 为 null，靠 jdbcType 告诉驱动该用 DECIMAL
u.setBirthday(null);
u.setRemark(null);
userMapper.insertUser(u);
```

日志（开启 MyBatis 日志后）形如：

```text
DEBUG [main] - ==>  Preparing: INSERT INTO T_USER (USER_NAME, BALANCE, BIRTHDAY, REMARK) VALUES (?, ?, ?, ?)
DEBUG [main] - ==> Parameters: xtpeach(String), null, null, null
DEBUG [main] - <==    Updates: 1
```

可以看到 null 参数被按声明的 jdbcType 设置；如果不声明，Oracle 驱动就可能抛出前面提到的 `Error setting null parameter` 异常。

这条 `insertUser` 从调用到落库的完整时序：

```mermaid
sequenceDiagram
    participant A as 业务代码
    participant M as MyBatis
    participant TH as TypeHandler
    participant PS as PreparedStatement
    participant DB as 数据库（Oracle / MySQL）
    A->>M: userMapper.insertUser(u)
    M->>M: 解析 UserMapper.xml<br/>找到 id=insertUser 的语句
    M->>M: 把 #{userName, jdbcType=VARCHAR} 等<br/>解析成 ParameterMapping 列表
    Note over M: 打印 ==> Preparing: INSERT ... (?, ?, ?, ?)
    loop 每个参数
        M->>M: 按 javaType + jdbcType<br/>查 TypeHandler 注册表
        M->>TH: setParameter(index, value, jdbcType)
        alt value != null
            TH->>PS: setNonNullParameter<br/>ps.setXxx(index, value)
        else value == null
            TH->>PS: ps.setNull(index, Types.DECIMAL)
            Note over PS: 靠 jdbcType 才能填第二个参数
        end
    end
    Note over M: 打印 ==> Parameters: xtpeach(String), null, null, null
    M->>PS: executeUpdate()
    PS->>DB: 带参 SQL（预编译，参数不拼进 SQL 文本）
    DB-->>PS: 影响行数 1
    PS-->>M: 返回 1
    Note over M: 打印 <== Updates: 1
    M-->>A: 返回 1
```

图解说明：

- 参数**从不拼接进 SQL 文本**，而是以 `?` 占位 + `setXxx` 的方式传给数据库——这也是 `#{}` 能防 SQL 注入的根本原因（`${}` 才会拼接，才有注入风险）。
- 打印 `Parameters:` 那一行是排查类型问题最直接的入口：括号里就是参数实际的 Java 类型，`null` 没有类型正是需要 `jdbcType` 的信号。
- 整条链路里 `jdbcType` 只在 `value == null` 那一格起了决定性作用，其他时候都是「可选的精确化提示」。

### 示例 2：核对实际使用的 TypeHandler

```bash
# 打开 MyBatis 日志，观察每条语句的 Preparing / Parameters / Total 行
# log4j / logback 中把 com.xtpeach.mapper 包级别设为 DEBUG
```

在 Spring Boot 中也可以通过 `logging.level.com.xtpeach.mapper=debug` 开启。若发现类型被转成了意料之外的 Java 类型（例如 `NUMBER` 读成 `BigDecimal` 而不是 `Long`），就在 `<result>` 上显式补 `javaType`/`jdbcType`，或自定义 TypeHandler。

## 六、常见问题与注意事项

1. **null 参数报错**：给所有可能为 null 的参数补 `jdbcType`，这是最常见也最容易规避的问题。
2. **枚举名写错**：`jdbcType` 的取值必须是 `JdbcType` 枚举名（全大写，如 `INTEGER`、`VARCHAR`），写错会在解析 mapper 时直接报错，而不是被忽略。
3. **`jdbcType` 只影响参数绑定与结果读取，不改变数据库列类型**。列类型由 DDL 决定。
4. **不同数据库对同一 JDBC 类型的行为不同**。Oracle 的 `DATE` 含时间、MySQL 的 `DATE` 不含；Oracle 无布尔类型；MySQL 的 `BOOLEAN` 是 `tinyint(1)`。
5. **Oracle 空串等于 NULL**，插入 `""` 会变成 NULL，用 `= ''` 查询不到。
6. **大字段（`CLOB`/`BLOB`）的读写**：`Clob`/`Blob` 对象的读取必须在 `ResultSet` 有效期内完成，否则会报「连接已关闭」；建议直接映射成 `String`/`byte[]`。
7. **不要用 `float`/`double` 存金额**，统一 `BigDecimal` + `DECIMAL/NUMERIC`。
8. **时区问题**：`TIMESTAMP` 与 `LocalDateTime` 的转换受 JDBC 连接参数（`serverTimezone` 等）和 JVM 默认时区影响，跨时区部署务必验证。
9. **驱动与版本差异**：MyBatis 版本、JDBC 驱动版本、数据库版本三者都会影响类型映射（尤其日期与布尔）。升级后应回归验证关键查询。
10. **`typeHandler` 覆盖要谨慎**：全局注册的 TypeHandler 会影响所有同类型字段，建议只在确有需要时注册，或在单个 `<result>`/参数上局部指定。

## 七、补充：类型映射的进阶话题

### 7.1 类型别名（typeAliases）与 `jdbcType` 的关系

MyBatis 的 `<typeAliases>` 是给**Java 类型**起短名字的机制，与 `jdbcType`（JDBC 类型）属于两个维度，不要混淆：

```xml
<typeAliases>
    <package name="com.xtpeach.domain"/>   <!-- 扫描包，类名即别名（首字母小写） -->
    <typeAlias type="java.math.BigDecimal" alias="decimal"/>
</typeAliases>
```

有了别名后，`resultMap` 的 `type`、参数占位符的 `javaType` 都可以写短名：

```xml
<resultMap id="UserMap" type="User">
    <result column="BALANCE" property="balance" javaType="decimal" jdbcType="DECIMAL"/>
</resultMap>
```

注意：别名只影响 Java 侧的类型书写，`jdbcType` 仍然必须是 `JdbcType` 枚举名（全大写）。

### 7.2 枚举类型的处理

枚举是类型映射中最容易出问题的场景之一，MyBatis 提供两种内置处理器：

| 处理器 | 存储内容 | 说明 |
| --- | --- | --- |
| `EnumTypeHandler` | 枚举**名字**（`name()`） | 默认行为，可读性好，但改枚举名会影响历史数据 |
| `EnumOrdinalTypeHandler` | 枚举**序号**（`ordinal()`） | 存储紧凑，但调整枚举定义顺序会破坏数据 |

若数据库里存的是自定义编码（例如 `"Y"`/`"N"`、`1`/`0`），应自定义 TypeHandler：

```java
@MappedTypes(Status.class)
public class StatusTypeHandler extends BaseTypeHandler<Status> {
    @Override
    public void setNonNullParameter(PreparedStatement ps, int i, Status parameter,
                                    JdbcType jdbcType) throws SQLException {
        ps.setString(i, parameter.getCode());
    }

    @Override
    public Status getNullableResult(ResultSet rs, String columnName) throws SQLException {
        String code = rs.getString(columnName);
        return code == null ? null : Status.of(code);
    }

    // 另需实现 getNullableResult(ResultSet, int) 与 getNullableResult(CallableStatement, int)
}
```

### 7.3 JSON、集合等复杂类型的映射

- **JSON 字段**：数据库里以 `VARCHAR`/`TEXT` 存储 JSON 字符串时，可用自定义 TypeHandler 把 Java 对象与 JSON 字符串互转（配合 Jackson/Gson）；
- **数组/集合**：MyBatis 不会自动把一行拆成集合，多行结果需通过 `<collection>` 嵌套映射；数据库里的 `ARRAY` 类型（PostgreSQL、Oracle）则需要专门支持 ARRAY 的 TypeHandler，具体支持情况取决于数据库驱动与 MyBatis 版本；
- **表字段映射到对象**：`<association>` / `<collection>` 负责关联映射，与 `jdbcType` 正交，不要混为一谈。

### 7.4 类型不匹配时的通用排查步骤

1. 打开 MyBatis 日志，确认实际执行的 SQL、参数值与参数类型（`Parameters:` 行会打印值的 Java 类型，如 `null`、`xtpeach(String)`、`12(Integer)`）；
2. 核对 `<resultMap>` 的 `column` 与 `property` 是否写对（列名大小写、是否使用了别名）；
3. 显式补上 `javaType`/`jdbcType`，看问题是否消失——若消失，说明是 TypeHandler 自动推断选错了；
4. 检查数据库列的实际类型（`DESC table` / `SHOW COLUMNS`），确认与预期的 JDBC 类型一致；
5. 换驱动版本或升级 MyBatis 后回归验证；仍无法确定时，写一个最小复现用例单独验证 TypeHandler。

把五步串成一张排查决策图：

```mermaid
flowchart TD
    A["现象：读出的类型 / 值不对<br/>或插入时报错"] --> B{"日志里 Parameters:<br/>打印的 Java 类型符合预期?"}
    B -->|否| B1["问题在写入侧<br/>检查 javaType / jdbcType / 自定义 TypeHandler"]
    B -->|是| C{"resultMap 的 column<br/>与 property 写对了吗?"}
    C -->|否| C1["列名大小写 / 别名 / 拼写错误<br/>改 resultMap"]
    C -->|是| D{"补全 javaType + jdbcType<br/>后问题消失?"}
    D -->|是| D1["确认是 TypeHandler 自动推断选错<br/>保留显式声明作为契约"]
    D -->|否| E{"数据库列的实际类型<br/>与预期一致吗?"}
    E -->|否| E1["DDL 与预期不符<br/>或跨库迁移漏改<br/>改 DDL / 调整 Java 类型"]
    E -->|是| F{"换驱动版本或升级 MyBatis<br/>后仍复现?"}
    F -->|是| F1["写最小复现用例<br/>单独验证 TypeHandler 行为"]
    F -->|否| F2["属于版本差异<br/>锁定版本 + 回归验证关键查询"]
```

图解说明：

- 排查顺序是「**从近到远**」：先看 MyBatis 日志（离代码最近），再看映射配置，再看 DDL（离代码最远），不要一上来就怀疑数据库。
- 第 3 步「补全 `javaType`/`jdbcType` 后问题是否消失」是**分水岭**：消失说明是推断选错，不消失说明问题在类型映射之外（多半是 DDL 或驱动）。
- 涉及金额、精度、时区、大字段的字段，排查完必须补一个**读写往返单测**（写入再读出，断言值与类型一致），防止问题复发。

## 八、补充：不同数据库的典型差异速查

### 8.1 Oracle

- 无原生布尔列类型（较早版本），常用 `NUMBER(1)` 或 `CHAR(1)` 表示布尔，需要自定义 TypeHandler；
- `NUMBER` 一个类型覆盖整数、小数与定点数，Java 侧可能得到 `BigDecimal`、`Long` 或 `Double`，取决于列的精度/标度声明；
- `DATE` **包含时分秒**，与 MySQL 的 `DATE` 语义不同；
- 空字符串 `''` 被当作 `NULL`，比较与查询行为要相应调整；
- 大文本用 `CLOB`（`LONG` 已不推荐），大对象用 `BLOB`；读取 `Clob`/`Blob` 必须在连接有效期内完成；
- 插入 `null` 时若未指定 `jdbcType`，容易出现 `Error setting null parameter` 之类的异常。

### 8.2 MySQL

- `BOOLEAN` 是 `tinyint(1)` 的别名，读出来可能是 `Boolean` 或 `Integer`，取决于驱动与配置；
- `TINYINT`、`SMALLINT`、`INTEGER`/`INT`、`BIGINT` 与 Java 的 `byte`/`short`/`int`/`long` 对应，但驱动可能把数值读成 `Integer`/`Long`，需注意溢出与类型推断；
- `DATETIME` 不做时区换算，`TIMESTAMP` 会按连接时区换算；跨时区部署时必须明确 `serverTimezone` 等连接参数；
- 字符串类型 `CHAR`/`VARCHAR`/`TEXT` 系列，长度与字符集（`utf8mb4`）会影响存储与比较行为；
- 二进制类型 `BINARY`/`VARBINARY`/`BLOB` 系列对应 `byte[]`，注意 `BINARY` 不足长度时会补零。

同一份 Java 代码在两个库上的行为差异对照：

```text
                        Oracle                        MySQL
                ┌─────────────────────────┐   ┌─────────────────────────┐
  布尔          │ 无原生 BOOLEAN 列类型     │   │ BOOLEAN = tinyint(1)     │
                │ 常用 NUMBER(1) / CHAR(1) │   │ 读出可能是 Boolean/Integer│
                │ → 需自定义 TypeHandler    │   │ → 依赖驱动与配置          │
                └─────────────────────────┘   └─────────────────────────┘
  数值          │ NUMBER 一统天下             │   │ DECIMAL(10,2) 精度确定    │
                │ 精度/标度不同 → BigDecimal  │   │ TINYINT/SMALLINT/INT/     │
                │ 或 Long 或 Double           │   │ BIGINT 各司其职           │
                └─────────────────────────┘   └─────────────────────────┘
  日期          │ DATE 含 时:分:秒  ★         │   │ DATE 只到「日」            │
                │ TIMESTAMP 含纳秒            │   │ DATETIME 不做时区换算     │
                │                             │   │ TIMESTAMP 按连接时区换算  │
                └─────────────────────────┘   └─────────────────────────┘
  空串          │ '' == NULL  ★              │   │ '' 就是空串，与 NULL 不同  │
                │ 插入 "" 存成 NULL           │   │ 插入 "" 存成 ""            │
                │ WHERE x = '' 永远查不到     │   │ WHERE x = '' 能查到        │
                └─────────────────────────┘   └─────────────────────────┘
  大字段        │ CLOB / BLOB（LONG 已不推荐）│   │ TEXT 系列 / BLOB          │
                │ 必须在连接有效期内读完       │   │ 同样建议直接映射 String/  │
                │                             │   │ byte[]                    │
                └─────────────────────────┘   └─────────────────────────┘
  null 参数     │ 未写 jdbcType 常报错 ★      │   │ 多数情况能容忍            │
                └─────────────────────────┘   └─────────────────────────┘

  ★ = 跨库迁移时最容易踩的三个坑
```

图解说明：

- 三颗星是迁移时必须逐个确认的：**Oracle `DATE` 含时分秒**、**Oracle 空串即 NULL**、**Oracle 对 null 参数的 jdbcType 强制要求**。
- 前两个是数据库的固有语义，不是 MyBatis 的 bug，**不能靠换框架解决**，只能改 DDL 或改查询条件（例如用 `IS NULL` 而不是 `= ''`）。
- 第三个是驱动行为差异，靠在 mapper 里显式写 `jdbcType` 就能一次性根治，成本最低收益最高。
- 跨库迁移或升级驱动后，务必重新跑一遍类型往返测试（写入再读出），**以实际验证结果为准**。

### 8.3 通用建议

- 用 DDL 的实际类型反推 JDBC 类型，再决定 Java 类型，而不是反过来；
- 在 `resultMap` 中显式写清 `javaType`/`jdbcType`，把隐式推断变成显式契约；
- 涉及金额、精度、时区、大字段的字段，必须写单测覆盖读写往返（写入再读出，断言值与类型一致）；
- 跨库迁移或升级驱动/MyBatis 版本后，重新跑一遍类型往返测试，**以实际验证结果为准**。

## 九、补充：动态 SQL 与批量操作中的 jdbcType

在 `<foreach>` 批量插入、`WHERE` 动态条件中，jdbcType 同样需要标注，因为这些场景最容易出现 null 参数：

```xml
<!-- 批量插入：列表元素中的字段同样要声明 jdbcType -->
<insert id="batchInsert">
    INSERT INTO T_USER (USER_NAME, BALANCE, BIRTHDAY, REMARK)
    VALUES
    <foreach collection="list" item="u" separator=",">
        (#{u.userName, jdbcType=VARCHAR},
         #{u.balance,  jdbcType=DECIMAL, javaType=java.math.BigDecimal},
         #{u.birthday, jdbcType=DATE},
         #{u.remark,   jdbcType=CLOB})
    </foreach>
</insert>

<!-- 动态条件：可选条件中的参数也要能安全处理 null -->
<select id="search" resultMap="UserMap">
    SELECT ID, USER_NAME, BALANCE, BIRTHDAY, REMARK
    FROM T_USER
    <where>
        <if test="userName != null and userName != ''">
            AND USER_NAME = #{userName, jdbcType=VARCHAR}
        </if>
        <if test="balance != null">
            AND BALANCE &gt;= #{balance, jdbcType=DECIMAL}
        </if>
        <if test="startDate != null">
            AND BIRTHDAY &gt;= #{startDate, jdbcType=DATE}
        </if>
    </where>
    ORDER BY ID
</select>
```

要点：

- 批量操作使用 `foreach` 拼接时，SQL 长度受数据库限制（`max_allowed_packet`、Oracle 的表达式长度上限等），数据量大时应分批提交；
- 动态条件里如果允许参数为 null，务必写 jdbcType；
- `&gt;`、`&lt;` 是 XML 转义写法，避免与标签语法冲突；`<![CDATA[ ... ]]>` 是另一种等价做法；
- 排序字段、动态列名不能用 `#{}`（会被当作参数占位符），需用 `${}` 并自行做好白名单校验，防止 SQL 注入。

## 十、小结

- JDBC 标准类型（`java.sql.Types`）是 Java 与数据库之间的中立类型层，MyBatis 用 `JdbcType` 枚举（`BIT`、`FLOAT`、`CHAR`、`TIMESTAMP`、`OTHER`、`UNDEFINED`、`TINYINT`、`REAL`、`VARCHAR`、`BINARY`、`BLOB`、`NVARCHAR`、`SMALLINT`、`DOUBLE`、`LONGVARCHAR`、`VARBINARY`、`CLOB`、`NCHAR`、`INTEGER`、`NUMERIC`、`DATE`、`LONGVARBINARY`、`BOOLEAN`、`NCLOB`、`BIGINT`、`DECIMAL`、`TIME`、`NULL`、`CURSOR`、`ARRAY`）与之对应。
- 映射链路是「列的 JDBC 类型 → TypeHandler → Java 类型」。`javaType` 与 `jdbcType` 共同决定使用哪个 TypeHandler。
- 在 `<resultMap>` 与参数占位符 `#{...}` 中显式声明 `jdbcType`，是避免 null 参数异常、提高映射准确性的关键实践。
- 常见对应关系：`CHAR/VARCHAR` ↔ `String`；`NUMERIC/DECIMAL` ↔ `BigDecimal`；`REAL` ↔ `float`，`FLOAT/DOUBLE` ↔ `double`；`BINARY/VARBINARY/LONGVARBINARY` ↔ `byte[]`；`DATE/TIME/TIMESTAMP` ↔ `java.sql.Date/Time/Timestamp`；`CLOB` ↔ `Clob`/`String`，`BLOB` ↔ `Blob`/`byte[]`。
- 跨库（Oracle / MySQL）迁移时要特别注意：`NUMBER` 的通用性、Oracle `DATE` 含时间、Oracle 空串即 NULL、MySQL 布尔即 `tinyint(1)`、MySQL `TIMESTAMP` 与 `DATETIME` 的时区差异。
- 遇到映射问题先开日志看实际参数与结果，再用显式 `javaType`/`jdbcType` 或自定义 TypeHandler 修正；涉及具体版本行为时，以实际环境验证为准。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
