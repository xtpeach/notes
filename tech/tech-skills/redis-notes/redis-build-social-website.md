---
title: redis<构建简单的社交网站>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<构建简单的社交网站>

> **一句话**：一个社交网站刚好把 Redis 五种基础数据结构用了个遍——**string 存会话令牌、hash 存对象、zset 存时间线、set 存关注关系、INCR 存 ID 生成器**；核心难点是「扇出写」与「大 V 推拉结合」。

redis<构建简单的社交网站>

本篇用 Redis 从零搭建一个简化版社交网站，串起「登录会话 → 用户资料 → 发布动态 → 时间线 → 关注关系 → 登出」这条完整链路。

选择这个案例的原因在于：社交网站几乎用到了 Redis 的全部基础数据结构——**string** 存会话令牌、**hash** 存用户与动态的字段、**list** 存时间线、**set** 存关注关系、**zset** 存带时间戳的排序流。它是检验「Redis 数据结构选型」是否过关的最佳练习。

需要说明：本篇是一个**教学用的最小可行设计**，演示的是数据结构与模式的组合方式，不是可以直接上线的方案。真实的社交网站还要考虑分片、缓存穿透、大 V 扇出、权限模型、反垃圾等大量问题，这些在最后一节单独讨论。

## 1. 背景与需求

### 1.1 要做什么

一个社交网站通常包含这些功能：

1. 用户注册、登录、保持登录态、登出。
2. 用户可以填写并修改个人资料（用户名、昵称、简介等）。
3. 用户可以发布状态（status/post），其他用户可以看到。
4. 用户可以关注（follow）其他用户，形成单向关注关系。
5. 主页时间线（home timeline）：显示「我关注的人 + 我自己」发布的动态。
6. 个人时间线（profile timeline）：显示某个用户自己发布的全部动态。
7. 查看某条动态的详情（内容 + 作者信息）。
8. 可以取消关注。

### 1.2 为什么用 Redis

- **读写比极高**：社交网站的读（刷时间线）远多于写（发动态），Redis 的内存读取天然适合。
- **数据结构刚好够用**：时间线是「有序、可截断的列表」，关注关系是「去重集合」，用户资料是「字段集合」，都不需要复杂的关系模型。
- **扇出写（fan-out on write）很容易**：一条动态推给 N 个关注者，本质是 N 次 `LPUSH`/`ZADD`，Redis 能扛住。
- **可裁剪**：可以只用 Redis 做时间线和会话，持久数据仍然落在关系数据库里，两者互补。

### 1.3 整体 key 设计

| key 模式 | 类型 | 内容 |
| --- | --- | --- |
| `login:<token>` | string | 令牌 → 用户 ID，带过期时间 |
| `user:<uid>` | hash | 用户资料字段 |
| `username:<name>` | string | 用户名 → 用户 ID（保证唯一） |
| `uid:next` | string | 自增的用户 ID 生成器 |
| `status:next` | string | 自增的动态 ID 生成器 |
| `status:<sid>` | hash | 单条动态的字段（内容、作者、时间戳） |
| `profile:<uid>` | list / zset | 该用户自己发布的动态 ID |
| `home:<uid>` | list / zset | 该用户的主页时间线动态 ID |
| `followers:<uid>` | set | 关注了 uid 的用户 ID 集合 |
| `following:<uid>` | set | uid 关注的用户 ID 集合 |

命名统一用 `名词:<ID>` 的形式，冒号分层便于 `SCAN MATCH` 批量操作与按前缀清理。

```text
键之间的引用关系（数据模型）

  uid:next ──INCR──► 用户 ID
  status:next ─INCR─► 动态 ID

  login:<token> ──► uid                      （会话：令牌 → 用户 ID）
  username:<name> ─► uid                     （唯一索引，SET NX 抢占）

  user:<uid>        hash  {username, password, name, bio, created_at}
       ▲
       │ 引用
  status:<sid>      hash  {message, posted_at, uid} ──┘  作者

  profile:<uid>     zset  {sid → posted_at}   该用户自己发的
  home:<uid>        zset  {sid → posted_at}   我关注的人 + 我自己

  following:<uid>   set   {uid...}   我关注了谁
  followers:<uid>   set   {uid...}   谁关注了我

  时间线只存 ID（索引），内容永远现查 status:<sid>
```

图解说明：

- 两类数据要分清：**权威数据**（`user:<uid>`、`status:<sid>`）与**派生索引**（时间线、关注集合、会话）。派生数据丢了可以重建，权威数据丢了就是事故。
- 时间线只存 ID 是省内存的关键：一条动态的内容只存一份，却可以出现在 N 个人的 `home:` 里。
- `home:<uid>` 的内容是「我关注的人 + 我自己」，所以取消关注时**不需要**清理时间线——读时过滤即可（第 5.3 节）。

## 2. 登录与会话（Session）

### 2.1 设计思路

Web 应用传统的登录态实现是「服务端 session + 客户端 cookie」，session 存在应用服务器的内存里，一旦多实例部署就要做 session 共享。Redis 天然就是共享内存，用它存 session 是最常见的用法。

流程：

1. 用户提交用户名和密码，服务端校验（密码校验必须在应用层完成，Redis 只存结果）。
2. 校验通过后，生成一个**随机且不可预测的令牌（token）**，例如 UUID 或加密安全的随机串。
3. 把 `login:<token>` → `uid` 写入 Redis，并设置过期时间（比如 30 天）。
4. 把 token 通过 `Set-Cookie` 写回浏览器（建议 `HttpOnly`、`Secure`、`SameSite=Lax`）。
5. 后续请求带上 cookie，服务端用 token 查出 uid；查不到就认为未登录。

### 2.2 代码示例

```python
import hmac
import secrets
import time
import redis

conn = redis.Redis(decode_responses=True)

SESSION_TTL = 30 * 24 * 3600   # 会话有效期 30 天

def create_session(uid):
    """登录成功时调用：生成令牌并写入 Redis"""
    token = secrets.token_urlsafe(32)     # 256 位随机，足够不可猜测
    # key: login:<token>，value: uid
    conn.setex("login:" + token, SESSION_TTL, uid)
    return token

def get_uid_by_token(token):
    """每次请求时调用：用 cookie 里的 token 换取用户 ID"""
    if not token:
        return None
    uid = conn.get("login:" + token)
    return int(uid) if uid else None

def extend_session(token, ttl=SESSION_TTL):
    """可选：活跃用户自动续期，避免频繁重新登录"""
    conn.expire("login:" + token, ttl)
```

登录接口的骨架：

```python
def login(username, password):
    # 1. 用用户名取出用户 ID
    uid = conn.get("username:" + username.lower())
    if not uid:
        return None                      # 用户不存在
    uid = int(uid)

    # 2. 取出密码散列并校验（这里用 hmac.compare_digest 做常量时间比较）
    stored = conn.hget("user:%d" % uid, "password")
    if not stored or not hmac.compare_digest(stored, hash_password(password)):
        return None                      # 密码错误

    # 3. 生成令牌
    return create_session(uid)
```

> 安全要点：
> - 令牌必须是**密码学安全随机**生成的，不能用自增 ID 或时间戳。
> - 密码**绝不能明文存**在 Redis 里，必须加盐做单向散列（现代做法是 Argon2、bcrypt、scrypt 之类的慢散列，而不是裸 SHA-256）。
> - `hmac.compare_digest` 用于避免时序侧信道。
> - 令牌本身比 session ID 更像「bear token」，一旦泄露即等于登录，因此 cookie 必须 `HttpOnly` + `Secure`。

### 2.3 登出与「最近登录令牌」

登出很简单，删除令牌即可：

```python
def logout(token):
    conn.delete("login:" + token)
```

但很多应用还希望提供「退出所有设备」的功能。这就要求记录「这个用户当前有哪些活跃令牌」。做法是额外维护一个集合：

```python
def create_session_with_tracking(uid):
    token = secrets.token_urlsafe(32)
    pipe = conn.pipeline()
    pipe.setex("login:" + token, SESSION_TTL, uid)
    pipe.sadd("sessions:%d" % uid, token)
    pipe.execute()
    return token

def logout_everywhere(uid):
    """退出所有设备：遍历令牌集合逐个删除"""
    tokens = conn.smembers("sessions:%d" % uid)
    pipe = conn.pipeline()
    for token in tokens:
        pipe.delete("login:" + token)
    pipe.delete("sessions:%d" % uid)
    pipe.execute()
```

注意这里 `sessions:<uid>` 是 set，会随登录次数增长，且令牌过期后不会被自动清理。生产上通常会做定期清理：遍历集合检查 `TTL`，把已过期的令牌移出集合（`SMEMBERS` 对大集合有阻塞风险，应使用 `SSCAN`）。

```mermaid
sequenceDiagram
    participant U as 浏览器
    participant A as 应用
    participant R as Redis
    Note over U,R: 登录
    U->>A: POST /login (username, password)
    A->>R: GET username:zhangsan
    R-->>A: uid
    A->>R: HGET user:1001 password
    R-->>A: 散列值（常量时间比较）
    A->>R: SETEX login:<token> 30天 1001 + SADD sessions:1001 <token>
    R-->>A: OK
    A-->>U: Set-Cookie: token（HttpOnly + Secure）
    Note over U,R: 请求校验
    U->>A: GET /home（带 Cookie）
    A->>R: GET login:<token>
    alt 令牌有效
        R-->>A: 1001
        A-->>U: 200 时间线
    else 令牌不存在或已过期
        R-->>A: nil
        A-->>U: 302 /login
    end
    Note over U,R: 登出 / 退出所有设备
    U->>A: POST /logout
    A->>R: DEL login:<token>（+ SREM sessions:1001）
    R-->>A: 1
    A-->>U: 清 Cookie
```

图解说明：

- 密码校验留在应用层（慢散列 + 常量时间比较），Redis 只负责「令牌 → uid」这一层映射，不参与密码逻辑。
- 令牌是**不透明随机串**，里面不塞任何权限或用户信息：这样权限变更立即生效，且泄露后无法反推用户资料。
- `sessions:<uid>` 让「退出所有设备」成为可能，但它不会随令牌过期自动清理，必须有后台任务用 `SSCAN` 巡检，否则就是内存泄漏。

## 3. 用户资料（Profile）

### 3.1 用 hash 存对象

```bash
# 注册时创建用户
127.0.0.1:6379> incr uid:next
(integer) 1001
127.0.0.1:6379> hset user:1001 username "zhangsan" name "张三" bio "喜欢折腾 Redis" created_at 1731571200
(integer) 4
127.0.0.1:6379> set username:zhangsan 1001
OK
127.0.0.1:6379> hgetall user:1001
1) "username"
2) "zhangsan"
3) "name"
4) "张三"
5) "bio"
6) "喜欢折腾 Redis"
7) "created_at"
8) "1731571200"
```

`username:<name>` 负责保证用户名的**唯一性**：注册时用 `SET username:<name> <uid> NX`，返回 `nil` 说明已被占用。

```python
def register(username, password, name, bio=""):
    username = username.lower()                # 统一大小写，避免 "ZhangSan" 与 "zhangsan" 冲突
    uid = conn.incr("uid:next")

    # 保证用户名唯一：只有 key 不存在才写入
    if not conn.set("username:" + username, uid, nx=True):
        return None                            # 用户名已被占用

    pipe = conn.pipeline()
    pipe.hset("user:%d" % uid, mapping={
        "username": username,
        "password": hash_password(password),   # 存散列，不存明文
        "name": name,
        "bio": bio,
        "created_at": int(time.time()),
    })
    pipe.execute()
    return uid
```

### 3.2 读取与更新

```python
def get_user(uid):
    """取回用户资料（字典形式）"""
    return conn.hgetall("user:%d" % uid) or None

def get_users(uids):
    """批量取回多个用户资料，用流水线减少网络往返"""
    pipe = conn.pipeline(False)                # False = 非事务型流水线
    for uid in uids:
        pipe.hgetall("user:%d" % uid)
    return pipe.execute()

def update_profile(uid, **fields):
    """局部更新字段，不需要读出整个对象"""
    conn.hset("user:%d" % uid, mapping=fields)
```

`hset` 的局部更新能力是 hash 相比「整个对象序列化成 JSON 存 string」的最大优势：改一个字段不需要读—改—写，也不需要担心并发覆盖。

### 3.3 注意事项

- **所有值都是字符串**，数字、布尔都要客户端自己转换。
- 密码散列不应与其他公开资料混在同一个 hash 里（否则一次 `HGETALL` 就会把它带出去），更好的做法是把 `password` 单独存一个 key，或在返回给前端前显式剔除。
- 用户数很大时，`user:<uid>` 的数量也随之增长，需要有淘汰或冷热分离策略（比如只缓存最近活跃用户）。
- Redis 的 hash 不支持字段级过期（以具体版本为准），如果只想让某些字段过期，需要自行拆分 key。

## 4. 发布状态（Status）

### 4.1 设计

一条动态包含：唯一 ID、作者 UID、内容、发布时间戳。存成 hash：

```bash
127.0.0.1:6379> incr status:next
(integer) 50001
127.0.0.1:6379> hset status:50001 message "今天把 Redis 集群搭起来了" posted_at 1731571200 uid 1001
(integer) 3
```

ID 用 `INCR` 生成，天然递增且有序，可以直接用来做「按时间先后排序」的游标。

### 4.2 扇出写（fan-out on write）

发布动态时需要做三件事：

1. 把动态写入 `status:<sid>`。
2. 推入作者的个人时间线 `profile:<uid>`。
3. 推入**每个关注者**的主页时间线 `home:<follower>`。

```python
POSTS_PER_USER = 1000        # 每条时间线最多保留多少条

def post_status(uid, message):
    """发布一条动态，并扇出到所有关注者的主页时间线"""
    sid = conn.incr("status:next")
    now = time.time()

    pipe = conn.pipeline(False)
    # 1. 保存动态本身
    pipe.hset("status:%d" % sid, mapping={
        "message": message,
        "posted_at": now,
        "uid": uid,
    })
    # 2. 推入作者的个人时间线
    pipe.lpush("profile:%d" % uid, sid)
    pipe.ltrim("profile:%d" % uid, 0, POSTS_PER_USER - 1)
    pipe.execute()

    # 3. 扇出：推给所有关注者
    followers = conn.smembers("followers:%d" % uid)
    pipe = conn.pipeline(False)
    for follower in followers:
        if follower == str(uid):
            continue                       # 自己已经通过 profile 处理过了
        pipe.lpush("home:%s" % follower, sid)
        pipe.ltrim("home:%s" % follower, 0, POSTS_PER_USER - 1)
    pipe.execute()

    return sid
```

关键点：

- `LPUSH` + `LTRIM` 组合保证时间线是**定长**的，不会无限增长。
- 扇出是**批量流水线**执行，比逐条命令快一个数量级。
- 关注者很多时（大 V），这一步会很慢——这是扇出写模式的固有代价，见第 8 节。

```mermaid
flowchart TD
    A["用户 1001 发布动态"] --> B["INCR status:next → sid"]
    B --> C["HSET status:sid<br/>{message, posted_at, uid}"]
    C --> D["ZADD profile:1001 sid→ts"]
    D --> E["ZREMRANGEBYRANK profile:1001<br/>裁剪到最近 N 条"]
    E --> F["SMEMBERS followers:1001"]
    F --> G{"遍历每个粉丝"}
    G -->|粉丝 1002| H["ZADD home:1002 sid→ts<br/>+ ZREMRANGEBYRANK 裁剪"]
    G -->|粉丝 1003| I["ZADD home:1003 sid→ts<br/>+ ZREMRANGEBYRANK 裁剪"]
    G -->|... 1000 万粉丝| J["扇出写：N 次写入<br/>耗时与粉丝数成正比"]
    H --> K["读时间线时零合并<br/>直接 ZREVRANGE home:uid"]
    I --> K
    J --> L["大 V 必须换成推拉结合"]
```

图解说明：

- 扇出写把成本放在**发布时**：写放大 N 倍，换来读取时只需一次 `ZREVRANGE`，没有任何合并计算。
- `ZREMRANGEBYRANK` 裁剪必须和写入放同一个 pipeline 里，否则时间线会先涨后缩，中间的峰值可能撑爆内存。
- 成本曲线完全由粉丝数决定：普通用户（几十粉丝）几乎瞬间完成，大 V（百万粉丝）会成为阻塞点，这正是推拉结合要解决的问题。

### 4.3 用 zset 代替 list

用 list 存时间线有一个问题：`LPUSH` 的顺序取决于**写入先后**，而不是动态的 `posted_at`。如果某个用户的动态是延迟写入的，顺序就会错乱。

改用 zset，把时间戳作为 score，顺序就由时间决定：

```python
def post_status_zset(uid, message):
    sid = conn.incr("status:next")
    now = time.time()

    pipe = conn.pipeline(False)
    pipe.hset("status:%d" % sid, mapping={
        "message": message, "posted_at": now, "uid": uid,
    })
    pipe.zadd("profile:%d" % uid, {sid: now})
    # 只保留最近 N 条：按排名裁剪
    pipe.zremrangebyrank("profile:%d" % uid, 0, -(POSTS_PER_USER + 1))
    pipe.execute()

    followers = conn.smembers("followers:%d" % uid)
    pipe = conn.pipeline(False)
    for follower in followers:
        pipe.zadd("home:%s" % follower, {sid: now})
        pipe.zremrangebyrank("home:%s" % follower, 0, -(POSTS_PER_USER + 1))
    pipe.execute()
    return sid
```

zset 的额外好处是**天然支持按时间范围分页**：`ZRANGEBYSCORE home:<uid> <max_ts> -inf LIMIT 0 20` 可以做「加载更早的动态」，而 list 只能按位置翻页。

代价是内存：zset 每个元素要多存一个 score，且超过紧凑编码阈值后要用跳表 + 哈希表，比 list 更占内存。这是标准的时空权衡。

```text
list 时间线 vs zset 时间线

  list（写入顺序 = 位置顺序）
    LPUSH a → [a]
    LPUSH c → [c, a]
    LPUSH b → [b, c, a]     ← b 的 posted_at 其实早于 c，顺序错了
    分页：LRANGE 0 19 / 20 39（按位置，深翻页慢）
    淘汰：LTRIM 0 999（只能按位置）

  zset（时间戳 = score，顺序由时间决定）
    ZADD a→10:01  → {a:10:01}
    ZADD c→10:03  → {a:10:01, c:10:03}
    ZADD b→10:02  → {a:10:01, b:10:02, c:10:03}   ← 顺序自动正确
    分页：ZRANGEBYSCORE (上一页最小ts-ε) -inf LIMIT 0 20（游标，翻多深都一样快）
    淘汰：ZREMRANGEBYRANK 0 -(N+1)（按排名）
    代价：每个成员多存一个 score；大集合用跳表 + 哈希表，更占内存
```

图解说明：

- list 的顺序由**写入先后**决定，一旦有延迟写入、跨实例重投或补历史动态，顺序就会与真实发布时间不一致。
- zset 的顺序由 score 决定，天然支持「按时间游标翻页」，避免深分页性能塌陷。
- 如果动态 ID 本身就是 `INCR` 生成的递增整数，也可以直接拿 ID 当 score（比浮点时间戳更精确，且省掉一个字段的精度顾虑）。

## 5. 时间线（Timeline）

### 5.1 读取主页时间线

```python
def get_home_timeline(uid, page=1, page_size=20):
    """读取主页时间线：取出动态 ID，再批量取出动态内容与作者信息"""
    start = (page - 1) * page_size
    end = start + page_size - 1

    # 1. 取一页动态 ID（降序，最新的在前）
    sids = conn.zrevrange("home:%d" % uid, start, end)
    if not sids:
        return []

    # 2. 批量取动态内容
    pipe = conn.pipeline(False)
    for sid in sids:
        pipe.hgetall("status:%s" % sid)
    statuses = pipe.execute()

    # 3. 批量取作者资料
    author_ids = list({s["uid"] for s in statuses if s})
    pipe = conn.pipeline(False)
    for aid in author_ids:
        pipe.hgetall("user:%s" % aid)
    authors = {aid: data for aid, data in zip(author_ids, pipe.execute())}

    # 4. 组装返回结构
    result = []
    for s in statuses:
        if not s:
            continue                     # 动态已被删除，跳过
        author = authors.get(s["uid"], {})
        result.append({
            "id": s.get("id"),
            "message": s["message"],
            "posted_at": float(s["posted_at"]),
            "author": {
                "id": s["uid"],
                "name": author.get("name", ""),
                "username": author.get("username", ""),
            },
        })
    return result
```

三个要点：

1. **三次往返取完整页数据**，而不是每个动态各发几次请求——这是流水线最重要的价值。
2. **用 set 去重作者 ID**：同一个作者可能在一页里出现多次，避免重复查询。
3. **容忍数据缺失**：动态可能被删除（`status:<sid>` 不存在），作者可能已注销，此时 `hgetall` 返回空字典，代码要能跳过而不是抛异常。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as 应用
    participant R as Redis
    C->>A: GET /home?page=1&size=20
    A->>R: ZREVRANGE home:1001 0 19
    R-->>A: [sid1, sid2, ... sid20]（第 1 次往返）
    A->>R: pipeline: HGETALL status:sid1 ... status:sid20
    R-->>A: 20 份动态内容（第 2 次往返）
    Note over A: 用 set 对 uid 去重 → 作者可能只有 5 个
    A->>R: pipeline: HGETALL user:1001 ... user:1005
    R-->>A: 5 份用户资料（第 3 次往返）
    Note over A: 组装结果，跳过内容为空（已删除）的动态
    A-->>C: JSON 时间线
```

图解说明：

- 无论一页有 20 条还是 100 条动态，**往返次数恒定为 3 次**——这就是 pipeline 相对「每条动态查一次」的数量级优势。
- 中间那次「作者 ID 去重」很关键：一页 20 条动态往往只来自少数几个作者，去重能把第 3 次往返的数据量压到几份。
- 组装阶段必须能容忍空结果：动态被删、用户注销都会让 `HGETALL` 返回空，代码要跳过而不是抛异常，这也是「读时过滤」能替代「写时清理」的前提。

### 5.2 个人时间线

个人时间线更简单：直接读 `profile:<uid>`。

```python
def get_profile_timeline(uid, page=1, page_size=20):
    start = (page - 1) * page_size
    sids = conn.zrevrange("profile:%d" % uid, start, start + page_size - 1)
    # 后续取内容的逻辑与主页时间线完全一致，可抽成公共函数
    return fetch_statuses(sids)
```

### 5.3 删除动态

```python
def delete_status(uid, sid):
    """删除自己的动态，并从所有时间线中移除"""
    status = conn.hgetall("status:%d" % sid)
    if not status:
        return False
    if status["uid"] != str(uid):
        return False                     # 只能删自己的

    pipe = conn.pipeline(False)
    pipe.delete("status:%d" % sid)
    pipe.zrem("profile:%d" % uid, sid)
    followers = conn.smembers("followers:%d" % uid)
    for follower in followers:
        pipe.zrem("home:%s" % follower, sid)
    pipe.execute()
    return True
```

**这是一个明显的性能陷阱**：删除要从所有关注者的时间线里 `ZREM`，对大 V 来说是一次巨大的扇出。实践中通常**不做即时清理**：删除时只删 `status:<sid>`，时间线里残留的 ID 在读取时因为查不到内容而被跳过（第 5.1 节的第 3 点）。这就是「**读时过滤**」替代「写时清理」的思路。

## 6. 关注关系（Follow）

### 6.1 双向 set 维护

关注是**单向**关系：用户 A 关注用户 B，不代表 B 关注 A。需要维护两个 set：

- `following:<uid>`：uid 关注了谁。
- `followers:<uid>`：谁关注了 uid。

```python
def follow(uid, target_uid):
    """uid 关注 target_uid"""
    if uid == target_uid:
        return False                     # 不允许关注自己
    pipe = conn.pipeline(False)
    pipe.sadd("following:%d" % uid, target_uid)
    pipe.sadd("followers:%d" % target_uid, uid)
    pipe.execute()
    return True

def unfollow(uid, target_uid):
    pipe = conn.pipeline(False)
    pipe.srem("following:%d" % uid, target_uid)
    pipe.srem("followers:%d" % target_uid, uid)
    pipe.execute()
    return True

def is_following(uid, target_uid):
    return conn.sismember("following:%d" % uid, target_uid)

def get_followers(uid):
    return conn.smembers("followers:%d" % uid)

def get_following(uid):
    return conn.smembers("following:%d" % uid)
```

注意：这里用 `SADD`/`SREM` 天然是**幂等**的——重复关注不会重复添加，取消不存在的关注也不会报错，非常适合做这类关系数据。

但要注意 `SMEMBERS` 在大集合上的阻塞问题：粉丝数百万的大 V，`SMEMBERS followers:<uid>` 会返回巨量数据。应该改用 `SSCAN` 分批遍历，或者干脆不提供「拉全量粉丝列表」的接口。

### 6.2 关系查询

```bash
# 共同关注
127.0.0.1:6379> sinter following:1001 following:1002
1) "1005"

# 我关注了但对方没关注我（单相思）
127.0.0.1:6379> sdiff following:1001 followers:1001

# 互相关注（双向关注）
127.0.0.1:6379> sinter following:1001 followers:1001
```

集合运算是 set 相对其他结构最大的优势。代价是运算成本 O(N)，对大集合要在低峰期做或离线计算后缓存。

```text
用集合运算回答关系问题（1001 的视角）

  following:1001 = {1002, 1003, 1005}     我关注的人
  followers:1001 = {1002, 1004, 1005}     关注我的人

  SINTER following:1001 following:1002  → 「共同关注」
  SDIFF  following:1001 followers:1001  → 「我关注了但对方没回关」（单相思）
  SINTER following:1001 followers:1001  → 「互相关注」

  ┌──────────── following:1001 ────────────┐
  │   1003        1005          1002       │
  │              (互关)        (互关)      │
  └────────────────────────────────────────┘
                 ┌──────────── followers:1001 ────────────┐
                 │   1004        1005          1002       │
                 └────────────────────────────────────────┘
                 交集 = {1002, 1005}   差集 = {1003}（单相思）

  代价：SINTER/SDIFF/SUNION 都是 O(N)，百万级粉丝集合上执行会阻塞主线程
```

图解说明：

- 关系类问题用集合运算一行命令就能回答，不需要在应用层拉全量数据自己算——这是 set 相对 list/zset 的最大优势。
- 但运算成本与集合大小成正比，大 V 的共同关注查询会阻塞主线程；生产上应改为离线计算后把结果缓存成一个键（如 `common:1001:1002`，带 TTL）。
- 还要注意 `SMEMBERS`、`SINTER` 这类命令的返回值可能非常大，客户端要有分页或数量上限的保护。

### 6.3 关注后补时间线

新关注一个人之后，他之前发布的动态需要补进「我」的主页时间线，否则新关注的人的主页是空的：

```python
def follow_and_backfill(uid, target_uid, limit=50):
    """关注并把对方最近的动态补进自己的主页时间线"""
    if uid == target_uid:
        return False

    pipe = conn.pipeline(False)
    pipe.sadd("following:%d" % uid, target_uid)
    pipe.sadd("followers:%d" % target_uid, uid)
    pipe.execute()

    # 取出对方最近 limit 条动态（带 score）
    recent = conn.zrevrange("profile:%d" % target_uid, 0, limit - 1, withscores=True)
    if recent:
        pipe = conn.pipeline(False)
        for sid, score in recent:
            pipe.zadd("home:%d" % uid, {sid: score})
        pipe.zremrangebyrank("home:%d" % uid, 0, -(POSTS_PER_USER + 1))
        pipe.execute()
    return True
```

取消关注时对应地把对方的动态从主页时间线移除即可（同样建议限制数量，或采用「读时过滤」策略）。

## 7. 完整流程串起来

一个用户从注册到刷时间线的完整调用链：

```python
# 1. 注册
uid = register("zhangsan", "s3cret", "张三", bio="喜欢折腾 Redis")

# 2. 登录，拿到令牌
token = login("zhangsan", "s3cret")

# 3. 关注几个人
follow(uid, 1002)
follow(uid, 1003)

# 4. 发布动态（自动扇出到 1002、1003 的主页时间线）
sid = post_status_zset(uid, "今天把 Redis 集群搭起来了")

# 5. 另一个用户 1002 刷主页时间线
timeline = get_home_timeline(1002, page=1, page_size=20)

# 6. 1002 取消关注
unfollow(1002, uid)

# 7. 登出
logout(token)
```

### 7.1 一个最小可运行的演示

```python
import time
import redis

r = redis.Redis(decode_responses=True)
r.flushdb()                       # 演示环境先清空

def demo():
    # 建三个用户
    alice = register("alice", "pw1", "Alice")
    bob = register("bob", "pw2", "Bob")
    carol = register("carol", "pw3", "Carol")
    print("用户 ID:", alice, bob, carol)

    # bob 和 carol 关注 alice
    follow(bob, alice)
    follow(carol, alice)

    # alice 发动态
    sid = post_status_zset(alice, "hello from alice")
    print("动态 ID:", sid)

    # bob 的主页时间线应该能看到这条
    tl = get_home_timeline(bob)
    for item in tl:
        print("%s: %s" % (item["author"]["name"], item["message"]))
    # 输出：
    # 用户 ID: 1 2 3
    # 动态 ID: 1
    # Alice: hello from alice

demo()
```

## 8. 常见问题与注意事项

### 8.1 大 V 扇出问题（fan-out 问题）

扇出写的代价与**关注者数量**成正比。一个有 1000 万粉丝的大 V 发布一条动态，需要向 1000 万个时间线各写入一次，即使批量流水线也要几十秒甚至更久，严重阻塞 Redis。

常见的混合方案：

- **推拉结合（push/pull hybrid）**：普通用户（粉丝数少）用扇出写；大 V 的动态不扇出，而是写进自己的「发件箱」，粉丝刷时间线时**读时合并（fan-out on read）**「自己的时间线 + 所关注大 V 的发件箱」。
- 判定大 V 的阈值可以按粉丝数（如 > 10 万）或按「粉丝数 / 平均活跃粉丝数」动态调整。

```mermaid
flowchart TD
    A["用户发布动态"] --> B{"粉丝数超过大 V 阈值?"}
    B -->|否，普通用户| C["扇出写：ZADD 到每个粉丝的 home:"]
    C --> D["粉丝读时间线：只查 home:uid"]
    B -->|是，大 V| E["只写自己的发件箱<br/>ZADD outbox:vip"]
    E --> F["不扇出，写入量恒定"]
    D --> G["读取主页时间线"]
    F --> G
    G --> H["1. ZREVRANGE home:uid 0 19（已扇出的普通用户动态）"]
    H --> I["2. 从 following:uid 里挑出大 V 列表"]
    I --> J["3. pipeline: ZREVRANGE outbox:vip 0 19（每个大 V 一次）"]
    J --> K["4. 在应用层归并排序，取前 20 条"]
    K --> L["返回时间线"]
```

图解说明：

- 推拉结合的核心是**把写成本从「粉丝数」降到「常数」**：大 V 发动态只写自己的发件箱，粉丝数再大也只是一次 `ZADD`。
- 代价转移到了读路径：读时间线要多查几个大 V 的发件箱，并在应用层做归并排序，因此关注的大 V 数量必须有上限（比如只合并最近活跃的前 N 个）。
- 归并排序在应用层做，可以水平扩展到多进程；而扇出写只能压在一台 Redis 主节点上——这是「推」与「拉」在扩展性上的根本差别。

### 8.2 时间线上限与内存估算

如果每个用户的时间线保留 1000 条动态 ID，全站 1000 万用户，理论上最多 100 亿条 ID。哪怕每条 ID 只占几十字节，也是天文数字。

必须做的控制：

- 用 `LTRIM` / `ZREMRANGEBYRANK` 严格限制长度（比如 800 条）。
- 时间线只存 **ID**，内容从 `status:<sid>` 现查——这是「存索引不存内容」的原则。
- 对不活跃用户的时间线设较短的 TTL（`EXPIRE home:<uid> 604800`），让冷数据自然淘汰。
- 定期用 `redis-cli --bigkeys` 找出异常大的 key。

```text
内存估算（为什么必须限长 + 只存 ID）

  ❌ 反面设计：时间线直接存内容
     每条动态 200 字节 × 1000 条/人 × 1000 万人
     = 200 B × 10^10 = 约 2 TB      ← 不可接受

  ✅ 本篇设计：时间线只存 ID
     每条 ID 约 30~60 字节（含 zset 节点与 score 开销）
     × 800 条/人（ZREMRANGEBYRANK 限长）× 1000 万人
     ≈ 50 B × 8×10^9 = 约 400 GB   ← 仍很大，所以还要加下面三道闸

  三道闸：
     ① 限长：每条时间线最多 800 条（写入即裁剪）
     ② TTL：home:<uid> 设 7 天，不活跃用户自然淘汰
     ③ 冷热分离：活跃用户的时间线才保留，冷用户按需重建
```

图解说明：

- 「只存 ID」把内存从「内容 × 份数」降到「索引 × 份数」，一份内容只存一次，是社交场景最重要的省内存手段。
- 限长与 TTL 是必须同时存在的两道闸：限长控制单个用户的上限，TTL 控制不活跃用户的总量。
- 估算方法要落到实测：先用 `MEMORY USAGE home:<uid>` 量出单条时间线的真实体积，再乘以目标用户数，最后留 1.5 倍安全余量。

### 8.3 权限与隐私

本篇的模型里，所有动态都是公开的。真实系统必须考虑：

- **可见性**：私密账号、仅好友可见、屏蔽某用户。这些条件在扇出写时就要判断（推的时候过滤），或者在读时过滤（多一次查询）。
- **数据校验**：所有写操作都要先校验「操作者是否有权限」，不能只靠前端隐藏按钮。
- **令牌权限**：`login:<token>` 只存 uid 是最简做法，不要在令牌里塞权限信息（权限变更后无法及时生效）。

### 8.4 缓存与数据库的一致性

Redis 存的是**派生数据**（会话、时间线索引），权威数据通常在关系数据库里。常见做法：

- 写：先写数据库，再写/删 Redis（配合重试或消息队列保证最终一致）。
- 读：先读 Redis，未命中则回源数据库并回填。
- 给缓存设 TTL，允许短暂不一致，避免「缓存里是错的但永远不更新」。

### 8.5 单点与分片

- 单实例 Redis 是单线程的，所有命令串行执行，**一条慢命令会阻塞所有人**。社交网站的时间线读、关注关系查询都要避免 O(N) 操作。
- 数据量或 QPS 超过单实例能力时，用 **Redis Cluster** 做分片。此时要注意：
  - 多 key 命令（`MGET`、流水线中的跨 key 操作）要求 key 在同一 slot，需要用 hash tag：`{user1001}:home`、`{user1001}:profile`。
  - 跨用户的扇出（把动态写进 N 个不同用户的时间线）天然是跨 slot 的，需要在客户端拆分命令。
  - `SMEMBERS followers:<uid>` 这类大集合操作在集群上同样是危险的。

### 8.6 数据过期与清理

- `login:<token>` 必须带 TTL（`SETEX`/`SET ... EX`），否则令牌永不过期，是安全漏洞。
- 时间线、用户资料等可以设较长的 TTL（例如 30 天），让不活跃用户的数据自然淘汰。
- 删除动态时不要做全量扇出清理，采用「读时过滤」更划算。

### 8.7 其他易踩的坑

- **时间线顺序**：`LPUSH` 依赖写入顺序，跨实例或延迟写入会乱序；用 zset + 时间戳 score 更稳。
- **深分页**：`ZRANGE`/`LRANGE` 的成本与起始位置相关，翻到很后面会很慢，应改用「上一页最后一条的时间戳」做游标（`ZRANGEBYSCORE`）。
- **`SMEMBERS` 大集合**：粉丝多的用户会阻塞，改用 `SSCAN` 或限制返回数量。
- **用户名大小写**：注册时统一转小写，避免同名不同大小写。
- **hash 编码阈值**：字段少且短时 hash 用 listpack 编码很省内存，字段变多会自动转成哈希表——不要在一个 hash 里塞几万字段。
- **浮点 score**：时间戳用整数秒更精确，避免浮点比较误差。

## 9. 小结

1. 社交网站是 Redis 的经典练手场景：**string 存会话令牌、hash 存对象、list/zset 存时间线、set 存关注关系**，五种数据结构各司其职。
2. 会话的标准做法是「`login:<token>` → uid + TTL」，令牌必须密码学安全随机，密码必须散列存储，登出即删除令牌。
3. 用户资料用 hash 的理由是**字段级读写**：改一个字段不需要读出整个对象，也没有读—改—写的并发覆盖问题。
4. 时间线推荐用 **zset（score = 时间戳）** 而不是 list：顺序由时间决定，天然支持按时间游标分页。
5. 发布动态采用**扇出写**：把动态 ID 推到每个关注者的时间线并 `LTRIM` 定长；大 V 场景必须改成推拉结合。
6. 关注关系用**两个 set**（`followers` / `following`）双向维护，`SADD`/`SREM` 幂等，集合运算可直接回答「共同关注」「互相关注」「单相思」。
7. 读取时间线时用**流水线批量取回**动态内容与作者信息，把「每条动态 N 次往返」压缩成 2~3 次往返。
8. 删除动态优先采用**读时过滤**而非写时全量清理，避免反向扇出的性能陷阱。
9. 本篇是教学用的最小设计，真实系统还需要处理：权限与隐私、缓存一致性、分片、大 V 扇出、反垃圾、冷热分离与淘汰策略。

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
