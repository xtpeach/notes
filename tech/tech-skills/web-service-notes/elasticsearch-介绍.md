---
title: ElasticSearch<介绍>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# ElasticSearch<介绍>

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

## 二、核心概念与术语

### 2.1 数据模型

- **索引（Index）**：文档的集合，命名建议全小写、不能包含特殊字符（如 `order_log_2025.01.01`）。
- **文档（Document）**：一条 JSON 记录，是 ES 中最小的可检索单元。每个文档有唯一 `_id`，未指定时自动生成。
- **字段（Field）**：文档的键。字段类型由映射（Mapping）决定。
- **映射（Mapping）**：定义索引的字段、类型以及索引方式。分为动态映射（自动推断）与显式映射（推荐生产使用）。

ES 7.x 起废弃了"类型（Type）"，8.x 彻底移除，一个索引只对应一种文档结构。因此不要在索引名或字段名里残留类似 `index/type` 的老式写法（老代码里的 `/_doc` 路径片段只是历史兼容标识）。

### 2.2 分布式结构

- **分片（Shard）**：索引的物理拆分。主分片数在创建索引时确定且不可在线修改（可用 Reindex、Split、Shrink 重建调整）。
- **副本（Replica）**：主分片的拷贝，提供高可用与读扩展，副本数可随时调整。
- **节点（Node）**：一个 ES 进程。角色包括 master、data、ingest、coordinating 等，可通过 `node.roles` 配置。
- **集群（Cluster）**：同一 `cluster.name` 的节点集合，通过 Zen Discovery（7.x 之前）/ 内置协调机制（7.x 之后引入基于 Raft 的集群协调）完成选主与元数据同步。

分片与副本的关系可以这样理解：主分片负责写入与读取，副本分片与主分片数据一致（通过复制机制同步），主分片所在节点故障时集群会把对应副本提升为新的主分片。`_cluster/health` 返回的 `green / yellow / red` 正是据此判断：green 全部正常，yellow 副本未全部分配（单节点集群的常态），red 有主分片不可用。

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

### 3.2 查询流程（Scatter / Gather）

查询请求到达协调节点后：

1. 协调节点把请求广播到所有相关分片（主或副本均可参与读）；
2. 每个分片在本地 Lucene 段上执行查询，返回本地的匹配文档与打分；
3. 协调节点汇总（global ordinals / priority queue）做全局排序，取 `from + size` 范围内的结果；
4. 再回到相关分片取回完整文档的 `_source`（除非只取 `docvalue_fields` 或 `stored_fields`）。

因此 `from` 很大时，每个分片都要取 `from + size` 条再合并，深分页的代价是线性甚至超线性增长的。生产上应使用 `search_after` 游标或 Scroll/PIT 做深度翻页与全量导出。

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

## 八、小结

ElasticSearch 的核心可以归结为四点：**文档模型**（JSON 文档 + Mapping）、**倒排索引**（分词与相关性打分带来快检索）、**分布式架构**（分片与副本带来水平扩展与高可用）、**近实时**（refresh 决定可见性，translog 保证不丢数据）。

理解了这四点，就能解释绝大多数"为什么查不到""为什么慢""为什么状态是 yellow"的问题。工程上则要把握几条铁律：先定 mapping 再导数据、分片与副本按数据量规划、查询优先用 filter、深度翻页用 search_after、ES 只做检索与分析而不要当成强一致的业务库。剩下的调优工作，永远以自己业务的数据规模与查询模式做压测为准，而不是照搬他人的参数。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-%E4%BB%8B%E7%BB%8D-2.md)
- [elasticsearch-安装](elasticsearch-%E5%AE%89%E8%A3%85.md)
- [mongodb-介绍](mongodb-%E4%BB%8B%E7%BB%8D.md)
- [mongodb-安装](mongodb-%E5%AE%89%E8%A3%85.md)
- [rabbitmq-介绍](rabbitmq-%E4%BB%8B%E7%BB%8D.md)
