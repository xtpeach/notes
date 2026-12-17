---
title: 分布式搜索引擎
notebook: 专业路线
section: 架构师技术栈 / 分布式架构
source: OneNote 本地全文索引导出
---

# 分布式搜索引擎

> **一句话**：搜索引擎的核心是**倒排索引**（把「文档 → 词」翻转成「词 → 文档」）加**分片副本**（把索引拆散并复制）；写入靠「先写内存 buffer + translog，定期 refresh 成 segment」换吞吐，查询靠「scatter-gather 广播 + 归并」换覆盖。

## 为什么需要搜索引擎

```text
数据库的 LIKE '%关键词%' 为什么不行：
  1. 全表扫描，无法用索引
  2. 无法做相关性排序（哪个结果更匹配）
  3. 无法做分词（"分布式系统" 匹配不到 "分布式 的 系统"）
  4. 无法处理多字段加权、模糊匹配、同义词
  5. 无法高效做聚合统计（Facets）

搜索引擎能做的：
  ✓ 全文检索（分词 + 倒排索引）
  ✓ 相关性打分（TF-IDF / BM25）
  ✓ 多字段组合查询 + 权重
  ✓ 聚合统计（按类目、价格区间分组）
  ✓ 模糊匹配、前缀匹配、同义词
  ✓ 高亮显示匹配片段
  ✓ 分布式水平扩展

搜索引擎不能做的：
  ✗ 强一致（写入后立即读到）—— 默认是近实时
  ✗ 事务（无 ACID）
  ✗ 精确的唯一约束
  ✗ 高频更新（每次更新 = 删 + 增）
  ⇒ 所以架构上通常是「数据库做主存储 + 搜索引擎做检索副本」
```

图解说明：

- 搜索引擎的定位是**检索副本**，不是主存储：数据源仍然是数据库，通过 CDC 或双写同步到 ES。
- **近实时（NRT）**是 ES 最重要的特性：写入后默认约 1 秒才可被搜到（refresh 间隔），这决定了它不能用于「写后立即读」的场景。
- ES 的每次更新本质是「标记删除旧文档 + 新增文档」，高频更新会产生大量待删除文档，需要定期 segment merge 回收。
- 所以「数据库 + ES」的组合是标配：ES 挂了不影响下单，查不到就回退数据库查。

## 倒排索引

### 正排 vs 倒排

```text
正排索引（文档 → 词）：数据库的普通索引
  doc1 → [分布式, 系统, 设计]
  doc2 → [分布式, 存储, 引擎]
  doc3 → [搜索, 引擎, 优化]
  查 "分布式" → 要扫描所有文档的词列表 ✗

倒排索引（词 → 文档）
  分布式  → [doc1, doc2]
  系统    → [doc1]
  设计    → [doc1]
  存储    → [doc2]
  引擎    → [doc2, doc3]
  搜索    → [doc3]
  优化    → [doc3]
  查 "分布式" → 直接定位 [doc1, doc2] ✓ O(1) 定位

倒排索引的三个组成部分：
  1. 词典（Term Dictionary）
     所有唯一词项的有序列表（通常用 FST/前缀树压缩存储）
     用二分或 FST 查找某个词是否存在
  2. 倒排表（Posting List）
     每个词项对应的文档 ID 列表（有序、压缩存储）
     实际会存：文档 ID、词频 TF、位置信息（用于短语查询/高亮）
  3. 字段信息
     字段名、长度、偏移量（用于高亮和短语匹配）
```

图解说明：

- 倒排的核心是**把查询变成「查词典 + 取倒排表 + 求交集/并集」**，不需要扫描全部文档。
- 词典用 **FST（有限状态转换器）**存储，优点是压缩率高且支持前缀查找，这对前缀匹配和自动补全很关键。
- 倒排表里的**位置信息**是短语查询（"分布式 系统" 连续出现）和高亮的基础，但会显著增大索引体积。
- 多词查询时，取几个倒排表求交集——有序列表求交集可以高效完成（跳表/归并）。

### 分词（Analyzer）

```text
分词器 = 字符过滤器 + 分词器 + 词项过滤器

  输入： "Elasticsearch 分布式搜索引擎 v8.0"
    ↓ 字符过滤（去掉 HTML 标签等）
  "Elasticsearch 分布式搜索引擎 v8.0"
    ↓ 分词（按规则切分）
  ["elasticsearch", "分布式", "搜索", "引擎", "v8.0"]
    ↓ 词项过滤（小写、去停用词、同义词）
  ["elasticsearch", "分布式", "搜索", "引擎", "v8.0"]

中文分词的难点：
  1. 中文没有空格，需要词典或统计模型切分
     "南京市长江大桥" → ["南京", "市长", "江大桥"] ✗
                       → ["南京市", "长江", "大桥"] ✓
  2. 新词、专有名词不断出现，词典维护成本高
  3. 常用方案：IK 分词器（词典 + 歧义处理）、结巴、基于 BiLSTM/CRF 的模型
  4. 英文也有问题：大小写、复数、时态、连字符

常见配置：
  standard   默认，英文按空格/标点切分，中文按单字切分（基本不可用）
  ik_max_word  最大化切分（"中华人民共和国" → 中华/华人/人民/共和国/中华人民共和国）
  ik_smart     智能切分（→ 中华人民共和国）
  建议：索引时用 ik_max_word（覆盖全），查询时用 ik_smart（更精确）
```

图解说明：

- 分词器是**索引质量和召回率的决定因素**：切错了词，用户就搜不到想要的内容。
- 中文分词的经典歧义例子是「南京市长江大桥」，这说明纯词典方案不够，需要统计或模型辅助。
- **索引时用细粒度（ik_max_word）、查询时用粗粒度（ik_smart）**是常见优化：索引切得全能提高召回，查询切得准能提高精度。
- 新词（网络用语、产品名）要能动态更新词典，否则永远搜不到。

### 相关性打分

```text
TF-IDF 思想：
  TF（词频）      词在文档中出现越多，文档越相关
  IDF（逆文档频率）词在越少文档中出现，区分度越高
  score = TF × IDF

  "的" 出现在所有文档 → IDF 很低 → 几乎不影响打分
  "倒排索引" 只出现在少数文档 → IDF 高 → 命中就高度相关

BM25（ES 默认算法，TF-IDF 的改进）：
  score = IDF × (f × (k1 + 1)) / (f + k1 × (1 - b + b × dl / avgdl))
    f     词频
    dl    文档长度
    avgdl 平均文档长度
    k1    词频饱和参数（防止长文档靠刷词频得分）
    b     文档长度归一化参数

  BM25 的两个改进：
    1. 词频饱和：出现 10 次和 100 次的差距不会线性放大
    2. 长度归一化：短文档命中比长文档命中更有价值

多字段加权：
  title^3  content^1  tags^2
  ⇒ 标题命中比正文命中权重高 3 倍

自定义打分（function_score）：
  把业务因素（销量、好评率、上架时间）乘进相关性分
  例：score = BM25 × log(1 + 销量)
```

图解说明：

- **IDF 是相关性排序的精髓**：它让「罕见词」比「常见词」更有区分度，这也是为什么停用词要过滤掉。
- BM25 相比 TF-IDF 的关键改进是**词频饱和**：某个词出现 100 次不会比出现 10 次强 10 倍，这防止了长文档作弊。
- 文档长度归一化（参数 b）让短文档的命中更有价值，因为短文档里出现该词说明主题更集中。
- **业务排序往往比算法排序更重要**：新商品、销量高的商品应该排前面，所以要用 function_score 把业务因子混入。

## 分片与副本

```mermaid
flowchart LR
    A[索引 index<br/>逻辑概念] --> B[主分片 P0]
    A --> C[主分片 P1]
    A --> D[主分片 P2]
    B --> B1[副本 R0]
    C --> C1[副本 R1]
    D --> D1[副本 R2]
    B1 -.->|可读| E[查询负载分摊]
    C1 -.->|可读| E
    D1 -.->|可读| E
    F[写请求] --> B
    F --> C
    F --> D
    style B fill:#e8f0ff
    style C fill:#e8f0ff
    style D fill:#e8f0ff
```

```text
分片（Shard）与副本（Replica）

  主分片数：决定数据能拆多散，索引创建后【不可修改】
    分片太少 → 单分片数据太大，查询变慢、无法横向扩展
    分片太多 → 每个分片都很小，元数据和调度开销大
    经验：单分片数据量保持在几 GB 到几十 GB 之间

  副本数：可以随时动态调整
    ✓ 提高可用性（主分片挂了，副本提升为主）
    ✓ 分担读流量（查询可以打到副本）
    ✗ 占用存储、降低写入性能（要写多份）

  路由规则：
    shard_id = hash(_routing 或 _id) % 主分片数
    ⇒ 指定 routing 可以让相关数据落在同一分片（提高查询效率）

  副本分布原则：
    主分片和它的副本【必须在不同节点】
    ⇒ 节点数至少 = 副本数 + 1
    ⇒ 否则集群会保持 yellow 状态（副本无法分配）
```

图解说明：

- **主分片数创建后不可修改**是 ES 最重要的限制之一：因为路由依赖分片数，改了就要重建索引。
- 副本数可以随时调整，这是应对读压力的常规手段。
- 副本必须和主分片在不同节点，所以**节点数必须大于副本数**，否则集群是 yellow（副本未分配）状态。
- `_routing` 是优化手段：把同一用户/租户的数据路由到同一分片，查询时只查一个分片。
- 副本虽然提高可用性，但**不是强一致**：写入默认异步复制，主分片返回成功时副本可能还没写。

## 写入流程

### 写入路径

```mermaid
sequenceDiagram
    participant C as 客户端
    participant CN as 协调节点
    participant P as 主分片
    participant R as 副本分片
    C->>CN: 写入文档
    CN->>CN: 计算路由：hash(_id) % 分片数
    CN->>P: 转发到主分片
    P->>P: 写入 memory buffer
    P->>P: 追加 translog（预写日志）
    P->>R: 并行复制到副本
    R->>R: 同样写 buffer + translog
    R-->>P: ack
    P-->>CN: 成功
    CN-->>C: 返回（此时文档【不可搜索】）
    Note over P,R: 后台 refresh（默认 1s）<br/>buffer → 新 segment（可搜索）
    Note over P,R: 后台 flush（默认 30min / translog 满）<br/>segment 落盘 + 清空 translog
```

```text
写入的三个阶段

1. 内存 buffer + translog
   文档先写内存 buffer（快），同时写 translog（保证不丢）
   此时文档不可被搜索
   ⇒ 这就是为什么 ES 是「近实时」

2. refresh（默认 1 秒）
   把 buffer 生成一个新的 segment（Lucene 的倒排索引）
   段在文件系统缓存中（page cache），【还没 fsync 到磁盘】
   此时文档可被搜索
   ⇒ 1 秒的可见性延迟来自这里

3. flush（默认 30 分钟或 translog 达到阈值）
   把 segment fsync 到磁盘
   清空 translog
   生成 commit point

关键点：
  ✓ 写入只碰内存和顺序写 translog，所以写入吞吐高
  ✓ 断电时靠 translog 重放恢复（flush 之间的数据）
  ✓ refresh 产生大量小 segment，segment merge 在后台合并成大 segment
  ✗ 每次 refresh 都生成新 segment → 读的时候要查所有 segment → 需要 merge 控制数量
  ✗ 更新 = 删除旧文档（写 .del 文件）+ 新增文档 → 旧数据占空间直到 merge
```

图解说明：

- **写入为什么不慢**：只写内存 buffer 和顺序追加的 translog，没有随机 IO。
- **为什么是近实时**：文档要等 refresh 才生成可搜索的 segment，默认 1 秒。
- **refresh 的 segment 不落盘**，在 page cache 里，所以快但断电会丢；靠 translog 保证持久化。
- **flush 才是真正落盘**：它 fsync segment 并清空 translog，所以 translog 的大小决定了故障恢复时间。
- **segment merge** 是后台持续的工作：refresh 产生的小 segment 会被合并成大的，同时真正删除被标记删除的文档。

### 段（Segment）的生命周期

```mermaid
flowchart LR
    A[内存 buffer] -->|refresh 1s| B[新 segment<br/>小 不可变]
    B -->|merge| C[大 segment]
    C -->|merge| D[更大 segment]
    D -->|超过上限| E[被删除]
    F[删除/更新文档] --> G[写入 .del 标记]
    G -->|merge 时真正回收| C
    style B fill:#fff0e0
    style E fill:#ffe0e0
```

图解说明：

- Segment 是**不可变的**（immutable）：一旦生成就不能修改，所以更新和删除都是「写标记」而不是改数据。
- 删除文档 = 在 `.del` 文件里标记；查询时会跳过被标记的文档，但空间要等 merge 才真正回收。
- 小 segment 数量太多会拖慢查询（每个 segment 都要查一遍），所以 merge 是查询性能的关键。
- merge 会消耗 CPU 和 IO，所以要监控 merge 线程；写入高峰时 merge 跟不上会导致段数量暴增。

## 查询流程

### Scatter-Gather

```mermaid
sequenceDiagram
    participant C as 客户端
    participant CN as 协调节点
    participant S1 as 分片1
    participant S2 as 分片2
    participant S3 as 分片3
    C->>CN: 查询（size=10, from=0）
    CN->>S1: 广播查询
    CN->>S2: 广播查询
    CN->>S3: 广播查询
    S1->>S1: 局部查询 + 打分
    S2->>S2: 局部查询 + 打分
    S3->>S3: 局部查询 + 打分
    S1-->>CN: 局部 top10 (含 _score + docId)
    S2-->>CN: 局部 top10
    S3-->>CN: 局部 top10
    CN->>CN: 全局归并排序 → 得到全局 top10 的 docId
    CN->>S1: 按 docId 取文档详情（fetch 阶段）
    CN->>S2: 取文档
    CN->>S3: 取文档
    S1-->>CN: 文档内容
    S2-->>CN: 文档内容
    S3-->>CN: 文档内容
    CN-->>C: 返回最终结果
```

图解说明：

- 查询分两阶段：**query 阶段**（各分片返回 docId + score）和 **fetch 阶段**（按 docId 取完整文档）。
- 每个分片返回**局部 top N**，协调节点归并成全局 top N —— 这要求分片返回足够多的候选。
- **深度分页问题**：`from=100000, size=10` 意味着每个分片都要返回 100010 条，协调节点要归并 30 万条 → 内存爆炸。
- 深度分页的解法是 `search_after`（游标）或 scroll（批量导出），本质都是「记住上一页的最后位置」而不是「跳过前 N 条」。
- query 阶段只传 docId 和 score（体积小），fetch 阶段才传完整文档，这是 ES 的重要优化。

### 深度分页的解法

```text
问题：from=100000, size=10
  每个分片返回 100010 条 → 3 个分片 = 300030 条 → 协调节点内存爆炸

解法一：限制深度（最实用）
  index.max_result_window 默认 10000
  产品上引导用户用筛选条件而不是翻页

解法二：search_after（推荐）
  第一页：sort: [{create_time: desc}, {_id: asc}], size: 10
  下一页：search_after: ["2024-01-01", "doc123"], size: 10
  ✓ 每次只取 10 条，内存恒定
  ✓ 必须是稳定排序（要加 _id 做 tiebreaker）
  ✗ 只能顺序翻页，不能跳页

解法三：scroll（适合全量导出）
  生成快照游标，遍历全部数据
  ✓ 适合数据迁移、批量处理
  ✗ 持有上下文消耗资源，不能用于实时查询
  ✗ 快照是时间点的，新写入的数据看不到
```

图解说明：

- `search_after` 是深度分页的正确解法：它把「跳过 N 条」变成「从某个位置继续」，成本恒定。
- 排序必须**稳定**：相同 create_time 的文档要有 tiebreaker（通常是 `_id`），否则会出现重复或漏行。
- scroll 是为批量导出设计的，不是给用户翻页用的：它持有搜索上下文，消耗资源。
- `max_result_window` 是保护协调节点的硬限制，不要随意调大。

## 聚合分析

```text
聚合（Aggregation）的两大类

1. 桶聚合（Bucket）—— 分组
  terms        按字段值分组（Top N）
  range        按数值区间分组
  date_histogram  按时间间隔分组
  histogram    按固定间隔分组
  nested       嵌套对象分组

2. 指标聚合（Metric）—— 计算
  avg / sum / min / max / cardinality（去重计数）
  percentiles  分位数
  stats        一次性返回多个统计值

示例：统计每个类目的商品数和平均价格
  {
    "aggs": {
      "by_category": {
        "terms": { "field": "category", "size": 10 },
        "aggs": { "avg_price": { "avg": { "field": "price" } } }
      }
    }
  }

聚合的性能特点：
  ✓ 桶聚合可以下推到各分片并行执行（每个分片返回局部结果，协调节点归并）
  ✗ terms 聚合有近似误差：各分片返回局部 Top N，归并时可能漏掉小分片里的大桶
     ⇒ size 要设得足够大，或用 composite aggregation 分页
  ✗ cardinality（去重计数）默认是近似算法（HyperLogLog），精度可调
  ✗ 高基数聚合会消耗大量内存（fielddata），要监控
```

图解说明：

- ES 聚合是**分析场景**的杀手锏：数据库里要写复杂 GROUP BY 的统计，ES 一次请求就能出。
- **terms 聚合的近似性是常见的坑**：每个分片只返回自己的 Top N，协调节点归并后会漏掉那些「在单个分片里排不上号、但全局排名靠前」的桶。
- `composite aggregation` 是解决 terms 近似和内存问题的方案：它支持分页遍历所有桶。
- `cardinality` 的 HyperLogLog 是近似算法，需要精确去重时要调高 `precision_threshold`（消耗更多内存）。
- 高基数聚合依赖 `fielddata`（堆内存），容易引发 OOM，监控指标里要看 fielddata 使用量。

## 集群架构与运维

### 节点角色

```text
ES 的节点角色（可以组合）

  master-eligible   参与选主，管理集群状态（cluster state）
  data              存储分片，执行读写
  coordinating      接收请求、分发、归并（所有节点默认都是）
  ingest            预处理管道（在写入前加工文档）
  ml                机器学习任务

  常见部署：
    小集群：3 个节点，每节点 master-eligible + data + coordinating
    大集群：
      3 个专用 master（只管集群状态，不存数据）
      N 个 data 节点（按存储和计算需求扩容）
      若干 coordinating 节点（承载查询归并压力）
      ingest 节点（预处理）

  为什么 master 要专用：
    master 负责维护 cluster state（集群元数据），压力大时会影响整个集群稳定性
    data 节点的重 IO 会拖慢 master 的选主和状态更新
```

图解说明：

- **coordinating 角色所有节点默认都有**：任何节点收到请求都可以做分发和归并。
- 大集群要把 master 节点专用化：master 负责集群元数据，它卡住会影响整个集群。
- data 节点按存储容量和计算能力扩容，是水平扩展的主要方向。
- coordinating 节点承载归并压力，深度分页和大聚合场景下需要单独扩容。

### 常见问题

```text
集群状态：
  green   所有主分片和副本都正常分配
  yellow  主分片正常，但有副本未分配（单节点集群必然是 yellow）
  red    有主分片未分配 → 数据不完整

常见故障与处理：
  1. 磁盘水位超限 → 分片迁移失败、索引自动变成只读
     处理：扩容、加磁盘、清理旧索引；提前设置 watermark 告警
  2. 分片无法分配
     原因：节点数 < 副本数 + 1、磁盘空间不足、分配过滤规则冲突
     处理：看 cluster allocation explain API
  3. 写入变慢
     原因：merge 压力、refresh 太频繁、translog 刷盘、bulk 太大/太小
     优化：批量 bulk（几千条一批）、调大 refresh_interval（导入时设为 -1）
  4. 查询变慢
     原因：segment 太多、深分页、高基数聚合、字段类型不当（text 上做聚合）
     优化：merge、search_after、keyword 子字段
  5. OOM
     原因：fielddata、聚合、深度分页、bulk 请求过大
     处理：限制 fielddata 缓存、拆小请求、禁用深分页
```

图解说明：

- **yellow 不一定是故障**：单节点集群无法分配副本，必然是 yellow，这是正常的。
- **磁盘水位**是最常见的生产问题：ES 有低/高/洪水三级水位，超过洪水水位索引会变只读。
- **bulk 大小**要调优：太小则请求数多（网络开销大），太大则单次请求耗时长且容易 OOM，通常几千条或几十 MB 一批。
- **导入数据时调大 refresh_interval**（甚至设为 -1 关闭自动 refresh）能显著提升导入速度，导入完再调回来。
- 字段类型很重要：`text` 用于全文检索（分词），`keyword` 用于精确匹配和聚合，**在 text 上做聚合会报错或需要 fielddata（耗内存）**。

### 与数据库同步

```text
方式一：应用双写
  写数据库成功后同步写 ES
  ✗ 两个写操作不在一个事务里 → 可能一个成功一个失败
  ✗ 写失败时容易漏处理
  ✓ 实现简单、延迟低

方式二：CDC 订阅 binlog（推荐）
  数据库 binlog → Canal/Debezium → Kafka → 写入 ES
  ✓ 与业务代码解耦，不会漏写
  ✓ 天然顺序、可重放、失败可重试
  ✓ 业务库无感知
  ✗ 链路变长，有延迟；需要额外组件

方式三：定时全量/增量同步
  定时任务按更新时间扫数据库 → 写入 ES
  ✓ 最简单
  ✗ 延迟大（分钟级），扫描压力

一致性保障：
  ✓ 写入 ES 天然幂等（用文档 ID 覆盖），重试安全
  ✓ 需要处理「顺序」：同一文档的更新顺序不能乱（用 binlog offset 或版本号）
  ✓ 需要定时对账：全量比对数据库与 ES，修复差异
```

图解说明：

- **CDC（binlog 订阅）是最佳实践**：它把同步从业务代码里剥离出去，不会因为业务异常而漏写。
- ES 写入天然幂等（按文档 ID 覆盖），这让重试和重复消费变得安全。
- **顺序很重要**：同一文档的多次更新如果乱序到达 ES，最终会变成旧值覆盖新值，需要用 binlog 位点或版本号做顺序保证。
- 无论哪种方式都要有**定时对账**兜底：同步链路的漏写是必然会发生的。
- 延迟要监控：数据库有数据但 ES 查不到是常见问题，需要「同步延迟」指标。

## 常见误区

- **「ES 可以当数据库用」**：ES 没有事务、没有强一致、不适合高频更新，只能做检索副本。
- **「写入后立即能查到」**：默认有 refresh 延迟（约 1 秒），写后立即读要显式 refresh 或用 get API。
- **「分片数随时可以改」**：主分片数创建后不可修改，改了必须重建索引（reindex）。
- **「副本越多越好」**：副本占存储且降低写入性能，够用即可。
- **「from + size 可以随便用」**：深度分页会打爆协调节点内存，必须用 search_after。
- **「terms 聚合结果是精确的」**：分片归并导致近似误差，高精度场景要用 composite 或加大 size。

## 相关笔记

- [分布式协调服务](distributed-coordination-service.md)
- [分布式实战](distributed-practice.md)
- [分布式导论](distributed-introduction.md)
- [分布式并发编程](distributed-concurrent-programming.md)
- [分布式日志监控](distributed-log-monitoring.md)
- [数据库分库分表](database-sharding.md)
- [分布式缓存技术](distributed-cache-technology.md)
- [分布式消息中间件](distributed-message-middleware.md)
