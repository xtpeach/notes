---
title: Linux下RabbitMQ安装部署
notebook: 专业技能
section: RabbitMq
source: OneNote 本地全文索引导出
---

# Linux下RabbitMQ安装部署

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

## 八、小结

Linux 下手动安装 RabbitMQ 的主线是两件事：**先 Erlang 后 RabbitMQ**——Erlang 走"装依赖 → wget 源码 → configure --prefix → make install → 配 PATH → erl 验证（halt(). 退出）"的编译流程；RabbitMQ 走"下载 generic-unix 的 tar.xz → xz/tar 两级解压 → 移动改名 → 配 PATH → mkdir /etc/rabbitmq"的免安装流程。装完后掌握三组命令就够日常使用：服务管理（`rabbitmq-server -detached` / `rabbitmqctl stop` / `rabbitmqctl status`）、插件管理（`rabbitmq-plugins enable rabbitmq_management`）、用户管理（`add_user` / `set_permissions` / `set_user_tags` / `delete_user`）。牢记三个易错点：Erlang 版本要匹配、guest 只能本机登录、5672 与 15672 端口职责不同。生产环境再补上持久化、确认机制、强密码与防火墙收敛，即可放心投入使用。

## 相关笔记

- [kafka基础架构](../kafka-notes/kafka%E5%9F%BA%E7%A1%80%E6%9E%B6%E6%9E%84.md)
- [kafka定义](../kafka-notes/kafka%E5%AE%9A%E4%B9%89.md)
- [kafka消息队列模式](../kafka-notes/kafka%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97%E6%A8%A1%E5%BC%8F.md)
- [kafka默认保留天数](../kafka-notes/kafka%E9%BB%98%E8%AE%A4%E4%BF%9D%E7%95%99%E5%A4%A9%E6%95%B0.md)
- [rocketmq 安装与部署](../rocketmq-notes/rocketmq%20%E5%AE%89%E8%A3%85%E4%B8%8E%E9%83%A8%E7%BD%B2.md)
