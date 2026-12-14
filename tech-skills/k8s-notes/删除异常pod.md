---
title: 删除异常pod
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# 删除异常pod

删除异常pod

## 1. 背景与是什么

在日常运维中，`kubectl get pods` 是排查集群健康状况的第一条命令。跑久了就会发现，Pod 列表里会长期躺着一批「不正常」的 Pod：

- 状态是 `Evicted`（被驱逐）；
- 状态里出现 `OutOfcpu`（节点 CPU 资源不足，调度器无法满足请求）；
- 状态是 `Terminating` 且长时间不消失（删除卡住）。

这些 Pod 有一个共同点：**它们已经不再承载业务流量**，但仍然占据 etcd 里的记录、出现在各种列表和监控面板里，甚至被 HPA、Service 的 Endpoint 计算、监控采集脚本误当成「存在的实例」，造成误判。所以需要把它们清理掉。

本文整理的就是「发现异常 Pod → 批量删除 → 必要时强制删除」这一整套操作，以及每个操作背后的机制和风险。

## 2. 核心概念与原理

### 2.1 Pod 的生命周期与 Phase

Pod 的 `status.phase` 只有有限的几个取值：`Pending`、`Running`、`Succeeded`、`Failed`、`Unknown`。注意 `Evicted` **不是** phase，而是 `status.reason`；`Terminating` 也不是 phase，而是删除过程中的中间状态（`metadata.deletionTimestamp` 被置位）。所以从 `kubectl get pods` 的 STATUS 列看到的东西，其实是 phase、reason、容器状态综合计算出来的展示值，不能简单等同于 phase。

### 2.2 Evicted 是怎么来的

Pod 被驱逐（Evicted）最常见的触发者是 **kubelet 的节点压力驱逐（Node-pressure Eviction）**：当节点的可用内存、磁盘空间、inode 或 PID 低于阈值（软阈值会配合 `--eviction-soft-grace-period` 宽限期，硬阈值立即触发）时，kubelet 会按照 Pod 的 QoS 等级和实际使用量排序，杀掉「最该被牺牲」的 Pod。排序规则大致是：

1. 首先是 `BestEffort`（没有设置 requests/limits）的 Pod；
2. 然后是 `Burstable`（设置了 requests 但 requests < limits 或只设了一部分）且**实际使用量超过 requests** 的 Pod；
3. 最后才是 `Guaranteed`（requests == limits 且都设置了）。

此外还有几类驱逐来源：

- **API 发起的驱逐（Eviction API）**：通过 `kubectl drain` 或 PodDisruptionBudget（PDB）受控地驱逐，属于「优雅驱逐」，通常配合节点维护使用；
- **节点 NotReady 超时**：节点失联超过 `--pod-eviction-timeout`（默认 5 分钟）后，节点控制器把 Pod 标记为删除/驱逐；
- **污点（Taint）容忍超时**：NoExecute 污点没人容忍时，Pod 会被驱逐。

被驱逐的 Pod 本身已经终止了容器，但**对象仍然保留**（因为它没有 owner，或者它的 owner 不再重建它），便于事后排查原因。保留大量 Evicted 记录会让 apiserver 与 etcd 承担无谓的负担。

### 2.3 OutOfcpu 是怎么来的

`OutOfcpu` 属于调度失败原因（`FailedScheduling` 的 reason 之一），表示 Pod 因为节点 CPU 资源不足而无法被调度。此时 Pod 的 STATUS 通常显示 `Pending`，原因写在 `status.conditions` 或 Events 中。常见诱因：

- 大量 Pod 集中部署在某几个节点上；
- Pod 的 `resources.requests.cpu` 设置过大，节点可分配 CPU 被「占满」但实际负载很低（超卖过度）；
- 存在 `system-reserved` / `kube-reserved` 预留，节点 Allocatable 小于 Capacity；
- 节点被打了污点或 `nodeSelector` 限制，候选节点太少。

需要强调的是：**OutOfcpu 的 Pod 没有运行任何容器，删除它们不会中断业务**，但也不解决根因，根因是资源规划或调度约束问题。

### 2.4 Terminating 为什么删不掉

`kubectl delete pod` 的默认流程是：

1. apiserver 给 Pod 打上 `deletionTimestamp`（宽限期默认 30 秒，来自 Pod 的 `terminationGracePeriodSeconds`）；
2. kubelet 收到删除事件，向容器发送 SIGTERM，等待 grace period，超时后 SIGKILL；
3. 所有容器停止后，kubelet 上报 Pod 已终止，apiserver 才真正从 etcd 删除对象。

如果其中任何一环卡住（kubelet 挂了、节点宕机、节点网络分区、容器运行时异常、finalizer 未清理），Pod 就会一直停在 `Terminating`。此时常规删除命令会一直等，直到 `--timeout` 超时。

### 2.5 强制删除的语义（`--force --grace-period=0`）

`--force --grace-period=0` 的含义是「**跳过优雅退出流程，立即从 API 中移除对象**」。它的执行路径是 apiserver 直接把对象从存储中删掉，**不再等待 kubelet 确认**。这带来两个必须知道的副作用：

- Pod 对应的容器**可能仍在节点上运行**，变成「孤儿容器」，占用资源却不受 K8s 管理，需要人工（或重启 containerd/docker）清理；
- 有状态组件（如使用本地卷的数据库）如果还在写数据，直接强删有数据损坏风险。

所以强制删除只应用于「确认节点已不可恢复，或业务已确认可丢弃」的场景。

## 3. 详细用法

### 3.1 发现异常 Pod

```bash
# 查看当前命名空间所有 Pod
kubectl get pods

# 查看所有命名空间（集群级排查）
kubectl get pods -A

# 查看更详细的状态列（节点、IP、是否有 owner）
kubectl get pods -o wide

# 查看 Pod 的详细事件，定位原因
kubectl describe pod <PODNAME>
```

### 3.2 清理 Evicted 的 Pod（原文命令）

```bash
# 打印所有Evicted  的 pod
kubectl get pods | grep Evicted | awk '{print $1}'

# 批量删掉pod
kubectl get pods | grep Evicted | awk '{print $1}' | xargs kubectl delete pod
```

命令拆解：

- `kubectl get pods` 输出第一列是 Pod 名；
- `grep Evicted` 过滤出 STATUS 列含 Evicted 的行；
- `awk '{print $1}'` 只取第一列（Pod 名），这是管道里最关键的一步，避免把 STATUS、RESTARTS 等列当成参数传给 delete；
- `xargs kubectl delete pod` 把每行作为参数拼到 `kubectl delete pod` 后面，逐个删除。

`xargs` 默认按空白分割，一次可以传多个参数，所以效果是「批量删除」，比 while 循环逐个调用快。删除已 Evicted 的 Pod 是**安全**的，因为它们已经终止，不涉及优雅退出。

### 3.3 清理 OutOfCpu 的 Pod（原文命令）

```bash
# 打印所有OutOfCpu 的 pod
kubectl get pods | grep OutOfcpu | awk '{print $1}'

# 批量删掉pod
kubectl get pods | grep OutOfcpu | awk '{print $1}' | xargs kubectl delete pod
```

> 注意：原文命令里 grep 的关键字写成了 `OutOfcpu`（c 小写）。`grep` 默认区分大小写，若实际输出是 `OutOfcpu` 则可命中；若你的集群输出为 `OutOfCpu` 或其他大小写形式，请改成 `grep -i outofcpu` 以避免漏删。同理，Evicted 的过滤也可以写成 `grep -i evicted`。

### 3.4 清理 Terminating 的 Pod（原文命令）

```bash
# 删除POD
kubectl delete pod PODNAME --force --grace-period=0

# 删除NAMESPACE
kubectl delete namespace NAMESPACENAME --force --grace-period=0
```

第二条要特别小心：删除 Namespace 会级联删除其中所有对象，K8s 会先删里面的资源，最后删 namespace 对象本身，卡住时用 `--force --grace-period=0` 强删 namespace **并不会立刻清空里面的资源**，反而可能让残余资源处于「没有 namespace」的状态，清理起来更麻烦。推荐做法是：强删 namespace 之前，先把 namespace 的 finalizer 去掉（补丁操作），或先确认其中已无业务负载。

```bash
# 查看卡住的 namespace 的 finalizers
kubectl get namespace NAMESPACENAME -o json | jq '.spec.finalizers'

# 常见做法：清空 finalizers（务必确认业务已无残留、且备份在先）
kubectl patch namespace NAMESPACENAME -p '{"metadata":{"finalizers":[]}}' --type=merge
```

### 3.5 更稳妥的批量删除写法

`xargs` 方式虽然快，但有几个隐患：匹配到无关行、一次删太多无法回退、跨命名空间时只作用于当前 namespace。更可控的写法：

```bash
# 只看不动：先确认要删的清单（建议先 dry-run）
kubectl get pods -A --field-selector=status.phase=Failed -o name

# 用 JSONPath 精确取名字，避免 grep 误伤
kubectl get pods -o jsonpath='{range .items[?(@.status.reason=="Evicted")]}{.metadata.name}{"\n"}{end}'

# 配合 xargs -r（GNU 环境：没有输入时不执行命令）
kubectl get pods -o jsonpath='{range .items[?(@.status.reason=="Evicted")]}{.metadata.name}{"\n"}{end}' \
  | xargs -r kubectl delete pod
```

字段选择器 `status.phase=Failed` 可以一次性拿到所有终止态 Pod（Evicted 的 Pod 其 phase 为 Failed），比字符串匹配更准确。

### 3.6 预防胜于清理

- 给关键业务配置 **PodDisruptionBudget**，避免节点维护时把副本全部赶走；
- 为 Pod 设置**合理的 requests/limits**，避免被归入 BestEffort 而最先被驱逐；
- 开启 **kubelet 驱逐阈值告警**和节点资源使用率监控，在真正驱逐发生前扩容或驱逐低优负载；
- 配置 **LimitRange / ResourceQuota**，避免单个命名空间把节点资源占满导致他人 `OutOfcpu`；
- 对 Job/CronJob 产生的已完成 Pod 设置 `ttlSecondsAfterFinished`，自动清理；
- 用 `kubectl get pods --sort-by=.status.startTime` 或定期脚本清理长期残留。

## 4. 典型示例（含输出说明）

```bash
$ kubectl get pods
NAME                          READY   STATUS    RESTARTS   AGE
nginx-6799fc88d8-2xkqz        1/1     Running   0          3d
order-7c9d5f8b6-abcde         0/1     OutOfcpu  0          2h
pay-5d4c8f9a7-fghij           0/1     Evicted   0          1d
user-6b8f7d5c4-klmno          0/1     Evicted   0          1d
report-9f8e7d6c5-pqrst        0/1     Terminating   0      45m

$ # 打印所有 Evicted 的 pod
$ kubectl get pods | grep Evicted | awk '{print $1}'
pay-5d4c8f9a7-fghij
user-6b8f7d6c4-klmno

$ # 批量删掉pod
$ kubectl get pods | grep Evicted | awk '{print $1}' | xargs kubectl delete pod
pod "pay-5d4c8f9a7-fghij" deleted
pod "user-6b8f7d6c4-klmno" deleted

$ # 卡住的 Terminating，常规删除会一直等
$ kubectl delete pod report-9f8e7d6c5-pqrst --wait=true --timeout=30s
# （等待 30 秒后超时，Pod 仍在 Terminating）

$ # 强制删除
$ kubectl delete pod report-9f8e7d6c5-pqrst --force --grace-period=0
warning: Immediate deletion does not wait for confirmation that the running resource has been terminated. The resource may continue to run on the cluster indefinitely.
pod "report-9f8e7d6c5-pqrst" force deleted
```

注意最后那条 warning：强制删除只是让 API 层面的对象消失，节点上的容器**可能仍在运行**，需要登录节点用 `crictl ps` / `docker ps` 确认并清理。

## 5. 常见问题与注意事项

**（1）`grep` 误伤**
`kubectl get pods | grep Evicted` 匹配的是整行，如果 Pod 名里带 `evicted` 字样也会命中。用 `-i`/`-w` 或改用 field-selector / jsonpath 更安全。

**（2）默认只作用于当前 namespace**
上面的命令没有 `-n`，只处理 `kubectl config` 当前上下文指向的 namespace。要全集群清理必须加 `-A`（或 `--all-namespaces`），此时 `awk '{print $1}'` 取到的是**命名空间名**而不是 Pod 名，需要改用 `-o jsonpath` 或 `awk '{print $1" "$2}'` 配合 `-n` 逐个处理。

**（3）批量删除的数量控制**
`xargs` 一次可能拼很多参数，Pod 极多时可能超出命令行长度或给 apiserver 造成压力。可以用 `xargs -n 20 kubectl delete pod` 分批，或加 `-p` 交互确认。

**（4）强制删除有状态应用的风险**
MySQL、Redis、etcd 这类使用本地卷或 RWO 持久卷的 Pod 强删后，卷可能被重新挂到新 Pod 上，出现双写、数据损坏。优先尝试恢复节点（重启 kubelet / containerd），再考虑强删。

**（5）删了又出现**
如果删除后立刻又冒出一批 Evicted / OutOfcpu，说明根因（节点资源不足、调度约束、PDB 配置）没解决，应回到 `kubectl describe node` 查看 Allocatable 与已分配资源，而不是继续删。

**（6）命名空间卡在 Terminating**
多数是 finalizer 或某个资源删不掉。逐个 `kubectl get all -n <ns>`、`kubectl get pvc -n <ns>` 排查，必要时清 finalizer；**清 finalizer 属于危险操作**，会跳过正常的清理流程，可能留下存储卷、负载均衡器等云资源泄漏，务必在确认后执行。

**（7）权限**
批量删除需要对应 namespace 的 `delete` 权限；`kubectl delete namespace` 需要集群级权限。权限不足时会看到 `Error from server (Forbidden)`。

**（8）版本差异**
`--force` 与 `--grace-period` 的行为在不同 kubectl 版本上基本一致，但 API 对象级字段（如 Pod 的 `spec.terminationGracePeriodSeconds` 默认值、驱逐相关 kubelet 参数默认值）随版本变化，**以具体版本为准**。

## 6. 进阶：根因定位与常态化治理

### 6.1 先定位根因，再决定删不删

删除异常 Pod 只是「打扫卫生」，真正有价值的是弄清楚它们为什么产生。定位顺序建议如下：

```bash
# 1. 看节点资源与可分配量
kubectl describe node <节点名> | sed -n '/Capacity/,/Allocated/p'
# 关注 Capacity、Allocatable、Allocated resources 三段

# 2. 看哪些 Pod 占了最多资源
kubectl top pod -A --sort-by=cpu | head -20
kubectl top pod -A --sort-by=memory | head -20

# 3. 看节点事件（驱逐、压力、NotReady 都会出现在这里）
kubectl get events -A --sort-by=.lastTimestamp | tail -50

# 4. 看 kubelet 日志里的驱逐记录（在节点上执行）
sudo journalctl -u kubelet --since "1 hour ago" | grep -i evict
```

`kubectl describe node` 的输出里，`Allocated resources` 展示的是「已分配请求量」而非实际使用量。CPU 被 `OutOfcpu` 卡住时，通常是「分配量满了但实际使用很低」——也就是 requests 写得太保守或太大，需要调整 requests 或扩容节点。

### 6.2 `kubectl get pods` 输出列怎么读

排查时先把列看懂，能省很多时间：

- `READY`：就绪容器数 / 总容器数，`0/1` 说明容器未通过就绪探针或已退出；
- `STATUS`：综合展示值，可能是 phase（Running/Pending）、reason（Evicted）、删除中（Terminating）、容器状态（CrashLoopBackOff、OOMKilled、ImagePullBackOff）等；
- `RESTARTS`：容器重启次数，数值持续增长说明容器反复崩溃；
- `AGE`：Pod 创建至今的时长。

其中真正需要「删除清理」的一般只有 Evicted、Completed、Error 这类**已终止**的 Pod；而 CrashLoopBackOff、ImagePullBackOff、Pending 属于**仍在运行或等待调度**的 Pod，删掉只会掩盖问题——它们应该通过看日志、看事件、改配置来解决。

### 6.3 常态化清理脚本

把清理动作做成定时任务时，务必遵守三条原则：**只删已终止的 Pod**、**限定命名空间范围**、**保留可观测的日志**。

```bash
#!/usr/bin/env bash
set -euo pipefail

NS_LIST=${NS_LIST:-"pro"}          # 只处理指定命名空间，避免误伤
LOG=/var/log/k8s-pod-cleanup.log

for NS in ${NS_LIST}; do
  # 用 field-selector 只取 phase=Failed 的 Pod（即已终止的 Evicted/Error 等）
  kubectl get pods -n "${NS}" --field-selector=status.phase=Failed \
    -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' > /tmp/failed-pods.txt

  COUNT=$(wc -l < /tmp/failed-pods.txt)
  echo "$(date '+%F %T') ns=${NS} failed_pods=${COUNT}" >> "${LOG}"

  if [ "${COUNT}" -gt 0 ]; then
    # 逐个删除并记录结果
    while read -r POD; do
      [ -z "${POD}" ] && continue
      kubectl delete pod "${POD}" -n "${NS}" --wait=false >> "${LOG}" 2>&1 || true
    done < /tmp/failed-pods.txt
  fi
done
```

要点：

- `--wait=false` 让删除命令立即返回，不阻塞定时任务；
- 失败也继续（`|| true`），避免一个 Pod 卡住整个任务；
- 先统计数量再删，日志里能看出清理量是否异常增长——数量突增本身就是告警信号。

### 6.4 用 TTL 与垃圾回收减少残留

与其定期人工清理，不如让集群自己回收：

- **Job / CronJob** 设置 `ttlSecondsAfterFinished`，完成后自动删除 Pod；
- **Deployment** 的 `revisionHistoryLimit` 控制保留多少个历史 ReplicaSet（默认 10），保留太多会堆积对象；
- **节点驱逐的 Pod** 由 kubelet 产生，K8s 不会自动删除它们（保留是为了排查），所以这一类仍需脚本或手动清理。

### 6.5 告警与监控

建议把下面几类指标纳入告警，而不是等 Pod 堆多了才发现：

- 节点 `Allocatable` 使用率持续高于 80%；
- 单位时间内 Evicted Pod 数量突增；
- 长期处于 Pending 的 Pod 数量（对应调度失败，如 `OutOfcpu`）；
- 处于 Terminating 超过 10 分钟的 Pod（说明删除流程卡住，节点可能异常）。

### 6.6 与垃圾回收（Garbage Collection）的关系

K8s 内部有一套垃圾回收机制：带有 `ownerReferences` 的对象会在属主被删除后被自动清理。Pod 的属主通常是 ReplicaSet、StatefulSet、Job 或 DaemonSet，正常情况下删除属主，Pod 会随之消失。

但**被驱逐的 Pod 是一个例外**：它的属主（ReplicaSet）还活着，Pod 只是被 kubelet 终止并标记为 Evicted，K8s 不会主动删除这个残留对象，原因就是「保留现场便于排查」。理解了这一点，就明白为什么 Evicted 的 Pod 必须靠人工或脚本清理——它不属于垃圾回收的职责范围。

另外，垃圾回收只做「删除」不做「重建」，这与驱逐场景的语义不同：驱逐是「这一份实例不要了」，控制器随后会按副本数补建新的 Pod（补出来的 Pod 可能落到别的节点上），所以驱逐之后服务容量通常会自动恢复，前提是集群里还有可用资源。

## 7. 小结

- `Evicted` / `OutOfcpu` / `Terminating` 是三类最常见的「异常 Pod」，前两者已不占业务资源，清理安全；`Terminating` 卡住才需要强制删除。
- 批量清理的标准写法：`kubectl get pods | grep <关键字> | awk '{print $1}' | xargs kubectl delete pod`，先用「打印」版本确认清单，再执行删除。
- 强制删除用 `kubectl delete pod <NAME> --force --grace-period=0`，本质是绕过 kubelet 确认直接删 API 对象，容器可能残留，**不能当成常规手段**。
- 删除 namespace 强删要格外谨慎，优先清理 finalizer 并确认无残留。
- 治本之道是资源配额、PDB、合理的 requests/limits 与监控告警，让异常 Pod 少产生。

## 相关笔记

- [java api 版本兼容](java%20api%20%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s%E4%BD%BF%E7%94%A8%E6%9C%AC%E5%9C%B0%E9%95%9C%E5%83%8F-%E4%B8%8D%E6%8B%89%E5%8F%96%E8%BF%9C%E7%A8%8B%E9%95%9C%E5%83%8F.md)
- [k8s创建pod yaml文件详解](k8s%E5%88%9B%E5%BB%BApod%20yaml%E6%96%87%E4%BB%B6%E8%AF%A6%E8%A7%A3.md)
- [k8s安装命令](k8s%E5%AE%89%E8%A3%85%E5%91%BD%E4%BB%A4.md)
- [k8s核心组件](k8s%E6%A0%B8%E5%BF%83%E7%BB%84%E4%BB%B6.md)
