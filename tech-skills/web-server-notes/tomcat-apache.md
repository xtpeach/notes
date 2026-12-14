---
title: Tomcat<apache>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<apache>

## 一、Tomcat 是什么

Tomcat 是 Apache 软件基金会（Apache Software Foundation）的 Jakarta 项目中的一个核心项目，由 Apache、Sun 和其他一些公司及个人共同开发而成。

Tomcat 服务器是一个免费的开放源代码的 Web 应用服务器。

Tomcat 软件是 Java 编写的，所以要运行 Tomcat 程序需要 Java 运行环境（JRE 或 JDK）。

Apache Tomcat 官方给出的定义是：

> The Apache Tomcat® software is an open source implementation of the Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket technologies. The Java Servlet, JavaServer Pages, Java Expression Language and Java WebSocket Specifications are developed under the Java Community Process.

> The Apache Tomcat software is developed in an open and participatory environment and released under the Apache License version 2. The Apache Tomcat project is intended to be a collaboration of the best-of-breed developers from around the world. We invite you to participate in this open development project.

> Apache Tomcat software powers numerous large-scale, mission-critical web applications across range of industries and organiztions. Some of these users and their stories are listed on the PoweredBy wiki page.

> Apache Tomcat, Tomcat, Apache. The Apache feather, and the Apache Tomcat project logo are trademarks of the Apache Software Foundation.

用中文概括，Tomcat 是 Java Servlet、JavaServer Pages（JSP）、Java Expression Language（EL）和 Java WebSocket 这几项技术的**开源参考实现**，而这些规范本身由 Java 社区过程（Java Community Process，JCP）制定。Tomcat 以 Apache License 2.0 协议发布，可以免费用于商业用途。

## 二、Tomcat 与 Apache 的关系

这是初学者最容易混淆的一点：**Apache Tomcat 不是 Apache HTTP Server**。

- Apache HTTP Server（常简称 Apache、httpd）是一个用 C 语言编写的通用 Web 服务器，擅长处理静态资源（HTML、图片、CSS、JS）。
- Apache Tomcat 是一个用 Java 编写的 Servlet/JSP 容器，也就是所谓的应用服务器（Application Server / Servlet Container）。

它们都属于 Apache 软件基金会，这是两者唯一的"血缘关系"，在架构上没有依赖。

原文中的说法可以这样理解：

> Tomcat 很受广大程序员的喜爱，因为它运行时占用的系统资源小，扩展性好，支持负载平衡与邮件服务等开发应用系统常用的功能；而且它还在不断的改进和完善中，任何一个感兴趣的程序员都可以更改它或再其中加入新的功能。

> Tomcat 是一个小型的轻量级应用服务器，在中小型系统和并发访问用户不是很多的场合下被普遍使用，是开发和调试 JSP 程序的首选。对于一个初学者来说，可以这样认为，当在一台机器上配置好 Apache 服务器，可利用它响应对 HTML 页面的访问请求。实际上 Tomcat 部分是 Apache 服务器的扩展，但它是独立运行的，所以当你运行 Tomcat 时，它实际上作为一个与 Apache 独立的进程单独运行的。

> 这里的诀窍是，当配置正确时，Apache 为 HTML 页面服务，而 Tomcat 实际上运行 JSP 页面和 Servlet。另外 Tomcat 和 IIS、Apache 等 Web 服务器一样，具有处理 HTML 页面的功能，另外，它还是一个 Servlet 和 JSP 容器，独立的 Servlet 容器是 Tomcat 的默认模式。不过，Tomcat 处理静态 HTML 的能力不如 Apache 服务器。

也就是说，在经典的组合方案里：

```
浏览器 ──HTTP──> Apache httpd（80 端口，静态资源、负载均衡、SSL）
                    │  AJP / mod_jk / mod_proxy_ajp / mod_proxy_http
                    ▼
                 Tomcat（8009 或 8080 端口，Servlet / JSP 动态内容）
```

Apache 负责静态文件、SSL 卸载、请求分发；Tomcat 专注动态内容。两者是**各自独立的进程**，通过 AJP 协议或 HTTP 协议反向代理串联。

需要说明的是，随着 Tomcat 自身性能的提升和 Nginx 的普及，越来越多项目直接用 Nginx 做反向代理（`proxy_pass` 到 Tomcat 的 8080），不再使用 Apache + AJP 的经典组合。

## 三、Tomcat 的技术定位

### 3.1 Servlet 容器，而非完整 Java EE 容器

Tomcat 实现了 Servlet、JSP、EL、WebSocket 规范，但它**不实现**完整的 Java EE（现 Jakarta EE）能力，例如：

- EJB（Enterprise JavaBean）容器 —— 不支持
- JTA 分布式事务的完整托管 —— 不支持（可自行集成第三方实现）
- JMS 消息服务 —— 不支持
- 完整的 JavaMail 容器级集成 —— 不支持（但 JavaMail API 本身是普通 Java 库，Web 应用可以自行引入使用）

早期的 J2EE 时代，BEA WebLogic、IBM WebSphere、JBoss 等是完整的企业级应用服务器，Tomcat 只是其中最轻量的那一类。但随着 Spring + Spring Boot 技术栈的普及，应用不再依赖容器提供的重量级服务，Tomcat 反而因为轻量、开源、启动快成为事实上的默认选择。

> 说明：Tomcat 版本与规范版本的对应关系随版本演进（例如 Tomcat 8.5 对应 Servlet 3.1，Tomcat 9 对应 Servlet 4.0，Tomcat 10 及以上对应 Jakarta Servlet 5.0+，包名从 `javax.servlet` 变为 `jakarta.servlet`）。**具体对应关系以具体版本的官方文档为准**。

### 3.2 与"Java Web 服务器"的差别

Tomcat 自己就能监听 HTTP 端口并直接对外提供服务（默认 8080），因此它可以**独立运行**，不需要前置 Apache/Nginx。这也是它被称为"Web 应用服务器"的原因：它同时具备 Web 服务器（处理 HTTP）和应用容器（运行 Servlet）两重身份。

不过，"能处理静态 HTML"不等于"擅长处理静态 HTML"。原因有两点：

1. 静态资源由 DefaultServlet 处理，涉及 IO 拷贝、缓存策略、Range 请求等，Tomcat 的实现不如 Nginx/Apache 专门优化过的高效 IO 模型（epoll、sendfile 等）。
2. 静态资源在 Tomcat 中仍然要经过完整的 Connector → Engine → Host → Context → Wrapper 容器链路，中间对象的分配开销大于专业静态服务器。

生产环境中把静态资源交给 Nginx/CDN，动态请求才转给 Tomcat，是业界通行做法。

## 四、目录结构与基本使用

解压 Tomcat 压缩包后，典型目录如下：

| 目录 | 说明 |
| --- | --- |
| `bin/` | 启动、关闭脚本（Windows 下 `startup.bat`/`shutdown.bat`，Linux 下 `startup.sh`/`shutdown.sh`）以及 `catalina.sh`/`catalina.bat` |
| `conf/` | 配置文件，主要是 `server.xml`、`web.xml`、`context.xml`、`catalina.properties`、`tomcat-users.xml`、`logging.properties` |
| `lib/` | Tomcat 自身依赖的 jar 包，应用可通过 `common` 类加载器共享 |
| `webapps/` | 默认的应用部署目录，`ROOT` 是默认根应用 |
| `work/` | Tomcat 的工作目录，JSP 编译后的 Servlet 源码与 class 就在这里（`work/Catalina/<host>/<app>/org/apache/jsp/`） |
| `logs/` | 日志目录，`catalina.out`、`localhost.<date>.log`、`localhost_access_log.<date>.txt` 等 |
| `temp/` | 运行时临时文件 |

### 4.1 安装与启动

前提：已安装与 Tomcat 版本匹配的 JDK，并正确设置了 `JAVA_HOME`（推荐）或 `JRE_HOME`。

```bash
# 1. 解压（Linux/macOS）
tar -zxvf apache-tomcat-x.y.z.tar.gz -C /opt

# 2. 配置环境变量（按实际路径与版本修改）
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
export CATALINA_HOME=/opt/apache-tomcat-x.y.z

# 3. 启动
$CATALINA_HOME/bin/startup.sh

# 4. 查看日志确认启动结果
tail -f $CATALINA_HOME/logs/catalina.out
```

启动成功后日志末尾会出现类似 `Server startup in [xxx] milliseconds` 的输出（不同版本措辞略有差异）。

Windows 下对应：

```bat
set JAVA_HOME=C:\Program Files\Java\jdk-17
set CATALINA_HOME=D:\apache-tomcat-x.y.z
%CATALINA_HOME%\bin\startup.bat
```

访问 `http://localhost:8080/` 看到 Tomcat 欢迎页即表示启动成功。

### 4.2 三种常见启动方式的区别

```bash
# 方式一：startup.sh —— 内部调用 catalina.sh start，后台运行，日志写 catalina.out
$CATALINA_HOME/bin/startup.sh

# 方式二：catalina.sh run —— 前台运行，日志直接打到控制台，容器化场景常用
$CATALINA_HOME/bin/catalina.sh run

# 方式三：catalina.sh start —— 与 startup.sh 等价
$CATALINA_HOME/bin/catalina.sh start
```

容器化（Docker/Kubernetes）场景通常用 `catalina.sh run` 作为 `CMD`，因为前台进程才能被容器运行时正确托管生命周期。

### 4.3 修改端口

默认 HTTP 端口是 8080。修改 `conf/server.xml` 中的 Connector：

```xml
<!-- conf/server.xml -->
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443" />
```

把 `port` 改成 `80` 即可让 Tomcat 直接占用 80 端口（Linux 下绑定 1024 以下端口需要 root 或 `CAP_NET_BIND_SERVICE` 能力，生产上更推荐用 Nginx 监听 80 再转发）。

## 五、Tomcat 的典型生产架构

### 5.1 Nginx 反向代理 Tomcat（最常见）

```nginx
upstream tomcat_backend {
    server 127.0.0.1:8080;
    keepalive 64;
}

server {
    listen 80;
    server_name example.com;

    # 静态资源直接由 Nginx 处理，不落到 Tomcat
    location /static/ {
        root /var/www/html;
        expires 7d;
    }

    # 动态请求反向代理给 Tomcat
    location / {
        proxy_pass http://tomcat_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
    }
}
```

说明：

- `X-Forwarded-For` 让 Tomcat 侧能拿到真实客户端 IP；Tomcat 需要在 Connector 上配置 `remoteIpValve`（或应用层读取该头）才会把 `request.getRemoteAddr()` 替换为真实 IP。
- 静态资源分离后，Tomcat 只需关注业务逻辑，整体吞吐通常会明显提升。

### 5.2 Apache httpd + AJP（经典老方案）

Apache 侧通过 `mod_proxy_ajp` 转发：

```apache
# httpd.conf
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_ajp_module modules/mod_proxy_ajp.so

<Proxy *>
    Require all granted
</Proxy>

ProxyPass /app ajp://127.0.0.1:8009/app
ProxyPassReverse /app ajp://127.0.0.1:8009/app
```

Tomcat 侧需要开启 AJP Connector（Tomcat 9 及以前版本在 `server.xml` 中默认带有 AJP 1.3 Connector，端口 8009，且往往带 `address="::"` 之类配置；Tomcat 8.5.51/9.0.31 之后出于安全考虑默认只监听 localhost 或需要显式配置 secret）。**AJP 的默认配置与安全要求随版本变化较大，务必以具体版本的官方文档为准**。

### 5.3 多实例与负载均衡

Tomcat 本身**不是**负载均衡器，"支持负载平衡"指的是它能被前置的 Nginx/Apache/HAProxy 组成集群：

```nginx
upstream tomcat_cluster {
    server 10.0.0.11:8080 weight=1;
    server 10.0.0.12:8080 weight=1;
    server 10.0.0.13:8080 weight=1;
}
```

集群部署时要注意会话（Session）一致性问题，常见方案：

1. **Session 粘性**（Nginx `ip_hash` / `sticky`）：简单但节点故障时会丢会话。
2. **Session 共享**：借助 Spring Session + Redis 之类的方案把 Session 存到外部存储，节点无状态化。这是目前更推荐的做法。
3. **容器级复制**（Tomcat 自带的 `DeltaManager`/`BackupManager` 组播复制）：配置复杂、广播开销大，实际生产中已较少使用。

## 六、常见问题与注意事项

1. **端口冲突**：启动报 `Address already in use`，说明 8080（或 8005、8009）被占用。`server.xml` 中 `Server` 元素的 `port`（默认 8005，shutdown 命令端口）同样容易冲突。生产环境通常会改掉或用 `-1` 关闭 shutdown 端口。
2. **`JAVA_HOME` 未设置**：脚本会报 `Neither the JAVA_HOME nor the JRE_HOME environment variable is defined`。可在 `bin/setenv.sh`（Windows 为 `setenv.bat`）中设置，避免污染全局环境。
3. **内存不足**：默认堆大小较小（随 JDK 版本与 Tomcat 版本不同而不同），大应用容易 `OutOfMemoryError: Java heap space`。通过 `CATALINA_OPTS` 调整：

   ```bash
   export CATALINA_OPTS="-Xms512m -Xmx2048m -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m -Dfile.encoding=UTF-8"
   ```

4. **修改 JSP 后不生效**：JSP 被编译后缓存到 `work/` 目录，开发时修改不生效，可以清空 `work/` 对应应用的目录，或确认 `development` 参数（`conf/web.xml` 中 `JspServlet` 的 `init-param`）的设置。
5. **中文乱码**：涉及请求编码、响应编码、文件编码三处。统一使用 UTF-8：页面 `<meta charset="UTF-8">`、请求 `request.setCharacterEncoding("UTF-8")`、响应 `response.setContentType("text/html;charset=UTF-8")`，并确认 JVM 的 `-Dfile.encoding=UTF-8`。
6. **静态资源性能**：如前所述，不要把 Tomcat 当静态文件服务器用。图片、视频、前端打包产物应放 Nginx 或 CDN。
7. **版本与规范对应**：包名 `javax.servlet` 与 `jakarta.servlet` 的切换是 Tomcat 9 → 10 的重大变化，升级前必须评估依赖兼容性。**以具体版本的迁移说明为准**。
8. **安全基线**：修改默认管理端口、关闭或限制 manager 应用（`tomcat-users.xml` 中不要保留弱口令）、删除 `webapps` 下不需要的示例应用（`docs`、`examples`、`manager`、`host-manager`）。

## 七、小结

- Tomcat 是 Apache 软件基金会的开源项目，是 Java Servlet、JSP、EL、WebSocket 规范的参考实现，以 Apache License 2.0 发布。
- 它由 Java 编写，运行前必须有匹配的 Java 运行环境。
- 它与 Apache HTTP Server 是两个完全不同的软件：前者是 Servlet 容器，后者是通用 Web 服务器。
- Tomcat 轻量、免费、启动快，是中小型系统和 JSP/Servlet 开发调试的首选，也因 Spring Boot 的普及成为 Java Web 的事实标准内嵌容器。
- Tomcat 能处理静态 HTML，但性能不如专业 Web 服务器；生产上通常由 Nginx/Apache 前置，负责静态资源、SSL、负载均衡，Tomcat 专注动态业务。
- 版本与规范对应关系、AJP 默认行为等随版本变化，实践中务必以具体版本的官方文档为准。

## 相关笔记

- [tomcat-filter](tomcat-filter.md)
- [tomcat-server.xml](tomcat-server.xml.md)
- [tomcat-server处理一个http请求的过程](tomcat-server%E5%A4%84%E7%90%86%E4%B8%80%E4%B8%AAhttp%E8%AF%B7%E6%B1%82%E7%9A%84%E8%BF%87%E7%A8%8B.md)
- [tomcat-启动过程](tomcat-%E5%90%AF%E5%8A%A8%E8%BF%87%E7%A8%8B.md)
- [tomcat-部署方式](tomcat-%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F.md)
