---
title: ElasticSearch 环境安装（Linux）
notebook: 专业技能
section: Elasticsearch
source: OneNote 本地全文索引导出
---

# ElasticSearch 环境安装（Linux）

ElasticSearch 环境安装（Linux）

## 一、背景与前置说明

Elasticsearch（以下简称 ES）是一个基于 Lucene 的分布式搜索与分析引擎，常用于日志检索、全文搜索、指标聚合等场景。早期版本（6.x 及更早）需要自己安装 JDK，从 7.x 开始官方发行包内置了 JDK（OpenJDK），因此解压即可运行，不再需要单独配置 `JAVA_HOME`。

本篇记录的是在 Linux（x86_64）上手工解压安装 ES 7.1.1 的完整过程，属于「绿色包安装」方式，与 `rpm`/`deb` 包安装相比，它的优点是不依赖系统包管理器、目录结构完全可控；缺点是需要自己处理用户、权限、系统参数等配置，没有 systemd 服务托管。

安装前需要确认的几件事：

- 操作系统位数：ES 官方只提供 64 位发行包，32 位系统无法运行。
- 内存：ES 默认堆大小为 1GB，官方建议机器内存不低于 4GB，生产环境一般给到 8GB 以上。
- 用户：ES 不允许以 `root` 身份启动，必须创建普通用户。这一点是新手最常踩的第一个坑。

> 版本相关差异：本文命令基于 7.1.1。7.x 之后的配置项、启动参数、安全特性变化较大（例如 8.x 默认开启安全认证），实际操作请以具体版本的官方文档为准。

## 二、下载安装包

1.Elasticsearch下载地址：

https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.1.1-linux-x86_64.tar.gz

这是 Elastic 官方制品仓库（artifacts.elastic.co）的直链地址，访问该域名可以拿到历代版本的全部发行包。在可以联网的机器上直接下载：

```bash
# 下载 7.1.1 的 Linux x86_64 发行包
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.1.1-linux-x86_64.tar.gz

# 如果 wget 不可用，也可以用 curl
curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.1.1-linux-x86_64.tar.gz
```

下载完成后建议校验一下文件完整性（官方同目录下提供 `.sha512` 文件）：

```bash
# 计算并比对校验值，确认包在传输过程中没有损坏
sha512sum elasticsearch-7.1.1-linux-x86_64.tar.gz
```

如果机器不能访问外网，可以先在能联网的机器上下载，再通过 `scp`、`sftp` 或内网文件服务器拷到目标机器上。

## 三、解压到指定目录

2.解压elasticsearch-7.1.1-linux-x86_64.tar.gz到/usr/local/目录：

```bash
tar -avxf elasticsearch-7.1.1-linux-x86_64.tar.gz -C /usr/local/
```

说明：

- `-C /usr/local/` 指定解压到哪个目录，目录必须已存在。
- 原始笔记中的写法是 `tar -avxf`。`-a`（auto-compress）是「按扩展名自动选择压缩算法」的选项，按 GNU tar 的设计主要用于打包（create）场景，解压时通常不需要。在多数环境下更常用、也更稳妥的写法是：

```bash
# 最常见的 gzip 压缩包解压写法
tar -zxvf elasticsearch-7.1.1-linux-x86_64.tar.gz -C /usr/local/

# 或者依赖 tar 自动识别压缩格式（较新的 GNU tar 支持）
tar -xvf elasticsearch-7.1.1-linux-x86_64.tar.gz -C /usr/local/
```

- `-v` 会把每个被解压的文件名打印出来，文件多时可以省略。

解压后目录结构大致如下：

```text
/usr/local/elasticsearch-7.1.1/
├── bin/            # 可执行脚本：elasticsearch、elasticsearch-plugin、elasticsearch-keystore 等
├── config/         # 配置文件：elasticsearch.yml、jvm.options、log4j2.properties
├── data/           # 数据目录（默认不存在，需要时自行创建）
├── lib/            # 依赖的 jar 包
├── logs/           # 日志目录
├── modules/        # 官方模块：x-pack、ingest-common、lang-painless 等
└── plugins/        # 第三方插件目录
```

为了后续命令简短，可以做一个软链接：

```bash
ln -s /usr/local/elasticsearch-7.1.1 /usr/local/elasticsearch
```

## 四、创建运行用户（关键步骤）

ES 启动时会检查当前用户，若为 `root` 直接报错退出：

```text
can not run elasticsearch as root
```

因此需要创建一个专用用户，并把这套目录的所有者改成它：

```bash
# 1. 创建用户组（-g 指定组名）
groupadd elasticsearch

# 2. 创建用户并加入该组（-g 组名 -m 自动创建家目录 -s 指定 shell）
useradd -g elasticsearch -m -s /bin/bash elasticsearch

# 3. 把解压目录的属主改为新用户（-R 递归）
chown -R elasticsearch:elasticsearch /usr/local/elasticsearch-7.1.1
```

之后的所有启动、配置操作，都建议切换到该用户执行：

```bash
# 切换用户
su - elasticsearch
```

## 五、目录与配置修改

3.进入解压后的elasticsearch目录：

```bash
cd /usr/local/elasticsearch-7.1.1
```

### 5.1 新建 data 目录

（1）新建data目录：

```bash
mkdir data
```

说明：ES 默认把数据写在解压目录下的 `data/` 中。这里显式新建 `data` 目录，是为了让它与 `config`、`logs` 一样位于同一级，便于统一管理；生产环境更常见的做法是把数据目录挂到独立的磁盘或分区上（通过 `path.data` 指定），避免数据盘写满影响根分区。

### 5.2 修改 config/elasticsearch.yml

（2）修改config/elasticsearch.yml：

```bash
vim config/elasticsearch.yml
```

取消下列项注释并修改：

```yaml
# 集群名称：同一集群内的节点必须一致，否则节点互相发现不了
cluster.name: my-application

# 节点名称：同一集群内唯一，默认取主机名
node.name: node-1

# 数据目录与日志目录（7.x 的 path.data / path.logs）
path.data: /usr/local/elasticsearch-7.1.1/data
path.logs: /usr/local/elasticsearch-7.1.1/logs

# 绑定地址：默认只监听 127.0.0.1，只能本机访问
# 需要被外部访问时改为 0.0.0.0（生产环境建议配合防火墙与内网隔离）
network.host: 0.0.0.0

# HTTP 端口，默认 9200；集群内部通信端口默认 9300（transport）
http.port: 9200

# 单节点部署时必须加这一行，否则节点会因为找不到主节点而启动失败
discovery.type: single-node
```

要点说明：

- `cluster.name` 是集群身份标识，日志里出现 `cluster.name [xxx] not found` 类提示，通常就是集群名写错了。
- `node.name` 用来在集群状态里区分节点，建议起一个有意义的名字，如 `es-node-1`。
- `network.host` 是安全与连通性的关键项。只本机使用就保持 `127.0.0.1`；要给其他机器访问才需要放开，并且一定要配合防火墙规则（只允许可信网段访问 9200/9300）。
- `discovery.type: single-node` 只在单机试用时使用，正式集群要改用 `discovery.seed_hosts` + `cluster.initial_master_nodes` 的方式做节点发现。
- 配置文件是 YAML 格式，缩进用空格、冒号后必须有一个空格，**不能用 Tab**，否则启动会直接解析失败并退出。

### 5.3 JVM 堆大小（可选）

ES 默认堆为 1GB，一般通过 `config/jvm.options` 中的 `-Xms`/`-Xmx` 调整：

```bash
vim config/jvm.options
```

```text
# 堆大小应设置为相同值，避免运行时扩缩堆带来的抖动
-Xms2g
-Xmx2g
```

经验值：堆大小建议不超过机器物理内存的一半，且通常不超过 31GB（超过后 JVM 会失去压缩对象指针，内存利用率反而下降）。另一半内存要留给 Lucene 的操作系统页缓存（page cache），这对搜索性能影响很大。

## 六、系统参数检查与调整

ES 启动时会做 bootstrap check（引导检查），不合规会直接拒绝启动（前台模式下可能只是警告，后台/生产模式下是硬性失败）。

### 6.1 虚拟内存区域数 vm.max_map_count

```text
max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
```

解决办法：

```bash
# 临时生效（重启后失效）
sudo sysctl -w vm.max_map_count=262144

# 永久生效：写入 sysctl 配置目录
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf
sudo sysctl --system
```

### 6.2 文件描述符数

```bash
# 检查当前用户上限，ES 要求至少 65535
ulimit -n

# 临时调整
ulimit -n 65535

# 永久调整：编辑 /etc/security/limits.conf，追加下面两行
# elasticsearch  -  nofile  65535
```

### 6.3 关闭 swap（推荐）

```bash
# 临时关闭
sudo swapoff -a

# 永久关闭：注释掉 /etc/fstab 中的 swap 行
```

交换分区会把堆内存换出到磁盘，严重拖慢检索与 GC。也可以在 `elasticsearch.yml` 中设置 `bootstrap.memory_lock: true` 来锁定内存，此时需要给用户 `memlock` 权限。

### 6.4 最大线程数

```bash
# 查看
ulimit -u

# 永久调整：在 /etc/security/limits.conf 中追加
# elasticsearch  -  nproc  4096
```

## 七、启动与验证

### 7.1 前台启动（调试用）

```bash
# 切换到 es 用户后执行
cd /usr/local/elasticsearch-7.1.1
./bin/elasticsearch
```

前台启动会把日志直接打在终端上，方便定位问题。确认没问题后用 `Ctrl+C` 停掉，再改为后台启动。

### 7.2 后台启动（daemon）

```bash
# -d 表示以守护进程方式运行，-p 指定 pid 文件
./bin/elasticsearch -d -p /usr/local/elasticsearch-7.1.1/es.pid
```

停止：

```bash
# 优雅停止（推荐，会完成数据落盘与集群退出流程）
kill $(cat /usr/local/elasticsearch-7.1.1/es.pid)
```

不要用 `kill -9` 强制杀进程，除非进程已经无法正常退出——ES 依赖 Lucene 的段提交机制，暴力杀进程可能留下需要恢复的索引数据。

### 7.3 验证服务

```bash
# 访问根节点，返回集群基本信息
curl http://localhost:9200
```

正常输出形如：

```json
{
  "name" : "node-1",
  "cluster_name" : "my-application",
  "cluster_uuid" : "xJ3l0kxxxxxxxxxxxxxx",
  "version" : {
    "number" : "7.1.1",
    "build_flavor" : "default",
    "build_type" : "tar",
    "build_hash" : "xxxxxx",
    "build_date" : "2019-05-29T13:16:29.991138Z",
    "build_snapshot" : false,
    "lucene_version" : "8.0.0",
    "minimum_wire_compatibility_version" : "6.7.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

其中 `tagline` 的 `You Know, for Search` 是 ES 的标志性问候语，说明服务已经正常起来。

再做一次健康检查：

```bash
# 集群健康状态：green 全正常，yellow 副本未分配，red 有主分片不可用
curl http://localhost:9200/_cluster/health?pretty

# 查看所有节点
curl http://localhost:9200/_cat/nodes?v

# 查看索引列表
curl http://localhost:9200/_cat/indices?v
```

单节点环境下健康状态通常是 `yellow`，原因是默认每个索引有 1 个副本，而副本不能和主分片放在同一节点上——这不是故障，属于预期现象。

### 7.4 写一个测试文档

```bash
# 新建索引并写入一条文档
curl -X PUT "http://localhost:9200/test_index/_doc/1?pretty" \
  -H "Content-Type: application/json" \
  -d '{"title":"环境安装","author":"me","createTime":"2019-06-01"}'

# 检索该文档
curl "http://localhost:9200/test_index/_doc/1?pretty"
```

能正常返回文档内容，说明读写链路已通。

## 八、常见问题与注意事项

1. **以 root 启动报错**：必须创建普通用户并 `chown` 目录。
2. **`vm.max_map_count` 太小**：见 6.1，临时用 `sysctl -w`，长期写入 `/etc/sysctl.d/`。
3. **端口被占用**：`BindTransportException ... Address already in use`，用 `netstat -tlnp | grep 9200` 查占用进程，改 `http.port` 或停掉冲突进程。
4. **配置语法错误**：YAML 缩进错误、用了 Tab、冒号后缺空格，都会导致 `Failed to load settings` 并退出。改完可用 `./bin/elasticsearch --help` 或直接前台启动观察首屏日志。
5. **内存不足**：机器内存太小或堆设置过大，会出现进程被 OOM killer 杀掉，日志里有 `OutOfMemoryError`。把 `-Xms/-Xmx` 调小，或加内存。
6. **外部访问不了**：只改了 `network.host` 还不够，还要确认防火墙（`firewalld`/`iptables`/云安全组）放行了 9200。
7. **磁盘空间**：数据目录所在分区写满会导致索引变为只读（`read_only_allow_delete`），需要先清理空间再重置该状态。
8. **生产环境不要用 `discovery.type: single-node`**，也不要图省事用 `-Xmx` 超过物理内存一半。
9. **不要把 9200 直接暴露在公网**：ES 无认证时任何人都能读写数据，早年大量「ES 被勒索」事件就是因此发生的。至少应加防火墙白名单、网关鉴权，或启用 X-Pack 安全认证。

## 九、小结

整条安装链路的顺序是：下载 → 解压到 `/usr/local/` → 建普通用户并授权 → 建 `data` 目录 → 改 `config/elasticsearch.yml` → 调系统参数（`vm.max_map_count`、文件描述符、swap）→ 启动 → `curl` 验证 → 写入测试文档验证读写。真正容易出问题的不是安装包本身，而是「用户权限」和「系统内核参数」这两块，先把这两点处理好，后面基本一路顺畅。

## 相关笔记

- [es对比关系型数据库](es%E5%AF%B9%E6%AF%94%E5%85%B3%E7%B3%BB%E5%9E%8B%E6%95%B0%E6%8D%AE%E5%BA%93.md)
- [es设置密码](es%E8%AE%BE%E7%BD%AE%E5%AF%86%E7%A0%81.md)
- [启动报错](%E5%90%AF%E5%8A%A8%E6%8A%A5%E9%94%99.md)
- [mongodb-介绍](../web-service-notes/mongodb-%E4%BB%8B%E7%BB%8D.md)
- [mongodb-安装](../web-service-notes/mongodb-%E5%AE%89%E8%A3%85.md)
