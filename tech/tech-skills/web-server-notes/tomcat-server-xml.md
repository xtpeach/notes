---
title: Tomcat<server.xml>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<server.xml>

> **一句话**：`server.xml` 就是 Tomcat 运行时对象图的声明式描述——XML 的嵌套关系等于对象的父子关系，属性等于 setter 调用。

## 一、server.xml 是什么

`conf/server.xml` 是 Tomcat 的**主配置文件**。Tomcat 启动时由 `Catalina` 类解析这个文件，用它描述的组件结构在 JVM 里搭出整个服务器：监听哪些端口、用什么协议、有哪些虚拟主机、每个应用放在哪里。

与其他配置文件的关系：

| 文件 | 作用 |
| --- | --- |
| `conf/server.xml` | 服务器级结构：Server / Service / Connector / Engine / Host |
| `conf/web.xml` | 全局默认的 Servlet/Filter/Listener 配置，所有应用都会继承 |
| `conf/context.xml` | 全局默认的 Context 配置（数据源等），可被应用自己的 `META-INF/context.xml` 覆盖 |
| `conf/tomcat-users.xml` | 管理应用（manager/host-manager）的用户、密码、角色 |
| `conf/catalina.properties` | 类加载器配置、系统属性 |
| `conf/logging.properties` | 日志框架（java.util.logging）配置 |

一个重要原则：**server.xml 里的元素层级关系就是 Tomcat 运行时对象的父子关系**。看懂了嵌套结构，就看懂了 Tomcat 的骨架。

## 二、整体结构鸟瞰

`server.xml` 的元素层级是固定的，大致如下：

```
<Server>                          整个 Tomcat 实例
 └── <Service>                    一组 Connector + 一个 Container
      ├── <Connector/>            监听端口、处理协议（可以有多个）
      ├── <Connector/>
      └── <Engine>                容器顶层
           └── <Host>             虚拟主机（可以有多个）
                └── <Context>     Web 应用（可以有多个）
                     └── <Wrapper>  Servlet（由容器自动生成，不在配置里直接写）
```

```mermaid
flowchart TD
    SRV["&lt;Server port shutdown&gt;<br/>整个 Tomcat 实例"]
    SRV --> L["&lt;Listener/&gt; ×N<br/>生命周期监听器"]
    SRV --> GNR["&lt;GlobalNamingResources&gt;<br/>全局 JNDI 资源"]
    SRV --> SVC["&lt;Service name&gt;<br/>Connector 组 + 一个容器"]
    SVC --> CN1["&lt;Connector port=8080&gt;<br/>HTTP/1.1"]
    SVC --> CN2["&lt;Connector port=8443&gt;<br/>HTTPS"]
    SVC --> CN3["&lt;Connector port=8009&gt;<br/>AJP/1.3"]
    SVC --> ENG["&lt;Engine defaultHost&gt;<br/>顶层容器（唯一）"]
    ENG --> RL["&lt;Realm/&gt; 认证域"]
    ENG --> VL["&lt;Valve/&gt; 阀门"]
    ENG --> HST["&lt;Host name appBase&gt;<br/>虚拟主机"]
    HST --> CTX["&lt;Context path docBase&gt;<br/>Web 应用"]
    CTX -.运行时自动生成.-> WR["&lt;Wrapper&gt;<br/>Servlet（不在 server.xml 里写）"]
```

图解说明：

- 只有 `<Engine>` 及其下的 `<Host>`/`<Context>` 是**容器**；`<Server>` 和 `<Service>` 不是容器，所以不能挂 `<Valve>`。
- `<Connector>` 挂在 `<Service>` 下、与 `<Engine>` 平级——这就是「多个入口共用一个容器」的配置表达。
- `<Listener>` 和 `<GlobalNamingResources>` 是 `<Server>` 的直接子元素，位置不能挪到 `<Service>` 里。
- `<Wrapper>` 那一层是虚线：它由应用自己的 `WEB-INF/web.xml` 或 `@WebServlet` 生成，不在 `server.xml` 中出现。

```text
元素父子关系速查（✔ = 允许，✘ = 不允许）

父元素            允许的子元素
──────────────────────────────────────────────
<Server>          <Listener> ✔  <GlobalNamingResources> ✔  <Service> ✔
                  <Connector> ✘  <Engine> ✘  <Valve> ✘
<Service>         <Connector> ✔  <Engine> ✔（且必须只有一个）
                  <Listener> ✘  <Valve> ✘
<Engine>          <Host> ✔  <Realm> ✔  <Valve> ✔  <Listener> ✔
<Host>            <Context> ✔  <Valve> ✔  <Alias> ✔
<Context>         <Resource> ✔  <ResourceLink> ✔  <Environment> ✔
                  <Valve> ✔  <Manager> ✔  <Realm> ✔  <Listener> ✔

记忆法：越往下的层，能挂的「横切组件」（Valve/Realm/Listener）越多；
        越往上的层（Server/Service）只负责装配，不参与请求处理。
```

图解说明：

- `<Valve>` 最早只能出现在 Engine 这一层，往下每一级容器都能挂；它的作用范围就是它所在的那一层。
- `<Server>` 与 `<Service>` 上写 `<Valve>` 会被忽略或报错，这是原文「Server/Service 自身不是容器」那条注记的实际后果。
- `<Context>` 下挂的 `<Resource>`（数据源）只对本应用可见，`<GlobalNamingResources>` 才是全局的。

用一段完整的最小配置举例：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Server port="8005" shutdown="SHUTDOWN">
  <Listener className="org.apache.catalina.startup.VersionLoggerListener" />
  <Listener className="org.apache.catalina.core.AprLifecycleListener" SSLEngine="on" />
  <Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" />
  <Listener className="org.apache.catalina.mbeans.GlobalResourcesLifecycleListener" />
  <Listener className="org.apache.catalina.core.ThreadLocalLeakPreventionListener" />

  <GlobalNamingResources>
    <Resource name="UserDatabase" auth="Container"
              type="org.apache.catalina.UserDatabase"
              description="User database that can be updated and saved"
              factory="org.apache.catalina.users.MemoryUserDatabaseFactory"
              pathname="conf/tomcat-users.xml" />
  </GlobalNamingResources>

  <Service name="Catalina">
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
    <Engine name="Catalina" defaultHost="localhost">
      <Realm className="org.apache.catalina.realm.LockOutRealm">
        <Realm className="org.apache.catalina.realm.UserDatabaseRealm"
               resourceName="UserDatabase" />
      </Realm>
      <Host name="localhost" appBase="webapps"
            unpackWARs="true" autoDeploy="true">
        <Valve className="org.apache.catalina.valves.AccessLogValve"
               directory="logs"
               prefix="localhost_access_log" suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />
      </Host>
    </Engine>
  </Service>
</Server>
```

下面按元素逐层展开。

## 三、`<Server>...</Server>` 元素

它代表整个容器，是 Tomcat 实例的顶层元素，由 `org.apache.catalina.Server` 接口来定义，它包含一个（或多个）`<Service>` 元素，并且不能作为任何元素的子元素。一个"Server"是一个完整的 JVM 独立组件，它可以包含一个或多个"Service"实例。服务器在指定的端口上监听 shutdown 命令。

*注意："Server"自身不是一个"Container"（容器），因此在这里你不可以定义诸如"Value"（Valve）或者"Loggers"子组件。*

### 3.1 常用属性

| 属性 | 说明 |
| --- | --- |
| `port` | 监听 shutdown 命令的端口，默认为 `8005`。设为 `-1` 表示禁用 shutdown 端口 |
| `shutdown` | 关闭命令字符串，默认为 `SHUTDOWN`。向该端口发送此字符串即可优雅关闭 Tomcat |
| `className` | 实现类，默认 `org.apache.catalina.core.StandardServer` |

示例：

```xml
<Server port="8005" shutdown="SHUTDOWN">
```

关闭方式：

```bash
# 方式一：执行脚本（脚本内部就是向 shutdown 端口发字符串）
$CATALINA_HOME/bin/shutdown.sh

# 方式二：手工发送
echo "SHUTDOWN" | nc localhost 8005
```

### 3.2 安全注意

shutdown 端口是**无认证**的，任何能连到该端口的人都可以关掉你的 Tomcat。生产环境的常见做法：

- 把 `port` 改为 `-1` 关闭该端口，改用 `catalina.sh stop`（注意：禁用后 `shutdown.sh` 也会失效，需要用 `kill`）。
- 或者保持 `port` 但只允许本机访问（用防火墙限制）。
- 或者修改 `shutdown` 字符串为复杂随机值（安全性提升有限，因为端口本身无认证）。

### 3.3 Server 的子元素

- `<Service>`：一个或多个。
- `<Listener>`：生命周期监听器，用于在各生命周期阶段执行初始化动作。常见的有 `VersionLoggerListener`（打印版本信息）、`JreMemoryLeakPreventionListener`（防止 JRE 内存泄漏）、`ThreadLocalLeakPreventionListener`（防止 ThreadLocal 泄漏）、`AprLifecycleListener`（APR/native 库相关）。
- `<GlobalNamingResources>`：全局 JNDI 资源，最常见的用途是定义 `UserDatabase`，供 `UserDatabaseRealm` 做认证。

### 3.4 shutdown 端口的工作方式

```mermaid
sequenceDiagram
    participant U as 运维/脚本
    participant SH as shutdown.sh
    participant P as Server（8005）
    participant E as Engine/Host/Context
    U->>SH: 执行 shutdown.sh
    SH->>P: 连接 8005，发送 "SHUTDOWN"
    P->>P: await() 读到命令，退出阻塞
    P->>E: 逐层触发 stop()（先 Context 后 Host 后 Engine）
    E-->>P: 资源释放完成
    P->>P: destroy()，JVM 退出
    Note over P: 端口无认证，谁连上都能关
```

图解说明：

- `shutdown` 端口的协议极简：**连上、发字符串、服务器读到就退出**，没有任何认证或加密。
- 关闭顺序与启动相反，是**自底向上**的：先停应用（Context），再停虚拟主机，最后停 Engine 和 Connector。
- 优雅停机的价值在于让 Context 有机会执行 `ServletContextListener.contextDestroyed` 和 Filter 的 `destroy()`，把连接池、线程等资源释放掉。
- 生产环境要么 `port="-1"` 彻底禁用（此时 `shutdown.sh` 失效，只能 `kill`），要么用防火墙限制只允许本机访问。

## 四、`<Service>...</Service>` 元素

该元素由 `org.apache.catalina.Service` 接口定义，它包含一个 `<Engine>` 元素，以及一个或多个 `<Connector>`，这些 Connector 元素共享同一个 Engine 元素。一个"Service"是一个或多个共用一个单独"Container"（容器）的"Connectors"组合，因此，应用程序在容器中可见。通常，这个容器是一个"Engine"（引擎），但这不是必须的。

*注意：一个"Service"自身不是一个容器，因此，在这个级别上你不可定义诸如"Values"（Valve）或"Loggers"子组件。*

### 4.1 常用属性

| 属性 | 说明 |
| --- | --- |
| `name` | Service 的名字，默认为 `Catalina`，会体现在工作目录和日志路径中（如 `work/Catalina/...`） |
| `className` | 实现类，默认 `org.apache.catalina.core.StandardService` |

### 4.2 为什么要多个 Connector

同一个 Service 下的所有 Connector 都指向同一个 Engine，因此**同一套应用可以被多种协议/端口访问**：

```xml
<Service name="Catalina">
  <!-- HTTP：直接对外，或给前置 Nginx 通过 HTTP 反代 -->
  <Connector port="8080" protocol="HTTP/1.1"
             connectionTimeout="20000" redirectPort="8443" />

  <!-- HTTPS：直接处理 TLS -->
  <Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
             SSLEnabled="true" scheme="https" secure="true"
             keystoreFile="conf/localhost-rsa.jks" keystorePass="changeit"
             clientAuth="false" sslProtocol="TLS" />

  <!-- AJP：给前置 Apache httpd 通过 mod_proxy_ajp 调用 -->
  <Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />

  <Engine name="Catalina" defaultHost="localhost">
    <!-- ... -->
  </Engine>
</Service>
```

三个 Connector 处理的是同一份应用，只是入口不同。

```mermaid
flowchart LR
    B["浏览器"] -->|HTTP :8080| C1["Connector 8080"]
    B -->|HTTPS :8443| C2["Connector 8443"]
    H["Apache httpd"] -->|AJP :8009| C3["Connector 8009"]
    C1 --> E["同一个 Engine<br/>同一套应用"]
    C2 --> E
    C3 --> E
    E --> A1["/myapp"]
    E --> A2["/admin"]
```

图解说明：

- 三个 Connector **指向同一个 Engine**，因此不管从哪个端口进来，最终路由到的都是同一批 Context。
- 差异只在协议层：8080 走明文 HTTP、8443 自己做 TLS、8009 走 AJP 与 httpd 通信。
- 这也解释了为什么不能靠「换端口」来做应用隔离——隔离要靠多 Service 或多进程。
- 常见搭配是 8080 只监听内网给 Nginx 转发，8443 对外收 HTTPS，8009 在不用 Apache 时直接删掉。

### 4.2.1 一个请求如何被路由到具体应用

```mermaid
flowchart TD
    R["请求进入 Connector"] --> Q1{"Host 头<br/>匹配到哪个 &lt;Host&gt;?"}
    Q1 -->|匹配| H1["Host www.example.com"]
    Q1 -->|都不匹配| H2["Engine 的 defaultHost"]
    H1 --> Q2{"URL 前缀<br/>匹配哪个 &lt;Context&gt;?"}
    H2 --> Q2
    Q2 -->|匹配 /shop| C1["Context /shop"]
    Q2 -->|匹配 /admin| C2["Context /admin"]
    Q2 -->|无前缀| C3["Context ''（ROOT）"]
    C1 --> S["应用内再查 web.xml 的 servlet-mapping"]
```

图解说明：

- 路由是**逐级降维**的：Engine 用 `Host` 头选主机，Host 用路径前缀选应用，应用内再用映射表选 Servlet。
- 每一级都有兜底：`defaultHost`、`path=""` 的 ROOT 应用、默认 Servlet——所以配置写错时往往「能访问但内容不对」而不是直接报错。
- `<Host name>` 填的是**域名**（请求头里的 `Host`），不是 IP 也不是目录名，这是最常见的写错点。
- 想验证虚拟主机，本机改 hosts 文件把多个域名指向 `127.0.0.1` 是最快的办法。

### 4.3 多个 Service

一个 Server 下可以有多个 Service，各自有独立的 Engine 和应用集合，典型场景是同一进程内隔离两套应用：

```xml
<Server port="8005" shutdown="SHUTDOWN">
  <!-- 对外的业务应用 -->
  <Service name="Catalina">
    <Connector port="8080" protocol="HTTP/1.1" />
    <Engine name="Catalina" defaultHost="localhost">
      <Host name="localhost" appBase="webapps" />
    </Engine>
  </Service>

  <!-- 内部管理应用 -->
  <Service name="Internal">
    <Connector port="8081" protocol="HTTP/1.1" />
    <Engine name="Internal" defaultHost="localhost">
      <Host name="localhost" appBase="internal-webapps" />
    </Engine>
  </Service>
</Server>
```

不过实践上更推荐**一个 Tomcat 一个 Service、多个实例多进程**的部署方式，隔离性和可运维性都更好。

## 五、`<Connector>` 元素

Connector 负责"接请求"，是唯一直接面向网络的组件。

### 5.1 常用属性

| 属性 | 说明 | 默认值（以具体版本为准） |
| --- | --- | --- |
| `port` | 监听端口 | 8080 |
| `protocol` | 协议处理器。`HTTP/1.1`、`AJP/1.3` 是简写，等价于指定对应的 `Http11Protocol`/`AjpProtocol` 实现类；也可写全限定名 | `HTTP/1.1` |
| `connectionTimeout` | 连接建立后等待请求数据的超时（毫秒） | 20000（部分版本 60000） |
| `maxThreads` | 线程池最大工作线程数 | 200 |
| `minSpareThreads` | 最小空闲线程数 | 10 |
| `acceptCount` | 线程池满时操作系统队列中可等待的连接数 | 100 |
| `maxConnections` | 同一时刻可接受的最大连接数 | NIO 下默认 8192 |
| `redirectPort` | 需要重定向到 HTTPS 时使用的端口 | 8443 |
| `URIEncoding` | URI 的解码字符集 | Tomcat 8+ 默认 UTF-8 |
| `maxPostSize` | POST 请求体最大字节数 | 2MB（部分版本更大） |
| `compression` | 是否开启响应压缩（`on`/`off`/`force`） | `off` |

### 5.2 线程池相关说明

Tomcat 的处理模型是"**一个请求一个线程**"（阻塞式）。因此并发能力主要由 `maxThreads` 决定：

- 线程数太小：请求排队，`acceptCount` 队列满了之后连接被拒绝。
- 线程数太大：上下文切换开销上升，内存占用增加。

调优经验：**不要盲目调大**。因为每个请求线程都会占用栈空间（默认 1MB），`maxThreads=1000` 意味着光线程栈就可能占用近 1GB 内存。应当结合业务是 IO 密集还是 CPU 密集来定，IO 密集可以适当调大，CPU 密集则应与 CPU 核数匹配。

### 5.3 NIO / NIO2 / APR 的区别

`protocol` 指定了 IO 模型：

- `org.apache.coyote.http11.Http11NioProtocol`（NIO，非阻塞 IO）：默认选择，Linux/Windows 通用，稳定性好。
- `org.apache.coyote.http11.Http11Nio2Protocol`（NIO2）：基于异步 IO，部分场景下表现更好。
- `org.apache.coyote.http11.Http11AprProtocol`（APR）：依赖 Tomcat Native（APR 库），通过操作系统级特性获得更好的 SSL 与静态文件性能，但需要额外部署 native 库，且 Tomcat 10.1 之后相关支持有所调整。**以具体版本文档为准**。

日常使用中，保持默认的 NIO 即可。

```text
Connector 的「连接」与「线程」是两条独立的预算

  maxConnections  ── 同时保持的连接总数（含空闲 Keep-Alive）
       │  超出 → 进入内核 accept 队列
       ▼
  acceptCount     ── 操作系统队列长度
       │  队列也满 → 连接被直接拒绝（Connection refused）
       ▼
  maxThreads      ── 同时在处理请求的线程数
       │  线程全忙 → 请求在 Tomcat 内部排队
       ▼
  minSpareThreads ── 预热的空闲线程数，减少突发请求时的建线程开销

  典型关系：maxConnections ≫ maxThreads
  因为 Keep-Alive 连接在两次请求之间只占连接、不占线程。
```

图解说明：

- 这三个参数**必须成对看**：只调 `maxThreads` 不调 `maxConnections`，多余的线程根本没有连接可处理。
- 请求被拒绝的两种表现不同：`Connection refused` 是内核队列满（`acceptCount` 不足），`503`/长时间等待是线程池满。
- 线程不是越多越好：每个线程默认约 1MB 栈，`maxThreads` 上千时内存开销要先算进预算。
- 判断依据是业务类型：IO 等待长（查库、调远程）可适当调大，纯 CPU 计算则与核数匹配更划算。

## 六、`<Engine>` 元素

Engine 是一个 Service 中**唯一的容器**（顶层容器），负责把 Connector 交来的请求分发到某个 Host。

```xml
<Engine name="Catalina" defaultHost="localhost" jvmRoute="node1">
  <!-- Host 定义 -->
</Engine>
```

| 属性 | 说明 |
| --- | --- |
| `name` | Engine 名称，用于日志和工作目录路径 |
| `defaultHost` | 当请求的 Host 头匹配不到任何 `<Host>` 时使用的默认虚拟主机，**必须**是已定义的某个 Host 的 `name` |
| `jvmRoute` | 集群场景下的节点标识，用于 Session 粘性（sticky session）路由，必须在集群内唯一 |

Engine 下可以定义 `<Realm>`（认证数据源）和 `<Valve>`（阀门，如访问日志），但不能再放 Connector。

## 七、`<Host>` 元素

Host 代表一个虚拟主机（站点），对应一个域名。

```xml
<Host name="www.example.com" appBase="/var/www/apps"
      unpackWARs="true" autoDeploy="true"
      xmlValidation="false" xmlNamespaceAware="false">
  <Context path="/shop" docBase="shop" />
  <Context path="/admin" docBase="admin" />
</Host>
```

| 属性 | 说明 |
| --- | --- |
| `name` | 域名，即请求中 `Host` 头要匹配的值 |
| `appBase` | 应用目录，Host 会自动扫描其下的子目录和 WAR 包 |
| `unpackWARs` | 是否把 WAR 自动解压成目录 |
| `autoDeploy` | 是否在运行期热部署（新增/修改应用立即生效） |
| `deployOnStartup` | 是否在启动时部署 `appBase` 下的应用 |
| `errorReportValveClass` | 错误页面阀门实现类 |

### 7.1 基于 Host 头的虚拟主机

浏览器访问 `http://www.a.com/` 时会带上 `Host: www.a.com`，Engine 据此选择对应 Host。要让本机测试生效，需要在 hosts 文件中添加映射：

```
127.0.0.1  www.a.com
127.0.0.1  www.b.com
```

然后在 server.xml 中定义两个 Host 即可。

### 7.2 关闭自动部署

生产环境建议关闭热部署，避免误放文件导致应用重启：

```xml
<Host name="localhost" appBase="webapps"
      unpackWARs="false" autoDeploy="false" deployOnStartup="true">
```

## 八、`<Context>` 元素

Context 代表一个 Web 应用。

```xml
<Context path="/myapp" docBase="/opt/apps/myapp"
         reloadable="false" crossContext="false">
  <Resource name="jdbc/myds" auth="Container" type="javax.sql.DataSource"
            maxTotal="20" maxIdle="5" maxWaitMillis="10000"
            username="app" password="secret"
            driverClassName="com.mysql.cj.jdbc.Driver"
            url="jdbc:mysql://127.0.0.1:3306/demo" />
</Context>
```

| 属性 | 说明 |
| --- | --- |
| `path` | 应用的访问路径（上下文路径）。空字符串 `""` 表示根应用 |
| `docBase` | 应用的物理目录或 WAR 文件路径，可以是绝对路径或相对 `appBase` 的路径 |
| `reloadable` | 是否在类文件变化时自动重新加载应用。**生产环境务必设为 false**，它会带来明显的性能开销 |
| `crossContext` | 是否允许跨应用访问（`ServletContext.getContext()`） |
| `useHttpOnly` | Session Cookie 是否加 HttpOnly 标记 |
| `sessionTimeout` | 会话超时（分钟） |

```mermaid
flowchart TD
    S1["① conf/Catalina/localhost/myapp.xml<br/>独立描述文件（推荐）"] --> M["合并后的 Context 配置"]
    S2["② server.xml 中的 &lt;Context&gt;<br/>需重启生效"] --> M
    S3["③ 应用内 META-INF/context.xml"] --> M
    S4["④ conf/context.xml 全局默认"] --> M
    S5["⑤ appBase 下目录/WAR 自动扫描"] --> M
    M --> R["运行时 StandardContext"]
```

图解说明：

- 序号越小优先级越高，**同一个属性被多处定义时，高优先级覆盖低优先级**。
- 实践中最容易踩的是「② 和 ⑤ 同时命中」：appBase 里已有同名目录，又在 server.xml 里写 `<Context>`，会导致应用被部署两份。
- ④ 是「所有应用的公共默认值」，比如统一的数据源、JNDI 资源；应用内 ③ 可以覆盖它。
- 推荐只用 ①：单文件、单应用、改了按 autoDeploy 重载，不触碰主配置，也不会连累整个 Service。

```text
Context 配置落在磁盘上的四个位置

$CATALINA_HOME/
├── conf/
│   ├── server.xml                 ← ② <Context> 写在这里（不推荐）
│   ├── context.xml                ← ④ 全局默认
│   └── Catalina/
│       └── localhost/
│           └── myapp.xml          ← ① 独立描述文件（推荐）
└── webapps/
    └── myapp/                     ← ⑤ 自动扫描的目录
        ├── META-INF/
        │   └── context.xml        ← ③ 应用内配置（随 war 一起发布）
        └── WEB-INF/
            └── web.xml            ← Servlet/Filter 声明（不是 Context 配置）
```

图解说明：

- 注意 ③ 随 war 包一起走，是「应用自带」的配置；②④ 属于容器侧，是「运维」的配置。
- ③ 的内容在 war 包内，升级应用时会被新包覆盖，所以**环境相关的配置不要放这里**。
- `conf/Catalina/localhost/` 这一层目录名来自 `<Engine name="Catalina">` 与 `<Host name="localhost">`，改了名字这个目录也要跟着改。
- `WEB-INF/web.xml` 管的是 Servlet/Filter/Listener，与 Context 级配置（数据源、资源引用）是两套东西，别混。

### 8.1 Context 的配置位置

Context 有多种配置来源，优先级从高到低大致为：

1. `conf/<engine>/<host>/<应用名>.xml`（独立的应用描述文件，推荐）
2. `server.xml` 中的 `<Context>` 元素
3. 应用内 `META-INF/context.xml`
4. `conf/context.xml`（全局默认）
5. `appBase` 下的目录/WAR 自动部署

> 注意：把 `<Context>` 直接写在 `server.xml` 里，修改后需要重启 Tomcat 才生效，且官方并不推荐（因为 `server.xml` 的修改会触发整个 Service 重载）。推荐用 `conf/Catalina/localhost/<name>.xml` 单独文件。

### 8.2 常见坑

- **同一个应用重复定义**：`path` 重复会导致启动报错 `Multiple Contexts have a path of "/xxx"`。
- **`path` 与 `docBase` 混淆**：`path` 是 URL 前缀，`docBase` 是磁盘路径，不要写反。
- **应用目录下的 `WEB-INF/web.xml` 缺失**：解压式部署必须包含 `WEB-INF` 目录结构。

## 九、其他重要元素

### 9.1 `<Realm>`（认证域）

Realm 提供用户、密码、角色的数据来源。

```xml
<!-- 基于 tomcat-users.xml 文件 -->
<Realm className="org.apache.catalina.realm.UserDatabaseRealm"
       resourceName="UserDatabase" />

<!-- 基于数据库 -->
<Realm className="org.apache.catalina.realm.JDBCRealm"
       driverName="com.mysql.cj.jdbc.Driver"
       connectionURL="jdbc:mysql://127.0.0.1:3306/auth"
       connectionName="app" connectionPassword="secret"
       userTable="users" userNameCol="username" userCredCol="password"
       userRoleTable="user_roles" roleNameCol="role" />
```

`LockOutRealm` 用于登录失败锁定，防止暴力破解。

### 9.2 `<Valve>`（阀门）

Valve 是 Tomcat 的拦截器，挂在容器（Engine/Host/Context）的 Pipeline 上。

```xml
<!-- 访问日志 -->
<Valve className="org.apache.catalina.valves.AccessLogValve"
       directory="logs" prefix="localhost_access_log" suffix=".txt"
       pattern="%h %l %u %t &quot;%r&quot; %s %b" />

<!-- 反向代理场景下还原真实客户端 IP -->
<Valve className="org.apache.catalina.valves.RemoteIpValve"
       protocolHeader="X-Forwarded-Proto"
       remoteIpHeader="X-Forwarded-For"
       proxiesHeader="X-Forwarded-By"
       internalProxies="10\.\d{1,3}\.\d{1,3}\.\d{1,3}|192\.168\.\d{1,3}\.\d{1,3}" />

<!-- 错误报告 -->
<Valve className="org.apache.catalina.valves.ErrorReportValve"
       showReport="false" showServerInfo="false" />
```

访问日志的 `pattern` 常用占位符：

| 占位符 | 含义 |
| --- | --- |
| `%h` | 远程主机名/IP |
| `%l` | 远程逻辑用户名（通常为 `-`） |
| `%u` | 认证后的用户名 |
| `%t` | 请求时间 |
| `%r` | 请求行（方法 + URI + 协议） |
| `%s` | HTTP 状态码 |
| `%b` | 响应体字节数（不含响应头） |
| `%D` | 请求处理耗时（毫秒） |

### 9.3 `<Listener>`

监听器在容器生命周期的特定阶段执行初始化工作。

```xml
<Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" />
<Listener className="org.apache.catalina.core.ThreadLocalLeakPreventionListener" />
<Listener className="org.apache.catalina.startup.VersionLoggerListener" />
```

> 不同的 Tomcat 版本自带的默认 Listener 集合不完全一致，升级时要留意官方 changelog。**以具体版本为准**。

## 十、常见问题与注意事项

1. **修改 server.xml 后必须重启**。Tomcat 不会自动重新加载 `server.xml`（相反，`<Context>` 的 `reloadable` 只针对类文件，不针对 server.xml）。
2. **XML 语法错误导致启动失败**。最常见的是标签未闭合、属性值没加引号、`&` 未转义为 `&amp;`。启动时 `catalina.out` 会给出 `SAXParseException` 及行列号。
3. **shutdown 端口冲突或暴露**。多实例部署在同一台机器时，每个实例的 `port` 必须不同。生产环境注意关闭或限制该端口。
4. **`defaultHost` 指向不存在的 Host** 会导致启动报错。
5. **端口冲突**：`Address already in use`。用 `netstat -ano | findstr 8080`（Windows）或 `ss -lntp | grep 8080`（Linux）排查。
6. **不要在 server.xml 里放敏感信息**。数据源密码写在 XML 里容易被泄露，建议用 `${}` 占位符 + 系统属性，或交给 Spring 等框架管理数据源。
7. **`reloadable="true"` 影响性能**。生产环境关闭；开发环境可以打开以提高调试效率。
8. **属性值随版本变化**。`maxThreads`、`maxConnections`、`connectionTimeout` 等默认值在不同 Tomcat 版本中调整过，**调优前务必以具体版本的官方文档为准**，不要照搬旧版本参数。
9. **AJP Connector 的默认行为**。较新的 Tomcat 版本出于安全考虑调整了 AJP Connector 的默认配置（如默认监听地址、`secretRequired` 等），从旧版本升级时要重点检查。**以具体版本为准**。
10. **备份与版本管理**。修改前备份 `server.xml`，并把生产配置纳入版本管理，避免手工改线上文件后无法追溯。

## 十.1 server.xml 元素全景

```mermaid
mindmap
  root((server.xml))
    Server
      port / shutdown
      Listener
      GlobalNamingResources
      Service
    Service
      name
      Connector ×N
      Engine ×1
    Connector
      port / protocol
      线程池 maxThreads
      连接数 maxConnections
      URIEncoding / redirectPort
      SSL 相关
    Engine
      defaultHost
      jvmRoute
      Realm
      Valve
    Host
      name / appBase
      unpackWARs / autoDeploy
      deployOnStartup
    Context
      path / docBase
      reloadable / crossContext
      Resource 数据源
    配套组件
      Realm 认证
      Valve 日志/真实IP
      Listener 初始化
```

图解说明：

- 主体结构只有六层（Server → Service → Connector/Engine → Host → Context），配套组件（Realm/Valve/Listener）是**挂在某层上的插件**。
- 每个容器层只关心一件事：Engine 选主机、Host 选应用、Context 管 Servlet——参数不要跨层乱配。
- 决定性能的主要是 Connector 的线程池与连接参数，决定安全的主要是 shutdown 端口、manager 应用与 Realm。
- 决定「生产能不能稳」的主要是 Host/Context 上的 `autoDeploy`、`reloadable` 两个开关。

## 十一、小结

- `server.xml` 描述的是 Tomcat 的**对象结构**：`Server` → `Service` → (`Connector` × N + `Engine`) → `Host` → `Context`。
- `<Server>` 是顶层元素，代表一个完整的 JVM 独立组件，通过 `port`/`shutdown` 属性监听关闭命令；它**不是容器**，不能定义 Valve、Logger 之类子组件。
- `<Service>` 把一个或多个 `<Connector>` 与一个 `<Engine>` 组合在一起，让同一套应用可以被多种协议/端口访问；它同样**不是容器**，不能定义 Valve、Logger 子组件。
- `<Connector>` 负责网络接入与协议解析，是唯一直接面向外部的组件，其线程池与连接参数直接决定并发能力。
- `<Engine>`/`<Host>`/`<Context>` 依次是容器层级的三级，负责域名路由、应用路由和 Servlet 管理；`reloadable`、`autoDeploy` 等开关在生产环境应关闭。
- `<Realm>`、`<Valve>`、`<Listener>`、`<GlobalNamingResources>` 是配套的功能组件。
- 大量默认值与安全相关配置随 Tomcat 版本调整过，实践中应始终**以具体版本的官方文档为准**。

## 相关笔记

- [tomcat-apache](tomcat-apache.md)
- [tomcat-filter](tomcat-filter.md)
- [tomcat-server处理一个http请求的过程](tomcat-http-request-processing.md)
- [tomcat-启动过程](tomcat-startup-process.md)
- [tomcat-部署方式](tomcat-deployment-methods.md)
