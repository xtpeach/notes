# todo_list.md — 待办任务清单

> **一句话**：这是交给 AI agent 逐张领取执行的任务清单，当前 T1、T2 两张卡均已完成并归档，整体进入「已完成」状态。

本文件是交给 AI agent 执行的任务清单。每张任务卡自包含，agent 拿到单张卡片即可独立执行。

## 使用说明（给 agent）

- **一次只做一张卡**：按卡片编号领取任务，做完一张再领下一张。
- **执行前**：先读「背景」和「验收标准」，确认理解一致；涉及批量改文件名、删除文件或改写正文超过 10 篇的操作，先向用户确认方案再动手。
- **仓库约定**：
  - 一级目录：`tech/`（技术笔记，含 `tech-skills/` 专业技能、`tech-knowledge/` 专业知识、`tech-roadmap/` 专业路线三个二级目录）、`life/`（人生规划：learning-plan / fun / milestones）、`agent/`（本文件所在目录）
  - `tech-skills/` 下子目录统一为「主题-notes」全小写形式（如 `java-notes`）
  - 所有笔记为 `.md`，文件名全小写，仅含中文、字母、数字、半角连字符与空格；保留 YAML frontmatter（title/notebook/section/source）与 H1 标题
  - 每篇笔记末尾有「## 相关笔记」交叉链接节，改名/移动文件时必须同步更新引用它的链接
  - `readme.md` 是按目录结构生成的索引（含主题统计与学习路线），**目录/文件有任何增删改名都必须同步重新生成**，并验证全部链接可解析
  - 正文语言为简体中文；不编造 URL、API 和版本参数，版本敏感内容标注「以具体版本为准」
- **环境注意**：Windows + git bash，`ls`/`rm`/`find` 不可用，用 Python 或专用工具；控制台 GBK，中文输出写临时 UTF-8 文件再读；git 提交消息用 UTF-8 文件 + `git commit -F`；大小写不敏感文件系统上批量改名用 `git update-index --force-remove` + `git add --pathspec-from-file`
- **完成后**：更新本卡状态复选框并附提交号，提交并 push（提交消息格式：`动词 + 概要`，中文）。

## 任务卡

<!-- 在下面按样例格式追加新任务卡 -->

### 任务卡状态流转

```mermaid
stateDiagram-v2
    [*] --> S0
    state "未开始" as S0
    state "进行中" as S1
    state "待用户确认" as S2
    state "已完成" as S3
    S0 --> S1: agent 领取任务卡
    S1 --> S2: 涉及方案确认<br/>目录结构 / 选材 / 处置
    S2 --> S1: 用户给出确认结论
    S1 --> S3: 全部步骤完成<br/>验收标准满足
    S1 --> S3: 含待用户操作项<br/>已明确记录
    S3 --> [*]: 更新复选框 + 附提交号<br/>提交并 push
    S0 --> [*]: 暂不执行
```

图解说明：

- 任务卡统一使用 `[ ]` / `[x]` 复选框标记状态，标题即 `[x] T1 — ...` 的形式。
- 「进行中」到「待用户确认」是分支最多的环节：T1 的合并方案与原仓库处置、T2 的选材与落库方式都要用户拍板。
- 用户确认后卡片回到「进行中」，直到验收标准全部满足才勾选为 `[x]`。
- 「已完成」还可能带着「待用户操作」项（例如此时还需用户手动上传仓库头像），这类事项要写进状态描述而不能只标完成。

### 任务卡依赖关系

```mermaid
flowchart TD
    Base["仓库规范约定<br/>目录 / 文件名 / frontmatter / readme 重生成"] --> T1
    Base --> T2
    T1["T1 合并 tiny 系列仓库<br/>monorepo"] --> C1["已完成<br/>038db98 / 1e6dfcc（tiny）<br/>be45168（notes）"]
    T2["T2 收集大模型 / 机器学习材料<br/>6 篇笔记落库"] --> C2["已完成<br/>4b8d783"]
    C1 --> Rename["文件名清理 168 处<br/>+ 交叉链接 321 篇"]
    C2 --> Rename
    Rename --> Readme["readme 重生成<br/>336 条链接全部可解析"]
    Readme --> Prof["264 篇笔记专业化重写<br/>df77821"]
    Prof --> Dir["一级目录更名<br/>tech-skills / tech-knowledge / tech-roadmap<br/>e2be6aa"]
    Dir --> Skill["skills 子目录统一 xxx-notes<br/>4fb4aca"]
```

图解说明：

- 两条主线 T1（tiny 系列合并）与 T2（大模型材料收集）并行推进，都建立在同一套仓库规范约定之上。
- T1、T2 完成后汇流到共同的收尾工作：文件名清理、交叉链接补齐、readme 重生成。
- 之后的链路由「264 篇笔记专业化重写 → 一级目录更名 → skills 子目录统一命名」构成，是一串依赖前序结果的全库级重构。
- 图中出现的提交号全部来自原文「已完成」表格，未做补充或推断。

### [x] T1 — 合并 tiny 系列仓库为 tiny 集群 monorepo

- **背景**：GitHub 用户 xtpeach 下有 8 个 tiny- 开头的独立仓库（tiny-basics / tiny-file / tiny-file-vue / tiny-id / tiny-java / tiny-python / tiny-setup / tiny-vue）。项目理念是「tiny 集群」：每个模块功能极小，通过集群化部署组合成庞大系统（类比 Dota 英雄 Tiny——从小石头人不断成长、后期输出爆炸）。需要把这些仓库合并为一个 monorepo，统一品牌形象。
- **要做**：
  1. **调研阶段**：用 GitHub API 逐个读取 8 个仓库的 README、目录结构、默认分支与最近提交，摸清每个项目的技术栈、构建方式与相互依赖（如 tiny-file-vue 依赖 tiny-file）；输出一份「仓库现状对照表」。
  2. **合并方案确认（需用户确认）**：基于对照表给出 monorepo 结构提案（建议根目录为 `tiny/`，每个原仓库作为子目录，如 `tiny/basics/`、`tiny/file/`、`tiny/file/前端` 或 `tiny/file-vue/`、`tiny/id/`、`tiny/java/`、`tiny/python/`、`tiny/setup/`、`tiny/vue/`），并列出保留哪些 git 历史（`git subtree` / `git filter-repo` 合并 vs 重新开始）。**方案先给用户确认再动手**。
  3. **执行合并**：按确认的方案创建新仓库 `tiny`（或用户指定的名字），将 8 个仓库内容迁入；保留各自历史时注意提交消息原样保留。
  4. **统一 README**：编写 monorepo 根 README，阐述「tiny 集群」理念——模块做小、集群做大；包含架构总览（各模块一句话定位 + 相互关系）、快速开始。
  5. **设置项目图标**：头像已下载到本仓库 `agent/tiny-assets/tiny.png`（方形）与 `tiny_full.png`（竖版），选用方形 `tiny.png` 作为 monorepo 仓库头像（用户在 GitHub 仓库 Settings 手动上传，或 agent 提示用户操作），并在 README 中引用该图展示品牌形象。
  6. **收尾**：确认新仓库 CI / 构建可跑通后，原 8 个仓库如何处置（归档 archive 还是删除）由用户决定，agent 不得自行删除。
- **验收**：
  - 新 monorepo 包含全部 8 个模块，目录结构与确认的方案一致；
  - 根 README 含「tiny 集群」理念、架构总览与各模块说明，图片正常显示；
  - 仓库头像为 Dota Tiny 头像；
  - 若保留历史：`git log --follow` 能追溯到原仓库的提交；
  - 原仓库处置（归档/保留/删除）经用户确认，agent 未擅自删除。
- **状态**：已完成。本地 monorepo 已建好并推送：`E:\git\tiny-series`（全新历史，提交 038db98 / 1e6dfcc）→ https://github.com/xtpeach/tiny-series （main 分支），含 tiny-basics / tiny-file / tiny-id / tiny-java / tiny-python / tiny-setup / tiny-vue 七个模块 + 根 README + `docs/tiny.png` + `docs/excluded-binaries.md`；原 tiny-vue 为空仓库未迁入。用户确认的方案：全新开始不带历史；只入库源码、脚本、文档与 1 MB 以下静态资源，大体积二进制（离线安装包、jar、mini_jre、PPT/PDF）不入库。推送时 GitHub Push Protection 拦下 `file/tiny-file-server/.../GoogleDriveCallbackController.java` 中硬编码的 Google OAuth Client ID / Secret，已由用户手动放行。原 8 个仓库经用户确认已全部 archive（只读冻结，未删除）。后续追加：`tiny-file` 以 zfile 5.1.4 为基线整体升级，原 `tiny-file-vue` 独立模块并入为 `tiny-file/tiny-file-vue` 子目录（提交 59c1f8c）。**待用户操作**：在 tiny-series 仓库 Settings 上传 `docs/tiny.png` 作为头像

### [x] T2 — 收集大模型 / 机器学习学习材料到 tech-knowledge

- **背景**：想在 `tech/tech-knowledge/` 下新增大模型与机器学习方向的知识区，素材以 GitHub 上优质的中文/开源学习材料为主，最好是 Markdown 格式、可长期跟读的。
- **要做**：
  1. **调研阶段**：在 GitHub 上搜索大模型（LLM）、机器学习相关的高星学习仓库，优先 Markdown 为主的项目（如 llm-cookbook、ML-Note 类仓库、各高校课程笔记、hands-on 教程等）；每项记录：仓库名、star 数、语言、内容形式（教程/笔记/代码）、更新活跃度、许可证；
  2. **方案确认（需用户确认）**：整理成「候选材料清单」（建议 5–10 个），按主题分组（机器学习基础 / 深度学习 / 大模型 / 应用实践），**清单先给用户挑选确认**；
  3. **落库方式**：与用户确认是「克隆到本地作为子目录」还是「摘录整理成自建笔记」（本仓库现有笔记均为自写 .md，倾向后者；若整仓引入需注意许可证与仓库体积），涉及目录建议：`tech/tech-knowledge/machine-learning/`、`tech/tech-knowledge/llm/`（命名遵循「主题全小写、可含连字符」约定）；
  4. **执行导入**：按确认的方式与清单导入/撰写笔记，保留 frontmatter 规范，文件名全小写；
  5. **收尾**：补齐「## 相关笔记」交叉链接，重新生成 `readme.md` 并验证全部链接可解析。
- **验收**：
  - `tech/tech-knowledge/` 下出现大模型/机器学习相关内容，来源与确认清单一致；
  - 新增笔记符合仓库规范（全小写文件名、frontmatter、交叉链接节）；
  - `readme.md` 重新生成且链接 100% 可解析；
  - 若整仓引入：许可证允许、未引入超大二进制文件。
- **状态**：已完成（4b8d783）。用户确认：沿用「摘录整理成自建笔记」方式，目录 `tech/tech-knowledge/llm/` + `tech/tech-knowledge/machine-learning/`；落地 6 篇笔记（llm：学习路线 / happy-llm 导读 / self-llm 导读；machine-learning：学习路线 / d2l 导读 / 南瓜书导读），readme 已重生成，336 条链接全部可解析

---

## 已完成

| 编号 | 事项 | 完成提交 |
|---|---|---|
| T1–T8 | 文件名清理（168 个尾缀/特殊字符/拼写改名）、cpp 优先级笔记合并、术语修正（25 处）、交叉链接（321 篇）、readme 重生成 | 见 git log |
| T2 | 大模型 / 机器学习学习笔记 6 篇落库，readme 重生成 | 4b8d783 |
| T1 | tiny 系列 8 仓库合并为 tiny-series monorepo，原仓库全部归档 | 038db98 / 1e6dfcc（tiny），be45168（notes） |
| — | 目录结构重建（onenote 提升为一级目录） | a611f13 |
| — | 文件名统一小写 + readme 重写 | 9ec7dcf |
| — | 264 篇笔记专业化重写 | df77821 |
| — | skills 子目录统一 xxx-notes | 4fb4aca |
| — | 一级目录更名 tech-skills / tech-knowledge / tech-roadmap | e2be6aa |

### 整体进度概览

```text
┌─────────┬──────────────────────────────────────────┬────────────────────────┐
│ 编号    │ 事项                                     │ 完成提交               │
├─────────┼──────────────────────────────────────────┼────────────────────────┤
│ T1–T8   │ 文件名清理 / cpp 合并 / 术语修正 /       │ 见 git log             │
│         │ 交叉链接 / readme 重生成                 │                        │
│ T2      │ 大模型 / 机器学习学习笔记 6 篇落库       │ 4b8d783                │
│ T1      │ tiny 系列 8 仓库合并为 tiny-series       │ 038db98 / 1e6dfcc      │
│         │ monorepo，原仓库全部归档                 │ (tiny) / be45168       │
│ —       │ 目录结构重建（onenote 提升为一级目录）   │ a611f13                │
│ —       │ 文件名统一小写 + readme 重写             │ 9ec7dcf                │
│ —       │ 264 篇笔记专业化重写                     │ df77821                │
│ —       │ skills 子目录统一 xxx-notes              │ 4fb4aca                │
│ —       │ 一级目录更名 tech-skills /               │ e2be6aa                │
│         │ tech-knowledge / tech-roadmap            │                        │
└─────────┴──────────────────────────────────────────┴────────────────────────┘
  任务卡 T1 ✔  T2 ✔  →  全部条目均已落地
```

图解说明：

- 表格是上方「已完成」章节的原样映射，编号、事项与提交号一字未改。
- 前两行是任务卡级别的成果（T1、T2），后面六行是跨任务卡的全库级整理工作。
- 提交号涉及两个不同仓库：`038db98 / 1e6dfcc` 属于 tiny monorepo，`be45168` 属于本 notes 仓库。
- 「见 git log」那一行没有具体提交号，因为原文就未给出，属于需要时另行追溯的条目。
