---
title: Java<持续集成>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<持续集成>

> **一句话**：让每一次提交都自动跑一遍「编译 → 测试 → 检查 → 打包 → 部署」，把集成风险提前暴露、把反馈缩短到分钟级。

## 一、背景：什么是持续集成

**持续集成（Continuous Integration，CI）** 指的是一种软件开发实践：团队成员频繁地（通常每次提交）把代码变更合并到主干，并且每一次合并都会自动触发一次构建与验证（编译、单元测试、静态检查、打包）。与之配套的两个概念是：

- **持续交付（Continuous Delivery）**：任何一次构建产物都处于「随时可以发布」的状态，发布需要人工确认；
- **持续部署（Continuous Deployment）**：通过验证的构建产物自动部署到生产环境，不需要人工确认。

在没有 CI 的团队里，常见症状是：每个人在本地跑得通，一合并就编译失败；「在我机器上是好的」；集成问题拖到上线前才集中爆发，修复成本极高。CI 的价值就是**把集成风险提前暴露，并让反馈周期缩短到分钟级**。

一个 Java 项目的典型 CI 流水线大致是：

```text
拉取代码 → 编译 → 单元测试 → 静态检查（Checkstyle/SpotBugs/sonar）→ 打包
        → 构建镜像 / 上传制品库 → 部署到测试环境 → 冒烟测试 → 人工确认 → 部署生产
```

前四步属于 CI，后面的部署动作属于 CD。本笔记原始记录的重点正是最后这一步——**Jenkins 构建产物自动拷贝到 Tomcat 目录完成部署**。

把这条流水线按 CI／CD 的分界画出来：

```mermaid
flowchart LR
    subgraph CI["CI —— 持续集成：验证代码能不能用"]
        direction LR
        C1[拉取代码<br/>git fetch / reset] --> C2[编译<br/>mvn compile]
        C2 --> C3[单元测试<br/>surefire]
        C3 --> C4[静态检查<br/>Checkstyle / SpotBugs / Sonar]
        C4 --> C5[打包<br/>mvn package → .war]
    end
    subgraph CD["CD —— 持续交付/部署：把产物送上线"]
        direction LR
        D1[归档制品<br/>archiveArtifacts / Nexus] --> D2[部署测试环境<br/>cp 到 webapps]
        D2 --> D3[冒烟测试<br/>curl 健康检查]
        D3 --> D4{人工确认?}
        D4 -->|是| D5[部署生产]
        D4 -->|否| D6[回滚上一版本]
    end
    C5 --> D1
    D5 --> F[反馈：构建状态通知<br/>邮件 / IM / 面板]
    D6 --> F
```

图解说明：

- 分界线在「打包」之后：CI 只回答「这次提交能不能用」，CD 才回答「怎么把它送上去」。
- 「人工确认」是持续交付与持续部署的唯一区别——保留这一道闸门，流水线就停留在持续交付。
- 每一环都必须能**失败**：任何一步返回非零退出码，整条流水线就该中断并通知，否则 CI 会退化成「永远绿灯」。
- 回滚不是补救动作而是流水线的一部分——没有回滚路径的自动部署，等于把风险直接压到生产。



## 二、核心概念与原理

### 1. 构建工具：Maven（及 Gradle）

Java 项目的 CI 离不开构建工具。Maven 用「约定优于配置」的目录结构与声明式依赖管理了「编译—测试—打包」的整个生命周期，关键概念：

- **GAV 坐标**：`groupId` / `artifactId` / `version` 唯一标识一个构件；
- **生命周期与阶段**：`validate → compile → test → package → verify → install → deploy`，执行 `mvn package` 会依次跑完它之前的阶段；
- **仓库**：本地仓库（`~/.m2/repository`）、公司私服（Nexus / Artifactory）、中央仓库。

常用命令：

```bash
# 清理并跳过测试打包（CI 里通常不跳过，见下文注意事项）
mvn clean package -DskipTests

# 只跑测试
mvn clean test

# 安装到本地仓库，供其他模块依赖
mvn clean install

# 离线构建（CI 节点无法访问外网时配合本地仓库缓存）
mvn -o clean package
```

> `-DskipTests` 与 `-Dmaven.test.skip=true` 的区别：前者**会编译**测试代码但跳过执行，后者连测试代码的编译也跳过。需要确认 CI 上使用哪一种。

Maven 的生命周期是一条**单向阶段链**，执行某个阶段会先跑完它之前的所有阶段：

```text
  validate → compile → test → package → verify → install → deploy
     │         │        │        │         │         │        │
     │         │        │        │         │         │        └─ 推送到远程仓库
     │         │        │        │         │         └─ 装进本地仓库 ~/.m2
     │         │        │        │         └─ 跑集成测试 / 质量检查
     │         │        │        └─ 产出 target/*.jar 或 *.war
     │         │        └─ surefire 跑单元测试
     │         └─ javac 编译主代码
     └─ 校验 pom 是否合法

  mvn package  = 跑完 validate → compile → test → package
  mvn install  = 在 package 之后继续 verify → install
  mvn clean    = 不属于这条链，它是独立的清理生命周期

  构件从哪来（CI 节点尤其要关注）：
     本地仓库 ~/.m2/repository  →  未命中
     公司私服 Nexus/Artifactory →  未命中
     中央仓库 / 镜像（阿里云）  →  下载并逐层缓存
```

图解说明：

- 阶段是**累积**的：`mvn package` 不只是打包，它已经把编译和单元测试都跑了一遍，所以 CI 里 `mvn clean package` 是最小可用命令。
- `clean` 属于另一条生命周期，必须显式写；长期运行的 Agent 上不 clean 会让 `target/` 累积旧产物。
- `-DskipTests` 与 `-Dmaven.test.skip=true` 的差别正在这张图上：前者在 `test` 阶段跳过执行，后者连测试代码的编译也一起跳过。
- CI 节点能否访问外网决定了仓库配置：走不通就得配私服镜像或用 `-o` 离线构建。



### 2. CI 服务器：Jenkins

Jenkins 是 Java 生态里最常用的开源 CI 服务器，本质是一个可编排任务的服务端。核心概念：

| 概念 | 含义 |
| --- | --- |
| Job / Pipeline | 一个构建任务；Pipeline 用 Groovy 脚本描述完整流程 |
| Workspace | 任务的工作目录，代码检出与构建产物都放在这里 |
| Node / Agent | 执行任务的机器（Master / Agent） |
| Build / 触发器 | 一次具体的执行；触发器可以是定时、SCM 变更、Webhook |
| 制品（Artifact） | 构建产物，如 `.war`、`.jar` |

Jenkins 默认工作目录在 Linux 上是 `/var/lib/jenkins/`，因此**老版本 Jenkins 的任务工作区路径通常是 `/root/.jenkins/workspace/<任务名>/`**（root 用户直接运行时），这正是原始笔记里那条 `cp` 命令的来源。

一次构建从「有人提交」到「有人知道结果」的完整时序：

```mermaid
sequenceDiagram
    participant D as 开发者
    participant G as Git 仓库
    participant J as Jenkins
    participant A as Agent 节点
    participant T as Tomcat
    participant N as 通知渠道
    D->>G: git push（提交代码）
    alt Webhook 触发
        G->>J: 推送事件（立即）
    else Poll SCM
        J->>G: 定时轮询（如 H/5 * * * *）
        G-->>J: 有变更
    end
    J->>A: 分配节点，分配 Workspace
    A->>G: Checkout / reset 到目标分支
    A->>A: mvn -B clean package（编译 + 测试）
    A->>T: 部署产物（cp / Manager 接口）
    T-->>A: 应用加载结果
    A-->>J: 构建状态（退出码 + 测试报告）
    J->>N: 成功 / 失败通知
    N-->>D: 邮件 / IM / 面板红绿灯
    Note over D,J: 失败时开发者应能在几分钟内拿到日志
```

图解说明：

- 触发方式决定反馈延迟：Webhook 是秒级，Poll SCM 最坏要等一个轮询周期。
- Jenkins 与 Agent 是「调度 + 执行」的分工：Master 排任务，实际编译跑在 Agent 的 Workspace 里。
- 反馈闭环的终点是**人**：没有通知的 CI 等于没做，失败必须主动推到开发者面前。
- 「构建状态」靠退出码与测试报告共同判断——脚本里少了 `set -e`，Jenkins 会把失败误判成成功。

### 3. 部署方式：WAR 包丢进 Tomcat

Java Web 应用最传统的部署方式是把 WAR 包放到 Tomcat 的 `webapps/` 目录：

- Tomcat 启动时（`autoDeploy=true` 默认开启）会检测 `webapps/` 下的新 WAR 并解压成同名目录，随后加载该应用；
- 应用的访问上下文路径（Context Path）等于 WAR 文件名（不含扩展名），例如 `demo2.war` 对应 `http://host:8080/demo2/`；
- 用 `ROOT.war` 作为文件名可以部署为根路径应用。

这是「**文件拷贝式部署**」，优点是简单直观，缺点是：

- 需要在部署机上直接操作文件，不方便多节点批量发布与回滚；
- 覆盖期间正在运行的请求可能受影响，Tomcat 会先卸载旧应用再加载新应用，存在短暂不可用；
- 依赖目标机器上已装好对应版本的 Tomcat 与 JDK，版本一致性难以保证。

现代替代方案是**容器化部署**：构建出 Docker 镜像后由 Kubernetes / Docker Compose 滚动更新，天然支持多副本与快速回滚。但文件拷贝方式在内部工具、老系统、教学环境里仍然大量存在，理解它是理解 CD 演进的起点。

## 三、详细机制：自动部署脚本与配置

### 1. 最原始的自动部署命令

原始笔记记录的核心内容只有一行：

```bash
cp /root/.jenkins/workspace/demo2/target/demo2.war /home/apache-tomcat-7.0.86/webapps/
```

含义拆解：

| 片段 | 含义 |
| --- | --- |
| `/root/.jenkins/workspace/demo2/` | Jenkins 任务 `demo2` 的工作区，构建产物在这里 |
| `target/demo2.war` | Maven `package` 阶段产出的 WAR 包（`target` 是 Maven 默认输出目录） |
| `/home/apache-tomcat-7.0.86/webapps/` | 目标机器上的 Tomcat 应用部署目录 |
| `cp` | 覆盖拷贝，文件已存在时直接替换 |

对应的 Jenkins 任务配置方式：在任务的「构建后操作」里增加一个 **Execute shell**（执行 shell）步骤，写入上面这行命令即可。任务流程通常是：

```text
源码管理：Git，填仓库地址与分支
构建触发器：Poll SCM（如 H/5 * * * * 每 5 分钟检查一次）或 Git Webhook
构建：Execute shell → mvn clean package
构建后操作：Execute shell → cp ... webapps/
```

那行 `cp` 命令背后，文件在两个「世界」之间搬运：

```text
   Jenkins 节点（构建侧）                       Tomcat 服务器（运行侧）
 ┌──────────────────────────────┐        ┌──────────────────────────────────┐
 │ /root/.jenkins/workspace/    │        │ /home/apache-tomcat-7.0.86/       │
 │   demo2/                     │        │   webapps/                       │
 │     ├─ src/                  │        │     ├─ demo2.war   ← cp 覆盖到这里│
 │     ├─ pom.xml               │        │     └─ demo2/      ← 自动解压目录 │
 │     └─ target/               │        │   logs/catalina.out              │
 │         └─ demo2.war ────────┼── cp ──┼─►                                 │
 └──────────────────────────────┘        └──────────────────────────────────┘
                                                  │ autoDeploy=true 轮询检测
                                                  ▼
                                        发现 demo2.war 更新
                                                  │
                                        卸载旧应用 → 解压 WAR → 加载上下文
                                                  │
                                        上下文路径 = 文件名 = /demo2
                                                  │
                                        访问 http://host:8080/demo2/

 三个易错点：
   ① 残留的 webapps/demo2/ 目录可能保留旧资源 → 部署前先 rm -rf
   ② Jenkins 用户对 webapps/ 没写权限 → cp: Permission denied
   ③ WAR 文件名决定上下文路径 → 改名 ROOT.war 就是根路径部署
```

图解说明：

- 构建侧的产物在 `target/`（Maven 默认输出目录），运行侧只认 `webapps/` 下的 WAR，两个目录分属不同生命周期。
- Tomcat 的 `autoDeploy` 是「检测到 WAR 更新就重新部署」，所以纯 `cp` 也能生效——但它没有任何失败检测，覆盖期间的请求可能受影响。
- 文件名即上下文路径：想换访问路径就改文件名，想部署成根应用就改叫 `ROOT.war`（同时要注意与已有 `ROOT/` 目录冲突）。
- 先删旧解压目录是必要动作：残留目录里的旧静态资源不会因为 WAR 更新而消失。

### 2. 写成脚本时的关键细节

直接 `cp` 有几个坑，写成脚本时需要补上：

```bash
#!/usr/bin/env bash
set -euo pipefail     # 命令失败即退出、未定义变量报错、管道失败可见

APP_NAME="demo2"
WORKSPACE="/root/.jenkins/workspace/${APP_NAME}"
TOMCAT_HOME="/home/apache-tomcat-7.0.86"
WAR_FILE="${WORKSPACE}/target/${APP_NAME}.war"

# 1. 确认产物存在，避免把不存在的文件拷过去（cp 会静默失败或报错）
if [ ! -f "${WAR_FILE}" ]; then
    echo "[ERROR] 构建产物不存在: ${WAR_FILE}"
    exit 1
fi

# 2. 清理旧解压目录，否则 Tomcat 可能继续用旧目录里的资源
rm -rf "${TOMCAT_HOME}/webapps/${APP_NAME}"
rm -f  "${TOMCAT_HOME}/webapps/${APP_NAME}.war"

# 3. 拷贝新包
cp "${WAR_FILE}" "${TOMCAT_HOME}/webapps/"

echo "[INFO] 已部署 ${APP_NAME}.war 到 ${TOMCAT_HOME}/webapps/"
```

说明：

- **`set -e`**：让脚本在任一命令失败时立刻退出，而不是带着错误继续跑完，否则 Jenkins 会显示「构建成功」但实际没部署；
- **先删旧目录**：Tomcat 的 `autoDeploy` 在检测到 WAR 文件更新后会重新部署，但残留的解压目录有时会保留旧资源，删除更干净；
- **权限问题**：Jenkins 运行用户需要对 `webapps/` 有写权限，否则 `cp` 报 `Permission denied`。常见做法是把 Jenkins 用户加入 tomcat 用户组，并保证目录可写；
- **文件名即上下文路径**：改名成 `ROOT.war` 就是根路径部署，但要注意此时原 `ROOT/` 目录的冲突。

### 3. 用 Tomcat Manager 做「正规」部署

相比直接拷贝文件，更稳妥的方式是调用 Tomcat Manager 的 HTTP 接口部署：

```bash
# 部署（path 为上下文路径，war 为包路径，update=true 表示已存在则更新）
curl -u "deploy:deploy123" \
  "http://127.0.0.1:8080/manager/text/deploy?path=/demo2&update=true" \
  --upload-file /root/.jenkins/workspace/demo2/target/demo2.war

# 卸载
curl -u "deploy:deploy123" "http://127.0.0.1:8080/manager/text/undeploy?path=/demo2"

# 查看应用状态
curl -u "deploy:deploy123" "http://127.0.0.1:8080/manager/text/list"
```

> 注意：Tomcat 9 以后 Manager 文本接口路径从 `/manager/text/...` 改为 `/manager/text/...`（基础路径仍是 `/manager/text`），而 7.x 版本路径是 `/manager/text/`；具体路径与参数**以实际 Tomcat 版本的官方文档为准**。使用 Manager 需先在 `conf/tomcat-users.xml` 里配置具有 `manager-script` 角色的用户，且 Tomcat 9+ 默认只允许本机访问 Manager。

### 4. Jenkins Pipeline 示例

把流程写成 `Jenkinsfile` 放进仓库，可以版本化、可评审：

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'JDK8'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://git.example.com/demo/demo2.git'
            }
        }
        stage('Build & Test') {
            steps {
                sh 'mvn -B clean package'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'   // 归档测试报告
                }
            }
        }
        stage('Deploy to Test') {
            when { branch 'master' }
            steps {
                sh '''
                    APP=demo2
                    TOMCAT=/home/apache-tomcat-7.0.86
                    rm -rf $TOMCAT/webapps/$APP $TOMCAT/webapps/$APP.war
                    cp $WORKSPACE/target/$APP.war $TOMCAT/webapps/
                '''
            }
        }
    }
}
```

`mvn -B`（batch mode）关闭交互式输出，让 CI 日志更干净，是 CI 场景的推荐参数。

## 四、典型示例：一次完整的构建与部署过程

```bash
# 1. 手工模拟 Jenkins 做的事（定位问题时很有用）
cd /root/.jenkins/workspace/demo2
git fetch origin master && git reset --hard origin/master

# 2. 构建
mvn -B clean package

# 期望输出（节选）
# [INFO] Scanning for projects...
# [INFO] Building demo2 1.0-SNAPSHOT
# [INFO] --- maven-compiler-plugin:3.8.1:compile ---
# [INFO] --- maven-surefire-plugin:2.22.2:test ---
# [INFO] Tests run: 42, Failures: 0, Errors: 0, Skipped: 0
# [INFO] --- maven-war-plugin:3.3.1:war ---
# [INFO] Building war: /root/.jenkins/workspace/demo2/target/demo2.war
# [INFO] BUILD SUCCESS
# [INFO] Total time: 01:12

# 3. 部署
cp /root/.jenkins/workspace/demo2/target/demo2.war /home/apache-tomcat-7.0.86/webapps/

# 4. 观察 Tomcat 日志，确认应用被加载
tail -f /home/apache-tomcat-7.0.86/logs/catalina.out
```

Tomcat 日志中的关键行说明：

```text
INFO: Deploying web application archive /home/apache-tomcat-7.0.86/webapps/demo2.war
INFO: Deployment of web application archive .../demo2.war has finished in 3,214 ms
```

看到这两行说明应用已成功加载，随后访问 `http://<host>:8080/demo2/` 验证。

## 五、常见问题与注意事项

1. **不要在 CI 里长期使用 `-DskipTests`**。跳过测试会让 CI 退化成「能编译就过」，缺陷会一路漏到线上。正确做法是让测试变快（并行、Mock 外部依赖），而不是关掉它。
2. **构建成功不等于部署成功**。纯 `cp` 没有任何失败检测，脚本必须校验产物存在、拷贝成功，并配合健康检查（例如 `curl -f http://127.0.0.1:8080/demo2/health`）才能算部署完成。
3. **回滚方案要先想好**。文件拷贝式部署的回滚，就是保留上一版本的 WAR（用 `cp demo2.war demo2.war.bak` 或按版本号归档到制品库），出问题时拷回去。建议每次部署把产物按构建号存一份，例如 `demo2-#${BUILD_NUMBER}.war`。
4. **多环境要隔离**。测试、预发、生产三套 Tomcat 的端口和目录必须不同，脚本里用环境变量或 Jenkins 参数区分，避免误把测试包发到生产。
5. **Jenkins 工作区会「变脏」**。长期运行的 Agent 上 `target/` 会累积，`mvn clean` 能解决；更彻底的做法是用 `cleanWs()` 或容器化 Agent，每次构建都是全新环境。
6. **依赖拉取失败**。CI 节点访问外网不稳定时，会在 CI 专用的 `settings.xml` 里配置公司私服镜像，必要时配合 `-o` 离线构建与本地仓库缓存。
7. **权限与安全**。不要把数据库密码、部署凭据明文写进 Jenkinsfile；用 Jenkins Credentials 插件或密钥管理系统注入。Tomcat Manager 的账号不要用弱口令，并且不要暴露到公网。
8. **JDK 版本要与编译目标一致**。构建用的 JDK 与运行环境的 JDK 不匹配会导致 `UnsupportedClassVersionError`。在 Jenkins 的 `tools` 段显式指定 JDK，或用 `maven-compiler-plugin` 的 `source`/`target`（JDK 9+ 推荐用 `release`）锁定目标版本。
9. **版本敏感内容**：Tomcat 7 / 8 / 9 / 10 之间差异较大（Manager 接口路径、Servlet 规范版本、`javax.servlet` 与 `jakarta.servlet` 命名空间）。**所有具体路径、参数请以实际版本的官方文档为准。**

## 六、CI 流水线里的质量门禁

只有「编译通过」的标准太低了。成熟的 Java CI 通常会加入以下检查，任何一项失败都应当阻断流水线：

1. **单元测试与覆盖率**：用 JUnit 5 + Mockito 做隔离测试，用 JaCoCo 统计覆盖率。注意覆盖率是参考指标而非目标，盲目追求数字会导致大量无意义的断言测试。
2. **静态代码检查**：Checkstyle（格式与命名）、SpotBugs（潜在缺陷）、PMD（代码坏味道）、阿里巴巴 P3C（中文规约插件）。这些工具能把开发规范里「【强制】」的条目自动拦下来，避免人工 Code Review 纠结格式。
3. **依赖漏洞扫描**：Maven 官方插件 `dependency-check` 或 Snyk、Dependabot，扫描三方库已知 CVE。
4. **代码质量平台**：SonarQube 做持续的代码异味、重复率、复杂度分析。
5. **构建产物的可重复性**：同一个 commit 两次构建应当产出等价结果，这要求固定插件版本、使用 `dependency:tree` 排查依赖漂移、避免依赖 `SNAPSHOT`。

质量门禁在流水线中的位置与拦截逻辑：

```mermaid
flowchart TD
    S[mvn -B clean verify] --> G1{单元测试通过?}
    G1 -->|否| F1[中断：测试失败<br/>归档 surefire 报告]
    G1 -->|是| G2{Checkstyle / SpotBugs / PMD<br/>无阻断级问题?}
    G2 -->|否| F2[中断：代码规范或缺陷]
    G2 -->|是| G3{依赖漏洞扫描<br/>无高危 CVE?}
    G3 -->|否| F3[中断：依赖安全]
    G3 -->|是| G4{SonarQube 质量门通过?<br/>新增代码覆盖率/重复率/问题数}
    G4 -->|否| F4[中断：waitForQualityGate<br/>abortPipeline]
    G4 -->|是| G5{产物可复现?<br/>无 SNAPSHOT / 版本锁定}
    G5 -->|否| F5[告警：依赖漂移]
    G5 -->|是| P[放行 → 归档制品 → 部署]
    F1 --> N[通知开发者]
    F2 --> N
    F3 --> N
    F4 --> N
    F5 --> N
```

图解说明：

- 门禁是**串联**的：任何一关失败都应立即中断，越靠前的关越便宜（编译 < 测试 < 静态检查 < 质量门）。
- SonarQube 的质量门通常只看**新增代码**（New Code），这样历史债务不会让流水线永远红着。
- 覆盖率是参考指标不是目标：把阈值定成「必须 100%」只会催生无意义断言测试。
- 「产物可复现」这一关最容易被忽略：同一个 commit 在不同时间解析出不同依赖版本，是最难排查的一类线上差异。

一个带质量门禁的构建脚本示例（作为参考，具体插件版本以项目实际为准）：

```bash
# 编译 + 测试 + 覆盖率 + 静态检查，任何一步失败都会中断（-e 让 Maven 遇到错误返回非零码）
mvn -B -e clean verify \
    checkstyle:check \
    spotbugs:check \
    pmd:check \
    org.jacoco:jacoco-maven-plugin:report

echo "构建产物：$(ls -l target/*.war)"
```

**退出码约定**：CI 依靠命令退出码判断成败。`mvn` 失败时返回非零码，`sh` 脚本中必须配合 `set -e`，否则 Jenkins 会把失败的任务标记为成功。

## 七、制品管理与可回滚

`cp` 式部署最大的隐患是**没有版本留痕**：一旦覆盖，上一版本就找不回来了。改进做法是把每次构建产物归档：

```bash
# 在 Jenkins 的构建后操作里归档制品（Jenkinsfile 语法）
archiveArtifacts artifacts: 'target/*.war', fingerprint: true

# 或者用脚本按构建号保留历史版本
ARCHIVE_DIR="/opt/artifacts/demo2"
BUILD_NO="${BUILD_NUMBER:-manual}"
mkdir -p "${ARCHIVE_DIR}"
cp target/demo2.war "${ARCHIVE_DIR}/demo2-${BUILD_NO}.war"
```

配合的方式有：

- **Jenkins Archive Artifacts**：每次构建自动保存产物，可在 Jenkins 页面直接下载任意历史版本；
- **Nexus / Artifactory**：把 WAR 或镜像推送到制品库，作为跨环境、跨团队的统一来源；
- **Docker Registry**：容器化后推送镜像，回滚就是「换一个 tag 重新拉取」。

归档与回滚的关系，以及三种留痕方式的取舍：

```mermaid
flowchart LR
    B[构建 #42 产出 demo2.war] --> A1["Jenkins Archive Artifacts<br/>按构建号存，可页面下载"]
    B --> A2["Nexus / Artifactory<br/>跨环境跨团队统一来源"]
    B --> A3["Docker Registry<br/>容器化后按 tag 留痕"]
    A1 --> R[出问题时回滚]
    A2 --> R
    A3 --> R
    R --> R1["文件式：把 #41 的 war 拷回 webapps"]
    R --> R2["镜像式：Deployment 改回上一个 tag"]
    R --> R3["注意：数据库变更通常不能靠回滚包撤销"]
```

图解说明：

- 三种留痕方式可以并存：Jenkins 归档适合临时取包，制品库适合跨环境分发，镜像仓库是容器化后的标准答案。
- `cp` 式部署最大的隐患就是**覆盖即丢失**，没有归档就没有回滚，只能靠重新构建——而重新构建未必得到同一个产物。
- 回滚只解决「代码与配置」，数据库结构与数据变更往往需要配套的补偿脚本，必须提前设计。
- 判断回滚方案是否合格的标准很简单：**出问题时能在几分钟内回到上一个已知可用版本**。

有了归档，回滚脚本就很简单：

```bash
#!/usr/bin/env bash
# 回滚到指定构建号
ROLLBACK_TO="$1"
cp "/opt/artifacts/demo2/demo2-${ROLLBACK_TO}.war" \
   /home/apache-tomcat-7.0.86/webapps/demo2.war
```

**先有回滚方案，再谈自动部署**——这是实践中最容易忽略、代价也最大的一条。

## 八、容器化：文件拷贝式部署的演进方向

`cp` 到 `webapps/` 的方式在单台测试机上够用，但一旦服务要发布到多台机器、需要快速扩容与回滚，就显得笨重。更主流的做法是把「JDK + Tomcat + WAR」打包成一个不可变的镜像：

```dockerfile
FROM eclipse-temurin:8-jre
ENV CATALINA_HOME=/usr/local/tomcat
COPY target/demo2.war ${CATALINA_HOME}/webapps/
EXPOSE 8080
CMD ["catalina.sh", "run"]
```

对应的流水线变化是：构建阶段多一步 `docker build` 并把镜像推送到镜像仓库，部署阶段由 Kubernetes 或 Docker Compose 拉取指定 tag 的镜像并滚动替换。带来的好处是：

- **环境一致**：JDK、Tomcat 版本固化在镜像里，不会出现「测试环境是 1.8、生产是 1.7」；
- **多副本简单**：同一个镜像可以水平扩容任意份；
- **回滚快**：把 Deployment 的镜像 tag 改回上一个即可；
- **不可变基础设施**：不在线上改文件，排障时所见即所得。

代价是需要引入镜像仓库与编排系统，运维复杂度上升。**选哪种方式取决于规模**：内部工具、单机部署继续用脚本拷贝完全合理；对外服务、多副本、频繁发布则应当走向容器化。两种方式可以长期共存，新服务用容器化，老服务维持脚本部署并逐步迁移。

## 九、小结

持续集成的核心是**让每一次提交都自动得到一次可信的反馈**。对 Java 项目而言，这条流水线由「Maven 构建 + Jenkins 编排 + 部署脚本」三块组成。原始笔记里那行 `cp` 命令是整条链路的最后一环——它把 `target/demo2.war` 送进 Tomcat 的 `webapps/`，由 Tomcat 的自动部署机制完成解压与加载。

但要让这一步真正可靠，必须补上三件事：**脚本失败即退出并校验产物**、**保留上一版本以便回滚**、**部署后做健康检查**。再往后演进，就是用 Docker 镜像 + Kubernetes 滚动更新替代文件拷贝，实现真正的持续部署。理解最朴素的文件拷贝式部署，是掌握后续一切自动化发布方案的基础。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
