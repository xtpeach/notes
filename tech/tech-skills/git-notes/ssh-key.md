---
title: ssh key
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# ssh key

> **一句话**：SSH 靠一对密钥完成认证——私钥永远留在本机，公钥交给服务器；配一次，之后免密。

## 一、背景与问题

用 Git 操作远程仓库（GitHub、GitLab、Gitee、自建 Gitblit 等）时，有两种传输协议：

- **HTTPS**：`https://github.com/user/repo.git`，每次 push/fetch 都要输入账号密码（或 token），配置简单但交互频繁。
- **SSH**：`git@github.com:user/repo.git`，靠**密钥对**认证，配置一次后免密，且更安全。

本篇笔记记录的是 SSH 方式的核心：**SSH Key（密钥对）的生成、配置、验证与排错**。原始笔记记录了两个真实场景：

1. 「最近好像不能使用 rsa 的 key 了」——某些平台（尤其是 GitHub）已经不再接受 **RSA + SHA-1** 签名的公钥，需要改用 **ed25519**；
2. `git clone` 时报 `Permission denied (publickey)`，通过删除 `known_hosts`、重新生成密钥、添加公钥、`ssh -T` 验证这一整套流程解决。

**版本敏感提示**：各平台支持的密钥算法、签名算法会随时间变化，具体以具体平台和版本为准。下文会说明原理与通用做法，不给出「一定如此」的断言。

## 二、核心概念与原理

### 2.1 非对称加密与密钥对

SSH 认证用的是**非对称加密（asymmetric cryptography）**：

- **私钥（private key）**：保存在本机，**绝不能泄露**，文件名如 `id_rsa`、`id_ed25519`。
- **公钥（public key）**：可以公开，交给服务器，文件名如 `id_rsa.pub`、`id_ed25519.pub`。

配对关系是数学上的：私钥能签名的内容，公钥可以验证；由公钥反推私钥在计算上不可行。

```text
        ┌──────────────────────┐              ┌──────────────────────┐
        │   本机 ~/.ssh        │              │  服务器 / 托管平台    │
        │                      │              │                      │
        │  id_ed25519  (私钥)  │              │  SSH Keys 列表        │
        │  权限必须 600         │              │  存的是公钥内容        │
        │  绝不外泄             │              │  可以随时增删          │
        │        │             │              │        ▲             │
        │        │ 签名         │              │        │ 验证        │
        │        ▼             │              │        │             │
        │  "证明我持有私钥" ────┼──────────────┼────────┘             │
        │                      │              │                      │
        │  id_ed25519.pub(公钥)│ ────复制────▶│  一次配置，长期有效    │
        └──────────────────────┘              └──────────────────────┘

   公钥 → 私钥：计算上不可行        私钥 → 公钥：可以推导（所以公钥敢公开）
```

图解说明：

- 一对密钥的分工是**单向**的：私钥负责「签名/解密」，公钥负责「验证/加密」，服务器只保存公钥。
- 正因为服务器只有公钥，**服务器被拖库也拿不到你的私钥**；反过来你的私钥泄露就等于身份被冒用。
- 「撤销访问权」的唯一手段是**在服务器侧删除公钥记录**，删本地私钥文件没有任何作用。

### 2.2 认证过程（简化）

1. 客户端连上服务器（`git@github.com:22`），双方协商协议版本与加密算法。
2. 服务器查 `~/.ssh/authorized_keys`（GitHub 这类托管服务则是账号下的 SSH Keys 列表），看有没有匹配的公钥。
3. 服务器用其中一条公钥加密一段随机数据（challenge）发给客户端。
4. 客户端用私钥解密并返回，证明自己持有对应私钥。
5. 验证通过，连接建立，之后 Git 的数据流走这条加密通道。

所以「复制到 GitHub 的必须是 `id_rsa.pub` 的内容」，私钥必须留在本机。

```mermaid
sequenceDiagram
    participant C as 客户端（本机）
    participant S as 服务器（github.com:22）
    C->>S: 1. 建立 TCP 连接，协商协议版本与算法
    S-->>C: 2. 发送主机公钥指纹（首次询问是否信任）
    Note over C: 首次需 yes，写入 ~/.ssh/known_hosts
    C->>S: 3. 提出用某把公钥认证（Offering public key）
    Note over S: 查账号下 SSH Keys 列表<br/>确认这把公钥存在
    S-->>C: 4. 下发 challenge（随机数据）
    Note over C: 用私钥签名 challenge
    C->>S: 5. 返回签名
    Note over S: 用公钥验证签名
    S-->>C: 6. 认证通过，建立加密通道
    C->>S: 7. 后续 git 数据流走这条通道
```

图解说明：

- 私钥**从不离开本机**，网络上传输的只有签名结果——这也是它比「每次输密码」更安全的原因。
- 第 2 步是 `known_hosts` 的来源：主机指纹第一次要人工确认，之后若对不上会直接拒绝连接。
- `ssh -vT` 打印的日志正好对应上面每一步；看到 `Offering public key` 说明客户端拿出了密钥，看不到就是密钥没加载。

### 2.3 `known_hosts` 是什么

第一次连接某台主机时，SSH 会问：

```text
The authenticity of host 'github.com (140.82.x.x)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
Are you sure you want to continue connecting (yes/no)?
```

输入 `yes` 后，主机的公钥指纹会被写入 `~/.ssh/known_hosts`，下次就不问了。

如果服务器重装、IP 变更、或中间人攻击，指纹对不上，SSH 会**直接拒绝连接**并报：

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
Host key verification failed.
```

原笔记里的「删除 known_hosts」正是应对这种指纹变更的粗暴做法——删掉那条记录后重新连接、重新确认。**更稳妥的做法**是用 `ssh-keygen -R` 精准移除某条：

```bash
ssh-keygen -R github.com
```

```mermaid
stateDiagram-v2
    [*] --> 首次连接: ssh -T git@github.com
    首次连接 --> 待确认: 打印主机指纹，问 yes/no
    待确认 --> 已信任: 输入 yes，写入 known_hosts
    待确认 --> 拒绝: 输入 no
    拒绝 --> [*]
    已信任 --> 正常通信: 指纹比对一致
    已信任 --> 告警: 指纹变了（重装 / IP 变更 / 中间人）
    告警 --> 拒绝连接: Host key verification failed
    拒绝连接 --> 待确认: ssh-keygen -R github.com 精准清理
    正常通信 --> [*]
```

图解说明：

- `known_hosts` 是「我信任过哪些主机指纹」的本地清单，它保护的是**服务器身份**，与你的密钥认证是两件事。
- 指纹对不上时 SSH 直接拒绝，是因为它无法区分「服务器重装」和「中间人劫持」——这是设计上的保守。
- 清理时用 `ssh-keygen -R <host>` 只删一条并自动留 `.old` 备份；整份删除会连带丢掉其他所有主机的信任记录。

### 2.4 常见密钥算法

| 算法 | 形态 | 说明 |
| --- | --- | --- |
| RSA | `ssh-keygen -t rsa`，默认 3072 位（较新版本；老版本 2048） | 兼容性最好，但较新平台已不再接受 SHA-1 签名（`ssh-rsa`） |
| ECDSA | `-t ecdsa -b 521` | 基于椭圆曲线，依赖随机数质量 |
| Ed25519 | `-t ed25519` | 固定 256 位、公钥短、生成快、性能好，**现代首选** |
| DSA | `-t dsa` | 已被淘汰，不建议使用 |

关于「不能使用 rsa」：GitHub 自 2021 年 8 月起不再支持 **SHA-1 签名的 RSA 密钥**（即 `ssh-rsa` 算法）。修复方式是：

- 改用 ed25519；或
- 仍然用 RSA，但在本机配置客户端签名算法为 `rsa-sha2-256` / `rsa-sha2-512`：

```bash
# ~/.ssh/config
Host github.com
    HostkeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
```

**注意**：这类兼容性开关的具体名称与生效版本随 OpenSSH 版本变化，**以具体版本为准**；官方与社区的普遍建议是**直接换 ed25519**，而不是加兼容性补丁。

## 三、详细用法

### 3.1 生成密钥

现代推荐命令（对应原笔记中的新写法）：

```bash
ssh-keygen -t ed25519 -C "your-email"
```

参数说明：

- `-t <type>`：密钥算法，`ed25519` / `rsa` / `ecdsa` / `dsa`。
- `-C "<comment>"`：注释，通常写邮箱，仅作标识用途，**不影响认证**。
- `-f <path>`：指定输出路径，默认 `~/.ssh/id_<type>`。
- `-N <passphrase>`：直接给密码短语，非交互场景用；留空表示不设密码短语。
- `-b <bits>`：RSA/ECDSA 的位数，如 `-b 4096`。

生成 RSA（对应原笔记中的老写法）：

```bash
ssh-keygen -t rsa -C "username"
```

原笔记中记录了完整的交互输出，整理如下：

```text
Generating public/private rsa key pair.

Enter file in which to save the key (/Users/username/.ssh/id_rsa):
```

这里 `/Users/username/.ssh/id_rsa` 是**本机用户名**对应的默认路径，也就是密钥的存储位置。直接回车即可。

若该路径已有旧密钥，会提示：

```text
/Users/username/.ssh/id_rsa already exists.
Overwrite (y/n)?
```

确认要覆盖就输入 `y` 回车（**注意：覆盖后旧密钥立即失效**，凡是用旧公钥注册过的平台都要重新添加）。

若此前没有密钥，接着会问密码短语：

```text
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

两次都直接回车表示不设密码短语（免密）。随后会打印一长串内容，其中包含类似 `..o.. o oo .oS.` 的随机字符（key fingerprint 的可视化 randomart），**看到这段随机图就说明 SSH Key 生成成功了**。

生成完毕后，用户主目录的 `.ssh` 下会出现两个文件：

- `id_rsa`（或 `id_ed25519`）：**私钥**，不能外泄；
- `id_rsa.pub`（或 `id_ed25519.pub`）：**公钥**，可以放心交给任何服务器。

Linux/macOS 用户主目录是 `~`（即 `/home/用户名` 或 `/Users/用户名`）；Windows 上是 `C:\Users\用户名\.ssh`。

### 3.2 权限要求

SSH 对私钥权限要求很严，权限过宽会被直接拒绝：

```text
Permissions 0644 for '/home/user/.ssh/id_rsa' are too open.
Load key "/home/user/.ssh/id_rsa": bad permissions
```

修复：

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa          # 私钥 600
chmod 644 ~/.ssh/id_rsa.pub      # 公钥 644
chmod 600 ~/.ssh/config
```

Windows 上用 Git Bash 时通常不受此限制，但若遇到 bad permissions，可以把 `~/.ssh` 所在目录的 ACL 收紧，或在 Git Bash 里同样执行 `chmod`。

### 3.3 把公钥加到服务器

原笔记的步骤：打开 https://github.com/ ，登录账户，进入设置（Settings）→ 找到 SSH and GPG Keys → 新建 → 把 `id_rsa.pub` 的**全部内容**粘贴进 Key 输入框 → 点击 Add SSH Key。

用命令行直接复制公钥内容（比用记事本更省事，且不会漏掉末尾换行）：

```bash
# Linux（需要 xclip）
xclip -selection clipboard < ~/.ssh/id_ed25519.pub

# macOS
pbcopy < ~/.ssh/id_ed25519.pub

# Windows（Git Bash）
clip < ~/.ssh/id_ed25519.pub

# 任何平台：直接打印出来手动复制
cat ~/.ssh/id_ed25519.pub
```

公钥内容是**一整行**，形如：

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... your-email
```

注意：

- 私钥文件 `id_rsa` 开头是 `-----BEGIN OPENSSH PRIVATE KEY-----`，**不要**把这东西贴到任何网站。
- GitHub 在 2021 年后已不支持 DSA 以及 SHA-1 签名的 RSA 密钥，添加时可能被拒。

自建服务器（Gitblit / GitLab / Gitea）上的位置各不相同，但原理一样：找「SSH Keys / SSH 公钥」设置项，粘贴公钥，保存。Gitblit 大致是：登录账户 → 头像 → 用户中心 → SSH Keys → 填入公钥 → 添加。

### 3.4 验证连接

原笔记第 6 步：在 bash 里执行

```bash
ssh -T git@github.com
```

首次连接会跳出一堆内容并询问：

```text
The authenticity of host 'github.com (140.82.x.x)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
Are you sure you want to continue connecting (yes/no)?
```

输入 `yes` 回车即可。随后会提示成功：

```text
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

注意「does not provide shell access」是**正常现象**，GitHub 不提供交互式 shell，能出 `Hi xxx!` 就说明认证通过了。之后 `git clone`、`git push` 都无需再输密码。

其他平台的成功提示类似（GitLab 会显示 `Welcome to GitLab, @username!`）。

### 3.5 常用排错与调试

**用详细日志定位到底卡在哪一步**：

```bash
ssh -vT git@github.com          # 一级
ssh -vvT git@github.com         # 两级
ssh -vvvT git@github.com        # 三级，最啰嗦
```

日志里重点关注：

- `Offering public key: /home/user/.ssh/id_rsa` —— 客户端有没有拿出你的密钥；
- `Authentications that can continue: publickey` —— 服务器只接受公钥；
- `Permission denied (publickey)` —— 走到最后没通过，通常是服务器上没有你的公钥，或私钥与公钥不匹配；
- `Load key "...": error in libcrypto` —— 私钥文件损坏或格式不被支持。

**检查 ssh-agent 是否持有密钥**：

```bash
# 查看 agent 里已加载的密钥
ssh-add -l

# 加载私钥（若设了密码短语会提示输入）
ssh-add ~/.ssh/id_ed25519

# 列出 agent 中密钥的指纹
ssh-add -L
```

`ssh-add -l` 返回 `The agent has no identities.` 说明 agent 是空的。Windows 上需要先启动 OpenSSH Authentication Agent 服务（`services.msc` → OpenSSH Authentication Agent → 启动并设为自动）。

**指定使用某个私钥**（多账号场景）：

```bash
ssh -i ~/.ssh/work_ed25519 -T git@github.com
```

或写进 `~/.ssh/config`，这是最推荐的做法（注意该文件没有扩展名）：

```text
# 个人账号
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

# 公司账号（不同 Host 别名）
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/work_ed25519
    IdentitiesOnly yes
```

之后克隆时用别名：`git clone git@github-work:company/repo.git`。`IdentitiesOnly yes` 的作用是只使用指定的密钥，避免 agent 里密钥太多导致服务器逐个拒绝、超过尝试次数上限（`Too many authentication failures`）。

```text
  ~/.ssh/config                          实际去向
 ┌──────────────────────────────────┐
 │ Host github.com                  │      个人账号 alice
 │   HostName github.com            │ ───▶ github.com
 │   User git                      │      用 id_ed25519
 │   IdentityFile ~/.ssh/id_ed25519│
 │   IdentitiesOnly yes            │
 ├──────────────────────────────────┤
 │ Host github-work                │      公司账号 bob-corp
 │   HostName github.com           │ ───▶ github.com（同一台机器）
 │   User git                      │      用 work_ed25519
 │   IdentityFile ~/.ssh/work_...  │
 │   IdentitiesOnly yes            │
 └──────────────────────────────────┘

 git clone git@github.com:alice/notes.git      → 走第一段（个人）
 git clone git@github-work:company/repo.git    → 走第二段（公司）
        ▲
        └─ 别名写在 @ 后面，SSH 用它匹配 Host 段，再按 HostName 连真实主机
```

图解说明：

- **别名只是标签**，真正连哪台机器由 `HostName` 决定；两个账号可以指向同一个 `github.com`，靠别名区分身份。
- 没有 `IdentitiesOnly yes` 时，ssh-agent 会把**所有**密钥依次递出去，服务器尝试次数超限就报 `Too many authentication failures`。
- 因此「多账号」的标准解法不是配多个环境变量，而是**一个 config 文件 + 每个 Host 一把独立密钥**。

**把本地端口/密钥透传到远端**（跳板机、远程开发场景）：

```bash
# 把本机 agent 转发到远端，远端可借用本机密钥
ssh -A user@server
```

**彻底重置（原笔记的「删 known_hosts」方案）**：

```bash
# 备份后清空
cp ~/.ssh/known_hosts ~/.ssh/known_hosts.bak
rm ~/.ssh/known_hosts

# 或者只删某个主机（推荐）
ssh-keygen -R github.com
ssh-keygen -R 140.82.x.x
```

## 四、典型示例

### 示例 1：从零配置并 clone

```bash
# 1. 生成 ed25519 密钥（不设密码短语，一路回车）
$ ssh-keygen -t ed25519 -C "dev@example.com"
Generating public/private ed25519 key pair.
Enter file in which to save the key (/c/Users/alice/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /c/Users/alice/.ssh/id_ed25519
Your public key has been saved in /c/Users/alice/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:0Zq3rT... dev@example.com
The key's randomart image is:
+--[ED25519 256]--+
|        .oo.     |
|       .  o o    |
|      .  + . .   |
|     .  . * .    |
|      . S + .    |
|     o + = .     |
|    . o = =      |
|     . + + .     |
|      .  .      |
+----[SHA256]-----+

# 2. 复制公钥，贴到 GitHub → Settings → SSH and GPG keys → New SSH key
$ clip < ~/.ssh/id_ed25519.pub

# 3. 验证
$ ssh -T git@github.com
The authenticity of host 'github.com (140.82.113.4)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'github.com' (ED25519) to the list of known hosts.
Hi alice! You've successfully authenticated, but GitHub does not provide shell access.

# 4. 用 SSH URL 克隆
$ git clone git@github.com:alice/notes.git
Cloning into 'notes'...
remote: Enumerating objects: 128, done.
Receiving objects: 100% (128/128), 45.6 KiB | 1.2 MiB/s, done.
```

### 示例 2：把已有 HTTPS 仓库改成 SSH

```bash
# 查看当前远端
$ git remote -v
origin  https://github.com/alice/notes.git (fetch)
origin  https://github.com/alice/notes.git (push)

# 直接改地址
$ git remote set-url origin git@github.com:alice/notes.git

$ git remote -v
origin  git@github.com:alice/notes.git (fetch)
origin  git@github.com:alice/notes.git (push)
```

### 示例 3：Host key verification failed 的处理

```bash
$ git clone git@github.com:alice/notes.git
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
...
Host key verification failed.
fatal: Could not read from remote repository.

$ ssh-keygen -R github.com
# Host github.com found: line 5
/Users/alice/.ssh/known_hosts updated.
Original contents retained as /Users/alice/.ssh/known_hosts.old

$ git clone git@github.com:alice/notes.git   # 重新确认指纹后成功
```

### 示例 4：多账号同时用

```bash
$ cat ~/.ssh/config
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/work_ed25519
    IdentitiesOnly yes

$ ssh -T git@github-work
Hi bob-corp! You've successfully authenticated, but GitHub does not provide shell access.
```

## 五、常见问题与注意事项

1. **`Permission denied (publickey)`**——最常见。排查顺序：
   - 公钥是否真的加到了平台（是否加错账号）；
   - 贴的是不是**公钥 `.pub`** 而不是私钥；
   - 私钥路径对不对（`ssh -vT` 看 `Offering public key` 那行）；
   - agent 是否持有密钥（`ssh-add -l`）；
   - 平台是否拒绝了该算法（如 SHA-1 的 RSA），换 ed25519。

```mermaid
flowchart TD
    A[Permission denied publickey] --> B[git remote -v<br/>确认用的是 SSH 而非 HTTPS]
    B -->|是 HTTPS| C[改用 SSH URL<br/>git remote set-url]
    B -->|是 SSH| D[ssh -vT git@github.com<br/>看握手细节]
    D --> E{日志里有 Offering public key 吗?}
    E -->|没有| F{agent 里有密钥吗?<br/>ssh-add -l}
    F -->|空| G[ssh-add ~/.ssh/id_ed25519<br/>或启动 agent]
    F -->|有| H[检查 ~/.ssh/config 的 IdentityFile<br/>与私钥权限 600]
    E -->|有| I{贴到平台的是 .pub 公钥吗?}
    I -->|贴成私钥了| J[重新复制 id_ed25519.pub 全文]
    I -->|是公钥| K{平台接受该算法吗?}
    K -->|RSA + SHA-1 被拒| L[改用 ed25519 重新生成]
    K -->|算法没问题| M[确认公钥加到了正确的账号<br/>而不是别人的账号/仓库]
```

图解说明：

- 排查顺序是**从近到远**：先确认协议类型，再看本机有没有拿出密钥，最后才怀疑服务器侧配置。
- `ssh -vT` 是分界线：日志里有 `Offering public key` 说明本机没问题，问题在服务器；没有就是本机密钥没加载。
- 最隐蔽的两个坑是**贴错文件（把私钥当公钥贴上去）**和**加错账号**，它们的表现与「公钥没加」完全一样。
2. **`Could not open a connection to your authentication agent`**——agent 未启动，`eval "$(ssh-agent -s)"` 后再 `ssh-add`。
3. **`Too many authentication failures`**——agent 里密钥太多被服务器踢掉，用 `IdentitiesOnly yes` 或 `ssh-add -D` 清空 agent。
4. **`Host key verification failed`**——服务器指纹变了；确认不是中间人后 `ssh-keygen -R <host>`，不要无脑删整个 `known_hosts`。
5. **clone 时仍在要密码**——说明用的还是 HTTPS URL（`https://...`），不是 SSH；`git remote -v` 确认后 `git remote set-url`。
6. **Windows 上不生效**——检查是不是在 Git Bash / PowerShell 里跑的同一套 `~/.ssh`，以及 OpenSSH Authentication Agent 服务是否启动；另外 Windows 自带 OpenSSH 与 Git 自带 OpenSSH 的路径可能不同，`where ssh` 确认用的是哪一个。
7. **密钥泄露了怎么办**——立刻在平台上删除对应公钥，再重新生成新的密钥对；同时检查机器是否被入侵、是否有其他凭据泄露。
8. **密码短语要不要设**——设了更安全（即使私钥文件被拷走也无法直接用），代价是每次用到要输一次；配合 `ssh-agent` 或 macOS 的 keychain 可以只输一次。不设则完全免密，但私钥文件就是唯一屏障，务必保证文件权限 600。
9. **注释里的邮箱会被公开**——公钥会显示在平台页面上，不希望暴露邮箱的话，注释可以写成任意标识（如 `my-laptop`）。
10. **不要为不同平台共用同一把密钥**——一台机器一把、平台按需分发，出问题时可单独吊销。

## 六、延伸话题

### 6.1 HTTPS 与 SSH 的取舍

| 维度 | HTTPS | SSH |
| --- | --- | --- |
| 首次配置 | 无（复制 URL 即可） | 需生成密钥对并上传公钥 |
| 每次操作 | 需凭据（可配合 credential helper 缓存） | 免密（私钥未加密码短语时） |
| 凭据形态 | 用户名 + 密码 / Personal Access Token | 密钥对 |
| 凭据存放 | 凭据管理器或明文文件（`helper=store`） | 本机私钥文件（权限 600） |
| 防火墙穿透 | 好（走 443 端口） | 可能被封（默认 22 端口） |
| 撤销方式 | 撤销 token | 删除服务器上的公钥记录 |
| 适用场景 | 只读克隆、临时使用、端口受限环境 | 长期开发、频繁 push |

```text
                你的场景是什么？
                        │
        ┌───────────────┴────────────────┐
        │                                │
   临时/只读克隆                    长期开发、天天 push
   或端口 22 被封                   且能改服务端配置
        │                                │
        ▼                                ▼
   ┌─────────┐                      ┌─────────┐
   │  HTTPS  │                      │   SSH   │
   │ 走 443  │                      │ 走 22   │
   └────┬────┘                      └────┬────┘
        │                                │
   每次要令牌                       配一次公钥，之后免密
   （可 credential.helper 缓存）    （私钥留本机，权限 600）
        │                                │
   撤销 = 删 token                  撤销 = 删服务器上的公钥

   特例：22 被封但仍想用 SSH → HostName ssh.github.com + Port 443
```

图解说明：

- 判断标准只有两条：**是否长期高频**、**网络是否允许 22 端口**。
- HTTPS 的弱点是凭据管理（明文 `store`、token 权限过大），SSH 的弱点是初次配置成本与端口受限。
- 「22 被封」不一定要退回 HTTPS，很多平台提供 443 端口的 SSH 入口，改 `~/.ssh/config` 即可（是否支持以各平台文档为准）。

如果公司网络封了 22 端口，GitHub 提供了 443 端口的 SSH 入口（`ssh.github.com:443`），可以在 `~/.ssh/config` 里这样写：

```text
Host github.com
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/id_ed25519
```

**注意**：这是 GitHub 官方长期提供的备用通道；其他平台是否提供类似入口，**以具体平台文档为准**，不要照搬。

### 6.2 硬件密钥（FIDO/U2F）

OpenSSH 8.2 之后支持把密钥放在硬件安全密钥（如 YubiKey）里，私钥**永不离开硬件**：

```bash
ssh-keygen -t ed25519-sk -C "yubikey"
```

这类密钥需要触摸确认才能完成签名，安全性更高；但需要 OpenSSH 版本、硬件、平台支持同时到位，**可用性以具体版本和环境为准**。仓库服务器侧仍需添加对应的公钥（`id_ed25519_sk.pub`）。

### 6.3 Agent 转发（`ssh -A`）

在跳板机 / 远程开发机上想用本机的密钥去访问 Git 服务器，可以开 agent 转发：

```bash
ssh -A user@jump-host
```

原理是：远端 `ssh-agent` 把签名请求转回本机执行，**私钥本身不会传过去**。风险是：远端机器上拿到你 agent 套接字权限的人，可以在**你连接期间**借用你的身份访问你能访问的主机。因此：

- 只在信任的机器上开 `-A`；
- 不要在共享服务器上开；
- 更稳妥的替代：在远端直接放一把独立的、受限的密钥，用完即删。

### 6.4 公钥指纹与校验

拿到公钥后先看指纹，确认与服务器上记录的一致：

```bash
# 本地公钥指纹
ssh-keygen -lf ~/.ssh/id_ed25519.pub
# 256 SHA256:0Zq3rT... dev@example.com (ED25519)

# 某主机的主机密钥指纹（对比 known_hosts 里的记录）
ssh-keygen -lf ~/.ssh/known_hosts

# 直接扫描远端主机密钥（不写入 known_hosts）
ssh-keyscan -t ed25519 github.com
```

`ssh-keyscan` 的输出可以与官方公布的主机指纹比对，用来判断是否遭遇中间人。各平台公布的主机公钥指纹**以官方文档为准**，不要轻信第三方帖子里的哈希值。

### 6.5 仓库级 Deploy Key

GitHub / GitLab 都支持给**单个仓库**配置 Deploy Key（部署密钥）：

- 路径大致是「仓库 → Settings → Deploy keys → Add deploy key」；
- 默认**只读**（Read only），需要写权限时要显式勾选（GitHub 上同一把公钥不能同时用于多个仓库的可写部署密钥）；
- 适合 CI/CD Runner、定时任务等「机器身份」场景，不适合个人开发（个人用账号级 SSH Keys 更方便）。

一个常见的坑：把同一把公钥既加到账号 SSH Keys 又加到某仓库 Deploy Key，GitHub 会拒绝或产生歧义，报 `key is already in use`。此时为 CI 单独生成一把密钥。

### 6.6 自建 Git 服务器（Gitblit / Gitea / GitLab）的差异

- **Gitblit**：登录后【头像】→【用户中心】→【SSH Keys】→ 粘贴公钥 →【添加】（原笔记记录的路径）。
- **Gitea / GitLab**：一般在「用户设置 → SSH Keys / SSH 密钥」。
- **裸仓库 + 系统用户**：把公钥追加到服务器上对应系统用户的 `~/.ssh/authorized_keys`，必要时用 `command=`、`no-port-forwarding` 等选项限制权限。

自建服务器还要注意：

- 服务器 SSH 端口不是 22 时，URL 写成 `ssh://git@host:2222/path/repo.git`（注意此时用斜杠语法，不是 `git@host:path` 的冒号简写）；
- 服务器的 `~/.ssh/authorized_keys` 权限必须是 600，`~/.ssh` 是 700，仓库目录属主正确，否则日志里会出现 `Authentication refused: bad ownership or modes`；
- 主机密钥变了（重装系统）会触发 `REMOTE HOST IDENTIFICATION HAS CHANGED`，处理方式同前文 `ssh-keygen -R`。

### 6.7 一台机器多把密钥的组织方式

建议的目录约定：

```text
~/.ssh/
├── config                 # 主机与密钥的映射
├── id_ed25519             # 个人默认密钥（私钥，600）
├── id_ed25519.pub
├── work_ed25519           # 公司密钥
├── work_ed25519.pub
├── known_hosts            # 已信任的主机指纹
└── authorized_keys        # 仅服务器侧使用
```

`config` 里按主机分组，配合 `IdentitiesOnly yes` 避免 agent 里密钥过多导致 `Too many authentication failures`。定期清理不再使用的密钥，并在各平台删掉对应的公钥记录——**吊销公钥是撤销访问权的唯一手段**，删除本地私钥文件并不会让服务器侧失效。

## 七、小结

- SSH 认证靠的是**密钥对**：私钥留本机（权限 600，绝不外泄），公钥交服务器。
- 现代默认推荐 `ssh-keygen -t ed25519 -C "your-email"`；`ssh-keygen -t rsa -C "username"` 是老写法，在部分平台上会因 SHA-1 签名被拒。
- 生成后 `.ssh` 下会有 `id_xxx`（私钥）与 `id_xxx.pub`（公钥）两个文件，复制**公钥全文**贴到平台的 SSH Keys 设置里。
- `ssh -T git@github.com` 首次会问是否信任主机指纹，输入 `yes`；看到 `Hi xxx! You've successfully authenticated` 就是成功。
- `known_hosts` 记录主机指纹，变更时会拒绝连接；用 `ssh-keygen -R <host>` 精准清理，不要整体删除。
- 排错三件套：`ssh -vT`（看握手细节）、`ssh-add -l`（看 agent）、`~/.ssh/config`（多密钥与别名）。
- 各类平台支持的算法、菜单位置会随版本变化，**遇到与本文不一致时以具体平台和版本为准**。

```mermaid
mindmap
  root((SSH Key<br/>知识地图))
    密钥
      私钥 600 绝不外泄
      公钥交服务器
      现代首选 ed25519
      旧 RSA 可能被拒
    配置
      ssh-keygen 生成
      贴公钥到账号级 SSH Keys
      known_hosts 记主机指纹
      config 管多账号
    验证
      ssh -T git@github.com
      首次确认指纹输入 yes
      看到 Hi xxx 即成功
      不提供 shell 是正常的
    排错
      ssh -vT 看握手
      ssh-add -l 看 agent
      ssh-keygen -R 清主机
      权限过宽会被拒
    安全
      私钥泄露先删服务器公钥
      吊销公钥是唯一撤销手段
      不共用同一把密钥
      agent 转发只在信任机器开
```

图解说明：

- 五个分支按使用顺序排列：**生成 → 配置 → 验证 → 排错 → 安全**，排错与安全是最后才会用到的。
- 排错三件套（`-vT` / `ssh-add -l` / `~/.ssh/config`）覆盖了绝大多数失败场景。
- 安全分支里最反直觉的一条：**撤销访问权靠删服务器上的公钥**，删本地私钥文件毫无作用。

## 相关笔记

- [git clone 失败](git-clone-failure.md)
- [git 删除文件](git-delete-file.md)
- [git 环境安装(linux)](git-install-linux.md)
- [git使用教程](git-tutorial.md)
- [git工作常用命令](git-work-commands.md)
