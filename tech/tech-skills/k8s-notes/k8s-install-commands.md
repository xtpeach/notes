---
title: k8s安装命令
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# k8s安装命令

k8s安装命令

> **一句话**：kubeadm 只负责引导控制平面，主线是「环境准备四件套 → 装三件套 → init Master → 装 CNI → Worker join → 验证」，其中最常见的失败是**忘了装网络插件**导致 Node 一直 NotReady。

> 本篇整理自一份基于 **kubeadm + CentOS 7 + Kubernetes 1.20.x** 的安装操作记录。原文所有命令**原样保留**，并补充了每一步的目的、验证方法与排错思路。
>
> **版本提醒**：Kubernetes 1.20 与 CentOS 7 均已停止官方维护，本记录适合复盘与离线环境参考；实际部署请以目标版本的官方文档为准，不要直接照抄。

## 一、背景与整体思路

kubeadm 是 Kubernetes 官方提供的集群引导工具，它**只负责引导控制平面**，不负责装容器运行时、网络插件和负载均衡。完整的一次安装通常包含这些环节：

```
1. 环境准备（hostname、hosts、SELinux、swap、yum 源）
2. 安装 kubelet / kubeadm / kubectl 三件套
3. 初始化 Master（kubeadm init 或等价脚本）
4. 安装网络插件（CNI，如 flannel / calico / cilium）
5. 加入 Worker（kubeadm join）
6. 验证与日常 kubectl 操作
```

```mermaid
flowchart TD
    A[开始] --> B[1 环境准备<br/>hostname / hosts / SELinux / swap / yum 源]
    B --> C[2 安装三件套<br/>kubelet kubeadm kubectl 同版本]
    C --> D[3 kubeadm init 初始化 Master<br/>静态 Pod 起控制平面 + 生成证书]
    D --> E[4 安装网络插件 CNI<br/>flannel / calico / cilium]
    E --> F[5 Worker 执行 kubeadm join]
    F --> G[6 验证 get nodes / get pods -A]
    G --> H{全部 Ready?}
    H -->|否| I[查 kubelet 日志 / Events<br/>最常见：CNI 未就绪]
    I --> E
    H -->|是| J[集群可用]
    C -.kubelet 在 init 之前反复重启<br/>属正常现象.-> D
```

图解说明：

- 顺序不能乱：**没有 CNI，Node 会一直 NotReady，CoreDNS 也会卡在 Pending**，所以第 4 步是「init 成功但集群不可用」的分界点。
- `kubelet` 装好就 `enable --now`，但在没有集群配置前它会不断重启（`CrashLoopBackOff`），这是预期行为，不用排查。
- 每一台节点都要做第 1、2 步，只有 Master 做第 3 步，只有 Worker 做第 5 步。

三件套的分工：

| 组件 | 运行位置 | 职责 |
| --- | --- | --- |
| `kubelet` | 每台节点 | 节点代理，按 PodSpec 驱动容器运行时；**必须开机自启** |
| `kubeadm` | 每台节点 | 引导工具：`init` / `join` / `reset` / `token` / `upgrade` |
| `kubectl` | 通常只在 Master（或运维机） | 命令行客户端，**不是集群必需组件** |

```text
  ┌─────────────────────────── 控制面节点（Master）───────────────────────────┐
  │  静态 Pod（由 kubelet 直接托管，删了会自动重建）                          │
  │   kube-apiserver  ← 唯一入口，6443，所有 kubectl 请求都走这里             │
  │   etcd            ← 状态存储，2379/2380                                  │
  │   kube-scheduler  ← 决定 Pod 去哪个节点                                  │
  │   kube-controller-manager ← 副本维持、滚动更新等控制循环                 │
  │  kubectl（客户端，运维机也可以有）                                        │
  └─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ kubelet 上报状态 / 拉 PodSpec
                                    ▼
  ┌───────────────────────────── 工作节点（Worker）──────────────────────────┐
  │  kubelet（必须开机自启）──> 容器运行时 containerd ──> 容器                 │
  │  kube-proxy（由 CNI/插件一起部署，维护 Service 转发规则）                 │
  │  Pod（业务负载）                                                          │
  └─────────────────────────────────────────────────────────────────────────┘

  kubeadm ：只出现在「安装期」的引导工具（init / join / reset / token / upgrade）
            装完之后它不常驻、不参与日常运行
  kubectl ：只是客户端，装在哪台机器都行，不属于集群组件
```

图解说明：

- 四个控制面组件是**静态 Pod**，由本机 kubelet 直接读取 `/etc/kubernetes/manifests` 启动，所以「重启 apiserver」= 删掉那个 Pod。
- `kubeadm` 与 `kubectl` 都不常驻：前者只在安装/升级时用，后者只是发请求的客户端。
- 每一台节点（**含 Master**）都必须有 `kubelet` 与容器运行时，因为控制面组件本身就是跑在节点上的 Pod。

## 二、环境检查与准备（Master 与 Worker 都要做）

### 2.1 查看操作系统版本与主机信息

```bash
# 【查看操作系统版本】
# 在 master 节点和 worker 节点都要执行
cat /etc/redhat-release

# 此处 hostname 的输出将会是该机器在 Kubernetes 集群中的节点名字
# 不能使用 localhost 作为节点的名字
hostname

# 请使用 lscpu 命令，核对 CPU 信息
# Architecture: x86_64    本安装文档不支持 arm 架构
# CPU(s):       2         CPU 内核数量不能低于 2
lscpu
```

说明：

- **节点名来自 hostname**：kubelet 上报给 API Server 的 Node 名就是主机名，因此不能是 `localhost`，且集群内必须唯一；
- **架构与核数**：x86_64 是主流选择；arm 节点需要对应架构的镜像，本流程未覆盖；
- **最低资源**：2 核 CPU、2G 以上内存（Master 建议更高）是比较实用的下限，实际以官方要求为准。

### 2.2 修改 hostname（必须改）

```bash
# 【重要：需要修改hostname】
# 修改 hostname
# ****【注意这里要修改！】****
hostnamectl set-hostname your-new-host-name
# ****************************

# 查看修改结果
hostnamectl status

# 设置 hostname 解析
echo "127.0.0.1   $(hostname)" >> /etc/hosts
```

为什么要改：

- 默认的 `localhost.localdomain` 会让节点名冲突或不可用；
- 建议采用有意义的命名（如 `k8s-master-01`、`k8s-node-01`），便于定位；
- 写 `/etc/hosts` 是为了保证本机能解析自己的主机名，避免某些组件启动时解析失败。**多节点之间如无 DNS，也要把所有节点 IP 与主机名写进 `/etc/hosts`**。

```bash
# 验证
hostname
hostname -f     # 若能返回 FQDN 说明解析正常
```

### 2.3 关闭 SELinux

```bash
# 【禁用SELinux】
# 将 SELinux 设置为 permissive 模式（相当于将其禁用）
sudo setenforce 0
sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
```

说明：`setenforce 0` 只在**当前运行期**生效，`/etc/selinux/config` 的修改保证**重启后**仍为 permissive。kubelet 需要挂载宿主机的 `/sys`、`/var/lib/kubelet` 等路径，SELinux enforcing 模式会拦截这些操作。也可以设为 `disabled`，但需要重启主机。

```bash
# 验证
getenforce        # 期望输出 Permissive
```

### 2.4 关闭 swap

```bash
# 【关闭 swap】
swapoff -a
sed -i '/swap/s/^/#/g' /etc/fstab
```

说明：`swapoff -a` 立即关闭所有 swap；`sed` 把 `/etc/fstab` 里含 `swap` 的行注释掉，防止重启后自动挂回。

> 为什么要关 swap：早期 kubelet 默认要求关闭 swap，否则会拒绝启动（`SwapFree` 相关检查）。若确实需要 swap，需要调整 kubelet 的相关参数或使用较新版本提供的 NodeSwap 特性，**具体行为以版本为准**。

```bash
# 验证：输出应为空
swapon --show
free -m            # Swap 一行应为 0
```

```mermaid
flowchart LR
    subgraph PREP["环境准备四件套（Master + Worker 都要做）"]
        P1["① 改 hostname<br/>hostnamectl set-hostname<br/>+ 写 /etc/hosts"]
        P2["② 关 SELinux<br/>setenforce 0<br/>+ 改 /etc/selinux/config"]
        P3["③ 关 swap<br/>swapoff -a<br/>+ 注释 /etc/fstab"]
        P4["④ 配 yum 源<br/>基础源 + kubernetes 源"]
    end
    P1 --> V1["验证：hostname / hostname -f"]
    P2 --> V2["验证：getenforce → Permissive"]
    P3 --> V3["验证：swapon --show 为空"]
    P4 --> V4["验证：yum repolist"]
    V1 --> NEXT[装三件套]
    V2 --> NEXT
    V3 --> NEXT
    V4 --> NEXT
    P1 -.漏做.-> E1[节点名冲突 / 解析失败<br/>证书与 Node 名异常]
    P2 -.漏做.-> E2[kubelet 挂载被拦截<br/>启动失败]
    P3 -.漏做.-> E3[preflight 报 swap 未关闭<br/>kubelet 拒绝启动]
    P4 -.漏做.-> E4[找不到 kubelet 包]
```

图解说明：

- 四件套**每台节点都要做**，包括 Master；漏做的后果往往到 `kubeadm init` / `join` 阶段才暴露，所以每一步都给了验证命令。
- 前三项是「让 kubelet 能正常跑」的硬性前提，第四项决定能不能装上三件套。
- 最容易被跳过的是「多节点互相写 `/etc/hosts`」：没有 DNS 时 `APISERVER_NAME` 解析不到，Worker join 会一直超时。

## 三、配置 yum 源并安装三件套

### 3.1 把 yum 源换成阿里源（国内网络加速）

```bash
#centos7 修改yum源为阿里源
#首先是到yum源设置文件夹里
#1. 查看yum源信息:
yum repolist

#2. 定位到base reop源位置
cd /etc/yum.repos.d

#3. 接着备份旧的配置文件
sudo mv CentOS-Base.repo CentOS-Base.repo.bak

#4. 下载阿里源的文件
sudo wget -O CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo

#5.清理缓存
yum clean all

#6.重新生成缓存
yum makecache

#7. 再次查看yum源信息
yum repolist
```

要点：

- **先备份**：`CentOS-Base.repo.bak` 是回滚依据；
- 镜像站地址与可用性会变化，若 `wget` 失败，请改用当前可用的镜像源；
- CentOS 7 已 EOL，官方源已迁移到 vault，第三方镜像的可用性**以实际为准**。

### 3.2 添加 Kubernetes yum 源

```bash
# 安装 kubelet kubeadm kubectl
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=http://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=0
repo_gpgcheck=0
gpgkey=http://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg
http://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF
```

要点：

- `baseurl` 里的 `el7-x86_64` 对应 CentOS 7；CentOS 8 / Rocky / Alma 等系统需要换对应路径；
- `gpgcheck=0` / `repo_gpgcheck=0` 关闭了签名校验，**内网/离线环境常见做法**，但生产环境建议开启校验并配置正确的 GPG key；
- 官方源地址（`packages.cloud.google.com`）在国内通常不可达，所以这里用了镜像。

### 3.3 安装指定版本并启动 kubelet

```bash
#sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
sudo yum install -y kubelet-1.20.9 kubeadm-1.20.9 kubectl-1.20.9 --disableexcludes=kubernetes

sudo systemctl enable --now kubelet
```

要点：

- **强烈建议指定版本**（`kubelet-1.20.9` 写法即 `kubelet-<version>`）。三件套版本必须一致，且 `kubeadm` 的版本决定 `init` 出来的控制平面版本；
- `--disableexcludes=kubernetes` 用于绕过 yum 的 `exclude=kubernetes*` 配置（该配置常用于防止系统更新时误升级 kubelet）；
- `systemctl enable --now kubelet` = 设置开机自启 + 立即启动。

> **正常现象**：在执行 `kubeadm init` 之前，kubelet 会不断重启，`systemctl status kubelet` 可能显示 `CrashLoopBackOff`。这是因为它还没有拿到集群配置，**属于预期行为**，不要为此排查。

```bash
# 验证版本
kubeadm version
kubectl version --client
kubelet --version

# 查看 kubelet 状态与日志
systemctl status kubelet
journalctl -xeu kubelet
```

### 3.4 容器运行时（原文未记录，但不可省略）

kubelet 必须有一个可用的容器运行时（Docker / containerd / CRI-O），且要满足 CRI 要求：

```bash
# 通用检查思路（命令随运行时不同）
crictl info            # 能正常返回说明 CRI 可用
systemctl status containerd
```

- 较新版本已移除 dockershim，**推荐直接用 containerd**；
- 需要确保 `cgroup driver` 与 kubelet 一致（常见做法是统一使用 `systemd`）；
- 具体安装与配置步骤以目标版本的官方文档为准。

## 四、安装 Master（只在 Master 节点执行）

### 4.1 设置环境变量

```bash
# 【安装 Master】
# 只在 master 节点执行
# 替换 x.x.x.x 为 master 节点实际 IP（请使用内网 IP）
# export 命令只在当前 shell 会话中有效，开启新的 shell 窗口后，如果要继续安装过程，请重新执行此处的 export 命令
# ****【注意这里要修改！】****
export MASTER_IP=x.x.x.x
# ****************************

# 替换 apiserver.demo 为 您想要的 dnsName
export APISERVER_NAME=apiserver.demo

# Kubernetes 容器组所在的网段，该网段安装完成后，由 kubernetes 创建，事先并不存在于您的物理网络中
export POD_SUBNET=10.100.0.1/16

echo "${MASTER_IP}    ${APISERVER_NAME}" >> /etc/hosts
```

要点：

- `MASTER_IP` **务必用内网 IP**，不要用公网 IP，否则节点间通信与证书校验会出问题；
- `APISERVER_NAME` 会被写进 API Server 的证书 SAN，并用于 kubelet/kubeconfig 的连接地址，因此**必须能被所有节点解析**（写 `/etc/hosts` 或配 DNS）；
- `POD_SUBNET` 必须与后续网络插件的网段一致。常见取值：`10.244.0.0/16`（flannel 默认）、`192.168.0.0/16`（calico 常见）。**网段不能与现有物理网络冲突**；
- `export` 只在当前 shell 有效，换窗口要重新执行。

### 4.2 初始化控制平面

```bash
#curl -sSL https://kuboard.cn/install-script/v1.20.x/init_master.sh | sh -s 1.20.6
curl -sSL https://kuboard.cn/install-script/v1.20.x/init_master.sh | sh -s 1.20.6 /coredns

echo '[master install ok !]'

kubectl get nodes -o wide
```

这一步做的事情等价于：

1. `kubeadm init` 拉取控制平面镜像并启动静态 Pod（kube-apiserver / kube-controller-manager / kube-scheduler / etcd）；
2. 生成 CA 与各类证书；
3. 写入 `~/.kube/config`（kubectl 的连接凭据）；
4. 部署 CoreDNS；
5. （可选）部署网络插件。

> **安全提示**：`curl ... | sh` 直接执行远程脚本，等于把集群控制权交给该脚本的维护者。生产环境请先下载脚本审阅、校验来源，并在自己的跳板机/镜像站托管一份。kuboard 是第三方工具，其脚本路径与参数随版本变化，**是否仍可用以实际为准**。

### 4.3 手工执行 kubeadm init 的等价写法（参考）

如果不使用第三方脚本，通常是：

```bash
kubeadm init \
  --apiserver-advertise-address=${MASTER_IP} \
  --control-plane-endpoint=${APISERVER_NAME} \
  --pod-network-cidr=${POD_SUBNET} \
  --kubernetes-version=v1.20.9
```

初始化结束后按提示执行：

```bash
# 配置 kubectl 凭据（root 用户）
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# 安装网络插件（示例：flannel，命令以官方文档为准）
kubectl apply -f <网络插件的 yaml>
```

> **注意**：`kubeadm init` 成功但**没有装网络插件**时，Node 会一直处于 `NotReady`，CoreDNS 也会 `Pending`。"节点 NotReady" 不一定是安装失败，先确认 CNI 是否就绪。

### 4.4 验证 Master

```bash
# 检查初始化结果
# 只在 master 节点执行
kubectl get nodes -o wide

# 看控制平面与系统组件
kubectl get pods -A
kubectl get pods -n kube-system

# 集群信息（较新版本中 get cs 已废弃，改用下面的方式）
kubectl cluster-info
kubectl get --raw /healthz
```

期望输出（示意）：

```text
NAME            STATUS   ROLES                  AGE   VERSION
k8s-master-01   Ready    control-plane,master   2m    v1.20.9
```

```text
NAMESPACE     NAME                                    READY   STATUS    RESTARTS   AGE
kube-system   coredns-74ff55c5b-xxxxx                 1/1     Running   0          2m
kube-system   etcd-k8s-master-01                      1/1     Running   0          2m
kube-system   kube-apiserver-k8s-master-01            1/1     Running   0          2m
kube-system   kube-controller-manager-k8s-master-01   1/1     Running   0          2m
kube-system   kube-scheduler-k8s-master-01            1/1     Running   0          2m
```

所有组件 `Running` 且 Node 为 `Ready` 才算成功。若 CoreDNS 一直 `Pending`/`ContainerCreating`，多半是网络插件没装好。

```mermaid
sequenceDiagram
    participant M as Master 节点
    participant A as apiserver（静态 Pod）
    participant W as Worker 节点
    Note over M: kubeadm init / init_master.sh
    M->>M: preflight 检查（swap / SELinux / 端口 / 容器运行时）
    M->>M: 拉取控制平面镜像
    M->>M: 生成 CA 与各类证书
    M->>A: 启动 kube-apiserver / etcd / scheduler / controller-manager
    M->>M: 写 ~/.kube/config（kubectl 凭据）
    M->>A: 部署 CoreDNS
    Note over M,A: 此时还没 CNI，Node 是 NotReady、CoreDNS 是 Pending
    M->>A: kubectl apply -f 网络插件 yaml
    A-->>M: Node 变 Ready，CoreDNS Running
    M->>M: kubeadm token create --print-join-command
    M-->>W: 复制 join 命令（含 token 与 ca-cert-hash）
    Note over W: kubeadm join
    W->>A: 用 token 认证 + ca-cert-hash 校验 CA
    A-->>W: 下发节点证书与集群信息
    W->>W: kubelet 注册 Node
    A-->>M: kubectl get nodes 看到新节点 Ready
```

图解说明：

- `init` 的产物是「一个能用的控制平面 + 一份 kubectl 凭据 + 一个 join 命令」，它**不包含网络插件**，这是 NotReady 的直接原因。
- `join` 的安全性靠两样东西：短期有效的 token（认证）和 `--discovery-token-ca-cert-hash`（防伪造控制平面）。
- token 会过期，过期后 Worker 的 join 会失败，必须回 Master 重新 `kubeadm token create --print-join-command`。

## 五、获得 join 命令（Master 上执行）

```bash
# 【获得 join命令参数】 在 master 节点上执行
# 只在 master 节点执行
# 该 token 的有效时间为 2 个小时，2小时内，您可以使用此 token 初始化任意数量的 worker 节点。
kubeadm token create --print-join-command

# 检查初始化结果
# 只在 master 节点执行
kubectl get nodes -o wide
```

输出形如：

```text
kubeadm join apiserver.demo:6443 --token abcdef.0123456789abcdef \
    --discovery-token-ca-cert-hash sha256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

要点：

- **token 有有效期**：过期后需要重新 `kubeadm token create --print-join-command`。原文记录为 2 小时，实际默认 TTL 与版本有关，可用 `--ttl` 显式指定（例如 `--ttl 0` 表示永不过期，**生产环境不建议**）；
- `--discovery-token-ca-cert-hash` 用于校验 Master 的 CA，防止连到伪造的控制平面；
- 也可以用 `kubeadm token list` 查看已有 token；
- 高可用控制平面还需要 `--control-plane` 与 `--certificate-key`，本流程未涉及。

## 六、安装 Worker（只在 Worker 节点执行）

```bash
# 【安装 Worker】
# 只在 worker 节点执行
# 替换 x.x.x.x 为 master 节点的内网 IP
# ****【注意这里要修改！】****
export MASTER_IP=x.x.x.x
# ****************************

# 替换 apiserver.demo 为初始化 master 节点时所使用的 APISERVER_NAME
export APISERVER_NAME=apiserver.demo

echo "${MASTER_IP}    ${APISERVER_NAME}" >> /etc/hosts
```

Worker 侧的前置准备（hostname、SELinux、swap、三件套）与 Master 完全相同，然后执行上一步得到的 join 命令：

```bash
# 在 worker 上执行（示例，实际请粘贴 Master 输出的完整命令）
kubeadm join apiserver.demo:6443 --token abcdef.0123456789abcdef \
    --discovery-token-ca-cert-hash sha256:xxxxxxxxxxxx
```

加入完成后回到 Master 验证：

```bash
kubectl get nodes -o wide
```

期望 Worker 也显示 `Ready`。常见失败原因：

| 现象 | 排查方向 |
| --- | --- |
| 卡在 `[preflight]` 报 swap 未关闭 | Worker 漏做 `swapoff -a` |
| 连接超时 | `APISERVER_NAME` 解析不到 / 防火墙未放通 6443 |
| token 无效 | token 过期，回 Master 重新生成 |
| Node 一直 NotReady | 网络插件未覆盖该节点，或 kubelet 日志有错 |

## 七、重新安装（清理）

```bash
# 【重新安装】
# kubeadm reset
```

`kubeadm reset` 会撤销 `init`/`join` 做的改动（停止 kubelet 静态 Pod、删除 `/etc/kubernetes` 下的清单、清理部分目录）。**它不会自动清理全部内容**，彻底重装通常还需要：

```bash
kubeadm reset -f
rm -rf /etc/cni/net.d
rm -rf $HOME/.kube
iptables -F && iptables -t nat -F && iptables -t mangle -F && iptables -X   # 视情况执行
```

> `iptables -F` 属于**破坏性操作**，会清空主机防火墙规则，执行前必须确认不会影响该节点上的其他业务。CNI 网络插件的清理方式因插件而异。

```text
彻底重装的清理顺序（越靠后越危险，确认无其他业务再执行）

  ① kubeadm reset -f            撤销 init/join：停静态 Pod、删 /etc/kubernetes 清单
        |
  ② rm -rf /etc/cni/net.d       清 CNI 配置（否则重装后网络插件残留旧配置）
        |
  ③ rm -rf $HOME/.kube          清 kubectl 凭据（不删会连到旧集群/报错）
        |
  ④ iptables -F / -t nat -F / -t mangle -F / -X
        ⚠ 破坏性：会清空主机全部防火墙规则，确认节点上没有其他业务再用
        |
  ⑤ 清 /var/lib/kubelet、/var/lib/etcd 残留（视版本与场景而定）
        |
  ⑥ 重新走：环境准备 → 装三件套 → init → CNI → join

  注意：kubeadm reset 不会自动清理全部内容，也不负责卸掉 kubelet/容器运行时；
        CNI 插件自己的清理方式因插件而异。
```

图解说明：

- `kubeadm reset` 只回收它自己创建的东西，**CNI 配置、`~/.kube`、iptables 规则都要手工清**，漏掉就会出现「重装后依然报错」。
- `iptables -F` 是全局破坏性操作，会影响该节点上所有业务，执行前必须确认节点专用。
- 想真正干净，最省事的其实是重装系统或用快照回滚，尤其是有残留网络配置时。

## 八、常用 kubectl 命令

### 8.1 查看资源

```bash
# 【使用kubectl命令】
# kubectl get 资源类型

#获取类型为Deployment的资源列表
kubectl get deployments

#获取类型为Pod的资源列表
kubectl get pods

#获取类型为Node的资源列表
kubectl get nodes

# 查看所有名称空间的 Deployment
kubectl get deployments -A
kubectl get deployments --all-namespaces

# 查看 kube-system 名称空间的 Deployment
kubectl get deployments -n kube-system
```

常用扩展：

```bash
kubectl get pods -o wide              # 多显示节点、Pod IP
kubectl get pods -w                   # 持续观察（watch）
kubectl get pod <name> -o yaml        # 导出完整对象
kubectl get pods -l app=nginx         # 按标签筛选
kubectl get pods --sort-by=.metadata.creationTimestamp
```

### 8.2 查看详情

```bash
# kubectl describe 资源类型 资源名称

#查看名称为nginx-XXXXXX的Pod的信息
kubectl describe pod nginx-XXXXXX

#查看名称为nginx的Deployment的信息
kubectl describe deployment nginx
```

`describe` 是排错的第一工具，重点看：

- `Node:` / `Status:` / `Reason:` —— 落在哪台节点、为什么不是 Running；
- `Image:` / `State:` / `Last State:` —— 容器当前与上一次退出状态（`OOMKilled`、退出码）；
- `Limits` / `Requests` —— 资源是否生效；
- `Events:` —— **最关键**，拉镜像失败、探针失败、调度失败的原始报错都在这里。

### 8.3 查看日志

```bash
# kubectl logs Pod名称

#查看名称为nginx-pod-XXXXXXX的Pod内的容器打印的日志
#本案例中的 nginx-pod 没有输出日志，所以您看到的结果是空的
kubectl logs -f nginx-pod-XXXXXXX
```

补充：

```bash
kubectl logs <pod> -c <container>      # Pod 内多容器时指定容器
kubectl logs <pod> --previous          # 看上一次崩溃前的日志（排查 CrashLoopBackOff 必备）
kubectl logs -f -l app=nginx           # 按标签聚合
kubectl logs <pod> --tail=100
```

> 注意：`kubectl logs` 只能看到**当前/上一次**容器实例的标准输出与标准错误，日志轮转或容器被多次重建后历史可能丢失，长期日志请接入日志采集系统。

### 8.4 进入容器

```bash
# kubectl exec Pod名称 操作命令

# 在名称为nginx-pod-xxxxxx的Pod中运行bash
kubectl exec -it nginx-pod-xxxxxx /bin/bash
```

要点：

- `-i` 保持标准输入，`-t` 分配伪终端，通常一起写成 `-it`；
- 精简镜像（如 `nginx` 官方镜像、distroless）**可能没有 `/bin/bash`**，改用 `/bin/sh`；完全无 shell 的镜像无法 exec，只能靠日志与调试镜像；
- 多容器 Pod 需要 `-c <container>`；
- 也可以不进入容器直接跑命令：`kubectl exec <pod> -- ls -l /etc/nginx`（注意 `--` 分隔符）。

### 8.5 持续观察 Pod

```bash
# 观察 pod
watch kubectl get pods -l app=nginx
```

`watch` 每 2 秒刷新一次（可用 `-n 1` 调整间隔）。适合在滚动更新、扩缩容、删除 Pod 时实时观察状态变化。`-l app=nginx` 是按标签过滤。

```text
排错三板斧（按顺序用，绝大多数问题都能定位）

  ① kubectl get pods -A            → 先看全局：谁没 Running、RESTARTS 是否在涨
       |
       v
  ② kubectl describe pod <name>    → 看四段：
       Node: / Status: / Reason:     落在哪台节点、为什么不是 Running
       Image: / State: / Last State: 容器当前与上一次退出状态（OOMKilled / 退出码）
       Limits / Requests:            资源是否生效
       Events:                       ★最关键：拉镜像失败、探针失败、调度失败的原始报错
       |
       v
  ③ kubectl logs <pod> [--previous] [-c <container>]
                                   → 看应用自己的输出；
                                     --previous 是排查 CrashLoopBackOff 的必备参数

  补充工具：
    kubectl get pod -o yaml          看实际生效值（渲染后的完整对象）
    kubectl get events --sort-by=.lastTimestamp   事件时间线
    kubectl top pod / top node       实际资源占用
    journalctl -xeu kubelet          节点侧 kubelet 日志（需登录节点）
    kubectl get --raw /healthz       控制面健康（替代已废弃的 get cs）
```

图解说明：

- 顺序是刻意的：**先看面（get），再看点（describe），最后看内容（logs）**，跳步会浪费大量时间。
- `describe` 的 `Events` 段是信息密度最高的地方——调度失败、拉镜像失败、探针失败全都在这里留下原始报错。
- `kubectl logs --previous` 解决的是「容器已经重启了，日志被新实例覆盖」的盲区，排查 CrashLoopBackOff 时几乎必用。

## 九、常见问题与注意事项

1. **版本必须对齐**：`kubelet` / `kubeadm` / `kubectl` 保持同一版本；升级时按官方升级流程逐步进行，不要跳版本。
2. **hostname 冲突或为 localhost**：会导致节点注册失败或证书/Node 名异常。
3. **swap 未关闭**：kubelet 可能拒绝启动，或节点资源统计异常。
4. **SELinux enforcing**：会拦截 kubelet 的挂载与容器操作。
5. **忘记装网络插件**：Node `NotReady`、CoreDNS 起不来，这是新手最常见的问题。
6. **`POD_SUBNET` 与网络插件网段不一致**：Pod 之间无法通信。
7. **防火墙/安全组**：需放通 API Server（6443）、etcd（2379/2380，仅 Master）、NodePort 范围（默认 30000-32767）等；具体端口以集群组件配置为准。
8. **证书过期**：kubeadm 生成的证书默认一年有效，需关注并按官方方式续期（`kubeadm certs check-expiration` 等，命令以版本为准）。
9. **`export` 变量丢失**：换 shell 窗口后需要重新设置 `MASTER_IP` / `APISERVER_NAME` / `POD_SUBNET`。
10. **不要在生产直接执行 `curl | sh`**：第三方脚本有维护风险，务必审阅。
11. **`kubectl get cs` 已废弃**：较新版本不再可靠，改用 `kubectl get --raw /healthz` 或直接看组件 Pod。
12. **本记录为历史版本流程**：1.20.x 与 CentOS 7 均已 EOL，新环境请参考当前官方文档；镜像源地址、脚本路径、kubeadm 参数都会随时间变化。

```mermaid
flowchart TD
    A[集群装完不可用] --> B{kubectl get nodes 结果?}
    B -->|Node NotReady| C{CNI 装了吗?}
    C -->|没装| D[kubectl apply -f 网络插件 yaml<br/>网段要与 POD_SUBNET 一致]
    C -->|装了| E[describe node 看 Conditions<br/>kubelet 日志 journalctl -xeu kubelet]
    B -->|只有 Worker NotReady| F{kubelet 起来了吗?}
    F -->|没起来| G[systemctl status kubelet<br/>常见：swap 未关 / SELinux / cgroup driver 不一致]
    F -->|起来了| H[该节点没被 CNI 覆盖<br/>或 kube-proxy 异常]
    B -->|get pods 报连接错误| I{APISERVER_NAME 能解析吗?}
    I -->|不能| J[写 /etc/hosts 或配 DNS<br/>确认用的是内网 IP]
    I -->|能| K[检查 6443 防火墙 / 安全组]
    B -->|CoreDNS 一直 Pending| L[几乎一定是 CNI 未就绪<br/>Pod 网络不通]
    B -->|join 报 preflight 失败| M[Worker 漏做环境准备<br/>swap / SELinux / hostname]
    B -->|join 报 token 无效| N[token 过期<br/>回 Master 重新 create]
    D --> O[验证 get nodes 全 Ready]
    E --> O
    G --> O
    H --> O
    J --> O
    K --> O
    L --> D
    M --> O
    N --> O
```

图解说明：

- 「Node NotReady」在 kubeadm 安装场景下**九成是 CNI 没装或网段不一致**，先确认这一点再查别的。
- Worker join 失败按阶段分两类：preflight 阶段（环境没准备好）与连接阶段（网络/token）。
- `POD_SUBNET` 与网络插件默认网段不一致时，Pod 之间无法通信，表现为「节点 Ready 但服务互相访问不通」。

## 十、小结

- 流程主线：**环境准备 → 装三件套 → 初始化 Master → 装网络插件 → Worker join → 验证**。
- 环境准备四件套：**改 hostname、关 SELinux、关 swap、配 yum 源**；漏做任何一项都可能在后续步骤才暴露问题。
- 三件套**必须同版本**，`kubelet` 要 `enable --now`；init 之前 kubelet 重启属正常现象。
- `kubeadm init` 阶段三个关键变量：**`MASTER_IP`（内网 IP）、`APISERVER_NAME`（需可解析）、`POD_SUBNET`（与 CNI 一致）**。
- Worker 加入靠 `kubeadm token create --print-join-command` 得到的 join 命令，**token 会过期**。
- 排错三板斧：`kubectl get pods -A`、`kubectl describe pod <name>`（看 Events）、`kubectl logs <pod> --previous`。
- 日常操作：`get` / `describe` / `logs` / `exec` / `watch` 五类命令覆盖了绝大多数排查场景。
- **版本敏感内容（yum 源地址、脚本路径、kubeadm 参数、端口范围）一律以目标版本的官方文档为准。**

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s核心组件](k8s-core-components.md)
- [k8s部署nginx自动更新域名及解除后端依赖](k8s-nginx-domain-auto-update.md)
