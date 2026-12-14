---
title: redis<使用 Redis 构建支持程序>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<使用 Redis 构建支持程序>

## 一、背景：支持程序为什么值得单独设计

在构建应用程序和服务的过程中，对正在运行的系统的相关信息的挖掘能力将变得越来越重要：无论是通过挖掘信息来诊断系统问题，还是发现系统中潜在的问题，甚至是挖掘与用户有关的信息——这些都需要用到日志。

一个完整的系统通常由两类程序组成：一类是直接面向用户、承载业务逻辑的**业务程序**；另一类是不直接产生业务价值、但为业务程序提供支撑的**支持程序（support program）**，例如日志收集、监控告警、配置下发、任务分发、统计计数、邮件与通知投递等。支持程序的特点是：它们本身不复杂，却往往决定了整个系统的可观测性（observability）与稳定性。如果支持程序设计不当，常见的后果是：

- 出故障时找不到日志，或者日志分散在几十台机器上无法聚合；
- 日志把磁盘写满，导致业务进程被 `No space left on device` 打挂；
- 日志写入路径成为性能瓶颈，业务请求被同步的磁盘 IO 拖慢；
- 统计、告警、通知等"旁路"功能与主业务争抢资源。

Redis 由于其高性能的内存数据结构与丰富的数据类型，非常适合用来实现这类支持程序。本篇以最典型的"日志"为例，说明传统日志方案的问题，以及 Redis 在日志体系中可以扮演的角色。

## 二、传统记录日志的两种方法

### 2.1 写文件 + 日志轮转

在 Linux 和 Unix 的世界中，有两种常见的记录日志的方法。第一种是将日志记录到文件里面，然后随着时间流逝不断地将一个又一个日志行添加到文件里面，并在一段时间之后创建新的日志文件。包括 Redis 在内的很多软件都是用这种方法来记录日志。

这种方式的实现最简单：进程打开一个文件句柄，用 `O_APPEND` 方式追加写入即可，写入成本低，也不会因为日志系统挂掉而影响主流程（最多丢日志）。但这种记录日志的方式有时候可能会遇上麻烦：

1. **轮换（rolling）机制不统一**。每个服务都有自己的一套轮换逻辑，有的按大小切分，有的按天切分，有的干脆不切分。切分时机不一致会导致运维脚本难以统一处理。
2. **缺少统一的聚合方式**。日志分散在多台机器、多个目录里，排查问题时需要逐台登录、手工拼接时间线。常见做法是额外部署日志采集器（agent）把文件搬运到中心存储，但这又引入了新的组件与新的故障点。
3. **磁盘容量难以控制**。如果某个服务异常刷日志（例如循环打印错误），磁盘会在几分钟内被写满，通常的做法是再配一个 `logrotate` 之类的外部工具按策略压缩、删除旧文件——这又回到了"每个服务各自为政"的老问题。
4. **读写耦合**。日志文件同时被写入方和读取方（grep、awk、采集器）访问，轮换的瞬间容易出现"文件被删了但采集器还持有句柄"之类的经典问题。

### 2.2 syslog 服务

syslog 服务是第二种常用的日志记录方法，这个服务运行在几乎所有 Linux 服务器和 Unix 服务器的 514 号 TCP 端口和 UDP 端口上面（实际部署时，本机进程通常通过 `/dev/log` 这个 Unix 域套接字投递，速度更快且不占网络端口；远程投递则走 514 端口，UDP 是最常见的传输方式，TCP 上的 syslog 传输由后续 RFC 定义）。

syslog 接受其他程序发来的日志消息，并将这些消息路由（route）至存储在硬盘上的各个日志文件里面，除此之外，syslog 还负责旧日志的轮换和删除工作。通过配置，syslog 甚至可以将日志消息转发给其他服务来做进一步的处理。因为对指定日志的轮换和删除工作都可以交给 syslog 来完成，所以使用 syslog 服务比直接将日志写入文件要方便得多。

syslog 的核心抽象是**设施（facility）**与**优先级（priority / severity）**：

- facility 表示消息来源类别，例如 `kern`、`user`、`mail`、`daemon`、`auth`、`local0`~`local7` 等；
- severity 表示严重程度，从高到低依次是 `emerg`、`alert`、`crit`、`err`、`warning`、`notice`、`info`、`debug`。

一条日志消息因此可以被表示为 `facility.severity`（如 `local0.err`），syslog 的路由规则正是基于这种组合来决定"写到哪个文件、是否转发、是否丢弃"。这种统一的分类方式，使得不同语言、不同框架写出的程序可以用同一套规则被管理，是 syslog 相比"直接写文件"最大的价值。

## 三、替换 syslog：用 syslog-ng 取代 rsyslogd

无论读者使用上面列举的两种日志记录方法中的哪一种，都最好考虑把系统目前的 syslog 守护进程（通常是 Rsyslogd）替换成 syslog-ng。因为我经过使用并配置 Rsyslogd 和 syslog-ng 之后，发现 syslog-ng 用于管理和组织日志消息的配置语言使用起来更简单一些。

两者的定位都是"syslog 守护进程的增强实现"，差别主要在配置模型上：

- **rsyslogd** 兼容传统的 sysklogd 配置风格，同时提供 RainerScript 脚本语言，历史包袱较重，一条规则常常要写成"`$开头的指令 + 条件判断 + 动作`"的混合体。
- **syslog-ng** 采用声明式的"管道"模型，配置的基本单位是 `source`（数据来源）、`destination`（去向）、`filter`（过滤条件）与 `log`（把三者串起来的路径），结构清晰，容易阅读和维护。

一个典型的 syslog-ng 风格配置片段大致如下（具体语法以所安装的 syslog-ng 版本文档为准）：

```text
source s_local {
    unix-dgram("/dev/log");
    internal();
};

destination d_app {
    file("/var/log/app.log" perm(0640));
};

filter f_app {
    program("myapp");
};

log {
    source(s_local);
    filter(f_app);
    destination(d_app);
};
```

syslog 的转发功能可以将不同的日志分别存储到同一台服务器的多个文件里面，这对于长时间地记录日志非常有帮助（记得备份）。

也就是说，可以把所有机器的 syslog 都转发到一台"日志服务器"上，由它按 program/facility 分文件落盘并统一做轮换与删除。这样既解决了聚合问题，又把磁盘容量的压力集中到一台机器上便于监控。需要提醒的是：

- 日志服务器会成为一个关键节点，务必做冗余与备份；
- 转发链路应考虑可靠性，UDP 转发可能丢日志，对重要日志建议使用 TCP 或带重传/队列的可靠传输方案；
- 转发流量会占用网络带宽，日志量很大时要评估峰值。

## 四、Redis 在日志体系中的位置

### 4.1 Redis 自身如何记录日志

Redis 服务端自身也用同一套思路记录日志，常用配置项如下（示例为 `redis.conf` 中的写法）：

```text
# 日志级别：debug / verbose / notice / warning，默认为 notice
loglevel notice

# 日志文件路径。设为空字符串 "" 表示输出到标准输出；
# 以 daemonize 方式运行时通常需要指定一个文件路径
logfile /var/log/redis/redis.log

# 是否把日志同时交给 syslog（默认 no）
syslog-enabled no
syslog-ident redis
syslog-facility local0
```

说明：

- `loglevel` 越高越详细，`debug` 会打印大量内部细节，只适合排查问题时临时开启，长期开启既吃磁盘又影响性能。
- 当 `syslog-enabled yes` 时，Redis 的日志会被送到本机 syslog 守护进程，此时通常把 `logfile` 设为空串，避免同一份日志写两遍。
- 调整日志级别不需要重启，Redis 支持 `CONFIG SET loglevel debug` 这类运行时修改（是否允许运行时修改取决于具体版本与配置，线上操作前建议先验证）。

### 4.2 用 Redis 做日志缓冲与汇聚

除了"把日志写进文件"，Redis 还可以直接作为日志管道的一环。典型用法有三类：

1. **环形缓冲（ring buffer）**：用列表做"最近 N 条日志"的窗口，写入端 `LPUSH`，同时用 `LTRIM` 截断，读端 `LRANGE` 取最新日志。适合调试面板、"最近 1000 条错误"这类场景。
2. **生产者—消费者队列**：写入端 `RPUSH`，消费端用 `BRPOP` 阻塞弹出，由一个或多个消费者落盘、写库或做告警判断。好处是写入与处理解耦，日志处理变慢也不会反压业务进程。
3. **实时订阅**：写入端 `PUBLISH`，订阅端 `SUBSCRIBE` 实时收到日志流。适合临时开一个终端"tail -f"式的观察，以及驱动实时告警。

这三类用法的共同点是：日志先进入内存，异步再落地，从而把磁盘 IO 从业务线程上剥离出去。代价是 Redis 本身如果不持久化，进程崩溃会丢内存中的日志——所以日志链路一般要求"Redis + 落盘消费者"配合，而不是只用 Redis 存日志。

## 五、典型示例

### 5.1 环形日志窗口

```bash
# 写入一条日志到链表头部
redis-cli LPUSH logs:app:error "2026-12-14 10:00:01 order-service timeout orderId=10086"
# 只保留最近 1000 条，避免无限增长
redis-cli LTRIM logs:app:error 0 999
# 读取最近 10 条（索引 0 是最新的一条）
redis-cli LRANGE logs:app:error 0 9
```

输出说明：`LPUSH` 返回整数 `1`，表示当前列表长度；`LTRIM` 返回 `OK`；`LRANGE` 按"从新到旧"的顺序返回元素，因为每次新日志都插在表头。

生产代码里通常把 `LPUSH` 与 `LTRIM` 放进一个 pipeline（或 Lua 脚本）里一次发送，减少网络往返：

```bash
redis-cli MULTI
redis-cli LPUSH logs:app:error "..."
redis-cli LTRIM logs:app:error 0 999
redis-cli EXEC
```

更推荐的做法是在客户端使用 pipeline API 一次性发出两条命令（是否包装成事务由业务决定），而不是逐条交互。

### 5.2 消费者队列

```bash
# 生产者
redis-cli RPUSH logs:queue "2026-12-14 10:00:01 user-service login uid=42"

# 消费者（阻塞等待 0 秒表示一直等）
redis-cli BRPOP logs:queue 0
```

输出说明：`BRPOP` 返回一个二元数组，第一个元素是 key，第二个是弹出的值；超时未取到数据时返回空（nil）。

### 5.3 实时订阅

```bash
# 终端 A：订阅
redis-cli SUBSCRIBE logs:stream

# 终端 B：发布
redis-cli PUBLISH logs:stream "2026-12-14 10:00:02 pay-service ok"
```

输出说明：订阅端会先收到一条 `subscribe` 类型的确认消息（含频道名与当前订阅数），随后每条发布都会以 `message` 类型送达。注意 `SUBSCRIBE` 一旦进入订阅模式，该连接只能执行订阅相关命令，需要另开连接做普通操作。

### 5.4 把 Redis 与 syslog 串起来

常见组合是：业务进程 → 本机 syslog（syslog-ng）→ 转发到日志服务器 → 日志服务器上的消费者再把需要实时处理的部分写进 Redis 队列，供告警、统计、检索等下游程序消费。这样既保留了 syslog 落盘、轮换、转发这些成熟能力，又借助 Redis 获得了"实时、可编程"的处理能力。

## 六、常见问题与注意事项

1. **日志是有序的，但并发写入会乱序**。多进程同时写同一个 Redis 列表时，顺序取决于到达顺序；若需要严格有序，应在日志中携带时间戳与序号，下游按序重组。
2. **不要把 Redis 当成日志的最终存储**。Redis 是内存存储，容量有限、成本高，且默认的持久化策略并不保证一条日志不丢。真正的归档仍然应该落在文件、对象存储或专门的日志系统上。
3. **防止日志刷爆内存**。任何 `LPUSH`/`RPUSH` 无限增长的列表都要配 `LTRIM`、`EXPIRE` 或消费端及时清理；否则大流量下会打满 `maxmemory`，触发淘汰甚至 OOM。
4. **阻塞命令要控制范围**。`BRPOP` 会占用一个连接并阻塞，连接池中大量连接阻塞会拖垮服务；应使用独立的连接/连接池专门跑阻塞消费者。
5. **syslog 的 UDP 传输不保证可靠**。高负载或网络抖动时可能丢日志；对审计类、强一致要求的日志不要只依赖 UDP。
6. **日志分级要合理**。线上长期开 `debug` 级别会产生海量 IO，掩盖真正有用的信息。
7. **日志中不要写入敏感信息**。密码、令牌、身份证号、银行卡号等应脱敏或直接不记录，这是合规的硬要求。
8. **syslog-ng 替换需要重启守护进程**，务必在变更窗口内进行，并确认原有规则（如 `/etc/rsyslog.conf` 中的规则）都已迁移，否则会静默丢日志。

## 七、小结

- 日志是系统可观测性的基础，"写文件 + 轮转"和"syslog"是两种最常见的做法；前者简单但缺乏统一管理，后者通过 facility/severity 的统一分类与转发能力显著降低了运维成本。
- 在 syslog 的实现选择上，syslog-ng 的声明式配置语言（source/destination/filter/log）比 rsyslogd 更容易组织和维护，值得考虑替换。
- Redis 可以作为日志管道中的缓冲与分发环节：列表 + `LTRIM` 做环形窗口、`RPUSH`/`BRPOP` 做生产者—消费者队列、`PUBLISH`/`SUBSCRIBE` 做实时订阅；Redis 自身也支持把日志输出到文件或 syslog。
- 设计支持程序时的通用原则是"解耦、限流、可丢弃"：把日志、统计、通知这类旁路功能与主业务流程解耦，并明确每一环的容量上限与丢失容忍度。

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-relumin](redis-relumin.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
