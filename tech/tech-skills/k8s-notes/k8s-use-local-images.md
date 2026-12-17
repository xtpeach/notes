---
title: k8s使用本地镜像-不拉取远程镜像
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# k8s使用本地镜像-不拉取远程镜像

> **一句话**：镜像明明在本机却一直去远端拉，是因为没写 `imagePullPolicy` 而镜像又无 tag（等价 `latest`）时默认策略是 `Always`；显式设 `Never`（完全离线）或 `IfNotPresent`（本地优先），并确保镜像**以完全一致的名称存在于 Pod 所在节点的容器运行时里**。

k8s使用本地镜像-不拉取远程镜像

核心参数：`imagePullPolicy: Never`

## 零、先看图：kubelet 到底去不去拉镜像

### 0.1 拉取策略的判定流程

```mermaid
flowchart TD
    A[kubelet 准备启动容器] --> B{容器写了 imagePullPolicy 吗?}
    B -->|写了| C{取值是什么?}
    C -->|Always| D[去仓库检查/拉取最新镜像<br/>仓库没有 → ErrImagePull]
    C -->|IfNotPresent| E{本节点运行时里有这个镜像吗?}
    C -->|Never| F{本节点运行时里有这个镜像吗?}
    E -->|有| G[直接用本地镜像]
    E -->|没有| D
    F -->|有| G
    F -->|没有| H[不访问仓库<br/>直接失败 ErrImageNeverPull]
    B -->|没写| I{镜像 tag 是什么?}
    I -->|无 tag 或 latest| J[默认 Always<br/>→ 每次都去远端拉]
    I -->|其他具体 tag| K[默认 IfNotPresent<br/>→ 本地有就用]
    J --> D
    K --> E
    D --> L{拉取失败}
    L -->|凭据问题| M[401/403 no pull access<br/>检查 imagePullSecrets]
    L -->|仓库无此镜像| N[ErrImagePull → 重试退避<br/>最终 ImagePullBackOff]
    L -->|网络不通| O[超时 / DNS 失败]
    G --> P[容器启动成功 Running]
    H --> Q[BackOff 重试直到镜像被放进来]
```

图解说明：

- 整张图最关键的是右侧「**没写 imagePullPolicy**」分支：无 tag 或 `latest` → 默认 `Always`；其他 tag → 默认 `IfNotPresent`。原问题的根因就在这里——`image: myweb-image` 无 tag，等价 `myweb-image:latest`，于是每次都去远端。
- `Never` 与 `IfNotPresent` 的差别只在"本地没有时怎么办"：`Never` 直接失败（`ErrImageNeverPull`），`IfNotPresent` 才去仓库拉。
- `Never` 完全不访问仓库，所以**不需要 `imagePullSecrets`**；反之配了 `Always` 而仓库要认证时，错误会变成 `401/403` 或 `no pull access`。
- 拉取失败后会进入**退避重试**（BackOff），最终状态显示为 `ImagePullBackOff`，用 `kubectl describe pod` 看 Events 才是定位关键。

### 0.2 三种策略的语义对照

| 维度 | `Always` | `IfNotPresent` | `Never` |
| --- | --- | --- | --- |
| 是否访问仓库 | 每次启动都访问 | 本地没有才访问 | **从不访问** |
| 本地有镜像时 | 仍去仓库检查 | 直接用本地 | 直接用本地 |
| 本地没有时 | 去拉 | 去拉 | 启动失败（`ErrImageNeverPull`） |
| 默认适用 tag | 无 tag / `latest` | 其他具体 tag | 需显式指定 |
| 需要 imagePullSecrets | 需要（仓库要认证时） | 需要（要回退拉取时） | 不需要 |
| 典型场景 | 想要始终拿最新构建 | 生产常规（配合私有仓库） | 离线环境、本地调试 |
| 主要风险 | 每次重启都拉，行为不可预期 | 节点缓存过期后会重新拉 | 镜像被 GC 回收后重建即失败 |

图解说明（读表要点）：

- `Always` 配 `latest` 是最常见的组合，也是最容易出"我明明改了镜像为什么没生效"和"每次重启都拉取很慢"的组合。
- `Never` 的唯一风险是**镜像被 kubelet 垃圾回收**（受 `imageGCHighThresholdPercent` / `imageGCLowThresholdPercent` 控制），之后 Pod 重建会突然失败。
- 策略是**容器级**字段（写在 `spec.containers[]` 下），写到 Pod 的 `spec` 下会被 API Server 拒绝。
- 策略与**节点**绑定：K8s 没有跨节点的镜像共享机制，镜像必须存在于 Pod 实际调度到的那个节点上。

### 0.3 ImagePullBackOff 排查决策树

```mermaid
flowchart TD
    A[Pod 状态 ErrImagePull / ImagePullBackOff] --> B[kubectl describe pod 看 Events]
    B --> C{报错原文是什么?}
    C -->|no pull access / 401 / 403| D[凭据问题<br/>检查 imagePullSecrets 与仓库账号]
    C -->|manifest unknown / not found| E[仓库里没这个镜像名或 tag<br/>核对名称、tag、域名部分]
    C -->|dial tcp / i/o timeout| F[网络问题<br/>节点能否访问仓库]
    C -->|ErrImageNeverPull| G[策略是 Never 但节点没镜像]
    D --> H[修正后 kubectl delete pod 重建]
    E --> H
    F --> H
    G --> I[确认 Pod 落在哪个节点<br/>describe 里的 Node 字段]
    I --> J{镜像真的进了那个节点吗?}
    J -->|不确定| K[crictl images 查节点实际镜像<br/>这才是 kubelet 可见的视图]
    J -->|用了 docker load| L[运行时不是 docker<br/>改用 ctr -n k8s.io images import]
    K --> M{名称与 tag 完全一致吗?}
    M -->|不一致| N[重新打 tag 或改 yaml]
    M -->|一致| O[检查镜像是否被 GC 回收]
    L --> M
    N --> H
    O --> P[重新导入镜像或改用私有仓库]
```

图解说明：

- 第一步永远是 **`kubectl describe pod` 看 Events**：不同根因（凭据/不存在/网络/Never）的报错原文完全不同，盲目改配置只会越试越乱。
- `ErrImageNeverPull` 是 `Never` 策略下的专属错误，它说明策略生效了、但节点上没有这个镜像——这时问题在"镜像分发"而不在"策略"。
- **`crictl images` 是唯一可靠的确认手段**：它走 CRI，反映 kubelet 实际可见的镜像；`docker images` 在 containerd 运行时下看不到 kubelet 用的镜像。
- 多节点集群里"时好时坏"的典型原因是 Pod 被调度到了没有镜像的节点，用 `describe` 里的 `Node:` 字段确认落点。

### 0.4 镜像到底进了哪个运行时

```text
构建机（Docker）
    docker build -t myweb-image:v1 .
    docker save -o myweb-image.tar myweb-image:v1
            │
            │  scp / 共享存储
            ▼
节点（containerd，K8s 1.24+ 常见）
    ┌───────────────────────────────┬────────────────────────────────┐
    │ docker 守护进程                │ containerd（k8s.io 命名空间）   │
    │ docker load -i myweb-image.tar│ ctr -n k8s.io images import tar│
    │        ↓                      │        ↓                       │
    │ docker images 能看到 ✓        │ ctr -n k8s.io images ls ✓      │
    │ kubelet 看不到 ✗              │ kubelet 能看到 ✓               │
    └───────────────────────────────┴────────────────────────────────┘
                                            │
                                            ▼
                              crictl images | grep myweb-image
                              （走 CRI，是 kubelet 实际可见的视图）

命名空间要点：
    containerd 里的镜像按 namespace 隔离，kubelet 用的是 k8s.io
    忘记加 -n k8s.io → 镜像导入了默认命名空间 → K8s 依然 ErrImageNeverPull
```

图解说明：

- K8s 1.24 起已移除 dockershim，kubelet 通过 CRI 与 containerd / CRI-O 通信；`docker build` / `docker load` 操作的是 Docker 守护进程，**不等于** containerd 里的镜像。
- 图里左右两栏的区别就是"镜像进了 Docker 但 K8s 仍报 `ErrImageNeverPull`"这个常见误区的全部原因。
- `ctr` 命令必须带 `-n k8s.io`，否则镜像会进默认命名空间，kubelet 一样看不到。
- 验证一律用 `crictl images`，它走 CRI 协议，看到的就是 kubelet 看到的。

## 一、背景

在机器上使用 Dockerfile 打包了自己的镜像，但是没有 push 到仓库里，想本地直接通过 K8s 测试一下，但是通过 yaml 文件创建 rc 后，一直显示镜像拉取错误。从 `describe` 的信息看，k8s 一直从远端拉取。

```bash
# 复现问题的典型排查过程
kubectl get rc                      # 查看 ReplicationController
kubectl get pods                    # 查看 Pod 状态，常见为 ErrImagePull / ImagePullBackOff
kubectl describe pod <pod-name>     # 看 Events，提示 Failed to pull image
```

`describe` 的 Events 里通常能看到类似信息：

```text
Events:
  Type     Reason     Age   From               Message
  ----     ------     ----  ----               -------
  Normal   Pulling    20s   kubelet            Pulling image "myweb-image"
  Warning  Failed     18s   kubelet            Failed to pull image "myweb-image": rpc error: ... no pull access
  Warning  ErrImagePull 18s  kubelet            Error: ErrImagePull
  Normal   BackOff    5s    kubelet            Back-off pulling image "myweb-image"
```

也就是说：镜像明明就在本机，kubelet 却仍然去远端仓库找。

## 二、核心概念：imagePullPolicy 是什么

`imagePullPolicy` 是**容器级别**的字段（写在 `spec.containers[]` 下，不是 Pod 级别），它决定 kubelet 在**启动容器时**是否要去镜像仓库拉取镜像。取值有三个：

| 取值 | 行为 |
| --- | --- |
| `Always` | 每次启动容器都去仓库检查/拉取最新镜像 |
| `IfNotPresent` | 本地（该节点）已有该镜像则直接使用，没有才去拉取 |
| `Never` | 永远不拉取，只用本地已有的镜像；本地没有则启动失败 |

### 2.1 默认值规则（非常重要）

**没有显式写 `imagePullPolicy` 时，kubelet 会按镜像 tag 自动推断默认值：**

- 镜像**没有写 tag**，或者 tag 是 **`latest`** → 默认 `Always`；
- 镜像写了**其他具体 tag**（如 `v1.0`、`1.20`） → 默认 `IfNotPresent`。

这正是原文问题的成因：示例里写的是 `image: myweb-image`，**没有 tag**，等价于 `myweb-image:latest`，于是默认策略就是 `Always`，kubelet 每次都去远端拉取，而远端根本没有这个镜像。

### 2.2 关键细节

1. **该字段只影响"启动容器时"的拉取行为**，不影响运行中的容器。
2. **策略与"节点本地镜像缓存"绑定**：K8s 没有跨节点的镜像共享机制，镜像必须存在于 Pod 实际被调度到的那个节点上。
3. **Pod 模板变更需要重建 Pod 才生效**：`imagePullPolicy` 属于 PodSpec，对 Deployment/RC 而言改的是模板，会滚动创建新 Pod。
4. **kubelet 会做镜像垃圾回收**：长期未被使用的镜像可能被 kubelet 的镜像 GC 回收（受 `imageGCHighThresholdPercent` / `imageGCLowThresholdPercent` 等参数控制）。如果之后 Pod 重启，而镜像已被回收，`Never` 就会失败并报 `ErrImageNeverPull`。
5. **容器运行时不是 Docker**：K8s 1.24 起已移除 dockershim，kubelet 通过 CRI 与 containerd / CRI-O 通信。`docker build` / `docker load` 操作的是 Docker 守护进程，**不等于** containerd 里的镜像。

## 三、解决方案

实际上，K8s 默认会从远端拉取镜像，其配置参数 `imagePullPolicy` 为 `Always`。所以，如果 yaml 文件中没有定义那就是使用默认的，因此我们可以通过将该参数显式设置为 `Never` 或者 `IfNotPresent`，K8s 就会从本地拉取镜像了。

### 3.1 最小示例（保留原文写法）

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myweb
spec:
  containers:
  - name: myweb
    image: myweb-image        # 无 tag，等价于 myweb-image:latest
    imagePullPolicy: Never    # 关键：强制只用本地镜像
```

> 提示：更稳妥的写法是**给镜像打一个明确的 tag**，例如 `image: myweb-image:v1`。这样即使漏写 `imagePullPolicy`，默认也会是 `IfNotPresent` 而不是 `Always`，问题不会再次出现。

```bash
# 打 tag 的习惯
docker build -t myweb-image:v1 .
```

### 3.2 IfNotPresent 的写法

```yaml
containers:
- name: myweb
  image: myweb-image:v1
  imagePullPolicy: IfNotPresent   # 本地有就用，没有才去仓库拉
```

`IfNotPresent` 更适合"本地有就用本地、没有就回退到仓库"的混合场景；`Never` 则适合**完全离线**、明确要求不访问任何仓库的场景（例如安全隔离环境、避免访问外网）。

## 四、典型示例：把本地镜像真正放进节点

只写 `imagePullPolicy: Never` 还不够，镜像必须确实存在于**目标节点**的容器运行时里。

### 4.1 单节点 / Docker 运行时

```bash
# 构建镜像（宿主机 Docker）
docker build -t myweb-image:v1 .

# 确认本地已有该镜像
docker images | grep myweb-image

# 启动 Pod
kubectl apply -f pod.yaml

# 观察是否变为 Running
kubectl get pods -w
```

如果输出是 `Running`，说明 `Never` 生效；如果仍是 `ErrImageNeverPull`，说明**节点上没有这个镜像**（或 tag 写错了）。

### 4.2 containerd 运行时（1.24+ 常见）

镜像必须导入到 **containerd 的 `k8s.io` 命名空间**：

```bash
# 1. 在构建机导出为 tar
docker save -o myweb-image.tar myweb-image:v1

# 2. 拷贝到每个节点后导入 containerd
ctr -n k8s.io images import myweb-image.tar

# 3. 确认导入成功
ctr -n k8s.io images ls | grep myweb-image

# 也可以用 crictl（它走 CRI，能看到 kubelet 实际可见的镜像）
crictl images | grep myweb-image
```

常见误区：执行了 `docker load -i myweb-image.tar`，但节点用的是 containerd，结果 K8s 依然报 `ErrImageNeverPull`——因为镜像进了 Docker 而非 containerd。**用 `crictl images` 确认才是可靠的**。

### 4.3 kind / minikube 等本地集群

```bash
# kind：把本机 Docker 镜像加载进集群节点
kind load docker-image myweb-image:v1 --name my-cluster

# minikube（较新版本）
minikube image load myweb-image:v1
```

具体子命令与参数随工具版本变化，以对应版本文档为准。

### 4.4 多节点集群：固定调度 + 批量分发

```yaml
spec:
  nodeSelector:
    kubernetes.io/hostname: node-1     # 只调度到已导入镜像的节点
  containers:
  - name: myweb
    image: myweb-image:v1
    imagePullPolicy: Never
```

- 做法 A：给每个节点都导入镜像（脚本批量 `scp` + `ctr import`）；
- 做法 B：用 `nodeSelector` / `nodeAffinity` 把 Pod 钉在已导入镜像的节点上；
- 做法 C：临时用 DaemonSet 类型的 Job 在每个节点上导入（依赖 hostPath 挂载 tar 包，实现较复杂，仅作思路）。

### 4.5 更工程化的替代方案：本地私有仓库

`Never` 只适合调试。生产上推荐把镜像推到私有仓库，再配合拉取策略与凭据：

```bash
# 启动一个本地 registry（示例）
docker run -d -p 5000:5000 --name registry registry:2

# 打标签并推送
docker tag myweb-image:v1 192.168.1.10:5000/myweb-image:v1
docker push 192.168.1.10:5000/myweb-image:v1
```

```yaml
containers:
- name: myweb
  image: 192.168.1.10:5000/myweb-image:v1
  imagePullPolicy: IfNotPresent   # 节点拉过一次后不再重复拉
```

私有仓库需要处理 HTTP 仓库的 `insecure-registries` 配置以及 `imagePullSecrets`，具体配置方式以所用容器运行时与集群版本为准。

## 五、常见问题与注意事项

1. **`imagePullPolicy` 写在错误层级**。它是 `containers[]` 的字段，写到 Pod 的 `spec` 下会直接被 API Server 拒绝（严格模式下报未知字段）。
2. **镜像名 / tag 不一致**。容器运行时里的镜像名必须与 yaml 中**完全一致**（含 tag、域名部分）。用 `crictl images` 对照检查。
3. **`Never` + 镜像不存在 → `ErrImageNeverPull`**，会一直重试并进入 BackOff。用 `kubectl describe pod` 看 Events 确认。
4. **镜像被 GC 回收**：Pod 长期不重建、镜像长期未使用，可能被 kubelet 回收，之后重建时 `Never` 会失败。调试场景影响不大，长期使用请改用私有仓库。
5. **多节点导致"时好时坏"**：Pod 被调度到没有镜像的节点就失败。注意看 `kubectl describe pod` 里的 `Node:` 字段确认落点。
6. **imagePullSecrets 与 `Never` 无关**：`Never` 不会访问仓库，因此不需要凭据；反之如果配了 `Always` 但仓库需要认证，错误会变成 `401/403` 或 `no pull access`。
7. **不要把 `latest` 当正式 tag**：`latest` 会被反复覆盖，且默认 `Always` 会导致每次重启都去拉取，行为不可预期。
8. **RC（ReplicationController）已过时**：原文用 rc 举例，新版本集群应使用 Deployment（`apps/v1`）；`kubectl get rc` 在新版 kubectl 中已不可用。

## 六、小结

- `imagePullPolicy` 取值 `Always` / `IfNotPresent` / `Never`，是**容器级**字段。
- **未显式指定时**：镜像无 tag 或 tag 为 `latest` → 默认 `Always`；其他 tag → 默认 `IfNotPresent`。原问题的根因就是用了无 tag 的 `myweb-image`。
- 想让 K8s 只用本地镜像，显式设置 `imagePullPolicy: Never`（完全离线）或 `IfNotPresent`（本地优先），同时确保镜像**以一致的名称存在于 Pod 所在节点的容器运行时**中（containerd 用 `ctr -n k8s.io images import` 或 `crictl` 验证）。
- 多节点集群要么批量分发镜像，要么用 `nodeSelector` / 亲和性固定节点；生产环境建议改用私有仓库 + `IfNotPresent`。
- 调试三板斧：`kubectl get pods`、`kubectl describe pod`（看 Events）、`crictl images`（看节点实际镜像）。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
- [k8s部署nginx自动更新域名及解除后端依赖](k8s-nginx-domain-auto-update.md)
