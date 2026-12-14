---
title: kubectl 执行pod内命令
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# kubectl 执行pod内命令

## 一、背景与是什么

在日常运维、联调和故障排查中，我们经常需要进入正在运行的容器里查看进程、读取文件、连数据库、跑一次性的脚本。Kubernetes 本身不提供"登录机器"式的入口，容器又是无状态的、随时可能被重建，因此最标准的做法就是通过 `kubectl exec`（exec 是 execute 的缩写）让 API Server 转发请求，在目标 Pod 的容器内**启动一个新进程**。

`kubectl exec` 的工作原理可以概括为一条链路：

```text
kubectl → kube-apiserver → kubelet（目标节点）→ 容器运行时（containerd / Docker）→ 容器内 exec 进程
```

kubectl 把命令通过 kube-apiserver 转发给目标节点上的 kubelet，kubelet 再调用容器运行时的 exec 接口，在**已经存在、正在运行的容器**里拉起一个进程，并把标准输入（stdin）、标准输出（stdout）、标准错误（stderr）流回传给 kubectl，最终显示在你的终端上。

这条链路决定了它有一个硬性前提：**容器必须处于运行状态（Running）**。如果容器已经退出（Completed / Error / CrashLoopBackOff），`exec` 会直接失败，这时只能靠 `kubectl logs`、`kubectl describe`、事件（Events）以及 `--previous` 参数去还原现场。

本文原始笔记里记录的最小可用写法是：

```bash
kubectl exec podName -- psql -U postgres -f /pgdata/init.sql
```

这一行虽然只有一句，但包含三个必须理解的关键点：

- `podName`：目标 Pod 的名字。如果 Pod 由 Deployment / StatefulSet 管理，名字通常带随机后缀，需要先用 `kubectl get pod` 查看，或用 `-l` 按标签筛选后取出。
- `--`：**必须有的分隔符**。它告诉 kubectl：`--` 之后的内容全部属于"要在容器内执行的命令及其参数"，而不是 kubectl 自己的选项。少了它，`psql -U` 里的 `-U` 会被 kubectl 当成自己的未知选项而报错（类似 `unknown flag: -U`）。
- `psql -U postgres -f /pgdata/init.sql`：真正在容器里执行的命令。这里是连接 PostgreSQL 并执行容器内 `/pgdata/init.sql` 初始化脚本，其中 `-U` 指定用户名，`-f` 指定要执行的 SQL 文件路径。注意这个路径是**容器内**的路径，不是你本机的路径。

## 二、核心概念与原理

### 2.1 语法结构

```bash
kubectl exec [选项] POD -- COMMAND [ARG...]
```

常用选项说明：

| 选项 | 含义 |
| --- | --- |
| `-c, --container <name>` | 指定要进入的容器。一个 Pod 有多个容器时必须显式指定；只有一个容器时可省略 |
| `-i, --stdin` | 把标准输入传给容器内的进程（交互式命令必备） |
| `-t, --tty` | 分配一个伪终端（TTY），让 bash、sh 这类交互式 shell 正常显示提示符、支持方向键与颜色 |
| `-n, --namespace <ns>` | 指定命名空间，默认取当前 kubeconfig 上下文里的命名空间 |
| `--context <name>` | 指定要操作的集群上下文 |
| `--` | 命令分隔符，其后全部是容器内命令 |
| `-it` | `-i` 与 `-t` 的合并写法，实际使用中最常见 |

### 2.2 `-i` 与 `-t` 为什么要一起用

这两个选项经常被混为一谈，但作用完全不同：

- 只加 `-i`（例如 `kubectl exec -i pod -- cat > /tmp/x`）：进程能读到 stdin，但输出没有终端能力，某些程序会退化成非交互模式，`psql` 这类客户端可能直接报错。
- 只加 `-t`：分配了终端但没有 stdin，输入送不进去，shell 通常会立刻退出或卡住不动。
- `-it` 一起：等价于在容器里开一个可交互的终端，是"进容器看看"的标准写法。

需要特别注意的是，在**没有 TTY 的环境**（例如 CI/CD 的 job、非交互式脚本管道）里使用 `-t`，kubectl 会报类似 `Unable to use a TTY - container "xxx" does not allocated a TTY` 的错误。此时应去掉 `-t`，只用 `-i`；或者干脆不进入交互模式，直接非交互执行命令。

### 2.3 多容器 Pod 的容器选择

一个 Pod 可以放多个容器（例如业务容器 + sidecar 日志采集容器 + 服务网格注入的代理容器），它们共享同一个网络命名空间（同一个 IP、同一组端口）以及挂载的 Volume。

`kubectl exec` 的目标是**某一个容器**，而不是整个 Pod。默认行为是：当 Pod 只有一个容器时自动选中它；当有多个容器时，kubectl 会报错要求你用 `-c` 明确指定。

```bash
# 查看 Pod 里有哪些容器
kubectl get pod podName -o jsonpath='{.spec.containers[*].name}'

# 进入指定容器
kubectl exec -it podName -c container-name -- bash
```

### 2.4 退出码与信号语义

容器内进程的退出码会原样传回给 kubectl，并最终成为 `kubectl exec` 命令本身的退出码，因此可以在 shell 脚本里用 `$?` 做判断：

```bash
kubectl exec podName -- test -f /app/config.yaml
if [ $? -eq 0 ]; then
  echo "配置文件存在"
else
  echo "配置文件缺失"
fi
```

常见退出码：0 表示成功；1 表示命令自身报错；126 表示命令存在但没有执行权限；127 表示命令不存在；137 通常表示被 SIGKILL（128+9）杀掉，常见于 OOM 或被手动 kill。

### 2.5 权限与安全模型

`exec` 走的是 API Server 的完整鉴权链路：你的 kubeconfig 身份必须对该 Pod 的 `pods/exec` 子资源具备 `create` 权限，典型做法是用 RBAC 授予：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-exec
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods/exec"]
    verbs: ["create", "get"]
```

另外，集群可能启用了 Pod Security Admission、准入控制器（Admission Webhook）与审计日志。`exec` 属于敏感操作，通常会被审计策略记录（谁、在什么时间、对哪个 Pod、执行了什么命令）。在生产环境中，一般建议：

- 只给必要的运维/开发人员授予 `pods/exec` 权限，且尽量限定命名空间；
- 通过审计日志追溯所有 exec 操作；
- 对关键业务 Pod 考虑用准入策略禁止 exec。

## 三、详细用法与典型示例

### 3.1 非交互执行单条命令（最常见）

```bash
# 查看容器内进程（不同镜像可用的命令不同，精简镜像可能没有 ps）
kubectl exec podName -- ps aux

# 查看容器内环境变量
kubectl exec podName -- env

# 查看文件内容
kubectl exec podName -- cat /etc/resolv.conf

# 容器内没有 bash 时用 sh，并配合 -c 执行复合命令
kubectl exec podName -- sh -c 'echo hello; date'
```

输出说明：命令的 stdout / stderr 会直接打印到当前终端，stderr 不会被吞掉；退出码与容器内进程一致。注意 `ps aux` 依赖镜像里是否安装了 procps，极简镜像（distroless、busybox）里可能只有 `ps` 的简化版本，甚至没有。

### 3.2 执行 SQL 初始化脚本（原始笔记示例）

```bash
kubectl exec podName -- psql -U postgres -f /pgdata/init.sql
```

说明：`/pgdata/init.sql` 必须是**容器内**已存在的路径。如果脚本在你本机，需要先拷进去：

```bash
# 把本地文件复制到 Pod 的指定路径
kubectl cp ./init.sql podName:/pgdata/init.sql

# 再执行
kubectl exec podName -- psql -U postgres -f /pgdata/init.sql
```

`kubectl cp` 本质上是把文件打包后通过 exec 的流通道写入容器，因此它同样要求容器处于 Running 状态，并且容器里要有 `tar` 命令（部分精简镜像没有 `tar`，会导致 cp 失败）。

如果不想落地文件，可以直接用管道把内容从 stdin 送进容器：

```bash
# 把本地 SQL 通过 stdin 送进容器执行（注意 -i）
kubectl exec -i podName -- psql -U postgres < ./init.sql
```

这种写法在执行一次性初始化脚本时非常方便，不会在容器里留下临时文件。

### 3.3 进入交互式终端

```bash
kubectl exec -it pod-name -- bash
# 镜像没有 bash 时
kubectl exec -it pod-name -- sh
```

进入后会看到容器内的工作目录与 shell 提示符，退出用 `exit` 或 `Ctrl+D`。需要强调：**退出 exec 只会结束这个新拉起的 shell 进程，不会影响容器的主进程（PID 1）**，容器不会因此重启。

如果容器里连 `sh` 都没有（例如 distroless 镜像），可以：

- 用 `kubectl debug` 给 Pod 挂一个临时容器（ephemeral container），在里面用 busybox 等工具排查；
- 或者用 `kubectl debug` 以目标容器为镜像创建一份副本节点级调试环境。

临时容器的用法大致如下（具体参数以具体版本为准）：

```bash
kubectl debug -it podName --image=busybox --target=container-name
```

### 3.4 在指定容器里执行

```bash
# -c 指定容器名
kubectl exec -it pod-name -c container-name -- bash
```

排查 sidecar 问题时非常常用，例如业务容器正常但日志采集容器没输出，就可以分别 exec 进两个容器看进程与配置。

### 3.5 通过标签选择 Pod

Pod 名字带随机后缀，不方便记忆，可以先用标签查：

```bash
# 找到标签 app=test-k8s 的 Pod
kubectl get pod -l app=test-k8s

# 对查到的第一个 Pod 执行命令
kubectl exec -it $(kubectl get pod -l app=test-k8s -o jsonpath='{.items[0].metadata.name}') -- bash
```

注意：`kubectl exec` 的第一个位置参数必须是 Pod 名，不能直接写 `deployment/xxx`。但 Deployment 生成的 Pod 名字前缀是确定的（Deployment 名 + ReplicaSet 哈希 + 随机后缀），也可以用 `kubectl get pod` 取出后使用。

### 3.6 指定命名空间与上下文

```bash
# 指定命名空间
kubectl exec -n kube-system podName -- date

# 指定集群上下文
kubectl exec --context prod-cluster -n default podName -- date
```

如果不确定当前在哪个命名空间，用 `kubectl config get-contexts` 查看，或者用 `kubectl config set-context --current --namespace=xxx` 修改默认命名空间。

### 3.7 批量对多个 Pod 执行

在脚本里遍历 Pod 名字是最朴素可靠的做法：

```bash
# 对所有带标签的 Pod 依次执行命令
for p in $(kubectl get pod -l app=test-k8s -o jsonpath='{.items[*].metadata.name}'); do
  echo "== $p =="
  kubectl exec "$p" -- sh -c 'hostname; uptime'
done
```

在多副本场景下，这种遍历可以帮你确认"是不是只有某一个副本有问题"，是排查偶发故障的常用手段。

### 3.8 配合端口转发做本地调试

```bash
# 把 Pod 的 8080 映射到本机 8090
kubectl port-forward pod-name 8090:8080
```

`exec` 与 `port-forward` 是两件不同的事：`exec` 是进容器执行进程，`port-forward` 是把容器端口映射到本机，二者常配合使用——先用 port-forward 把服务端口拿到本地，再用 exec 进容器看内部状态。

### 3.9 使用 exec 的最佳实践

- **能只读就不要写**：优先执行只读命令（`cat`、`ls`、`ps`、`env`），避免在容器内改文件、改配置。
- **命令要幂等**：网络抖动可能导致 exec 连接中断、命令执行到一半，重试时可能造成重复执行，写脚本时要考虑这一点。
- **优先用非交互模式**：把要执行的命令写清楚、一次性跑完，比手动进 shell 更容易复现与审计。
- **配合日志与事件**：`exec` 只能看到容器内部，应用为什么起不来往往写在 `kubectl logs` 与事件里，先看日志再进容器。
- **注意时区与字符集**：容器内的 `date` 可能与本机时区不同，排查时间相关问题时先确认时区。

## 四、常见问题与注意事项

1. **报错 `error: unable to upgrade connection: container not found`**：Pod 有多个容器但没指定 `-c`，或者容器名写错了。先 `kubectl get pod podName -o jsonpath='{.spec.containers[*].name}'` 确认名字。
2. **报错 `OCI runtime exec failed: exec: "bash": executable file not found in $PATH`**：镜像里没有 bash（常见于 distroless、alpine 精简镜像），换 `sh`；连 `sh` 都没有就考虑 `kubectl debug` 临时容器。
3. **报错 `command terminated with exit code 127` / `126`**：127 表示命令不存在，126 表示没有执行权限。先 `kubectl exec podName -- ls /bin` 看看容器里到底有什么。
4. **Pod 不在 Running 状态**：`exec` 无法执行。这时应看 `kubectl logs podName`（加 `--previous` 查看上一个已崩溃容器的日志）和 `kubectl describe pod podName` 中的 Events。
5. **`--` 不要省略**：这是最常见的坑。少了它，容器内命令的选项会被 kubectl 误解析。
6. **不要依赖 `exec` 修改容器状态**：容器重建后一切改动都会丢失。要落盘请写 Volume，要改配置请改镜像或 ConfigMap。
7. **交互式命令需要 `-it`**：像 `psql` 这类需要输入密码的客户端，不加 `-t` 会表现异常甚至直接失败。
8. **CI 环境慎用 `-t`**：无 TTY 的环境会报错，改用 `-i` 或纯非交互执行。
9. **权限不足（Forbidden）**：多半是 RBAC 没给 `pods/exec` 的 `create` 权限。
10. **`kubectl cp` 失败**：容器里没有 `tar`，或目标目录不存在。可以改用 `kubectl exec -i pod -- sh -c 'cat > /path/file'` 这种流式写入的方式绕过。
11. **性能与安全**：不要在生产环境用 `exec` 跑大批量、长时间的计算任务（应使用 Job）；敏感操作应走变更与审计流程。
12. **超时与断连**：exec 的连接依赖 apiserver 与 kubelet 的长连接，网络抖动时会断开，命令可能已被执行一半。对有副作用的命令要考虑幂等性。

## 五、与其他 kubectl 调试命令的对比

排查容器问题时，`exec` 并不是唯一手段，理解各命令的边界能少走弯路：

| 命令 | 作用 | 适用场景 |
| --- | --- | --- |
| `kubectl exec` | 在运行中的容器里启动新进程 | 看进程、读文件、跑脚本、进 shell |
| `kubectl logs` | 读取容器主进程的标准输出/错误 | 应用崩溃、启动失败、打印异常栈 |
| `kubectl describe` | 查看对象详情与事件 | 镜像拉取失败、调度失败、探针失败 |
| `kubectl attach` | 连接到容器主进程（PID 1）的输入输出 | 观察主进程实时输出（较少用，误操作可能影响主进程） |
| `kubectl cp` | 在本机与容器之间复制文件 | 拷配置、取日志、传初始化脚本 |
| `kubectl debug` | 创建临时容器或调试副本 | 镜像里没有任何 shell/工具时 |
| `kubectl port-forward` | 端口映射到本机 | 本地浏览器/客户端访问集群内服务 |

关键区别在于：`exec` 拉起的是**新进程**，不影响 PID 1，所以退出 exec 不会导致容器重启；而 `attach` 连接到的是主进程本身，一旦在其中发送退出信号，可能直接把主进程杀掉，使容器重启。因此在生产环境里，优先使用 `exec` 而不是 `attach`。

## 六、镜像类型与可用 shell

能否顺利 exec，很大程度上取决于镜像里装了什么：

- **完整发行版镜像**（ubuntu、debian、centos）：通常有 `bash`、`sh`、常用命令行工具，调试最舒服。
- **alpine / busybox**：只有 `sh` 和少量 busybox 工具，`ps`、`netstat` 等可能是简化版。
- **distroless / scratch**：为了安全与体积，几乎没有任何 shell 和工具，`exec` 只能执行二进制文件本身（例如 `kubectl exec pod -- /app/server --version`），复杂排查只能靠 `kubectl debug` 临时容器。

因此在设计镜像时，可以考虑保留一个最小化的调试入口（例如提供 `/bin/sh` 或专门的诊断二进制），或者在规范中明确"生产镜像不提供 shell，排查统一走临时容器"。

## 七、小结

`kubectl exec` 是在**已运行容器**中拉起新进程的标准手段，核心要点回顾：

- 语法为 `kubectl exec [选项] POD -- COMMAND [ARG...]`，`--` 不可省略；
- 交互式进入用 `-it`，多容器 Pod 用 `-c` 指定容器，命名空间用 `-n`；
- 原始笔记中的 `kubectl exec podName -- psql -U postgres -f /pgdata/init.sql` 是典型的非交互执行脚本用法，前提是 SQL 文件已在容器内；
- 它不能用于已退出的容器，排查崩溃请改用 `logs` / `describe` / `--previous`；
- 生产使用要注意 RBAC 权限、审计与容器重建带来的状态丢失问题。

kubectl 的具体参数与行为可能随版本变化，**以具体版本的 `kubectl exec --help` 为准**。

## 相关笔记

- [java api 版本兼容](java%20api%20%E7%89%88%E6%9C%AC%E5%85%BC%E5%AE%B9.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s%E4%BD%BF%E7%94%A8%E6%9C%AC%E5%9C%B0%E9%95%9C%E5%83%8F-%E4%B8%8D%E6%8B%89%E5%8F%96%E8%BF%9C%E7%A8%8B%E9%95%9C%E5%83%8F.md)
- [k8s创建pod yaml文件详解](k8s%E5%88%9B%E5%BB%BApod%20yaml%E6%96%87%E4%BB%B6%E8%AF%A6%E8%A7%A3.md)
- [k8s安装命令](k8s%E5%AE%89%E8%A3%85%E5%91%BD%E4%BB%A4.md)
- [k8s核心组件](k8s%E6%A0%B8%E5%BF%83%E7%BB%84%E4%BB%B6.md)
