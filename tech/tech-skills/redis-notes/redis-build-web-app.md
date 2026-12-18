---
title: redis<使用 Redis 构建 Web 应用>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<使用 Redis 构建 Web 应用>

> **一句话**：用 Redis 把「读」挡在数据库之外——会话、购物车、页面缓存、行缓存、访问统计五个构件，套路统一为「散列/有序集合建模 + TTL 保底 + pipeline 减往返 + 写库后删缓存」。

## 1. 背景与是什么

一个中等规模的 Web 应用在访问量上来之后，常见的瓶颈并不是业务计算，而是**对关系数据库的重复读写**：同一个商品页被成千上万人请求，每次都执行同样的 SQL；每次页面渲染都重新查询一组关联表；登录状态靠数据库里的 session 表做校验。Redis 作为内存数据结构服务器，天然适合承担这些“读多写少、允许短暂陈旧”的工作。

本篇整理用 Redis 构建 Web 应用的四个经典构件：

1. **登录会话（login cookie / session）**
2. **购物车（shopping cart）**
3. **页面缓存（page cache）**
4. **数据行缓存（row cache）**
5. 以及贯穿其中的**访问统计（analytics）**

它们共同的设计原则是：**把“读”尽量挡在数据库之外，把“写”尽量变成 Redis 里的增量更新**。

> 说明：本篇的示例代码沿用常见的 Python（redis-py）写法，命令语法以目标 Redis 版本为准；实际项目里 Redis key 的命名、TTL 与淘汰策略要统一规范。

## 2. 核心概念与原理

### 2.1 请求处理流水线

一个典型的请求处理链可以抽象成：

```text
用户请求 → 解析 Cookie（会话）→ 查页面缓存 → 命中则直接返回
                               → 未命中：查行缓存 → 未命中：查数据库
                                           → 回填行缓存 → 渲染模板
                               → 回填页面缓存 → 返回响应
```

- **会话与购物车**必须在用户身份确定之后、页面渲染之前完成；
- **缓存**要放在“代价最高”的一步之前，且写入时要带过期时间；
- **统计**通常在请求链的尾部异步进行，不阻塞主流程。

```mermaid
flowchart TD
    A["HTTP 请求"] --> B["解析 Cookie 令牌"]
    B --> C{"会话散列 login:token 存在?"}
    C -->|否| D["重定向 /login"]
    C -->|是| E["HMGET 取回 user/lang<br/>并 EXPIRE 续期（滑动过期）"]
    E --> F{"页面缓存 cache:page:path:lang 命中?"}
    F -->|命中| G["直接返回 HTML，零计算"]
    F -->|未命中| H{"行缓存 article:id 命中?"}
    H -->|命中| I["用行数据渲染模板"]
    H -->|未命中| J["回源数据库查询"]
    J --> K["HSET 回填行缓存 + EXPIRE"]
    K --> I
    I --> L["SETEX 回填页面缓存"]
    L --> M["返回响应"]
    G --> N["记录访问统计（pipeline，尾部执行）"]
    M --> N
```

图解说明：

- 这条链路的顺序是刻意的：**身份校验必须最先**（否则缓存键会带上错误的用户维度），**统计必须最后**（它不影响响应内容，出错也不能阻断主流程）。
- 越靠前的缓存层越粗、越省事但越容易陈旧（页面缓存）；越靠后越细、越新鲜但越贵（行缓存、数据库）。
- 每一层回填时都要带 TTL，TTL 是整套设计里唯一的「兜底一致性」手段——即使某次删除缓存失败，过期也会自动修正。

```text
一次请求可能经过的存储层（越往下越贵）

  ┌──────────────────────────────────────────────┐
  │ 页面缓存 cache:page:/product/42:zh-CN  (string)│ ← 命中即返回，最快
  └──────────────────────────────────────────────┘
                    │ 未命中
  ┌──────────────────────────────────────────────┐
  │ 行缓存  article:42                     (hash)  │ ← 命中可省一次 SQL
  └──────────────────────────────────────────────┘
                    │ 未命中
  ┌──────────────────────────────────────────────┐
  │ 关系数据库（真值来源）                          │ ← 最慢、最该被保护
  └──────────────────────────────────────────────┘

  命中率典型分布：页面缓存挡掉大部分 → 行缓存挡掉剩余的大部分 → 落到库的只剩零头
```

图解说明：

- 三层的粒度差异决定了失效成本：页面缓存一失效就要整页重渲染，行缓存一失效只影响一个对象。
- 判断缓存设计好坏看 `INFO stats` 的 `keyspace_hits / keyspace_misses`；命中率长期偏低，通常是 TTL 太短或键维度设计有误。
- 数据库是这套体系里唯一不能丢数据的层，缓存层随时可以重建——所以缓存里只放「可再生」的数据。

### 2.2 三个必须记住的约束

- **内存有限**：缓存是有代价的，必须有 TTL 与淘汰策略（`maxmemory-policy`，常见 `allkeys-lru`、`volatile-lru`）；
- **单线程阻塞**：不能在线上热路径用 `KEYS`、`HGETALL`（大散列）、`SMEMBERS`（大集合）；
- **缓存一致性靠 TTL**：Redis 不做主动失效通知，最简单的策略是“写库后删除缓存 + TTL 兜底”，更强的方案是 pub/sub 广播失效或延迟双删。

## 3. 详细用法与机制

### 3.1 登录 Cookie（会话）

最朴素的做法是把用户 ID 直接放进 Cookie，但这样用户可以随意伪造身份。安全的做法是：

- 登录成功后生成一个**随机的、不可猜测的令牌（token）**；
- 令牌作为 Cookie 发给浏览器，Redis 里保存 `token → 用户信息` 的映射并设置 TTL（同时记录该令牌最近访问时间，用于“活跃用户”统计与滑动过期）；
- 每次请求校验令牌是否有效，无效则要求重新登录。

用散列存储会话对象最自然：

```bash
# 登录成功：写会话散列 + 设置过期时间（30 分钟）
127.0.0.1:6379> HSET login:8a1f... user "1001" name "张三" ip "10.0.0.7"
(integer) 3
127.0.0.1:6379> EXPIRE login:8a1f... 1800
(integer) 1
# 校验：一次 HMGET 取回需要的字段
127.0.0.1:6379> HMGET login:8a1f... user name
1) "1001"
2) "张三"
# 登出
127.0.0.1:6379> DEL login:8a1f...
(integer) 1
```

对应的 Python 骨架：

```python
import secrets
import time
import redis

r = redis.Redis(decode_responses=True)
LOGIN_TTL = 1800  # 30 分钟

def login(user_id, name, ip):
    token = secrets.token_hex(16)          # 128 位随机令牌，不可预测
    key = f"login:{token}"
    pipe = r.pipeline()                    # 打包写入，减少往返
    pipe.hset(key, mapping={"user": user_id, "name": name, "ip": ip})
    pipe.expire(key, LOGIN_TTL)
    pipe.zadd("recent:", {token: time.time()})   # 记录最近活跃用户
    pipe.execute()
    return token                            # 作为 Cookie 返回

def get_session(token):
    if not token:
        return None
    key = f"login:{token}"
    session = r.hgetall(key)                # 小散列，直接取全量
    if not session:
        return None                         # 令牌不存在或已过期
    r.expire(key, LOGIN_TTL)                # 滑动过期：活跃用户不掉线
    r.zadd("recent:", {token: time.time()}) # 刷新活跃时间
    return session
```

要点：

- 令牌必须是**密码学随机**的（`secrets` / `uuid4` / CSPRNG），不能用自增 ID 或可预测时间戳；
- 校验时先确认会话存在再取用户信息，避免缓存穿透到数据库；
- “最近活跃用户”用有序集合保存（分值 = 时间戳），可配合 `ZREMRANGEBYSCORE` 定期清理超过 N 天的数据；
- 需要“限制同一账号同时登录数”等高级能力时，可再用集合维护 `user → tokens`。

```mermaid
sequenceDiagram
    participant U as 浏览器
    participant A as 应用
    participant R as Redis
    Note over U,A: 登录
    U->>A: POST /login (账号密码)
    A->>A: 校验通过，生成 CSPRNG 令牌
    A->>R: pipeline: HSET login:tok + EXPIRE 1800 + ZADD recent:
    R-->>A: OK
    A-->>U: Set-Cookie: token（HttpOnly/Secure/SameSite）
    Note over U,R: 每次请求（滑动过期）
    U->>A: GET /product/42 (带 Cookie)
    A->>R: HMGET login:tok user name
    R-->>A: 字段值 / 空
    A->>R: EXPIRE login:tok 1800 + ZADD recent:
    A-->>U: 200 页面
    Note over U,R: 登出
    U->>A: POST /logout
    A->>R: DEL login:tok
    R-->>A: 1
    A-->>U: 清 Cookie，跳转登录页
```

图解说明：

- 会话的核心是「**不可猜测的令牌 + 服务端映射**」：令牌本身不含任何用户信息，伪造它等于猜 128 位随机数。
- 每次请求都 `EXPIRE` 续期，就是「滑动过期」：活跃用户不会掉线，闲置 30 分钟后令牌自然失效，Redis 自动回收内存。
- 登录成功后必须换新令牌（删掉旧的），否则会中「会话固定攻击」；`ZADD recent:` 只是旁路统计，不应影响主流程的正确性。

```text
会话相关键的形状

  login:8a1f...        hash  {user, name, ip}        TTL 1800s（每次访问续期）
  cart:8a1f...         hash  {itemId → count}        TTL 7 天
  recent:              zset  {token → 时间戳}        定期 ZREMRANGEBYSCORE 清理
  user:1001:tokens     set   {token, token, ...}     可选：限制同时登录数

  令牌是随机串，不含用户 ID，所以：
    ① 泄露令牌 = 泄露该会话（因此 Cookie 必须 HttpOnly + Secure）
    ② Redis 里没有令牌 = 立刻失效（DEL 或过期），无需数据库参与
```

图解说明：

- 所有以令牌为后缀的键共享同一生命周期，用户登出时删掉令牌即可让相关键一起失效。
- `recent:` 与 `user:1001:tokens` 是**管理类键**，它们会随活跃用户数线性增长，必须配清理策略（`ZREMRANGEBYSCORE`、`SREM`），否则会成为隐性内存泄漏。
- 令牌不要用自增 ID 或时间戳：那会让攻击者可以枚举下一个用户的会话。

### 3.2 购物车

购物车与会话强绑定：用户没登录时用临时令牌做键，登录后把临时购物车合并到正式购物车并删除临时键。数据模型用散列最合适：`商品 ID → 数量`。

```python
def add_to_cart(session, item, count):
    key = f"cart:{session}"           # session 为登录令牌或临时令牌
    r.hset(key, item, count)
    r.expire(key, 7 * 24 * 3600)      # 购物车保留 7 天

def get_cart(session):
    return r.hgetall(f"cart:{session}")

def del_from_cart(session, item):
    return r.hdel(f"cart:{session}", item)

def merge_cart(temp_session, user_session):
    """登录后合并临时购物车，数量取两者较大值"""
    temp_key, user_key = f"cart:{temp_session}", f"cart:{user_session}"
    temp_cart = r.hgetall(temp_key)
    for item, count in temp_cart.items():
        current = int(r.hget(user_key, item) or 0)
        r.hset(user_key, item, max(current, int(count)))
    r.delete(temp_key)
```

为什么用散列而不是把整个购物车序列化成一个 JSON 字符串？

- 序列化方案在并发修改时会有“读-改-写”覆盖问题，需要 `WATCH` 或加锁；
- 散列可以**只改一个商品**（`HSET`/`HINCRBY`），天然避免覆盖；
- 散列可以**只读一个商品**（`HGET`），不必传输整个购物车。

删除商品时要处理“数量为 0”的情况（可以直接 `HDEL`）。

```mermaid
flowchart LR
    A["未登录访问"] --> B["分配临时令牌 temp"]
    B --> C["HSET cart:temp item count"]
    C --> D["登录成功"]
    D --> E["HGETALL cart:temp"]
    E --> F["逐个商品 HGET cart:user 取现有数量"]
    F --> G["HSET cart:user item max(现有, 临时)"]
    G --> H["DEL cart:temp"]
    H --> I["此后只用 cart:user"]
    C -.->|"未登录就放弃"| J["7 天 TTL 到期自动回收"]
```

图解说明：

- 合并策略选「取较大值」是电商常见做法：避免登录后购物车商品凭空减少；若要「相加」则可能超过库存，需要业务确认。
- 合并是**读-改-写**，同一用户的并发登录可能互相覆盖，需要时可用 pipeline + `WATCH cart:user` 或 Lua 脚本做成原子。
- 临时键一定要删（`DEL`）并保留 TTL，否则每个未登录访客都会留下一份 7 天的购物车内存。

```text
序列化方案 vs 散列方案（同一时刻改两个商品）

  序列化（一个 JSON 字符串）
    T1: GET cart → {"a":1,"b":1}
    T2: GET cart → {"a":1,"b":1}
    T1: SET cart {"a":2,"b":1}
    T2: SET cart {"a":1,"b":2}   ← T1 的修改被整份覆盖丢失

  散列（每个商品一个字段）
    T1: HSET cart a 2      T2: HSET cart b 2
    结果 cart = {a:2, b:2}   ← 两个修改互不干扰

  散列还带来两个好处：
    · 只读一个商品：HGET（不必拉整份 JSON）
    · 只增数量：HINCRBY（不必先读再写）
```

图解说明：

- 序列化方案的根本问题是**写粒度等于整个对象**，任何并发写都会退化成「后写覆盖先写」，只能靠 `WATCH`/锁补救。
- 散列把写粒度降到字段级，Redis 保证单条 `HSET`/`HINCRBY` 原子，天然并发安全。
- 但散列不能表达嵌套结构；购物车里若要存「商品 → {数量, 选中状态}」，要么拍平成多个字段（`a:qty`、`a:checked`），要么换回序列化并接受加锁成本。

### 3.3 页面缓存（page cache）

对于“渲染代价高、个性化弱”的页面（例如商品详情、首页、新闻正文），可以把**渲染好的 HTML/JSON 字符串**直接存成字符串键，命中则零计算返回。

```python
def cache_page(request_path, render_fn, ttl=60):
    key = f"cache:page:{request_path}"
    cached = r.get(key)
    if cached:
        return cached                       # 命中：直接返回
    page = render_fn()                      # 未命中：渲染（通常会查数据库）
    r.setex(key, ttl, page)                 # 写入并设置过期时间
    return page
```

关键设计点：

- **键要包含影响输出的所有维度**：语言、地区、页面变体等，例如 `cache:page:/product/42:zh-CN`；
- **TTL 要短**（几十秒到几分钟），用新鲜度换性能；过长会导致内容陈旧；
- **页面缓存的个性化**：如果页面含用户信息（如顶部登录名），可以只缓存公共片段（fragment），或把个性化部分留在应用层拼装；
- **失效策略**：内容更新时 `DEL` 对应键；难以枚举所有键时靠 TTL 自然过期，或用 pub/sub 广播“某类页面失效”的消息让各进程清理自己的本地缓存；
- **预热**：大促前用脚本把热点页面提前渲染好写入缓存，避免冷启动时的“惊群”。

### 3.4 数据行缓存（row cache）

页面缓存粒度太粗（整页），而且一旦失效就要整页重算；行缓存则把“对象”级别的数据缓存起来（通常用散列，对应数据库的一行），页面渲染时按需拼装。

```python
def get_article(article_id):
    key = f"article:{article_id}"
    article = r.hgetall(key)
    if article:
        return article                      # 命中行缓存
    article = db.query_article(article_id)  # 回源数据库
    if article:
        r.hset(key, mapping=article)
        r.expire(key, 300)                  # 5 分钟后自然过期
    else:
        r.setex(f"article:null:{article_id}", 60, "1")   # 缓存空值，防穿透
    return article
```

行缓存的两个核心问题：

1. **一致性**：数据更新后必须让缓存失效。常见三种做法：
   - 先更新数据库，再删除缓存（Cache-Aside，最常用；极端并发下仍可能读到旧值，必要时用“延迟双删”）；
   - 通过 `WATCH`/`MULTI` 做条件更新（更新时先 `WATCH` 该键，`MULTI` 里写库 + 写缓存，冲突则重试）；
   - 用 `PUBLISH` 通知所有应用进程清掉对应缓存键。
2. **粒度与键设计**：一行一个键，字段名保持与数据库列一致；如果对象有“版本号”，写入时比对版本可以避免旧数据覆盖新数据。

```mermaid
sequenceDiagram
    participant R as 读请求
    participant C as 写请求
    participant K as Redis 行缓存
    participant D as 数据库
    Note over R,D: 读路径（Cache-Aside）
    R->>K: HGETALL article:42
    alt 命中
        K-->>R: 行数据
    else 未命中
        K-->>R: 空
        R->>D: SELECT * FROM article WHERE id=42
        D-->>R: 行数据
        R->>K: HSET article:42 ... + EXPIRE 300
    end
    Note over C,D: 写路径：先改库，再删缓存（不是更新缓存）
    C->>D: UPDATE article SET ... WHERE id=42
    D-->>C: OK
    C->>K: DEL article:42
    Note over K: 下次读自然回源并回填新值
```

图解说明：

- 写路径的关键是**删缓存而不是更新缓存**：并发下「更新」容易把旧值写回去（两个写请求交叉，先写的值覆盖后写的），删除则让缓存回到「未命中」这个唯一安全状态。
- 读路径的两种失败要分别处理：数据不存在时缓存空值（`article:null:42`，短 TTL）防穿透；缓存恰好失效时用互斥锁/单飞防击穿。
- 先删缓存再改库是错的：删除后、改库前有读请求，会把旧值重新回填并长期存活。

```python
def update_article_with_watch(article_id, new_data):
    key = f"article:{article_id}"
    with r.pipeline() as pipe:
        while True:
            try:
                pipe.watch(key)
                old = pipe.hgetall(key)
                if old and int(old.get("version", 0)) >= new_data["version"]:
                    pipe.unwatch()
                    return False            # 缓存里已是更新版本，放弃
                pipe.multi()
                db.update_article(article_id, new_data)   # 业务库更新
                pipe.hset(key, mapping=new_data)          # 同步刷新缓存
                pipe.expire(key, 300)
                pipe.execute()
                return True
            except redis.WatchError:
                continue                    # 被其他客户端改过，重试
```

### 3.5 访问统计（analytics）

想回答“过去 5 分钟有多少次页面访问”“哪些页面最热”“有没有恶意刷接口”，可以用 Redis 做**滑动窗口计数**：

- 用有序集合记录每次访问：`ZADD recent:visit <时间戳> <路径+随机后缀>`；
- 统计时 `ZREMRANGEBYSCORE` 清掉窗口外的数据，再 `ZCARD` 得到窗口内访问量；
- 用计数器（`INCR`）按分钟/小时分桶记录总访问量，查询时把最近若干个桶相加。

```python
import time
import uuid

def record_visit(path):
    now = time.time()
    member = f"{path}:{uuid.uuid4().hex}"      # 保证成员唯一
    pipe = r.pipeline()
    pipe.zadd("recent:visit", {member: now})
    pipe.zremrangebyscore("recent:visit", 0, now - 300)   # 只保留 5 分钟
    pipe.incr(f"visit:count:{int(now // 60)}")             # 分钟级总计数
    pipe.expire(f"visit:count:{int(now // 60)}", 3600)
    pipe.execute()

def top_paths(n=10):
    """按路径聚合并排序（演示用，实际生产中应在写入时就按路径分桶）"""
    now = time.time()
    r.zremrangebyscore("recent:visit", 0, now - 300)
    counts = {}
    for member in r.zrange("recent:visit", 0, -1):
        path = member.split(":")[0]
        counts[path] = counts.get(path, 0) + 1
    return sorted(counts.items(), key=lambda kv: -kv[1])[:n]
```

更省内存的做法是写入时按路径分桶：`ZADD visit:/product/42 <ts> <uuid>`，每个路径一个有序集合，配合 `EXPIRE` 自动淘汰不活跃的路径。

统计的用途：

- 页面热度排序（把结果喂给首页推荐）；
- **防刷/限流**：同一 IP 或同一用户短时间内访问次数过多时拒绝请求（更规范的限流用 `INCR` + `EXPIRE` 或令牌桶）；
- 运营看板（实时 UV/PV，配合 HyperLogLog 做 UV 估算）。

```text
滑动窗口（明细法） vs 分桶计数（聚合）

明细法：recent:visit 是一个 zset，成员 = 路径+uuid，分值 = 时间戳
  时间轴 ──────────────────────────────────────►
  [10:01]  [10:02]      [10:04]  [10:05]   窗口 = 最近 5 分钟
  └──────── ZREMRANGEBYSCORE 清掉窗口外 ─────────┘
  ZCARD 得到窗口内访问量 → 精确，但内存随 QPS 线性增长

分桶法：visit:count:<分钟数> 每个桶一个计数器
  10:01 → 37      10:02 → 41      10:03 → 0
  10:04 → 52      10:05 → 48
  查询「最近 5 分钟」= 把最近 5 个桶相加
  优点：内存恒定（桶数 × 数字）   缺点：边界处不精确

按路径分桶（更省内存的明细法）：
  visit:/product/42 这个 zset 只存该路径的访问
  每个路径一个键 + EXPIRE 淘汰冷路径 → 热点路径才有明细
```

图解说明：

- 明细法适合「需要按任意维度二次聚合」的小流量场景；QPS 一上来，成员数会直接吃光内存。
- 分桶法内存恒定，是生产环境统计 PV 的默认选择；不精确的部分只在窗口边界，业务通常能接受。
- UV 用 HyperLogLog（`PFADD`/`PFCOUNT`），代价是标准误差；需要精确 UV 时只能在明细或数据库里做。

## 4. 典型完整流程示例

把上面几个构件串起来，一次请求的完整链路大致是：

```python
def handle_request(request, response):
    # 1. 会话
    session = get_session(request.cookie.get("token"))
    if not session:
        response.redirect("/login")
        return

    # 2. 页面缓存
    cache_key = f"cache:page:{request.path}:{session['lang']}"
    page = r.get(cache_key)
    if page is None:
        # 3. 行缓存 / 数据库
        data = get_article(request.path.rsplit("/", 1)[-1])
        page = render("article.html", data=data, user=session["name"])
        r.setex(cache_key, 60, page)

    # 4. 统计（放在最后，不影响主流程返回）
    record_visit(request.path)

    response.write(page)
```

输出与效果说明：第二次访问同一页面时，`GET` 命中页面缓存，直接返回 HTML，不再查询行缓存与数据库；统计在每次请求都会执行一次（一次 pipeline 往返）。

### 3.6 缓存更新模式与键设计

缓存与数据库的同步方式有三种经典模式，Web 场景里最常用的是 **Cache-Aside（旁路缓存）**：

- **Cache-Aside**：读时先查缓存，未命中查库并回填；写时**先更新数据库，再删除缓存**（不更新缓存，因为并发下更新缓存容易写入旧值）；
- **Write-Through**：写操作同时写缓存与数据库，由缓存层保证顺序，实现复杂；
- **Write-Behind**：写只写缓存，由后台批量刷库，性能最高但有丢数据风险。

删除缓存时若担心“删之前已有旧值被读回”，可以采用**延迟双删**：更新数据库 → 删除缓存 → 稍等几十毫秒 → 再删一次，覆盖掉回填的旧值。

键设计建议遵循“**业务:对象:ID:维度**”的统一前缀规范，例如：

```text
login:<token>                 会话散列
cart:<token>                  购物车散列
cache:page:/product/42:zh-CN  页面缓存字符串
article:42                    行缓存散列
recent:visit                  访问统计有序集合
```

统一前缀的好处：

- 便于用 `SCAN` 按前缀统计与排查；
- 便于为不同类型的键设置不同的 TTL 与监控；
- 避免不同业务之间键名冲突（例如两个模块都用了 `user:1`）。

### 3.7 缓存预热与灰度

新部署或缓存被清空后，瞬间的缓存未命中会给数据库造成洪峰。应对办法：

- 上线前用脚本按“热点榜单”提前渲染并写入页面缓存；
- 灰度放流量：先切 5% 流量观察数据库负载与命中率（`INFO stats` 的 `keyspace_hits`/`keyspace_misses`），再逐步放大；
- 给 TTL 加随机抖动，避免大量键在同一秒过期造成雪崩。

### 3.8 监控与容量规划

缓存做得好不好，最终要靠指标说话。至少要盯住这几项：

- **命中率**：`INFO stats` 中的 `keyspace_hits` 与 `keyspace_misses`，命中率长期偏低说明 TTL、键设计或回源逻辑有问题；
- **内存**：`INFO memory` 的 `used_memory` 与 `maxmemory`，以及淘汰计数（`evicted_keys`，出现在 `INFO stats`）；
- **延迟与慢查询**：`SLOWLOG GET` 观察是否出现 `HGETALL`、`SORT` 等慢命令；
- **连接数**：`INFO clients` 的 `connected_clients` 与阻塞客户端数量（`blocked_clients`）。

容量规划的经验做法是：先用真实流量跑一段时间，统计单个键的平均体积（`MEMORY USAGE key`）与键数量，再按“目标数据量 × 1.5 安全系数”配置内存，并设置 `maxmemory-policy` 兜底。

```mermaid
flowchart TD
    A["大量请求打到数据库"] --> B{"是哪种失效模式?"}
    B -->|"查的键根本不存在<br/>（穿透）"| C["每次都未命中 → 每次都回源"]
    C --> C1["对策：缓存空值 + 短 TTL<br/>或前置布隆过滤器"]
    B -->|"单个热点键刚过期<br/>（击穿）"| D["同一瞬间大量请求同时回源"]
    D --> D1["对策：SET lock NX EX 互斥锁 / 单飞<br/>或热点键永不过期 + 后台异步刷新"]
    B -->|"大批键同一时刻过期<br/>（雪崩）"| E["命中率瞬间归零"]
    E --> E1["对策：TTL 加随机抖动<br/>低峰期分批预热"]
    B -->|"Redis 挂了 / 被淘汰"| F["缓存整体不可用"]
    F --> F1["对策：限流降级、熔断回源<br/>本地进程内缓存兜底"]
```

图解说明：

- 穿透、击穿、雪崩是三种**不同的**失效形态，治理手段也完全不同：穿透要拦「不存在的键」，击穿要拦「并发回源」，雪崩要打散「过期时间」。
- 三者的共同兜底是**保护数据库**：限流、熔断、降级到静态页，比任何缓存技巧都重要。
- 排查时先看 `INFO stats` 的 `keyspace_misses` 与数据库 QPS 的相关性，再对症下药，不要一上来就加锁。

## 5. 常见问题与注意事项

1. **缓存穿透**：查询不存在的键导致每次都回源。解决办法：缓存空值 + 短 TTL，或前置布隆过滤器。
2. **缓存击穿**：某个热点键过期瞬间大量请求同时回源。解决办法：互斥锁（`SET lock NX EX`）/单飞（singleflight）/热点键永不过期 + 后台异步刷新。
3. **缓存雪崩**：大量键同时过期。解决办法：TTL 加随机抖动，或在低峰期分批预热。
4. **一致性问题**：写库后忘记删缓存是最常见的线上事故；删除操作最好放在同一个业务事务逻辑里并有日志。
5. **大键**：把整个用户对象塞进一个字符串/散列会导致单键过大，`HGETALL` 会阻塞。拆分粒度，超过一定大小改用分页读取（`HSCAN`）。
6. **会话固定攻击**：登录成功后必须**更换令牌**（旧的 `DEL` 掉），否则攻击者预先种下的令牌会生效。
7. **Cookie 安全**：令牌 Cookie 应设置 `HttpOnly`、`Secure`、`SameSite`，防止 XSS 窃取与 CSRF。
8. **不要把 Redis 当唯一存储**：会话与购物车丢了会直接影响用户，重要数据要有数据库落地与恢复方案。
9. **过期与淘汰策略**：确认 `maxmemory` 与 `maxmemory-policy`，否则缓存可能被随机驱逐（或 OOM）。
10. **统计的正确性**：滑动窗口用有序集合存明细会占内存，量级大时应改用分桶计数器（HyperLogLog 做 UV、`INCR` 做 PV）。

## 6. 小结

- **会话**用“随机令牌 + 散列 + TTL + 滑动过期”，令牌要不可预测、登录后要换令牌；
- **购物车**用散列按商品粒度读写，避免序列化方案带来的并发覆盖；
- **页面缓存**存渲染结果，短 TTL、键含全部变体维度，靠 TTL 与主动删除做失效；
- **行缓存**用散列对应数据库行，配合 `WATCH`/版本号/延迟双删处理一致性；
- **访问统计**用有序集合做滑动窗口、用计数器做分桶汇总，服务于热度排序与限流。

这四个构件的共同套路是：**用 Redis 吸收读流量，用 TTL 保证最终一致，用 pipeline 减少往返，用散列/有序集合避免大键与阻塞**。具体命令选项与配置项请以目标 Redis 版本为准。

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建应用程序组件](redis-build-app-components.md)
