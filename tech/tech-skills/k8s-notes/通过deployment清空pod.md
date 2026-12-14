---
title: 通过Deployment清空pod
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# 通过Deployment清空pod

通过Deployment清空pod

## 1. 背景与是什么

「清空 Pod」这个需求在运维中非常常见，典型场景有：

- 节点维护、缩容、迁移前，需要把某个服务在特定节点上的实例先撤掉；
- 业务要下线但资源对象还想保留（保留配置、保留历史版本，方便随时拉起）；
- 疑似内存泄漏、连接泄漏，希望把整个服务「冷重启」一遍；
- 变更窗口期临时停服，避免脏数据写入；
- 集群资源紧张，先把非核心服务缩到 0 让出资源。

「清空」不等于「删除」。**删除 Deployment** 会连同它的 Pod、ReplicaSet 一起被垃圾回收，配置与历史版本一并消失；而**清空**只把副本数（`spec.replicas`）调成 0，Deployment 对象、选择器、模板、历史 ReplicaSet 都保留，随时可以一条命令拉回来。实现这个动作的标准手段就是 `kubectl scale --replicas=0`。

原文记录的命令是：

```bash
kubectl scale --replicas=0 -n pro "$RESOURCE_NAME" --timeout=360s
```

含义：在 `pro` 这个命名空间里，把名为 `$RESOURCE_NAME` 的工作负载副本数调整为 0，最多等待 360 秒完成。

## 2. 核心概念与原理

### 2.1 Deployment → ReplicaSet → Pod 三层结构

Deployment 是「声明式」的控制器，它并不直接管理 Pod，而是通过 ReplicaSet 间接管理：

```
Deployment
   └── ReplicaSet（对应一个 Pod 模板版本）
           └── Pod（副本数由 replicas 决定）
```

- Deployment 负责**版本与滚动更新**：每次修改 Pod 模板就生成一个新的 ReplicaSet；
- ReplicaSet 负责**维持副本数**：不断对比「期望副本数」与「实际 Pod 数」，多了就删、少了就建；
- Pod 是最终运行载体。

因此把 Deployment 的 `spec.replicas` 改成 0，实际发生的是：

1. apiserver 写入新的期望值；
2. Deployment 控制器把该值同步给它当前的主 ReplicaSet；
3. ReplicaSet 控制器发现「期望 0、实际 N」，于是逐个删除 Pod；
4. Pod 进入 `Terminating`，kubelet 按优雅退出流程停止容器；
5. 全部 Pod 结束后，Deployment 对象仍在，`spec.replicas=0`，**没有任何 Pod 处于运行态**。

### 2.2 为什么 scale 到 0 是「安全」的

- **它是声明式的**：不是「杀掉进程」，而是「告诉控制器我不要副本了」。控制器会按正常删除流程（SIGTERM → 宽限期 → SIGKILL）处理，容器有机会执行 preStop 钩子、关闭连接池、刷盘；
- **它不产生孤儿 Pod**：Pod 由 ReplicaSet 拥有，被删除后不会残留；
- **可逆**：改回副本数即可重建，新 Pod 使用的是当前模板，包含最新的镜像与配置；
- **历史版本保留**：老的 ReplicaSet 仍在（受 `revisionHistoryLimit` 控制，默认 10），可以随时 `kubectl rollout undo`。

### 2.3 优雅退出机制

删除 Pod 时的时间线大致是：

1. Pod 打上 `deletionTimestamp`，宽限期取 `spec.terminationGracePeriodSeconds`（默认 30s）；
2. 与此同时，Pod 从 Service 的 Endpoints / EndpointSlice 中摘除，流量停止进入（**摘除与终止是并行进行的**，所以极少数情况下仍会有请求打进来，这就是 preStop 钩子与延迟存在的意义）；
3. kubelet 执行 `lifecycle.preStop` 钩子（如果配置了）；
4. kubelet 向容器主进程发 SIGTERM；
5. 宽限期到仍未退出，发 SIGKILL；
6. kubelet 上报终止完成，apiserver 移除 Pod 对象。

对应到 `kubectl scale` 上：命令本身很快返回（它只负责写期望值），但 Pod 的实际消失要等上面这个流程走完。

### 2.4 `--timeout` 的作用

`--timeout` 指定等待操作完成的最长时间。设为 `360s` 是为了应对「副本很多、优雅退出很慢」的情况：Pod 要等 preStop 与宽限期，可能还要等负载均衡摘流。如果不给超时或超时太短，命令会提前报超时，**但缩容动作本身通常已经在进行**，只是还没全部结束，容易让人误以为失败而重复操作。

> `--timeout` 在不同 kubectl 版本中的语义细节（是否伴随 `--wait`）可能存在差异，**以具体版本为准**；必要时可配合 `kubectl rollout status` 单独观察进度。

## 3. 详细用法

### 3.1 原文命令逐项解析

```bash
kubectl scale --replicas=0 -n pro "$RESOURCE_NAME" --timeout=360s
```

| 部分 | 含义 |
| --- | --- |
| `kubectl scale` | 调整资源的副本数（也可用于 ReplicaSet、StatefulSet 等） |
| `--replicas=0` | 目标副本数设为 0，即「清空」 |
| `-n pro` | 作用命名空间为 `pro` |
| `"$RESOURCE_NAME"` | 资源名，用变量引用；加双引号是为了防止变量为空或含空格时命令被拆开 |
| `--timeout=360s` | 最多等待 360 秒 |

注意 `kubectl scale` 的位置参数写法是 `kubectl scale <资源类型>/<名字>` 或 `kubectl scale <资源类型> <名字>`；原文命令直接跟了一个名字，是因为该版本支持按名字自动匹配常见工作负载类型。**更稳妥的写法是显式写出资源类型**（见下文），避免名字恰好与某种资源类型冲突时产生歧义。

### 3.2 显式指定资源类型（推荐）

```bash
# 清空 Deployment
kubectl scale deployment/myapp --replicas=0 -n pro

# 清空 ReplicaSet
kubectl scale rs/myapp-7d9f8c6b5 --replicas=0 -n pro

# 清空 StatefulSet（会按序号从大到小逐个删除）
kubectl scale statefulset/myapp --replicas=0 -n pro
```

### 3.3 用变量批量清空

原文用 `"$RESOURCE_NAME"` 说明这段命令很可能写在脚本里循环使用：

```bash
#!/usr/bin/env bash
set -euo pipefail

NS=pro
# 要清空的服务清单
for RESOURCE_NAME in myapp order pay user; do
  echo "==> scaling ${RESOURCE_NAME} to 0 in namespace ${NS}"
  kubectl scale --replicas=0 -n "${NS}" "${RESOURCE_NAME}" --timeout=360s
done

# 确认结果：期望看到所有 Deployment 的 READY 为 0/0
kubectl get deploy -n "${NS}"
```

说明：`kubectl scale` 的位置参数本身支持一次传多个资源，所以也可以写成 `kubectl scale --replicas=0 -n pro "$@"`。

### 3.4 清空与恢复

```bash
# 清空
kubectl scale deployment/myapp --replicas=0 -n pro

# 确认没有 Pod
kubectl get pods -n pro -l app=myapp
# 输出示例：No resources found in pro namespace.

# 恢复（把副本数改回原来的值）
kubectl scale deployment/myapp --replicas=3 -n pro

# 观察恢复过程
kubectl rollout status deployment/myapp -n pro
```

如果忘了原来是多少副本，可以先查历史记录或看 ReplicaSet 的副本数：

```bash
# 查看 Deployment 详情，spec.replicas 是期望值
kubectl get deployment myapp -n pro -o jsonpath='{.spec.replicas}{"\n"}'

# 查看历史 ReplicaSet 及其副本数，可推断之前的规模
kubectl get rs -n pro -l app=myapp
```

### 3.5 其他等价的「清空」方式

```bash
# 方式一：kubectl patch 直接改字段
kubectl patch deployment myapp -n pro -p '{"spec":{"replicas":0}}'

# 方式二：kubectl edit 手工把 replicas 改成 0
kubectl edit deployment myapp -n pro

# 方式三：kubectl apply 一份 replicas: 0 的清单（GitOps 场景更常用）
kubectl apply -f myapp-scaled-to-zero.yaml
```

`scale` 的优势是**只改一个字段**，不会因为清单文件版本落后而把其他字段一起改回去，所以脚本里更安全。

### 3.6 暂停而非清空：`kubectl rollout pause`

如果只是想在变更窗口期「冻住」某个 Deployment（不再触发新的滚动更新），用 pause 更合适，它不会删 Pod：

```bash
kubectl rollout pause deployment/myapp -n pro
# ... 做别的事 ...
kubectl rollout resume deployment/myapp -n pro
```

### 3.7 缩到 0 的替代：HPA 冲突注意

如果某个 Deployment 绑定了 **HorizontalPodAutoscaler（HPA）**，手动 scale 会被 HPA 立刻改回去（因为 HPA 也在写 `spec.replicas`）。这时正确顺序是：

```bash
# 先删除或停用 HPA
kubectl get hpa -n pro
kubectl delete hpa myapp -n pro

# 再清空
kubectl scale deployment/myapp --replicas=0 -n pro
```

## 4. 典型示例（含输出说明）

```bash
$ kubectl get deploy -n pro
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
myapp    3/3     3            3           12d
order    2/2     2            2           12d

$ RESOURCE_NAME=myapp
$ kubectl scale --replicas=0 -n pro "$RESOURCE_NAME" --timeout=360s
deployment.apps/myapp scaled

$ kubectl get deploy -n pro
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
myapp    0/0     0            0           12d
order    2/2     2            2           12d

$ kubectl get pods -n pro -l app=myapp
No resources found in pro namespace.

$ kubectl describe deploy myapp -n pro | tail -8
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  10s   deployment-controller  Scaled down replica set myapp-7d9f8c6b5 to 0
```

输出要点：

- `deployment.apps/myapp scaled` 表示期望值已写入成功，**不代表 Pod 已经全部消失**；
- `READY 0/0` 说明期望与实际副本数都是 0，清空完成；
- 事件里的 `Scaled down replica set ... to 0` 是控制器的实际动作记录，可用来确认是哪一步在生效。

如果 Pod 的优雅退出很慢，等待期间会看到 `Terminating` 状态：

```bash
$ kubectl get pods -n pro -l app=myapp
NAME                     READY   STATUS        RESTARTS   AGE
myapp-7d9f8c6b5-abcde    1/1     Terminating   0          12d
myapp-7d9f8c6b5-fghij    1/1     Terminating   0          12d
```

## 5. 常见问题与注意事项

**（1）清空后 Pod 又被拉起来**
最常见原因：存在 HPA 在改副本数，或有另一个控制器（如 Deployment 之上还有自定义 Operator）在维持副本数。先 `kubectl get hpa -n pro`、`kubectl get deploy -n pro -o yaml | grep -A3 ownerReferences` 排查。

**（2）`$RESOURCE_NAME` 为空导致命令出错**
变量未赋值时，命令变成 `kubectl scale --replicas=0 -n pro ""`，会报 `error: resource(s) were provided, but no name, label selector, or --all flag was specified`。脚本里建议加 `set -u` 并在循环前校验清单非空。

**（3）资源类型歧义**
不写类型时 kubectl 会按常见类型尝试匹配，如果集群里恰好存在同名但不同类型的对象，容易匹配到错误对象。生产脚本建议写全 `deployment/name`。

**（4）优雅退出超时导致「缩容慢」**
`terminationGracePeriodSeconds` 设得很大（比如 300s）会让清空耗时很久。排查时可 `kubectl describe pod` 看事件，或检查容器是否有 SIGTERM 处理逻辑（有些镜像用 `sh -c` 启动，信号不会转发给主进程，导致只能等超时被 SIGKILL）。把 PID 1 换成能响应信号的进程（如 `exec` 形式启动）是常见修法。

**（5）`--timeout` 超时 ≠ 失败**
超时只说明「没在规定时间内观察完成」，控制器仍在后台继续删 Pod。不要因为超时就重复执行或改用强制删除。

**（6）StatefulSet 的特殊性**
StatefulSet 缩容会按序号从大到小逐个删除，且 Pod 名固定；缩到 0 后对应的 PVC **不会**被删除（这是 StatefulSet 的设计），存储成本仍在，需要单独清理。

**（7）流量没有真正摘干净**
缩容瞬间，Endpoints 摘除与 Pod 终止是并行的，可能出现少量 502/503。对延迟敏感的服务，建议在缩容前先从网关/负载均衡层摘流，或配置 `preStop: sleep 5` 之类的缓冲。

**（8）DaemonSet 不能 scale**
DaemonSet 的副本数由节点决定，`kubectl scale` 对它无效（或者说没有意义）。要停掉 DaemonSet 只能删除它，或给节点打污点让它不调度。

**（9）权限与 Namespace**
`-n pro` 写错或当前用户无 `patch`/`update` 权限时，会得到 `NotFound` 或 `Forbidden`。删除/变更前用 `kubectl auth can-i patch deployment --namespace=pro` 自查。

**（10）版本差异**
`kubectl scale` 的参数集合（是否支持 `--timeout`、`--resource-version` 等）与输出格式随版本有差异，**以具体版本为准**。

## 6. 进阶：与相关操作的对比与工程化实践

### 6.1 scale 到 0、rollout restart、drain 三者的区别

这三个操作经常被混用，但语义完全不同：

| 操作 | 命令 | 效果 | 适用场景 |
| --- | --- | --- | --- |
| 缩容到 0 | `kubectl scale deploy/x --replicas=0` | 删除全部 Pod，服务完全停止 | 停服、下线、让出资源 |
| 重启 | `kubectl rollout restart deploy/x` | 按滚动策略逐个替换 Pod，服务不中断 | 疑似泄漏、需要加载新配置 |
| 驱逐节点 | `kubectl drain <node>` | 把该节点上的 Pod 迁走 | 节点维护、升级 |

「冷重启」需求（服务整体重启一遍）应该用 `kubectl rollout restart`，而不是 scale 到 0 再 scale 回去——后者会造成**完全的流量中断**，而滚动重启在多副本下可以做到基本无感。

```bash
# 滚动重启（推荐用于「疑似泄漏需要重启」）
kubectl rollout restart deployment/myapp -n pro

# 观察重启进度
kubectl rollout status deployment/myapp -n pro
```

只有当「必须完全停止服务」时才用 scale 到 0，例如变更窗口期要防止写脏数据、或者要彻底释放节点资源。

### 6.2 与 PodDisruptionBudget 的关系

**PDB 限制的是「自愿中断」的数量**。手动 `kubectl delete pod`、节点维护导致的驱逐都算自愿中断；而 scale 到 0 属于修改期望副本数，PDB **不会阻止**它——PDB 保护的是「同时被中断的 Pod 不超过某个数量」，不是「Pod 不能被缩容到 0」。

这一点常被误解：以为配了 PDB 就不会把服务缩没。实际上如果 scale 到 0，Deployment 的期望副本数变成 0，PDB 就不再有可保护的对象。

### 6.3 缩容期间的状态与验证清单

清空操作完成后，建议按下面的清单逐项确认，避免「以为清空了其实还在跑」：

```bash
# 1. 期望副本数与就绪副本数都是 0
kubectl get deploy myapp -n pro

# 2. 该 Deployment 的 Pod 全部消失
kubectl get pods -n pro -l app=myapp

# 3. ReplicaSet 的副本数也是 0（Deployment 只是转发）
kubectl get rs -n pro -l app=myapp

# 4. Service 的 Endpoint 为空（流量不会再打进来）
kubectl get endpoints myapp -n pro

# 5. 确认没有残留容器（登录节点检查，防御性核对）
sudo crictl ps | grep myapp
```

第 2 步如果长期有 Pod 处于 `Terminating`，说明优雅退出卡住；第 4 步如果 Endpoint 仍非空，说明有其他 Pod 匹配了同一个 selector（比如同 label 的另一个 Deployment），需要先理清标签归属。

### 6.4 批量清空时的保护措施

在脚本里批量把服务缩到 0，是高风险操作（可能瞬间造成大面积停服）。建议加上三重保护：

```bash
#!/usr/bin/env bash
set -euo pipefail

NS=pro
LIST=${1:?用法: $0 <资源清单文件>}

# 保护一：白名单文件，脚本只认文件里的名字，绝不接受任意输入
mapfile -t TARGETS < "${LIST}"
[ "${#TARGETS[@]}" -gt 0 ] || { echo "清单为空，退出"; exit 1; }

# 保护二：先打印将要执行的动作，人工确认（生产环境强烈建议）
echo "将在命名空间 ${NS} 中把以下资源缩容到 0："
printf '  %s\n' "${TARGETS[@]}"
read -r -p "确认执行？(yes/no) " ANSWER
[ "${ANSWER}" = "yes" ] || { echo "已取消"; exit 0; }

# 保护三：逐个执行并检查返回码，失败立即停止
for RESOURCE_NAME in "${TARGETS[@]}"; do
  echo "==> scale ${RESOURCE_NAME}"
  kubectl scale --replicas=0 -n "${NS}" "${RESOURCE_NAME}" --timeout=360s
done

echo "全部完成，请核对："
kubectl get deploy -n "${NS}"
```

另外，批量缩容前最好先确认这些服务是否真的无人使用（看监控的 QPS、看是否有上下游调用），避免「清完才发现是核心服务」。

### 6.5 恢复时的注意事项

把副本数改回去并不等于「服务立刻恢复」，恢复过程还要注意：

- **镜像与配置已是最新**：scale 到 0 期间如果模板被改过（`kubectl set image`、改了 ConfigMap 触发新模板），拉起的是新版本，需要确认这是想要的；
- **依赖是否就绪**：数据库、缓存、注册中心等依赖如果在停服期间也停了，恢复顺序要按依赖关系来；
- **预热问题**：流量瞬间打满、冷缓存导致延迟抖动，对 JVM 类应用尤其明显，必要时先拉起少量副本预热，再逐步扩到目标副本数；
- **HPA 接管**：恢复后如果重新创建了 HPA，副本数将由 HPA 根据指标动态决定，手动设置的值可能被覆盖。

```bash
# 分步恢复：先 1 个副本预热，观察指标正常后再扩到目标值
kubectl scale deployment/myapp --replicas=1 -n pro
kubectl get pods -n pro -l app=myapp -w
kubectl scale deployment/myapp --replicas=3 -n pro
```

### 6.6 记录与可追溯

「谁在什么时候把服务缩到 0」是变更管理的重要信息。除了依赖审计日志，也建议：

- 生产环境的缩容操作通过流水线或变更平台执行，不允许人工直连；
- 关键服务缩容前在工单/群里同步，注明恢复时间与负责人；
- 缩容与恢复命令成对记录，避免出现「缩了忘了恢复」的事故。

## 7. 小结

- 「通过 Deployment 清空 Pod」= 把 `spec.replicas` 调整为 0，标准命令是 `kubectl scale --replicas=0 -n <ns> <资源>`。
- 它是声明式、可逆、优雅的操作，不产生孤儿 Pod，也不丢失配置与历史版本；比删除 Deployment 更适合「临时停服/冷重启/让出资源」的场景。
- 原文命令里的 `-n pro` 指定命名空间、`"$RESOURCE_NAME"` 支持脚本批量、`--timeout=360s` 给足优雅退出时间；建议显式写出资源类型以避免歧义。
- 遇到「清不干净」先查 HPA 与其他控制器；遇到「清得太慢」查优雅退出与信号处理；遇到「流量报错」给摘流留缓冲。

## 相关笔记

- [java api 版本兼容](java%20api%20%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s%E4%BD%BF%E7%94%A8%E6%9C%AC%E5%9C%B0%E9%95%9C%E5%83%8F-%E4%B8%8D%E6%8B%89%E5%8F%96%E8%BF%9C%E7%A8%8B%E9%95%9C%E5%83%8F.md)
- [k8s创建pod yaml文件详解](k8s%E5%88%9B%E5%BB%BApod%20yaml%E6%96%87%E4%BB%B6%E8%AF%A6%E8%A7%A3.md)
- [k8s安装命令](k8s%E5%AE%89%E8%A3%85%E5%91%BD%E4%BB%A4.md)
- [k8s核心组件](k8s%E6%A0%B8%E5%BF%83%E7%BB%84%E4%BB%B6.md)
