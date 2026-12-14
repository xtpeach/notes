---
title: Spring Security<框架介绍>
notebook: 专业技能
section: Java-Spring-Security
source: OneNote 本地全文索引导出
---

# Spring Security<框架介绍>

Spring Security<框架介绍>

简介

--------------------------------------------------------------------------------

一个能够为基于 Spring 的企业应用系统提供声明式的安全访问控制解决的安全框架（简单说是对访问权限进行控制），应用的安全性包括用户认证（Authentication）和用户授权（Authorization）两部分。用户认证指的是验证某个用户是否为系统中的合法主体，也就是说用户能够访问该系统。用户认证一般要求用户提供用户名和密码。系统通过校验用户名和密码来完成认证过程。用户授权指的是验证某个用户是否有权执行某个操作。在一个系统中，不同用户所具有的权限是不同的。比如对一个文件来说，有的用户只能进行读取，而有的用户可以进行修改。一般来说，系统会为不同的用户分配不同的角色，而每个角色则对应一系列的权限。Spring Security 的主要核心功能为认证和授权，所有的框架也是基于这两个核心功能去实现的。

框架原理

--------------------------------------------------------------------------------

web 请求级别：使用 servlet 过滤器（Servlet 规范中标准的过滤器机制）保护 web 请求并限制 URL 级别的访问

方法调用级别：使用 Spring AOP 保护方法调用，确保具有适当权限的用户采用访问安全保护的方法

Spring Security 主要是从两个方面解决安全性问题：

想要对 Web 资源进行保护，最好的办法莫过于 Filter，想要对方法调用进行保护，最好的办法莫过于 AOP。所以 Spring Security 在我们进行用户认证以及授权的时候，通过各种各样的拦截来控制权限的访问，从而实现安全。

在 web 中的 URL 的一般需要过滤器进行保护，所以需要借助一系列的 Servlet 过滤器提供各种各样的安全性功能，这也需要在 web.xml 中配置一系列相关的<filter>，使得配置文件臃肿难以阅读，所以 Spring Security 提供了 Servlet 过滤器可以解决该问题，如下面清单所示：

<filter-name>springSecurityFilterChain</filter-name>

org.springframework.web.filter.DelegatingFilterProxy

<filter-class>

</filter-class>

<filter>

</filter>

WebAsyncManagerIntegrationFilter

SecurityContextPersistenceFilter

HeaderWriterFilter

CorsFilter

LogoutFilter

RequestCacheAwareFilter

SecurityContextHolderAwareRequestFilter

AnonymousAuthenticationFilter

SessionManagementFilter

ExceptionTranslationFilter

FilterSecurityInterceptor

UsernamePasswordAuthenticationFilter

BasicAuthenticationFilter

如下为其主要过滤器

DelegatingFilterProxy 是一个代理 Servlet 过滤器，它主要负责将工作委托给一个 javax.servlet.Filter 实现类，这个实现类作为一个 <bean> 已经注册在 Spring 应用的上下文，且该 bean 的 id 便是上面<filter-name>的名字，即 springSecurityFilterChain。

springSecurityFilterChain，也可称为 FilterChainProxy，它可以链接任意多个其他的过滤器，根据这些过滤器提供不同的安全特性。但是，开发者并不需要在 Spring 配置文件中配置该过滤器的 bean 和它所链接的其他过滤器。

Spring Security 已经定义了一些 Filter，不管实际应用中用到了哪些，它们应当保持如下顺序：

（1）ChannelProcessingFilter，如果你访问的 channel 错了，那首先就会在 channel 之间进行跳转，如 http 变为 https。

（2）SecurityContextPersistenceFilter，这样的话在一开始进行 request 的时候就可以在 SecurityContextHolder 中建立一个 SecurityContext，然后在请求结束的时候，任何对 SecurityContext 的改变都可以被 copy 到 HttpSession。

（3）ConcurrentSessionFilter，因为它需要使用 SecurityContextHolder 的功能，而且更新对应 session 的最后更新时间，以及通过 SessionRegistry 获取当前的 SessionInformation 以检查当前的 session 是否已经过期，过期则会调用 LogoutHandler。

（4）认证处理机制，如 UsernamePasswordAuthenticationFilter，CasAuthenticationFilter，BasicAuthenticationFilter 等，以至于 SecurityContextHolder 可以被更新为包含一个有效 Authentication 请求。

（5）SecurityContextHolderAwareRequestFilter，它将会把 HttpServletRequest 封装成一个继承自 HttpServletRequestWrapper 的SecurityContextHolderAwareRequestWrapper，同时使用 SecurityContext 实现了 HttpServletRequest 中与安全相关的方法。

（6）JaasApiIntegrationFilter，如果 SecurityContextHolder 中拥有的 Authentication 是一个 JaasAuthenticationToken，那么该 Filter 将使用包含在 JaasAuthentication Token 中的 Subject 继续执行 FilterChain。

（7）RememberMeAuthenticationFilter，如果之前的认证处理机制没有更新 SecurityContextHolder，并且用户请求包含了一个 Remember-Me 对应的 cookie，那么一个对应的 Authentication 将会设给 SecurityContextHolder。

（8）AnonymousAuthenticationFilter，如果之前的认证机制都没有更新 SecurityContextHolder 拥有的 Authentication，那么一个 AnonymousAuthenticationToken 将会设给 SecurityContextHolder。

（9）ExceptionTransactionFilter，用于处理在 FilterChain 范围内抛出的 AccessDeniedException 和 AuthenticationException，并把它们转换为对应的 http 错误码返回或者对应的页面。

（10）FilterSecurityInterceptor，保护 Web URI，并且在访问被拒绝时抛出异常。

框架的核心组件

SecurityContextHolder：提供对 SecurityContext 的访问

SecurityContext：持有 Authentication 对象和其他可能需要的信息

AuthenticationManager：其中可以包含多个 AuthenticationProvider

ProviderManager：对象为 AuthenticationManager 接口的实现类

AuthenticationProvider：主要用来进行认证 操作的类，调用其中的 authenticate()方法进行认证操作

Authentication：Spring Security 方式的认证主体

GrantedAuthority：对认证主体的应用层面的授权，含当前用户的权限信息，通常使用角色表示

UserDetails：构建 Authentication 对象必须的信息，可以自定义，可能需要访问 DB 得到

UserDetailService：通过 username 构建 UserDetails 对象，通过 loadUserByUsername 根据 username 获取 userDetail 对象（可以在这里基于自身业务进行自定义的实现，如通过数据库，xml，缓存获取等）

--------------------------------------------------------------------------------

## 相关笔记

- [jvm-远程监控](../java-notes/jvm-%E8%BF%9C%E7%A8%8B%E7%9B%91%E6%8E%A7.md)
- [jvm字节码指令集](../java-notes/jvm%E5%AD%97%E8%8A%82%E7%A0%81%E6%8C%87%E4%BB%A4%E9%9B%86.md)
- [jvm组成](../java-notes/jvm%E7%BB%84%E6%88%90.md)
- [class文件中的各组成字段简单说明](../jvm-notes/class%E6%96%87%E4%BB%B6%E4%B8%AD%E7%9A%84%E5%90%84%E7%BB%84%E6%88%90%E5%AD%97%E6%AE%B5%E7%AE%80%E5%8D%95%E8%AF%B4%E6%98%8E.md)
- [gc 参数设置](../jvm-notes/gc%20%E5%8F%82%E6%95%B0%E8%AE%BE%E7%BD%AE.md)
