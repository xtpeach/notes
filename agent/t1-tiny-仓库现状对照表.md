# T1 — tiny 系列仓库现状对照表

> **一句话**：8 个 tiny- 开头的独立仓库，实际有内容的只有 7 个，其中 tiny-setup 与 tiny-basics 两个大件占了总体积的 97%，真正的代码仓库合计只有约 43 MB。

> 调研时间：2026-12-14（GitHub API，未认证）
> 对应任务卡：[todo_list.md](todo_list.md) T1 第 1 步「调研阶段」

## 一、总览

| 仓库 | 定位 | 主要语言 | 体积 | 默认分支 | 最近提交 | README |
|---|---|---|---|---|---|---|
| tiny-basics | 基于 Spring Cloud Alibaba + Dubbo + XXL-Job 的分布式任务基础服务框架 | Java（GitHub 统计为 HTML，前端占比高） | 488 MB | main | 2023-06-11（仓库 pushed 2024-05-11） | 极简（3 行） |
| tiny-file | 基于 Spring Boot 的在线文件管理与网盘系统，支持多存储源与在线预览 | Java | 9.9 MB | main | 2024-05-07 | 只有功能截图标题 |
| tiny-file-vue | tiny-file 的 Vue 前端（用户前台 + 管理后台） | Vue / TypeScript | 764 KB | main | 2023-02-13（仅 1 次提交） | 端口与安装地址 |
| tiny-id | 基于 Spring Boot 的分布式 ID 生成器 | Java | 261 KB | main | 2024-04-16 | 一行标题 |
| tiny-java | Spring Boot 最小可运行项目模板（内置 mini JRE 与 SQLite） | Java（统计为 HTML） | 32 MB | main | 2025-12-02 | 两行标题 |
| tiny-python | 平时会用到的工具 Python 脚本 | Python | 2 KB | main | 2025-06-26 | 无 |
| tiny-setup | 离线环境一键部署包合集：Docker / Kubernetes / JDK | Shell（统计为 HTML） | 1.3 GB | main | 2024-04-02（仓库 pushed 2026-01-15） | 详细（版本 + 兼容系统 + 百度网盘链接） |
| tiny-vue | — | — | 0 | main | 无提交 | 无 |

### 仓库现状总览

```mermaid
flowchart TD
    Start["8 个 tiny- 仓库<br/>统一默认分支 main"] --> K{"仓库是否有内容?"}
    K -->|否 空仓库| E["tiny-vue<br/>0 提交 0 文件"]
    K -->|是| L{"仓库体积量级?"}
    L -->|GB 级| Big["tiny-setup 1.3 GB<br/>离线安装包合集"]
    L -->|百 MB 级| Mid["tiny-basics 488 MB<br/>Spring Cloud Alibaba 框架"]
    L -->|十 MB 级| Small["tiny-java 32 MB<br/>内置 mini_jre"]
    L -->|MB 以下| Tiny["tiny-file 9.9 MB / tiny-id 261 KB<br/>tiny-file-vue 764 KB / tiny-python 2 KB"]
    Big --> BigNote["二进制离线包<br/>天然不适合进 git"]
    Mid --> MidNote["含 PDF / 架构图大文件<br/>近两年无提交"]
    Small --> SmallNote["仍在更新 2025-12"]
    Tiny --> TinyNote["tiny-file-vue 仅 1 次提交<br/>其余停更于 2023-2024"]
    E --> ENote["2024-09-11 创建后未使用"]
```

图解说明：

- 8 个仓库里只有 tiny-vue 是彻底的空壳，合并时只能留空目录或直接跳过。
- 体积上呈明显的两极分化：tiny-setup（1.3 GB）和 tiny-basics（488 MB）是「大件」，其余 6 个仓库加起来才约 43 MB。
- 活跃度同样分化：只有 tiny-java 在 2025-12 仍有提交，其余全部停更。
- 结论：真正值得纠结的只有两个大件怎么处置，其余 6 个仓库体积上完全无压力。

### 体积分布示意

```text
总体积约 1.83 GB
┌─────────────────┬──────────────────────────────────────┬───────────┐
│ tiny-setup      │ ████████████████████████████████████ │ 1.3 GB    │
│ tiny-basics     │ ██████████████                       │ 488 MB    │
│ tiny-java       │ █                                    │ 32 MB     │
│ tiny-file       │ █                                    │ 9.9 MB    │
│ tiny-id         │ █                                    │ 261 KB    │
│ tiny-file-vue   │ █                                    │ 764 KB    │
│ tiny-python     │ █                                    │ 2 KB      │
│ tiny-vue        │ █                                    │ 0         │
└─────────────────┴──────────────────────────────────────┴───────────┘
  两个大件合计 ≈ 97%          6 个代码类仓库合计 ≈ 43 MB
```

图解说明：

- 横向长度是各仓库体积的相对占比，一眼能看出 tiny-setup 一家就顶掉了后面全部。
- tiny-basics 的 488 MB 主要来自根目录的《阿里巴巴 Java 开发手册》PDF 和微服务架构图，不是代码。
- 真正属于「代码类」的那 6 个仓库加起来约 43 MB，放进同一个 monorepo 完全没有压力。
- 也就是说，体积问题本质上只有 tiny-setup 和 tiny-basics 两个问题，与其他仓库无关。

## 二、逐仓库明细

### tiny-basics
- **构建**：Maven 多模块，根 `pom.xml`。
- **模块**：`tiny-basics-api-server-dubbo/`、`tiny-basics-api-server-http/`、`tiny-basics-common/`、`tiny-basics-core/`、`tiny-basics-kettle-ui/`、`tiny-basics-ui/`、`document/`，以及基础设施目录 `eureka/`、`nacos/`、`seata/`、`sentinel/`、`xxl-job/`。
- **体积来源**：根目录带《阿里巴巴 Java 开发手册》PDF、微服务架构图 JPG/PNG 等大文件。
- **状态**：近两年无代码提交，基础设施目录为各中间件的部署/配置副本。

### tiny-file
- **构建**：Maven 多模块（`tiny-file-common/`、`tiny-file-server/`）。
- **依赖**：被 tiny-file-vue 依赖（前端调用其后端 API）。

### tiny-file-vue
- **构建**：Vite + Vue 3 + TypeScript + Tailwind（`package.json`、`vite.config.ts`、`tailwind.config.js`）。
- **依赖关系**：tiny-file 的前端，与 tiny-file 强耦合。
- **状态**：仅 1 次提交（2023-02-13），之后未更新。

### tiny-id
- **构建**：Maven 三模块（`tiny-id-base/`、`tiny-id-common/`、`tiny-id-server/`）+ `doc/`。

### tiny-java
- **构建**：Maven 单模块（`pom.xml` + `src/`），附带 `cmd/` 启动脚本与 `mini_jre/`（内置精简 JRE，占体积大头）。
- **状态**：tiny 系列里最近仍在更新的仓库（2025-12）。

### tiny-python
- **内容**：仅 `tools/` 目录下的工具脚本，无 README、无依赖声明。

### tiny-setup
- **内容**：`tiny-setup/`、`tiny-setup-package/`，离线安装包合集（docker 18/19/20、k8s-rancher 多 master、k8s 单 master v1.20.9–v1.23.5）。
- **体积**：1.3 GB，是 8 个仓库里最大的；README 指向百度网盘（提取码 20uu）作为下载入口。
- **兼容系统**：CentOS 7.0–7.9。

### tiny-vue
- **空仓库**：0 提交、0 文件，2024-09-11 创建后未使用。

### 仓库分组结构树

```text
tiny 系列（8 仓库，默认分支统一 main）
│
├─ 【代码类】适合进 monorepo（合计 ≈ 43 MB）
│   ├─ tiny-java/            Maven 单模块
│   │   ├─ pom.xml  src/  cmd/
│   │   └─ mini_jre/         ← 内置精简 JRE，体积大头
│   ├─ tiny-file/            Maven 多模块
│   │   ├─ tiny-file-common/
│   │   └─ tiny-file-server/
│   ├─ tiny-file-vue/        Vite + Vue3 + TS + Tailwind
│   │   ├─ package.json  vite.config.ts  tailwind.config.js
│   │   └─ （前端，调用 tiny-file 后端 API）
│   ├─ tiny-id/              Maven 三模块
│   │   ├─ tiny-id-base/  tiny-id-common/  tiny-id-server/
│   │   └─ doc/
│   └─ tiny-python/          仅 tools/ 下工具脚本
│
├─ 【大件类】需要单独决策
│   ├─ tiny-basics/          Maven 多模块
│   │   ├─ tiny-basics-api-server-dubbo/
│   │   ├─ tiny-basics-api-server-http/
│   │   ├─ tiny-basics-common/  tiny-basics-core/
│   │   ├─ tiny-basics-kettle-ui/  tiny-basics-ui/
│   │   ├─ document/          ← PDF / JPG / PNG 大文件来源
│   │   └─ eureka/ nacos/ seata/ sentinel/ xxl-job/
│   └─ tiny-setup/           离线安装包合集（1.3 GB）
│       ├─ tiny-setup/
│       ├─ tiny-setup-package/
│       │   └─ docker 18/19/20 · k8s-rancher 多 master · k8s 单 master
│       └─ README → 百度网盘（提取码 20uu）
│
└─ 【空壳】tiny-vue/  0 提交 0 文件
```

图解说明：

- 整个系列可以按「能进 git 的代码类 / 需要单独决策的大件类 / 空壳」三分。
- tiny-basics 的目录里塞了 eureka、nacos、seata、sentinel、xxl-job 这些中间件的部署/配置副本，属于基础设施而非业务代码。
- tiny-setup 内层是 docker 与 k8s 的离线安装包（k8s 单 master 版本覆盖 v1.20.9–v1.23.5），本质是二进制分发物。
- tiny-python 结构最轻，只有 `tools/` 下的脚本，连 README 和依赖声明都没有。

## 三、依赖关系

- `tiny-file-vue` → `tiny-file`（唯一明确的跨仓库依赖）。
- `tiny-basics` / `tiny-id` / `tiny-java` / `tiny-python` / `tiny-setup` 相互独立，无代码依赖。

```mermaid
flowchart LR
    subgraph Front["前端层"]
        TFV["tiny-file-vue"]
    end
    subgraph Back["后端层"]
        TF["tiny-file"]
    end
    subgraph Solo["独立无依赖"]
        TB["tiny-basics"]
        TI["tiny-id"]
        TJ["tiny-java"]
        TP["tiny-python"]
        TS["tiny-setup"]
        TV["tiny-vue<br/>空仓库"]
    end
    TFV -->|调用其后端 API<br/>强耦合| TF
```

图解说明：

- 整张依赖图只有一条边：`tiny-file-vue` → `tiny-file`，前端调用后端 API，二者强耦合。
- 其余 5 个有内容的仓库之间完全没有代码依赖，合并进 monorepo 只是目录归置，不会有顺序约束。
- tiny-vue 是空仓库，既无依赖也无被依赖。
- 因为没有复杂依赖网，monorepo 的模块顺序完全由「体积与许可证」这类非技术因素决定。

## 四、影响合并方案的关键事实

1. **实际有内容的只有 7 个仓库**：tiny-vue 是空仓库，合并时只能留空目录或直接跳过。
2. **总体积约 1.83 GB**：tiny-setup（1.3 GB）+ tiny-basics（488 MB）占 97%；其余 6 个仓库合计约 43 MB。
3. **代码类仓库合计很小**（tiny-file / tiny-id / tiny-file-vue / tiny-java / tiny-python ≈ 43 MB），适合放进同一个 monorepo；tiny-setup 属于二进制离线包，天然不适合进 git。
4. **默认分支统一为 `main`**，历史合并可用 `git subtree add --prefix=<dir> <url> main` 保留原始提交消息。
5. **活跃度分化**：tiny-java 仍在更新（2025-12），tiny-file / tiny-id 停更于 2024，tiny-file-vue 停更于 2023，tiny-basics 停更于 2023。

## 五、待用户确认的方案要点

- monorepo 目录结构（是否用 `tiny/<模块>/`）。
- tiny-setup 是否纳入（建议不纳入，或仅保留脚本、离线包走网盘/发布附件）。
- 是否保留 git 历史（`git subtree` 保留；重新开始则体积可控、仓库更干净）。
- 原 8 个仓库的处置（归档 / 保留 / 删除）——由用户决定，agent 不自行删除。

### 处置决策流程

```mermaid
flowchart TD
    Q0["拿到 8 个仓库"] --> Q1{"tiny-vue 是空仓库?"}
    Q1 -->|是| A1["留空目录或直接跳过"]
    Q1 -->|否 继续| Q2{"tiny-setup 是否纳入?"}
    Q2 -->|"建议不纳入<br/>或仅保留脚本"| A2["离线包走网盘 / 发布附件<br/>不入 git"]
    Q2 -->|纳入| A2b["整仓入 git<br/>体积 +1.3 GB"]
    A2 --> Q3{"是否保留 git 历史?"}
    A2b --> Q3
    Q3 -->|"git subtree add"| A3["保留原始提交消息<br/>体积不可控"]
    Q3 -->|"重新开始"| A4["全新历史<br/>仓库更干净"]
    A3 --> Q4{"原仓库如何处置?"}
    A4 --> Q4
    Q4{"用户决定"}
    Q4 -->|归档 archive| A5["只读冻结<br/>不删除"]
    Q4 -->|保留| A6["维持现状"]
    Q4 -->|删除| A7["用户明确授权后才执行"]
```

图解说明：

- 决策链条是串联的：先处理空仓库 tiny-vue，再决定 big 件 tiny-setup 的去留，然后才谈历史合并方式，最后才是原仓库处置。
- 原文明确建议 tiny-setup 不纳入 monorepo，其离线包走网盘或发布附件，因为 1.3 GB 的二进制本就不适合进 git。
- 历史合并两种路线：`git subtree add --prefix=<dir> <url> main` 保留原始提交消息，重新开始则体积可控、仓库更干净。
- 最后一步「原仓库处置」永远是用户的决定权，agent 不得自行删除。

```text
处置决策速查
  tiny-vue ─────────► 空目录 / 跳过
  tiny-setup ──────► 建议不纳入（脚本可留，离线包走网盘）
  git 历史 ─────────► subtree（保历史） vs 重新开始（体积可控）
  原 8 仓库 ────────► 归档 / 保留 / 删除 —— 由用户决定，agent 不自行删除
```

图解说明：

- 这四行速查就是原文「待用户确认的方案要点」的全部决策点。
- 前三项影响 monorepo 的目录结构与体积，第四项影响原仓库的命运。
- 四项都需要用户点头，agent 的职责是给出建议而不是替用户拍板。
