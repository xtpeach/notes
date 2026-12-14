---
title: Kubernetes Service
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# Kubernetes Service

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

### 2.3 端口的三个概念

Service 的 `ports` 里有几个容易混淆的字段：

| 字段 | 含义 |
| --- | --- |
| `port` | Service 自己对外暴露的端口（集群内访问 Service 用它） |
| `targetPort` | 后端 Pod 容器实际监听的端口（流量最终落到这里） |
| `nodePort` | 仅 NodePort / LoadBalancer 类型有效，节点上打开的端口，默认范围 30000 ~ 32767 |

`targetPort` 可以写数字，也可以写**容器端口的名字**（在 Pod 的 `containerPort` 上用 `name` 定义）。用名字的好处是改端口时不用同步改 Service。

### 2.4 Service 的四种类型

| 类型 | 访问范围 | 说明 |
| --- | --- | --- |
| `ClusterIP`（默认） | 仅集群内 | 分配一个虚拟 IP，集群内 Pod 可通过 IP 或服务名访问 |
| `NodePort` | 集群外可通过任意节点 IP + 端口 | 在每个节点上打开一个固定端口，默认范围 30000 ~ 32767 |
| `LoadBalancer` | 集群外，通过负载均衡器 | 需要云厂商 LB 或裸机 MetalLB 支持，会额外获得一个外部 IP |
| `ExternalName` | 集群内 | 不代理 Pod，而是把服务名解析到外部域名（CNAME） |

此外还有一种特殊形态——**Headless Service**：把 `clusterIP` 设置为 `None`，Service 不再分配虚拟 IP，DNS 查询会直接返回所有后端 Pod 的 IP。它适合数据库等有状态应用，客户端自己做选主或直连（配合 StatefulSet 使用）。笔记里也记录了这一点：clusterIp 设置为 None 就变成 Headless 了，不会再分配 IP。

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

- [java api 版本兼容](java%20api%20%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s%E4%BD%BF%E7%94%A8%E6%9C%AC%E5%9C%B0%E9%95%9C%E5%83%8F-%E4%B8%8D%E6%8B%89%E5%8F%96%E8%BF%9C%E7%A8%8B%E9%95%9C%E5%83%8F.md)
- [k8s创建pod yaml文件详解](k8s%E5%88%9B%E5%BB%BApod%20yaml%E6%96%87%E4%BB%B6%E8%AF%A6%E8%A7%A3.md)
- [k8s安装命令](k8s%E5%AE%89%E8%A3%85%E5%91%BD%E4%BB%A4.md)
- [k8s核心组件](k8s%E6%A0%B8%E5%BF%83%E7%BB%84%E4%BB%B6.md)
