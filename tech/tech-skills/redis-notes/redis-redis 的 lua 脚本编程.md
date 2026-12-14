---
title: redis<Redis 的 Lua 脚本编程>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<Redis 的 Lua 脚本编程>

## 1. 背景与是什么

Redis 的每个命令都是原子的，但**多条命令之间**没有原子性。业务里大量存在“读 → 判断 → 写”的组合操作，例如：

- 检查库存是否足够，足够则扣减；
- 领取优惠券时判断是否已经领过；
- 分布式锁的“检查持有者并删除”；
- 计数器“达到阈值则重置并返回”。

用 `MULTI`/`EXEC` 事务只能保证命令被打包执行，但事务里**读不到结果**，必须靠 `WATCH` + 重试的乐观锁来实现，冲突高时重试开销大且逻辑复杂。Redis 从 2.6 版本开始内嵌 Lua 解释器，允许把这一整段逻辑写成 Lua 脚本交给服务端执行：**脚本在服务端单线程中原子地执行完，中间不会被其他命令打断**。这就是 Redis Lua 脚本编程要解决的问题。

需要明确的一点：Redis 的 Lua 脚本是**原子执行**而不是**事务**——它没有回滚。脚本执行到一半出错时，已经执行的写命令不会被撤销（除非脚本主动 `redis.call('DISCARD')` 之类，事实上做不到整体回滚）。因此脚本必须自己保证逻辑正确性。

> 版本提示：Lua 脚本自 Redis 2.6 引入；`EVAL` 的 `numkeys` 语义、脚本复制方式（3.2 之前复制整段脚本，3.2 起改为复制脚本产生的写命令 EFFECT）、以及 Redis 7 中的 Functions（`FUNCTION LOAD`，脚本管理的新方式）都有差异，具体以目标版本为准。本文以经典的 `EVAL`/`EVALSHA` 体系为主。

## 2. 核心概念与原理

### 2.1 脚本执行模型

- 客户端把脚本源码、`KEYS`、`ARGV` 一次性发给 Redis；
- Redis 在内存中的 Lua 虚拟机里执行这段脚本；
- 脚本执行期间**不处理其他客户端的任何命令**（包括其他脚本、事务、pub/sub 的 `PUBLISH`）；
- 执行结束后一次性返回结果，然后 Redis 才继续处理队列中的其他命令。

因为脚本占用主线程，所以脚本必须是**短小、快速**的：Redis 的脚本执行有 `lua-time-limit`（默认 5 秒）限制，超时后 Redis 会开始允许其他命令介入（只允许 `SCRIPT KILL` 和 `SHUTDOWN NOSAVE`），避免慢脚本把整个实例拖死。`busy-script` 相关行为请以具体版本为准。

### 2.2 脚本缓存与 SHA1

`EVAL` 每次都要把整段脚本源码传到服务端，网络开销大。Redis 会为每个通过 `EVAL` 执行过的脚本计算 SHA1 摘要，缓存在内存里，后续用 `EVALSHA` 只需传 40 位十六进制摘要即可：

```bash
# 第一次：EVAL 执行并缓存，返回结果
127.0.0.1:6379> EVAL "return redis.call('set', KEYS[1], ARGV[1])" 1 mykey myvalue
OK
# 之后：EVALSHA 只传摘要
127.0.0.1:6379> EVALSHA 54f5b5f0d4b4a4e0e0e8b3a... 1 mykey myvalue
OK
```

标准客户端都会做 `EVALSHA` → 遇到 `NOSCRIPT` → `EVAL` 回退的两步流程。

### 2.3 KEYS 与 ARGV 的约定

脚本里通过两个全局数组拿到参数：

- `KEYS[1..numkeys]`：所有**键名**；
- `ARGV[1..]`：所有**其他参数**。

`EVAL`/`EVALSHA` 的第一个数字参数 `numkeys` 用来界定 KEYS 的个数，**这个参数是强制的**，Redis 用它判断后面哪些参数是键名。

为什么必须把键名放在 `KEYS` 里？因为 Redis Cluster 需要根据脚本访问的键来计算哈希槽（hash slot），以便把脚本路由到正确的节点；`KEYS` 声明的键必须落在同一个槽（或同一个 hash tag 下），否则会报错 `CROSSSLOT`。如果把键名藏在 `ARGV` 里，集群无法路由，脚本也无法保证正确性——这是初学者最常犯的错误。

## 3. 详细用法与机制

### 3.1 命令族

| 命令 | 用例和描述 |
| --- | --- |
| `EVAL` | `EVAL script numkeys key [key …] arg [arg …]`——执行 Lua 脚本 |
| `EVALSHA` | `EVALSHA sha1 numkeys key [key …] arg [arg …]`——按摘要执行已缓存的脚本 |
| `SCRIPT LOAD` | `SCRIPT LOAD script`——加载脚本进缓存并返回 SHA1，不执行 |
| `SCRIPT EXISTS` | `SCRIPT EXISTS sha1 [sha1 …]`——检查脚本是否在缓存中，返回 0/1 |
| `SCRIPT FLUSH` | `SCRIPT FLUSH`——清空脚本缓存（`ASYNC`/`SYNC` 选项以具体版本为准） |
| `SCRIPT KILL` | `SCRIPT KILL`——终止正在运行的只读慢脚本 |
| `SCRIPT DEBUG` | `SCRIPT DEBUG YES\|SYNC\|NO`——脚本调试模式 |

```bash
127.0.0.1:6379> SCRIPT LOAD "return redis.call('get', KEYS[1])"
"a5260db66c25323f12b40e8f8a8f5f2a1f1b8f5a"   # 实际摘要是 40 位十六进制
127.0.0.1:6379> SCRIPT EXISTS a5260db66c25323f12b40e8f8a8f5f2a1f1b8f5a
1) (integer) 1
```

> 注意：`SCRIPT FLUSH` 会清空当前实例缓存的所有脚本（包括客户端正在使用的），生产环境慎用；`SCRIPT KILL` 只能杀掉**没有执行过写命令**的脚本，如果慢脚本已经写入了数据，只能用 `SHUTDOWN NOSAVE` 强制停机（会丢失未持久化的数据）。

### 3.2 redis.call 与 redis.pcall

在脚本里调用 Redis 命令有两个入口：

- `redis.call(command, arg1, arg2, …)`：命令出错时**直接抛出错误**，脚本中止并把错误返回给客户端；
- `redis.pcall(command, arg1, arg2, …)`：命令出错时**不抛错**，而是返回一个带有 `err` 字段的 Lua 表，脚本可以捕获并继续执行。

```lua
-- redis.pcall 捕获类型错误
local result = redis.pcall('LPUSH', KEYS[1], ARGV[1])
if type(result) == 'table' and result.err then
    return redis.error_reply('键类型不是列表: ' .. result.err)
end
return result
```

与之配套的辅助函数：`redis.error_reply(msg)` 返回一个错误对象，`redis.status_reply(msg)` 返回一个状态回复，`redis.sha1hex(str)` 计算 SHA1，`redis.log(level, msg)` 写服务端日志，`redis.breakpoint()`/`redis.debug()` 用于调试。

另外在脚本里可以用 `redis.setresp(2)` 把回复格式切换成更易处理的形式（返回嵌套数组而非扁平数组），这对 `HGETALL` 这类奇偶交替的返回很有用（以具体版本为准）。

### 3.3 类型转换规则

Lua 与 Redis 之间有固定的自动转换规则：

| Lua 类型 | 转换为 Redis 回复 |
| --- | --- |
| number | 整数回复（**直接返回浮点数会丢掉小数部分**，需 `tostring`） |
| string | 批量字符串回复 |
| table（数组） | 多批量回复（`nil` 元素会被截断） |
| table（含 `ok` 字段） | 状态回复（如 `"OK"`） |
| table（含 `err` 字段） | 错误回复 |
| boolean false / nil | 空批量回复（nil reply） |
| true | 整数回复 1 |

常见坑：

- Lua 的 `nil` 在数组中间会被视为终止符，导致后面的元素被截断；
- Lua 数字都是 double，返回给客户端时会被转成整数，小数必须 `tostring()` 转成字符串；
- Redis 命令返回的**状态回复**在 Lua 里是一个带 `ok` 字段的表，不是字符串。

### 3.4 脚本的原子性、错误与日志

- 脚本执行期间不可被打断，因此脚本**不需要** `MULTI`/`EXEC`，也**不能**在脚本里使用 `MULTI`/`EXEC`/`WATCH`（会报错）；
- 脚本**不能**调用 `SELECT`（脚本必须在其所属数据库执行）；
- 脚本出错时错误信息会带上脚本的 SHA1 摘要，形如 `ERR Error running script (call to f_xxx): @user_script:3: ...`，定位时看行号；
- 脚本在主节点执行完后，写命令会通过复制流/命令传播给从节点，因此脚本在从节点上“看起来”也是原子的；
- 从节点上 `EVAL` 只允许执行**纯读**脚本（不会产生写命令），否则返回 `READONLY` 错误；
- 3.2 之前脚本以“整段脚本源码”方式复制给从节点，3.2 及之后改为只复制脚本产生的写命令（EFFECT 复制），这会影响从节点内存占用和 AOF 体积，具体以版本为准。

### 3.5 随机性与确定性

Lua 的 `math.random` 在脚本里**每次执行结果可能不同**，这会导致主从数据不一致。Redis 会在执行 `EVAL` 时检查脚本是否包含 `math.random`、`os.time` 等非确定性调用（早期版本更严格，3.2 之后放宽为“先执行再复制写命令”）。为保证可重现，应：

- 显式调用 `math.randomseed(ARGV[1])` 传入固定种子；
- 或者把随机值改由客户端生成后通过 `ARGV` 传入（推荐）。

同样，**时间**也必须由客户端通过 `ARGV` 传入（`ARGV[2]` 传时间戳），不要在脚本里用 `os.time()`。

### 3.6 性能与超时

- 脚本在主线程运行，**绝不能**写“扫描大 key”“遍历全库”的逻辑，`KEYS *` 之类的操作在脚本里同样是阻塞的；
- `lua-time-limit` 默认 5000 毫秒，慢脚本超时后 Redis 仍会继续执行该脚本，只是开始接受 `SCRIPT KILL`/`SHUTDOWN NOSAVE`；
- 客户端调用 `EVAL` 时要设置合理的超时，避免连接被长时间占住。

## 4. 典型示例

### 4.1 带条件判断的原子扣减（库存）

```lua
-- KEYS[1] = 库存键   ARGV[1] = 需要扣减的数量
local stock = tonumber(redis.call('GET', KEYS[1]) or '0')
local need = tonumber(ARGV[1])
if stock < need then
    return 0                       -- 库存不足，客户端据此提示用户
end
redis.call('DECRBY', KEYS[1], need)
return 1                           -- 扣减成功
```

```bash
127.0.0.1:6379> SET stock:sku-100 5
OK
127.0.0.1:6379> EVAL "local stock = tonumber(redis.call('GET', KEYS[1]) or '0'); local need = tonumber(ARGV[1]); if stock < need then return 0 end; redis.call('DECRBY', KEYS[1], need); return 1" 1 stock:sku-100 3
(integer) 1
127.0.0.1:6379> GET stock:sku-100
"2"
```

执行输出说明：返回 1 表示扣减成功，库存从 5 变为 2；再执行一次扣 3 会返回 0 且库存不变。整个“读 → 判断 → 写”在服务端一次完成，不存在超卖窗口。

### 4.2 安全的分布式锁释放

释放锁必须校验持有者，否则会误删别人的锁：

```lua
-- KEYS[1] = 锁键  ARGV[1] = 期望的持有者标识（随机值）
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
end
return 0
```

### 4.3 限流（固定窗口计数器）

```lua
-- KEYS[1] = 限流键  ARGV[1] = 窗口秒数  ARGV[2] = 上限
local current = redis.call('INCR', KEYS[1])
if current == 1 then
    redis.call('EXPIRE', KEYS[1], tonumber(ARGV[1]))
end
if current > tonumber(ARGV[2]) then
    return 0        -- 被限流
end
return 1            -- 放行
```

配合 `EVALSHA` 使用时，可以先用 `SCRIPT LOAD` 拿到摘要并缓存到应用配置里，减少网络负载。

### 4.4 统计并返回结构化结果

```lua
-- 统计列表长度与队首元素，返回数组
local len = redis.call('LLEN', KEYS[1])
local head = redis.call('LINDEX', KEYS[1], 0)
return {len, head or false}
```

### 4.5 客户端侧的标准调用方式（Python）

```python
import redis

r = redis.Redis(decode_responses=True)

# 定义脚本对象，客户端自动走 EVALSHA -> NOSCRIPT 回退 EVAL
DEDUCT = r.register_script("""
local stock = tonumber(redis.call('GET', KEYS[1]) or '0')
if stock < tonumber(ARGV[1]) then return 0 end
redis.call('DECRBY', KEYS[1], tonumber(ARGV[1]))
return 1
""")

print(DEDUCT(keys=["stock:sku-100"], args=[3]))   # 1 表示成功
```

Java 的 `DefaultRedisScript`、Go 的 `redis.NewScript`、Node 的 `defineCommand` 都是同样的模式：本地缓存脚本源码，服务端缓存摘要。

### 4.6 脚本调试与错误定位

脚本报错时，返回给客户端的错误形如：

```text
ERR Error running script (call to f_9d4a...): @user_script:3: attempt to compare number with nil
```

其中 `@user_script:3` 表示脚本第 3 行，定位问题时以此为准。调试手段：

- **`SCRIPT DEBUG YES`**：开启同步调试模式，脚本可以在 `redis-cli --ldb` 下单步执行（`n` 下一步、`c` 继续、`p` 打印变量、`b` 设断点）；`SYNC` 模式下脚本仍会修改数据，`NO` 模式默认；
- **分阶段验证**：先用 `redis-cli` 直接执行脚本并逐行打印中间结果，把复杂脚本拆成几个小脚本逐步验证；
- **日志输出**：`redis.log(redis.LOG_WARNING, 'xxx')` 把信息写进服务端日志，便于在不方便调试的线上环境观察；
- **返回值自检**：脚本末尾统一返回 `{err = '...'}` 风格的错误，能让上层更容易区分“业务失败”与“脚本异常”。

### 4.7 事务、Lua、分布式锁怎么选

| 诉求 | 推荐手段 | 说明 |
| --- | --- | --- |
| 一次发送多条命令、减少往返 | pipeline（无需 `MULTI`） | 不保证原子性，但最快 |
| 打包顺序执行、无需读取中间结果 | `MULTI`/`EXEC` 事务 | 不回滚，出错不会撤销已执行命令 |
| 需要读取中间结果再决定写什么 | Lua 脚本 | 服务端原子执行，是最常用的方案 |
| 高冲突下的乐观并发控制 | `WATCH` + 重试 | 冲突多时重试成本高 |
| 跨实例、跨进程的互斥 | 分布式锁（`SET NX EX` + Lua 释放） | 需要考虑 TTL 续期与故障转移丢锁 |

需要强调：**Lua 脚本只能保证单实例内的原子性**。跨分片（Cluster 不同槽）的原子操作无法通过一个脚本完成，需要改用“把相关键放进同一 hash tag”或调整业务模型。

### 4.8 工程实践：脚本的版本化与预加载

把脚本用在生产项目里时，通常遵循这几条约定：

- **脚本随代码入库**：每个脚本是独立的源码文件，与业务代码同仓库、同评审，不在代码里拼字符串；
- **应用启动时预加载**：用 `SCRIPT LOAD` 把所有脚本加载进缓存并记住 SHA1，之后一律走 `EVALSHA`，避免每次请求都传全文；
- **脚本升级要兼容旧 SHA1**：滚动发布期间新老进程会同时运行，脚本改动若不兼容会造成 `NOSCRIPT` 或行为不一致，因此建议“新增脚本 + 灰度切换”而不是原地改旧脚本；
- **给脚本加注释与参数校验**：脚本开头统一做 `tonumber` 与 `KEYS` 数量检查，参数缺失时返回明确的错误信息，方便定位；
- **准备降级方案**：脚本执行异常时要有兜底路径（例如回退到 `WATCH` 事务或直接拒绝请求），不要让一条脚本错误把整条业务链路打挂。

## 5. 常见问题与注意事项

1. **键名必须放 KEYS**：集群路由依赖它；否则脚本在集群下会失败或行为不确定。
2. **不要在脚本里做长循环**：脚本是阻塞的，所有客户端都在等它。
3. **不要在脚本里用 `os.time()` / 未加种子的 `math.random`**：会带来主从不一致风险，改由 `ARGV` 传入。
4. **脚本出错不回滚**：已执行的写命令永久生效，务必先写好测试用例。
5. **`redis.call` 与 `redis.pcall` 混用要小心**：需要提前判断类型时用 `pcall`，但不要把不该忽略的错误吞掉。
6. **Lua 表里的 `nil` 会截断数组**：需要表示“空值”时用 `false`。
7. **`SCRIPT FLUSH` 后所有客户端都要回退 `EVAL`**：部署和运维脚本要考虑到这一点。
8. **集群下跨槽**：脚本访问的多个键必须在同一槽，用 hash tag（如 `{order}:1`、`{order}:2`）保证。
9. **Redis 7 的 Functions**：如果目标版本是 7.0+，可以考虑 `FUNCTION LOAD` 把脚本作为“函数库”持久化到 AOF/RDB，避免每次重启都要 `SCRIPT LOAD`。两套体系的取舍以具体版本与团队习惯为准。
10. **不要把 Lua 当成通用业务语言**：脚本应保持短小、无外部依赖、不做复杂计算。

## 6. 小结

- Lua 脚本把“多命令 + 条件判断”压缩到服务端一次原子执行，是 Redis 实现复杂原子操作的标准手段；
- 使用方式是 `EVAL`/`EVALSHA` + `KEYS`/`ARGV`，配合 `SCRIPT LOAD`/`SCRIPT EXISTS` 做缓存；
- `redis.call` 抛错、`redis.pcall` 返错表，类型转换规则（数字转整数、表转数组、`nil` 截断）必须记牢；
- 原子但不可回滚、阻塞主线程、键必须声明在 `KEYS`、随机与时间必须外置，这四条是写脚本时的底线约束。

在“事务”“Lua 脚本”“分布式锁”三者之间做选择时：纯打包批量写用 pipeline / 事务；需要读到中间结果再决定写什么，用 Lua；跨实例的互斥才上分布式锁。

## 相关笔记

- [redis-redis 命令](redis-redis%20%E5%91%BD%E4%BB%A4.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-%E4%BB%8B%E7%BB%8D.md)
- [redis-使用 redis 构建 web 应用](redis-%E4%BD%BF%E7%94%A8%20redis%20%E6%9E%84%E5%BB%BA%20web%20%E5%BA%94%E7%94%A8.md)
- [redis-使用 redis 构建应用程序组件](redis-%E4%BD%BF%E7%94%A8%20redis%20%E6%9E%84%E5%BB%BA%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F%E7%BB%84%E4%BB%B6.md)
