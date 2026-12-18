---
title: 设置命名空间
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# 设置命名空间

> **一句话**：Namespace 是 K8s 的「逻辑隔板」——它解决重名、权限和配额三件事，但**不隔离网络、不隔离节点**，所以它不是安全边界。

设置命名空间

## 1. 背景与是什么

Kubernetes 集群里可以跑成百上千个 Pod、上百个 Service。如果所有资源都堆在一个扁平的空间里，会立刻遇到三个问题：

- **命名冲突**：两个团队都想部署一个叫 `nginx` 的 Deployment；
- **权限边界缺失**：运维希望限制某个团队只能看自己的资源，做不到；
- **资源无法隔离**：某个测试任务把节点 CPU 占满，线上业务被拖垮。

**命名空间（Namespace）** 就是 K8s 为解决上述问题提供的隔离机制。它把一个物理集群划分成多个「虚拟集群」：同一个 Namespace 内的资源名必须唯一，不同 Namespace 之间可以重名；RBAC 权限、ResourceQuota、LimitRange 等策略都可以按 Namespace 施加。

需要明确 Namespace 的能力边界：

- **它不隔离网络**。默认情况下不同 Namespace 的 Pod 可以互相访问（取决于网络插件与 NetworkPolicy 配置），要实现网络隔离需显式配置 NetworkPolicy。
- **它不隔离节点**。Pod 仍可能被调度到同一台节点上，资源争抢靠 requests/limits 与配额控制。
- **部分资源是集群级的**，不属于任何 Namespace，例如 Node、PersistentVolume（PV）、StorageClass、ClusterRole、Namespace 本身。用 `kubectl get ns` 只能看到 Namespace 列表，看不到这些全局对象。

```text
                     ┌─────────── 一个物理集群 ───────────┐
                     │                                   │
  ┌──────────────────┼──────────────────┐                │
  │  Namespace: pro  │  Namespace: test │                │
  │  ┌────────────┐  │  ┌────────────┐  │                │
  │  │ Deployment │  │  │ Deployment │  │  ← 名字都叫 nginx，互不冲突
  │  │  nginx     │  │  │  nginx     │  │                │
  │  └─────┬──────┘  │  └─────┬──────┘  │                │
  │  ┌─────▼──────┐  │  ┌─────▼──────┐  │                │
  │  │ Pod Pod Pod│  │  │ Pod Pod Pod│  │                │
  │  └────────────┘  │  └────────────┘  │                │
  │  RBAC ✓ 配额 ✓   │  RBAC ✓ 配额 ✓   │  ← 逻辑隔离
  └──────────────────┴──────────────────┘                │
        │                 │                              │
        └────────┬────────┘                              │
                 ▼  默认网络互通（要 NetworkPolicy 才拦）  │
        ┌─────────────────────────────────┐              │
        │  Node / PV / StorageClass /     │  ← 集群级资源，
        │  ClusterRole（不属于任何 ns）      │    全集群共享
        └─────────────────────────────────┘              │
                     └───────────────────────────────────┘
```

图解说明：

- 上半部分两个框是「逻辑隔板」：名字、RBAC、配额各自独立，所以两个团队都能建 `nginx`。
- 中间那条虚线是**关键**：隔板下面漏了——`pro` 的 Pod 只要知道 IP 或完整域名就能访问 `test` 的 Pod，除非你显式写 NetworkPolicy。
- 最底下那一排是集群级资源，**不属于任何 Namespace**，所以 `kubectl get ns` 里看不到它们，配额也管不到它们。
- 结论：Namespace 解决的是「管理面」的隔离（命名、权限、配额），不是「数据面」的隔离（网络、节点）。

## 2. 核心概念与原理

### 2.1 默认存在的 Namespace

集群初始化后通常自带几个 Namespace（名称以具体版本与发行版为准）：

| Namespace | 用途 |
| --- | --- |
| `default` | 未显式指定 Namespace 时，资源默认落在这里 |
| `kube-system` | 控制面与核心组件（apiserver 以外的 scheduler、controller-manager、kube-proxy、CoreDNS 等） |
| `kube-public` | 集群公共信息，例如 `cluster-info` ConfigMap，对所有人可读 |
| `kube-node-lease` | 存放节点心跳 Lease 对象，支撑节点存活检测 |

生产环境不建议把业务直接丢进 `default`，而应为每个系统/团队/环境建立独立 Namespace。

### 2.2 资源名在 Namespace 内的唯一性

资源名的唯一性范围取决于资源类型：

- **Namespace 级资源**（Pod、Deployment、Service、ConfigMap、Secret、PVC 等）：名称在**同一个 Namespace 内**唯一；
- **集群级资源**（Node、PV、StorageClass、ClusterRole 等）：名称在**整个集群**唯一；
- **跨 Namespace 引用**：Service 可以通过 DNS 短名 `svc-name` 访问同 Namespace 的服务，跨 Namespace 则用完整域名 `<svc-name>.<namespace>.svc.<cluster-domain>`。

```mermaid
flowchart TD
    A[K8s 里的资源对象] --> B{属于哪个范围?}
    B -->|Namespace 级| C["Pod / Deployment / StatefulSet / DaemonSet<br/>Job / Service / Ingress / Endpoints<br/>ConfigMap / Secret / PVC<br/>ServiceAccount / Role / RoleBinding<br/>ResourceQuota / LimitRange / NetworkPolicy"]
    B -->|集群级| D["Node / PersistentVolume / StorageClass<br/>ClusterRole / ClusterRoleBinding<br/>Namespace 本身 / CRD / PriorityClass"]
    C --> C1[名字在同一个 Namespace 内唯一]
    C --> C2[同名可以出现在不同 Namespace]
    D --> D1[名字在整个集群唯一]
    D --> D2[用 kubectl get ns 看不到]
    C2 --> E{能不能跨 Namespace 引用?}
    E -->|能| F[Service: 用完整域名<br/>svc.ns.svc.cluster.local]
    E -->|不能| G[ConfigMap / Secret / PVC / ServiceAccount<br/>只能在同 Namespace 内引用]
```

图解说明：

- 判断一个资源是不是 Namespace 级，最简单的办法是 `kubectl get <资源> -A`：能列出多个 Namespace 的就是 Namespace 级，只有一份（或报错）的是集群级。
- 「能不能跨 Namespace 引用」比「是不是 Namespace 级」更严格：ConfigMap 明明是 Namespace 级的，但**引用它的 Pod 必须在同一个 Namespace**，这是拆分命名空间时最容易踩的坑。
- PVC 是 Namespace 级、PV 是集群级，两者一旦绑定就锁死了，跨 Namespace 复用 PV 做不到。
- 集群级资源没有任何配额约束，`default` 之外的 Namespace 配额也管不到 Node 和 PV。

### 2.3 命名空间的删除语义

删除 Namespace 是**级联删除**：Namespace 控制器会按顺序删除其中所有 Namespace 级资源，全部删完后才移除 Namespace 对象本身。这中间用 finalizer 保证不会留下「无主资源」。如果其中某个资源删不掉（比如 PVC 被 Pod 占用、finalizer 未清理），Namespace 会一直停在 `Terminating`。

因此**不要把 Namespace 当成「环境开关」随手删除重建**，尤其是有持久卷的命名空间，误删后数据恢复成本很高。

```mermaid
stateDiagram-v2
    [*] --> Active: kubectl create namespace
    Active --> Terminating: kubectl delete namespace
    Note right of Terminating: finalizer: kubernetes 尚未清空
    Terminating --> 清资源: 逐类删除其中的 Namespace 级资源
    清资源 --> 清资源: Pod / Service / Deployment / ConfigMap ...
    清资源 --> 清PVC: 删除 PVC（PV 按回收策略 Retain 或 Delete）
    清PVC --> 移除finalizer: 资源全部清空
    移除finalizer --> [*]: Namespace 对象从 etcd 消失
    清资源 --> 卡住: 某资源删不掉（PVC 被占用 / finalizer 未清 / webhook 拦截）
    卡住 --> Terminating: 永远停在 Terminating
```

图解说明：

- `Terminating` 不是 bug，而是「正在做级联清理」——只是这个清理可能因为各种原因**永远做不完**。
- 停留在 Terminating 时，Namespace 里的资源**仍然存在且可查**（`kubectl get all -n <ns>` 依然有效），只是不能新建。
- 强删 Namespace（`--force --grace-period=0` 或清 finalizer）只是让 Namespace 对象消失，**里面的资源不会跟着消失**，会变成难以管理的「无主资源」。
- 危险点在于 PVC 这一步：如果 StorageClass 的回收策略是 `Delete`，底层云盘会跟着被删，**误删即数据丢失**；`Retain` 才会留下来等人工处理。

### 2.4 配额与限制（原文示例的背景）

原文示例用的命名空间名为 `quota-pod-example`，从名字就能看出它配套了 **ResourceQuota（资源配额）** 场景：先建一个带配额的 Namespace，再用 `--namespace` 把 Pod 创建进去，从而验证「超出配额的 Pod 会被拒绝」。这是 K8s 官方文档里演示配额机制的经典例子。

配套的还有 **LimitRange**：为 Namespace 内的对象设置默认 requests/limits 以及单对象上下限，避免有人不写资源请求或写一个离谱的值。

## 3. 详细用法

三种指定方式与优先级（**命令行覆盖一切**）：

```text
优先级从低到高： kubeconfig 上下文  <  YAML 的 metadata.namespace  <  命令行 -n/--namespace

  ┌─ ① kubeconfig 上下文默认 Namespace ────────────────────────┐
  │   kubectl config set-context --current --namespace=pro    │
  │   → 不带 -n 的命令都落到 pro（改了本机文件，不影响集群）      │
  └────────────────────────────────────────────────────────────┘
                              ▲ 被覆盖
  ┌─ ② 清单里的 metadata.namespace ────────────────────────────┐
  │   namespace: pro   （写在 YAML 里，随文件走）               │
  └────────────────────────────────────────────────────────────┘
                              ▲ 被覆盖
  ┌─ ③ 命令行 -n / --namespace ────────────────────────────────┐
  │   kubectl apply -f x.yaml -n pro    → 最终生效             │
  └────────────────────────────────────────────────────────────┘
```

图解说明：

- 三者**不一致时以命令行为准**，这既是灵活也是陷阱：明明 YAML 里写着 `prod`，一条不带 `-n` 的 `apply` 就把对象送进了当前上下文的 Namespace。
- 团队里最稳的约定是**二选一**：要么清单里统一不写 Namespace、全靠命令行/工具注入，要么清单自带 Namespace 且绝不传 `-n`。
- 删除类命令前务必用 `kubectl config view --minify | grep namespace` 确认自己身处何方，或干脆每次都显式写 `-n`。
- `kubectl get pods` 与 `kubectl get pods -n pro` 结果不同是**最常见的「资源不见了」原因**，先加 `-A` 全集群搜一遍再下结论。

### 3.1 命令行指定：`--namespace` / `-n`

`--namespace`（简写 `-n`）是几乎所有 kubectl 命令都支持的可选参数，用于指定本次操作作用的 Namespace：

```bash
# 指定命名空间
--namespace=quota-pod-example

# 例子：
kubectl create -f quota-pod.yaml --namespace=quota-pod-example
```

上面这条命令的含义是：把 `quota-pod.yaml` 里定义的对象**创建到 `quota-pod-example` 这个 Namespace**，而不是当前的默认 Namespace。

要点：

- `--namespace` 是**命令行级别**的覆盖，优先级高于 kubeconfig 上下文里的 Namespace，也高于 YAML 里的 `metadata.namespace`；
- 如果 YAML 里已经写了 `metadata.namespace`，而命令行又指定了另一个 Namespace，行为是「以命令行为准」（对象会被送到命令行指定的 Namespace）。**为避免歧义，建议二者保持一致**，或统一只用其中一种方式；
- 该参数对 `get`/`describe`/`delete`/`logs`/`exec`/`apply` 等全部适用。

```bash
# 查询指定命名空间的 Pod
kubectl get pods -n quota-pod-example

# 查看该命名空间的所有资源
kubectl get all -n quota-pod-example

# 查看某 Pod 日志
kubectl logs <PODNAME> -n quota-pod-example

# 进入 Pod
kubectl exec -it <PODNAME> -n quota-pod-example -- /bin/sh

# 删除
kubectl delete pod <PODNAME> -n quota-pod-example
```

### 3.2 YAML 内声明：`metadata.namespace`

也可以在资源清单里直接写：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: quota-pod
  namespace: quota-pod-example   # 显式声明归属命名空间
spec:
  containers:
    - name: nginx
      image: nginx
      resources:
        requests:      # 声明资源请求，配额校验以 requests 为准
          cpu: "100m"
          memory: "128Mi"
```

适合的场景是「这个文件只属于某个环境」，例如把整套环境的清单放在一个目录里统一 `kubectl apply -f ./env1/`，此时每个文件自带 Namespace 更清晰。

### 3.3 切换默认 Namespace（上下文方式）

频繁敲 `-n` 很烦，可以让**当前 kubeconfig 上下文**默认指向某个 Namespace：

```bash
# 查看当前上下文
kubectl config current-context

# 查看所有上下文及其默认命名空间
kubectl config get-contexts

# 把当前上下文的默认命名空间改成 quota-pod-example
kubectl config set-context --current --namespace=quota-pod-example

# 确认
kubectl config view --minify | grep namespace

# 恢复为 default
kubectl config set-context --current --namespace=default
```

注意：这只改本机 kubeconfig，不影响集群；`kubectl config set-context` 作用于 `--current` 指定的那个上下文，改完后所有不带 `-n` 的命令都默认落到该 Namespace。这是最容易「忘记自己身处哪个 Namespace」从而误删资源的地方——**执行删除类命令前，务必先 `kubectl config view --minify` 或显式加 `-n` 确认目标**。

### 3.4 创建、查看、删除 Namespace

```bash
# 命令行直接创建
kubectl create namespace quota-pod-example

# 用 YAML 创建（可同时带上标签）
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: quota-pod-example
  labels:
    env: demo
EOF

# 查看所有命名空间
kubectl get ns

# 查看详情
kubectl describe ns quota-pod-example

# 删除（级联删除其中所有资源，谨慎）
kubectl delete namespace quota-pod-example
```

### 3.5 配合 ResourceQuota 与 LimitRange

完整的「带配额命名空间」示例：

```bash
# 1. 创建命名空间
kubectl create namespace quota-pod-example

# 2. 创建 ResourceQuota，限制该命名空间的资源总量
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ResourceQuota
metadata:
  name: pod-demo-quota
  namespace: quota-pod-example
spec:
  hard:
    pods: "10"             # 最多 10 个 Pod
    requests.cpu: "1"      # 所有容器 requests.cpu 之和不超过 1 核
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
EOF

# 3. 在该命名空间内创建 Pod（原文示例）
kubectl create -f quota-pod.yaml --namespace=quota-pod-example

# 4. 查看配额使用情况
kubectl get resourcequota -n quota-pod-example
kubectl describe resourcequota pod-demo-quota -n quota-pod-example
```

如果 Pod 的 requests 超过了剩余配额，创建会被 apiserver **直接拒绝**（准入控制阶段），报错形如：

```text
Error from server (Forbidden): pods "quota-pod" is forbidden: exceeded quota: pod-demo-quota, requested: requests.cpu=2, used: requests.cpu=1, limited: requests.cpu=1
```

这正是 `quota-pod-example` 这类示例要演示的效果。

> 注意：ResourceQuota 一旦限制了 `requests.cpu`/`requests.memory`，该 Namespace 内**所有 Pod 都必须显式声明对应资源请求**，否则会因无法计算配额而被拒绝创建。这通常需要配合 LimitRange 提供默认值。

```text
一个 Pod 在 apiserver 准入阶段要过的三道「Namespace 级」关卡

  kubectl create -f pod.yaml -n pro
                │
                ▼
  ┌──────────────────────────────────────────────┐
  │ ① RBAC 授权        你是 alice，能在 pro 里     │
  │                    create pods 吗？           │  ✗ → Forbidden
  └──────────────────────┬───────────────────────┘
                         ▼
  ┌──────────────────────────────────────────────┐
  │ ② LimitRange       你没写 requests/limits？    │
  │    给默认值、限制单容器上下限                   │  ✗ → 超出单对象上下限
  └──────────────────────┬───────────────────────┘
                         ▼
  ┌──────────────────────────────────────────────┐
  │ ③ ResourceQuota     把这个 Pod 的 requests     │
  │    累加后，配额还够吗？                        │  ✗ → exceeded quota
  └──────────────────────┬───────────────────────┘
                         ▼
                    写入 etcd

  pro 命名空间当前：
    pods            3 / 10
    requests.cpu    0.8 / 1        ← 再来一个 0.5 核的 Pod 就会被拒
    limits.memory   1.2Gi / 2Gi
```

图解说明：

- 三道关卡都在**准入控制阶段**，被拒时 Pod 根本不会写入 etcd，也不会出现在 `kubectl get pods` 里，所以「找不到 Pod」很可能意味着它从没被创建过。
- 顺序有讲究：先看权限（能做什么），再看单对象规格（LimitRange），最后看总量（ResourceQuota）。
- **坑**：一旦配额限制了 `requests.cpu`，所有 Pod 都必须写 requests，否则 apiserver 算不出增量直接拒绝。配 LimitRange 给默认值是标准解法。
- 配额是**按 requests 算的，不是按实际使用量**，所以可能出现「配额满了但节点很闲」的情况——这时要调 requests 而不是加节点。

### 3.6 RBAC 与 Namespace

权限也是按 Namespace 授权的：

```bash
# 授予某用户在指定命名空间的编辑权限（RoleBinding 绑定到 Namespace）
kubectl create rolebinding dev-edit \
  --clusterrole=edit \
  --user=alice \
  --namespace=quota-pod-example

# 查看该命名空间内的角色绑定
kubectl get rolebinding -n quota-pod-example
```

配合 `kubectl auth can-i` 自查权限：

```bash
# 我能在该命名空间创建 Pod 吗？
kubectl auth can-i create pods --namespace=quota-pod-example

# 指定用户视角检查
kubectl auth can-i delete deployment --as=alice --namespace=quota-pod-example
```

## 4. 典型示例（含输出说明）

```bash
$ kubectl create namespace quota-pod-example
namespace/quota-pod-example created

$ kubectl get ns
NAME                  STATUS   AGE
default               Active   30d
kube-node-lease       Active   30d
kube-public           Active   30d
kube-system           Active   30d
quota-pod-example     Active   5s

$ kubectl create -f quota-pod.yaml --namespace=quota-pod-example
pod/quota-pod created

$ kubectl get pods -n quota-pod-example
NAME        READY   STATUS    RESTARTS   AGE
quota-pod   1/1     Running   0          8s

$ kubectl get pods            # 不带 -n，落到默认命名空间，看不到上面的 Pod
No resources found in default namespace.

$ kubectl describe ns quota-pod-example | head -20
Name:         quota-pod-example
Labels:       kubernetes.io/metadata.name=quota-pod-example
Annotations:  <none>
Status:       Active
No resource quota.
No LimitRange resource.
```

最后一段输出说明：新建的 Namespace 默认没有配额与限制，要靠 ResourceQuota / LimitRange 自行加上。

## 5. 常见问题与注意事项

**（1）忘了加 `-n`，操作落到了 `default`**
最典型的事故：删除命令没带 `-n`，删掉了 `default` 里的同名资源。防护措施：删除前先用 `kubectl get pods -n <目标ns>` 确认目标，或在 shell 里固定使用带 `-n` 的别名。

**（2）资源「找不到」其实是 Namespace 不对**
`Error from server (NotFound)` 出现时，先确认当前上下文与 Namespace（`kubectl config view --minify`），再用 `kubectl get pods -A | grep <名字>` 全集群搜索。

**（3）跨 Namespace 访问 Service 失败**
同 Namespace 用 `svc-name`，跨 Namespace 必须用 `<svc-name>.<namespace>` 或完整域名，且 NetworkPolicy 可能拦截流量。

**（4）删除 Namespace 卡在 Terminating**
通常是某个资源删不掉或 finalizer 未清理。排查 `kubectl get all,pvc,configmap -n <ns>`，不要盲目强删 namespace（强删不会级联清理已存在的资源，可能留下「无主资源」与云端存储泄漏）。

**（5）`metadata.namespace` 与 `--namespace` 冲突**
两者不一致时行为容易让人困惑。团队内建议统一约定：清单文件里不写 Namespace，全部由命令行/工具（如 Helm 的 `--namespace`、Kustomize 的 `namespace:` 字段）注入。

**（6）Namespace 不是安全边界**
它只提供命名、RBAC、配额的逻辑隔离，**不提供网络与节点级隔离**。多租户强隔离需求应考虑 NetworkPolicy、专用节点池（taint/toleration）、甚至独立集群。

**（7）命名规范**
Namespace 名必须是合法的 DNS 标签（小写字母、数字、连字符），最长 63 字符，且不能以连字符开头结尾。建议约定命名规范，例如 `<业务线>-<环境>`（`order-prod`、`order-test`），便于批量脚本与配额策略匹配。

**（8）版本差异**
内置 Namespace 的数量与名称（如 `kube-node-lease` 在较新版本才成为默认）、`kubernetes.io/metadata.name` 标签的自动添加（1.21+）等细节随版本变化，**以具体版本为准**。

## 6. 进阶：命名空间规划与治理

### 6.1 常见的划分维度

命名空间怎么切，取决于团队规模与业务复杂度，常见有三种思路：

- **按环境切**：`dev` / `test` / `staging` / `prod`。优点是权限与配额天然按环境区分，缺点是同一个业务的所有服务分散在多个 Namespace，跨环境对比麻烦；
- **按业务线切**：`order` / `pay` / `user`。优点是业务内聚、便于按业务授权，缺点是环境隔离要靠集群或标签来做；
- **按「业务-环境」组合切**：`order-prod` / `order-test`。这是多数中大型团队的选择，兼顾授权粒度与环境隔离。

无论选哪种，都应把命名规则写进团队规范，并让脚本、流水线、监控规则都基于同一套前缀匹配，避免出现「有人在 prod 里建了 dev 后缀的 Namespace」这类混乱。

```mermaid
flowchart TD
    A[怎么切 Namespace?] --> B{团队规模 / 业务复杂度}
    B -->|小团队, 单一业务| C[按环境切<br/>dev / test / prod]
    B -->|多业务线, 平台化| D{要不要同时按环境和业务授权?}
    D -->|授权粒度优先| E[按业务线切<br/>order / pay / user]
    D -->|兼顾两者| F["按『业务-环境』组合切<br/>order-dev / order-prod"]
    C --> C1[✓ 权限配额天然按环境分<br/>✗ 同一业务服务分散在多个 ns]
    E --> E1[✓ 业务内聚, 便于按业务授权<br/>✗ 环境隔离要靠集群或标签]
    F --> F1[✓ 授权粒度 + 环境隔离兼得<br/>✗ 数量多, 命名规范必须统一]
```

图解说明：

- 决策的第一问不是「切多细」，而是「**权限和配额要挂在哪一层**」——切法必须让 RBAC 和 ResourceQuota 有地方挂。
- 中大型团队的常见答案是「业务-环境」组合，因为这样既能按业务授权，也能给生产环境单独设更严的配额与审批。
- 切得太细的代价：同一个服务的配置、监控规则、告警要复制 N 份；切得太粗的代价：权限只能一刀切。
- 无论哪种，**命名必须能靠前缀批量匹配**（如 `<业务>-<环境>`），否则脚本和配额策略写不出来。

### 6.2 Namespace 与 Helm、Kustomize

日常发布常通过工具注入 Namespace，而不是手写在每个 YAML 里：

```bash
# Helm：安装时指定命名空间，并自动创建
helm install myapp ./chart --namespace pro --create-namespace

# Helm：升级时保持同一命名空间
helm upgrade myapp ./chart --namespace pro
```

Kustomize 则通过 `namespace:` 字段批量改写资源归属（写法随 kustomize 版本略有差异）：

```yaml
# kustomization.yaml
namespace: pro
resources:
  - deployment.yaml
  - service.yaml
```

这样做的好处是「环境差异集中在配置层」，同一份业务 YAML 可以在不同环境复用，只在 kustomization/helm values 里切换 Namespace 与参数。

### 6.3 跨 Namespace 的资源引用

需要特别注意几类「跨 Namespace 引用」的限制：

- **Service**：可以跨 Namespace 用 DNS 全名访问；
- **ConfigMap / Secret**：**不能跨 Namespace 直接引用**。Pod 只能挂载同 Namespace 下的 ConfigMap/Secret。如果多个 Namespace 需要共享配置，通常做法是复制一份，或用外部配置中心统一分发；
- **PVC / PV**：PVC 是 Namespace 级的，PV 是集群级的；一个 PV 一旦被某个 Namespace 的 PVC 绑定，就不能被另一个 Namespace 的 PVC 复用；
- **ServiceAccount**：也是 Namespace 级的，跨 Namespace 授权要在目标 Namespace 里分别建 RoleBinding。

「ConfigMap/Secret 不能跨 Namespace」是迁移或拆分命名空间时最容易踩的坑，拆分前要逐个检查依赖。

```text
        Namespace: pro                    Namespace: test
  ┌──────────────────────────┐      ┌──────────────────────────┐
  │  Pod (order)             │      │  Pod (order-test)        │
  │   │                      │      │   │                      │
  │   ├─► ConfigMap app-conf │  ✗   │   ├─► ConfigMap app-conf │  ← 必须各自建一份
  │   ├─► Secret  db-pass    │  ✗   │   ├─► Secret  db-pass    │  ← 必须各自建一份
  │   ├─► SA      order-sa   │  ✗   │   ├─► SA      order-sa   │  ← 各自建 + 各自 RoleBinding
  │   ├─► PVC     data-pvc ──┼──┐   │   └─► PVC     data-pvc2 ─┼──┐
  │   └─► Service order-svc  │  │   │                          │  │
  └──────────────────────────┘  │   └──────────────────────────┘  │
                                │                                 │
                     ┌──────────▼─────────────────────────────────▼──────┐
                     │  PV  pvc-1234（集群级，一经绑定就不能给另一个 ns 用）  │
                     └───────────────────────────────────────────────────┘

  跨 Namespace 唯一「天然可用」的是 Service，用完整域名：
     pro 的 Pod  ──►  curl http://order-svc.pro.svc.cluster.local:8080  ──►  test 的后端
     （前提：NetworkPolicy 没拦）
```

图解说明：

- 左边三条 `✗` 是**引用约束**（ConfigMap / Secret / ServiceAccount），不是网络问题——即使网络通，引用也建立不起来。
- 中间那条 Service 线是唯一天然跨 Namespace 的引用方式，靠的是 DNS 全名而不是对象引用。
- PV 一旦被 `pro` 的 PVC 绑定，`test` 的 PVC 就再也挂不上同一块盘，想共享数据只能换方案（共享存储卷、对象存储）。
- 这张图也解释了「迁移命名空间」为什么麻烦：不是搬个对象的事，而是要把它依赖的 ConfigMap/Secret/SA/PVC 全部重建一遍。

### 6.4 迁移命名空间

Kubernetes **没有提供「把资源移动到另一个 Namespace」的原生命令**。所谓迁移，本质是「在新 Namespace 重建」：

1. 导出原有资源清单：`kubectl get deploy,svc,cm -n old -o yaml > old.yaml`；
2. 去掉清单里的 `metadata.uid`、`resourceVersion`、`creationTimestamp`、`status` 等运行时字段；
3. 确认或改写 `metadata.namespace`；
4. 处理不能跨 Namespace 引用的依赖（ConfigMap/Secret/PVC 需一并重建，数据类的 PVC 还要做数据迁移）；
5. 在新 Namespace 创建：`kubectl apply -f old.yaml -n new`；
6. 验证业务后，再删除旧 Namespace 中的资源。

对有状态服务（数据库、消息队列），不建议用「删了重建」的方式迁移 Namespace，更稳妥的做法是先把它们留在原 Namespace，或整体规划时就把有状态组件单独放一个 Namespace。

### 6.5 Namespace 与网络策略

如前所述，Namespace 默认不隔离网络。要做隔离，需要 NetworkPolicy（**要求 CNI 插件支持**，否则写了也不生效）：

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-from-other-ns
  namespace: pro
spec:
  podSelector: {}               # 作用于该 Namespace 下所有 Pod
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector: {}       # 只允许同 Namespace 内的 Pod 访问
```

这条策略的语义是：默认拒绝来自其他 Namespace 的入向流量，只放行同 Namespace 内部互访。注意「默认拒绝」是 NetworkPolicy 的重要特性——一旦某个 Pod 被某条策略选中，它就只接受策略显式允许的流量，所以上线前务必评估影响面。

### 6.6 权限与配额的最佳实践

- 给每个 Namespace 配 **ResourceQuota**，限制 Pod 数量与 CPU/内存总量，防止单团队把集群吃满；
- 配 **LimitRange**，给未声明资源的 Pod 提供默认值，并限制单个容器的上限；
- 用 **RBAC** 最小权限授权：运维可写、研发只读或仅限特定资源，CI/CD 用专用 ServiceAccount；
- 定期用 `kubectl auth can-i --list --namespace=<ns>` 审计权限；
- 对 `default` Namespace 做「只读/禁止创建业务资源」的约束（可通过准入控制器或配额实现），减少误操作面。

### 6.7 命名空间相关的常见误区

最后把几个高频误区集中说明，方便快速自查：

- **「建了 Namespace 就隔离了」**：错。默认网络互通，需要 NetworkPolicy；节点资源也共享，需要配额；
- **「删 Namespace 等于删数据」**：不一定。删除 Namespace 会删其中的 PVC，但 PVC 绑定的 PV 是否删除取决于存储类的回收策略（Retain / Delete / Recycle）。用 Retain 的存储，底层磁盘可能还在，需要手工处理；用 Delete 的则会被一并删掉，**误删即数据丢失**；
- **「同名的资源在不同 Namespace 里互不影响」**：对 Namespace 级资源成立，但 Service 名字会影响 DNS，ConfigMap/Secret 名字也会出现在 Pod 的环境变量引用里，命名仍建议全局带业务前缀，避免跨 Namespace 排查时混淆；
- **「`default` Namespace 无所谓」**：它同样受 RBAC 与配额控制，且是最容易被误操作的地方，建议在生产集群里通过配额或准入控制限制业务资源进入 `default`。

## 7. 小结

- Namespace 是 K8s 的逻辑隔离单位，解决命名冲突、权限边界与资源配额问题；它不隔离网络与节点。
- 指定 Namespace 有三种方式：命令行 `--namespace/-n`、清单里的 `metadata.namespace`、kubeconfig 上下文默认 Namespace；优先级上命令行覆盖一切。
- 原文示例 `kubectl create -f quota-pod.yaml --namespace=quota-pod-example` 就是把 Pod 明确创建到带配额的命名空间，用于验证 ResourceQuota 的准入拦截。
- 生产实践：为每个业务/环境建独立 Namespace，配 ResourceQuota + LimitRange + RBAC，删除前确认 Namespace，跨 Namespace 访问用完整域名。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
