---
title: redis<使用 Redis 构建应用程序组件>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<使用 Redis 构建应用程序组件>

> **一句话**：计数器、日志、队列、锁、信号量、延迟任务、限流、幂等——这些应用内部组件用 Redis 实现时，套路只有四条：**原子命令免竞态、TTL 免残留、Lua 把多步压成一步、监控盯堆积**。

## 1. 背景与是什么

“构建 Web 应用”解决的是**对外请求链路**上的缓存问题；而“构建应用程序组件”解决的是**应用内部**可复用的基础设施：计数器、统计数据、日志、消息队列、任务队列、优先级队列、分布式锁、计数信号量、延迟任务等。这些组件与具体业务无关，却决定了系统的稳定性与可扩展性。

选择 Redis 做这些组件的理由：

- **原子命令**：`INCR`、`ZADD`、`SET NX` 等命令天然是原子的，比“读-改-写”更安全；
- **丰富的数据结构**：计数器用字符串、队列用列表、延迟与优先级用有序集合、去重用集合、日志用列表或 Stream；
- **过期机制**：锁、信号量、会话都可以自动到期，避免残留状态；
- **低延迟**：相比关系数据库或外部消息队列，Redis 的往返通常在亚毫秒级。

需要记住的限制：**单实例单线程**（命令阻塞会传导到全部客户端）、**异步复制**（主从不是强一致）、**内存容量有限**。因此这些组件适合做“协调与加速”，不适合做“唯一事实来源”。

> 说明：以下示例使用 Python（redis-py）与标准 Redis 命令；涉及版本差异处已标注，实际以目标版本为准。

```mermaid
mindmap
  root((Redis 组件全家桶))
    计数与统计
      INCR / INCRBY 原子计数
      zset 滑动窗口明细
      分桶计数器控内存
      HyperLogLog 估算 UV
      SETBIT / BITCOUNT 日活
    日志与事件流
      list + LTRIM 限长
      Streams + 消费组 + XACK
      后台落盘后删除
    队列
      LPUSH/BRPOP 简单 FIFO
      RPOPLPUSH 可靠队列
      多列表优先级
      zset + Lua 延迟任务
    锁与并发控制
      SET NX EX 加锁
      Lua 校验持有者释放
      zset 计数信号量
      看门狗续期
      fencing token 防旧锁
    限流与幂等
      固定窗口 INCR+EXPIRE
      滑动窗口 zset
      令牌桶 Lua 脚本
      SET NX EX 幂等键
    组件间通信
      pub/sub 即时广播
      Streams 可靠投递
```

图解说明：

- 这张脑图就是本篇的目录：**每一片叶子背后都是一个数据结构 + 一条原子命令**的组合，而不是某种框架。
- 选数据结构的第一原则是「读写形态匹配」：计数用 string、队列用 list、去重用 set/bitmap、带时间维度用 zset、需要确认用 Stream。
- 所有组件的共同风险也在这张图里：单线程阻塞、异步复制丢状态、内存有限——所以它们只能做「协调与加速」，不能做唯一事实来源。

```text
判断某个组件该不该放 Redis（三问）

  ① 丢了会怎样？
       丢了只是体验变差（缓存、限流计数）  → Redis 够用
       丢了会出账务/订单错误              → 必须有数据库兜底
  ② 错了会怎样？
       允许短暂不一致（统计、排行榜）      → Redis 够用
       必须强一致（余额、库存最终值）      → 走数据库事务/唯一约束
  ③ 慢了会怎样？
       只是延迟升高                       → 可以接受
       阻塞主线程影响全实例               → 换分页、换结构、挪到 worker
```

图解说明：

- 这三问对应 Redis 的三个硬限制：**异步复制会丢状态、单线程会被慢命令拖住、内存有限要淘汰**。
- 只要有一问的答案是「业务会出问题」，Redis 就只能当辅助层，真值必须落在数据库或专业消息队列。
- 反过来，如果三问都是「体验变差」，那 Redis 通常比引入一套新中间件便宜得多。

## 2. 计数器与统计数据

### 2.1 基本计数器

计数器是最简单的组件：一个 `INCR`/`INCRBY` 就能保证并发安全。

```python
import time
import redis

r = redis.Redis(decode_responses=True)

def add_count(key, amount=1):
    """原子自增并记录首次写入时间"""
    pipe = r.pipeline()
    pipe.incrby(key, amount)
    pipe.setnx(f"{key}:created", int(time.time()))   # 只在首次写入时记录
    pipe.execute()

def get_count(key):
    return int(r.get(key) or 0)
```

```bash
127.0.0.1:6379> INCR pageview:2026-12-14
(integer) 1
127.0.0.1:6379> INCRBY pageview:2026-12-14 5
(integer) 6
127.0.0.1:6379> GET pageview:2026-12-14
"6"
```

要点：

- 计数器**不需要**加锁，`INCR` 是原子的；
- 超过 64 位有符号整数范围会报 `ERR increment or decrement would overflow`；
- 需要 TTL 时用 `EXPIRE`（注意 `INCR` 不会刷新过期时间，所以“只增长”的计数器需要定期设置过期）；
- 分桶命名（按天/小时）比一个无限增长的键更实用：`pv:2026-12-14` + `EXPIRE 8 天`。

### 2.2 滑动窗口统计（时间序列）

想要“最近 5 分钟的访问量”这类滑动窗口，用有序集合最直接：

```python
def record_event(window="recent:", event=None, ttl=300):
    now = time.time()
    member = f"{event}:{uuid.uuid4().hex}"        # 成员必须唯一，否则会被覆盖
    pipe = r.pipeline()
    pipe.zadd(window, {member: now})
    pipe.zremrangebyscore(window, 0, now - ttl)   # 淘汰窗口外数据
    pipe.execute()

def count_in_window(window="recent:", ttl=300):
    now = time.time()
    return r.zcount(window, now - ttl, now)        # 无需先清理即可统计
```

对内存敏感时，可以用**分桶计数器**替代明细集合：

```bash
# 每分钟一个桶，保留 60 分钟
127.0.0.1:6379> INCR stat:202612141530
(integer) 1
127.0.0.1:6379> EXPIRE stat:202612141530 3600
(integer) 1
```

查询时把最近 N 个桶相加即可，误差可控且内存恒定。

### 2.3 统计各类指标（HyperLogLog 与位图）

- **UV（独立访客）估算**：`PFADD`/`PFCOUNT`，标准误差约 0.81%，占用固定约 12KB 内存，非常适合大基数去重计数；
- **日活/登录状态**：`SETBIT user:login:2026-12-14 <用户ID偏移> 1`，`BITCOUNT` 统计当天活跃人数；
- **留存分析**：`BITOP AND`/`OR` 对多天的位图做运算。

```bash
127.0.0.1:6379> PFADD uv:2026-12-14 u1 u2 u3
(integer) 1
127.0.0.1:6379> PFADD uv:2026-12-14 u1
(integer) 0                       # 已存在则返回 0
127.0.0.1:6379> PFCOUNT uv:2026-12-14
(integer) 3
```

> HyperLogLog 是**估算**而非精确去重；需要精确值时用集合（`SADD` + `SCARD`），但要注意内存与 `SCARD` 的 O(1) 特性。

```text
四种计数手段的取舍

  手段              内存随数据量增长？   精度        典型命令
  ─────────────────────────────────────────────────────────────
  INCR 计数器        恒定（一个整数）     精确        INCR / INCRBY
  zset 明细窗口      线性（每个事件一条） 精确        ZADD / ZCOUNT
  集合 SADD+SCARD    线性（每个元素一条） 精确        SADD / SCARD
  HyperLogLog        恒定（约 12KB）      约 0.81% 误差  PFADD / PFCOUNT
  位图 SETBIT        随最大 ID 增长       精确（按 ID）  SETBIT / BITCOUNT

  例：统计「今天 1000 万访问中有多少独立用户」
    集合   → 1000 万 × 每元素几十字节 ≈ 数百 MB
    HLL    → 约 12 KB，误差可接受  ← 通常的选择
    位图   → 用户 ID 密集时极省（1 亿 ID ≈ 12MB），稀疏时浪费
```

图解说明：

- 选择顺序是：**能用计数器就不要用明细**（计数器恒定内存），能用 HLL 就不要用集合。
- 位图要求用户 ID 能映射成紧凑的整数偏移，ID 稀疏或非数字时不适合。
- 明细（zset/集合）唯一的优势是「可二次聚合、可回溯」，只有确实需要按任意维度再统计时才值得付出内存。

## 3. 日志（logging）

日志组件的诉求是：**写入快、可按时间范围查询、可限制体积**。

两种主流实现：

1. **列表 + 定期转存**：`LPUSH` 写入，`LRANGE` 读取，`LTRIM` 限长或周期性把内容写入文件后 `DEL`；
2. **Redis Streams（5.0+）**：`XADD` 追加，`XLEN` 长度，`XREAD` 消费，支持消费组（`XREADGROUP`）与 `XACK`，更适合需要确认机制的日志/事件流。

```bash
# 列表方案
127.0.0.1:6379> LPUSH logs:app "2026-12-14 10:00:01 INFO start"
(integer) 1
127.0.0.1:6379> LRANGE logs:app 0 99          # 取最近 100 条
127.0.0.1:6379> LTRIM logs:app 0 999           # 只保留最近 1000 条

# Streams 方案
127.0.0.1:6379> XADD logs:stream MAXLEN ~ 10000 * level info msg "start"
"1734151201000-0"
127.0.0.1:6379> XLEN logs:stream
(integer) 1
```

注意事项：

- 日志写 Redis 一定要**限长**（`LTRIM` 或 `MAXLEN`），否则内存会被写满；
- 大量日志不要长期留在 Redis 里，应有后台进程把日志落到磁盘/日志系统后删除；
- 需要“至少消费一次”时优先 Streams + 消费组，而不是 `LPOP`。

## 4. 消息队列与任务队列

### 4.1 简单消息队列

用列表即可实现 FIFO 队列：`LPUSH` 入队，`RPOP` 出队；队列为空时用阻塞版本 `BRPOP` 避免轮询。

```python
def enqueue(queue, message):
    r.lpush(queue, message)

def dequeue(queue, timeout=0):
    result = r.brpop(queue, timeout)     # 返回 (queue, message)
    return result[1] if result else None
```

用 `LPUSH` + `RPOP`（或 `RPUSH` + `BLPOP`）保证 FIFO 顺序。注意 `BLPOP` 会占用连接，阻塞期间该连接无法执行其他命令。

### 4.2 可靠队列：处理失败要能重来

`BRPOP` 一旦取出元素就再也找不回来，处理失败就丢消息。可靠做法是配合一个“正在处理”队列：

```python
def worker_task(queue="queue:task", processing="queue:processing", timeout=30):
    while True:
        item = r.brpoplpush(queue, processing, timeout)   # 原子地“取出并备份”
        if item is None:
            continue
        try:
            process(item)                 # 业务处理
            r.lrem(processing, 1, item)   # 成功后从“处理中”队列移除
        except Exception:
            # 失败：元素仍在 processing 队列，由守护进程重试或回滚
            log.exception("处理失败: %s", item)
```

`RPOPLPUSH`（或 `BRPOPLPUSH`）在一个原子步骤内完成“出队 + 入另一个队列”，这正是它的价值所在：进程崩溃时消息不会丢，仍留在 `queue:processing` 里可供重试。

守护进程定期检查 `queue:processing`，对超过一定时间的任务重新入队或告警。

```mermaid
stateDiagram-v2
    [*] --> 待处理: LPUSH queue:task
    待处理 --> 处理中: BRPOPLPUSH queue:task → queue:processing<br/>（原子：出队 + 备份）
    处理中 --> 已完成: 业务成功 → LREM queue:processing
    处理中 --> 失败滞留: 进程崩溃 / 抛异常<br/>（元素仍在 processing）
    失败滞留 --> 待处理: 守护进程超时扫描，重新 LPUSH 回队列
    已完成 --> [*]: LREM 后元素彻底消失
    失败滞留 --> [*]: 超过重试上限 → 告警 + 落库人工处理
```

图解说明：

- 可靠性的来源是 `BRPOPLPUSH` 的**原子性**：出队和备份在同一步完成，不存在「取走了但没记下来」的窗口。
- 消息在任一时刻**只存在于一个队列里**，所以 `queue:processing` 的长度就是「正在处理 + 疑似失败」的任务数，是最该被监控的指标。
- 重试必须由守护进程串行或加锁执行，否则超时任务会被重复搬运；同时要有重试上限，避免毒消息无限循环。

```text
简单队列 vs 可靠队列（worker 崩溃那一刻）

  简单队列（BRPOP）
    queue:task   [A][B][C]      worker1 取走 B
                                      ↓ 崩溃
    结果：B 永久丢失，没人知道它存在过

  可靠队列（BRPOPLPUSH）
    queue:task       [A][C]
    queue:processing [B]        ← B 还在这里，等守护进程发现
                                      ↓ 崩溃
    结果：B 可被超时扫描捞回重投；处理成功后再 LREM 清掉
```

图解说明：

- 代价是**至少一次投递**：重投可能造成重复处理，因此消费端必须配合幂等（见 8.2 节的 `SET NX EX` 幂等键）。
- 「处理中」队列不能无限保留，成功的要立刻 `LREM`，超时的要重投或归档，否则它就是第二个堆积点。
- 这套模式在 Redis 重启或主从切换时仍会丢数据，真正的可靠投递要交给 Kafka/RabbitMQ 这类有持久化与确认机制的系统。

### 4.3 优先级队列

用多个列表表示不同优先级（`queue:high`、`queue:low`），`BRPOP` 同时监听多个键，Redis 会按**键的先后顺序**返回第一个非空队列的元素，因此把高优先级放前面即可。

```python
def dequeue_priority(timeout=0):
    result = r.brpop(["queue:high", "queue:mid", "queue:low"], timeout)
    return result[1] if result else None
```

### 4.4 延迟任务（定时任务）

用有序集合：分值 = 到期时间戳，成员 = 任务内容；轮询时取“分值 ≤ 当前时间”的成员。

```python
def delay_task(task, delay_seconds, queue="delayed"):
    r.zadd(queue, {task: time.time() + delay_seconds})

def poll_delayed(queue="delayed", target="queue:task"):
    """把到期任务搬运到普通队列；多进程并发时用 Lua 保证原子性"""
    script = """
    local items = redis.call('ZRANGEBYSCORE', KEYS[1], '-inf', ARGV[1], 'LIMIT', 0, 1)
    if #items == 0 then return nil end
    if redis.call('ZREM', KEYS[1], items[1]) == 1 then
        return redis.call('LPUSH', KEYS[2], items[1])
    end
    return nil
    """
    return r.eval(script, 2, queue, target, time.time())
```

为什么需要 Lua？因为“先 `ZRANGEBYSCORE` 取一个，再 `ZREM` 删掉，再 `LPUSH` 入队”三条命令之间有窗口，多个 worker 会重复投递。Lua 脚本把三步合成一次原子执行。

```text
延迟队列（zset）的时间轴

  delayed  zset   成员 = 任务      分值 = 到期时间戳
  ┌────────────┬────────────┬────────────┬────────────┐
  │ task:e(10:05) │ task:a(10:01) │ task:c(10:02) │ task:b(10:03) │
  └────────────┴────────────┴────────────┴────────────┘
        尚未到期                    已到期，按分值升序先出
  ──────────────────────────────────────────────► 现在 10:02
        ZRANGEBYSCORE delayed -inf now LIMIT 0 1 → task:a
        原子地：ZREM a（成功才算数）→ LPUSH queue:task a

  为什么必须原子：
    worker1 取到 a → worker2 也取到 a → 两边都 LPUSH → 任务被投递两次
    Lua 里用「ZREM 返回 1 才 LPUSH」做二次确认，天然去重
```

图解说明：

- `LIMIT 0 1` 一次只搬一个任务，是为了让每个 worker 的持锁时间最短；批量搬会拉长阻塞窗口。
- `ZREM` 的返回值是**唯一所有权凭证**：返回 0 说明别的 worker 抢先了，直接丢弃本次结果即可。
- 延迟队列的成员没有 TTL，任务无限堆积会吃掉内存，要配 `ZCARD` 监控与定期清理超期未执行的僵尸任务。

## 5. 分布式锁

### 5.1 基本实现

分布式锁要满足三点：**互斥**、**不会误删别人的锁**、**到期自动释放**。

```python
def acquire_lock(conn, lock_name, acquire_timeout=10, lock_ttl=30):
    identifier = str(uuid.uuid4())              # 唯一标识持有者
    end = time.time() + acquire_timeout
    while time.time() < end:
        if conn.set(lock_name, identifier, nx=True, ex=lock_ttl):
            return identifier                    # 获得锁
        time.sleep(0.01)                         # 短暂重试
    return False

def release_lock(conn, lock_name, identifier):
    """必须校验持有者再删除，否则可能误删他人刚获得的锁"""
    script = """
    if redis.call('GET', KEYS[1]) == ARGV[1] then
        return redis.call('DEL', KEYS[1])
    end
    return 0
    """
    return conn.eval(script, 1, lock_name, identifier)
```

```bash
127.0.0.1:6379> SET lock:order:42 9f1c... NX EX 30
OK                          # 加锁成功；键已存在时返回 nil

```mermaid
sequenceDiagram
    participant W1 as worker 1
    participant W2 as worker 2
    participant R as Redis
    W1->>R: SET lock:order:42 uuid1 NX EX 30
    R-->>W1: OK（抢锁成功）
    W2->>R: SET lock:order:42 uuid2 NX EX 30
    R-->>W2: nil（键已存在，失败）→ 重试/放弃
    Note over W1: 执行业务，耗时可能超过 30s
    W1->>R: EVAL 校验 GET == uuid1 再 DEL
    R-->>W1: 1（释放成功）
    Note over R: 若 W1 崩溃未释放，EX 到期自动删除<br/>W2 下一次重试即可拿到锁
```

图解说明：

- 加锁必须**一条命令完成**（`SET key uuid NX EX ttl`）：拆成 `SETNX` + `EXPIRE` 会在中间崩溃时留下永不过期的锁。
- 释放必须「校验 + 删除」原子（Lua）：只有 `GET` 值等于自己的标识才 `DEL`，否则可能误删别人刚抢到的锁。
- 锁只保证**互斥的近似**：TTL 到期、Redis 故障转移、客户端时钟漂移都会破坏它；要求严格互斥时要配合 fencing token（下游资源校验递增版本号）。
```

### 5.2 注意事项

- **必须有 TTL**：否则持有者崩溃后锁永不释放；
- **释放必须校验标识**：`GET` + `DEL` 必须原子（Lua），否则会误删；
- **业务耗时可能超过 TTL**：要么续期（`EXPIRE` 定期延长），要么给足够长的 TTL，要么改用 Redlock/带 fencing token 的方案；
- **Redis 故障转移会丢锁**：主从异步复制下，主节点宕机时未同步的锁可能丢失；严格要求互斥时需用 **fencing token**（每次加锁返回递增版本号，写下游资源时校验版本）或 Redlock；
- **不要用 `GETSET`/`SETNX` + `EXPIRE` 两条命令加锁**：两条命令之间崩溃会留下无 TTL 的锁；用带 `EX` 的 `SET`。

```text
为什么释放锁必须校验标识（不校验就会误删）

  时间轴
  10:00  W1: SET lock NX EX 30 → 成功，持有者 = uuid1
  10:30  W1 业务卡住，锁到期自动消失
  10:31  W2: SET lock NX EX 30 → 成功，持有者 = uuid2（合法的锁）
  10:32  W1 终于跑完，执行释放：
         ✗ 直接 DEL lock        → 把 W2 的锁删了，W3 立刻进来 → 互斥失效
         ✓ Lua 校验 GET==uuid1  → 不匹配，返回 0，什么都不做
```

图解说明：

- 误删的根源是「**持有者身份随时间可能改变**」：TTL 到期后锁会被别人合法获取，旧持有者的延迟操作就会打到新锁上。
- 校验 + 删除必须在一个 Lua 脚本里完成；分成 `GET` 和 `DEL` 两条命令，同样存在「校验通过后被换锁」的窗口。
- 更彻底的做法是 fencing token：每次加锁拿到递增版本号，写下游资源时带上版本号，由下游拒绝旧版本写入——这样即使锁被误释放也伤不到数据。

### 5.3 计数信号量

当系统需要限制“同时执行某类任务的 worker 数”（比如最多 3 个并发导出任务）时，用计数信号量：有序集合存持有者，分值 = 过期时间。

```python
import uuid, time

ACQUIRE_SEMAPHORE = """
-- KEYS[1]=信号量键  ARGV[1]=当前时间  ARGV[2]=持有时长  ARGV[3]=上限  ARGV[4]=持有者标识
redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', ARGV[1])      -- 清理已过期的持有者
local holder = ARGV[4]
if redis.call('ZSCORE', KEYS[1], holder) then
    return 1                                                    -- 自己已持有，直接放行
end
if redis.call('ZCARD', KEYS[1]) < tonumber(ARGV[3]) then
    redis.call('ZADD', KEYS[1], tonumber(ARGV[1]) + tonumber(ARGV[2]), holder)
    return 1                                                    -- 获得信号量
end
return 0                                                        -- 名额已满
"""

def acquire_semaphore(conn, sem_name, limit=3, timeout=10):
    holder = uuid.uuid4().hex
    ok = conn.eval(ACQUIRE_SEMAPHORE, 1, sem_name,
                   time.time(), timeout, limit, holder)
    return holder if ok == 1 else None

def release_semaphore(conn, sem_name, holder):
    return conn.zrem(sem_name, holder)
```

三步（清理过期 → 判断名额 → 写入自己）必须原子化，否则多个 worker 会同时通过 `ZCARD` 判断而超发名额；用 Lua 脚本一次执行是最稳妥的做法。持有时长 `timeout` 就是有序集合里的分值，超时自动失效，避免 worker 崩溃后名额被永久占用。

## 6. 发布与订阅作为组件间通信

应用内各进程之间的广播通知（配置刷新、缓存失效、在线状态）可以用 pub/sub：

```python
pubsub = r.pubsub()
pubsub.subscribe("cache:invalidate")
for msg in pubsub.listen():
    if msg["type"] == "message":
        invalidate_local_cache(msg["data"])
```

局限与替代：

- **会丢消息**：订阅者断线期间的消息永久丢失；
- **没有确认机制**：不能保证投递；
- 可靠性要求高时改用 **Streams + 消费组**，或引入专门的消息队列。

## 7. 典型组合示例：带锁的任务处理器

把队列、锁、日志组合成一个完整组件：

```python
def run_job(job_id, payload):
    lock_id = acquire_lock(r, f"lock:job:{job_id}", lock_ttl=60)
    if not lock_id:
        log.warning("任务 %s 已被其他 worker 处理，跳过", job_id)
        return
    try:
        r.lpush("logs:job", f"{job_id} start")
        result = heavy_process(payload)
        r.incr("stats:job:done")
        r.lpush("logs:job", f"{job_id} done")
        return result
    except Exception as e:
        r.incr("stats:job:failed")
        r.lpush("logs:job", f"{job_id} failed: {e}")
        raise
    finally:
        release_lock(r, f"lock:job:{job_id}", lock_id)
```

效果说明：同一 `job_id` 不会被并发处理（锁），执行过程有日志与成功/失败计数，异常时锁仍会正确释放（校验标识）。

## 8. 限流与幂等：两类高频衍生组件

### 8.1 限流

限流是计数器与过期机制最典型的应用，常见三种形态：

- **固定窗口**：`INCR` + `EXPIRE`。实现最简单，但窗口边界处可能放过两倍流量；
- **滑动窗口**：有序集合存明细（见 2.2 节），更精确但更耗内存；
- **令牌桶 / 漏桶**：用 Lua 脚本按“时间差 × 速率”补充令牌，突发流量可控，是生产环境最常用的方式。

```python
RATE_LIMIT = """
-- KEYS[1]=限流键  ARGV[1]=当前时间(秒)  ARGV[2]=容量  ARGV[3]=每秒填充速率
local capacity = tonumber(ARGV[2])
local rate = tonumber(ARGV[3])
local now = tonumber(ARGV[1])
local data = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(data[1]) or capacity
local ts = tonumber(data[2]) or now
local delta = math.max(0, now - ts)
tokens = math.min(capacity, tokens + delta * rate)   -- 按时间差补充令牌
if tokens < 1 then
    redis.call('HMSET', KEYS[1], 'tokens', tokens, 'ts', now)
    return 0                                            -- 被限流
end
redis.call('HMSET', KEYS[1], 'tokens', tokens - 1, 'ts', now)
redis.call('EXPIRE', KEYS[1], math.ceil(capacity / rate) * 2)
return 1                                                -- 放行
"""

def allow(user_id, capacity=100, rate=10):
    return r.eval(RATE_LIMIT, 1, f"limit:{user_id}", int(time.time()), capacity, rate) == 1
```

要点：**时间必须由客户端通过 `ARGV` 传入**（脚本里用 `os.time()` 会带来主从数据不一致风险）；补令牌与扣令牌必须原子（Lua）；限流键要设置 TTL 自动回收。

```text
固定窗口的边界漏洞

  限额 100/分钟，窗口按自然分钟切分
  10:00:59  ← 第 100 次，计数满
  ──────────┤ 窗口切换
  10:01:00  ← 计数归零，立刻又能放 100 次
  → 1 秒内实际通过了 200 次（两倍流量）

滑动窗口（zset 明细）：按最近 60 秒实际请求数判断，边界无突刺，但内存随 QPS 增长

令牌桶（本节 Lua）：桶里最多存 capacity 个令牌，按「经过秒数 × rate」补充
  tokens = min(capacity, tokens + (now - ts) * rate)
  有令牌 → 放行并扣 1；无令牌 → 拒绝
  · 允许突发：桶满时可瞬间放过 capacity 个请求
  · 长期速率被 rate 限制住
  · 状态只有两个字段（tokens、ts），内存恒定
```

图解说明：

- 固定窗口的问题在于「窗口边界」而非「计数不准」；把它换成滑动窗口能解决精度，但代价是明细占内存。
- 令牌桶把「时间」折算成令牌，因此既能限制长期平均速率，又能容忍短时突发——生产环境最常用。
- 无论哪种，时间戳都必须由客户端传入 `ARGV`：脚本里取时间会让主从执行结果不一致，复制到从库后数据会漂移。

### 8.2 幂等去重

消息重复投递、用户重复点击都会产生重复处理。用 `SET key value NX EX` 做幂等键是最轻量的方案：

```python
def process_once(event_id, ttl=86400, handler=None):
    key = f"idem:{event_id}"
    if not r.set(key, 1, nx=True, ex=ttl):
        return False                    # 已处理过，直接跳过
    try:
        return handler()
    except Exception:
        r.delete(key)                   # 处理失败则释放，允许重试
        raise
```

如果要求“处理中”与“已完成”两种状态可以区分，把值写成状态机（`processing` / `done`），并用 Lua 做状态流转，避免并发重复执行。

### 8.3 锁的续期（看门狗）

当业务执行时间不可预估、又不想设置过长的 TTL 时，可以起一个后台线程定期给持有的锁续期：只要持有者还活着就 `EXPIRE`，进程崩溃后续期停止，锁自然到期释放。续期同样必须校验持有者标识，否则会给别人的锁续命。

```python
def renew_lock(conn, lock_name, identifier, ttl=30):
    script = """
    if redis.call('GET', KEYS[1]) == ARGV[1] then
        return redis.call('EXPIRE', KEYS[1], tonumber(ARGV[2]))
    end
    return 0
    """
    return conn.eval(script, 1, lock_name, identifier, ttl)
```

### 8.4 选型边界：什么时候不该用 Redis

不是所有“需要原子性”的场景都该交给 Redis：

- **需要强一致与持久保证的账务/订单状态**：应当落在关系数据库（事务、唯一约束、外键），Redis 只做加速或幂等辅助；
- **消息量大且要求可靠投递**：列表队列在 Redis 重启、主从切换时会丢消息，应该用 Kafka、RabbitMQ 等有持久化与确认机制的系统；
- **海量明细数据（亿级）**：内存成本不划算，应放到 OLAP/时序库，Redis 只保留聚合结果；
- **需要严格顺序且跨实例的全局队列**：Redis Cluster 下不同分片的列表无法保证全局顺序；
- **长耗时任务**：Redis 只适合做“投递与协调”，真正执行应当在独立 worker 进程里，任务结果回写数据库。

一个实用的判断标准是：**这份状态丢了、错了、慢了，业务会不会出问题？** 如果答案是“会”，就必须有数据库或专业消息队列兜底；如果只是“体验变差”，Redis 就够用。

### 8.5 组件的可观测性

每个基于 Redis 的组件都应该暴露以下指标，否则线上出问题只能靠猜：

- 队列类：队列长度（`LLEN`）、处理中队列长度、延迟队列里最早任务的到期时间差；
- 锁类：加锁失败次数、平均等待时间、锁持有时长分布；
- 限流类：放行量与拒绝量、拒绝比例；
- 计数器类：增长速率、是否接近 64 位上限。

这些指标通常由应用侧埋点上报（而不是让监控直接 `LLEN` 业务键，避免额外压力），并与 Redis 自身的 `INFO`（内存、连接数、慢日志）一起做成告警面板。

## 9. 常见问题与注意事项

1. **不要把 Redis 当唯一数据源**：队列里的任务、信号量状态丢了会影响业务，关键数据必须落库。
2. **可靠性与性能取舍**：`BRPOP` 快但会丢消息；`RPOPLPUSH` + 处理中队列更可靠但更复杂。
3. **所有“先读后写”的组合都要考虑原子性**：要么用单条原子命令（`INCR`/`SET NX`/`ZADD`），要么用 Lua 脚本，要么用 `WATCH` + 重试。
4. **阻塞命令要独立连接**，并且设置合理超时与重连策略。
5. **锁不是万能**：需要跨故障转移保证时加 fencing token；不要用锁来替代数据库的唯一约束。
6. **内存管理**：日志、明细集合必须限长或定期清理；延迟队列的成员要有 TTL 或定期 `ZREMRANGEBYSCORE`。
7. **大 key 与慢命令**：`HGETALL`/`SMEMBERS`/`ZRANGE 0 -1` 在大集合上会阻塞主线程，改用 `SCAN` 系列或分页。
8. **监控**：队列长度（`LLEN`）、处理中队列堆积、延迟队列积压、锁等待时间都应纳入监控告警。
9. **版本差异**：`SET` 的 `NX/EX` 需 2.6.12+；Streams 需 5.0+；Lua 复制策略在 3.2 有变化；请以目标版本为准。

## 10. 小结

- **计数器与统计**：`INCR` 原子计数、有序集合做滑动窗口、分桶计数器控内存、HyperLogLog/位图做 UV 与日活；
- **日志**：列表 + `LTRIM` 限长，或 Streams + 消费组保证投递；
- **队列**：列表做 FIFO、`RPOPLPUSH` 做可靠队列、多列表做优先级、有序集合 + Lua 做延迟任务；
- **锁与信号量**：`SET NX EX` 加锁、Lua 校验释放、有序集合做计数信号量，强一致场景补 fencing token；
- **组件间通信**：pub/sub 做即时广播（允许丢消息），需要可靠时用 Streams 或专业消息队列。

这些组件的共同套路是：**用原子命令避免竞态，用 TTL 避免残留，用 Lua 把多步操作压成一次原子执行，用监控发现堆积**。具体命令与配置请始终以目标 Redis 版本的官方文档为准。

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
