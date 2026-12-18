---
title: Linux下RabbitMQ安装部署
notebook: 专业技能
section: RabbitMq
source: OneNote 本地全文索引导出
---

# Linux下RabbitMQ安装部署

> **一句话**：RabbitMQ 跑在 Erlang 虚拟机上，所以安装顺序永远是**先 Erlang 后 RabbitMQ**，再开插件、建用户、放行端口——四步做完就能用。

## 一、背景与概述

RabbitMQ 是一个基于 AMQP（Advanced Message Queuing Protocol，高级消息队列协议）0-9-1 标准实现的开源消息中间件，由 Erlang 语言编写，社区活跃，是 Java 后端最常见的消息队列之一。典型应用场景包括：系统解耦（订单系统发消息、库存系统消费）、异步处理（注册后异步发短信、发邮件）、流量削峰（秒杀请求先进队列再匀速消费）、延迟消息（通过死信队列或插件实现）。

正因为 RabbitMQ 用 Erlang 开发，**安装 RabbitMQ 之前必须先安装 Erlang/OTP 运行时**，并且两者的版本要匹配——每个 RabbitMQ 版本都有其支持的 Erlang 版本范围（官方维护着 Erlang 兼容性矩阵，例如 RabbitMQ 3.7.x 支持 OTP 19.3~22.x 左右，3.9+/3.12+ 逐步要求 OTP 24/25/26 及以上，**具体对应关系以官方发布说明为准**）。这篇笔记记录的是较早期（RabbitMQ 3.7.15 + Erlang OTP 22.0）在 Linux 上的源码/发行包手动安装过程，适合在离线或无法用包管理器的环境下参考；现代环境（CentOS/RHEL、Debian/Ubuntu）更推荐用官方仓库或包管理器直接安装，步骤见文末"现代化替代方案"。

从零手动装一遍的价值在于：搞清楚 Erlang 与 RabbitMQ 的版本耦合关系、generic-unix 包的目录结构与配置文件位置、插件与用户体系怎么初始化——这些知识在排查"用包管理器装好但跑不起来"的问题时同样用得上。

## 二、核心概念与原理

### 2.1 AMQP 消息模型

RabbitMQ 的消息流转核心组件：

| 组件 | 说明 |
| --- | --- |
| Producer | 生产者，发送消息的客户端 |
| Exchange | 交换机，接收生产者消息并按规则路由到队列；不直接存储消息 |
| Queue | 队列，存储消息，FIFO，等待消费者取走 |
| Binding | 绑定关系，把 Exchange 与 Queue 以 routing key 规则关联 |
| Consumer | 消费者，从队列取出并处理消息 |
| Virtual Host（vhost） | 虚拟主机，逻辑隔离单元，每个 vhost 有独立的交换机、队列、权限体系；默认 `/` |
| Connection / Channel | TCP 连接 / 连接内的多路复用通道，Channel 是轻量级的操作单位，应用中应复用连接、按线程使用 Channel |

四种常用交换机类型：

1. **direct**：routing key 精确匹配才投递；
2. **fanout**：广播，投递给所有绑定的队列，忽略 routing key；
3. **topic**：按通配符匹配，`*` 匹配一个单词、`#` 匹配零或多个单词（如 `order.*.created`）；
4. **headers**：按消息头属性匹配，较少使用。

消息流转示意：生产者把消息发到 Exchange 并携带 routing key；Exchange 根据自身类型与 Binding 规则把消息投递到一个或多个 Queue；Consumer 订阅 Queue 拿到消息并回执 ack。消息没有匹配到任何队列时默认丢弃（或按 `mandatory` 标志退回生产者），这是初学者"消息发了但队列里没有"的常见原因。

```mermaid
flowchart LR
    P[Producer<br/>生产者] -->|routing key| E{Exchange<br/>交换机}
    E -->|direct 精确匹配| Q1[Queue 订单]
    E -->|topic 通配符| Q2[Queue 邮件]
    E -->|fanout 广播| Q3[Queue 短信]
    E -.无匹配.-> X[丢弃 / mandatory 退回]
    Q1 --> C1[Consumer]
    Q2 --> C2[Consumer]
    Q3 --> C3[Consumer]
    C1 -->|basicAck| Q1
```

图解说明：

- 生产者**从不直接往队列发消息**，只能发到 Exchange，路由由 Exchange 类型 + Binding 决定，这是 AMQP 最容易误解的一点。
- 一条消息可以被投递到多个队列（fanout/topic 场景），实现"一次发布、多方消费"。
- 消费者处理完必须回执 ack；不 ack 的消息会一直停在 Unacked 状态，连接断开才重新入队。

```mermaid
sequenceDiagram
    participant P as 生产者
    participant E as Exchange
    participant Q as Queue
    participant C as 消费者
    P->>E: basic.publish(routingKey)
    E->>E: 按类型 + Binding 匹配
    E->>Q: 投递到匹配的队列
    Q-->>P: (可选) publisher confirm
    C->>Q: basic.consume 拉取消息
    Q-->>C: 推送消息 deliveryTag
    C->>C: 执行业务逻辑
    C->>Q: basicAck(deliveryTag)
    Note over Q: 消息出队删除
    C--xQ: 处理失败 → basicNack
    Note over Q: 重新入队 或 转死信 DLX
```

图解说明：

- 消息的「落地」和「确认」是两个独立环节：`confirm` 保证 Broker 收到并落盘，`ack` 保证消费者处理完了。
- 可靠性四件套各管一段：持久化管重启、confirm 管生产端、ack 管消费端、DLX 管异常兜底，缺一段就有一段会丢。
- 排查"消息不见了"，按这条时序从前往后看：没进队列看路由，进队列没消费看消费者，没 ack 看业务异常。

### 2.2 可靠性机制速览

生产环境的消息可靠性由四个机制共同保证（安装篇只需知道有这回事，使用篇再展开）：

- **持久化**：交换机（durable）、队列（durable）、消息（delivery_mode=2）三者都持久化，RabbitMQ 重启后消息才不丢；
- **发布确认**：生产者开启 publisher confirm，Broker 落盘后回执确认，弥补"发出去不等于存下来了"的空窗；
- **手动 ack**：消费者处理完成再 basicAck，处理失败可 nack 重回队列或进入死信；
- **死信队列（DLX）**：被拒绝、过期、超长的消息转入死信交换机，便于补偿与排查。

### 2.3 端口与协议

RabbitMQ 默认监听：

| 端口 | 用途 |
| --- | --- |
| 5672 | AMQP 客户端连接端口（生产/消费消息） |
| 15672 | Web 管理界面（需启用 rabbitmq_management 插件） |
| 25672 | 节点间集群通信（Erlang 分发端口；老版本集群还依赖 4369 epmd） |

原文提到"防火墙请自行处理（5672 和 15672 端口）"——生产环境建议开启防火墙但精确放行这几个端口，而不是裸奔。CentOS 7 示例：

```bash
firewall-cmd --permanent --add-port=5672/tcp   # AMQP，给应用连
firewall-cmd --permanent --add-port=15672/tcp  # 管理界面，给运维连
firewall-cmd --reload
```

### 2.4 Web 管理与用户体系

`rabbitmq_management` 插件提供基于 HTTP 的管理控制台，同时开放 HTTP API（`/api/...`，可用于自动化运维）。用户由两部分属性构成：

- **tags（角色标签）**：决定能访问哪些管理功能，如 `administrator`（超级管理员）、`monitoring`（可查看）、`management`（可登录控制台操作自己有权限的资源）、`policymaker`（可管理策略）；
- **permissions（权限）**：按 vhost 粒度配置 configure / write / read 三类正则表达式权限。

默认账号 `guest/guest` 出于安全考虑**只允许本机（localhost）访问**管理界面与 AMQP，远程使用必须新建用户并授权，这也是原文"配置好用户之后重启"流程的由来。远程限制由 `loopback_users` 配置控制，默认只含 guest。

## 三、安装步骤详解

```mermaid
flowchart TD
    A[开始] --> B[yum 安装编译依赖<br/>gcc make ncurses-devel openssl-devel]
    B --> C[wget otp_src 源码包]
    C --> D[解压并 mv 到 /usr/local]
    D --> E[mkdir ../erlang<br/>./configure --prefix=/usr/local/erlang]
    E --> F{openssl 提示?}
    F -->|缺失| G[补装 openssl-devel<br/>否则 TLS 不可用]
    F -->|正常| H[make install]
    G --> H
    H --> I[写 PATH 到 /etc/profile<br/>source 生效]
    I --> J[erl 验证<br/>halt. 退出]
    J --> K[wget rabbitmq generic-unix tar.xz]
    K --> L[xz -d 再 tar -xvf 两级解压]
    L --> M[mv 到 /usr/local/rabbitmq]
    M --> N[写 PATH + mkdir /etc/rabbitmq]
    N --> O[rabbitmq-server -detached 启动]
    O --> P[rabbitmq-plugins enable rabbitmq_management]
    P --> Q[add_user + set_permissions + set_user_tags]
    Q --> R[访问 15672 远程登录成功]
```

图解说明：

- 两条链是**串行**的：Erlang 那条链的终点（`erl` 能进 Eshell）就是 RabbitMQ 那条链的起点，先跑通 Erlang 再动 RabbitMQ。
- RabbitMQ 走的是免安装的 generic-unix 包，不需要编译，只需解压 + 配 PATH + 建配置目录。
- `configure` 阶段的告警要区别对待：wxWidgets/ODBC 缺失可以忽略，**openssl 缺失必须补**，否则以后配 TLS 时会踩坑。



### 3.1 安装 Erlang

由于 RabbitMQ 基于 Erlang 开发，必须先安装 Erlang 运行时。

**第一步：安装编译依赖**

从源码编译 Erlang 需要一组工具链与开发库：

```bash
yum -y install gcc glibc-devel make ncurses-devel openssl-devel xmlto perl wget gtk2-devel binutils-devel
```

其中 `gcc/glibc-devel/make` 是编译工具链；`ncurses-devel` 是终端界面库（erl 交互环境依赖）；`openssl-devel` 让 Erlang 支持 TLS；`xmlto/perl` 是文档与构建辅助；其余为图形/工具依赖。

**第二步：下载源码**

Erlang 官网下载页：https://www.erlang.org/downloads

```bash
wget http://erlang.org/download/otp_src_22.0.tar.gz
```

（下载会比较慢，请耐心等待。如今官网结构已调整，这个历史直链可能失效，建议去官网下载页取当前版本的 `otp_src_x.y.tar.gz`。）

**第三步：解压并移动**

```bash
tar -zxvf otp_src_22.0.tar.gz
mv otp_src_22.0 /usr/local/
cd /usr/local/otp_src_22.0/
```

**第四步：configure 配置安装路径**

先创建即将安装的目标目录，再指定 prefix：

```bash
mkdir ../erlang
./configure --prefix=/usr/local/erlang
```

configure 过程末尾可能提示缺少 wxWidgets、ODBC 之类的可选组件，原文的处理态度是"如果遇到这个错你就假装没看到"——这是可行的：这些可选组件缺失只会导致对应功能（GUI 工具等）不可用，不影响 Erlang 核心；但 **openssl 相关的提示要认真看**，它决定了 RabbitMQ 后续能否配置 TLS。

**第五步：编译安装并验证**

```bash
make install          # 编译并安装到 /usr/local/erlang
ll /usr/local/erlang/bin   # 查看一下是否安装成功
```

`bin` 目录下能看到 `erl`、`erlc`、`escript` 等可执行文件即安装成功。

**第六步：配置环境变量**

```bash
echo 'export PATH=$PATH:/usr/local/erlang/bin' >> /etc/profile
source /etc/profile    # 刷新环境变量
```

**第七步：验证**

```bash
erl
```

"甩一条命令，瞬间进入了一个未知的世界"——会看到 Erlang/OTP 22 的 Eshell 提示符：

```text
Erlang/OTP 22 [erts-10.4] [...] [64-bit] [smp:2:2] [...]

Eshell V10.4  (abort with ^G)
1>
```

在里面输入 `halt().` 退出来（**那个点号别忘记**，Erlang 语句以句号结尾），退出 Eshell。

```text
安装完成后的目录结构（两套独立安装树）

/usr/local/
├── erlang/                      ← Erlang 安装前缀（--prefix 指定）
│   ├── bin/   erl  erlc  escript  ← PATH 里加的就是这一层
│   ├── lib/   erlang/  (OTP 库)
│   └── releases/
└── rabbitmq/                    ← 由 rabbitmq_server-3.7.15 改名而来
    ├── sbin/  rabbitmq-server  rabbitmqctl  rabbitmq-plugins
    ├── plugins/   官方插件目录（management 等）
    ├── etc/      包内自带的配置样例
    └── escript/

/etc/rabbitmq/                  ← 需要手动 mkdir，RabbitMQ 只认这里
├── rabbitmq.conf                主配置，key = value 语法
└── enabled_plugins              插件清单，由 rabbitmq-plugins 维护

启动用户主目录（默认，generic-unix 包）
└── rabbitmq/
    ├── mnesia/                  消息与元数据实际存储
    └── log/                     日志，排障第一站
```

图解说明：

- Erlang 与 RabbitMQ 是**两棵完全独立的安装树**，RabbitMQ 启动时靠 PATH 里的 `erl` 找到 Erlang，找不到就起不来。
- `/etc/rabbitmq` 是 generic-unix 包**不会自动创建**的目录，忘记 `mkdir` 时配置无处可放（会走内置默认值）。
- 数据与日志默认落在启动用户的家目录下（如 `/root/rabbitmq/`），用 root 装、用别的用户启动就会找不到——这也是"rabbitmqctl 连不上节点"的常见诱因。

### 3.2 安装 RabbitMQ

**下载地址**（历史版本）：

https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.7.15

RabbitMQ 官方为 Linux 提供免安装的 generic-unix 二进制包（不含 Erlang，仍需自备），下载：

```bash
wget https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.7.15/rabbitmq-server-generic-unix-3.7.15.tar.xz
```

由于是 `tar.xz` 格式的所以需要用到 xz，没有的话就先安装：

```bash
yum install -y xz
```

**两次解压**（xz 先解成 tar，再解 tar）：

```bash
/bin/xz -d rabbitmq-server-generic-unix-3.7.15.tar.xz   # 第一次解压，得到 .tar 文件
tar -xvf rabbitmq-server-generic-unix-3.7.15.tar        # 第二次解压，得到目录
```

也可以一步完成：`tar -xJvf rabbitmq-server-generic-unix-3.7.15.tar.xz`（大写 J 表示 xz 格式）。

**移动并改名**（解压出来的目录名带版本号，改个短名方便日后升级替换，升级时只需把新版本目录改名覆盖或改软链）：

```bash
mv rabbitmq_server-3.7.15/ /usr/local/
mv /usr/local/rabbitmq_server-3.7.15 rabbitmq
```

**配置环境变量：**

```bash
echo 'export PATH=$PATH:/usr/local/rabbitmq/sbin' >> /etc/profile
source /etc/profile
```

**创建配置目录**（RabbitMQ 读取 `/etc/rabbitmq` 下的配置文件，generic-unix 包不会自动创建）：

```bash
mkdir /etc/rabbitmq
```

常用配置文件有两个（语法格式不同，注意区分）：

- `/etc/rabbitmq/rabbitmq.conf`：主配置，`key = value` 语法，如监听地址、内存水位、默认 vhost 等；
- `/etc/rabbitmq/enabled_plugins`：已启用插件清单，一般由 `rabbitmq-plugins` 命令维护。

### 3.3 启动与管理

```bash
# 启动（-detached 后台守护进程方式运行）
rabbitmq-server -detached

# 停止
rabbitmqctl stop

# 查看状态（应用状态、节点、监听端口、内存/磁盘水位等）
rabbitmqctl status
```

其他常用命令：

```bash
rabbitmq-server                       # 前台启动（观察日志排障用，Ctrl+C 退出）
rabbitmqctl list_queues               # 查看队列（可加 name messages_consumers 等列名）
rabbitmqctl list_exchanges            # 查看交换机
rabbitmqctl list_connections          # 查看连接
rabbitmqctl cluster_status            # 查看集群状态
rabbitmqctl reset                     # 清空节点数据（还原为空节点，慎用）
```

`rabbitmqctl status` 正常输出会包含节点名（如 `rabbit@主机名`）、Erlang/OTP 版本、监听器列表（5672、15672 等）。**注意**：`rabbitmqctl` 必须以运行 RabbitMQ 的同一用户执行（直接用 root 安装运行时无此问题），否则会报 "unable to connect to node" 的 cookie 校验错误——Erlang 节点间靠 `~/.erlang.cookie` 文件认证，cookie 不一致就无法管理。

日志位置：generic-unix 包默认在启动用户主目录下（如 `/root/rabbitmq/log/` 或 `$RABBITMQ_BASE/log`），`status` 输出里会打印具体路径，排障先看日志再猜。

### 3.4 开启 Web 管理插件

```bash
rabbitmq-plugins enable rabbitmq_management
```

然后访问：http://127.0.0.1:15672/

默认账号密码：`guest / guest`（**这个账号只允许本机访问**，远程打开会提示 "User can only log in via localhost"）。

管理界面主要页面：

- **Overview**：节点概况、消息吞吐图表、端口与上下文列表；
- **Connections / Channels**：当前 TCP 连接与通道，可看到客户端地址与心跳；
- **Queues**：队列列表与消息堆积数，点击队列可查看消费者、绑定、消息速率，也是手动发测试消息（Publish message）与取消息（Get Message）的地方；
- **Exchanges**：交换机列表与类型；
- **Admin**：用户、vhost、权限、策略管理。

## 四、用户管理

```mermaid
flowchart LR
    U[远程浏览器<br/>登录 15672] --> A{账号是否 guest?}
    A -->|是| B[拒绝<br/>User can only log in via localhost]
    A -->|否| C{tags 含 administrator?}
    C -->|否| D[能登录但看不到<br/>大部分管理功能]
    C -->|是| E{permissions 覆盖<br/>该 vhost?}
    E -->|否| F[操作被拒<br/>无 configure/write/read]
    E -->|是| G[管理界面完整可用]
```

图解说明：

- **tags 与 permissions 是两道独立的门**：tags 决定"能看到哪些功能"，permissions 决定"能操作哪些资源"，两样都要给。
- guest 被拒是设计行为不是故障——`loopback_users` 默认只放行本机，远程必须自建账号。
- 生产环境建议：应用账号只给 `management` tag + 限定 vhost 的窄正则，运维账号才给 `administrator`。



guest 只能本机登录，远程管理必须新建账号。完整流程：

```bash
# 查看所有用户
rabbitmqctl list_users

# 添加一个用户（用户名 admin 密码 123456，生产请用强密码）
rabbitmqctl add_user admin 123456

# 配置权限：-p "/" 指定 vhost，
# 后三个参数分别是 configure / write / read 的正则（".*" 表示全部资源）
rabbitmqctl set_permissions -p "/" admin ".*" ".*" ".*"

# 查看用户权限
rabbitmqctl list_user_permissions admin

# 设置 tag：授予 administrator 角色，才能在 Web 控制台完整管理
rabbitmqctl set_user_tags admin administrator

# 删除用户（安全起见，删除默认用户）
rabbitmqctl delete_user guest
```

要点说明：

- **权限三正则**的含义：`configure` 决定能否创建/删除交换机队列，`write` 决定能否发布消息，`read` 决定能否消费与查询；`".*"` 即不限制，生产上可以按应用隔离成更细的正则；
- **tags 与 permissions 是两回事**：不给 `administrator` tag 时，即使有权限也无法完整使用管理界面；给应用专用账号只给 `management` tag 即可；
- **vhost 隔离**：多套业务共用一套 RabbitMQ 时，建议为每个业务建独立 vhost（`rabbitmqctl add_vhost order_vh`），账号权限限定在自己的 vhost 内，互不干扰；
- 删除 guest 后如需恢复（开发环境），可用 `rabbitmqctl add_user guest guest` 重建，但远程访问限制依旧存在（由 `loopback_users` 配置控制，可在 `rabbitmq.conf` 中调整）。

配置好用户之后重启一下 RabbitMQ：

```bash
rabbitmqctl stop
rabbitmq-server -detached
```

然后就可以用新账号（admin）在远程浏览器登录 http://服务器IP:15672/ 了。

## 五、典型示例：用 Java 发一条消息（Spring Boot）

部署完成后，业务接入通常用 Spring AMQP。依赖与配置：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

```yaml
spring:
  rabbitmq:
    host: 192.168.1.100
    port: 5672          # AMQP 端口，不是 15672
    username: admin
    password: 123456
    virtual-host: /
    publisher-confirm-type: correlated   # 发布确认（Spring Boot 2.2+ 属性名）
    listener:
      simple:
        acknowledge-mode: manual           # 消费手动 ack
```

发送与消费代码：

```java
@Component
public class Demo {

    @Autowired
    private RabbitTemplate rabbitTemplate;

    /** 向默认交换机（AMQP default，按 routing key 直投同名队列）发消息 */
    public void send() {
        rabbitTemplate.convertAndSend("hello.queue", "hello rabbitmq");
    }

    @RabbitListener(queuesToDeclare = @org.springframework.amqp.rabbit.annotation.Queue("hello.queue"))
    public void receive(String msg, Channel channel,
                        @Header(AmqpHeaders.DELIVERY_TAG) long tag) throws IOException {
        System.out.println("收到消息：" + msg);
        channel.basicAck(tag, false);   // 手动确认，处理完才 ack
    }
}
```

输出说明：`send()` 执行后，Web 管理界面 Queues 页面会立刻看到 `hello.queue` 队列出现并有消息计数，消费端控制台打印"收到消息：hello rabbitmq"，消息被 ack 后队列计数归零。若消费端抛异常且未 ack，消息保持 Unacked 状态，连接断开后重新入队；配置了死信策略则会转入死信交换机——排查消息"卡住"或"消失"时，优先看管理界面的 Ready/Unacked 计数与死信队列。

## 六、常见问题与注意事项

```mermaid
flowchart TD
    A[服务起不来 / 用不了] --> B{rabbitmq-server<br/>启动时报错?}
    B -->|启动即失败| C{报 Erlang 相关错误?}
    C -->|是| D[对照版本兼容矩阵<br/>换匹配的 OTP]
    C -->|否| E{主机名能否解析?}
    E -->|否| F[补 /etc/hosts 本机名映射]
    E -->|是| G[看日志目录<br/>磁盘/内存水位]
    B -->|能启动| H{rabbitmqctl<br/>连不上节点?}
    H -->|是| I[检查启动用户是否一致<br/>~/.erlang.cookie 是否一致]
    H -->|否| J{浏览器打不开 15672?}
    J -->|是| K[插件是否 enable<br/>防火墙是否放行]
    J -->|否| L{远程登录被拒?}
    L -->|是| M[guest 本机限制<br/>新建用户 + tag]
    L -->|否| N{应用连不上?}
    N -->|是| O[确认用的是 5672<br/>不是 15672]
    N -->|否| P[看队列 Ready/Unacked<br/>与死信队列]
```

图解说明：

- 这棵决策树的顺序就是**从进程到协议、从本机到远程**的排查顺序，先确认进程活着再查网络。
- 「启动即失败」九成是 Erlang 版本或主机名解析问题，这两条在 generic-unix 包场景下最常见。
- 「rabbitmqctl 连不上」几乎总是 Erlang cookie 或用户身份问题，与网络无关。
- 最后一步才是业务层：消息"卡住"或"消失"要看管理界面的 Ready/Unacked 计数与死信队列，而不是继续折腾安装。



1. **忘记装 Erlang 或版本不匹配**：RabbitMQ 启动报 Erlang 相关错误；对照官方 Erlang 版本兼容矩阵安装匹配版本，不要随手装最新版 Erlang 配旧版 RabbitMQ。
2. **rabbitmqctl 连不上节点**："unable to connect to node 'rabbit@xxx'"——检查服务是否启动（`rabbitmqctl status`），执行用户是否与启动用户一致，Erlang cookie（`~/.erlang.cookie`）是否一致。
3. **远程登录 15672 提示只能本机登录**：guest 的 loopback 限制，按第四节新建用户并授予 tag。
4. **5672 与 15672 混淆**：应用连接用 5672；浏览器管理界面用 15672，写错会"连不上"。
5. **启动后很快挂掉 / 无法启动**：检查主机名解析（Erlang 节点名依赖主机名，`/etc/hosts` 里应有本机名映射）、磁盘剩余空间（磁盘水位到达后 Broker 会阻塞生产者）、内存水位。
6. **消息丢失**：默认队列与消息均不持久化，Broker 重启即丢；生产环境要持久化队列 + 持久化消息 + 发布确认 + 消费手动 ack 四件套齐全才可靠。
7. **数据目录与日志**：generic-unix 包默认数据在启动用户主目录下（Mnesia 存储与日志），重装/迁移时注意保留；可用环境变量 `RABBITMQ_BASE` 自定义位置。
8. **安全**：管理端口不暴露公网；应用账号最小权限（限定 vhost + 细化正则 + 只给 management tag）；开启 TLS 时确认 Erlang 编译时带了 openssl 支持（对应 3.1 节的提醒）。
9. **不要用 root 跑生产服务**：本文为演示用 root 操作，生产建议创建专用系统用户运行 RabbitMQ，并禁用 guest。

## 七、现代化替代方案（推荐）

上述源码编译流程适合理解原理与离线环境，日常部署建议：

- **Yum/Apt 包管理器**：`yum install rabbitmq-server`（各发行版仓库版本可能较旧）；
- **官方 PackageCloud 仓库**：提供最新版的 Erlang + RabbitMQ 配套安装脚本，版本匹配问题由官方保证（以官方安装页说明为准）；
- **Docker**：`docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management`，一行命令带管理界面，最适合开发测试；
- **云托管服务**：阿里云 AMQP、AWS Amazon MQ 等，免运维。

无论哪种方式，装好后的用户管理、插件启用、端口规划与本篇第三节之后的内容完全一致，`rabbitmqctl` 系列命令也通用。

```mermaid
flowchart LR
    subgraph 手动安装
        M1[源码编译 Erlang] --> M2[generic-unix 解压] --> M3[手写 /etc/rabbitmq]
    end
    subgraph 包管理器
        Y1[yum/apt install] --> Y2[自动拉依赖与 Erlang] --> Y3[systemd 托管服务]
    end
    subgraph Docker
        D1[docker run rabbitmq:3-management] --> D2[一条命令含管理插件]
    end
    subgraph 云托管
        C1[阿里云 AMQP / AWS MQ] --> C2[免运维，按量计费]
    end
    M3 --> R[共同部分<br/>rabbitmqctl 用户/插件/端口]
    Y3 --> R
    D2 --> R
    C2 --> R
```

图解说明：

- 四条路线的差别只在「怎么把二进制装上去」，装完之后的运维命令、端口规划、用户体系完全一致。
- 手动编译的价值是理解版本耦合与目录结构，代价是升级麻烦；包管理器/Docker 才是日常推荐。
- 选 Docker 时注意数据目录要挂出来，否则容器重建就丢消息（Mnesia 在容器内）。

## 八、小结

Linux 下手动安装 RabbitMQ 的主线是两件事：**先 Erlang 后 RabbitMQ**——Erlang 走"装依赖 → wget 源码 → configure --prefix → make install → 配 PATH → erl 验证（halt(). 退出）"的编译流程；RabbitMQ 走"下载 generic-unix 的 tar.xz → xz/tar 两级解压 → 移动改名 → 配 PATH → mkdir /etc/rabbitmq"的免安装流程。装完后掌握三组命令就够日常使用：服务管理（`rabbitmq-server -detached` / `rabbitmqctl stop` / `rabbitmqctl status`）、插件管理（`rabbitmq-plugins enable rabbitmq_management`）、用户管理（`add_user` / `set_permissions` / `set_user_tags` / `delete_user`）。牢记三个易错点：Erlang 版本要匹配、guest 只能本机登录、5672 与 15672 端口职责不同。生产环境再补上持久化、确认机制、强密码与防火墙收敛，即可放心投入使用。

## 相关笔记

- [kafka基础架构](../kafka-notes/kafka-architecture.md)
- [kafka定义](../kafka-notes/kafka-definition.md)
- [kafka消息队列模式](../kafka-notes/kafka-message-queue-patterns.md)
- [kafka默认保留天数](../kafka-notes/kafka-default-retention-days.md)
- [rocketmq 安装与部署](../rocketmq-notes/rocketmq-install-deploy.md)
