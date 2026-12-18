---
title: Nginx负载均衡、宕机处理
notebook: 专业技能
section: Nginx
source: OneNote 本地全文索引导出
---

# Nginx负载均衡、宕机处理

> **一句话**：`upstream` + `proxy_pass` 做分发，`weight`/`max_fails`/`fail_timeout`/`down`/`backup` 是运维开关，开源版的宕机感知是**被动**的（由真实请求的失败触发），因此必然存在发现延迟；超时值必须按业务真实响应时间设置，不能盲目设成 1 秒。

## 一、背景与基本概念

单台 Web 应用服务器的处理能力（CPU、内存、连接数）总是有限的。当业务量增长到单机无法承受时，通常有两条路：一是垂直扩展（升级硬件），成本高且有上限；二是水平扩展（加机器），把请求分摊到多台后端服务器上。后者就是**负载均衡（Load Balancing）**。

在常见架构中，Nginx 位于客户端与后端应用之间，扮演两个角色：

1. **反向代理（Reverse Proxy）**：客户端只看到 Nginx 这个统一入口，真实的后端地址被隐藏。
2. **负载均衡器（Load Balancer）**：把到达的请求按一定策略分发给一组后端节点（`upstream`），并在部分节点不可用时自动绕开。

"宕机处理"则是负载均衡的另一半职责：后端节点可能因为进程崩溃、机器断电、网络抖动、GC 卡顿、慢查询等原因变得不可用，Nginx 需要在**有限时间内感知**到故障并**把流量切走**，同时避免把故障节点上的请求无限期挂起。

```text
典型拓扑与请求路径

   客户端（浏览器 / App / 爬虫）
        │        │        │
        ▼        ▼        ▼
   ┌──────────────────────────────┐
   │        Nginx 接入层           │  ← 唯一对外暴露的地址
   │  反向代理（隐藏后端）           │
   │  负载均衡（按策略分发）         │
   │  SSL 终结 / 静态资源 / 缓存    │
   └───────┬──────────┬──────────┬─┘
           │          │          │      upstream myupstream
     ┌─────▼───┐ ┌────▼────┐ ┌───▼─────┐
     │ .150    │ │ .151    │ │ .152    │
     │ weight=1│ │ weight=2│ │ down    │  ← 手工摘除，不参与分发
     │ :8080   │ │ :8080   │ │ :8080   │
     └─────────┘ └─────────┘ └─────────┘
           ▲
           └── backup 节点（可选）：仅当上面全部不可用时才启用

  请求路径：客户端 → Nginx（选节点）→ 后端处理 → Nginx → 客户端
  客户端全程只看到 Nginx 的地址，后端拓扑被隐藏
```

图解说明：

- Nginx 在这里的两个身份是叠加的：**反向代理**（对外统一入口、隐藏后端）与**负载均衡器**（按策略分发 + 绕开故障节点）。
- `upstream` 是一组后端节点的集合，`proxy_pass http://myupstream;` 里的名字必须与 `upstream` 块名一致。
- `down` 是静态摘除（维护用），`backup` 是兜底节点，两者语义完全不同，不能互换。
- 客户端只看得到 Nginx 的地址，所以后端扩缩容、换 IP 都不需要客户端配合。

> 注意：`upstream` 块必须写在 `http` 上下文里，`server` 块之外。原笔记的配置片段把 `upstream` 写在了 `server` 内部，这是不合法的写法，实际部署时请把 `upstream myupstream { ... }` 移到 `server` 块外。下面示例保留原文内容以便对照。

## 二、原始配置与逐行注释

```nginx
server {
    listen       80;
    server_name  bbs.liaoxiang.com;
    #charset koi8-r;
    #access_log  logs/host.access.log  main;

    # 注意：实际配置中 upstream 应放在 http {} 下、server {} 外
    upstream myupstream {
        # weight 值越大,负载权重越大,请求次数越多
        # max_fails 允许请求失败的次数，超过失败次数后，转发到下一个服务器，
        #            当有 max_fails 个请求失败，就表示后端的服务器不可用，
        #            默认为 1，将其设置为 0 可以关闭检查
        # fail_timeout 指定时间内无响应则失败, 在以后的 fail_timeout 时间内
        #               nginx 不会再把请求发往已检查出标记为不可用的服务器
        # down 表示当前 server 不参与负载
        # backup 其他非 backup server 都忙的时候，backup server 作为备用服务器，
        #        将请求转发到 backup 服务器
        server 192.168.10.150:8080 weight=1 max_fails=2 fail_timeout=30s;
        server 192.168.10.151:8080 weight=2 max_fails=2 fail_timeout=30s;
        server 192.168.10.152:8080 down;
        #server 192.168.10.153:8080 myupstream;   # 原文遗留的注释行，语法无效（可删除）
    }

    location / {
        proxy_pass  http://myupstream;
        index  index.html index.htm;

        # 这里配置宕机检测，都设置为 1 秒，这是有了负载均衡过后配置的，
        # 如果访问时挂了一个服务器，1 秒不响应就自动切换到另外应用服务器进行访问
        proxy_connect_timeout 1;
        proxy_send_timeout    1;
        proxy_read_timeout    1;
    }
}
```

一个结构上正确的写法是把 `upstream` 提到 `http` 块层级：

```nginx
http {
    upstream myupstream {
        server 192.168.10.150:8080 weight=1 max_fails=2 fail_timeout=30s;
        server 192.168.10.151:8080 weight=2 max_fails=2 fail_timeout=30s;
        server 192.168.10.152:8080 down;
    }

    server {
        listen       80;
        server_name  bbs.liaoxiang.com;

        location / {
            proxy_pass http://myupstream;
        }
    }
}
```

改完配置后必须先做语法检查再重载，避免把线上配置改坏：

```bash
# 检查语法
/usr/local/nginx/sbin/nginx -t
# 语法 OK 后平滑重载（不中断已有连接）
/usr/local/nginx/sbin/nginx -s reload
```

## 三、upstream 核心参数详解

`upstream` 块中的每一行 `server` 定义一个后端节点，常用参数如下（默认值以具体版本为准，下述为长期通用的默认值）：

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `weight=N` | 1 | 权重，值越大分到的请求越多 |
| `max_fails=N` | 1 | 在 `fail_timeout` 时间窗口内，连续失败达到 N 次即判定该节点不可用；设为 0 表示关闭被动健康检查 |
| `fail_timeout=T` | 10s | 失败统计的时间窗口，同时也是节点被标记为不可用后，Nginx 停止向其分发请求的时长 |
| `backup` | 无 | 备份节点，只有当所有非 backup 节点都不可用或都繁忙时才会被选中 |
| `down` | 无 | 手工摘除节点，不参与负载均衡，常用于维护下线 |
| `max_conns=N` | 无 | 限制该节点的最大并发连接数，配合 `queue` 指令使用（商业版特性更完整，开源版能力以具体版本为准） |
| `slow_start=T` | 无 | 节点恢复后权重从 0 缓慢爬升到设定值（商业版特性，以具体版本为准） |
| `resolve` | 无 | 配合 `resolver`，让 upstream 内的域名可被定期重新解析（以具体版本为准） |

### 权重（weight）的实际效果

`weight=1` 与 `weight=2` 的两个节点，在轮询算法下大致按 1:2 分摊请求。权重适合用来匹配机器性能差异：8 核机器配 `weight=2`，4 核机器配 `weight=1`，可以避免弱机器被打满。

需要注意的是，权重只是**概率上的分配**，不是严格的配额；短时间窗口内实际请求数会围绕比例波动。

### 被动健康检查：max_fails + fail_timeout

这是开源版 Nginx 内置的故障感知机制，逻辑可以概括为：

1. Nginx 把某个请求转发给节点 A。
2. 请求失败了（失败判定依据由 `proxy_next_upstream` 决定，默认是 `error timeout`，即连接错误、超时）。
3. 在 `fail_timeout` 这个时间窗口内累计失败次数。
4. 累计失败次数达到 `max_fails`，节点 A 被标记为**不可用**，在接下来的 `fail_timeout` 时间内，Nginx 不会再把新请求分给它。
5. `fail_timeout` 到期后，Nginx 会重新尝试把请求发给节点 A：成功则恢复，失败则再次进入不可用状态。

节点在被动健康检查下的状态流转：

```mermaid
stateDiagram-v2
    [*] --> 可用: 配置加载，节点参与分发
    可用 --> 计数中: 一次请求失败<br/>（error / timeout 等）
    计数中 --> 可用: fail_timeout 窗口到期<br/>失败次数清零
    计数中 --> 不可用: 窗口内累计失败<br/>达到 max_fails
    可用 --> 不可用: 配置里加了 down<br/>（reload 生效，永久摘除）
    不可用 --> 试探: fail_timeout 到期<br/>重新尝试分发
    试探 --> 可用: 请求成功，恢复
    试探 --> 不可用: 再次失败，重新计时
    不可用 --> 可用: 配置里去掉 down<br/>reload 生效
    不可用 --> 可用: 手工把 max_fails 归零<br/>（=关闭被动检查）
    note right of 不可用
        摘除期间 Nginx 不向该节点
        分发任何新请求
    end note
```

图解说明：

- 状态机里最关键的两个时间是**统计窗口**（`fail_timeout`，失败次数在其中累计）与**摘除时长**（同样由 `fail_timeout` 决定）。
- 从「可用」到「不可用」必须先失败 `max_fails` 次，这段时间里故障节点**仍在被真实请求打到**，这就是故障发现延迟的来源。
- 恢复是自动的：`fail_timeout` 到期后 Nginx 会试探性分发一次，成功即恢复、失败则重新计时。
- `down` 是配置层面的永久摘除（必须 reload 才生效），而 `max_fails=0` 是关闭被动检查、节点照常分发，两者是完全不同的操作。

由此可以看出两个关键结论：

- **故障发现是有延迟的**：要连续失败 `max_fails` 次才会摘除节点。在 `max_fails=2 fail_timeout=30s` 的配置下，至少有 2 个请求会被打到已经挂掉的节点上，并各自消耗一次超时时间。
- **恢复是自动的**：不需要人工介入，节点重启后经过一个 `fail_timeout` 周期就能重新接流量。

把 `max_fails` 设为 0 会**完全关闭**被动检查，这意味着即使后端彻底宕机，Nginx 也会一直往它发请求并等待超时——除非你另有主动健康检查机制。

### down 与 backup

- `down` 是静态摘除。常见用法是维护时临时加上 `down`，重载配置后再把节点上的流量清零；恢复时去掉 `down` 再重载。
- `backup` 是兜底节点。注意它的语义是"所有非 backup 节点都不可用时才启用"，通常配合 `ip_hash` 才有比较确定的行为；在纯轮询下它的表现容易让人误解，生产上使用前务必实测。

## 四、负载均衡算法

```text
四种策略的分发方式对比（假设 3 个节点，weight 分别为 1/2/1）

  1) 轮询 / 加权轮询（默认，平滑加权）
     请求序列:  .150  .151  .151  .152  .150  .151  .151  .152  ...
     特点:     按权重展开成序列，权重高的分散出现在时间轴上（不是连续打满）
     适用:     后端无状态、处理能力相近或按权重匹配机器性能

  2) least_conn（最少连接）
     当前连接:  .150=5   .151=2   .152=7
     新请求 →   .151      （活跃连接最少）
     特点:     动态按负载分，不看权重只看当前堆积
     适用:     长短请求混合、处理时长差异大的场景

  3) ip_hash（会话保持）
     客户端 IP ──hash──> 固定落到某个节点
     客户端 A (1.2.3.4)  ──> 永远是 .151
     客户端 B (5.6.7.8)  ──> 永远是 .150
     特点:     同一 IP 固定同一节点；节点数变化时映射大面积重排
     风险:     大出口 IP（公司 NAT、移动网络）会把海量用户集中到一台

  4) hash ... consistent（一致性哈希）
     哈希环:   节点分布在环上，请求按 key 顺时针找最近节点
     扩容/缩容: 只有相邻区间的请求被重新映射，其余不受影响
     适用:     缓存分片（key 用 $request_uri / $cookie_xxx）
```

图解说明：

- 四种策略的分歧点只有两个：**按什么选节点**（顺序 / 当前连接数 / 客户端 IP / 任意变量哈希）与**是否需要会话保持**。
- 加权轮询是「平滑」的：权重高的节点会分散出现在序列里，而不是先连续打满再轮到下一个。
- `ip_hash` 能做会话保持但会造成倾斜，更好的做法是把会话外置（Redis/DB）做成无状态服务，再配普通轮询或 `least_conn`。
- 一致性哈希的核心价值是**扩缩容时只影响少量请求**，这正是缓存分片最需要的性质。
- 组合限制：`ip_hash` / `hash` 不能与 `backup` 同用，`least_conn` 与 `ip_hash` 也不可混用（以具体版本为准）。

### 1. 轮询（round-robin，默认）

不带任何指令时的默认策略。请求按顺序依次分给各节点，权重生效时按权重展开成一段序列。实现简单、分配均匀，适合后端无状态且处理能力相近的场景。

### 2. 加权轮询（weighted round-robin）

即上面 `weight` 的效果，Nginx 采用平滑加权轮询（smooth weighted round-robin），避免把高权重节点连续打满，让请求在时间轴上分布得更均匀。

### 3. 最少连接（least_conn）

```nginx
upstream myupstream {
    least_conn;
    server 192.168.10.150:8080;
    server 192.168.10.151:8080;
}
```

把请求分给当前活跃连接数最少的节点。适合请求处理时长差异很大（长短请求混合）的场景，能避免慢请求把某个节点长期占住。带权重时，权重会参与计算（以具体版本为准）。

### 4. IP 哈希（ip_hash）

```nginx
upstream myupstream {
    ip_hash;
    server 192.168.10.150:8080;
    server 192.168.10.151:8080;
}
```

按客户端 IP 的哈希值固定映射到某个节点，可以实现简单的**会话保持（Session Sticky）**。它的明显缺点是：同一个出口 IP 下的所有用户（公司 NAT、移动网络出口）会被集中打到同一台机器，容易造成倾斜；另外节点数量变化时映射关系会大面积重排。

### 5. 一致性哈希（hash）

```nginx
upstream myupstream {
    hash $cookie_sessionid consistent;
    server 192.168.10.150:8080;
    server 192.168.10.151:8080;
}
```

用任意变量（如 `$cookie_xxx`、`$request_uri`）做哈希，加上 `consistent` 后使用一致性哈希算法，节点扩缩容时只有少量请求被重新映射。适合缓存分片场景。

> `ip_hash` 与 `hash` 不能与 `backup` 同时使用（以具体版本为准）；`least_conn` 与 `ip_hash` 也不可混用。

## 五、宕机处理机制

### 1. 三个 proxy 超时

```nginx
proxy_connect_timeout 1;   # 与后端建立连接的超时，默认 60s
proxy_send_timeout    1;   # 向后端发送请求的超时（两次写操作之间的间隔），默认 60s
proxy_read_timeout    1;   # 从后端读取响应的超时（两次读操作之间的间隔），默认 60s
```

单位默认是秒，可以写 `500ms` 这类带单位的值（以具体版本为准）。

原笔记把三者都设为 1 秒，意图是"1 秒不响应就切换到另一台"。这在**演示环境**里能快速看到切换效果，但生产环境要非常谨慎：

- `proxy_connect_timeout 1` 相对安全：只是建连超时，后端在同机房内通常几毫秒就能建连，1 秒足够。
- `proxy_read_timeout 1` 风险很大：它表示**两次读操作之间**的间隔上限，而不是整个响应的总时长上限。只要后端在 1 秒内完全没有数据返回（Nginx 也没收到任何字节），就判定超时。也就是说，一个需要 3 秒才能算出结果、但中间不吐任何数据的接口，会被 1 秒的 `read_timeout` 直接掐断。慢查询、大数据量报表导出、复杂聚合都容易踩这个坑。
- 超时设置过小会把"慢"误判为"死"，引发大量无谓重试，反而放大后端压力（重试风暴）。

更稳妥的做法是：连接超时短、读超时按业务 P99 响应时间留足余量。

### 2. 失败重试：proxy_next_upstream

被动健康检查的"失败"如何定义，由 `proxy_next_upstream` 决定：

```nginx
location / {
    proxy_pass http://myupstream;

    # 默认值就是 error timeout
    proxy_next_upstream error timeout;
    # 限制最多尝试几个后端节点（含第一次），避免无限重试
    proxy_next_upstream_tries 2;
    # 限制重试总耗时
    proxy_next_upstream_timeout 5s;
}
```

常见可选值（以具体版本为准）：

- `error`：与后端建立连接失败、发送请求失败、读取响应头失败等错误。
- `timeout`：发生超时。
- `invalid_header`：后端返回了无效响应头。
- `http_500` / `http_502` / `http_503` / `http_504`：后端返回指定状态码时也换节点重试。
- `non_idempotent`：允许对 POST、LOCK、PATCH 这类**非幂等**请求也重试。默认情况下 Nginx 不会重试非幂等请求，这是为了防止重复下单、重复扣款。
- `off`：禁用重试，失败就直接把错误返回客户端。

重试一定要想清楚**幂等性**问题：GET、HEAD、PUT、DELETE 一般可安全重试；POST 提交订单、支付回调如果被重试，可能造成数据重复。生产建议保持默认的幂等约束，只对确实无副作用的接口显式放开。

一次故障转移的完整时序：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant N as Nginx
    participant A as .150（故障节点）
    participant B as .151（正常节点）
    C->>N: GET /api/order
    N->>A: 选中 .150，转发请求
    Note over N,A: proxy_connect_timeout / proxy_read_timeout 计时中
    A--xN: 无响应 / 连接被拒
    N->>N: 判定失败（proxy_next_upstream: error timeout）
    N->>N: .150 失败次数 +1（fail_timeout 窗口内）
    alt 失败次数 < max_fails
        N->>A: 下一次请求仍可能分给 .150
    else 达到 max_fails
        N->>N: 标记 .150 不可用，暂停分发 fail_timeout 时长
    end
    N->>B: 换节点重试（受 proxy_next_upstream_tries 限制）
    B-->>N: 200 OK
    N-->>C: 200 OK（客户端无感）
    Note over N,B: 重试必须考虑幂等性<br/>POST/支付回调默认不重试（non_idempotent 未开）
    Note over N,A: fail_timeout 到期后试探一次<br/>成功则恢复，失败则重新计时
```

图解说明：

- 客户端视角是「一切正常」，故障转移完全发生在 Nginx 与上游之间。
- 代价有两处：故障节点上的**失败请求会消耗一次超时**（所以故障发现是有延迟的），以及重试会让到达后端的请求量放大。
- 重试是否发生由 `proxy_next_upstream` 决定，重试次数由 `proxy_next_upstream_tries` 收敛，总耗时由 `proxy_next_upstream_timeout` 兜底。
- 非幂等请求（POST、LOCK、PATCH）默认不重试，这是防止重复下单/重复扣款的安全默认值，别轻易放开。

### 3. 主动健康检查

被动检查的弱点是"必须先有请求打上去才知道坏了"。要主动探测，需要：

- Nginx 商业版（NGINX Plus）的 `health_check` 指令；
- 或者第三方开源模块（如常用的 upstream check 模块），需要自行编译进 Nginx。

典型形态是每隔几秒对后端的健康检查地址（如 `/health`、`/ping`）发一次请求，连续失败 N 次判定为 down，连续成功 M 次才恢复：

```nginx
# 第三方模块的常见写法，不同模块语法不同，请以所选模块文档为准
upstream myupstream {
    server 192.168.10.150:8080;
    server 192.168.10.151:8080;
    check interval=3000 rise=2 fall=3 timeout=1000 type=http;
    check_http_send "GET /health HTTP/1.0\r\n\r\n";
    check_http_expect_alive http_2xx http_3xx;
}
```

健康检查接口应当足够轻量（不查数据库、不做复杂业务），并且能真实反映节点是否具备服务能力（必要时检查连接池、关键依赖是否可用）。

### 4. 排查与验证

```bash
# 查看错误日志，定位具体是哪个上游节点出问题
tail -f /usr/local/nginx/logs/error.log

# 在 access_log 中记录 upstream 信息
# log_format 里加入 $upstream_addr、$upstream_status、$upstream_response_time
```

```nginx
log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                '$status $body_bytes_sent "$http_referer" '
                '"$http_user_agent" upstream=$upstream_addr '
                'ustatus=$upstream_status utime=$upstream_response_time '
                'rt=$request_time';

access_log logs/host.access.log main;
```

字段含义：

- `$upstream_addr`：本次请求实际打到了哪个（哪些）上游地址，重试过会出现多个，用 `, ` 分隔。
- `$upstream_status`：上游返回的状态码，多个上游时同样用逗号分隔，可以据此判断是否发生了重试。
- `$upstream_response_time`：上游响应耗时。
- `$request_time`：Nginx 从收到请求到发完响应的总耗时。

有了这些字段，"用户说 504"就能迅速定位到是哪个节点、哪种超时。

### 5. 优雅下线

直接停掉后端进程会让正在处理的请求全部失败，推荐流程：

1. 在 `upstream` 里给该节点加 `down`，`nginx -s reload`，让新请求不再进来。
2. 观察 access log 中该节点流量归零，等待存量请求处理完。
3. 停止后端服务，做维护。
4. 维护完成后去掉 `down`，`nginx -s reload`，节点重新接流量。

```mermaid
flowchart TD
    A[要下线一个后端节点] --> B{直接停进程?}
    B -->|是| B1[存量请求全部失败<br/>用户看到 502/504]
    B -->|否| C[在 upstream 给该节点加 down]
    C --> D[nginx -t 检查语法]
    D --> E[nginx -s reload]
    E --> F[观察 access log 中该节点流量归零]
    F --> G{存量请求处理完了吗?}
    G -->|否| F
    G -->|是| H[停止后端服务，做维护]
    H --> I[维护完成，去掉 down]
    I --> J[nginx -t → nginx -s reload]
    J --> K[节点重新接流量]
    K --> L{观察是否正常?}
    L -->|异常| C
    L -->|正常| M[完成]
    B1 --> C
```

图解说明：

- 优雅下线的核心是「**先摘流量、等排空、再停进程**」，顺序反了就会丢请求。
- `down` 需要 `reload` 才生效，且每次改完都要先 `nginx -t`，避免把线上配置改坏。
- 「等排空」这一步靠观察 access log 里的 `$upstream_addr`——流量归零才算真正安全。
- 维护后恢复同样是「改配置 → `-t` → `reload`」，恢复后要观察一段时间确认节点健康。

## 六、常见问题与注意事项

```mermaid
flowchart TD
    A[线上出现 502 / 504 或响应变慢] --> B{看 access log<br/>$upstream_addr / $upstream_status}
    B -->|多个地址，用逗号分隔| C[发生了重试<br/>说明第一次失败了]
    B -->|单个地址| D{状态码?}
    C --> D
    D -->|502 Bad Gateway| E[连接失败 / 上游直接断连 / 返回非法响应]
    D -->|504 Gateway Time-out| F[proxy_connect_timeout 或<br/>proxy_read_timeout 触发]
    E --> G[查 error.log 的 connect failed<br/>确认是进程没起、端口不对还是被拒]
    F --> H{对比 $upstream_response_time<br/>与 $request_time}
    H -->|upstream 时间长| I[后端真的慢<br/>调大 read_timeout 或优化业务]
    H -->|两者接近且都短| J[超时被设得过小<br/>把慢接口误判为宕机]
    A --> K{是否整集群都慢?}
    K -->|是| L[重试风暴风险<br/>限制 proxy_next_upstream_tries<br/>必要时关掉重试]
```

图解说明：

- 排查的起点永远是日志里的 `$upstream_addr`：多个地址说明发生过重试，这是定位的第一条线索。
- `502` 偏「连接/协议层问题」，`504` 偏「超时」，两者方向不同，先分清再查 error.log。
- 用 `$upstream_response_time` 与 `$request_time` 对比能区分「后端真慢」和「超时设太小误杀」。
- 整集群变慢时重试会把流量放大 N 倍，此时限制重试次数比调超时更急迫。

1. **`upstream` 写在了 `server` 里**：`nginx -t` 会直接报错。必须放在 `http` 块层级。
2. **超时设置过小导致误杀**：如前所述，`proxy_read_timeout 1` 会把慢接口当成宕机。排查思路是看 `$upstream_response_time` 与 `$request_time` 的差距。
3. **重试放大流量**：后端整体变慢时，如果每个失败请求都会换节点重试，实际到达后端的请求量可能变成 N 倍，把本来只是变慢的集群彻底打垮。建议配合 `proxy_next_upstream_tries` 限制次数，或在非幂等接口上关闭重试。
4. **`backup` 语义误解**：`backup` 只在所有非 backup 节点都被判定不可用时生效，不是"空闲时溢出"。如果想要"繁忙时溢出"，需要用商业版的 `max_conns` + `queue`，或改用 `least_conn`。
5. **`ip_hash` 导致负载倾斜**：大出口 IP 会把海量用户集中到一台机器。更好的方案是把会话外置（Redis、数据库）做成无状态服务，再配合普通轮询或 `least_conn`。
6. **`down` 与 `max_fails=0` 的区别**：`down` 是永久摘除（直到配置变更）；`max_fails=0` 只是关闭被动健康检查，节点仍然正常参与分发。
7. **upstream 里用域名**：`server backend.example.com;` 在启动时解析一次，解析失败会导致 Nginx 启动失败，且后端 IP 变化后不会自动更新。需要配合 `resolver` 与 `resolve` 参数（以具体版本为准）。
8. **权重调整不会影响已有长连接**：调整 `weight` 后，长连接上的请求不会重新分配。
9. **健康检查接口打爆数据库**：如果 `/health` 里做了真实查询，高频探测会变成压测。要保持轻量。
10. **502 与 504 的区分**：502 Bad Gateway 通常是上游连接失败、上游直接断连或返回了非法响应；504 Gateway Time-out 通常是 `proxy_connect_timeout` / `proxy_read_timeout` 触发。两者都应结合 error.log 的具体报错判断。

## 七、小结

- Nginx 通过 `upstream` + `proxy_pass` 实现负载均衡，默认使用加权轮询，可按需切换为 `least_conn`、`ip_hash`、`hash ... consistent`。
- 节点级参数 `weight` / `max_fails` / `fail_timeout` / `down` / `backup` 是日常调优与运维的核心开关。
- 开源版的宕机感知是**被动**的：由真实请求的失败触发，受 `max_fails` 与 `fail_timeout` 约束，因此必然存在故障发现延迟与恢复探测延迟；需要更快的摘除速度时，应引入主动健康检查。
- 三个 `proxy_*_timeout` 决定了"多久算挂"，超时值必须结合业务真实响应时间设置，不能盲目设成 1 秒。
- `proxy_next_upstream` 决定什么算失败、是否重试；重试必须考虑幂等性，并用 `proxy_next_upstream_tries` / `proxy_next_upstream_timeout` 收敛风险。
- 可观测性是前提：在 `log_format` 中加入 `$upstream_addr`、`$upstream_status`、`$upstream_response_time`，绝大多数负载均衡问题都能在日志里直接定位。

## 相关笔记

- [nginx-https](nginx-https.md)
- [nginx-linux安装配置](nginx-linux-install-config.md)
- [nginx-为什么选择 nginx](nginx-why-choose-nginx.md)
- [nginx-介绍](nginx-introduction.md)
- [nginx-配置](nginx-configuration.md)
