---
title: redis<降低内存占用>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<降低内存占用>

redis<降低内存占用>

## 一、背景：为什么 Redis 要省内存

Redis 是基于内存的键值数据库，内存既是它高性能的来源，也是它最主要的成本项。数据量一上来，内存开销直接决定服务器数量与费用，因此「降低内存占用」是 Redis 使用中绕不开的话题。省内存的价值主要体现在三方面：

1. **降低成本**：内存价格远高于磁盘，百万级 key 的场景下，几十字节的浪费乘以 key 数量就是 GB 级的差距。
2. **提升性能与容量上限**：内存占用越小，单实例可容纳的数据越多；同时 RDB/AOF 持久化、主从全量同步（PSYNC 需要生成并传输 RDB）的开销都与数据体积正相关。
3. **降低淘汰与碎片风险**：内存接近 `maxmemory` 后会频繁触发淘汰（eviction）或写入失败（`OOM command not allowed`），控制内存能推迟这一天的到来。

总的原则是：**先弄清 Redis 的内存都花在哪里，再针对性压缩**。可以从 `INFO memory` 命令观察：`used_memory` 是 Redis 自身分配器（默认 jemalloc）统计的总量，`used_memory_rss` 是操作系统视角的常驻内存，两者之差反映了内存碎片；`mem_fragmentation_ratio = used_memory_rss / used_memory`，正常略大于 1，明显大于 1.5 说明碎片多，小于 1 说明可能被 swap（此时性能会急剧恶化）。

```bash
127.0.0.1:6379> INFO memory
# Memory
used_memory:853512          # 分配器统计的总用量（数据 + 管理开销）
used_memory_rss:9289728     # 操作系统视角的常驻内存
mem_fragmentation_ratio:10.88  # 该例是空库，rss 被基础开销主导，属正常
maxmemory:0                 # 0 表示不限制，生产应设置上限
```

需要注意一个反直觉的现象：**一个 key 的实际成本远大于 value 本身**。除了 value 内容，还要算上 key 字符串、value 对象头（robj）、字典条目（dictEntry，含两个指针与一个 hash 值，在 64 位系统上约为 24 字节起步）、ziplist/listpack 内部的长度字段、jemalloc 按尺寸类别取整（size class）造成的分配对齐浪费等。一个存了 8 字节字符串的 string key，实测总占用往往在 50~100 字节量级。这也是「聚合小 key、减少 key 总数」之所以是省内存第一原则的根本原因——省的主要不是内容，而是人均摊的固定开销。

## 二、理解内存去哪了：对象系统与编码

Redis 是「内存数据库 + 数据结构实验室」。每个 value 在底层并不是直接存成一个哈希表或跳表，而是先定义了一系列**编码（encoding）**——同一对外接口背后可以有多种内部实现，Redis 会根据数据规模自动在「省内存的紧凑结构」和「高性能结构」之间切换。这是理解省内存技巧的基础。

- **字符串（string）**：底层为简单动态字符串 SDS，SDS 会记录实际长度与已分配长度，预留空间便于追加；对于能表示为整数的字符串还会用整数编码（int）直接存储，不占字符串空间。
- **列表（list）**：早期版本编码为 `ziplist`（元素少且小时）与 `linkedlist`；Redis 3.2 起统一为 `quicklist`（ziplist 组成的双向链表，兼顾两者的优缺点），新版本逐步引入 `listpack` 替代 ziplist（listpack 解决了 ziplist 级联更新的缺陷，元素记录的是自身长度而非前一元素长度）。
- **哈希（hash）**：元素少且值短时用 `ziplist`/`listpack`（连续内存、顺序存储、极省空间），超过阈值后转为 `hashtable`（渐进式 rehash 的字典）。
- **集合（set）**：元素全是整数且数量少时用 `intset`（有序整数数组），否则用 `hashtable`；新版本对普通小集合也引入 `listpack` 编码。
- **有序集合（zset）**：小规模时用 `ziplist`/`listpack`，超过阈值后转为 `skiplist`（跳表 + 哈希表双结构，前者支持按分数范围查询，后者支持 O(1) 查成员）。

理解编码的意义还在于理解「固定开销」在哪里：标准编码下，每个 key 除了 SDS 内容本身，还要付出字典条目、指向 value 的对象指针等管理开销；而紧凑编码（ziplist/listpack）把所有元素顺序塞进一整块连续内存，几乎没有指针和节点结构开销。所以「把零散的小数据聚合进一个紧凑编码的容器」，省掉的主要就是这部分人均摊的管理开销。

「小数据用紧凑编码」正是省内存的第一手段：比如用 hash 存一个对象的多个字段，比每个字段单独存一个 string key 要省得多（后者要为每个 key 付 SDS 头、dictEntry、指针等固定开销）。

## 三、核心手段一：参数调优（小聚合类型阈值）

Redis 提供了一组 `*-max-*-entries` / `*-max-*-value` 配置，控制紧凑编码的触发阈值。超过「元素个数上限」或「单个元素大小上限」才会转成占内存更多的标准结构。以 hash 为例（经典版本配置，Redis 7.x 中 `hash-max-ziplist-*` 仍兼容，同时有 `hash-max-listpack-*` 新配置，以具体版本为准）：

```conf
# hash 的字段数不超过 512 时使用紧凑编码
hash-max-ziplist-entries 512
# 每个字段的 key 和 value 长度都不超过 64 字节时使用紧凑编码
hash-max-ziplist-value 64

# list（quicklist 中每个 ziplist 节点）的类似配置
list-max-ziplist-size -2   # 负数表示按 8KB（-2）等限制节点大小

# set / zset 的类似配置
set-max-intset-entries 512
zset-max-ziplist-entries 128
zset-max-ziplist-value 64
```

**使用要点**：

- 适度调大阈值可以让更多数据停留在紧凑编码状态，显著省内存；但 ziplist/listpack 是顺序存储，查找是 O(N)，阈值过大（比如几万个元素）会拖慢单条命令。一般把 entries 上限控制在几百的量级比较稳妥。
- 配置在 `redis.conf` 中修改，或用 `CONFIG SET hash-max-ziplist-entries 1024` 动态调整；注意**动态调整不会立刻转换已有数据**，已转成 hashtable 的编码不会自动退回（除非删除重写）。
- 用 `OBJECT ENCODING key` 确认某个 key 当前编码；用 `MEMORY USAGE key` 查看单个 key 的内存占用（含管理开销）。

```bash
127.0.0.1:6379> HSET user:1001 name tom age 18 city hangzhou
(integer) 3
127.0.0.1:6379> OBJECT ENCODING user:1001
"ziplist"          # 字段少且值短，使用紧凑编码
127.0.0.1:6379> MEMORY USAGE user:1001
(integer) 112
# 把字段加多或值加长，越过阈值后编码会自动切换：
127.0.0.1:6379> OBJECT ENCODING user:1001
"hashtable"        # 此时的内存占用会明显高于紧凑编码形态
```

## 四、核心手段二：业务侧数据建模

编码调优是「让 Redis 替你省」，数据建模是「从源头少存」，后者收益往往更大。

1. **用 hash 代替多个 string**。把一个对象的多个属性放进同一个 hash，共享 key 前缀、复用一层字典开销。例如 `user:1001:name`、`user:1001:age` 两个 string key，改成 `HSET user:1001 name tom age 18`，通常能省一半以上内存。前提是字段的读写确实按「对象」为单位发生，且总大小保持在紧凑编码阈值内。
2. **控制 key 长度**。key 本身就是 SDS 字符串，`user:profile:1001:detail:info` 这类超长前缀会随 key 数量线性放大。团队内约定合理缩写即可（如 `u:1001:n`），但不要压缩到牺牲可读性。
3. **值也要压缩**。大文本、JSON、图片缩略图等存入前可先 gzip/snappy 压缩（字符串本质是二进制安全的字节数组）；序列化选型上，protobuf/avro 这类二进制格式通常比 JSON 短很多。注意压缩与序列化有 CPU 成本，且客户端要能对应解码。
4. **整数与小集合优先**。纯整数的集合自动用 `intset`，极省空间；能放进一个小 hash 的小对象，不要拆成散装 key。
5. **及时清理与设 TTL**。无过期时间的冷数据会一直占内存；业务允许的 key 都应带上合理的 `EXPIRE`。定期用 `SCAN`（不要用 `KEYS *`，会阻塞）巡检大 key、无用 key，配合 `UNLINK`（异步删除，4.0+）而非 `DEL` 删除大对象，避免删除时阻塞主线程。
6. **谨慎使用大对象**。几万元素的 set、几 MB 的 value 属于「大 key」，既费内存，又在过期删除、迁移、全量同步时制造毛刺，应拆分或改设计。
7. **按生命周期分库分实例**。把「长期保留的配置类数据」和「短生命周期的缓存/会话数据」分到不同实例，短周期实例可以激进地淘汰，长期实例从容规划容量，避免互相拖累。

## 五、其他手段

- **内存碎片整理**：Redis 4.0+ 提供主动碎片整理（activedefrag），`CONFIG SET activedefrag yes` 开启，配合 `active-defrag-ignore-bytes`、`active-defrag-threshold-lower` 等参数控制触发条件；它利用 jemalloc 的分配特性在线搬移数据，会消耗一定 CPU。若版本不支持，可用重启（配合主从切换或滚动重启）的方式归还内存。
- **合理设置 maxmemory 与淘汰策略**：`maxmemory` 限制数据内存上限，配合 `maxmemory-policy`（如 `allkeys-lru`、`volatile-lru`、`allkeys-lfu` 等）决定内存满时如何淘汰。这不会直接「省内存」，但能保证内存被控制在预算内，让缓存行为可预期；对纯缓存场景，`allkeys-lru`/`allkeys-lfu` 配合「所有 key 都可淘汰」是常见组合，而对「既当缓存又当存储」的混合实例要谨慎，避免存储类 key 被误淘汰。
- **压缩列表内元素尽量短**：阈值调大后，如果实际值都很长，编码会立刻退化为 hashtable，反而白白失去紧凑编码机会——调参要结合真实数据分布。
- **分片与集群**：单实例内存太大（如超过 10GB 级）会带来持久化、同步、故障恢复的漫长耗时，按业务拆实例/分片，让每个实例保持「小而快」，也是一种广义的内存优化。
- **32 位实例（仅小容量场景）**：指针减半，同等数据可省不少内存，但可用内存上限 4GB 左右，只适合单机内存可控的小规模用途，一般不建议。

## 六、一个前后对比的实战示例

假设业务原先把用户的每个属性都存成独立 string key（`u:1001:name`、`u:1001:age`、`u:1001:city` …，每人 6 个 key），一千万用户就是六千万个 key。改造为「每人一个 hash」后验证效果：

```bash
# 改造前：抽查一个用户的总占用（逐 key 求和）
127.0.0.1:6379> MEMORY USAGE u:1001:name
(integer) 56
# ……6 个 key 相加约 300+ 字节

# 改造后：合并成一个 hash
127.0.0.1:6379> HSET h:1001 name tom age 18 city hz vip 1 reg 20240101
(integer) 6
127.0.0.1:6379> OBJECT ENCODING h:1001
"ziplist"
127.0.0.1:6379> MEMORY USAGE h:1001
(integer) 156     # 约为改造前的一半，且 key 总量降为 1/6

# 全量迁移后整体核对
127.0.0.1:6379> INFO memory
# used_memory 与迁移前相比明显下降，再用 dbsize 确认 key 数量符合预期
```

按这个量级推算，改造可以节省数 GB 到数十 GB 内存。实际收益与字段长度、紧凑编码阈值有关，上线前先在预发环境抽样验证。

## 七、常见问题与注意事项

1. **为什么明明数据不大，`used_memory` 却很高？** 除了数据本身，还有客户端输出缓冲区、复制缓冲区、Lua 缓存等管理开销；碎片率 `mem_fragmentation_ratio` 高也是常见原因。用 `INFO memory`、`MEMORY STATS` 分项排查。
2. **`used_memory_rss` 远大于 `used_memory`**：典型的碎片问题或写入峰值后未释放。先看碎片率，再决定是否开 activedefrag 或重启。
3. **调整了 `*-max-*-entries` 但内存没变化**：该配置只影响新写入/转换的数据，存量数据需要删除重建（或 `HGETALL` 后删除再用新编码 `HMSET` 写回）才会应用新编码。
4. **把阈值调到极大后变慢**：ziplist/listpack 的查找和插入是 O(N)，元素多了之后 `HGETALL`、`LRANGE` 等命令耗时线性增长，甚至引发主线程阻塞。省内存不能牺牲延迟。
5. **怎么找出大 key**：用 `redis-cli --bigkeys` 做低风险抽样扫描（生产建议在从库执行），或用 4.0+ 的 `MEMORY USAGE` 对可疑前缀逐一测量；发现大 key 后优先做拆分。
6. **过期 key 不等于立即释放**：惰性删除 + 定期抽样删除的组合意味着过期 key 可能滞留一段时间；大规模写后立刻查看内存可能偏高，属正常现象。
7. **版本差异**：Redis 7.0 起逐步用 listpack 取代 ziplist 作为紧凑编码（如小 hash、小 zset），部分旧参数名变化或新增（如 `hash-max-listpack-*`），生产环境调整前请以所用版本文档为准。

## 八、一条可以落地的检查清单

把上面的内容浓缩成一份「内存体检」清单，按顺序过一遍即可覆盖绝大多数场景：

1. `INFO memory`：记录 `used_memory`、`mem_fragmentation_ratio` 基线；碎片率 > 1.5 先处理碎片。
2. `DBSIZE` 与 key 平均占用（`used_memory / dbsize`）：平均占用超过几百字节而业务对象很小时，大概率是「散装小 key 过多」，优先做 hash 聚合改造。
3. `redis-cli --bigkeys`：找出大 key，逐个评估拆分。
4. `CONFIG GET *max-*`：确认各紧凑编码阈值是否与业务对象大小匹配；确认 `maxmemory` 与 `maxmemory-policy` 已按容量规划设置。
5. TTL 覆盖率：抽样检查业务前缀的 key 是否都设置了过期时间（可结合 `SCAN` 统计带 TTL 的比例）。
6. 每次调参前后各取一次 `INFO memory` 快照对比，确认收益、观察 `INFO stats` 中延迟指标未恶化。

## 九、小结

降低 Redis 内存占用是一套组合拳，优先级大致为：

1. 从业务建模入手——合并小对象为 hash、缩短 key、值压缩、设置 TTL；
2. 再做参数调优——适度调大紧凑编码阈值，用 `OBJECT ENCODING`、`MEMORY USAGE` 验证效果；
3. 最后治理内存面——控制碎片（activedefrag）、设置 `maxmemory` 与淘汰策略、及时清理大 key；
4. 数据量真正大时，用拆分实例/集群分片控制单实例体积。

每一步都用 `INFO memory` 前后对比验证，避免凭感觉调参。记住两个约束：紧凑编码牺牲的是查询效率，压缩/序列化牺牲的是 CPU，省内存永远是三者之间的平衡。

## 相关笔记

- [redis-redis 命令](redis-redis%20%E5%91%BD%E4%BB%A4.md)
- [redis-redis 的 lua 脚本编程](redis-redis%20%E7%9A%84%20lua%20%E8%84%9A%E6%9C%AC%E7%BC%96%E7%A8%8B.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-%E4%BB%8B%E7%BB%8D.md)
- [redis-使用 redis 构建 web 应用](redis-%E4%BD%BF%E7%94%A8%20redis%20%E6%9E%84%E5%BB%BA%20web%20%E5%BA%94%E7%94%A8.md)
