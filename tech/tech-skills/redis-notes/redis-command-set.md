---
title: redis<指令集>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<指令集>

> **一句话**：这篇是按「连接 → 持久化 → 运维控制 → key 生命周期 → String/List/Set/Hash」归类的命令速查手册；真正要记牢的不是命令名，而是每条命令的**复杂度、原子性和返回值语义**——性能事故几乎都源于「在错误的地方用了 O(N) 命令」。

redis<指令集>

本篇整理 Redis 常用指令的速查手册，按「连接与认证 → 持久化 → 远程服务控制 → 通用 key 操作 → String → List → Set → Hash」的顺序归类。

Redis 的命令是**大小写不敏感**的，`GET` 与 `get` 等价；但 key 与 value 是**大小写敏感**的。命令名、参数个数、返回值语义在 Redis 3.x / 4.x / 5.x / 6.x / 7.x 之间有过若干调整，凡是涉及版本差异的地方，下文都会注明「以具体版本为准」，实际使用时请以 `redis-cli> COMMAND DOCS <命令名>`（Redis 7+）或 `redis-cli> help <命令名>`（旧版本）的输出为准。

```mermaid
mindmap
  root((Redis 指令集))
    连接与认证
      redis-cli -h -p -a -n -c
      AUTH / QUIT / PING
      SELECT（集群不可用）
    持久化
      SAVE 同步阻塞
      BGSAVE fork 子进程
      LASTSAVE 时间戳
      SHUTDOWN save/nosave
    运维控制
      INFO 各段落
      CONFIG GET/SET/REWRITE
      MONITOR 实时回显
      SLAVEOF / REPLICAOF
    key 生命周期
      EXISTS / TYPE / RENAME
      EXPIRE / TTL / PERSIST
      DEL / UNLINK
      KEYS（危险）/ SCAN
      DBSIZE / FLUSHDB / FLUSHALL
    String
      SET NX/EX/XX/GET
      GET / MGET / MSET
      INCR / DECRBY
      APPEND / GETRANGE
    List
      LPUSH / RPUSH / LPOP / RPOP
      LRANGE / LTRIM / LSET / LREM
      BLPOP / BRPOP
      RPOPLPUSH / LMOVE
    Set
      SADD / SREM / SCARD / SISMEMBER
      SPOP / SRANDMEMBER
      SINTER / SUNION / SDIFF
      三个 STORE 变体
    Hash
      HSET / HGET / HMGET
      HINCRBY / HEXISTS / HDEL
      HKEYS / HVALS / HGETALL
      HSCAN
```

图解说明：

- 整本手册的分类逻辑是「**先连接、再管进程、再管 key、最后管 key 里的数据结构**」，越往后越接近业务代码。
- 每一类里都有一两个需要特别小心的命令：持久化里的 `SAVE`、运维里的 `MONITOR`、key 层的 `KEYS`/`FLUSHALL`、各结构里的全量读取命令。
- 版本差异集中在「新增选项」和「命令改名」上（`SLAVEOF`→`REPLICAOF`、`SUBSTR`→`GETRANGE`、`HMSET`→`HSET` 多字段），用 `COMMAND DOCS` 核对最稳。

## 1. 启动客户端与连接管理

### 1.1 连接本地

```bash
# 连接本机默认端口 6379 的 Redis
redis-cli
```

不带任何参数时，`redis-cli` 默认连接 `127.0.0.1:6379`，并使用 `redis.conf` 中 `db` 相关配置决定的默认数据库（默认 0 号库）。进入交互模式后，提示符会变成 `127.0.0.1:6379[0]>`，方括号里的数字就是当前所在的数据库编号。

如果只想执行一条命令就退出，可以直接在命令行后面跟上命令：

```bash
redis-cli ping
# 输出：PONG
```

### 1.2 连接远程，加上 IP 和密码参数

```bash
redis-cli -h 127.0.0.1 -p 6379 -a "password"
```

常用参数说明：

| 参数 | 含义 |
| --- | --- |
| `-h <host>` | 主机地址，默认 `127.0.0.1` |
| `-p <port>` | 端口号，默认 `6379` |
| `-a <password>` | 连接后自动执行 `AUTH`，即密码认证 |
| `-n <db>` | 指定连接后选择的数据库编号 |
| `-c` | 集群模式（cluster），自动跟随 MOVED/ASK 重定向 |
| `--no-auth-warning` | 关闭「在命令行使用 -a 可能泄露密码」的告警 |
| `--raw` | 输出原始格式（不额外转义），便于脚本处理 |
| `-x` | 从标准输入读取最后一个参数（例如 `redis-cli -x set key < file`） |

**安全提醒**：`-a` 会让密码出现在 shell 历史和进程列表（`ps`）中，生产环境更推荐只写 `-h/-p`，然后在交互模式下执行 `AUTH`；或者使用 Redis 6 引入的 ACL 用户名密码形式 `AUTH <username> <password>`（是否支持取决于服务端版本）。

### 1.3 quit：关闭连接（connection）

```bash
127.0.0.1:6379> quit
```

`QUIT` 请求服务器关闭当前连接。连接关闭后，客户端未读完的回复会先被发送完再断开。Python 等语言的客户端库通常在连接池归还连接时隐式完成这一步，一般不需要手工调用。

`exit` 不是 Redis 命令，但 `redis-cli` 对它做了特殊处理，效果等同 `QUIT`。

### 1.4 auth：简单密码认证

```bash
127.0.0.1:6379> auth "password"
OK
```

`AUTH` 用于在已建立的连接上完成密码认证。服务端通过 `requirepass`（旧式单密码）或 ACL（Redis 6+，支持多用户 `user <name> on >password ~key* &* +@all`）来要求认证。

常见现象：

- 未认证就执行命令，Redis 7 返回 `NOAUTH Authentication required.`；更早版本返回 `NOAUTH Authentication required.`
- 密码错误返回 `WRONGPASS invalid username-password pair or user is disabled.`（Redis 6+），旧版本返回 `ERR invalid password`。
- 连接断开后需要**重新认证**，因为认证状态绑定在连接上。

```mermaid
sequenceDiagram
    participant C as redis-cli
    participant S as Redis 服务端
    C->>S: TCP 建连（默认 127.0.0.1:6379）
    S-->>C: 连接就绪
    C->>S: COMMAND / PING
    S-->>C: PONG（未认证时可能直接 NOAUTH）
    C->>S: AUTH [username] password
    alt 密码正确
        S-->>C: OK（认证状态绑定在这条连接上）
        C->>S: SELECT 0 / 业务命令
        S-->>C: 结果
    else 密码错误
        S-->>C: WRONGPASS / ERR invalid password
        Note over C,S: 连接仍在，但命令会被持续拒绝
    end
    C->>S: QUIT
    S-->>C: OK 后关闭连接（未读完的回复先发完）
    Note over C,S: 连接断开 → 认证状态丢失<br/>连接池归还/重连后必须重新 AUTH
```

图解说明：

- 认证状态是**连接级**的：连接池里的连接断开重连后需要重新 `AUTH`，因此客户端库通常在建立连接时自动执行认证。
- 未认证时执行普通命令会得到 `NOAUTH`，这和「密码错误」的 `WRONGPASS` 是两回事，排查时先分清。
- 密码不要用 `-a` 传：它会留在 shell 历史和 `ps` 输出里；交互式 `AUTH` 或环境变量更安全。

## 2. 持久化相关命令

### 2.1 save：将数据同步保存到磁盘

```bash
127.0.0.1:6379> save
OK
```

`SAVE` 会在**当前进程内同步**地生成 RDB 快照，命令返回时快照已经写完。执行期间 Redis 是阻塞的：所有其他命令请求都会被挂起，直到 SAVE 完成。

适用场景：数据量不大、或者明确知道可以接受这段时间不可用（例如凌晨停服维护窗口）。**生产环境慎用**，更常用 `BGSAVE`。

### 2.2 bgsave：将数据异步保存到磁盘

```bash
127.0.0.1:6379> bgsave
Background saving started
```

`BGSAVE` 会 `fork()` 出一个子进程，由子进程把内存中的数据写入磁盘，父进程继续处理命令请求，因此不会阻塞主线程。

要点：

- 需要有足够的**空闲内存**存放 fork 出来的页副本（写时复制，copy-on-write），否则可能触发 OOM 或大量使用 swap。
- fork 本身在内存占用很大时会有明显停顿（数十 GB 内存时可能是秒级），这一停顿发生在主线程，无法完全避免。
- 可以通过 `LASTSAVE`、`INFO persistence` 观察快照是否完成。
- Windows 版本历史上不支持 `BGSAVE` 的 fork 语义（早期基于 Windows 的移植版需要额外处理），具体以所用版本为准。

### 2.3 lastsave：返回上次成功将数据保存到磁盘的 Unix 时间戳

```bash
127.0.0.1:6379> lastsave
(integer) 1731571200
```

返回值是上一次**成功完成** RDB 持久化的 Unix 秒级时间戳（不是开始时间）。常用于判断 `BGSAVE` 是否已经落盘完成：先记录 `LASTSAVE`，再发 `BGSAVE`，循环比较直到 `LASTSAVE` 变化。

### 2.4 shutdown：将数据同步保存到磁盘，然后关闭服务

```bash
127.0.0.1:6379> shutdown          # 默认等价于 shutdown save
127.0.0.1:6379> shutdown nosave   # 不落盘直接退出
```

`SHUTDOWN` 的行为取决于配置与参数：

- 如果配置了 `save` 规则且至少命中过一条，Redis 会先执行一次 `SAVE`（同步落盘）再退出；配置了 AOF（`appendonly yes`）时还会 `fsync` AOF 文件。
- `SHUTDOWN NOSAVE` 跳过持久化直接退出，此时未落盘的数据会丢失。
- 执行过程中 Redis 停止接受新命令，客户端会看到连接被关闭。

需要注意：关闭 Redis 后如果用 `supervisor`、`systemd` 之类的进程管理器配置了自动重启，实例会立刻被拉起，看起来像「没关掉」。

```mermaid
flowchart TD
    A["需要一份 RDB 快照"] --> B{"能接受阻塞?"}
    B -->|"能（维护窗口 / 小数据量）"| C["SAVE"]
    C --> C1["主线程同步写盘<br/>期间所有命令被挂起"]
    C1 --> C2["返回 OK 时快照已落盘"]
    B -->|不能| D["BGSAVE"]
    D --> D1["主线程 fork() 出子进程<br/>（fork 本身有短暂停顿）"]
    D1 --> D2["子进程遍历内存写 RDB"]
    D1 --> D3["父进程继续处理命令<br/>写时复制复制被改动的页"]
    D2 --> D4["完成：rdb_bgsave_in_progress 变 0<br/>LASTSAVE 时间戳更新"]
    D3 --> D4
    E["SHUTDOWN"] --> F{"参数?"}
    F -->|默认 / save| G["先同步 SAVE（或 fsync AOF）再退出"]
    F -->|nosave| H["直接退出，未落盘数据丢失"]
    D4 --> I["用 LASTSAVE 是否变化判断是否完成"]
```

图解说明：

- `SAVE` 与 `BGSAVE` 的区别只有一点：**谁来写盘**。前者是主线程自己写（全阻塞），后者 fork 出子进程写（只阻塞 fork 的那一刻）。
- `BGSAVE` 的隐藏成本是写时复制：fork 之后主线程每改一页内存就要复制一份，**写入越频繁，额外内存越多**，内存吃紧时可能触发 OOM 或 swap。
- 判断 `BGSAVE` 是否完成的标准做法是比对 `LASTSAVE` 是否变化，或看 `INFO persistence` 的 `rdb_bgsave_in_progress` / `rdb_last_bgsave_status`。

## 3. 远程服务控制

### 3.1 info：提供服务器的信息和统计

```bash
127.0.0.1:6379> info
# Server
redis_version:7.0.15
os:Linux 5.15.0 x86_64
process_id:1234
tcp_port:6379
uptime_in_seconds:86400

# Clients
connected_clients:12
blocked_clients:0

# Memory
used_memory:1048576
used_memory_human:1.00M
used_memory_rss:2097152

# Persistence
loading:0
rdb_bgsave_in_progress:0
rdb_last_save_time:1731571200
aof_enabled:0
aof_pending_bio_fsync:0

# Stats
total_commands_processed:98765
instantaneous_ops_per_sec:120

# Replication
role:master
connected_slaves:0

# Keyspace
db0:keys=1000,expires=120,avg_ttl=0
```

`INFO` 默认返回全部段落，也可以在后面跟上段落名，只取一部分：

```bash
127.0.0.1:6379> info memory
127.0.0.1:6379> info persistence
127.0.0.1:6379> info replication
127.0.0.1:6379> info keyspace
```

常关注的指标：

- `Memory` 段：`used_memory`、`used_memory_rss`、`mem_fragmentation_ratio`（碎片率）、`maxmemory_policy`。
- `Persistence` 段：`rdb_bgsave_in_progress`、`rdb_last_bgsave_status`、`aof_pending_bio_fsync`（为 0 表示所有 AOF 数据都已落盘）。
- `Clients` 段：`connected_clients`、`blocked_clients`（正在 `BLPOP` 等阻塞命令上等待的连接数）。
- `Replication` 段：`role`、`connected_slaves`、`master_link_status`。
- `Keyspace` 段：每个库的 key 数与带过期时间的 key 数。

`INFO` 在 Redis 7 中还支持 `INFO everything`、`INFO default` 等可选过滤（需要 `INFO` 命令的扩展参数支持，以具体版本为准）。

### 3.2 monitor：实时转储收到的请求

```bash
127.0.0.1:6379> monitor
OK
1731571200.123456 [0 127.0.0.1:54321] "set" "foo" "bar"
1731571200.234567 [0 127.0.0.1:54321] "get" "foo"
```

`MONITOR` 会让当前连接进入监控模式，Redis 把**其他客户端**发来的每一条命令（已解析成参数数组）实时回显出来，格式为：时间戳 + `[数据库编号 客户端地址]` + 参数列表。

注意事项：

- `MONITOR` 会让服务端为每条命令额外输出一次，**有明显的性能开销**（官方文档提到大量使用可能造成超过 50% 的吞吐下降）。
- 监控连接本身是只读的，不能再执行其他命令，按 `Ctrl+C` 退出。
- 会看到明文密码（`AUTH` 命令的参数），因此**不要在共享终端或有日志收集的环境里随意使用**。
- 调试线上问题时优先考虑慢日志（`SLOWLOG GET`）而不是 `MONITOR`。

### 3.3 slaveof：改变复制策略设置

```bash
127.0.0.1:6379> slaveof 192.168.1.10 6379   # 成为 192.168.1.10 的从服务器
OK
127.0.0.1:6379> slaveof no one               # 停止复制，变回主服务器
OK
```

`SLAVEOF host port` 让当前实例开始复制指定主服务器；`SLAVEOF NO ONE` 则停止复制、保留当前数据并升级为主服务器。

重要提醒：

- Redis 5.0 起引入了语义完全相同的 `REPLICAOF` 命令，`SLAVEOF` 仍被保留以兼容旧代码，**新代码建议使用 `REPLICAOF`**。命令名是否可用以具体版本为准。
- 成为从服务器时，**本实例原有的数据会被全部清空**，替换成主服务器的数据。执行前务必确认。
- 也可以在配置文件中写 `replicaof host port`（旧写法 `slaveof host port`）让实例启动时自动成为从服务器。

### 3.4 config：在运行时配置 Redis 服务器

```bash
127.0.0.1:6379> config get maxmemory
1) "maxmemory"
2) "0"
127.0.0.1:6379> config set maxmemory 1gb
OK
127.0.0.1:6379> config get save
1) "save"
2) "3600 1 300 100 60 10000"
127.0.0.1:6379> config rewrite      # 把当前配置写回配置文件
OK
```

`CONFIG` 系列命令用于**在线**查看或修改配置：

- `CONFIG GET <pattern>`：按 glob 模式读取配置项，`CONFIG GET *` 列出全部。
- `CONFIG SET <name> <value>`：运行时修改配置，立即生效，但**不会自动写入配置文件**，重启后失效。
- `CONFIG REWRITE`：把当前内存中的配置覆盖写回启动时指定的配置文件，使改动持久化。前提是启动 Redis 时用配置文件而不是纯命令行参数。
- `CONFIG RESETSTAT`：重置 `INFO stats` 中的统计计数器。
- `CONFIG GET/SET` 的返回值格式在新旧版本中略有差异（新版统一为数组），解析脚本时需要注意。

安全建议：`CONFIG` 属于管理命令，生产环境应通过 ACL 或 `rename-command` 限制访问，否则拿到连接的人可以改 `dir`、`dbfilename` 等高危项。

```text
管理命令的风险阶梯（从只读到能毁掉实例）

  只读 / 低风险
    INFO [段落]            只读统计，但大库上也有一次遍历开销
    LASTSAVE               只读
    DBSIZE                 O(1) 只读
  ───────────────────────────────────────────────
  观察但有代价
    SLOWLOG GET            读慢日志，安全
    MONITOR                持续回显全实例命令 → 吞吐可掉一半以上
                           还会看到明文 AUTH 密码
  ───────────────────────────────────────────────
  可改变运行行为
    CONFIG SET             改 maxmemory / save / dir / dbfilename
    CONFIG REWRITE         覆盖写回配置文件，持久化改动
    SLAVEOF / REPLICAOF    改变复制关系，会清空本实例数据
  ───────────────────────────────────────────────
  破坏性
    SHUTDOWN [NOSAVE]      关停实例（进程管理器可能立刻拉起）
    FLUSHDB / FLUSHALL     清空数据（加 ASYNC 减轻阻塞，但数据一样没了）
    DEBUG SLEEP / DEBUG    调试命令，生产必须禁用
```

图解说明：

- 风险阶梯的意义在于**按权限分层授权**：应用账号只应拿到最上面一层，运维账号才需要中间层，最下面一层建议直接 `rename-command` 禁用或用 ACL 屏蔽。
- `MONITOR` 处在「观察但有代价」这一档，容易被当成无害的调试工具，但它同时是性能杀手和密码泄露渠道。
- `CONFIG SET dir` / `dbfilename` 这类组合在历史上被用于写入任意文件，因此 `CONFIG` 整体都应视为高危命令。

## 4. 对 value（key）操作的命令

这里的命令作用于「键」本身，而不是键里的数据内容。

```mermaid
stateDiagram-v2
    state "不存在" as N
    state "存在（无 TTL，TTL 返回 -1）" as E
    state "存在（带 TTL）" as T
    [*] --> N
    N --> E: SET / LPUSH / SADD / HSET / ZADD
    N --> T: SETEX / SET ... EX / EXPIRE
    E --> E: 写入 / 修改值
    E --> T: EXPIRE 设置过期时间
    E --> E: RENAME 改名（目标键被覆盖）
    T --> T: TTL 递减 / PERSIST 取消过期
    T --> E: PERSIST
    E --> N: DEL / UNLINK
    T --> N: 到期被回收（惰性删除 + 定期清理）
    T --> E: 同名写入会清掉旧 TTL
    N --> N: GET/HGET/LPOP 返回 nil，LLEN/SCARD/HLEN 返回 0
```

图解说明：

- key 的生命周期只有四个状态，最容易忽略的是「**存在但没有过期时间**」——`TTL` 返回 -1，这类键是内存泄漏与脏数据的常见来源。
- 重新写入同名 key 会覆盖旧值并**清掉旧的 TTL**（除非用 `SET ... KEEPTTL`），这是「明明设了过期时间却永不过期」的一个常见成因。
- 过期不等于立刻删除：Redis 采用惰性删除 + 定期抽样清理，所以过期键可能滞留一段时间，`DBSIZE` 与内存短期偏高属正常。

### 4.1 exists(key)：确认一个 key 是否存在

```bash
127.0.0.1:6379> set foo bar
OK
127.0.0.1:6379> exists foo
(integer) 1
127.0.0.1:6379> exists nosuchkey
(integer) 0
127.0.0.1:6379> exists foo nosuchkey    # Redis 3.0.3+ 支持多 key
(integer) 1
```

`EXISTS` 返回存在的 key 的个数（而不是布尔值）。多 key 形式从 Redis 3.0.3 开始支持，会对**每一个** key 都计数，且只统计存在一次的 key（重复传同一个 key 只算一次，具体行为以版本为准）。

### 4.2 del(key)：删除一个 key

```bash
127.0.0.1:6379> del foo
(integer) 1
127.0.0.1:6379> del nosuchkey
(integer) 0
127.0.0.1:6379> del k1 k2 k3
(integer) 2
```

返回**实际被删除**的 key 数量。不存在的 key 不会报错，只是计数为 0。`DEL` 是同步操作，删除一个包含上百万元素的集合会阻塞主线程，此时应考虑 `UNLINK`（Redis 4+，异步回收内存）。

### 4.3 type(key)：返回值的类型

```bash
127.0.0.1:6379> type foo
string
127.0.0.1:6379> rpush mylist a b c
(integer) 3
127.0.0.1:6379> type mylist
list
```

返回值是 `string`、`list`、`set`、`zset`、`hash`、`stream`（Redis 5+）之一；key 不存在时返回 `none`。类型判断是 Redis 实现「同一个 key 只能有一种类型」的基础：对一个 list 类型的 key 执行 `SET`，旧的 list 会被直接丢弃并替换成 string。

### 4.4 keys(pattern)：返回满足给定 pattern 的所有 key

```bash
127.0.0.1:6379> keys *
1) "foo"
2) "mylist"
127.0.0.1:6379> keys user:*
1) "user:1001"
2) "user:1002"
127.0.0.1:6379> keys user:10??
1) "user:1001"
```

pattern 使用 glob 风格通配符：

- `*` 匹配任意长度的任意字符
- `?` 匹配单个字符
- `[abc]` 匹配方括号中的任一字符，`[a-c]` 表示范围
- `\x` 转义

**生产环境警告**：`KEYS` 是 O(N) 的全库遍历，在大库上执行会长时间阻塞 Redis。线上应使用 `SCAN` 游标迭代（`SCAN 0 MATCH user:* COUNT 100`），它在遍历过程中不会长时间独占主线程。注意 `SCAN` 可能有重复返回，客户端需要自己去重。

### 4.5 randomkey：随机返回 key 空间的一个

```bash
127.0.0.1:6379> randomkey
"user:1002"
```

从当前数据库中随机返回一个 key 的名字；数据库为空时返回 `nil`。常用于测试、抽样，或者实现「随机推荐」类的原型。

### 4.6 keyrename(oldname, newname)：重命名 key

命令实际名称是 `RENAME`：

```bash
127.0.0.1:6379> rename foo bar
OK
127.0.0.1:6379> get bar
"bar-value"
```

`RENAME key newkey` 把 key 改名为 newkey。

- 如果 newkey 已存在，会被**直接覆盖**，旧值丢失且不提示。
- 如果 key 不存在，返回 `ERR no such key`。
- `RENAMENX key newkey` 只在 newkey 不存在时才改名，返回 1 表示成功、0 表示放弃。
- 如果 key 带有 TTL，改名后 TTL **会被继承**（Redis 3.2 之前有丢 TTL 的历史问题，以具体版本为准）。

### 4.7 dbsize：返回当前数据库中 key 的数目

```bash
127.0.0.1:6379> dbsize
(integer) 1024
```

返回当前选中数据库中的 key 总数。时间复杂度 O(1)，因为 Redis 内部维护了计数器。相比 `KEYS * | wc -l`，`DBSIZE` 既快又安全。

### 4.8 expire：设定一个 key 的活动时间（s）

```bash
127.0.0.1:6379> expire foo 60
(integer) 1
127.0.0.1:6379> ttl foo
(integer) 57
127.0.0.1:6379> persist foo     # 取消过期时间
(integer) 1
```

`EXPIRE key seconds` 给 key 设置生存时间，单位是秒。返回 1 表示设置成功，0 表示 key 不存在。

相关命令：

- `PEXPIRE key milliseconds`：毫秒级过期。
- `EXPIREAT key unix-time` / `PEXPIREAT key unix-time-ms`：指定绝对过期时间。
- `PERSIST key`：移除过期时间，让 key 变成永久。

**过期不是精确的**：Redis 采用「惰性删除 + 定期抽样删除」两种方式清理过期 key，一个已过期但还没被清理的 key，用 `GET` 读取时会被发现并删除，而 `KEYS`/`SCAN` 这类遍历有可能还能看到它。内存紧张时 Redis 会提高清理频率。

### 4.9 ttl：获得一个 key 的活动时间

```bash
127.0.0.1:6379> ttl foo
(integer) 57        # 剩余 57 秒
127.0.0.1:6379> ttl noexpirekey
(integer) -1        # key 存在但没有设置过期时间
127.0.0.1:6379> ttl nosuchkey
(integer) -2        # key 不存在
```

返回值语义：正数是剩余秒数，`-1` 表示 key 存在且永不过期，`-2` 表示 key 不存在。`PTTL` 返回毫秒精度。

### 4.10 select(index)：按索引查询

```bash
127.0.0.1:6379> select 1
OK
127.0.0.1:6379[1]> set k v
OK
```

`SELECT index` 切换当前连接使用的数据库，编号从 0 到 `databases` 配置项减 1（默认 16 个库）。切换是**连接级别**的，不同连接互不影响。

重要限制：

- Redis 的多数据库只是逻辑隔离，**共用同一个实例的全部内存和单线程**；`FLUSHALL` 会清掉所有库。生产实践中更推荐「按业务前缀命名 key + 不同实例」而不是依赖多库。
- **Redis Cluster 不支持 `SELECT`**，集群只有 0 号库可用。
- 事务（MULTI/EXEC）和 Lua 脚本中不允许切换库。

### 4.11 move(key, dbindex)：移动当前数据库中的 key 到 dbindex 数据库

```bash
127.0.0.1:6379> move foo 2
(integer) 1
127.0.0.1:6379[2]> get foo
"bar"
```

`MOVE key db` 把 key 从当前库搬到目标库，成功返回 1。如果目标库中已存在同名 key，或者 key 不存在于当前库，返回 0 且不发生任何移动。TTL 会一并带走。集群模式下不可用。

### 4.12 flushdb：删除当前选择数据库中的所有 key

```bash
127.0.0.1:6379> flushdb
OK
```

清空**当前**数据库的所有 key。`FLUSHDB ASYNC`（Redis 4+）可以异步回收内存，避免大库删除时阻塞。执行前请确认库编号是否正确——这是不可回滚的操作。

### 4.13 flushall：删除所有数据库中的所有 key

```bash
127.0.0.1:6379> flushall
OK
```

清空**所有**数据库，并且会**丢弃所有未持久化的数据**（不会触发 SAVE，也不会重写 AOF）。在从服务器上执行 `FLUSHALL` 还会向主服务器传播该命令，从而清空整个主从集群——这是最容易造成生产事故的命令之一。

建议：

- 生产环境用 `rename-command FLUSHALL ""` 或 ACL 把它禁用。
- 执行前用 `DBSIZE`、`INFO keyspace` 二次确认。
- 优先使用带 `ASYNC` 参数的版本。

## 5. 对 String 操作的命令

String 是最基础也是最常用的类型：一个 key 对应一个二进制安全的字节序列，最大长度 512 MB。它不仅能存文本，还能存序列化后的 JSON、二进制对象，甚至被当作计数器、分布式锁的载体。

### 5.1 set(key, value)：给数据库中名称为 key 的 string 赋予值 value

```bash
127.0.0.1:6379> set greeting "hello"
OK
127.0.0.1:6379> set greeting "hi" XX     # 仅当 key 已存在时更新
(nil)
127.0.0.1:6379> set counter 0 NX          # 仅当 key 不存在时写入（常用于抢锁）
OK
127.0.0.1:6379> set session:abc "uid=1001" EX 1800   # 写入并设置 30 分钟过期
OK
```

`SET` 支持一组可选参数：

- `EX seconds` / `PX milliseconds`：设置过期时间。
- `EXAT unix-time-seconds` / `PXAT unix-time-milliseconds`：绝对过期时间（Redis 6.2+）。
- `NX`：key 不存在时才写入（`SETNX` 的加强版）。
- `XX`：key 存在时才写入。
- `KEEPTTL`：保留 key 原有的 TTL（Redis 6.0+）。
- `GET`：返回旧值并设置新值（Redis 6.2+，相当于 `GETSET`）。

返回 `OK` 表示写入成功；条件不满足时返回 `nil`。

```text
SET 选项组合出来的四类语义

  SET k v                  无条件覆盖写
    · key 不存在 → 创建
    · key 存在   → 覆盖，**旧 TTL 被清掉**（除非加 KEEPTTL）

  SET k v NX               只在不存在时写 → 分布式锁、幂等键
    · 已存在 → 返回 nil，什么都不做

  SET k v XX               只在存在时写 → 「更新但不创建」
    · 不存在 → 返回 nil

  SET k v EX 1800          写入并带过期 → 会话、带 TTL 的缓存
    · 与 NX 组合 = 抢锁（SET lock uuid NX EX 30）

  SET k v GET              写入并返回旧值 → 计数器重置（替代 GETSET）

  组合示例：
    抢锁   SET lock:<id> <uuid> NX EX 30      成功返回 OK，被占用返回 nil
    续期   不存在「续期」选项 → 用 EXPIRE 或 Lua 校验持有者后续期
    幂等   SET idem:<eventId> 1 NX EX 86400   重复事件直接放弃
```

图解说明：

- `SET` 的选项是两两正交的：条件（`NX`/`XX`）、过期（`EX`/`PX`/`EXAT`/`PXAT`/`KEEPTTL`）、返回（`GET`），组合起来覆盖了锁、幂等、会话、计数器重置等常见模式。
- 最容易被忽略的陷阱是「普通 `SET` 会清掉旧 TTL」：用 `SET` 更新一个本该过期的 key，等于把它变成了永久键。
- 分布式锁必须用 `SET ... NX EX` **一条命令**完成，拆成 `SETNX` + `EXPIRE` 会在中间崩溃时留下无 TTL 的锁。

### 5.2 get(key)：返回数据库中名称为 key 的 string 的 value

```bash
127.0.0.1:6379> get greeting
"hello"
127.0.0.1:6379> get nosuchkey
(nil)
127.0.0.1:6379> get mylist
(error) WRONGTYPE Operation against a key holding the wrong kind of value
```

key 不存在返回 `nil`（注意不是空字符串）；key 类型不是 string 时返回 `WRONGTYPE` 错误。

### 5.3 getset(key, value)：给名称为 key 的 string 赋予上一次的 value

`GETSET key value` 的准确语义是：**把 key 设为新的 value，同时返回 key 的旧值**（原文「赋予上一次的 value」即指返回旧值）。key 不存在时返回 `nil`。

```bash
127.0.0.1:6379> set counter 10
OK
127.0.0.1:6379> getset counter 20
"10"
127.0.0.1:6379> get counter
"20"
```

典型用途：实现「读取旧值并重置」的原子操作，例如计数器的周期重置，或者自旋锁的解锁校验（配合 Lua 脚本更稳妥）。Redis 6.2 之后 `SET key value GET` 可以替代它，并且还能与 `EX`/`NX` 组合。

### 5.4 mget(key1, key2, …, key N)：返回库中多个 string 的 value

```bash
127.0.0.1:6379> mset a 1 b 2 c 3
OK
127.0.0.1:6379> mget a b c
1) "1"
2) "2"
3) "3"
127.0.0.1:6379> mget a nosuchkey c
1) "1"
2) (nil)
3) "3"
```

`MGET` 一次网络往返取回多个 key 的值，返回值顺序与请求顺序严格一致，不存在的 key 位置返回 `nil`（不会报错）。这是「用 MGET 替代 N 次 GET」做批量读取的基础，能显著降低网络往返（round-trip）次数。

注意：`MGET` 只支持 string 类型，key 是 hash/list 时该位置会返回 `nil` 而不是报错（具体行为以版本为准）；Redis 7 之后有 `MGET` 对非 string 类型的兼容调整，使用前建议实测。

### 5.5 setnx(key, value)：添加 string，名称为 key，值为 value

```bash
127.0.0.1:6379> setnx lock:order:123 "client-A"
(integer) 1     # 抢锁成功
127.0.0.1:6379> setnx lock:order:123 "client-B"
(integer) 0     # 已被占用，写入失败
```

`SETNX` = **SET** if **N**ot e**X**ists。只有 key 不存在时才写入，返回 1 表示写入成功，0 表示 key 已存在、未做任何修改。

它最经典的用途是分布式锁的原型，但**单独使用有缺陷**：如果持锁客户端崩溃，锁永远不会释放。正确做法是 `SET lock:key unique-token NX EX 30`（原子加锁 + 自动过期），释放时用 Lua 脚本校验 token 后再 `DEL`。

### 5.6 setex(key, time, value)：向库中添加 string，设定过期时间 time

```bash
127.0.0.1:6379> setex session:abc 1800 "uid=1001"
OK
127.0.0.1:6379> ttl session:abc
(integer) 1799
```

`SETEX key seconds value` 是 `SET key value EX seconds` 的简写形式，**原子**地完成赋值和设置过期时间。参数 `seconds` 必须是正整数。

在 Redis 2.6.12 之前，`SETEX` 是「赋值 + 过期」唯一原子的方式，因此被广泛用于缓存与分布式锁；现在一般直接用 `SET ... EX`，但 `SETEX` 依然可用。

### 5.7 mset(key N, value N)：批量设置多个 string 的值

```bash
127.0.0.1:6379> mset a 1 b 2 c 3
OK
```

`MSET key1 value1 [key2 value2 ...]` 一次性写入多个键值对，**总是覆盖**已有值，时间复杂度 O(N)，整体比 N 次 `SET` 快得多（少了 N-1 次网络往返）。

### 5.8 msetnx(key N, value N)：如果所有名称为 key i 的 string 都不存在

```bash
127.0.0.1:6379> msetnx k1 v1 k2 v2
(integer) 1     # k1、k2 原本都不存在，全部写入
127.0.0.1:6379> msetnx k1 v1 k3 v3
(integer) 0     # k1 已存在，本次调用一个都不写入
```

`MSETNX` 是**全有或全无**的：只有当**所有**给定的 key 都不存在时才执行写入，只要有一个 key 已存在就整体放弃，返回 0 且不修改任何 key。它不提供回滚机制（不是事务），但天然具备「要么全写、要么全不写」的语义，常用于初始化一组必须同时存在的资源标记。

### 5.9 incr(key)：名称为 key 的 string 增 1 操作

```bash
127.0.0.1:6379> incr pageview:20261214
(integer) 1
127.0.0.1:6379> incr pageview:20261214
(integer) 2
127.0.0.1:6379> set notanumber abc
OK
127.0.0.1:6379> incr notanumber
(error) ERR value is not an integer or out of range
```

`INCR` 把字符串按十进制整数解析后加 1，返回**加完之后的新值**。key 不存在时视为 0，因此第一次调用返回 1。

要点：

- 整个操作是**原子的**，多个客户端并发 `INCR` 不会丢失更新，这是 Redis 做计数器的根基。
- 值的范围是 64 位有符号整数（`-2^63` ~ `2^63-1`），超出返回 `ERR increment or decrement would overflow`。
- 值不是合法整数字符串时报 `ERR value is not an integer or out of range`。

### 5.10 incrby(key, integer)：名称为 key 的string增加 integer

```bash
127.0.0.1:6379> incrby score:1001 5
(integer) 5
127.0.0.1:6379> incrby score:1001 -3
(integer) 2
```

`INCRBY key increment` 按指定整数（可以是负数）增加，返回新值。`INCRBYFLOAT key increment` 支持浮点数，返回字符串形式的结果。注意浮点数计数会引入精度问题，做金额等精确计算时要谨慎。

### 5.11 decr(key)：名称为 key 的 string 减 1 操作

```bash
127.0.0.1:6379> set stock:sku1 10
OK
127.0.0.1:6379> decr stock:sku1
(integer) 9
```

`DECR` 是 `INCR` 的反向操作，语义、原子性、错误行为完全一致。常见于库存扣减（但「判断库存是否充足再扣减」不是原子的，需要用 Lua 脚本把判断和扣减放在一起）。

### 5.12 decrby(key, integer)：名称为 key 的 string 减少 integer

```bash
127.0.0.1:6379> decrby stock:sku1 3
(integer) 6
```

`DECRBY key decrement` 减去指定整数，返回新值。等价于 `INCRBY key -decrement`。

### 5.13 append(key, value)：名称为 key 的 string 的值附加 value

```bash
127.0.0.1:6379> append log:20261214 "line1\n"
(integer) 6
127.0.0.1:6379> append log:20261214 "line2\n"
(integer) 12
127.0.0.1:6379> get log:20261214
"line1\nline2\n"
```

`APPEND key value` 把 value 追加到 key 原有值的末尾，返回**追加后字符串的总长度**。key 不存在时相当于 `SET`（返回 value 的长度）。注意 `APPEND` 是 O(N) 操作，对很长的字符串频繁追加有性能代价。

### 5.14 substr(key, start, end)：返回名称为 key 的 string 的 value 的子串

命令的标准名称是 `GETRANGE`（旧别名 `SUBSTR` 仍可用，但已被视为废弃，新代码请用 `GETRANGE`）：

```bash
127.0.0.1:6379> set msg "hello world"
OK
127.0.0.1:6379> getrange msg 0 4
"hello"
127.0.0.1:6379> getrange msg -5 -1
"world"
127.0.0.1:6379> getrange msg 0 -1
"hello world"
```

- 下标从 0 开始，**区间是闭区间**（包含 start 和 end）。
- 支持负数下标，`-1` 表示最后一个字符。
- `start` 大于 `end` 时返回空字符串；越界会被自动截断到合法范围。
- 对应还有 `SETRANGE key offset value` 用于覆盖部分内容（会补 `\x00` 填充空洞）。
- 由于 Redis 字符串是二进制安全的，`GETRANGE` 可以安全处理 UTF-8 多字节字符之外的任意字节序列，但对中文按字节切会切出半个字符，需要客户端自己处理编码。

## 6. 对 List 操作的命令

List（列表）是**双向链表**（小数据量时用紧凑的 ziplist / quicklist 编码），元素有序、可重复，支持从两端高效地插入和弹出，时间复杂度 O(1)。常见用途：消息队列、最新动态列表、栈/队列、延迟任务。

### 6.1 rpush(key, value)：在名称为 key 的 list 尾添加一个值为 value 的元素

```bash
127.0.0.1:6379> rpush queue:email "mail1" "mail2"
(integer) 2
127.0.0.1:6379> lrange queue:email 0 -1
1) "mail1"
2) "mail2"
```

`RPUSH key value [value ...]` 从列表**右侧（尾部）**推入一个或多个元素，返回推入后列表的长度。key 不存在时自动创建；key 存在但类型不是 list 时报 `WRONGTYPE`。

### 6.2 lpush(key, value)：在名称为 key 的 list 头添加一个值为 value 的元素

```bash
127.0.0.1:6379> lpush queue:email "mail0"
(integer) 3
127.0.0.1:6379> lrange queue:email 0 -1
1) "mail0"
2) "mail1"
3) "mail2"
```

`LPUSH` 从**左侧（头部）**推入。多个参数时，元素会**依次**插入头部，最终顺序与参数顺序相反（这一点常被忽略）。`LPUSH` + `LPOP` 构成栈，`RPUSH` + `LPOP` 构成队列。

```text
List 的两端模型（下面用 LRANGE 看到的顺序 = 从左到右）

        头部（左）                        尾部（右）
   LPUSH ──►  [  mail0 | mail1 | mail2 ]  ◄── RPUSH
            ◄── LPOP              RPOP ──►

   栈（LIFO）：  LPUSH 写  +  LPOP 读        同一端进出
   队列（FIFO）：LPUSH 写  +  RPOP 读        一端进另一端出
                 RPUSH 写  +  LPOP 读        同理，方向相反

   组合技：
     RPOPLPUSH src dst    原子地「从 src 尾部取出 → 插到 dst 头部」
                          → 可靠队列（把消息搬进 processing 队列）
     LTRIM key 0 999      只保留最近 1000 条 → 定长列表/时间线
     BLPOP/BRPOP          队列空时阻塞等待，避免轮询（占用连接）
     LRANGE key 0 -1      全量拉取 → 大列表上会阻塞，改用分页

   坑：LPUSH 多个参数时顺序会反转
       LPUSH k a b c  →  列表变成 [c, b, a]
```

图解说明：

- List 的所有「快」操作都在**两端**：`LINDEX`/`LSET`/`LINSERT` 这类按位置的操作是 O(N)，大列表上会阻塞。
- 可靠队列的核心是 `RPOPLPUSH`（或 `BRPOPLPUSH`）的原子性：出队与备份在一步完成，worker 崩溃时消息仍留在「处理中」队列里。
- 定长列表靠 `LTRIM` 在写入后立刻裁剪；只写不裁会让队列无限增长直到撑爆内存。

### 6.3 llen(key)：返回名称为 key 的 list 的长度

```bash
127.0.0.1:6379> llen queue:email
(integer) 3
```

`LLEN` 返回列表元素个数，O(1)；key 不存在时返回 0。

### 6.4 lrange(key, start, end)：返回名称为 key 的 list 中 start 至 end 之间的元素

```bash
127.0.0.1:6379> lrange queue:email 0 -1     # 全部
1) "mail0"
2) "mail1"
3) "mail2"
127.0.0.1:6379> lrange queue:email 0 0      # 只要第一个
1) "mail0"
```

同样是**闭区间**，支持负数下标，`0 -1` 表示整个列表。分页取数据时用 `LRANGE key (page-1)*size (page*size-1)`，但注意深分页（start 很大）时 Redis 要遍历链表，成本 O(S+N)，效率会明显下降。

### 6.5 ltrim(key, start, end)：截取名称为 key 的 list

```bash
127.0.0.1:6379> lrange recent:1001 0 -1
1) "a"
2) "b"
3) "c"
4) "d"
127.0.0.1:6379> ltrim recent:1001 0 1
OK
127.0.0.1:6379> lrange recent:1001 0 -1
1) "a"
2) "b"
```

`LTRIM key start end` 只保留闭区间 `[start, end]` 内的元素，**区间外的元素被永久删除**，返回 `OK`。

经典模式：「只保留最近 N 条记录」——先 `LPUSH`，再 `LTRIM key 0 N-1`，两条命令配合即可实现定长的「最近 N 条」列表。注意 `LTRIM` 是 O(N)（N 为被删除元素数），并会触发内存回收，不宜在超长列表上高频调用。

### 6.6 lindex(key, index)：返回名称为 key 的 list 中 index 位置的元素

```bash
127.0.0.1:6379> lindex queue:email 0
"mail0"
127.0.0.1:6379> lindex queue:email -1
"mail2"
127.0.0.1:6379> lindex queue:email 99
(nil)
```

`LINDEX` 按下标取元素，O(N)（N 为下标距离），所以随机访问并不是 list 的强项；越界或 key 不存在返回 `nil`。如果业务需要大量按下标随机访问，应考虑改用其他结构。

### 6.7 lset(key, index, value)：给名称为 key 的 list 中 index 位置的元素赋值

```bash
127.0.0.1:6379> lset queue:email 1 "mailX"
OK
127.0.0.1:6379> lrange queue:email 0 -1
1) "mail0"
2) "mailX"
3) "mail2"
127.0.0.1:6379> lset queue:email 99 "x"
(error) ERR index out of range
```

`LSET` 修改指定下标的元素，返回 `OK`；下标越界时返回 `ERR index out of range`；key 不存在时返回 `ERR no such key`。

### 6.8 lrem(key, count, value)：删除 count 个 key 的 list 中值为 value 的元素

```bash
127.0.0.1:6379> rpush mylist a b a c a
(integer) 5
127.0.0.1:6379> lrem mylist 1 a     # 从头删 1 个 a
(integer) 1
127.0.0.1:6379> lrange mylist 0 -1
1) "b"
2) "a"
3) "c"
4) "a"
127.0.0.1:6379> lrem mylist -1 a    # 从尾删 1 个 a
(integer) 1
127.0.0.1:6379> lrem mylist 0 a     # 删除全部 a
(integer) 1
```

`count` 的符号决定方向：

- `count > 0`：从**表头**向表尾搜索，删除最多 count 个匹配元素。
- `count < 0`：从**表尾**向表头搜索，删除最多 |count| 个匹配元素。
- `count = 0`：删除**所有**匹配元素。

返回实际被删除的元素个数，O(N)。

### 6.9 lpop(key)：返回并删除名称为 key 的 list 中的首元素

```bash
127.0.0.1:6379> lpop queue:email
"mail0"
127.0.0.1:6379> lpop queue:email
"mailX"
127.0.0.1:6379> lpop emptykey
(nil)
```

`LPOP` 弹出并返回头部元素，O(1)；key 不存在或列表为空时返回 `nil`。Redis 6.2 起支持 `LPOP key count`，一次弹出多个元素。

### 6.10 rpop(key)：返回并删除名称为 key 的 list 中的尾元素

```bash
127.0.0.1:6379> rpop queue:email
"mail2"
```

`RPOP` 弹出尾部元素，语义与 `LPOP` 对称。

### 6.11 blpop(key1, key2, … key N, timeout)：lpop 命令的 block 版本

```bash
127.0.0.1:6379> blpop queue:email queue:sms 0
# 列表都为空，连接阻塞等待……
1) "queue:sms"      # 有元素被推入后返回
2) "msg-1"
(1.23s)             # 实际等待的秒数
```

`BLPOP` 在所有给定列表都为空时**阻塞当前连接**，直到有元素可用或超时。返回值是一个二元组：`[列表名, 元素值]`。

关键点：

- **按参数顺序**检查列表，第一个有元素的列表胜出。
- `timeout` 在 Redis 6+ 是浮点秒数，`0` 表示永久阻塞；更早版本只接受整数秒（以具体版本为准）。
- 被阻塞的连接会占用一个客户端名额（`INFO clients` 的 `blocked_clients`），大量阻塞连接需要调大 `maxclients`。
- 客户端断开或执行 `EXEC`/`DISCARD` 之外的命令（Redis 6.2+ 允许在阻塞状态下执行 `CLIENT UNBLOCK`）可解除阻塞。
- 阻塞式弹出是「可靠队列」的常见基础，但**不具备 ACK 机制**——元素一旦弹出就从 Redis 中消失，消费者崩溃会造成消息丢失。

### 6.12 brpop(key1, key2, … key N, timeout)：rpop 的 block 版本

```bash
127.0.0.1:6379> brpop queue:email 5
(nil)   # 5 秒内没有元素，超时返回 nil
```

`BRPOP` 从尾部阻塞弹出，其余行为与 `BLPOP` 完全一致。

### 6.13 rpoplpush(srckey, dstkey)：返回并删除名称为 srckey 的 list 的尾元素，并将该元素添加到名称为 dstkey 的 list 的头部

```bash
127.0.0.1:6379> rpush queue:pending "task1" "task2"
(integer) 2
127.0.0.1:6379> rpoplpush queue:pending queue:processing
"task2"
127.0.0.1:6379> lrange queue:processing 0 -1
1) "task2"
```

`RPOPLPUSH` 是一个**原子**操作：弹出源列表尾部元素并推入目标列表头部。

经典用途——**可靠队列**：消费者把任务从 `pending` 移到 `processing`；处理完成后从 `processing` 中 `LREM` 掉；如果消费者崩溃，任务还留在 `processing` 里，可以被「超时巡检」脚本捞出来重新放回 `pending`。

阻塞版本是 `BRPOPLPUSH srckey dstkey timeout`（Redis 6.2 起被 `BLMOVE` 取代，`BLMOVE src dst LEFT|RIGHT LEFT|RIGHT timeout` 提供了更灵活的方向控制）。

## 7. 对 Set 操作的命令

Set（集合）是**无序、不重复**的字符串集合，基于哈希表实现，成员判重和查找都是 O(1)。核心能力是集合运算：交集、并集、差集，天然适合实现「共同好友」「共同关注」「去重」这类需求。

```text
集合运算的三种形状

  A = {1,2,3,4}        B = {3,4,5,6}

  SINTER A B  交集  →  {3,4}      共同好友 / 共同关注 / 共同标签
  SUNION A B  并集  →  {1,2,3,4,5,6}   合并去重 / 全部标签
  SDIFF  A B  差集  →  {1,2}      「我有关注但对方没关注我」
                             （注意方向：A - B ≠ B - A）

  三个 STORE 变体：把结果写进一个新 key，而不是返回给客户端
    SINTERSTORE dst A B  → dst = {3,4}
    SUNIONSTORE dst A B
    SDIFFSTORE  dst A B
    用途：把 O(N) 的运算从「每次请求都算」变成「算一次存起来 + 读结果」

  代价与注意：
    · 复杂度与参与运算的集合大小成正比，大集合上会阻塞主线程
    · SMEMBERS / SINTER 返回值可能非常大 → 改 SSCAN 或限制数量
    · 全是整数且数量少时 set 内部用 intset，极其省内存
    · SPOP 随机删除、SADD/SREM 幂等（重复添加不报错）
```

图解说明：

- `SDIFF` 的**方向**最容易搞错：`SDIFF A B` 是「在 A 里但不在 B 里」，调换参数结果完全不同。
- `*STORE` 变体是把慢运算「物化」成键的常用手法，配合 TTL 可以把重计算挪到低峰期或后台任务。
- 集合运算在百万级集合上都是 O(N) 级阻塞操作，生产上应离线计算后缓存结果，而不是让用户请求直接触发。

### 7.1 sadd(key, member)：向名称为 key 的 set 中添加元素 member

```bash
127.0.0.1:6379> sadd tags:post:1 "redis" "nosql" "cache"
(integer) 3
127.0.0.1:6379> sadd tags:post:1 "redis"
(integer) 0      # 已存在，不会重复添加
```

`SADD` 返回**实际新增**的成员数（已存在的不计数）。可一次传多个成员。

### 7.2 srem(key, member)：删除名称为 key 的 set 中的元素 member

```bash
127.0.0.1:6379> srem tags:post:1 "cache"
(integer) 1
127.0.0.1:6379> srem tags:post:1 "nosuch"
(integer) 0
```

`SREM` 返回实际被删除的成员数，不存在的成员不报错。

### 7.3 spop(key)：随机返回并删除名称为 key 的 set 中一个元素

```bash
127.0.0.1:6379> spop lottery
"user:1007"
127.0.0.1:6379> spop lottery 3    # Redis 3.2+ 支持一次弹出多个
1) "user:1002"
2) "user:1005"
3) "user:1009"
```

`SPOP` 随机弹出并返回成员，集合为空或不存在时返回 `nil`。带 `count` 参数时（Redis 3.2+）返回多个成员。

适用场景：抽奖、随机发券、从候选池中「不重复地」取样。注意它**不保证均匀分布的密码学强度**，仅是伪随机。

### 7.4 smove(srckey, dstkey, member)：移到集合元素

```bash
127.0.0.1:6379> smove set:pending set:done "task-1"
(integer) 1
```

`SMOVE` 把成员从源集合**原子地**移到目标集合，返回 1 表示成功；成员不在源集合中时返回 0。源集合和目标集合相同则不做任何事（返回 0）。如果目标集合中已存在该成员，成员会被从源集合移除但目标集合不变（返回 1）。

### 7.5 scard(key)：返回名称为 key 的 set 的基数

```bash
127.0.0.1:6379> scard tags:post:1
(integer) 2
```

`SCARD` 返回成员数量，O(1)；key 不存在时返回 0。注意集合的基数是精确值（Redis 的 HyperLogLog 是另一个结构，`PFCOUNT` 才是估算）。

### 7.6 sismember(key, member)：member 是否是名称为 key 的 set 的元素

```bash
127.0.0.1:6379> sismember tags:post:1 "redis"
(integer) 1
127.0.0.1:6379> sismember tags:post:1 "mysql"
(integer) 0
```

`SISMEMBER` 是 O(1) 的成员判断，返回 1 或 0。Redis 6.2+ 增加了 `SMISMEMBER key member [member ...]`，一次返回多个成员的判断结果。

### 7.7 sinter(key1, key2, … key N)：求交集

```bash
127.0.0.1:6379> sadd friends:1 "alice" "bob" "carol"
(integer) 3
127.0.0.1:6379> sadd friends:2 "bob" "carol" "dave"
(integer) 3
127.0.0.1:6379> sinter friends:1 friends:2
1) "bob"
2) "carol"
```

`SINTER` 返回所有给定集合的交集（同时属于所有集合的成员）。结果**无序**，客户端如需排序要自己排。

性能提示：Redis 会按集合基数从小到大排序后依次求交，因此把**小集合放前面**通常更快。交集运算最坏情况是 O(N * M)，在百万级集合上要谨慎。

### 7.8 sinterstore(dstkey, (keys))：求交集并将交集保存到 dstkey 的集合

```bash
127.0.0.1:6379> sinterstore common:1:2 friends:1 friends:2
(integer) 2
127.0.0.1:6379> smembers common:1:2
1) "bob"
2) "carol"
```

`SINTERSTORE destination key [key ...]` 把交集结果**存入** destination，返回交集的元素个数。如果 destination 已存在，会被**整体覆盖**。适合把「计算成本高但可缓存」的交集结果物化下来，避免每次请求都重算。

### 7.9 sunion(key1, (keys))：求并集

```bash
127.0.0.1:6379> sunion friends:1 friends:2
1) "alice"
2) "bob"
3) "carol"
4) "dave"
```

`SUNION` 返回所有给定集合的并集（去重后的全部成员），复杂度 O(N)，N 为所有集合元素总数。

### 7.10 sunionstore(dstkey, (keys))：求并集并将并集保存到 dstkey 的集合

```bash
127.0.0.1:6379> sunionstore all:friends friends:1 friends:2
(integer) 4
```

与 `SINTERSTORE` 对应：把并集结果存入 destination，返回成员个数。

### 7.11 sdiff(key1, (keys))：求差集

```bash
127.0.0.1:6379> sdiff friends:1 friends:2
1) "alice"
```

`SDIFF` 返回**第一个**集合中有、而其他集合中都没有的成员。注意差集是**有方向**的，参数顺序不能调换：`SDIFF friends:2 friends:1` 得到的是 `dave`。

### 7.12 sdiffstore(dstkey, (keys))：求差集并将差集保存到 dstkey 的集合

```bash
127.0.0.1:6379> sdiffstore only:1 friends:1 friends:2
(integer) 1
```

把差集结果存入 destination，返回成员个数。典型用途：「我关注了但对方没关注我的人」「还没读过的消息」。

### 7.13 smembers(key)：返回名称为 key 的 set 的所有元素

```bash
127.0.0.1:6379> smembers tags:post:1
1) "redis"
2) "nosql"
```

`SMEMBERS` 返回集合中全部成员，O(N)。**对大集合要非常小心**：一次返回上百万元素会长时间阻塞 Redis 并撑爆客户端内存。大集合遍历请用 `SSCAN cursor MATCH pattern COUNT n`。

### 7.14 srandmember(key)：随机返回名称为 key 的 set 的一个元素

```bash
127.0.0.1:6379> srandmember lottery
"user:1003"
127.0.0.1:6379> srandmember lottery 2     # Redis 2.6+ 支持 count
1) "user:1003"
2) "user:1008"
```

`SRANDMEMBER` 随机返回成员但**不删除**，与 `SPOP` 的区别就在这里。`count` 的语义：

- `count` 为正：返回不重复的成员，最多 count 个（不超过集合大小）。
- `count` 为负：允许重复，返回 |count| 个元素（可能重复），用于「有放回抽样」。

## 8. 对 Hash 操作的命令

Hash（哈希）把一个 key 组织成「字段（field）→ 值（value）」的映射表，适合存储对象的属性。相比「一个对象拆成 N 个 string key」，hash 能把相关字段聚合在一个 key 下、便于整体过期，也更省内存（取决于编码）。

### 8.1 hset(key, field, value)：向名称为 key 的 hash 中添加元素 field

```bash
127.0.0.1:6379> hset user:1001 name "张三"
(integer) 1
127.0.0.1:6379> hset user:1001 name "李四"
(integer) 0      # 字段已存在，更新不计入新增
127.0.0.1:6379> hset user:1001 age 30 city "Beijing"   # Redis 4.0+ 支持多字段
(integer) 2
```

`HSET` 返回**新增字段**的个数；更新已有字段时返回 0。Redis 4.0 起 `HSET` 支持一次设置多个字段，`HMSET` 因此被标记为废弃（但仍可用）。

### 8.2 hget(key, field)：返回名称为 key 的 hash 中 field 对应的 value

```bash
127.0.0.1:6379> hget user:1001 name
"李四"
127.0.0.1:6379> hget user:1001 nosuchfield
(nil)
```

`HGET` 返回字段的值，O(1)；字段或 key 不存在返回 `nil`。

### 8.3 hmget(key, (fields))：返回名称为 key 的 hash 中 field i 对应的 value

```bash
127.0.0.1:6379> hmget user:1001 name age city
1) "李四"
2) "30"
3) "Beijing"
127.0.0.1:6379> hmget user:1001 name nosuch
1) "李四"
2) (nil)
```

`HMGET key field [field ...]` 一次取回多个字段，返回顺序与请求顺序一致，不存在的字段返回 `nil` 而不报错。这是 hash 相比「多个 string key」的一大优势——一次往返取齐一个对象的多个属性。

### 8.4 hmset(key, (fields))：向名称为 key 的 hash 中添加元素 field

```bash
127.0.0.1:6379> hmset user:1002 name "王五" age 25 city "Shanghai"
OK
```

`HMSET key field value [field value ...]` 一次设置多个字段，总是返回 `OK`（无法从返回值区分是新增还是更新）。**Redis 4.0 起推荐改用 `HSET` 多字段形式**，因为它返回新增字段数，信息量更大。

### 8.5 hincrby(key, field, integer)：将名称为 key 的 hash 中 field 的 value 增加 integer

```bash
127.0.0.1:6379> hincrby post:1:stats views 1
(integer) 1
127.0.0.1:6379> hincrby post:1:stats views 99
(integer) 100
127.0.0.1:6379> hincrby post:1:stats likes -2
(integer) -2
```

`HINCRBY` 对字段值做**原子**整数加减，字段不存在时视为 0。返回新值。与 `INCRBY` 一样，值必须是合法整数，溢出或非数字会报错。

`HINCRBYFLOAT key field increment` 支持浮点数。这是实现「每个用户/每篇文章的计数器」的标准做法——所有计数聚合在一个 hash 里，避免产生海量的独立 key。

### 8.6 hexists(key, field)：名称为 key 的 hash 中是否存在键为 field 的域

```bash
127.0.0.1:6379> hexists user:1001 name
(integer) 1
127.0.0.1:6379> hexists user:1001 email
(integer) 0
```

`HEXISTS` 判断字段是否存在，返回 1 或 0，O(1)。

### 8.7 hdel(key, field)：删除名称为 key 的 hash 中键为 field 的域

```bash
127.0.0.1:6379> hdel user:1001 city
(integer) 1
127.0.0.1:6379> hdel user:1001 city
(integer) 0
127.0.0.1:6379> hdel user:1001 name age      # 支持多字段
(integer) 2
```

`HDEL` 删除一个或多个字段，返回实际删除的个数。当 hash 的最后一个字段被删除后，整个 key 会被自动移除。

### 8.8 hlen(key)：返回名称为 key 的 hash 中元素个数

```bash
127.0.0.1:6379> hlen user:1002
(integer) 3
```

`HLEN` 返回字段数量，O(1)；key 不存在返回 0。

### 8.9 hkeys(key)：返回名称为 key 的 hash 中所有键

```bash
127.0.0.1:6379> hkeys user:1002
1) "name"
2) "age"
3) "city"
```

`HKEYS` 返回所有字段名，O(N)。**大 hash 上调用有阻塞风险**，遍历请用 `HSCAN cursor MATCH pattern COUNT n`。

### 8.10 hvals(key)：返回名称为 key 的 hash 中所有键对应的 value

```bash
127.0.0.1:6379> hvals user:1002
1) "王五"
2) "25"
3) "Shanghai"
```

`HVALS` 返回所有字段的值，O(N)。注意它不返回字段名，无法与值对应起来，通常要配合 `HKEYS` 或直接用 `HGETALL`。

### 8.11 hgetall(key)：返回名称为 key 的 hash 中所有的键（field）及其对应的 value

```bash
127.0.0.1:6379> hgetall user:1002
1) "name"
2) "王五"
3) "age"
4) "25"
5) "city"
6) "Shanghai"
```

`HGETALL` 返回**扁平数组**：字段名、值、字段名、值…… 交替排列，顺序不保证。客户端通常要转成字典：

```python
import redis
r = redis.Redis(decode_responses=True)
user = r.hgetall("user:1002")   # {'name': '王五', 'age': '25', 'city': 'Shanghai'}
```

注意：

- `HGETALL` 是 O(N)，字段数很多（数万以上）时会造成明显阻塞，此时应改用 `HSCAN`。
- Redis 4.0 提供了 `HGETALL` 的替代 `HGETALL` 无直接替代，但可以用 `HRANDFIELD`（6.2+）做随机取字段、用 `HSCAN` 做分批遍历。
- **所有值都是字符串**：写入的整数 `25` 读回来是 `"25"`，客户端需要自己转换类型。

## 9. 常见问题与注意事项

### 9.1 命令的时间复杂度

Redis 是单线程处理命令的（网络 IO 在 Redis 6 之后引入了多线程，但命令执行仍是单线程），所以**一条慢命令会阻塞所有后续请求**。务必记住几条「危险命令」：

| 命令 | 复杂度 | 风险 |
| --- | --- | --- |
| `KEYS *` | O(N) | 全库遍历，大库上可阻塞数秒 |
| `SMEMBERS` / `HGETALL` / `HKEYS` / `HVALS` | O(N) | 大集合一次性返回 |
| `SUNION` / `SINTER` / `SDIFF` | O(N) 或 O(N*M) | 集合运算，大集合上很慢 |
| `LRANGE key 0 -1` | O(N) | 大列表全量拉取 |
| `DEL`（大 key） | O(N) | 同步回收内存，改用 `UNLINK` |
| `FLUSHALL` / `FLUSHDB` | O(N) | 清空数据，加 `ASYNC` 缓解 |
| `MONITOR` | — | 持续输出，吞吐大幅下降 |

替代方案是 **SCAN 家族**（`SCAN`、`SSCAN`、`HSCAN`、`ZSCAN`）和**异步删除**（`UNLINK`、`FLUSHDB ASYNC`）。

```mermaid
flowchart TD
    A["想做的事"] --> B{"需要遍历全库 / 全集合?"}
    B -->|是| C{"只是想知道有多少?"}
    C -->|是| D["DBSIZE（O(1)）/ LLEN / SCARD / HLEN"]
    C -->|否，要拿到元素| E{"只按前缀匹配?"}
    E -->|是| F["SCAN cursor MATCH prefix* COUNT 100"]
    E -->|否，按某种条件筛| G["SCAN 出候选再在客户端过滤<br/>或离线任务预计算"]
    B -->|否| H{"要删除大量 key / 大对象?"}
    H -->|是| I["UNLINK key（异步释放内存）<br/>或 FLUSHDB ASYNC"]
    H -->|否| J{"要读整个大集合?"}
    J -->|是| K["HSCAN / SSCAN / ZSCAN 分批读<br/>或改成按需 HGET / SMISMEMBER"]
    J -->|否| L["正常命令，直接用"]
    F --> M["注意：SCAN 可能返回重复元素<br/>客户端要自己去重"]
    K --> M
```

图解说明：

- 危险命令的共同点是「**一次性遍历或一次性返回全部**」，替代思路只有两条：**分批（SCAN 家族）** 与 **异步化（UNLINK / ASYNC）**。
- `SCAN` 的游标不是「页码」，每次返回的 `cursor` 要原样传回去，直到返回 0 才算遍历完；期间新写入或删除的键可能返回也可能不返回，因此不能用来做精确统计。
- 生产环境的最终防线是权限：`KEYS`、`FLUSHALL`、`CONFIG` 这类命令应当通过 ACL 或 `rename-command` 直接禁用，而不是靠开发者自觉。

### 9.2 类型错误

对已有类型不匹配的 key 执行命令会得到：

```text
(error) WRONGTYPE Operation against a key holding the wrong kind of value
```

这是保护机制而不是 bug。设计 key 时用统一的前缀规则（如 `user:1001:profile` 存 hash、`user:1001:friends` 存 set），可以有效避免类型冲突。

### 9.3 返回值类型容易混淆

- `EXISTS` 返回**个数**，不是布尔。
- `SADD` / `SREM` / `HDEL` / `DEL` 返回**实际生效的个数**。
- `SETNX` / `MSETNX` / `RENAME` 类的条件命令返回 1/0 而不是 `OK`。
- `INCR` 系列返回**新值**。
- 不存在的 key 在 `GET`/`HGET`/`LPOP` 中返回 `nil`，在 `LLEN`/`SCARD`/`HLEN` 中返回 0，在 `TTL` 中返回 -2。

### 9.4 多数据库与集群

`SELECT`、`MOVE` 在 Redis Cluster 中不可用。集群通过 **hash slot** 分片，一个 key 只会落在一个节点上，所以多 key 命令（`MGET`、`MSET`、`SUNION` 等）要求所有 key 在同一个 slot，否则返回 `CROSSSLOT Keys in request don't hash to the same slot`。解决方案是用 **hash tag**：`{user1001}:profile` 与 `{user1001}:friends` 因为 `{...}` 部分相同而落在同一个 slot。

### 9.5 命令重命名与安全

生产环境建议通过配置文件重命名或禁用高危命令：

```text
rename-command FLUSHALL ""
rename-command FLUSHDB ""
rename-command KEYS ""
rename-command CONFIG ""
```

Redis 6+ 更推荐用 ACL 精细控制：

```text
user app on >strongpassword ~app:* &* +@read +@write -keys -flushall -config
```

### 9.6 版本差异提醒

- `SLAVEOF` → 新代码用 `REPLICAOF`（Redis 5.0+）。
- `HMSET` → 已被 `HSET` 多字段形式取代（Redis 4.0+）。
- `SUBSTR` → 用 `GETRANGE`；`SETEX` → 可用 `SET ... EX` 替代。
- `RPOPLPUSH` → 可用 `BLMOVE` / `LMOVE`（Redis 6.2+）。
- `SET key value GET`、`EXAT`、`KEEPTTL` 等选项自 Redis 6.0/6.2 起可用。
- `BLPOP` 的 `timeout` 在 Redis 6+ 支持小数。
- `LPOP`/`SPOP` 的 `count` 参数分别在 Redis 6.2 / 3.2 起可用。

以上均**以具体版本为准**，升级前请在测试环境用 `COMMAND DOCS <命令>` 或 `help <命令>` 核对。

## 10. 小结

本篇按功能分组梳理了 Redis 的常用指令，核心脉络可以这样记：

1. **连接与管理**：`redis-cli -h -p -a` 连接，`AUTH` 认证，`QUIT` 断开；`INFO`、`CONFIG`、`MONITOR` 负责观察与调优。
2. **持久化**：`SAVE` 同步阻塞、`BGSAVE` 异步 fork、`LASTSAVE` 查时间戳、`SHUTDOWN` 优雅关闭。
3. **key 层面**：`EXISTS`/`DEL`/`TYPE`/`EXPIRE`/`TTL`/`RENAME` 负责生命周期管理，`KEYS` 要谨慎、`SCAN` 更安全。
4. **String**：最基础也最灵活，`SET` 的 `NX/EX/XX` 组合是分布式锁的基石，`INCR` 系列是计数器的根基。
5. **List**：两端 O(1) 的队列/栈，`BLPOP` 阻塞弹出、`RPOPLPUSH` 构成可靠队列，`LTRIM` 做定长列表。
6. **Set**：无序去重 + 集合运算，`SINTER`/`SUNION`/`SDIFF` 的 `STORE` 变体可以物化结果。
7. **Hash**：对象属性的最佳载体，`HMGET` 一次取多字段、`HINCRBY` 做字段级原子计数。

掌握这些命令的**复杂度、原子性和返回值语义**，比死记命令名更重要——因为 Redis 的性能问题和数据正确性问题，几乎都源于「在错误的地方用了 O(N) 命令」或「误以为某个操作是原子的」。实际使用时，配合 `COMMAND DOCS` 和官方文档按版本核对，是最稳妥的做法。

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
