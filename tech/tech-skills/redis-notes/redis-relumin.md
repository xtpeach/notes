---
title: redis<relumin>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<relumin>

> **一句话**：Relumin 是面向 Redis Cluster 的**运维管理台**（不是通用 GUI 客户端），强项是拓扑可视化 + 把 `redis-cli --cluster` 的多步操作包成界面流程；但项目已基本停更，应把它当「可选的可视化补充」，基线能力仍放在 `redis-cli --cluster` + Prometheus 上。

## 1. 背景与是什么

**Relumin**（REdis cLUster adMIN tool）是一个开源的 **Redis Cluster 运维管理工具**——注意它不是通用意义上的 Redis GUI 客户端（那种工具主要用来浏览键值、执行命令），而是面向**集群拓扑与运维动作**的管理台。

它诞生时的痛点很明确：

- 早期的 Redis 管理工具大多只支持单机，不支持 Redis Cluster；
- 集群的**状态与拓扑**（谁和谁在同一个分片、哪个槽由谁负责、主从关系是否健康）很难靠 `CLUSTER INFO`/`CLUSTER NODES` 的文本输出来直观理解；
- 集群的扩容、重新分片（resharding）、故障转移（failover）等操作步骤繁琐，容易出错。

作者希望提供类似 Riak Control 或 Cassandra 的 DataStax OpsCenter 那样的可视化视图：能看拓扑、能做集群操作、能看指标曲线、能在异常时告警。项目最初托管在 GitHub 上（原始仓库 `makky3939/relumin`，作者 be-hase，之后也有 `BlueseaFinTech/relumin` 这样的 fork）。

> 重要前提：Relumin 是一个**较早期、已基本停止维护**的项目，代码量不大（约百余次提交）。它可能不支持较新的 Redis 版本与较新的集群特性（如 Redis 7 的部分 cluster 能力）。因此本篇以“了解该工具能做什么、如何部署、适合什么场景”为目的，具体命令、配置项和版本兼容性请**以实际使用的仓库 README 与 release 说明为准**。

## 2. 核心概念与定位

### 2.1 它解决的是哪一层的问题

把常见的 Redis 周边工具按职责分层，可以更清楚地定位 Relumin：

| 层次 | 典型工具 | 关注点 |
| --- | --- | --- |
| 数据浏览 / 调试 | Redis Insight、Another Redis Desktop Manager、Tiny RDM、redis-cli | 看键值、跑命令、执行慢查询分析 |
| 集群拓扑与运维 | **Relumin**、Redis Cluster 自带的 `redis-cli --cluster` | 节点上下线、重新分片、主从切换、拓扑可视化 |
| 指标监控与告警 | Prometheus + redis_exporter、Grafana、云厂商监控 | QPS、内存、连接数、延迟趋势 |
| 部署与编排 | Kubernetes Operator、Ansible、Terraform | 实例生命周期管理 |

Relumin 落在第二层，同时附带一个“轻量级监控 + 阈值告警”的能力——它从 Redis 的 `INFO` 命令采集节点指标并画成图表，还支持按阈值触发告警邮件。这意味着它在小型团队里可以“一个人干两件事”，但也意味着它不适合替代专业的监控体系。

```text
Redis 周边工具的四层分工（Relumin 在第二层）

  ┌─ 数据浏览 / 调试 ────────────────────────────────┐
  │  Redis Insight / ARDM / Tiny RDM / redis-cli     │  看键值、跑命令
  └──────────────────────────────────────────────────┘
  ┌─ 集群拓扑与运维  ◄── Relumin 在这一层 ───────────┐
  │  Relumin / redis-cli --cluster                   │  加节点、重新分片、故障转移
  └──────────────────────────────────────────────────┘
  ┌─ 指标监控与告警 ────────────────────────────────┐
  │  Prometheus + redis_exporter / Grafana / 云监控   │  趋势、告警、SLA
  └──────────────────────────────────────────────────┘
  ┌─ 部署与编排 ────────────────────────────────────┐
  │  Kubernetes Operator / Ansible / Terraform       │  实例生命周期
  └──────────────────────────────────────────────────┘

  Relumin 额外跨到了第三层的一部分（INFO 指标 + 阈值邮件）
  → 小团队省一套系统；大团队应关掉它的告警，避免与 Prometheus 重复
```

图解说明：

- 四层的边界由「操作的副作用大小」决定：越往上越只读、越往下越能改动线上状态。
- Relumin 跨越了第二、三层，因此要明确它在这两层各自承担什么：拓扑与运维动作用它，告警与长期指标交给 Prometheus。
- 判断某个工具该用哪个，本质是问「我要做的是查看、运维、监控还是部署」，而不是「哪个工具功能多」。

### 2.2 关键特性

根据项目公开说明，Relumin 的核心能力包括：

- **集群可视化（cluster visualization）**：把 Redis Cluster 的节点、分片、槽分布、主从关系以图形方式展示出来，取代手读 `CLUSTER NODES`。
- **集群操作（cluster operations）**：添加节点、重新分片、删除节点、配置复制、故障转移等常见运维动作。
- **指标图表（metrics charts）**：节点指标以图表形式展示，数据来源是 Redis 的 `INFO` 命令。
- **告警（alerting）**：阈值可以自由配置，触发后通过 SMTP 发送邮件通知。
- **慢日志采集（slow log）**：部分 fork（如 BlueseaFinTech 的版本）增加了慢日志收集能力。
- **外部转发**：可选把指标转发给 Fluentd。

它自身**需要一个独立的、非集群的 Redis 实例**来存放自己的元数据与采集到的指标（配置里用 `redis.prefixKey` 指定键前缀，默认 `_relumin`）。这是这类管理工具的常见做法：管理面与数据面分离，避免管理工具把被管理的集群弄脏或拖垮。

## 3. 部署与配置

### 3.1 运行环境要求

1. **Java 8**（项目说明中测试环境为 Oracle JDK）；
2. 一个**独立运行（非 cluster 模式）的 Redis 实例**，用于存储 Relumin 自身的元数据与指标；
3. 一个可执行 JAR 包（从项目 releases 页面下载）。

### 3.2 启动方式

典型启动命令：

```bash
java -Dconfig=/path/relumin.yml -jar relumin-0.0.1.jar
```

`-Dconfig` 指定 YAML 配置文件路径；JAR 的版本号随下载的 release 变化。

### 3.3 配置文件要点（relumin.yml）

配置项的名称与默认值以项目 README 为准，下面是公开文档中出现的典型项及其含义：

```yaml
server:
  port: 8080                 # Web UI 端口
  monitorPort: 20080         # 监控/健康检查端口

redis:
  prefixKey: _relumin        # 自身数据在元数据 Redis 中的键前缀

auth:
  enabled: true              # 是否开启登录鉴权
  allowAnonymous: false      # 是否允许匿名访问

notice:
  mail:                      # 告警邮件（SMTP）相关配置

scheduler:
  refreshClustersIntervalMillis: 120000       # 集群拓扑刷新周期（约 2 分钟）
  collectStaticsInfoIntervalMillis: 120000    # 指标采集周期（约 2 分钟）
```

几个实操建议：

- **鉴权一定要开**：`auth.enabled=true` 且 `allowAnonymous=false`。管理台能执行加节点、重新分片这类高危操作，裸奔在网络上等于把集群控制权交出去。
- **端口要限制访问**：`server.port`（Web UI）与 `server.monitorPort` 只对运维网段开放，或放在反向代理之后。
- **元数据 Redis 要独立且持久化**：不要复用被管理的集群实例；建议开启 RDB/AOF 并做备份，否则监控历史数据会丢。
- **采集周期按需调整**：默认 120000ms（2 分钟）适合趋势观察；要做秒级异常发现，得降低周期，但会增加对被监控节点的 `INFO` 调用压力。
- **SMTP 配置**中的账号密码属于凭据，应当用环境变量或密钥管理注入，不要硬编码进配置文件并提交到仓库。

## 4. 典型使用流程

一个比较务实的使用路径是：

1. **接入集群**：在 Web UI 中登记一个 Redis Cluster（通常需要至少一个种子节点地址，以及访问密码）；Relumin 通过 `CLUSTER NODES`/`CLUSTER INFO` 拉取拓扑。
2. **观察拓扑**：确认分片数量、每个分片的主从分布、槽覆盖是否完整（16384 个槽是否全覆盖），以及是否存在 `fail` 状态的节点。
3. **查看指标**：看各节点的内存占用、连接数、命中率、命令统计等曲线，判断是否有倾斜（某些分片负载远高于其他分片）。
4. **执行运维动作**：例如扩容时添加节点、触发重新分片把槽迁移到新节点；缩容时迁移槽并删除节点；主节点异常时触发故障转移。
5. **配置告警**：对关键指标（内存使用率、连接数、复制延迟、节点失联）设置阈值，绑定 SMTP 通知。
6. **复核**：任何运维动作后重新查看拓扑与指标，确认集群回到期望状态。

```mermaid
flowchart TD
    A["登记集群：种子节点地址 + 密码"] --> B["拉取 CLUSTER NODES / CLUSTER INFO"]
    B --> C{"拓扑健康吗?"}
    C -->|"16384 槽未全覆盖 / 有 fail 节点"| D["先处理故障，不做变更"]
    C -->|正常| E["看指标：内存、连接数、命中率、命令统计"]
    E --> F{"有倾斜吗?"}
    F -->|某分片负载远高| G["评估重新分片或扩容"]
    F -->|均衡| H["配置告警阈值 + SMTP"]
    G --> I["执行运维动作<br/>加节点 → 迁移槽 → 删除节点 / 故障转移"]
    I --> J["复核：重新看拓扑与指标"]
    J --> K{"回到期望状态?"}
    K -->|否| D
    K -->|是| H
    H --> L["进入常态观察（默认 2 分钟刷新）"]
    D --> E
```

图解说明：

- 流程的顺序是刻意的：**先看状态、再动结构**；在有 `fail` 节点或槽未全覆盖时做变更，等于在故障上叠加故障。
- 「复核」不是可选步骤：任何涉及数据搬迁的动作（重新分片、删节点）结束后，都必须重新确认槽覆盖与主从关系。
- 常态下它只做观察；变更动作的频率应该很低，因此不要为了「用上工具」而频繁触发运维动作。

```bash
# 运维动作前后常用 redis-cli 自查（与 Relumin 展示的信息对应）
redis-cli -h 127.0.0.1 -p 7000 CLUSTER INFO
redis-cli -h 127.0.0.1 -p 7000 CLUSTER NODES
redis-cli -h 127.0.0.1 -p 7000 INFO replication
redis-cli -h 127.0.0.1 -p 7000 INFO memory
```

> 提醒：涉及数据搬迁的运维动作（重新分片、删除节点）有风险，应先在测试集群演练，并确认有备份和回滚方案；执行期间避免客户端大规模写入。

### 3.4 部署形态建议

单机部署时最稳妥的形态是“**只监听内网 + 反向代理 + 进程守护**”：

- 用 systemd / supervisor 守护 `java -jar` 进程，配置 `Restart=always` 与日志轮转，避免进程被 OOM killer 杀掉后无人知晓；
- 在前面放一层 Nginx，只允许运维网段访问，并强制 HTTPS：

```nginx
server {
    listen 443 ssl;
    server_name relumin.internal.example.com;

    # 仅允许运维网段
    allow 10.0.0.0/24;
    deny all;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

- JVM 参数按需设置堆大小（`-Xms`/`-Xmx`），因为它要缓存若干集群的拓扑与指标，节点数多时内存占用会上升；
- 元数据 Redis 与 Relumin 部署在同一台机器时，要注意两者不要互相抢资源，也不要与被管理的业务集群共用宿主机。

```mermaid
flowchart TD
    O["运维人员浏览器"] --> N["Nginx 反向代理<br/>443 + HTTPS + 网段白名单"]
    N --> J["Relumin 进程<br/>java -Dconfig=relumin.yml -jar relumin.jar"]
    J -->|Web UI :8080| N
    J -->|健康检查 :20080| M["监控探针"]
    J -->|"CLUSTER NODES / CLUSTER INFO<br/>INFO memory / replication"| C1["被管集群 节点 1（主）"]
    J --> C2["被管集群 节点 2（主）"]
    J --> C3["被管集群 节点 3（从）"]
    J -->|"存储拓扑与指标历史<br/>前缀 _relumin"| MD["元数据 Redis<br/>单机、非集群、独立持久化"]
    J -->|"阈值触发"| S["SMTP 邮件"]
    MD -.->|"挂掉只影响管理面<br/>不影响业务集群"| C1
```

图解说明：

- 管理面与数据面必须分离：Relumin 自己用的元数据 Redis（键前缀 `_relumin`）**不能**是被管集群里的实例，否则管理工具会与业务抢内存、且自身故障可能连带影响业务。
- 它对被管集群的访问全部是命令式的（`CLUSTER NODES`/`CLUSTER INFO`/`INFO`），采集周期调短会直接放大对每个节点的命令压力。
- 暴露面有三处需要收敛：Web UI 端口、监控端口、SMTP 凭据；前两者只对运维网段开放，后者用环境变量或密钥管理注入。

```text
故障影响范围（谁挂了会影响谁）

  Relumin 进程挂
    → 管理台不可用，拓扑/指标看不到
    → 业务集群不受影响（它只是读 INFO + 发运维命令）
    → 已有运维动作中断，需用 redis-cli --cluster 接手

  元数据 Redis 挂
    → Relumin 丢历史指标与登记的集群信息
    → 业务集群不受影响
    → 恢复方式：重启元数据实例（有 RDB/AOF 则历史还在）

  被管集群某节点挂
    → 拓扑图上显示 fail，指标缺失
    → 这是业务故障，Relumin 只是把它显示出来

  结论：Relumin 是「观察者 + 操作发起者」，它自身不是业务链路的依赖
```

图解说明：

- 这张图是判断「能不能引入 Relumin」的关键：它的任何故障都不会影响业务，因此风险主要在**误操作**而不是**可用性**。
- 真正的风险来自它能发起的高危动作（加节点、重新分片、删除节点），所以鉴权、网络隔离与操作审计比高可用更重要。
- 也正因如此，变更的最佳实践是「命令行执行 + 工具观察」：动作留痕在命令历史里，工具只负责复核结果。

## 5. 与官方集群运维命令的对照

Relumin 的每个运维动作都有对应的官方命令。熟悉这层映射关系非常重要：一方面可以在工具不可用时用命令行兜底，另一方面可以用它来复核工具到底做了什么。

| 运维动作 | 官方命令（示例） | 说明 |
| --- | --- | --- |
| 查看集群状态 | `redis-cli CLUSTER INFO`、`CLUSTER NODES` | 判断槽是否全覆盖、是否有 `fail` 节点 |
| 创建集群 | `redis-cli --cluster create host:port … --cluster-replicas 1` | 一次性建好主从结构 |
| 添加节点 | `redis-cli --cluster add-node new_host:port existing_host:port` | 加入后需迁移槽才开始承接数据 |
| 重新分片 | `redis-cli --cluster reshard host:port` | 交互式指定迁移的槽数量与目标节点 |
| 删除节点 | `redis-cli --cluster del-node host:port node_id` | 必须先迁空该节点的槽 |
| 检查集群 | `redis-cli --cluster check host:port` | 输出槽覆盖、复制关系是否异常 |
| 故障转移 | `CLUSTER FAILOVER`（在从节点执行） | 让从节点接管主节点角色 |
| 节点指标 | `INFO`、`INFO replication`、`INFO memory` | Relumin 的指标图表即来源于此 |

可以看到，Relumin 的价值不是“提供了官方没有的能力”，而是**把这些命令的结果可视化，并把多步操作包装成界面流程**。因此在评估它是否可用时，最实用的办法是：先用命令行完成一次完整的“加节点 → 迁移槽 → 观察指标”演练，再看工具界面上的拓扑与数字是否与命令输出一致。

```text
重新分片（resharding）到底在做什么

  迁移前：节点 A 负责 5461 个槽，节点 B 5461，节点 C 5462
     A[0-5460]      B[5461-10922]     C[10923-16383]

  迁移中：把 A 的部分槽搬到新节点 D（槽 = 键的归属单位）
     A[0-5460]  ──►  逐槽迁移  ──►  D[若干槽]
       │                              │
       │  每个槽：① 置为 MIGRATING
       │            ② 把该槽的键逐个搬到 D（原子搬移）
       │            ③ 置为 IMPORTING → 完成后置为 NODE
       │            ④ 更新槽归属表，其他节点按新表路由

  迁移后：A 少了 N 个槽，D 多了 N 个槽，总数仍是 16384
     A[0-?]         B[5461-10922]     C[10923-16383]     D[?]

  风险点：迁移期间被迁槽的键仍在服务读写，客户端会收到 ASK 重定向；
         期间避免大规模写入，否则迁移耗时与冲突都会上升。
```

图解说明：

- 槽是 Redis Cluster 的**最小迁移单位**：16384 个槽整体迁移，键不需要逐个跨节点搬运逻辑判断。
- 「加节点」本身不承接数据，必须再执行重新分片把槽迁过去，新节点才开始真正负载——这一点最容易在工具界面上被误解。
- 「删节点」反过来：必须先把该节点的槽全部迁空，否则 `del-node` 会拒绝执行；所以删除的耗时取决于要迁走多少槽。

## 6. 选型评估清单

在决定是否引入 Relumin 之前，可以按下面的清单逐条评估：

1. **Redis 版本**：集群的 Redis 版本是否在该工具支持的范围内？如果是 6/7，请重点验证拓扑解析与指标字段。
2. **集群规模**：节点数是几个还是上百个？工具的拓扑图与刷新周期（默认 2 分钟）在大规模集群下是否仍然够用。
3. **是否已有监控**：如果已有 Prometheus + Grafana，就只需它的拓扑与运维能力，告警功能可以关掉，避免重复告警。
4. **权限模型**：它的鉴权是否满足团队要求（账号体系、是否有操作审计）。无法审计的高危操作要谨慎开放。
5. **维护能力**：团队是否有人愿意维护这个 JAR 的升级与问题修复？项目已较少更新，一旦与新版 Redis 不兼容就需要自己改。
6. **备选路径**：是否已具备 `redis-cli --cluster` 脚本化的应急流程？工具不可用时能否在 10 分钟内恢复运维能力。

如果以上任一条回答是否定的，更稳妥的路线是：以官方 `redis-cli --cluster` + Prometheus 体系为基线，把 Relumin 当作“锦上添花”的只读可视化工具来试用。

```mermaid
flowchart TD
    A["考虑引入 Relumin"] --> B{"Redis 版本在支持范围内?"}
    B -->|"不确定"| C["先在测试集群验证<br/>拓扑解析与 CLUSTER NODES 是否一致"]
    B -->|否| D["放弃，或只用只读视图"]
    C --> E{"已有 Prometheus + Grafana?"}
    E -->|有| F["只用它的拓扑与运维能力<br/>关掉告警，避免重复"]
    E -->|没有| G["可以顺带用它的指标与邮件告警<br/>但要知道指标只来自 INFO"]
    F --> H{"鉴权与审计满足要求?"}
    G --> H
    H -->|否| I["只开放只读账号<br/>写操作留在命令行"]
    H -->|是| J{"团队有人能维护这个 JAR?"}
    J -->|否| I
    J -->|是| K{"有脚本化的应急流程吗?<br/>redis-cli --cluster"]
    K -->|否| L["先补齐命令行基线能力<br/>再引入工具"]
    K -->|是| M["引入：命令行执行变更 + 工具观察复核"]
    D --> N["改用替代方案<br/>Redis Insight / ARDM / Tiny RDM"]
    I --> N
    L --> N
```

图解说明：

- 这棵决策树的每一个分支都在回答同一个问题：**工具不可用时，我还有没有别的路？** 答案是否定的，就不该把变更入口押在它上面。
- 无论走哪条分支，`redis-cli --cluster` 脚本化的应急流程都是前置条件——工具只是加速，不是依赖。
- 最保守也最常见的落地方式是「命令行执行变更 + 工具观察复核」，既拿到可视化收益，又保留了可追溯的命令历史。

## 7. 常见问题与注意事项

1. **版本兼容性**：Relumin 停更较久，对 Redis 5/6/7 的集群命令与新增字段可能不兼容。使用前先在测试环境验证它读取的拓扑与 `redis-cli CLUSTER NODES` 是否一致。
2. **安全风险**：管理台具备破坏性操作权限，必须开启鉴权、限制网络暴露、使用强密码，并定期审计谁有账号。
3. **元数据 Redis 依赖**：它自己的数据存在一个单机 Redis 上，这个实例挂掉会影响 Relumin 的正常工作，但**不会**影响被管理的业务集群。
4. **指标来源单一**：指标主要来自 `INFO`，粒度与覆盖面不如专业监控（缺少慢日志、客户端侧延迟、命令级 P99 等）；生产上建议用 Prometheus + redis_exporter 做主监控，Relumin 只作为拓扑与运维入口。
5. **不要用它替代自动化编排**：集群的日常扩缩容更适合走 Kubernetes Operator 或 IaC 脚本，可重复、可审计；Relumin 更适合应急与人工排障。
6. **fork 差异**：不同 fork 特性不同（例如慢日志采集只在部分 fork 中存在），从 release 下载时要确认是哪个仓库、哪个版本。
7. **长期维护性**：如果团队没有维护能力，建议只做只读用途（看拓扑、看指标），把写操作留在官方 `redis-cli --cluster` 或自动化脚本上，降低工具停更带来的风险。
8. **不要用它做变更的唯一入口**：运维动作应留下可追溯的记录（工单、变更单、命令历史）。界面操作往往缺少审计日志，出问题时难以复盘，因此涉及数据搬迁的动作建议“命令行执行 + 工具观察”。
9. **指标采集会加重被监控节点负担**：刷新周期调得过短会让管理节点频繁向每个节点发 `INFO`，在超大集群或高负载实例上应保持默认或更长的周期。
10. **与云托管 Redis 的兼容性**：如果集群是云厂商托管版（ACL、TLS、代理地址等），工具可能因认证方式或命令白名单不同而无法正常采集，评估时要一并验证。

## 8. 替代方案

如果 Relumin 不满足需求（尤其是版本过新、需要更强功能时），可以考虑：

- **Redis Insight**：官方 GUI/开发工具，跨平台，功能较全，适合日常数据浏览与调试；
- **Another Redis Desktop Manager（ARDM）**：开源，支持单机/哨兵/集群；
- **Tiny RDM**：轻量、界面现代的开源客户端；
- **redis-cli --cluster**（官方）：`redis-cli --cluster create/info/check/rebalance` 等子命令覆盖了绝大部分集群运维动作，脚本化最稳；
- **Prometheus + redis_exporter + Grafana**：指标监控与告警的标准组合；
- **Redis Sentinel / Redis Cluster 自带的故障转移**：不需要外部工具即可完成高可用。

## 9. 小结

- Relumin 是**面向 Redis Cluster 的运维管理工具**，强项是拓扑可视化、集群运维动作、基于 `INFO` 的指标图表与阈值邮件告警；
- 部署三要素：Java 8、独立（单机）元数据 Redis、YAML 配置文件，通过 `java -Dconfig=... -jar relumin-xxx.jar` 启动；
- 它是一个**已少维护**的项目，选型时要评估版本兼容性与长期维护风险，优先把 Prometheus 体系和 `redis-cli --cluster` 作为基线能力，Relumin 作为可选的可视化补充。

具体配置项、命令与版本支持情况，请始终以实际使用的仓库 README 和 release 说明为准。

## 相关笔记

- [redis-redis 命令](redis-commands.md)
- [redis-redis 的 lua 脚本编程](redis-lua-scripting.md)
- [redis-介绍](redis-introduction.md)
- [redis-使用 redis 构建 web 应用](redis-build-web-app.md)
- [redis-使用 redis 构建应用程序组件](redis-build-app-components.md)
