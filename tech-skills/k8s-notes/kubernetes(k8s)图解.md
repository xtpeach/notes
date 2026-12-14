---
title: Kubernetes（K8S）图解
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# Kubernetes（K8S）图解

## 一、这篇笔记要解决什么

原笔记来自 OneNote 导出，核心只有一段关于 Pod 的图解说明：

> Pod 容器组 是一个 k8s 中一个抽象的概念，用于存放一组 container（可包含一个或多个 container 容器，即图上正方体），以及这些 container（容器）的一些共享资源。这些资源包括：
> - 共享存储，称为卷（Volumes），即图上紫色圆柱；
> - 网络，每个 Pod（容器组）在集群中有个唯一的 IP，pod（容器组）中的 container（容器）共享该 IP 地址；
> - container（容器）的基本信息，例如容器的镜像版本，对外暴露的端口等。

也就是：Pod 不是"容器"，而是**容器 + 共享资源的一层封装**。本文用文字版图解（ASCII 图）把这层抽象、以及它与周边对象的关系完整展开。

## 二、集群全景图

```text
+-----------------------------------------------------------------------------------+
|                              Kubernetes 集群                                      |
|                                                                                   |
|  +-----------------------------------+        +---------------------------------+  |
|  |     Master / Control Plane       |        |        Worker Node 1           |  |
|  |                                   |        |                                 |  |
|  |  +-------------+  +-----------+   |  API   |  +---------------------------+  |  |
|  |  | kube-       |  |  etcd     |<--+--------+--| kubelet                   |  |  |
|  |  | apiserver   |  +-----------+   |        |  +---------------------------+  |  |
|  |  +------+------+                  |        |  +---------------------------+  |  |
|  |         |                         |        |  | kube-proxy                |  |  |
|  |  +------v------+ +-------------+  |        |  +---------------------------+  |  |
|  |  | scheduler   | | controller- |  |        |  +---------------------------+  |  |
|  |  |             | | manager     |  |        |  | 容器运行时（containerd）   |  |  |
|  |  +-------------+ +-------------+  |        |  |  +-------+ +-------+      |  |  |
|  +-----------------------------------+        |  |  | Pod A | | Pod B |      |  |  |
|                                               |  |  +-------+ +-------+      |  |  |
|                                               |  +---------------------------+  |  |
|                                               +---------------------------------+  |
+-----------------------------------------------------------------------------------+
```

关键点：

- **kube-apiserver 是唯一入口**，kubectl、kubelet、调度器、控制器全部通过它读写集群状态；
- **etcd** 保存所有集群数据，是"事实来源"；
- **Worker Node** 上真正跑业务 Pod，由 kubelet 负责按 apiserver 的指示创建容器。

## 三、Pod 内部图解

把 Pod 单独放大，就是笔记里描述的那张图：

```text
+-------------------------------------------------------------+
|                        Pod (容器组)                          |
|                     IP: 10.244.1.15                         |
|                                                             |
|   +------------------+          +------------------+        |
|   |  Container A     |          |  Container B     |        |
|   |  (正方体)         |          |  (正方体)         |        |
|   |  image: app:v1   |          |  image: sidecar  |        |
|   |  port: 8080      |          |  port: 9090      |        |
|   +--------+---------+          +---------+--------+        |
|            |                              |                 |
|            +--------------+---------------+                 |
|                           |                                 |
|            +--------------v---------------+                 |
|            |   共享资源                    |                 |
|            |   - 网络命名空间（同一个 IP）  |                 |
|            |   - 存储卷 Volumes           |                 |
|            |     (紫色圆柱)                |                 |
|            +------------------------------+                 |
+-------------------------------------------------------------+
```

### 3.1 共享网络

每个 Pod 在集群中有**唯一的 IP**，Pod 内的所有容器共享这个 IP 和同一个网络命名空间。这意味着：

- 容器之间可以用 `localhost` 互相访问；
- 两个容器**不能监听同一个端口**（会冲突）；
- 集群中其他 Pod 访问这个 Pod 时，用的是 Pod IP + 端口，**不需要知道容器名**。

```text
Pod A (10.244.1.15)                    Pod B (10.244.2.7)
  ├─ 业务容器 :8080  <--- localhost --->  ├─ 业务容器 :8080
  └─ sidecar  :9090                      └─ sidecar  :9090

Pod A 访问 Pod B：curl http://10.244.2.7:8080   （而不是访问容器名）
```

### 3.2 共享存储（Volumes）

同一个 Pod 里的容器可以挂载同一个卷，实现文件共享：

```text
        +-----------+     +-----------+
        | Container |     | Container |
        |     A     |     |     B     |
        +-----+-----+     +-----+-----+
              |                 |
              +--------+--------+
                       |
                 +-----v-----+
                 |  Volume   |   （紫色圆柱）
                 |  /data    |
                 +-----------+
```

典型用法：业务容器写日志到 `/var/log`，日志采集容器（sidecar）从同一个卷读取并上报。

### 3.3 容器基本信息

Pod 描述里还包含每个容器的元信息：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
  labels:
    app: test-k8s
spec:
  containers:
    - name: app                # 容器名字
      image: nginx:1.25        # 镜像版本
      ports:
        - containerPort: 80    # 对外暴露的端口（声明式，文档作用）
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
    - name: sidecar
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      emptyDir: {}             # 随 Pod 创建的空目录
```

## 四、对象关系图：谁是"最小单位"，谁在管谁

```text
        +----------------------------------+
        |           Deployment             |   我要 3 个副本、镜像 v2
        |  selector: app=test-k8s         |
        +-----------------+----------------+
                          | 创建/管理
        +-----------------v----------------+
        |           ReplicaSet             |   保持副本数 = 3
        +-----------------+----------------+
                          | 创建/管理
        +-----------------v----------------+
        |        Pod  Pod  Pod             |   真正跑容器的最小单位
        +-----------------+----------------+
                          | 标签匹配
        +-----------------v----------------+
        |             Service              |   稳定入口 + 负载均衡
        |  selector: app=test-k8s         |
        +----------------------------------+
```

理解要点：

- **Deployment 不直接创建 Pod**，它创建 ReplicaSet，ReplicaSet 再创建 Pod；
- **Service 通过标签找到 Pod**，与 Deployment 是"平行关系"，靠同一组标签间接关联；
- 标签（label）是贯穿全图的那根线：`app: test-k8s`。

## 五、一次请求的完整链路图解

假设外部用户访问 `http://example.com/api`，在典型 Ingress + Service + Pod 架构下：

```text
用户
 │
 │  1. DNS 解析 example.com → 负载均衡器 IP
 v
负载均衡器 / Ingress Controller
 │
 │  2. 按域名与路径匹配规则，转发到对应 Service
 v
Service (ClusterIP: 10.96.0.10:80)
 │
 │  3. kube-proxy 在节点上按规则做负载均衡，选中一个 Pod
 v
Pod (10.244.1.15:8080)
 │
 │  4. 容器内进程处理请求
 v
Container（监听 8080）
```

如果只是在集群内部访问，链路更短：

```text
Pod A ──(curl http://test-k8s:8080)──> CoreDNS 解析服务名 → ClusterIP
      ──> kube-proxy 转发 ──> Pod B / Pod C（按负载均衡选择）
```

## 六、生命周期图解

Pod 的状态流转（简化）：

```text
  Pending  ──(调度成功 + 镜像拉取完成)──>  Running  ──(主进程退出)──>  Succeeded / Failed
     │                                       │
     │ (节点资源不足、镜像拉不到)              │ (探针失败被重启)
     └─────────── 停留在 Pending              └──> CrashLoopBackOff（反复重启）
```

- **Pending**：Pod 已被接受，但还没被调度或镜像还没拉下来；
- **Running**：至少有一个容器在运行；
- **Succeeded**：所有容器正常结束（退出码 0），常见于 Job；
- **Failed**：有容器非正常结束；
- **Unknown**：无法获取状态，通常是节点失联。

Deployment 的滚动更新则是"新旧 ReplicaSet 交替伸缩"的过程：

```text
时间轴 ──────────────────────────────────────────────────────>
ReplicaSet v1:  [3] [3] [2] [1] [0]
ReplicaSet v2:  [0] [1] [2] [3] [3]
                 ^ 先起新的，再停老的（maxSurge / maxUnavailable 控制节奏）
```

## 七、常见误解与注意事项

1. **"Pod 就是容器"是错的**：Pod 是容器的"宿主"，一个 Pod 可以有多个容器，且它们共享网络与卷。
2. **同一 Pod 内的容器不能重复监听端口**：因为共享网络命名空间。
3. **Pod IP 不是稳定的**：Pod 重建后 IP 会变，对外稳定访问要靠 Service。
4. **不要把多个不相关应用塞进一个 Pod**：Pod 的容器应当是"紧密协作"的关系（例如业务 + sidecar），否则一起调度、一起重启会互相影响。
5. **裸 Pod 不会被自动重建**：直接 `kubectl run` 创建的 Pod 挂了就是挂了，要高可用请用 Deployment。
6. **sidecar 容器会拖慢 Pod 启动**：容器全部就绪后 Pod 才算 Ready，一个慢的 sidecar 会让整个 Pod 迟迟不可用。
7. **资源限制是容器级的**：`resources.limits` 写在容器上，不是 Pod 上。
8. **查看容器列表要用容器名**：`kubectl exec` / `kubectl logs` 在多容器 Pod 中必须用 `-c` 指定容器。

## 八、节点与调度图解

调度器决定"Pod 去哪台机器"，可以理解成一个打分过程：

```text
                +--------------------+
                |  待调度 Pod         |
                |  requests: cpu=1   |
                +---------+----------+
                          |
        +-----------------v------------------+
        |  1. 过滤（Filtering）               |
        |     - 资源够不够                   |
        |     - 节点亲和性 / 污点是否容忍     |
        |     - 端口是否冲突                 |
        +-----------------+------------------+
                          |  剩下的候选节点
        +-----------------v------------------+
        |  2. 打分（Scoring）                |
        |     - 资源越均衡分越高             |
        |     - 镜像本地是否有缓存           |
        |     - 反亲和性（尽量分散）         |
        +-----------------+------------------+
                          |
                  选中得分最高的节点
```

对应的 YAML 概念：

- **nodeSelector**：最简单，直接按节点标签选，例如 `disktype: ssd`；
- **nodeAffinity**：更灵活，支持"必须/优先"两类条件；
- **podAntiAffinity**：让同一组 Pod 尽量分散到不同节点，避免单节点故障全挂；
- **taint / toleration**：节点"排斥"某些 Pod（污点），只有声明了容忍的 Pod 才会被调度过去，常用于专用节点（如 GPU 节点）。

## 九、网络模型图解

Kubernetes 的网络有三条铁律：**每个 Pod 有唯一 IP**、**Pod 之间可以直接通信（无需 NAT）**、**节点上的进程与 Pod 可以直接通信**。

```text
节点（Node IP: 192.168.1.10）
+-----------------------------------------------------------+
|  Pod 网段（Pod CIDR）: 10.244.1.0/24                       |
|   +-----------+   +-----------+                           |
|   | Pod 10.244|   | Pod 10.244|                           |
|   |   .1.15   |   |   .1.16   |                           |
|   +-----+-----+   +-----+-----+                           |
|         |               |                                 |
|         +-------+-------+                                 |
|                 |  CNI 网桥 / 虚拟网卡                    |
|                 v                                         |
|   kube-proxy 规则：ClusterIP 10.96.0.10 → 后端 Pod IP      |
+-----------------------------------------------------------+
```

三层网络概念：

- **Node IP**：节点本身的 IP，物理可达；
- **Pod IP**：由 CNI 插件从 Pod CIDR 分配，跨节点可达（由 Flannel / Calico / Cilium 等实现）；
- **ClusterIP**：Service 的虚拟 IP，**只在集群内部有效**，由 kube-proxy 通过 iptables / IPVS 规则转发到 Pod。

典型排查顺序：先 `kubectl get pod -o wide` 看 Pod IP → 在节点上 `ping` Pod IP 看 CNI 是否正常 → `kubectl get svc` / `describe svc` 看 Endpoints 是否为空 → 进容器 `curl` 服务名看 DNS 是否正常。

## 十、存储图解

```text
  Pod                    PVC                    PV               存储后端
+-------+            +--------+            +--------+         +----------+
| 容器   |  挂载到     | 申请   |  绑定到     | 实际   |  指向    | NFS / 云盘 |
| /data  |<-----------| 1Gi    |<-----------| 磁盘   |<--------| / 本地目录 |
+-------+            +--------+            +--------+         +----------+
        volumeMounts         claimRef              StorageClass 动态供应
```

- **Volume**：Pod 级别的存储声明，生命周期随 Pod（emptyDir）或指向外部存储；
- **PersistentVolume（PV）**：集群级存储资源，由管理员创建或由 StorageClass 动态供应；
- **PersistentVolumeClaim（PVC）**：用户提出的"我要多少存储"，由系统匹配合适的 PV；
- **StorageClass**：定义"按需自动创建 PV"的模板，生产中最常用；
- **emptyDir**：随 Pod 创建的空目录，Pod 删除即消失，适合临时缓存；
- **hostPath**：挂载节点上的目录，**跨节点不共享、有安全风险，生产慎用**。

## 十一、配置对象图解

```text
        ConfigMap / Secret
               |
       +-------+--------+
       |                |
  环境变量注入        卷挂载
       |                |
       v                v
   容器内 env      容器内文件 /etc/app/*
```

区别与注意事项：

- **ConfigMap** 存明文配置（非敏感）；
- **Secret** 存敏感信息，值是 base64 编码（**不是加密**），需要配合 RBAC 与 etcd 加密能力保护；
- 环境变量方式注入后**不会自动热更新**，改完需要重建 Pod；卷挂载方式会自动同步（有延迟）。

## 十二、权限模型图解（RBAC）

```text
   主体（Subject）          绑定（Binding）           角色（Role）
+----------------+      +-----------------+      +-----------------+
| User / SA      |----->| RoleBinding     |----->| Role            |
| (人或 Service  |      | ClusterRole     |      | ClusterRole     |
|  Account)      |      | Binding         |      |  - 资源、动作   |
+----------------+      +-----------------+      +-----------------+
```

- **Role**：命名空间内的权限规则；**ClusterRole**：集群级权限规则；
- **RoleBinding / ClusterRoleBinding**：把角色授予主体；
- 常见内置角色：`cluster-admin`（全权限）、`view`（只读）、`edit`（读写）、`admin`；
- 给应用用 **ServiceAccount** + Role，避免把管理员 kubeconfig 交给业务 Pod。

## 十三、工作负载家族图解

同一层"Pod"之上，Kubernetes 提供了几种不同的控制器，对应不同的业务形态：

```text
                         +----------------+
                         |   Workload     |
                         +-------+--------+
                                 |
   +--------------+--------------+---------------+--------------+
   |              |              |               |              |
+--v-----+   +----v------+  +----v-----+   +-----v----+   +-----v-----+
|Deploy- |   |StatefulSet|  |DaemonSet |   |   Job    |   |  CronJob  |
|ment    |   |           |  |          |   |          |   |           |
+--------+   +-----------+  +----------+   +----------+   +-----------+
 无状态        有状态         每节点一个      一次性任务     定时任务
 副本等价      固定标识+存储   节点级基础设施  跑完即结束     周期执行
```

选型判断的三句话：

- **应用各个副本完全等价、可随意重建** → Deployment；
- **副本之间有身份、有数据（如数据库、消息队列）** → StatefulSet；
- **需要在每台机器上都跑一个（如监控、日志采集、网络插件）** → DaemonSet；
- **只需要跑一次或按周期跑（如数据迁移、备份、报表）** → Job / CronJob。

## 十四、命名空间与资源配额图解

命名空间（Namespace）是逻辑隔离单位，它把一个物理集群划分成多个"虚拟集群"：

```text
                        物理集群
+-----------------------------------------------------------+
|  Namespace: dev        |  Namespace: prod                |
|  +-----------------+   |  +-----------------+            |
|  | Deployment      |   |  | Deployment      |            |
|  | Service         |   |  | Service         |            |
|  | ConfigMap       |   |  | ConfigMap       |            |
|  +-----------------+   |  +-----------------+            |
|  ResourceQuota:       |  ResourceQuota:                 |
|   cpu 4 / mem 8Gi     |   cpu 16 / mem 32Gi             |
+-----------------------------------------------------------+
```

要点：

- 命名空间隔离的是**对象名字与权限**，节点资源与网络默认是共享的；
- 不同命名空间的 Service 要用 `服务名.命名空间` 访问；
- `kube-system`、`kube-public`、`kube-node-lease` 是系统命名空间，不要放业务对象；
- **ResourceQuota** 限制一个命名空间可用的总资源，**LimitRange** 为单个对象设置默认与上下限，两者配合防止某个团队把集群资源吃光。

## 十五、从 YAML 到容器运行的完整链路图解

这是理解 Kubernetes "声明式"思想最关键的一张图：

```text
kubectl apply -f app.yaml
        |
        v
[1] kube-apiserver  ── 认证 → 鉴权（RBAC）→ 准入控制（Webhook）
        |
        v
[2] etcd            ── 持久化保存对象（期望状态）
        |
        v
[3] Deployment 控制器 ── 发现"期望 3 个，现在 0 个" → 创建 ReplicaSet
        |
        v
[4] ReplicaSet 控制器 ── 创建 3 个 Pod 对象（此时还没有容器）
        |
        v
[5] kube-scheduler   ── 为每个 Pod 选节点，写回 nodeName
        |
        v
[6] kubelet（目标节点）── 看到分配给自己的 Pod
        |
        v
[7] 容器运行时        ── 拉镜像、创建容器
        |
        v
[8] kube-proxy       ── 根据 Service/Endpoints 维护转发规则
        |
        v
    业务可访问
```

这条链路里最容易被忽视但最重要的一点是：**每一步都在"各自观察状态并朝期望状态靠拢"**，而不是由某个中心进程一路指挥到底。这正是 Kubernetes 能自愈的根本原因——任何一步失败，重试与调谐会不断进行，直到实际状态与期望状态一致。

## 十六、排错时怎么用这张图

对应上面的链路，可以得到一份"按图索骥"的排错清单：

| 现象 | 大概率卡在哪一步 | 排查命令 |
| --- | --- | --- |
| `apply` 报错 | [1] 认证/鉴权/字段校验 | `kubectl auth can-i`、`kubectl apply --dry-run=client` |
| 对象创建了但没有 Pod | [3][4] 控制器异常 | `kubectl describe deployment`、`kubectl get rs` |
| Pod 一直 Pending | [5] 调度失败 | `kubectl describe pod`（看 Events） |
| Pod 卡在 ContainerCreating | [6][7] 镜像或卷 | `kubectl describe pod`、`kubectl get pvc` |
| ImagePullBackOff | [7] 镜像拉取 | `kubectl describe pod`（看镜像名与密钥） |
| CrashLoopBackOff | [7] 容器启动后退出 | `kubectl logs --previous` |
| 服务访问不到 | [8] Endpoints 或 DNS | `kubectl get endpoints`、`kubectl get pod -n kube-system` |

## 十七、小结

一句话概括 Pod：**Pod = 一组共享网络与存储的容器 + 一份容器元信息**。

- 它是 Kubernetes **调度与管理的最小单位**，不是容器；
- 每个 Pod 有唯一 IP，内部容器共享该 IP，互相用 `localhost` 通信；
- 卷（Volume）是 Pod 级共享的存储；
- Pod 之上有 ReplicaSet / Deployment 负责副本与发布，Pod 之外有 Service 负责稳定访问入口；
- 理解"标签串联各对象"这一条主线，就掌握了 Kubernetes 对象关系的一半。

> 说明：对象字段、状态名称、默认行为可能随 Kubernetes 版本变化，**以具体版本官方文档为准**。

## 相关笔记

- [java api 版本兼容](java%20api%20%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s%E4%BD%BF%E7%94%A8%E6%9C%AC%E5%9C%B0%E9%95%9C%E5%83%8F-%E4%B8%8D%E6%8B%89%E5%8F%96%E8%BF%9C%E7%A8%8B%E9%95%9C%E5%83%8F.md)
- [k8s创建pod yaml文件详解](k8s%E5%88%9B%E5%BB%BApod%20yaml%E6%96%87%E4%BB%B6%E8%AF%A6%E8%A7%A3.md)
- [k8s安装命令](k8s%E5%AE%89%E8%A3%85%E5%91%BD%E4%BB%A4.md)
- [k8s核心组件](k8s%E6%A0%B8%E5%BF%83%E7%BB%84%E4%BB%B6.md)
