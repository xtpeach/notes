---
title: Git 删除文件
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# Git 删除文件

> **一句话**：`git rm` = 工作区删除 + 索引登记，一次命令做完两件事；`--cached` 把它退化成"只登记不删文件"；`commit` 才写进历史，`push` 才同步到远程。

## 零、先看图：一次删除要穿过四个区域

### 0.1 三个动作在四个区域上的落点

```text
        工作区              暂存区               本地仓库            远程仓库
      (Working Dir)       (Index/Stage)        (HEAD / objects)     (Remote)
          │                    │                     │                 │
  rm b.txt │  磁盘文件消失      │                     │                 │
  ───────► │                    │  索引里仍有 b.txt    │  HEAD 里仍有     │
           │  status:          │  → 表现为"未暂存的   │  b.txt           │
           │  deleted: b.txt   │    删除"             │                 │
           │                    │                     │                 │
 git rm    │  磁盘文件消失      │  索引里移除 b.txt    │  HEAD 里仍有     │
  ───────► │───────────────────►│────────────────────►│  b.txt（未变）   │
           │                    │  status:            │                 │
           │                    │  to be committed    │                 │
           │                    │                     │                 │
 --cached  │  磁盘文件保留！    │  索引里移除 b.txt    │  HEAD 里仍有     │
  ───────► │  变成 untracked   │                     │                 │
           │                    │                     │                 │
 commit    │                    │                     │  生成新 tree     │
  ───────► │                    │                     │  + commit 对象   │
           │                    │                     │  "delete mode"   │
           │                    │                     │────────────────►│  仍无变化
           │                    │                     │                 │
 push      │                    │                     │                 │ 同步删除
  ───────► │                    │                     │                 │
```

图解说明：

- `rm` 只动**工作区**一格；`git rm` 一次动**工作区 + 暂存区**两格；`--cached` 只动**暂存区**一格、偏偏保留磁盘文件——三者最容易混淆的地方就在这张图的左右两列。
- 无论用哪种方式，**本地仓库（HEAD）那一列在 `commit` 之前永远是"未变"**：这就是"只要没提交，恢复成本几乎为零"的图形依据。
- 最右列（远程）在 `push` 之前同样不变，所以本地删了文件不等于别人也看不到它了。
- 读图注意：`--cached` 那一行是整张图里唯一"磁盘文件还在、Git 却不再跟踪"的组合，它的产物是 `untracked`，不是 `deleted`。

### 0.2 该用哪一条命令

```mermaid
flowchart TD
    A[我要删一个文件] --> B{Git 是否跟踪它?}
    B -->|否 untracked| C[普通 rm 即可<br/>git rm 会报 pathspec 错误]
    B -->|是 tracked| D{磁盘上还要不要这个文件?}
    D -->|不要了| E{工作区有未提交修改?}
    E -->|有，但确认丢弃| F[git rm -f 文件]
    E -->|没有| G{是目录吗?}
    G -->|是| H[git rm -r 目录/]
    G -->|否| I[git rm 文件]
    D -->|要留，只是不想让 Git 跟踪| J{是目录吗?}
    J -->|是| K[git rm -r --cached 目录/<br/>+ 写 .gitignore]
    J -->|否| L[git rm --cached 文件<br/>+ 写 .gitignore]
    F --> M[git commit -m 说明]
    H --> M
    I --> M
    K --> N[git commit -m 停止跟踪<br/>+ git push]
    L --> N
    C --> O[结束：Git 无感知]
```

图解说明：

- 第一个分叉「Git 是否跟踪它」决定了后面所有分支，也解释了为什么对未跟踪文件用 `git rm` 会直接 `fatal: pathspec 'xxx' did not match any files`。
- 第二个分叉「磁盘上还要不要」是 `--cached` 的唯一入口；`--cached` 走完必须补 `.gitignore`，否则下一次 `git add .` 文件又回来了。
- `-f` 只出现在"有未提交修改却仍要删"的分支上，它是**破坏性**的：未提交的改动会一起消失。
- 目录分支都需要 `-r`，这是 Git 防止误删整个目录树的保护机制（不加会 `fatal: not removing 'xxx' recursively without -r`）。

### 0.3 三个命令的效果对照

| 命令 | 工作区文件 | 索引（暂存区） | HEAD | 之后 `git status` 显示 |
| --- | --- | --- | --- | --- |
| `rm b.txt`（系统删除） | 消失 | 仍保留条目 | 不变 | `Changes not staged for commit: deleted` |
| `git rm b.txt` | 消失 | 移除条目 | 不变 | `Changes to be committed: deleted` |
| `git rm --cached b.txt` | **保留** | 移除条目 | 不变 | `Untracked files: b.txt` |
| `git rm -f b.txt`（有修改时） | 消失（含未提交修改） | 移除条目 | 不变 | `Changes to be committed: deleted` |
| `git rm -n b.txt`（演习） | 保留 | 不变 | 不变 | 无变化（只打印将删除的文件） |

图解说明（读表要点）：

- 区分 `rm` 与 `git rm` 的关键是**索引里那条记录在不在**：两者磁盘上都没文件了，但前者索引还留着，所以是"未暂存"；后者索引也删了，所以是"已暂存"。
- `--cached` 是唯一让"文件还在磁盘、Git 却当它不存在"的写法，它把一个 tracked 文件降级成 untracked。
- `-f` 与默认行为的差别只在"工作区有未提交修改时是否放行"，它**不改变**最终结果形态。
- `-n`（dry-run）是这张表里唯一"什么都不改"的选项，批量删除前先跑它。

### 0.4 删除在对象模型里到底是什么

```text
Git 对象模型（删除操作只影响 tree，不删除旧对象）

  commit  3a1f9c2  ──tree──►  root tree
    │                              ├── docs/  ──► subtree
    │                              │                ├── a.md  ──► blob  (旧对象仍在 objects/ 里)
    │                              │                └── b.md  ──► blob  (旧对象仍在)
    │                              └── b.txt  ──► blob
    │ parent
    ▼
  commit  9f0b1e4（删除后）──tree──►  root tree'
                                         ├── docs/  ──► subtree'   ← 里面已经没有 a.md/b.md
                                         └── (b.txt 条目消失)

关键点：
  · 「删除」= 生成一棵不含该路径的新 tree，旧的 tree/blob/commit 对象原封不动留在对象库
  · 所以历史里永远能取回被删的文件（git checkout HEAD~1 -- b.txt）
  · 磁盘空间不会立刻释放，需要 git gc / git repack（甚至重写历史）才可能回收
  · blob 只有在没有任何 tree 引用、且过了 gc 的保护期后才会被真正清理
```

图解说明：

- Git 是**内容寻址**的对象库：`blob` 存文件内容、`tree` 存目录结构、`commit` 存一次快照的元信息。删除操作不"擦除"任何对象，只是让新的 `tree` 不再指向那个路径。
- 因为旧对象还在，所以"删了也能找回"不是运气，而是设计使然——只要能定位到删除前的 commit。
- 反过来说，删除大文件**不会让仓库变小**；仓库体积只和对象库里的对象数量有关。
- 这也是"要从历史里彻底抹掉敏感文件"必须改写历史（`git filter-repo`）的原因：正常删除只改未来，不改过去。

## 一、背景与基本认识

在日常开发中，“删除文件”看似最简单，却是 Git 里**语义最容易被搞错**的操作之一。原因是：文件系统里的“删除”和版本库里的“删除”是两件事。

- 直接用操作系统的删除（或 `rm`、`del`）只是让工作区少了这个文件，Git 会把它看作“未暂存的改动（deleted）”，提示你 `deleted: xxx`，需要你再 `git add` / `git rm` 才会进入暂存区。
- `git rm` 则是“**同时**从工作区、暂存区（索引）里删除，并把这次删除登记为待提交变更”。一次命令做完两件事，这是它与 `rm` 的核心差别。

所以，判断“我该用 `git rm` 还是 `rm`”的标准是：是否希望这次删除被 Git 记录并最终提交到版本库。**只要是版本库管理的文件，就用 `git rm`**；**如果只是删掉一个未跟踪的文件（untracked），用 `git rm` 会直接报 `fatal: pathspec 'xxx' did not match any files`**，此时用普通的 `rm` 即可。

---

## 二、核心概念：一次删除涉及的三个区域

复习一下 Git 的四个区域，删除操作会同时作用于前两个：

| 区域 | 英文 | 删除后发生什么 |
| --- | --- | --- |
| 工作区 | Working Directory | 文件从磁盘上消失 |
| 暂存区 | Index / Stage | 该路径从索引中移除（下次 `git status` 不再跟踪它） |
| 本地仓库 | Repository (HEAD) | **不变**，直到你 `git commit` |
| 远程仓库 | Remote | **不变**，直到你 `git push` |

关键结论：

1. `git rm` 之后，**HEAD 里仍然有该文件**；不 commit 就能恢复。
2. `git commit` 之后，文件在当前分支历史里被标记为已删除，但**历史中仍然存在**（Git 不会立刻回收空间），仍可通过旧提交取回。
3. 只有 `git push` 之后，远程才同步到这次删除。

---

## 三、最常用的完整流程

### 3.1 在本地仓库删除指定文件

```bash
git rm 文件名名称
```

示例：

```bash
$ git rm b.txt
rm 'b.txt'
```

输出里的 `rm 'b.txt'` 就是 Git 在告诉你“已从工作区和索引移除”。此时 `git status`：

```bash
$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        deleted:    b.txt
```

### 3.2 在本地仓库删除指定文件夹

目录必须加 `-r`（递归），否则 Git 会拒绝：

```bash
git rm -r 文件夹/
```

示例：

```bash
$ git rm -r docs/
rm 'docs/a.md'
rm 'docs/b.md'
rm 'docs/images/logo.png'
```

注意：

- 不加 `-r` 会报错：`fatal: not removing 'docs' recursively without -r`。
- 结尾的 `/` 可写可不写，写上更清晰。

### 3.3 提交修改

```bash
git commit -m"删除文件夹"
```

规范的写法是冒号后留一个空格：

```bash
git commit -m "删除文件夹"
```

输出示例：

```bash
$ git commit -m "删除文件夹"
[master 3a1f9c2] 删除文件夹
 3 files changed, 0 insertions(+), 128 deletions(-)
 delete mode 100644 docs/a.md
 delete mode 100644 docs/b.md
 delete mode 100644 docs/images/logo.png
```

`delete mode 100644 <path>` 这一行正是“这次提交删除了该路径”的记录。

### 3.4 推送到远程仓库

```bash
git push origin 远程仓库连接
```

说明：`origin` 是远程仓库的**名字**（默认名），后面跟的是要推送的**分支名**。原始笔记里写的“远程仓库连接”指的就是远程名。标准写法：

```bash
# 把当前分支推送到 origin 上的同名分支（Git 2.x 行为，以具体版本为准）
git push origin master

# 显式指定本地分支:远程分支
git push origin master:master

# 第一次推送并建立跟踪关系，之后只需 git push
git push -u origin master
```

---

## 四、`git rm` 命令详解

查看帮助：

```bash
git rm -h
```

输出（原文记录，译文见下）：

```text
用法：git rm [<选项>] [--] <文件>

-n, --dry-run         演习
-q, --quiet           不列出删除的文件
--cached              只从索引区删除
-f, --force           忽略文件更新状态检查
-r                    允许递归删除
--ignore-unmatch      即使没有匹配，也以零状态退出
```

逐项说明：

### 4.1 `-n, --dry-run`（演习）

只显示“将会删除哪些文件”，**不真正删除**。这是批量删除前最值得先跑一遍的参数。

```bash
$ git rm -r -n docs/
rm 'docs/a.md'
rm 'docs/b.md'
rm 'docs/images/logo.png'
# 文件其实都还在
```

### 4.2 `-q, --quiet`

正常情况下 `git rm` 会逐行输出被删文件；`-q` 抑制这些输出，常用于脚本里。删除失败时仍会报错。

### 4.3 `--cached`（只从索引区删除）

**这是最容易用错、也最常用的选项**。它只把文件从索引（暂存区）里移除，**工作区文件保留**，文件变成“未跟踪（untracked）”状态。典型用途是“文件已被提交进仓库，现在我想让 Git 不再跟踪它，但本地还要继续用”。

```bash
# 不再跟踪 config.properties，但文件留在磁盘上
git rm --cached config.properties

# 目录同理，需要 -r
git rm -r --cached logs/
```

之后文件会出现在 `git status` 的 `Untracked files` 里。因为它仍然存在，**下次 `git add .` 又会被加回去**，所以通常要配合 `.gitignore`：

```bash
echo "config.properties" >> .gitignore
git add .gitignore
git commit -m "停止跟踪 config.properties"
```

如果文件还在远程仓库里，本地停止跟踪并不会让它消失，需要再 `git push`，其他协作者 `git pull` 后才会被删除（并且可能因为本地有修改而冲突，**以具体版本与场景为准**）。

### 4.4 `-f, --force`（忽略文件更新状态检查）

默认情况下，如果文件在工作区被修改过（与索引/HEAD 不一致），`git rm` 会拒绝删除并提示：

```text
error: the following file has local modifications:
    b.txt
(use --cached to keep the file, or -f to force removal)
```

因为删除会把这些未提交的修改一起丢掉。确认不要这些改动时，加 `-f`：

```bash
git rm -f b.txt
```

注意 `git rm -f` **同样会删除工作区文件**。如果只想“停止跟踪但保留文件”，必须用 `--cached`，而不是 `-f`。

### 4.5 `-r`（允许递归删除）

删除目录时必须加。配合通配符可批量删除：

```bash
# 删除所有 .log 文件（shell 会先展开通配符）
git rm *.log

# 引号形式，由 Git 自己展开（Git 支持 pathspec 通配）
git rm '*.log'
```

`git rm -r` 配合 pathspec：

```bash
# 删除 build 目录下的所有内容
git rm -r -- build/
```

### 4.6 `--ignore-unmatch`（即使没有匹配也以零状态退出）

默认情况下，如果 pathspec 没有匹配到任何文件，Git 会报错并返回**非零退出码**：

```text
fatal: pathspec 'nofile.txt' did not match any files
```

在脚本里这常常是致命的（配合 `set -e` 会中断）。加上 `--ignore-unmatch` 后，没有匹配也正常退出（exit 0）。适合做幂等的清理脚本：

```bash
set -e
# 无论文件是否存在都不报错
git rm -r --ignore-unmatch -- build/ || true
```

### 4.7 `--` 分隔符

用法行里的 `[--]` 表示可以用 `--` 结束选项解析，防止文件名以 `-` 开头时产生歧义：

```bash
git rm -- -weird-name.txt
```

### 4.8 其他常见选项

- `-r --cached` 组合：停止跟踪整个目录但保留文件。
- `--sparse`：与稀疏检出相关，删除稀疏检出范围外的路径时使用（**需要较新版本，以具体版本为准**）。
- `--pathspec-from-file=<file>` / `--pathspec-file-nul`：从文件读取要删除的路径列表（**较新版本特性，以具体版本为准**）。

---

## 五、典型示例

### 5.1 示例一：误删后恢复（未提交）

```bash
$ git rm b.txt
rm 'b.txt'

$ git status
Changes to be committed:
        deleted:    b.txt

# 反悔了：撤销这次删除（恢复索引与工作区）
$ git restore --staged b.txt      # 从暂存区撤回
$ git checkout -- b.txt           # 或：恢复工作区文件（旧写法）
# 新写法（Git 2.23+）：
$ git restore b.txt
```

要点：**只要还没 commit，文件内容仍可在历史里取回，恢复成本几乎为零**。所以 `git rm` 之后先 `git status` 看清楚再提交。

### 5.2 示例二：已提交后想找回

```bash
# 找到删除它的那次提交
git log --diff-filter=D --summary -- b.txt

# 从删除前的提交里把文件内容取回（HEAD~1 为删除前一次提交）
git checkout HEAD~1 -- b.txt
# 或
git restore --source=HEAD~1 b.txt

git commit -m "恢复被误删的 b.txt"
```

`--diff-filter=D` 表示只看“发生了删除”的提交，这在找误删历史时非常实用。

### 5.3 示例三：清理已提交但不该入库的文件

```bash
# 1) 先确认哪些文件被跟踪
git ls-files | grep -i '\.idea/'

# 2) 停止跟踪，保留本地文件
git rm -r --cached .idea/

# 3) 加忽略规则
printf '.idea/\n' >> .gitignore

# 4) 提交并推送
git add .gitignore
git commit -m "停止跟踪 .idea/ 目录"
git push origin master
```

注意：这样做**不会从历史里抹掉**这些文件，其他协作者拉取后本地文件会被删除（可能造成困扰，建议提前沟通）。若确实要从历史中彻底清除（并改写提交哈希），需要用 `git filter-repo` 之类的工具重写历史，这是**破坏性操作**，必须先备份并与团队确认，且推送后所有协作者都要重新克隆或强制重置。

### 5.4 示例四：只删工作区文件、保留暂存区不变

```bash
# 手动 rm 之后，Git 会提示一个未暂存的删除
rm b.txt
git status
# Changes not staged for commit:
#         deleted:    b.txt

# 之后二选一：
git add b.txt        # 或 git rm b.txt（等价效果）
git checkout -- b.txt # 或撤销删除
```

### 5.5 示例五：删除远程分支上的文件

删除文件本身不需要特殊命令，正常 `git rm` → `git commit` → `git push` 即可。

注意区分“删除文件”和“删除远程分支”：

```bash
# 删除远程分支（注意空的前半段 :branch）
git push origin :branch-name
# 等价的新写法（Git 1.7+）
git push origin --delete branch-name
```

---

## 六、常见问题与注意事项

1. **删除前先看 diff**。`git rm` 是“删除 + 暂存”一步完成，提交前务必 `git status` / `git diff --cached` 确认范围。
2. **对有本地修改的文件，`git rm` 会拒绝**。这是保护机制。确认要丢改动才用 `-f`；只想停止跟踪用 `--cached`。
3. **`--cached` 不删磁盘文件，`-f` 会删**。这两个选项经常被混淆，记住：`--cached` = 只动索引。
4. **停止跟踪后必须配合 `.gitignore`**，否则下次 `git add .` 又回来了。
5. **`git rm` 只能删除已被跟踪的文件**。未跟踪文件用 `rm`；在脚本中为避免“文件不存在”导致失败，可加 `--ignore-unmatch`。
6. **目录必须加 `-r`**，否则报 `not removing ... recursively without -r`。
7. **通配符的展开方**：`git rm *.log` 由 shell 展开；`git rm '*.log'` 由 Git 展开（可跨目录）。结果可能不同，建议先 `git rm -n` 演习。
8. **Windows 下的坑**：被 IDE 或其他进程占用的文件删除会失败；文件名大小写不敏感，重命名与删除容易混淆。
9. **删除大文件不会立刻释放仓库体积**。对象仍在历史中，需要 `git gc`（或重写历史）才可能回收。
10. **不要在 `git rm` 之后立刻 `git commit -a`**：`git rm` 已经把删除放入暂存区，`-a` 没必要，且容易连带提交其他未审阅的改动。
11. **权限/只读文件**：工作区文件是只读时删除可能失败，Git 会提示 `error: unable to unlink ...`；先改权限再删。
12. **版本差异**：`git restore`（2.23+）取代了 `git checkout --` 的撤销职责；`--pathspec-from-file`、`--sparse` 等是较新特性，**以具体版本为准**。

---

## 六点五、恢复决策树：删错了怎么救回来

```mermaid
flowchart TD
    A[发现文件被误删] --> B{提交了吗?}
    B -->|没有，只 git rm 了| C[git restore --staged 文件<br/>把删除从暂存区撤回]
    C --> D[git restore 文件<br/>把磁盘文件恢复]
    B -->|没有，是手动 rm 的| E[git restore 文件<br/>直接恢复工作区]
    B -->|已经 commit 了| F{推送了吗?}
    F -->|没有 push| G[git checkout HEAD~1 -- 文件<br/>或 git restore --source=HEAD~1 文件]
    G --> H[git commit -m 恢复误删的文件]
    F -->|已经 push| I{团队里别人拉了吗?}
    I -->|不确定| J[不要 reset --hard<br/>用一次新提交把文件加回来]
    I -->|确认没人拉| K[可考虑 git revert 该提交<br/>或 reset 后强推]
    J --> L[新提交 + push<br/>历史线性、零风险]
    K --> L
    B -->|已经 commit 多次| M[git log --diff-filter=D --summary -- 文件<br/>定位删除它的那次提交]
    M --> G
```

图解说明：

- 第一个分叉「提交了吗」是恢复成本的分水岭：**未提交**时文件内容仍在对象库里，`git restore` 一步到位；**已提交**则要先定位删除前的 commit。
- `--diff-filter=D` 是"找删除记录"的专用过滤，它让 `git log` 只列出真正发生过删除的提交，避免在几百条历史里翻找。
- 走到"已经 push"这一支时，最稳的做法是**再加一次提交把文件补回来**（即上图 J 分支），而不是改写历史——改写会让所有协作者的历史与本地分叉。
- 只有在确认没人拉取、且确实是刚推上去的错误提交时，才考虑 `git revert`（生成反向提交，安全）或 `reset` + 强推（有风险，需要团队同步）。

## 七、小结

| 目标 | 命令 |
| --- | --- |
| 删除已跟踪文件并登记删除 | `git rm <file>` |
| 删除已跟踪目录 | `git rm -r <dir>/` |
| 停止跟踪但保留本地文件 | `git rm --cached <file>` / `git rm -r --cached <dir>/` |
| 有本地修改仍要删 | `git rm -f <file>` |
| 先看会删什么 | `git rm -n <path>` |
| 脚本中允许“文件不存在” | `git rm --ignore-unmatch <path>` |
| 提交 | `git commit -m "删除文件夹"` |
| 推送 | `git push origin master` |
| 找回误删 | `git restore <file>` / `git checkout HEAD~1 -- <file>` |

一句话：**`git rm` = 工作区删除 + 索引登记**；`--cached` 把它退化成“只登记不删文件”；`commit` 才写进历史，`push` 才同步到远程。理解了这四层，删除操作就不会再出意外。

## 相关笔记

- [git clone 失败](git-clone-failure.md)
- [git 环境安装(linux)](git-install-linux.md)
- [git使用教程](git-tutorial.md)
- [git工作常用命令](git-work-commands.md)
- [git常用命令](git-common-commands.md)
