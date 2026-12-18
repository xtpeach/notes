---
title: K8s创建pod yaml文件详解
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# K8s创建pod yaml文件详解

K8s创建pod yaml文件详解

> **一句话**：Pod YAML = `apiVersion` + `kind` + `metadata` + `spec` 四段，真正的内容几乎都在 `spec.containers[]` 里；不确定字段时永远以本集群的 `kubectl explain` 为准。

> 本篇整理自一份逐字段带注释的 Pod YAML 笔记。原文的字段、取值与注释全部保留；对于原文注释中**不准确**的地方，在对应小节用「勘误」标出，并给出正确说明。

## 一、背景：为什么要逐字段理解 Pod YAML

Pod 是 Kubernetes 里**最小的调度与部署单元**。日常写 Deployment、StatefulSet、Job、DaemonSet 时，本质都是在它们的模板里写一份 PodSpec。所以：

- Pod YAML 的字段是所有工作负载的公共基础；
- 字段名、层级、取值写错，轻则被 API Server 拒绝，重则 Pod 起来了但行为不符预期（反复重启、探针误杀、端口不通）；
- 集群升级后部分字段会废弃或新增，**具体字段以目标集群版本为准**。

最权威的查字段方式不是搜索引擎，而是：

```bash
# 查看 Pod 顶层字段
kubectl explain pod

# 逐层展开
kubectl explain pod.spec
kubectl explain pod.spec.containers
kubectl explain pod.spec.containers.livenessProbe
kubectl explain pod.spec.containers.resources.requests

# 列出某个对象的所有字段（树形）
kubectl explain pod --recursive | head -200
```

`kubectl explain` 读的是**当前集群**的 OpenAPI 定义，因此永远与集群版本一致，优先于任何笔记。

```text
Pod YAML 字段结构树（缩进层级 = 字段归属关系）

apiVersion: v1                      ← 核心组固定 v1
kind: Pod
metadata:                           ← 「是谁」
  name:                             ← 同 namespace 内唯一，DNS-1123 标签
  namespace:                        ← 省略则用当前上下文
  labels: {k: v}                    ← map，可被 selector 选中
  annotations: {k: v}               ← map，不参与选择（原文写成 list 是错的）
spec:                               ← 「要什么」
  restartPolicy: Always|OnFailure|Never      ← Pod 级，不是容器级
  nodeSelector: {zone: node1}                ← 最简单的节点约束
  containers:                               ← 列表，可多个
  - name:                                   ← Pod 内唯一
    image:                                  ← 不写 tag 等价 latest
    imagePullPolicy: Always|Never|IfNotPresent
    command: [...]                          ← 覆盖 ENTRYPOINT
    args: [...]                             ← 覆盖 CMD，$(VAR) 由 env 展开
    env:
    - name: / value: / valueFrom:
    resources:
      requests: {cpu:, memory:}             ← 调度依据 + 保证量
      limits:   {cpu:, memory:}             ← 硬上限，超内存 OOMKill
    ports:
    - containerPort: / name: / protocol:    ← 声明性，不自动暴露
    livenessProbe / readinessProbe / startupProbe
    lifecycle: {postStart:, preStop:}
    volumeMounts:
    - name: / mountPath: / readOnly:
  volumes:                                  ← 列表，与 volumeMounts[].name 对应
  - name:
    hostPath: / emptyDir: / configMap: / secret: / persistentVolumeClaim:
```

图解说明：

- 读 YAML 的关键是**看缩进层级**：`imagePullPolicy`、`resources`、`ports`、探针都在**容器**层级，与 `name`、`image` 同级，而不是 `spec` 层级。
- `metadata` 回答「这个对象是谁」，`spec` 回答「我要集群把它变成什么样」，两者职责完全不同。
- `volumes` 声明卷、`volumeMounts` 把卷挂进容器，两边靠 `name` 关联——名字对不上，Pod 会一直卡在 `ContainerCreating`。

```mermaid
flowchart TD
    POD[Pod<br/>最小调度单元<br/>共享网络命名空间与存储卷] --> C1[容器 web04-pod<br/>image: httpd:2.4]
    POD --> C2["容器 sidecar（可选）<br/>日志/代理/适配器"]
    POD --> NET[Pod IP<br/>容器间用 localhost 互访]
    POD --> VOL["volumes<br/>emptyDir / hostPath / PVC"]
    VOL -->|volumeMounts| C1
    VOL -->|volumeMounts| C2
    C1 --> P1[livenessProbe → 失败重启容器]
    C1 --> P2[readinessProbe → 失败摘 Endpoints]
    C1 --> P3[startupProbe → 保护慢启动]
    C1 --> LC[lifecycle: postStart / preStop]
    POD --> RP[restartPolicy<br/>Pod 级，kubelet 执行]
```

图解说明：

- 一个 Pod 是「一组共享网络与存储的容器」，它们共用一个 Pod IP，彼此用 `localhost` 通信，这是 sidecar 模式的基础。
- 探针是**容器级**的，但 `restartPolicy` 是 **Pod 级**的：探针失败只重启那个容器，Pod 本身不会换 IP。
- 卷先在 `spec.volumes` 声明，再由各容器按 `name` 挂载到不同 `mountPath`，同一个卷可以被多个容器共享。

## 二、原始带注释 YAML（保留原文）

```yaml
apiVersion: v1 #指定api版本，此值必须在kubectl apiversion中
kind: Pod #指定创建资源的角色/类型
metadata: #资源的元数据/属性
  name: web04-pod #资源的名字，在同一个namespace中必须唯一
  labels: #设定资源的标签，详情请见http://blog.csdn.net/liyingke112/article/details/77482384
    k8s-app: apache
    version: v1
    kubernetes.io/cluster-service: "true"
  annotations:            #自定义注解列表
  - name: String        #自定义注解名字
spec:#specification of the resource content 指定该资源的内容
  restartPolicy: Always #表明该容器一直运行，默认k8s的策略，在此容器退出后，会立即创建一个相同的容器
  nodeSelector:     #节点选择，先给主机打标签kubectl label nodes kube-node1 zone=node1
    zone: node1
  containers:
  - name: web04-pod #容器的名字
    image: web:apache #容器使用的镜像地址
    imagePullPolicy: Never #三个选择Always、Never、IfNotPresent，每次启动时检查和更新（从registery）images的策略，
    # Always，每次都检查
    # Never，每次都不检查（不管本地是否有）
    # IfNotPresent，如果本地有就不检查，如果没有就拉取
    command: ['sh'] #启动容器的运行命令，将覆盖容器中的Entrypoint,对应Dockefile中的ENTRYPOINT
    args: ["$(str)"] #启动容器的命令参数，对应Dockerfile中CMD参数
    env: #指定容器中的环境变量
    - name: str #变量的名字
      value: "/etc/run.sh" #变量的值
    resources: #资源管理，请求请见http://blog.csdn.net/liyingke112/article/details/77452630
      requests: #容器运行时，最低资源需求，也就是说最少需要多少资源容器才能正常运行
        cpu: 0.1 #CPU资源（核数），两种方式，浮点数或者是整数+m，0.1=100m，最少值为0.001核（1m）
        memory: 32Mi #内存使用量
      limits: #资源限制
        cpu: 0.5
        memory: 32Mi
    ports:
    - containerPort: 80 #容器开发对外的端口
      name: httpd  #名称
      protocol: TCP
    livenessProbe: #pod内容器健康检查的设置，详情请见http://blog.csdn.net/liyingke112/article/details/77531584
      httpGet: #通过httpget检查健康，返回200-399之间，则认为容器正常
        path: / #URI地址
        port: 80
        #host: 127.0.0.1 #主机地址
        scheme: HTTP
      initialDelaySeconds: 180 #表明第一次检测在容器启动后多长时间后开始
      timeoutSeconds: 5 #检测的超时时间
      periodSeconds: 15  #检查间隔时间
      #也可以用这种方法
      #exec: 执行命令的方法进行监测，如果其退出码不为0，则认为容器正常
      #  command:
      #    - cat
      #    - /tmp/health
      #也可以用这种方法
      #tcpSocket: //通过tcpSocket检查健康
      #  port: number
    lifecycle: #生命周期管理
      postStart: #容器运行之前运行的任务
        exec:
          command:
          - 'sh'
          - 'yum upgrade -y'
      preStop:#容器关闭之前运行的任务
        exec:
          command: ['service httpd stop']
    volumeMounts:  #详情请见http://blog.csdn.net/liyingke112/article/details/76577520
    - name: volume #挂载设备的名字，与volumes[*].name 需要对应
      mountPath: /data #挂载到容器的某个路径下
      readOnly: True
  volumes: #定义一组挂载设备
  - name: volume #定义一个挂载设备的名字
    #meptyDir: {}
    hostPath:
      path: /opt #挂载设备类型为hostPath，路径为宿主机下的/opt,这里设备类型支持很多种
```

## 三、逐字段详解

### 3.1 顶层四段

| 字段 | 说明 |
| --- | --- |
| `apiVersion` | 资源所属的 API Group 版本。Pod 属于核心组，固定为 `v1`。可用 `kubectl api-versions` 查当前集群支持的版本（勘误：原文写作 `kubectl apiversion`，正确命令是 `kubectl api-versions`） |
| `kind` | 资源类型，如 `Pod`、`Service`、`Deployment`。同一份 YAML 里可用 `---` 分隔多个对象 |
| `metadata` | 元数据：名称、命名空间、标签、注解等 |
| `spec` | 期望状态，资源本身的规格 |

`metadata` 常用字段：

- `name`：资源名，**同一 namespace 内唯一**，必须符合 DNS-1123 标签规范（小写字母、数字、`-`）。
- `namespace`：不写则使用当前上下文的 namespace（`kubectl config view` 可查）。
- `labels`：键值对，用于选择器（Service、Deployment 的 `selector`）、调度亲和等。原文示例中的 `kubernetes.io/cluster-service: "true"` 属于历史遗留标签，新集群一般不需要。
- `annotations`：同样是键值对，但**不参与选择**，用于存放非标识性的元信息（工具配置、描述、负责人等）。
- `generateName`：前缀随机后缀生成名称（需要服务端生成）。

> **勘误**：原文把 `annotations` 写成"列表"形式（`- name: String`），这在 Kubernetes 中是**不合法**的。`annotations` 与 `labels` 一样是**映射（map）**：
>
> ```yaml
> annotations:
>   description: "web04 pod for demo"
>   owner: "ops-team"
> ```
>
> 严格模式下写成列表会被 API Server 直接拒绝。

### 3.2 spec.restartPolicy

```yaml
spec:
  restartPolicy: Always
```

可选值：

| 取值 | 行为 |
| --- | --- |
| `Always` | 容器退出后总是重启（**默认值**）。适用于长期运行的服务 |
| `OnFailure` | 仅当容器**非 0 退出码**时重启。适用于一次性任务 |
| `Never` | 不重启。适用于必须人工确认的任务 |

注意：它是 **Pod 级**字段（不是容器级），并且决定 kubelet 在本节点上如何重启容器。原文注释"在此容器退出后，会立即创建一个相同的容器"描述的是"重启容器"而非"重新创建 Pod"；在 Pod 内部，kubelet 是重启同一容器（Pod 不会因此换 IP）。

### 3.3 spec.nodeSelector

```yaml
spec:
  nodeSelector:
    zone: node1
```

`nodeSelector` 是最简单的节点约束：先给节点打标签，再用键值对匹配。**所有键值都匹配**的节点才是候选。

```bash
# 给节点打标签（原文注释中的命令）
kubectl label nodes kube-node1 zone=node1

# 查看节点标签
kubectl get nodes --show-labels

# 按标签筛选节点
kubectl get nodes -l zone=node1
```

更强的方式是 `nodeAffinity`（`requiredDuringSchedulingIgnoredDuringExecution` / `preferredDuringScheduling...`），支持 `In` / `NotIn` / `Exists` 等表达式，具体字段以集群版本为准。

### 3.4 spec.containers（列表）

每个容器常见字段：

| 字段 | 说明 |
| --- | --- |
| `name` | 容器名，Pod 内唯一，符合 DNS-1123 标签规范 |
| `image` | 镜像名，可含仓库域名与 tag/digest。**不写 tag 等价于 `latest`** |
| `imagePullPolicy` | `Always` / `Never` / `IfNotPresent`，见下 |
| `command` | 覆盖镜像的 `ENTRYPOINT` |
| `args` | 覆盖镜像的 `CMD` |
| `env` | 环境变量列表（`name`/`value`，或 `valueFrom` 引用 ConfigMap/Secret/字段） |
| `envFrom` | 整体引用 ConfigMap/Secret |
| `resources` | 资源请求与限制 |
| `ports` | 声明容器端口 |
| `livenessProbe` / `readinessProbe` / `startupProbe` | 健康检查 |
| `lifecycle` | 启动后 / 停止前钩子 |
| `volumeMounts` | 挂载卷到容器路径 |
| `workingDir` / `securityContext` / `imagePullSecrets` 等 | 其他控制项 |

#### 3.4.1 imagePullPolicy

```yaml
    imagePullPolicy: Never
```

原文注释完整保留：

- `Always`：每次都检查（从 registry 拉取/更新）镜像；
- `Never`：每次都不检查（不管本地是否有）；
- `IfNotPresent`：本地有就不检查，没有就拉取。

补充默认值规则（这是最容易踩的坑）：**未显式指定时，镜像无 tag 或 tag 为 `latest` → 默认 `Always`；其他 tag → 默认 `IfNotPresent`。** 原文示例 `image: web:apache` 属于非 latest tag，因此默认是 `IfNotPresent`，但这里显式写了 `Never`，表示只允许用节点本地镜像。

#### 3.4.2 command 与 args

```yaml
    command: ['sh']        # 覆盖 ENTRYPOINT
    args: ["$(str)"]       # 覆盖 CMD
```

对应关系：

| YAML | Docker | 结果 |
| --- | --- | --- |
| 只写 `command` | 覆盖 `ENTRYPOINT`，**忽略镜像的 `CMD`** | `command` 成为完整命令 |
| 只写 `args` | 保留 `ENTRYPOINT`，用 `args` 替换 `CMD` | `ENTRYPOINT + args` |
| 都写 | 两者都被覆盖 | `command + args` |

`$(VAR)` 形式的变量会在启动时由 Kubernetes 用**容器环境变量**展开（`$$` 表示字面量 `$`）。所以原文中的 `args: ["$(str)"]` 依赖 `env` 里定义的 `str`：

```yaml
    env:
    - name: str
      value: "/etc/run.sh"
```

展开后实际执行的是 `sh /etc/run.sh`。注意：如果 `env` 里没有定义 `str`，变量不会被替换，会以字面量 `$(str)` 传给进程。

#### 3.4.3 env

```yaml
    env:
    - name: str        # 变量的名字
      value: "/etc/run.sh"   # 变量的值
```

除直接给值外，还可以用 `valueFrom` 引用外部来源：

```yaml
    env:
    - name: POD_NAME
      valueFrom:
        fieldRef:
          fieldPath: metadata.name
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

#### 3.4.4 resources

```yaml
    resources:
      requests:
        cpu: 0.1
        memory: 32Mi
      limits:
        cpu: 0.5
        memory: 32Mi
```

- **`requests`**：调度器按它来挑选节点；也是容器**保证能拿到**的量。原文注释"最少需要多少资源容器才能正常运行"是准确的。
- **`limits`**：运行时的上限。CPU 超限会被限流（throttling），内存超限会被内核 OOM Kill（容器退出码 137）。

单位：

| 资源 | 写法 | 说明 |
| --- | --- | --- |
| CPU | `0.1`、`1`、`100m` | `1` = 1 核；`0.1` = `100m`（毫核）；**最小粒度 1m（0.001 核）** |
| 内存 | `32Mi`、`128M`、`1Gi` | `Ki/Mi/Gi` 为 1024 进制，`K/M/G` 为 1000 进制；不带后缀为字节 |

调度约束：`requests` 不能大于 `limits`。QoS 等级由 requests/limits 的设置方式决定：所有容器都同时设置且两者相等 → `Guaranteed`；只设置了部分 → `Burstable`；都不设置 → `BestEffort`。QoS 影响内存压力下的驱逐顺序。

```text
  节点可分配资源（Allocatable）= Capacity − system-reserved − kube-reserved

  requests（保证量，调度时按它预留）        limits（硬上限，运行时强制）
  ┌──────────────┐                        ┌──────────────────┐
  │ cpu: 100m    │  调度器看这一段         │ cpu: 500m        │  CPU 超限 → 限流(throttling)
  │ memory: 32Mi │  保证能拿到             │ memory: 64Mi     │  内存超限 → OOMKill (exit 137)
  └──────────────┘                        └──────────────────┘
         └────── 两者之间是「可突发空间」──────┘

  QoS 三档（内存压力下的驱逐顺序：先被杀的排在前面）
    BestEffort   不写 requests/limits            ← 最先被驱逐
    Burstable    只写一部分，或 requests < limits  ← 其次
    Guaranteed   所有容器 requests == limits       ← 最后

  典型坑：只写 limits 不写 requests → requests 默认等于 limits（不是 0）
          什么都不写 → BestEffort，资源紧张时第一个被踢
```

图解说明：

- `requests` 是「调度契约」：调度器按它挑节点，kubelet 保证容器至少能拿到这么多；`limits` 是「运行时红线」。
- CPU 与内存超限的后果不同：CPU 会被限流（进程变慢但还活着），内存会直接被内核 OOM Kill。
- QoS 决定节点资源紧张时谁先死，所以生产 Pod 一定要写 requests/limits，否则等同于「自愿当炮灰」。

### 3.4.4.1 探针的分工与判定流程

```mermaid
flowchart TD
    A[容器启动] --> B{有 startupProbe?}
    B -->|有| C[startupProbe 探测中<br/>此期间 liveness/readiness 都不生效]
    C -->|连续成功 successThreshold 次| D[启动完成]
    C -->|连续失败超过 failureThreshold| E[kubelet 杀死并重启容器]
    B -->|没有| D
    D --> F[livenessProbe 周期性探测]
    D --> G[readinessProbe 周期性探测]
    F -->|失败 → 重启容器| H[容器重启<br/>Pod IP 不变]
    G -->|失败 → 摘除流量| I[从 Service Endpoints 移除<br/>容器继续运行]
    G -->|成功| J[重新加入 Endpoints]
    F -->|成功| F
```

图解说明：

- 三种探针的失败后果完全不同：**startup 失败→重启，liveness 失败→重启，readiness 失败→只摘流量不重启**。
- 判定是「连续 N 次」，不是单次：单次抖动不会触发动作，`failureThreshold` 越大越不敏感。
- 慢启动应用应该用 `startupProbe` 兜住启动期，而不是把 `livenessProbe.initialDelaySeconds` 调得很大——后者会让「运行中突然卡死」迟迟发现不了。

#### 3.4.5 ports

```yaml
    ports:
    - containerPort: 80   # 容器对外开放（监听）的端口
      name: httpd         # 名称
      protocol: TCP
```

- `containerPort` 本质是**声明性的**（不会自动让端口可访问），真正的暴露靠 Service / hostPort；
- `name`：Pod 内唯一，Service 可通过 `targetPort: httpd` 引用它，避免写死端口号；
- `protocol`：`TCP`（默认）/ `UDP` / `SCTP`（SCTP 需集群支持，以版本为准）；
- `hostPort`：把端口映射到宿主机，**会占用节点端口且影响调度**，一般不推荐。

#### 3.4.6 livenessProbe（存活探针）

```yaml
    livenessProbe:
      httpGet:
        path: /
        port: 80
        #host: 127.0.0.1
        scheme: HTTP
      initialDelaySeconds: 180
      timeoutSeconds: 5
      periodSeconds: 15
```

三种探测方式（**三选一**）：

| 方式 | 成功判定 |
| --- | --- |
| `httpGet` | 对 `host:port/path` 发 HTTP 请求，**状态码 200–399 视为成功** |
| `exec` | 在容器内执行命令，**退出码 0 视为成功** |
| `tcpSocket` | 能与 `host:port` 建立 TCP 连接视为成功 |
| `grpc` | gRPC 健康检查（较新版本支持，以集群版本为准） |

公共参数：

| 参数 | 含义 | 默认值 |
| --- | --- | --- |
| `initialDelaySeconds` | 容器启动后多久开始第一次探测 | 0 |
| `timeoutSeconds` | 单次探测超时时间 | 1 |
| `periodSeconds` | 探测间隔 | 10 |
| `successThreshold` | 连续成功多少次算成功（**liveness 必须为 1**） | 1 |
| `failureThreshold` | 连续失败多少次判定为失败 | 3 |
| `terminationGracePeriodSeconds` | 探针级优雅终止时间（较新版本支持） | 继承 Pod 值 |

> **勘误**：原文注释写"`exec` 执行命令的方法进行监测，**如果其退出码不为 0，则认为容器正常**"，这是错的。正确规则是**退出码为 0 才算成功**，非 0 视为失败。原文的 `command: [cat, /tmp/health]` 依赖镜像里存在 `/tmp/health` 文件。

> **勘误**：原文 `tcpSocket` 注释写作 `//`，YAML 注释应使用 `#`。

**三种探针的分工**：

- `livenessProbe`：判断容器是否"死锁/僵死"。失败 → kubelet **重启容器**。配置过激会导致正常业务被误杀；
- `readinessProbe`：判断容器是否"可以接流量"。失败 → 从 Service 的 Endpoints 中摘除，**不重启**；
- `startupProbe`：保护慢启动应用。成功之前，liveness/readiness 探针不会生效（较新版本支持）。

#### 3.4.7 lifecycle（生命周期钩子）

```yaml
    lifecycle:
      postStart:
        exec:
          command:
          - 'sh'
          - 'yum upgrade -y'
      preStop:
        exec:
          command: ['service httpd stop']
```

钩子类型：`exec` / `httpGet` / `tcpSocket`。

- **`postStart`**：容器创建后**立即**执行，与容器主进程**并行**（异步），不保证在主进程之前完成。
  > **勘误**：原文注释"容器运行之前运行的任务"不准确。`postStart` 是在容器启动**之后**触发；若命令失败，容器会被杀死并可能重启。另外 `command` 里只有 `sh` + `yum upgrade -y` 这样的写法通常无法直接执行（`yum` 不是 `sh` 的内建命令，也不是可执行文件路径），实际应写成 `["sh", "-c", "yum upgrade -y"]`。
- **`preStop`**：容器被终止**之前**同步执行，常用于摘流量、等待连接排空、刷盘等。它与 `terminationGracePeriodSeconds` 共同构成优雅停机。

> 经验：K8s 删除 Pod 的流程是「从 Endpoints 摘除 → 执行 preStop → 发送 SIGTERM → 等待宽限期 → SIGKILL」。`preStop` 里的 sleep 是最常见的"等流量摘干净"技巧。

```mermaid
sequenceDiagram
    participant U as kubectl delete
    participant API as apiserver
    participant EP as Endpoints / EndpointSlice
    participant K as 节点 kubelet
    participant C as 容器主进程
    U->>API: DELETE pod
    API->>API: 打 deletionTimestamp<br/>宽限期 = terminationGracePeriodSeconds(默认30s)
    API->>EP: 从 Endpoints 摘除（流量不再进来）
    API->>K: 通知删除事件
    K->>C: 执行 lifecycle.preStop（同步，可阻塞）
    Note over K,C: preStop 里的 sleep 5<br/>就是在这里「等流量摘干净」
    K->>C: 发送 SIGTERM
    Note over C: 应用应在此处理收尾：<br/>停止接新请求、排空连接、刷盘
    alt 在宽限期内正常退出
        C-->>K: 进程退出
    else 超时
        K->>C: SIGKILL 强制结束
    end
    K-->>API: 上报 Pod 已终止
    API->>API: 从 etcd 删除对象
```

图解说明：

- 「摘 Endpoints」和「发 SIGTERM」是**并行**的，所以应用可能在收到信号后仍收到在途流量——`preStop: sleep` 就是用来覆盖这个窗口的。
- `preStop` 是同步阻塞的，它消耗的时间**计入** `terminationGracePeriodSeconds`；写太长的 sleep 会挤掉应用自己收尾的时间。
- 应用如果没处理 SIGTERM（或者 PID 1 是 shell 不转发信号），就会一直等到宽限期结束被 SIGKILL，表现为 `stop` 特别慢。

#### 3.4.8 volumeMounts 与 volumes

```yaml
    volumeMounts:
    - name: volume      # 与 volumes[*].name 对应
      mountPath: /data  # 挂载到容器内的路径
      readOnly: True
  volumes:
  - name: volume
    #meptyDir: {}
    hostPath:
      path: /opt
```

> **勘误**：原文注释里的 `#meptyDir: {}` 拼写有误，正确字段名是 `emptyDir`（`#emptyDir: {}`）。

`volumeMounts` 关键点：

- `name` 必须与 `spec.volumes[].name` 完全一致；
- `mountPath` 不能与其他挂载重复；
- `readOnly: true` 为只读；
- 可用 `subPath` 只挂载卷中的一个文件/子目录（**注意：subPath 挂载不会感知 ConfigMap/Secret 的更新**）。

常见 `volumes` 类型：

| 类型 | 说明 |
| --- | --- |
| `emptyDir` | Pod 生命周期内的临时目录，容器重启不丢失，Pod 删除即清空 |
| `hostPath` | 挂载宿主机路径，**强耦合节点**，仅适合单机/日志/特殊系统目录 |
| `configMap` / `secret` | 以文件形式注入配置与凭据 |
| `persistentVolumeClaim` | 引用 PVC，**生产环境的正确做法** |
| `projected` | 把多个来源合并到同一目录 |
| `downwardAPI` | 把 Pod 元信息（名称、IP、标签）注入为文件 |
| `nfs` / `csi` | 外部存储 / CSI 驱动 |

`hostPath` 支持 `type` 校验（如 `Directory`、`DirectoryOrCreate`、`File`、`FileOrCreate` 等），不写时不做校验，路径不存在会导致挂载失败。

```text
  spec.volumes（声明：卷从哪来）            spec.containers[].volumeMounts（使用：挂到哪）
  ┌─────────────────────────────┐          ┌──────────────────────────────┐
  │ - name: volume              │◄──name──►│ - name: volume               │
  │   hostPath:                 │   必须   │   mountPath: /data           │
  │     path: /opt              │   一致   │   readOnly: true            │
  │     type: DirectoryOrCreate │          │   subPath: （可选，单文件）    │
  └─────────────────────────────┘          └──────────────────────────────┘
        │
        └─ 来源类型可替换：emptyDir / configMap / secret / persistentVolumeClaim / projected / downwardAPI / nfs / csi

  生命周期对比：
    emptyDir   ：Pod 内共享，容器重启不丢，Pod 删除即清空
    hostPath   ：跟着节点走，Pod 换节点就找不到数据（强耦合，仅特殊场景用）
    PVC        ：独立于 Pod，生产标准做法，可扩容/迁移/回收策略
    configMap  ：文件形式注入，kubelet 会定期同步更新（subPath 挂载除外）
```

图解说明：

- `volumes` 与 `volumeMounts` 是「定义」与「引用」的关系，靠 `name` 精确对应，写错就卡在 `ContainerCreating`。
- 一个卷可以被多个容器同时挂载到不同路径，Pod 内容器共享文件就是这么实现的（典型如 sidecar 读主容器日志）。
- `subPath` 挂载的单文件**不会**随 ConfigMap/Secret 更新而刷新，需要重建 Pod 才会生效——这是配置热更新失效的常见原因。

## 四、典型示例：完整可运行的 Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web04-pod
  labels:
    k8s-app: apache
    version: v1
  annotations:
    description: "demo pod"
spec:
  restartPolicy: Always
  containers:
  - name: web04-pod
    image: httpd:2.4          # 明确 tag，避免 latest
    imagePullPolicy: IfNotPresent
    command: ["sh"]
    args: ["-c", "echo start $(str) && exec httpd-foreground"]
    env:
    - name: str
      value: "/etc/run.sh"
    resources:
      requests:
        cpu: 100m
        memory: 32Mi
      limits:
        cpu: 500m
        memory: 64Mi
    ports:
    - containerPort: 80
      name: httpd
      protocol: TCP
    livenessProbe:
      httpGet:
        path: /
        port: 80
        scheme: HTTP
      initialDelaySeconds: 30
      timeoutSeconds: 5
      periodSeconds: 15
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
    lifecycle:
      preStop:
        exec:
          command: ["sh", "-c", "sleep 5"]
    volumeMounts:
    - name: volume
      mountPath: /data
      readOnly: true
  volumes:
  - name: volume
    hostPath:
      path: /opt
      type: DirectoryOrCreate
```

常用验证命令：

```bash
# 1. 语法/字段校验（不会真正创建）
kubectl apply -f pod.yaml --dry-run=client

# 更严格：让服务端校验未知字段
kubectl apply -f pod.yaml --dry-run=server

# 2. 创建
kubectl apply -f pod.yaml

# 3. 查看状态
kubectl get pod web04-pod -o wide
kubectl describe pod web04-pod        # 看 Events 与探针失败原因

# 4. 查看渲染后的完整对象（核对实际生效值）
kubectl get pod web04-pod -o yaml

# 5. 看日志 / 进容器
kubectl logs -f web04-pod
kubectl exec -it web04-pod -- /bin/bash

# 6. 删除
kubectl delete pod web04-pod
```

输出说明：

- `kubectl get pod` 的 `STATUS` 为 `Running`、`READY` 为 `1/1` 表示探针已通过；
- 若一直 `CrashLoopBackOff`，用 `describe` 看 `Last State: Terminated` 的 `Reason`（`OOMKilled` / `Error`）与退出码；
- 若 `ImagePullBackOff`，检查镜像名、tag 与 `imagePullPolicy`；
- 若 `ContainerCreating` 卡住，多半是卷挂载或网络插件问题。

## 五、常见问题与注意事项

1. **缩进与层级**：`imagePullPolicy`、`resources`、`ports`、`livenessProbe` 都在**容器**层级（与 `name`、`image` 同级），不是 `spec` 层级。
2. **容器名不能重复**；同一 Pod 内端口 `name` 也不能重复。
3. **`annotations` 是 map 不是 list**（见 3.1 勘误）。
4. **`exec` 的 command 是数组**，需要 shell 特性（管道、重定向、`&&`）时必须显式 `["sh", "-c", "..."]`。
5. **探针不要照抄别人的 `initialDelaySeconds`**：慢启动应用会被误杀，应改用 `startupProbe` 或调大 `failureThreshold`。
6. **`readOnly: True`**：YAML 布尔值 `True`/`true`/`yes` 在 YAML 1.1 中都算 true，但建议统一写小写 `true`，避免解析器差异。
7. **`hostPath` 慎用**：它会让 Pod 与节点强绑定，Pod 被调度到别的节点就找不到数据；生产请用 PVC + StorageClass。
8. **requests/limits 不要省略**：不写 requests 的 Pod 属于 BestEffort，资源紧张时最先被驱逐。
9. **裸 Pod 不会被重建**：直接创建的 Pod 挂了就是挂了，需要自愈请用 Deployment（原文的 rc 属于历史对象，新集群应使用 `apps/v1` 的 Deployment）。
10. **字段随版本变化**：新增字段（如 `startupProbe`、`grpc` 探针、探针级 `terminationGracePeriodSeconds`）在旧集群上不存在，务必用目标集群的 `kubectl explain` 核对。

```mermaid
flowchart TD
    A[Pod 状态不是 Running/READY 1/1] --> B{STATUS 是什么?}
    B -->|Pending| C{有 Events 吗?}
    C -->|FailedScheduling| D[节点资源不足 / nodeSelector 不匹配<br/>看 describe pod 的 Events]
    C -->|ContainerCreating 卡住| E[卷挂载失败 / 网络插件异常<br/>name 对不上、hostPath 不存在]
    B -->|ImagePullBackOff / ErrImagePull| F{镜像名与 tag 对吗?}
    F -->|不对| G[改 image]
    F -->|对| H{imagePullPolicy 是什么?}
    H -->|Never 但本地没镜像| I[预加载镜像到节点或改 IfNotPresent]
    H -->|Always/IfNotPresent| J[私有仓库缺 imagePullSecrets<br/>或节点连不上 registry]
    B -->|CrashLoopBackOff| K[kubectl logs --previous<br/>看 Last State 的 Reason]
    K --> K1{Reason 是什么?}
    K1 -->|OOMKilled| L[内存超 limits<br/>调大 limits 或修内存泄漏]
    K1 -->|Error 退出码非 0| M[command/args 写错<br/>或 $(VAR) 未定义被字面量传入]
    B -->|Running 但 READY 0/1| N[readinessProbe 失败<br/>describe 看探针报错]
    B -->|频繁重启| O[livenessProbe 过激<br/>改用 startupProbe 或调大 failureThreshold]
    D --> P[kubectl describe pod 永远是第一站]
    E --> P
    G --> P
    I --> P
    J --> P
    L --> P
    M --> P
    N --> P
    O --> P
```

图解说明：

- 按 STATUS 分叉是最快的路径：每个状态对应的根因范围很窄，`describe pod` 的 Events 段几乎总能给出原始报错。
- `CrashLoopBackOff` 必须用 `kubectl logs --previous` 看**上一次**的输出，当前容器可能根本没来得及打印。
- 探针配错导致的「反复重启」和「READY 0/1」是两类问题：前者是 liveness，后者是 readiness，处理方向完全不同。

## 六、小结

- Pod YAML = `apiVersion` + `kind` + `metadata` + `spec` 四段，核心内容都在 `spec.containers[]` 里。
- **调度相关**：`nodeSelector` / 亲和性决定落在哪台节点，`resources.requests` 决定需要多少资源。
- **镜像相关**：`image` + `imagePullPolicy`（默认值随 tag 变化，`latest` → `Always`）。
- **运行相关**：`command`/`args`/`env` 覆盖镜像入口；`resources.limits` 是硬上限。
- **健康相关**：`livenessProbe`（失败重启）、`readinessProbe`（失败摘流量）、`startupProbe`（保护慢启动）。
- **生命周期**：`postStart`（启动后异步执行）、`preStop`（终止前同步执行，配合优雅停机）。
- **存储相关**：`volumes` 声明卷，`volumeMounts` 挂到容器路径，`name` 必须对应。
- 遇到不确定的字段，**以 `kubectl explain` 与目标集群版本文档为准**；本篇对原文注释中不准确之处已在「勘误」中标明。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
- [k8s部署nginx自动更新域名及解除后端依赖](k8s-nginx-domain-auto-update.md)
