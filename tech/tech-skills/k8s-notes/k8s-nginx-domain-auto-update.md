---
title: k8s部署nginx自动更新域名及解除后端依赖
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# k8s部署nginx自动更新域名及解除后端依赖

> **一句话**：字面量 `proxy_pass` 的主机名在 nginx **启动时**解析并永久缓存，与 K8s Service 动态变化的特性冲突；改用 `resolver` + **变量**把解析推迟到请求时并按 `valid=` 周期刷新，就同时解开了"启动依赖后端"和"IP 不更新"两个问题——代价是域名必须写 FQDN、路径必须自己 `rewrite`。

k8s部署nginx自动更新域名及解除后端依赖

**总结：service 要先于 nginx 创建**

## 零、先看图：解析时机决定一切

### 0.1 字面量 vs 变量：解析发生在什么时候

```text
【字面量写法】 proxy_pass http://api-server-svc:8080/;

    nginx 启动
       │
       ├── 读配置 → 遇到字面量主机名
       ├── 调用系统解析器 getaddrinfo("api-server-svc")
       │        └── 走 /etc/resolv.conf 的 search 补全 → api-server-svc.txwl-ops.svc.cluster.local
       │
       ├── 解析成功 → IP 被永久缓存进 upstream      ✓ 启动成功
       └── 解析失败 → 启动直接报错退出              ✗ 依赖后端 Service 先存在

    运行期
       └── 后端 Pod 重建 → Endpoint IP 变了
              └── nginx 仍用启动时缓存的旧 IP → 502 / 连接失败  ✗ 不会自动恢复

【变量写法】 set $apiserver api-server-svc.txwl-ops.svc.cluster.local;
            resolver 10.96.0.10 valid=5s ipv6=off;
            proxy_pass http://$apiserver:8080;

    nginx 启动
       │
       ├── 读配置 → 主机名在变量里，**不解析**
       └── 启动成功 ✓（后端 Service 不存在也能起来）

    每次请求
       │
       ├── 变量触发解析 → 用 resolver 指定的 DNS（集群 CoreDNS）
       │        └── **不走** /etc/resolv.conf 的 search / ndots → 必须写 FQDN
       ├── 结果按 valid=5s 缓存
       └── 缓存过期后重新解析 → 跟上新 Endpoint IP  ✓ 约 5 秒内自动恢复
```

图解说明：

- 两条路径的唯一区别是**解析发生在启动时还是请求时**；这一字之差同时决定了"能不能脱离后端启动"和"IP 变了会不会自动跟上"。
- 字面量写法走**系统解析器**，因此享受 `/etc/resolv.conf` 里 `search` 与 `ndots` 的自动补全——这解释了为什么短名 `api-server-svc` 在字面量写法下能用。
- 变量写法走 nginx **内置异步解析器**，它只认 `resolver` 指定的 DNS，**不应用 search 域补全**，所以必须写 FQDN，否则报 `no resolver defined to resolve`。
- `valid=5s` 意味着后端 IP 变化后有**最长约 5 秒**的不可用窗口——这是"最终一致"而不是"瞬时切换"。

### 0.2 一次请求的完整链路

```mermaid
sequenceDiagram
    participant U as 客户端
    participant N as nginx Pod
    participant D as CoreDNS
    participant S as api-server-svc
    participant P as 后端 Pod
    U->>N: GET /api/a/b/c
    Note over N: location /api 命中
    Note over N: rewrite ^/api/(.*)$ /$1 break → /a/b/c
    Note over N: proxy_pass http://$apiserver:8080
    N->>D: 解析 api-server-svc.txwl-ops.svc.cluster.local
    D-->>N: A 记录（ClusterIP 或 Endpoint IP）
    Note over N: 结果缓存 valid=5s
    N->>S: 转发 /a/b/c
    S->>P: Service 负载均衡到某个后端 Pod
    P-->>S: 响应
    S-->>N: 响应
    N-->>U: 200 OK
    Note over P: 后端 Pod 重建，IP 变化
    Note over N: 缓存过期（≤5s）后重新解析
    U->>N: 再次 GET /api/a/b/c
    N->>D: 重新解析
    D-->>N: 新 IP
    N->>P: 转发到新 Pod ✓ 自动恢复
```

图解说明：

- 请求进入 nginx 后先 `rewrite` 剥掉 `/api` 前缀（变量写法下必须自己做），再触发 DNS 解析，然后经 Service 负载均衡到某个后端 Pod。
- 解析结果按 `valid=` 缓存，所以**同一时刻不是每次请求都查 DNS**；这既降低 CoreDNS 压力，也带来短暂的滞后窗口。
- 下半段展示自愈过程：后端 Pod 重建 → IP 变化 → 缓存过期 → 重新解析 → 自动恢复，**全程无需重启 nginx**。
- 注意 `resolver` 最好写 **CoreDNS 的 ClusterIP**（如 `10.96.0.10`）而不是域名：写域名会重新引入"CoreDNS Service 必须先存在"的启动期依赖。

### 0.3 两种写法的取舍对照

| 维度 | 字面量 `proxy_pass http://svc:8080/` | 变量 + `resolver` + `rewrite` |
| --- | --- | --- |
| 解析时机 | 启动时解析一次，永久缓存 | 请求时解析，按 `valid=` 刷新 |
| 启动是否依赖后端 Service | **是**（Service 必须先创建） | 否 |
| 后端 IP 变化后 | 不更新，一直打旧 IP | 缓存过期后自动跟上 |
| 能否用短域名 | 能（走 search 域补全） | **不能**，必须写 FQDN |
| 路径前缀处理 | nginx 自动做 location 前缀替换 | **不自动**，必须自己 `rewrite` |
| 额外配置 | 无 | `resolver` + `set` + `rewrite` |
| DNS 压力 | 无（启动后不再查） | 按 `valid=` 周期性查询 |
| 故障恢复窗口 | 不会恢复 | 最长约 `valid` 时间 |
| 适用场景 | 后端固定、启动顺序可控 | K8s 动态 Endpoint（推荐） |

图解说明（读表要点）：

- 字面量写法并非"错"，它只是**把域名解析固化在启动那一刻**，与 K8s 动态 Endpoint 天然冲突。
- 变量写法换来两项能力（脱离后端启动 + 自动跟上 IP），代价是三项额外配置（`resolver`、`set`、`rewrite`）与一个必须记住的约束（写 FQDN）。
- "路径前缀处理"这一行是变量写法最常被漏掉的部分：漏了 `rewrite` 就直接 404。
- `valid=` 的取值是权衡：太小增加 CoreDNS 压力与延迟，太大故障恢复慢；服务规模大时建议适当调大并配合多副本。

### 0.4 域名写法能否被 resolver 解析

| 写法 | 含义 | 字面量（系统解析器） | 变量 + resolver |
| --- | --- | --- | --- |
| `api-server-svc` | 当前命名空间的 Service | ✅（search 域补全） | ❌（不补全） |
| `api-server-svc.txwl-ops` | 指定命名空间 | ✅（search 域补全） | ❌（不补全） |
| `api-server-svc.txwl-ops.svc.cluster.local` | 完全限定域名 FQDN | ✅ | ✅ |

图解说明：

- K8s 的完整格式是 `<service>.<namespace>.svc.<cluster-domain>`，`cluster.local` 是默认集群域（可通过 CoreDNS 配置修改）。
- 短名能用的唯一原因是容器 `/etc/resolv.conf` 里的 `search` 行与 `ndots:5`——这是**系统解析器**的行为。
- nginx 内置解析器不走 `getaddrinfo`，因此 `search` 与 `ndots` 全部失效，写短名会得到 `no resolver defined to resolve api-server-svc` 或解析超时。
- 结论一句话：**用了 `resolver` 就必须写 FQDN**；写在 `set` 变量里的是域名，不带 `http://` 与端口。

## 一、背景与问题

在 K8s 中使用 nginx 作为后端接口的反向代理，大概配置如下：

```nginx
location /api {
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_set_header   Host              $http_host;
    proxy_set_header   X-Real-IP         $remote_addr;
    proxy_pass http://api-server-svc:8080/;
}
```

其中 `api-server-svc` 是后端服务的 Service。

这个配置会有**两个问题**：

1. **要求 `api-server-svc` 这个 Service 要先创建**，否则 nginx 启动时会因为无法解析 `api-server-svc` 而启动失败；
2. **nginx 服役期间，如果后端服务重启了，Pod IP 改变了，代理会失败**，因为 nginx 缓存了旧 IP。

### 1.1 为什么会出现这两个问题

关键在于 nginx 对 `proxy_pass` 中**主机名的解析时机**：

| 写法 | 解析时机 | 结果 |
| --- | --- | --- |
| `proxy_pass http://api-server-svc:8080/;`（字面量主机名） | **配置加载时**（启动阶段）用系统解析器解析一次，结果被永久缓存 | 启动时解析不到 → 启动失败；后端 IP 变化 → 一直打旧 IP |
| `proxy_pass http://$apiserver:8080;`（变量） | **请求时**通过 `resolver` 指定的 DNS 服务器异步解析 | 启动不依赖后端；DNS 缓存过期后重新解析，自动跟上 IP 变化 |

也就是说，字面量写法把"域名解析"这件事**固化在了启动那一刻**，而 K8s 的 Service 后端（Endpoint）是动态变化的，两者天然冲突。

补充说明 `proxy_pass` 末尾那个斜杠：`http://api-server-svc:8080/` 带了 URI 部分 `/`，nginx 会把 `location` 匹配到的前缀 `/api` **替换**成 `/`。所以 `/api/a/b/c` 会被转发成 `/a/b/c`。这正是原配置想要的效果，但它同时也是"必须先有 Service"和"IP 不更新"的根源。

## 二、解决方案

修改 nginx 配置如下：

```nginx
# dns设置缓存时间5s，解决问题2
resolver kube-dns.kube-system.svc.cluster.local valid=5s;

# 使用变量方式，解决问题1
set $apiserver api-server-svc.txwl-ops.svc.cluster.local;

location /api {
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_set_header   Host              $http_host;
    proxy_set_header   X-Real-IP         $remote_addr;
    rewrite /api/(.*) /$1 break;
    proxy_pass http://$apiserver:8080;
}
```

### 2.1 逐行说明

| 配置 | 作用 |
| --- | --- |
| `resolver kube-dns.kube-system.svc.cluster.local valid=5s;` | 指定 DNS 服务器为集群 CoreDNS；`valid=5s` 覆盖 DNS 记录的 TTL，让 nginx 每 5 秒重新解析一次 |
| `set $apiserver api-server-svc.txwl-ops.svc.cluster.local;` | 把后端地址放进变量。**变量存在 → 触发请求时解析**，从而解开启动期的强依赖 |
| `rewrite /api/(.*) /$1 break;` | 把 `/api/a/b/c` 改写成 `/a/b/c`，并 `break` 停止后续 rewrite 规则 |
| `proxy_pass http://$apiserver:8080;` | 反代到变量指定的主机 |

### 2.2 `resolver` 常用参数

```nginx
resolver 10.96.0.10 valid=5s ipv6=off resolver_timeout=3s;
```

- **`valid=`**：覆盖 DNS 记录的缓存时长。值太小 → DNS 查询频繁、增加延迟与 CoreDNS 压力；值太大 → 后端 IP 变化后恢复慢。5s 是常见的折中；
- **`ipv6=off`**：只做 A 记录查询。K8s 的 Service 通常只有 A 记录，避免无效的 AAAA 查询带来的等待；
- **`resolver_timeout`**：单次解析超时时间。

> **实践建议**：把 `resolver` 直接写成 **CoreDNS 的 ClusterIP**（如 `10.96.0.10`）而不是域名。原因是 nginx 在启动时也要先解析 `resolver` 后面的地址——如果写域名，就又引入了一层"CoreDNS Service 必须先存在"的依赖。ClusterIP 可以通过 `kubectl -n kube-system get svc kube-dns` 查看，具体 IP 与 Service 名以集群为准（不同网络插件/集群配置可能不同，部分集群中 Service 名为 `coredns`）。

### 2.3 K8s Service 的域名规则

| 写法 | 含义 | 能否被 nginx 的 `resolver` 解析 |
| --- | --- | --- |
| `api-server-svc` | 当前命名空间的 Service | ❌（短名依赖 search 域补全） |
| `api-server-svc.txwl-ops` | 指定命名空间 | ❌（同样依赖 search 域） |
| `api-server-svc.txwl-ops.svc.cluster.local` | **完全限定域名（FQDN）** | ✅ |

K8s 里的完整格式是 `<service>.<namespace>.svc.<cluster-domain>`，其中 `cluster.local` 是默认集群域，可通过 CoreDNS 配置修改。

## 三、坑 1：域名必须写全

`set $apiserver api-server-svc.txwl-ops.svc.cluster.local;` 中域名**一定要写全域名**，不能简写成 `api-server-svc`。

之前之所以可以简写，是因为容器 `/etc/resolv.conf` 中配置了 `search`，在解析域名时会自动帮你补全域名：

```bash
# 进入 nginx 容器查看
kubectl exec -it <nginx-pod> -- cat /etc/resolv.conf
```

典型输出（示意）：

```text
search txwl-ops.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

- `search`：依次尝试补全后缀，所以 `api-server-svc` 能被补成 `api-server-svc.txwl-ops.svc.cluster.local`；
- `ndots:5`：域名中点数少于 5 个时，**优先**尝试 search 补全（这也会带来额外的解析延迟）。

但此处我们使用了 `resolver` 指定了域名服务器，**在解析时是不会自动帮我们补全的**。nginx 内置的异步解析器不走系统解析器（`getaddrinfo`），因此**不应用 `/etc/resolv.conf` 里的 `search` 与 `ndots`**。写短名就会得到 `no resolver defined to resolve api-server-svc` 或 `api-server-svc could not be resolved (110: Operation timed out)`。

> **结论**：用了 `resolver` 就必须写 FQDN。写在 `set` 变量里的是域名，不是 URL（不要带 `http://` 和端口）。

## 四、坑 2：变量方式下 URI 丢失导致 404

使用了 `proxy_pass http://$apiserver:8080;` 后，反向代理时 URL 会丢失造成访问 404，例如你的请求地址是：

```text
http://xxxx/api/a/b/c
```

代理后只剩下 `http://xxxx/`，所以一定要使用：

```nginx
rewrite /api/(.*) /$1 break;
```

### 4.1 原因与处理

`proxy_pass` 的 URI 处理规则与"是否使用变量"强相关：

- **字面量 + 带 URI 部分**（如 `proxy_pass http://svc:8080/`）：nginx 会把 `location` 匹配到的前缀**替换**成指定的 URI → `/api/a/b/c` 变成 `/a/b/c`；
- **使用变量**：nginx 无法再按配置推导出"要替换的前缀"，**不再自动做 location 前缀替换**，必须自己显式改写。

因此改成变量写法后，**自动的路径映射消失了**，必须用 `rewrite` 补上：

```nginx
rewrite ^/api/(.*)$ /$1 break;
```

- `^/api/(.*)$`：匹配 `/api/` 之后的全部内容，捕获到 `$1`；
- `/$1`：替换为根路径 + 捕获内容；
- `break`：停止当前 location 内的后续 rewrite 规则（否则可能重新进入 location 匹配，造成循环）。

> 不同 nginx 版本在"变量 + 是否带 URI 部分"组合下的转发路径细节存在差异（带 URI 部分时该 URI 会**原样替换**原始请求 URI）。**最稳妥的做法是在改完配置后实际验证转发路径**，而不是凭经验推断：

```bash
# 在 nginx 容器内或从集群内用 curl 验证
curl -i http://<nginx-svc>/api/a/b/c

# 让后端打印收到的 URI，确认前缀已被正确剥离
kubectl logs -f <后端-pod>
```

### 4.2 另一种等价写法（无需 rewrite 的思路）

如果不希望依赖 `rewrite`，也可以让 location 前缀与后端路径保持一致（让后端自己处理 `/api` 前缀），或者改用 `location /api/ { proxy_pass http://$apiserver:8080; }` 并让后端容忍原始路径。**具体选哪种取决于后端接口约定**，但"用了变量就必须自己控制路径"这一点不变。

## 五、典型示例：完整落地

### 5.1 用 ConfigMap 管理 nginx 配置

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-conf
  namespace: txwl-ops
data:
  nginx.conf: |
    worker_processes auto;
    events { worker_connections 1024; }
    http {
      # 用 CoreDNS 的 ClusterIP 更稳妥（此处也可写域名，但会引入启动期解析依赖）
      resolver 10.96.0.10 valid=5s ipv6=off resolver_timeout=3s;

      server {
        listen 80;
        server_name _;

        location /api {
            proxy_set_header   X-Forwarded-Proto $scheme;
            proxy_set_header   Host              $http_host;
            proxy_set_header   X-Real-IP         $remote_addr;
            # 必须写 FQDN（resolver 不做 search 补全）
            set $apiserver api-server-svc.txwl-ops.svc.cluster.local;
            # 变量方式下需要自己改写路径
            rewrite ^/api/(.*)$ /$1 break;
            proxy_pass http://$apiserver:8080;
        }
      }
    }
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-proxy
  namespace: txwl-ops
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-proxy
  template:
    metadata:
      labels:
        app: nginx-proxy
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
        volumeMounts:
        - name: conf
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf     # 注意：subPath 挂载不会自动同步 ConfigMap 更新
      volumes:
      - name: conf
        configMap:
          name: nginx-conf
```

### 5.2 验证顺序

```bash
# 1. 先创建后端 Service 与 Deployment
kubectl -n txwl-ops get svc api-server-svc
kubectl -n txwl-ops get endpoints api-server-svc

# 2. 再部署 nginx（此时即使后端不存在，nginx 也能正常启动）
kubectl apply -f nginx.yaml
kubectl -n txwl-ops get pods -l app=nginx-proxy

# 3. 验证启动日志没有解析错误
kubectl -n txwl-ops logs -l app=nginx-proxy

# 4. 验证转发
curl -i http://<nginx-svc>/api/a/b/c

# 5. 验证"IP 变化后自动恢复"：重建后端 Pod，再访问
kubectl -n txwl-ops delete pod -l app=api-server
curl -i http://<nginx-svc>/api/a/b/c
```

预期：

- 步骤 2 的 Pod 状态为 `Running`（**不依赖**后端 Service 是否存在）；
- 步骤 4 返回后端的正常响应（不是 404）；
- 步骤 5 在后端 Pod 重建、IP 变化后，**约 5 秒内**（`valid=5s`）自动恢复，无需重启 nginx。

## 六、常见问题与注意事项

1. **`resolver` 必须是 IP 或可解析的域名**，写错会导致所有请求 500，日志里是 `no resolver defined to resolve xxx`。**先看 `kubectl logs` 再怀疑网络**。
2. **短域名一定失败**（见坑 1），把 FQDN 写进 `set` 变量里最安全。
3. **`rewrite` 漏写会 404**（见坑 2），注意 `break` 不能省。
4. **`valid=` 取值权衡**：太小增加 CoreDNS 压力，太大故障恢复慢；服务规模大时建议适当调大（如 10–30s）并配合多副本。
5. **`ipv6=off`**：多数集群 Service 没有 AAAA 记录，关闭可减少无谓等待。
6. **`set` 里不要带协议和端口**：`set $apiserver http://xxx:8080;` 是错误写法，协议与端口应写在 `proxy_pass` 中。
7. **`proxy_set_header Host $http_host`**：保留原始 Host 头，后端依赖域名时必要；有些场景需要改成 `$host`，按后端要求选择。
8. **`subPath` 挂载 ConfigMap 不会自动更新**：修改配置后需要重建 Pod（或用不带 subPath 的目录挂载 + 手动 reload）。nginx 本身也不会自动 reload 配置，需要 `nginx -s reload`。
9. **仍存在残留缓存风险**：DNS 缓存过期后才会重新解析，因此后端 IP 变化后有**最长约 `valid` 时间**的不可用窗口。这是"最终一致"，不是"瞬时切换"。
10. **替代方案**：
    - 使用 **Ingress Controller**（如 ingress-nginx）替代自建 nginx，它天生监听 Service/Endpoint 变化并自动 reload；
    - 用 sidecar（如 confd / 自研脚本）watch Endpoints 变化后生成 upstream 并 `nginx -s reload`；
    - 后端多副本 + Service 负载均衡，把单个 Pod 重建的影响降到最低。
11. **Service 与 nginx 的先后顺序**：如果坚持用字面量 `proxy_pass`，**Service 必须先于 nginx 创建**（原文总结）。这是本问题的根本约束；改成变量 + `resolver` 才是"解除后端依赖"的正解。

## 七、小结

- **根因**：字面量 `proxy_pass` 的主机名在 nginx **启动时**解析并**永久缓存**，与 K8s Service 动态变化的特性冲突 → 启动依赖后端存在、运行期 IP 不更新。
- **解法**：`resolver` 指定集群 DNS + `proxy_pass` 使用**变量** → 解析时机推迟到请求时，并按 `valid=` 周期刷新，自动跟上 Endpoint 变化。
- **坑 1**：使用 `resolver` 后 nginx **不会做 search 域补全**，域名必须写 FQDN（`svc.ns.svc.cluster.local`）；短名能用的原因只是容器 `/etc/resolv.conf` 里的 `search`。
- **坑 2**：使用变量后 nginx **不再自动做 location 前缀替换**，必须自己 `rewrite ^/api/(.*)$ /$1 break;`，否则路径丢失、访问 404。
- **工程建议**：`resolver` 优先写 CoreDNS 的 **ClusterIP**；配置用 ConfigMap 管理并明确 reload 策略；改动后用 `curl` + 后端日志验证实际转发路径；规模较大时优先考虑 Ingress Controller 替代自建 nginx。
- nginx 的 URI 处理细节在不同版本下有差异，**具体行为以实际使用的 nginx 版本为准，务必实测验证**。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
