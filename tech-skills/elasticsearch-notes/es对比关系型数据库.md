---
title: ES对比关系型数据库
notebook: 专业技能
section: Elasticsearch
source: OneNote 本地全文索引导出
---

# ES对比关系型数据库

ES对比关系型数据库

## 一、为什么要做这个对比

学 Elasticsearch（下称 ES）时最有效的办法，是把它和已经熟悉的关系型数据库（MySQL、Oracle、PostgreSQL，下称 RDBMS）做概念映射：哪些概念能一一对应，哪些是名字像但本质不同，哪些是 ES 独有的。但这个类比也有很大风险——**过度类比会让人用 SQL 的思维去设计 ES 的数据模型**，最终写出性能很差的方案。所以本篇既讲对应关系，也讲「对不上的地方」。

一句话概括两者的定位差异：

- RDBMS 的核心能力是**精确的事务型存储**：ACID 事务、关系约束、连接查询、强一致。
- ES 的核心能力是**全文检索与海量数据分析**：倒排索引、相关性打分、近实时（Near Real Time）、分布式水平扩展。

ES 不是数据库的替代品，常见的组合是「MySQL 存权威数据（Source of Truth） + ES 做检索层」，由业务侧或 CDC 组件（Canal、Debezium 等）把数据同步到 ES。

## 二、概念对应表

| RDBMS | Elasticsearch | 说明 |
| --- | --- | --- |
| 数据库（Database） | 索引（Index） | ES 的 index 是「一类文档的集合」，更接近一张表而不是一个库 |
| 表（Table） | 索引（Index）／类型（Type） | ES 早期有 type 概念（相当于表），7.x 起废弃，8.x 已移除；一般一个索引就是一张表 |
| 行（Row） | 文档（Document） | ES 文档是 JSON 对象，结构灵活、字段可增可减 |
| 列（Column） | 字段（Field） | 字段类型由 mapping 定义，决定如何建索引与如何检索 |
| 表结构（Schema） | 映射（Mapping） | ES 的 mapping 可以自动生成（dynamic mapping），也可显式定义 |
| 主键（Primary Key） | `_id` | 文档唯一标识；写入时可不指定，由 ES 自动生成 |
| 行数据本体 | `_source` | 原始 JSON，查询时默认一并返回 |
| 索引（Index，B+ 树） | 倒排索引（Inverted Index） | 同名但结构与用途差别极大，见第三节 |
| 分库分表 | 分片（Shard） | ES 原生支持分片，天然水平扩展 |
| 副本（Replication） | 副本分片（Replica） | 副本提供高可用与读扩展 |
| SQL | Query DSL | ES 用 JSON 描述查询，另有 SQL 兼容接口但能力有限 |
| `JOIN` | 无（需在应用层展开，或用 nested/parent-child） | ES 刻意不做关联，这是性能与分布式设计上的取舍 |
| 事务（Transaction） | 无跨文档事务 | ES 只有单文档级别的原子性 |
| 存储过程／触发器 | Ingest Pipeline／Watcher | 数据入库前加工、告警等 |
| 视图（View） | 索引别名（Alias） | 常用于零停机重建索引、平滑切换 |

需要特别强调两处「名不副实」：

1. **ES 的 index ≠ 数据库的 index。** 关系库里的索引是「加速查询的辅助结构」，而 ES 的 index 是「数据本身所在的容器」。
2. **ES 的「索引」这个词一词两用**：既是数据容器，也指「建立倒排索引」这个动作（indexing）。读文档时要注意语境。

## 三、存储结构的根本差异：倒排索引 vs B+ 树

### 3.1 关系库：正排 + B+ 树

MySQL InnoDB 的表数据本身按主键聚簇成 B+ 树（聚簇索引），二级索引叶子节点存主键值。查询 `WHERE name = '张三'` 时，如果 `name` 上有索引，就走 B+ 树定位到主键，再回表取整行。它的特点：

- 适合**精确匹配、范围查询、排序**；
- 对「包含某个词」这类全文检索只能退化成 `LIKE '%关键词%'`，无法用索引，只能全表扫描；
- 代价随数据量线性增长（除非有索引可用）。

### 3.2 ES：倒排索引

ES（底层 Lucene）把文档拆成词项（term），建立「词项 → 文档 ID 列表」的映射：

```text
词项            文档 ID 列表（Posting List）
-------------------------------------
elastic   ->  [1, 4, 7]
search    ->  [1, 2, 7]
安装      ->  [3, 4]
```

查询「包含 elastic 且包含 search 的文档」时，直接取两个列表求交集，再按相关性打分排序。它的特点：

- 全文检索与多条件组合的代价取决于命中的文档数，而与总数据量关系不大；
- 支持分词（中文需 IK、HanLP 等分词器）、同义词、模糊匹配、高亮；
- 天然支持「相关性打分」（TF-IDF／BM25），能回答「哪条结果更相关」，而 SQL 只能回答「是或不是」；
- 代价是**写入更重**：每条文档都要分词、建索引、刷盘，写入吞吐明显低于关系库。

一句话：关系库是「按行存、按行查」，ES 是「按词存、按词找人」。

## 四、查询语言：SQL vs Query DSL

### 4.1 SQL 写法（关系库）

```sql
SELECT id, title, author
FROM article
WHERE status = 1
  AND create_time >= '2024-01-01'
  AND title LIKE '%elasticsearch%'
ORDER BY create_time DESC
LIMIT 10;
```

### 4.2 同一语义在 ES 中的 Query DSL

```bash
curl -X POST "http://localhost:9200/article/_search?pretty" \
  -H "Content-Type: application/json" \
  -d '
{
  "from": 0,
  "size": 10,
  "query": {
    "bool": {                      // 布尔组合查询
      "filter": [                  // filter 不参与打分、可缓存，性能好
        { "term": { "status": 1 } },
        { "range": { "createTime": { "gte": "2024-01-01" } } }
      ],
      "must": [                    // must 参与相关性打分
        { "match": { "title": "elasticsearch" } }
      ]
    }
  },
  "sort": [ { "createTime": { "order": "desc" } } ],
  "_source": ["id", "title", "author"]   // 只返回需要的字段，减少网络传输
}'
```

关键差异：

- `must`（参与打分） vs `filter`（不打分、可走缓存）——这是 ES 性能优化的第一课：精确条件一律放 `filter`。
- `term` 是精确匹配（不分词），`match` 会先分词再匹配；这是最常见的用错场景。
- 分页用 `from`/`size`，深分页（`from` 很大）代价极高，深翻页要用 `search_after` 或 `scroll`（scroll 适合离线导出，不适合实时翻页）。
- 聚合（aggregation）能力远强于 SQL 的 `GROUP BY`，支持分桶、嵌套、管道聚合、百分位、基数估算（`cardinality`，基于 HyperLogLog，结果是近似值）。

ES 也提供 SQL 兼容接口（`_sql`），可以写 `SELECT ... FROM index WHERE ...` 并转成 DSL，适合 BI 工具对接，但并非所有 DSL 能力都能用 SQL 表达。

## 五、一致性与事务

| 维度 | RDBMS | Elasticsearch |
| --- | --- | --- |
| 事务 | 支持 ACID（InnoDB） | 无跨文档事务，单文档操作是原子的 |
| 一致性 | 可做到强一致（主库读） | 近实时：写入后默认 1 秒（refresh_interval）才可被搜索到 |
| 隔离级别 | 读未提交／可重复读／串行化 | 无传统隔离级别概念 |
| 回滚 | 支持 | 不支持，删除即删除（软删除需靠应用层或版本号） |
| 持久化 | redo log + binlog | translog + Lucene commit，进程崩溃靠 translog 恢复 |
| 更新语义 | `UPDATE` 原地改 | 文档不可变：更新＝删除旧文档 + 新增新文档（`update` API 内部如此） |

实践含义：

- 记账、扣库存、订单状态机这类强一致需求，必须留在关系库；
- ES 里的数据要么是「可重建的副本」（能从 MySQL 全量/增量重建），要么能容忍短暂不一致；
- `refresh_interval` 可以调大以提升写入吞吐（代价是可见延迟变大），也可以对索引临时关闭 refresh 再批量写入，然后手动 `_refresh`；
- 写入时可用 `?refresh=wait_for` 让请求等到 refresh 完成再返回，实现「写完立刻能搜到」，代价是延迟变高。

## 六、模式（Schema）与数据建模

RDBMS 是 schema-on-write：先定义表结构，再写入数据，字段类型和约束由数据库保证（NOT NULL、UNIQUE、FOREIGN KEY、DEFAULT）。

ES 是 schema-on-read 倾向：mapping 可以由 ES 根据首条文档自动推断（dynamic mapping），新字段来了直接写就行。但这不是「不需要设计」，反而更危险——自动推断可能把字符串猜成 `text`+`keyword` 双字段、把日期猜成 `text`，导致聚合报错、存储膨胀。

建议：

- 生产索引**显式定义 mapping**（或使用 index template），尤其对日期、枚举、数值字段；
- 字符串字段想既能全文检索又能精确聚合，就用 `text` + `keyword` 多字段（multi-field）；
- 数值字段若不需要范围查询，只做精确过滤与聚合，用 `keyword` 往往更省空间、更快；
- 不要无脑开启 `dynamic: true` 让 ES 乱加字段，字段爆炸（mapping explosion）会拖垮集群状态。

关联关系的处理是另一大差异。ES 没有 JOIN，常用三种替代：

1. **宽表/冗余**（最常用）：把关联数据在写入时拍平到同一文档里，查询最快，代价是数据冗余与更新困难；
2. **nested**：把子对象数组作为一个整体建索引，查询时保持对象内部字段的关联性，但存储与查询成本高；
3. **parent-child（join 字段）**：文档间建立父子关系，更新子文档不影响父文档，但查询性能差、需要 `has_child`/`has_parent` 等昂贵查询，官方也不推荐大范围使用。

## 七、适用场景对比

适合用 ES 的场景：

- 全文检索：站内搜索、商品搜索、文档搜索、日志搜索；
- 海量日志与指标分析：ELK/Elastic Stack 日志链路、APM、指标聚合与可视化；
- 多维度聚合与下钻分析：报表、仪表盘、用户画像筛选；
- 时序类数据：按时间分索引（按天/按月建索引），便于过期数据整体删除（`_delete_by_query` 删历史数据代价高，按索引删除最快）；
- 需要相关性排序、模糊匹配、拼音/同义词、搜索建议（suggest）的场景。

不适合用 ES 的场景：

- 需要事务、账务、库存扣减；
- 需要频繁的小粒度更新（每次更新都是一次删除 + 新增）；
- 强一致的主数据存储；
- 大量 JOIN 的复杂报表（应留给数据库或 OLAP 引擎）。

## 八、常见误区与注意事项

1. **「ES 就是个数据库」**：ES 放弃了一致性和关联换取检索性能，别把它当唯一数据源。
2. **在 ES 里建大量小索引**：每个索引都有 Lucene 段、元数据与集群状态开销，索引数量过多会压垮 master 节点。合理做法是按时间或业务维度建索引，并用别名统一入口。
3. **深分页用 from/size**：`from + size` 不能超过 `index.max_result_window`（默认 10000），且性能随深度急剧下降，用 `search_after`。
4. **把 `text` 字段拿去做聚合/排序**：会报错或性能极差，应使用其 `keyword` 子字段。
5. **忽略 `_source` 的价值**：`_source` 是原始文档，重建索引、reindex 都依赖它；虽然可以关闭以省空间，但强烈不建议。
6. **乱用 `*` 通配与正则查询**：前导通配（`wildcard: "*abc"`）无法利用倒排索引效率，代价极高。
7. **写入时不做幂等**：网络重试可能产生重复文档，使用业务唯一键作为 `_id` 可以实现幂等写入（同一个 `_id` 覆盖）。
8. **版本差异**：type 在 7.x 已被废弃、8.x 移除；7.x 之前每个索引可以有多 type，迁移时要用 `_reindex`。涉及类型与 API 细节时，请以具体版本的官方文档为准。

## 九、小结

对应关系可以速记为：**库≈索引集合、表≈索引、行≈文档、列≈字段、表结构≈mapping、SQL≈Query DSL**，但 ES 的 index 是数据容器而非加速结构，其索引机制是倒排索引而非 B+ 树。设计时要用「面向查询建模」的思路——先想清楚要按什么条件搜、按什么维度聚合、要不要排序，再决定字段类型、是否冗余、如何分片。记住两者的分工：关系库保证数据的正确性与权威性，ES 保证检索与分析的效率，二者互补而非替代。

## 相关笔记

- [elasticsearch 环境安装(linux)](elasticsearch%20%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85%28linux%29.md)
- [es设置密码](es%E8%AE%BE%E7%BD%AE%E5%AF%86%E7%A0%81.md)
- [启动报错](%E5%90%AF%E5%8A%A8%E6%8A%A5%E9%94%99.md)
- [mongodb-介绍](../web-service-notes/mongodb-%E4%BB%8B%E7%BB%8D.md)
- [mongodb-安装](../web-service-notes/mongodb-%E5%AE%89%E8%A3%85.md)
