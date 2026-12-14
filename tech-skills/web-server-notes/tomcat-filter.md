---
title: Tomcat<Filter>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<Filter>

## 一、背景：为什么需要过滤器

在 Web 应用里，有一类需求与具体业务无关，却几乎每个请求都要做：

- 登录状态校验（未登录统一跳转登录页）
- 权限校验（无权限返回 403）
- 统一字符编码设置
- 请求日志、访问统计、性能埋点
- 请求参数过滤、XSS/SQL 注入关键字清洗
- 响应压缩、响应头统一追加（如安全响应头）
- 静态资源缓存控制

如果把这些逻辑写在每个 Servlet 里，会出现大量重复代码，且一旦规则变化就要改几十个地方。Servlet 规范给出的解法就是**过滤器（Filter）**：把这层横切逻辑从业务 Servlet 中抽出来，交给容器统一编排。

## 二、过滤器（Filter）的概念

- 过滤器位于客户端和 Web 应用程序之间，用于检查和修改两者之间流过的请求和响应。
- 在请求到达 Servlet/JSP 之前，过滤器截获请求。
- 在响应送给客户端之前，过滤器截获响应。
- 多个过滤器形成一个过滤器链，过滤器链中不同过滤器的先后顺序由部署文件 web.xml 中过滤器映射 `<filter-mapping>` 的顺序决定。
- 最先截获客户端请求的过滤器将最后截获 Servlet/JSP 的响应信息。

## 三、过滤器的链式结构

可以为一个 Web 应用组件部署过滤器，这些过滤器组成一个过滤器链，每个过滤器只执行某个特定的擦操作（原文笔误，应为"操作"）或者检查。这样请求在达到被访问的目标之前，需要经过这个过滤器链。

用一张图表示过滤器链的"先进后出"（栈式）行为：

```
客户端请求
   │
   ▼
 Filter A  ── 前置处理
   │
   ▼
 Filter B  ── 前置处理
   │
   ▼
 Filter C  ── 前置处理
   │
   ▼
 Servlet / JSP ── 业务处理，生成响应
   │
   ▼
 Filter C  ── 后置处理
   │
   ▼
 Filter B  ── 后置处理
   │
   ▼
 Filter A  ── 后置处理
   │
   ▼
客户端收到响应
```

可以看到：**请求方向是正序（先 A 后 B 再 C），响应方向是逆序（先 C 后 B 再 A）**。这正是原文"最先截获客户端请求的过滤器将最后截获 Servlet/JSP 的响应信息"的含义。

这个模型在代码上对应两个调用点：

- `chain.doFilter(request, response)` **之前**的代码：请求方向的前置处理。
- `chain.doFilter(request, response)` **之后**的代码：响应方向的后置处理。

一个关键细节：**`chain.doFilter` 必须被调用**，否则请求不会继续向后传递，客户端会得到一个空响应（除非过滤器主动写响应）。同时它也决定了过滤器"何时放行"，因此鉴权失败的场景通常直接 `response.sendRedirect(...)` 或写出错误码，然后 `return`，不再调用 `chain.doFilter`。

## 四、实现过滤器

在 Web 应用中使用过滤器需要实现 `javax.servlet.Filter` 接口，实现 Filter 接口中所定义的方法，并在 web.xml 中进行部署过滤。

> 注意：`javax.servlet.Filter` 是 Servlet 3.1 及以前（Tomcat 8.5/9）的包名；在 Tomcat 10 及以后（Jakarta Servlet 5.0+）中，包名变为 `jakarta.servlet.Filter`。**以具体版本的规范为准**，下面的示例沿用原文的 `javax.servlet` 写法。

```java
package cn.edu.uibe.webdev;

import javax.servlet.*;
import java.io.IOException;

public class MyFilter implements Filter {

    // 过滤器初始化代码
    @Override
    public void init(FilterConfig fc) throws ServletException {
        // 容器在过滤器实例创建后、第一次使用前调用，且整个生命周期只调用一次
        // 可以在此读取初始化参数、加载配置、启动资源
        String developer = fc.getInitParameter("developer");
        System.out.println("MyFilter init, developer = " + developer);
    }

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        // 在这里可以对客户端请求进行检查
        System.out.println("MyFilter: 请求进入");

        // 沿过滤器链将请求传递到下一个过滤器。
        chain.doFilter(request, response);

        // 在这里可以对响应进行处理
        System.out.println("MyFilter: 响应返回");
    }

    // 过滤器被销毁时执行的代码
    @Override
    public void destroy() {
        // 容器关闭或应用卸载时调用，用于释放资源
        System.out.println("MyFilter destroy");
    }
}
```

三个方法说明：

| 方法 | 调用时机 | 次数 | 典型用途 |
| --- | --- | --- | --- |
| `init(FilterConfig)` | 过滤器实例创建后、首次拦截请求前 | 1 次 | 读取初始化参数、加载配置 |
| `doFilter(req, resp, chain)` | 每次匹配到的请求 | 每次请求 | 真正的过滤逻辑 |
| `destroy()` | 应用停止或容器关闭 | 1 次 | 释放连接、线程等资源 |

**重要提醒**：`doFilter` 里如果直接写响应而不调用 `chain.doFilter`，请求会被"短路"，后续过滤器和 Servlet 都不会执行。

## 五、在 web.xml 中部署过滤器

### 5.1 声明过滤器（`<filter>`）

```xml
<filter>
    <filter-name>MyFilter</filter-name>
    <filter-class>
        cn.edu.uibe.webdev.MyFilter
    </filter-class>
    <init-param>
        <param-name>developer</param-name>
        <param-value>TongQiang</param-value>
    </init-param>
</filter>
```

- `<filter-name>`：过滤器的逻辑名，供 `<filter-mapping>` 引用，必须与 `<filter-class>` 声明处的名字一致。
- `<filter-class>`：实现类的全限定名。
- `<init-param>`：初始化参数，在 `init(FilterConfig)` 中通过 `fc.getInitParameter("developer")` 读取。

`<filter>` 只负责"声明"，不负责"生效范围"；生效范围由 `<filter-mapping>` 决定。一个过滤器可以声明多个 `<init-param>`。

### 5.2 针对一个 Servlet 做过滤

```xml
<filter-mapping>
    <filter-name>MyFilter</filter-name>
    <servlet-name>MyServlet</servlet-name>
</filter-mapping>
```

`<servlet-name>` 引用的是 web.xml 中某个 `<servlet>` 的 `<servlet-name>`。此时只有被该 Servlet 处理的请求才会经过此过滤器。**注意**：如果 Servlet 没有被 `<servlet-mapping>` 映射到任何 URL，或者用 `@WebServlet` 声明且没有在 web.xml 中给出 `<servlet-name>`，这种写法就无法匹配（因为 `<servlet-name>` 映射依赖 web.xml 中的 servlet 声明）。

### 5.3 针对 URL Pattern 做过滤

```xml
<filter-mapping>
    <filter-name>MyFilter</filter-name>
    <url-pattern>/book/*</url-pattern>
</filter-mapping>
```

`<url-pattern>` 的匹配规则与 Servlet 映射规则一致（Servlet 规范定义的四种匹配）：

1. **精确匹配**：`/book/list`，只匹配该路径。
2. **前缀匹配**：`/book/*`，匹配 `/book` 及其下所有子路径。
3. **扩展名匹配**：`*.jsp`，匹配所有以 `.jsp` 结尾的路径。
4. **默认匹配**：`/`，匹配所有未被其它规则命中的请求。

同一个 `<filter-mapping>` 里可以同时写多个 `<url-pattern>` 或多个 `<servlet-name>`，表示"或"关系。

### 5.4 过滤器顺序

`<filter-mapping>` 标记是有先后顺序的，它的声明顺序说明容器是如何形成过滤链的。

具体规则：

- 过滤器在链中的顺序**完全由 web.xml 中 `<filter-mapping>` 出现的先后顺序决定**，与 `<filter>` 声明的位置无关。
- 同一个过滤器在链中**只出现一次**：如果某个请求同时匹配了该过滤器的多个 `<filter-mapping>`，容器也只会把它放到链中一次（位置取决于第一个匹配的 mapping）。
- 如果一个 `<filter>` 声明了但没有任何 `<filter-mapping>`，则它永远不会被调用。

### 5.5 Servlet 3.0+ 的注解方式

Servlet 3.0 之后可以用注解代替 web.xml：

```java
import javax.servlet.annotation.WebFilter;
import javax.servlet.annotation.WebInitParam;

@WebFilter(
    filterName = "MyFilter",
    urlPatterns = {"/book/*"},
    initParams = {@WebInitParam(name = "developer", value = "TongQiang")}
)
public class MyFilter implements Filter {
    // ...
}
```

使用注解时，过滤器顺序**没有标准保证**（规范未强制要求按类名或扫描顺序），需要严格控制顺序时仍应使用 web.xml。这一点在实践中经常踩坑。

## 六、典型示例

### 6.1 统一设置请求编码

```java
public class CharacterEncodingFilter implements Filter {
    private String encoding = "UTF-8";

    @Override
    public void init(FilterConfig fc) {
        String param = fc.getInitParameter("encoding");
        if (param != null && !param.isEmpty()) {
            this.encoding = param;
        }
    }

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        // 必须在读取任何请求参数之前设置编码，否则无效
        request.setCharacterEncoding(encoding);
        response.setCharacterEncoding(encoding);
        response.setContentType("text/html;charset=" + encoding);
        chain.doFilter(request, response);
    }

    @Override
    public void destroy() { }
}
```

web.xml 中应把它放在**链的最前面**，这样后面的过滤器和 Servlet 读到的参数才是正确编码。

### 6.2 登录校验过滤器

```java
public class AuthFilter implements Filter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse resp, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest request = (HttpServletRequest) req;
        HttpServletResponse response = (HttpServletResponse) resp;

        String uri = request.getRequestURI();
        HttpSession session = request.getSession(false);
        Object user = (session == null) ? null : session.getAttribute("loginUser");

        if (user != null) {
            chain.doFilter(request, response);   // 已登录，放行
        } else {
            // 未登录：区分 AJAX 请求与普通页面请求
            if ("XMLHttpRequest".equals(request.getHeader("X-Requested-With"))) {
                response.setStatus(HttpServletResponse.SC_UNAUTHORIZED); // 401
            } else {
                response.sendRedirect(request.getContextPath() + "/login.jsp");
            }
            // 注意：这里没有调用 chain.doFilter，请求被短路
        }
    }
}
```

对应的映射通常要**排除登录页和静态资源**：

```xml
<filter-mapping>
    <filter-name>AuthFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

排除逻辑一般在过滤器代码里判断 `uri` 白名单（或使用 `request.getServletPath()`），因为 Servlet 规范没有提供"排除 URL 模式"的配置项。

### 6.3 请求耗时统计过滤器（后置处理的典型用法）

```java
public class CostTimeFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        long begin = System.currentTimeMillis();
        try {
            chain.doFilter(request, response);
        } finally {
            // 用 finally 保证即使后续抛异常也能记录耗时
            long cost = System.currentTimeMillis() - begin;
            System.out.println(request.getRemoteAddr() + " cost " + cost + " ms");
        }
    }
}
```

这是"后置处理"价值最直观的例子：请求进入时记时间戳，响应返回后算差值。

### 6.4 控制台输出示例

三个过滤器按 A → B → C 声明，处理同一个请求时，控制台输出顺序如下：

```
MyFilterA: 请求进入
MyFilterB: 请求进入
MyFilterC: 请求进入
MyServlet: 处理业务
MyFilterC: 响应返回
MyFilterB: 响应返回
MyFilterA: 响应返回
```

这与前面图示一致，直观验证了"请求正序、响应逆序"。

## 七、Filter 与其它拦截机制的对比

| 机制 | 规范 | 拦截粒度 | 能否访问 Spring 容器 | 典型用途 |
| --- | --- | --- | --- | --- |
| Filter | Servlet 规范 | URL 级别，容器级 | 不能直接（需 `WebApplicationContextUtils`） | 编码、日志、鉴权、压缩 |
| Servlet 监听器 Listener | Servlet 规范 | 生命周期事件 | 能 | 应用启动初始化、Session 统计 |
| Spring Interceptor | Spring MVC | Controller 方法级 | 能 | 登录鉴权、权限、日志 |
| Spring AOP | Spring | 方法级 | 能 | 事务、日志、缓存 |

选择建议：

- 需要处理**静态资源请求**、**转发/包含（forward/include）请求**、在进入 Spring MVC 之前就处理，用 Filter。
- 只拦截 Controller 方法、需要拿到 `HandlerMethod` 和方法注解，用 Interceptor。
- 需要在 Service/DAO 层织入横切逻辑（如事务），用 AOP。

一个常见组合是：Filter 做编码与最外层鉴权，Interceptor 做细粒度权限，AOP 做事务和日志。

## 八、常见问题与注意事项

1. **必须调用 `chain.doFilter`**。忘记调用会导致请求卡死或返回空响应。鉴权失败要"短路"时，也不要误写 `chain.doFilter`。
2. **过滤器是单实例多线程的**。原文特别强调：过滤器逻辑与 Servlet 逻辑不同，它不依赖于任何用户状态信息，因为一个过滤器实例可能同时处理多个完全不同的请求。因此**不要在过滤器中使用可变的成员变量保存请求相关状态**（如"当前用户"），否则会产生线程安全问题。
3. **过滤器应当设计为在部署时很容易配置的形式**。原文指出：通过认真计划和使用初始化参数，可以得到复用性很高的过滤器。把可变部分（路径白名单、编码、开关）抽成 `<init-param>`，不要硬编码。
4. **顺序不可靠**。注解方式（`@WebFilter`）的顺序没有规范保证；需要严格顺序时用 web.xml 的 `<filter-mapping>` 顺序，或借助 `FilterRegistrationBean`（Spring Boot）的 `setOrder`。
5. **过滤器的 `<url-pattern>` 不支持排除**。想放行某些路径，只能在过滤器内部判断，或拆成多个 `<filter-mapping>`。
6. **编码设置要在读取参数之前**。`request.setCharacterEncoding()` 只对尚未解析的请求体有效，调用 `getParameter` 之后就晚了。
7. **`forward` 与 `include` 的重复过滤**。DispatcherType 默认是 `REQUEST`，即只过滤直接来自客户端的请求；`forward` 转发后的请求默认不会被同一过滤器再次处理。需要时用 `<dispatcher>FORWARD</dispatcher>` 显式声明：

   ```xml
   <filter-mapping>
       <filter-name>MyFilter</filter-name>
       <url-pattern>/*</url-pattern>
       <dispatcher>REQUEST</dispatcher>
       <dispatcher>FORWARD</dispatcher>
   </filter-mapping>
   ```

8. **异常处理**。过滤器里抛出的异常不会进入 Spring MVC 的 `@ControllerAdvice`，除非把 `HandlerExceptionResolver` 显式配置到 Filter 中。实践中建议过滤器内自己捕获并转为合适的响应。
9. **与 Spring 整合**。在 Spring Boot 中注册 Filter 推荐用 `FilterRegistrationBean`，可以明确设置顺序和 URL 模式；单纯使用 `@Component` 把 Filter 注册为 Bean 时，Spring Boot 会自动注册它，映射为 `/*`，且顺序不直观。
10. **性能**。过滤器处于所有请求的必经之路，任何同步阻塞操作（查数据库、调远程接口）都会拖慢整体吞吐。过滤器里应只做轻量判断，重活交给异步或业务层。

## 九、小结

- Filter 是 Servlet 规范提供的横切拦截机制，位于客户端与 Web 应用之间，既能拦截请求也能拦截响应。
- 多个 Filter 组成过滤器链，**顺序由 web.xml 中 `<filter-mapping>` 的声明顺序决定**；请求正序进入、响应逆序返回，最先截获请求的过滤器最后处理响应。
- 实现方式是实现 `javax.servlet.Filter`（新版本为 `jakarta.servlet.Filter`），重写 `init`/`doFilter`/`destroy`，并在 web.xml 中用 `<filter>` 声明、`<filter-mapping>` 绑定到 `<servlet-name>` 或 `<url-pattern>`。
- `chain.doFilter` 是链式放行的关键，前置逻辑写在它之前，后置逻辑写在它之后，不调用即短路。
- 过滤器实例是单例、并发复用的，不能保存请求级状态；应通过 `<init-param>` 做配置化以提高复用性。
- 注解方式方便但顺序无保证，生产环境要严格控制顺序时优先使用 web.xml 或 `FilterRegistrationBean`。

## 相关笔记

- [tomcat-apache](tomcat-apache.md)
- [tomcat-server.xml](tomcat-server.xml.md)
- [tomcat-server处理一个http请求的过程](tomcat-server%E5%A4%84%E7%90%86%E4%B8%80%E4%B8%AAhttp%E8%AF%B7%E6%B1%82%E7%9A%84%E8%BF%87%E7%A8%8B.md)
- [tomcat-启动过程](tomcat-%E5%90%AF%E5%8A%A8%E8%BF%87%E7%A8%8B.md)
- [tomcat-部署方式](tomcat-%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F.md)
