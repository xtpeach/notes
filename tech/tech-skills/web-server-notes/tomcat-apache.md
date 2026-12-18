---
title: Tomcat<apache>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<apache>

> **一句话**：Tomcat 是 Java Servlet/JSP 容器，Apache httpd 是通用 Web 服务器，两者同属 Apache 基金会但架构上毫无依赖；生产上常由前者做静态与接入、后者跑动态业务。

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

```mermaid
flowchart TD
    B["浏览器"] -->|HTTP/HTTPS :80/:443| A["Apache httpd<br/>（C 语言编写）"]
    A --> S1["静态资源<br/>HTML/CSS/JS/图片"]
    A --> LB["负载均衡 / SSL 卸载"]
    LB -->|mod_jk| T1["Tomcat :8009<br/>AJP 协议"]
    LB -->|mod_proxy_ajp| T1
    LB -->|mod_proxy_http| T2["Tomcat :8080<br/>HTTP 协议"]
    T1 --> J["Servlet / JSP / WebSocket"]
    T2 --> J
```

图解说明：

- 两条链路都是**独立的操作系统进程**，Apache 通过网络协议与 Tomcat 通信，不是函数调用。
- AJP 是 Tomcat 专有的二进制协议，比 HTTP 更省解析开销，但需要两边都支持（`mod_jk` 或 `mod_proxy_ajp`）。
- `mod_proxy_http` 走标准 HTTP，配置最简单、跨语言通用，代价是文本协议解析开销略大。
- 现在更多项目直接用 Nginx 替代 Apache 做这一层，因为 Nginx 在高并发静态资源与反代场景下更轻量。

```text
Apache httpd 与 Tomcat 的定位差异

                Apache httpd                     Apache Tomcat
编写语言        C                                Java
核心能力        通用 Web 服务器                  Servlet/JSP 容器
擅长            静态文件、SSL、虚拟主机、         运行 Java Web 应用、
                负载均衡、URL 重写               JSP 编译、WebSocket
处理模型        事件驱动 / 多进程多线程          一请求一线程 + NIO Endpoint
默认端口        80 / 443                         8080（HTTP）、8009（AJP）
能否独立对外    能                               能（但静态资源性能较弱）
是否互相依赖    否                               否
共同点          同属 Apache 软件基金会，Apache License 2.0

一句话区分：httpd 是「送文件的」，Tomcat 是「跑 Java 代码的」。
```

图解说明：

- 两者唯一的共同点是**归属同一个基金会**，技术栈、进程模型、擅长场景完全不相干。
- Tomcat 也能直接对外监听 80/8080，只是静态资源性能不如专业 Web 服务器，所以生产上常前置一层。
- 「Tomcat 处理静态 HTML 不如 Apache」的原因是它要经过完整的容器链路与对象分配，而非 IO 模型落后。
- 判断该用谁：纯静态站点用 httpd/Nginx；Java 动态应用必须用 Servlet 容器（Tomcat 或同类）。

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

```text
同一次页面请求，两条不同的路

GET /index.html          GET /api/orders?page=1
      │                          │
      ▼                          ▼
  Nginx :80                  Nginx :80
      │ location /static/         │ location /api/
      ▼                          ▼
  直接读磁盘返回              proxy_pass → Tomcat :8080
  （sendfile、缓存头、gzip）      ↓
      │                     Connector → Engine → Host
      │                          → Context → Filter → Servlet
      ▼                          ↓
  浏览器                    业务代码 → 响应 JSON → 原路返回
```

图解说明：

- 静态资源由 Nginx 直接从磁盘返回，**完全不进入 Tomcat**，这是分流的核心价值。
- 动态请求仍要走完整的容器链路，中间有对象分配与线程调度开销。
- 页面加载通常两者兼有：首屏 HTML/JS/CSS 走静态路径，接口数据走动态路径，分流后 Tomcat 只承担后者。
- 分流之后 Tomcat 的压力曲线会明显变平——很多「Tomcat 扛不住」的结论其实是被静态资源拖垮的。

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

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant N as Nginx :80
    participant T as Tomcat :8080
    participant V as RemoteIpValve
    participant A as 应用
    B->>N: GET /api/orders
    Note over N: 静态资源已在前置 location 分流
    N->>T: proxy_pass，转发请求
    Note over N,T: 附加 X-Forwarded-For: 客户端IP<br/>X-Real-IP / X-Forwarded-Proto / Host
    T->>V: 请求进入 Host/Context 管道
    V->>V: 读取 X-Forwarded-For<br/>替换 request.getRemoteAddr()
    V->>A: 交给 Filter/Servlet
    A-->>T: 响应
    T-->>N: 响应
    N-->>B: 响应
```

图解说明：

- 若不传 `X-Forwarded-*` 头，应用里拿到的客户端 IP 是 Nginx 的内网地址，日志与风控判断全部失真。
- 只传头还不够：Tomcat 侧需要 `RemoteIpValve`（或应用自己解析）才会把 `getRemoteAddr()` 换成真实 IP。
- `X-Forwarded-For` 是**可伪造**的，只有在可信代理链上才应采信；Nginx 侧要用 `$proxy_add_x_forwarded_for` 追加而非直接覆盖。
- `X-Forwarded-Proto` 决定应用判断 http/https，缺失会导致重定向回到 http 或 Cookie 的 Secure 标记失效。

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

```mermaid
flowchart TD
    C["客户端"] --> N["Nginx / Apache<br/>负载均衡器"]
    N -->|轮询/权重| T1["Tomcat 节点 1"]
    N -->|轮询/权重| T2["Tomcat 节点 2"]
    N -->|轮询/权重| T3["Tomcat 节点 3"]
    T1 --> R["共享 Session 存储<br/>（Redis / Spring Session）"]
    T2 --> R
    T3 --> R
    T1 -.方案二.-> S["Session 粘性<br/>ip_hash / sticky"]
    S -.同一客户端固定到同一节点.-> T1
```

图解说明：

- Session 粘性最简单，但节点挂掉时落在该节点的会话全部丢失，且扩容/缩容会打乱映射。
- Session 共享（存 Redis）让节点**无状态化**，任何节点都能处理任何请求，是目前更推荐的做法。
- 容器级组播复制依赖网络广播，跨机房不可用、节点多了开销明显，实际生产已较少采用。
- 无论哪种方案，`jvmRoute` 之类的节点标识要与负载均衡器的粘性配置保持一致，否则粘性不会生效。

### 5.4 三种前置服务器的对比

| 维度 | Apache httpd | Nginx | Tomcat 直出 |
| --- | --- | --- | --- |
| 定位 | 通用 Web 服务器 | 反向代理 + 静态资源服务器 | Servlet 容器 |
| 静态资源性能 | 好 | 很好（sendfile、零拷贝） | 一般 |
| 反向代理能力 | 模块化（mod_proxy/mod_jk） | 原生强项，配置简洁 | 不适合做反代 |
| 与 Tomcat 通信 | AJP（mod_jk/mod_proxy_ajp）或 HTTP | HTTP（proxy_pass） | — |
| SSL 卸载 | 支持 | 支持，常用 | 支持但通常不在这里做 |
| 动态内容 | 需转给后端 | 需转给后端 | 自己处理 |
| 典型用法 | 遗留系统、与 PHP 共存 | 绝大多数 Java 项目的默认前置 | 内网服务、Spring Boot 内嵌 |

> 表中能力描述为通用结论，具体模块与参数以各软件的具体版本文档为准。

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

## 六.1 能力边界速记

```mermaid
mindmap
  root((Tomcat 的定位))
    实现了什么
      Servlet 规范
      JSP 规范
      EL 表达式
      WebSocket
    没实现什么
      EJB 容器
      JTA 分布式事务托管
      JMS 消息服务
      容器级 JavaMail 集成
    擅长
      轻量启动快
      开源免费
      Spring Boot 默认内嵌
      开发调试友好
    不擅长
      海量静态资源
      高并发长连接保持
      自身做负载均衡
      图形化运维（依赖 manager 应用）
    常见搭配
      Nginx 反代
      Apache + AJP
      Redis 共享 Session
      CDN 托管静态资源
```

图解说明：

- Tomcat 是**规范实现**而不是全功能应用服务器：EJB、JMS 这类能力它一律没有，这是「轻量」的代价。
- Spring 技术栈普及后，应用不再依赖容器提供的重量级服务，Tomcat 因此成为事实上的默认选择。
- 「不擅长」里最常被忽视的是它**不能自己给自己做负载均衡**——集群必须靠前置的 Nginx/Apache/HAProxy。
- 与 Nginx 搭配是当前主流：Nginx 管接入、静态资源与 TLS，Tomcat 只管 Java 业务。

## 七、小结

- Tomcat 是 Apache 软件基金会的开源项目，是 Java Servlet、JSP、EL、WebSocket 规范的参考实现，以 Apache License 2.0 发布。
- 它由 Java 编写，运行前必须有匹配的 Java 运行环境。
- 它与 Apache HTTP Server 是两个完全不同的软件：前者是 Servlet 容器，后者是通用 Web 服务器。
- Tomcat 轻量、免费、启动快，是中小型系统和 JSP/Servlet 开发调试的首选，也因 Spring Boot 的普及成为 Java Web 的事实标准内嵌容器。
- Tomcat 能处理静态 HTML，但性能不如专业 Web 服务器；生产上通常由 Nginx/Apache 前置，负责静态资源、SSL、负载均衡，Tomcat 专注动态业务。
- 版本与规范对应关系、AJP 默认行为等随版本变化，实践中务必以具体版本的官方文档为准。

## 相关笔记

- [tomcat-filter](tomcat-filter.md)
- [tomcat-server.xml](tomcat-server-xml.md)
- [tomcat-server处理一个http请求的过程](tomcat-http-request-processing.md)
- [tomcat-启动过程](tomcat-startup-process.md)
- [tomcat-部署方式](tomcat-deployment-methods.md)
