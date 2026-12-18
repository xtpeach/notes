---
title: Spring<Framework>
notebook: 专业技能
section: Java-Spring
source: OneNote 本地全文索引导出
---

# Spring<Framework>

> **一句话**：Spring 是一套「模块化、非侵入式」的企业级基础设施——用 IoC 容器装配 POJO，用 AOP 透明地加事务与横切逻辑，其余能力按需引入。

Spring<Framework>

Download

--------------------------------------------------------------------------------

http://repo.spring.io/release/org/springframework/

->|

|*-dist 所有的 jar 包

|*-docs 所有格式的文档

|*-schema 配置文件里面的 xsd

Overview of Spring Framework

--------------------------------------------------------------------------------

The Spring Framework is a lightweight solution and a potential one-stop-shop for building your enterprise-ready applications. However, Spring is modular, allowing you to use only those parts that you need, without having to bring in the rest. You can use the IoC container, with any web framework on top, but you can also use only the Hibernate integration code or the JDBC abstraction layer. The Spring Framework supports declarative transaction management, remote access to your logic through RMI or web services, and various options for persisting your data. It offers a full-featured MVC framework, and enables you to integrate AOP transparently into your software.

Spring 框架是一个轻量级解决方案，也是有能力做到一站式创建你的企业级应用。然而，Spring 却是模块化的，允许你只用其中一些你需要的部分，而不需要全部都用上。你可以在任何 web 框架上，使用 IoC（Inversion of Control） 容器，也可以只使用 Hibernate 整合代码，或者 JDBC 的抽象层。Spring 框架支持声明性事务管理，通过 RMI（Remote Method Invocation：程方法调用） 或 Web 服务远程访问你的逻辑，并且还支持各种选择来持久化你的数据。它还提供功能齐全的 MVC 框架，并且使你能够将 AOP（aspect-oriented programming：面向方面的程序设计） 透明地集成到你的软件中。

Spring is designed to be non-intrusive, meaning that your domain logic code generally has no dependencies on the framework itself. In your integration layer (such as the data access layer), some dependencies on the data access technology and the Spring libraries will exist. However, it should be easy to isolate these dependencies from the rest of your code base.

Spring 被设计成非侵入式的，这意味着你所写的逻辑代码大体上不依赖于框架本身。在你的集成层（例如，数据访问层），数据访问技术和 Spring 库的依赖性将存在。但是，应该很容易将这些依赖与代码库的其余部分隔离开来。

Getting Started with Spring

--------------------------------------------------------------------------------

This reference guide provides detailed information about the Spring Framework. It provides comprehensive documentation for all features, as well as some background about the underlying concepts (such as "Dependency Injection") that Spring has embraced.

这本参考指南提供了关于 Spring 框架的详细信息。它为全部特征提供了易于理解的文档，以及一些 Spring 基本概念（例如，依赖注入）。

If you are just getting started with Spring, you may want to begin using the Spring Framework by creating a Spring Boot based application. Spring Boot provides a quick (and opinionated) way to create a production-ready Spring based application. It is based on the Spring Framework, favors convention over configuration, and is designed to get you up and running as quickly as possible.

如果你刚开始接触 Spring，你或许想要通过创建一个基于 Spring Boot 的应用来使用 Spring 框架。Spring Boot 提供一个快捷的（约定俗成）的方式来创建一个生产就绪的基于 Spring 的基础应用。这是基于 Spring 框架，约定优于配置，并且设计成尽可能快的让你能够上手并启动项目。

You can use start.spring.io to generate a basic project or follow one of the "Getting Started" guides like the Getting Started Building a RESTful Web Service one. As well as being easier to digest, these guides are very task focused, and most of them are based on Spring Boot. They also cover other projects from the Spring portfolio that you might want to consider when solving a particular problem.

你可以使用 start.spring.io 来创建一个基础项目或者遵从一个“入门”指南，比如开始建设的一个服务网站。除了更容易消化外，这些指南是非常注重任务的，而且大多数都是基于 Spring Boot 的。它们还涵盖了在解决特定问题时可能需要考虑的 Spring 其他项目。

Introduction to the Spring Framework

--------------------------------------------------------------------------------

The Spring Framework is a Java platform that provides comprehensive infrastructure support for developing Java applications. Spring handles the infrastructure so you can focus on your application.

Spring 框架是一个 Java 平台，提供易于理解的基础构建来支持创建 Java 应用。Spring 解决基础设施，让你能够专注于你的应用。

Spring enables you to build applications from "plain old Java objects" (POJOs) and to apply enterprise services non-invasively to POJOs. This capability applies to the Java SE programming model and to full and partial Java EE.

Spring 使得你可以用“普通 java 对象”构建应用，也可以应用企业服务的非侵入式来创建普通 java 对象。这适用于标准 java 程序模型，也适用于完整的或是部分的 java 企业级应用开发。

Examples of how you, as an application developer, can benefit from the Spring platform:

·Make a Java method execute in a database transaction without having to deal with transaction APIs.

·Make a local Java method an HTTP endpoint without having to deal with the Servlet API.

·Make a local Java method a message handler without having to deal with the JMS API.

·Make a local Java method a management operation without having to deal with the JMX API.

举一些例子来说明，作为一个应用开发者，你如何从 Spring 平台收益：

·使得一个 Java 方法在执行数据库事务的时候不需要去处理事务的 API 调用。

·使得本地的一个 Java 方法的 HTTP 端点不用处理 Servlet API 调用。

·使得一个本地的 Java 方法处理一个消息时不需要去处理 JMS API 调用。

·使得一个本地的 Java 方法管理一个操作时不需要去处理 JMX API 调用。

Dependency Injection and Inversion of Control

--------------------------------------------------------------------------------

A Java application — a loose term that runs the gamut from constrained, embedded applications to n-tier, server-side enterprise applications — typically consists of objects that collaborate to form the application proper. Thus the objects in an application have dependencies on each other.

Java应用程序 - 一个宽松的术语，其运行范围从受限的嵌入式应用程序到n层，服务器端企业应用程序 - 通常由协作形成应用程序的对象组成。 因此，在一个应用程序中的对象具有关于彼此的依赖性。

Although the Java platform provides a wealth of application development functionality, it lacks the means to organize the basic building blocks into a coherent whole, leaving that task to architects and developers. Although you can use design patterns such as Factory, Abstract Factory, Builder, Decorator, and Service Locator to compose the various classes and object instances that make up an application, these patterns are simply that: best practices given a name, with a description of what the pattern does, where to apply it, the problems it addresses, and so forth. Patterns are formalized best practices that you must implement yourself in your application.

尽管 Java 平台提供了丰富的应用程序开发功能，但它缺乏将基本构建块组织成一个整体的手段，将该任务留给架构师和开发人员。虽然可以使用设计模式，例如工厂，抽象工厂，建筑模式，装饰器和服务定位器等设计模式来组成构成应用程序的各种类和对象实例，这些模式是:最佳实践给出一个名字，有什么模式的描述，如何应用它，它解决的问题,等等。 模式是形式化的最佳实践，你必须在应用程序中实现自己。

The Spring Framework Inversion of Control (IoC) component addresses this concern by providing a formalized means of composing disparate components into a fully working application ready for use. The Spring Framework codifies formalized design patterns as first-class objects that you can integrate into your own application(s). Numerous organizations and institutions use the Spring Framework in this manner to engineer robust, maintainable applications.

Spring 框架控制反转（IoC）组件通过提供一种形式化的手段将不同的组件组成一个完全可用的应用程序来解决这个问题。 Spring 框架将形式化的设计模式编译为可以集成到自己的应用程序中的第一类对象。 许多组织和机构以这种方式使用 Spring 框架来设计强大的，可维护的应用程序。（就是将各种设计模式融合到框架中，而开发人员只需要关注自己的逻辑，在不知不觉中就已经用到了最佳的设计模式，自己的代码也得以健壮）

Background

------------------------------------------------------------------------------

"The question is, what aspect of control are [they] inverting?" Martin Fowler posed this question about Inversion of Control (IoC) on his site in 2004. Fowler suggested renaming the principle to make it more self-explanatory and came up with Dependency Injection.

“现在的问题是，什么方面的控制是（它们）正在反转的？”Martin Fowler 在2004年他的网站上提出了关于反转控制（IoC）的问题。Fowler 建议重命名这个原则，使其更加一目了然，并提出了“依赖注入”。

### 容器启动流程（从 new ApplicationContext 到 Bean 可用）

```mermaid
flowchart TD
    A[new ApplicationContext<br/>传入配置源] --> B[创建 BeanFactory<br/>DefaultListableBeanFactory]
    B --> C[BeanDefinitionReader<br/>解析 XML / 注解 / 配置类]
    C --> D[registerBeanDefinition<br/>图纸全部入库]
    D --> E[refresh 刷新容器]
    E --> F[BeanFactoryPostProcessor<br/>加工图纸：占位符 / @Configuration 解析]
    F --> G[注册 BeanPostProcessor]
    G --> H[实例化非懒加载单例]
    H --> I[实例化 → 注入 → Aware<br/>→ init 回调 → BPP 后置处理]
    I --> J[容器就绪：单例缓存随取随用]
    J --> K[close / ShutdownHook<br/>执行销毁回调]
```

图解说明：

- 前四步只做「读图纸」，此时一个对象都还没 `new`——所以容器能先做依赖分析与条件过滤。
- `refresh()` 是容器启动的真正入口，里面集中了「加工图纸 → 注册 BPP → 批量生产单例」三大动作。
- 销毁回调只在容器被正常关闭时执行；不注册 `registerShutdownHook()` 的话，进程被杀时销毁逻辑不会跑。

### Bean 生命周期（单例 Bean 的 10 个观察点）

```mermaid
sequenceDiagram
    participant F as BeanFactory
    participant B as Bean
    participant P as BeanPostProcessor
    Note over F,B: 1 实例化
    F->>B: 反射调用构造器 / 工厂方法
    Note over F,B: 2 属性赋值
    F->>B: populateBean（@Autowired / @Value / <property>）
    Note over F,B: 3 Aware 回调
    F->>B: setBeanName / setBeanFactory / setApplicationContext
    Note over F,P: 4 初始化前
    F->>P: postProcessBeforeInitialization
    Note over F,B: 5 初始化
    F->>B: @PostConstruct → afterPropertiesSet → init-method
    Note over F,P: 6 初始化后
    F->>P: postProcessAfterInitialization（AOP 代理在此生成）
    Note over F,B: 7 使用中
    Note over F,B: 8 容器关闭
    F->>B: @PreDestroy → destroy() → destroy-method
```

图解说明：

- 「实例化 → 属性赋值 → 初始化 → 销毁」是四大阶段，**Aware 与两个后置处理都挤在初始化前后**。
- AOP 代理在 `postProcessAfterInitialization` 之后生成，所以注入到别处的引用拿到的是代理而不是原始对象。
- 初始化回调三套机制并存时顺序固定：注解 → 接口 → XML/`@Bean(initMethod)`；销毁按同样顺序的「注解 → 接口 → destroy-method」执行。

### IoC 思想与 DI 实现的关系

```mermaid
flowchart LR
    A[IoC 控制反转<br/>思想：控制权交给容器] --> B[DI 依赖注入<br/>实现手段]
    B --> B1[构造器注入]
    B --> B2[Setter / 字段注入]
    B --> B3[工厂方法注入]
    A --> C[容器负责：创建 / 装配 / 生命周期]
    C --> D[业务代码只声明：我需要什么]
    D --> E[解耦 + 可测试 + 便于替换实现]
```

图解说明：

- **IoC 是思想，DI 是落地方式**：Fowler 之所以建议改名，就是因为「依赖注入」更自解释——说清了「谁把什么交给了谁」。
- 三种注入方式里，官方推荐构造器注入（依赖不可变、对象创建即完整、便于单测）。
- 收益集中在最后一点：业务代码不再 `new` 依赖，所以换实现、造 mock 都只需要改配置。

Framework Modules

------------------------------------------------------------------------------

The Spring Framework consists of features organized into about 20 modules. These modules are grouped into Core Container, Data Access/Integration, Web, AOP (Aspect Oriented Programming), Instrumentation, Messaging, and Test, as shown in the following diagram.

Spring 框架由大约20个功能模块组成。这些模块分为核心容器，数据访问/集成，Web，AOP（面向方面的编程），仪器，消息传递和测试：

The following sections list the available modules for each feature along with their artifact names and the topics they cover. Artifact names correlate to artifact IDs used in Dependency Management tools.

以下列出了每个功能可用的功能模块及其构件名称，以及涵盖的主题。构建名称与构件关联id用于管理工具的依赖。

### Spring 全家桶模块脑图（原文那张模块图的文字版）

```mermaid
mindmap
  root((Spring Framework 约20个模块))
    Core Container
      spring-core 核心工具
      spring-beans BeanFactory / DI
      spring-context ApplicationContext
      spring-context-support 第三方集成
      spring-expression SpEL
    AOP and Instrumentation
      spring-aop 代理式 AOP
      spring-aspects AspectJ 集成
      spring-instrument 类增强
      spring-instrument-tomcat
    Messaging
      spring-messaging Message / Channel
    Data Access / Integration
      spring-jdbc JDBC 抽象
      spring-tx 事务管理
      spring-orm JPA / Hibernate 集成
      spring-oxm 对象 XML 映射
      spring-jms 消息
    Web
      spring-web 基础 web 支持
      spring-webmvc MVC + REST
      spring-websocket WebSocket / STOMP
      spring-webmvc-portlet 已弃用
    Test
      spring-test JUnit / TestNG 支持
```

图解说明：

- 六大分组里，只有 **Core Container** 是必须的，其余都可以按需引入——这就是「模块化」的实际含义。
- `spring-core` / `spring-beans` 是地基（IoC），`spring-context` 在其上叠出 ApplicationContext，再往上才是 web、orm、test。
- 模块名和 artifactId 一一对应（`spring-webmvc` 就是那个 jar），所以看依赖树就能知道引入了哪些能力。

### 模块之间的依赖方向（谁压在谁上面）

```mermaid
flowchart TD
    CORE[spring-core<br/>基础工具类] --> BEANS[spring-beans<br/>BeanFactory / DI]
    BEANS --> CTX[spring-context<br/>ApplicationContext]
    EXPR[spring-expression<br/>SpEL] --> CTX
    CTX --> AOP[spring-aop / spring-aspects]
    CTX --> DAO[spring-jdbc / spring-tx / spring-orm / spring-oxm / spring-jms]
    CTX --> WEB[spring-web]
    WEB --> MVC[spring-webmvc / spring-websocket]
    CTX --> MSG[spring-messaging]
    CTX --> TEST[spring-test]
```

图解说明：

- 依赖是**单向的**：越靠上越具体，越靠下越基础。上层模块可以独立选用，但下层模块被上层间接传递引入。
- `spring-core` 是所有模块的公共底座（也是唯一强制依赖日志的地方），所以任何 Spring 应用都会带上它。
- 想只做依赖注入而不碰 Web：引 `spring-context` 就够了，它会自动带来 core / beans / expression。

### 核心容器内部协作

```text
spring-core  ──► 工具基础（资源加载、类型转换、反射工具）
     │
spring-beans ──► BeanFactory / BeanDefinition / DI 实现
     │              └─ DefaultListableBeanFactory：图纸仓库 + 三级缓存
     ▼
spring-context ─► ApplicationContext = BeanFactory + 企业级能力
                    ├─ ApplicationEventPublisher  事件
                    ├─ MessageSource              国际化
                    ├─ ResourceLoader             统一资源定位
                    └─ Environment                环境与属性
```

图解说明：

- 三层各司其职：core 提供工具，beans 提供「图纸 + 生产」，context 提供「面向开发者的完整外壳」。
- 日常代码几乎只接触 `ApplicationContext`；`BeanFactory` 主要出现在源码和需要极简容器的场景。
- 一句话记忆：**BeanFactory 是引擎，ApplicationContext 是整辆车。**

Core Container

------------------------------------------------------------------------------

The Core Container consists of the spring-core, spring-beans, spring-context, springcontext-support, and spring-expression (Spring Expression Language) modules.

核心容器由 spring-core，spring-beans，spring-context，spring-context-support 和 spring-expression（Spring Expression Language）模块组成。

The spring-core and spring-beans modules provide the fundamental parts of the framework, including the IoC and Dependency Injection features. The BeanFactory is a sophisticated implementation of the factory pattern. It removes the need for programmatic singletons and allows you to decouple the configuration and specification of dependencies from your actual program logic.

spring-core 和 spring-beans 模块提供了框架的基本部分，包括 IoC 和依赖注入。BeanFactory 是一个复杂的工厂模式的实现。它消除了编程单例的需要（程序员不必对单例亲历亲为），并允许你从实际的程序逻辑中分离依赖性的配置和规范。

The Context (spring-context) module builds on the solid base provided by the Core and Beans modules: it is a means to access objects in a framework-style manner that is similar to a JNDI registry. The Context module inherits its features from the Beans module and adds support for internationalization (using, for example, resource bundles), event propagation, resource loading, and the transparent creation of contexts by, for example, a Servlet container. The Context module also supports Java EE features such as EJB, JMX, and basic remoting. The ApplicationContext interface is the focal point of the Context module. spring-context-support provides support for integrating common third-party libraries into a Spring application context for caching (EhCache, Guava, JCache), mailing (JavaMail), scheduling (CommonJ, Quartz) and template engines (FreeMarker, JasperReports, Velocity).

Context（spring-context）模块建立在 Core 和 Beans 模块提供的实体基础之上：它是一种以类似于 JNDI 注册表的框架样式方式访问对象的手段。Context 模块从 Beans 模块继承其特性，并增加了对国际化（例如使用资源束），事件传播，资源加载以及通过例如 Servlet 容器的透明创建上下文的支持。Context 模块还支持 Java EE 功能，如 EJB ，JMX 和基本远程处理。ApplicationContext 接口是 Context 模块的焦点。spring-context-support 提供支持将常见的第三方库集成到 Spring 应用程序上下文中，特别是用于缓存（EhCache，JCache）和调度（CommonJ，Quartz）。

The spring-expression module provides a powerful Expression Language for querying and manipulating an object graph at runtime. It is an extension of the unified expression language (unified EL) as specified in the JSP 2.1 specification. The language supports setting and getting property values, property assignment, method invocation, accessing the content of arrays, collections and indexers,logical and arithmetic operators, named variables, and retrieval of objects by name from Spring’s IoC container. It also supports list projection and selection as well as common list aggregations.

spring-expression 模块提供了一个强大的表达语言，用于在运行时查询和操作对象图。它是 JSP 2.1 规范中规定的统一表达式语言（统一 EL）的扩展。该语言支持设置和获取属性值，属性赋值，方法调用，访问数组的内容，集合和索引器，逻辑和算数运算符，命名变量，以及通过 Spring IoC 容器中的名称检索对象。它还支持列表投影和选择以及公共列表聚合。

AOP and Instrumentation

------------------------------------------------------------------------------

The spring-aop module provides an AOP Alliance-compliant aspect-oriented programming implementation allowing you to define, for example, method interceptors and pointcuts to cleanly decouple code that implements functionality that should be separated. Using source-level metadata functionality, you can also incorporate behavioral information into your code, in a manner similar to that of .NET attributes.

spring-aop 模块提供了一个符合 AOP Alliance-compliant 的面向方向的编程实现，允许你定义例如方法拦截器和切入点来干净地解耦实现应该分离的代码。使用源代码级元数据功能，你还可以以类似于 .NET 属性的方式将行为信息合并到代码中。

The separate spring-aspects module provides integration with AspectJ.

单独的 spring-aspects 模块提供与 AspectJ 的集成。

The spring-instrument module provides class instrumentation support and classloader implementations to be used in certain application servers. The spring-instrument-tomcat module contains Spring’s instrumentation agent for Tomcat.

spring-instrument-tomcat 模块提供仪器支持和类加载器实现以在某些应用服务器中使用。spring-instrument-tomcat 模块包含 Spring 的  Tomcat 的工具代理。

Messaging

------------------------------------------------------------------------------

Spring Framework 4 includes a spring-messaging module with key abstractions from the Spring Integration project such as Message, MessageChannel, MessageHandler, and others to serve as a foundation for messaging-based applications. The module also includes a set of annotations for mapping messages to methods, similar to the Spring MVC annotation based programming model.

Spring Framework 4 包括一个 Spring 消息传递模块，从 Spring 集成项目中抽象出来，比如 Message，MessageChannel，MessageHandler 及其他用来提供基于消息的基础服务。用作基于消息传递的应用程序的基础。该模块还包括一组用于将消息映射到方法的注解，类似于基于 Spring MVC 注解的编程模型。

Data Access/Integration

------------------------------------------------------------------------------

The Data Access/Integration layer consists of the JDBC, ORM, OXM, JMS, and Transaction modules.

数据访问/集成层由JDBC，ORM，OXM，JMS 和 Transaction 模块组成。

The spring-jdbc module provides a JDBC-abstraction layer that removes the need to do tedious JDBC coding and parsing of database-vendor specific error codes.

spring-jdbc 模块提供了一个 JDBC 抽象层，消除了对繁琐的 JDBC 编码和解析数据库供应商特定的错误代码的需要。

The spring-tx module supports programmatic and declarative transaction management for classes that implement special interfaces and for all your POJOs (Plain Old Java Objects).

spring-tx 模块支持实现特殊接口的类以及所有 POJO （普通 Java 对象）的编程和声明事务管理。

The spring-orm module provides integration layers for popular object-relational mapping APIs, including JPA, JDO, and Hibernate. Using the spring-orm module you can use all of these O/Rmapping frameworks in combination with all of the other features Spring offers, such as the simple declarative transaction management feature mentioned previously.

spring-orm 模块为流行的对象关系映射 API 提供集成层，包括 JPA 和 Hibernate。使用 spring-orm 模块，你可以使用这些 O/R 映射框架结合 Spring 提供的所有其他功能，例如前面提到的简单声明式事务管理功能。

The spring-oxm module provides an abstraction layer that supports Object/XML mapping implementations such as JAXB, Castor, XMLBeans, JiBX and XStream.

spring-oxm 模块提供了一个支持对象/XML 映射实现的抽象层，例如 JAXB，Castor，JiBX 和 Xstream。

The spring-jms module (Java Messaging Service) contains features for producing and consuming messages. Since Spring Framework 4.1, it provides integration with the spring-messaging module.

spring-jms 模块（Java 消息服务）包含用于生成和使用消息的功能。从Spring Framework 4.1开始，它提供了与 spring-messaging 模块的集成。

Web

------------------------------------------------------------------------------

The Web layer consists of the spring-web, spring-webmvc, spring-websocket, and springwebmvc-portlet modules.

Web 层由 spring-web，spring-webmvc，spring-websocket 和 springwebmvc-protlet 模块组成。

The spring-web module provides basic web-oriented integration features such as multipart file upload functionality and the initialization of the IoC container using Servlet listeners and a web-oriented application context. It also contains an HTTP client and the web-related parts of Spring’s remoting support.

spring-web 模块提供了基本的面向 Web 的集成功能，例如多部分文件上传功能和使用 Servlet 侦听器和面向 Web 的应用程序上下文来初始化 IoC 的容器。它还包含一个 HTTP 客户端和 Web 的相关部分的 Spring 的远程支持。

The spring-webmvc module (also known as the Web-Servlet module) contains Spring’s modelview-controller (MVC) and REST Web Services implementation for web applications. Spring’s MVC framework provides a clean separation between domain model code and web forms and integrates with all of the other features of the Spring Framework.

spring-webmvc 模块（也称为 Web-Servlet 模块）包含用于 Web 应用程序的 Spring 的模型视图控制器（MVC）和REST Web 服务实现。Spring 的 MVC 框架提供了 domain model（领域模型）代码和 Web 表单之间的清晰分离，并且集成了 Spring Framework 所有的其他功能。

The spring-webmvc-portlet module (also known as the Web-Portlet module) provides the MVC implementation to be used in a Portlet environment and mirrors the functionality of the Servlet-based spring-webmvc module.

Spring-webmvc-protlet 模块（也称为 Web Portlet 模块）提供了在用户组件环境中使用的 MVC 实现，并反映了基于 Servlet 的 Spring-webmvc 模块的功能。

Test

------------------------------------------------------------------------------

The spring-test module supports the unit testing and integration testing of Spring components with JUnit or TestNG. It provides consistent loading of Spring ApplicationContexts and caching of those contexts. It also provides mock objects that you can use to test your code in isolation.

spring-test 模块支持使用 Junit 或 testNG 对 Spring 组件进行单元测试和集成测试。它提供了 SpringApplicationContexts 的一致加载和这些上下文的缓存。它还提供了 mock objects（模拟对象），你可以使用它来单独测试你的代码。

Usage scenarios

------------------------------------------------------------------------------

The building blocks described previously make Spring a logical choice in many scenarios, from embedded applications that run on resource-constrained devices to full-fledged enterprise applications that use Spring’s transaction management functionality and web framework integration.

之前描述的构建块使 Spring 成为许多场景中的逻辑（也就是下意识的合理的 ）选择，从资源受限的嵌入式程序到成熟的企业应用程序都可以使用 Spring 事务管理功能和 web 框架集成。

### 典型全功能 Spring Web 应用的分层

```mermaid
flowchart TD
    C[浏览器 / 客户端] --> WEB[Web 层<br/>DispatcherServlet + Controller]
    WEB -->|表单参数绑定 / 校验| SVC[业务层 POJO<br/>@Service 事务边界在这里]
    SVC --> DAO[数据访问层<br/>DAO / Repository]
    DAO --> ORM[ORM 映射<br/>Hibernate / JPA / MyBatis]
    ORM --> DB[(数据库)]
    SVC -.AOP 织入.-> TX[声明式事务<br/>spring-tx]
    SVC -.AOP 织入.-> LOG[日志 / 权限 / 监控]
    WEB -.-> INFRA[基础设施 Bean<br/>DataSource / SessionFactory / MQ]
```

图解说明：

- 每一层都是**普通 POJO**，由 IoC 容器装配；层与层之间只通过接口依赖，不直接 `new` 下层实现。
- **事务边界通常划在业务层**：一个 Service 方法对应一个事务，DAO 层不再自己开事务。
- 校验、日志、权限这些横切逻辑不写在业务代码里，而是通过 AOP 或 Spring 的校验抽象统一织入。

### 三种典型使用场景对比

```text
① 完整 Spring Web 应用
   spring-webmvc + spring-tx + spring-orm + IoC
   → 从请求到落库全链路都由 Spring 管理

② Spring 中间层 + 第三方 Web 框架
   Struts / JSF / Tapestry 前端  ──►  WebApplicationContext  ──►  Spring 业务层
   → 前端不动，只把中间层换成 Spring（用它的声明式事务）

③ 远程调用场景
   客户端 ──► Hessian / Rmi / JaxRpc 代理 ──► 服务端 Spring Bean
   → 把本地 POJO 暴露成远程服务，业务代码零改动
```

图解说明：

- 场景①是「全用 Spring」，场景②③体现的是**非侵入性与可组合性**——Spring 不强迫你全盘替换。
- ②的关键是 `WebApplicationContext`：它把 Servlet 环境接进 IoC 容器，让第三方前端也能拿到 Spring 管理的 Bean。
- ③的核心是各种 `*ProxyFactory`：代理把「远程调用」伪装成本地方法调用，业务代码只看到普通接口。

Typical full-fledged Spring web application

------------------------------------------------------------------------------

Spring’s declarative transaction management features make the web application fully transactional, just as it would be if you used EJB container-managed transactions. All your custom business logic can be implemented with simple POJOs and managed by Spring’s IoC container. Additional services include support for sending email and validation that is independent of the web layer, which lets you choose where to execute validation rules. Spring’s ORM support is integrated with JPA, Hibernate and JDO; for example, when using Hibernate, you can continue to use your existing mapping files and standard Hibernate SessionFactory configuration. Form controllers seamlessly integrate the web-layer with the domain model, removing the need for ActionForms or other classes that transform HTTP parameters to values for your domain model.

Spring 的声明式事务管理特性使 Web 应用程序具有完全事务性，就像使用 EJB 容器管理的事务一样。所有的定制业务逻辑可以通过简单的 POJO 实现，并由 Spring 的 IoC 容器管理。其他服务包括独立于 Web 层的发送电子邮件和验证的支持，允许你选择执行验证规则的位置。Spring 的 ORM 支持集成了 JPA 和 Hibernate SessionFactory 配置。表单控制器将 Web 层与域模型无缝集成，从而无需使用 ActionForms 或其他将 HTTP 参数转换为域模型值得类。（注：也就是这些参数无须单独创建 POJO 来表达）

Spring中间层使用第三方Web框架

------------------------------------------------------------------------------

Sometimes circumstances do not allow you to completely switch to a different framework. The Spring Framework does not force you to use everything within it; it is not an all-or-nothing solution. Existing front-ends built with Struts, Tapestry, JSF or other UI frameworks can be integrated with a Springbased middle-tier, which allows you to use Spring transaction features. You simply need to wire up your business logic using an ApplicationContext and use a WebApplicationContext to integrate your web layer.

有时情况不允许你完全切换到一个不同的框架。Spring 框架不强迫你使用它的一切；它不是一个全有或全无的解决方案。使用 Struts，Tapestry，JSF 或其他 UI 框架构建的现有前端可以与基于 Spring 的中间层集成，它允许你使用 Spring 事务功能。你只需要使用 ApplicationContext 连接你的业务逻辑，并使用 WebApplicationContext 来集成你的 Web 层。

Remoting usage scenario

------------------------------------------------------------------------------

When you need to access existing code through web services, you can use Spring’s Hessian-, Burlap-, Rmi- or JaxRpcProxyFactory classes. Enabling remote access to existing applications is not difficult.

当你需要通过 Web 服务访问现有代码时，可以使用 Spring 的 Hessian-，Rmi- 或 JaxRpcProxyFactory 类。启用对现有应用程序的远程访问并不困难。

EJBs - Wrapping existing POJOs

------------------------------------------------------------------------------

The Spring Framework also provides an access and abstraction layer for Enterprise JavaBeans, enabling you to reuse your existing POJOs and wrap them in stateless session beans for use in scalable, fail-safe web applications that might need declarative security.

Spring Framework 还为 Enterprise JavaBeans 提供了一个访问和抽象层，使你可以重用现有的POJOs，并将其封装在无状态会话 bean 中，以用于可能需要声明性、安全性的扩展即有安全故障的 Web 应用程序中。

Dependency Management and Naming Conventions

------------------------------------------------------------------------------

Dependency management and dependency injection are different things. To get those nice features of Spring into your application (like dependency injection) you need to assemble all the libraries needed (jar files) and get them onto your classpath at runtime, and possibly at compile time. These dependencies are not virtual components that are injected, but physical resources in a file system (typically). The process of dependency management involves locating those resources, storing them and adding them to classpaths. Dependencies can be direct (e.g. my application depends on Spring at runtime), or indirect (e.g. my application depends on commons-dbcp which depends on commons-pool). The indirect dependencies are also known as "transitive" and it is those dependencies that are hardest to identify and manage.

依赖管理和依赖注入是不同的。为了让 Spring 的这些不错的功能运用到应用程序中（比如依赖注入），你需要导入所有需要的库（jar 文件），并且在编译、运行的时候它们放到你的类路径中。这些依赖关系不是注入的虚拟组件，而是文件系统中的物理资源（通常）。依赖关系管理的过程包括定位这些资源，存储它们并将它们添加到类路径。依赖可以是直接的（例如我的应用程序依赖于 Spring 在运行时）或间接（例如我的应用程序依赖于 commons-dbcp，这取决于 commons-pool）。间接依赖性也称为“传递性”，它是那些最难识别和管理的依赖性。

If you are going to use Spring you need to get a copy of the jar libraries that comprise the pieces of Spring that you need. To make this easier Spring is packaged as a set of modules that separate the dependencies as much as possible, so for example if you don’t want to write a web application you don’t need the spring-web modules. To refer to Spring library modules in this guide we use a shorthand naming convention spring-* or spring-*.jar, where * represents the short name for the module (e.g. spring-core, spring-webmvc, spring-jms, etc.). The actual jar file name that you use is normally the module name concatenated with the version number (e.g. spring-core-4.3.17.RELEASE.jar).

如果你要使用 Spring，你需要得到一个包含你需要的 Spring 的 jar 库的 jar 文件。为了使这个过程更简单，Spring 被打包为一组模块，尽可能地分离依赖，所以加入你不想编写一个 web 应用程序，你不需要 spring-web 模块。为了在本指南中引用 Spring 库模块，我们使用一个简写命名约定 spring - * 或 spring - *.jar，其中 * 表示模块的段名称（例如 spring-core，spring-webmvc，spring-jms 等）。你使用的实际 jar 文件名通常是与版本号链接的模块名（例如 spring-core-4.3.17.jar）。

Each release of the Spring Framework will publish artifacts to the following places:

Spring Framework 的每个版本都会将工程文件发布到以下位置：

Maven Central, which is the default repository that Maven queries, and does not require any special configuration to use. Many of the common libraries that Spring depends on also are available from Maven Central and a large section of the Spring community uses Maven for dependency management, so this is convenient for them. The names of the jars here are in the form spring-*-<version>.jar and the Maven groupId is org.springframework.

·Maven Central，它是 Maven 查询的默认存储库，不需要使用任何特殊配置。Spring 依赖的许多通用库也可以从 Maven Central 获得，Spring 社区的一大部分使用 Maven 进行依赖关系管理，所以这对它们很方便。这里的 jars 的名字是 spring - * - .jar 和 Maven groupId 是 org.springframework。

·In a public Maven repository hosted specifically for Spring. In addition to the final GA releases, this repository also hosts development snapshots and milestones. The jar file names are in the same form as Maven Central, so this is a useful place to get development versions of Spring to use with other libraries deployed in Maven Central. This repository also contains a bundle distribution zip file that contains all Spring jars bundled together for easy download.

在一个专门为 Spring 托管的公共 Maven 仓库中。除了最终 GA 版本，此存储库还托管开发快照和里程碑。jar 文件名的格式与 Maven Central 相同，因此这是一个有用的地方，可以让 Spring 的开发版本与 Maven Central 中部署的其他库一起使用。此存储库还包含捆绑包分发 zip 文件，其中包含捆绑在一起的所有 Spring jar 以便于下载。

So the first thing you need to decide is how to manage your dependencies: we generally recommend the use of an automated system like Maven, Gradle or Ivy, but you can also do it manually by downloading all the jars yourself.

所以你需要决定的第一件事是如何管理你的依赖：我们一般建议使用一个自动化系统，如 Maven，Gradle 或 Ivy，但你也可以手动下载所有的 jar 本身。

### 直接依赖与传递依赖（为什么版本会打架）

```mermaid
flowchart TD
    A[你的应用<br/>my-app] -->|直接依赖| B[spring-context 5.x]
    A -->|直接依赖| C[第三方库 X]
    B -->|传递| D[spring-core]
    B -->|传递| E[spring-beans]
    B -->|传递| F[spring-expression]
    C -->|传递| G[spring-core 4.x ⚠️]
    G -.版本冲突.-> D
    H[spring-framework-bom<br/>import 到 dependencyManagement] -.统一版本.-> B
    H -.统一版本.-> D
    H -.统一版本.-> E
    H -.统一版本.-> F
```

图解说明：

- 你只声明了 `spring-context`，Maven 却会把 `spring-core` / `spring-beans` / `spring-expression` 一起拉进来——这就是**传递依赖**。
- 第三方库可能拖着老版本的 `spring-core`，Maven 的「最短路径优先 / 先声明优先」规则会悄悄选一个版本，于是出现 `NoSuchMethodError`、`ClassNotFoundException`。
- 用 BOM（`spring-framework-bom` + `scope=import`）把所有 Spring 构件钉在同一版本，并且之后引入 Spring 模块**不用再写 `<version>`**。

### 依赖管理 vs 依赖注入（两个常被混淆的概念）

```text
依赖注入（DI）                          依赖管理（Dependency Management）
  对象层面                                构件层面
  「OrderService 需要 OrderDao」          「我的 classpath 上要有 spring-core-5.x.jar」
  由 IoC 容器在运行期注入                 由 Maven/Gradle 在编译期解析
  虚拟组件（对象）                        物理资源（jar 文件）
  解决：业务代码解耦                       解决：版本一致、传递依赖可控
```

图解说明：

- 两者名字像但层次完全不同：DI 发生在**对象与对象之间**，依赖管理发生在**jar 与 jar 之间**。
- 依赖管理不会「注入」任何东西，它只是决定最终往 classpath 里放哪些物理文件。
- 常见组合是：Maven/BOM 管好 jar 版本，IoC 容器管好对象装配，两者互不替代。

GroupId

ArtifactId

Description

org.springframework

spring-aop

Proxy-based AOP support（基于代理的 AOP 支持）

org.springframework

spring-aspects

AspectJ based aspects（基于 AspectJ 的切面）

org.springframework

spring-beans

Beans support, including Groovy（Bean支持，包括 Groovy）

org.springframework

spring-context

Application context runtime, including scheduling and remoting abstractions（应用程序上下文运行时，包括调度和远程抽象）

org.springframework

spring-context-support

Support classes for integrating common third-party libraries into a Spring application context（支持将常见的第三方库集成到 Spring 应用程序上下文中的类）

org.springframework

spring-core

Core utilities, used by many other Spring modules（核心应用程序，由许多其他 Spring 模块使用）

org.springframework

spring-expression

Spring Expression Language (SpEL)

org.springframework

spring-instrument

Instrumentation agent for JVM bootstrapping（JVM 引导的工具代理）

org.springframework

spring-instrument-tomcat

Instrumentation agent for Tomcat（Tomcat 的工具代理）

org.springframework

spring-jdbc

JDBC support package, including DataSource setup and JDBC access support（JDBC 支持包，包括DataSource 设置和 JDBC 访问支持）

org.springframework

spring-jms

JMS support package, including helper classes to send/receive JMS messages（JMS 支持包，包括用于发送和接收 JMS 消息的助手类）

org.springframework

spring-messaging

Support for messaging architectures and protocols（支持消息架构和协议）

org.springframework

spring-orm

Object/Relational Mapping, including JPA and Hibernate support（对象/关系映射，包括 JPA 和 Hibernate 支持）

org.springframework

spring-oxm

Object/XML Mapping（对象/XML 映射）

org.springframework

spring-test

Support for unit testing and integration testing Spring components（支持单元测试和集成测试的 Spring 组件）

org.springframework

spring-tx

Transaction infrastructure, including DAO support and JCA integration（事务基础设施，包括 DAO 支持和集成制定）

org.springframework

spring-web

Foundational web support, including web client and webbased remoting（基础 Web 支持，包括 Web 客户端和基于 Web 的远程处理）

org.springframework

spring-webmvc

HTTP-based Model-ViewController and REST endpoints for Servlet stacks（基于 HTTP 的 servlet 栈模型视图控制器和 REST 端点）

org.springframework

spring-webmvc-portlet

MVC implementation to be used in a Portlet environment（在用户组件环境中使用 MVC 实现）

org.springframework

spring-websocket

WebSocket and SockJS infrastructure, including STOMP messaging support（WebSocket 和 SockJS 实现，包括 STOMP 支持）

Spring Dependencies and Depending on Sprin

------------------------------------------------------------------------------

Although Spring provides integration and support for a huge range of enterprise and other external tools, it intentionally keeps its mandatory dependencies to an absolute minimum: you shouldn’t have to locate and download (even automatically) a large number of jar libraries in order to use Spring for simple use cases. For basic dependency injection there is only one mandatory external dependency, and that is for logging (see below for a more detailed description of logging options).

虽然 Spring 提供了大量对企业和其他外部工具的集成和支持，它有意地将其强制依赖保持在绝对最低限度：你无需查找和下载（甚至自动）大量的 jar 库，以便使用 Spring 的简单用例。对于基于依赖注入，只有一个强制性的外部依赖，这是用于日志记录的（有关日志选项的更详细描述，请参见下文）。

Next we outline the basic steps needed to configure an application that depends on Spring, first with Maven and then with Gradle and finally using Ivy. In all cases, if anything is unclear, refer to the documentation of your dependency management system, or look at some sample code - Spring itself uses Gradle to manage dependencies when it is building, and our samples mostly use Gradle or Maven.

接下来，我们概述配置依赖于 Spring 的应用程序所需的基本步骤，首先使用 Maven，然后使用 Gradle，最后使用 Ivy。在所有情况下，如果有什么不清楚，请参考依赖管理系统的文档，或者查看一些示例代码 - Spring 本身使用 Gradle 在构建时管理依赖关系，我们的示例主要使用 Gradle 或 Maven。

Maven Dependency Management

------------------------------------------------------------------------------

If you are using Maven for dependency management you don’t even need to supply the logging dependency explicitly. For example, to create an application context and use dependency injection to configure an application, your Maven dependencies will look like this:

如果你使用 Maven 进行依赖关系管理，你甚至不需要显示提供日志记录依赖关系。例如，要创建应用程序上下文并使用依赖注入来配置应用程序，你的 Maven 依赖关系将如下所示：

<dependencies>

<dependency>

<groupId>org.springframework</groupId>

<artifactId>spring-context</artifactId>

<version>4.3.17.RELEASE</version>

<scope>runtime</scope>

</dependency>

</dependencies>

That’s it. Note the scope can be declared as runtime if you don’t need to compile against Spring APIs, which is typically the case for basic dependency injection use cases.

就是这样。注意，如果不需要针对 Spring API 进行编译，范围（scope）可以声明为运行时（runtime），这通常是基本依赖注入使用用例。

The example above works with the Maven Central repository. To use the Spring Maven repository (e.g. for milestones or developer snapshots), you need to specify the repository location in your Maven configuration. For full releases:

上面的示例使用 Maven Central 存储库。要使用 Spring Maven 存储库（例如，用于里程碑或开发人员快照），你需要在 Maven 配置中指定存储库位置。完整版本：

<repositories>

<repository>

<id>io.spring.repo.maven.release</id>

<url>http://repo.spring.io/release/</url>

<snapshots><enabled>false</enabled></snapshots>

</repository>

</repositories>

For milestones（里程碑）:

<repositories>

<repository>

<id>io.spring.repo.maven.milestone</id>

<url>http://repo.spring.io/milestone/</url>

<snapshots><enabled>false</enabled></snapshots>

</repository>

</repositories>

And for snapshots（以及快照）:

<repositories>

<repository>

<id>io.spring.repo.maven.snapshot</id>

<url>http://repo.spring.io/snapshot/</url>

<snapshots><enabled>true</enabled></snapshots>

</repository>

</repositories>

Maven "Bill Of Materials" Dependency

------------------------------------------------------------------------------

It is possible to accidentally mix different versions of Spring JARs when using Maven. For example, you may find that a third-party library, or another Spring project, pulls in a transitive dependency to an older release. If you forget to explicitly declare a direct dependency yourself, all sorts of unexpected issues can arise.

在使用 Maven 时，可能会意外混合不同版本的 Spring JAR。例如，你可能会发现第三方库或另一个 Spring 项目将传递依赖项拉入旧版本。如果你忘记自己显示声明一个直接依赖，可能会出现各种意想不到的问题。

To overcome such problems Maven supports the concept of a "bill of materials" (BOM) dependency. You can import the spring-framework-bom in your dependencyManagement section to ensure that all spring dependencies (both direct and transitive) are at the same version.

为了克服这种问题，Maven 支持“材料清单”（BOM）依赖的概念。你可以在 dependentyManagement 部分中导入 spring-framework-bom，以确保所有 spring 依赖项（直接和可传递）具有相同的版本。

<dependencyManagement>

<dependencies>

<dependency>

<groupId>org.springframework</groupId>

<artifactId>spring-framework-bom</artifactId>

<version>4.3.17.RELEASE</version>

<type>pom</type>

<scope>import</scope>

</dependency>

</dependencies>

</dependencyManagement

An added benefit of using the BOM is that you no longer need to specify the <version> attribute when depending on Spring Framework artifacts:

使用 BOM 后，当依赖 Spring Framework 组件后，无需再指定 <version> 属性

<dependencies>

<dependency>

<groupId>org.springframework</groupId>

<artifactId>spring-context</artifactId>

</dependency>

<dependency>

<groupId>org.springframework</groupId>

<artifactId>spring-web</artifactId>

</dependency>

<dependencies>

Distribution Zip File

------------------------------------------------------------------------------

Although using a build system that supports dependency management is the recommended way to obtain the Spring Framework, it is still possible to download a distribution zip file.

尽管使用支持依赖性管理的构建系统是获取 Spring Framework 的推荐方式，但仍然可以下载分发 zip 文件。

Distribution zips are published to the Spring Maven Repository (this is just for our convenience, you don’t need Maven or any other build system in order to download them).

分布 zip 是发布到 Spring Maven 仓库（这只是为了我们的方便，你不需要 Maven 或任何其他构建系统为了下载它们）。

To download a distribution zip open a web browser to

http://repo.spring.io/release/org/springframework/

spring and select the appropriate subfolder for the version that you want. Distribution files end dist.zip, for example spring-framework-{spring-version}-RELEASE-dist.zip. Distributions are also published for milestones and snapshots.

要下载分布 zip，请打开上面链接，下载相应版本以 -dist.zip 结尾的文件。

Logging

------------------------------------------------------------------------------

Logging is a very important dependency for Spring because

a) it is the only mandatory external dependency,

b) everyone likes to see some output from the tools they are using, and

c) Spring integrates with lots of other tools all of which have also made a choice of logging dependency. One of the goals of an application developer is often to have unified logging configured in a central place for the whole application, including all external components. This is more difficult than it might have been since there are so many choices of logging framework.

日志记录是 Spring 的一个非常重要的依赖，因为

a）它是唯一的强制性的外部依赖，

b）每个人都喜欢他们使用的工具看到一些输出，和

c）Spring 集成了许多其他工具，日志依赖性的选择。应用程序开发人员的目标之一通常是在整个应用程序的中心位置配置统一日志记录，包括所有外部组件。这就更加困难，因为它可能已经有太多选择的日志框架。

The mandatory logging dependency in Spring is the Jakarta Commons Logging API (JCL). We compile against JCL and we also make JCL Log objects visible for classes that extend the Spring Framework. It’s important to users that all versions of Spring use the same logging library: migration is easy because backwards compatibility is preserved even with applications that extend Spring. The way we do this is to make one of the modules in Spring depend explicitly on commons-logging (the canonical implementation of JCL), and then make all the other modules depend on that at compile time. If you are using Maven for example, and wondering where you picked up the dependency on commons-logging, then it is from Spring and specifically from the central module called spring-core.

Spring 中的强制性日志依赖性是 Jakarta Commons Logging API（JCL）。我们编译 JCL ，我们也使 JCL Log 对象对于扩展 Spring 框架的类可见。对于用户来说，所有版本的 Spring 都使用相同的日志库很重要：迁移很容易，因为即使使用扩展 Spring 的应用程序也保持向后兼容性。我们这样做的方式是使 Spring 中的一个模块显式地依赖 commons-logging（JCL 的规范实现），然后使所有其他模块在编译时依赖它。如果你使用 Maven 为例，并想知道你在哪里选择对 commons-logging 的依赖，那么它是从 Spring，特别是从中央模块称为 spring-core。

The nice thing about commons-logging is that you don’t need anything else to make your application work. It has a runtime discovery algorithm that looks for other logging frameworks in well known places on the classpath and uses one that it thinks is appropriate (or you can tell it which one if you need to). If nothing else is available you get pretty nice looking logs just from the JDK (java.util.logging or JUL for short). You should find that your Spring application works and logs happily to the console out of the box in most situations, and that’s important.

关于 commons-logging 的好处是，你不需要任何其他东西就能让你的应用程序工作。它有一个运行时发现算法，该算法在众所周知的 classpath 路径下寻找其他日志框架，并使用它认为是最合适的（或者你可以告诉它，如果你需要）。如果没有其他可用的，你可以从 JDK （java.util.loggin 或简称 JUL）获得漂亮的日志查看。你应该会发现，你的 Spring 应用程序在大多数情况下可以很好地工作和记录到控制台，这很重要。

### 日志门面与实现的选择路径

```mermaid
flowchart TD
    A[Spring 内部代码<br/>只依赖 JCL 日志 API] --> B[commons-logging<br/>JCL 门面]
    B --> C{classpath 上有什么?}
    C -->|有 Log4j 1.2 / 2.x| D[桥接到 Log4j]
    C -->|有 SLF4J + 绑定| E[桥接到 SLF4J]
    C -->|有 Logback| F[桥接到 Logback]
    C -->|什么都没有| G[退回 java.util.logging]
    D --> H[统一日志配置<br/>一个 log4j.properties / logback.xml]
    E --> H
    F --> H
    G --> H
```

图解说明：

- Spring 只对 **JCL（Jakarta Commons Logging）** 有强制依赖，它本身不绑定任何具体实现——所以换日志框架不需要改 Spring 代码。
- 运行时由 JCL 的**发现算法**看 classpath 上有什么就用什么，实在没有就退回 JDK 自带的 JUL。
- 这就是「日志是唯一强制外部依赖」却不会绑死你的原因：门面（API）与实现分离。

### 统一日志的常见坑

```text
混乱来源：应用里的每个第三方库都选了自己的日志门面
  Spring → JCL        Hibernate → JBoss Logging
  MyBatis → SLF4J     commons-* → JCL
  Netty → JUL

统一办法：引入桥接包（jcl-over-slf4j / jul-to-slf4j / log4j-over-slf4j）
  全部日志 → SLF4J 门面 → 单一实现（Logback / Log4j2）

  好处：一个配置文件管全应用，级别、格式、输出位置统一
  坑：桥接包不能和原实现同时在 classpath（会互相抢类，抛
      ClassCastException / NoSuchMethodError）
```

图解说明：

- 桥接包的作用是「把 A 门面的调用转成 B 门面的调用」，最终只留一个实现负责输出。
- 典型事故是把 `commons-logging` 和 `jcl-over-slf4j` 同时引进来，导致类加载到错误的实现，运行时抛异常。
- 排查手段：看依赖树里有没有多个日志实现共存（`mvn dependency:tree | grep -i log`）。

Using Log4j 1.2 or 2.x

------------------------------------------------------------------------------

Note

Log4j 1.2 is EOL in the meantime. Also, Log4j 2.3 is the last Java 6 compatible release, with newer Log4j 2.x releases requiring Java 7+.

注意

Log4j 1.2 是EOL。另外，Log4j 2.3是最后的 Java 6 兼容版本，新版本 Log4j 2.x 需要 Java 7+。

Many people use Log4j as a logging framework for configuration and management purposes. It is efficient and well-established, and in fact it is what we use at runtime when we build Spring. Spring also provides some utilities for configuring and initializing Log4j, so it has an optional compile-time dependency on Log4j in some modules.

许多人使用 Log4j 作为日志框架用于配置和管理目的。它是高效的和成熟的，事实上，我们在构建和测试 Spring 使用的也是它。 Spring 还提供了一些用于配置和初始化 Log4j 的使用程序，所以在一些模块中对 log4j 有一个可选的编译时依赖。

To make Log4j 1.2 work with the default JCL dependency (commons-logging) all you need to do is put Log4j on the classpath, and provide it with a configuration file (log4j.properties or log4j.xml in the root of the classpath). So for Maven users this is your dependency declaration:

要使 Log4j 使用默认的 JCL 依赖（commons-logging），所有你需要做的是将 Log4j 放在类路径上，并为它提供一个配置文件（在类路径的根目录下的 log4j.properties 或 log4j.xml）。所以对于 Maven 用户，这是你的依赖性声明：

<dependencies>

<dependency>

<groupId>org.springframework</groupId>

<artifactId>spring-core</artifactId>

<version>4.3.17.RELEASE</version>

</dependency>

<dependency>

<groupId>log4j</groupId>

<artifactId>log4j</artifactId>

<version>1.2.17</version>

</dependency>

</dependencies>

And here’s a sample log4j.properties for logging to the console:

下面是一个简单的 log4j.properties 的实例，用于将日志打印到控制台：

log4j.rootCategory=INFO, stdout

log4j.appender.stdout=org.apache.log4j.ConsoleAppender

log4j.appender.stdout.layout=org.apache.log4j.PatternLayout

log4j.appender.stdout.layout.ConversionPattern=%d{ABSOLUTE} %5p %t %c{2}:%L - %m%n

log4j.category.org.springframework.beans.factory=DEBUG

## 相关笔记

- [https-mp.weixin.qq.com-s-krzj7hbrpkgw2h2ncdbyea](https-mp-weixin-article.md)
- [jpa](jpa.md)
- [spring-ioc](spring-ioc.md)
- [spring核心概念](spring-core-concepts.md)
- [jvm-远程监控](../java-notes/jvm-remote-monitoring.md)
