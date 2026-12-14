---
title: Kubernetes 集群安装
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# Kubernetes 集群安装

## 一、背景与总体思路

Kubernetes 集群由两类节点组成：**主节点（master / control plane）** 负责决策与管理，**工作节点（worker / node）** 负责真正运行业务 Pod。裸机搭建（Bare Metal）时，需要自己在每台机器上装好容器运行时和 Kubernetes 组件，再由 `kubeadm` 把它们组织成一个集群。

原始笔记把组件清单列得很清楚：

**主节点需要组件**

- docker（也可以是其他容器运行时）
- kubectl 集群命令行交互工具
- kubeadm 集群初始化工具

（主节点除了上面这些，还要跑控制面组件 kube-apiserver、etcd、kube-scheduler、kube-controller-manager，这些由 kubeadm 以静态 Pod 的形式自动拉起。）

**工作节点需要组件**

- docker（也可以是其他容器运行时）
- kubelet 管理 Pod 和容器，确保他们健康稳定运行
- kube-proxy 网络代理，负责网络相关的工作

（kube-proxy 通常由 kubeadm 以 DaemonSet 形式自动部署，kubelet 则是必须手工安装并常驻的。）

三者分工：

| 组件 | 角色 |
| --- | --- |
| **kubeadm** | 安装工具：初始化控制面、生成证书、把节点加入集群。装完就不常用了 |
| **kubelet** | 节点代理：常驻进程，按 PodSpec 拉镜像、启停容器、上报状态 |
| **kubectl** | 命令行客户端：人用来操作集群，装在哪儿都行 |

> 版本注意：kubelet、kubeadm、kubectl 三者版本必须保持一致（或相差不超过一个次版本）；容器运行时方面，新版 Kubernetes 已不再推荐 dockershim，官方推荐使用 **containerd**（或 CRI-O），但 `docker-ce` 在很多教程中仍被沿用。**具体支持情况以具体版本官方文档为准。**

## 二、安装前准备（所有节点）

### 2.1 主机名与 hosts

```bash
# 每个节点分别设置对应主机名
hostnamectl set-hostname master
hostnamectl set-hostname node1
hostnamectl set-hostname node2
```

```bash
# 所有节点都修改 hosts
vim /etc/hosts
```

```text
172.16.32.2 node1
172.16.32.6 node2
172.16.0.4 master
```

主机名必须能互相解析，因为 kubelet 注册节点、证书签发都以主机名为标识。建议在所有节点写一致的 `/etc/hosts`，或者配置内网 DNS。

### 2.2 关闭 SELinux

```bash
# 所有节点关闭 SELinux
setenforce 0
sed -i --follow-symlinks 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/sysconfig/selinux
```

`setenforce 0` 只是临时生效，重启后会恢复；`sed` 那行是永久关闭。SELinux 不关的话，容器挂载目录、访问宿主机文件都可能报权限错误。

### 2.3 关闭防火墙

```bash
# 所有节点确保防火墙关闭
systemctl stop firewalld
systemctl disable firewalld
```

关闭防火墙是"图省事"的做法。生产环境更推荐**按官方端口清单放行**（如 apiserver 的 6443、kubelet 的 10250、etcd 的 2379/2380、NodePort 段 30000-32767），而不是一刀切关闭。

### 2.4 其他常见前置项（补充）

- **关闭 swap**：kubelet 默认要求关闭交换分区，否则会报错。可以 `swapoff -a` 并注释掉 `/etc/fstab` 里的 swap 行。
- **保证时间同步**：节点间时间偏差过大会导致证书校验失败、Pod 日志时间错乱。安装 `chrony` / `ntpd` 并启动。
- **内核参数**：需要开启 `br_netfilter` 模块，并设置 `net.bridge.bridge-nf-call-iptables=1`、`net.ipv4.ip_forward=1`，否则 Pod 网络不通。
- **规划网段**：决定 Pod CIDR 与 Service CIDR，**安装后基本不能改**，建议提前规划好。

## 三、配置安装源（所有节点）

```bash
# 添加 k8s 安装源
cat <<EOF > kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF
mv kubernetes.repo /etc/yum.repos.d/

# 添加 Docker 安装源
yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```

说明：这里用的是阿里云镜像源（`kubernetes-el7-x86_64` 对应 CentOS 7 / RHEL 7 系）。如果系统是 CentOS 8 / Rocky / Ubuntu，需要换成对应系统的源，**仓库路径与 GPG key 地址以实际镜像站提供为准**。

## 四、安装组件（所有节点）

```bash
yum install -y kubelet kubeadm kubectl docker-ce
```

建议显式指定版本以保证各节点一致，例如 `yum install -y kubelet-1.xx.x kubeadm-1.xx.x kubectl-1.xx.x docker-ce`，并用 `yum list installed | grep kube` 核对。

启动并设置开机自启：

```bash
systemctl enable kubelet
systemctl start kubelet

systemctl enable docker
systemctl start docker
```

注意：此时 kubelet 会不断重启并报"还没初始化"，这是**正常现象**——它要等 kubeadm 初始化后才拿到真正的配置。

## 五、修改 Docker 配置（所有节点）

```bash
# kubernetes 官方推荐 docker 等使用 systemd 作为 cgroupdriver，否则 kubelet 启动不了
cat <<EOF > daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "registry-mirrors": ["https://ud6340vz.mirror.aliyuncs.com"]
}
EOF
mv daemon.json /etc/docker/

# 重启生效
systemctl daemon-reload
systemctl restart docker
```

两个配置项的含义：

- `exec-opts: native.cgroupdriver=systemd`：让 Docker 使用 systemd 作为 cgroup 驱动，与 kubelet 保持一致。**cgroup driver 不一致是 kubelet 启动失败最常见的原因之一**。
- `registry-mirrors`：镜像加速地址，解决国内拉取镜像慢的问题。镜像加速地址是个人/服务商专属的，上面的地址只是示例，请替换为自己可用的地址。

补充：较新版本的 kubelet 已移除 dockershim、默认使用 `cgroupDriver: systemd`，如果使用 containerd，则需要在 `/etc/containerd/config.toml` 中设置 `SystemdCgroup = true`。**以具体版本为准。**

## 六、初始化集群（仅在主节点跑）

```bash
# 初始化集群控制台 Control plane
# 失败了可以用 kubeadm reset 重置
kubeadm init --image-repository=registry.aliyuncs.com/google_containers
```

`--image-repository` 用来指定拉取控制面镜像的仓库（默认是 `k8s.gcr.io`，国内通常访问不到，所以换成阿里云镜像）。初始化过程中 kubeadm 会做这些事：

1. 检查环境（swap、内核参数、端口占用等）；
2. 生成 CA 与各类证书，存放在 `/etc/kubernetes/pki/`；
3. 生成 kubeconfig，存放在 `/etc/kubernetes/*.conf`；
4. 启动 etcd、kube-apiserver、kube-controller-manager、kube-scheduler 四个静态 Pod（清单在 `/etc/kubernetes/manifests/`）；
5. 打印 `kubeadm join ...` 命令（**务必保存好**）。

常见的额外参数：`--pod-network-cidr=10.244.0.0/16`（必须与所装网络插件的默认网段匹配，例如 Flannel 默认 10.244.0.0/16）、`--apiserver-advertise-address=<主节点IP>`、`--kubernetes-version`（指定版本）。**参数名与默认值以具体版本 `kubeadm init --help` 为准。**

### 6.1 配置 kubectl 访问集群

```bash
# 记得把 kubeadm join xxx 保存起来
# 忘记了重新获取：kubeadm token create --print-join-command

# 复制授权文件，以便 kubectl 可以有权限访问集群
# 如果你其他节点需要访问集群，需要从主节点复制这个文件过去其他节点
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
```

说明：`/etc/kubernetes/admin.conf` 是**管理员身份**的 kubeconfig，权限很大，不要随意分发。给开发人员使用时，应通过 RBAC 单独创建受限账号与 kubeconfig。

```bash
# 在其他机器上创建 ~/.kube/config 文件也能通过 kubectl 访问到集群
```

### 6.2 把工作节点加入集群（只在工作节点跑）

```bash
kubeadm join 172.16.32.10:6443 --token xxx --discovery-token-ca-cert-hash xxx
```

- `--token`：加入令牌，默认 24 小时过期，过期后需要重新生成；
- `--discovery-token-ca-cert-hash`：主节点 CA 证书哈希，用于校验主节点身份，防止连到假的 apiserver。

如果 join 失败，可以先在主节点 `kubeadm reset`、工作节点也 `kubeadm reset` 后重试。`kubeadm reset` 会清理本节点上的集群状态，但**不会清理网络插件残留的网卡与 iptables 规则**，必要时需要手动清理（这一点在实际排错中很常见）。

## 七、安装网络插件（主节点跑）

```bash
# 很有可能国内网络访问不到这个资源，你可以网上找找国内的源安装 flannel
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
```

**不装网络插件，Node 会一直处于 NotReady 状态**，因为 Kubernetes 要求所有节点满足网络就绪条件（NetworkUnavailable 为 false）才算就绪。

常用 CNI 插件对比：

| 插件 | 特点 |
| --- | --- |
| **Flannel** | 简单易用，Overlay 网络（VXLAN），适合入门与中小集群 |
| **Calico** | 功能更强，支持网络策略（NetworkPolicy），适合生产 |
| **Cilium** | 基于 eBPF，性能好，可观测性强，近年很受欢迎 |

安装要点：

1. 网络插件的 Pod CIDR 必须与 `kubeadm init --pod-network-cidr` 一致，否则 Pod 之间无法通信；
2. 安装完成后用 `kubectl get pod -n kube-system` 确认插件 Pod 都是 Running；
3. 注意 `raw.githubusercontent.com` 在国内通常无法直连，需要改用镜像或提前下载文件再 `kubectl apply -f 本地文件`。

## 八、验证集群

```bash
# 查看节点，要在主节点查看（其他节点有安装 kubectl 也可以查看）
kubectl get nodes

# 查看所有系统组件
kubectl get pod -n kube-system

# 查看组件状态
kubectl get cs

# 查看集群信息
kubectl cluster-info
```

正常结果：所有节点 `STATUS` 为 `Ready`；`kube-system` 下的 coredns、kube-proxy、etcd、kube-apiserver、kube-controller-manager、kube-scheduler 以及网络插件 Pod 都是 `Running`。

可以用官方示例验证调度是否正常（示例 YAML 内容以官方文档为准）：

```bash
# 部署一个 nginx 并检查是否变成 Running
kubectl create deployment nginx --image=nginx
kubectl get pod -l app=nginx
```

## 九、组件详解：装完之后机器上到底跑了什么

理解组件职责，对排查安装问题非常有帮助。

### 9.1 控制面组件（主节点）

| 组件 | 职责 | 安装方式 |
| --- | --- | --- |
| **kube-apiserver** | 集群唯一入口，所有增删改查都要经过它，负责认证、鉴权、准入控制与对象持久化 | 静态 Pod（`/etc/kubernetes/manifests/kube-apiserver.yaml`） |
| **etcd** | 键值数据库，保存集群所有对象的状态数据，是整个集群的"事实来源" | 静态 Pod（kubeadm 默认内置；生产可部署外部 etcd 集群） |
| **kube-scheduler** | 调度器，按资源需求、亲和性、污点等策略决定 Pod 去哪个节点 | 静态 Pod |
| **kube-controller-manager** | 控制器管理器，运行 Deployment、ReplicaSet、Node、Job 等各种控制器，负责"把实际状态调谐到期望状态" | 静态 Pod |
| **cloud-controller-manager** | 与云厂商交互（节点生命周期、负载均衡器、路由），仅在云环境需要 | 可选，通常由云厂商提供 |

"静态 Pod"是指由 kubelet 直接读取 `/etc/kubernetes/manifests/` 目录下的清单文件启动的 Pod，它们不由 apiserver 调度，所以即使 apiserver 挂了也能自举。这也意味着**修改控制面组件配置要改这里的 YAML，kubelet 会自动重启对应 Pod**。

### 9.2 节点组件（工作节点）

| 组件 | 职责 |
| --- | --- |
| **kubelet** | 节点代理：常驻进程，向 apiserver 注册节点、接收 PodSpec、通过 CRI 接口驱动容器运行时、汇报 Pod 状态、执行探针 |
| **kube-proxy** | 网络代理：维护节点上的转发规则（iptables / IPVS），实现 Service 的 ClusterIP 负载均衡 |
| **容器运行时** | containerd / CRI-O / Docker，负责真正创建与管理容器 |
| **CNI 网络插件** | 负责 Pod 之间跨节点通信与 Pod IP 分配 |

### 9.3 证书与 kubeconfig

kubeadm 初始化时会生成一套 PKI 证书，主要位于 `/etc/kubernetes/pki/`：

- `ca.crt` / `ca.key`：集群根 CA；
- `apiserver.crt`：apiserver 服务端证书；
- `apiserver-kubelet-client.crt`：apiserver 访问 kubelet 用；
- `front-proxy-*`：用于聚合 API（aggregation layer）；
- `sa.key` / `sa.pub`：ServiceAccount 令牌签名密钥；
- `etcd/` 目录下还有 etcd 自己的 CA 与证书。

kubeconfig 文件：

| 文件 | 用途 |
| --- | --- |
| `/etc/kubernetes/admin.conf` | 管理员，权限最大 |
| `/etc/kubernetes/kubelet.conf` | kubelet 自己的身份 |
| `/etc/kubernetes/controller-manager.conf` | 控制器管理器 |
| `/etc/kubernetes/scheduler.conf` | 调度器 |

证书默认有效期通常为一年，到期前需要通过 `kubeadm certs renew` 续期；具体有效期与续期方式**以具体版本为准**。

## 十、其他安装方式对比

kubeadm 只是其中一种方式，实际选型要看场景：

| 方式 | 适用场景 | 特点 |
| --- | --- | --- |
| **minikube** | 本地学习、单机体验 | 一条命令起一个单节点集群，依赖虚拟化或容器 |
| **kind** | 本地/CI 测试 | 用 Docker 容器模拟节点，启动快，适合跑测试 |
| **kubeadm** | 自建集群（本文方式） | 官方推荐，组件标准化，可扩展到多节点 |
| **kubespray** | 生产自建 | 基于 Ansible 的自动化部署，支持多主节点、多种网络插件，配置灵活 |
| **云厂商托管**（EKS / GKE / AKS / 阿里云 ACK 等） | 生产首选 | 控制面由云厂商托管，免运维，成本更高 |

## 十一、升级与卸载（补充）

- **升级**：`kubeadm upgrade plan` 查看可升级版本与影响 → 主节点 `kubeadm upgrade apply` → 升级 kubelet/kubectl → 逐个升级工作节点（`kubeadm upgrade node` + 升级 kubelet）。升级前务必阅读对应版本的升级说明并备份 etcd。
- **卸载**：`kubeadm reset` 清理集群组件，`systemctl stop kubelet && systemctl disable kubelet`，再卸载 rpm 包。注意 `kubeadm reset` **不会**自动删除 `/etc/cni/net.d`、网络插件创建的网卡（如 cni0、flannel.1）以及残留 iptables 规则，需要手动清理，否则重装时容易出现网络异常。

## 十二、常见问题与注意事项

1. **`kubeadm init` 卡在拉镜像**：换 `--image-repository`，或提前把镜像导入本地。
2. **kubelet 一直重启、报 cgroup driver 不一致**：检查 Docker/Containerd 的 cgroup driver 与 kubelet 是否都是 systemd。
3. **Node 一直 NotReady**：
   - 没装网络插件或插件 Pod 异常；
   - kubelet 没起来（`systemctl status kubelet`，看 `journalctl -u kubelet`）；
   - 主机名解析不了。
4. **`kubeadm join` 报 token 过期 / hash 不匹配**：在主节点重新 `kubeadm token create --print-join-command`。
5. **join 后节点名冲突**：主机名相同会导致后加入的节点覆盖或报错，务必保证每台主机名唯一。
6. **重复初始化**：先 `kubeadm reset`，再清理 `/etc/cni/net.d`、网络插件留下的网卡与 iptables 规则后重试。
7. **忘记保存 join 命令**：用 `kubeadm token create --print-join-command` 重新生成。
8. **swap 未关闭**：kubelet 会直接拒绝启动。
9. **时间不同步**：证书校验失败、apiserver 与 etcd 通信异常。
10. **单主节点不可用于生产**：学习环境单 master 够用；生产需要多 master + 外部 etcd + 负载均衡器保证控制面高可用。
11. **安全**：`admin.conf` 权限极大，不要随意拷贝；生产应配置 RBAC、审计与证书轮换策略。
12. **版本选择**：不要盲目追新，选择社区仍在维护的稳定版本，升级前先看官方升级说明。

## 十三、排错命令清单（安装阶段）

安装出问题时，按"由外到内"的顺序查：

```bash
# 1. 服务是否在跑
systemctl status kubelet
systemctl status docker      # 或 containerd

# 2. kubelet 详细日志（最常用）
journalctl -u kubelet -f
journalctl -u kubelet --since "10 minutes ago"

# 3. 系统组件 Pod 状态
kubectl get pod -n kube-system -o wide

# 4. 静态 Pod 是否存在（控制面组件）
ls /etc/kubernetes/manifests/

# 5. 容器运行时里的容器
crictl ps -a
crictl logs <容器ID>

# 6. 节点与证书信息
kubectl get nodes -o wide
kubeadm certs check-expiration

# 7. 重新生成加入命令
kubeadm token create --print-join-command
```

其中 `journalctl -u kubelet -f` 是排查 kubelet 启动失败的第一手段，绝大多数问题（证书、cgroup、swap、镜像、配置）在它的日志里都有明确报错；`crictl ps -a` 则能直接看到控制面静态容器是否启动失败。

## 十四、小结

裸机搭建 Kubernetes 集群的完整顺序：

1. **准备**：设主机名、改 hosts、关 SELinux 与防火墙、关 swap、时间同步、内核参数；
2. **装源**：配置 Kubernetes 与容器运行时的 yum 源；
3. **装组件**：所有节点装 kubelet / kubeadm / kubectl / 容器运行时并启动；
4. **改配置**：统一 cgroup driver 为 systemd、配置镜像加速；
5. **初始化**：主节点 `kubeadm init`，保存 join 命令，复制 admin.conf；
6. **加节点**：工作节点 `kubeadm join`；
7. **装网络**：安装 CNI 插件（Flannel / Calico / Cilium）；
8. **验证**：`kubectl get nodes` 全部 Ready。

记忆口诀：**装组件 → 统 cgroup → 主节点 init → 工作节点 join → 装网络 → 看 Ready**。其中最容易踩的三个坑是：cgroup driver 不一致、swap 没关、忘记装网络插件（Node 一直 NotReady）。

学习阶段可以用 minikube / kind 省去以上所有步骤；生产阶段则建议直接用云厂商托管集群，把控制面运维交给专业团队。

参考（笔记原始出处）：<https://k8s.easydoc.net/docs/dRiQjyTY/28366845/6GiNOzyZ/nd7yOvdY>

> 说明：组件版本、仓库地址、kubeadm 参数、CNI 插件清单都可能随版本变化，**以具体版本官方文档为准**。

## 相关笔记

- [java api 版本兼容](java%20api%20%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s%E4%BD%BF%E7%94%A8%E6%9C%AC%E5%9C%B0%E9%95%9C%E5%83%8F-%E4%B8%8D%E6%8B%89%E5%8F%96%E8%BF%9C%E7%A8%8B%E9%95%9C%E5%83%8F.md)
- [k8s创建pod yaml文件详解](k8s%E5%88%9B%E5%BB%BApod%20yaml%E6%96%87%E4%BB%B6%E8%AF%A6%E8%A7%A3.md)
- [k8s安装命令](k8s%E5%AE%89%E8%A3%85%E5%91%BD%E4%BB%A4.md)
- [k8s核心组件](k8s%E6%A0%B8%E5%BF%83%E7%BB%84%E4%BB%B6.md)
