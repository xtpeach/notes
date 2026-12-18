---
title: Tomcat<部署方式>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<部署方式>

> **一句话**：所有部署方式本质只有一件事——让 Tomcat 把一个带 `WEB-INF` 的目录（或 WAR）登记为一个 Context，区别只在「由谁触发登记」。

Tomcat<部署方式>

## 一、背景

Tomcat 是 Apache 软件基金会维护的 Servlet 容器（Servlet/JSP 容器），实现了 Servlet、JSP、WebSocket 等 Java EE/Jakarta EE 相关规范，Java Web 应用最终都要以「webapp」的形态交给 Tomcat 运行。「部署方式」就是把这个编译好的 Web 应用交给 Tomcat 加载的方式。

原文记录的是第一种也是最重要的一种——**部署解包的 webapp 目录**（未打包成 WAR 的目录应用）。本笔记在此基础上把 webapp 标准结构、部署原理与常见几种部署方式一并整理清楚。

### 1.1 webapp 的标准目录结构

Servlet 规范定义了 webapp 的目录约定，无论解包目录还是 WAR 包，内部结构一致：

```text
myapp/
├── index.jsp / static/...        # JSP 与静态资源，浏览器可直接访问
├── META-INF/
│   └── context.xml               # 应用级上下文配置（数据源等，可选）
└── WEB-INF/
    ├── web.xml                   # 部署描述符（Servlet 3.0+ 可用注解替代）
    ├── classes/                  # 编译后的 .class 文件（按包名目录组织）
    └── lib/                      # 应用依赖的 jar 包
```

两个关键点：`WEB-INF/classes` 与 `WEB-INF/lib` 是类加载器搜索路径，应用的类与依赖 jar 都从这里来；`WEB-INF` 目录受容器保护，浏览器无法直接 URL 访问其中内容（配置文件、class 不会泄露），这是 Web 应用的安全边界。

### 1.1.1 五种部署方式如何登记 Context

```mermaid
flowchart TD
    A["构建产物<br/>target/myapp/ 或 myapp.war"] --> B{"选择哪种登记方式?"}
    B -->|放 webapps| C["① 目录 / WAR 自动扫描<br/>Host 扫描 appBase"]
    B -->|conf/Catalina/localhost| D["② 独立 Context 描述文件<br/>文件名即 path"]
    B -->|写 server.xml| E["③ 内联 &lt;Context&gt;<br/>需重启"]
    B -->|java -jar| F["④ Spring Boot 内嵌 Tomcat<br/>Context 就是应用自身"]
    B -->|加 Nginx| G["⑤ 反向代理收口<br/>不改变登记方式"]
    C --> H["StandardContext 注册完成"]
    D --> H
    E --> H
    F --> H
    G -.仍需前四种之一.-> H
    H --> I["可访问 http://host:port/path/"]
```

图解说明：

- 五种方式里只有前四种会**真正登记 Context**；Nginx 反代只是把流量转发过来，Tomcat 侧仍要有一个已登记的 Context。
- ① 是「目录即配置」，② 是「文件即配置」，③ 是「写在主配置里」——可控性依次升高，运维友好度则是 ② > ① > ③。
- ④ 干脆把容器塞进应用进程，「部署」退化为进程管理，这也是 Spring Boot 时代的默认形态。
- 无论哪种方式，最终产物都是同一个 `StandardContext` 对象，运行时行为完全一致。

```text
webapp 目录结构与「谁能访问它」

myapp/                          ← docBase（物理位置，容器从这里读文件）
├── index.jsp        ────────────  ✔ 浏览器可直接 URL 访问
├── static/app.js    ────────────  ✔ 浏览器可直接 URL 访问
├── META-INF/
│   └── context.xml  ────────────  ✘ 容器读取，浏览器访问不到
└── WEB-INF/         ────────────  ✘ 整个目录受保护，URL 访问一律 404
    ├── web.xml      ────────────  部署描述符
    ├── classes/     ────────────  编译后的 .class（按包名分目录）
    │   └── com/demo/OrderServlet.class
    └── lib/         ────────────  依赖 jar
        ├── mysql-connector-j.jar
        └── spring-core.jar

访问 /myapp/index.jsp      → DefaultServlet/JspServlet 读文件返回
访问 /myapp/WEB-INF/web.xml → 404（容器主动拦截）
```

图解说明：

- `WEB-INF` 是**安全边界**而不是约定：容器会在 URL 匹配阶段直接拒绝，任何放在里面的配置、class、jar 都不会被下载走。
- 类加载器只搜索 `WEB-INF/classes` 与 `WEB-INF/lib`，所以把 jar 放在别处是无效的（容易踩的坑）。
- `META-INF/context.xml` 属于「应用自带配置」，随 war 一起发布，升级时会被覆盖。
- 静态资源（`static/`、`index.jsp`）可以直接访问，正是它们决定了「目录式部署能直接跑页面」。

### 1.1.2 部署位置与磁盘布局

```text
三种「手动」部署方式分别把配置写在哪

$CATALINA_HOME/
├── conf/
│   ├── server.xml                      ← ③ 内联 <Context path="/myapp" docBase="..."/>
│   └── Catalina/
│       └── localhost/
│           ├── myapp.xml               ← ② 独立描述文件，文件名 = context path
│           └── ROOT.xml                ← ② 访问路径为 ""（根应用）
├── webapps/                            ← ① appBase，Host 启动/运行期扫描这里
│   ├── ROOT/                           ← 根应用，访问 /
│   ├── myapp/                          ← 解包目录，访问 /myapp
│   └── myapp.war                       ← WAR 包，unpackWARs=true 时解压成 myapp/
└── logs/
    └── catalina.out                    ← 部署成功与否的第一现场

另：② 可以把 docBase 指向 webapps 之外，例如 /opt/apps/myapp，
    这样应用文件与容器安装目录彻底分离，升级 Tomcat 不影响应用。
```

图解说明：

- ① 的 context path 由**目录名/包名**决定，改名即改访问路径——这是最直观的「约定优于配置」。
- ② 的 context path 由**文件名**决定，docBase 由文件内容决定，两者解耦，因此能把应用放到任意磁盘位置。
- ③ 写在主配置里，改动需重启，且会与 ① 的扫描结果冲突（双重部署）。
- ② 是生产首选：单文件单应用、可随环境拷贝、不动 `server.xml`。

### 1.2 部署的本质

Tomcat 的 `Host`（虚拟主机）维护着一组「上下文（Context）」，每个 Context 对应一个 webapp，有唯一的 context path（访问前缀）。所有部署方式殊途同归：**让 Tomcat 在启动时或运行中，把某个目录（或 WAR）登记为一个 Context**。区别只在于「登记」这个动作由谁触发：目录扫描、配置文件、还是管理接口。

## 二、方式一：部署解包的 webapp 目录（原文重点）

### 2.1 原文要点

将 Web 项目部署到 Tomcat 中的方法之一，是部署没有封装到 WAR 文件中的 Web 项目：只要把编译好的发布项目（非开发项目）放到 Tomcat 的 `webapps` 目录下即可。

「编译好的发布项目」指构建产物——Maven 执行 `mvn clean package` 产生的 `target/myapp/` 目录（或 IDE 的 artifact 输出），内含 `WEB-INF/classes`、`WEB-INF/lib`；而不是开发工程源码目录。直接把开发工程拷进 webapps 会因缺 classes 或缺依赖而部署失败/白屏。

### 2.2 访问路径规则

- 目录名即上下文路径：放到 `webapps/myapp` 后访问 `http://localhost:8080/myapp/`；
- `webapps/ROOT` 是默认应用，其内的内容直接用 `http://localhost:8080/` 访问，无前缀；把应用解包内容覆盖进 ROOT 即可去掉路径前缀（注意 ROOT 的默认欢迎页会被替换）。

### 2.3 操作示例

```bash
# 1) 构建发布目录（以 Maven 工程为例）
mvn clean package          # 产出 target/myapp/（目录）或 target/myapp.war（包）

# 2) 拷贝发布目录到 webapps
cp -r target/myapp/ $CATALINA_HOME/webapps/

# 3) 启动/重启 Tomcat（Linux 脚本；Windows 用 startup.bat / shutdown.bat）
$CATALINA_HOME/bin/shutdown.sh
$CATALINA_HOME/bin/startup.sh

# 4) 验证：HTTP 200 即部署成功
curl -I http://localhost:8080/myapp/
# 部署日志在 $CATALINA_HOME/logs/catalina.out：
# 出现 "Deployment of deployment descriptor ... / deployment ... has finished in ... ms" 即成功
```

```mermaid
sequenceDiagram
    participant MVN as Maven
    participant FS as 磁盘
    participant T as Tomcat（Host）
    participant C as Context
    participant B as 浏览器
    MVN->>FS: mvn clean package → target/myapp/
    MVN->>FS: cp -r target/myapp/ $CATALINA_HOME/webapps/
    Note over T: 启动时 deployOnStartup 扫描 appBase
    T->>FS: 扫描到目录 myapp，含 WEB-INF
    T->>C: 创建 StandardContext（path=/myapp）
    C->>C: 解析 WEB-INF/web.xml + 注解
    C->>C: 加载 WEB-INF/classes 与 lib
    C->>C: 初始化 Listener → Filter → Servlet
    C-->>T: 部署完成，写入 catalina.out
    B->>T: GET /myapp/
    T->>C: 路由到 /myapp 的 Context
    C-->>B: 200 OK
```

图解说明：

- 部署的**触发点是 Host 扫描 appBase**，不是「拷文件」本身——文件放进去只是等待被扫描。
- Context 启动顺序固定：先解析描述符，再加载类，最后按 Listener → Filter → Servlet 的顺序初始化。
- 只有看到 `Deployment of web application ... has finished` 才算成功，浏览器白屏先回日志确认。
- 运行期 `autoDeploy="true"` 时，Host 的后台线程会周期性做同样的扫描，因此新放的应用会被自动发现。

### 2.4 自动部署开关

`conf/server.xml` 的 `<Host>` 元素上两个属性控制自动部署行为：

- `deployOnStartup="true"`：Tomcat 启动时扫描 appBase（默认 `webapps`）并部署其中所有应用；
- `autoDeploy="true"`：运行期监视 appBase，新放入的 WAR/目录、更新的 war 被自动（重新）部署，删除则卸载。

运行期直接替换 `WEB-INF/classes`、`WEB-INF/lib` 下的文件也可能触发自动重载——取决于 `<Context>` 的 `reloadable="true"`。该模式便于开发但反复重载易造成 Metaspace/PermGen 内存泄漏与类转换异常，**生产环境建议关闭**，更新走完整的停启或滚动发布。

## 三、方式二：部署 WAR 包

把应用打成 `xxx.war` 放入 `webapps/`，Tomcat 启动或 autoDeploy 检测到后自动解包成同名目录并部署：

```bash
mvn clean package                          # target/myapp.war
cp target/myapp.war $CATALINA_HOME/webapps/
# 访问 http://localhost:8080/myapp/
```

要点：解包目录与同名 war 并存时，Tomcat 以修改时间较新者为准重新部署，可能出现「删了 war 目录又回来」的现象——升级时统一用 war（放新 war、删旧目录）或统一用目录，不要混用。war 内部结构与解包目录完全一致，本质是同一种部署的「打包传输形态」。

## 四、方式三：server.xml 配置 Context 元素

在 `conf/server.xml` 的 `<Host>` 节点内加 `<Context>`，把磁盘任意目录映射为指定上下文路径：

```xml
<Host name="localhost" appBase="webapps" unpackWARs="true" autoDeploy="true">
    <!-- path：访问前缀；docBase：应用目录（绝对路径，或相对 appBase） -->
    <Context path="/myapp" docBase="/opt/apps/myapp" reloadable="false"/>
</Host>
```

特点与坑：

- 修改 `server.xml` 后必须重启 Tomcat 才生效，不支持热更新；
- **docBase 指向 appBase 内部会双重部署**：appBase 扫描与 Context 定义各加载一次，同名应用加载两份导致诡异现象。约定：Context 方式的 docBase 放在 webapps 之外（如 `/opt/apps/`）；
- 多应用集中在一个文件里管理不便、易冲突，一般不作为生产首选，但排查历史遗留配置时必须认识它。

## 五、方式四：独立 Context 描述文件（推荐）

不改 `server.xml`，在 `conf/Catalina/localhost/` 下建 XML 文件，文件名（去掉 .xml）即上下文路径：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- 文件：conf/Catalina/localhost/myapp.xml → 访问 /myapp -->
<Context docBase="/opt/apps/myapp" reloadable="false"/>
```

特点：放入即部署、修改后按 autoDeploy 机制重载、删除即卸载；配置随应用独立，多环境迁移时拷贝对应 XML 即可；不触碰主配置文件，重启风险小。这是手动部署多应用时最推荐的方式。带子路径的上下文用 `#` 表示 `/`，如 `app#v2.xml` 对应 `/app/v2`（具体规则以版本文档为准）。

## 六、方式五：嵌入式 Tomcat 与 Nginx 反代

- **嵌入式 Tomcat**：Spring Boot 默认内嵌 Tomcat，应用打成可执行 jar，`java -jar app.jar` 即运行，部署动作简化为「上传 jar + 重启进程」；此时「部署方式」问题转化为 Spring Boot 的外部化配置（端口、context-path 等 `server.*` 配置项）。
- **Nginx 反向代理**：生产上 Tomcat 通常只监听内网 8080，由 Nginx 统一对外提供 80/443、HTTPS 证书与静态资源：

```nginx
server {
    listen 80;
    server_name example.com;
    location /myapp/ {
        proxy_pass http://127.0.0.1:8080/myapp/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

`X-Forwarded-*` 头要传给 Tomcat（配合 `RemoteIpValve` 或应用内处理），否则应用里拿到的客户端 IP/协议是 Nginx 的内网地址，日志与安全校验会失真。

## 七、常见问题与注意事项

1. **发布目录 vs 开发目录**：部署用构建产物；把 IDE 工程目录当 webapp 部署是最常见的低级错误。
2. **端口与实例**：默认 8080（HTTP）、8005（SHUTDOWN）、8009（AJP，新版本默认关闭）；同机多实例要改这三处端口，避免 SHUTDOWN 端口冲突导致实例被误停。
3. **权限**：Linux 下运行 Tomcat 的用户须对部署目录有读写权限；不要用 root 跑 Tomcat；路径避免中文与空格。
4. **热部署与内存泄漏**：`reloadable="true"` 与频繁 autoDeploy 会累积类加载器泄漏（Metaspace 增长），生产关闭，变更走完整发布流程。
5. **部署结果看日志**：`catalina.out` 与 `localhost.<日期>.log` 是部署成功与否、启动异常的第一现场；浏览器白屏先看日志再猜。
6. **上下文路径变化**：war 包改名部署（如 `myapp##2.0.war`）会改变版本目录与访问路径规则（版本化命名规则随 Tomcat 版本有差异），升级脚本要与之匹配。
7. **验证手段**：部署后除 curl 状态码外，用 `http://host:8080/manager/html`（Manager 应用，需配置角色）查看已部署应用列表、启动状态，是定位「应用没起来还是起来了但报 500」的利器（Manager 需单独配置用户与权限，生产慎开）。

## 八、部署相关的配套配置速查

### 8.1 部署前先确认的 server.xml 骨架

部署动作都发生在 `<Host>` 内，先认识它周边的配置（节选，注释为要点）：

```xml
<Server port="8005" shutdown="SHUTDOWN">       <!-- 停机指令端口：同机多实例必须改 -->
  <Service name="Catalina">
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               URIEncoding="UTF-8"             <!-- GET 参数编码，老版本中文乱码常改这里（9.0+ 默认 UTF-8） -->
               maxThreads="200" />             <!-- 工作线程数，连接池调优入口之一 -->
    <Engine name="Catalina" defaultHost="localhost">
      <Host name="localhost"
            appBase="webapps"                  <!-- 该主机的应用基地目录 -->
            unpackWARs="true"                  <!-- WAR 自动解包 -->
            autoDeploy="true">                 <!-- 运行期自动部署 -->
      </Host>
    </Engine>
  </Service>
</Server>
```

部署排障时按「放对位置了吗（appBase/描述文件目录）→ 自动部署开了吗（autoDeploy/deployOnStartup）→ 端口冲突吗（8005/8080）」三问排查。

### 8.2 数据源与 JNDI（war 外置配置）

生产应用通常不在应用内配连接池，而是用容器提供的 JNDI 数据源，配置放在 Context 描述文件或 `$CATALINA_HOME/conf/context.xml`：

```xml
<Context docBase="/opt/apps/myapp">
  <Resource name="jdbc/main" auth="Container" type="javax.sql.DataSource"
            factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"
            username="app" password="******"
            driverClassName="org.postgresql.Driver"
            url="jdbc:postgresql://127.0.0.1:5432/appdb"
            maxTotal="50" maxIdle="10" maxWaitMillis="5000"/>
</Context>
```

应用侧以 `java:comp/env/jdbc/main` 查找。好处：口令与池参数由运维统一管理，应用包不含环境差异，同一 war 包多环境通用。

### 8.3 日志与 JVM 基础

- **日志体系**：Tomcat 自带 `catalina.out`（标准输出与启动信息）、`catalina.YYYY-MM-DD.log`、`localhost.YYYY-MM-DD.log`（应用级异常）、`localhost_access_log.*.txt`（访问日志，含状态码与耗时，排查 5xx 第一现场）。应用自身的日志（log4j2/logback）写到应用配置的路径，与容器日志分开；
- **JVM 参数**：`bin/setenv.sh`（或 `setenv.bat`）里设 `JAVA_OPTS`（如 `-Xms2g -Xmx2g -XX:+HeapDumpOnOutOfMemoryError`），不要直接改 `catalina.sh`——升级 Tomcat 时脚本会被覆盖；
- **发布与回滚**：经典做法是「版本化目录 + Context 指向符号链接」：`/opt/apps/myapp-2.3.1/` 逐版并存，`myapp` 软链指向当前版本，回滚就是改软链再重启，比覆盖式发布安全得多。

### 8.4 一个完整的生产部署剧本（目录式）

```bash
# 0) 前置：确认 JDK 版本、磁盘空间、旧版本备份
$CATALINA_HOME/bin/version.sh
df -h

# 1) 上传发布目录到版本化路径
rsync -a target/myapp/ /opt/apps/myapp-2.3.1/

# 2) 切换软链（或更新 conf/Catalina/localhost/myapp.xml 的 docBase）
ln -sfn /opt/apps/myapp-2.3.1 /opt/apps/myapp

# 3) 重启（优雅起见：先停后起，间隔确认进程退出）
$CATALINA_HOME/bin/shutdown.sh; sleep 10
pgrep -f tomcat || true
$CATALINA_HOME/bin/startup.sh

# 4) 验证
tail -f $CATALINA_HOME/logs/catalina.out        # 等待部署完成日志
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/myapp/health
```

回滚：软链指回上一版本目录，重启即完成——这是目录式部署相对 war 覆盖式部署最大的工程优势。

### 8.4.1 版本化目录 + 软链的发布模型

```text
/opt/apps/
├── myapp-2.3.0/          ← 历史版本，保留用于回滚
├── myapp-2.3.1/          ← 本次发布的新版本
├── myapp-2.3.2/          ← 正在制作中的下一个版本
└── myapp -> myapp-2.3.1  ← 软链，Context 的 docBase 指向它

conf/Catalina/localhost/myapp.xml:
  <Context docBase="/opt/apps/myapp" reloadable="false"/>

发布：rsync 到 myapp-2.3.2/ → ln -sfn myapp-2.3.2 myapp → 重启
回滚：ln -sfn myapp-2.3.1 myapp → 重启（几十秒级，且不依赖旧包是否还在）
清理：确认新版本稳定后，删除更早的版本目录
```

图解说明：

- 软链让「应用实际内容」与「Tomcat 看到的路径」解耦，回滚只是改一个链接，不涉及文件复制。
- `docBase` 始终写软链名而不写版本目录名，这样切换版本**不需要改配置文件**。
- 对比 war 覆盖式发布：一旦覆盖失败或新版本有缺陷，旧文件已经没了，只能重新构建。
- 前提是 `reloadable="false"`、`autoDeploy` 关闭——否则文件变化会触发意外重载，打乱发布节奏。

```mermaid
stateDiagram-v2
    [*] --> 未部署
    未部署 --> 部署中: Host 扫描到目录/WAR
    部署中 --> 运行中: Context 启动成功
    部署中 --> 部署失败: 类加载/描述符/JNDI 异常
    运行中 --> 重载中: reloadable 触发 / autoDeploy 检测到更新
    重载中 --> 运行中: 重新加载成功
    重载中 --> 部署失败: 重载抛出异常
    运行中 --> 已停止: shutdown / undeploy / 删除文件
    已停止 --> [*]
    部署失败 --> 部署中: 修复后重新触发
```

图解说明：

- 「重载」不是「重启」：重载只重建该 Context 的类加载器，Tomcat 进程与其它应用不受影响。
- 每次重载都会留下一个可能无法回收的 ClassLoader，反复重载最终导致 `OutOfMemoryError: Metaspace`。
- 「部署失败」状态下应用通常无法访问（404 或 503），必须回到日志看第一处异常栈。
- 生产环境的正确姿势是「运行中 → 已停止 → 部署中 → 运行中」这条完整路径，跳过重载态。

## 九、部署方式选型与排错决策树

### 9.1 选型对照表

| 方式 | 生效要求 | 热部署 | 适用场景 | 主要风险 |
|------|----------|--------|----------|----------|
| webapps 放目录/WAR | 自动扫描/重启 | autoDeploy 支持 | 单应用快速上手、演示环境 | 目录与 WAR 混用冲突 |
| Catalina/localhost XML | 放入即生效 | 支持 | 生产多应用、路径自定义 | docBase 权限配置错误 |
| server.xml 内联 Context | 重启 | 否 | 遗留系统、特殊映射 | 双重部署、配置集中难维护 |
| Spring Boot 内嵌 | `java -jar` | 进程级重启 | 微服务、云原生部署 | 部署问题转嫁为 JVM/配置问题 |
| Nginx 反代收口 | 配置重载 | `reload` 平滑 | 生产对外统一入口 | 转发头缺失导致应用取值失真 |

组合惯例：**对外 Nginx 收口 → 容器侧 Catalina XML 或内嵌 Tomcat → 多版本目录 + 软链**。

### 9.2 部署失败排错决策树

```text
页面 404
 ├─ catalina.out 有部署完成日志吗？
 │   ├─ 没有 → 放错位置？autoDeploy 关了？war 损坏？（用 unzip -t 校验）
 │   └─ 有 → 访问路径对吗（上下文 path / 大小写 / ROOT 前缀）
 ├─ 应用启动了但 404 → web.xml/注解映射的 URL 与请求是否一致
 └─ 一直部署中 → 磁盘满、解包目录权限、appBase 下同名目录与 war 冲突

页面 500 / 白屏
 ├─ catalina.out 与 localhost.log 找第一处异常栈
 ├─ ClassNotFoundException/NoClassDefFoundError → WEB-INF/lib 缺 jar 或 jar 冲突
 ├─ 类版本错误（UnsupportedClassVersionError）→ 编译 JDK 版本高于运行 JDK
 └─ 数据源/配置异常 → JNDI 名称、context.xml 是否随应用部署

改了没生效
 ├─ 是在改 webapps 里的解包目录？→ autoDeploy 是否触发（看日志时间戳）
 ├─ 改的是 server.xml？→ 必须重启
 └─ 浏览器缓存 → Ctrl+F5 / 无痕窗口验证
```

这份决策树配合 `catalina.out` 基本能覆盖 90% 的部署类问题；剩下 10% 多为环境差异（JDK 版本、系统编码、SELinux/防火墙），按日志关键字逐个排除。

### 9.3 多环境部署的配置分离

一套 war 多环境（开发/测试/生产）部署时，把差异收敛到容器侧而不是打包进 war：

- 数据源走 JNDI（8.2 节），每环境各自的 `context.xml`；
- 应用配置（开关、地址）用环境变量或 `-D` 系统属性注入：`JAVA_OPTS="$JAVA_OPTS -Dapp.env=prod"`，Spring 的 `Environment` 可直接读取；
- 日志路径同样环境变量化；war 内只保留无环境差异的默认值。

原则：**war 是「环境无关」的构建产物，环境差异全部外置**——这条做到了，部署事故会少一大半。

## 十、常见报错与现象速查

```text
404（部署没生效）
    → 查 catalina.out 有无部署完成日志；appBase/docBase 路径；autoDeploy 是否开启

404（应用启动但路径不对）
    → 上下文 path 与请求路径不一致；war 文件名与期望前缀不符；ROOT 默认应用冲突

500 / 白屏
    → catalina.out、localhost.*.log 找异常栈；ClassNotFoundException 查 WEB-INF/lib

UnsupportedClassVersionError
    → 运行 JDK 低于编译 JDK；统一两端版本

Address already in use: 8080 / 8005
    → 端口被占（多为旧进程未退或另一实例）；8080 换端口，8005 冲突会导致误停

Permission denied / 部署目录读不到
    → 运行用户对 appBase、docBase、工作目录的权限不足

页面中文乱码
    → 老版本 Connector 加 URIEncoding="UTF-8"；应用响应头 charset 与过滤器统一

反复自动重部署/重启
    → war 与同名解包目录并存、reloadable=true 叠加文件变更触发；统一部署形态并关闭 reloadable
```

遇到未列出的报错，回到两个第一现场：`catalina.out`（容器与部署）与 `localhost.日期.log`（应用异常栈），绝大多数答案在日志里而不在猜测里。

## 十一、常见概念辨析

部署话题里几个容易混淆的概念，用问答形式钉死：

- **webapps 与 appBase 是什么关系？** appBase 是 `<Host>` 上的属性，指向该虚拟主机的应用基地目录，默认值就是 `webapps`（相对 `$CATALINA_HOME`）。所以「放到 webapps」就是「放进默认 appBase」；改了 appBase，目录扫描的位置随之改变。
- **context path 与 URL 路径是什么关系？** context path 是应用挂载的前缀，`webapps/myapp` 的目录名即前缀；`Catalina/localhost/myapp.xml` 的文件名即前缀；`<Context path>`（server.xml 方式）显式指定。三者只取其一，应用内所有请求路径都以此为根。
- **reloadable 与 autoDeploy 有什么区别？** autoDeploy 是 Host 级，监控「应用的增删换」（目录/war 级别）；reloadable 是 Context 级，监控「应用内部 classes/lib 的文件变化」触发重新加载。两者都关，变更就只能靠重启。
- **war 包与解包目录是两种部署吗？** 不是，是同一部署的两种运输形态。Tomcat 最终都运行解包后的目录；war 只是「自动解包 + 以包时间戳判断更新」。
- **为什么 Spring Boot 应用没有这些概念？** 有，只是换了形态：内嵌 Tomcat 的 Context 就是应用自身，`server.servlet.context-path` 配置项对应 context path，「部署」退化为「进程管理」。

把这组概念映射清楚，看任何一篇 Tomcat 部署文档（包括本文前几节）时，每句话都能落到「哪个目录、哪个前缀、谁触发」三要素上，不会再有含糊。

## 十二、小结

Tomcat 部署 webapp 的本质是「把带 `WEB-INF` 标准结构的发布目录登记为 Context」。五种方式按可控性排序：放 `webapps/`（解包目录或 WAR，最简单）→ `conf/Catalina/localhost/` 独立 XML（推荐，热部署友好）→ `server.xml` 内联 Context（需重启、易双重部署）→ Spring Boot 内嵌 Tomcat（部署动作消失）→ Nginx 反代收口（生产标配）。纪律三条：只用构建产物、生产关闭 `reloadable`、部署结果以 `catalina.out` 日志与 curl 验证为准。

## 相关笔记

- [tomcat-apache](tomcat-apache.md)
- [tomcat-filter](tomcat-filter.md)
- [tomcat-server.xml](tomcat-server-xml.md)
- [tomcat-server处理一个http请求的过程](tomcat-http-request-processing.md)
- [tomcat-启动过程](tomcat-startup-process.md)
