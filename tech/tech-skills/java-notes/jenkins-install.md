---
title: Jenkins<安装>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Jenkins<安装>

> **一句话**：Jenkins 是一个 Java Web 应用，装它只要「拿到 WAR 或软件包 → 启动 → 用 `initialAdminPassword` 解锁 → 装插件建管理员」四步，真正要长期关心的是 `JENKINS_HOME` 这个唯一数据目录。

## 1. 背景与前置条件

Jenkins 是目前最主流的开源持续集成／持续交付（CI/CD）服务器，源自 Hudson 项目，以「插件生态」著称。理解它的安装方式，本质上是理解三件事：

- **运行载体**：Jenkins 本身是一个 Java Web 应用，交付形态有 `jenkins.war`、系统软件包（apt／yum／rpm／msi）、以及容器镜像。
- **配置目录**：`JENKINS_HOME`，默认是 `~/.jenkins`（Linux／macOS）或 `%USERPROFILE%\.jenkins`（Windows）。所有任务配置、构建产物索引、插件、凭据、密钥都放在这里，**备份 Jenkins 就是备份这个目录**。
- **插件中心**：首次启动会从 Update Center 拉取插件索引，插件安装能力是 Jenkins 的核心价值。

前置条件：

- 一台可长期运行的机器，磁盘建议充足（构建产物、日志、workspace 都会持续增长）。
- 已安装与所用 Jenkins 版本匹配的 JDK。Jenkins 对 JDK 版本要求随发行版变化，较新的 LTS 版本要求 Java 17 或 21。**以具体版本的官方说明为准**，不要凭经验装 JDK 8。
- 具备管理员权限（安装系统服务、开放端口时需要）。
- 网络可访问 Jenkins Update Center（否则插件安装会失败，详见第 6 节）。

```mermaid
flowchart TD
    J[Jenkins 本体<br/>几乎不含功能] --> W[jenkins.war]
    J --> P[系统软件包<br/>apt / yum / rpm / msi]
    J --> D[容器镜像]
    W --> W1[丢进 Tomcat webapps]
    W --> W2[java -jar 直接启动]
    P --> P1[自动建 jenkins 用户<br/>注册 systemd 服务]
    D --> D1[挂载 JENKINS_HOME 持久化]
    W1 --> H[JENKINS_HOME<br/>~/.jenkins]
    W2 --> H
    P1 --> H2[JENKINS_HOME<br/>/var/lib/jenkins]
    D1 --> H
    H --> PL[插件中心 Update Center<br/>Git / Pipeline / 凭据 / 通知]
```

图解说明：

- 三种交付形态（WAR / 软件包 / 镜像）**只是启动方式不同**，底下跑的是同一份 Jenkins，配置与数据都落在 `JENKINS_HOME`。
- 换启动方式不会自动迁移数据：Tomcat 部署时数据仍在 `~/.jenkins`，删掉 `webapps/jenkins/` 不会清空 Jenkins。
- 插件是功能来源，所以「插件能否下载」直接决定装完之后能不能用，比安装本身更容易卡住。

## 2. 下载 jenkins.war 包

下载地址：https://jenkins.io/download/

在该页面可以选择长期支持版（LTS，Long-Term Support）或每周发布版（Weekly）。**生产环境一律选 LTS**，稳定性远好于 Weekly。

原笔记采用的方式是 **Tomcat 部署**：将下载好的 `jenkins.war` 放进 `tomcat/webapps` 目录下，并启动 Tomcat。

```bash
# 假设 Tomcat 安装在 /opt/tomcat
cp jenkins.war /opt/tomcat/webapps/
/opt/tomcat/bin/startup.sh

# 查看启动日志，确认部署成功
tail -f /opt/tomcat/logs/catalina.out
```

要点说明：

- Tomcat 会把 `jenkins.war` 自动解压成 `webapps/jenkins/` 目录，**应用上下文路径（context path）等于 WAR 包名**，所以访问地址是 `http://localhost:8080/jenkins/`（注意结尾斜杠），而不是 `http://localhost:8080/`。
- 端口由 Tomcat 的 `server.xml` 决定（默认 8080），与 Jenkins 自身无关。
- Jenkins 官方文档通常更推荐用「直接运行 WAR」或「系统软件包」的方式启动，Tomcat 部署属于可用但非首选的方案。**具体建议以所用版本的官方文档为准。**
- Tomcat 部署时 `JENKINS_HOME` 依然是 `~/.jenkins`（或由环境变量 `JENKINS_HOME` 指定），并不会自动变成 `webapps/jenkins`。这个细节在清理 Tomcat 目录时很容易踩坑——删掉解压目录不会清空 Jenkins 数据。

### 2.1 替代方案一：直接运行 WAR

不依赖 Tomcat，最简单也最适合快速验证：

```bash
# 前台运行，指定端口
java -jar jenkins.war --httpPort=8080

# 指定上下文路径，使访问地址变成 http://localhost:8080/jenkins/
java -jar jenkins.war --httpPort=8080 --prefix=/jenkins

# 指定 JENKINS_HOME
export JENKINS_HOME=/data/jenkins_home
java -jar jenkins.war --httpPort=8080

# 后台运行（简单场景，输出重定向）
nohup java -jar jenkins.war --httpPort=8080 > jenkins.log 2>&1 &
```

后台运行只是临时手段，生产环境应交给 `systemd` 托管，以便开机自启、崩溃重启、统一管理日志。

### 2.2 替代方案二：系统软件包

安装包方式会自动创建 `jenkins` 用户、注册 `systemd` 服务、把 `JENKINS_HOME` 放到 `/var/lib/jenkins`，是最适合生产环境的方式。不同发行版的仓库配置命令不同，请以 Jenkins 官方下载页给出的对应系统的命令为准。安装后的常见操作：

```bash
# 修改端口等配置后重启
sudo systemctl daemon-reload
sudo systemctl restart jenkins

# 开机自启
sudo systemctl enable jenkins

# 查看运行状态与日志
sudo systemctl status jenkins
sudo journalctl -u jenkins -f
```

```mermaid
flowchart TD
    A[下载 jenkins.war LTS] --> B{怎么启动?}
    B -->|Tomcat| C[cp 到 webapps<br/>startup.sh]
    B -->|直接运行| D[java -jar jenkins.war --httpPort=8080]
    B -->|软件包| E[systemd 托管]
    C --> F[首次启动慢<br/>解压 WAR + 拉 Update Center 索引]
    D --> F
    E --> F
    F --> G[访问 /jenkins/ 出现 Unlock Jenkins]
    G --> H[cat secrets/initialAdminPassword]
    H --> I{插件能下载吗?}
    I -->|能| J[Install suggested plugins]
    I -->|不能| K[Skip Plugin Installations<br/>之后离线上传 .hpi]
    J --> L[创建第一个管理员用户]
    K --> L
    L --> M[配置实例 URL]
    M --> N[Start using Jenkins]
```

图解说明：

- 分叉点只有两个：**启动方式**（决定端口和访问路径）与**插件是否可下载**（决定走在线还是离线安装）。
- 「首次启动很慢」是正常现象，卡在解压 WAR 与拉取 Update Center 索引，不是死机。
- 跳过插件安装只是权宜之计：进入系统后仍需在 Manage Plugins 里补装，否则新建 Pipeline 任务会因依赖缺失而报错。

## 3. 初始化配置

登入 `http://localhost:8080/jenkins`，进入 Jenkins 初始化页面。**第一次启动时间可能有点长，耐心等待**——Jenkins 需要解压 WAR、初始化插件目录、加载 Update Center 索引，机器较慢时可能耗时数分钟。

进入成功后会看到「解锁 Jenkins」（Unlock Jenkins）画面，按提示路径打开密码文件，输入密码。**密码存放位置会在页面提示**（例如 `/root/.jenkins/secrets/initialAdminPassword`）。

```bash
# Linux / macOS
cat /root/.jenkins/secrets/initialAdminPassword
# 普通用户通常是
cat ~/.jenkins/secrets/initialAdminPassword

# Windows PowerShell
type $env:USERPROFILE\.jenkins\secrets\initialAdminPassword
```

该文件在首次启动时自动生成，内容是一段 32 位十六进制字符串。用 root 以外的用户运行时，路径中的 `root` 要换成对应用户名；若设置了 `JENKINS_HOME`，路径前缀随之变化。**注意这个文件权限通常为 600，只有属主可读**，用普通用户 `cat` 报 Permission denied 时需要 `sudo`。

```text
初始密码藏在哪儿（路径由 JENKINS_HOME 决定）

  未设置环境变量            设置了 JENKINS_HOME=/data/jenkins_home
  ─────────────────         ────────────────────────────────
  ~/.jenkins/               /data/jenkins_home/
    └── secrets/              └── secrets/
          └── initialAdminPassword     └── initialAdminPassword

  Linux  : cat ~/.jenkins/secrets/initialAdminPassword
  root   : cat /root/.jenkins/secrets/initialAdminPassword
  Windows: type %USERPROFILE%\.jenkins\secrets\initialAdminPassword

  权限 600 → 普通用户 cat 报 Permission denied，需要 sudo
  Tomcat 部署不会改变这个位置（不是 webapps/jenkins/）
```

图解说明：

- 密码文件永远在 `JENKINS_HOME/secrets/` 下，换启动方式、换 Tomcat 都不影响它的位置。
- 页面提示的路径与 `JENKINS_HOME` 一致；如果找不到文件，先确认自己是不是用错了用户（root 与普通用户的家目录不同）。
- 该文件权限通常为 600，属主之外不可读；用错用户时不是「文件不存在」而是 Permission denied。

## 4. 安装插件

解锁后又是一长段时间等待，此后可能出现如下图所示界面：

> 「无法下载 Jenkins 插件，可能是因为防火墙导致」

插件安装对 Jenkins 非常重要——Jenkins 本体几乎不含功能，Git、Pipeline、凭据、邮件、制品上传等能力都靠插件实现。如果确实无法翻墙或企业内网限制了出站流量，则可选择 **Skip Plugin Installations（跳过插件安装）** 先进入系统，之后再通过离线方式补装插件。进入以下页面，设置登陆用户。

界面上的三个选项含义如下：

| 选项 | 含义 | 适用场景 |
| --- | --- | --- |
| Install suggested plugins | 安装官方推荐的一批常用插件 | 新手、想快速开箱即用 |
| Select plugins to install | 手动勾选要装的插件 | 有明确插件清单 |
| Skip Plugin Installations | 不装任何插件，仅创建管理员 | 内网离线环境、稍后手动补装 |

跳过插件后，Jenkins 会直接进入「创建第一个管理员用户」页面。

## 5. 设置管理员与完成安装

**创建第一个管理员用户**：填写用户名、密码、全名、邮箱。强烈建议不要继续使用初始密码，而是创建一个长期使用的管理员账号并妥善保存。

随后进入「实例配置」（Configure URL），填写 Jenkins 的对外访问地址（如 `http://jenkins.internal.example.com:8080/`）。这个地址会写进邮件通知、构建链接等地方，**必须与使用者实际访问的地址一致**，否则通知里的链接会打不开。

点击「开始使用 Jenkins」（Start using Jenkins）后进入主界面，安装流程到此结束。

常见的后续初始化动作：

- **修改初始管理员密码**（若保留了 `admin` 账号）。
- **配置 JDK、Maven、Gradle、Node 等工具路径**：Manage Jenkins → Tools（或 Global Tool Configuration），名称随版本略有差异。
- **配置凭据**：Manage Jenkins → Credentials，用于 Git 私钥、部署账号等，避免把密码写进流水线脚本。
- **配置邮件／IM 通知**。
- **配置用户权限**：Manage Jenkins → Security（或 Configure Global Security），启用基于矩阵的授权策略，避免所有人都是管理员。

## 6. 常见问题与注意事项

### 6.1 插件下载失败

现象：初始化时提示无法下载插件，或 Manage Plugins 页面一直转圈、报 `Connection refused`／`Read timed out`／SSL 握手失败。

排查方向：

1. **确认网络与 DNS**：`curl -I https://updates.jenkins.io/update-center.json` 看是否能通。
2. **配置 HTTP 代理**：Manage Jenkins → Manage Plugins → Advanced 页面中通常有 HTTP Proxy Configuration，填入代理地址与账号密码。不同版本该项名称与位置可能不同，**以具体版本界面为准**。
3. **更换 Update Center 地址**：Manage Jenkins → Manage Plugins → Advanced 中的 Update Site 字段可改为镜像地址。国内不少高校与云厂商镜像站（如清华 TUNA、华为云等）都提供 Jenkins 的 `update-center.json` 镜像，**具体地址请以各镜像站的官方页面为准**，不要照抄网上的旧地址。改完后点「Submit」再点「Check now」刷新索引。
4. **离线安装插件**：在可联网机器上从插件页面下载 `.hpi` 文件（注意还要下载其依赖插件），然后在 Manage Plugins → Advanced 中通过「Deploy Plugin」（上传插件）功能上传。**依赖关系需要自行补齐**，否则插件会启动失败。
5. **完全跳过向导**：启动参数加 `-Djenkins.install.runSetupWizard=false` 可以跳过初始化向导直接进入系统。该参数名与行为随版本变化，**以具体版本为准**，生产环境慎用。

```mermaid
flowchart TD
    A[插件下载失败 / 列表一直转圈] --> B{curl -I https://updates.jenkins.io/<br/>update-center.json 通吗?}
    B -->|不通| C[网络或 DNS 问题<br/>先解决出站访问]
    B -->|通| D{是否需要代理?}
    C --> D
    D -->|是| E[Manage Plugins → Advanced<br/>配置 HTTP Proxy]
    D -->|否| F{默认 Update Center 慢或被拦?}
    E --> F
    F -->|是| G[改 Update Site 为镜像地址<br/>Submit → Check now]
    F -->|否| H[看具体报错<br/>Connection refused / Read timed out / SSL]
    G --> I{刷新后插件列表出来了吗?}
    H --> I
    I -->|是| J[正常安装]
    I -->|否| K[内网离线：下载 .hpi 及依赖<br/>Advanced → Deploy Plugin]
```

图解说明：

- 排查顺序是「先网络、再代理、再换源、最后离线」，不要一上来就改镜像地址。
- 换 Update Site 后必须点「Submit」再点「Check now」，只保存不刷新索引，列表依然是旧的。
- 离线上传 `.hpi` 时**依赖插件要自己补齐**，漏依赖会导致插件安装成功但启动失败。

### 6.2 端口与防火墙

- Tomcat 部署时端口在 `server.xml`；WAR 直启时用 `--httpPort`。
- 云服务器上需要在安全组放行对应端口；`firewalld`／`ufw` 也可能拦截。
- Jenkins 建议只在内网暴露，并通过 Nginx 反向代理提供 HTTPS 与统一域名。**不要把 8080 端口直接暴露到公网**——Jenkins 历史上出过多个远程代码执行漏洞，公网裸奔风险极高。

### 6.3 JENKINS_HOME 相关

- 目录中 `jobs/`（任务配置与构建记录）、`plugins/`、`secrets/`、`credentials.xml`、`config.xml`、`users/` 是关键内容。
- `secrets/` 与 `credentials.xml` 包含加密凭据，**备份与迁移时必须一并处理**，且泄露后应视为凭据泄漏。
- 磁盘持续增长的元凶通常是 `jobs/<任务>/builds/` 下的构建记录与产物，可在任务配置中设置「丢弃旧的构建」保留策略。
- 想彻底重装 Jenkins：停服务 → 备份并移走 `JENKINS_HOME` → 重新启动即可回到初始化向导。

### 6.4 其他易踩坑

- **访问 404**：Tomcat 部署时路径应为 `/jenkins/` 而非 `/`，结尾斜杠不能少。
- **中文乱码**：日志编码、JVM 默认字符集、Tomcat `server.xml` 的 `URIEncoding` 都可能影响。JVM 可加 `-Dfile.encoding=UTF-8`。
- **内存不足**：Jenkins 默认堆大小较小，并发构建多时易 OOM。包安装方式一般通过 `/etc/default/jenkins` 或 `/etc/sysconfig/jenkins` 的 `JAVA_OPTS` 调整；WAR 直启用 `java -Xmx2g -jar jenkins.war`。
- **升级**：LTS 升级相对安全，但仍建议先备份 `JENKINS_HOME`、在测试环境验证插件兼容性。注意 Jenkins 只能从一个 LTS 跳到后续版本时遵循官方支持的升级路径，跨大版本直接覆盖可能失败。
- **多实例共存**：同一台机器跑多个 Jenkins 时，必须为每个实例指定不同的 `--httpPort` 与不同的 `JENKINS_HOME`。

## 7. 目录结构、备份与迁移

安装完成后，`JENKINS_HOME` 是唯一需要关心的目录。典型结构如下（不同版本可能略有差异）：

```
~/.jenkins/
├── config.xml            # 全局配置（含安全设置、工具配置）
├── credentials.xml       # 凭据（加密存储）
├── secrets/              # 加密密钥、initialAdminPassword
├── users/                # 用户与权限
├── plugins/              # 已安装插件（.jpi/.hpi 及解压目录）
├── jobs/                 # 任务目录
│   └── <任务名>/
│       ├── config.xml    # 任务配置
│       ├── builds/       # 构建记录、日志、产物（最占空间）
│       └── workspace/    # 工作区（可清理）
├── nodes/                # 节点（Agent）配置
├── updates/              # Update Center 缓存
└── war/                  # 解压后的 Jenkins 自身代码
```

备份与迁移的推荐做法：

1. **整体备份 `JENKINS_HOME`**。用 `tar`／`rsync` 打包即可，注意同时备份 `secrets/` 与 `credentials.xml`，否则凭据无法解密。
2. **更稳妥的方式**：用 Jenkins 自带的「备份插件」或 `thinBackup` 之类的插件做增量备份，避免备份到一半时数据不一致。插件名与用法随版本变化，**以实际可用的插件版本为准**。
3. **迁移到新机器**：在新机器上安装同版本 Jenkins → 停服务 → 用旧 `JENKINS_HOME` 覆盖 → 启动。**跨大版本迁移前先在测试环境验证插件兼容性**，必要时先在旧环境升级到中间版本。
4. **清理空间**：删除 `jobs/<任务名>/builds/` 下过期构建，或在任务配置里设置「丢弃旧的构建」，可显著释放磁盘。

## 7.1 补充：CI 流水线与 Jenkins 概念的对应关系

装完 Jenkins 之后，真正干活的是流水线。把 CI 的各个阶段与 Jenkins 的概念对上号，能快速理解前面每一处配置到底为谁服务：

```mermaid
flowchart LR
    subgraph CI["CI 流水线阶段"]
        S1[代码提交] --> S2[检出] --> S3[编译] --> S4[单元测试] --> S5[打包] --> S6[归档制品] --> S7[部署]
    end
    subgraph JK["Jenkins 侧概念"]
        N1[Webhook / 定时触发器]
        N2[任务 workspace<br/>+ SCM 配置]
        N3[Tools 里的 JDK / Maven]
        N4[构建步骤 sh mvn test]
        N5[构建步骤 sh mvn package]
        N6[归档制品 / 制品库]
        N7[凭据 + 节点 Agent]
    end
    S1 -.-> N1
    S2 -.-> N2
    S3 -.-> N3
    S4 -.-> N4
    S5 -.-> N5
    S6 -.-> N6
    S7 -.-> N7
```

图解说明：

- 流水线每个阶段都对应一类 Jenkins 配置：**触发器**（何时跑）、**Tools**（用什么工具链）、**构建步骤**（跑什么命令）、**凭据**（用什么身份部署）。
- 因此「新建任务报找不到 `java`／`mvn`」几乎总是 Tools 没配，而不是系统 `PATH` 的问题——Jenkins 建议显式指定安装路径。
- 阶段跑在**节点（Agent）**上；多实例共存或跨机器构建时，节点与 `JENKINS_HOME` 的归属决定了产物与凭据放在哪。

```mermaid
stateDiagram-v2
    [*] --> 空闲
    空闲 --> 排队: 触发（webhook / 定时 / 手动）
    排队 --> 执行中: 拿到节点 executor
    执行中 --> 成功: 所有 stage 通过
    执行中 --> 失败: 某 step 非零退出 / 测试失败
    执行中 --> 中止: 人工 abort / 超时
    失败 --> 空闲: 修复后重新触发
    成功 --> 空闲
    中止 --> 空闲
    空闲 --> [*]
```

图解说明：

- 一次构建的生命周期是「排队 → 执行 → 成功/失败/中止」，`jobs/<任务>/builds/` 里保存的就是每一次的状态与日志。
- 「排队」阶段变长通常意味着 executor 不足或节点离线，而不是任务本身慢。
- 磁盘持续增长的元凶是 `builds/` 下的历史记录与产物，应在任务配置里设置「丢弃旧的构建」保留策略。

## 8. 安装完成验证清单

装完之后按下表逐项确认，能避免「装完了但用不了」的情况：

| 检查项 | 验证方式 | 期望结果 |
| --- | --- | --- |
| 服务可访问 | 浏览器打开 `http://<host>:8080/jenkins/` | 出现登录页，无 404／502 |
| 管理员可登录 | 用创建的管理员账号登录 | 进入主界面 |
| 插件可用 | Manage Jenkins → Manage Plugins → 已安装 | Git、Pipeline 等关键插件处于启用状态 |
| 工具链就绪 | Manage Jenkins → Tools | JDK、Maven 等路径正确、无报错 |
| 凭据可用 | Credentials 页面添加一条测试凭据 | 保存成功、无乱码 |
| 能创建并运行任务 | 新建一个 Freestyle 任务，构建步骤填 `echo hello` | 构建成功、控制台输出 hello |
| 端口与安全 | `ss -lntp`；确认未直接暴露公网 | 仅监听内网或反代之后 |

若「新建任务」时报错，多半是插件未装全（Pipeline 相关依赖缺失）或工具路径未配置；若是构建时找不到 `java`／`mvn`，则需要在 Tools 中显式指定安装路径而不是依赖系统 `PATH`。

## 9. 重置与卸载

排查环境问题时，经常需要「回到出厂状态」。按破坏性从小到大：

1. **仅跳过向导**：删除 `JENKINS_HOME/secrets/initialAdminPassword` 并移走 `JENKINS_HOME` 下的配置文件，重启后会重新进入初始化向导。
2. **彻底重置**：停服务 → 把整个 `JENKINS_HOME` 改名备份 → 启动。此时 Jenkins 会重新生成初始密码并进入向导。**这是破坏性操作，务必先备份。**
3. **Tomcat 部署的清理**：删掉 `webapps/jenkins/` 目录与 `webapps/jenkins.war` 并清掉 Tomcat 的 `work/Catalina/` 缓存目录；但要注意，**数据仍在 `~/.jenkins`**，只删 Tomcat 目录不会重置 Jenkins。
4. **卸载系统包**：使用对应包管理器卸载，并手工确认是否保留 `/var/lib/jenkins`。

另外提醒：不要在 Jenkins 运行期间直接修改 `JENKINS_HOME` 里的 `config.xml` 或任务配置，Jenkins 会把内存中的配置写回覆盖你的改动。确需手工编辑时，应先停服务。

## 10. 小结

Jenkins 的安装可以概括为四步：**下载 WAR（或软件包）→ 启动容器／进程 → 从 `secrets/initialAdminPassword` 取初始密码解锁 → 安装插件并创建管理员**。Tomcat 部署时把 `jenkins.war` 放进 `webapps`，访问路径为 `/jenkins/`；也可以用 `java -jar jenkins.war --httpPort=8080` 直接启动，生产环境更推荐系统软件包 + `systemd`。

最常见的两个障碍是「首次启动很慢」和「插件下载被防火墙拦截」。前者耐心等待即可，后者可以通过配置代理、更换 Update Center 镜像或离线上传 `.hpi` 解决，实在不行就选择 Skip Plugin Installations 先建管理员账号，之后再补装插件。整个过程要记住三件事：`JENKINS_HOME` 是唯一数据目录、插件是功能来源、不要把 Jenkins 端口直接暴露到公网。涉及端口、参数、界面名称等细节时，**以实际使用的 Jenkins 与 JDK 版本为准**。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
