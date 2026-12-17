---
title: redis<基于搜索的应用程序>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<基于搜索的应用程序>

> **一句话**：用 Set 存「词 → 文档集合」就得到了倒排索引，`SINTER` 求交完成多关键词匹配，`ZINTERSTORE` 带权重合并完成排序，`ZREVRANGE` 分页；Redis 只管存储与集合运算，分词与 TF-IDF/BM25 打分都得在应用层做。

## 一、背景：为什么用 Redis 做搜索

几乎所有稍微有点规模的系统都会遇到"搜索"需求：电商搜商品、招聘网站搜职位、内容社区搜帖子、后台搜订单、站内搜文档。搜索的形态各不相同，但核心诉求一致：**给定一组关键词，快速找出同时包含这些关键词的文档，并按相关度排序返回**。

实现搜索的传统方案是引入专门的全文检索引擎（Lucene、Elasticsearch 等），功能强大但部署与运维成本不低。对于下面这些场景，用 Redis 的集合（Set）与有序集合（Sorted Set）自己搭一个"轻量级搜索"往往更划算：

- 数据量不大（几十万到几百万文档量级以内），但查询并发高、延迟要求苛刻；
- 搜索条件本质上是**多维属性的交集**，例如"标签包含 A 且类别等于 B 且价格区间在 [100,200]"；
- 结果需要按某个可量化的指标（热度、发布时间、价格、匹配得分）排序；
- 已有 Redis 基础设施，不希望为搜索再引入一套独立集群。

本篇笔记说明如何用 Redis 的基础数据结构构建倒排索引（inverted index），实现关键词搜索、结果排序、分页与纠错，并给出可直接验证的命令示例。

## 二、核心概念

### 2.1 倒排索引（inverted index）

正向索引是"文档 → 词"的映射，例如 `doc:10086 → [redis, 缓存, 持久化]`；倒排索引则反过来，是"词 → 文档集合"的映射，例如 `redis → {10086, 10087, 10203}`。

搜索时只要把每个关键词对应的文档集合取出来求交集，就能得到"同时包含所有关键词"的文档，这正是集合天然支持的操作。Redis 的 Set 提供了 `SINTER`（交集）、`SUNION`（并集）、`SDIFF`（差集），因此**用 Set 存倒排索引是最直接的做法**。

### 2.2 词元（token）与分词

把一段文本变成关键词列表的过程叫分词（tokenization），常见步骤：

1. **统一大小写与字符**：转小写、统一全角半角、去除标点；
2. **切分**：英文按空白与标点切分，中文需要专门的分词器（Redis 本身不提供分词能力，需要在客户端或应用层完成）；
3. **去停用词（stop words）**：剔除"的""了""the""is"这类高频无区分度的词，减少索引体积与交集运算量；
4. **词干提取 / 归一化**：英文把 `running`、`runs` 归并为 `run`，避免漏召回；
5. **n-gram**：对中文或无空格文本，可按 2~3 个字符切分（bigram/trigram）做"模糊召回"，代价是索引膨胀。

分词质量直接决定召回质量。中文搜索如果不做分词，只按单字建索引，会得到大量无意义的交集结果（"京""东"分别命中海量文档）；按 bigram 建索引则能兼顾召回与精度，是常见的折中方案。

### 2.3 排序与相关度

"求交集"只能回答"哪些文档匹配"，回答不了"哪篇更相关"。常见做法是给每个文档算一个可比较的分数：

- **词频（TF）**：关键词在文档中出现的次数越多越相关；
- **逆文档频率（IDF）**：出现在越多文档中的词区分度越低，权重应更低；
- **TF-IDF / BM25**：工业界常用的相关度模型，BM25 在 TF 饱和度与文档长度归一化上做了改进。

在 Redis 中，可以把"文档 → 得分"存成 Sorted Set，分数是综合了热度、时间衰减或 TF-IDF 的权重，搜索时用 `ZINTERSTORE` 把倒排集合与权重集合按权重合并，得到一个"命中且带分数"的结果集合，再按分数倒序取前 N 条。

需要说明的是，Redis 不是搜索引擎：它没有内置的 TF-IDF/BM25 计算，也不会替你分词。分数需要在写入索引时由客户端算好。真正的全文检索（短语匹配、模糊匹配、同义词、拼音、高亮）应考虑使用专门的检索引擎或 Redis 的搜索模块（RediSearch，通常随 Redis Stack 分发，其语法与能力以具体版本为准）。

### 倒排索引在 Redis 里长什么样

```text
正向索引（文档 → 词）——我们脑子里想的
  doc:1001 → [redis, 持久化, rdb, aof]
  doc:1002 → [redis, 复制, 主从同步]
  doc:1003 → [redis, 搜索]

倒排索引（词 → 文档集合）——Redis 里存的
  idx:redis      → {1001, 1002, 1003}
  idx:持久化      → {1001}
  idx:rdb        → {1001}
  idx:aof        → {1001}
  idx:复制        → {1002}
  idx:主从同步     → {1002}
  idx:搜索        → {1003}

查询「redis 且 持久化」：
  SINTER idx:redis idx:持久化
    {1001,1002,1003} ∩ {1001} = {1001}          ← 求交集即"同时包含"

  复杂度取决于参与运算的集合大小（Redis 从小集合开始求交）
  → 去掉停用词、避免单字索引，是控制耗时的关键

配套的两个结构：
  doc:1001 (Hash)        → title / category / created / views  详情回查
  docs:by_views (ZSet)   → 1001→1200, 1002→800, 1003→2300     排序权重
```

图解说明：

- 左边「正向索引」是人的直觉，右边「倒排索引」才是 Redis 里的实际存储：每个关键词对应一个 Set，成员是文档 ID。
- 搜索之所以高效，是因为「同时包含多个词」这个需求正好等于**集合求交**，而 Set 天生为此设计。
- 集合大小决定耗时：像「的」「是」这类高频词会让集合膨胀到百万级，交集运算随之变慢，所以分词时去停用词不是可选项。
- 倒排集合只回答「哪些文档命中」，排序与详情要靠 Sorted Set（权重）与 Hash（详情）两个配套结构补齐，三者缺一不可。

## 三、索引的构建

### 3.1 关键词倒排索引

假设有三篇文档：

| 文档 ID | 标题 |
| --- | --- |
| 1001 | Redis 持久化：RDB 与 AOF |
| 1002 | Redis 复制原理与主从同步 |
| 1003 | 使用 Redis 构建搜索应用 |

对标题分词后，用 `SADD` 把文档 ID 加入每个词对应的集合：

```bash
# 文档 1001
redis-cli SADD idx:redis 1001
redis-cli SADD idx:持久化 1001
redis-cli SADD idx:rdb 1001
redis-cli SADD idx:aof 1001

# 文档 1002
redis-cli SADD idx:redis 1002
redis-cli SADD idx:复制 1002
redis-cli SADD idx:主从同步 1002

# 文档 1003
redis-cli SADD idx:redis 1003
redis-cli SADD idx:搜索 1003
```

`SADD` 返回本次新增的成员数：首次加入返回 `1`，重复加入返回 `0`。因为 Set 自动去重，同一篇文档重复索引是幂等的，可以放心重试。

### 3.2 文档属性与权重

除关键词外，通常还要按属性过滤（分类、状态、时间）以及按权重排序。可以用一个 Hash 存文档详情，用 Sorted Set 存权重：

```bash
# 文档详情
redis-cli HSET doc:1001 title "Redis 持久化：RDB 与 AOF" category "db" created "2026-01-01" views 1200

# 权重（这里用浏览量作为热度分）
redis-cli ZADD docs:by_views 1200 1001
redis-cli ZADD docs:by_views 800 1002
redis-cli ZADD docs:by_views 2300 1003
```

### 3.3 实时更新

新增文档时写入索引，删除文档时需要从所有相关集合中移除该 ID（`SREM`），因此应用层要记录"文档 → 关键词列表"的映射，否则删除时无从得知该删哪些集合。更稳妥的做法是：

- 索引集合与文档数据一起用一个 Lua 脚本原子更新；
- 删除时先 `SMEMBERS`/`HGETALL` 取回该文档的词表，再逐个 `SREM`；
- 对全文重建的场景，可以先在新 key 前缀下建索引，建完后用 `RENAME` 切换，避免重建期间查询结果不完整。

### 索引构建与一次搜索的完整流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant APP as 应用层
    participant R as Redis
    Note over APP,R: 写入阶段（建索引）
    APP->>APP: 分词：转小写 / 去标点 / 去停用词
    APP->>R: SADD idx:词 文档ID（每个词一条）
    APP->>R: HSET doc:ID 详情字段
    APP->>R: ZADD docs:by_views 权重 ID
    Note over U,R: 查询阶段
    U->>APP: 输入关键词 "redis 持久化"
    APP->>APP: 同样规则分词 → [redis, 持久化]
    APP->>R: SINTERSTORE tmp:hit idx:redis idx:持久化
    R-->>APP: 命中集合（成员数）
    APP->>R: ZINTERSTORE tmp:ranked 2 tmp:hit docs:by_views
    R-->>APP: 带分数的结果集合
    APP->>R: ZREVRANGE tmp:ranked 0 9 WITHSCORES
    R-->>APP: 按分数倒序的一页结果
    APP->>R: HMGET doc:ID 详情字段
    APP->>R: EXPIRE tmp:hit 60 / EXPIRE tmp:ranked 60
    APP-->>U: 带详情的搜索结果
```

图解说明：

- 写入与查询必须用**同一套分词规则**，否则会出现「建索引时切成 A、查询时切成 B」的漏召回，这是自建搜索最常见的坑。
- 流程里用了两个临时 key：`tmp:hit`（命中集合）与 `tmp:ranked`（带分数结果）。分两步是为了让「匹配」与「排序」解耦；也可以直接一步 `ZINTERSTORE` 完成筛选加排序。
- 分页靠 `ZREVRANGE` 的下标区间，复杂度 O(log N + M)，不像 SQL 的 `OFFSET` 那样要扫描前面所有数据。
- 临时 key 必须 `EXPIRE`：高并发下它们会快速堆积，不清理会直接吃掉内存；这一步在图中特意放在最后，实践中常被遗忘。

### 带权重合并到底算出了什么

```text
ZINTERSTORE tmp:ranked 2 idx:redis idx:持久化 WEIGHTS 1 0

  idx:redis     是 Set，成员分数视为 1     权重 1  → 贡献 1
  idx:持久化     是 Set，成员分数视为 1     权重 0  → 贡献 0
  AGGREGATE SUM（默认）→ 结果分数 = 1×1 + 1×0 = 1

  → 分数含义变成"命中了几个关键词中的几个"，但无法反映热度

更常见的两步法（保留权重集合自带的分数）：
  ① SINTERSTORE tmp:hit idx:redis idx:持久化       → {1001}
  ② ZINTERSTORE tmp:ranked 2 tmp:hit docs:by_views → {1001 → 1200}
     tmp:hit 是 Set（分数 1），docs:by_views 是 ZSet（自带分数）
     WEIGHTS 默认都是 1，SUM 后分数 = 1 + 1200
     → 若只想保留热度分，把 tmp:hit 的权重设为 0：WEIGHTS 0 1
  ③ ZREVRANGE tmp:ranked 0 9 WITHSCORES → 按热度倒序分页

  AGGREGATE 的三种合并方式（多个输入都带分数时）：
     SUM（默认，求和）  MIN（取小）  MAX（取大）
     例：热度 + 时间衰减可写成 ZINTERSTORE ... AGGREGATE SUM，
         但更推荐在写入时就把综合得分算好存进单个 ZSet
```

图解说明：

- 第一段说明 `WEIGHTS` 的真实语义：Set 成员被当作分数 1，权重决定每个关键词对最终分数的贡献，所以「命中几个词」可以用权重 1/1 来表达。
- 第二段的两步法是实践中最常用的形态：`SINTERSTORE` 负责筛选，`ZINTERSTORE` 负责把权重集合的分数带进来。
- 一个小技巧：想只保留权重集合的分数，就把命中集合的权重设为 0（`WEIGHTS 0 1`），避免那个「+1」污染排序。
- `AGGREGATE` 只在多个输入 key 都带分数时才有意义；综合排序（热度 + 时间衰减）建议在写入阶段算好，避免查询时做复杂运算。

## 四、搜索的实现

### 4.1 求交集：SINTER

```bash
redis-cli SINTER idx:redis idx:持久化
```

输出说明：返回集合中同时属于两个集合的成员，本例返回 `1001`。若某个词不存在，集合为空，交集必然为空。

多关键词同理：

```bash
redis-cli SINTER idx:redis idx:复制 idx:主从同步
# 输出：1002
```

`SINTER` 的时间复杂度与参与运算的集合大小相关（Redis 会先按元素数量排序，从最小的集合开始求交），因此**控制索引集合的体积**（去停用词、合理分词）是性能的关键。

如果要把交集结果保存下来以便后续处理或分页，用 `SINTERSTORE`：

```bash
redis-cli SINTERSTORE tmp:search:redis_persist idx:redis idx:持久化
# 返回值是结果集合的成员数
```

`SINTERSTORE` 的第一个参数是目标 key，它会覆盖目标 key 原有内容（结果为空时目标 key 会被删除）。因为结果集可能很大，线上通常会给临时 key 设置过期时间：

```bash
redis-cli EXPIRE tmp:search:redis_persist 60
```

### 4.2 带权重排序：ZINTERSTORE

单纯的交集无法排序。把"倒排集合"与"权重集合"做带权交集即可：

```bash
redis-cli ZINTERSTORE tmp:search:ranked 2 idx:redis idx:持久化 WEIGHTS 1 0
```

说明：`ZINTERSTORE destination numkeys key [key ...] [WEIGHTS weight ...] [AGGREGATE SUM|MIN|MAX]`，本例中两个输入 key 中 `idx:redis` 和 `idx:持久化` 都是 Set（Set 成员视为分数 1），权重分别设为 1 和 0，求和后结果集合的分数即"命中了几个关键词"。若把多个关键词的权重设成不同值，就能表达"命中标题的权重高于命中正文"。

更常见的做法是先用 `SINTERSTORE` 得到命中的文档集合，再用 `ZINTERSTORE` 与权重集合求交（权重集合是 Sorted Set，自带分数）：

```bash
# 1) 命中集合
redis-cli SINTERSTORE tmp:hit idx:redis idx:持久化
# 2) 与权重集合求交，保留权重分数
redis-cli ZINTERSTORE tmp:ranked 2 tmp:hit docs:by_views
# 3) 按分数从高到低取前 10 条
redis-cli ZREVRANGE tmp:ranked 0 9 WITHSCORES
```

输出说明：`ZREVRANGE` 按分数降序返回成员，`WITHSCORES` 会连同分数一起返回（分数以字符串形式跟在成员后面）。若只需要按时间倒序，把 `docs:by_views` 换成按时间戳建的有序集合即可；若希望"热度 + 时间衰减"的综合排序，则在写入时就把综合得分算好存入。

`AGGREGATE` 用于多个输入 key 都带分数时的合并方式：`SUM`（默认，求和）、`MIN`、`MAX`。

### 4.3 分页

对有序集合做分页非常自然，注意下标从 0 开始且是闭区间：

```bash
# 第 1 页，每页 10 条
redis-cli ZREVRANGE tmp:ranked 0 9 WITHSCORES
# 第 2 页
redis-cli ZREVRANGE tmp:ranked 10 19 WITHSCORES
```

`ZREVRANGE` 的复杂度是 O(log(N)+M)，N 为集合基数、M 为返回条数，深分页代价与页码相关但不像关系数据库的 `OFFSET` 那样需要扫描全部前置数据。

### 4.4 前缀匹配与自动补全

搜索框的"输入联想"可用有序集合的字典序范围查询实现：把所有候选词以 **相同的分数**（通常为 0）加入有序集合，然后按字典序区间取值。

```bash
# 所有候选词分数都为 0
redis-cli ZADD suggest:words 0 redis 0 rediscluster 0 redission 0 relational

# 取以 "redis" 开头的词：[redis, redis\xff] 区间，限制返回 10 条
redis-cli ZRANGEBYLEX suggest:words "[redis" "[redis\xff" LIMIT 0 10
```

说明：`ZRANGEBYLEX key min max [LIMIT offset count]` 要求集合中**所有成员分数相同**，否则结果无意义；`min`/`max` 可以用 `-`、`+` 表示无穷小/无穷大，`[` 表示含边界，`(` 表示不含边界。若需要不区分大小写，写入前统一转小写。

### 4.5 拼写纠错

Redis 没有内置的纠错算法，通常在应用层完成：维护一个"词 → 出现次数"的 Sorted Set，对输入词生成编辑距离为 1 或 2 的候选集，再用 `ZUNIONSTORE`/`ZINTERSTORE` 之类的集合运算配合权重选出最可能的目标词。编辑距离的生成与候选打分都在客户端完成，Redis 只负责存词表与取候选，这是典型的"Redis 做存储与集合运算、客户端做算法"的分工。

### 4.6 统计与去重

搜索应用常伴随统计需求：

- 关键词搜索次数：`ZINCRBY keyword:count 1 "redis"`；
- 结果页曝光/点击计数：`INCR stat:search:redis:click`；
- 去重后的搜索用户数（UV）：`PFADD uv:search:redis userId`，`PFCOUNT uv:search:redis`（HyperLogLog，标准误差约 1%，占用内存极小，适合"数量级正确即可"的统计）。

## 五、典型场景：多条件筛选

以"职位搜索"为例，需求是"关键词命中 + 城市 + 薪资下限 + 按发布时间排序"：

```bash
# 1) 关键词与属性都建成倒排集合
redis-cli SADD job:idx:java 501 502 503
redis-cli SADD job:city:hangzhou 502 503
redis-cli SADD job:exp:3-5 501 503

# 2) 求交集得到候选
redis-cli SINTERSTORE job:tmp:hit job:idx:java job:city:hangzhou job:exp:3-5
# 输出：2（命中 2 条）

# 3) 与"发布时间"权重集合求交，保留时间分数
redis-cli ZINTERSTORE job:tmp:ranked 2 job:tmp:hit job:by_post_time

# 4) 取最新 10 条并回查详情
redis-cli ZREVRANGE job:tmp:ranked 0 9
redis-cli HMGET job:502 title company salary
```

注意第 3 步：如果候选集合已经是 Sorted Set（比如每个属性索引本身带分数），可以直接一步 `ZINTERSTORE` 完成筛选 + 排序，省掉中间集合。

### 什么时候该换专业检索引擎

```text
自建（Redis 集合）能覆盖的                 该换引擎的信号
─────────────────────────────────         ─────────────────────────────────
✓ 多关键词求交（AND 语义）                  ✗ 需要短语匹配（"精确的连续词组"）
✓ 多属性筛选（标签/类别/城市/区间）           ✗ 需要相关性调优（BM25 参数、同义词扩展）
✓ 按单一量化指标排序（热度/时间）            ✗ 需要模糊匹配、拼音、纠错、高亮
✓ 数据量几十万到几百万                       ✗ 数据量上千万，索引内存与交集耗时失控
✓ 已有 Redis 基础设施                       ✗ 需要分布式分片与结果合并
✓ 允许"分词与打分在应用层实现"               ✗ 分词规则复杂且需要频繁变更

内存估算（倒排索引）
    文档数 × 平均词数 × 每个集合成员占用
    例：100 万文档 × 8 个词 × ~80 字节 ≈ 640 MB（仅索引集合，未含详情与权重）
    → 单个 key 过大时要按哈希分片或按时间分代，避免超大 key 阻塞主线程

自建方案的三条硬约束
    ① Redis 不分词 → 分词质量决定召回质量
    ② Redis 不算相关度 → 分数必须在写入时算好
    ③ 索引更新非原子 → 一致性敏感场景用 Lua 或 MULTI/EXEC 打包
```

图解说明：

- 左列是自建方案的舒适区：交集筛选 + 单指标排序，正是集合与有序集合最擅长的组合。
- 右列是明确的退出信号：一旦出现短语匹配、相关性调优、模糊匹配这类需求，自建的复杂度会迅速超过专业引擎。
- 内存估算给了一个量级参照：100 万文档量级的索引集合就要几百 MB，再叠加详情与权重，容量规划必须提前做。
- 三条硬约束决定了 Redis 在这里只是「存储 + 集合运算」的执行者，分词、打分、一致性都得应用层兜底。

## 六、常见问题与注意事项

1. **不要对大集合使用 `SMEMBERS`**。`SMEMBERS` 一次性返回全部成员，集合过大时会阻塞主线程并占用大量网络带宽，应改用 `SSCAN` 游标迭代。
2. **`SINTER` 的耗时与集合大小正相关**。当某个关键词命中上百万文档时，交集运算会明显变慢；控制索引粒度、去掉高频无意义词、必要时引入更专业的检索引擎。
3. **临时 key 要设过期**。`SINTERSTORE`/`ZINTERSTORE` 的目标 key 会一直存在，高并发下容易堆积成大量无用 key，务必配合 `EXPIRE`。
4. **中文分词是外部能力**。Redis 不做分词，索引质量完全取决于客户端分词器；分词规则变更意味着需要重建索引。
5. **索引更新的一致性**。多个 `SADD`/`SREM` 之间不是原子的，查询可能看到"部分更新"的中间状态；对一致性敏感的场景用 Lua 脚本或事务（`MULTI`/`EXEC`）把相关写操作打包。
6. **删除文档要清理全部索引**。漏删会让搜索结果出现"已删除文档"，因此必须可靠保存文档 → 关键词列表的映射，或在删除时用 `SSCAN` 反查（代价高，不推荐）。
7. **内存预算要提前算**。倒排索引会让每个文档的每个词都产生一个集合成员，文档数量 × 平均词数 × 成员占用决定了内存占用；大索引建议按哈希分片或按时间分代，避免单个超大 key。
8. **排序依据要稳定**。分数相同的有序集合成员按字典序排列，如果需要稳定排序，可在分数中编码时间戳或使用复合分数。
9. **不要过度自研**。一旦需求出现短语匹配、相关性调优、分布式分片、结果高亮等特性，自建方案的成本会迅速超过专业检索引擎；此时应评估引入 Elasticsearch/OpenSearch 或 Redis 的搜索模块。

## 七、小结

- 搜索的核心是倒排索引，Redis 的 Set 天然适合存储"词 → 文档集合"，`SINTER`/`SINTERSTORE` 完成多关键词求交，`SUNION`/`SDIFF` 完成并集与差集。
- 排序靠 Sorted Set：把可量化的权重（热度、时间、综合得分）存成分数，用 `ZINTERSTORE ... WEIGHTS ... AGGREGATE ...` 合并后，用 `ZREVRANGE` 倒序取分页结果。
- 前缀联想用同分数的有序集合配合 `ZRANGEBYLEX`；统计计数用 `ZINCRBY`，去重计数用 HyperLogLog。
- Redis 只负责存储与集合运算，分词、TF-IDF/BM25 打分、纠错算法都需要在应用层实现；复杂度较高的全文检索需求应考虑专业引擎。
- 落地时的关键风险点是：索引体积与交集耗时、临时 key 的清理、删除文档时索引的一致性，以及中文分词质量。

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
