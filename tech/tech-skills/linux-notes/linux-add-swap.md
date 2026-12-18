---
title: Linux<增加 swap>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<增加 swap>

> **一句话**：给机器加 swap 就是「`dd` 造文件 → `mkswap` 打标记 → `swapon` 注册给内核 → 写 `/etc/fstab` 持久化」四步，它是内存不足时的缓冲垫，不是内存的替代品。

## 一、背景与适用场景

Swap（交换分区/交换文件）是磁盘上的一块空间，当物理内存（RAM）不足时，内核会把暂时不用的内存页（page）换出到 swap，从而腾出 RAM 给正在运行的进程使用。

需要增加 swap 的典型场景：

- 机器内存小（如 1G/2G 的虚拟机），启动 MySQL、Elasticsearch、Jenkins、编译大型项目时被 OOM Killer（Out Of Memory Killer）直接杀进程，`dmesg` 里能看到 `Out of memory: Killed process ...`；
- 云主机/容器规格固定，无法升级内存，先用 swap 顶一下；
- 安装某些软件（如 Oracle、Solr、K8s 组件）时检查项要求存在 swap；
- 怕某台机器瞬时内存尖峰导致服务崩溃。

> swap 不是免费的：磁盘 I/O 速度比内存慢几个数量级，频繁换页会让系统「卡顿」甚至假死（thrashing，抖动）。所以 swap 只是**应急与缓冲手段**，真正的解决之道是加内存或优化应用内存占用。

## 二、核心概念与原理

### 2.1 分页与换页

Linux 内存管理以页（通常 4KB）为单位。内核把内存分为：

- **匿名页（anonymous page）**：没有对应磁盘文件的内存内容，如进程的堆、栈。回收时只能写进 swap。
- **文件页（file-backed page）**：对应磁盘上某个文件的缓存（page cache），回收时直接丢弃或回写文件，不需要 swap。

只有匿名页（以及被 `mlock` 之外的情况）才需要 swap。所以 swap 的作用本质上是「给匿名页一个后备存储」。

```text
              物理内存 RAM（页框，4KB 一页）
   ┌───────────────────────────────────────────────────┐
   │  匿名页（堆/栈）        文件页（page cache）       │
   │  ┌────┬────┬────┐      ┌────┬────┬────┬────┐     │
   │  │ A1 │ A2 │ A3 │      │ F1 │ F2 │ F3 │ F4 │     │
   │  └─┬──┴─┬──┴─┬──┘      └─┬──┴─┬──┴─┬──┴─┬──┘     │
   └────┼────┼────┼───────────┼────┼────┼────┼────────┘
        │    │    │           │    │    │    │
  内存紧张时 │    │      回收时直接丢弃或回写原文件
        │    │    │           │    │    │    │
        ▼    ▼    ▼           ▼    ▼    ▼    ▼
   ┌─────────────────┐   ┌────────────────────────────┐
   │  swap 区域       │   │  磁盘上的原文件            │
   │  (只有匿名页来)  │   │  (page cache 的后备)       │
   └─────────────────┘   └────────────────────────────┘

   匿名页没有磁盘后备 → 回收时只能写 swap → 没有 swap 就只能 OOM
   文件页有磁盘后备 → 回收时丢弃即可 → 不占 swap 空间
```

图解说明：

- 决定「要不要 swap」的唯一标准是：这页内存**有没有磁盘上的后备文件**。堆、栈这类匿名页没有，所以必须靠 swap。
- 文件页（读过的文件内容缓存）回收时只是丢弃或回写，不占 swap——这也是「加了 swap 之后 `free` 的 available 变多」看起来有效、实际性能仍受磁盘拖累的原因。
- 一旦匿名页被换出，再次访问要读回内存（swap in），这就是卡顿的来源；持续大量换入换出称为 thrashing（抖动）。

### 2.2 swappiness

`vm.swappiness`（范围 0~100，默认多为 60）控制内核换页的积极程度：

- 值越高，内核越倾向于提前把不活跃页换到 swap（给 page cache 腾空间）；
- 值越低，越倾向于保留在内存里，物理内存快用尽时才换出。

```bash
cat /proc/sys/vm/swappiness      # 查看当前值
sysctl vm.swappiness=10          # 临时修改
# 持久化：写入 /etc/sysctl.conf 或 /etc/sysctl.d/*.conf
echo 'vm.swappiness=10' >> /etc/sysctl.conf
sysctl -p
```

数据库服务器通常建议调低（如 10 或更低），避免热数据被换出造成延迟毛刺；普通桌面/构建机保持默认即可。**以具体业务与内核版本为准**。

### 2.3 两种形式：swap 分区 vs swap 文件

| 对比项 | swap 分区 | swap 文件 |
| --- | --- | --- |
| 位置 | 独立磁盘分区（`fdisk`/`parted` 划分，类型 82） | 普通文件（如 `/var/swapfile`） |
| 扩缩容 | 麻烦，常需重启或 LVM | 容易：新建文件即可 |
| 性能 | 略好（连续块、无文件系统开销） | 略差（多一层文件系统开销） |
| 文件系统限制 | 不受文件系统影响 | 部分文件系统/特性不支持（历史上有 Btrfs 限制，**以具体内核与文件系统版本为准**） |
| 适用 | 生产环境、规划期就留好 | 临时扩容、虚拟机、无法重新分区 |

原笔记采用的方式是 **swap 文件**（`dd` 创建 + `mkswap` + `swapon`），因为不需要重新分区，最适合已经装好系统的机器。

### 2.4 swapon / swapoff 做了什么

- `mkswap`：在文件/分区头部写入 swap 签名与元数据（magic number、版本、页大小、标签 UUID），把它「格式化」成 swap 区域。**注意：这一步会覆盖文件原有内容**。
- `swapon`：把该区域注册给内核，内核在 `/proc/swaps` 中记录它，此后换页就能用。
- `swapoff`：注销该区域。内核会把其中的页**读回内存**再释放，所以如果内存不够，swapoff 可能失败或非常慢。

```mermaid
stateDiagram-v2
    [*] --> 普通文件: dd / fallocate 创建
    普通文件 --> 已格式化: mkswap 写入签名与 UUID
    已格式化 --> 已启用: swapon 注册给内核
    已启用 --> 已启用: 内核换页写入 / 读回
    已启用 --> 已格式化: swapoff 注销（页读回内存）
    已格式化 --> 普通文件: 重新 mkswap（会覆盖内容）
    已启用 --> [*]: rm -f 删除文件（必须先 swapoff）
    已格式化 --> [*]: rm -f 删除文件
    note right of 已启用
        此时 /proc/swaps 与 swapon --show 可见
        free -m 的 Swap 行非 0
    end note
    note right of 已格式化
        只是打了标记，未生效
        此时 free -m 的 Swap 仍是 0
    end note
```

图解说明：

- 三个状态缺一不可：`mkswap` 只打标记（`free -m` 里 Swap 仍是 0），**必须再 `swapon` 才真正生效**——这是最常见的「我明明格式化了」误判。
- 只有 `已格式化` 与 `普通文件` 状态可以安全删除；处于 `已启用` 时直接 `rm` 会让内核引用一块已消失的空间。
- `swapoff` 是有代价的逆向操作：内核必须把 swap 里的页**全部读回内存**，内存不够时会失败（`Cannot allocate memory`）或极慢。

## 三、详细操作步骤（基于原笔记命令扩写）

原笔记的四步流程完整保留如下，所有操作**必须以 root 用户执行**（或 `sudo`）。

```mermaid
flowchart TD
    A[准备加 swap] --> B[df -h /var 确认剩余空间]
    B --> C{空间够吗?}
    C -->|不够| D[换分区 或 减小 count]
    C -->|够| E[dd if=/dev/zero of=/var/swapfile<br/>bs=1024 count=2097152]
    D --> E
    E --> F[ls -lh /var/swapfile 核对实际大小]
    F --> G[chmod 0600 /var/swapfile<br/>先收紧权限 再启用]
    G --> H[mkswap /var/swapfile]
    H --> I[swapon /var/swapfile]
    I --> J{swapon --show 有输出?}
    J -->|否| K[看报错：read swap header failed<br/>说明 mkswap 没成功]
    J -->|是| L[free -m 确认 Swap 行]
    L --> M[echo swap 条目 >> /etc/fstab]
    M --> N[swapon -a 预检 fstab 无报错]
    N --> O{需要调优?}
    O -->|数据库/缓存| P[vm.swappiness=10 → sysctl -p]
    O -->|构建机/桌面| Q[保持默认]
    P --> R[完成 可选重启验证]
    Q --> R
    K --> H
```

图解说明：

- 整条链上最容易漏的是 `chmod 0600` 与 `swapon -a` 预检：前者防敏感数据泄露，后者防 fstab 写错导致开机异常。
- `ls -lh` 核对大小这一步不能省——`bs × count` 算错是最常见的错误，原笔记的「512M」与实际 2G 就是典型例子。
- 顺序上建议**先 chmod 再 swapon**，避免出现一段权限过宽的窗口期。

### 步骤 1：用 dd 创建文件

```bash
# 原笔记命令
dd if=/dev/zero of=/var/swapfile bs=1024 count=2097152
```

参数说明：

- `if=/dev/zero`：输入文件（input file），`/dev/zero` 是内核提供的无限零字节设备，读它不会消耗磁盘 I/O。
- `of=/var/swapfile`：输出文件（output file），即要创建的 swap 文件。
- `bs=1024`：块大小（block size）为 1024 字节 = 1K。
- `count=2097152`：复制 2097152 个块。

容量计算：`bs × count = 1024 × 2097152 = 2147483648` 字节 = **2 GiB**。

> **原笔记中一处需要纠正的表述**：原文写「文件的大小是 512000 个 block，一般情况下 1 个 block 为 1K，所以这里空间是 512M」，并且说「会创建 /home/swap 这么一个分区文件」。按原命令 `bs=1024 count=2097152` 实际得到的是 `/var/swapfile`、大小 2G；若想要 512M，应写成 `count=524288`（1024 × 524288 = 536870912 字节 = 512 MiB）；若想得到 2G 且 `bs=1M`，则 `count=2048`。实际使用时请以 `ls -lh /var/swapfile` 的结果为准。

`dd` 的典型输出：

```text
2097152+0 records in
2097152+0 records out
2147483648 bytes (2.1 GB, 2.0 GiB) copied, 3.512 s, 611 MB/s
```

**注意事项**：

- 文件必须落在**本地磁盘**上，不要放在 NFS、网络存储或 `/tmp`（可能被清理）。
- `dd` 是「真写」，会真实占用磁盘空间（不像 `fallocate` 可能只分配元数据）。原笔记用 `dd` 的好处是写出的内容为全零，兼容性最好；`fallocate -l 2G /var/swapfile` 更快，但某些旧文件系统上用 `fallocate` 建的交换文件可能不被接受（因为不是连续/真实块），**以具体环境为准**。
- 要保证所在分区剩余空间足够：`df -h /var` 先查一下。

### 步骤 2：格式化为 swap

```bash
# 原笔记命令
mkswap /var/swapfile
```

典型输出：

```text
Setting up swapspace version 1, size = 2 GiB (2147479552 bytes)
no label, UUID=6a1f0d5c-6f2b-4c0e-9a1d-1b2c3d4e5f60
```

> 常见错误：`mkswap` 后忘记 `swapon`，此时 swap 并没有生效。`mkswap` 只是打标记，**必须再 `swapon` 才会启用**。

### 步骤 3：启用并收紧权限

```bash
# 原笔记命令
swapon /var/swapfile
chmod -R 0600 /var/swapfile
```

- `swapon` 把 swap 区域注册给内核，无输出即成功。
- `chmod -R 0600 /var/swapfile`：把 swap 文件权限设为仅属主可读写（0600 = `rw-------`）。这是**重要的安全加固**：swap 里可能包含进程内存中的敏感数据（密码、密钥、业务数据），若权限是 0644，其他用户可以直接读到。`-R` 对单个文件不是必需的，但保留无害。

> 建议顺序：**先 chmod 再 swapon**，避免短暂窗口内文件权限过宽。

验证是否生效：

```bash
swapon --show
# 输出示例：
# NAME          TYPE SIZE USED PRIO
# /var/swapfile file   2G   0B   -2

cat /proc/swaps
# 输出示例：
# Filename        Type       Size    Used    Priority
# /var/swapfile   file       2097148 0       -2
```

### 步骤 4：验证与开机自动挂载

```bash
free -m
```

典型输出（单位 MB）：

```text
              total        used        free      shared  buff/cache   available
Mem:           1832         612         187          12        1032         998
Swap:          2047           0        2047
```

`Swap` 一行由原来的 0 变成 2047，说明 2G swap 已生效。原笔记中「发现增加了 512M」的数字与所用 `count` 有关，实际以 `free -m` 为准。

**持久化（关键）**：`swapon` 只是运行时生效，机器重启后消失。需要写入 `/etc/fstab`：

```bash
# 原笔记命令
echo "/var/swapfile   swap  swap  defaults  0  0" >> /etc/fstab
```

`/etc/fstab` 每行 6 个字段，含义如下：

| 字段 | 本例值 | 含义 |
| --- | --- | --- |
| 1 设备/文件 | `/var/swapfile` | 要挂载的对象，可写路径、UUID=、LABEL= |
| 2 挂载点 | `swap` | swap 没有挂载点，固定写 `swap` |
| 3 文件系统类型 | `swap` | 固定写 `swap` |
| 4 挂载选项 | `defaults` | 默认选项（等价于 `rw,suid,dev,exec,auto,nouser,async`） |
| 5 dump 备份 | `0` | 不参与 dump 备份 |
| 6 fsck 检查顺序 | `0` | 不参与开机 fsck |

```text
/var/swapfile   swap  swap  defaults  0  0
      │          │     │      │      │  └─ 字段6：fsck 顺序，swap 固定 0
      │          │     │      │      └──── 字段5：dump 备份，swap 固定 0
      │          │     │      └─────────── 字段4：挂载选项，defaults 或加 pri=10
      │          │     └────────────────── 字段3：文件系统类型，固定写 swap
      │          └──────────────────────── 字段2：挂载点，swap 没有挂载点，固定写 swap
      └─────────────────────────────────── 字段1：设备/文件，可用 UUID= 或 LABEL=

常见写错的样子（都会导致开机异常或 swap 不生效）：
  /var/swapfile  swapfile  swap  defaults  0  0    ✗ 字段2 写成了 swapfile
  /var/swapfile  swap  swap  defaults             ✗ 只写了 4 个字段
  /home/swap     swap  swap  defaults  0  0        ✗ 路径与实际创建的文件不符（原笔记笔误）
  UUID=3f2a...   swap  swap  defaults,pri=10  0  0 ✓ 用 UUID 更稳，避免设备名漂移
```

图解说明：

- swap 行的字段 2、3 都固定是 `swap`，字段 5、6 都固定是 `0`——唯一有自由度的只有字段 1（用什么标识）和字段 4（选项）。
- 字段 1 推荐写 UUID 或 LABEL：设备名（`/dev/sdb1`）在插拔磁盘、调整 SATA 顺序后可能变化，用 UUID 不会漂移。
- 写完务必用 `swapon -a` 预检：它会按 fstab 尝试启用，有语法或路径错误会当场报出来，比重启后才发现安全得多。

**验证 fstab 写法是否正确**（强烈建议做，避免写错导致开机失败）：

```bash
# 模拟挂载 fstab 中所有条目，有报错就说明该行有问题
mount -a
# 单独检查 swap 条目
swapon -a
# 关闭后再全部开启，完整演练一遍
swapoff -a && swapon -a && swapon --show
```

> 另一个可选优化：给 swap 加上优先级 `pri=10`，让多个 swap 区域按优先级选用，例如写成 `/var/swapfile swap swap defaults,pri=10 0 0`。不写时默认优先级为 -2。

## 四、完整示例：给 2G 内存的虚拟机加 2G swap

```bash
# 0) 切换到 root
sudo -i

# 1) 先看现状
free -m
df -h /var            # 确认剩余空间

# 2) 创建 swap 文件
dd if=/dev/zero of=/var/swapfile bs=1024 count=2097152

# 3) 收紧权限（建议在启用前完成）
chmod 0600 /var/swapfile

# 4) 格式化
mkswap /var/swapfile

# 5) 启用
swapon /var/swapfile

# 6) 验证
swapon --show
free -m

# 7) 持久化
echo "/var/swapfile   swap  swap  defaults  0  0" >> /etc/fstab
swapon -a              # 确认 fstab 条目无误

# 8) 可选：调整 swappiness
echo 'vm.swappiness=10' >> /etc/sysctl.conf
sysctl -p
```

## 五、删除与缩容 swap

```bash
# 1) 先停用
swapoff /var/swapfile

# 2) 从 fstab 中删掉对应行
vi /etc/fstab           # 或 sed -i '\|/var/swapfile|d' /etc/fstab

# 3) 删除文件
rm -f /var/swapfile

# 4) 验证
free -m
```

> `swapoff` 前请确保剩余内存足以容纳 swap 中已换出的页。若系统内存紧张，`swapoff` 会报 `swapoff failed: Cannot allocate memory`，此时应先释放内存或重启后再操作。

## 六、常见问题与注意事项

1. **`swapon` 报 `swapon: /var/swapfile: read swap header failed: Invalid argument`**。文件没有正确 `mkswap`，或者被创建为空文件、权限/属主异常。重新 `mkswap` 即可（注意会覆盖内容）。
2. **重启后 swap 消失**。没有写入 `/etc/fstab`，或写入的路径写错（本例应为 `/var/swapfile` 而不是原笔记文字描述里的 `/home/swap`）。用 `swapon -a` 验证 fstab。
3. **写入 fstab 格式错误导致开机失败**。常见于多写/少写字段、把 `swap` 写成 `swapfile`。执行 `mount -a`/`swapon -a` 能提前发现；也可在 `defaults` 后多留一个空格不影响，字段之间用空格或 Tab 分隔即可。
4. **磁盘空间被吃满**。swap 文件等于实打实占用磁盘。若 `/var` 分区只剩 1G 却创建 2G 文件，会把分区写满导致服务异常（甚至无法登录）。创建前务必 `df -h`。
5. **swap 越用越卡**。说明系统真的内存不足，此时应扩内存或排查内存泄漏，而不是继续加 swap。
6. **已经卡死怎么办**。若系统已无响应，可尝试 `sync && echo 3 > /proc/sys/vm/drop_caches` 释放缓存（仅临时缓解，不解决根因），或通过控制台强制重启。
7. **不要在 `/tmp`、`/dev/shm` 等 tmpfs 上建 swap**，这些本身就是内存文件系统，会形成「用内存当 swap」的循环。
8. **容器里的 swap 通常不可用**。Docker/K8s 默认关闭 swap（K8s 甚至要求节点关闭 swap，除非显式配置），容器内加 swap 文件无效。**以具体编排平台版本为准**。
9. **安全风险**。swap 中可能残留敏感数据。要么收紧权限（0600），要么在停用后 `shred -u /var/swapfile` 彻底擦除。

## 七、延伸：swap 分区、LVM 与 zram

### 7.1 使用独立 swap 分区

如果磁盘还有未分配空间、或者在装机阶段就规划了 swap 分区，性能略优于 swap 文件。

```bash
# 1) 查看磁盘与分区
lsblk
fdisk -l

# 2) 用 fdisk 新建分区，类型设为 82（Linux swap）
fdisk /dev/sdb
# 交互按键依次：n（新建）→ p（主分区）→ 1（分区号）→ 起始扇区回车 → 大小如 +4G
# → t（改类型）→ 82（swap）→ w（保存退出）

# 3) 格式化为 swap
mkswap /dev/sdb1

# 4) 启用
swapon /dev/sdb1

# 5) 取 UUID（推荐用 UUID 写 fstab，避免设备名漂移）
blkid /dev/sdb1
# 输出：/dev/sdb1: UUID="3f2a...-...." TYPE="swap" PARTUUID="...."

# 6) 写入 fstab（用 UUID 更稳）
echo "UUID=3f2a...-....   swap   swap   defaults,pri=10   0   0" >> /etc/fstab

# 7) 验证
swapon --show
free -m
```

> 设备名（`/dev/sdb1`）在插拔磁盘、调整 SATA 顺序后可能变化，**生产环境建议在 fstab 中用 UUID 或 LABEL**，用 `blkid` 查、用 `lsblk -f` 复核。

### 7.2 LVM 环境下扩缩 swap

若根卷组（VG）还有空闲空间，可以在线扩容 swap：

```bash
vgs                                  # 查看卷组剩余空间
lvs                                  # 查看逻辑卷

# 1) 关闭当前 swap
swapoff /dev/mapper/vg0-swap

# 2) 扩展逻辑卷
lvextend -L +4G /dev/vg0/swap
# 或指定到固定大小
lvextend -L 8G /dev/vg0/swap

# 3) 重新格式化（swap 没有文件系统，不能 resize2fs）
mkswap /dev/vg0/swap

# 4) 重新启用
swapon /dev/vg0/swap
swapon --show
```

由于 fstab 里通常已按 UUID 或 `/dev/mapper/...` 路径登记了 swap，只需 `swapon -a` 即可恢复，无需改 fstab。

### 7.3 zram / zswap：内存压缩式交换

当内存小又想避免磁盘 IO 时，可以用内存压缩的方式做交换：

- **zram**：在内存中划出一块区域，用 LZ4/LZO 压缩后充当 swap。压缩比通常在 2~3 倍，访问速度远快于磁盘。Android 与部分发行版默认启用。
- **zswap**：内核特性，把要换出的页先压缩缓存在内存池里，写回磁盘前先压缩，是「内存 + 磁盘」的折中方案。

查看与启用（CentOS 7+ 常见）：

```bash
# 查看是否已有 zram
ls /dev/zram*
swapon --show
cat /sys/module/zswap/parameters/enabled    # zswap 状态（Y/N）

# 临时启用 zswap
echo 1 > /sys/module/zswap/parameters/enabled

# 手动创建 zram（需内核模块支持）
modprobe zram
echo lz4 > /sys/block/zram0/comp_algorithm
echo 1G > /sys/block/zram0/disksize
mkswap /dev/zram0
swapon -p 100 /dev/zram0          # 优先级设高，优先使用 zram
```

> zram 本身占用内存，只在「内存小但 CPU 有余量」的场景划算；并且需要内核模块与 systemd 单元支持，**以具体发行版与内核版本为准**。

### 7.4 监控 swap 使用情况

```bash
free -m                         # 总量与已用
swapon --show                   # 每个 swap 区域的使用量
cat /proc/meminfo | grep -i swap
# SwapCached / SwapTotal / SwapFree

# 采样换入换出速率（si/swap in、so/swap out），持续大于 0 说明内存紧张
vmstat 1 10
# 输出中 si、so 两列是关键；bi、bo 是块设备读写

# 谁在占用 swap（需要脚本遍历 /proc）
for f in /proc/*/status; do
  awk '/^Name:/{n=$2} /^VmSwap:/{if($2>0) print $2, n}' $f 2>/dev/null
done | sort -rn | head -10

# sar 统计历史（需 sysstat）
sar -S 1 5
```

判断标准：`so`（换出）持续大于零说明系统在主动换页，内存不足；`si` 高说明大量数据从 swap 读回，性能已经受明显影响。

```text
vmstat 1 10 的关键两列怎么读（其余列先忽略）

  r  b   swpd   free   buff  cache   si   so    bi    bo   in  cs us sy id wa st
  1  0   2048  187000  12000 1032000   0    0     0     0  120  340  2  1 97  0  0
                              ↑      ↑    ↑
                          swpd    si   so
                        已用swap  换入  换出（单位 KB/s）

  健康：si=0  so=0        swap 有空间但内核不主动换页 → 内存够用
  预警：so 持续 > 0      内核开始把页写进 swap → 内存开始吃紧
  告警：si 持续 > 0      大量页从 swap 读回 → 性能已明显受损（卡顿）
  严重：si/so 都很高     thrashing（抖动），系统接近假死

  配套指标：
    free -m 的 Swap used        → 累计换了多少出去
    /proc/meminfo 的 SwapCached  → 已在 swap 里但又被读回缓存的页
    swapon --show 的 USED       → 每个 swap 区域各自用了多少
```

图解说明：

- `si`/`so` 是**速率**（每秒换入/换出量），`swpd` 是**累计量**：只看累计量会误判（曾经换过不代表现在紧张）。
- `so > 0` 只是预警，`si > 0` 才是真正影响性能的信号——因为换入意味着有进程在等磁盘。
- 采集脚本里用 `vmstat 1 10` 而不是 `vmstat`：前两行是自开机以来的平均值，会把结论带偏，应丢弃。

## 八、调优建议

1. **`vm.swappiness`**：数据库/缓存型服务建议 1~10，避免热数据被换出；批处理/构建机可保持默认 60。
2. **`vm.vfs_cache_pressure`**：控制内核回收 dentry/inode 缓存的积极程度，默认 100。文件服务器可适当调低（如 50）以保留元数据缓存。
3. **swap 优先级**：多个 swap 区域时用 `pri=` 区分，数字大的优先使用。把快的设备（SSD、zram）优先级设高。
4. **别把 swap 当内存用**：如果长期 swap 占用超过 50%，说明物理内存配置不足，应加内存或优化应用（减少堆大小、限制并发、修内存泄漏）。
5. **应用层也可以控制**：Java 可通过 `-XX:MaxRAMPercentage` 等参数限制堆，避免 JVM 把内存吃满触发换页。
6. **关闭 swap 的场景**：某些低延迟系统（实时交易、高性能数据库）、以及 Kubernetes 节点（默认要求关闭 swap），应彻底 `swapoff -a` 并注释 fstab 中的 swap 行。**以具体平台要求为准**。

## 九、操作检查清单

- [ ] 已 `df -h` 确认目标分区剩余空间足够
- [ ] swap 文件路径在本地磁盘，不在 NFS、tmpfs、`/tmp`
- [ ] 已用 `dd`（或 `fallocate`）创建，并 `ls -lh` 核对实际大小
- [ ] 已 `chmod 0600` 收紧权限
- [ ] 已 `mkswap` 格式化（注意会覆盖文件原有内容）
- [ ] 已 `swapon` 启用，并 `swapon --show` 复核
- [ ] `free -m` 中 Swap 行数值符合预期
- [ ] 已写入 `/etc/fstab`，且用 `swapon -a` 预检无报错
- [ ] 若做了重启验证，已确认重启后 swap 自动生效
- [ ] 已评估 `vm.swappiness` 是否需要调整
- [ ] 已在变更单中记录 swap 大小与所在分区，便于回滚

## 十、小结

- swap 是物理内存的磁盘后备，存放匿名页；能救急但性能远低于内存，不应替代加内存。
- 扩容三步曲：**`dd` 建文件 → `mkswap` 格式化 → `swapon` 启用**；`chmod 0600` 收紧权限；再 `echo "... swap swap defaults 0 0" >> /etc/fstab` 持久化。
- 原笔记命令 `dd if=/dev/zero of=/var/swapfile bs=1024 count=2097152` 实际得到 **2G**（`bs × count`），若要 512M 应取 `count=524288`，原文「512M」「/home/swap」的表述与命令不符，以实际命令与 `free -m` 为准。
- 验证用 `swapon --show`、`cat /proc/swaps`、`free -m`，fstab 用 `swapon -a` 预检。
- 生产环境注意磁盘余量、`vm.swappiness` 调优与数据安全，容器环境多数不适用。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
