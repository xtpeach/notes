---
title: Tomcat<Filter>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<Filter>

> **一句话**：Filter 是 Servlet 规范给的「横切逻辑插槽」——在请求进 Servlet 前、响应出容器前各插一刀，链式编排，正序进、逆序出。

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

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as Filter A
    participant B as Filter B
    participant D as Filter C
    participant S as Servlet
    C->>A: 请求
    A->>A: 前置处理（doFilter 之前）
    A->>B: chain.doFilter
    B->>B: 前置处理
    B->>D: chain.doFilter
    D->>D: 前置处理
    D->>S: chain.doFilter
    S->>S: service() 业务处理
    S-->>D: 返回
    D->>D: 后置处理（doFilter 之后）
    D-->>B: 返回
    B->>B: 后置处理
    B-->>A: 返回
    A->>A: 后置处理
    A-->>C: 响应
```

图解说明：

- 整条链是**一次嵌套的调用栈**：`A.doFilter` 里调 `chain.doFilter`，后者又调 `B.doFilter`……Servlet 返回后调用栈逐层回退。
- 「正序进、逆序出」不是容器特意排序，而是调用栈回退的自然结果——所以后置处理的顺序必然与前置相反。
- 只有 `chain.doFilter` 被调用到的那一层才会继续向下；任一层不调用，请求就停在那里。
- 后置处理是统计耗时、压缩响应、统一追加响应头的最佳位置，因为此时响应内容已经产生。

```mermaid
flowchart TD
    R["请求进入 Filter"] --> F["执行 doFilter 之前的代码<br/>（前置处理）"]
    F --> Q{"是否调用 chain.doFilter?"}
    Q -->|是| N["交给下一个 Filter<br/>或最终 Servlet"]
    N --> B["返回后执行 doFilter 之后的代码<br/>（后置处理）"]
    B --> E["响应写回客户端"]
    Q -->|否：鉴权失败/参数非法| X["直接 sendRedirect 或写错误码<br/>请求被短路"]
    X --> E2["后续 Filter 与 Servlet 均不执行"]
```

图解说明：

- 「短路」是 Filter 最有价值的能力之一：鉴权失败时不需要跑任何后续逻辑，也不该让请求继续下沉。
- 短路时**必须自己把响应写完整**（状态码/重定向/错误页），否则客户端会拿到空响应。
- 忘记调用 `chain.doFilter` 是最常见的低级 bug，表现为「页面一片空白且无异常」。
- `finally` 块里的后置逻辑（耗时统计）不受短路影响，因为短路只是 `return`，`finally` 仍会执行。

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

### 4.1 Filter 的生命周期与接口结构

```mermaid
stateDiagram-v2
    [*] --> 已声明: web.xml &lt;filter&gt; 或 @WebFilter
    已声明 --> 实例化: 应用启动，容器 new 一个实例
    实例化 --> 已初始化: init(FilterConfig) 读取 init-param
    已初始化 --> 拦截中: 每个匹配请求调用 doFilter
    拦截中 --> 拦截中: 并发多线程同时调用，单实例多线程
    拦截中 --> 已销毁: 应用停止/卸载
    已销毁 --> [*]: destroy() 释放资源
```

图解说明：

- `init` 与 `destroy` 在整个应用生命周期内**各只调用一次**，`doFilter` 才是每个请求都调用的。
- 容器对同一个 `<filter>` 只创建**一个实例**，所有请求并发调用它的 `doFilter`——这就是不能用成员变量存请求状态的根本原因。
- 初始化参数在 `init` 时读取后通常存成 `final` 字段，之后 `doFilter` 只读不写，因此是线程安全的。
- `destroy` 是释放连接池、线程、缓存的时机；应用热部署时它也会被调用。

```mermaid
classDiagram
    class Filter {
        <<interface>>
        +init(FilterConfig)
        +doFilter(ServletRequest, ServletResponse, FilterChain)
        +destroy()
    }
    class FilterConfig {
        <<interface>>
        +getFilterName()
        +getInitParameter(String)
        +getInitParameterNames()
        +getServletContext()
    }
    class FilterChain {
        <<interface>>
        +doFilter(ServletRequest, ServletResponse)
    }
    class MyFilter {
        -encoding
        +init(FilterConfig)
        +doFilter(req, resp, chain)
        +destroy()
    }
    Filter <|.. MyFilter
    MyFilter --> FilterConfig : init 时读取
    MyFilter --> FilterChain : doFilter 时放行
    FilterChain --> Filter : 指向下一个
    FilterChain --> Servlet : 链尾
```

图解说明：

- `FilterConfig` 只在 `init` 阶段有意义，是容器把 `<init-param>` 递给过滤器的通道。
- `FilterChain` 是链式调用的关键，它内部持有「下一个是谁」的信息，可以是下一个 Filter，也可以是最终的 Servlet。
- 应用开发者只实现 `Filter`，`FilterChain` 与 `FilterConfig` 由容器提供，不要自己实现。
- 类图里的箭头方向说明了依赖关系：过滤器依赖容器提供的两个接口，容器负责把它们串起来。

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

```text
url-pattern 四种匹配方式（与 Servlet 映射规则一致）

请求路径 /book/list

① 精确匹配   /book/list         ✔ 命中（优先级最高）
② 前缀匹配   /book/*            ✔ 命中（次之，取最长前缀）
             /book              ✘ 注意：/book/* 也能匹配 /book 本身
③ 扩展名匹配 *.jsp              ✘ 路径不是 .jsp 结尾
④ 默认匹配   /                  ✘ 只在前面都没命中时兜底

同一个 mapping 里写多个 pattern = 「或」关系
  <url-pattern>/book/*</url-pattern>
  <url-pattern>/admin/*</url-pattern>   → 命中任意一个即过滤

不支持的写法（常见错误）
  ✘ 排除某路径：Servlet 规范没有 <exclude-url-pattern>
     → 只能在 Filter 代码里判断白名单
  ✘ /book/*.jsp 这种混合写法
```

图解说明：

- 匹配优先级是「精确 > 最长前缀 > 扩展名 > 默认」，所以 `/book/*` 一定排在 `/*` 前面生效。
- 过滤器的匹配发生在 Servlet 匹配**之前**，因此过滤器看到的是完整请求路径，Servlet 拿到的是去掉了前缀的部分。
- 规范没有提供排除语法，这是工程上最常遇到的限制——白名单通常写成 `<init-param>` 配置，在代码里判断。
- 注意 `/book/*` 匹配 `/book` 本身（规范规定如此），做白名单时容易漏掉这个边界。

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

### 7.1 Filter 与 Servlet 的对比

| 维度 | Filter | Servlet |
| --- | --- | --- |
| 规范角色 | 横切拦截器，不产出业务内容 | 业务处理者，产出响应 |
| 接口方法 | `init` / `doFilter` / `destroy` | `init` / `service` / `destroy` |
| 调用方式 | 容器把 `FilterChain` 交给它，由它决定是否放行 | 容器直接调用 `service`，无链可放行 |
| 匹配依据 | `<filter-mapping>` 的 `<url-pattern>` 或 `<servlet-name>` | `<servlet-mapping>` 的 `<url-pattern>` |
| 数量关系 | 一个请求可命中 0..N 个 Filter | 一个请求最终命中 1 个 Servlet |
| 生命周期 | 应用启动即初始化（早于 Servlet 加载） | 首次被请求时加载（懒加载，可用 `load-on-startup` 提前） |
| 能否短路 | 能，不调用 `chain.doFilter` 即终止 | 不能 |
| 能否访问静态资源 | 能，`/*` 也能拦到 DefaultServlet 的请求 | 需自己映射 |
| 线程安全要求 | 单实例多线程，禁止保存请求级状态 | 同样单实例多线程，禁止保存请求级状态 |

### 7.2 三层拦截的嵌套关系

```mermaid
flowchart TD
    R["HTTP 请求"] --> F1["Filter 1<br/>编码设置"]
    F1 --> F2["Filter 2<br/>最外层鉴权"]
    F2 --> DS["DispatcherServlet<br/>（Spring MVC 的 Servlet）"]
    DS --> I1["Interceptor preHandle"]
    I1 --> C["Controller 方法"]
    C --> A["AOP 切面<br/>事务/日志/缓存"]
    A --> S["Service / DAO"]
    S --> A2["AOP 后置"]
    A2 --> C2["Controller 返回"]
    C2 --> I2["Interceptor postHandle / afterCompletion"]
    I2 --> F3["Filter 后置处理"]
    F3 --> P["响应写回"]
```

图解说明：

- 三层的位置关系是**由外到内**：Filter 在容器层、Interceptor 在 DispatcherServlet 内部、AOP 在方法调用层。
- 越靠外越「通用」，越靠内越「业务」：编码、压缩、跨域在最外层；权限、参数校验在中间；事务、缓存在最内层。
- Filter 看不到 `HandlerMethod`、看不到方法注解，所以做不了「按方法名鉴权」；Interceptor 可以。
- 反过来，Filter 能拦到静态资源与 forward/include 请求，而 Interceptor 只对进入 DispatcherServlet 的请求生效。

```mermaid
mindmap
  root((Filter 使用要点))
    必做
      调用 chain.doFilter
      编码设置放最前
      线程安全设计
      配置化 init-param
    常见用途
      编码统一
      登录鉴权
      耗时统计
      响应压缩
      XSS 清洗
      跨域头
    坑
      忘记 doFilter 空白页
      成员变量存请求状态
      注解顺序无保证
      url-pattern 不支持排除
      forward 请求默认不过滤
      阻塞操作拖慢吞吐
    与 Spring 整合
      FilterRegistrationBean 设顺序
      @Component 自动注册为 /*
      拿 Bean 用 WebApplicationContextUtils
```

图解说明：

- 「必做」三条是底线：放行、编码顺序、线程安全——任一条出错都会造成难以定位的线上问题。
- 「坑」里的 `forward` 默认不过滤最隐蔽：站内转发后的请求不会重新走同一批 Filter，需要显式配 `<dispatcher>FORWARD</dispatcher>`。
- Spring Boot 里用 `@Component` 注册 Filter 会得到 `/*` 映射且顺序不直观，务必改用 `FilterRegistrationBean` 显式设 `setOrder`。
- 过滤器处在所有请求的必经之路上，任何同步 IO（查库、调接口）都会放大成全局延迟，重活要下沉或异步。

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
- [tomcat-server.xml](tomcat-server-xml.md)
- [tomcat-server处理一个http请求的过程](tomcat-http-request-processing.md)
- [tomcat-启动过程](tomcat-startup-process.md)
- [tomcat-部署方式](tomcat-deployment-methods.md)
