---
title: redis<数据结构>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<数据结构>

> **一句话**：五种逻辑类型决定「能用哪些命令」，内部编码决定「占多少内存、跑多快」——选类型看访问模式，估内存看编码。

redis<数据结构>

Redis 的五种基础数据结构：**string（字符串）**、**list（列表）**、**set（集合）**、**hash（哈希）**、**zset（有序集合）**。

这五种类型是 Redis 对外暴露的「逻辑类型」，是 `TYPE` 命令能看到的名字。在它们之下，Redis 对每个 key 还会根据数据规模自动选择一种**内部编码（encoding）**，编码决定了同一个逻辑类型在内存里到底长什么样。理解「逻辑类型 + 内部编码」这两层，是写出高性能、省内存的 Redis 应用的基础。

> 版本提醒：Redis 的内部编码和对应的配置项在 3.2、4.0、5.0、6.2、7.x 之间有过多次调整（例如 list 在 3.2 引入 quicklist、ziplist 在 7.0 逐步被 listpack 取代）。下文涉及具体编码和配置项名称的地方均已标注，**以具体版本为准**，可用 `OBJECT ENCODING key` 在自己的实例上确认。

## 1. 整体认知：key 与 value

### 1.1 key

- key 是**二进制安全**的字符串，最大长度 512 MB。
- key **区分大小写**，`user:1` 与 `USER:1` 是两个不同的 key。
- 推荐命名约定：`业务前缀:实体类型:实体ID[:属性]`，例如 `mall:user:1001:profile`、`mall:order:20261214:*`。用冒号分层便于用 `SCAN MATCH` 批量查找，也便于按前缀做统计和清理。
- key 不宜过长（浪费内存、降低哈希效率），也不宜过短（语义不清），一般控制在几十字节以内。

### 1.2 value 与类型

每个 key 只能对应**一种**类型。类型在第一次写入时确定：

```bash
127.0.0.1:6379> set foo bar
OK
127.0.0.1:6379> type foo
string
127.0.0.1:6379> lpush foo x
(error) WRONGTYPE Operation against a key holding the wrong kind of value
```

但是「一个 key 只能有一种类型」不等于「不能换类型」——`SET` 一个已经是 list 的 key，会把整个 list 丢弃并替换成 string。这一特性很容易造成误删，使用时要注意。

### 1.3 查看内部编码

```bash
127.0.0.1:6379> set num 123
OK
127.0.0.1:6379> object encoding num
"int"
127.0.0.1:6379> set short "hello"
OK
127.0.0.1:6379> object encoding short
"embstr"
127.0.0.1:6379> object refcount num
(integer) 1
127.0.0.1:6379> object idletime num
(integer) 12
```

- `OBJECT ENCODING key`：查看当前内部编码。
- `OBJECT REFCOUNT key`：引用计数（与整数共享对象池有关）。
- `OBJECT IDLETIME key`：key 的空闲秒数（需注意该命令会影响 LRU 统计，生产环境慎用）。

```text
Redis 的「两层模型」：逻辑类型（对外） / 内部编码（对内）

  客户端看到的 TYPE                    Redis 内存里的真实结构
  ─────────────────                    ───────────────────────
  string  ─────────────────────────>  int / embstr / raw
  list    ─────────────────────────>  quicklist（节点内 listpack/ziplist）
  set     ─────────────────────────>  intset / listpack / hashtable
  hash    ─────────────────────────>  listpack(ziplist) / hashtable
  zset    ─────────────────────────>  listpack(ziplist) / skiplist + hashtable

  编码由「数据规模 + 配置阈值」决定，且随写入动态变化：
    小 ──> 紧凑编码（省内存、查找慢）
    大 ──> 指针结构（费内存、查找快）
```

图解说明：

- `TYPE` 返回的是**逻辑类型**，只说明「能用哪一类命令」，不代表内存布局。
- 同一个逻辑类型在不同规模下内存占用可以相差数倍，所以**性能问题的根因常常在编码层**。
- 编码转换大多**单向不可逆**（紧凑 → 指针），数据量在阈值附近波动时，会永久停留在大编码上。
- 排查时用 `OBJECT ENCODING` 看现状，用 `MEMORY USAGE` 看实际开销，两个命令配合才有意义。

## 2. string（字符串）

### 2.1 是什么

string 是最基础、最常用的类型：一个 key 对应一个字节序列。

关键性质：

- **二进制安全**：可以存任意字节，包括图片、序列化后的 Protobuf、JSON 文本，不做任何编码转换。
- **最大 512 MB**。
- 内部有三种编码：
  - `int`：值是一个可以用 `long` 表示的整数时，直接用整数存储，不占 SDS 空间。
  - `embstr`：字符串长度较短（通常 ≤ 44 字节，具体阈值与版本相关）时，Redis 对象头和 SDS 连续分配，**只需一次内存分配**，释放也只需一次。
  - `raw`：较长的字符串，Redis 对象头与 SDS 分开分配，需要两次内存分配。

  数值操作会改变编码：`SET n 123` 存成 `int`，`APPEND n "4"` 之后变成 `raw`；反之 `SET big "12345678901234567890123"` 超出 `long` 范围也会是 `raw`。

```text
string 三种编码的内存布局

int（值可用 long 表示）—— 不分配 SDS，最省
  ┌──────────────┬─────────────────┐
  │ redisObject  │ ptr = 1234567   │  ptr 直接存整数，不指向内存
  └──────────────┴─────────────────┘

embstr（短字符串）—— 对象头 + SDS 连续分配，一次 malloc
  ┌──────────────┬──────────┬──────────┬────────┬─────────┐
  │ redisObject  │ SDS 头   │ len/cap  │  字节  │  '\0'   │
  └──────────────┴──────────┴──────────┴────────┴─────────┘
   ^ 同一块连续内存，释放也只需一次

raw（长字符串）—— 对象头与 SDS 分开分配，两次 malloc
  ┌──────────────┐        ┌──────────┬──────────┬───────────┐
  │ redisObject  │──ptr──>│ SDS 头   │ len/cap  │ 大量字节   │
  └──────────────┘        └──────────┴──────────┴───────────┘
   ^ 两块独立内存，多一次指针跳转，也多一次分配/释放

SDS 相比 C 字符串的好处：
  - 头部记录 len，取长度 O(1)（C 字符串要 strlen）
  - 预留 cap，APPEND 时不一定重新分配
  - 二进制安全（按 len 判断结尾，可存 \0）
```

图解说明：

- `int` 编码连 SDS 都不分配，整数直接塞在指针字段里，是最省的形态，也因此有整数共享对象池的优化。
- `embstr` 只适用于短字符串：一次分配、一次释放，但长度超过阈值就必须退化成 `raw`。
- `raw` 多一次间接寻址与一次内存分配，长字符串读写成本主要来自内存拷贝而非结构本身。
- SDS 的 `len`/`cap` 字段是 Redis 高频字符串操作不反复 `strlen`、不反复 `realloc` 的关键。

### 2.2 核心命令

| 类别 | 命令 | 说明 |
| --- | --- | --- |
| 写入 | `SET key value [NX\|XX] [EX s\|PX ms] [GET] [KEEPTTL]` | 最常用的写入命令，支持条件与过期 |
| 读取 | `GET key` | 取值，不存在返回 `nil` |
| 批量 | `MSET` / `MGET` / `MSETNX` | 一次往返读写多个 key |
| 计数 | `INCR` / `DECR` / `INCRBY` / `DECRBY` / `INCRBYFLOAT` | 原子数值增减 |
| 追加 | `APPEND key value` | 尾部追加，返回新长度 |
| 截取 | `GETRANGE key start end` | 取子串（旧别名 `SUBSTR`） |
| 覆盖 | `SETRANGE key offset value` | 按偏移覆盖 |
| 长度 | `STRLEN key` | 字节长度 |
| 位操作 | `SETBIT` / `GETBIT` / `BITCOUNT` / `BITOP` / `BITPOS` | 位图运算 |
| 过期 | `SETEX` / `PSETEX` / `GETSET` / `GETDEL` / `GETEX` | 组合操作 |

### 2.3 典型示例

**（1）普通缓存**

```bash
# 从数据库查出的用户信息序列化后写入缓存，30 分钟过期
127.0.0.1:6379> set user:1001:json '{"id":1001,"name":"张三","city":"Beijing"}' ex 1800
OK
127.0.0.1:6379> ttl user:1001:json
(integer) 1799
127.0.0.1:6379> get user:1001:json
"{\"id\":1001,\"name\":\"张三\",\"city\":\"Beijing\"}"
```

注意返回值是带转义的字符串——Redis 不理解 JSON，它只是原样存取字节。解析由客户端完成。

**（2）计数器**

```bash
127.0.0.1:6379> incr article:9527:views
(integer) 1
127.0.0.1:6379> incrby article:9527:views 99
(integer) 100
127.0.0.1:6379> incr article:9527:likes
(integer) 1
```

`INCR` 是**原子**的：即使上百个客户端同时 `INCR`，结果也不会少算。这是 Redis 做计数器的根基。

**（3）分布式锁（正确写法）**

```bash
# 加锁：只有 key 不存在才写入，并设置 30 秒自动过期（原子完成）
127.0.0.1:6379> set lock:order:20261214001 "c7f3a9e2" nx ex 30
OK
```

解锁**不能**简单 `DEL`，否则可能误删别人持有的锁。正确做法是用 Lua 脚本先比对 value：

```lua
-- unlock.lua：只有当 value 与自己持有的 token 一致时才删除
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```

```bash
redis-cli --eval unlock.lua lock:order:20261214001 , c7f3a9e2
```

注意：这是一把「尽力而为」的锁（依赖过期时间兜底），不是严格意义上带 fencing token 的锁。业务上如果不能容忍极端情况下的并发，仍需要在数据库层加唯一约束或版本号做最终兜底。

**（4）位图（bitmap）**

string 的位操作可以把一个 key 当成位数组使用，非常省内存：

```bash
# 记录用户 1001 在 2026-12-14 是否签到（偏移量 = 用户 ID）
127.0.0.1:6379> setbit sign:20261214 1001 1
(integer) 0
127.0.0.1:6379> getbit sign:20261214 1001
(integer) 1
127.0.0.1:6379> bitcount sign:20261214
(integer) 1

# 统计连续 7 天都签到的用户数（位与运算）
127.0.0.1:6379> bitop and sign:week sign:20261214 sign:20261213 sign:20261212
(integer) 126
127.0.0.1:6379> bitcount sign:week
(integer) 1532
```

`BITCOUNT` 的时间复杂度与字符串长度相关（Redis 对位图有按字长优化的统计），比把用户 ID 塞进 set 要省得多——100 万个用户的签到状态用 bitmap 只需要约 125 KB。

**（5）数值范围与溢出**

```bash
127.0.0.1:6379> set big 9223372036854775807
OK
127.0.0.1:6379> incr big
(error) ERR increment or decrement would overflow
```

`INCR` 系列操作的是 64 位有符号整数，超出范围会报错。`INCRBYFLOAT` 用双精度浮点，有精度损失，**不要用于金额**。

### 2.4 适用场景与注意事项

- 适用：缓存对象、计数器、分布式锁、位图、限流窗口、简单配置项。
- 不适用：需要按字段读写的对象（用 hash）、需要范围查询（用 zset）、需要去重集合（用 set）。
- `SET` 覆盖已有 key 是**无提示**的。
- `GETRANGE` 按**字节**切分，对 UTF-8 中文会切出半个字符。
- 大字符串（几十 MB）读写会阻塞主线程，缓存对象要控制体积。

## 3. list（列表）

### 3.1 是什么

list 是**有序、可重复**的字符串序列，支持从两端插入和弹出。

内部编码的演进：

- Redis 3.2 之前：小列表用 `ziplist`（连续内存的紧凑结构），大列表用双向链表 `linkedlist`。
- Redis 3.2 起：统一使用 **`quicklist`**——一个双向链表，**每个节点内部是一段 ziplist**，兼顾链表的两端 O(1) 操作与 ziplist 的内存紧凑性。
- Redis 7.0 起：ziplist 逐步被 `listpack` 取代（listpack 修复了 ziplist 的连锁更新问题），quicklist 节点内部改用 listpack。

因此，list 既是「队列」也是「栈」：从哪一端推入、从哪一端弹出，决定了它的行为。

```text
quicklist：双向链表 + 每节点一段 listpack/ziplist

  head                                                  tail
   ┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐
   │node A│<───>│node B│<───>│node C│<───>│node D│
   └──────┘     └──────┘     └──────┘     └──────┘
      │            │            │            │
      v            v            v            v
   ┌────────┐ ┌────────┐ ┌──────────┐ ┌────────┐
   │ [a][b] │ │ [c][d] │ │[e][f][g] │ │  [h]   │
   └────────┘ └────────┘ └──────────┘ └────────┘
    节点内部：连续内存的紧凑数组（顺序查找，省内存）

  LPUSH/RPOP 在 head 一端 O(1)       RPUSH/LPOP 在 tail 一端 O(1)
  中间元素：先定位节点（走链表），再在节点内顺序扫 → O(N)

为什么不用纯链表？
  纯链表每个元素都要一个 prev/next 指针 + 一次 malloc，
  小元素场景下指针开销远大于数据本身 → 内存碎片严重。
为什么不用纯紧凑数组？
  节点大小有上限，超过就得整体 realloc，
  两端插入弹出是 O(N) 搬移。
quicklist 取两者之长：节点内紧凑、节点间链表。
```

图解说明：

- quicklist 把「链表的 O(1) 两端操作」和「紧凑数组的低内存开销」拼在一起，是典型的折中设计。
- 节点数量由节点大小阈值控制：节点太大则插入搬移成本高，太小则退化成链表、指针开销大。
- 随机访问（`LINDEX`）要先走链表再在节点内顺序扫描，所以是 O(N)——这也是 list 不适合下标随机读的原因。
- ziplist 存在「连锁更新」缺陷（一个小元素变长会引发后面所有元素的重分配），所以新版本改用 listpack。

### 3.2 核心命令

| 类别 | 命令 | 说明 |
| --- | --- | --- |
| 推入 | `LPUSH` / `RPUSH` | 从左/右侧推入，返回新长度 |
| 弹出 | `LPOP` / `RPOP` | 从左/右侧弹出，返回元素 |
| 阻塞 | `BLPOP` / `BRPOP` / `BLMOVE` | 列表空时阻塞等待 |
| 转移 | `RPOPLPUSH` / `LMOVE` | 原子地从一个列表移到另一个 |
| 查询 | `LRANGE` / `LINDEX` / `LLEN` | 范围查询、下标取值、长度 |
| 修改 | `LSET` / `LREM` / `LINSERT` | 赋值、按值删除、插入 |
| 截断 | `LTRIM` | 只保留指定区间 |

### 3.3 典型示例

**（1）最近 N 条记录（定长列表）**

```bash
127.0.0.1:6379> lpush user:1001:recent "order:9001"
(integer) 1
127.0.0.1:6379> lpush user:1001:recent "order:9002"
(integer) 2
127.0.0.1:6379> lpush user:1001:recent "order:9003"
(integer) 3
# 只保留最新的 2 条
127.0.0.1:6379> ltrim user:1001:recent 0 1
OK
127.0.0.1:6379> lrange user:1001:recent 0 -1
1) "order:9003"
2) "order:9002"
```

`LPUSH` + `LTRIM` 是实现「最近浏览」「最近 N 条动态」的标准套路。

**（2）简单消息队列**

```bash
# 生产者
127.0.0.1:6379> rpush queue:mail "to:a@example.com" "to:b@example.com"
(integer) 2

# 消费者（阻塞等待，0 表示永久阻塞）
127.0.0.1:6379> blpop queue:mail 0
1) "queue:mail"
2) "to:a@example.com"
```

**（3）可靠队列（RPOPLPUSH 模式）**

```bash
# 消费者把任务从 pending 移到 processing
127.0.0.1:6379> rpoplpush queue:pending queue:processing
"task-1"
# 处理完成后从 processing 删除
127.0.0.1:6379> lrem queue:processing 1 "task-1"
(integer) 1
```

如果消费者在处理中途崩溃，任务还留在 `processing` 里，可以由巡检任务按超时捞回来重投。这种模式比裸 `BLPOP` 可靠得多，但仍然是「至少一次（at-least-once）」投递，**消费者需要幂等**。

### 3.4 适用场景与注意事项

- 适用：消息队列、任务队列、最新动态、栈/队列、时间线（timeline）。
- **随机访问很慢**：`LINDEX`、`LRANGE` 的中间位置访问是 O(N)，需要按下标随机访问请用其他结构。
- **分页有陷阱**：`LRANGE key start stop` 的成本是 O(start + count)，深分页会遍历大量元素。
- **阻塞命令会占用客户端连接**：`blocked_clients` 过高要调大 `maxclients`。
- list **没有 ACK 机制**，元素弹出即丢失；需要可靠投递要自己实现确认与重试。
- Redis 5.0 引入了 `stream` 类型，提供了消费者组、消息确认（ACK）、消息回溯等能力，**需要真正消息队列语义时优先考虑 stream**。

## 4. set（集合）

### 4.1 是什么

set 是**无序、不重复**的字符串集合。

内部编码：

- 元素**全是整数**且数量不超过 `set-max-intset-entries` 阈值时，用 `intset`（一个有序整数数组，二分查找，极其省内存）。
- 否则用 `hashtable`（哈希表）。
- Redis 7.2 起引入了 `listpack` 编码用于小集合，阈值配置项名称随之变化（以具体版本为准）。

哈希表实现带来 O(1) 的成员判断与增删，但**不保证任何顺序**——`SMEMBERS` 的返回顺序每次可能不同，不要依赖它。

```text
set 的两种典型编码

intset（全是整数 + 数量少）—— 一个有序整数数组
  ┌────────────────────────────────────────────┐
  │ 编码 | 长度 | 元素大小 |  3 | 17 | 42 | 99 │
  └────────────────────────────────────────────┘
   查找：二分 O(log N)   插入：二分定位 + 搬移 O(N)
   优点：没有指针开销，极省内存；所有元素同宽
   局限：只能存整数，且元素越多搬移越贵

hashtable（通用）—— 数组 + 链表/开放寻址
  bucket 0 ──> [ "alice" ] ──> [ "bob" ]
  bucket 1 ──> [ "carol" ]
  bucket 2 ──> (空)
  bucket 3 ──> [ "dave" ] ──> [ "erin" ]
  ...
   查找：hash(key) 定位 bucket → O(1)（平均）
   扩容：rehash（渐进式），期间会有内存翻倍瞬间
   注意：bucket 顺序由哈希值决定 → 遍历顺序不可预期
```

图解说明：

- `intset` 之所以省，是因为省掉了每个元素的指针和 `sds` 头，只保留定长整数。
- 从 `intset` 转成 `hashtable` 的触发条件有两个：元素数量超过阈值，或者**混入了非整数成员**。
- 哈希表的遍历顺序取决于哈希值与 bucket 布局，所以 `SMEMBERS` 的返回顺序永远不要依赖。
- 哈希表扩容需要 rehash，期间内存会短时上涨——这是「写多读少场景内存抖动」的一个隐蔽来源。

### 4.2 核心命令

| 类别 | 命令 | 说明 |
| --- | --- | --- |
| 增删 | `SADD` / `SREM` / `SMOVE` | 返回实际生效的成员数 |
| 判断 | `SISMEMBER` / `SMISMEMBER` | O(1) 成员判断 |
| 统计 | `SCARD` | 基数，O(1) |
| 取值 | `SMEMBERS` / `SRANDMEMBER` / `SPOP` | 全量、随机取、随机弹出 |
| 集合运算 | `SINTER` / `SUNION` / `SDIFF` | 交、并、差 |
| 存储版 | `SINTERSTORE` / `SUNIONSTORE` / `SDIFFSTORE` | 把结果存到新 key |
| 遍历 | `SSCAN cursor MATCH pattern COUNT n` | 增量遍历 |

### 4.3 典型示例

**（1）去重与共同好友**

```bash
127.0.0.1:6379> sadd user:1001:friends 1002 1003 1004
(integer) 3
127.0.0.1:6379> sadd user:1002:friends 1001 1003 1005
(integer) 3

# 共同好友（交集）
127.0.0.1:6379> sinter user:1001:friends user:1002:friends
1) "1003"

# 我关注但对方没关注我（差集，注意顺序）
127.0.0.1:6379> sdiff user:1001:friends user:1002:friends
1) "1002"
2) "1004"

# 缓存交集结果，供后续请求直接读取
127.0.0.1:6379> sinterstore cache:common:1001:1002 user:1001:friends user:1002:friends
(integer) 1
```

`SDIFF` 是有方向的，`SDIFF A B` 表示「在 A 中但不在 B 中」，参数顺序不能交换。

**（2）随机抽奖**

```bash
# 不删除的随机取（可重复抽取）
127.0.0.1:6379> srandmember lottery:20261214 3
1) "user:1008"
2) "user:1003"
3) "user:1015"

# 不重复抽取（弹出的会从集合中移除）
127.0.0.1:6379> spop lottery:20261214 3
1) "user:1008"
2) "user:1003"
3) "user:1015"
```

`SRANDMEMBER key count` 的 `count` 为正时不重复（最多返回集合大小个），为负时**允许重复**并返回 |count| 个，用于「有放回抽样」。

**（3）大数据量下的遍历**

```bash
# 危险：一次返回全部成员
127.0.0.1:6379> smembers user:1001:followers

# 推荐：游标增量遍历
127.0.0.1:6379> sscan user:1001:followers 0 match user:* count 100
1) "120"                # 下一次的游标，0 表示遍历结束
2) 1) "user:1002"
   2) "user:1003"
   ...
```

`SSCAN` 可能返回**重复元素**，客户端需要自己去重；它也**不保证**遍历期间新增的元素一定被返回。

### 4.4 适用场景与注意事项

- 适用：标签、好友关系、去重、随机抽取、集合运算。
- **集合运算很贵**：`SINTER`/`SUNION`/`SDIFF` 最坏是 O(N×M)。对百万级集合做交集会阻塞 Redis 很久，应改用「离线计算 + 结果缓存」或专门的图数据库。
- **`SMEMBERS` 是 O(N)**，大集合上会阻塞并撑爆客户端内存。
- 成员数量过大时（几十万元素），单个 key 会成为「大 key」，影响持久化、删除和迁移。
- 需要「排序 + 去重」请用 zset；需要「估算基数」请用 HyperLogLog（`PFADD`/`PFCOUNT`，标准误差约 0.81%，内存固定 12 KB 左右）。

## 5. hash（哈希）

### 5.1 是什么

hash 是「字段（field）→ 值（value）」的映射表，一个 key 下可以有成百上千个字段。

内部编码：

- 字段数少且字段名/值都很短（未超过 `hash-max-listpack-entries` 与 `hash-max-listpack-value`，旧版本为 `hash-max-ziplist-entries` / `hash-max-ziplist-value`）时，用 `listpack`（旧版本 `ziplist`）——连续内存、顺序查找，极其省内存。
- 超过阈值后自动转成 `hashtable`。

**这个自动转换是单向的**：从小编码转成大编码不可逆，所以数据量「刚好在阈值附近波动」的结构，会在第一次超过阈值后永久占用更多内存。

```text
hash 的紧凑编码（listpack / ziplist）

  ┌──────────────────────────────────────────────────────────┐
  │ 总字节 | 元素数 | name | 张三 | age | 30 | city | Beijing│
  └──────────────────────────────────────────────────────────┘
   一整块连续内存，字段名与值交替存放，靠长度前缀切分
   查找：顺序扫描 O(N)   增删：找到位置后 memmove O(N)
   优点：无指针、无 malloc 碎片，小对象时极省内存
   代价：N 一大就慢；插入删除要搬移后续字节

超过阈值后转成 hashtable

  field ──hash──> bucket ──> [field | value] ──> [field | value]
   查找 O(1)，但每个字段都要 SDS + 哈希表节点开销

编码转换的判定（示意，配置项名与默认值以版本为准）

   字段数 > hash-max-listpack-entries ?  ──┐
   或                                        ├──> 转为 hashtable（不可逆）
   任一 field/value 长度 > hash-max-listpack-value ? ──┘
```

图解说明：

- 紧凑编码把「字段名 + 值」平铺在一块连续内存里，省掉所有指针与独立分配，是小对象省内存的关键。
- 它的代价是**线性扫描**：字段数一多，`HGET` 就比哈希表慢得多，所以阈值不能无限调大。
- 转换是单向的：一旦因为某个长字段或字段数超限转成 `hashtable`，即使随后又缩回去也不会变回紧凑编码。
- 因此「一个 hash 塞一大段 JSON」是典型反模式：既享受不到结构化读写，还提前触发大编码。

### 5.2 核心命令

| 类别 | 命令 | 说明 |
| --- | --- | --- |
| 写入 | `HSET` / `HMSET` / `HSETNX` | 设置一个或多个字段 |
| 读取 | `HGET` / `HMGET` / `HGETALL` / `HSTRLEN` | 取一个、多个、全部字段 |
| 遍历 | `HKEYS` / `HVALS` / `HSCAN` | 字段名、值、增量遍历 |
| 判断/统计 | `HEXISTS` / `HLEN` | O(1) |
| 删除 | `HDEL` | 删除一个或多个字段 |
| 计数 | `HINCRBY` / `HINCRBYFLOAT` | 字段级原子增减 |
| 随机 | `HRANDFIELD` | 随机取字段（Redis 6.2+） |

### 5.3 典型示例

**（1）存储对象属性**

```bash
127.0.0.1:6379> hset user:1001 name "张三" age 30 city "Beijing"
(integer) 3
127.0.0.1:6379> hmget user:1001 name city
1) "张三"
2) "Beijing"
127.0.0.1:6379> hgetall user:1001
1) "name"
2) "张三"
3) "age"
4) "30"
5) "city"
6) "Beijing"
```

`HGETALL` 返回的是**扁平数组**（字段名、值交替），顺序不保证。客户端通常转成字典：

```python
import redis
r = redis.Redis(decode_responses=True)
user = r.hgetall("user:1001")
# {'name': '张三', 'age': '30', 'city': 'Beijing'}
print(user["age"])          # 注意：值永远是字符串
```

**所有值都是字符串**，数字需要客户端自己 `int()` 转换。

**（2）字段级计数器**

```bash
127.0.0.1:6379> hincrby post:9527:stats views 1
(integer) 1
127.0.0.1:6379> hincrby post:9527:stats views 99
(integer) 100
127.0.0.1:6379> hincrby post:9527:stats likes 1
(integer) 1
```

对比「每个指标一个 string key」的做法（`post:9527:views`、`post:9527:likes`），hash 把一个对象的所有指标聚在一个 key 下：

- 整体过期方便（`EXPIRE post:9527:stats 86400`）。
- 字段数少时内存更省（紧凑编码）。
- 一次 `HMGET` 取齐多个指标。

**（3）购物车**

```bash
# 商品 ID 作为 field，数量作为 value
127.0.0.1:6379> hset cart:1001 sku:2001 2 sku:2002 1
(integer) 2
127.0.0.1:6379> hincrby cart:1001 sku:2001 1
(integer) 3
127.0.0.1:6379> hdel cart:1001 sku:2002
(integer) 1
127.0.0.1:6379> hgetall cart:1001
1) "sku:2001"
2) "3"
```

### 5.4 适用场景与注意事项

- 适用：对象存储、购物车、字段级计数器、配置映射。
- **字段数不能太多**：单个 hash 的字段数达到数万以上时，`HGETALL`/`HKEYS`/`HVALS` 会明显阻塞。字段数特别大（几十万）应拆分成多个 key（按用户/时间分片）。
- **紧凑编码有阈值**：字段名和值都短、字段数少时才省内存。把一个 JSON 字符串塞进 hash 的某个 field，等于放弃了 hash 的结构化优势。
- **`HMSET` 已被 `HSET` 多字段形式取代**（Redis 4.0+），后者返回新增字段数，信息量更大。
- **不支持按字段过期**（Redis 7.4 引入了 hash field 级别的 TTL，命令为 `HEXPIRE` 等，是否可用以具体版本为准）。
- Redis 7.4 之前的版本，hash 的过期只能作用于整个 key。

## 6. zset（有序集合）

### 6.1 是什么

zset（sorted set）是 set 的有序版本：每个成员（member）关联一个**分值（score）**，集合按 score 排序。

关键性质：

- **成员唯一**，分值可以重复。
- score 是 **64 位双精度浮点数**，排序按数值比较；整数 score 在内部会用整数编码。
- 成员按 score 升序排列，score 相同则按**成员的字典序**排列。

内部编码：

- 元素少且 member 短（未超过 `zset-max-listpack-entries` / `zset-max-listpack-value`，旧版本为 `zset-max-ziplist-*`）时用 `listpack`（旧为 `ziplist`）。
- 超过阈值用 **`skiplist`（跳表）+ `hashtable`** 的组合：跳表支持 O(log N) 的范围查询，hashtable 支持 O(1) 的按成员查 score。两者指向同一份 member 数据，内存上会有一份重复指针。

> Redis 7.0 起，`skiplist` 编码中还引入了 listpack 用于更小的数据结构优化（内部细节以版本为准）。

```text
skiplist（跳表）—— 多层有序链表，每层跳跃更大

  L4:  [head] ────────────────────────────────> [60] ──────────> nil
  L3:  [head] ───────────> [20] ──────────────> [60] ──────────> nil
  L2:  [head] ──> [10] ──> [20] ──> [30] ─────> [60] ──> [70] ─> nil
  L1:  [head] ──> [10] ──> [20] ──> [30] ──> [45] ──> [60] ──> [70] ──> [85] ──> nil
                    │       │       │       │       │       │        │
                  score   score   score   score   score   score    score
                  成员    成员    成员    成员    成员    成员     成员

  查找 45：从最高层开始，遇到比目标大的就跳到下一层
          L4 head→60(大了,降层) → L3 → 20 → 60(大,降层) → L2 → 30 → 60(大,降层)
          → L1 → 30 → 45 ✔   期望 O(log N)
  插入：先随机生成层数，再修改各层前驱指针（像链表插入）
  范围查询：先定位起点，再沿 L1 顺序往后走 → ZRANGEBYSCORE 很高效

zset 大编码 = skiplist + hashtable 两份索引指向同一批 member
  skiplist   → 按 score 排序、范围查询、排名   O(log N)
  hashtable  → 按 member 查 score             O(1)
  代价：同一份 member 被两个结构引用，内存多一份指针开销
```

图解说明：

- 跳表的本质是「给有序链表加多层快捷通道」，用随机层数换取近似二分查找的效率，实现比红黑树简单得多。
- 范围查询是跳表相对哈希表的最大优势：`ZRANGEBYSCORE` 只要先定位起点，再顺序遍历即可。
- 排名（`ZRANK`）靠每个节点记录的「跨度 span」实现，因此不需要额外遍历。
- 双索引结构让 zset 同时拥有 O(1) 的按成员查分和 O(log N) 的排序能力，代价是内存占用比 set 高。

### 6.2 核心命令

| 类别 | 命令 | 说明 |
| --- | --- | --- |
| 增删 | `ZADD` / `ZREM` / `ZINCRBY` | `ZADD` 支持 `NX/XX/GT/LT/CH/INCR` |
| 查 score | `ZSCORE` / `ZMSCORE` | O(1) / 批量 |
| 查排名 | `ZRANK` / `ZREVRANK` | 升序/降序排名，O(log N) |
| 按排名 | `ZRANGE` / `ZREVRANGE` | 0 为起点，闭区间 |
| 按分值 | `ZRANGEBYSCORE` / `ZCOUNT` | 支持 `(` 开区间、`-inf`/`+inf`、`LIMIT` |
| 统计 | `ZCARD` / `ZLEXCOUNT` | 基数 |
| 弹出 | `ZPOPMIN` / `ZPOPMAX` / `BZPOPMIN` / `BZPOPMAX` | 从两端弹出 |
| 集合运算 | `ZUNIONSTORE` / `ZINTERSTORE` / `ZDIFFSTORE` | 支持 `WEIGHTS`、`AGGREGATE` |
| 遍历 | `ZSCAN` | 增量遍历 |

### 6.3 典型示例

**（1）排行榜**

```bash
# 添加成员（分数可更新）
127.0.0.1:6379> zadd game:rank 1200 "player:A"
(integer) 1
127.0.0.1:6379> zadd game:rank 980 "player:B" 1500 "player:C"
(integer) 2
127.0.0.1:6379> zincrby game:rank 50 "player:B"
"1030"

# Top 10（降序）
127.0.0.1:6379> zrevrange game:rank 0 9 withscores
1) "player:C"
2) "1500"
3) "player:A"
4) "1200"
5) "player:B"
6) "1030"

# 某玩家排名（从 0 开始计数）
127.0.0.1:6379> zrevrank game:rank "player:A"
(integer) 1
```

**（2）延迟任务队列**

score 存「到期时间戳」，用 `ZRANGEBYSCORE` 取到期任务：

```bash
127.0.0.1:6379> zadd delay:queue 1731571200 "order:cancel:9001"
(integer) 1
127.0.0.1:6379> zadd delay:queue 1731574800 "order:cancel:9002"
(integer) 1

# 取出当前时间点之前到期的任务
127.0.0.1:6379> zrangebyscore delay:queue -inf 1731572000 withscores
1) "order:cancel:9001"
2) "1731571200"

# 处理完后删除
127.0.0.1:6379> zrem delay:queue "order:cancel:9001"
(integer) 1
```

多个消费者同时取任务时，需要保证「取 + 删」的原子性，通常用 Lua 脚本：

```lua
-- 取一个到期任务并原子删除
local jobs = redis.call('zrangebyscore', KEYS[1], '-inf', ARGV[1], 'LIMIT', 0, 1)
if #jobs > 0 then
    redis.call('zrem', KEYS[1], jobs[1])
    return jobs[1]
end
return nil
```

**（3）滑动窗口限流**

```bash
# 用时间戳作为 score，member 为唯一请求 ID
127.0.0.1:6379> zadd rate:user:1001 1731571200 "req-1"
(integer) 1
# 移除窗口外的记录
127.0.0.1:6379> zremrangebyscore rate:user:1001 -inf 1731570600
(integer) 0
# 统计窗口内请求数
127.0.0.1:6379> zcard rate:user:1001
(integer) 1
```

同样建议把这三条命令放进一个 Lua 脚本里做原子执行。

**（4）带权重的时间线聚合**

```bash
# ZUNIONSTORE 可以把多个排行榜按权重合并
127.0.0.1:6379> zunionstore rank:total 2 game:rank:week game:rank:month weights 1 0.5
(integer) 3
```

### 6.4 适用场景与注意事项

- 适用：排行榜、延迟队列、滑动窗口限流、带权重的排序聚合、时间线排序。
- **score 是浮点数**：金额、积分等需要精确计算的场景要小心精度问题。
- **浮点 score 的相等判断不可靠**：`ZADD` 用 `ZINCRBY` 累加小数会累积误差。
- **按排名分页有成本**：与 list 类似，`ZRANGE` 的成本与 skip 长度相关，深分页同样昂贵。
- **`ZRANGEBYSCORE` 的区间语义**：`(` 表示开区间，`-inf`/`+inf` 表示无穷，`WITHSCORES` 会把 score 一并返回。
- **Redis 6.2 起 `ZRANGE` 被统一**：`ZRANGE key min max BYSCORE|BYLEX|REV|LIMIT` 可以替代 `ZRANGEBYSCORE`、`ZREVRANGE` 等一系列命令，新代码可考虑统一使用（以具体版本为准）。

## 7. 五种类型的选型对照

| 需求 | 推荐类型 | 理由 |
| --- | --- | --- |
| 缓存一个对象/一段文本 | string | 简单直接，可设过期 |
| 缓存一个有多个属性的对象 | hash | 字段级读写，整体过期 |
| 计数器 | string（`INCR`） | 原子增减 |
| 字段级计数器 | hash（`HINCRBY`） | 聚在一个 key 下 |
| 消息队列/任务队列 | list（+ 可靠队列模式）或 stream | list 简单，stream 有 ACK 与消费者组 |
| 最近 N 条记录 | list（`LPUSH`+`LTRIM`） | 定长易控 |
| 去重、标签、好友关系 | set | 成员唯一 + 集合运算 |
| 估算海量去重基数 | HyperLogLog（`PFADD`/`PFCOUNT`） | 固定内存，标准误差约 0.81% |
| 排行榜、排序 | zset | 按 score 排序 |
| 延迟任务、滑动窗口 | zset | score 存时间戳 |
| 签到统计、位标记 | string 的位操作（bitmap） | 极省内存 |
| 地理位置附近查询 | Geo（`GEOADD`/`GEOSEARCH`） | 底层基于 zset |
| 消息流、消费者组 | stream | 支持 ACK、回溯、多消费者 |

```mermaid
mindmap
  root((按访问模式选类型))
    单值读写
      缓存文本/对象: string
      计数器: string INCR
      位标记/签到: bitmap
      估算基数: HyperLogLog
    结构化对象
      字段级读写: hash
      整体过期: hash
    顺序数据
      两端进出队列: list
      最近 N 条: list LPUSH+LTRIM
      需要 ACK/回溯: stream
    去重与关系
      成员唯一: set
      交并差: set
      随机抽取: set
    排序与范围
      排行榜: zset
      延迟队列: zset 存时间戳
      滑动窗口限流: zset
      地理位置: Geo 底层 zset
```

图解说明：

- 选型的第一原则是**按访问模式选**，而不是按「数据长什么样」选——同一个对象用 string 存 JSON 还是 hash 存字段，取决于是否需要按字段读写。
- 需要「顺序」就落到 list / zset / stream，需要「去重」就落到 set，需要「字段」就落到 hash。
- bitmap、HyperLogLog、Geo 都是**建立在基础类型上的能力**（bitmap 基于 string，Geo 基于 zset），不是独立类型。
- 一旦需要 ACK、消费组、消息回溯，就不要用 list 硬撑，直接上 stream。

## 8. 常见问题与注意事项

### 8.1 大 key 问题

「大 key」通常指：

- string 值超过几十 MB；
- list/set/zset/hash 的元素数达到数万以上。

危害：

- `DEL`/过期删除会长时间阻塞主线程（应改用 `UNLINK`）。
- `SMEMBERS`/`HGETALL`/`LRANGE 0 -1` 一次性返回巨量数据，阻塞服务端并撑爆客户端。
- 持久化与复制时耗时显著变长。

排查与处理：

```bash
# 抽样扫描 key 并按内存占用排序（需安装 redis-cli 的 --bigkeys 或使用 MEMORY USAGE）
redis-cli --bigkeys
# 查看单个 key 的内存占用
127.0.0.1:6379> memory usage user:1001:friends
(integer) 128

# 异步删除大 key
127.0.0.1:6379> unlink user:1001:friends
(integer) 1
```

处理思路：拆分（按用户/时间分片成多个 key）、改用更合适的数据结构（如用 bitmap 代替 set 存签到）、设置合理的过期时间。

### 8.2 编码转换与内存

紧凑编码（`int`、`embstr`、`intset`、`ziplist`/`listpack`）能显著省内存，但有阈值，超过阈值会转为哈希表/跳表，内存占用陡增。

```bash
127.0.0.1:6379> config get hash-max-listpack-entries
1) "hash-max-listpack-entries"
2) "512"
```

调大阈值可以让更多数据留在紧凑编码，但会让单个操作变慢（紧凑编码是顺序查找/二分查找而非哈希）。这是典型的「空间换时间」权衡，需要按实际负载测试。

另外，`DEBUG OBJECT` 或 `OBJECT ENCODING` 可以确认当前编码，但要注意：**编码会随数据量变化而改变**，不要在业务逻辑里依赖它。

```mermaid
flowchart LR
    A[写入数据] --> B{类型}
    B -->|string| C{能用 long 表示?}
    C -->|是| C1[int]
    C -->|否| C2{长度 ≤ 短字符串阈值?}
    C2 -->|是| C3[embstr]
    C2 -->|否| C4[raw]
    B -->|set| D{全是整数 且<br/>数量 ≤ 阈值?}
    D -->|是| D1[intset]
    D -->|否| D2[hashtable]
    B -->|hash| E{字段数与<br/>字段/值长度 ≤ 阈值?}
    E -->|是| E1[listpack / ziplist]
    E -->|否| E2[hashtable]
    B -->|zset| F{成员数与<br/>成员长度 ≤ 阈值?}
    F -->|是| F1[listpack / ziplist]
    F -->|否| F2[skiplist + hashtable]
    B -->|list| G[quicklist<br/>节点内 listpack]
    C1 --> H[数值操作/APPEND 后可能退化]
    C3 --> H
    H --> C4
    D1 --> I[混入非整数或超阈值 → hashtable]
    E1 --> J[超阈值 → hashtable 单向不可逆]
    F1 --> K[超阈值 → skiplist 单向不可逆]
```

图解说明：

- 每种类型都有一个「紧凑编码 → 指针结构」的转换点，触发条件是**元素数量**或**单个元素长度**超过对应配置阈值。
- string 的退化最常见：`INCR` 出来的 `int` 被 `APPEND` 后立刻变成 `raw`，内存占用随之上升。
- 紧凑编码的查找是顺序/二分，指针结构是哈希/跳表，所以「调大阈值 = 省内存但变慢」是必然权衡。
- 转换通常不可逆，容量规划时应按**峰值数据量**来估算内存，而不是按平均值。

### 8.3 类型错误与命名规范

- 不同类型用不同前缀，避免同名 key 被覆盖。
- 避免把同一类数据既存成 string 又存成 hash（多套代码写同一个 key 必然出问题）。
- 集群下多 key 命令要求 key 在同一 slot，用 hash tag `{...}` 解决：`{user1001}:profile` 与 `{user1001}:friends`。

### 8.4 过期与淘汰

- 过期是「惰性 + 定期抽样」清理，不是精确的定时删除。
- 设置了 `maxmemory` 后，内存满时按 `maxmemory-policy`（`noeviction`、`allkeys-lru`、`volatile-lru`、`allkeys-lfu`、`volatile-ttl` 等）淘汰 key。
- **所有 key 都设过期**是一种常见的「兜底」做法，避免冷数据永久占用内存。
- 淘汰策略与数据结构无关，但会直接影响「哪些 key 会消失」，业务上要有心理预期。

### 8.5 不要依赖返回顺序

- `SMEMBERS`、`HGETALL`、`HKEYS`、`HVALS` 的返回顺序**不保证**。
- `SCAN` 家族可能返回重复元素，也不保证遍历期间新增的元素一定被返回。
- 需要顺序就显式排序，或改用 zset。

## 9. 小结

1. Redis 有五种基础数据类型：**string、list、set、hash、zset**，每种之上还有 bitmap、HyperLogLog、Geo、stream 等基于基础类型或独立实现的扩展能力。
2. **逻辑类型**是 API 层面的抽象，**内部编码**（`int`/`embstr`/`raw`、`quicklist`、`intset`/`listpack`/`hashtable`、`skiplist`）决定内存与性能；`OBJECT ENCODING` 可以查看当前编码。
3. 选型的第一原则是「**按访问模式选，而不是按数据长相选**」：要范围查询用 zset，要去重用 set，要字段级读写用 hash，要队列用 list 或 stream。
4. 所有「一次性返回全部」的命令（`SMEMBERS`、`HGETALL`、`HKEYS`、`HVALS`、`LRANGE 0 -1`、`KEYS`）在大 key 上都会阻塞主线程，遍历请用 `SCAN` 家族。
5. 删除大 key 用 `UNLINK`，不要用 `DEL`。
6. Redis 是单线程执行命令的，**一条 O(N) 命令会拖慢所有客户端**——这是 Redis 性能问题的头号来源。
7. 涉及版本差异的编码与配置项（`ziplist` vs `listpack`、各 `*-max-*` 阈值、`HMSET`、`ZRANGE` 新语法、hash 字段级 TTL）请以自己使用的版本为准，并在升级前实测。

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
