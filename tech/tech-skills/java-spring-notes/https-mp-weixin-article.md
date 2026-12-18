---
title: https://mp.weixin.qq.com/s/KrzJ7hBRpKgW2h2nCdBYEA
notebook: 专业技能
section: Java-Spring
source: OneNote 本地全文索引导出
---

# https://mp.weixin.qq.com/s/KrzJ7hBRpKgW2h2nCdBYEA

原文链接：https://mp.weixin.qq.com/s/KrzJ7hBRpKgW2h2nCdBYEA

> 说明：OneNote 导出时以链接命名本文件。原文实际内容是一篇 **Spring 面试题汇总（共 35 问）**，覆盖 Spring 基础、IoC、AOP、事务、Spring MVC、Spring Boot、Spring Cloud。下面的笔记按主题重新组织，保留原文全部要点、命令、代码与参数，并补充原理说明、注意事项与版本提示。

---

## 一、Spring 是什么？有哪些特性？有哪些模块？

### 1.1 一句话概括

**Spring 是一个轻量级、非入侵式（non-intrusive）的控制反转（IoC）和面向切面（AOP）的框架。**

2003 年，一个音乐家 Rod Johnson 决定发展一个轻量级的 Java 开发框架，Spring 作为 Java 战场的"龙骑兵"渐渐崛起，并淘汰了 EJB 这个传统的"重装骑兵"。

"轻量级"和"非入侵式"是两个关键定语：

- **轻量级**：核心容器只依赖极少的第三方库（早期唯一强制外部依赖是日志），包体积小，可以只引入需要的模块。
- **非入侵式**：业务代码（领域模型、Service、DAO）不需要继承 Spring 的类或实现 Spring 的接口，POJO 就能被容器管理，脱离 Spring 也能编译运行。依赖只出现在"集成层"（如数据访问层），且容易隔离。

### 1.2 版本演进

Spring 的重要版本节点（大致时间线，以官方发布说明为准）：

| 版本 | 时间 | 关键变化 |
| --- | --- | --- |
| Spring 1.0 | 2004 | 首个正式版本，IoC 容器 + AOP |
| Spring 2.0 | 2006 | XML Schema 命名空间简化配置 |
| Spring 2.5 | 2007 | **注解驱动配置**（`@Component`、`@Autowired`）、`spring-test` |
| Spring 3.0 | 2009 | **JavaConfig**（`@Configuration`/`@Bean`）并入核心、SpEL |
| Spring 4.0 | 2013 | 全面支持 Java 8、`spring-messaging` 模块 |
| Spring 5.0 | 2017 | 响应式 WebFlux、函数式 Bean 注册、Kotlin 支持 |
| Spring 6.0 | 2022 | 基线提升到 Java 17、`jakarta.*` 命名空间 |

原文写到"到了现在，企业级开发的标配基本就是 Spring 5 + Spring Boot 2 + JDK 8"。这一组合在 2018–2021 年间确实是最常见的企业级组合；需要注意的是 Spring 6 / Spring Boot 3 已把基线提高到 JDK 17，并且把 `javax.*` 换成了 `jakarta.*`，老项目升级时改动面较大。**版本差异请以具体版本为准。**

### 版本演进时间线（配置方式的三次变迁）

```mermaid
flowchart LR
    A[Spring 1.0<br/>2004] -->|XML Schema| B[Spring 2.0<br/>2006]
    B -->|注解驱动| C[Spring 2.5<br/>2007<br/>@Component / @Autowired]
    C -->|JavaConfig| D[Spring 3.0<br/>2009<br/>@Configuration / @Bean / SpEL]
    D -->|Java 8| E[Spring 4.0<br/>2013<br/>spring-messaging]
    E -->|响应式| F[Spring 5.0<br/>2017<br/>WebFlux / Kotlin]
    F -->|基线 Java 17| G[Spring 6.0<br/>2022<br/>jakarta.* 命名空间]
```

图解说明：

- 这条时间线的主线不是「功能变多」，而是**配置方式从 XML → 注解 → JavaConfig → 自动配置**的持续简化。
- 两个断代最值得记：2.5 引入注解驱动，3.0 把 JavaConfig 并入核心——今天写的 `@Service`/`@Bean` 就是这两次变革的产物。
- 5.x → 6.x 是生态级断层：JDK 基线提到 17、包名从 `javax.*` 换到 `jakarta.*`，升级需要批量改 import。

### 为什么说 Spring「轻量级 + 非侵入式」

```text
轻量级 —— 核心容器几乎不拖第三方依赖
  spring-core / spring-beans / spring-context
  + 唯一的强制外部依赖：日志（JCL）

非侵入式 —— 业务代码不认识 Spring
  ┌──────────────────────────────────────┐
  │ class OrderService {                 │  ← 不 extends 任何 Spring 类
  │     private final OrderDao dao;      │  ← 不 implements 任何 Spring 接口
  │     // 普通构造器 / setter              │
  │ }                                    │
  └──────────────────────────────────────┘
  脱离 Spring 也能 new 出来跑单元测试

侵入式（EJB 时代）—— 业务代码被框架绑架
  class OrderServiceEJB implements SessionBean {
      ejbCreate() / ejbActivate() / ejbPassivate() ...   ← 必须实现一堆回调
  }
```

图解说明：

- 「轻量级」指依赖少、体积小、可只用其中几个模块；「非侵入式」指业务代码不依赖框架类型。
- 非侵入式带来的直接好处是**可测试性**：不启动容器就能 `new OrderService(mockDao)` 跑单测。
- 依赖只出现在集成层（数据访问、远程调用），而且容易隔离——这是 Spring 架构上的核心主张。

### 1.3 Spring 的特性（优点）

1. **IoC 和 DI 的支持**
   Spring 的核心就是一个大的工厂容器，可以维护所有对象的创建和依赖关系。Spring 工厂用于生成 Bean，并且管理 Bean 的生命周期，实现高内聚低耦合的设计理念。

2. **AOP 编程的支持**
   Spring 提供了面向切面编程，可以方便地实现对程序进行权限拦截、运行监控等切面功能。

3. **声明式事务的支持**
   支持通过配置就完成对事务的管理，而不需要通过硬编码的方式。以前重复的一些事务提交、回滚的 JDBC 代码，都可以不用自己写了。

4. **快捷测试的支持**
   Spring 对 JUnit 提供支持，可以通过注解快捷地测试 Spring 程序（`@RunWith(SpringRunner.class)` / `@SpringBootTest` / `@ContextConfiguration` 等）。

5. **快速集成功能**
   方便集成各种优秀框架。Spring 不排斥各种优秀的开源框架，其内部提供了对各种优秀框架（如 Struts、Hibernate、MyBatis、Quartz 等）的直接支持。

6. **复杂 API 模板封装**
   Spring 对 Java EE 开发中非常难用的一些 API（JDBC、JavaMail、远程调用等）都提供了模板化的封装（`JdbcTemplate`、`RestTemplate`、`JmsTemplate` 等），这些封装 API 的提供使得应用难度大大降低。

### 1.4 Spring 的模块

Spring 框架是分模块存在的，**除了最核心的 Spring Core Container 是必要模块之外，其他模块都是可选的**，大约有 20 多个模块。

传统上常说的"七大模块"（老版本文档的划分方式）：

| 模块 | 说明 | 对应 artifactId |
| --- | --- | --- |
| Spring Core | Spring 核心，框架最基础的部分，提供 IoC 和依赖注入 DI 特性 | `spring-core`、`spring-beans` |
| Spring Context | Spring 上下文容器，它是 `BeanFactory` 功能加强的一个子接口 | `spring-context` |
| Spring Web | 提供 Web 应用开发的支持 | `spring-web` |
| Spring MVC | 针对 Web 应用中 MVC 思想的实现 | `spring-webmvc` |
| Spring DAO | 提供对 JDBC 的抽象层，简化 JDBC 编码，同时让编码更具有健壮性 | `spring-jdbc`、`spring-tx` |
| Spring ORM | 支持与流行 ORM 框架的整合，比如 Spring + Hibernate、Spring + iBatis、Spring + JDO 的整合等 | `spring-orm` |
| Spring AOP | 面向切面编程，提供与 AOP 联盟兼容的编程实现 | `spring-aop`、`spring-aspects` |

现代（Spring 4/5/6）的官方划分是六组：**Core Container**（`spring-core`、`spring-beans`、`spring-context`、`spring-context-support`、`spring-expression`）、**Data Access/Integration**（`spring-jdbc`、`spring-tx`、`spring-orm`、`spring-oxm`、`spring-jms`）、**Web**（`spring-web`、`spring-webmvc`、`spring-websocket`）、**AOP and Instrumentation**（`spring-aop`、`spring-aspects`、`spring-instrument`）、**Messaging**（`spring-messaging`）、**Test**（`spring-test`）。

> 注意：Spring 5 之后 `spring-webmvc-portlet`（Portlet MVC）与 `spring-websocket` 之外的部分模块已被移除或弃用，具体以所用版本的模块清单为准。

---

## 二、Spring 有哪些常用注解？

Spring 有很多模块，甚至广义的 Spring Boot、Spring Cloud 也算是 Spring 的一部分。按功能分模块来看常用注解：

### 2.1 Web

| 注解 | 说明 |
| --- | --- |
| `@Controller` | 组合注解（组合了 `@Component`），应用在 MVC 层（控制层）。 |
| `@RestController` | 组合注解，相当于 `@Controller` + `@ResponseBody` 的组合，注解在类上意味着该 Controller 的所有方法都默认加上了 `@ResponseBody`。 |
| `@RequestMapping` | 用于映射 Web 请求，包括访问路径和参数。如果是 Restful 风格接口，还可以根据请求类型使用不同注解：`@GetMapping`、`@PostMapping`、`@PutMapping`、`@DeleteMapping`。 |
| `@ResponseBody` | 支持将返回值放在 response 内，而不是一个页面，通常用于返回 JSON 数据。 |
| `@RequestBody` | 允许 request 的参数在 request 体中，而不是直接连接在地址后面。 |
| `@PathVariable` | 用于接收路径参数。比如 `@RequestMapping("/hello/{name}")` 声明的路径，将注解放在参数前即可获取该值，通常作为 Restful 接口的实现方法。 |

### 2.2 容器

| 注解 | 说明 |
| --- | --- |
| `@Component` | 表示一个带注释的类是一个"组件"，成为 Spring 管理的 Bean。当使用基于注解的配置和类路径扫描时，这些类被视为自动检测的候选对象。同时 `@Component` 还是一个元注解。 |
| `@Service` | 组合注解（组合了 `@Component`），应用在 service 层（业务逻辑层）。 |
| `@Repository` | 组合注解（组合了 `@Component`），应用在 dao 层（数据访问层）。 |
| `@Autowired` | Spring 提供的工具，由 Spring 的依赖注入工具（`BeanPostProcessor`、`BeanFactoryPostProcessor`）自动注入。 |
| `@Qualifier` | 通常跟 `@Autowired` 一起使用。当想对注入的过程做更多的控制时，`@Qualifier` 可帮助配置，比如两个以上相同类型的 Bean 时 Spring 无法抉择，就用到此注解。 |
| `@Configuration` | 声明当前类是一个配置类（相当于一个 Spring 配置的 xml 文件）。 |
| `@Value` | 可用在字段、构造器参数跟方法参数上，指定一个默认值，支持 `#{}` 跟 `${}` 两种方式。一般将 Spring Boot 中 `application.properties` 配置的属性值赋值给变量。 |
| `@Bean` | 注解在方法上，声明当前方法的返回值为一个 Bean。返回的 Bean 对应的类中可以定义 `init()` 方法和 `destroy()` 方法，然后在 `@Bean(initMethod="init", destroyMethod="destroy")` 定义，在构造之后执行 init，在销毁之前执行 destroy。 |
| `@Scope` | 定义采用什么模式去创建 Bean（方法上，得有 `@Bean`）。其设置类型包括：Singleton、Prototype、Request、Session、GlobalSession。 |

> 补充：`@Resource`（JSR-250，默认按名称匹配）与 `@Inject`（JSR-330）也可以用于注入；`@Primary` 可以在同类型多候选 Bean 时指定默认候选；`@Lazy` 控制懒加载。是否可用取决于 Spring 版本与是否引入相关依赖。

### 2.3 AOP

| 注解 | 说明 |
| --- | --- |
| `@Aspect` | 声明一个切面（类上）。使用 `@After`、`@Before`、`@Around` 定义建言（advice），可直接将拦截规则（切点）作为参数。 |
| `@After` | 在方法执行之后执行（方法上）。 |
| `@Before` | 在方法执行之前执行（方法上）。 |
| `@Around` | 在方法执行之前与之后执行（方法上）。 |
| `@Pointcut` | 声明切点。在 Java 配置类中使用 `@EnableAspectJAutoProxy` 注解开启 Spring 对 AspectJ 代理的支持（类上）。 |

> 注意：注解名是 `@Pointcut`（原文写作 `@PointCut`，实际为小写 c）。此外还有 `@AfterReturning`（返回通知）与 `@AfterThrowing`（异常通知）。

### 2.4 事务

- `@Transactional`：在要开启事务的方法上使用 `@Transactional` 注解，即可声明式开启事务。

### 注解全景脑图（按「它在哪一层生效」分）

```mermaid
mindmap
  root((Spring 常用注解))
    Web 层
      @Controller
      @RestController
      @RequestMapping
      @GetMapping / @PostMapping / @PutMapping / @DeleteMapping
      @RequestBody / @ResponseBody
      @PathVariable
    容器层
      @Component
      @Service
      @Repository
      @Configuration
      @Bean
      @Scope
      @Value
      @Autowired / @Qualifier / @Primary / @Lazy
    AOP 层
      @Aspect
      @Pointcut
      @Before / @After / @Around
      @AfterReturning / @AfterThrowing
      @Order
      @EnableAspectJAutoProxy
    事务层
      @Transactional
      @EnableTransactionManagement
```

图解说明：

- Web 层注解由 `DispatcherServlet` 体系（`HandlerMapping` / `HandlerAdapter`）解析；容器层注解由 `BeanDefinitionReader` + `BeanPostProcessor` 解析。
- `@Service` / `@Repository` / `@Controller` 本质都是 `@Component` 的组合注解，语义上只是「标记这层」，真正生效的是 `@Component` 的扫描。
- AOP 与事务注解**必须跨 Bean 调用才生效**（它们靠代理），这是面试最爱问的坑。

### 一张图看懂「注解 → 谁处理它」

```text
  注解                        处理者（扩展点）                        生效阶段
───────────────────────────────────────────────────────────────────────────
  @Component/@Service      ClassPathBeanDefinitionScanner          扫描期（产图纸）
  @Bean / @Import          ConfigurationClassPostProcessor (BFPP)  解析期（产图纸）
  @Autowired / @Value      AutowiredAnnotationBeanPostProcessor    populateBean（注入）
  @PostConstruct           CommonAnnotationBeanPostProcessor       初始化前
  @Aspect / @Before        AbstractAutoProxyCreator (BPP)          初始化后（生成代理）
  @Transactional           TransactionInterceptor（经由 AOP 代理）  方法调用时
  @RequestMapping          RequestMappingHandlerMapping            请求分发时
```

图解说明：

- 注解本身没有任何魔力，**真正干活的是对应的后置处理器**；处理器没注册，注解就是一堆注释。
- 前两行改的是「图纸」，中间两行改的是「Bean」，后两行发生在「方法调用时」。
- 排障口诀：注解不生效 → 先确认处理它的那个 PostProcessor 在不在、有没有被条件过滤掉。

---

## 三、Spring 中应用了哪些设计模式？

Spring 框架中广泛使用了不同类型的设计模式：

| 模式 | 在 Spring 中的应用 |
| --- | --- |
| **工厂模式** | Spring 容器本质是一个大工厂，使用工厂模式通过 `BeanFactory`、`ApplicationContext` 创建 bean 对象。 |
| **代理模式** | Spring AOP 功能就是通过代理模式来实现的，分为动态代理和静态代理。 |
| **单例模式** | Spring 中的 Bean 默认都是单例的，这样有利于容器对 Bean 的管理。 |
| **模板模式** | Spring 中 `JdbcTemplate`、`RestTemplate` 等以 Template 结尾的对数据库、网络等等进行操作的模板类，就使用到了模板模式。 |
| **观察者模式** | Spring 事件驱动模型就是观察者模式很经典的一个应用（`ApplicationEvent` / `ApplicationListener` / `ApplicationEventPublisher`）。 |
| **适配器模式** | Spring AOP 的增强或通知（Advice）使用到了适配器模式；Spring MVC 中也是用到了适配器模式适配 Controller（`HandlerAdapter`）。 |
| **策略模式** | Spring 中有一个 `Resource` 接口，它的不同实现类会根据不同的策略去访问资源（`ClassPathResource`、`FileSystemResource`、`UrlResource` 等）。 |

### 设计模式在 Spring 里的落点

```mermaid
flowchart TD
    A[Spring 容器] --> B[工厂模式<br/>BeanFactory / ApplicationContext]
    A --> C[单例模式<br/>默认 singleton + 单例缓存]
    A --> D[代理模式<br/>AOP：JDK 动态代理 / CGLIB]
    A --> E[模板模式<br/>JdbcTemplate / RestTemplate]
    A --> F[观察者模式<br/>ApplicationEvent / ApplicationListener]
    A --> G[适配器模式<br/>HandlerAdapter / Advice 适配]
    A --> H[策略模式<br/>Resource 实现族 / BeanDefinitionReader]
    A --> I[装饰器模式<br/>BeanPostProcessor 链式包装]
```

图解说明：

- 工厂 + 单例是容器本身的骨架：工厂负责「怎么造」，单例缓存负责「造一次就够」。
- 代理模式是 AOP 的实现基础，也是 `@Transactional` / `@Async` / `@Cacheable` 全部依赖的机制。
- 策略模式在 Spring 里出现频率极高：换一种资源加载方式、换一种 Bean 定义读取方式，本质都是换策略实现。

### 这些模式分别解决什么问题

```text
工厂模式   —— 把「new 什么实现」的决定权从业务代码挪到容器
  业务代码只认接口，容器按配置返回具体实现 → 换实现不改代码

单例模式   —— 全局只留一份，省内存、省创建开销
  代价：单例 Bean 持有可变状态时不线程安全

代理模式   —— 不改原类的前提下，在方法前后插入逻辑
  代价：自调用绕过代理 → 事务/异步/缓存注解失效

模板模式   —— 把重复的「开连接/关连接/异常处理」固化，只留变化点
  JdbcTemplate 只让你写 SQL 与结果映射

适配器模式 —— 用统一接口调用形态各异的 Handler
  HandlerAdapter 让 DispatcherServlet 不必知道 Controller 长什么样
```

图解说明：

- 每个模式都对应一个「不这么做会怎样」的痛点：工厂解决耦合，单例解决开销，代理解决横切，模板解决重复。
- Spring 的高明之处在于把这些模式**做成了开箱即用的基础设施**，开发者不用自己实现。
- 记住模式的代价同样重要：单例 → 线程安全；代理 → 自调用失效；这些正是常见线上问题的根源。

---

## 四、IoC 与 DI

### 4.1 什么是 IoC？什么是 DI？

Java 是面向对象的编程语言，一个个实例对象相互合作组成了业务逻辑。**原来，我们都是在代码里创建对象和对象的依赖。**

**IoC（Inversion of Control，控制反转）**：就是由容器来负责控制对象的生命周期和对象间的关系。以前是我们想要什么，就自己创建什么；现在是我们需要什么，容器就给我们送来什么。

也就是说，控制对象生命周期的不再是引用它的对象，而是容器。对具体对象而言，以前是它控制其它对象，现在所有对象都被容器控制，所以这就叫"控制反转"。

**DI（Dependency Injection，依赖注入）**：指的是容器在实例化对象的时候把它依赖的类注入给它。有的说法认为 IoC 和 DI 是一回事，有的说法是 IoC 是思想、DI 是 IoC 的实现。后一种说法更贴近 Spring 官方文档的表述：Martin Fowler 在 2004 年提出把 IoC 改名为更自解释的"依赖注入"。

**为什么要使用 IoC？** 最主要的是两个字——**解耦**。硬编码会造成对象间的过度耦合，使用 IoC 之后，我们可以不用关心对象间的依赖，专心开发应用就行。

对比示意：

```java
// 引入 IoC 之前：业务类自己 new 依赖，耦合在编译期固化
public class OrderService {
    private final OrderDao orderDao = new JdbcOrderDao(); // 想换成 MyBatis 实现就得改代码
}

// 引入 IoC 之后：只声明依赖，容器负责注入
public class OrderService {
    private final OrderDao orderDao;
    public OrderService(OrderDao orderDao) { // 构造器注入
        this.orderDao = orderDao;
    }
}
```

### 4.1 图解：控制权到底交给了谁

```mermaid
flowchart LR
    subgraph 引入 IoC 之前
        A1[OrderService] -->|自己 new| A2[JdbcOrderDao]
        A2 -->|自己 new| A3[DataSource / Connection]
    end
    subgraph 引入 IoC 之后
        B0[IoC 容器] -->|创建 + 注入| B1[OrderService]
        B0 -->|创建 + 注入| B2[JdbcOrderDao]
        B0 -->|创建 + 注入| B3[DataSource]
        B1 -.只声明依赖.-> B2
    end
    A1 -.控制权反转.-> B0
```

图解说明：

- 之前：**业务类自己掌控依赖的创建**，换个 DAO 实现必须改源码重新编译。
- 之后：**容器掌控所有对象的创建与装配**，业务类只留一个「我需要 OrderDao」的声明。
- 反转的正是「谁来决定用哪个实现」——这才是 IoC 的本质，而不是「少写几个 new」。

### 4.2 Spring IoC 的实现机制（手写 mini 版）

Spring 的 IoC 本质就是一个大工厂。想想一个工厂是怎么运行的：

- **生产产品**：一个工厂最核心的功能就是生产产品。在 Spring 里，不用 Bean 自己来实例化，而是交给 Spring，应该怎么实现呢？——答案毫无疑问，**反射**。那么这个厂子的生产管理是怎么做的？——**工厂模式**。
- **库存产品**：工厂一般都是有库房的，用来库存产品，毕竟生产的产品不能立马就拉走。Spring 我们都知道是一个容器，这个容器里存的就是对象，不能每次来取对象都得现场反射创建对象，得把创建出的对象存起来。
- **订单处理**：还有最重要的一点，工厂根据什么来提供产品呢？**订单**。这些订单可能五花八门，有线上签的、有到工厂签的、还有工厂销售上门签的……最后经过处理，指导工厂的出货。在 Spring 里，也有这样的订单，它就是 **bean 的定义和依赖关系**，可以是 xml 形式，也可以是我们最熟悉的注解形式。

下面简单实现一个 mini 版的 Spring IoC。

**Bean 定义**：Bean 通过一个配置文件定义，把它解析成一个类型。

```properties
# beans.properties
# 偷懒，这里直接用了最方便解析的 properties，用一个 <key,value> 类型的配置来代表 Bean 的定义，
# 其中 key 是 beanName，value 是 class
userDao:cn.fighter3.bean.UserDao
```

**BeanDefinition.java** —— bean 定义类，配置文件中 bean 定义对应的实体：

```java
public class BeanDefinition {

    private String beanName;

    private Class beanClass;
    //省略getter、setter
}
```

**ResourceLoader.java** —— 资源加载器，用来完成配置文件中配置的加载：

```java
public class ResourceLoader {

    public static Map<String, BeanDefinition> getResource() {
        Map<String, BeanDefinition> beanDefinitionMap = new HashMap<>(16);
        Properties properties = new Properties();
        try {
            InputStream inputStream = ResourceLoader.class.getResourceAsStream("/beans.properties");
            properties.load(inputStream);
            Iterator<String> it = properties.stringPropertyNames().iterator();
            while (it.hasNext()) {
                String key = it.next();
                String className = properties.getProperty(key);
                BeanDefinition beanDefinition = new BeanDefinition();
                beanDefinition.setBeanName(key);
                Class clazz = Class.forName(className);
                beanDefinition.setBeanClass(clazz);
                beanDefinitionMap.put(key, beanDefinition);
            }
            inputStream.close();
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
        return beanDefinitionMap;
    }

}
```

**BeanRegister.java** —— 对象注册器，这里用于单例 bean 的缓存，我们大幅简化，默认所有 bean 都是单例的。可以看到所谓单例注册，也很简单，不过是往 HashMap 里存对象：

```java
public class BeanRegister {

    //单例Bean缓存
    private Map<String, Object> singletonMap = new HashMap<>(32);

    /**
     * 获取单例Bean
     *
     * @param beanName bean名称
     * @return
     */
    public Object getSingletonBean(String beanName) {
        return singletonMap.get(beanName);
    }

    /**
     * 注册单例bean
     *
     * @param beanName
     * @param bean
     */
    public void registerSingletonBean(String beanName, Object bean) {
        if (singletonMap.containsKey(beanName)) {
            return;
        }
        singletonMap.put(beanName, bean);
    }

}
```

**BeanFactory.java** —— 对象工厂，最核心的一个类。在它初始化的时候，创建了 bean 注册器，完成了资源的加载。获取 bean 的时候，先从单例缓存中取，如果没有取到，就创建并注册一个 bean：

```java
public class BeanFactory {

    private Map<String, BeanDefinition> beanDefinitionMap = new HashMap<>();

    private BeanRegister beanRegister;

    public BeanFactory() {
        //创建bean注册器
        beanRegister = new BeanRegister();
        //加载资源
        this.beanDefinitionMap = new ResourceLoader().getResource();
    }

    /**
     * 获取bean
     *
     * @param beanName bean名称
     * @return
     */
    public Object getBean(String beanName) {
        //从bean缓存中取
        Object bean = beanRegister.getSingletonBean(beanName);
        if (bean != null) {
            return bean;
        }
        //根据bean定义，创建bean
        return createBean(beanDefinitionMap.get(beanName));
    }

    /**
     * 创建Bean
     *
     * @param beanDefinition bean定义
     * @return
     */
    private Object createBean(BeanDefinition beanDefinition) {
        try {
            Object bean = beanDefinition.getBeanClass().newInstance();
            //缓存bean
            beanRegister.registerSingletonBean(beanDefinition.getBeanName(), bean);
            return bean;
        } catch (InstantiationException | IllegalAccessException e) {
            e.printStackTrace();
        }
        return null;
    }
}
```

**UserDao.java** —— 我们的 Bean 类，很简单：

```java
public class UserDao {

    public void queryUserInfo(){
        System.out.println("A good man.");
    }
}
```

**单元测试**：

```java
public class ApiTest {
    @Test
    public void test_BeanFactory() {
        //1.创建bean工厂(同时完成了加载资源、创建注册单例bean注册器的操作)
        BeanFactory beanFactory = new BeanFactory();

        //2.第一次获取bean（通过反射创建bean，缓存bean）
        UserDao userDao1 = (UserDao) beanFactory.getBean("userDao");
        userDao1.queryUserInfo();

        //3.第二次获取bean（从缓存中获取bean）
        UserDao userDao2 = (UserDao) beanFactory.getBean("userDao");
        userDao2.queryUserInfo();
    }
}
```

**运行结果**：

```text
A good man.
A good man.
```

至此，一个"乞丐 + 破船版"的 Spring 就完成了，代码也比较完整，有条件的可以跑一下。

> 原文提醒：因为时间 + 篇幅的限制，这个 demo 比较简陋，没有面向接口、没有解耦、边界检查、异常处理……健壮性、扩展性都有很大的不足。可以把它当作理解 IoC 容器骨架的入口：真实的 Spring 在这个骨架上加了 Bean 定义的丰富元数据、Bean 后置处理器链、循环依赖三级缓存、作用域、延迟初始化、事件机制等。

### mini 版与真实 Spring 的对照

```mermaid
flowchart TD
    A[配置文件<br/>beans.properties] --> B[BeanDefinitionReader<br/>读 key=beanName, value=class]
    B --> C[BeanDefinition<br/>class 等元数据]
    C --> D[BeanRegister<br/>registerBeanDefinition]
    D --> E[BeanFactory<br/>getBean 触发]
    E --> F[反射 newInstance 创建]
    F --> G[存入单例 Map]
    G --> H[业务代码拿到对象]
    H -.真实 Spring 多出来的.-> I[属性注入 / @Autowired]
    H -.真实 Spring 多出来的.-> J[BeanPostProcessor 链]
    H -.真实 Spring 多出来的.-> K[三级缓存解决循环依赖]
    H -.真实 Spring 多出来的.-> L[作用域 / 懒加载 / 事件机制]
```

图解说明：

- mini 版只实现了**「配置 → 图纸 → 注册 → 反射创建 → 缓存」**这条主干，已经具备容器的最小骨架。
- 虚线部分才是 Spring 真正复杂的地方：注入、后置处理器链、三级缓存、作用域、事件。
- 记住这张对照图，就能理解「Spring 无非是把工厂模式 + 反射 + 单例缓存做扎实，再叠一层扩展点」。

### 4.3 BeanFactory 和 ApplicationContext

可以这么形容：**BeanFactory 是 Spring 的"心脏"，ApplicationContext 是完整的"身躯"。**

- **BeanFactory（Bean 工厂）**是 Spring 框架的基础设施，**面向 Spring 本身**。
- **ApplicationContext（应用上下文）**建立在 BeanFactory 基础上，**面向使用 Spring 框架的开发者**。

#### BeanFactory 接口

`BeanFactory` 是类的通用工厂，可以创建并管理各种类的对象。Spring 为 BeanFactory 提供了很多种实现，最常用的是 `XmlBeanFactory`，但它在 Spring 3.1 起就被标记为废弃（Spring 3.2 中已明确弃用，后续大版本移除），建议使用 `XmlBeanDefinitionReader` + `DefaultListableBeanFactory` 的组合。

`BeanFactory` 接口位于类结构树的顶端，它最主要的方法就是 `getBean(String var1)`，这个方法从容器中返回特定名称的 Bean。BeanFactory 的功能通过其它的接口得到了不断的扩展，比如 `AbstractAutowireCapableBeanFactory` 定义了将容器中的 Bean 按照某种规则（比如按名字匹配、按类型匹配等）进行自动装配的方法。

看一个 `XmlBeanFactory`（已过期）获取 bean 的例子：

```java
public class HelloWorldApp{

    public static void main(String[] args) {

        BeanFactory factory = new XmlBeanFactory(new ClassPathResource("beans.xml"));

        HelloWorld obj = (HelloWorld) factory.getBean("helloWorld");

        obj.getMessage();

    }

}
```

#### ApplicationContext 接口

`ApplicationContext` 由 `BeanFactory` 派生而来，提供了更多面向实际应用的功能。可以这么说：**使用 BeanFactory 就是手动档，使用 ApplicationContext 就是自动档。**

`ApplicationContext` 继承了 `HierarchicalBeanFactory` 和 `ListableBeanFactory` 接口，在此基础上还通过其他的接口扩展了 BeanFactory 的功能，包括：

- Bean instantiation/wiring（Bean 的实例化/串联）
- 自动的 `BeanPostProcessor` 注册
- 自动的 `BeanFactoryPostProcessor` 注册
- 方便的 `MessageSource` 访问（i18n）
- `ApplicationEvent` 的发布
- 与 BeanFactory 懒加载的方式不同，它是**预加载**，所以每一个 bean 都在 ApplicationContext 启动之后实例化

ApplicationContext 的使用例子：

```java
public class HelloWorldApp{

    public static void main(String[] args) {

        ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");

        HelloWorld obj = (HelloWorld) context.getBean("helloWorld");

        obj.getMessage();

    }

}
```

**ApplicationContext 包含 BeanFactory 的所有特性，通常推荐使用前者。** 常见实现类：`ClassPathXmlApplicationContext`、`FileSystemXmlApplicationContext`、`AnnotationConfigApplicationContext`、`WebApplicationContext`（Web 环境）。

### 4.4 Spring 容器启动阶段会干什么？

Spring 的 IoC 容器工作的过程，其实可以划分为两个阶段：**容器启动阶段**和 **Bean 实例化阶段**。

其中**容器启动阶段**主要做的工作是加载和解析配置文件，保存到对应的 Bean 定义中：

1. 容器启动开始，首先会通过某种途径加载 **Configuration MetaData**（配置元数据）。
2. 在大部分情况下，容器需要依赖某些工具类（**BeanDefinitionReader**）对加载的 Configuration MetaData 进行解析和分析，并将分析后的信息组装为相应的 **BeanDefinition**。
3. 最后把这些保存了 Bean 定义必要信息的 BeanDefinition，注册到相应的 **BeanDefinitionRegistry**，这样容器启动就完成了。

理解这个阶段很关键：Spring 的 IoC 容器本身与配置元数据的**格式**是完全解耦的——元数据可以是 XML、Java 注解或 Java 代码（JavaConfig），容器只认 BeanDefinition。

### 容器启动 vs Bean 实例化：两个阶段

```mermaid
flowchart TD
    A[容器启动阶段] --> A1[加载 Configuration MetaData<br/>XML / 注解 / JavaConfig]
    A1 --> A2[BeanDefinitionReader 解析]
    A2 --> A3[组装成 BeanDefinition]
    A3 --> A4[注册到 BeanDefinitionRegistry]
    A4 --> B[Bean 实例化阶段]
    B --> B1[BeanFactoryPostProcessor<br/>加工图纸]
    B1 --> B2[getBean 触发<br/>预加载容器会主动批量创建]
    B2 --> B3[实例化 → 属性赋值 → 初始化]
    B3 --> B4[就绪，进入单例缓存]
```

图解说明：

- 启动阶段只产生**图纸**，对象数量为 0；实例化阶段才真正 `new` 对象。
- 「先收齐全部图纸再生产」是 Spring 能做条件装配、依赖排序、循环依赖检测的前提。
- `BeanFactory` 默认**懒加载**（第一次 `getBean` 才造），`ApplicationContext` 默认**预加载**（启动就造完），所以后者能在启动期暴露配置错误。

### 4.5 Spring Bean 生命周期

在 Spring 中，基本容器 `BeanFactory` 和扩展容器 `ApplicationContext` 的实例化时机不太一样：**BeanFactory 采用延迟初始化**的方式，也就是只有在第一次 `getBean()` 的时候才会实例化 Bean；**ApplicationContext 启动之后会实例化所有的 Bean 定义**（除非标注了 `lazy-init="true"` 或 `@Lazy`）。

Spring IoC 中 Bean 的生命周期大致分为四个阶段：**实例化（Instantiation）、属性赋值（Populate）、初始化（Initialization）、销毁（Destruction）**。

稍微详细一些的过程：

| 序号 | 阶段 | 说明 |
| --- | --- | --- |
| 1 | 实例化 | 实例化一个 Bean 对象（调用构造方法 / 工厂方法） |
| 2 | 属性赋值 | 为 Bean 设置相关属性和依赖 |
| 3 | 初始化前 | `BeanNameAware#setBeanName`、`BeanFactoryAware#setBeanFactory` 等 Aware 回调 |
| 4 | 初始化前 | `BeanPostProcessor#postProcessBeforeInitialization` |
| 5、6 | 真正的初始化 | `InitializingBean#afterPropertiesSet` 与自定义 `init-method` |
| 7 | 初始化后 | `BeanPostProcessor#postProcessAfterInitialization`；初始化完成之后 Bean 就可以被使用了 |
| 8 | 销毁准备 | 注册销毁的相关调用接口（`DisposableBean` / `destroy-method`），为真正销毁时执行 |
| 9、10 | 销毁 | 容器关闭时真正销毁 Bean，执行 `DisposableBean#destroy` 与自定义 `destroy-method` |

简单总结：Bean 生命周期里**初始化**的过程相对步骤会多一些，比如前置、后置的处理。

下面通过一个实例来看具体细节。定义一个 `PersonBean` 类，实现 `DisposableBean`、`InitializingBean`、`BeanFactoryAware`、`BeanNameAware` 这 4 个接口，同时还有自定义的 `init-method` 和 `destroy-method`：

```java
public class PersonBean implements InitializingBean, BeanFactoryAware, BeanNameAware, DisposableBean {

    /**
     * 身份证号
     */
    private Integer no;

    /**
     * 姓名
     */
    private String name;

    public PersonBean() {
        System.out.println("1.调用构造方法：我出生了！");
    }

    public Integer getNo() {
        return no;
    }

    public void setNo(Integer no) {
        this.no = no;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
        System.out.println("2.设置属性：我的名字叫"+name);
    }

    @Override
    public void setBeanName(String s) {
        System.out.println("3.调用BeanNameAware#setBeanName方法:我要上学了，起了个学名");
    }

    @Override
    public void setBeanFactory(BeanFactory beanFactory) throws BeansException {
        System.out.println("4.调用BeanFactoryAware#setBeanFactory方法：选好学校了");
    }

    @Override
    public void afterPropertiesSet() throws Exception {
        System.out.println("6.InitializingBean#afterPropertiesSet方法：入学登记");
    }

    public void init() {
        System.out.println("7.自定义init方法：努力上学ing");
    }

    @Override
    public void destroy() throws Exception {
        System.out.println("9.DisposableBean#destroy方法：平淡的一生落幕了");
    }

    public void destroyMethod() {
        System.out.println("10.自定义destroy方法:睡了，别想叫醒我");
    }

    public void work(){
        System.out.println("Bean使用中：工作，只有对社会没有用的人才放假。。");
    }

}
```

定义一个 `MyBeanPostProcessor` 实现 `BeanPostProcessor` 接口：

```java
public class MyBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
        System.out.println("5.BeanPostProcessor.postProcessBeforeInitialization方法：到学校报名啦");
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {
        System.out.println("8.BeanPostProcessor#postProcessAfterInitialization方法：终于毕业，拿到毕业证啦！");
        return bean;
    }

}
```

配置文件，指定 `init-method` 和 `destroy-method` 属性：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean name="myBeanPostProcessor" class="cn.fighter3.spring.life.MyBeanPostProcessor" />

    <bean name="personBean" class="cn.fighter3.spring.life.PersonBean"
          init-method="init" destroy-method="destroyMethod">
        <property name="idNo" value="80669865"/>
        <property name="name" value="张铁钢" />
    </bean>

</beans>
```

> 原文此处 `<property name="idNo" .../>` 与类中的字段 `no` 不一致（没有 `setIdNo` 方法），直接运行会抛 `InvalidPropertyException`。要跑通这个例子，需要把属性名改成 `no`，或在类中补一个 `setIdNo`。这正好说明了一件事：**XML 里的 property name 必须对应一个可写的 JavaBean 属性**。

测试：

```java
public class Main {

    public static void main(String[] args) {

        ApplicationContext context = new ClassPathXmlApplicationContext("spring-config.xml");

        PersonBean personBean = (PersonBean) context.getBean("personBean");

        personBean.work();

        ((ClassPathXmlApplicationContext) context).destroy();

    }

}
```

运行结果：

```text
1.调用构造方法：我出生了！
2.设置属性：我的名字叫张铁钢
3.调用BeanNameAware#setBeanName方法:我要上学了，起了个学名
4.调用BeanFactoryAware#setBeanFactory方法：选好学校了
5.BeanPostProcessor#postProcessBeforeInitialization方法：到学校报名啦
6.InitializingBean#afterPropertiesSet方法：入学登记
7.自定义init方法：努力上学ing
8.BeanPostProcessor#postProcessAfterInitialization方法：终于毕业，拿到毕业证啦！
Bean使用中：工作，只有对社会没有用的人才放假。。
9.DisposableBean#destroy方法：平淡的一生落幕了
10.自定义destroy方法:睡了，别想叫醒我
```

关于源码：Bean 创建过程可以查看 `AbstractBeanFactory#doGetBean` 方法，在这个方法里可以看到 Bean 的实例化、赋值、初始化的过程；至于最终的销毁，可以看看 `ConfigurableApplicationContext#close()`。

### Bean 生命周期时序图（对应上面 10 行输出）

```mermaid
sequenceDiagram
    participant F as BeanFactory
    participant B as PersonBean
    participant P as MyBeanPostProcessor
    Note over F,B: ① 实例化
    F->>B: 调用构造方法「我出生了」
    Note over F,B: ② 属性赋值
    F->>B: setName / setNo（populateBean）
    Note over F,B: ③ Aware 回调
    F->>B: setBeanName → setBeanFactory
    Note over F,P: ④ 初始化前
    F->>P: postProcessBeforeInitialization
    Note over F,B: ⑤ 初始化
    F->>B: afterPropertiesSet → init-method
    Note over F,P: ⑥ 初始化后
    F->>P: postProcessAfterInitialization（AOP 代理在此生成）
    Note over B: ⑦ Bean 使用中 work()
    Note over F,B: ⑧ 容器关闭
    F->>B: destroy() → destroy-method
```

图解说明：

- 顺序可概括为「**实例化 → 属性赋值 → Aware → 前置处理 → 初始化 → 后置处理 → 使用 → 销毁**」，与上面 `PersonBean` 的 10 行输出逐行对应。
- 两个 BeanPostProcessor 钩子是最重要的扩展点：AOP 代理、@Autowired 注入都是靠它们完成的。
- 销毁只在容器关闭时触发（`close()` 或 `registerShutdownHook()`），**prototype 作用域的 Bean 不会被容器销毁**。

### 生命周期里最容易踩的坑

```text
坑 1：XML property name 没有对应 setter
  <property name="idNo" value="..."/>  ← 类里只有 setNo()
  → InvalidPropertyException

坑 2：以为 prototype 会被容器销毁
  prototype Bean 创建完就交给调用方，容器不管 destroy 回调
  → 资源泄漏（连接、线程池要自己关）

坑 3：自定义 BeanPostProcessor 依赖了普通业务 Bean
  → 该 Bean 被提前实例化，跳过部分后置处理，
     「我的 @Autowired 怎么没生效」常源于此

坑 4：只 new 容器不 close
  → destroy-method / @PreDestroy 永远不执行
```

图解说明：

- 坑 1 是原文 `PersonBean` 示例自带的 bug，正好说明 **property name 必须对应可写 JavaBean 属性**。
- 坑 2 提醒：需要销毁回调的 Bean 不要随手设成 `prototype`，否则资源回收要自己兜底。
- 坑 3、4 都属于「扩展点用得太早」或「容器没正常关闭」——都是排查生命周期问题时的高频现场。

### 4.6 Bean 定义和依赖定义有哪些方式？

有三种方式：**直接编码方式、配置文件方式、注解方式**。

1. **直接编码方式**：我们一般接触不到直接编码的方式，但其实其它的方式最终都要通过直接编码来实现（即 `BeanDefinitionRegistry` / `BeanFactory` 的编程式注册 API）。
2. **配置文件方式**：通过 xml、properties 类型的配置文件，配置相应的依赖关系，Spring 读取配置文件，完成依赖关系的注入。
3. **注解方式**：注解方式应该是我们用的最多的一种方式了，在相应的地方使用注解修饰，Spring 会扫描注解，完成依赖关系的注入。

### 4.7 有哪些依赖注入的方法？

Spring 支持**构造方法注入、属性注入、工厂方法注入**，其中工厂方法注入又可以分为**静态工厂方法注入**和**非静态工厂方法注入**。

#### 构造方法注入

通过调用类的构造方法，将接口实现类通过构造方法变量传入：

```java
public CatDaoImpl(String message){
    this.message = message;
}
```

```xml
<bean id="CatDaoImpl" class="com.CatDaoImpl">
    <constructor-arg value="message"></constructor-arg>
</bean>
```

构造器注入的优点是依赖不可变（可用 `final`）、对象一旦创建就是完全初始化的，便于单元测试；缺点是无法解决构造器循环依赖。

#### 属性注入（Setter 注入）

通过 Setter 方法完成调用类所需依赖的注入：

```java
public class Id {
    private int id;

    public int getId() { return id; }

    public void setId(int id) { this.id = id; }
}
```

```xml
<bean id="id" class="com.id">
    <property name="id" value="123"></property>
</bean>
```

#### 工厂方法注入

**静态工厂注入**：静态工厂顾名思义，就是通过调用静态工厂的方法来获取自己需要的对象。为了让 Spring 管理所有对象，我们不能直接通过"工厂类.静态方法()"来获取对象，而是依然通过 Spring 注入的形式获取：

```java
public class DaoFactory { //静态工厂

    public static final FactoryDao getStaticFactoryDaoImpl(){
        return new StaticFacotryDaoImpl();
    }
}

public class SpringAction {

    //注入对象
    private FactoryDao staticFactoryDao;

    //注入对象的 set 方法
    public void setStaticFactoryDao(FactoryDao staticFactoryDao) {
        this.staticFactoryDao = staticFactoryDao;
    }

}
```

```xml
<!--factory-method="getStaticFactoryDaoImpl"指定调用哪个工厂方法-->
<bean name="springAction" class="SpringAction">
    <!--使用静态工厂的方法注入对象,对应下面的配置文件-->
    <property name="staticFactoryDao" ref="staticFactoryDao"></property>
</bean>

<!--此处获取对象的方式是从工厂类中获取静态方法-->
<bean name="staticFactoryDao" class="DaoFactory"
      factory-method="getStaticFactoryDaoImpl"></bean>
```

**非静态工厂注入**：非静态工厂，也叫实例工厂，意思是工厂方法不是静态的，所以我们需要首先 new 一个工厂实例，再调用普通的实例方法：

```java
//非静态工厂
public class DaoFactory {
    public FactoryDao getFactoryDaoImpl(){
        return new FactoryDaoImpl();
    }
}

public class SpringAction {
    //注入对象
    private FactoryDao factoryDao;

    public void setFactoryDao(FactoryDao factoryDao) {
        this.factoryDao = factoryDao;
    }
}
```

```xml
<bean name="springAction" class="SpringAction">
    <!--使用非静态工厂的方法注入对象,对应下面的配置文件-->
    <property name="factoryDao" ref="factoryDao"></property>
</bean>

<!--此处获取对象的方式是从工厂类中获取实例方法-->
<bean name="daoFactory" class="com.DaoFactory"></bean>

<bean name="factoryDao" factory-bean="daoFactory" factory-method="getFactoryDaoImpl"></bean>
```

### 4.8 Spring 有哪些自动装配的方式？

**什么是自动装配？** Spring IoC 容器知道所有 Bean 的配置信息，此外，通过 Java 反射机制还可以获知实现类的结构信息，如构造方法的结构、属性等信息。掌握所有 Bean 的这些信息后，Spring IoC 容器就可以按照某种规则对容器中的 Bean 进行自动装配，而无须通过显式的方式进行依赖配置。

Spring 提供的这种方式，可以按照某些规则进行 Bean 的自动装配，`<bean>` 元素提供了一个指定自动装配类型的属性：`autowire="<自动装配类型>"`。

Spring 提供了 4 种自动装配类型：

| 类型 | 说明 |
| --- | --- |
| `byName` | 根据名称进行自动匹配。假设 Boss 有一个名为 car 的属性，如果容器中刚好有一个名为 car 的 bean，Spring 就会自动将其装配给 Boss 的 car 属性。 |
| `byType` | 根据类型进行自动匹配。假设 Boss 有一个 Car 类型的属性，如果容器中刚好有一个 Car 类型的 Bean，Spring 就会自动将其装配给 Boss 这个属性。 |
| `constructor` | 与 byType 类似，只不过它是针对构造函数注入而言的。如果 Boss 有一个构造函数，构造函数包含一个 Car 类型的入参，如果容器中有一个 Car 类型的 Bean，则 Spring 将自动把这个 Bean 作为 Boss 构造函数的入参；如果容器中没有找到和构造函数入参匹配类型的 Bean，则 Spring 将抛出异常。 |
| `autodetect` | 根据 Bean 的自省机制决定采用 byType 还是 constructor 进行自动装配：如果 Bean 提供了默认的构造函数，则采用 byType，否则采用 constructor。 |

> 注意事项：
> - XML 的 `autowire` 只对**本 bean 自己的属性**生效，且 `byType` 在容器中存在多个候选时会抛异常。
> - `autodetect` 属于 XML 自动装配时代的产物，在较新的 Spring 版本中已被弃用/移除，**以具体版本为准**。
> - 实际开发中更推荐用注解 `@Autowired`（默认按类型）+ `@Qualifier`（按名称限定）或构造器注入，而不是 XML 的 `autowire`。

### 4.9 Spring 中的 Bean 作用域有哪些？

Spring 的 Bean 主要支持五种作用域：

| 作用域 | 说明 |
| --- | --- |
| `singleton` | 在 Spring 容器仅存在一个 Bean 实例，Bean 以单实例的方式存在，是 Bean 默认的作用域。 |
| `prototype` | 每次从容器中调用 Bean 时，都会返回一个新的实例。 |
| `request` | 每一次 HTTP 请求都会产生一个新的 Bean，该 Bean 仅在当前 HTTP Request 内有效。 |
| `session` | 同一个 HTTP Session 共享一个 Bean，不同的 HTTP Session 使用不同的 Bean。 |
| `globalSession` | 同一个全局 Session 共享一个 Bean，只用于基于 Portlet 的 Web 应用，Spring 5 中已经不存在了。 |

后三个作用域只在 Web 应用中适用（依赖 `spring-web` 中的 `RequestContextListener` / `RequestScope` 等支持）。`globalSession` 已在 Spring 5 中移除。

另外补充：`application`（ServletContext 级别）、`websocket`（WebSocket 会话级别）也是 Web 环境下的可选作用域，具体以所用版本为准。

### 4.10 Spring 中的单例 Bean 会存在线程安全问题吗？

**结论：Spring 中的单例 Bean 不是线程安全的。**

因为单例 Bean 全局只有一个实例，所有线程共享。如果说单例 Bean 是无状态的，也就是线程中的操作不会对 Bean 中的成员变量执行查询以外的操作，那么这个单例 Bean 是线程安全的。比如 Spring MVC 的 Controller、Service、Dao 等，这些 Bean 大多是无状态的，只关注于方法本身。

假如这个 Bean 是有状态的，也就是会对 Bean 中的成员变量进行写操作，那么可能就存在线程安全的问题。

**单例 Bean 线程安全问题怎么解决？** 常见的有这些解决办法：

1. **将 Bean 定义为多例**（`prototype`）：这样每一个线程请求过来都会创建一个新的 Bean，但是这样容器就不好管理 Bean，不能这么办。
2. **在 Bean 对象中尽量避免定义可变的成员变量**：削足适履了属于是，也不能这么干。
3. **将 Bean 中的成员变量保存在 ThreadLocal 中**（推荐）：我们知道 `ThreadLocal` 能保证多线程下变量的隔离，可以在类中定义一个 `ThreadLocal` 成员变量，将需要的可变成员变量保存在 ThreadLocal 里，这是推荐的一种方式。

注意：使用 `ThreadLocal` 要在请求结束时 `remove()`，避免线程池复用导致脏数据与内存泄漏；也可以考虑使用不可变对象（`final` + 不可变集合）或用 `prototype` 作用域 + `ObjectProvider` 按需获取。

### 4.11 循环依赖

**什么是循环依赖？** 简单说就是自己依赖自己，或者和别的 Bean 相互依赖。

**只有单例的 Bean 才存在循环依赖的情况**，原型（Prototype）情况下，Spring 会直接抛出异常。原因很简单：A、B 循环依赖，A 实例化的时候发现依赖 B，创建 B 实例；创建 B 的时候发现需要 A，又去创建 A……无限套娃，直接把系统干垮。

**Spring 可以解决哪些情况的循环依赖？** Spring 不支持基于构造器注入的循环依赖。但是假如 A、B 循环依赖，如果一个是构造器注入、一个是 setter 注入呢？几种情形：

| 情形 | 是否可解 |
| --- | --- |
| 单例 + setter 注入（互相） | 可以 |
| 单例 + 构造器注入（互相） | 不可以 |
| 多例（prototype）任意方式 | 不可以（直接抛异常） |
| 单例，AB 都是 setter 注入 | 可以 |
| 单例，A 先创建且构造器依赖 B，B 用 setter 依赖 A | 与创建顺序相关（见下） |

原文指出：第四种可以而第五种不可以的原因是 Spring 在创建 Bean 时默认会根据自然排序进行创建，所以 A 会先于 B 进行创建。

所以简单总结：**当循环依赖的实例都采用 setter 方法注入的时候，Spring 可以支持；都采用构造器注入的时候，不支持；构造器注入和 setter 注入同时存在的时候，看天（取决于创建顺序与注入方式）。**

### 4.12 Spring 怎么解决循环依赖？

其实正确答案是"开发人员做好设计，别让 Bean 循环依赖"，但面试往往还要问机制。

我们都知道，单例 Bean 初始化完成要经历三步：**实例化 → 属性赋值（注入）→ 初始化**。注入就发生在第二步，结合这个过程，Spring 通过**三级缓存**解决了循环依赖：

| 缓存 | 类型 | 作用 |
| --- | --- | --- |
| 一级缓存 | `Map<String, Object> singletonObjects` | 单例池，用于保存实例化、属性赋值（注入）、初始化都完成的 bean 实例 |
| 二级缓存 | `Map<String, Object> earlySingletonObjects` | 早期曝光对象，用于保存实例化完成的 bean 实例 |
| 三级缓存 | `Map<String, ObjectFactory<?>> singletonFactories` | 早期曝光对象工厂，用于保存 bean 创建工厂，以便于后面扩展有机会创建代理对象 |

三级缓存解决循环依赖的过程（当 A、B 两个类发生循环依赖时）：

1. **A 实例的初始化过程**：创建 A 实例，实例化的时候把 A 对象工厂放入三级缓存，表示 A 开始实例化了——虽然这个对象还不完整，但是先曝光出来让大家知道。
2. A 注入属性时，发现依赖 B，此时 B 还没有被创建出来，所以去实例化 B。
3. 同样，B 注入属性时发现依赖 A，它就会从缓存里找 A 对象，**依次从一级到三级缓存查询 A**，从三级缓存通过对象工厂拿到 A，发现 A 虽然不太完善但是存在，把 A 放入二级缓存，同时删除三级缓存中的 A；此时 B 已经实例化并且初始化完成，把 B 放入一级缓存。
4. 接着 A 继续属性赋值，顺利从一级缓存拿到实例化且初始化完成的 B 对象，A 对象创建也完成，删除二级缓存中的 A，同时把 A 放入一级缓存。
5. 最后，一级缓存中保存着实例化、初始化都完成的 A、B 对象。

所以我们就知道为什么 Spring 能解决 setter 注入的循环依赖了：**因为实例化和属性赋值是分开的，所以里面有操作的空间**。如果都是构造器注入，那么都得在实例化这一步完成注入，自然无法支持。

### 4.13 为什么要三级缓存？二级不行吗？

不行，主要是为了**生成代理对象**。如果没有代理，使用二级缓存解决循环依赖也是 OK 的；但如果存在代理，三级没有问题，二级就不行了。

因为三级缓存中放的是**生成具体对象的匿名内部类（`ObjectFactory`）**，获取 Object 的时候，它可以生成代理对象，也可以返回普通对象。使用三级缓存主要是为了保证**不管什么时候使用的都是一个对象**。

假设只有二级缓存的情况：往二级缓存中放的是一个普通的 Bean 对象，Bean 初始化过程中通过 `BeanPostProcessor` 去生成代理对象之后，覆盖掉二级缓存中的普通 Bean 对象，那么可能就导致取到的 Bean 对象不一致了。

### 三级缓存运转时序（A ⇄ B 互相 setter 注入）

```mermaid
sequenceDiagram
    participant C as getBean(A)
    participant L1 as 一级 singletonObjects
    participant L2 as 二级 earlySingletonObjects
    participant L3 as 三级 singletonFactories
    C->>L1: 查 A，未命中
    C->>L3: 放入 A 的 ObjectFactory（标记正在创建）
    Note over C: A 实例化完成（半成品）
    C->>C: A 注入属性 → 发现依赖 B
    C->>L1: 查 B，未命中 → 开始创建 B
    Note over C: B 实例化完成
    C->>C: B 注入属性 → 发现依赖 A
    C->>L1: 查 A，未命中
    C->>L2: 查 A，未命中
    C->>L3: 查 A，命中 ObjectFactory
    L3-->>L2: getObject() → A 提前曝光（此时可生成代理），移出三级
    L2-->>C: B 拿到 A（半成品引用）
    Note over C: B 初始化完成 → 放入一级缓存
    C->>L1: A 拿到完整的 B，完成注入与初始化
    C->>L2: 移除 A 的早期引用
    C->>L1: A 放入一级缓存
```

图解说明：

- 关键在于**「实例化」与「属性赋值」是分开的两步**：实例化完就能把半成品提前曝光，注入时才有东西可拿。
- 构造器注入为什么解不了？因为构造器参数必须在**实例化之前**就准备好，那时对象还没 `new` 出来，无从曝光。
- 三级存 `ObjectFactory` 而非对象本身，是为了**在需要代理时保证拿到的始终是同一个（代理）对象**——这正是「二级不够」的原因。

### 三级缓存的存储视角

```text
时间轴 ─────────────────────────────────────────────────────────►

创建 A 前     三级: { A → ObjectFactory }        （还没有对象，只有工厂）
A 实例化后    三级: { A → ObjectFactory }  +  A 堆上已存在半成品
B 来取 A      二级: { A → 半成品(或代理) }   三级: {}   ← 升级到二级
B 完成        一级: { B → 成品 }              二级: { A }
A 完成        一级: { A → 成品, B → 成品 }    二级: {}   ← 二级被清空

查找顺序永远是：一级 → 二级 → 三级；命中后向上「升级」并清理下层
```

图解说明：

- 三级缓存不是三个并列的池子，而是**同一个 Bean 在生命周期不同阶段的三种存放位置**。
- 一级缓存才是真正的「单例池」，只有完全初始化好的 Bean 才会进来。
- 循环依赖一旦解开，二级/三级就会被打扫干净——所以平时查缓存问题只看一级即可。

### 4.14 `@Autowired` 的实现原理

实现 `@Autowired` 的关键是：**`AutowiredAnnotationBeanPostProcessor`**。

在 Bean 的初始化阶段，会通过 Bean 后置处理器来进行一些前置和后置的处理。实现 `@Autowired` 的功能，也是通过后置处理器来完成的。这个后置处理器就是 `AutowiredAnnotationBeanPostProcessor`。

Spring 在创建 bean 的过程中，最终会调用到 `doCreateBean()` 方法，在 `doCreateBean()` 方法中会调用 `populateBean()` 方法，来为 bean 进行属性填充，完成自动装配等工作。

在 `populateBean()` 方法中一共调用了两次后置处理器，第一次是为了判断是否需要属性填充，如果不需要进行属性填充就会直接 return；如果需要进行属性填充，方法就会继续向下执行，后面会进行第二次后置处理器的调用，这时候就会调用到 `AutowiredAnnotationBeanPostProcessor` 的 `postProcessPropertyValues()`（较新版本为 `postProcessProperties()`）方法，在该方法中就会进行 `@Autowired` 注解的解析，然后实现自动装配。

```java
/**
 * 属性赋值
 **/
protected void populateBean(String beanName, RootBeanDefinition mbd, @Nullable BeanWrapper bw) {
    //…………
    if (hasInstAwareBpps) {
        if (pvs == null) {
            pvs = mbd.getPropertyValues();
        }

        PropertyValues pvsToUse;
        for (Iterator var9 = this.getBeanPostProcessorCache().instantiationAware.iterator();
             var9.hasNext(); pvs = pvsToUse) {
            InstantiationAwareBeanPostProcessor bp = (InstantiationAwareBeanPostProcessor) var9.next();
            pvsToUse = bp.postProcessProperties((PropertyValues) pvs, bw.getWrappedInstance(), beanName);
            if (pvsToUse == null) {
                if (filteredPds == null) {
                    filteredPds = this.filterPropertyDescriptorsForDependencyCheck(bw, mbd.allowCaching);
                }
                //执行后处理器，填充属性，完成自动装配
                //调用InstantiationAwareBeanPostProcessor的postProcessPropertyValues()方法
                pvsToUse = bp.postProcessPropertyValues((PropertyValues) pvs, filteredPds, bw.getWrappedInstance(), beanName);
                if (pvsToUse == null) {
                    return;
                }
            }
        }
    }
    //…………
}
```

`postProcessProperties()` 方法的源码如下，在该方法中，会先调用 `findAutowiringMetadata()` 方法解析出 bean 中带有 `@Autowired` 注解、`@Inject` 和 `@Value` 注解的属性和方法，然后调用 `metadata.inject()` 方法，进行属性填充：

```java
public PropertyValues postProcessProperties(PropertyValues pvs, Object bean, String beanName) {
    //@Autowired注解、@Inject和@Value注解的属性和方法
    InjectionMetadata metadata = this.findAutowiringMetadata(beanName, bean.getClass(), pvs);

    try {
        //属性填充
        metadata.inject(bean, beanName, pvs);
        return pvs;
    } catch (BeanCreationException var6) {
        throw var6;
    } catch (Throwable var7) {
        throw new BeanCreationException(beanName, "Injection of autowired dependencies failed", var7);
    }
}
```

> 补充：`postProcessPropertyValues` 在 Spring 5.x 中已标记为 deprecated，主流路径是 `postProcessProperties`；两者逻辑相近，源码细节以具体版本为准。

---

## 五、AOP

### 5.1 什么是 AOP？

**AOP（Aspect Oriented Programming，面向切面编程）**：简单说，就是把一些业务逻辑中相同的代码抽取到一个独立的模块中，让业务逻辑更加清爽。

具体来说，假如现在要 CRUD 写一堆业务，可是如何在业务代码前后进行打印日志和参数的校验呢？我们可以把日志记录和数据校验这类可重用的功能模块分离出来，然后在程序执行的合适的地方**动态地植入**这些代码并执行。这样就简化了代码的书写。

业务逻辑代码中没有掺杂通用逻辑的代码，业务模块更简洁，只包含核心业务代码。实现了业务逻辑和通用逻辑的代码分离，便于维护和升级，降低了业务逻辑和通用逻辑的耦合性。

AOP 可以将遍布应用各处的功能分离出来形成可重用的组件，在**编译期间、装载期间或运行期间**实现在不修改源代码的情况下给程序动态添加功能，从而实现对业务逻辑的隔离，提高代码的模块化能力。

AOP 的核心其实就是**动态代理**：如果是实现了接口的话就会使用 JDK 动态代理，否则使用 CGLIB 代理。主要应用于处理一些具有横切性质的系统级服务，如日志收集、事务管理、安全检查、缓存、对象池管理等。

### 5.2 AOP 的核心概念

| 术语 | 说明 |
| --- | --- |
| 切面（Aspect） | 类是对物体特征的抽象，切面就是对横切关注点的抽象。 |
| 连接点（Joinpoint） | 被拦截到的点。因为 Spring 只支持方法类型的连接点，所以在 Spring 中连接点指的就是被拦截到的方法；实际上连接点还可以是字段或者构造器。 |
| 切点（Pointcut） | 对连接点进行拦截的定位。 |
| 通知（Advice） | 所谓通知指的就是拦截到连接点之后要执行的代码，也可以称作增强。 |
| 目标对象（Target） | 代理的目标对象。 |
| 织入（Weaving） | 织入是将增强添加到目标类的具体连接点上的过程。 |
| 引介（Introduction） | 一种特殊的增强，可以动态地为类添加一些属性和方法。 |

织入的三种时机：

- **编译期织入**：切面在目标类编译时被织入。
- **类加载期织入**：切面在目标类加载到 JVM 时被织入。需要特殊的类加载器，它可以在目标类被引入应用之前增强该目标类的字节码。
- **运行期织入**：切面在应用运行的某个时刻被织入。一般情况下，在织入切面时，AOP 容器会为目标对象动态地创建一个代理对象。**Spring AOP 就是以这种方式织入切面。**

**Spring 采用运行期织入，而 AspectJ 采用编译期织入和类加载器织入。**

### 5.3 AOP 有哪些通知（环绕）方式？

AOP 一般有 5 种通知方式：

| 通知 | 注解 | 执行时机 |
| --- | --- | --- |
| 前置通知 | `@Before` | 目标方法执行之前 |
| 返回通知 | `@AfterReturning` | 目标方法正常返回之后 |
| 异常通知 | `@AfterThrowing` | 目标方法抛出异常之后 |
| 后置通知 | `@After` | 目标方法执行之后（无论是否异常，类似 finally） |
| 环绕通知 | `@Around` | 目标方法执行之前与之后，可控制是否放行 |

多个切面的情况下，可以通过 `@Order` 指定先后顺序，**数字越小，优先级越高**。

### 五种通知的执行顺序（一条链）

```text
调用方 ──► 代理对象
             │
             ├─ @Before              前置通知
             ├─ @Around 前半段
             │      │
             │      ▼
             │   目标方法执行 ──┬─ 正常返回 ─► @AfterReturning
             │      │           └─ 抛异常   ─► @AfterThrowing
             │      ▼
             ├─ @Around 后半段
             └─ @After               后置通知（finally 语义，无论成败都执行）

嵌套关系：
  @Before → @Around(pro) → 目标方法 → @AfterReturning/@AfterThrowing → @After
  注意：@After 在 @AfterReturning 之后执行（finally 语义）

@Around 必须调用 proceedingJoinPoint.proceed()，否则目标方法不会执行
```

图解说明：

- 把五种通知看成一条固定顺序的链：**前置 → 环绕前半 → 目标方法 → 返回/异常 → 环绕后半 → 后置**。
- `@After` 是 finally 语义，所以它总在 `@AfterReturning` / `@AfterThrowing` 之后。
- `@Around` 功能最强（可以改参数、改返回值、吞异常），但**忘记 `proceed()` 就是最常见的 bug**。

### 代理方式怎么选

```mermaid
flowchart TD
    A[需要为 Bean 生成代理] --> B{proxyTargetClass<br/>是否为 true?}
    B -->|true| C[CGLIB<br/>子类化字节码]
    B -->|false| D{目标类实现了接口?}
    D -->|是| E[JDK 动态代理<br/>基于接口]
    D -->|否| C
    C --> F{目标类是 final<br/>或方法是 final/private?}
    F -->|是| G[无法代理<br/>增强失效]
    F -->|否| H[生成子类代理对象]
    E --> I[只能调用接口上的方法]
```

图解说明：

- JDK 动态代理要求目标**实现接口**，代理对象只能按接口类型使用；CGLIB 通过字节码生成子类，没有接口也能代理。
- CGLIB 的硬限制：`final` 类无法被继承、`final`/`private` 方法无法被重写，所以增强会静默失效。
- Spring Boot 2.x 起 `spring.aop.proxy-target-class` 默认为 `true`（即默认 CGLIB），**具体行为以所用版本为准**。

### 5.4 AOP 实战：打印接口入参、出参与耗时

在 Spring Boot 项目中，利用 AOP 打印接口的入参和出参日志以及执行时间，是比较快捷的做法。

**引入依赖**：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

**自定义注解**（作为切点）：

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.METHOD})
@Documented
public @interface WebLog {
}
```

**配置 AOP 切面**：

```java
@Aspect
@Component
public class WebLogAspect {

    private final static Logger logger = LoggerFactory.getLogger(WebLogAspect.class);

    /**
     * 以自定义 @WebLog 注解为切点
     **/
    @Pointcut("@annotation(cn.fighter3.spring.aop_demo.WebLog)")
    public void webLog() {}

    /**
     * 在切点之前织入
     */
    @Before("webLog()")
    public void doBefore(JoinPoint joinPoint) throws Throwable {
        // 开始打印请求日志
        ServletRequestAttributes attributes = (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
        HttpServletRequest request = attributes.getRequest();
        // 打印请求相关参数
        logger.info("========================================== Start ==========================================");
        // 打印请求 url
        logger.info("URL            : {}", request.getRequestURL().toString());
        // 打印 Http method
        logger.info("HTTP Method    : {}", request.getMethod());
        // 打印调用 controller 的全路径以及执行方法
        logger.info("Class Method   : {}.{}", joinPoint.getSignature().getDeclaringTypeName(), joinPoint.getSignature().getName());
        // 打印请求的 IP
        logger.info("IP             : {}", request.getRemoteAddr());
        // 打印请求入参
        logger.info("Request Args   : {}", new ObjectMapper().writeValueAsString(joinPoint.getArgs()));
    }

    /**
     * 在切点之后织入
     * @throws Throwable
     */
    @After("webLog()")
    public void doAfter() throws Throwable {
        // 结束后打个分隔线，方便查看
        logger.info("=========================================== End ===========================================");
    }

    /**
     * 环绕
     */
    @Around("webLog()")
    public Object doAround(ProceedingJoinPoint proceedingJoinPoint) throws Throwable {
        //开始时间
        long startTime = System.currentTimeMillis();
        Object result = proceedingJoinPoint.proceed();
        // 打印出参
        logger.info("Response Args  : {}", new ObjectMapper().writeValueAsString(result));
        // 执行耗时
        logger.info("Time-Consuming : {} ms", System.currentTimeMillis() - startTime);
        return result;
    }

}
```

要点说明：

- `@Aspect`：标识切面
- `@Pointcut`：设置切点，这里以自定义注解为切点。定义切点有很多其它方式（`execution(...)`、`within(...)`、`args(...)`、`@annotation(...)` 等），自定义注解是比较常用的一种。
- `@Before`：在切点之前织入，打印了一些入参信息
- `@Around`：环绕切点，打印返回参数和接口执行时间

**使用**：只需要在接口上加上自定义注解：

```java
@GetMapping("/hello")
@WebLog(desc = "这是一个欢迎接口")
public String hello(String name){
    return "Hello "+name;
}
```

执行结果：可以看到日志打印了入参、出参和执行时间。

> 注意事项：
> - 上例中 `@WebLog(desc = "...")` 带属性，但注解定义里没有声明 `desc()`，需要补上 `String desc() default "";`。
> - `RequestContextHolder.getRequestAttributes()` 在非 Web 线程（如异步线程）中可能为 `null`，需要判空。
> - 每次 `new ObjectMapper()` 性能开销较大，生产中建议复用单例；敏感字段（密码、身份证）应脱敏后再打印。
> - `@Around` 中必须调用 `proceedingJoinPoint.proceed()`，否则目标方法不会执行。

### 5.5 JDK 动态代理和 CGLIB 代理

Spring 的 AOP 是通过动态代理来实现的，动态代理主要有两种方式：JDK 动态代理和 CGLIB 动态代理。这两种动态代理的使用和原理有些不同。

#### JDK 动态代理

- **Interface**：对于 JDK 动态代理，目标类需要实现一个 Interface。
- **InvocationHandler**：`InvocationHandler` 是一个接口，可以通过实现这个接口定义横切逻辑，再通过反射机制（`invoke`）调用目标类的代码，在此过程可以包装逻辑，对目标方法进行前置后置处理。
- **Proxy**：`Proxy` 利用 `InvocationHandler` 动态创建一个符合目标类实现的接口的实例，生成目标类的代理对象。

#### CGLIB 动态代理

使用 JDK 创建代理有一大限制，它**只能为接口创建代理实例**，而 CGLIB 动态代理就没有这个限制。

CGLIB 动态代理是使用字节码处理框架 **ASM**，其原理是通过字节码技术为一个类创建子类，并在子类中采用**方法拦截**的技术拦截所有父类方法的调用，顺势织入横切逻辑。

CGLIB 创建的动态代理对象性能比 JDK 创建的动态代理对象的性能高不少，但是 CGLIB 在创建代理对象时所花费的时间却比 JDK 多得多。所以对于**单例**的对象，因为无需频繁创建对象，用 CGLIB 合适；反之，使用 JDK 方式要更为合适一些。同时，由于 CGLIB 是采用动态创建子类的方法，对于 **final 方法**（以及 final 类、private 方法），无法进行代理。

> 版本提示：Spring Boot 2.x 起 `spring.aop.proxy-target-class` 默认值为 `true`，即默认使用 CGLIB；Spring AOP 的 `DefaultAopProxyFactory` 会根据目标类是否实现接口、是否 `final`/是否需要 CGLIB 等条件决定使用哪种代理，**具体行为以所用版本为准**。

#### 小场景：客服中转，解决用户问题

**JDK 动态代理实现**：

接口：

```java
public interface ISolver {
    void solve();
}
```

目标类（需要实现对应接口）：

```java
public class Solver implements ISolver {
    @Override
    public void solve() {
        System.out.println("疯狂掉头发解决问题……");
    }
}
```

动态代理工厂 `ProxyFactory`，直接用反射方式生成一个目标对象的代理对象，这里用了一个匿名内部类方式重写 `InvocationHandler` 方法：

```java
public class ProxyFactory {

    // 维护一个目标对象
    private Object target;

    public ProxyFactory(Object target) {
        this.target = target;
    }

    // 为目标对象生成代理对象
    public Object getProxyInstance() {
        return Proxy.newProxyInstance(target.getClass().getClassLoader(), target.getClass().getInterfaces(),
                new InvocationHandler() {
                    @Override
                    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
                        System.out.println("请问有什么可以帮到您？");

                        // 调用目标对象方法
                        Object returnValue = method.invoke(target, args);

                        System.out.println("问题已经解决啦！");
                        return null;
                    }
                });
    }
}
```

客户端 `Client`，生成一个代理对象实例，通过代理对象调用目标对象方法：

```java
public class Client {
    public static void main(String[] args) {
        //目标对象:程序员
        ISolver developer = new Solver();
        //代理：客服小姐姐
        ISolver csProxy = (ISolver) new ProxyFactory(developer).getProxyInstance();
        //目标方法：解决问题
        csProxy.solve();
    }
}
```

输出：

```text
请问有什么可以帮到您？
疯狂掉头发解决问题……
问题已经解决啦！
```

**CGLIB 动态代理实现**：

目标类 `Solver`，这里目标类不用再实现接口：

```java
public class Solver {

    public void solve() {
        System.out.println("疯狂掉头发解决问题……");
    }
}
```

动态代理工厂：

```java
public class ProxyFactory implements MethodInterceptor {

    //维护一个目标对象
    private Object target;

    public ProxyFactory(Object target) {
        this.target = target;
    }

    //为目标对象生成代理对象
    public Object getProxyInstance() {
        //工具类
        Enhancer en = new Enhancer();
        //设置父类
        en.setSuperclass(target.getClass());
        //设置回调函数
        en.setCallback(this);
        //创建子类对象代理
        return en.create();
    }

    @Override
    public Object intercept(Object obj, Method method, Object[] args, MethodProxy proxy) throws Throwable {
        System.out.println("请问有什么可以帮到您？");
        // 执行目标对象的方法
        Object returnValue = method.invoke(target, args);
        System.out.println("问题已经解决啦！");
        return null;
    }

}
```

客户端 `Client`：

```java
public class Client {
    public static void main(String[] args) {
        //目标对象:程序员
        Solver developer = new Solver();
        //代理：客服小姐姐
        Solver csProxy = (Solver) new ProxyFactory(developer).getProxyInstance();
        //目标方法：解决问题
        csProxy.solve();
    }
}
```

输出同上：`请问有什么可以帮到您？` → `疯狂掉头发解决问题……` → `问题已经解决啦！`

> 提示：CGLIB 依赖 `cglib` / `asm`（Spring Boot 的 `spring-boot-starter-aop` 已传递引入）。CGLIB 的 `intercept` 中如果需要调用父类方法，更推荐用 `proxy.invokeSuper(obj, args)`，性能优于 `method.invoke(target, args)`，且不会出现递归。

### 5.6 Spring AOP 和 AspectJ AOP 的区别

**Spring AOP** 属于运行时增强，主要具有如下特点：

- 基于动态代理来实现，默认如果使用接口的，用 JDK 提供的动态代理实现，如果是方法则使用 CGLIB 实现。
- Spring AOP 需要依赖 IoC 容器来管理，并且只能作用于 Spring 容器，使用纯 Java 代码实现。
- 在性能上，由于 Spring AOP 是基于动态代理来实现的，在容器启动时需要生成代理实例，在方法调用上也会增加栈的深度，使得 Spring AOP 的性能不如 AspectJ 的那么好。
- Spring AOP 致力于解决企业级开发中最普遍的 AOP（方法织入）。

**AspectJ** 是一个易用的功能强大的 AOP 框架，属于编译时增强，可以单独使用，也可以整合到其它框架中，是 AOP 编程的完全解决方案。AspectJ 需要用到单独的编译器 `ajc`。

AspectJ 属于静态织入，通过修改代码来实现，在实际运行之前就完成了织入，所以说它生成的类是没有额外运行时开销的。一般有如下几个织入的时机：

- **编译期织入（Compile-time weaving）**：如类 A 使用 AspectJ 添加了一个属性，类 B 引用了它，这个场景就需要编译期的时候就进行织入，否则没法编译类 B。
- **编译后织入（Post-compile weaving）**：也就是已经生成了 `.class` 文件，或已经打成 jar 包了，这种情况我们需要增强处理的话，就要用到编译后织入。
- **类加载期织入（Load-time weaving）**：指的是在加载类的时候进行织入，要实现这个时期的织入，有几种常见的方法（如 `-javaagent` + `spring-instrument`）。

整体对比：

| 维度 | Spring AOP | AspectJ |
| --- | --- | --- |
| 织入时机 | 运行期（动态代理） | 编译期 / 编译后 / 类加载期 |
| 是否需要容器 | 需要 Spring IoC 容器 | 可独立使用 |
| 连接点支持 | 仅方法执行 | 方法、字段、构造器、静态初始化等 |
| 性能 | 调用时有额外代理开销 | 运行时零额外开销 |
| 易用性 | 纯 Java，注解即可 | 需要 `ajc` 编译器或 LTW 配置 |
| 适用范围 | 只能增强 Spring 容器管理的 Bean | 任何对象，包括非容器对象 |

---

## 六、事务

Spring 事务的本质其实就是**数据库对事务的支持**，没有数据库的事务支持，Spring 是无法提供事务功能的。Spring 只提供统一事务管理接口，具体实现都是由各数据库自己实现，数据库事务的提交和回滚是通过数据库自己的事务机制实现。

### 6.1 Spring 事务的种类

Spring 支持**编程式事务管理**和**声明式事务管理**两种方式：

- **编程式事务**：使用 `TransactionTemplate`，需要显式执行事务。
- **声明式事务**：建立在 AOP 之上的。其本质是通过 AOP 功能，对方法前后进行拦截，将事务处理的功能编织到拦截的方法中，也就是在目标方法开始之前启动一个事务，在执行完目标方法之后根据执行情况提交或者回滚事务。

声明式事务的优点是不需要在业务逻辑代码中掺杂事务管理的代码，只需在配置文件中做相关的事务规则声明或通过 `@Transactional` 注解的方式，便可以将事务规则应用到业务逻辑中，减少业务代码的污染。唯一不足的地方是，**最细粒度只能作用到方法级别**，无法做到像编程式事务那样可以作用到代码块级别。

### 6.2 Spring 的事务隔离级别

Spring 的接口 `TransactionDefinition` 中定义了表示隔离级别的常量，当然其实主要还是对应数据库的事务隔离级别：

| 常量 | 说明 |
| --- | --- |
| `ISOLATION_DEFAULT` | 使用后端数据库默认的隔离级别，MySQL 默认可重复读，Oracle 默认读已提交。 |
| `ISOLATION_READ_UNCOMMITTED` | 读未提交 |
| `ISOLATION_READ_COMMITTED` | 读已提交 |
| `ISOLATION_REPEATABLE_READ` | 可重复读 |
| `ISOLATION_SERIALIZABLE` | 串行化 |

> 补充：MySQL InnoDB 默认隔离级别是 `REPEATABLE READ`（可重复读）；Oracle 默认是 `READ COMMITTED`（读已提交）。不同数据库/存储引擎默认值不同，**以具体数据库与版本为准**。

### 6.3 Spring 的事务传播机制

Spring 事务的传播机制说的是，当多个事务同时存在的时候——一般指的是多个事务方法相互调用时，Spring 如何处理这些事务的行为。

**事务传播机制是使用简单的 `ThreadLocal` 实现的，所以如果调用的方法是在新线程调用的，事务传播实际上是会失效的。**

7 种事务传播机制：

| 传播行为 | 说明 |
| --- | --- |
| `PROPAGATION_REQUIRED`（默认） | 如果当前存在事务，则加入该事务；否则新建一个事务。 |
| `PROPAGATION_SUPPORTS` | 如果当前存在事务，则加入该事务；如果当前没有事务，则以非事务的方式继续运行。 |
| `PROPAGATION_MANDATORY` | 如果当前存在事务，则加入该事务；如果当前没有事务，则抛出异常。 |
| `PROPAGATION_REQUIRES_NEW` | 新建事务，如果当前存在事务，则把当前事务挂起。 |
| `PROPAGATION_NOT_SUPPORTED` | 以非事务方式运行，如果当前存在事务，则把当前事务挂起。 |
| `PROPAGATION_NEVER` | 以非事务方式运行，如果当前存在事务，则抛出异常。 |
| `PROPAGATION_NESTED` | 如果当前存在事务，则在嵌套事务内执行；否则与 REQUIRED 类似。 |

Spring 默认的事务传播行为是 `PROPAGATION_REQUIRED`，它适合绝大多数情况。如果多个 `ServiceX#methodX()` 都工作在事务环境下（均被 Spring 事务增强），且程序中存在调用链 `Service1#method1() -> Service2#method2() -> Service3#method3()`，那么这 3 个服务类的三个方法通过 Spring 的事务传播机制都工作在同一个事务中。

### 6.4 声明式事务实现原理

就是通过 **AOP / 动态代理**。

**在 Bean 初始化阶段创建代理对象**：Spring 容器在初始化每个单例 bean 的时候，会遍历容器中的所有 `BeanPostProcessor` 实现类，并执行其 `postProcessAfterInitialization` 方法；在执行 `AbstractAutoProxyCreator` 类的 `postProcessAfterInitialization` 方法时，会遍历容器中所有的切面，查找与当前实例化 bean 匹配的切面，这里会获取事务属性切面，查找 `@Transactional` 注解及其属性值，然后根据得到的切面创建一个代理对象，默认是使用 JDK 动态代理创建代理，如果目标类是接口则使用 JDK 动态代理，否则使用 CGLIB。

**在执行目标方法时进行事务增强操作**：当通过代理对象调用 Bean 方法的时候，会触发对应的 AOP 增强拦截器。声明式事务是一种**环绕增强**，对应接口为 `MethodInterceptor`，事务增强对该接口的实现为 `TransactionInterceptor`。事务拦截器 `TransactionInterceptor` 在 `invoke` 方法中，通过调用父类 `TransactionAspectSupport` 的 `invokeWithinTransaction` 方法进行事务处理，包括开启事务、事务提交、异常回滚。

### 声明式事务的两段式实现

```mermaid
sequenceDiagram
    participant C as 容器 refresh
    participant BPP as AbstractAutoProxyCreator
    participant B as 目标 Bean
    participant U as 调用方
    participant TI as TransactionInterceptor
    participant DB as 数据库
    Note over C,BPP: 阶段一：Bean 初始化后生成代理
    C->>B: 实例化 + 注入 + 初始化
    C->>BPP: postProcessAfterInitialization
    BPP->>BPP: 遍历切面，匹配 @Transactional 属性
    BPP-->>C: 返回代理对象（JDK / CGLIB）替换原 Bean
    Note over U,DB: 阶段二：方法调用时做事务增强
    U->>TI: 通过代理调用方法
    TI->>TI: computeTransactionAttribute（只认 public）
    TI->>DB: 开启事务（获取连接，setAutoCommit(false)）
    TI->>B: 反射调用目标方法
    alt 正常返回
        TI->>DB: commit
    else 抛出异常
        TI->>DB: rollback（默认只回滚 RuntimeException / Error）
    end
```

图解说明：

- 事务不是「注解自己生效」，而是**初始化后生成代理 + 调用时环绕增强**两段配合的结果。
- `computeTransactionAttribute` 默认只认 public 方法，这解释了「非 public 方法事务失效」。
- 默认回滚规则是 `RuntimeException` 与 `Error`；受检异常要回滚必须写 `rollbackFor`。

### 传播行为的本质（同一事务 vs 新事务）

```text
REQUIRED（默认）          外层有事务 → 加入同一个；没有 → 新建
  outer() ──► inner()      两个方法共用一个事务，一起提交一起回滚

REQUIRES_NEW              挂起外层事务，新建一个
  outer() ──► inner()
    外层事务挂起 ──► inner 独立事务提交/回滚 ──► 外层恢复
  典型用途：记录操作日志，即使主流程回滚日志也要留下

NESTED                    嵌套事务（依赖数据库 savepoint）
  outer() ──► inner()      inner 回滚只回到 savepoint，外层可选择继续

SUPPORTS / NOT_SUPPORTED / MANDATORY / NEVER
  共同点：它们都「不保证新建事务」，所以 @Transactional 看起来像没生效
```

图解说明：

- 判断一个传播行为，只需问：**它会不会自己开新事务？** 只有 REQUIRED、REQUIRES_NEW、NESTED 会。
- `REQUIRES_NEW` 会挂起外层事务，所以它需要**两条数据库连接**——连接池太小时容易出现「拿不到连接」的死锁。
- 事务上下文存在 `ThreadLocal` 里，**跨线程（`@Async`、线程池）调用时传播行为会直接失效**。

### 6.5 声明式事务在哪些情况下会失效？

**1、`@Transactional` 应用在非 public 修饰的方法上**

如果 `@Transactional` 注解应用在非 public 修饰的方法上，`@Transactional` 将会失效。是因为在 Spring AOP 代理时，`TransactionInterceptor`（事务拦截器）在目标方法执行前后进行拦截，`DynamicAdvisedInterceptor`（`CglibAopProxy` 的内部类）的 `intercept` 方法或 `JdkDynamicAopProxy` 的 `invoke` 方法会间接调用 `AbstractFallbackTransactionAttributeSource` 的 `computeTransactionAttribute` 方法，获取 `@Transactional` 注解的事务配置信息：

```java
protected TransactionAttribute computeTransactionAttribute(Method method, Class<?> targetClass) {
    // Don't allow no-public methods as required.
    if (allowPublicMethodsOnly() && !Modifier.isPublic(method.getModifiers())) {
        return null;
    }
    // ……
}
```

此方法会检查目标方法的修饰符是否为 public，不是 public 则不会获取 `@Transactional` 的属性配置信息。

> 补充：Spring 6.0 起，`AbstractFallbackTransactionAttributeSource#computeTransactionAttribute` 的默认行为已改为支持 protected/private 方法（基于类代理），**具体行为以所用版本为准**。

**2、`@Transactional` 注解属性 propagation 设置错误**

- `TransactionDefinition.PROPAGATION_SUPPORTS`：如果当前存在事务，则加入该事务；如果当前没有事务，则以非事务的方式继续运行。
- `TransactionDefinition.PROPAGATION_NOT_SUPPORTED`：以非事务方式运行，如果当前存在事务，则把当前事务挂起。
- `TransactionDefinition.PROPAGATION_NEVER`：以非事务方式运行，如果当前存在事务，则抛出异常。

这三种传播行为本身就不保证事务，自然表现为"事务不生效"。

**3、`@Transactional` 注解属性 rollbackFor 设置错误**

`rollbackFor` 可以指定能够触发事务回滚的异常类型。**Spring 默认抛出了未检查 unchecked 异常（继承自 `RuntimeException` 的异常）或者 `Error` 才回滚事务**，其他异常（受检异常）不会触发回滚事务。

```java
// 希望自定义的异常可以进行回滚
@Transactional(propagation = Propagation.REQUIRED, rollbackFor = MyException.class)
```

若在目标方法中抛出的异常是 `rollbackFor` 指定的异常的子类，事务同样会回滚。

**4、同一个类中方法调用，导致 `@Transactional` 失效**

开发中避免不了会对同一个类里面的方法调用。比如有一个类 Test，它的一个方法 A，A 再调用本类的方法 B（不论方法 B 是用 public 还是 private 修饰），但方法 A 没有声明注解事务，而 B 方法有。则外部调用方法 A 之后，方法 B 的事务是不会起作用的。这也是经常犯错误的一个地方。

为啥会出现这种情况？其实这还是由于使用 Spring AOP 代理造成的，因为只有当事务方法被**当前类以外的代码调用**时，才会由 Spring 生成的代理对象来管理。

```java
//@Transactional
@GetMapping("/test")
private Integer A() throws Exception {

    CityInfoDict cityInfoDict = new CityInfoDict();
    cityInfoDict.setCityName("2");

    /**
     * B 插入字段为 3的数据
     */
    this.insertB();

    /**
     * A 插入字段为 2的数据
     */
    int insert = cityInfoDictMapper.insert(cityInfoDict);

    return insert;
}

@Transactional()
public Integer insertB() throws Exception {

    CityInfoDict cityInfoDict = new CityInfoDict();
    cityInfoDict.setCityName("3");
    cityInfoDict.setParentCityId(3);

    return cityInfoDictMapper.insert(cityInfoDict);
}
```

**这种情况是最常见的一种 `@Transactional` 注解失效场景。** 另一种变体是：

```java
@Transactional
private Integer A() throws Exception {

    int insert = 0;
    try {
        CityInfoDict cityInfoDict = new CityInfoDict();
        cityInfoDict.setCityName("2");
        cityInfoDict.setParentCityId(2);

        /**
         * A 插入字段为 2的数据
         */
        insert = cityInfoDictMapper.insert(cityInfoDict);

        /**
         * B 插入字段为 3的数据
         */
        b.insertB();

    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

如果 B 方法内部抛了异常，而 A 方法此时 try catch 了 B 方法的异常，那这个事务就不能正常回滚了，会抛出异常：

```text
org.springframework.transaction.UnexpectedRollbackException: Transaction rolled back because it has been marked as rollback-only
```

> 解决方案：把被调用的事务方法拆到另一个 Bean 中，通过注入调用；或注入自身代理（`@Lazy` 自注入 / `AopContext.currentProxy()`，需开启 `exposeProxy`）；或改用 `TransactionTemplate` 编程式事务。

**其它常见失效原因（补充）**：

- 类没有被 Spring 容器管理（没加 `@Service`/`@Component` 等）。
- 异常被吞掉（`try-catch` 后不重抛），事务不会感知到异常。
- 数据库引擎不支持事务（如 MySQL 的 MyISAM）。
- 多数据源场景下 `@Transactional` 未指定正确的事务管理器。
- 在异步线程（`@Async`、线程池）中调用事务方法，`ThreadLocal` 中的事务上下文丢失。

### 事务失效排查决策树

```mermaid
flowchart TD
    A["@Transactional 不生效"] --> B{类被容器管理了吗?}
    B -->|没有 @Service/@Component| B1[加注解 / 检查扫描范围]
    B -->|是| C{代理拦到这个方法了吗?}
    C -->|同类内部 this 调用| C1[拆到另一个 Bean<br/>或注入自身代理 / AopContext]
    C -->|方法非 public| C2[改 public<br/>或确认版本行为]
    C -->|是| D{传播行为保证事务吗?}
    D -->|SUPPORTS/NOT_SUPPORTED/NEVER<br/>且外层无事务| D1[改成 REQUIRED / REQUIRES_NEW]
    D -->|是| E{异常会触发回滚吗?}
    E -->|受检异常未配 rollbackFor| E1[加 rollbackFor]
    E -->|异常被 try-catch 吞掉| E2[重抛或手动 setRollbackOnly]
    E -->|是| F{运行环境支持事务吗?}
    F -->|MyISAM 等不支持事务的引擎| F1[换 InnoDB]
    F -->|多数据源用错事务管理器| F2[指定 transactionManager]
    F -->|跨线程调用| F3[ThreadLocal 上下文丢失]
    F -->|是| G[事务正常生效]
```

图解说明：

- 排查顺序固定为「**容器 → 代理 → 传播 → 异常 → 环境**」，从外往里逐层排除，不要跳步。
- 前三步（容器、代理、传播）占实际故障的绝大多数，其中**同类自调用**排名第一。
- 最后两步属于「代码看着都对但就是不生效」，需要看数据库引擎、数据源配置和线程模型。

---

## 七、Spring MVC

### 7.1 Spring MVC 的核心组件

| 组件 | 说明 |
| --- | --- |
| **DispatcherServlet** | 前置控制器，是整个流程控制的核心，控制其他组件的执行，进行统一调度，降低组件之间的耦合性，相当于总指挥。 |
| **Handler** | 处理器，完成具体的业务逻辑，相当于 Servlet 或 Action。 |
| **HandlerMapping** | DispatcherServlet 接收到请求之后，通过 HandlerMapping 将不同的请求映射到不同的 Handler。 |
| **HandlerInterceptor** | 处理器拦截器，是一个接口，如果需要完成一些拦截处理，可以实现该接口。 |
| **HandlerExecutionChain** | 处理器执行链，包括两部分内容：Handler 和 HandlerInterceptor（系统会有一个默认的 HandlerInterceptor，如果需要额外设置拦截，可以添加拦截器）。 |
| **HandlerAdapter** | 处理器适配器。Handler 执行业务方法之前，需要进行一系列的操作，包括表单数据的验证、数据类型的转换、将表单数据封装到 JavaBean 等，这些操作都是由 HandlerAdapter 来完成，开发者只需将注意力集中到业务逻辑的处理上。DispatcherServlet 通过 HandlerAdapter 执行不同的 Handler。 |
| **ModelAndView** | 装载了模型数据和视图信息，作为 Handler 的处理结果，返回给 DispatcherServlet。 |
| **ViewResolver** | 视图解析器，DispatcherServlet 通过它将逻辑视图解析为物理视图，最终将渲染结果响应给客户端。 |

### 7.2 Spring MVC 的工作流程

1. 客户端向服务端发送一次请求，这个请求会先到前端控制器 `DispatcherServlet`（也叫中央控制器）。
2. `DispatcherServlet` 接收到请求后会调用 `HandlerMapping` 处理器映射器，由此得知该请求该由哪个 Controller 来处理（并未调用 Controller，只是得知）。
3. `DispatcherServlet` 调用 `HandlerAdapter` 处理器适配器，告诉处理器适配器应该要去执行哪个 Controller。
4. `HandlerAdapter` 处理器适配器去执行 Controller 并得到 `ModelAndView`（数据和视图），并层层返回给 `DispatcherServlet`。
5. `DispatcherServlet` 将 `ModelAndView` 交给 `ViewResolver` 视图解析器解析，然后返回真正的视图。
6. `DispatcherServlet` 将模型数据填充到视图中。
7. `DispatcherServlet` 将结果响应给客户端。

Spring MVC 虽然整体流程复杂，但是实际开发中很简单，大部分的组件不需要开发人员创建和管理，只需要通过配置文件的方式完成配置即可，真正需要开发人员进行处理的只有 **Handler（Controller）、View、Model**。

### Spring MVC 请求处理时序图

```mermaid
sequenceDiagram
    participant C as 客户端
    participant D as DispatcherServlet
    participant HM as HandlerMapping
    participant HA as HandlerAdapter
    participant H as Handler(Controller)
    participant VR as ViewResolver
    C->>D: HTTP 请求
    D->>HM: 查找 Handler
    HM-->>D: 返回 HandlerExecutionChain<br/>（Handler + 拦截器）
    D->>HA: 按 Handler 类型选适配器
    HA->>HA: 参数绑定 / 类型转换 / 校验
    HA->>H: 反射调用 Controller 方法
    H-->>HA: 返回 ModelAndView（或 @ResponseBody 数据）
    alt 返回视图
        HA-->>D: ModelAndView
        D->>VR: 解析逻辑视图名
        VR-->>D: 物理视图对象
        D->>D: 渲染视图，填充模型数据
        D-->>C: HTML 响应
    else 返回 JSON（@ResponseBody）
        HA->>HA: HandlerMethodReturnValueHandler<br/>→ HttpMessageConverter 写流
        D-->>C: JSON 响应（ModelAndView 为 null）
    end
```

图解说明：

- `DispatcherServlet` 是**总指挥**，它自己不干活，只负责按顺序调度 HandlerMapping、HandlerAdapter、ViewResolver。
- `HandlerAdapter` 是适配器模式的关键：不同写法的 Controller（注解、`HttpRequestHandler`、老式实现）都能被统一调用。
- 前后端分离后走的是下半分支：`@ResponseBody` 让 `ModelAndView` 为 `null`，数据直接由 `HttpMessageConverter` 写入响应流，视图解析被完全跳过。

### MVC 组件职责速记

```text
DispatcherServlet   总指挥：接收请求、调度组件、返回响应
HandlerMapping      「这个 URL 归谁管」—— URL → Handler
HandlerAdapter      「怎么调用它」—— 屏蔽 Handler 的形态差异
Handler             真正的业务逻辑（Controller 方法）
HandlerInterceptor  横切拦截：登录校验、日志、耗时统计
ModelAndView        结果载体：模型数据 + 逻辑视图名
ViewResolver        「逻辑视图名 → 物理视图」—— JSP / Thymeleaf / FreeMarker
HttpMessageConverter  返回值序列化：对象 ⇄ JSON / XML / 字节流
```

图解说明：

- 面试常问的「Spring MVC 有哪些核心组件」，本质就是这张表里前七行。
- 需要开发者自己写的只有 **Handler（Controller）**，其余组件由框架提供并自动装配。
- 拦截器（`HandlerInterceptor`）与 AOP 切面的区别：拦截器拦的是**请求链路**（含 preHandle/postHandle），切面拦的是**方法调用**。

当然现在大部分的开发都是前后端分离、Restful 风格接口，后端只需要返回 JSON 数据就行了。

### 7.3 Spring MVC Restful 风格接口的流程

Restful 接口的响应格式是 json，这就用到了一个常用注解 **`@ResponseBody`**：

```java
@GetMapping("/user")
@ResponseBody
public User user(){
    return new User(1,"张三");
}
```

加入了这个注解后，整体流程上和使用 `ModelAndView` 大体上相同，但是细节上有一些不同：

1. 客户端向服务端发送一次请求，这个请求会先到前端控制器 `DispatcherServlet`。
2. `DispatcherServlet` 接收到请求后会调用 `HandlerMapping` 处理器映射器，由此得知该请求该由哪个 Controller 来处理。
3. `DispatcherServlet` 调用 `HandlerAdapter` 处理器适配器，告诉处理器适配器应该要去执行哪个 Controller。
4. Controller 被封装成了 `ServletInvocableHandlerMethod`，`HandlerAdapter` 处理器适配器去执行 `invokeAndHandle` 方法，完成对 Controller 的请求处理。
5. `HandlerAdapter` 执行完对 Controller 的请求，会调用 `HandlerMethodReturnValueHandler` 去处理返回值，主要过程：
   - 5.1 调用 `RequestResponseBodyMethodProcessor`，创建 `ServletServerHttpResponse`（Spring 对原生 `ServerHttpResponse` 的封装）实例。
   - 5.2 使用 `HttpMessageConverter` 的 `write` 方法，将返回值写入 `ServletServerHttpResponse` 的 `OutputStream` 输出流中。
   - 5.3 在写入的过程中，会使用 `JsonGenerator`（默认使用 Jackson 框架）对返回值进行 JSON 序列化。
6. 执行完请求后，返回的 `ModelAndView` 为 `null`，`ServletServerHttpResponse` 里也已经写入了响应，所以不用关心 View 的处理。

> 补充：返回值的 JSON 序列化由 `MappingJackson2HttpMessageConverter` 完成；中文乱码可通过 `produces = "application/json;charset=UTF-8"` 或配置 `HttpMessageConverter` 解决。

---

## 八、Spring Boot

### 8.1 介绍一下 Spring Boot，有哪些优点？

Spring Boot 基于 Spring 开发。Spring Boot 本身并不提供 Spring 框架的核心特性以及扩展功能，只是用于快速、敏捷地开发新一代基于 Spring 框架的应用程序。它并不是用来替代 Spring 的解决方案，而是和 Spring 框架紧密结合用于提升 Spring 开发者体验的工具。

Spring Boot 以**约定大于配置**为核心思想开展工作，相比 Spring 具有如下优势：

- Spring Boot 可以快速创建独立的 Spring 应用程序。
- Spring Boot 内嵌了如 Tomcat、Jetty 和 Undertow 这样的容器，也就是说可以直接跑起来，用不着再做部署工作了。
- Spring Boot 无需再像 Spring 一样使用一堆繁琐的 xml 文件配置。
- Spring Boot 可以**自动配置（核心）** Spring。Spring Boot 将原有的 XML 配置改为 Java 配置，将 bean 注入改为使用注解注入的方式（`@Autowired`），并将多个 xml、properties 配置浓缩在一个 `application.yml` 配置文件中。
- Spring Boot 提供了一些现有的功能，如量度工具（Actuator）、表单数据验证以及一些外部配置这样的一些第三方功能。
- Spring Boot 可以快速整合常用依赖（开发库，例如 `spring-webmvc`、`jackson-json`、`validation-api` 和 tomcat 等），提供的 POM 可以简化 Maven 的配置。当我们引入核心依赖时，Spring Boot 会自动引入其他依赖。

### 8.2 Spring Boot 自动配置原理

Spring Boot 开启自动配置的注解是 `@EnableAutoConfiguration`，启动类上的注解 `@SpringBootApplication` 是一个复合注解，包含了 `@EnableAutoConfiguration`：

```java
@AutoConfigurationPackage //将main同级的包下的所有组件注册到容器中
@Import({AutoConfigurationImportSelector.class}) //加载自动装配类 xxxAutoconfiguration
public @interface EnableAutoConfiguration {
    String ENABLED_OVERRIDE_PROPERTY = "spring.boot.enableautoconfiguration";

    Class<?>[] exclude() default {};

    String[] excludeName() default {};
}
```

`@EnableAutoConfiguration` 只是一个简单的注解，自动装配核心功能的实现实际是通过 `AutoConfigurationImportSelector` 类。`AutoConfigurationImportSelector` 实现了 `ImportSelector` 接口，这个接口的作用就是收集需要导入的配置类，配合 `@Import()` 就可以将相应的类导入到 Spring 容器中。

获取注入类的方法是 `selectImports()`，它实际调用的是 `getAutoConfigurationEntry`，这个方法是获取自动装配类的关键，主要流程可以分为这么几步：

1. 获取注解的属性，用于后面的排除；
2. **获取所有需要自动装配的配置类的路径**：这一步是最关键的，从 `META-INF/spring.factories` 获取自动配置类的路径；
3. 去掉重复的配置类和需要排除的重复类，把需要自动加载的配置类的路径存储起来。

```java
protected AutoConfigurationImportSelector.AutoConfigurationEntry getAutoConfigurationEntry(AnnotationMetadata annotationMetadata) {
    if (!this.isEnabled(annotationMetadata)) {
        return EMPTY_ENTRY;
    } else {
        //1.获取到注解的属性
        AnnotationAttributes attributes = this.getAttributes(annotationMetadata);

        //2.获取需要自动装配的所有配置类，读取META-INF/spring.factories，获取自动配置类路径
        List<String> configurations = this.getCandidateConfigurations(annotationMetadata, attributes);

        //3.1.移除重复的配置
        configurations = this.removeDuplicates(configurations);

        //3.2.处理需要排除的配置
        Set<String> exclusions = this.getExclusions(annotationMetadata, attributes);
        this.checkExcludedClasses(configurations, exclusions);
        configurations.removeAll(exclusions);

        configurations = this.getConfigurationClassFilter().filter(configurations);

        this.fireAutoConfigurationImportEvents(configurations, exclusions);

        return new AutoConfigurationImportSelector.AutoConfigurationEntry(configurations, exclusions);
    }
}
```

> 重要版本提示：Spring Boot 2.7 起引入 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件作为自动配置类的推荐注册方式，`spring.factories` 中的 `EnableAutoConfiguration` 键在 **Spring Boot 3.x 中已不再被读取**。升级时需要把自定义 Starter 的注册方式迁移过去，**以具体版本为准**。
>
> 此外，自动配置类通常带有一系列 `@Conditional` 条件注解（`@ConditionalOnClass`、`@ConditionalOnMissingBean`、`@ConditionalOnProperty` 等），只有条件满足才会生效——这也是"约定大于配置"能落地的关键。

### 自动配置全链路

```mermaid
flowchart TD
    A["@SpringBootApplication"] --> B["@EnableAutoConfiguration"]
    B --> C["@Import(AutoConfigurationImportSelector)"]
    C --> D["selectImports → getAutoConfigurationEntry"]
    D --> E[读取自动配置类清单<br/>META-INF/spring.factories<br/>或 AutoConfiguration.imports]
    E --> F[removeDuplicates 去重]
    F --> G[getExclusions 排除<br/>exclude / excludeName / 配置项]
    G --> H[ConfigurationClassFilter 过滤<br/>OnClass / OnBean / OnProperty]
    H --> I[条件满足的配置类<br/>注册为 BeanDefinition]
    I --> J["@Bean 方法产出 Bean"]
    J --> K[用户自定义 Bean 优先生效<br/>@ConditionalOnMissingBean]
```

图解说明：

- 整条链的核心是 `AutoConfigurationImportSelector`：它把「清单文件里的候选配置类」过滤成「真正生效的配置类」。
- 过滤是双向的：先按用户显式排除（`exclude`）去掉，再按 `@ConditionalOnXxx` 判断条件是否满足。
- `@ConditionalOnMissingBean` 是「约定大于配置」的落地点：**用户自己定义了同类型 Bean，自动配置就退让**。

### 自动配置 vs 手动配置

```text
手动配置（Spring 传统）              自动配置（Spring Boot）
─────────────────────────────      ─────────────────────────────
写 XML 或 @Configuration            清单文件登记候选配置类
逐个声明 DataSource / MVC 等        条件满足才生效，缺什么配什么
新环境要改一堆配置                   换个 starter 依赖即可
容易漏配、容易冲突                   @ConditionalOnMissingBean 退让

一句话：自动配置 = 预置图纸 + 条件判断 + 用户优先
```

图解说明：

- 自动配置没有魔法，它只是「把别人帮你写好的 `@Configuration` 类按条件装进容器」。
- 所以排查自动配置不生效时，看启动日志里的条件评估报告（或 `--debug`）最快。
- 常见原因：类路径上缺依赖（`@ConditionalOnClass` 不满足）、属性没配（`@ConditionalOnProperty`）、或用户已自定义同类型 Bean。

### 8.3 如何自定义一个 Spring Boot Starter？

知道了自动配置原理，创建一个自定义 Spring Boot Starter 也很简单。

**1、创建一个项目**，命名为 `demo-spring-boot-starter`，引入 Spring Boot 相关依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

**2、编写配置文件**，这里定义了属性配置的前缀：

```java
@ConfigurationProperties(prefix = "hello")
public class HelloProperties {

    private String name;

    //省略getter、setter
}
```

**3、自动装配**，创建自动配置类 `HelloPropertiesConfigure`：

```java
@Configuration
@EnableConfigurationProperties(HelloProperties.class)
public class HelloPropertiesConfigure {
}
```

**4、配置自动类**，在 `/resources/META-INF/spring.factories` 文件中添加自动配置类路径：

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  cn.fighter3.demo.starter.configure.HelloPropertiesConfigure
```

**5、测试**：至此，随手写的一个自定义 Spring Boot Starter 就完成了，虽然比较简单，但是完成了主要的自动装配的能力。

创建一个工程，引入自定义 starter 依赖：

```xml
<dependency>
    <groupId>cn.fighter3</groupId>
    <artifactId>demo-spring-boot-starter</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```

在配置文件里添加配置：

```properties
hello.name=张三
```

测试类：

```java
@RunWith(SpringRunner.class)
@SpringBootTest
public class HelloTest {
    @Autowired
    HelloProperties helloProperties;

    @Test
    public void hello(){
        System.out.println("你好，"+helloProperties.getName());
    }
}
```

运行结果：`你好，张三`。

> 提示：上面的测试写法属于 Spring Boot 2.x 风格；Spring Boot 3.x 中 `org.springframework.boot.test.context.SpringBootTest` 已内置 JUnit 5 支持，不再需要 `@RunWith(SpringRunner.class)`。

### 8.4 Spring Boot 启动原理

`SpringApplication` 这个类主要做了以下四件事情：

1. 推断应用的类型是普通的项目还是 Web 项目；
2. 查找并加载所有可用初始化器（`ApplicationContextInitializer`），设置到 `initializers` 属性中；
3. 找出所有的应用程序监听器（`ApplicationListener`），设置到 `listeners` 属性中；
4. 推断并设置 main 方法的定义类，找到运行的主类。

`SpringBootApplication.run()` 的大致流程（简化描述）：

```text
new SpringApplication(主类)
   ├─ 推断应用类型（NONE / SERVLET / REACTIVE）
   ├─ 加载 META-INF/spring.factories 中的 ApplicationContextInitializer
   ├─ 加载 META-INF/spring.factories 中的 ApplicationListener
   └─ 推断主类（main 方法所在类）
run()
   ├─ 创建并启动 StopWatch 计时
   ├─ 准备环境 ConfigurableEnvironment（加载 application.yml / 命令行参数 / 系统属性）
   ├─ 打印 Banner
   ├─ 创建 ApplicationContext（按应用类型选择）
   ├─ prepareContext：执行 initializer、注册主类 BeanDefinition、触发 ApplicationPreparedEvent
   ├─ refreshContext：调用 AbstractApplicationContext#refresh —— 这里真正完成 IoC 容器启动、自动装配
   ├─ afterRefresh：回调 ApplicationRunner / CommandLineRunner
   └─ 发布 ApplicationReadyEvent
```

---

## 九、Spring Cloud

### 9.1 对 Spring Cloud 了解多少？

**Spring Cloud 是 Spring 官方推出的微服务治理框架。**

**什么是微服务？** 2014 年 Martin Fowler 提出的一种新的架构形式。微服务架构是一种架构模式，提倡将单一应用程序划分成一组小的服务，服务之间相互协调、互相配合，为用户提供最终价值。每个服务运行在其独立的进程中，服务与服务之间采用轻量级的通信机制（如 HTTP 或 Dubbo）互相协作，每个服务都围绕着具体的业务进行构建，并且能够被独立地部署到生产环境中。另外，应尽量避免统一的、集中式的服务管理机制，对具体的一个服务而言，应根据业务上下文选择合适的语言、工具（如 Maven）对其进行构建。

微服务化的核心就是将传统的一站式应用，根据业务拆分成一个一个的服务，彻底地去耦合。每一个微服务提供单个业务功能的服务，一个服务做一件事情。从技术角度看就是一种小而独立的处理过程，类似进程的概念，能够自行单独启动或销毁，拥有自己独立的数据库。

### 9.2 微服务架构主要要解决哪些问题？

- 服务很多，客户端怎么访问，如何提供对外网关？
- 这么多服务，服务之间如何通信？HTTP 还是 RPC？
- 这么多服务，如何治理？服务的注册和发现。
- 服务挂了怎么办？熔断机制。

### 9.3 有哪些主流微服务框架？

- Spring Cloud Netflix
- Spring Cloud Alibaba
- SpringBoot + Dubbo + ZooKeeper

### 9.4 Spring Cloud 有哪些核心组件？

以 Spring Cloud Netflix 体系为例的常见组件（不同版本/体系下组件名与状态可能变化，**以具体版本为准**）：

| 能力 | 组件 | 说明 |
| --- | --- | --- |
| 服务注册与发现 | Eureka | 服务注册中心（Netflix 体系；Spring Cloud 2022.x 起 Netflix 组件进入维护模式，新项目多用 Nacos / Consul） |
| 客户端负载均衡 | Ribbon | 在客户端按策略选择实例（常见替代：Spring Cloud LoadBalancer） |
| 声明式 HTTP 客户端 | Feign / OpenFeign | 以接口 + 注解方式调用远程服务 |
| 熔断降级 | Hystrix | 线程隔离 + 熔断降级（已进入维护模式，常见替代：Resilience4j、Sentinel） |
| 网关 | Zuul / Spring Cloud Gateway | 统一入口、路由转发、鉴权、限流 |
| 分布式配置 | Spring Cloud Config | 集中式配置管理（常见替代：Nacos） |
| 链路追踪 | Spring Cloud Sleuth / Micrometer Tracing | 分布式追踪，生成 TraceId/SpanId |

### 微服务调用链路图（各组件在哪一环）

```mermaid
flowchart LR
    C[客户端<br/>App / Web] --> GW[网关<br/>Zuul / Spring Cloud Gateway<br/>路由 / 鉴权 / 限流]
    GW -->|按服务名路由| LB[客户端负载均衡<br/>Ribbon / LoadBalancer]
    LB --> S1[服务 A]
    S1 -->|Feign / OpenFeign<br/>声明式 HTTP 调用| S2[服务 B]
    S2 --> S3[服务 C]
    S1 -.注册/发现.-> REG[注册中心<br/>Eureka / Nacos / Consul]
    S2 -.注册/发现.-> REG
    S1 -.配置.-> CFG[配置中心<br/>Spring Cloud Config / Nacos]
    S1 -.熔断降级.-> CB[Hystrix / Resilience4j / Sentinel]
    S1 -.链路.-> TR[链路追踪<br/>Sleuth / Micrometer Tracing]
    S2 -.链路.-> TR
```

图解说明：

- 一次调用要穿过 **网关 → 负载均衡 → 服务间调用** 三道关卡，每一道都对应一类组件。
- 注册中心是「服务电话簿」：服务启动时注册、调用时按服务名查实例列表，负载均衡在此基础上选一个实例。
- 熔断降级不是可选装饰——分布式下一旦某个下游卡死，**不熔断会把整个调用链拖垮**（雪崩）。

### 四个核心问题与对应组件

```text
问题                        解决思路                      常见组件
──────────────────────────────────────────────────────────────────────
客户端怎么访问这么多服务？    统一入口 + 路由转发            网关（Zuul / Gateway）
服务之间怎么通信？            声明式 HTTP / RPC              Feign / OpenFeign / Dubbo
服务怎么找到彼此？            注册中心 + 心跳                Eureka / Nacos / Consul
某个服务挂了怎么办？          隔离 + 熔断 + 降级              Hystrix / Resilience4j / Sentinel
配置散落各处怎么管？          集中式配置 + 动态刷新            Config / Nacos
出问题怎么定位？              全链路 TraceId 串联             Sleuth / Micrometer Tracing
```

图解说明：

- 这张表就是原文 9.2 四个问题的展开：**网关、通信、注册发现、熔断**是微服务治理的最小闭环。
- 组件选型随版本变化很大（Netflix 系多数已进入维护模式），**具体可用组件以所用版本为准**。
- 面试答题建议「先讲问题，再讲思路，最后给组件」，比直接背组件名更有说服力。

---

## 十、常见问题与注意事项

1. **`@Autowired` 报 `NoUniqueBeanDefinitionException`**：同类型多个候选时用 `@Qualifier("beanName")` 或 `@Primary` 消除歧义；按名称注入可考虑 `@Resource`。
2. **构造器注入 vs Setter 注入**：官方推荐构造器注入（依赖不可变、便于测试、避免 NPE），但构造器循环依赖无法解决。
3. **单例 Bean 不要持有可变状态**：有状态请用 `ThreadLocal`、无状态设计或 `prototype`。
4. **代理自调用问题**：`@Transactional`、`@Async`、`@Cacheable`、`@Retryable` 等基于代理的注解，同类内部调用都会失效，必须"跨 Bean 调用"。
5. **循环依赖不是好设计**：三级缓存只是兜底，架构上应尽量通过提取公共依赖、事件驱动或中介者模式消除循环。
6. **AOP 切面表达式写得太宽**：如 `execution(* com..*.*(..))` 会给所有 Bean 生成代理，导致启动变慢、`final` 方法代理失败、与其他切面顺序混乱。
7. **XML 的 property name 必须对应可写属性**，否则抛 `InvalidPropertyException`（原文 `PersonBean` 示例中的 `idNo` 就存在这个不一致）。
8. **事务失效排查清单**：方法是否 public、是否跨 Bean 调用、异常类型是否被 `rollbackFor` 覆盖、是否被 try-catch 吞掉、数据库引擎是否支持事务、是否用对了事务管理器、是否跨线程调用。
9. **版本敏感点**：`XmlBeanFactory` 已废弃；`globalSession` 作用域与 `spring-webmvc-portlet` 在 Spring 5+ 移除；`postProcessPropertyValues` 在 Spring 5.x 废弃；Spring Boot 3.x 不再读取 `spring.factories` 中的自动配置键。**所有版本差异以具体版本为准。**

---

## 小结

这篇笔记把原文的 35 道 Spring 面试题按主题重新组织为十大部分：

- **Spring 基础**：轻量级、非入侵式；六大特性；约 20 个模块，传统"七大模块"与官方六组划分可以对照记忆。
- **IoC / DI**：控制反转是思想，依赖注入是实现；容器本质是"反射 + 工厂 + 单例缓存"；mini 版实现完整演示了 BeanDefinition → BeanDefinitionReader → BeanRegister → BeanFactory 的链路。
- **Bean 生命周期**：实例化 → 属性赋值 → Aware 回调 → 前置处理 → 初始化 → 后置处理 → 使用 → 销毁，共 10 个观察点。
- **循环依赖**：三级缓存（`singletonObjects` / `earlySingletonObjects` / `singletonFactories`）之所以要三级，是为了在需要代理时保证"取到的始终是同一个对象"；只支持单例 + setter 注入。
- **AOP**：Spring AOP 运行期动态代理（JDK / CGLIB），AspectJ 编译期或类加载期织入；5 种通知 + `@Order` 控制顺序。
- **事务**：本质依赖数据库；编程式 vs 声明式；5 个隔离级别、7 种传播行为；失效场景要重点掌握（非 public、同类自调用、异常类型、吞异常）。
- **Spring MVC / Spring Boot / Spring Cloud**：组件与流程要能画出来；自动配置原理（`@EnableAutoConfiguration` → `AutoConfigurationImportSelector` → `spring.factories`/AutoConfiguration.imports → `@Conditional`）是高频考点。

面试回答这类问题时，建议采用"**先给结论，再讲原理，最后给踩坑经验**"的结构：例如循环依赖，先说"只支持单例 + setter 注入，靠三级缓存"，再讲 A/B 的完整流程，最后补一句"工程上应该通过设计消除循环依赖"。这样既体现原理掌握，也体现工程判断。

## 相关笔记

- [jpa](jpa.md)
- [spring-framework](spring-framework.md)
- [spring-ioc](spring-ioc.md)
- [spring核心概念](spring-core-concepts.md)
- [jvm-远程监控](../java-notes/jvm-remote-monitoring.md)
