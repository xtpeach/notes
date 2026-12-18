---
title: mongodb<介绍>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# mongodb<介绍>

> **一句话**：MongoDB 用「BSON 文档 + 副本集 + 分片」这套组合，换来的是**结构灵活、单文档原子、水平扩展原生**，代价是要自己把建模和一致性想清楚。

## 一、MongoDB 是什么

MongoDB 是一个开源的、面向文档（Document-Oriented）的 NoSQL 数据库，由 MongoDB Inc. 开发，采用 C++ 编写，支持 Linux、Windows、macOS 等主流平台。它的核心特点可以概括为：

- **文档模型**：数据以 BSON（Binary JSON）文档形式存储，结构灵活，无需预先定义严格的表结构；
- **水平扩展**：原生支持分片（Sharding）与副本集（Replica Set），可以横向扩容到多台机器；
- **丰富查询**：支持丰富的查询表达式、索引类型与聚合管道（Aggregation Pipeline）；
- **高可用**：副本集自动故障转移（Failover），无需人工干预。

它在数据库领域的定位介于关系型数据库与键值缓存之间：既具备关系库的查询表达力（条件查询、排序、聚合、索引），又具备 NoSQL 的灵活性与扩展性。

### 1.1 面向文档的含义

关系型数据库以"行 + 列 + 固定的表结构"组织数据，MongoDB 以"集合（Collection）+ 文档（Document）"组织数据：

```json
{
  "_id": ObjectId("65f0a1b2c3d4e5f6a7b8c9d0"),
  "name": "张三",
  "age": 28,
  "tags": ["java", "mongodb"],
  "address": { "city": "上海", "district": "浦东" },
  "orders": [
    { "no": "A001", "amount": 199.0 },
    { "no": "A002", "amount": 59.9 }
  ],
  "createdAt": ISODate("2025-01-01T10:00:00Z")
}
```

同一个「用户 + 订单」的数据，两种模型的组织方式差别很大：

```text
关系模型：拆成多张表，靠外键与 JOIN 拼回对象

  users 表                    orders 表
  ┌────┬──────┬─────┐        ┌──────┬────────┬────────┐
  │ id │ name │ age │        │ id   │ user_id│ amount │
  ├────┼──────┼─────┤        ├──────┼────────┼────────┤
  │ 1  │ 张三 │ 28  │◄───────│ A001 │   1    │ 199.0  │
  │    │      │     │        │ A002 │   1    │  59.9  │
  └────┴──────┴─────┘        └──────┴────────┴────────┘
        ↑ 读一个完整用户要 users ⋈ orders（多表 JOIN）

文档模型：一个对象就是一个文档，关联数据内嵌进来

  users 集合
  ┌──────────────────────────────────────────────┐
  │ _id: ObjectId("65f0a1...")                    │
  │ name: "张三"   age: 28                        │
  │ tags: ["java", "mongodb"]        ← 数组       │
  │ address: { city: "上海", ... }   ← 内嵌子文档 │
  │ orders: [                                    │
  │    { no: "A001", amount: 199.0 },            │
  │    { no: "A002", amount: 59.9 }              │
  │ ]                                ← 内嵌数组  │
  └──────────────────────────────────────────────┘
        ↑ 一次查询就取回完整对象，无需 JOIN
```

图解说明：

- 关系模型把对象**拆开存**（范式化），好处是数据不冗余、更新一处即可；代价是读取时要 JOIN，关联越多越慢。
- 文档模型把对象**整体存**（反范式化），一次查询就拿全，天然适合「整体读写」的业务对象；但订单数据在用户文档里重复出现，更新时要同步维护。
- 内嵌（Embed）适合「一对少、且总是一起读」的关联；关联（Reference，用 `_id` 引用）适合「一对多、数据量大、需要独立查询」的场景。
- 16 MB 的文档上限是内嵌设计的硬约束：数组无限增长（如订单流水）必须改用引用或按时间分集合。

可以看到：

- 一个文档可以内嵌子文档（如 `address`）与数组（如 `tags`、`orders`），一次查询即可取回完整对象，避免多表 JOIN；
- 不同文档的字段可以不同（Schema-less），字段缺失表示"无该值"而不是 NULL；
- 每个文档必须有唯一 `_id`，未指定时由客户端驱动或服务端自动生成 `ObjectId`。

这种模型非常适合内容管理、用户画像、商品目录、日志、IoT 等"对象结构经常变化、且需要整体读写"的场景。

## 二、核心概念与 RDBMS 对照

| MongoDB | 关系型数据库 | 说明 |
| --- | --- | --- |
| Database（数据库） | Database | 一个库包含多个集合 |
| Collection（集合） | Table（表） | 无固定结构，惰性创建 |
| Document（文档） | Row（行） | BSON 文档，最大 16 MB |
| Field（字段） | Column（列） | 类型可变化 |
| `_id` | 主键 | 默认自动建唯一索引 |
| 索引（Index） | 索引 | 概念相同，类型更丰富 |
| 聚合管道 | SQL 中的 GROUP BY / JOIN | 管道阶段式处理 |
| 副本集（Replica Set） | 主从复制 + 故障转移 | 自动化高可用 |
| 分片（Sharding） | 分库分表 | 原生支持，含 mongos 路由 |

需要区分几个容易混淆的名词：

- **`mongod`**：数据库服务端进程，负责数据存储与查询；
- **`mongos`**：分片集群的路由进程，客户端连接它来访问整个集群；
- **`mongosh` / `mongo`**：客户端 Shell（5.0 之前的旧 Shell 叫 `mongo`，新 Shell 叫 `mongosh`）；
- **`mongodump` / `mongorestore` / `mongoexport` / `mongoimport`**：备份与导入导出工具。

### 2.1 BSON 与常见数据类型

BSON 在 JSON 基础上扩展了类型，常见有：`String`、`Int32`/`Int64`、`Double`、`Boolean`、`Date`、`ObjectId`、`Array`、`Object`（嵌套文档）、`Binary`、`Decimal128`、`Timestamp`、`Null`。使用时要特别注意：

- **数值类型不统一**：JavaScript 默认是 double，Java 里 `Integer` 会存成 int32、`Long` 存成 int64；做数值比较与聚合时通常没问题，但混合类型可能带来排序与索引行为差异；
- **`ObjectId`**：12 字节，前 4 字节是秒级时间戳，中间 5 字节是随机值，最后 3 字节是计数器，所以它"天然按时间大致有序"，但不应把它当精确时间戳使用；
- **日期**是 UTC 时间，展示时需注意时区转换。

## 三、存储引擎与事务

### 3.1 WiredTiger

自 3.2 起 WiredTiger 成为默认存储引擎（更早是 MMAPv1）。其关键机制：

- **文档级锁**：并发写入能力远好于早期的库级锁；
- **MVCC**：读写不互相阻塞（快照读）；
- **缓存（Cache）**：默认约为"物理内存减 1 GB 的一半"（具体公式随版本变化），可用 `storage.wiredTiger.engineConfig.cacheSizeGB` 调整；缓存满后会淘汰数据页，因此"热数据能放进缓存"是性能的关键；
- **压缩**：默认启用块压缩（snappy 等），可显著降低磁盘占用；
- **日志（Journal）**：写操作先落 journal 再应用到数据文件，保证崩溃后可恢复（6.1 之后 journal 始终开启）；
- **检查点（Checkpoint）**：定期把脏页刷盘，缩短恢复时间。

### 3.2 事务

MongoDB 4.0 起支持副本集上的多文档 ACID 事务，4.2 起支持分片集群事务。但使用时要清楚代价：

- 事务有性能开销，事务内的操作有大小与时长限制（默认事务生命周期上限为 60 秒，`transactionLifetimeLimitSeconds` 可调）；
- 事务内**不允许**执行创建集合、建索引等 DDL 操作；
- 建议遵循"能用文档内嵌表达的一对一/一对少关系，就不要用事务"的建模原则——这正是文档模型的优势；
- 需要事务的场景，往往意味着建模上有更优解（例如把订单明细内嵌进订单文档），而不是无条件套用事务。

### 3.3 原子性

单文档操作（单条 insert/update/delete）是**原子**的，这是 MongoDB 的重要保证。因此"一个聚合根放一个文档"的设计天然具备原子性。

## 四、索引

MongoDB 支持多种索引类型：

- **单字段索引**：最常见，如 `{ age: 1 }`（1 升序，-1 降序）；
- **复合索引**：如 `{ city: 1, age: -1 }`，遵循"最左前缀"原则，等值字段放前面、范围字段放后面是常见经验；
- **多键索引（Multikey）**：对数组字段建立索引，数组中每个元素都会产生一个索引项；复合多键索引有约束（一个复合索引中最多只能有一个数组字段）；
- **唯一索引**：如 `{ email: 1 }` 加 `unique: true`；
- **稀疏索引 / 部分索引**：`sparse` 只索引存在该字段的文档；`partialFilterExpression` 可按条件只索引子集，节省空间；
- **TTL 索引**：按时间自动过期删除文档，常用于日志、会话、缓存；注意 TTL 清理是后台周期性执行的，不是精确到秒；
- **文本索引**：`text` 类型支持多语言分词检索（中文支持有限，通常需要额外分词方案）；
- **地理空间索引**：`2d` / `2dsphere`，用于附近的人、范围查询；
- **哈希索引**：`hashed`，主要用于分片键；
- **通配符索引**（4.2+）：对动态字段名场景有用，但索引较大、写入较慢。

索引的注意事项：

- 每个索引都会增加写入成本与内存占用，不是越多越好；
- 查询必须能用到索引（用 `explain()` 观察 `IXSCAN` 还是 `COLLSCAN`）；
- 索引前缀原则：`{a:1, b:1}` 可以支持 `a` 与 `a+b` 的查询，但不支持单独 `b` 的查询；
- 覆盖查询（Covered Query）：查询只涉及索引字段且不需要返回文档体时，可直接从索引返回结果，性能最优。

```javascript
// 创建复合索引
db.users.createIndex({ city: 1, age: -1 });
// 创建唯一索引
db.users.createIndex({ email: 1 }, { unique: true });
// 创建 TTL 索引：createdAt 字段值 3600 秒后自动删除
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 });
// 查看索引
db.users.getIndexes();
// 分析执行计划
db.users.find({ city: "上海", age: { $gt: 20 } }).explain("executionStats");
```

## 五、CRUD 基本操作

```javascript
use shop                      // 切换/创建数据库

// ---------- Create ----------
db.products.insertOne({ name: "机械键盘", price: 399, tags: ["外设"] });
db.products.insertMany([
  { name: "显示器", price: 1299, tags: ["外设", "显示"] },
  { name: "鼠标",   price: 99,   tags: ["外设"] }
]);
// 说明：insertMany 默认有序（ordered: true），某条失败会停止后续；设为 false 可继续写入剩余文档

// ---------- Read ----------
db.products.find();                                   // 全部
db.products.find({ price: { $lt: 200 } });            // 条件查询：price < 200
db.products.find({ tags: "外设" });                   // 数组包含匹配
db.products.find({ "spec.brand": "HHKB" });           // 内嵌字段用点号
db.products.find().sort({ price: -1 }).limit(10).skip(20);  // 排序 + 分页
db.products.findOne({ name: "鼠标" });
db.products.countDocuments({ price: { $gte: 100 } });

// ---------- Update ----------
db.products.updateOne(
  { name: "鼠标" },
  { $set: { price: 89 }, $push: { tags: "静音" } }    // $set 修改字段，$push 追加数组元素
);
db.products.updateMany({ price: { $lt: 100 } }, { $inc: { price: 10 } });  // 批量涨价
db.products.updateOne({ name: "新商品" }, { $set: { price: 1 } }, { upsert: true });  // 不存在则插入
db.products.replaceOne({ name: "鼠标" }, { name: "鼠标", price: 89 });

// ---------- Delete ----------
db.products.deleteOne({ name: "鼠标" });
db.products.deleteMany({ price: { $lt: 50 } });
db.products.drop();                                   // 删除整个集合（连同索引）
```

常见查询操作符：

| 类别 | 操作符 |
| --- | --- |
| 比较 | `$eq` `$ne` `$gt` `$gte` `$lt` `$lte` `$in` `$nin` |
| 逻辑 | `$and` `$or` `$not` `$nor` |
| 元素 | `$exists` `$type` |
| 数组 | `$all` `$elemMatch` `$size` |
| 正则 | `$regex`（如 `{ name: { $regex: "^机械" } }`） |
| 更新 | `$set` `$unset` `$inc` `$push` `$pull` `$addToSet` `$rename` |

写操作的两个重要概念：

- **写关注（Write Concern）**：控制写入持久性，如 `w: 1`（主节点写入即返回）、`w: "majority"`（多数节点确认）、`j: true`（写入 journal）。持久性要求高时用 `w: "majority"`；
- **读偏好（Read Preference）**：可从主节点（primary）或从节点（secondary）读。从节点读能分担压力，但可能有复制延迟导致读到旧数据，对一致性敏感的业务必须读主节点。

## 六、聚合管道

聚合管道把多个阶段（Stage）串起来，上一阶段的输出是下一阶段的输入，功能上相当于 SQL 的 `WHERE` + `GROUP BY` + `JOIN` + `ORDER BY`：

```javascript
db.orders.aggregate([
  { $match: { status: "PAID", orderTime: { $gte: ISODate("2025-01-01T00:00:00Z") } } }, // 过滤（尽量放最前，能用索引）
  { $unwind: "$items" },                        // 把订单明细数组拆成多行
  { $group: {
      _id: "$items.category",                   // 分组字段
      totalAmount: { $sum: "$items.amount" },   // 求和
      orderCount:  { $sum: 1 },
      avgAmount:   { $avg: "$items.amount" }
  }},
  { $sort: { totalAmount: -1 } },
  { $limit: 10 },
  { $project: { _id: 0, category: "$_id", totalAmount: 1, orderCount: 1 } }  // 字段重命名/裁剪
]);
```

常用阶段：`$match`（过滤）、`$project`（投影）、`$group`（分组聚合）、`$sort`、`$limit`/`$skip`、`$unwind`（展开数组）、`$lookup`（左连接另一个集合）、`$addFields`/`$set`（新增字段）、`$facet`（一次查询返回多个聚合结果）、`$graphLookup`（图遍历）、`$merge`/`$out`（结果写入集合）。

性能要点：`$match` 尽量前置以便利用索引；`$sort` 若无法用索引会消耗内存（超过内存上限会报错，可用 `allowDiskUse: true`）；`$lookup` 对大集合开销明显，应谨慎使用或考虑反范式冗余。

## 七、高可用与扩展

### 7.1 副本集（Replica Set）

副本集由一组 mongod 节点组成：

- **Primary（主节点）**：处理所有写操作，并把操作记录写入 oplog（操作日志）；
- **Secondary（从节点）**：异步复制 oplog 并重放，保持数据一致；可以处理读请求（视读偏好）；
- **Arbiter（仲裁节点）**：只参与选举投票，不存数据，用于在节点数为偶数时凑多数派。

主节点故障时，剩余节点通过选举（基于 Raft 变体）选出新主，客户端驱动会自动发现新主并重试，典型不可用时间在十几秒量级（与配置和心跳间隔有关）。选举需要**多数派**投票，因此生产环境推荐 3 节点（1 主 + 2 从）或 2 数据节点 + 1 仲裁。

### 7.2 分片（Sharding）

当单机容量与吞吐达到瓶颈时使用分片：

- **Shard（分片节点）**：每个分片通常是一个副本集，真正存数据；
- **Config Server（配置服务器）**：存集群元数据（分片键范围、数据分布），必须是副本集；
- **mongos（路由）**：接收客户端请求，按分片键把请求分发到对应分片并汇总结果。

分片键（Shard Key）的选择是分片集群成败的关键：选得好，数据与查询能均匀分布；选得差会出现热点（所有请求打到同一个分片）以及"scatter-gather"全分片查询。常见原则是：**基数高、分布均匀、且高频查询都带该字段**。4.4 起支持复合分片键、哈希分片与 refineCollectionShardKey（细化分片键），具体能力**以具体版本为准**。

## 八、适用场景与选型对比

**适合 MongoDB**：

- 结构灵活、字段经常变化（内容管理、用户配置、IoT 采集）；
- 需要一次读写完整对象（内嵌文档模型天然合适）；
- 数据量增长快、需要水平扩展；
- 需要地理位置、TTL 过期、文本检索等特定能力。

**不适合 MongoDB**：

- 强事务、强一致的多表关联业务（账务、库存、ERP）；
- 高度规范化的关系模型，查询以多表 JOIN 为主；
- 数据量很小、关系库完全能胜任的场景（引入 MongoDB 只是增加运维成本）；
- 需要复杂 SQL 报表分析（更应考虑数仓/分析型数据库）。

### 8.1 与 Redis、MySQL 的取舍

- **Redis**：内存键值，定位缓存/会话/计数，超大数据量且需要持久化与复杂查询时不如 MongoDB；
- **MySQL**：强一致与事务能力远胜，关系模型成熟；代价是 schema 变更成本高、水平扩展需要中间件；
- **MongoDB**：在"灵活文档 + 水平扩展 + 丰富查询"这个象限里几乎没有对手。

典型组合是：MySQL 存核心交易数据 + Redis 做缓存 + MongoDB 存文档型/日志/画像数据，各取所长。

## 九、常见问题与注意事项

1. **不要把 MongoDB 当成"可以随便写"的数据库**。Schema-less 不等于不需要建模，字段命名、类型一致性、文档大小都要规划。
2. **文档上限 16 MB**。数组无限增长会撑爆文档，应使用"子文档引用"或"按时间分集合"的设计；历史数据用 TTL 或定期归档。
3. **索引不是万能的**。`$regex` 前缀通配、`$where`、大范围 `$in` 等往往无法高效用索引。
4. **查询必须用 `explain()` 验证**。`COLLSCAN`（全集合扫描）在线上是大忌。
5. **写入延迟与写关注**。默认 `w: 1` 在主节点故障时可能丢失未复制的数据；重要业务用 `w: "majority"`。
6. **从节点读有复制延迟**。订单支付后立刻查询可能读不到（读到了旧数据）。
7. **删除不立即释放磁盘**。需要 `compact`、重建集合或重同步。
8. **默认无认证、默认只监听 127.0.0.1**。开放远程访问时必须同时开启认证与防火墙，避免数据被拖库（历史上出现过多起 MongoDB 勒索事件）。
9. **版本与驱动兼容**。服务端升级要确认各语言驱动版本支持；跨大版本升级需遵循官方升级路径。
10. **参数以具体版本为准**。默认参数（如 oplog 大小、WiredTiger 缓存公式、事务限制）随版本变化，落地前请核对对应版本文档。

## 十、小结

MongoDB 的核心可以归结为四点：**文档模型**（BSON + 内嵌，用对象思维建模）、**单文档原子性**（配合内嵌设计可减少事务需求）、**副本集**（自动故障转移实现高可用）、**分片**（原生的水平扩展）。它的查询表达力（条件查询、索引、聚合管道）让它比一般 NoSQL 更"像数据库"，而它的灵活与扩展性又比关系库更适应变化。

用好 MongoDB 的关键是**建模**：先问"我的业务对象长什么样、怎么整体读写"，再决定内嵌还是引用、要不要索引、要不要分片。选型上则记住边界——需要强事务与复杂关联时，关系型数据库仍然是更稳妥的选择；MongoDB 的价值在于它把"灵活结构"与"大规模扩展"这两件事做得足够好。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-introduction-2.md)
- [elasticsearch-介绍](elasticsearch-introduction.md)
- [elasticsearch-安装](elasticsearch-install.md)
- [mongodb-安装](mongodb-install.md)
- [rabbitmq-介绍](rabbitmq-introduction.md)
