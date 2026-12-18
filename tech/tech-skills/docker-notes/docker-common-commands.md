---
title: Docker常用命令
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker常用命令

> **一句话**：日常 Docker 操作只有两条主线——「拿到镜像」（pull / load）和「让镜像跑起来」（run），其余命令都是围绕这两条的查看、调试与清理。

Docker常用命令

## 一、背景与是什么

Docker 把「应用 + 依赖」打包成镜像（Image），镜像运行起来就是容器（Container）。日常操作基本围绕两件事展开：**拿到镜像**（从仓库拉、或从文件导入）和**让镜像跑起来**（`docker run`）。在离线环境、内网隔离机房、或者需要把某个特定版本的镜像原样搬给同事时，就离不开「导出 / 导入」这对命令。

原笔记记录的四组命令正好构成一条完整的镜像搬运链：

```text
pull  →  save（导出成 tar）  →  传输  →  load（导入）  →  run
```

本篇按这条链展开，同时补齐容器与镜像管理中最常用的命令。**注意命令语法细节在不同 Docker 版本上可能略有差异，涉及版本敏感选项时以具体版本为准。**

## 二、核心概念与原理

### 1. 镜像、层、容器

- **镜像**：只读的分层文件系统快照，由一个 manifest（清单）加若干 layer（层）组成。每层有唯一的 SHA256 摘要。
- **容器**：镜像加上一层可写层（container layer），再加上一套隔离的进程、命名空间与资源限制。容器删除时，可写层随之销毁。
- **联合文件系统（UnionFS，Linux 上通常是 overlay2）**：把多层叠成一个统一视图，靠写时复制（copy-on-write）实现「镜像只读、容器可写」。

```text
容器看到的统一视图（overlay2 合并后）
┌───────────────────────────────────────────────────────────┐
│  容器可写层  container layer（每个容器独有，删除容器即销毁） │
│   └── 写文件时：先从下层 copy-up 到这里，再修改            │
├───────────────────────────────────────────────────────────┤
│  镜像层 L3  只读   COPY . /app/        （业务代码）         │
├───────────────────────────────────────────────────────────┤
│  镜像层 L2  只读   RUN pip install -r requirements.txt     │
├───────────────────────────────────────────────────────────┤
│  镜像层 L1  只读   RUN apt-get install python3            │
├───────────────────────────────────────────────────────────┤
│  镜像层 L0  只读   FROM ubuntu:22.04  （基础层）           │
└───────────────────────────────────────────────────────────┘
        ▲ 每层一个 SHA256 摘要；层可被多个镜像共享
        │ 构建时：指令与输入不变 → 该层及其之前的层命中缓存
        │ 某一层失效 → 它之后的所有层全部重建

为什么 save 的 tar 里是「一层一个目录」：
  manifest.json    镜像名/tag 与层顺序
  repositories     repository:tag → image id 的映射
  <layerid>/VERSION、json、layer.tar   每层的配置与内容
  → load 能据此恢复元数据，import 不能
```

图解说明：

- 容器 = 镜像层（只读，共享）+ 一层可写层（容器独有）。这解释了为什么 `docker commit`、删容器、清理镜像的行为各不相同。
- 写时复制让「镜像共享、容器隔离」成立：多个容器共用同一份只读层，只有被改动的文件才会被复制到各自的写层。
- 分层也是构建缓存与 `Layer already exists` 增量传输的基础——层相同就跳过，这是第二次构建/推送快得多的原因。

### 2. 为什么 save / load 要配对使用

Docker 有两套容易混淆的导入导出命令：

| 命令 | 作用对象 | 是否保留元数据 | 典型用途 |
| --- | --- | --- | --- |
| `docker save` / `docker load` | **镜像** | 保留全部层与 tag、repository 信息 | 离线分发、跨机房搬运 |
| `docker export` / `docker import` | **容器** | **不保留**历史层、CMD、ENV 等元数据 | 制作精简的「快照」基础镜像 |

所以搬运镜像必须用 `save`/`load`。用 `docker export` 导出的 tar 再 `docker import` 进来，会得到一个没有启动命令、没有环境变量的单层镜像，除非显式用 `--change` 补上。

```mermaid
flowchart LR
    A[要搬运一个镜像到离线机器] --> B{要保留什么?}
    B -->|完整镜像<br/>含层历史/tag/CMD/ENV| C[docker save]
    B -->|只要运行时的文件系统快照| D[docker export]
    C --> C1[tar: manifest.json + repositories<br/>+ 每层一个目录]
    D --> D1[tar: 单个根文件系统<br/>无 manifest 无历史]
    C1 --> E[传输 scp / rsync -P / U 盘]
    D1 --> E
    E --> F[docker load]
    E --> G[docker import]
    F --> H[得到原样的 name:tag<br/>无需重新 tag]
    G --> I[得到单层 <none> 镜像<br/>无 CMD / ENV / EXPOSE]
    H --> J[docker run 直接可用]
    I --> K[必须 --change 补 CMD/ENV<br/>否则起不来]
```

图解说明：

- 判据只有一个：**是否需要保留镜像元数据**。只要是要「原样搬过去直接跑」，就必须用 `save`/`load`。
- `load` 之后不需要重新 `docker tag`，因为 `repositories` 文件里记录了 repository:tag 映射。
- `export`/`import` 的用途是「把某个容器的当前状态压成一张扁平快照」，适合做精简基础镜像，不适合做镜像分发。

### 3. 镜像名与标签

```text
[registry[:port]/][namespace/]repository[:tag][@sha256:digest]
```

`yandex/clickhouse-server:20.8.18.32` 里，`yandex` 是 Docker Hub 上的命名空间，`clickhouse-server` 是仓库名，`20.8.18.32` 是 tag。tag 是**可变指针**，同一个 tag 可以被重新推成不同内容；需要严格一致性时用 `@sha256:` 摘要。

## 三、详细用法

```mermaid
mindmap
  root((docker 命令))
    镜像
      pull 拉取
      images 列表
      image inspect 元数据
      history 层历史
      tag 打标签
      rmi 删除
      image prune 清悬空
      save / load 离线搬运
      build 构建
      commit 容器固化成镜像
    容器
      run 创建并启动
      ps 列表
      start / stop / restart
      kill / pause / unpause
      exec 进入执行
      attach 附着主进程
      cp 拷文件
      diff 查看改动
      rm 删除
      container prune 清理
    日志与观测
      logs -f --tail
      logs --since --until
      logs -t 时间戳
      stats 实时资源
      top 容器内进程
      events 事件流
      inspect --format 取字段
    网络
      network ls
      network create
      network connect / disconnect
      network inspect
      -p 端口映射
      --network 指定网络
      --link 旧式互联
    卷
      volume ls
      volume create
      volume inspect 查宿主机路径
      volume prune 清理
      -v 目录挂载
      -v 命名卷
    清理与空间
      system df 占用总览
      system prune
      system prune -a
      builder prune 构建缓存
    编排
      compose up -d
      compose ps / logs
      compose exec
      compose stop / down
      compose config

```

图解说明：

- 按「对象」分类记最省脑力：镜像、容器、网络、卷、日志、清理、编排，每类内部命令都是同一族动词（ls / inspect / create / rm / prune）。
- 排查线上问题时最常用的三组是「容器 + 日志与观测 + 清理」；做离线交付时最常用「镜像」那一族。
- `inspect --format` 是被低估的命令：它能从庞大的 JSON 里精确取一个字段，脚本里替代 grep 更可靠。

### 1. 拉取镜像

### 1. 拉取镜像

原笔记记录：

```bash
docker pull yandex/clickhouse-server:20.8.18.32
docker pull yandex/clickhouse-client:21.2.10.48
```

`docker pull` 的完整语法是 `docker pull [选项] NAME[:TAG|@DIGEST]`。常用写法：

```bash
docker pull redis                       # 不写 tag 等于 :latest
docker pull redis:7.2                   # 指定 tag
docker pull myregistry:5000/team/app:1  # 私有仓库
docker pull -a myregistry:5000/team/app # 拉取该仓库全部 tag
docker pull --platform linux/amd64 redis:7.2   # 跨架构机器上指定平台
```

输出形如：

```text
20.8.18.32: Pulling from yandex/clickhouse-server
a2abf6c4d29d: Pull complete
e0c9f1d1a5b8: Pull complete
Digest: sha256:6b1e3f...c2a
Status: Downloaded newer image for yandex/clickhouse-server:20.8.18.32
docker.io/yandex/clickhouse-server:20.8.18.32
```

解读：

- 每行是一个层 ID 加状态（`Pulling fs layer` / `Downloading` / `Extracting` / `Pull complete` / `Already exists`）。
- `Digest` 是 manifest 的摘要，可用于校验与复现。
- 最后一行回显带完整 registry 前缀的规范名，**docker.io 就是 Docker Hub**——即使你写的是 `yandex/...`。
- `Already exists` 表示本地已有该层，命中层缓存，秒完成。

可以先按摘要拉取再做校验：

```bash
docker pull yandex/clickhouse-server@sha256:6b1e3f...c2a
```

### 2. 导出镜像（save）

原笔记记录：

```bash
docker save > clickhouse-server.tar yandex/clickhouse-server:20.8.18.32
docker save > clickhouse-client.tar yandex/clickhouse-client:21.2.10.48
```

这里用的是 shell 重定向把 tar 流写进文件。`-o` 写法等价且更清晰（推荐）：

```bash
docker save -o clickhouse-server.tar yandex/clickhouse-server:20.8.18.32
docker save -o clickhouse-client.tar yandex/clickhouse-client:21.2.10.48
```

要点：

- **一次可以导出多个镜像到一个 tar**：
  ```bash
  docker save -o clickhouse-all.tar yandex/clickhouse-server:20.8.18.32 yandex/clickhouse-client:21.2.10.48
  ```
  `load` 时会一并恢复，适合一次打包一组关联镜像。
- **重定向写法有坑**：如果镜像名写错或本地不存在，shell 已经把 `clickhouse-server.tar` 创建（截断）成空文件了，之后还要手动清理。`-o` 则是命令成功才写文件。
- **不要把 `>` 写在中间**：`docker save yandex/clickhouse-server:20.8.18.32 > clickhouse-server.tar` 同样可以工作（重定向位置由 shell 解析），但可读性差。
- tar 里是 **未压缩** 的层数据，体积约等于各层压缩包之和。用 `gzip` / `zstd` 压一下能显著减小传输体积：
  ```bash
  docker save yandex/clickhouse-server:20.8.18.32 | gzip -c > clickhouse-server.tar.gz
  ```
  注意 `load` 时管道要对应解压（见下）。

### 3. 导入镜像（load）

原笔记记录：

```bash
docker load < clickhouse-server.tar
docker load < clickhouse-client.tar
```

等价且更推荐 `-i`：

```bash
docker load -i clickhouse-server.tar
docker load -i clickhouse-client.tar
```

压缩包的导入：

```bash
gunzip -c clickhouse-server.tar.gz | docker load
# 或
zstd -dc clickhouse-server.tar.zst | docker load
```

输出形如：

```text
Loaded image: yandex/clickhouse-server:20.8.18.32
```

`load` 会把镜像**连同原来的 repository 名和 tag 一起恢复**，所以导入后不需要重新 `docker tag`。如果导出的是未打 tag 的镜像，输出会是 `Loaded image ID: sha256:...`，需要自己补标签：

```bash
docker tag sha256:abc123... myapp:1.0
```

`load` 的几个特性：

- **幂等**：重复 load 同一个 tar 不会报错，已有层会跳过（输出里表现为 `Loading layer` 很快结束）。
- **不会覆盖已有 tag 的指向**：如果本地同名 tag 已存在且指向别的镜像，load 后会出现名字冲突，此时需自行决定保留哪个。
- **是 `load` 而不是 `import`**：`docker import clickhouse-server.tar` 会把 tar 当作根文件系统，丢光元数据，几乎肯定不是你要的。

### 4. 运行容器（run）

原笔记记录：

```bash
docker run -it ubuntu:22.04 /bin/bash
```

逐个参数解释：

| 参数 | 含义 |
| --- | --- |
| `-i`（`--interactive`） | 保持标准输入打开，即使没有 attach |
| `-t`（`--tty`） | 分配一个伪终端（pseudo-TTY） |
| `ubuntu:22.04` | 镜像名，本地没有会自动去 pull |
| `/bin/bash` | 覆盖镜像默认的 `CMD`，以 bash 作为容器主进程 |

`-it` 合起来就是「交互式终端会话」，进去之后退出即容器停止。如果想让容器后台常驻，用 `-d`：

```bash
docker run -d --name myapp -p 8080:8080 myapp:1.0
```

`run` 最常用的选项：

```bash
docker run -d \
  --name myapp \                 # 容器名，不写则随机生成
  --restart unless-stopped \     # 退出后自动重启（no / on-failure / always / unless-stopped）
  -p 8080:8080 \                 # 端口映射 宿主机:容器
  -v /data/app:/app \            # 目录挂载
  -v app-data:/var/lib/app \     # 命名卷
  -e TZ=Asia/Shanghai \          # 环境变量
  --env-file /path/.env \        # 环境变量文件
  --network mynet \              # 指定网络
  --memory 2g --cpus 2 \         # 资源限制
  --user 1000:1000 \             # 运行身份
  --rm \                         # 退出后自动删除容器
  myapp:1.0 \
  --config /app/prod.yaml        # 结尾的参数原样传给容器内进程
```

关键理解：**`docker run` 后面跟的两类参数是分开的**——镜像名之前的是 Docker 选项，镜像名之后的是要传给容器内入口进程的参数。

交互式容器里的输出通常是这样：

```bash
$ docker run -it ubuntu:22.04 /bin/bash
Unable to find image 'ubuntu:22.04' locally
22.04: Pulling from library/ubuntu
Digest: sha256:...
Status: Downloaded newer image for ubuntu:22.04
root@6f3a2b1c9d8e:/#
```

`root@<容器ID>:/#` 提示符说明已经进入容器（默认用户是 root，主机名是容器 ID）。在容器里可以用 `cat /etc/os-release` 确认发行版，用 `exit` 或 `Ctrl+D` 退出，容器随之停止。

### 5. 查看镜像与容器

```bash
docker images                      # 列出本地镜像
docker images -a                   # 含中间层
docker images --digests            # 显示摘要
docker images --filter "dangling=true"   # 悬空镜像（<none>:<none>）
docker image inspect myapp:1.0      # 镜像完整元数据（JSON）
docker history myapp:1.0            # 逐层构建历史

docker ps                          # 运行中的容器
docker ps -a                       # 含已停止
docker ps -a --filter "status=exited"
docker container inspect myapp     # 容器完整元数据
docker stats                       # 实时资源占用
docker top myapp                   # 容器内进程
```

`docker images` 输出示例：

```text
REPOSITORY               TAG          IMAGE ID       CREATED        SIZE
yandex/clickhouse-server 20.8.18.32   9c2b7f1d3a55   3 months ago   1.09GB
yandex/clickhouse-client 21.2.10.48   4e1a6d8b2c07   2 months ago   382MB
ubuntu                   22.04        58db3edaf2be   4 weeks ago    77.8MB
```

### 6. 容器生命周期与调试

```mermaid
stateDiagram-v2
    [*] --> Created: docker run / create
    Created --> Running: 启动主进程
    Running --> Paused: docker pause
    Paused --> Running: docker unpause
    Running --> Exited: 主进程结束 / docker stop
    Running --> Exited: docker kill（SIGKILL）
    Running --> Dead: 运行时被强制破坏
    Exited --> Running: docker start
    Exited --> [*]: docker rm
    Created --> [*]: docker rm
    Dead --> [*]: docker rm -f
    note right of Created
        容器对象已建好、进程还没跑
        排查 runtime 报错时常见此状态
    end note
    note right of Exited
        可写层仍在磁盘上占空间
        需 docker rm / container prune
    end note
```

图解说明：

- `docker stop` 发 SIGTERM、超时后 SIGKILL；`docker kill` 直接 SIGKILL——两者进入的都是 `Exited`，但前者给了进程优雅退出的机会。
- `Exited` 的容器**仍然占磁盘**（可写层），这是「磁盘莫名被占满」的常见原因，要用 `docker container prune` 清。
- `Created` 状态意味着镜像与容器记录都正常、但进程从未启动成功——本知识库里「OCI runtime create failed」那类报错就落在这个状态。

```bash
docker stop myapp        # SIGTERM，超时后 SIGKILL
docker start myapp
docker restart myapp
docker kill myapp        # 直接 SIGKILL
docker pause / unpause myapp

docker exec -it myapp /bin/bash      # 进入正在运行的容器
docker exec -u root myapp whoami     # 以指定用户执行单条命令
docker attach myapp                  # 附着到主进程（Ctrl+P Ctrl+Q 脱离，Ctrl+C 会终止容器）
docker logs -f --tail 200 myapp      # 跟随日志
docker cp myapp:/etc/app/conf.yaml ./conf.yaml   # 容器 ↔ 宿主机拷文件
docker diff myapp                    # 相对镜像的改动
docker commit myapp myapp:snapshot   # 把当前容器固化成新镜像
docker rm myapp                     # 删除已停止容器
docker rm -f myapp                  # 强制删除（先 stop 再删）
docker container prune              # 清理所有已停止容器
```

### 7. 清理

```bash
docker system df            # 空间占用总览
docker system prune         # 清理停止的容器、未用网络、悬空镜像、构建缓存
docker system prune -a      # 连未被容器引用的镜像一起清（谨慎）
docker image prune          # 只清悬空镜像
docker image rm myapp:1.0   # 删指定镜像
```

**`-a` 会删掉所有当前没有容器使用的镜像**，在需要保留离线 tar 对应镜像的机器上要格外小心。

### 8. 补齐原笔记里的 ClickHouse 组合用法

两个镜像通常配成一对：server 提供服务端，client 用于命令行连接。导入后的典型启动方式：

```bash
# 服务端：后台运行，映射 HTTP 8123 与原生 9000 端口
docker run -d --name ch-server \
  -p 8123:8123 -p 9000:9000 \
  yandex/clickhouse-server:20.8.18.32

# 客户端：连到服务端容器（同一网络或用 --link / 容器 IP）
docker run -it --rm \
  --link ch-server:ch-server \
  yandex/clickhouse-client:21.2.10.48 \
  --host ch-server
```

输出（客户端）：

```text
ClickHouse client version 21.2.10.48 (official build).
Connecting to ch-server:9000 as user default.
Connected to ClickHouse server version 20.8.18.32 revision 54440.

ch-server :)
```

**版本注意**：`yandex/*` 这个命名空间是 ClickHouse 官方的旧命名（当时尚未改名），较新的官方镜像叫 `clickhouse/clickhouse-server`，配置方式与默认用户也有变化。`20.8.18.32`、`21.2.10.48` 这些版本号是 2021 年前后的老版本，是否仍可用、以及参数是否一致，**以具体版本与官方文档为准**。本笔记保留原命令不改动。

## 四、典型示例：一次完整的离线镜像搬运

**场景**：机器 A 能上网，机器 B 处于隔离内网，需要在 B 上跑 ClickHouse。

```mermaid
sequenceDiagram
    participant A as 机器 A（有网）
    participant R as Registry（Hub）
    participant F as 传输通道
    participant B as 机器 B（离线）
    A->>R: docker pull yandex/clickhouse-server:20.8.18.32
    R-->>A: 分层下载，Already exists 的层秒完成
    A->>A: docker images | grep clickhouse 确认
    A->>A: docker save -o clickhouse-server.tar <镜像>
    Note over A: tar 含 manifest.json + repositories + 各层目录
    A->>F: scp / rsync -P（支持断点续传）
    F->>B: 落地 /opt/images/
    Note over B: 两端比对 md5sum / sha256sum 防截断
    B->>B: docker load -i clickhouse-server.tar
    B-->>B: Loaded image: yandex/clickhouse-server:20.8.18.32
    Note over B: repository:tag 一并恢复，无需 docker tag
    B->>B: docker run -d --name ch-server -p 8123:8123 -p 9000:9000
    B->>B: docker exec -it ch-server clickhouse-client --query "SELECT version()"
    B-->>B: 20.8.18.32  ← 功能验证通过
```

图解说明：

- 整条链的关键证据有三个：`Loaded image: name:tag`（元数据恢复）、两端 IMAGE ID 一致（内容一致）、`SELECT version()` 返回预期版本（功能可用）。
- 大镜像建议用 `rsync -P` 而不是 `scp`：中途断网后能续传，避免重传 1G+ 的 tar。
- 若 `load` 时报 `unexpected EOF`，几乎都是传输截断，先用 `md5sum`/`sha256sum` 比对两端再重传。

```bash
# ===== 机器 A（有网） =====
$ docker pull yandex/clickhouse-server:20.8.18.32
20.8.18.32: Pulling from yandex/clickhouse-server
...
Status: Downloaded newer image for yandex/clickhouse-server:20.8.18.32

$ docker pull yandex/clickhouse-client:21.2.10.48
...
Status: Downloaded newer image for yandex/clickhouse-client:21.2.10.48

# 确认本地已有
$ docker images | grep clickhouse
yandex/clickhouse-server  20.8.18.32  9c2b7f1d3a55  3 months ago  1.09GB
yandex/clickhouse-client  21.2.10.48  4e1a6d8b2c07  2 months ago  382MB

# 导出
$ docker save > clickhouse-server.tar yandex/clickhouse-server:20.8.18.32
$ docker save > clickhouse-client.tar yandex/clickhouse-client:21.2.10.48

# 查看体积与内容（save 产物是 tar 归档，可以直接看结构）
$ ls -lh *.tar
-rw-r--r-- 1 root root 1.1G Dec 14 10:12 clickhouse-server.tar
-rw-r--r-- 1 root root 374M Dec 14 10:14 clickhouse-client.tar

$ tar -tf clickhouse-server.tar | head -5
manifest.json
repositories
9c2b7f1d3a55.../VERSION
9c2b7f1d3a55.../json
9c2b7f1d3a55.../layer.tar

# 传输（示例：scp）
$ scp clickhouse-server.tar clickhouse-client.tar user@machine-b:/opt/images/

# ===== 机器 B（离线） =====
$ cd /opt/images
$ docker load < clickhouse-server.tar
Loaded image: yandex/clickhouse-server:20.8.18.32
$ docker load < clickhouse-client.tar
Loaded image: yandex/clickhouse-client:21.2.10.48

$ docker images | grep clickhouse
yandex/clickhouse-server  20.8.18.32  9c2b7f1d3a55  3 months ago  1.09GB
yandex/clickhouse-client  21.2.10.48  4e1a6d8b2c07  2 months ago  382MB

# 运行验证
$ docker run -d --name ch-server -p 8123:8123 -p 9000:9000 \
    yandex/clickhouse-server:20.8.18.32
7a1c9e2f4b6d8a0c3e5f7091b2d4c6e8a0f1b3d5c7e9f0a2b4c6d8e0f1a3b5c7d

$ docker ps
CONTAINER ID   IMAGE                                 COMMAND                  STATUS         PORTS
7a1c9e2f4b6d   yandex/clickhouse-server:20.8.18.32   "/entrypoint.sh"         Up 2 seconds   0.0.0.0:8123->8123/tcp, 0.0.0.0:9000->9000/tcp

$ docker exec -it ch-server clickhouse-client --query "SELECT version()"
20.8.18.32
```

**输出说明**：

- `Loaded image: ...` 一行确认镜像名和 tag 已被完整还原，不需要再 `docker tag`。
- `tar -tf` 里的 `manifest.json`、`repositories` 记录了镜像名与 tag；每层一个目录，内含 `VERSION`、`json`（层配置）和 `layer.tar`（层内容）。这解释了为什么 `load` 能恢复元数据而 `import` 不能。
- 两边 `docker images` 的 **IMAGE ID 完全一致**（`9c2b7f1d3a55`），这是内容一致性的可靠证据。
- 最后 `SELECT version()` 返回版本号，说明容器已正常工作。

## 五、常见问题与注意事项

**1. `docker save` 时镜像名写错，产生 0 字节 tar**

用重定向写法时，shell 会先创建文件。规避方式：改用 `-o`；或写完后 `ls -lh` 确认体积不为 0。

**2. `open /var/lib/docker/tmp/docker-import-xxx: no such file or directory` / `unexpected EOF`**

tar 文件没传完或被截断。校验两端文件大小与校验和：

```bash
md5sum clickhouse-server.tar        # 两端比对
sha256sum clickhouse-server.tar
```

大文件建议用 `rsync -P` 断点续传而不是 `scp`。

**3. `invalid reference format`**

镜像名里有非法字符，常见是把 tar 路径当成了镜像名，例如 `docker load < clickhouse-server.tar` 写成了 `docker load clickhouse-server.tar`。`load` 只能接 `-i` 或标准输入，**不接受位置参数**。

**4. `docker load` 输出 `Loaded image ID: sha256:...` 而非 `Loaded image: name:tag`**

导出时该镜像没有 repository:tag（是 `<none>:<none>`）。需要手动补标签：

```bash
docker tag sha256:abc123 myapp:1.0
```

**5. `Cannot connect to the Docker daemon at unix:///var/run/docker.sock`**

守护进程没起，或当前用户没权限：

```bash
sudo systemctl status docker
sudo systemctl start docker
sudo usermod -aG docker $USER && newgrp docker   # 重新登录生效
```

**6. 磁盘空间突然被占满**

`docker system df` 看一下是镜像、容器、卷还是构建缓存在吃空间。注意**已停止容器的可写层仍然占磁盘**，要用 `docker container prune` 清；命名卷（volume）不会被 `docker system prune` 清理，需要 `docker volume prune`（会丢数据，确认后再做）。

```text
docker system df 看到的五类空间，以及各自该用哪条命令清

┌──────────────┬────────────────────────────┬──────────────────────────────┐
│ 类别         │ 是什么                      │ 清理命令                      │
├──────────────┼────────────────────────────┼──────────────────────────────┤
│ Images       │ 镜像层（可被多镜像共享）     │ docker image prune（悬空）     │
│              │                             │ docker system prune -a（全部） │
├──────────────┼────────────────────────────┼──────────────────────────────┤
│ Containers   │ 已停止容器的可写层          │ docker container prune        │
├──────────────┼────────────────────────────┼──────────────────────────────┤
│ Local Volumes│ 命名卷（数据！）            │ docker volume prune ⚠ 会丢数据 │
├──────────────┼────────────────────────────┼──────────────────────────────┤
│ Build Cache  │ 构建中间层缓存               │ docker builder prune          │
├──────────────┼────────────────────────────┼──────────────────────────────┤
│ 容器日志      │ json-file 驱动无限增长       │ daemon.json 配 max-size/max-file│
└──────────────┴────────────────────────────┴──────────────────────────────┘

  ⚠ 三条命令的破坏性完全不同：
     container prune / image prune / builder prune  → 只删无引用对象，安全
     system prune -a                               → 删所有未被容器使用的镜像（离线机器慎用）
     volume prune                                  → 删数据卷，数据不可恢复
```

图解说明：

- 排查顺序建议：先 `docker system df` 看哪一类最大，再决定用哪条 prune；直接 `system prune -a` 容易误删离线留存的镜像。
- 最容易被忽略的是**容器日志**：它不在 `system df` 的醒目位置，却能无限增长撑爆磁盘，必须在 `daemon.json` 里配轮转。
- 命名卷是唯一「删了会丢数据」的一类，脚本里写 `volume prune` 前务必确认这些卷确实不再需要。

**7. 镜像架构不匹配**

在 ARM 机器（Apple Silicon、鲲鹏、树莓派）上跑 amd64 镜像会报 `exec format error`。用 `--platform` 指定平台，或使用多架构镜像。

**8. 容器一启动就退出**

`docker run -d` 后立刻 `Exited (0)`，通常是主进程执行完就结束了（比如镜像 CMD 是 `echo`）。用 `docker logs <name>` 看输出；需要常驻时确保进程是前台运行（不要用 `service nginx start` 这类会自己 fork 退出的方式）。

**9. 端口映射不生效**

`-p 8080:8080` 是「宿主机端口:容器端口」，顺序别写反。另外容器内服务必须监听 `0.0.0.0` 而不是 `127.0.0.1`，否则宿主机访问不到。

**10. 进入容器后缺少工具**

精简镜像（如 alpine、distroless）里没有 `bash`、`curl`、`vim`。可用：

```bash
docker exec -it myapp sh                 # alpine 用 sh
docker debug myapp                       # 新版 Docker 提供的调试命令（以具体版本为准）
```

**11. 别用 `docker commit` 替代 Dockerfile**

`commit` 出来的镜像没有构建记录、无法复现，排查问题时无从下手。正式环境应写 Dockerfile 并用 `docker build` 构建。

## 六、延伸：构建、编排与镜像分层

### 1. `docker build` 与镜像分层缓存

镜像不是凭空来的，通常由 Dockerfile 构建。理解分层缓存能解释「为什么第二次构建快得多」：

```bash
docker build -t myapp:1.0 .
docker build -t myapp:1.0 -f docker/Dockerfile.prod .   # 指定 Dockerfile
docker build --no-cache -t myapp:1.0 .                  # 跳过缓存，全量重建
docker build --build-arg VERSION=1.2.0 -t myapp:1.2.0 .  # 传构建参数
docker build --platform linux/amd64 -t myapp:1.0 .       # 指定目标平台
```

Dockerfile 的每条指令生成一层，**缓存按层命中**：某一层的指令文本和输入（`COPY` 的文件内容、`ARG` 的值）都没变，就复用该层及其之前的所有层；一旦某层失效，其后的所有层都要重建。因此实践中有一条经典准则：**把变化最频繁的步骤放在最后**。

```dockerfile
FROM ubuntu:22.04

# 1) 先装依赖（很少变化，缓存命中率高）
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 python3-pip && rm -rf /var/lib/apt/lists/*

# 2) 再装第三方包（依赖清单变化时失效）
COPY requirements.txt /app/
RUN pip3 install --no-cache-dir -r /app/requirements.txt

# 3) 最后拷业务代码（每次提交都变，只重建这一层）
COPY . /app/
WORKDIR /app
CMD ["python3", "main.py"]
```

如果把 `COPY . /app/` 放到 `pip install` 之前，那么改一行业务代码就会让依赖层全部失效，构建时间成倍增长。

与分层相关的两个命令：

```bash
docker history myapp:1.0        # 看每层是由哪条指令产生的、多大
docker images --filter "dangling=true"   # 找到 <none>:<none> 的悬空镜像
```

悬空镜像产生的原因是：某次构建覆盖了同名 tag，旧的那份镜像失去了所有 tag，但层还在磁盘上。用 `docker image prune` 清理。

### 2. Docker Compose：一次编排多个容器

当服务由「应用 + 数据库 + 缓存」这类多个容器组成时，逐条写 `docker run` 不现实。Compose 用一份 YAML 描述整组服务：

```yaml
# docker-compose.yml
services:
  app:
    image: myapp:1.0
    container_name: myapp
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - TZ=Asia/Shanghai
      - DB_HOST=db
    depends_on:
      - db
    volumes:
      - app-data:/var/lib/app

  db:
    image: postgres:15
    restart: unless-stopped
    environment:
      - POSTGRES_PASSWORD=change-me
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  app-data:
  db-data:
```

对应的常用命令：

```bash
docker-compose up -d              # 创建并后台启动
docker-compose ps                 # 查看本项目容器
docker-compose logs -f app        # 跟随某个服务日志
docker-compose exec app /bin/bash # 进入服务容器
docker-compose stop               # 停止但不删除
docker-compose down               # 停止并删除容器与网络（数据卷默认保留）
docker-compose down -v            # 连数据卷一起删（数据丢失，慎用）
docker-compose pull               # 拉取最新镜像
docker-compose up -d --force-recreate   # 强制重建容器
docker-compose config             # 校验并输出最终生效的配置
```

几条容易踩的点：

- **`depends_on` 只保证启动顺序，不保证依赖已就绪**。数据库容器进程起来了不代表可以接受连接，需要应用侧实现重试，或配合健康检查（`healthcheck` + `condition: service_healthy`）。
- **服务名就是容器间的主机名**。上面的配置里，`app` 可以直接用 `db:5432` 连数据库，无需写 IP。
- **`down` 默认不删数据卷**，这是安全的默认行为；但 `down -v` 会，脚本里别手滑。
- **数据卷是备份的边界**。`docker volume ls` 看有哪些卷，`docker volume inspect <名字>` 能看到它在宿主机的实际路径（通常在 `/var/lib/docker/volumes/` 下）。备份就是打包这个目录。

### 3. 日志与资源观测

排查线上问题时最常用的三组命令：

```bash
# 日志
docker logs myapp
docker logs -f --tail 200 myapp        # 跟随 + 只看最后 200 行
docker logs --since 10m myapp          # 最近 10 分钟
docker logs --until 2026-12-14T10:00:00 myapp
docker logs -t myapp                   # 带时间戳

# 资源
docker stats                           # 各容器实时 CPU/内存/网络/IO
docker stats --no-stream               # 只输出一次，便于脚本采集
docker inspect --format '{{.HostConfig.Memory}}' myapp   # 看内存限制

# 事件（排查「容器为什么自己重启了」特别有用）
docker events --since 10m --until 0s
```

关于日志还有一个常见的运维坑：容器日志默认用 JSON 文件驱动，**不加限制会一直涨到撑爆磁盘**。生产环境应在 `/etc/docker/daemon.json` 里配置轮转：

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
```

改完重启 Docker 生效；也可以用 `--log-opt max-size=100m --log-opt max-file=3` 给单个容器设置。日志量大时更推荐把日志直接打到标准输出由采集器（fluentd、vector 等）收集，容器内不落盘。

## 七、小结

原笔记的四组命令，是离线环境下搬运镜像的标准动作：

```bash
docker pull yandex/clickhouse-server:20.8.18.32            # 取
docker pull yandex/clickhouse-client:21.2.10.48
docker save > clickhouse-server.tar yandex/clickhouse-server:20.8.18.32   # 打包
docker save > clickhouse-client.tar yandex/clickhouse-client:21.2.10.48
docker load < clickhouse-server.tar                          # 还原
docker load < clickhouse-client.tar
docker run -it ubuntu:22.04 /bin/bash                        # 跑
```

三条需要记住的要点：

1. **`save`/`load` 面向镜像，`export`/`import` 面向容器**，前者保留元数据，后者不保留；搬运镜像永远用前者。
2. **`load` 之后不需要重新打标签**，repository 与 tag 会随 tar 一起恢复；IMAGE ID 前后一致是内容没变的证据。
3. **`docker run` 的参数分两段**，镜像名之前归 Docker，之后原样传给容器内进程；`-it` 用于交互、`-d` 用于后台。

## 相关笔记

- [docker run转 docker-compose](docker-run-to-docker-compose.md)
- [docker 基础概念](docker-basic-concepts.md)
- [docker 安装(linux)](docker-install-linux.md)
- [docker 执行容器内命令](docker-exec-in-container.md)
- [docker 装 sonar](docker-install-sonar.md)
