---
title: Linux<增加新用户>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<增加新用户>

## 一、背景与适用场景

Linux 是多用户操作系统，日常运维中「新增用户」是绕不开的基本操作。典型需求有：

- 多人共用一台服务器，每人一个独立账号，便于审计（谁做了什么一目了然）且互不干扰；
- 应用程序不应以 root 运行（`root` 权限过大，一旦被攻破整机沦陷），需要为 Nginx、MySQL、Jenkins 等服务创建专用的低权限运行账号；
- 给外包/临时同事开一个受限账号，任务结束后直接删除；
- 权限隔离：不同用户属于不同组，通过组权限控制对目录和文件的访问。

原笔记记录的四条命令是创建用户的最小闭环：

```bash
groupadd xtpeach
useradd -g xtpeach -m xtpeach
passwd xtpeach
id xtpeach
```

本笔记在此基础上展开原理、参数、常见变体与注意事项。

## 二、核心概念

### 2.1 用户与组的三个标识

每个进程、每个文件都关联三个 ID：

| 标识 | 全称 | 含义 |
| --- | --- | --- |
| `UID` | User ID | 用户 ID，决定「是谁」 |
| `GID` | Group ID | 主组 ID，决定默认属组 |
| `PID` | Process ID | 进程 ID，决定「哪个进程」 |

Linux 里权限判断只看数字 ID，不看名字。名字只是给人看的，存放在 `/etc/passwd` 与 `/etc/group` 中。

### 2.2 主组与附加组

- **主组（primary group）**：用户有且只有一个。创建文件时默认属组就是主组。在 `/etc/passwd` 的第 4 个字段记录其 GID。
- **附加组/从属组（supplementary groups）**：用户可以属于多个，用 `usermod -aG` 追加。文件权限里的「组权限」判断时会检查用户的所有组。

`id` 命令的输出正好体现这个结构。

### 2.3 相关文件

| 文件 | 作用 | 权限 |
| --- | --- | --- |
| `/etc/passwd` | 用户名、UID、GID、家目录、登录 Shell 的映射 | 0644，所有人可读 |
| `/etc/shadow` | 密码哈希（加盐）、密码策略（过期、最短/最长有效期） | 0000/0400，仅 root 可读 |
| `/etc/group` | 组名、GID、成员列表 | 0644 |
| `/etc/gshadow` | 组的密码与管理员信息 | 0000/0400 |
| `/etc/skel/` | 新建家目录时的模板目录，里面的文件（`.bashrc`、`.profile` 等）会被复制到新家目录 | — |
| `/etc/login.defs` | 用户创建默认值（UID 范围、密码有效期、家目录权限掩码等） | — |
| `/etc/default/useradd` | `useradd` 的默认参数（家目录前缀、默认 Shell、默认组等） | — |

`/etc/passwd` 一行 7 个字段，用 `:` 分隔，例如：

```text
xtpeach:x:1001:1001::/home/xtpeach:/bin/bash
```

依次为：用户名 : 密码占位符（`x` 表示密码在 `/etc/shadow`） : UID : GID : 描述信息（GECOS） : 家目录 : 登录 Shell。

## 三、命令详解

### 3.1 `groupadd`：创建组

```bash
# 原笔记命令
groupadd xtpeach
```

常用参数：

| 参数 | 说明 |
| --- | --- |
| `-g GID` | 指定组 ID（必须未被占用） |
| `-r` | 创建系统组（使用系统 GID 范围，通常 < 1000） |
| `-f` | 若组已存在则不报错（配合 `-g` 使用时不会改变已有 GID） |
| `-K KEY=VALUE` | 覆盖 `/etc/login.defs` 中的默认值 |

验证：

```bash
grep xtpeach /etc/group
# 输出：xtpeach:x:1001:
```

### 3.2 `useradd`：创建用户

```bash
# 原笔记命令
useradd -g xtpeach -m xtpeach
```

含义分解：

- `-g xtpeach`：指定**主组**为 `xtpeach`（组必须已存在，否则报错 `group 'xtpeach' does not exist`）。若用 `-G` 则是指定附加组。
- `-m`：创建家目录（make home）。**不写 `-m` 则不会创建家目录**，用户登录时可能落在 `/` 或报 `Could not chdir to home directory`。
- 最后的位置参数 `xtpeach`：用户名。

常用参数一览：

| 参数 | 说明 |
| --- | --- |
| `-d /path` | 指定家目录（配合 `-m` 才会真正创建） |
| `-m` / `-M` | 创建 / 不创建家目录 |
| `-s /bin/bash` | 指定登录 Shell；设为 `/sbin/nologin` 或 `/bin/false` 表示禁止登录（常用于服务账号） |
| `-c "描述"` | GECOS 描述信息，如 `-c "运维工程师"` |
| `-u UID` | 指定 UID |
| `-g GROUP` | 指定主组（**只能一个**，且组须已存在） |
| `-G GROUP1,GROUP2` | 指定附加组列表（**会覆盖**原有附加组） |
| `-e YYYY-MM-DD` | 账号过期日期 |
| `-r` | 创建系统账号（不建家目录、Shell 常为 nologin） |
| `-k /etc/skel` | 指定模板目录 |
| `-N` | 不创建与用户名同名的组 |
| `-o` | 允许 UID 重复（配合 `-u`） |

> **重要**：`useradd` 只会创建账号，**不会设置密码**。刚创建的用户在 `/etc/shadow` 中的密码字段是 `!` 或 `!!`，表示「被锁定、无法用密码登录」，必须再执行 `passwd`。

**创建用户后设置默认密码策略**（可选，安全要求高的环境会用到）：

```bash
# 强制用户首次登录修改密码
chage -d 0 xtpeach
# 查看用户密码/账号策略
chage -l xtpeach
```

### 3.3 `passwd`：设置/修改密码

```bash
# 原笔记命令
passwd xtpeach
```

执行后提示输入两次密码（输入不回显）：

```text
Changing password for user xtpeach.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.
```

其他用法：

```bash
passwd                 # 修改自己的密码（需验证旧密码）
passwd xtpeach         # root 修改他人密码，无需旧密码
passwd -l xtpeach      # 锁定账号（lock），密码字段前加 !，禁止密码登录
passwd -u xtpeach      # 解锁账号（unlock）
passwd -d xtpeach      # 删除密码（危险！该账号将可空密码登录）
passwd -e xtpeach      # 立即使密码过期，下次登录必须改密
passwd -S xtpeach      # 查看密码状态
```

`passwd -S` 输出示例：

```text
xtpeach PS 2024-01-08 0 99999 7 -1 (Password set, SHA512 crypt.)
```

各字段含义依次为：用户名、状态（`PS` 已设密码、`LK` 已锁定、`NP` 无密码）、最后一次修改日期、最短间隔、最长有效期、警告期、不活动期、加密算法。

> 密码策略由 `/etc/security/pwquality.conf`（PAM）与 `/etc/login.defs` 控制，包含最小长度、复杂度、是否重试等，**具体项与默认值以发行版及版本为准**。

### 3.4 `id`：核验用户信息

```bash
# 原笔记命令
id xtpeach
```

典型输出：

```text
uid=1001(xtpeach) gid=1001(xtpeach) groups=1001(xtpeach),10(wheel)
```

表示 UID=1001、主组 GID=1001，附加组包含 wheel（`wheel` 是 RHEL/CentOS 系的管理员组，对应 Ubuntu/Debian 的是 `sudo`）。

其他常用核验方式：

```bash
id -u xtpeach          # 只看 UID
id -g xtpeach          # 只看主组 GID
id -G xtpeach          # 看全部组 GID
id -un xtpeach         # 看当前用户名（等价 whoami）
grep xtpeach /etc/passwd
groups xtpeach         # 查看所属组
finger xtpeach         # 若安装了 finger，可看更详细的信息
```

## 四、完整示例

### 示例 1：创建普通登录用户（对应原笔记）

```bash
# 1) 建组
groupadd xtpeach

# 2) 建用户并创建家目录，主组为 xtpeach
useradd -g xtpeach -m xtpeach

# 3) 设密码
passwd xtpeach

# 4) 核验
id xtpeach
# uid=1001(xtpeach) gid=1001(xtpeach) groups=1001(xtpeach)

# 5) 检查家目录
ls -ld /home/xtpeach
# drwxr-xr-x 2 xtpeach xtpeach 4096 Jan  8 10:00 /home/xtpeach
```

### 示例 2：创建带附加组（可 sudo）的用户

```bash
# CentOS/RHEL 系：加入 wheel 组
useradd -m -s /bin/bash -c "运维工程师 张三" -G wheel zhangsan
passwd zhangsan

# Ubuntu/Debian 系：加入 sudo 组
useradd -m -s /bin/bash -c "运维工程师 张三" -G sudo zhangsan
passwd zhangsan
```

`/etc/sudoers` 中通常有 `%wheel ALL=(ALL) ALL` 这一行，因此 wheel 组用户可 `sudo`。**修改 sudoers 务必用 `visudo`**（会做语法校验，直接编辑可能把系统锁死）。

### 示例 3：把已有用户加入附加组

```bash
# 追加（append），不会覆盖原有附加组 —— 推荐写法
usermod -aG wheel xtpeach
id xtpeach
# uid=1001(xtpeach) gid=1001(xtpeach) groups=1001(xtpeach),10(wheel)

# 错误示范：少了 -a 会把用户从原有附加组里全部移除
usermod -G wheel xtpeach
```

> **用户组变更对已登录会话不生效**：正在运行的进程/已打开的会话仍持有旧的组列表。需要退出重新登录（或 `newgrp wheel` 临时切换主组）才能获得新组权限。

### 示例 4：创建服务账号（不允许登录）

```bash
# 常见于运行 nginx / 应用时使用
useradd -r -s /sbin/nologin -d /opt/app -c "app service" appuser
```

`/sbin/nologin`（或 `/bin/false`）会让任何登录尝试被拒绝，但进程仍可以以该 UID 运行。

### 示例 5：删除用户

```bash
# 仅删账号，家目录与邮件 spool 保留
userdel xtpeach

# 连家目录与邮件一起删
userdel -r xtpeach

# 组也一并删除
groupdel xtpeach
```

删除前请确认该用户没有正在运行的进程（`ps -u xtpeach`），以及没有文件仍属该 UID（`find / -user 1001 2>/dev/null`），否则会留下「孤儿文件」（属主显示为数字 UID）。

## 五、常见问题与注意事项

1. **`useradd` 报 `group 'xxx' does not exist`**。用 `-g` 指定的主组必须先存在，执行顺序不能颠倒（原笔记中 `groupadd` 在前、`useradd` 在后是正确的）。
2. **用户无法登录，提示 `Authentication failure` 或 `Permission denied`**。多半是只执行了 `useradd` 而没 `passwd`，账号处于锁定状态。用 `passwd -S xtpeach` 查看是否 `LK`。
3. **登录后提示 `Could not chdir to home directory /home/xxx: No such file or directory`**。忘了加 `-m`。补建：`mkdir -p /home/xtpeach && cp -a /etc/skel/. /home/xtpeach/ && chown -R xtpeach:xtpeach /home/xtpeach`。
4. **`useradd: UID 1001 is not unique`**。用了 `-u` 显式指定已被占用的 UID；换值或先确认 `id -u`。
5. **`userdel` 报 `user is currently used by process`**。先 `pkill -u xtpeach` 结束其进程，或用 `killall -u xtpeach`。
6. **`usermod` 报 `usermod: cannot lock /etc/passwd`**。有人正在编辑用户文件，或文件被其他进程占用；也可能是根文件系统只读（`mount` 查看 `ro`）。
7. **家目录权限被建成了 755 或 700**。由 `/etc/login.defs` 的 `UMASK` 决定（`useradd` 默认 077 → 家目录 700，或 022 → 755），不同发行版不同，**以具体版本为准**。
8. **不要用 `useradd` 直接建 root 等价账号**。给某用户 UID 0 等于给了完整 root 权限，安全审计上是大忌。
9. **批量创建用户**。可用 `newusers`（按格式文件批量导入）或 `useradd` + `chpasswd` 管道；更推荐用 Ansible 等配置管理工具统一管理，保证幂等。
10. **密码不要写进命令行/脚本/历史**。`passwd` 交互式输入是正确做法；若必须非交互，用 `chpasswd` 从标准输入读取（如 `echo 'xtpeach:P@ssw0rd' | chpasswd`），并注意 shell 历史记录（`HISTCONTROL=ignorespace` 或前置空格）。

## 六、延伸：账户文件、权限与批量管理

### 6.1 `/etc/passwd` 与 `/etc/shadow` 字段详解

`/etc/passwd` 每行 7 个字段（`:` 分隔）：

```text
xtpeach:x:1001:1001:运维工程师:/home/xtpeach:/bin/bash
```

1. 用户名（login name）
2. 密码占位符：`x` 表示密码哈希在 `/etc/shadow`；`!` 或 `*` 表示无法用密码登录
3. UID：普通用户一般从 1000 开始（`/etc/login.defs` 的 `UID_MIN` 决定）；0 是 root
4. GID：主组 ID
5. GECOS：描述信息（可用 `chfn` 修改）
6. 家目录
7. 登录 Shell：`/bin/bash`、`/bin/sh`、`/sbin/nologin`、`/bin/false`、`/usr/bin/zsh` 等

`/etc/shadow` 每行 9 个字段：

```text
xtpeach:$6$abc$hash...:19727:0:99999:7:::
```

1. 用户名
2. 密码哈希，格式为 `$算法$salt$hash`。常见算法标识：`$1` = MD5、`$5` = SHA-256、`$6` = SHA-512（现代默认）、`$y` = yescrypt（部分新发行版默认）。开头加 `!` 或 `!!` 表示锁定
3. 上次修改密码的日期（从 1970-01-01 起的天数）
4. 两次改密的最短间隔天数（0 表示随时可改）
5. 密码最长有效天数（99999 表示几乎不过期）
6. 过期前多少天开始警告
7. 密码过期后宽限天数
8. 账号失效日期
9. 保留字段

查看方式：

```bash
getent passwd xtpeach          # 不直接读文件，而是走 NSS（支持 LDAP/NIS 等外部用户源）
getent shadow xtpeach          # 需 root
sudo cat /etc/shadow | grep xtpeach
```

> 永远不要直接用编辑器改 `/etc/passwd`、`/etc/shadow`、`/etc/group`。正确工具是 `useradd`/`usermod`/`userdel`/`groupadd`/`passwd`/`vipw`/`vigr`，它们会加锁（`/etc/passwd.lock`）并做一致性检查。直接编辑一旦写错格式，可能导致所有用户都无法登录（`vipw` 会在保存时校验，能避免这一问题）。

### 6.2 sudo 与 sudoers

`sudo` 的配置文件是 `/etc/sudoers`（以及 `/etc/sudoers.d/` 下的补充文件），**必须用 `visudo` 编辑**（它会在保存前做语法检查）：

```bash
visudo            # 编辑主文件
visudo -f /etc/sudoers.d/xtpeach    # 编辑补充文件（推荐，便于按用户管理）
```

常见规则写法：

```text
# 用户 xtpeach 可在所有主机上以所有用户身份执行所有命令，需输入自己密码
xtpeach ALL=(ALL) ALL

# 免密执行（不推荐在生产环境广泛使用）
xtpeach ALL=(ALL) NOPASSWD: ALL

# 只允许执行指定命令，且免密
xtpeach ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx, /usr/bin/docker

# 允许组（% 表示组）
%wheel ALL=(ALL) ALL
%sudo ALL=(ALL) ALL
```

检验某个用户能否 sudo：

```bash
sudo -l -U xtpeach     # root 身份查看某用户权限
sudo -k                # 清除已缓存的 sudo 凭据
```

### 6.3 umask 与新文件默认权限

新建文件的默认权限由 `umask` 决定：`默认权限 = 基础权限 - umask`。文件基础权限 666、目录基础权限 777。

```bash
umask                # 查看当前 umask，常见 0022 或 0077
umask 0027           # 临时修改：文件 640、目录 750
umask -S             # 以符号形式显示

# 持久化：写入 ~/.bashrc 或 /etc/profile.d/*.sh
echo 'umask 0027' >> ~/.bashrc
```

家目录的初始权限由 `useradd` 根据 `/etc/login.defs` 的 `UMASK`（如 077 → 700，022 → 755）决定，**不同发行版默认值不同，以具体版本为准**。

### 6.4 特殊权限位（SUID/SGID/Sticky）

- **SUID（`s`，4xxx）**：执行该文件时以文件属主身份运行。典型例子 `/usr/bin/passwd`（普通用户改自己密码需临时写 `/etc/shadow`）。安全风险高，被提权漏洞利用的常见入口。
- **SGID（`s`，2xxx）**：执行时以属组身份运行；用在目录上时，目录内新建文件的属组继承目录属组（共享目录常用）。
- **Sticky（`t`，1xxx）**：用在目录上（如 `/tmp` 的 1777），只有文件属主才能删除自己的文件。

```bash
chmod u+s file         # SUID
chmod g+s dir          # SGID
chmod +t dir           # Sticky
ls -ld /tmp            # drwxrwxrwt
find / -perm -4000 -type f 2>/dev/null    # 排查系统中的 SUID 文件（安全审计常用）
```

### 6.5 ACL（访问控制列表）

当一个文件需要「除了属主、属组之外的第三个用户」的特殊权限时，ACL 比改组更灵活。

```bash
setfacl -m u:xtpeach:r-x /data/report.txt   # 给某用户单独授权
setfacl -m g:dev:rwx /data/project          # 给某组授权
getfacl /data/report.txt                    # 查看 ACL
setfacl -x u:xtpeach /data/report.txt       # 移除某用户的 ACL
setfacl -d -m g:dev:rwx /data/project       # 设置默认 ACL（新建文件自动继承）
setfacl -b /data/project                    # 清空全部 ACL
```

需要文件系统支持（ext4/xfs 通常默认开启，**以具体环境为准**），`ls -l` 中权限位末尾出现 `+` 表示存在 ACL。

### 6.6 批量创建用户

方法一：`newusers`（按格式文件一次导入）

```bash
# 每行格式与 /etc/passwd 一致：用户名:密码:UID:GID:描述:家目录:Shell
cat > users.txt <<'EOF'
zhangsan:Pass@123:0:0::/home/zhangsan:/bin/bash
lisi:Pass@123:0:0::/home/lisi:/bin/bash
EOF
newusers users.txt
```

方法二：脚本循环 + `chpasswd`

```bash
for u in zhangsan lisi wangwu; do
    useradd -m -s /bin/bash "$u"
    echo "${u}:Initial@Pass123" | chpasswd
    chage -d 0 "$u"        # 强制首次登录改密
done
```

方法三：用 Ansible 等配置管理工具（推荐，可幂等、可回滚、可审计）。

```yaml
# Ansible 示例片段
- name: create users
  user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
    shell: /bin/bash
    create_home: yes
    state: present
  loop:
    - { name: zhangsan, groups: wheel }
    - { name: lisi, groups: docker }
```

### 6.7 账号安全建议

1. **最小权限**：不要动不动就给 `wheel`/`sudo` 组；服务账号一律 `/sbin/nologin`。
2. **禁用 root 直接 SSH 登录**：在 `/etc/ssh/sshd_config` 中 `PermitRootLogin no`，`systemctl reload sshd` 后生效（先确保已有可 sudo 的普通账号并验证能登录，否则会把自己关在门外）。
3. **强制强密码策略**：通过 `/etc/security/pwquality.conf`（PAM）设置最小长度与复杂度；用 `chage` 设置有效期。
4. **定期审计**：用 `awk -F: '$3==0{print $1}' /etc/passwd` 找出所有 UID 为 0 的账号；用 `lastlog`/`last` 查看登录历史。
5. **离职即销户**：`userdel -r` 并清理其在 `~/.ssh/authorized_keys`、`/etc/sudoers.d/`、crontab（`crontab -u user -r`）中的残留配置。
6. **不共享账号**：共用 root 账号会让操作无法追溯到具体的人。

## 七、操作检查清单

- [ ] 已确认是否需要先建组（`-g` 指向的组必须存在）
- [ ] 已用 `-m` 创建家目录（或确认不需要家目录）
- [ ] 已设置 Shell（登录用户 `/bin/bash`；服务账号 `/sbin/nologin`）
- [ ] 已执行 `passwd` 设置密码，并用 `passwd -S` 确认状态为 `PS`
- [ ] 已用 `id` / `grep /etc/passwd` 核验 UID、GID、附加组
- [ ] 如需 sudo，已加入 `wheel`/`sudo` 组并用 `sudo -l -U` 验证
- [ ] 家目录权限与 umask 符合安全要求（不建议 777）
- [ ] 是否需要强制首次登录改密（`chage -d 0`）
- [ ] 是否需要账号过期时间（`useradd -e` 或 `usermod -e`）
- [ ] 已在变更单中登记账号归属人、用途、有效期

## 八、小结

- 最小闭环：**`groupadd` 建组 → `useradd -g 组 -m 用户` 建用户并建家目录 → `passwd` 设密码 → `id` 核验**。
- `useradd` 关键参数：`-m` 建家目录、`-g` 主组、`-G` 附加组、`-s` Shell、`-u` UID、`-c` 描述、`-r` 系统账号；**`useradd` 不设密码，必须再 `passwd`**。
- 用户信息存放在 `/etc/passwd`（可读）与 `/etc/shadow`（仅 root），家目录模板来自 `/etc/skel`。
- 修改附加组用 `usermod -aG`（`a` = append，不能漏），组变更需重新登录才生效。
- 权限判断基于 UID/GID 数字而非名字；服务账号用 `/sbin/nologin`，删除用户用 `userdel -r` 并清理残留文件。

## 相关笔记

- [curl 安装](curl%20%E5%AE%89%E8%A3%85.md)
- [linux-jdk 安装](linux-jdk%20%E5%AE%89%E8%A3%85.md)
- [linux-nginx安装](linux-nginx%E5%AE%89%E8%A3%85.md)
- [linux-redis安装和部署](linux-redis%E5%AE%89%E8%A3%85%E5%92%8C%E9%83%A8%E7%BD%B2.md)
- [linux-svn 安装启动](linux-svn%20%E5%AE%89%E8%A3%85%E5%90%AF%E5%8A%A8.md)
