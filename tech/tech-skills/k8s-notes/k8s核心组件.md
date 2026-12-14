---
title: k8s核心组件
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# k8s核心组件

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

- [java api 版本兼容](java%20api%20%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s%E4%BD%BF%E7%94%A8%E6%9C%AC%E5%9C%B0%E9%95%9C%E5%83%8F-%E4%B8%8D%E6%8B%89%E5%8F%96%E8%BF%9C%E7%A8%8B%E9%95%9C%E5%83%8F.md)
- [k8s创建pod yaml文件详解](k8s%E5%88%9B%E5%BB%BApod%20yaml%E6%96%87%E4%BB%B6%E8%AF%A6%E8%A7%A3.md)
- [k8s安装命令](k8s%E5%AE%89%E8%A3%85%E5%91%BD%E4%BB%A4.md)
- [k8s部署nginx自动更新域名及解除后端依赖](k8s%E9%83%A8%E7%BD%B2nginx%E8%87%AA%E5%8A%A8%E6%9B%B4%E6%96%B0%E5%9F%9F%E5%90%8D%E5%8F%8A%E8%A7%A3%E9%99%A4%E5%90%8E%E7%AB%AF%E4%BE%9D%E8%B5%96.md)
