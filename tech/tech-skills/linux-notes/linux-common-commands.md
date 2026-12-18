---
title: Linux<常用指令>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<常用指令>

> **一句话**：Linux 命令的威力不在单个命令，而在**管道与重定向把一堆「只做一件事」的小工具串成一条数据流水线** —— 记住命令分类 + 三个标准流，比背参数更重要。

## 一、背景与适用场景

Linux 运维与开发日常工作几乎全部通过命令行完成。掌握一批高频指令（并理解它们的组合方式），比记住所有命令的每个参数更重要——因为 Linux 的设计哲学是「每个命令只做好一件事，用管道把它们串起来」。

原笔记只记录了一条查看硬件信息的命令：

```bash
dmidecode | grep "System Information" -A9 | egrep "Manufacturer|Product|Serial"
```

本笔记先解释这条命令的原理与输出，再按主题扩展成一组常用指令速查，最后给出组合技巧与常见陷阱。

### 1.1 命令分类脑图

```mermaid
mindmap
  root((Linux 常用命令))
    文件与目录
      ls / pwd / cd
      mkdir / touch
      cp / mv / rm
      ln 软硬链接
      tree
    查看与搜索
      cat / less / head / tail
      grep 筛选行
      find 实时查找
      locate 索引查找
      which / whereis
    进程与资源
      ps / pgrep / pstree
      top / htop
      kill / pkill
      free / uptime / vmstat
    用户与权限
      whoami / id / who
      useradd / usermod / userdel
      chmod / chown
      sudo / su
    网络
      ip / ifconfig
      ping / traceroute / mtr
      curl / wget
      ss / netstat / lsof
      dig / host / nslookup
      scp / ssh / nc
    磁盘与挂载
      df / du
      lsblk / blkid / fdisk
      mount / umount / fsck
    文本处理
      grep 筛选
      sed 编辑
      awk 按列统计
      cut / tr / sort / uniq / xargs
    压缩归档
      tar / gzip / bzip2 / xz
      zip / unzip / rar
    服务与系统
      systemctl / journalctl
      service / chkconfig
      crontab
      shutdown / reboot
    包管理
      yum / dnf / rpm
      apt / dpkg
```

图解说明：

- 十个分类对应日常运维的十个「动作面」：看文件、找内容、管进程、管权限、通网络、看磁盘、处理文本、压包、管服务、装软件。
- 新系统上有一批**老命令已被替代**：`netstat`→`ss`、`ifconfig`→`ip`、`service`/`chkconfig`→`systemctl`、`yum`→`dnf`（RHEL 8+）。
- 真正的效率不来自记全参数，而来自**跨分类组合**：`find`（找）→ `xargs`（传参）→ `chmod`（改权限）；`grep`（筛）→ `awk`（取列）→ `sort | uniq -c`（统计）。

## 二、原笔记命令详解：查看服务器硬件信息

### 2.1 命令拆解

```bash
dmidecode | grep "System Information" -A9 | egrep "Manufacturer|Product|Serial"
```

| 片段 | 作用 |
| --- | --- |
| `dmidecode` | 读取并解析 SMBIOS/DMI 表，把 BIOS 写入的硬件信息以可读文本输出（需 root） |
| `\|` | 管道，把左边的标准输出接到右边的标准输入 |
| `grep "System Information" -A9` | 找到含 `System Information` 的行，并连带输出其**后 9 行**（`-A` = after）。DMI 中 `System Information` 段落的制造商、产品名、序列号、UUID 等正好在这一段里 |
| `egrep "Manufacturer\|Product\|Serial"` | `egrep` 是 `grep -E` 的别名，使用扩展正则（ERE）。这里三个关键词是「或」关系，筛选出厂商、产品、序列号三行 |

> 注意：`grep -E` 中 `|` 是「或」；若用普通 `grep`（BRE）需要写成 `\|`。现代系统上 `egrep` 已被标记为过时（deprecated），建议直接写 `grep -E`。

这条命令是一条典型的「三段管道」，数据流如下：

```text
  dmidecode                 grep -A9                    grep -E
┌────────────┐  管道  ┌───────────────────┐  管道  ┌──────────────────┐
│ 读取 SMBIOS │ ─────▶ │ 定位到             │ ─────▶ │ 只留三行关键词     │
│ /DMI 表     │        │ "System Information"│        │ Manufacturer     │
│ 输出全部段落 │        │ 并带出其后 9 行     │        │ Product          │
│ （几百行）   │        │ （约 10 行）        │        │ Serial           │
└────────────┘        └───────────────────┘        └──────────────────┘
   数据量：大  ─────────────────────────────────▶  数据量：3 行

每一段只做一件事：读数据 → 定位段落 → 筛选字段
```

图解说明：

- 管道 `|` 的本质是「把左边进程的标准输出接到右边进程的标准输入」，数据是**流式**传递的，不需要落盘。
- 每一段都在**缩小数据量**：几百行 DMI 全文 → 约 10 行 `System Information` 段 → 最终 3 行关键字段。
- `grep -A9` 的 `-A` 是 after（后 N 行）；对应的还有 `-B`（before，前 N 行）与 `-C`（context，前后各 N 行）。
- 这种「读 → 定位 → 筛选」的三段式写法，是 Linux 上处理任何「结构化文本输出」的通用套路。

### 2.2 典型输出

```text
	Manufacturer: Dell Inc.
	Product Name: PowerEdge R740
	Serial Number: 8X9Y2Z3
```

分别对应：制造商（Manufacturer）、产品型号（Product Name）、序列号（Serial Number）。这三项是资产盘点、报修、查保修时的关键信息。

### 2.3 相关扩展

```bash
# 查看完整 System Information 段
dmidecode -t system
# 查看所有可用类型（bios、system、baseboard、processor、memory、chassis 等）
dmidecode -t
# 只看内存条信息（非常实用：容量、频率、厂商、插槽位置）
dmidecode -t memory | grep -E "Size|Locator|Speed|Manufacturer"
# 只看 CPU
dmidecode -t processor | grep -E "Version|Core Count|Thread Count"
```

其他硬件查看方式（不依赖 DMI）：

```bash
lscpu                    # CPU 架构、核心数、线程数
free -m                  # 内存使用（MB）
cat /proc/meminfo        # 更详细的内存信息
lsblk                    # 块设备与分区树
df -h                    # 各挂载点磁盘使用量
fdisk -l                 # 磁盘分区表（需 root）
lspci                    # PCI 设备（网卡、RAID 卡等）
lsusb                    # USB 设备
hdparm -I /dev/sda       # 硬盘型号与参数
uname -a                 # 内核版本、主机名、架构
cat /etc/os-release      # 发行版信息
```

## 三、文件与目录操作

```bash
ls                      # 列出当前目录
ls -l                   # 长格式：权限、属主、属组、大小、修改时间
ls -lh                  # 人类可读大小（1.2K / 3.4M）
ls -lt                  # 按修改时间排序（新的在前）
ls -a                   # 含隐藏文件（. 开头）
ls -la /var/log         # 指定目录

pwd                     # 当前工作目录
cd /etc                 # 进入绝对路径
cd ..                   # 上一级
cd -                    # 回到上一次所在目录
cd ~                    # 回到自己的家目录

mkdir test              # 创建目录
mkdir -p a/b/c          # 递归创建多级目录
touch a.txt             # 创建空文件 / 更新文件时间戳
cp a.txt b.txt          # 复制文件
cp -r dir1 dir2         # 递归复制目录
cp -a src dst           # 归档式复制（保留权限、时间戳、符号链接），备份首选
mv a.txt /tmp/          # 移动/重命名
rm a.txt                # 删除文件
rm -r dir               # 递归删除目录
rm -rf dir              # 强制递归删除（无提示，慎用）
ln -s /path/to/target link_name   # 创建符号链接（软链接）
ln target hard_name               # 创建硬链接
```

`ls -l` 输出的第一列权限位解读：

```text
-rw-r--r-- 1 root root 1.2K Jan  8 10:00 a.txt
```

- 第 1 位：类型（`-` 普通文件、`d` 目录、`l` 符号链接、`b` 块设备、`c` 字符设备）
- 2-4 位：属主权限（`r` 读 4 / `w` 写 2 / `x` 执行 1）
- 5-7 位：属组权限
- 8-10 位：其他用户权限

例如 `-rw-r--r--` = 属主可读写（6）、属组只读（4）、其他人只读（4），即 644。

```text
ls -l 首列的 10 个字符

  -  r w -  r - -  r - -
  │  └┬┘   └┬┘   └┬┘
  │   │     │     └── 其他用户 others  r-- = 4
  │   │     └──────── 属组     group   r-- = 4
  │   └────────────── 属主     user    rw- = 6
  └────────────────── 文件类型：- 普通 / d 目录 / l 软链接 / b 块设备 / c 字符设备

  数字法：r=4  w=2  x=1  三位相加
    rwx = 4+2+1 = 7      rw- = 4+2 = 6
    r-x = 4+1   = 5      r-- = 4
    --- = 0

  常见组合速查
    644  rw-r--r--   普通文件（默认推荐）
    755  rwxr-xr-x   可执行脚本 / 目录
    600  rw-------   私钥、含密码的配置
    700  rwx------   私有目录（如 ~/.ssh）
    777  rwxrwxrwx   谁都能改 —— 生产环境应避免
```

图解说明：

- 首列 10 个字符拆成 **1 + 3 + 3 + 3**：第 1 位是文件类型，后面三组依次是属主、属组、其他人的 `rwx`。
- 数字法是「每组三位相加」：`r=4`、`w=2`、`x=1`，所以 `rwx=7`、`rw-=6`、`r-x=5`、`r--=4`。
- 对**目录**而言，`x` 的含义是「能否进入该目录」（不是「执行」），`r` 是「能否列出目录内容」，`w` 是「能否在目录里增删文件」—— 这是目录权限最容易误解的一点。
- `chmod 777` 之所以危险：任何用户都能改你的文件，Web 目录一旦 777 就等于把上传/执行权限开放给所有人。

## 四、查看与搜索文件内容

```bash
cat a.txt                     # 一次性输出全部内容
cat -n a.txt                  # 带行号
tac a.txt                     # 倒序输出
head -20 a.txt                # 前 20 行（默认 10）
tail -20 a.txt                # 后 20 行
tail -f app.log               # 实时跟踪追加内容（看日志必备）
tail -n +100 a.txt            # 从第 100 行到末尾
less a.txt                    # 分页浏览（空格翻页、b 上翻、/ 搜索、q 退出）
more a.txt                    # 老式分页（功能少于 less）

grep "error" app.log          # 搜索包含 error 的行
grep -i "error" app.log       # 忽略大小写
grep -n "error" app.log       # 显示行号
grep -v "debug" app.log       # 反向匹配（排除）
grep -r "keyword" /etc/       # 递归搜索目录
grep -E "a|b" app.log         # 扩展正则（或）
grep -c "error" app.log       # 只统计匹配行数
grep -A3 -B3 "error" app.log  # 显示匹配行前后 3 行上下文

find / -name "*.log" 2>/dev/null          # 按文件名查找（忽略权限报错）
find /var -type f -size +100M             # 找大于 100M 的文件
find . -mtime -1                          # 找 1 天内修改过的文件
find . -type f -name "*.tmp" -delete      # 找到并删除
find . -type f -exec chmod 644 {} \;      # 对每个结果执行命令

wc -l a.txt                   # 统计行数（-w 词数、-c 字节数、-m 字符数）
sort a.txt                    # 排序
sort -n a.txt                 # 按数值排序
uniq a.txt                    # 去重（需先 sort）
sort a.txt | uniq -c | sort -rn   # 统计各行出现次数并按次数降序（经典组合）
```

## 五、进程与资源管理

```bash
ps aux                      # BSD 风格：所有用户的所有进程，含 CPU/内存占用
ps -ef                      # System V 风格：显示完整命令行与 PPID
ps -ef | grep nginx         # 查找某进程（注意 grep 自身也会出现一行）
ps -ef | grep [n]ginx       # 用字符类避免匹配到 grep 自己（技巧）
pgrep -a nginx              # 按名字查 PID 并显示完整命令
pstree -p                   # 以树形显示进程父子关系

top                         # 实时监控（按 CPU 排序；按 M 按内存、1 看每核）
htop                        # top 的增强版（彩色、鼠标支持，未必预装）

kill 1234                   # 发送 SIGTERM（15），进程可捕获并优雅退出
kill -9 1234                # 发送 SIGKILL（9），强制杀死，进程无法捕获
kill -HUP 1234              # 发送 SIGHUP（1），常用于让服务重新加载配置
pkill -f "java.*app"        # 按命令行模式批量杀
killall nginx               # 按进程名杀（部分系统未安装）

free -m                     # 内存与 swap 使用情况
free -h                     # 人类可读
uptime                      # 系统运行时长、平均负载
vmstat 1 5                  # 每秒采样一次共 5 次：CPU、内存、IO、上下文切换
iostat -x 1                 # 磁盘 IO 详情（需 sysstat 包）
mpstat -P ALL 1             # 各 CPU 核使用率（需 sysstat）
ss -lntp                    # 查看监听端口及对应进程（推荐，替代 netstat）
ss -antp | grep 3306        # 查看 3306 的连接
netstat -lntp               # 老写法（需 net-tools 包，新系统可能没装）
df -h                       # 磁盘空间
du -sh /var/log             # 目录占用大小
du -sh /var/log/* | sort -h # 各子目录大小排序（找谁占了空间）
lsof -i :3306               # 谁占用了 3306 端口（需 root）
```

进程生命周期与常见信号：

```mermaid
stateDiagram-v2
    [*] --> 运行中: fork/exec 启动
    运行中 --> 就绪: 时间片用完 / 等待 IO
    就绪 --> 运行中: 调度器选中
    运行中 --> 睡眠: 等待 IO / 等待锁
    睡眠 --> 就绪: IO 完成 / 被唤醒
    运行中 --> 优雅退出: 收到 SIGTERM(15)
    优雅退出 --> [*]: 清理资源后退出
    运行中 --> 强制终止: 收到 SIGKILL(9)
    强制终止 --> [*]: 内核直接回收，不给清理机会
    运行中 --> 重载配置: 收到 SIGHUP(1)
    重载配置 --> 运行中: 重新读取配置继续服务
    睡眠 --> 暂停: 收到 SIGSTOP(19)
    暂停 --> 运行中: 收到 SIGCONT(18)
```

图解说明：

- 进程在「运行 / 就绪 / 睡眠」三个状态间轮转，调度器决定谁占用 CPU；`top` 里看到的 `R`、`S`、`D`、`Z` 就是这些状态的缩写。
- `kill` 发的是**信号**不是「杀」：默认发 `SIGTERM(15)`，进程可以捕获它并做清理（关连接、刷缓冲、删临时文件）后退出 —— 这是「优雅退出」。
- `kill -9` 发 `SIGKILL(9)`，进程**无法捕获也无法忽略**，内核直接回收，代价是临时文件、锁、事务可能来不及清理，所以它是最后手段。
- `SIGHUP(1)` 常被服务用作「重新加载配置」而不是退出；`SIGSTOP`/`SIGCONT` 用于暂停与恢复（`Ctrl+Z` 就是 `SIGTSTP`）。

## 六、用户与权限

```bash
whoami                      # 当前用户名
id                          # 当前用户的 UID、GID、所属组
id xtpeach                  # 指定用户的信息
who                         # 当前登录的用户
w                           # 登录用户及其正在执行的命令
last                        # 登录历史

useradd -m xtpeach          # 创建用户并建家目录（详见《增加新用户》笔记）
passwd xtpeach              # 设/改密码
usermod -aG wheel xtpeach   # 追加到附加组
userdel -r xtpeach          # 删除用户及家目录
groupadd xtpeach / groupdel xtpeach

chmod 644 a.txt             # 数字法：属主 rw、属组 r、其他 r
chmod u+x a.sh              # 符号法：给属主加执行权限
chmod -R 755 dir            # 递归修改
chown user:group a.txt      # 改属主与属组
chown -R www:www /var/www   # 递归改

sudo cmd                    # 以 root 身份执行单条命令
sudo -i                     # 切换到 root 的交互 shell
su - xtpeach                # 切换用户并加载其环境
```

## 七、网络相关

```bash
ip addr                     # 网卡与 IP（推荐，替代 ifconfig）
ip addr show ens33
ip link set ens33 up        # 启/停网卡
ip route                    # 路由表（含默认网关）
ip neigh                    # ARP 邻居表
ifconfig                    # 老写法（net-tools 包，新系统可能没有）

ping -c 4 192.168.1.1       # 发 4 个包测试连通性
ping -c 4 www.baidu.com     # 同时验证 DNS 解析
traceroute www.baidu.com    # 路由追踪
mtr www.baidu.com           # traceroute + ping 组合（需安装）
curl -I https://example.com # 只取响应头（测 HTTP 状态码）
curl -v https://example.com # 显示完整请求过程
curl -o page.html URL       # 保存到文件
wget URL                    # 下载文件
wget -c URL                 # 断点续传

host www.baidu.com          # 域名解析
dig www.baidu.com           # 更详细的 DNS 查询
nslookup www.baidu.com      # 老式查询

ss -lntp                    # 监听端口
nc -zv 192.168.1.10 3306    # 探测远端端口是否开放（需 nc）
telnet 192.168.1.10 3306    # 老式端口探测
scp a.txt user@host:/tmp/   # 跨机拷贝（基于 SSH）
ssh -p 2222 user@host       # 指定端口登录
```

## 八、压缩解压与归档

```bash
tar -czvf bak.tar.gz /data          # 打包并 gzip 压缩（c 创建、z gzip、v 显示过程、f 指定文件名）
tar -xzvf bak.tar.gz                # 解压到当前目录
tar -xzvf bak.tar.gz -C /tmp/       # 解压到指定目录
tar -tzvf bak.tar.gz                # 只列出内容，不解压
tar -cjvf bak.tar.bz2 /data         # bzip2 压缩（体积更小、速度更慢）
tar -cJvf bak.tar.xz /data          # xz 压缩（更小更慢）

zip -r a.zip dir                    # 压缩为 zip
unzip a.zip                         # 解压
unzip -l a.zip                      # 列出内容
gzip a.txt                          # 原地压缩（生成 a.txt.gz，原文件删除）
gunzip a.txt.gz                     # 解压
```

> `tar` 的参数建议**加 `-` 前缀**（`-czvf`）以兼容多数系统，且 `-f` 必须放在最后（后面紧跟文件名）。

## 九、磁盘与挂载

```bash
lsblk                            # 块设备树
blkid                            # 各分区的 UUID 与文件系统类型
fdisk -l                         # 分区表（需 root）
df -h                            # 已挂载文件系统使用率
du -sh dir                       # 目录占用
mount /dev/sdb1 /mnt             # 挂载
umount /mnt                      # 卸载（设备忙时用 lsof /mnt 查占用）
mount -a                         # 按 /etc/fstab 挂载全部（验证 fstab 用）
fsck /dev/sdb1                   # 文件系统检查修复（需先卸载）
```

## 十、服务与系统管理

```bash
# SysVinit 体系（CentOS 6 及更早）
service mysqld status
service mysqld start
chkconfig mysqld on

# systemd 体系（CentOS 7+ / Ubuntu 16+）
systemctl status firewalld
systemctl start firewalld
systemctl restart firewalld
systemctl stop firewalld
systemctl enable firewalld       # 开机自启
systemctl disable firewalld      # 取消自启
systemctl is-active firewalld    # 运行状态
systemctl is-enabled firewalld   # 自启状态
systemctl list-unit-files | grep enabled
journalctl -u mysqld -f          # 跟踪某服务的日志
journalctl -xe                   # 查看最近日志并显示解释

date                              # 当前时间
timedatectl                       # 时间与时区（systemd 系统）
shutdown -h now                   # 立即关机
shutdown -r now                   # 立即重启
reboot                            # 重启
halt / poweroff                   # 关机
```

## 十一、管道、重定向与组合技巧

Linux 命令的三个标准流：`stdin`（0，标准输入）、`stdout`（1，标准输出）、`stderr`（2，标准错误）。

```bash
cmd > out.txt            # 标准输出覆盖写入文件
cmd >> out.txt           # 追加
cmd 2> err.txt           # 只重定向错误
cmd > all.txt 2>&1       # 输出和错误都写入同一文件（顺序有讲究）
cmd &> all.txt           # bash 简写：两者都重定向
cmd < in.txt             # 从文件读入标准输入
cmd1 | cmd2              # 管道：cmd1 的输出作为 cmd2 的输入
cmd1 | cmd2 | cmd3       # 链式管道

cmd1 && cmd2             # cmd1 成功才执行 cmd2
cmd1 || cmd2             # cmd1 失败才执行 cmd2
cmd1 ; cmd2              # 顺序执行，不管成功与否
```

三个标准流与重定向的数据流：

```text
                    ┌──────────── 命令 cmd ────────────┐
   stdin (0)  ─────▶│                                   │─────▶ stdout (1)  正常输出
   从文件/管道读入   │  cmd > out.txt    → 1 指向文件     │
                    │  cmd 2> err.txt   → 2 指向文件     │─────▶ stderr (2)  错误输出
                    │  cmd < in.txt     → 0 来自文件     │
                    └───────────────────────────────────┘

  管道：把左边命令的 stdout 接到右边命令的 stdin
  ┌────────┐        ┌────────┐        ┌────────┐
  │ cmd1   │ stdout │ cmd2   │ stdout │ cmd3   │
  │        │───────▶│        │───────▶│        │
  └────────┘ stdin  └────────┘ stdin  └────────┘
       每个进程只关心自己的 stdin / stdout / stderr

  常见组合的「流向」：
    cmd > all.txt 2>&1     1 和 2 都进 all.txt（2>&1 要写在后面）
    cmd &> all.txt         bash 简写，效果相同
    cmd 2>/dev/null        丢弃报错（find 全盘搜索时必备）
    cmd1 | cmd2            cmd1 的输出 → cmd2 的输入
    cmd1 && cmd2           cmd1 成功（退出码 0）才执行 cmd2
    cmd1 || cmd2           cmd1 失败才执行 cmd2
```

图解说明：

- 每个进程启动时自带三个流：**0 标准输入、1 标准输出、2 标准错误**，重定向就是改这三个流的指向。
- `2>&1` 的含义是「把 2 号流指向 1 号流当前指向的地方」，所以顺序很重要：`> all.txt 2>&1` 两者都进文件，而 `2>&1 > all.txt` 只有 stdout 进文件、stderr 仍回终端。
- 管道只传 **stdout**（1 号流），stderr 不走管道 —— 所以 `find / -name x | grep y` 的权限报错仍会刷屏，需要 `2>/dev/null` 单独丢弃。
- `&&` / `||` 看的是**退出码**（0 为成功），这让命令能「按结果分支」，是 shell 脚本里最基础的流程控制。

实用组合示例：

```bash
# 统计访问日志里访问次数最多的前 10 个 IP
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# 找出磁盘占用最大的 10 个目录
du -h --max-depth=1 /var | sort -rh | head -10

# 统计某关键词出现次数
grep -c "ERROR" app.log

# 找出 7 天前的日志并压缩
find /var/log -name "*.log" -mtime +7 -exec gzip {} \;

# 批量重启多个服务
for s in nginx php-fpm redis; do systemctl restart $s; done

# 查看命令执行耗时
time tar -czvf bak.tar.gz /data
```

经典组合 `sort | uniq -c | sort -rn` 的数据流（统计访问量 Top N）：

```text
access.log（原始日志，每行一条访问）
  │  awk '{print $1}'        取第 1 列（客户端 IP）
  ▼
192.168.1.5 / 10.0.0.3 / 192.168.1.5 / 10.0.0.3 / 192.168.1.5 …
  │  sort                    排序（uniq 只认相邻重复，必须先排序）
  ▼
10.0.0.3 / 10.0.0.3 / 192.168.1.5 / 192.168.1.5 / 192.168.1.5 …
  │  uniq -c                 合并相邻重复行并计数
  ▼
      2 10.0.0.3
      3 192.168.1.5
  │  sort -rn                按数值（-n）降序（-r）排
  ▼
      3 192.168.1.5
      2 10.0.0.3
  │  head -10                取前 10 名
  ▼
最终输出：访问次数最多的前 10 个 IP
```

图解说明：

- 这条流水线里每一段都不可省：`awk` 取列、`sort` 排序、`uniq -c` 计数、`sort -rn` 排次数、`head` 截断。
- **`uniq` 只能合并相邻的重复行**，所以它前面必须有 `sort` —— 这是这个组合最常见的误解。
- `sort -rn` 的 `-n` 是「按数值」而不是按字典序，否则 `10` 会排在 `9` 前面。
- 同一套路可以套到很多场景：统计状态码分布（`awk '{print $9}'`）、统计目录占用（`du -sh * | sort -rh`）、统计关键词频次。

## 十二、常见问题与注意事项

1. **`dmidecode` 报 `/sys/firmware/dmi/tables/smbios_entry_point: Permission denied`**。必须 root：前面加 `sudo`，或 `su -` 后执行。`/dev/mem` 访问受权限保护。
2. **`grep` 匹配不到**：区分大小写（用 `-i`）、文件是二进制（用 `-a` 按文本处理）、或正则写法有误（`|` 在 BRE 中需转义，或改用 `grep -E`）。
3. **`rm -rf` 是最危险的命令之一**。执行前先用 `ls` 或 `find ... -print` 确认目标范围；变量拼接路径时写 `rm -rf "${DIR}/"` 并先 `echo` 验证，避免 `DIR` 为空导致误删根目录。
4. **`cp` 忘了加 `-r`**，复制目录会报 `omitting directory`。
5. **`chmod 777` 不要滥用**，尤其在生产环境；Web 目录更不能整体 777。
6. **`kill -9` 不是万能的**。它会让进程没有机会清理资源（临时文件、锁、事务），可能导致数据不一致。优先用 `kill`（SIGTERM）等待优雅退出。
7. **`ps | grep xxx` 会多出一行 grep 自身**，用 `grep [x]xx` 或 `pgrep` 规避。
8. **`tar` 的 `-f` 必须放在参数最后**，否则会被误当成要操作的文件名。
9. **`netstat`/`ifconfig` 在新系统上不存在**（未装 `net-tools`），用 `ss`/`ip` 替代。
10. **命令不存在时**先确认是否未安装（`yum provides */cmd` / `apt-file search cmd`），或路径不在 `PATH` 里（`which cmd`、`export PATH=$PATH:/usr/local/bin`）。
11. **不确定命令效果时先看帮助**：`cmd --help`、`man cmd`；`man -k keyword` 可按关键词搜命令。
12. **危险命令在生产环境先加 `-n`（dry-run）试跑**（若支持），或先在测试机验证。

## 十三、文本处理三剑客（grep / sed / awk）

```text
         grep                    sed                     awk
   「筛选行」              「编辑行」               「按列处理」
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│ 输入：全部行  │      │ 输入：全部行  │      │ 输入：全部行  │
│      ↓       │      │      ↓       │      │      ↓       │
│ 只留下匹配的  │      │ 替换/删除/   │      │ 拆成列 $1 $2  │
│ 那些行        │      │ 打印指定行   │      │ 条件 + 统计   │
│      ↓       │      │      ↓       │      │      ↓       │
│ 行数变少      │      │ 内容或行数变 │      │ 输出任意格式  │
└──────────────┘      └──────────────┘      └──────────────┘
  「我要哪些行」        「我要怎么改」        「我要算点什么」

典型串联：grep 先粗筛 → awk 取列统计 → sort/uniq 汇总
```

图解说明：

- 三者的定位用一句话记：**grep 选行、sed 改行、awk 按列做计算**。
- 处理日志的标准姿势是「先 grep 缩小范围，再 awk 提取与统计」，避免 awk 处理全部原始行。
- `sed -i` 是**原地改文件**，用之前先不加 `-i` 跑一遍看输出，或用 `-i.bak` 留备份。
- awk 是三者里最接近「编程语言」的：`$1`/`$NF`/`NR`/`NF` 是内置变量，`{...}` 是逐行动作，`END {...}` 是收尾汇总。


### 13.1 grep：筛选行

```bash
grep "ERROR" app.log                     # 包含 ERROR 的行
grep -E "ERROR|WARN" app.log              # 多个关键词（或）
grep -E "^2024-01-08.*ERROR" app.log      # 行首日期 + 关键词
grep -E "[0-9]{1,3}(\.[0-9]{1,3}){3}" access.log   # 匹配 IP
grep -v "^#" /etc/my.cnf | grep -v "^$"   # 去掉注释行和空行（看配置很实用）
```

### 13.2 sed：流编辑器（改内容）

```bash
sed -n '5,10p' a.txt                # 只打印第 5~10 行（-n 关闭默认输出）
sed 's/old/new/' a.txt              # 每行第一个 old 换成 new（只打印结果，不改文件）
sed 's/old/new/g' a.txt             # 全局替换
sed -i 's/old/new/g' a.txt          # 原地修改文件（危险，建议先不加 -i 预览）
sed -i.bak 's/old/new/g' a.txt      # 原地修改并保留备份 a.txt.bak（推荐）
sed '/^#/d' a.txt                   # 删除注释行
sed '2d' a.txt                      # 删除第 2 行
sed -n '/BEGIN/,/END/p' a.txt       # 打印两个匹配之间的内容
sed -E 's/([0-9]+)-([0-9]+)/\2-\1/' a.txt   # 捕获组 + 交换（-E 用扩展正则）
```

### 13.3 awk：按列处理与统计

```bash
awk '{print $1}' access.log                # 打印第 1 列（默认以空白分隔）
awk -F: '{print $1}' /etc/passwd           # 指定分隔符为冒号，打印用户名
awk -F: '$3>=1000 {print $1, $3}' /etc/passwd   # 条件：打印 UID>=1000 的用户
awk '{sum+=$5} END {print sum}' a.txt      # 对第 5 列求和
awk 'NR>1 {print}' a.txt                   # 跳过第一行（表头）
awk '{print NR": "$0}' a.txt               # 加上行号
awk 'length($0)>100 {print FILENAME":"NR}' *.log   # 找出超长行

# 综合：统计访问日志状态码分布
awk '{print $9}' access.log | sort | uniq -c | sort -rn
# 综合：统计每个 IP 的访问量前 10
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
# 综合：计算 4xx/5xx 占比
awk '$9 ~ /^[45]/ {bad++} {total++} END {printf "%.2f%%\n", bad/total*100}' access.log
```

> `awk` 中 `$0` 表示整行，`$1`、`$2` 表示第 1、2 列，`NR` 是当前行号，`NF` 是当前行的列数，`FS` 是输入分隔符（等价 `-F`），`OFS` 是输出分隔符。

### 13.4 cut / tr / paste / xargs

```bash
cut -d: -f1 /etc/passwd            # 按冒号取第 1 列
cut -d: -f1,3 /etc/passwd           # 取第 1 和第 3 列
cut -c1-10 a.txt                   # 按字符位置取 1~10 列
tr 'a-z' 'A-Z' < a.txt             # 小写转大写
tr -d '\r' < a.txt > b.txt         # 删除回车符（Windows 文件转 Unix）
tr -s ' ' < a.txt                  # 压缩连续空格为单个
paste a.txt b.txt                  # 按行拼接两个文件
xargs -n 1 echo < list.txt         # 把输入逐行作为参数执行
find . -name "*.log" | xargs ls -lh    # 把查找结果作为参数
find . -name "*.log" -print0 | xargs -0 rm -f   # 安全处理含空格的文件名
```

## 十四、软件包管理

```bash
# RHEL/CentOS 系（yum / dnf）
yum list installed                # 已安装包列表
yum list available                # 可用包
yum info nginx                    # 包信息
yum install nginx                 # 安装
yum remove nginx                  # 卸载
yum update                         # 全量更新（生产环境慎用）
yum update nginx                  # 只更新某包
yum search mysql                  # 按关键词搜
yum provides */ss                 # 反查哪个包提供某命令
yum history                       # 变更历史（回滚用）
rpm -qa | grep mysql              # rpm 库查询
rpm -qi nginx                     # 包详情
rpm -ql nginx                     # 包安装了哪些文件
rpm -qf /etc/my.cnf               # 某文件属于哪个包

# Debian/Ubuntu 系（apt）
apt update                        # 刷新软件源索引（不装包）
apt install nginx
apt remove nginx
apt purge nginx                   # 卸载并删配置
apt upgrade
apt search mysql
apt show nginx
dpkg -l | grep nginx
dpkg -L nginx
dpkg -S /etc/nginx/nginx.conf
```

> 注意 `yum update` / `apt upgrade` 会升级内核和大量依赖，可能引入不兼容；生产环境应先在测试环境验证，并在变更窗口执行。

## 十五、定时任务

```bash
crontab -l          # 查看当前用户的定时任务
crontab -e          # 编辑（默认 vi）
crontab -r          # 清空（危险）
crontab -u xtpeach -l   # root 查看指定用户的任务

systemctl status crond    # 确认服务运行（RHEL 系为 crond，Debian 系为 cron）
```

crontab 每行 5 个时间字段 + 命令：

```text
# 分 时 日 月 周  命令
*/5 * * * *   /usr/local/bin/check.sh >> /var/log/check.log 2>&1
0 2 * * *     /usr/local/bin/backup.sh
30 3 * * 0     /usr/local/bin/weekly.sh        # 每周日 3:30
0 0 1 * *      /usr/local/bin/monthly.sh       # 每月 1 号 0 点
```

常用写法：

- `*` 表示每个可能的值；`*/5` 表示每 5 个单位；`1-5` 表示范围；`1,3,5` 表示枚举。
- **重定向一定要写**（`>> log 2>&1`），否则输出会变成邮件或被丢弃。
- 脚本必须用**绝对路径**（crontab 的 `PATH` 很短，只有 `/usr/bin:/bin`）。
- 脚本要有执行权限：`chmod +x script.sh`。

```text
crontab 一行的结构（5 个时间字段 + 命令）

  ┌──────┬──────┬──────┬──────┬──────┬────────────────────────┐
  │ 分钟 │ 小时 │  日  │  月  │  周  │ 命令                   │
  │ 0-59 │ 0-23 │ 1-31 │ 1-12 │ 0-6  │                        │
  └──────┴──────┴──────┴──────┴──────┴────────────────────────┘
     *      *      *      *      *     /usr/local/bin/x.sh

  */5 * * * *     每 5 分钟
  0 2 * * *       每天 2:00
  30 3 * * 0      每周日 3:30
  0 0 1 * *       每月 1 号 0 点
  0 9 * * 1-5     工作日 9:00（周一到周五）
  0 */2 * * *     每 2 小时

  符号：* 任意   */N 每 N 单位   A-B 范围   A,B,C 枚举

  ⚠ 三个必查点：
    1. 命令用绝对路径（crontab 的 PATH 只有 /usr/bin:/bin）
    2. 脚本要有执行权限（chmod +x）
    3. 重定向要写全（>> log 2>&1），否则输出变邮件或被丢弃
```

图解说明：

- 五个字段从左到右是「分、时、日、月、周」，记忆口诀是「分时日月周」；周字段 `0` 和 `7` 都表示周日。
- 「日」和「周」同时指定时是**或**关系（不是与），所以 `0 0 1 * 1` 的含义是「每月 1 号 **或** 每周一」，容易误判。
- 定时任务「没执行」最常见的三个原因是：路径不是绝对路径、脚本没有执行权限、输出没重定向导致报错被丢弃。
- 排查时看 `/var/log/cron`（RHEL 系）或 `journalctl -u cron`（Debian 系）确认任务是否被调度。

## 十六、vim 快速上手（改配置必备）

```bash
vi /etc/my.cnf      # 打开
i                  # 进入插入模式（insert）
ESC                # 回到普通模式
:w                 # 保存
:q                 # 退出
:wq                # 保存并退出
:q!                # 不保存强制退出（改错了想放弃时用）
/keyword           # 向下搜索
n / N              # 下一个 / 上一个匹配
:set nu            # 显示行号
gg / G             # 跳到文件首 / 尾
dd                 # 删除当前行
yy / p             # 复制当前行 / 粘贴
u                  # 撤销
:%s/old/new/g      # 全文替换
```

记住「`i` 进入编辑、`ESC` 退出编辑、`:wq` 保存退出、`:q!` 放弃退出」这四个，就能应付绝大多数场景。

## 十六·补、常用命令速查表

| 场景 | 命令 | 说明 |
| --- | --- | --- |
| 我在哪 | `pwd` | 当前工作目录 |
| 这里有什么 | `ls -la` | 含隐藏文件与权限 |
| 文件多大 | `du -sh dir` / `ls -lh` | 目录占用 / 单文件大小 |
| 磁盘还剩多少 | `df -h` | 各挂载点使用率 |
| 谁在跑 | `ps -ef` / `pgrep -a xxx` | 全量进程 / 按名查 |
| 谁占了 CPU | `top` | 按 `M` 切内存，`1` 看每核 |
| 谁占了端口 | `ss -lntp` / `lsof -i :3306` | 监听端口与占用进程 |
| 谁占了内存 | `free -h` | 内存与 swap |
| 服务的日志 | `journalctl -u xxx -f` | 实时跟踪 systemd 服务日志 |
| 跟日志 | `tail -f app.log` | 实时跟踪追加内容 |
| 找关键字 | `grep -rn "kw" /etc/` | 递归带行号搜索 |
| 找文件 | `find / -name "*.log" 2>/dev/null` | 实时遍历，忽略权限报错 |
| 查命令在哪 | `command -v xxx` / `which -a xxx` | 实际生效 / 所有同名 |
| 看网卡与 IP | `ip addr` | 替代 `ifconfig` |
| 测连通性 | `ping -c 4 host` | 同时验证 DNS |
| 测端口通不通 | `nc -zv host 3306` | 不建完整连接 |
| 看路由 | `ip route` | 含默认网关 |
| 传文件 | `scp a.txt user@host:/tmp/` | 基于 SSH |
| 打包备份 | `tar -czvf bak.tar.gz /data` | 打包 + gzip |
| 看包属于谁 | `rpm -qf /etc/my.cnf` / `dpkg -S file` | 反查文件所属包 |
| 服务状态 | `systemctl status xxx` | 运行与自启状态 |

### 常见故障的排查路径

```mermaid
flowchart TD
    A["服务/程序异常"] --> B{"进程还在吗?"}
    B -->|"不在"| C["systemctl status xxx<br/>看退出码与最后日志"]
    B -->|"在"| D{"端口在监听吗?"}
    C --> C1["journalctl -u xxx -n 100<br/>看报错栈"]
    C1 --> C2{"配置/权限/依赖哪一类?"}
    C2 -->|"配置"| C3["检查配置文件语法<br/>nginx -t / mysqld --validate"]
    C2 -->|"权限"| C4["ls -ld 目录 / ls -l 文件<br/>属主与权限位"]
    C2 -->|"依赖"| C5["ldd 可执行文件<br/>磁盘是否写满 df -h"]
    D -->|"没监听"| E["ss -lntp 看是否换了端口<br/>或启动参数未生效"]
    D -->|"在监听"| F{"本机能访问吗?"}
    F -->|"不能"| G["curl 127.0.0.1:端口<br/>应用层问题"]
    F -->|"能"| H{"外部能访问吗?"}
    H -->|"不能"| I["防火墙 firewalld/iptables<br/>安全组 / 监听地址是否 127.0.0.1"]
    H -->|"能"| J["问题在客户端<br/>DNS / 凭据 / 网络策略"]
    E --> I
```

图解说明：

- 排查顺序是「**由内向外**」：进程 → 端口 → 本机访问 → 外部访问 → 客户端，每一层都能把问题范围切掉一半。
- 「进程在但端口没监听」通常是启动参数或配置里的监听地址问题；「本机能访问但外部不能」几乎总是防火墙或安全组。
- `ss -lntp` 是最省事的第一条命令：它同时告诉你端口有没有在听、是哪个进程在听、监听的是 `0.0.0.0` 还是 `127.0.0.1`。
- `127.0.0.1` 只监听本机是常见坑：服务看起来「起来了」，外部却连不上。

## 十七、自查清单：命令执行前问自己

- [ ] 我理解这条命令会做什么吗？（不确定先 `man` 或 `--help`）
- [ ] 是否需要 root / sudo 权限？
- [ ] 目标路径写对了吗？（`pwd`、`ls` 复核）
- [ ] 涉及删除/覆盖时，是否已备份或已用 `ls`/`-print` 预览范围？
- [ ] 涉及远程主机时，是否是只读操作？写操作是否已获授权？
- [ ] 是否需要先在测试环境验证？
- [ ] 执行结果是否需要记录到日志/变更单？

## 十八、小结

- 原笔记命令 `dmidecode | grep "System Information" -A9 | egrep "Manufacturer|Product|Serial"` 通过「DMI 段落定位 + 上下文 + 关键词筛选」三段管道，快速拿到服务器厂商、型号、序列号，是资产盘点的常用写法；`dmidecode` 需 root，`egrep` 建议换成 `grep -E`。
- 高频指令按主题分为：文件目录、查看搜索、进程资源、用户权限、网络、压缩归档、磁盘挂载、服务系统。
- 真正的效率来自**管道与重定向的组合**：`sort | uniq -c | sort -rn`、`du -sh * | sort -h`、`tail -f | grep` 等。
- 现代系统优先用 `ss`/`ip`/`systemctl`/`journalctl`，老命令（`netstat`/`ifconfig`/`service`/`chkconfig`）逐渐被淘汰，**以具体发行版与版本为准**。
- 安全底线：`rm -rf`、`chmod 777`、`kill -9`、直接编辑 `/etc/sudoers` 这四类操作务必二次确认；执行前先备份、先 `--help`、先 dry-run。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
