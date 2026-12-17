---
title: Spring源码分析
notebook: 专业路线
section: 架构师技术栈 / 源码分析
source: OneNote 本地全文索引导出
---

# Spring源码分析

> **一句话**：读 Spring 源码只需要抓住一条主线——`refresh()`。容器启动、Bean 生命周期、AOP、事务、事件，全都是挂在这条主线上的插件；把这条线读通，其余都是查文档的事。

## 读源码的方法论

读 Spring 这种体量的框架，最忌讳「从第一行代码往下看」。有效的方法是**先定锚点，再顺藤摸瓜**：

```text
第一步：确定入口类
  读什么取决于你要解决什么问题：
  ┌──────────────────────────────────────────────────────────┐
  │ 想搞懂容器启动   → ClassPathXmlApplicationContext         │
  │                     AnnotationConfigApplicationContext     │
  │ 想搞懂 Bean 装配 → AbstractAutowireCapableBeanFactory     │
  │ 想搞懂 AOP      → AbstractAutoProxyCreator / ProxyFactory │
  │ 想搞懂事务      → TransactionInterceptor / TransactionAspectSupport │
  │ 想搞懂自动装配   → ConfigurationClassPostProcessor         │
  └──────────────────────────────────────────────────────────┘

第二步：只看主干，忽略细节
  遇到 if (xxx) 复杂分支 → 假设某个分支，跳过
  遇到日志、缓存、异常包装 → 一律跳过
  遇到大量 getXXX/setXXX → 跳过

第三步：画出调用链
  用纸笔或工具记下「谁调了谁」，形成一条单链
  单链读通了，再补分支

第四步：写个最小 Demo 打断点跟
  一个只有两个 Bean 的最小工程 + 断点，胜过读三天源码
```

图解说明：

- 「入口类」决定效率：找错入口会在外围代码里绕几个小时。
- 「忽略细节」是读框架源码的关键技能：Spring 里有大量防御性代码、缓存、异常包装，读主干时全部跳过。
- 一定要动手打断点：源码里方法跳转太多，光靠读很容易在继承链里迷路。
- 建议每次只解决一个具体问题（比如「为什么构造器注入的循环依赖启动报错」），带着问题读比通读有效十倍。

## 容器继承体系

```mermaid
classDiagram
    class BeanFactory {
        <<interface>>
        +getBean(String)
        +getBean(Class)
        +containsBean(String)
        +isSingleton(String)
    }
    class ListableBeanFactory {
        <<interface>>
        +getBeansOfType(Class)
        +getBeanDefinitionNames()
    }
    class HierarchicalBeanFactory {
        <<interface>>
        +getParentBeanFactory()
    }
    class AutowireCapableBeanFactory {
        <<interface>>
        +autowireBean(Object)
        +createBean(Class)
    }
    class ConfigurableBeanFactory {
        <<interface>>
        +addBeanPostProcessor(BeanPostProcessor)
        +registerAlias(String, String)
    }
    class DefaultListableBeanFactory {
        +ConcurrentHashMap beanDefinitionMap
        +ConcurrentHashMap singletonObjects
    }
    class ApplicationContext {
        <<interface>>
        +getEnvironment()
        +publishEvent(ApplicationEvent)
        +getResources()
    }
    class AbstractApplicationContext {
        +refresh()
        +close()
    }
    class AnnotationConfigApplicationContext
    class ClassPathXmlApplicationContext

    BeanFactory <|-- ListableBeanFactory
    BeanFactory <|-- HierarchicalBeanFactory
    BeanFactory <|-- AutowireCapableBeanFactory
    HierarchicalBeanFactory <|-- ConfigurableBeanFactory
    ListableBeanFactory <|-- ConfigurableBeanFactory
    ConfigurableBeanFactory <|-- DefaultListableBeanFactory
    BeanFactory <|-- ApplicationContext
    ListableBeanFactory <|-- ApplicationContext
    HierarchicalBeanFactory <|-- ApplicationContext
    ApplicationContext <|.. AbstractApplicationContext
    AbstractApplicationContext <|-- AnnotationConfigApplicationContext
    AbstractApplicationContext <|-- ClassPathXmlApplicationContext
```

图解说明：

- `BeanFactory` 是**根接口**，只定义「怎么拿到 Bean」；`ApplicationContext` 在它之上加了环境、事件、资源、国际化等企业级能力。
- `DefaultListableBeanFactory` 是**真正干活的那个类**：Bean 定义存在 `beanDefinitionMap`，单例实例存在 `singletonObjects`，读源码时这两个 Map 是最常看的。
- `AbstractApplicationContext` 里的 `refresh()` 是整个容器的启动模板方法——所有 ApplicationContext 实现都走它，子类只覆盖钩子。
- 这张图的实用价值：遇到某个方法不确定在哪一层实现时，顺着继承链往上找，通常在 `Abstract*` 或 `Default*` 类里。

## refresh() 启动流程

```mermaid
sequenceDiagram
    participant C as 调用方
    participant AC as AbstractApplicationContext
    participant BF as DefaultListableBeanFactory
    participant PP as 后置处理器

    C->>AC: new AnnotationConfigApplicationContext(配置类)
    AC->>AC: ① prepareRefresh 记录启动时间 初始化占位符
    AC->>AC: ② obtainFreshBeanFactory 拿到 BeanFactory
    AC->>AC: ③ prepareBeanFactory 设置类加载器 SpEL 忽略接口
    AC->>AC: ④ postProcessBeanFactory 钩子
    AC->>PP: ⑤ invokeBeanFactoryPostProcessors
    PP->>BF: 扫描 @Component 注册 BeanDefinition<br/>解析 @Configuration @Bean @Import
    AC->>AC: ⑥ registerBeanPostProcessors 注册 BPP
    AC->>AC: ⑦ initMessageSource 国际化
    AC->>AC: ⑧ initApplicationEventMulticaster 事件广播器
    AC->>AC: ⑨ onRefresh 子类钩子 内嵌容器启动
    AC->>AC: ⑩ registerListeners 注册监听器
    AC->>BF: ⑪ finishBeanFactoryInitialization 实例化非懒加载单例
    BF->>BF: 遍历 BeanDefinition 逐个 getBean
    AC->>AC: ⑫ finishRefresh 发布 ContextRefreshedEvent
```

图解说明：

- ⑤ 是**配置解析阶段**：此时还没有任何业务 Bean 被实例化，只是把「要造哪些 Bean、怎么造」记成 BeanDefinition。这一步做完才能改 Bean 定义。
- ⑥ 必须早于 ⑪：BeanPostProcessor 要在普通 Bean 创建前注册好，否则不生效——这是自定义 BPP 最常见的失效原因。
- ⑪ 是**最耗时**的一步，所有非懒加载单例都在这里创建，AOP 代理也在这里生成。
- ⑫ 发布 `ContextRefreshedEvent`，很多框架（如 Spring Cloud 的服务注册）就是监听这个事件来做启动后动作。

```text
refresh() 里最容易被问的三件事

① BeanFactoryPostProcessor 和 BeanPostProcessor 的区别
   ├─ BFPP：在所有 BeanDefinition 已加载、Bean 尚未实例化时执行
   │        → 改的是「配方」（BeanDefinition）
   │        → 典型：ConfigurationClassPostProcessor、PropertySourcesPlaceholderConfigurer
   └─ BPP ：在每个 Bean 实例化的前后执行
            → 改的是「成品」（Bean 实例）
            → 典型：AutowiredAnnotationBeanPostProcessor、AbstractAutoProxyCreator

② 为什么第 ⑪ 步是「非懒加载单例」而不是「全部」
   → 懒加载 Bean（@Lazy）首次 getBean 时才创建
   → 原型 Bean（@Scope prototype）每次 getBean 都创建，永不进缓存

③ 启动失败会怎样
   → refresh() 中途抛异常会走 destroyBeans + cancelRefresh
   → 所以启动失败会看到一长串 BeanCreationException 链
   → 排障技巧：找到最内层（第一个 Caused by）的那个 Bean
```

图解说明：

- BFPP 改配方、BPP 改成品，这个区分是理解 Spring 扩展机制的关键，很多自定义 starter 出问题就是用错了时机。
- 排障时「找最内层异常」是硬技巧：`BeanCreationException` 层层包装，真正的原因在最下面的 `Caused by`。
- 懒加载和原型作用域是「不进单例缓存」的两种情况，它们与循环依赖的交互方式完全不同。

## Bean 生命周期

```mermaid
stateDiagram-v2
    [*] --> 实例化: createBeanInstance<br/>反射构造器 / 工厂方法
    实例化 --> 属性填充: populateBean<br/>@Autowired @Value 注入
    属性填充 --> Aware回调: BeanNameAware<br/>BeanClassLoaderAware<br/>BeanFactoryAware
    Aware回调 --> 初始化前: applyBeanPostProcessorsBeforeInitialization
    初始化前 --> 初始化: InitializingBean.afterPropertiesSet<br/>或 init-method<br/>或 @PostConstruct
    初始化 --> 初始化后: applyBeanPostProcessorsAfterInitialization<br/>AOP 代理在这里生成
    初始化后 --> 使用中: 放入单例缓存 对外可用
    使用中 --> 销毁: close 容器
    销毁 --> 销毁中: @PreDestroy<br/>DisposableBean.destroy<br/>destroy-method
    销毁中 --> [*]
    属性填充 --> 循环依赖处理: 提前暴露引用
    循环依赖处理 --> 属性填充
```

图解说明：

- 生命周期分四大段：**实例化 → 属性填充 → 初始化 → 销毁**。AOP 代理发生在「初始化后」，所以 `afterPropertiesSet` 里拿到的是原始对象，不是代理。
- `@PostConstruct` 由 `CommonAnnotationBeanPostProcessor` 处理（它是一个 BPP），所以它其实发生在「初始化前」BPP 阶段，**早于** `InitializingBean.afterPropertiesSet`。
- 「循环依赖处理」这条回边只在单例 + setter/字段注入时存在：实例化后立刻把半成品引用放进三级缓存，别人就能拿到。
- 销毁只在**单例** Bean 上可靠：`prototype` 作用域的 Bean 创建完就交给调用方，容器不管它的销毁。

```text
一个 Bean 从定义到可用，经历的四层加工

  BeanDefinition（配方）
        │  ① resolveBeforeInstantiation 短路
        ▼
  原始对象（裸对象，属性全空）
        │  ② populateBean 注入依赖
        ▼
  填充完的对象
        │  ③ Aware 回调 + BPP before + 初始化方法
        ▼
  初始化完的对象
        │  ④ BPP after（AOP 在此包裹）
        ▼
  最终对象（可能是代理）──► singletonObjects

  注意：③ 步拿到的永远是原始对象，④ 之后才是代理
       所以 @Transactional 在同类内部方法调用时失效，
       因为走的是原始对象的 this，不是代理
```

图解说明：

- 「原始对象 vs 代理对象」这一层差别是 Spring 最经典的坑：**同类内部方法调用不经过代理，所以 `@Transactional`、`@Async`、`@Cacheable` 全部失效**。
- 解决思路有三条：把方法拆到另一个 Bean、自注入自己（AOP 上下文注入）、或者用 `AopContext.currentProxy()` 显式拿代理。
- `singletonObjects` 里存的是**最终对象**（可能是代理），三级缓存只在校验循环依赖时临时使用。
- 图里「① resolveBeforeInstantiation 短路」是指：某些 BPP 可以在实例化之前直接返回对象（自定义 TargetSource 场景），跳过后面所有步骤。

## 循环依赖与三级缓存

```text
A 依赖 B，B 依赖 A（单例，setter/字段注入）

三级缓存
  singletonObjects       一级：成品（已完全初始化）
  earlySingletonObjects  二级：半成品（已实例化，未填充属性）
  singletonFactories     三级：对象工厂（可生成早期引用，含代理）

执行过程
  1. 创建 A → 实例化 → 把 A 的工厂放进三级缓存
  2. A 填充属性，发现要 B → 去创建 B
  3. 创建 B → 实例化 → 把 B 的工厂放进三级缓存
  4. B 填充属性，发现要 A
       ├ 查一级：没有
       ├ 查二级：没有
       └ 查三级：拿到 A 的工厂 → 生成 A 的早期引用 → 放进二级，删三级
  5. B 拿到 A 的早期引用 → B 完成初始化 → B 进一级缓存
  6. 回到 A，A 拿到成品 B → A 完成初始化 → A 进一级缓存
  7. 清理二级缓存里的 A 早期引用

为什么需要三级而不是两级？
  因为 A 可能需要 AOP 代理。
  三级缓存存的是「工厂」而非「对象」，这样只有在真正发生循环依赖、
  确实有人要提前拿 A 时，才会调用工厂生成代理。
  如果没人提前拿，就按正常流程在 BPP after 阶段生成代理，省一次代理创建。
```

图解说明：

- 三级缓存的核心作用不是「存对象」，而是**延迟决定要不要提前创建代理**。这是三级相对两级的唯一价值。
- 二级缓存 `earlySingletonObjects` 存在的意义是**保证同一个早期引用只生成一次**，避免拿到两个不同的代理对象。
- 构造器注入的循环依赖**解决不了**：构造器注入时对象还没实例化出来，没有东西可以提前暴露。
- Spring Boot 默认允许循环依赖（较新版本需显式开启），但生产代码应当尽量消除——循环依赖会让 Bean 的初始化顺序变得不可预测。

| 注入方式 | 循环依赖能否解决 | 原因 |
|---|---|---|
| 字段注入 `@Autowired` | 能 | 实例化后才注入，可提前暴露 |
| setter 注入 | 能 | 同上 |
| 构造器注入 | 不能 | 注入时对象尚未实例化 |
| `@Lazy` 注入 | 能（延迟化） | 注入的是代理，首次调用时才解析真实对象 |

图解说明：

- 表格说明「为什么构造器注入更受推荐」的另一个理由：它能在启动期就暴露循环依赖，而不是静默通过。
- `@Lazy` 是**规避手段**不是解决手段：它把循环依赖推迟到运行时首次调用，可能在生产才暴露。
- 判断循环依赖是否「被容忍」，看启动日志里有没有相关提示，不要默认它没问题。

## AOP 代理创建

```mermaid
flowchart TD
    A[Bean 创建到初始化后阶段] --> B[AbstractAutoProxyCreator.postProcessAfterInitialization]
    B --> C{该 Bean 是否需要代理?}
    C -->|有匹配切面且未被代理| D[wrapIfNecessary]
    C -->|否| E[原样返回]
    D --> F[getAdvicesAndAdvisorsForBean<br/>找匹配的 Advisor]
    F --> G{有 Advisor?}
    G -->|否| E
    G -->|是| H[ProxyFactory 创建代理]
    H --> I{目标类是否实现接口<br/>且未强制 CGLIB?}
    I -->|是| J[JdkDynamicAopProxy<br/>JDK 动态代理]
    I -->|否| K[CglibAopProxy<br/>CGLIB 子类代理]
    J --> L[调用时走 ReflectiveMethodInvocation<br/>责任链依次执行通知]
    K --> L
    L --> M[前置通知 → 目标方法 → 后置/异常通知]
```

图解说明：

- 触发点是 `AbstractAutoProxyCreator`，它是**一个 BeanPostProcessor**，所以 AOP 的入口和 Bean 生命周期是同一条线上的。
- JDK 动态代理要求目标**实现接口**，生成的代理只暴露接口方法；CGLIB 通过生成子类实现，所以目标类和方法**不能是 final**。
- Spring Boot 默认倾向使用 CGLIB（`proxyTargetClass=true`），这样即使没实现接口也能代理，代价是不能代理 final 方法。
- 调用时走 `ReflectiveMethodInvocation` 的**责任链**：多个通知按顺序织入，这和拦截器链是同一个模式。

```text
AOP 核心概念对应关系

  JoinPoint（连接点）    → 可以插入通知的位置，Spring 只支持方法执行
  Pointcut（切点）        → 一组连接点的表达式（execution / within / @annotation）
  Advice（通知）          → 在切点上做什么（Before / After / Around / AfterReturning / AfterThrowing）
  Advisor（顾问）         → Pointcut + Advice 的组合，Spring 内部流转的单位
  Target（目标对象）      → 被代理的原始对象
  Proxy（代理对象）       → 包装后的对象，业务拿到的是它

  Around 通知的典型写法（决定是否放行）
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return pjp.proceed();   // ← 这一行是「放行」，不调用则目标方法不执行
        } finally {
            log.info("cost={}", System.currentTimeMillis() - start);
        }
    }
```

图解说明：

- 「Spring 只支持方法执行连接点」是重要限制：字段访问、构造器调用都不能织入（AspectJ 完整版可以，但需要编译期或 LTW 织入）。
- Around 是最强大的通知，也是最容易写错的：**忘记调用 `proceed()` 会导致目标方法永远不执行**，而且这种 bug 不报错只是静默失败。
- `@Transactional`、`@Async`、`@Cacheable` 本质都是 Around 通知，所以它们都受「必须走代理」这一约束。
- `Advisor` 是 Spring 内部流转单位：自动代理创建器拿到的是 Advisor 列表，不是 Advice 列表。

## 事务实现原理

```mermaid
sequenceDiagram
    participant B as 业务代码
    participant P as 事务代理
    participant TI as TransactionInterceptor
    participant TM as PlatformTransactionManager
    participant DS as DataSource

    B->>P: orderService.createOrder()
    P->>TI: 拦截（Around 通知）
    TI->>TM: getTransaction(事务定义)
    TM->>TM: 检查 ThreadLocal 是否已有事务
    alt 无事务
        TM->>DS: getConnection()
        TM->>DS: setAutoCommit(false)
    else 已有事务
        TM->>TM: 按传播行为决定复用 / 挂起 / 新建
    end
    TM-->>TI: 返回 TransactionStatus
    TI->>B: proceed() 执行业务方法
    alt 成功
        TI->>TM: commit(status)
        TM->>DS: commit()
    else 抛异常
        TI->>TM: rollback(status)
        TM->>DS: rollback()
    end
    TM->>DS: 归还连接，清理 ThreadLocal
    TM-->>B: 返回结果或抛出异常
```

图解说明：

- 事务是**AOP 的一个具体应用**：`@EnableTransactionManagement` 注册 `TransactionInterceptor`，它是一个 `MethodInterceptor`（Around 通知）。
- 事务的载体是 `ThreadLocal`：连接绑定在当前线程上，所以**同一线程内**的多个 DAO 操作能共用一个事务；跨线程（`@Async`）就不在一个事务里了。
- 传播行为在 `getTransaction()` 里决定：REQUIRED 复用已有事务，REQUIRES_NEW 挂起当前事务新建一个，NESTED 用 savepoint 做嵌套。
- 「只对 RuntimeException 和 Error 回滚」是默认规则，**受检异常默认不回滚**——这是最常见的事务坑。

```text
事务传播行为速查（同一线程内）

  REQUIRED（默认）    有事务就加入，没有就新建
                      → 99% 的场景用它

  REQUIRES_NEW        总是新建事务，把当前事务挂起
                      → 日志、审计等「无论主流程成败都要落库」的场景
                      → 注意：会占用第二个数据库连接，连接池小会死锁

  NESTED              在当前事务里开 savepoint
                      → 子流程失败只回滚到 savepoint，外层继续
                      → 部分数据库/驱动不支持

  SUPPORTS            有就加入，没有就非事务执行

  NOT_SUPPORTED       挂起当前事务，非事务执行
                      → 耗时查询，避免长事务

  MANDATORY           必须有事务，没有就抛异常
                      → 用于强制「必须在事务里被调用」的方法

  NEVER               必须没有事务，有就抛异常

事务失效的四种典型情况
  ① 自调用（this.method()）不经过代理
  ② 抛的是受检异常且没配 rollbackFor
  ③ 异常被 catch 吞掉了，代理拿不到异常
  ④ 类没被 Spring 管理（没加 @Service 等注解）
```

图解说明：

- `REQUIRES_NEW` 的「第二个连接」是最隐蔽的风险：连接池大小不够时，内外层事务互相等连接就会死锁。
- 「事务失效四种情况」是生产事故的高频来源，其中**自调用**和**异常被吞**最常见。
- `NESTED` 依赖数据库的 savepoint，实现上比 `REQUIRES_NEW` 轻量，但不是所有场景都可用。
- 排查事务问题先问一句：「这个方法到底有没有走代理？」，用调试看 `this` 是原始对象还是代理对象即可确认。

## 常用扩展点

```mermaid
mindmap
  root((Spring 扩展点))
    容器级
      ApplicationContextInitializer
      EnvironmentPostProcessor
      BeanFactoryPostProcessor
      BeanDefinitionRegistryPostProcessor
    Bean 级
      BeanPostProcessor
      InstantiationAwareBeanPostProcessor
      SmartInstantiationAwareBeanPostProcessor
      Aware 接口族
      InitializingBean
      DisposableBean
      FactoryBean
    配置解析级
      ImportSelector
      ImportBeanDefinitionRegistrar
      Condition OnConditional
    事件级
      ApplicationListener
      ApplicationEventPublisher
      ApplicationEventMulticaster
    启动回调
      CommandLineRunner
      ApplicationRunner
      SmartInitializingSingleton
```

图解说明：

- 扩展点按「介入时机」分类，越早的扩展点越能改变结构，越晚的只能改变行为。
- **`BeanDefinitionRegistryPostProcessor`** 是最强大也最危险的扩展点：它能新增 BeanDefinition，MyBatis 的 Mapper 扫描、Spring 的 `@Configuration` 解析都靠它。
- `FactoryBean` 常被误解：它造的是 `getObject()` 返回的那个对象，不是它自己。`&beanName` 才能拿到 FactoryBean 本身。
- 事件机制是解耦利器：容器启动完成（`ContextRefreshedEvent`）、ApplicationReadyEvent 都是常见的事件挂载点。

| 扩展点 | 时机 | 典型用途 | 注意 |
|---|---|---|---|
| ApplicationContextInitializer | 容器 refresh 之前 | 修改 Environment、注册 BeanDefinition | Spring Cloud 常用 |
| BeanFactoryPostProcessor | BeanDefinition 加载完，Bean 未实例化 | 修改 Bean 定义、解析占位符 | 不能拿 Bean 实例 |
| BeanDefinitionRegistryPostProcessor | BFPP 之前 | 动态注册 BeanDefinition | MyBatis Mapper 扫描 |
| BeanPostProcessor | 每个 Bean 初始化前后 | AOP、属性注入、注解处理 | 必须早于普通 Bean 注册 |
| Aware 接口族 | 属性填充后 | 拿到容器资源 | 依赖注入的补充手段 |
| InitializingBean | 初始化阶段 | 属性初始化后的校验或启动动作 | 与 `@PostConstruct` 二选一 |
| FactoryBean | getBean 时 | 复杂对象的创建逻辑 | 取自身要加 `&` |
| ImportSelector / Registrar | 配置解析时 | 条件装配、批量注册 | 自动配置的核心机制 |
| ApplicationListener | 事件发布时 | 启动后动作、配置刷新 | 注意事件同步/异步 |
| CommandLineRunner | 容器就绪后 | 启动自检、预热数据 | 异常会导致启动失败 |

图解说明：

- 「注意」这一列是踩坑点：比如 BFPP 里 `getBean()` 会导致 Bean 提前实例化，破坏正常的生命周期顺序。
- `@PostConstruct` vs `InitializingBean.afterPropertiesSet` vs `init-method`：功能重叠，优先用注解（解耦），需要 Spring 接口时才用 InitializingBean。
- 多个 BPP 之间有**顺序问题**：实现 `Ordered` 或用 `@Order` 控制，否则行为不可预测。
- 自动配置（Spring Boot starter）的核心就是 `ImportSelector` / `ImportBeanDefinitionRegistrar` + `@Conditional` 条件装配。

## 常见误区

- **「读源码要通读」**：Spring 源码量级不适合通读，带着具体问题找锚点才是正路。
- **「Bean 生命周期就是实例化-初始化-销毁」**：中间还有 Aware、BPP 前后置、循环依赖提前暴露，忽略这些会误判很多行为。
- **「加了 @Transactional 就有事务」**：必须经过代理、异常类型要对、不能被吞、类要被容器管理。
- **「三级缓存是为了存对象」**：三级的价值在于延迟创建代理，二级才保证唯一早期引用。
- **「CGLIB 比 JDK 动态代理好」**：JDK 代理只能代理接口，CGLIB 不能代理 final 方法，各有约束，按场景选。

## 相关笔记

- [mybatis源码分析](mybatis-source-code-analysis.md)
- [微服务框架](../microservices/microservices-framework.md)
- [设计原则](../software-architecture/design-principles.md)
- [分布式实践](../distributed-architecture/distributed-practice.md)
