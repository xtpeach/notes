---
title: Spring Security<框架介绍>
notebook: 专业技能
section: Java-Spring-Security
source: OneNote 本地全文索引导出
---

# Spring Security<框架介绍>

> **一句话**：Spring Security 用 **Filter（过滤器链）保护 Web 请求**、用 **AOP 保护方法调用**，围绕**认证（你是谁）**与**授权（你能做什么）**两大核心，通过 `DelegatingFilterProxy` → `FilterChainProxy` → 一串有序过滤器完成所有安全逻辑。

Spring Security<框架介绍>

## 零、先看图：过滤器链与认证授权流程

### 0.1 从请求到过滤链

```mermaid
flowchart TD
    A[HTTP 请求] --> B[Servlet 容器]
    B --> C[web.xml 中的 DelegatingFilterProxy<br/>filter-name = springSecurityFilterChain]
    C --> D[从 Spring 容器按 id 找到 bean<br/>springSecurityFilterChain]
    D --> E[FilterChainProxy<br/>可链接任意多个过滤器]
    E --> F1[ChannelProcessingFilter<br/>http → https 跳转]
    F1 --> F2[SecurityContextPersistenceFilter<br/>请求开始建 SecurityContext<br/>请求结束写回 HttpSession]
    F2 --> F3[ConcurrentSessionFilter<br/>会话并发控制/过期登出]
    F3 --> F4[认证处理机制<br/>UsernamePasswordAuthenticationFilter<br/>BasicAuthenticationFilter<br/>CasAuthenticationFilter]
    F4 --> F5[SecurityContextHolderAwareRequestFilter<br/>包装 request 安全相关方法]
    F5 --> F6[JaasApiIntegrationFilter]
    F6 --> F7[RememberMeAuthenticationFilter<br/>读 Remember-Me cookie 免登录]
    F7 --> F8[AnonymousAuthenticationFilter<br/>仍无认证 → 匿名令牌]
    F8 --> F9[ExceptionTranslationFilter<br/>捕获 AccessDenied/Authentication 异常<br/>转成 HTTP 错误码或页面]
    F9 --> F10[FilterSecurityInterceptor<br/>URL 级别授权 拒绝则抛异常]
    F10 --> G[放行到业务 Servlet/Controller]
    F4 -.->|认证成功| SC[更新 SecurityContextHolder<br/>放入有效 Authentication]
    SC -.-> F5
    F9 -.->|抛异常| H[返回 401/403 或跳转登录页]
    F10 -.->|抛异常| H
```

图解说明：

- 入口是 `web.xml` 里注册的 `DelegatingFilterProxy`，它的 `filter-name`（`springSecurityFilterChain`）就是 Spring 容器里目标 bean 的 id——这是 Servlet 规范与 Spring 容器之间的桥。
- `FilterChainProxy` 持有真正的一串过滤器，**顺序是固定的**，开发者不需要在 Spring 配置文件里逐个声明。
- 中段的三类过滤器各自承担一件事：**建立上下文**（Persistence）、**做认证**（Username/Basic/Cas/RememberMe/Anonymous）、**兜底**（匿名令牌保证后续流程总有 Authentication）。
- 末尾的 `ExceptionTranslationFilter` 与 `FilterSecurityInterceptor` 是一对：后者在授权失败时抛异常，前者负责把异常翻译成 401/403 或登录页跳转。

### 0.2 认证流程（Authentication）

```mermaid
sequenceDiagram
    participant U as 用户/浏览器
    participant F as UsernamePasswordAuthenticationFilter
    participant AM as AuthenticationManager
    participant PM as ProviderManager
    participant AP as AuthenticationProvider
    participant UDS as UserDetailsService
    participant SCH as SecurityContextHolder
    U->>F: POST 登录表单（用户名+密码）
    F->>F: 封装成 Authentication（未认证状态）
    F->>AM: authenticate(authentication)
    AM->>PM: 委托给 ProviderManager
    PM->>AP: 遍历 providers，找到支持该类型的
    AP->>UDS: loadUserByUsername(username)
    UDS-->>AP: UserDetails（含密码哈希与权限集合）
    AP->>AP: 密码校验（PasswordEncoder 比对）
    alt 校验通过
        AP-->>PM: 返回已认证的 Authentication（含 GrantedAuthority）
        PM-->>AM: 返回
        AM-->>F: 返回
        F->>SCH: setContext(已认证 Authentication)
        Note over SCH: 后续请求由 SecurityContextPersistenceFilter<br/>从 HttpSession 恢复
        F-->>U: 放行到目标页面
    else 校验失败
        AP-->>PM: 抛 AuthenticationException
        PM-->>F: 向上抛
        F-->>U: 401 或跳转登录页（由 ExceptionTranslationFilter 处理）
    end
```

图解说明：

- 认证链是**逐层委托**：`Filter → AuthenticationManager → ProviderManager → AuthenticationProvider → UserDetailsService`，每一层只做自己的事。
- `ProviderManager` 之所以存在，是因为系统可能同时支持多种认证方式（表单、Basic、Jaas、Remember-Me），它负责**挑选支持当前令牌类型的 Provider**。
- `UserDetailsService.loadUserByUsername` 是最常被自定义的点：数据源可以是数据库、XML、缓存、LDAP，返回的 `UserDetails` 里带密码哈希与权限集合。
- 认证成功的标志是 `SecurityContextHolder` 里放进了一个**已认证的 Authentication**；后续请求靠 `SecurityContextPersistenceFilter` 从 `HttpSession` 恢复它。

### 0.3 授权流程（Authorization）

```text
【Web 层：URL 级授权 —— 过滤器】
    请求到达 → FilterSecurityInterceptor
        ├── 从 SecurityContextHolder 取 Authentication
        ├── 取出权限集合 Collection<GrantedAuthority>
        ├── 按配置规则匹配 URL + HTTP 方法（如 /admin/** 需要 ROLE_ADMIN）
        ├── 匹配成功 → 放行
        └── 匹配失败 → 抛 AccessDeniedException
                         → ExceptionTranslationFilter 捕获
                            ├── 已认证 → 403
                            └── 未认证 → 跳转登录页 / 401

【方法层：方法调用授权 —— AOP】
    业务方法被调用 → AOP 代理拦截
        ├── 检查方法上的 @PreAuthorize / @Secured / @RolesAllowed
        ├── 用 SpEL 或角色表达式判断权限
        ├── 通过 → 放行执行原方法
        └── 不通过 → 抛 AccessDeniedException

两层的区别：
    Web 层：粗粒度，按 URL + HTTP 方法控制，配置驱动（http.authorizeRequests）
    方法层：细粒度，按具体方法/参数控制，注解驱动
    二者可叠加使用，取交集（都通过才放行）
```

图解说明：

- Web 层授权由 `FilterSecurityInterceptor` 完成，粒度是**URL + HTTP 方法**；方法层授权靠 **AOP 代理 + 注解**，粒度是具体方法甚至参数。
- 两层是**串联叠加**的：URL 放行不代表方法一定放行，反之亦然，实际权限是两层的交集。
- 授权失败的两种处理路径由"是否已认证"决定：已认证用户得到 403，未认证用户被引导去登录（这也解释了为什么未登录访问受保护页面会跳登录页而不是 403）。
- 方法级注解（`@PreAuthorize` 等）需要开启全局方法安全配置才会生效，属于"默认不启用、需显式打开"的能力。

### 0.4 核心组件职责

```mermaid
classDiagram
    class SecurityContextHolder {
        +getContext() SecurityContext
        +setContext(SecurityContext)
        +clearContext()
    }
    class SecurityContext {
        +getAuthentication() Authentication
        +setAuthentication(Authentication)
    }
    class Authentication {
        +getPrincipal() Object
        +getCredentials() Object
        +getAuthorities() Collection
        +isAuthenticated() boolean
    }
    class GrantedAuthority {
        +getAuthority() String
    }
    class AuthenticationManager {
        <<interface>>
        +authenticate(Authentication) Authentication
    }
    class ProviderManager {
        +authenticate(Authentication) Authentication
    }
    class AuthenticationProvider {
        <<interface>>
        +authenticate(Authentication) Authentication
        +supports(Class) boolean
    }
    class UserDetails {
        +getUsername() String
        +getPassword() String
        +getAuthorities() Collection
    }
    class UserDetailsService {
        <<interface>>
        +loadUserByUsername(String) UserDetails
    }
    SecurityContextHolder --> SecurityContext : 持有
    SecurityContext --> Authentication : 持有
    Authentication --> GrantedAuthority : 包含权限集合
    AuthenticationManager <|.. ProviderManager : 实现
    ProviderManager --> AuthenticationProvider : 遍历多个
    AuthenticationProvider --> UserDetailsService : 调用
    UserDetailsService --> UserDetails : 构造
    AuthenticationProvider ..> Authentication : 产出已认证实例
```

图解说明：

- `SecurityContextHolder` 是**访问入口**：它持有 `SecurityContext`，`SecurityContext` 持有当前请求的 `Authentication`。任何地方想知道"当前用户是谁"，都是从这里取。
- `Authentication` 是认证主体：包含 `principal`（主体，通常是 UserDetails 或用户名）、`credentials`（凭据，认证后通常被清空）、`authorities`（权限集合）。
- `GrantedAuthority` 是权限的最小单位，通常用角色表示（如 `ROLE_ADMIN`），注意角色字符串的**前缀约定**（`ROLE_`）在配置与注解里要一致。
- 认证链是 `AuthenticationManager（接口）← ProviderManager（实现）→ 多个 AuthenticationProvider → UserDetailsService → UserDetails`；`UserDetailsService` 是最常见的自定义扩展点。

### 0.5 过滤器职责速查表

| 过滤器 | 核心职责 | 关键点 |
| --- | --- | --- |
| `ChannelProcessingFilter` | 检查访问通道，必要时 http→https 跳转 | 排在最前，先把协议问题解决 |
| `SecurityContextPersistenceFilter` | 请求开始时建立 `SecurityContext`，结束时写回 `HttpSession` | 认证状态的跨请求持久化靠它 |
| `ConcurrentSessionFilter` | 并发会话控制、更新最后访问时间、过期则登出 | 依赖 `SessionRegistry` 与 `SecurityContextHolder` |
| `UsernamePasswordAuthenticationFilter` / `BasicAuthenticationFilter` / `CasAuthenticationFilter` | 具体认证机制 | 认证成功后更新 `SecurityContextHolder` |
| `SecurityContextHolderAwareRequestFilter` | 把 request 包装成 `SecurityContextHolderAwareRequestWrapper` | 让 `HttpServletRequest` 具备安全相关方法 |
| `JaasApiIntegrationFilter` | JAAS 集成 | Authentication 是 `JaasAuthenticationToken` 时继续执行 |
| `RememberMeAuthenticationFilter` | 之前的认证机制未更新上下文且有 Remember-Me cookie 时补上认证 | 实现"下次自动登录" |
| `AnonymousAuthenticationFilter` | 前面都没认证时放入 `AnonymousAuthenticationToken` | 保证后续流程总有 Authentication 可用 |
| `ExceptionTranslationFilter` | 捕获 `AccessDeniedException` / `AuthenticationException` | 转成 HTTP 错误码或错误页面 |
| `FilterSecurityInterceptor` | 保护 Web URI，授权失败抛异常 | URL 级授权的最后一道闸门 |

图解说明（读表要点）：

- 这串过滤器的**顺序是有意义的**：先通道、再上下文、再会话、再认证、再补齐（Remember-Me/匿名）、最后授权。
- `AnonymousAuthenticationFilter` 的设计很巧妙：它让"未登录用户"也拥有一个 Authentication（匿名令牌），这样后面的授权逻辑不必到处判空。
- `ExceptionTranslationFilter` 排在 `FilterSecurityInterceptor` **之前**，这样它才能捕获后者抛出的授权异常——顺序反过来就捕获不到了。
- 表里这些是**框架定义好的**，不管实际应用用到哪些，它们都应保持这个相对顺序，这也是 Spring Security 内部按固定顺序装配的原因。

### 0.6 认证与授权的对照

| 维度 | 认证 Authentication | 授权 Authorization |
| --- | --- | --- |
| 回答的问题 | 你是谁（是否为系统合法主体） | 你能做什么（是否有权执行该操作） |
| 典型输入 | 用户名 + 密码 / Token / 证书 / Cookie | 当前 Authentication + 资源规则 |
| 主要组件 | `AuthenticationManager`、`ProviderManager`、`AuthenticationProvider`、`UserDetailsService` | `FilterSecurityInterceptor`、方法级注解（`@PreAuthorize` 等） |
| 失败异常 | `AuthenticationException` | `AccessDeniedException` |
| HTTP 表现 | 401 / 跳转登录页 | 403 |
| 发生时机 | 请求进入认证过滤器时 | 认证之后，访问受保护资源时 |
| 配置位置 | `http.formLogin()` / `http.httpBasic()` 等 | `http.authorizeRequests()` / 注解 |

图解说明（读表要点）：

- 认证**先于**授权：没有 Authentication 就无法判断权限（这也是为什么要有匿名令牌）。
- 两者失败的 HTTP 表现不同（401 vs 403），这是前端区分"请登录"与"没权限"的依据。
- 认证组件是**可插拔**的（多个 Provider 竞争），授权规则是**声明式配置**的（URL 规则 + 注解）。
- 工程实践中常见错误是把"没登录"和"没权限"当成同一件事处理，导致页面跳转到错误的提示页。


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

- [jvm-远程监控](../java-notes/jvm-remote-monitoring.md)
- [jvm字节码指令集](../java-notes/jvm-bytecode-instructions.md)
- [jvm组成](../java-notes/jvm-components.md)
- [class文件中的各组成字段简单说明](../jvm-notes/class-file-fields.md)
- [gc 参数设置](../jvm-notes/gc-parameters.md)
