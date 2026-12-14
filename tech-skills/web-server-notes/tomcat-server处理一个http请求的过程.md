---
title: Tomcat<Server处理一个http请求的过程>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<Server处理一个http请求的过程>

## 一、背景

要排查"请求为什么 404"、"请求为什么打到这个 Servlet"、"响应是谁写入的"这类问题，最有效的办法是把 Tomcat 处理一次 HTTP 请求的完整链路走一遍。这篇笔记以一个具体请求为例，逐层拆解请求从网卡到 Servlet、再从 Servlet 回到浏览器的全过程。

## 二、原始的 13 步流程

假设来自客户的请求为：`http://localhost:8080/wsota/wsota_index.jsp`

1) 请求被发送到本机端口 8080，被在那里侦听的 Coyote HTTP/1.1 Connector 获得

2) Connector 把该请求交给它所在的 Service 的 Engine 来处理，并等待来自 Engine 的回应

3) Engine 获得请求 localhost/wsota/wsota_index.jsp，匹配它所拥有的所有虚拟主机 Host

4) Engine 匹配到名为 localhost 的 Host（即使匹配不到也把请求交给该 Host 处理，因为该 Host 被定义为该 Engine 的默认主机）

5) localhost Host 获得请求 /wsota/wsota_index.jsp，匹配它所拥有的所有 Context

6) Host 匹配到路径为 /wsota 的 Context（如果匹配不到就把该请求交给路径名为 "" 的 Context 去处理）

7) path="/wsota" 的 Context 获得请求 /wsota_index.jsp，在它的 mapping table 中寻找对应的 servlet

8) Context 匹配到 URL PATTERN 为 `*.jsp` 的 servlet，对应于 JspServlet 类

9) 构造 HttpServletRequest 对象和 HttpServletResponse 对象，作为参数调用 JspServlet 的 doGet 或 doPost 方法

10) Context 把执行完了之后的 HttpServletResponse 对象返回给 Host

11) Host 把 HttpServletResponse 对象返回给 Engine

12) Engine 把 HttpServletResponse 对象返回给 Connector

13) Connector 把 HttpServletResponse 对象返回给客户 browser

## 三、分层解读

上面 13 步可以按职责拆成四个阶段：

| 阶段 | 涉及组件 | 核心职责 |
| --- | --- | --- |
| 接入 | Connector（Coyote） | 监听端口、TCP 握手、解析 HTTP 报文、封装 Request/Response |
| 路由 | Engine → Host → Context | 按域名 → 上下文路径 → URL 模式逐级定位目标 |
| 执行业务 | Wrapper（Servlet） | 调用 Filter 链与 Servlet 的 service 方法 |
| 回写 | Context → Host → Engine → Connector | 逐层返回响应，Connector 把响应写回 Socket |

### 3.1 接入阶段：Connector 在做什么

对应第 1、2 步。

**Coyote** 是 Tomcat 的连接器框架名称，它内部又分三层：

- **Endpoint**：负责 TCP/IP 层——监听端口、接受连接、读写 Socket。它只关心字节流，不懂 HTTP。
- **Processor**：负责 HTTP 协议层——把字节流解析成 `org.apache.coyote.Request` 和 `org.apache.coyote.Response`，处理请求行、请求头、请求体、Chunked 编码、Keep-Alive 等。
- **Adapter**（`CoyoteAdapter`）：负责把 Coyote 的 Request/Response 适配成 Servlet 规范的 `HttpServletRequest`/`HttpServletResponse`，然后交给容器。

所以第 1 步"被 Coyote HTTP/1.1 Connector 获得"精确地说，是被 Connector 里的 Endpoint 拿到 Socket，Processor 解析出 HTTP 报文，Adapter 完成 Servlet 化。

第 2 步"交给它所在的 Service 的 Engine 来处理，并等待来自 Engine 的回应"，说明 Connector 本身不做业务，它只负责协议转换与转发，真正的处理在容器（Container）里。

### 3.2 路由阶段：三级容器逐级匹配

对应第 3～8 步。

Tomcat 的容器是一棵树：

```
Engine（引擎，Service 内唯一）
  └── Host（虚拟主机，对应域名）
        └── Context（Web 应用，对应上下文路径）
              └── Wrapper（Servlet，对应 URL 模式）
```

每一层都只做一件事——**按自己那一维度的信息匹配，并把请求交给下一层**：

| 层级 | 匹配依据 | 匹配失败时 |
| --- | --- | --- |
| Engine → Host | HTTP `Host` 请求头 | 交给 `defaultHost` 指定的默认 Host |
| Host → Context | URL 中的上下文路径（前缀） | 交给 `path=""` 的根应用（ROOT） |
| Context → Wrapper | Servlet 映射表（`mapping table`） | 交给默认 Servlet（DefaultServlet） |

这就是第 4、6、8 步中"即使匹配不到也…"、"如果匹配不到就…"、"Context 匹配到…"的由来——**每一层都有兜底**，保证请求不会被无声丢弃。

**Context 的 mapping table** 是什么？应用启动时，Tomcat 会解析 `WEB-INF/web.xml` 中所有的 `<servlet>` 与 `<servlet-mapping>`（以及 `@WebServlet` 注解），建立一张"URL 模式 → Servlet"的映射表。查找时遵循 Servlet 规范定义的优先级：

1. 精确匹配（`/a/b`）
2. 最长前缀匹配（`/a/*` 优先于 `/*`）
3. 扩展名匹配（`*.jsp`、`*.do`）
4. 默认匹配（`/`）

`*.jsp` 是 Tomcat 内置的映射（声明在 `conf/web.xml` 中，对应 `org.apache.jasper.servlet.JspServlet`），所以第 8 步能匹配到 JspServlet。

### 3.3 执行阶段：Filter 链与 Servlet

对应第 9 步。

这里要补充原文没展开的细节：在 Context 匹配到 Wrapper 之后、真正调用 Servlet 之前，Tomcat 会先构造 **FilterChain**，按 web.xml 中 `<filter-mapping>` 的声明顺序依次执行匹配的 Filter，最后调用 Servlet 的 `service` 方法。

```java
// 概念示意（非 Tomcat 源码）
FilterChain chain = ApplicationFilterFactory.createFilterChain(request, wrapper, servlet);
chain.doFilter(request, response);
```

对于 JSP，请求会落到 `JspServlet`，它负责：

1. 定位 JSP 源文件
2. 由 Jasper 编译器把 JSP 翻译成 Java 源码（`.java`）
3. 编译成 class 文件并加载
4. 实例化并调用它的 `_jspService(request, response)` 方法
5. 把结果写入响应

编译产物默认放在 `work/Catalina/localhost/wsota/org/apache/jsp/` 目录下。**JSP 第一次访问慢，之后快**就是因为这个编译只发生一次（源码未变化时直接复用 class）。

`doGet` / `doPost` 的选择由 `HttpServlet.service()` 根据请求方法决定，然后分派到对应的 `doXxx` 方法。

### 3.4 回写阶段：响应逐层返回

对应第 10～13 步。

响应对象沿着容器树逐层向上返回。这里有个容易误解的点：**响应不是在最后才一次性写入 Socket 的**。

实际上，Servlet 写出响应体时（例如 `response.getWriter().write(...)`、`response.getOutputStream().write(...)`），数据会先进入 Coyote 的输出缓冲区，缓冲区满了（或 `flush()`、请求结束时）就写回 Socket。所以：

- 大响应可能分多次写回客户端。
- 一旦响应头已经提交（commit），再调用 `response.sendRedirect()`、`setStatus()` 都会抛出 `IllegalStateException`。
- `response.setContentType()` / `setHeader()` 必须在写入响应体之前调用才有效。

第 13 步"Connector 把 HttpServletResponse 对象返回给客户 browser"，实际是 Connector 通过 Socket 把 HTTP 响应报文写出。

## 四、完整链路示意图

```
浏览器
  │  GET /wsota/wsota_index.jsp HTTP/1.1
  │  Host: localhost:8080
  ▼
[Connector:8080]  Endpoint(TCP) → Processor(HTTP) → CoyoteAdapter
  │
  ▼
[Engine "Catalina"]  按 Host 头匹配 → localhost
  │
  ▼
[Host "localhost"]  按路径前缀匹配 Context → /wsota
  │
  ▼
[Context "/wsota"]  查 mapping table → *.jsp → JspServlet
  │
  ▼
[Wrapper(JspServlet)]  构建 FilterChain → Filter1 → Filter2 → JspServlet.service()
  │                                                     ↓
  │                                              _jspService() 写出响应
  ▼
[Context] ← [Host] ← [Engine] ← [Connector]
  │
  ▼
浏览器收到 HTML
```

## 五、动手验证：观察每一层

### 5.1 准备示例应用

目录结构：

```
$CATALINA_HOME/webapps/wsota/
├── wsota_index.jsp
└── WEB-INF/
    └── web.xml
```

`wsota_index.jsp`：

```jsp
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<head><title>wsota</title></head>
<body>
<h1>Hello from wsota</h1>
<p>contextPath = <%= request.getContextPath() %></p>
<p>servletPath = <%= request.getServletPath() %></p>
<p>requestURI  = <%= request.getRequestURI() %></p>
<p>serverName  = <%= request.getServerName() %>:<%= request.getServerPort() %></p>
</body>
</html>
```

启动并访问：

```bash
$CATALINA_HOME/bin/startup.sh
curl -i http://localhost:8080/wsota/wsota_index.jsp
```

典型输出（节选，具体数值以实际环境为准）：

```
HTTP/1.1 200
Content-Type: text/html;charset=UTF-8
Content-Length: xxx
Date: ...

<html>
<head><title>wsota</title></head>
<body>
<h1>Hello from wsota</h1>
<p>contextPath = /wsota</p>
<p>servletPath = /wsota_index.jsp</p>
<p>requestURI  = /wsota/wsota_index.jsp</p>
<p>serverName  = localhost:8080</p>
</body>
</html>
```

可以看到 URL 被拆成了 `contextPath`（`/wsota`）和 `servletPath`（`/wsota_index.jsp`），这正是 Host 匹配 Context、Context 匹配 Servlet 时的切分方式。

### 5.2 观察容器日志

启动时的日志会逐层打印部署信息，例如（措辞随版本略有差异）：

```
INFO: Starting Servlet Engine: Apache Tomcat/x.y.z
INFO: Starting ProtocolHandler ["http-nio-8080"]
INFO: Deploying web application directory [/opt/tomcat/webapps/wsota]
INFO: Deployment of web application directory [...] has finished in [xx] ms
INFO: Server startup in [xxx] milliseconds
```

从这几行能直接对应到链路上的组件：ProtocolHandler 对应 Connector，Servlet Engine 对应 Engine，Deploying web application 对应 Context。

### 5.3 验证兜底行为

1. **访问不存在的应用**：`curl -i http://localhost:8080/nosuchapp/a.jsp` → 返回 404，说明 Host 找不到对应 Context，且没有可回退的 ROOT 应用。
2. **访问 ROOT 应用**：`curl -i http://localhost:8080/index.jsp` → 交给 `path=""` 的 Context。
3. **访问不存在的域名**：用 `curl -H "Host: unknown.com" http://localhost:8080/wsota/wsota_index.jsp` → 仍由 `defaultHost`（localhost）处理，这就是第 4 步"即使匹配不到也把请求交给该 Host"的含义。

### 5.4 观察 JSP 编译产物

```bash
ls $CATALINA_HOME/work/Catalina/localhost/wsota/org/apache/jsp/
# wsota_index_jsp.class
# wsota_index_jsp.java
```

删除这些文件后再访问，Tomcat 会重新编译。这解释了两个常见现象：

- 首次访问 JSP 明显变慢（编译耗时）。
- 修改 JSP 后页面没变化，可能是编译缓存导致——清空 `work/` 对应目录即可强制重新编译。

## 六、请求路径的切分规则

理解请求流程的关键是搞清一个 URL 是如何被逐段消费的：

```
http://localhost:8080/wsota/wsota_index.jsp
        │        │     │          └── servletPath（Context 内，用于匹配 Servlet）
        │        │     └───────────── contextPath（Host 用于匹配 Context）
        │        └─────────────────── 端口（Connector 监听）
        └──────────────────────────── 主机名（Engine 用于匹配 Host）
```

Servlet 规范中几个相关方法的区别：

| 方法 | 返回值（以上例） | 说明 |
| --- | --- | --- |
| `getRequestURI()` | `/wsota/wsota_index.jsp` | 去掉协议、主机、端口后的完整路径 |
| `getContextPath()` | `/wsota` | 上下文路径 |
| `getServletPath()` | `/wsota_index.jsp` | 匹配 Servlet 的路径部分 |
| `getPathInfo()` | `null` | 仅在 `/*` 形式的映射下有值 |
| `getQueryString()` | `null` | `?` 之后的参数 |

这些方法在 Filter/Interceptor 里做路径判断时非常常用，但要注意**不要用 `getRequestURI()` 直接比较路径**，因为它包含 contextPath，容易漏判。

## 七、常见问题与注意事项

1. **404 排查顺序**：先看端口对不对（Connector 是否启动）→ Host 是否匹配 → Context 是否部署 → Servlet 映射是否存在。日志里的 `org.apache.catalina.core.StandardContext` 相关信息通常能定位。
2. **默认 Host 兜底导致"域名配错也能访问"**：很多人在 Nginx 配错 `server_name` 时仍能访问到 Tomcat，就是因为 Engine 的 `defaultHost` 兜底。生产环境要注意把默认 Host 指向一个明确的"拒绝访问"应用。
3. **多应用时 Context 匹配失败的行为**：不是一定返回 404，若存在 ROOT 应用会交给 ROOT，ROOT 应用再找不到资源才返回 404。
4. **`*.jsp` 映射是内置的**：`conf/web.xml` 中默认有 JspServlet 的 `*.jsp` 和 `*.jspx` 映射；应用自己的 `WEB-INF/web.xml` 会与全局 web.xml 合并（应用定义的优先）。
5. **响应已提交后的操作无效**：写出响应体并 flush 之后，再 `sendRedirect`、改状态码、改 Content-Type 都会抛 `IllegalStateException` 或静默无效。
6. **JSP 编译目录权限**：`work/` 目录必须可写，否则 JSP 编译失败报错。
7. **中文与编码**：Tomcat 8+ 的 URI 解码默认 UTF-8；更早版本默认 ISO-8859-1，需要在 Connector 上显式配置 `URIEncoding="UTF-8"`。**以具体版本为准**。
8. **Keep-Alive 与线程**：默认开启 Keep-Alive，一个 TCP 连接上的多个请求可能由同一线程处理，因此**请求级状态必须存在 `request` 或 `ThreadLocal` 中并及时清理**，不能放在 Servlet 实例字段里（Servlet 是单例多线程的）。
9. **内部类名与包名**：Tomcat 9 及以前使用 `org.apache.catalina.*`；Tomcat 10+ 部分 API 迁移到 `jakarta.*` 命名空间。**升级时以具体版本的迁移说明为准**。
10. **不要在 Servlet 里长时间阻塞**：因为一个请求一个线程，长时间阻塞会耗尽线程池，导致新请求排队甚至被拒。

## 八、小结

- Tomcat 处理一次 HTTP 请求的链路是：**Connector（接入与协议解析）→ Engine（按 Host 头选虚拟主机）→ Host（按路径前缀选应用）→ Context（按映射表选 Servlet）→ Wrapper（Filter 链 + Servlet 执行）→ 逐层返回 → Connector 写回 Socket**。
- 每一层都有兜底：Engine 有 `defaultHost`，Host 有 `path=""` 的根 Context，Context 有默认 Servlet，所以"匹配不到"通常不是直接失败，而是回退到默认组件。
- Coyote Connector 内部再分 Endpoint（TCP/IP）、Processor（HTTP）、Adapter（Servlet 适配）三层，是理解"Tomcat 同时实现了 TCP/IP 和 HTTP 协议"的关键。
- JSP 请求由内置的 JspServlet 处理，首次访问需要经 Jasper 编译，产物位于 `work/` 目录。
- 理解 `contextPath` / `servletPath` / `requestURI` 的切分规则，是写好路径匹配逻辑和排查 404 的基础。

## 相关笔记

- [tomcat-apache](tomcat-apache.md)
- [tomcat-filter](tomcat-filter.md)
- [tomcat-server.xml](tomcat-server.xml.md)
- [tomcat-启动过程](tomcat-%E5%90%AF%E5%8A%A8%E8%BF%87%E7%A8%8B.md)
- [tomcat-部署方式](tomcat-%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F.md)
