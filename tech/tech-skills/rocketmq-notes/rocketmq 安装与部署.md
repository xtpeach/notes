---
title: RocketMQ 安装与部署
notebook: 专业技能
section: RocketMq
source: OneNote 本地全文索引导出
---

# RocketMQ 安装与部署

## 一、背景

RocketMQ 是 Alibaba 开源、后成为 Apache 顶级项目的分布式消息中间件，架构上由 **Name Server（注册中心）+ Broker（消息存储与转发）+ Producer/Consumer（客户端）** 组成。本笔记整理 RocketMQ 在 Windows 与 Linux 下的安装、启动与常见错误处理，原始记录基于以下环境（版本较老，仅供对照参考，新版本步骤可能不同，以具体版本官方文档为准）：

**Windows 环境**

- OS：Windows 10 x64
- RocketMQ：4.2.0
- JDK：1.8.0_131
- Maven：3.5.0

**Linux 环境**

- OS：Ubuntu 16.04 LTS x64
- RocketMQ：4.2.0
- JDK：1.8.0_151
- Maven：3.5.2

安装有两条路线：直接下载官方编译好的**二进制发行包**（推荐），或下载**源码**用 Maven 编译后再部署。使用源码方式时，在源码根目录执行 `mvn -Prelease-all -DskipTests clean install`（参数以对应版本 README 为准），编译产物在 `distribution/target/` 下。

## 二、RocketMQ 架构速览（安装前须知）

- **Name Server**：几乎无状态的注册中心，Broker 启动时向所有 Name Server 注册自己的路由信息，Producer/Consumer 通过 Name Server 查询 Broker 地址。Name Server 之间互不通信，部署多个即可实现高可用。
- **Broker**：消息存储与转发的核心节点，分主（master）从（slave）；默认端口 10911（监听客户端），VIP 通道端口为 10909；Name Server 默认端口 **9876**。
- **Producer/Consumer**：客户端，启动时连接 Name Server 拿路由，再直连 Broker 收发消息。

生产环境最小部署通常是：2 个以上 Name Server + 至少 2 台 Broker 组成主从。开发调试环境单机全装即可，但**必须改小 JVM 内存**（见下文）。

## 三、Windows 下安装

### 3.1 步骤

1. **获取程序**：下载二进制包（`rocketmq-all-x.x.x-bin-release.zip`）解压到安装目录；若下载源码，先使用 Maven 进行编译。
2. **配置环境变量**（值为 RocketMQ 的安装路径）：

```text
ROCKETMQ_HOME=D:\RocketMQ
```

3. **修改 `bin/runbroker.cmd` 第 40 行，添加双引号**——Windows 下 `%CLASSPATH%` 含有空格路径时会导致"找不到或无法加载主类"：

```text
将  set "JAVA_OPT=%JAVA_OPT% -cp %CLASSPATH%"
改为  set "JAVA_OPT=%JAVA_OPT% -cp "%CLASSPATH%""
```

4. 依次启动：先 `mqnamesrv.cmd`，再 `mqbroker.cmd -n localhost:9876`（在 `bin` 目录下运行；版本不同启动脚本名可能不同，4.x 早期为 `mqnamesrv.cmd`/`mqbroker.cmd`）。

### 3.2 Windows 注意事项

- 脚本默认 JVM 内存很大（broker 默认 8g 一类），机器内存不足时会启动失败，可同样编辑 `runbroker.cmd` 把 `-Xms`/`-Xmx` 调小（如 256m/512m）。
- 必须先装 JDK 8 并配好 `JAVA_HOME`，否则脚本会报找不到 java。

## 四、Linux 下安装

### 4.1 步骤

1. 若下载源码，使用 Maven 进行编译；二进制包则直接解压（如解压到 `/usr/local/rocketmq/`）。
2. **配置环境变量**（值为 RocketMQ 的安装路径）：

```bash
export ROCKETMQ_HOME=/usr/local/rocketmq/
export PATH=$ROCKETMQ_HOME/bin:$PATH
```

建议写入 `~/.bashrc` 或 `/etc/profile` 使其持久化。

3. **修改默认配置**。RocketMQ 默认配置要求很高——JVM 默认参数按大内存生产机设计（broker 默认堆 8g 一类，内存至少要按几个 G 分配），开发调试环境根本吃不消。所以启动前必须先修改这些参数，否则很容易遇到内存分配失败或不够的问题：

(1) 修改 `bin/runserver.sh`（Name Server 启动脚本），把 JVM 参数改小：

```bash
JAVA_OPT="${JAVA_OPT} -server -Xms256m -Xmx256m -Xmn128m -XX:PermSize=128m -XX:MaxPermSize=320m"
```

(2) 修改 `bin/runbroker.sh`（Broker 启动脚本）：

```bash
JAVA_OPT="${JAVA_OPT} -server -Xms256m -Xmx256m -Xmn128m"
```

(3) 修改 `bin/tools.sh`（工具脚本，官方 Demo 用它跑生产者/消费者示例）：

```bash
JAVA_OPT="${JAVA_OPT} -server -Xms256m -Xmx256m -Xmn128m -XX:PermSize=128m -XX:MaxPermSize=128m"
```

说明：`-XX:PermSize`/`-XX:MaxPermSize` 是 JDK 8（含）之前的永久代参数，JDK 8 虽可用但已废弃，JDK 8+ 之后被元空间（Metaspace）参数取代；4.2.0 时代脚本即如此，新版本脚本已改为 metaspace 写法，以脚本实际内容为准。

## 五、启动步骤（Linux）

### 5.1 启动 Name Server

```bash
# 在 bin 目录下运行；nohup 后台启动，并跟踪日志确认启动成功
nohup sh mqnamesrv & tail -f ~/logs/rocketmqlogs/namesrv.log
```

输出说明：日志出现 `The Name Server boot success. serializeType=...`（或类似 "boot success" 字样）即启动成功；日志目录默认在 `~/logs/rocketmqlogs/`。

### 5.2 启动 Broker

```bash
# 在 bin 目录下运行；-n 后面跟的是 Name Server 的地址
nohup sh mqbroker -n localhost:9876 & tail -f ~/logs/rocketmqlogs/broker.log
```

输出说明：日志出现 `The broker[...] boot success` 即启动成功；Broker 会把注册信息发到 `-n` 指定的 Name Server。

### 5.3 自定义 Broker 配置并按配置启动

```bash
# 1. 导出当前 Broker 的完整配置模板到文件
sh mqbroker -m > broker1.properties

# 2. 编辑 broker1.properties，常用项包括：
#    namesrvAddr=localhost:9876     # Name Server 地址
#    brokerClusterName=DefaultCluster
#    brokerName=broker-a            # broker 名称，主从同名
#    brokerId=0                     # 0 为主节点，大于 0 为从节点
#    brokerIP1=对外可达的IP          # 多网卡/容器环境务必指定
#    listenPort=10911
#    autoCreateTopicEnable=true     # 是否允许自动创建 Topic

# 3. 根据配置启动
sh mqbroker -c broker1.properties
```

### 5.4 验证与关闭

```bash
# 生产一条消息验证（TOOLS 脚本自带的 Demo，主题与消息组需存在或允许自动创建）
export NAMESRV_ADDR=localhost:9876
sh tools.sh org.apache.rocketmq.example.quickstart.Producer
sh tools.sh org.apache.rocketmq.example.quickstart.Consumer

# 关闭 Broker（通用方式）
sh mqshutdown broker

# 关闭 Name Server
sh mqshutdown namesrv

# 可选：关闭前先把该 Broker 从写入名单摘除（wipeWritePerm 清除写权限，
# 让在途生产者切到其他 broker，实现平滑下线）
sh mqadmin wipeWritePerm -b brokerName -n nameserverAddr
# 注意：-b 后填 broker 名（如 broker-a），-n 后填 Name Server 地址（如 localhost:9876）
```

## 六、常见错误与排查

### 6.1 启动 Name Server 报：`Please set the ROCKETMQ_HOME variable in your environment!`

原因：未配置 `ROCKETMQ_HOME` 环境变量。解决：按上文配置 `ROCKETMQ_HOME`（指向安装目录）并重新加载 profile，或直接在当前 shell `export ROCKETMQ_HOME=...`。

### 6.2 Windows 启动 Broker 报找不到主类/JDK 相关

原因：`runbroker.cmd` 中 `%CLASSPATH%` 未加引号，路径含空格时类路径被截断。解决：修改第 40 行，给 `%CLASSPATH%` 补上双引号：

```text
set "JAVA_OPT=%JAVA_OPT% -cp "%CLASSPATH%""
```

原来的 `%CLASSPATH%` 少了双引号。

### 6.3 启动 Producer 报 `RemotingConnectException: connect to <172.17.0.1:10909> failed`

该 IP 通常不是 Broker 对外的业务地址（例如 Docker 默认网桥、虚拟网卡地址），说明 Broker 注册了错误的 IP 或客户端连到了 VIP 通道端口。多种原因，逐项排查：

1. **检查 IP 地址**：多网卡/容器环境下 Broker 可能注册了内网网桥 IP。经检查若对应服务器安装有其他网桥（虚拟网卡），将其卸载/禁用即可；或在 broker 配置中用 `brokerIP1` 明确指定对外 IP。
2. **关闭 VIP 通道**：4.x 客户端默认会尝试连接 broker 的 VIP 通道（10909 端口），部分环境不可达，可在 Producer 中关闭：

```java
producer.setVipChannelEnabled(false); // 关闭 VIP 通道，只用 10911 主端口
```

### 6.4 启动 Producer 报 `MQClientException: No route info of this topic, TopicTest2`

含义：Name Server 上查不到该 Topic 的路由。可能原因有三类：

1. **Broker 没有正确连接到 Name Server**——检查 broker 日志中的注册信息与 `-n` 参数；
2. **Producer 没有正确连接到 Name Server**——检查客户端 `NAMESRV_ADDR` 或构造参数中的地址；
3. **Broker 禁止自动创建 Topic，且用户没有通过手工方式创建 Topic**——即 `autoCreateTopicEnable=false` 时必须先手工建 Topic。

排查提示：默认配置启动 broker 时 `autoCreateTopicEnable=true` 已设置（允许自动建 Topic），所以先重点检查前两条链路连通性；生产环境建议关闭自动建 Topic、改为手工管理，避免主题泛滥。

### 6.5 其他高频问题（经验补充）

1. **内存不足启动即崩**：日志见 `Cannot allocate memory` 或进程秒退——按第四节把三份脚本的 JVM 参数调小。
2. **客户端连不上 Broker（能连 Name Server）**：云服务器/容器环境多为安全组未放行 10911/10909，或 Broker 注册了内网 IP，用 `brokerIP1` 指定公网/可达 IP。
3. **磁盘空间不足 Broker 拒写**：磁盘占用超过阈值（默认约 90% 一档，以版本配置为准）时 Broker 会拒绝写入并打告警日志，清理磁盘或调整磁盘水位参数。
4. **版本兼容**：客户端与服务端建议同大版本（4.x 配 4.x，5.x 配 5.x）；5.x 架构（支持 Proxy 模式、新消费者 API）与 4.x 有较大差异，本文以 4.2.0 时代流程为准。

## 七、部署速查卡与参数备忘

### 7.1 部署流程速查卡

```bash
# ── Linux 单机部署速查（开发环境） ──────────────────────
# 0. 前置：JDK 8 已安装；已修改 runserver.sh / runbroker.sh / tools.sh 内存参数
# 1. 环境变量
export ROCKETMQ_HOME=/usr/local/rocketmq/
export NAMESRV_ADDR=localhost:9876

# 2. 启动 Name Server
nohup sh mqnamesrv >/dev/null 2>&1 &
tail -f ~/logs/rocketmqlogs/namesrv.log   # 出现 boot success 即成功

# 3. 启动 Broker
nohup sh mqbroker -n localhost:9876 >/dev/null 2>&1 &
tail -f ~/logs/rocketmqlogs/broker.log    # 出现 boot success 即成功

# 4. 验证收发
sh tools.sh org.apache.rocketmq.example.quickstart.Producer
sh tools.sh org.apache.rocketmq.example.quickstart.Consumer

# 5. 关闭
sh mqshutdown broker && sh mqshutdown namesrv
```

### 7.2 常用运维命令备忘

```bash
# 查看集群整体状态：broker 列表、权限、In/Out TPS（-n 指定 Name Server）
sh mqadmin clusterList -n localhost:9876

# 查看主题的路由信息（队列分布在各哪个 broker）
sh mqadmin topicRoute -n localhost:9876 -t TopicTest

# 手工创建主题：8 个读队列、8 个写队列
sh mqadmin updateTopic -n localhost:9876 \
  -c DefaultCluster -t OrderTopic -r 8 -w 8

# 查看 broker 运行时配置（含 autoCreateTopicEnable 当前值）
sh mqadmin getBrokerConfig -n localhost:9876 -b broker-a

# 下线前摘除写权限（-b 填 broker 名，-n 填 Name Server 地址）
sh mqadmin wipeWritePerm -b broker-a -n localhost:9876
```

输出说明：`clusterList` 会打印每个 broker 的 ID（0 为主）、角色、读写权限与 TPS；`topicRoute` 可直观看到某主题的读写队列分布在哪些 broker 上，是排查"无路由"类问题的第一工具。

### 7.3 关键默认值备忘（以 4.x 为参考，具体以版本为准）

| 项 | 默认值/说明 |
| --- | --- |
| Name Server 端口 | 9876 |
| Broker 端口 | 10911（主），10909 为 VIP 通道 |
| 日志目录 | `~/logs/rocketmqlogs/` |
| 数据目录 | `~/store/`（storePathRootDir 可改，生产务必放独立大容量磁盘） |
| 自动建 Topic | 默认开启（`autoCreateTopicEnable=true`），生产建议关闭 |
| Broker 角色 | `brokerId=0` 为主，>0 为从；`brokerRole` 支持 SYNC_MASTER/ASYNC_MASTER/SLAVE |
| 刷盘方式 | `flushDiskType` 支持 SYNC_FLUSH（可靠、慢）/ ASYNC_FLUSH（快、宕机可能丢尾部） |

可靠性搭配的常见组合：同步刷盘 + SYNC_MASTER 用于金融类消息；异步刷盘 + ASYNC_MASTER 用于一般吞吐优先场景。这些参数都写进 `broker.properties` 后用 `mqbroker -c` 加载。

## 八、生产化部署检查单

从"开发机跑通"到"生产可用"之间还有一段距离，部署时建议按下面的检查单逐项确认。

### 8.1 拓扑与网络

1. **Name Server 至少 2 个**，分散在不同机器；客户端配置多个地址逗号分隔（如 `192.168.0.1:9876;192.168.0.2:9876`）。
2. **Broker 主从成对**：同一 `brokerName` 下 `brokerId=0` 主、`brokerId=1` 从；从节点同步主节点数据提供读兜底。
3. **端口放行**：Name Server 9876；Broker 10911（主端口）与 10909（VIP，若不关闭）；从节点间同步端口（如 10912，以版本为准）。安全组/防火墙漏放行是最常见的"半通"故障来源。
4. **`brokerIP1` 显式指定**：多网卡、Docker、云主机环境下必须指定对外可达 IP，否则注册到 Name Server 的地址客户端可能连不上（对应 6.3 节的错误）。

### 8.2 存储与 JVM

1. **数据目录独立磁盘**：`storePathRootDir` 指向独立的大容量盘，CommitLog 顺序写对磁盘 IO 敏感，与系统盘混布会互相拖累。
2. **内存设置**：生产 Broker 堆建议适中（例如 8g 量级，按消息体量压测调整），更多内存留给页缓存——RocketMQ 的读写大量依赖操作系统 page cache，"堆小缓存大"通常是更优的分配思路（经验性建议，结合压测确定）。
3. **磁盘水位告警**：磁盘使用率超过告警阈值（默认约 90% 一档）Broker 会拒绝写入，务必提前接入监控。

### 8.3 可靠性与运维

1. **刷盘与复制策略按业务选**：金融级用 `SYNC_FLUSH + SYNC_MASTER`，一般业务 `ASYNC_FLUSH + SYNC_MASTER` 或全异步，权衡在 7.3 节表格。
2. **关闭自动建 Topic**：`autoCreateTopicEnable=false`，主题经 `mqadmin updateTopic` 统一创建，队列数预先规划（创建后再加队列会打散按 Key 的顺序性）。
3. **下线/扩容流程**：先用 `wipeWritePerm` 摘写权限 → 观察该 Broker 流量归零 → 再 `mqshutdown`；扩容新 Broker 后注意其上没有历史消息，消费堆积只会出现在新写入上。
4. **版本与升级**：升级前确认客户端与服务端大版本匹配，先在预发验证；RocketMQ 5.x 与 4.x 在架构与 API 上差异较大，跨大版本升级单独评估。

## 九、Name Server 与 Broker 配置项详解

### 9.1 broker.properties 核心配置逐项说明

上文的 `mqbroker -m` 导出的模板中，最值得理解的配置项如下（默认值随版本变化，此处为 4.x 的典型取值，部署时以 `getBrokerConfig` 输出为准）：

| 配置项 | 作用 | 部署要点 |
| --- | --- | --- |
| `namesrvAddr` | Name Server 地址 | 多个用分号分隔；写死可省去 `-n` 参数 |
| `brokerClusterName` / `brokerName` | 集群名 / broker 组名 | 主从共享同一 brokerName，靠 brokerId 区分角色 |
| `brokerId` | 节点角色 | 0 主，>0 从 |
| `brokerIP1` | 对外注册的 IP | 多网卡/容器/云环境必配，否则客户端可能连不上 |
| `listenPort` | 监听端口 | 默认 10911；同一台机跑多个 broker 时错开端口 |
| `autoCreateTopicEnable` | 自动建主题 | 开发 true，生产 false |
| `flushDiskType` | 刷盘方式 | SYNC_FLUSH 同步刷盘可靠但慢，ASYNC_FLUSH 吞吐高 |
| `brokerRole` | 复制方式 | SYNC_MASTER 同步复制 / ASYNC_MASTER 异步 / SLAVE |
| `storePathRootDir` | 存储根目录 | 生产指向独立大容量磁盘 |
| `deleteWhen` / `fileReservedTime` | 过期文件清理时间与保留小时数 | 与"消息保留"相关，默认凌晨 4 点清理、保留 72 小时（以版本为准） |
| `diskMaxUsedSpaceRatio` | 磁盘使用率水位 | 触发清理与告警的阈值线 |

### 9.2 一份最小生产 broker 配置示例

```properties
# broker-a-master.properties（示意，值按实际环境替换）
brokerClusterName=RD-Cluster
brokerName=broker-a
brokerId=0
namesrvAddr=192.168.0.1:9876;192.168.0.2:9876
brokerIP1=192.168.0.11
listenPort=10911

# 可靠性：异步刷盘 + 同步主从（一般业务均衡选择）
flushDiskType=ASYNC_FLUSH
brokerRole=SYNC_MASTER

# 存储
storePathRootDir=/data/rocketmq/store
diskMaxUsedSpaceRatio=75

# 主题管理：生产关闭自动建主题
autoCreateTopicEnable=false

# 消息保留 72 小时，凌晨 4 点清理过期文件
fileReservedTime=72
deleteWhen=4
```

### 9.3 集群化的最小拓扑

生产最小可用拓扑为 **2 Name Server + 2 组 Broker 主从**：

```text
NameServer-1 (192.168.0.1:9876)   NameServer-2 (192.168.0.2:9876)
        ▲ 注册/心跳                        ▲
        │                                  │
broker-a-master (0.11) ──主从同步── broker-a-slave (0.12, brokerId=1)
broker-b-master (0.13) ──主从同步── broker-b-slave (0.14, brokerId=1)
```

要点：两组 broker（broker-a、broker-b）互为分摊与容错——单组主库故障时，另一组仍在承接写入（前提是客户端容忍故障切换间隙）；Name Server 无状态，挂掉一台不影响已拿路由的客户端，新客户端用剩余节点即可。客户端侧只需配置两个 Name Server 地址，无需感知 broker 拓扑细节。

## 十、消息收发的端到端验证补充

安装部署的最终检验是"业务代码能收发"，这里补充一个 Java 客户端的最小收发示例，用于替代/配合 `tools.sh` 自带 Demo：

```java
// Maven 依赖（版本与服务端保持同大版本，如 4.x）：
// org.apache.rocketmq:rocketmq-client:4.9.x

public class QuickStart {
    public static void main(String[] args) throws Exception {
        // ── 生产者 ──
        DefaultMQProducer producer = new DefaultMQProducer("demo_producer_group");
        producer.setNamesrvAddr("127.0.0.1:9876");
        // 多网卡/容器环境连不上 VIP 通道时关闭（对应 6.3 节）
        producer.setVipChannelEnabled(false);
        producer.start();

        Message msg = new Message("TopicTest", "TagA", "order-1001",
                "hello rocketmq".getBytes(StandardCharsets.UTF_8));
        SendResult result = producer.send(msg);
        // 输出说明：SEND_STATUS=SEND_OK 表示写入成功；
        // messageQueue 字段显示消息落在哪个 broker 的哪个队列
        System.out.println(result);
        producer.shutdown();

        // ── 消费者 ──
        DefaultMQPushConsumer consumer =
                new DefaultMQPushConsumer("demo_consumer_group");
        consumer.setNamesrvAddr("127.0.0.1:9876");
        consumer.subscribe("TopicTest", "*");       // 订阅全部 Tag
        consumer.registerMessageListener((MessageListenerConcurrently) (msgs, ctx) -> {
            for (MessageExt m : msgs) {
                System.out.println(new String(m.getBody(), StandardCharsets.UTF_8));
            }
            return ConsumeConcurrentlyStatus.CONSUME_SUCCESS; // 返回失败会触发重试
        });
        consumer.start();
        // 输出说明：打印 hello rocketmq；消费者组首次启动默认从最新位置消费，
        // 想收到启动前的历史消息需用 CONSUME_FROM_EARLIEST 或重置位移
    }
}
```

验证时按报错回查第六章：连不上 10909 → VIP 通道/网桥问题；`No route info of this topic` → 检查 Broker 注册与 `autoCreateTopicEnable`。此外注意**消费组重试队列**机制：消费失败的消息进入 `%RETRY%消费组名` 主题反复重试，开发环境调试"故意失败"的逻辑时，别忘了清理重试队列，否则重启后旧消息会反复弹出，造成"灵异消费"的错觉。

## 十一、小结

- RocketMQ 部署的固定顺序是：**配 `ROCKETMQ_HOME` → 调小 JVM 内存（开发机必做）→ 启动 Name Server → 启动 Broker（`-n` 指向 Name Server）→ 用 tools.sh Demo 验证**。
- Windows 的特有坑是 `runbroker.cmd` 中 `%CLASSPATH%` 需要补双引号；Linux 的特有坑是三份脚本（runserver/runbroker/tools）默认 JVM 参数过大，小内存机器必须先改 `-Xms/-Xmx`。
- 高频运行期错误集中在**地址与路由**：`connect to <ip>:10909 failed` 优先查多网卡/网桥注册 IP 与 VIP 通道（`setVipChannelEnabled(false)`）；`No route info of this topic` 依次查 Broker→Name Server 注册、Producer→Name Server 连接、自动建 Topic 开关。
- 生产部署要点：多 Name Server + Broker 主从、`brokerIP1` 指定对外 IP、关闭自动建 Topic 并手工管理主题、下线节点先用 `mqadmin wipeWritePerm` 摘除写权限再 `mqshutdown`。具体参数与脚本细节随版本演进变化，部署前以所用版本的官方文档为准。

## 相关笔记

- [windows下rocketmq安装部署](windows%E4%B8%8Brocketmq%E5%AE%89%E8%A3%85%E9%83%A8%E7%BD%B2.md)
- [kafka基础架构](../kafka-notes/kafka%E5%9F%BA%E7%A1%80%E6%9E%B6%E6%9E%84.md)
- [kafka定义](../kafka-notes/kafka%E5%AE%9A%E4%B9%89.md)
- [kafka消息队列模式](../kafka-notes/kafka%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97%E6%A8%A1%E5%BC%8F.md)
- [kafka默认保留天数](../kafka-notes/kafka%E9%BB%98%E8%AE%A4%E4%BF%9D%E7%95%99%E5%A4%A9%E6%95%B0.md)
