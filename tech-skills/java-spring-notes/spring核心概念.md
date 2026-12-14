---
title: Spring核心概念
notebook: 专业技能
section: Java-Spring
source: OneNote 本地全文索引导出
---

# Spring核心概念

Spring核心概念

## 一、背景

Spring Framework 是 Java 生态最主流的应用框架，它的两大基石是 **IoC（Inversion of Control，控制反转）/ DI（Dependency Injection，依赖注入）** 与 **AOP（Aspect-Oriented Programming，面向切面编程）**。

- **IoC/DI**：传统代码里对象自己 `new` 依赖，创建与组装逻辑散落在业务代码中；IoC 把「对象的创建与组装」反转给容器（IoC Container）统一管理，业务代码只声明「我需要什么」，容器负责注入。被容器管理的对象就叫 **Bean**。
- **AOP**：把事务、日志、权限这类横切逻辑织入 Bean 方法，由容器在运行期生成代理完成。

理解 Spring 的关键不在注解语法，而在容器内部的几个核心构件：**BeanDefinition（Bean 的定义/图纸）、BeanDefinitionReader（图纸的读取者）、BeanFactory（Bean 的工厂/容器）**。本笔记以原文要点为纲，把这三者及 Bean 生命周期、容器启动主线一次讲透——这是读懂 Spring 与 Spring Boot 源码的地基。

## 二、BeanDefinition：Bean 的「图纸」

### 2.1 是什么

Spring 容器并不直接 `new` 对象，而是先为每个待管理的类生成一份**元数据**，记录「这个 Bean 长什么样、怎么造、什么时候造」。这份元数据就是 `BeanDefinition`（接口，位于 `org.springframework.beans.factory.config` 包）。它可以类比为建造图纸：容器启动时先收集所有图纸，再按图纸逐一实例化。XML 的 `<bean>` 标签、`@Component` 注解、`@Bean` 方法，最终都会被翻译成 BeanDefinition——**配置只是图纸的三种书写格式**。

### 2.2 关键属性（原文要点展开）

- **class**：Bean 的全限定类型，实例化时按它反射创建对象；
- **scope**：作用域。常用值：
  - `singleton`（默认）：容器内只有一个实例，存入单例缓存，容器关闭时销毁；
  - `prototype`：每次 `getBean` 都创建新实例，容器只负责创建、不负责销毁回调；
  - Web 环境另有 `request`、`session`、`application` 等作用域与自定义作用域；
- **lazyInit**：是否懒加载。`true` 表示第一次被使用（`getBean` 或被其他 Bean 依赖注入）时才初始化；`false`（单例默认）表示容器 `refresh()` 阶段就完成创建，可以在启动期暴露配置错误；
- **initMethodName**：初始化回调方法名，在属性注入完成后调用。对应 XML 的 `init-method`、`@Bean(initMethod="...")`，与接口机制 `InitializingBean.afterPropertiesSet()`、注解 `@PostConstruct` 并存且按固定顺序执行；
- **destroyMethodName**：销毁回调方法名，容器关闭时对单例执行。对应 `destroy-method`、`@Bean(destroyMethod="...")`，与 `DisposableBean.destroy()`、`@PreDestroy` 并存。注意 `@Bean` 默认会自动推断名为 `close`/`shutdown` 的公有方法作为销毁方法（不想自动推断写 `destroyMethod = ""`）。

`BeanDefinition` 上还有更多装配元数据（具体接口方法以所用 Spring 版本为准）：

- `constructorArgumentValues` / `propertyValues`：构造参数与属性注入值（XML 时代的 `<constructor-arg>`、`<property>`）；
- `dependsOn`：显式声明初始化前置依赖的 Bean；
- `primary`：同类型多个候选时优先注入；
- `autowireMode`：按名称/类型自动装配的模式；
- `qualifiers`：注入限定符；
- `role`：应用 Bean / 基础设施 Bean 的角色标记。

### 2.3 常用实现类

- `RootBeanDefinition`：最通用的实现，运行期合并后的最终定义也是它（`MergedBeanDefinition`）；
- `GenericBeanDefinition`：一站式可配置定义，注解扫描产出的 `ScannedGenericBeanDefinition` 是其子类；
- `AnnotatedGenericBeanDefinition`：由注解类（`@Configuration` 主类等）注册而来；
- `ChildBeanDefinition`：继承父定义的子定义（XML 的 `parent` 属性）。

### 2.4 BeanDefinitionRegistry：登记图纸

`BeanDefinitionRegistry` 接口定义 `registerBeanDefinition(String beanName, BeanDefinition bd)`、`removeBeanDefinition`、`getBeanDefinition` 等方法。核心实现 `DefaultListableBeanFactory` 内部用 `ConcurrentHashMap<String, BeanDefinition>`（beanDefinitionMap）存放所有图纸。**注册发生在容器刷新早期，全部图纸就绪后才开始实例化**——这正是 Spring 能做依赖分析、条件装配（`@Conditional`）、`@DependsOn` 排序的原因：先看全图纸，再造 Bean。

## 三、BeanDefinitionReader：图纸的读取者

### 3.1 职责与实现

`BeanDefinitionReader` 是「从某种配置源读取 Bean 定义并注册到 Registry」的策略接口（`org.springframework.beans.factory.support` 包）。不同配置形态对应不同实现：

- **XmlBeanDefinitionReader**：读取 XML 配置文件，把 `<bean>` 解析成 BeanDefinition 注册。`ClassPathXmlApplicationContext` 内部走这条路径，传统 Spring MVC 项目的主通道；
- **AnnotatedBeanDefinitionReader**：读取注解类（`@Component`、`@Import`、`@Bean` 等），`AnnotationConfigApplicationContext` 与 Spring Boot 的 ApplicationContext 内部都持有它；
- **PropertiesBeanDefinitionReader**：从属性文件读取定义（古老用法，了解即可）。

### 3.2 与容器启动的关系

以注解容器为例（方法名以版本源码为准）：

```text
new AnnotationConfigApplicationContext(AppConfig.class)
  └─ 构造器内部：
      1) 创建 DefaultListableBeanFactory（既是 BeanFactory 也是 BeanDefinitionRegistry）
      2) new AnnotatedBeanDefinitionReader(this) —— 把 AppConfig 注册为 BeanDefinition
      3) refresh() 启动容器：
         ├─ ConfigurationClassPostProcessor（BeanFactoryPostProcessor）解析 @Configuration：
         │    @Bean 方法、@ComponentScan 扫描结果、@Import → 逐个转成 BeanDefinition 注册
         ├─ instantiateNonLazySingletons：按图纸实例化所有非懒加载单例
         └─ 容器就绪
```

XML 容器同理：`ClassPathXmlApplicationContext` 由 `XmlBeanDefinitionReader` 加载 `applicationContext.xml` 里的 `<bean>`，逐个注册后 refresh。**「配置 → Reader 解析 → BeanDefinition 注册 → 容器刷新实例化」是所有 Spring 启动方式共同的骨架**，Spring Boot 只是把这个骨架包进了自动配置（`@SpringBootApplication` 的组件扫描 + 自动装配 BeanDefinition）。

### 3.3 示例：手动装配一个 BeanDefinition

```java
// 1) 创建容器（AnnotationConfigApplicationContext 同时实现了 BeanDefinitionRegistry）
AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();

// 2) 用 GenericBeanDefinition 描写一张图纸
GenericBeanDefinition bd = new GenericBeanDefinition();
bd.setBeanClass(UserService.class);            // class：Bean 类型
bd.setScope(BeanDefinition.SCOPE_SINGLETON);   // scope：单例
bd.setLazyInit(true);                          // lazyInit：懒加载，首次使用才初始化
bd.setInitMethodName("init");                  // initMethodName：初始化回调
bd.setDestroyMethodName("close");              // destroyMethodName：销毁回调
bd.getPropertyValues().add("userDao", userDaoRef); // propertyValues：属性注入

// 3) 登记图纸并刷新容器
ctx.registerBeanDefinition("userService", bd);
ctx.refresh();                                  // refresh 后容器才开始实例化

UserService service = ctx.getBean("userService", UserService.class);
// 因 lazyInit=true，此刻才触发实例化、注入与 init() 回调
```

## 四、BeanFactory：Bean 的工厂/容器

### 4.1 是什么

`BeanFactory` 是 Spring IoC 容器最底层的接口（`org.springframework.beans.factory` 包），定义 `getBean(String)`、`getBean(Class)`、`containsBean`、`isSingleton`、`getAliases` 等 API。它负责：

- 按 BeanDefinition **实例化** Bean（推断构造器、反射创建）；
- **依赖注入**（populate 属性、回调 Aware 接口、执行 BeanPostProcessor）；
- **管理单例缓存**：`DefaultSingletonBeanRegistry` 中的三级缓存（`singletonObjects` 成品、`earlySingletonObjects` 提前暴露的半成品、`singletonFactories` 对象工厂），三级缓存正是 Spring 解决单例 setter 注入循环依赖的机制。

### 4.2 ApplicationContext 与 BeanFactory 的关系

`ApplicationContext` 继承自 `ListableBeanFactory` 等接口，是「功能增强版 BeanFactory」，额外叠加：

- `ApplicationEventPublisher`：事件发布/监听（`ApplicationListener`、`@EventListener`）；
- `MessageSource`：国际化消息；
- `ResourceLoader`：统一资源加载（classpath:/file:/http:）；
- `Environment`：环境与配置属性抽象；
- 自动 BeanPostProcessor 注册、`FactoryBean` 的 `&` 解引用语义等。

日常开发与 Spring Boot 用的都是 ApplicationContext；BeanFactory 主要出现在源码与瘦容器场景。二者关系一句话：**BeanFactory 是引擎，ApplicationContext 是整辆车**。

### 4.3 getBean 单例创建主线（源码级流程描述）

```text
getBean(name)
 └─ doGetBean：
    1) 查单例缓存（三级缓存），命中即返回
    2) 处理父子容器委托；标记「正在创建」，处理循环依赖
    3) 从 beanDefinitionMap 取 BeanDefinition（并父定义合并）
    4) createBeanInstance：推断构造器 → 反射实例化（半成品，先放入三级缓存的工厂）
    5) populateBean：属性注入（@Autowired/@Value 由 AutowiredAnnotationBeanPostProcessor 处理）
    6) initializeBean：
       ├─ Aware 回调（BeanNameAware / BeanFactoryAware / ApplicationContextAware）
       ├─ BeanPostProcessor.postProcessBeforeInitialization
       ├─ @PostConstruct → InitializingBean.afterPropertiesSet() → init-method
       └─ BeanPostProcessor.postProcessAfterInitialization（AOP 代理通常在此生成）
    7) 放入单例缓存，移除「正在创建」标记
 容器 close() 时：对每个单例执行 @PreDestroy → DisposableBean.destroy() → destroy-method
```

（方法名与顺序为主流程描述，细节随 Spring 4/5/6 版本有差异，读源码以实际依赖版本为准。）

## 五、三者的协作主线（总结图）

```text
配置（XML / 注解 / JavaConfig / Spring Boot 自动配置）
   │  BeanDefinitionReader（XmlBeanDefinitionReader / AnnotatedBeanDefinitionReader）
   ▼
BeanDefinition（class、scope、lazyInit、initMethodName、destroyMethodName、dependsOn ...）
   │  registerBeanDefinition() → BeanDefinitionRegistry（DefaultListableBeanFactory 的 beanDefinitionMap）
   ▼
BeanFactory 刷新（refresh()）
   │  BeanFactoryPostProcessor 加工图纸（占位符替换、@Configuration 解析、条件过滤）
   │  实例化非懒加载单例：getBean → 实例化 → 注入 → Aware → init 回调（AOP 代理在 BeanPostProcessor 生成）
   ▼
就绪的 Bean（单例缓存随取随用；prototype 每次新建）
   │  容器关闭
   ▼
销毁回调（@PreDestroy → destroy() → destroy-method）
```

一句话：**Reader 把各种配置翻译成 BeanDefinition，Registry 收集全部图纸，BeanFactory 按图纸生产 Bean 并管理其从 init 到 destroy 的完整生命周期。**

## 六、常见问题与注意事项

1. **`NoSuchBeanDefinitionException`**：容器里没有对应图纸。排查：包扫描范围（`@ComponentScan` 的 basePackages 是否覆盖）、`@Conditional` 条件是否未满足、Bean 是否懒加载到使用时才注册。
2. **`BeanDefinitionStoreException` / 解析异常**：XML 路径错、xsd 版本不匹配、`@Configuration` 类被 final 修饰（CGLIB 代理需要可继承）等。
3. **单例注入原型失效**：单例 Bean 注入 `prototype` Bean，原型实例只在单例创建时注入一次，之后不会更新。要「每次都新的」用 `ObjectProvider<UserService>`、`@Lookup` 方法或按需 `getBean`。
4. **`@Lazy` 的语义**：它修改的是 BeanDefinition 的 lazyInit，延迟到首次使用；想对「启动期报错」做延后处理（如依赖的库只在部分环境可用）时常用，但要清楚错误会从启动期转移到运行期。
5. **初始化/销毁回调的完整顺序**：`@PostConstruct` → `afterPropertiesSet()` → `initMethod`；销毁按相反顺序：`@PreDestroy` → `destroy()` → `destroyMethod`。多套机制并存时按此顺序依次执行。
6. **循环依赖边界**：单例 + setter/字段注入可解（三级缓存提前暴露半成品）；构造器注入循环依赖、prototype 循环依赖无法解决，抛 `BeanCurrentlyInCreationException`。新版本对默认允许的提前引用也有收紧趋势（以版本行为为准）。
7. **BeanPostProcessor 的时机**：AOP 代理、`@Autowired` 都由 BeanPostProcessor 完成；自定义 BeanPostProcessor 若注册过早/过晚或自身依赖过早初始化的 Bean，会跳过部分后置处理——「我的 `@Autowired` 怎么没生效」常源于此。
8. **作用域代理**：`request`/`session` 作用域的 Bean 注入到单例时，需 `@Scope(value="request", proxyMode=ScopedProxyMode.TARGET_CLASS)` 注入代理，否则单例持有的是一次性的对象或直接报作用域不可用。
9. **FactoryBean 与 & 前缀**：`getBean("x")` 拿到的是 FactoryBean 生产的对象，`getBean("&x")` 才是 FactoryBean 本身；MyBatis 的 `SqlSessionFactoryBean` 即典型应用。
10. **版本差异声明**：BeanDefinition 的接口方法、`refresh()` 内部步骤、循环依赖默认行为在 Spring 4.x/5.x/6.x 间均有演进（6.x 还引入 AOT 与原生镜像约束），源码学习务必锚定项目实际依赖版本。

## 七、FactoryBean 与常用扩展点（容器主线的配角）

### 7.1 FactoryBean：复杂 Bean 的定制生产线

有些对象无法靠「反射 + 属性注入」简单构造（如代理对象、第三方连接工厂），Spring 提供 `FactoryBean<T>` 接口让开发者自定义生产逻辑：

```java
public class MyServiceFactoryBean implements FactoryBean<MyService> {
    @Override public MyService getObject() { return new MyServiceImpl(/* 复杂构建逻辑 */); }
    @Override public Class<?> getObjectType() { return MyService.class; }
    @Override public boolean isSingleton() { return true; }
}
// 注册后：getBean("myServiceFactoryBean") 得到 MyService 实例（工厂生产的产品）
//        getBean("&myServiceFactoryBean") 得到工厂本身
```

MyBatis-Spring 的 `SqlSessionFactoryBean`、Spring 的 `ProxyFactoryBean` 都是这一机制：**XML/注解只负责登记，真正的对象由工厂方法造出**。

### 7.2 两类后置处理器：改图纸与改产品

容器生命周期里有两个关键扩展点，作用对象分别是「图纸」与「产品」：

- **BeanFactoryPostProcessor（BFPP，改图纸）**：在所有 BeanDefinition 加载后、Bean 实例化前运行。典型：`PropertySourcesPlaceholderConfigurer` 把 `${jdbc.url}` 占位符替换成真实值；`ConfigurationClassPostProcessor` 把配置类解析成更多 BeanDefinition；
- **BeanPostProcessor（BPP，改产品）**：在每个 Bean 实例化与初始化前后介入。典型：`AutowiredAnnotationBeanPostProcessor` 处理 `@Autowired` 注入；`AbstractAutoProxyCreator` 在初始化后生成 AOP 代理。

记忆口诀：**BFPP 加工 BeanDefinition，BPP 加工 Bean 本身**。事务失效排查（`@Transactional` 不生效）的第一步就是确认类是否被 AOP 的 BPP 代理、方法是否为非 public 或内部调用（自调用绕过代理）。

### 7.3 BeanPostProcessor 与 AOP 的衔接

```text
目标 Bean 初始化完成
  └─ AbstractAutoProxyCreator.postProcessAfterInitialization
      ├─ 找适配的切面（@Aspect 的 @Before/@Around/... 或 Advisor）
      ├─ 有匹配 → 用 JDK 动态代理（实现接口）或 CGLIB（子类化）生成代理对象
      └─ 代理对象替换原对象放入单例缓存
调用方拿到的都是代理，代理在方法前后执行切面逻辑（如开启/提交事务）
```

理解这一段，就明白「为什么 `@Transactional` 加在非 public 方法上无效」「为什么同类内部方法调用不走事务」——切面逻辑长在代理壳上，绕过壳自然什么都没有。

## 八、AOP 最小知识（与容器的衔接）

IoC 与 AOP 在容器里衔接的具体机制如上节；概念层面再压缩成四句话：

1. **切面（Aspect）**= 切点（Pointcut，拦谁）+ 通知（Advice，干什么）；
2. 通知类型：`@Before`、`@After`、`@AfterReturning`、`@AfterThrowing`、`@Around`（功能最强，可控制是否继续执行）；
3. 实现手段只有两种：JDK 动态代理（目标实现了接口）与 CGLIB 字节码子类化（无接口时，`proxyTargetClass=true` 强制使用）；
4. 切面本身也是 Bean：`@Aspect` 类要配合 `@EnableAspectJAutoProxy`（Boot 自动开启）才会被织入。

AOP 的深入内容（切点表达式、执行顺序）不在本篇展开，本篇只需建立「AOP 是 BeanPostProcessor 在初始化后偷偷换代理」这一容器视角的认知。

## 九、动手实验：不用注解走完容器主线

把第二~四节的知识串成一个最小实验（纯 Java，不依赖 Spring Boot），观察三个核心构件的协作：

```java
public class ContainerDemo {
    static class UserService {
        public void hello() { System.out.println("hello from " + getClass().getSimpleName()); }
        public void init()  { System.out.println("[init] 自定义初始化回调执行"); }
        public void close() { System.out.println("[destroy] 自定义销毁回调执行"); }
    }

    public static void main(String[] args) {
        AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();

        // 图纸：class + scope + lazyInit + init/destroy 方法名
        GenericBeanDefinition bd = new GenericBeanDefinition();
        bd.setBeanClass(UserService.class);
        bd.setScope(BeanDefinition.SCOPE_SINGLETON);
        bd.setLazyInit(false);                 // 改成 true 对比实例化时机
        bd.setInitMethodName("init");
        bd.setDestroyMethodName("close");

        ctx.registerBeanDefinition("userService", bd);  // Reader/Registry 角色：登记图纸
        ctx.refresh();                                  // BeanFactory 角色：按图纸生产

        ctx.getBean(UserService.class).hello();
        ctx.close();                                    // 触发 destroy 回调
    }
}
// 预期输出（lazyInit=false）：
//   [init] 自定义初始化回调执行     ← refresh 期间就实例化并回调 init
//   hello from UserService
//   [destroy] 自定义销毁回调执行   ← close 时回调
// 改为 lazyInit=true 后：init 移到 getBean 那一行之后打印，destroy 不再执行（懒实例化的单例仍会随 close 销毁，输出顺序随之变化，可自行观察）
```

这个实验把「图纸 → 登记 → 生产 → 生命周期回调」全部显性化，是验证本篇概念的最短路径。

## 十、与 Spring Boot 的对应关系

### 10.1 Boot 没有发明新容器，只是包了启动壳

Spring Boot 应用的容器仍是本文的这套构件，启动入口把「配置 → BeanDefinition → refresh」压缩成一行：

```text
SpringApplication.run(App.class, args)
  └─ 推断应用类型（Servlet/Reactive）→ 创建对应 ApplicationContext
  └─ new AnnotatedBeanDefinitionReader / 扫描主类 → 主类注册为 BeanDefinition
  └─ refresh()：
      ├─ ConfigurationClassPostProcessor 解析 @SpringBootApplication
      │    → @ComponentScan 扫业务包、@EnableAutoConfiguration 加载自动配置类
      │    → 各自动配置类按 @Conditional 过滤后注册其 @Bean 的 BeanDefinition
      ├─ 实例化非懒加载单例（Controller、Service、DataSource……）
      └─ 内嵌 Tomcat 随容器一起启动（ServletWebServerFactory 也是个 Bean）
```

所以「Boot 自动装配」的真相是：**META-INF 下的自动配置候选列表（如 `org.springframework.boot.autoconfigure.AutoConfiguration.imports`，路径与机制随版本演进）里每个配置类，最终都变成一批 BeanDefinition 注册进同一个 BeanFactory**。理解了 BeanDefinition，自动装配就只是「谁帮你写好了图纸」的问题。

### 10.2 日常注解与本文概念的对照表

| 日常写的 | 容器里的真实动作 |
|----------|------------------|
| `@Component/@Service` | 组件扫描产出 ScannedGenericBeanDefinition 注册 |
| `@Bean 方法` | 配置类解析时为方法产出 BeanDefinition（方法名即 beanName） |
| `@Scope("prototype")` | 修改 BeanDefinition 的 scope 属性 |
| `@Lazy` | 修改 BeanDefinition 的 lazyInit |
| `@PostConstruct/@PreDestroy` | 登记 init/destroy 回调（CommonAnnotationBeanPostProcessor 处理） |
| `@Autowired` | populateBean 阶段由 AutowiredAnnotationBeanPostProcessor 按类型注入 |
| `@Value("${key}")` | BeanFactoryPostProcessor 阶段占位符已由 Environment 解析准备 |
| `@ConditionalOnXxx` | 注册前按条件过滤 BeanDefinition（改的是「图纸要不要登记」） |

这张表的价值在于排障时的翻译能力：注解没生效，就沿「注解 → 它修改的 BeanDefinition 属性 → 处理它的 PostProcessor 是否介入」的链条查。

### 10.3 学习路径建议

基于本篇的框架，源码学习按以下顺序展开（以项目实际 Spring 版本为准）：

1. 读 `DefaultListableBeanFactory` 与 `BeanDefinition` 接口：图纸与仓库长什么样；
2. 读 `AbstractApplicationContext.refresh()` 的十几个步骤注释：启动主线的官方地图；
3. 挑一个最小场景断点：`AnnotationConfigApplicationContext` 注册一个 `@Component`，从 `refresh` 断到 `createBean`，亲眼看 BeanDefinition → Bean 的转换；
4. 再看 BeanPostProcessor：`@Autowired` 如何注入、AOP 代理何时生成；
5. 最后回到 Boot：自动配置如何变成一批 BeanDefinition。

每一步都有本篇的概念做锚点，源码的「陌生感」会小很多。

## 十一、小结

Spring IoC 容器的核心抽象浓缩为三个角色：**BeanDefinition** 是 Bean 的图纸（class、scope、lazyInit、initMethodName、destroyMethodName 等全部装配元数据）；**BeanDefinitionReader** 负责把 XML/注解/配置类翻译成图纸并注册进 Registry；**BeanFactory** 是按图纸生产 Bean 的工厂，管理实例化、注入、init/destroy 生命周期与单例缓存，ApplicationContext 是它的功能增强封装。启动主线「配置 → Reader → BeanDefinition → refresh → 实例化与注入 → 就绪」贯穿所有 Spring 与 Spring Boot 应用；理解了这条主线与三级缓存、BeanPostProcessor 两个支线，读 Spring 源码就有了地图。

## 相关笔记

- [https-mp.weixin.qq.com-s-krzj7hbrpkgw2h2ncdbyea](https-mp.weixin.qq.com-s-krzj7hbrpkgw2h2ncdbyea.md)
- [jpa](jpa.md)
- [spring-framework](spring-framework.md)
- [spring-ioc](spring-ioc.md)
- [jvm-远程监控](../java-notes/jvm-%E8%BF%9C%E7%A8%8B%E7%9B%91%E6%8E%A7.md)
