---
title: Kubernetes Service
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# Kubernetes Service

> **一句话**：Service = **稳定的名字 + 稳定的 IP + 标签关联的 Pod 集合 + 四层负载均衡**——它把「会变的 Pod」封装成「不变的入口」，是 K8s 服务发现与负载均衡的基石。

## 一、背景：为什么需要 Service

在 Kubernetes 里，Pod 是**短生命周期**的：滚动更新、节点故障驱逐、扩缩容、手工删除，都会让旧 Pod 消失、新 Pod 出现。而每次重建，Pod 的 IP 都会变。如果调用方直接写死 Pod IP，集群马上就会因为一次发布而全线故障。

Service 就是为解决这个问题而生的抽象层，它把一组"提供相同功能"的 Pod 包装成一个稳定的访问入口。原始笔记里对 Service 的四点总结非常到位：

- **Service 通过 label 关联对应的 Pod**：Service 本身不直接引用 Pod，而是通过选择器（selector）匹配标签，标签匹配的 Pod 会被自动纳入后端。
- **Service 生命周期不跟 Pod 绑定，不会因为 Pod 重创改变 IP**：Service 创建后会分配一个固定的 ClusterIP 和一个固定的 DNS 名，Pod 怎么重建都不影响它。
- **提供了负载均衡功能，自动转发流量到不同 Pod**：同一个 Service 后面挂多个副本时，流量会被分发到不同 Pod。
- **可对集群外部提供访问端口**：通过 NodePort / LoadBalancer / Ingress 等方式，Service 可以被集群外的客户端访问。
- **集群内部可通过服务名字访问**：CoreDNS 会为每个 Service 生成域名，集群内 Pod 可以直接用服务名（甚至跨命名空间用 `svc-name.namespace`）访问。

## 二、核心概念与原理

### 2.1 Service 是怎么找到 Pod 的

Service 并不"包含" Pod，它靠 **标签选择器（label selector）** 建立关联：

1. 你在 Service 的 `spec.selector` 里写一组标签，例如 `app: test-k8s`。
2. 所有带有这组标签的 Pod 都会被自动发现（**所有标签都匹配**才算，和 Deployment 的 selector 语义一致）。
3. 这些 Pod 的 IP 会写进 Service 的 **Endpoints**（或 EndpointSlice）对象里。

因此，Pod 重建后 IP 变了，Endpoints 会被 kube-proxy 与控制器自动更新，Service 的访问地址却始终不变。这就是"服务发现 + 负载均衡"的全部本质。

```mermaid
flowchart TD
    SVC["Service: test-k8s<br/>ClusterIP 10.96.10.20（固定）<br/>DNS: test-k8s.default.svc.cluster.local<br/>selector: app=test-k8s"] -->|标签匹配| P1["Pod-a<br/>labels: app=test-k8s<br/>10.244.1.5"]
    SVC -->|标签匹配| P2["Pod-b<br/>labels: app=test-k8s<br/>10.244.2.7"]
    SVC -->|标签匹配| P3["Pod-c<br/>labels: app=test-k8s<br/>10.244.3.9"]
    X["Pod-x<br/>labels: app=other<br/>10.244.1.99"] -.->|标签不匹配，不纳入| SVC
    P1 --> EP["Endpoints: test-k8s<br/>10.244.1.5:8080<br/>10.244.2.7:8080<br/>10.244.3.9:8080"]
    P2 --> EP
    P3 --> EP
    EP --> KP["kube-proxy<br/>在每台节点写转发规则"]
    KP --> C["客户端 Pod<br/>curl http://test-k8s:8080"]
```

图解说明：

- Service 与 Pod 之间**没有隶属关系**，只有「selector 匹配标签」这一条连线——所以 Service 可以指向别人建的 Pod，Pod 换了它自动跟上。
- **Endpoints 是中间那层动态映射表**：标签匹配的 Pod 变化时由控制器重算，Service 的 ClusterIP 本身永远不变。
- 只有 `Ready` 的 Pod 才会进 Endpoints：未通过就绪探针的 Pod 虽然标签匹配，也会暂时被排除在外。
- 最底下 kube-proxy 把这张映射表翻译成节点上的转发规则，`curl http://test-k8s:8080` 才会真正落到某个 Pod 上。

```text
滚动更新时「不变的是谁，变化的是谁」

  时刻      Service ClusterIP   DNS 名      Endpoints              Pod
  ─────────────────────────────────────────────────────────────────────────
  发布前    10.96.10.20         test-k8s    [10.244.1.5,            v1-a, v1-b, v1-c
                                              10.244.2.7,
                                              10.244.3.9]
  发布中    10.96.10.20  ←不变   test-k8s    [10.244.1.5,            v1-a, v2-d, v2-e
                                              10.244.4.11,            ← 新旧混跑
                                              10.244.4.12]
  发布后    10.96.10.20  ←不变   test-k8s    [10.244.4.11,           v2-d, v2-e, v2-f
                                              10.244.4.12,            ← 老 Pod 全没了
                                              10.244.4.13]
```

图解说明：

- 三行里**前两列始终不变**（ClusterIP 与 DNS 名），这就是调用方可以写死服务名的原因。
- 变的只有 Endpoints 内容和 Pod 本身——控制器不断重算，kube-proxy 不断刷新规则，客户端无感。
- 「发布中」那一行最能说明问题：新老 Pod 同时在 Endpoints 里，流量会随机打到新旧版本，直到老 Pod 全部终止。
- 也正因为 Pod IP 会变，**任何写死 Pod IP 的做法（包括配置文件里硬编码）都会在某次发布后失效**。

可以用下面命令直观看到这层关系：

```bash
kubectl describe svc test-k8s
```

输出里的 `Endpoints` 一行会列出当前所有后端 Pod 的 IP，笔记里记录的原话是：可以发现 Endpoints 是各个 Pod 的 IP，也就是它会把流量转发到这些节点。

### 2.2 流量是怎么被转发的

Service 只是一个逻辑对象，真正转发流量的是每个节点上的 **kube-proxy**。kube-proxy 会监听 Service 与 Endpoints 的变化，并在节点上维护转发规则（iptables 或 IPVS 模式）。当数据包发往 ClusterIP:port 时，内核按规则做 DNAT，把它改写到某一个后端 Pod 的 IP:targetPort 上。

需要注意两点：

- 负载均衡是**四层（TCP/UDP）**的，不是七层的。Service 不理解 HTTP 路径、域名、Header，所以它不能按路径分流，也不能做灰度权重（那些能力由 Ingress / Gateway API 或服务网格提供）。
- 默认策略是简单轮询式的随机分发，客户端如果需要会话保持，可以给 Service 打 `sessionAffinity: ClientIP`。

```text
kube-proxy 转发示意（iptables 模式）

  客户端 Pod 10.244.1.5
        │  curl http://test-k8s:8080
        ▼
  ① CoreDNS 把 test-k8s 解析成 10.96.10.20        ← 域名解析不是 kube-proxy 的活
        │
        ▼
  ② 本机内核查 nat 表（kube-proxy 预先写好的规则）
        │
        ├─ PREROUTING/OUTPUT → KUBE-SERVICES
        │        └─ 匹配 dst 10.96.10.20:8080
        │                ▼
        │          KUBE-SVC-XXXXX   （一个 Service 一条链）
        │                ├─ 1/3 概率 → KUBE-SEP-AAAA → DNAT 10.244.1.5:8080
        │                ├─ 1/3 概率 → KUBE-SEP-BBBB → DNAT 10.244.2.7:8080
        │                └─ 1/3 概率 → KUBE-SEP-CCCC → DNAT 10.244.3.9:8080
        ▼
  ③ 包被改写目的地址后，由 CNI 网络送到目标节点   ← 跨节点互通不是 kube-proxy 的活
        ▼
  后端 Pod 收到请求

  IPVS 模式：把上面那一整套换成内核 IPVS 虚服务 + 真实服务器列表
            （大并发下性能更好，规则更多时优势明显）
```

图解说明：

- 规则是 kube-proxy **预先写好**的，数据包直接走内核转发，**不经过 kube-proxy 进程**，所以它挂掉时已有连接不受影响。
- 一个 Service 对应一条 `KUBE-SVC-*` 链，每个就绪的后端 Pod 对应一条 `KUBE-SEP-*` 链并按比例分配概率，这就是「随机轮询」的实现方式。
- Pod 扩缩或就绪状态变化时，kube-proxy watch 到 Endpoints 变化就重写规则，所以负载均衡始终跟着 Pod 状态走。
- 再次强调三个角色的分工：**CoreDNS 管域名、kube-proxy 管 Service 转发、CNI 管跨节点 Pod 互通**，混淆它们会让排错走弯路。

### 2.3 端口的三个概念

Service 的 `ports` 里有几个容易混淆的字段：

| 字段 | 含义 |
| --- | --- |
| `port` | Service 自己对外暴露的端口（集群内访问 Service 用它） |
| `targetPort` | 后端 Pod 容器实际监听的端口（流量最终落到这里） |
| `nodePort` | 仅 NodePort / LoadBalancer 类型有效，节点上打开的端口，默认范围 30000 ~ 32767 |

`targetPort` 可以写数字，也可以写**容器端口的名字**（在 Pod 的 `containerPort` 上用 `name` 定义）。用名字的好处是改端口时不用同步改 Service。

```text
三个端口在一条链上的位置（以 NodePort 类型为例）

  集群外客户端
        │
        │  访问 http://<任意节点IP>:31000
        ▼
  ┌─────────────────────────────────────────────────────────────┐
  │ 节点 Node1（所有节点都开了同一个 31000）                       │
  │                                                             │
  │   nodePort: 31000   ← 节点上打开的端口（30000~32767）         │
  │        │                                                    │
  │        ▼                                                    │
  │   ClusterIP: 10.96.10.20   ← 集群内虚拟 IP，客户端无感        │
  │        │                                                    │
  │   port: 8080   ← Service 自己的端口（集群内用 curl svc:8080）  │
  │        │                                                    │
  │        ▼  kube-proxy 按 Endpoints 选一个后端                  │
  │   targetPort: 8080   ← 容器实际监听的端口                     │
  │        │                                                    │
  └────────┼────────────────────────────────────────────────────┘
           ▼
     后端 Pod 10.244.2.7:8080  （容器进程 listen 在这里）

  记忆方式：  nodePort（对外） → port（Service） → targetPort（容器）
             越往右越「靠近应用」
```

图解说明：

- 三个端口**方向一致、数值可以完全不同**，最常见的错误是调用方用了 `targetPort` 而不是 `port`。
- `nodePort` 只在 NodePort / LoadBalancer 类型下有意义，ClusterIP 类型写了也无效。
- 集群内访问永远用 `port`（`curl http://test-k8s:8080`），从集群外才需要 `nodePort`。
- 容器必须 listen 在 `0.0.0.0` 而不是 `127.0.0.1`，否则从其他 Pod 访问会被拒绝——这是「端口配置都对但连不上」的常见原因。

```text
targetPort 用名字（推荐）vs 用数字

  用数字：
    Service: targetPort: 8080
    Pod:     containerPort: 8080
    → 改容器端口时必须同步改 Service，漏改一处就是「连不上」

  用名字：
    Pod:     containers[0].ports[0].name: http
             containers[0].ports[0].containerPort: 8080
    Service: targetPort: http          ← 引用名字
    → 容器端口从 8080 改成 9090，只要 name 还叫 http，Service 一行都不用改
```

图解说明：

- 用名字把「端口数值」从 Service 的配置里解耦出去，端口变更只影响 Pod 定义一处。
- 这在多端口场景下尤其有用：每个端口有唯一 `name`，Service 按名字引用，一眼能看出对应关系。
- 注意 `containerPort` 只是**文档性质**的声明（真正监听由应用决定），但 `name` 会被 Service 用来解析 `targetPort`，所以名字必须写对。
- 多端口 Service 的每个端口都必须有 `name`，否则创建时会被校验拒绝。

### 2.4 Service 的四种类型

| 类型 | 访问范围 | 说明 |
| --- | --- | --- |
| `ClusterIP`（默认） | 仅集群内 | 分配一个虚拟 IP，集群内 Pod 可通过 IP 或服务名访问 |
| `NodePort` | 集群外可通过任意节点 IP + 端口 | 在每个节点上打开一个固定端口，默认范围 30000 ~ 32767 |
| `LoadBalancer` | 集群外，通过负载均衡器 | 需要云厂商 LB 或裸机 MetalLB 支持，会额外获得一个外部 IP |
| `ExternalName` | 集群内 | 不代理 Pod，而是把服务名解析到外部域名（CNAME） |

此外还有一种特殊形态——**Headless Service**：把 `clusterIP` 设置为 `None`，Service 不再分配虚拟 IP，DNS 查询会直接返回所有后端 Pod 的 IP。它适合数据库等有状态应用，客户端自己做选主或直连（配合 StatefulSet 使用）。笔记里也记录了这一点：clusterIp 设置为 None 就变成 Headless 了，不会再分配 IP。

```mermaid
flowchart TD
    A[要给哪个范围访问?] --> B{只在集群内?}
    B -->|是| C["ClusterIP（默认）<br/>分配虚拟 IP + DNS 名"]
    B -->|是，但客户端要直连具体 Pod| D["Headless（clusterIP: None）<br/>DNS 直接返回 Pod IP 列表"]
    B -->|否| E{需要云厂商负载均衡?}
    E -->|是| F["LoadBalancer<br/>额外获得 EXTERNAL-IP"]
    E -->|否，自己有节点 IP 就行| G["NodePort<br/>每节点开 30000~32767 端口"]
    C --> C1["场景：内部微服务互访<br/>最常用，配合 Ingress 对外"]
    D --> D1["场景：数据库 / Kafka / etcd<br/>客户端自己选主或直连"]
    F --> F1["场景：公有云生产<br/>裸机需 MetalLB"]
    G --> G1["场景：自建 / 测试<br/>客户端自己挑节点"]
    A -->|其实是想把外部域名包进来| H["ExternalName<br/>CNAME 到外部域名，不代理 Pod"]
```

图解说明：

- 四种类型的本质区别是**入口在哪儿**：ClusterIP 在集群内虚拟 IP，NodePort 在节点物理端口，LoadBalancer 在云厂商 LB，ExternalName 根本不代理。
- **Headless 不是第五种类型**，而是 ClusterIP 的特殊形态（`clusterIP: None`），它放弃虚拟 IP 换取「客户端能直连每个 Pod」。
- LoadBalancer 在裸机环境永远 `pending`，需要 MetalLB 之类的实现补齐。
- ExternalName 适合把集群外的服务（老系统、第三方 API）以 K8s 服务名的形式暴露给 Pod，实现配置统一。

```text
三种「能出集群」的方式，流量路径对比

  ① NodePort
     客户端 ──► 任意节点 IP:31000 ──► kube-proxy ──► 任意节点上的 Pod
     ✗ 客户端要自己挑节点，节点挂了不会自动切换
     ✗ 每个 NodePort 占满所有节点的同一端口

  ② LoadBalancer
     客户端 ──► 云 LB（EXTERNAL-IP）──► 节点 ──► Pod
     ✓ 有真正的健康检查与故障转移
     ✗ 每个 Service 一个 LB，成本高；裸机没有实现

  ③ Ingress（推荐：七层入口）
     客户端 ──► Ingress Controller（一个 LB）──► 按域名/路径路由 ──► Service ──► Pod
     ✓ 一个入口承载几十个服务，按 host/path 分流
     ✓ 支持 TLS 终止、限流、灰度注解
     ✗ 需要额外安装 Ingress Controller
```

图解说明：

- 三条路径的差别在于**「谁来决定打到哪个 Pod」**：NodePort 靠客户端选节点，LoadBalancer 靠云 LB，Ingress 靠七层路由规则。
- NodePort 的「任意节点都能进」是优点也是缺点——它没有健康检查，节点宕机后客户端需要自己重试。
- Ingress 本身**不是 Service 类型**，它是另一种资源，靠 Ingress Controller 把流量分发到 Service，所以底层仍需要 NodePort 或 LoadBalancer 暴露入口。
- 大量服务对外时，Ingress 能把 N 个 LB 压缩成 1 个，这是成本与运维复杂度的关键差异。

## 三、创建 Service（详细用法）

### 3.1 创建 ClusterIP 服务

笔记中的示例是：创建一个 Service，通过标签 `test-k8s` 跟对应的 Pod 关联上。

`service.yaml`：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: test-k8s
spec:
  selector:
    app: test-k8s
  type: ClusterIP
  ports:
    - port: 8080        # 本 Service 的端口
      targetPort: 8080  # 容器端口
```

应用配置并查看：

```bash
# 应用配置
kubectl apply -f service.yaml

# 查看服务
kubectl get svc

# 查看服务详情
kubectl describe svc test-k8s
```

`kubectl get svc` 输出说明：会列出 NAME、TYPE、CLUSTER-IP、EXTERNAL-IP、PORT(S)、AGE 几列；`PORT(S)` 形如 `8080/TCP`。`kubectl describe svc test-k8s` 会额外显示 `Selector`（选择器）、`IP`（ClusterIP）、`Port`（port → targetPort 映射）以及 `Endpoints`（后端 Pod IP 列表）。

### 3.2 在集群内部访问（ClusterIP）

服务的默认类型是 ClusterIP，只能在集群内部访问，我们可以进入到 Pod 里面访问：

```bash
# 进入某个 Pod
kubectl exec -it pod-name -- bash

# 用服务名访问
curl http://test-k8s:8080
```

能直接用服务名，是因为集群里的 CoreDNS 会为 Service 生成域名：

- 同命名空间：`test-k8s`
- 跨命名空间：`test-k8s.<namespace>`
- 完整形式：`test-k8s.<namespace>.svc.cluster.local`

如果 Pod 的 DNS 解析有问题，可以检查 `/etc/resolv.conf` 与 CoreDNS 是否正常运行。

### 3.3 临时在集群外访问：端口转发

如果要在集群外部访问，可以通过端口转发实现（**只适合临时测试用**）：

```bash
kubectl port-forward service/test-k8s 8888:8080
```

含义是把本机的 8888 端口转发到 Service 的 8080 端口，之后在浏览器或 `curl http://localhost:8888` 即可访问。转发过程中 kubectl 会一直占用终端，直到 `Ctrl+C` 退出。端口转发是 kubectl 客户端经由 apiserver 建立的隧道，不依赖节点端口，因此很安全，但不适合长期对外提供服务。

如果你用 minikube，也可以这样：

```bash
minikube service test-k8s
```

### 3.4 对外暴露服务：NodePort

上面我们是通过端口转发的方式可以在外面访问到集群里的服务，如果想要直接把集群服务暴露出来，我们可以使用 NodePort 和 LoadBalancer 类型的 Service：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: test-k8s
spec:
  selector:
    app: test-k8s
  # 默认 ClusterIP 集群内可访问，NodePort 节点可访问，LoadBalancer 负载均衡模式（需要负载均衡器才可用）
  type: NodePort
  ports:
    - port: 8080        # 本 Service 的端口
      targetPort: 8080  # 容器端口
      nodePort: 31000   # 节点端口，范围固定 30000 ~ 32767
```

应用配置：

```bash
kubectl apply -f service.yaml
```

在节点上，我们可以访问到应用：

```bash
curl http://localhost:31000/hello/easydoc
```

并且是有负载均衡的，网页的信息可以看到被转发到了不同的 Pod：

```text
hello easydoc
IP lo172.17.0.8, hostname: test-k8s-68bb74d654-962lh
```

每次刷新，返回的 IP 与 hostname 可能不同，说明流量被分发到了不同副本上，这正是 Service 负载均衡效果的直观验证。

如果你是用 minikube，因为是模拟集群，你的电脑并不是节点，节点是 minikube 模拟出来的，所以你并不能直接在电脑上访问到服务，需要用 `minikube service` 或 `minikube ip` 拿到节点地址再访问。

NodePort 的注意事项：

- 端口范围默认是 30000 ~ 32767（由 kube-apiserver 的 `--service-node-port-range` 决定，可配置）；
- 每个 NodePort 会占用集群内所有节点上的同一个端口；
- 客户端要自己挑选节点访问，节点宕机时需要自行切换，没有真正的外部负载均衡。

### 3.5 对外暴露服务：LoadBalancer

LoadBalancer 也可以对外提供服务，这需要一个负载均衡器的支持，因为它需要生成一个新的 IP 对外服务，否则状态就一直是 `pending`，这个很少用了，后面我们会讲更高端的 Ingress 来代替它。

在公有云上，指定 `type: LoadBalancer` 后，云厂商的控制器会自动创建一个外部负载均衡器并把 `EXTERNAL-IP` 填好；在裸机环境里，没有云厂商集成，就需要自己安装 MetalLB 之类的负载均衡器实现（笔记中的总结也提到：需要负载均衡器，通常都需要云服务商提供，裸机可以安装 MetalLB 测试）。

K8S 支持的负载均衡器类型由 `Service` 的 `spec.loadBalancerClass` 或云厂商的 Service Controller 决定，具体支持的实现**以具体集群与版本为准**。

### 3.6 多端口

多端口时必须配置 `name`（原始笔记中也标注了"必须配置"）：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: test-k8s
spec:
  selector:
    app: test-k8s
  type: NodePort
  ports:
    - port: 8080        # 本 Service 的端口
      name: test-k8s    # 必须配置
      targetPort: 8080  # 容器端口
      nodePort: 31000   # 节点端口，范围固定 30000 ~ 32767
    - port: 8090
      name: test-other
      targetPort: 8090
      nodePort: 32000
```

原因是：当 `ports` 里只有一个端口时，Kubernetes 允许省略名字；有多个端口时，每个端口必须有唯一的 `name`，否则创建时会被校验拒绝。名字还会被用于生成多端口 Service 的 DNS SRV 记录。

### 3.7 用命令行快速创建 Service（kubectl expose）

除了手写 YAML，也可以直接从已有 Deployment 生成 Service：

```bash
# 把 deployment test-k8s 暴露成一个 Service，端口 8080，目标端口 8080
kubectl expose deployment test-k8s --port=8080 --target-port=8080 --type=ClusterIP

# 对外暴露成 NodePort
kubectl expose deployment test-k8s --port=8080 --target-port=8080 --type=NodePort
```

`kubectl expose` 会自动沿用 Deployment 的 `selector`，省去手写标签的麻烦，适合临时验证；正式环境仍建议把 Service 写进 YAML 并纳入版本管理，保证可复现。

### 3.8 服务发现与 DNS 细节

集群内访问 Service 最推荐的方式是**用服务名**，而不是记 IP：

```bash
# 同命名空间
curl http://test-k8s:8080

# 跨命名空间
curl http://test-k8s.default:8080

# 完整域名
curl http://test-k8s.default.svc.cluster.local:8080
```

DNS 的解析由 CoreDNS 完成，优先级依次是：`<服务名>`、`<服务名>.<命名空间>`、`<服务名>.<命名空间>.svc`、`<服务名>.<命名空间>.svc.<集群域>`。集群域默认是 `cluster.local`，可能随集群配置不同。

如果 Service 只有一个端口，用 `服务名:端口` 访问即可；如果有多个端口，DNS 的 SRV 记录会按端口的 `name` 生成，例如 `_test-k8s._tcp.test-k8s.default.svc.cluster.local`，这也是多端口必须写 `name` 的另一个原因。

需要注意的是，Service 的 DNS 名解析到的是 **ClusterIP**，由 kube-proxy 做后续的转发；而 Headless Service 的 DNS 解析直接返回**后端 Pod 的 IP 列表**。

### 3.9 会话保持与流量策略

两个容易被忽略但很实用的字段：

- **`sessionAffinity`**：默认是 `None`。设置为 `ClientIP` 后，来自同一个客户端 IP 的请求会被尽量转发到同一个 Pod，适用于需要本地会话缓存的场景。配合 `sessionAffinityConfig.clientIP.timeoutSeconds` 可以调整会话保持时长（默认 10800 秒，即 3 小时）。
- **`externalTrafficPolicy`**：只在 NodePort / LoadBalancer 类型下生效。默认 `Cluster` 表示外部流量可以转发到任意节点的任意 Pod；设置为 `Local` 后，流量只会被转发到**本节点上**的 Pod，好处是保留客户端真实源 IP、减少跨节点转发，代价是节点上 Pod 分布不均时可能负载不均，并且没有本地 Pod 的节点会直接拒绝连接。

### 3.10 Headless Service 与有状态应用

对于数据库这类有状态应用，客户端往往需要知道"具体是哪一个副本"，而不是被随机负载均衡到其中一个。此时使用 Headless Service：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None        # Headless，不分配 ClusterIP
  selector:
    app: mysql
  ports:
    - port: 3306
      targetPort: 3306
```

配合 StatefulSet 时，每个副本会获得一个稳定的域名，形如 `<副本名>.<服务名>.<命名空间>.svc.cluster.local`（例如 `mysql-0.mysql.default.svc.cluster.local`），这个域名随副本生命周期保持不变，非常适合主从复制、读写分离这类需要明确指定节点的场景。

### 3.11 Service 与 Deployment 选择器的区别

两者都用标签，但语义上有差别：

- Deployment 的 `selector`（`matchLabels`）决定"我管理哪些 Pod"，创建后通常**不可随意修改**（改动会导致 ReplicaSet 归属混乱）。
- Service 的 `selector` 决定"我把流量转发给哪些 Pod"，可以随时修改，改完 Endpoints 立刻跟着变。

另外，Service 可以指向**不是它自己创建的 Pod**（比如被另一个 Deployment 管理的 Pod），只要标签匹配即可，这也是它作为"稳定入口"的灵活之处。

## 四、典型排查与常见问题

### 4.1 Service 通了但访问不到

按这个顺序排查：

```bash
# 1. Service 是否存在、类型与端口是否正确
kubectl get svc test-k8s

# 2. 选择器是否匹配到 Pod（Endpoints 是否为空）
kubectl describe svc test-k8s
kubectl get endpoints test-k8s

# 3. Pod 是否 Running、Ready（未就绪的 Pod 不会进入 Endpoints）
kubectl get pod -l app=test-k8s -o wide

# 4. 容器监听端口是否和 targetPort 一致
kubectl describe pod pod-name
```

如果 `Endpoints` 为空（显示 `<none>`），十有八九是标签对不上：Service 的 `selector` 与 Pod 的 `labels` 必须**完全一致**（区分大小写、不能多也不能少）。还有一种常见情况是 Pod 存在但没通过就绪探针（readinessProbe），未 Ready 的 Pod 不会被加入 Endpoints。

```mermaid
flowchart TD
    A["访问 Service 失败"] --> B{"① 用哪种方式访问的?"}
    B -->|服务名 curl http://svc:8080| C["② 能解析出 IP 吗?<br/>nslookup / cat /etc/resolv.conf"]
    B -->|ClusterIP 直连| D["② ClusterIP 对吗?<br/>kubectl get svc"]
    B -->|NodePort / LB| C2["② 端口与外部 IP 对吗?<br/>kubectl get svc"]
    C -->|解析失败| C1[CoreDNS 异常<br/>查 kube-system 下 coredns Pod]
    C -->|解析出 IP| D
    C2 -->|EXTERNAL-IP pending| C3[没有 LB 实现<br/>裸机需 MetalLB]
    C2 -->|端口对| D
    D --> E["③ Endpoints 有内容吗?<br/>kubectl get endpoints svc"]
    E -->|空 &lt;none&gt;| F{为什么没有后端?}
    F -->|标签不匹配| F1[selector 与 Pod labels 不一致<br/>大小写/多写少写都会失败]
    F -->|Pod 没 Ready| F2["kubectl get pod -l app=x<br/>READY 是 0/1 → readinessProbe 失败"]
    F -->|Pod 不存在| F3[Deployment 没起来<br/>看 kubectl get deploy]
    F -->|跨 Namespace 忘了带 ns| F4["用 svc.ns 或全名<br/>svc.ns.svc.cluster.local"]
    E -->|有 IP| G["④ targetPort 与容器监听一致吗?"]
    G -->|不一致| G1["kubectl describe pod<br/>看 containerPort / 应用 listen 端口"]
    G -->|一致| H["⑤ 容器 listen 在 0.0.0.0 吗?"]
    H -->|只绑 127.0.0.1| H1[从其他 Pod 访问会被拒绝<br/>改成监听 0.0.0.0]
    H -->|是| I["⑥ NetworkPolicy 拦截?<br/>kubectl get netpol -A"]
    I -->|有策略| I1[默认拒绝语义<br/>显式放行对应入向流量]
    I -->|无| J["⑦ 进 Pod 内本地 curl 试试<br/>kubectl exec -it pod -- curl localhost:8080"]
```

图解说明：

- 排查顺序严格**由外到内**：域名解析 → Service 对象 → Endpoints → 容器端口 → 监听地址 → 网络策略 → 容器内部自测。
- 「Endpoints 为空」占了绝大多数案例，原因只有三种：**标签不匹配、Pod 没 Ready、Pod 根本不存在**，先分清哪一种。
- 第 ⑤ 步「只 listen 127.0.0.1」是最隐蔽的坑：容器内 `curl localhost` 正常，从别的 Pod 访问就是连接被拒。
- 最后一步「进 Pod 内本地 curl」是分界点：容器内能通说明问题在网络/Service 层，容器内都不通说明是应用本身的问题。

### 4.2 其他常见坑

1. **port 与 targetPort 写反**：调用方必须访问 `port`，而不是 `targetPort`。
2. **容器没有监听在 0.0.0.0**：如果应用只绑定 `127.0.0.1`，从其他 Pod 访问会连接被拒。
3. **跨命名空间访问忘了带命名空间**：默认只能解析同命名空间的服务名。
4. **NodePort 端口冲突或超出范围**：默认只在 30000 ~ 32767 内分配。
5. **LoadBalancer 一直 pending**：集群没有可用的负载均衡器实现。
6. **Service 的 selector 写错导致误匹配**：标签匹配是"所有标签都匹配才算"，但如果标签太宽泛，也可能把不该被纳入的 Pod 拉进来。
7. **Headless Service 误用**：`clusterIP: None` 后不能再用 ClusterIP 访问，需要通过 Pod 域名直连。
8. **Service 不做七层路由**：需要按路径/域名分流请用 Ingress 或 Gateway API。

## 五、小结（笔记原始总结整理）

- **ClusterIP**：默认的，仅在集群内可用；
- **NodePort**：暴露端口到节点，提供了集群外部访问的入口，端口范围固定 30000 ~ 32767；
- **LoadBalancer**：需要负载均衡器（通常都需要云服务商提供，裸机可以安装 MetalLB 测试），会额外生成一个 IP 对外服务；
- **Headless**：适合数据库，`clusterIP` 设置为 `None` 就变成 Headless 了，不会再分配 IP。

一句话记忆：**Service = 稳定的名字 + 稳定的 IP + 标签关联的 Pod 集合 + 四层负载均衡**。它把"会变的 Pod"封装成"不变的入口"，是 Kubernetes 服务发现与负载均衡的基石。

参考（笔记原始出处）：<https://k8s.easydoc.net/docs/dRiQjyTY/28366845/6GiNOzyZ/C0fakgwO>

> 说明：Service 字段、NodePort 范围、LoadBalancer 支持情况等细节可能随 Kubernetes 版本与集群实现不同而变化，**以具体版本官方文档为准**。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
