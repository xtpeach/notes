---
title: Nacos集群搭建
notebook: 专业技能
section: Nacos
source: OneNote 本地全文索引导出
---

# Nacos集群搭建

## 一、背景与概述

Nacos（Dynamic Naming and Configuration Service，"Naming" 与 "Configuration" 的前几个字母组合）是阿里巴巴在 2018 年开源的服务中间件，主要提供两大核心能力：

1. **服务注册与发现（Service Discovery）**：服务提供者启动时把自身的地址、端口等元数据注册到 Nacos，服务消费者从 Nacos 拉取服务列表并感知实例上下线，是微服务架构中 RPC 调用的"通讯录"。
2. **配置中心（Configuration Management）**：把应用的可变配置（数据库连接、开关、阈值等）从代码与本地文件中剥离，集中存放在 Nacos，支持动态刷新、灰度发布、多环境隔离。

Nacos 是 Spring Cloud Alibaba 生态的核心组件之一，同时兼容 Dubbo、Kubernetes、gRPC 等多种服务体系。它的部署模式有两种：

- **单机模式（standalone）**：所有数据存放在内嵌的 Derby 数据库中，适合本地开发与测试。
- **集群模式（cluster）**：多个 Nacos 节点组成集群对外提供服务，数据持久化到外置的 MySQL 数据库，是生产环境的标准形态。

单机模式下内嵌 Derby 只能被一个进程独占，天然不支持多节点共享数据，因此**搭建集群前必须先把存储切换为外置 MySQL**，这是集群搭建与单机部署最本质的区别。集群化之后收益非常明显：注册与配置服务不再单点，任一节点宕机客户端会自动切换到其他节点；节点可以滚动升级，运维不停服。

## 二、核心概念与原理

### 2.1 集群为什么至少要 3 个节点

Nacos 集群内部对数据的共识依赖两类协议：

- **Distro 协议**：用于临时实例（ephemeral instance，即心跳保活的实例）的注册数据同步。临时实例走 AP 路线，各节点之间异步复制，追求高可用与低延迟，容忍短暂的数据不一致。每个节点对自己负责的临时实例有"主"责，其他节点转发请求给它，数据在节点间最终一致。
- **JRaft（Raft 的 Java 实现）协议**：用于持久化服务实例、配置数据等需要强一致的内容，走 CP 路线。Raft 依赖多数派投票选举 Leader 并提交日志，**偶数节点不会带来额外容错收益**——2 节点宕掉 1 个就无法形成多数派，而 3 节点同样宕 1 个仍可工作。所以官方推荐**至少 3 个（奇数个）节点**组成集群。

理解了这两条路线，就能理解集群搭建的几个硬性要求的由来：为什么必须外置数据库（配置数据是强一致的，必须共享存储）、为什么要奇数节点（多数派选举）、为什么节点间通信端口要全通（Distro 与 Raft 都依赖节点间互访）。

### 2.2 数据持久化分层

Nacos 的数据分为两类，落库方式不同：

| 数据类型 | 说明 | 存储方式 |
| --- | --- | --- |
| 临时实例数据 | 由客户端心跳维持，超时自动剔除 | 内存 + 节点间同步，不落库 |
| 持久实例 / 配置数据 | 需要长期保存的服务与配置 | 外置 MySQL（集群）或 Derby（单机） |

正因为配置数据要被集群中所有节点共享读写，才要求外置数据库；每个节点都是"无状态 + 共享存储"的设计，节点本身可以随时增减。也因此**数据库的可用性直接决定了集群的可用性**，生产环境务必给 MySQL 配置主从或 MGR 等高可用方案。

### 2.3 配置模型三要素：namespace / group / dataId

Nacos 配置中心的三个定位维度（服务发现也有对应的命名空间与分组概念）：

| 维度 | 默认值 | 用途 |
| --- | --- | --- |
| namespace（命名空间） | public | 隔离环境或租户，如 dev / test / prod 各一个命名空间 |
| group（分组） | DEFAULT_GROUP | 同一环境内的逻辑分组，如不同业务线、不同项目 |
| dataId（配置集 ID） | 无 | 一份具体配置的唯一标识，约定俗成用 应用名-环境.后缀 |

设计原则：**用 namespace 隔离环境、用 group 区分项目**是主流实践；反过来用 group 区分环境则容易混用出错。集群搭建完成后，第一件事就是按团队规范建好命名空间。

### 2.4 端口规划

以发行包默认配置为例（不同版本端口策略有差异，以下以较通用的说法为准，具体以对应版本官方文档为准）：

| 端口 | 用途 |
| --- | --- |
| 8848 | 主端口，HTTP 控制台与 OpenAPI |
| 主端口 + 1000（如 9848） | 2.x 版本客户端 gRPC 通信端口 |
| 主端口 + 1001（如 9849） | 2.x 版本服务端间 gRPC 通信端口 |
| 主端口 - 1000（如 7848） | 集群间 Raft（JRaft）通信端口 |

**注意**：2.x 版本客户端走 gRPC，端口是从主端口**偏移计算**出来的，防火墙/安全组必须同时放行这几个端口，否则会出现"控制台能访问但客户端注册失败"的现象。1.x 版本主要使用 8848 与 7848。

### 2.5 总体架构

生产环境的推荐拓扑：

```
        客户端（微服务应用）
              |
        SLB / VIP / Nginx（可选，统一接入地址）
              |
   +----------+-----------+
   |          |           |
 Nacos-1   Nacos-2    Nacos-3     ← cluster.conf 互相感知
   \          |          /
    \         |         /
        MySQL 主从（外置持久化）
```

- 三个 Nacos 节点通过 `cluster.conf` 文件感知彼此；
- 所有节点共享同一个 MySQL（生产建议主从或高可用架构）；
- 客户端可以直接配置三个节点地址（Nacos SDK 自带故障转移），也可以统一走负载均衡入口。

## 三、搭建步骤详解

### 3.1 环境准备

| 组件 | 要求 |
| --- | --- |
| 操作系统 | Linux（本文以 CentOS 为例） |
| JDK | JDK 8 及以上（2.x 建议更高，以版本要求为准） |
| 数据库 | MySQL 5.6.5+（2.x 建议使用更高版本，集群必须外置） |
| 节点数 | 3 台及以上（奇数） |

规划三台机器，例如：

```text
192.168.1.101  nacos-1
192.168.1.102  nacos-2
192.168.1.103  nacos-3
```

三台机器都提前装好 JDK 并校验 `java -version`；关闭或按需配置防火墙，放行上表端口；建议配置 NTP 时钟同步，避免 Raft 选举与心跳判断因时间偏差出问题。

### 3.2 下载与解压

从 Nacos 官方 GitHub 仓库的 Releases 页面下载对应版本的发行包（例如 `nacos-server-x.y.z.tar.gz`），或使用国内镜像加速：

```bash
# 上传/下载到服务器后解压（版本号以实际使用为准）
tar -zxvf nacos-server-1.4.1.tar.gz -C /usr/local/
cd /usr/local/nacos
ls
# bin/  conf/  data/  logs/  target/
```

目录说明：

- `bin/`：启动与停止脚本（`startup.sh`、`shutdown.sh`）；
- `conf/`：核心配置，包括 `application.properties`、`cluster.conf.example`、SQL 初始化脚本等；
- `logs/`：运行日志。

### 3.3 先单机跑通（可选但推荐）

在正式组集群前，建议先以单机模式验证 JDK、端口等基础环境没有问题：

```bash
sh /usr/local/nacos/bin/startup.sh -m standalone
# 观察日志
tail -f /usr/local/nacos/logs/nacos.log
```

看到启动成功后访问 `http://本机IP:8848/nacos` 确认控制台可用，然后 `sh bin/shutdown.sh` 停止，进入正式配置。这一步排除了 JDK 缺失、端口被占用等环境问题，避免把环境问题和集群配置问题混在一起排查。

### 3.4 初始化 MySQL 数据库

在 MySQL 中创建库并导入初始化脚本：

```sql
CREATE DATABASE nacos_config DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

发行包 `conf/` 目录下自带初始化 SQL（不同版本文件名为 `nacos-mysql.sql` 或 `mysql-schema.sql`，以发行包实际内容为准），导入刚创建的库：

```bash
mysql -uroot -p nacos_config < /usr/local/nacos/conf/nacos-mysql.sql
```

导入成功后库里会出现 `config_info`、`config_info_beta`、`tenant_info`、`users`、`roles` 等表。**集群所有节点都指向这同一个库**，不要再重复导入。

同时建议为 Nacos 创建专用数据库账号，只授予这一个库的增删改查权限：

```sql
CREATE USER 'nacos'@'192.168.1.%' IDENTIFIED BY 'Nacos@2021';
GRANT ALL PRIVILEGES ON nacos_config.* TO 'nacos'@'192.168.1.%';
FLUSH PRIVILEGES;
```

### 3.5 配置 cluster.conf（集群节点列表）

`conf/` 目录下有模板文件 `cluster.conf.example`，复制一份并写入全部节点：

```bash
cd /usr/local/nacos/conf
cp cluster.conf.example cluster.conf
vi cluster.conf
```

内容为每个节点的 IP 与端口，**每行一个**：

```text
192.168.1.101:8848
192.168.1.102:8848
192.168.1.103:8848
```

注意事项：

- 必须写**真实 IP**（或可互相解析的主机名），不要写 `127.0.0.1` 或 `localhost`，否则节点间无法互相识别；
- 所有节点的 `cluster.conf` 内容必须完全一致；
- 如果要修改主端口 8848，注意 2.x 的 gRPC 端口是按偏移量推导的，规划时要一起考虑。

### 3.6 配置数据源（application.properties）

编辑 `conf/application.properties`，找到数据源相关配置段（不同版本的属性名略有差异，以下为 1.x ~ 2.1 常见写法，2.2 起平台属性名可能改为 `spring.sql.init.platform`，**以发行包内注释为准**）：

```properties
### 指定使用 mysql 作为外置数据源（2.2+ 版本属性名可能不同）
spring.datasource.platform=mysql

### 数据库实例个数
db.num=1

### 第一个实例的连接信息
db.url.0=jdbc:mysql://192.168.1.100:3306/nacos_config?characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useSSL=false
db.user.0=nacos
db.password.0=Nacos@2021
```

要点：

- `db.num` 表示 MySQL 实例个数，单库写 1；主从等生产形态可按官方文档配置多个实例；
- 建议为 Nacos 单独建一个权限受限的数据库账号，不要直接用 root；
- 旧版本 Nacos 自带的 MySQL 驱动版本较低，连接 MySQL 8.0 可能报驱动/认证错误，此时应升级 Nacos 版本或按官方指引替换驱动 jar，以对应版本文档为准。

### 3.7 分发与启动

把配置好的 Nacos 目录原样分发到另外两台机器（或按同样步骤在每台机器重复 3.2~3.6）。然后逐台启动：

```bash
sh /usr/local/nacos/bin/startup.sh
```

集群模式下直接运行 `startup.sh` 即可（存在 `cluster.conf` 时默认就是集群模式），不要加 `-m standalone`。

内存较小的机器可以编辑 `bin/startup.sh`，把默认的 JVM 参数（通常为 `-Xms2g -Xmx2g` 一类）调小，例如 `-Xms512m -Xmx512m -Xmn256m`。启动顺序建议一台确认 UP 后再启动下一台，便于观察日志定位问题出在哪台机器。

### 3.8 验证集群

逐台检查：

```bash
# 查看启动日志，确认无报错
tail -f /usr/local/nacos/logs/nacos.log

# 查询集群节点列表（任一节点执行）
curl "http://192.168.1.101:8848/nacos/v1/ns/operator/members"
```

控制台依次访问三个节点的 `http://IP:8848/nacos`，在"集群管理 → 节点列表"页面应能看到全部成员且状态为 UP。再发布一条测试配置，到其他节点查询能取到，说明外置库生效、集群数据互通。

完整的验收清单：

1. 三个节点的"节点列表"全部 UP；
2. 在节点 A 发布配置 `test.yaml`，在节点 B、C 的控制台能直接看到；
3. 用应用客户端连任一节点，注册成功后其他节点控制台的服务列表同步可见；
4. 手动 kill 掉一个节点，客户端短时切换后仍能正常注册与拉取配置。

## 四、接入层：Nginx 负载均衡（可选）

如果希望客户端只记一个地址，可在集群前面挂一层负载均衡。HTTP/OpenAPI 部分可以用 Nginx 反向代理：

```nginx
upstream nacos_cluster {
    server 192.168.1.101:8848;
    server 192.168.1.102:8848;
    server 192.168.1.103:8848;
}

server {
    listen      80;
    server_name nacos.example.com;

    location /nacos/ {
        proxy_pass http://nacos_cluster/nacos/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

注意事项：

- 2.x 的 gRPC 流量（9848/9849）**不能用普通 HTTP 反代转发**，要么客户端直接配置多个节点地址（Nacos SDK 自带重连与故障转移），要么使用四层负载均衡（SLB、nginx stream 模块等），具体方案以官方文档为准；
- 生产环境更常见的做法是直接把三个节点地址都配到客户端，简单可靠；
- 若控制台也要对外，注意给 Nginx 层加访问控制（内网白名单或登录代理），控制台本身不宜直接暴露公网。

## 五、客户端接入示例

以 Spring Cloud Alibaba 项目为例（版本组合需与 Spring Boot/Spring Cloud 版本配套，以官方兼容说明为准），在配置文件中指定 Nacos 地址：

```yaml
spring:
  application:
    name: order-service
  cloud:
    nacos:
      discovery:            # 服务注册发现
        server-addr: 192.168.1.101:8848,192.168.1.102:8848,192.168.1.103:8848
      config:               # 配置中心
        server-addr: 192.168.1.101:8848,192.168.1.102:8848,192.168.1.103:8848
        file-extension: yaml
        namespace: prod     # 命名空间 ID（不是名称），需在控制台创建后复制
        group: ORDER_GROUP  # 分组，默认 DEFAULT_GROUP
```

要点：

- 多个地址用英文逗号分隔，SDK 会依次尝试，天然具备故障转移能力；
- 配置中心 dataId 的默认拼接规则是 `${spring.application.name}.${file-extension}`，分组默认 `DEFAULT_GROUP`；
- **namespace 填的是命名空间 ID 而不是显示名称**，在控制台"命名空间"页面创建后复制那串 ID，写名称是连不上的常见错误；
- `@RefreshScope` 注解的 Bean 才支持配置动态刷新，且动态刷新只覆盖 `@Value`、`@ConfigurationProperties` 这类属性注入；
- 新版本 Spring Cloud 默认不加载 `bootstrap.yml`，需要引入对应的 bootstrap 支持依赖或在 `application.yml` 中配置，以所用框架版本为准。

## 六、鉴权与安全（生产必做）

新版本 Nacos 默认开启了控制台登录（默认账号 nacos/nacos），但 API 层面的鉴权需要显式打开。在 `application.properties` 中（配置项名称随版本有差异，以发行包内注释与官方文档为准）：

```properties
### 是否开启鉴权
nacos.core.auth.enabled=true
### 鉴权密钥（Base64 编码，长度需满足版本要求，务必改成自己的并妥善保管）
nacos.core.auth.default.token.secret.key=XXXXXXXXXXXXXXXX
### 服务端之间通信的身份标识（同样要改成自定义值）
nacos.core.auth.server.identity.key=serverIdentity
nacos.core.auth.server.identity.value=security
```

开启后客户端连接需要配置 `username/password`（或 AK/SK），控制台首次登录后应立即修改默认密码，并为不同岗位创建子账号分配角色（Nacos 自带简单的用户/角色/权限模型）。历史上有过未授权访问导致配置（含数据库密码）被任意读取的安全事件，鉴权与网络隔离（控制台不暴露公网）必须双管齐下。

## 七、常见问题与注意事项

1. **集群全部启动但节点列表为空 / 只有自己**：检查 `cluster.conf` 是否写了 `127.0.0.1`、是否所有节点内容一致、节点间 8848/9848/9849/7848 端口是否互通。
2. **忘记切外置库直接组集群**：多节点仍连内嵌 Derby，配置数据互不可见或启动报错。先导入 SQL、配置数据源，再启动。
3. **连接 MySQL 8.0 报驱动或认证错误**：老版本 Nacos 的 MySQL 驱动过旧所致，按官方指引升级版本或替换驱动 jar。
4. **控制台能打开，客户端注册/配置失败**：多半是 2.x 的 gRPC 端口（9848/9849）没有放行，检查防火墙与安全组。
5. **namespace 填错**：把命名空间"名称"当 ID 用导致配置找不到；或客户端命名空间与服务端发布配置的命名空间不一致，表现为"控制台有配置，应用拉取报 404/为空"。
6. **数据备份**：外置 MySQL 才是真正的数据存储，备份策略应围绕 MySQL 制定（定时全量 + binlog）；Nacos 节点本身是可重建的无状态计算层，重新部署后指向同一库即可恢复。
7. **不要混用版本**：集群内所有节点必须使用同一版本的 Nacos 发行包；客户端 SDK 版本与服务端版本注意兼容性，大版本跨度升级先在测试环境验证。
8. **平滑扩容**：新增节点时，先把新节点写进所有旧节点的 `cluster.conf` 并逐台重启旧节点，再启动新节点；扩容后保持奇数节点。缩容同理，先摘流量再下线。
9. **监控**：Nacos 自带简单的控制台监控页，生产建议接入 Prometheus 抓取 `/nacos/actuator/prometheus` 指标（是否暴露、路径以版本为准），关注连接数、配置读写延迟、Raft 状态等。

## 八、小结

Nacos 集群搭建的核心流程可以概括为：**"一库、一文件、一配置、三节点"**——一个外置 MySQL（导入官方 SQL、统一账号），一个 `cluster.conf`（列出全部真实 IP:端口），一份 `application.properties`（指向 MySQL），三台以上奇数个节点跑同一个版本的发行包。理解临时实例走 AP（Distro）、配置与持久数据走 CP（JRaft）的双协议设计，就能明白为什么必须外置共享存储、为什么要奇数节点；理解 2.x 的 gRPC 端口偏移规则，就能避开"控制台正常但客户端连不上"的坑；理解 namespace/group/dataId 三要素，就能在建库后立刻按规范做好多环境隔离。集群搭建完成后，运维重心应放在 MySQL 的高可用与备份、鉴权安全以及版本统一管理上。

## 参考

- (70条消息) nacos集群搭建_胡尚的博客-CSDN博客_nacos集群搭建
- Nacos 官方文档（集群部署章节，以所用版本对应的官方文档为准）

## 相关笔记

- 无（本主题暂无其他笔记）
