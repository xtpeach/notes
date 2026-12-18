---
title: Git使用教程
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# Git使用教程

> **一句话**：Git 的一切操作，都是在「工作区 / 暂存区 / 本地仓库 / 远程仓库」这四个区域之间搬运数据，并在提交图上移动指针。

## 一、Git 是什么？

Git 是目前世界上最先进的**分布式版本控制系统**（Distributed Version Control System）。

它的工作原理可以概括为四个区域之间的数据流动：

```text
  工作区            暂存区           本地仓库            远程仓库
 Workspace  ──add──▶  Index   ──commit──▶  Repository  ──push──▶  Remote
     ▲                   │                    │                     │
     └────── checkout / restore ─────────────┘◀──── fetch / pull ──┘
```

- **Workspace（工作区）**：你在电脑上看到、编辑的目录（不含 `.git`）。
- **Index / Stage（暂存区）**：存放在 `.git/index`，是“下一次提交的候选清单”。
- **Repository（仓库区 / 本地仓库）**：`.git` 目录里的对象库与引用，保存全部历史。
- **Remote（远程仓库）**：托管在 GitHub / GitLab / Gitee 等平台上的另一份完整仓库。

### 1.1 四个区域之间的数据流

```mermaid
flowchart LR
    W[工作区<br/>Workspace] -->|git add| I[暂存区<br/>Index]
    I -->|git commit| R[本地仓库<br/>.git/objects + refs]
    R -->|git push| O[远程仓库<br/>origin]
    O -->|git fetch| RT[远程跟踪分支<br/>origin/master]
    RT -->|git merge / rebase| R
    O -->|git pull| R
    R -->|git checkout / restore| W
    I -->|git checkout -- file| W
    W -.->|git stash| S[(stash 栈)]
    S -.->|git stash pop| W
```

图解说明：

- 正向流动是「add → commit → push」，每一步都只前进一层；逆向流动（fetch / pull / restore / checkout）则是把数据往回搬。
- `git pull` = `git fetch` + `git merge`（或 rebase），所以它会同时跨越两层；`git fetch` 只更新 `origin/*`，不碰你的工作区。
- `git stash` 是工作区的「旁路停车场」：不产生提交，也不进版本库历史，随时可以 pop 回来。

### 1.2 Git 的对象模型：一次提交到底存了什么

```text
                    refs/heads/master
                            │
                            ▼
                    ┌───────────────┐
                    │ commit 2b1e7c4│  ← 作者、时间、提交信息、parent
                    └───────┬───────┘
                            │ tree
                            ▼
                    ┌───────────────┐
                    │  tree 根目录   │
                    └───┬───────┬───┘
                        │       │
              ┌─────────▼──┐  ┌─▼──────────┐
              │ blob       │  │ tree 子目录│
              │ readme.txt │  │  src/      │
              │ "11111111" │  └─────┬──────┘
              └────────────┘        │
                                    ▼
                             ┌──────────────┐
                             │ blob a.java  │
                             └──────────────┘

        tag v1.0 ──▶ commit（附注标签则先指向一个 tag 对象，再指向 commit）
```

图解说明：

- **blob** 存文件内容（不含文件名）；**tree** 存「文件名 → blob/tree」的目录结构；**commit** 存「tree + parent + 作者 + 信息」；**tag** 是给 commit 起的固定别名。
- 相同的文件内容在 Git 里只存一份 blob，所以「改一行」只新增一个 blob + 一个 tree + 一个 commit，而不是整份副本。
- 分支（`refs/heads/*`）只是指向 commit 的指针，HEAD 又指向分支——这就是为什么创建分支是「秒级」的。

（另有一个容易混淆的概念 **stash**：用来临时“藏起”未提交的工作现场，见第八节。）

---

## 二、SVN 与 Git 最主要的区别

**SVN 是集中式版本控制系统**。版本库集中放在中央服务器上。干活的时候用的是自己的电脑，所以首先要从中央服务器得到最新的版本，然后干活，干完后需要把自己做完的活推送到中央服务器。集中式版本控制系统**必须联网才能工作**：局域网内带宽够大、速度够快还好，在互联网下网速慢就很难受。

**Git 是分布式版本控制系统**，没有中央服务器，每个人的电脑就是一个**完整的版本库**。工作的时候不需要联网，因为版本都在自己电脑上。既然每个人电脑上都有完整版本库，多人如何协作？比如自己在电脑上改了文件 A，其他人也在电脑上改了文件 A，这时双方只需把各自的修改推送给对方，就能互相看到对方的修改了。

对比表：

| 维度 | SVN（集中式） | Git（分布式） |
| --- | --- | --- |
| 版本库位置 | 只在中央服务器 | 每个克隆都是完整仓库 |
| 离线工作 | 基本不行 | 完全可行（提交、查看历史、分支都本地完成） |
| 分支 | 目录拷贝，代价大 | 指针操作，轻量、秒级 |
| 历史 | 线性，依赖服务器 | 本地完整历史，可任意回退 |
| 风险 | 服务器损坏可能丢历史 | 任意一份克隆都可作为备份 |
| 协作 | 依赖中央服务器在线 | 可通过远程仓库同步，也可点对点 |

```text
SVN（集中式）                       Git（分布式）

      ┌──────────────┐                   ┌──────────────┐
      │  中央服务器   │                   │   origin     │
      │ 版本库(唯一)  │                   │ (远端副本)    │
      └──┬───┬───┬───┘                   └──┬────────┬──┘
         │   │   │                          │        │
    ┌────▼┐┌─▼──┐┌▼────┐              ┌────▼───┐┌───▼────┐
    │开发A││开发B││开发C│              │ 克隆A  ││ 克隆B  │
    │只有 ││只有 ││只有 │              │完整历史 ││完整历史 │
    │工作区││工作区││工作区│              │+工作区 ││+工作区 │
    └─────┘└────┘└─────┘              └────────┘└────────┘

  断网 = 不能提交/看历史              断网 = 提交、看历史、开分支全都可以
  服务器挂 = 历史可能丢               任意一份克隆 = 完整备份
```

图解说明：

- SVN 客户端本地只有「工作副本」，历史只存在于服务器；Git 的每次克隆都把 `.git` 完整带走。
- 这直接决定了两个能力：**离线提交**和**任意克隆都是备份**，也解释了为什么 Git 分支可以随便开。
- 也正因为历史人人都有，「改写已推送历史」在 Git 里才格外危险——别人手里都有一份你的旧历史。

---

## 三、在 Windows 上如何安装 Git

`msysgit` 是 Windows 版的 Git（现在的官方安装包通常叫 **Git for Windows**，其核心仍包含 MSYS2 运行环境与 Git Bash）。

做法：从网上下载安装包，一路默认安装即可。安装完成后，在开始菜单里找到 “Git --> Git Bash”，会弹出一个类似命令窗口的东西，就说明 Git 安装成功。

安装完成后还需要最后一步设置。因为 Git 是分布式版本控制系统，需要填写用户名和邮箱作为一个标识：

```bash
git config --global user.name  "yourname"
git config --global user.email "youremail@example.com"
```

注意：`git config --global` 参数表示**你这台机器上所有的 Git 仓库都会使用这个配置**；当然你也可以对某个仓库指定不同的用户名和邮箱（去掉 `--global`，即为仓库级配置，写入 `.git/config`）。

验证：

```bash
git config --list
git config user.name
```

---

## 四、如何操作

### 4.1 创建版本库

**什么是版本库？** 版本库又名仓库，英文名 repository。你可以简单理解为一个目录：这个目录里的所有文件都可以被 Git 管理起来，每个文件的修改、删除，Git 都能跟踪，以便任何时刻都可以追踪历史，或者在将来某个时刻把文件“还原”。

所以创建一个版本库非常简单。原文示例是在 `D:\www` 下新建一个 `testgit` 目录，然后：

```bash
cd D:/www/testgit
git init
# 输出：Initialized empty Git repository in D:/www/testgit/.git/
```

这时候 `testgit` 目录下会多出一个 `.git` 目录，这个目录是 Git 用来跟踪管理版本的。**没事千万不要手动乱改这个目录里的文件**，否则会把 git 仓库破坏掉。

### 4.2 把文件添加到版本库

首先要明确一点：**所有的版本控制系统只能跟踪文本文件的改动**，比如 txt 文件、网页、所有程序的代码等，Git 也不例外。版本控制系统可以告诉你每次的改动；但图片、视频这类二进制文件，虽然也能由版本控制系统管理，却**没法跟踪文件的变化**，只能把二进制文件的每次改动串起来——也就是知道图片从 1kb 变成 2kb，但到底改了啥，版本控制也不知道。

演示：在 `testgit` 目录下新建记事本文件 `readme.txt`，内容为 `11111111`。

**第一步**：使用 `git add readme.txt` 添加到暂存区。

```bash
$ git add readme.txt
# 没有任何提示，说明已经添加成功（Git 的设计哲学：没有消息就是好消息）
```

**第二步**：用 `git commit` 告诉 Git，把文件提交到仓库。

```bash
$ git commit -m "添加 readme.txt"
[master (root-commit) 6fcfc89] 添加 readme.txt
 1 file changed, 1 insertion(+)
 create mode 100644 readme.txt
```

### 4.3 查看状态与差异

已经提交了 `readme.txt`，可以通过 `git status` 查看是否还有文件未提交：

```bash
$ git status
On branch master
nothing to commit, working tree clean
```

现在继续改 `readme.txt`，在下面添加一行 `2222222222`，再用 `git status` 查看：

```bash
$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   readme.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

上面的命令告诉我们：`readme.txt` 文件已被修改，但修改尚未提交。

`pwd` 命令用于显示当前所在的目录。

接下来想看 `readme.txt` 到底改了什么内容：

```bash
$ git diff readme.txt
diff --git a/readme.txt b/readme.txt
index 1f7391f..a30d1ee 100644
--- a/readme.txt
+++ b/readme.txt
@@ -1 +1,2 @@
 11111111
+2222222222
```

可以看到，`readme.txt` 内容从一行 `11111111` 变成两行，新增了一行 `22222222`。

知道了修改内容后，可以放心提交到仓库了。**提交修改和提交新文件是一样的两步**：第一步 `git add`，第二步 `git commit`。

```bash
git add readme.txt
git commit -m "增加一行 22222222"
```

---

## 五、版本回退

继续对 `readme.txt` 修改，再增加一行内容 `33333333333333`，并提交：

```bash
echo "33333333333333" >> readme.txt
git add readme.txt
git commit -m "增加内容 333333"
```

现在对 `readme.txt` 做了三次修改，想查看历史记录：

```bash
$ git log
commit 2b1e7c4 (HEAD -> master) 增加内容 333333
commit a30d1ee 增加内容 222222
commit 6fcfc89 添加 readme.txt
```

`git log` 命令**从最近到最远**显示日志，我们可以看到最近三次提交，最近的一次是“增加内容为 333333”，上一次是“添加内容 222222”，第一次默认是 111111。

如果嫌上面显示的信息太多，可以使用：

```bash
$ git log --pretty=oneline
2b1e7c4d5f... 增加内容 333333
a30d1ee9c1... 增加内容 222222
6fcfc89a2b... 添加 readme.txt
```

### 5.1 回退到上一个版本

```bash
git reset --hard HEAD^
```

要回退到上上个版本只需把 `HEAD^` 改成 `HEAD^^`，以此类推。

如果要回退到前 100 个版本，用上面的方法肯定不方便，可以使用简便命令：

```bash
git reset --hard HEAD~100
```

回退后再用 `cat readme.txt` 查看内容：

```bash
$ cat readme.txt
11111111
2222222222
```

可以看到内容已经回退到上一个版本了。继续用 `git log` 查看历史记录，会发现“增加 333333 内容”的那条提交我们看不到了——`reset` 是移动分支指针，历史仍在对象库里，只是不再被当前分支引用。

### 5.2 回到“已经回退掉”的最新版本

现在想回到有 `333333` 内容的最新版本，怎么恢复？可以通过**版本号**回退：

```bash
git reset --hard 版本号
```

但问题是：如果已经关掉过一次命令行，或者根本不知道 `333` 那条的版本号怎么办？可以用：

```bash
$ git reflog
2b1e7c4 (HEAD@{0}) reset: moving to HEAD^
6fcfc89 (HEAD@{1}) commit: 添加 readme.txt
a30d1ee (HEAD@{2}) commit: 增加内容 222222
2b1e7c4 (HEAD@{3}) commit: 增加内容 333333
```

通过上面的显示我们可以知道，增加内容 3333 的版本号是 `6fcfc89`（示例中的提交号，实际以自己的为准）。于是：

```bash
git reset --hard 6fcfc89
```

可以看到目前已经是最新的版本了。

**要点**：`git reflog` 记录的是**本地 HEAD 的移动历史**，是“后悔药”。它只能救回本地操作过的提交，且受 `gc.reflogExpire`（默认 90 天）限制，**以具体版本与配置为准**。

### 5.3 回退时指针是怎么动的

```text
回退前：
  6fcfc89 ── a30d1ee ── 2b1e7c4
                             ▲
                     master ─┘   HEAD → master

git reset --hard HEAD^   （把 master 往左挪一格）
  6fcfc89 ── a30d1ee ── 2b1e7c4
                 ▲           ╎
         master ─┘           ╎ 提交还在对象库里，只是没人引用了
                             ╎ （reflog 里仍能找到它）
回退后：
  HEAD → master → a30d1ee

再 git reset --hard 2b1e7c4   （指针挪回去，提交原样复活）
```

图解说明：

- `reset` **从不删除提交**，它只是移动分支指针；被丢下的提交变成「不可达对象」，要等 `git gc` 才会真正回收。
- 这就是为什么 `git reflog` 能当后悔药——它记的是「指针每一步移到哪」，与提交是否可达无关。
- `--hard` 会连工作区一起重置，所以**未提交**的改动才是真正丢失的东西，reflog 救不回它们。

---

## 六、理解工作区与暂存区的区别

**工作区**：就是你在电脑上看到的目录，比如 `testgit` 目录里的文件（`.git` 隐藏目录除外），或者以后需要再新建的目录文件等，都属于工作区范畴。

**版本库（Repository）**：工作区有一个隐藏目录 `.git`，这个不属于工作区，这是版本库。版本库里面存了很多东西，其中最重要的就是 **stage（暂存区）**，还有 Git 为我们自动创建的第一个分支 **master**，以及指向 master 的一个指针 **HEAD**。

> 严格说，HEAD 指向当前分支（master），master 指向最新的提交。

前面说过使用 Git 提交文件到版本库有两步：

- **第一步**：使用 `git add` 把文件添加进去，实际上就是把文件添加到**暂存区**。
- **第二步**：使用 `git commit` 提交更改，实际上就是把**暂存区的所有内容**提交到当前分支上。

演示：在 `readme.txt` 再添加一行内容 `4444444`，接着在目录下新建一个文件 `test.txt`，内容为 `test`，先用 `git status` 查看状态：

```bash
$ git status
On branch master
Changes not staged for commit:
        modified:   readme.txt

Untracked files:
        test.txt
```

`modified` 表示“已跟踪但未暂存”，`Untracked files` 表示“从未被跟踪”。

先把两个文件都添加到暂存区，再查看状态：

```bash
$ git add readme.txt test.txt
$ git status
On branch master
Changes to be committed:
        new file:   test.txt
        modified:   readme.txt
```

接着可以一次性提交到分支上：

```bash
$ git commit -m "添加 test.txt 与 readme.txt 第四行"
[master 0c9f1d2] 添加 test.txt 与 readme.txt 第四行
 2 files changed, 2 insertions(+)
 create mode 100644 test.txt
```

**关键区分**：`git diff` 看的是“工作区 vs 暂存区”，`git diff --cached`（或 `--staged`）看的是“暂存区 vs HEAD”。搞清这三个层次（HEAD / index / working tree），Git 的绝大部分行为都能解释得通。

```text
        工作区            暂存区            HEAD（最近一次提交）
      working tree        index              commit
     ┌───────────┐     ┌───────────┐     ┌───────────┐
     │ readme: 4行│     │ readme: 3行│     │ readme: 3行│
     │ +test.txt │     │           │     │           │
     └─────┬─────┘     └─────┬─────┘     └─────┬─────┘
           │                 │                 │
           └── git diff ─────►│                 │
           │      （未暂存的改动）             │
                             └── git diff --cached ──►│
                                   （已暂存、待提交的改动）
           └─────────── git diff HEAD ───────────────►
                        （工作区与最近提交的全部差异）
```

图解说明：

- 三个区域是三份快照，**两两相减**就得到三种 `git diff`；搞混它们是新手最常见的困惑来源。
- `git status` 里的 `Changes not staged` 对应第一段差异，`Changes to be committed` 对应第二段。
- 只要记住「add 是把改动从工作区搬进暂存区」，`git restore` / `git reset` / `git checkout --` 这些撤销命令谁动哪一层就一目了然。

---

## 七、撤销修改和删除文件

### 7.1 撤销修改

比如现在在 `readme.txt` 里面增加一行内容 `555555555555`，先通过 `git status` 查看：

```text
        modified:   readme.txt
```

在未提交之前，发现添加的 `5555555555555` 内容有误，需要马上恢复以前的版本。可以有如下几种方法：

**第一**：如果我知道要删掉哪些内容，直接手动更改去掉那些需要删的内容，然后 `add` 添加到暂存区，最后 `commit` 掉。

**第二**：按以前的方法直接恢复到上一个版本，使用 `git reset --hard HEAD^`。

**第三**（更精细）：使用撤销命令。先用 `git status` 查看当前状态，Git 会提示：

```text
  (use "git restore <file>..." to discard changes in working directory)
```

也就是 `git checkout -- file` 可以丢弃工作区的修改：

```bash
git checkout -- readme.txt
```

命令 `git checkout -- readme.txt` 的意思就是，把 `readme.txt` 文件在**工作区**做的修改全部撤销。这里有 2 种情况：

1. `readme.txt` 自动修改后，**还没有放到暂存区**，使用撤销修改就回到和版本库一模一样的状态。
2. `readme.txt` **已经放入暂存区**，接着又作了修改，撤销修改就回到**添加到暂存区后的状态**。

对于第二种情况，继续做 demo：现在对 `readme.txt` 添加一行内容 `6666666666666`，`git add` 增加到暂存区后，接着添加内容 `7777777`，想通过撤销命令让其回到**暂存区后的状态**：

```bash
$ git add readme.txt         # 6666666 已进暂存区
# 再手工加上 7777777
$ git checkout -- readme.txt # 丢弃 7777777 这一处工作区修改，保留暂存区里的 6666666
$ git status
On branch master
Changes to be committed:
        modified:   readme.txt   # 暂存区里的内容仍在
```

> **注意**：命令 `git checkout -- readme.txt` 中的 `--` 很重要。如果没有 `--`，命令就变成“创建/切换分支”了。（较新版本推荐用 `git restore readme.txt`，语义更明确，**以具体版本为准**。）

### 7.2 删除文件

假如现在版本库 `testgit` 目录添加一个文件 `b.txt`，然后提交：

```bash
echo "bbb" > b.txt
git add b.txt
git commit -m "添加 b.txt"
```

一般情况下，可以直接在文件目录中把文件删了，或者使用 `rm` 命令：

```bash
rm b.txt
git status
# Changes not staged for commit:
#         deleted:    b.txt
```

如果想彻底从版本库中删掉此文件，可以再执行 `commit` 提交掉。

只要**没有 commit 之前**，想在版本库中恢复此文件：

```bash
git checkout -- b.txt
```

再来看看 `testgit` 目录，文件又回来了（此时目录里有 3 个文件）。

> 更推荐用 `git rm b.txt`：它同时删除工作区文件并把删除登记进暂存区，一步完成；`git rm --cached b.txt` 则只停止跟踪而不删文件。

---

## 八、远程仓库

在了解之前，先注册 GitHub 账号。由于你的本地 Git 仓库和 GitHub 仓库之间的传输是通过 **SSH 加密**的，所以需要一点设置。

### 8.1 第一步：创建 SSH Key

在用户主目录下看看有没有 `.ssh` 目录，如果有，再看看这个目录下有没有 `id_rsa` 和 `id_rsa.pub` 这两个文件。如果有，直接跳过；没有的话，打开命令行输入：

```bash
ssh-keygen -t rsa -C "youremail@example.com"
```

（原文中的邮箱与引号写法有笔误，注意 `-C` 是半角减号，引号用英文双引号。）

一路回车，会在 `~/.ssh` 下生成两个文件：

- `id_rsa` 是**私钥**，不能泄露出去；
- `id_rsa.pub` 是**公钥**，可以放心地告诉任何人。

现代做法也可以用更安全的算法（**需较新 OpenSSH，以具体版本为准**）：

```bash
ssh-keygen -t ed25519 -C "youremail@example.com"
```

### 8.2 第二步：把公钥添加到 GitHub

登录 GitHub，打开 “Settings” 中的 “SSH Keys” 页面，点击 “Add SSH Key”，填上任意 title，在 Key 文本框里粘贴 `id_rsa.pub` 文件的内容，点击 “Add Key”，就应该可以看到已经添加的 key。

验证连通性：

```bash
ssh -T git@github.com
# 首次会提示确认指纹，输入 yes
```

### 8.3 如何添加远程库

现在的情景是：我们已经在本地创建了一个 Git 仓库，又想在 GitHub 创建一个 Git 仓库，并且希望这两个仓库进行远程同步。这样 GitHub 的仓库可以作为备份，其他人也可以通过该仓库来协作。

首先，登录 GitHub，在右上角找到 “create a new repo” 创建一个新的仓库。在 Repository name 填入 `testgit`，其他保持默认设置，点击 “Create repository” 按钮，就成功地创建了一个新的 Git 仓库。

目前，GitHub 上的这个 `testgit` 仓库还是空的。GitHub 告诉我们，可以从这个仓库克隆出新的仓库，也可以把一个已有的本地仓库与之关联，然后把本地仓库的内容推送到 GitHub 仓库。

根据 GitHub 的提示，在本地的 `testgit` 仓库下运行命令：

```bash
git remote add origin https://github.com/tugenhua0707/testgit.git
```

把本地库的内容推送到远程，使用 `git push` 命令，实际上是把**当前分支 master** 推送到远程。

由于远程库是空的，我们第一次推送 master 分支时，加上 `-u` 参数：

```bash
git push -u origin master
```

Git 不但会把本地的 master 分支内容推送到远程新的 master 分支，还会把本地的 master 分支和远程的 master 分支**关联（跟踪）**起来，在以后的推送或者拉取时就可以简化命令。推送成功后，可以立刻在 GitHub 页面中看到远程库的内容已经和本地一模一样了（此时会要求输入 GitHub 的用户名和密码）。

从现在起，只要本地作了提交，就可以通过如下命令推送：

```bash
git push origin master
```

### 8.4 如何从远程库克隆

上面了解了“先有本地库，后有远程库”时如何关联远程库。现在反过来：假如远程库有新的内容，想克隆到本地来。

首先，登录 GitHub，创建一个新的仓库，名字叫 `testgit2`。把本地 master 分支的最新修改推送到 GitHub 上，现在你就拥有了真正的分布式版本库了。

现在，远程库已经准备好了，下一步是使用 `git clone` 克隆一个本地库：

```bash
git clone https://github.com/tugenhua0707/testgit2.git
```

接着在本地目录下会生成 `testgit2` 目录。

`git clone` 的完整形态（常用参数）：

```bash
git clone <url>                 # 克隆到以仓库名命名的目录
git clone <url> mydir           # 指定目录名
git clone --depth 1 <url>       # 浅克隆，只要最近一次提交
git clone -b <branch> <url>     # 克隆后直接检出指定分支
git clone --recursive <url>     # 连同子模块一起克隆
```

---

## 九、创建与合并分支

在版本回退里已经知道：每次提交，Git 都把它们串成一条时间线，这条时间线就是一个分支。截止到目前，只有一条时间线，在 Git 里这个分支叫**主分支**，即 `master` 分支。**HEAD 严格来说不是指向提交，而是指向 master，master 才是指向提交的**，所以 HEAD 指向的就是当前分支。

### 9.1 创建并切换分支

```bash
git checkout -b dev
```

`git checkout` 命令加上 `-b` 参数表示**创建并切换**，相当于如下 2 条命令：

```bash
git branch dev
git checkout dev
```

（较新版本推荐 `git switch -c dev`，语义更清晰，**以具体版本为准**。）

`git branch` 查看分支，会列出所有的分支，**当前分支前面会添加一个星号**：

```bash
$ git branch
* dev
  master
```

然后在 dev 分支上继续做 demo，比如在 `readme.txt` 再增加一行 `7777777777777`：

```bash
cat readme.txt          # 先查看当前内容
echo "7777777777777" >> readme.txt
git add readme.txt
git commit -m "dev 分支增加 77777777"
```

现在 dev 分支工作已完成，切换到主分支 master 上，继续查看 `readme.txt` 内容——会发现 `77777777` 那一行**不见了**，这正是分支隔离的效果：

```bash
git checkout master
cat readme.txt
```

### 9.2 合并分支

把 dev 分支上的内容合并到 master 上，可以在 master 分支上使用：

```bash
git merge dev
```

`git merge` 命令用于合并指定分支到**当前分支**上。合并后，再查看 `readme.txt` 内容，可以看到和 dev 分支最新提交的完全一样。

注意到上面的 `Fast-forward` 信息，Git 告诉我们这次合并是“**快进模式**”，也就是直接把 master 指向 dev 的当前提交，所以合并速度非常快。

合并完成后，可以接着删除 dev 分支：

```bash
git branch -d dev
```

### 9.3 分支操作命令总结

| 操作 | 命令 |
| --- | --- |
| 查看分支 | `git branch` |
| 创建分支 | `git branch name` |
| 切换分支 | `git checkout name` |
| 创建 + 切换分支 | `git checkout -b name` |
| 合并某分支到当前分支 | `git merge name` |
| 删除分支 | `git branch -d name` |

补充：

```bash
git branch -a          # 含远程分支
git branch -D name     # 强制删除未合并的分支
git branch -m old new  # 重命名分支
```

### 9.3.1 三种「合流」方式的历史形状

```text
起点：A ── B              master 在 B，dev 从 B 分出去后有 C、D

① Fast-forward（master 无独有提交）
   A ── B ── C ── D
                     ▲
                master ┘          没有合并提交，只是指针前移

② --no-ff（强制留合并记录）
   A ── B ── C ── D
          \          ╱
           ── M ────             master → M（两个父提交：B 侧与 D）
              ▲
         master ┘

③ rebase（把 dev 的提交重放到 master 之上）
   A ── B ── X ── C' ── D'        C、D 被复制成 C'、D'（哈希已变）
                             ▲
                       dev/master ┘      历史是线性的，看不出曾有分叉
```

图解说明：

- Fast-forward 最快但**抹掉了分支痕迹**，日后看历史不知道曾经有过 dev；`--no-ff` 用一条合并提交把边界留下来。
- rebase 得到最干净的线性历史，代价是**提交哈希全部改变**，所以只能用于还没推给别人用的分支。
- 团队里常见搭配：特性分支拉取主分支用 rebase，特性分支合回主分支用 merge（`--no-ff`）。

### 9.4 如何解决冲突

一步一步来：

1. 新建一个新分支 `fenzhi1`，在 `readme.txt` 添加一行内容 `8888888`，然后提交：

```bash
git checkout -b fenzhi1
echo "8888888" >> readme.txt
git add readme.txt && git commit -m "fenzhi1: 8888888"
```

2. 切换到 master 分支，也在最后一行添加内容，内容为 `99999999`：

```bash
git checkout master
echo "99999999" >> readme.txt
git add readme.txt && git commit -m "master: 99999999"
```

3. 现在在 master 分支上合并 `fenzhi1`：

```bash
$ git merge fenzhi1
Auto-merging readme.txt
CONFLICT (content): Merge conflict in readme.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Git 用 `<<<<<<<`、`=======`、`>>>>>>>` 标记出不同分支的内容，其中 `<<<HEAD` 是指主分支修改的内容，`>>>fenzhi1` 是指 fenzhi1 上修改的内容：

```text
11111111
2222222222
33333333333333
4444444
<<<<<<< HEAD
99999999
=======
8888888
>>>>>>> fenzhi1
```

我们把冲突内容手动改成想要的样子后保存，然后：

```bash
git add readme.txt          # 标记冲突已解决
git commit -m "解决 fenzhi1 合并冲突"
```

如果想查看分支合并的情况，使用 `git log`：

```bash
git log --graph --pretty=oneline --abbrev-commit
```

> 冲突时 Git 会停在“合并进行中”的状态；想放弃这次合并可以 `git merge --abort`（或 `git reset --hard`），**注意后者会丢弃工作区改动**。

```mermaid
flowchart TD
    A[git merge fenzhi1] --> B{有冲突?}
    B -->|否| C[自动生成合并提交<br/>结束]
    B -->|是| D[Git 停住<br/>工作区写入冲突标记]
    D --> E[git status 查看 both modified 文件]
    E --> F{想放弃?}
    F -->|是| G[git merge --abort<br/>回到合并前]
    F -->|否| H[手工编辑文件<br/>删掉 &lt;&lt;&lt;&lt; ==== &gt;&gt;&gt;&gt; 标记]
    H --> I[git add 标记已解决]
    I --> J[git commit 完成合并]
    J --> K[git log --graph 核对历史]
    G --> L[结束]
    K --> L
```

图解说明：

- 冲突不是报错，而是 Git 主动「停下来问你」——它不会替你猜业务意图。
- **必须先 `git add` 再 `git commit`**：只改文件不 add，Git 仍认为冲突未解决，commit 会被拒绝。
- `git merge --abort` 是安全出口，只在合并进行中有效；合并完成后再想反悔就要靠 `git reflog` 或 `git revert -m`。

### 9.5 分支管理策略

通常合并分支时，Git 一般使用 “Fast forward” 模式。在这种模式下，删除分支后**会丢掉分支信息**（从历史里看不出曾经有过一个分支）。现在使用带参数 `--no-ff` 来禁用 “Fast forward” 模式。demo 步骤如下：

1. 创建一个 dev 分支；
2. 修改 `readme.txt` 内容；
3. 添加到暂存区（`git add`）；
4. 切换回主分支（master）；
5. 合并 dev 分支，使用命令：

```bash
git merge --no-ff -m "注释" dev
```

6. 查看历史记录。

因为本次合并要创建一个新的 commit，所以 `-m` 后面要写提交说明。

**分支策略**：master 主分支应该是非常稳定的，也就是用来发布新版本，一般情况下**不允许在上面干活**；干活一般在新建的 dev 分支上进行，干完后，比如要发布、或者说 dev 分支代码稳定后，再合并到主分支 master 上来。

常见团队模型：`master`（稳定发布）← `dev`（集成）← `feature/*`（特性）、`release/*`（发布准备）、`hotfix/*`（线上紧急修复）。

---

## 十、bug 分支

在开发中会经常碰到 bug 问题，有了 bug 就需要修复。在 Git 中分支是很强大的，**每个 bug 都可以通过一个临时分支来修复**，修复完成后合并分支，然后将临时分支删除掉。

比如在开发中接到一个 404 bug，可以创建一个 404 分支来修复它，但是当前的 dev 分支上的工作还没有提交。并不是不想提交，而是工作进行到一半，比如这个分支的 bug 要 2 天完成，而 issue-404 的 bug 需要 5 小时内完成。怎么办呢？

还好，Git 提供了一个 **stash** 功能，可以把当前工作现场“隐藏起来”，等以后恢复现场后继续工作：

```bash
$ git stash
Saved working directory and index state WIP on dev: 0c9f1d2 添加 test.txt 与 readme.txt 第四行
```

此时工作区是干净的，可以放心切换分支。所以现在可以通过创建 `issue-404` 分支来修复 bug 了。

首先确定在哪个分支上修复 bug，比如现在是在主分支 master 上修复，于是在 master 分支上创建一个临时分支：

```bash
git checkout master
git checkout -b issue-404
# 修复 bug，然后提交
git add readme.txt
git commit -m "修复 404 bug"
```

修复完成后，切换到 master 分支上，并完成合并，最后删除 `issue-404` 分支：

```bash
git checkout master
git merge --no-ff -m "合并 issue-404" issue-404
git branch -d issue-404
```

现在，回到 dev 分支上干活：

```bash
git checkout dev
git status
# nothing to commit, working tree clean
```

工作区是干净的，那么工作现场去哪里了？使用 `git stash list` 查看：

```bash
$ git stash list
stash@{0}: WIP on dev: 0c9f1d2 添加 test.txt 与 readme.txt 第四行
```

工作现场还在，Git 把 stash 内容存在某个地方了，需要恢复一下，可以使用如下 2 个方法：

1. `git stash apply` 恢复，恢复后 stash 内容**并不删除**，你需要使用命令 `git stash drop` 来删除。
2. 另一种方式是使用 `git stash pop`，**恢复的同时把 stash 内容也删除了**。

```bash
$ git stash pop
On branch dev
Changes not staged for commit:
        modified:   readme.txt
Dropped refs/stash@{0} (2a5f0f1c...)
```

其他 stash 常用命令：

```bash
git stash show -p        # 查看某个 stash 的具体改动
git stash apply stash@{1}# 恢复指定 stash
git stash clear          # 清空所有 stash（不可恢复，谨慎）
git stash branch <name>  # 基于 stash 创建分支（常用于恢复冲突）
```

```mermaid
stateDiagram-v2
    [*] --> 工作中: dev 分支改到一半
    工作中 --> 工作区干净: git stash
    工作区干净 --> 修复中: git checkout -b issue-404
    修复中 --> master已合并: 修复完 merge --no-ff 回 master
    master已合并 --> 工作中: git checkout dev
    工作中 --> 工作区干净: git stash pop / apply
    工作区干净 --> [*]: 提交或丢弃

    note right of 工作区干净
        stash 栈里存着 WIP
        apply = 恢复但保留
        pop   = 恢复并删除
    end note
```

图解说明：

- stash 的本质是「把工作区与暂存区的改动打包成一个特殊的提交对象，挂到 `refs/stash` 上」，所以它不污染分支历史。
- 关键约束是**切换分支前工作区必须干净**，stash 正是为「活没干完但必须切走」准备的。
- `pop` 一旦成功就删掉了栈顶条目；`apply` + `drop` 分两步，更适合「不确定恢复后会不会冲突」的场景。

---

## 十一、多人协作

当你从远程库克隆时候，实际上 Git 自动把本地的 master 分支和远程的 master 分支对应起来了，并且远程库的默认名称是 **origin**。

```bash
git remote        # 查看远程库信息，输出：origin
git remote -v     # 查看远程库的详细信息
```

输出示例：

```text
origin  https://github.com/tugenhua0707/testgit.git (fetch)
origin  https://github.com/tugenhua0707/testgit.git (push)
```

### 11.1 推送分支

推送分支就是把该分支上所有本地提交推送到远程库中。推送时**要指定本地分支**，这样 Git 就会把该分支推送到远程库对应的远程分支上：

```bash
git push origin master
```

例如 GitHub 上的 `readme.txt` 与本地的 `readme.txt` 不同步，想把本地更新的 `readme.txt` 推送到远程库：

```bash
git add readme.txt
git commit -m "更新 readme.txt"
git push origin master
```

推送成功后可以在 GitHub 页面上看到内容已同步。如果要推送到其他分支，比如 dev 分支，还是那个命令：

```bash
git push origin dev
```

那么一般情况下，哪些分支要推送呢？

- **master 分支是主分支，因此要时刻与远程同步。**
- **一些修复 bug 的分支不需要推送到远程**，可以先合并到主分支上，然后把主分支 master 推送到远程去。
- 特性分支（feature）是否推送，取决于是否需要他人协作或作为备份。

### 11.2 抓取分支

多人协作时，大家都会往 master 分支上推送各自的修改。现在可以模拟另外一个同事：在另一台电脑上（注意要把 SSH key 添加到 GitHub 上），或者同一台电脑上另外一个目录克隆，新建一个目录名字叫 `testgit2`。

但首先要把 dev 分支也推送到远程去：

```bash
git push origin dev
```

接着进入 `testgit2` 目录，克隆远程的库到本地：

```bash
git clone https://github.com/tugenhua0707/testgit.git testgit2
cd testgit2
```

此时 `git branch` 只能看到本地的 master。小伙伴要在 dev 分支上做开发，就必须把远程 origin 的 dev 分支取到本地来，于是使用命令创建本地 dev 分支：

```bash
git checkout -b dev origin/dev
```

（等价：`git switch -c dev --track origin/dev`；或 `git branch --track dev origin/dev`。）

现在小伙伴们就可以在 dev 分支上做开发了，开发完成后把 dev 分支推送到远程库。

小伙伴们已经向 `origin/dev` 分支上推送了提交，而我在我的目录下也对同样的文件同一个地方作了修改，也试图推送到远程库时：

```text
$ git push origin dev
To https://github.com/tugenhua0707/testgit.git
 ! [rejected]        dev -> dev (fetch first)
error: failed to push some refs to 'https://github.com/tugenhua0707/testgit.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. ...
```

推送失败，因为小伙伴最新提交的和我试图推送的有冲突。解决的办法很简单，上面已经提示我们：**先用 `git pull` 把最新的提交从 `origin/dev` 抓下来，然后在本地合并，解决冲突，再推送。**

`git pull` 也可能失败，原因是**没有指定本地 dev 分支与远程 `origin/dev` 分支的链接**：

```text
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
```

根据提示，设置 dev 和 `origin/dev` 的链接：

```bash
git branch --set-upstream-to=origin/dev dev
# 或（较新版本）：git branch -u origin/dev dev
```

这回 `git pull` 成功，但是合并有冲突，需要手动解决。解决的方法和分支管理中的“解决冲突”完全一样：改文件 → `git add` → `git commit` → 再 `push`：

```bash
# 手动改完 readme.txt 后
git add readme.txt
git commit -m "解决与同事的冲突"
git push origin dev
```

> 补充：`git pull` 本质是 `git fetch` + `git merge`。想先看清楚再合并，可以分两步：`git fetch origin` → `git log origin/dev` → `git merge origin/dev`。

### 11.3 多人协作工作模式

因此，多人协作工作模式一般是这样的：

1. 首先，可以试图用 `git push origin branch-name` 推送自己的修改。
2. 如果推送失败，则因为远程分支比你的本地更新，需要先用 `git pull` 试图合并。
3. 如果合并有冲突，则需要解决冲突，并在本地提交；再用 `git push origin branch-name` 推送。

```mermaid
sequenceDiagram
    participant Me as 我（本地 dev）
    participant O as origin/dev
    participant C as 同事
    Note over O: 同事先推送了 C1
    C->>O: git push（C1）
    Me->>Me: 本地提交 M1、M2
    Me->>O: git push origin dev
    O-->>Me: ! [rejected] fetch first
    Me->>O: git pull（fetch + merge）
    O-->>Me: 取回 C1
    Me->>Me: 合并，若冲突则手改 + add + commit
    Me->>O: git push origin dev ✅
    Note over Me,O: 远端历史 = C1 + M1 + M2 + 合并提交
```

图解说明：

- `push` 被拒**不是错误**，而是 Git 在保护别人的提交：远端有你没有的东西时，不允许你直接覆盖。
- 正确出口永远是「先拉后推」，而不是 `--force`；强推只适用于确认该分支只有你一个人在用。
- 冲突会在 `git pull` 之后的合并阶段暴露，处理方式和本地分支合并完全一样。

---

## 十二、常见问题与注意事项

1. **`--` 不能省**：`git checkout -- file` 中的 `--` 很重要，否则会被当成切换分支。
2. **不要在 master 上直接干活**：按分支策略，master 保持稳定；一切改动走特性分支。
3. **`git reset --hard` 会丢弃工作区改动**：不可逆（除非靠 reflog 救提交），执行前先 `git status` 确认。
4. **`git reset` 与 `git revert` 的区别**：`reset` 改写历史（移动指针），**不要对已推送到公共分支的提交使用**；`revert` 生成一个反向提交，历史保持线性可追溯，适合公共分支。
5. **Fast-forward 合并会丢失分支信息**：需要保留分支痕迹时用 `git merge --no-ff -m "注释" branch`。
6. **未提交就切换分支**：Git 会拒绝或带着改动切换，容易混乱。养成“切换前 `git status` 是干净的”或“先 `git stash`”的习惯。
7. **二进制文件无法 diff**：Git 只能跟踪大小变化。想比较图片/文档需要专门的 diff 工具或 LFS。
8. **不要把密码、令牌、密钥提交进仓库**。误提交后仅 `git rm` 不够，**历史里仍然存在**，需要重写历史并轮换密钥。
9. **大文件**：单文件过大（平台一般限制 100MB 左右，**以各平台规则为准**）会被拒绝推送，需要 Git LFS 或清理历史。
10. **换行符问题**：Windows 与 Linux 混用时建议配置 `core.autocrlf` / `.gitattributes`，避免整文件 diff。
11. **SSH 私钥权限**：Linux 上 `~/.ssh/id_rsa` 权限必须是 600，否则 OpenSSH 会拒绝使用。
12. **版本差异**：`git switch` / `git restore` 需 2.23+；`git branch -u`、部分克隆等也都是较新特性，**以具体版本为准**。

---

## 十三、小结

- Git 是分布式版本控制系统，**四个区域**：工作区、暂存区、本地仓库、远程仓库；**两步提交**：`git add`（进暂存区）→ `git commit`（进分支）。
- 回退靠 `git reset --hard HEAD^` / `HEAD~N` / 版本号；救回“回退掉的提交”靠 `git reflog`。
- 撤销工作区改动：`git checkout -- file`（或 `git restore file`）；`--` 不能省。
- 远程协作：`git remote add origin <url>` → `git push -u origin master`；反向用 `git clone`。
- 分支是 Git 的灵魂：创建/切换/合并/删除都很轻量；冲突用 `<<<<<<< ======= >>>>>>>` 标记，手改后 `add` + `commit`。
- 用 `--no-ff` 保留分支历史；用 `git stash` / `git stash pop` 临时保存工作现场。
- 多人协作三步：**push → 失败则 pull → 解决冲突后再 push**。
- 所有命令行为都与 Git 版本相关，**以具体版本为准**；不确定时先 `git <cmd> -h` 看帮助。

## 相关笔记

- [git clone 失败](git-clone-failure.md)
- [git 删除文件](git-delete-file.md)
- [git 环境安装(linux)](git-install-linux.md)
- [git工作常用命令](git-work-commands.md)
- [git常用命令](git-common-commands.md)
