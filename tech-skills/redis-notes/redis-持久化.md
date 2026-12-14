---
title: redis<持久化>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<持久化>

## 一、背景：内存数据库为什么需要持久化

Redis 是内存数据结构服务器，数据主要放在内存中，因此读写极快。但内存有两个致命弱点：**进程退出或机器重启后数据全部丢失**；**容量受内存限制**。对于只把 Redis 当缓存用的场景，丢数据可以接受；但如果 Redis 承担了会话存储、消息队列、计数器、排行榜甚至部分"主数据"的角色，就必须考虑把数据落到硬盘上。

redis提供了两种不同的持久化方法来将数据存储到硬盘里面。

1.一种方法叫快照（snapshotting），它可以将存在于某一时刻的所有数据都写入硬盘。

2.另一种方法叫只追加文件（append-only file，AOF），它会在执行写命令时，将被执行的写命令复制到硬盘里面。

这两种持久化方法既可以同时使用，又可以单独使用，在某种情况下，甚至可以两种方法都不使用，具体选择哪种持久化方法需要根据实际情况来决定。

一句话概括两者的取舍：**RDB 是"某一时刻的数据副本"，恢复快、文件紧凑，但会丢最后一次快照之后的数据；AOF 是"写命令的流水账"，数据丢失窗口小，但文件大、恢复慢。** 常见组合是同时开启 RDB 与 AOF（Redis 启动时优先加载 AOF），既享受 RDB 的快速恢复，又把丢失窗口压到很小。

## 二、RDB 快照持久化

### 2.1 触发快照的五种方式

创建快照的办法有几种：BGSAVE、SAVE

1.客户端可以通过向Redis发送BGSAVE命令来创建一个快照。对于支持BGSAVE命令的平台来说（基本上所有平台都支持，除了Windows平台），Redis会调用fork来创建一个子进程，然后子进程负责将快照写入硬盘，而父进程则继续处理命令请求。

2.客户端还可以通过向Redis发送SAVE命令来创建一个快照，接到SAVE命令的Redis服务器在快照创建完毕之前将不再响应任何其他命令。SAVE命令并不常用，我们通常只会在没有足够内存去执行BGSAVE命令的情况下，又或者即使等待持久化操作执行完毕也无所谓的情况下，才会去使用这个命令。

3.如果用户设置了save配置选项，比如save 60 10000，那么从Redis最近一次创建快照之后开始算起，当"60秒之内有10000次写入"这个条件被满足时，Redis就会自动触发BGSAVE命令。如果用户设置了多个save配置选项，那么当任意一个save配置选项所设置的条件被满足时，Redis就会触发一次BGSAVE命令。

4.当Redis通过SHUTDOWN命令接受到关闭服务器的请求时，或者接受到标准TERM信号时，会执行一个SAVE命令，阻塞所有客户端，不再执行客户端发送的任何命令，并在SAVE命令执行完毕之后关闭服务器。

5.当一个Redis服务器连接另一个Redis服务器，并向对方发送SYNC命令来开始一次复制操作的时候，如果主服务器目前没有在执行BGSAVE操作，或者主服务器并非刚刚执行完BGSAVE操作，那么主服务器就会执行BGSAVE命令。

### 2.2 BGSAVE 的工作原理：fork 与写时复制

`BGSAVE` 的关键在于 **fork**：

- 父进程 fork 出子进程后，子进程拥有父进程内存的"视图"。现代操作系统不会真的复制一份内存，而是让父子进程共享物理内存页，并把这些页标记为**只读**；
- 子进程负责把这份"某一时刻的内存镜像"序列化成 RDB 文件并写入磁盘，因此**它看到的数据是 fork 那一瞬间的快照**，这保证了 RDB 文件内部的一致性；
- 父进程继续处理命令请求。当父进程要修改某个内存页时，操作系统会先复制出该页（**写时复制，copy-on-write**），父进程在副本上修改，子进程仍看到旧页。因此快照的一致性与"父进程继续服务"可以同时成立。

由此带来两个必须注意的代价：

1. **fork 本身会短暂阻塞主线程**。fork 需要复制页表，数据量越大、内存占用越高，fork 耗时越长（通常在几毫秒到几十毫秒量级，内存极大时更明显）；
2. **写时复制会额外消耗内存**。快照期间写入越多，复制出的页面越多，最坏情况下内存占用可能接近翻倍。如果机器内存紧张，可能触发 OOM，导致 Redis 被系统杀掉。

### 2.3 save 配置选项

```text
# 格式：save <秒数> <写入次数>
# 含义：在 <秒数> 秒内发生了至少 <写入次数> 次写操作，就触发一次 BGSAVE
save 60 10000
```

- 可以配置多行 `save`，任意一行条件满足即触发；
- 把 `save` 配置为空（`save ""`）可以**完全关闭自动快照**；
- Redis 默认的 `save` 配置在不同版本中并不相同（例如早期常见的 `save 900 1` / `save 300 10` / `save 60 10000`，较新版本有不同的默认值），**以具体版本为准**，可通过 `CONFIG GET save` 查看当前生效的配置。

常用命令：

```bash
# 查看当前 save 配置
redis-cli CONFIG GET save

# 在线关闭自动快照（写入空字符串）
redis-cli CONFIG SET save ""

# 手动触发后台快照
redis-cli BGSAVE
# 输出：Background saving started

# 同步快照（阻塞，直到完成）
redis-cli SAVE
# 输出：OK

# 查看最近一次成功生成 RDB 的时间戳（Unix 秒）
redis-cli LASTSAVE
```

### 2.4 相关配置项

```text
# RDB 文件名
dbfilename dump.rdb

# RDB/AOF 存放目录
dir /var/lib/redis

# 是否对 RDB 做 LZF 压缩（省空间、费 CPU）
rdbcompression yes

# 是否在 RDB 文件末尾写入校验和（便于检测损坏）
rdbchecksum yes

# BGSAVE 失败时是否拒绝写入（默认 yes，防止数据在无备份的情况下继续丢失）
stop-writes-on-bgsave-error yes
```

### 2.5 RDB 的优缺点

优点：

- 文件紧凑，同一时刻的全量数据只需一份文件，便于备份、迁移、离线分析；
- 恢复时直接把文件读进内存，**速度远快于重放 AOF**；
- 主进程基本不受写盘影响（除了 fork 的短暂阻塞）。

缺点：

- **会丢失数据**：两次快照之间发生的数据变更，在进程崩溃或断电时会全部丢失；
- 快照期间 fork 与 COW 会带来延迟抖动与内存压力；
- 大数据集上生成快照的耗时较长。

## 三、AOF 只追加文件持久化

### 3.1 AOF 的基本原理

AOF 不存数据快照，而是**记录写命令**：每当 Redis 执行一条会改变数据的命令，就把这命令按 Redis 协议格式追加到 AOF 文件末尾。重启时 Redis 重新读入 AOF，把里面的命令**重放**一遍，即可重建数据集。

关键性质：

- AOF 是**追加写**，不需要像 RDB 那样全量重写，因此对磁盘是顺序写；
- 追加写不需要 fork（但 AOF 重写需要，见下文），所以没有 fork 带来的内存翻倍风险；
- 只记录"写命令"，读命令不记录；`EXPIRE` 等会改变数据状态的命令同样会被记录。

### 3.2 开启与同步策略

```text
# 是否开启 AOF（默认 no）
appendonly yes

# AOF 文件名
appendfilename "appendonly.aof"

# 同步策略：always / everysec / no
appendfsync everysec
```

三种 `appendfsync` 策略：

| 策略 | 含义 | 数据安全 | 性能 |
| --- | --- | --- | --- |
| `always` | 每执行一条写命令就 fsync 一次 | 最安全，最多丢一条命令 | 最慢，磁盘 IO 成为瓶颈 |
| `everysec` | 每秒 fsync 一次（默认值） | 最多丢失约 1 秒的数据 | 性能与安全性折中，**推荐** |
| `no` | 不主动 fsync，交给操作系统决定何时刷盘 | 丢失量取决于系统，通常更多 | 最快 |

说明：

- `everysec` 是官方推荐的生产默认值；
- `always` 理论最安全，但实际安全性还取决于磁盘/控制器是否真的落盘，且性能代价大；
- `no` 模式下若系统崩溃，可能丢失较多数据。

常用命令：

```bash
# 手动触发 AOF 重写
redis-cli BGREWRITEAOF
# 输出：Background append only file rewriting started

# 查看持久化状态
redis-cli INFO persistence
```

`INFO persistence` 中常见字段（字段名随版本略有差异）：

```text
# Persistence
loading:0
rdb_bgsave_in_progress:0
rdb_last_save_time:1765600000
rdb_last_bgsave_status:ok
aof_enabled:1
aof_rewrite_in_progress:0
aof_last_write_status:ok
aof_last_bgrewrite_status:ok
```

- `rdb_bgsave_in_progress:1` 表示正在生成 RDB；
- `aof_rewrite_in_progress:1` 表示正在重写 AOF；
- `*_status` 为 `ok` 表示最近一次操作成功，若出现错误应立即排查。

### 3.3 AOF 重写：BGREWRITEAOF

AOF:BGREWRITEAOF

这个命令通过移除AOF文件中的冗余命令来重写AOF文件，使AOF文件的体积变得尽可能地小。BGREWRITEAOF的工作原理和BGSAVE创建快照的工作原理非常相似：Redis会创建一个子进程，然后由子进程负责对AOF文件进行重写。因为AOF重写也需要用到子进程，所以快照持久化因为创建子进程而导致的性能问题和内存占用问题，在AOF持久化中也同样存在。

为什么需要重写？因为 AOF 是追加式的，运行越久文件越大，其中包含大量**冗余**命令，例如对同一个 key 反复 `SET`、对计数器反复 `INCR`、以及早已过期的 key 的写入。重写时 Redis 并不去"整理旧文件"，而是**根据当前内存中的数据集重新生成一份最短的命令序列**（例如一个被 `INCR` 了 1000 次的计数器，重写后只需要一条 `SET counter 1000`），然后用新文件替换旧文件。

重写过程的细节：

1. 主进程 fork 出子进程；
2. 子进程根据 fork 那一刻的内存状态生成新的 AOF 文件；
3. 重写期间主进程继续处理写命令，这些新命令被写入**重写缓冲区（rewrite buffer）**，同时仍按正常策略写旧 AOF（保证重写期间崩溃也不丢数据）；
4. 子进程完成后通知主进程，主进程把重写缓冲区中的命令追加到新 AOF 末尾；
5. 主进程原子地用新 AOF 替换旧 AOF（通过重命名文件）。

由于使用了 fork，重写同样会遭遇 fork 阻塞与写时复制的内存开销。

自动重写由以下配置控制：

```text
# AOF 文件体积相比上次重写后增长多少百分比时触发重写（默认 100，即翻倍）
auto-aof-rewrite-percentage 100

# AOF 文件体积至少达到多少才允许触发自动重写（默认 64mb）
auto-aof-rewrite-min-size 64mb
```

两个条件需要**同时满足**才会触发。设置 `auto-aof-rewrite-percentage 0` 可以关闭自动重写。

### 3.4 混合持久化

Redis 4.0 之后提供了**混合持久化**：开启后，重写产生的 AOF 文件**前半部分是 RDB 格式的快照**（相当于一次全量数据压缩），后半部分是重写之后新增的增量 AOF 命令。这样既保留了 AOF 数据丢失窗口小的优点，又解决了"重启时重放一个巨大的 AOF 太慢"的问题。

```text
# 是否在 AOF 重写时使用 RDB 前缀（默认 yes，具体以版本为准）
aof-use-rdb-preamble yes
```

代价是文件不再是一份"纯文本命令流"，人工阅读与手工修补的便利性下降。

### 3.5 AOF 文件损坏的修复

AOF 是追加写，进程被强杀或磁盘写满时，文件末尾可能出现不完整的命令。Redis 启动加载 AOF 时若发现尾部不完整，默认会拒绝启动并提示使用 `redis-check-aof` 修复：

```bash
# 检查 AOF 文件
redis-check-aof appendonly.aof

# 修复（会截断末尾不完整的命令，可能丢失最后一小段数据）
redis-check-aof --fix appendonly.aof
```

RDB 文件同理，可用 `redis-check-rdb` 检查。

## 四、恢复流程与两种方式的取舍

### 4.1 启动时的加载顺序

Redis 启动时：

1. 如果开启了 AOF（`appendonly yes`）且 AOF 文件存在，**优先加载 AOF**，忽略 RDB；
2. 否则，如果 RDB 文件存在，则加载 RDB；
3. 都不存在则以空数据集启动。

因此在"同时开启两种持久化"的部署中，RDB 主要用于备份与快速迁移，真正决定数据完整性的是 AOF。**特别注意**：把 `appendonly` 从 `no` 改成 `yes` 后，首次启动时 Redis 会加载已有的 RDB 并开始写 AOF；反过来关闭 AOF 时要确认数据是否需要先落成 RDB，避免误以为数据还在。

### 4.2 如何选择

| 维度 | RDB | AOF |
| --- | --- | --- |
| 数据丢失窗口 | 上次快照之后的所有写入 | `everysec` 约 1 秒，`always` 接近 0 |
| 文件体积 | 小（紧凑二进制、可压缩） | 大（命令流水，需重写压缩） |
| 恢复速度 | 快 | 慢（需重放命令），混合持久化可改善 |
| 运行期开销 | fork + COW，周期性抖动 | 每条写命令追加写，fsync 有成本 |
| 可读性 | 二进制，不可读 | 文本协议（未启用混合持久化时可读） |
| 适用场景 | 备份、灾备、对丢失不敏感的缓存 | 对数据完整性要求高的业务 |

常见实践：

- **只当缓存用**：可以两种都不开，或只开 RDB 降低内存数据丢失的影响；
- **一般业务**：RDB + AOF（`everysec`）+ 混合持久化；
- **对丢失零容忍的少量数据**：AOF `always`，但要评估磁盘性能，并考虑用事务/主从/哨兵做冗余，因为持久化只解决"进程重启/断电"，不解决"磁盘损坏"。

## 五、典型示例

```bash
# 1) 查看当前持久化配置
redis-cli CONFIG GET save
redis-cli CONFIG GET appendonly
redis-cli CONFIG GET appendfsync

# 2) 手动触发一次后台快照
redis-cli BGSAVE
# 输出：Background saving started

# 3) 观察快照进度（等待 rdb_bgsave_in_progress 变回 0）
redis-cli INFO persistence

# 4) 手动触发一次 AOF 重写
redis-cli BGREWRITEAOF
# 输出：Background append only file rewriting started

# 5) 查看最近一次成功保存的时间
redis-cli LASTSAVE
```

`LASTSAVE` 返回的是 Unix 时间戳（秒），可与当前时间相减判断距离上次落盘过去了多久。

## 六、常见问题与注意事项

1. **fork 失败的典型原因**：系统内存不足，或内核的内存过量提交策略限制过严。常见的做法是把 `vm.overcommit_memory` 设为 `1`（允许过量提交），以避免 `BGSAVE`/`BGREWRITEAOF` 时 fork 失败；具体设置方式与建议值请以官方文档与实际内核版本为准。
2. **磁盘写满**：RDB/AOF 写不进去会导致 `BGSAVE` 失败（若 `stop-writes-on-bgsave-error yes` 则开始拒绝写入），AOF 写入失败同样会拒绝写命令。务必对数据目录做容量监控与告警。
3. **不要用 `kill -9` 关闭 Redis**。应使用 `SHUTDOWN`（会先落盘再退出），否则可能丢失数据并损坏 AOF/RDB 文件。
4. **快照与 AOF 重写不要同时高频发生**。两者都会 fork 子进程，同时进行会显著放大内存与延迟；合理设置 `save` 与 `auto-aof-rewrite-*` 参数。
5. **AOF 重写期间磁盘占用会临时翻倍**（新旧两份文件同时存在），要预留空间。
6. **RDB 无法做到"零丢失"**。如果业务要求"已确认的写入绝不丢"，必须用 AOF（`everysec` 或 `always`），并配合主从复制做冗余。
7. **持久化不等于备份**。RDB/AOF 文件与 Redis 数据放在同一块盘上，磁盘损坏同样会丢数据；应定期把 RDB 文件复制到独立存储或对象存储上。
8. **注意 COW 的内存放大**。在写密集的时段做快照，内存占用可能明显上升；避免把 `maxmemory` 设得过于接近物理内存。
9. **配置变更后要验证**。修改 `save`、`appendonly`、`appendfsync` 等配置后，应通过 `INFO persistence` 与日志确认实际生效情况；部分配置需要重启才能生效，**以具体版本为准**。
10. **主从复制中的持久化陷阱**：如果为了减轻主服务器磁盘压力而关闭主服务器持久化，主服务器重启后数据为空，可能通过同步把从服务器的数据一并清空。

## 七、小结

- Redis 提供两种持久化：**RDB 快照**（某一时刻全量数据）与 **AOF 只追加文件**（写命令流水），可以同时使用、单独使用或都不用。
- RDB 的触发方式有五种：`BGSAVE`（fork 子进程，不阻塞主进程）、`SAVE`（阻塞直到完成）、`save` 配置条件自动触发、`SHUTDOWN`/TERM 信号时执行 SAVE、复制时主服务器按需 BGSAVE。
- AOF 通过 `appendfsync`（`always`/`everysec`/`no`）控制落盘时机；`BGREWRITEAOF` 用子进程按当前数据集重新生成最短命令序列以移除冗余命令，同样存在 fork 带来的性能与内存问题。
- 混合持久化（`aof-use-rdb-preamble`）让 AOF 兼具 RDB 的快速恢复与 AOF 的小丢失窗口，是较新版本中的常见推荐配置。
- 启动时若 AOF 存在则优先加载 AOF；持久化只解决进程重启与断电，不解决磁盘损坏，因此仍需定期把文件备份到独立存储。

## 相关笔记

- [redis-redis 命令](redis-redis%20%E5%91%BD%E4%BB%A4.md)
- [redis-redis 的 lua 脚本编程](redis-redis%20%E7%9A%84%20lua%20%E8%84%9A%E6%9C%AC%E7%BC%96%E7%A8%8B.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-%E4%BB%8B%E7%BB%8D.md)
- [redis-使用 redis 构建 web 应用](redis-%E4%BD%BF%E7%94%A8%20redis%20%E6%9E%84%E5%BB%BA%20web%20%E5%BA%94%E7%94%A8.md)
