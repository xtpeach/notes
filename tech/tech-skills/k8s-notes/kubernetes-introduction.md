---
title: Kubernetes（K8S）简介
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# Kubernetes（K8S）简介

> **一句话**：Kubernetes 是「容器编排的事实标准」——你只声明「我要几个副本、怎么更新」，它负责把实际状态持续调谐成你要的样子。

Kubernetes（K8S）简介

## 一、Kubernetes（K8S）是什么

### 1.0 一张图看懂它在干什么

```mermaid
flowchart LR
    U[你写 YAML<br/>期望状态: 3 副本] --> A[kube-apiserver]
    A --> E[(etcd<br/>存期望状态)]
    A --> C[controller-manager<br/>调谐循环]
    C -->|发现 实际 2 ≠ 期望 3| C1[补建 1 个 Pod]
    C1 --> S[scheduler<br/>选节点]
    S --> K[kubelet<br/>拉起容器]
    K --> R[实际状态: 3 副本]
    R -.->|上报| A
    A -.->|对比| C
```

图解说明：

- 左边是你唯一要写的东西（YAML 里的期望状态），右边是系统自己跑出来的实际状态。
- 中间那条虚线回环就是「调谐（reconcile）」：控制器不断对比两边，不一致就动手修正，所以你删掉一个 Pod 会被自动补回来。
- 你从不告诉 K8S「怎么做」（先建谁、再连谁），只告诉它「要什么」——这是理解 K8S 一切行为的钥匙。

### 1.1 声明式 vs 命令式

```text
命令式（Imperative）—— 你指挥每一步
  你: 1) 拉镜像  2) 起容器  3) 配网络  4) 加进负载均衡
  ↑ 任何一步漏了/错了，只有你知道；机器重启后没人负责恢复

声明式（Declarative）—— 你只描述结果
  你: "我要 3 个 nginx 副本，标签 app=nginx"
  K8S: 反复检查 → 少了就补、多了就删、挂了就重启、节点没了就迁移
  ↑ 状态可复现、可进版本库、可审计
```

图解说明：

- 命令式是「过程」，中间任何一步失败都要人介入；声明式是「结果」，失败会被下一轮调谐自动纠正。
- 这也是为什么生产环境一律推荐 `kubectl apply -f xxx.yaml` 而不是 `kubectl run / scale / set image`。
- 声明式的代价是你必须把「想要什么」写准确（标签、选择器、副本数），写错了它也会很忠实地错下去。

Kubernetes 是一个为**容器化**应用提供集群部署和管理的开源工具，由 Google 开发，Google 在 2014 年开源了 Kubernetes 项目，现由云原生计算基金会 CNCF（Cloud Native Computing Foundation）维护，是云原生领域事实上的编排标准。Kubernetes 这个名字源于希腊语，意为「舵手」或「飞行员」；k8s 这个缩写是因为 k 和 s 之间有八个字符（ubernete）的关系。它的前身是 Google 内部运行十多年的集群管理系统 Borg，Kubernetes 继承并开源了其中的核心思想。

一句话概括：**Kubernetes 负责把「容器」这一散装的运行单元，组织成可控、可扩缩、可自愈的集群服务**——你声明「我想要 N 个副本、要求这样的资源、这样的更新策略」，K8S 持续把实际状态向声明状态对齐。这种「声明式 API + 控制器调谐」的思路，是理解 K8S 一切行为的钥匙：你永远不需要告诉它「怎么做」，只需要告诉它「要什么」。

主要特性（笔记要点原文保留）：

- **高可用，不宕机，自动灾难恢复**：容器挂了自动重启，节点挂了应用被调度到其他节点；
- **灰度更新，不影响业务正常运转**：滚动更新（RollingUpdate）逐批替换旧版本 Pod，服务始终在线；
- **一键回滚到历史版本**：每次更新保留版本记录，`kubectl rollout undo` 即可回退；
- **方便的伸缩扩展（应用伸缩，机器加减）、提供负载均衡**：一条命令水平扩缩副本数，配合 Service 提供集群内负载均衡；
- **有一个完善的生态**：Helm 包管理、Prometheus 监控、Ingress 网关、CI/CD 集成等，围绕 K8S 已形成庞大生态。

## 二、为什么需要它：三种应用部署方案的对比

### 2.1 传统部署方式

应用直接在物理机上部署，机器资源分配不好控制：出现 Bug 时，可能机器的大部分资源被某个应用占用，导致其他应用无法正常运行，**无法做到应用隔离**。一台机器跑一个应用又太浪费，跑多个应用则互相干扰。

### 2.2 虚拟机部署

在单个物理机上运行多个虚拟机，每个虚拟机都是完整独立的系统（自带内核与操作系统），隔离性好，但每个 VM 都要占一份完整的 OS 内存与磁盘，**性能损耗大**、启动慢（分钟级）、镜像体积大。

### 2.3 容器部署

所有容器共享主机的操作系统内核，容器本质上是「轻量级的虚拟机」（严格说是进程级隔离），**性能损耗小、启动快（秒级）、镜像体积小**，同时借助 cgroups/namespaces 实现**资源隔离**，CPU 和内存可按需分配（limit/requests）。容器解决了「打包与隔离」，但当容器从几个变成几百个，跨多台机器时，新问题来了：放哪台机器？挂了谁拉起？怎么扩缩？怎么对外暴露？——这正是 Kubernetes 要回答的。

三种方案可类比：传统部署是「一家人住一栋房子，互不设防」；虚拟机是「每家买一套房，带全套家具家电，贵但隔离彻底」；容器是「合租公寓，每人一个独立房间（隔离），共享厨房水电（内核），便宜灵活」。

```text
传统部署 —— 一台物理机，进程直接跑
┌───────────────────────────────────────────┐
│ 物理机  App A   App B   App C              │
│         ↑ 抢占 CPU/内存/端口，互相干扰      │
│ 操作系统 + 内核                             │
└───────────────────────────────────────────┘
隔离性: 无    资源利用率: 差    启动: 手动

虚拟机部署 —— 每台 VM 一整套 OS
┌───────────┬───────────┬───────────┐
│  App A    │  App B    │  App C    │
│  Guest OS │  Guest OS │  Guest OS │  ← 每份 OS 都吃内存和磁盘
├───────────┴───────────┴───────────┤
│            Hypervisor             │
│            宿主机内核              │
└───────────────────────────────────┘
隔离性: 强    资源开销: 大    启动: 分钟级

容器部署 —— 共享内核，进程级隔离
┌───────────┬───────────┬───────────┐
│  App A    │  App B    │  App C    │
│ (ns+cgrp) │ (ns+cgrp) │ (ns+cgrp) │  ← 只隔离视图与资源
├───────────┴───────────┴───────────┤
│        容器运行时 (containerd)      │
│            宿主机内核（共享）        │
└───────────────────────────────────┘
隔离性: 中等   资源开销: 小   启动: 秒级
```

图解说明：

- 三张图的差别只在「每个应用头顶上顶着多厚的东西」：传统部署什么都没有（所以互相打架），虚拟机顶着一整套 OS（所以又贵又慢），容器只顶着一层 namespace/cgroup。
- 容器共享内核意味着**内核漏洞是共享的风险面**，所以容器通常配合非 root 用户、只读文件系统、安全上下文一起用。
- 容器「轻」也带来了新问题：几百个容器散布在几十台机器上，谁来调度、挂了谁管——这正是 K8S 的入口。

### 2.4 什么时候需要 Kubernetes

（保留笔记原文的判断逻辑，稍作展开）

- 当你的应用只是跑在一台机器，直接一个 **docker + docker-compose** 就够了，方便轻松；
- 当你的应用需要跑在 3、4 台机器上，你依旧可以每台机器单独配置运行环境 + 负载均衡器，人肉还能管得过来；
- 当你的应用访问数不断增加，机器逐渐增加到十几台、上百台、上千台时，每次加机器、软件更新、版本回滚，都会变得非常麻烦、痛不欲生——再也不能把时间花在有价值的事情上，人生全浪费在那些没技术含量的重复性操作里。

这时候，Kubernetes 就可以一展身手了：K8S 为你提供**集中式的管理集群机器和应用**的能力，加机器、版本升级、版本回滚，都是一个命令的事，不停机的灰度更新，确保高可用、高性能、高扩展。规模越大、变更越频繁，K8S 的收益越明显；反过来，一两台机器的小项目引入 K8S 属于过度设计——引入它要付出学习成本、运维成本与资源开销，收益必须覆盖这些成本才划算。

### 2.5 Kubernetes 与 Docker Swarm 的对比

同属「容器编排」，Swarm 是 Docker 自带的轻量方案，K8S 是事实标准，两者的取舍很典型：

| 维度 | Kubernetes | Docker Swarm |
| --- | --- | --- |
| 定位 | 生产级、通用编排平台 | Docker 原生的轻量编排 |
| 安装与运维 | 组件多（控制面 + 节点），学习与运维成本高 | `docker swarm init` 一条命令，概念少 |
| 声明式 API | 完整（YAML + 控制器调谐） | 有（Compose 文件 + Service），但能力较简单 |
| 自愈能力 | 强：控制器 + 调度 + 探针 + 驱逐一整套 | 有基础重启与副本维持 |
| 滚动更新/回滚 | 原生 `rollout`、支持就绪探针与 maxSurge 策略 | 支持滚动更新，策略较简单 |
| 扩缩容 | 手动 scale + HPA 自动扩缩 | 手动 scale，自动能力弱 |
| 网络与服务发现 | Service/Ingress/CoreDNS/NetworkPolicy 体系完整 | 路由网格（routing mesh）内置，较简单 |
| 生态 | 极大：Helm、Prometheus、Istio、Argo… | 很小，基本只有 Docker 自身 |
| 适用场景 | 多团队、多集群、要求高可用与可扩展 | 小团队、几台机器、快速落地 |

```text
选型坐标（复杂度 vs 规模）

 复杂度
   ▲
   │                              ┌──────────────┐
   │                              │  Kubernetes  │ ← 规模大、团队多、需要生态
   │                       ┌──────┤              │
   │              ┌────────┤      └──────────────┘
   │      ┌───────┤ Swarm │
   │  ┌───┤       └───────┘
   │  │compose│
   └──┴────────┴──────────────────────────────────► 规模/机器数
      1~2台      3~10台        10台以上/多集群
```

图解说明：

- Swarm 的优势是「几乎没有学习成本」——会用 Docker Compose 就会用 Swarm，几台机器的场景非常划算。
- K8S 的优势不在「能编排」，而在「大规模下的可治理性」：RBAC、命名空间、配额、准入控制、庞大的生态。
- 现实中的常见路径是先用 compose 起步，团队和机器数上来后再迁到 K8S；反向迁移几乎没有意义。

## 三、集群架构：控制平面与工作节点

Kubernetes 集群由两类角色组成：

- **master（主节点 / 控制平面，Control Plane）**：主节点，控制平台，不需要很高性能，不跑业务任务，通常一个就行了；也可以开多个主节点来提高集群可用度（生产环境一般 3 个组成高可用控制平面）。所有「决策」——调度、扩缩、故障转移——都在这里发生。
- **worker（工作节点，Node）**：工作节点，可以是虚拟机或物理计算机，任务（业务容器）都在这里跑，机器性能需要好点；通常都有很多个，可以不断加机器扩大集群；每个工作节点由主节点管理。

打个比方：master 像「公司的管理层」，负责决策与协调；worker 像「一线员工」，实际干活。管理层可以精简，员工越多产能越大；但管理层不能倒，所以生产环境要让多个 master 互为备份。

### 3.1 Kubernetes 整体架构图

```mermaid
flowchart TB
    subgraph CP["控制平面 Control Plane（master）"]
        API["kube-apiserver<br/>唯一入口"]
        ETCD[("etcd<br/>集群状态")]
        SCH["kube-scheduler<br/>选节点"]
        CM["kube-controller-manager<br/>调谐循环"]
        CCM["cloud-controller-manager<br/>云厂商对接（可选）"]
        API --> ETCD
        API --- SCH
        API --- CM
        API --- CCM
    end
    subgraph N1["工作节点 Node 1"]
        K1["kubelet"]
        P1["kube-proxy"]
        R1["containerd / CRI-O"]
        POD1["Pod  Pod  Pod"]
        K1 --> R1 --> POD1
    end
    subgraph N2["工作节点 Node 2"]
        K2["kubelet"]
        P2["kube-proxy"]
        R2["containerd / CRI-O"]
        POD2["Pod  Pod  Pod"]
        K2 --> R2 --> POD2
    end
    CLI["kubectl / UI / CI"] --> API
    API <-->|List-Watch| K1
    API <-->|List-Watch| K2
    API <-->|List-Watch| P1
    API <-->|List-Watch| P2
```

图解说明：

- **apiserver 是唯一的枢纽**：图中所有连线都汇聚到它，其他组件之间**没有直接连线**——scheduler 不会去告诉 kubelet，kubelet 也不会去问 etcd。
- **etcd 只有 apiserver 能碰**：它是集群的唯一事实来源，备份 etcd = 备份集群。
- **kubelet 是节点上的总管家**：它通过 CRI（容器）、CNI（网络）、CSI（存储）三个标准接口把具体实现外包出去，所以运行时与网络插件可以自由替换。
- 控制平面自己**不跑业务 Pod**（生产通常给 master 打 `NoSchedule` 污点），它只做决策。

### 3.2 一次请求走过的路

```mermaid
sequenceDiagram
    participant U as kubectl
    participant A as kube-apiserver
    participant E as etcd
    participant S as scheduler
    participant C as controller-manager
    participant K as kubelet(节点)
    U->>A: apply -f deployment.yaml
    A->>A: 认证 → 授权 → 准入控制
    A->>E: 写入 Deployment 对象
    C-->>A: watch 到新 Deployment
    C->>A: 创建 ReplicaSet + Pod（无 nodeName）
    S-->>A: watch 到未调度 Pod
    S->>A: 绑定：写回 nodeName=node1
    K-->>A: watch 到"归我的 Pod"
    K->>K: 拉镜像 → 建容器 → 配网络 → 挂卷
    K->>A: 上报 Pod/Node 状态
```

图解说明：

- 注意方向：上面几步**全是"写回 apiserver"**，而不是组件之间互相调用，这就是 List-Watch 协同模式。
- 排查问题时可以顺着这条链路分段定位：etcd 里有没有（apiserver 层）→ 有没有 nodeName（调度层）→ kubelet 有没有拉起（节点层）。
- 控制器和调度器是两条独立的线：控制器负责「该有几个 Pod」，调度器负责「这些 Pod 放哪台机器」。

## 四、核心组件

### 4.1 控制平面（master）组件

- **kube-apiserver**：API 服务器，公开了 Kubernetes API。它是集群唯一的前门，所有组件（包括 kubectl、控制器、调度器、节点上的 kubelet）都通过它读写集群状态，认证、鉴权、准入控制也发生在这里。组件之间彼此不直接通信，都以 apiserver 为枢纽。
- **etcd**：键值数据库，可以作为保存 Kubernetes 所有集群数据的后台数据库——集群的全部「期望状态」与「实际状态」（Pod、Service、配置、密钥等）都持久化在 etcd 中。因此 etcd 是集群最需要备份、对一致性要求最高的组件，生产环境一般部署 3 或 5 节点的奇数集群。
- **kube-scheduler**：调度 Pod 到哪个节点运行。它监视新创建且未分配节点的 Pod，综合资源余量、亲和性/反亲和、污点与容忍等条件选出最合适的节点，只做「决定」不负责「执行」。
- **kube-controller-manager**：集群控制器。运行一组控制器进程，每个控制器是一个「调谐循环」：对比期望状态与实际状态，不一致就修正。例如 ReplicaSet 控制器保证副本数、Node 控制器处理节点失联、Deployment 控制器管理滚动更新。
- **cloud-controller-manager**（笔记中记为 cloud-controller）：与云服务商交互的控制器，把云上的资源操作（负载均衡、节点生命周期、路由等）代理给云厂商 API，使 Kubernetes 核心代码与云厂商解耦。自建机房没有这一层。

### 4.2 工作节点组件

- **kubelet**：每个节点上的「节点代理」，负责按 apiserver 下发的 Pod 规格创建、监控容器，汇报节点与 Pod 状态；容器挂掉由它拉起重启。
- **kube-proxy**：每个节点上的网络代理，维护 Service 的虚拟 IP（ClusterIP）到 Pod 的转发规则（iptables/IPVS 模式），让 Service 的负载均衡真正生效。
- **容器运行时（Container Runtime）**：真正拉起容器的组件，早期为 Docker，Kubernetes 1.24 起移除 dockershim，主流为 containerd、CRI-O（通过 CRI 接口对接）。

各组件协作的一条完整链路（以「部署一个应用」为例）：kubectl 提交 YAML → apiserver 校验后写入 etcd → Deployment 控制器发现没有 Pod，创建 ReplicaSet → ReplicaSet 控制器创建 Pod 对象（此时无节点）→ scheduler 为 Pod 选定节点并写回 → 对应节点的 kubelet 看到属于自己的 Pod，调用容器运行时拉起容器 → kubelet 上报状态，Service/kube-proxy 更新转发规则。理解这条链路，排查问题时就能沿着「etcd 里有没有 → 有没有调度 → kubelet 有没有拉起」逐段定位。

## 五、核心概念 Pod

**Pod**（豆荚）是 K8S 调度、管理的最小单位，一个 Pod 可以包含一个或多个容器，每个 Pod 有自己的虚拟 IP（集群内可直达）。一个工作节点可以有多个 pod，主节点会考量负载自动调度 pod 到哪个节点运行。同一 Pod 内的容器共享网络命名空间（同一 IP、可互相通过 localhost 访问）与存储卷，因此「一个 Pod 一个应用进程」是最常见形态；多容器 Pod 用于紧耦合的边车（sidecar）场景，如日志收集、服务网格代理。

Pod 是易逝的（ephemeral）：节点故障、扩缩容、滚动更新都会让 Pod 被销毁重建，重建后的 IP 与主机名都会变。所以 K8S 引入了更高层的对象来「养」Pod：

- **Deployment**：声明「要多少个无状态 Pod 副本、如何更新」，是最常用的管理 Pod 的控制器；
- **Service**：给一组 Pod 提供固定访问入口（ClusterIP/NodePort/LoadBalancer）与负载均衡，Pod IP 会变，Service IP 不会；
- **StatefulSet**：管理有状态应用，Pod 有稳定的主机名与存储（数据库、消息队列常用）；
- **DaemonSet**：每个节点各跑一个 Pod，用于日志采集、监控代理等；
- **Job/CronJob**：跑一次或定时跑批任务；
- **ConfigMap / Secret**：把配置与敏感信息和镜像解耦，注入 Pod；
- **Namespace**：集群内的资源分组与配额边界；
- **Ingress**：七层路由入口，把外部 HTTP(S) 流量按域名/路径转发到 Service。

初学阶段抓住「Pod / Deployment / Service」三个最小闭环即可读懂日常操作，其余对象在使用中按需补齐。

### 5.1 对象之间的「养」关系

```text
         ┌──────────────── Deployment ────────────────┐
         │  replicas: 3   策略: RollingUpdate          │
         │  selector: app=nginx  ← 必须与模板标签一致    │
         └───────────┬─────────────────────┬───────────┘
                     │ 拥有（ownerReferences）│
         ┌───────────▼──────────┐  ┌───────▼──────────┐
         │ ReplicaSet (rev 3)   │  │ ReplicaSet (rev2)│ ← 历史版本，留着回滚
         │  当前副本数 3         │  │  副本数 0        │
         └───────────┬──────────┘  └──────────────────┘
                     │ 拥有
        ┌────────────┼────────────┐
        ▼            ▼            ▼
     Pod-a1       Pod-a2       Pod-a3     ← 名字带随机后缀，IP 会变
     10.244.1.5   10.244.2.7   10.244.3.9

  Service (ClusterIP 10.96.0.10，DNS: nginx)
        │ selector: app=nginx  ← 靠标签找到上面 3 个 Pod
        └──► Endpoints: [10.244.1.5, 10.244.2.7, 10.244.3.9]
```

图解说明：

- **纵向是「拥有」关系**：Deployment 拥有 ReplicaSet，ReplicaSet 拥有 Pod，删除上层会级联删除下层（垃圾回收）。
- **横向是「引用」关系**：Service 不拥有任何 Pod，它只靠 `selector` 找标签匹配的 Pod，所以 Pod 换了它自动跟上。
- 老 ReplicaSet 副本数是 0 但对象还在，这就是 `kubectl rollout undo` 能回滚的物理基础。
- 「selector 与 template labels 必须一致」是这条链上最常见的错误来源——不一致时 Pod 会变成没人管的孤儿。

### 5.2 该用哪个控制器

```mermaid
flowchart TD
    A[我要跑一个应用] --> B{有状态吗?<br/>需要固定主机名/独立存储?}
    B -->|是| C[StatefulSet<br/>mysql / kafka / redis-cluster]
    B -->|否| D{要在每个节点上都跑一份?}
    D -->|是| E[DaemonSet<br/>日志采集 / 监控代理 / 网络插件]
    D -->|否| F{跑一次就结束?<br/>还是定时跑?}
    F -->|一次性| G[Job]
    F -->|定时| H[CronJob]
    F -->|长期运行| I[Deployment<br/>Web / RPC / 无状态服务]
```

图解说明：

- 绝大多数场景落在 **Deployment**，先默认选它，只有出现「需要稳定标识」或「需要独立存储」时才换 StatefulSet。
- DaemonSet 的副本数由节点数决定，`kubectl scale` 对它无效。
- Job/CronJob 的 Pod 跑完会变成 `Completed`，建议配 `ttlSecondsAfterFinished` 自动清理，否则会堆积大量已完成的 Pod。

## 六、典型用法：声明一个应用

K8S 的操作方式是「提交 YAML（期望状态）→ 控制器持续调谐」。以 Deployment 为例：

```yaml
# nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment        # Deployment 名称
spec:
  replicas: 3                   # 期望 3 个副本
  selector:
    matchLabels:
      app: nginx                # 管理所有 app=nginx 的 Pod
  template:                     # Pod 模板
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25       # 指定版本，生产避免使用 latest
        ports:
        - containerPort: 80
        resources:              # 资源分配：CPU/内存按需分配
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 256Mi
```

配套一个 Service，让这组 Pod 有稳定的访问入口：

```yaml
# nginx-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort                # 测试用 NodePort；生产常配 Ingress 或 LoadBalancer
  selector:
    app: nginx                  # 转发到 app=nginx 的 Pod
  ports:
  - port: 80                    # Service 端口
    targetPort: 80              # 容器端口
```

常用命令：

```bash
# 按 YAML 创建/应用资源
kubectl apply -f nginx-deployment.yaml -f nginx-service.yaml

# 查看部署与 Pod 状态
kubectl get deployments
kubectl get pods -o wide          # -o wide 显示所在节点与 Pod IP

# 扩缩容：3 -> 5 个副本，一条命令
kubectl scale deployment nginx-deployment --replicas=5

# 滚动更新镜像版本（灰度更新）
kubectl set image deployment/nginx-deployment nginx=nginx:1.26
kubectl rollout status deployment/nginx-deployment   # 观察滚动进度

# 一键回滚到历史版本
kubectl rollout undo deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment  # 查看更新历史

# 排查单个 Pod 的问题（最常用的三板斧）
kubectl describe pod <pod-name>        # 看 Events：调度失败、拉镜像失败的原因都在这
kubectl logs <pod-name> [-c 容器名]    # 看容器日志，--previous 看崩溃前的日志
kubectl exec -it <pod-name> -- sh      # 进入容器内排查
```

滚动更新过程中，Deployment 会按 `maxSurge`/`maxUnavailable` 策略逐批创建新版本 Pod、销毁旧版本 Pod，配合 readiness 探针保证不健康的 Pod 不接流量，业务无感；这就是「灰度更新、一键回滚」特性的落地方式。

## 七、常见问题与注意事项

1. **Pod 一直 Pending**：通常是集群资源不足（requests 放不下）、没有可匹配的节点（亲和性/污点）或 PVC 未绑定，用 `kubectl describe pod <name>` 看 Events 定位。
2. **Pod 反复重启（CrashLoopBackOff）**：容器启动即退出，先 `kubectl logs <pod> --previous` 看崩溃日志。
3. **镜像拉取失败（ImagePullBackOff）**：镜像名拼写、私有仓库凭据（imagePullSecrets）是两大主因。
4. **不要把状态丢在 Pod 里**：Pod 随时可能被重建/迁移，会话状态、文件要外置（数据库、对象存储、PV）或使用 StatefulSet + 持久卷。
5. **requests 与 limits 要设置**：不设 requests 的 Pod 调度无依据，节点容易超卖；不设 limits 的 Pod 可能吃光节点资源拖垮邻居。数值先用低配试跑，按监控逐步调整。
6. **生产环境建议**：控制平面 3 节点高可用、etcd 定期备份、避免使用 latest 镜像、用 Namespace 隔离环境并配资源配额。
7. **版本敏感**：K8S 版本迭代很快（每年约 3 个小版本），dockershim 移除（1.24）、PodSecurityPolicy 移除等都是重大变更，学习与生产部署请以所用版本的官方文档为准。

### 7.1 排查决策树：Pod 起不来怎么办

```mermaid
flowchart TD
    A[kubectl get pods<br/>状态不对] --> B{STATUS 是什么?}
    B -->|Pending| C[看 describe Events<br/>0/N nodes are available]
    C --> C1{原因}
    C1 -->|资源不足| C2[改 requests 或加节点]
    C1 -->|污点/亲和性不匹配| C3[改 toleration / nodeSelector]
    C1 -->|PVC 未绑定| C4[查 StorageClass / PV]
    B -->|ImagePullBackOff| D[镜像名写错?<br/>私有仓库缺 imagePullSecrets?<br/>节点连不上仓库?]
    B -->|CrashLoopBackOff| E[kubectl logs --previous<br/>看崩溃前日志]
    E --> E1[配置缺失 / 端口冲突 / 依赖不可用]
    B -->|Terminating 卡住| F[kubelet 挂了?<br/>节点宕机? finalizer 未清?]
    B -->|Running 但 0/1| G[readinessProbe 失败<br/>看 describe + logs]
```

图解说明：

- 第一步永远是 `kubectl describe pod <name>`，**Events 一栏**基本直接给出答案，不要盲猜。
- `Pending` 是"还没被调度"，`ImagePullBackOff` 是"调度好了但拉不到镜像"，`CrashLoopBackOff` 是"起来了但又退出"——三者的责任方完全不同。
- `Running 但 READY 0/1` 说明容器活着但没通过就绪探针，此时它**不会进 Service 的 Endpoints**，表现为"服务偶发 502"。
- 任何"删了 Pod 就好了"的做法都只是掩盖问题：Pod 会被重建，根因不改就一定会复发。

## 八、小结

Kubernetes 是 Google 基于 Borg 经验开源的容器编排系统：它以「声明式 API + 控制器调谐」为方法论，把容器化的应用托管到由 master（apiserver、etcd、scheduler、controller-manager）与 worker（kubelet、kube-proxy、容器运行时）组成的集群上。学习路径上，建议先理解「三种部署方案对比」明确它解决的问题，再抓住 Pod / Deployment / Service 三个最小闭环概念动手实践（可用 minikube/kind 本地起集群），之后再逐步深入调度、网络、存储与高可用架构。最后记住它的适用边界：机器少、变更少时不必上 K8S；机器多、变更频繁、追求高可用与弹性时，K8S 才能把重复劳动交给系统，把时间还给真正有价值的工作。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
