---
title: SpringCloud
notebook: 专业路线
section: 架构师技术栈 / 微服务架构
source: OneNote 本地全文索引导出
---

# SpringCloud

> **一句话**：Spring Cloud 不是一个框架，而是一套「微服务能力该有哪些、每项能力由哪个组件实现」的规范 + 组件生态；它的本事在于把这些能力用 Spring Boot 的自动装配方式粘起来，让你在 `application.yml` 里配几行就能用上服务发现、网关、配置、熔断、追踪。

## 组件全景

```mermaid
mindmap
  root((Spring Cloud<br/>组件全景))
    注册与发现
      Eureka
      Nacos
      Consul
      ZooKeeper
    客户端负载均衡
      Spring Cloud LoadBalancer
      Ribbon 已停更
    服务调用
      OpenFeign
      RestTemplate
      WebClient
    网关
      Spring Cloud Gateway
      Zuul 已停更
    配置中心
      Spring Cloud Config
      Nacos Config
      Apollo
    熔断限流
      Resilience4j
      Sentinel
      Hystrix 已停更
    链路追踪
      Micrometer Tracing
      Sleuth 已停更
      Zipkin
      SkyWalking
    消息与总线
      Spring Cloud Stream
      Spring Cloud Bus
    分布式事务
      Seata
    任务调度
      Spring Cloud Task
```

图解说明：

- Spring Cloud 的核心是**每一格都可替换**。同一个「注册与发现」位置，历史上先后出现过 Eureka、Consul、ZooKeeper、Nacos，选哪个只看团队和场景。
- 标「已停更」的都是 Netflix 系的早期组件。Netflix OSS 陆续进入维护模式后，Spring 官方自己补了 LoadBalancer、Gateway、Micrometer Tracing 顶上，所以现在的技术选型基本不选 Netflix 那一套。
- 这张图也是排障路线图：请求出问题时，按「网关 → 负载均衡 → 服务调用 → 熔断 → 配置」的顺序逐格排查，比乱看日志快得多。
- 图里没有画的东西同样重要：认证鉴权、分布式事务、任务调度，这些通常要引入 Spring Cloud 之外的组件（Seata、XXL-Job 等）。

## 一次请求走过的所有组件

```mermaid
sequenceDiagram
    participant U as 用户/前端
    participant G as Gateway 网关
    participant N as 注册中心
    participant A as 订单服务
    participant B as 库存服务
    participant C as 配置中心
    participant T as 追踪系统

    U->>G: POST /order/create
    G->>G: 路由匹配 + 全局过滤器（鉴权/限流/日志）
    G->>N: 查 order-service 实例列表（本地缓存）
    N-->>G: 返回实例列表
    G->>G: 负载均衡选一个实例
    G->>A: 转发请求（带 traceId、用户身份）
    A->>A: Feign 声明式调用前的拦截器
    A->>B: Feign 调库存服务（经负载均衡 + 熔断器）
    B-->>A: 库存结果
    A->>C: 读取配置（本地已缓存，按需刷新）
    A-->>G: 订单结果
    G-->>U: 响应
    G->>T: 上报 Span
    A->>T: 上报 Span
    B->>T: 上报 Span
```

图解说明：

- 网关是**唯一入口**：鉴权、限流、跨域、统一日志都放在这里，业务服务就不用各自实现了。
- 注册中心只在缓存失效时参与，正常调用路径上不出现——所以注册中心短暂抖动不影响在线流量。
- traceId 在网关生成（入口第一个 Span），随请求头一路透传，最后由各服务分别上报到追踪系统，由追踪系统按 traceId 拼成完整调用链。
- 这张图里没有任何一个组件是「必须」的。小团队可以只用「网关 + 注册发现 + OpenFeign」，其余按需再上。

## 组件职责对照表

| 能力 | 组件（当前主流） | 核心职责 | 失效时的表现 |
|---|---|---|---|
| 服务注册发现 | Nacos / Eureka | 维护「服务名 → 实例列表」映射并推送给客户端 | 客户端用本地缓存继续调用 |
| 客户端负载均衡 | Spring Cloud LoadBalancer | 从实例列表里挑一个（轮询/权重/区域优先） | 挑到坏实例导致调用失败 |
| 声明式调用 | OpenFeign | 用接口 + 注解生成 HTTP 调用代理 | 注解写错或接口不匹配 |
| API 网关 | Spring Cloud Gateway | 路由、过滤、限流、鉴权、协议转换 | 全部外部流量不可达 |
| 集中配置 | Nacos Config / Config / Apollo | 配置外置、多环境、热更新 | 应用用启动时的旧配置 |
| 熔断限流 | Resilience4j / Sentinel | 快速失败、资源隔离、流控 | 故障扩散、线程耗尽 |
| 链路追踪 | Micrometer Tracing + Zipkin / SkyWalking | 记录 Span、还原调用链 | 排障只能靠猜 |
| 消息总线 | Spring Cloud Bus / Stream | 广播配置变更事件、统一消息抽象 | 配置刷新不生效 |

图解说明：

- 「失效时的表现」这一列是排障时最有用的信息：不同组件挂掉时症状完全不同，先按症状定位组件。
- LoadBalancer 和 OpenFeign 是**客户端**侧的组件，跟业务代码跑在同一个进程里；Gateway 是**独立进程**。这个区别决定了它们的部署方式完全不同。
- 配置中心通常和注册中心可以是同一个产品（Nacos），但逻辑上要分开看：注册发现适合 AP，配置适合更严格的一致性。
- 追踪系统一定要**异步上报**，不能阻塞业务线程，否则追踪系统一慢就把业务拖死。

## 注册与发现

```text
服务提供者                                   注册中心
┌──────────────┐                          ┌────────────────────┐
│ order-service│  ①注册（IP:端口+元数据）   │  服务表             │
│  实例 1      │ ────────────────────────► │  order-service     │
├──────────────┤                          │   ├ 10.0.1.5:8080  │
│ order-service│  ②心跳续约（周期）        │   └ 10.0.1.6:8080  │
│  实例 2      │ ────────────────────────► │  user-service      │
└──────────────┘                          │   └ 10.0.1.9:8080  │
       ▲                                  └─────────┬──────────┘
       │ ⑥调用                           ③拉取列表  │ ④推送变更
       │    ┌──────────────────┐                     │
       └────│  消费者（本地缓存）│◄────────────────────┘
            │  order-service → │
            │  [10.0.1.5,      │
            │   10.0.1.6]      │
            └──────────────────┘
```

图解说明：

- 数字顺序就是完整流程：①注册 ②心跳 ③消费者拉取 ④注册中心推送变更 ⑤消费者更新本地缓存 ⑥用缓存直接调用。
- 关键设计是**消费者侧缓存**（图中 ③ 之后的状态）：正常调用只读缓存，注册中心挂了业务照跑。
- 心跳（②）是兜底机制，进程崩溃来不及注销时靠租约到期摘除；优雅停机则主动注销，立刻摘流量。
- 元数据（Metadata）常被忽略但很有用：版本号、机房、权重、灰度标签都放这里，负载均衡和灰度路由靠它做决策。

| 维度 | Eureka | Nacos | Consul | ZooKeeper |
|---|---|---|---|---|
| 一致性 | AP | AP / CP 可切换 | CP（默认） | CP |
| 健康检查 | 客户端心跳 | 心跳 / 主动探测 | 主动探测（多种） | 临时节点 + 心跳 |
| 配置能力 | 无 | 有（配置中心合一） | 有限（KV） | 有但不擅长 |
| 多语言 | 弱（HTTP API 可用） | 好 | 好 | 中 |
| 现状 | 已停更 | 活跃 | 活跃 | 活跃（但重） | 

图解说明：

- Eureka 虽已停更，但它的 AP 设计和客户端缓存机制是理解服务发现最好的教材，很多现网系统还在跑。
- Nacos 把注册中心和配置中心合一，减少了一个中间件，是 Java 团队目前最常见的选择。
- Consul 的强项是主动健康检查和多语言，弱点是 CP 模型下分区时注册会受影响。
- ZooKeeper 做服务发现是「能但不合适」：CP + 临时节点 + Watch 机制对高频变化的服务列表偏重，且客户端实现复杂。

## 网关

```text
                        ┌─────────────────────────────────┐
   外部请求 ───────────► │        Spring Cloud Gateway      │
                        │                                 │
                        │  ① GlobalFilter 链（前置）        │
                        │     鉴权 / 限流 / 日志 / 跨域     │
                        │            ↓                    │
                        │  ② RoutePredicate 路由匹配        │
                        │     path / header / method / 权重 │
                        │            ↓                    │
                        │  ③ LoadBalancerClientFilter       │
                        │     lb://order-service 选实例     │
                        │            ↓                    │
                        │  ④ NettyRoutingFilter 转发        │
                        │            ↓                    │
                        │  ⑤ GlobalFilter 链（后置）        │
                        │     响应改写 / 脱敏 / 统一错误码   │
                        └────────────────┬────────────────┘
                                         │
                        ┌────────────────▼────────────────┐
                        │  order-service / user-service   │
                        └─────────────────────────────────┘
```

图解说明：

- 网关是**响应式非阻塞**实现（基于 WebFlux + Netty），不能用传统的阻塞式写法，否则会把事件循环线程堵死。
- 过滤器链分前置和后置两段：前置做鉴权限流（请求还没到业务），后置做响应改写（业务已经返回）。
- 路由配置里的 `lb://服务名` 表示让网关去注册中心查实例并负载均衡，`http://ip:port` 则是直连。
- 网关不该承载业务逻辑。它慢一点全站都慢，所以**网关里的代码要薄**，复杂逻辑下沉到业务服务。

| 网关 | 模型 | 特点 | 现状 |
|---|---|---|---|
| Zuul 1.x | 阻塞 Servlet | 同步、每请求一线程，简单但扩展性差 | 已停更 |
| Spring Cloud Gateway | 响应式（WebFlux/Netty） | 非阻塞、过滤器链、限流与断言丰富 | 官方推荐 |
| Zuul 2.x | 响应式（Netty） | Netflix 自研，但与 Spring 生态集成一般 | 少用 |

图解说明：

- Zuul 1 的问题不在功能而在模型：阻塞 + 线程池在高并发下线程切换和上下文切换成本很高。
- Gateway 的非阻塞模型能用很少的线程扛住高并发连接，缺点是**调试和异常处理比同步模型难**，栈信息不直观。
- 迁移 Gateway 时要注意：原来在 Zuul 里写的 Servlet Filter 全部要改成 Gateway 的 GlobalFilter，编程模型完全不同。

## 配置中心

```mermaid
flowchart LR
    A[Git / 配置后台<br/>配置源] --> B[配置中心服务端]
    B -->|启动时拉取| C[应用启动<br/>Environment 加载]
    B -->|长轮询 / 事件推送| D[运行中的应用]
    D --> E{变更类型}
    E -->|普通配置| F[只更新内存值<br/>需配合 @RefreshScope]
    E -->|数据库连接/线程池| G[需要重建 Bean<br/>或重启实例]
    F --> H[Bus 广播通知其他实例]
    G --> I[灰度：先更一个实例]
```

图解说明：

- 配置源可以是 Git（Spring Cloud Config 模式）或配置后台（Nacos/Apollo 模式），前者适合版本管理，后者适合运营实时修改。
- **不是所有配置都能热更新**：普通开关可以，数据库连接池这类初始化时就绑定的资源不行，必须重建 Bean 或重启。
- `@RefreshScope` 的原理是给 Bean 加一层代理，刷新时销毁旧实例，下次访问重建——所以**它有状态丢失风险**，别在有状态的 Bean 上滥用。
- 多实例同步靠长轮询或事件总线（Spring Cloud Bus），单实例更新了但其他实例没收到，是配置类问题里最常见的一种。

| 维度 | Spring Cloud Config | Nacos Config | Apollo |
|---|---|---|---|
| 配置源 | Git / SVN | 自身存储 | 自身存储 |
| 版本/回滚 | 靠 Git 天然支持 | 有历史版本 | 有历史版本 + 灰度发布 |
| 推送方式 | 需配合 Bus 广播 | 长轮询 | 长轮询 |
| 权限与审计 | 弱 | 中 | 强（多环境、权限、审计完善） |
| 适用规模 | 小团队 | 中大型 | 大型、多团队协作 |

图解说明：

- Config 的最大优点是配置就是 Git 仓库，评审、diff、回滚都是现成的；缺点是链路多一层（Git → Config Server → 应用）。
- Apollo 的权限、灰度、审计是它在大厂流行的原因，中小团队用起来偏重。
- 无论哪个，**配置变更都要能追溯**：谁改的、什么时候改的、改了什么，出了事故必须查得到。

## 熔断与限流

```mermaid
flowchart TD
    A[Feign 调用下游] --> B{限流：QPS 超限?}
    B -->|是| C[拒绝 / 排队 / 降级]
    B -->|否| D{熔断器状态}
    D -->|Open| E[直接快速失败 → 走 fallback]
    D -->|Closed / HalfOpen| F[获取信号量或线程池许可]
    F --> G{许可拿到?}
    G -->|否| E
    G -->|是| H[发起调用，设置超时]
    H --> I{结果}
    I -->|成功| J[记录成功指标，释放许可]
    I -->|超时 / 异常| K[记录失败指标，释放许可]
    J --> L[返回结果]
    K --> M{失败率超阈值?}
    M -->|是| N[熔断器 → Open]
    M -->|否| L
    N --> E
```

图解说明：

- 顺序很重要：**先限流，再看熔断，最后才真正发请求**。熔断打开时必须短路，否则熔断器只是统计装饰。
- 「获取许可」这一步就是**资源隔离**：线程池隔离开销大但能真正切断慢调用，信号量隔离轻但只能限制并发数、不能中断已阻塞的调用。
- 失败指标按滑动窗口统计，熔断决策是「一段时间内的比例」，不是单次。
- fallback（降级）方法必须返回业务可接受的值，且**不能再去调用别的远程服务**，否则故障会顺着降级链扩散。

| 维度 | Hystrix | Resilience4j | Sentinel |
|---|---|---|---|
| 隔离 | 线程池 / 信号量 | 信号量 / 线程池（Bulkhead） | 信号量 / 线程池 |
| 熔断 | 有 | 有（更细的指标） | 有 |
| 限流 | 弱 | 有限流器 | 强（QPS/并发/热点/系统自适应） |
| 规则配置 | 代码/注解 | 代码/配置 | 控制台可视化、动态下发 |
| 生态 | 已停更 | Spring 官方推荐 | 阿里开源，中文文档友好 |
| 亮点 | 早期事实标准 | 轻量、函数式、无外部依赖 | 控制台 + 热点参数限流 |

图解说明：

- Hystrix 的历史地位不可替代，但现在新项目不该选它：停更 + 线程池模型偏重。
- Resilience4j 是 Spring 官方的替代品，设计上更模块化（熔断器、限流器、舱壁、重试、超时各自独立，按需组合）。
- Sentinel 的优势在**规则可以动态下发**和丰富的限流维度，特别是热点参数限流（对同一个接口按不同参数分别限流）在实际业务里非常实用。
- 常见搭配：Sentinel 做限流 + 熔断规则下发，Resilience4j 做代码级隔离与重试。

## 链路追踪

```text
一次下单请求的调用链（同一个 traceId）

traceId = 3f2a...  总耗时 320ms
│
├─ Span A: gateway POST /order/create          320ms  ┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈
│   │
│   ├─ Span B: order-service createOrder        285ms  ┈┈┈┈┈┈┈┈┈┈┈┈
│   │   │
│   │   ├─ Span C: feign → stock-service        120ms  ┈┈┈┈
│   │   │   └─ Span E: stock-service deduct      95ms  ┈
│   │   │
│   │   ├─ Span D: feign → user-service          60ms  ┈
│   │   │
│   │   └─ Span F: order-service MySQL insert    80ms  ┈
│   │
│   └─ Span G: gateway 响应写回                  15ms
│
读图要点：
  · 横向长度 = 耗时，一眼看出谁最慢（Span C 这条链）
  · 纵向嵌套 = 调用关系，Span C 挂在 Span B 下面
  · Span C（120ms）比它的子 Span E（95ms）多出 25ms = 网络 + 序列化 + Feign 开销
  · Span D 60ms 但没有子 Span，说明是纯网络往返或下游在等锁
```

图解说明：

- 调用链是**树形结构**：每个 Span 有唯一的 spanId，指向父 Span 的 parentSpanId，追踪系统据此还原整棵树。
- 「Span C 比子 Span E 多出的 25ms」是最有价值的信息：它直接量化了**框架和网络的开销**，是性能优化的第一手依据。
- 追踪系统要采样：全量采集会打爆存储和带宽，一般按固定比例或按尾部（慢请求/出错请求）优先采样。
- 追踪的三个核心概念：Trace（一次完整请求）、Span（一个操作单元）、Context（traceId/spanId 的传递载体）。

| 方案 | 采集方式 | 特点 | 适用 |
|---|---|---|---|
| Sleuth + Zipkin | SDK 埋点 | Sleuth 已停更，需换 Micrometer Tracing | 老系统维护 |
| Micrometer Tracing + Zipkin | SDK 埋点（Observation API） | Spring 官方新一代标准 | 新项目 |
| SkyWalking | 字节码增强（Java Agent） | 零代码侵入、支持自动采集常见中间件 | 不想改代码、异构系统 |
| OpenTelemetry | 标准 + SDK/Agent | 厂商中立、正在成为事实标准 | 长期规划 |

图解说明：

- Sleuth 是 Spring Cloud 早期的事实标准，但已停更，官方迁移路径是 Micrometer Tracing + Micrometer Observation API。
- SkyWalking 的 Java Agent 方式是「无侵入」的：启动时挂 `-javaagent`，自动增强 Tomcat、MySQL、Redis、Dubbo 等常见组件的调用。代价是 Agent 版本和 JDK 版本要匹配。
- OpenTelemetry 的意义在于**统一标准**：如果公司有多语言系统，统一到 OTel 可以让后端存储（Jaeger / Tempo / SkyWalking）自由替换。
- 无论哪种，**日志里必须打 traceId**（MDC），否则看到慢调用链路却对不上具体日志，排障还是卡住。

## 组件之间怎么协作

```mermaid
flowchart TB
    subgraph 启动期
        A[应用启动] --> B[读取 bootstrap 配置]
        B --> C[连配置中心拉配置]
        C --> D[连注册中心注册自身]
        D --> E[拉取依赖服务实例列表]
    end
    subgraph 运行期
        F[收到请求] --> G[LoadBalancer 选实例]
        G --> H[Feign / WebClient 发起调用]
        H --> I[Resilience4j / Sentinel 包裹]
        I --> J[Tracing 创建 Span]
        J --> K[序列化发送]
    end
    subgraph 变更期
        L[配置变更] --> M[长轮询 / Bus 事件]
        M --> N[刷新 Environment]
        N --> O[RefreshScope Bean 重建]
        P[实例扩缩容] --> Q[注册中心推送]
        Q --> R[客户端更新缓存]
    end
    E --> F
    K --> S[上报指标与 Span]
    O --> F
    R --> G
```

图解说明：

- 分成启动期 / 运行期 / 变更期三段，是为了说明**不同阶段组件的参与方式完全不同**：启动期是主动拉取，运行期只读本地缓存，变更期是被动推送。
- 启动期顺序不能乱：必须先拿到配置（否则注册时用的端口、标签都是错的），再注册自己，最后拉依赖列表。
- 运行期这条链就是一次远程调用的全部框架开销，每一环都可用插件扩展，也都可能被错误配置拖慢。
- 变更期两条路径是独立的：配置变更走配置中心，实例变化走注册中心，互不影响。

## 版本演进要注意什么

```text
Netflix 第一代（已停更）          Spring 官方/社区替代
─────────────────────────      ─────────────────────────
  Eureka                      →  Nacos / Consul（仍可用 Eureka 但不再演进）
  Ribbon                      →  Spring Cloud LoadBalancer
  Hystrix                     →  Resilience4j / Sentinel
  Zuul 1                      →  Spring Cloud Gateway
  Sleuth                      →  Micrometer Tracing
  Archaius                    →  Spring Cloud Config / Nacos Config

迁移常见坑：
  · Ribbon 和 LoadBalancer 的配置项名字完全不同，配置无法平滑迁移
  · Hystrix 的 @HystrixCommand 在 Resilience4j 下要换成 @CircuitBreaker 等注解
  · Zuul 的 Servlet Filter 要重写成 Gateway 的 GlobalFilter
  · Sleuth 的 MDC 字段名和 Micrometer Tracing 不同，日志格式要同步改
```

图解说明：

- 这张对照表是新项目选型的直接依据：**左侧全部不要选**，右侧才是当前有维护的方案。
- 迁移时最麻烦的不是换依赖，而是**配置项和注解的语义差异**——名字换了但含义可能不同，需要逐项核对而不是全局搜索替换。
- 如果老系统还在用 Netflix 组件且运行稳定，不必强行迁移；但新功能不要再基于它们扩展。
- Spring Cloud 的版本号与 Spring Boot 版本是**强绑定**的，升级 Boot 必须同步升级 Cloud，混用版本会出现各种诡异的自动装配失败。

## 常见误区

- **「Spring Cloud 等于 Spring Boot 加几个 starter」**：starter 只是入口，真正的复杂度在组件之间的交互、配置一致性和失效模式。
- **「配了 Feign 就自动有熔断了」**：熔断是独立组件，必须显式引入并配置，Feign 本身不提供熔断。
- **「注册中心挂了服务就全挂」**：只要客户端缓存了实例列表，注册中心短时不可用不影响调用。这是设计出来的，不是巧合。
- **「网关可以做业务编排」**：网关编排会让它变成新的单体，响应式模型下还容易写出阻塞代码。
- **「链路追踪能解决性能问题」**：它只能告诉你「谁慢」，慢的原因还得靠火焰图、慢 SQL、线程栈来分析。

## 相关笔记

- [微服务框架](microservices-framework.md)
- [分布式治理服务](../distributed-architecture/distributed-governance-service.md)
- [分布式通信架构](../distributed-architecture/distributed-communication-architecture.md)
- [分布式协调服务](../distributed-architecture/distributed-coordination-service.md)
- [分布式日志监控](../distributed-architecture/distributed-log-monitoring.md)
- [分布式缓存技术](../distributed-architecture/distributed-cache-technology.md)
