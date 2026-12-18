---
title: Java<开发规范/开发指南>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<开发规范/开发指南>

> **一句话**：规范的价值不在于「哪一版」，而在于**统一**——把命名、异常、并发这些无争议的决策提前定死，把人的精力留给真正需要讨论的设计。

## 零、背景：为什么需要开发规范

代码被阅读的次数远多于被编写的次数。一个团队里，命名风格、缩进风格、异常处理方式的差异，会让每次 Code Review 变成格式之争，也会让「读懂别人代码」的成本成倍上升。开发规范的作用就是**把无争议的决策提前定下来**，把人的精力留给真正需要讨论的设计问题。

本手册大量条目参考了业界通行实践（阿里巴巴 Java 开发手册等）。规范中使用了三种约束级别：

- **【强制】**：必须遵守，违反即视为缺陷，Code Review 应当拦截；
- **【推荐】**：强烈建议，除非有明确理由并经过评审，否则应遵守；
- **【参考】**：供参考，是否采用由团队自行决定。

规范不是目的而是手段。真正重要的是**统一**：一个项目内部必须自洽，比「用了哪一版规范」更重要。JDK 版本相关的差异，请以具体版本为准。

本手册的全景结构：

```mermaid
mindmap
  root((Java 开发规范))
    命名风格
      UpperCamelCase 类
      lowerCamelCase 方法变量
      全大写下划线常量
      Impl / Enum / Abstract 后缀
      DO DTO VO BO 分层后缀
    常量定义
      禁止魔法值
      按功能拆分常量类
      五层复用范围
      固定取值用 enum
    代码格式
      4 空格缩进
      大括号与空格
      运算符两侧空格
      单行不超过限定长度
    OOP 规范
      覆写加 Override
      equals 与 hashCode
      包装类型比较用 equals
      访问控制从严
    集合处理
      subList 是视图
      foreach 中不增删
      数组转集合的坑
      Comparator 三大契约
    并发处理
      线程池显式创建
      线程命名
      锁范围最小化
      统一加锁顺序
      volatile 与原子类
    控制语句
      switch 必带 default
      必须用大括号
      少用 if-else 嵌套
    注释规范
      类与方法 Javadoc
      TODO / FIXME 标记人时间
    异常处理
      预检查优于 catch
      不用异常做流程控制
      finally 不 return
      不空吞异常
      区分 checked / unchecked
    日志规范
      统一走 SLF4J 门面
      占位符输出
      带堆栈打 error
      additivity=false
```

图解说明：

- 十个维度互相独立又互相支撑：命名决定可读性，常量与格式决定一致性，OOP/集合/并发决定正确性，异常与日志决定可运维性。
- 左边几支（命名/常量/格式）**可以完全交给工具**（Checkstyle、Spotless、P3C），右边几支（并发/集合/异常）只能靠 Code Review 与测试兜底。
- 落地时不必一次全上：先卡「强制」级条目，再逐步收紧「推荐」级。

---

## 1. 定义与缩略语

## 1. 定义与缩略语

（1）**POJO（Plain Ordinary Java Object）**：在本手册中，POJO 专指只有 setter / getter / toString 的简单类，包括 DO/DTO/BO/VO 等。

（2）**GAV（GroupId、ArtifactId、Version）**：Maven 坐标，是用来唯一标识 jar 包。

（3）**OOP（Object Oriented Programming）**：本手册泛指类、对象的编程处理方式。

（4）**ORM（Object Relation Mapping）**：对象关系映射，对象领域模型与底层数据之间的转换，本文泛指 iBATIS、mybatis 等框架。

（5）**NPE（java.lang.NullPointerException）**：空指针异常。

（6）**SOA（Service-Oriented Architecture）**：面向服务架构，它可以根据需求通过网络对松散耦合的粗粒度应用组件进行分布式部署、组合和使用，有利于提升组件可重用性、可维护性。

（7）**一方库**：本工程内部子项目模块依赖的库（jar 包）。

（8）**二方库**：公司内部发布到中央仓库，可供公司内部其它应用依赖的库（jar 包）。

（9）**三方库**：公司之外的开源库（jar 包）。

（10）**IDE（Integrated Development Environment）**：用于提供程序开发环境的应用程序，一般包括代码编辑器、编译器、调试器和图形用户界面等工具，泛指 IntelliJ IDEA 和 Eclipse。

> 补充：一方库 / 二方库 / 三方库描述的是依赖的**来源层次**。层次越靠内，变更成本越低、影响范围越小；依赖方向应当是「应用依赖二方库、二方库依赖三方库」，反向依赖（一、二方库引用上层应用代码）会造成循环依赖，必须禁止。

---

## 2. 命名风格

### 2.1 基本规则

（1）【强制】代码中的命名均不能以下划线或美元符号开始，也不能以下划线或美元符号结束。

反例：`_name` / `__name` / `$name` / `name_` / `name$` / `name__`

（2）【强制】代码中的命名尽量少使用拼音与英文混合的方式，不允许直接使用中文的方式。说明：正确的英文拼写和语法可以让阅读者易于理解，避免歧义。注意，即使纯拼音命名方式也要避免采用。不动产登记、房产交易等国土行业中常用或特有的名词拼音简写可视同英文。

正例：`cn` / `gtmap` / `svn` / `bdc` / `project` 等行业或国际通用的名称或简写，可视同英文。

反例：`getBdcXmByProId()` / `int 某变量 = 3`

（3）【强制】类名使用 UpperCamelCase 风格，但以下情形例外：DO / BO / DTO / VO / AO / PO 等。

正例：`MarcoPolo` / `UserDO` / `XmlService` / `TcpUdpDeal` / `PromotionId`

反例：`macroPolo` / `UserDo` / `XMLService` / `TCPUDPDeal` / `PromotionID`

（4）【强制】方法名、参数名、成员变量、局部变量都统一使用 lowerCamelCase 风格，必须遵从驼峰形式。

正例：`localValue` / `getHttpMessage()` / `inputUserId`

（5）【强制】常量命名全部大写，单词间用下划线隔开，力求语义表达完整清楚，不要嫌名字长。

正例：`MAX_STOCK_COUNT`

反例：`MAX_COUNT`

（6）【强制】抽象类命名使用 `Abstract` 或 `Base` 开头；异常类命名使用 `Exception` 结尾；测试类命名以它要测试的类名开始，以 `Test` 结尾。

（7）【强制】类型与中括号紧挨相连来定义数组。

正例：定义整形数组 `int[] arrayDemo;`

反例：在 main 参数中，使用 `String args[]` 来定义。

（8）【强制】POJO 类中布尔类型的变量，都不要加 `is` 前缀，否则部分框架解析会引起序列化错误。

反例：定义为基本数据类型 `Boolean isDeleted` 的属性，它的方法也是 `isDeleted()`，RPC 框架在反向解析的时候，「误以为」对应的属性名称是 `deleted`，导致属性获取不到，进而抛出异常。

> 原因：序列化框架（如 Jackson、Fastjson）在「属性名」和「getter 方法名」之间按 JavaBean 规范互相推导。属性 `isDeleted` 的 getter 按惯例会被推导为 `getIsDeleted()`，而手写 `isDeleted()` 会被解析成属性 `deleted`，于是反序列化时找不到 setter。

（9）【强制】包名统一使用小写，点分隔符之间有且仅有一个自然语义的英语单词或行业常用中文拼音首字母缩写。包名统一使用单数形式，但是类名如果有复数含义，类名可以使用复数形式。

正例：应用工具类包名为 `cn.gtmap.estateplat.util`、类名为 `MessageUtils`（此规则参考 spring 的框架结构）

（10）【强制】杜绝完全不规范的缩写，避免望文不知义。行业惯用中文拼音首字母缩写除外。

反例：`AbstractClass`「缩写」命名成 `AbsClass`；`condition`「缩写」命名成 `condi`，此类随意缩写严重降低了代码的可阅读性。

（11）【推荐】为了达到代码自解释的目标，任何自定义编程元素在命名时，使用尽量完整的单词组合来表达其意。

正例：从远程仓库拉取代码的类命名 `PullCodeFromRemoteRepository`。

反例：变量 `int a;` 的随意命名方式。

（12）【推荐】如果模块、接口、类、方法使用了设计模式，在命名时体现出具体模式。说明：将设计模式体现在名字中，有利于阅读者快速理解架构设计理念。

正例：`public class OrderFactory;` `public class LoginProxy;` `public class ResourceObserver;`

（13）【推荐】接口类中的方法和属性不要加任何修饰符号（public 也不要加），保持代码的简洁性，并加上有效的 Javadoc 注释。尽量不要在接口里定义变量，如果一定要定义变量，肯定是与接口方法相关，并且是整个应用的基础常量。

正例：接口方法签名 `void f();` 接口基础常量 `String COMPANY = "gtmap";`

反例：接口方法定义 `public abstract void f();`

说明：JDK8 中接口允许有默认实现，那么这个 `default` 方法，是对所有实现类都有价值的默认实现。

命名风格决策树（遇到「这个该叫什么」时按此走）：

```mermaid
flowchart TD
    A[要起名字] --> B{是什么?}
    B -->|类 / 接口 / 枚举| C[UpperCamelCase]
    B -->|方法 / 变量 / 参数| D[lowerCamelCase]
    B -->|常量 static final| E[全大写 + 下划线 MAX_COUNT]
    B -->|包名| F[全小写 点分隔 不用下划线]
    C --> C1{是实现类?}
    C1 -->|是| C2[接口名 + Impl]
    C1 -->|否| C3{是能力型接口?}
    C3 -->|是| C4[形容词 -able / -ible]
    C3 -->|否| C5{是枚举?}
    C5 -->|是| C6[业务名 + Enum<br/>成员全大写下划线]
    C5 -->|否| C7[普通名词]
    D --> D1{是布尔语义?}
    D1 -->|是| D2[不加 is 前缀<br/>字段名 isDeleted → getter isDeleted]
    D1 -->|否| D3{属于某层对象?}
    D3 -->|是| D4[业务名 + DO/DTO/BO/VO]
    D3 -->|否| D5[动宾结构<br/>get / list / count / save / update / remove]
    E --> E1[禁止魔法值<br/>按功能拆常量类]
```

图解说明：

- 三套风格各管一类标识符：**类用大驼峰、方法变量用小驼峰、常量用全大写下划线**，包名全小写。
- 布尔字段是历史坑最多的地方：字段名不要带 `is`，否则序列化框架与 ORM 会解析出 `deleted` 而不是 `isDeleted`。
- 方法名前缀直接反映返回形态：`get` 单个、`list` 多个、`count` 计数，看名字就知道返回类型。
- 「不加 `is` 前缀」和「常量禁止魔法值」是命名类里最容易违反、也最容易被工具检查出来的两条。

### 2.2 接口和实现类的命名

（14）接口和实现类的命名有两套规则：

1）【强制】对于 Service 和 DAO 类，基于 SOA 的理念，暴露出来的服务一定是接口，内部的实现类用 `Impl` 的后缀与接口区别。

2）【推荐】如果是形容能力的接口名称，取对应的形容词为接口名（通常是 `-able` 的形式）。

正例：`CacheServiceImpl` 实现 `CacheService` 接口。

正例：`AbstractTranslator` 实现 `Translatable`。

（15）【参考】枚举类名建议带上 `Enum` 后缀，枚举成员名称需要全大写，单词间用下划线隔开。

说明：枚举其实就是特殊的常量类，且构造方法被默认强制是私有。

正例：枚举名字为 `ProcessStatusEnum` 的成员名称：`SUCCESS` / `UNKNOWN_REASON`。

### 2.3 Service / DAO 层方法命名规约

- 获取单个对象的方法用 `get` 作前缀。
- 获取多个对象的方法用 `list` 作前缀。
- 获取统计值的方法用 `count` 作前缀。
- 插入的方法用 `save` / `insert` 作前缀。
- 删除的方法用 `remove` / `delete` 作前缀。
- 修改的方法用 `update` 作前缀。

### 2.4 领域模型命名规约

（16）【参考】各层命名规约：

- 数据对象：`xxxDO`，`xxx` 即为数据表名。
- 数据传输对象：`xxxDTO`，`xxx` 为业务领域相关的名称。
- 展示对象：`xxxVO`，`xxx` 一般为网页名称。
- POJO 是 DO/DTO/BO/VO 的统称，**禁止命名成 `xxxPOJO`**。

> 说明：与方法名规约配套。统一前缀后，看方法名就能判断返回形态（单个 / 列表 / 计数），看类名后缀就能判断对象所属层次，能显著降低沟通成本。

分层职责与对象归属图：

```mermaid
flowchart LR
    U[前端 / 客户端] -->|JSON| C[Controller 层<br/>参数校验 / 协议转换]
    C -->|xxxVO ⇄ xxxDTO| S[Service 层<br/>业务逻辑 / 事务边界]
    S -->|xxxBO| S
    S -->|xxxDTO| D[DAO / Mapper 层<br/>只做持久化]
    D -->|xxxDO| DB[(数据库表)]
    DB -->|xxxDO| D
    D --> S
    S --> C
    C -->|xxxVO| U
    X[第三方 RPC / 外部接口] -->|xxxDTO| S
```

图解说明：

- 后缀就是「数据在哪一层」的路标：`VO` 在展示边界、`DTO` 在传输边界、`BO` 在业务内部、`DO` 只在持久化边界。
- **不要跨层直传**：把 `DO` 直接返回给前端，等于把表结构暴露成 API 契约，改字段就会破坏兼容性。
- `Service` 层是事务与业务规则的唯一归属，`Controller` 只做校验和转换，`DAO` 不写业务判断。
- 同一个对象在不同层之间转换时，用显式的转换方法（`toDTO()` / `convert()`），避免 `BeanUtils.copyProperties` 悄悄丢字段。



---

## 3. 常量定义

（1）【强制】不允许任何魔法值（即未经预先定义的常量）直接出现在代码中。

反例：

```java
String key = "Id#taobao_" + tradeId;
cache.put(key, value);
```

正确做法是抽成常量或枚举，让含义显式化、修改点唯一。

（2）【强制】long 或者 Long 初始赋值时，使用大写的 `L`，不能是小写的 `l`，小写容易跟数字 1 混淆，造成误解。

说明：`Long a = 2l;` 写的是数字的 21，还是 Long 型的 2？

（3）【推荐】不要使用一个常量类维护所有常量，按常量功能进行归类，分开维护。

说明：大而全的常量类，非得使用查找功能才能定位到修改的常量，不利于理解和维护。

正例：缓存相关常量放在类 `CacheConsts` 下；系统配置相关常量放在类 `ConfigConsts` 下。

（4）【推荐】常量的复用层次有五层：跨应用共享常量、应用内共享常量、子工程内共享常量、包内共享常量、类内共享常量。

1）跨应用共享常量：放置在第三方库中，通常是 client.jar 中的 constant 目录下。

2）应用内共享常量：放置在一方库中，通常是子模块中的 constant 目录下。

反例：易懂变量也要统一定义成应用内共享常量，两位工程师在两个类中分别定义了表示「是」的变量：

```java
// 类 A 中
public static final String YES = "yes";
// 类 B 中
public static final String YES = "y";
```

`A.YES.equals(B.YES)`，预期是 true，但实际返回为 false，导致线上问题。

3）子工程内部共享常量：即在当前子工程的 constant 目录下。

4）包内共享常量：即在当前包下单独的 constant 目录下。

5）类内共享常量：直接在类内部 `private static final` 定义。

> 原则：**常量的可见范围应当尽可能小**。一个只在本类使用的常量，没必要提升到应用级，否则会造成不必要的耦合，也让「谁能改这个值」的边界变得模糊。

五层复用范围的金字塔（越往上越难改、影响面越大）：

```text
          ┌──────────────────────────────┐
          │ ① 跨应用共享常量             │  client.jar / constant 包
          │   影响所有接入方，改动要评审  │  例：公共错误码、公共枚举
          ├──────────────────────────────┤
          │ ② 应用内共享常量             │  一方库 constant 包
          │   影响整个应用               │  例：CacheConsts / ConfigConsts
          ├──────────────────────────────┤
          │ ③ 子工程内共享常量           │  当前子模块 constant 包
          ├──────────────────────────────┤
          │ ④ 包内共享常量               │  当前包 constant 包
          ├──────────────────────────────┤
          │ ⑤ 类内共享常量               │  private static final
          │   只影响一个类，随便改        │  ← 默认从这里开始
          └──────────────────────────────┘
             ↑ 常量应该「下沉」而不是「上浮」
```

图解说明：

- 判断标准只有一条：**这个值有几个人会用到**。只有一个类用就留在类里，别一上来就丢进 `Consts` 大杂烩。
- 上浮的代价是隐性的：两个类各自定义 `YES = "yes"` / `"y"`，`equals` 永远为 false，这类 bug 只在跨模块交互时暴露。
- 大而全的常量类的问题是「找不到、改不动、没人敢删」，按功能拆成 `CacheConsts` / `ConfigConsts` 才能定位。
- 取值集合固定且带业务含义的，直接用 `enum` 而不是 `int` 常量：编译期就能拦住非法值，还能挂属性和方法。

（5）【推荐】如果变量值仅在一个固定范围内变化用 enum 类型来定义。

说明：如果存在名称之外的延伸属性使用 enum 类型，下面正例中的数字就是延伸信息，表示一年中的第几个季节。

正例：

```java
public enum SeasonEnum {
    SPRING(1), SUMMER(2), AUTUMN(3), WINTER(4);

    int seq;

    SeasonEnum(int seq) {
        this.seq = seq;
    }
}
```

> 用枚举代替 `int` 常量的好处：编译期类型安全、取值范围可见、可携带属性与方法、可在 `switch` 中穷举检查。

---

## 4. 代码格式

### 4.1 大括号与空格

（1）【强制】大括号的使用约定。如果是大括号内为空，则简洁地写成 `{}` 即可，不需要换行；如果是非空代码块则：

1）左大括号前不换行。

2）左大括号后换行。

3）右大括号前换行。

4）右大括号后还有 else 等代码则不换行；表示终止的右大括号后必须换行。

（2）【强制】左小括号和字符之间不出现空格；同样，右小括号和字符之间也不出现空格。

反例：`if (空格 a == b 空格)`

（3）【强制】if/for/while/switch/do 等保留字与括号之间都必须加空格。

（4）【强制】任何二目、三目运算符的左右两边都需要加一个空格。

说明：运算符包括赋值运算符 `=`、逻辑运算符 `&&`、加减乘除符号等。

（5）【强制】采用 4 个空格缩进，禁止使用 tab 字符。

说明：如果使用 tab 缩进，必须设置 1 个 tab 为 4 个空格。IDEA 设置 tab 为 4 个空格时，请勿勾选 *Use tab character*；而在 eclipse 中，必须勾选 *insert spaces for tabs*。

正例（涉及 1-5 点）：

```java
public static void main(String[] args) {
    // 缩进 4 个空格
    String say = "hello";
    // 运算符的左右必须有一个空格
    int flag = 0;
    System.out.println(say);
    // 关键词 if 与括号之间必须有一个空格，括号内的 f 与左括号、0 与右括号不需要空格
    if (flag == 0) {
        // 左大括号前加空格且不换行；左大括号后换行
        System.out.println("world");
    }
    if (flag == 1) {
        System.out.println("ok");
        // 右大括号前换行，右大括号后有 else，不用换行
    } else {
        // 在右大括号后直接结束，则必须换行
    }
}
```

（6）【强制】注释的双斜线与注释内容之间有且仅有一个空格。

正例：

```java
// 这是示例注释，请注意在双斜线之后有一个空格
String ygb = new String();
```

### 4.2 换行

（7）【强制】单行字符数限制不超过 120 个，超出需要换行，换行时遵循如下原则：

1）第二行相对第一行缩进 4 个空格，从第三行开始，不再继续缩进，参考示例。

2）运算符与下文一起换行。

3）方法调用的点符号与下文一起换行。

4）方法调用时，多个参数，需要换行时，在逗号后进行。

5）在括号前不要换行，见反例。

正例：

```java
StringBuffer sb = new StringBuffer();
// 超过 120 个字符的情况下，换行缩进 4 个空格，点号和方法名称一起换行
sb.append("zi").append("xin")
    .append("huang")
    .append("huang")
    .append("huang");
```

反例：

```java
StringBuffer sb = new StringBuffer();
// 超过 120 个字符的情况下，不要在括号前换行
sb.append("zi").append("xin")append
    ("huang");
// 参数很多的方法调用可能超过 120 个字符，不要在逗号前换行
method(args1, args2, args3,
    , argsX);
```

（8）【强制】方法参数在定义和传入时，多个参数逗号后边必须加空格。

正例：下例中实参的 `"a",` 后边必须要有一个空格。

```java
method("a", "b", "c");
```

### 4.3 编码与其它

（9）【强制】IDE 的 text file encoding 设置为 UTF-8；IDE 中文件的换行符使用 Unix 格式，不要使用 Windows 格式。

> 说明：换行符混用（CRLF 与 LF 混杂）会让 diff 变成「整文件都改了」，也让跨平台脚本（shell）执行失败。Git 可通过 `core.autocrlf` 与 `.gitattributes` 统一。

（10）【推荐】没有必要增加若干空格来使某一行的字符与上一行对应位置的字符对齐。

正例：

```java
int a = 3;
long b = 4L;
float c = 5F;
StringBuffer sb = new StringBuffer();
```

说明：增加 `sb` 这个变量，如果需要对齐，则给 a、b、c 都要增加几个空格，在变量比较多的情况下，是非常累赘的事情。

（11）【推荐】不同逻辑、不同语义、不同业务的代码之间插入一个空行分隔开来以提升可读性。

说明：没有必要插入多个空行进行隔开。

---

## 5. OOP 规范

### 5.1 静态访问与覆写

（1）【强制】避免通过一个类的对象引用访问此类的静态变量或静态方法，无谓增加编译器解析成本，直接用类名来访问即可。

（2）【强制】所有的覆写方法，必须加 `@Override` 注解。

说明：`getObject()` 与 `get0bject()` 的问题。一个是字母的 O，一个是数字的 0，加 `@Override` 可以准确判断是否覆盖成功。另外，如果在抽象类中对方法签名进行修改，其实现类会马上编译报错。

### 5.2 参数与接口

（3）【强制】相同参数类型，相同业务含义，才可以使用 Java 的可变参数，避免使用 Object。

说明：可变参数必须放置在参数列表的最后。（提倡同学们尽量不用可变参数编程）

正例：`public User getUsers(String type, Integer ids) {}`

（4）【强制】外部正在调用或者第三方库依赖的接口，不允许修改方法签名，避免对接口调用方产生影响。接口过时必须加 `@Deprecated` 注解，并清晰地说明采用的新接口或者新服务是什么。

（5）【强制】不能使用过时的类或方法。

说明：`java.net.URLDecoder` 中的方法 `decode(String encodeStr)` 这个方法已经过时，应该使用双参数 `decode(String source, String encode)`。接口提供方既然明确是过时接口，那么有义务同时提供新的接口；作为调用方来说，有义务去考证过时方法的新实现是什么。

### 5.3 equals 与包装类型

（6）【强制】Object 的 equals 方法容易抛空指针异常，应使用常量或确定有值的对象来调用 equals。

正例：`"test".equals(object);`

反例：`object.equals("test");`

说明：推荐使用 `java.util.Objects#equals`（JDK7 引入的工具类）。

（7）【强制】所有的相同类型的包装类对象之间值的比较，全部使用 equals 方法比较。

说明：对于 `Integer var = ?` 在 -128 至 127 范围内的赋值，Integer 对象是在 `IntegerCache.cache` 产生，会复用已有对象，这个区间内的 Integer 值可以直接使用 `==` 进行判断，但是这个区间之外的所有数据，都会在堆上产生，并不会复用已有对象，这是一个大坑，推荐使用 equals 方法进行判断。

```java
Integer a = 127, b = 127;
System.out.println(a == b);        // true：命中 IntegerCache
Integer c = 128, d = 128;
System.out.println(c == d);        // false：堆上两个不同对象
System.out.println(c.equals(d));   // true：值比较
```

### 5.4 基本类型与包装类型

（8）关于基本数据类型与包装数据类型的使用标准如下：

1）【强制】所有的 POJO 类属性必须使用包装数据类型。

2）【强制】RPC 方法的返回值和参数必须使用包装数据类型。

3）【推荐】所有的局部变量使用基本数据类型。

说明：POJO 类属性没有初值是提醒使用者在需要使用时，必须自己显式地进行赋值，任何 NPE 问题，或者入库检查，都由使用者来保证。

正例：数据库的查询结果可能是 null，因为自动拆箱，用基本数据类型接收有 NPE 风险。

反例：比如显示成交总额涨跌情况，即正负 x%，x 为基本数据类型，调用的 RPC 服务，调用不成功时，返回的是默认值，页面显示为 0%，这是不合理的，应该显示成中划线。所以包装数据类型的 null 值，能够表示额外的信息，如：远程调用失败，异常退出。

（9）【强制】定义 DO/DTO/VO 等 POJO 类时，不要设定任何属性默认值。

反例：POJO 类的 `gmtCreate` 默认值为 `new Date();` 但是这个属性在数据提取时并没有置入具体值，在更新其它字段时又附带更新了此字段，导致创建时间被修改成当前时间。

### 5.5 序列化与构造

（10）【强制】序列化类新增属性时，请不要修改 `serialVersionUID` 字段，避免反序列失败；如果完全不兼容升级，避免反序列化混乱，那么请修改 `serialVersionUID` 值。

说明：注意 `serialVersionUID` 不一致会抛出序列化运行时异常。

（11）【强制】构造方法里面禁止加入任何业务逻辑，如果有初始化逻辑，请放在 init 方法中。

> 原因：构造方法中抛异常、依赖外部状态、或做重量级操作，会让对象难以测试和复用，也容易出现「半初始化对象」。

（12）【强制】POJO 类必须写 toString 方法。使用 IDE 中的工具：source > generate toString 时，如果继承了另一个 POJO 类，注意在前面加一下 `super.toString`。

说明：在方法执行抛出异常时，可以直接调用 POJO 的 `toString()` 方法打印其属性值，便于排查问题。

### 5.6 数组与类内顺序

（13）【推荐】使用索引访问用 String 的 split 方法得到的数组时，需做最后一个分隔符后有无内容的检查，否则会有抛 `IndexOutOfBoundsException` 的风险。

说明：

```java
String str = "a,b,c,,";
String[] ary = str.split(",");
// 预期大于 3，结果是 3（尾部的空串被丢弃）
System.out.println(ary.length);
```

（14）【推荐】当一个类有多个构造方法，或者多个同名方法，这些方法应该按顺序放置在一起，便于阅读，此条规则优先于第 15 条规则。

（15）【推荐】类内方法定义的顺序依次是：公有方法或保护方法 > 私有方法 > getter/setter 方法。

说明：公有方法是类的调用者和维护者最关心的方法，首屏展示最好；保护方法虽然只是子类关心，也可能是「模板设计模式」下的核心方法；而私有方法外部一般不需要特别关心，是一个黑盒实现；因为承载的信息价值较低，所有 Service 和 DAO 的 getter/setter 方法放在类体最后。

（16）【推荐】setter 方法中，参数名称与类成员变量名称一致，`this.成员名 = 参数名`。在 getter/setter 方法中，不要增加业务逻辑，增加排查问题的难度。

反例：

```java
public Integer getData() {
    if (condition) {
        return this.data + 100;
    } else {
        return this.data - 100;
    }
}
```

### 5.7 字符串拼接与 final

（17）【推荐】循环体内，字符串的连接方式，使用 StringBuilder 的 append 方法进行扩展。

说明：反编译出的字节码文件显示每次循环都会 new 出一个 StringBuilder 对象，然后进行 append 操作，最后通过 toString 方法返回 String 对象，造成内存资源浪费。

反例：

```java
String str = "start";
for (int i = 0; i < 100; i++) {
    str = str + "hello";
}
```

> 补充：JDK 9 以后 `+` 号拼接由 `StringConcatFactory` 通过 `invokedynamic` 优化，单次拼接的字节码已不再是「new StringBuilder」；但循环中反复拼接仍然会生成大量中间字符串，因此循环体内仍建议显式使用 StringBuilder。

（18）【推荐】final 可以声明类、成员变量、方法、以及本地变量，下列情况使用 final 关键字：

1）不允许被继承的类，如：String 类。

2）不允许修改引用的域对象，如：POJO 类的域变量。

3）不允许被重写的方法，如：POJO 类的 setter 方法。

4）不允许运行过程中重新赋值的局部变量。

5）避免上下文重复使用一个变量，使用 final 描述可以强制重新定义一个变量，方便更好地进行重构。

（19）【推荐】慎用 Object 的 clone 方法来拷贝对象。

说明：对象的 clone 方法默认是浅拷贝，若想实现深拷贝需要重写 clone 方法实现属性对象的拷贝。

### 5.8 访问控制从严

（20）【推荐】类成员与方法访问控制从严：

1）如果不允许外部直接通过 new 来创建对象，那么构造方法必须是 private。

2）工具类不允许有 public 或 default 构造方法。

3）类非 static 成员变量并且与子类共享，必须是 protected。

4）类非 static 成员变量并且仅在本类使用，必须是 private。

5）类 static 成员变量如果仅在本类使用，必须是 private。

6）若是 static 成员变量，必须考虑是否为 final。

7）类成员方法只供类内部调用，必须是 private。

8）类成员方法只对继承类公开，那么限制为 protected。

说明：任何类、方法、参数、变量，严控访问范围。过于宽泛的访问范围，不利于模块解耦。思考：如果是一个 private 的方法，想删除就删除，可是一个 public 的 service 成员方法或成员变量，删除一下，不得手心冒点汗吗？变量像自己的小孩，尽量在自己的视线内，变量作用域太大，无限制的到处跑，那么你会担心的。

---

## 6. 集合处理

### 6.1 hashCode 与 equals

（1）【强制】关于 hashCode 和 equals 的处理，遵循如下规则：

1）只要重写 equals，就必须重写 hashCode。

2）因为 Set 存储的是不重复的对象，依据 hashCode 和 equals 进行判断，所以 Set 存储的对象必须重写这两个方法。

3）如果自定义对象作为 Map 的键，那么必须重写 hashCode 和 equals。

说明：String 重写了 hashCode 和 equals 方法，所以我们可以非常愉快地使用 String 对象作为 key 来使用。

### 6.2 subList 陷阱

（2）【强制】ArrayList 的 subList 结果不可强转成 ArrayList，否则会抛出 ClassCastException 异常，即 `java.util.RandomAccessSubList cannot be cast to java.util.ArrayList`。

说明：subList 返回的是 ArrayList 的内部类 SubList，并不是 ArrayList，而是 ArrayList 的一个视图，对于 SubList 子列表的所有操作最终会反映到原列表上。

（3）【强制】在 subList 场景中，高度注意对原集合元素个数的修改，会导致子列表的遍历、增加、删除均会产生 ConcurrentModificationException 异常。

### 6.3 集合与数组互转

（4）【强制】使用集合转数组的方法，必须使用集合的 `toArray(T[] array)`，传入的是类型完全一样的数组，大小就是 `list.size()`。

说明：使用 toArray 带参方法，入参分配的数组空间不够大时，toArray 方法内部将重新分配内存空间，并返回新数组地址；如果数组元素个数大于实际所需，下标为 `[list.size()]` 的数组元素将被置为 null，其它数组元素保持原值，因此最好将方法入参数组大小定义与集合元素个数一致。

正例：

```java
List<String> list = new ArrayList<String>(2);
list.add("guan");
list.add("bao");
String[] array = new String[list.size()];
array = list.toArray(array);
```

反例：直接使用 toArray 无参方法存在问题，此方法返回值只能是 `Object[]` 类，若强转其它类型数组将出现 ClassCastException 错误。

（5）【强制】使用工具类 `Arrays.asList()` 把数组转换成集合时，不能使用其修改集合相关的方法，它的 add/remove/clear 方法会抛出 UnsupportedOperationException 异常。

说明：asList 的返回对象是一个 Arrays 内部类，并没有实现集合的修改方法。`Arrays.asList` 体现的是适配器模式，只是转换接口，后台的数据仍是数组。

```java
String[] str = new String[] { "you", "wu" };
List list = Arrays.asList(str);
// 第一种情况：运行时异常
// list.add("yangguanbao");
// 第二种情况：数组改，视图跟着改
str[0] = "gujin";
System.out.println(list.get(0));  // 输出 gujin
```

### 6.4 泛型通配符

（6）【强制】泛型通配符 `<? extends T>` 来接收返回的数据，此写法的泛型集合不能使用 add 方法，而 `<? super T>` 不能使用 get 方法，作为接口调用赋值时易出错。

说明：扩展说一下 **PECS（Producer Extends Consumer Super）** 原则：第一、频繁往外读取内容的，适合用 `<? extends T>`。第二、经常往里插入的，适合用 `<? super T>`。

### 6.5 遍历中删除

（7）【强制】不要在 foreach 循环里进行元素的 remove/add 操作。remove 元素请使用 Iterator 方式，如果并发操作，需要对 Iterator 对象加锁。

正例：

```java
Iterator<String> iterator = list.iterator();
while (iterator.hasNext()) {
    String item = iterator.next();
    if (删除元素的条件) {
        iterator.remove();
    }
}
```

反例：

```java
List<String> list = new ArrayList<String>();
list.add("1");
list.add("2");
for (String item : list) {
    if ("1".equals(item)) {
        list.remove(item);
    }
}
```

说明：以上代码的执行结果肯定会出乎大家的意料，那么试一下把「1」换成「2」，会是同样的结果吗？

> 解释：foreach 本质是 Iterator 遍历。删除元素时 `modCount` 变化而 `expectedModCount` 没变，下一次 `next()` 会抛 ConcurrentModificationException。若删除的恰好是倒数第二个元素，循环会因 `hasNext()` 判断为 false 而提前结束——于是「1」被删掉且不报错，「2」则报错，这就是「出乎意料」的来源。

集合里几个「看着一样其实不一样」的结构：

```text
① subList 是视图，不是副本
   list = [A, B, C, D, E]
   sub  = list.subList(1, 3)   →  [B, C]   （内部类 SubList，持有 list 引用）
   sub.add("X")                →  list 变成 [A, B, X, C, D, E]
   list.add("Z")               →  sub 立刻抛 ConcurrentModificationException
   → 需要独立副本时：new ArrayList<>(list.subList(1, 3))

② Arrays.asList 是适配器，底层还是数组
   String[] arr = {"you", "wu"};
   List list = Arrays.asList(arr);
   list.add("x")               →  UnsupportedOperationException
   arr[0] = "gujin"            →  list.get(0) 也变成 gujin
   → 要可增删：new ArrayList<>(Arrays.asList(arr))

③ foreach 删除为什么时灵时不灵
   Iterator 内部维护 expectedModCount
   ┌──────────────────────────────────────────────┐
   │ next() 前检查：modCount == expectedModCount ? │
   │   不相等 → ConcurrentModificationException    │
   └──────────────────────────────────────────────┘
   list.remove(item) 只改 modCount，不改 expectedModCount
   删倒数第二个：hasNext() 直接返回 false，循环结束，不报错 → 漏删
   → 正确做法：iterator.remove()（它会同步 expectedModCount）
```

图解说明：

- `subList` / `asList` 返回的都是**视图或适配器**，不是新集合：改一边，另一边跟着变；原集合结构变化，视图立刻失效。
- `foreach` 里直接 `list.remove()` 触发的是「fail-fast 机制」，它不能保证一定报错（所以才会「时灵时不灵」），只是尽最大努力抛异常。
- 安全删除只有两条路：`iterator.remove()`，或先收集要删的元素再 `removeAll` / `removeIf`。
- 集合类的问题大多源于「我以为拿到的是副本」，记住：只有 `new ArrayList<>(...)` 这类构造才是真正的拷贝。

### 6.6 Comparator 与容量

（8）【强制】在 JDK7 版本及以上，Comparator 要满足如下三个条件，不然 Arrays.sort，Collections.sort 会报 IllegalArgumentException 异常。

说明：三个条件如下

1）x，y 的比较结果和 y，x 的比较结果相反。

2）x>y，y>z，则 x>z。

3）x=y，则 x，z 比较结果和 y，z 比较结果相同。

反例：下例中没有处理相等的情况，实际使用中可能会出现异常：

```java
new Comparator<Student>() {
    @Override
    public int compare(Student o1, Student o2) {
        return o1.getId() > o2.getId() ? 1 : -1;
    }
};
```

> 这三条对应数学上的「反对称性、传递性、同一性」。违反时 TimSort（排序算法）会检测出矛盾并抛出 `Comparison method violates its general contract!`。正确写法应使用 `Integer.compare` / `Long.compare` 等现成方法，或 `Comparator.comparing(...)`。

（9）【推荐】集合初始化时，指定集合初始值大小。

说明：HashMap 使用 `HashMap(int initialCapacity)` 初始化，正例：`initialCapacity = (需要存储的元素个数 / 负载因子) + 1`。注意负载因子（即 loader factor）默认为 0.75，如果暂时无法确定初始值大小，请设置为 16（即默认值）。

反例：HashMap 需要放置 1024 个元素，由于没有设置容量初始大小，随着元素不断增加，容量 7 次被迫扩大，resize 需要重建 hash 表，严重影响性能。

### 6.7 Map 遍历与 null 值

（10）【推荐】使用 entrySet 遍历 Map 类集合 KV，而不是 keySet 方式进行遍历。

说明：keySet 其实是遍历了 2 次，一次是转为 Iterator 对象，另一次是从 hashMap 中取出 key 所对应的 value。而 entrySet 只是遍历了一次就把 key 和 value 都放到了 entry 中，效率更高。如果是 JDK8，使用 `Map.forEach` 方法。

正例：`values()` 返回的是 V 值集合，是一个 list 集合对象；`keySet()` 返回的是 K 值集合，是一个 Set 集合对象；`entrySet()` 返回的是 K-V 值组合集合。

（11）【推荐】高度注意 Map 类集合 K/V 能不能存储 null 值的情况，如下表格：

| 集合类 | Key | Value | Super | 说明 |
| --- | --- | --- | --- | --- |
| Hashtable | 不允许为 null | 不允许为 null | Dictionary | 线程安全 |
| ConcurrentHashMap | 不允许为 null | 不允许为 null | AbstractMap | 锁分段技术（JDK8: CAS） |
| TreeMap | 不允许为 null | 允许为 null | AbstractMap | 线程不安全 |
| HashMap | 允许为 null | 允许为 null | AbstractMap | 线程不安全 |

反例：由于 HashMap 的干扰，很多人认为 ConcurrentHashMap 是可以置入 null 值，而事实上，存储 null 值时会抛出 NPE 异常。

> 原因：ConcurrentHashMap / Hashtable 在 `get` 返回 null 时无法区分「key 不存在」与「value 真的是 null」，因此直接禁止 null。TreeMap 的 key 必须是可比较的，null 无法比较，所以 key 不允许 null。

### 6.8 有序性与去重

（12）【参考】合理利用好集合的有序性(sort)和稳定性(order)，避免集合的无序性(unsort)和不稳定性(unorder)带来的负面影响。

说明：有序性是指遍历的结果是按某种比较规则依次排列的。稳定性指集合每次遍历的元素次序是一定的。如：ArrayList 是 order/unsort；HashMap 是 unorder/unsort；TreeSet 是 order/sort。

（13）【参考】利用 Set 元素唯一的特性，可以快速对一个集合进行去重操作，避免使用 List 的 contains 方法进行遍历、对比、去重操作。

---

## 7. 并发处理

（1）【强制】获取单例对象需要保证线程安全，其中的方法也要保证线程安全。

说明：资源驱动类、工具类、单例工厂类都需要注意。

（2）【强制】创建线程或线程池时请指定有意义的线程名称，方便出错时回溯。

正例：

```java
public class TimerTaskThread extends Thread {
    public TimerTaskThread() {
        super.setName("TimerTaskThread");
    }
}
```

（3）【强制】线程资源必须通过线程池提供，不允许在应用中自行显式创建线程。

说明：使用线程池的好处是减少在创建和销毁线程上所花的时间以及系统资源的开销，解决资源不足的问题。如果不使用线程池，有可能造成系统创建大量同类线程而导致消耗完内存或者「过度切换」的问题。

（4）【强制】线程池不允许使用 Executors 去创建，而是通过 ThreadPoolExecutor 的方式，这样的处理方式让写的同学更加明确线程池的运行规则，规避资源耗尽的风险。

说明：Executors 返回的线程池对象的弊端如下：

1）FixedThreadPool 和 SingleThreadPool：允许的请求队列长度为 Integer.MAX_VALUE，可能会堆积大量的请求，从而导致 OOM。

2）CachedThreadPool 和 ScheduledThreadPool：允许的创建线程数量为 Integer.MAX_VALUE，可能会创建大量的线程，从而导致 OOM。

（5）【强制】SimpleDateFormat 是线程不安全的类，一般不要定义为 static 变量，如果定义为 static，必须加锁，或者使用 DateUtils 工具类。

正例：注意线程安全，使用 DateUtils。亦推荐如下处理：

```java
private static final ThreadLocal<DateFormat> df = new ThreadLocal<DateFormat>() {
    @Override
    protected DateFormat initialValue() {
        return new SimpleDateFormat("yyyy-MM-dd");
    }
};
```

说明：如果是 JDK8 的应用，可以使用 `Instant` 代替 `Date`，`LocalDateTime` 代替 `Calendar`，`DateTimeFormatter` 代替 `SimpleDateFormat`，官方给出的解释：simple beautiful strong immutable thread-safe。

> 补充：`DateTimeFormatter` 是不可变且线程安全的，可以定义为 `static final`；`Date`/`Calendar`/`SimpleDateFormat` 都是可变对象，共享使用必然有并发风险。

（6）【强制】高并发时，同步调用应该去考量锁的性能损耗。能用无锁数据结构，就不要用锁；能锁区块，就不要锁整个方法体；能用对象锁，就不要用类锁。

说明：尽可能使加锁的代码块工作量尽可能的小，避免在锁代码块中调用 RPC 方法。

（7）【强制】对多个资源、数据库表、对象同时加锁时，需要保持一致的加锁顺序，否则可能会造成死锁。

说明：线程一需要对表 A、B、C 依次全部加锁后才可以进行更新操作，那么线程二的加锁顺序也必须是 A、B、C，否则可能出现死锁。

加锁顺序不一致为什么必死锁：

```mermaid
sequenceDiagram
    participant T1 as 线程一（顺序 A→B）
    participant A as 锁 A
    participant B as 锁 B
    participant T2 as 线程二（顺序 B→A）
    T1->>A: lock(A) 成功
    T2->>B: lock(B) 成功
    T1->>B: lock(B) 阻塞，等待 T2 释放
    T2->>A: lock(A) 阻塞，等待 T1 释放
    Note over T1,T2: 互相等待，谁也不释放 → 死锁
    Note over A,B: 破局：统一加锁顺序（A→B），或用 tryLock + 超时
```

图解说明：

- 死锁的四个必要条件里，「循环等待」是唯一能靠编码规范消除的——**约定全局统一的加锁顺序**即可。
- 业务里常见的隐藏死锁：转账场景先锁「付款方」再锁「收款方」，A→B 与 B→A 两个请求撞在一起就锁死。
- 规避手段按优先级：统一顺序 > 一次性申请全部锁 > `tryLock` 带超时 > 数据库层乐观锁（version）。
- 锁粒度同样重要：能锁区块不锁方法，能用对象锁不用类锁，锁里不要做 RPC 调用，否则等待时间会被放大成雪崩。

（8）【强制】并发修改同一记录时，避免更新丢失，需要加锁。要么在应用层加锁，要么在缓存加锁，要么在数据库层使用乐观锁，使用 version 作为更新依据。

说明：如果每次访问冲突概率小于 20%，推荐使用乐观锁，否则使用悲观锁。乐观锁的重试次数不得小于 3 次。

（9）【强制】多线程并行处理定时任务时，Timer 运行多个 TimeTask 时，只要其中之一没有捕获抛出的异常，其它任务便会自动终止运行，使用 ScheduledExecutorService 则没有这个问题。

（10）【推荐】使用 CountDownLatch 进行异步转同步操作，每个线程退出前必须调用 countDown 方法，线程执行代码注意 catch 异常，确保 countDown 方法被执行到，避免主线程无法执行至 await 方法，直到超时才返回结果。

说明：注意，子线程抛出异常堆栈，不能在主线程 try-catch 到。

（11）【推荐】避免 Random 实例被多线程使用，虽然共享该实例是线程安全的，但会因竞争同一 seed 导致的性能下降。

说明：Random 实例包括 `java.util.Random` 的实例或者 `Math.random()` 的方式。

正例：在 JDK7 之后，可以直接使用 API `ThreadLocalRandom`，而在 JDK7 之前，需要编码保证每个线程持有一个实例。

（12）【推荐】在并发场景下，通过双重检查锁（double-checked locking）实现延迟初始化的优化问题隐患（可参考 The "Double-Checked Locking is Broken" Declaration），推荐解决方案中较为简单一种（适用于 JDK5 及以上版本），将目标属性声明为 volatile 型。

反例：

```java
class Singleton {
    private Helper helper = null;

    public Helper getHelper() {
        if (helper == null)
            synchronized (this) {
                if (helper == null)
                    helper = new Helper();
            }
        return helper;
    }
    // other methods and fields
}
```

> 说明：反例中缺少 `volatile`。`new Helper()` 可被重排为「分配内存 → 赋值引用 → 执行构造」，其他线程可能读到未完成构造的对象。JDK5 之后 `volatile` 的内存语义足以禁止这种重排，所以加上 `volatile` 即可；更简单的做法是使用静态内部类（Initialization-on-demand holder）实现懒加载单例。

（13）【参考】volatile 解决多线程内存不可见问题。对于一写多读，是可以解决变量同步问题，但是如果多写，同样无法解决线程安全问题。如果是 `count++` 操作，使用如下类实现：`AtomicInteger count = new AtomicInteger(); count.addAndGet(1);` 如果是 JDK8，推荐使用 LongAdder 对象，比 AtomicLong 性能更好（减少乐观锁的重试次数）。

（14）【参考】HashMap 在容量不够进行 resize 时由于高并发可能出现死链，导致 CPU 飙升，在开发过程中可以使用其它数据结构或加锁来规避此风险。

> 补充：JDK8 之后的 HashMap 仍非线程安全，并发场景请用 ConcurrentHashMap。

（15）【参考】ThreadLocal 无法解决共享对象的更新问题，ThreadLocal 对象建议使用 static 修饰。这个变量是针对一个线程内所有操作共享的，所以设置为静态变量，所有此类实例共享此静态变量，也就是说在类第一次被使用时装载，只分配一块存储空间，所有此类的对象（只要是这个线程内定义的）都可以操控这个变量。

> 补充：线程池场景下 ThreadLocal 容易造成「线程复用导致脏数据」和「内存泄漏」，使用后务必 `remove()`。

---

## 8. 控制语句

（1）【强制】在一个 switch 块内，每个 case 要么通过 break/return 等来终止，要么注释说明程序将继续执行到哪一个 case 为止；在一个 switch 块内，都必须包含一个 default 语句并且放在最后，即使空代码。

（2）【强制】在 if/else/for/while/do 语句中必须使用大括号。即使只有一行代码，避免采用单行的编码方式：`if (condition) statements;`

（3）【强制】在高并发场景中，避免使用「等于」判断作为中断或退出的条件。

说明：如果并发控制没有处理好，容易产生等值判断被「击穿」的情况，使用大于或小于的区间判断条件来代替。

反例：判断剩余奖品数量等于 0 时，终止发放奖品，但因为并发处理错误导致奖品数量瞬间变成了负数，这样的话，活动无法终止。

（4）【推荐】表达异常的分支时，少用 if-else 方式，这种方式可以改写成：

```java
if (condition) {
    return obj;
}
// 接着写 else 的业务逻辑代码;
```

说明：如果非得使用 `if()else if()else` 方式表达逻辑，【强制】避免后续代码维护困难，请勿超过 3 层。

正例：超过 3 层的 if-else 的逻辑判断代码可以使用卫语句、策略模式、状态模式等来实现，其中卫语句示例如下：

```java
public void today() {
    if (isBusy()) {
        System.out.println("change time.");
        return;
    }
    if (isFree()) {
        System.out.println("go to travel.");
        return;
    }
    System.out.println("stay at home to learn Alibaba Java Coding Guidelines.");
    return;
}
```

（5）【推荐】除常用方法（如 getXxx/isXxx）等外，不要在条件判断中执行其它复杂的语句，将复杂逻辑判断的结果赋值给一个有意义的布尔变量名，以提高可读性。

说明：很多 if 语句内的逻辑相当复杂，阅读者需要分析条件表达式的最终结果，才能明确什么样的条件执行什么样的语句，那么，如果阅读者分析逻辑表达式错误呢？

正例：

```java
// 伪代码如下
final boolean existed = (file.open(fileName, "w") != null) && () || ();
if (existed) {
}
```

反例：

```java
if ((file.open(fileName, "w") != null) && () || ()) {
}
```

（6）【推荐】循环体中的语句要考量性能，以下操作尽量移至循环体外处理，如定义对象、变量、获取数据库连接，进行不必要的 try-catch 操作（这个 try-catch 是否可以移至循环体外）。

（7）【推荐】避免采用取反逻辑运算符。

说明：取反逻辑不利于快速理解，并且取反逻辑写法必然存在对应的正向逻辑写法。

正例：使用 `if (x < 628)` 来表达 x 小于 628。

反例：使用 `if (!(x >= 628))` 来表达 x 小于 628。

（8）【推荐】接口入参保护，这种场景常见的是用作批量操作的接口。

> 即对入参规模设上限（如批量 ID 不超过 1000 个），防止一次请求打爆下游。

（9）【参考】下列情形，需要进行参数校验：

1、调用频次低的方法。

2、执行时间开销很大的方法。此情形中，参数校验时间几乎可以忽略不计，但如果因为参数错误导致中间执行回退，或者错误，那得不偿失。

3、需要极高稳定性和可用性的方法。

4、对外提供的开放接口，不管是 RPC/API/HTTP 接口。

5、敏感权限入口。

（10）【参考】下列情形，不需要进行参数校验：

1）极有可能被循环调用的方法。但在方法说明里必须注明外部参数检查要求。

2）底层调用频度比较高的方法。毕竟是像纯净水过滤的最后一道，参数错误不太可能到底层才会暴露问题。一般 DAO 层与 Service 层都在同一个应用中，部署在同一台服务器中，所以 DAO 的参数校验，可以省略。

3）被声明成 private 只会被自己代码所调用的方法，如果能够确定调用方法的代码传入参数已经做过检查或者肯定不会有问题，此时可以不校验参数。

---

## 9. 注释规范

（1）【强制】类、类属性、类方法的注释必须使用 Javadoc 规范，使用 `/**内容*/` 格式，不得使用 `// xxx 方式。`

说明：在 IDE 编辑窗口中，Javadoc 方式会提示相关注释，生成 Javadoc 可以正确输出相应注释；在 IDE 中，工程调用方法时，不进入方法即可悬浮提示方法、参数、返回值的意义，提高阅读效率。

（2）【强制】所有的抽象方法（包括接口中的方法）必须要用 Javadoc 注释、除了返回值、参数、异常说明外，还必须指出该方法做什么事情，实现什么功能。说明：对子类的实现要求，或者调用注意事项，请一并说明。

（3）【强制】所有的类都必须添加创建者和创建日期。

（4）【强制】方法内部单行注释，在被注释语句上方另起一行，使用 `//` 注释。方法内部多行注释使用 `/* */` 注释，注意与代码对齐。

（5）【强制】所有的枚举类型字段必须要有注释，说明每个数据项的用途。

（6）【推荐】与其「半吊子」英文来注释，不如用中文注释把问题说清楚。专有名词与关键字保持英文原文即可。

反例：「TCP 连接超时」解释成「传输控制协议连接超时」，理解反而费脑筋。

（7）【推荐】代码修改的同时，注释也要进行相应的修改，尤其是参数、返回值、异常、核心逻辑等的修改。

说明：代码与注释更新不同步，就像路网与导航软件更新不同步一样，如果导航软件严重滞后，就失去了导航的意义。

（8）【参考】谨慎注释掉代码。在上方详细说明，而不是简单地注释掉。如果无用，则删除。

说明：代码被注释掉有两种可能性：1）后续会恢复此段代码逻辑。2）永久不用。前者如果没有备注信息，难以知晓注释动机。后者建议直接删掉（代码仓库保存了历史代码）。

（9）【参考】对于注释的要求：第一、能够准确反应设计思想和代码逻辑；第二、能够描述业务含义，使别的程序员能够迅速了解到代码背后的信息。完全没有注释的大段代码对于阅读者形同天书，注释是给自己看的，即使隔很长时间，也能清晰理解当时的思路；注释也是给继任者看的，使其能够快速接替自己的工作。

（10）【参考】好的命名、代码结构是自解释的，注释力求精简准确、表达到位。避免出现注释的一个极端：过多过滥的注释，代码的逻辑一旦修改，修改注释是相当大的负担。

反例：

```java
// put elephant into fridge
put(elephant, fridge);
```

方法名 put，加上两个有意义的变量名 elephant 和 fridge，已经说明了这是在干什么，语义清晰的代码不需要额外的注释。

（11）【参考】特殊注释标记，请注明标记人与标记时间。注意及时处理这些标记，通过标记扫描，经常清理此类标记。线上故障有时候就是来源于这些标记处的代码。

1）待办事宜（TODO）:（标记人，标记时间，[预计处理时间]）。表示需要实现，但目前还未实现的功能。这实际上是一个 Javadoc 的标签，目前的 Javadoc 还没有实现，但已经被广泛使用。只能应用于类，接口和方法（因为它是一个 Javadoc 标签）。

2）错误，不能工作（FIXME）:（标记人，标记时间，[预计处理时间]）。在注释中用 FIXME 标记某代码是错误的，而且不能工作，需要及时纠正的情况。

---

## 10. 异常处理

异常处理的决策树（先判断能不能不抛，再判断抛给谁）：

```mermaid
flowchart TD
    A[代码可能出错] --> B{能预检查规避吗?<br/>null / 越界 / 参数非法}
    B -->|能| C[写 if 判空 / 参数校验<br/>不要用 try-catch 兜]
    B -->|不能| D{属于业务预期内的失败?}
    D -->|是| E[用返回值 / Result 表达<br/>不要抛异常做流程控制]
    D -->|否| F{当前方法能真正处理吗?}
    F -->|能| G[分类 catch 具体异常类型<br/>记录现场 + 堆栈]
    F -->|不能| H[包装成有业务含义的自定义异常后上抛<br/>保留 cause]
    G --> I{涉及事务?}
    H --> I
    I -->|是| J[catch 后手动回滚 或 让异常穿出事务边界]
    I -->|否| K[finally / try-with-resources 关闭资源<br/>finally 里禁止 return]
    J --> L[最外层统一转成用户可读信息<br/>对外接口给错误码]
    K --> L
    C --> L
    E --> L
```

图解说明：

- 第一原则是**尽量不抛**：能判空就判空，异常的开销（栈展开）远高于一次条件判断。
- 第二原则是**不空吞**：catch 之后要么处理、要么上抛，空 catch 块等于把 bug 藏起来。
- `finally` 里 `return` 是最隐蔽的坑：它会让 `try` 里的异常凭空消失，调用方以为一切正常。
- 上抛时用自定义业务异常并保留 `cause`，不要 `new RuntimeException()` 裸抛，也不要抛 `Exception`/`Throwable`。
- 跨应用边界（对外 HTTP / RPC）用错误码或 `Result` 包装，异常只在应用内部流转。

（1）【强制】Java 类库中定义的可以通过预检查方式规避的 RuntimeException 异常不应该通过 catch 的方式来处理，比如：NullPointerException，IndexOutOfBoundsException 等等。

说明：无法通过预检查的异常除外，比如，在解析字符串形式的数字时，不得不通过 catch NumberFormatException 来实现。

正例：`if (obj != null) {}`

反例：`try { obj.method() } catch (NullPointerException e) {…}`

（2）【强制】异常不要用来做流程控制，条件控制。

说明：异常设计的初衷是解决程序运行中的各种意外情况，且异常的处理效率比条件判断方式要低很多。

（3）【强制】catch 时请分清稳定代码和非稳定代码，稳定代码指的是无论如何不会出错的代码。

对于非稳定代码的 catch 尽可能进行区分异常类型，再做对应的异常处理。

说明：对大段代码进行 try-catch，使程序无法根据不同的异常做出正确的应激反应，也不利于定位问题，这是一种不负责任的表现。

正例：用户注册的场景中，如果用户输入非法字符，或用户名称已存在，或用户输入密码过于简单，在程序上作出分门别类的判断，并提示给用户。

（4）【强制】捕获异常是为了处理它，不要捕获了却什么都不处理而抛弃之，如果不想处理它，请将该异常抛给它的调用者。最外层的业务使用者，必须处理异常，将其转化为用户可以理解的内容。

（5）【强制】有 try 块放到了事务代码中，catch 异常后，如果需要回滚事务，一定要注意手动回滚事务。

（6）【强制】finally 块必须对资源对象、流对象进行关闭，有异常也要做 try-catch。

说明：如果 JDK7 及以上，可以使用 try-with-resources 方式。

```java
// try-with-resources：资源自动关闭，无需手写 finally
try (InputStream in = new FileInputStream("a.txt");
     OutputStream out = new FileOutputStream("b.txt")) {
    // 读写逻辑
} catch (IOException e) {
    logger.error("拷贝文件失败", e);
}
```

（7）【强制】不要在 finally 块中使用 return。

说明：finally 块中的 return 返回后方法结束执行，不会再执行 try 块中的 return 语句。

> 补充：finally 中的 `return` 还会**吞掉 try 块中抛出的异常**，让调用方以为方法正常返回，是非常隐蔽的 bug 来源。

（8）【强制】捕获异常与抛异常，必须是完全匹配，或者捕获异常是抛异常的父类。

说明：如果预期对方抛的是绣球，实际接到的是铅球，就会产生意外情况。

（9）【推荐】方法的返回值可以为 null，不强制返回空集合，或者空对象等，必须添加注释充分说明什么情况下会返回 null 值。

说明：本手册明确防止 NPE 是调用者的责任。即使被调用方法返回空集合或者空对象，对调用者来说，也并非高枕无忧，必须考虑到远程调用失败、序列化失败、运行时异常等场景返回 null 的情况。

（10）【推荐】防止 NPE，是程序员的基本修养，注意 NPE 产生的场景：

1）返回类型为基本数据类型，return 包装数据类型的对象时，自动拆箱有可能产生 NPE。

反例：`public int f() { return Integer对象}`，如果为 null，自动解箱抛 NPE。

2）数据库的查询结果可能为 null。

3）集合里的元素即使 isNotEmpty，取出的数据元素也可能为 null。

4）远程调用返回对象时，一律要求进行空指针判断，防止 NPE。

5）对于 Session 中获取的数据，建议 NPE 检查，避免空指针。

6）级联调用 `obj.getA().getB().getC()`；一连串调用，易产生 NPE。

正例：使用 JDK8 的 Optional 类来防止 NPE 问题。

```java
// Optional：把「可能为 null」显式写进类型
Optional<UserDO> user = userService.findById(id);
String nick = user.map(UserDO::getNickName).orElse("匿名");
```

（11）【推荐】定义时区分 unchecked / checked 异常，避免直接抛出 `new RuntimeException()`，更不允许抛出 Exception 或者 Throwable，应使用有业务含义的自定义异常。推荐业界已定义过的自定义异常，如：DAOException / ServiceException 等。

（12）【参考】对于公司外的 http/api 开放接口必须使用「错误码」；而应用内部推荐异常抛出；跨应用间 RPC 调用优先考虑使用 Result 方式，封装 `isSuccess()` 方法、「错误码」、「错误简短信息」。

说明：关于 RPC 方法返回方式使用 Result 方式的理由：

1）使用抛异常返回方式，调用方如果没有捕获到就会产生运行时错误。

2）如果不加栈信息，只是 new 自定义异常，加入自己的理解的 error message，对于调用端解决问题的帮助不会太多。如果加了栈信息，在频繁调用出错的情况下，数据序列化和传输的性能损耗也是问题。

（13）【参考】避免出现重复的代码（Don't Repeat Yourself），即 DRY 原则。

说明：随意复制和粘贴代码，必然会导致代码的重复，在以后需要修改时，需要修改所有的副本，容易遗漏。必要时抽取共性方法，或者抽象公共类，甚至是组件化。

正例：一个类中有多个 public 方法，都需要进行数行相同的参数校验操作，这个时候请抽取：

```java
private boolean checkParam(DTO dto) {}
```

---

## 11. 日志规范

（1）【强制】应用中不可直接使用日志系统（Log4j、Logback）中的 API，而应依赖使用日志框架 SLF4J 中的 API，使用门面模式的日志框架，有利于维护和各个类的日志处理方式统一。

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

private static final Logger logger = LoggerFactory.getLogger(Abc.class);
```

（2）【强制】日志文件推荐至少保存 15 天，因为有些异常具备以「周」为频次发生的特点。

（3）【强制】应用中的扩展日志（如打点、临时监控、访问日志等）命名方式：

`appName_logType_logName.log`。logType：日志类型，推荐分类有 stats/monitor/visit 等；logName：日志描述。这种命名的好处：通过文件名就可知道日志文件属于什么应用，什么类型，什么目的，也有利于归类查找。

正例：mppserver 应用中单独监控时区转换异常，如：

```text
mppserver_monitor_timeZoneConvert.log
```

说明：推荐对日志进行分类，如将错误日志和业务日志分开存放，便于开发人员查看，也便于通过日志对系统进行及时监控。

（4）【强制】对 trace/debug/info 级别的日志输出，必须使用条件输出形式或者使用占位符的方式。

说明：`logger.debug("Processing trade with id: " + id + " and symbol: " + symbol);`

如果日志级别是 warn，上述日志不会打印，但是会执行字符串拼接操作，如果 symbol 是对象，会执行 `toString()` 方法，浪费了系统资源，执行了上述操作，最终日志却没有打印。

正例：（条件）

```java
if (logger.isDebugEnabled()) {
    logger.debug("Processing trade with id: " + id + " and symbol: " + symbol);
}
```

正例：（占位符）

```java
logger.debug("Processing trade with id: {} and symbol : {} ", id, symbol);
```

（5）【强制】避免重复打印日志，浪费磁盘空间，务必在 log4j.xml 中设置 `additivity=false`。

正例：`<logger name="com.taobao.dubbo.config" additivity="false">`

日志链路与「重复打印」是怎么产生的：

```text
应用代码
  │  只依赖门面（SLF4J API）
  ▼
SLF4J 门面  ──  运行时绑定一个实现  ──▶  Logback / Log4j2
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    ▼                     ▼                     ▼
              root logger           com.example 包          com.example.dao 包
              (level=INFO)          (level=DEBUG)           (level=WARN)
                    │                     │                     │
                    └──────────┬──────────┴──────────┬──────────┘
                               ▼                     ▼
                        console appender      file appender
                        （root 继承）

  additivity=true（默认）：一条日志会沿 logger 链一路向上冒泡
     dao 的 WARN → com.example 的 DEBUG 判定 → root 的 console 也打一遍
     → 同一条日志出现两次（甚至多次），磁盘与排查成本翻倍

  additivity=false：dao 的日志到本 logger 为止，不再向父级冒泡
     → 每个包只由自己的 appender 负责，分类清晰、不重复
```

图解说明：

- **门面模式的价值是换实现不改代码**：业务代码只写 `LoggerFactory.getLogger()`，底层是 Logback 还是 Log4j2 由依赖决定。
- 日志重复的根因是 logger 的父子继承（默认 `additivity=true`），不是 appender 配重了。
- 字符串拼接 vs 占位符的差别在「日志级别没开时」：拼接仍然会执行 `toString()`，占位符 `{}` 则完全跳过。
- `error` 必须带异常对象（`logger.error(msg, e)`），只打 `e.getMessage()` 会丢掉整条调用栈，事后基本无法定位。

（6）【强制】异常信息应该包括两类信息：案发现场信息和异常堆栈信息。如果不处理，那么通过关键字 throws 往上抛出。

正例：`logger.error(各类参数或者对象toString + "_" + e.getMessage(), e);`

（7）【推荐】谨慎地记录日志。生产环境禁止输出 debug 日志；有选择地输出 info 日志；如果使用 warn 来记录刚上线时的业务行为信息，一定要注意日志输出量的问题，避免把服务器磁盘撑爆，并记得及时删除这些观察日志。

说明：大量地输出无效日志，不利于系统性能提升，也不利于快速定位错误点。记录日志时请思考：这些日志真的有人看吗？看到这条日志你能做什么？能不能给问题排查带来好处？

（8）【推荐】可以使用 warn 日志级别来记录用户输入参数错误的情况，避免用户投诉时，无所适从。如非必要，请不要在此场景打出 error 级别，避免频繁报警。

说明：注意日志输出的级别，error 级别只记录系统逻辑出错、异常或者重要的错误信息。

---

## 12. 常见问题与注意事项汇总

Code Review 时的检查要点脑图（按「看不看得出问题」排序）：

```mermaid
mindmap
  root((Code Review 要点))
    必查正确性
      覆写方法有 @Override
      equals 与 hashCode 成对
      包装类比较用 equals
      finally 里无 return
      foreach 中无增删
      集合初始化容量
    必查并发
      线程池是否 ThreadPoolExecutor 显式创建
      线程是否命名
      共享可变状态是否加锁
      加锁顺序是否一致
      锁内是否有 RPC 调用
      SimpleDateFormat 是否 static
    必查边界
      判空与 Optional
      数组越界
      金额用 BigDecimal
      除数是否为 0
      远程调用失败兜底
    异常与日志
      无空 catch
      不吞异常
      自定义业务异常
      error 带堆栈
      占位符而非拼接
      无敏感信息入日志
    可维护性
      无魔法值
      方法长度与圈复杂度
      命名自解释
      注释说明为什么
      TODO 带人带时间
      重复代码抽取
    架构边界
      DO 不出 DAO 层
      Service 不依赖 Controller
      无循环依赖
      三方库版本收敛
      配置不硬编码
```

图解说明：

- 前三支（正确性 / 并发 / 边界）是**能出线上事故**的，Review 必须逐条看；后三支是质量与可维护性，可以抽样。
- 命名、格式、常量这类问题应该交给 Checkstyle / Spotless / P3C 在 CI 里拦，人工只审工具查不出的部分。
- 「DO 不出 DAO 层」「无循环依赖」这类架构约束靠人看很吃力，建议用 ArchUnit 写成自动化测试。
- Review 的输出标准是「读懂这段代码的意图」，看不懂就先问意图，再谈写法。

1. **规范落地靠工具而不是靠自觉**。命名、格式类规则应当交给 Checkstyle、Spotless、阿里巴巴 P3C 插件等自动检查；并发、集合类规则可以通过 ArchUnit、静态扫描或单元测试验证。把规范写进 CI 流水线，比写在文档里有效得多。
2. **不要为了遵守规范而牺牲可读性**。规范条目之间偶尔会冲突（如同名方法相邻 vs. 公有方法在前），此时按「更利于阅读」的原则取舍，并在 Code Review 中说明。
3. **规范要跟随技术演进**。JDK 9 的模块化、JDK 11 的 `var`、JDK 17 的 `record` 与密封类都对旧规范提出了新问题（如 record 是否算 POJO、`var` 能否用于局部变量）。这些请**以具体版本为准**，并在团队内统一更新。
4. **存量老代码不必强改**。规范主要用于新代码和改动到的部分，大规模重构要单独排期。
5. **最容易被忽略的三条**：覆写方法必须加 `@Override`、包装类比较必须用 `equals`、`finally` 里不能 `return`。这三条造成的 bug 往往隐藏很久。
6. **异常与日志配合**：捕获后要么处理、要么上抛，不允许空 catch；上抛前用 `logger.error(msg, e)` 保留堆栈，不要只打 `e.getMessage()`。

## 13. 小结

本手册从命名、常量、格式、OOP、集合、并发、控制语句、注释、异常、日志十个维度给出了 Java 开发的约定，核心思想可以概括为四句话：

- **命名要自解释**：UpperCamelCase 类名、lowerCamelCase 方法与变量、全大写下划线常量，接口 + Impl 实现，后缀体现层次（DO/DTO/VO/BO）。
- **代码要显式**：不用魔法值、不用 `is` 前缀布尔属性、不用裸 `Object` 可变参数、重写必须 `@Override`。
- **集合与并发要敬畏**：`equals`/`hashCode` 成对重写、`subList` 是视图、foreach 中不能增删、Comparator 满足三大契约、线程池用 `ThreadPoolExecutor` 显式创建、不可变对象优先（`DateTimeFormatter` 替代 `SimpleDateFormat`）。
- **异常与日志要负责**：预检查优于 catch、不用异常做流程控制、`finally` 里不 return、不空吞异常、日志用占位符且带上堆栈。

规范的意义在于让团队成员把注意力放在业务与设计上。**当你不确定某条规则怎么落地时，选择「更容易被同事读懂」的那一种。**

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
