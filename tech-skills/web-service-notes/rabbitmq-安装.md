---
title: RabbitMQ<安装>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# RabbitMQ<安装>

## 一、背景：RabbitMQ 是什么，安装前要准备什么

**RabbitMQ** 是一款基于 **AMQP（Advanced Message Queuing Protocol，高级消息队列协议）** 的开源消息中间件，用 **Erlang** 编写。它实现了 AMQP 0-9-1，并额外提供 STOMP、MQTT、HTTP 等协议接入。它在系统里承担的角色是：把"生产者"和"消费者"解耦，异步削峰、流量缓冲、广播通知、任务分发。

安装前必须明确一件事：**RabbitMQ 的运行环境是 Erlang/OTP，Erlang 是必需依赖，不能跳过**。而且 Erlang 版本与 RabbitMQ 版本有严格的**兼容矩阵**，版本不匹配是安装失败最常见的原因之一。安装前请到 rabbitmq.com 官方文档核对"Which Erlang version / compatibility matrix"，本篇不写死具体版本号——**以具体版本与官方文档为准**。

部署方式总体有四种：

| 方式 | 适用场景 |
| --- | --- |
| 官方安装包（Windows） | 本地开发、测试机 |
| 发行版软件仓库包（Debian/Ubuntu/RHEL 系） | 生产环境（推荐，升级方便） |
| Docker 镜像 | 快速体验、CI、容器化环境 |
| 通用二进制 tar 包（generic unix） | 无包管理器的系统、需要自定义路径 |

## 二、安装前的通用检查

### 2.1 端口

RabbitMQ 会占用多个端口，规划防火墙与安全组时要注意：

| 端口 | 用途 |
| --- | --- |
| 5672 | AMQP 0-9-1 客户端接入（业务程序连这个） |
| 15672 | Management 管理控制台（HTTP API + Web UI） |
| 25672 | 节点间通信（集群、Erlang 分布式），不应对外暴露 |
| 4369 | EPMD（Erlang Port Mapper Daemon），节点发现 |
| 61613 / 15674 | STOMP 文本协议 / Web-STOMP（需启用对应插件） |
| 1883 | MQTT（需启用 `rabbitmq_mqtt` 插件） |

### 2.2 系统资源

- **文件描述符**：`rabbitmq-server` 是 Erlang 进程，每条连接与每条队列都占用 fd，官方建议把 `ulimit -n` 调高（常见做法是设到 4096 以上）。生产环境务必检查 `ulimit -n`，否则会出现"连接数上不去"的怪现象。
- **磁盘空间**：RabbitMQ 有磁盘告警机制（默认当可用空间低于阈值时阻塞生产者，防止磁盘写满）。虚拟机磁盘要留足。
- **主机名**：RabbitMQ 节点名默认基于主机名（`rabbit@hostname`）。安装前确认主机名已正确设置且可解析，改主机名会影响节点身份。
- **Erlang Cookie**：集群场景下各节点必须共享同一个 cookie（Linux 默认在 `/var/lib/rabbitmq/.erlang.cookie` 或 `~/.erlang.cookie`），权限应为 `400` 且属主正确。

## 三、Windows 安装

### 3.1 步骤

1. **安装 Erlang/OTP**：从 Erlang 官方（erlang.org）或 RabbitMQ 官网的下载页取得与目标 RabbitMQ 版本匹配的 Erlang 安装包，按向导安装（默认路径通常在 `C:\Program Files\Erlang OTP\...`）。
2. **配置环境变量**：把 Erlang 的安装目录设为 `ERLANG_HOME`，并把 `%ERLANG_HOME%\bin` 加入 `Path`。
   ```text
   变量名：ERLANG_HOME
   变量值：C:\Program Files\Erlang OTP\（你的实际安装目录）
   ```
3. **安装 RabbitMQ**：运行官方 `rabbitmq-server-<版本>.exe` 安装包（**注意不要用 zip 便携版做服务部署**），按向导安装，默认会装成 Windows 服务 `RabbitMQ`。
4. **安装/启动服务（命令行方式）**：管理员权限打开 cmd，切换到 `C:\Program Files\RabbitMQ Server\rabbitmq_server-<版本>\sbin`，执行：
   ```bash
   rabbitmq-service install      # 注册为 Windows 服务
   rabbitmq-service start        # 启动服务
   rabbitmq-service stop         # 停止服务
   rabbitmq-service remove       # 卸载服务
   ```
   也可以直接在"服务"面板（`services.msc`）里启动/停止 `RabbitMQ`。
5. **启用管理插件**：
   ```bash
   rabbitmq-plugins enable rabbitmq_management
   ```
   启用后需要重启服务（或 `rabbitmqctl stop_app && rabbitmqctl start_app`）。
6. **访问控制台**：浏览器打开 `http://localhost:15672`，默认账号密码 `guest` / `guest`。注意：**`guest` 用户默认只能从本机（loopback）登录**，远程访问会被拒绝。

### 3.2 常见 Windows 问题

- **`ERLANG_HOME` 未配置或指向错误目录**：安装服务时报 "ERLANG_HOME not set" 或找不到 `erl.exe`。修正环境变量后需**重新打开 cmd**（环境变量不会在已有会话中刷新），再执行 `rabbitmq-service install`。
- **Erlang 与 RabbitMQ 版本不匹配**：服务能启动但日志报错，或插件无法启用。核对兼容矩阵后重装 Erlang。
- **端口被占用**：`5672` 或 `15672` 被其他程序占用。用 `netstat -ano | findstr 5672` 查占用进程。
- **路径含空格/中文**：尽量装在无空格、无中文的路径下，避免脚本与权限问题。
- **以服务方式运行时日志在哪**：默认日志在 `%APPDATA%\RabbitMQ\log\` 或安装目录的 `log` 子目录；建议在配置文件里显式设置 `log.dir`。

## 四、Linux 安装

### 4.1 方式一：发行版软件仓库（推荐生产使用）

RabbitMQ 官方维护了针对 Debian/Ubuntu、RHEL/Rocky/Alma 等的仓库（历史上用过 PackageCloud，现主要用 Cloudsmith）。**具体仓库地址、签名密钥与安装脚本以 rabbitmq.com 官方安装文档为准**，不要直接抄网上的旧教程（旧脚本里的密钥与仓库地址可能已失效）。

通用流程（以 Debian/Ubuntu 系为例，命令形态如下，实际仓库配置请照官方文档）：

```bash
# 1. 安装依赖
sudo apt-get update
sudo apt-get install -y curl gnupg apt-transport-https

# 2. 按官方文档配置签名密钥与软件源（密钥指纹与地址以官方为准）
# 3. 安装 Erlang 与 RabbitMQ
sudo apt-get update
sudo apt-get install -y erlang-base erlang-asn1 erlang-crypto erlang-eldap \
                        erlang-ftp erlang-inets erlang-mnesia erlang-os-mon \
                        erlang-parsetools erlang-public-key erlang-runtime-tools \
                        erlang-snmp erlang-ssl erlang-syntax-tools erlang-tftp \
                        erlang-tools erlang-xmerl
sudo apt-get install -y rabbitmq-server
```

RHEL/Rocky/Alma 系则用 `dnf`/`yum` 安装对应的 `erlang` 与 `rabbitmq-server` 包（包名与仓库以官方文档为准）。

安装完成后：

```bash
# 设置开机自启并立即启动（systemd 系统）
sudo systemctl enable --now rabbitmq-server

# 查看状态
sudo systemctl status rabbitmq-server

# 启停
sudo systemctl start rabbitmq-server
sudo systemctl stop rabbitmq-server
sudo systemctl restart rabbitmq-server

# 启用管理插件
sudo rabbitmq-plugins enable rabbitmq_management

# 确认服务就绪
sudo rabbitmqctl status
```

服务默认随系统启动后以 `rabbitmq` 用户运行，主配置文件为 `/etc/rabbitmq/rabbitmq.conf`。

### 4.2 方式二：Docker（最快，适合开发与容器化）

```bash
# 带管理控制台的镜像（tag: management 已启用 rabbitmq_management）
docker run -d --name rabbitmq \
  -p 5672:5672 -p 15672:15672 \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=your-strong-password \
  rabbitmq:management

# 查看日志，确认启动完成
docker logs -f rabbitmq

# 进入容器执行管理命令
docker exec -it rabbitmq rabbitmqctl status
docker exec -it rabbitmq rabbitmqctl list_queues
```

注意事项：

- `RABBITMQ_DEFAULT_USER` / `RABBITMQ_DEFAULT_PASS` **只在节点首次启动（数据目录为空）时生效**，已有数据目录时不会覆盖已有用户；
- 容器内数据在 `/var/lib/rabbitmq`，生产使用要挂载 volume（如 `-v rabbitmq_data:/var/lib/rabbitmq`），否则容器重建会丢数据；
- 不要用 `latest` 标签做生产部署，固定具体版本（**以官方镜像 tag 为准**）；
- 集群部署要用**同一镜像版本**，并同步 Erlang cookie。

### 4.3 方式三：通用二进制 tar 包（generic unix）

适合没有包管理器、或需要把 RabbitMQ 装到自定义目录（如 `/opt`）的系统：

```bash
# 前提：Erlang/OTP 已安装并可用（erl -version 可验证）
erl -version

# 下载官方 generic unix tar 包（具体文件名以官网为准），解压到 /opt
sudo tar -zxvf rabbitmq-server-generic-unix-<版本>.tar.xz -C /opt
cd /opt/rabbitmq_server-<版本>/sbin

# 前台启动（Ctrl+C 停止）
./rabbitmq-server

# 后台启动（detached）
./rabbitmq-server -detached

# 停止节点
./rabbitmqctl stop
```

要点：

- 必须用**普通用户**运行，不要用 `root`（Erlang 与 RabbitMQ 都不建议 root 运行）；
- 需要设置 `RABBITMQ_HOME`、`RABBITMQ_NODENAME`、`RABBITMQ_CONFIG_FILE`、`RABBITMQ_LOG_BASE`、`RABBITMQ_MNESIA_BASE` 等环境变量来固定路径，否则日志与数据会散落在启动目录；
- 没有 systemd 集成，需要自己写启动脚本或 supervisor。

## 五、配置

### 5.1 配置文件

新版本推荐使用 `rabbitmq.conf`（sysctl 风格，`key = value`），旧版使用 Erlang 风格的 `rabbitmq.config`（**新版本已不推荐**）。常用路径：

- Linux 包安装：`/etc/rabbitmq/rabbitmq.conf`
- Windows：`%APPDATA%\RabbitMQ\rabbitmq.conf` 或安装目录下
- 通用 tar：默认在 `$RABBITMQ_HOME/etc/rabbitmq/rabbitmq.conf`

示例配置：

```ini
# 监听地址与端口
listeners.tcp.default = 5672

# 管理控制台端口
management.tcp.port = 15672

# 日志目录
log.dir = /var/log/rabbitmq
log.file.level = info

# 磁盘与内存告警阈值（数值以官方文档为准）
disk_free_limit.absolute = 2GB
vm_memory_high_watermark.relative = 0.4

# 心跳（单位秒），避免长连接被中间设备静默断开
heartbeat = 60

# 单个 vhost 的最大连接数（示例）
# vhost_max_connections = 100
```

改完配置需重启节点（`systemctl restart rabbitmq-server`）或执行 `rabbitmqctl reload_config`（注意：并非所有配置项都支持热重载）。

### 5.2 环境变量

| 变量 | 作用 |
| --- | --- |
| `RABBITMQ_NODENAME` | 节点名，默认 `rabbit@主机名` |
| `RABBITMQ_NODE_PORT` | AMQP 监听端口，默认 5672 |
| `RABBITMQ_CONFIG_FILE` | 配置文件路径（不含扩展名） |
| `RABBITMQ_LOG_BASE` | 日志目录 |
| `RABBITMQ_MNESIA_BASE` | 数据（mnesia）目录 |
| `RABBITMQ_DEFAULT_USER` / `RABBITMQ_DEFAULT_PASS` | 首次启动时创建的初始用户/密码 |
| `RABBITMQ_ENABLED_PLUGINS_FILE` | 记录已启用插件的文件 |
| `RABBITMQ_SERVER_ADDITIONAL_ERL_ARGS` | 追加给 Erlang VM 的参数（如 `+P` 进程数上限） |

### 5.3 目录结构（Linux 包安装）

```text
/etc/rabbitmq/                配置文件 rabbitmq.conf、enabled_plugins
/var/lib/rabbitmq/            数据目录（mnesia 数据库、消息持久化）
/var/log/rabbitmq/            日志
/usr/sbin/rabbitmq-server     启动脚本
/usr/sbin/rabbitmqctl         管理命令行
/usr/lib/rabbitmq/            插件目录
```

备份时最关键的是 `/var/lib/rabbitmq`（含元数据与持久化消息）以及 `/etc/rabbitmq`（配置）。

## 六、启动后必做的安全与运维设置

### 6.1 用户与权限

```bash
# 列出用户
rabbitmqctl list_users

# 新建用户
rabbitmqctl add_user app_user 'your-strong-password'

# 给用户打标签：administrator 可登录管理台；management 只能看不能改
rabbitmqctl set_user_tags app_user management

# 设置 vhost 权限：configure / write / read 三个正则
rabbitmqctl set_permissions -p / app_user ".*" ".*" ".*"

# 查看权限
rabbitmqctl list_permissions -p /

# 修改密码
rabbitmqctl change_password app_user 'new-password'

# 删除默认 guest 用户（生产环境务必执行）
rabbitmqctl delete_user guest
```

说明：

- 三个权限正则依次对应 **configure**（创建/删除队列与交换器）、**write**（发布消息）、**read**（消费消息）；
- 生产环境应遵循**最小权限**：业务用户只给需要的 vhost 与正则，不要全给 `".*"`；
- `guest` 只能本机登录，远程访问必须新建用户。

### 6.2 开启管理插件并校验

```bash
# 查看已启用插件
rabbitmq-plugins list

# 启用管理插件
rabbitmq-plugins enable rabbitmq_management

# 探活（返回 pid 表示节点正常）
rabbitmq-diagnostics ping

# 查看节点状态
rabbitmqctl status
```

## 七、典型示例：验证安装是否可用

### 7.1 命令行验证

```bash
# 1. 节点状态
rabbitmqctl status

# 2. 列出 vhost
rabbitmqctl list_vhosts

# 3. 列出队列（此时可能为空）
rabbitmqctl list_queues name messages consumers

# 4. 列出交换器
rabbitmqctl list_exchanges name type

# 5. 查看绑定关系
rabbitmqctl list_bindings

# 6. 查看连接与信道
rabbitmqctl list_connections
rabbitmqctl list_channels
```

### 7.2 用 Python 客户端收发一条消息

安装客户端：

```bash
pip install pika
```

生产者 `send.py`：

```python
import pika

# 建立连接（默认本机 5672，用户 guest/guest，仅本机可用）
connection = pika.BlockingConnection(
    pika.ConnectionParameters(host='localhost', port=5672,
                              credentials=pika.PlainCredentials('guest', 'guest')))
channel = connection.channel()

# 声明队列（幂等：已存在则不重复创建）
channel.queue_declare(queue='hello')

# 发布消息：exchange='' 表示使用默认交换器，routing_key 即队列名
channel.basic_publish(exchange='', routing_key='hello', body='Hello World!')
print(" [x] Sent 'Hello World!'")

connection.close()
```

消费者 `recv.py`：

```python
import pika

connection = pika.BlockingConnection(
    pika.ConnectionParameters(host='localhost', port=5672,
                              credentials=pika.PlainCredentials('guest', 'guest')))
channel = connection.channel()

channel.queue_declare(queue='hello')   # 消费者也声明一次，保证队列存在


def callback(ch, method, properties, body):
    print(" [x] Received %r" % body)
    # auto_ack=True 时由客户端自动确认；生产环境建议手动 ack（ch.basic_ack）


channel.basic_consume(queue='hello', on_message_callback=callback, auto_ack=True)
print(' [*] Waiting for messages. To exit press CTRL+C')
channel.start_consuming()
```

运行（两个终端）：

```bash
python send.py
# 输出： [x] Sent 'Hello World!'

python recv.py
# 输出： [*] Waiting for messages. To exit press CTRL+C
#       [x] Received b'Hello World!'
```

在管理控制台（`http://localhost:15672`）的 Queues 页面可以看到 `hello` 队列与消息堆积情况；`rabbitmqctl list_queues name messages` 也会显示未消费消息数。

说明：`pika` 的 API 在 1.x 版本中用 `on_message_callback` 参数（旧版是 `channel.basic_consume(callback, queue=...)`），**以你安装的 pika 版本为准**。

## 八、常见问题与注意事项

1. **Erlang 版本不匹配**：最常见。表现为服务启动即退出、日志里有 `badmatch`/`function_clause`、或插件启用失败。务必按官方兼容矩阵安装。
2. **节点名冲突**：`Node with name "rabbit" already running at ...`。说明已有实例在跑，或上次异常退出留下了残留。先 `rabbitmqctl stop` 或结束残留进程，并检查是否同时有 systemd 服务与手动进程。
3. **主机名变更导致节点"失联"**：节点名含主机名，改主机名后旧数据目录认不出来。要么恢复主机名，要么改 `RABBITMQ_NODENAME` 并清理数据目录。
4. **远程访问 `guest` 被拒**：这是设计行为（`loopback_users` 默认限制），生产必须新建用户，或在配置里修改 `loopback_users`（不建议）。
5. **管理台打不开**：多半是没启用 `rabbitmq_management`，或 `15672` 被防火墙拦截。`rabbitmq-plugins list` 确认插件状态，`ss -lntp | grep 15672` 确认监听。
6. **磁盘/内存告警阻塞生产者**：日志中出现 `disk resource limit alarm set` 或 `memory resource limit alarm set`，RabbitMQ 会拒绝新消息发布。排查磁盘占用与内存水位，必要时调整 `disk_free_limit`、`vm_memory_high_watermark`。
7. **连接数上不去 / 报 "too many open files"**：fd 上限过低，调大 `ulimit -n` 并检查 systemd 的 `LimitNOFILE`。
8. **升级与迁移**：先在测试环境验证；升级前备份 `/var/lib/rabbitmq` 与 `/etc/rabbitmq`；跨大版本升级注意 Erlang 版本与数据目录格式（**以官方升级文档为准**）。
9. **Docker 里数据丢失**：没挂 volume。生产必须持久化 `/var/lib/rabbitmq`，并固定镜像版本。
10. **安全**：不要对外暴露 `5672`/`25672`/`4369`；管理台走内网或加反向代理鉴权；`guest` 删除或改密；开启 TLS（`listeners.ssl.default`）后再考虑公网暴露。
11. **单节点不是高可用**：单节点宕机即不可用。生产需要集群 + 镜像队列/仲裁队列（Quorum Queue）+ 负载均衡，具体配置以官方集群文档为准。

## 九、小结

- RabbitMQ 依赖 **Erlang/OTP**，安装前必须核对版本兼容矩阵；**以具体版本与官方文档为准**。
- Windows：装 Erlang → 配 `ERLANG_HOME` → 装 RabbitMQ → `rabbitmq-service install/start` → `rabbitmq-plugins enable rabbitmq_management` → 访问 `http://localhost:15672`（`guest`/`guest`，仅本机）。
- Linux 三条路：**发行版仓库包**（推荐生产）、**Docker**（`rabbitmq:management`，记得挂 volume 与固定 tag）、**通用 tar 包**（需自备 Erlang 与启动脚本）。
- 核心端口：`5672`（AMQP）、`15672`（管理台）、`25672`（集群）；`4369` 是 EPMD。
- 配置文件用 `/etc/rabbitmq/rabbitmq.conf`（新式），环境变量控制节点名、端口、目录与初始用户。
- 启动后必做：`rabbitmqctl status` 确认就绪 → 新建业务用户并设最小权限 → 删除 `guest` → 调大 fd 上限 → 确认磁盘/内存告警阈值。
- 验证链路：`rabbitmq-diagnostics ping` → `rabbitmqctl list_queues` → 用 pika 客户端实际收发一条消息 → 在管理台观察队列与消息数。

## 相关笔记

- [elasticsearch-介绍-2](elasticsearch-%E4%BB%8B%E7%BB%8D-2.md)
- [elasticsearch-介绍](elasticsearch-%E4%BB%8B%E7%BB%8D.md)
- [elasticsearch-安装](elasticsearch-%E5%AE%89%E8%A3%85.md)
- [mongodb-介绍](mongodb-%E4%BB%8B%E7%BB%8D.md)
- [mongodb-安装](mongodb-%E5%AE%89%E8%A3%85.md)
