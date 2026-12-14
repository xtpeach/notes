---
title: 下载离线 rpm包，离线安装yum包
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# 下载离线 rpm包，离线安装yum包

下载离线 rpm 包，离线安装 yum 包。

## 一、背景：为什么需要离线安装

在企业生产环境中，服务器通常部署在内网，出于安全合规（等保、审计、网络隔离）要求往往**无法访问互联网**，甚至连公司内部的 yum 源也可能是隔离的。此时要在这些机器上安装一个软件，主要有两条路：

1. **源码编译安装**：从官网下载 tarball，自行准备 gcc、make、依赖头文件等编译环境。它的优点是版本灵活、参数可裁剪；缺点是编译耗时长（大型软件动辄十几分钟到几十分钟）、需要完整的编译工具链、依赖缺失时排查困难、升级维护成本高。
2. **RPM 包安装**：直接使用 RedHat/CentOS 体系的二进制包格式（RPM，Red Hat Package Manager），配合 yum/dnf 的依赖解析能力，把软件和它的全部依赖一次性装好。安装快、可复现、便于批量部署。

因为源码编译耗时且缺乏编译环境，**生产上离线安装一般优先选择 RPM 包方式**。而 RPM 方式的前提是：我们必须先在**能联网的机器上**把所有需要的 RPM 包（包含传递依赖）完整下载下来，再通过介质（scp、跳板机、堡垒机文件通道、U 盘等）拷贝到内网目标机执行安装。

这里的核心难点只有一个：**依赖的完整性**。RPM 包之间存在依赖关系（Requires），一个软件可能依赖几十个基础库，而这些库本身又依赖别的库。只下载主包，到内网安装时会报 "Failed dependencies"，安装直接失败。因此必须使用能够**递归解析依赖**的下载工具，而不是简单地 `wget` 一个 rpm 链接。

## 二、核心概念

### 2.1 RPM 与 yum 的关系

- **RPM** 是包格式和底层工具（`rpm` 命令）。它负责**安装、查询、校验、卸载**单个包，但**不做依赖解析**：如果某个依赖没装，`rpm -i` 会直接报错退出。
- **yum**（Yellowdog Updater, Modified；新版本中已被 **dnf** 取代）是在 RPM 之上的**包管理器**。它读取仓库（repository）元数据，能自动计算依赖关系、从仓库拉取所需包并调用 rpm 完成安装。

离线场景下，我们**没有仓库可用**，所以策略是：利用联网机器上的 yum 能力把「软件 + 全部依赖」下载成一批本地文件，到内网后绕开 yum 的仓库解析，直接用 `rpm` 批量安装；或者在内网临时搭建一个**本地仓库**（`createrepo` + `file://` 路径），再继续用 yum 安装（这种方式依赖解析更稳，推荐在包数量较多时使用）。

### 2.2 仓库与元数据

yum 仓库的元数据保存在 `repodata/` 目录下，其中最重要的是 `primary.xml.gz`，记录了每个包的**文件名、SHA256、依赖列表（Requires）**。`yumdownloader` 和 `repotrack` 正是依赖这份元数据来判断「还需要下载哪些包」。

所以：**联网机器的 yum 源配置必须与内网目标机的系统版本、架构一致**。CentOS 7 的包不能装到 CentOS 8 上；x86_64 的包不能装到 aarch64 上。如果目标机系统已升级到 dnf 时代（CentOS 8/9、Rocky、AlmaLinux），yum 命令通常只是 dnf 的软链接，`yumdownloader` 对应 `dnf download`，`repotrack` 对应 `dnf download --resolve`（不同版本行为有差异，以具体版本为准）。

### 2.3 两个关键工具：`yumdownloader` 与 `repotrack`

两者都来自 **`yum-utils`** 包（CentOS 8+ 及 RHEL 8+ 中包名可能是 `dnf-utils` 或 `yum-utils`），**必须先安装 yum-utils 才可以正常使用**：

```bash
# 安装 yum-utils（联网机器上执行）
yum install -y yum-utils
# 或者
yum -y install yum-utils
```

- **`yumdownloader`**：按包名从仓库下载 RPM 包。默认**只下载主包**，加 `--resolve` 后会解析并下载它的直接依赖。
- **`repotrack`**：跟踪整个依赖树，下载一个包及其**全部递归依赖**（依赖的依赖也会被下载）。

**两者的区别（这是本笔记最关键的一点）：**

- `yumdownloader` 解决了目标包（如 ansible）自身的依赖包，但**无法解决依赖包的依赖包**（即只解析一层，或按当前已安装状态补齐）；
- `repotrack` 不仅解决了目标包的依赖包，**还解决了依赖包之间的关系**，会把整棵依赖树全部下载下来。

举例：ansible 依赖 python3、sshpass；python3 又依赖 python3-libs、libcrypt 等。用 `yumdownloader --resolve ansible` 下载时，如果联网机器上已经装了 python3，它可能认为依赖已满足而不再下载；但到内网机器上，python3 可能并不存在，于是安装失败。而 `repotrack ansible` 会把整棵树都拉下来，因此在**搭建全新环境**时应当优先使用 `repotrack`。

## 三、详细用法

### 3.1 下载阶段（在能联网的机器上执行）

#### 方式一：`yumdownloader`（轻量，适合依赖基本已满足的同构环境）

```bash
# 解析依赖并下载 ansible 及其依赖到 /tmp 目录
yumdownloader --resolve --destdir=/tmp ansible
```

常用参数说明：

| 参数 | 含义 |
| --- | --- |
| `--resolve` | 下载依赖包（解析依赖并把依赖包一起下载下来） |
| `--destdir=<dir>` | 指定下载目录（不指定时默认下载到当前工作目录） |
| `--downloadonly` | 仅下载不安装（部分版本行为，以具体版本为准） |

> 注意：原笔记中记为 `yumdownloader –resolve`，其中的连接符应为半角 `--resolve`，手写或 OneNote 自动替换容易变成破折号，复制到终端会报未知选项。

#### 方式二：`repotrack`（推荐，完整依赖树）

```bash
# 下载 ansible 及其全部递归依赖到当前目录
repotrack ansible
```

`repotrack` 常用参数：

```bash
# 指定下载目录
repotrack -p /tmp/rpms ansible

# 下载多个包
repotrack -p /tmp/rpms ansible nginx
```

> `repotrack` 默认把包放在**当前目录**，建议先 `cd` 到一个干净目录，或用 `-p/--download-path` 指定目录。不同版本的 `repotrack` 对 `-p` 支持可能不同，以具体版本为准；不支持时用 `cd` 方式最稳妥。

#### 补齐仓库里没有的包：开启完整元数据

如果某些依赖在联网机器上「看起来已满足」而没被下载，可以配合 `yum-utils` 的其他命令补齐，或用：

```bash
# 强制解析所有依赖（即使本机已安装），不同版本参数存在差异，以具体版本为准
yumdownloader --resolve --destdir=/tmp/rpms --alldeps ansible
```

更稳妥的做法是**在 Docker 容器或一台干净的同版本虚拟机上执行下载**，这样已安装包最少，依赖树最接近目标环境：

```bash
# 例：在干净的 CentOS 7 容器里下载
docker run --rm -v /tmp/rpms:/rpms centos:7 \
  bash -c "yum install -y yum-utils && repotrack -p /rpms ansible"
```

#### 确认下载结果

```bash
# 查看下载到的包数量与列表
ls -l /tmp/rpms | head -50
ls /tmp/rpms/*.rpm | wc -l
```

### 3.2 传输阶段

把整个目录打包后传到内网，压缩率和传输效率更好：

```bash
# 联网机器：打包
tar -czvf ansible-rpms.tar.gz /tmp/rpms

# 传到内网目标机（走跳板机/堡垒机时按公司流程）
scp ansible-rpms.tar.gz user@target:/opt/

# 目标机：解包
tar -xzvf /opt/ansible-rpms.tar.gz -C /opt/
```

### 3.3 安装阶段（内网目标机）

#### 方式 A：直接用 rpm 批量安装（笔记中的做法）

```bash
cd /opt/rpms
rpm -ivh *.rpm --force --nodeps
```

参数含义：

- `-i`（install）安装；`-v` 显示详细信息；`-h` 显示进度条（`#` 号）。
- `--force`：强制安装，**忽略包版本冲突**（例如同包新旧版本并存时覆盖）。
- `--nodeps`：**忽略依赖关系**，不做依赖检查。

> **重要风险提示**：`--force --nodeps` 属于「兜底大招」。`--nodeps` 会跳过依赖校验，可能装出**依赖不完整、运行即报错**的软件；`--force` 可能用旧版本覆盖新版本，破坏系统已有组件（例如把 glibc 相关包覆盖坏）。**生产环境应优先用 yum 本地仓库方式**，只有在确认依赖齐全、但 rpm 因包版本重复等小问题报错的场景下，才谨慎使用这两个开关，并提前做好系统快照或备份。

更安全的做法是让 rpm 按顺序安装，或者逐个确认缺失依赖：

```bash
# 先做一次"演习"，不真正安装，看看缺什么
rpm -ivh --test *.rpm

# 按依赖顺序安装：rpm 会在同一个命令行里自动排序依赖
rpm -ivh *.rpm
```

`rpm -ivh *.rpm`（不加 `--nodeps`）在**依赖齐全**时是可以成功的：rpm 会先安装被依赖的包。若报错 `Failed dependencies`，按提示包名补齐即可。

#### 方式 B：把下载的包做成临时本地仓库，用 yum 安装（推荐）

```bash
# 1. 安装 createrepo（它本身也需要离线包，可提前在联网机器上下载）
#    createrepo 属于 yum-utils 的一部分，通常随 yum-utils 一起提供
createrepo /opt/rpms

# 2. 新增一个本地仓库配置
cat > /etc/yum.repos.d/local.repo <<'EOF'
[local-rpms]
name=Local RPM Repository
baseurl=file:///opt/rpms
enabled=1
gpgcheck=0
EOF

# 3. 清理并重建缓存
yum clean all
yum makecache

# 4. 用 yum 安装（自动依赖解析，失败会明确指出缺哪个包）
yum install -y ansible

# 5. 验证
ansible --version
```

方式 B 的优势：yum 仍负责依赖顺序和冲突检查，不会出现 `--nodeps` 带来的「装上了但跑不起来」问题；并且仓库可复用，后续追加包只需重新 `createrepo`。

### 3.4 验证安装

```bash
# 查询包是否安装成功
rpm -qa | grep -i ansible

# 查看包的详细信息（版本、架构、安装时间）
rpm -qi ansible

# 查看包安装了哪些文件
rpm -ql ansible | head -30

# 校验包的依赖是否全部满足（有输出说明有缺失）
rpm -Va | grep -i ansible

# 检查系统是否还有未满足的依赖
rpm -Va --nofiles --nodigest
```

## 四、典型示例

### 示例 1：最简流程（下载 → 拷贝 → 安装）

```bash
# === 联网机器 ===
yum install -y yum-utils          # 必须先装 yum-utils
mkdir -p /tmp/rpms
cd /tmp/rpms
repotrack ansible                 # 下载 ansible 及其全部递归依赖
ls | wc -l                        # 输出示例：47 表示共下载到 47 个 rpm 包
tar -czvf /tmp/ansible-rpms.tar.gz .

# === 拷贝到内网目标机 ===
scp /tmp/ansible-rpms.tar.gz root@192.168.10.20:/opt/

# === 内网目标机 ===
cd /opt && tar -xzvf ansible-rpms.tar.gz
cd rpms
rpm -ivh *.rpm --force --nodeps   # 依赖齐全时建议去掉 --force --nodeps
ansible --version
```

输出说明：`rpm -ivh` 正常时每行形如 `Preparing... ############### [100%]` 后跟 `Installing : python3-xxx [1/47]` 之类的进度，最后 `Complete!` 类似信息（rpm 本身没有 Complete 字样，`Complete!` 是 yum 的输出）。若出现 `error: Failed dependencies:`，说明依赖未下载全，需回到联网机器用 `repotrack` 补齐。

### 示例 2：下载指定版本的包

```bash
# 查看仓库里可用的版本
yum list available nginx --showduplicates

# 下载指定版本（写法随 yum 版本略有差异，以具体版本为准）
yumdownloader --resolve --destdir=/tmp/rpms "nginx-1.20.1-9.el7.x86_64"
```

### 示例 3：用 `yumdownloader` 只补一个缺失依赖

内网安装时报缺 `libssh2.so.1()(64bit)`，可以反查是哪个包提供：

```bash
# 联网机器上查询哪个包提供该库
yum provides "*/libssh2.so.1"

# 输出示例：
# libssh2-1.8.0-3.el7.x86_64 : A library implementing the SSH2 protocol
# Repo        : base
# Matched from:
# Filename    : /usr/lib64/libssh2.so.1

# 下载该包
yumdownloader --destdir=/tmp/rpms libssh2
```

### 示例 4：下载源码包（编译场景）

```bash
# 下载 SRPM 源码包（需要仓库开启 source 段）
yumdownloader --source nginx
```

## 五、常见问题与注意事项

### 5.1 `yumdownloader`/`repotrack` 提示 command not found

原因：**没有安装 yum-utils**。必须先执行：

```bash
yum -y install yum-utils
```

CentOS 8/9、Rocky、AlmaLinux 上包名可能是 `dnf-utils` 或 `yum-utils`；若只有 dnf，也可以直接用 `dnf download --resolve`，但 `repotrack` 的递归能力更强，仍建议装 `dnf-utils` 以获得 `repotrack`。

### 5.2 下载的包不全，内网安装报 Failed dependencies

最常见原因：在联网机器上，**某些依赖已经安装**，下载工具认为「已满足」就跳过。解决：

1. 改用 `repotrack`（递归整棵依赖树）；
2. 在**干净环境**（容器/新装虚拟机）里执行下载；
3. 按报错提示的包名逐个补 `yumdownloader`；
4. 若走本地仓库方式，`yum install` 会明确列出缺失包名，据此补齐。

### 5.3 版本/架构不匹配

报错常见形式：`package X is not intended for this architecture`、`Requires: libfoo.so.2()(64bit)`。注意事项：

- 下载机与目标机的**发行版大版本必须一致**（CentOS 7.x 只能装 CentOS 7.x 的包；跨大版本会有 glibc、python 版本等不兼容）；
- **架构一致**（x86_64 vs aarch64）；
- 仓库必须开启对应版本仓库（如 CentOS 7 已 EOL，官方源可能下线，需要用 vault 源或内部镜像源）。

### 5.4 `--nodeps` 与 `--force` 的风险

- `--nodeps` 跳过依赖检查，可能安装不完整；
- `--force` 会**覆盖已有同包**，可能破坏系统组件；
- 如果系统已经用 yum 装过部分依赖，直接 `rpm -ivh *.rpm` 可能与已有版本冲突，此时可考虑 `rpm -Uvh`（升级）或先卸载旧版本。

### 5.5 GPG 签名校验

`rpm -ivh` 默认会校验包签名。若包来自可信的官方源，可忽略；若使用自建仓库做 `yum install`，仓库配置里 `gpgcheck=1` 时需要导入公钥：

```bash
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
```

**不要在不可信来源的包上随意 `--nodeps --force`**，同时建议对下载的包做校验：

```bash
# 校验已安装包的文件完整性
rpm -Va

# 校验下载包的签名（需已导入公钥）
rpm -K /opt/rpms/*.rpm
```

### 5.6 磁盘与清理

- 一个看似简单的软件可能有几十上百个依赖包，下载目录可能达到数百 MB 甚至上 GB，注意磁盘空间；
- 传输前用 `tar -czf` 压缩；
- 安装完成后清理：`rm -rf /opt/rpms`，或保留作为后续同版本机器的复用包。

### 5.7 yum 事务与锁

安装时若报 `Another app is currently holding the yum lock`，说明有其他 yum 进程（如自动更新）占用。等待其结束，或确认无 yum 进程后再清理 `/var/run/yum.pid`（生产环境建议先确认，不要直接删锁文件）。

### 5.8 SELinux 与服务自启

RPM 安装不会自动配置服务自启（部分包会带 systemd unit，但不会 enable）：

```bash
systemctl enable --now nginx
systemctl status nginx
```

若服务启动失败，查看 `journalctl -xeu nginx`；SELinux 相关问题可先用 `getenforce` 确认状态，再用 `ausearch -m avc -ts recent` 定位。

## 六、小结

1. 生产环境常因安全隔离无法联网，离线安装有**源码编译**与**RPM 包安装**两条路；源码编译耗时长且缺编译环境，因此**优先选择离线 RPM 包**。
2. 联网机器上必须先 `yum install -y yum-utils`，才能使用 `yumdownloader` 与 `repotrack`。
3. 下载依赖：`yumdownloader --resolve --destdir=/tmp ansible`（`--resolve` 下载依赖包、`--destdir` 指定下载目录）；完整依赖树用 `repotrack ansible`。
4. **两者区别**：`yumdownloader` 解决了 ansible 的依赖包，但**无法解决依赖包的依赖包**；`repotrack` 不仅解决 ansible 的依赖包，**还解决了依赖包之间的关系**，递归下载整棵依赖树。
5. 内网安装可 `rpm -ivh *.rpm --force --nodeps` 一把梭，但 `--force --nodeps` 有风险；更稳妥的是 `createrepo` 建本地仓库后 `yum install`。
6. 关键保障：下载机与目标机**系统版本、架构一致**；最好在干净环境中下载；安装后用 `rpm -qa/-qi/-ql/-Va` 验证。
7. 命令行参数与包名在不同发行版/版本间可能存在差异（如 yum 与 dnf、`yum-utils` 与 `dnf-utils`），**以具体版本为准**，使用前可用 `yumdownloader --help`、`repotrack --help` 核对。

## 相关笔记

- [curl 安装](curl%20%E5%AE%89%E8%A3%85.md)
- [linux-jdk 安装](linux-jdk%20%E5%AE%89%E8%A3%85.md)
- [linux-nginx安装](linux-nginx%E5%AE%89%E8%A3%85.md)
- [linux-redis安装和部署](linux-redis%E5%AE%89%E8%A3%85%E5%92%8C%E9%83%A8%E7%BD%B2.md)
- [linux-svn 安装启动](linux-svn%20%E5%AE%89%E8%A3%85%E5%90%AF%E5%8A%A8.md)
