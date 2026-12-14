---
title: Java<各种对象>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<各种对象>

## 一、背景：为什么会有这么多「对象」

在早期的 Java 企业级开发（J2EE 时代）里，一个业务请求往往要穿过多个层次：页面展示层（Web/UI）、服务层（Service）、数据访问层（DAO）以及最底层的数据库。每一层关心的东西不一样：

- 页面层只关心「屏幕上要显示什么」；
- 服务层关心「业务规则怎么处理」；
- 数据访问层关心「表结构长什么样、SQL 怎么写」。

如果让一个类同时承担所有职责，就会出现「一个 `User` 类既映射数据库表、又带业务方法、还塞了页面要展示的格式化字段」的局面，改动任何一层的需求都会波及全部。分层架构（Layered Architecture）正是为了隔离这种变化，而**每一层都有自己偏好的数据结构**，这些数据结构在 Java 领域里被起了很多名字：PO、DO、DTO、VO、BO、TO、POJO、DAO……

需要特别强调的是：**这些命名并不是 Java 语言规范或 J2EE 标准强制规定的**，它们多数来自 Sun 的 J2EE 设计模式、Martin Fowler 的企业应用架构模式，以及阿里巴巴 Java 开发手册等业界规约。不同团队、不同框架对同一个缩写可能有不同解释（例如 VO 在某些团队里指 View Object，在另一些团队里指 Value Object）。因此真正重要的不是名字，而是**「这一层用这个对象承载什么职责」**。下面按数据流动的方向逐个说明。

## 二、概念逐条解析

### 1. PO（Persistent Object）持久对象

> 在 o/r 映射的时候出现的概念，如果没有 o/r 映射，没有这个概念存在了。

PO 是与数据库表结构一一对应的对象，通常由 ORM 框架（MyBatis、Hibernate、iBATIS 等）生成或手工编写。一个 PO 实例对应表中的一行记录，多条记录就构成一个 PO 的集合。

关键约束：

- **PO 中不应该包含任何对数据库的操作**，它只是数据载体；
- 字段与表列类型对应，必要时用注解或 XML 描述映射关系；
- 通常对应数据模型（数据库）本身，有的地方会把少量与持久化相关的逻辑（如状态流转）放在里面，但不推荐。

```java
// 对应数据库表 t_user 的一条记录
public class UserPO {
    private Long id;
    private String userName;
    private String passwordHash;
    private Integer status;      // 0-禁用 1-启用
    private Date gmtCreate;
    private Date gmtModified;
    // 仅 getter / setter，不含任何 JDBC、SQL 调用
}
```

### 2. DO（Domain Object）领域对象

> 就是从现实世界中抽象出来的有形或无形的业务实体。

DO 来自领域驱动设计（DDD, Domain-Driven Design），指从现实世界中抽象出来的**有形或无形的业务实体**。它强调的是业务语义，而不是存储结构：一个「订单」DO 内部可能聚合了订单明细、收货地址、支付信息，并且带有「是否可取消」「已支付金额」这类由业务规则推导出来的方法。

需要注意业界存在歧义：

- 在 DDD 语境下，DO 是 Domain Object（领域对象），通常带业务行为；
- 在阿里巴巴 Java 开发手册里，DO 被定义为 **Data Object（数据对象）**，并要求命名成 `xxxDO`，`xxx` 即数据表名，相当于上面的 PO。

两种理解在实践中都常见，判断标准是**看团队规约怎么定义**，跟同一个项目里其他人保持一致比选哪一种更重要。

### 3. TO（Transfer Object）数据传输对象

> 在应用程序不同 tie（关系）之间传输的对象。

TO 是早期 J2EE 模式里的术语，指在应用程序不同「tie（关系）」之间传输的对象。这里的「tie」可以理解为应用内部不同模块、不同子系统之间的调用边界。TO 只携带数据，不带行为，用于跨越边界时的序列化传输。

### 4. DTO（Data Transfer Object）数据传输对象

> 这个概念来源于 J2EE 的设计模式，原来的目的是为了 EJB 的分布式应用提供粗粒度的数据实体，以减少分布式调用的次数，从而提高分布式调用的性能和降低网络负载。

DTO 与 TO 语义高度重叠。经典 J2EE 场景中，EJB 是远程对象，一次远程方法调用（RPC）的网络开销远大于本地调用，因此把「一次业务操作需要的全部字段」打包成一个**粗粒度**的数据实体一次传过去，把原本 N 次远程调用压缩成 1 次，这就是 DTO 的原始动机。

在现代应用里，DTO 通常被泛指为**展示层与服务层之间、或服务与服务之间的数据传输对象**。它的典型特征：

- 字段是「按调用方需要」裁剪或聚合过的，与数据库表无关；
- 可以把多个 PO 的字段拼在一起（例如订单 + 用户名），减少前端多次请求；
- 通常可序列化（实现 `Serializable`），以便跨网络传输。

```java
// 服务层对外返回的聚合结果，前端一次拿全
public class OrderDetailDTO implements Serializable {
    private static final long serialVersionUID = 1L;
    private Long orderId;
    private String orderNo;
    private String buyerNickName;   // 来自 t_user，跨表聚合
    private BigDecimal payAmount;
    private List<OrderItemDTO> items;
}
```

### 5. VO（Value Object）值对象

> 通常用于业务层之间的数据传递，和 PO 一样也是仅仅包含数据而已。但应是抽象出的业务对象，可以和表对应，也可以不，这根据业务的需要。用 new 关键字创建，由 GC 回收的。

VO 是最容易产生歧义的缩写，业界至少有两种用法：

1. **Value Object（值对象）**：本文原始笔记采用的说法，指业务层之间传递的、只含数据的对象，由 `new` 创建、GC 回收，可以与表对应也可以不对应；
2. **View Object（展示对象）**：阿里巴巴规约采用的说法，xxx 一般为网页名称，专供前端展示。

此外在 DDD 中「值对象」还有更严格的含义：**无唯一标识、靠属性值判等、不可变**的对象（如金额、地址、日期区间），通常重写 `equals`/`hashCode` 且不提供 setter。

同一个缩写三种含义，所以**写代码前先确认团队约定**，并在类名后缀上统一（`xxxVO` / `xxxView` / `xxxValue`）以消除歧义。

```java
// 展示层用的 View Object：字段按页面需要裁剪，带格式化后的展示串
public class OrderListVO {
    private String orderNo;
    private String payAmountText;   // "¥129.00"，页面直接渲染
    private String statusText;      // "已支付"
    private String createTimeText;  // "2026-12-14 10:23:11"
}
```

### 6. BO（Business Object）业务对象

> 从业务模型的角度看，见 UML 元件领域模型中的领域对象。封装业务逻辑的 java 对象，通过调用 DAO 方法，结合 PO、VO 进行业务操作。

BO 的核心作用是**把业务逻辑封装为一个对象**。这个对象可以包括一个或多个其他的对象。原始笔记里的经典例子：

> 比如一个简历，有教育经历、工作经历、社会关系等等。我们可以把教育经历对应一个 PO，工作经历对应一个 PO，社会关系对应一个 PO。建立一个对应简历的 BO 对象处理简历，每个 BO 包含这些 PO。这样处理业务逻辑时，我们就可以针对 BO 去处理。

也就是说，BO 是一个**聚合根 + 业务方法**的组合体：

```java
public class ResumeBO {
    private ResumePO base;                    // 主表
    private List<EducationPO> educations;     // 教育经历表
    private List<WorkExperiencePO> works;     // 工作经历表
    private List<SocialRelationPO> relations; // 社会关系表

    /** 业务规则：工作年限满 5 年且本科学历以上才算「资深」 */
    public boolean isSenior() {
        return totalWorkYears() >= 5 && hasBachelorOrAbove();
    }

    private int totalWorkYears() { /* 遍历 works 累加 */ return 0; }
    private boolean hasBachelorOrAbove() { /* 遍历 educations 判断 */ return false; }
}
```

BO 与 DO（Domain Object，DDD 语境）非常接近，区别主要在出发点：BO 强调「封装业务逻辑」，DO 强调「领域模型抽象」。很多团队直接用 DDD 的领域模型替代 BO。

### 7. POJO（Plain Ordinary Java Object）简单无规则 Java 对象

> 纯的传统意义的 java 对象。就是说在一些 Object/Relation Mapping 工具中，能够做到维护数据库表记录的 persistent object 完全是一个符合 Java Bean 规范的纯 Java 对象，没有增加别的属性和方法。我的理解就是最基本的 Java Bean，只有属性字段及 setter 和 getter 方法。

POJO 这个词最早由 Martin Fowler 提出，用来指**不继承任何特定框架类、不实现任何特定接口、不带任何框架注解约束的普通 Java 对象**。它的历史意义在于对抗当时 EJB 2.x 那种「必须继承 `SessionBean`、必须写一堆回调方法」的重量级模型。

POJO 与其他概念的关系是「统称」而不是「并列」：

- 一个 PO、DO、DTO、VO 只要它足够「纯」，都可以叫 POJO；
- 阿里巴巴 Java 开发手册明确：**POJO 是 DO/DTO/BO/VO 的统称，禁止命名成 `xxxPOJO`**。

典型 POJO 的构成：私有字段 + public getter/setter + 必要的 `toString`（以及按需的 `equals`/`hashCode`）。

```java
public class PersonPOJO {
    private String name;
    private int age;
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
    @Override public String toString() { return "PersonPOJO{name='" + name + "', age=" + age + "}"; }
}
```

### 8. DAO（Data Access Object）数据访问对象

> 是一个 sun 的一个标准 j2ee 设计模式，这个模式中有个接口就是 DAO，它负持久层的操作。为业务层提供接口。

DAO 夹在**业务逻辑与数据库资源中间**，配合 VO / PO 提供数据库的 CRUD（Create、Read、Update、Delete）操作。它的价值在于**把数据访问细节（连接、SQL、事务、异常转换）隐藏起来**，让 Service 层不感知底层是 MySQL、Oracle 还是 Redis。

典型分层写法是「一个接口 + 一个实现类」：

```java
public interface UserDAO {
    UserPO selectById(Long id);
    List<UserPO> selectByStatus(Integer status);
    int insert(UserPO user);
    int update(UserPO user);
    int deleteById(Long id);
}

@Repository
public class UserDAOImpl implements UserDAO {
    private final JdbcTemplate jdbcTemplate;
    public UserDAOImpl(JdbcTemplate jdbcTemplate) { this.jdbcTemplate = jdbcTemplate; }

    @Override
    public UserPO selectById(Long id) {
        List<UserPO> list = jdbcTemplate.query(
            "SELECT id, user_name, status FROM t_user WHERE id = ?",
            (rs, rowNum) -> {
                UserPO po = new UserPO();
                po.setId(rs.getLong("id"));
                po.setUserName(rs.getString("user_name"));
                po.setStatus(rs.getInt("status"));
                return po;
            }, id);
        return list.isEmpty() ? null : list.get(0);
    }
    // insert / update / delete 同理
}
```

使用 MyBatis 时实现类往往被 XML Mapper 或接口代理取代，但「DAO 层只做数据存取」的职责边界不变。

## 三、各对象在分层架构中的位置

一个典型的请求链路中数据的形态变化：

```text
浏览器
  │  HTTP JSON
  ▼
Controller（展示层）  ← VO / RequestDTO
  │  转换（MapStruct / 手工 getter-setter）
  ▼
Service（业务层）     ← BO / DTO，承载业务逻辑
  │  调用
  ▼
DAO（数据访问层）     ← PO
  │  SQL
  ▼
数据库
```

对应的转换代码（手工版，工程上常用 MapStruct、BeanUtils 等工具简化）：

```java
public OrderListVO toVO(OrderPO po, UserPO buyer) {
    OrderListVO vo = new OrderListVO();
    vo.setOrderNo(po.getOrderNo());
    vo.setPayAmountText("¥" + po.getPayAmount().setScale(2, RoundingMode.HALF_UP));
    vo.setStatusText(OrderStatusEnum.of(po.getStatus()).getLabel());
    vo.setCreateTimeText(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(po.getGmtCreate()));
    // buyerNickName 来自另一张表，体现 VO 与表结构解耦
    return vo;
}
```

## 四、常见问题与注意事项

1. **不要教条化**。中小型项目如果每一层都搞一套对象，一个字段改动要改四五个类，纯粹是负担。经验做法是：单体 CRUD 应用可以「一个对象贯穿到底」；但**跨进程传输（RPC、对外 API）时必须有独立的 DTO**，避免把数据库结构直接暴露出去。
2. **不要让 PO 泄漏到前端**。直接返回 PO 会带来两个风险：一是敏感字段（如 `passwordHash`）泄露，二是数据库表结构变化会直接打断前端契约。
3. **对象转换要显式**。反射式的 `BeanUtils.copyProperties` 性能差且字段名不一致时静默失败，容易埋坑。更推荐编译期生成代码的 MapStruct，或手写显式转换方法。
4. **命名统一比定义正确更重要**。团队一旦选定 `xxxDO / xxxDTO / xxxVO / xxxBO` 的后缀约定，就应该写进开发规范并配合 Checkstyle / ArchUnit 之类的工具做约束。
5. **别在 VO/DTO 里放业务逻辑**，也别在 PO 里放数据库操作。前者会导致展示规则散落各处，后者会让 PO 无法在脱离数据库的上下文中复用。
6. **序列化兼容**。跨进程传输的 DTO 一旦发布就是外部契约，新增字段时不要改 `serialVersionUID`，不兼容升级时才改。

## 五、实践延伸：贫血模型与充血模型

理解了各层对象的职责之后，还剩一个绕不开的选择：**业务逻辑放在哪里？**

- **贫血模型（Anemic Domain Model）**：DO/PO/DTO 里只有字段与 getter/setter，没有任何业务方法，所有业务规则写在 Service 层。这是目前国内企业应用最主流的写法，优点是分层清晰、对象简单、易于序列化；缺点是业务规则容易散落在多个 Service 方法里，Service 层容易膨胀成「几千行的事务脚本」。
- **充血模型（Rich Domain Model）**：领域对象（DO/BO）自己携带业务方法与不变量校验，Service 只负责编排与事务。DDD 推崇这种方式，优点是业务规则内聚、便于单元测试；缺点是对团队设计能力要求高，与 ORM 框架、序列化框架的配合也更复杂。

以「订单金额不得超过上限」这条规则为例：

```java
// 贫血模型：规则散落在 Service
public void createOrder(OrderDTO dto) {
    if (dto.getPayAmount().compareTo(MAX_AMOUNT) > 0) {
        throw new IllegalArgumentException("金额超限");
    }
    orderDAO.insert(toPO(dto));
}

// 充血模型：规则内聚在对象内部，非法状态无法构造
public class Order {
    private BigDecimal payAmount;
    private Order(BigDecimal payAmount) {
        if (payAmount.compareTo(MAX_AMOUNT) > 0) {
            throw new IllegalArgumentException("金额超限");
        }
        this.payAmount = payAmount;
    }
    public static Order of(BigDecimal payAmount) { return new Order(payAmount); }
}
```

实践建议：**存量 CRUD 系统用贫血模型即可，不必为了「正统」强行充血**；但新做的核心业务域（计费、风控、库存）值得投入充血模型，把最容易出错的业务不变量封装到对象内部。

## 六、对象转换的工程选择

分层多了，转换代码就多。常见方案对比：

| 方案 | 特点 | 适用 |
| --- | --- | --- |
| 手写 getter/setter 赋值 | 显式、可读、性能最好 | 字段少、需要自定义逻辑 |
| MapStruct | 编译期生成代码，类型安全，零反射 | 中大型项目首选 |
| Spring `BeanUtils.copyProperties` | 基于反射，字段名不一致时静默失败 | 不推荐用于关键路径 |
| 序列化后再反序列化（JSON 转换） | 极简但性能差，且会触发类型丢失 | 临时脚本、跨服务调试 |

MapStruct 的基本用法（需要引入 `mapstruct` 与 `mapstruct-processor` 依赖，并确认 IDE 开启注解处理）：

```java
@Mapper(componentModel = "spring")
public interface OrderConverter {
    OrderConverter INSTANCE = Mappers.getMapper(OrderConverter.class);

    // 同名同类型字段自动映射
    OrderPO toPO(OrderDTO dto);

    // 字段名不同或需要格式化时显式指定
    @Mapping(source = "payAmount", target = "payAmountText",
             numberFormat = "#0.00")
    OrderListVO toVO(OrderPO po);
}
```

无论用哪种方式，**核心原则都是显式**：转换逻辑应当能被搜索到、被测试到，避免「字段名改了但转换悄悄不生效」这类隐蔽缺陷。

## 七、小结

| 缩写 | 全称 | 所在层 | 核心职责 |
| --- | --- | --- | --- |
| PO | Persistent Object | 数据访问层 | 与数据库表一一对应，不含数据库操作 |
| DO | Domain Object / Data Object | 领域层 / 数据访问层 | 业务实体抽象（DDD），或数据对象（阿里规约） |
| TO | Transfer Object | 模块边界 | 跨边界传输的数据载体 |
| DTO | Data Transfer Object | 服务层 / 层间 | 粗粒度数据传输，减少远程调用次数 |
| VO | Value Object / View Object | 业务层 / 展示层 | 值对象，或页面展示对象 |
| BO | Business Object | 业务层 | 封装业务逻辑，可聚合多个 PO |
| POJO | Plain Ordinary Java Object | 通用 | 纯 Java Bean，是以上各类对象的统称 |
| DAO | Data Access Object | 数据访问层 | 封装持久层 CRUD，隔离数据库细节 |

一句话概括：**分层架构决定了数据在不同阶段需要不同的形态，这些形态被起了不同的名字；理解它们各自「为谁服务、承载什么职责」，比死记缩写更重要。** 实际项目中请以所在团队的规范为准。

## 相关笔记

- [gradle 下载](gradle%20%E4%B8%8B%E8%BD%BD.md)
- [gradle环境变量配置](gradle%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E9%85%8D%E7%BD%AE.md)
- [intellij idea-快捷键](intellij%20idea-%E5%BF%AB%E6%8D%B7%E9%94%AE.md)
- [intellij idea-简介](intellij%20idea-%E7%AE%80%E4%BB%8B.md)
- [java-jvm 内存模型](java-jvm%20%E5%86%85%E5%AD%98%E6%A8%A1%E5%9E%8B.md)
