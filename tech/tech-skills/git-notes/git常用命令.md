---
title: Git常用命令
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# Git常用命令

## 一、使用说明

这份笔记是一份**按场景分组的 Git 命令速查表**。原始记录只列出了命令与一句话注释，这里在保留全部命令的基础上，为每条命令补充了准确的语义、常见变体、输出示例与注意事项。

阅读前提（四个区域的模型）：

```text
  工作区 ──git add──▶ 暂存区 ──git commit──▶ 本地仓库 ──git push──▶ 远程仓库
Workspace                Index                 HEAD / refs             Remote
```

- **工作区（Working Directory）**：你编辑的目录（不含 `.git`）。
- **暂存区（Index / Stage）**：下一次提交的候选清单。
- **本地仓库（Repository）**：`.git` 里的对象库与引用（分支、标签、HEAD）。
- **远程仓库（Remote）**：托管平台上的另一份仓库，默认名叫 `origin`。

速查原则：**不确定参数时，先 `git <命令> -h`；想看详细文档用 `git help <命令>`**。不同 Git 版本参数有差异，**以具体版本为准**。

---

## 二、创建版本库

```bash
$ git clone <url>          # 克隆远程版本库
$ git init                 # 初始化本地版本库
```

### 2.1 `git clone`

把远端仓库完整（或按需）复制到本地，并自动添加名为 `origin` 的远程、检出默认分支。

```bash
git clone https://host/group/target.git          # 克隆到 ./target
git clone <url> mydir                            # 指定目录名
git clone -b tianjin <url>                       # 克隆后直接检出指定分支
git clone --single-branch -b tianjin <url>       # 只要这一个分支
git clone --depth 1 <url>                        # 浅克隆，只要最近一次提交
git clone --recursive <url>                      # 连同子模块
```

输出示例：

```text
Cloning into 'target'...
remote: Enumerating objects: 1250, done.
remote: Counting objects: 100% (1250/1250), done.
Receiving objects: 100% (1250/1250), 3.21 MiB | 5.12 MiB/s, done.
Resolving deltas: 100% (420/420), done.
```

### 2.2 `git init`

把当前目录变成 Git 仓库（生成 `.git`）。

```bash
$ git init
Initialized empty Git repository in D:/www/testgit/.git/

$ git init myproj          # 在子目录 myproj 中创建
$ git init -b main         # 指定初始分支名（较新版本；旧版用 git symbolic-ref HEAD refs/heads/main）
$ git init --bare repo.git # 裸仓库（无工作区，常用于服务端/镜像）
```

注意：`.git` 目录**不要手动修改**，否则可能破坏仓库。

---

## 三、修改和提交

```bash
$ git status                    # 查看状态
$ git diff                      # 查看变更内容
$ git add .                     # 跟踪所有改动过的文件
$ git add <file>                # 跟踪指定的文件
$ git mv <old> <new>            # 文件改名
$ git rm <file>                 # 删除文件
$ git rm --cached <file>        # 停止跟踪文件但不删除
$ git commit -m "commit messages"  # 提交所有更新过的文件
$ git commit --amend            # 修改最后一次改动
```

### 3.1 `git status`

```bash
$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
        modified:   readme.txt

Untracked files:
        test.txt
```

三段含义：已暂存（to be committed）、未暂存（not staged for commit）、未跟踪（untracked）。加 `-s`/`--short` 得到单行紧凑输出，适合脚本：

```bash
$ git status -s
M  readme.txt      # 第一列=暂存区，M 表示已修改
?? test.txt        # 未跟踪
```

### 3.2 `git diff`

```bash
git diff                # 工作区 vs 暂存区
git diff --cached       # 暂存区 vs HEAD（旧写法 git diff --staged）
git diff HEAD           # 工作区 vs HEAD（已暂存+未暂存一起看）
git diff <branch>       # 当前分支 vs 指定分支
git diff --stat         # 只看统计
git diff <file>         # 只看某文件
```

输出示例：

```diff
diff --git a/readme.txt b/readme.txt
index 1f7391f..a30d1ee 100644
--- a/readme.txt
+++ b/readme.txt
@@ -1 +1,2 @@
 11111111
+2222222222
```

### 3.3 `git add`

```bash
git add .                # 当前目录及子目录下所有改动（新增、修改、删除）
git add <file>           # 指定文件
git add -A               # 整个仓库的所有改动（含已删除文件）
git add -u               # 只暂存“已跟踪文件”的修改与删除，不含新文件
git add -p               # 交互式逐块暂存（推荐：提交粒度更干净）
git add *.log            # 通配符（由 shell 展开）
git add '*.log'          # 引号形式，由 Git 展开（可跨目录）
```

注意：`.gitignore` 忽略的文件不会被 `git add .` 加入；被忽略的文件若已被跟踪，仍需 `git rm --cached` 才停止跟踪。

### 3.4 `git mv` / `git rm`

```bash
git mv old.txt new.txt            # 改名（等价于 mv + git add -A 两步）
git mv -f a b                     # 目标已存在时覆盖
git mv dir/ sub/dir/              # 移动

git rm b.txt                      # 删除文件并登记删除
git rm -r docs/                   # 删除目录（必须 -r）
git rm --cached b.txt             # 停止跟踪但保留磁盘文件（常配合 .gitignore）
git rm -n <path>                  # 演习，只显示将删什么
git rm --ignore-unmatch <path>    # 无匹配也返回 0，适合脚本
git rm -f b.txt                   # 有本地修改仍要删（会丢弃改动）
```

### 3.5 `git commit`

```bash
git commit -m "commit messages"   # 提交暂存区内容
git commit                        # 打开编辑器写多行说明
git commit -a -m "msg"            # 跳过 add，直接提交所有已跟踪文件的改动（不含新文件）
git commit --amend                # 修改最后一次提交（改说明或补文件）
git commit --amend --no-edit      # 只补文件，不改说明
git commit --allow-empty -m "空提交"  # 允许空提交（常用于触发 CI）
```

`--amend` 的本质是**重写最后一次提交**（生成新 commit）。如果该提交已推送到公共分支，`amend` 后必须强推，且会影响他人——**不要在公共分支上随意 amend**。

---

## 四、查看提交历史

```bash
$ git log                          # 查看提交历史
$ git log -p <file>                # 查看指定文件的提交历史（带 diff）
$ git blame <file>                 # 以列表方式查看指定文件的提交历史
```

### 4.1 `git log` 的常用形态

```bash
git log --oneline                      # 一行一条
git log --pretty=oneline               # 原始笔记里的写法（完整哈希 + 说明）
git log --graph --oneline --all        # 图形化看全部分支拓扑
git log -n 5                           # 只看最近 5 条
git log --stat                         # 附变更文件统计
git log --author="name"                # 按作者过滤
git log --since="2 weeks ago"          # 按时间过滤
git log --grep="关键字"                 # 按提交说明过滤
git log -- <file>                      # 只看某文件的历史
git log -p <file>                      # 带 diff 的文件历史
git log --diff-filter=D --summary -- <file>   # 只看“删除了该文件”的提交
git log --before="1 days"              # 只看 1 天前的提交（仅是过滤，不是回退！）
```

> **重要澄清**：原始笔记把 `git log --before="1 days"` 标注为“退回到之前 1 天的版本”，这不准确。它**只是按时间过滤日志的查询条件**，不会移动 HEAD、不会改变任何代码。真正的“回退”见下一节的 `git reset` / `git revert`。

### 4.2 `git blame`

逐行显示每行代码是由哪个提交、哪位作者引入的，用于定位“这一行是谁改的、为什么改”：

```bash
$ git blame readme.txt
6fcfc89a (yourname 2024-05-01 10:12:03 +0800 1) 11111111
a30d1ee9 (yourname 2024-05-02 14:20:11 +0800 2) 2222222222

git blame -L 10,20 <file>      # 只看第 10–20 行
git blame -w <file>            # 忽略空白改动（格式化后定位更准）
git blame -C <file>            # 追踪跨文件移动/拷贝的行
```

---

## 五、撤销

```bash
$ git reset --hard HEAD              # 撤销工作目录中所有未提交文件的修改内容
$ git checkout HEAD <file>           # 撤销指定的未提交文件的修改内容
$ git revert <commit>                # 撤销指定的提交
$ git log --before="1 days"          # 退回到之前 1 天的版本（实为日志过滤，见 4.1）
```

### 5.1 `git reset` 的三种模式

`git reset` 移动当前分支指针（HEAD），区别在于**是否动暂存区与工作区**：

| 模式 | HEAD | 暂存区 | 工作区 | 适用 |
| --- | --- | --- | --- | --- |
| `--soft` | 移动 | 不变 | 不变 | 撤销提交，但保留改动在暂存区，可重新提交 |
| `--mixed`（默认） | 移动 | 重置 | 不变 | 撤销提交并把改动放回工作区 |
| `--hard` | 移动 | 重置 | **重置** | 彻底回到某次提交，**丢弃所有改动** |

```bash
git reset --hard HEAD             # 丢弃全部未提交改动，回到当前提交
git reset --hard HEAD^            # 回退到上一次提交
git reset --hard HEAD~3           # 回退 3 次提交
git reset --hard <commit>         # 回退到指定提交
git reset --soft HEAD~1           # 撤销最近一次提交，改动仍留在暂存区
git reset <file>                  # 把某文件从暂存区撤回工作区（等价 --mixed 局部）
git reset --mixed HEAD~1
```

`--hard` **不可逆**（除非靠 `git reflog` 找回提交，且受 gc 回收期限制）。执行前先 `git status` 确认。

救回误操作：

```bash
git reflog                        # 查看 HEAD 移动历史
git reset --hard <reflog 中的哈希>
```

### 5.2 `git checkout HEAD <file>`（撤销单个文件）

```bash
git checkout HEAD <file>          # 用 HEAD 中的版本覆盖工作区（并同步暂存区）
git checkout -- <file>            # 用暂存区版本覆盖工作区（只丢弃未暂存改动）
```

`--` 不能省，否则会被解析成分支名。

现代写法（Git 2.23+，语义更清晰）：

```bash
git restore <file>                       # 用暂存区版本还原工作区
git restore --staged <file>              # 从暂存区撤回（等同 git reset <file>）
git restore --source=HEAD <file>         # 用 HEAD 版本还原（等同 git checkout HEAD <file>）
git restore --source=HEAD~1 <file>       # 从历史版本还原（误删恢复）
```

### 5.3 `git revert`

```bash
git revert <commit>              # 生成一个“反向”提交来抵消指定提交
git revert <commit> --no-edit    # 不打开编辑器
git revert --no-commit <commit>  # 只改工作区与暂存区，不自动提交
git revert HEAD                  # 撤销最新一次提交
git revert <a>..<b>              # 撤销一段提交
```

`reset` 与 `revert` 的关键区别：

- `reset` **改写历史**（移动指针，历史里看不到被撤销的提交），只适合**未推送**的本地提交。
- `revert` **追加一个新提交**，历史完整保留，适合**已推送到公共分支**的提交。
- 团队协作中，公共分支上要撤销提交，**优先用 revert**。

---

## 六、分支与标签

```bash
$ git branch                        # 显示所有本地分支
$ git checkout <branch/tag>         # 切换到指定分支和标签
$ git branch <new-branch>           # 创建新分支
$ git branch -d <branch>            # 删除本地分支
$ git tag                           # 列出所有本地标签
$ git tag <tagname>                 # 基于最新提交创建标签
$ git tag -d <tagname>              # 删除标签
```

### 6.1 分支

```bash
git branch                    # 本地分支；当前分支前有 *
git branch -a                 # 含远程跟踪分支
git branch -r                 # 只看远程
git branch -vv                # 带最新提交与上游关系（ahead/behind）
git branch <new-branch>       # 创建（不切换）
git checkout -b <new-branch>  # 创建并切换
git switch <branch>           # 切换（Git 2.23+）
git switch -c <new-branch>    # 创建并切换（Git 2.23+）
git branch -d <branch>        # 删除已合并分支（未合并会拒绝）
git branch -D <branch>        # 强制删除
git branch -m <old> <new>     # 重命名
git branch -u origin/<b>      # 设置上游
git checkout -b tianjin origin/tianjin   # 基于远程分支创建并自动跟踪
```

输出示例：

```bash
$ git branch -vv
* master      3a1f9c2 [origin/master] 更新 readme.txt
  dev         7c2b8e1 [origin/dev: ahead 2] 新增接口
```

### 6.2 标签

标签是**不可变指针**，常用于标记发布版本。

```bash
git tag                      # 列出本地标签
git tag -l 'v1.*'            # 按模式过滤
git tag v1.0                 # 轻量标签（指向当前 HEAD）
git tag -a v1.0 -m "发布 1.0"  # 附注标签（含作者、日期、说明，推荐用于发布）
git tag -a v1.0 <commit>     # 给历史提交打标签
git tag -d v1.0              # 删除本地标签
git show v1.0                # 查看标签详情
git checkout v1.0            # 检出版本（进入 detached HEAD，只读，勿直接提交）
git push origin v1.0         # 推送单个标签
git push origin --tags       # 推送所有标签
git push origin --delete v1.0  # 删除远程标签（旧写法：git push origin :refs/tags/v1.0）
```

> 检出标签后处于 **detached HEAD** 状态：在此状态下提交不属于任何分支，切换分支后可能“丢失”。需要基于标签开发时请 `git checkout -b <new-branch> v1.0`。

---

## 七、合并与衍合

```bash
$ git merge <branch>           # 合并指定分支到当前分支
$ git rebase <branch>          # 衍合指定分支到当前分支
```

### 7.1 `git merge`

```bash
git merge dev                       # 把 dev 合并进当前分支
git merge --no-ff -m "说明" dev      # 禁用快进，强制生成合并提交（保留分支痕迹）
git merge --ff-only dev             # 只允许快进，否则失败（CI 里保证线性历史）
git merge --squash dev              # 压成一个提交（不保留 dev 的历史）
git merge --abort                   # 放弃合并，回到合并前状态
```

`Fast-forward`（快进）：当前分支没有新提交，Git 直接把指针前移，不产生合并提交。`--no-ff` 则总会生成一个合并提交，便于在历史中看到“这里曾合并过一个分支”。

### 7.2 `git rebase`（衍合/变基）

```bash
git rebase master                  # 把当前分支的提交“移植”到 master 之上
git rebase -i HEAD~3               # 交互式：合并/改写/删除最近 3 个提交
git rebase --continue              # 解决冲突后继续
git rebase --abort                 # 放弃变基
git rebase --skip                  # 跳过当前补丁
```

原理：把当前分支独有的提交逐个“重放”到目标分支顶端，得到线性历史。

**注意事项（很重要）**：

1. **不要对已推送到公共分支的提交做 rebase**。变基会生成全新提交（哈希改变），他人 pull 后历史会重复/错乱。经验法则：只对自己本地、尚未推送的提交变基。
2. 变基过程中遇到冲突要逐个解决，比 merge 更繁琐，但历史更干净。
3. 误操作后用 `git reflog` + `git reset --hard` 救回。
4. 团队若统一使用 rebase 工作流，应事先约定并统一使用 `--force-with-lease` 而不是 `--force` 推送。

### 7.3 merge vs rebase

| 维度 | merge | rebase |
| --- | --- | --- |
| 历史形态 | 分叉再合并，保留真实顺序 | 线性，看不出分支痕迹 |
| 是否改写提交哈希 | 否 | 是 |
| 冲突处理 | 一次性解决 | 可能逐个解决 |
| 适用 | 公共分支、保留完整历史 | 本地未推送的提交、整理历史 |

---

## 八、远程操作

```bash
$ git remote -v                                  # 查看远程版本库信息
$ git remote show <remote>                       # 查看指定远程版本库信息
$ git remote add <remote> <url>                  # 添加远程版本库
$ git fetch <remote>                             # 从远程库获取代码
$ git pull <remote> <branch>                     # 下载代码及快速合并
$ git push <remote> <branch>                     # 上传代码及快速合并
$ git push <remote> :<branch/tag-name>           # 删除远程分支或标签
$ git push --tags                                # 上传所有标签
```

### 8.1 远程管理

```bash
git remote -v                # 列出远程名 + fetch/push 地址
git remote show origin       # 详细信息：默认分支、跟踪情况、ahead/behind
git remote add upstream https://host/upstream/repo.git    # 添加第二个远程（典型：fork 场景）
git remote rename origin old-origin
git remote set-url origin https://newhost/group/repo.git  # 换地址（HTTPS↔SSH 切换常用）
git remote remove upstream
git remote prune origin      # 清理本地残留的已删除远程分支记录
```

### 8.2 `git fetch`

**只下载、不合并**，是最安全的同步方式：

```bash
git fetch origin                 # 抓取所有分支与标签
git fetch origin tianjin         # 只抓指定分支
git fetch --all                  # 抓取所有远程
git fetch --prune                # 同时清理已删除的远程分支引用
git fetch --tags                 # 抓取标签
```

典型两步走流程（推荐）：

```bash
git fetch origin
git log --oneline origin/master      # 先看远程带来了什么
git merge origin/master              # 确认后再合并
```

### 8.3 `git pull`

`git pull` = `git fetch` + `git merge`（默认）。

```bash
git pull                          # 用上游分支（upstream）
git pull origin master            # 显式指定
git pull --rebase                 # 用变基代替合并（保持线性历史）
git pull --ff-only                # 只允许快进，避免意外合并提交
git pull --autostash              # 自动 stash 再恢复（有未提交改动时）
```

**坑**：本地没有与远程对应的跟踪分支时，`git pull origin <branch>` 会把远程分支合并进**当前分支**，容易误合到错误的分支上。务必先 `git status` / `git branch -vv` 确认当前分支。

### 8.4 `git push`

```bash
git push                              # 用上游（需已设置 -u）
git push origin master                # 推送到 origin 的 master
git push origin master:master         # 本地:远程 显式映射
git push -u origin feature-x          # 首次推送并建立上游关系
git push origin :<branch/tag-name>    # 删除远程分支或标签（空的前半段 = 删除）
git push origin --delete <branch>     # 等价的新写法
git push --tags                       # 上传所有标签
git push --force-with-lease           # 更安全的强推（远端有他人新提交时会拒绝）
git push --force                      # 强推（会覆盖他人提交，谨慎）
git push origin --all                 # 推送所有分支
```

被拒绝时的典型输出与处理：

```text
! [rejected]        master -> master (fetch first)
error: failed to push some refs to '...'
hint: Updates were rejected because the remote contains work that you do not have locally.
```

处理：`git pull`（或 `git fetch` + `git merge`）→ 解决冲突 → 再 `git push`。**不要习惯性用 `--force` 绕过**。

---

## 九、典型示例：一次完整的日常提交与协作

```bash
# 1) 拿最新代码
git checkout master
git pull --ff-only

# 2) 开特性分支
git checkout -b feature-login

# 3) 开发 → 查看 → 暂存 → 提交
git status
git diff
git add -p
git commit -m "新增登录接口"

# 4) 推送并建立上游
git push -u origin feature-login

# 5) 期间远程有更新，同步一下
git fetch origin
git merge origin/master        # 或 git rebase origin/master（本地未推送的提交才安全）

# 6) 解决冲突（若发生）后
git add <冲突文件>
git commit -m "解决冲突"
git push

# 7) 合并回主干（示意，实际常用 PR/MR）
git checkout master
git merge --no-ff -m "合并 feature-login" feature-login
git push

# 8) 打标签发布
git tag -a v1.1.0 -m "发布 1.1.0"
git push origin v1.1.0

# 9) 清理分支
git branch -d feature-login
git push origin --delete feature-login
```

---

## 十、常见问题与注意事项

1. **`git add .` 不等于 `git add -A`**：前者在旧版本里不含仓库根目录的改动；`-A` 覆盖全仓库。用 `-A` 更稳妥（**以具体版本为准**）。
2. **`git commit -a` 不会提交新文件**：它只处理已跟踪文件。
3. **`--hard` / `-D` / `--force` 是三大“丢数据”开关**，执行前先 `git status`、`git branch -vv` 确认。
4. **不要对公共分支 `reset` / `rebase` / `amend`**：改写已推送的历史会给他人造成麻烦，撤销公共提交用 `git revert`。
5. **detached HEAD**：检出标签或远程跟踪分支后处于该状态，不要在此提交；要开发请 `git checkout -b <branch>`。
6. **删除远程分支/标签**：现代写法 `git push origin --delete <name>`；旧写法 `git push origin :<name>`（前半段为空表示删除）。
7. **删除本地已合并分支**用 `-d`，`-D` 仅在确认要丢弃时使用。
8. **大文件与二进制文件**：Git 无法 diff 二进制内容；超大文件应使用 Git LFS。
9. **敏感信息**：密码、令牌、私钥不要提交。误提交后仅 `git rm` 不够，**历史里仍在**，需重写历史并轮换凭据。
10. **换行符**：跨平台协作建议配置 `core.autocrlf` 或 `.gitattributes`，避免整文件 diff。
11. **凭据**：HTTPS 推送需要令牌；`credential.helper` 可缓存，但 `store` 是明文存储，注意安全。
12. **`git log --before="1 days"` 不是回退**，只是日志过滤；回退用 `reset` / `revert`。
13. **版本差异**：`git switch` / `git restore`（2.23+）、`--force-with-lease`、`init -b`、`--sparse` 等是较新特性，**以具体版本为准**。

---

## 十一、小结

| 场景 | 关键命令 |
| --- | --- |
| 建库 | `git init` / `git clone <url>` |
| 查状态与差异 | `git status` / `git diff`（`--cached`、`HEAD`） |
| 暂存 | `git add .` / `git add <file>` / `git add -p` |
| 改名、删除 | `git mv` / `git rm` / `git rm --cached` |
| 提交 | `git commit -m "..."` / `git commit --amend` |
| 查历史 | `git log`（`--oneline`、`--graph`、`-p <file>`）/ `git blame <file>` |
| 撤销 | `git reset --hard HEAD` / `git checkout HEAD <file>` / `git restore` / `git revert <commit>` |
| 分支 | `git branch` / `git checkout <b>` / `git branch <new>` / `git branch -d <b>` |
| 标签 | `git tag` / `git tag <name>` / `git tag -d <name>` |
| 合并与衍合 | `git merge <branch>` / `git rebase <branch>` |
| 远程 | `git remote -v` / `git remote add` / `git fetch` / `git pull` / `git push` |

一句话：**先用 `status` / `diff` / `log` 看清楚，再用 `add` / `commit` 落库；撤销分清“改写历史（reset/rebase）”与“追加反向提交（revert）”；远程操作先 `fetch` 看再 `merge`，公共分支绝不强推**。所有参数随版本演进，**以具体版本为准**，随时用 `git <命令> -h` 核对。

## 相关笔记

- [git clone 失败](git%20clone%20%E5%A4%B1%E8%B4%A5.md)
- [git 删除文件](git%20%E5%88%A0%E9%99%A4%E6%96%87%E4%BB%B6.md)
- [git 环境安装(linux)](git%20%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85%28linux%29.md)
- [git使用教程](git%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B.md)
- [git工作常用命令](git%E5%B7%A5%E4%BD%9C%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4.md)
