---
title: Docker仓库操作
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker仓库操作

> **一句话**：仓库操作只有三步——`docker tag` 改名（不复制数据）、`docker login` 认证、`docker push` 只传远端缺失的层；镜像名里的主机部分决定推到哪，tag 只是可变指针，层是内容寻址的。

Docker仓库操作

## 一、背景与是什么

镜像仓库（Registry）是 Docker 生态里存放镜像的中心节点。`docker pull` 从仓库取镜像，`docker push` 往仓库放镜像，两者都依赖「镜像名」这一套命名规则来定位目标。

完整的镜像名（image reference）结构是：

```text
[registry-host[:port]/][namespace/]repository[:tag][@sha256:digest]
```

四个部分各司其职：

| 部分 | 含义 | 省略时的默认值 |
| --- | --- | --- |
| `registry-host[:port]` | 仓库主机名或 IP 加端口 | `docker.io`（Docker Hub） |
| `namespace` | 命名空间，Hub 上就是用户名或组织名；自建仓库里常用作项目名 | 官方镜像时为 `library` |
| `repository` | 镜像名 | 必填 |
| `tag` | 标签，指向某个具体版本 | `latest` |

关键点：**主机名里出现「点」或「冒号」才会被当成仓库地址**，否则一律视为 Docker Hub。所以 `redis:latest` 实际展开是 `docker.io/library/redis:latest`；而 `docker.insecure.registry:55000/redis:latest` 因为带了冒号端口，Docker 会把它当作一个自建仓库的主机。

Docker 是怎么判断「这一段是不是仓库地址」的：

```mermaid
flowchart TD
    A[输入镜像名，如 redis:latest] --> B{第一段含 . 或 :<br/>或等于 localhost?}
    B -->|是| C[第一段 = registry-host<br/>其余按 namespace/repo:tag 解析]
    B -->|否| D[整串补全为<br/>docker.io/... ]
    D --> E{含 / 吗?}
    E -->|含，如 myuser/app| F[docker.io/myuser/app<br/>第一段是 namespace]
    E -->|不含，如 redis| G[docker.io/library/redis<br/>官方镜像补 library]
    C --> H{tag 省略?}
    G --> H
    F --> H
    H -->|是| I[补 latest]
    H -->|否| J[按给定 tag]
    I --> K{带 @sha256:... ?}
    J --> K
    K -->|是| L[按摘要定位，忽略 tag 的可变性]
    K -->|否| M[按名字 + tag 定位]
```

图解说明：

- 判断「是不是仓库地址」只看第一段里有没有 `.` 或 `:`（`localhost` 是特例），这是最容易踩坑的一条隐式规则。
- `redis:latest` 展开成 `docker.io/library/redis:latest`；写 `myuser/app` 则展开成 `docker.io/myuser/app`，两者权限要求完全不同。
- 省略 tag 时补的是 `latest`，而 `latest` 只是**默认名字**，不含任何「最新」语义。
- 加了 `@sha256:` 之后，引用就变成不可变的，tag 指向被改动也不影响你拉到的内容。

这套规则直接决定了两条命令的用途：本地镜像想推到另一个仓库，必须先「打标签」把它的名字改成目标仓库的完整引用，推送时 Docker 才会认得该往哪发。

## 二、核心概念与原理

### 1. 标签（Tag）是引用，不是副本

`docker tag` 做的事情非常轻：它在本地创建一个指向同一个镜像 ID 的新名字，**不复制任何层数据**。用 `docker images` 能看到多个名字对应同一个 IMAGE ID：

```bash
docker images
```

```text
REPOSITORY                                   TAG       IMAGE ID       CREATED       SIZE
redis                                        latest    0f1e6a1c8f2a   2 weeks ago   41.8MB
docker.insecure.registry:55000/redis          latest    0f1e6a1c8f2a   2 weeks ago   41.8MB
```

如果那个目标名字已经存在，`docker tag` 会直接覆盖它，不会报错。

```text
多个 tag → 同一个镜像 ID → 同一堆只读层（docker tag 不复制任何层数据）

  本地镜像表（docker images）
  ┌───────────────────────────────────────┬─────────┬──────────────┐
  │ REPOSITORY                            │ TAG     │ IMAGE ID     │
  ├───────────────────────────────────────┼─────────┼──────────────┤
  │ redis                                 │ latest  │ 0f1e6a1c8f2a │
  │ docker.insecure.registry:55000/redis   │ latest  │ 0f1e6a1c8f2a │  ← 同一个 ID
  │ registry.example.com:5000/team/redis  │ v1      │ 0f1e6a1c8f2a │  ← 同一个 ID
  └───────────────────────────────────────┴─────────┴──────┬───────┘
                                                          │
                                                          ▼
                                            镜像 ID 0f1e6a1c8f2a
                                            ┌─────────────────────┐
                                            │ manifest（清单）     │
                                            │  - config blob      │
                                            │  - layer 5f70bf18   │
                                            │  - layer b5d0a2e2   │
                                            └──────────┬──────────┘
                                                       │
                        ┌──────────────────────────────┼──────────────────────────────┐
                        ▼                              ▼                              ▼
                 layer b5d0a2e2d3a1             layer 5f70bf18a086              config blob
                 sha256 = 内容摘要              sha256 = 内容摘要              sha256 = 内容摘要
                 （基础层，Hub 上已有）         （本次新增层）               （镜像配置）

  推送时：HEAD 逐层询问远端 → 远端已有的层回「Layer already exists」→ 只传缺失的层
```

图解说明：

- `docker tag` 只是往本地镜像表里加一行指向同一个 IMAGE ID 的记录，**零数据拷贝**，所以打多少个 tag 都不占空间。
- 层的 ID 就是内容的 SHA256，因此内容相同就必然同 ID，这是「远端已有就不重传」能成立的前提。
- 推送是**按层增量**的：同一 base 镜像的多个业务镜像第二次推送几乎瞬间完成，因为基础层远端早就有了。
- 也正因为层按内容寻址，删掉一个 tag 不会释放任何层数据——层还被别的 manifest 引用着。

### 2. 镜像层与推送的增量特性

镜像由若干只读层（layer）堆叠而成，每层是一份内容寻址的 tar 包，ID 就是内容的 SHA256 摘要。Registry 的存储也是按层组织的，这意味着推送时**只会传输远端没有的那些层**。

- 同一个 base 镜像（`FROM ubuntu:22.04`）的多个镜像第二次推送几乎瞬间完成，因为基础层远端已有。
- 大体积层（模型权重、数据文件）首次推送很慢，且容易中途断开，可以配合 `docker push --retry`（新版本支持）或重试，Docker 会跳过已存在的层继续传。

推送的典型输出对应这个过程：

```text
The push refers to repository [docker.insecure.registry:55000/redis]
5f70bf18a086: Pushed
b5d0a2e2d3a1: Layer already exists
latest: digest: sha256:3b1e... size: 1582
```

`Layer already exists` 就是增量生效的证据；最后一行返回的 `digest` 是远端确认的清单摘要，可用 `docker inspect` 或 `docker manifest inspect` 核对。

### 3. Registry API 与 Docker 的交互

推送走的是 Registry HTTP API V2：Docker 先尝试 `GET /v2/` 探测是否支持 V2 协议并完成认证，再 `HEAD /v2/<name>/blobs/<digest>` 逐层询问远端是否已有该层，缺失的层用 `POST` 拿上传地址后 `PUT` 上传，最后 `PUT /v2/<name>/manifests/<tag>` 提交清单（manifest）。理解这一点有助于排查「认证通过但某层 404」之类的怪问题——那通常说明远端已有同名层摘要不匹配或分片上传被中断。

```mermaid
sequenceDiagram
    participant D as Docker CLI / dockerd
    participant R as Registry (API V2)
    Note over D,R: ---------- push ----------
    D->>R: GET /v2/  （探测协议版本）
    R-->>D: 401 Unauthorized + WWW-Authenticate
    D->>R: 凭据换 token / 直接 Basic 认证
    R-->>D: 200 OK
    D->>R: HEAD /v2/team/app/blobs/sha256:b5d0...
    R-->>D: 200 已存在 → Layer already exists
    D->>R: HEAD /v2/team/app/blobs/sha256:5f70...
    R-->>D: 404 不存在
    D->>R: POST /v2/team/app/blobs/uploads/ （申请上传会话）
    R-->>D: 202 + Location
    D->>R: PUT <Location> （上传层数据）
    R-->>D: 201 Created
    D->>R: PUT /v2/team/app/manifests/1.2.0 （提交清单）
    R-->>D: 201 + Docker-Content-Digest
    Note over D,R: ---------- pull ----------
    D->>R: GET /v2/team/app/manifests/1.2.0
    R-->>D: manifest（含各层 digest）
    D->>D: 对比本地已有层，只下载缺失的层
    D->>R: GET /v2/team/app/blobs/sha256:5f70...
    R-->>D: 层数据
```

图解说明：

- 推送是「**先问后传**」：每层先 `HEAD` 问远端有没有，404 才走 `POST` + `PUT` 上传，这就是增量同步的机制来源。
- manifest 最后提交，且返回值带 `Docker-Content-Digest`——**只有 manifest 提交成功，这个 tag 才算真正生效**，之前传的层只是「无主 blob」。
- 拉取是「先取清单、再按需取层」：manifest 里写着各层摘要，Docker 比对本地已有层后只下载缺的。
- 理解这个顺序能解释一类怪问题：认证通过了、层也传完了，但 manifest 提交失败时，仓库里会有层却没有 tag。

## 三、详细用法

### 1. 打标签

原笔记记录的命令：

```bash
docker tag redis:latest docker.insecure.registry:55000/redis:latest
```

参数形式是 `docker tag <源引用> <目标引用>`。源可以是任何本地存在的名字（tag 或 ID），目标是带仓库地址的完整名字。常见变体：

```bash
# 加版本号
docker tag myapp:latest registry.example.com:5000/team/myapp:1.2.0

# 源用镜像 ID（ID 可写前几位，只要唯一）
docker tag 0f1e6a1c8f2a registry.example.com:5000/team/myapp:v1

# 同时打多个标签：一个镜像可拥有任意多个 tag
docker tag myapp:1.2.0 registry.example.com:5000/team/myapp:latest
```

打标签不带 tag 时默认补 `latest`。注意 `latest` 没有任何「最新」的语义，它只是一个普通的默认名字，**是否真的最新完全取决于你有没有手动打上它**。生产环境建议永远用不可变标签（版本号或 git commit 短哈希），不要让部署依赖 `latest`。

### 2. 推送

原笔记记录的命令：

```bash
docker push localhost:5000/game2048
```

推送时必须使用**带仓库地址的完整名字**，`docker push redis:latest` 会被当成往 Docker Hub 推而失败（除非你已登录 Hub 且有对应命名空间权限）。显式指定 tag 更稳妥：

```bash
docker push registry.example.com:5000/team/myapp:1.2.0
# 一次推所有 tag
docker push -a registry.example.com:5000/team/myapp
```

推送前先确认目标名字存在：

```bash
docker images registry.example.com:5000/team/myapp
```

如果推到了错误的名字，先删掉那个标签再重打：

```bash
docker rmi registry.example.com:5000/team/myapp:typo
```

### 3. 拉取与删除

配套的另一半操作：

```bash
docker pull docker.insecure.registry:55000/redis:latest
docker pull registry.example.com:5000/team/myapp:1.2.0

# 按摘要拉取，保证内容完全一致（tag 可能被重新指向）
docker pull myapp@sha256:3b1e...

# 查看远端某个仓库有哪些 tag
docker manifest inspect -v registry.example.com:5000/team/myapp

# 删除远端镜像（需要 registry 开启删除功能）
docker rmi docker.insecure.registry:55000/redis:latest
```

Registry 默认**不允许删除**，需要启动时设置 `REGISTRY_STORAGE_DELETE_ENABLED=true`（Docker Registry 2.x 环境变量名，以具体版本为准），再通过 API 删除清单：

```bash
# 取 digest
curl -sI -H "Accept: application/vnd.docker.distribution.manifest.v2+json" \
  http://localhost:5000/v2/game2048/manifests/latest | grep -i Docker-Content-Digest
# 按 digest 删除
curl -X DELETE http://localhost:5000/v2/game2048/manifests/sha256:<digest>
# 回收磁盘
docker exec registry registry garbage-collect /etc/docker/registry/config.yml
```

### 4. 登录与认证

自建私有仓库需要先登录：

```bash
docker login docker.insecure.registry:55000
docker login -u myuser -p 'mypass' registry.example.com:5000     # 命令行带密码会进历史，不推荐
cat ~/mypass | docker login -u myuser --password-stdin registry.example.com:5000   # 推荐写法
```

凭据默认保存在 `~/.docker/config.json`。`docker logout <registry>` 可以清除。

### 5. 自建 Registry 的 HTTPS 与 insecure 问题

`docker.insecure.registry:55000` 这个主机名里的 `insecure` 暗示了这是一台通过 HTTP 提供服务、不带可信证书的仓库。Docker 默认**拒绝**通过明文 HTTP 访问非 localhost 的仓库，会报：

```text
Error response from daemon: Get "https://docker.insecure.registry:55000/v2/":
http: server gave HTTP response to HTTPS client
```

`localhost` 和 `127.0.0.1` 是例外，默认允许明文，所以 `docker push localhost:5000/game2048` 才能直接工作。访问其他主机时要么给它配证书，要么把它声明为不安全仓库。

**推荐做法（配证书）**：用自有域名加 Let's Encrypt 证书反代到 registry 的 5000 端口，Docker 就不需要任何额外配置。

**临时做法（insecure registry）**：编辑 `/etc/docker/daemon.json`（注意 JSON 语法，且此文件可能因包管理器配置而存在）：

```json
{
  "insecure-registries": ["docker.insecure.registry:55000"]
}
```

改完**必须重启 daemon** 才生效：

```bash
sudo systemctl restart docker
# 验证配置已生效
docker info | grep -A3 "Insecure Registries"
```

用 `dockerd --insecure-registry=docker.insecure.registry:55000` 命令行参数也可以，效果相同。生产环境不要长期使用 insecure 模式，因为流量未加密且无法校验服务端身份，镜像内容可能被篡改。

### 6. 快速搭一个本地 Registry

```bash
docker run -d --restart=always --name registry \
  -p 5000:5000 \
  -v /opt/registry/data:/var/lib/registry \
  registry:2
```

`/var/lib/registry` 是默认存储位置，挂出来才能持久化。要加认证可以挂载 `auth/` 目录并用 `htpasswd` 生成用户文件，配置通过环境变量或挂载 `config.yml` 提供，具体字段名以所用 registry 版本文档为准。

## 四、典型示例：完整推拉流程

把上面的命令串成一次「本地镜像 → 私有仓库 → 另一台机器」的全流程。

```bash
# ---------- 机器 A：制作并推送 ----------
# 1) 从 Hub 拉一个现成镜像
$ docker pull redis:latest
7d3e2c...: Pull complete
Status: Downloaded newer image for redis:latest

# 2) 打标签成目标仓库的完整引用
$ docker tag redis:latest docker.insecure.registry:55000/redis:latest

# 3) 确认标签已生成，两个名字同一个 IMAGE ID
$ docker images | grep redis
redis                                 latest   0f1e6a1c8f2a   2 weeks ago   41.8MB
docker.insecure.registry:55000/redis   latest   0f1e6a1c8f2a   2 weeks ago   41.8MB

# 4) 登录私有仓库
$ docker login docker.insecure.registry:55000
Username: deploy
Password:
Login Succeeded

# 5) 推送（注意用带地址的完整名字）
$ docker push docker.insecure.registry:55000/redis:latest
The push refers to repository [docker.insecure.registry:55000/redis]
5f70bf18a086: Pushed
b5d0a2e2d3a1: Layer already exists
latest: digest: sha256:3b1e... size: 1582

# ---------- 机器 B：拉取并运行 ----------
$ docker pull docker.insecure.registry:55000/redis:latest
$ docker run -d --name myredis -p 6379:6379 docker.insecure.registry:55000/redis:latest
```

本地直接推 localhost 的最小例子（原笔记里的第二条命令）：

```bash
$ docker tag game2048:latest localhost:5000/game2048
$ docker push localhost:5000/game2048
The push refers to repository [localhost:5000/game2048]
6f8c1a...: Pushed
latest: digest: sha256:9c4a... size: 1201
```

**输出说明**：

- `The push refers to repository [...]`：确认推送目标是哪个仓库。如果这里显示的是 `docker.io/library/...`，说明标签没打对。
- 每行一个层 ID 加 `Pushed` / `Layer already exists` / `Preparing` / `Waiting`：`Preparing` 是等待上传会话，`Waiting` 是等待前一层传完（Docker 默认串行推送层）。
- 最后的 `digest` 与 `size` 是清单摘要与清单大小，可用来在另一端校验一致性。

## 五、常见问题与注意事项

报错归类速查：

```mermaid
flowchart TD
    A[push / pull 失败] --> B{报错文本关键词?}
    B -->|denied: requested access<br/>to the resource is denied| C[认证 / 权限 / namespace 写错]
    C --> C1[cat ~/.docker/config.json 核对 registry 地址]
    C --> C2[注意 localhost:5000 与 127.0.0.1:5000 是两个仓库]
    B -->|http: server gave HTTP response<br/>to HTTPS client| D[insecure registry 问题]
    D --> D1[配证书，或写 insecure-registries 后重启 daemon]
    B -->|manifest invalid / unknown| E[清单格式不兼容]
    E --> E1[升级客户端 / 开启旧格式兼容选项]
    B -->|413 Request Entity Too Large| F[前面有 nginx 反代]
    F --> F1[调大 client_max_body_size 与读超时]
    B -->|推送卡住不动| G[层太大 / 磁盘满 / _uploads 堆积]
    G --> G1[查磁盘使用率与 _uploads 目录大小]
    B -->|push 成功但 pull 找不到| H[名字逐字符不一致]
    H --> H1[curl /v2/_catalog 与 tags/list 核对]
```

图解说明：

- 每条报错都指向一个固定的原因类别，先按关键词分流，能省掉大量猜测。
- `denied` 与 `HTTPS client` 两类占实际问题的绝大多数，且都跟「名字写对没有」直接相关。
- 「推送卡住」最容易被误判为网络问题，实际常常是磁盘满——Registry 写满时报错并不友好。
- `push` 成功但 `pull` 找不到，几乎总是名字（含端口、tag）没对齐，用 API 直接查最可靠。

**1. `denied: requested access to the resource is denied`**

三种可能：没登录、登录的账号对该命名空间无写权限、镜像名里的 namespace 写错。检查 `docker login` 状态用 `cat ~/.docker/config.json`，注意凭据里存的 registry 地址必须与推送名字里的主机**完全一致**（`localhost:5000` 与 `127.0.0.1:5000` 被视为两个不同的仓库）。

**2. `http: server gave HTTP response to HTTPS client`**

见上文 insecure registry 部分：配证书，或把地址加入 `insecure-registries` 并重启 daemon。

**3. `manifest invalid` / `manifest unknown`**

常见于推送一个用旧版 Docker 构建、或用了被服务端关闭的特性（如 manifest list / 某些压缩格式）的镜像。升级客户端，或在 daemon 配置里开启对旧版清单格式的兼容选项（以具体版本为准）。

**4. 推送卡在某一层不动 / 中断**

层数据量大时很常见。确认磁盘空间与网络；重试时 Docker 会跳过已完成的层。若 registry 前面有 nginx 反代，注意 `client_max_body_size`（默认 1MB）会把大层请求挡掉，报成 `413 Request Entity Too Large`，需要调大并保证反向代理的读超时足够长。

**5. 推上去了但 `docker pull` 找不到**

`push` 和 `pull` 的名字必须逐字符一致，包括端口和 tag。`docker images` 里看得到不等于仓库里有；用 `curl http://<registry>/v2/_catalog` 列出仓库、`curl http://<registry>/v2/<name>/tags/list` 列出标签来核对。

**6. 仓库磁盘只增不减**

删除操作默认关闭，且删了清单后 blob 还在，要跑 `garbage-collect` 才真正回收。生产环境建议配置定期清理策略与监控。

**7. 端口号不要省**

`docker.insecure.registry:55000/redis` 与 `docker.insecure.registry/redis` 是两个不同的仓库。Docker 把后者解析到默认的 HTTPS 443 端口。

**8. 标签覆盖是静默的**

对同一个 tag 重新 push 会直接覆盖远端指向。任何依赖固定 tag 的部署都可能被「悄悄换内容」，这是用 digest 或不可变 tag 的根本原因。

## 六、延伸：存储、签名与多仓库协同

### 1. 仓库端的存储与垃圾回收

理解仓库的存储模型，有助于解释前面所有现象。Registry 在磁盘上的数据分两类：

- **blob**：按摘要存放的层数据与配置文件，路径形如 `docker/registry/v2/blobs/sha256/ab/abcd.../data`。目录按摘要前两位做一级散列，避免单目录文件过多。
- **manifest 与 tag 链接**：`docker/registry/v2/repositories/<名字>/_manifests/tags/<tag>/current/link` 只是一个指向某个摘要的小文件。

```text
Registry 磁盘布局（关键部分）

  /var/lib/registry/
  └── docker/registry/v2/
      ├── blobs/sha256/                     ← 层与配置，按摘要前两位散列
      │   ├── ab/
      │   │   └── abcd1234.../data          ← 一个 blob = 一份层内容
      │   └── 5f/
      │       └── 5f70bf18a086.../data
      ├── repositories/
      │   └── team/app/
      │       ├── _layers/sha256/.../link   ← 「这个仓库引用了哪些层」
      │       └── _manifests/
      │           ├── revisions/sha256/.../link
      │           └── tags/1.2.0/
      │               ├── current/link      ← tag 只是一个指向摘要的小文件
      │               └── index/link
      └── _uploads/                         ← 分块上传的临时分片，中断会堆积

  删 tag  = 删掉 tags/1.2.0/current/link 这一个小文件
            → blob 仍被 _layers 引用，磁盘不降
  跑 GC   = 扫描所有 manifest 引用，删除「没被任何 manifest 引用」的 blob
```

图解说明：

- `blobs/` 按摘要前两位分目录，是为了避免单个目录下文件过多导致文件系统性能劣化。
- tag 在磁盘上**只是一个 link 小文件**，指向某个 manifest 摘要——所以 tag 可以被静默覆盖，代价极低。
- 删 tag 不等于删数据：blob 仍被 `_layers` 引用，必须再跑垃圾回收才真正释放空间。
- `_uploads/` 是监控盲区：中断的分片占空间却对外不可见，磁盘写满时推送表现为「卡住」而不是明确报错。

由此可以推导出几个结论：

- **不同镜像共享同一基础层时，仓库里只存一份**。这就是为什么推一个「换了上层业务代码」的镜像往往只需几秒。
- **删除 tag 只是删掉了那个链接文件**，blob 仍在磁盘上，所以仓库体积不会立刻下降。必须再执行垃圾回收才会真正清理，而且只有**没有被任何 manifest 引用的 blob** 才会被删掉。
- **垃圾回收不能在线上安全地随意执行**。早期版本要求 registry 处于只读模式（read-only）才能跑 GC，否则可能在扫描与删除之间出现竞态，把刚上传但尚未被引用到的层误删。新版本提供了 `-m` 之类的选项来规避（以具体版本为准），执行前应先阅读对应版本说明。
- **上传中断会留下临时分片**。Registry 支持分块上传（chunked upload），中断的分片会堆积在 `_uploads` 目录下，占用空间却不对外可见，需要靠定期清理策略回收。

因此运维一个私有仓库时，监控三件事：磁盘使用率、`_uploads` 目录大小、请求失败率。磁盘写满后所有推送都会失败，而且报错往往表现为「推送卡住」而不是明确提示空间不足，排查时容易走偏。

### 2. 标签、摘要与「不可变引用」

tag 是可变指针这一事实，是生产环境里很多「明明部署的是 1.2.0，行为却变了」事故的根源。不可变引用有三种常见做法：

- **用摘要部署**：在编排文件里写 `myapp@sha256:...`。摘要由内容决定，内容不变摘要就不变，是真正意义上的不可变。缺点是可读性差，升级要改一长串哈希。
- **用不可变 tag 规则**：约定「同一个 tag 一旦推送就不许覆盖」，在仓库侧或 CI 侧加校验拦截重复推送。
- **用 `latest` + 摘要双写**：日常用 `latest` 便于开发，正式发布时额外打一个版本 tag 并在部署清单里锁定摘要。

查看一个 tag 当前指向的摘要：

```bash
docker manifest inspect myapp:1.2.0 | grep -i digest
docker inspect --format '{{index .RepoDigests 0}}' myapp:1.2.0
```

第二条约定的 `RepoDigests` 是本地记录的「这个名字是从哪个摘要拉来的」，在没有推送过的镜像上可能为空。

### 3. 内容信任与签名

镜像从仓库拉到本地运行，等于执行了别人提供的代码。供应链安全上有一层可选的保障：**内容信任（Content Trust）**，通过签名验证「这个 tag 是谁推的、内容是否与签名时一致」。开启后，未签名的镜像会被拒绝拉取。

```bash
export DOCKER_CONTENT_TRUST=1
docker pull registry.example.com:5000/team/myapp:1.2.0
docker push registry.example.com:5000/team/myapp:1.2.0    # 首次会提示设置签名密钥口令
```

基本流程是：推送时用本地私钥对「tag + 摘要」生成签名并上传到仓库的 `trust` 命名空间；拉取时 Docker 取回签名与公钥，核对 tag 对应的摘要是否与签名一致、签名者是否在信任列表里。首次与某个仓库交互时会要求确认其根公钥的指纹，这一步应当与仓库管理员通过带外渠道核对。

代价是流程变重（密钥管理、口令、轮换），并且需要仓库端支持。是否启用取决于环境的安全要求；无论是否启用，**最基本的防线仍然是控制谁能向仓库写入、以及不在生产环境依赖 `latest`**。

### 4. 多仓库之间的同步与迁移

实际环境里经常有多个仓库：开发用一套、测试一套、生产一套，甚至跨机房或跨云。常见做法有三种：

**方法一：pull-tag-push 脚本**。最简单也最可控，直接复用本文的三条命令：

```bash
#!/usr/bin/env bash
set -euo pipefail

SRC_REG="registry-dev.example.com:5000"
DST_REG="registry-prod.example.com:5000"
IMAGES=("team/myapp:1.2.0" "team/migrate:1.0.0")

for img in "${IMAGES[@]}"; do
  echo "==> 同步 $img"
  docker pull  "${SRC_REG}/${img}"
  docker tag   "${SRC_REG}/${img}" "${DST_REG}/${img}"
  docker push  "${DST_REG}/${img}"
  # 校验两端摘要一致
  src=$(docker manifest inspect "${SRC_REG}/${img}" | grep -m1 -o 'sha256:[0-9a-f]*')
  dst=$(docker manifest inspect "${DST_REG}/${img}" | grep -m1 -o 'sha256:[0-9a-f]*')
  [[ "$src" == "$dst" ]] && echo "    摘要一致: $src" || { echo "    摘要不一致!"; exit 1; }
done
```

注意 `docker manifest inspect` 访问远端时**不会自动使用 `docker login` 的凭据**，遇到私有仓库可能需要额外处理认证；不同版本行为有差异，以具体版本为准。稳妥起见，校验也可以改在两台机器上分别执行 `docker pull` 后比对 IMAGE ID。

```mermaid
flowchart TD
    A[需要在两个仓库之间搬镜像] --> B{网络是否互通?}
    B -->|完全隔离| C[方法三: docker save / load<br/>离线 tar 搬运]
    B -->|互通| D{规模与频率?}
    D -->|一次性 / 少量 / 要完全可控| E[方法一: pull - tag - push 脚本]
    D -->|大规模 / 持续同步| F{仓库产品是否自带复制?}
    F -->|Harbor 等内置| G[方法二: 仓库侧复制规则]
    F -->|裸 Registry| E
    E --> E1[逐个镜像 pull 源 tag]
    E1 --> E2[docker tag 改成目标仓库完整引用]
    E2 --> E3[docker push 只传目标缺失的层]
    E3 --> E4[比对两端 digest 一致性]
    C --> C1[体积大 / 每次人工搬运 / 只适合一次性交付]
    G --> G1[无需中转机器<br/>但排查依赖具体产品]
```

图解说明：

- 三种方法的选择依据只有两条：**网络是否互通**和**同步规模/频率**，先问这两点再选方案。
- 方法一（pull-tag-push）复用本文三条命令，最可控，代价是要有一台能同时访问两端的中转机器。
- 无论用哪种方法，**比对两端 digest** 都是必要步骤，否则可能因为 tag 被覆盖而搬过去一个内容不同的镜像。
- 离线 tar 搬运在网络隔离环境是唯一选择，但体积大且无法自动化，只适合一次性交付。

**方法二：仓库复制功能**。部分仓库实现自带复制 / 同步机制（Docker Registry 的镜像同步功能需要额外组件，Harbor 等商业/开源方案内置复制规则）。这种方式在仓库服务端完成，不需要中转机器，适合大规模、跨网络的持续同步，但配置与故障排查依赖具体产品。

**方法三：离线 tar 搬运**。在网络完全隔离的环境里，只能用 `docker save` 导出、`docker load` 导入。缺点是每次都要人工搬运，且 tar 体积大。适合一次性交付，不适合持续集成。

### 5. 命名规范建议

仓库里的命名一旦混乱，后期治理成本极高。建议约定：

- **命名空间对应团队或项目**：`team-myapp/myapp`，避免全局平铺导致权限无法按团队划分。
- **tag 用不可变版本**：`语义化版本 + 构建号`，如 `1.2.0-b7`，需要时再加 `git` 短哈希。
- **不要把环境名放进 tag**：`myapp:dev` / `myapp:prod` 这种约定会让人误以为镜像与环境绑定，实际同一镜像应能跑在所有环境，环境差异交给配置。
- **latest 只作别名**：把 `latest` 理解为「指向最近一次构建的指针」，部署清单里不要引用它。

## 七、小结

仓库操作的核心只有三句话：

```bash
docker tag <源> <目标仓库完整引用>   # 改名，不复制数据
docker login <registry>              # 认证
docker push <目标仓库完整引用[:tag]>  # 只传远端缺失的层
```

要记住的原理是：**镜像名里的主机部分决定推到哪，tag 只是可变的指针，层是内容寻址且增量同步的**。抓住这三点，`denied`、`insecure`、`manifest` 这几类报错都能快速定位。

## 相关笔记

- [docker run转 docker-compose](docker-run-to-docker-compose.md)
- [docker 基础概念](docker-basic-concepts.md)
- [docker 安装(linux)](docker-install-linux.md)
- [docker 执行容器内命令](docker-exec-in-container.md)
- [docker 装 sonar](docker-install-sonar.md)
