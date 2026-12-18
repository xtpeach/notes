---
title: Tomcat<启动过程>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<启动过程>

> **一句话**：Tomcat 启动就是 `Bootstrap` 读 `server.xml` 把一张「Server → Service → Connector/Engine → Host → Context → Wrapper」的对象树搭出来，再自顶向下逐层 init/start，最后阻塞在 shutdown 端口上等命令。

## 一、结构

Tomcat 最顶层容器叫 Server，代表整个服务器，Server 中包含至少一个 Service，用于具体提供服务，Service 主要包含：Connector 和 Container，前者处理链接并提供 Socket 与 request 和 response 的转换，Container 用于封装和管理 Servlet，以及具体处理 request 请求。

一个 Tomcat 里一个 Server，包含多个 Service，一个 Service 只有一个 Container，可以有多个 Connector。一个 Container 只有一个 Engine，Engine 里面可以有多个 Host，每个 Host（虚拟主机，站点）下可以有多个 Context（代表一个应用），每个 Context 下可以有过个 Wrapper（每个封装一个 Servlet）。

Tomcat 里的 server 由 Catalina 来管理，他是 Tomcat 的管理类，load（调 server 的 init），start（调 server 的 start，下同），stop 三个方法管理服务器生命周期。

### 1.1 结构图

```
Server（org.apache.catalina.Server，StandardServer）
 └── Service（StandardService）
      ├── Connector（StandardConnector）───> ProtocolHandler ───> Endpoint / Processor / Adapter
      ├── Connector
      └── Container（顶层容器，固定是 Engine）
           └── Engine（StandardEngine）
                └── Host（StandardHost，虚拟主机/站点）
                     └── Context（StandardContext，一个 Web 应用）
                          └── Wrapper（StandardWrapper，一个 Servlet）
```

层级与配置文件的对应关系：

| 组件 | 接口 | 默认实现 | 配置位置 |
| --- | --- | --- | --- |
| Server | `org.apache.catalina.Server` | `StandardServer` | `conf/server.xml` 的 `<Server>` |
| Service | `org.apache.catalina.Service` | `StandardService` | `<Service>` |
| Connector | `org.apache.catalina.connector.Connector` | — | `<Connector>` |
| Engine | `org.apache.catalina.Engine` | `StandardEngine` | `<Engine>` |
| Host | `org.apache.catalina.Host` | `StandardHost` | `<Host>` |
| Context | `org.apache.catalina.Context` | `StandardContext` | `<Context>` 或自动部署 |
| Wrapper | `org.apache.catalina.Wrapper` | `StandardWrapper` | `web.xml` 的 `<servlet>` |

### 1.2 组件层级全景图

```mermaid
flowchart TD
    S["Server（StandardServer）<br/>整个 Tomcat 实例"]
    S --> SV["Service（StandardService）"]
    SV --> C1["Connector :8080<br/>HTTP/1.1"]
    SV --> C2["Connector :8009<br/>AJP/1.3"]
    SV --> E["Engine（StandardEngine）<br/>顶层容器，唯一"]
    C1 -.协议处理.-> E
    C2 -.协议处理.-> E
    E --> H1["Host localhost<br/>虚拟主机"]
    E --> H2["Host www.a.com"]
    H1 --> CX1["Context /myapp<br/>一个 Web 应用"]
    H1 --> CX2["Context ''（ROOT）"]
    CX1 --> W1["Wrapper（一个 Servlet）"]
    CX1 --> W2["Wrapper（另一个 Servlet）"]
```

图解说明：

- 一条 Service 里 **Connector 可以有多个、Engine 只能有一个**；多个 Connector 共用同一个 Engine，所以同一套应用能被多种协议访问。
- 请求是**从上往下分发**的：Engine 按 `Host` 头选 Host，Host 按路径前缀选 Context，Context 按映射表选 Wrapper（Servlet）。
- 反过来，响应沿着同一条树**从下往上**逐层返回，最后由 Connector 写回 Socket。
- 左边虚线表示 Connector 与 Engine 之间不是父子关系，而是「Connector 拿到请求后调用 `service.getContainer().getPipeline()`」这种引用关系。

```text
一图记住「谁包含谁」与「谁调用谁」

包含关系（配置/对象树）：
  Server ⊃ Service ⊃ { Connector ×N , Engine ⊃ Host ⊃ Context ⊃ Wrapper }

调用关系（请求路径）：
  Connector ──> Engine ──> Host ──> Context ──> Wrapper ──> Servlet
     ↑                                                   │
     └────────────── 响应逐层返回 ────────────────────────┘

数量关系：
  1 Server : N Service : N Connector : 1 Engine : N Host : N Context : N Wrapper
```

图解说明：

- 「包含关系」决定 `server.xml` 怎么写，「调用关系」决定请求怎么走，两者不要混为一谈。
- 数量关系里唯一是「1」的是 Service → Engine，这是 Tomcat 结构中最容易被忽略的硬约束。
- Wrapper 不在 `server.xml` 里出现，它由 `WEB-INF/web.xml` 的 `<servlet>` 或 `@WebServlet` 注解在 Context 启动时生成。

### 1.3 三条主线

理解 Tomcat 的结构要抓住三条主线：

1. **容器树**：Server → Service → Engine → Host → Context → Wrapper，是请求向下分发的路径。
2. **生命周期**：`Lifecycle` 接口统一管理 init/start/stop/destroy，自顶向下逐层调用。
3. **Pipeline-Valve**：每个容器都有一条管道，请求在管道里经过一串 Valve，最后由 baseValue 调用下一层容器的管道。

## 二、启动

正常情况启动 Tomcat 就是调用 Bootstrap 的 main 方法，main，新建 bootstrap，执行 init 初始化，并调用 start。init 里初始化 classloader，由此创建 Catalina 实例，赋给 catalinaDaemon 变量。

bootstrap 的 start 调用 setAwait（true），load（args），start（）三个方法，这三个方法又都调用 Catalina 的相应方法进行具体执行。在 Catalina 中，setAwait 用于设置 await 属性的值，服务器启动之后据此判断是否进入启动状态，其 load 方法根据 cong/server.xml 创建了 Server 对象，并赋值给 server 属性，然后调用 Server 的 init 方法。其 start 方法主要调用了 server 的 start 方法去启动服务器。

Server 接口中提供 addService 和 removeService，server 的 init 方法和 start 方法分别循环调用每个 Service 的 init 和 start 方法。都是类似的一层一层的往下调用的。

```
bootstrap --> Catalina --> StandardServer --> StandardService --> Container --> MapperListener --> Executor --> Connector
```

（原文写作 `MapperUstener`、`Executer`，对应类名为 `MapperListener`、`Executor`。）

### 2.1 启动调用链

把上面的描述整理成更清晰的时序：

```
startup.sh / startup.bat
   │
   ▼
Bootstrap.main(args)
   ├── 初始化类加载器（commonLoader / catalinaLoader / sharedLoader）
   ├── new Bootstrap() → bootstrap.init()
   │      └── 创建 Catalina 实例，赋值给 catalinaDaemon
   └── bootstrap.start()
          ├── Catalina.setAwait(true)        // 启动后是否进入 await 等待 shutdown 命令
          ├── Catalina.load(args)            // 解析 server.xml，Digester 创建 Server 对象图
          │      ├── 创建 Server 对象并赋值给 catalina.server
          │      └── server.init()           // 逐层触发 init
          └── Catalina.start()
                 └── server.start()          // 逐层触发 start
                        └── 启动完成后进入 await()，阻塞监听 shutdown 端口
```

关键点：

- **`load` 不等于 `start`**：`load` 阶段只做"解析配置 + 创建对象 + init"，此时端口还没开始监听；`start` 阶段才真正开始接受连接。
- **`setAwait(true)`**：Tomcat 启动完成后，Server 线程会阻塞在 `await()` 上监听 shutdown 端口（默认 8005）。这就是 `startup.sh` 返回而进程仍然存活的原因。
- **`Digester`**：`Catalina.load()` 使用 Tomcat 的 `Digester`（基于 SAX 的规则驱动 XML 解析器）把 `server.xml` 的每个元素映射成对应的对象，并通过 `setNext` 规则建立父子关系。这是"server.xml 就是对象结构"的技术实现。

### 2.2 启动时序图

```mermaid
sequenceDiagram
    participant SH as startup.sh
    participant BS as Bootstrap
    participant CA as Catalina
    participant SV as StandardServer
    participant SVC as StandardService
    participant CN as Connector
    participant CT as Container(Engine/Host/Context)
    SH->>BS: main(args)
    BS->>BS: 初始化类加载器<br/>common/catalina/shared
    BS->>BS: new Bootstrap().init()
    BS->>CA: 创建 Catalina 实例 → catalinaDaemon
    BS->>CA: setAwait(true)
    BS->>CA: load(args)
    CA->>CA: Digester 解析 conf/server.xml
    CA->>SV: 创建 Server 对象图
    CA->>SV: server.init()
    SV->>SVC: 逐个 service.init()
    SVC->>CN: connector.init()
    SVC->>CT: engine.init()
    BS->>CA: start()
    CA->>SV: server.start()
    SV->>SVC: service.start()
    SVC->>CN: connector.start()（绑定端口、起线程池）
    SVC->>CT: engine.start()（部署各 Context）
    CT-->>SV: 全部就绪
    SV->>SV: await() 阻塞监听 shutdown 端口
```

图解说明：

- 时序分**两大段**：`load` 阶段只解析配置、建对象、调 `init`，端口**还没监听**；`start` 阶段才真正绑定端口、部署应用。
- 类加载器在 `Bootstrap` 里最先初始化，因为后面 `Digester` 要用它来加载 `StandardXxx` 实现类。
- 最后的 `await()` 是「进程为什么不退出」的答案：`startup.sh` 早就返回了，是 Server 线程一直阻塞在 shutdown 端口上。
- 任何一层 `startInternal()` 抛异常都会让状态机进入 `FAILED`，整条链路启动中断——排查启动卡住就是看日志停在哪一层。

### 2.3 观察启动过程

```bash
# 前台启动，日志直接输出到控制台，便于观察
$CATALINA_HOME/bin/catalina.sh run
```

典型日志（措辞随版本略有差异）：

```
INFO: Starting Servlet Engine: Apache Tomcat/x.y.z
INFO: Starting ProtocolHandler ["http-nio-8080"]
INFO: Starting ProtocolHandler ["ajp-nio-8009"]
INFO: Deploying web application directory [/opt/tomcat/webapps/ROOT]
INFO: Deployment of web application directory [...] has finished in [xx] ms
INFO: Server startup in [xxx] milliseconds
```

`Starting ProtocolHandler` 是 Connector 的 start，`Deploying web application` 是 Context 的 start，最后的 `Server startup in` 意味着整条链路启动完毕。

### 2.4 `startup.sh` 与 `catalina.sh run` 的区别

| 命令 | 是否后台 | 日志去向 | 适用场景 |
| --- | --- | --- | --- |
| `startup.sh` | 后台 | `logs/catalina.out` | 传统裸机部署 |
| `catalina.sh run` | 前台 | 标准输出 | Docker / K8s 等容器环境 |
| `catalina.sh start` | 后台 | `logs/catalina.out` | 与 `startup.sh` 等价 |

容器里必须用前台模式，否则容器会认为主进程已退出而直接停止。

## 三、生命周期管理

Tomacat（原文笔误，应为 Tomcat）通过 `org.apache.Lifecycle` 接口统一管理生命周期，所有有生命周期的组件都要实现 Lifecycle 接口，这个接口做了四件事：

1，定义了 13 个 String 类型的常量，用于 LifecycleEvent 事件的 type 属性中，作用是区分组件发出事件时的状态（如初始化前、启动前、启动后等）。

2，定义了三个管理监听器的方法 addLifecycleListener，findLifecycleListeners，removeLifecycleListener，添加，查找和删除。

3，定义了 4 个生命周期方法：init、start、stop、destroy。

4，定义了获取当前状态的两个方法，getState，getStateName，分别获取当前的状态和 String 类型的状态的名字。

### 3.1 Lifecycle 接口的完整职责

```java
public interface Lifecycle {
    // 1) 事件类型常量（不同版本数量略有差异，原文记为 13 个）
    String BEFORE_INIT_EVENT = "before_init";
    String AFTER_INIT_EVENT = "after_init";
    String BEFORE_START_EVENT = "before_start";
    String AFTER_START_EVENT = "after_start";
    String BEFORE_STOP_EVENT = "before_stop";
    String AFTER_STOP_EVENT = "after_stop";
    String AFTER_DESTROY_EVENT = "after_destroy";
    String BEFORE_DESTROY_EVENT = "before_destroy";
    // ... 以及 periodic、configure_start、configure_stop 等

    // 2) 监听器管理
    void addLifecycleListener(LifecycleListener listener);
    LifecycleListener[] findLifecycleListeners();
    void removeLifecycleListener(LifecycleListener listener);

    // 3) 生命周期方法
    void init() throws LifecycleException;
    void start() throws LifecycleException;
    void stop() throws LifecycleException;
    void destroy() throws LifecycleException;

    // 4) 状态查询
    LifecycleState getState();
    String getStateName();
}
```

### 3.2 LifecycleBase 与模板方法

实际实现中，各组件并不直接实现 `Lifecycle`，而是继承 `LifecycleBase`，它用**模板方法模式**把"状态机 + 事件广播"与"具体动作"分开：

```java
public abstract class LifecycleBase implements Lifecycle {
    @Override
    public final void start() throws LifecycleException {
        if (state.equals(LifecycleState.NEW)) {
            init();                       // 未初始化则先 init
        }
        setStateInternal(LifecycleState.STARTING_PREP, null, false);
        try {
            startInternal();              // 交给子类实现具体启动逻辑
        } catch (Throwable t) {
            setStateInternal(LifecycleState.FAILED, null, false);
            throw new LifecycleException(...);
        }
        setStateInternal(LifecycleState.STARTED, null, false);
    }

    protected abstract void startInternal() throws LifecycleException;
}
```

这就是为什么各个 `StandardXxx` 类里看不到 `start()` 的业务代码，而是在 `startInternal()` / `stopInternal()` / `initInternal()` / `destroyInternal()` 中实现。

### 3.2.1 生命周期状态机

```mermaid
stateDiagram-v2
    [*] --> NEW: new 对象
    NEW --> INITIALIZING: init()
    INITIALIZING --> INITIALIZED
    INITIALIZED --> STARTING_PREP: start()
    STARTING_PREP --> STARTING: startInternal()
    STARTING --> STARTED
    STARTED --> STOPPING_PREP: stop()
    STOPPING_PREP --> STOPPING: stopInternal()
    STOPPING --> STOPPED
    STOPPED --> DESTROYING: destroy()
    DESTROYING --> DESTROYED
    DESTROYED --> [*]
    STARTING --> FAILED: 抛异常
    STOPPING --> FAILED: 抛异常
    NEW --> STARTING_PREP: 未 init 直接 start，会自动先 init
```

图解说明：

- 状态迁移全部由 `LifecycleBase` 的 `setStateInternal()` 驱动，子类只管实现 `initInternal/startInternal/stopInternal/destroyInternal`。
- `NEW → STARTING_PREP` 有一条「捷径」：`start()` 发现还没 `init()` 会先替你调用，所以 `server.start()` 不必显式先 `init()`。
- 每次状态变化都会广播 `LifecycleEvent` 给所有 `LifecycleListener`——这就是 `<Listener>` 能插入初始化动作的原因。
- 进入 `FAILED` 后组件不可再用，这也是「一个 Context 启动失败导致整个应用不可用」的状态依据。

### 3.2.2 生命周期与容器的类结构

```mermaid
classDiagram
    class Lifecycle {
        <<interface>>
        +init()
        +start()
        +stop()
        +destroy()
        +addLifecycleListener()
        +getState()
    }
    class LifecycleBase {
        <<abstract>>
        #initInternal()
        #startInternal()
        #stopInternal()
        #destroyInternal()
        -setStateInternal()
    }
    class ContainerBase {
        <<abstract>>
        +addChild()
        +findChild()
        +getPipeline()
        #backgroundProcess()
    }
    class StandardEngine
    class StandardHost
    class StandardContext
    class StandardWrapper
    Lifecycle <|.. LifecycleBase
    LifecycleBase <|-- ContainerBase
    ContainerBase <|-- StandardEngine
    ContainerBase <|-- StandardHost
    ContainerBase <|-- StandardContext
    ContainerBase <|-- StandardWrapper
    ContainerBase --> Pipeline
```

图解说明：

- 接口 `Lifecycle` 定义「什么时候能做什么」，抽象类 `LifecycleBase` 定义「状态机怎么走」，`ContainerBase` 补上「容器共有的能力」。
- 四个 `StandardXxx` 容器是兄弟关系，都从 `ContainerBase` 继承，因此**容器树靠 `addChild` 通用地搭建**，与具体层级无关。
- `ContainerBase` 持有一条 `Pipeline`，所以任何一级容器都可以挂 `<Valve>`。
- `backgroundProcess()` 是那条后台线程的入口，`reloadable`、Session 清理都靠它。

`LifecycleState` 枚举定义的状态：

| 状态 | 含义 |
| --- | --- |
| `NEW` | 已创建，未初始化 |
| `INITIALIZING` / `INITIALIZED` | 初始化中 / 已初始化 |
| `STARTING_PREP` / `STARTING` / `STARTED` | 启动准备 / 启动中 / 已启动 |
| `STOPPING_PREP` / `STOPPING` / `STOPPED` | 停止准备 / 停止中 / 已停止 |
| `DESTROYING` / `DESTROYED` | 销毁中 / 已销毁 |
| `FAILED` | 启动或停止失败 |

### 3.3 生命周期监听器

server.xml 中的 `<Listener>` 就是 `LifecycleListener`：

```xml
<Listener className="org.apache.catalina.startup.VersionLoggerListener" />
<Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" />
<Listener className="org.apache.catalina.core.ThreadLocalLeakPreventionListener" />
```

典型实现：

```java
public class MyListener implements LifecycleListener {
    @Override
    public void lifecycleEvent(LifecycleEvent event) {
        String type = event.getType();
        if (Lifecycle.BEFORE_START_EVENT.equals(type)) {
            System.out.println("容器即将启动: " + event.getLifecycle());
        } else if (Lifecycle.AFTER_START_EVENT.equals(type)) {
            System.out.println("容器已启动");
        }
    }
}
```

**事件监听器不改变生命周期流程，只是"旁路通知"**。真正控制流程的是 `LifecycleBase` 的状态机。

## 四、Container

Container 启动是被 Service 调用 init 和 start 方法；是 Tomcat 中容器的接口，一共有四个子接口（子容器），Engine、Host，Context，Wrapper 和一个默认的实现类 ContainerBase，这四个子容器都有一个对应的 StandXXX 实现类，都继承自 ContainerBase，Base 又间接继承 LifecycleBase。

每个 Service 一个 Container，一个 Engine，Engine 里面可以有多个 Host，每个 Host（虚拟主机，站点）下可以有多个 Context（代表一个应用），每个 Context 下可以有过个 Wrapper（每个封装一个 Servlet）。

### 4.1 类继承关系

```
Lifecycle（接口）
   └── LifecycleBase（抽象类）
         └── ContainerBase（抽象类）
               ├── StandardEngine   implements Engine
               ├── StandardHost     implements Host
               ├── StandardContext  implements Context
               └── StandardWrapper  implements Wrapper
```

`ContainerBase` 提供所有容器共用的能力：子容器管理（`addChild`/`findChild`/`removeChild`）、Pipeline 持有、Logger、Realm、集群、后台线程（`ContainerBackgroundProcessor`）。

### 4.2 ContainerBase 的后台线程

容器有一个后台线程在定期执行 `backgroundProcess()`，负责：

- 检查类文件是否变化以决定是否 reload（`reloadable="true"` 时）
- 扫描 `WEB-INF/lib` 与 `WEB-INF/classes` 的变动
- 清理过期的 Session（Session 管理器）
- 清理过期的临时文件

这解释了为什么 `reloadable="true"` 会有性能开销：后台线程要持续做文件扫描。

## 五、4 种容器的配置

Engine 和 Host 都是在 conf/server.xml 文件中，context 有三种方式，可以通过文件（server.xml，conf/engineName/hostName/应用名.xml，conf/context.xml 等），还可以自己将 war 包放到 host 目录下，还可以将应用的文件夹直接放到 Host 目录下。

### 5.1 各层配置方式汇总

| 容器 | 配置方式 |
| --- | --- |
| Engine | `conf/server.xml` 的 `<Engine>`，一个 Service 一个 |
| Host | `conf/server.xml` 的 `<Host>`，Engine 下可以有多个 |
| Context | ① `server.xml` 中的 `<Context>`；② `conf/<engineName>/<hostName>/<应用名>.xml` 独立描述文件；③ `conf/context.xml` 全局默认；④ 应用内 `META-INF/context.xml`；⑤ 把 WAR 包或应用目录直接放到 Host 的 `appBase` 下 |
| Wrapper | 由 `WEB-INF/web.xml` 的 `<servlet>` 或 `@WebServlet` 注解生成，不需要在 server.xml 中配置 |

### 5.2 Context 配置的优先级

多种配置来源同时存在时，优先级从高到低大致为：

1. `conf/<engine>/<host>/<应用名>.xml`
2. `server.xml` 中的 `<Context>`
3. 应用内 `META-INF/context.xml`
4. `conf/context.xml`（全局默认）
5. `appBase` 自动扫描

> 建议：不要把 `<Context>` 写在 `server.xml` 里（修改会触发整个 Service 重载），用 `conf/Catalina/localhost/<name>.xml` 单独文件更可控。**具体优先级细节以具体版本文档为准**。

### 5.3 自动部署的细节

Host 启动时（`deployOnStartup="true"`）会扫描 `appBase`：

- **目录**（含 `WEB-INF`）：作为解压式应用部署，Context 的 `path` 由目录名决定（`ROOT` 对应 `""`）。
- **WAR 包**：`unpackWARs="true"` 时先解压再部署，`false` 时直接从 WAR 读取。
- **XML 描述文件**：`conf/<engine>/<host>/*.xml`，可显式指定 `path` 与 `docBase`，支持把应用放到 `appBase` 之外。

`autoDeploy="true"` 时，Host 的后台线程会周期性扫描这些位置，发现新增/修改就热部署。生产环境建议关闭。

## 六、Pipeline-Valve 管道

Container 处理请求是使用 Pipeline-Value 管道来处理的：

Pipeline-value 是责任链处理模式，责任链模式是指在一个请求的处理过程中有多个处理者依次对请求进行处理，这个是管道模型，和普通的责任链模型又有一点不同：1，每个 pipeline 都有特定的 Value，在管道的最后执行，叫做 baseValue，这个 baseValue 不可删除。2，在上层管道的 baseValue 中会调用下层容器的管道。类似多层次的快递运输和再分配再运输。

例如：Engine 的管道中依次执行 Engine 的各个 value，最后执行那个 satandardEngineValue（StandardEngineValve）用来调用 Host 的管道……，直到最后执行 wrapper 管道中的 StandWrapperValue（StandardWrapperValve）。跟 Filter 中用到的 FilterChain 很相似，而 Servlet 就相当于最后的 BaseValue。

Pipe-line 管道的实现分为生命周期的实现和处理请求两部分：

1，Container 中的 Pipe-line 在抽象类 ContainerBase 中定义，并在生命周期的 startInternal，stopInternal，destoryInternal 方法中调用管道的相应的生命周期方法。

2，Connector 在接收到请求后会调用最顶层容器的 Pipeline 来处理，Pipeline 调用所包含的 Value 的 invoke 方法来处理请求，并且在 BaseValue 中又调用了子容器 Pipeline 所包含 value 的 invoke 方法，直到最后调用了 Wrapper 的 Pipeline 所包含的 BaseValue-StandWrapperValue（StandardWrapperValve），在其中创建 Filter-Chain 并调用其 doFilter 方法来处理请求，FilterChain 包含着我们配置的请求相匹配的 Filter 和 Servlet，其 doFilter 方法会一次调用所有的 Filter 的 doFilter 方法和 Servlet 的 service 方法，进而处理请求。

> 术语勘误：原文中的 `Value` 应为 **Valve**（阀门），`destoryInternal` 应为 `destroyInternal`，`satandardEngineValue` 应为 `StandardEngineValve`，`StandWrapperValue` 应为 `StandardWrapperValve`。

### 6.1 管道与普通责任链的区别

普通责任链模式中，每个处理者自己决定是否把请求传给下一个；而 Pipeline-Valve 模型的两个特性是：

1. **固定终点**：每个 Pipeline 都有一个 `basic` Valve（baseValue），在管道的最后执行，且不可删除。它是"当前容器必须做的最小工作"。
2. **层级嵌套**：上层容器的 baseValue 负责调用下层容器的 Pipeline，形成多层管道嵌套。这类似"多层次的快递运输和再分配再运输"。

```
Engine Pipeline
  ├─ Valve1（自定义，如 AccessLogValve 挂在 Engine 级）
  ├─ Valve2
  └─ StandardEngineValve（basic，不可删除）
        └─ 调用 Host Pipeline
              ├─ ValveA
              └─ StandardHostValve（basic）
                    └─ 调用 Context Pipeline
                          ├─ ValveB
                          └─ StandardContextValve（basic）
                                └─ 调用 Wrapper Pipeline
                                      └─ StandardWrapperValve（basic）
                                            └─ 创建 FilterChain → Filter → Servlet
```

### 6.1.1 管道嵌套的执行顺序图

```mermaid
flowchart TD
    R["Connector 拿到请求"] --> EV1["Engine Pipeline<br/>自定义 Valve"]
    EV1 --> EB["StandardEngineValve（basic）"]
    EB --> HV1["Host Pipeline<br/>自定义 Valve"]
    HV1 --> HB["StandardHostValve（basic）"]
    HB --> CV1["Context Pipeline<br/>自定义 Valve"]
    CV1 --> CB["StandardContextValve（basic）"]
    CB --> WV["Wrapper Pipeline<br/>StandardWrapperValve（basic）"]
    WV --> FC["创建 FilterChain"]
    FC --> F1["Filter 1"] --> F2["Filter 2"] --> S["Servlet.service()"]
    S -.响应原路返回.-> WV
```

图解说明：

- 每一层 Pipeline 的**最后**一站一定是 basic Valve，它负责「把请求交给下一层容器」，不能被删除。
- 请求是**单向向下的嵌套调用栈**：Engine 的 basic 调 Host 的 Pipeline，Host 的 basic 调 Context 的 Pipeline……一直到 Servlet。
- 响应则是**调用栈自然回退**的结果：Servlet 返回后，`getNext().invoke()` 逐层返回，自定义 Valve 里 `chain` 之后的代码依次执行。
- 这与 FilterChain 完全同构，只是 Tomcat 把它做成了**多层**，而 Servlet 规范只有一层。

```text
用「调用栈」理解管道（数字为执行顺序）

  Connector.invoke()
   └─ 1  EngineValve(自定义) 前置
       └─ 2  StandardEngineValve  ← basic，调 Host 管道
           └─ 3  HostValve(自定义) 前置
               └─ 4  StandardHostValve ← basic
                   └─ 5  ContextValve(自定义) 前置
                       └─ 6  StandardContextValve ← basic
                           └─ 7  StandardWrapperValve ← basic
                               └─ 8  FilterChain → Servlet
                           └─ 9  ContextValve 后置
                   └─ 10 HostValve 后置
           └─ 11 EngineValve 后置
```

图解说明：

- 奇数层是自定义 Valve 的**前置**处理，9/10/11 是对应的**后置**处理，顺序正好倒过来。
- 因此「耗时统计」这类逻辑写在 `getNext().invoke()` 前后各一行即可，天然覆盖整条链。
- 想让某个 Valve 生效在哪个层级，就把它配置在哪个容器下（Engine / Host / Context / Wrapper）。

### 6.2 核心代码结构

```java
// Pipeline 接口
public interface Pipeline {
    Valve getBasic();
    void setBasic(Valve valve);
    void addValve(Valve valve);
    Valve[] getValves();
    void invoke(Request request, Response response) throws IOException, ServletException;
}

// Valve 接口
public interface Valve {
    Valve getNext();
    void setNext(Valve valve);
    void invoke(Request request, Response response) throws IOException, ServletException;
}
```

`StandardPipeline.invoke` 的核心逻辑：

```java
public void invoke(Request request, Response response) throws IOException, ServletException {
    if (basic != null) {
        // getFirst() 返回第一个 Valve；如果没有自定义 Valve，则直接返回 basic
        (getFirst()).invoke(request, response);
    }
}
```

每个自定义 Valve 的 `invoke` 里通常会写：

```java
public void invoke(Request request, Response response) throws IOException, ServletException {
    // 前置处理
    long begin = System.currentTimeMillis();
    getNext().invoke(request, response);   // 交给下一个 Valve，最后一个 next 就是 basic
    // 后置处理
    long cost = System.currentTimeMillis() - begin;
}
```

这种"前置—放行—后置"结构与 Filter 的 `chain.doFilter` 完全同构。

### 6.3 Pipeline 与 FilterChain 的对比

| 对比项 | Pipeline-Valve | FilterChain |
| --- | --- | --- |
| 所属 | Tomcat 容器内部机制 | Servlet 规范机制 |
| 拦截粒度 | 容器级（Engine/Host/Context/Wrapper） | 应用级（URL 匹配） |
| 终点 | basic Valve（不可删除） | Servlet |
| 配置方式 | server.xml 的 `<Valve>` | web.xml 的 `<filter-mapping>` |
| 层级 | 多层嵌套，上层 basic 调下层 Pipeline | 单层链 |
| 用户可扩展 | 可以写自定义 Valve | 可以写自定义 Filter |

原文说"跟 Filter 中用到的 FilterChain 很相似，而 Servlet 就相当于最后的 BaseValue"，这个类比非常准确：**Servlet 就是 Wrapper 管道里那个不可删除的 baseValue 的最终目标**。

### 6.4 自定义 Valve 示例

```java
package com.example.valve;

import org.apache.catalina.connector.Request;
import org.apache.catalina.connector.Response;
import org.apache.catalina.valves.ValveBase;
import javax.servlet.ServletException;
import java.io.IOException;

public class CostTimeValve extends ValveBase {

    @Override
    public void invoke(Request request, Response response)
            throws IOException, ServletException {
        long begin = System.currentTimeMillis();
        try {
            getNext().invoke(request, response);   // 放行给下一个 Valve
        } finally {
            long cost = System.currentTimeMillis() - begin;
            System.out.println(request.getRequestURI() + " cost " + cost + " ms");
        }
    }
}
```

配置（以 Host 级为例）：

```xml
<Host name="localhost" appBase="webapps" unpackWARs="true" autoDeploy="true">
  <Valve className="com.example.valve.CostTimeValve" />
</Host>
```

> 注意：自定义 Valve 依赖 Tomcat 内部 API（`org.apache.catalina.*`），**与 Tomcat 版本强耦合**，升级时需重新验证；且包名/接口在 Tomcat 10+ 之后有变化。**以具体版本为准**。通用横切逻辑更推荐用 Filter（Servlet 规范，稳定且可移植）。

## 七、Connector 分析

Connector 用于接受请求并将请求封装成 Request 和 Response 来具体处理，最底层使用 Socket 来进行连接的，Request 和 Response 是按照 Http 协议来封装的，所以 Connector 同时实现了 TCP/IP 协议和 http 协议，Request 和 Response 封装完之后交给 container 进行处理，Connector 就是 Servlet 的容器，Container 处理完之后返回给 Connector，最后 Connector 使用 Socket 将处理结果返回给客户端。这样整个请求就完成了。注意这只是 Tomcat 的处理完成了，在 Container 内部封装的各个 Servlet 会进行进一步的处理。

Connector 中具体是使用 ProtocolHandler 来处理请求，不同的 ProtocolHandler 代表不同的连接类型。ProtocolHandler 有三个最为重要的组件：Endpoint，Processor，Adapter；Endpoint 用于处理底层 Socket 的网络连接，Processor 用于将 Endpoint 接收到的 Socket 封装成 Request，Adapter 用于将封装好的 Request 交给 Container 进行具体的处理。也就是说：Endpoint 用来实现 TCP/IP 协议，Processor 实现 HTTP 协议，Adapter 将请求适配到 Servlet 容器进行具体的处理。

Connector 类本省（本身）的作用主要是在其创建时创建 ProtocolHandler，然后在生命周期的相关方法中调用了 Protocol 的相关生命周期方法。内部的 Processor 在其 process 方法中会调用 Adapter 的 service 方法来处理请求，Adapter 的 service 方法主要是通过调用 Container 管道中的 invoke 方法来处理请求。

```java
// 调用 Container 管道的代码
connector.getService().getContainer().getPipeline().getFirst().invoke(request, response);
```

这里首先从 Connector 中获取到 Service，然后从中获取 Container，再获取管道，再获取管道的第一个 valve，最后调用 invoke 方法执行请求。Service 中保存的是最顶层的容器，当调用最顶层容器管道的 invoke 方法时，管道将逐层调用各层容器的管道中的 Valve 的 invoke 方法，直到最后调用 Wrapper 的管道中的 BaseValue（StandardWrapperValve）来处理 Filter 和 Servlet。

### 7.1 ProtocolHandler 的三段式分工

这是理解 Connector 最重要的模型：

```
                     ProtocolHandler
   ┌─────────────────────┬──────────────────────┐
   │                     │                      │
Endpoint           Processor               Adapter
（TCP/IP 层）       （HTTP 协议层）        （Servlet 适配层）
   │                     │                      │
Socket 读写         解析请求行/头/体        CoyoteRequest → HttpServletRequest
连接管理            封装 CoyoteRequest      交给 Container Pipeline
线程池调度          构造 CoyoteResponse     从 Container 取回响应
```

| 组件 | 职责 | 典型实现 |
| --- | --- | --- |
| Endpoint | TCP/IP：监听端口、接受连接、Socket 读写、连接数/线程池管理 | `NioEndpoint`、`Nio2Endpoint`、`AprEndpoint` |
| Processor | HTTP：解析报文、构造 Coyote Request/Response、处理 Keep-Alive | `Http11Processor`、`AjpProcessor` |
| Adapter | 适配：Coyote Request/Response ↔ Servlet Request/Response，触发容器管道 | `CoyoteAdapter` |

常见 ProtocolHandler 与 IO 模型的对应：

| `protocol` 取值 | Endpoint | 说明 |
| --- | --- | --- |
| `HTTP/1.1` | NIO（默认） | 简写形式，随版本可能指向不同实现 |
| `org.apache.coyote.http11.Http11NioProtocol` | `NioEndpoint` | 非阻塞 IO |
| `org.apache.coyote.http11.Http11Nio2Protocol` | `Nio2Endpoint` | 异步 IO |
| `AJP/1.3` | NIO | 与 Apache httpd 通信 |

> 不同 Tomcat 版本支持的 `protocol` 取值与默认 IO 模型可能不同，**以具体版本文档为准**。

### 7.1.1 Connector 内部三段式与线程模型

```mermaid
flowchart LR
    subgraph EP["Endpoint（TCP/IP 层）"]
        A["Acceptor 线程<br/>accept 新连接"]
        P["Poller 线程<br/>事件轮询可读/可写"]
        TP["线程池<br/>maxThreads/minSpareThreads"]
        A --> P --> TP
    end
    subgraph PR["Processor（HTTP 层）"]
        H["Http11Processor<br/>解析请求行/头/体<br/>Keep-Alive 处理"]
    end
    subgraph AD["Adapter（适配层）"]
        CA["CoyoteAdapter<br/>CoyoteRequest → HttpServletRequest"]
    end
    TP --> H --> CA --> CT["Container Pipeline"]
```

图解说明：

- 三层职责严格分离：Endpoint 只认字节流、Processor 只认 HTTP、Adapter 只做 Servlet 化——这也是「Connector 同时实现 TCP/IP 和 HTTP」的落点。
- **一个请求独占一个线程**直到响应完成，因此 `maxThreads` 直接决定并发处理上限；Keep-Alive 空闲连接只占连接名额、不占线程。
- Acceptor 只负责接收连接，真正的读写事件由 Poller 轮询后派发给线程池，避免一个线程被单个连接拖住。
- `maxConnections` 与 `acceptCount` 决定「连接太多时怎么办」：前者是同时持有的连接上限，后者是超出后进内核队列的长度，队列满即直接拒绝。

### 7.2 请求在 Connector 内的流转

以 NIO 模式为例：

```
1. Acceptor 线程 accept() 到新连接，交给 Poller
2. Poller（事件轮询）发现连接可读，提交任务到线程池
3. 工作线程从 Processor 中取出一个 Processor 实例（对象池复用），调用 process()
4. Endpoint 读取字节流 → Processor 解析为 CoyoteRequest / CoyoteResponse
5. Processor 调用 Adapter.service(request, response)
6. CoyoteAdapter.service()：
      a. 把 CoyoteRequest 包装成 HttpServletRequest（Request 对象）
      b. connector.getService().getContainer().getPipeline().getFirst().invoke(req, resp)
      c. 容器逐层处理，最终调用 Servlet
      d. 从 Response 中取出状态码、响应头、响应体
7. Processor 把响应写回 Socket
8. 判断是否 Keep-Alive，继续处理下一个请求或关闭连接
```

### 7.3 Connector 的生命周期

Connector 实现了 `Lifecycle`，其 `startInternal()` 大致做：

1. 启动 `ProtocolHandler`（进而启动 Endpoint：绑定端口、启动 Acceptor/Poller 线程、启动线程池）
2. 如果配置了 `bindOnInit="false"`，则把端口绑定推迟到 start 阶段

`stopInternal()` 则反向停止协议处理器、关闭连接、释放线程。

`Connector` 构造时会根据 `protocol` 属性创建对应的 `ProtocolHandler`：

```java
public Connector(String protocol) {
    setProtocol(protocol);
    ProtocolHandler p = null;
    try {
        Class<?> clazz = Class.forName(protocolHandlerClassName);
        p = (ProtocolHandler) clazz.getConstructor().newInstance();
    } catch (Exception e) {
        log.error(sm.getString("coyoteConnector.protocolHandlerInstantiationFailed"), e);
    }
    if (p != null) {
        protocolHandler = p;
        protocolHandler.setCoyoteAdapter(new CoyoteAdapter(this));
    }
}
```

也就是说 **ProtocolHandler 与 Adapter 是在 Connector 创建时绑定好的**，后续生命周期方法只是转发调用。

### 7.4 线程模型要点

- Tomcat 的工作线程来自 Endpoint 的线程池，默认 `maxThreads=200`、`minSpareThreads=10`。
- 请求处理是**同步阻塞**的：一个请求占用一个线程直到响应完成。
- Keep-Alive 连接在两次请求之间会占用连接但不占用线程（空闲连接由 Poller 管理）。
- `maxConnections` 控制同时保持的连接数，`acceptCount` 控制队列长度；两者配置不匹配会导致连接被直接拒绝。

## 八、常见问题与注意事项

1. **启动卡住不动**：常见原因是 shutdown 端口被占用，或某个应用初始化阻塞（如 Spring 上下文加载等待数据库）。先看 `catalina.out` 最后一行停在哪里。
2. **启动后立即退出**：容器环境用了 `startup.sh`（后台运行）会导致主进程退出。改用 `catalina.sh run`。
3. **`Server startup in` 之后仍然 404**：说明容器启动了但应用没部署成功，检查 `appBase`、`docBase`、日志中的 `Deployment of web application` 是否有异常。
4. **热部署导致内存泄漏**：频繁 reload 会导致 ClassLoader 无法回收，最终 `OutOfMemoryError: Metaspace`。生产环境关闭 `autoDeploy` 和 `reloadable`。
5. **自定义 Valve 与版本耦合**：`org.apache.catalina.*` 是内部 API，Tomcat 10+ 迁移到 `jakarta.*` 后实现会变。通用逻辑优先用 Filter。
6. **Valve/Filter 中的成员变量线程安全**：Valve 和 Filter 都是单实例、多线程并发调用的，不能保存请求级状态。
7. **baseValue 不可删除**：每个 Pipeline 都有且只有一个 basic Valve，不要试图用 `setBasic(null)` 之类的方式绕过它，否则请求无法到达下一层。
8. **`startInternal` 抛异常会导致整体启动失败**：容器启动是自顶向下的，一个 Context 启动失败可能影响整个 Host 的部署（具体行为取决于 `deployXML`/`autoDeploy` 与异常处理配置，**以具体版本为准**）。
9. **性能排查思路**：先定位是 Connector 层（连接数、线程池、排队）还是容器层（Filter、Servlet 业务逻辑）。`Thread` 堆栈和访问日志的 `%D`（耗时）是主要手段。
10. **版本差异**：本文涉及的类名、默认参数、生命周期方法在 Tomcat 各版本间有差异（特别是 8.5 → 9 → 10 的 `javax` → `jakarta` 迁移）。实践时**以具体版本的官方文档和源码为准**。

## 八.1 启动问题排查思路

```mermaid
mindmap
  root((Tomcat 启动问题))
    卡住不动
      看 catalina.out 最后一行
      shutdown 端口被占
      应用初始化阻塞
      数据库/远程配置等待
    启动后立即退出
      容器里用了 startup.sh
      改用 catalina.sh run
      主进程已退出
    Server startup 后仍 404
      应用没部署成功
      appBase/docBase 路径
      Deployment 日志有异常
      defaultHost 不匹配
    OutOfMemoryError Metaspace
      reloadable=true
      autoDeploy=true
      频繁热部署
      ClassLoader 无法回收
    Address already in use
      8080 冲突
      8005 冲突
      8009 冲突
      多实例未改端口
```

图解说明：

- 排查第一步永远是**看 `catalina.out` 最后一行**，它能直接告诉你卡在类加载、Connector 绑定端口还是某个 Context 的部署。
- 「启动成功但 404」与「启动失败」是两类问题：前者说明容器活着，问题在部署位置或访问路径。
- Metaspace 泄漏几乎都是热部署导致的，生产环境把 `reloadable` 和 `autoDeploy` 都关掉能直接消灭这一类故障。
- 三个端口（8080/8005/8009）在同机多实例时必须全改，其中 8005 冲突最隐蔽——会表现为「实例被别的实例误关」。

## 九、小结

- Tomcat 的对象结构是 **Server → Service → (Connector × N + Engine) → Host → Context → Wrapper**，server.xml 就是这张对象图的声明。
- 启动入口是 `Bootstrap.main`，它初始化类加载器、创建 `Catalina`，再由 `Catalina` 依次执行 `setAwait(true)`、`load()`（解析 server.xml + init）、`start()`（逐层 start），最后阻塞在 `await()` 等待 shutdown 命令。
- 生命周期由 `Lifecycle`/`LifecycleBase` 统一管理：13 个事件类型常量、3 个监听器管理方法、4 个生命周期方法（init/start/stop/destroy）、2 个状态查询方法；子类实现 `xxxInternal()`，状态机与事件广播由 `LifecycleBase` 负责。
- 容器处理请求走 **Pipeline-Valve** 管道：每个容器一条 Pipeline，包含若干自定义 Valve 加一个不可删除的 basic Valve；上层 basic Valve 调用下层 Pipeline，直到 `StandardWrapperValve` 创建 FilterChain 并最终调用 Servlet。
- Connector 通过 **ProtocolHandler** 工作，内部三分：Endpoint（TCP/IP）、Processor（HTTP）、Adapter（Servlet 适配），并通过 `getService().getContainer().getPipeline().getFirst().invoke(request, response)` 把请求交给容器管道。
- 以上类名与默认配置随 Tomcat 版本变化，工程实践中务必以具体版本为准。

## 相关笔记

- [tomcat-apache](tomcat-apache.md)
- [tomcat-filter](tomcat-filter.md)
- [tomcat-server.xml](tomcat-server-xml.md)
- [tomcat-server处理一个http请求的过程](tomcat-http-request-processing.md)
- [tomcat-部署方式](tomcat-deployment-methods.md)
