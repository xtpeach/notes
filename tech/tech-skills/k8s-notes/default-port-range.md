---
title: 默认端口范围
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# 默认端口范围

默认端口范围

## 1. 背景与是什么

在 Kubernetes 里，「端口」是个高频出问题的点：服务访问不通、端口冲突、客户端连不上、负载均衡健康检查失败，很多时候排查到最后就是端口范围或端口映射没搞清。

原文记录的核心结论是：

> 默认情况下，k8s 集群 nodePort 分配的端口范围为：30000-32767

这条结论来自 **kube-apiserver 的启动参数 `--service-node-port-range`**，其默认值就是 `30000-32767`。也就是说，Service 类型为 NodePort 时，如果你没有显式指定 `nodePort`，集群会自动从这个区间里挑一个没被占用的端口，分配给这个 Service。

理解这个范围的价值在于：

- 知道「NodePort 会占用节点上 30000-32767 的端口」，配置防火墙/安全组时不会漏开；
- 排查「节点端口被占用」「端口超出范围报错」时有据可依；
- 规划集群网络时，可以避免 NodePort 区间与宿主机上已有服务冲突；
- 需要自定义范围时，知道去改哪个参数。

## 2. 核心概念与原理

### 2.1 Service 的三种常见类型与端口

| 类型 | 作用范围 | 端口相关字段 |
| --- | --- | --- |
| ClusterIP（默认） | 仅集群内部可达 | `port`、`targetPort` |
| NodePort | 集群内 + 通过「任意节点 IP:nodePort」从外部可达 | `port`、`targetPort`、`nodePort` |
| LoadBalancer | 由云厂商/外部 LB 提供公网入口 | `port`、`targetPort`、`nodePort`（通常由 LB 转发到 NodePort） |

三个端口字段的含义必须分清：

- `port`：Service 自身对外暴露的端口（**集群内部**访问 `ClusterIP:port` 用它）；
- `targetPort`：流量最终转发到 Pod 里的哪个容器端口（可以是端口号，也可以是容器端口的 `name`）；
- `nodePort`：**节点上**监听的端口，只有 NodePort / LoadBalancer 类型才有意义。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  type: NodePort
  selector:
    app: myapp
  ports:
    - name: http
      port: 80          # Service 端口：集群内访问 myapp:80
      targetPort: 8080  # 容器端口：Pod 里 nginx 监听 8080
      nodePort: 30080   # 节点端口：外部访问 <任意节点IP>:30080
```

访问链路是：`客户端 → 节点IP:30080 → kube-proxy 规则 → Service 转发 → PodIP:8080`。

### 2.2 nodePort 的分配机制

NodePort 的分配由 apiserver 内置的端口分配器完成，规则是：

- 范围来自 `--service-node-port-range`（默认 `30000-32767`，共 32768 个端口中的 2768 个可用端口）；
- 一个端口在同一时刻只能被一个 Service 占用；
- 未显式指定 `nodePort` 时，自动挑选一个当前空闲的端口；
- 显式指定 `nodePort` 时，必须落在范围内且未被占用，否则创建/更新会失败。

超出范围的典型报错：

```text
The Service "myapp" is invalid: spec.ports[0].nodePort: Invalid value: 8080: provided port is not in the valid range. The range of valid ports is 30000-32767
```

### 2.3 为什么不默认开放 1-1024

把 NodePort 默认放在 30000 以上，是有意的设计：

- **避免与宿主机常用服务冲突**：节点上通常已有 sshd(22)、httpd/nginx(80/443)、数据库等，低端口更容易撞车；
- **降低权限要求**：1024 以下是特权端口（well-known ports），监听它们需要 root 权限，kubelet/kube-proxy 的实现复杂度与风险都会上升；
- **预留管理面端口**：控制面组件（apiserver 6443、kubelet 10250、scheduler 10259 等）都集中在低端口区间。

### 2.4 与其他端口范围的区分

新手常把几个「范围」混为一谈，这里列清楚：

| 概念 | 默认值 | 由谁决定 | 说明 |
| --- | --- | --- | --- |
| NodePort 范围 | `30000-32767` | kube-apiserver `--service-node-port-range` | 节点上暴露的 Service 端口 |
| Service ClusterIP 范围 | 通常为 `10.96.0.0/12`（kubeadm 默认，具体以集群配置为准） | kube-apiserver `--service-cluster-ip-range` | 每个 Service 分配一个虚拟 IP |
| Pod CIDR | 由 CNI 插件与 `--pod-network-cidr` 决定 | kubeadm / CNI | Pod 的真实 IP 段 |
| 容器端口 `containerPort` | 无默认值 | 用户在 Pod 清单里声明 | 主要是文档性质，真正监听由进程决定 |
| `hostPort` | 无默认值 | 用户指定 | 直接把容器端口映射到宿主机端口，**不受 NodePort 范围限制**，但会与节点上任何进程抢端口 |

注意最后一行：`hostPort` 不走 NodePort 区间，它用的是你指定的任意端口（通常 1-65535），因此更容易与宿主机进程冲突，官方文档一般建议优先使用 Service 而不是 hostPort。

### 2.5 kube-proxy 与节点监听

NodePort 的实际转发由每台节点上的 **kube-proxy** 负责：

- iptables 模式：在 nat 表的 PREROUTING/OUTPUT 链上生成规则，把 `<节点IP>:<nodePort>` 的流量 DNAT 到后端 Pod；
- IPVS 模式：创建一个虚拟服务（类似 LVS），把 nodePort 作为 virtual service 的端口，性能更好、规则更清晰。

**关键点：只要集群里存在一个 NodePort Service，所有节点（包括没有该 Pod 的节点）都会监听/转发这个 nodePort**（默认 `externalTrafficPolicy: Cluster`）。这是 NodePort 最大的特点，也是很多「为什么我连了一个没有 Pod 的节点也能访问」的疑问的答案。

## 3. 详细用法

### 3.1 查看当前集群的实际范围

参数是 apiserver 的启动参数，所以要去看 apiserver 的进程或静态 Pod 清单：

```bash
# kubeadm 部署的集群：apiserver 是静态 Pod，参数在清单里
sudo grep -o 'service-node-port-range=[^ ]*' /etc/kubernetes/manifests/kube-apiserver.yaml
# 输出示例：
# service-node-port-range=30000-32767

# 或者直接看进程命令行
ps aux | grep kube-apiserver | grep -o 'service-node-port-range=[^ ]*'

# 查看已分配的 nodePort
kubectl get svc -A -o wide | grep -i nodeport
kubectl get svc -A -o jsonpath='{range .items[?(@.spec.type=="NodePort")]}{.metadata.namespace}/{.metadata.name}{"\t"}{range .spec.ports[*]}{.nodePort}{" "}{end}{"\n"}{end}'
```

如果 apiserver 没显式写这个参数，那就是用的默认值 `30000-32767`。

### 3.2 创建 NodePort Service 的两种方式

**方式一：自动分配（推荐）**

```bash
# 命令行把已有 Deployment 暴露为 NodePort，nodePort 由集群自动挑选
kubectl expose deployment myapp --type=NodePort --port=80 --target-port=8080 -n pro

# 查看分配到的端口
kubectl get svc myapp -n pro
# 输出示例：
# NAME    TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
# myapp   NodePort   10.96.145.32    <none>        80:31234/TCP   5s
#                                                       ^^^^^ 分配的 nodePort
```

**方式二：显式指定**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: myapp
  namespace: pro
spec:
  type: NodePort
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080   # 必须在 30000-32767 内且未被占用
EOF
```

显式指定的好处是端口固定，便于防火墙策略与运维习惯；坏处是容易冲突（`already allocated`），且需要自己维护一张端口分配表。

### 3.3 修改 NodePort 范围

范围只能在 apiserver 启动时指定，**修改后必须重启 apiserver 才生效**。

kubeadm 集群通过 `kubeadm-config` 的 `ClusterConfiguration` 设置：

```yaml
apiVersion: kubeadm.k8s.io/v1beta3   # 具体 apiVersion 以 kubeadm 版本为准
kind: ClusterConfiguration
apiServer:
  extraArgs:
    service-node-port-range: "20000-32767"
```

修改方式：编辑 `/etc/kubernetes/manifests/kube-apiserver.yaml`（静态 Pod，kubelet 会自动重建）中的 `--service-node-port-range` 参数，或改配置后重新生成清单。

注意：

- 缩小或平移范围时，**已被占用的 nodePort 可能落在新范围之外**，已有的 Service 仍然能工作，但新分配不会落在范围外；这类调整务必在维护窗口内进行，并提前排查冲突；
- 多控制面节点要保持参数一致，否则各 apiserver 的端口分配视图不同，会出现「一个节点能建、另一个报冲突」的诡异现象。

### 3.4 访问 NodePort 服务的验证

```bash
# 1. 确认 Service 与 nodePort
kubectl get svc myapp -n pro

# 2. 确认后端有 Endpoint（没有 Endpoint 说明 selector 选不到 Pod）
kubectl get endpoints myapp -n pro
kubectl get endpointslice -n pro -l kubernetes.io/service-name=myapp

# 3. 在节点上确认端口被 kube-proxy 接管
sudo ss -lntp | grep 30080
# iptables 模式下不一定能 ss 到，改用：
sudo iptables -t nat -L KUBE-NODEPORTS -n | grep 30080

# 4. 从集群内外访问
curl -I http://<节点IP>:30080/
```

如果第 2 步 Endpoint 为空，端口通了也只会得到连接被拒或超时。

### 3.5 externalTrafficPolicy 的影响

```yaml
spec:
  externalTrafficPolicy: Local   # 可选 Cluster（默认）或 Local
```

- `Cluster`（默认）：流量可以在任意节点被转发到其他节点的 Pod，**会做 SNAT，源 IP 丢失**；
- `Local`：只转发到本节点上的 Pod，没有本地 Pod 时连接被拒绝；**保留客户端源 IP**，但需要客户端做重试或配合 LB 健康检查；
- `Local` 模式下会额外分配一个 `healthCheckNodePort`（同样来自 NodePort 范围），供 LB 做健康探测。

选择 `Local` 时，NodePort 范围的可用端口会略少一些（健康检查端口也从同一个池里分配）。

### 3.6 防火墙与安全组

NodePort 是在**每台节点**上暴露的，所以：

- 节点防火墙（firewalld / ufw / iptables）要放行 30000-32767 或具体端口；
- 云厂商安全组同样要放行；
- 生产环境通常**不建议**直接把 NodePort 暴露到公网，而是配合 Ingress Controller（本身也常以 NodePort 或 LoadBalancer 方式暴露）或云 LB 统一入口。

```bash
# firewalld 示例：放行单个端口
sudo firewall-cmd --add-port=30080/tcp --permanent
sudo firewall-cmd --reload

# 查看已放行端口
sudo firewall-cmd --list-ports
```

## 4. 典型示例（含输出说明）

```bash
$ kubectl create deployment myapp --image=nginx --port=80 -n pro
deployment.apps/myapp created

$ kubectl expose deployment myapp --type=NodePort --port=80 --target-port=80 -n pro
service/myapp exposed

$ kubectl get svc myapp -n pro
NAME    TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
myapp   NodePort   10.96.145.32   <none>        80:31234/TCP   3s

$ kubectl describe svc myapp -n pro | tail -6
Endpoints:         10.244.1.15:80,10.244.2.21:80
Session Affinity:  None
Events:            <none>

$ # 节点 IP 为 192.168.1.10，在任意机器上访问
$ curl -s -o /dev/null -w '%{http_code}\n' http://192.168.1.10:31234/
200

$ # 显式指定一个超出范围的端口，观察报错
$ kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: bad-svc
  namespace: pro
spec:
  type: NodePort
  selector: {app: myapp}
  ports:
    - port: 80
      targetPort: 80
      nodePort: 8080
EOF
The Service "bad-svc" is invalid: spec.ports[0].nodePort: Invalid value: 8080: provided port is not in the valid range. The range of valid ports is 30000-32767
```

输出要点：

- `80:31234/TCP` 中冒号后面的就是自动分配的 nodePort；
- `Endpoints` 非空说明 selector 正确匹配到了 Pod；
- 显式指定 8080 被拒绝，正是因为它不在 `30000-32767` 范围内。

## 5. 常见问题与注意事项

**（1）NodePort 端口冲突**
显式指定的端口已被占用时会报 `provided port is already allocated`。解决：换一个端口，或让集群自动分配。

**（2）访问 NodePort 超时**
按顺序排查：Endpoint 是否为空 → 节点防火墙/安全组是否放行 → 目标节点上 kube-proxy 是否正常 → 客户端是否走了代理。

**（3）只有某几个节点能访问**
检查节点是否就绪（`kubectl get nodes`）、kube-proxy 是否在该节点运行、是否有网络策略拦截。

**（4）改了 apiserver 参数不生效**
`--service-node-port-range` 只在启动时读取，必须重启 apiserver；静态 Pod 模式下 kubelet 会自动重建，但要确认清单确实被改写且未被 kubeadm 升级覆盖。

**（5）NodePort 用光了**
集群规模很大、Service 很多时，2768 个端口可能不够。可以扩大范围，但要注意与节点上其他服务端口的冲突；更好的做法是引入 Ingress 或 LoadBalancer，让多个服务共用 80/443。

**（6）NodePort 与 hostPort 混淆**
NodePort 由 Service 管理、落在 30000-32767；hostPort 由 Pod 声明、可以是任意端口。两者都会占用节点端口，混用时更容易冲突。

**（7）`targetPort` 写错**
`targetPort` 必须与容器实际监听端口一致。容器里 nginx 听 8080 而 Service 写 80，会得到「连接建立但无响应/502」。用端口 `name` 引用可以减少这类错误。

**（8）多网卡/多 IP 节点**
NodePort 监听在所有节点 IP 上（`0.0.0.0`），但如果节点有多个网卡、路由不对称，可能出现来回路径不一致导致连接被丢弃，排查时用具体 IP 逐个验证。

**（9）安全风险**
NodePort 默认对所有能路由到节点的客户端开放。生产环境务必配合防火墙、NetworkPolicy，并尽量通过 Ingress/LB 统一收口，不要把 30000-32767 整段暴露到公网。

**（10）版本与发行版差异**
默认值 `30000-32767` 是 kube-apiserver 的通用默认值，但**具体集群可能已被修改**（部分发行版或安装工具有自己的默认值），同时 ClusterIP 范围、kubeadm 的 `apiVersion` 等细节也随版本变化，**以具体版本与集群实际配置为准**。

## 6. 进阶：端口全景与排查方法论

### 6.1 集群里到底有哪些端口

把「端口」这件事放在一张全景图里看，能避免很多误判。下面按暴露面分类（**具体数值可能随版本与安装方式变化，以实际环境为准**）：

| 组件 | 典型端口 | 暴露范围 | 说明 |
| --- | --- | --- | --- |
| kube-apiserver | 6443（常用） | 控制面节点 | 所有 kubectl 请求的入口，必须保证可达且受控 |
| kubelet | 10250 | 每台节点 | 节点代理接口，权限较高，**禁止暴露到公网** |
| kube-scheduler | 10259 | 控制面节点 | 调度器健康检查接口 |
| kube-controller-manager | 10257 | 控制面节点 | 控制器健康检查接口 |
| etcd | 2379 / 2380 | 控制面节点 | 2379 供客户端访问，2380 用于节点间同步 |
| CoreDNS | 53 | 集群内 Pod 网段 | 集群 DNS 服务 |
| NodePort Service | 30000-32767 | 每台节点 | 本文讨论的范围 |
| hostPort 容器 | 用户指定 | 所在节点 | 不受 NodePort 范围限制 |
| Ingress Controller | 80 / 443 | 入口节点 | 通常通过 NodePort 或 LoadBalancer 对外 |

排查「连不上」时，先判断目标端口属于哪一类，再决定用什么工具验证。

### 6.2 排查端口问题的标准流程

```bash
# 第 1 步：确认 Service 的类型与端口三元组
kubectl get svc myapp -n pro -o yaml | grep -A8 'ports:'

# 第 2 步：确认 nodePort 是否在合法范围内
kubectl get svc myapp -n pro -o jsonpath='{.spec.ports[*].nodePort}{"\n"}'

# 第 3 步：确认后端有 Endpoint
kubectl get endpoints myapp -n pro

# 第 4 步：在节点上确认端口监听/转发规则
sudo ss -lntp | grep -E ':30080'
sudo iptables -t nat -L KUBE-NODEPORTS -n | grep 30080     # iptables 模式
sudo ipvsadm -ln | grep -A3 30080                          # ipvs 模式

# 第 5 步：在 Pod 内验证 targetPort 是否真的在监听
kubectl exec -it <PODNAME> -n pro -- ss -lntp

# 第 6 步：检查节点防火墙与云安全组
sudo firewall-cmd --list-ports
```

这六步覆盖了绝大多数场景：端口不存在、范围不合法、后端为空、节点未转发、容器没监听、网络被拦。逐级验证比「凭感觉改配置」高效得多。

### 6.3 `kubectl port-forward` 与 NodePort 的区别

调试时常用的端口转发与 NodePort 完全是两回事：

```bash
# 把 Pod 的 8080 转发到本机 8888（仅本机可访问，调试用）
kubectl port-forward pod/<PODNAME> 8888:8080 -n pro

# 转发 Service
kubectl port-forward svc/myapp 8888:80 -n pro
```

区别在于：

- `port-forward` 走的是 apiserver 的 SPDY/WebSocket 通道，**不经过 kube-proxy、不占用 NodePort**，也不受 NodePort 范围限制；
- 它只在**发起命令的那台机器**上监听，外部访问不到；
- 适合临时调试，不适合长期或高并发使用（性能与稳定性都不如正经的 Service 入口）。

### 6.4 `hostNetwork` 的特殊影响

如果 Pod 设置了 `hostNetwork: true`，容器直接使用宿主机的网络命名空间：

- 容器监听的端口**直接占用节点端口**，不再经过 kube-proxy 转发；
- 这类 Pod 不能再用 `hostPort`（本身已在宿主机网络上）；
- 端口冲突风险显著上升，调度到同一节点的多个 hostNetwork Pod 监听同端口会启动失败；
- 常见于需要节点网络能力的组件（部分 CNI 插件、监控采集器、Ingress Controller）。

也就是说，**NodePort 范围之外，还有 hostNetwork 与 hostPort 这两类「抢占节点端口」的来源**，排查端口占用时要把它们一并算进去。

### 6.5 端口规划的建议

- **给 NodePort 建端口台账**：团队约定不同业务使用不同的号段（例如 30000-30099 给订单、30100-30199 给支付），显式指定 nodePort 时按号段分配，冲突概率大幅下降；
- **能用 Ingress 就不直接暴露 NodePort**：多个服务共用 80/443，按域名或路径路由，减少端口管理与防火墙开放面；
- **生产环境缩小暴露面**：不要把整个 30000-32767 段在安全组里放开，只放行实际使用的端口；
- **避免在节点上跑与 NodePort 区间重叠的服务**：宿主机上的自建服务（监控 agent、自定义脚本）尽量避开该区间；
- **改范围前先盘点**：把现有 nodePort 全部导出（见 3.1 节的 jsonpath 命令），确认新范围能容纳现有端口，再安排维护窗口变更。

### 6.6 与其他网络参数的联动

NodePort 范围只是集群网络配置的一小块，实际规划时还要一并考虑：

- **ClusterIP 范围**（`--service-cluster-ip-range`）：决定 Service 虚拟 IP 从哪个网段分配，**不能与 Pod CIDR、节点网段重叠**，否则会出现路由混乱；
- **Pod CIDR**（`--pod-network-cidr`）：由 CNI 插件使用，决定 Pod IP 段；
- **节点网段**：物理网络已规划的地址段。

三者与 NodePort 一起构成集群的网络设计。任何一项改动都要评估对存量服务的影响，尤其是 Service CIDR 变更几乎等同于「重建集群」，**不要在运行中的集群上随意修改**。

## 7. 小结

- 默认情况下 Kubernetes 的 NodePort 分配范围是 **30000-32767**，由 kube-apiserver 的 `--service-node-port-range` 决定，默认避开特权端口以减少与宿主机服务的冲突。
- Service 的三个端口必须分清：`port`（Service 端口）、`targetPort`（容器端口）、`nodePort`（节点端口）。
- NodePort 由 kube-proxy 在**所有节点**上转发，默认会做 SNAT 丢失源 IP；需要保留源 IP 时用 `externalTrafficPolicy: Local`，但会多占一个健康检查端口。
- 排查端口问题的标准顺序：范围是否合规 → Endpoint 是否为空 → 节点防火墙/安全组 → kube-proxy 状态。
- 改范围要改 apiserver 参数并重启，多控制面节点保持一致；生产环境尽量用 Ingress/LB 收口，避免整段 NodePort 暴露。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
