---
title: 首次提交
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# 首次提交

> **一句话**：六条命令走完「建库 → 暂存 → 提交 → 关联远端 → 推送」，这条链路就是 Git 日常工作的全部骨架。

首次提交

## 一、背景与前置准备

「首次提交」指的是：一个本地项目目录第一次被纳入 Git 版本控制，并第一次推送到远端托管平台（这里以 GitHub 为例）。这是每个 Git 新手都要跨过的第一道门槛——命令只有六七条，但每一条背后都对应 Git 的一个核心概念：工作区（Working Directory）、暂存区（Stage / Index）、本地仓库（Local Repository）、远端仓库（Remote Repository）。把这条链路理清，后面所有日常操作都是它的变体。

### 1. 注册 GitHub 账号

首先你得注册一个自己的 GitHub 账号，注册网址：https://github.com/join

注册完成后建议顺手做两件事：

- 在账号设置里填好头像、公开邮箱（Public email），否则提交记录里的作者信息会是空的。
- 开启两步验证（2FA）。GitHub 已经强制要求部分操作前完成 2FA，提前配置可以避免后面推送时被拦。

### 2. 创建远端仓库

创建一个新的项目，填写项目名称，描述。

几个字段的含义值得说清楚：

- **Repository name**：仓库名。GitHub 约定用连字符分隔单词，例如 `fabric-defect-classification-based-on-wld`。这个名字会成为仓库 URL 的一部分，也会在 clone 时成为默认目录名。
- **Description**：仓库简介，显示在仓库首页标题下方。
- **Public / Private**：公开或私有。公开仓库任何人可见，私有仓库只有被授权的成员可见。
- **Initialize this repository with a README**：是否让 GitHub 自动生成 README。注意：**如果打算从本地已有目录推送，就不要勾选它**。因为远端一旦有了提交，本地首次推送就会因为历史不相关而被拒绝，需要额外做 `git pull --allow-unrelated-histories` 或 `--force` 处理。空仓库推送是最干净的路径。

创建完成之后，跳转到下面的页面，下面红框中的网址要记住，在后面上传代码的时候需要使用。这个网址通常形如：

```text
https://github.com/<用户名>/<仓库名>.git
```

同时页面上还会给出 `git remote add origin ...` 的示例命令，可以直接对照抄。

### 3. 安装 Git

接下来，我们需要先下载 Git，这里最好下载最新版本的 Git，这里附上我下载的 Git 2.6.2 的网址：https://git-scm.com/downloads ，安装时如果没有特殊需求，一直下一步就可以了，安装完成之后，双击打开 Git Bash。

关于版本：原笔记当时用的是 2.6.2，这是一个相当老的版本（发布于 2015 年）。**实际使用请装当前稳定版**，新版在性能（稀疏检出、partial clone）、安全性（`safe.directory` 防护）和默认分支名（`init.defaultBranch`）上都有变化。部分行为（如默认分支叫 `main` 还是 `master`）与版本和配置有关，以具体版本为准。

Windows 上装好 Git 后会得到几个入口：

- **Git Bash**：一个带类 Unix 环境的 shell，本笔记的所有命令都在这里执行。
- **Git GUI**：图形界面，新手可以用它看提交历史。
- **Git CMD**：在 cmd 里直接用 git 命令。

## 二、核心概念与原理

理解下面的操作步骤前，先记住 Git 的四个区域和它们的流向：

```text
工作区  --git add-->  暂存区  --git commit-->  本地仓库  --git push-->  远端仓库
   ^                                                              |
   |----------------------- git pull / git fetch -----------------|
```

- **工作区**：磁盘上你能直接看到、能编辑的文件。
- **暂存区**：位于 `.git/index`，是「下一次提交要包含哪些改动」的清单。`git add` 就是把工作区改动登记到这张清单里。
- **本地仓库**：位于 `.git/objects` 等目录，保存所有提交历史。`git commit` 把暂存区内容固化成一个不可变快照。
- **远端仓库**：托管在 GitHub 的那份副本。`git push` 把本地分支的提交同步过去。

另外两个贯穿全程的概念：

- **commit（提交）**：一次快照。每个提交有唯一 SHA-1 哈希、父提交指针、作者、时间戳和提交信息。它是只读的，改历史只能通过新增提交（或 rebase / reset 重写）实现。
- **remote（远端别名）**：`origin` 只是远端地址的别名。可以用 `git remote add <别名> <URL>` 任意起名，`origin` 是约定俗成的默认值。

```text
   首次提交的六步，落在四个区域上：

   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
   │  工作区  │   │  暂存区  │   │ 本地仓库 │   │ 远端仓库 │
   │  磁盘文件│   │  index   │   │  HEAD    │   │  origin  │
   └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘
        │              │              │              │
  ①git init ───────────┴──────────────▶│  生成 .git   │
        │              │              │              │
  ②git add . ─────────▶│              │              │
        │              │              │              │
  ③git commit ───────────────────────▶│  root-commit │
        │              │              │              │
  ④git remote add origin ────────────────────────────▶│  只记地址，不传数据
        │              │              │              │
  ⑤git push -u origin master ────────────────────────▶│  上传对象 + 建立跟踪
```

图解说明：

- `git init` 不搬数据，它只是**造出本地仓库这个容器**；`git remote add` 同样只记地址，不产生任何网络传输。
- 真正搬运数据的是 `add`（工作区→暂存区）、`commit`（暂存区→本地仓库）、`push`（本地→远端）这三条。
- 首次提交之所以只有六步，是因为还没有分支、没有冲突、没有历史；后面所有日常操作都是这张图的变体。

## 三、详细步骤

```mermaid
flowchart TD
    A[cd 进入项目目录] --> B[git init<br/>生成 .git]
    B --> C[先写好 .gitignore<br/>再 add，否则会提交产物]
    C --> D[git add .]
    D --> E[git commit -m first commit]
    E --> F{提示 Author identity unknown?}
    F -->|是| G[git config --global user.name / user.email<br/>再重新 commit]
    F -->|否| H[git remote add origin URL]
    G --> H
    H --> I{提示 remote origin already exists?}
    I -->|是| J[git remote set-url origin URL]
    I -->|否| K[git push -u origin master]
    J --> K
    K --> L{提示 src refspec master does not match any?}
    L -->|是| M[检查是否忘了 commit<br/>或分支其实叫 main]
    L -->|否| N{提示 rejected fetch first?}
    N -->|是| O[远端建仓时勾了 README<br/>pull --allow-unrelated-histories]
    N -->|否| P{要求输入密码?}
    P -->|是| Q[填 Personal Access Token<br/>不是账号密码]
    P -->|否| R[推送成功 ✅]
    Q --> R
    M --> K
    O --> K
```

图解说明：

- 这张图是六步命令加上**每个岔路口的典型报错**，照着走可以一次跑通而不必来回搜索。
- 最关键的两条「先做」是：**先写 `.gitignore` 再 add**、**先确认远端是空仓库再 push**。
- 报错不是失败而是提示：Git 把下一步该做什么都写在 `hint:` 里，读提示比背命令更省事。

### 第一步：进入项目目录

```bash
cd /d/MYFILE/graduation/study/项目程序
```

第一步：cd 进入你放项目文件的地址，我的地址在 `D:\MYFILE\graduation\study\项目程序`。

注意 Git Bash 里的路径写法：Windows 的盘符要写成 `/d/` 而不是 `D:`，反斜杠要改成正斜杠。中英文混排的路径建议用 Tab 补全或用引号包起来，避免空格和中文被 shell 拆开：

```bash
cd "/d/MYFILE/graduation/study/项目程序"
```

一个更省事的办法是在资源管理器里右键项目文件夹，选择「Git Bash Here」。

### 第二步：初始化仓库

```bash
git init
```

第二步：输入 `git init`。

如下图所示，这个意思是在当前项目的目录中生成本地的 git 管理（会发现在当前目录下多了一个 `.git` 文件夹）。

`git init` 是幂等且无害的：它不会改动你已有的任何项目文件，只是新建一个 `.git` 目录。输出大致是：

```text
Initialized empty Git repository in D:/MYFILE/graduation/study/项目程序/.git/
```

`.git` 目录里就是 Git 的全部「大脑」：`config`（本仓库配置）、`HEAD`（当前分支指针）、`objects/`（对象库）、`refs/`（分支与标签指针）、`index`（暂存区）。**整个目录删掉就等于放弃版本控制**，但文件本身不受影响；备份仓库时要连同它一起备份。

```text
   项目目录/
   ├── .git/                     ← 删掉它 = 放弃版本控制，文件本身不受影响
   │   ├── config                ← 本仓库配置（user、remote origin 等）
   │   ├── HEAD                  ← 当前分支指针，内容如 ref: refs/heads/master
   │   ├── index                 ← 暂存区：下一次提交要包含哪些文件与版本
   │   ├── objects/              ← 对象库：blob / tree / commit / tag
   │   │   ├── 3f/2a9d1...       （按哈希前两位分目录）
   │   │   └── pack/             （压缩后的 pack 文件）
   │   ├── refs/
   │   │   ├── heads/master      ← 本地分支
   │   │   ├── remotes/origin/…  ← 远程跟踪分支
   │   │   └── tags/             ← 标签
   │   ├── logs/                 ← reflog 的文本日志
   │   └── hooks/                ← 钩子脚本（pre-commit 等）
   ├── .gitignore                ← 必须在 add 之前写好
   ├── README.md
   └── src/…

   提交一次之后：objects/ 里多了 1 个 commit + 1 个 tree + N 个 blob
```

图解说明：

- `.git` 是**仓库本体**，工作区只是它的「检出视图」；所以备份要连 `.git` 一起备份。
- 五个关键文件各司其职：`HEAD` 指分支、`refs/` 指提交、`index` 是暂存区、`objects/` 是内容、`config` 是设置。
- 手动改 `.git` 内部文件几乎必出问题（尤其是 `objects/` 与 `index`），要改配置请用 `git config` 而不是直接编辑。

如果希望指定默认分支名，可以这样写：

```bash
git init -b main
```

或者用配置项全局设定：

```bash
git config --global init.defaultBranch main
```

### 第三步：把文件加入暂存区

```bash
git add .
```

第三步：输入 `git add .`

这个是将项目上所有的文件添加到仓库中的意思，如果想添加某个特定的文件，只需把 `.` 换成这个特定的文件名即可。

例如：

```bash
git add README.md                 # 单个文件
git add src/                      # 整个目录
git add "*.py"                    # 通配（由 Git 展开，不是 shell）
git add -A                        # 包含删除、改名在内的全部变更
git add -p                        # 交互式逐块挑选，拆分成多次小提交时非常好用
```

`git add .` 与 `git add -A` 的区别值得留意：在 Git 2.0 之前的版本里，`git add .` 不会记录「当前目录外」的删除操作；Git 2.x 起二者在大多数场景行为一致（都会处理删除），但**都不会添加被 `.gitignore` 忽略的文件**。要强行添加被忽略的文件用 `git add -f <文件>`。

关于 `.gitignore`：**强烈建议在第一次提交前就写好它**，否则会把编译产物、依赖目录、本地配置一起提交上去。典型条目：

```gitignore
# 依赖与构建产物
node_modules/
target/
build/
dist/
*.class
*.o

# IDE 与编辑器
.idea/
.vscode/
*.iml

# 本地环境与密钥
.env
*.local
```

可以用 `git status` 随时确认哪些文件进了暂存区、哪些还留在工作区。

### 第四步：提交

```bash
git commit -m "first commit"
```

第四步输入 `git commit -m "first commit"`，表示你对这次提交的注释，双引号里面的内容可以根据个人的需要改。

`-m` 是 message 的缩写。提交信息写得好不好直接影响半年后的你自己。常见约定是首行不超过 50 字符、祈使句、说明「做了什么」，例如：

```bash
git commit -m "feat: 首次提交 Fabric 缺陷分类训练脚本"
```

如果想写多行说明，直接 `git commit`（不带 `-m`）会打开编辑器（Windows 上默认是 vim 或 VS Code，取决于安装时的选择），首行为标题，空一行后写正文。

这里如果出现以下内容，则需要你输入自己的账号或名字：

```text
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
```

用上面提示的代码输入自己的邮箱或名字：

```bash
git config --global user.name "Vivian Yuwei"
git config --global user.email "you@example.com"
```

注意 Git 只是把这两个字符串写进提交对象，**它并不验证邮箱是否真实存在**，但请填成与 GitHub 账号关联的邮箱，这样提交才能在 GitHub 上关联到你的头像和主页。如果不想污染全局配置，可以去掉 `--global`，只对当前仓库生效（等价于写入 `.git/config`）。

再输入 `git commit -m "first commit"` 时就会成功，输出形如：

```text
[master (root-commit) 1a2b3c4] first commit
 128 files changed, 15320 insertions(+)
 create mode 100644 README.md
```

括号里的 `root-commit` 表示这是没有父提交的第一个提交。

```text
   首次提交产生了什么（对象模型）

   refs/heads/master
          │
          ▼
   ┌──────────────────────────────┐
   │ commit 1a2b3c4  (root-commit)│
   │  tree    : 8f3c2d1           │──┐
   │  parent  : （无，这是首个）   │  │
   │  author  : Vivian …          │  │
   │  date    : …                 │  │
   │  message : "first commit"    │  │
   └──────────────────────────────┘  │
                                     ▼
                        ┌────────────────────────┐
                        │ tree 根目录            │
                        │  100644 README.md  → a1│──┐
                        │  040000 src       → b2│──┼─┐
                        └────────────────────────┘  │ │
                                     │              │ │
                        ┌────────────┘              │ │
                        ▼                           ▼ ▼
                  ┌──────────────┐          ┌──────────────┐
                  │ blob a1      │          │ tree b2 src/ │
                  │ "…README…"   │          │  main.py → c3│
                  └──────────────┘          └──────┬───────┘
                                                   ▼
                                            ┌──────────────┐
                                            │ blob c3      │
                                            └──────────────┘
```

图解说明：

- `commit` 只记录「元信息 + 指向哪个 tree」，真正的文件内容存在 `blob` 里；`tree` 负责把文件名映射到 blob。
- **首次提交没有 parent**，所以输出里带 `root-commit`；之后每次提交都会指向前一个 commit，形成链条。
- 提交一旦生成就是不可变的；要「改」只能新增提交，或者用 reset / rebase 造出新的提交替换它。

### 第五步：关联远端

```bash
git remote add origin https://github.com/Vivianyuwei/Fabric-defect-classification-based-on-WLD.git
```

第五步输入 `git remote add origin https://自己的仓库url地址`（上面有说到）将本地的仓库关联到 github 上，这里宝宝输入的是：

```bash
git remote add origin https://github.com/Vivianyuwei/Fabric-defect-classification-based-on-WLD.git
```

`origin` 是远端别名，可以任意起名，但约定俗成叫 origin。可以添加多个远端，例如同时推送到 GitHub 和内部 GitLab：

```bash
git remote add gitlab https://gitlab.example.com/team/project.git
git remote -v            # 查看已配置的远端（fetch / push 两个方向）
```

URL 有两种形态：

| 形态 | 示例 | 特点 |
| --- | --- | --- |
| HTTPS | `https://github.com/user/repo.git` | 免额外配置，认证靠令牌 |
| SSH | `git@github.com:user/repo.git` | 需上传公钥，之后免密 |

想改已有远端地址用 `git remote set-url origin <新URL>`，删掉用 `git remote remove origin`。如果第五步输错了直接再 add，会报 `fatal: remote origin already exists`，此时应该用 `set-url`。

### 第六步：推送

```bash
git push -u origin master
```

最后一步，输入 `git push -u origin master`，这是把代码上传到 github 仓库的意思。

拆解参数：

- `origin`：目标远端。
- `master`：要推送的本地分支名。如果你的默认分支叫 `main`，就写 `main`。
- `-u`（即 `--set-upstream`）：把本地分支与远端分支绑定，之后只需 `git push` / `git pull`，不用再写远端和分支名。

执行完后，如果没有异常，会等待几秒，然后跳出一个让你输入 Username 和 Password 的窗口，你只要输入 github 的登录账号和密码就行了。

## 四、认证方式的变化（重要）

上面的描述是 2021 年 8 月 13 日之前的行为。**从那天起 GitHub 已经不再接受账号密码用于 HTTPS 推送**，密码框里必须填 Personal Access Token（PAT）。

现象：输入账号和密码后被拒绝，提示：

```text
remote: Support for password authentication was removed on August 13, 2021.
fatal: Authentication failed for 'https://github.com/...'
```

解决方案，按推荐程度排序：

1. **使用 Git Credential Manager（凭据管理器）**。新版 Git for Windows 自带，第一次推送弹出浏览器窗口完成设备授权（OAuth），之后由系统凭据库保管，最省心。
2. **生成 PAT**。在 GitHub → Settings → Developer settings → Personal access tokens 创建，勾选 `repo` 权限；密码框粘贴该令牌。建议选 fine-grained token 并限制到单个仓库与最短有效期。
3. **改用 SSH**。生成密钥并把公钥加到 GitHub：

```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub     # 复制到 GitHub → Settings → SSH and GPG keys
ssh -T git@github.com          # 验证连通
```

之后远端地址改为 SSH 形态即可。

也可以把令牌直接存进凭据助手：

```bash
git config --global credential.helper manager   # Windows
git config --global credential.helper store     # 明文存 ~/.git-credentials，不推荐
```

```mermaid
sequenceDiagram
    participant G as git push（HTTPS）
    participant C as 凭据助手
    participant S as GitHub
    Note over G,S: 方案 1：Credential Manager（推荐）
    G->>C: 需要凭据
    C->>S: 弹出浏览器做设备授权（OAuth）
    S-->>C: 令牌存入系统凭据库
    C-->>G: 提供令牌
    G->>S: 携带令牌推送 ✅
    Note over G,S: 方案 2：Personal Access Token
    G->>S: 首次推送，要求用户名/密码
    S-->>G: 401（账号密码已不被接受）
    Note over G: 密码框里粘贴 PAT（建议 fine-grained + 最短有效期）
    G->>S: 携带 PAT 推送 ✅
    Note over G,S: 方案 3：SSH
    Note over G: 先 ssh-keygen 生成密钥对<br/>公钥贴到 Settings → SSH and GPG keys
    G->>S: SSH 握手 + 私钥签名
    S-->>G: 认证通过，长期免密 ✅
```

图解说明：

- 三种方案的差别在于**凭据存在哪、怎么续期**：Credential Manager 交给系统凭据库最省心，PAT 需要自己管有效期，SSH 配一次长期有效。
- 无论哪种，**都不要把令牌/私钥提交进仓库**；一旦误提交，先撤销凭据本身，再谈清理历史。
- `credential.helper = store` 是明文落盘（`~/.git-credentials`），只适合个人机器；公共构建机上应使用内存缓存或系统凭据库。

## 五、完整流程示例（带输出）

把上面六步串起来，一次完整的首次提交：

```bash
# 1) 进入目录
$ cd "/d/MYFILE/graduation/study/项目程序"

# 2) 初始化
$ git init
Initialized empty Git repository in D:/MYFILE/graduation/study/项目程序/.git/

# 3) 暂存
$ git add .

# 4) 提交
$ git commit -m "first commit"
[master (root-commit) 3f2a9d1] first commit
 128 files changed, 15320 insertions(+)

# 5) 关联远端
$ git remote add origin https://github.com/Vivianyuwei/Fabric-defect-classification-based-on-WLD.git

# 6) 推送
$ git push -u origin master
Enumerating objects: 141, done.
Counting objects: 100% (141/141), done.
Delta compression using up to 8 threads
Compressing objects: 100% (135/135), done.
Writing objects: 100% (141/141), 2.31 MiB | 1.20 MiB/s, done.
Total 141 (delta 12), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (12/12), done.
To https://github.com/Vivianyuwei/Fabric-defect-classification-based-on-WLD.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
```

逐段解读：

- `Enumerating/Counting/Compressing/Writing objects`：Git 在打包对象并做增量压缩，文件多或体积大时这几步会明显耗时。
- `* [new branch] master -> master`：远端新建了同名分支。
- `branch 'master' set up to track 'origin/master'`：`-u` 生效，以后可以裸写 `git push`。

推送成功后刷新 GitHub 页面，就能看到文件列表和提交记录。`git log --oneline` 可以在本地核对历史。

## 六、常见问题与注意事项

**1. `error: src refspec master does not match any`**

说明本地没有 `master` 分支，或者该分支上没有任何提交。常见原因有两个：

- 忘了 `git commit`，此时暂存区内容还没进仓库。
- 本地默认分支叫 `main`，而你推的是 `master`。

排查：

```bash
git branch        # 看本地有哪些分支、当前在哪个
git status        # 看是否还有未提交的暂存内容
```

修法：先提交，或把分支名改成实际存在的那个（`git push -u origin main`），也可以用 `git branch -M main` 重命名当前分支。

**2. `fatal: remote origin already exists`**

`origin` 已经配置过。用 `git remote set-url origin <URL>` 修改，或 `git remote remove origin` 后重新 add。

**3. `! [rejected] master -> master (fetch first)` / `non-fast-forward`**

远端有你本地没有的提交，通常是创建仓库时勾选了 README。安全做法是先拉取再推：

```bash
git pull origin master --allow-unrelated-histories
# 如有冲突，编辑冲突文件后 git add + git commit
git push -u origin master
```

也可以选择强推覆盖远端（`git push -f`），但这会丢掉远端那部分历史，**只在确认远端内容可丢弃时使用**。

**4. 推送大文件失败（HTTP 413 或 `this exceeds GitHub's file size limit of 100.00 MB`）**

GitHub 对单文件有 100 MB 限制（以平台当前策略为准）。大文件应该走 Git LFS：

```bash
git lfs install
git lfs track "*.pth"
git add .gitattributes
git commit -m "chore: 使用 LFS 管理模型权重"
```

**5. 提交了不该提交的文件（密钥、`node_modules`）**

先从版本控制移除但保留磁盘文件，再补进 `.gitignore`：

```bash
git rm --cached -r node_modules
echo "node_modules/" >> .gitignore
git commit -m "fix: 忽略依赖目录"
```

如果密钥已经推送到了公开仓库，**必须立即吊销并重新生成**，删掉提交并不能保证没人看到过。清理历史要用 `git filter-repo` 之类的工具，且仍需联系平台处理缓存。

**6. 中文文件名显示为八进制转义**

Git 默认把非 ASCII 文件名转义输出，看起来像 `"\346\250\241.md"`。让 Git 原样输出即可：

```bash
git config --global core.quotepath false
```

**7. 换行符问题（Windows ↔ Linux）**

Windows 上常见 `LF will be replaced by CRLF` 提示。建议在 Windows 上设置：

```bash
git config --global core.autocrlf true
```

这样检出时转 CRLF、提交时转 LF，仓库里只存 LF，跨平台协作不会出现整文件 diff。

**8. 只想提交部分改动**

不要图省事用 `git add .`。用 `git add -p` 逐块挑选，能把一次杂乱的修改拆成几个语义清晰的提交。

## 七、小结

首次提交的六步就是 Git 工作流的全部骨架：

```text
git init                      # 建本地仓库（.git 目录）
git add .                     # 工作区 → 暂存区
git commit -m "first commit"  # 暂存区 → 本地仓库
git remote add origin <URL>   # 绑定远端别名
git push -u origin master     # 本地仓库 → 远端仓库，并建立跟踪关系
```

其中「分区」的思想（工作区 / 暂存区 / 本地 / 远端）比命令本身更重要：理解了数据在这四个位置之间怎么流动，后面的撤销（`restore` / `reset` / `revert`）、分支、合并、变基都只是在同一张图上移动指针而已。

实践上还要额外记住三件事：提交前先写好 `.gitignore`；HTTPS 推送要用令牌而不是账号密码；远端仓库不要预先勾选 README，以免首次推送多出合并历史这一步。

```mermaid
mindmap
  root((首次提交))
    前置
      注册 GitHub 账号
      开启 2FA
      装当前稳定版 Git
      创建空仓库不要勾 README
    六步
      cd 进入目录
      git init
      git add .
      git commit -m
      git remote add origin URL
      git push -u origin master
    核心概念
      四个区域
      commit 是不可变快照
      origin 只是别名
      -u 建立跟踪关系
    必做配置
      user.name / user.email
      提交前写好 gitignore
      core.autocrlf
      core.quotepath false
    认证
      密码已被废弃
      Credential Manager
      Personal Access Token
      SSH 密钥对
    常见报错
      src refspec 不匹配
      remote origin already exists
      rejected fetch first
      大文件超限用 LFS
      中文文件名八进制转义
```

图解说明：

- 六步是骨架，其余五支都是围绕它「少走弯路」的注意事项。
- 「前置」里最容易被忽略的是**创建空仓库不勾 README**——勾了就会在首次推送时多出一次无关历史合并。
- 「认证」分支说明今天的首次提交与旧教程的最大差异：密码推送已经不存在了，必须准备令牌或 SSH。

## 相关笔记

- [git clone 失败](git-clone-failure.md)
- [git 删除文件](git-delete-file.md)
- [git 环境安装(linux)](git-install-linux.md)
- [git使用教程](git-tutorial.md)
- [git工作常用命令](git-work-commands.md)
