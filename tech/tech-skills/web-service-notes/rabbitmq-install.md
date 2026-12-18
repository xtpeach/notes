---
title: RabbitMQ<安装>
notebook: 专业技能
section: Web_Service(MQ、ES)
source: OneNote 本地全文索引导出
---

# RabbitMQ<安装>

> **一句话**：RabbitMQ 安装的成败取决于两件事——**Erlang 版本与 RabbitMQ 匹配**、**装完后做完安全与资源设置**，其余问题基本都能从日志里定位。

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

四种部署方式怎么选：

```mermaid
flowchart TD
    A["要部署 RabbitMQ"] --> B{"跑在哪里?"}
    B -->|Windows 本机| C["官方 exe 安装包<br/>注册成 Windows 服务"]
    B -->|Linux 生产| D{"有包管理器吗?"}
    B -->|容器 / CI| E["Docker 镜像<br/>rabbitmq:management"]
    D -->|有，Debian/Ubuntu/RHEL| F["发行版仓库包<br/>升级最省心"]
    D -->|没有 / 需自定义路径| G["通用二进制 tar 包<br/>自备 Erlang 与启动脚本"]
    C --> C1["注意 ERLANG_HOME<br/>与路径空格"]
    F --> F1["systemd 托管<br/>配置在 /etc/rabbitmq"]
    E --> E1["必须挂 volume<br/>并固定镜像 tag"]
    G --> G1["必须普通用户运行<br/>自己写启动脚本"]
```

图解说明：

- 四条路的**共同前提是 Erlang**，区别只在于「Erlang 与 RabbitMQ 谁来装、谁来管」——仓库包会一起装，tar 包要自备，Docker 镜像里已经打包好。
- 生产环境优先选**发行版仓库包**：升级、依赖、服务托管都由系统包管理器负责，运维成本最低。
- Docker 最快，但两个坑必须提前处理：**数据目录 `/var/lib/rabbitmq` 要挂 volume**（否则容器重建丢数据），**镜像 tag 要固定**（不要用 `latest`）。
- 通用 tar 包自由度最高也最麻烦：没有 systemd 集成，需要自己设 `RABBITMQ_HOME`/`RABBITMQ_LOG_BASE`/`RABBITMQ_MNESIA_BASE` 并写启动脚本。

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

端口与「谁该连谁」的关系：

```text
                ┌──────────────────────── 业务程序 / 客户端 ────────────────────────┐
                │                                                                  │
   5672  AMQP ──┼──> 业务程序（生产/消费消息）                                     │
   15672 HTTP ──┼──> 浏览器（管理控制台）与 HTTP API                              │
                │                                                                  │
                └──────────────────────────────────────────────────────────────────┘
                          │                                      │
                   ┌──────┴───────┐                        ┌─────┴──────┐
                   │  rabbitmq 节点│<── 25672 集群内部 ──>│  rabbitmq 节点│
                   └──────┬───────┘                        └─────┬──────┘
                          │                                      │
                   4369  EPMD（节点发现，Erlang 层面）◄───────────┘

   可选插件端口：61613 STOMP / 15674 Web-STOMP / 1883 MQTT（需启用对应插件）
```

图解说明：

- **5672 是业务流量入口，15672 是运维入口**，这两个通常要放行；25672 与 4369 属于集群内部通信，**不应暴露到公网**。
- 4369 是 Erlang 层的节点发现（EPMD），集群中各节点靠它互相找到对方；它不是 RabbitMQ 自己的协议，但集群必备。
- STOMP / MQTT / Web-STOMP 端口只有在启用对应插件后才监听，没启用时连不上是正常现象。
- 防火墙/安全组规划时最容易漏的是 25672 与 4369：单机跑没问题，一做集群就出现「节点互相发现不了」。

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

Windows 安装的步骤链与每一步的「卡点」：

```mermaid
flowchart TD
    A["下载 Erlang/OTP 安装包<br/>版本需与 RabbitMQ 匹配"] --> B["安装 Erlang<br/>默认 C:\Program Files\Erlang OTP"]
    B --> C["配置 ERLANG_HOME<br/>并把 %ERLANG_HOME%\bin 加入 Path"]
    C --> D["重新打开 cmd<br/>（旧窗口不刷新环境变量）"]
    D --> E["安装 rabbitmq-server exe<br/>不要用 zip 便携版做服务"]
    E --> F["管理员 cmd 进入 sbin 目录"]
    F --> G["rabbitmq-service install"]
    G --> H["rabbitmq-service start"]
    H --> I["rabbitmq-plugins enable rabbitmq_management"]
    I --> J["浏览器 http://localhost:15672<br/>guest/guest（仅本机）"]
    C -.->|"ERLANG_HOME not set<br/>或找不到 erl.exe"| C1["改完必须重开 cmd 再 install"]
    H -.->|"端口被占用"| H1["netstat -ano | findstr 5672"]
```

图解说明：

- 这是一条**严格串行**的链：Erlang 是运行前提，服务注册依赖 `ERLANG_HOME`，管理插件依赖服务已启动。
- 最容易翻车的是**环境变量不刷新**：改完 `ERLANG_HOME` 后旧 cmd 窗口里的变量仍是旧值，必须重开窗口再执行 `rabbitmq-service install`。
- `rabbitmq-service install` 需要**管理员权限**，普通 cmd 会直接失败；也可以在 `services.msc` 面板里手动启动。
- 管理插件启用后通常要重启服务（或 `rabbitmqctl stop_app && rabbitmqctl start_app`）才生效；`guest` 只能本机登录，远程访问必须新建用户。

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

图解说明：

- `/etc/rabbitmq` 是**配置与插件清单**（`rabbitmq.conf`、`enabled_plugins`），改完通常需要重启或 `reload_config`。
- `/var/lib/rabbitmq` 是**唯一必须备份的数据目录**：mnesia 里存着队列、交换机、绑定、用户、vhost 等元数据，持久化消息也落在这里。
- `/var/log/rabbitmq` 是排查一切问题的入口，节点启动失败、插件加载失败、资源告警都会在这里留下明确日志。
- `/usr/sbin` 下的三个命令分工明确：`rabbitmq-server` 启停节点、`rabbitmqctl` 管运行时对象、`rabbitmq-plugins` 管插件；日常运维主要用后两个。

备份时最关键的是 `/var/lib/rabbitmq`（含元数据与持久化消息）以及 `/etc/rabbitmq`（配置）。

## 六、启动后必做的安全与运维设置

装完不做这几件事，等于把一个默认口令的服务直接暴露出去：

```mermaid
flowchart LR
    A["节点已启动"] --> B["新建业务用户<br/>add_user + set_permissions"]
    B --> C["删除或禁用 guest<br/>delete_user guest"]
    C --> D["启用管理插件<br/>rabbitmq-plugins enable"]
    D --> E["确认端口监听<br/>ss -lntp | grep 5672"]
    E --> F["检查资源水位<br/>ulimit -n / 磁盘 / 内存告警"]
    F --> G["按需开 TLS<br/>listeners.ssl.default"]
    G --> H["节点可交付"]
    C -.->|"不做这一步"| C1["guest 仅本机可登录<br/>但仍是默认口令高危项"]
    F -.->|"不做这一步"| F1["连接数上不去<br/>或磁盘/内存告警阻塞生产者"]
```

图解说明：

- 顺序上「先建用户再删 guest」是有意为之：避免删掉唯一可用账号后自己进不去。
- `set_permissions` 的三个正则依次对应 configure/write/read，生产应按业务实际需要的资源给最小权限，而不是全给 `".*"`.
- 资源检查最容易被跳过：`ulimit -n` 过低表现为「连接数莫名上不去」，磁盘/内存告警则会让 RabbitMQ **主动阻塞生产者**，看起来像服务挂了。
- 对外暴露前务必开 TLS，并保证 5672/25672/4369 不直接暴露到公网。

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

```mermaid
flowchart TD
    A["安装完成"] --> B["rabbitmq-diagnostics ping<br/>返回 pid 说明节点活着"]
    B --> C["rabbitmqctl status"]
    C --> D{"有 Erlang 与节点信息吗?"}
    D -->|否| D1["看 /var/log/rabbitmq 日志<br/>重点查 Erlang 版本与节点名冲突"]
    D -->|是| E["rabbitmqctl list_vhosts / list_queues / list_exchanges"]
    E --> F["用 pika 发一条消息（send.py）"]
    F --> G["用 pika 收一条消息（recv.py）"]
    G --> H{"收到消息了吗?"}
    H -->|否| H1["检查 5672 端口、账号权限、vhost 权限"]
    H -->|是| I["打开 http://localhost:15672<br/>看 hello 队列与消息数"]
```

图解说明：

- 验证同样是由内向外：**进程存活 → 运行时状态 → 元数据可见 → 实际收发 → 界面可观测**，任何一环断了都能立刻缩小范围。
- `rabbitmq-diagnostics ping` 是最轻量的探活手段，返回 pid 即说明 Erlang 节点与 RabbitMQ 应用都在跑。
- 「能 `list_queues` 但客户端连不上」通常不是服务问题，而是**账号/权限/端口**问题：新建用户是否授权了对应 vhost、5672 是否被拦截。
- 最后一步在管理台看队列与消息数，是把「命令行的结论」和「界面的结论」互相印证，顺便确认监控链路可用。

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

- [elasticsearch-介绍-2](elasticsearch-introduction-2.md)
- [elasticsearch-介绍](elasticsearch-introduction.md)
- [elasticsearch-安装](elasticsearch-install.md)
- [mongodb-介绍](mongodb-introduction.md)
- [mongodb-安装](mongodb-install.md)
