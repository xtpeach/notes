---
title: 启动报错
notebook: 专业技能
section: Elasticsearch
source: OneNote 本地全文索引导出
---

# 启动报错

启动报错

> **一句话**：ES 启动失败的绝大多数不是 bug，而是环境没满足它的运行前提（root 用户、内核参数、文件描述符、discovery 配置、端口）；排查铁律是前台启动、从第一条 WARN/ERROR 读起，而不是只看最后一条报错。

## 一、背景：ES 的「启动报错」为什么值得单开一篇

Elasticsearch（下称 ES）启动时并不是简单地把进程跑起来，它会做一系列**引导检查（bootstrap check）**：检查 JVM 内存、文件描述符、虚拟内存映射数、线程数、discovery 配置、许可证与安全配置等。任何一项不满足，进程就会拒绝启动并退出。

因此 ES 的启动报错有一个共同特点：**日志里的第一条 ERROR 往往不是根因**，根因通常在它前面那条 `[WARN]` 或更早的输出。排查的正确姿势是：

1. 用前台方式启动（`./bin/elasticsearch`，不加 `-d`），让日志直接打在终端；
2. 从**第一条 WARN/ERROR** 开始读，而不是只看最后一条；
3. 同时看 `logs/<cluster_name>.log` 中的完整堆栈；
4. 判断自己是不是「生产模式」（`network.host` 不是回环地址时，bootstrap check 是强制失败的；绑定 `127.0.0.1` 时部分检查只打印警告）。

本篇把实践中最高频的启动报错按类别整理，给出原因与修复办法。

### 排查决策树：先归类，再动手

```mermaid
flowchart TD
    A["ES 启动失败"] --> B["前台启动 ./bin/elasticsearch<br/>从第一条 WARN/ERROR 读起"]
    B --> C{"报错关键词"}
    C -->|can not run elasticsearch as root| D["用户问题<br/>建普通用户 + chown 目录"]
    C -->|vm.max_map_count is too low| E["内核参数<br/>sysctl -w / sysctl.d"]
    C -->|max file descriptors / max number of threads| F["资源限制<br/>ulimit / limits.conf / systemd LimitNOFILE"]
    C -->|Could not reserve enough space for object heap| G["JVM 堆过大<br/>调小 -Xms -Xmx"]
    C -->|default discovery settings are unsuitable<br/>master not discovered| H["discovery 配置<br/>single-node 或 seed_hosts"]
    C -->|Failed to bind / Address already in use| I["端口冲突<br/>ss -tlnp 查占用"]
    C -->|Failed to load settings from elasticsearch.yml| J["YAML 语法<br/>Tab / 冒号后空格 / 引号"]
    C -->|failed to obtain lock on data/nodes| K["残留进程或目录权限"]
    C -->|bootstrap check failed + security| L["生产模式强制项<br/>transport TLS 等"]
    D --> M["改完重启验证"]
    E --> M
    F --> M
    G --> M
    H --> M
    I --> M
    J --> M
    K --> M
    L --> M
```

图解说明：

- 这棵树的核心是**先按关键词归类**，再查对应章节；ES 的报错文案相当稳定，关键词基本能唯一定位问题类型。
- 归类之后注意一条隐藏主线：`network.host` 是不是回环地址决定了「开发模式」还是「生产模式」，生产模式下 vm.max_map_count、nofile、discovery、transport TLS 全部从警告升级为硬性失败。
- 「日志里第一条 ERROR 往往不是根因」——所以树的第一层是「前台启动 + 从第一条 WARN 读起」，直接看最后一行很容易被误导。
- 每一支修完都要重启验证，尤其是 `limits.conf` 需要重新登录会话、`sysctl` 需要 `--system` 加载，改完不生效多半是这一步漏了。

## 二、虚拟内存映射数不足（最常见）

### 2.1 报错信息

Q：max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]

A：sudo sysctl -w vm.max_map_count=262144

### 2.2 原因

`vm.max_map_count` 是 Linux 内核限制「单个进程最多可以拥有多少个内存映射区域（memory map areas）」的参数。默认值在多数发行版上是 `65530`。

ES 底层使用 Lucene，Lucene 在索引与检索时会大量使用 `mmap`（内存映射文件）来访问倒排索引、词典、存储字段等数据文件，还会把每个索引的每个段（segment）映射成多块内存区域。数据量一大，映射区域数量就会超过 65530 的上限，内核拒绝新的映射，ES 进程随之退出。

这不是 ES 的「怪癖」，而是它用 `mmap` 换性能（让操作系统页缓存直接服务读请求，避免 JVM 堆内拷贝）的必然结果。

### 2.3 修复办法

```bash
# 方式一：临时生效（立即生效，但机器重启后失效）
sudo sysctl -w vm.max_map_count=262144

# 方式二：永久生效（推荐，写入 sysctl 配置目录）
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf

# 让新配置立即加载（或者重启机器）
sudo sysctl --system

# 验证当前值
sysctl vm.max_map_count
# 期望输出：vm.max_map_count = 262144
```

要点：

- `sysctl -w` **只对当前运行中的内核生效**，重启后会被 `/etc/sysctl.conf` 及 `/etc/sysctl.d/*.conf` 中的值覆盖，所以一定要写配置文件才算彻底修好。
- 在 Docker 里跑 ES 时，要改**宿主机**的内核参数（容器与宿主机共享内核），或者给容器加 `--sysctl vm.max_map_count=262144`。
- Kubernetes 环境下一般用 initContainer 或节点初始化脚本（如 `sysctl` DaemonSet）统一设置。

## 三、以 root 身份启动

### 3.1 报错信息

```text
can not run elasticsearch as root
```

### 3.2 原因

ES 明确禁止以 root 运行。这是安全设计：ES 需要加载第三方插件、执行脚本、分词器等，如果以 root 身份运行，一旦出现漏洞，攻击者就直接拿到机器最高权限。

### 3.3 修复办法

```bash
# 1. 创建用户和组
groupadd elasticsearch
useradd -g elasticsearch -m -s /bin/bash elasticsearch

# 2. 把 ES 目录的属主改成该用户
chown -R elasticsearch:elasticsearch /usr/local/elasticsearch-7.1.1

# 3. 切换用户后再启动
su - elasticsearch
cd /usr/local/elasticsearch-7.1.1
./bin/elasticsearch
```

补充：如果解压目录属主没改，启动时还会遇到另一类报错：

```text
AccessDeniedException: /usr/local/elasticsearch-7.1.1/data/nodes
```

或 `java.io.IOException: failed to write ...`，本质都是「当前用户对该目录没有写权限」，用 `chown -R` 即可解决。

## 四、文件描述符与线程数不足

### 4.1 报错信息

```text
max file descriptors [4096] for elasticsearch process is too low, increase to at least [65535]
```

```text
max number of threads [2048] for user [elasticsearch] is too low, increase to at least [4096]
```

### 4.2 原因

- **文件描述符**：ES 要同时打开大量索引文件（每个段多份文件）、网络连接、日志文件。Linux 默认的 `1024`/`4096` 上限远远不够。
- **线程数**：ES 使用线程池处理搜索、写入、合并、传输等任务，线程数受限会导致线程池无法创建，甚至出现 `OutOfMemoryError: unable to create new native thread`。

### 4.3 修复办法

```bash
# 查看当前用户的限制
ulimit -n      # 文件描述符
ulimit -u      # 进程/线程数

# 临时调大（仅当前会话有效）
ulimit -n 65535
ulimit -u 4096
```

永久调大需要改 `/etc/security/limits.conf`（或 `/etc/security/limits.d/*.conf`）：

```text
# 格式：<用户或组>  <类型>  <项>  <值>
elasticsearch  soft  nofile  65535
elasticsearch  hard  nofile  65535
elasticsearch  soft  nproc   4096
elasticsearch  hard  nproc   4096
```

修改后需要**重新登录该用户会话**才生效（`su - elasticsearch` 重新登录即可）。

注意：systemd 管理的服务（用 `rpm`/`deb` 包安装时）不受 `limits.conf` 控制，需要在 service 文件里配置：

```ini
[Service]
LimitNOFILE=65535
LimitNPROC=4096
```

## 五、JVM 与内存相关

### 5.1 堆大小设置不当

```text
Error occurred during initialization of VM
Could not reserve enough space for object heap
```

或者启动后很快 `OutOfMemoryError`。

原因与处理：

- `config/jvm.options` 中的 `-Xms` / `-Xmx` 超过了机器可用内存，JVM 连堆都申请不到。把它调到机器内存的一半以内，例如机器 8GB 就设 `-Xms2g` / `-Xmx2g`。
- `-Xms` 与 `-Xmx` 应设成相同值，避免运行时扩缩堆。
- 堆不宜超过 31GB：超过后 JVM 失去压缩对象指针（Compressed OOPs），实际可用内存反而变小。
- 不要用 `ES_JAVA_OPTS` 或环境变量 `JAVA_OPTS` 长期覆盖堆配置，升级时容易丢失。

### 5.2 JDK 版本不匹配

```text
the default discovery settings are unsuitable for production use; at least one of [discovery.seed_hosts, discovery.seed_providers, cluster.initial_master_nodes] must be configured
```

或启动日志中出现 `UnsupportedClassVersionError`、模块加载失败等。

处理：

- 7.x 发行包自带 JDK，直接用它，不要用系统 JDK（避免版本冲突）。
- 需要换 JDK 时，通过 `ES_JAVA_HOME` 指定，**不要改 `JAVA_HOME`**（ES 7.x 起推荐使用 `ES_JAVA_HOME`）。
- JDK 版本与 ES 版本的兼容矩阵请以官方文档为准。

## 六、discovery 相关（单节点最常踩）

### 6.1 报错信息

```text
the default discovery settings are unsuitable for production use; at least one of
[discovery.seed_hosts, discovery.seed_providers, cluster.initial_master_nodes] must be configured
```

或者节点一直停在等待状态：

```text
master not discovered or elected yet, an election requires a node with id [...],
have discovered [...] which is not a quorum
```

### 6.2 原因

ES 7.x 引入了全新的集群协调机制（Zen2）。`network.host` 一旦不是回环地址，节点就进入「生产模式」，此时必须显式配置节点发现：

- `discovery.seed_hosts`：告诉节点去哪些地址找其他节点；
- `cluster.initial_master_nodes`：全新集群第一次启动时，用来做初始选主的节点名列表。

单节点机器没有其他节点可发现，于是永远选不出 master，集群进入不可用状态。

### 6.3 修复办法

单机试用：

```yaml
# elasticsearch.yml
discovery.type: single-node
```

多节点集群：

```yaml
# 每个节点都配：种子主机列表（用 transport 端口 9300，填其他节点的地址）
discovery.seed_hosts:
  - 192.168.1.101
  - 192.168.1.102
  - 192.168.1.103

# 仅在全新集群首次启动时需要；启动成功后建议移除，避免误加节点时产生脑裂
cluster.initial_master_nodes:
  - node-1
  - node-2
  - node-3
```

注意：

- `cluster.initial_master_nodes` 的值是**节点名（`node.name`）**，不是 IP。
- 已经建立过集群元数据的节点，再次重启时不要重复保留 `cluster.initial_master_nodes`，否则可能引发「双集群/脑裂」。
- `discovery.seed_hosts` 里不要写 `127.0.0.1`，要写其他节点可达的真实地址。

## 七、端口冲突与网络问题

### 7.1 端口被占用

```text
BindTransportException: Failed to bind to [9300]
Address already in use
```

处理：

```bash
# 查出占用端口的进程
netstat -tlnp | grep 9200
# 或者
ss -tlnp | grep 9200

# 杀掉冲突进程，或在 elasticsearch.yml 中换端口
http.port: 9201
transport.port: 9301
```

注意：同一台机器上跑多个 ES 节点时，必须保证 `data` 目录、日志目录、端口都不冲突。

### 7.2 无法被外部访问

服务启动了但别的机器 `curl` 不通，通常是：

- `network.host` 还是默认的 `127.0.0.1`（只监听回环）；
- 防火墙没放行：`firewall-cmd --add-port=9200/tcp --permanent && firewall-cmd --reload`，或 `ufw allow 9200`；
- 云主机安全组没放行。

### 7.3 绑定 0.0.0.0 之后启动失败

把 `network.host` 改成 `0.0.0.0` 后，节点进入生产模式，之前被跳过的 bootstrap check（`vm.max_map_count`、`nofile`、discovery 配置等）会变成硬性失败。此时把本篇第二、三、四、六节的问题逐一修完即可。

## 八、配置与数据相关

### 8.1 YAML 语法错误

```text
Failed to load settings from [elasticsearch.yml]
```

常见原因：用了 Tab 缩进、冒号后面没有空格、值里有特殊字符没加引号、中文注释编码异常。逐行检查，改完前台启动看首屏日志。

### 8.2 数据目录不可写或被锁

```text
java.io.IOException: failed to obtain lock on /path/data/nodes/0
```

原因：同一个 `path.data` 被两个 ES 进程使用（常见于「以为进程已经停了其实还在跑」），或目录权限不足。

```bash
# 确认没有残留进程
ps -ef | grep elasticsearch
# 确认目录属主正确
chown -R elasticsearch:elasticsearch /path/data
```

不要手工删除 `data/nodes/0` 下的文件，除非确认要丢弃集群数据。

### 8.3 磁盘水位超限

```text
flood stage disk watermark [95%] exceeded on [...], all indices on this node are marked read-only
```

此时索引会变成只读（`read_only_allow_delete`），写入报 403。先清理磁盘空间（删除过期索引、扩盘），再解除只读：

```bash
# 解除所有索引的只读状态
curl -X PUT "http://localhost:9200/_all/_settings" \
  -H "Content-Type: application/json" \
  -d '{"index.blocks.read_only_allow_delete": null}'
```

`null` 表示移除该设置项。预防手段是提前配置磁盘水位（`cluster.routing.allocation.disk.watermark.low/high/flood_stage`）与监控告警。

### 8.4 安全相关启动失败

开启 `xpack.security.enabled: true` 后，多节点且绑定非回环地址时，未启用 transport TLS 会导致 bootstrap check 失败并退出。生产集群必须配置证书（用 `bin/elasticsearch-certutil` 生成），或单机场景只监听本地回环地址。

### 启动阶段与 bootstrap check 清单

```mermaid
flowchart TD
    A["执行 ./bin/elasticsearch"] --> B["读取 config/elasticsearch.yml<br/>语法错 → Failed to load settings"]
    B --> C["初始化 JVM<br/>堆申请失败 → Could not reserve enough space"]
    C --> D{"当前用户是 root?"}
    D -->|是| E["直接退出：can not run elasticsearch as root"]
    D -->|否| F["加载插件与模块<br/>JDK 不匹配 → 类加载失败"]
    F --> G["绑定端口 9200 / 9300<br/>被占用 → Failed to bind"]
    G --> H["锁数据目录 data/nodes/0<br/>残留进程 → failed to obtain lock"]
    H --> I["执行 bootstrap check"]
    I --> J{"开发模式还是生产模式?"}
    J -->|network.host 是回环| K["只打印 WARN，继续启动"]
    J -->|绑定了非回环地址| L["全部检查项硬性生效<br/>任一不满足即退出"]
    K --> M["节点发现与选主"]
    L --> M
    M --> N{"选出 master 了吗?"}
    N -->|否| O["master not discovered or elected yet<br/>discovery 配置问题"]
    N -->|是| P["集群状态恢复<br/>磁盘水位超限 → 索引置为只读"]
    P --> Q["启动成功：started"]
```

图解说明：

- 这条链路解释了「为什么第一条 ERROR 不是根因」：上游失败（如 root 用户、YAML 语法）会让下游报出一串看似无关的错误。
- 关键分叉是开发模式与生产模式：绑定回环地址时很多检查只是警告，一旦改成 `0.0.0.0` 或真实 IP，同样的检查就会变成致命错误——所以「本地能起、放开外网就起不来」是正常现象。
- 端口绑定与数据目录锁这两个阶段对应「以为停了其实还在跑」这类问题，排查时先 `ps -ef | grep elasticsearch`。
- 最后的集群状态恢复阶段可能出现磁盘水位超限：进程是起来的，但索引被置为只读，写入报 403，容易被误判成启动成功。

```text
bootstrap check 清单（按修复难度排序）

  必须满足（生产模式下硬性失败）
  ┌────────────────────────────────┬────────────────────────────────────┐
  │ 检查项                          │ 修复方向                            │
  ├────────────────────────────────┼────────────────────────────────────┤
  │ 运行用户非 root                  │ groupadd/useradd + chown -R         │
  │ vm.max_map_count ≥ 262144      │ sysctl -w / /etc/sysctl.d/          │
  │ nofile ≥ 65535                 │ ulimit -n / limits.conf / systemd   │
  │ nproc ≥ 4096                   │ ulimit -u / limits.conf             │
  │ discovery 配置完整               │ single-node 或 seed_hosts + 初始主节点│
  │ transport TLS（开了安全功能时）   │ elasticsearch-certutil 生成证书     │
  │ 堆大小合理                       │ -Xms = -Xmx ≤ 内存一半              │
  │ 磁盘空间未达 flood stage        │ 清理索引 / 扩盘 / 调水位阈值          │
  └────────────────────────────────┴────────────────────────────────────┘

  三种「改了不生效」的典型：
    · limits.conf  → 必须重新登录该用户会话（su - elasticsearch）
    · sysctl -w    → 重启失效，要写 /etc/sysctl.d/*.conf 再 sysctl --system
    · systemd 服务 → 不读 limits.conf，要改 service 文件的 LimitNOFILE/LimitNPROC
```

图解说明：

- 清单按「从最常见到最容易被忽略」排列：root 用户与 vm.max_map_count 覆盖了绝大多数新手问题，discovery 与 TLS 是多节点集群的专属坑。
- 每项都给了修复方向，但真正要记住的是「改完怎么让它生效」——这才是排查时最容易卡住的地方。
- 第三块列出的三种「改了不生效」是高频复现问题：会话级限制、运行时内核参数、systemd 托管的服务各有各的加载时机。
- 磁盘水位项与其它项不同：它不会阻止启动，但会让索引变只读，属于「启动了但不可用」，症状要能对上号。

## 九、排查方法小结（清单）

```bash
# 1. 前台启动，看首屏日志（最重要）
./bin/elasticsearch

# 2. 看完整日志
tail -n 200 logs/<cluster_name>.log

# 3. 看启动相关日志
grep -i "bootstrap\|ERROR\|WARN" logs/<cluster_name>.log | head -50

# 4. 检查系统参数
sysctl vm.max_map_count
ulimit -n
ulimit -u
free -m
df -h

# 5. 检查端口占用
ss -tlnp | grep -E "9200|9300"

# 6. 检查进程与目录权限
ps -ef | grep elasticsearch
ls -ld data logs
```

思路总结：**先看第一条错误 → 判断是否生产模式 → 按「用户权限 / 内核参数 / 资源限制 / discovery 配置 / 端口网络 / 配置语法」六类归因 → 逐项验证修复**。绝大多数启动失败都不是 ES 本身的 bug，而是环境没满足它的运行前提。

### 六类归因速查

```text
把每条报错归到六类里，再去对应章节

  ① 用户权限类
     can not run elasticsearch as root
     AccessDeniedException: .../data/nodes
     → 建普通用户 + chown -R；确认没有用 root 跑
  ② 内核参数类
     vm.max_map_count [65530] is too low
     → sysctl -w 临时 + /etc/sysctl.d/*.conf 永久 + sysctl --system 加载
  ③ 资源限制类
     max file descriptors [4096] ... too low
     max number of threads [2048] ... too low
     → ulimit 临时 / limits.conf 永久（需重登会话）/ systemd 用 LimitNOFILE
  ④ discovery 配置类
     default discovery settings are unsuitable for production use
     master not discovered or elected yet
     → 单机 discovery.type: single-node；集群配 seed_hosts + initial_master_nodes
  ⑤ 端口与网络类
     Failed to bind to [9300] / Address already in use
     外部 curl 不通
     → ss -tlnp 查占用；network.host、firewalld/ufw/安全组放行
  ⑥ 配置与数据类
     Failed to load settings from [elasticsearch.yml]
     failed to obtain lock on /path/data/nodes/0
     flood stage disk watermark exceeded
     → YAML 语法（禁 Tab、冒号后空格）；残留进程；磁盘清理 + 解除只读

  一条隐藏主线：network.host 是不是回环地址
     回环 → 开发模式：部分检查只 WARN
     非回环 → 生产模式：同样的检查全部硬性失败
     这解释了"本地能起、放开外网就起不来"
```

图解说明：

- 六类归因是本篇的骨架：遇到新报错时先归类，再回对应章节找具体命令，比逐条搜索报错文案快得多。
- 隐藏主线（开发模式 vs 生产模式）是理解 ES 启动行为的关键，它让同一份配置在不同网络绑定下表现完全不同。
- 第③类最容易「改了不生效」，因为 limits.conf 依赖会话重登、systemd 服务则完全不受 limits.conf 控制。
- 第⑥类里的磁盘水位属于「进程起来了但不可用」，症状是写入 403 而不是启动失败，排查时要能对上号。

## 十、常见注意事项

1. 不要用 `kill -9` 强杀 ES，优雅停止用 `kill <pid>`，否则可能留下需要恢复的索引状态。
2. 修改系统参数后要重新登录会话（`limits.conf`）或重新加载（`sysctl --system`）才生效。
3. 生产环境不要用 `discovery.type: single-node`，也不要把 9200 暴露到公网。
4. 升级或改配置前先备份 `config/` 与数据目录（或至少确认快照可用）。
5. 版本差异很大：6.x / 7.x / 8.x 的 discovery、type、安全默认行为都不同，遇到与本文不符的现象请以具体版本的官方文档为准。

## 相关笔记

- [elasticsearch 环境安装(linux)](elasticsearch-install-linux.md)
- [es对比关系型数据库](es-vs-rdbms.md)
- [es设置密码](es-set-password.md)
- [mongodb-介绍](../web-service-notes/mongodb-introduction.md)
- [mongodb-安装](../web-service-notes/mongodb-install.md)
