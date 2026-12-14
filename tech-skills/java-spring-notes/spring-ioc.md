---
title: Spring<Ioc>
notebook: 专业技能
section: Java-Spring
source: OneNote 本地全文索引导出
---

# Spring<Ioc>

Spring<Ioc>

Introduction to the Spring IoC container and beans

------------------------------------------------------------------------------

This chapter covers the Spring Framework implementation of the Inversion of Control (IoC) 1 principle. IoC is also known as dependency injection (DI). It is a process whereby objects define their dependencies, that is, the other objects they work with, only through constructor arguments, arguments to a factory method, or properties that are set on the object instance after it is constructed or returned from a factory method. The container then injects those dependencies when it creates the bean. This process is fundamentally the inverse, hence the name Inversion of Control (IoC), of the bean itself controlling the instantiation or location of its dependencies by using direct construction of classes, or a mechanism such as the Service Locator pattern.

这一章节包含 Spring Framework 如何实现控制反转（IoC）原则。IoC 也被认为是依赖注入（ID）。这是一个过程，对象通构造函数参数，工厂方法的参数或在对象实例构造或从工厂方法返回后在对象实例上设置的属性来定义他们的依赖关系，即他们一起合作的其他对象。然后容器在创建 bean 时注入那些依赖。这个过程基本上是相反的，因此成为控制反转（IoC），通过使用类的直接构造或注入服务定位器模式的机制来控制其依赖性的实例化或位置的 bean 自身的名称。

The org.springframework.beans and org.springframework.context packages are the basis for Spring Framework’s IoC container. The BeanFactory interface provides an advanced configuration mechanism capable of managing any type of object. ApplicationContext is a subinterface of BeanFactory. It adds easier integration with Spring’s AOP features; message resource handling (for use in internationalization), event publication; and application-layer specific contexts such as the WebApplicationContext for use in web applications.

org.springframework.beans 和 org.springframework.context 包是 Spring Framework 的 Ioc 容器的基础。BeanFactory 接口提供了一种能够管理任何类型的对象的高级配置机制。ApplicationContext 是 BeanFactory 的子接口。它增加了与 Spring 的 AOP 特性的更容易的集成到一起的实现；消息资源处理（用于国际化），事件发布；和应用程序层特定上下文（如 WebApplicationContext）以用于 Web 应用程序。

In short, the BeanFactory provides the configuration framework and basic functionality, and the ApplicationContext adds more enterprise-specific functionality. The ApplicationContext is a complete superset of the BeanFactory, and is used exclusively in this chapter in descriptions of Spring’s IoC container. For more information on using the BeanFactory instead of the ApplicationContext, refer to Section 7.16, “The BeanFactory”.

简而言之，BeanFactory 提供了配置框架的基本功能，ApplicationContext 添加了更多的企业特定功能。ApplicationContext 是 BeanFactory 的完整超集，并且在本章中专门用于描述 Spring 的 IoC 容器。有关使用 BeanFactory 而不是 ApplicationContext 的更多信息，请参见第 7.16 节，“BeanFactory”。

In Spring, the objects that form the backbone of your application and that are managed by the Spring IoC container are called beans. A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container. Otherwise, a bean is simply one of many objects in your application. Beans, and the dependencies among them, are reflected in the configuration metadata used by a container.

在 Spring 中，构成应用程序主干并由 Spring IoC 容器管理的对象称为 bean。bean 是由 Spring Ioc 容器实例化，组装和以其他方式管理的对象。此外，bean 只是应用程序中许多对象之一。Bean 及其之间的依赖关系被容器所使用的配置元数据所反射。

Container overview

------------------------------------------------------------------------------

The interface org.springframework.context.ApplicationContext represents the Spring IoC container and is responsible for instantiating, configuring, and assembling the aforementioned beans. The container gets its instructions on what objects to instantiate, configure, and assemble by reading configuration metadata. The configuration metadata is represented in XML, Java annotations, or Java code. It allows you to express the objects that compose your application and the rich interdependencies between such objects.

接口 org.springframework.context.ApplicationContext 表示 Spring IoC 容器，并负责实例化，配置和组合上述 bean。容器通过读取配置元数据取关于要实例化，配置和组合的对象指令。配置元数据以 XML，Java 注释或 Java 代码表示。它允许你表达组成你的应用程序的对象和这些对象之间丰富的相互依赖。

Several implementations of the ApplicationContext interface are supplied out-of-thebox with Spring. In standalone applications it is common to create an instance of ClassPathXmlApplicationContext or FileSystemXmlApplicationContext. While XML has been the traditional format for defining configuration metadata you can instruct the container to use Java annotations or code as the metadata format by providing a small amount of XML configuration to declaratively enable support for these additional metadata formats.

ApplicationContext 接口的几个实现是 Spring 提供的开箱即用的。在独立应用程序中，通常创建一个 ClassPathXmlApplicationContext 或 FileSystemXmlApplicationContext 的实例。尽管 XML 是定义配置元数据的传统格式，但你可以通过提供少量的 XML 配置来声明性地支持这些额外的元数据格式，从而指示容器使用 Java 注释或代码作为元数据格式。

In most application scenarios, explicit user code is not required to instantiate one or more instances of a Spring IoC container. For example, in a web application scenario, a simple eight (or so) lines of boilerplate web descriptor XML in the web.xml file of the application will typically suffice (see the section called “Convenient ApplicationContext instantiation for web applications”). If you are using the Spring Tool Suite Eclipse-powered development environment this boilerplate configuration can be easily created with few mouse clicks or keystrokes.

在大多数应用场景中，不需要显式用户代码实例化 Spring IoC 容器的一个或多个实例。例如，在 Web 应用程序场景中，应用程序的 web.xml 文件中的一个简单的样板网站的 XML 描述符通常就足够了（请参见“便捷的 ApplicationContext 实例化 Web 应用程序”）。如果你使用的是 Eclipse 工具套件 Eclipse 开发环境，那么只需要点击鼠标或敲击即可创建此样板配置。

The following diagram is a high-level view of how Spring works. Your application classes are combined with configuration metadata so that after the ApplicationContext is created and initialized, you have a fully configured and executable system or application.

下图是 Spring 如何工作的高级视图。你的应用程序类与配置元数据相结合，以便在创建和初始化 ApplicationContext 之后，你具有完全配置和可执行的系统或应用程序。

Configuration metadata

------------------------------------------------------------------------------

As the preceding diagram shows, the Spring IoC container consumes a form of configuration metadata; this configuration metadata represents how you as an application developer tell the Spring container to instantiate, configure, and assemble the objects in your application.

如上图所示，Spring IoC 容器使用一种形式的配置元数据；此配置元数据表示你作为应用程序开发人员如何告诉 Spring 容器如何实例化，配置和组合应用程序中的对象。

Configuration metadata is traditionally supplied in a simple and intuitive XML format, which is what most of this chapter uses to convey key concepts and features of the Spring IoC container.

配置元数据传统上以简单和直观的 XML 格式提供，这是本章的大部分用来传达 Spring IoC 容器的关键概念和特性。

Note

XML-based metadata is not the only allowed form of configuration metadata. The Spring IoC container itself is totally decoupled from the format in which this configuration metadata is actually written. These days many developers choose Java-based configuration for their Spring applications.

注意

基于 XML 的元数据不是配置元数据唯一允许的形式。Spring IoC 容器本身完全与实际写入配置元数据的格式解耦。现在，许多开发人员为他们的 Spring 应用程序选择基于 Java 的配置。

For information about using other forms of metadata with the Spring container, see:

有关 Spring 容器中使用其他形式的元数据的信息，请参阅：

·Annotation-based configuration: Spring 2.5 introduced support for annotation-based configuration metadata.

·基于注释的配置：Spring 2.5 引入了对基于注解的配置元数据的支持。

·Java-based configuration: Starting with Spring 3.0, many features provided by the Spring JavaConfig project became part of the core Spring Framework. Thus you can define beans external to your application classes by using Java rather than XML files. To use these new features, see the @Configuration, @Bean, @Import and @DependsOn annotations.

·基于 Java 的配置：从 Spring 3.0 开始，Spring JavaConfig 项目提供的许多功能称为 Spring Framework 核心的一部分。因此，你可以使用 Java 而不是 XML 文件来定义应用程序类外部的 bean。要使用这些新功能，请参阅 @Configuration，@Bean，@Import 和 @DependsOn 注释。

Spring configuration consists of at least one and typically more than one bean definition that the container must manage. XML-based configuration metadata shows these beans configured as <bean/ > elements inside a top-level <beans/> element. Java configuration typically uses @Bean annotated methods within a @Configuration class.

Spring 配置包括容器必须管理的至少一个，通常多个 bean 定义。基于 XML 的配置元数据显示这些 bean 配置为顶级元素内的元素。Java 配置通常在@Configurationclass 中使用 @Bean 注解方法。

These bean definitions correspond to the actual objects that make up your application. Typically you define service layer objects, data access objects (DAOs), presentation objects such as Struts Action instances, infrastructure objects such as Hibernate SessionFactories, JMS Queues, and so forth. Typically one does not configure fine-grained domain objects in the container, because it is usually the responsibility of DAOs and business logic to create and load domain objects. However, you can use Spring’s integration with AspectJ to configure objects that have been created outside the control of an IoC container. See Using AspectJ to dependency-inject domain objects with Spring.

这些 bean 定义对应于组成应用程序的实际对象。通常，你定义服务层对象，数据访问对象（DAO），演示对象（如 Struts Action 实例），基础结构对象（如 Hibernate SessionFactories），JMS 队列等。通常，不会在容器中配置细粒度对象，因为通常由 DAO 和业务逻辑负责创建和加载域对象。但是，你可以使用 Spring 与 AspectJ 的集成来配置在 IoC 容器控制之外创建的对象。请参阅使用 AspectJ 通过 Spring 来依赖注入域对象。

The following example shows the basic structure of XML-based configuration metadata:

以下示例显示了基于 XML 的配置元数据的基本结构：

<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"

xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

xsi:schemaLocation="http://www.springframework.org/schema/beans

http://www.springframework.org/schema/beans/spring-beans.xsd">

<bean id="" class="">

<!-- collaborators and configuration for this bean go here -->

</bean>

<bean id="" class="">

<!-- collaborators and configuration for this bean go here -->

</bean>

<!-- more bean definitions go here -->

</beans>

The id attribute is a string that you use to identify the individual bean definition. The class attribute defines the type of the bean and uses the fully qualified classname. The value of the id attribute refers to collaborating objects. The XML for referring to collaborating objects is not shown in this example; see Dependencies for more information.

id 属性是一个字符串，用于标识单个 bean 定义。class 属性定义 bean 的类型，并使用完全限定的类名。id 属性的值指协作对象（即容器内此 bean 的名称）。在此示例中显示用于引用协作对象的 XML；有关详细信息，请参阅依赖关系。

Instantiating a container

------------------------------------------------------------------------------

Instantiating a Spring IoC container is straightforward. The location path or paths supplied to an ApplicationContext constructor are actually resource strings that allow the container to load configuration metadata from a variety of external resources such as the local file system, from the Java CLASSPATH, and so on.

实例化 Spring IoC 容器很简单。提供给一个 ApplicationContext 构造函数的位置路径实际上是允许容器从各种外部资源（如本地文件系统，从 Java CLASSPATH 等）加载配置元数据的资源字符串。

ApplicationContext context = new ClassPathXmlApplicationContext("services.xml", "daos.xml");

The following example shows the service layer objects (services.xml) configuration file:

紧接着的这个例子展示了服务层对象配置文件：

<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"

xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

xsi:schemaLocation="http://www.springframework.org/schema/beans

http://www.springframework.org/schema/beans/spring-beans.xsd">

<!-- services -->

<bean id="petStore" class="org.springframework.samples.jpetstore.services.PetStoreServiceImpl">

<property name="accountDao" ref="accountDao"/>

<property name="itemDao" ref="itemDao"/>

<!-- additional collaborators and configuration for this bean go here -->

</bean>

<!-- more bean definitions for services go here -->

</beans>

The following example shows the data access objects daos.xml file:

紧接着的例子展示了数据访问对象文件

<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"

xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

xsi:schemaLocation="http://www.springframework.org/schema/beans

http://www.springframework.org/schema/beans/spring-beans.xsd">

<bean id="accountDao"

class="org.springframework.samples.jpetstore.dao.jpa.JpaAccountDao">

<!-- additional collaborators and configuration for this bean go here -->

</bean>

<bean id="itemDao" class="org.springframework.samples.jpetstore.dao.jpa.JpaItemDao">

<!-- additional collaborators and configuration for this bean go here -->

</bean>

<!-- more bean definitions for data access objects go here -->

</beans>

In the preceding example, the service layer consists of the class PetStoreServiceImpl, and two data access objects of the type JpaAccountDao and JpaItemDao (based on the JPA Object/Relational mapping standard). The property name element refers to the name of the JavaBean property, and the ref element refers to the name of another bean definition. This linkage between id and ref elements expresses the dependency between collaborating objects. For details of configuring an object's dependencies, see Dependencies.

在前面的例子中，服务层包含了 PetStoreServiceImpl，和两个数据访问对象，分别为 JpaAccountDao 和 JpaItemDao （基于 JPA 对象/关系型映射标准）。这个属性名元素映射到名为 Java 对象属性，并且这个引用元素映射另一个对象的定义。这个在编码和应用之间链接元素式地表达了这两个对象的协作依赖。如果想看对象依赖的细节配置，请看依赖章节。

Composing XML-based configuration metadata

基于 XML 的配置元数据的构造

It can be useful to have bean definitions span multiple XML files. Often each individual XML configuration file represents a logical layer or module in your architecture.

bean 定义跨越多个 XML 文件可能是有用的。单个 XML 配置文件表示体系结构中的逻辑层或模块。

You can use the application context constructor to load bean definitions from all these XML fragments. This constructor takes multiple Resource locations, as was shown in the previous section. Alternatively, use one or more occurrences of the <import/> element to load bean definitions from another file or files. For example:

可以使用程序上下文构造函数从所有这些 XML 片段加载 bean 定义。此构造函数占用多个资源位置，如前一节所示。或者，使用一个或多个 THE.I/E>元素来从另一个文件或文件加载 bean 定义。举例来说

<beans>

<import resource="services.xml"/>

<import resource="resources/messageSource.xml"/>

<import resource="/resources/themeSource.xml"/>

<bean id="bean1" class=""/>

<bean id="bean2" class=""/>

</beans>

In the preceding example, external bean definitions are loaded from three files: services.xml, messageSource.xml, and themeSource.xml. All location paths are relative to the definition file doing the importing, so services.xml must be in the same directory or classpath location as the file doing the importing, while messageSource.xml and themeSource.xml must be in a resources location below the location of the importing file. As you can see, a leading slash is ignored, but given that these paths are relative, it is better form not to use the slash at all. The contents of the files being imported, including the top level <beans/> element, must be valid XML bean definitions according to the Spring Schema.

在上面的例子中，外部 bean 定义从三个文件中装载：service.xml，messageSource.xml 和 themeSource.xml。所有的位置路径都是相对于当前发出引用动作的文件位置，所以 service.xml 必须在相同的路径或类路径作为文件导入。正如你所见，一个斜杠被忽略，最好不要用斜杠开头，如果要用包含顶层 bean 的元素，必须是基于 Spring 模式的有效 XML 定义。

Note

It is possible, but not recommended, to reference files in parent directories using a relative "../" path. Doing so creates a dependency on a file that is outside the current application. In particular, this reference is not recommended for "classpath:" URLs (for example, "classpath:../ services.xml"), where the runtime resolution process chooses the "nearest" classpath root and then looks into its parent directory. Classpath configuration changes may lead to the choice of a different, incorrect directory.

You can always use fully qualified resource locations instead of relative paths: for example, "file:C:/ config/services.xml" or "classpath:/config/services.xml". However, be aware that you are coupling your application’s configuration to specific absolute locations. It is generally preferable to keep an indirection for such absolute locations, for example, through "${…}" placeholders that are resolved against JVM system properties at runtime.

注意

同时不建议使用 ../

## 相关笔记

- [https-mp.weixin.qq.com-s-krzj7hbrpkgw2h2ncdbyea](https-mp.weixin.qq.com-s-krzj7hbrpkgw2h2ncdbyea.md)
- [jpa](jpa.md)
- [spring-framework](spring-framework.md)
- [spring核心概念](spring%E6%A0%B8%E5%BF%83%E6%A6%82%E5%BF%B5.md)
- [jvm-远程监控](../java-notes/jvm-%E8%BF%9C%E7%A8%8B%E7%9B%91%E6%8E%A7.md)
