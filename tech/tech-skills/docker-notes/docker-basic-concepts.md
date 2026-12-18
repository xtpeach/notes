---
title: Docker 基础概念
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker 基础概念

Docker 基础概念

> **一句话**：Docker 不虚拟硬件，而是用 Namespace + Cgroups 在宿主机同一个内核上切出隔离的进程空间；镜像 = 分层只读模板，容器 = 镜像 + 可写层。

## 一、背景与是什么

### 1.1 解决什么问题

在容器技术出现之前，交付一个应用要面对的是「在我机器上能跑」的问题：操作系统版本、运行库版本、环境变量、依赖的系统工具，任何一项不一致都可能导致部署失败。传统做法是用虚拟机（Virtual Machine）解决——把整个操作系统连同应用一起打包。虚拟机隔离性好，但代价明显：

- 每个 VM 都要跑一个完整的客户机内核和系统服务，内存与磁盘开销大；
- 启动是分钟级，弹性伸缩慢；
- 镜像体积动辄数 GB，分发和存储成本高。

**Docker 是一种操作系统级虚拟化（容器化）技术**：它不虚拟硬件，也不额外跑一个内核，而是在宿主机同一个 Linux 内核上，为每个容器提供被隔离的进程空间、文件系统视图、网络栈和资源配额。容器共享宿主机内核，因此：

- 启动接近进程启动速度（秒级甚至毫秒级）；
- 额外开销极小，一台机器可以跑上百个容器；
- 镜像只包含应用及其依赖，通常几十 MB 到几百 MB。

一句话概括：**Docker 把「应用 + 它的完整运行时依赖」打包成一个不可变镜像（Image），再以容器（Container）的形式隔离运行，并且保证「构建一次，处处运行」。**

### 1.2 容器 vs 虚拟机：同一台机器上的两种切法

```text
虚拟机（每台 VM 一个完整 OS 内核）        容器（共享宿主机内核）

+-------------------------------+      +-------------------------------+
|  App A   App B   App C        |      |  App A   App B   App C        |
+-------------------------------+      +-------------------------------+
|  Bin/Libs  Bin/Libs  Bin/Libs |      |  Bin/Libs  Bin/Libs  Bin/Libs |
+-------------------------------+      +-------------------------------+
| Guest OS Guest OS Guest OS    |      |   容器运行时（runc/containerd）  |
| (内核)   (内核)   (内核)       |      |  Namespace 隔离 | Cgroups 限额 |
+-------------------------------+      +-------------------------------+
|        Hypervisor（虚拟硬件）   |      |      宿主机 OS 内核（共享）      |
+-------------------------------+      +-------------------------------+
|        宿主机 OS / 物理硬件     |      |        宿主机 OS / 物理硬件     |
+-------------------------------+      +-------------------------------+

体积：  数 GB / 台                       几十 MB ~ 几百 MB / 个
启动：  分钟级（要引导内核）               秒级甚至毫秒级（就是起进程）
隔离：  硬件级，最强                      进程级，靠内核机制
数量：  一台机器十几台就到头               一台机器上百个很常见
```

图解说明：

- 左边每层都要重复一遍：App、依赖库、**完整的客户机内核**。内核和系统服务才是虚拟机重的那部分。
- 右边只有 App 与依赖库被封装成镜像，**最底下那个内核是共用的**，所以容器启动只需要「起一个进程」。
- 代价是隔离强度：虚拟机连内核都是独立的，容器逃逸/内核漏洞会影响宿主机，因此生产上要配合 seccomp、capabilities 裁剪、非 root 用户来加固。

### 1.3 Docker 的定位

- **Docker Engine**：容器运行时，负责构建、运行、管理容器。
- **Docker CLI**：命令行客户端，通过 API 与引擎通信。
- **Docker Hub / 私有 Registry**：镜像的存储与分发中心。
- **Docker Compose**：用 YAML 描述并编排多容器应用。
- **Docker Buildx / BuildKit**：新一代镜像构建器，支持多平台并行构建。

## 二、核心概念

### 2.1 三大基本对象

| 对象 | 类比 | 说明 |
| --- | --- | --- |
| 镜像 Image | 类 / 模板 / 安装包 | 只读的、分层的文件系统快照 + 启动配置（CMD、ENV、EXPOSE 等） |
| 容器 Container | 对象 / 实例 | 镜像的一次运行实例，在镜像之上加了一层可写层 |
| 仓库 Registry | 代码仓库 | 存放和分发镜像的服务，如 Docker Hub、Harbor、阿里云镜像服务 |

它们的关系是：**从 Registry 拉取 Image → 以 Image 为模板创建 Container → 容器内的进程读写自己的可写层**。

```mermaid
flowchart LR
    R[(Registry<br/>docker.io / Harbor)] -->|docker pull| I[Image<br/>只读分层模板]
    I -->|docker run = create + start| C1[Container A<br/>镜像 + 可写层]
    I -->|docker run| C2[Container B<br/>镜像 + 可写层]
    I -->|docker run| C3[Container C<br/>镜像 + 可写层]
    C1 -.->|docker commit<br/>固化成新镜像| I2[Image v2]
    I2 -->|docker push| R
```

图解说明：

- 一个 Image 可以派生出任意多个 Container，它们**共享同一份只读层**，各自只有自己的可写层，所以起 10 个容器不会占 10 份镜像空间。
- `docker commit` 是反方向：把某个容器的可写层「压平」成新的一层，得到新镜像——调试时方便，但正式环境应坚持用 Dockerfile 构建。
- Registry 是分发的枢纽：CI 构建出镜像 → push → 各台机器 pull，保证「构建一次，处处运行」。

### 2.2 镜像的分层结构（Layer）

镜像是**分层**的，每条 Dockerfile 指令（`FROM`、`RUN`、`COPY`、`ADD`）都会产生一个新层，每层只记录「相对上一层的差异（diff）」，层之间有父子关系。

关键性质：

- **层是只读的**。容器启动时，Docker 会在镜像最上层叠加一个**可写层（container layer / writable layer）**，容器内的一切写入都发生在这一层。
- **层可复用、可缓存**。多个镜像共享相同的基础层（比如都基于 `ubuntu:22.04`），磁盘上只存一份；构建时未变化的层直接命中缓存。
- **删除容器会连同可写层一起删除**。因此需要持久化的数据必须放到卷（Volume）或绑定挂载（Bind Mount）里。
- **层只能增加，不能原地修改**。要改就加新层，这也是镜像体积容易膨胀的原因（改了 `RUN` 就多一层）。

### 2.3 联合文件系统（UnionFS / OverlayFS）

分层的底层是联合文件系统。Linux 上 Docker 默认使用 **OverlayFS**（早期用过 AUFS、devicemapper），它把多个只读层和一个可写层合并成一个统一的目录视图：

- 读文件时自上而下查找，命中上层就返回上层内容；
- 写文件时执行「写时复制（Copy-on-Write, CoW）」——先把下层的文件复制到可写层，再在可写层修改，下层保持不变；
- 删除文件时在可写层写一个「whiteout」标记表示该文件已被删除。

这解释了两个常见现象：

1. **容器内删除大文件不一定释放宿主机磁盘**，因为它只是打了个删除标记，原层数据还在。
2. **容器内首次修改大文件会变慢**，因为要先把整个文件复制到可写层。

```text
          容器视角：/ 目录下看到的是一个完整系统
                        |
        +---------------v---------------+
        |  可写层（container layer）      |  <- 容器内所有写入都在这里
        |  /app/log  /etc/hosts(改过)    |     rm 大文件 → 只写一个 whiteout 标记
        +---------------+---------------+
                        |  写时复制 CoW：改之前先整份拷上来
        +---------------v---------------+
        |  L3  COPY app.jar /app/        |  RUN/COPY/ADD 各产生一层
        +-------------------------------+
        |  L2  RUN apt-get install ...  |  层可被多个镜像共享，只存一份
        +-------------------------------+
        |  L1  FROM ubuntu:22.04        |  基础层
        +-------------------------------+

读：自上而下找，命中上层就返回上层内容（上层遮蔽下层）
写：先复制到可写层再改，下层原封不动（所以「改大文件」第一次很慢）
删：可写层写 whiteout 标记，下层数据仍在（所以「删大文件」不释放磁盘）
```

图解说明：

- 上面的 ASCII 图里，`L1/L2/L3` 是镜像的只读层，最上面的可写层属于**容器**——这就是「删除容器 = 丢失写入」的物理原因。
- 读路径是自上而下，所以同一个路径在上层存在时，下层同名文件会被**遮蔽**（mount 覆盖也是同样的道理）。
- 写时复制解释了两个现象的成因：首次修改大文件变慢、删除大文件不释放空间；想真正瘦身要么在 Dockerfile 里合并 `RUN` 并清理缓存，要么用多阶段构建。

查看一个镜像的分层与大小：

```bash
docker history nginx:1.25
docker image inspect nginx:1.25
```

### 2.4 容器隔离的原理：Namespace + Cgroups

这是 Docker 最核心的两块内核能力。

**Namespace（命名空间）**——负责「看得见什么」。Linux 内核提供多种命名空间，容器在每种里都有一套独立的视图：

| Namespace | 隔离内容 |
| --- | --- |
| PID | 进程号，容器内主进程是 PID 1，看不到宿主机其他进程 |
| Mount | 文件系统挂载点，容器有独立的根文件系统 |
| Network | 网络设备、IP、路由表、端口空间 |
| UTS | 主机名与域名 |
| IPC | 进程间通信（共享内存、信号量、消息队列） |
| User | 用户与组 ID 映射，可实现容器内 root ≠ 宿主机 root |
| Cgroup | cgroup 视图（较新内核） |

**Cgroups（控制组）**——负责「能用多少」。它对一组进程施加资源限制与统计：CPU 配额（`cpu.cfs_quota_us`）、内存上限（`memory.limit_in_bytes`，超限会触发 OOM Killer）、块设备 IO、进程数（pids）等。

所以可以这样理解：

> **Namespace 决定隔离的「边界」，Cgroups 决定资源的「配额」；两者合起来才构成容器。**

```text
  宿主机内核
  ├── Namespace  —— 决定「看得见什么」（边界）
  │     ├── PID      容器内主进程是 PID 1，看不到宿主机进程
  │     ├── Mount    独立的根文件系统视图
  │     ├── Network  独立网卡 / IP / 端口空间
  │     ├── UTS      独立主机名
  │     ├── IPC      独立共享内存、信号量
  │     └── User     UID/GID 映射，容器内 root ≠ 宿主机 root
  └── Cgroups    —— 决定「能用多少」（配额）
        ├── CPU      cpu.cfs_quota_us， 超限被限流
        ├── Memory   memory.limit_in_bytes，超限触发 OOM Killer
        ├── PIDs     限制进程数，防 fork 炸弹
        └── BlkIO    限制块设备读写

  只有 Namespace → 容器彼此「看不见」，但仍会互相抢资源
  只有 Cgroups   → 资源有上限，但进程、文件、网络全是共享的
  两者叠加       → 才是一个容器
```

图解说明：

- Namespace 是「隔离边界」，解决「能不能看见」；Cgroups 是「资源上限」，解决「最多能用多少」，二者缺一不可。
- 容器里 `ps` 只看到自己的进程，是因为 PID namespace 换了视角；而 `docker stats` 能看到宿主机视角下的资源占用，是因为 cgroup 统计在宿主机侧。
- 这也解释了为什么「容器逃逸」危害大：Namespace 是逻辑视图隔离，不是硬件隔离，共享的内核一旦有漏洞就会被利用。

它们都不是 Docker 发明的，Docker（以及 containerd、CRI-O 等运行时）只是把它们组织成了好用的产品形态。

### 2.5 Docker Engine 架构

```
+--------------------------------------------------+
|  docker CLI (docker run / build / ps ...)        |
+----------------------+---------------------------+
                       | REST API (Unix Socket /var/run/docker.sock)
+----------------------v---------------------------+
|  dockerd (守护进程)                                |
|   - API 接入、镜像构建、容器生命周期编排            |
|   - 网络、存储卷、日志驱动管理                      |
+----------------------+---------------------------+
                       | gRPC
+----------------------v---------------------------+
|  containerd (容器运行时管理)                        |
|   - 镜像拉取/解包、容器 CRUD、快照管理              |
+----------------------+---------------------------+
                       |
+----------------------v---------------------------+
|  containerd-shim + runc (OCI 低层运行时)           |
|   - runc 真正创建 namespace / cgroups / 启动进程   |
+--------------------------------------------------+
```

```mermaid
flowchart TD
    U[用户 / CI 脚本] -->|docker run / build / ps| CLI[docker CLI<br/>只是个客户端]
    CLI -->|REST API<br/>/var/run/docker.sock| D[dockerd 守护进程]
    D -->|gRPC| CD[containerd<br/>镜像解包 / 容器 CRUD / 快照]
    CD -->|OCI| RUNC[containerd-shim + runc<br/>真正创建 namespace/cgroups]
    RUNC --> P[容器进程]
    D -->|pull / push| REG[(Registry<br/>Docker Hub / Harbor)]
    D --> NET[网络 / 卷 / 日志驱动]
```

图解说明：

- 一次 `docker run` 的调用链是 **CLI → dockerd → containerd → runc → 进程**，每一层只干一件事，逐层降级到内核调用。
- 因为 CLI 只是客户端，所以 `DOCKER_HOST` 环境变量可以让本机 `docker` 命令操作**远程机器**上的守护进程——方便也危险。
- Registry 只和 dockerd 交互，容器内部默认是碰不到镜像仓库的（除非显式配置网络与凭据）。

要点：

- **CLI 与守护进程分离**。`docker` 命令本身只是个客户端，它把请求发给 `dockerd`（默认通过本机 Unix Socket `/var/run/docker.sock`）。这就是为什么「把 socket 挂进容器」就等于给了容器控制整个 Docker 的权限——风险极高。
- **containerd 负责镜像与容器管理**，**runc 负责真正创建容器**（按 OCI 规范设置 namespace、cgroups、seccomp 等再 exec 进程）。
- 新版 Docker Engine 中，`dockerd` 与 `containerd` 的分工以及是否内置 containerd 会随版本变化，**以具体版本为准**。

### 2.6 镜像的命名与标签

镜像全名格式：

```
[registry[:port]/][namespace/]repository[:tag][@digest]
```

例如：

- `nginx` 等价于 `docker.io/library/nginx:latest`（Docker Hub 官方镜像）
- `myregistry.example.com:5000/team/app:1.2.3`
- `alpine@sha256:...`（用内容摘要固定镜像，最严格）

**tag 只是可变标签，`latest` 只是「最后一次打这个标签的镜像」，不是「最新版本」**。生产环境应固定 tag 或使用 digest。

### 2.7 容器网络

Docker 安装时会创建几种内置网络：

| 网络类型 | 说明 |
| --- | --- |
| `bridge` | 默认模式。宿主机上建一个 `docker0` 网桥，容器接在其上，通过 NAT 访问外网 |
| `host` | 容器直接使用宿主机网络栈，不隔离，无端口映射，性能最好但隔离性最差 |
| `none` | 只有 lo 回环，完全不联网 |
| `overlay` | 跨多台主机的容器互通，用于 Swarm 集群 |
| `macvlan` | 给容器分配宿主机网段的真实 MAC/IP，容器在局域网里像独立主机 |

```text
  宿主机
  +-------------------------------------------------------------+
  |                        容器网络（bridge）                     |
  |                                                             |
  |   容器 web(172.18.0.2)   容器 db(172.18.0.3)                 |
  |        |                        |                           |
  |        +--------+  +------------+                           |
  |                 |  |                                        |
  |              +--v--v---+    自定义桥 br-xxxx（内置 DNS：     |
  |              | 网桥     |    web 可直接用 db 这个名字访问）    |
  |              +----+----+                                    |
  |                   |  NAT（SNAT/DNAT，iptables/nftables）      |
  |              +----v-----+                                   |
  |              | eth0     |  宿主机网卡 10.0.0.5                |
  |              +----+-----+                                   |
  +-------------------|-----------------------------------------+
                      |
                   外网 / 局域网

  -p 8080:80 的本质：在宿主机上建一条 DNAT 规则，把 <宿主机IP>:8080 → 172.18.0.2:80
  host 模式：容器直接复用宿主机网络栈，没有 NAT，性能最好但端口空间共享
  none 模式：只有 lo，容器完全断网
```

图解说明：

- 默认 bridge 下容器之间靠 IP 通信，**IP 会变**（重建容器就换），所以才需要自定义网络提供基于容器名的 DNS 解析。
- `-p` 端口映射是 NAT 规则，不是容器自己监听宿主机端口；因此 `-p 127.0.0.1:3306:3306` 与 `-p 3306:3306` 的暴露面完全不同。
- host 模式省掉 NAT 与 veth，性能最好，代价是容器端口直接占用宿主机端口空间，隔离性归零。

**自定义桥接网络**比默认 `bridge` 多两个重要能力：

1. **自动 DNS 解析**：同一自定义网络内的容器可以用容器名/服务名互相访问，默认 bridge 不行（默认 bridge 需要 `--link`，已不推荐）。
2. **更好的隔离**：不同自定义网络之间默认不通。

### 2.8 数据持久化：三种挂载方式

| 方式 | 位置 | 特点 |
| --- | --- | --- |
| Volume（卷） | `/var/lib/docker/volumes/` 由 Docker 管理 | 推荐。生命周期独立于容器，可备份、迁移、跨容器共享 |
| Bind Mount（绑定挂载） | 宿主机任意路径 | 直接映射宿主机文件/目录，方便但依赖宿主机目录结构 |
| tmpfs（内存挂载） | 内存 | 不落盘，适合临时文件、密钥等不想持久化的内容 |

注意：**Volume 在容器被删除后依然存在**，`docker rm` 不会删卷；要清理需显式 `docker volume rm` 或 `docker volume prune`。

### 2.9 容器生命周期

容器是一个有状态的实体，典型状态流转：

```
created → running → paused → exited(停止) → removed
                  ↘ restarting ↗
```

- `docker create` 创建但不启动；`docker run` = create + start。
- 容器内的**主进程（PID 1）退出，容器就停止**。这是最常见的「容器一启动就退出」的原因。
- `docker stop` 发送 SIGTERM，等待宽限期（默认 10 秒）后 SIGKILL；`docker kill` 直接 SIGKILL。
- `docker rm` 只能删已停止的容器，`-f` 强制删除运行中的。

```mermaid
stateDiagram-v2
    [*] --> created: docker create
    created --> running: docker start
    created --> removed: docker rm
    running --> paused: docker pause
    paused --> running: docker unpause
    running --> exited: 主进程(PID 1)退出 / docker stop
    exited --> running: docker start / restart 策略
    running --> restarting: restart=always 触发
    restarting --> running
    exited --> removed: docker rm
    removed --> [*]
    note right of exited
        可写层随容器保留
        删除容器 = 写入全部丢失
    end note
```

图解说明：

- 容器状态机只有一条主线：**created → running → exited → removed**，pause 与 restarting 是旁路分支。
- 决定「是否运行」的不是 `docker` 命令，而是**容器内 PID 1 是否还活着**：PID 1 退出，容器立刻变 exited，这也是「容器一启动就退出」的根源。
- `--restart` 策略只影响 exited → running 这一跳；`docker stop` 手工停止的容器，restart 策略不会把它拉起来（`always` 除外，需按具体版本确认）。

### 2.10 三种挂载方式的位置关系

```text
   容器内进程
      |
      +-- /data   <-- bind mount  ----> 宿主机 /home/app/data  （你指定的位置）
      +-- /var/lib/postgresql/data <-- volume ----> /var/lib/docker/volumes/pgdata/_data
      +-- /tmp/cache <-- tmpfs ----> 内存（不落盘，容器停止即消失）

   bind mount ：宿主机目录「遮蔽」容器内同名目录（不是合并）
   volume     ：Docker 管理生命周期，docker rm 不删卷，需 docker volume rm / prune
   tmpfs      ：适合密钥、临时缓存，进程间共享但重启容器就没了
```

图解说明：

- 三种方式的差别本质是「数据落在哪里、由谁管理」：bind mount 归你管，volume 归 Docker 管，tmpfs 归内存管。
- 只有 volume 与 bind mount 能跨容器重建保留数据；tmpfs 完全不落盘，写多了还会算进容器的内存统计。
- 生产数据库一律用命名卷或外部存储，因为容器可写层在 `docker rm` 时会被一并删除。

## 三、详细用法与示例

### 3.1 镜像相关

```bash
# 拉取镜像（不写 tag 默认 latest）
docker pull nginx:1.25

# 列出本地镜像
docker images

# 查看镜像分层历史
docker history nginx:1.25

# 查看镜像详细元数据（JSON）
docker image inspect nginx:1.25

# 打标签（常用于推送到私有仓库前改名）
docker tag nginx:1.25 myregistry.example.com/team/nginx:1.25

# 导出 / 导入（离线迁移）
docker save -o nginx.tar nginx:1.25
docker load -i nginx.tar

# 删除镜像（需无容器引用）
docker rmi nginx:1.25
docker image prune -f        # 清理悬空（dangling）镜像
```

`docker images` 输出列的含义：`REPOSITORY` 仓库名、`TAG` 标签、`IMAGE ID` 镜像 ID（摘要的前 12 位）、`CREATED` 创建时间、`SIZE` 压缩后大小（各层共享部分只算一次）。

### 3.2 容器相关

```bash
# 前台交互运行，退出即删除
docker run -it --rm ubuntu:22.04 /bin/bash

# 后台运行 + 端口映射 + 命名
docker run -d --name web -p 8080:80 nginx:1.25

# 查看容器
docker ps            # 运行中
docker ps -a         # 含已停止
docker ps -q         # 只输出 ID，便于脚本拼接

# 日志
docker logs -f web               # 跟随输出
docker logs --tail 100 web       # 只看最后 100 行
docker logs -t web               # 带时间戳

# 进入运行中的容器
docker exec -it web /bin/bash

# 查看资源占用
docker stats
docker stats --no-stream web

# 停止 / 启动 / 重启 / 删除
docker stop web
docker start web
docker restart web
docker rm -f web

# 批量清理
docker rm $(docker ps -a -q)    # 删除所有已停止容器
docker system prune              # 清理停止的容器、未被引用的网络与悬空镜像
```

> 提示：`docker rm $(docker ps -a -q)` 在没有可删容器时会报错（因为 `$()` 为空）。更稳妥的写法是 `docker container prune`，或 `docker ps -aq | xargs -r docker rm`。

### 3.3 `docker run` 常用参数速查

| 参数 | 作用 |
| --- | --- |
| `-d` | 后台（detached）运行 |
| `-it` | 交互式终端（`-i` 保持 stdin，`-t` 分配伪终端） |
| `--rm` | 容器退出后自动删除 |
| `--name` | 指定容器名 |
| `-p 宿主机:容器` | 端口映射 |
| `-P` | 把镜像 `EXPOSE` 的端口随机映射到宿主机 |
| `-e KEY=VAL` | 设置环境变量 |
| `--env-file` | 从文件批量加载环境变量 |
| `-v 宿主机路径:容器路径[:ro]` | 绑定挂载 |
| `-v 卷名:容器路径` | 使用命名卷 |
| `--mount` | 长语法挂载，语义更清晰 |
| `--restart` | 重启策略：`no` / `on-failure` / `unless-stopped` / `always` |
| `--network` | 指定网络 |
| `--link` | 容器互联（历史遗留，不推荐） |
| `-u uid:gid` | 指定运行用户 |
| `-w /path` | 工作目录 |
| `-m 512m` / `--memory` | 内存上限 |
| `--cpus 1.5` | CPU 配额 |
| `--privileged` | 特权模式（高风险，慎用） |
| `--entrypoint` | 覆盖镜像的 ENTRYPOINT |
| 镜像后的参数 | 覆盖镜像的 CMD |

### 3.4 端口映射的三种写法

```bash
# 1) 宿主机指定 IP + 指定端口 → 容器端口
docker run -d -p 127.0.0.1:3306:3306 mysql:8

# 2) 宿主机指定 IP + 随机端口 → 容器端口（用 docker ps 查看实际端口）
docker run -d -p 127.0.0.1::3306 mysql:8

# 3) 宿主机所有地址 + 指定端口 → 容器端口（最常用）
docker run -d -p 3306:3306 mysql:8
```

区别在于暴露范围：写法 1 和 2 只监听回环地址，局域网内其他机器访问不到，安全性更好；写法 3 监听 `0.0.0.0`，对外可访问。

### 3.5 Dockerfile 与构建

最小示例：

```dockerfile
# 基础镜像
FROM eclipse-temurin:17-jre

# 元数据
LABEL maintainer="team@example.com"

# 工作目录（不存在会自动创建）
WORKDIR /app

# 复制构建产物（尽量在依赖变化少的层之前/之后合理安排以利用缓存）
COPY target/app.jar /app/app.jar

# 声明端口（仅文档作用，真正映射靠 -p 或 compose）
EXPOSE 8080

# 环境变量
ENV TZ=Asia/Shanghai

# 推荐用 exec 形式的 JSON 数组，保证主进程是 java 本身，能正确接收信号
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

构建与运行：

```bash
docker build -t myapp:1.0 .
docker run -d --name myapp -p 8080:8080 myapp:1.0
```

常用指令语义要点：

- `CMD` 与 `ENTRYPOINT` 都能指定启动命令。`CMD` 会被 `docker run` 末尾的参数**覆盖**；`ENTRYPOINT` 不会被覆盖，`docker run` 的参数会追加给它。
- `COPY` 只复制本地文件；`ADD` 额外支持 URL 下载和自动解压 tar，功能多但行为不透明，**官方推荐优先用 COPY**。
- `RUN` 在构建阶段执行并提交新层；`CMD`/`ENTRYPOINT` 在运行阶段执行，不产生新层。
- `ARG` 仅构建期可见；`ENV` 运行期也可见。
- 合并多个 `RUN`、及时清理包管理器缓存，可以显著减小镜像体积。
- 多阶段构建（multi-stage build）用一个 `FROM ... AS builder` 构建，再用 `FROM` 另一个轻量基础镜像只 `COPY` 产物，能把最终镜像压到很小。

### 3.6 网络与卷的实操

```bash
# 创建自定义桥接网络
docker network create app-net

# 两个容器接入同一网络后可用名字互访
docker run -d --name db --network app-net \
  -e POSTGRES_PASSWORD=secret postgres:15
docker run -d --name api --network app-net \
  -e DB_HOST=db -e DB_PORT=5432 myapi:1.0

# 命名卷
docker volume create pgdata
docker run -d --name db -v pgdata:/var/lib/postgresql/data postgres:15

# 查看
docker network ls
docker network inspect app-net
docker volume ls
docker volume inspect pgdata
```

### 3.7 容器与宿主机互传文件

```bash
# 宿主机 → 容器
docker cp ./config.yaml web:/etc/nginx/conf.d/

# 容器 → 宿主机
docker cp web:/etc/nginx/nginx.conf ./nginx.conf.bak
```

`docker cp` 走的是 Docker 的归档 API，不依赖容器内是否装了 `cp`/`tar`，也不需要容器处于运行状态（只要容器还存在）。

## 四、常见问题与注意事项

1. **容器一启动就退出**。绝大多数是主进程结束了。常见原因：命令写错、后台服务没有前台运行（例如用了 `systemctl start nginx` 但容器里没有 systemd）、`CMD` 被 shell 形式包装导致信号处理异常。排查方法：`docker logs <容器>` 看输出，`docker run -it --rm 镜像 sh` 进去手工跑一遍命令。
2. **PID 1 与信号问题**。shell 形式的 `CMD`（如 `CMD java -jar app.jar`）实际启动的是 `/bin/sh -c ...`，它通常不转发 SIGTERM，导致 `docker stop` 要等满 10 秒宽限期才被 SIGKILL。**用 exec 形式的 JSON 数组**，或者引入 `tini`/`dumb-init` 这类 init 进程。
3. **数据丢失**。容器可写层随容器删除而消失。数据库数据、上传文件、日志等必须放卷或绑定挂载。
4. **挂载路径覆盖**。`-v /host:/app` 时，如果镜像里 `/app` 原本有内容，会被宿主机目录**遮蔽**（不是合并）。宿主机目录不存在时 Docker 会自动创建（以 root 身份），可能造成权限问题。
5. **权限与 UID 不一致**。容器内进程以 root 运行，写到绑定挂载目录的文件在宿主机上也是 root 所有，其他用户改不了。解决：`-u $(id -u):$(id -g)` 指定用户，或在 Dockerfile 里创建对应 UID 的用户，或用命名卷。
6. **端口冲突**。`Bind for 0.0.0.0:80 failed: port is already allocated` 说明宿主机端口被占用（可能是另一个容器，也可能是宿主机服务）。用 `docker ps` 查占用方，或改用随机端口 `-P`。
7. **磁盘空间暴涨**。可写层、悬空镜像、废弃卷都会堆积。`docker system df` 查看占用，`docker system prune`（加 `--volumes` 会连卷一起删，务必确认）清理。
8. **`latest` 的陷阱**。不同时间 `docker pull nginx` 可能拿到不同镜像。生产固定 tag 或 digest。
9. **Docker Socket 的安全风险**。`-v /var/run/docker.sock:/var/run/docker.sock` 等于把宿主机 root 权限交给容器（容器内可 `docker run --privileged -v /:/host` 接管宿主机）。只给可信容器用。
10. **资源不限制**。不加 `--memory`/`--cpus`，某个容器内存泄漏可能把宿主机 OOM 拖垮。生产环境务必加限制，并设置 `--restart` 策略。
11. **镜像里的时区与编码**。默认 UTC，容器内 `date` 与宿主机差 8 小时；中文日志乱码多为 locale 问题。用 `ENV TZ=Asia/Shanghai`（需基础镜像有时区数据）或挂载 `/etc/localtime` 解决。
12. **Docker 不是虚拟机**。容器里没有 systemd、没有完整的 init 体系、不适合在里面跑多个不相关进程。一个容器一个主进程，是最省心的用法。

## 五、小结

- **镜像 = 分层的只读模板，容器 = 镜像 + 可写层，仓库 = 镜像的分发中心**。
- 分层的意义在于复用与缓存；代价是写时复制和「删除不释放空间」。
- 隔离靠 **Namespace**（看得见什么），限额靠 **Cgroups**（能用多少），底层文件系统靠 **OverlayFS**。
- 架构上 CLI → dockerd → containerd → runc 分层协作，容器由 runc 按 OCI 规范真正创建。
- 持久化用 **Volume（推荐）/ Bind Mount / tmpfs**；多容器互通用**自定义桥接网络 + 容器名 DNS**，不要用 `--link`。
- 实战中记住三件事：**主进程退出即容器退出**、**数据不放卷就会丢**、**生产配置必须固定 tag 并限制资源**。

## 相关笔记

- [docker run转 docker-compose](docker-run-to-docker-compose.md)
- [docker 安装(linux)](docker-install-linux.md)
- [docker 执行容器内命令](docker-exec-in-container.md)
- [docker 装 sonar](docker-install-sonar.md)
- [docker-compose 安装](docker-compose-install.md)
