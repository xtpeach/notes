---
title: Linux常用命令
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux常用命令

Linux常用命令

> **一句话**：这份速查表按「系统信息 → 开关机 → 文件目录 → 搜索 → 挂载 → 磁盘 → 用户 → 权限 → 特殊属性 → 压缩 → RPM → YUM」十二类组织；原文命令全部保留，本篇补上原理、参数释义与正确写法。

## 1. 基本命令

```bash
uname -m 显示机器的处理器架构
uname -r 显示正在使用的内核版本
dmidecode -q 显示硬件系统部件
(SMBIOS / DMI) hdparm -i /dev/hda 罗列一个磁盘的架构特性
hdparm -tT /dev/sda 在磁盘上执行测试性读取操作系统信息
arch 显示机器的处理器架构
uname -m 显示机器的处理器架构
uname -r 显示正在使用的内核版本
dmidecode -q 显示硬件系统部件 - (SMBIOS / DMI)
hdparm -i /dev/hda 罗列一个磁盘的架构特性
hdparm -tT /dev/sda 在磁盘上执行测试性读取操作
cat /proc/cpuinfo 显示CPU info的信息
cat /proc/interrupts 显示中断
cat /proc/meminfo 校验内存使用
cat /proc/swaps 显示哪些swap被使用
cat /proc/version 显示内核的版本
cat /proc/net/dev 显示网络适配器及统计
cat /proc/mounts 显示已加载的文件系统
lspci -tv 罗列 PCI 设备
lsusb -tv 显示 USB 设备
date 显示系统日期
cal 2007 显示2007年的日历表
date 041217002007.00 设置日期和时间 - 月日时分年.秒
clock -w 将时间修改保存到 BIOS
```

## 2. 关机

```bash
shutdown -h now 关闭系统(1)
init 0 关闭系统(2)
telinit 0 关闭系统(3)
shutdown -h hours:minutes & 按预定时间关闭系统
shutdown -c 取消按预定时间关闭系统
shutdown -r now 重启(1)
reboot 重启(2)
logout 注销
```

## 3. 文件和目录

```bash
cd /home 进入 '/ home' 目录'
cd .. 返回上一级目录
cd ../.. 返回上两级目录
cd 进入个人的主目录
cd ~user1 进入个人的主目录
cd - 返回上次所在的目录
pwd 显示工作路径
ls 查看目录中的文件
ls -F 查看目录中的文件
ls -l 显示文件和目录的详细资料
ls -a 显示隐藏文件
ls *[0-9]* 显示包含数字的文件名和目录名
tree 显示文件和目录由根目录开始的树形结构(1)
lstree 显示文件和目录由根目录开始的树形结构(2)
mkdir dir1 创建一个叫做 'dir1' 的目录'
mkdir dir1 dir2 同时创建两个目录
mkdir -p /tmp/dir1/dir2 创建一个目录树
rm -f file1 删除一个叫做 'file1' 的文件'
rmdir dir1 删除一个叫做 'dir1' 的目录'
rm -rf dir1 删除一个叫做 'dir1' 的目录并同时删除其内容
rm -rf dir1 dir2 同时删除两个目录及它们的内容
mv dir1 new_dir 重命名/移动 一个目录
cp file1 file2 复制一个文件
cp dir/* . 复制一个目录下的所有文件到当前工作目录
cp -a /tmp/dir1 . 复制一个目录到当前工作目录
cp -a dir1 dir2 复制一个目录
ln -s file1 lnk1 创建一个指向文件或目录的软链接
ln file1 lnk1 创建一个指向文件或目录的物理链接
touch -t 0712250000 file1 修改一个文件或目录的时间戳 - (YYMMDDhhmm)
file file1 outputs the mime type of the file as text
iconv -l 列出已知的编码
iconv -f fromEncoding -t toEncoding inputFile > outputFile creates a new from the given input file by assuming it is encoded in fromEncoding and converting it to toEncoding.
find . -maxdepth 1 -name *.jpg -print -exec convert "{}" -resize 80x60 "thumbs/{}" \; batch resize files in the current directory and send them to a thumbnails directory (requires convert from Imagemagick)
```

## 4. 文件搜索

```bash
find / -name file1 从 '/' 开始进入根文件系统搜索文件和目录
find / -user user1 搜索属于用户 'user1'的文件和目录
find /home/user1 -name \*.bin 在目录 '/ home/user1' 中搜索带有'.bin' 结尾的文件
find /usr/bin -type f -atime +100 搜索在过去100天内未被使用过的执行文件
find /usr/bin -type f -mtime -10 搜索在10天内被创建或者修改过的文件
find / -name \*.rpm -exec chmod 755 '{}' \; 搜索以 '.rpm' 结尾的文件并定义其权限
find / -xdev -name \*.rpm 搜索以 '.rpm' 结尾的文件，忽略光驱、捷盘等可移动设备
locate \*.ps 寻找以 '.ps' 结尾的文件 - 先运行 'updatedb' 命令
whereis halt 显示一个二进制文件、源码或man的位置
which halt 显示一个二进制文件或可执行文件的完整路径
```

## 5. 挂载一个文件系统

```bash
mount /dev/hda2 /mnt/hda2 挂载一个叫做hda2的盘 - 确定目录 '/ mnt/hda2' 已经存在
umount /dev/hda2 卸载一个叫做hda2的盘 - 先从挂载点 '/ mnt/hda2' 退出
fuser -km /mnt/hda2 当设备繁忙时强制卸载
umount -n /mnt/hda2 运行卸载操作而不写入 /etc/mtab 文件- 当文件为只读或当磁盘写满时非常有用
mount /dev/fd0 /mnt/floppy 挂载一个软盘
mount /dev/cdrom /mnt/cdrom 挂载一个cdrom或dvdrom
mount /dev/hdc /mnt/cdrecorder 挂载一个cdrw或dvdrom
mount /dev/hdb /mnt/cdrecorder 挂载一个cdrw或dvdrom
mount -o loop file.iso /mnt/cdrom 挂载一个文件或ISO镜像文件
mount -t vfat /dev/hda5 /mnt/hda5 挂载一个Windows FAT32文件系统
mount /dev/sda1 /mnt/usbdisk 挂载一个usb 捷盘或闪存设备
mount -t smbfs -o username=user,password=pass //WinClient/share /mnt/share 挂载一个windows网络共享
```

## 6. 磁盘空间

```bash
df -h 显示已经挂载的分区列表
ls -lSr |more 以尺寸大小排列文件和目录
du -sh dir1 估算目录 'dir1' 已经使用的磁盘空间'
du -sk * | sort -rn 以容量大小为依据依次显示文件和目录的大小
rpm -q -a --qf '%10{SIZE}t%{NAME}n' | sort -k1,1n 以大小为依据依次显示已安装的rpm包所使用的空间 (fedora, redhat类系统)
dpkg-query -W -f='${Installed-Size;10}t${Package}n' | sort -k1,1n 以大小为依据显示已安装的deb包所使用的空间 (ubuntu, debian类系统)
```

## 7. 用户和群组

```bash
groupadd group_name 创建一个新用户组
groupdel group_name 删除一个用户组
groupmod -n new_group_name old_group_name 重命名一个用户组
useradd -c "Name Surname " -g admin -d /home/user1 -s /bin/bash user1 创建一个属于 "admin" 用户组的用户
useradd user1 创建一个新用户
userdel -r user1 删除一个用户 ( '-r' 排除主目录)
usermod -c "User FTP" -g system -d /ftp/user1 -s /bin/nologin user1 修改用户属性
passwd 修改口令
passwd user1 修改一个用户的口令 (只允许root执行)
chage -E 2005-12-31 user1 设置用户口令的失效期限
pwck 检查 '/etc/passwd' 的文件格式和语法修正以及存在的用户
grpck 检查 '/etc/passwd' 的文件格式和语法修正以及存在的群组
newgrp group_name 登陆进一个新的群组以改变新创建文件的预设群组
```

## 8. 文件的权限，使用"+"设置权限，使用"-"用于取消

```bash
ls -lh 显示权限
ls /tmp | pr -T5 -W$COLUMNS 将终端划分成5栏显示
chmod ugo+rwx directory1 设置目录的所有人(u)、群组(g)以及其他人(o)以读（r ）、写(w)和执行(x)的权限
chmod go-rwx directory1 删除群组(g)与其他人(o)对目录的读写执行权限
chown user1 file1 改变一个文件的所有人属性
chown -R user1 directory1 改变一个目录的所有人属性并同时改变改目录下所有文件的属性
chgrp group1 file1 改变文件的群组
chown user1:group1 file1 改变一个文件的所有人和群组属性
find / -perm -u+s 罗列一个系统中所有使用了SUID控制的文件
chmod u+s /bin/file1 设置一个二进制文件的 SUID 位 - 运行该文件的用户也被赋予和所有者同样的权限
chmod u-s /bin/file1 禁用一个二进制文件的 SUID位
chmod g+s /home/public 设置一个目录的SGID 位 - 类似SUID ，不过这是针对目录的
chmod g-s /home/public 禁用一个目录的 SGID 位
chmod o+t /home/public 设置一个文件的 STIKY 位 - 只允许合法所有人删除文件
chmod o-t /home/public 禁用一个目录的 STIKY 位
chmod +x 文件路径 为所有者、所属组和其他用户添加执行的权限
chmod -x 文件路径 为所有者、所属组和其他用户删除执行的权限
chmod u+x 文件路径 为所有者添加执行的权限
chmod g+x 文件路径 为所属组添加执行的权限
chmod o+x 文件路径 为其他用户添加执行的权限
chmod ug+x 文件路径 为所有者、所属组添加执行的权限
chmod =wx 文件路径 为所有者、所属组和其他用户添加写、执行的权限，取消读权限
chmod ug=wx 文件路径 为所有者、所属组添加写、执行的权限，取消读权限
```

## 9. 文件的特殊属性 ，使用 "+" 设置权限，使用 "-" 用于取消

```bash
chattr +a file1 只允许以追加方式读写文件
chattr +c file1 允许这个文件能被内核自动压缩/解压
chattr +d file1 在进行文件系统备份时，dump程序将忽略这个文件
chattr +i file1 设置成不可变的文件，不能被删除、修改、重命名或者链接
chattr +s file1 允许一个文件被安全地删除
chattr +S file1 一旦应用程序对这个文件执行了写操作，使系统立刻把修改的结果写到磁盘
chattr +u file1 若文件被删除，系统会允许你在以后恢复这个被删除的文件
lsattr 显示特殊的属性
```

## 10. 打包和压缩文件

```bash
bunzip2 file1.bz2 解压一个叫做 'file1.bz2'的文件
bzip2 file1 压缩一个叫做 'file1' 的文件
gunzip file1.gz 解压一个叫做 'file1.gz'的文件
gzip file1 压缩一个叫做 'file1'的文件
gzip -9 file1 最大程度压缩
rar a file1.rar test_file 创建一个叫做 'file1.rar' 的包
rar a file1.rar file1 file2 dir1 同时压缩 'file1', 'file2' 以及目录 'dir1'
rar x file1.rar 解压rar包
unrar x file1.rar 解压rar包
tar -cvf archive.tar file1 创建一个非压缩的 tarball
tar -cvf archive.tar file1 file2 dir1 创建一个包含了 'file1', 'file2' 以及目录 'dir1'的档案文件
tar -tf archive.tar 显示一个包中的内容
tar -xvf archive.tar 释放一个包
tar -xvf archive.tar -C /tmp 将压缩包释放到 /tmp目录下
tar -cvfj archive.tar.bz2 dir1 创建一个bzip2格式的压缩包
tar -xvfj archive.tar.bz2 解压一个bzip2格式的压缩包
tar -cvfz archive.tar.gz dir1 创建一个gzip格式的压缩包
tar -xvfz archive.tar.gz 解压一个gzip格式的压缩包
zip file1.zip file1 创建一个zip格式的压缩包
zip -r file1.zip file1 file2 dir1 将几个文件和目录同时压缩成一个zip格式的压缩包
unzip file1.zip 解压一个zip格式压缩包
```

## 11. RPM 包

```bash
rpm -ivh package.rpm 安装一个rpm包
rpm -ivh --nodeeps package.rpm 安装一个rpm包而忽略依赖关系警告
rpm -U package.rpm 更新一个rpm包但不改变其配置文件
rpm -F package.rpm 更新一个确定已经安装的rpm包
rpm -e package_name.rpm 删除一个rpm包
rpm -qa 显示系统中所有已经安装的rpm包
rpm -qa | grep httpd 显示所有名称中包含 "httpd" 字样的rpm包
rpm -qi package_name 获取一个已安装包的特殊信息
rpm -qg "System Environment/Daemons" 显示一个组件的rpm包
rpm -ql package_name 显示一个已经安装的rpm包提供的文件列表
rpm -qc package_name 显示一个已经安装的rpm包提供的配置文件列表
rpm -q package_name --whatrequires 显示与一个rpm包存在依赖关系的列表
rpm -q package_name --whatprovides 显示一个rpm包所占的体积
rpm -q package_name --scripts 显示在安装/删除期间所执行的脚本l
rpm -q package_name --changelog 显示一个rpm包的修改历史
rpm -qf /etc/httpd/conf/httpd.conf 确认所给的文件由哪个rpm包所提供
rpm -qp package.rpm -l 显示由一个尚未安装的rpm包提供的文件列表
rpm --import /media/cdrom/RPM-GPG-KEY 导入公钥数字证书
rpm --checksig package.rpm 确认一个rpm包的完整性
rpm -qa gpg-pubkey 确认已安装的所有rpm包的完整性
rpm -V package_name 检查文件尺寸、 许可、类型、所有者、群组、MD5检查以及最后修改时间
rpm -Va 检查系统中所有已安装的rpm包- 小心使用
rpm -Vp package.rpm 确认一个rpm包还未安装
rpm2cpio package.rpm | cpio --extract --make-directories *bin* 从一个rpm包运行可执行文件
rpm -ivh /usr/src/redhat/RPMS/`arch`/package.rpm 从一个rpm源码安装一个构建好的包
rpmbuild --rebuild package_name.src.rpm 从一个rpm源码构建一个 rpm 包
```

## 12. YUM 软件包升级器

```bash
yum install package_name 下载并安装一个rpm包
yum localinstall package_name.rpm 将安装一个rpm包，使用你自己的软件仓库为你解决所有依赖关系
yum update package_name.rpm 更新当前系统中所有安装的rpm包
yum update package_name 更新一个rpm包
yum remove package_name 删除一个rpm包
yum list 列出当前系统中安装的所有包
yum search package_name 在rpm仓库中搜寻软件包
yum clean packages 清理rpm缓存删除下载的包
yum clean headers 删除所有头文件
yum clean all 删除所有缓存的包和头文件
```

---

## 一、背景与使用说明

这份笔记整理自一份流传很广的"Linux 常用命令速查表"。它覆盖了运维与开发日常接触最多的十二类操作：系统信息、开关机、文件目录、文件搜索、挂载、磁盘空间、用户群组、权限、特殊属性、压缩打包、RPM、YUM。

原表的价值在于"覆盖面全"，但直接当手册用会遇到三个问题：

1. **只有结论没有解释**：知道 `find / -xdev` 能跳过可移动设备，却不知道为什么。
2. **部分写法已过时或存在笔误**：例如 `mount -t smbfs` 早已被 `-t cifs` 取代；`rpm -e package_name.rpm` 中的 `.rpm` 后缀应去掉。
3. **缺少现代替代方案**：`netstat` 之于 `ss`、`yum` 之于 `dnf`、`init` 之于 `systemctl`，新系统上老命令可能根本不存在。

因此本篇在**完整保留原文全部命令**的基础上，补上原理说明、参数释义、输出解读、正确写法与注意事项。需要留意的是：**不同发行版、不同版本的参数与默认行为可能存在差异，涉及版本敏感的内容请以实际环境为准。**

### 1.1 十二类命令全景脑图

```mermaid
mindmap
  root((Linux 常用命令 12 类))
    1 系统与硬件
      uname / arch
      cat /proc/cpuinfo /meminfo
      lspci / lsusb
      dmidecode / hdparm
      date / cal
    2 关机与重启
      shutdown -h/-r/-c
      init 0 / telinit 0
      reboot / logout
    3 文件与目录
      cd / pwd / ls
      mkdir / rmdir / rm
      cp / mv / ln
      touch / file / iconv
    4 文件搜索
      find 实时遍历
      locate 索引查询
      which / whereis
    5 挂载文件系统
      mount / umount
      fuser 强制卸载
      /etc/fstab 开机挂载
    6 磁盘空间
      df 分区使用率
      du 目录占用
      rpm/dpkg 包体积
    7 用户与群组
      useradd / usermod / userdel
      groupadd / groupdel
      passwd / chage
    8 文件权限
      chmod 符号法/数字法
      chown / chgrp
      SUID / SGID / Sticky
      umask
    9 特殊属性
      chattr a/i/c/d/s/S/u
      lsattr
    10 打包压缩
      tar 打包
      gzip / bzip2 / xz
      zip / rar
    11 RPM 包
      rpm -i/-U/-e/-q/-V
      rpm2cpio / rpmbuild
    12 YUM 升级器
      yum install/remove/update
      yum search/list/clean
```

图解说明：

- 十二个主题就是原文十二节的顺序，从「看系统」到「管软件」，覆盖了运维的主要操作面。
- 第 7、8、9 节是**同一套权限体系的三层**：谁能用（用户/群组）→ 能做什么（rwx + 特殊位）→ 连 root 都不能做什么（chattr 属性）。
- 第 11、12 节是**同一套包管理的两层**：`rpm` 管单个包（不解决依赖），`yum`/`dnf` 管仓库与依赖。
- 现代系统上有对应的新工具：`netstat`→`ss`、`ifconfig`→`ip`、`init`→`systemctl`、`yum`→`dnf`，老命令可能根本没装。

## 二、核心概念速览

### 2.1 命令的通用结构

```text
命令名 [选项] [参数...]
```

- **选项（option）**以 `-` 或 `--` 开头。短选项可合并（`-lSr` = `-l -S -r`），长选项一般不能合并（`--maxdepth 1`）。
- **带值选项**会消费后面一个参数，如 `find -maxdepth 1`、`tar -f x.tar`，顺序不当是常见错误来源。
- `--` 用于表示"选项结束"，之后的内容一律当作参数（处理以 `-` 开头的文件名时必须用）。
- `man 命令` 查看手册，`命令 --help` 查看简要帮助，`tldr 命令`（若安装）看示例。

```text
命令名   [选项]        [参数...]
  │        │              └── 作用对象：文件、目录、路径、用户名……
  │        └───────────────── 以 - 或 -- 开头；短选项可合并，长选项不能
  └────────────────────────── 要执行什么

三种写法对比
  tar -czf a.tar.gz dir      粘连短选项：-c -z -f（最常见，短）
  tar -c -z -f a.tar.gz dir  分开写：最清晰，不易错
  tar --create --gzip --file=a.tar.gz dir   长选项：最易读，脚本里推荐

带值选项会「吃掉」后面一个参数（顺序错了就出事故）
  find . -maxdepth 1 -name '*.log'    ✓ -maxdepth 的值是 1
  tar -cfz a.tar.gz dir               ✗ -f 的值变成了 z，归档名变成 "z"
  find . -name *.log                  ✗ 没加引号，shell 先展开通配符

-- 的作用：告诉命令「选项到此结束」
  rm -- -weird-name        删除名为 -weird-name 的文件
  grep -- -v file          搜索字面量 "-v"
```

图解说明：

- 记住一条规则就能避免大部分「参数写错」事故：**带值选项后面紧跟的那个词是它的值**，`-f`、`-maxdepth`、`-o`、`-C` 都属于这一类。
- 短选项可以粘连（`-lSr` = `-l -S -r`）但**长选项不能合并**，且粘连时带值选项必须放最后（`-czf 归档名`）。
- 通配符（`*`、`?`）由 **shell 先展开**，不是命令自己展开 —— 所以 `find -name *.log` 会先被当前目录的 `.log` 文件替换，必须加引号或转义。
- `--` 是处理「以 `-` 开头的文件名」的唯一办法，脚本里删文件时写 `rm -- "$f"` 更安全。

### 2.2 Linux 的权限模型

理解第 7、8、9 节的前提是三个概念：

- **属主（user，u）**、**属组（group，g）**、**其他人（others，o）**；
- **读 r（4）、写 w（2）、执行 x（1）**；
- **SUID、SGID、Sticky** 三个特殊位。

`ls -l` 输出示例：

```text
-rwxr-xr-x  1 root root  51200 Mar 26 20:16 start.sh
drwxrwxrwt  2 root root   4096 Mar 26 20:16 tmp
-rwsr-xr-x  1 root root  32768 Mar 26 20:16 passwd
```

第 1 列拆解：`-`（普通文件）/ `d`（目录）/ `l`（软链接），随后三组 `rwx` 依次是 u、g、o 的权限；第 10 位之后出现的 `s`/`t` 就是特殊位。

八进制表示：`rwx` = 4+2+1 = 7，`rw-` = 6，`r-x` = 5，`r--` = 4，`---` = 0。所以 `chmod 755` 等价于 `u=rwx,go=rx`。

```text
ls -l 首列 10 个字符的完整拆解（含特殊位）

  位：  1    2 3 4    5 6 7    8 9 10
       ┌─┐  ┌─────┐  ┌─────┐  ┌─────┐
  示例 │ │  │ r w x │  │ r - x │  │ r - - │
       └─┘  └─────┘  └─────┘  └─────┘
        │      │         │         └── others  其他人
        │      │         └──────────── group    属组
        │      └────────────────────── user     属主
        └───────────────────────────── 类型：- 文件 / d 目录 / l 软链接
                                              b 块设备 / c 字符设备 / s 套接字

  特殊位落在「执行位」上：
    属主的 x 位 → SUID：显示 s（有执行权限）或 S（无执行权限）
    属组的 x 位 → SGID：显示 s 或 S
    其他的 x 位 → Sticky：显示 t 或 T
    大写字母 = 特殊位已设但执行位缺失 → 需要警惕

  数字法对照
    r=4  w=2  x=1        rwx=7   rw-=6   r-x=5   r--=4   ---=0
    特殊位在前面加一位：SUID=4  SGID=2  Sticky=1
      4755 = SUID + rwxr-xr-x      2755 = SGID + rwxr-xr-x
      1777 = Sticky + rwxrwxrwx    644  = rw-r--r--（普通文件）
```

图解说明：

- 首列拆成 **1 + 3 + 3 + 3**：第 1 位是文件类型，之后三组依次是属主、属组、其他人的 `rwx`。
- 特殊位（SUID/SGID/Sticky）**借用执行位的位置**显示，所以 `rwsr-xr-x` 里属主的 `x` 变成了 `s`。
- 大写 `S`/`T` 表示「特殊位已设置但没有执行权限」—— 这种状态通常意味着配置有误或被刻意用来做防护，审计时应重点关注。
- 数字法里特殊位是**第四位**（最高位）：`4` = SUID、`2` = SGID、`1` = Sticky，所以 `chmod 4755` 才是「SUID + 755」。

### 2.3 文件系统与挂载

Linux 没有"盘符"，一切文件都在一棵从 `/` 开始的树里。磁盘分区、光盘、U 盘、网络共享都需要**挂载（mount）**到某个目录（挂载点）才能访问。

- 设备名约定：`/dev/hda`、`/dev/hdb`（旧 IDE 盘）、`/dev/sda`、`/dev/sdb`（SATA/SCSI/USB），分区加数字如 `/dev/sda1`。
- 挂载信息记录在 `/etc/fstab`（开机自动挂载）与 `/etc/mtab`（当前挂载表，系统自动维护）。
- 现代系统上 `/etc/mtab` 通常是指向 `/proc/self/mounts` 的符号链接。

```text
Linux 的「一棵文件树」—— 没有盘符，设备必须挂载才能访问

                        /  （根）
        ┌───────────────┼───────────────┬──────────────┐
       bin             etc             var            mnt（挂载点）
        │               │               │              │
   (指向/usr/bin)   nginx/my.cnf     log/lib        ├── hda2 ◄── /dev/hda2 分区
        │                               │          ├── cdrom ◄── /dev/cdrom 光盘
       usr                             home         └── share ◄── //WinClient/share
        │                               │
   bin sbin local lib                user1/user2

  未挂载的设备 = 裸设备文件（/dev/sdb1 只是一个节点，访问不到里面的文件）
  挂载 = 把设备「接」到树上的某个目录（挂载点），该目录原有内容被暂时遮住

  /etc/fstab  → 开机自动挂载的清单（写错会导致系统起不来，改完必须 mount -a 验证）
  /etc/mtab   → 当前挂载表，系统自动维护（现代系统是指向 /proc/self/mounts 的链接）
```

图解说明：

- Linux 没有 C:、D: 这样的盘符，**一切都在从 `/` 开始的一棵树里**；磁盘分区、光盘、U 盘、网络共享都要先挂载（mount）到某个目录才能访问。
- 挂载点是**目录**，必须事先存在（`mkdir -p /mnt/xxx`）；挂载后该目录原有内容被暂时遮住，卸载后恢复。
- `/etc/fstab` 是开机自动挂载清单，**改完必须 `mount -a` 验证** —— 写错会导致系统卡在启动阶段。
- 设备名约定：`/dev/hdX`（旧 IDE）、`/dev/sdX`（SATA/SCSI/USB），分区加数字（`/dev/sda1`）；现代系统更推荐用 `blkid` 查到的 UUID 写进 fstab，避免设备名漂移。

### 2.4 包管理

- **RPM 系**（RHEL、CentOS、Fedora、openEuler）：底层 `rpm`，高层 `yum`（RHEL 8+ 为 `dnf`，`yum` 仍是其兼容别名）。
- **DEB 系**（Debian、Ubuntu）：底层 `dpkg`，高层 `apt`/`apt-get`/`aptitude`。

底层工具只管单个包、不自动解决依赖；高层工具负责从软件仓库（repository）解析依赖并下载。

```mermaid
flowchart TD
    subgraph RPM["RPM 系（RHEL / CentOS / Fedora / openEuler）"]
        R1["高层：yum / dnf<br/>解析依赖 + 仓库下载"]
        R2["底层：rpm<br/>单包安装 / 查询 / 校验"]
        R3["软件仓库 repo<br/>CentOS-Base / EPEL …"]
        R1 --> R3
        R1 --> R2
    end
    subgraph DEB["DEB 系（Debian / Ubuntu）"]
        D1["高层：apt / apt-get / aptitude<br/>解析依赖 + 仓库下载"]
        D2["底层：dpkg<br/>单包安装 / 查询"]
        D3["软件仓库<br/>main / universe …"]
        D1 --> D3
        D1 --> D2
    end
    R3 --> PKG1["xxx.rpm 包文件"]
    D3 --> PKG2["xxx.deb 包文件"]
    R2 --> FS["落到文件系统的文件"]
    D2 --> FS
    R1 --> N1["新系统：RHEL 8+ 的 yum 是 dnf 的兼容别名"]
    D1 --> N2["apt 正在逐步统一 apt-get / apt-cache"]
```

图解说明：

- 两层分工必须分清：**底层工具（`rpm`/`dpkg`）只管单个包、报错依赖就停**；**高层工具（`yum`/`dnf`/`apt`）负责从仓库解析依赖、批量下载、自动安装**。
- 所以「用 `rpm -ivh` 装包报依赖缺失」是正常现象 —— 那是 `yum install` 该干的活。
- 两系命令不可混用：Debian/Ubuntu 上没有 `rpm`/`yum`，RHEL 系上也没有 `apt`/`dpkg`。
- 仓库（repo）决定能装到什么版本：发行版官方源通常保守（版本旧但稳定），EPEL、第三方源提供更新的包，但也带来兼容与安全风险。

## 三、分节详解

### 3.1 第 1 节：基本命令（系统与硬件信息）

原文命令归为三类：

**（1）`uname` / `arch`：架构与内核**

```bash
uname -m     # 显示机器的处理器架构，如 x86_64、aarch64
uname -r     # 显示正在使用的内核版本，如 5.15.0-91-generic
uname -a     # 一次性输出全部字段
arch         # 显示机器的处理器架构，等价于 uname -m
```

`uname` 常用选项：`-s` 内核名、`-n` 主机名、`-v` 内核版本与编译信息、`-p` 处理器类型（部分系统不支持）。

**（2）`dmidecode` / `hdparm` / `lspci` / `lsusb`：硬件部件**

```bash
dmidecode -q          # 以简洁格式输出 SMBIOS/DMI 硬件信息
dmidecode -t memory   # 只看内存条
dmidecode -t bios     # 只看 BIOS
hdparm -i /dev/hda    # 罗列一个磁盘的架构特性
hdparm -tT /dev/sda   # 在磁盘上执行测试性读取操作（-t 缓冲读，-T 缓存读）
lspci -tv             # 罗列 PCI 设备，树形
lsusb -tv             # 显示 USB 设备，树形
```

`dmidecode` 需要 root。`-t` 之后的类型关键字（`bios`、`system`、`baseboard`、`processor`、`memory`、`chassis` 等）**以具体版本为准**。

`hdparm -tT` 的输出形如：

```text
Timing cached reads:   12000 MB in  2.00 seconds = 6000.00 MB/sec
Timing buffered disk reads:  400 MB in  3.01 seconds = 132.89 MB/sec
```

`-T` 测的是内核页缓存的读取速度（基本反映内存带宽），`-t` 测的是设备实际读取速度。**注意**：对挂载中的生产磁盘执行 `hdparm -tT` 会产生 I/O 压力，不要在业务高峰期运行。

**（3）`/proc` 伪文件：内核状态**

```bash
cat /proc/cpuinfo       # CPU 信息：型号、核数、flags
cat /proc/interrupts    # 中断统计
cat /proc/meminfo       # 内存使用详情
cat /proc/swaps         # 哪些 swap 被使用
cat /proc/version       # 内核版本（与 uname -v 类似）
cat /proc/net/dev       # 网络适配器及流量统计
cat /proc/mounts        # 已加载的文件系统
```

`/proc` 是内核状态的窗口，不占磁盘空间，读这些文件等价于查询内核数据结构。常用衍生命令：

```bash
nproc                        # CPU 核数（比 grep cpuinfo 方便）
free -m                      # 内存摘要
grep -c ^processor /proc/cpuinfo   # 逻辑 CPU 数
awk '/MemTotal/{print $2}' /proc/meminfo   # 总内存（KB）
```

**（4）`date` / `cal` / `clock`：时间**

```bash
date                        # 显示系统日期
cal 2007                    # 显示 2007 年的日历表
date 041217002007.00        # 设置日期和时间 —— 月日时分年.秒
clock -w                    # 将时间修改保存到 BIOS（硬件时钟）
```

`date 041217002007.00` 的格式是 `MMDDhhmmCCYY.ss`，即 04 月 12 日 17 时 00 分 2007 年 00 秒。这种紧凑写法极易看错，**更推荐带引号的字符串形式**：

```bash
date -s "2020-03-26 20:16:00"
date -s "20:16:00"
```

`clock -w` 等价于 `hwclock --systohc`（system to hardware clock），把系统时钟写回硬件时钟。

> 补充：现代系统上更推荐用 `timedatectl` 查看与设置时间与时区，详见本目录的《Linux<更新服务时间>》笔记。

### 3.2 第 2 节：关机与重启

原文：

```bash
shutdown -h now        # 关闭系统(1)
init 0                 # 关闭系统(2)
telinit 0              # 关闭系统(3)
shutdown -h hours:minutes &   # 按预定时间关闭系统
shutdown -c            # 取消按预定时间关闭系统
shutdown -r now        # 重启(1)
reboot                 # 重启(2)
logout                 # 注销
```

**参数说明**：

- `shutdown -h now`：`now` 表示立即执行，也可写 `+5`（5 分钟后）或 `23:00`（指定时刻）。`-h` = halt。
- `shutdown -h hours:minutes &`：加 `&` 让命令在后台运行，终端可以继续使用。
- `shutdown -c`：cancel，取消已计划的关机或重启。注意 `-c` 只能在倒计时阶段取消，已经开始停机后无效。
- `shutdown -r now`：`-r` = reboot。

**`init 0` 与 `telinit 0`**：

在传统 SysVinit 中，运行级别（runlevel）决定系统状态：`0` 关机、`1` 单用户、`2~4` 多用户（无 NFS）、`5` 图形界面、`6` 重启。`init 0` 让 init 切换到运行级别 0；`telinit` 是 `init` 的一个符号链接，用于通知 init 改变运行级别。

在 systemd 系统上，`init` 实际是 `systemd` 的链接，`init 0` 会被转成 `systemctl poweroff`，`init 6` 转成 `systemctl reboot`。因此它们仍然可用，但**新系统上推荐直接用 `systemctl`**：

```bash
systemctl poweroff
systemctl reboot
systemctl halt
systemctl suspend      # 挂起
systemctl hibernate    # 休眠
```

`halt` 与 `poweroff` 的区别：`halt` 只停止 CPU（部分系统会停机但不断电），`poweroff` 会向 ACPI 发送断电信号。

**`logout` 与 `exit`**：`logout` 退出登录 shell（仅对 login shell 有效），`exit` 退出当前 shell（含子 shell）。两者都只是结束会话，**不会关机**。

**给在线用户发提示**：

```bash
shutdown -h +10 "系统将于 10 分钟后停机维护，请保存数据"
wall "系统将于 10 分钟后停机维护"
```

**注意**：

- 需要 root 权限。
- 远程操作时先确认自己有带外登录手段（云控制台/IPMI），否则重启失败可能失联。
- 停机会让所有服务终止，先确认已摘流量、已通知相关方。

### 3.3 第 3 节：文件和目录

**（1）`cd` 与 `pwd`**

```bash
cd /home        # 进入 /home 目录
cd ..           # 返回上一级目录
cd ../..        # 返回上两级目录
cd              # 进入个人的主目录（$HOME）
cd ~user1       # 进入 user1 的主目录
cd -            # 返回上次所在的目录（并打印该目录）
pwd             # 显示工作路径
```

`cd -` 的实用价值在于两个目录之间来回切换（等价于 `$OLDPWD`）。

**（2）`ls`**

```bash
ls              # 查看目录中的文件
ls -F           # 追加类型标识：/ 目录、* 可执行、@ 软链接
ls -l           # 显示文件和目录的详细资料
ls -a           # 显示隐藏文件（以 . 开头）
ls *[0-9]*      # 显示包含数字的文件名和目录名（shell 通配符展开）
```

`ls -l` 输出的各列：权限、硬链接数、属主、属组、大小（字节）、最后修改时间、文件名。

常用补充选项：

```bash
ls -lh          # 大小以人类可读单位显示（K/M/G）
ls -lt          # 按修改时间排序（新的在前）
ls -lSr         # 按大小排序（小的在前，-S 降序、-r 反转）
ls -ld dir1     # 只看目录本身属性，不列出内容
ls -R           # 递归列出子目录
ls -i           # 显示 inode 号
ls --color=auto # 彩色输出（多数系统已默认开启）
```

`ls *[0-9]*` 中的通配符由 **shell** 展开，而非 `ls`：shell 会先在当前目录匹配所有文件名中含数字的文件，再把这些文件名作为参数传给 `ls`。

**（3）`tree` / `lstree`**

```bash
tree            # 显示文件和目录由根目录开始的树形结构(1)
lstree          # 显示文件和目录由根目录开始的树形结构(2)
```

`tree` 需要单独安装（`yum install tree` / `apt-get install tree`），常用选项：`-L 2` 限制层级、`-d` 只列目录、`-a` 含隐藏文件、`-h` 显示大小、`-I 'node_modules'` 忽略匹配项。

`lstree` 不是标准 GNU 工具。在部分老系统上它是 `tree` 的别名或独立实现；**现代系统上请直接用 `tree`**。

**（4）`mkdir` / `rmdir` / `rm`**

```bash
mkdir dir1               # 创建一个叫做 'dir1' 的目录
mkdir dir1 dir2          # 同时创建两个目录
mkdir -p /tmp/dir1/dir2  # 创建一个目录树（父目录不存在时一并创建）
rmdir dir1               # 删除一个叫做 'dir1' 的目录（必须为空）
rm -f file1              # 删除一个叫做 'file1' 的文件（-f 忽略不存在的文件，不提示）
rm -rf dir1              # 删除目录并同时删除其内容
rm -rf dir1 dir2         # 同时删除两个目录及它们的内容
```

`mkdir -p` 是最常用的形式：父目录已存在时也不会报错。

`rm` 的三个关键参数：

| 参数 | 含义 |
| --- | --- |
| `-r` / `-R` | 递归删除目录 |
| `-f` | 强制，不提示、不因文件不存在报错 |
| `-i` | 每次删除前交互确认（安全） |

**`rm -rf` 是最危险的命令之一**。几条自保习惯：

```bash
# 1. 先看要删什么（-i 逐个确认）
rm -rfi dir1

# 2. 用 ls 预演
ls -d /tmp/dir1/*

# 3. 变量为空时的保护（错误示例 vs 正确示例）
# rm -rf $DIR/          # 若 $DIR 为空，会变成 rm -rf /
rm -rf -- "${DIR:?}/"   # ${DIR:?} 在 DIR 为空时报错退出

# 4. 路径以 / 开头时格外警惕；不要写 rm -rf /* 或 rm -rf /

# 5. 生产环境用 mv 代替 rm（先移入回收目录，观察后再清）
mv dir1 /tmp/.trash/ && echo "已移入回收目录"
```

**（5）`mv` / `cp`**

```bash
mv dir1 new_dir       # 重命名/移动 一个目录
cp file1 file2        # 复制一个文件
cp dir/* .            # 复制一个目录下的所有文件到当前工作目录
cp -a /tmp/dir1 .     # 复制一个目录到当前工作目录
cp -a dir1 dir2       # 复制一个目录
```

`mv` 在**同一文件系统内**是改名的原子操作（只改目录项），跨文件系统时实际是"复制 + 删除"。

`cp -a`（archive）= `-dR --preserve=all`，递归并保留权限、时间戳、属主、软链接，是**备份目录的标准用法**。其他常用：

```bash
cp -r dir1 dir2       # 递归复制（不保留全部属性）
cp -p file1 file2     # 保留权限与时间戳
cp -i file1 file2     # 覆盖前确认
cp -u file1 file2     # 仅当源文件更新时才覆盖（增量同步）
cp -v file1 file2     # 显示过程
cp -l file1 file2     # 硬链接代替复制（省空间）
cp --parents a/b/c .  # 保留目录结构
```

`cp dir/* .` 不会复制隐藏文件（shell 通配符 `*` 不匹配以 `.` 开头的文件），要包含隐藏文件用 `cp -a dir/. .`。

**（6）`ln`：软链接与硬链接**

```bash
ln -s file1 lnk1     # 创建一个指向文件或目录的软链接
ln file1 lnk1        # 创建一个指向文件或目录的物理链接（硬链接）
```

| | 硬链接 | 软链接（符号链接） |
| --- | --- | --- |
| 本质 | 多个目录项指向同一个 inode | 一个独立文件，内容是目标路径 |
| 跨文件系统 | 不可以 | 可以 |
| 指向目录 | 不可以（多数系统禁止） | 可以 |
| 目标删除后 | 仍可访问（引用计数 > 0） | 变成悬空链接（dangling） |
| inode | 与目标相同 | 独立 inode |

```bash
ls -li file1 lnk1          # 硬链接：inode 号相同
ls -li file1 softlnk1      # 软链接：inode 号不同，类型为 l
readlink -f softlnk1       # 解析软链接的最终目标
stat file1                 # 查看 inode、链接数、大小、时间等
```

**（7）`touch`**

```bash
touch -t 0712250000 file1   # 修改一个文件或目录的时间戳 - (YYMMDDhhmm)
```

`-t` 的格式是 `[[CC]YY]MMDDhhmm[.ss]`，原文 `0712250000` 表示 2007 年 12 月 25 日 00 时 00 分。

`touch` 的常见用途其实是"创建空文件"：

```bash
touch file1            # 文件不存在则创建，存在则更新为当前时间
touch -a file1         # 只改访问时间
touch -m file1         # 只改修改时间
touch -d "2020-03-26" file1   # 用字符串指定时间
touch -r ref file1     # 参照另一个文件的时间戳
```

**（8）`file`**

```bash
file file1   # outputs the mime type of the file as text
```

`file` 通过读取文件头部的**魔数（magic number）**判断真实类型，比扩展名可靠：

```bash
file archive.tar.gz
# 输出：gzip compressed data, was "archive.tar", ...
file script.sh
# 输出：Bourne-Again shell script, ASCII text executable
file /bin/ls
# 输出：ELF 64-bit LSB pie executable, x86-64, ...
file -i file1          # 输出 MIME 类型，如 text/plain; charset=us-ascii
```

**（9）`iconv`：字符编码转换**

```bash
iconv -l   # 列出已知的编码
iconv -f fromEncoding -t toEncoding inputFile > outputFile
```

示例：

```bash
# GBK 转 UTF-8（处理 Windows 传来的中文文件）
iconv -f GBK -t UTF-8 input.txt > output.txt

# GB18030 转 UTF-8，忽略无法转换的字符
iconv -f GB18030 -t UTF-8 -c input.txt > output.txt

# 查出文件真实编码（需安装 file 或 uchardet）
file -i input.txt
```

注意：编码写错时 `iconv` 会报 `illegal input sequence`。此时先用 `file -i` 判断编码，或用 `uchardet` 探测。

**（10）`find` + `convert`：批量处理图片**

原文：

```bash
find . -maxdepth 1 -name *.jpg -print -exec convert "{}" -resize 80x60 "thumbs/{}" \;
# batch resize files in the current directory and send them to a thumbnails directory (requires convert from Imagemagick)
```

逐段解释：

- `find .` 从当前目录开始；
- `-maxdepth 1` 只看当前一层，不进子目录；
- `-name *.jpg` 匹配文件名 —— **这里的 `*.jpg` 应该加引号**（`'-name' '*.jpg'` 或 `-name '*.jpg'`），否则 shell 会先展开当前目录下的 jpg 文件，导致匹配条件错乱；
- `-print` 打印匹配到的文件名；
- `-exec ... \;` 对每个匹配文件执行一次命令，`{}` 代表当前文件名，`\;` 结束命令。

`-exec` 的两种结束符区别很大：

```bash
find . -name '*.log' -exec rm {} \;        # 每个文件执行一次 rm（进程数 = 文件数）
find . -name '*.log' -exec rm {} +         # 尽量合并为一次 rm（更高效）
```

更安全的现代替代：

```bash
find . -maxdepth 1 -name '*.jpg' -print0 | xargs -0 -I{} convert "{}" -resize 80x60 "thumbs/{}"
```

### 3.4 第 4 节：文件搜索

**（1）`find`：实时遍历文件系统**

```bash
find / -name file1                      # 从 '/' 开始搜索文件和目录
find / -user user1                      # 搜索属于用户 'user1' 的文件和目录
find /home/user1 -name \*.bin           # 在 '/home/user1' 中搜索以 '.bin' 结尾的文件
find /usr/bin -type f -atime +100       # 搜索在过去 100 天内未被使用过的执行文件
find /usr/bin -type f -mtime -10        # 搜索在 10 天内被创建或者修改过的文件
find / -name \*.rpm -exec chmod 755 '{}' \;   # 搜索以 '.rpm' 结尾的文件并定义其权限
find / -xdev -name \*.rpm               # 搜索以 '.rpm' 结尾的文件，忽略光驱、U 盘等可移动设备
```

`find` 的表达式由"起始目录 + 若干条件 + 动作"组成，条件之间默认是**与（AND）**关系。

关键条件：

| 条件 | 含义 |
| --- | --- |
| `-name PATTERN` | 按文件名匹配（区分大小写） |
| `-iname PATTERN` | 按文件名匹配（忽略大小写） |
| `-type f/d/l` | 文件类型：普通文件 / 目录 / 软链接 |
| `-user USER` | 属主 |
| `-group GROUP` | 属组 |
| `-perm MODE` | 权限，如 `-perm 644`、`-perm -u+s` |
| `-size +100M` | 大小，`+` 大于、`-` 小于，单位 `c`（字节）、`k`、`M`、`G` |
| `-mtime N` | 修改时间（天），`-N` 表示 N 天内，`+N` 表示 N 天前 |
| `-atime N` | 访问时间（天） |
| `-ctime N` | 状态变更时间（天） |
| `-mmin N` | 修改时间（分钟），更精细 |
| `-maxdepth N` | 最大搜索深度 |
| `-mindepth N` | 最小搜索深度 |
| `-xdev` | 不跨越文件系统边界 |
| `-newer FILE` | 比 FILE 更新 |
| `-empty` | 空文件或空目录 |
| `-not` / `!` | 取反 |
| `-o` | 或（OR），需配合括号 |

`-atime +100` 的精确含义是"距今超过 100 天未访问"。注意：`atime` 依赖文件系统的挂载选项（`relatime` / `noatime`），在很多系统上**访问时间并不会每次都更新**，所以按访问时间找"未使用的文件"可能不准确。判断"是否在用"更可靠的做法是看 `mtime` 或直接看进程是否打开该文件。

`-xdev`（GNU find 的写法，与 `-mount` 等价）的作用是**不进入其他文件系统**，可以避免遍历 `/proc`、`/sys`、NFS 挂载等导致速度极慢或报错。

动作：

```bash
find . -name '*.log' -print            # 打印（默认动作，可省略）
find . -name '*.log' -print0           # 以 \0 分隔，供 xargs -0 使用（安全处理含空格/换行的文件名）
find . -name '*.log' -exec rm {} \;    # 对每个文件执行命令
find . -name '*.log' -delete           # 直接删除（等价于 -exec rm，但更快）
find . -name '*.log' -ok rm {} \;      # 执行前逐个确认
find . -name '*.log' -ls               # 以 ls -l 格式输出
```

**性能提示**：从 `/` 开始的全盘搜索会很慢。优化手段：

```bash
# 限定目录
find /var/log -name '*.log'

# 限定深度
find / -maxdepth 4 -name 'file1'

# 限定文件系统
find / -xdev -name 'file1'

# 排除目录
find / \( -path /proc -o -path /sys -o -path /mnt \) -prune -o -name 'file1' -print

# 不区分大小写
find / -iname 'File1'
```

**（2）`locate`：基于索引的快速查找**

```bash
locate \*.ps     # 寻找以 '.ps' 结尾的文件 - 先运行 'updatedb' 命令
```

`locate` 查询的是 `updatedb` 建立的**文件名索引数据库**，速度极快（毫秒级），但结果可能过期：

```bash
updatedb            # 手动重建索引（需要 root）
locate -i 'readme'  # 忽略大小写
locate -c '*.log'   # 只统计数量
locate -e '*.log'   # 只显示确实存在的文件（校验文件系统）
```

索引通常由定时任务（`/etc/cron.daily/mlocate` 或 systemd timer）每日更新一次，因此**刚创建的文件 `locate` 找不到**。规律是：找"很久以前的文件"用 `locate`，找"刚产生的文件"用 `find`。

`locate` 相关的包名可能是 `mlocate`（RHEL 系）或 `plocate`（较新的 Ubuntu），**以发行版为准**。

**（3）`whereis` / `which` / `type`**

```bash
whereis halt   # 显示一个二进制文件、源码或 man 的位置
which halt     # 显示一个二进制文件或可执行文件的完整路径
```

区别：

| 命令 | 搜索范围 | 说明 |
| --- | --- | --- |
| `which` | `$PATH` | 只找可执行文件；跟随 shell 的哈希表 |
| `whereis` | 固定目录集（`/bin`、`/usr/bin`、`/usr/share/man` 等） | 同时给出二进制、源码、man 手册位置 |
| `type` | shell 内建命令 + `$PATH` | 能识别别名、函数、内建命令 |
| `command -v` | 同 `type`（POSIX 兼容） | 脚本中推荐使用 |

```bash
type cd        # 输出：cd is a shell builtin
type ll        # 输出：ll is aliased to `ls -alF'
command -v halt
```

四种「找东西」工具的定位：

```mermaid
flowchart TD
    Q["我要找东西"] --> C1{"找的是什么?"}
    C1 -->|"命令/可执行文件在哪"| C2{"要不要认别名与内建命令?"}
    C2 -->|"要"| T1["type / command -v<br/>内建、别名、函数、PATH 全覆盖"]
    C2 -->|"只要 PATH 里的"| T2["which<br/>只找 PATH 里的可执行文件"]
    C2 -->|"还要 man 与源码"| T3["whereis<br/>固定目录集：二进制+源码+man"]
    C1 -->|"按文件名找文件"| C3{"文件是刚创建的吗?"}
    C3 -->|"是（几分钟/几小时内）"| T4["find<br/>实时遍历，慢但绝对准确"]
    C3 -->|"否（很久以前的）"| T5["locate<br/>查索引，毫秒级，但可能过期"]
    C1 -->|"找占空间的元凶"| T6["du -sh * | sort -rh<br/>按目录大小降序"]
    C1 -->|"找已删除仍占空间"| T7["lsof | grep deleted<br/>定位未释放的 fd"]
    T4 --> N1["慢的优化：限目录 / -maxdepth / -xdev / prune 排除 /proc /sys"]
    T5 --> N2["找不到新文件时先 updatedb 重建索引"]
```

图解说明：

- 找命令用 `which`/`type`/`command -v`（查的是 `$PATH`，不是磁盘）；找文件用 `find`（实时遍历）或 `locate`（查索引）。
- `locate` 快但可能过期：索引由定时任务每日更新，**刚创建的文件它找不到**；`find` 慢但永远准确。
- `find /` 全盘搜索极慢的四个提速手段：**限定起始目录**、`-maxdepth` 限深度、`-xdev` 不跨文件系统、`-prune` 排除 `/proc` `/sys`。
- 脚本里判断命令是否存在一律用 `command -v`（POSIX 兼容、不受别名干扰），不要用 `which`。

### 3.5 第 5 节：挂载文件系统

**（1）基本挂载与卸载**

```bash
mount /dev/hda2 /mnt/hda2      # 挂载一个叫做 hda2 的盘 —— 确定目录 '/mnt/hda2' 已经存在
umount /dev/hda2               # 卸载一个叫做 hda2 的盘 —— 先从挂载点 '/mnt/hda2' 退出
fuser -km /mnt/hda2            # 当设备繁忙时强制卸载
umount -n /mnt/hda2            # 运行卸载操作而不写入 /etc/mtab 文件 —— 当文件为只读或当磁盘写满时非常有用
```

要点：

- **挂载点必须已存在**：`mkdir -p /mnt/hda2`。
- `umount` 可以传设备名或挂载点，效果相同；一般传挂载点更直观。
- `fuser -km /mnt/hda2`：`-k` 杀掉占用该挂载点的进程，`-m` 按挂载点匹配。**这会直接杀死业务进程，务必先用 `fuser -m /mnt/hda2`（不带 `-k`）或 `lsof +D /mnt/hda2` 查清楚是谁占用**。
- `umount -n`：不写 `/etc/mtab`。当 `/etc/mtab` 所在文件系统只读或磁盘写满时使用。
- `umount -l`（lazy）也是常用替代：等设备不再被使用时自动卸载。

**（2）可移动介质**

```bash
mount /dev/fd0 /mnt/floppy         # 挂载一个软盘
mount /dev/cdrom /mnt/cdrom        # 挂载一个 cdrom 或 dvdrom
mount /dev/hdc /mnt/cdrecorder     # 挂载一个 cdrw 或 dvdrom
mount /dev/hdb /mnt/cdrecorder     # 挂载一个 cdrw 或 dvdrom
```

这些是老式 IDE 设备的命名（`hda`~`hdd`）。**现代系统上 SATA/SCSI/USB 设备一律是 `/dev/sdX`**，光驱可能是 `/dev/sr0`。很多系统还提供 `/dev/cdrom`、`/dev/dvd` 等符号链接直接使用。

**（3）ISO 镜像**

```bash
mount -o loop file.iso /mnt/cdrom   # 挂载一个文件或 ISO 镜像文件
```

`-o loop` 表示使用**回环设备（loop device）**，把一个普通文件当作块设备挂载。也可以写成：

```bash
mount -t iso9660 -o loop file.iso /mnt/cdrom
```

现代内核会自动识别 ISO 的文件系统类型，通常不需要显式写 `-t iso9660`。也可以用 `losetup` 手动关联：

```bash
losetup -f --show file.iso     # 分配一个 loop 设备并输出名字，如 /dev/loop0
mount /dev/loop0 /mnt/cdrom
# ... 用完卸载
umount /mnt/cdrom
losetup -d /dev/loop0
```

**（4）Windows 文件系统与 U 盘**

```bash
mount -t vfat /dev/hda5 /mnt/hda5      # 挂载一个 Windows FAT32 文件系统
mount /dev/sda1 /mnt/usbdisk           # 挂载一个 usb 盘或闪存设备
```

`-t vfat` 对应 FAT/FAT32；NTFS 需要 `-t ntfs`（RHEL 系需装 `ntfs-3g`）。中文文件名需要指定编码与挂载选项，常见做法是 `-o iocharset=utf8` 或 `-o codepage=936,iocharset=cp936`（**参数随发行版和内核版本不同，务必实测**）。

**（5）Windows 网络共享**

```bash
mount -t smbfs -o username=user,password=pass //WinClient/share /mnt/share
```

> **注意**：`smbfs` 已经废弃，现代系统请使用 **`cifs`**：

```bash
# 直接挂载
mount -t cifs //WinClient/share /mnt/share -o username=user,password=pass

# 建议把凭据放在文件里，避免密码出现在命令历史和进程列表中
# /etc/samba/cred 内容（权限应设为 600）：
#   username=user
#   password=pass
#   domain=WORKGROUP
mount -t cifs //WinClient/share /mnt/share -o credentials=/etc/samba/cred,vers=3.0

# 带字符集与权限映射
mount -t cifs //WinClient/share /mnt/share -o credentials=/etc/samba/cred,iocharset=utf8,uid=1000,gid=1000
```

需要的工具包：RHEL 系 `cifs-utils`，Debian 系 `cifs-utils`。`vers=3.0` 等协议版本参数**以实际环境与服务器支持的协议为准**。

**（6）常用补充**

```bash
mount                      # 列出当前所有挂载
mount | column -t          # 对齐显示
cat /proc/mounts           # 内核视角的挂载表
df -h                      # 以挂载点为单位的磁盘使用
lsblk                      # 树形列出块设备与挂载点（强烈推荐）
blkid                      # 查看设备的 UUID 与文件系统类型
findmnt /mnt/hda2          # 查看某个挂载点的来源与选项

# 重新挂载并改变选项（比卸载再挂载更安全，不会中断服务）
mount -o remount,ro /mnt/hda2
mount -o remount,rw /mnt/hda2

# 开机自动挂载：编辑 /etc/fstab，格式为
# <设备>  <挂载点>  <类型>  <选项>  <dump>  <pass>
# UUID=xxxx-xxxx  /data  ext4  defaults  0  2
# 验证 /etc/fstab 是否正确（不会真的重启）
mount -a
```

`/etc/fstab` 写错会导致系统无法启动，**修改后务必执行 `mount -a` 验证**。

### 3.6 第 6 节：磁盘空间

```bash
df -h     # 显示已经挂载的分区列表
ls -lSr |more     # 以尺寸大小排列文件和目录
du -sh dir1       # 估算目录 'dir1' 已经使用的磁盘空间
du -sk * | sort -rn     # 以容量大小为依据依次显示文件和目录的大小
rpm -q -a --qf '%10{SIZE}t%{NAME}n' | sort -k1,1n     # 已安装的 rpm 包所使用的空间（fedora、redhat 类系统）
dpkg-query -W -f='${Installed-Size;10}t${Package}n' | sort -k1,1n     # 已安装的 deb 包所使用的空间（ubuntu、debian 类系统）
```

**`df` 与 `du` 的区别**：

| | `df` | `du` |
| --- | --- | --- |
| 统计对象 | 文件系统 | 目录 / 文件 |
| 数据来源 | 文件系统超级块 | 遍历目录树 |
| 速度 | 快 | 慢（大目录很慢） |
| 反映 | 分区使用率、inode 使用率 | 实际占用的块数 |

两者结果不一致的常见原因：

- **已删除但仍被进程打开的文件**：`du` 看不到，但空间未释放。用 `lsof | grep deleted` 定位。
- **挂载点覆盖**：某个目录被挂载后，原目录下的内容被隐藏，`du` 统计不到。
- **稀疏文件（sparse file）**：`du` 统计实际占用块数，`ls -l` 显示逻辑大小。
- **硬链接**：`du` 对同一 inode 只统计一次。

```bash
df -h                    # 人类可读
df -hT                   # 同时显示文件系统类型
df -i                    # inode 使用情况（小文件多的场景很关键）
df -h /var               # 只看某个挂载点

du -sh dir1              # 汇总一个目录
du -sh * | sort -rh      # 各子目录占用，按大小降序（最常用的排查组合）
du -sh --max-depth=1 /var
du -h --max-depth=2 /var | sort -rh | head -20
du -sk * | sort -rn      # 原文写法：-k 以 KB 为单位，sort -rn 数值降序

# 找出超过 100M 的大文件
find / -xdev -type f -size +100M -exec ls -lh {} \; 2>/dev/null

# 找出已删除但仍占空间的文件
lsof | grep deleted
# 释放方法：重启占用它的进程，或 truncate 该 fd
```

原文的包体积统计命令需要修正一下格式（原文中的 `t` / `n` 是制表符与换行的误写）：

```bash
# RHEL / CentOS / Fedora
rpm -qa --qf '%{SIZE}\t%{NAME}\n' | sort -k1,1n | tail -20

# Debian / Ubuntu
dpkg-query -W -f='${Installed-Size}\t${Package}\n' | sort -k1,1n | tail -20
```

`--qf` 是 `rpm` 的"查询格式"，`%{SIZE}` 是包内文件总字节数，`%{NAME}` 是包名，`\t` 与 `\n` 是制表符与换行。`sort -k1,1n` 表示按第一列做数值排序。

### 3.7 第 7 节：用户和群组

**（1）群组管理**

```bash
groupadd group_name                    # 创建一个新用户组
groupdel group_name                    # 删除一个用户组
groupmod -n new_group_name old_group_name   # 重命名一个用户组
```

补充：

```bash
groupadd -g 1001 dev          # 指定 GID
groupmod -g 2001 dev          # 修改 GID
gpasswd -a user1 dev          # 把用户加入组（附加组）
gpasswd -d user1 dev          # 把用户移出组
groups user1                  # 查看用户所属的所有组
id user1                      # 查看 UID、GID 与所有组
```

**（2）用户管理**

```bash
useradd -c "Name Surname " -g admin -d /home/user1 -s /bin/bash user1   # 创建一个属于 "admin" 用户组的用户
useradd user1                 # 创建一个新用户
userdel -r user1              # 删除一个用户（'-r' 同时删除主目录）
usermod -c "User FTP" -g system -d /ftp/user1 -s /bin/nologin user1      # 修改用户属性
```

`useradd` 参数：

| 参数 | 含义 |
| --- | --- |
| `-c "注释"` | GECOS 字段，通常是全名 |
| `-g GROUP` | 主组（primary group） |
| `-G GROUP1,GROUP2` | 附加组（supplementary groups） |
| `-d DIR` | 主目录 |
| `-m` | 自动创建主目录（RHEL 系默认行为，Debian 系通常需要显式加） |
| `-s SHELL` | 登录 shell |
| `-u UID` | 指定 UID |
| `-e DATE` | 账号过期日期 |
| `-M` | 不创建主目录 |

原文 `userdel -r user1` 的注释写的是"('-r' 排除主目录)"，准确含义是：**`-r` 表示同时删除用户的主目录与邮件池**（即"连主目录一起删除"，而不是"排除"）。

`/bin/nologin` 是一个"拒绝登录"的 shell：用户存在、可以拥有文件、可以被服务以该身份运行，但无法交互式登录。这是给 FTP、Apache 等服务账号的标准做法。

**（3）口令与有效期**

```bash
passwd                 # 修改口令（改自己的）
passwd user1           # 修改一个用户的口令（只允许 root 执行）
chage -E 2005-12-31 user1   # 设置用户口令的失效期限
```

`chage` 其他常用参数：

| 参数 | 含义 |
| --- | --- |
| `-l user1` | 查看用户的口令策略 |
| `-E DATE` | 账号过期日期 |
| `-d 0 user1` | 强制下次登录时改密码 |
| `-M 90 user1` | 口令最长有效期（天） |
| `-m 7 user1` | 口令最短间隔 |
| `-W 7 user1` | 到期前警告天数 |

**（4）一致性检查**

```bash
pwck     # 检查 '/etc/passwd' 的文件格式和语法修正以及存在的用户
grpck    # 检查 '/etc/group' 的文件格式和语法修正以及存在的群组
```

原文 `grpck` 注释写的是"检查 '/etc/passwd'"，这是笔误：**`pwck` 检查 `/etc/passwd` 与 `/etc/shadow`，`grpck` 检查 `/etc/group` 与 `/etc/gshadow`**。这两个命令一般以只读方式运行，加 `-r` 只报告不改（**具体行为以版本为准**）。

**（5）`newgrp`**

```bash
newgrp group_name   # 登陆进一个新的群组以改变新创建文件的预设群组
```

`newgrp` 会启动一个新 shell，其有效群组变为指定组，此后新建的文件属组就是该组。这在需要临时以某个组身份创建文件的协作场景下有用。退出用 `exit`。

**（6）相关配置文件**

| 文件 | 内容 |
| --- | --- |
| `/etc/passwd` | 用户名、UID、GID、注释、主目录、shell |
| `/etc/shadow` | 加密后的口令与有效期策略（仅 root 可读） |
| `/etc/group` | 组名、GID、组内成员 |
| `/etc/gshadow` | 组口令 |
| `/etc/skel/` | 新建用户主目录的模板 |

```bash
cat /etc/passwd | head -5
# 输出示例：
# root:x:0:0:root:/root:/bin/bash
# bin:x:1:1:bin:/bin:/sbin/nologin
# ...
# 字段：用户名:口令占位符:UID:GID:注释:主目录:shell

getent passwd user1      # 查询用户信息（走 NSS，LDAP 环境下也能查到）
```

**注意**：UID 0 等同 root。生产环境不要给普通用户 UID 0；删除用户前先确认其进程已终止、文件已转移（`find / -user user1`）。

### 3.8 第 8 节：文件权限

**（1）查看权限**

```bash
ls -lh                    # 显示权限（-h 大小人类可读）
ls /tmp | pr -T5 -W$COLUMNS   # 将终端划分成 5 栏显示
```

`pr -T5 -W$COLUMNS`：`-T5` 表示不分页、按 5 栏输出，`-W` 指定页宽（取环境变量 `$COLUMNS`）。这是把长列表排成多栏的旧技巧，现代场景用 `column -c` 或 `ls -C` 更直观。

**（2）符号模式 `chmod`**

```bash
chmod ugo+rwx directory1   # 设置目录的所有人(u)、群组(g)以及其他人(o)以读(r)、写(w)和执行(x)的权限
chmod go-rwx directory1    # 删除群组(g)与其他人(o)对目录的读写执行权限
```

符号模式格式：`[ugoa][+-=][rwxXst]`

| 元素 | 含义 |
| --- | --- |
| `u` | 属主（user） |
| `g` | 属组（group） |
| `o` | 其他人（others） |
| `a` | 全部（all，等价于 ugo） |
| `+` | 增加权限 |
| `-` | 取消权限 |
| `=` | 精确设置（未列出的权限位被清除） |
| `r` `w` `x` | 读、写、执行 |
| `X` | 仅当目标是目录或已有执行权限时才给执行位 |
| `s` `t` | SUID/SGID、Sticky |

原文列出的全部符号用法：

```bash
chmod +x 文件路径     # 为所有者、所属组和其他用户添加执行的权限
chmod -x 文件路径     # 为所有者、所属组和其他用户删除执行的权限
chmod u+x 文件路径    # 为所有者添加执行的权限
chmod g+x 文件路径    # 为所属组添加执行的权限
chmod o+x 文件路径    # 为其他用户添加执行的权限
chmod ug+x 文件路径   # 为所有者、所属组添加执行的权限
chmod =wx 文件路径    # 为所有者、所属组和其他用户添加写、执行的权限，取消读权限
chmod ug=wx 文件路径  # 为所有者、所属组添加写、执行的权限，取消读权限
```

> 说明：`chmod +x` 省略了 who，在多数实现上等价于 `a+x`（受 umask 影响的部分行为可能不同，**以具体实现为准**）。`chmod =wx` 省略 who 时同样作用于全部。

**（3）八进制模式 `chmod`**

```bash
chmod 755 file1     # rwxr-xr-x
chmod 644 file1     # rw-r--r--
chmod 600 file1     # rw-------（私钥文件的标准权限）
chmod 700 dir1      # rwx------（私有目录）
chmod 777 dir1      # rwxrwxrwx（谁都能改，通常应避免）
```

**（4）`chown` / `chgrp`**

```bash
chown user1 file1              # 改变一个文件的所有人属性
chown -R user1 directory1      # 改变一个目录的所有人属性并同时改变该目录下所有文件的属性
chgrp group1 file1             # 改变文件的群组
chown user1:group1 file1       # 改变一个文件的所有人和群组属性
```

`chown` 的其他写法：`chown :group1 file1`（只改组）、`chown user1. file1`（改属主并把组设为该用户的主组，旧写法）、`chown --reference=ref file1`（参照另一个文件）。

`-R` 是递归的。**注意**：`chown -R` 会跟随软链接（在部分实现上），处理含软链接的目录时需谨慎；大目录上递归 `chown` 可能很慢。

**（5）SUID / SGID / Sticky**

```bash
find / -perm -u+s           # 罗列一个系统中所有使用了 SUID 控制的文件
chmod u+s /bin/file1        # 设置一个二进制文件的 SUID 位 —— 运行该文件的用户也被赋予和所有者同样的权限
chmod u-s /bin/file1        # 禁用一个二进制文件的 SUID 位
chmod g+s /home/public      # 设置一个目录的 SGID 位 —— 类似 SUID，不过这是针对目录的
chmod g-s /home/public      # 禁用一个目录的 SGID 位
chmod o+t /home/public      # 设置一个文件的 STICKY 位 —— 只允许合法所有人删除文件
chmod o-t /home/public      # 禁用一个目录的 STICKY 位
```

三个特殊位的含义：

| 特殊位 | 八进制 | 对文件 | 对目录 |
| --- | --- | --- | --- |
| SUID | 4000 | 以**文件属主**身份运行该程序 | 无实际意义（部分系统会强制继承属主） |
| SGID | 2000 | 以**文件属组**身份运行该程序 | 新建文件的属组自动继承**目录的属组**（协作目录） |
| Sticky | 1000 | 无实际意义 | 只有文件属主、目录属主、root 才能删除/重命名其中的文件 |

经典例子：

- `/usr/bin/passwd` 是 SUID root：普通用户需要修改 `/etc/shadow` 里的口令，因此程序以 root 身份运行。
- `/tmp` 是 Sticky（权限 `drwxrwxrwt`）：任何人都能在里面建文件，但只有创建者能删自己的文件。
- 共享项目目录设 SGID：组内成员创建的文件自动属于该组。

```bash
chmod 4755 file1     # SUID + rwxr-xr-x
chmod 2755 dir1      # SGID + rwxr-xr-x
chmod 1777 /tmp      # Sticky + rwxrwxrwx

# 安全审计：列出所有 SUID/SGID 文件（这些是提权风险点）
find / -xdev \( -perm -4000 -o -perm -2000 \) -type f -exec ls -ld {} \; 2>/dev/null
```

`ls -l` 中特殊位的显示：属主执行位显示 `s`（SUID）或 `S`（有 SUID 但无执行位）；属组执行位同理；其他人执行位显示 `t`（Sticky）或 `T`（有 Sticky 但无执行位）。大写字母表示特殊位已设置但执行位缺失，这是一个需要警惕的状态。

**（6）`umask`**

`umask` 决定新建文件的默认权限，与第 8 节密切相关：

```bash
umask          # 显示当前 umask，如 0022
umask 027      # 设置 umask
# 文件默认权限 = 0666 & ~umask = 0640
# 目录默认权限 = 0777 & ~umask = 0750
```

umask 022 时：新建文件 `rw-r--r--`（644），新建目录 `rwxr-xr-x`（755）。**注意**新建文件永远没有执行位（`0666` 起算），这是安全设计。

### 3.9 第 9 节：文件的特殊属性（chattr）

```bash
chattr +a file1   # 只允许以追加方式读写文件
chattr +c file1   # 允许这个文件能被内核自动压缩/解压
chattr +d file1   # 在进行文件系统备份时，dump 程序将忽略这个文件
chattr +i file1   # 设置成不可变的文件，不能被删除、修改、重命名或者链接
chattr +s file1   # 允许一个文件被安全地删除
chattr +S file1   # 一旦应用程序对这个文件执行了写操作，使系统立刻把修改的结果写到磁盘
chattr +u file1   # 若文件被删除，系统会允许你在以后恢复这个被删除的文件
lsattr            # 显示特殊的属性
```

属性说明：

| 属性 | 含义 | 实际可用性 |
| --- | --- | --- |
| `a` | append-only，只能追加（root 仍可修改） | 常用，日志文件保护 |
| `i` | immutable，不可变：不能删除、修改、重命名、创建硬链接 | 常用，重要文件保护 |
| `c` | compress，由内核自动压缩 | **仅部分文件系统支持**（如旧的 ext3/ocfs2），现代 ext4/xfs 上无效 |
| `d` | no dump，dump 备份时跳过 | 依赖 dump 工具 |
| `s` | secure delete，删除时用零覆盖数据块 | **多数现代文件系统不支持**，行为不可靠 |
| `S` | synchronous updates，写入后立即刷盘（等同 `sync`） | 有效但有性能代价 |
| `u` | undelete，删除后可恢复 | **多数现代文件系统不支持** |

用法示例：

```bash
# 保护日志文件不被篡改（只允许追加）
chattr +a /var/log/audit.log
echo "新增一行" >> /var/log/audit.log    # 可以
echo "篡改" > /var/log/audit.log          # 报错：Operation not permitted
rm /var/log/audit.log                    # 报错

# 保护关键配置文件
chattr +i /etc/passwd
# 即使 root 也无法修改
# 恢复：先去掉属性
chattr -i /etc/passwd

# 查看
lsattr /etc/passwd
# 输出示例：----i---------e------- /etc/passwd

lsattr -d /var/log/audit.log   # 看目录本身
lsattr -R dir1                 # 递归
```

**注意事项**：

- 需要 root 权限。
- **只有部分文件系统支持**（ext2/ext3/ext4、xfs 支持 `a`、`i`；btrfs、tmpfs、NFS 支持有限）。不支持的文件系统上 `chattr` 会报 `Operation not supported`。
- `+i` 之后 `chmod`、`chown`、`rm`、`mv` 都会失败，**忘记去掉属性是常见的"删不掉文件"原因**。
- `c`、`s`、`u` 三个属性在现代主流文件系统上基本不生效，不要依赖它们做数据安全或恢复保证。

### 3.10 第 10 节：打包和压缩

**（1）单文件压缩器**

```bash
bunzip2 file1.bz2   # 解压一个叫做 'file1.bz2' 的文件
bzip2 file1         # 压缩一个叫做 'file1' 的文件
gunzip file1.gz     # 解压一个叫做 'file1.gz' 的文件
gzip file1          # 压缩一个叫做 'file1' 的文件
gzip -9 file1       # 最大程度压缩
```

补充：

```bash
gzip -d file1.gz    # 解压（等同于 gunzip）
gzip -k file1       # 保留原文件
gzip -l file1.gz    # 查看压缩率
gzip -c file1 > f.gz   # 输出到标准输出，不删原文件
gzip -t file1.gz    # 测试完整性
gzip -1 ~ -9        # 压缩级别，1 最快、9 最小，默认 6

bzip2 -d file1.bz2  # 解压（等同于 bunzip2）
bzip2 -k file1      # 保留原文件

# xz（压缩率更高）
xz file1
xz -d file1.xz
xz -k file1

# 不解压直接查看内容
zcat file1.gz
bzcat file1.bz2
xzcat file1.xz
zgrep 'ERROR' app.log.gz
```

**重要**：`gzip`/`bzip2`/`xz` 默认**原地替换** —— 压缩后生成 `.gz` 并**删除原文件**。要保留原文件加 `-k`。

**（2）rar**

```bash
rar a file1.rar test_file           # 创建一个叫做 'file1.rar' 的包
rar a file1.rar file1 file2 dir1    # 同时压缩 'file1'、'file2' 以及目录 'dir1'
rar x file1.rar                     # 解压 rar 包
unrar x file1.rar                   # 解压 rar 包
```

`rar` 是专有格式，Linux 上需单独安装（RHEL 系通常需要 EPEL 或官方源，Debian 系可用 `unrar` 包，**以发行版为准**）。`rar`（商业版）与 `unrar`（只读解压）常是不同包。

`e` 与 `x` 的区别：

- `unrar e`：平铺解压，**丢弃目录结构**。
- `unrar x`：保留完整目录结构（日常推荐）。

**（3）tar**

```bash
tar -cvf archive.tar file1                  # 创建一个非压缩的 tarball
tar -cvf archive.tar file1 file2 dir1       # 创建一个包含了 'file1'、'file2' 以及目录 'dir1' 的档案文件
tar -tf archive.tar                         # 显示一个包中的内容
tar -xvf archive.tar                        # 释放一个包
tar -xvf archive.tar -C /tmp                # 将压缩包释放到 /tmp 目录下
tar -cvfj archive.tar.bz2 dir1              # 创建一个 bzip2 格式的压缩包
tar -xvfj archive.tar.bz2                   # 解压一个 bzip2 格式的压缩包
tar -cvfz archive.tar.gz dir1               # 创建一个 gzip 格式的压缩包
tar -xvfz archive.tar.gz                    # 解压一个 gzip 格式的压缩包
```

参数速记：

| 参数 | 含义 |
| --- | --- |
| `-c` | 创建归档 |
| `-x` | 解出归档 |
| `-t` | 列出内容 |
| `-v` | 显示过程 |
| `-f` | 指定归档文件名（必须紧跟文件名） |
| `-z` | gzip |
| `-j` | bzip2 |
| `-J` | xz |
| `-C DIR` | 解压到指定目录 |
| `--exclude` | 排除 |
| `--strip-components=N` | 剥离前 N 层目录 |

**（4）zip**

```bash
zip file1.zip file1                     # 创建一个 zip 格式的压缩包
zip -r file1.zip file1 file2 dir1       # 将几个文件和目录同时压缩成一个 zip 格式的压缩包
unzip file1.zip                         # 解压一个 zip 格式压缩包
```

**`zip` 压缩目录必须加 `-r`**（否则只得到空目录条目），而 `tar` 天然递归。

更多用法见本目录的《Linux<解压\压缩文件>》笔记。

### 3.11 第 11 节：RPM 包

**（1）安装、升级、卸载**

```bash
rpm -ivh package.rpm                 # 安装一个 rpm 包
rpm -ivh --nodeeps package.rpm       # 安装一个 rpm 包而忽略依赖关系警告
rpm -U package.rpm                   # 更新一个 rpm 包但不改变其配置文件
rpm -F package.rpm                   # 更新一个确定已经安装的 rpm 包
rpm -e package_name.rpm              # 删除一个 rpm 包
```

`rpm` 常用选项：

| 选项 | 含义 |
| --- | --- |
| `-i` | install，安装 |
| `-U` | upgrade，升级（包不存在则安装） |
| `-F` | freshen，仅在包已安装时升级 |
| `-e` | erase，卸载 |
| `-v` | verbose |
| `-h` | 显示进度条（`#`） |
| `-q` | query，查询 |
| `-a` | all，所有已安装包 |
| `-p` | package，指定未安装的包文件 |
| `-f FILE` | 查询某文件属于哪个包 |
| `-l` | list，列出包内文件 |
| `-c` | config，列出配置文件 |
| `-d` | doc，列出文档 |
| `-i`（与 `-q` 连用） | info，显示包信息 |
| `-V` | verify，校验 |
| `--nodeps` | 忽略依赖 |
| `--force` | 强制 |
| `--test` | 只测试不实际执行 |

**纠正原文几处**：

- `rpm -e package_name.rpm`：`rpm -e` 接受的是**包名**而非文件名，应写 `rpm -e package_name`（不带 `.rpm`）。给文件名会报 `package not installed`。
- `--nodeeps` 应为 `--nodeps`。
- `rpm -U` 与 `rpm -F` 的区别：`-U` 无条件升级（未安装则安装），`-F` 只对**已安装**的包做升级。原文说 `-U`"不改变其配置文件"是误解 —— 配置文件是否被覆盖取决于是否为 `.rpmnew`/`.rpmsave` 机制。

**（2）查询**

```bash
rpm -qa                                 # 显示系统中所有已经安装的 rpm 包
rpm -qa | grep httpd                    # 显示所有名称中包含 "httpd" 字样的 rpm 包
rpm -qi package_name                    # 获取一个已安装包的特殊信息
rpm -qg "System Environment/Daemons"    # 显示一个组件的 rpm 包
rpm -ql package_name                    # 显示一个已经安装的 rpm 包提供的文件列表
rpm -qc package_name                    # 显示一个已经安装的 rpm 包提供的配置文件列表
rpm -q package_name --whatrequires      # 显示与一个 rpm 包存在依赖关系的列表
rpm -q package_name --whatprovides      # 显示一个 rpm 包提供的"能力"（原文"显示一个 rpm 包所占的体积"不准确）
rpm -q package_name --scripts           # 显示在安装/删除期间所执行的脚本
rpm -q package_name --changelog         # 显示一个 rpm 包的修改历史
rpm -qf /etc/httpd/conf/httpd.conf      # 确认所给的文件由哪个 rpm 包所提供
rpm -qp package.rpm -l                  # 显示由一个尚未安装的 rpm 包提供的文件列表
```

关于 `--whatrequires` 与 `--whatprovides`：这两个选项通常与 `-q` 一起使用并**带包名或能力名**，用于依赖分析：

```bash
rpm -q --whatrequires httpd        # 哪些包依赖 httpd
rpm -q --whatprovides httpd        # 哪个包提供 httpd 这个能力
rpm -qR package_name               # 该包依赖哪些能力（-R = requires）
```

`rpm -qa | grep httpd` 建议改为 `rpm -qa | grep -i '^httpd'` 或直接 `rpm -q httpd`，更精确。

`rpm -qg "System Environment/Daemons"`：`-g` 按**包组（group）**查询，包组名由发行版定义，RHEL 系上常见的有 `"Core"`、`"Base"`、`"Development Tools"`、`"System Tools"`。可用的包组列表用 `yum grouplist` 查看，**名称随版本变化**。

**（3）签名与校验**

```bash
rpm --import /media/cdrom/RPM-GPG-KEY    # 导入公钥数字证书
rpm --checksig package.rpm               # 确认一个 rpm 包的完整性
rpm -qa gpg-pubkey                       # 列出已安装的 GPG 公钥包
rpm -V package_name                      # 检查文件尺寸、许可、类型、所有者、群组、MD5 以及最后修改时间
rpm -Va                                 # 检查系统中所有已安装的 rpm 包 —— 小心使用
rpm -Vp package.rpm                      # 校验一个未安装的 rpm 包文件
```

原文三处需要说明：

- `rpm -qa gpg-pubkey` 的作用是**列出已安装的 GPG 公钥包**（它们以 `gpg-pubkey` 形式存在于 rpm 数据库中），不是"确认所有包的完整性"。校验签名用 `rpm --checksig`（也可写 `rpm -K`）。
- `rpm -V` 的输出是**差异标记**，每列含义：`S` 大小变、`M` 权限/类型变、`5` MD5 变、`D` 设备号变、`L` 链接变、`U` 属主变、`G` 属组变、`T` 修改时间变；`c` 表示配置文件。输出为空表示未被改动。
- `rpm -Va` 会校验**所有**已安装包，I/O 开销大、耗时长，在生产环境谨慎执行。`rpm -Vp package.rpm` 是校验一个**包文件**的完整性，不是"确认包还未安装"（判断是否已安装用 `rpm -q package_name`）。

**（4）解包与源码包**

```bash
rpm2cpio package.rpm | cpio --extract --make-directories *bin*   # 从一个 rpm 包中解出可执行文件
rpm -ivh /usr/src/redhat/RPMS/`arch`/package.rpm                  # 从一个 rpm 源码安装一个构建好的包
rpmbuild --rebuild package_name.src.rpm                           # 从一个 rpm 源码构建一个 rpm 包
```

`rpm2cpio` 把 rpm 转成 cpio 流，配合 `cpio` 解出内容（**不解包安装，只提取文件**），在系统损坏、无法正常 rpm 安装时很有用：

```bash
# 提取所有文件到当前目录
rpm2cpio package.rpm | cpio -idmv

# 只提取某个文件（路径需与包内记录一致）
rpm2cpio package.rpm | cpio -idmv './usr/bin/xxx'
```

`rpmbuild --rebuild` 需要安装 `rpm-build` 包及构建依赖。**注意**：RHEL 8+ 中 `rpmbuild --rebuild` 已被弃用，官方推荐 `rpmbuild -tb` 或 `mock`（**以具体版本为准**）。

### 3.12 第 12 节：YUM 软件包升级器

```bash
yum install package_name              # 下载并安装一个 rpm 包
yum localinstall package_name.rpm     # 将安装一个 rpm 包，使用你自己的软件仓库为你解决所有依赖关系
yum update package_name.rpm           # 更新当前系统中所有安装的 rpm 包（原文有误，见下）
yum update package_name               # 更新一个 rpm 包
yum remove package_name               # 删除一个 rpm 包
yum list                              # 列出当前系统中安装的所有包
yum search package_name               # 在 rpm 仓库中搜寻软件包
yum clean packages                    # 清理 rpm 缓存删除下载的包
yum clean headers                     # 删除所有头文件
yum clean all                         # 删除所有缓存的包和头文件
```

**纠正原文**：`yum update package_name.rpm` 并不是"更新所有包"。`yum update`（不带参数）才更新所有已安装的包；`yum update package_name` 更新指定包（参数是**包名**，不是文件名）；升级本地 rpm 文件用 `yum localinstall` 或较新版本的 `yum install ./file.rpm`。另需注意 `yum update` 不会升级内核到新主版本（内核通常作为新包安装而非替换）。

**`yum` 常用命令补充**：

```bash
yum info package_name          # 查看包信息
yum list installed             # 列出已安装的包
yum list available             # 列出仓库中可安装的包
yum list updates               # 列出可更新的包
yum provides /usr/bin/xx       # 反查某文件由哪个包提供（类似 rpm -qf，但覆盖未安装的包）
yum deplist package_name       # 查看依赖
yum groupinstall "Development Tools"   # 安装包组
yum grouplist                  # 列出包组
yum history                    # 查看事务历史
yum history undo N             # 回滚第 N 次事务
yum updateinfo list security   # 列出安全更新（需要插件支持）
yum check-update               # 检查可用更新（不安装）
yum reinstall package_name     # 重新安装
yum downgrade package_name     # 降级
```

**仓库配置**：

```bash
ls /etc/yum.repos.d/           # 仓库配置文件
yum repolist                   # 列出启用的仓库
yum repolist all               # 列出全部仓库
yum-config-manager --add-repo URL   # 添加仓库（需 yum-utils）
yum-config-manager --disable repo   # 禁用某仓库
yum --enablerepo=xxx install pkg    # 临时启用某仓库
```

**缓存清理**：

```bash
yum clean packages    # 清理下载的 rpm 包缓存
yum clean headers     # 清理头文件缓存（较新版本中该子命令可能已不存在）
yum clean metadata    # 清理元数据缓存
yum clean expire-cache
yum clean all         # 清理全部缓存
```

`yum clean all` 后首次操作会重新下载元数据，较慢。当出现"元数据过期/校验失败"类错误时，清理缓存是标准的第一步。

**`yum` 与 `dnf`**：RHEL 8 / CentOS 8 起默认包管理器是 **`dnf`**（Dandified YUM），`yum` 只是指向 `dnf` 的兼容链接。`dnf` 的命令语法与 `yum` 基本一致，依赖解析更快（基于 libsolv），并支持 `dnf history rollback`。参数差异**以具体版本为准**。

**DEB 系的对应命令**：

| 用途 | RPM 系 | DEB 系 |
| --- | --- | --- |
| 安装 | `yum install pkg` | `apt-get install pkg` |
| 更新索引 | `yum makecache` | `apt-get update` |
| 升级全部 | `yum update` | `apt-get upgrade` |
| 升级系统 | — | `apt-get dist-upgrade` |
| 卸载 | `yum remove pkg` | `apt-get remove pkg` |
| 搜索 | `yum search pkg` | `apt-cache search pkg` |
| 查看信息 | `yum info pkg` | `apt-cache show pkg` |
| 查文件属包 | `yum provides file` | `dpkg -S file` |
| 清理缓存 | `yum clean all` | `apt-get clean` |

## 四、典型综合示例

### 示例 1：新机器初始化检查清单

```bash
# 1. 系统与内核
uname -a
cat /etc/os-release

# 2. CPU 与内存
nproc
free -h

# 3. 磁盘
df -hT
lsblk

# 4. 挂载
cat /proc/mounts | column -t | head -20

# 5. 网卡与流量
cat /proc/net/dev
ip addr

# 6. 设备
lspci -tv | head -30
lsusb -tv

# 7. 时间
date
timedatectl

# 8. 已安装的包数量
rpm -qa | wc -l        # RHEL 系
dpkg -l | wc -l        # Debian 系
```

### 示例 2：磁盘写满的完整排查

```bash
# 1. 确认哪个分区满了
df -h
# 输出示例：
# Filesystem      Size  Used Avail Use% Mounted on
# /dev/sda1        50G   50G   0G 100% /

# 2. 定位大目录
du -sh /* 2>/dev/null | sort -rh | head -10
# 输出示例：
# 30G	/var
# 12G	/home

du -sh /var/* 2>/dev/null | sort -rh | head -10
# 28G	/var/log

# 3. 找大文件
find /var -xdev -type f -size +500M -exec ls -lh {} \; 2>/dev/null
# 输出示例：
# -rw-r--r-- 1 root root 12G Mar 26 20:16 /var/log/app.log

# 4. 确认是否被进程占用（直接 rm 可能不释放空间）
lsof /var/log/app.log
# 输出示例：
# java  12345 tomcat  5w  REG  253,1 12884901888 123456 /var/log/app.log

# 5. 正确做法：清空文件内容而不是删除（保留 fd）
: > /var/log/app.log
# 或
truncate -s 0 /var/log/app.log

# 6. 若必须删除，先确认进程不再需要它，或重启进程

# 7. 复查
df -h /var
```

### 示例 3：批量修改权限

```bash
# 目录 755、文件 644（网站目录的标准权限）
find /var/www -type d -exec chmod 755 {} \;
find /var/www -type f -exec chmod 644 {} \;

# 更高效的写法
find /var/www -type d -print0 | xargs -0 chmod 755
find /var/www -type f -print0 | xargs -0 chmod 644

# 统一属主
chown -R www-data:www-data /var/www     # Debian/Ubuntu
chown -R apache:apache /var/www         # RHEL/CentOS

# 共享目录：SGID + 指定权限
mkdir -p /data/team
chgrp dev /data/team
chmod 2775 /data/team      # SGID + rwxrwsr-x

# 保护日志：只允许追加
chattr +a /var/log/app.log
```

### 示例 4：查找并清理大文件/旧文件

```bash
# 找出 30 天前修改过且大于 100M 的文件
find /data -xdev -type f -size +100M -mtime +30 -exec ls -lh {} \;

# 先预演要删什么
find /data/logs -type f -name '*.log' -mtime +90 -print

# 确认无误后删除
find /data/logs -type f -name '*.log' -mtime +90 -delete

# 用 xargs 提高效率
find /data/logs -type f -name '*.log' -mtime +90 -print0 | xargs -0 rm -f

# 清理已删除但仍占空间的文件
lsof | grep deleted
```

### 示例 5：包管理排错

```bash
# 场景：yum install 报依赖冲突

# 1. 清理缓存重试
yum clean all
yum makecache

# 2. 查看详细信息
yum install pkg --assumeno -v

# 3. 查看依赖关系
yum deplist pkg

# 4. 哪些包依赖它
rpm -q --whatrequires pkg

# 5. 查看历史并回滚
yum history
yum history info 15
yum history undo 15

# 6. 校验某个已安装包的文件是否被篡改
rpm -V pkg

# 7. 反查某个文件属于哪个包
rpm -qf /etc/httpd/conf/httpd.conf
yum provides /etc/httpd/conf/httpd.conf
```

### 示例 6：把"删不掉的文件"处理掉

```bash
# 1. 权限不足？
ls -l file1
# -rw-r--r-- 1 root root 1024 Mar 26 20:16 file1
# 普通用户删不掉 → 需要 sudo 或请属主操作

# 2. 目录没有写权限？
ls -ld $(dirname file1)

# 3. 被 chattr +i 保护？
lsattr file1
# ----i---------e------- file1
chattr -i file1

# 4. 文件名含特殊字符（换行、不可见字符）？
ls -lb            # 以八进制显示不可见字符
find . -maxdepth 1 -name '*' -print0 | xargs -0 -I{} sh -c 'printf "%q\n" "{}"'
# 用 inode 删除
ls -i file1       # 得到 inode 号，如 123456
find . -maxdepth 1 -inum 123456 -delete

# 5. 文件系统只读？
mount | grep ' / '
# 若是 ro，需要先重新挂载为 rw
mount -o remount,rw /
```

## 五、常见问题与注意事项

1. **命令找不到**
   先用 `command -v xxx` 确认；很多"老命令"（`netstat`、`ifconfig`、`tree`、`lsof`、`mlocate`）在新系统上默认不安装，需要单独装包。新系统的对应工具：`netstat`→`ss`、`ifconfig`→`ip`、`route`→`ip route`。

2. **`ls -l` 的总用量与 `du` 不一致**
   硬链接、稀疏文件、已删除但被打开的文件、挂载点覆盖。排查顺序：`lsof | grep deleted` → `du -sh --apparent-size` → 检查挂载。

3. **`rm -rf` 误删**
   没有任何回收站。防护手段：`-i` 交互确认、变量引用加 `${VAR:?}`、生产环境用 `mv` 到回收目录、必要时启用 `trash-cli`。

4. **`chmod 777` 的代价**
   任何用户都能读写执行。正确做法是按最小权限原则分配：文件 `644`、目录 `755`、可执行脚本 `755`、私钥 `600`，配合属组实现共享。

5. **SUID 文件是提权风险点**
   定期审计 `find / -xdev -perm -4000 -o -perm -2000`，只保留必要项（如 `passwd`、`sudo`、`mount`）。

6. **`chattr +i` 后忘了去掉**
   症状是"连 root 都删不掉/改不了"。用 `lsattr` 检查后 `chattr -i`。

7. **`find` 全盘搜索极慢**
   加 `-xdev`、限定目录与深度、排除 `/proc` `/sys`。或者先 `updatedb` 再用 `locate`。

8. **`find -exec` 的性能**
   `-exec cmd {} \;` 每个文件启动一次进程；改用 `-exec cmd {} +` 或 `xargs -0` 大幅提速。

9. **`mount` 之后重启失效**
   需要写入 `/etc/fstab`。修改后必须 `mount -a` 验证，写错会导致系统无法启动。

10. **`fuser -km` 会杀进程**
    先用不带 `-k` 的 `fuser -m` 或 `lsof +D` 查清楚占用者，再决定。

11. **`rpm -e` 报错**
    常见原因：包名带了 `.rpm` 后缀、存在依赖（先卸依赖或用 `rpm -e --nodeps`）、包已被删。

12. **`yum update` 会升级内核**
    升级内核后需要重启才生效，且旧内核通常保留。**生产环境升级前先在测试环境验证**。

13. **`passwd` 无权限修改他人**
    只有 root 能 `passwd user1`。普通用户只能改自己的。

14. **`umask` 的影响被忽视**
    新建文件的权限由 umask 决定，排查"为什么文件权限不对"时别忘了 `umask` 检查。

15. **版本与发行版差异**
    本笔记的命令在 RHEL/CentOS 系上最直接可用；Debian/Ubuntu 系中 `rpm`/`yum` 相关命令不适用，需换成 `dpkg`/`apt`。所有涉及参数细节、默认值、输出格式的内容，**请以实际环境的 `man` 手册为准**。

16. **原文中的若干笔误汇总**
    为了不删信息，原文命令全部保留。这里集中列出会导致执行失败的写法：
    - `grpck` 检查的是 `/etc/group`（原文写 `/etc/passwd`）。
    - `rpm -e package_name.rpm` 应去掉 `.rpm`。
    - `rpm -ivh --nodeeps` 应为 `--nodeps`。
    - `yum update package_name.rpm` 不是"更新所有包"；更新所有包是 `yum update`。
    - `userdel -r` 是"同时删除主目录"，不是"排除主目录"。
    - `rpm -q --whatprovides` 显示的是包提供的"能力"，不是体积。
    - `mount -t smbfs` 已废弃，改用 `-t cifs`。
    - `find -name *.jpg` 应加引号。
    - `rpm -qa gpg-pubkey` 是列出公钥包，不是校验完整性。
    - `rpm -Vp package.rpm` 是校验包文件，不是确认未安装。

## 六、小结

- 这份速查表按**"系统信息 → 开关机 → 文件目录 → 搜索 → 挂载 → 磁盘 → 用户 → 权限 → 特殊属性 → 压缩 → RPM → YUM"**十二个主题组织，覆盖了日常运维的主要操作面。
- **三类查询工具要分清**：`which`/`whereis`/`type`（找命令）、`find`（实时遍历，慢但准）、`locate`（索引，快但可能过期）。
- **`df` 看分区、`du` 看目录**；两者不一致时优先排查已删除未释放的 fd、稀疏文件、硬链接、挂载点覆盖。
- **权限三要素**：属主/属组/其他人 × 读/写/执行，另有 SUID(4)/SGID(2)/Sticky(1) 三个特殊位；新建文件的默认权限由 `umask` 决定。
- **`chattr`** 的 `a`（只追加）与 `i`（不可变）最实用，`c`/`s`/`u` 在现代文件系统上基本不生效。
- **压缩三件套**：`tar` 负责打包，`gzip`/`bzip2`/`xz` 负责压缩；`zip` 压缩目录必须 `-r`；`rar` 保留目录结构用 `x` 而非 `e`。
- **RPM 体系**：`rpm` 管单包（`q` 查询、`i` 安装、`U`/`F` 升级、`e` 卸载、`V` 校验），`yum`/`dnf` 管依赖与仓库。
- **新系统的对应关系**：`netstat`→`ss`、`ifconfig`→`ip`、`init`→`systemctl`、`yum`→`dnf`、`tree` 需单独安装。
- **危险操作要谨慎**：`rm -rf`、`fuser -km`、`shutdown -r now`、`rpm -e --nodeps`、`/etc/fstab` 修改，每一项都应有确认与回滚预案。
- 原文所有命令已完整保留；原文中存在笔误或已过时之处已在对应小节注明并给出正确写法。**涉及版本敏感的参数与行为，请以具体环境的 `man` 手册为准。**

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
