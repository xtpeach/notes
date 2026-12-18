---
title: 合并
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# 合并

> **一句话**：merge / rebase / cherry-pick 是「把改动搬过来」，reset / revert 是「把改动撤掉」，fetch / pull 是「和远端同步」，reflog 是「后悔药」。

## 一、背景：为什么要「合并」

拥有多个分支是很方便的，这样可以将不同的新修改互相隔离开，而且还能确保你不会意外地向生产代码推送未经许可或破损的代码修改。但一旦这些修改得到了批准许可，我们就需要将其部署到我们的生产分支中！

于是就有了两类动作：

- **把主分支的新改动拿过来**（让特性分支跟上主分支）——常用 `git merge` 或 `git rebase`；
- **把特性分支的成果并回主分支**——常用 `git merge`、`git rebase` 或「squash 合并」。

本篇笔记按原笔记的顺序，把 Git 里这一族「把改动搬来搬去」的命令一次讲清：merge（fast-forward / no-fast-forward）、rebase、interactive rebase、reset（软/硬）、revert、cherry-pick、fetch、pull、reflog。它们之间容易混淆，但只要抓住一条主线就清楚了：

> **merge/rebase/cherry-pick 是「把改动搬过来」；reset/revert 是「把改动撤掉」；fetch/pull 是「和远端同步」；reflog 是「后悔药」。**

## 二、核心概念与原理

### 2.1 提交图与指针

Git 的历史是一个有向无环图（DAG）。每个提交记录了：

- 一个指向文件树快照的指针；
- 一个或多个父提交（普通提交 1 个，合并提交 2 个或更多）；
- 作者、提交者、时间戳、提交信息。

分支只是「指向某个提交的指针」，`HEAD` 指向当前所在分支。理解这一点后，「合并」就只是**移动指针或新增提交**而已。

```text
                C3 ◀── feature
               ╱
   C0 ── C1 ── C2 ◀── master
               ╲
                C4 ── C5 ◀── hotfix
                        ▲
                       HEAD（当前在 hotfix 上）

   每个提交记录：tree（快照）+ parent(s) + 作者 + 时间 + 提交信息
   普通提交 1 个 parent，合并提交 2 个以上 parent
```

图解说明：

- 历史是**有向无环图（DAG）**，不是一条直线；「分叉」只是因为有提交的 parent 指向同一个祖先。
- 分支名（`master`/`feature`/`hotfix`）都只是贴在提交上的可移动标签，创建分支 = 新增一个标签，零拷贝。
- HEAD 有两种形态：指向分支（正常）或直接指向某个提交（detached HEAD），后者提交后容易「丢失」。

### 2.2 三方合并（three-way merge）

当两条分支各自都有新提交时，Git 做的是三方合并：

1. 找两条分支 tip 的**最近共同祖先**（merge base，`git merge-base A B`）；
2. 比较 base、ours（当前分支）、theirs（被合并分支）三份快照；
3. 对每个差异区域判断：只有一侧改了 → 采用该侧；两侧改成一样 → 采用；两侧改得不同 → **冲突**，交由人工裁决。

这也是为什么「双方改的是文件的不同区域」时 Git 能自动合并——三方合并是按差异区域判断的，不是按文件整体。

```mermaid
flowchart TD
    B[共同祖先 base<br/>git merge-base A B] --> O[ours<br/>当前分支]
    B --> T[theirs<br/>被合并分支]
    O --> D{逐块比较 base→ours / base→theirs}
    T --> D
    D -->|只有一侧改了| E[采用改的那一侧]
    D -->|两侧改成一样| F[采用该结果]
    D -->|两侧改得不同| G[冲突<br/>写入 &lt;&lt;&lt;&lt; ==== &gt;&gt;&gt;&gt; 标记]
    G --> H[人工裁决后 git add + commit]
```

图解说明：

- 「三方」指的是 **base / ours / theirs** 三份快照；没有 base 就无法判断「这行到底是谁改的」。
- 判断粒度是**差异块**而不是整个文件，所以两个分支改同一个文件的不同区域照样能自动合并。
- 只有「同一区域两侧都改了且改得不一样」才产生冲突；「只有一侧改」和「两侧改成一样」都不冲突。

### 2.3 Fast-forward 与 No-fast-forward 的判据

判据只有一条：**当前分支的 tip 是否为被合并分支 tip 的祖先**。

- 是祖先（当前分支没有「额外提交」）→ 可以 fast-forward；
- 不是祖先（当前分支有自己独有的提交）→ 只能 no-fast-forward，生成合并提交。

可以用下面的命令预先判断：

```bash
# 当前分支 tip 是否为 origin/master 的祖先（无输出=是祖先，可 ff）
git merge-base --is-ancestor HEAD origin/master && echo "可 fast-forward"
```

### 2.4 merge 与 rebase 的本质差异

| 维度 | merge | rebase |
| --- | --- | --- |
| 是否改写已有提交 | 否 | **是**（重新生成新哈希的提交） |
| 是否产生合并提交 | 通常产生 | 不产生 |
| 历史形态 | 有分叉、有合并点，真实反映并行开发 | 线性、干净，看不出曾有分叉 |
| 冲突解决次数 | 一次性解决 | 可能每个被重放的提交都要解决一次 |
| 对公共分支是否安全 | 安全 | **不安全**（会改写他人可能已基于的历史） |

一句话：**merge 忠实记录历史，rebase 修饰历史。**

```text
起点：A ── B ── C          master 走到 C
          ╲
           D ── E          feature 有 D、E

【merge（在 master 上 git merge feature）】
   A ── B ── C ────── M        M 是合并提交，父提交 = C 与 E
          ╲         ╱
           D ── E ──
   → 历史里能清楚看到「曾经有个 feature 分支」

【rebase（在 feature 上 git rebase master）】
   A ── B ── C ── D' ── E'    D、E 被复制成 D'、E'（哈希已变）
                          ▲
                     feature
   → 历史是一条直线，看不出曾经分叉；但 D、E 已被「遗弃」
```

图解说明：

- merge 生成的新提交 M **只多一个节点**，原有提交一个不动；rebase 则是**把原有提交整个换掉**，哈希全部改变。
- 因此 merge 的历史是「安全的、可共享的」，rebase 的历史是「只在本地成立的」。
- 经验法则：**拉别人的改动用 rebase（在自己的分支上），把成果交出去用 merge（到公共分支上）**。

## 三、详细用法

### 3.1 合并（Merge）：git merge

可将一个分支的修改融入到另一个分支的一种方式是执行 `git merge`。Git 可执行两种类型的合并：**fast-forward** 和 **no-fast-forward**。现在你可能分不清，但我们马上就来看看它们的差异所在。

#### Fast-forward（`--ff`）

在当前分支相比于我们要合并的分支没有额外的提交（commit）时，可以执行 fast-forward 合并。Git 很懒，首先会尝试执行最简单的选项：fast-forward！这类合并**不会创建新的提交**，而是会将我们正在合并的分支上的提交直接合并到当前分支。

完美！现在，我们在 dev 分支上所做的所有改变都合并到了 master 分支上。那么 no-fast-forward 又是什么意思呢？

```bash
# 切到目标分支
git switch master

# 合并 dev（满足条件时自动 fast-forward）
git merge dev
```

输出典型形态：

```text
Updating 3d4e5f6..9c8b7a6
Fast-forward
 src/index.js | 12 ++++++++++++
 1 file changed, 12 insertions(+)
```

`Fast-forward` 这行就是标志；没有 `Merge made by ...` 这一行，说明没有生成合并提交。

> 即使满足 fast-forward 条件，也可以强制生成合并提交，用 `git merge --no-ff dev`——很多团队约定「特性分支合入主分支必须留合并记录」，便于日后整体回滚一个特性。

#### No-fast-forward（`--no-ff`）

如果你的当前分支相比于你想要合并的分支没有任何提交，那当然很好，但很遗憾现实情况很少如此！如果我们在当前分支上提交我们想要合并的分支不具备的改变，那么 git 将会执行 no-fast-forward 合并。

使用 no-fast-forward 合并时，Git 会在当前活动分支上创建新的 **merging commit**。这个提交的父提交（parent commit）即指向这个活动分支，也指向我们想要合并的分支！

没什么大不了的，完美的合并！现在，我们在 dev 分支上所做的所有改变都合并到了 master 分支上。

```bash
git switch master
git merge --no-ff dev -m "merge: 合入 dev 的订单模块"
```

输出：

```text
Merge made by the 'ort' strategy.
 src/order.js | 25 +++++++++++++++++++++++++
 1 file changed, 25 insertions(+)
```

合并提交有两个父提交，可以用下面的命令确认：

```bash
git log --graph --oneline --decorate -5
git cat-file -p HEAD | head -5     # 会看到两行 parent
```

`ort` 是 Git 2.34 起的默认合并策略（此前默认是 `recursive`），两者都能处理「多个共同祖先」的情况；另有 `ours`/`theirs` 属于 `-s` 级别的策略（整次合并只取一侧），而 `-X ours`/`-X theirs` 属于策略**选项**（只在冲突区域取一侧），两者名字像但作用范围完全不同，不要混淆。

#### 合并冲突

尽管 Git 能够很好地决定如何合并分支以及如何向文件添加修改，但它并不总是能完全自己做决定。当我们想要合并的两个分支的**同一文件中的同一行代码**上有不同的修改，或者一个分支删除了一个文件而另一个分支修改了这个文件时，Git 就不知道如何取舍了。

在这样的情况下，Git 会询问你想要保留哪种选择？假设在这两个分支中，我们都编辑了 `README.md` 的第一行。

如果我们想把 dev 合并到 master，就会出现一个合并冲突：你想要标题是 `Hello!` 还是 `Hey!`？

当尝试合并这些分支时，Git 会向你展示冲突出现的位置。我们可以手动移除我们不想保留的修改，保存这些修改，再次添加这个已修改的文件，然后提交这些修改。

完成！尽管合并冲突往往很让人厌烦，但这是合理的：**Git 不应该瞎猜我们想要保留哪些修改。**

冲突标记的结构（HEAD 一侧在上）：

```text
<<<<<<< HEAD
Hello!
=======
Hey!
>>>>>>> dev
```

- `<<<<<<< HEAD` 到 `=======`：**当前分支**（ours）的版本；
- `=======` 到 `>>>>>>> dev`：**被合并分支**（theirs）的版本。

处理流程：

```bash
git merge dev
# Auto-merging README.md
# CONFLICT (content): Merge conflict in README.md
# Automatic merge failed; fix conflicts and then commit the result.

git status                      # 查看哪些文件未合并（both modified）
# 手工编辑 README.md，删掉标记行，保留想要的内容

git add README.md               # 标记为已解决
git commit --no-edit            # 完成合并（--no-edit 沿用默认合并信息）

# 或者放弃合并，回到合并前
git merge --abort
```

可选的省事做法：

```bash
# 冲突区域一律取「我们」（当前分支）的版本
git merge -X ours dev

# 冲突区域一律取「他们」（被合并分支）的版本
git merge -X theirs dev

# 整份文件取某一侧（只在合并进行中有效）
git checkout --ours  README.md
git checkout --theirs README.md
```

注意 `-X ours` 的语义是「**冲突区域**用我们的」，而不是「整个合并结果用我们的」；要整体只要我们这一侧，得用策略 `git merge -s ours dev`（它会生成一个合并提交，但内容完全等于当前分支，俗称「假合并」，用于记录「我已知晓对方分支，但不采用其内容」）。

```mermaid
stateDiagram-v2
    [*] --> 干净: git switch master
    干净 --> 合并中: git merge dev
    合并中 --> 已完成: 无冲突，自动生成合并提交
    合并中 --> 冲突中: CONFLICT (content)
    冲突中 --> 冲突中: 手改文件，或整份取一侧
    冲突中 --> 待提交: git add 标记已解决
    待提交 --> 已完成: git commit --no-edit
    冲突中 --> 干净: git merge --abort
    已完成 --> [*]
```

图解说明：

- 冲突发生的那一刻，仓库停在「合并进行中」状态：HEAD 尚未移动，工作区里是带标记的文件，`.git/MERGE_HEAD` 记录着对方 tip。
- 这个状态下有三个出口：**add+commit 前进**、**--abort 完全回退**、**继续手改**；不存在「什么都不做就退出」。
- `git status` 在此状态下会把冲突文件列为 `both modified`，是判断「还剩几个冲突」的唯一可靠依据。

### 3.2 变基（Rebasing）：git rebase

我们刚看到可通过执行 `git merge` 将一个分支的修改应用到另一个分支。另一种可将一个分支的修改融入到另一个分支的方式是执行 `git rebase`。

`git rebase` 会将当前分支的提交**复制**到指定的分支之上。

完美，现在我们在 dev 分支上获取了 master 分支上的所有修改。

变基与合并有一个重大的区别：**Git 不会尝试确定要保留或不保留哪些文件。我们执行 rebase 的分支总是含有我们想要保留的最新近的修改！**这样我们不会遇到任何合并冲突，而且可以保留一个漂亮的、线性的 Git 历史记录。

（更准确地说：rebase 是「逐个重放提交」，冲突可能出现在重放某个提交时，但只要解决一次就能继续，不会像合并那样产生「谁对谁错」的取舍难题；而且变基后历史是线性的，日后合并到主分支时往往能 fast-forward。）

上面这个例子展示了在 master 分支上的变基。但是，在更大型的项目中，你通常不需要这样的操作。`git rebase` 在为复制的提交创建新的 hash 时会**修改项目的历史记录**。

如果你在开发一个 feature 分支并且 master 分支已经更新过，那么变基就很好用。你可以在你的分支上获取所有更新，这能防止未来出现合并冲突。

```bash
# 把当前分支（feature）的提交重放到 origin/master 之上
git fetch origin
git switch feature
git rebase origin/master
```

输出：

```text
First, rewinding head to replay your work on top of it...
Applying: feat: 新增订单列表
Applying: fix: 列表分页边界
Successfully rebased and updated refs/heads/feature.
```

冲突时的处理：

```bash
# 解决冲突后
git add <file>
git rebase --continue

# 跳过当前提交（通常用于该提交已被上游包含，改动为空）
git rebase --skip

# 放弃变基，完整恢复原状
git rebase --abort
```

变基后如果分支已推送过，需要强推；推荐用 `--force-with-lease`（若远端有别人新提交会拒绝，比 `-f` 安全）：

```bash
git push --force-with-lease
```

**rebase 的铁律**：不要对已经推送到公共仓库、且可能被别人基于其开发的分支做变基；不要对公共分支（`master`/`develop`）做变基。

### 3.3 交互式变基（Interactive Rebase）

在为提交执行变基之前，我们可以修改它们！我们可以使用交互式变基来完成这一任务。交互式变基在你当前开发的分支上以及想要修改某些提交时会很有用。

在我们正在 rebase 的提交上，我们可以执行以下 6 个动作：

- **reword**：修改提交信息；
- **edit**：修改此提交；
- **squash**：将提交融合到前一个提交中；
- **fixup**：将提交融合到前一个提交中，不保留该提交的日志消息；
- **exec**：在每个提交上运行我们想要 rebase 的命令；
- **drop**：移除该提交。

```mermaid
mindmap
  root((rebase -i<br/>六个动作))
    保留内容
      pick
        原样重放
      reword
        改提交信息
    停下来改
      edit
        停下用 commit --amend
        可趁机拆分提交
    合并到上一个
      squash
        保留两条信息
      fixup
        丢弃本条信息
    插入命令
      exec
        每条提交后跑命令
        测试失败即停
      break
        在此处暂停
    直接删除
      drop
        该提交不再出现
```

图解说明：

- 六类动作可以分成四组：**原样保留**（pick/reword）、**停下加工**（edit）、**融进上一个**（squash/fixup）、**剔除或插入**（drop/exec/break）。
- squash 与 fixup 的唯一区别是**要不要保留被合并那条的信息**；要留痕迹选 squash，要干净选 fixup。
- `exec` 是把「跑测试」嵌进重放流程的钩子；`break` 只是暂停，方便你手工检查中间状态。

很棒！这样我们就能完全控制我们的提交了。如果你想要移除一个提交，只需 drop 即可。

如果你想把多个提交融合到一起以便得到清晰的提交历史，那也没有问题！

交互式变基能为你在 rebase 时提供大量控制，甚至可以控制当前的活动分支。

```bash
# 整理最近 5 个提交
git rebase -i HEAD~5

# 从与 master 分叉之后的所有提交开始整理（推荐）
git rebase -i origin/master

# 从指定提交之后开始
git rebase -i <sha>^
```

编辑器里会看到（顺序自上而下是从旧到新，与 `git log` 的倒序相反）：

```text
pick 1a2b3c4 feat: 新增订单列表
pick 2b3c4d5 fix: 列表分页边界
pick 3c4d5e6 chore: 调整样式
pick 4d5e6f7 fix: 样式细节
pick 5e6f7a8 docs: 补充注释

# Rebase onto 9c8b7a6 .. 5e6f7a8
#
# Commands:
# p, pick <commit>   = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit>   = use commit, but stop for amending
# s, squash <commit> = meld into previous commit, keep message
# f, fixup <commit>  = like squash, but discard this commit's message
# x, exec <command>  = run command using shell after each commit
# b, break           = stop here
# d, drop <commit>   = remove commit
```

几个实用场景：

```text
# 场景 A：把 3、4 两个「样式」提交合成一个
pick 1a2b3c4 feat: 新增订单列表
pick 2b3c4d5 fix: 列表分页边界
pick 3c4d5e6 chore: 调整样式
fixup 4d5e6f7 fix: 样式细节        # 丢弃该提交信息，融进上一个

# 场景 B：保留两个提交信息，合并成一条多段信息
pick 3c4d5e6 chore: 调整样式
squash 4d5e6f7 fix: 样式细节

# 场景 C：改最后一条提交信息
reword 5e6f7a8 docs: 补充注释

# 场景 D：删除某个提交
drop 4d5e6f7 fix: 样式细节

# 场景 E：每个提交后跑测试，测试失败就停下
pick 1a2b3c4 feat: 新增订单列表
exec npm test
pick 2b3c4d5 fix: 列表分页边界
exec npm test
```

`edit` 的用法稍微特殊：变基会停在该提交上，你可以 `git commit --amend` 改它，或再补一个提交，然后 `git rebase --continue`。

```bash
# 停住后
git commit --amend                 # 修改提交内容或信息
git rebase --continue

# 也可以趁机拆一个提交（配合 git reset）
git reset HEAD^                    # 撤销该提交，改动回到工作区
# 分批 git add / git commit 拆成多个提交
git rebase --continue
```

如果整理过程中乱套了，`git rebase --abort` 可以放弃；已经完成才发现整理错了，用 `git reflog` + `git reset --hard HEAD@{n}` 恢复。

### 3.4 重置（Resetting）：git reset

当我们不想要之前提交的修改时，就会用到这个命令。也许这是一个 WIP 提交或者可能是引入了 bug 的提交，这时候就要执行 `git reset`。

`git reset` 能让我们不再使用当前台面上的文件，让我们可以控制 **HEAD 应该指向的位置**。

`git reset` 的三个关键参数决定「指针移动后，工作区与暂存区怎么处理」：

| 参数 | HEAD/分支指针 | 暂存区（index） | 工作区 | 丢弃改动 |
| --- | --- | --- | --- | --- |
| `--soft` | 移动 | **不变** | **不变** | 不丢 |
| `--mixed`（默认） | 移动 | 重置为 HEAD | **不变** | 不丢（但需重新 add） |
| `--hard` | 移动 | 重置为 HEAD | **重置为 HEAD** | **全部丢弃** |
| `--keep` | 移动 | 重置 | 保留未冲突改动 | 丢弃与目标提交冲突的改动 |
| `--merge` | 移动 | 重置 | 保留未冲突改动 | 同上，语义偏向合并中断后的清理 |

补充：`git reset` 的完整语法是 `git reset [--soft|--mixed|--hard|--merge|--keep] [<mode>] [<commit>]`，不带路径时移动分支指针；**带路径**时（如 `git reset HEAD file.js` 或 `git reset -- file.js`）只更新暂存区，等价于「取消暂存」（unstage），这是 `git reset` 的第二重身份。

```text
        HEAD/分支指针        暂存区 index        工作区 working tree
           ┌───┐              ┌───┐               ┌───┐
 --soft    │ ✗ │              │ = │               │ = │   只动指针，改动全在暂存区
 --mixed   │ ✗ │              │ ✗ │               │ = │   指针+暂存区回退，改动回到工作区
 --hard    │ ✗ │              │ ✗ │               │ ✗ │   三层全回退，改动彻底消失

        ✗ = 被重置到目标提交    = = 保持不变
```

图解说明：

- 三种模式是**同一件事（移动指针）的三个力度**：动一层、动两层、动三层。
- 真正危险的不是移动指针（提交还能靠 reflog 找回），而是 `--hard` 连带重置工作区——那部分改动从没被提交过，谁也救不回。
- 不带路径的 `git reset` 移动分支；带路径的 `git reset <file>` 只把该文件从暂存区撤回工作区，**不会移动分支**，这是最容易混淆的第二重身份。

#### 软重置

软重置会将 HEAD 移至指定的提交（或与 HEAD 相比的提交的索引），而**不会移除该提交之后加入的修改**！

假设我们不想保留添加了一个 `style.css` 文件的提交 `9e78i`，而且我们也不想保留添加了一个 `index.js` 文件的提交 `035cc`。但是，我们确实又想要保留新添加的 `style.css` 和 `index.js` 文件！这是软重置的一个完美用例。

输入 `git status` 后，你会看到我们仍然可以访问在之前的提交上做过的所有修改。这很好，这意味着我们可以修复这些文件的内容，之后再重新提交它们！

```bash
git reset --soft HEAD~2      # 撤销最近 2 次提交，改动全部留在暂存区

git status
# Changes to be committed:
#   new file:   style.css
#   new file:   index.js
```

适用场景：**合并多个提交**（配合再次 commit）、**重新组织提交**、**改错提交信息但想保留内容**。

#### 硬重置

有时候我们并不想保留特定提交引入的修改。不同于软重置，我们应该再也无需访问它们。Git 应该直接将整体状态直接重置到特定提交之前的状态：**这甚至包括你在工作目录中和暂存文件上的修改**。

Git 丢弃了 `9e78i` 和 `035cc` 引入的修改，并将状态重置到了 `ec5be` 的状态。

```bash
git reset --hard ec5be
# HEAD is now at ec5be 初始提交

# 丢弃工作区所有未提交改动（含未跟踪文件需另加 clean）
git reset --hard HEAD
git clean -fd        # -f 强制，-d 连目录，-x 连被忽略文件一起清
```

**`--hard` 是破坏性操作**，未提交的改动无法通过常规手段找回（reflog 只记录 HEAD 的移动，不记录未提交的工作区内容）。执行前请确认，或先 `git stash` 备份。

`--keep` 是更安全的替代：它会移动指针、重置暂存区，但**保留工作区中未与目标提交冲突的改动**，只有会冲突的才丢弃。

### 3.5 还原（Reverting）：git revert

另一种撤销修改的方法是执行 `git revert`。通过对特定的提交执行还原操作，我们会创建一个**包含已还原修改的新提交**。

假设 `ec5be` 添加了一个 `index.js` 文件。但之后我们发现其实我们再也不需要由这个提交引入的修改了。那就还原 `ec5be` 提交吧！

完美！提交 `9e78i` 还原了由提交 `ec5be` 引入的修改。在撤销特定的提交时，`git revert` 非常有用，同时**也不会修改分支的历史**。

```bash
git revert ec5be
# 会打开编辑器让你确认还原信息，默认是 "Revert "原提交信息""
# This reverts commit ec5be....

git revert --no-edit ec5be     # 不打开编辑器，直接用默认信息
git revert -n ec5be            # 只改工作区/暂存区，不自动提交，方便一次还原多个后统一提交
```

`git revert` 与 `git reset` 的根本区别：

- `reset` **改写历史**（移动指针），适合本地未推送的提交；
- `revert` **追加历史**（新增反向提交），适合**已推送**、甚至已被他人拉取的提交。

在受保护分支（如 `master`）上撤销已发布内容时，`revert` 几乎是唯一选择。

撤销**合并提交**要指定保留哪一侧父提交：

```bash
git revert -m 1 <merge-sha>     # -m 1 表示保留第一父提交（即合并前当前分支一侧）
```

`-m` 是 `--mainline` 的缩写，不加会报错：`error: commit <sha> is a merge but no -m option was given`。一般撤销「把 feature 合进 master」这类合并时，用 `-m 1`（master 一侧）。

还原一串连续提交可以给范围：

```bash
git revert --no-edit HEAD~3..HEAD        # 依次还原最近 3 个（生成 3 条还原提交）
git revert --no-commit HEAD~3..HEAD      # 先全部还原到工作区，最后统一提交一条
```

### 3.6 拣选（Cherry-picking）：git cherry-pick

当一个特定分支包含我们的活动分支需要的某个提交时，我们对那个提交执行 cherry-pick！对一个提交执行 cherry-pick 时，我们会在活动分支上创建一个新的提交，其中包含由拣选出来的提交所引入的修改。

假设 dev 分支上的提交 `76d12` 为 `index.js` 文件添加了一项修改，而我们希望将其整合到 master 分支中。我们并不想要整个 dev 分支，而只需要这个提交！

现在 master 分支包含 `76d12` 引入的修改了。

```bash
git switch master
git cherry-pick 76d12

# 一次拣多个
git cherry-pick 76d12 a1b2c3d

# 拣一个区间（不包含起点）
git cherry-pick 76d12^..9c8b7a6
```

输出：

```text
[master 3d4e5f6] feat: 为 index.js 添加订单校验
 1 file changed, 8 insertions(+)
```

冲突时的处理：

```bash
git add <file>
git cherry-pick --continue
# 或
git cherry-pick --abort

# 注意：cherry-pick 没有 --skip 的等价物用于跳过，冲突后只能 continue 或 abort
# 若该提交改动已存在（空提交），可用
git cherry-pick --skip
```

常见场景：把 hotfix 从 `release` 分支摘到 `master`；把某个 PR 里的一条提交单独带到另一个分支；救回误删分支上的某个提交（配合 `git reflog` 找到哈希）。

注意：cherry-pick 复制的是**改动**，生成的是**新哈希的新提交**，原提交与新提交在 Git 层面互不相干（Git 没有「这俩是同一个改动」的内建概念），日后双向合并时可能出现重复改动。

### 3.7 取回（Fetching）：git fetch

如果你有一个远程 Git 分支，比如在 GitHub 上的分支，当远程分支上包含当前分支没有的提交时，可以使用取回。比如当合并了另一个分支或你的同事推送了一个快速修复时。

通过在这个远程分支上执行 `git fetch`，我们就可在本地获取这些修改。**这不会以任何方式影响你的本地分支：fetch 只是单纯地下载新的数据而已。**

现在我们可以看到自上次推送以来的所有修改了。这些新数据也已经在本地了，我们可以决定用这些新数据做什么了。

```bash
git fetch origin                  # 取回 origin 的所有分支
git fetch origin master           # 只取回 master
git fetch --all                   # 取回所有远端
git fetch --prune                 # 同时清理远端已删除的远程跟踪分支
git fetch --tags                  # 同时取回标签
git fetch --depth=1 origin        # 浅克隆（只取最近 1 层历史），CI 场景常用
```

`fetch` 之后数据在哪里？在 `refs/remotes/origin/*`（远程跟踪分支）里，你的 `master`、工作区、暂存区都**没有**变化。此时可以放心地比较：

```bash
git log --oneline HEAD..origin/master      # 远端有、我没有的提交
git diff HEAD origin/master                # 与远端的差异
git log --oneline origin/master..HEAD      # 我有、远端没有的提交
```

**推荐习惯**：先用 `fetch` + `diff/log` 看清差异，再决定 `merge` 还是 `rebase`，比直接 `pull` 更可控。

### 3.8 拉取（Pulling）：git pull

尽管 `git fetch` 可用于获取某个分支的远程信息，但我们也可以执行 `git pull`。**`git pull` 实际上是两个命令合成了一个：`git fetch` 和 `git merge`。**当我们从来源拉取修改时，我们首先是像 `git fetch` 那样取回所有数据，然后最新的修改会自动合并到本地分支中。

很好，我们现在与远程分支完美同步了，并且也有了所有最新的修改！

```bash
git pull                       # = fetch + merge
git pull --rebase              # = fetch + rebase（保持线性历史）
git pull --ff-only             # 只能 fast-forward，否则报错（最保守，推荐用于脚本）
git pull --no-ff               # 即使能 ff 也生成合并提交
git pull origin master         # 指定远端与分支
```

把默认行为改成 rebase：

```bash
git config --global pull.rebase true
```

让 pull 遇到分叉时直接失败（由你手动决定怎么处理），也是常见的稳妥配置：

```bash
git config --global pull.ff only
```

`git pull` 在 Git 2.27 之前如果没有配置 `pull.rebase` 会打印一长串警告（`You are not currently on a branch` / `warning: pull.rebase not set`），属于正常提示，按需配置即可。

### 3.9 Reflog

每个人都会犯错，但犯错其实没啥！有时候你可能感觉你把 git repo 完全搞坏了，让你想完全删了了事。

`git reflog` 是一个非常有用的命令，可以展示已经执行过的所有动作的日志。包括合并、重置、还原，基本上包含你对你的分支所做的任何修改。

如果你犯了错，你可以根据 reflog 提供的信息通过重置 HEAD 来轻松地重做！

假设我们实际上并不需要合并原有分支。当我们执行 `git reflog` 命令时，我们可以看到这个 repo 的状态在合并前位于 `HEAD@{1}`。那我们就执行一次 `git reset`，将 HEAD 重新指向在 `HEAD@{1}` 的位置。

我们可以看到最新的动作已被推送给 reflog。

```bash
git reflog
# ec5be0d (HEAD -> master) HEAD@{0}: merge dev: Merge made by the 'ort' strategy.
# 3d4e5f6 HEAD@{1}: checkout: moving from dev to master
# 9c8b7a6 HEAD@{2}: commit: feat: 新增订单校验
# ...

# 回到合并之前
git reset --hard HEAD@{1}
# 或用哈希
git reset --hard 3d4e5f6
```

`reflog` 的要点：

- 它记录的是 **HEAD 的移动历史**，而不是提交历史；因此 `reset --hard`、rebase、删除分支后的提交都能在这里找回。
- 语法：`HEAD@{n}` 表示「n 次移动之前的 HEAD」；`master@{2}` 表示该分支 2 次移动前的位置；`HEAD@{yesterday}`、`HEAD@{2026-12-01}` 支持时间表达式。
- 只对**本地**有效（`git reflog` 是本地日志，不随 push 同步）。
- 条目会被 `git gc` 清理，默认保留 90 天（可达条目）或 30 天（不可达条目），具体以版本与配置（`gc.reflogExpire`、`gc.reflogExpireUnreachable`）为准。**所以救回误操作要趁早**。
- 它是 `.git/logs/` 下纯文本日志，理论上可编辑但强烈不建议。

```text
HEAD 的移动轨迹（新的在上）：

  HEAD@{0}  ec5be0d   merge dev: Merge made by the 'ort' strategy   ← 现在的位置
  HEAD@{1}  3d4e5f6   checkout: moving from dev to master
  HEAD@{2}  9c8b7a6   commit: feat: 新增订单校验
  HEAD@{3}  3d4e5f6   checkout: moving from master to dev
  ─────────────────────────────────────────────────────────────
   git reset --hard HEAD@{1}  →  指针回到合并之前，合并提交变成不可达
                                  但它仍在 HEAD@{0} 那行里，可再次找回

  时间表达式同样可用：HEAD@{yesterday}、HEAD@{2026-12-01}、master@{2}
```

图解说明：

- reflog 记录的是**动作**（commit / checkout / merge / reset / rebase），不是提交历史；所以「被丢弃的提交」也能在这里露出哈希。
- 它是**本地日志**，不会随 push 同步；换台机器、重新克隆后都没有。
- 条目会被 `git gc` 按 `gc.reflogExpire` / `gc.reflogExpireUnreachable` 清理，**救回误操作要趁早**。

救回误删分支的完整例子：

```bash
# 不小心删掉了 feature 分支
git branch -D feature

# 从 reflog 里找到它最后一次所在的提交
git reflog | grep feature
# 9c8b7a6 HEAD@{3}: checkout: moving from feature to master

# 恢复
git branch feature 9c8b7a6
```

救回被 `--hard` 冲掉的提交同理：找到哈希后 `git branch rescue <sha>` 或 `git reset --hard <sha>`。

## 四、典型示例：一次完整的协作闭环

```bash
# 1. 从主分支拉出特性分支
$ git switch -c feature/order
Switched to a new branch 'feature/order'

# 2. 开发并提交
$ git commit -am "feat: 新增订单列表"
[feature/order 1a2b3c4] feat: 新增订单列表
 1 file changed, 20 insertions(+)

$ git commit -am "fix: 分页边界"
[feature/order 2b3c4d5] fix: 分页边界
 1 file changed, 3 insertions(+), 1 deletion(-)

# 3. 主分支有人推了新东西，先 fetch 看清
$ git fetch origin
From https://github.com/example/shop
   3d4e5f6..f4e5d6c  master -> origin/master

$ git log --oneline HEAD..origin/master
f4e5d6c fix: 修正订单金额精度

# 4. 选 rebase 保持线性
$ git rebase origin/master
Successfully rebased and updated refs/heads/feature/order.

# 5. 推送（新分支首次要 -u）
$ git push -u origin feature/order
 * [new branch]      feature/order -> feature/order

# 6. 合回主分支（团队约定 --no-ff 留合并记录）
$ git switch master
$ git fetch origin && git merge --ff-only origin/master
$ git merge --no-ff feature/order -m "merge: 合入订单列表"
Merge made by the 'ort' strategy.

$ git push
```

说明：第 3 步的 `HEAD..origin/master` 是差集语法，表示「在 origin/master 上但不在当前分支上的提交」；第 4 步变基后本地提交哈希已变，若分支已推送过则需要 `--force-with-lease`；第 6 步用 `--ff-only` 拉主分支，是为了避免在 `master` 上意外产生合并提交。

## 五、常见问题与注意事项

1. **fast-forward 消失了合并痕迹**——团队若要求「每个特性都能整体回滚」，用 `--no-ff`（可 `git config --global merge.ff false` 全局生效）。
2. **rebase 后 push 被拒**——远端有旧提交，`git push --force-with-lease`；**确认该分支没有他人正在协作**。若已被保护分支规则禁止强推，改用 merge 路线。
3. **在公共分支上 rebase**——会改写他人可能已基于的历史，导致对方仓库里出现重复提交与大堆冲突。**绝对不要做**。
4. **`reset --hard` 丢了未提交的改动**——reflog 救不回从未提交过的内容。执行前 `git stash` 或先 `git diff > backup.patch`。
5. **revert 一个合并提交报 no -m option**——补 `-m 1`（或 `-m 2`），含义是「保留第一（或第二）父提交一侧」。
6. **revert 之后又后悔了**——可以再 revert 那条还原提交（`git revert <revert-sha>`），历史继续向前追加，不改写。
7. **pull 出现冲突**——手工解决后 `git add` 再 `git commit`（merge 模式）或 `git rebase --continue`（rebase 模式）；放弃用 `git merge --abort` / `git rebase --abort`。
8. **交互式变基列表顺序反了**——`git rebase -i` 的列表是**自上而下由旧到新**，而 `git log` 是新的在上。把某行往上挪意味着「更早重放」，想「融进上一个」就要放在它下面。
9. **cherry-pick 的提交哈希会变**——它不是「移动提交」而是「复制改动」，如果需要在提交信息里留痕，可以 `git cherry-pick -x <sha>` 追加 `(cherry picked from commit <sha>)` 一行。
10. **fetch 了但没看到变化**——因为 `fetch` 只更新 `origin/*`，你的工作分支没动；用 `git log HEAD..origin/master` 或 `git diff` 查看。
11. **误用 `git reset` 后又用 reflog 找不到**——注意 reflog 只记录 HEAD 移动；未提交的改动、已丢弃的 stash（`git stash drop` 后仍可通过 `git fsck`/`git stash` 的 reflog 短期找回）不在其列。
12. **大量冲突时优先考虑 rebase 方向**——「把主分支合进特性分支」用 rebase、「把特性分支合进主分支」用 merge，是常见搭配；反向（rebase 公共分支）不可取。
13. **merge 与 rebase 的冲突解决次数**——merge 一次性解决；rebase 可能每个提交都要解决一次。提交多、改动大时，merge 反而更省事。
14. **版本差异**：`ort` 合并策略、`--force-with-lease`、`git rebase --update-refs`、`git revert --no-edit` 等选项的可用性随 Git 版本变化，**以具体版本为准**（`git --version` 查看）。

## 六、小结

| 目的 | 命令 | 是否改写历史 | 是否产生新提交 |
| --- | --- | --- | --- |
| 把分支改动并入当前分支 | `git merge` | 否 | 通常是（ff 时否） |
| 把当前分支重放到目标之上 | `git rebase` | **是** | 是（哈希变） |
| 整理/合并/删除已有提交 | `git rebase -i` | **是** | 是 |
| 撤销提交但保留改动 | `git reset --soft/--mixed` | 是 | 否 |
| 撤销提交并丢弃改动 | `git reset --hard` | 是 | 否 |
| 用反向提交撤销（不改写历史） | `git revert` | 否 | 是 |
| 只取某一个提交 | `git cherry-pick` | 否 | 是 |
| 只下载远端数据 | `git fetch` | 否 | 否 |
| 下载并合并 | `git pull` | 视配置 | 视配置 |
| 后悔药 | `git reflog` + `git reset` | — | — |

```mermaid
flowchart TD
    A[我要动别人的提交历史吗?] --> B{提交已推送给别人?}
    B -->|否，只在本地| C{要保留改动吗?}
    C -->|保留| D[git reset --soft / --mixed]
    C -->|不保留| E[git reset --hard]
    B -->|是，或不确定| F[git revert<br/>追加反向提交]
    G[要把某条改动搬过来] --> H{搬整条分支还是单条提交?}
    H -->|整条分支，且是公共历史| I[git merge]
    H -->|整条分支，且是本地未共享| J[git rebase]
    H -->|只要某一条提交| K[git cherry-pick]
    L[要和远端同步] --> M[先 git fetch<br/>看清 diff 再决定]
```

图解说明：

- 这张图的第一个分岔就是全文的主线：**有没有别人可能基于它工作**，有就绝不改写历史。
- `fetch` 是安全的一半，`pull` 是有副作用的一半；养成「先 fetch 看 diff」的习惯能避免绝大多数意外合并。
- 所有改写历史的操作（rebase / reset / amend）都只适合本地；公共历史只能用追加式操作（merge / revert）。

一句话总结：

- **merge 保真实历史，rebase 保线性历史**；公共分支用 merge，个人未共享分支可用 rebase。
- **已推送的提交用 revert 撤，未推送的用 reset 撤**；`--hard` 慎用。
- **fetch 是安全的，pull 是有副作用的**；习惯先 `fetch` + `diff` 再决定。
- **reflog 是最后的保险**，但它有保留期限，救回要趁早。
- 所有「改写历史」的操作（rebase、reset）都只适合本地或自己的分支，公共历史请用追加式操作（merge、revert）。

## 相关笔记

- [git clone 失败](git-clone-failure.md)
- [git 删除文件](git-delete-file.md)
- [git 环境安装(linux)](git-install-linux.md)
- [git使用教程](git-tutorial.md)
- [git工作常用命令](git-work-commands.md)
