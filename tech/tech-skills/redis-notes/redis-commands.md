---
title: redis<Redis 命令>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<Redis 命令>

> **一句话**：命令是围绕五种数据结构（STRING/LIST/SET/HASH/ZSET）+ 四项横切能力（pub/sub、`SORT`、事务、过期）组织的；用对命令的关键不是背名字，而是清楚每条命令的**原子性、复杂度与边界行为**。

## 1. 背景与定位

Redis 的命令是围绕它的五种基础数据结构（STRING、LIST、SET、HASH、ZSET）组织的，此外还覆盖发布与订阅、排序、事务、键过期等横切能力。本篇按“数据结构 → 横切能力”的顺序，把每一族命令的语法、语义、边界行为和典型用法整理清楚。

理解这些命令有两个关键点：

- Redis 的命令多数是**原子的**（单命令在单线程执行模型下不可被打断），所以很多“组合操作”需要用事务或 Lua 脚本来保证原子性；
- Redis 的五种结构共享同一套键空间（keyspace），不同类型的键不能互相操作，类型不匹配会直接返回 `WRONGTYPE` 错误。

需要说明的是，命令的可用性、可选参数与返回值在不同 Redis 版本间会有差异（例如 `INCRBYFLOAT`、`PTTL`、`PEXPIRE` 都是 2.6 之后才有的）。涉及版本敏感行为时，下面会标注版本或写明「以具体版本为准」。

```mermaid
mindmap
  root((Redis 命令族))
    STRING
      读写 SET GET MGET MSET
      计数 INCR DECRBY INCRBYFLOAT
      子串 APPEND GETRANGE SETRANGE
      位图 SETBIT GETBIT BITCOUNT BITOP
    LIST
      两端 RPUSH LPUSH LPOP RPOP
      查看 LRANGE LINDEX LTRIM
      阻塞 BLPOP BRPOP
      跨列表 RPOPLPUSH BRPOPLPUSH
    SET
      元素 SADD SREM SISMEMBER SCARD
      随机 SPOP SRANDMEMBER
      遍历 SMEMBERS（危险）/ SSCAN
      运算 SINTER SUNION SDIFF + STORE
    HASH
      读写 HSET HGET HMGET HMSET
      删除 HDEL HLEN HEXISTS
      全量 HKEYS HVALS HGETALL
      计数 HINCRBY HINCRBYFLOAT
      分批 HSCAN
    ZSET
      写入 ZADD ZINCRBY ZREM
      排名 ZRANK ZREVRANK ZSCORE ZCARD
      范围 ZRANGE ZREVRANGE BYSCORE
      清理 ZREMRANGEBYRANK BYSCORE
      聚合 ZINTERSTORE ZUNIONSTORE
    横切能力
      pub/sub SUBSCRIBE PUBLISH PSUBSCRIBE
      SORT BY / GET / LIMIT / STORE
      事务 MULTI EXEC WATCH DISCARD
      过期 EXPIRE TTL PERSIST PEXPIRE
```

图解说明：

- 五种结构各自回答一个问题：STRING 存**一个值**、LIST 存**有顺序的一串**、SET 存**去重的一堆**、HASH 存**一行字段**、ZSET 存**带分值的一堆**。
- 每个结构里都有一条「全量读取」命令（`SMEMBERS`/`HGETALL`/`LRANGE 0 -1`/`ZRANGE 0 -1`），它们是 O(N) 且最容易被误用；对应都有分批版本（`SSCAN`/`HSCAN` 等）。
- 横切能力不属于任何结构：pub/sub 是广播、`SORT` 是重排序、事务是并发控制、过期是生命周期，它们与五种结构自由组合。

## 2. 字符串（STRING）

### 2.1 值的三种表现形式

Redis 的字符串是**字节串（byte string）**，但 Redis 在逻辑上明确区分三种值：

- 字节串（byte string）
- 整数（integer）
- 浮点数（floating point）

用户可以通过给定一个任意的数值，对存储着整数或者浮点数的字符串执行自增（increment）或者自减（decrement）操作，在有需要的时候，Redis 还会将整数转换成浮点数。

整数的取值范围和系统的长整数（long integer）的取值范围相同（在 32 位系统上，整数就是 32 位有符号整数，在 64 位系统上，整数就是 64 位有符号整数），而浮点数的取值范围和精度则与 IEEE 754 标准的双精度浮点数（double）相同。

Redis 明确地区分字节串、整数和浮点数的做法是一种优势：比起只能够存储字节串的做法，Redis 的做法在数据表现方面具有更大的灵活性。

```text
字符串的三种「身份」与自增命令的边界

  一个 string key 的值，本质是字节串，Redis 只是「认出」了它的数值含义

    SET k "100"      → 可被 INCR / DECR / INCRBY      （整数）
    SET k "3.14"     → INCRBYFLOAT 可用，INCR 会报错或截断
    SET k "abc"      → INCR 直接报 ERR value is not an integer
    SET k ""         → 空串被当作 0，INCR 后变成 1
    key 不存在        → 被当作 0，INCR 后变成 1

  边界行为速查：
    INCR / DECR / INCRBY / DECRBY     只处理整数，超出 64 位有符号范围报 overflow
    INCRBYFLOAT                       双精度存储，超长小数会被截断
    值是浮点字符串时执行 INCR          报 ERR value is not an integer or out of range
    返回值                            是「自增后的新值」，不是增量

  原子性：INCR 是一条命令 → 天然原子，计数器不需要加锁
```

图解说明：

- 「被当作 0」是计数器最常用的特性：不用先 `SET k 0` 就能直接 `INCR`，并发下也不会有竞态。
- `INCR` 返回的是**新值**而不是增量，读取和自增在一次往返里完成，因此它既安全又省一次 `GET`。
- 数值范围按系统长整数来算，32 位系统与 64 位系统上限不同，超限时报 `ERR increment or decrement would overflow`，不要用它做无界累加。

Redis 里面最简单的结构也有强大的作用。

### 2.2 自增与自减命令

| 命令 | 用例和描述 |
| --- | --- |
| `INCR` | `INCR key-name`——将键存储的值加上 1 |
| `DECR` | `DECR key-name`——将键存储的值减去 1 |
| `INCRBY` | `INCRBY key-name amount`——将键存储的值加上整数 amount |
| `DECRBY` | `DECRBY key-name amount`——将键存储的值减去整数 amount |
| `INCRBYFLOAT` | `INCRBYFLOAT key-name amount`——将键存储的值加上浮点数 amount，这个命令在 Redis 2.6 或以上版本可用 |

当用户将一个值存储到 Redis 字符串里面的时候，如果这个值可以被解释（interpret）为十进制整数或者浮点数，那么 Redis 会察觉到这一点，并允许用户对这个字符串执行各种 `INCR*` 和 `DECR*` 操作。

几条必须记住的边界行为：

- 对一个**不存在的键**或者一个保存了**空串**的键执行自增或自减，Redis 会把这个键的值当作 0 来处理；
- 对一个**值无法被解释为整数或浮点数**的字符串键执行自增或自减，Redis 会返回错误；
- `INCR`/`DECR`/`INCRBY`/`DECRBY` 只能处理整数，浮点数值会被截断（不会报错的情况以具体版本为准）；需要小数运算时用 `INCRBYFLOAT`。

Python 的 Redis 库在内部使用 `INCRBY` 命令来实现 `incr()` 方法，并且这个方法的第二个参数是可选的：如果用户没有为这个可选参数设置值，那么这个参数就会使用默认值 1。Python 的 Redis 客户端库支持 Redis 2.6 的所有命令，这个库通过 `incrbyfloat()` 方法来实现 `INCRBYFLOAT` 命令，并且 `incrbyfloat()` 方法也有类似于 `incr()` 方法的可选参数特性。

```bash
# 计数器从 0 开始自增
127.0.0.1:6379> INCR counter
(integer) 1
127.0.0.1:6379> INCRBY counter 10
(integer) 11
127.0.0.1:6379> DECRBY counter 5
(integer) 6
# 空串也会被当作 0
127.0.0.1:6379> SET empty ""
OK
127.0.0.1:6379> INCR empty
(integer) 1
# 非数字值直接报错
127.0.0.1:6379> SET name "redis"
OK
127.0.0.1:6379> INCR name
(error) ERR value is not an integer or out of range
```

### 2.3 子串与位操作

除了自增操作和自减操作之外，Redis 还拥有对字节串的其中一部分内容进行读取或者写入的操作（这些操作也可以用于整数或者浮点数，但这种用法并不常见）。

| 命令 | 用例和描述 |
| --- | --- |
| `APPEND` | `APPEND key-name value`——将值 value 追加到给定键 key-name 当前存储的值的末尾 |
| `GETRANGE` | `GETRANGE key-name start end`——获取一个由偏移量 start 至偏移量 end 范围内所有字符组成的子串，包括 start 和 end 在内 |
| `SETRANGE` | `SETRANGE key-name offset value`——将从 start 偏移量开始的子串设置为给定值 |
| `SETBIT` | `SETBIT key-name offset value`——将字节串看作是二进制位串，并将位串中偏移量为 offset 的二进制位的值设置为 value |
| `BITCOUNT` | `BITCOUNT key-name [start end]`——统计二进制位串里面值为 1 的二进制位的数量，如果给定了可选的 start 偏移量和 end 偏移量，那么只对偏移量指定范围内的二进制位进行统计 |
| `BITOP` | `BITOP operation dest-key key-name [key-name …]`——对一个或多个二进制位串执行包括并（AND）、或（OR）、异或（XOR）、非（NOT）在内的任意一种按位运算操作（bitwise operation），并将计算得出的结果保存在 dest-key 键里面 |

#### GETRANGE 和 SUBSTR

Redis 现在的 `GETRANGE` 命令是由以前的 `SUBSTR` 命令改名而来的，因此，Python 客户端至今仍然可以使用 `substr()` 方法来获取子串，但如果你使用的是 2.6 或以上版本的 Redis，那么最好还是使用 `getrange()` 方法来获取子串。

#### 越界与自动扩展行为

在使用 `SETRANGE` 或者 `SETBIT` 命令对字符串进行写入的时候，如果字符串当前的长度不能满足写入的要求，那么 Redis 会自动地使用空字节（null）来将字符串扩展至所需的长度，然后才执行写入或者更新操作。

在使用 `GETRANGE` 读取字符串的时候，超出字符串末尾的数据会被视为是空串，而在使用 `GETBIT` 读取二进制位串的时候，超出字符串末尾的二进制位会被视为是 0。

```bash
127.0.0.1:6379> SET greeting "Hello World"
OK
127.0.0.1:6379> GETRANGE greeting 0 4      # 偏移量闭区间，含两端
"Hello"
127.0.0.1:6379> GETRANGE greeting -5 -1     # 支持负偏移量，从末尾倒数
"World"
127.0.0.1:6379> SETRANGE greeting 6 "Redis" # 从偏移量 6 开始覆盖写入
(integer) 11
127.0.0.1:6379> GET greeting
"Hello Redis"

# 位图统计示例：记录 7 个用户某天的登录情况
127.0.0.1:6379> SETBIT login:2026-12-14 1 1
(integer) 0
127.0.0.1:6379> SETBIT login:2026-12-14 3 1
(integer) 0
127.0.0.1:6379> BITCOUNT login:2026-12-14
(integer) 2
```

> 说明：`SETBIT`/`GETBIT` 的 offset 是**位**偏移，`BITCOUNT` 的 start/end 是**字节**偏移；`BITOP` 的 `NOT` 只能接受一个源键。这些细节在不同版本间基本稳定，但扩展参数（如 `BITCOUNT` 的 `BIT` 模式）请以具体版本为准。

很多键值数据库只能将数据存储为普通的字符串，并且不提供任何字符串处理操作，有一些键值数据库允许用户将字节追加到字符串的前面或者后面，但是却没有办法像 Redis 一样对字符串的子串进行读写。从很多方面来讲，即使 Redis 只支持字符串结构，并且只支持本节列出的字符串处理命令，Redis 也比很多别的数据库要强大得多；通过使用子串操作和二进制位操作，配合 `WATCH` 命令、`MULTI` 命令和 `EXEC` 命令，用户甚至可以自己动手去构建任何他们想要的数据结构。

## 3. 列表（LIST）

Redis 的列表允许用户从序列的两端推入或者弹出元素，获取列表元素，以及执行各种常见的列表操作。除此之外，列表还可以用来存储任何信息、最近浏览过的文章或者常用联系人信息。

### 3.1 基本命令

| 命令 | 用例和描述 |
| --- | --- |
| `RPUSH` | `RPUSH key-name value [value …]`——将一个或多个值推入列表的右端 |
| `LPUSH` | `LPUSH key-name value [value …]`——将一个或多个值推入列表的左端 |
| `RPOP` | `RPOP key-name`——移除并返回列表最右端的元素 |
| `LINDEX` | `LINDEX key-name offset`——返回列表中偏移量为 offset 的元素 |
| `LRANGE` | `LRANGE key-name start end`——返回列表从 start 偏移量到 end 偏移量范围内的所有元素，其中偏移量为 start 和偏移量为 end 的元素也会包含在被返回的元素之内 |
| `LTRIM` | `LTRIM key-name start end`——对列表进行修剪，只保留从 start 偏移量到 end 偏移量范围内的元素，其中偏移量为 start 和偏移量为 end 的元素也会被保留 |

> 原文此处把 `LTRIM` 写成了 `LTRIN`，属于笔误，正确命令名是 `LTRIM`。

这里示例里面第一次用到了 `LTRIM` 命令，组合使用 `LTRIM` 和 `LRANGE` 可以构建出一个在功能上类似于 `LPOP` 或 `RPOP`、但是却能够一次返回并弹出多个元素的操作：

```bash
127.0.0.1:6379> RPUSH recent:items a b c d e
(integer) 5
127.0.0.1:6379> LRANGE recent:items 0 -1
1) "a"
2) "b"
3) "c"
4) "d"
5) "e"
# 一次“弹出最近 3 条”：先取再修剪
127.0.0.1:6379> LRANGE recent:items -3 -1
1) "c"
2) "d"
3) "e"
127.0.0.1:6379> LTRIM recent:items 0 -4
OK
127.0.0.1:6379> LRANGE recent:items 0 -1
1) "a"
2) "b"
```

这种“先 `LRANGE` 取一批、再 `LTRIM` 裁掉”的模式是实现“最近 N 条”列表的经典做法：写入时 `LPUSH` + `LTRIM 0 N-1`，读取时 `LRANGE 0 -1`，列表长度永远不会无限增长。

### 3.2 阻塞与跨列表移动命令

有几个列表命令可以将元素从一个列表移动到另一个列表，或者阻塞（block）执行命令的客户端直到有其他客户端给列表添加元素为止。

| 命令 | 用例和描述 |
| --- | --- |
| `BLPOP` | `BLPOP key-name [key-name …] timeout`——从第一个非空列表中弹出位于最左端的元素，或者在 timeout 秒之内阻塞并等待可弹出的元素出现 |
| `BRPOP` | `BRPOP key-name [key-name …] timeout`——从第一个非空列表中弹出位于最右端的元素，或者在 timeout 秒之内阻塞并等待可弹出的元素出现 |
| `RPOPLPUSH` | `RPOPLPUSH source-key dest-key`——从 source-key 列表中弹出位于最右端的元素，然后将这个元素推入 dest-key 列表的最左端，并向用户返回这个元素 |
| `BRPOPLPUSH` | `BRPOPLPUSH source-key dest-key timeout`——从 source-key 列表中弹出位于最右端的元素，然后将这个元素推入 dest-key 列表的最左端，并向用户返回这个元素；如果 source-key 为空，那么在 timeout 秒之内阻塞并等待可弹出的元素出现 |

> `RPOPLPUSH` 很有讲究：为什么要先 `RPOP` 然后再 `LPUSH`？因为这正是“把队尾的任务挪到另一个队列的队首”的语义——它在一个原子步骤内完成了跨列表搬运，既能实现“正在处理的任务队列”（处理失败时用 `RPOPLPUSH` 把任务退回去重试），也能避免“先 `RPOP` 再 `LPUSH`”两条命令之间丢消息。需要动手实验一下才能真正明白它的价值。

对于阻塞弹出命令和弹出并推入命令，最常见的用例就是消息传递（messaging）和任务队列（task queue）。

```bash
# 生产者
127.0.0.1:6379> RPUSH queue:email task-1
(integer) 1
# 消费者（另一个连接），队列为空时阻塞，timeout=0 表示永久等待
127.0.0.1:6379> BLPOP queue:email 0
1) "queue:email"
2) "task-1"
```

阻塞命令的 timeout 以**秒**为单位（`BLPOP`/`BRPOP` 的多键版本在 6.0 之后增加了浮点数 timeout 支持，精度以具体版本为准）；超时返回 `nil`。阻塞连接的客户端在被阻塞期间不能执行其他命令，因此通常每个消费者使用一条独立连接。

```mermaid
sequenceDiagram
    participant P as 生产者
    participant R as Redis
    participant C1 as 消费者 1（独立连接）
    participant C2 as 消费者 2（独立连接）
    C1->>R: BLPOP queue:email 0
    Note over C1,R: 队列为空，连接进入阻塞<br/>这条连接不能再执行其他命令
    C2->>R: BLPOP queue:email 0
    Note over C2,R: 同样阻塞等待
    P->>R: RPUSH queue:email task-1
    R-->>C1: 1) "queue:email" 2) "task-1"
    Note over C1: 被唤醒，处理任务
    P->>R: RPUSH queue:email task-2
    R-->>C2: 1) "queue:email" 2) "task-2"
    Note over R: 多个阻塞者按先到先唤醒<br/>timeout 到期则返回 nil
```

图解说明：

- 阻塞命令的价值是**把轮询变成等待**：没有它，消费者只能 `LPOP` + `sleep`，既浪费 CPU 又增加延迟。
- 被阻塞的连接是「专用的」：它既不能发其他命令，也不占主线程（Redis 只是把它挂起），所以阻塞消费者必须单独分配连接。
- 多个消费者阻塞在同一个键上时，元素按先到先得的顺序分配给阻塞者；这天然实现了「多个 worker 抢任务」，但也意味着**没有消费组语义**——谁拿到就归谁，失败后无法自动重投。

```text
RPOPLPUSH 为什么值得单独理解

  两条命令（不原子）            RPOPLPUSH（原子）
  ─────────────────────────    ─────────────────────────
  client: RPOP src             client: RPOPLPUSH src dst
  （网络往返 / 进程崩溃）        （一条命令，内部完成两步）
  client: LPUSH dst
  ↑ 中间丢了，消息就没了         ↑ 永远不会出现「取走了但没放进去」

  用它搭可靠队列：
     queue:task       [a][b][c]     待处理
     queue:processing [ ]           处理中（worker 取出时自动补进这里）
     worker 成功 → LREM queue:processing
     worker 崩溃 → 消息留在 processing，由守护进程重投

  新版替代：LMOVE / BLMOVE（6.2+）可以自由指定方向
```

图解说明：

- `RPOPLPUSH` 的语义是「从 source 尾部取出、插到 dest 头部」，方向固定但恰好满足「出队 + 备份」这个模式。
- 它解决的是**窗口期丢消息**：拆成两条命令时，进程崩溃或网络断开都会让消息凭空消失。
- 可靠性是「至少一次」而非「恰好一次」：重投可能造成重复处理，所以消费端仍要配合幂等键。

## 4. 集合（SET）

Redis 的集合以无序的方式来存储多个各不相同的元素，用户可以快速地对集合执行添加元素操作、移除元素操作以及检查一个元素是否存在于集合里。

### 4.1 元素级命令

| 命令 | 用例和描述 |
| --- | --- |
| `SADD` | `SADD key-name item [item …]`——将一个或多个元素添加到集合里面，并返回被添加元素当中原本并不存在于集合里面的元素数量 |
| `SREM` | `SREM key-name item [item …]`——从集合里面移除一个或多个元素，并返回被移除元素的数量 |
| `SISMEMBER` | `SISMEMBER key-name item`——检查元素 item 是否存在于集合 key-name 里 |
| `SCARD` | `SCARD key-name`——返回集合包含的元素的数量 |
| `SMEMBERS` | `SMEMBERS key-name`——返回集合包含的所有元素 |
| `SPOP` | `SPOP key-name`——随机地移除集合中的一个元素，并返回被移除的元素 |
| `SMOVE` | `SMOVE source-key dest-key item`——如果集合 source-key 包含元素 item，那么从集合 source-key 里面移除元素 item，并将元素 item 添加到集合 dest-key 中；如果 item 被成功移除，那么命令返回 1，否则返回 0 |

上面展示的命令，可以将各不相同的多个元素添加到集合里面，但集合真正厉害的地方在于组合和关联多个集合。

### 4.2 集合运算命令

| 命令 | 用例和描述 |
| --- | --- |
| `SDIFF` | `SDIFF key-name [key-name …]`——返回那些存在于第一个集合、但不存在于其他集合中的元素（数学上的差集运算） |
| `SDIFFSTORE` | `SDIFFSTORE dest-key key-name [key-name …]`——将那些存在于第一个集合但并不存在于其他集合中的元素（差集）存储到 dest-key 键里面 |
| `SINTER` | `SINTER key-name [key-name …]`——返回那些同时存在于所有集合中的元素（数学上的交集运算） |
| `SINTERSTORE` | `SINTERSTORE dest-key key-name [key-name …]`——将那些同时存在于所有集合的元素（交集）存储到 dest-key 键里面 |
| `SUNION` | `SUNION key-name [key-name …]`——返回那些至少存在于一个集合中的元素（数学上的并集计算） |
| `SUNIONSTORE` | `SUNIONSTORE dest-key key-name [key-name …]`——将那些至少存在于一个集合中的元素（并集）存储到 dest-key 键里面 |

这些命令分别是并集运算、交集运算和差集运算这 3 个基本集合操作的“返回结果”版本和“存储结果”版本。

```bash
127.0.0.1:6379> SADD user:1:friends a b c
(integer) 3
127.0.0.1:6379> SADD user:2:friends b c d
(integer) 3
127.0.0.1:6379> SINTER user:1:friends user:2:friends   # 共同好友
1) "b"
2) "c"
127.0.0.1:6379> SDIFF user:1:friends user:2:friends    # 只属于 user:1 的好友
1) "a"
127.0.0.1:6379> SUNIONSTORE all:friends user:1:friends user:2:friends
(integer) 4
127.0.0.1:6379> SCARD all:friends
(integer) 4
```

和 Python 的集合相比，Redis 的集合除了可以被多个客户端远程地进行访问之外，其他的语义和功能基本都是相同的。

需要注意：`SMEMBERS` 的时间复杂度与集合基数成正比，大集合上直接调用会阻塞服务端，大规模遍历应改用 `SSCAN`。

```text
三种「一堆元素」的结构怎么选

                 LIST                SET                 ZSET
  顺序           插入顺序             无序                按分值排序
  重复元素       允许                 不允许              不允许（成员唯一）
  随机访问       LINDEX O(N)          无（只能遍历）      ZRANK / ZSCORE
  按值查         只能遍历             SISMEMBER O(1)      ZSCORE O(1)
  范围查询       LRANGE（按位置）     无                  ZRANGEBYSCORE（按分值）
  集合运算       无                   SINTER/SUNION/SDIFF ZINTERSTORE/ZUNIONSTORE
  典型场景       队列、时间线         标签、共同好友、去重 排行榜、延迟队列、滑动窗口

  判断顺序：
    ① 需要按分值排序或按范围取？        → ZSET
    ② 只需要去重 + 集合运算？          → SET
    ③ 需要保持插入顺序 + 两端进出？    → LIST
    ④ 需要计数？                       → STRING（INCR）而不是三者
```

图解说明：

- 三者的区别不在「存什么」而在「**能不能按某个维度快速取**」：ZSET 按分值范围取，SET 按成员判存在，LIST 只能按位置。
- 排序需求是分水岭：一旦出现「取前 N 名」「取最近 5 分钟」这类诉求，答案几乎总是 ZSET。
- 常见误判是把时间线用 LIST 实现：写入顺序一旦与真实时间不一致（延迟写入、跨实例重投）就无法修正，而 ZSET 用分值保证顺序。

## 5. 散列（HASH）

Redis 的散列可以让用户将多个键值对存储到一个 Redis 键里面。从功能上来说，Redis 为散列值提供了一些与字符串值相同的特性，使得散列非常适用于将一些相关的数据存储在一起。我们可以把这种数据聚集看作是关系数据库中的行，或者文档数据库中的文档。

### 5.1 批量读写与删除

| 命令 | 用例和描述 |
| --- | --- |
| `HMGET` | `HMGET key-name key [key …]`——从散列里面获取一个或多个键的值 |
| `HMSET` | `HMSET key-name key value [key value …]`——为散列里面的一个或多个键设置值 |
| `HDEL` | `HDEL key-name key [key …]`——删除散列里面的一个或多个键值对，返回成功找到并删除的键值对数量 |
| `HLEN` | `HLEN key-name`——返回散列包含的键值对数量 |

`HLEN` 命令以及用于一次读取或者设置多个键的 `HMGET` 和 `HMSET` 则是新出现的命令。像 `HMGET` 和 `HMSET` 这种批量处理多个键的命令既可以给用户带来方便，又可以通过减少命令的调用次数以及客户端与 Redis 之间的通信往返次数来提升 Redis 的性能。

`HGET` 命令和 `HSET` 命令分别是 `HMGET` 命令和 `HMSET` 命令的单参数版本，这些命令的唯一区别在于单参数版本每次执行只能处理一个键值对，而多参数版本每次执行可以处理多个键值对。

> 版本提示：Redis 4.0 起 `HSET` 已经支持一次设置多个字段，`HMSET` 被标记为已废弃但仍然可用；`HGET`/`HMGET` 的返回值语义也有变化。实际使用请以具体版本为准。

### 5.2 查询与自增

| 命令 | 用例和描述 |
| --- | --- |
| `HEXISTS` | `HEXISTS key-name key`——检查给定键是否存在于散列中 |
| `HKEYS` | `HKEYS key-name`——获取散列包含的所有键 |
| `HVALS` | `HVALS key-name`——获取散列包含的所有值 |
| `HGETALL` | `HGETALL key-name`——获取散列包含的所有键值对 |
| `HINCRBY` | `HINCRBY key-name key increment`——将键 key 存储的值加上整数 increment |
| `HINCRBYFLOAT` | `HINCRBYFLOAT key-name key increment`——将键 key 存储的值加上浮点数 increment |

尽管有 `HGETALL` 存在，但 `HKEYS` 和 `HVALS` 也是非常有用的：如果散列包含的值非常大，那么用户可以先使用 `HKEYS` 取出散列包含的所有键，然后再使用 `HGET` 一个接一个地取出键的值，从而避免因为一次获取多个大体积的值而导致服务器阻塞。

`HINCRBY` 和 `HINCRBYFLOAT` 可能会让读者回想起用于处理字符串的 `INCRBY` 和 `INCRBYFLOAT`，这两对命令拥有相同的语义，它们的不同在于 `HINCRBY` 和 `HINCRBYFLOAT` 处理的是散列，而不是字符串。

在对散列进行处理的时候，如果键值对的值的体积非常庞大，那么用户可以先使用 `HKEYS` 获取散列的所有键，然后通过只获取必要的值来减少需要传输的数据量。除此之外，用户还可以像使用 `SISMEMBER` 检查一个元素是否存在于集合里面一样，使用 `HEXISTS` 检查一个键是否存在于散列里面。

```text
散列的四种读取姿势（数据量与阻塞风险）

  HGET    key field       读 1 个字段        O(1)   最省，最安全
  HMGET   key f1 f2 f3    读 N 个指定字段     O(N)   N 是你指定的字段数，可控
  HKEYS   key             读全部字段名        O(N)   只传名字，不传值 → 值很大时的救星
  HVALS   key             读全部值            O(N)   大值集合上很危险
  HGETALL key             读全部字段名 + 值   O(N)   最方便也最危险
  HSCAN   key cursor      分批遍历            O(1)/批  生产环境遍历首选

  大散列的正确拆解姿势：
     ① HKEYS 拿到字段名列表（只传名字）
     ② 按需 HGET / HMGET 取真正需要的字段
     ③ 或者直接 HSCAN 分批 HGETALL，每批处理完再取下一批

  对比：把对象序列化成 JSON 存一个 string
     改一个字段 → 必须 GET 全量 → 改 → SET 全量（读-改-写，有覆盖风险）
     散列 → HSET 一个字段即可，天然并发安全
```

图解说明：

- `HGETALL` 的危险来自「**字段数 × 值大小**」的双重放大：几万字段或大 value 都会让单条命令阻塞主线程并撑爆输出缓冲区。
- `HKEYS` + `HGET` 是原文推荐的折中：先用小数据量的字段名列表做筛选，再精准取需要的值。
- 散列相对序列化的核心优势是**字段级读写**：不需要读出整个对象，因此没有读-改-写的并发覆盖问题。

```bash
127.0.0.1:6379> HMSET user:1001 name "张三" age 30 city "杭州"
OK
127.0.0.1:6379> HMGET user:1001 name city
1) "张三"
2) "杭州"
127.0.0.1:6379> HINCRBY user:1001 age 1
(integer) 31
127.0.0.1:6379> HEXISTS user:1001 email
(integer) 0
127.0.0.1:6379> HDEL user:1001 city
(integer) 1
127.0.0.1:6379> HLEN user:1001
(integer) 2
```

> 原文把 `HVALS` 写成了 `HVALUES`，正确命令名是 `HVALS`。

## 6. 有序集合（ZSET）

和散列存储着键与值之间的映射类似，有序集合也存储着成员与分值之间的映射，并且提供了分值处理命令，以及根据分值大小有序地获取（fetch）或扫描（scan）成员和分值的命令。

### 6.1 基本命令

| 命令 | 用例和描述 |
| --- | --- |
| `ZADD` | `ZADD key-name score member [score member …]`——将带有给定分值的成员添加到有序集合里面 |
| `ZREM` | `ZREM key-name member [member …]`——从有序集合里面移除给定的成员，并返回被移除成员的数量 |
| `ZCARD` | `ZCARD key-name`——返回有序集合包含的成员数量 |
| `ZINCRBY` | `ZINCRBY key-name increment member`——将 member 成员的分值加上 increment |
| `ZCOUNT` | `ZCOUNT key-name min max`——返回分值介于 min 和 max 之间的成员数量 |
| `ZRANK` | `ZRANK key-name member`——返回成员 member 在有序集合中的排名 |
| `ZSCORE` | `ZSCORE key-name member`——返回成员 member 的分值 |
| `ZRANGE` | `ZRANGE key-name start stop [WITHSCORES]`——返回有序集合中排名介于 start 和 stop 之间的成员，如果给定了可选的 `WITHSCORES` 选项，那么命令会将成员的分值也一并返回 |

`ZCOUNT` 命令和其他命令不太相同，它主要用于计算分值在给定范围内的成员数量。

### 6.2 逆序与范围命令

| 命令 | 用例和描述 |
| --- | --- |
| `ZREVRANK` | `ZREVRANK key-name member`——返回有序集合里成员 member 的排名，成员按照分值从大到小排列 |
| `ZREVRANGE` | `ZREVRANGE key-name start stop [WITHSCORES]`——返回有序集合给定排名范围内的成员，成员按照分值从大到小排列 |
| `ZRANGEBYSCORE` | `ZRANGEBYSCORE key min max [WITHSCORES] [LIMIT offset count]`——返回有序集合中，分值介于 min 和 max 之间的所有成员 |
| `ZREVRANGEBYSCORE` | `ZREVRANGEBYSCORE key max min [WITHSCORES] [LIMIT offset count]`——获取有序集合中分值介于 min 和 max 之间的所有成员，并按照分值从大到小的顺序来返回它们 |
| `ZREMRANGEBYRANK` | `ZREMRANGEBYRANK key-name start stop`——移除有序集合中排名介于 start 和 stop 之间的所有成员 |
| `ZREMRANGEBYSCORE` | `ZREMRANGEBYSCORE key-name min max`——移除有序集合中分值介于 min 和 max 之间的所有成员 |

> 原文对 `ZREVRANGE` / `ZREVRANGEBYSCORE` 的描述写成了“分值从小到大”，这与命令名中的 REV（reverse）矛盾；实际语义是**按分值从大到小**返回。另外注意 `ZREVRANGEBYSCORE` 的参数顺序是 `max min`，与 `ZRANGEBYSCORE` 的 `min max` 相反，这是非常容易踩坑的地方。

分数范围默认是**闭区间**，`ZRANGEBYSCORE` 支持 `(` 前缀表示开区间，`-inf`、`+inf` 表示无穷小/无穷大。

```text
ZSET 的三个「方向」必须分清（这是最容易踩坑的地方）

  ① 排名方向：ZRANGE（升序，从最小分值开始）  vs  ZREVRANGE（降序，排行榜）
  ② 参数顺序：ZRANGEBYSCORE key min max      vs  ZREVRANGEBYSCORE key max min
                                     ^^^ 顺序相反，抄命令时最容易写反
  ③ 区间开闭：默认闭区间；`(` 前缀表示开区间；`-inf` / `+inf` 表示无穷

  示例（leaderboard：bob=900, alice=1200, carol=1500）
     ZRANGE     key 0 -1        → bob, alice, carol      （分值升序）
     ZREVRANGE  key 0 0         → carol                  （第一名）
     ZRANGEBYSCORE  key (900 1500    → alice, carol      （900 < s ≤ 1500）
     ZREVRANGEBYSCORE key 1500 (900  → carol, alice      （参数顺序换成 max min）
     ZCOUNT     key -inf +inf   → 3

  配套的「清理」命令（方向与上面一致）：
     ZREMRANGEBYRANK  key start stop   按排名删（淘汰垫底、保留前 N）
     ZREMRANGEBYSCORE key min max      按分值删（淘汰过期、清理窗口外数据）
```

图解说明：

- `ZREVRANGEBYSCORE` 的参数顺序是 `max min`，与 `ZRANGEBYSCORE` 相反——这是 ZSET 里最经典的笔误来源，写脚本时应以官方文档为准。
- 排名从 0 开始：`ZREVRANK key member` 拿到的是「第几名 - 1」，展示时要 +1。
- 排序类需求优先用 ZSET 而不是 `SORT`：`SORT` 是 O(N+M*log(M)) 且可能触发额外查找，而 ZSET 的范围查询是结构本身保证的。

```bash
127.0.0.1:6379> ZADD leaderboard 1200 "alice" 900 "bob" 1500 "carol"
(integer) 3
127.0.0.1:6379> ZRANGE leaderboard 0 -1 WITHSCORES          # 分值升序
1) "bob"
2) "900"
3) "alice"
4) "1200"
5) "carol"
6) "1500"
127.0.0.1:6379> ZREVRANGE leaderboard 0 0                   # 排行榜第一名
1) "carol"
127.0.0.1:6379> ZREVRANK leaderboard "alice"                # 逆序排名，从 0 开始
(integer) 1
127.0.0.1:6379> ZRANGEBYSCORE leaderboard (900 1500         # 900 < score <= 1500
1) "alice"
2) "carol"
127.0.0.1:6379> ZCOUNT leaderboard -inf +inf
(integer) 3
127.0.0.1:6379> ZINCRBY leaderboard 50 "bob"
"950"
127.0.0.1:6379> ZREMRANGEBYRANK leaderboard 0 0             # 淘汰排名最低的一人
(integer) 1
```

### 6.3 集合运算与聚合

| 命令 | 用例和描述 |
| --- | --- |
| `ZINTERSTORE` | `ZINTERSTORE dest-key key-count key [key …] [WEIGHTS weight [weight …]] [AGGREGATE SUM\|MIN\|MAX]`——对给定的有序集合执行类似于集合的交集运算 |
| `ZUNIONSTORE` | `ZUNIONSTORE dest-key key-count key [key …] [WEIGHTS weight [weight …]] [AGGREGATE SUM\|MIN\|MAX]`——对给定的有序集合执行类似于集合的并集运算 |

交集运算：只有同时存在于所有输入有序集合中的成员，才会出现在输出有序集合里；默认（`AGGREGATE SUM`）把各输入中的分值相加，`MIN`/`MAX` 则分别取最小值或最大值。`WEIGHTS` 可以在求和前给每个输入的有序集合乘上一个权重因子。

并集运算和交集运算不同，只要某个成员存在于至少一个输入的有序集合里面，那么这个成员就会被包含在输出有序集合里面。`MIN` 函数在多个输入有序集合都包含同一个成员的情况下，会将最小的那个分值设置为这个成员在输出有序集合的分值。

```bash
# 交集 + 求和（默认）
127.0.0.1:6379> ZADD group:1 1 "a" 2 "b"
(integer) 2
127.0.0.1:6379> ZADD group:2 10 "b" 20 "c"
(integer) 2
127.0.0.1:6379> ZUNIONSTORE all 2 group:1 group:2 AGGREGATE MAX
(integer) 3
127.0.0.1:6379> ZRANGE all 0 -1 WITHSCORES
1) "a"
2) "1"
3) "b"
4) "10"
5) "c"
6) "20"
```

这类运算常用于“按多个维度打分后综合排序”（如搜索排序：相关性 × 权重 + 时间衰减），也是构建排行榜系统的核心工具。

## 7. 发布与订阅

发布与订阅（又称 pub/sub）的特点是订阅者（listener）负责订阅频道（channel），发送者（publisher）负责向频道发送二进制字符串消息（binary string message）。每当有消息发送至给定频道时，频道的所有订阅者都会收到消息。我们也可以把频道看作是电台，其中订阅者可以同时收听多个电台，而发送者则可以在任何电台发送消息。

| 命令 | 用例和描述 |
| --- | --- |
| `SUBSCRIBE` | `SUBSCRIBE channel [channel …]`——订阅给定的一个或多个频道 |
| `UNSUBSCRIBE` | `UNSUBSCRIBE [channel [channel …]]`——退订给定的一个或多个频道，如果执行时没有给定任何频道，那么退订所有频道 |
| `PUBLISH` | `PUBLISH channel message`——向给定频道发送消息 |
| `PSUBSCRIBE` | `PSUBSCRIBE pattern [pattern …]`——订阅与给定模式相匹配的所有频道 |
| `PUNSUBSCRIBE` | `PUNSUBSCRIBE [pattern [pattern …]]`——退订给定的模式，如果执行时没有给定任何模式，那么退订所有模式 |

`PSUBSCRIBE` 支持 glob 风格通配模式（如 `news.*`）。考虑到 `PUBLISH` 命令和 `SUBSCRIBE` 命令在 Python 客户端的实现方式，一个比较简单的演示发布和订阅的方法是把订阅者放到单独的线程（或进程）里执行：订阅连接一旦进入订阅模式，就只能执行订阅/退订相关的命令，因此必须与执行其他命令的连接分开。

```python
import threading
import time
import redis

r = redis.Redis(decode_responses=True)

def listener():
    pubsub = r.pubsub()
    pubsub.subscribe("news")
    for message in pubsub.listen():      # 阻塞消费
        if message["type"] == "message":
            print("收到:", message["data"])

threading.Thread(target=listener, daemon=True).start()
time.sleep(0.5)                           # 等订阅生效
r.publish("news", "Redis 7 已发布")        # 返回收到消息的订阅者数量
```

### 7.1 缺点

1. **Redis 系统的稳定性**。对于旧版 Redis 来说，如果一个客户端订阅了某个或某些频道，但它读取消息的速度却不够快的话，那么不断积压的消息就会使得 Redis 输出缓冲区的体积变得越来越大，这可能会导致 Redis 的速度变慢，甚至直接崩溃，也可能会导致 Redis 被操作系统强制杀死，甚至导致操作系统本身不可用。新版 Redis 不会出现这种问题，因为它会自动断开不符合 `client-output-buffer-limit pubsub` 配置选项要求的订阅客户端。
2. **数据传输的可靠性**。任何网络系统在执行操作时都可能会遇上断线的情况，而断线产生的连接错误通常会使得网络连接两端中的其中一端进行重新连接。使用 Python 语言的 Redis 客户端会在连接失效时自动进行重新连接，也会自动处理连接池（connection pool），诸如此类。但是，如果客户端在执行订阅操作的过程中断线，那么客户端将丢失在断线期间发送的所有消息，因此依靠频道来接收消息的用户可能会对 Redis 提供的 `PUBLISH` 命令和 `SUBSCRIBE` 命令的语义感到失望。

结论：pub/sub 适合“允许丢消息”的实时通知（在线状态、聊天广播、缓存失效广播）；需要可靠投递、持久化或重放时，应使用 Redis Streams（`XADD`/`XREADGROUP`，5.0 引入）或专门的消息队列。

## 8. 排序（SORT）

Redis 的排序操作和其他编程语言的排序一样，都可以根据某种比较规则对一系列元素进行有序的排列。负责执行排序操作的 `SORT` 命令可以根据字符串、列表、集合、有序集合、散列这 5 种键里面存储着的数据，对列表、集合以及有序集合进行排序。可以将 `SORT` 命令看作是 SQL 语言里面的 `order by` 子句。

| 命令 | 用例和描述 |
| --- | --- |
| `SORT` | `SORT source-key [BY pattern] [LIMIT offset count] [GET pattern [GET pattern …]] [ASC\|DESC] [ALPHA] [STORE dest-key]`——根据给定的选项，对输入列表、集合或者有序集合进行排序，然后返回或者存储排序的结果 |

使用 `SORT` 命令提供的选项可以实现以下功能：根据降序而不是默认的升序来排序元素；将元素看作是数字来进行排序，或者将元素看作是二进制字符串来进行排序（比如排序字符串 `'110'` 和 `'12'` 的结果就跟排序数字 110 和 12 的结果不一样）；使用被排序元素之外的其他值作为权重来进行排序，甚至还可以从输入的列表、集合、有序集合以外的其他地方进行取值。

`SORT` 命令不仅可以对列表进行排序，还可以对集合进行排序，然后返回一个列表形式的排序结果。

```bash
127.0.0.1:6379> RPUSH ids 3 1 2
(integer) 3
127.0.0.1:6379> SORT ids                 # 默认按数值升序
1) "1"
2) "2"
3) "3"
127.0.0.1:6379> SORT ids DESC LIMIT 0 2
1) "3"
2) "2"
127.0.0.1:6379> SORT ids ALPHA           # 数值元素加 ALPHA 会报错；ALPHA 用于字符串
(error) ERR One or more scores can't be converted into double
# 按散列字段作为权重排序，并用 GET 取出展示字段
127.0.0.1:6379> RPUSH uids 1 2
(integer) 2
127.0.0.1:6379> HSET uid:1 name "张三" level 30
(integer) 2
127.0.0.1:6379> HSET uid:2 name "李四" level 12
(integer) 2
127.0.0.1:6379> SORT uids BY uid:*->level GET uid:*->name
1) "李四"
2) "张三"
```

> `BY uid:*->level` 中的 `*` 会被替换成被排序的元素（这里是 1、2），于是排序权重取自 `uid:1`、`uid:2` 两个散列的 `level` 字段；`GET uid:*->name` 则在排序后按同样规则取展示字段。权重键不存在时该元素的权重被当作 0，`GET` 拿不到的字段会从返回结果中省略。

> 注意：上面这段说明的是 `BY`/`GET` 的模式语义（`*` 会被替换成被排序的元素）；`SORT` 是 **O(N+M*log(M))** 级别的大复杂度命令，`BY`/`GET` 引用散列字段时还会触发额外查找，因此绝不能放在线上热路径上无节制使用。生产中更推荐预先把排序维度放进有序集合，用 `ZRANGE` 代替 `SORT`。

## 9. 基本的 Redis 事务

有时候为了同时处理多个结构，我们需要向 Redis 发送多个命令。尽管 Redis 有几个可以在两键之间复制或者移动元素的命令，但却没有那种可以在两个不同类型之间移动元素的命令（虽然可以使用 `ZUNIONSTORE` 命令将元素从一个集合复制到一个有序集合）。为了对相同或者不同类型的多个键执行操作，Redis 提供了 `WATCH`、`MULTI`、`EXEC`、`UNWATCH` 和 `DISCARD` 这几个命令。

Redis 的基本事务（basic transaction）需要用到 `MULTI` 命令和 `EXEC` 命令，这种事务可以让一个客户端在不被其他客户端打断的情况下执行多个命令。和关系数据库那种可以在执行的过程中进行回滚（rollback）的事务不同，在 Redis 里面，被 `MULTI` 命令和 `EXEC` 命令包围的所有命令会一个接一个地执行，直到所有命令都执行完毕为止。当一个事务执行完毕之后，Redis 才会处理其他客户端的命令。

要在 Redis 里面执行事务，我们首先需要执行 `MULTI` 命令，然后输入那些我们想要在事务里面执行的命令，最后再执行 `EXEC` 命令。当 Redis 从一个客户端那里接收到 `MULTI` 命令时，Redis 会将这个客户端之后发送的所有命令都放入到一个队列里面，直到这个客户端发送 `EXEC` 命令为止，然后 Redis 就会在不被打断的情况下，一个接一个地执行存储在队列里面的命令。

从语义上来说，Redis 事务在 Python 客户端上面是由流水线（pipeline）实现的：对连接对象调用 `pipeline()` 方法将创建一个事务，在一切正常的情况下，客户端会自动地使用 `MULTI` 和 `EXEC` 包裹起用户输入的多个命令。此外，为了减少 Redis 与客户端之间的通信往返次数，提升执行多个命令的性能，Python 的 Redis 客户端会存储起事务包含的多个命令，然后在事务执行时一次性地将所有命令都发送给 Redis。

跟介绍 `PUBLISH` 命令和 `SUBSCRIBE` 命令时的情况一样，要展示事务执行结果，最简单的方法就是将事务放到线程里面执行。

```python
import threading
import time
import redis

r = redis.Redis(decode_responses=True)
r.set("notrans:", 0)

def notrans():
    r.incr("notrans:", 100)   # 读-改-写被拆成两步，中间有窗口
    time.sleep(0.1)
    r.decr("notrans:", 100)

def trans():
    with r.pipeline() as pipe:   # 默认 transaction=True，自动包 MULTI/EXEC
        pipe.incr("trans:", 100)
        time.sleep(0.1)          # 事务内的延迟只会延迟本客户端的 EXEC
        pipe.decr("trans:", 100)
        pipe.execute()

threads = [threading.Thread(target=f) for f in (notrans, notrans, notrans)]
for t in threads: t.start()
for t in threads: t.join()
print("notrans:", r.get("notrans:"))   # 可能是 100 之类的不一致结果
```

因为没有使用事务，所以 3 个线程都可以在执行自减操作之前，对 `notrans:` 计数器执行自增操作。虽然代码可以通过休眠 100 毫秒的方式来放大潜在的问题，但如果我们确实需要在不受其他命令干扰的情况下，对计数器执行自增操作和自减操作，那么我们就不得不解决这个潜在的问题。

可以看到，尽管自增操作和自减操作之间有一段延迟事件，但通过使用事务，各个线程都可以在不被其他线程打断的情况下，执行各自队列里面的命令。Redis 要在接收到 `EXEC` 命令之后，才会执行那些位于 `MULTI` 和 `EXEC` 之间的入队命令。

```mermaid
sequenceDiagram
    participant C as 客户端 A
    participant R as Redis
    participant D as 客户端 B
    Note over C,D: 场景一：普通事务（打包执行，不被打断）
    C->>R: MULTI
    R-->>C: OK
    C->>R: INCR counter
    R-->>C: QUEUED（只是入队，没有执行）
    C->>R: DECR counter
    R-->>C: QUEUED
    C->>R: EXEC
    R-->>C: 两条结果（此时才真正执行）
    Note over C,D: 场景二：WATCH 乐观锁（被改动则放弃）
    C->>R: WATCH balance
    R-->>C: OK
    C->>R: GET balance
    R-->>C: 100
    D->>R: SET balance 50
    R-->>D: OK（被监视的键被别的客户端改了）
    C->>R: MULTI
    R-->>C: OK
    C->>R: DECRBY balance 10
    R-->>C: QUEUED
    C->>R: EXEC
    R-->>C: nil（放弃执行，客户端必须重试）
```

图解说明：

- `MULTI` 之后的命令只是**入队**，返回值是 `QUEUED`；真正的执行发生在 `EXEC` 那一刻，所以事务内读不到中间结果。
- `WATCH` 提供的是**乐观并发控制**：它假设冲突很少，被别人改了就整体放弃重试；冲突频繁时重试成本会超过收益。
- 两个场景共同的前提是「执行阶段不会被打断」，但**都不回滚**：某条命令出错时其余命令照常执行，已生效的写入不会被撤销。

### 9.1 WATCH 乐观锁与常见陷阱

`WATCH` 用于在 `MULTI` 之前监视若干键：如果在 `EXEC` 执行前，任何一个被监视的键被**其他客户端**修改过，`EXEC` 就会放弃执行并返回 `nil`，客户端需要重试整个“读取 → 计算 → 写入”流程。这是 Redis 的乐观锁（check-and-set）机制。

```python
def transfer(conn, from_key, to_key, amount):
    with conn.pipeline() as pipe:
        while True:
            try:
                pipe.watch(from_key)
                balance = int(pipe.get(from_key) or 0)
                if balance < amount:
                    pipe.unwatch()
                    return False
                pipe.multi()
                pipe.decrby(from_key, amount)
                pipe.incrby(to_key, amount)
                pipe.execute()          # 监视的键被改动则抛 WatchError
                return True
            except redis.WatchError:
                continue                # 冲突后重试
```

必须注意：

- Redis 事务**不支持回滚**：入队阶段语法错误会让整个事务失败，但执行阶段的错误（例如对字符串执行 `LPUSH`）不会中止其余命令，也不会撤销已执行的命令；
- `MULTI` 之后、`EXEC` 之前不能读取命令结果——所有命令都只是入队；
- 想要“读取结果并据此写入”，只能靠 `WATCH` + 重试，或者把整段逻辑写进 Lua 脚本（见《Redis 的 Lua 脚本编程》笔记）。

## 10. 键的过期时间

在使用 Redis 存储数据的时候，有些数据可能在某个时间点之后就不再有用了，用户可以使用 `DEL` 命令显式地删除这些无用数据，也可以通过 Redis 的过期时间（expiration）特性来让一个键在给定的时限（timeout）之后自动被删除。当我们说一个键“带有生存时间（time to live）”或者一个键“会在特定时间之后过期（expire）”时，我们指的是 Redis 会在这个键的过期时间到达时自动删除该键。

虽然过期时间特性对于清理缓存数据非常有用，但是对于列表、集合、散列和有序集合这样的容器（container）来说，键过期命令只能为整个键设置过期时间，而没办法为键里面的单个元素设置过期时间。

| 命令 | 示例和描述 |
| --- | --- |
| `PERSIST` | `PERSIST key-name`——移除键的过期时间 |
| `TTL` | `TTL key-name`——查看给定键距离过期还有多少秒 |
| `EXPIRE` | `EXPIRE key-name seconds`——让给定键在指定的秒数之后过期 |
| `EXPIREAT` | `EXPIREAT key-name timestamp`——将给定键的过期时间设置为给定的 UNIX 时间戳 |
| `PTTL` | `PTTL key-name`——查看给定键距离过期时间还有多少毫秒，这个命令在 Redis 2.6 或以上版本可用 |
| `PEXPIRE` | `PEXPIRE key-name milliseconds`——让给定键在指定的毫秒数之后过期，这个命令在 Redis 2.6 或以上版本可用 |
| `PEXPIREAT` | `PEXPIREAT key-name timestamp-milliseconds`——将一个毫秒精度的 UNIX 时间戳设置为给定键的过期时间，这个命令在 Redis 2.6 或以上版本可用 |

```bash
127.0.0.1:6379> SET session:abc "user=1001"
OK
127.0.0.1:6379> EXPIRE session:abc 1800
(integer) 1
127.0.0.1:6379> TTL session:abc
(integer) 1800
127.0.0.1:6379> PERSIST session:abc     # 取消过期，键变为永久
(integer) 1
127.0.0.1:6379> TTL session:abc
(integer) -1
127.0.0.1:6379> TTL not-exists-key
(integer) -2                        # -2 表示键不存在，-1 表示键存在但没有过期时间
```

过期相关要点：

- `TTL`/`PTTL` 的返回值含义：正数是剩余时间，`-1` 表示键存在但未设置过期时间，`-2` 表示键不存在；
- 过期删除是**惰性 + 定期**混合策略：访问到过期键时惰性删除，同时后台周期性抽样清理，因此过期键不保证在到期瞬间被物理删除；
- 主从复制中，过期由**主节点**负责删除并同步删除命令给从节点，从节点不会自行删除（只有读取到过期键时才返回 nil）；
- 对键执行 `SET`、`GETSET`（以及 `DEL`）会**清除**它的过期时间，这常常是“缓存意外变成永久数据”的原因；需要保留过期时间时用 `SET key value KEEPTTL`（6.0+）或 `SETEX`；
- 想让容器内单个元素过期，只能“拆键”：例如每个元素一个键（`user:1:like:42`），或者用有序集合把时间戳当分值定期 `ZREMRANGEBYSCORE` 清理。

```text
TTL 的三种返回值与「TTL 被悄悄清掉」的陷阱

  TTL key  →  正数     剩余秒数（PTTL 返回毫秒）
           →  -1       key 存在，但【没有】过期时间   ← 危险的沉默
           →  -2       key 不存在

  会清除过期时间的操作（最常见的线上事故来源）：
    SET key value          ← 覆盖写，TTL 消失（除非 KEEPTTL）
    GETSET key value       ← 同上
    DEL + 重新写入          ← 新键当然没有 TTL
  保留 TTL 的写法：
    SET key value KEEPTTL   （6.0+）
    SETEX key ttl value
    或用 EXPIRE 重新设置

  容器内部无法单独过期 → 只能拆键或用 zset 定期清理：
    方案 A（拆键）：  user:1:like:42  → 每个元素一个键，各自 EXPIRE
    方案 B（zset）：  likes:1  成员=元素，分值=过期时间戳
                     定期 ZREMRANGEBYSCORE likes:1 -inf now

  主从行为：过期删除由【主节点】负责并同步给从节点，从节点不会自行删除，
           只在读到过期键时返回 nil。
```

图解说明：

- `-1` 是最容易被忽略的返回值：它意味着这个键会**永久占内存**，巡检时应当统计 `-1` 的比例并排查来源。
- 「覆盖写清掉 TTL」是缓存变成永久数据的头号原因，修复方式是统一用 `KEEPTTL` 或在写入后显式 `EXPIRE`。
- 容器内元素过期只能靠拆键或 zset 分值清理，这是选型阶段就要考虑的结构约束，事后改造成本很高。

## 11. 常见问题与注意事项

1. **类型错误**：对错误类型执行命令会返回 `WRONGTYPE`。多类型共用的键空间意味着同一个前缀下混用类型是事故高发区。
2. **O(N) 命令阻塞**：`KEYS`、`SMEMBERS`、`HGETALL`、`LRANGE 0 -1`、`SORT`、`ZREMRANGEBY*` 在大集合上会长时间占用主线程。线上遍历请用 `SCAN`/`HSCAN`/`SSCAN`/`ZSCAN`。
3. **事务不等于 ACID**：Redis 事务只是“打包顺序执行”，没有隔离级别与回滚；跨键原子性要靠 Lua 脚本。
4. **pub/sub 会丢消息**：客户端断线重连期间的消息永久丢失；需要可靠性的场景改用 Streams 或消息队列。
5. **过期语义只有键级**：容器内元素无法单独过期。
6. **命令返回值随版本变化**：例如 `ZADD` 在 2.4 之后才支持多成员，`HSET` 在 4.0 之后才支持多字段，`SET` 的 `EX`/`PX`/`NX`/`XX` 选项来自 2.6.12。写代码前先确认服务端版本。
7. **整数/浮点精度**：计数器超出 64 位有符号范围会报 `ERR increment or decrement would overflow`；`INCRBYFLOAT` 结果按双精度存储，超长小数会被截断。
8. **阻塞命令与连接**：一个被 `BLPOP` 阻塞的连接无法执行其他命令，必须为阻塞消费者单独分配连接，并规划好超时与重连。

## 12. 小结

- **STRING**：既能存字节串，也能当计数器（`INCR*`/`DECR*`）和位图（`SETBIT`/`BITCOUNT`/`BITOP`），子串读写（`APPEND`/`GETRANGE`/`SETRANGE`）是它区别于普通 KV 存储的关键。
- **LIST**：两端推弹 + `LTRIM` 裁剪构成“最近 N 条”；`BLPOP`/`BRPOP`/`RPOPLPUSH`/`BRPOPLPUSH` 构成阻塞队列与任务流转。
- **SET**：唯一性与集合运算（`SINTER`/`SUNION`/`SDIFF` 及 `*STORE` 版本）是它不可替代的能力。
- **HASH**：把一行数据放进一个键，`HMGET`/`HMSET` 批量读写减少往返；`HKEYS` + `HGET` 可避免大值一次性拉取。
- **ZSET**：成员到分值的有序映射，排名、范围、聚合（`ZINTERSTORE`/`ZUNIONSTORE`）三件套支撑排行榜与多维评分。
- **横切能力**：pub/sub 做即时广播，`SORT` 做低频重排序，`MULTI`/`EXEC`/`WATCH` 做乐观并发，过期机制负责自动清理。

掌握这些命令的语义、复杂度和边界行为，是用 Redis 构建可靠系统的基础。命令的精确选项与返回值请始终以目标 Redis 版本的官方文档为准。

## 相关笔记

- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
- [redis-使用 redis 构建应用程序组件](redis-build-app-components.md)
