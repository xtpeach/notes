---
title: Maven<阿里云中央仓库>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<阿里云中央仓库>

> **一句话**：`<repository>` 决定「从哪里下载」，`<mirror>` 决定「把对某个仓库的请求改道到哪里」；个人加速用 `settings.xml` 的镜像，项目私有仓库用 `pom.xml` 的仓库。

> 说明：本篇由 OneNote 骨架笔记整理扩写，保留原有全部要点（修改 `conf/settings.xml` 配置 mirror、在 `pom.xml` 中配置 repository、镜像仓库的访问性说明）。

## 一、背景：仓库与镜像

Maven 依赖的构件（GAV 坐标标识的 jar/pom）存放在**仓库**（repository）中，分三类：

- **本地仓库**（local repository）：默认 `~/.m2/repository`，是构建时实际读取构件的缓存；
- **远程仓库**（remote repository）：本地仓库没有的构件，Maven 会去远程仓库下载，下载后缓存到本地；
- **中央仓库**（Maven Central）：Maven 官方维护的默认远程仓库，几乎所有开源构件都在这里。

在没有特殊网络环境的地区，直接访问 Maven Central 常常速度很慢甚至超时。国内实践中最常用的做法是把默认的中央仓库**镜像**（mirror）到国内仓库，其中阿里云仓库是使用最广的一个。

### 镜像（mirror）与仓库（repository）的区别

这是本篇最关键的区分：

- `<repository>` 是「**从哪里下载**」，声明在 `pom.xml` 的 `<repositories>` 中，作用于该项目（并可随 POM 传播给下游）；
- `<mirror>` 是「**把对某个仓库的请求改道到另一个地址**」，声明在 `settings.xml` 的 `<mirrors>` 中，作用于**本机的所有构建**，与具体项目无关。

`mirrorOf` 决定「哪些仓库的请求被改道」：

| mirrorOf 取值 | 含义 |
| --- | --- |
| `central` | 只替换中央仓库（原文配置所用） |
| `*` | 替换所有远程仓库（含项目自定义仓库） |
| `external:*` | 替换除 localhost、file:// 之外的所有远程仓库 |
| `repo1,repo2` | 替换指定 id 的仓库（逗号分隔） |
| `*,!repo-id` | 替换除指定 id 之外的所有仓库（`!` 表示排除） |

镜像的匹配依据是仓库的 **`id`**，不是 URL——所以自定义仓库想被镜像覆盖时，`id` 必须与 `mirrorOf` 匹配。

一次依赖解析的完整查找顺序（含镜像改道）：

```mermaid
flowchart TD
    A["mvn 构建需要构件<br/>groupId:artifactId:version"] --> B{"本地仓库<br/>~/.m2/repository 有吗?"}
    B -->|有| C[直接使用本地缓存]
    B -->|没有| D["确定远程仓库列表<br/>中央仓库 + pom.xml 声明的仓库"]
    D --> E{"settings.xml 的 mirrorOf<br/>匹配到这些仓库 id 吗?"}
    E -->|匹配| F["请求被改道到镜像地址<br/>如 alimaven"]
    E -->|不匹配| G["按原仓库地址请求"]
    F --> H{"镜像返回成功?"}
    G --> H2{"原仓库返回成功?"}
    H -->|是| I[下载并写入本地仓库]
    H2 -->|是| I
    H -->|404 / 未同步| J["尝试列表中下一个仓库<br/>或报无法解析"]
    H2 -->|被 http 拦截| K["Maven 3.8.1+ 默认屏蔽<br/>外部 http 仓库"]
    I --> C
    J --> L["构建失败：Could not resolve<br/>检查坐标/版本/仓库同步"]
    K --> L
```

图解说明：

- 查找顺序固定：**本地仓库优先**，命中就不会联网；所以换镜像不会让已缓存的构件重新下载。
- 镜像在「确定仓库列表之后、真正发请求之前」介入，它改的是**请求目标**，不改仓库列表本身。
- 多个仓库按列表顺序依次尝试，一个返回 404 就试下一个；全部失败才报「无法解析」。
- Maven 3.8.1 起默认屏蔽外部 http 仓库，表现为日志里出现 blocked 提示——这不是网络问题而是安全策略。



## 二、方式一：修改 Maven 安装目录下的 `conf/settings.xml`（推荐）

原文要点：**修改 maven 根目录下的 `conf` 文件夹中的 `setting.xml` 文件**（注意实际文件名是 `settings.xml`，原文笔误）。

打开 `${MAVEN_HOME}/conf/settings.xml`，找到 `<mirrors>` 节点，在其中添加：

```xml
<mirrors>
    <mirror>
        <id>alimaven</id>
        <name>aliyun maven</name>
        <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
        <mirrorOf>central</mirrorOf>
    </mirror>
</mirrors>
```

各元素含义：

| 元素 | 含义 |
| --- | --- |
| `id` | 镜像的唯一标识，会体现在下载日志与本地仓库的元数据路径中 |
| `name` | 可读名称，仅用于展示 |
| `url` | 镜像仓库地址 |
| `mirrorOf` | 被镜像的仓库 id；`central` 表示替换默认的中央仓库 |

> 提示：仓库地址有 http 与 https 两种形式。Maven 3.8.1 起默认屏蔽 http 仓库（出于安全考虑，外部 http 仓库被视为不安全），此时使用 http 地址会收到警告或被拒绝。因此**建议使用 https 形式的阿里云仓库地址**；具体可用地址与拦截行为以具体 Maven 版本为准。

镜像生效后的实际请求过程：

```mermaid
sequenceDiagram
    participant M as mvn 构建
    participant L as 本地仓库 ~/.m2
    participant S as settings.xml mirrors
    participant A as 阿里云仓库组 public
    participant U as 上游（Central / jcenter 等）
    M->>L: 查找 commons-logging:1.2
    alt 本地已有
        L-->>M: 命中，直接使用
    else 本地没有
        L-->>M: 未命中
        M->>S: 该请求属于哪个仓库 id?
        S-->>M: id=central → 改道到 alimaven
        M->>A: GET /nexus/content/groups/public/.../pom
        alt 仓库组已缓存
            A-->>M: 直接返回构件
        else 仓库组未缓存
            A->>U: 向上游代理拉取
            U-->>A: 返回构件
            A-->>M: 返回构件（并缓存）
        end
        M->>L: 写入本地仓库（含 .lastUpdated 元数据）
        Note over M,L: 之后同一版本不再联网
    end
```

图解说明：

- 镜像不是「复制一份仓库」，而是**代理**：第一次请求时它向上游拉取并缓存，后续请求直接命中它的缓存。
- 仓库组（如 `public`）的价值在于聚合多个上游，因此能拿到官方仓库拉不到的构件——这正是 `google.guava` 能顺利下载的原因。
- 构件写入本地仓库后，后续构建不再联网；换镜像不会让已有缓存失效，也不会重新下载。
- 下载中断会在本地仓库留下 `.lastUpdated` 文件，导致后续一直解析失败，需要手工清理或加 `-U`。

### 关于访问性的说明（原文要点）

> 注意：使用 apache 官方的 maven 仓库速度也还可以，有一些包却下载不到，例如 google.guava；整个 google 在国内是不能访问的，但是通过阿里云的 maven 仓库却可以顺利下载到。

也就是说，阿里云仓库的价值不只是「快」，还包括**可访问性**：它的 `public` 仓库组代理了多个上游仓库（包括中央仓库与 jcenter 等历史仓库），在某些网络环境下能下载到从官方仓库拉不到的构件。`google.guava`（`com.google.guava:guava`）是常见的例子。

需要补充的客观说明：

- 国内网络环境、代理策略与企业防火墙各不相同，「能不能访问」会随时间与地点变化，不能一概而论；
- 仓库组里的上游（如已停止服务的 jcenter）状态也在变化，遇到拉不到的包，先确认坐标与版本是否正确，再确认仓库是否同步了该构件；
- 阿里云仓库的同步策略可能与中央仓库有延迟，极新的版本可能暂时拉不到。

### 另一种配置文件位置

除 `${MAVEN_HOME}/conf/settings.xml`（全局，所有用户）外，还可以在用户目录下放 `~/.m2/settings.xml`（当前用户）。两者同时存在时，**用户级配置会与全局配置合并**（不是简单覆盖；`mirrors` 等列表会被合并，重复 `id` 时用户级优先）。团队中更推荐使用用户级配置，避免升级 Maven 时被覆盖。

## 三、方式二：在 `pom.xml` 中添加 `<repositories>`

原文要点：**或在 pom 文件中添加**。

```xml
<repositories>
    <repository>
        <id>maven-all</id>
        <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
        <releases>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
            <checksumPolicy>fail</checksumPolicy>
        </releases>
        <snapshots>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
            <checksumPolicy>fail</checksumPolicy>
        </snapshots>
    </repository>
</repositories>
```

> 说明：原文导出的片段中 `<releases>`/`<snapshots>` 的内容被打散成了顶层标签，上面的写法是按 Maven POM 规范还原后的正确结构，各参数取值保持原样。

各元素含义：

| 元素 | 含义 |
| --- | --- |
| `id` | 仓库 id（必填）。注意不能与其它仓库/镜像冲突 |
| `url` | 仓库地址 |
| `name` | 可读名称（可选，原文未写） |
| `releases` / `snapshots` | 分别控制正式版本与快照版本的下载策略 |
| `<enabled>` | 是否允许从该仓库下载该类版本，`true`/`false` |
| `<updatePolicy>` | 元数据更新频率：`always`（每次都查）、`daily`（默认，每天一次）、`interval:X`（每 X 分钟）、`never` |
| `<checksumPolicy>` | 校验和策略：`warn`（默认，警告）、`fail`（校验失败即构建失败）、`ignore`（忽略） |

原文配置中的 `updatePolicy=always` + `checksumPolicy=fail` 是一个「**严格**」组合：每次都检查更新，校验不通过就直接失败。优点是及时发现不一致，缺点是每次构建都要联网查元数据、且网络抖动会中断构建。生产项目通常更倾向 `daily` + `warn`（默认值），或对 SNAPSHOT 使用 `always`。

### 什么时候用 `settings.xml` 的 mirror，什么时候用 `pom.xml` 的 repository

| 场景 | 建议 |
| --- | --- |
| 个人/团队机器加速所有项目 | `settings.xml` 的 `<mirror>` |
| 项目必须从特定私有仓库拉取构件 | `pom.xml` 的 `<repositories>`（或公司统一的 parent POM） |
| 私有仓库需要认证 | `settings.xml` 的 `<servers>`（凭据**不要**写进 `pom.xml`，会随源码泄露） |
| 需要离线可复现 | 把仓库地址固定下来，并配合 `-o` 离线构建或自建私服 |

镜像与仓库同时存在时的生效逻辑：Maven 先确定项目要访问的仓库列表（含中央仓库），再用 `settings.xml` 中的 `mirrorOf` 做改道。**如果 `mirrorOf` 是 `*`，它会覆盖 `pom.xml` 里声明的所有仓库**——想让某个自定义仓库不被改道，必须用 `*,!该仓库id` 显式排除。

两层配置的作用范围与覆盖关系：

```text
 ┌─────────────────────────────────────────────────────────────┐
 │ 全局层：settings.xml（${MAVEN_HOME}/conf 或 ~/.m2）          │
 │   <mirrors>   → 对本机【所有构建】生效，与具体项目无关        │
 │   <servers>   → 私有仓库凭据（不写进 pom.xml，避免泄露）      │
 │   <proxies>   → HTTP 代理                                    │
 │   <localRepository> → 本地仓库位置                           │
 └───────────────────────────┬─────────────────────────────────┘
                             │ 用户级 ~/.m2/settings.xml 与全局合并
                             │ 列表取并集，重复 id 用户级优先
                             ▼
 ┌─────────────────────────────────────────────────────────────┐
 │ 项目层：pom.xml（随源码进版本库，可被下游继承）              │
 │   <repositories>          → 本项目要访问哪些仓库              │
 │   <distributionManagement>→ 往哪里 deploy                    │
 └─────────────────────────────────────────────────────────────┘

 生效逻辑（关键）：
   1. 先由 pom.xml + 默认中央仓库确定「仓库列表」（每个仓库有 id）
   2. 再用 settings.xml 的 mirrorOf 按 id 做改道
   3. mirrorOf=*  → 列表里【所有】仓库都被改道（包含自定义仓库）
   4. mirrorOf=*,!repo-id → 排除指定 id，该仓库保留原始地址
   5. mirrorOf=central → 只改道默认中央仓库，自定义仓库不受影响

 常见错配：自定义仓库 <id>company</id>，而 mirrorOf 写的是
          central → 公司仓库不会被镜像（这是对的）
          但若 mirrorOf 写成 * → 公司仓库也被改道到公共镜像（这是坑）
```

图解说明：

- 两层是**合并**而非覆盖：`mirrors`、`servers` 都会被合并，重复 `id` 时用户级优先。
- `mirrorOf` 的匹配依据是仓库 `id` 而非 URL，所以改 URL 不会影响是否被改道。
- `mirrorOf=*` 最危险：它会把项目里声明的私有仓库也一并改道到公共镜像，需要保留时用 `*,!repo-id` 排除。
- 凭据只能放 `settings.xml`：写进 `pom.xml` 会随源码进版本库，等于把密码公开。

## 四、典型示例

### 示例 1：完整的 `settings.xml` 关键片段

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <!-- 本地仓库位置（可选） -->
    <localRepository>D:\maven\repository</localRepository>

    <mirrors>
        <!-- 阿里云镜像，替换默认中央仓库 -->
        <mirror>
            <id>alimaven</id>
            <name>aliyun maven</name>
            <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
            <mirrorOf>central</mirrorOf>
        </mirror>
    </mirrors>

    <!-- 私有仓库认证（凭据不写进 pom.xml） -->
    <servers>
        <server>
            <id>company-nexus</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>
    </servers>
</settings>
```

> `<server>` 的 `id` 必须与 `pom.xml` 中对应 `<repository>` 的 `id` **完全一致**，否则认证不会生效。

### 示例 2：验证镜像是否生效

```bash
# 查看当前生效的配置（镜像、本地仓库等）
mvn help:effective-settings

# 观察下载日志：Downloading from alimaven: ...
mvn -X clean package | head -50

# 删除本地缓存后重新解析，强制走远程仓库
mvn -U clean package        # -U: 强制更新 SNAPSHOT 与元数据
```

下载日志中的 `Downloading from <镜像id>: <url>` 就是镜像生效的直接证据。若日志里仍然出现 `central` 或其它 id，说明 `mirrorOf` 没匹配上。

### 示例 3：在项目里临时追加仓库

```xml
<project>
    ...
    <repositories>
        <repository>
            <id>maven-all</id>
            <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
            <releases>
                <enabled>true</enabled>
                <updatePolicy>always</updatePolicy>
                <checksumPolicy>fail</checksumPolicy>
            </releases>
            <snapshots>
                <enabled>true</enabled>
                <updatePolicy>always</updatePolicy>
                <checksumPolicy>fail</checksumPolicy>
            </snapshots>
        </repository>
    </repositories>
</project>
```

若同时存在 `mirrorOf=*` 的镜像，这个 `repository` 也会被改道；需要保留原始仓库时，改用 `mirrorOf` 为 `*,!maven-all`。

## 五、常见问题与注意事项

1. **`settings.xml` 改了不生效**。常见原因：改错了文件（改了 `conf/settings.xml` 但实际生效的是 `~/.m2/settings.xml`，或 IDE 使用的是自带 Maven 及其配置）；IDE 里需要在设置中重新选择 Maven 安装目录与 settings 文件。

2. **http 仓库被拒绝**。Maven 3.8.1 起默认屏蔽外部 http 仓库（`maven-default-http-blocker`），日志中会出现被 blocked 的提示。解决方式是改用 https 地址；不建议通过自定义 mirror 去绕开。行为细节以具体版本为准。

3. **仓库 id 冲突**。两个仓库使用相同的 `id` 会互相覆盖，行为难以预期；`mirrorOf` 的匹配也是基于 `id`，所以 `id` 命名要清晰唯一。

4. **私有仓库凭据泄露**。不要把用户名密码写进 `pom.xml`（会进版本库）；使用 `settings.xml` 的 `<servers>`，并优先从环境变量或凭据管理器读取。

5. **SNAPSHOT 拉不到**。检查 `<snapshots><enabled>` 是否为 `true`；默认很多仓库配置是 `releases=true, snapshots=false`，此时 SNAPSHOT 依赖会解析失败。

6. **本地仓库里的「坏包」**。下载中断会在本地仓库留下 `.lastUpdated` 文件，导致后续构建一直报「无法解析」。解决办法是删除对应构件目录（或其中的 `*.lastUpdated`），或加 `-U` 强制更新。

7. **`checksumPolicy=fail` 让构建脆弱**。网络抖动导致校验失败时会直接中断构建；除非有明确合规要求，一般用默认的 `warn` 即可。

8. **镜像只影响下载，不影响本地缓存**。已经下载到本地仓库的构件不会因为换镜像而重新下载；切换镜像后如需重新解析，清掉对应缓存目录。

9. **公司内网需走代理**。`settings.xml` 的 `<proxies>` 可配置 HTTP 代理；也可在 `MAVEN_OPTS` 中设置 JVM 代理参数。二者不要同时配，容易互相干扰。

10. **仓库地址与可用性会变化**。阿里云仓库的具体路径（`/nexus/content/groups/public/` 等）是历史遗留格式，新地址可能不同；**以阿里云官方文档给出的当前地址为准**，不要照抄过时的 URL。

## 六、补充：私服（Nexus / Artifactory）与仓库管理

### 6.1 为什么团队需要私服

个人开发用公共镜像就够了，但团队协作通常会自建**私服**（Nexus、Artifactory 等），原因包括：

- **统一出口**：所有依赖从私服获取，私服再代理中央仓库与阿里云等上游，便于审计与限流；
- **存放内部构件**：`SNAPSHOT`（开发中版本）与 `RELEASE`（发布版本）需要内部仓库承载；
- **可复现**：私服缓存了曾经下载过的构件，即使上游删包或网络异常，构建仍可完成；
- **安全扫描**：可以在私服侧做依赖漏洞检查与许可证合规检查。

### 6.2 私服 + 镜像 + 本地仓库的协作关系

```text
本地仓库 (~/.m2/repository)
      │ 未命中
      ▼
私服 (company-nexus，代理 central / 阿里云)
      │ 未命中
      ▼
上游仓库 (Maven Central / 阿里云仓库组)
```

在这个结构中，通常有两种配置方式：

- **方式 A（推荐）**：在 `settings.xml` 中配置一个 `mirrorOf=*` 的镜像指向私服，所有下载都走私服；
- **方式 B**：在项目 POM（或公司 parent POM）中声明 `<repositories>`/`<distributionManagement>` 指向私服，`settings.xml` 只配置认证。

无论哪种方式，`deploy` 需要的认证信息都应放在 `settings.xml` 的 `<servers>` 中，**不要写进 `pom.xml`**。

两种配置方式对应的请求走向：

```mermaid
flowchart LR
    subgraph A["方式 A：mirrorOf=* 指向私服（推荐）"]
        direction LR
        A1[构建] --> A2["settings.xml<br/>mirrorOf=* → 私服"]
        A2 --> A3[私服 Nexus<br/>代理 central / 阿里云]
        A3 --> A4[上游仓库]
        A5["pom.xml 不需要写 repositories"] -.无.-> A1
    end
    subgraph B["方式 B：pom 声明仓库"]
        direction LR
        B1[构建] --> B2["pom.xml / parent POM<br/>repositories → 私服"]
        B2 --> B3[私服 Nexus]
        B3 --> B4[上游仓库]
        B5["settings.xml 只配 servers 认证"] -.凭据.-> B2
    end
```

图解说明：

- 方式 A 把「去哪下载」集中在一台机器的 `settings.xml` 里，项目代码完全干净，是团队默认推荐。
- 方式 B 的仓库声明随源码走，跨机器一致，但每个项目都要维护，且容易与 `mirrorOf=*` 冲突。
- 两种方式都需要 `<servers>` 提供凭据，且 `<server>` 的 `id` 必须与仓库 `id` 完全一致。
- 私服的核心价值是**统一出口 + 缓存**：上游删包或网络异常时，历史构建仍然可复现。



### 6.3 部署内部构件

```xml
<distributionManagement>
    <repository>
        <id>company-releases</id>
        <name>Internal Releases</name>
        <url>https://nexus.example.com/repository/maven-releases/</url>
    </repository>
    <snapshotRepository>
        <id>company-snapshots</id>
        <name>Internal Snapshots</name>
        <url>https://nexus.example.com/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

发布命令：

```bash
mvn clean deploy          # 发布到上面配置的仓库
mvn -DaltDeploymentRepository=... deploy   # 临时指定仓库（参数名以插件版本为准）
```

注意：`SNAPSHOT` 版本只能部署到快照仓库，`RELEASE` 版本不能重复部署到同一仓库（Nexus 默认禁止覆盖已发布的 release），这是版本管理中常见的「deploy 失败」原因。

发布路径与版本类型的关系：

```mermaid
flowchart TD
    A["mvn clean deploy"] --> B{"版本号带 -SNAPSHOT?"}
    B -->|是| C["snapshotRepository<br/>company-snapshots"]
    C --> C1["允许覆盖，每次 deploy 生成带时间戳的版本<br/>如 1.0.1-20240101.120000-3"]
    B -->|否| D["repository<br/>company-releases"]
    D --> E{"该版本是否已存在?"}
    E -->|已存在| F["部署被拒绝<br/>release 不可覆盖"]
    E -->|不存在| G["发布成功，版本号永久固定"]
    F --> H["改版本号重新发布<br/>或由管理员删除旧构件"]
    G --> I["下游用固定版本引用<br/>保证可复现"]
    C1 --> J["下游按 updatePolicy 拉取<br/>always / daily / interval"]
    J --> K["风险：同一 pom 在不同时间<br/>可能拿到不同快照内容"]
```

图解说明：

- `SNAPSHOT` 与 `RELEASE` 走的是**两个不同仓库**，配错仓库 id 会直接部署失败。
- `RELEASE` 一旦发布不可覆盖，这是「可复现构建」的基础，也是重复部署报错的根因。
- `SNAPSHOT` 每次 deploy 都会生成带时间戳的版本，下游何时刷新取决于 `updatePolicy`，因此**不适合作为生产依赖**。
- 部署凭据必须放 `settings.xml` 的 `<servers>`，且 `<server>` 的 `id` 要与 `distributionManagement` 里的仓库 `id` 完全一致。



### 6.4 仓库配置的安全底线

- 仓库地址优先使用 **https**，避免中间人篡改构件；
- 依赖校验和（checksum）不要设为 `ignore`，`fail` 或 `warn` 视合规要求而定；
- 凭据从环境变量、凭据管理器或 CI 的加密变量注入，禁止提交到版本库；
- 对内部仓库开启账号权限分级，避免所有人都能向 release 仓库发布。

## 七、补充：仓库配置的排查清单

仓库相关问题（「依赖下不来」「下了错的版本」「构建突然变慢」）可以按下面的清单逐项核对：

1. **确认生效的配置文件**：`mvn help:effective-settings` 看最终生效的 mirrors、servers、localRepository；
2. **确认镜像是否命中**：下载日志中的 `Downloading from <id>` 是否是预期的镜像 id；未命中通常是 `mirrorOf` 与仓库 `id` 不匹配；
3. **确认地址可用**：`curl -I <仓库地址>` 看是否可达、是否需要代理、是否被 http 拦截策略屏蔽；
4. **确认版本类别**：`SNAPSHOT` 依赖要求对应仓库的 `<snapshots><enabled>true</enabled>`；
5. **确认本地缓存是否损坏**：删除构件目录下的 `*.lastUpdated` 文件或整个版本目录后重试，必要时加 `-U`；
6. **确认网络出口**：代理、防火墙、公司策略都可能只影响部分域名；
7. **确认上游同步**：极新版本可能尚未被仓库组同步，可换仓库或稍后重试。

仓库地址、拦截策略与上游同步状态都会随时间变化，**以官方文档与当前实际行为为准**。

同一份清单画成决策树，按「越靠前越便宜」的顺序排查：

```mermaid
flowchart TD
    A[依赖下不来 / 下了错版本 / 构建变慢] --> B{报什么?}
    B -->|Could not resolve| C{日志里 Downloading from 的 id<br/>是预期的镜像吗?}
    C -->|不是| C1["mirrorOf 与仓库 id 不匹配<br/>→ mvn help:effective-settings 核对"]
    C -->|是| D{地址可达吗?<br/>curl -I}
    D -->|http 被 blocked| D1["Maven 3.8.1+ 屏蔽外部 http<br/>→ 改用 https 地址"]
    D -->|不通| D2["代理 / 防火墙 / 公司策略<br/>检查 proxies 与网络出口"]
    D -->|通| E{是 SNAPSHOT 吗?}
    E -->|是| E1["对应仓库需 snapshots.enabled=true"]
    E -->|否| F{本地有 .lastUpdated 坏缓存?}
    F -->|有| F1["删除 *.lastUpdated 或整目录<br/>必要时加 -U"]
    F -->|没有| G{上游是否已同步该版本?}
    G -->|没有| G1["极新版本仓库组可能延迟<br/>换仓库或稍后重试"]
    G -->|有| H[检查坐标与版本是否写错]
    B -->|下了错版本| I["看 dependency:tree<br/>区分 mirror 与依赖仲裁问题"]
    B -->|构建突然变慢| J["updatePolicy=always 每次联网查元数据<br/>+ checksumPolicy=fail 网络抖动即失败"]
```

图解说明：

- 第一步永远看**下载日志里的 `Downloading from <id>`**，它能立刻区分「镜像没生效」和「仓库不可达」两类问题。
- 「被 blocked」不是网络故障而是安全策略，改 https 即可，不要用自定义 mirror 去绕过。
- `.lastUpdated` 是最容易忽略的一类：一次下载中断就会让后续所有构建持续失败，且报错信息完全一样。
- 变慢往往不是网络变差，而是 `updatePolicy=always` 每次都联网查元数据；`daily` 默认值通常更合适。



## 八、小结

- 仓库分本地仓库、远程仓库、中央仓库三层；镜像（mirror）负责把对某个仓库的请求**改道**到另一个地址。
- **推荐做法**：在 Maven 安装目录 `conf/settings.xml`（或 `~/.m2/settings.xml`）的 `<mirrors>` 中配置阿里云镜像，`id=alimaven`、`name=aliyun maven`、`mirrorOf=central`。
- **项目级做法**：在 `pom.xml` 的 `<repositories>` 中声明仓库，用 `<releases>`/`<snapshots>` 的 `enabled`、`updatePolicy`、`checksumPolicy` 控制下载策略。
- 镜像匹配依据是仓库 `id`；`mirrorOf=*` 会覆盖项目里声明的所有仓库，需要保留时用 `*,!repo-id` 排除。
- 阿里云仓库除了速度优势，还能解决部分构件（如 `google.guava`）在国内网络下无法从官方仓库下载的问题；具体可访问性与地址**以当前官方说明为准**。
- 排错手段：`mvn help:effective-settings` 看生效配置、`mvn -X` 看下载日志、`-U` 强制更新、清理 `*.lastUpdated` 坏缓存。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
