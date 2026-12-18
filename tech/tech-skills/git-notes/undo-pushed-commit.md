---
title: 撤销已经push的commit
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# 撤销已经push的commit

> **一句话**：本地提交随便撤（reset），已推送的提交要分清「别人有没有拉过」——拉过就 revert，没拉过才考虑 reset + 强推。

## 一、背景与问题

写代码时常会遇到「提交错了，想撤回」的情况：

- 提交信息写错了（把 `fix` 写成 `feat`、漏了 issue 号）；
- 把不该提交的东西提交了（调试代码、`console.log`、本地配置文件、密钥、编译产物）；
- 提交到了错误的分支（把特性代码提交到了 `master`）；
- 提交里引入了 bug，需要在别人拉走之前撤掉；
- 提交还没写完就顺手 `git commit` + `git push` 了，想继续改完再一起提交。

这里的关键区分是：**提交（commit）只落在本地仓库；推送（push）才让它出现在远程仓库。** 两者的撤回难度完全不同：

- 只 commit 到本地：随便撤（reset / amend），因为没人见过；
- 已经 push 到远程：撤起来要小心，因为**别人可能已经拉取过**。

原笔记记录了两种场景的 IDEA 图形化操作 + 命令行配合：

1. **commit 到本地撤回**：提交历史里右键 `Reset Current Branch to Here`，选 `Mixed`，代码回到未提交状态；
2. **push 到远程仓库的撤回**：Copy Revision Number → Reset HEAD（Hard）→ `git push -f` 强制提交。

下面把原理、每种方式的适用边界、以及更安全的替代方案讲清楚。**IDEA 的菜单文案与按钮位置在不同版本中可能略有差异，以具体版本为准。**

## 二、核心概念与原理

### 2.1 三个区域

```text
工作区 (working tree)  →  暂存区 (index/stage)  →  本地仓库 (HEAD)  →  远程仓库 (origin)
        git add                    git commit                git push
```

撤回的本质是「让指针退回去」，但要决定**退回后改动留在哪一层**。

```text
   工作区          暂存区          本地仓库        远程仓库
  ┌───────┐      ┌───────┐      ┌───────┐     ┌───────┐
  │ 磁盘  │─add─▶│ index │─commit▶│ HEAD  │─push▶│origin │
  │ 文件  │◀─────│       │◀──────│       │◀─────│       │
  └───────┘      └───────┘      └───────┘     └───────┘
     ▲              ▲              ▲             ▲
     │              │              │             │
  restore       reset --mixed   reset --soft   push / revert
  （只动一层）   （动两层）      （动指针）    （动远端）

  ── 撤回跨度越大，丢的东西越多 ─────────────────────▶
```

图解说明：

- 撤回命令按「向左回退几层」排列：跨度越小越安全，`--hard` 直接回退三层，把未提交改动也一并抹掉。
- **远端是独立的一层**：本地 reset 之后远端毫不知情，必须再 `push`（或强推）才会生效。
- 判断某个操作危不危险，就看它一次动了多少层、有没有动到别人也看得到的那一层。

### 2.2 `git reset` 的四种类型

| 类型 | 分支指针 | 暂存区 | 工作区 | 未提交改动 |
| --- | --- | --- | --- | --- |
| `Soft` | 退回 | 不变 | 不变 | 保留（仍在暂存区） |
| `Mixed`（默认） | 退回 | 重置 | **不变** | 保留（变回未暂存） |
| `Hard` | 退回 | 重置 | **重置** | **全部丢失** |
| `Keep` | 退回 | 重置 | 保留未冲突部分 | 冲突部分丢失 |

IDEA 的 `Reset Current Branch to Here` / `Reset HEAD` 对话框里的 `Reset Type` 就是这四个。

```text
重置前：  C1 ── C2 ── C3 ── C4 ←HEAD   工作区里有 C3/C4 的改动

         分支指针      暂存区        工作区         改动去哪了
         ────────      ──────        ──────         ──────────
 Soft      退到 C2      不变          不变          全在暂存区，直接可 commit
 Mixed     退到 C2      重置          不变          回到工作区，需重新 add
 Hard      退到 C2      重置          重置          全部消失（危险）
 Keep      退到 C2      重置          保留无冲突的   与目标冲突的那部分丢失

   ※ 四种模式移动指针的幅度完全一样，区别只在「改动被留在哪一层」
   ※ 真正丢数据的只有 Hard（以及 Keep 里冲突的那部分）
```

图解说明：

- 四个选项的**指针行为完全相同**，选哪个只决定「被撤回的改动留在暂存区、留在工作区，还是直接扔掉」。
- 因此「想重新组织提交」选 Soft/Mixed，「确认不要这些改动」才选 Hard。
- Keep 是折中：它会保护你工作区里与目标提交不冲突的改动，只丢掉会造成冲突的那部分。

### 2.3 `reset` 与 `revert` 的根本区别

- **`reset`**：移动分支指针，**改写历史**。原来那条提交从分支上消失（但短期留在 reflog 里）。适合**本地、未推送**的提交。
- **`revert`**：新增一条「反向提交」，**追加历史**。原提交还在，历史里能看到「提交 A」和「撤销 A」。适合**已推送、可能被他人拉取**的提交。

已 push 的提交到底能不能 reset？**能，但需要强推（force push），属于改写公共历史**，只有在「该分支只有你在用、且你确认没人基于它工作」时才安全。如果分支是 `master`/`main` 这类公共分支，通常有保护规则禁止强推，只能用 revert。

```text
初始：   C1 ── C2 ── C3     master / origin/master 都在 C3
                        ▲  ← 错误提交就是 C3

【reset + 强推】改写历史
         C1 ── C2 ── C3（不可达）
                  ▲
           master ─┘   ← 本地指针退到 C2
           然后 git push -f → 远端也退到 C2
         后果：别人手里的 C3 变成「孤儿」，下次 push 会被拒，需要重新对齐

【revert】追加历史
         C1 ── C2 ── C3 ── C3'
                              ▲
                        master ┘   ← C3' 是「撤销 C3」的反向提交
         后果：别人 pull 后平滑前进，历史连续，谁都不会出问题
```

图解说明：

- reset 是**擦除**（把提交从分支上摘掉），revert 是**追加**（新增一条抵消作用的提交）；历史长度一个变短一个变长。
- 擦除必须强推，强推会让所有已拉取的人进入「远端比本地旧」的状态，需要人工对齐。
- 追加只需要普通 push，代价是历史里永远留着「提交 A」和「撤销 A」两条记录。

### 2.3.1 三种撤回方式的风险对比

| 方式 | 是否改写历史 | 是否需要强推 | 对已拉取的同事 | 改动是否保留 |
| --- | --- | --- | --- | --- |
| `reset --soft` / `--mixed` | 是（本地） | 否（未推送时） | 无影响（还没推） | 保留 |
| `reset --hard` | 是 | 已推送则需要 | 灾难（提交消失） | 全部丢弃 |
| `revert` | 否 | 否 | 无影响 | 生成反向提交 |
| `commit --amend` | 是（改写最后一条） | 已推送则需要 | 灾难（哈希变化） | 保留 |
| `git rm --cached` + 重新提交 | 否（追加） | 否 | 无影响 | 仅停止跟踪，历史里仍在 |

图解说明：

- 表里唯一「既安全又适合公共分支」的是 `revert`，代价是历史里多一条反向提交。
- `amend` 常被误认为无害，但它和 reset 一样会**改写哈希**，在公共分支上与强推是同一类风险。
- `git rm --cached` 不是撤回而是「以后不再跟踪」，历史里的敏感内容仍在，必须配合撤销凭据本身。

### 2.4 强推的风险与 `--force-with-lease`

`git push -f` 的问题是：它会**无条件覆盖**远端分支。如果在你上次 fetch 之后，有同事推了新提交，你的强推会把他的提交直接抹掉，而他本地还留着——这就是灾难现场。

`--force-with-lease`（Git 1.8.5+）更安全：它会先检查「远端分支是否还停留在我上次看到的位置」，如果有人推过新提交，就拒绝推送并报错：

```text
! [rejected]        main -> main (stale info)
error: failed to push some refs to 'https://github.com/example/shop.git'
```

因此**推荐用 `--force-with-lease` 代替 `-f`**。

## 三、详细用法

### 3.1 场景一：commit 到本地撤回（原笔记记录的做法）

原笔记：**打开提交历史记录，选中要回退的版本右键，点击「Reset Current Branch to Here」，然后选中「Mixed」，点击 Reset 后，之前 commit 的代码会在本地显示为未提交的。修改之后继续正常提交即可。**

完整操作：

1. 打开 IDEA 的 Git 日志视图（`Git → Show Log`，或 `Alt+9` / `Cmd+9` 打开 Version Control 面板后切到 Log 标签）。
2. 在提交列表里**选中要回退到的那个提交**（注意是「目标版本」，即你想让分支指针停在的位置，不是要撤销的那条）。
3. 右键 → `Reset Current Branch to Here…`。
4. 弹出对话框，`Reset Type` 选 `Mixed`。
5. 点 `Reset`。

结果：分支指针回到目标提交；之前那几条提交的改动**不会丢失**，而是回到工作区、显示为未暂存（IDEA 的 Local Changes 里能看到）。你修改完再正常 commit + push 即可。

对应的命令行：

```bash
# 撤销最近 1 次提交，改动保留在工作区（未暂存）
git reset --mixed HEAD~1

# 撤销最近 3 次提交
git reset --mixed HEAD~3

# 撤销到指定提交
git reset --mixed 3d4e5f6

# 撤销最近 1 次提交，改动保留在暂存区（已 add 状态）
git reset --soft HEAD~1

# 撤销并丢弃所有改动（危险）
git reset --hard HEAD~1
```

`--soft` 与 `--mixed` 怎么选：

- 想把多次提交合成一次重新提交 → `--soft`（改动已在暂存区，直接 `git commit` 即可）；
- 想把改动重新挑选、拆分成多次提交 → `--mixed`（改动未暂存，`git add -p` 逐块挑选）。

### 3.2 场景二：push 到远程仓库的撤回（原笔记记录的做法）

原笔记：**需要 IDEA 和 git 指令配合使用。**

**1、选中要回退到的分支（提交），右键「Copy Revision Number」**——这一步是拿到目标提交的完整 SHA。

**2、然后调出「Reset Head」窗口，项目名上 → 右击 → git → Repository → Reset HEAD**：

- `Reset Type`：`Hard`
- `To Commit`：粘贴第 1 步拷贝的 Revision Number
- 点击 `Reset` 后，之前提交的代码会丢失，**需要做好本地备份**；做完该操作以后远程仓库的提交记录还存在，需用 git 指令强制提交到远程仓库。

**3、`git push -f` 强制提交**——打开项目所在位置，打开 git bash here，执行 `git push -f`，远程仓库的提交记录就没有了。

对应的命令行全流程：

```bash
# 0. 先备份（重要！）
git branch backup-before-reset

# 1. 确认要回退到的目标提交
git log --oneline -5
# f4e5d6c (HEAD -> feature/order, origin/feature/order) fix: 错误的提交
# 9c8b7a6 feat: 新增订单列表

# 2. 本地硬重置到目标提交
git reset --hard 9c8b7a6
# HEAD is now at 9c8b7a6 feat: 新增订单列表

# 3. 强推覆盖远端（推荐 with-lease）
git push --force-with-lease origin feature/order
# 或
git push -f origin feature/order
```

输出：

```text
 + f4e5d6c...9c8b7a6 feature/order -> feature/order (forced update)
```

`(forced update)` 就是强推成功的标志。

```mermaid
sequenceDiagram
    participant W as 工作区
    participant L as 本地分支 feature/order
    participant O as origin/feature/order
    participant T as 同事
    Note over L,O: 初始：本地与远端都在 f4e5d6c（错误提交）
    L->>L: git branch backup-before-reset（先备份）
    L->>L: git reset --hard 9c8b7a6
    Note over L: HEAD is now at 9c8b7a6
    Note over O: 远端仍是 f4e5d6c，此时本地落后于远端
    L->>O: git push --force-with-lease
    alt 远端没有别人的新提交
        O-->>L: + f4e5d6c...9c8b7a6 (forced update) ✅
    else 同事在此期间推过新提交
        O-->>L: ! [rejected] (stale info) ❌
        Note over L: 必须先 fetch 看清别人的提交再决定
    end
    T->>O: 同事下次 push
    O-->>T: ! [rejected] non-fast-forward
    Note over T: 需要 fetch + reset --hard origin/<branch> 对齐
```

图解说明：

- 强推本质是「让远端指向一个更旧的提交」，所以本地状态从「落后」变成「强行覆盖」。
- `--force-with-lease` 的保护点是「远端是否还停在我上次看到的位置」；有人插了提交就拒绝，避免误抹。
- 强推成功后**同事一定会撞墙**：他们的本地还留着被撤掉的提交，需要手工对齐，务必提前通知。

### 3.3 更安全的做法：用 revert 撤销已推送的提交

如果这个分支是公共分支（`master`、`develop`），或者你不确定有没有人拉过，**不要强推**，改用 revert：

```bash
# 撤销最近一次提交（生成一条反向提交）
git revert --no-edit HEAD

# 撤销指定提交
git revert --no-edit f4e5d6c

# 撤销一个区间（不含起点）
git revert --no-edit 9c8b7a6..f4e5d6c

# 撤销合并提交（-m 指定保留哪一侧父提交）
git revert --no-edit -m 1 <merge-sha>

# 常规推送即可
git push
```

输出：

```text
[feature/order 7a8b9c0] Revert "fix: 错误的提交"
 1 file changed, 1 insertion(+), 5 deletions(-)
```

历史会变成：

```text
7a8b9c0 Revert "fix: 错误的提交"   ← 新增的反向提交
f4e5d6c fix: 错误的提交           ← 原提交仍在
9c8b7a6 feat: 新增订单列表
```

好处：**任何已经拉取过 `f4e5d6c` 的人都不会出问题**，他们 pull 后会得到一条撤销提交，历史是连续的。

### 3.4 只改提交信息（内容不变）

如果只是提交信息写错了，**不需要 reset**，用 amend：

```bash
# 修改最近一次提交的信息（不改动内容）
git commit --amend -m "fix: 修正订单金额精度问题"

# 顺便把漏掉的文件补进上一次提交
git add forgotten-file.txt
git commit --amend --no-edit

# 已推送的，需要强推
git push --force-with-lease
```

IDEA 中：在 Log 里选中最近一次提交，右键 `Edit Commit Message`（部分版本在 Commit 对话框里勾 `Amend commit`）。

### 3.5 提交了不该提交的文件（密钥、构建产物）

**如果内容含密钥/凭据，光是撤回提交是不够的**——提交虽然从分支上消失，但对象仍在仓库里，且可能已被 CI 缓存、被别人拉走。正确处理顺序：

```bash
# 1. 立刻让凭据失效（在平台撤销 token / 改密码），这是第一步

# 2. 从索引中移除该文件，但保留本地文件
git rm --cached config/secret.json
echo "config/secret.json" >> .gitignore
git commit -m "chore: 移除误提交的密钥文件并加入忽略列表"
git push

# 3. 如果必须彻底清历史（高危），用 git filter-repo（官方推荐，filter-branch 已不推荐）
#    具体用法以其文档为准
```

第 2 步只是「以后不再跟踪」，历史里那条提交仍然含密钥；第 3 步才能真正从历史中抹除，需要所有协作者重新克隆。任何情况下，**先撤销凭据本身**是最重要的。

### 3.6 提交到了错误的分支

```bash
# 1. 在错误分支上 reset 掉
git switch master
git reset --hard HEAD~1

# 2. 到正确分支上 cherry-pick 过来
git switch feature/order
git cherry-pick <刚才那条提交的 sha>    # 强推前 sha 可从 reflog 拿到
```

IDEA 里对应 Log 视图右键 `Cherry-Pick`，配合 `Reset Current Branch to Here`。

### 3.7 撤回后如何找回（原笔记强调「需要做好本地备份」）

原笔记特别提醒：`Hard` 重置后「之前提交的代码会丢失，需要做好本地备份」。这很有必要，因为：

- `git reset --hard` 会**直接丢弃未提交的改动**，reflog 只记录 HEAD 的移动，**记录不了从未提交过的工作区内容**；
- 已提交的内容可以从 reflog 找回，但有时间窗口（默认可达 90 天、不可达 30 天，具体以版本与 gc 配置为准）。

备份的几种方式：

```bash
# 方式 1：打一个备份分支（最简单、最可靠）
git branch backup-before-reset

# 方式 2：打标签
git tag backup-20261214

# 方式 3：stash 工作区改动（针对未提交内容）
git stash push -u -m "重置前备份"

# 方式 4：把工作区改动导出成补丁文件
git diff > backup.patch
git diff --staged >> backup.patch
```

```mermaid
flowchart TD
    A[准备执行 Hard 重置 / 强推] --> B{要备份的是已提交内容还是未提交改动?}
    B -->|已提交| C[git branch backup-before-reset<br/>最简单最可靠]
    B -->|未提交| D{改动想留在仓库里还是导出?}
    D -->|留在仓库| E[git stash push -u -m 备份<br/>之后可 pop]
    D -->|导出成文件| F[git diff > backup.patch<br/>+ --staged 追加]
    C --> G[执行危险操作]
    E --> G
    F --> G
    G --> H{出问题了?}
    H -->|提交找不回来| I[git reflog<br/>找哈希后 reset --hard / cherry-pick]
    H -->|未提交改动丢了| J[reflog 救不回<br/>只能靠之前的 stash/patch]
    H -->|reflog 也过期| K[git fsck --lost-found<br/>最后手段，不保证成功]
    I --> L[恢复完成]
    J --> L
    K --> L
```

图解说明：

- 备份分两类：**已提交内容**靠分支/标签留引用即可，**未提交改动**必须 stash 或导出补丁——这是唯一无法靠 reflog 找回的部分。
- `git branch backup-before-reset` 成本为零（只是一个指针），是最推荐的「无悔操作」。
- 一旦 `git gc` 清理了不可达对象，reflog 与 fsck 都可能失效，所以**备份永远比补救便宜**。

已经 reset 之后如何抢救：

```bash
git reflog
# 9c8b7a6 HEAD@{0}: reset: moving to 9c8b7a6
# f4e5d6c HEAD@{1}: commit: fix: 错误的提交     ← 想找回的就是它

# 恢复到这条提交
git reset --hard f4e5d6c
# 或只把它捞出来
git cherry-pick f4e5d6c
# 或看内容
git show f4e5d6c
```

如果 reflog 也过期了，可以试 `git fsck --lost-found` 找悬空对象（dangling commit/blob），但这属于最后手段，成功率不保证。

### 3.8 IDEA 里的相关入口速查

| 目的 | IDEA 操作 |
| --- | --- |
| 撤销本地提交、保留改动 | Log → 选中目标提交 → 右键 `Reset Current Branch to Here` → `Mixed` |
| 撤销本地提交、丢弃改动 | Log → 选中目标提交 → 右键 `Reset Current Branch to Here` → `Hard` |
| 指定哈希重置 | 项目名右键 → Git → Repository → Reset HEAD → 填 To Commit |
| 复制提交哈希 | Log → 选中提交 → 右键 `Copy Revision Number` |
| 修改最近一次提交信息 | Log → 右键最近提交 → `Edit Commit Message` |
| 追加内容到最近一次提交 | Commit 对话框勾 `Amend commit` |
| 安全撤销已推送提交 | Log → 选中提交 → 右键 `Revert Commit` |
| 把某条提交搬到当前分支 | Log → 选中提交 → 右键 `Cherry-Pick` |
| 查看 HEAD 移动历史 | Log → 右键 → `Show Reflog`（或命令行 `git reflog`） |

## 四、典型示例

### 示例 1：本地提交撤回（改动保留）

```bash
$ git log --oneline -3
f4e5d6c (HEAD -> feature/order) fix: 调试用的打印语句
9c8b7a6 feat: 新增订单列表
3d4e5f6 chore: 初始化项目

$ git reset --mixed HEAD~1
Unstaged changes after reset:
M       src/order/OrderService.java

$ git status
On branch feature/order
Changes not staged for commit:
        modified:   src/order/OrderService.java

$ git diff                       # 可以看到调试打印仍在工作区
# 手工删掉调试语句后重新提交
$ git add -A && git commit -m "feat: 新增订单列表（清理调试语句）"
```

说明：`--mixed` 下改动回到**未暂存**状态，所以 `git status` 显示在 `Changes not staged for commit` 下。

### 示例 2：已推送提交撤回（强推路线）

```bash
$ git log --oneline -3
f4e5d6c (HEAD -> feature/order, origin/feature/order) fix: 错误的提交
9c8b7a6 feat: 新增订单列表
3d4e5f6 chore: 初始化项目

# 备份
$ git branch backup-before-reset

# 重置
$ git reset --hard 9c8b7a6
HEAD is now at 9c8b7a6 feat: 新增订单列表

# 强推（with-lease 更安全）
$ git push --force-with-lease origin feature/order
Enumerating objects: 7, done.
Writing objects: 100% (7/7), 1.02 KiB | 1.02 MiB/s, done.
To https://github.com/example/shop.git
 + f4e5d6c...9c8b7a6 feature/order -> feature/order (forced update)
```

说明：`(forced update)` 表示远端分支被强制回退。**执行前必须确认：该分支只有你在用，且没有人已经基于 `f4e5d6c` 开发。**

### 示例 3：已推送提交撤回（revert 路线，公共分支首选）

```bash
$ git log --oneline -3
f4e5d6c (HEAD -> main, origin/main) fix: 错误的提交
9c8b7a6 feat: 新增订单列表
3d4e5f6 chore: 初始化项目

$ git revert --no-edit f4e5d6c
[main 7a8b9c0] Revert "fix: 错误的提交"
 1 file changed, 1 insertion(+), 5 deletions(-)

$ git log --oneline -3
7a8b9c0 (HEAD -> main) Revert "fix: 错误的提交"
f4e5d6c fix: 错误的提交
9c8b7a6 feat: 新增订单列表

$ git push
```

说明：历史是**追加**的，原提交仍在，任何已拉取的人 pull 后都能平滑衔接。

### 示例 4：本地 3 个提交合并成 1 个

```bash
$ git log --oneline -4
c3d4e5f fix: 细节调整 2
b2c3d4e fix: 细节调整 1
a1b2c3d feat: 新增订单列表
9c8b7a6 chore: 初始化项目

$ git reset --soft HEAD~3
$ git commit -m "feat: 新增订单列表"
[feature/order e5f6a7b] feat: 新增订单列表
 3 files changed, 60 insertions(+)

$ git log --oneline -2
e5f6a7b (HEAD -> feature/order) feat: 新增订单列表
9c8b7a6 chore: 初始化项目
```

说明：`--soft` 之后三个提交的改动都在暂存区，一次 commit 就合成一条。注意 `HEAD~3` 表示「往前数 3 个提交」，不含它本身。

### 示例 5：IDEA + 命令行配合（对应原笔记流程）

```text
1. IDEA Log 视图 → 选中目标提交 → 右键 Copy Revision Number
   得到例如：9c8b7a6e5f4d3c2b1a0987654321fedcba987654
2. 项目名右键 → Git → Repository → Reset HEAD
   Reset Type: Hard
   To Commit : 9c8b7a6e5f4d3c2b1a0987654321fedcba987654
   点击 Reset
3. 在项目目录打开 Git Bash
   $ git push -f
```

## 五、常见问题与注意事项

```mermaid
flowchart TD
    A[我要撤回一个提交] --> B{提交推送到远端了吗?}
    B -->|没有，只在本地| C{改动还要吗?}
    C -->|要，重新组织后提交| D[reset --soft<br/>改动在暂存区]
    C -->|要，重新挑选拆开| E[reset --mixed<br/>改动回工作区 + add -p]
    C -->|不要| F[reset --hard<br/>先备份!]
    B -->|推了| G{这个分支别人在用吗?}
    G -->|不确定 / 是公共分支| H[revert<br/>追加反向提交]
    G -->|确定只有我，且无保护规则| I[备份 → reset --hard → push --force-with-lease]
    H --> J[git push 普通推送]
    A2[只是提交信息写错] --> K[git commit --amend<br/>未推送时安全]
    K --> L{已推送?}
    L -->|是| M[必须强推<br/>风险同 reset]
    L -->|否| N[安全]
    A3[误提交了密钥] --> O[第一步永远是撤销凭据本身]
    O --> P[git rm --cached + .gitignore]
    P --> Q[必要时 filter-repo 清历史]
```

图解说明：

- 主干只有两个判断：**推没推**、**别人用不用**；这两问决定是走 reset 还是 revert。
- 「只改提交信息」看似无害，但已推送的 amend 同样要强推，风险与 reset 完全同级。
- 敏感信息误提交是**唯一一个顺序不能颠倒**的场景：先撤销凭据，再谈清理历史。

1. **该用 reset 还是 revert？** 判断标准只有一个：**这个提交有没有别人可能已经拉走**。没有 → reset；有或不确定 → revert。
2. **`Hard` 之后代码丢了**——`--hard` 丢弃的是**未提交**的改动，无法用 reflog 找回。执行前先 `git branch backup` 或 `git stash -u`。已提交的内容可以用 reflog 找回。
3. **强推把别人的提交冲掉了**——`git push -f` 的风险。用 `--force-with-lease` 可以在远端有新提交时拒绝你。
4. **分支保护禁止强推**——`master`/`main` 通常有保护规则，强推会被拒（`protected branch hook declined`）。此时只能用 revert，不要绕过保护。
5. **撤回后别人的本地还是旧的**——强推后，协作者本地仍保有被撤回的提交；他们下次 push 会被拒绝（non-fast-forward），需要 `git pull --rebase` 或 `git fetch && git reset --hard origin/<branch>` 对齐。**务必提前通知**。
6. **撤回 commit 不等于删除数据**——提交从分支上消失后，对象仍在 `.git/objects` 里，直到 `git gc` 清理。含敏感信息的提交被「撤回」后仍可能被恢复，**密钥类问题必须先撤销凭据本身**，再考虑用 `git filter-repo` 清历史。
7. **误删 reflog / 超期**——reflog 有保留期，救回要趁早；团队协作中不要指望它长期兜底。
8. **重置到了错误的提交**——用 `git reflog` 找到之前的 HEAD，`git reset --hard HEAD@{1}` 恢复。
9. **Reset 之后 IDEA 显示大量「未提交」改动**——这是 `--mixed`/`--soft` 的预期行为，改动被保留了；检查无误后重新 commit 即可。
10. **`git push -f` 提示 `Everything up-to-date` 却远端没变**——多半是你 reset 到的提交和远端一致（比如 reset 到远端 tip），或分支名/远端名写错。用 `git log --oneline origin/feature/order` 确认远端实际状态。
11. **多个提交要一起撤回**——`git reset --hard <目标 sha>` 一次到位；或 revert 区间 `git revert --no-commit A..B` 后统一提交一条。
12. **撤销 merge 提交**——`git revert` 需要 `-m 1`（或 `-m 2`）指明保留哪一侧父提交，否则报错。
13. **GitHub/GitLab 上仍能看到撤回的提交**——即使强推，平台可能在 PR、Activity、Events 里保留痕迹（具体以平台为准）。不要把「撤回」当作「从未存在」。
14. **不要在共享分支上随手 `git commit --amend` + 强推**——amend 同样改写哈希，效果与 reset 一样危险。

## 六、小结

- 区分两个阶段：**本地 commit 撤回**（安全，用 reset）；**已 push 撤回**（需谨慎，用 revert 或 reset + 强推）。
- **本地撤回**：IDEA `Reset Current Branch to Here` → `Mixed`（或命令行 `git reset --mixed HEAD~1`），改动保留为未提交，改完重新提交。
- **已推送撤回（原笔记做法）**：Copy Revision Number → `Reset HEAD`（Hard）→ `git push -f`；**务必先备份**（`git branch backup-before-reset`）。
- **更安全的强推**：`git push --force-with-lease`，远端有他人新提交时会拒绝。
- **公共分支首选 revert**：不改写历史，已拉取的协作者不受影响；撤销合并提交要加 `-m 1`。
- **改提交信息用 `--amend`**，比 reset 更直接。
- **敏感信息误提交**：先撤销凭据，再 `git rm --cached` + `.gitignore`，必要时用 `git filter-repo` 清历史。
- **reflog 是最后一道保险**，但有时间窗口，且救不回未提交过的改动——**备份永远比补救便宜**。
- 平台保护规则、IDEA 菜单文案、Git 选项可用性会随版本变化，**以具体版本为准**。

```mermaid
mindmap
  root((撤销已推送提交))
    本地撤回
      IDEA Reset Current Branch to Here
      选 Mixed 保留改动
      命令行 reset --mixed HEAD~1
      改完重新提交
    已推送撤回
      Copy Revision Number
      Reset HEAD 选 Hard
      git push -f
      优先用 --force-with-lease
    安全替代
      revert 追加反向提交
      公共分支首选
      撤销合并要 -m 1
      amend 只改信息
    备份
      git branch backup-before-reset
      git tag
      git stash push -u
      git diff > patch
    抢救
      git reflog 找哈希
      reset --hard / cherry-pick
      fsck --lost-found 兜底
      未提交改动救不回
    敏感信息
      先撤销凭据
      git rm --cached
      写进 gitignore
      filter-repo 清历史
    协作影响
      强推后同事会被拒
      需 fetch + reset --hard 对齐
      提前通知
      保护分支禁止强推
```

图解说明：

- 七个分支覆盖全部场景，**判断顺序是「本地/已推送 → 安全替代 → 备份 → 抢救」**。
- 「备份」与「抢救」是一对：备份做在前面成本几乎为零，抢救做在后面成功率随时间衰减。
- 「协作影响」是最容易被忽略的一支——撤回不是单机操作，它会改变所有已拉取者的状态。

## 相关笔记

- [git clone 失败](git-clone-failure.md)
- [git 删除文件](git-delete-file.md)
- [git 环境安装(linux)](git-install-linux.md)
- [git使用教程](git-tutorial.md)
- [git工作常用命令](git-work-commands.md)
