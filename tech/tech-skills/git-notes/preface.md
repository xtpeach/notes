---
title: 前言
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# 前言

> **一句话**：先靠 TortoiseGit 的右键菜单把 Git 流程跑通，再回头补命令行原理——图形界面上的每个按钮，背后都对应一条 git 命令。

## 一、背景：为什么先讲 GUI 再讲命令行

作为一个软件开发人员，不可能不知道 Git。Git 作为一个复杂的版本控制系统，命令之多，即使经常使用，一些命令也记不住，一般只记住几个常用的命令，不是所有使用 Git 命令行都是高效的。本教程不讲 Git 命令，而是先让你用上 git，再去学习 git。本教程应该称作 **TortoiseGit 入门指南**。因为下面要借助一个图形化的软件，TortoiseGit 来操作 git。用 GUI（图形界面，Graphical User Interface）再谈 CLI（命令行，Command Line Interface），我相信这会更容易让人接受。

这一点在团队里尤其明显：新人入项的第一周，让他在命令行里理解 `HEAD`、`index`、`worktree`、`remote-tracking branch` 这些抽象概念，往往不如先让他「右键 → 提交 → 推送」把流程跑通，等遇到冲突、遇到需要精确控制的场景时，再回头补命令行的原理。**GUI 降低了入门门槛，但不意味着可以不学原理**——图形界面上的每个按钮背后都是一个 Git 命令，理解了这层映射，遇到问题才不会被界面上的「高级选项」绕晕。

```text
        TortoiseGit 右键菜单                   实际执行的 git 命令
 ┌────────────────────────────┐        ┌──────────────────────────────────┐
 │ Git 克隆…                   │ ─────▶ │ git clone <url> <dir>            │
 │ Git 在这里创建版本库         │ ─────▶ │ git init                         │
 │ Git 提交(C) -> master       │ ─────▶ │ git add … && git commit -m "…"   │
 │ Git 同步 → 拉取(P)           │ ─────▶ │ git pull（或 fetch + merge）      │
 │ Git 同步 → 推送(H)           │ ─────▶ │ git push                         │
 │ 显示日志(Show Log)           │ ─────▶ │ git log --graph --decorate       │
 │ 比较(Diff)                   │ ─────▶ │ git diff / git diff --cached     │
 │ 追溯(Blame)                  │ ─────▶ │ git blame <file>                 │
 │ 合并 / 变基                   │ ─────▶ │ git merge / git rebase           │
 │ 还原(Revert)                 │ ─────▶ │ git restore / git revert <sha>   │
 │ 清理(Clean up)               │ ─────▶ │ git clean -fd                    │
 └────────────────────────────┘        └──────────────────────────────────┘
                  ▲                                      │
                  └────────── 底层是同一个 git.exe ────────┘
```

图解说明：

- TortoiseGit 是个 **Shell 扩展**，它不实现 Git，只是把菜单项翻译成 `git.exe` 命令并把输出画成界面。
- 这层映射是排错的关键：界面行为奇怪时，打开 Show Log 底部的命令行输出，就能看到它真实执行了什么。
- 反过来说，GUI 里「高级选项」里的每个勾选（Amend、Force、no-ff）都对应一个危险的命令行参数，**不懂就默认**。

### 1.1 Git 相比 SVN / TFS 的思维差异

- **分布式**：每个克隆都是完整仓库（含全部历史），不依赖中央服务器就能提交、看历史、创建分支。
- **本地提交**：提交（commit）是先落在本地仓库的，推送（push）才是把本地提交同步到远端。这一步是 SVN/TFS 用户最常踩的坑。
- **暂存区（index / staging area）**：工作区与提交之间多了一层，可以挑选一部分改动提交。
- **分支极轻量**：分支只是一个指向提交的指针，创建/切换几乎零成本，所以 Git 的工作流大量依赖分支。

```mermaid
mindmap
  root((从 SVN/TFS<br/>迁到 Git))
    分布式
      每个克隆都是完整仓库
      断网也能提交看历史
      任意克隆都是备份
    本地提交
      commit 先落本地
      push 才同步远端
      "点了提交别人看不到"是常态
    暂存区
      工作区与提交之间多一层
      可以只挑一部分改动提交
      add -p 拆小提交
    轻量分支
      分支只是一个指针
      创建切换几乎零成本
      工作流大量依赖分支
```

图解说明：

- 这四条思维差异里，**「本地提交」最容易踩坑**：SVN 用户的直觉是「提交即同步」，Git 里提交只到自己机器。
- 「暂存区」是 Git 独有的第三层，它让「一个文件里的改动拆成两次提交」成为可能。
- 「轻量分支」是 Git 工作流的根基——因为开分支不要钱，才会有 feature / release / hotfix 那套分支模型。

## 二、TortoiseGit 简介

TortoiseGit 简称 tgit，中文名**海龟 Git**。TortoiseGit 是一个开放的 GIT 版本控制系统的源客户端（Windows Shell 扩展）。

TortoiseGit 支持 Winxp/vista/win7/Win10，提供有中文版支持。

TortoiseGit 可以恢复您的文件的旧版本，并研究如何以及何时改变了历史数据，谁改变了它。下面教程针对使用 TortoiseGit 的用户。

它的设计沿袭了 TortoiseSVN 的习惯：**把版本控制操作挂到资源管理器的右键菜单和文件图标上**，不占用额外窗口，天然贴合「我就是在文件夹里工作」的心智模型。常用的功能包括：提交、拉取、推送、合并、变基、切换分支、解决冲突、查看日志（Show Log）、追溯（Blame）、比较（Diff）、还原、清理（Clean up）、导出（Export）等。

其他常见的 Git GUI 工具还有 SourceTree（Atlassian 出品，开源且好用）、GitKraken、GitHub Desktop、Fork、SmartGit，以及 IDE 内置的 Git 模块（如 VS 的 Git 集成、IDEA 的 Git 面板）。

## 三、下载安装 Git 及 TortoiseGit

### 3.1 环境安装顺序

环境安装，需要依次安装以下：

**第 1 步：下载 Git**，下载地址：https://git-for-windows.github.io/

Git 安装过程不详述，可参考：https://www.cnblogs.com/wj-1314/p/7993819.html

**第 2 步：下载安装 TortoiseGit 及中文语言包**（TortoiseGit 及语言包下载，TortoiseGit 安装教程）

安装顺序有讲究：**必须先装 Git for Windows，再装 TortoiseGit**。TortoiseGit 会自动探测 `git.exe` 的路径；装反的话需要在设置里手动指定 Git 的 bin 目录。

```mermaid
flowchart TD
    A[下载 Git for Windows] --> B[安装 Git<br/>默认编辑器 / 换行符 / PATH]
    B --> C[确认 git --version 可用]
    C --> D[下载 TortoiseGit 安装包]
    D --> E[安装 TortoiseGit<br/>会自动探测 git.exe 路径]
    E --> F[安装中文语言包]
    F --> G[右键 → TortoiseGit → Settings<br/>Language 选简体中文]
    G --> H[重启资源管理器 explorer.exe]
    H --> I[角标图标出现 = 环境就绪]
    E -.->|若装反了| J[Settings → General<br/>手动指定 Git.exe Path]
    J --> I
```

图解说明：

- 顺序不能反，因为 TortoiseGit 安装时会去注册表/默认路径找 `git.exe`，找不到就得事后手工指。
- 语言、图标等外观设置是 **Shell 扩展**的属性，**必须重启资源管理器**才生效，不是重启电脑。
- 环境是否就绪的直观标志是**文件夹/文件上出现角标**，没有角标就说明扩展没加载（常见原因见后文图标排查）。

安装时值得注意的几个选项（具体文案以具体安装包版本为准）：

- 是否添加右键菜单扩展项（一般全选，保证「Git 克隆」「Git 在这里创建版本库」等都在）；
- 是否在 PATH 中加入 Git 的 `cmd` 目录（建议加，方便其他工具调用 `git`）；
- 默认编辑器（选 VS Code / Notepad++ 等你习惯的，不要用纯记事本处理大文件）；
- 换行符策略（Windows 上一般选「Checkout Windows-style, commit Unix-style」，即 `core.autocrlf=true`）。

## 四、TortoiseGit 配置

**第 1 步**：首先，请选定一个存放 Git 项目的目录，这样方便管理。如：`E:\Git`，然后在资源管理器中打开。

**第 2 步**：在空白处点击鼠标右键，选择 `-->` TortoiseGit `-->` Settings，然后就可以看到配置界面。

**第 3 步**：选中 General，在右边的 Language 中选择简体中文（当然，你也可以继续使用英文）。取消勾选升级检查的复选框，可能还需要指定 `git.exe` 文件的路径，如 `"D:\Program Files\Git\bin"`。完成后，点击应用，确定关闭对话框。

> 注意：TortoiseGit 是 Shell 扩展，**修改语言等外观设置通常需要重启资源管理器（explorer.exe）才会生效**。可以注销重登，或在任务管理器里结束 `explorer.exe` 后重新启动。

**第 4 步：配置用户。** 用户作为你操作 git 的个人标识，进入设置，点选左边的 Git 标签，可以发现，右边可以配置用户的名字与 Email 信息。

因为当前还没有本地项目，所以「编辑本地 .git/config(L)」按钮处于灰色不可用状态。如果在某个本地 Git 项目下打开配置对话框，那么这个按钮就可用，然后就可以编辑此项目的一些属性。

点击「编辑全局 .git/config(O)」按钮，会使用记事本打开全局配置文件，在全局配置文件中，在后面加上下面的内容（记住密码）：

```ini
[credential]
  helper = store
```

完成后保存，关闭记事本，确定即可。

则当你使用 HTTPS URL 方式推送项目到 GitHub 等在线仓库时，海龟 git 会记住你输入的用户名和密码（**这里不是用户的姓名和 Email 哦**），可以避免每次提交都要输入用户名和密码。（还有种方式，通过使用 SSH URL 来提交代码便可以一劳永逸了~~~）

如果你编辑的是「本地 .git/config(L)」，其实这个翻译为本地有点问题，应该叫**局部**，也就是在某个项目下面设置，只对此项目有效，配置是一样的。

### 4.1 关于 `credential.helper = store` 的安全性

这是本笔记特别提醒的地方：`helper = store` 会把凭据**明文**保存下来：

- Windows 上默认在 `C:\Users\用户名\.git-credentials`；
- Linux/macOS 上是 `~/.git-credentials`。

这意味着**任何能读到该文件的人都能拿到你的账号密码**，因此：

- 只在自己的个人机器上使用；共用机器、公共构建机、CI 容器里不要开；
- GitHub 现在要求用 **Personal Access Token（PAT）** 而不是账号密码，泄露 token 与泄露密码后果相近，应设置最小权限范围与过期时间；
- 更安全的替代方案：
  - 改用 **SSH URL**（本篇后面会讲）；
  - 使用系统凭据管理器（Windows Credential Manager / macOS Keychain）：
    ```bash
    git config --global credential.helper manager   # Git for Windows 自带
    ```
  - Linux 上用 `libsecret` / `cache`（`credential.helper 'cache --timeout=3600'`，只内存缓存一段时间）。

### 4.2 几个值得顺手配的全局项

在全局 `.gitconfig` 里常见、也基本不会出错的配置：

```ini
[user]
    name = Your Name
    email = you@example.com

[core]
    autocrlf = true        # Windows：检出转 CRLF，提交转 LF
    fileMode = false       # 忽略文件权限位差异（跨平台协作时避免误报）

[credential]
    helper = store

[push]
    default = simple       # 只推当前分支到同名远程分支

[fetch]
    prune = true           # 自动清理远端已删除的远程跟踪分支
```

`push.default` 的取值还有 `current`（推当前分支）、`upstream`（推到 upstream 指定的分支）、`matching`（推所有同名分支）、`nothing`（必须显式指定）。`simple` 是 Git 2.0 之后的默认值，含义是「只推当前分支到它所追踪的远程分支，且远程分支已存在同名分支时才推」，新手最不容易出错。

## 五、TortoiseGit 使用示例

### 5.1 克隆一个项目（分别从 GitHub 仓库、自己搭建的 Gitblit 仓库上获取）

教程开始之前，补充一个知识点：

**本地仓库和远程 git 仓库的连接方式有两种：HTTPS 和 SSH**，很多时候都是直接使用 HTTPS URL 方式克隆项目到本地，当然也有有些人使用 SSH URL 克隆到本地。这两种方式的主要区别在于：

- **HTTPS**：使用起来不用配置，对初学者来说会比较方便，只要复制 HTTPS URL 然后到 git Bash 里面直接用 clone 命令克隆到本地就好了，但是每次 fetch 和 push 代码都需要输入账号和密码，这也是 HTTPS 方式的麻烦之处。
- **SSH**：使用 SSH URL 方式需要在克隆之前先配置和添加好 SSH key，因此，如果你想要使用 SSH url 克隆的话，你必须是这个项目的拥有者。否则你是无法添加 SSH key 的。另外 ssh 默认是每次 fetch 和 push 代码都不需要输入账号和密码，如果你想要每次都输入账号密码才能进行 fetch 和 push 也可以另外进行设置。多数介绍 Git 的博客里面采用的都是 https 的方式作为案例，今天主要是记录如何配置并在海龟 git 中使用 SSH 方式来提交和克隆代码。

> 补充说明：「必须是项目的拥有者」这句针对的是 GitHub 上把公钥加到**仓库**（Deploy Key）的做法；现在的主流做法是把公钥加到**账号**（Settings → SSH and GPG keys），这样该账号有权限的所有仓库都能用。Deploy Key 则是仓库级的、只读居多，适合 CI 场景。

```mermaid
sequenceDiagram
    participant U as 你（TortoiseGit）
    participant S as Git 服务器
    Note over U,S: 方式一 HTTPS
    U->>S: GET /repo.git/info/refs
    S-->>U: 401 需要凭据
    U->>S: 携带 用户名 + 令牌
    S-->>U: 200 通过
    Note over U,S: 每次 fetch/push 都要来一遍<br/>（除非 credential.helper 缓存）
    Note over U,S: 方式二 SSH
    U->>S: 建立 SSH 连接，协商算法
    S-->>U: challenge（用你的公钥加密的随机数据）
    U->>S: 用私钥签名回应
    S-->>U: 验证通过，通道建立
    Note over U,S: 配一次，之后免密
```

图解说明：

- HTTPS 的凭据是**每次都要出示**的（可缓存），SSH 的凭据是**一次配好长期有效**的密钥对。
- HTTPS 走 443 端口，防火墙友好；SSH 默认走 22，公司网络里可能被封。
- 现代推荐：日常开发用 SSH（免密），临时/只读克隆用 HTTPS（零配置）。

### 5.2 第 1 步：配置 SSH Key

此处介绍通过 SSH URL 方式传输，**使用之前需要先将本地的 SSH 公钥配置到 Git 服务器上**。

先查看 SSH Key。在 C 盘用户主目录下，看看有没有 `.ssh` 目录，如果有，再看看这个目录下有没有 `id_rsa` 和 `id_rsa.pub` 这两个文件，如果已经有了，可直接跳到第 2 步。

如果没有上述文件，则需要创建一个 SSH Key，**在任意文件夹下点击右键，选择 Git GUI Here**。在弹出的程序中选择主菜单的【Help】→【Show SSH Key】：

如果没有 Key，则点击「Generate Key」生成一个 SSH Key：

把生成的全部内容拷出来。

如果一切顺利的话，可以在用户主目录里找到 `.ssh` 目录，里面有 `id_rsa` 和 `id_rsa.pub` 两个文件，这两个就是 SSH Key 的密钥对，**`id_rsa` 是私钥，不能泄露出去，`id_rsa.pub` 是公钥，可以放心地告诉任何人**。（其他创建 SSH Key 方式：通过 Shell 命令方式创建）

命令行创建方式（现代推荐 ed25519）：

```bash
# 生成密钥对，一路回车即可（-C 只是注释，不影响功能）
ssh-keygen -t ed25519 -C "you@example.com"

# 老写法（RSA 在部分平台已被限制接受 SHA-1 签名，具体以平台为准）
ssh-keygen -t rsa -C "you@example.com"

# 查看公钥内容（复制这一整行）
cat ~/.ssh/id_ed25519.pub
```

公钥内容形如（**一整行，不要换行、不要漏字符**）：

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIL... you@example.com
```

### 5.3 第 2 步：把 SSH Key 填到 Git 服务器的配置中

- **GitHub 服务器**：登陆 GitHub，【头像】→【Settings】→【SSH and GPG Keys】→【New SSH Key】，填入上一步复制的 SSH Key，然后【Add SSH Key】。
- **Gitblit 服务器**（自己搭建 Git 服务器，Gitblit 的安装教程请看这里）：登录 Gitblit 账户，在【头像】→【用户中心】→【SSH Keys】，填入上一步复制的 SSH Key，然后【添加】。

**为什么 GitHub 需要 SSH Key 呢？** 因为 GitHub 需要识别出你推送的提交确实是你推送的，而不是别人冒充的，而 Git 支持 SSH 协议，所以，GitHub 只要知道了你的公钥，就可以确认只有你自己才能推送。

验证是否配置成功：

```bash
ssh -T git@github.com
# 首次会问是否信任主机指纹，输入 yes
# 成功输出：Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

「does not provide shell access」是正常的——GitHub 不提供交互式 shell，能看到 `Hi xxx!` 就是通了。

### 5.4 第 3 步：获取远程仓库的 SSH URL

要克隆 GitHub 或 Gitblit 上的项目，先要获取对应远程存储库的路径（注意：此处使用 SSH URL 方式）：

- **GitHub 仓库**：从 GitHub 项目页面上得到对应存储库的 git url 路径（页面上的 Code 按钮 → SSH 选项卡 → 复制，形如 `git@github.com:user/repo.git`）。
- **Gitblit 仓库**：在存储库页面相应位置得到存储库的 git url 路径。

SSH URL 与 HTTPS URL 的形式差别：

```text
HTTPS: https://github.com/user/repo.git
SSH  : git@github.com:user/repo.git      # 注意是冒号不是斜杠
```

### 5.5 第 4 步：执行克隆

在本地文件夹的空白位置处，右击鼠标，在菜单中选择【Git 克隆】：

把 git 路径填写到 URL，并选择本地文件目录，点击【确定】，弹出下载进度窗口。（服务器端至少要有一个文件，否则 pull 的时候会报错 `fatal: Couldn't find remote ref HEAD`）

> 关于 `fatal: Couldn't find remote ref HEAD`：这是因为远端仓库还是空的（没有任何提交），`HEAD` 指向的分支不存在，所以 fetch 找不到可取的引用。解决办法是往远端推一个初始提交（`git commit --allow-empty -m "init"` + `git push -u origin master`），或在远端先创建 README 之类的初始文件。

克隆成功，则在文件夹上就可以看到角标标识。

等价的命令行：

```bash
git clone git@github.com:user/repo.git
# 克隆到指定目录
git clone git@github.com:user/repo.git E:/Git/repo
```

### 5.6 Git 文件上角标符号说明

文件上的图标，可以反映出当前文件或者文件夹的状态：

1. **正常的**：绿色的对号
2. **被修改过的**：红色感叹号
3. **新添加的**：蓝色的加号
4. **未受控的（无版本控制的）**：蓝色的问号
5. **忽略不受控的**：灰色的减号
6. **删除的**：红色的 x 号
7. **有冲突的**：黄色的感叹号

```text
角标        含义                对应的 git 状态 / 命令
─────────────────────────────────────────────────────────────
  ✔ 绿勾   正常，与版本库一致     git status → nothing to commit
  ! 红叹   已修改，未暂存         Changes not staged for commit
  + 蓝加   新添加（已进暂存区）    Changes to be committed → new file
  ? 蓝问   未受控（从未被跟踪）    Untracked files
  - 灰减   被 .gitignore 忽略     git status --ignored
  × 红叉   已删除                deleted: xxx
  ‼ 黄叹   存在合并冲突           both modified / unmerged paths

    （角标是文件系统覆盖层 Overlay Icon，
      Windows 只给约 15 个名额，被网盘/OneDrive 抢占后图标会消失）
```

图解说明：

- 角标不是 TortoiseGit 自己判断的，而是它调用 `git status` 后把结果映射成图标，**图标异常先去查 Git 状态**。
- 区分「红叹（改了没暂存）」和「蓝加（改了已暂存）」很重要：前者提交时不会被带上，后者会。
- 图标完全不显示时，优先怀疑 Windows 的覆盖层名额被占用，或 Overlay Handler 选错，而不是仓库坏了。

若是看不到图标，可以搜索「TortoiseGit 状态图标不能正常显示的解决办法」——这类问题通常由以下原因导致：

- Windows 图标覆盖层（Overlay Icon）数量超过系统上限（Windows 一般只允许约 15 个覆盖层，OneDrive、Dropbox、网盘等会抢占名额）；
- TortoiseGit 的图标处理方式选错（设置 → Icon Overlays → Overlay Handler 中有 `Default`、`Shell` 等选项，Win10/11 上通常需要选 `Shell` 或 `Default` 并重启资源管理器）;
- 安装了多个同类软件互相覆盖；
- TortoiseGit 版本过旧与新系统不兼容。

## 六、将代码提交到服务器

Git 的使用类似 TFS、SVN 等源代码或者文件管理器，惯例的流程是：**改动 → 提交到本地 → 拉取同步 → 推送远程**。

```mermaid
flowchart LR
    A[改文件<br/>角标变红叹] --> B[右键 Git 提交<br/>勾选文件 + 写信息]
    B --> C[本地仓库<br/>角标回绿勾]
    C --> D[Git 同步 → 拉取]
    D --> E{远端有新提交?}
    E -->|没有| F[Git 同步 → 推送]
    E -->|有| G[自动合并]
    G --> H{有冲突?}
    H -->|否| F
    H -->|是| I[手工解决冲突<br/>再提交一次]
    I --> F
    F --> J[远端仓库已同步]
    D -.->|更稳的做法| K[先 Fetch 看差异<br/>再决定 merge/rebase]
    K --> G
```

图解说明：

- **顺序是关键**：「先提交本地 → 再拉取 → 最后推送」，提交在前是因为脏工作区无法安全地合并。
- 冲突只可能出现在「拉取」这一步；推送本身不会产生冲突，只可能被拒（远端比你新）。
- 「改之前先拉一次」能显著减少冲突概率——这是从 SVN/TFS 带过来的好习惯，在 Git 里同样成立。

### 6.1 第一步：改动

修改本地项目中的某些文件，如修改 `README.md` 内容，还可以增加一些文件，如 `Hello.txt`。

### 6.2 第二步：提交本地

在本地项目的空白处点击鼠标右键，选择【Git 提交(C) -> "master"】。

在弹出提交（Commit）对话框中完成提交说明信息，和选择需要提交的文件，可根据需要新建分支，然后点击【提交】按钮，将修改提交到本地仓库。

弹出提交进度窗口，提交成功后还需要「推送」将本地仓库的修改推送到远程仓库。

提交对话框里的几个要点：

- **提交信息（Message）**：建议写清楚「改了什么、为什么改」，第一行是标题，空行后写正文。写好了将来查日志、排查问题、回滚都受益。
- **变更列表（Changes made）**：勾选要提交的文件；右键可「全选/全不选」「加入忽略列表」。
- **Commit to New Branch**：直接在这个对话框里勾选「new branch」并填分支名，可以一步创建分支并提交（提交后 HEAD 仍在原分支上，具体行为以版本为准）。
- **不要勾选 Amend Last Commit**，除非你确实要修改上一次提交；勾上会把本次改动合并进上一次提交并改写它。
- **Sign Off**：加上 `Signed-off-by` 行，部分开源项目要求。

对应命令行：

```bash
# 查看状态
git status

# 全部加入暂存区（或 git add README.md Hello.txt 精确控制）
git add -A

# 提交
git commit -m "docs: 更新 README，补充安装说明"

# 多行提交信息
git commit -m "fix: 修正订单金额精度" -m "原逻辑按元计算会出现浮点误差，改为按分计算"
```

### 6.3 第 3 步：同步拉取

在实际工作中，如果多人协作或者多个客户端进行修改，那么我们还要拉取别人推送到在线仓库的内容，所以在推送之前需要先执行同步拉取（Pull）操作。

在本地仓库文件夹上【右击鼠标】→【Git 同步】：

打开 Git 同步窗口（包括常规操作及日志，同右击菜单快捷操作一样），点击【拉取(P)】，将远程分支拉取到本地：

- 如果服务器上的文件没有被修改过，就会直接提示已经更新到最新，那你就可以直接进行下一步「推送(H)」操作了。
- 反之，如果服务器上的文件被修改过了（本地文件修改前不是最新版本），就会提示冲突。先要解决冲突，然后再提交结果。

需要注意的是，和使用 TFS、SVN 的习惯一样，**你在修改本地内容之前，最好先拉取（pull）一下，减少冲突的可能**。

命令行对应：

```bash
# 只取回，不合并（最安全，可先看差异）
git fetch origin

# 取回并合并当前分支
git pull

# 取回并变基（保持线性历史）
git pull --rebase
```

关于 TortoiseGit「Git 同步」窗口的说明：它把 Fetch、Pull、Push、Commit、Stash、Merge、Rebase 等按钮集中在一处，右上是「常规操作」按钮区，下方是日志输出区；窗口里的「远端分支（Remote branch）」下拉框可以指定拉取/推送哪个分支，右上角的「…」可以管理远端与分支映射。

### 6.4 第四步：推送远程

将提交到本地仓库的修改推送到远程仓库，可以直接在提交成功后的提示窗口上点击【推送(H)】，或者在 Git 同步窗口点击【推送(H)】，鼠标右击的菜单上也有相应的快捷操作：选择【TortoiseGit(T)】→【推送(H)】。

弹出推送（push）对话框：

一般保持默认，点击「确定」按钮。

然后弹出推送进度界面，可能要求你输入用户名，点击【确定】，然后要求输入密码，密码输入正确后，显示推送成功界面。

如果你按照上一小节 TortoiseGit 配置的设置操作，则输入密码以后会记住密码。**密码会明文保存在 `C:\Users\用户名\.git-credentials` 这个文件中，请小心保存。**

命令行对应：

```bash
# 首次推送需要建立追踪关系
git push -u origin master

# 之后直接
git push

# 推送到指定分支
git push origin feature/login
```

**不要勾选 push 对话框里的 Force 选项**，除非你非常清楚在做什么。强制推送会覆盖远端历史，若别人已经基于远端提交做了工作，会给他们造成麻烦。

## 七、常见问题与注意事项

1. **点了提交但别人看不到**——提交只落在本地仓库，必须再「推送」。这是 SVN/TFS 用户最常见的问题。
2. **push 被拒绝（non-fast-forward）**——远端有新提交。先 Pull（合并或变基）解决冲突后再 Push，不要强推。
3. **`fatal: Couldn't find remote ref HEAD`**——远端仓库是空的，需要先在远端创建初始提交。
4. **每次都要输密码**——检查是否已配置 `credential.helper`（HTTPS 场景），或者干脆改用 SSH。
5. **`.git-credentials` 明文保存密码**——只在个人机器上用；GitHub 现在用 token 替代密码，注意 token 权限与有效期。
6. **角标图标不显示**——图标覆盖层名额被占用或 Handler 选错，参考上文的排查方向。
7. **`git.exe` 找不到**——TortoiseGit 设置 → General → Git.exe Path 指定为 Git 安装目录下的 `bin` 或 `cmd` 路径。
8. **换行符导致满屏差异**——Windows 与 Linux 混用时常见。用 `core.autocrlf=true`（Windows）/ `input`（Linux/macOS），并用 `.gitattributes` 明确声明（`* text=auto`）。
9. **提交了不该提交的文件**（如 `.idea/`、`node_modules/`、编译产物）——用 `.gitignore` 排除；若已提交，需要 `git rm --cached <file>` 从索引移除（保留本地文件）后提交。
10. **文件被误删/改坏**——TortoiseGit 的「还原（Revert）」可把工作区文件恢复到 HEAD 状态；已提交的用「显示日志 → 选中提交 → 还原此版本所做的修改」或命令行 `git revert <sha>`。
11. **想要查看某一行是谁改的**——TortoiseGit 的「追溯（Blame）」，会逐行显示最后一次修改该行的提交与作者。
12. **GUI 与命令行不一致的错觉**——GUI 里的操作就是调用 `git.exe`，TortoiseGit 的日志窗口里能看到它实际执行的命令（Show Log → 底部的命令行输出），排错时非常有用。

## 八、小结

以上就是海龟 Git 常规的操作流程。git 的功能很强大，相应的命令也很多，使用图形界面把 Git 的操作简化了确是大大的方便。除了小海龟还有 Source Tree，也是开源且好用的 Git GUI 管理工具，待得有空再整理一份 Source Tree 的操作教程。补充一点，因为很多项目是在 VS 上进行开发的，所以更多的情况，我们不会去使用文件夹上的操作，而是结合 VS 的 git 模块来进行操作（VS 内置的 Git 版本控制面板支持提交、拉取、推送、分支管理与解决冲突）。

推荐廖雪峰的 Git 教程作为命令行入门材料。

核心要点回顾：

- **装 Git → 装 TortoiseGit**（顺序不能反）。
- **配置四件事**：语言/外观、`git.exe` 路径、用户姓名与 Email（个人标识）、凭据辅助（`credential.helper = store`，注意明文风险）。
- **两种远端协议**：HTTPS 免配置但每次要凭据；SSH 要先配公钥，之后免密（配到账号级而非仓库级）。
- **主干流程**：改动 → Commit（本地）→ Pull（先同步）→ Push（再上传）；**改之前先 Pull** 能显著减少冲突。
- **图标即状态**：绿勾正常、红叹号已改、蓝加号新加、蓝问号未受控、灰减号被忽略、红叉已删、黄叹号冲突。
- GUI 帮你入门，命令行帮你深入；两者底层是同一套 Git，遇到怪异行为时打开 TortoiseGit 日志看它实际执行的命令，是最快的排错方式。
- TortoiseGit 的菜单文案、图标机制与各平台 SSH/凭据策略会随版本变化，**以具体版本为准**。

```mermaid
mindmap
  root((TortoiseGit<br/>上手清单))
    环境
      先装 Git 再装 TortoiseGit
      设置 Git.exe Path
      选语言后重启资源管理器
    配置
      user.name / user.email
      credential.helper
      core.autocrlf
      push.default
    两种远端协议
      HTTPS 免配置每次要凭据
      SSH 配公钥后免密
      公钥加账号级而非仓库级
    主干流程
      改动 → Commit 本地
      Pull 先同步
      Push 再上传
      改之前先 Pull
    读懂图标
      绿勾正常
      红叹已改
      蓝加新加
      蓝问未受控
      灰减忽略
      红叉删除
      黄叹冲突
    排错入口
      Show Log 看实际执行的命令
      角标不显示查 Overlay
      远程空仓库报找不到 HEAD
```

图解说明：

- 这张脑图就是全文的骨架：**环境 → 配置 → 协议 → 流程 → 图标 → 排错**，六步依次依赖。
- 「排错入口」里最重要的一条是 Show Log：GUI 只是翻译层，出问题时看它真实执行的命令最快定位。
- 图形界面帮你入门，命令行帮你深入——两者底层是同一套 Git，不存在「用 GUI 就不需要懂原理」。

## 相关笔记

- [git clone 失败](git-clone-failure.md)
- [git 删除文件](git-delete-file.md)
- [git 环境安装(linux)](git-install-linux.md)
- [git使用教程](git-tutorial.md)
- [git工作常用命令](git-work-commands.md)
