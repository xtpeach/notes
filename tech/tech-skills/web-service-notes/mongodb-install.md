---
title: mongodb<安装>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# mongodb<安装>

> 说明：MongoDB 的正确拼写是 MongoDB（mongod 是服务端进程，mongosh 是客户端 Shell）。下文统一使用规范拼写，标题保留原始笔记的写法。

> **一句话**：安装本身只要「解压 → 配 dbPath/logPath → 启动 → mongosh 验证」四步，真正要花心思的是**网络暴露与认证、副本集、备份与升级路径**这三件事。

## 一、安装前准备

MongoDB 是 C++ 编写的跨平台文档数据库，安装前需要确认以下几点：

- **版本与平台支持**：MongoDB 官方对各操作系统版本的支持矩阵随版本变化，较新的版本（6.0 以后）对 CPU 指令集有要求（例如需要 AVX 支持），老机器可能无法启动。**以具体版本的官方文档为准**。
- **默认端口**：服务端 `27017`；分片集群中 mongos 默认 `27017`，配置服务器（config server）常用 `27019`，分片节点常用 `27018`。
- **目录规划**：数据目录（dbPath）、日志目录、配置文件路径要提前规划，生产环境建议把数据目录挂载到独立磁盘（SSD）。
- **内存**：WiredTiger 存储引擎的缓存默认约为"物理内存 - 1 GB"的一半（具体公式随版本变化），单机多实例部署时需要主动调小 `storage.wiredTiger.engineConfig.cacheSizeGB`，否则会互相抢内存。
- **磁盘**：需要为日志（journal）、索引、oplog（副本集场景）预留空间；副本集 oplog 默认大小随版本与磁盘容量而定。

### 1.1 安装全流程总览

```mermaid
flowchart TD
    A[确认版本与平台支持<br/>CPU 指令集 / OS 矩阵] --> B[规划目录<br/>dbPath / logPath / 配置文件]
    B --> C[规划端口与内存<br/>27017 / cacheSizeGB]
    C --> D{选择安装方式}
    D -->|Windows MSI| E[双击安装<br/>勾选 Install MongoD as a Service]
    D -->|Windows zip| F[解压 + 手动建目录<br/>命令行前台启动]
    D -->|Linux 官方仓库| G[导入公钥 → 加源 → apt/yum install]
    D -->|Linux tar 包| H[解压到 /opt<br/>手工建目录与环境变量]
    E --> I[启动服务]
    F --> I
    G --> J[systemctl enable + start]
    H --> I
    J --> K[mongosh 连接验证<br/>ping / show dbs]
    I --> K
    K --> L{生产环境?}
    L -->|是| M[开认证: 建管理员 → 改配置 → 重启]
    L -->|是| N[搭副本集 rs.initiate]
    L -->|否| O[安装完成]
    M --> P[备份策略: mongodump / 快照]
    N --> P
```

图解说明：

- 整条流程的前三步（版本、目录、端口内存）是最容易跳过、也最容易出问题的环节——绝大多数"启动即退出"都能追到这三步。
- 四种安装方式最终汇合到同一个目标：**让 mongod 进程跑起来并能连上**，差别只在谁来托管它（服务/命令行/systemd）。
- 验证之后才分叉出生产加固：认证、副本集、备份，三件事彼此独立但都建议在投产前做完。
- 注意图里"先无认证启动 → 建管理员 → 再开认证重启"的顺序不能颠倒，否则会出现没有管理员可用的死锁状态。

### 1.2 目录与端口规划示意

```text
单实例（开发）
┌──────────────────────────────────────────┐
│ D:\mongodb\                               │
│  ├─ bin\        mongod.exe / mongosh.exe  │
│  ├─ data\       ← --dbpath（数据文件）     │
│  ├─ log\        ← --logpath（日志）        │
│  └─ mongod.conf ← --config               │
└──────────────────────────────────────────┘
        监听 127.0.0.1:27017

副本集（单机三节点示意）
┌──────────────┬──────────────┬──────────────┐
│ 节点 0        │ 节点 1        │ 节点 2        │
│ :27017       │ :27018       │ :27019       │
│ /data/rs0    │ /data/rs1    │ /data/rs2    │
└──────────────┴──────────────┴──────────────┘
        三者同属 replSetName: rs0

分片集群
  config server（:27019）  ← 存元数据
  mongos（:27017）         ← 路由入口，客户端连它
  shard 节点（:27018 起）   ← 存实际数据
```

图解说明：

- 单实例只需三样东西：可执行文件、数据目录、日志目录，其余都是可选项。
- 副本集的关键是**同一个 replSetName + 各自独立的端口与数据目录**，三节点不能共用 dbPath。
- 分片集群里客户端连的是 mongos 而不是 shard，config server 负责元数据，部署复杂度远高于副本集。
- 生产环境强烈建议把数据目录放到独立磁盘，I/O 是 MongoDB 最常见的瓶颈。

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

```text
Windows 安装两条路的差异

MSI 向导
  ├─ 自动写注册表、注册服务、创建 data/log 目录
  ├─ 自动把 bin 加入 PATH
  └─ 装完即 `net start MongoDB`，省事但路径默认在 C:\Program Files

zip 免安装
  ├─ 解压即用，目录完全自己定（适合放 D 盘 / U 盘）
  ├─ 必须手动建 data/log 目录，否则启动报 dbPath 不存在
  ├─ PATH 需手工加，或者每次写全路径
  └─ 不注册服务，长期使用要自己写启动脚本

共同点：mongod.exe 都是同一个二进制，运行时行为完全一致
```

图解说明：

- 两条路的**运行时完全一样**，差异只在"谁来配环境变量、谁来托管进程"。
- MSI 的默认路径在 `C:\Program Files`（含空格），后续手写命令时要记得加引号。
- zip 版最容易漏的是"手动建数据目录"——dbPath 不存在时 mongod 会直接退出并报错。
- 不注册服务时 mongod 是前台进程，窗口关掉就停；长期使用一定要注册服务。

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

```text
验证成功的判定标准

  ping 返回 { ok: 1 }         ← 服务端活着且可响应
  show dbs 能列出 admin/local ← 权限与元数据读取正常
  insertOne + find 能取回     ← 读写链路通畅（注意数据库是惰性创建的）

常见的"假成功"：
  连上了但没有库 → 正常，MongoDB 惰性创建，插入数据后才出现
  show dbs 报错 → 可能已开认证但没带凭据
```

图解说明：

- `ping` 只验证"进程活着且网络可达"，不能证明读写正常；`insertOne + find` 才是完整链路验证。
- 数据库是**惰性创建**的：只 `use test` 而不写数据，`show dbs` 里看不到 test，这是设计行为不是故障。
- 开了认证后 `show dbs` 可能因权限不足报错，此时要先带凭据连接。
- Compass 图形化连接只是替代命令行，验证标准相同。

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

```text
仓库安装 vs tar 包安装

仓库（apt/yum）                       tar 包
├─ 自动装 mongod.service              ├─ 无 service 文件，需自写
├─ 目录标准化:                          ├─ 目录全自定义:
│   /var/lib/mongodb（数据）            │   /data/db（数据）
│   /var/log/mongodb（日志）            │   /var/log/mongodb（日志）
│   /etc/mongod.conf（配置）            │   /opt/mongodb/mongod.conf
├─ 默认监听 127.0.0.1:27017            ├─ 由命令行参数决定
├─ 升级走包管理器，依赖一致             ├─ 升级 = 换目录，可多版本并存
└─ 装完不自动启动（最常见坑）            └─ 需自己 --fork 或写 systemd
```

图解说明：

- 仓库方式的最大优势是**目录与配置标准化**，运维脚本可以直接写死路径；tar 包则胜在灵活与多版本并存。
- 仓库安装**不会自动启动服务**，这是"装完访问不了"的头号原因，务必执行 `systemctl enable && start`。
- tar 包必须自己处理目录权限（`chown`）与后台运行（`--fork`），漏了权限会直接启动失败。
- 升级路径也不同：仓库方式由包管理器统一升级，tar 包是换新目录 + 改 PATH/软链，适合需要灰度的场景。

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

```text
配置四段速记

  storage  → 数据放哪（dbPath）
  systemLog→ 日志放哪（path / append / rotate）
  net      → 谁能连（port / bindIp）   ← 安全关键
  security → 要不要密码（authorization）

  另有两个常见段：
  replication  → 副本集名字
  processManagement → 后台运行与 pid 文件
```

图解说明：

- 配置文件就是「把命令行参数写成 YAML」，四段各管一件事，`net` 与 `security` 是安全相关的两段。
- YAML 的**缩进敏感**是配置报错的高频来源：多一个空格或少一级就会解析失败，mongod 会直接退出。
- `bindIp: 127.0.0.1` 是默认且安全的值；改成 `0.0.0.0` 前必须先确认认证已开、防火墙已放行。
- `journal.enabled` 在新版本里已无需设置（始终开启），保留它通常无害但属于冗余项。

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

```mermaid
sequenceDiagram
    participant D as 运维
    participant M as mongod
    participant S as mongosh
    D->>M: 以无认证方式启动（authorization 未开）
    Note over M: 任何人可无密码连接
    D->>S: mongosh 连接
    S->>M: use admin<br/>db.createUser(admin, root)
    M-->>S: 创建成功
    Note over D: 此时才改配置文件
    D->>M: 改 mongod.conf<br/>security.authorization: enabled
    D->>M: 重启 mongod
    Note over M: 此后无凭据连接被拒绝
    D->>S: mongosh 带凭据连接
    S->>M: 认证 shop_app @ shop
    M-->>S: 通过，授予 readWrite
```

图解说明：

- 顺序**不能颠倒**：先开认证再创建管理员的话，没有任何账号存在，会把自己锁在门外。
- 管理员建在 `admin` 库且用 `root` 角色，业务账号建在业务库且只给 `readWrite`——这是最小权限原则的基本落地。
- `authenticationDatabase` 指定的是**账号所在的库**，不是要操作的库，写错会导致认证失败。
- 连接串里明文带密码方便但会进 shell 历史与日志，生产脚本应改用环境变量或配置文件。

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

```mermaid
flowchart TD
    A[客户端 / 驱动] -->|写操作| P[Primary 主节点<br/>:27017]
    A -->|读操作<br/>可指定读偏好| S1[Secondary :27018]
    A -->|读操作| S2[Secondary :27019]
    P -->|oplog 复制| S1
    P -->|oplog 复制| S2
    S1 -.->|主节点故障时选举| P
    S2 -.->|主节点故障时选举| P
    Note1[多数派存活才能选主<br/>三节点允许挂一个]
```

图解说明：

- 写操作只走 Primary，读操作可以按读偏好落到 Secondary——这是副本集既做高可用又做读扩展的原理。
- 数据一致性靠 **oplog 复制**：主节点把操作日志推给从节点，从节点重放后与主节点一致。
- 主节点挂了会触发选举，**必须多数派存活才能选出新主**，所以节点数取奇数（3 或 5）。
- 单机三节点用 `localhost` 只是演示；生产必须用可解析的主机名，否则节点间互相识别会出问题。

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

```text
启动即退出：按日志关键词定位

日志里看到                              多半是
─────────────────────────────────────────────────────
dbPath does not exist / permission     数据目录没建或没权限（最常见）
Address already in use                 27017 被占用（上次没退干净/另一个实例）
Error parsing YAML config             配置文件缩进或语法错
Unsupported CPU / illegal instruction  版本要求 AVX 等指令集，老机器不支持
shutting down with code: 100           通常是配置或路径问题，看前面几行
```

图解说明：

- `mongod` 启动失败时**日志才是唯一真相**，控制台那句"启动失败"没有信息量。
- 上面五行按出现频率排序：路径与权限问题占了大半，其次是端口占用与 YAML 缩进。
- 硬件指令集要求（AVX）是升级大版本后突然启动不了的高频原因，老机器升级前要先确认。
- `shutting down with code: 100` 只是退出码，真正的错误在它前面的日志行里。

## 五、小结

MongoDB 的安装有两条主线：**Windows 上用 MSI 一路下一步并注册服务**（开发最省事），**Linux 上用官方仓库 + systemd**（生产最规范）。核心步骤可归纳为：规划数据/日志目录 → 改 `mongod.conf`（`dbPath`、`bindIp`、端口）→ 启动 → `mongosh` 连接验证 → 生产环境补上认证与副本集。

真正需要重视的不是安装本身，而是三件事：**网络暴露与认证**（默认只监听本机且无认证，公网暴露等于数据裸奔）、**副本集**（单机无高可用，节点数建议为奇数且用主机名而非 localhost）、**备份与升级路径**（先备份再升级，遵循官方支持矩阵）。把这些做对，MongoDB 的运维才算合格。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-introduction-2.md)
- [elasticsearch-介绍](elasticsearch-introduction.md)
- [elasticsearch-安装](elasticsearch-install.md)
- [mongodb-介绍](mongodb-introduction.md)
- [rabbitmq-介绍](rabbitmq-introduction.md)
