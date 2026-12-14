# T1 — tiny 系列仓库现状对照表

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

## 三、依赖关系

- `tiny-file-vue` → `tiny-file`（唯一明确的跨仓库依赖）。
- `tiny-basics` / `tiny-id` / `tiny-java` / `tiny-python` / `tiny-setup` 相互独立，无代码依赖。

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
