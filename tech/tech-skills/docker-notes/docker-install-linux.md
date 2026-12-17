---
title: Docker 安装（Linux）
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker 安装（Linux）

Docker 安装（Linux）

> **一句话**：装 Docker 就三步——装依赖、配镜像源、装 `docker-ce`，然后 `systemctl enable && start`；剩下的坑基本都在 `daemon.json` 的 JSON 语法和端口/挂载的方向上。

## 一、安装与配置

> 本篇基于 CentOS / RHEL 系（`yum` + `systemd`）记录，原始笔记用的是阿里云镜像源。若你的系统是 Ubuntu / Debian，包管理器与仓库配置不同（用 `apt` 与 `docker-ce` 的 Debian 源），安装思路一致，具体命令**以官方文档与系统版本为准**。

```mermaid
flowchart TD
    A[裸机 CentOS/RHEL] --> B[1 装依赖<br/>yum-utils + lvm2]
    B --> C[2 配阿里云镜像源<br/>yum-config-manager --add-repo]
    C --> C1[yum clean all<br/>yum makecache]
    C1 --> D[3 安装 docker-ce<br/>可 yum list --showduplicates 挑版本]
    D --> E[4 systemctl enable docker<br/>systemctl start docker]
    E --> F{验证}
    F --> F1[systemctl status docker]
    F --> F2[docker version / docker info]
    F --> F3[docker run --rm hello-world]
    F3 --> G[5 可选: 建 docker 组<br/>usermod -aG docker $USER]
    G --> H[6 可选: 写 /etc/docker/daemon.json<br/>镜像加速 + 日志轮转]
    H --> I[systemctl restart docker]
    I --> J[docker info 确认 Registry Mirrors]
```

图解说明：

- 前三步是「装软件」，第四步是「起服务」，第五、六步是「用得舒服」——只有前三步是必需的。
- `yum makecache` 不能省：加了新源不重建缓存，yum 仍然只会从旧源里找包。
- `hello-world` 是最省事的端到端验证：它同时验证了**镜像拉取**、**网络**、**容器创建运行**三件事。

### 1. 安装依赖包

```bash
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
```

三个包的作用：

- `yum-utils`：提供 `yum-config-manager`，用来添加/管理仓库源。
- `device-mapper-persistent-data` 与 `lvm2`：Device Mapper 存储驱动的依赖。早期 Docker 常用 devicemapper 存储驱动，现在主流是 OverlayFS，这两个包在部分版本里仍是官方安装步骤要求的依赖。

### 2. 设置阿里云镜像源

```bash
sudo yum-config-manager --add-repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```

国内直接访问 Docker 官方源（`download.docker.com`）常常很慢，用阿里云镜像源可以显著加快。添加后**重建 Yum 缓存**：

```bash
sudo yum clean all
sudo yum makecache
```

> 注意：镜像源地址会随服务商调整，若上述地址失效，请以阿里云镜像站当前公布的地址为准。

### 3. 安装 Docker-CE

```bash
sudo yum install docker-ce
```

补充说明：

- `docker-ce` 是社区版（Community Edition），免费；另有 `docker-ee` 企业版（现为 Mirantis 商业产品）。
- **建议指定版本安装**，避免不同机器装出不同版本：

```bash
# 查看可用版本
yum list docker-ce --showduplicates | sort -r

# 安装指定版本（版本串写法随 yum 版本略有差异，以下两种常见形式任选其一）
sudo yum install docker-ce-<VERSION_STRING>
# 或
sudo yum install docker-ce-<VERSION_STRING> docker-ce-cli-<VERSION_STRING> containerd.io
```

- 较新的 Docker Engine 会把 CLI 与 containerd 拆成独立包：`docker-ce`（引擎）、`docker-ce-cli`（客户端）、`containerd.io`（容器运行时）。只装 `docker-ce` 时 yum 会自动带上依赖。
- 若系统里已有旧版（`docker` 或 `docker-engine`），需先卸载，否则会冲突。

### 4. 启动 Docker-CE

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

`enable` 设置开机自启，`start` 立即启动。验证：

```bash
sudo systemctl status docker     # 看 Active: active (running)
docker version                   # 客户端与服务端版本
docker info                      # 引擎运行概况：存储驱动、容器数、镜像数等
```

跑一个测试容器确认网络与镜像拉取正常：

```bash
docker run --rm hello-world
```

预期输出包含 `Hello from Docker!` 以及一段说明文字，说明安装成功。

### 5. [可选] 为 Docker 建立用户组

docker 命令与 Docker 引擎通讯之间通过 UnixSocket，但是能够有权限访问 UnixSocket 的用户只有 root 和 docker 用户组的用户才能够进行访问，所以我们需要建立一个 docker 用户组，并且将需要访问 docker 的用户添加到这一个用户组当中来。

```text
客户端 → 守护进程 → 容器运行时 的调用链

  你的 shell
    │  docker ps / docker run ...
    ▼
  ┌─────────────┐   CLI 只负责发 HTTP 请求，不干实事
  │ docker CLI  │   （docker-ce-cli 包）
  └──────┬──────┘
         │  REST API over Unix Socket
         │  /var/run/docker.sock  ← 权限关键点
         │  只有 root 和 docker 组可读写
         ▼
  ┌─────────────┐   真正的「引擎」
  │   dockerd   │   读 /etc/docker/daemon.json
  │             │   管镜像/网络/卷/存储驱动
  └──────┬──────┘
         │  gRPC
         ▼
  ┌─────────────┐   真正拉起容器进程
  │ containerd  │  → shim → runc → 容器进程
  └─────────────┘
         │
         ▼
  ┌───────────────────────────────────────┐
  │ 容器：namespace 隔离 + cgroup 限资源   │
  │ 根文件系统 = 镜像层(只读) + 可写层      │
  └───────────────────────────────────────┘
```

图解说明：

- `docker` 命令只是**客户端**，它通过 `/var/run/docker.sock` 发 REST 请求；没有这个 socket 的访问权就等于没有 Docker 的使用权。
- `dockerd` 才是守护进程，读 `daemon.json` 的也是它——所以改配置必须 `systemctl restart docker`，改 shell 环境变量没用。
- 真正创建容器的是 containerd + runc（较新版本还会经过 shim），这就是为什么装 `docker-ce` 会顺带装 `containerd.io`。

#### （1）建立 Docker 用户组

```bash
sudo groupadd docker
```

某些发行版在安装 `docker-ce` 时会自动创建 `docker` 组，此时会提示 `group 'docker' already exists`，可以忽略。

#### （2）添加当前用户到 docker 组

```bash
sudo usermod -aG docker $USER
```

- `-a`（append）必须加，否则会把用户从其他组里**移出**。
- `-G docker` 指定附加组。
- `$USER` 是当前用户名，也可以直接写用户名。

改完组之后**必须重新登录**（注销再登录，或 `newgrp docker` 临时切换当前 shell 的组）才会生效。验证：

```bash
id -nG          # 输出里应包含 docker
docker ps       # 不加 sudo 也能正常执行
```

> 安全提示：`docker` 组等价于**无密码的 root**。因为能访问 Docker Socket 的人可以 `docker run -v /:/host --privileged` 挂载宿主机根目录并以 root 身份读写。生产服务器上不要随意把用户加进这个组。

### 6. 镜像加速配置

这里使用的是 阿里云提供的镜像加速 ，登录并且设置密码之后在左侧的 Docker Hub 镜像站点 可以找到专属加速器地址，复制下来。

然后执行以下命令：

```bash
vi /etc/docker/daemon.json
```

```json
{
  "registry-mirrors":["https://registry.docker-cn.com","http://hub-mirror.c.163.com"]
}
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

之后重新加载配置，并且重启 Docker 服务

```bash
systemctl daemon-reload
systemctl restart docker
```

要点说明：

- `/etc/docker/daemon.json` 是守护进程的配置文件，**默认不存在，需要手工创建**，目录 `/etc/docker` 一般随安装创建。
- **JSON 语法必须严格**：不能有注释、不能有尾逗号、键和字符串值都要双引号。写错会导致 `dockerd` 启动失败（`systemctl start docker` 报 `Job for docker.service failed`），用 `journalctl -u docker -n 50` 看具体报错。
- `registry-mirrors` 是**数组**，可以配置多个，按顺序尝试。上面两个地址是历史写法，**加速器地址的可用性会随时间变化**，建议换成你自己账号下的专属地址或当前可用的公共加速地址。
- 若文件已存在其他配置（例如 `data-root`、`log-opts`），要合并进同一个 JSON 对象，不能写两个文件或两个并列的 JSON。
- `daemon-reload` 只在**改了 systemd 单元文件**（如 `/etc/systemd/system/docker.service.d/*.conf`）时才需要；只改 `daemon.json` 时 `systemctl restart docker` 就够了。不过执行一次也无害，原始笔记里保留了两种写法。

验证加速是否生效：

```bash
docker info | grep -A 3 "Registry Mirrors"
```

### 7. 其他常见 daemon.json 配置（可选）

```json
{
  "registry-mirrors": ["<你的加速器地址>"],
  "data-root": "/data/docker",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 65536, "Soft": 65536 }
  }
}
```

- `data-root`：把 Docker 的镜像/容器/卷目录从 `/var/lib/docker` 挪到数据盘。**必须在有数据之前改**，已有数据需要手工迁移，否则启动后「镜像全没了」。
- `log-driver` + `log-opts`：**强烈建议配置**。默认 json-file 日志不轮转，容器跑久了日志能把磁盘写满。
- `storage-driver`：现代内核默认 `overlay2`，一般不需要显式指定。

## 二、配置 Docker 容器与镜像

### 1. 拉取镜像

拉取微软在 Docker 上的 aspnetcore 镜像:

```bash
docker pull microsoft/aspnetcore
```

之后执行以下命令查看是否拉取成功:

```bash
docker images
```

说明：`microsoft/aspnetcore` 是 .NET Core 早期（1.x/2.x 时代）的官方镜像，**现已不再维护**，官方镜像已迁移到 `mcr.microsoft.com/dotnet/*`（如 `mcr.microsoft.com/dotnet/aspnet`、`mcr.microsoft.com/dotnet/sdk`、`mcr.microsoft.com/dotnet/runtime`）。新项目请用 MCR 镜像；此处保留原笔记命令仅作记录。

`docker images` 输出示例：

```
REPOSITORY               TAG       IMAGE ID       CREATED       SIZE
microsoft/aspnetcore     latest    xxxxxxxxxxxx   3 years ago   1.2GB
```

各列含义：`REPOSITORY` 仓库名、`TAG` 标签、`IMAGE ID` 镜像 ID、`CREATED` 创建时间、`SIZE` 大小。

## 三、Docker 常用命令

### 1. 拉取镜像

```bash
docker pull
```

（单独执行会提示缺少参数，实际使用要跟镜像名，见第 8 条。）

### 2. 删除容器

```bash
docker rm <容器名 or ID>
```

只能删**已停止**的容器；运行中的需要 `docker rm -f <容器名 or ID>`，或先 `docker stop`。

### 3. 查看容器日志

```bash
docker logs -f <容器名 or ID>
```

`-f` 跟随输出（类似 `tail -f`）。其他常用参数：`--tail 100` 只看最后 100 行、`-t` 显示时间戳、`--since 10m` 只看最近 10 分钟。

### 4. 查看正在运行的容器

```bash
docker ps
docker ps -a # 为查看所有的容器，包括已经停止的。
```

### 5. 删除所有容器

```bash
docker rm $(docker ps -a -q)
```

`-q` 只输出容器 ID。注意：这条命令会删掉**所有已停止**的容器；`docker rm` 对运行中的容器会报错。更稳妥的写法：

```bash
docker container prune          # 只清理已停止的容器，有交互确认
docker rm -f $(docker ps -a -q) # 强制删除全部，包括运行中的（慎用）
```

### 6. 停止、启动、杀死指定容器

```bash
docker start <容器名 or ID> # 启动容器
docker stop <容器名 or ID> # 启动容器
docker kill <容器名 or ID> # 杀死容器
```

（原笔记中 `docker stop` 的注释误写为「启动容器」，应为「停止容器」。）

三者区别：

- `start`：启动一个已创建/已停止的容器，保留原配置与可写层。
- `stop`：先发 SIGTERM，等宽限期（默认 10 秒）后发 SIGKILL，属于**优雅停止**。
- `kill`：直接发 SIGKILL（或 `-s` 指定信号），进程没有机会做清理，属于**强制终止**。

```mermaid
stateDiagram-v2
    [*] --> Created: docker run / docker create
    Created --> Running: 进程启动成功
    Running --> Paused: docker pause
    Paused --> Running: docker unpause
    Running --> Exited: 进程自己退出 / docker stop
    Running --> Exited: docker kill（SIGKILL，无清理）
    Exited --> Running: docker start（保留可写层）
    Exited --> [*]: docker rm
    Created --> [*]: docker rm
    note right of Exited
        停止 ≠ 删除
        可写层还在，docker start 能原样拉起
        只有 docker rm 才真正销毁容器
    end note
```

图解说明：

- `Exited` 状态下容器**依然存在**，占着名字、端口和可写层；`docker ps -a` 能看到它，`docker start` 能原样恢复。
- `stop` 走 SIGTERM → 宽限期 → SIGKILL 的优雅路径，`kill` 直接 SIGKILL，数据库类容器用 `kill` 容易造成数据文件损坏。
- 忘记 `docker rm` 会让「已停止容器」越积越多，`docker container prune` 就是专门清这一类的。

### 7. 查看所有镜像

```bash
docker images
```

### 8. 拉取镜像

```bash
docker pull <镜像名:tag>
# 例如以下代码
docker pull sameersbn/redmine:latest
```

不写 tag 等价于 `:latest`。建议**始终显式写 tag**，避免「过半年重新拉取拿到的是另一个版本」。

### 9. 后台运行

```bash
docker run -d <Other Parameters>
# 例如
docker run -d -p 127.0.0.1:33301:22 centos6-ssh
```

`-d` 即 detached。示例里 `-p 127.0.0.1:33301:22` 表示把宿主机的 `33301` 端口映射到容器的 `22` 端口，并且**只监听回环地址**，局域网其他机器无法访问，比 `-p 33301:22` 更安全。

### 10. 暴露端口

```bash
# 一共有三种形式进行端口映射
docker -p ip:hostPort:containerPort # 映射指定地址的主机端口到容器端口
# 例如：docker -p 127.0.0.1:3306:3306 映射本机3306端口到容器的3306端口
docker -p ip::containerPort # 映射指定地址的任意可用端口到容器端口
# 例如：docker -p 127.0.0.1::3306 映射本机的随机可用端口到容器3306端口
docer -p hostPort:containerPort # 映射本机的指定端口到容器的指定端口
# 例如：docker -p 3306:3306 # 映射本机的3306端口到容器的3306端口
```

> 勘误：上面三条命令原文写的是 `docker -p ...` / `docer -p ...`，**正确的写法都要加 `run` 子命令**，即 `docker run -p ...`，且 `docer` 是拼写错误，命令必须以 `docker` 开头。

三种形式的语义对比：

| 写法 | 监听地址 | 宿主机端口 | 典型用途 |
| --- | --- | --- | --- |
| `-p ip:hostPort:containerPort` | 指定 IP | 指定 | 只对内/对外网精确控制 |
| `-p ip::containerPort` | 指定 IP | 随机（32768–60999 区间内可用端口） | 避免端口冲突 |
| `-p hostPort:containerPort` | 所有地址（0.0.0.0） | 指定 | 最常用 |

随机端口的查看方式：`docker ps` 的 `PORTS` 列会显示 `127.0.0.1:32768->3306/tcp`，或者用 `docker port <容器名>`。

另外还有 `-P`（大写）：把镜像 Dockerfile 里 `EXPOSE` 声明的所有端口随机映射到宿主机。

```text
端口映射的方向与监听范围（宿主机端口 : 容器端口）

  外部访问 ──►  宿主机            ──►  容器
               ┌───────────────┐      ┌──────────────┐
  局域网/公网   │ 0.0.0.0:3306  │─────►│ 3306 (mysql) │
  ───────────► │ (默认全网卡)   │      │              │
               └───────────────┘      └──────────────┘
   -p 3306:3306  ← 最常用，但对所有网卡开放

  仅本机        ┌───────────────┐      ┌──────────────┐
  ───────────► │127.0.0.1:33301│─────►│ 22   (sshd)  │
               │ (只听回环)     │      │              │
               └───────────────┘      └──────────────┘
   -p 127.0.0.1:33301:22  ← 局域网访问不到，更安全

  随机端口      ┌───────────────┐      ┌──────────────┐
  ───────────► │0.0.0.0:32768  │─────►│ 3306 (mysql) │
               │ (Docker 分配)  │      │              │
               └───────────────┘      └──────────────┘
   -p 127.0.0.1::3306 或 -P
   用 docker port <容器名> 或 docker ps 的 PORTS 列查看

  ⚠ 常见写反：-p 容器端口:宿主机端口 —— 左边永远是宿主机
```

图解说明：

- `-p` 的记忆口诀是**左边宿主机、右边容器**，写反了会导致「容器里能连、宿主机连不上」或者端口被占用。
- 不写 IP 默认监听 `0.0.0.0`（所有网卡），等于对整个网络开放；只给本机用就显式写 `127.0.0.1`。
- 随机端口不是随便挑，而是从内核的临时端口范围里取，`docker ps` 的 `PORTS` 列会显示成 `0.0.0.0:32768->3306/tcp`。

### 11. 映射数据卷

```bash
docker -v /home/data:/opt/data # 这里/home/data 指的是宿主机的目录地址，后者则是容器的目录地址
```

> 勘误：同样缺少 `run` 子命令，正确写法是 `docker run -v /home/data:/opt/data <镜像>`。

要点：

- **宿主机路径必须是绝对路径**，且必须**写在左边**（左边是宿主机，右边是容器）。写反了会把容器目录挂到宿主机上。
- 宿主机路径不存在时 Docker 会自动创建目录（属主 root）。
- 可以加访问模式：`:ro`（只读）、`:rw`（默认读写），例如 `-v /home/data:/opt/data:ro`。
- 被挂载的容器目录如果原本有内容，会被**遮蔽**而不是合并。
- 命名卷写法：`-v mydata:/opt/data`（不带 `/` 开头即视为卷名，需先 `docker volume create mydata` 或由 Docker 自动创建）。
- 更清晰的 `--mount` 长语法：

```bash
docker run -d --name web \
  --mount type=bind,source=/home/data,target=/opt/data,readonly \
  nginx:1.25
```

## 四、GUI 管理配置

这里推荐使用 Portainer 作为容器的 GUI 管理方案。

官方地址：https://portainer.io/install.html

安装命令：

```bash
docker volume create portainer_data
docker run -d -p 19000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data --restart=always portainer/portainer
```

访问你的 IP:9000 即可进入容器管理页面。

说明与注意事项：

1. **端口不一致**。命令里映射的是 `-p 19000:9000`，即宿主机 `19000` → 容器 `9000`，所以正确的访问地址是 `http://<宿主机IP>:19000`；原笔记写的「访问你的 IP:9000」对应的是不写端口映射、直接用 host 网络或端口一致的情况。按上面的命令，**应访问 19000**。
2. **挂载 Docker Socket 的风险**。`-v /var/run/docker.sock:/var/run/docker.sock` 让 Portainer 容器能直接调用 Docker API，等价于把宿主机 root 权限交给它。这是 Portainer 的工作方式决定的，但务必：
   - 只在可信内网暴露，**不要把端口直接映射到公网**；
   - 首次访问立即设置管理员密码；
   - 定期更新镜像。
3. **命名卷**。`portainer_data` 保存 Portainer 自己的数据库和配置，容器重建后数据仍在。
4. **`--restart=always`** 保证宿主机重启后 Portainer 自动拉起。
5. **镜像 tag**。`portainer/portainer` 不写 tag 即 `latest`，建议固定版本（**具体版本号以 Portainer 官方为准**）；新版 Portainer 分为 CE（社区版）与 BE（商业版），镜像名可能为 `portainer/portainer-ce`。
6. **防火墙**。若访问不了，检查宿主机防火墙（`firewall-cmd --add-port=19000/tcp --permanent && firewall-cmd --reload`）与云主机的安全组规则。

## 五、常见问题与注意事项

1. **`docker: command not found` / `Cannot connect to the Docker daemon`**。前者是 CLI 没装或 PATH 不对；后者是 `dockerd` 没启动或当前用户没权限。依次检查：`systemctl status docker`、`sudo systemctl start docker`、`id -nG` 看是否在 docker 组、是否已重新登录。
2. **拉镜像超时（`net/http: TLS handshake timeout`、`i/o timeout`）**。配置镜像加速器；必要时配置代理或换网络。
3. **`docker.service` 启动失败**。多半是 `/etc/docker/daemon.json` JSON 写错或 `data-root` 指向的目录无权限。用 `journalctl -u docker -n 100 --no-pager` 看日志。
4. **磁盘写满**。`docker system df` 查看占用；`docker system prune` 清理停止的容器、未使用的网络、悬空镜像（加 `-a` 连未引用镜像一起清，加 `--volumes` 连卷一起清，**清理卷前务必确认无重要数据**）。预防手段是配置日志轮转。
5. **内核版本过低**。Overlay2 存储驱动要求较新的内核（一般 3.10 以上，CentOS 7 建议升级内核）；内核太旧可能只能用 devicemapper，性能与稳定性较差。
6. **SELinux 干扰**。CentOS/RHEL 上绑定挂载可能出现 `Permission denied`。临时验证可 `setenforce 0`，正式方案是保持 SELinux 开启并给挂载加 `:z`/`:Z` 标签，例如 `-v /home/data:/opt/data:Z`。
7. **内核参数**。部分镜像（如 Elasticsearch、SonarQube）要求 `vm.max_map_count` 调大，否则启动即退出，详见本目录《Docker 装 sonar》笔记。
8. **不要用 `yum install docker`**。很多发行版自带的 `docker` 包是旧版本且不带 `docker-ce` 的组件，务必安装 `docker-ce`。
9. **升级前先看变更**。大版本升级可能改变默认存储驱动、cgroup 版本（cgroup v1 → v2）、iptables 行为。升级前备份 `/var/lib/docker`，或先用 `--data-root` 另起一个实例验证。
10. **生产环境清单**：固定镜像 tag、限制资源（`--memory`/`--cpus`）、配置日志轮转、配置重启策略、给容器用非 root 用户、限制 Docker Socket 访问、开启 TLS 或只在本地监听 Socket。

## 六、小结

- 安装三步：**装依赖 → 配镜像源 → 装 docker-ce**，然后 `systemctl enable && systemctl start`。
- 免 sudo 用法：`groupadd docker` + `usermod -aG docker $USER`，**重新登录后生效**；注意 docker 组等价于 root。
- 镜像加速写 `/etc/docker/daemon.json` 的 `registry-mirrors`，JSON 必须严格合法；改完 `systemctl restart docker`。
- 常用命令围绕**镜像**（`pull`/`images`/`rmi`）与**容器**（`run`/`ps`/`logs`/`start`/`stop`/`kill`/`rm`/`exec`）两条线。
- 端口映射三种形式：`-p ip:hostPort:containerPort`、`-p ip::containerPort`、`-p hostPort:containerPort`；写 `docker run` 时别漏掉 `run` 子命令。
- 数据卷 `-v 宿主机绝对路径:容器路径[:ro]`，左边宿主机、右边容器。
- GUI 用 Portainer，但要注意**端口映射（19000:9000）**和**挂载 Docker Socket 的安全风险**。

## 相关笔记

- [docker run转 docker-compose](docker-run-to-docker-compose.md)
- [docker 基础概念](docker-basic-concepts.md)
- [docker 执行容器内命令](docker-exec-in-container.md)
- [docker 装 sonar](docker-install-sonar.md)
- [docker-compose 安装](docker-compose-install.md)
