---
title: Tomcat<Filter>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<Filter>

Tomcat<Filter>

过滤器（Filter）的概念：

· 过滤器位于客户端和 web 应用程序之间，用于检查和修改两者之间流过的请求和响应。

· 在请求到达 Servlet/JSP 之前，过滤器截获请求。

· 在响应送给客户端之前，过滤器截获响应。

· 多个过滤器形成一个过滤器链，过滤器链中不同过滤器的先后顺序由部署文件 web.xml 中过滤器映射<filter-mapping>的顺序决定。

· 最先截获客户端请求的过滤器将最后截获 Servlet/JSP 的响应信息。

过滤器的链式结构

可以为一个 Web 应用组件部署过滤器，这些过滤器组成一个过滤器链，每个过滤器只执行某个特定的擦操作或者检查。这样请求在达到被访问的目标之前，需要经过这个过滤器链。

实现过滤器：

public class MyFilter implements Filter {

public void init(FilterConfig fc) {

//过滤器初始化代码

}

public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {

//在这里可以对客户端请求进行检查

//沿过滤器链将请求传递到下一个过滤器。

chain.doFilter(request, response);

//在这里可以对响应进行处理

}

public void destroy( ) {

//过滤器被销毁时执行的代码

}

}

在 Web 应用中使用过滤器需要实现 javax.servlet.Filter 接口，实现 Filter 接口中所定义的方法，并在 web.xml 中进行部署过滤。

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

针对一个Servlet做过滤

<filter-mapping>

<filter-name>MyFilter</filter-name>

<servlet-name>MyServlet</servlet-name>

</filter-mapping>

针对URL Pattern做过滤

<filter-mapping>

<filter-name>MyFilter</filter-name>

<url-pattern>/book/*</url-pattern>

</filter-mapping>

<filter-mapping>标记是有先后顺序的，它的声明顺序说明容器是如何形成过滤链的。过滤器应当设计为在部署时很容易配置的形式。通过认真计划和使用初始化参数，可以得到服用性很高的过滤器。过滤器逻辑与 Servlet 逻辑不同，它不依赖于任何用户状态信息，因为一个过滤器实例可能同时处理多个完全不同的请求。
