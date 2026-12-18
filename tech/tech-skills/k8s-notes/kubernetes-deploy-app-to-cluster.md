---
title: Kubernetes 部署应用到集群中
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# Kubernetes 部署应用到集群中

> **一句话**：部署应用 = 写一份 YAML 声明「我要几个副本」→ `kubectl apply` 提交 → 控制器、调度器、kubelet 各司其职把 Pod 拉起来，出问题就顺着这条链路往回找。

## 一、背景与整体流程

在 Kubernetes 里，"部署一个应用"并不是把 jar 包拷到机器上跑起来，而是**声明式**地告诉集群"我想要什么状态"，由集群自己想办法达成并保持这个状态。原始笔记的第一句话点明了核心：**Deployment 通过 label 关联起来 Pods**——Deployment 描述"我要几个副本、镜像是什么"，它用标签选择器找到并管理对应的 Pod，Pod 被删了会被自动补回来。

完整流程通常是这样的：

1. 写一份 YAML（Pod 或 Deployment），描述镜像、副本数、标签、端口等；
2. `kubectl apply -f app.yaml` 提交给 API Server；
3. 控制器（Deployment → ReplicaSet）创建 Pod；
4. 调度器（kube-scheduler）决定 Pod 去哪个节点；
5. 节点上的 kubelet 拉镜像、启动容器；
6. 配合 Service 提供稳定访问入口。

把上面 6 步展开成一次请求实际走的时序：

```mermaid
sequenceDiagram
    participant U as 你(kubectl)
    participant A as kube-apiserver
    participant E as etcd
    participant D as deployment-controller
    participant RS as replicaset-controller
    participant S as kube-scheduler
    participant K as kubelet(目标节点)
    participant RT as 容器运行时
    U->>A: kubectl apply -f app.yaml
    A->>A: 认证 → 授权 → 准入控制 → 字段校验
    A->>E: 写入 Deployment 对象
    D-->>A: watch 到新 Deployment
    D->>A: 创建 ReplicaSet（沿用 selector/template）
    RS-->>A: watch 到新 ReplicaSet
    RS->>A: 按 replicas 创建 Pod（此时 nodeName 为空）
    S-->>A: watch 到未调度 Pod
    S->>S: Filter 过滤节点 → Score 打分
    S->>A: Bind：写回 spec.nodeName
    K-->>A: watch 到"归我管的 Pod"
    K->>RT: CRI：拉镜像 → 创建容器 → 启动
    K->>K: CNI 配 IP、CSI 挂卷、执行探针
    K->>A: 上报 Pod Running / Ready
    A->>E: 持久化最新状态
```

图解说明：

- 全程**没有任何两个组件直接对话**，一切动作都是「写回 apiserver」或「watch apiserver 后写回」，这是 Kubernetes 的一致性设计。
- 排障可以按这条链分段切：**etcd 里有没有对象**（apiserver 层）→ **Pod 有没有 nodeName**（调度层）→ **kubelet 有没有拉起容器**（节点层）。
- 常见的三种"卡住"正好对应三段：YAML 写错卡在第一段（apiserver 直接报错），资源不足卡在调度（Pending），镜像/网络问题卡在 kubelet（ImagePullBackOff / CrashLoopBackOff）。
- 最后一步上报 Ready 之后，Service 的 Endpoints 才会把 Pod 加进去——没有就绪探针的话，容器一启动就会被认为可用。

## 二、核心概念

### 2.1 Pod 与 Deployment 的关系

- **Pod**：K8S 调度、管理的最小单位，一个 Pod 可以包含一个或多个容器，每个 Pod 有自己的虚拟 IP。
- **Deployment**：更上层的控制器，用来管理一组**无状态**的 Pod 副本，负责副本数维持、滚动更新、版本回滚。
- **ReplicaSet**：Deployment 背后实际维护副本数的对象，一次发布通常会产生一个新的 ReplicaSet，老的 ReplicaSet 保留若干个 revision 以便回滚。

Deployment 通过 `spec.selector.matchLabels` 找到 Pod，`spec.template.metadata.labels` 是给新建 Pod 打的标签，**两者必须完全一致**（所有标签都匹配才行），否则创建时会被校验拒绝。

```text
Deployment  test-k8s   (replicas: 2, strategy: RollingUpdate)
  │  selector.matchLabels: app=test-k8s
  │  template.metadata.labels: app=test-k8s   ← 必须与上面一致
  │
  ├─ ownerReferences ─► ReplicaSet  test-k8s-5f6b7c8d9   (rev 3, 副本 2)
  │                        │
  │                        ├─► Pod test-k8s-5f6b7c8d9-aaaaa   10.244.1.5   node1
  │                        └─► Pod test-k8s-5f6b7c8d9-bbbbb   10.244.2.7   node2
  │
  └─ ownerReferences ─► ReplicaSet  test-k8s-64d5f6b7c   (rev 2, 副本 0)  ← 历史版本，留作回滚

Service  test-k8s   (ClusterIP 10.96.10.20, port 8080 → targetPort 8080)
  │  selector: app=test-k8s     ← 只靠标签找 Pod，不持有任何 Pod
  └─► Endpoints: 10.244.1.5:8080, 10.244.2.7:8080
```

图解说明：

- **纵向是「拥有」**（`ownerReferences`）：删 Deployment 会级联删掉 ReplicaSet 和 Pod；删 Pod 会被 ReplicaSet 自动补回来。
- **横向是「引用」**：Service 与 Pod 之间没有隶属关系，只是标签匹配，所以 Service 可以指向别人建出来的 Pod。
- 副本数是 0 的老 ReplicaSet 依然保留（受 `revisionHistoryLimit` 控制，默认 10），`kubectl rollout undo` 回滚时就是把它重新扩起来。
- 最常见的错误是 selector 与 template labels 不一致：apiserver 会直接拒绝创建，或者选中了不该管的 Pod。

### 2.2 声明式与命令式

Kubernetes 支持两种操作方式：

- **命令式**：直接告诉集群"做什么"，如 `kubectl run`、`kubectl scale`、`kubectl set image`。适合临时验证、手工调试。
- **声明式**：提交 YAML，集群自动把实际状态调谐（reconcile）到期望状态，如 `kubectl apply -f app.yaml`。适合正式环境，因为 YAML 可以进版本库、可复现、可审计。

**最佳实践是生产环境一律用 YAML + `kubectl apply`**。

```text
命令式 —— 你指挥每一步，每一步都要你盯着
  你 ──► kubectl run          ──► 造出一个 Pod
  你 ──► kubectl scale 5      ──► 副本改成 5（YAML 里还是 2，两边不一致）
  你 ──► kubectl set image v2 ──► 镜像改成 v2（YAML 里还是 v1）
  ⚠ 现场 = 一堆改不回去的临时状态；换个人接手无法复现

声明式 —— 你只描述结果，控制器负责达成
  你 ──► app.yaml (replicas: 5, image: v2) ──► kubectl apply
                                                  │
                                                  ▼
                        apiserver 存下"期望状态" + last-applied 注解
                                                  │
                                                  ▼
                        控制器调谐：实际 ≠ 期望 → 自动改
  ✓ 集群状态 = YAML 内容，可复现、可评审、可回滚
```

图解说明：

- 命令式的问题不是"不能用"，而是**它改的是集群状态，不改 YAML**，很快 YAML 和集群就分叉了，没人知道线上到底跑的是什么。
- 声明式靠 `kubectl.kubernetes.io/last-applied-configuration` 注解记住上一次 apply 的内容，所以能正确删除你从 YAML 里移除的字段。
- 临时验证用命令式（`run` / `expose`）没问题，一旦要保留就补一份 YAML 进版本库。

### 2.3 apply / create / replace 三种写法的区别

| 写法 | 行为 | 适用 |
| --- | --- | --- |
| `kubectl create -f` | 只创建，对象已存在直接报错 | 一次性资源、想确保"不存在才建" |
| `kubectl apply -f` | 创建或更新，按差异合并，能删除 YAML 里删掉的字段 | **生产默认写法** |
| `kubectl replace -f` | 整体替换对象，YAML 里没写的字段会被清掉 | 需要严格以文件为准时 |
| `kubectl edit` | 打开编辑器改线上对象 | 临时救急，改完记得同步回 YAML |

图解说明：

- `replace` 最危险：它是「整个对象换掉」，YAML 里省略的字段（比如 env、volume）会直接消失。
- `apply` 的语义是「三方合并」，所以同一份文件反复执行结果稳定（幂等）。
- 任何 `edit` 之后的线上改动，都要手工回填到 YAML，否则下一次 `apply` 会把它覆盖掉。

## 三、部署应用：常用命令（原始笔记命令整理）

```bash
# 部署应用
kubectl apply -f app.yaml

# 查看 deployment
kubectl get deployment

# 查看 pod
kubectl get pod -o wide

# 查看 pod 详情
kubectl describe pod pod-name

# 查看 log
kubectl logs pod-name

# 进入 Pod 容器终端， -c container-name 可以指定进入哪个容器。
kubectl exec -it pod-name -- bash

# 伸缩扩展副本
kubectl scale deployment test-k8s --replicas=5

# 把集群内端口映射到节点
kubectl port-forward pod-name 8090:8080

# 查看历史
kubectl rollout history deployment test-k8s

# 回到上个版本
kubectl rollout undo deployment test-k8s

# 回到指定版本
kubectl rollout undo deployment test-k8s --to-revision=2

# 删除部署
kubectl delete deployment test-k8s
```

### 3.1 命令说明与输出解读

- `kubectl get deployment`：输出 NAME、READY（如 `2/2` 表示期望 2 个、就绪 2 个）、UP-TO-DATE、AVAILABLE、AGE。READY 不是满值说明有 Pod 还没起来或没通过就绪探针。
- `kubectl get pod -o wide`：比默认多出 IP、所在 NODE、镜像等列，排查"Pod 到底调度到哪台机器"时必备。
- `kubectl describe pod pod-name`：最全面的排查入口，能看到镜像、端口、环境变量、挂载、探针、**Events**（拉镜像失败、调度失败、探针失败都会在这里留下记录）。
- `kubectl logs pod-name`：看容器主进程输出；加 `-f` 实时跟随；加 `--previous` 看上一个已崩溃容器；多容器加 `-c`。
- `kubectl scale deployment test-k8s --replicas=5`：把副本数改成 5，这是**手动扩缩容**；生产中更常见的是配合 HPA（HorizontalPodAutoscaler）按 CPU/内存自动扩缩。
- `kubectl port-forward pod-name 8090:8080`：把 Pod 的 8080 映射到本机 8090，适合临时调试（也可写成 `kubectl port-forward deployment/test-k8s 8090:8080`）。
- `kubectl rollout history deployment test-k8s`：查看版本历史。注意 `--record` 已被标记为废弃（新版用 `kubectl apply --record` 或直接看 annotation），**具体行为以具体版本为准**。
- `kubectl rollout undo deployment test-k8s` / `--to-revision=2`：回滚到上一个或指定 revision。
- `kubectl delete deployment test-k8s`：删除 Deployment，**级联删除**它管理的 ReplicaSet 与 Pod。

### 3.2 更多命令（原始笔记"更多命令"部分）

```bash
# 查看全部
kubectl get all

# 重新部署
kubectl rollout restart deployment test-k8s

# 命令修改镜像，--record 表示把这个命令记录到操作历史中
kubectl set image deployment test-k8s test-k8s=ccr.ccs.tencentyun.com/k8s-tutorial/test-k8s:v2-with-error --record

# 暂停运行，暂停后，对 deployment 的修改不会立刻生效，恢复后才应用设置
kubectl rollout pause deployment test-k8s

# 恢复
kubectl rollout resume deployment test-k8s

# 输出到文件
kubectl get deployment test-k8s -o yaml >> app2.yaml

# 删除全部资源
kubectl delete all --all
```

说明：

- `kubectl get all` 只列出当前命名空间下的常用工作负载（Pod、Service、Deployment、ReplicaSet、StatefulSet、DaemonSet、Job 等），**不包括** ConfigMap、Secret、PVC 等对象。
- `kubectl rollout restart`：通过给 Pod 模板打时间戳注解来触发一次滚动重建，常用于让应用重新加载 ConfigMap/Secret。
- `kubectl set image deployment test-k8s test-k8s=...`：第一个 `test-k8s` 是 Deployment 名，第二个是**容器名**（不是 Pod 名），等号左边是容器名，右边是新镜像。笔记里特意用了带 `with-error` 的镜像，用来演示"发布一个坏版本后怎么回滚"。
- `kubectl rollout pause/resume`：`pause` 后多次修改不会触发发布，全部积累到 `resume` 时一次性生效，适合批量改多个字段。
- `kubectl get deployment test-k8s -o yaml >> app2.yaml`：导出当前对象的完整 YAML。注意导出内容会带 `status`、`resourceVersion`、`uid` 等运行时字段，直接 `apply` 回去通常没问题，但作为"从零重建"的模板建议清理掉这些字段。
- `kubectl delete all --all`：**危险操作**，会删除当前命名空间下 `all` 覆盖的所有对象，请务必确认命名空间后再执行。

## 四、部署应用 YAML 文件

### 4.1 直接命令运行（最快的验证方式）

```bash
kubectl run testapp --image=ccr.ccs.tencentyun.com/k8s-tutorial/test-k8s:v1
```

`kubectl run` 适合临时起一个 Pod 做验证。注意新版 kubectl 的 `run` 默认只创建 Pod，要生成 Deployment 需要显式加 `--generator`（该参数在较新版本中已被移除，**以具体版本为准**）。

### 4.2 Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  # 定义容器，可以多个
  containers:
    - name: test-k8s # 容器名字
      image: ccr.ccs.tencentyun.com/k8s-tutorial/test-k8s:v1 # 镜像
```

说明：直接创建裸 Pod 的场景很少，因为 Pod 一旦挂掉不会自动重建。裸 Pod 适合一次性任务、调试、临时验证。

### 4.3 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  # 部署名字
  name: test-k8s
spec:
  replicas: 2
  # 用来查找关联的 Pod，所有标签都匹配才行
  selector:
    matchLabels:
      app: test-k8s
  # 定义 Pod 相关数据
  template:
    metadata:
      labels:
        app: test-k8s
    spec:
      # 定义容器，可以多个
      containers:
        - name: test-k8s # 容器名字
          image: ccr.ccs.tencentyun.com/k8s-tutorial/test-k8s:v1 # 镜像
```

字段解读：

- `apiVersion: apps/v1` + `kind: Deployment`：Deployment 属于 `apps` 组；Pod 属于核心组，所以是 `v1`。
- `replicas: 2`：期望副本数。设置为 1 表示单实例，设置为 0 表示全部停掉但不删对象。
- `selector.matchLabels`：关联哪些 Pod，所有标签都匹配才行。**创建后一般不可修改**。
- `template`：Pod 模板，结构和 Pod 的 `metadata`/`spec` 完全一致。这里打的标签必须能被 `selector` 选中。
- `containers[].image`：镜像地址，一般写成 `仓库地址/项目/镜像名:标签`。**生产不要用 `latest`**，因为 `latest` 会让"哪个版本在跑"变得不可控，也不利于回滚。

### 4.4 常用的补充字段（工程实践）

实际生产中的 Deployment 还会包含：

```yaml
spec:
  strategy:
    type: RollingUpdate            # 滚动更新（默认）
    rollingUpdate:
      maxSurge: 1                  # 最多额外多出几个 Pod
      maxUnavailable: 0            # 最多允许多少个 Pod 不可用，0 表示先起后停
  template:
    spec:
      containers:
        - name: test-k8s
          image: ccr.ccs.tencentyun.com/k8s-tutorial/test-k8s:v1
          ports:
            - containerPort: 8080      # 声明端口（仅文档性质，真正监听由应用决定）
          resources:
            requests:                  # 调度时按这个预留资源
              cpu: 100m
              memory: 128Mi
            limits:                    # 上限，超出内存会被 OOMKill
              cpu: 500m
              memory: 256Mi
          readinessProbe:              # 就绪探针：不过就不进 Service Endpoints
            httpGet:
              path: /health
              port: 8080
          livenessProbe:               # 存活探针：不过就重启容器
            httpGet:
              path: /health
              port: 8080
          env:
            - name: LOG_LEVEL
              value: info
```

`maxUnavailable: 0` + `maxSurge: 1` 是实现"零停机发布"的经典组合：先起新 Pod，等它就绪后再停老 Pod。代价是需要额外的资源余量。

## 五、工作负载分类（原始笔记整理）

| 类型 | 适用场景 | 特点 |
| --- | --- | --- |
| **Deployment** | 无状态应用 | 所有 Pod 等价、可互相替代，任意重建不影响业务 |
| **StatefulSet** | 有状态应用，适合数据库这种类型 | 每个副本有稳定的网络标识与独立存储，按序启动/更新 |
| **DaemonSet** | 在每个节点上跑一个 Pod | 可以用来做节点监控、节点日志收集等 |
| **Job & CronJob** | 一次性 / 周期性任务 | Job 用来表达的是一次性的任务，而 CronJob 会根据其时间规划反复运行 |

补充理解：

- **Deployment** 是最常用的，绝大多数 Web 服务、RPC 服务都属于此类。
- **StatefulSet** 配合 Headless Service（`clusterIP: None`）使用，每个副本有固定域名（如 `mysql-0.mysql`）和独占的 PVC（由 `volumeClaimTemplates` 创建），适合 MySQL、Redis 集群、Kafka 等。
- **DaemonSet** 保证"每个节点恰好一个副本"，新节点加入集群时会自动补一个，因此常用于节点级基础设施：监控采集、日志收集、网络插件、存储插件。
- **Job** 负责"跑完就结束"的任务（`completions` 指定要成功几次，`parallelism` 指定并发度），**CronJob** 在此基础上按 cron 表达式定时创建 Job，用于备份、报表、对账等。

```mermaid
flowchart TD
    A[要托管的负载] --> B{需要稳定网络标识<br/>或独立持久卷?}
    B -->|是| C[StatefulSet]
    C --> C1[Pod 名固定: mysql-0/1/2<br/>配合 Headless Service 得到固定域名<br/>volumeClaimTemplates 每副本独占 PVC]
    B -->|否| D{是否每台节点都要有一份?}
    D -->|是| E[DaemonSet]
    E --> E1[新节点加入自动补一个<br/>副本数由节点决定, scale 无效]
    D -->|否| F{会自己跑完退出吗?}
    F -->|跑一次| G[Job<br/>completions/parallelism]
    F -->|定时| H[CronJob<br/>cron 表达式]
    F -->|长期服务| I[Deployment<br/>无状态, 副本等价可互换]
    I --> I1[滚动更新 + 回滚 + HPA]
```

图解说明：

- 四种工作负载的差别本质是**「副本之间是否等价」**：Deployment 的副本可以任意互换，StatefulSet 的不行（各有各的名和盘）。
- DaemonSet 不是「副本数固定」，而是「跟着节点走」，所以它天生适合做日志采集、监控代理、网络插件这类节点级基础设施。
- Job 的 Pod 结束后状态是 `Completed`，不配 `ttlSecondsAfterFinished` 就会一直堆在列表里。
- 选错控制器的典型后果：用 Deployment 跑数据库，重建后主机名和数据全变；用 StatefulSet 跑无状态服务，白白增加复杂度。

## 六、典型示例：一次完整的发布与回滚

```bash
# 1. 部署 v1
kubectl apply -f app.yaml
kubectl get deployment
kubectl get pod -o wide
# 观察 READY 变为 2/2

# 2. 扩容到 5 个副本
kubectl scale deployment test-k8s --replicas=5
kubectl get pod

# 3. 发布一个"有问题的" v2
kubectl set image deployment test-k8s test-k8s=ccr.ccs.tencentyun.com/k8s-tutorial/test-k8s:v2-with-error --record

# 4. 观察发布状态
kubectl rollout status deployment test-k8s
# 卡住或失败时，看 Pod 状态与日志
kubectl get pod
kubectl describe pod <异常pod名>
kubectl logs <异常pod名>

# 5. 查看历史并回滚
kubectl rollout history deployment test-k8s
kubectl rollout undo deployment test-k8s
# 或回到指定版本
kubectl rollout undo deployment test-k8s --to-revision=2

# 6. 清理
kubectl delete deployment test-k8s
```

`kubectl rollout status` 会阻塞直到发布完成或超时，是 CI/CD 里判断"发布是否成功"的标准手段。

## 七、进阶机制详解

### 7.1 标签与选择器

标签（label）是 Kubernetes 里最基础也是最重要的"关联机制"。Pod、Deployment、Service、ReplicaSet 之间全部靠标签建立关系：

```bash
# 给 Pod 打标签
kubectl label pod pod-name env=dev

# 查看带指定标签的 Pod
kubectl get pod -l app=test-k8s

# 查看 Pod 的标签
kubectl get pod --show-labels
```

Deployment 的 `selector.matchLabels` 是**所有标签都匹配才算**（AND 关系）；`matchExpressions` 可以表达更复杂的条件（`In` / `NotIn` / `Exists` / `DoesNotExist`）。在实践中，强烈建议每个应用使用一个**唯一且稳定**的标签（例如 `app: test-k8s`），避免使用 `env`、`version` 这类会变动的标签作为选择条件，否则滚动更新时可能出现"新旧版本互相选中"的混乱。

### 7.2 滚动更新的内部机制

执行 `kubectl apply` 或 `kubectl set image` 修改 Pod 模板时，Kubernetes 并不会直接改现有 Pod（Pod 的镜像字段是不可变的），而是：

1. Deployment 控制器发现模板变了，**创建一个新的 ReplicaSet**（对应新的模板）；
2. 按 `maxSurge` 逐步把新 ReplicaSet 扩容，同时把老 ReplicaSet 逐步缩容；
3. 每一步都等待新 Pod **Ready**（通过就绪探针）后才继续；
4. 老的 ReplicaSet 不会立刻删除，而是保留若干 revision 供回滚（`revisionHistoryLimit`，默认 10）。

因此，`kubectl rollout history` 看到的每个 revision，本质上就是一个 ReplicaSet。

```mermaid
sequenceDiagram
    participant U as 你
    participant D as Deployment 控制器
    participant OLD as 旧 RS (v1, 3 副本)
    participant NEW as 新 RS (v2, 0 副本)
    participant SVC as Service/Endpoints
    U->>D: set image / apply 新模板
    D->>NEW: 创建新 ReplicaSet（副本 0）
    Note over D: maxSurge=1 maxUnavailable=0
    D->>NEW: 扩容到 1 → 新 Pod 启动
    NEW-->>SVC: readinessProbe 通过 → 加入 Endpoints
    D->>OLD: 缩容到 2 → 老 Pod 优雅退出
    Note over SVC: 流量始终 ≥ 3 个可用副本
    D->>NEW: 扩容到 2 → Ready
    D->>OLD: 缩容到 1
    D->>NEW: 扩容到 3 → Ready
    D->>OLD: 缩容到 0（对象保留，供回滚）
```

图解说明：

- 关键是**先起后停**：新 Pod 必须先通过就绪探针进入 Endpoints，才允许停老 Pod，这样可用副本数不会掉到 0。
- `maxSurge` 决定"最多能多出来几个"，`maxUnavailable` 决定"最少能少几个"，`maxUnavailable: 0` + `maxSurge: 1` 就是零停机发布的经典组合，代价是需要额外资源余量。
- 老 ReplicaSet 缩到 0 但**对象不删**，这是回滚能力的物理基础；`revisionHistoryLimit`（默认 10）控制留几个。
- 如果没有就绪探针，"启动"就等于"可用"，流量会在应用还没初始化完时打进来，表现为发布期间大量 502。

回滚（`kubectl rollout undo`）走的是同一条路的反方向：

```text
当前:  RS(v2)=3   RS(v1)=0     ← revision 2
undo:  期望回到 revision 1
       ↓ 控制器把 RS(v1) 逐步扩到 3，RS(v2) 逐步缩到 0
结果:  RS(v1)=3   RS(v2)=0     ← v2 对象仍在，还能再 undo 回来
```

图解说明：

- 回滚不是"删掉新版本再装老版本"，而是**换主 ReplicaSet**，所以速度快、过程与正常发布完全一致（同样受 maxSurge/maxUnavailable 控制）。
- `--to-revision=N` 可以跳到任意保留着的版本，而不只是上一个。
- 如果 `revisionHistoryLimit: 0`，老 ReplicaSet 会被立刻删除，**回滚能力随之消失**。

### 7.3 apply 与 create 的区别

```bash
# 第一次创建；对象已存在会报错
kubectl create -f app.yaml

# 创建或更新；已存在则按差异更新
kubectl apply -f app.yaml
```

`apply` 是声明式的标准做法：它会记录"上一次 apply 的内容"（保存在 `kubectl.kubernetes.io/last-applied-configuration` 注解中），从而能正确删除你从 YAML 里移除的字段。`create` 只能创建，重复执行会失败。

删除也有两种方式：`kubectl delete -f app.yaml`（按文件删）或 `kubectl delete deployment test-k8s`（按名字删）。

### 7.4 探针（Probe）机制

Deployment 只负责"有几个 Pod"，但"这个 Pod 算不算可用"由探针决定：

| 探针 | 作用 | 失败后果 |
| --- | --- | --- |
| `startupProbe` | 应用启动慢时先等它起来 | 启动期内不执行其他探针 |
| `readinessProbe` | 是否可以接收流量 | 从 Service 的 Endpoints 中摘除，不重启容器 |
| `livenessProbe` | 是否还活着 | 重启容器 |

**就绪探针是零停机发布的关键**：没有它，滚动更新时新 Pod 一启动就被判定可用，流量立刻打进去，而应用可能还在初始化，导致大量 502。

```mermaid
stateDiagram-v2
    [*] --> ContainerCreating: kubelet 拉镜像建容器
    ContainerCreating --> Waiting: 容器已启动
    Waiting --> Starting: startupProbe 探测中
    Starting --> Running: startupProbe 通过
    Starting --> CrashLoop: startupProbe 一直失败 → 重启
    Running --> Ready: readinessProbe 通过 → 进 Endpoints 接流量
    Ready --> NotReady: readinessProbe 失败 → 摘出 Endpoints（不重启）
    NotReady --> Ready: 探测恢复
    Running --> Restarting: livenessProbe 失败 → 杀掉容器重启
    Restarting --> Running: 新容器启动
    Running --> Terminating: 删除/驱逐
    Terminating --> [*]: SIGTERM → 宽限期 → SIGKILL
```

图解说明：

- 三个探针**管的不是同一件事**：startup 管「等它起来」，readiness 管「能不能接流量」，liveness 管「要不要重启」。
- readiness 失败**不会重启容器**，只是从 Service 的 Endpoints 里摘出去，所以 `READY 0/1` 时 Pod 还在、进程还在，只是没流量。
- liveness 失败会直接重启容器，配置太敏感（阈值太低、间隔太短）会导致服务被误杀、陷入 CrashLoopBackOff。
- startupProbe 存在的意义是给启动慢的应用（JVM、大模型加载）留时间，避免 liveness 在它还没起来时就把它杀掉。

```text
一次滚动更新中「流量视图」的变化（有就绪探针 vs 没有）

有 readinessProbe：
  时间 ──────────────────────────────────────────────►
  老Pod  ████████████  ██████  ████                    （先减）
  新Pod  ░░░░░░░░░░░░░░░  ████████████████████████████
                 ↑ 探测通过才接流量
  可用副本数   3   3   3   3   3   3   （始终 ≥ 3）  ✅

没有 readinessProbe：
  老Pod  ████████████  ██████  ████
  新Pod  ██████  ████████████████████████████
               ↑ 容器一启动就被当成可用，但应用还在初始化
  结果：新 Pod 返回 502 / 连接被拒                       ❌
```

图解说明：

- 上面一行的关键在 `░` 那段：新 Pod 已经创建但**还没进 Endpoints**，此时没有流量打进去，所以服务一直完整。
- 下面一行的 `░` 被换成了 `█`：容器启动 = 可用，流量立刻进来，应用没准备好就报错。
- 这也是为什么「部署成功但用户报 502」的排查第一步是看 Pod 的 `READY` 列与 `kubectl describe` 里的探针事件。

### 7.5 配置与密钥注入

Deployment 的 Pod 模板里可以引用 ConfigMap 与 Secret：

```yaml
spec:
  containers:
    - name: test-k8s
      image: ccr.ccs.tencentyun.com/k8s-tutorial/test-k8s:v1
      envFrom:
        - configMapRef:
            name: test-k8s-config      # 整体注入为环境变量
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: test-k8s-secret
              key: password
      volumeMounts:
        - name: config-vol
          mountPath: /etc/app
  volumes:
    - name: config-vol
      configMap:
        name: test-k8s-config          # 以文件形式挂载
```

注意：环境变量方式注入的配置**不会自动热更新**，修改 ConfigMap 后需要 `kubectl rollout restart deployment test-k8s` 让 Pod 重建；文件挂载方式则会自动同步（存在延迟）。Secret 只是 base64 编码，不是加密，敏感数据应配合 RBAC 与加密存储能力保护。

### 7.6 命名空间与资源隔离

```bash
# 查看命名空间
kubectl get ns

# 在指定命名空间部署
kubectl apply -f app.yaml -n dev

# 切换默认命名空间
kubectl config set-context --current --namespace=dev
```

不同命名空间的对象相互隔离（但节点、网络是共享的）。多环境（dev / test / prod）可以用命名空间隔离，也可以用独立集群隔离，后者隔离性更强、成本更高。

### 7.7 自动扩缩容（HPA）

手工 `kubectl scale` 之外，Kubernetes 提供了 HPA：

```bash
# 按 CPU 使用率自动扩缩，副本数在 2 ~ 10 之间
kubectl autoscale deployment test-k8s --min=2 --max=10 --cpu-percent=70
```

前提是 Pod 必须配置 `resources.requests.cpu`，否则 HPA 算不出使用率（具体指标与行为以具体版本为准）。

## 八、常见问题与注意事项

1. **selector 与 template labels 不一致**：创建时报错，或者创建的 Pod 不被管理（孤儿 Pod）。务必保持一致。
2. **镜像拉取失败**（`ImagePullBackOff`）：镜像地址/标签写错、私有仓库没配 `imagePullSecrets`、节点连不上仓库。用 `kubectl describe pod` 看事件。
3. **`CrashLoopBackOff`**：容器启动后就退出。用 `kubectl logs pod --previous` 看上一次退出原因；常见原因是配置缺失、端口冲突、依赖不可用。
4. **`Pending`**：没有节点满足资源要求（CPU/内存不足）、节点亲和性不匹配、PVC 未就绪。
5. **不写资源 requests/limits**：调度会变得不可预测，还可能因为某个 Pod 吃满内存把整个节点拖垮。
6. **用 `latest` 标签**：无法确定实际运行版本，回滚失去意义。
7. **`kubectl delete all --all` 慎用**：会删除当前命名空间大量对象，且不可逆。
8. **发布不设就绪探针**：滚动更新时新 Pod 一启动就被认为可用，流量打进去可能 502。
9. **回滚依赖 revision 记录**：`revisionHistoryLimit`（默认 10）决定保留多少个历史版本，设置为 0 就无法回滚。
10. **直接改 YAML 后忘记 apply**：Kubernetes 不会自动感知文件变化，一切以 apply 的内容为准。
11. **多副本不等于高可用**：如果所有副本都被调度到同一节点，节点挂了就全挂。需要配合反亲和性（anti-affinity）或拓扑分布约束打散。

## 九、小结

- 部署应用的标准姿势是 **写 YAML → `kubectl apply -f`**；
- **Deployment 通过 label 关联 Pods**，负责副本维持、滚动更新、回滚；
- 日常排障四件套：`get pod -o wide`、`describe pod`、`logs`（必要时 `--previous`）、`exec -it`；
- 发布与回滚靠 `rollout history / undo / status / restart / pause / resume`；
- 工作负载按状态选择：Deployment（无状态）、StatefulSet（有状态）、DaemonSet（每节点一个）、Job/CronJob（任务）。

参考（笔记原始出处）：<https://k8s.easydoc.net/docs/dRiQjyTY/28366845/6GiNOzyZ/puf7fjYr>

> 说明：kubectl 参数（如 `--record`）、字段默认值可能随 Kubernetes 版本变化，**以具体版本官方文档与 `kubectl <命令> --help` 为准**。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
