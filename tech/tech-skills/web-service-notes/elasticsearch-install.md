---
title: ElasticSearch<安装>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# ElasticSearch<安装>

> **一句话**：ES 安装只要「解压 → 改 yml 与堆 → 启动 → curl 9200」四步；真正卡住人的是**不能以 root 运行**、**`vm.max_map_count` 等系统参数**、**8.x 默认开启的安全认证**这三处。

## 一、安装前准备

ElasticSearch（ES）是 Java 应用，安装前需要确认三件事：**JDK 版本、操作系统限制、资源规划**。

- **JDK**：ES 自带 bundled JDK（7.x 起），也可以通过环境变量 `ES_JAVA_HOME` 或 `JAVA_HOME` 指定外部 JDK。JDK 大版本必须与 ES 版本匹配（例如 8.x 需要 JDK 17+），具体对应关系**以具体版本的官方文档为准**。
- **不能以 root 运行**：Linux 下 ES 拒绝以 root 用户启动，必须创建普通用户。
- **系统参数**：`vm.max_map_count` 需调大（默认 65530，建议 262144），否则启动自检（bootstrap checks）会失败。
- **端口**：默认 HTTP 端口 `9200`（REST API），节点间通信端口 `9300`。注意 ES 启动时会占用端口范围（`9300` 起的一段端口用于集群通信），配置防火墙时要放行。
- **资源**：内存建议 4 GB 起步，堆内存默认约为物理内存的一半（不超过约 31 GB，超过会失去压缩对象指针的优势）；磁盘建议 SSD，并预留足够空间（副本、段合并、translog 都会额外占用）。

版本选择建议：生产环境选较新的稳定小版本，下载时注意区分 Linux `tar.gz`、Windows `zip`、以及 DEB/RPM 包；不同版本安装包结构与默认配置略有差异。

### 1.1 安装全流程

```mermaid
flowchart TD
    A[确认 JDK 与 ES 版本匹配] --> B[规划资源<br/>堆内存 / 磁盘 / 端口]
    B --> C{平台}
    C -->|Linux| D[创建专用用户 elastic<br/>ES 拒绝 root]
    C -->|Windows| E[解压到无空格无中文路径]
    D --> F[调 vm.max_map_count=262144<br/>关闭 swap / 调 ulimit]
    E --> G[改 elasticsearch.yml<br/>cluster/node/path/network]
    F --> G
    G --> H[改 jvm.options 堆<br/>-Xms 与 -Xmx 必须相等]
    H --> I{启动方式}
    I -->|前台| J[bin/elasticsearch]
    I -->|后台| K[bin/elasticsearch -d -p pid]
    I -->|systemd| L[写 service 单元 + enable --now]
    I -->|Windows 服务| M[elasticsearch-service.bat install]
    J --> N[curl localhost:9200 验证]
    K --> N
    L --> N
    M --> N
    N --> O{单节点还是集群?}
    O -->|单节点| P[discovery.type: single-node]
    O -->|集群| Q[配置 seed_hosts 与 initial_master_nodes]
```

图解说明：

- 前三步（用户、系统参数、路径）是最容易漏的，漏了任何一步都会在启动自检阶段失败。
- 分叉点在「启动方式」，但它们共用同一份配置，配置错在哪条路都会失败。
- 验证之后才区分单节点与集群：单节点用 `single-node` 绕开集群发现，集群必须正确配 `discovery.seed_hosts`。
- 图中「-Xms 与 -Xmx 必须相等」是硬性要求，不等会在启动时直接报错退出。

### 1.2 三个前置条件的作用

```text
① 不能 root 运行
   ┌─────────────────────────────────────────┐
   │ $ sudo bin/elasticsearch                 │
   │ can not run elasticsearch as root        │
   └─────────────────────────────────────────┘
   原因：ES 需要大量线程与内存映射，root 权限下出问题的爆炸半径太大
   做法：useradd elastic → chown 目录 → su - elastic 再启动

② vm.max_map_count
   ┌─────────────────────────────────────────┐
   │ max virtual memory areas                 │
   │ vm.max_map_count [65530] is too low      │
   └─────────────────────────────────────────┘
   原因：Lucene 底层用 mmap 读索引段，需要远超默认值的映射区域
   做法：sysctl -w vm.max_map_count=262144 + 写入 /etc/sysctl.d 持久化

③ 堆内存
   默认约为物理内存一半，且不超过约 31 GB
   超过 31 GB 会失去压缩对象指针（compressed oops）的优势，反而更慢
   -Xms 与 -Xmx 必须相等，避免运行时扩缩堆带来的停顿
```

图解说明：

- 三个条件分别对应「权限」「内核参数」「JVM 参数」，是 ES 启动自检（bootstrap checks）最常拦下的三项。
- root 那条不是建议而是硬性拒绝，ES 会直接退出；目录属主没改对也会连带报错。
- `vm.max_map_count` 关系到 Lucene 的 mmap 读取方式——这是 ES 快的原因，也是它对内核参数敏感的原因。
- 堆上限约 31 GB 是 JVM 压缩指针的临界点，超过后内存利用率反而下降，剩余内存应留给 page cache。

## 二、Windows 安装

**windows 安装：**

### 2.1 下载与解压

1. 从 Elastic 官网下载对应版本的 Windows `zip` 包；
2. 解压到路径**不含空格与中文**的目录，例如 `D:\env\elasticsearch-8.x.x`（路径带空格容易在脚本里出怪问题）；
3. 解压后的目录结构：

```text
elasticsearch-8.x.x/
├── bin/            # 启动脚本、可执行文件
│   ├── elasticsearch.bat        # 前台启动
│   ├── elasticsearch-service.bat # 注册/管理 Windows 服务
│   └── elasticsearch-plugin.bat # 插件管理
├── config/
│   ├── elasticsearch.yml        # 主配置文件
│   ├── jvm.options              # JVM 参数（堆大小等）
│   ├── log4j2.properties        # 日志配置
│   └── users_roles              # 角色文件（开启安全时）
├── data/           # 数据目录（默认，可改）
├── logs/           # 日志目录（默认，可改）
├── modules/        # 内置模块
├── plugins/        # 第三方插件
└── jdk/            # 自带 JDK
```

### 2.2 修改配置

编辑 `config\elasticsearch.yml`，单节点开发环境常见配置：

```yaml
# 集群名，同名节点才会加入同一集群
cluster.name: my-es-cluster
# 节点名，集群内唯一
node.name: node-1
# 数据与日志路径（Windows 路径注意用 / 或 \\）
path.data: D:/es-data/data
path.logs: D:/es-data/logs
# 监听地址：仅本机用 127.0.0.1，需要局域网访问用 0.0.0.0 或具体 IP
network.host: 127.0.0.1
# HTTP 端口
http.port: 9200
# 单节点模式（仅用于本地开发/学习，避免集群发现与自检问题）
discovery.type: single-node
```

编辑 `config\jvm.options.d\jvm.options`（或在 `jvm.options` 中追加）设置堆大小，**最小值与最大值必须相等**：

```text
-Xms2g
-Xmx2g
```

```text
配置文件分工

  elasticsearch.yml  ← 集群与网络（cluster.name / node.name / path.* / network.host / discovery）
  jvm.options         ← JVM（堆大小等），-Xms 与 -Xmx 必须相等
  log4j2.properties   ← 日志格式与级别
  users_roles         ← 开启安全时的角色文件

  常见错配：
    path.data 写反斜杠未转义 → 解析出错（建议用 / 或 \\）
    network.host 写成 localhost → 只能本机访问，外部 curl 被拒
    cluster.name 与其他节点不一致 → 节点起得来但各成孤岛
```

图解说明：

- 四个配置文件各管一摊，排查启动问题时先判断属于哪一类（集群/内存/日志/安全）。
- `path.data` 建议用正斜杠 `/` 或双反斜杠 `\\`，单反斜杠在 YAML 里可能被当转义符。
- `cluster.name` 决定节点能不能组成集群：同名才互通，配错会出现"两个各跑各的集群"。
- `discovery.type: single-node` 是本地开发的省事开关，生产环境不能这么配。

### 2.3 启动

```bash
# 方式一：前台启动（控制台可见日志，Ctrl+C 停止），在解压目录的 bin 下执行
bin\elasticsearch.bat

# 方式二：注册为 Windows 服务（推荐长期使用）
bin\elasticsearch-service.bat install
# 之后可在"服务"面板中启动/停止，或用命令行：
bin\elasticsearch-service.bat start
bin\elasticsearch-service.bat stop
bin\elasticsearch-service.bat remove
```

### 2.4 验证

```bash
curl http://localhost:9200
# 返回类似：
# {
#   "name" : "node-1",
#   "cluster_name" : "my-es-cluster",
#   "version" : { "number" : "8.x.x", ... },
#   "tagline" : "You Know, for Search"
# }

curl http://localhost:9200/_cluster/health?pretty
# status: green / yellow / red
```

Windows 下常见问题：

- **启动后自动退出**：查看 `logs\elasticsearch.log`，多因端口被占用、堆内存过大、路径含空格/中文。
- **启动一闪而过**：用 `cmd` 进入 bin 目录手动执行 `elasticsearch.bat`，才能看到错误输出。
- **curl 不可用**：Windows 10/11 自带 `curl.exe`；也可以直接用浏览器访问 `http://localhost:9200`，或用 PowerShell 的 `Invoke-RestMethod http://localhost:9200`。
- **8.x 首次启动**：默认开启安全特性，会在控制台输出自动生成的 elastic 账号密码与 Kibana 注册令牌（enrollment token），并且 HTTP 走 HTTPS。开发环境如需关闭，可在 `elasticsearch.yml` 中设置 `xpack.security.enabled: false`、`xpack.security.enrollment.enabled: false`（生产环境不建议关闭）；具体行为**以具体版本为准**。
- **开机自启**：注册服务后在服务面板把启动类型改为"自动"。

```mermaid
stateDiagram-v2
    [*] --> 解压完成
    解压完成 --> 配置中: 改 elasticsearch.yml / jvm.options
    配置中 --> 前台启动: bin\elasticsearch.bat
    配置中 --> 服务注册: elasticsearch-service.bat install
    前台启动 --> 自检中
    服务注册 --> 服务启动: elasticsearch-service.bat start
    服务启动 --> 自检中
    自检中 --> 运行中: bootstrap checks 通过
    自检中 --> 退出: 端口占用 / 堆过大 / 路径含空格
    退出 --> 配置中: 看 logs\elasticsearch.log 定位
    运行中 --> 验证: curl localhost:9200
    验证 --> [*]: 返回 JSON + tagline
```

图解说明：

- 「自检中」是 ES 启动的关键关卡：配置不对会在这一步直接退出，而不是带病运行。
- 退出后回到配置中，**日志文件是唯一线索**——`logs\elasticsearch.log` 里写得很具体。
- 前台启动与服务注册两条路只是托管方式不同，自检逻辑完全一致。
- 8.x 首次启动还会在这一阶段打印自动生成的密码与 enrollment token，务必保存。

## 三、Linux 安装

**Linux 安装：**

### 3.1 环境准备

```bash
# 1. 创建专用用户（ES 不能以 root 运行）
sudo useradd -m -s /bin/bash elastic
# 假设解压到 /opt
sudo mkdir -p /opt/elasticsearch
sudo chown -R elastic:elastic /opt/elasticsearch

# 2. 调整虚拟内存区域上限（必须，否则自检失败）
sudo sysctl -w vm.max_map_count=262144
# 永久生效：写入 /etc/sysctl.d/99-elasticsearch.conf
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf
sudo sysctl --system

# 3. 可选：调整文件描述符与进程数限制（systemd 方式见下文 LimitNOFILE/LimitNPROC）
ulimit -n 65535

# 4. 关闭 swap（或确保 ES 内存足够），swap 会让性能雪崩
sudo swapoff -a
```

### 3.2 tar 包安装

```bash
# 下载（版本号替换为实际要用的版本）
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.x.x-linux-x86_64.tar.gz
# 校验（可选，官方提供 sha512 文件）
tar -xzf elasticsearch-8.x.x-linux-x86_64.tar.gz -C /opt/elasticsearch
sudo chown -R elastic:elastic /opt/elasticsearch

# 切换用户后启动（不要用 sudo 直接启动 ES）
su - elastic
cd /opt/elasticsearch/elasticsearch-8.x.x
# 前台启动
bin/elasticsearch
# 后台启动
bin/elasticsearch -d -p pid
```

如果以 root 解压后忘记改权限，启动时会报 "can not run elasticsearch as root" 或目录无写权限错误，日志在 `logs/` 下。

### 3.3 包管理器（DEB/RPM）安装

在 Debian/Ubuntu 或 RHEL/CentOS 系列上，用官方仓库安装更省事，可获得系统服务与标准目录结构（`/usr/share/elasticsearch` 为程序，`/etc/elasticsearch` 为配置，`/var/lib/elasticsearch` 为数据，`/var/log/elasticsearch` 为日志）。不同发行版与版本号的仓库配置命令不同，大致流程为：

```bash
# 1. 导入官方 GPG 公钥、添加 apt/yum 仓库源（版本号以官网文档为准）
# 2. 安装
sudo apt-get update && sudo apt-get install -y elasticsearch     # Debian/Ubuntu
sudo yum install -y elasticsearch                                 # RHEL/CentOS

# 3. 启动并设置开机自启
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch
sudo systemctl status elasticsearch

# 4. 查看日志（排障第一步）
sudo journalctl -u elasticsearch -f
```

包安装方式默认**不会随系统自动启动**（`systemctl enable` 必须手动执行），这是新手最常见的"装完访问不了"原因。

### 3.4 配置 systemd 单元（tar 包安装时自行托管）

tar 包本身不带 service 文件，可自行编写 `elasticsearch.service`：

```ini
[Unit]
Description=Elasticsearch
Documentation=https://www.elastic.co/guide/en/elasticsearch/reference/index.html
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=elastic
Group=elastic
WorkingDirectory=/opt/elasticsearch/elasticsearch-8.x.x
ExecStart=/opt/elasticsearch/elasticsearch-8.x.x/bin/elasticsearch
Restart=on-failure
RestartSec=5
LimitNOFILE=65535
LimitNPROC=4096
LimitAS=infinity
TimeoutStopSec=120

[Install]
WantedBy=multi-user.target
```

放入 `/etc/systemd/system/elasticsearch.service` 后执行 `systemctl daemon-reload && systemctl enable --now elasticsearch`。

```text
三种 Linux 安装路径对比

  tar 包                          DEB/RPM 包                自写 systemd
  ├─ 目录全自定义                   ├─ 标准目录:                ├─ 需要自己写
  │  /opt/elasticsearch/...         │  /usr/share/elasticsearch│  User / WorkingDirectory /
  ├─ 无 service 文件                 │  /etc/elasticsearch       │  ExecStart / Limit*
  ├─ 需手工 chown + su               │  /var/lib/elasticsearch  ├─ 补上 tar 包缺的托管能力
  ├─ 启动: bin/elasticsearch [-d]    │  /var/log/elasticsearch  └─ enable --now 后开机自启
  └─ 升级 = 换目录                  ├─ 自带 service，默认不启动
                                   └─ 升级走包管理器
```

图解说明：

- tar 包最灵活但什么都要自己来（用户、权限、托管），包安装最省事但目录被固定。
- 包安装「自带 service 但默认不启动」是最常见的坑，装完必须手动 `systemctl enable && start`。
- 自写 systemd 单元是把 tar 包"补齐托管能力"的做法，重点是 `User=elastic` 和几个 `Limit*`。
- 无论哪条路，**日志位置都是排障第一步**：包安装用 `journalctl -u elasticsearch -f`，tar 包看 `logs/`。

### 3.5 验证

```bash
curl -s http://localhost:9200 | head -20
curl -s "http://localhost:9200/_cat/nodes?v"       # 节点列表
curl -s "http://localhost:9200/_cat/indices?v"     # 索引列表
curl -s "http://localhost:9200/_cluster/health?pretty"
```

```text
集群健康状态怎么读

  green   主分片与副本分片全部分配到位      ← 生产期望状态
  yellow  主分片正常，副本未全部分配         ← 单节点集群的常态（副本无处可放）
  red     有主分片不可用                    ← 有数据不可读写，必须立即处理

  单节点出现 yellow 是正常的：副本需要第二台机器才放得下
  想要 green 可把索引副本数设为 0（仅限开发环境）
```

图解说明：

- 三色状态直接对应「主分片是否可用」与「副本是否分配」，是最常用的健康判断依据。
- 单节点 yellow 属于设计使然，不是故障——没有第二个节点可放副本。
- red 意味着有数据读不到，需要立刻查节点与分片分配。
- 三个 `_cat` 接口分别是节点、索引、健康，其中 `_cat` 系列返回的是便于人读的表格格式。

## 四、插件安装

常见插件：中文分词（IK 等）、可视化 head、sql、analysis-icu、repository-s3 等。

```bash
# 查看已装插件
bin/elasticsearch-plugin list

# 安装（离线包或在线地址，插件版本必须与 ES 版本一致）
bin/elasticsearch-plugin install file:///opt/plugins/elasticsearch-analysis-ik.zip

# 卸载
bin/elasticsearch-plugin remove analysis-ik
```

安装后需要**重启 ES** 才能生效。注意第三方插件的可用性与兼容性差异较大，安装前确认其支持的 ES 版本；`ingest-attachment`、`analysis-ik` 这类非官方内置插件**以具体版本为准**。

```mermaid
flowchart LR
    A[确认插件支持的 ES 版本<br/>必须严格一致] --> B[bin/elasticsearch-plugin list<br/>看已装插件]
    B --> C[bin/elasticsearch-plugin install<br/>file:// 或在线地址]
    C --> D{安装成功?}
    D -->|否| E[版本不匹配 / 签名校验失败<br/>看报错并换对应版本]
    E --> C
    D -->|是| F[重启 ES<br/>插件必须重启才生效]
    F --> G[验证: _analyze 接口<br/>或插件自带端点]
```

图解说明：

- 第一步的「版本必须严格一致」是插件安装失败的头号原因，插件版本与 ES 版本要逐位对上。
- 插件装完**不会自动生效**，必须重启进程——这点常被忽略（装完发现分词没变）。
- 第三方插件可能有签名校验，离线包来源不可靠时会被拒绝安装。
- 验证方式因插件而异：分词类用 `_analyze` 接口，最直观。

## 五、多节点集群搭建（要点）

```yaml
# node-1（192.168.1.11）
cluster.name: prod-es
node.name: node-1
node.roles: [ master, data ]
network.host: 192.168.1.11
discovery.seed_hosts: ["192.168.1.11", "192.168.1.12", "192.168.1.13"]
cluster.initial_master_nodes: ["node-1", "node-2", "node-3"]   # 仅首次启动生效，之后可移除
```

```yaml
# node-2（192.168.1.12）：node.name 改为 node-2，network.host 改本机 IP，其余同上
```

要点：

- **主节点数量为奇数**（3 或 5），避免脑裂时无法形成多数派；
- `cluster.initial_master_nodes` 只在集群第一次启动时使用，集群成型后应删除或保持一致，避免误用导致数据丢失风险；
- 节点间需放通 `9300` 端口，客户端访问放通 `9200`；
- 时间同步很重要，节点间时钟偏差过大可能造成选主异常；
- 生产环境建议主节点与数据节点分离（专用 master 节点 `node.roles: [ master ]`）。

```mermaid
flowchart TD
    N1[node-1<br/>master + data<br/>192.168.1.11] ---|9300 集群通信| N2[node-2<br/>master + data<br/>192.168.1.12]
    N2 ---|9300| N3[node-3<br/>master + data<br/>192.168.1.13]
    N3 ---|9300| N1
    N1 --> E1[选主: 需多数派<br/>3 节点容忍挂 1]
    C[客户端] -->|9200 REST| N1
    C -->|9200 REST| N2
    C -->|9200 REST| N3
```

图解说明：

- 节点之间走 **9300** 做集群通信与选主，客户端走 **9200** 发 REST 请求，两个端口的防火墙策略要分开配。
- 三节点构成一个"多数派"环：挂一个仍能选出主，挂两个则集群不可用——这就是必须奇数的原因。
- `discovery.seed_hosts` 写的是**IP 列表**（种子），`cluster.initial_master_nodes` 写的是**节点名**，两者别搞混。
- 生产建议把 master 与 data 角色分离（专用 master 只管元数据），避免数据压力影响选主稳定性。

## 六、常见问题与注意事项

1. **`can not run elasticsearch as root`**：换用普通用户运行，并保证数据/日志目录归属该用户。
2. **`max virtual memory areas vm.max_map_count [65530] is too low`**：按上文调 `vm.max_map_count`。
3. **`the default discovery settings are unsuitable for production use`**：这是单节点未配置发现的提示，开发环境加 `discovery.type: single-node` 即可，生产环境必须正确配置 `discovery.seed_hosts`。
4. **启动后立刻退出**：99% 是内存不足或 JVM 参数错误，检查 `jvm.options` 中 `-Xms` 与 `-Xmx` 是否一致、是否超过可用内存。
5. **curl 连接被拒绝**：确认服务已启动、端口正确、防火墙与 `network.host` 配置（`127.0.0.1` 时外部机器无法访问）。
6. **状态 yellow**：单节点环境下副本无法分配，属正常现象；如需 green 可把索引副本数设为 0。
7. **磁盘只读**：磁盘使用率超过高水位后索引会被置为只读（`read_only_allow_delete`），扩容或清理后需手动解除。
8. **升级**：不要直接跨大版本覆盖安装；应阅读对应版本的升级说明，必要时使用快照备份后滚动升级。
9. **数据安全**：正式环境务必配置快照（Snapshot Repository）定期备份，并把 ES 放在内网，开启认证（8.x 默认开启）。
10. **版本差异**：7.x 与 8.x 在安全默认配置、type 支持、部分参数名上差别明显，本文命令与参数**以具体版本为准**，落地前请核对所装版本的官方文档。

```text
启动失败：按报错文本定位

报错文本                                   处理
────────────────────────────────────────────────────────────
can not run elasticsearch as root          换普通用户 + chown 目录
vm.max_map_count [65530] is too low        sysctl -w vm.max_map_count=262144
default discovery settings unsuitable      加 discovery.type: single-node（开发）
Xms 与 Xmx 不一致 / 内存不足                 改 jvm.options，保证两者相等
Address already in use                     9200/9300 被占用
curl 连接被拒绝（外部机器）                    network.host 是 127.0.0.1，改成实际 IP
8.x 报证书/认证相关错误                        用自动生成的密码或显式关闭安全（仅开发）
```

图解说明：

- ES 的报错文本通常很具体，**逐字搜报错**比凭猜测试参数快得多。
- 前两行是 Linux 专属的必踩项，第三行是单节点开发的常见提示。
- 内存相关的失败最隐蔽：堆设得比可用内存大，进程会在启动瞬间退出。
- 8.x 多了安全相关的报错类型，遇到时先确认是否需要关闭 `xpack.security`（仅开发环境可关）。

## 七、小结

ES 的安装本身并不复杂：解压 → 改 `elasticsearch.yml` 与 JVM 堆 → 启动 → `curl localhost:9200` 验证。真正容易踩坑的是三处：**不能用 root 运行**、**`vm.max_map_count` 等系统参数**、**8.x 之后默认开启的安全认证**。Windows 下建议注册成服务并用 `single-node` 模式做本地开发；Linux 下建议用官方包 + systemd 托管，配好独立用户、数据目录与开机自启。集群搭建时记住"奇数主节点 + 明确 discovery 配置 + 端口放行"三件事，安装环节基本就稳了。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-introduction-2.md)
- [elasticsearch-介绍](elasticsearch-introduction.md)
- [mongodb-介绍](mongodb-introduction.md)
- [mongodb-安装](mongodb-install.md)
- [rabbitmq-介绍](rabbitmq-introduction.md)
