---
title: Docker 执行容器内命令
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker 执行容器内命令

Docker 执行容器内命令

> **一句话**：`docker exec` 是在**运行中的容器**里另起一个新进程（不是新容器），它与主进程平级、共享同一套命名空间，命令退出后容器照常运行。

```bash
docker exec -it timescaledb psql -U postgres -f /home/db.sql
```

## 一、背景与是什么

容器是「一个被隔离的进程」。日常运维里我们经常需要**在已经跑起来的容器内部做点什么**：

- 进去看一眼目录结构、配置文件、环境变量；
- 手工执行一条数据库 SQL、一次数据迁移、一次缓存清理；
- 排查问题时临时装个工具（`apt install`、`apk add`）跑个诊断命令；
- 在 CI 脚本里对容器做健康检查、初始化数据。

Docker 提供了 `docker exec` 来完成这件事。

**`docker exec` 的定义：在正在运行的容器中，启动一个新进程并执行指定命令。**

它有两个关键特征：

1. **不创建新容器**，也不重启目标容器。命令作为容器内的一个**新进程**加入容器已有的命名空间（PID、Mount、Network、IPC、UTS 等），因此它能看到容器的文件系统、进程、网络，和容器主进程共享同一套视图。
2. **不影响容器主进程（PID 1）**。`exec` 启动的命令退出后，容器依然继续运行；只有 PID 1 退出，容器才会停止。

```mermaid
sequenceDiagram
    participant U as 宿主机终端
    participant CLI as docker CLI
    participant D as dockerd
    participant CD as containerd / runc
    participant P as 容器内命名空间
    U->>CLI: docker exec -it c psql -f /home/db.sql
    CLI->>D: POST /containers/c/exec (REST over unix socket)
    D->>D: 校验容器状态 = running
    D->>CD: 创建 exec 实例（分配 tty / stdin）
    CD->>P: setns() 加入容器的 PID/Mount/Net/IPC/UTS
    P->>P: 在容器内启动新进程（与 PID 1 平级）
    P-->>CD: 标准输出 / 退出码
    CD-->>D: exec 结束
    D-->>CLI: 透传输出与退出码
    CLI-->>U: 打印结果，退出码 = 命令退出码
    Note over P: 主进程 PID 1 不受影响，容器继续运行
```

图解说明：

- `exec` 的本质是**让 runc 用 setns() 把新进程塞进容器已有的命名空间**，所以它看到的文件、进程、网络与容器完全一致。
- 请求必须先过 dockerd 的状态校验：容器不是 running 就没有可加入的 namespace，于是直接报 `Container xxx is not running`。
- 输出与退出码沿原路返回到宿主机终端，这正是 `exec` 能用于健康检查与 CI 判断的原因。

### 1.1 与另外两个命令的区别

| 命令 | 作用 | 是否新建容器 | 典型场景 |
| --- | --- | --- | --- |
| `docker exec` | 在运行中的容器里**另起一个进程**执行命令 | 否 | 运维排查、执行 SQL、进 shell |
| `docker attach` | 把当前终端**接到容器主进程的 stdio** 上 | 否 | 看主进程交互输出（很少用） |
| `docker run` | 创建并启动一个**全新容器** | 是 | 跑一个新任务 |

`docker attach` 需要特别小心：它接的是主进程的输入输出，**在 attach 里按 `Ctrl+C` 会把信号发给容器主进程，可能导致容器退出**。要安全地从 attach 脱离，用 `Ctrl+P` 然后 `Ctrl+Q`（默认 detach keys）。绝大多数「我想进容器看看」的场景，都应该用 `docker exec -it`，而不是 `attach`。

```text
容器内部进程视角（PID 由容器 namespace 编号）

  PID 1  [容器主进程 postgres]  <== docker attach 接的是这一路的 stdio
            |                    （Ctrl+C 会把 SIGINT 发给主进程，可能杀掉容器）
            |-- PID 28 checkpointer
            |-- PID 29 background writer
            |
  PID 1234 [docker exec 起的 psql]  <== 兄弟进程，独立 stdio，退出不影响主进程
  PID 1250 [docker exec 起的 /bin/bash]

docker exec   ：新起一个兄弟进程（安全，退出只是关掉自己）
docker attach ：接管主进程的输入输出（危险，Ctrl+C = 杀主进程）
docker run    ：另起一个全新的容器（新的 PID namespace、新的网络、新的可写层）
```

图解说明：

- 从进程视角看，`exec` 出来的进程和主进程是**兄弟**而不是父子，所以互相之间没有生命周期依赖。
- `attach` 危险的原因正是它接在 PID 1 的 stdio 上：你敲的 `Ctrl+C` 会变成发给主进程的 SIGINT。
- `docker run` 是另一套命名空间，所以它的进程在容器里根本看不到彼此（除非 `--pid=container:x` 共享 PID namespace）。

### 1.2 三个命令的选型

```mermaid
flowchart TD
    A[我需要在容器里做事] --> B{要进的是不是<br/>已经跑起来的容器?}
    B -->|是| C{要不要交互?}
    C -->|要交互 shell / 全屏程序| D[docker exec -it c /bin/bash 或 sh]
    C -->|只是执行一条命令| E[docker exec c 命令]
    C -->|看主进程实时输出| F[docker attach c<br/>用 Ctrl+P Ctrl+Q 脱离]
    B -->|否，容器已退出| G[docker logs c 看日志<br/>或 docker start 后再 exec]
    B -->|镜像里根本没有 shell| H[docker run --rm --entrypoint sh 镜像<br/>或 docker cp 把文件拷出来]
    E --> I{需要管道/重定向/变量?}
    I -->|是| J[docker exec c sh -c '...'<br/>外层用单引号]
    I -->|否| K[直接写命令即可]
```

图解说明：

- 决策树的第一刀是「容器是否在运行」——不在运行就只剩 `logs` / `start` / `run` 三条路。
- 第二刀是「要不要交互」，决定 `-it` 用不用；管道场景只能留 `-i`，去掉 `-t`。
- 精简镜像没有 shell 是常见分支，此时只能「换个同镜像的临时容器」或「把文件拷出来看」。

## 二、语法与参数

### 2.1 语法

```bash
docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
```

- `CONTAINER`：容器名或容器 ID（`docker ps` 里查）。
- `COMMAND [ARG...]`：要在容器内执行的命令及其参数。**注意 COMMAND 是必填的**，没有默认值。

### 2.2 OPTIONS 说明

```
-d :分离模式: 在后台运行
-i :即使没有附加也保持STDIN 打开
-t :分配一个伪终端
```

上面三条是原始笔记记录的核心选项，含义再展开一下：

- **`-d`（detach，分离模式）**：命令在容器内后台运行，`docker exec` 立即返回，不把命令的输出接到当前终端。适合执行「跑完就走、不需要看输出」的任务。注意它和 `docker run -d` 是同一个思路，但**容器早就在运行了**。
- **`-i`（interactive，交互）**：即使没有附加（attach）终端，也保持 STDIN 打开。有了它，命令才能从标准输入读数据，比如通过管道喂入 SQL 或脚本。
- **`-t`（tty，伪终端）**：为命令分配一个伪终端（pseudo-TTY）。有了它，容器内的程序会认为自己运行在终端里，从而输出带颜色、显示进度条、支持 `top` 这类全屏程序。

`-i` 和 `-t` 经常组合成 **`-it`** 使用，含义是「既要能输入，也要有个像样的终端」。原始笔记里的例子正是这种组合。

### 2.3 其他常用选项

| 选项 | 作用 |
| --- | --- |
| `-u, --user <user[:group]>` | 以指定用户身份执行，如 `-u root`、`-u postgres`、`-u 1000:1000` |
| `-w, --workdir <dir>` | 指定命令的工作目录 |
| `-e, --env <KEY=VAL>` | 为这次执行附加环境变量（可多次指定） |
| `--env-file <file>` | 从文件加载环境变量 |
| `--privileged` | 给这次 exec 的进程授予扩展权限（如访问设备） |
| `--detach-keys <keys>` | 自定义脱离终端的按键序列（默认 `ctrl-p,ctrl-q`） |

> 说明：不同 Docker 版本的 `docker exec` 支持的选项会有增减（例如较新版本可能提供 `--interactive` 的简写差异、或新增 `-n`/`--name` 之类的实验性参数），**以 `docker exec --help` 输出为准**。

### 2.4 `-d` / `-i` / `-t` 三个开关的组合效果

```text
             组合            有 STDIN?   有 TTY?   立即返回?   能拿退出码?
  不加任何参数      exec c cmd     -          -         否          是
  只有 -i          exec -i c cmd  是         -         否          是
  只有 -t          exec -t c cmd  -          是        否          是
  -it              exec -it c cmd 是         是        否          是
  -d               exec -d c cmd  -          -         是          否

  典型场景：
    -it  → 进 shell、top、vim、psql 交互模式
    -i   → 管道喂数据：docker exec -i c psql < f.sql
    无   → 脚本取退出码：docker exec c pg_isready
    -d   → 跑完就走、不关心结果：docker exec -d c /app/cleanup.sh

  冲突提醒：-t 与管道同时出现 → 「the input device is not a TTY」或输出异常
```

图解说明：

- `-i` 管输入、`-t` 管终端显示，两者互不依赖，只有交互场景才需要同时打开。
- `-d` 是唯一「拿不到输出和退出码」的组合，所以它只能用于「不关心结果」的任务。
- 在 CI、cron、管道这类**没有 TTY 的环境**里强行加 `-t` 是最常见的报错来源，去掉 `-t` 即可。

### 2.5 常用选项一览

```mermaid
flowchart LR
    EXEC[docker exec] --> U["-u user[:group]<br/>以谁的身份跑"]
    EXEC --> W["-w dir<br/>工作目录"]
    EXEC --> E["-e KEY=VAL / --env-file<br/>仅本次进程生效"]
    EXEC --> P["--privileged<br/>扩展权限，慎用"]
    EXEC --> K["--detach-keys<br/>自定义脱离按键"]
    EXEC --> M["-d / -i / -t<br/>运行方式"]
    U --> U1[默认取镜像的 USER<br/>非 root 时写不了 /etc、装不了软件]
    E --> E1[不改主进程环境<br/>不写进容器配置]
```

图解说明：

- `-u` 解决的是「权限不够」：官方镜像常把 USER 设成非 root，exec 默认继承这个身份。
- `-e` 只影响**这一次 exec 起的进程**，不会改容器主进程的环境，也不会被写回容器配置。
- `--privileged` 提权范围很大，生产排查尽量用更细粒度的 `--cap-add` 替代。

## 三、详细用法与机制

### 3.1 进入容器 shell

最常见的用法：

```bash
# 镜像里有 bash 的（如 ubuntu、debian、centos）
docker exec -it mycontainer /bin/bash

# 精简镜像（alpine、busybox、distroless）通常只有 sh
docker exec -it mycontainer /bin/sh

# 如果不确定有没有 bash，先试 bash，失败再退到 sh
docker exec -it mycontainer sh
```

说明：

- 很多官方镜像的精简变体（如 `postgres:15-alpine`、`nginx:alpine`）**没有 bash**，写 `bash` 会报错 `executable file not found in $PATH`。
- 极简镜像（如 `distroless`、部分 `scratch` 衍生镜像）**连 sh 都没有**，此时 `docker exec` 只能执行镜像里自带的二进制（比如 `java`），无法进 shell。这类镜像的排查思路是「在同镜像里用 `--entrypoint sh` 起一个临时容器」或「用 `docker cp` 把文件拷出来看」。
- 进入 shell 后可以执行多条命令；退出用 `exit` 或 `Ctrl+D`，**这只会结束这个 shell 进程，容器本身不受影响**。

### 3.2 不进 shell，直接执行单条命令

`docker exec` 不一定要进交互 shell，直接跟命令更符合自动化脚本的需求：

```bash
# 查看容器内环境变量
docker exec mycontainer env

# 查看进程
docker exec mycontainer ps aux

# 查看某个文件
docker exec mycontainer cat /etc/nginx/nginx.conf

# 查看监听端口（有 netstat/ss 的镜像）
docker exec mycontainer netstat -tlnp

# 检查磁盘占用
docker exec mycontainer df -h

# 看某个目录
docker exec mycontainer ls -l /var/log
```

要注意：**容器内往往缺少你习惯的工具**。`ps`、`netstat`、`curl`、`vim` 在精简镜像里可能都不存在。遇到 `executable file not found` 时，先确认命令在容器里是否可用：

```bash
docker exec mycontainer which ps netstat curl vim
```

临时安装（容器内以 root 或有权限的用户）：

```bash
# Debian / Ubuntu 系
docker exec -u root mycontainer apt-get update
docker exec -u root mycontainer apt-get install -y curl

# Alpine 系
docker exec -u root mycontainer apk add --no-cache curl
```

> 提醒：在容器内安装工具是**临时的**，容器重建后就没了，而且会污染可写层、增大体积。生产排查尽量用「起一个同网络的临时诊断容器」或用 `docker cp`/`docker logs`/`docker inspect` 在宿主机侧完成。

### 3.3 数据库场景：执行 SQL 文件

原始笔记里的命令是：

```bash
docker exec -it timescaledb psql -U postgres -f /home/db.sql
```

拆解一下：

- `timescaledb`：容器名（TimescaleDB 是基于 PostgreSQL 的时序数据库镜像）。
- `psql -U postgres`：以 `postgres` 用户身份连接数据库。
- `-f /home/db.sql`：执行容器内路径为 `/home/db.sql` 的 SQL 脚本文件。

**关键点：`-f` 指向的路径是「容器内」的路径**，不是宿主机的。所以前提是这个文件已经在容器里。三种准备方式：

```bash
# 方式一：先把宿主机文件拷进容器
docker cp ./db.sql timescaledb:/home/db.sql
docker exec -it timescaledb psql -U postgres -f /home/db.sql

# 方式二：通过标准输入管道喂进去（文件留在宿主机，不需要 -f）
#   注意：管道需要 -i 保持 STDIN 打开；此时 -t 通常没有必要
docker exec -i timescaledb psql -U postgres < ./db.sql

# 方式三：启动容器时就把目录挂载进去
docker run -d --name timescaledb -v /data/sql:/sql timescale/timescaledb:latest-pg15
docker exec -it timescaledb psql -U postgres -f /sql/db.sql
```

三种方式对比：

| 方式 | 优点 | 注意 |
| --- | --- | --- |
| `docker cp` + `-f` | 直观，脚本文件能被 `psql` 自己处理（如 `\i` 相对路径） | 容器重建后文件丢失 |
| 管道 `<` | 不污染容器，文件最新 | 只能单文件；`-t` 可能导致输出异常 |
| 挂载目录 | 一劳永逸 | 需在 `docker run`/compose 时配置 |

```text
方式一：docker cp（先搬文件，再 -f 执行）
  宿主机 ./db.sql ──cp──> 容器 /home/db.sql ──exec -f──> psql 执行
  特点：容器重建后文件丢失；适合临时执行一次

方式二：管道 < （文件不落地）
  宿主机 ./db.sql ──stdin 管道──> 容器内 psql（-i 保持 STDIN 打开）
  特点：容器内不产生文件，文件永远是宿主机最新那份；只能单文件

方式三：挂载目录（一次配置，长期使用）
  宿主机 /data/sql ══volume/bind mount══> 容器 /sql ──exec -f /sql/db.sql──> psql
  特点：需在 docker run / compose 时配置；最省事、最稳定

注意：-f 的路径永远是「容器内路径」，写成宿主机路径只会得到
      could not open file "...": No such file or directory
```

图解说明：

- 三条路的分界点是「SQL 文件要不要出现在容器里」：cp 与挂载会，管道不会。
- 管道方式必须保留 `-i`（保持 STDIN 打开），而 `-t` 通常要去掉，否则 TTY 语义会让重定向行为异常。
- 长期方案选挂载，临时排查选 cp，自动化脚本选管道——这也是绝大多数 CI 初始化脚本的写法。

同样的模式适用于其他数据库：

```bash
# MySQL / MariaDB
docker exec -i mysql-db mysql -uroot -p"$MYSQL_ROOT_PASSWORD" mydb < ./init.sql
docker exec -it mysql-db mysql -uroot -p -e "SHOW DATABASES;"

# Redis
docker exec -it redis-cache redis-cli
docker exec -it redis-cache redis-cli -a "$REDIS_PASSWORD" FLUSHDB

# MongoDB
docker exec -it mongo-db mongosh -u root -p "$MONGO_PASSWORD"
```

### 3.4 分离模式（-d）的用途

```bash
# 在容器内后台跑一个耗时任务，立刻返回
docker exec -d mycontainer /app/cleanup.sh

# 执行后如何确认？进容器看进程
docker exec mycontainer ps aux | grep cleanup
```

`-d` 的局限：**你拿不到命令的输出**，也拿不到退出码。所以它只适合「不关心结果」的任务。需要结果时不要用 `-d`，而是在前台执行并取退出码。

### 3.5 退出码与脚本集成

`docker exec` 会**把容器内命令的退出码作为自己的退出码返回**，这让它可以直接用于 CI/Shell 脚本判断：

```bash
# 健康检查：等待数据库就绪
until docker exec timescaledb pg_isready -U postgres >/dev/null 2>&1; do
  echo "等待数据库就绪..."
  sleep 2
done
echo "数据库已就绪"

# 执行迁移并判断是否成功
if docker exec timescaledb psql -U postgres -f /home/db.sql; then
  echo "迁移成功"
else
  echo "迁移失败，退出码 $?"
  exit 1
fi
```

> 补充：在较新的 Docker 版本中，`docker exec` 确实返回被执行命令的退出码（而早期版本在容器退出时可能返回 126/127 之类的固定码）。如果你的脚本对退出码敏感，建议实际验证一下当前版本的行为，**以具体版本为准**。

常见的退出码含义（通用约定，非 Docker 特有）：

| 退出码 | 含义 |
| --- | --- |
| 0 | 成功 |
| 1 | 命令运行中的一般错误 |
| 126 | 命令找到了但无法执行（无权限） |
| 127 | 命令未找到（`executable file not found`） |
| 137 | 被 SIGKILL 杀死（128+9），常见于 OOM |
| 143 | 被 SIGTERM 杀死（128+15） |

### 3.6 指定用户与工作目录

```bash
# 以 root 执行（镜像默认用户可能不是 root）
docker exec -u root mycontainer whoami

# 以数据库用户执行（避免权限问题）
docker exec -u postgres timescaledb psql

# 指定 UID:GID
docker exec -u 1000:1000 mycontainer id

# 指定工作目录
docker exec -w /app mycontainer ls -l
```

为什么需要 `-u`？很多官方镜像出于安全考虑会切换到非 root 用户（例如 `postgres` 镜像用 `postgres` 用户，`nginx` 镜像用 `nginx` 用户）。此时 `docker exec` 默认也用该用户，导致无法写某些目录、无法安装软件。用 `-u root` 临时提权是最常见的解法。

### 3.7 附加环境变量

```bash
# 单个变量
docker exec -e TZ=Asia/Shanghai mycontainer date

# 多个变量（重复 -e）
docker exec -e APP_ENV=debug -e LOG_LEVEL=trace mycontainer /app/diag.sh

# 从文件加载
docker exec --env-file ./diag.env mycontainer /app/diag.sh
```

注意：`exec` 的 `-e` 只对**这一次执行的进程**生效，不会改变容器主进程的环境，也不会写进容器的配置。

### 3.8 批量对多个容器执行

```bash
# 对所有运行中的容器执行同一条命令
for c in $(docker ps --format '{{.Names}}'); do
  echo "=== $c ==="
  docker exec "$c" sh -c 'cat /etc/os-release | head -2'
done

# 按镜像过滤
for c in $(docker ps --filter ancestor=nginx:1.25 --format '{{.Names}}'); do
  docker exec "$c" nginx -t
done
```

`--format '{{.Names}}'` 是脚本化的标准写法，比 `docker ps` 的表格输出可靠得多。

### 3.9 需要 shell 语法时的写法

`docker exec` 默认**不经过 shell**，所以管道、重定向、通配符、变量展开都不会被解释：

```bash
# 错误：容器内没有 "ps | grep" 这个命令
docker exec mycontainer ps aux | grep java
# ↑ 实际上 | 和 grep 是宿主机 shell 解析的，ps 的输出被宿主机 grep 处理。
#   这条能「碰巧」工作，但语义和下面不同。

# 需要容器内 shell 处理时，显式用 sh -c
docker exec mycontainer sh -c 'ps aux | grep java'
docker exec mycontainer sh -c 'ls -l /var/log/*.log'
docker exec mycontainer sh -c 'echo $PATH'
docker exec mycontainer sh -c 'cat /etc/passwd | cut -d: -f1'
```

规律：**命令里出现 `|`、`>`、`*`、`$VAR`、`&&`、`;` 时，用 `sh -c '...'` 包起来**，并且外层用单引号避免宿主机 shell 提前展开变量。

```text
命令的解析链路（谁在什么时候解析）

  宿主机 shell  ──解析──>  docker exec 的 argv  ──REST API──>  容器内直接 execve()
       ^                                                            ^
  外层引号、$VAR、* 在这里被展开                    这里不再有任何 shell，
  （用单引号可阻止提前展开）                        | > * $ 全部是字面量参数

错误：docker exec c ps aux | grep java
      宿主机 shell 把 | 和 grep 截走 → 容器内只跑 `ps aux`，输出回宿主机再过滤
      （能「碰巧」工作，但语义变了；且 grep 是宿主机的 grep）

正确：docker exec c sh -c 'ps aux | grep java'
      容器内先起 sh，sh 在容器里解析管道 → 用的是容器内的 grep

引号选择：
  '...'  宿主机不展开，$VAR 留给容器内 sh 展开  ← 推荐
  "..."  宿主机先展开，容器内拿到的是结果值      ← 容易误用
```

图解说明：

- 判断标准很简单：**`|` `>` `*` `$VAR` `&&` `;` 这些字符，宿主机 shell 会先抢走解析权**。
- 不包 `sh -c` 时容器内是直接 execve，参数原样传给进程，shell 语法不会被解释。
- 外层用单引号把 `$VAR` 留给容器内的 sh；若用双引号，变量会在宿主机侧就被替换成（可能为空的）值。

### 3.10 排查「命令找不到 / 权限不够」的决策树

```mermaid
flowchart TD
    A[exec 报错] --> B{报错内容?}
    B -->|Container xxx is not running| C[容器已退出<br/>docker logs 看输出<br/>docker start 后再 exec]
    B -->|executable file not found in $PATH| D{是拼写错误吗?}
    D -->|是| E[改命令]
    D -->|否| F{镜像里有 shell 吗?}
    F -->|有| G["sh -c 'echo $PATH; ls /usr/bin'"]
    F -->|没有<br/>distroless / scratch| H[docker run --rm --entrypoint sh 镜像<br/>或 docker cp 把文件拷出来]
    B -->|the input device is not a TTY| I[去掉 -t，只留 -i]
    B -->|Permission denied| J{要写的是哪类路径?}
    J -->|系统目录 / 装软件| K[docker exec -u root c ...]
    J -->|数据目录| L[确认容器内 UID 与文件属主一致]
    B -->|exit 126| M[有文件但无执行权限<br/>chmod +x 或改用解释器调用]
    B -->|exit 137| N[被 SIGKILL，多半 OOM<br/>docker stats / --memory 排查]
```

图解说明：

- `not running` / `not a TTY` / `not found` / `Permission denied` 覆盖了 95% 的 exec 报错，按报错文本分叉最快。
- `executable file not found` 有三种成因：拼写错、镜像里没这个程序、用了 shell 语法却没包 `sh -c`。
- 退出码也是线索：126 = 不可执行，127 = 未找到，137 = 被 SIGKILL（常见于 OOM）。

## 四、典型示例与输出说明

### 4.1 排查容器状态

```bash
$ docker ps
CONTAINER ID   IMAGE                     COMMAND                  STATUS          PORTS                    NAMES
1a2b3c4d5e6f   timescale/timescaledb     "docker-entrypoint.s…"   Up 2 hours      0.0.0.0:5432->5432/tcp   timescaledb

$ docker exec -it timescaledb psql -U postgres -f /home/db.sql
CREATE TABLE
CREATE INDEX
INSERT 0 1
INSERT 0 1
...
```

输出说明：`psql` 把每条 SQL 的执行结果打到标准输出（`CREATE TABLE` 表示建表成功，`INSERT 0 1` 表示插入了 1 行）。命令执行完毕，`psql` 退出，容器继续运行。

### 4.2 进容器排查 Nginx 配置

```bash
# 先校验配置语法（不进 shell）
$ docker exec web nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

# 校验通过后重载（不需要重启容器）
$ docker exec web nginx -s reload

# 查看配置内容
$ docker exec web cat /etc/nginx/conf.d/default.conf
```

`nginx -t` 是典型的「exec 执行完就返回结果」的场景，比进 shell 再敲命令快得多，也更适合写进脚本。

### 4.3 在容器里看主进程

```bash
$ docker exec timescaledb ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
postgres     1  0.0  1.2 247008 25132 ?        Ss   10:00   0:02 postgres
postgres    28  0.0  0.2 247008  5120 ?        Ss   10:00   0:00 postgres: checkpointer
postgres    29  0.0  0.2 247008  5120 ?        Ss   10:00   0:00 postgres: background writer
postgres    45  0.0  0.3 247916  6988 ?        Ss   10:02   0:00 postgres: timescaledb
root      1234  0.0  0.1   4624  3568 pts/0    Rs   10:15   0:00 ps aux
```

要点：容器内 **PID 1 是主进程**（这里是被 entrypoint 包装后的 `postgres`），其余是它的子进程；`ps aux` 里看到的 `pts/0` 那条就是 `docker exec` 自己起的临时进程。

### 4.4 用 `docker top` 替代

如果只是想在宿主机侧看容器进程，`docker top` 更轻量，不需要容器里有 `ps`：

```bash
docker top timescaledb
docker top timescaledb -eo pid,ppid,cmd
```

`docker top` 是通过宿主机内核的进程信息实现的，**容器内有没有 `ps` 都不影响**，也不占用容器资源。

## 五、常见问题与注意事项

1. **`Error response from daemon: Container xxx is not running`**。`exec` 只能用于**运行中**的容器。容器已退出（`Exited`）时只能看日志：`docker logs xxx`，或 `docker start xxx` 后再 exec。已删除则无法 exec（可以用 `docker run --rm --entrypoint sh 镜像` 起临时容器替代）。
2. **`executable file not found in $PATH`**。三种可能：命令拼写错误；镜像里没这个程序（精简镜像很常见）；用了 shell 语法却没包 `sh -c`。先 `docker exec c sh -c 'echo $PATH; ls /usr/bin'` 确认。
3. **`the input device is not a TTY`**。在非交互环境（CI、管道、`cron`、某些 IDE 终端）里用了 `-t`。去掉 `-t`，只保留 `-i`；或给宿主终端分配 TTY。
4. **`-i` 与 `-t` 的取舍**：
   - 交互 shell / 全屏程序（`top`、`vim`、`psql` 交互模式）→ `-it`。
   - 管道喂数据（`docker exec -i c psql < f.sql`）→ 只要 `-i`。
   - 脚本里取退出码（`docker exec c pg_isready`）→ 都不加。
   - 简单执行命令但想要彩色输出 → `-t`。
5. **`-d` 拿不到输出和退出码**。需要结果就别用 `-d`。
6. **不要用 `exec` 做初始化**。容器首次启动的初始化逻辑（建库、建目录、改权限）应该写进 Dockerfile 的 `ENTRYPOINT`/启动脚本里，而不是靠人工 `exec`。`exec` 是运维手段，不是部署手段。
7. **容器内修改不会持久化**。用 `exec` 改的配置、装的软件都在可写层，容器重建即丢失。正确的做法是改 Dockerfile / 挂载配置 / 用配置中心。
8. **权限问题**。默认以镜像的 `USER` 身份执行。写入受保护目录会 `Permission denied`，用 `-u root`；但要记得生产环境不要长期以 root 运行。
9. **信号处理**。`exec` 起的进程和主进程是平级的兄弟进程，**退出或被 kill 不会影响主进程**。但反过来，主进程退出（容器停止）时，正在运行的 exec 进程也会被一并终止。
10. **管道与 `-t` 冲突**。`docker exec -t` 会分配伪终端，此时标准输入输出变成 TTY 语义，管道重定向可能出现乱码或提前结束。**走管道时不要加 `-t`**。
11. **`docker exec` 依赖守护进程**。它本质是通过 Docker API 让 containerd/runc 在容器的 namespace 里起进程，所以宿主机上的 `dockerd` 必须正常，且当前用户有权访问 Docker Socket。
12. **交互式 exec 与 detach keys**。在 `docker exec -it` 的会话里，`Ctrl+P` `Ctrl+Q` 也会触发脱离（默认 detach keys），不会杀掉进程。想自定义用 `--detach-keys`。

## 六、小结

- `docker exec [OPTIONS] CONTAINER COMMAND [ARG...]`：**在运行中的容器里另起一个进程执行命令**，不影响容器主进程，命令退出后容器照常运行。
- 三个核心选项：**`-d` 后台运行、`-i` 保持 STDIN 打开、`-t` 分配伪终端**；交互进 shell 用 `-it`，管道喂数据只用 `-i`，脚本里都不加。
- 与 `docker attach`（接主进程 stdio，可能误杀容器）、`docker run`（新建容器）要分清。
- 执行 SQL 文件时注意 `-f` 的路径是**容器内路径**，可用 `docker cp`、管道 `<`、或挂载目录三种方式准备。
- 常用增强选项：`-u` 指定用户、`-w` 指定工作目录、`-e`/`--env-file` 附加环境变量、`--privileged` 提权。
- 命令里含 `|`、`>`、`*`、`$VAR` 时必须用 `sh -c '...'` 包起来；精简镜像没有 `bash` 甚至没有 `sh`。
- `exec` 会透传命令的退出码，可直接用于健康检查与 CI 判断；只想要进程列表时用 `docker top` 更轻量。
- **exec 是运维手段，不是部署手段**：容器内的临时修改不持久化，初始化逻辑应写进 Dockerfile。

## 相关笔记

- [docker run转 docker-compose](docker-run-to-docker-compose.md)
- [docker 基础概念](docker-basic-concepts.md)
- [docker 安装(linux)](docker-install-linux.md)
- [docker 装 sonar](docker-install-sonar.md)
- [docker-compose 安装](docker-compose-install.md)
