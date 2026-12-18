---
title: k8s核心组件
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# k8s核心组件

> **一句话**：七件套各管一件事——**etcd 存状态、apiserver 是唯一入口、controller-manager 调谐、scheduler 选节点、kubelet 管节点、container runtime 跑容器、kube-proxy 转发 Service**；组件之间从不直接对话，全靠 apiserver 的 List-Watch 协同。

k8s核心组件

## 一、原始要点（保留）

Kubernetes 主要由以下几个核心组件组成：

- **etcd** 保存了整个集群的状态；
- **apiserver** 提供了资源操作的唯一入口，并提供认证、授权、访问控制、API 注册和发现等机制；
- **controller manager** 负责维护集群的状态，比如故障检测、自动扩展、滚动更新等；
- **scheduler** 负责资源的调度，按照预定的调度策略将 Pod 调度到相应的机器上；
- **kubelet** 负责维护容器的生命周期，同时也负责 Volume（CVI）和网络（CNI）的管理；
- **Container runtime** 负责镜像管理以及 Pod 和容器的真正运行（CRI）；
- **kube-proxy** 负责为 Service 提供 cluster 内部的服务发现和负载均衡。

## 二、背景与整体架构

Kubernetes 的设计目标可以概括成一句话：**用户声明"期望状态"，系统自动把"实际状态"调成一致**。为了实现这一点，它采用了 **控制平面（Control Plane）+ 工作节点（Node）** 的两层架构：

```
                     ┌──────────────────────────────────────┐
                     │           控制平面 (Master)            │
  kubectl / API ───► │  kube-apiserver  ◄──►  etcd           │
  客户端              │        ▲   ▲                           │
                     │        │   └── scheduler                │
                     │        └────── controller-manager       │
                     └────────┬─────────────────────────────┘
                              │  watch / list（长连接）
        ┌─────────────────────┴──────────────────────┐
        │                工作节点 (Node)               │
        │  kubelet ──► CRI ──► containerd / CRI-O     │
        │     │                                       │
        │     ├──► CNI 插件（给 Pod 配网络）           │
        │     └──► CSI 插件（给 Pod 挂存储）           │
        │  kube-proxy ──► iptables / IPVS             │
        └─────────────────────────────────────────────┘
        附加组件（Addons）：CoreDNS、metrics-server、
        Ingress Controller、Dashboard、CNI 网络插件……
```

理解这张图的关键是三条"边界"：

1. **只有 apiserver 直接读写 etcd**，其他所有组件（包括 scheduler、controller-manager、kubelet）都通过 apiserver 交互；
2. **组件之间不直接调用**，而是通过"watch apiserver 的资源变化"来协同（典型的 List-Watch 模式）；
3. **kubelet 是节点上的总管家**，它通过标准化接口把"容器、网络、存储"交给具体实现。

同一张架构图换成「连线视角」，能更清楚看出 apiserver 是唯一的枢纽：

```mermaid
flowchart TB
    CLI["kubectl / UI / CI / 其他客户端"]
    subgraph CP["控制平面 Control Plane"]
        API["kube-apiserver<br/>唯一入口 · 认证鉴权准入"]
        ETCD[("etcd<br/>唯一事实来源")]
        SCH["kube-scheduler<br/>Filter → Score → Bind"]
        CM["kube-controller-manager<br/>多个调谐循环"]
        CCM["cloud-controller-manager<br/>云厂商对接"]
        API -->|唯一读写方| ETCD
        SCH -.->|watch 未调度 Pod → 写回 nodeName| API
        CM -.->|watch 期望状态 → 写回修正| API
        CCM -.-> API
    end
    subgraph NODE["工作节点 Node"]
        KL["kubelet<br/>节点总管家"]
        KP["kube-proxy<br/>Service 数据面"]
        RT["containerd / CRI-O<br/>容器运行时"]
        CNI["CNI 插件<br/>Pod 网络"]
        CSI["CSI 插件<br/>持久卷"]
        KL -->|CRI| RT
        KL -->|CNI| CNI
        KL -->|CSI| CSI
    end
    CLI -->|HTTPS| API
    API -.->|List-Watch 下发 Pod| KL
    API -.->|List-Watch Service/Endpoints| KP
```

图解说明：

- **实线是数据依赖**（只有 apiserver→etcd 一条），**虚线是 watch/写回**——图中没有任何一条线是「scheduler 直连 kubelet」这样的组件间直连。
- apiserver 是**无状态**的，可以多副本挂负载均衡水平扩展；etcd 有状态，靠 Raft 共识保证一致性。
- 节点侧有三个标准接口（CRI / CNI / CSI），kubelet 只调用不实现，所以运行时、网络、存储都能独立替换。
- 这张图也说明了「为什么所有组件的日志都分散」：控制面日志在 `kube-system` 的 Pod 里，kubelet 日志在 `journalctl -u kubelet`，运行时日志在 `crictl logs`。

### 2.1 组件职责脑图

```mermaid
mindmap
  root((Kubernetes<br/>核心组件))
    控制平面
      kube-apiserver
        唯一入口
        认证 授权 准入
        List-Watch 事件源
        无状态可水平扩展
      etcd
        Raft 共识键值存储
        唯一事实来源
        只被 apiserver 访问
        备份 = 备份集群
      kube-scheduler
        watch 未调度 Pod
        Filter 过滤节点
        Score 打分排序
        Bind 写回 nodeName
      kube-controller-manager
        Node / Deployment / ReplicaSet
        StatefulSet / DaemonSet / Job
        Endpoints / ServiceAccount
        Garbage Collector / Namespace
        多副本靠 Lease 选举单活
    节点组件
      kubelet
        注册节点与心跳 Lease
        驱动容器生命周期
        执行三类探针
        管理静态 Pod
        采集资源与驱逐
      container runtime
        CRI 接口实现
        containerd / CRI-O
        拉镜像 建容器 收日志
      kube-proxy
        L4 转发
        iptables / IPVS
        Service → Pod DNAT
        不解析域名 不做七层
    三大接口
      CRI 容器运行时
      CNI 容器网络
      CSI 容器存储
```

图解说明：

- 脑图按「**控制平面 / 节点 / 接口**」三分，与前面的架构图一一对应，方便按职责查组件。
- 中间那排「三大接口」是 Kubernetes 可替换性的关键：kubelet 只认接口，不认实现。
- controller-manager 里跑的是**十几个独立控制器**，它们共用一个进程，但各自调谐各自的对象。
- kube-proxy 那一支里的「不解析域名、不做七层」是它最常被误解的两点：DNS 是 CoreDNS 的活，七层是 Ingress 的活。

## 三、控制平面组件详解

### 3.1 etcd —— 集群状态的唯一数据源

- 一致性键值存储（基于 Raft 共识算法），保存**集群的全部状态**：Node、Pod、Service、ConfigMap、Secret、RBAC 规则……全部以键值形式落盘。
- **只被 kube-apiserver 直接访问**。运维侧的 `etcdctl` 属于旁路工具，**直接修改 etcd 是危险操作**。
- etcd 的数据是集群的"事实来源"，因此**备份与恢复 etcd 就是备份与恢复集群**。

```bash
# 常见运维动作（需要在 etcd 所在节点、带证书执行；命令与证书路径以环境为准）
export ETCDCTL_API=3
etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint status -w table

# 快照备份
etcdctl ... snapshot save /backup/etcd-snapshot.db
```

要点：

- etcd 建议使用 SSD，时钟必须同步（证书校验与租约依赖时间）；
- etcd 集群节点数取奇数（3 或 5），以获得合理的容错能力；
- API Server 的 watch 机制依赖 etcd 的 revision，**高频写入会导致 watch 重建**，这也是"集群规模大时 apiserver 压力大"的根源之一。

### 3.2 kube-apiserver —— 唯一入口

原文的描述已经点出了本质：**资源操作的唯一入口**，并提供认证、授权、访问控制、API 注册和发现等机制。一次请求在 apiserver 内部要过五道关：

```
1. 认证（Authentication）  —— 你是谁？  X.509 证书 / Bearer Token / OIDC / ServiceAccount
2. 授权（Authorization）   —— 你能做什么？  RBAC / Node / ABAC / Webhook
3. 准入控制（Admission）   —— 这个请求合规吗？  Mutating（改写）→ Validating（校验）
4. 校验与默认值填充        —— Schema 校验、默认值、版本转换
5. 落库                    —— 写入 etcd，并返回结果 / 触发 watch 事件
```

准入控制里有一批内置插件（如 `NamespaceLifecycle`、`LimitRanger`、`ServiceAccount`、`NodeRestriction`、`DefaultTolerationSeconds` 等），也可以通过 Webhook 扩展。**具体启用的插件列表随版本变化**，可用 apiserver 启动参数查看。

```mermaid
flowchart TD
    A[请求到达 apiserver] --> B["① 认证 Authentication<br/>你是谁?"]
    B -->|X.509 证书 / Bearer Token<br/>OIDC / ServiceAccount| C["② 授权 Authorization<br/>你能做什么?"]
    B -->|失败| B1["401 Unauthorized"]
    C -->|RBAC / Node / ABAC / Webhook| D["③ 准入控制 Admission<br/>这个请求合规吗?"]
    C -->|失败| C1["403 Forbidden"]
    D --> D1["Mutating 准入<br/>改写对象: 注入 sidecar / 默认值"]
    D1 --> D2["Validating 准入<br/>只校验不改写: 配额 / 策略"]
    D2 -->|不合规| D3["403 exceeded quota / policy"]
    D2 -->|合规| E["④ Schema 校验<br/>字段类型 / 必填项 / 版本转换"]
    E -->|格式错误| E1["422 Unprocessable Entity"]
    E --> F["⑤ 写入 etcd<br/>产生新的 revision"]
    F --> G["⑥ 触发 watch 事件<br/>控制器 / kubelet 收到通知"]
    G --> H[返回结果给客户端]
```

图解说明：

- 这条链上**任何一关失败都不会写 etcd**，所以 `kubectl get` 看不到的 Pod，可能从来就没通过准入。
- 三种最常见的报错对应不同关卡：**401** 卡在认证（证书/token 失效），**403 Forbidden** 卡在授权（RBAC），**exceeded quota / policy** 卡在准入。
- Mutating 在 Validating **之前**：先改写再校验，所以注入 sidecar 的结果也会被后面的校验看到。
- 最后一步的 watch 事件是整个集群「动起来」的唯一动力来源——没有它，控制器和 kubelet 什么都不会做。

常用操作：

```bash
# 查看 apiserver 静态 Pod 的启动参数（kubeadm 部署时）
cat /etc/kubernetes/manifests/kube-apiserver.yaml

# 健康检查与 API 发现
kubectl get --raw /healthz
kubectl get --raw /readyz
kubectl api-versions
kubectl api-resources -o wide

# 查看 apiserver 日志
kubectl logs -n kube-system kube-apiserver-<节点名>
```

特性：

- **无状态、可水平扩展**：多个 apiserver 实例前置负载均衡即可实现高可用；
- **声明式 API**：客户端写"期望状态"，而不是发"动作指令"；
- **List-Watch**：组件通过长连接订阅资源变化，apiserver 通过 `resourceVersion` 保证不丢事件。

### 3.3 kube-scheduler —— 把 Pod 放到合适的节点

原文：负责资源的调度，按照预定的调度策略将 Pod 调度到相应的机器上。

工作流程：

```
1. watch 所有 NodeName 为空的 Pod（未调度）
2. 过滤（Filter）：剔除不满足硬性条件的节点
   - 资源是否够（requests）
   - 端口/主机名冲突、节点亲和性、污点与容忍
   - 卷的可用性（该节点是否能挂这个 PVC）
3. 打分（Score）：给剩余节点打分，选出最优
   - 资源均衡度、镜像局部性、拓扑分布、优先级……
4. 绑定（Bind）：把 Pod.spec.nodeName 写回 apiserver
```

调度框架已插件化（Filter / Score / Reserve / PreBind / Bind / PostBind 等扩展点），并支持：

- **节点亲和性**（`nodeAffinity`）、**Pod 亲和/反亲和**（`podAffinity` / `podAntiAffinity`）；
- **污点与容忍**（`taint` / `toleration`）：给节点"加排斥标记"，只有容忍的 Pod 才会被调度上去；
- **优先级与抢占**（`priorityClass`）：高优先级 Pod 可以抢占低优先级 Pod 的资源；
- **资源请求**（`resources.requests`）是调度决策的核心依据。

```mermaid
flowchart TD
    A[watch 到 nodeName 为空的 Pod] --> B[调度队列<br/>按优先级排序]
    B --> C["① Filter 过滤（硬条件，不满足直接淘汰）"]
    C --> C1[节点可分配资源 ≥ requests]
    C --> C2[容忍该节点的所有污点]
    C --> C3[满足 nodeSelector / nodeAffinity]
    C --> C4[端口不冲突 / 主机名不重复]
    C --> C5[该节点能挂载所需 PVC]
    C --> C6{还有候选节点吗?}
    C6 -->|没有| F1["调度失败<br/>Events: 0/N nodes are available"]
    C6 -->|有| D["② Score 打分（软条件，择优）"]
    D --> D1[资源均衡度 / 镜像局部性]
    D --> D2[拓扑分布 / 节点亲和权重]
    D --> D3[优先级与抢占]
    D --> E["③ Bind 绑定<br/>写回 spec.nodeName"]
    E --> G[kubelet watch 到 → 拉起容器]
```

图解说明：

- **Filter 是「能不能」，Score 是「哪个更好」**：Filter 淘汰不满足硬条件的节点，Score 只在剩下的里面排序，两步不能混。
- 调度失败时 Pod 一直 `Pending`，原因写在 Events 里（`0/3 nodes are available: 3 Insufficient cpu`），`kubectl describe pod` 是第一现场。
- `requests` 决定 Filter 的结果（资源够不够），但 Score 看的是实际负载分布——所以「requests 写得虚高」会挤掉别人，自己却跑得很闲。
- 抢占（preemption）发生在 Filter 之前：高优先级 Pod 找不到位置时，会先挑低优先级 Pod 腾位置，再走正常调度流程。

```bash
# 查看待调度 Pod 的原因（最常用）
kubectl describe pod <pod-name>      # 看 Events：0/3 nodes are available...

# 给节点打污点（示例）
kubectl taint nodes node1 key=value:NoSchedule
kubectl taint nodes node1 key=value:NoSchedule-   # 去掉污点

# 查看 scheduler 日志
kubectl logs -n kube-system kube-scheduler-<节点名>
```

### 3.4 kube-controller-manager —— 集群状态的"修理工"

原文：负责维护集群的状态，比如故障检测、自动扩展、滚动更新等。

它本身是**一个进程里跑多个控制器**，每个控制器都是一个"调谐循环（reconcile loop）"：

```
读取期望状态（apiserver） → 读取实际状态 → 有差异就执行动作 → 再读取 ……
```

常见控制器（名称与数量随版本变化）：

| 控制器 | 职责 |
| --- | --- |
| Node Controller | 监控节点心跳，节点失联后标记 `NotReady` 并驱逐其上的 Pod |
| Deployment / ReplicaSet Controller | 维护副本数、执行滚动更新与回滚 |
| StatefulSet Controller | 有状态应用的有序部署与稳定的网络标识 |
| DaemonSet Controller | 保证每个节点（或符合条件的节点）都跑一个副本 |
| Job / CronJob Controller | 一次性任务与定时任务 |
| Endpoints / EndpointSlice Controller | 根据 Pod 的就绪状态维护 Service 的后端列表 |
| ServiceAccount Controller | 为命名空间自动创建默认 ServiceAccount 与 Token |
| Garbage Collector | 级联删除（OwnerReference） |
| PersistentVolume / AttachDetach Controller | 存储卷的绑定与挂载 |
| Namespace Controller | 命名空间删除时清理其下资源 |

高可用部署时，多个 controller-manager 通过**租约（Lease）选举**只有一个处于活跃状态。

```mermaid
flowchart LR
    subgraph LOOP["一个控制器的调谐循环（永不停止）"]
        A["① 读期望状态<br/>apiserver: replicas=3"] --> B["② 读实际状态<br/>list Pod: 只有 2 个"]
        B --> C{③ 有差异吗?}
        C -->|有| D["④ 执行动作<br/>创建 1 个 Pod 对象"]
        C -->|无| E["什么都不做"]
        D --> F["⑤ 写回 apiserver"]
        E --> F
        F -.->|等待事件 / 定时重试| A
    end
    F --> G["scheduler 接手<br/>给新 Pod 选节点"]
    G --> H["kubelet 接手<br/>拉起容器"]
```

图解说明：

- 调谐循环**没有结束条件**，它一直转，所以任何偏离都会被纠正——这就是「删了 Pod 会被重建」的根本原因。
- 控制器**不关心「谁改的」**，只关心「现在一不一样」，所以手动 `kubectl delete pod` 和节点故障在它眼里没有区别。
- 循环的触发方式有两种：**事件驱动**（watch 到变化立刻调谐）和**定时重试**（防止漏事件），所以即使错过事件也会被自愈。
- 「控制器只负责让实际逼近期望，不会主动创造需求」——副本数从 3 改到 5 是 ReplicaSet 控制器补的，改回来它也会忠实地缩回去。

```bash
# 查看 controller-manager 启动参数
cat /etc/kubernetes/manifests/kube-controller-manager.yaml

# 观察控制器行为（Events 是最好的窗口）
kubectl get events -A --sort-by=.lastTimestamp | tail -50
```

> **要点**：控制器只负责"让实际状态逼近期望状态"，它**不会主动创造需求**。副本数从 3 改到 5，是 ReplicaSet 控制器发现"实际 3 ≠ 期望 5"后去补 Pod；Pod 挂了也是同理。理解这一点，就能理解"为什么删了 Pod 会被重建"。

## 四、节点组件详解

### 4.1 kubelet —— 节点上的总管家

原文：负责维护容器的生命周期，同时也负责 Volume（CVI）和网络（CNI）的管理。

kubelet 的核心职责：

1. **向 apiserver 注册节点**并定期上报状态（通过 Lease 续约实现心跳）；
2. **watch 分配到自己节点上的 Pod**（含 `spec.nodeName == 本节点`），按 PodSpec 驱动容器运行时创建/停止容器；
3. **执行探针**（liveness / readiness / startup），决定重启容器或摘除流量；
4. **管理存储**：通过 **CSI（Container Storage Interface）** 挂载卷到 Pod（原文中的 "CVI" 即卷接口这一层）；
5. **管理网络**：调用 **CNI（Container Network Interface）** 插件为 Pod 分配 IP、配置 veth/路由（kubelet 本身不实现网络，只负责调用）；
6. **管理静态 Pod**：直接读取本机 `/etc/kubernetes/manifests` 下的清单启动容器（kubeadm 部署的控制平面组件就是这样运行的）；
7. **资源与驱逐**：通过 cAdvisor 采集容器资源使用，内存压力下按 QoS 驱逐 Pod。

```bash
# kubelet 配置文件与启动参数
systemctl status kubelet
cat /var/lib/kubelet/config.yaml
cat /etc/sysconfig/kubelet 2>/dev/null

# kubelet 日志（排错最常用）
journalctl -u kubelet -f

# 节点详情：容量、可分配资源、污点、条件
kubectl describe node <节点名>
```

节点上常见的 kubelet 报错：`failed to run Kubelet: misconfiguration: cgroup driver`（cgroup 驱动不一致）、`failed to find plugin "cni"`（网络插件缺失）、`node "xxx" not found`（注册失败）。

```text
kubelet 只做「调度」，具体活儿都外包给三个标准接口

                        ┌──────────────────────────────┐
   apiserver ──watch──► │          kubelet             │ ──Lease──► apiserver
   (Pod 分配到本节点)    │  节点总管家（不实现任何底层能力）  │  (心跳/状态上报)
                        └──┬────────┬────────┬────────┘
                           │        │        │
              ┌────────────┘        │        └────────────┐
              ▼                     ▼                     ▼
     ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
     │  CRI（容器）      │  │  CNI（网络）      │  │  CSI（存储）      │
     │  gRPC 接口       │  │  可执行文件 + 配置  │  │  插件 + 驱动      │
     └────────┬────────┘  └────────┬────────┘  └────────┬────────┘
              ▼                     ▼                     ▼
        containerd / CRI-O     flannel / calico /     ceph / nfs / 云盘
        (拉镜像 建容器)         cilium (配 IP 与路由)    (挂载卷)

   另外 kubelet 还直连本地磁盘（不经 apiserver）：
        /etc/kubernetes/manifests/*.yaml  → 拉起控制面静态 Pod（集群自举的关键）
```

图解说明：

- **kubelet 本身不创建容器、不配网络、不挂卷**，它只是按标准接口调用实现——这就是运行时/网络/存储能自由替换的原因。
- 三个接口是**不同技术形态**：CRI 是 gRPC 服务，CNI 是被 exec 调用的可执行文件 + 配置文件，CSI 是插件 + 节点驱动。
- 最后那一行很关键：静态 Pod 路径**不经过 apiserver**，所以 apiserver 挂了 kubelet 仍能把控制面拉起来（自举）。
- 报错也能反推是哪一层的问题：`cgroup driver` 不一致 → CRI 层；`failed to find plugin "cni"` → CNI 层；`node not found` → 注册/证书层。

### 4.2 Container runtime —— 真正跑容器的组件

原文：负责镜像管理以及 Pod 和容器的真正运行（CRI）。

- kubelet 通过 **CRI（Container Runtime Interface，gRPC 接口）** 与运行时通信；
- 主流实现：**containerd**、**CRI-O**；Docker 通过 dockershim 接入的方案已在 1.24 移除；
- 运行时负责：拉取镜像、解包、创建 namespace/cgroup、启动进程、收集日志与退出码。

```bash
# 通过 CRI 查看容器与镜像（排错必备）
crictl ps            # 运行中的容器
crictl ps -a         # 包括已退出的
crictl images        # 节点上的镜像
crictl logs <容器ID>
crictl inspect <容器ID>
```

> 注意区分：`docker ps` 看的是 Docker 守护进程，**不等于 kubelet 实际使用的运行时**。在 containerd 环境下必须用 `crictl` 或 `ctr -n k8s.io`。

### 4.3 kube-proxy —— Service 的数据面

原文：负责为 Service 提供 cluster 内部的服务发现和负载均衡。

工作方式：

```
1. watch Service 与 Endpoints / EndpointSlice
2. 在节点上维护转发规则：
   - iptables 模式：写 NAT 规则做随机负载均衡
   - IPVS 模式：用内核 IPVS 做更高效的负载均衡（需内核模块支持）
3. 转发目标：ClusterIP / NodePort / LoadBalancer 入口
```

要点与澄清：

- kube-proxy 工作在 **L4（TCP/UDP）**，不做七层路由，也**不解析域名**；
- **集群内 DNS 服务发现由 CoreDNS 负责**，不是 kube-proxy；
- kube-proxy **不负责跨节点 Pod 之间**的互通，那是 CNI 插件的职责；
- 对于没有 ClusterIP 的 **Headless Service**，kube-proxy 不会为其创建规则（DNS 直接返回 Pod IP）；
- 较新版本开始引入 nftables 等新后端，**可用模式与默认值以版本为准**。

```text
一个数据包从 Pod 发出，经 Service 到后端 Pod 的完整路径

  客户端 Pod (10.244.1.5)
        │  访问 http://test-k8s:8080
        ▼
  ① CoreDNS 解析 test-k8s → 10.96.10.20 (ClusterIP)      ← 域名解析是 CoreDNS 的活
        │
        ▼
  ② 本机内核按 kube-proxy 写好的规则匹配目的地址
        │
        │   iptables 模式:  KUBE-SERVICES 链 → KUBE-SVC-XXXX 链
        │                   → KUBE-SEP-YYYY（每个后端一条，按概率随机）
        │   IPVS 模式:      内核 IPVS 虚服务 10.96.10.20:8080
        │                   → 真实服务器列表 + 调度算法
        ▼
  ③ DNAT 改写目的地址: 10.96.10.20:8080 → 10.244.2.7:8080   ← 四层，不看 HTTP
        │
        ▼
  ④ CNI 网络把包送到目标 Pod 所在节点                     ← 跨节点互通是 CNI 的活
        │
        ▼
  后端 Pod (10.244.2.7:8080)

  kube-proxy 在每台节点上都写了同一份规则，所以从任何节点访问 ClusterIP 都通。
```

图解说明：

- 四个角色分工必须记清：**CoreDNS 管域名、kube-proxy 管 Service 转发、CNI 管跨节点 Pod 互通、Ingress 管七层路由**。
- kube-proxy 只改目的地址（DNAT），工作在 L4，所以它**不懂路径、不懂域名、不懂 Header**，做不了按路径分流和灰度权重。
- 规则是 kube-proxy **预先写好**的，数据包走内核转发路径，不需要经过 kube-proxy 进程本身——所以它挂掉时已有连接不受影响，新连接规则也不会更新。
- Headless Service（`clusterIP: None`）没有虚拟 IP，kube-proxy **不会**给它写规则，DNS 直接返回 Pod IP 列表。

```bash
# 查看 kube-proxy 的模式配置
kubectl -n kube-system get configmap kube-proxy -o yaml | grep -i mode

# 查看规则（iptables 模式）
iptables -t nat -L KUBE-SERVICES -n | head -50

# 查看规则（IPVS 模式）
ipvsadm -Ln
```

## 五、附加组件（Addons）

核心组件之外，一个可用的集群通常还依赖这些附加组件：

| 组件 | 作用 | 是否必需 |
| --- | --- | --- |
| **CNI 网络插件**（flannel / calico / cilium 等） | Pod 之间跨节点互通、Pod IP 分配；可选支持 NetworkPolicy | **必需**（否则节点 NotReady） |
| **CoreDNS** | 集群内 DNS，实现 `<svc>.<ns>.svc.cluster.local` 解析 | 强烈建议 |
| **metrics-server** | 提供 `kubectl top` 与 HPA 所需的资源指标 | 按需 |
| **Ingress Controller**（nginx-ingress / traefik 等） | 七层入口，Ingress 资源需要它才生效 | 按需 |
| **Dashboard** | Web UI | 按需 |
| **CSI 存储插件** | 动态供应持久卷 | 用到持久化时必需 |
| **NetworkPolicy 控制器** | 实施网络策略（很多 CNI 自带） | 按需 |

```bash
# 查看核心组件与附加组件运行状况
kubectl get pods -n kube-system -o wide
kubectl get all -n kube-system
```

## 六、典型示例：一次 Pod 创建的完整链路

把上面所有组件串起来，看 `kubectl apply -f pod.yaml` 之后发生了什么：

```bash
kubectl apply -f pod.yaml
```

```
① kubectl 读取 ~/.kube/config，向 kube-apiserver 发起 HTTPS 请求
② apiserver：认证（证书/Token）→ 授权（RBAC）→ 准入控制（校验/改写）
③ apiserver 把 Pod 对象写入 etcd（此时 spec.nodeName 为空）
④ scheduler 通过 watch 发现这个未调度的 Pod
⑤ scheduler 过滤 + 打分，选中节点 node1，把 nodeName 写回 apiserver
⑥ node1 上的 kubelet 通过 watch 发现"有 Pod 归我了"
⑦ kubelet 调用 CRI：让 containerd 拉镜像、创建并启动容器
⑧ kubelet 调用 CNI：为 Pod 分配 IP、配置网卡与路由
⑨ kubelet 调用 CSI（如有卷）：挂载存储
⑩ kubelet 执行探针，把 Pod/Node 状态上报 apiserver
⑪ Endpoints 控制器更新 Service 后端，kube-proxy 刷新转发规则
⑫ CoreDNS 提供域名解析，流量可以打到这个 Pod
```

对应的排查命令：

```bash
# 卡在 ②/③：权限或字段问题
kubectl auth can-i create pods -n default
kubectl apply -f pod.yaml --dry-run=server

# 卡在 ④/⑤：调度失败
kubectl describe pod <name>     # Events: 0/N nodes are available

# 卡在 ⑦：镜像问题
kubectl describe pod <name>     # Failed to pull image / ErrImagePull
crictl images

# 卡在 ⑧：网络问题
kubectl logs -n kube-system <cni-plugin-pod>
kubectl describe node <node>

# 卡在 ⑩：探针问题
kubectl describe pod <name>     # Liveness probe failed
kubectl logs <pod> --previous
```

## 七、常见问题与注意事项

1. **控制平面组件本身也是 Pod**（kubeadm 部署时是静态 Pod），它们由本机 kubelet 直接管理，`kubectl delete` 之后会被 kubelet 立刻重建——**不要试图用 delete 来"重启" apiserver**。
2. **不要直接改 etcd**：绕过 apiserver 写入的数据不会经过准入控制，可能导致集群状态错乱。
3. **`kubectl get componentstatuses` 已废弃**：较新版本不再可靠（只覆盖本机静态 Pod），改看 `kubectl get pods -n kube-system` 与 `kubectl get --raw /healthz`。
4. **kubelet 重启循环是正常现象**：在 kubeadm init 之前 kubelet 拿不到配置会不断重启。
5. **CNI 与 kube-proxy 职责别混淆**：CNI 管 Pod 网络，kube-proxy 管 Service 转发，CoreDNS 管域名解析。
6. **每个组件都可以独立扩缩/升级**，但升级顺序有讲究（先控制平面、后节点；组件版本偏差有限制，**以具体版本的支持矩阵为准**）。
7. **日志分散**：apiserver/scheduler/controller-manager 的日志在 kube-system 的 Pod 里，kubelet 日志在 `journalctl -u kubelet`，运行时日志在 `crictl logs`。
8. **单 Master 不是高可用**：生产环境建议多副本控制平面 + 外部 etcd 或堆叠 etcd，并配负载均衡。

## 八、小结

- 核心七件套：**etcd（存状态）、apiserver（唯一入口）、controller-manager（调谐期望状态）、scheduler（选节点）、kubelet（节点管家）、container runtime（跑容器）、kube-proxy（Service 转发）**。
- 三大接口把实现解耦：**CRI（容器）、CNI（网络）、CSI（存储）**，kubelet 只负责调用，具体实现可替换。
- 组件之间**不直接通信**，全部通过 apiserver 的 List-Watch 协同；只有 apiserver 直连 etcd。
- 声明式 API + 调谐循环是 Kubernetes 的灵魂：用户写期望状态，控制器负责把实际状态调过去。
- 排错按链路走：`describe` 看调度/镜像/探针 → `logs` 看应用与组件 → `journalctl -u kubelet` 与 `crictl` 看节点底层。
- 组件的启动参数、准入插件列表、kube-proxy 模式等**均随版本变化，以目标集群实际配置与官方文档为准**。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s部署nginx自动更新域名及解除后端依赖](k8s-nginx-domain-auto-update.md)
