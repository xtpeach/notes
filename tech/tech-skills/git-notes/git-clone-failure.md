---
title: Git Clone 失败
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# Git Clone 失败

> **一句话**：clone 失败只可能卡在四类环节——**连不上**（网络/DNS/代理）、**认证不过**（凭据/SSH Key/权限）、**传不完**（传输中断/仓库太大）、**检出不了**（磁盘/路径长度/文件名）；先用 `git ls-remote` 区分前半段与后半段，再对症下药。

## 零、先看图：clone 的五个阶段与故障落点

### 0.1 五个阶段时序

```mermaid
sequenceDiagram
    participant C as 客户端 git
    participant N as 网络/代理
    participant S as 远端服务端
    Note over C,S: 阶段 1 连接与握手
    C->>N: 建立 TCP/TLS 连接（443 或 22）
    N->>S: 转发
    S-->>C: 能力协商（capabilities）
    Note over C,S: 阶段 2 读取引用
    C->>S: 请求 refs 列表
    S-->>C: 分支/标签/HEAD
    Note over C,S: 阶段 3 对象协商
    C->>S: want/have：我缺哪些 commit/tree/blob
    Note over C,S: 阶段 4 传输 packfile
    S-->>C: packfile 二进制流（边收边解压建索引）
    Note over C,S: 阶段 5 检出 checkout
    C->>C: 把默认分支写成工作区文件
```

图解说明：

- 阶段 1~2 只涉及"连接 + 认证 + 读引用"，数据量极小；`git ls-remote` 恰好只做完这两步，所以它是完美的"半程测试"。
- 阶段 4 是**数据量最大、最容易中断**的一步，`RPC failed` / `curl 56` / `the remote end hung up unexpectedly` 这一类报错基本都落在这一步。
- 阶段 5 不走网络，失败原因完全是**本地环境**：磁盘满、inode 耗尽、路径超过 260 字符、Windows 非法文件名、大小写冲突。
- 排查顺序应与阶段顺序一致：**先确认能不能连上并读到 refs（阶段 1~2），再解决传输（阶段 4），最后看本地（阶段 5）**。跳步排查是大多数"clone 失败"帖子越试越乱的原因。

### 0.2 报错落在哪个阶段

```text
阶段 1 连接       →  Could not resolve host / Connection timed out
                    gnutls_handshake() failed / SSL certificate problem
阶段 2 认证与引用 →  fatal: Authentication failed
                    fatal: repository '...' not found
                    Permission denied (publickey) / Host key verification failed
阶段 3 协商       →  fatal: dumb http transport does not support shallow capabilities
                    （服务端不支持智能协议/浅克隆）
阶段 4 传输       →  error: RPC failed; curl 56 / curl 18 / curl 92 HTTP/2
                    fatal: the remote end hung up unexpectedly
                    fatal: write error: No space left on device（也可能是阶段 5）
阶段 5 检出       →  error: unable to create file ... : Filename too long
                    fatal: destination path 'x' already exists and is not an empty directory
                    Windows 非法字符 : * ? " < > |
```

图解说明：

- 报错原文里出现 `RPC failed` / `curl` 几乎一定是阶段 4；出现 `Authentication` / `not found` / `publickey` 一定在阶段 2 之前；出现 `unable to create file` 一定是阶段 5。
- `repository not found` 有两种可能：地址拼错，或私有仓库没权限——**平台出于安全考虑对无权限的私有仓库返回"不存在"而不是"无权限"**，所以先怀疑权限。
- 阶段 4 的错误常常表现为"传了一半断"，它与网络质量、代理、HTTP/2、仓库体积都有关，浅克隆是对付它最有效的手段。
- 阶段 5 的错误最容易被忽略，因为此时**网络明明是好的**——很多人因此误判成网络问题，去折腾代理。

### 0.3 排查决策树

```mermaid
flowchart TD
    A[git clone 失败] --> B[先看完整报错原文<br/>fatal / error / warning 要分清]
    B --> C[git ls-remote 目标地址]
    C --> D{ls-remote 成功吗?}
    D -->|失败| E{报错类型?}
    E -->|resolve host / timed out| F[网络与 DNS<br/>ping / nslookup / 检查代理与 VPN]
    E -->|certificate / handshake| G[证书链问题<br/>装 CA 包 / 配置 http.sslCAInfo]
    E -->|Authentication / not found| H[凭据与权限<br/>PAT 或 SSH Key / 确认已授权]
    E -->|publickey| I[ssh -T 验证<br/>ssh-add 加载私钥]
    F --> J[修复后重试 clone]
    G --> J
    H --> J
    I --> J
    D -->|成功| K[网络与认证没问题<br/>问题在传输或检出]
    K --> L{仓库很大或传到一半断?}
    L -->|是| M[git clone --depth 1<br/>需要时再 git fetch --unshallow]
    L -->|HTTP/2 报错| N[git config http.version HTTP/1.1]
    L -->|磁盘不足| O[df -h 与 df -i<br/>清理空间或先浅克隆]
    L -->|检出失败| P[core.longpaths true<br/>检查非法文件名与重名]
    M --> Q[还失败就开 GIT_TRACE_CURL=1 抓日志]
    N --> Q
    O --> Q
    P --> Q
    Q --> R[对照报错表定位根因]
```

图解说明：

- **`git ls-remote` 是整棵树的核心分叉**：它成功就说明网络与认证都通了，把问题范围直接缩到"传输/检出"；它失败就直接指向网络或权限，不必再猜。
- 左侧分支（网络/证书/凭据）都是"环境配置"问题，改完立刻重试即可验证；右侧分支（传输/检出）才是需要变通手段的地方。
- 右侧最有效的两招是**浅克隆**（减少下载量）和**降 HTTP/1.1**（绕开代理对 HTTP/2 的干扰）；`http.postBuffer` 其实主要对 push 有效，对 clone 帮助有限。
- 走到最后的 `GIT_TRACE_CURL=1` 是"证据收集"手段，注意日志里可能含 URL 凭据与 Authorization 头，贴给别人前务必脱敏。

### 0.4 三种"减少下载量"的手段对照

| 手段 | 命令 | 拿到的内容 | 后续如何补全 | 主要代价 |
| --- | --- | --- | --- | --- |
| 完整克隆 | `git clone URL` | 全部历史 + 全部文件 | 无需补全 | 下载量最大，最容易中断 |
| 浅克隆 | `git clone --depth 1 URL` | 最近 1 次提交所需对象 | `git fetch --unshallow` | 历史被截断；`git log` 不全；不能作为别的仓库的 clone 源；merge base 可能算错 |
| 单分支浅克隆 | `git clone --depth 1 --single-branch --branch X URL` | 指定分支最近 1 次提交 | 同上 | 更省，但连其他分支的引用都没有 |
| 部分克隆 | `git clone --filter=blob:none URL` | commit + tree，不含文件内容 | 按需自动拉取 blob | 需较新 Git；checkout 时按需下载，网络不稳反而更易断 |

图解说明（读表要点）：

- 浅克隆不是"加速开关"，而是**改变仓库形态**：它写了一个 `.git/shallow` 文件标记历史被截断，`--unshallow` 只能对浅克隆仓库执行（对完整仓库会 `fatal: --unshallow on a complete repository does not make sense`）。
- 部分克隆（partial clone）比浅克隆更"聪明"：它保留完整提交图，只是把文件内容推迟到用的时候再拉，适合超大仓库的日常开发。
- 需要 `git describe`、完整合并、打发布标签、统计代码变更的 CI 流水线，**不要用浅克隆**。
- 实践建议：日常先用 `--depth 1` 快速验证环境，确认要长期参与再 `git fetch --unshallow` 补全。

## 一、背景：clone 到底做了什么

`git clone` 是我们接触一个项目时最先执行的命令，也是最容易因为网络、仓库体积、权限配置而失败的一步。要排查失败，先要理解它内部做的事：

1. **协商（handshake）**：与远端建立连接（HTTP/HTTPS 或 SSH），交换能力（capabilities）。
2. **获取引用列表**：远端把所有分支、标签（refs）发给客户端。
3. **协商需要哪些对象**：客户端根据 refs 计算出“我缺哪些 commit / tree / blob”（`want` / `have` 协商）。
4. **传输 packfile**：远端把对象打包（`packfile`）成二进制流传输，客户端边收边解压、边建索引。
5. **检出（checkout）**：把默认分支（HEAD 指向的分支）的工作区文件写出来。

上面五步中，任何一步出问题都会报错。不同报错信息对应不同阶段，这是排查的起点：**先看清报错原文，再决定用哪一招**，而不是盲目地“加大缓冲区”。

本文记录两个最常用的“急救手段”，并补充完整的排查清单。

---

## 二、方法 1：增大 Git 的 HTTP 缓冲区

### 2.1 命令

```bash
# 把 HTTP POST 使用的缓冲区调大到约 500 MB
git config --global http.postBuffer 524288000

# 确认配置已写入（会列出当前生效的所有配置）
git config --list
```

如果只想看这一项：

```bash
git config --global --get http.postBuffer
# 输出示例：524288000
```

如果想顺便看每条配置到底来自哪个配置文件（全局 / 系统 / 仓库）：

```bash
git config --list --show-origin
# 输出示例：
# file:C:/Users/me/.gitconfig   http.postbuffer=524288000
# file:.git/config              remote.origin.url=https://...
```

### 2.2 原理

`http.postBuffer` 指定 Git 通过 HTTP(S) **POST** 请求体发送数据时使用的缓冲区大小（单位：字节），默认值在多数版本中是 1 MiB（`1048576`）。历史上很多“`error: RPC failed; curl 56` / `RPC failed; curl 18` / `the remote end hung up unexpectedly`”类报错，都被归因于这个缓冲区太小，导致一次请求体发不出去或中途被断开，于是把缓冲区调大成了流传很广的偏方。

需要说明的事实（**以具体版本为准**）：

- 这个参数主要影响 **push**（客户端向远端 POST 数据）；`clone` / `fetch` 的数据流是 **GET 下行**，并不走这个缓冲区，所以对 clone 失败帮助有限。
- 现代 Git（智能 HTTP 协议）在 push 时会做分块与流式传输，过大的 `postBuffer` 并不总是有效，甚至可能让单次请求更容易超时。
- 但它没有副作用风险，仍值得在“报错里明确出现 RPC failed / curl 错误”时一试；如果无效，应立刻转向下面的浅克隆和网络诊断，而不是继续把数值往上调。

### 2.3 撤销

```bash
# 删除该全局配置，恢复默认
git config --global --unset http.postBuffer
```

---

## 三、方法 2：浅层克隆（shallow clone）

### 3.1 命令

```bash
# 只取最近 1 个提交；target.git 为目标地址
git clone http://github.com/target.git --depth 1

cd target

# 需要完整历史时，再把浅克隆“补全”为完整仓库
git fetch --unshallow
```

说明：

- 原文示例里用的是 `http://`。实际上现在主流托管平台（GitHub、GitLab、Gitee 等）已不再接受明文 HTTP，会重定向到 HTTPS，**建议直接写 `https://`**。
- `--depth 1` 表示只下载最近 1 次提交所必需的对象（commit + 相关的 tree/blob），仓库体积能小一到两个数量级。
- `--depth <n>` 是“深度”，`n` 越大拿到的历史越多。`--depth 1` 最省。
- 常用搭配：
  ```bash
  # 只要某个分支（进一步减少下载量）
  git clone --depth 1 --branch release-1.0 https://host/group/target.git

  # 只克隆单一分支，不抓取其他分支的引用
  git clone --depth 1 --single-branch https://host/group/target.git
  ```
- `git fetch --unshallow` 只能作用于**浅克隆**仓库（存在 `.git/shallow` 文件），它会把剩余的完整历史全部补下来，等价于一次完整的 fetch。对非浅克隆执行会报错（`fatal: --unshallow on a complete repository does not make sense`）。
- 补全历史不需要强依赖 `--unshallow`，也可以用 `git fetch --depth=<更大的数>` 逐步加深。

### 3.2 浅克隆的代价

- 浅克隆的仓库是“不完整”的：历史被截断，`git log` 只能看到有限提交，**不能作为另一个仓库的 `git clone` 源**，也不能把提交推送回某些受策略限制的服务器。
- 合并（merge）时可能因为缺少共同祖先而无法正确计算 merge base，产生意外的冲突或报错。
- 如果 CI 流水线依赖完整历史（例如版本号推导、变更日志、代码统计），浅克隆会带来麻烦。
- 因此推荐做法：**日常开发先用 `--depth 1` 快速把代码拿下来验证环境**，确认要长期参与后再 `git fetch --unshallow` 补全。

### 3.3 更进一步：部分克隆（partial clone）

对超大仓库，除了浅克隆还可以用“部分克隆”，只按需下载目录树（需要 Git 2.19 及以上，**以具体版本为准**）：

```bash
# 不下载任何文件内容（blob），只拿 commit 和 tree
git clone --filter=blob:none https://host/group/big-repo.git

# 配合稀疏检出，只签出关心的目录
git clone --filter=blob:none --sparse https://host/group/big-repo.git
cd big-repo
git sparse-checkout set src/main/java
```

部分克隆在首次 checkout 时会按需拉取 blob，网络不稳定时反而更容易断，需要权衡。

---

## 四、典型报错与对症处理

下面按“报错原文 → 原因 → 处理”整理，**先确认自己看到的确实是这一条**。

### 4.1 网络 / DNS / 代理类

| 报错片段 | 常见原因 | 处理 |
| --- | --- | --- |
| `Could not resolve host: github.com` | DNS 不通 / 无网络 | `ping`、`nslookup` 验证；检查网络、VPN、`/etc/resolv.conf` |
| `Failed to connect to ... port 443: Connection timed out` | 出口被拦、需要代理 | 检查是否需要代理，见下方代理配置 |
| `gnutls_handshake() failed` / `SSL certificate problem: unable to get local issuer certificate` | 证书链不完整、企业自签证书 | 安装 CA 证书包；必要时配置 `http.sslCAInfo` |

代理配置：

```bash
# 查看当前是否已有代理环境变量
env | grep -i proxy

# 为 Git 单独设置代理（示例端口以实际为准）
git config --global http.proxy  http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

# 某些域名不走代理
git config --global http.noProxy "localhost,127.0.0.1,internal.corp"

# 取消
git config --global --unset http.proxy
git config --global --unset https.proxy
```

### 4.2 HTTP/2 与传输中断类

```text
error: RPC failed; curl 92 HTTP/2 stream 0 was not closed cleanly: PROTOCOL_ERROR
fatal: the remote end hung up unexpectedly
```

这类报错在部分网络环境（尤其中间有代理/网关）下与 HTTP/2 有关，可降级为 HTTP/1.1 试一次：

```bash
# 仅对当前仓库
git config http.version HTTP/1.1
# 或全局
git config --global http.version HTTP/1.1
```

其余可试项（按成本从低到高）：

```bash
# 降低压缩级别，减少单次传输数据量（0 关闭压缩，-1 按 zlib 默认）
git config --global core.compression 0

# 降低服务端/客户端打包线程与内存占用
git config --global pack.threads 1
```

### 4.3 认证与权限类

| 报错片段 | 常见原因 | 处理 |
| --- | --- | --- |
| `fatal: Authentication failed for 'https://...'` | 用户名密码错误；平台已禁用密码认证 | 改用 PAT（Personal Access Token）或 SSH；确认凭据助手里没有过期缓存 |
| `fatal: repository '...' not found` | 地址拼错 / 私有仓库无权限 / 路径大小写错 | 核对 URL；确认账号已被授权；注意 GitHub 组织名与仓库名大小写 |
| `Permission denied (publickey)` | SSH 公钥未注册 / 私钥未被 agent 加载 | `ssh -T git@host` 验证；`ssh-add ~/.ssh/id_ed25519`；在平台添加 `id_*.pub` |
| `Host key verification failed` | 首次连接未确认指纹 | 核对指纹后 `ssh-keyscan -t rsa host >> ~/.ssh/known_hosts` |

HTTPS 凭据缓存：

```bash
# 查看当前凭据助手
git config --get credential.helper

# Windows 上常见为 manager-core；Linux 常见为 store（明文，注意安全）
git config --global credential.helper store
```

注意：`credential.helper store` 会把凭据**明文**写入 `~/.git-credentials`，不要在共享机器上使用。

### 4.4 本地环境类

```text
fatal: destination path 'target' already exists and is not an empty directory
```

目标目录已存在且非空：换目录名，或手动清空，或加 `--separate-git-dir` / 直接指定目录名。

```text
error: unable to create file ... : Filename too long
```

Windows 路径长度限制（260 字符）：

```bash
git config --global core.longpaths true
```

（还需要系统本身已启用长路径支持，**以具体系统版本为准**。）

```text
fatal: write error: No space left on device
```

磁盘空间不足或 inode 耗尽：

```bash
df -h          # 看空间
df -i          # 看 inode
```

也可以先浅克隆，再用 `git fetch --unshallow` 分批补。

### 4.5 大文件与 Git LFS

如果仓库用了 LFS，未安装 LFS 插件时 clone 会失败或文件变成指针文本：

```bash
# 安装 LFS 客户端后
git lfs install

# 网络很差时可先跳过 LFS 文件内容
GIT_LFS_SKIP_SMUDGE=1 git clone https://host/group/target.git
cd target
git lfs pull
```

### 4.6 服务端能力类

```text
fatal: dumb http transport does not support shallow capabilities
```

远端只提供“哑协议”（静态 HTTP 暴露 `.git` 目录），不支持浅克隆与智能协议。这种情况只能改用 SSH / Git 协议，或让服务端开启 `git-http-backend`（Smart HTTP）。

---

## 五、诊断手段

### 5.1 打开跟踪输出

```bash
# 最基础：看 Git 自身的调用链
GIT_TRACE=1 git clone https://host/group/target.git

# HTTP(S) 层细节（Git 2.9+ 推荐用 GIT_TRACE_CURL）
GIT_TRACE_CURL=1 git clone https://host/group/target.git

# 旧版本可用（等价物）
GIT_CURL_VERBOSE=1 git clone https://host/group/target.git

# 想看协议包内容（会非常啰嗦）
GIT_TRACE_PACKET=1 git clone https://host/group/target.git
```

Windows PowerShell 下写法不同：

```powershell
$env:GIT_TRACE="1"; $env:GIT_TRACE_CURL="1"; git clone https://host/group/target.git
```

注意：**跟踪输出可能包含 URL 中的凭据、Authorization 头等敏感信息**，贴日志给别人前务必脱敏。

### 5.2 分步定位

```bash
# 1. 能不能连上（网络）
ping github.com
curl -I https://github.com

# 2. 认证是否正确（只看能否列出 refs，不下载对象）
git ls-remote https://host/group/target.git

# 3. 远端到底有什么、默认分支是什么
GIT_TRACE=1 git ls-remote --symref https://host/group/target.git HEAD
```

`git ls-remote` 是很好的“半程”测试：它完成了连接 + 认证 + 读取引用，但不传输 packfile，因此**能连上但 clone 失败**时，用它可以把问题范围缩小到“传输阶段”。

### 5.3 排查顺序建议

1. 看清完整报错（`fatal:` / `error:` / `warning:` 各自含义不同）。
2. `git ls-remote` 验证网络 + 权限。
3. 网络问题 → 代理 / DNS / 证书；权限问题 → 凭据 / SSH Key。
4. 传一半断 → 浅克隆 `--depth 1`，或降 HTTP/1.1、降压缩。
5. 传完但检出失败 → 路径长度、磁盘空间、文件名非法字符（Windows 下不能有 `:` `*` `?` 等）。
6. 仍然失败 → `GIT_TRACE_CURL=1` 抓日志，对照上面表格。

---

## 六、常见问题与注意事项

1. **不要把 `http.postBuffer` 当万灵药**。它只影响 HTTP POST（push），对 clone 基本无效，而且把值设成几百 MB 可能在某些服务器上引发超时。设了没用就撤回。
2. **`--depth 1` 不是“加速开关”，而是“改变仓库形态”**。用它是为了绕过“下载量过大导致中断”，用完记得按需 `--unshallow`。
3. **`--unshallow` 不可逆且会再次下载大量数据**。执行前先确认网络和磁盘。
4. **不要用 `--depth` 去克隆要做 `git describe` / 完整合并 / 打发布标签的仓库**。
5. **谨慎关闭证书校验**（`http.sslVerify=false`）。它会让中间人攻击成为可能，只应在隔离环境临时验证，且验证完立刻恢复。
6. **私有仓库“not found”常常是权限问题而不是地址问题**。平台出于安全考虑，对无权限的私有仓库会返回“不存在”而不是“无权限”。
7. **Windows 特有坑**：路径长度、非法文件名、大小写不敏感导致的冲突（`a.txt` 与 `A.txt` 不能共存）。
8. **公司网络 / VPN 切换后**容易出现“昨天还好好的，今天 clone 不动”，先怀疑代理与证书。
9. **`git config` 的作用域**：不带参数写仓库级（`.git/config`），`--global` 写用户级，`--system` 写系统级。排查时用 `git config --list --show-origin` 确认是谁改的。
10. **版本差异**：部分参数（`--filter`、`GIT_TRACE_CURL`、`git switch` 等）需要较新的 Git；先 `git --version`，**以具体版本为准**。

---

## 七、小结

`git clone` 失败的原因可以归为四类：**网络不通、认证不过、传输中断、本地环境不满足**。

- 快速止血两招：**加大 `http.postBuffer`**（主要对 push 有效，clone 场景作用有限）与**浅克隆 `--depth 1`，之后 `git fetch --unshallow` 补全**（对大仓库最有效）。
- 精准定位靠 **`git ls-remote` + `GIT_TRACE_CURL`**，先分清是“连不上”还是“传不完”。
- 代理、证书、凭据、磁盘、路径长度是五大高频根因，按报错原文对症处理即可。
- 一切参数与行为都与 Git 版本相关，**以具体版本为准**，不要照抄旧博客里的“偏方”。

## 相关笔记

- [git 删除文件](git-delete-file.md)
- [git 环境安装(linux)](git-install-linux.md)
- [git使用教程](git-tutorial.md)
- [git工作常用命令](git-work-commands.md)
- [git常用命令](git-common-commands.md)
