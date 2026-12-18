---
title: Docker run转 Docker-compose
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker run转 Docker-compose

Docker run转 Docker-compose

> **一句话**：转换的本质是「参数 → 字段」的机械映射（`--name`→`container_name`、`-p`→`ports`、`-v`→`volumes`、`-e`→`environment`、`--restart`→`restart`），工具能保证参数不丢，但语义正确性必须人工复核。

composerize docker run -d --privileged -p 80:80 -p 443:443 -v /home/rancher_date:/var/lib/rancher/ -- restart=always --name rancher rancher/rancher:v2.7.0-rc1-linux-amd64

## 一、背景：为什么要把 docker run 换成 docker-compose

在学习和验证阶段，我们习惯用一条 `docker run` 命令把容器跑起来。但这条命令一旦被写进聊天记录、Wiki 或者交接文档，就会立刻暴露出几个问题：

1. **不可复现**：命令里的端口、卷、环境变量、镜像 tag 混在一行，复制时容易漏掉参数（原始笔记里的 `-- restart=always` 就是一个典型的复制粘贴事故，中间多了一个空格，导致这个参数其实并没有生效）。
2. **难以版本管理**：一行长命令没法做 diff、没法评审、没法回滚。改一个端口就是整行重写，看不出改了什么。
3. **无法表达多容器关系**：真实业务往往是「应用 + 数据库 + 缓存」一起启动，还要控制启动顺序和网络互通。`docker run` 只能一条一条写，依赖关系全靠人记。
4. **难以维护生命周期**：扩容、重建、查看日志、清理资源，命令都不统一。

Docker Compose 的定位就是「用一份声明式的 YAML 文件描述一组容器」，把这四点补齐。它不是 Docker 引擎的替代品，底层仍然是 `docker run` 那套 API，只是由 Compose 帮你把 YAML 翻译成一次次的引擎调用。

### 1.1 两个方向的转换

实际工作中存在两个方向：

- **run → compose**：手上有一条跑得通的长命令，想固化下来、纳入版本管理。可以手工翻译，也可以用工具 `composerize` 自动转换。本篇的重点。
- **compose → run**：想理解某个 compose 文件到底等价于什么命令，或者排查 compose 启动失败时对照底层命令。可以看 Compose 的 `docker compose config` 输出（它会把变量替换、路径补全后的最终配置打印出来），再手工还原成 run 参数。

## 二、核心概念

### 2.1 Compose 的三层结构

理解转换之前，先要建立 Compose 的心智模型：

| 概念 | 含义 | 对应 docker run |
| --- | --- | --- |
| Project（项目） | 一个目录 + 一份 `compose.yaml`，是管理的最大单位 | 无对应，一次 run 就是一次性的 |
| Service（服务） | compose 文件里 `services:` 下的一个条目，描述「一种容器」 | 一条 `docker run` |
| Container（容器） | 服务实际跑起来的实例，`docker compose up --scale` 可以起多个 | 那个容器本身 |

关键点：**服务是「模板」，容器是「实例」**。所以 `docker run --name` 对应的是 `container_name`，而不是服务名。服务名默认就是 compose 文件里的 key，容器名默认是 `<项目名>-<服务名>-<序号>`。

```mermaid
flowchart TD
    P["Project（项目）<br/>目录 + compose.yaml<br/>项目名默认取目录名"] --> S1["Service: pgdb<br/>一份模板"]
    P --> S2["Service: app<br/>一份模板"]
    P --> S3["Service: web<br/>一份模板"]
    S1 --> C1["Container pgdb-1"]
    S2 --> C2["Container app-1"]
    S2 --> C3["Container app-2<br/>--scale app=2"]
    S3 --> C4["Container web-1"]
    P --> N["默认网络 项目名_default<br/>服务名即 DNS 名"]
    P --> V["命名卷 / 默认标签"]
    C1 -.接入.-> N
    C2 -.接入.-> N
    C3 -.接入.-> N
    C4 -.接入.-> N
```

图解说明：

- 三层关系是 1:N:N：一个 Project 包含多个 Service，一个 Service 可以起多个 Container 实例。
- 「服务名即主机名」是 Compose 最实用的副产品：`app` 里直接写 `DB_HOST=pgdb` 就能连上数据库，不需要 `--link`。
- 写了 `container_name` 就等于把 Service 固定成单实例，`--scale` 会因重名失败——生产配置通常省略它。

### 2.1.1 一份 compose 文件的结构树

```text
myproj/
├── compose.yaml            # 主编排文件（v2 优先认这个名字）
├── .env                    # 变量替换来源，Compose 自动加载
├── docker-compose.yml      # 兼容 v1 的旧文件名（可与上面二选一）
└── config/                 # 需要挂载进容器的配置

compose.yaml 的骨架：
services:                  # 必填：有哪些服务
  app:                     # 服务名 = 容器名 DNS
    image: ...             # 镜像 + tag
    container_name: ...    # 固定容器名（写了就不能 scale）
    build: ./dir           # 或从 Dockerfile 构建
    command: [...]         # 覆盖镜像 CMD
    entrypoint: [...]      # 覆盖镜像 ENTRYPOINT
    environment: {K: V}    # 或 env_file:
    ports: ["80:80"]       # 端口映射，务必加引号
    volumes: ["/h:/c"]     # 挂载，宿主机路径用绝对路径
    networks: [app-net]
    depends_on: [db]
    restart: unless-stopped
    healthcheck: {...}
    deploy:                # 资源限制（v3 / Swarm 语义）
      resources: {limits: {...}}
networks:                  # 顶层：声明自定义网络
  app-net: {}
volumes:                   # 顶层：声明命名卷
  pgdata: {}
```

图解说明：

- `services:` 是唯一必填的顶层段；`networks:` / `volumes:` 只有在服务里引用了同名对象时才需要声明。
- 「顶层声明 + 服务内引用」是 Compose 的固定套路：**先声明后使用**，写错名字会直接报 `undefined network/volume`。
- 目录名决定项目名，容器名、网络名、卷名都带这个前缀，所以**不同目录放两份 compose 文件就能在同一台机器上共存**。

### 2.2 命令行版本：v1 与 v2

Compose 有两代实现，这是转换时最常见的坑：

- **v1**：`docker-compose`（带连字符），Python 实现，独立二进制，需要单独安装。
- **v2**：`docker compose`（空格），Go 实现，以 Docker CLI 插件形式随 Docker Engine 一起安装。

两者支持的 YAML 字段大体一致，但 v2 去掉了一些 v1 的历史行为（例如不再需要写 `version:` 字段，v2 会忽略它并给出警告）。本篇写命令时统一用 v2 的 `docker compose`；如果你环境里是 v1，把空格换成连字符即可，个别子命令和参数可能不同，**以具体版本为准**。

### 2.3 转换的本质：参数 → 字段

`docker run` 的参数和 compose 的字段几乎是一一对应的，只是换了名字和写法。掌握下面这张映射表，手工转换就没有障碍。

| docker run 参数 | compose 字段 | 备注 |
| --- | --- | --- |
| （命令末尾的镜像名） | `image` | tag 必须写全，别只写 `latest` |
| `--name xxx` | `container_name: xxx` | 一旦指定就不能 scale 多副本，建议只在单实例服务上用 |
| `-d` | 无对应字段 | `docker compose up -d` 本身就是后台运行 |
| `-it` | `tty: true` / `stdin_open: true` | 交互式服务才需要，常配合 `docker compose run` |
| `-p 80:80` | `ports: ["80:80"]` | 字符串形式推荐加引号，避免被 YAML 解析成八进制/科学计数 |
| `-e KEY=VAL` | `environment:`（映射或数组） | 敏感值建议用 `env_file` 或变量替换 |
| `--env-file f` | `env_file: [f]` | |
| `-v /host:/ctn` | `volumes: ["/host:/ctn"]` | 宿主机路径必须是绝对路径 |
| `--mount ...` | 仍然用 `volumes:` 的长语法 | |
| `--restart=always` | `restart: always` | 注意 run 里是 `--restart=x`，compose 里没有等号 |
| `--privileged` | `privileged: true` | 尽量避免，等价于把宿主机的设备能力全交给容器 |
| `--link a:b` | `links:`（已不推荐）/ `depends_on` + 自定义网络 | 新写法靠服务名 DNS 互通 |
| `--network n` | `networks: [n]` | 配合顶层 `networks:` 声明 |
| `--user uid:gid` | `user: "uid:gid"` | |
| `--workdir /p` | `working_dir: /p` | |
| `--entrypoint x` | `entrypoint: x` | |
| 命令末尾 `镜像 之后` 的部分 | `command: [...]` | |
| `--memory 512m` | `mem_limit`（v2 写法为 `deploy.resources.limits.memory`） | v3 文件里资源限制推荐写在 `deploy` 下，**以具体版本为准** |
| `--health-cmd` 等 | `healthcheck:` | |
| `--log-driver` / `--log-opt` | `logging:` | |

```mermaid
flowchart LR
    subgraph RUN["docker run 一行命令"]
        R1["--name rancher"]
        R2["-p 80:80 -p 443:443"]
        R3["-v /home/rancher_date:/var/lib/rancher/"]
        R4["-e KEY=VAL"]
        R5["--restart=always"]
        R6["--privileged"]
        R7["-d"]
        R8["rancher/rancher:v2.7.0-rc1"]
    end
    subgraph CP["compose.yaml 的 services.rancher"]
        C1["container_name: rancher"]
        C2["ports: ['80:80','443:443']"]
        C3["volumes: [/home/rancher_date:/var/lib/rancher/]"]
        C4["environment: {KEY: VAL}"]
        C5["restart: always"]
        C6["privileged: true"]
        C7["（无对应字段）<br/>up -d 本身就是后台"]
        C8["image: rancher/rancher:v2.7.0-rc1"]
    end
    R1 --> C1
    R2 --> C2
    R3 --> C3
    R4 --> C4
    R5 --> C5
    R6 --> C6
    R7 --> C7
    R8 --> C8
```

图解说明：

- 映射几乎是线性的：**镜像名变成 `image`，其余每个长选项对应一个同名字段**，只有 `-d` 没有落脚点。
- 唯一需要「换写法」的是带等号的参数：`--restart=always` 变成 `restart: always`（冒号 + 空格，没有等号）。
- 容易漏的是 `docker run img cmd args` 里跟在镜像后面的那截，它既不是镜像也不是选项，要单独写进 `command:`。

## 三、详细用法

### 3.1 用 composerize 自动转换

`composerize` 是一个开源小工具，把 `docker run` 命令解析成 compose YAML。可以装在本地，也可以用在线版本（原始笔记里用的就是它）。

安装（需要 Node.js / npm）：

```bash
# 全局安装
npm install -g composerize

# 确认可用
composerize --help
```

使用方式有三种：

```bash
# 1) 把命令作为参数直接传进去
composerize docker run -d -p 80:80 nginx

# 2) 从标准输入读（管道）
echo "docker run -d -p 80:80 nginx" | composerize

# 3) 只输出 services 片段，便于直接贴进已有 compose 文件
composerize -f docker run -d -p 80:80 nginx
```

> 说明：`composerize` 本身的子命令、格式化选项在不同版本间有过调整（例如早期版本的 `composerize [-f] [docker run 命令]`、`-f/--format` 用来输出不同格式），**具体参数以你安装的版本的 `--help` 为准**。

### 3.2 转换笔记里那条 Rancher 命令

原始笔记里的命令是（保留原样，注意其中 `-- restart=always` 的写法有问题）：

```bash
composerize docker run -d --privileged -p 80:80 -p 443:443 \
  -v /home/rancher_date:/var/lib/rancher/ \
  -- restart=always \
  --name rancher \
  rancher/rancher:v2.7.0-rc1-linux-amd64
```

这里有三个值得注意的地方：

1. **`-- restart=always` 中间多了空格**。这样 shell 会把 `--` 交给 `docker run`（表示「后面都是位置参数」），`restart=always` 就变成了镜像后面的命令行参数。结果是容器根本不会设置重启策略。正确写法是 `--restart=always`。工具也不一定能识别这种畸形写法，转换前先手工修掉。
2. **`--privileged`**。Rancher Server 为了管理下游集群需要较完整的内核能力，官方部署文档里确实用了这个参数，但它意味着容器几乎等价于宿主机 root，生产环境要评估是否可以用更细粒度的 `--cap-add` 替代。
3. **`-v /home/rancher_date:/var/lib/rancher/`**：宿主机路径 `/home/rancher_date` 是 Rancher 的持久化数据目录，容器内的 `/var/lib/rancher/` 存放集群状态。转换时宿主机路径保持绝对路径不变。

手工翻译（也是 composerize 应该给出的结果）：

```yaml
# compose.yaml
services:
  rancher:
    image: rancher/rancher:v2.7.0-rc1-linux-amd64   # 镜像与 tag 必须原样保留
    container_name: rancher                          # --name rancher
    privileged: true                                 # --privileged
    ports:                                           # -p 80:80 -p 443:443
      - "80:80"
      - "443:443"
    volumes:                                         # -v 宿主机路径:容器路径
      - /home/rancher_date:/var/lib/rancher/
    restart: always                                  # --restart=always（注意没有等号）
```

启动与管理：

```bash
# 后台启动（等价于原来的 -d）
docker compose up -d

# 查看状态
docker compose ps

# 查看日志（等价于 docker logs -f rancher）
docker compose logs -f rancher

# 停止并删除容器（数据仍在宿主机目录里，不会丢）
docker compose down
```

对照可见：原来一行 200 多个字符的命令，变成结构化 YAML 后，每个参数都有明确位置，改端口只动一行，评审时 diff 清晰可读。

### 3.3 手工转换的通用步骤

不依赖工具时，按下面的顺序做，基本不会漏：

1. **抽出镜像与 tag** → `image:`。
2. **抽出端口** → `ports:`，数组，每项 `"宿主机端口:容器端口"`，注意加引号。
3. **抽出卷** → `volumes:`，宿主机路径补成绝对路径；命名卷还需要在顶层 `volumes:` 声明。
4. **抽出环境变量** → `environment:`，值建议全部加引号。
5. **抽出运行策略** → `restart:`、`privileged:`、`user:`、`working_dir:` 等布尔/标量字段。
6. **抽出网络与依赖** → `networks:`、`depends_on:`；`--link` 应改写成服务名互访。
7. **抽出命令** → `command:` / `entrypoint:`。这一步最容易被忽略，因为 `docker run img cmd args` 里的 `cmd args` 在 compose 里要单独写。
8. **最后通读一遍**，用 `docker compose config` 打印渲染后的最终配置，和原命令逐项对照。

```mermaid
flowchart TD
    A[拿到一条 docker run 命令] --> B[1 抽出镜像与 tag → image]
    B --> C[2 抽出端口 → ports，加引号]
    C --> D[3 抽出卷 → volumes，宿主机路径补成绝对路径]
    D --> E[4 抽出环境变量 → environment，值加引号]
    E --> F[5 抽出运行策略 → restart / privileged / user / working_dir]
    F --> G[6 抽出网络与依赖 → networks / depends_on<br/>--link 改写成服务名互访]
    G --> H[7 抽出镜像后的命令 → command / entrypoint]
    H --> I[8 docker compose config 渲染并逐项对照原命令]
    I --> J{与原命令一致?}
    J -->|否| K[回到对应步骤修正]
    K --> I
    J -->|是| L[docker compose up -d<br/>ps / logs 验证行为]
    L --> M[确认无误后再归档原命令]
```

图解说明：

- 顺序是刻意排的：**从最容易识别的镜像开始，逐步吃掉参数**，避免在长命令里反复扫描。
- 第 7 步（`command`）是漏项重灾区，因为参数藏在镜像名后面，形式上不像「选项」。
- 最后一环 `docker compose config` 是校验关键：它会完成变量替换与路径补全，打印出真正提交给引擎的配置。

### 3.4 多容器场景：从「几条 run」到「一份 compose」

这是转换真正的价值所在。下面演示把一个「应用 + PostgreSQL」的两条 run 命令合并成一份 compose：

```bash
# 原来的两条命令
docker run -d --name pgdb -e POSTGRES_PASSWORD=1 \
  -v /data9/postgresql/data:/var/lib/postgresql/data postgres:10

docker run -d --name app -p 8080:8080 \
  -e DB_HOST=pgdb -e DB_PASSWORD=1 \
  --link pgdb:pgdb myapp:1.0
```

转换为：

```yaml
# compose.yaml
services:
  pgdb:
    image: postgres:10
    environment:
      POSTGRES_PASSWORD: "1"                 # 敏感值建议改用 env_file 或变量替换
    volumes:
      - /data9/postgresql/data:/var/lib/postgresql/data
    restart: unless-stopped
    healthcheck:                             # 可选：让依赖方等数据库真正就绪
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  app:
    image: myapp:1.0
    ports:
      - "8080:8080"
    environment:
      DB_HOST: pgdb                           # 直接用服务名做主机名
      DB_PASSWORD: "1"
    depends_on:
      - pgdb
    restart: unless-stopped
```

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as docker compose
    participant D as pgdb 容器
    participant A as app 容器
    U->>C: docker compose up -d
    C->>C: 创建网络 项目名_default
    C->>D: 启动 pgdb（depends_on 声明它在前）
    C->>A: 启动 app（容器进程已起）
    Note over D: postgres 仍在初始化<br/>此时端口可能还不通
    loop 每 interval 秒
        C->>D: healthcheck: pg_isready
        D-->>C: 退出码 0 → healthy
    end
    Note over A: 若用 condition: service_healthy<br/>则 app 会等到这一刻才启动
    A->>D: DB_HOST=pgdb（服务名 DNS 解析）
    D-->>A: 连接成功
```

图解说明：

- `depends_on` 只保证**启动顺序**，不保证**就绪**；数据库启动到能接受连接之间有一段空窗。
- 加 `healthcheck` + `depends_on: {pgdb: {condition: service_healthy}}` 才能把「先启动」升级成「先就绪」（该写法要求 compose 版本支持）。
- 退一步的做法是在应用侧写连接重试——这比依赖编排层的就绪语义更可控，也是生产上的常见选择。

要点：

- **不再需要 `--link`**。Compose 会为项目创建默认桥接网络，同网络内的服务可以用「服务名」作为主机名互相解析（Docker 内置 DNS）。`--link` 属于历史遗留机制，新配置不推荐使用。
- **`depends_on` 只保证「先启动」，不保证「先就绪」**。数据库这类有启动耗时的服务，要么在应用侧加重试，要么给被依赖方配 `healthcheck` 并用 `depends_on: { pgdb: { condition: service_healthy } }`（该写法要求 compose 文件版本支持，**以具体版本为准**）。
- **`container_name` 被省略了**，这样 `docker compose up --scale app=3` 才能起多个副本。

### 3.5 变量替换：把写死的值抽出来

专业做法不是把所有值硬编码进 YAML，而是用环境变量 + `.env`：

```yaml
# compose.yaml
services:
  rancher:
    image: rancher/rancher:${RANCHER_TAG}
    ports:
      - "${HTTP_PORT}:80"
      - "${HTTPS_PORT}:443"
    volumes:
      - ${RANCHER_DATA}:/var/lib/rancher/
    restart: always
```

```bash
# .env（与 compose.yaml 同目录，Compose 会自动加载）
RANCHER_TAG=v2.7.0-rc1-linux-amd64
HTTP_PORT=80
HTTPS_PORT=443
RANCHER_DATA=/home/rancher_date
```

```text
  compose.yaml                        .env（与 compose.yaml 同目录）
  image: rancher/rancher:${RANCHER_TAG}     RANCHER_TAG=v2.7.0-rc1-linux-amd64
  ports: ["${HTTP_PORT}:80"]                HTTP_PORT=80
  volumes: [${RANCHER_DATA}:/var/lib/rancher/]  RANCHER_DATA=/home/rancher_date
            |                                         |
            +------------> 变量替换 <-------------------+
                          |
                   docker compose config 渲染出最终值
                          |
        image: rancher/rancher:v2.7.0-rc1-linux-amd64
        ports: ["80:80"]
        volumes: [/home/rancher_date:/var/lib/rancher/]

  未定义变量 → 默认替换成空字符串 + 警告（最隐蔽的坑）
  ${VAR:?err} → 变量缺失直接报错退出（推荐用于必填项）
  ${VAR:-default} → 缺失时用默认值
```

图解说明：

- 变量替换发生在**提交给引擎之前**，所以 YAML 里看到的是模板，`docker compose config` 看到的才是最终生效值。
- 未定义变量默认变成空串是最危险的：端口可能变成 `:80`、卷路径可能变成 `:/var/lib/rancher/`，命令照样能执行但语义完全错了。
- 必填项用 `${VAR:?err}` 强制校验，可选项用 `${VAR:-default}` 兜底，这两种写法能挡掉绝大多数「跑起来才发现配置不对」的事故。

用 `docker compose config` 可以确认变量是否被正确替换（未定义的变量默认会被替换成空字符串并给出警告，也可以用 `${VAR:?err}` 语法强制要求存在）。

## 四、典型示例与输出说明

### 4.1 用 composerize 转换一条简单命令

```bash
$ composerize docker run -d --name web -p 8080:80 -v /srv/html:/usr/share/nginx/html:ro nginx:1.25
```

预期输出（格式可能随版本略有差异）：

```yaml
version: '3.3'
services:
  web:
    image: nginx:1.25
    container_name: web
    ports:
      - '8080:80'
    volumes:
      - '/srv/html:/usr/share/nginx/html:ro'
```

输出说明：

- 顶层 `version` 是老版本 composerize 的习惯输出，Compose v2 会忽略它并可能打印一行警告，可以安全删掉。
- `:ro` 这类卷的访问模式被原样保留。
- 工具不保证「语义正确」，只保证「参数不丢」。**转换结果一定要人工复核**，尤其是网络、依赖、资源限制这些它无法推断的东西。

### 4.2 校验转换结果

```bash
# 渲染并打印最终配置（会完成变量替换、路径补全）
docker compose config

# 只做语法与字段校验，不实际连接引擎
docker compose config --quiet
```

如果 `docker compose config` 报错，一般是 YAML 缩进用了 Tab、端口没加引号、或者字段名拼错。

## 五、常见问题与注意事项

1. **`--restart=always` vs `restart: always`**。run 参数是带等号的，compose 字段是「冒号 + 空格」；写成 `restart: always=` 或 `restart: "always"` 里的错拼都会导致启动失败或策略不生效。原文里 `-- restart=always` 的空格是最隐蔽的错误——命令看起来「跑成功了」，其实重启策略没生效。
2. **端口不加引号的坑**。`ports: - 80:80` 在 YAML 里通常没问题，但 `- 8080:8080` 之外的某些写法（比如 `01:80`）可能被解析成八进制或被当成数字序列。**统一加引号**是成本最低的防御。
3. **`container_name` 与 scale 冲突**。指定了 `container_name` 就只能有一个实例，扩容会报名字冲突。生产配置里尽量不写。
4. **`privileged: true` 的风险**。它让容器拥有宿主机几乎全部能力，一旦容器被攻破基本等于宿主机被攻破。能用 `--cap-add` 精确授权就别用 privileged。
5. **相对路径卷**。`- ./data:/data` 在 compose 里相对的是 compose 文件所在目录（不是执行命令的目录）；在 `docker run` 里相对的是当前工作目录。转换时容易搞错，建议统一写成绝对路径或明确以 compose 文件为基准。
6. **镜像 tag 不要用 `latest`**。转换时如果原命令没写 tag，compose 里最好补一个明确版本，否则「同一份 YAML 在不同时间跑出不同环境」。
7. **compose v1 的 `version:` 字段**。v3 之后 `deploy` 相关字段（副本数、资源限制）在非 Swarm 模式下部分不生效，具体行为随版本变化，**以具体版本为准**。如果只在单机跑，直接写 `mem_limit`、`cpus` 这类字段通常更省事。
8. **`docker compose` 不存在**。说明装的是老版本 Docker Engine 或只装了 v1，需要安装 Compose v2 插件，见本目录的《Docker-Compose 安装》笔记。
9. **转换后不要急着删原命令**。建议先 `docker compose up -d` 跑通、`docker compose ps` 确认端口和卷一致、`docker compose logs` 确认应用正常，再把原命令归档。

```mermaid
flowchart TD
    A[compose 启动/转换出问题] --> B{卡在哪一步?}
    B -->|docker compose: command not found| C[没装 v2 插件<br/>见《docker-compose 安装》]
    B -->|config 报 YAML 错误| D{具体症状}
    D -->|缩进报错| E[检查是否用了 Tab / 层级错位]
    D -->|端口被解析成数字| F[ports 统一加引号]
    D -->|undefined network / volume| G[顶层 networks/volumes 没声明]
    B -->|up 时端口 already allocated| H[宿主机端口被占<br/>docker ps 查占用方或改端口]
    B -->|重启策略没生效| I{写成了哪种?}
    I -->|-- restart=always 带空格| J[参数被当成镜像后参数<br/>改成 --restart=always / restart: always]
    I -->|restart: always=| K[compose 字段不能带等号]
    B -->|scale 报名字冲突| L[写了 container_name<br/>删掉才能多副本]
    B -->|卷挂载后目录为空| M[宿主机相对路径基准变了<br/>compose 以文件所在目录为基准]
```

图解说明：

- 排错先按「卡在哪一步」分叉：`config` 阶段是语法/字段问题，`up` 阶段是资源冲突或运行时问题。
- `-- restart=always` 这种「看起来跑成功了但策略没生效」是最隐蔽的，验证方式是用 `docker inspect` 看 `RestartPolicy`。
- 相对路径基准的变化（compose 以 compose 文件目录为基准，`docker run` 以当前工作目录为基准）是转换时最容易踩的坑，统一写绝对路径可规避。

## 六、小结

- `docker run` 适合一次性验证，`docker compose` 适合可复现、可评审、可多容器编排的长期配置。
- 转换的本质是**参数到字段的映射**：`--name`→`container_name`、`-p`→`ports`、`-v`→`volumes`、`-e`→`environment`、`--restart`→`restart`、`--privileged`→`privileged`，再加一个 `image`。
- `composerize` 可以把机械劳动自动化，但结果必须人工复核，特别是 `--link`→网络、`depends_on` 的就绪语义、资源限制这些它推断不了的部分。
- 写完一定用 `docker compose config` 校验，用 `docker compose up -d` + `ps`/`logs` 验证行为与原命令一致。
- 硬编码的值抽到 `.env`，敏感信息用 `env_file` 或 secret，镜像 tag 写死版本号——这三点是「专业配置」和「能跑的脚本」之间的分水岭。

## 相关笔记

- [docker 基础概念](docker-basic-concepts.md)
- [docker 安装(linux)](docker-install-linux.md)
- [docker 执行容器内命令](docker-exec-in-container.md)
- [docker 装 sonar](docker-install-sonar.md)
- [docker-compose 安装](docker-compose-install.md)
