---
title: windows<svn 安装启动>
notebook: 专业技能
section: SVN
source: OneNote 本地全文索引导出
---

# windows<svn 安装启动>

在 Windows 上搭建一套能用的 Subversion（SVN）版本控制环境，最省事的组合是：**TortoiseSVN 客户端**（提供资源管理器右键菜单与图形界面）+ **Subversion 自带的 svnserve 服务端**（以独立进程方式提供 `svn://` 协议访问）。本篇记录的就是这条最基础的路径：下载安装 → 确认版本 → 创建版本库 → 配置认证 → 启动服务。

需要先说明：Subversion 的 Windows 发行版由多个组件构成，TortoiseSVN 安装包默认只装**客户端**（TortoiseProc + 资源管理器外壳 + 命令行 `svn.exe`），**不含 svnserve 服务端**。要使用 `svnserve` 必须安装 Apache Subversion 官方的 Windows 安装包（或把其中的 `svnserve.exe` 所在目录加入 PATH）。具体某个版本是否随包附带 `svnserve.exe`，以具体版本与安装选项为准。

## 一、背景：SVN 的两种服务端形态

在动手之前，先弄清楚 SVN 的两种典型服务端部署方式，这决定了后面所有步骤：

1. **svnserve（轻量级）**：Subversion 自带的独立服务端进程，使用 `svn://` 或 `svn+ssh://` 协议。配置简单、只依赖一个可执行文件，适合个人、小团队、内网场景。认证与权限由版本库 `conf/` 目录下的文本文件控制。
2. **Apache + mod_dav_svn**：把 SVN 挂到 Apache HTTP Server 上，使用 `http://` 或 `https://` 协议。可以复用 Apache 的认证、SSL、访问日志、与 LDAP/AD 集成等能力，适合需要走公网或需要统一认证的中大型团队。配置复杂度明显更高。

本笔记走的是第一种（svnserve）。

## 二、步骤 1：下载 Subversion Windows 安装文件

- **TortoiseSVN**（客户端，含右键菜单、图标覆盖）：从其官网的 Download 页面选择与操作系统位数匹配的安装包（32 位 / 64 位），注意与系统版本对应。
- **Apache Subversion 命令行/服务端**：官方的 Windows 安装包（由社区打包维护）提供 `svn.exe`、`svnadmin.exe`、`svnserve.exe` 等命令行工具。

安装时注意：

- TortoiseSVN 安装向导里有一项「command line client tools」（命令行客户端工具），建议勾选，否则 `svn.exe` 不会安装到 `C:\Program Files\TortoiseSVN\bin\`。
- 安装完成后通常需要重启资源管理器（explorer.exe）或重新登录系统，右键菜单才会出现。

## 三、步骤 2：按照步骤安装 Subversion Windows

一路「Next」即可，值得留意的地方：

- **安装路径**：默认在 `C:\Program Files\TortoiseSVN\`（客户端）与 `C:\Program Files\Subversion\`（命令行/服务端）。建议不要放在含空格或中文的路径下，可以减少后续脚本与配置中的转义麻烦。
- **组件选择**：确保包含命令行工具与（如果该包提供）服务端工具。
- **右键菜单语言**：可在安装时选择简体中文界面。

## 四、步骤 3：查看 Subversion 版本信息

安装完成后验证一下是否可用。原笔记给出的命令是：

```bash
svnserve --version
```

（原笔记里写成了 `svnserve  - -version`，即在两个连字符中间误插了空格；正确写法是连续的 `--version`。）

正常输出会包含版本号、支持的仓库后端（repository backends）以及可用的模块列表，形如：

```text
svnserve, version 1.14.x (rXXXXXXX)
   compiled ...

Copyright (C) 2021 The Apache Software Foundation.
This is free software; see the LICENSE for copying and redistribution.
There is NO WARRANTY; to the extent permitted by law.

The following repository back-ends are available:
* fs_fs : Module for working with a plain filesystem (FSFS) repository.
* fs_x : Module for working with an experimental (FSX) repository.
```

顺便也可以确认客户端命令可用：

```bash
svn --version
svnadmin --version
```

如果提示「不是内部或外部命令」，说明该目录没进 PATH，需要手动把 `bin` 目录加入系统环境变量 `Path`，或用绝对路径调用。

## 五、步骤 4：创建版本库

### 5.1 建目录

在磁盘根目录下创建**英文名称**文件夹（建议为 `SVNProjectDemo\repository`），例如：

```text
E:\SVNProjectDemo\repository
```

之所以强调英文名称，是因为早期版本或某些工具在处理非 ASCII 路径时可能出现编码问题；即便现代版本对 UTF-8 支持较好，用英文路径也能省掉一类排查成本。

### 5.2 创建版本库

点击进入 `repository` 文件夹，右键 → **Create repository here**（在此创建版本库）。

也可以用命令行完成同样的事：

```bash
# 在 E:\SVNProjectDemo 下执行，创建 repository 目录并初始化
svnadmin create E:\SVNProjectDemo\repository
```

### 5.3 目录结构

创建完成后，会发现多出如下目录和文件：

```text
repository/
├── conf/        # 配置文件：svnserve.conf、passwd、authz
├── db/          # 版本库数据（FSFS 存储后端）
├── hooks/       # 钩子脚本（pre-commit、post-commit 等）
├── locks/       # 锁管理
└── format       # 版本库格式版本号
└── README.txt
```

各部分的作用：

- `conf/`：服务端运行配置，`svnserve.conf` 是总入口，`passwd` 存用户名密码，`authz` 存路径级权限。
- `db/`：真正存放版本历史的地方。FSFS 后端把每次提交的增量存成一个独立的修订文件（revisions），不依赖 Berkeley DB，也是现代 SVN 的默认选择。
- `hooks/`：在提交前后触发自定义脚本的机制，例如 `pre-commit` 可用于强制提交日志、检查文件名；`post-commit` 常用于触发 CI、发送通知。Windows 下对应 `.bat` 文件。
- `locks/`：维护版本库级别的锁信息。
- `format`：一个纯文本数字，标识版本库格式版本，决定 `db/` 中文件的组织方式。

### 5.4 配置 svnserve.conf

打开 `conf` 文件夹下的 `svnserve.conf`，做两处关键修改：

1. 把 `auth-access = write` 的注释 `#` 和空格取消，代表是可以写（否则匿名用户即使被允许访问也只读）。
2. 把 `password-db = passwd` 的注释 `#` 和空格取消，代表是需要使用密码。

一个可用的最小配置大致如下：

```ini
[general]
# 匿名访问权限：none（禁止）、read（只读）、write（读写）
anon-access = none
# 已认证用户的访问权限
auth-access = write
# 用户名密码文件（相对 conf 目录）
password-db = passwd
# 路径级权限文件（需要更细粒度控制时启用）
authz-db = authz
# 版本库对外显示的名称（可选）
realm = SVNDemo
```

**极其重要的细节**：`svnserve.conf` 是 INI 风格，**行首不能有空格**。TortoiseSVN 与 svnserve 在解析时要求 `key = value` 顶格书写；如果把 `#` 去掉但保留了前面的空格，会导致该配置项被忽略，服务端会静默按默认值处理（表现为「配了权限却没生效」）。这是 SVN 新手最常见的坑之一。

### 5.5 配置 passwd

`conf/passwd` 中维护用户名密码：

```ini
[users]
alice = alice123
bob   = bob456
```

密码是明文存储的，因此：

- 不要使用个人常用密码，更不要复用其他系统的密码。
- `passwd` 文件的权限应限制为只有服务端运行账户可读。
- 对安全性有要求时，应改用 Apache + HTTPS，或把 svnserve 置于 SSH 隧道（`svn+ssh://`）之后。

### 5.6 配置 authz（可选但推荐）

`conf/authz` 用于按路径、按用户/组控制权限：

```ini
[groups]
dev = alice, bob

[/]                 # 版本库根路径
@dev = rw           # dev 组可读写
* =                 # 其他所有用户无权限（* 表示所有用户）

[/trunk]
@dev = rw
* = r               # 其他人只读

[/branches/secret]
@dev = rw
* =
```

注意：`authz-db` 必须在 `svnserve.conf` 中启用才会生效；`authz` 中路径写法与大小写敏感性、别名（alias）行为在不同版本间有细微差异，以具体版本为准。

## 六、步骤 5：启动服务

```bash
svnserve -d -r E:\SVNProjectDemo\repository
```

参数含义：

- `-d`（`--daemon`）：以守护进程（后台服务）方式运行。
- `-r`（`--root`）：指定版本库的**根目录**。客户端访问 `svn://localhost/` 时，实际指向的就是这个目录。

我们的服务器程序就已经启动了。注意几点：

- **此窗口在使用过程中不能关闭**，关闭即服务终止。
- **每次使用都需要打开**，因此实际工作里通常会把它做成 Windows 服务（见下）。
- 启动后没有明显的输出，用任务管理器或 `netstat -ano | findstr 3690` 可以确认端口已被监听（svnserve 默认端口是 3690）。

### 6.1 常用启动参数

```bash
# 指定监听端口（默认 3690）
svnserve -d -r E:\SVNProjectDemo\repository --listen-port=3690

# 只监听指定地址（多网卡时有用）
svnserve -d -r E:\SVNProjectDemo\repository --listen-address=0.0.0.0

# 指定线程池大小（并发高时调整）
svnserve -d -r E:\SVNProjectDemo\repository --threads=16

# 前台运行并输出访问日志（排查问题时使用）
svnserve -d -r E:\SVNProjectDemo\repository --foreground
```

### 6.2 `-r` 参数与 URL 的关系

`-r` 决定 URL 的「根」指向哪里，这是最容易配错的地方：

| `-r` 的值 | 客户端 URL | 实际版本库 |
| --- | --- | --- |
| `E:\SVNProjectDemo\repository` | `svn://localhost/` | repository 本身 |
| `E:\SVNProjectDemo` | `svn://localhost/repository` | 父目录下的 repository |

如果 `-r` 指向了**父目录**，那么父目录下所有子目录都会被当作潜在版本库暴露出来，安全性与可控性都更差。建议按需选择，通常只暴露单个版本库。

### 6.3 客户端验证

服务端起来之后，用命令行做一次端到端验证：

```bash
# 查看版本库信息；首次连接会提示保存服务器证书/认证信息
svn info svn://localhost/

# 检出（checkout）到工作副本
svn checkout svn://localhost/ E:\work\demo
```

预期输出（`svn info`）会包含路径、URL、版本库根、修订号、节点类型等字段；若配置正确，`svn checkout` 会列出被检出的文件（新建的版本库通常是空的，只提示 `Checked out revision 0.`）。

### 6.4 做成 Windows 服务（避免每次手动开窗口）

窗口不能关、每次都要开，这个体验显然不适合日常使用。可以把它注册成开机自启的服务。不同工具的做法不同：

**方式 A：使用 `sc create` 直接注册 svnserve**（Windows 自带，无需额外工具）

```bash
# 注意：binPath 中 exe 路径要带引号，且必须包含完整参数
sc create SvnServe binPath= "\"C:\Program Files\Subversion\bin\svnserve.exe\" --service -r E:\SVNProjectDemo\repository" start= auto depend= Tcpip

# 启动 / 停止 / 查询
sc start SvnServe
sc query SvnServe
sc stop SvnServe

# 删除服务
sc delete SvnServe
```

说明：部分 Subversion Windows 发行包中的 `svnserve.exe` 不带 `--service` 选项，此时该方式不可用，需改用方式 B；是否支持以具体版本为准。

**方式 B：使用 NSSM、srvany 之类的服务包装工具**

NSSM 可以把任意可执行文件包装成服务：

```bash
nssm install SvnServe "C:\Program Files\Subversion\bin\svnserve.exe"
nssm set SvnServe AppParameters "-d -r E:\SVNProjectDemo\repository"
nssm set SvnServe AppDirectory "C:\Program Files\Subversion\bin"
nssm set SvnServe Start SERVICE_AUTO_START
nssm start SvnServe
```

**方式 C：使用 VisualSVN Server**

如果只是想要「装完就能用」，VisualSVN Server 是 Windows 上的集成方案：安装包内置 Apache + Subversion，提供图形化的版本库管理、用户管理、权限配置，服务自动注册。代价是资源占用更高、配置自由度略低，但对不想碰配置文件的场景非常合适。

## 七、常见问题与注意事项

**1. 命令行报「svnserve 不是内部或外部命令」**

`svnserve.exe` 不在 PATH 里。检查 TortoiseSVN 安装时是否勾选了命令行工具，或是否单独安装了 Subversion 命令行/服务端包；也可以直接用绝对路径调用。

**2. 客户端连不上（`Unable to connect to a repository at URL`）**

按顺序排查：

- 服务是否真的在跑（窗口有没有被关掉）。
- 端口是否被占用或被防火墙拦截：`netstat -ano | findstr 3690`；Windows 防火墙需放行 `svnserve.exe` 或 TCP 3690。
- URL 是否与 `-r` 的设定匹配（参见 6.2 的对照表）。
- 路径是否含中文或空格导致解析异常。

**3. 提示「No authorization failed」或认证通过但无法提交**

- `svnserve.conf` 中 `auth-access` 没生效：检查是否行首有空格（见 5.4）。
- `passwd` 中用户名/密码写错，或 `password-db` 未启用。
- 启用了 `authz-db` 但 `authz` 中路径或用户名拼写不对；注意 `authz` 里的用户名必须与 `passwd` 中完全一致。

**4. 提交被拒绝：`Authorization failed` 但只读是允许的**

典型是 `anon-access = read` 而忘记设置 `auth-access = write`，或者用户已在 `authz` 中被限制为 `r`。TortoiseSVN 客户端还会缓存认证信息（右键 → Settings → Saved Data → Authentication data → Clear），清除后再试。

**5. 忘记密码**

`passwd` 是明文，直接重新编辑即可，改完不需要重启 svnserve（配置文件在每次认证时读取）。若出于安全考虑需要更强的保护，应改用 HTTPS 或 SSH 方案。

**6. 版本库目录不要放在同步盘或备份软件实时监控的目录里**

SVN 的 FSFS 后端依赖文件系统的原子重命名与顺序写入保证一致性。把它放在 OneDrive、Dropbox、百度网盘这类实时同步目录，或被杀毒软件频繁扫描的目录，可能造成锁异常或库损坏。也不要手动去改 `db/` 下的文件。

**7. 权限最小化**

- 服务进程尽量不用管理员权限运行。
- `anon-access` 建议设为 `none`，强制登录。
- 备份时对 `repository` 整体做冷备（停服务后复制），或使用 `svnadmin hotcopy` / `svnadmin dump` 做在线备份：

```bash
# 热备份：无需停服务，生成一份一致的副本
svnadmin hotcopy E:\SVNProjectDemo\repository E:\backup\repository-20240101

# 导出为可移植的 dump 文件
svnadmin dump E:\SVNProjectDemo\repository > E:\backup\repo.dump

# 从 dump 恢复
svnadmin load E:\SVNProjectDemo\repository-new < E:\backup\repo.dump

# 校验版本库完整性
svnadmin verify E:\SVNProjectDemo\repository
```

## 八、小结

Windows 上跑起一个 svnserve 版本的 SVN 服务，核心只有五步：**下载安装 → `svnserve --version` 确认 → 创建版本库并配置 `conf/svnserve.conf`、`passwd`、`authz` → 用 `svnserve -d -r <版本库路径>` 启动 → 客户端 `svn checkout` 验证**。真正容易出问题的不是命令本身，而是三处细节：`svnserve.conf` 行首不能有空格、`-r` 决定的 URL 与实际版本库的对应关系、以及匿名/认证权限的组合。日常使用建议把 svnserve 注册成 Windows 服务（或直接用 VisualSVN Server），并记得做 `svnadmin hotcopy` 备份。

## 相关笔记

- 无（本主题暂无其他笔记）
