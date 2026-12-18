---
title: Elasticsearch<介绍>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# Elasticsearch<介绍>

> **一句话**：ES = **Lucene 的倒排索引内核 + 分片副本的分布式外壳 + RESTful 的易用接口**，把「全文检索」和「聚合分析」这两件大数据量下数据库干不好的事变成开箱即用。

## 一、Elasticsearch 是什么

Elasticsearch（简称 ES）是一个基于 Lucene 构建的开源、分布式、RESTful 接口的全文搜索引擎。Elasticsearch 同时还是一个分布式文档数据库（Document Database），其中每个字段均是被索引的数据且可被搜索，它能够扩展至数以百计的服务器存储以及处理 PB 级的数据。它可以在很短的时间内存储、搜索和分析大量的数据。它通常作为具有复杂搜索场景情况下的核心发动机。

用一句话概括：**ES = Lucene 的分布式封装 + RESTful API + 近实时的搜索与分析能力**。

拆开看这一定义里的几个关键词：

- **基于 Lucene**：Lucene 是 Java 编写的全文检索引擎库，只提供倒排索引（Inverted Index）与检索能力，不负责分布式、不提供 HTTP 接口。ES 在 Lucene 之上补齐了分布式存储、集群管理、故障转移、REST API 与聚合分析。
- **分布式**：数据被切分成多个分片（Shard），分散在多台节点上；副本分片（Replica）提供冗余与高可用。
- **RESTful 接口**：几乎所有操作都通过 HTTP + JSON 完成，`curl` 就能用，学习成本低、语言无关。
- **文档数据库**：数据以 JSON 文档形式存储，没有严格的表结构（Schema），但可以通过映射（Mapping）约束字段类型。
- **全文搜索**：默认对字符串字段建立倒排索引，支持分词、同义词、相关性打分（BM25）等能力。

### 1.1 文档数据库与关系型数据库的差异

| 关系型数据库 | Elasticsearch |
| --- | --- |
| 数据库（Database） | 索引（Index） |
| 表（Table） | 类型（Type，7.x 起已废弃，8.x 彻底移除） |
| 行（Row） | 文档（Document） |
| 列（Column） | 字段（Field） |
| Schema（建表时固定） | Mapping（可动态推断，也可显式定义） |
| SQL | Query DSL（JSON 语法的查询语言） |
| 事务（ACID） | 单文档操作具备原子性，无跨文档事务 |
| 精确匹配为主 | 全文检索 + 相关性排序 + 聚合分析 |

需要强调：ES **不是**要取代关系型数据库。它擅长"检索与聚合"，不擅长强事务、多表关联更新与高频点查的强一致性场景。典型架构是 MySQL 存业务数据，变更同步（Logstash / Canal / 自研同步程序）到 ES 供搜索与分析使用。

```mermaid
flowchart LR
    subgraph 业务写链路
        API[业务服务] -->|事务写入| MY[(MySQL<br/>权威数据源)]
    end
    subgraph 同步
        MY -->|binlog| CANAL[Canal / Logstash<br/>自研同步程序]
        CANAL -->|批量写入| ES[(Elasticsearch<br/>检索与分析)]
    end
    subgraph 业务读链路
        Q[搜索/分析请求] --> ES
        ES -->|命中结果| Q
        Q -->|回查强一致字段<br/>如库存/价格| MY
    end
```

图解说明：

- MySQL 仍是**权威数据源**（唯一真相），ES 只是它的"检索视图"，两者通过 binlog 同步保持最终一致。
- 同步有延迟，所以强一致字段（库存、余额）必须回查 MySQL，不能直接信 ES 里的值。
- 反过来把 ES 当主库是典型误用：没有跨文档事务、refresh 有延迟、副本异步，账务类场景一定会出问题。

## 二、可扩展性与高可用：垂直扩展 vs 水平扩展

Elasticsearch 就是为了高可用和可扩展而生的。可以通过购置性能更强的服务器来完成，称为垂直扩展或者向上扩展（Vertical Scale / Scaling Up），或增加更多的服务器来完成，称为水平扩展或者向外扩展（Horizontal Scale / Scaling Out）。

尽管 ES 能够利用更强劲的硬件，垂直扩展毕竟还是有它的极限：单机 CPU 核数、内存容量、磁盘 IOPS 与单机故障域都是硬上限，采购成本随配置呈非线性增长，并且升级通常需要停机。真正的可扩展性来自于水平扩展，通过向集群中添加更多的节点来分担负载，增加可靠性。

在大多数数据库中，水平扩展通常都需要你对应用进行一次大的重构来利用更多的节点（分库分表、引入中间件路由、改写 SQL 等）。而 ES 天生就是分布式的：它知道如何管理多个节点来完成扩展和实现高可用性。这也意味着你的应用不需要做任何的改动——集群扩容后，分片会自动重新均衡（Rebalance），客户端只要连任意一个节点即可。

```mermaid
flowchart TD
    A[数据量/查询压力增长] --> B{先做哪种扩展?}
    B -->|垂直扩展<br/>换更强的机器| C[加 CPU / 内存 / SSD]
    C --> C1[无需改架构]
    C1 --> C2[上限是单机物理极限<br/>成本非线性增长<br/>升级通常要停机]
    B -->|水平扩展<br/>加更多节点| D[向集群添加节点]
    D --> D1[分片自动 Rebalance<br/>应用代码零改动]
    D1 --> D2[容量与并发近似线性增长<br/>单节点故障由副本兜底]
    C2 --> E{单机到顶了?}
    E -->|是| D
    E -->|否| F[继续用垂直扩展]
    D2 --> G[生产推荐形态]
```

图解说明：

- 垂直扩展的硬约束是单机物理极限与停机窗口，成本随配置非线性上升，很快见顶。
- 水平扩展的关键是「应用零改动」：分片重均衡由集群自己完成，客户端连任意节点都能拿到全量视图。
- 实践上两者常结合：先按单节点合理规格选型，再靠节点数扩容量——所以单分片大小与单节点分片数的规划才那么重要。

### 2.1 集群的组成要素

- **节点（Node）**：一个 ES 进程实例。按角色可分为主节点（Master，负责集群元数据与分片分配）、数据节点（Data，承载分片与查询计算）、协调节点（Coordinating，接收请求并分发/汇总）、以及 ingest、ml 等角色。节点角色可配置，生产环境建议主节点与数据节点分离。
- **集群（Cluster）**：共享同一个 `cluster.name` 的节点集合。
- **索引（Index）**：文档的逻辑集合，是数据组织的基本单位。
- **分片（Shard）**：索引的物理切分单位。分片数在创建索引时确定（`number_of_shards`），7.x 之后默认值一般为 1；主分片数**不可在线修改**（需要 Reindex 或 Split/Shrink 索引），这一点在容量规划时尤其重要。
- **副本（Replica）**：`number_of_replicas` 控制副本分片数量。副本既提供高可用（主分片故障时副本提升为主），也能分担读请求。副本数可随时动态调整。

容量估算的通用做法：单个分片大小控制在几十 GB 量级（常见建议 10 GB～50 GB，具体以实际场景压测为准），单节点承载的分片总数不宜过多（每个分片都有元数据与资源开销）。分片过小会导致元数据膨胀与查询开销上升，分片过大则再均衡与恢复时间变长。

### 2.2 写入与读取的近实时（NRT）特性

ES 并不是"写完立刻可搜"。文档写入后先进入内存缓冲区（Buffer）与事务日志（Translog），默认每隔 1 秒（`refresh_interval`）执行一次 refresh 生成新的 Lucene 段（Segment），此时才可被搜索到；因此是**近实时（Near Real-Time）**，不是强实时。flush 操作会把段持久化到磁盘并清空 translog。理解这一点可以避免"数据写了但搜不到"这类误判。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant P as 主分片
    participant T as Translog
    participant B as 内存 Buffer
    participant R as 副本分片
    participant D as 磁盘 Segment
    C->>P: index 一条文档
    P->>T: 追加写入 Translog (崩溃可恢复)
    P->>B: 写入内存 Buffer
    P->>R: 并行复制到副本
    R-->>P: 副本确认
    P-->>C: 返回 _result: created
    Note over B,D: refresh_interval 到点 (默认 1s)
    B->>D: refresh 生成新 Segment (此时才可被搜到)
    Note over T,D: flush / translog 满
    D->>D: Segment 落盘 + 清空 Translog
```

图解说明：

- 写入分三步：**Translog（持久性）+ Buffer（可搜索性）+ 副本复制（高可用）**，返回成功只代表前两步完成。
- 「可被搜索」与「已写入」之间隔着一次 refresh，默认 1 秒，这就是「近实时」的由来。
- Translog 保证进程崩溃后不丢数据；它被清空的前提是 Segment 已安全落盘（flush）。
- 大批量导入时常临时调大 `refresh_interval`，就是减少 refresh 次数换写入吞吐。

```text
倒排索引 + 分片副本的完整布局（3 主分片 × 1 副本，3 节点）

  索引 products
  ┌──────────────────────────────────────────────────────────┐
  │  文档集合：doc1, doc2, doc3, doc4 ...                      │
  └──────────────────────────────────────────────────────────┘
                    │ 按 _id 哈希路由
        ┌───────────┼───────────┐
        ▼           ▼           ▼
     主分片 P0    主分片 P1    主分片 P2
        │           │           │
        ▼           ▼           ▼
  ┌──────────┐ ┌──────────┐ ┌──────────┐
  │ Node-1   │ │ Node-2   │ │ Node-3   │
  │  [P0]    │ │  [P1]    │ │  [P2]    │   ← 主分片
  │  [R2]    │ │  [R0]    │ │  [R1]    │   ← 副本分片（错开放置）
  └──────────┘ └──────────┘ └──────────┘

  关键规则：同一分片的主与副本永远不在同一节点
  写入 → 落到主分片 → 并行复制到副本
  读取 → 主或副本均可服务（分摊读压力）
```

图解说明：

- 分片是索引的**物理切分单位**，副本是某个主分片的完整拷贝；主与副本必须错开在不同节点，否则节点挂了就同时丢。
- 路由按文档 `_id` 哈希决定落在哪个主分片，所以写入时**不需要**客户端知道分片位置。
- 副本数可动态调整（改 `number_of_replicas` 即生效），主分片数**创建后不可改**——这是容量规划必须前置的原因。

## 三、为什么全文检索快：倒排索引

ES 的查询速度来源于 Lucene 的倒排索引。普通数据库的正排索引是"文档 → 词"，而倒排索引是"词 → 文档列表"：

```text
文档 1: "分布式 搜索引擎 入门"
文档 2: "搜索引擎 的 分片 机制"

倒排索引（term -> posting list）：
分布式   -> [1]
搜索引擎 -> [1, 2]
入门     -> [1]
分片     -> [2]
机制     -> [2]
```

查询"搜索引擎"时，直接定位到 posting list `[1, 2]`，无需扫描全部文档。配合词典的 FST（Finite State Transducer）结构、posting list 的压缩、跳表（Skip List）加速多条件求交，以及段内的不可变设计，检索复杂度远低于全表扫描。

字符串字段在写入时会被**分词器（Analyzer）**切分：先由字符过滤器（Character Filter）处理字符，再由分词器（Tokenizer）切词，最后由词元过滤器（Token Filter）做小写化、去停用词、同义词扩展等。中文默认的分词效果不理想（按单字切分），通常需要安装 IK 等中文分词插件，这一点在中文业务里几乎是必做项。

ES 7.x 起引入了 `keyword` 与 `text` 的明确分工：`text` 用于全文检索（会被分词），`keyword` 用于精确匹配、排序与聚合（不分词，整体作为一个词项）。选错类型是新手最常见的建模错误。

```text
正排索引 vs 倒排索引 —— 同样的数据，两种读法

正排（文档 → 词），像书的目录页
  doc1 ──► ["分布式", "搜索引擎", "入门"]
  doc2 ──► ["搜索引擎", "的", "分片", "机制"]
  doc3 ──► ["分片", "副本", "高可用"]
  查询「搜索引擎」：必须逐条扫描全部文档 → O(N)

倒排（词 → 文档列表），像书末的索引页
  分布式   ──► [doc1]
  搜索引擎 ──► [doc1, doc2]
  入门     ──► [doc1]
  分片     ──► [doc2, doc3]
  机制     ──► [doc2]
  副本     ──► [doc3]
  高可用   ──► [doc3]
  查询「搜索引擎」：一次查表定位到 [doc1, doc2] → 与文档总数无关

  复杂条件还能在 posting list 上直接求交/求并：
  「搜索引擎 AND 入门」 → [doc1,doc2] ∩ [doc1] = [doc1]
  「分片 OR 副本」    → [doc2,doc3] ∪ [doc3] = [doc2,doc3]
```

图解说明：

- 倒排的价值在于**把"扫描全部文档"变成"查一次词典"**，检索复杂度与文档总量基本脱钩。
- 多条件查询在倒排索引上就是 posting list 的求交/求并，配合跳表（Skip List）可以跳过大量无关项。
- 代价是写入变重（每条文档都要分词、更新词典与 posting list）且索引体积膨胀——ES 天然「读快写慢」。
- 排序与聚合不走倒排索引，而走列式的 **doc values**，这也是 `keyword`/`numeric`/`date` 字段才能高效排序聚合的原因。

```mermaid
flowchart TD
    A[一个字符串字段要建索引] --> B{这个字段怎么用?}
    B -->|需要分词搜索<br/>如商品标题/正文| C[text]
    B -->|精确匹配/排序/聚合<br/>如类目/状态/订单号| D[keyword]
    C --> C1[会被分词器切分<br/>建立倒排索引]
    C1 --> C2[不能直接排序聚合<br/>需要配子字段]
    C2 --> C3["fields: { keyword: {...} }<br/>一个字段两种用法"]
    D --> D1[不分词，整体作为一个词项]
    D1 --> D2[可直接 term 查询<br/>可排序可聚合]
    C3 --> E[写入前显式定义 mapping]
    D2 --> E
    E --> F[避免动态 mapping 推断错类型]
```

图解说明：

- 判断标准只有一条：**这个字段是拿来「搜」的还是拿来「筛/排/聚」的**，前者 text，后者 keyword。
- 常见折中是 `text` + `keyword` 子字段：既支持分词检索，也支持精确匹配与排序聚合。
- 一旦动态 mapping 把值推断成 `text` 而你其实要 `keyword`，只能重建索引 + Reindex，所以生产建议先建 mapping 再导数据。

## 四、典型使用场景

### 4.1 站内搜索 / 电商商品搜索

当你经营一家网上商店，你可以让你的客户搜索你卖的商品。在这种情况下，你可以使用 Elasticsearch 来存储你的整个产品目录和库存信息，为客户提供精准搜索，可以为客户推荐相关商品。

实践中常见的做法是：商品主数据存 MySQL，变更后同步到 ES；搜索接口走 ES，支持关键词分词匹配、多字段加权（标题权重高于描述）、品牌/类目/价格区间过滤、价格或销量排序、高亮（Highlight）展示命中词，以及"猜你喜欢"的相似商品推荐（可用 `more_like_this` 或向量检索能力）。库存这类强一致字段则应回查业务库，避免把 ES 当成库存的权威数据源。

### 4.2 日志与交易数据检索分析

当你想收集日志或者交易数据的时候，需要分析和挖掘这些数据，寻找趋势，进行统计，总结，或发现异常。在这种情况下，你可以使用 Logstash 或者其他工具来进行收集数据，当这些数据存储到 Elasticsearch 中。你可以搜索和汇总这些数据，找到任何你感兴趣的信息。

这就是 ELK（Elasticsearch + Logstash + Kibana）技术栈的典型用法：Filebeat 采集日志 → Logstash（或 ingest pipeline）解析加工 → Elasticsearch 存储与索引 → Kibana 可视化与告警。日志场景的特点是写入量大、查询模式相对固定、保留周期明确，因此通常按时间建立索引（如按天），并配合索引生命周期管理（ILM）做冷热分层与过期删除，避免无限增长撑爆磁盘。

```mermaid
flowchart LR
    subgraph 采集
        F1[应用日志文件] --> FB[Filebeat<br/>轻量采集]
        F2[容器 stdout] --> FB
        F3[数据库慢日志] --> FB
    end
    subgraph 加工
        FB --> LS[Logstash / ingest pipeline<br/>解析 清洗 字段映射]
    end
    subgraph 存储
        LS -->|按天写索引| IDX1[logs-2025.01.01]
        LS -->|按天写索引| IDX2[logs-2025.01.02]
        IDX1 --> HOT[热节点<br/>SSD 近 7 天]
        IDX2 --> WARM[温节点<br/>HDD 30 天内]
        WARM --> COLD[冷节点 / 归档]
        COLD --> DEL[ILM 到期删除]
    end
    subgraph 消费
        HOT --> KB[Kibana 仪表盘]
        WARM --> KB
        KB --> AL[告警规则]
    end
```

图解说明：

- 采集、加工、存储、消费四段是解耦的，任一段扩容或替换不影响其他段。
- 按时间建索引（`logs-YYYY.MM.DD`）的好处是**过期数据直接删索引**，比逐条 delete 高效得多。
- ILM 负责把索引从热到温到冷再到删除的自动流转，日志量大的系统不配 ILM 一定会撑爆磁盘。
- Filebeat 只做采集与简单处理，重活留给 Logstash 或 ES 的 ingest pipeline，避免采集端吃满业务机器资源。

### 4.3 价格提醒 / 规则匹配

当你运行一个价格提醒的平台，可以给客户提供一些规则，例如客户有兴趣购买一个电子设备，当商品的价格在未来一个月内价格低于多少钱的时候通知客户。在这种情况下，你可以把供应商的价格，把他们定期存储到 Elasticsearch 中，使用定时器过滤来匹配客户的需求，当查询到价格低于客户设定的值后给客户发送一条通知。

这类场景本质上是"周期性批量匹配"：定时任务拉取最新价格写入 ES，然后按用户规则构建查询（价格区间 + 品类过滤），命中的记录再触发通知。设计时要注意两点：规则数量大时应避免逐条用户查询，尽量按品类/价格批量分组查询后在做应用层归并；通知要有幂等去重，防止同一用户被反复提醒。

### 4.4 商业智能与数据分析

当有大量数据（千万条以上的记录）时，你有商业智能分析的需求，希望快速调查、分析和可视化。在这种情况下，你可以使用 Elasticsearch 来存储你的数据，然后用 Kibana 建立自定义的仪表盘或者任何你熟悉的语言开发展示界面，你可以使用 Elasticsearch 的聚合功能来执行复杂的商业智能与数据查询。

ES 的聚合（Aggregation）框架支持桶聚合（terms、range、date_histogram、filters 等）与指标聚合（avg、sum、max、min、cardinality、percentiles 等），可以组合成多层级下钻分析，是其"搜索 + 分析"双重定位的关键。需要提醒的是：聚合是基于倒排索引的 doc values 实现的，适合大批量聚合而非小范围精确统计；`cardinality` 是近似去重（HyperLogLog++），需要精确去重时应回源计算。

### 4.5 大规模案例：GitHub

对于程序员来说，比较有名的案例是 GitHub，GitHub 的搜索是基于 Elasticsearch 构建的，在 github.com/search 页面，你可以搜索项目、用户、issue、pull request，还有代码。共有 40 ~ 50 个索引库，分别用于索引网站需要跟踪的各种数据。虽然只索引项目的主分支（master），但这个数据量依然巨大，包括 20 亿个索引文档，30TB 的索引文件。

这个案例很好地说明了 ES 的能力边界与工程要求：不同业务实体（仓库、用户、issue、PR、代码）各自建索引，避免一个超大索引承载所有查询模式；代码搜索对分词与索引膨胀更敏感；如此规模必然是大量节点的水平扩展集群，并且需要严格控制分片大小与副本策略。

## 五、快速上手示例

ES 的接口是 RESTful 的，下面几个命令能覆盖最常用的操作（命令在 Linux/macOS 终端执行；Windows 可用 PowerShell 的 `Invoke-RestMethod`，或直接用 Kibana 的 Dev Tools）。

```bash
# 1. 查看集群基本信息与健康状态
curl -X GET "localhost:9200"
curl -X GET "localhost:9200/_cluster/health?pretty"
# 输出中的 status：green 表示主分片与副本全部正常；yellow 表示主分片正常但副本未分配（单节点常见）；red 表示有主分片不可用

# 2. 创建索引并显式定义 mapping（推荐生产环境显式建索引）
curl -X PUT "localhost:9200/products" -H "Content-Type: application/json" -d '{
  "settings": { "number_of_shards": 1, "number_of_replicas": 1 },
  "mappings": {
    "properties": {
      "name":     { "type": "text", "fields": { "keyword": { "type": "keyword" } } },
      "category": { "type": "keyword" },
      "price":    { "type": "double" },
      "created":  { "type": "date" }
    }
  }
}'
# 说明：name 用 text 支持全文检索，同时用子字段 keyword 支持精确匹配与排序

# 3. 写入文档（不指定 _id 时由 ES 自动生成；指定 _id 则是覆盖式写入）
curl -X POST "localhost:9200/products/_doc" -H "Content-Type: application/json" -d '{
  "name": "无线降噪耳机 Pro", "category": "audio", "price": 1299.0, "created": "2025-01-01T10:00:00"
}'
# 返回结果中 "_result": "created" 表示新增；"updated" 表示更新了已有文档

# 4. 全文检索 + 过滤 + 排序 + 高亮
curl -X GET "localhost:9200/products/_search" -H "Content-Type: application/json" -d '{
  "query": {
    "bool": {
      "must":   [ { "match": { "name": "降噪耳机" } } ],
      "filter": [ { "term": { "category": "audio" } }, { "range": { "price": { "lte": 2000 } } } ]
    }
  },
  "sort": [ { "price": "asc" } ],
  "highlight": { "fields": { "name": {} } },
  "from": 0, "size": 10
}'
# 说明：must 参与相关性打分，filter 不打分但可以被缓存，性能更好；deep pagination（from 很大）代价高，应改用 search_after

# 5. 聚合分析：按类目统计商品数与平均价格
curl -X GET "localhost:9200/products/_search" -H "Content-Type: application/json" -d '{
  "size": 0,
  "aggs": {
    "by_category": {
      "terms": { "field": "category" },
      "aggs": { "avg_price": { "avg": { "field": "price" } } }
    }
  }
}'
# size: 0 表示只要聚合结果、不要原始文档
```

```mermaid
sequenceDiagram
    participant C as 客户端
    participant CO as 协调节点
    participant S1 as 分片 0
    participant S2 as 分片 1
    participant S3 as 分片 2
    C->>CO: GET /products/_search
    CO->>CO: 解析 Query DSL 与路由
    par 并行下发
        CO->>S1: 查询本分片倒排索引
        CO->>S2: 查询本分片倒排索引
        CO->>S3: 查询本分片倒排索引
    end
    S1-->>CO: 本分片命中文档 + 打分
    S2-->>CO: 本分片命中文档 + 打分
    S3-->>CO: 本分片命中文档 + 打分
    CO->>CO: 全局排序 + 归并 + 取 from/size
    CO->>CO: 高亮片段生成
    CO-->>C: 返回 hits 与聚合结果
```

图解说明：

- 客户端只需连**任意一个节点**，该节点自动充当协调节点，负责分发与归并，这就是 ES 的"无中心"体验。
- 分布式搜索的三个阶段：**Query 阶段**各分片返回本地 TopN → **Fetch 阶段**按全局排序取回文档内容 → **合并阶段**聚合结果。
- 聚合同理：各分片先算局部桶与指标，协调节点再做全局归并，所以 `cardinality` 这类去重只能是近似值。
- 深分页（`from` 很大）贵就贵在这里：每个分片都要取 `from + size` 条，协调节点再丢弃前面的，代价随 `from` 线性增长。
## 六、常见问题与注意事项

```mermaid
flowchart TD
    A[遇到问题] --> B{现象是什么?}
    B -->|数据写了搜不到| C{等过 1 秒以上?}
    C -->|没有| D[正常的 refresh 延迟<br/>近实时特性]
    C -->|等过了| E{refresh_interval<br/>是否被调大?}
    E -->|是| F[临时调大是为了导数据<br/>导完记得调回]
    E -->|否| G[检查查询 DSL 与字段类型<br/>text vs keyword]
    B -->|集群状态异常| H{status 是什么颜色?}
    H -->|yellow| I[主分片正常<br/>副本未分配<br/>单节点必 yellow]
    H -->|red| J[有主分片不可用<br/>数据不完整<br/>立即处理]
    B -->|深分页报错| K[from+size 超过<br/>max_result_window]
    K --> L[改用 search_after<br/>或 Scroll/PIT]
    B -->|内存吃紧/GC 长| M[堆是否超过物理内存一半?]
    M -->|是| N[调小堆<br/>把内存留给 page cache]
    M -->|否| O[查分片数是否过多<br/>元数据膨胀]
```

图解说明：

- 「搜不到」先排除时间因素：近实时意味着刚写入的数据默认要等一次 refresh（约 1 秒）才可见。
- yellow 往往是**正常状态而非故障**：单节点集群放不下副本，必然 yellow；只有 red 才代表数据真的不完整。
- 深分页与内存问题都属于「设计期就该规避」的坑：分页方案与堆大小应在建索引前定好，跑起来再改代价很高。

1. **分片数不能在线改**。主分片数创建后固定，副本数可改。容量预估不足时只能 Reindex 或 Split/Shrink 索引，代价不小。
2. **深分页性能陷阱**。`from + size` 超过 `index.max_result_window`（默认 10000）会被拒绝；翻页应使用 `search_after` + 排序游标，导出全量使用 Scroll 或 `search_after` 配合 PIT。
3. **不要把 ES 当唯一数据源**。ES 没有跨文档事务，refresh 有延迟，副本同步是异步的。业务需要强一致时以关系库为准。
4. **yellow 状态不等于故障**。单节点集群因为无法分配副本必然是 yellow；red 才意味着有主分片不可用、数据不完整。
5. **写入性能调优**：批量写入用 `_bulk`，单批控制在数 MB 量级；关闭副本（`number_of_replicas: 0`）再重建可加速全量导入；必要时临时调大 `refresh_interval`。
6. **内存与堆**：JVM 堆通常不超过物理内存的一半，剩余留给 Lucene 的操作系统页缓存（page cache）；堆过大会导致 GC 停顿明显。
7. **动态 mapping 的隐患**：不做显式 mapping 时 ES 会按首次出现的值推断类型，一旦推断成 `text` 再想改成 `keyword` 就必须重建索引。生产环境建议先定义 mapping 再导数据。
8. **中文分词**：默认标准分词器对中文基本按字切分，召回和精度都不理想，应按需安装中文分词插件，并配合自定义词典（词典更新通常需要重建索引才完全生效，以具体插件版本为准）。
9. **版本差异**：7.x 起废弃 type、8.x 移除 type；8.x 默认开启安全特性（认证与 TLS），接口调用需要账号与证书。各版本的默认参数与支持能力不同，**以具体版本为准**。

## 七、小结

Elasticsearch 以 Lucene 的倒排索引为内核，通过分片与副本实现天然的分布式存储，通过 RESTful 接口提供易用的搜索与分析能力，并依靠水平扩展突破单机极限。它的核心价值在于：让"搜索"和"聚合分析"这两类在大数据量下传统数据库难以胜任的任务变得简单且高效。

选型判断可以简化为三句话：

- 需要**全文检索、相关性排序、复杂筛选与聚合**——ES 合适；
- 需要**强事务、多表关联、精确的库存/账务一致性**——应该用关系型数据库；
- 数据量小、查询简单——先用数据库的索引就够，不必过早引入 ES。

理解了"文档 + 倒排索引 + 分片副本 + 近实时"这四个关键词，就掌握了 ES 的骨架；剩下的工程问题（分片规划、mapping 建模、查询调优、生命周期管理）都需要结合业务数据量与查询模式来实测决策。

## 相关笔记

- [elasticsearch-介绍](elasticsearch-introduction.md)
- [elasticsearch-安装](elasticsearch-install.md)
- [mongodb-介绍](mongodb-introduction.md)
- [mongodb-安装](mongodb-install.md)
- [rabbitmq-介绍](rabbitmq-introduction.md)
