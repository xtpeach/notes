---
title: windows下RocketMQ安装部署
notebook: 专业技能
section: RocketMq
source: OneNote 本地全文索引导出
---

# windows下RocketMQ安装部署

> **一句话**：Windows 上跑 RocketMQ 就是「装 JDK → 配 `ROCKETMQ_HOME` → 先 `start mqnamesrv.cmd` 再 `start mqbroker.cmd`」，记住别关日志窗口、CLASSPATH 加引号这两点就够用。

## 一、背景与概述

RocketMQ 是 Apache 旗下的开源分布式消息中间件（Message Queue，消息队列），最初由阿里巴巴开发并开源，后捐献给 Apache 基金会成为顶级项目。消息中间件解决的是系统之间的“通信解耦”问题：发送方（生产者）只管把消息投递到 Broker，接收方（消费者）按自己的节奏去拉取处理，双方不必同时在线，也不必知道彼此的地址。它的典型应用场景包括：

- **异步解耦**：下单主流程写库完成后，发一条“订单已创建”消息，积分、短信、物流等下游各自订阅处理，互不阻塞；
- **流量削峰**：秒杀、大促时瞬时请求洪峰先进入队列，消费端按自身能力匀速消费；
- **顺序消息**：同一业务键（如同一订单）的消息保证先进先出；
- **事务消息**：分布式场景下保证“本地事务 + 发消息”的最终一致。

本文记录在 Windows 环境下从零安装部署 RocketMQ 4.x（原文以 4.2.0 版本为例）以及配套管理控制台（rocketmq-console）的完整过程，作为开发/测试环境的快速搭建参考。

### 1. RocketMQ 的两个核心角色

- **NameServer（名称服务器）**：轻量级的路由注册中心，几乎无状态，各 NameServer 节点之间互不通信。Broker 启动后定期向所有 NameServer 发心跳注册自己的路由信息；生产者/消费者启动时连接 NameServer，查询“某个 Topic 的消息存在哪台 Broker 的哪个队列上”。没有它，客户端就不知道消息该发往哪里。
- **Broker（消息代理）**：真正存储和转发消息的进程，负责消息的接收、存储（落盘）、投递。生产环境通常部署主从（master/slave）多个 Broker 组成集群以保高可用；开发环境单机单 Broker 即可。

理解这两个角色后，部署顺序就顺理成章：先装 JDK，再装 RocketMQ，**先启动 NameServer，再启动 Broker**（Broker 启动时要向 NameServer 注册），最后可选装一个图形化控制台。

```mermaid
flowchart TB
    P[Producer 生产者] -->|① 查路由| NS[NameServer<br/>:9876<br/>轻量路由注册中心]
    C[Consumer 消费者] -->|① 查路由| NS
    B[Broker<br/>:10911 服务 / :10909 VIP / :10912 HA<br/>存储与转发] -->|② 启动时注册 + 定期心跳| NS
    P -->|③ 直连发消息| B
    C -->|③ 直连拉消息| B
    B --> S[(本地 store 目录<br/>CommitLog + ConsumeQueue)]
    D[rocketmq-console<br/>:8080] -->|读取路由与运行状态| NS
    D --> B
```

图解说明：

- NameServer 只管「谁在哪儿」，不存也不转消息；Broker 才是真正落盘与投递的进程。
- 客户端**不配置 Broker 地址**，而是先问 NameServer 拿路由，再直连 Broker——所以 NameServer 挂掉时，已拿到路由的客户端仍能继续收发。
- 控制台只是一个普通客户端，它连的是 NameServer 与 Broker，因此 Broker 没注册上时控制台里什么也看不到。
- 启动顺序是硬约束：Broker 必须能连上 NameServer 才能注册，反过来先起 Broker 会导致客户端报「无路由」。

### 2. 消息模型速览（帮助理解后续控制台页面）

- **Topic（主题）**：消息的一级分类，生产者往 Topic 发消息，消费者订阅 Topic 收消息；
- **Queue（队列）**：每个 Topic 在 Broker 内部被拆成若干读/写队列，队列数决定并行消费度；
- **Producer / Producer Group**：生产者及其分组，同一组内的生产者通常发同一类消息；
- **Consumer / Consumer Group**：消费者及其分组。集群模式下同一消费组内的多个实例分摊队列（每条消息只被组内一个实例消费）；广播模式下组内每个实例都消费全量消息；
- **Tag（标签）**：Topic 下的二级过滤标记，消费者可以只订阅 `TopicA && TagB` 这样的子集；
- **消费模式**：集群模式（Clustering）下同一消费组内的多个实例分摊消息，每条消息只被组内一个实例消费；广播模式（BROADCASTING）下组内每个实例都消费全量消息；
- **Push 与 Pull**：RocketMQ 的消费本质都是消费者主动拉取，常说的 Push 只是长轮询封装——到达即回调监听器，Pull 则由应用自己控制拉取时机与消费位点。

## 二、预备环境

### 1. 系统

Windows（Windows 7/10/11、Windows Server 均可，本文以 Windows 10 为例）。RocketMQ 本体是 Java 进程，理论上任何能跑 JDK 的系统都能部署，Linux 上的部署流程与此类似（脚本换成 `.sh`）。

### 2. 环境

- **JDK 1.8**：RocketMQ 4.x 本身是 Java 进程，必须有 JDK。注意配置好 `JAVA_HOME` 环境变量并加入 `PATH`，否则启动脚本会报“找不到 java”之类的错误。
- **Maven**：用于第三步编译控制台源码，纯运行 RocketMQ 本体不需要。
- **Git**：用于克隆控制台的源码仓库，也可以直接在浏览器里下载 zip 包代替。

验证 JDK 是否就绪：

```bash
java -version
# 输出类似：java version "1.8.0_xxx"，则说明 JDK 可用
```

## 三、RocketMQ 部署

### 1. 下载

1.1 下载地址（4.2.0 版本的发布说明页，属历史记录；通用入口为 rocketmq.apache.org 的 Download 页，新版本的下载路径以官网为准）：

`http://rocketmq.apache.org/release_notes/release-notes-4.2.0/`

1.2 在页面上选择 **Binary**（二进制发行版，即 `rocketmq-all-4.2.0-bin-release.zip`）进行下载。注意不要选 Source（源码包），源码包需要自己用 Maven 编译，不适合快速部署。

1.3 解压已下载的压缩包，得到类似 `rocketmq-all-4.2.0-bin-release` 的目录。目录结构大致为：

- `bin/`：启动脚本（`mqnamesrv.cmd`、`mqbroker.cmd`、运维工具 `tools.cmd`、`mqadmin.cmd` 等，Windows 用 `.cmd`，Linux 用 `.sh`）
- `conf/`：配置文件（broker.conf、logback 系列日志配置等）
- `lib/`：依赖的 jar 包

建议解压到一个**不含空格和中文**的路径，例如 `D:\rocketmq`，避免脚本解析路径时出问题（这也是后文 CLASSPATH 报错的常见诱因）。

### 2. 配置

2.1 系统环境变量配置：

- 变量名：`ROCKETMQ_HOME`
- 变量值：MQ 解压路径 \ MQ 文件夹名（例如 `D:\rocketmq\rocketmq-all-4.2.0-bin-release`）

配置方法：右键“此电脑” → 属性 → 高级系统设置 → 环境变量 → 系统变量中新建。启动脚本内部会引用 `ROCKETMQ_HOME` 来定位自身目录与 classpath，缺了它 `mqnamesrv.cmd` 会直接报错退出。

2.2 重启服务器（或至少重新打开一个新的 cmd 窗口），使环境变量生效。

### 3. 启动

启动顺序必须是**先 NameServer，后 Broker**，因为 Broker 启动时要向 NameServer 注册，注册不上客户端就查不到路由。

3.1 启动 NAMESERVER：

在 cmd 命令框中进入 `MQ文件夹\bin` 目录，然后执行：

```bash
start mqnamesrv.cmd
```

启动成功后会弹出一个独立的提示框打印日志（看到 `The Name Server boot success. serializeType=...` 即为成功）。**此框勿关闭**，关闭窗口就等于停止了 NameServer。NameServer 默认监听 **9876** 端口。

3.2 启动 BROKER：

再开一个 cmd，同样进入 `MQ文件夹\bin`，执行：

```bash
start mqbroker.cmd -n 127.0.0.1:9876 autoCreateTopicEnable=true
```

参数说明：

- `-n 127.0.0.1:9876`：指定 NameServer 地址，与上一步的端口一致；
- `autoCreateTopicEnable=true`：允许自动创建 Topic，开发环境方便调试；生产环境建议关闭，Topic 统一由运维创建管理，避免随意建主题导致路由混乱。

成功后同样弹出日志窗口（看到 `The broker[...] boot success` 即为成功），**此框勿关闭**。

Broker 默认监听 10911（对外服务端口）、10909（VIP 通道，通常为主端口减 2）、10912（HA 主从同步端口）——不同版本默认值略有差异，以具体版本为准。

**常见报错处理**：假如弹出提示框提示“错误: 找不到或无法加载主类 xxxxxx”，这是 Windows 下脚本引号问题的经典坑。解决办法：打开 `bin\runbroker.cmd`（NameServer 报同类错误则改 `runserver.cmd`），找到 `%CLASSPATH%`，把它用英文双引号包起来，即 `"%CLASSPATH%"`，保存后重新执行 start 语句。原因是路径中含空格时，未加引号的 CLASSPATH 会被 cmd 按空格拆开，导致 JVM 找不到主类。

### 4. 验证与停止

- **命令行收发验证**：4.x 的 bin 目录自带官方示例，可以先收发一轮确认链路可用（Windows 下为 `tools.cmd`）：

  ```bash
  # 发送消息（官方内置生产者示例，会循环打印 sendResult、msgId 等）
  tools.cmd org.apache.rocketmq.example.quickstart.Producer
  # 消费消息（内置消费者示例，会打印收到的消息内容）
  tools.cmd org.apache.rocketmq.example.quickstart.Consumer
  ```

  如果两个示例都能正常跑通，说明 NameServer、Broker、存储、网络整条链路都正常。
- **控制台验证**：安装好控制台（见第四节）后在 Cluster/Topic 页面确认 Broker 已注册、Topic 可见。
- **停止**：直接关闭对应的日志窗口，或在窗口中按 Ctrl+C，也可以在任务管理器里结束对应的 java 进程。停止顺序与启动相反：**先 Broker，后 NameServer**。

### 5. 其他注意事项

- **端口占用**：NameServer 用 9876，Broker 用 10911/10909/10912 等（以版本为准）。启动前用 `netstat -ano | findstr 9876` 确认端口未被占用。
- **内存占用**：启动脚本（`runbroker.cmd` / `runserver.cmd`）的 JVM 堆默认值偏大，低配机器可以把 `-Xms`、`-Xmx` 调小（例如 512m/1g），否则可能启动时报“无法分配足够的内存”或直接被系统杀掉。
- **数据落盘位置**：默认在用户目录下的 `store` 目录（commitlog、consumequeue 等子目录），重新部署时如果想清空历史数据，先停进程再清理该目录（位置因版本和配置而异，以具体版本为准）。
- **防火墙**：本机部署不受影响；如果 Broker 与 NameServer、客户端不在同一台机器，需放行上述端口。

### 6. 消息存储机制速览（理解 Broker 在做什么）

Broker 收到消息后并不按 Topic 分文件存，而是把所有 Topic 的消息**顺序追加**写入同一个 CommitLog 文件（顺序写盘是 RocketMQ 高吞吐的关键之一）；再由后台线程异步构建按 Topic/队列组织的 ConsumeQueue 索引，消费者按索引定位消息。理解这一点，就能明白两件事：

- 为什么磁盘 IO 性能（尤其顺序写）对 Broker 吞吐影响巨大；
- 为什么控制台的 Message 页面能按时间/Key 翻查历史消息——都是基于 CommitLog 与索引查出来的。

存储层面的可靠性配置（同步/异步刷盘、同步/异步复制）属于 broker.conf 的进阶话题，开发环境用默认值即可，生产部署时按业务对可靠性/性能的权衡设置，以具体版本文档为准。

## 四、RocketMQ 插件（控制台）部署

RocketMQ 本体只有命令行管理工具，日常开发一般再装一个图形化控制台，即 rocketmq-console（后来该项目演进为独立的 rocketmq-dashboard，名称与安装方式有变化，以对应项目文档为准；本笔记按原文记录的 rocketmq-console 流程整理）。

### 1. 下载

仓库地址（原文记录）：`https://github.com/apache/rocketmq-externals.git`

```bash
git clone https://github.com/apache/rocketmq-externals.git
```

下载完成之后，进入 `rocketmq-externals\rocketmq-console\src\main\resources` 文件夹，打开 `application.properties` 进行配置。关键配置项：

```properties
# 控制台自身监听的 HTTP 端口
server.port=8080
# NameServer 地址，改成自己的；多个用分号分隔
rocketmq.config.namesrvAddr=127.0.0.1:9876
```

如果不在这里配置，也可以在启动 jar 时通过 `-Drocketmq.config.namesrvAddr=127.0.0.1:9876` 覆盖，避免改源码仓库里的文件。

### 2. 编译启动

进入 `\rocketmq-externals\rocketmq-console` 文件夹，执行 Maven 打包命令（跳过测试以加快编译）：

```bash
mvn clean package -Dmaven.test.skip=true
```

编译成功之后，cmd 进入 `target` 文件夹，执行：

```bash
java -jar rocketmq-console-ng-1.0.0.jar
```

即可启动控制台（jar 文件名随版本变化，以实际生成的为准）。

### 3. 测试

浏览器中输入 `127.0.0.1:配置端口`（即 `application.properties` 里 `server.port` 指定的端口，默认 8080），成功后即可查看控制台页面。重点看几处：

- **Cluster 页面**：能看到 Broker 地址、版本与运行状态，说明 Broker 已成功注册到 NameServer；
- **Topic 页面**：能看到 Topic 列表与队列分布，可以手动建 Topic、查消息；
- **Message 页面**：按 Topic/Message Key 查询消息轨迹，说明整条收发链路可用；
- **Consumer 页面**：查看消费组的订阅关系与消费位点（堆积量），排查“消息发出去没消费”类问题。

## 五、常见问题与注意事项汇总

1. **环境变量未生效**：改完 `ROCKETMQ_HOME` / `JAVA_HOME` 后必须重开 cmd 窗口（或重启机器），旧窗口读不到新变量。
2. **找不到或无法加载主类**：`runbroker.cmd` / `runserver.cmd` 中 `%CLASSPATH%` 加英文双引号（见上文 3.2）。
3. **窗口误关导致服务停了**：`start` 方式启动的服务生命周期与弹出的日志窗口绑定，调试时别顺手关窗口。
4. **启动顺序错误**：先 Broker 后 NameServer 会导致 Broker 注册失败；现象是客户端报“没有找到 Topic 的路由信息”（No route info of this topic）。
5. **控制台连不上 RocketMQ**：绝大多数是 `namesrvAddr` 配错或防火墙拦截，先确认 9876 端口在本机可访问。
6. **发消息报 No route info**：Topic 不存在且 `autoCreateTopicEnable=false`；开发环境开自动建主题，或先用控制台/mqadmin 手动创建 Topic。
7. **连接 NameServer 超时**：检查 9876 是否监听（`netstat -ano | findstr 9876`）、防火墙是否放行、地址是否写错。
8. **消费不了消息**：依次排查——生产者是否真的发成功（看 sendStatus）、消费组是否订阅了正确的 Topic/Tag、控制台 Consumer 页面看堆积与位点、集群模式下确认组内实例数没有超过队列数。
9. **磁盘写满**：Broker 落盘目录所在盘满后写入会失败，长期运行的 Broker 要监控磁盘水位。
10. **版本差异**：本文以 4.2.0 为例；4.x 后续小版本与 5.x 在脚本、默认端口、控制台（dashboard）、代理模式（proxy）上均有变化，实际部署以所用版本的官方文档为准。

## 六、Java 客户端最小收发示例（部署完即可对接）

环境装好后，业务侧最终要通过客户端 SDK 收发消息。以 4.x 的 Java 客户端为例，最小生产者代码（依赖 `rocketmq-client`，版本与 Broker 匹配，具体以所用版本为准）：

```java
// 生产者：发送一条消息到 TopicTest
DefaultMQProducer producer = new DefaultMQProducer("demo_producer_group");
producer.setNamesrvAddr("127.0.0.1:9876");   // 指向本机 NameServer
producer.start();                            // 启动时会拉取路由信息
Message msg = new Message("TopicTest",       // Topic
                          "TagA",            // Tag
                          "hello rocketmq".getBytes());
SendResult result = producer.send(msg);      // 同步发送
System.out.println(result.getSendStatus() + " msgId=" + result.getMsgId());
producer.shutdown();
```

```java
// 消费者：订阅 TopicTest 并打印收到的消息
DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("demo_consumer_group");
consumer.setNamesrvAddr("127.0.0.1:9876");
consumer.subscribe("TopicTest", "*");        // * 表示订阅全部 Tag
consumer.registerMessageListener((MessageListenerConcurrently) (msgs, ctx) -> {
    for (MessageExt m : msgs) {
        System.out.println(new String(m.getBody()));
    }
    return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;  // 返回成功则位点前进
});
consumer.start();
```

注意：`TopicTest` 会在 `autoCreateTopicEnable=true` 时自动创建；若关闭了自动创建，需先在控制台或用 mqadmin 建 Topic 再发消息。

## 七、小结

在 Windows 上部署 RocketMQ 的主线可以压缩成四步：装 JDK → 配 `ROCKETMQ_HOME` → `start mqnamesrv.cmd` → `start mqbroker.cmd -n 127.0.0.1:9876 autoCreateTopicEnable=true`。记住四个要点：先 NameServer 后 Broker、日志窗口不能关、CLASSPATH 加引号可解大部分启动报错、用 tools.cmd 内置示例或控制台验证链路。再配一个 rocketmq-console 控制台，一个可用的本地开发环境就齐了；后续如需顺序消息、事务消息等进阶特性，在此环境上即可直接演练。

## 相关笔记

- [rocketmq 安装与部署](rocketmq-install-deploy.md)
- [kafka基础架构](../kafka-notes/kafka-architecture.md)
- [kafka定义](../kafka-notes/kafka-definition.md)
- [kafka消息队列模式](../kafka-notes/kafka-message-queue-patterns.md)
- [kafka默认保留天数](../kafka-notes/kafka-default-retention-days.md)
