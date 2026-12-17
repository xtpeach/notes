---
title: Docker 装 sonar
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker 装 sonar

Docker 装 sonar

> **一句话**：用 Docker 起 SonarQube 只有三件事要办对——数据库里得有 `sonar` 库、SonarQube 能解析到数据库主机名、宿主机 `vm.max_map_count` 得够大；其余都是细节。

## 一、背景：SonarQube 是什么

**SonarQube**（简称 Sonar）是一款开源的**代码质量与安全分析平台**。它通过静态代码分析，统计代码中的 Bug、代码异味（Code Smell）、安全漏洞、重复代码、圈复杂度，并给出测试覆盖率等技术债指标，支持 Java、C#、Python、JavaScript、TypeScript、Go、C/C++ 等多种语言（部分语言通过插件扩展）。

它在团队里的典型位置：

- 开发提交代码 / 发起 PR → CI 流水线（Jenkins / GitLab CI / GitHub Actions）触发 **SonarScanner** 扫描 → 扫描结果上报给 **SonarQube Server** → 写入 **数据库** → 在 Web 界面展示看板与质量门禁（Quality Gate）结果 → 不达标则阻断合并。

```mermaid
flowchart LR
    A[开发者提交 / PR] --> B[CI 流水线]
    B --> C[SonarScanner<br/>本地或 CI 节点]
    C -->|上报扫描报告| D[SonarQube Server<br/>容器 sonarqube]
    D --> D1[Web 进程<br/>:9000]
    D --> D2[Compute Engine<br/>计算引擎]
    D --> D3[Elasticsearch<br/>内置索引]
    D2 -->|读写元数据| E[(PostgreSQL<br/>容器 pgdb)]
    D3 -.->|索引文件 mmap| F[宿主机内核<br/>vm.max_map_count]
    D1 --> G[浏览器看板<br/>Quality Gate]
    G -->|不达标| H[阻断合并]
```

图解说明：

- SonarScanner **不部署在容器里**，它跑在 CI 节点或开发机上，只负责把扫描结果 POST 给 Server。
- Server 内部其实是三个进程（Web / Compute Engine / Elasticsearch）打包在一个镜像里，其中 Elasticsearch 依赖宿主机内核参数，这是容器化部署最常见的启动失败点。
- 数据库只被 Server 读写，Scanner 从不直连数据库——所以数据库端口完全没必要暴露到宿主机。

### 1.1 组件构成

| 组件 | 作用 | 本篇是否需要部署 |
| --- | --- | --- |
| SonarQube Server | Web 服务 + 计算引擎 + 内置 Elasticsearch 索引 | 是（容器 `sonarqube`） |
| 数据库 | 存储规则、项目、问题、快照等元数据 | 是（容器 `postgres`/`pgdb`） |
| SonarScanner | 客户端扫描器，在 CI 或本地跑 | 否（本篇不涉及） |
| 插件 | 语言规则、第三方集成等 | 可选，放入 `extensions` 目录 |

要点：

- **SonarQube 7.9 LTS 及之后版本不再支持 MySQL，官方只支持 PostgreSQL**。这正是本篇用 `postgres:10` 的原因。后续大版本对 PostgreSQL 的最低版本要求会提高（8.x、9.x 各有不同要求），**具体兼容矩阵以你使用的 SonarQube 版本的官方文档为准**。
- SonarQube Server 内部用 **Elasticsearch** 做索引，所以它对内核参数有硬性要求（见第三节），这是容器化部署最常见的启动失败原因。

## 二、获取镜像与启动

### 2.1 获取镜像

```bash
docker pull postgres:10
docker pull sonarqube:7.9.1-community
```

说明：

- `sonarqube:7.9.1-community` 是社区版（Community Edition，免费）。另有 Developer / Enterprise 版本，镜像 tag 不同。
- 不写 tag 默认拉 `latest`。**建议固定版本号**，避免「过两个月重新部署变成另一个大版本」。本篇固定为 `7.9.1-community`。
- 拉取完成后可以 `docker images` 确认。

### 2.2 方式一：直接用宿主机 IP 互联（原始笔记的第一组命令）

```bash
docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=1 --name postgres postgres:10

docker run -d -p 9000:9000 \
  -e "SONARQUBE_JDBC_URL=jdbc:postgresql://192.168.114.131:5432/sonar" \
  -e "SONARQUBE_JDBC_USERNAME=postgres" \
  -e "SONARQUBE_JDBC_PASSWORD=1" \
  --name sonarqube sonarqube:7.9.1-community
```

这条链路的思路是：**把 PostgreSQL 的 5432 端口映射到宿主机，SonarQube 通过宿主机 IP `192.168.114.131` 访问数据库**。

```text
方式一：绕宿主机 IP 互联（绕远路，且 IP 硬编码）

   [sonarqube 容器]                      [postgres 容器]
   ┌──────────────────┐                 ┌──────────────────┐
   │ JDBC:            │                 │  5432            │
   │ 192.168.114.131  │                 │  库: postgres     │
   │ :5432/sonar      │                 │  (没有 sonar 库!)  │
   └────────┬─────────┘                 └────────▲─────────┘
            │                                    │
            │  出容器 → 回到宿主机 → 再进容器      │ -p 5432:5432
            └──────────► ┌──────────────────┐ ───┘
                         │  宿主机 eth0     │
                         │ 192.168.114.131  │
                         └──────────────────┘
                         ⚠ 数据库端口对整个局域网敞开
```

图解说明：

- 数据包要「出容器 → 回到宿主机网卡 → 再进另一个容器」，多绕一圈，且完全依赖宿主机 IP 写死。
- 数据库的 5432 被 `-p` 暴露到宿主机所有网卡，局域网内任何机器都能尝试连接。
- 最大的坑不在网络而在**库名**：JDBC URL 写 `/sonar`，而 `postgres:10` 只建了 `postgres` 库，SonarQube 启动时必然连不上。

需要注意的问题：

1. **数据库 `sonar` 必须存在**。`postgres:10` 只设置了 `POSTGRES_PASSWORD`，此时默认用户是 `postgres`、默认数据库也是 `postgres`（`POSTGRES_DB` 未设置时，默认库名等于 `POSTGRES_USER`）。但 JDBC URL 里写的是 `/sonar`，这个库**并不存在**，SonarQube 启动时会报连接失败。两种修法：
   - 启动时加上 `-e POSTGRES_DB=sonar` 让容器自动建库；
   - 或启动后手工建库：`docker exec -it postgres psql -U postgres -c "CREATE DATABASE sonar OWNER postgres;"`。
2. **宿主机 IP 是硬编码的**。换机器、换网络就失效；容器重启后如果用 `--restart` 策略漂移，IP 也可能变。
3. **数据库端口暴露在宿主机上**（`-p 5432:5432`），局域网内所有人都能连，安全风险高。生产环境不建议把数据库端口映射出去。
4. **密码明文写在命令里**。会留在 shell 历史和 `docker inspect` 输出中。应该用 `-e SONARQUBE_JDBC_PASSWORD` 从环境变量文件读取，或用 compose 的 `env_file`/secret。

### 2.3 方式二：用命名容器 + `--link`（原始笔记的第二组命令，推荐结构）

```bash
docker run --name pgdb \
  -e POSTGRES_USER=sonar \
  -e POSTGRES_PASSWORD=sonar \
  -p 5432:5432 \
  -v /data9/postgresql/data:/var/lib/postgresql/data \
  -d postgres

docker run --name sq \
  --link pgdb \
  -e SONARQUBE_JDBC_USERNAME=sonar \
  -e SONARQUBE_JDBC_PASSWORD=sonar \
  -e SONARQUBE_JDBC_URL=jdbc:postgresql://pgdb:5432/sonar \
  -p 9000:9000 \
  -v /data9/sonarqube/data:/opt/sonarqube/data \
  -v /data9/sonarqube/extensions:/opt/sonarqube/extensions \
  -v /data9/sonarqube/logs:/opt/sonarqube/logs \
  -d sonarqube
```

这组命令做了几件重要的事：

1. **数据库账号与库名对齐**。`POSTGRES_USER=sonar` 会让 postgres 镜像自动创建一个名为 `sonar` 的超级用户，**并且自动创建一个同名的数据库 `sonar`**（因为没有设置 `POSTGRES_DB`）。所以 JDBC URL 里的 `/sonar` 正好存在 —— 这是这组命令比方式一更「自洽」的地方。
2. **`--link pgdb`**：把 `pgdb` 容器的网络信息注入到 `sq` 容器的 `/etc/hosts` 中，于是 `jdbc:postgresql://pgdb:5432/sonar` 里的主机名 `pgdb` 能被解析。**不再依赖宿主机 IP**。
3. **数据持久化**。`/data9/postgresql/data` 存数据库文件，`/data9/sonarqube/{data,extensions,logs}` 分别存 SonarQube 的内置数据、插件与扩展、日志。容器删了重建，配置、插件、历史分析数据都还在。

三个 SonarQube 目录的分工：

| 容器内路径 | 内容 | 是否必须持久化 |
| --- | --- | --- |
| `/opt/sonarqube/data` | Elasticsearch 索引、内部数据 | 建议（否则重建后要重新索引） |
| `/opt/sonarqube/extensions` | 插件（语言包、规则包）与扩展 | 建议（否则装过的插件全丢） |
| `/opt/sonarqube/logs` | 各组件日志 | 建议（排查问题需要） |
| `/opt/sonarqube/conf` | 配置文件 `sonar.properties` | 按需（用环境变量时可不挂） |

> 提示：`**/opt/sonarqube/temp**` 一般不需要持久化；它存放临时文件，重建后自动生成。

```text
挂载映射一览（左边宿主机，右边容器内）

  宿主机 /data9                          容器内
  ├─ postgresql/data  ──────────────────►  pgdb:/var/lib/postgresql/data
  │                                        （库文件，丢了就全没了）
  ├─ sonarqube/data   ──────────────────►  sq:/opt/sonarqube/data
  │                                        （ES 索引，重建要重新索引）
  ├─ sonarqube/extensions ──────────────►  sq:/opt/sonarqube/extensions
  │                                        └─ plugins/  ← 插件 jar 丢这里
  └─ sonarqube/logs   ──────────────────►  sq:/opt/sonarqube/logs
                                           （排查启动失败必看）

  容器重建（docker rm + docker run）后：
    宿主机目录还在 → 配置/插件/历史数据全保留
    宿主机目录删了 → 一切归零，SonarQube 回到「首次启动」状态
```

图解说明：

- 四个目录里**只有 `postgresql/data` 是真正不可丢的**，其余三个丢了只是「重新索引 / 重装插件 / 没历史日志」，业务数据不丢。
- `extensions/plugins/` 是手工装插件的落点，因为目录被挂载，jar 丢到宿主机就等于进了容器，重启即可生效。
- 容器销毁与数据销毁是两件事：`docker rm` 只删容器层，挂载出去的宿主机目录纹丝不动。

### 2.4 `--link` 的替代：自定义网络或 Docker Compose

`--link` 是 Docker 早期（Docker 1.x 时代）的容器互联机制，**官方已不推荐**，新配置应使用自定义桥接网络（自带 DNS 解析）或 Docker Compose。

**自定义网络写法**（保持与原始命令相同的语义，但更规范）：

```bash
# 1) 建一个自定义桥接网络
docker network create sonar-net

# 2) 数据库接入网络（不再需要 -p 暴露到宿主机）
docker run -d --name pgdb --network sonar-net \
  -e POSTGRES_USER=sonar \
  -e POSTGRES_PASSWORD=sonar \
  -v /data9/postgresql/data:/var/lib/postgresql/data \
  postgres:10

# 3) SonarQube 接入同一网络，用容器名 pgdb 访问数据库
docker run -d --name sq --network sonar-net \
  -e SONARQUBE_JDBC_USERNAME=sonar \
  -e SONARQUBE_JDBC_PASSWORD=sonar \
  -e SONARQUBE_JDBC_URL=jdbc:postgresql://pgdb:5432/sonar \
  -p 9000:9000 \
  -v /data9/sonarqube/data:/opt/sonarqube/data \
  -v /data9/sonarqube/extensions:/opt/sonarqube/extensions \
  -v /data9/sonarqube/logs:/opt/sonarqube/logs \
  sonarqube:7.9.1-community
```

**Docker Compose 写法**（更适合长期维护）：

```yaml
# compose.yaml
services:
  pgdb:
    image: postgres:10
    container_name: pgdb
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar        # 生产环境请用 env_file 或 secret
    volumes:
      - /data9/postgresql/data:/var/lib/postgresql/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sonar"]
      interval: 10s
      timeout: 5s
      retries: 5

  sonarqube:
    image: sonarqube:7.9.1-community
    container_name: sonarqube
    depends_on:
      - pgdb
    environment:
      SONARQUBE_JDBC_URL: jdbc:postgresql://pgdb:5432/sonar
      SONARQUBE_JDBC_USERNAME: sonar
      SONARQUBE_JDBC_PASSWORD: sonar
    ports:
      - "9000:9000"
    volumes:
      - /data9/sonarqube/data:/opt/sonarqube/data
      - /data9/sonarqube/extensions:/opt/sonarqube/extensions
      - /data9/sonarqube/logs:/opt/sonarqube/logs
    restart: unless-stopped
```

```bash
docker compose up -d
docker compose logs -f sonarqube
```

注意 Compose 里**不需要写 `links`**：同一项目内的服务自动处在同一个默认网络，可以直接用服务名（`pgdb`）解析。

```mermaid
flowchart TD
    A[sonarqube 怎么找到 pgdb?] --> B{三种做法}
    B --> B1[方式一<br/>宿主机 IP + -p 5432]
    B --> B2[方式二<br/>--link pgdb]
    B --> B3[方式三<br/>自定义网络 / Compose]
    B1 --> C1[写死 IP<br/>暴露 DB 端口<br/>换机器即失效]
    B2 --> C2[注入 /etc/hosts<br/>容器名可解析<br/>官方已不推荐]
    B3 --> C3[内置 DNS 解析<br/>DB 不出容器<br/>配置可版本化]
    C1 --> D[旧笔记写法]
    C2 --> D
    C3 --> E[新项目推荐]
```

图解说明：

- 三种方式解决的是同一个问题——**容器名/地址解析**，差别只在解析机制和暴露面。
- `--link` 本质是往 `/etc/hosts` 里塞一条记录，它不提供网络隔离，也不做服务发现，所以被自定义网络取代。
- 自定义网络和 Compose 都用 Docker 内置 DNS，容器名直接可解析，且数据库可以完全不映射端口，暴露面最小。

| 维度 | 宿主机 IP | `--link` | 自定义网络 / Compose |
| --- | --- | --- | --- |
| 依赖宿主机 IP | 是（硬编码） | 否 | 否 |
| 数据库是否暴露 | 是（`-p 5432:5432`） | 是（原命令带 `-p`） | 否（可不映射） |
| 解析机制 | 走宿主机网络栈 | `/etc/hosts` 注入 | Docker 内置 DNS |
| 官方态度 | — | 已不推荐 | 推荐 |
| 配置可版本化 | 否（散在命令行） | 否 | 是（compose.yaml） |

### 2.5 SonarQube 的环境变量约定

SonarQube 官方镜像支持用环境变量覆盖 `sonar.properties` 里的配置，规则是：

- 把属性名转成大写、`.` 换成 `_`；
- 例如 `sonar.jdbc.url` → `SONARQUBE_JDBC_URL`；`sonar.jdbc.username` → `SONARQUBE_JDBC_USERNAME`；`sonar.jdbc.password` → `SONARQUBE_JDBC_PASSWORD`。

其他常用变量（**可用项随版本变化，以具体版本为准**）：

| 环境变量 | 对应属性 | 说明 |
| --- | --- | --- |
| `SONARQUBE_JDBC_URL` | `sonar.jdbc.url` | 数据库连接串 |
| `SONARQUBE_JDBC_USERNAME` | `sonar.jdbc.username` | 数据库用户名 |
| `SONARQUBE_JDBC_PASSWORD` | `sonar.jdbc.password` | 数据库密码 |
| `SONARQUBE_JDBC_DRIVER` | `sonar.jdbc.driver` | JDBC 驱动类名，通常不用改 |
| `SONARQUBE_WEB_JAVAOPTS` | `sonar.web.javaOpts` | Web 进程 JVM 参数（调内存） |
| `SONARQUBE_CE_JAVAOPTS` | `sonar.ce.javaOpts` | 计算引擎 JVM 参数 |
| `SONARQUBE_SEARCH_JAVAOPTS` | `sonar.search.javaOpts` | Elasticsearch JVM 参数 |
| `SONAR_WEB_HOST` / `SONAR_WEB_PORT` | `sonar.web.host/port` | Web 监听地址与端口 |

## 三、报错解决方法：vm.max_map_count

### 3.1 问题现象

SonarQube 容器启动后很快退出，`docker ps` 里看不到它，`docker ps -a` 显示 `Exited`，日志里通常能看到 Elasticsearch 相关的 bootstrap check 失败（关键词 `max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]`）。这是因为 SonarQube 内置的 Elasticsearch 需要更大的内存映射区域数。

```mermaid
sequenceDiagram
    participant U as 你
    participant D as Docker 引擎
    participant S as sonarqube 容器
    participant K as 宿主机内核
    U->>D: docker run -d sonarqube:7.9.1-community
    D->>S: 创建并启动容器
    S->>S: 启动 Elasticsearch 子进程
    S->>K: 读取 vm.max_map_count（容器共享宿主机内核）
    K-->>S: 65530 / 65536
    S->>S: bootstrap check 失败：至少需要 262144
    S->>D: 进程退出
    D-->>U: docker ps 看不到，docker ps -a 显示 Exited
    Note over U,K: 修复：宿主机 sysctl -w vm.max_map_count=262144
    U->>K: sysctl -w vm.max_map_count=262144
    U->>D: docker start sonarqube
    D->>S: 再次启动
    S->>K: 读取 vm.max_map_count
    K-->>S: 262144
    S-->>U: SonarQube is up
```

图解说明：

- 容器和宿主机**共用同一个内核**，所以 `vm.max_map_count` 在容器里「设置」是无效的，必须改宿主机。
- 失败发生在 Elasticsearch 的 bootstrap check 阶段，早于 Web 端口监听，所以现象是「容器秒退」而不是「页面打不开」。
- `sysctl -w` 只影响当前内核，重启后回滚，必须写进 `/etc/sysctl.conf` 或 `/etc/sysctl.d/*.conf` 并重载，否则下次重启同样的坑再踩一遍。

### 3.2 检查系统 vm.max_map_count 设置值

```bash
[root@localhost /]#  sysctl -a | grep vm.max_map_count
vm.max_map_count = 65536
```

说明：`vm.max_map_count` 是 Linux 内核参数，表示**一个进程可以拥有的最大内存映射区域数**（memory map areas）。默认值在很多发行版上是 `65530`（部分系统显示 `65536`）。Elasticsearch 用 mmap 加载索引文件，需要至少 `262144`，SonarQube 直接沿用了这个要求。

**这个参数必须在宿主机上设置**（容器共享宿主机内核），在容器内设置是无效的。

### 3.3 更改系统 vm.max_map_count 设置值

```bash
[root@localhost /]# sysctl -w vm.max_map_count=262144
vm.max_map_count = 262144
```

### 3.4 再次查看

```bash
[root@localhost /]#   sysctl -a | grep vm.max_map_count
vm.max_map_count = 262144
```

### 3.5 启动 SonarQube

```bash
[root@localhost /]# docker start sonarqube
sonarqube

[root@localhost /]# docker ps
```

`docker start sonarqube` 会输出容器名，随后 `docker ps` 应能看到 `sonarqube` 处于 `Up` 状态。

### 3.6 让参数永久生效

`sysctl -w` 只对**当前运行中的内核**生效，**重启宿主机后会恢复默认值**，SonarQube 又会启动失败。持久化方式：

```bash
# 方式一：写入 /etc/sysctl.conf
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# 方式二：新建独立配置片段（更清晰，推荐）
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-sonarqube.conf
sudo sysctl --system
```

两种方式都需要重新加载才会对当前内核生效（`sysctl -p` 或 `sysctl --system`）。

### 3.7 用容器启动参数自动设置

官方镜像提供了 `sonar embedded search` 的替代做法：可以在 `docker run` 时加 `--sysctl` 让容器拥有自己的 sysctl 命名空间（需要内核支持）：

```bash
docker run -d --name sonarqube \
  --sysctl vm.max_map_count=262144 \
  ... 其他参数 ...
  sonarqube:7.9.1-community
```

注意：

- `--sysctl` 不是所有参数都能设置，`vm.max_map_count` 属于「必须在宿主机级别设置」的参数之一（它与内核内存管理相关，不属于 namespaced sysctl）。**实际是否生效与内核版本、Docker 版本有关，以实测为准**；最稳妥的仍是宿主机 `sysctl` + 持久化配置。
- 另外一种思路是给容器加 `--ulimit`，但它管的是文件句柄等限制，**不能替代 `vm.max_map_count`**。

## 四、验证与日常使用

### 4.1 查看启动状态

```bash
# 容器是否在跑
docker ps

# 跟随日志（首次启动要建库、建索引，通常要等 1–3 分钟）
docker logs -f sonarqube

# 看健康状态
docker inspect --format '{{.State.Status}} / {{.State.Health.Status}}' sonarqube
```

日志里出现类似 `SonarQube is up`（不同版本措辞略有差异）就说明启动完成。这期间 Web 界面会显示「SonarQube 正在启动」，属正常现象。

### 4.2 访问 Web 界面

浏览器打开 `http://<宿主机IP>:9000`。默认管理员账号密码是 **`admin` / `admin`**，**首次登录必须修改密码**。

### 4.3 在数据库容器里验证库表

```bash
# 进入 psql 交互
docker exec -it pgdb psql -U sonar -d sonar

# 列出表（SonarQube 启动后会创建大量表）
docker exec -it pgdb psql -U sonar -d sonar -c "\dt"

# 看库列表
docker exec -it pgdb psql -U sonar -d postgres -c "\l"
```

### 4.4 安装插件

把插件 jar 放到宿主机 `/data9/sonarqube/extensions/plugins/` 下（因为该目录被挂载进容器），然后重启：

```bash
# 假设已下载 plugin.jar 到宿主机目录
cp ~/plugin.jar /data9/sonarqube/extensions/plugins/
docker restart sonarqube
```

也可以用 `docker cp` 拷进容器（但容器重建会丢），或者用 SonarQube Web 界面的「Marketplace」在线安装（需要能访问外网）。

### 4.5 备份

```bash
# 停止写入后备份数据库（逻辑备份）
docker exec -t pgdb pg_dump -U sonar sonar > sonar_$(date +%F).sql

# 备份持久化目录
tar czf sonarqube_data_$(date +%F).tar.gz /data9/sonarqube/data \
  /data9/sonarqube/extensions
```

### 4.6 停止与清理

```bash
docker stop sonarqube pgdb
docker rm sonarqube pgdb          # 删除容器，宿主机 /data9 下的数据保留
docker network rm sonar-net       # 若用了自定义网络
# 彻底清理（危险）：
# docker rm -v ...  /  rm -rf /data9/sonarqube /data9/postgresql
```

## 五、常见问题与注意事项

```mermaid
flowchart TD
    A[访问不了 / 容器异常] --> B{docker ps -a 状态?}
    B -->|Exited 秒退| C[docker logs sonarqube]
    B -->|Up 但页面打不开| H{宿主机端口通吗?}
    C --> D{日志关键词}
    D -->|max_map_count too low| E[宿主机 sysctl 调大 + 持久化]
    D -->|database does not exist| F[建 sonar 库 / POSTGRES_DB=sonar]
    D -->|password authentication failed| G[核对账号密码<br/>注意两套命令别混用]
    D -->|Connection refused pgdb| I[数据库容器没起来<br/>或主机名写错]
    H -->|不通| J[检查 -p 映射与防火墙/安全组]
    H -->|通但 502/启动中| K[首次启动建库建索引<br/>等 1-3 分钟]
    H -->|通但无响应| L[docker logs 看 Web 进程报错]
```

图解说明：

- 「Exited 秒退」和「Up 但访问不了」是两类完全不同的问题，前者看日志里的**关键词**，后者先查**端口映射与防火墙**。
- 日志关键词基本能直接定位：`max_map_count` → 内核参数；`does not exist` → 库名；`authentication failed` → 账号密码；`Connection refused` → 数据库没起或主机名错。
- 首次启动慢是正常的，Web 界面显示「正在启动」期间不要急着重启，重启只会让建索引重新来一遍。

1. **容器几秒就退出**。先看 `docker logs sonarqube`。最常见两类原因：一是 `vm.max_map_count` 太小（见第三节）；二是数据库连不上（账号、密码、库名、主机名不对，或数据库还没起来）。
2. **`Database does not exist` / `FATAL: database "sonar" does not exist`**。数据库里没有 `sonar` 库。用 `-e POSTGRES_DB=sonar` 启动 postgres，或手工 `CREATE DATABASE sonar`。
3. **账号密码不匹配**。方式一里 postgres 用默认的 `postgres` 用户、密码 `1`，而方式二里是 `sonar`/`sonar`。两套命令的账号体系不同，**不要混用**。另外注意：postgres 镜像的 `POSTGRES_PASSWORD` 只在**数据目录为空（首次初始化）**时生效；一旦 `/data9/postgresql/data` 里已有数据，改环境变量**不会**改密码。
4. **权限问题（`Permission denied` / `failed to create ... `）**。SonarQube 镜像默认以非 root 用户（UID 1000，名为 `sonarqube`）运行，绑定挂载的宿主机目录必须对该用户可写。解决：
   ```bash
   # 宿主机上授权（按镜像实际 UID/GID，以具体版本为准）
   sudo chown -R 1000:1000 /data9/sonarqube
   # 或用命名卷代替绑定挂载
   ```
5. **端口冲突**。9000 被占用时改映射，例如 `-p 19000:9000`。
6. **内存不足 / OOM**。SonarQube 至少需要 2 GB 内存（不同版本要求不同，**以具体版本为准**）。机器内存紧张时调小 JVM 堆：`-e SONARQUBE_WEB_JAVAOPTS="-Xms512m -Xmx512m"`，同时限制容器 `-m 2g`。容器被 OOM Kill 时 `docker inspect` 里能看到 `OOMKilled: true`。
7. **数据库版本不兼容**。SonarQube 7.9 LTS 支持 PostgreSQL 9.6–11 这类范围（用 `postgres:10` 正好在范围内）；但 8.x/9.x 对 PostgreSQL 最低版本要求更高。**升级 SonarQube 前务必核对其官方支持的数据库矩阵**。
8. **不要用 `latest` 做生产**。`sonarqube:latest` 会随大版本变化，升级需要按官方升级指南走，不能直接换 tag。
9. **不要把数据库端口暴露到公网**。`-p 5432:5432` 只是原始笔记的写法，正确的做法是让数据库只待在内部网络里，只暴露 SonarQube 的 9000。
10. **密码不要写在命令行**。用 `env_file`、compose 的 `secrets`、或宿主机环境变量，避免泄露到 shell 历史、`docker inspect` 和 CI 日志。
11. **时区与中文**。日志时间默认 UTC；分析中文项目时注意文件编码，SonarScanner 侧按项目配置编码。
12. **升级顺序**。先升级数据库（如需要），再升级 SonarQube，并且逐个大版本（LTS）升级，不要跳版本。升级前备份数据库与 `extensions` 目录。

## 六、小结

- SonarQube = **Server（含内置 Elasticsearch）+ PostgreSQL 数据库 + Scanner（客户端）**；7.9 LTS 起不再支持 MySQL。
- 部署关键是三件事：**数据库里有 `sonar` 库且账号密码对得上**、**SonarQube 能解析到数据库主机名**、**宿主机 `vm.max_map_count >= 262144`**。
- 原始笔记的两组命令分别代表两种互联思路：宿主机 IP（`-p 5432:5432` + 硬编码 IP）与 `--link`（容器名解析）。**新项目应改用自定义网络或 Docker Compose**，`--link` 已不推荐。
- 持久化必挂三个目录：`/opt/sonarqube/data`、`/opt/sonarqube/extensions`、`/opt/sonarqube/logs`，以及数据库的 `/var/lib/postgresql/data`。
- `sysctl -w vm.max_map_count=262144` 只在当前内核生效，**必须写入 `/etc/sysctl.conf` 或 `/etc/sysctl.d/*.conf` 并 `sysctl -p`/`--system` 重载**。
- 生产化要点：固定镜像 tag、不暴露数据库端口、密码走 secret、给足内存并限制容器资源、挂载目录权限按镜像 UID 授权、默认 `admin/admin` 登录后立即改密。

## 相关笔记

- [docker run转 docker-compose](docker-run-to-docker-compose.md)
- [docker 基础概念](docker-basic-concepts.md)
- [docker 安装(linux)](docker-install-linux.md)
- [docker 执行容器内命令](docker-exec-in-container.md)
- [docker-compose 安装](docker-compose-install.md)
