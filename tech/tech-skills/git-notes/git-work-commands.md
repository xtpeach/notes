---
title: Git工作常用命令
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# Git工作常用命令

> **一句话**：日常 Git 最高频的只有三件事——看清分支（`git branch`）、把仓库拿下来（`git clone`）、在远程分支上开工（`git checkout -b 本地 远程`），其余命令几乎都是这三件事的配套。

## 一、背景：这份笔记要解决什么

日常开发中最高频的 Git 操作其实只有三件事：**看分支、拿代码、开分支**。这份笔记的原始要点正是这三条：

```bash
git branch
git clone
git checkout -b tianjin origin/tianjin
```

```mermaid
flowchart LR
    subgraph R[远端仓库 origin]
        RM[origin/master]
        RT[origin/tianjin]
    end
    subgraph L[本地仓库]
        RR[远程跟踪分支<br/>origin/master<br/>origin/tianjin]
        LB[本地 master]
        LT[本地 tianjin]
    end
    R -->|git clone / git fetch| RR
    RR -->|git checkout -b tianjin origin/tianjin| LT
    LB -.->|git branch -vv 查看关系| RR
    LT -->|git push| R
```

图解说明：

- `git clone` / `git fetch` 的作用范围是「远端 → 本地远程跟踪分支」，**不会动你的工作区和当前分支**。
- `git checkout -b tianjin origin/tianjin` 的作用范围是「远程跟踪分支 → 本地分支」，这一步才真正创建可提交的分支。
- `git branch`（不带参数）只是**只读巡检**，画在虚线上：它不改变任何引用，只把上面这张关系图打印给你看。
- 记住这条链路 `远端 → 远程跟踪分支 → 本地分支 → 远端`，本文所有命令都能挂到某一箭头上。

它们看起来简单，但每一个都有不少容易踩坑的细节——尤其是第三条 `git checkout -b <本地分支> <远程分支>`，它同时涉及“远程跟踪分支”“本地分支”“上游（upstream）关系”三个概念，是团队协作里最容易出错的环节。下面把这三条彻底讲清楚，并补充工作中围绕它们的常见配套命令。

---

## 二、`git branch`：看清分支

### 2.1 是什么

`git branch` 是分支的“查询与管理”入口。**Git 的分支本质上只是一个指向提交对象的可变指针**（保存在 `.git/refs/heads/<name>`，是一个只含 40 位 SHA-1 的小文件），所以创建分支几乎零成本，这也是 Git 分支比 SVN 轻得多的根本原因。

```text
.git/refs/heads/master      ← 只含 40 位 SHA 的小文件（约 41 字节）
        │
        └──> 3a1f9c2 ──> 7c2b8e1 ──> 9c8b7a6   （提交链，箭头指向父提交）

新建分支 dev = 再写一个同样大小的小文件，不复制任何代码：
.git/refs/heads/dev   ─────────────────────> 9c8b7a6

对比 SVN：分支 = 整棵目录树拷贝，成本随代码体积线性增长
```

图解说明：

- 分支不是目录、不是文件拷贝，它就是**一个指向提交的指针**，所以 `git branch` 快到可以忽略不计。
- 提交链上的箭头指向父提交；分支指针指向链上某个节点，`commit` 时指针往前挪一格。
- 这也解释了为什么「删分支」删的只是指针，提交对象仍留在 `.git/objects` 里直到 `git gc` 回收。


### 2.2 常用形态

```bash
# 1) 列出本地分支；当前分支前有 *
git branch

# 2) 列出所有分支（含远程跟踪分支）
git branch -a

# 3) 只列远程分支
git branch -r

# 4) 看每个分支的最新提交与上游关系（最实用的巡检命令）
git branch -vv

# 5) 按最近提交时间排序（找“哪个分支是活的”）
git branch --sort=-committerdate
```

`git branch -vv` 的输出示例：

```text
* master      3a1f9c2 [origin/master] 更新 readme.txt
  dev         7c2b8e1 [origin/dev: ahead 2] 新增接口
  tianjin     e9d4a10 [origin/tianjin] 天津侧调整
  hotfix-404  1b7c3f5 修复 404（未推送，无上游）
```

信息解读：

- `[origin/dev: ahead 2]`：本地 `dev` 比远程多 2 个提交，需要 push。
- `[origin/dev: behind 3]`：本地比远程少 3 个提交，需要 pull。
- `[origin/dev: ahead 1, behind 2]`：两边都有新提交，push 会被拒绝，需要先 pull 合并。
- `[origin/dev: gone]`：上游分支已被远程删除，本地分支还在，建议清理。
- 没有方括号：没有设置上游（upstream），`git pull` / `git push` 时会提示指定。

### 2.3 管理分支

```bash
# 创建分支（停留在当前分支）
git branch feature-x

# 切换分支（旧写法；新写法 git switch feature-x）
git checkout feature-x

# 创建并切换
git checkout -b feature-x
git switch -c feature-x          # Git 2.23+

# 重命名当前分支
git branch -m new-name
git branch -m old-name new-name

# 删除已合并的分支（安全：未合并会拒绝）
git branch -d feature-x

# 强制删除（丢弃未合并的提交，谨慎）
git branch -D feature-x

# 删除远程分支
git push origin --delete feature-x
# 或旧写法
git push origin :feature-x
```

### 2.4 注意事项

1. **不能在当前分支上删除自己**：需要先切到别的分支。
2. **`-d` 与 `-D` 的区别**：`-d` 只删“已合并到当前分支的”，`-D` 无条件删。误用 `-D` 会丢掉提交（虽然 `git reflog` 通常能救回，**以具体版本与 gc 策略为准**）。
3. **“已合并”的参照物是当前分支**：`git checkout master && git branch -d dev` 能删，是因为 dev 已合入 master。换个分支判断结果可能不同。
4. **删掉的只是指针**，提交对象在 gc 之前仍在 `.git/objects` 里。
5. **区分 `git branch` 与 `git tag`**：前者是可变指针（会随提交移动），后者是不可变指针（指向固定提交）。

---

## 三、`git clone`：把仓库拿下来

### 3.1 是什么

`git clone <url>` 做四件事：初始化一个空仓库、添加名为 `origin` 的远程（指向 `<url>`）、抓取全部分支/标签的引用与对象、检出远程默认分支（HEAD 指向的那个）。克隆完成后，本地默认分支已经和 `origin/<默认分支>` 建立了**上游跟踪关系**，所以直接 `git pull` / `git push` 就能工作。

```mermaid
sequenceDiagram
    participant L as 本地（目标目录）
    participant R as 远端仓库 <url>
    L->>L: 1. 初始化空仓库（建 .git）
    L->>L: 2. 登记 remote origin = <url>
    L->>R: 3. 请求全部 refs 与对象
    R-->>L: 返回对象包（分支 / 标签 / 提交）
    L->>L: 4. 检出远端 HEAD 指向的默认分支
    Note over L,R: 本地默认分支已与 origin/<默认分支> 建立上游关系
    Note over L: 其他远程分支只以 remotes/origin/* 形式存在，不自动建本地分支
```

图解说明：

- 四步里只有第 3 步走网络，所以「克隆慢」基本等于「下载慢」，排查方向是网络/代理/体积，而不是 Git 本身。
- 第 4 步只检出一个分支：其余分支只是以 `remotes/origin/*` 的只读形式存在，想改代码必须基于它们建本地分支（见第四节）。
- 克隆结束那一刻「上游关系」已经自动建立，这是 `git pull` / `git push` 可以裸写的前提；`--single-branch`、`--depth 1` 等参数只是改变第 3 步抓取的范围。


### 3.2 常用形态

```bash
# 最基础：克隆到以仓库名命名的目录
git clone https://host/group/target.git

# 指定本地目录名
git clone https://host/group/target.git mydir

# 克隆后直接检出指定分支
git clone -b tianjin https://host/group/target.git

# 只克隆单一分支（减少下载量）
git clone --single-branch -b tianjin https://host/group/target.git

# 浅克隆：只要最近 1 次提交（大仓库/弱网首选）
git clone --depth 1 https://host/group/target.git
# 需要完整历史时再补
cd target && git fetch --unshallow

# 连同子模块一起克隆
git clone --recursive https://host/group/target.git
# 忘了加 --recursive 的补救办法
git submodule update --init --recursive

# SSH 协议（免密，配合 SSH Key）
git clone git@host:group/target.git
```

### 3.3 克隆之后立刻该做的几件事

```bash
cd target

# 确认远程地址与抓取到的分支
git remote -v
git branch -a

# 确认当前分支与上游关系
git status
# 输出示例：
# On branch master
# Your branch is up to date with 'origin/master'.

# 设置身份（若全局没配）
git config user.name  "Your Name"
git config user.email "you@example.com"
```

### 3.4 注意事项

1. **目标目录必须不存在或为空**：否则报 `fatal: destination path 'target' already exists and is not an empty directory`。
2. **克隆后看到的远程分支是“只读视图”**（`remotes/origin/xxx`）。想改代码必须基于它创建本地分支（见下一节）。
3. **默认只检出远程的 HEAD 分支**，其他分支只是存在，不会自动创建本地分支。
4. **浅克隆的仓库是不完整的**：历史被截断，不能作为其他仓库的克隆源，合并时可能缺 merge base。
5. **大仓库克隆失败**先试 `--depth 1`，再排查网络/代理/磁盘；诊断用 `GIT_TRACE=1`、`GIT_TRACE_CURL=1`（**需较新版本，以具体版本为准**）。
6. **子模块**：仓库含 `.gitmodules` 时，忘了 `--recursive` 会得到“空目录”，新手最容易误以为是代码没下载。
7. **HTTPS vs SSH**：HTTPS 需要凭据（平台已普遍禁用密码，改用个人访问令牌）；SSH 需要先注册公钥。
8. **不要用 `git clone` 来“更新”已有仓库**，更新用 `git fetch` / `git pull`。

---

## 四、`git checkout -b tianjin origin/tianjin`：基于远程分支开本地分支

### 4.1 命令本身

```bash
git checkout -b tianjin origin/tianjin
```

拆开理解：

- `-b tianjin`：**创建**一个名为 `tianjin` 的本地分支，并**切换**过去。
- `origin/tianjin`：指定新分支的**起点**是远程跟踪分支 `origin/tianjin`（即“远程仓库 origin 上名为 tianjin 的分支，当前在本地记录的状态”）。
- 因为起点是一个远程跟踪分支，Git 会**自动把 `origin/tianjin` 设为新分支的上游（upstream）**，于是之后可以直接 `git pull` / `git push`，无需每次写全 `origin tianjin`。

```mermaid
flowchart TD
    A["git checkout -b tianjin origin/tianjin"] --> B[创建本地分支 tianjin]
    A --> C[起点 = 远程跟踪分支 origin/tianjin]
    A --> D[自动设置 upstream = origin/tianjin]
    D --> E[之后 git pull / git push 可裸写]
    C --> F{本地有 origin/tianjin 吗?}
    F -->|没有| G["报错 is not a commit<br/>先 git fetch origin"]
    B --> H{本地已有同名 tianjin?}
    H -->|有| I["报错 already exists<br/>改用 git branch -u origin/tianjin"]
    H -->|没有| J[切换到新分支，工作区内容变成该分支状态]
```

图解说明：

- 一条命令同时做了三件事：**建分支 + 切换 + 建上游关系**，三者缺一就会退化成后面那几种报错。
- 两个分支判断节点对应第四节错误表里最常见的两条报错，出错时先回到这张图看是哪一步没满足。
- 上游关系是「本地分支 ↔ 远程跟踪分支」的绑定，不是和远端仓库的绑定；远端分支被人删掉后，本地会出现 `gone` 状态。

### 4.1.1 本地分支与远程的四种位置关系

```text
远端 origin/tianjin:   A ── B ── C ── D
本地 tianjin:          A ── B ── C ── E ── F

ahead 2   本地多出 E、F            → 需要 push
behind 2  远端多出 D               → 需要 pull
diverged  本地有 E、F，远端有 D     → pull 会产生合并提交（或改用 rebase）
gone      远端分支已被删，本地还在 → git fetch --prune 清理
```

图解说明：

- `git branch -vv` 里的 `ahead / behind / gone` 就是这张图上四种状态的文字描述。
- 只有 `diverged` 是「必须做决策」的：合并（保留分叉历史）还是变基（线性但改写哈希），公共分支一律选合并。
- `gone` 最容易被忽略：本地分支还活着，但它的上游已经不存在，此时 `git pull` 会直接报错。

等价的分步写法：

```bash
git branch tianjin origin/tianjin        # 创建并设置起点（自动跟踪）
git checkout tianjin                     # 切换
```

或者用 `--track` 显式声明跟踪（`-t` 是 `--track` 的缩写）：

```bash
git checkout -b tianjin --track origin/tianjin
# 简写（本地名与远程名相同时）
git checkout --track origin/tianjin
# Git 2.23+ 推荐
git switch -c tianjin --track origin/tianjin
# 脱离跟踪、只取代码
git checkout -b tianjin --no-track origin/tianjin
```

如果只是想让 `tianjin` 与远程同名对应，最短写法是：

```bash
git checkout tianjin        # 本地无此分支、远程恰有 origin/tianjin 时，会自动创建并跟踪
```

这条“自动 DWIM”行为在多数场景下可用，**以具体版本为准**（脚本里建议写显式形式，更可靠）。

### 4.2 典型场景与示例

**场景一：刚克隆完，要参与 `tianjin` 分支的开发**

```bash
$ git clone https://host/group/target.git
$ cd target
$ git branch            # 只有 master
* master

$ git branch -a         # 能看到远程有 tianjin
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master
  remotes/origin/tianjin

$ git checkout -b tianjin origin/tianjin
Branch 'tianjin' set up to track remote branch 'tianjin' from 'origin'.
Switched to a new branch 'tianjin'

$ git branch -vv
* tianjin 3f2a9c1 [origin/tianjin] 天津侧调整
  master  8c1e0b7 [origin/master] 发布 v1.2
```

注意那行 `Branch 'tianjin' set up to track remote branch 'tianjin' from 'origin'.`——它就是上游关系建立的确认。

**场景二：远程刚新建了分支，本地 `git branch -a` 看不到**

远程分支信息是克隆/抓取那一刻的快照，远程新建分支后本地不会自动知道。先抓取：

```bash
git fetch origin                # 抓取所有引用
# 或只抓指定分支
git fetch origin tianjin

# 再创建本地分支
git checkout -b tianjin origin/tianjin
```

等价的一步到位写法：

```bash
git fetch origin tianjin:tianjin     # 抓取并直接创建本地分支（不切换）
git checkout tianjin
```

**场景三：本地已有一个同名 `tianjin`，只是没设置上游**

```bash
git branch -u origin/tianjin tianjin
# 或在 tianjin 分支上直接
git branch -u origin/tianjin
# 查看结果
git branch -vv
```

**场景四：本地 `tianjin` 与远程 `origin/tianjin` 出现分叉**

```bash
$ git status
On branch tianjin
Your branch and 'origin/tianjin' have diverged,
and have 2 and 3 different commits each, respectively.
```

此时 `git pull` 会尝试合并（可能冲突）。想避免自动合并，可以分步做：

```bash
git fetch origin
git log --oneline origin/tianjin        # 先看远程都有什么
git merge origin/tianjin                # 明确合并
# 或变基（只对尚未推送的本地提交使用，谨慎）
git rebase origin/tianjin
```

### 4.3 常见报错与处理

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `fatal: 'origin/tianjin' is not a commit and a branch 'tianjin' cannot be created from it` | 本地没有 `origin/tianjin` 这个远程跟踪分支（没抓取过 / 分支名拼错） | `git fetch origin`，然后 `git branch -a` 确认名字（注意大小写） |
| `fatal: A branch named 'tianjin' already exists.` | 本地已有同名分支 | 换名，或先 `git branch -d/-D tianjin`，或只设置上游 `git branch -u origin/tianjin` |
| `error: The following untracked working tree files would be overwritten by checkout` | 工作区有未跟踪文件会被目标分支覆盖 | 移走/删除这些文件，或 `git stash -u` |
| `error: Your local changes to the following files would be overwritten by checkout` | 有未提交改动 | 先 `git commit` 或 `git stash` |
| `fatal: cannot switch branch while merging` | 合并/变基进行中 | 先解决冲突并提交，或 `git merge --abort` / `git rebase --abort` |

### 4.4 注意事项

1. **先 `fetch` 再建分支**。远程分支是“快照”，不 fetch 就看不到最新状态（甚至可能已被删除）。
2. **分支名对大小写敏感**，`origin/Tianjin` 与 `origin/tianjin` 是两个分支。**Windows/macOS 文件系统不区分大小写**时容易出现诡异问题（**以具体文件系统为准**）。
3. **本地分支名不必与远程同名**，例如 `git checkout -b tj origin/tianjin` 也可以，只是推送时要写 `git push origin tj:tianjin`，更易出错，建议同名。
4. **`origin` 只是默认远程名**，仓库可以有多远程（`git remote -v` 查看），建分支时要写对远程名。
5. **远程跟踪分支本身不能提交**：`origin/tianjin` 是只读的（`git checkout origin/tianjin` 会进入 detached HEAD 状态），改动必须落在本地分支上。
6. **不要在已推送的公共分支上随意变基**（`git rebase` 会改写提交哈希），否则别人 pull 后历史错乱。
7. **清理已删除的远程分支记录**：`git fetch --prune` 或 `git remote prune origin`。
8. **`-b` 与 `-B` 的区别**：`-B` 是“创建或重置”（若已存在则强制移动指针），会丢提交，谨慎使用。
9. **版本差异**：`git switch`（2.23+）、`git branch -u`（较新）行为可能略有不同，**以具体版本为准**。

---

## 五、围绕这三条命令的日常工作流

### 5.1 加入一个新功能（特性分支）

```bash
# 0) 拿到最新代码
git checkout master
git pull

# 1) 看有哪些分支，确认远端状态
git branch -a

# 2) 开分支（本地新建）
git checkout -b feature-login

# 3) 开发 → 提交
git add .
git commit -m "新增登录功能"

# 4) 推送并建立上游
git push -u origin feature-login

# 5) 之后可简化
git push
```

### 5.2 参与他人已存在的远程分支

```bash
git fetch origin
git checkout -b tianjin origin/tianjin     # 本条即本文核心命令
# 开发…
git commit -am "天津侧调整"
git push                                     # 上游已建立，无需写全
```

### 5.3 修线上 bug（紧急分支）

```bash
git stash                       # 保存手头未完成的工作
git checkout master
git pull
git checkout -b hotfix-404
# 修复 → 提交
git commit -am "修复 404"
git checkout master
git merge --no-ff -m "合并 hotfix-404" hotfix-404
git push
git branch -d hotfix-404
git checkout -          # 回到原分支
git stash pop           # 取回工作现场
```

### 5.4 每日收工自检

```bash
git status               # 工作区是否干净
git branch -vv           # 哪些分支 ahead/behind、有没有 gone
git fetch --prune        # 同步远程状态并清理已删除分支
git stash list           # 有没有遗留的 stash
```

---

## 六、小结

| 目的 | 命令 |
| --- | --- |
| 看本地分支 | `git branch` |
| 看所有分支（含远程） | `git branch -a` |
| 看分支与上游的领先/落后 | `git branch -vv` |
| 克隆仓库 | `git clone <url>` |
| 浅克隆（大仓库/弱网） | `git clone --depth 1 <url>`，之后 `git fetch --unshallow` |
| 基于远程分支创建并切换本地分支 | `git checkout -b tianjin origin/tianjin` |
| 上述的现代写法 | `git switch -c tianjin --track origin/tianjin` |
| 给已有本地分支补上游 | `git branch -u origin/tianjin tianjin` |
| 同步远程分支信息 | `git fetch origin`（`--prune` 顺带清理） |

一句话总结：**`git branch` 让你看清分支、`git clone` 把仓库拿下来、`git checkout -b tianjin origin/tianjin` 让你在远程分支上开工并自动建立上下游关系**。三条命令背后的关键概念是“远程跟踪分支”和“上游关系”，把这两点理清，日常协作中绝大多数“推不上去 / 拉不下来”的问题都能定位。所有参数与自动行为都与 Git 版本相关，**以具体版本为准**，不确定时用 `git <cmd> -h` 查帮助。

## 相关笔记

- [git clone 失败](git-clone-failure.md)
- [git 删除文件](git-delete-file.md)
- [git 环境安装(linux)](git-install-linux.md)
- [git使用教程](git-tutorial.md)
- [git常用命令](git-common-commands.md)
