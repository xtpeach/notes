---
title: Idea git 从主分支合并代码
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# Idea git 从主分支合并代码

## 一、背景与问题

在多人协作的项目里，我们通常不会直接在 `master`（或 `main`）分支上写业务代码，而是从主分支拉出一个特性分支（feature branch）进行开发。开发周期可能持续几天到几周，这期间主分支上会被其他同事合入新的提交。于是就出现了一个必须处理的问题：**怎样把主分支上最新的代码合并到自己的开发分支上**，让自己的分支跟上节奏，从而避免最后一次性合并时出现大量冲突。

常见困惑有几种：

- 「我在 IDEA 里点了 Merge，却提示 Already up to date，但主分支明明有新提交」——这是因为没有先更新本地的 `master` 引用，本地的 `master` 还是旧的。
- 「到底该用 Merge 还是 Rebase？」
- 「点了合并之后，代码里出现了一堆 `<<<<<<<` 标记，怎么处理？」
- 「合并的时候把自己的提交弄丢了 / 主分支上多出一条 Merge branch 提交」

本篇笔记就围绕 IDEA（IntelliJ IDEA，JetBrains 旗下的 Java IDE，PyCharm、WebStorm、GoLand 等同属 JetBrains 家族，Git 相关操作基本一致）里的 Git 合并流程，讲清楚原理、步骤、冲突处理和常见坑。**具体菜单文案与按钮位置在不同版本的 IDEA 中可能略有差异，以具体版本为准。**

## 二、核心概念与原理

### 2.1 分支、提交与引用

- **提交（commit）**：一次不可变的快照，用 SHA-1/SHA-256 哈希标识，例如 `ec5be0d`（通常取前 7 位显示）。
- **分支（branch）**：本质只是一个指向某个提交的「可移动指针」，不是目录，也不是文件的拷贝。
- **远程跟踪分支（remote-tracking branch）**：如 `origin/master`，是本地对「上次从远程取回时远程分支状态」的记录。它不会自动更新，必须显式 fetch/pull。
- **HEAD**：指向当前所在分支的指针。

正因为 `origin/master` 是本地缓存，**只执行 Merge 而不先 Fetch，十有八九得到 Already up to date 的结论**，因为 Git 认为 `master`（你本地那个旧的）没变化。

### 2.2 三种「把主分支代码拿过来」的方式

| 方式 | 是否产生新提交 | 历史形态 | 适用场景 |
| --- | --- | --- | --- |
| Merge（合并） | 会产生一条 merge commit（除 fast-forward 外） | 分叉后合并，有「分叉点」 | 公共分支、长期存在的分支、需要保留真实历史 |
| Rebase（变基） | 不产生 merge commit，但**重写**了提交的哈希 | 线性、干净 | 自己的本地/未推送的特性分支 |
| Cherry-pick（拣选） | 会为每个被拣选的提交生成新提交 | 视情况 | 只要某一个/某几个提交 |

GitHub 上一张广为流传的图就是用 `merge`、`rebase`、`squash` 三种策略对比把同一个特性分支并入主分支后历史的差异。

### 2.3 Merge 的两种模式

- **Fast-forward（快进）**：如果当前分支相对于目标分支「没有额外提交」，即当前分支的 tip 是目标分支 tip 的祖先，Git 只需要把指针往前移动，不产生新提交。
- **No-fast-forward**：当两条分支各自都有新提交时，Git 会生成一条新的合并提交（merge commit），它有两个父提交，分别指向两条分支的 tip。

### 2.4 Rebase 的原理与代价

`git rebase master` 做的事是：找到当前分支与 `master` 的共同祖先，把当前分支独有的提交逐个「重放」到 `master` 的最新提交之上。重放会生成**内容相同但哈希不同的新提交**，原提交被丢弃（从分支可达性上消失，但仍暂存在 reflog 里）。

由此带来一条铁律：**不要对已经推送到公共仓库、被他人基于其开发的分支做 rebase**。因为 rebase 改写历史，别人仓库里的旧提交会与你的新提交产生「重复提交」，合并时可能出现一堆冲突和冗余记录。

### 2.5 更新策略：Fetch 与 Pull

- `git fetch`：只下载远程新数据并更新 `origin/*` 引用，**不动你的工作区和当前分支**，是最安全的。
- `git pull` = `git fetch` + `git merge`（默认），也可以配置为 `fetch + rebase`。

在 IDEA 里对应「Update Project」（Ctrl+T / Cmd+T）这个动作，而它具体是 merge 还是 rebase 由 `Settings → Version Control → Git → Update method` 决定（选项为 `Merge`、`Rebase`、`Branch Default`）。

## 三、详细用法：在 IDEA 中把主分支合并到当前分支

### 3.1 标准流程（推荐做法）

假设你在 `feature/order` 分支上，主分支叫 `master`，远程叫 `origin`。

**第 1 步：提交或暂存你手头的工作**

合并前工作区应当是干净的（clean），否则 IDEA 会提示你先 Commit 或 Stash/Shelve。IDEA 提供了两个不同的暂存机制：

- **Stash**：用 Git 自带的 `git stash`，会把未提交改动存起来并还原工作区。
- **Shelve**：IDEA 自己的机制，把改动存到 `.idea/shelf` 目录，**不产生 Git 对象**，不会影响仓库历史，且可以在不同分支之间来回切换而保留。多人协作场景下 Shelf 更方便，因为 Stash 是跟着仓库走的。

**第 2 步：更新主分支引用**

有两种常见做法，任选其一：

- 方式 A：切到 `master` 分支（右下角分支名 → 选择 `master` → Checkout），然后 Ctrl+T 执行 Update，再切回 `feature/order`。
- 方式 B（更推荐）：不用切分支，直接执行 Fetch。菜单 `Git → Fetch`（或 `VCS → Git → Fetch`，取决于版本），这样只更新 `origin/master`，当前分支不动。之后合并时选择 `origin/master` 作为来源。

命令行等价：

```bash
# 只取回远程数据，不改动工作区与当前分支
git fetch origin

# 可选：查看远端与本地的差异
git log --oneline --graph --all --decorate
```

**第 3 步：执行合并**

- 菜单 `Git → Merge Changes…`（旧版本为 `VCS → Git → Merge Changes`）。
- 在弹出的对话框里，从 Branches to merge 列表中选 `origin/master`（或本地 `master`）。
- Strategy 保持 `Merge`（如果要变基则选 `Rebase`）。
- 如果你的分支上有未提交改动，IDEA 会弹出提示，让你在 `Smart merge`（自动 stash 再恢复）和 `Don't stash` 之间选；一般选 `Smart merge`。
- 点 `Merge`。

对应的命令行是：

```bash
# 把 master 的最新内容合并进当前分支
git merge origin/master

# 明确要求不要 fast-forward，强制留下合并记录
git merge --no-ff origin/master
```

执行成功时，IDEA 底部状态栏会提示 `Merged 3 commits from origin/master to feature/order`，日志视图里能看到合并提交。

**第 4 步：推送**

合并后本地分支多出一条合并提交（以及主分支带来的提交），本地分支领先远程，需要推送：

```bash
git push
```

如果这条特性分支只有你自己用，且你走的是 rebase 路线，那么推送需要带 `--force-with-lease`（比 `-f` 安全，若远端有别人新提交会拒绝）：

```bash
git push --force-with-lease
```

### 3.2 用 Rebase 代替 Merge

IDEA 中的变基入口：

- `Git → Rebase…`（或 `VCS → Git → Rebase`），弹窗中 `Onto` 选 `origin/master`，`Branch` 选当前分支，点 `Rebase`。
- 或者更直观：在 Log（Git 日志）视图中选中 `origin/master` 的 tip 提交，右键 `Rebase Current Branch onto Selected`。

命令行：

```bash
git rebase origin/master
```

变基过程中若出现冲突，IDEA 会展示冲突文件列表；解决后点 `Continue Rebase`（等价 `git rebase --continue`），想放弃就点 `Abort Rebase`（等价 `git rebase --abort`，会完整恢复到变基前状态）。变基过程中如果想跳过某个已无变更的提交，对应 `git rebase --skip`。

### 3.3 在 Log 视图里直观操作

IDEA 的 Git 日志（`Git → Show Log` 或 `Alt+9` / `Cmd+9` 打开 Version Control 面板再切到 Log）是最直观的方式：

- 左侧是分支树，可以勾选 `Show All Branches`。
- 右侧是提交列表，顶部是最近提交，按时间倒序。
- 选中任意提交右键，常见动作：
  - `Checkout Revision`：把 HEAD 切到这个提交（detached HEAD 状态）。
  - `Reset Current Branch to Here…`：把当前分支指针挪到这个提交，分 Soft / Mixed / Hard / Keep 四种。
  - `Compare with Local`：与当前工作区比较差异。
  - `Copy Revision Number`：复制完整 SHA。
  - `Cherry-Pick`：把这个提交摘到当前分支。
  - `Revert Commit`：生成一条反向提交。
- 在某条分支的 tip 上右键，还可以 `Merge into Current` / `Rebase Current Branch onto Selected`。

### 3.4 解决合并冲突

当两个分支修改了**同一文件的同一区域**，Git 无法自动决定取舍，就会标记为冲突。命令行表现：

```text
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

**冲突标记的结构**：

```text
<<<<<<< HEAD
Hello!
=======
Hey!
>>>>>>> dev
```

- `<<<<<<< HEAD` 到 `=======` 之间是**当前分支**（你所在分支）的版本。
- `=======` 到 `>>>>>>> dev` 之间是**被合并分支**的版本。
- 需要人工决定保留哪一侧、还是两边都要、还是重新组合。

**IDEA 的冲突解决界面**（三栏对比）：

- 左栏：本地（当前分支）版本。
- 中栏：合并结果（可编辑）。
- 右栏：远端（被合并分支）版本。

用 `Accept Left` / `Accept Right` / `Accept Both` 按钮，或直接在中栏手改，改完点 `Apply` / `Mark as Resolved`。全部冲突解决完后点 `Merge` / `Continue`，IDEA 会自动生成合并提交。

命令行手改冲突的流程：

```bash
# 1. 查看哪些文件冲突
git status

# 2. 打开文件手工清理冲突标记（删掉 <<<<<<< ======= >>>>>>> 三类行）

# 3. 标记为已解决
git add README.md

# 4. 完成合并（不要自己写 merge message 时用 --no-edit）
git commit --no-edit

# 若想放弃本次合并，回到合并前状态
git merge --abort
```

变基中遇到冲突，流程同理，但结尾是 `git rebase --continue`，放弃是 `git rebase --abort`。

**实用技巧**：如果确定某一侧完全正确，可以用「策略性合并」：

```bash
# 冲突时一律采用我们（当前分支）的版本
git merge -X ours origin/master

# 冲突时一律采用对方（被合并分支）的版本
git merge -X theirs origin/master
```

注意 `-X ours/-X theirs` 只对**内容冲突**生效，不会自动处理「删除/修改」这类结构性冲突；且含义是「冲突区域」，不是整份文件取一侧。用 `git checkout --ours <file>` / `git checkout --theirs <file>` 才能整份文件取某一侧（只能在合并/变基进行中用，结束后 `--ours/--theirs` 无意义）。

### 3.5 合并前的差异预演

动手合并前，先看看会带进来什么：

```bash
# 主分支上有哪些提交是我分支上没有的
git log --oneline feature/order..origin/master

# 反过来：我分支上有哪些提交是主分支没有的
git log --oneline origin/master..feature/order

# 只看文件级差异
git diff --stat feature/order origin/master

# 三方合并预演（不落盘），看看会不会冲突
git merge-tree $(git merge-base feature/order origin/master) feature/order origin/master
```

`git merge-tree` 在较新的 Git 版本中可以直接用旧式三参数形式做「虚拟合并」，只输出结果不动工作区；更新的版本还提供了 `--write-tree` 等选项，具体以具体版本为准。

## 四、典型示例

### 示例 1：完整的一次「主分支 → 特性分支」合并

```bash
# 0. 确认当前分支和工作区状态
$ git status
On branch feature/order
nothing to commit, working tree clean

# 1. 取回远端最新数据（不会改动当前分支）
$ git fetch origin
From https://github.com/example/shop
   a1b2c3d..f4e5d6c  master     -> origin/master

# 2. 看看主分支比我多了什么
$ git log --oneline HEAD..origin/master
f4e5d6c (origin/master) fix: 修正订单金额精度
9c8b7a6 feat: 新增优惠券接口

# 3. 合并
$ git merge origin/master
Merge made by the 'ort' strategy.
 coupon/CouponService.java | 42 ++++++++++++++++++++++++++++++++++++++++++
 order/OrderService.java   |  3 +-
 2 files changed, 43 insertions(+), 2 deletions(-)

# 4. 推送
$ git push
To https://github.com/example/shop
   0d1e2f3..7a8b9c0  feature/order -> feature/order
```

要点说明：第 2 步的 `HEAD..origin/master` 是「差集」语法，含义是「在 origin/master 上但不在 HEAD 上的提交」。合并后本地多出一条 merge commit，push 之后远端 `feature/order` 也带上这条记录。

### 示例 2：用 rebase 得到线性历史

```bash
$ git fetch origin
$ git rebase origin/master
First, rewinding head to replay your work on top of it...
Applying: feat: 订单列表分页
Applying: fix: 分页边界条件

# 若已推送过，需要强推（用 with-lease 更安全）
$ git push --force-with-lease
```

`Applying:` 表示每个提交被重新应用。若中间冲突，Git 会停住，提示：

```text
CONFLICT (content): Merge conflict in order/OrderService.java
error: could not apply 1a2b3c4... feat: 订单列表分页
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
```

### 示例 3：cherry-pick 只取一个提交

```bash
# 把主分支上某条修复单独摘到当前分支
$ git cherry-pick f4e5d6c
[feature/order 3d4e5f6] fix: 修正订单金额精度
 1 file changed, 2 insertions(+), 2 deletions(-)
```

IDEA 中对应 Log 视图右键 `Cherry-Pick`。注意 cherry-pick 复制的是**改动**，生成的是新哈希的提交；原提交与新提交 Git 层面互相独立。

## 五、常见问题与注意事项

### 5.1 点 Merge 后提示 Already up to date

原因：本地 `master` / `origin/master` 没有更新。解决办法：先 Fetch（或 Update Project），再 Merge。检查方式：

```bash
git branch -vv            # 看本地分支与远程的追踪关系
git log --oneline -1 origin/master
git log --oneline -1 master
```

### 5.2 No tracked branch configured for the current branch

说明当前分支没有关联的 upstream，pull 时不知道从哪拉。解决：

```bash
git branch --set-upstream-to=origin/feature/order feature/order
```

或推送时指定：

```bash
git push -u origin feature/order
```

### 5.3 合并把工作区未提交的改动搅乱

合并前一定先 Commit / Stash / Shelve。IDEA 的 Merge 对话框遇到 dirty working tree 会弹出 `Smart merge` 选项，它会自动 stash 再 pop，但若 pop 时冲突反而更麻烦。稳妥做法：先提交（或 `git stash push -u`，`-u` 表示连未跟踪文件一起暂存）。

### 5.4 不小心在 `master` 上直接 Merge 了特性分支

如果还没推送，`git merge --abort` 可撤销正在进行的合并；若合并已完成，用 reflog 找回：

```bash
git reflog                       # 找到合并前的 HEAD，例如 HEAD@{1}
git reset --hard HEAD@{1}
```

已推送的则需要用 `git revert -m 1 <merge-commit>` 生成反向提交（`-m 1` 指定保留第一父提交即主分支一侧），而不是强推。

### 5.5 分支保护（protected branch）导致无法强推

GitHub / GitLab 通常对 `master` 设保护，禁止 force push。此时只能走「revert」路线，而不是 reset + force push。具体策略以仓库设置为准。

### 5.6 合并后 IDEA 显示大量无改动文件

常见原因是换行符（CRLF/LF）差异或文件模式（filemode）差异。Windows 上建议配置：

```bash
# 检出时不转换，提交时统一转为 LF（仓库侧统一由 .gitattributes 决定）
git config --global core.autocrlf true

# 关闭权限位比较，避免跨平台误报
git config --global core.fileMode false
```

更推荐用 `.gitattributes` 明确声明（`* text=auto`），把规则随仓库走。

### 5.7 合并提交信息不规范 / 想改合并策略

- 想让 `pull` 默认走 rebase：`git config --global pull.rebase true`；或在 IDEA `Settings → Version Control → Git → Update method` 选 `Rebase`。
- 想禁止 fast-forward、强制留合并记录：`git config --global merge.ff false`。
- 想让 pull 遇到分叉时报错而不是自动合并：`git config --global pull.ff only`。

### 5.8 关于 `--no-ff` 与团队约定

很多团队的约定是「特性分支合入主分支必须用 `--no-ff」，以保留分支边界，便于日后整体回滚一个特性」。这属于流程约定而非技术必需，应以团队规范为准。

### 5.9 Rebase 的绝对禁忌

- 已经推送且有他人基于其工作的分支：**不要 rebase**。
- 公共分支（`master`/`develop`）：**不要 rebase**。
- rebase 过程中不要中途做别的事；如果乱了，先 `git rebase --abort`，再从 reflog 里找回状态。

## 六、小结

1. **先更新引用，再合并**：`fetch` 是最安全的第一步；IDEA 里对应 Update Project 或 `Git → Fetch`。
2. **Merge 保历史、Rebase 保线性**：公共分支用 merge，自己的未共享分支可用 rebase；rebase 会重写哈希，推送要 `--force-with-lease`。
3. **冲突是正常的**：Git 不会替你猜；用三栏对比界面或手工清理标记，`git add` 后再 commit/continue，`--abort` 随时可退。
4. **动手前先预演**：`git log A..B`、`git diff --stat`、`git merge-tree` 都能提前看清风险。
5. **保命手段是 reflog**：几乎所有「合并搞错了」都能用 `git reflog` + `git reset` 找回。
6. 合并是团队协作的高频操作，**流程约定（是否 rebase、是否 --no-ff、是否 squash）比命令本身更重要**，务必与团队保持一致。

## 相关笔记

- [git clone 失败](git%20clone%20%E5%A4%B1%E8%B4%A5.md)
- [git 删除文件](git%20%E5%88%A0%E9%99%A4%E6%96%87%E4%BB%B6.md)
- [git 环境安装(linux)](git%20%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85%28linux%29.md)
- [git使用教程](git%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B.md)
- [git工作常用命令](git%E5%B7%A5%E4%BD%9C%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4.md)
