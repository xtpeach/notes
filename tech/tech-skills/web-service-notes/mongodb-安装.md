---
title: mongodb<安装>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# mongodb<安装>

> 说明：MongoDB 的正确拼写是 MongoDB（mongod 是服务端进程，mongosh 是客户端 Shell）。下文统一使用规范拼写，标题保留原始笔记的写法。

## 一、安装前准备

MongoDB 是 C++ 编写的跨平台文档数据库，安装前需要确认以下几点：

- **版本与平台支持**：MongoDB 官方对各操作系统版本的支持矩阵随版本变化，较新的版本（6.0 以后）对 CPU 指令集有要求（例如需要 AVX 支持），老机器可能无法启动。**以具体版本的官方文档为准**。
- **默认端口**：服务端 `27017`；分片集群中 mongos 默认 `27017`，配置服务器（config server）常用 `27019`，分片节点常用 `27018`。
- **目录规划**：数据目录（dbPath）、日志目录、配置文件路径要提前规划，生产环境建议把数据目录挂载到独立磁盘（SSD）。
- **内存**：WiredTiger 存储引擎的缓存默认约为"物理内存 - 1 GB"的一半（具体公式随版本变化），单机多实例部署时需要主动调小 `storage.wiredTiger.engineConfig.cacheSizeGB`，否则会互相抢内存。
- **磁盘**：需要为日志（journal）、索引、oplog（副本集场景）预留空间；副本集 oplog 默认大小随版本与磁盘容量而定。

## 二、Windows 安装

**windows 安装：**

### 2.1 方式一：MSI 安装包（推荐）

1. 从 MongoDB 官网下载对应版本的 Windows `msi` 安装包（Community 版免费）；
2. 双击安装，可选"Complete"（完整）或"Custom"（自定义路径）；
3. 安装向导中可勾选 **Install MongoD as a Service**（把 mongod 注册为 Windows 服务），这一步建议勾选；
4. 可选勾选 **Install MongoDB Compass**（官方图形化客户端）；
5. 安装完成后，服务默认监听 `localhost:27017`，数据目录与日志目录由安装程序创建（通常在 `C:\Program Files\MongoDB\Server\<版本>\data` 与 `log` 下，实际以安装选项为准）。

如果安装时没有勾选服务，可以在安装完成后手动注册：

```bash
# 假设安装目录为 C:\Program Files\MongoDB\Server\7.0\bin
cd "C:\Program Files\MongoDB\Server\7.0\bin"

# 手动注册为服务（指定 dbpath 与 logpath；--logappend 表示追加日志）
mongod.exe --dbpath "D:\mongodb\data" --logpath "D:\mongodb\log\mongod.log" --logappend --install

# 也可以用配置文件方式
mongod.exe --config "D:\mongodb\mongod.conf" --install

# 启动 / 停止 / 卸载
net start MongoDB
net stop MongoDB
mongod.exe --remove
```

### 2.2 方式二：zip 免安装包

```bash
# 1. 解压到 D:\mongodb
# 2. 创建数据与日志目录
mkdir -p D:/mongodb/data D:/mongodb/log

# 3. 启动（前台，Ctrl+C 停止）
D:\mongodb\bin\mongod.exe --dbpath D:\mongodb\data --logpath D:\mongodb\log\mongod.log --logappend

# 4. 连接客户端（新版本使用 mongosh，老版本为 mongo）
D:\mongodb\bin\mongosh.exe "mongodb://localhost:27017"
```

Windows 下常见坑：

- **路径含空格**：用 `cd` 进入 bin 目录再执行命令，或把命令用双引号包起来。
- **权限**：以管理员身份运行 cmd/PowerShell 才有权限注册服务。
- **`mongod` 与 `mongosh` 不是一个东西**：`mongod` 是服务端，`mongosh`（5.0 之前的旧 Shell 叫 `mongo`）是客户端，5.0 之后旧 Shell 已随服务端包不再提供，需要单独下载 MongoDB Shell。
- **不要双击 mongod.exe**：它会前台启动并打印日志，窗口关闭即停止；长期使用请注册服务。

### 2.3 验证

```bash
# 客户端连接
mongosh "mongodb://localhost:27017"
# 进入后执行
show dbs                       # 查看数据库
db.version()                   # 查看服务端版本
db.runCommand({ ping: 1 })     # 心跳检测，返回 { ok: 1 } 即正常
use test                       # 切换/创建数据库（惰性创建，插入数据后才真正存在）
db.test.insertOne({ name: "hello", ts: new Date() })
db.test.find()
```

MongoDB Compass 也可以图形化连接：填入 `mongodb://localhost:27017` 即可。

## 三、Linux 安装

**Linux 安装：**

### 3.1 方式一：官方仓库安装（推荐）

不同发行版（Ubuntu/Debian、RHEL/CentOS、Rocky、Alma、SUSE、Amazon Linux）的仓库配置命令不同，大致流程一致，**具体版本号与命令以官方文档为准**：

```bash
# ---------- Ubuntu / Debian 示例 ----------
# 1. 导入官方公钥（版本号按实际替换）
wget -qO - https://www.mongodb.org/static/pgp/server-7.0.asc | \
  sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-7.0.gpg

# 2. 添加仓库源
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] \
  https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

# 3. 安装
sudo apt-get update
sudo apt-get install -y mongodb-org

# ---------- RHEL / CentOS / Rocky 示例 ----------
# 1. 创建 repo 文件 /etc/yum.repos.d/mongodb-org-7.0.repo，内容形如：
#    [mongodb-org-7.0]
#    name=MongoDB Repository
#    baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/7.0/$basearch/
#    gpgcheck=1
#    enabled=1
#    gpgkey=https://www.mongodb.org/static/pgp/server-7.0.asc

# 2. 安装
sudo yum install -y mongodb-org
```

安装包会带上 systemd 服务单元文件 `mongod.service`，但**默认不自动启动**：

```bash
sudo systemctl daemon-reload
sudo systemctl enable mongod     # 开机自启
sudo systemctl start mongod
sudo systemctl status mongod
sudo journalctl -u mongod -f    # 跟踪日志
```

默认配置：数据目录 `/var/lib/mongodb`，日志 `/var/log/mongodb/mongod.log`，配置文件 `/etc/mongod.conf`，监听 `127.0.0.1:27017`（仅本机可访问）。

### 3.2 方式二：tar 包安装

```bash
# 1. 下载并解压
wget https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-ubuntu2204-7.0.x.tgz
tar -zxvf mongodb-linux-x86_64-ubuntu2204-7.0.x.tgz -C /opt
mv /opt/mongodb-linux-x86_64-ubuntu2204-7.0.x /opt/mongodb

# 2. 创建数据与日志目录
sudo mkdir -p /data/db /var/log/mongodb
sudo chown -R $USER /data/db /var/log/mongodb

# 3. 配置环境变量（可选）
echo 'export PATH=/opt/mongodb/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# 4. 启动
mongod --dbpath /data/db --logpath /var/log/mongodb/mongod.log --fork   # --fork 后台启动
# 或使用配置文件
mongod --config /opt/mongodb/mongod.conf --fork
```

tar 包不带 systemd 单元，如需托管可自写 `mongod.service`，与 ES 的做法类似（指定 `User`、`ExecStart`、日志路径）。

### 3.3 配置文件（mongod.conf）

新版配置文件采用 YAML 格式（老版本为 INI 风格），常用项：

```yaml
# 数据与日志
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true            # 6.1 之后 journaling 始终开启，该项已不必要

systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log
  logRotate: reopen

net:
  port: 27017
  bindIp: 127.0.0.1           # 需要远程访问时改为 0.0.0.0 或具体 IP，务必配合防火墙与认证

processManagement:
  fork: true                 # 后台运行（Linux）
  pidFilePath: /var/run/mongodb/mongod.pid

# 副本集（可选）
replication:
  replSetName: rs0

# 认证（生产必开）
security:
  authorization: enabled

# 缓存大小（多实例共存时调小）
# storage.wiredTiger.engineConfig.cacheSizeGB: 4
```

### 3.4 开启认证与创建用户

**生产环境必须开启认证**，否则任何能连到端口的人都能读写全部数据。正确顺序是：先以无认证方式启动 → 在 `admin` 库创建管理员用户 → 改配置开启 `security.authorization: enabled` → 重启。

```javascript
// mongosh 连接后，创建超级管理员
use admin
db.createUser({
  user: "admin",
  pwd: "StrongPassword123!",
  roles: [ { role: "root", db: "admin" } ]
});

// 为业务库创建最小权限账号
use shop
db.createUser({
  user: "shop_app",
  pwd: "AppPassword123!",
  roles: [ { role: "readWrite", db: "shop" } ]
});
```

```bash
# 开启认证后连接需带凭据
mongosh "mongodb://shop_app:AppPassword123!@localhost:27017/shop"
# 或
mongosh --host localhost --port 27017 -u shop_app -p AppPassword123! --authenticationDatabase shop
```

### 3.5 副本集快速搭建（单机三节点示意）

```bash
# 启动三个 mongod（不同端口、不同数据目录）
mongod --replSet rs0 --port 27017 --dbpath /data/rs0 --bind_ip localhost --fork --logpath /var/log/mongodb/rs0.log
mongod --replSet rs0 --port 27018 --dbpath /data/rs1 --bind_ip localhost --fork --logpath /var/log/mongodb/rs1.log
mongod --replSet rs0 --port 27019 --dbpath /data/rs2 --bind_ip localhost --fork --logpath /var/log/mongodb/rs2.log

# 连接任意节点初始化副本集
mongosh --port 27017
```

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017" },
    { _id: 1, host: "localhost:27018" },
    { _id: 2, host: "localhost:27019" }
  ]
});

rs.status();      // 查看副本集状态
rs.conf();        // 查看配置
rs.add("host:port");   // 扩容节点
rs.stepDown();     // 主节点主动让位（维护时用）
```

注意：副本集各节点需要能互相解析主机名（生产环境建议用内部 DNS 或 `/etc/hosts`，不要用 `localhost`）。分片集群需要额外的 config server 与 mongos 路由进程，部署复杂度更高，建议参考官方文档逐步搭建。

## 四、常见问题与注意事项

1. **`mongod` 启动即退出**：看日志（`/var/log/mongodb/mongod.log` 或 `--logpath` 指定文件），常见原因是 dbPath 不存在/无权限、端口被占用、配置文件语法错误（YAML 缩进）。
2. **`IllegalOperation: Transaction numbers are only allowed...` 或 oplog 相关报错**：通常是把单机实例直接当副本集用，需正确配置 `replication.replSetName` 并 `rs.initiate()`。
3. **连接被拒绝**：`bindIp` 默认只监听 `127.0.0.1`，远程访问需修改并放行防火墙；同时注意不要把未开启认证的实例直接暴露到公网。
4. **`mongo` 命令不存在**：5.0 之后需要单独安装 MongoDB Shell（`mongosh`）。
5. **磁盘空间异常增长**：删除数据不会立即回收磁盘，需要执行 `db.repairDatabase()`（会锁库，建议在维护窗口）或直接重建/重建索引；更稳妥的是用 `compact` 或删除后重建集合。
6. **内存占用高**：WiredTiger 缓存会尽量用满，属于设计行为；多实例共存时调小 `cacheSizeGB`。
7. **大版本升级**：跨大版本升级需遵循官方的升级路径（不能跳过太多版本），升级前用 `mongodump` 或文件系统快照做备份，并检查驱动兼容性。
8. **备份恢复**：`mongodump` / `mongorestore` 适合中小数据量；大数据量建议用副本集快照（`mongodump --oplog` 或文件系统快照）。
9. **时间与时区**：日志与查询里的时间默认是 UTC，展示时注意时区转换。
10. **版本差异**：安装包内容、配置文件格式、默认参数（如 oplog 大小、journal 选项、是否自带 mongosh）随版本变化明显，本文所有命令与参数**以具体版本为准**。

## 五、小结

MongoDB 的安装有两条主线：**Windows 上用 MSI 一路下一步并注册服务**（开发最省事），**Linux 上用官方仓库 + systemd**（生产最规范）。核心步骤可归纳为：规划数据/日志目录 → 改 `mongod.conf`（`dbPath`、`bindIp`、端口）→ 启动 → `mongosh` 连接验证 → 生产环境补上认证与副本集。

真正需要重视的不是安装本身，而是三件事：**网络暴露与认证**（默认只监听本机且无认证，公网暴露等于数据裸奔）、**副本集**（单机无高可用，节点数建议为奇数且用主机名而非 localhost）、**备份与升级路径**（先备份再升级，遵循官方支持矩阵）。把这些做对，MongoDB 的运维才算合格。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-%E4%BB%8B%E7%BB%8D-2.md)
- [elasticsearch-介绍](elasticsearch-%E4%BB%8B%E7%BB%8D.md)
- [elasticsearch-安装](elasticsearch-%E5%AE%89%E8%A3%85.md)
- [mongodb-介绍](mongodb-%E4%BB%8B%E7%BB%8D.md)
- [rabbitmq-介绍](rabbitmq-%E4%BB%8B%E7%BB%8D.md)
