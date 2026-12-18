---
title: Linux<解压\压缩文件>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<解压\压缩文件>

Linux<解压\压缩文件>

> **一句话**：`tar` 只负责**打包**，压缩是 `gzip`/`bzip2`/`xz` 干的活 —— 所以 `.tar.gz` 读作「先 tar 打包、再 gzip 压缩」，看懂这一层就再不会记错参数。

tar

--------------------------------------------------------------------------------

-c: 建立压缩档案

-x：解压

-t：查看内容

-r：向压缩归档文件末尾追加文件

-u：更新原压缩包中的文件

这五个是独立的命令，压缩解压都要用到其中一个，可以和别的命令连用但只能用其中一个。下面的参数是根据需要在压缩或解压档案时可选的。

--------------------------------------------------------------------------------

-z：有gzip属性的

-j：有bz2属性的

-Z：有compress属性的

-v：显示所有过程

-O：将文件解开到标准输出

下面的参数-f是必须的

-f: 使用档案名字，切记，这个参数是最后一个参数，后面只能接档案名。

# tar -cf all.tar *.jpg

这条命令是将所有.jpg的文件打成一个名为all.tar的包。-c是表示产生新的包，-f指定包的文件名。

# tar -rf all.tar *.gif

这条命令是将所有.gif的文件增加到all.tar的包里面去。-r是表示增加文件的意思。

# tar -uf all.tar logo.gif

这条命令是更新原来tar包all.tar中logo.gif文件，-u是表示更新文件的意思。

# tar -tf all.tar

这条命令是列出all.tar包中所有文件，-t是列出文件的意思

# tar -xf all.tar

这条命令是解出all.tar包中所有文件，-t是解开的意思

压缩

--------------------------------------------------------------------------------

tar -cvf jpg.tar *.jpg //将目录里所有jpg文件打包成jpg.tar

tar -czf jpg.tar.gz *.jpg   //将目录里所有jpg文件打包成jpg.tar后，并且将其用gzip压缩，生成一个gzip压缩过的包，命名为jpg.tar.gz

tar -cjf jpg.tar.bz2 *.jpg //将目录里所有jpg文件打包成jpg.tar后，并且将其用bzip2压缩，生成一个bzip2压缩过的包，命名为jpg.tar.bz2

tar -cZf jpg.tar.Z *.jpg   //将目录里所有jpg文件打包成jpg.tar后，并且用compress压缩，生成一个umcompress压缩过的包，命名为jpg.tar.Z

rar a jpg.rar *.jpg //rar格式的压缩，需要先下载rar for linux

zip jpg.zip *.jpg //zip格式的压缩，需要先下载zip for linux

解压

--------------------------------------------------------------------------------

tar -xvf file.tar //解压 tar包

tar -xzvf file.tar.gz //解压tar.gz

tar -xjvf file.tar.bz2   //解压 tar.bz2

tar -xZvf file.tar.Z   //解压tar.Z

unrar e file.rar //解压rar

unzip file.zip //解压zip

总结

--------------------------------------------------------------------------------

*.tar 用 tar -xvf 解压

*.gz 用 gzip -d或者gunzip 解压

*.tar.gz和*.tgz 用 tar -xzf 解压

*.bz2 用 bzip2 -d或者用bunzip2 解压

*.tar.bz2用tar -xjf 解压

*.Z 用 uncompress 解压

*.tar.Z 用tar -xZf 解压

*.rar 用 unrar e解压

*.zip 用 unzip 解压

--------------------------------------------------------------------------------

## 一、背景：Linux 上为什么有这么多压缩格式

在 Windows 上，我们习惯"一个压缩包 = 一个 exe 安装程序"，格式也基本统一为 zip 或 7z。Linux 上的情况不同：

- **打包与压缩是两件事**。`tar` 本质上是"**打包**"工具：把一堆文件和目录连同权限、时间戳、软硬链接信息拼成一个连续的文件（称为 tarball），它**本身不压缩**。压缩是由 `gzip`、`bzip2`、`xz`、`compress` 等工具完成的。所以 `xxx.tar.gz` 的真实含义是"先用 tar 打包，再用 gzip 压缩"。
- **历史积累多**。Unix 世界从 1970 年代就有了 `tar`、`compress`（`.Z`），后来又依次出现 `gzip`（`.gz`）、`bzip2`（`.bz2`）、`xz`（`.xz`）、`zstd`（`.zst`）。新老格式在真实环境里长期共存。
- **软件发行方式决定格式**。源码包普遍是 `.tar.gz` / `.tar.bz2` / `.tar.xz`；二进制包在 RHEL 系是 `.rpm`，在 Debian 系是 `.deb`；Java 生态常见 `.jar`/`.war`（本质是 zip）；Windows 传过来的文件多为 `.zip`/`.rar`/`.7z`。

因此，"看到后缀就知道该用什么命令"是 Linux 上的一项基本功，这也是原文最后那张"总结"表的价值所在。

### 1.1 打包与压缩是两步

```text
原始文件                    第 1 步：tar 打包            第 2 步：压缩器压缩
┌──────┐ ┌──────┐
│a.jpg │ │b.jpg │  ──tar -cf──▶  ┌────────────────┐  ──gzip──▶  ┌──────────────┐
├──────┤ ├──────┤                │ all.tar        │             │ all.tar.gz   │
│c.jpg │ │dir/  │                │ 文件头+内容拼接 │             │ 体积小很多    │
└──────┘ └──────┘                │ 保留权限/时间戳 │             └──────────────┘
                                 │ 本身不压缩      │
                                 └────────────────┘
   3 个文件 + 1 个目录             1 个连续文件                     再小一圈

反向：all.tar.gz ──gunzip──▶ all.tar ──tar -xf──▶ 原始文件与目录
```

图解说明：

- `tar`（tape archive）原意是「把文件写到磁带上」，它做的是**拼接**：把每个文件的头部信息（权限、属主、时间戳、大小）和内容顺序写进一个连续文件。
- 因为 tar 本身不压缩，`.tar` 通常和原始文件总大小差不多；真正缩小体积的是第二步的 `gzip`/`bzip2`/`xz`。
- 所以 Linux 上的组合后缀是**两层信息**：`xxx.tar.gz` = tar 打包 + gzip 压缩；`xxx.tar.xz` = tar 打包 + xz 压缩。记忆方法就是「从右往左读」。

### 1.2 看到后缀该怎么想

```mermaid
flowchart TD
    A["拿到一个压缩包"] --> B{"后缀有几层?"}
    B -->|"只有一层 .gz/.bz2/.xz/.Z"| C["单个文件被压缩<br/>直接用 gzip -d / bzip2 -d / xz -d / uncompress"]
    B -->|"两层 .tar.XXX"| D["tar 打包 + 压缩器"]
    B -->|".zip / .rar / .7z"| E["自带归档能力的格式<br/>unzip / unrar / 7z"]
    D --> F{"压缩器是哪个?"}
    F -->|".gz"| F1["tar -xzf"]
    F -->|".bz2"| F2["tar -xjf"]
    F -->|".xz"| F3["tar -xJf"]
    F -->|".Z"| F4["tar -xZf"]
    F -->|".zst"| F5["tar --zstd -xf"]
    E --> G["先看内容再解压<br/>unzip -l / unrar l / 7z l"]
    C --> H["解压后得到的是单个文件<br/>不是目录"]
```

图解说明：

- 判断的第一步是**数后缀层数**：一层说明是单文件压缩（用 `gzip`/`bzip2`/`xz` 直接处理），两层说明是 tar 归档 + 压缩（用 `tar` 加对应参数）。
- `.zip`/`.rar`/`.7z` 是「自带归档能力」的格式，不需要 `tar` 参与，直接用各自的命令。
- 后缀不可靠时（下载工具改名、`.tgz` 简写等），用 `file <文件名>` 看真实类型最稳妥。

## 二、核心概念

### 2.1 打包（archive）与压缩（compression）

| 概念 | 作用 | 典型工具 | 产物后缀 |
| --- | --- | --- | --- |
| 打包 | 把多个文件/目录合并成一个文件，保留权限、属主、时间戳、链接 | `tar`、`cpio` | `.tar` |
| 压缩 | 用算法减少数据体积 | `gzip`、`bzip2`、`xz`、`zstd`、`compress` | `.gz`、`.bz2`、`.xz`、`.zst`、`.Z` |

`tar` 把"打包"和"调用压缩器"两步合在一条命令里，通过 `-z`/`-j`/`-J`/`-Z` 这类参数决定是否以及用哪个压缩器。

### 2.2 常见压缩算法对比

| 格式 | 算法 | 压缩率 | 速度 | 内存占用 | 现状 |
| --- | --- | --- | --- | --- | --- |
| `.Z` | LZW（compress） | 低 | 快 | 小 | 历史产物，基本淘汰 |
| `.gz` | DEFLATE（gzip） | 中 | 快 | 小 | 仍然最通用 |
| `.bz2` | Burrows–Wheeler（bzip2） | 高 | 慢 | 中 | 使用率下降 |
| `.xz` | LZMA2（xz） | 最高 | 慢 | 大 | 发行版源码包主流 |
| `.zst` | Zstandard（zstd） | 高 | 很快 | 中 | 新兴，systemd/内核领域常用 |

一般经验：**gzip 速度与压缩率平衡最好**，所以兼容性最广；`xz` 体积最小，但压缩和解压都更慢、更吃内存；`bzip2` 处于中间，历史上曾用于大型源码包。具体数值随数据内容（文本 vs 二进制、重复度）差异很大，不能一概而论。

```text
压缩率（越短越好）                压缩速度（越快越好）
.Z   ██                          .Z   ██████████
.gz  ████                        .gz  █████████
.bz2 ███                         .bz2 ████
.xz  ██                          .xz  ███
.zst ███                         .zst ██████████

内存占用（越低越好）              通用性（越广越好）
.Z   ██                          .Z   █
.gz  ███                         .gz  ██████████
.bz2 ██████                      .bz2 █████
.xz  ██████████                  .xz  ███████
.zst █████                       .zst ███

（条形长度为相对示意，非精确数值；实际取决于数据内容与压缩级别）
```

图解说明：

- 四个维度里没有全能的赢家：`.gz` 靠「速度够快 + 兼容性最好」成为默认选择，`.xz` 靠「体积最小」成为源码包主流，`.zst` 靠「速度极快且压缩率不差」成为新宠。
- `.bz2` 和 `.Z` 属于**历史兼容需求**：只有拿到老包时才需要处理，新生成的归档不建议再用。
- 选型口诀：**要通用选 gzip，要最小选 xz，要快选 zstd，只为读老包才用 bzip2/compress**。

**压缩级别的影响**（补充）：

| 级别 | 含义 | 代价 |
| --- | --- | --- |
| `-1` | 最快 | 体积最大，通常比默认大几个百分点 |
| `-6` | 默认 | 平衡点，日常足够 |
| `-9` | 最慢 | 耗时与内存显著上升，体积通常只再小百分之几 |
| `--fast` / `--best` | gzip 的 `-1` / `-9` 别名 | 同上 |

「压缩级别越高越好」是常见误解：对已经压缩过的数据（jpg、mp4、已压缩的归档）再压缩几乎无效，反而白耗 CPU。

### 2.3 `tar` 的参数体系

`tar` 的参数设计是"**一个主操作 + 若干修饰参数**"。这也是原文强调的重点。

#### 五个主操作（互斥，只能用一个）

| 参数 | 英文含义 | 作用 |
| --- | --- | --- |
| `-c` | create | 建立新的归档文件（打包） |
| `-x` | extract | 从归档中解出文件（解压） |
| `-t` | list | 列出归档中的内容（查看） |
| `-r` | append | 向归档文件**末尾追加**文件 |
| `-u` | update | 更新归档中的文件（比归档内版本新才替换） |
| `-d` | diff | 额外提一句：比较归档与文件系统的差异 |

原文原话："这五个是独立的命令，压缩解压都要用到其中一个，可以和别的命令连用但只能用其中一个。"

这一点很重要：`tar` 遇到多个主操作时会报错（例如同时写 `-c -x`），因为它无法判断你要干什么。

#### 压缩格式参数（可选，决定是否压缩、用什么压缩）

| 参数 | 含义 |
| --- | --- |
| `-z` | 使用 gzip（GNU tar 也接受 `--gzip`），对应 `.gz` |
| `-j` | 使用 bzip2（`--bzip2`），对应 `.bz2` |
| `-J` | 使用 xz（`--xz`），对应 `.xz`（原文未列，常用故补充） |
| `-Z` | 使用 compress，对应 `.Z`（旧式） |
| `--zstd` | 使用 zstd（较新的 GNU tar 支持，**以具体版本为准**） |
| `-a` | 根据 `-f` 指定的文件名后缀**自动选择**压缩器（GNU tar 支持） |

#### 通用修饰参数

| 参数 | 含义 |
| --- | --- |
| `-v` | verbose，显示处理过程中的每个文件名 |
| `-f FILE` | 指定归档文件名 |
| `-O` | 将文件内容解开到**标准输出**（不落盘，常用于管道） |
| `-C DIR` | 解压到指定目录（`--directory`） |
| `-p` | 保留文件权限（解压时） |
| `-k` | 解压时不覆盖已存在的文件（`--keep-old-files`） |
| `--exclude=PATTERN` | 排除匹配的文件 |
| `--strip-components=N` | 解压时去掉前 N 层目录 |
| `-T FILE` | 从文件中读取要打包的文件列表 |
| `-P` | 不去除路径开头的 `/`（默认 tar 会去掉，起到安全保护作用） |
| `--no-same-owner` | 解压时不恢复属主（普通用户解压他人归档时有用） |
| `--wildcards` | 让 `--exclude`/`-T` 的模式按通配符匹配 |

#### `tar` 参数组合脑图

```mermaid
mindmap
  root((tar))
    主操作（互斥，只能选一个）
      -c 创建归档
      -x 解压
      -t 列出内容
      -r 末尾追加
      -u 更新较新的文件
      -d 比较差异
    压缩器（可选，决定是否压缩）
      -z gzip → .gz
      -j bzip2 → .bz2
      -J xz → .xz
      -Z compress → .Z
      --zstd → .zst
      -a 按后缀自动选
    通用修饰
      -v 显示过程
      -f 指定归档名（必需）
      -O 解到标准输出
      -C 解压到指定目录
      -p 保留权限
      -k 不覆盖已有文件
      -P 保留绝对路径
    路径控制
      --exclude 排除模式
      --strip-components 剥层级
      -T 从文件读列表
      --wildcards 启用通配
      --no-same-owner 不恢复属主
```

图解说明：

- `tar` 的参数只有四类：**主操作**（必须且只能一个）、**压缩器**（可选）、**通用修饰**（可选）、**路径控制**（按需）。
- 常用组合就是「一个主操作 + 一个压缩器 + `-f`」：`tar -czf`（创建 gzip 包）、`tar -xjf`（解 bzip2 包）、`tar -tzf`（查看 gzip 包内容）。
- 记不住参数时先想清楚两件事：**我要打包还是解包**（决定 `-c`/`-x`/`-t`），**数据要不要压缩**（决定要不要加 `-z`/`-j`/`-J`）。其余参数都是锦上添花。

#### 关于 `-f` 的位置

原文特别指出："-f: 使用档案名字，切记，这个参数是最后一个参数，后面只能接档案名。"

原因是 `-f` 是**带值参数**，它会消费紧随其后的那个参数作为归档文件名。所以：

```bash
tar -czf jpg.tar.gz *.jpg     # 正确：-f 后面紧跟 jpg.tar.gz
tar -cfz jpg.tar.gz *.jpg     # 错误：-f 把 "z" 当成了归档名
tar -c -z -f jpg.tar.gz *.jpg # 也正确：分开写更清晰
```

实际使用中，`-czf`、`-xzf`、`-xvf` 这种"粘连写法"最常见，因为短。**唯一需要记住的规则是 `-f` 后面必须紧跟归档文件名。**

```text
正确：-f 后面紧跟归档名
  tar -czf jpg.tar.gz *.jpg
        │└┬┘ └────┬────┘
        │ │       └── -f 消费了它：归档名 = jpg.tar.gz ✓
        │ └────────── 粘连的 -z（gzip）
        └──────────── 粘连的 -c（创建）

错误：-f 后面紧跟的是另一个选项
  tar -cfz jpg.tar.gz *.jpg
        │└┬┘└┬┘
        │ │  └── -f 消费了它：归档名 = "z" ✗
        │ └───── -c（创建）
        └─────── 结果：生成一个叫 z 的文件，jpg.tar.gz 被当成了要打包的源

更清晰的等价写法（分开写）
  tar -c -z -f jpg.tar.gz *.jpg
        └─ 每个带值选项后面跟自己的值，一目了然
```

图解说明：

- `-f` 是**带值选项**，它会「吃掉」紧随其后的那一个参数当作归档文件名 —— 这就是它必须放在参数串最后的原因。
- 粘连写法（`-czf`）里 `-f` 恰好在最后，所以正确；`-cfz` 里 `-f` 后面跟的是 `z`，tar 就会把 `z` 当成归档名。
- 出错时的典型症状是「生成了一个叫 `z` 的怪文件」或报 `tar: 归档文件名后缺少参数`，看到这类报错先检查 `-f` 的位置。

### 2.4 归档文件的"路径"规则

`tar` 打包时记录的路径是**相对路径**（如果你在目录里执行 `tar -cf a.tar *`）或**绝对路径去掉前导 `/`**（如果你写 `tar -cf a.tar /etc/nginx`）。默认去掉前导 `/` 是一种安全设计：避免解压时把归档里的 `/etc/passwd` 直接覆盖到系统的 `/etc/passwd`。

```text
打包时写的路径            归档里记录的路径         解压时的落点
────────────────────────────────────────────────────────────────────────
tar -cf a.tar *           ./a.jpg  ./dir/b.txt    当前目录（相对）
（在 /data 里执行）

tar -cf a.tar /etc/nginx  etc/nginx/nginx.conf    当前目录下的 etc/nginx/
                                                    ↑ 前导 / 被去掉
tar -cPf a.tar /etc/nginx /etc/nginx/nginx.conf   直接覆盖系统 /etc/nginx/  ⚠

安全设计：默认去掉前导 / ，防止归档里的绝对路径覆盖系统文件
```

图解说明：

- 归档里记录的是「路径字符串」，解压时按当前目录解析 —— 所以 `-C` 指向哪里，文件就落在哪里。
- 默认去掉前导 `/` 是 tar 的**安全默认**：一个来源不明的归档如果带绝对路径，以 root 解压就可能覆盖 `/etc/passwd`、cron 任务等系统文件。
- `-P`（保留绝对路径）会绕开这层保护，除非你完全清楚归档内容且确实需要还原到原位置，否则不要加。
- 另一层保护是 `--strip-components` 与解压到空目录：先用 `tar -tf` 看结构，再决定解到哪里。

## 三、详细用法

### 3.1 打包（创建归档）

原文给出的五个基础例子：

```bash
# tar -cf all.tar *.jpg
# 这条命令是将所有.jpg的文件打成一个名为all.tar的包。-c是表示产生新的包，-f指定包的文件名。

# tar -rf all.tar *.gif
# 这条命令是将所有.gif的文件增加到all.tar的包里面去。-r是表示增加文件的意思。

# tar -uf all.tar logo.gif
# 这条命令是更新原来tar包all.tar中logo.gif文件，-u是表示更新文件的意思。

# tar -tf all.tar
# 这条命令是列出all.tar包中所有文件，-t是列出文件的意思

# tar -xf all.tar
# 这条命令是解出all.tar包中所有文件，-x是解开的意思（原文写作"-t是解开的意思"，此处为笔误，解开应使用 -x）
```

关于 `-r` 和 `-u` 的补充说明：

- `-r`（append）只是把文件**追加到归档末尾**，不会检查归档里是否已有同名文件，所以重复执行会得到重复条目。
- `-u`（update）会检查归档中是否已有同名文件，仅当磁盘上的文件**比归档中的新**时才追加。需要注意，由于 tar 的结构特性，`-u` 实际上是"追加新版本"而非"原地替换"，旧版本仍在归档里。
- `-r` 和 `-u` **只能用于未压缩的 `.tar`**。压缩过的归档（`.tar.gz` 等）无法原地追加，必须先解压、修改、再重新打包。

**原文的压缩命令：**

```bash
tar -cvf jpg.tar *.jpg      //将目录里所有jpg文件打包成jpg.tar

tar -czf jpg.tar.gz *.jpg   //将目录里所有jpg文件打包成jpg.tar后，并且将其用gzip压缩，生成一个gzip压缩过的包，命名为jpg.tar.gz

tar -cjf jpg.tar.bz2 *.jpg  //将目录里所有jpg文件打包成jpg.tar后，并且将其用bzip2压缩，生成一个bzip2压缩过的包，命名为jpg.tar.bz2

tar -cZf jpg.tar.Z *.jpg    //将目录里所有jpg文件打包成jpg.tar后，并且用compress压缩，生成一个umcompress压缩过的包，命名为jpg.tar.Z

rar a jpg.rar *.jpg         //rar格式的压缩，需要先下载rar for linux

zip jpg.zip *.jpg           //zip格式的压缩，需要先下载zip for linux
```

对应关系一目了然：`c` 创建、`v` 显示过程、`f` 指定名字，`z`/`j`/`Z` 选择压缩器。

### 3.2 解压

**原文的解压命令：**

```bash
tar -xvf file.tar        //解压 tar包

tar -xzvf file.tar.gz    //解压tar.gz

tar -xjvf file.tar.bz2   //解压 tar.bz2

tar -xZvf file.tar.Z     //解压tar.Z

unrar e file.rar         //解压rar

unzip file.zip           //解压zip
```

补充：`.tar.xz` 用 `tar -xJvf file.tar.xz`。

`tar` 在解压时通常能**自动识别**压缩格式（GNU tar 会探测文件头），所以 `tar -xvf file.tar.gz` 往往也能成功。但显式写上 `-z`/`-j`/`-J` 更保险，也更容易让人看懂意图。

### 3.3 查看归档内容（不解压）

这是最容易被忽视、却最实用的操作 —— **先看再解**，避免把一堆文件解到当前目录弄乱环境：

```bash
# 列出内容
tar -tf archive.tar

# 列出内容并显示权限、大小、时间（等同于 ls -l 的效果）
tar -tvf archive.tar

# 只看前几行，快速了解目录结构
tar -tf archive.tar | head -20

# 统计文件数量
tar -tf archive.tar | wc -l

# 查找归档中是否包含某个文件
tar -tf archive.tar | grep nginx.conf
```

`tar -tvf` 的输出示例：

```text
-rw-r--r-- root/root      1024 2020-03-26 20:16 app/config.yml
drwxr-xr-x root/root         0 2020-03-26 20:16 app/logs/
-rwxr-xr-x root/root     51200 2020-03-26 20:16 app/bin/start.sh
```

解压前的标准动作：

```mermaid
flowchart TD
    A["拿到压缩包"] --> B["file xxx.tar.gz<br/>确认真实格式"]
    B --> C["tar -tf xxx.tar.gz | head -20<br/>看目录结构"]
    C --> D{"有统一顶层目录吗?"}
    D -->|"有，如 app/"| E["直接解压到目标目录<br/>tar -xzf xxx.tar.gz -C /opt"]
    D -->|"没有，文件散在根"| F["先建空目录隔离<br/>mkdir /tmp/x && tar -xzf ... -C /tmp/x"]
    D -->|"顶层是版本号目录"| G["用 --strip-components 剥掉<br/>tar -xzf xxx.tar.gz -C /opt --strip-components=1"]
    F --> H["确认内容无误"]
    H --> I["再移动到正式位置"]
    E --> J["tar -tvf 估算原始大小<br/>df -h 确认目标分区余量"]
    G --> J
    I --> J
    J --> K{"空间够吗?"}
    K -->|"够"| L["解压完成"]
    K -->|"不够"| M["先清理或换分区<br/>.tar.xz 解压后可能是压缩包的十倍以上"]
```

图解说明：

- 「先 `tar -tf` 看结构」是避免「文件散落一地」和「覆盖系统文件」最有效的习惯，成本只是一条命令。
- 三种结构对应三种处理：有顶层目录直接解；没顶层目录先解到空目录再挪；顶层是版本号目录用 `--strip-components` 剥掉。
- 别忘了估算空间：`.tar.xz` 压缩率高，解压后体积可能是压缩包的十倍以上，`/tmp` 或小分区很容易被撑爆。

### 3.4 解压到指定目录

```bash
# 解压到 /tmp（目录必须已存在）
tar -xvf archive.tar -C /tmp

# 目录不存在时先创建
mkdir -p /tmp/out && tar -xvf archive.tar -C /tmp/out
```

`-C` 的位置放在 `-f` 及其值之后即可（因为 `-C` 也要消费一个参数）。

### 3.5 只解压部分文件

```bash
# 只解压某个文件（路径需与归档内记录的路径一致）
tar -xvf archive.tar app/config.yml

# 解压某个目录
tar -xvf archive.tar app/logs/

# 通配符匹配（注意加 --wildcards，行为以具体 tar 版本为准）
tar -xvf archive.tar --wildcards 'app/*.yml'
```

### 3.6 打包时排除文件

```bash
# 排除某个目录
tar -czf app.tar.gz --exclude='app/logs' app/

# 排除多种模式
tar -czf app.tar.gz --exclude='*.log' --exclude='node_modules' app/

# 排除版本控制目录（常见实践）
tar -czf src.tar.gz --exclude='.git' --exclude='.svn' src/
```

`--exclude` 必须写在**源路径之前**，否则不生效，这是常见踩坑点。

### 3.7 剥离目录层级

下载的源码包常带一层 `package-1.0.0/` 目录。如果想直接得到里面的内容：

```bash
# 去掉前 1 层目录
tar -xzf package-1.0.0.tar.gz --strip-components=1

# 去掉前 2 层目录
tar -xzf package.tar.gz --strip-components=2
```

配合 `-C` 使用更安全：

```bash
mkdir -p /opt/app
tar -xzf package-1.0.0.tar.gz -C /opt/app --strip-components=1
```

### 3.8 gzip / bzip2 / xz 单独使用

`tar` 之外，这三个压缩器也可以直接作用于单个文件（它们默认**原地替换**：压缩后生成 `.gz` 并删除原文件）：

```bash
# gzip
gzip file1            # 生成 file1.gz，删除 file1
gzip -9 file1         # 最高压缩级别（1~9，默认 6）
gzip -d file1.gz      # 解压，等同 gunzip file1.gz
gzip -k file1         # 保留原文件（-k = keep）
gzip -l file1.gz      # 查看压缩前后的尺寸与压缩率
gzip -c file1 > file1.gz   # 输出到标准输出，不删原文件

# bzip2
bzip2 file1           # 生成 file1.bz2
bzip2 -d file1.bz2    # 解压，等同 bunzip2 file1.bz2
bzip2 -k file1        # 保留原文件

# xz
xz file1              # 生成 file1.xz
xz -d file1.xz        # 解压
xz -k file1           # 保留原文件
```

查看压缩文件内容而不解压：

```bash
zcat  file1.gz        # 等同 gunzip -c
zless file1.gz        # 分页查看
bzcat file1.bz2
xzcat file1.xz
zgrep 'error' app.log.gz   # 直接在压缩文件里 grep
```

```text
gzip/bzip2/xz 的「原地替换」行为（最容易踩的坑）

  gzip file1            →  file1.gz  ✓   file1  ✗ 被删除
  gzip -k file1         →  file1.gz  ✓   file1  ✓ 保留（-k = keep）
  gzip -c file1 > f.gz  →  f.gz      ✓   file1  ✓ 保留（走标准输出）

  gzip -d file1.gz      →  file1     ✓   file1.gz ✗ 被删除

对比 tar（不删源文件）：
  tar -czf a.tar.gz dir/   →  a.tar.gz ✓   dir/  ✓ 保留
  tar -xzf a.tar.gz       →  解出文件 ✓   a.tar.gz ✓ 保留

查看而不解压（读管道，不落盘）：
  zcat / bzcat / xzcat   →  内容走标准输出，原压缩包不动
  zless                  →  分页查看压缩包
  zgrep                  →  直接在压缩文件里 grep
```

图解说明：

- `gzip`/`bzip2`/`xz` 默认**原地替换**：压缩后删原文件、解压后删压缩包，这是它们的传统行为，不是 bug。
- 想保留原文件有两条路：`-k`（keep）或 `-c` 重定向到新文件；`tar` 则从不删源文件，两者行为不同要分清。
- 只想看内容时用 `zcat`/`zless`/`zgrep` 这一族「z 前缀」命令，它们把压缩包当普通文件读，磁盘上什么都不产生。

### 3.9 zip / unzip

`zip` 是 Windows 生态的事实标准，Linux 上需要单独安装（RHEL 系 `yum install zip unzip`，Debian 系 `apt-get install zip unzip`）。

```bash
# 压缩
zip jpg.zip *.jpg              # 压缩当前目录下所有 jpg
zip -r app.zip app/            # -r 递归压缩目录（不加 -r 只会得到空目录条目）
zip -r app.zip file1 file2 dir1   # 多个文件与目录
zip -9 app.zip bigfile         # 指定压缩级别 1~9
zip -q app.zip *.jpg           # -q 安静模式，不输出过程
zip -e secret.zip file1        # -e 交互式设置密码

# 解压
unzip file.zip                 # 解压到当前目录
unzip file.zip -d /tmp/out     # 解压到指定目录
unzip -l file.zip              # 列出内容（不解压）
unzip -v file.zip              # 列出内容（含更详细信息）
unzip -o file.zip              # 覆盖已存在文件，不提示
unzip -n file.zip              # 不覆盖已存在文件
unzip file.zip 'app/*.yml'     # 只解压匹配的文件
unzip -t file.zip              # 测试压缩包完整性
```

**重要区别**：`zip -r` 是必须的（否则目录内容不会被收录）；而 `tar` 天然递归处理目录。

### 3.10 rar / unrar

`rar` 是专有格式，Linux 上需要安装（RHEL 系需启用 EPEL 或使用官方源，Debian 系可用 `unrar` 包，**具体包名与可用性以发行版为准**）。

```bash
# 压缩
rar a jpg.rar *.jpg
rar a app.rar file1 file2 dir1
rar a -r app.rar app/           # -r 递归

# 解压
unrar e file.rar                # 解压所有文件到当前目录（丢弃目录结构）
unrar x file.rar                # 保留完整目录结构
unrar l file.rar                # 列出内容
unrar t file.rar                # 测试完整性
```

**`e` 与 `x` 的区别**：
- `unrar e`（Extract without path）把压缩包里的所有文件**平铺**到当前目录，目录结构被丢弃 —— 多个目录里有同名文件时会互相覆盖。
- `unrar x`（Extract with full path）**保留**原始目录结构。日常使用更推荐 `x`。

原文写的是 `unrar e file.rar`，功能上能解压，但如果有目录结构建议改用 `x`。

### 3.11 其他相关工具

```bash
# 查看文件类型（不确定格式时最有用）
file archive.tar.gz
# 输出示例：gzip compressed data, was "archive.tar", last modified: ...

# 7z（需要 p7zip 包）
7z a app.7z app/
7z x app.7z
7z l app.7z

# zstd（需要 zstd 包，较新系统）
zstd file1
zstd -d file1.zst
tar --zstd -cf app.tar.zst app/
tar --zstd -xf app.tar.zst
```

## 四、典型示例

### 示例 1：完整备份一个应用目录并排除日志

```bash
# 1. 先看看目录大小，决定是否值得压缩
du -sh /opt/app
# 输出示例：1.2G	/opt/app

# 2. 打包并用 gzip 压缩，排除日志和缓存
tar -czvf app-20200326.tar.gz \
    --exclude='app/logs' \
    --exclude='app/cache' \
    -C /opt app

# -C /opt app 的含义：先切换到 /opt，再打包其中的 app 目录，
# 这样归档内记录的是相对路径 "app/..."，解压时不会污染根目录

# 3. 验证归档内容
tar -tvf app-20200326.tar.gz | head -10
# 输出示例：
# drwxr-xr-x root/root 0 2020-03-26 20:16 app/
# -rw-r--r-- root/root 1024 2020-03-26 20:16 app/config.yml
# ...

# 4. 确认大小
ls -lh app-20200326.tar.gz
# 输出示例：-rw-r--r-- 1 root root 180M Mar 26 20:20 app-20200326.tar.gz
```

### 示例 2：解压到指定位置并剥离顶层目录

```bash
# 1. 先看归档结构，确认顶层目录名
tar -tf node-v10.13.0-linux-x64.tar.xz | head -3
# 输出示例：
# node-v10.13.0-linux-x64/
# node-v10.13.0-linux-x64/bin/
# node-v10.13.0-linux-x64/bin/node

# 2. 创建目标目录
mkdir -p /usr/local/nodejs

# 3. 解压并去掉顶层目录
tar -xJvf node-v10.13.0-linux-x64.tar.xz \
    -C /usr/local/nodejs --strip-components=1

# 4. 检查结果
ls /usr/local/nodejs
# 输出：bin  include  lib  share
```

### 示例 3：不落地解压，直接用管道处理

`tar -O` 把文件内容写到标准输出，配合管道可以"不解压就使用"：

```bash
# 直接查看归档中某个配置文件的内容
tar -xOf app.tar.gz app/config.yml

# 把它交给 less 分页查看
tar -xOf app.tar.gz app/config.yml | less

# 归档中某个日志里有多少行 ERROR
tar -xOf app.tar.gz app/logs/app.log | grep -c ERROR

# 把归档里的脚本直接交给 bash 执行（谨慎！）
tar -xOf app.tar.gz install.sh | bash
```

```text
不解压落盘的数据流（tar -O 的价值）

  app.tar.gz
      │
      │ tar -xOf app.tar.gz app/config.yml
      ▼
  ┌──────────┐   只读一个成员   ┌────────────┐
  │ tar 进程 │ ───────────────▶ │ stdout 管道 │  （磁盘上没有产生任何文件）
  └──────────┘                  └─────┬──────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
                 less 分页        grep -c ERROR     bash 直接执行
              （人工查看）        （统计行数）      （谨慎！）

对比落盘解压：
  tar -xzf app.tar.gz  →  磁盘写入 app/config.yml（占空间、留垃圾、可能覆盖同名文件）
```

图解说明：

- `-O` 把成员内容写到**标准输出**而不是磁盘，配合管道就能「不解压就使用」归档里的文件。
- 典型用途有三个：只看某个配置文件（`less`）、统计压缩日志里的错误数（`grep -c`）、不落地直接执行安装脚本。
- 最后一种（`tar -xOf ... | bash`）等于**盲执行来源不明的代码**，只对可信来源使用；下载的第三方包应先 `tar -tf` 看内容再决定。
- 管道处理的额外好处是**不占磁盘空间**，在 `/tmp` 很小的容器或小分区上尤其有用。

### 示例 4：跨网络传输压缩包（配合 ssh）

```bash
# 本地打包后直接通过 ssh 传到远端并解压
tar -czf - app/ | ssh user@server 'tar -xzf - -C /opt/'

# 反向：把远端目录拉回本地
ssh user@server 'tar -czf - -C /opt app' | tar -xzf - -C /tmp/backup

# 只传输差异文件（配合 find 的 -newer）
find app/ -newer app.tar.gz -type f -print0 | \
    tar -czf update.tar.gz --null -T -
```

```mermaid
sequenceDiagram
    participant L as 本地 tar
    participant S as SSH 通道
    participant R as 远端 tar
    Note over L,R: 推送：本地打包 → 远端解压（全程无中间文件）
    L->>L: tar -czf - app/  （- 表示写标准输出）
    L->>S: 压缩后的字节流
    S->>R: ssh user@server 传输
    R->>R: tar -xzf - -C /opt/  （- 表示读标准输入）
    Note over L,R: 拉取：远端打包 → 本地解压，方向相反
    R->>S: ssh 'tar -czf - -C /opt app'
    S->>L: 压缩后的字节流
    L->>L: tar -xzf - -C /tmp/backup
    Note over L,R: 优势：不落中间文件、一次 SSH 连接、传输量已压缩
```

图解说明：

- 关键约定是 `-f -`：**归档名写成单个减号，表示用标准输出/标准输入**而不是磁盘文件。
- 整条链路只走一次 SSH 连接，压缩在发送端完成、传输的是压缩后的字节流，比「先打包成文件再 scp」少一次磁盘写入和一次完整传输。
- 常用场景是「本地目录整体迁移到新服务器」和「把远端目录拉回来做备份」，配合 `find -newer` 还能只传增量。

### 示例 5：处理中文文件名乱码

从 Windows 传过来的 zip 常有编码问题（GBK vs UTF-8）：

```bash
# 查看 zip 内部文件名的编码线索
unzip -l file.zip

# 用指定编码解压（较新版本的 unzip 提供 -O 选项，**以具体版本为准**）
unzip -O GBK file.zip

# 或者用 7z（配合 convmv 转换文件名）
7z x file.zip
convmv -f GBK -t UTF-8 -r --notest .
```

如果 `unzip -O` 不可用，可以先用 `unar`（The Unarchiver 的命令行版）解压，它对编码的自动识别更好。

### 示例 6：校验压缩包完整性

```bash
# gzip 自带的校验
gzip -t file.gz && echo "OK" || echo "损坏"

# zip
unzip -t file.zip

# rar
unrar t file.rar

# 对归档本身做哈希校验（传输前后比对）
sha256sum app.tar.gz
```

### 示例 7：把一个大文件拆分传输

```bash
# 用 split 拆成 100M 的分片
split -b 100M app.tar.gz app.tar.gz.part_

# 传输后合并
cat app.tar.gz.part_* > app.tar.gz

# 校验
sha256sum app.tar.gz
```

## 五、常见问题与注意事项

1. **`tar: 归档文件名后缺少参数` / `tar: Cowardly refusing to create an empty archive`**
   多数是 `-f` 后面没跟文件名，或者归档名被 shell 通配符展开吃掉了。检查顺序：`-f` 之后必须紧跟归档名。

2. **`tar: 从成员名中删除了开头的"/"`**
   这是**提示而非错误**。tar 默认去掉绝对路径的前导 `/`，防止解压时覆盖系统文件。确实需要保留时加 `-P`，但要非常小心。

3. **解压后文件散落一地**
   归档里没有统一顶层目录。解压前先 `tar -tf` 看结构；不确定时一律 `mkdir /tmp/x && tar -xf a.tar -C /tmp/x`，确认无误再移动。

4. **覆盖系统文件**
   以 root 身份解压来源不明的归档有风险（可能含 `/etc/passwd`、cron 任务等路径）。建议：先 `tar -tf` 检查；使用 `--no-same-owner`；解压到空目录。

5. **权限丢失 / 属主不对**
   普通用户解压别人做的归档时，文件属主会变成自己（这是 tar 的默认安全行为）；root 解压时会尝试恢复原属主。`--no-same-owner` 可强制不恢复，`-p` 用于保留权限位。**注意**：脚本的可执行位如果丢失，需要 `chmod +x` 补回来。

6. **`--exclude` 不生效**
   `--exclude` 必须写在**源路径之前**；另外模式匹配的是归档内的相对路径，比如归档内是 `app/logs`，那么 `--exclude='logs'` 不会匹配，需要写 `--exclude='app/logs'` 或 `--exclude='*/logs'`。

7. **gzip 把原文件删了**
   `gzip file` 默认删除原文件。保留用 `-k`；或者用 `gzip -c file > file.gz`。

8. **`tar -xvf` 能解 `.tar.gz` 吗**
   GNU tar 通常能自动识别压缩格式，所以可以。但**不要依赖这个特性**：在脚本里显式写 `-z`/`-j`/`-J` 更可靠，不同 tar 实现（busybox tar 等）行为可能有差异。

9. **`zip` 压缩目录后只有目录没有文件**
   忘了加 `-r`。`zip` 不像 `tar` 那样默认递归。

10. **`unrar e` 把目录结构丢了**
    `e` 是"平铺解压"，要保留结构用 `unrar x`。

11. **磁盘空间不足**
    解压前用 `tar -tvf` 估算原始大小，用 `df -h` 看目标分区余量。`.tar.xz` 压缩率高，解压后体积可能是压缩包的十倍以上。

12. **bzip2 / xz 内存占用高**
    大文件用 `xz -9` 可能消耗数百 MB 甚至更多内存；低内存机器或容器内请留意 OOM。可以通过 `-T 0` 使用多线程（xz 支持），或降低压缩级别。

13. **压缩级别不是越高越好**
    `-9` 换来的是更长的耗时和更高的内存，换取的多是百分之几的体积。日常 `-6`（默认）已足够；长期归档或带宽受限场景才值得上 `-9`。

14. **文件名编码问题**
    Linux 普遍用 UTF-8，Windows 中文常为 GBK。跨系统传输时出现乱码，用 `unzip -O`、`convmv`、`unar` 等处理。

15. **不要用文件扩展名判断格式**
    有些文件扩展名与实际格式不符（如 `.tar.gz` 其实是 `.tgz`、下载工具改名等）。不确定时用 `file <文件名>` 判断真实类型。

16. **命令行里 `//` 是注释的误解**
    原文写作 `tar -cvf jpg.tar *.jpg //将目录里所有jpg文件打包成jpg.tar`，其中 `//` 是原笔记用来加注释的写法，**不是 shell 语法**。在 bash 中注释应使用 `#`。笔记里保留原写法以忠实于原文，实际书写脚本时请用 `#`。

## 六、小结

- **打包 ≠ 压缩**：`tar` 只负责打包，压缩由 `gzip`/`bzip2`/`xz` 完成，所以才有 `.tar.gz`、`.tar.bz2`、`.tar.xz`、`.tar.Z` 这一系列组合后缀。
- **`tar` 的参数分两类**：五个互斥的主操作 `-c`（创建）、`-x`（解压）、`-t`（查看）、`-r`（追加）、`-u`（更新）；以及可选的修饰参数 `-z`/`-j`/`-J`/`-Z`（压缩器）、`-v`（显示过程）、`-O`（解到标准输出）、`-f`（归档名，必需且必须紧跟文件名）。
- **原文的速查表**：

  | 后缀 | 解压命令 |
  | --- | --- |
  | `*.tar` | `tar -xvf` |
  | `*.gz` | `gzip -d` 或 `gunzip` |
  | `*.tar.gz` / `*.tgz` | `tar -xzf` |
  | `*.bz2` | `bzip2 -d` 或 `bunzip2` |
  | `*.tar.bz2` | `tar -xjf` |
  | `*.Z` | `uncompress` |
  | `*.tar.Z` | `tar -xZf` |
  | `*.rar` | `unrar e`（保留目录结构用 `unrar x`） |
  | `*.zip` | `unzip` |

- **解压前先 `tar -tf` / `unzip -l` 看结构**，这是避免"文件散落一地"和"覆盖系统文件"最有效的习惯。
- 常用进阶参数：`-C` 指定目录、`--exclude` 排除、`--strip-components` 剥离层级、`-O` 管道处理。
- 压缩器选择：通用选 gzip，体积优先选 xz，速度优先选 zstd；`bzip2` 和 `compress` 更多是历史兼容需求。
- 遇到格式不确定用 `file` 判断；遇到中文乱码考虑编码转换；`zip` 记得加 `-r`，`unrar` 记得区分 `e` 与 `x`。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
