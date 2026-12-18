---
title: kubectl 执行pod内命令
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# kubectl 执行pod内命令

> **一句话**：`kubectl exec` 是在**正在运行的容器**里拉起一个新进程的标准手段，语法 `kubectl exec [选项] POD -- COMMAND`，`--` 不可省略；容器已退出时它无能为力，要改用 `logs` / `describe`。

## 一、背景与是什么

在日常运维、联调和故障排查中，我们经常需要进入正在运行的容器里查看进程、读取文件、连数据库、跑一次性的脚本。Kubernetes 本身不提供"登录机器"式的入口，容器又是无状态的、随时可能被重建，因此最标准的做法就是通过 `kubectl exec`（exec 是 execute 的缩写）让 API Server 转发请求，在目标 Pod 的容器内**启动一个新进程**。

`kubectl exec` 的工作原理可以概括为一条链路：

```text
kubectl → kube-apiserver → kubelet（目标节点）→ 容器运行时（containerd / Docker）→ 容器内 exec 进程
```

kubectl 把命令通过 kube-apiserver 转发给目标节点上的 kubelet，kubelet 再调用容器运行时的 exec 接口，在**已经存在、正在运行的容器**里拉起一个进程，并把标准输入（stdin）、标准输出（stdout）、标准错误（stderr）流回传给 kubectl，最终显示在你的终端上。

这条链路决定了它有一个硬性前提：**容器必须处于运行状态（Running）**。如果容器已经退出（Completed / Error / CrashLoopBackOff），`exec` 会直接失败，这时只能靠 `kubectl logs`、`kubectl describe`、事件（Events）以及 `--previous` 参数去还原现场。

```mermaid
sequenceDiagram
    participant U as 你的终端
    participant K as kubectl
    participant A as kube-apiserver
    participant KL as kubelet(目标节点)
    participant RT as 容器运行时
    participant C as 容器内新进程
    U->>K: kubectl exec -it pod -- bash
    K->>A: HTTPS 请求（携带证书/Token）
    A->>A: 认证 → 授权（pods/exec 的 create 权限）
    A->>A: 准入控制 + 审计记录（谁/何时/哪个 Pod/什么命令）
    A->>KL: 升级为 SPDY/WebSocket 长连接，转发到目标节点
    KL->>RT: CRI ExecStream 请求（指定 container）
    RT->>C: 在已有容器的 namespace 里拉起新进程
    C-->>RT: stdin / stdout / stderr 三条流
    RT-->>KL: 回传
    KL-->>A: 回传
    A-->>K: 回传
    K-->>U: 显示在终端
    Note over C: 新进程 ≠ PID 1，退出它不影响容器
```

图解说明：

- 这条链路是**端到端的长连接**：stdin/stdout/stderr 全程透传，所以网络抖动会直接导致连接断开、命令可能只执行了一半。
- apiserver 在中间做的是**鉴权 + 转发**，它不执行命令；真正的执行者是目标节点的 kubelet 与容器运行时。
- 因为走完整鉴权链路，`exec` 是**敏感操作**，通常会被审计日志记录（谁、在什么时间、对哪个 Pod、执行了什么），生产环境应严格控制 `pods/exec` 权限。
- 最后一行最关键：exec 拉起的是**新进程**，不是 PID 1，所以 `exit` 退出 shell 不会导致容器重启。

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

```text
-i / -t / -it 三种写法的效果

  无选项      kubectl exec pod -- ls
              ✓ 能执行命令，输出回传
              ✗ 没有 stdin（交互式程序读不到输入）
              ✗ 没有终端（无提示符、无颜色、无方向键）
              → 适合：跑一次性命令（cat / ls / env / psql -f file）

  只加 -i     kubectl exec -i pod -- psql < init.sql
              ✓ stdin 可用，能用管道喂数据
              ✗ 没有终端 → psql 这类客户端可能报错或退化为非交互
              → 适合：管道输入、CI 环境

  只加 -t     kubectl exec -t pod -- bash
              ✓ 分配了伪终端
              ✗ 没有 stdin → 输入送不进去，shell 立刻退出或卡住
              → 基本没有正确用法

  -it 一起    kubectl exec -it pod -- bash
              ✓ 完整交互式终端（提示符、方向键、颜色）
              ✗ 在无 TTY 的环境（CI/管道）会报
                "Unable to use a TTY"  →  去掉 -t
              → 适合：人工进容器排查

  ┌─ 选择依据 ─────────────────────────────────────────┐
  │ 你是人，在终端里敲？        →  -it                 │
  │ 你在脚本/CI 里跑一次性命令？ →  什么都不加，或只 -i  │
  │ 需要把本地文件喂进去？      →  -i 配合 < 重定向     │
  └────────────────────────────────────────────────────┘
```

图解说明：

- `-i` 管**输入通道**，`-t` 管**终端能力**，两者解决的是完全不同的问题，混用或只用其一会得到「看起来能跑但行为异常」的结果。
- 判据只有一条：**你当前的环境有没有 TTY**。人工在终端里敲就有，CI job、管道、nohup 后台运行就没有。
- 「psql 不加 `-t` 会报错」的根因是很多客户端库检测到非终端就切换到非交互模式（拒绝执行脚本、不提示输入密码）。
- 在脚本里写 `-it` 是最常见的坑：`sh -c` 的输出被重定向时 kubectl 会直接报错，改成 `-i` 或去掉即可。

### 2.3 多容器 Pod 的容器选择

一个 Pod 可以放多个容器（例如业务容器 + sidecar 日志采集容器 + 服务网格注入的代理容器），它们共享同一个网络命名空间（同一个 IP、同一组端口）以及挂载的 Volume。

`kubectl exec` 的目标是**某一个容器**，而不是整个 Pod。默认行为是：当 Pod 只有一个容器时自动选中它；当有多个容器时，kubectl 会报错要求你用 `-c` 明确指定。

```bash
# 查看 Pod 里有哪些容器
kubectl get pod podName -o jsonpath='{.spec.containers[*].name}'

# 进入指定容器
kubectl exec -it podName -c container-name -- bash
```

```text
一个 Pod 里多个容器长什么样（共享网络与 Volume）

  Pod: order-7c9d5f8b6-abcde          IP 10.244.2.7（共享网络命名空间）
  ┌────────────────────────────────────────────────────────────┐
  │  容器 A: order（业务）                                      │
  │    PID 1: /app/server        监听 0.0.0.0:8080             │
  │    挂载: /data  ←─────────────────────┐                    │
  │  ─────────────────────────────────────┼─────────────────── │
  │  容器 B: filebeat（日志采集 sidecar）   │                    │
  │    PID 1: /usr/bin/filebeat           │                    │
  │    挂载: /data  ←─────────────────────┘  ← 同一个 Volume   │
  │  ────────────────────────────────────────────────────────── │
  │  容器 C: istio-proxy（服务网格注入）                         │
  │    PID 1: /usr/local/bin/envoy     监听 15001/15006        │
  └────────────────────────────────────────────────────────────┘
        ↑ 三个容器各是独立的 namespace（PID/文件系统），但网络和卷是共享的

  kubectl exec 的目标是「某一个容器」，不是整个 Pod：
     不带 -c  →  只有 1 个容器时自动选中；多容器时报错
                  error: a container name must be specified for pod ...
     带 -c    →  kubectl exec -it pod -c order -- bash   ← 只进 A
                  kubectl exec -it pod -c filebeat -- sh  ← 只进 B

  典型场景：业务容器正常但日志没进 ES → 分别 exec 进两个容器看进程与配置
```

图解说明：

- **网络与 Volume 共享、进程与文件系统隔离**——所以在容器 A 里 `curl localhost:8080` 能通，但 `ps` 看不到容器 B 的进程。
- exec 的目标粒度是**容器**，`-c` 是多容器 Pod 的必填项，名字写错会报 `container not found`。
- 排查 sidecar 问题时要「两边都进」：业务容器看输出，sidecar 看采集配置与自身日志。
- 注意 `kubectl logs` 同样需要 `-c` 指定容器，否则只能看到默认容器的输出。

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

```mermaid
flowchart TD
    A[kubectl exec 报错/失败] --> B{看报错信息}
    B -->|error: unable to upgrade connection<br/>container not found| C[多容器没指定 -c<br/>或容器名写错]
    C --> C1["kubectl get pod X -o jsonpath=<br/>'{.spec.containers[*].name}'"]
    B -->|OCI runtime exec failed<br/>executable file not found| D[镜像里没这个命令]
    D --> D1{有 sh 吗?}
    D1 -->|有| D2[换 sh / busybox 风格命令]
    D1 -->|没有| D3["kubectl debug -it pod<br/>--image=busybox --target=容器名"]
    B -->|command terminated<br/>with exit code 127 / 126| E[127 = 命令不存在<br/>126 = 没有执行权限]
    E --> E1["kubectl exec pod -- ls /bin<br/>看容器里到底有什么"]
    B -->|Unable to use a TTY| F[当前环境没有 TTY<br/>CI / 管道 / 后台运行]
    F --> F1[去掉 -t，只用 -i 或不加]
    B -->|Forbidden| G[RBAC 没给 pods/exec 的 create]
    G --> G1["kubectl auth can-i create pods/exec<br/>-n namespace"]
    B -->|Pod 不在 Running| H[容器已退出 exec 无能为力]
    H --> H1["kubectl logs pod --previous<br/>kubectl describe pod 看 Events"]
    B -->|unknown flag: -U| I[漏了 -- 分隔符]
    I --> I1["kubectl exec pod -- psql -U postgres"]
    B -->|kubectl cp 失败| J[容器里没有 tar<br/>或目标目录不存在]
    J --> J1["kubectl exec -i pod -- sh -c<br/>'cat &gt; /path/file' &lt; 本地文件"]
```

图解说明：

- **先看报错关键词再动手**：本文列的 12 个坑里，报错信息几乎都直接指明了原因，盲改参数只会浪费时间。
- 最高频的三个是：漏 `--`（参数被 kubectl 误解析）、漏 `-c`（多容器）、镜像里没有 bash/sh。
- 容器已退出（CrashLoopBackOff / Completed）时**任何 exec 参数都没用**，必须回到 `logs --previous` 和 `describe`。
- 镜像里连 `sh` 都没有（distroless）时，`kubectl debug` 的临时容器是唯一出路。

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

```mermaid
flowchart TD
    A[容器有问题, 用哪个命令?] --> B{容器还在 Running 吗?}
    B -->|不在: Completed / Error / CrashLoopBackOff| C[exec 不可用]
    C --> C1["kubectl logs pod --previous<br/>看崩溃前最后一屏输出"]
    C --> C2["kubectl describe pod<br/>看 Events: OOMKilled / 探针失败 / 镜像错误"]
    B -->|在| D{你想做什么?}
    D -->|看进程 / 读文件 / 查环境变量| E["kubectl exec pod -- ps / cat / env"]
    D -->|跑一次性脚本 / SQL 初始化| F["kubectl exec pod -- cmd args<br/>或 -i 配合管道喂入"]
    D -->|人工进去翻| G["kubectl exec -it pod -- sh"]
    D -->|把本机文件弄进容器| H["kubectl cp 本地 pod:路径<br/>（容器需有 tar）"]
    D -->|把容器里文件拿出来| H
    D -->|把端口拿到本地用浏览器访问| I["kubectl port-forward pod 8090:8080"]
    D -->|镜像里没有任何 shell/工具| J["kubectl debug -it pod<br/>--image=busybox --target=容器"]
    D -->|想看主进程实时输出| K["kubectl attach pod<br/>⚠ 慎用: Ctrl+C 可能杀掉主进程"]
    A --> L[先看日志再进容器]
    L --> L1["kubectl logs pod -f"]
```

图解说明：

- 分叉的第一问是**容器是否还在运行**：不运行时 exec 一律失败，此时 `logs --previous` 和 `describe` 是唯一的现场还原手段。
- `logs` / `describe` / `exec` 三者覆盖了 90% 的排查需求，且**先看日志再进容器**能省掉大量无意义的交互。
- `kubectl debug` 是「镜像太干净」的兜底方案：挂一个临时容器进同一个 Pod，共享网络命名空间，能用 busybox 里的全套工具。
- `attach` 排在最后且标了警告：它连的是 PID 1，误发信号会直接重启容器，生产环境应优先用 `exec`。

```text
exec 与 attach 的本质区别（都以 bash 为例）

  exec —— 在容器里「新开一个进程」
  ┌────────────────────────────────────────────┐
  │ 容器                                          │
  │   PID 1: /app/server   ← 主进程，不受任何影响   │
  │   PID 47: bash         ← exec 新拉的（你在这里）│
  │                                            │
  │   你输入 exit / Ctrl+D                        │
  │   → 只结束 PID 47                            │
  │   → 容器继续运行 ✓                            │
  └────────────────────────────────────────────┘

  attach —— 直接「连到主进程」
  ┌────────────────────────────────────────────┐
  │ 容器                                          │
  │   PID 1: /app/server   ← 你的终端接在这里      │
  │                                            │
  │   你输入 Ctrl+C                              │
  │   → 信号发给 PID 1                            │
  │   → 主进程被杀 → 容器重启 ✗                   │
  └────────────────────────────────────────────┘
```

图解说明：

- 一句话区分：**exec 是「新开一个」，attach 是「连上已有的」**，前者安全，后者危险。
- 判据很简单：退出时如果容器没重启，说明用的是 exec；容器重启了，说明你 attach 到了主进程。
- attach 的合理用途只有一个——观察主进程当前的实时输出，且必须确保不会误发退出信号。
- 另有一点差别：exec 的环境变量、当前目录继承自容器默认配置，attach 则完全就是主进程的上下文。

## 六、镜像类型与可用 shell

能否顺利 exec，很大程度上取决于镜像里装了什么：

- **完整发行版镜像**（ubuntu、debian、centos）：通常有 `bash`、`sh`、常用命令行工具，调试最舒服。
- **alpine / busybox**：只有 `sh` 和少量 busybox 工具，`ps`、`netstat` 等可能是简化版。
- **distroless / scratch**：为了安全与体积，几乎没有任何 shell 和工具，`exec` 只能执行二进制文件本身（例如 `kubectl exec pod -- /app/server --version`），复杂排查只能靠 `kubectl debug` 临时容器。

因此在设计镜像时，可以考虑保留一个最小化的调试入口（例如提供 `/bin/sh` 或专门的诊断二进制），或者在规范中明确"生产镜像不提供 shell，排查统一走临时容器"。

```text
镜像越精简，能用的排查手段越少

  镜像体积 / 可用工具
  ┌──────────────────────────────────────────────────────────────┐
  │ 完整发行版（ubuntu / debian / centos）        约 100MB+         │
  │   bash ✓  sh ✓  ps ✓  netstat ✓  curl ✓  tar ✓  vim ✓       │
  │   → exec 无所不能，排查最舒服                              │
  ├──────────────────────────────────────────────────────────────┤
  │ alpine / busybox                              约 5~20MB        │
  │   sh ✓  ps（简化版）✓  wget ✓  tar ✓  bash ✗ netstat 弱      │
  │   → 用 sh 代替 bash；部分命令是 busybox 精简版，行为略有差异  │
  ├──────────────────────────────────────────────────────────────┤
  │ distroless / scratch                          约 2~10MB        │
  │   sh ✗  ps ✗  ls ✗  tar ✗  只能执行二进制本身                │
  │   → exec 只能跑应用自己的命令（如 --version / --help）        │
  │   → 复杂排查只能靠 kubectl debug 临时容器                     │
  │   → kubectl cp 也会失败（没有 tar）                          │
  └──────────────────────────────────────────────────────────────┘
         ▲                                                ▲
      调试友好                                          安全 / 体积
```

图解说明：

- 镜像精简与可调试性是**直接取舍**：省下的每一 MB 都换来了排查难度的上升。
- alpine 的坑在于**命令是 busybox 精简版**，`ps` 没有 `-ef`、部分选项不支持，脚本从其他发行版搬过来会报错。
- distroless 是安全最佳实践（没有 shell 就没有 RCE 落脚点），但必须配套 `kubectl debug` 流程，否则出事时无从下手。
- 常见折中：基础镜像用 distroless，但业务二进制提供 `--version` / `--dump-config` 这类自诊断子命令，让 `exec` 仍有基本能力。

## 七、小结

`kubectl exec` 是在**已运行容器**中拉起新进程的标准手段，核心要点回顾：

- 语法为 `kubectl exec [选项] POD -- COMMAND [ARG...]`，`--` 不可省略；
- 交互式进入用 `-it`，多容器 Pod 用 `-c` 指定容器，命名空间用 `-n`；
- 原始笔记中的 `kubectl exec podName -- psql -U postgres -f /pgdata/init.sql` 是典型的非交互执行脚本用法，前提是 SQL 文件已在容器内；
- 它不能用于已退出的容器，排查崩溃请改用 `logs` / `describe` / `--previous`；
- 生产使用要注意 RBAC 权限、审计与容器重建带来的状态丢失问题。

kubectl 的具体参数与行为可能随版本变化，**以具体版本的 `kubectl exec --help` 为准**。

## 相关笔记

- [java api 版本兼容](java-api-compatibility.md)
- [k8s使用本地镜像-不拉取远程镜像](k8s-use-local-images.md)
- [k8s创建pod yaml文件详解](k8s-pod-yaml-explained.md)
- [k8s安装命令](k8s-install-commands.md)
- [k8s核心组件](k8s-core-components.md)
