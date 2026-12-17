---
title: 分布式日志监控
notebook: 专业路线
section: 架构师技术栈 / 分布式架构
source: OneNote 本地全文索引导出
---

# 分布式日志监控

> **一句话**：分布式系统里「一台机器一个日志文件」的做法彻底失效了。可观测性的三根支柱是**日志**（发生了什么）、**指标**（系统状态如何）、**链路**（请求经过哪里）；ELK 负责日志，Prometheus 系负责指标，traceId 把三者串起来。

## 为什么需要集中式日志

```text
单体时代：
  一台机器 → tail -f app.log ✓ 简单

分布式时代：
  50 个实例 × 多个服务 × 多台机器
  ✗ 登录每台机器 grep，效率极低
  ✗ 实例可能已经销毁（日志随容器消失）
  ✗ 一个请求跨越 5 个服务，日志分散在 5 台机器
  ✗ 无法统计「错误率」这类聚合信息
  ✗ 告警要人工盯着

集中式日志系统要解决：
  1. 采集：把各机器的日志可靠地送到中心
  2. 存储：能存大量数据、检索快
  3. 查询：按关键字/时间/服务/traceId 快速检索
  4. 分析：聚合统计（错误率、Top 错误）
  5. 告警：异常时主动通知
```

## ELK / EFK 架构

```mermaid
flowchart LR
    A[应用实例1<br/>日志文件] --> B[Filebeat / FluentBit]
    C[应用实例2<br/>日志文件] --> B
    D[容器 stdout] --> E[FluentBit DaemonSet]
    B --> F[消息队列<br/>Kafka 可选缓冲]
    E --> F
    F --> G[Logstash<br/>解析/过滤/丰富]
    G --> H[Elasticsearch<br/>索引 + 检索]
    H --> I[Kibana<br/>可视化/查询]
    H --> J[告警<br/>ElastAlert/Watcher]
    K[Metricbeat] --> G
    style H fill:#e8f0ff
    style I fill:#fff0e0
```

图解说明：

- **采集层**（Filebeat/FluentBit）轻量、只做收集和转发，不能占用太多资源。
- **Kafka 缓冲**是大流量场景的关键：日志峰值时削峰，防止 Elasticsearch 被写爆。
- **Logstash** 做解析（把文本日志变成结构化字段）、过滤、丰富（加 IP 归属等），但它比较吃资源，所以小规模可以省略。
- **Elasticsearch** 是核心存储和检索引擎；**Kibana** 是查询和可视化界面。
- EFK = Elasticsearch + Fluentd/FluentBit + Kibana，用 Fluent 替代 Logstash 更轻量，K8s 环境常用。

### 采集方式对比

| 方式 | 优点 | 缺点 | 适用 |
|---|---|---|---|
| 写文件 + Filebeat | 对应用无侵入 | 需要磁盘管理、日志轮转 | 传统虚拟机部署 |
| 直接写 stdout + DaemonSet | 容器标准做法、无磁盘 | 需要节点级采集器 | Kubernetes |
| 应用内直接发 ES | 不需中间组件 | 耦合重、影响应用、可能丢日志 | 不推荐 |
| 写 Kafka 再消费 | 削峰、可重放 | 多一层组件 | 大流量 |

图解说明（表格）：

- **容器环境优先 stdout**：容器销毁时文件会丢失，stdout 由节点级采集器统一收集是标准做法。
- 「应用内直接写 ES」不推荐：应用与 ES 强耦合，ES 抖动会影响业务，而且应用崩溃时日志会丢。
- Kafka 缓冲在大流量下几乎是必需的：它让日志采集和存储解耦，ES 挂了也不丢日志。
- 无论哪种方式，**日志采集失败都不能影响业务**：采集器要有本地缓冲和丢弃策略。

## 结构化日志

### 为什么必须结构化

```text
非结构化（文本日志）：
  2024-01-01 10:00:00 ERROR 订单创建失败 userId=1001 orderNo=20240101001 reason=库存不足

  检索：只能全文搜索
    ✗ "查所有 userId=1001 的错误" → 只能模糊匹配，可能误命中
    ✗ "统计每个 reason 的错误数" → 需要写正则解析
    ✗ 不同开发写不同格式 → 无法统一解析

结构化（JSON）：
  {
    "timestamp": "2024-01-01T10:00:00.000Z",
    "level": "ERROR",
    "service": "order-service",
    "traceId": "abc123def456",
    "userId": 1001,
    "orderNo": "20240101001",
    "reason": "库存不足",
    "msg": "订单创建失败"
  }

  检索：按字段精确匹配
    ✓ userId:1001 AND level:ERROR
    ✓ 按 reason 做聚合统计
    ✓ Kibana 可以直接生成图表
```

图解说明：

- 结构化的核心价值是**可检索和可聚合**：字段能精确匹配、能做分组统计。
- `traceId` 必须是**一级字段**，这样才能一条命令查出一个请求的全部日志。
- 统一字段规范（service、level、timestamp、traceId、userId）比日志内容本身更重要。
- 输出的 JSON 一定要用**紧凑格式**（不要 pretty print），否则体积膨胀几倍。

### 日志的级别与规范

```text
日志级别使用原则：
  TRACE  最详细，仅开发调试用，生产关闭
  DEBUG  调试信息，生产默认关闭
  INFO   关键业务节点（下单成功、支付完成），生产默认
  WARN   可预期的异常（重试、降级、参数校验失败但已处理）
  ERROR  影响功能的错误（接口失败、数据不一致）
  FATAL  进程无法继续（启动失败）

规范要点：
  1. 打日志要有上下文：谁(userId) 在哪(方法) 做了什么 操作了什么(orderNo) 结果如何
  2. 不要打敏感信息：密码、身份证、银行卡、完整 token
  3. 不要打大对象：完整请求体/响应体会撑爆存储
  4. 不要在循环里打 INFO（高 QPS 下日志会淹没磁盘）
  5. 异常要带堆栈（ERROR 级别）+ 关键参数
  6. 错误日志要能「定位问题」，不要只写 "系统异常"
```

图解说明：

- 日志级别不是随便定的：INFO 是生产默认级别，打太多会淹没存储，打太少又无法定位问题。
- **敏感信息**是合规红线：日志里出现身份证号、密码是安全事故。
- 「不要在循环里打 INFO」是实战经验：一次请求循环 1000 次就是 1000 条日志，高 QPS 下直接打爆 IO。
- ERROR 日志要「能定位问题」：只写「系统异常」等于没写，必须带上关键业务标识和堆栈。

## 指标监控

### 指标的类型

```text
Counter   只增不减的计数
  请求总数、错误总数、订单创建数
  用法：rate(counter[5m]) 得到每秒速率

Gauge     可增可减的瞬时值
  内存使用量、队列长度、连接数、CPU 使用率

Histogram 分布统计（分桶）
  请求耗时分布 → 可算 P50/P95/P99
  请求大小分布

Summary   客户端预计算的分位数
  在应用侧算好 P99，精度由客户端控制

关键指标（RED / USE 方法）：
  RED（面向请求的服务）：
    Rate      请求速率 QPS
    Errors    错误率
    Duration  响应时间分布
  USE（面向资源的组件）：
    Utilization  使用率（CPU、内存、磁盘）
    Saturation   饱和度（队列长度、线程池等待）
    Errors       错误（磁盘错误、网络丢包）
```

图解说明：

- Counter/Gauge/Histogram/Summary 四种类型要分清：**算速率用 Counter，看瞬时用 Gauge，算分位数用 Histogram**。
- **Histogram 是做 P99 的标准方式**，Summary 的分位数在客户端算，不支持跨实例聚合（这是常见坑）。
- RED 方法适合**服务层**（每请求视角），USE 方法适合**资源层**（CPU、内存、磁盘、连接池）。
- 指标和日志的分工：**指标告诉你「有问题」，日志告诉你「为什么」**。

### Prometheus 体系

```mermaid
flowchart LR
    A[应用<br/>暴露 /metrics] -->|拉取| B[Prometheus]
    C[Exporter<br/>node/mysql/redis] -->|拉取| B
    D[Pushgateway<br/>短生命周期任务] -->|推送| B
    B --> E[TSDB<br/>时序存储]
    E --> F[Grafana<br/>可视化]
    E --> G[Alertmanager<br/>告警路由]
    G --> H[邮件/钉钉/企微/PagerDuty]
    I[PromQL<br/>查询语言] --> E
    style E fill:#e8f0ff
    style G fill:#ffe0e0
```

```text
Prometheus 的拉取模型：
  服务暴露 /metrics 端点 → Prometheus 定期来拉
  ✓ 服务发现自动发现新实例（配合 K8s/Consul）
  ✓ 中心端控制采集频率，服务端无状态
  ✗ 短生命周期任务（批处理）拉不到 → 需要 Pushgateway
  ✗ 跨网络/防火墙场景不便 → 需要联邦或 remote write

PromQL 常用表达式：
  rate(http_requests_total[5m])                    QPS
  sum by (status) (rate(http_requests_total[5m]))   按状态码分组
  histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))  P99
  up == 0                                           实例下线
  process_resident_memory_bytes / 1024 / 1024       内存 MB

标签（Label）的设计：
  ✓ 标签用于分组聚合：service、instance、method、status
  ✗ 不要把高基数维度放进标签（userId、orderId）
     ⇒ 会导致时间序列数量爆炸（每个组合一条序列）
```

图解说明：

- Prometheus 用**拉取模型**：服务暴露指标端点，Prometheus 来拉。这与「服务主动上报」相反，好处是中心可控、服务端无状态。
- **标签基数是最大的坑**：把 userId 放进标签会产生百万级时间序列，直接打爆内存。
- Histogram 的 `le` 标签配合 `histogram_quantile` 是算 P99 的标准写法，要记住这个模式。
- Alertmanager 负责**告警的去重、分组、静默、路由**，没有它告警会刷屏。

### 告警设计

```text
告警的三个层次：
  1. 基础设施层：机器宕机、磁盘满、内存不足、网络丢包
  2. 服务层：错误率、RT、QPS 突降、线程池满、连接池耗尽
  3. 业务层：下单成功率下降、支付失败率上升、注册量骤降

告警规则设计原则：
  ✓ 告警必须可行动（收到后知道该做什么）
  ✓ 用持续时间过滤毛刺（for: 5m）
  ✓ 错误率用「比例」而不是「绝对数」（低流量服务绝对数没意义）
  ✓ 分级：P0（立即处理）/ P1（尽快）/ P2（工作时间）
  ✓ 静默与抑制：机器宕机时，不要再报「服务不可用」等衍生告警
  ✗ 不要告警「CPU 到了 80%」这类无明确动作的指标
  ✗ 不要让告警刷屏（一次故障发 100 条告警）

告警疲劳是最大的问题：
  每天几十条告警 → 真正重要的被忽略
  ⇒ 定期回顾告警：误报的删掉，漏报，补上
```

图解说明：

- **告警必须可行动**：收到告警后不知道该做什么的，就是噪音，长期会让人麻木。
- `for: 5m` 这样的持续时间过滤能消除大量毛刺误报。
- 用**比例**而不是绝对数：低流量服务 1 分钟 3 个错误是正常的，高流量服务 3 个错误可能完全正常。
- 告警抑制很重要：机器宕机会引发一连串衍生告警，要用依赖关系抑制，只报根因。
- **告警疲劳是真实的失败模式**：定期清理告警规则和误报是运维的常规工作。

## 三者如何串联

```mermaid
sequenceDiagram
    participant U as 用户
    participant G as 网关
    participant O as 订单服务
    participant P as 支付服务
    Note over G: 生成 traceId=abc123
    U->>G: 下单请求
    G->>O: Header: traceparent=abc123
    Note over O: 日志带 traceId=abc123
    O->>P: Metadata: traceparent=abc123
    Note over P: 支付失败，ERROR 日志
    P-->>O: 失败
    O-->>G: 失败
    G-->>U: 失败
    Note over G,P: 链路追踪系统：一条 trace 串起所有 span<br/>日志系统：按 traceId 查出所有日志<br/>指标系统：错误率上升触发告警
```

图解说明：

- 三者的串联靠 **traceId**：网关生成，随请求传播到每个服务，同时写入日志和 span。
- **发现问题的路径是「指标 → 链路 → 日志」**：指标告警发现异常，链路追踪定位到哪个服务哪个接口，日志看具体错误。
- traceId 的传播必须在所有边界上打通：HTTP header、gRPC metadata、MQ 消息头、线程池装饰器。
- 漏传 traceId 是最常见的坑：异步线程、定时任务、消息消费都要显式传递。

### 落地清单

```text
日志：
  □ 统一 JSON 结构化格式
  □ 必含字段：timestamp/level/service/traceId/msg
  □ 敏感信息脱敏
  □ 日志级别可在运行时动态调整
  □ 采集器有本地缓冲，采集失败不影响业务
  □ 设置保留期（热 7 天 / 冷 30 天+）

指标：
  □ 每个服务暴露 RED 指标
  □ 中间件指标（DB/Redis/MQ）通过 Exporter 采集
  □ 标签基数控制（禁止高基数维度）
  □ 核心业务指标（下单成功率等）
  □ 仪表盘按服务/业务分组

链路：
  □ traceId 全边界传递（含线程池、MQ）
  □ 采样策略（尾部采样优先）
  □ 关键 span 埋点（DB、Redis、外部调用）

告警：
  □ 分级 + 路由 + 静默
  □ 每条告警都有处理预案
  □ 定期回顾误报
```

图解说明：

- 这份清单的顺序对应「先能看、再能查、最后能自动发现问题」的实施路径。
- 「日志级别可运行时动态调整」非常重要：线上出问题时能临时开 DEBUG 而不用重启。
- 「标签基数控制」是指标系统最常见的踩坑点，必须在规范里明令禁止。
- 「每条告警都有处理预案」是区分成熟团队和业余团队的标志。

## 常见误区

- **「日志越多越好」**：日志有存储、IO、网络成本，无价值的日志会淹没关键信息。
- **「有 ELK 就有可观测性」**：ELK 只解决日志，指标和链路追踪缺一不可。
- **「指标标签越细越好」**：高基数标签（userId、orderId）会让时间序列爆炸。
- **「告警越多越安全」**：告警疲劳会导致真正重要的告警被忽略。
- **「采集器不影响业务」**：采集器如果没有限速和缓冲，日志洪峰会打满磁盘 IO 和网络。
- **「只监控技术指标就够」**：业务指标（下单成功率、支付失败率）往往比技术指标更早发现问题。

## 相关笔记

- [分布式协调服务](distributed-coordination-service.md)
- [分布式实战](distributed-practice.md)
- [分布式导论](distributed-introduction.md)
- [分布式并发编程](distributed-concurrent-programming.md)
- [分布式搜索引擎](distributed-search-engine.md)
- [分布式治理服务](distributed-governance-service.md)
- [分布式消息中间件](distributed-message-middleware.md)
- [分布式架构基础](distributed-architecture-basics.md)
