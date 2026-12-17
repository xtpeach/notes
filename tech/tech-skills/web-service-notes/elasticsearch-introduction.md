---
title: ElasticSearch<介绍>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# ElasticSearch<介绍>

> **一句话**：ES = JSON 文档模型 + 倒排索引 + 分片副本分布式架构 + 近实时（refresh 决定可见性），这四点能解释绝大多数"查不到"和"为什么慢"。

## 一、定位与由来

ElasticSearch（常写作 Elasticsearch，简称 ES）是基于 Apache Lucene 的开源分布式搜索与分析引擎。它把 Lucene 这个"单机检索库"扩展成了可以在多台机器上协同工作的服务，对外只暴露 HTTP 接口和 JSON 数据，因此任何语言都能很方便地接入。

它最初由 Shay Banon 在 2010 年前后发布（早期版本代号 Compass 的延续），随后衍生出完整的 Elastic Stack（早期称 ELK）：

- **Elasticsearch**：存储、检索、聚合的核心引擎；
- **Logstash**：数据采集与清洗管道；
- **Kibana**：可视化、仪表盘与开发工具（Dev Tools）；
- **Beats**（Filebeat、Metricbeat、Packetbeat 等）：轻量级采集器。

随着生态扩展，ES 的用途已从"站内搜索"延伸到日志分析、指标监控、APM、安全分析（SIEM）等领域。需要注意的是，Elastic 公司在 2021 年调整了许可证（Elastic License 与 SSPL），AWS 等厂商因此维护了 OpenSearch 这一分支；两者 API 高度相似但并非完全一致，具体能力**以具体版本为准**。

### 1.1 什么时候该用它

适合：全文检索（多字段、分词、相关性打分、纠错、拼音/同义词）、海量日志与指标检索、多维聚合分析与看板、推荐/相似内容检索（`more_like_this` 或向量检索）。

不适合：强事务（转账、扣库存）、高频单条点查的强一致读、频繁的局部更新与大范围随机写入、复杂的多表 JOIN（ES 的 join 能力有限，嵌套与父子文档会带来明显性能代价）。

```mermaid
flowchart TD
    A[你的需求] --> B{需要全文检索<br/>分词/相关性/纠错?}
    B -->|是| C[适合 ES]
    B -->|否| D{需要多维聚合<br/>任意维度统计?}
    D -->|是| C
    D -->|否| E{强事务 / 强一致<br/>转账 扣库存?}
    E -->|是| F[用关系数据库]
    E -->|否| G{复杂多表 JOIN?}
    G -->|是| F
    G -->|否| H{海量日志检索<br/>任意条件过滤?}
    H -->|是| C
    H -->|否| I[普通 KV / 文档库即可]
```

图解说明：

- 判断起点不是"数据量大不大"，而是**查询形态**：全文检索与任意维度聚合是 ES 的强项。
- 只要涉及强事务或复杂 JOIN，答案一定是关系数据库——ES 的 join 能力（nested / parent-child）代价很高。
- 日志与指标检索是 ES 最成熟的落地场景，因为写入量大、查询条件多变、实时性要求是"近实时"而非强一致。
- 常见架构是「MySQL 做业务库 + ES 做检索副本」，通过同步机制把数据写两份。

### 1.2 Elastic Stack 各组件的位置

```text
数据源                     采集/清洗            存储与检索            可视化
─────────                ──────────          ──────────          ────────
应用日志 ──┐                                                    ┌─→ Kibana 仪表盘
服务器指标 ─┼─→ Filebeat/Metricbeat ─┐                          │
网络流量 ──┘   (Beats，轻量采集)     ├─→ Logstash ─→ Elasticsearch
数据库表 ────────────────────────────┘   (清洗/转换)   (存储/检索/聚合)
业务库 CDC ─────────────────────────────────────────────┘
```

图解说明：

- Beats 是轻量采集器（装在每台机器上），Logstash 是重量级的清洗转换管道，两者常配合使用。
- Elasticsearch 是唯一的存储与检索核心，Kibana 只是它的可视化前端。
- 这套组合的典型用途是日志分析：采集 → 清洗 → 入库 → 看板。
- 注意 ES 在这里既是"数据库"也是"查询引擎"，它不替代业务库。

## 二、核心概念与术语

### 2.1 数据模型

- **索引（Index）**：文档的集合，命名建议全小写、不能包含特殊字符（如 `order_log_2025.01.01`）。
- **文档（Document）**：一条 JSON 记录，是 ES 中最小的可检索单元。每个文档有唯一 `_id`，未指定时自动生成。
- **字段（Field）**：文档的键。字段类型由映射（Mapping）决定。
- **映射（Mapping）**：定义索引的字段、类型以及索引方式。分为动态映射（自动推断）与显式映射（推荐生产使用）。

ES 7.x 起废弃了"类型（Type）"，8.x 彻底移除，一个索引只对应一种文档结构。因此不要在索引名或字段名里残留类似 `index/type` 的老式写法（老代码里的 `/_doc` 路径片段只是历史兼容标识）。

```text
关系数据库          ES                  说明
──────────────────────────────────────────────────────────
Database     →     (无对应)            ES 没有"库"这一层
Table        →     Index 索引          一个索引一种文档结构
Row          →     Document 文档       一条 JSON
Column       →     Field 字段          类型由 mapping 决定
Schema       →     Mapping 映射        显式定义或动态推断
Primary Key  →     _id                 未指定时自动生成
分库分表      →     Shard 分片          索引的物理拆分
主从复制      →     Replica 副本        主分片的拷贝

注意：ES 7.x 起废弃 type，8.x 彻底移除 —— 一个索引只对应一种文档结构
```

图解说明：

- 类比只是帮助入门，**不要照搬 SQL 思维**：ES 没有 JOIN、没有跨索引事务、也没有真正的"库"。
- 分片对应"分表"、副本对应"主从"，但 ES 的分片是自动路由的，不需要应用层干预。
- type 的移除是 7.x→8.x 最大的破坏性变更，老代码里的 `/_doc` 只是历史兼容标识，不要在新项目里模仿。
- 字段类型由 mapping 决定，而 mapping 一旦定错很难改——这是"先定 mapping 再导数据"的原因。

### 2.2 分布式结构

- **分片（Shard）**：索引的物理拆分。主分片数在创建索引时确定且不可在线修改（可用 Reindex、Split、Shrink 重建调整）。
- **副本（Replica）**：主分片的拷贝，提供高可用与读扩展，副本数可随时调整。
- **节点（Node）**：一个 ES 进程。角色包括 master、data、ingest、coordinating 等，可通过 `node.roles` 配置。
- **集群（Cluster）**：同一 `cluster.name` 的节点集合，通过 Zen Discovery（7.x 之前）/ 内置协调机制（7.x 之后引入基于 Raft 的集群协调）完成选主与元数据同步。

分片与副本的关系可以这样理解：主分片负责写入与读取，副本分片与主分片数据一致（通过复制机制同步），主分片所在节点故障时集群会把对应副本提升为新的主分片。`_cluster/health` 返回的 `green / yellow / red` 正是据此判断：green 全部正常，yellow 副本未全部分配（单节点集群的常态），red 有主分片不可用。

```mermaid
flowchart TD
    subgraph 索引 order_log
        P0[主分片 0]
        P1[主分片 1]
        P2[主分片 2]
    end
    P0 --> R0[副本 0]
    P1 --> R1[副本 1]
    P2 --> R2[副本 2]
    N1[node-1] -.->|存放| P0
    N1 -.->|存放| R1
    N2[node-2] -.->|存放| P1
    N2 -.->|存放| R2
    N3[node-3] -.->|存放| P2
    N3 -.->|存放| R0
    Note[主分片与它的副本<br/>永远不在同一节点上]
```

图解说明：

- 一个索引被切成多个主分片，每个主分片又有一份或多份副本，副本散落在不同节点。
- 关键约束：**主分片与它的副本不能在同一节点**，否则该节点挂掉就同时丢了两份。
- 写只走主分片，读可以走主或副本——这是副本既做高可用又做读扩展的原因。
- 主分片数创建后不可在线改（只能 Reindex/Split/Shrink 重建），副本数可以随时调整。

### 2.3 关键术语速查

```text
index     -> 文档集合（类比"表"）
document  -> 一条 JSON（类比"行"）
field     -> JSON 的键（类比"列"）
mapping   -> 字段类型与索引方式定义
shard     -> 索引的物理分片
replica   -> 分片的副本
analyzer  -> 分词器（char_filter + tokenizer + token_filter）
DSL       -> 基于 JSON 的查询语言
```

## 三、从一次写入和一次查询看原理

### 3.1 写入流程（Refresh / Flush / Merge）

文档写入某个主分片时，大致经历：

1. 请求先到达任意节点（协调节点），由它根据路由规则（默认按 `_id` 哈希）转发到主分片所在节点；
2. 主分片把文档写入内存缓冲区，并追加到事务日志（Translog，保证故障后未落盘数据可恢复）；
3. 默认每 1 秒（`refresh_interval`）执行一次 refresh：把缓冲区内容生成新的 Lucene 段（Segment），写入操作系统缓存并打开，此时**文档才可被搜索到**——这就是"近实时（NRT）"的含义；
4. flush 时把段真正 fsync 到磁盘，并清空 translog；translog 达到一定大小也会触发 flush；
5. 后台 merge 线程把小的段合并成大的段，回收已删除文档占用的空间。

由此可见两个工程结论：

- 写入后立刻查询可能查不到（最多等一个 refresh 周期）；
- ES 的删除与更新本质上是"标记删除 + 重新写入"，被删除的文档在段合并前仍占空间，磁盘不会立即释放。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant CO as 协调节点
    participant P as 主分片节点
    participant R as 副本分片节点
    C->>CO: PUT /books/_doc/1 {json}
    Note over CO: 按 _id 哈希算路由
    CO->>P: 转发到主分片
    Note over P: 写内存 buffer<br/>追加 translog
    P->>R: 并行复制到副本
    R-->>P: 复制确认
    P-->>CO: 写入成功
    CO-->>C: 201 Created
    Note over P: 每 1s refresh<br/>buffer → 新 segment（进 page cache）
    Note over P: 此时文档才可被搜到
    Note over P: flush: segment fsync 落盘<br/>清空 translog
    Note over P: 后台 merge: 小段合并成大段<br/>回收已删文档空间
```

图解说明：

- 写入成功（201）与**可被搜索**是两件事：中间隔着一个 refresh 周期（默认 1 秒），这就是"近实时"的准确含义。
- translog 的作用是崩溃恢复：数据还在内存 buffer 里时若进程挂掉，靠 translog 重放回来。
- 删除与更新本质是"标记删除 + 重新写入"，所以磁盘空间要等段合并才释放——这解释了很多"删了数据空间没变小"的困惑。
- 批量导入时可以临时调大 `refresh_interval`、关掉副本，让写入吞吐显著提升。

### 3.2 查询流程（Scatter / Gather）

查询请求到达协调节点后：

1. 协调节点把请求广播到所有相关分片（主或副本均可参与读）；
2. 每个分片在本地 Lucene 段上执行查询，返回本地的匹配文档与打分；
3. 协调节点汇总（global ordinals / priority queue）做全局排序，取 `from + size` 范围内的结果；
4. 再回到相关分片取回完整文档的 `_source`（除非只取 `docvalue_fields` 或 `stored_fields`）。

因此 `from` 很大时，每个分片都要取 `from + size` 条再合并，深分页的代价是线性甚至超线性增长的。生产上应使用 `search_after` 游标或 Scroll/PIT 做深度翻页与全量导出。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant CO as 协调节点
    participant S1 as 分片 1
    participant S2 as 分片 2
    participant S3 as 分片 3
    C->>CO: POST /books/_search {query, from:0, size:10}
    Note over CO: Scatter 阶段：广播到所有相关分片
    CO->>S1: 查询 + size
    CO->>S2: 查询 + size
    CO->>S3: 查询 + size
    S1-->>CO: 本地命中 + 打分
    S2-->>CO: 本地命中 + 打分
    S3-->>CO: 本地命中 + 打分
    Note over CO: Gather 阶段：全局排序<br/>取 from+size 范围
    CO->>S1: 取回 _source
    CO->>S2: 取回 _source
    CO->>S3: 取回 _source
    CO-->>C: 最终 10 条结果
```

图解说明：

- Scatter/Gather 两阶段是理解 ES 查询性能的关键：每个分片都要独立执行查询并返回候选。
- 因为要全局排序，**每个分片都得先取 `from + size` 条**——深分页时这个数字会线性增长，代价极高。
- 第二阶段的"取回 `_source`"是又一次往返，除非你只用 `docvalue_fields` 或 `stored_fields`。
- 这就是必须用 `search_after` 或 Scroll/PIT 做深度翻页的原因，不能靠加大 `from`。

### 3.3 倒排索引：为什么检索这么快

```text
正向索引（数据库的做法）        倒排索引（ES/Lucene 的做法）
────────────────────────       ──────────────────────────────
文档1: "分布式 搜索 引擎"       词项 → 文档列表
文档2: "搜索 引擎 优化"         分布式 → [文档1]
文档3: "引擎 性能 优化"         搜索   → [文档1, 文档2]
                                引擎   → [文档1, 文档2, 文档3]
查"引擎"要扫所有文档           优化   → [文档2, 文档3]
O(N) 全表扫描                  查"引擎"直接定位到 [1,2,3]
                                O(1) 查表 + 按需求交

求交集（多词查询）:
  "搜索 AND 引擎" = [1,2] ∩ [1,2,3] = [1,2]
  跳表（skip list）做有序列表求交，效率很高

代价：写入时要先分词建索引 → 写入比普通数据库重
     短语/模糊/正则查询需要在倒排表上做位置与编辑距离计算
```

图解说明：

- 正向索引按文档存内容，查询某个词要扫全部文档；倒排索引按词存文档列表，查询是查表。
- 多词查询靠有序列表求交（配合跳表），这就是 ES 能快速做复杂布尔查询的底层原因。
- 代价也很明确：**写入必须先分词建索引**，所以 ES 写入比普通 KV 重、也不适合频繁局部更新。
- 理解倒排索引就能理解为什么 `text` 字段不能排序聚合（分词后没有单一值）、`keyword` 字段才能。

## 四、字段类型与分词

### 4.1 常用字段类型

| 类型 | 用途 | 备注 |
| --- | --- | --- |
| `text` | 全文检索 | 会被分词，不支持排序与聚合 |
| `keyword` | 精确匹配、排序、聚合 | 不分词，可用 `ignore_above` 限制长度 |
| `long` / `integer` / `double` / `float` | 数值 | 范围查询、排序、聚合 |
| `date` | 日期 | 支持多种格式与 `date_histogram` |
| `boolean` | 布尔 | |
| `nested` | 数组内对象 | 保持对象内部字段的关联关系 |
| `object` | 嵌套对象 | 会被扁平化，丢失字段间关系 |
| `ip` / `geo_point` / `geo_shape` | IP、地理位置 | 地理位置检索与聚合 |
| `dense_vector` | 向量检索 | 8.x 起逐步完善，支持 kNN |

常见建模技巧：字符串字段常同时声明 `text` 与 `keyword` 子字段；多值字段天然是数组，无需额外类型；需要"一个对象数组内字段组合匹配"时必须用 `nested`，否则扁平化后会出现跨对象误匹配。

```text
text vs keyword：同一个字符串的两种索引方式

  原值: "Elasticsearch 分布式搜索引擎"

  text（分词）
    → ["elasticsearch", "分", "布", "式", "搜", "索", "引", "擎"]
    ✓ 全文检索：搜 "搜索" 能命中
    ✘ 不能排序、不能聚合（没有单一值）

  keyword（不分词）
    → ["Elasticsearch 分布式搜索引擎"]
    ✓ 精确匹配、排序、聚合（group by）
    ✘ 搜 "搜索" 命不中

  常见做法：多字段声明
    "title": {
      "type": "text",
      "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } }
    }
    全文检索用 title，聚合/排序用 title.keyword
```

图解说明：

- `text` 与 `keyword` 不是"哪个更好"，而是**两种索引方式**，对应两种查询需求。
- `text` 分词后是一个词项数组，没有单一值，所以无法排序聚合——这是最常见的建模困惑。
- `ignore_above` 用来截断超长 keyword 值，防止把无意义的超长字符串建进索引。
- 多字段声明是标准解法：一个字段同时满足检索与聚合两种需求，代价是索引体积变大。

### 4.2 分词器

分词器由三部分组成：字符过滤器（Character Filter，如去除 HTML 标签）→ 分词器（Tokenizer，如 standard、whitespace、ngram）→ 词元过滤器（Token Filter，如 lowercase、stop、synonym、stemmer）。

查看分词结果可以用 `_analyze` 接口：

```bash
curl -X POST "localhost:9200/_analyze" -H "Content-Type: application/json" -d '{
  "analyzer": "standard",
  "text": "Elasticsearch 分布式搜索引擎"
}'
# 返回 tokens 数组；标准分词器会把英文按词切分、中文基本按单字切分
```

中文场景通常需要安装中文分词插件（如社区常用的 IK），安装后用 `ik_max_word`（细粒度，建索引时常用）与 `ik_smart`（粗粒度，查询时常用）两种模式，并可配置自定义词典。插件安装方式为 `bin/elasticsearch-plugin install <插件包路径或地址>`，插件版本必须与 ES 版本严格一致；不同版本支持的插件与参数**以具体版本为准**。

```mermaid
flowchart LR
    A["原文<br/>&lt;p&gt;Elasticsearch 分布式搜索引擎&lt;/p&gt;"] --> B["字符过滤器<br/>char_filter<br/>去 HTML 标签"]
    B --> C["分词器<br/>tokenizer<br/>standard / whitespace / ngram"]
    C --> D["词元过滤器<br/>token_filter<br/>lowercase / stop / synonym / stemmer"]
    D --> E["词项列表 tokens<br/>进入倒排索引"]
    B -.-> B1[清洗阶段]
    C -.-> C1[切分阶段]
    D -.-> D1[规整阶段]
```

图解说明：

- 分词是**三段流水线**：先清洗（char_filter），再切分（tokenizer），最后规整（token_filter），顺序不可颠倒。
- 同一段文本换分词器会得到完全不同的词项集合，所以**建索引和查询必须用兼容的分词器**，否则查不到。
- 中文用标准分词器基本等于按单字切分，召回差且噪声大，所以要装 IK 之类的中文分词插件。
- `ik_max_word` 与 `ik_smart` 的分工：前者细粒度用于建索引（提高召回），后者粗粒度用于查询（提高精度）。

## 五、查询 DSL 常见写法

ES 的查询分为两类：**查询上下文**（影响相关性打分 `_score`）与**过滤上下文**（只判断是否命中，不打分、可缓存、性能更好）。合理做法是"能过滤就过滤"。

```bash
# 组合查询：must（必须命中并打分）/ should（可选命中）/ must_not（必须不命中）/ filter（过滤不打分）
curl -X GET "localhost:9200/books/_search" -H "Content-Type: application/json" -d '{
  "query": {
    "bool": {
      "must":     [ { "match": { "title": "分布式系统" } } ],
      "should":   [ { "match_phrase": { "title": "分布式系统" } } ],
      "must_not": [ { "term": { "status": "deleted" } } ],
      "filter":   [ { "range": { "publish_date": { "gte": "2024-01-01" } } } ]
    }
  },
  "_source": ["title", "author", "publish_date"],
  "sort": [ "_score", { "publish_date": "desc" } ],
  "highlight": { "fields": { "title": { "pre_tags": ["<em>"], "post_tags": ["</em>"] } } }
}'
```

其他常用查询：

- `match`：分词后做 OR/AND 匹配；`match_phrase` 要求词序与位置相邻（可用 `slop` 放宽）；
- `term`：不分词精确匹配，用于 `keyword`/数值/布尔字段；
- `range`：范围查询，日期可用 `now-7d/d` 之类的时间表达式；
- `multi_match`：多字段检索，可指定 `best_fields` / `most_fields` / `cross_fields` 等策略与字段权重；
- `fuzzy`：模糊匹配（编辑距离），代价较高，需谨慎；
- `exists`：判断字段是否存在；
- `wildcard` / `regexp`：通配与正则，前缀通配尤其昂贵，能用 `keyword` 精确匹配就不要用通配；
- `more_like_this`：基于词项相似度找相似文档。

聚合示例（按月统计订单数并求金额合计）：

```bash
curl -X GET "localhost:9200/orders/_search" -H "Content-Type: application/json" -d '{
  "size": 0,
  "query": { "range": { "order_time": { "gte": "now-6M/M" } } },
  "aggs": {
    "per_month": {
      "date_histogram": { "field": "order_time", "calendar_interval": "month" },
      "aggs": {
        "total_amount": { "sum": { "field": "amount" } },
        "uv":           { "cardinality": { "field": "user_id.keyword" } }
      }
    }
  }
}'
# 说明：cardinality 是近似去重（HyperLogLog++），可用 precision_threshold 调整精度；需要精确值时应回源计算
```

```text
bool 查询四种子句的分工

  must      必须命中 + 参与打分    ← 真正的检索条件
  should    可选命中 + 参与打分    ← 加分项（match_phrase 提升精确匹配）
  must_not  必须不命中（过滤上下文）← 排除条件，不打分
  filter    必须命中（过滤上下文）  ← 排除/限制条件，不打分、可缓存、最快

  性能口诀：能放 filter 的就不要放 must
           时间范围、状态、租户 ID 这类"筛选"条件都应进 filter

  size: 0 → 只要聚合结果不要文档列表
```

图解说明：

- `must`/`should` 参与相关性打分，`must_not`/`filter` 不打分——后者结果可缓存、性能更好。
- 实战中时间范围、状态、租户 ID 这类条件都应放 `filter`，只有真正影响相关性的才放 `must`。
- `size: 0` 是聚合查询的常用写法：只要统计结果、不要文档正文，省掉第二阶段取 `_source` 的开销。
- `cardinality` 是近似去重（HyperLogLog++），需要精确 UV 时应回源计算，别拿它当准确计数。

## 六、Java 客户端接入

生产中不建议手写 HTTP，官方提供 Java API Client（8.x 起推荐）与老牌的 RestHighLevelClient（7.x 主流，8.x 中已标记废弃）；Spring 生态还有 Spring Data Elasticsearch。不同大版本的客户端 API 差异较大，**以具体版本为准**。

```java
// 伪代码示意：官方 Java API Client 的基本形态（8.x 风格）
RestClient restClient = RestClient.builder(new HttpHost("localhost", 9200)).build();
ElasticsearchTransport transport = new RestClientTransport(restClient, new JacksonJsonpMapper());
ElasticsearchClient client = new ElasticsearchClient(transport);

SearchResponse<Book> response = client.search(s -> s
        .index("books")
        .query(q -> q.match(m -> m.field("title").query("分布式系统")))
        .size(10),
    Book.class);

for (Hit<Book> hit : response.hits().hits()) {
    System.out.println(hit.id() + " score=" + hit.score() + " -> " + hit.source());
}
```

```text
客户端选型

  官方 Java API Client（8.x 推荐）
    ├─ 强类型 Lambda DSL，写起来接近原生 DSL
    ├─ 与 ES 版本配套升级
    └─ 新项目首选

  RestHighLevelClient（7.x 主流，8.x 已标记废弃）
    ├─ 老项目大量使用
    └─ 迁移到新客户端需要改代码

  Spring Data Elasticsearch
    ├─ Repository 风格，适合已有 Spring 体系
    └─ 版本与 Spring Boot / ES 都要对齐

  手写 HTTP + JSON
    └─ 灵活但要自己处理序列化、重试、错误码，生产不建议
```

图解说明：

- 客户端选择的核心约束是**版本对齐**：官方客户端与 ES 服务端版本配套，跨大版本混用容易出兼容问题。
- 8.x 推荐新的 Java API Client，老的 RestHighLevelClient 已被标记废弃，新项目不要选。
- Spring Data Elasticsearch 上手快，但要同时对齐 Spring Boot 与 ES 两套版本。
- 手写 HTTP 灵活但在重试、超时、序列化上要自己兜底，生产环境不建议。

## 七、常见问题与注意事项

1. **深度分页**：默认 `index.max_result_window` 为 10000，`from` 超过会被拒；用 `search_after` + 唯一排序值做游标翻页。
2. **mapping 不可随意改**：已有字段的类型无法直接修改，只能新增字段或重建索引后 Reindex。生产务必先定 mapping。
3. **动态映射误判**：日期字符串、纯数字字符串可能被推断成 `date`/`long`，后续写入格式不符会报 `mapper_parsing_exception`。
4. **分片规划**：分片过小导致元数据与调度开销，过大导致恢复慢；单节点分片总数也要控制。经验值是几十 GB 一个分片，实际以压测为准。
5. **写入吞吐**：使用 `_bulk` 批量提交，单批保持在数 MB 量级；大量导入时可临时关闭副本、调大 `refresh_interval`，导入完成后恢复。
6. **内存**：堆内存一般不超过物理内存一半，且不宜过大（建议几十 GB 以内），其余留给 page cache；内存压力大会导致 GC 停顿与节点被踢出集群。
7. **脑裂与选主**：集群必须为奇数个可选举主节点（如 3 个），并配置合适的 `cluster.initial_master_nodes`（首次启动）与 `discovery.seed_hosts`；多网卡环境要正确配置 `network.host` / `network.publish_host`。
8. **磁盘水位**：磁盘使用率超过高水位（默认约 85%）会自动把索引置为只读，需要及时扩容或清理，否则写入全部失败。
9. **安全**：7.x 及以前默认无认证，8.x 起默认开启安全（账号 + TLS）。任何暴露到公网的 ES 集群都必须开启认证与网络隔离。
10. **版本升级**：7.x 到 8.x 有 breaking change（type 移除、默认安全、DSL 细节），升级前务必查阅对应版本的迁移说明。

```text
"为什么查不到"的排查顺序

  ① 写入后立刻查 → 还没 refresh（默认 1 秒），等一等或用 refresh 参数
  ② 字段类型不对   → 查的是 text 字段却用了 term（分词后匹配不上）
  ③ 分词器不一致   → 索引用 ik_max_word，查询用 standard
  ④ 动态映射误判   → 字符串被推断成 date/long，值格式不符
  ⑤ 深分页被拒     → from 超过 max_result_window（默认 10000）
  ⑥ 别名/索引名写错 → 用 _cat/indices 确认实际索引名
```

图解说明：

- 「查不到」最常见的原因不是数据没写进去，而是**refresh 还没发生**——近实时的代价。
- 字段类型与查询方式的错配排第二：用 `term` 查 `text` 字段几乎必然查不到。
- 分词器不一致是隐蔽型问题：索引和查询用了不同分词器，词项对不上。
- 按这个顺序排查能覆盖绝大多数场景，比直接怀疑数据丢失高效得多。

## 八、小结

ElasticSearch 的核心可以归结为四点：**文档模型**（JSON 文档 + Mapping）、**倒排索引**（分词与相关性打分带来快检索）、**分布式架构**（分片与副本带来水平扩展与高可用）、**近实时**（refresh 决定可见性，translog 保证不丢数据）。

理解了这四点，就能解释绝大多数"为什么查不到""为什么慢""为什么状态是 yellow"的问题。工程上则要把握几条铁律：先定 mapping 再导数据、分片与副本按数据量规划、查询优先用 filter、深度翻页用 search_after、ES 只做检索与分析而不要当成强一致的业务库。剩下的调优工作，永远以自己业务的数据规模与查询模式做压测为准，而不是照搬他人的参数。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-introduction-2.md)
- [elasticsearch-安装](elasticsearch-install.md)
- [mongodb-介绍](mongodb-introduction.md)
- [mongodb-安装](mongodb-install.md)
- [rabbitmq-介绍](rabbitmq-introduction.md)
