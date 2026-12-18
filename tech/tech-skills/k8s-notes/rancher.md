---
title: Rancher
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# Rancher

> **一句话**：Rancher 是「Kubernetes 之上的多集群管理控制面」——用一套 Web 控制台统一纳管多套集群、认证授权与应用商店；它不替代 K8s，而是让 K8s 在多集群、多团队下变得可治理。

Rancher

## 1. 背景与是什么

在只有一套 Kubernetes（K8s）集群的时候，运维人员直接用 `kubectl` 加 YAML 文件就能完成绝大部分工作。但当集群数量变成几套、十几套，团队成员变成几十人，问题就集中爆发了：

- 每套集群的 kubeconfig 分散在个人电脑里，权限无从统一回收；
- 研发、测试、运维看到的视图不一样，命名空间（Namespace）谁该有权限全靠口头约定；
- 集群版本、组件状态、证书过期时间没有统一面板，只能逐台登录排查；
- 常见的中间件（监控、日志、Ingress 控制器）要在每套集群重复安装一遍。

**Rancher** 就是为解决这些问题而生的开源容器管理平台。它本身不是 Kubernetes 的替代品，而是一个「Kubernetes 之上」的多集群管理控制面：把多套集群（可以是它自己用 RKE/RKE2/k3s 创建的，也可以是已经存在的原生集群、EKS、ACK 等托管集群）统一纳管到一套 Web 控制台里，提供统一的认证授权、集群生命周期管理、应用商店（Helm Chart）、监控告警与命令行工具（`kubectl` Shell）。

从架构上看，Rancher 由两部分组成：

- **Rancher Server**：控制面，运行在某个 Kubernetes 集群中（这套集群在 Rancher 里称为 *local* 集群），负责 UI、API、认证、集群编排。
- **Rancher Agent / Cluster Agent**：以 Deployment 形式跑在被纳管的下游集群（*Downstream Cluster*）里，通过长连接主动连回 Rancher Server。**注意连接方向是 Agent → Server**，因此下游集群可以位于私网或 NAT 之后，不需要 Rancher Server 能反查到下游集群，只要下游能访问 Server 的 443 端口即可。

```mermaid
flowchart TB
    U["浏览器 / kubectl<br/>（用户、CI）"]
    subgraph LOCAL["local 集群（承载 Rancher Server 自身）"]
        LB["Ingress / LoadBalancer<br/>rancher.example.com:443"]
        RS["Rancher Server<br/>UI · API · 认证 · 集群编排"]
        DB[("local 集群的 etcd<br/>+ cattle-system Secret<br/>= Rancher 全部状态")]
        LB --> RS --> DB
    end
    subgraph D1["下游集群 A（生产，自建 RKE2）"]
        A1["cattle-cluster-agent"]
        A2["cattle-node-agent"]
        A3["业务 Pod"]
    end
    subgraph D2["下游集群 B（云托管 EKS/ACK）"]
        B1["cattle-cluster-agent"]
        B2["业务 Pod"]
    end
    subgraph D3["下游集群 C（测试，私网 / NAT 后）"]
        C1["cattle-cluster-agent"]
        C2["业务 Pod"]
    end
    U -->|HTTPS 443| LB
    A1 -.->|主动回连 443，长连接| LB
    B1 -.->|主动回连 443| LB
    C1 -.->|主动回连 443| LB
    A1 --> A3
    B1 --> B2
    C1 --> C2
```

图解说明：

- **所有连线都是单向的「下游 → Server」**（虚线），Server 不会主动去连下游集群——这就是下游可以放在私网/NAT 之后的根本原因。
- 唯一必须保证的是：**下游集群的每个节点都能访问 Rancher Server 的 443**，且证书被信任，否则 Agent 握手失败、集群状态一直 Pending。
- local 集群既是 Rancher 的「家」，也是它的**单点**：etcd 与 `cattle-system` Secret 里存着所有集群的注册信息，备份要同时覆盖这两份。
- Agent 分两种：`cattle-cluster-agent`（集群级，负责与 Server 通信、执行集群操作）和 `cattle-node-agent`（节点级，做节点管理），排障时要看对应的那一个。

```mermaid
sequenceDiagram
    participant U as 你（浏览器）
    participant S as Rancher Server
    participant D as 下游集群
    participant CA as cattle-cluster-agent
    U->>S: 登录 UI，选择「导入已有集群」
    S-->>U: 生成导入清单 URL<br/>https://<host>/v3/import/xxxx.yaml
    U->>D: 在下游集群执行 kubectl apply -f 该清单
    D->>D: 创建 cattle-system 命名空间 + Agent Deployment
    D->>CA: 拉起 cattle-cluster-agent / cattle-node-agent
    CA->>S: 主动建立 TLS 长连接（443）并出示注册凭据
    S-->>CA: 校验通过，返回集群信息
    CA-->>D: watch 本集群资源变化，按需回传
    S-->>U: 集群状态变为 Active，可通过 UI/kubectl 操作
    Note over CA,S: 连接方向永远是 Agent → Server
```

图解说明：

- 导入过程只有**一次「人为执行」**：把 Rancher 生成的那条 `kubectl apply` 命令跑到目标集群上，其余全自动。
- 清单里的内容就是「在目标集群装两个 Agent」，所以导入需要目标集群的**管理员权限**。
- 状态一直 `Pending` 的排查顺序：下游节点能否 `curl -k https://<rancher-host>/` → Server URL 是否写成了 `localhost` → 自签证书是否被信任 → 防火墙是否放行 443。
- Agent 是长连接，一旦断开（网络抖动、Server 重启）会自动重连；Server 升级期间下游集群会短暂显示不健康，属正常现象。

## 2. 核心概念

### 2.1 集群（Cluster）与 local 集群

Rancher 中的集群分两类：

1. **local 集群**：承载 Rancher Server 自身组件的集群，是 Rancher 的「家」。
2. **下游集群**：被 Rancher 管理的业务集群，可以是自定义（Custom，由 RKE/RKE2/k3s 节点组成）、导入（Imported，已存在的集群）、托管（Hosted，调用云厂商 API 创建）。

### 2.2 项目（Project）与命名空间

Rancher 在 Namespace 之上又加了一层「Project」的概念。Project 是一组 Namespace 的集合，权限（RoleBinding）和资源配额可以挂在 Project 上，再由 Project 继承给其下所有 Namespace。这样就不必为每个 Namespace 单独配置一遍权限。

> 说明：Project 是 Rancher 特有的概念，不是 Kubernetes 原生对象；用 `kubectl` 操作时看不到它，只能看到它带出来的 Namespace 和 RBAC 对象。

```text
Rancher 的四层授权模型（自上而下逐层收窄）

  ┌─ 全局 Global Role ────────────────────────────────────────┐
  │  决定：能否管理集群 / 创建集群 / 是否管理员                   │
  │  例：alice = Standard User（能看能管自己被授权的项目）        │
  └───────────────────────────┬───────────────────────────────┘
                              ▼
  ┌─ 集群 Cluster ───────────────────────────────────────────┐
  │  生产集群 order-prod      测试集群 order-test             │
  └─────────────┬──────────────────────────┬─────────────────┘
                ▼                          ▼
  ┌─ 项目 Project（Rancher 独有）──┐  ┌─ 项目 Project ──────┐
  │  order（订单业务线）          │  │  pay（支付业务线）   │
  │  项目角色: 编辑 / 只读 / 所有者  │  │  成员: bob=编辑      │
  │  配额可挂在这里或下面           │  │                    │
  └───┬───────────┬───────────┬───┘  └────────────────────┘
      ▼           ▼           ▼
  ┌─ Namespace（K8s 原生）──────────────────────────────┐
  │  order-dev    order-test    order-prod              │
  │  ResourceQuota 挂在这一层，限制单个环境资源总量        │
  │  RBAC: Rancher 自动生成 RoleBinding 继承项目角色      │
  └─────────────────────────────────────────────────────┘
      │
      ▼   kubectl 只能看到这一层往下（Namespace / RoleBinding / Pod）
```

图解说明：

- Project 的价值是**批量授权**：给项目加一次成员，其下所有 Namespace 自动继承，不必逐个配 RoleBinding。
- Project **不是 K8s 对象**，所以 `kubectl` 看不到它；Rancher 会把它翻译成各 Namespace 里的 RoleBinding——这就是「用 kubectl 也能看到权限」的原理。
- 配额（ResourceQuota）通常挂在**Namespace 层**而不是 Project 层，因为不同环境的资源额度需要分别控制。
- 常见组织方式是「项目对应业务线、Namespace 对应环境」，命名统一为 `<业务>-<环境>`，便于脚本与告警按前缀匹配。

### 2.3 用户、认证与授权

Rancher 支持本地用户，也支持对接外部身份源（LDAP、Active Directory、SAML、OIDC 等，具体可用项以具体版本为准）。用户可以分两类授权：

- **全局角色（Global Role）**：决定能否管理集群、能否创建集群、是否管理员。
- **项目角色（Project Role）**：决定在某个 Project 内是只读、可编辑还是所有者。

认证授权统一之后，Rancher 会生成带有效期的 kubeconfig，研发人员通过 Rancher UI 的「Kubeconfig File」或 `kubectl` Shell 访问集群，无需再分发原始 kubeconfig。

### 2.4 应用商店与 Helm

Rancher 内置 Chart 仓库（早期版本自带 `rancher-charts` 等仓库，新版本改为需要自行配置仓库地址，具体以版本为准），可以在 UI 上以表单方式填写 values 完成 Helm Release 的安装和升级，降低了不熟悉 Helm 命令行的同学的使用门槛。

## 3. 安装与部署

两种部署方式的取舍（先选对方式，再看命令）：

```text
Docker 单容器                              Helm 装进高可用 K8s
──────────────────────────                  ──────────────────────────
  一台机器                                    3 节点小集群（RKE2 / k3s）
  ┌────────────────────────┐                  ┌────────────────────────┐
  │ docker run --privileged │                  │ Ingress / LoadBalancer │
  │  rancher/rancher:vX     │                  │         ↓              │
  │  80 / 443               │                  │ Rancher Pod × 3         │
  │  -v /opt/rancher/data    │                  │  ↓                     │
  │     :/var/lib/rancher   │                  │ local 集群 etcd        │
  └────────────────────────┘                  └────────────────────────┘

  ✓ 一条命令，5 分钟上手                       ✓ 高可用：挂一个 Pod 服务不中断
  ✓ 适合体验 / 演示 / 临时验证                  ✓ 备份 = 备份 etcd + Secret，成熟方案
  ✗ 单点：机器挂了 Rancher 没了                ✓ 升级走 helm upgrade，路径清晰
  ✗ --privileged ≈ 宿主机 root                 ✗ 需要先有一套可用 K8s + 域名 + 证书
  ✗ 备份靠 tar 数据目录（要停容器）             ✗ 首次搭建成本高
  ✗ 升级跨版本迁移容易失败

  必做：锁定版本标签 + 挂出 /var/lib/rancher     必做：域名可解析 + TLS 证书被下游信任
```

图解说明：

- 单容器方式最大的风险是**「容器即数据」**：不挂 `-v /var/lib/rancher`，容器一删所有集群注册信息、用户、权限全丢。
- `--privileged` 等价于把宿主机 root 交给容器，只适合测试环境；生产应走 Helm，并限制谁能登录承载 Rancher 的机器。
- 无论哪种方式，**都要锁定版本标签**：`stable` 是滚动标签，会随厂商发布变化，升级行为不可预测。
- Helm 方式的状态落在**两份**里——etcd（含 CRD）与 `cattle-system` 的 Secret（集群注册 token、证书），备份必须覆盖两者。

### 3.1 单容器快速体验（Docker 方式）

原文记录的正是最常见的快速上手方式：直接拉镜像、起容器。

```bash
# 拉取 stable 通道镜像（跟随厂商的稳定版标签）
docker pull rancher/rancher:stable

# 以特权模式后台启动，映射 80/443，配置自动重启
sudo docker run --privileged -d --restart=unless-stopped -p 80:80 -p 443:443 rancher/rancher:stable
```

如果需要锁定版本（生产环境强烈建议锁定），把标签换成具体版本号：

```bash
# 指定版本 v2.5.2 启动
sudo docker run --privileged -d --restart=unless-stopped -p 80:80 -p 443:443 rancher/rancher:v2.5.2
```

对这两条命令逐项说明：

| 参数 | 作用 | 说明 |
| --- | --- | --- |
| `--privileged` | 特权模式 | Rancher 容器内需要挂载/操作宿主机文件系统与网络命名空间来管理集群，官方 Docker 安装文档要求加该参数。它等价于给了容器近乎宿主机 root 的能力，**只在测试/体验环境这样用**，生产环境应改用 Helm 安装到 Kubernetes 中，并限制谁能访问这台宿主机 |
| `-d` | 后台运行 | 容器脱离终端 |
| `--restart=unless-stopped` | 重启策略 | 宿主机重启或容器异常退出时自动拉起；手动 `docker stop` 停止的不会自动重启 |
| `-p 80:80 -p 443:443` | 端口映射 | Rancher UI/API 通过 80 与 443 暴露；80 通常只做跳转，务必保证 443 可达 |

镜像标签的选择需要留意：`stable` 是滚动标签，会随厂商发布变化；`v2.5.2` 这类语义化标签是固定版本。不同版本的 Rancher 支持的 Kubernetes 版本、UI 布局、命令行工具名都可能不同，**版本敏感行为一律以具体版本为准**。

### 3.2 数据持久化

Docker 单容器方式最大的风险是**容器即数据**：Rancher 的数据库、集群信息、用户配置都在容器内，容器被删掉就全部丢失。因此至少要把数据目录挂出来：

```bash
# 把容器内 /var/lib/rancher 持久化到宿主机目录，升级/重建容器不丢数据
sudo docker run --privileged -d --restart=unless-stopped \
  -p 80:80 -p 443:443 \
  -v /opt/rancher/data:/var/lib/rancher \
  rancher/rancher:v2.5.2
```

### 3.3 生产环境：Helm 安装

生产环境推荐把 Rancher Server 装进一套高可用 Kubernetes（通常用 RKE2/k3s 搭一套 3 节点的小集群专门承载 Rancher），大致流程是：

```bash
# 1. 添加 Rancher 官方 Helm 仓库（仓库地址以官方文档为准）
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update

# 2. 创建命名空间
kubectl create namespace cattle-system

# 3. 安装（cert-manager、hostname、replicas 等按实际情况设置）
helm install rancher rancher-stable/rancher \
  --namespace cattle-system \
  --set hostname=rancher.example.com \
  --set replicas=3
```

要点：

- 必须有一个**可解析的域名**指向 Rancher 的入口（Ingress 或 LoadBalancer），并且该入口要能被所有下游集群的节点访问到，否则 Agent 无法回连。
- TLS 证书要么用 cert-manager 自动签发，要么提供自有证书；自签证书需要让下游集群信任其 CA，否则 Agent 握手会失败。
- 备份：Rancher 的状态都落在 Kubernetes 的 etcd 里，备份策略按 etcd 备份来做。

## 4. 首次登录与基本使用

容器起来之后（首次启动要初始化数据库，通常需要几分钟），用浏览器访问 `https://<宿主机IP>`：

1. 首次访问会提示**自签名证书不受信任**，可以选择在浏览器中继续，或导入自建 CA。
2. 设置 `admin` 密码，并确认 Server URL（下游集群 Agent 回连用的地址，务必填成下游集群可达的域名或 IP，而不是 `localhost`）。
3. 登录后进入 Dashboard，可看到 local 集群与集群列表。

常用运维动作：

```bash
# 查看容器日志，定位启动失败原因
docker logs -f <容器名或ID>

# 忘记 admin 密码时重置（容器内自带 reset-password 工具，输出随机密码）
docker exec -it <容器名或ID> reset-password
```

> 重置密码的具体命令随版本有差异（较新版本还要求确认 UI 上存在对应用户），遇到不一致时以所用版本的官方文档为准。

导入已有集群的流程：UI 中选择「添加集群 → 导入已有集群」，Rancher 会生成一段 `kubectl apply -f https://<rancher-host>/v3/import/xxxx.yaml` 命令，在目标集群上执行即可；执行后 `cattle-cluster-agent` 与 `cattle-node-agent` 会在 `cattle-system` 命名空间启动，状态变为 Active。

## 5. 典型示例：一条命令完成部署 + 验证

```bash
# 1) 拉镜像并启动（原文命令，锁定版本）
docker pull rancher/rancher:v2.5.2
sudo docker run --privileged -d --restart=unless-stopped -p 80:80 -p 443:443 rancher/rancher:v2.5.2

# 2) 确认容器处于 Up 状态
docker ps | grep rancher
# 输出示例：
# 3f2a1c9d7b6e  rancher/rancher:v2.5.2  "entrypoint.sh"  2 minutes ago  Up 2 minutes  0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp  focused_fermat

# 3) 观察启动日志，直到出现监听地址
docker logs -f focused_fermat
# 输出示例（节选）：
# 2023/xx/xx 10:00:01 [INFO] Rancher version v2.5.2 (abcdef1) is starting
# 2023/xx/xx 10:00:05 [INFO] Listening on :443

# 4) 验证端口已监听
ss -lntp | grep -E ':80|:443'
# 输出示例：
# LISTEN 0 4096 0.0.0.0:443 0.0.0.0:*  users:(("docker-proxy",pid=1234,fd=4))
```

浏览器打开 `https://<宿主机IP>`，完成初始化即表示安装成功。

## 6. 常见问题与注意事项

**（1）启动很慢、页面一直转圈**
首次启动要建库、做初始化，通常 1～5 分钟；若超过十分钟仍无响应，先看 `docker logs` 是否有端口占用、证书生成失败等错误。

**（2）端口被占用**
宿主机上已有 nginx/Apache 占用 80/443 时容器会直接退出。现象是 `docker ps` 看不到容器、`docker ps -a` 显示 Exited。解决：停掉占用进程，或改映射端口（例如 `-p 8080:80 -p 8443:443`），但要保证 Rancher Server URL 与实际暴露端口一致。

**（3）下游集群状态一直 Pending / Agent 连不上**
最常见原因是 Server URL 填成了内网不可达地址，或自签证书未被信任，或防火墙拦了 443。可以先在下游节点上 `curl -k https://<rancher-host>/` 验证连通性。

**（4）`--privileged` 的安全代价**
特权容器可以逃逸到宿主机，等价于把宿主机 root 交给容器。除测试环境外，应通过 Helm 方式部署，并限制 Rancher 节点的登录权限与网络暴露面。

**（5）升级不能跨大版本跳**
Rancher 升级需要按官方给出的升级路径逐版本进行（例如先升到某个中间版本再升目标版本），并且升级前必须备份 etcd 与持久化数据。直接从旧版本跳到最新版极易导致数据库迁移失败。

**（6）资源不足**
Rancher Server 需要一定内存，官方对单容器安装给出的下限通常在 4GB 左右（以具体版本文档为准）。内存不足时容器会被 OOM Kill，表现为容器反复重启。

**（7）时间不同步**
Rancher Server 与下游节点时间差过大时，证书校验与 token 校验都会失败，导致 Agent 反复重连。保证 NTP 同步。

**（8）镜像拉取失败**
国内网络环境下拉取 Docker Hub 镜像可能超时，可配置镜像加速器或离线导入镜像（`docker save` / `docker load`）。

## 7. 进阶：日常运维与协作

### 7.1 Rancher 与 kubectl 的分工

Rancher 并不能替代 `kubectl`。实际工作中的分工通常是：

- **Rancher 负责「面」上的事**：多集群纳管、用户与权限、集群创建与升级、应用商店安装、整体健康视图；
- **kubectl 负责「点」上的事**：具体资源的排查（`describe`/`logs`/`exec`）、批量脚本化操作、精细的 YAML 变更。

Rancher 提供两种把两者衔接起来的方式：一是在 UI 的集群页面打开 **Kubectl Shell**，直接在浏览器里执行命令（适合临时排查，权限受当前登录用户限制）；二是下载 **kubeconfig 文件**到本地，命令与原生集群完全一致。下载的 kubeconfig 里通常带认证信息与有效期，过期后需要重新获取，这一点在 CI/CD 里尤其要注意（不要把过期的 kubeconfig 硬编码进流水线）。

### 7.2 备份与恢复

Rancher 的状态是整个平台的「大脑」，一旦丢失，所有集群的注册信息、用户、项目、权限配置都要重做，代价极高。备份策略要按部署方式区分：

**单容器（Docker）方式**：所有数据都在持久化目录里，最简单的备份就是打包该目录。

```bash
# 停止写入后打包数据目录（建议在维护窗口内执行）
docker stop <容器名>
sudo tar -czf rancher-data-$(date +%F).tar.gz -C /opt/rancher data
docker start <容器名>
```

恢复时：停容器 → 清空数据目录 → 解压备份 → 启动容器 → 用浏览器确认集群列表与用户都还在。

**Helm / 高可用方式**：Rancher Server 本身跑在 Kubernetes 上，核心状态有两份——一是 etcd 里的集群对象（含 CRD），二是 `cattle-system` 命名空间里的 Secret（保存集群注册 token、证书等）。所以备份要覆盖 etcd 快照与该命名空间的 Secret，两者缺一不可。

**恢复顺序**也很关键：先恢复 Rancher Server 并确认它正常启动，再观察下游集群的 Agent 是否自动重连；若长时间重连不上，可以删除下游集群里旧的 `cattle-cluster-agent`，再从 UI 重新生成导入清单执行一次。

```mermaid
flowchart TD
    A[备份 Rancher] --> B{部署方式}
    B -->|Docker 单容器| C["① docker stop 容器<br/>② tar 打包 /opt/rancher/data<br/>③ docker start 容器"]
    B -->|Helm / 高可用| D["① etcdctl snapshot save<br/>② 导出 cattle-system 的 Secret<br/>③ 记录当前 chart 版本与 values"]
    C --> E[备份产物: 一个 tar 包]
    D --> F["备份产物: etcd 快照 + Secret yaml + 版本记录"]
    E --> G[恢复]
    F --> G
    G --> H{恢复方式}
    H -->|Docker| H1["停容器 → 清空数据目录 → 解压 → 启动"]
    H -->|Helm| H2["恢复 etcd 快照<br/>→ 重装同版本 chart<br/>→ 恢复 cattle-system Secret"]
    H1 --> I["确认 Rancher Server 正常启动<br/>UI 可登录、集群列表还在"]
    H2 --> I
    I --> J{下游 Agent 自动重连了吗?}
    J -->|是| K[✅ 恢复完成]
    J -->|否| L["删除下游旧的 cattle-cluster-agent<br/>→ UI 重新生成导入清单<br/>→ 在下游执行一次 kubectl apply"]
    L --> K
```

图解说明：

- 备份前要先**确认备份了哪两份状态**：Helm 方式的 etcd 快照与 `cattle-system` Secret 缺一不可，只有其一会导致恢复后集群列表或认证全丢。
- **版本记录很重要**：恢复时必须重装**与备份时相同版本**的 chart，跨版本恢复会因数据库迁移脚本不连续而失败。
- 恢复顺序不能颠倒：先让 Server 起来，再看 Agent——Agent 是主动回连的，Server 不健康时它们会一直重试。
- 「删掉旧 Agent 重新导入」是最后手段，因为会丢失 Agent 侧缓存的集群凭据，但通常比重建整个 Rancher 便宜得多。

### 7.3 升级

升级是 Rancher 运维里最容易出事故的环节，原则有三条：

1. **先看升级矩阵**：Rancher 版本与可管理的 Kubernetes 版本是配套的，跨版本升级 Kubernetes 之前必须确认当前 Rancher 版本是否支持目标版本；
2. **不能跳版本**：升级路径通常要求逐版本进行（例如从 2.5 升到 2.7，需要经过中间版本），直接跳会因数据库迁移脚本不连续而失败；
3. **先备份再升级**：备份方式见上一节，升级失败时靠它回滚。

Helm 方式升级示例（实际 chart 仓库与参数以版本为准）：

```bash
# 更新仓库并查看可用版本
helm repo update
helm search repo rancher-stable/rancher --versions | head -20

# 升级到目标版本
helm upgrade rancher rancher-stable/rancher \
  --namespace cattle-system \
  --version <目标版本> \
  --reuse-values
```

升级完成后重点确认：local 集群状态为 Active、所有下游集群仍为 Active、`cattle-cluster-agent` 无反复重启、UI 可正常登录。

```mermaid
flowchart TD
    A[想升级 Rancher] --> B["① 查升级矩阵<br/>当前版本 → 目标版本是否直连可达?"]
    B --> C{支持跳版本吗?}
    C -->|否| D["② 拆成逐版本路径<br/>2.5 → 2.6 → 2.7"]
    C -->|是| E
    D --> E["③ 全量备份<br/>etcd 快照 + cattle-system Secret<br/>+ 记录当前 chart 版本与 values"]
    E --> F{目标 K8s 版本<br/>在支持范围内?}
    F -->|否| G["先升 Rancher 或先升 K8s<br/>按官方矩阵顺序"]
    F -->|是| H["④ helm repo update<br/>helm search repo ... --versions"]
    H --> I["⑤ helm upgrade --version &lt;目标&gt; --reuse-values"]
    I --> J{升级成功?}
    J -->|失败| K["helm rollback 或用备份恢复<br/>（务必先备份）"]
    J -->|成功| L["⑥ 验收清单"]
    L --> L1[local 集群 Active]
    L --> L2[所有下游集群 Active]
    L --> L3[cattle-cluster-agent 无反复重启]
    L --> L4[UI 可登录 / kubeconfig 可用]
    L1 --> M[✅ 完成]
    L2 --> M
    L3 --> M
    L4 --> M
    G --> E
```

图解说明：

- 升级是 Rancher 运维里**最容易出事故**的环节，三条铁律：看矩阵、不跳版本、先备份。
- 「不跳版本」的原因在数据库迁移脚本：每个版本的迁移只覆盖相邻版本，直接跳会因脚本不连续而失败且难以回滚。
- 升级 Rancher 与升级 Kubernetes 是**两件事**，要按官方矩阵确认顺序——Rancher 版本决定它能管哪些版本的 K8s。
- 验收不要只看 UI 能登录：下游集群的 Agent 是否稳定、kubeconfig 是否还能用，才是真正影响业务的地方。

### 7.4 多租户与命名空间组织

在 Rancher 里做多租户，常见的组织方式是「项目对应团队、命名空间对应环境或子系统」：

- 每个业务线一个 Project（如 `order`、`pay`）；
- Project 下按环境建 Namespace（`order-dev`、`order-test`、`order-prod`）；
- 权限挂在 Project 上，成员加入项目即获得其下所有 Namespace 的对应权限；
- 配额（ResourceQuota）挂在 Namespace 上，限制单个环境的资源总量，避免测试环境吃光集群。

这套划分和纯 Kubernetes 的 Namespace 治理思路是一致的，只是 Rancher 多了 Project 这一层做批量授权。命名规范建议统一（例如 `<业务>-<环境>`），这样既能写批量脚本，也便于按前缀做配额与告警规则。

### 7.5 可观测性

Rancher 本身不带监控采集，需要额外安装基于 Prometheus/Grafana 的监控组件（通常在 UI 的「集群工具/应用商店」里安装，名称与可用版本以具体版本为准），日志采集同理。安装这类组件时要注意两点：

- 采集组件本身很吃资源（尤其是日志采集与长期存储），需要预留节点资源或限定采集范围；
- 监控数据默认存在集群内，Rancher Server 本身不保存历史指标，升级或重装 Rancher 不会丢监控数据，但重装监控组件会。

### 7.6 常见名词对照

| Rancher 中的说法 | Kubernetes 原生概念 | 说明 |
| --- | --- | --- |
| 集群（Cluster） | Kubernetes 集群 | local 集群是 Rancher 自己所在的那套 |
| 项目（Project） | 无对应原生对象 | 一组 Namespace 的集合，用于批量授权 |
| 命名空间（Namespace） | Namespace | 完全一致，Rancher 只是在上面加了项目层 |
| 工作负载（Workload） | Deployment / StatefulSet / DaemonSet 等 | Rancher 按「工作负载」分类展示 |
| 应用商店（Apps / Charts） | Helm Chart | Rancher 对 Helm 的可视化封装 |
| 集群工具（Cluster Tools） | 一组预置的 Helm 应用 | 如监控、日志、Ingress 控制器 |

理解这张表之后，Rancher 的 UI 操作就能和 `kubectl` 命令一一对应起来，遇到 UI 做不到的事，直接用 kubectl 即可。

## 8. 小结

- Rancher 是 Kubernetes 之上的多集群管理平台，核心价值是**统一入口、统一认证授权、集群生命周期管理、应用商店**。
- 架构上是 Rancher Server（跑在 local 集群）+ 各下游集群的 Agent，Agent 主动回连 Server。
- Docker 单容器方式（`docker pull` + `docker run --privileged ...`）适合快速体验，务必锁定版本、持久化 `/var/lib/rancher`；生产环境用 Helm 部署到高可用 K8s。
- 常见坑集中在端口占用、Server URL 不可达、证书不受信任、`--privileged` 安全风险与升级路径上。
- 版本差异较大，任何参数与行为都应「以具体版本为准」。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
