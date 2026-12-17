---
title: ES设置密码
notebook: 专业技能
section: Elasticsearch
source: OneNote 本地全文索引导出
---

# ES设置密码

ES设置密码

> **一句话**：给 ES 设密码的本质是启用 X-Pack Security——7.x 手工在 `elasticsearch.yml` 打开 `xpack.security.enabled: true` 重启后用 `elasticsearch-setup-passwords` 初始化，8.x 默认开启用 `elasticsearch-reset-password` 重置；认证只是安全体系一环，必须配合 TLS、角色最小权限与防火墙白名单。

https://blog.csdn.net/m0_67392661/article/details/123891622

## 一、背景：ES 为什么需要密码

Elasticsearch 默认（尤其是 6.x/7.x 早期版本）是**无认证、无鉴权**的：只要能访问到 9200 端口，任何人都可以读、写、删除所有索引，甚至执行脚本。早期大量「ES 数据被勒索」的线上事故，根因就是把 9200 直接暴露在公网且没开认证。

因此「给 ES 设置密码」实际上是启用 X-Pack 的安全功能（Security），让 ES 对所有 REST 请求做身份认证（Authentication）与权限校验（Authorization）。

版本相关的重要前提（请以具体版本的官方文档为准）：

- **6.8 之前**：安全功能属于付费的 X-Pack（Gold/Platinum）特性。
- **6.8 / 7.x 起**：基本安全功能（认证、授权、角色、传输层加密等）随 **Basic 免费许可**提供，可以直接用。
- **8.x 起**：安全功能**默认开启**，集群启动时会自动生成密码与证书，Kibana 通过 enrollment token 接入。

### 一次带认证的请求走了哪些关卡

```mermaid
flowchart TD
    A["客户端发 REST 请求<br/>curl / Kibana / 业务代码"] --> B["网络层：9200 端口<br/>是否被防火墙放行"]
    B --> C{"是否启用 HTTP TLS?"}
    C -->|否| C1["密码明文传输<br/>仅内网可接受"]
    C -->|是| C2["xpack.security.http.ssl.enabled<br/>加密链路"]
    C1 --> D["认证 Authentication：你是谁"]
    C2 --> D
    D --> D1{"凭据来源 realm"}
    D1 -->|native| D2[".security 索引<br/>内置用户 / 自建用户"]
    D1 -->|file| D3["config/users + roles.yml<br/>elasticsearch-users 管理"]
    D1 -->|ldap / ad / saml / oidc / pki| D4["企业统一身份认证"]
    D2 --> E["授权 Authorization：你能做什么"]
    D3 --> E
    D4 --> E
    E --> E1["角色 Role → 权限<br/>集群权限 / 索引权限 / 应用权限"]
    E1 --> F{"权限够吗?"}
    F -->|够| G["执行请求并返回结果"]
    F -->|不够| H["401 未认证 / 403 权限不足"]
```

图解说明：

- 关卡顺序是「网络 → 传输加密 → 认证 → 授权」，其中**认证与授权是两件事**：401 说明你没说清你是谁，403 说明你是谁已经清楚了但没这个权限。
- 认证由 realm 决定来源：内置用户与自建用户走 native realm（存在 `.security` 索引），应急用户走 file realm（配置文件），企业场景对接 LDAP/AD/SAML/OIDC。
- 授权靠角色中转：用户 → 角色 → 权限，中间那层角色是可以复用的，所以推荐「按角色建权限、按用户绑角色」，而不是给每个用户单独堆权限。
- 最外层的防火墙与 TLS 不在 ES 内部：只开密码而不做网络限制，密码仍可能以明文在链路上被抓走。

## 二、核心概念

### 2.1 内置用户（built-in users）

启用安全功能后，ES 内置了一组系统用户，它们的密码需要由管理员首次设置：

| 用户名 | 用途 |
| --- | --- |
| `elastic` | 超级用户，拥有集群最高权限，用于日常管理与配置 |
| `kibana_system` | Kibana 访问 ES 专用（7.x 之前叫 `kibana`） |
| `logstash_system` | Logstash 写入 ES 时使用 |
| `beats_system` | Beats（Filebeat/Metricbeat 等）接入时使用 |
| `apm_system` | APM Server 接入时使用 |
| `remote_monitoring_user` | 跨集群监控（CCS/CCR 监控）使用 |

这些用户是**保留的**，不能删除，只能改密码。实际使用中建议各组件用各自的用户，而不是全都用 `elastic`——这样可以按最小权限原则配置角色，避免把超级用户密码散落到各个配置文件里。

### 2.2 认证方式（realm）

ES 的认证由「安全域（realm）」提供，常见有：

- **file realm**：用户与角色写在 `config/users`、`config/users_roles`、`config/roles.yml` 里，由 `bin/elasticsearch-users` 命令行管理。适合少量固定用户、应急登录。
- **native realm**：用户与角色存在 ES 自己的 `.security` 索引里，可用 REST API 或 Kibana 动态增删改，是最常用的一种。
- **ldap / active_directory / saml / oidc / pki**：对接企业统一身份认证。

`bin/elasticsearch-setup-passwords` 操作的是 native realm 里的内置用户；`bin/elasticsearch-users` 操作的是 file realm，两者不要混淆。

### 2.3 角色与权限

认证只解决「你是谁」，授权解决「你能做什么」。ES 的权限模型是「角色（role）→ 权限（privileges）→ 用户（user）」，一个用户可以绑定多个角色。权限细分为：

- 集群权限（cluster privileges）：如 `monitor`、`manage_security`、`snapshot`；
- 索引权限（indices privileges）：对某类索引的 `read`、`write`、`create_index`、`manage` 等；
- 应用权限（application privileges）：主要给 Kibana 功能使用。

### 用户、角色、realm 的关系

```text
两个工具管两套 realm，别混用

  bin/elasticsearch-setup-passwords  →  native realm（.security 索引）
      只作用于【内置保留用户】，且只用于首次初始化
      elastic / kibana_system / logstash_system / beats_system / apm_system ...

  bin/elasticsearch-users           →  file realm（config/users、users_roles、roles.yml）
      用于自建应急用户，改动立即生效，适合少量固定账号

用户 → 角色 → 权限 的三层结构

  ┌────────────┐   绑定   ┌──────────────┐   包含   ┌──────────────────────┐
  │ 用户 app_user│ ──────► │ 角色 article_reader│ ──────► │ 索引权限：read         │
  │ 密码 + 角色 │         │ 可被多个用户复用      │        │ 作用于 article_*      │
  └────────────┘         └──────────────┘        ├──────────────────────┤
                                                  │ 集群权限：monitor      │
                                                  │ 应用权限：Kibana 功能   │
                                                  └──────────────────────┘

推荐姿势：按"用途"建角色（只读 / 写入 / 运维），再给每个组件绑定自己的用户，
          而不是所有组件都用 elastic 超级用户
```

图解说明：

- 上半部分是最容易混淆的工具边界：`setup-passwords` 只碰内置用户且是一次性的，`elasticsearch-users` 管的是配置文件里的自建用户，两者改的是完全不同的存储。
- 下半部分是权限模型：权限不直接给用户，而是先聚合成角色、用户再绑角色——这样新增用户时只需选角色，不会出现「权限东拼西凑、无人说得清」的情况。
- 索引权限里的 `article_*` 这种模式匹配是常用技巧：按业务前缀划分索引时，一个角色就能覆盖一组索引。
- 最小权限原则的落地方式就是「每个组件一个专用用户 + 一个专用角色」：Kibana 用 `kibana_system`，Beats 用 `beats_system`，业务用自己的角色，超级用户 `elastic` 只在管理时用。

### 忘记密码时的恢复路径

```mermaid
flowchart TD
    A["elastic 密码丢失"] --> B{"还有别的超级用户吗?"}
    B -->|有| C["用另一个超级用户登录<br/>POST _security/user/elastic/_password"]
    B -->|没有| D{"ES 版本?"}
    D -->|8.x| E["bin/elasticsearch-reset-password -u elastic<br/>在集群节点本机执行"]
    D -->|7.x| F["临时关闭安全功能<br/>xpack.security.enabled: false"]
    F --> G["重启后用 elasticsearch-users 建临时超级用户<br/>或直接操作 .security 索引"]
    G --> H["重新开启安全功能并重启"]
    H --> I["用临时账号登录，重设内置用户密码"]
    C --> J["验证：curl -u elastic:新密码 /_cluster/health"]
    E --> J
    I --> J
    J --> K["把新密码存入密码管理器<br/>不要提交到 Git"]
```

图解说明：

- 第一分支是「还有别的超级用户」——这也是为什么强烈建议额外保留一个管理账号，不要全公司只有 `elastic` 一把钥匙。
- 8.x 提供了官方重置工具，比 7.x 的「关安全 → 重启 → 建临时用户」路径安全得多，也不需要让集群裸奔。
- 7.x 的兜底路径必须先备份 `.security` 索引：关闭安全功能期间集群完全无认证，这段时间越长风险越大。
- 最后一步的验证与凭据管理同样重要：重置后立刻用新密码请求一次 `_cluster/health`，确认确实生效。

## 三、7.x 版本设置密码的完整流程

### 3.1 第一步：开启安全特性

编辑 `config/elasticsearch.yml`，加入：

```yaml
# 启用 X-Pack 安全功能（认证 + 授权）
xpack.security.enabled: true
```

说明：

- 7.x 中该配置默认是 `false`，需要显式开启。
- 开启后重启集群，ES 会自动创建 `.security` 索引来存放用户与角色数据。
- 如果集群是**生产模式**（`network.host` 不是回环地址），bootstrap check 会要求传输层（transport，9300）启用 TLS，否则节点拒绝启动。单机试用时可以只监听 `127.0.0.1`（开发模式，跳过该检查），正式集群则必须配置证书：

```yaml
# 生产环境还需启用传输层加密（证书需用 elasticsearch-certutil 生成）
xpack.security.transport.ssl.enabled: true
xpack.security.transport.ssl.verification_mode: certificate
xpack.security.transport.ssl.keystore.path: elastic-certificates.p12
xpack.security.transport.ssl.truststore.path: elastic-certificates.p12
```

证书可用 `bin/elasticsearch-certutil cert --silent --pem --in` 等命令生成，具体参数与文件名请以所用版本的工具帮助为准。

### 3.2 第二步：重启并设置内置用户密码

集群启动成功后，执行：

```bash
# 方式一：自动生成随机密码（会把所有内置用户的密码打印出来，务必保存好）
./bin/elasticsearch-setup-passwords auto

# 方式二：交互式手动指定密码（会逐个提示输入，密码需满足复杂度要求）
./bin/elasticsearch-setup-passwords interactive
```

`interactive` 的交互过程大致如下：

```text
Initiating the setup of passwords for reserved users elastic,apm_system,kibana,
logstash_system,beats_system,remote_monitoring_user.
You will be prompted to enter passwords as the process progresses.
Please confirm that you would like to continue [y/N] y

Enter password for [elastic]:
Reenter password for [elastic]:
Enter password for [apm_system]:
...
```

注意事项：

- 该命令**只用于首次初始化**，所有内置用户的密码必须一次性设置完，中途失败需要重跑。
- 密码复杂度有校验（长度、大小写、数字、特殊字符），太简单的密码会被拒绝。
- `auto` 生成的密码是随机的，输出只有一次，请立刻保存到密码管理器里。
- 执行该命令的机器必须能访问 ES（默认连 `http://localhost:9200`）。

### 3.3 第三步：验证认证是否生效

```bash
# 不带凭据访问，应返回 401 Unauthorized
curl -i http://localhost:9200

# 带凭据访问，返回集群信息
curl -u elastic:<你设置的密码> http://localhost:9200
```

首次访问如果返回 401 并提示 `missing authentication credentials for REST request`，说明安全功能已生效。

也可以把凭据写进环境变量或使用 `-u user:pass` 的等价写法：

```bash
# 用环境变量避免密码出现在命令历史里
export ES_USER=elastic
export ES_PASS='your_password'
curl -u "$ES_USER:$ES_PASS" http://localhost:9200/_cluster/health?pretty
```

## 四、修改与重置密码

### 4.1 修改某个内置用户密码

方法一：再跑一次交互式命令（会重新设置**全部**内置用户密码）。

方法二（推荐，只改一个用户）：用 REST API

```bash
# 修改 elastic 用户密码
curl -X POST "http://localhost:9200/_security/user/elastic/_password" \
  -u elastic:<当前密码> \
  -H "Content-Type: application/json" \
  -d '{"password":"<新密码>"}'
```

方法三：用 `elasticsearch-users` 工具（针对 file realm 的用户，不是内置用户）：

```bash
# 列出 file realm 中的用户
./bin/elasticsearch-users list

# 修改密码
./bin/elasticsearch-users passwd <用户名>
```

### 4.2 忘记密码怎么办

如果 `elastic` 密码丢失、又没有其他超级用户可用：

- **7.x**：可以临时关闭安全功能（`xpack.security.enabled: false`），重启后用 `bin/elasticsearch-users` 创建一个临时超级用户，或直接对 `.security` 索引做操作；然后重新开启安全功能并重跑 `elasticsearch-setup-passwords`。操作前务必先备份 `.security` 索引。
- **8.x**：官方提供了 `bin/elasticsearch-reset-password` 工具，可以在本机重置内置用户密码，例如：

```bash
# 重置 elastic 用户密码（8.x，需在集群节点本机执行）
./bin/elasticsearch-reset-password -u elastic
```

也可以用 `-s`（自动生成）配合 `-b`（批处理）参数自动化。不同小版本参数可能略有差异，执行前建议先 `bin/elasticsearch-reset-password --help` 确认。

### 各组件该用哪个账号

```text
组件 → 用户 → 典型权限（最小权限原则）

  Kibana ───────► kibana_system ────► 读写 .kibana*、读取必要的集群信息
  Logstash ─────► logstash_system ──► 写入指定索引（可再细分自建角色）
  Filebeat ─────► beats_system ─────► 写入 beats 相关索引
  APM Server ───► apm_system ───────► 写入 apm-* 索引
  业务应用 ─────► 自建用户 + 自建角色 ► 只读或只写特定索引模式
  运维管理 ─────► elastic（超级用户） ► 只在管理时使用，不要散落到配置里

  密码落地位置
    ✗ 源码里硬编码      → 误提交到 Git 后必须立刻改密并清历史
    ✓ 环境变量 / 配置中心 / 密钥管理服务
    ✓ 8.x 可用 service account token（Kibana 与 Beats 接入更省事）

  别忘了的两件事
    · .security 索引要纳入 snapshot 备份，否则恢复后用户与角色全丢
    · 只开密码不够：9200 需配防火墙白名单，跨网段建议开 HTTP TLS
```

图解说明：

- 这张对照表是「最小权限」的落地清单：每个组件都有对应的专用账号，尽量不要为了省事全都用 `elastic`。
- 超级用户的正确用法是「管理时用」，而不是「配到每个组件的配置文件里」——后者会让超级用户密码散落各处，泄露面急剧扩大。
- 密码落地位置与 `.security` 索引备份这两条属于「安全运维纪律」，与技术配置同等重要，但最常被漏掉。
- 8.x 的 service account token 是比用户名密码更合适的接入方式，可关注所用版本的支持情况。

## 五、配套组件接入

### 5.1 Kibana

`config/kibana.yml`：

```yaml
# 指定连接 ES 的账号密码（7.x 用 kibana_system 用户）
elasticsearch.username: "kibana_system"
elasticsearch.password: "<kibana_system 的密码>"
```

Kibana 登录界面则使用 `elastic` 或你自己创建的业务用户登录。8.x 改为通过 enrollment token 自动写入凭据，或在 Kibana 配置中使用 service account token。

### 5.2 Logstash / Beats

Logstash 的 `elasticsearch` output：

```ruby
output {
  elasticsearch {
    hosts => ["http://localhost:9200"]
    user => "logstash_system"
    password => "<logstash_system 的密码>"
  }
}
```

Filebeat 的 `filebeat.yml`：

```yaml
output.elasticsearch:
  hosts: ["http://localhost:9200"]
  username: "beats_system"
  password: "<beats_system 的密码>"
```

### 5.3 业务代码（Java）

不要把密码硬编码在源码里，建议放配置文件或配置中心。以官方 Java API Client（8.x）为例：

```java
// 构建带认证的 RestClient
RestClient restClient = RestClient.builder(new HttpHost("localhost", 9200))
        .setHttpClientConfigCallback(httpClientBuilder ->
                httpClientBuilder.setDefaultCredentialsProvider(credentialsProvider))
        .build();
```

其中 `credentialsProvider` 由 `BasicCredentialsProvider` + `UsernamePasswordCredentials` 构成；Spring Data Elasticsearch / spring-boot-starter-data-elasticsearch 也有对应的 `spring.elasticsearch.username` / `spring.elasticsearch.password` 配置项。旧版 `TransportClient`（9300 端口）已在 7.x 废弃、8.x 移除，新项目不要使用。

### 5.4 为业务创建专用用户（最小权限）

推荐做法：建角色 → 建用户 → 绑定角色，而不是到处用 `elastic`。

```bash
# 1. 创建角色：只允许读取 article_* 索引
curl -X POST "http://localhost:9200/_security/role/article_reader" \
  -u elastic:<密码> -H "Content-Type: application/json" \
  -d '{
    "indices": [
      { "names": ["article_*"], "privileges": ["read"] }
    ]
  }'

# 2. 创建用户并绑定角色
curl -X POST "http://localhost:9200/_security/user/app_user" \
  -u elastic:<密码> -H "Content-Type: application/json" \
  -d '{
    "password": "<业务用户密码>",
    "roles": ["article_reader"],
    "full_name": "业务只读用户"
  }'
```

## 六、常见问题与注意事项

1. **改了 `elasticsearch.yml` 忘了重启**：安全功能不生效，仍能匿名访问。
2. **生产模式启动失败**：多节点 + 绑定非回环地址时，未启用 transport TLS 会触发 bootstrap check 失败。生产环境请配置证书，不要用「绑定 localhost」来绕过。
3. **`elasticsearch-setup-passwords` 报错连不上**：检查集群是否已启动、端口是否正确、是否有代理拦截。
4. **重复执行报「already set」**：该命令用于一次性初始化；之后再执行可能被拒绝或提示密码已设置，改用 `_security/user/<name>/_password` API 单独修改。
5. **密码里含特殊字符**：在 `curl -u user:pass` 中若密码含 `@`、`:`、`$` 等字符，容易被 shell 或 URL 解析破坏，建议用引号包裹或改用环境变量、`--netrc` 方式。
6. **不要把密码提交到 Git**：密码属于凭据，应放配置中心、密钥管理服务或环境变量；误提交后要立刻改密并清理历史。
7. **`.security` 索引要备份**：`snapshot` 备份时如果排除了 `.security`，恢复后用户与角色会丢失。
8. **不要只依赖密码**：还需要配合防火墙/安全组限制 9200 的来源网段，必要时启用 HTTPS（`xpack.security.http.ssl.enabled: true`），否则密码会以明文在网络上传输。
9. **版本差异**：7.x 与 8.x 的工具链、默认行为差别很大（8.x 默认开启安全、默认启用 TLS、引入 enrollment token 与 service account）。具体参数请以实际版本的官方文档为准。

## 七、小结

给 ES 设置密码的本质是启用 X-Pack Security：7.x 需要手工在 `elasticsearch.yml` 里打开 `xpack.security.enabled: true`，重启后用 `bin/elasticsearch-setup-passwords` 初始化内置用户密码，之后用 `curl -u user:pass` 或 REST API 管理；8.x 则默认开启，用 `bin/elasticsearch-reset-password` 重置。生产环境还必须配合 transport TLS、HTTPS、角色最小权限和防火墙白名单——认证只是安全体系的一环，不应单独依赖。

## 相关笔记

- [elasticsearch 环境安装(linux)](elasticsearch-install-linux.md)
- [es对比关系型数据库](es-vs-rdbms.md)
- [启动报错](startup-error.md)
- [mongodb-介绍](../web-service-notes/mongodb-introduction.md)
- [mongodb-安装](../web-service-notes/mongodb-install.md)
