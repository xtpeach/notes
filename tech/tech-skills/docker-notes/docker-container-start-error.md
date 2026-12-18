---
title: Docker容器启动报错
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker容器启动报错

> **一句话**：镜像导入成功、容器记录也建好了，但 `docker start` 报 `OCI runtime create failed ... keycreate: permission denied`，根因几乎总是宿主机的 SELinux 拦住了容器 init 进程，而不是镜像本身有问题。

Docker容器启动报错

## 1 问题描述

### 1.1 报错完整信息

```text
docker: Error response from daemon: OCI runtime create failed: container_linux.go:449；
container init caused "write /proc/self/attr/keycreate: permission denied"": unknown.
```

这条报错读起来很绕，先看它落在 Docker 启动链路的哪一层：

```text
docker CLI                dockerd                 runc / shim            内核 LSM
   │                        │                         │                     │
   │ docker start           │                         │                     │
   ├───────────────────────>│                         │                     │
   │                        │ 调用 OCI runtime create │                     │
   │                        ├────────────────────────>│                     │
   │                        │                         │ 容器 init 进程      │
   │                        │                         │ 写 /proc/self/attr/ │
   │                        │                         │   keycreate         │
   │                        │                         ├────────────────────>│
   │                        │                         │                     │ SELinux 策略
   │                        │                         │                     │ 判定 deny
   │                        │                         │<────────────────────┤
   │                        │                         │ init 进程启动失败   │
   │                        │<────────────────────────┤                     │
   │ Error response from    │                         │                     │
   │ daemon: OCI runtime    │                         │                     │
   │ create failed ...      │                         │                     │
   │<───────────────────────┤                         │                     │
   ▼                        ▼                         ▼                     ▼
 客户端层                 守护进程层               运行时层               安全模块层
 （命令写法）           （镜像/容器对象）      （真正创建进程）      （真正拒绝的一方）
```

图解说明：

- 报错里 `Error response from daemon` 说明是守护进程返回的；`OCI runtime create failed` 说明失败发生在运行时层；`keycreate: permission denied` 才是真正的原因，出在安全模块层。
- 镜像层（`docker load`）和容器对象层（`docker ps -a` 里已有记录）都正常，所以问题不在镜像，也不在命令写法。
- 定位方向因此非常明确：往 LSM / SELinux 查，而不是往 Dockerfile 或镜像内容查。

### 1.2 报错背景

linux 环境下使用离线方式（tgz 安装包形式）安装 docker。

使用了 `docker load < xx.tar` 导入镜像。

输入 `docker images` 和 `docker ps -a` 显示该镜像已正常导入，且已经通过 `docker run` 生成了容器。

也就是说，**镜像层完全正常、容器记录也建好了**，失败发生在容器真正启动、runtime 初始化容器进程的那一步。这种「镜像没问题、run 不起来」的形态，是本类问题的典型特征。

## 2 解决措施

如背景以及报错信息与问题描写基本一致，可以考虑如下解决方法。

### 2.1 永久更改

编辑 config 文件：

```bash
vi /etc/selinux/config
```

将 `SELINUX=enforcing` 改为 `SELINUX=disabled`：

```text
# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=disabled
# SELINUXTYPE= can take one of these three values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected.
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```

重启服务器。

启动 docker 容器：

```bash
docker start container-id
```

需要重启服务器，慎重选用。

### 2.2 临时更改

不重启服务器，直接把 SELinux 从 enforcing 切到 permissive：

```bash
setenforce 0
```

启动 docker 容器：

```bash
docker start container-id
```

`setenforce 0` 只在内存里生效，系统重启或 `setenforce 1` 后就恢复原状，因此适合先验证「是不是 SELinux 导致的」。验证通过后再决定要不要按 2.1 做成永久的。

> 原笔记把 `setenforce 0` 这条记在 2.1 标题下面、并在 2.2「临时更改」处留空。按语义，`setenforce 0` 属于不重启的临时手段，`/etc/selinux/config` + 重启才是永久手段，这里按实际语义归位，两条命令都原样保留。

## 3 背景与原理：这条报错到底在说什么

把报错逐段拆开，能读出很明确的信息：

| 片段 | 含义 |
| --- | --- |
| `Error response from daemon` | 错误来自 Docker 守护进程，不是客户端 |
| `OCI runtime create failed` | 守护进程调用 OCI 运行时（runc，或 containerd shim）创建容器失败 |
| `container_linux.go:449` | 运行时内部报错的位置，属于运行时代码而非 Docker 逻辑 |
| `container init caused "write /proc/self/attr/keycreate: permission denied"` | 容器 init 进程写 `/proc/self/attr/keycreate` 被拒绝 |
| `unknown` | 运行时没能把错误映射成更具体的分类 |

核心是 `/proc/self/attr/keycreate` 这个路径。它是内核 **LSM（Linux Security Module）** 接口的一部分：进程在 `exec` 之前通过 `keycreate` 文件预先设定「由 SELinux 主导的密钥创建标签」，属于 SELinux 对 keyring、进程属性做强制访问控制的一环。

于是因果链就清楚了：

1. 系统启用了 SELinux 且处于 enforcing（强制）模式。
2. Docker / runc 的某些版本或配置会让容器 init 进程尝试写 `/proc/self/attr/keycreate`。
3. 该写入在当前 SELinux 策略下不被允许（容器域的类型转换、策略缺少对应 allow 规则，或 `docker`/`containerd` 二进制与 SELinux 策略集版本不匹配）。
4. 容器 init 进程因此在真正 exec 用户命令之前就失败退出。

```mermaid
sequenceDiagram
    participant U as 用户
    participant D as dockerd
    participant R as runc
    participant K as 内核 LSM/SELinux
    U->>D: docker start <container-id>
    D->>D: 容器对象已存在（Created）
    D->>R: OCI runtime create
    R->>R: fork 容器 init 进程
    R->>K: write /proc/self/attr/keycreate
    K-->>R: permission denied（策略无 allow 规则）
    R-->>D: container init caused ...
    D-->>U: OCI runtime create failed
    Note over R,K: 失败发生在 exec 用户命令之前，<br/>所以业务日志里什么都看不到
```

图解说明：

- 失败点在 `exec` 用户进程**之前**，因此容器里 `docker logs` 通常是空的——这也是「容器处于 Created、日志为空」的典型形态。
- 策略之所以没有对应 allow 规则，常见原因是离线 tar 安装的二进制与系统策略包（`container-selinux`）版本不配套。
- 这条链路是「必然失败」而不是「偶发」：只要策略不匹配，每次 start 都会在同一位置被拒。

在无 SELinux 的发行版（Ubuntu、Debian 默认不开）上不会遇到；CentOS / RHEL / Rocky / openEuler 等默认启用 SELinux 的系统，以及**离线 tar 包手工安装 Docker** 的场景，最容易撞上——因为手工安装的二进制没有配套的系统策略包（如 `container-selinux`），策略与二进制版本对不上。

## 4 定位与验证步骤

在动手改 SELinux 之前，先把确认工作做完，避免把别的问题误判成 SELinux。

整体排查决策树：

```mermaid
flowchart TD
    A[docker start 报 OCI runtime create failed] --> B{docker ps -a 里容器状态?}
    B -->|Exited 有退出码| B1[查 docker logs 与退出码<br/>多半是镜像/ENTRYPOINT 问题]
    B -->|Created 进程从未跑起来| C{getenforce 输出?}
    C -->|Disabled| C1[与 SELinux 无关<br/>转查 seccomp / AppArmor / cgroup / overlay]
    C -->|Enforcing 或 Permissive| D{ausearch -m AVC 是否有<br/>keycreate 拒绝记录?}
    D -->|没有| D1[看 journalctl -u docker<br/>与 dmesg，找 mount / cgroup 类报错]
    D -->|有| E[setenforce 0 临时验证]
    E --> F{容器能起来吗?}
    F -->|不能| F1[不是 SELinux 单一原因<br/>回头查其他 LSM 与内核模块]
    F -->|能| G[根因确认 = SELinux]
    G --> H[恢复 setenforce 1<br/>然后走方案 C 根治]
```

图解说明：

- 先用 `docker ps -a` 的 STATUS 分流：`Exited` 说明进程跑过又退出（镜像/业务问题），`Created` 才是本文讨论的「runtime create 阶段失败」。
- `getenforce` 是最便宜的一道分流：系统没开 SELinux 时，别在这条路上浪费时间。
- `ausearch -m AVC` 提供的是**证据**而非猜测；没有拒绝记录就不要轻易改 SELinux。
- `setenforce 0` 只是验证手段，验证完立刻 `setenforce 1` 恢复，根治走方案 C。

容器生命周期状态机（用来判断失败发生在哪一步）：

```mermaid
stateDiagram-v2
    [*] --> 不存在
    不存在 --> Created: docker create / docker run
    Created --> Running: docker start<br/>（OCI runtime create 在这一步）
    Created --> Created: start 失败<br/>本文报错就卡在这里
    Running --> Paused: docker pause
    Paused --> Running: docker unpause
    Running --> Exited: 进程退出 / docker stop
    Exited --> Running: docker start
    Exited --> 不存在: docker rm
    Running --> Restarting: restart 策略触发
    Restarting --> Running: 拉起成功
    Restarting --> Exited: 拉起失败
```

图解说明：

- 本笔记的报错卡在 `Created → Running` 这一条边上：容器对象建好了，运行时没把进程拉起来，所以状态原地不动。
- 因此排查时不要去看 `docker logs`（进程没跑过，没有业务输出），而要看 `docker inspect` 的 `.State.Error` 与守护进程日志。
- `Exited` 且有非 0 退出码是另一类问题，说明进程起来过又挂了，方向完全不同。

### 4.1 确认当前 SELinux 状态

```bash
getenforce
# 可能的输出：Enforcing / Permissive / Disabled

sestatus
```

`sestatus` 输出示例：

```text
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
Policy MLS status:              enabled
Max kernel policy version:      31
```

`Current mode` 是当前生效的模式，`Mode from config file` 是下次重启后的模式。两者可能不同，这正是「临时 / 永久」两种改法的区别所在。

### 4.2 用最小镜像复现

```bash
docker run --rm hello-world
# 或
docker run -it ubuntu:22.04 /bin/bash
```

如果连最小镜像都起不来，说明问题在 runtime 层而不是你的业务镜像；反之若只有某个特定镜像失败，则应转去查镜像本身（架构不匹配、ENTRYPOINT 写法、缺少依赖库等）。

### 4.3 看容器退出码与完整日志

```bash
docker ps -a                       # 确认容器状态与退出码
docker inspect <container-id> --format '{{.State.ExitCode}} {{.State.Error}}'
docker logs <container-id>          # 有时这里能看到用户进程自己的输出
```

`.State.Error` 字段通常就保存着 `OCI runtime create failed` 那串原文。

### 4.4 看守护进程与系统日志

```bash
sudo journalctl -u docker -n 200 --no-pager
sudo journalctl -u containerd -n 200 --no-pager
sudo dmesg | tail -50              # 观察是否有 AVC / LSM 相关拒绝
```

### 4.5 查 SELinux 拒绝记录（关键证据）

```bash
sudo ausearch -m AVC,USER_AVC -ts recent
sudo grep -i "keycreate" /var/log/audit/audit.log
```

命中类似下面这样的记录，就能确认是 SELinux 拦截而不是别的原因：

```text
type=AVC msg=audit(...): avc:  denied  { write } for  pid=12345 comm="runc:[2:INIT]"
  path="/proc/thread-self/attr/keycreate" dev="proc" ino=1234
  scontext=system_u:system_r:container_t:s0:c123,c456
  tcontext=system_u:object_r:unlabeled_t:s0 tclass=file permissive=0
```

`permissive=0` 表示这次拒绝是真拦截（不是仅记录）。

### 4.6 临时验证（改动最小、可立刻回滚）

```bash
sudo setenforce 0
docker start <container-id>
# 验证完立刻恢复
sudo setenforce 1
```

如果 `setenforce 0` 之后容器能正常起来，就基本锁定根因是 SELinux。

## 5 详细方案

四个方案的影响面与推荐度：

```mermaid
flowchart LR
    A[要选一个修复方案] --> B{只是为了验证根因?}
    B -->|是| C[方案 A: setenforce 0<br/>秒级生效 / 秒级回滚]
    B -->|否| D{能否接受重启服务器?}
    D -->|可以且合规允许| E[方案 B: 改 /etc/selinux/config<br/>全局 disabled，需 reboot]
    D -->|不想动全局| F{影响面能收多小?}
    F -->|只要这一个容器| G[方案 C-3:<br/>--security-opt label=disable]
    F -->|所有容器都要跑| H[方案 C-1 / C-2:<br/>daemon.json 关 selinux-enabled<br/>或补装 container-selinux]
    E --> I[全局失去强制访问控制]
    G --> J[影响面最小，推荐]
    H --> K[推荐：让策略与二进制配套]
```

图解说明：

- 从上到下「影响面」逐级收窄，**推荐顺序是倒过来的**：先试影响面最小的，最后才考虑全局降级。
- 方案 C-2（补装 `container-selinux`）是唯一既保留安全基线又能跑通的路径，属于首选。
- `label=disable` 只影响单个容器，适合临时让某个容器跑起来，但它会失去容器与宿主机之间的标签隔离。
- 方案 B 动的是整机安全基线，只有在合规允许、且确认无其他依赖时才用。

### 5.1 方案 A：临时关闭（验证 / 应急）

```bash
setenforce 0                # enforcing -> permissive
getenforce                  # 确认输出 Permissive
docker start <container-id>
```

优点：秒级生效、无需重启、易回滚（`setenforce 1`）。缺点：重启失效，且 permissive 模式下所有 SELinux 拒绝只记录不拦截，**整机的强制访问控制都被降级**，不宜长期用于生产。

### 5.2 方案 B：永久关闭（需重启）

```bash
vi /etc/selinux/config
# SELINUX=enforcing  ->  SELINUX=disabled
reboot
getenforce                # 重启后应为 Disabled
docker start <container-id>
```

注意两点：

- 改完配置文件后**必须重启**才真正切到 disabled。`/etc/selinux/config` 只在开机时由 systemd 读取；不重启的话当前仍是 enforcing（或你临时 setenforce 后的状态）。
- 这是全局性安全降级，原笔记也标注「需要重启服务器，慎重选用」。如果只是为了跑一个容器，更推荐下面的方案 C。

另外，RHEL 系还提供了一个更轻的切换方式：把 `SELINUX=permissive` 写进配置，这样重启后策略仍然加载但只告警，审计记录还在，便于后续补策略。

### 5.3 方案 C：保留 SELinux，修正 Docker 侧配置（推荐）

关闭 SELinux 是回避问题，正确的做法是让 runtime 不去做那个被拒绝的写入，或让策略允许它。可从三条线索入手：

**线索一：让 Docker 关闭 SELinux 标签相关行为**

Docker 守护进程有 `selinux-enabled` 这个启动参数。老版本默认开启，新版本默认关闭。把它显式关掉即可（同时建议关闭 `seccomp` 相关差异时留意安全影响）：

```json
{
  "selinux-enabled": false
}
```

写入 `/etc/docker/daemon.json` 后重启：

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

`docker info` 可以确认当前生效的配置：

```bash
docker info | grep -i -A2 "Security Options"
```

如果输出里 `selinux` 消失，说明已关闭。

**线索二：安装与 Docker 版本匹配的策略包**

离线 tar 包安装的 Docker 缺少系统侧策略包时，装上对应包即可（RHEL / CentOS 系）：

```bash
sudo yum install -y container-selinux policycoreutils-python-utils
# 或
sudo dnf install -y container-selinux policycoreutils-python-utils
sudo setenforce 1
docker start <container-id>
```

`container-selinux` 提供 `container_t`、`container_file_t` 等类型以及与容器相关的策略规则；版本差距过大时也可能需要升级 `selinux-policy` / `selinux-policy-targeted`。

**线索三：单个容器关闭标签（不全局降级）**

只想让某个容器跑起来时，用 `--security-opt` 覆盖：

```bash
docker run --security-opt label=disable -it ubuntu:22.04 /bin/bash
```

`label=disable` 表示这个容器不做 SELinux 标签隔离，而系统其余部分仍受强制保护。代价是该容器能访问宿主机上其他未被标签隔离的资源，需要自行评估风险。

### 5.4 方案 D：检查 seccomp / AppArmor 等其他 LSM

虽然报错文本明确指向 SELinux 的 `keycreate`，但同属 LSM 的其他模块也可能造成「runtime create failed + permission denied」形态的失败。若 SELinux 排查无果，可顺手核对：

```bash
docker info | grep -i -A3 "Security Options"
# 期望看到类似：
#  Security Options:
#   apparmor
#   seccomp
#    Profile: builtin

docker run --security-opt seccomp=unconfined -it ubuntu:22.04 /bin/bash
docker run --security-opt apparmor=unconfined -it ubuntu:22.04 /bin/bash
```

能靠去掉某个 LSM 就跑起来，说明是它的策略在拦。**这两种 `unconfined` 都只适合用于诊断**，确认后应改为补齐对应 profile 而不是长期裸跑。

## 6 典型示例：从报错到修复的一次完整过程

```bash
# 1) 现状
$ docker images
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
myapp         1.0       9f2c1b7d4e30   3 minutes ago  214MB

$ docker ps -a
CONTAINER ID   IMAGE        COMMAND                  CREATED         STATUS                     PORTS     NAMES
1c7f9a2b3d4e   myapp:1.0    "/entrypoint.sh"        2 minutes ago   Created                              myapp_c

$ docker start 1c7f9a2b3d4e
Error response from daemon: OCI runtime create failed: container_linux.go:449:
container init caused "write /proc/self/attr/keycreate: permission denied"": unknown

# 2) 确认 SELinux
$ getenforce
Enforcing
$ sestatus | head -8
SELinux status:                 enabled
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing

# 3) 查拒绝记录
$ sudo ausearch -m AVC -ts recent | tail -5
type=AVC ... avc:  denied  { write } for  pid=28451 comm="runc:[2:INIT]"
  path="/proc/thread-self/attr/keycreate" ... tclass=file permissive=0

# 4) 临时验证
$ sudo setenforce 0
$ docker start 1c7f9a2b3d4e
1c7f9a2b3d4e
$ docker ps
CONTAINER ID   IMAGE       COMMAND             STATUS         PORTS                    NAMES
1c7f9a2b3d4e   myapp:1.0   "/entrypoint.sh"   Up 3 seconds   0.0.0.0:8080->8080/tcp   myapp_c

# 5) 结论成立，恢复强制模式，转做根治
$ sudo setenforce 1
$ docker stop 1c7f9a2b3d4e

# 6) 根治：关闭 Docker 的 SELinux 标签
$ sudo vi /etc/docker/daemon.json
# { "selinux-enabled": false }
$ sudo systemctl restart docker
$ docker info | grep -i selinux      # 无输出，说明已关闭
$ docker start 1c7f9a2b3d4e
1c7f9a2b3d4e
```

输出说明：

- `docker ps -a` 的 `STATUS` 为 `Created` 而不是 `Exited`，说明容器对象建好了但进程从未跑起来——这与「run 时就失败」的现象吻合。
- `setenforce 0` 后 `docker start` 只回显容器 ID、不再报错，是根因确认的最直接证据。
- 最后的 `docker info | grep -i selinux` 无输出，说明守护进程已不再使用 SELinux 标签，修复是持久化的。

## 7 常见问题与注意事项

**1. 改完 `/etc/selinux/config` 忘了重启**

`getenforce` 仍会显示 `Enforcing`。配置文件只在开机时生效，不重启等于没改。

**2. `setenforce 0` 报错 `setenforce:  SELinux is disabled`**

系统已经处于 disabled 状态，那这条报错就与 SELinux 无关，请转去查 seccomp / AppArmor、内核版本、存储驱动。

**3. `docker run` 报 `permission denied while trying to connect to the Docker daemon socket`**

这是客户端连不上 `/var/run/docker.sock`（权限问题），与本笔记的容器启动失败完全是两码事。把当前用户加入 `docker` 组即可：

```bash
sudo usermod -aG docker $USER
newgrp docker
```

**4. 换行与标点**

原报错信息里的分号是全角「；」，且 `unknown.` 前有两个引号。这是导出 / 复制过程中的字符变形，实际日志里是半角分号。搜索日志时请按半角匹配，避免 grep 漏掉。

**5. 改了 daemon.json 导致 Docker 起不来**

`/etc/docker/daemon.json` 必须是合法 JSON（不能有注释、不能有尾逗号）。改完先验证：

```bash
sudo cat /etc/docker/daemon.json | python3 -m json.tool
sudo systemctl status docker
```

起不来时用 `journalctl -u docker -n 100` 看具体是哪个字段解析失败。

**6. 离线安装的 Docker 版本过老**

`container_linux.go:449` 这类行号指向特定版本的 runc / docker。离线 tar 包往往是旧版本，与新内核、新 SELinux 策略组合时兼容性问题更多。长期方案是升级到当前稳定版，并配套安装对应版本的 `container-selinux`。

**7. 别把「关闭 SELinux」当默认答案**

在有合规要求的环境里，关闭 SELinux 属于降低整机安全基线。优先顺序建议：单个容器 `label=disable` → 修 Docker 的 `selinux-enabled` → 补齐 / 升级 `container-selinux` 策略包 → 最后才是全局 permissive / disabled。

**8. 内核与存储驱动**

若 SELinux 排除后仍启动失败，检查 `docker info` 里的 `Storage Driver`、`Cgroup Version` 与 `Kernel Version`。老 Docker 搭配 cgroup v2 主机、或 overlay2 依赖的 `overlay` 模块未加载，也会产生 `OCI runtime create failed` 形态的报错，但错误文本会不同（通常是 mount / cgroup 相关）。

## 8 延伸：SELinux 到底管了什么

要真正理解「为什么 Docker 和 SELinux 会打架」，需要一点 SELinux 的基础知识。

**SELinux 的工作方式**可以概括成一句话：**给系统里的每个主体（进程）和每个客体（文件、端口、设备）都贴上安全上下文标签，然后按策略决定「哪个主体的标签能不能对哪个客体的标签做什么操作」**。默认拒绝，只有策略显式允许才能通过。

安全上下文的格式是四段：

```text
user:role:type:level    例如  system_u:system_r:container_t:s0:c12,c34
```

```text
SELinux 的判定模型：默认拒绝，只有策略显式 allow 才放行

  主体（进程）                                    客体（文件/端口/设备）
  ┌──────────────────────────┐                   ┌──────────────────────────┐
  │ runc:[2:INIT]            │                   │ /proc/self/attr/keycreate │
  │ system_u:system_r:       │                   │ system_u:object_r:        │
  │   container_t:s0:c12,c34 │                   │   unlabeled_t:s0          │
  └────────────┬─────────────┘                   └────────────┬─────────────┘
               │  发起操作：write                             │
               └───────────────┬──────────────────────────────┘
                               ▼
                    ┌─────────────────────────┐
                    │ 查策略表 allow 规则      │
                    │ allow container_t       │
                    │   unlabeled_t : file    │
                    │   { write }  ?          │
                    └───────┬─────────┬───────┘
                     命中    │         │  未命中（本文的情况）
                            ▼         ▼
                        允许执行   denied → 写入 audit.log
                                  （permissive=0 表示真拦截）
```

图解说明：

- 判定输入只有两样东西：**主体的安全上下文**和**客体的安全上下文**，再加上「想做什么操作」这一项。
- 策略里的 allow 规则几乎都是围绕 `type` 段写的（这里是 `container_t` 对 `unlabeled_t`），所以看报错时先看 type。
- 本例中客体被标成 `unlabeled_t`——「未打标签」，这正是策略缺失或二进制与策略版本不配套时的典型表现。
- 因为是默认拒绝模型，**没有 allow 规则 = 一律拒绝**，而不是「没有规则就放行」，这一点和传统文件权限正好相反。

- **user**：SELinux 用户，与系统用户不同。
- **role**：角色，用于限制用户能进入哪些域。
- **type**：**最关键的一段**，策略里的 allow 规则几乎都是围绕 type 写的。
- **level**：MLS/MCS 级别。Docker 用它做容器之间的隔离，每个容器分配一组唯一的类别（`c12,c34`），所以容器 A 无法访问容器 B 的文件。

Docker 与 SELinux 的配合点有三个：

1. **进程标签**：容器进程运行在 `container_t` 域里，它访问宿主机资源时受策略约束。
2. **文件标签**：挂载进容器的目录会被重新打上 `container_file_t` 标签（由 `docker daemon` 在启动容器时处理），`container_t` 才能读写它。这就是为什么「挂载的目录在容器里没有权限」时，**在宿主机 `chmod 777` 往往无效**，需要的是 `chcon` 调整标签而不是权限位。
3. **策略必须与二进制配套**：策略包里的规则是针对某个版本的 runc / docker 行为写的。离线 tar 包安装的 Docker 二进制可能比系统策略新，或者根本没有安装策略包，策略里缺少对应的 allow 规则，就会出现本笔记开头那条 `keycreate` 被拒。

几个排查时用得上的命令：

```bash
# 查看进程的安全上下文
ps -eZ | grep -E 'docker|containerd|runc'

# 查看文件/目录的安全上下文
ls -Z /var/lib/docker
ls -Z /data/app

# 临时给挂载目录打上容器可访问的标签
chcon -Rt container_file_t /data/app

# 恢复默认标签（改过标签后想还原时用）
restorecon -Rv /data/app

# 查询布尔开关，例如是否允许容器访问宿主机网络/设备
getsebool -a | grep container
setsebool -P container_use_devices on    # -P 表示写入配置持久化
```

注意 `chcon` 是临时性的，文件系统重打标签（如 `restorecon` 或 `fixfiles relabel`）后会被还原；需要持久化时应改用 `semanage fcontext -a -t container_file_t '/data/app(/.*)?'` 再 `restorecon -Rv`。

**这些选项的取舍**：

| 手段 | 隔离强度 | 适用范围 | 风险 |
| --- | --- | --- | --- |
| 全局 `SELINUX=disabled` | 无 | 整台机器 | 宿主机失去强制访问控制 |
| 全局 `setenforce 0`（permissive） | 无（仅审计） | 临时验证 | 重启失效，长期使用等于关掉防护 |
| `selinux-enabled: false` | 无容器标签隔离 | Docker 全局 | 容器可访问未隔离资源 |
| `--security-opt label=disable` | 仅该容器无隔离 | 单个容器 | 影响面可控 |
| 正确安装 `container-selinux` | 完整 | 推荐 | 需要策略版本匹配 |

优先选最后一行，也就是让策略与二进制配套，这是「既安全又能跑」的唯一路径。

## 9 运维视角：预防与巡检

问题解决后，建议做以下几件事避免重复踩坑：

```mermaid
mindmap
  root((SELinux + Docker<br/>预防巡检))
    安装方式
      优先官方仓库安装
      离线 tar 必须配套 container-selinux
      版本对齐 selinux-policy-targeted
    版本记录
      docker version
      runc --version
      containerd --version
      sestatus
    变更管理
      备份 etc selinux config
      备份 etc docker daemon.json
      改完验证 getenforce 与 docker info
    最小权限
      默认安全设置先跑
      放宽要写进部署文档
      尽量用单容器 label disable
    定期审计
      ausearch -m AVC 巡检
      permissive 下也要看拒绝记录
      提前暴露越权操作
```

图解说明：

- 这五项对应的是「装之前、装之后、改的时候、放宽的时候、长期运行」五个时间点，覆盖了本类问题的主要复发路径。
- 「版本记录」是最容易被忽略却最有价值的一项：出问题时，一份 `docker version + runc --version + sestatus` 的组合信息能直接定位是不是版本不配套。
- 「定期审计」在 permissive 模式下依然有意义——拒绝记录不会中断服务，但会告诉你某个容器正在做越权操作。

- **安装方式**：优先使用发行版官方仓库或 Docker 官方仓库安装（`yum install docker-ce docker-ce-cli containerd`），会自动带上 `container-selinux` 依赖。离线 tar 包安装时，**手动把对应版本的 `container-selinux` 与 `selinux-policy-targeted` 一起装上**。
- **版本记录**：用 `docker version`、`runc --version`、`containerd --version`、`sestatus` 记录下当前组合，出问题时这份组合信息是最有价值的线索。
- **变更管理**：`/etc/selinux/config` 与 `/etc/docker/daemon.json` 都属于影响全机的配置，修改前应备份并走变更流程，改完重启后验证 `getenforce` 与 `docker info`。
- **最小权限优先**：新增容器时先按默认安全设置跑，只有确认被拦且理由合理时才用 `--security-opt` 放宽，并把放宽原因写进部署文档。
- **定期审计**：把 `ausearch -m AVC -ts recent` 纳入巡检脚本。即使系统处于 permissive 模式，审计日志里的拒绝记录也能提前暴露「某个容器在做越权操作」，这是发现配置错误的早期信号。

## 10 小结

报错链条是：Docker 守护进程 → OCI runtime（runc）→ 容器 init 写 `/proc/self/attr/keycreate` → 被 LSM（SELinux）拒绝 → 容器无法启动。

处置思路分两步：

- **确认**：用 `getenforce` / `sestatus` 看 SELinux 状态，用 `ausearch -m AVC` 找拒绝记录，用 `setenforce 0` 做可回滚的验证。
- **修复**：临时用 `setenforce 0`；永久用 `/etc/selinux/config` 改 `SELINUX=disabled` 并重启（慎重）；更推荐保留 SELinux，通过 `selinux-enabled: false`、`container-selinux` 策略包或 `--security-opt label=disable` 让 runtime 与策略对齐。

需要记住的两条经验：**离线 tar 安装 Docker 时，SELinux 策略包（`container-selinux`）要和二进制一起装**；以及**「镜像导入正常、容器处于 Created、报错出现在 runtime create 阶段」这一组合，几乎总是宿主机的 LSM / 安全模块在起作用，而不是镜像本身有问题**。

## 相关笔记

- [docker run转 docker-compose](docker-run-to-docker-compose.md)
- [docker 基础概念](docker-basic-concepts.md)
- [docker 安装(linux)](docker-install-linux.md)
- [docker 执行容器内命令](docker-exec-in-container.md)
- [docker 装 sonar](docker-install-sonar.md)
