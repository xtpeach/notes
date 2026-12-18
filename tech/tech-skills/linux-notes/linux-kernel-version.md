---
title: Linux内核版本
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux内核版本

Linux内核版本

> **一句话**：内核版本号只是「一个数字标签」，真正决定能力的是发行版 backport 了什么补丁；判断特性能否用，查 `config` 和运行时接口，别只看 `uname -r`。

linux内核大致分为以下几个阶段：

2.6.0之前版本：

2.6.x版本：2.6 时代跨度非常大，从2.6.0 (2003年12月发布[36]) 到 2.6.39(2011年5月发布), 跨越了 40 个大版本；

3.x.y：3.0(原计划的 2.6.40, 2011年7月发布) 到 3.19（2015年2月发布）

4.x.y：4.0（2015年4月发布）到4.2（2015年8月底发布）

5.x.y：

截止到2021年，很多线上系统仍然使用2.6.x的内核。Linux2.6版本内核发布，与2.4内核版本相比，它在很多方面进行了改进，如支持多处理器配置和64位计算，它还支持实现高效率线和处理的本机POSIX 线程库(NPTL)。实际上，性能、安全性和驱动程序的改进是整个2.6.x 内核的关键。

## 一、背景：什么是内核，为什么版本号重要

**Linux 内核（kernel）** 是操作系统的核心组件，它直接管理硬件并向上层提供抽象：

- **进程调度**：决定哪个任务占用 CPU、占用多久。
- **内存管理**：虚拟内存、页表、OOM 回收。
- **文件系统**：VFS 层与 ext4、xfs、btrfs 等具体实现。
- **设备驱动**：网卡、磁盘、显卡、USB 等。
- **网络协议栈**：TCP/IP、netfilter/iptables、路由。
- **系统调用接口**：用户态程序（glibc、shell、你的应用）通过 syscall 与内核交互。

**发行版（distribution）** = 内核 + 用户态工具（GNU 工具链、shell、包管理器、init 系统）+ 桌面/服务软件。所以 CentOS、Ubuntu、Debian、Arch 可能跑着同一个内核版本，但用户态完全不同。

理解内核版本号的意义在于：

1. **功能可用性**：容器（cgroups、namespaces）、eBPF、io_uring、cgroup v2、WireGuard 等能力都在特定内核版本之后才有。
2. **稳定性与安全性**：内核漏洞（CVE）通过补丁修复，旧版本停止维护后不再有安全更新。
3. **兼容性**：新内核可能移除老接口、改变默认行为（例如 `cgroup v1` 逐步弃用），也可能对老硬件不再支持。
4. **性能**：调度器、内存回收、网络栈的改进往往随版本演进。

排查问题时"内核版本是多少"几乎总是第一个要确认的信息。

### 1.1 内核与发行版的关系

```mermaid
flowchart TD
    HW[硬件<br/>CPU / 内存 / 磁盘 / 网卡] --> K
    subgraph K["内核（kernel）—— 唯一直接碰硬件的一层"]
        K1[进程调度]
        K2[内存管理]
        K3[文件系统 VFS]
        K4[设备驱动]
        K5[网络协议栈]
        K6[系统调用 syscall]
    end
    K --> U["用户态 —— 发行版自带的部分"]
    U --> U1[GNU 工具链 / shell]
    U --> U2[包管理器 rpm/dpkg]
    U --> U3[init 系统 systemd]
    U --> U4[桌面 / 服务软件]
    U --> APP[你的应用]
    D1[CentOS 7] -->|默认内核 3.10| K
    D2[Ubuntu 22.04] -->|默认内核 5.15| K
    D3[Debian 12] -->|默认内核 6.1| K
```

图解说明：

- 内核是「唯一直接碰硬件」的一层，六大职责（调度、内存、文件系统、驱动、网络、syscall）都在这一层完成。
- 发行版 = 内核 + 用户态工具。CentOS、Ubuntu、Debian 的差别几乎全在用户态，内核可能是同一套代码的不同版本。
- 容器与虚拟机最大的区别也在这里：容器**共用宿主机内核**，虚拟机有独立内核 —— 所以容器里 `uname -r` 看到的永远是宿主机版本。

## 二、核心概念

### 2.1 版本号的结构

主线内核（mainline）的版本号形如 `主版本.次版本.修订号`，例如 `5.10.0`、`4.19.268`：

| 位置 | 名称 | 变化频率 | 含义 |
| --- | --- | --- | --- |
| 第一位 | 主版本（major） | 很低 | 重大里程碑变更；3.0、4.0、5.0、6.0 本身并没有颠覆性变化，主要用于版本号溢出时的进位 |
| 第二位 | 次版本（minor） | 约 9~10 周一个新版本 | 承载新特性与驱动更新 |
| 第三位 | 修订号（patch） | 随时 | 只包含 bug 修复与安全补丁，不引入新特性 |

Linux 采用**滚动发布**模式：大约每 9~10 周发布一个新的次版本，发布后进入"稳定期"，由稳定版维护者继续打补丁。

发行版会在主线版本号后追加自己的后缀，例如：

- `3.10.0-1160.el7.x86_64` —— CentOS/RHEL 7，`el7` 表示 Enterprise Linux 7。
- `5.15.0-91-generic` —— Ubuntu。
- `5.10.0-28-amd64` —— Debian。

因此**版本号相同不代表内核完全相同**，发行版会回移（backport）补丁和特性。

#### 版本号拆解示意

```text
主线版本号（kernel.org 发布）
  5 . 10 . 0
  │    │    └── patch 修订号：只含 bug 修复与安全补丁，随时递增
  │    └─────── minor 次版本：约 9~10 周一个，承载新特性与驱动
  └──────────── major 主版本：里程碑式进位（3.0 / 4.0 / 5.0 / 6.0 都不是架构重写）

发行版版本号（在主线后面追加后缀）
  3 . 10 . 0 - 1160 . el7 . x86_64
  │    │    │   │      │      └── 架构
  │    │    │   │      └───────── 发行版代号：el7 = Enterprise Linux 7
  │    │    │   └──────────────── 构建号：发行版自己打的补丁批次
  │    │    └──────────────────── 主线修订号
  │    └───────────────────────── 主线次版本（RHEL 7 长期停在 3.10）
  └────────────────────────────── 主线主版本

  5 . 15 . 0 - 91 - generic        ← Ubuntu 风格
  5 . 10 . 0 - 28 - amd64          ← Debian 风格
```

图解说明：

- 前三段是**主线版本号**，全球所有 Linux 共用同一套编号规则；`-` 之后的部分是**发行版自己加的**，各家格式不统一。
- `el7`、`generic`、`amd64` 这类后缀一眼就能认出发行版血统，是排查问题时判断「这个内核被谁改过」的第一条线索。
- 构建号（如 `1160`）在发行版里比 patch 号更能反映新旧：同一 `3.10.0` 下 `1160` 与 `1160.119.1` 相差的可能是几十个安全补丁。

#### 主线与发行版的分叉

```mermaid
flowchart LR
    M["主线 mainline<br/>5.10 发布"] --> S["稳定版维护者<br/>打补丁 → 5.10.1 … 5.10.200"]
    M --> R1["RHEL 系<br/>backport 到 4.18.0-xxx.el8"]
    M --> R2["Debian 系<br/>backport 到 5.10.0-xx-amd64"]
    M --> R3["Ubuntu<br/>5.15.0-xx-generic"]
    S -.只修 bug 不加新特性.-> R1
    S -.只修 bug 不加新特性.-> R2
    S -.只修 bug 不加新特性.-> R3
    R1 --> X["同一版本号<br/>能力可能完全不同"]
    R2 --> X
    R3 --> X
```

图解说明：

- 主线发布后分叉成两条路：一条由稳定版维护者继续打补丁（只修 bug），一条由各发行版把补丁 **backport** 到自己的内核上。
- 这就是「版本号相同 ≠ 内核相同」的机制根源：RHEL 7 的 3.10 内核里可能已经有主线 4.x 才有的某些特性与修复。
- 也解释了「为什么 2.6.32 的 RHEL 6 至今还在跑」—— 它靠的不是主线维护，而是发行版厂商自己持续 backport。

### 2.2 版本号规则的演变

这是原文重点描述的内容，可以分四个阶段理解。

#### 阶段一：2.6.0 之前 —— "奇偶规则"

早期内核采用一种"奇偶"约定：

- **偶数次版本**（如 1.2、2.0、2.2、2.4）是**稳定版**，用于生产。
- **奇数次版本**（如 1.3、2.1、2.3、2.5）是**开发版**，用于试验新特性。

稳定版在发布后只接受补丁；开发版不断合入新功能，直到足够成熟才"转正"为下一个偶数版本。这套规则在 2.6 之后被放弃。

#### 阶段二：2.6.x —— 单一主线，长达近八年

原文："2.6.x版本：2.6 时代跨度非常大，从2.6.0 (2003年12月发布) 到 2.6.39(2011年5月发布), 跨越了 40 个大版本"

- 2.6.0 于 2003 年 12 月发布。
- 2.6.39 于 2011 年 5 月发布。
- 期间跨越 40 个次版本，是 Linux 历史上持续时间最长的一个主系列。

2.6 时代放弃了奇偶规则，改成**单一主线 + 发布候选（-rc）**模式：所有新特性先进入主线，发布前经过 `-rc1`、`-rc2`……`-rc7`/`-rc8` 几个候选版本，最终转正。这套流程一直沿用至今。

原文也对 2.6 的意义做了总结：

> Linux2.6版本内核发布，与2.4内核版本相比，它在很多方面进行了改进，如支持多处理器配置和64位计算，它还支持实现高效率线和处理的本机POSIX 线程库(NPTL)。实际上，性能、安全性和驱动程序的改进是整个2.6.x 内核的关键。

拆开看：

- **多处理器（SMP）**：更完善的 SMP 支持与更细粒度的锁，使多核扩展能力大幅提升。
- **64 位计算**：x86-64 支持成熟，服务器从 32 位走向 64 位。
- **NPTL（Native POSIX Thread Library，本机 POSIX 线程库）**：由 Ulrich Drepper 主导开发，取代了旧的 LinuxThreads。NPTL 用内核级线程（1:1 模型）实现 POSIX 线程，线程创建更快、信号处理更符合标准、`getpid()` 等系统调用在多线程下语义正确。glibc 从 2.3.x 开始默认使用 NPTL。
- **调度器改进**：2.6 引入了 `O(1)` 调度器，后来又在 2.6.23 换成了 **CFS（Completely Fair Scheduler，完全公平调度器）**，这是当时最重要的调度器改动之一。
- **驱动与文件系统**：大量新驱动、SATA/USB 2.0 支持、ext3 的稳定与 ext4 的引入。

#### 阶段三：3.x.y 与 4.x.y —— 版本号"进位"

原文：

> 3.x.y：3.0(原计划的 2.6.40, 2011年7月发布) 到 3.19（2015年2月发布）
> 4.x.y：4.0（2015年4月发布）到4.2（2015年8月底发布）

- 由于 2.6 系列的次版本号已经排到 39，继续累加会让版本号变得冗长，Linus Torvalds 决定把 **2.6.40 改名为 3.0**，于 2011 年 7 月发布。这次改名**不意味着架构级变更**，只是版本号规则的调整。
- 3.x 系列持续到 **3.19（2015 年 2 月发布）**，共 20 个次版本。
- **4.0 于 2015 年 4 月发布**。这次进位同样不是技术上的"大版本"，Linus 的理由是次版本号"手指头数不过来了"。
- 4.2 于 2015 年 8 月底发布。

从 3.0 开始，版本号基本变成 `x.y.z`，`y` 每 9~10 周递增一次。

#### 阶段四：5.x.y 与 6.x.y

原文只写了"5.x.y："，在此补充（**具体发布日期以 kernel.org 为准**）：

- **5.0 于 2019 年 3 月发布**，之后一路迭代到 5.19（2022 年 7 月）。
- **6.0 于 2022 年 10 月发布**，至今仍在持续演进。

同样，5.0 和 6.0 都不是"架构重写"，而是为了让版本号保持可读性。真正值得关注的是每个次版本带来的具体特性。

#### 版本号规则演变全景

```mermaid
flowchart TD
    A["0.01 / 1.0 / 2.0 / 2.4<br/>奇偶规则时代"] --> A1["偶数次版本 = 稳定版<br/>奇数次版本 = 开发版"]
    A1 --> B["2.6.0 (2003-12)<br/>放弃奇偶规则"]
    B --> B1["单一主线 + -rc 候选<br/>2.6.0 → 2.6.39 共 40 个次版本"]
    B1 --> C["3.0 (2011-07)<br/>原计划的 2.6.40，只是进位"]
    C --> C1["3.x → 3.19 (2015-02)"]
    C1 --> D["4.0 (2015-04)<br/>次版本号数不过来了"]
    D --> D1["4.x 持续演进"]
    D1 --> E["5.0 (2019-03)"]
    E --> F["6.0 (2022-10)"]
    F --> G["至今：x.y.z 规则<br/>约 9~10 周一个次版本"]
    G --> H["-rc1 … -rc7/rc8 → 正式版<br/>发布后进入稳定期打补丁"]
```

图解说明：

- 整条时间线上只有**一次真正的规则变革**：2.6.0 放弃了「奇偶规则」，改成「单一主线 + `-rc` 候选」，这套流程一直用到现在。
- 3.0、4.0、5.0、6.0 四个「整版本」都是**版本号进位**，不是架构重写 —— 别被主版本号误导。
- `-rc` 流程是理解内核质量的关键：新特性先进主线，经过若干轮 `-rc` 打磨后才转正，转正后只接受 bug 修复。

#### 发布节奏

```mermaid
sequenceDiagram
    participant L as Linus 主线树
    participant M as 维护者/子系统
    participant S as 稳定版维护者
    participant D as 发行版
    Note over L,M: 合并窗口（约 2 周）
    M->>L: 合入新特性与驱动
    L->>L: 发布 -rc1
    L->>L: -rc2 … -rc7/rc8（只修 bug）
    L->>S: 正式版 x.y 发布
    Note over S,D: 稳定期
    S->>S: x.y.1、x.y.2 … 只含 bug/安全修复
    S->>D: 发行版挑选并 backport
    D->>D: 追加发行版后缀（如 el7 / generic）
```

图解说明：

- 一个次版本的生命周期分三段：**合并窗口**（收新特性）→ **-rc 阶段**（只修 bug）→ **稳定期**（发布后继续打补丁）。
- 发行版拿到的是一个「主线版本号 + 自己补丁批次」的组合，所以同一 `5.10` 在不同发行版上行为可能不同。
- 生产环境选版本时看的不是「新不新」，而是「是不是 LTS、发行版还维不维护」。

### 2.3 版本时间线速览

| 版本 | 大致发布时间 | 说明 |
| --- | --- | --- |
| 0.01 | 1991 年 9 月 | Linus Torvalds 发布的第一个版本 |
| 1.0 | 1994 年 3 月 | 第一个正式版 |
| 2.0 | 1996 年 6 月 | 引入 SMP 支持 |
| 2.4 | 2001 年 1 月 | 长期稳定版本 |
| 2.6.0 | 2003 年 12 月 | 引入 NPTL 时代的关键改进，版本号规则变更 |
| 2.6.32 | 2009 年 12 月 | 知名 LTS，RHEL 6 / CentOS 6 基础 |
| 2.6.39 | 2011 年 5 月 | 2.6 系列最后一个次版本 |
| 3.0 | 2011 年 7 月 | 原计划的 2.6.40 |
| 3.10 | 2013 年 6 月 | LTS，RHEL 7 / CentOS 7 基础 |
| 3.19 | 2015 年 2 月 | 3.x 系列最后一个次版本 |
| 4.0 | 2015 年 4 月 | 版本号再次进位 |
| 4.4 | 2016 年 1 月 | LTS，Ubuntu 16.04 基础 |
| 4.9 | 2016 年 12 月 | LTS |
| 4.14 | 2017 年 11 月 | LTS |
| 4.15 | 2018 年 1 月 | 首个带 Meltdown/Spectre 修复的版本 |
| 4.19 | 2018 年 10 月 | LTS，Debian 10 基础 |
| 5.0 | 2019 年 3 月 | |
| 5.4 | 2019 年 11 月 | LTS，Ubuntu 20.04 基础 |
| 5.10 | 2020 年 12 月 | LTS，Debian 11 基础 |
| 5.15 | 2021 年 10 月 | LTS，Ubuntu 22.04 基础 |
| 6.1 | 2022 年 12 月 | LTS，Debian 12 基础 |
| 6.6 | 2023 年 10 月 | LTS |
| 6.12 | 2024 年 11 月 | LTS |

> 说明：LTS（Long Term Support，长期支持）版本由 kernel.org 指定并延长维护周期，通常 2 年左右（部分更久）。具体支持截止时间随项目安排变化，**以 kernel.org 的发布页与各发行版公告为准**。

### 2.4 为什么 2.6.x 至今没有完全消失

原文："截止到2021年，很多线上系统仍然使用2.6.x的内核。"

这是真实存在的现象，主要原因：

- **RHEL 6 / CentOS 6** 基于 2.6.32，生命周期很长（RHEL 6 支持到 2020 年 11 月，扩展支持更久），大量遗留系统跑在上面。
- **应用兼容性**：一些老旧中间件、驱动（尤其是商业闭源驱动）、内核模块只在 2.6 系列上验证过。
- **"版本号低 ≠ 功能旧"**：RHEL/CentOS 会把新特性与安全补丁 **backport** 到 2.6.32 内核上，所以 RHEL 6 的 2.6.32 与主线 2.6.32 差别很大。这也是**判断内核能力时不能只看版本号**的根本原因。
- **变更风险与验证成本**：升级内核需要重新验证整套业务，收益不明确时运维往往选择不动。

需要注意的是，2.6.x 系列主线早已停止维护（2.6.39 之后没有 2.6.40，只有 3.0）。继续使用 2.6 内核的发行版，其安全补丁完全依赖发行版厂商自行 backport。

### 2.5 内核版本与容器

容器（Docker、Kubernetes）**与宿主机共享同一个内核**。这意味着：

- 容器内的 `uname -r` 显示的是**宿主机**的内核版本，不是"容器镜像里的系统"的版本。
- 容器镜像里的发行版（Alpine、Ubuntu、CentOS）只决定用户态库与工具，不决定内核能力。
- 某个内核特性（如 cgroup v2、io_uring）能否使用，取决于宿主机内核，而非镜像。

同理，虚拟机（KVM）的 Guest 有自己独立的内核，版本可以与宿主机不同。

```text
容器 —— 共享宿主机内核
┌─────────────────────────── 宿主机 ───────────────────────────┐
│  内核 5.15.0-91-generic   ← uname -r 在这里                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                              │
│  │容器 A    │ │容器 B    │ │容器 C    │                              │
│  │Alpine    │ │Ubuntu    │ │CentOS 7  │  ← 镜像只决定用户态           │
│  │glibc/musl│ │glibc     │ │glibc 2.17│                              │
│  └──────────┘ └──────────┘ └──────────┘                              │
│  容器内 uname -r 全部 = 5.15.0-91-generic                             │
└──────────────────────────────────────────────────────────────────────┘
   → cgroup v2 / io_uring / eBPF 能不能用，只看宿主机内核

虚拟机 —— 各自独立内核
┌─────────── 宿主机（内核 5.15）───────────┐
│  ┌─── Guest A ───┐  ┌─── Guest B ───┐  │
│  │ 内核 3.10     │  │ 内核 6.1      │  │  ← 每个 Guest 独立内核
│  │ CentOS 7      │  │ Debian 12     │  │
│  └───────────────┘  └───────────────┘  │
└────────────────────────────────────────┘
   → 可以在 Guest 里自由升级内核
```

图解说明：

- 容器是「用户态隔离」，内核是共享的：三个容器里的 `uname -r` 完全一样，`cgroup v2`、`io_uring` 能不能用只看宿主机。
- 虚拟机是「硬件级隔离」，每个 Guest 有自己的内核，可以在 Guest 里独立升级内核版本。
- 实践含义：容器里报「内核特性不支持」，去宿主机查 `uname -r` 和 `/boot/config-*`，改镜像版本没有任何用。

**LTS 与非 LTS 的取舍**（补充）：

| 维度 | LTS 版本 | 非 LTS（普通主线） |
| --- | --- | --- |
| 维护周期 | 通常约 2 年（部分更长），以 kernel.org 公告为准 | 一般到下一个次版本发布即止 |
| 内容 | 发布后只接受 bug 与安全修复 | 新特性持续合入 |
| 适用 | 生产环境、发行版基线 | 尝鲜、特性验证、需要某个刚合入的能力 |
| 风险 | 特性较旧，可能缺新能力 | 随时可能停止维护，升级频繁 |

判断某个特性「最早出现在哪个版本」时，查的是**主线发布说明**，而不是发行版版本号 —— 因为发行版可能把特性 backport 到更老的版本号上。

## 三、详细用法

### 3.1 查看当前内核版本

```bash
# 最常用：内核发行号
uname -r
# 输出示例：5.10.0-28-amd64

# 完整信息（内核名、主机名、版本、架构等）
uname -a
# 输出示例：
# Linux debian 5.10.0-28-amd64 #1 SMP Debian 5.10.223-1 (2023-08-10) x86_64 GNU/Linux

# 内核版本与编译信息
uname -v
# 输出示例：#1 SMP Debian 5.10.223-1 (2023-08-10)

# 架构
uname -m
# 输出示例：x86_64

# 通过 /proc（内核导出的原始信息）
cat /proc/version
# 输出示例：
# Linux version 5.10.0-28-amd64 (debian-kernel@lists.debian.org) (gcc-10 ...) #1 SMP Debian 5.10.223-1 (2023-08-10)

# 发行版信息（不是内核版本，但常一起看）
cat /etc/os-release
# 输出示例：
# PRETTY_NAME="Debian GNU/Linux 11 (bullseye)"
# VERSION_ID="11"
```

`uname -a` 各字段含义（以 Linux 为例）：

| 字段 | 示例 | 含义 |
| --- | --- | --- |
| 内核名 | `Linux` | 内核类型 |
| 主机名 | `debian` | 网络节点名 |
| 内核发行号 | `5.10.0-28-amd64` | 即 `uname -r` |
| 内核版本 | `#1 SMP Debian ...` | 编译信息与构建号 |
| 硬件平台 | `x86_64` | 架构 |
| 操作系统 | `GNU/Linux` | 用户态环境 |

#### 三个「版本」别搞混

```text
┌────────────────────┬─────────────────────┬──────────────────────────────┐
│ 问题               │ 命令                │ 示例输出                     │
├────────────────────┼─────────────────────┼──────────────────────────────┤
│ 内核版本（运行中） │ uname -r            │ 5.10.0-28-amd64              │
│ 内核编译信息       │ uname -v / /proc/version │ #1 SMP Debian 5.10.223-1 │
│ 发行版版本         │ cat /etc/os-release │ Debian GNU/Linux 11         │
└────────────────────┴─────────────────────┴──────────────────────────────┘

  内核版本   ← 决定 cgroup / eBPF / io_uring 等内核能力
  发行版版本 ← 决定 glibc、预装软件、包管理器能装什么
  两者独立演进：CentOS 7 可以跑 3.10 内核，Ubuntu 22.04 默认 5.15
```

图解说明：

- 「内核版本」和「发行版版本」是两个完全独立的维度，排查问题时必须两个都确认。
- `/proc/version` 与 `uname -v` 给的是**编译信息**（谁编的、什么时候编的、gcc 版本），排查「内核被谁改过」时有用。
- 容器里 `cat /etc/os-release` 看到的是镜像里的发行版，跟 `uname -r`（宿主机内核）毫无关系 —— 这是最容易误判的一点。

### 3.2 查看已安装的所有内核

系统升级内核后，旧内核通常仍保留，便于回滚。

```bash
# RHEL / CentOS
rpm -qa | grep '^kernel'
# 输出示例：
# kernel-3.10.0-1160.el7.x86_64
# kernel-3.10.0-1160.119.1.el7.x86_64

# Debian / Ubuntu（查看已安装的内核包）
dpkg -l | grep -E 'linux-image|linux-headers'
# 输出示例：
# ii  linux-image-5.10.0-28-amd64  5.10.223-1  amd64  Linux 5.10 for 64-bit PCs

# 列出 /boot 下的内核镜像
ls -l /boot/vmlinuz-*
ls -l /boot/config-*
ls -l /boot/System.map-*
```

### 3.3 查看启动项与默认内核

```bash
# 查看 GRUB 菜单中的内核列表
sudo grep -E "^(menuentry|submenu)" /boot/grub2/grub.cfg 2>/dev/null
# 或 Ubuntu 的 /boot/grub/grub.cfg

# 查看当前默认启动项（GRUB2）
sudo grub2-editenv list          # RHEL/CentOS
grub-editenv list                # Debian/Ubuntu

# 列出所有可用内核（RHEL/CentOS 8+）
sudo grubby --info=ALL | grep -E "^(index|title)"
```

GRUB 配置文件位置**以发行版为准**：RHEL/CentOS 7+ 通常是 `/boot/grub2/grub.cfg`，Debian/Ubuntu 通常是 `/boot/grub/grub.cfg`。

### 3.4 查看内核特性与配置

```bash
# 当前运行内核的编译配置（若内核开启了 CONFIG_IKCONFIG）
cat /boot/config-$(uname -r)
# 或
zcat /proc/config.gz

# 查看某个编译项
grep CONFIG_BPF /boot/config-$(uname -r)
# 输出示例：CONFIG_BPF=y

# 查看已加载的内核模块
lsmod
# 输出示例：
# Module                  Size  Used by
# ext4                  585217  1
# xfs                  1024000  2

# 查看某个模块的信息
modinfo ext4

# 查看内核参数（sysctl）
sysctl -a | head
sysctl kernel.pid_max
# 输出示例：kernel.pid_max = 4194304
```

### 3.5 判断内核是否支持某个特性

常见做法是"查编译配置 + 查运行时接口"：

```bash
# cgroup v2 是否启用（/sys/fs/cgroup 下是否以 cgroup2fs 挂载）
mount | grep cgroup2
# 输出示例：cgroup2 on /sys/fs/cgroup type cgroup2 (rw,nosuid,nodev,noexec,relatime,nsdelegate)

# 是否支持 eBPF
grep CONFIG_BPF_SYSCALL /boot/config-$(uname -r)
# 输出示例：CONFIG_BPF_SYSCALL=y

# 是否支持 io_uring
grep CONFIG_IO_URING /boot/config-$(uname -r)

# 是否支持 WireGuard
lsmod | grep wireguard
modinfo wireguard

# namespaces 支持（容器必需）
ls /proc/self/ns/
# 输出示例：cgroup  ipc  mnt  net  pid  time  user  uts

# 内核是否支持 overlayfs（Docker 常用）
grep overlay /proc/filesystems
# 输出示例：nodev	overlay
```

**注意**：只看版本号判断特性是否可用是不可靠的，因为发行版会 backport。准确判断应查 `config` 与运行时接口。

```mermaid
flowchart TD
    A["程序报「特性不支持」"] --> B["uname -r<br/>看内核版本"]
    B --> C{"版本号够新吗?"}
    C -->|"够新"| D["查编译配置<br/>grep CONFIG_XXX /boot/config-$(uname -r)"]
    C -->|"不够新"| D
    D --> E{"CONFIG_XXX = y ?"}
    E -->|"=n 未编译"| F["升级内核<br/>或换用替代机制"]
    E -->|"=y"| G["查运行时接口<br/>mount / lsmod / /proc / sysfs"]
    G --> H{"接口存在且已启用?"}
    H -->|"否"| I["检查启动参数 /proc/cmdline<br/>模块是否 modprobe 加载<br/>cgroup 挂载方式是否正确"]
    H -->|"是"| J["问题在应用层<br/>查依赖库版本与参数"]
    I --> F
    E -->|"无输出/找不到 config"| K["CONFIG_IKCONFIG 未开<br/>改用运行时探测"]
    K --> G
```

图解说明：

- 这条排查链的核心是：**版本号只是线索，不是结论**。同一个版本号，发行版可能加了也可能没加某个特性。
- 三个必查点依次是：`uname -r`（版本）→ `/boot/config-$(uname -r)`（编译时有没有开）→ 运行时接口（`mount`/`lsmod`/`/proc`）（现在是否生效）。
- 编译配置里是 `=y` 但运行时接口不存在，多半是启动参数或挂载方式的问题（例如 cgroup v2 需要以 `cgroup2fs` 挂载），不是内核不支持。

### 3.6 升级内核

#### RHEL / CentOS

```bash
# 安装新内核（不会替换旧内核，会新增启动项）
sudo yum install kernel

# 升级所有包（含内核）
sudo yum update

# 查看已安装的内核
rpm -qa | grep '^kernel-'

# 设置默认启动内核
sudo grub2-set-default 0    # 0 表示列表中的第一项
sudo grub2-editenv list

# 清理旧内核
sudo yum remove kernel-3.10.0-1160.el7.x86_64
# 或使用 package-cleanup（yum-utils 提供）
sudo package-cleanup --oldkernels --count=2
```

#### Debian / Ubuntu

```bash
# 更新索引并升级
sudo apt-get update
sudo apt-get upgrade

# 安装指定版本内核
sudo apt-get install linux-image-5.10.0-28-amd64 linux-headers-5.10.0-28-amd64

# 通用内核包（跟随当前发行版默认版本）
sudo apt-get install linux-generic

# 清理旧内核
sudo apt-get autoremove --purge
```

#### 手动编译安装（了解流程用）

```bash
# 1. 下载源码（地址以 kernel.org 为准）
wget https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.10.tar.xz

# 2. 解压
tar -xJvf linux-5.10.tar.xz
cd linux-5.10

# 3. 配置（基于当前运行内核的配置）
cp /boot/config-$(uname -r) .config
make olddefconfig

# 4. 编译（-j 后跟 CPU 核数）
make -j$(nproc)

# 5. 安装模块与内核
sudo make modules_install
sudo make install

# 6. 更新引导
sudo grub-mkconfig -o /boot/grub/grub.cfg   # Debian/Ubuntu
# sudo grub2-mkconfig -o /boot/grub2/grub.cfg  # RHEL/CentOS

# 7. 重启
sudo reboot
```

> 手动编译内核耗时较长且需要安装编译依赖（`gcc`、`make`、`flex`、`bison`、`libelf-dev`、`bc`、`libssl-dev` 等，具体包名以发行版为准）。生产环境一般**不建议手动编译**，优先使用发行版提供的内核包。

### 3.7 回滚到旧内核

```bash
# 1. 重启后在 GRUB 菜单选择旧版本内核启动
#    （部分系统需要先按 Esc / Shift 才能看到菜单）

# 2. 启动后确认当前内核
uname -r

# 3. 把旧内核设为默认
sudo grub2-set-default 0        # RHEL/CentOS
sudo update-grub                 # Debian/Ubuntu（会重新生成 grub.cfg）

# 4. 确认配置已生效
sudo grub2-editenv list
```

#### 升级与回滚的安全路径

```mermaid
flowchart TD
    A["准备升级内核"] --> B["检查 /boot 空间<br/>df -h /boot"]
    B --> C{"剩余空间够吗?"}
    C -->|"不够"| C1["先清理旧内核<br/>package-cleanup / autoremove"]
    C1 --> B
    C -->|"够"| D["记录当前内核<br/>uname -r"]
    D --> E["安装新内核<br/>yum install kernel / apt install linux-image"]
    E --> F["确认旧内核仍在<br/>rpm -qa / dpkg -l"]
    F --> G{"旧内核还在吗?"}
    G -->|"不在了"| H["立刻停手<br/>不要重启，先补装旧内核"]
    G -->|"在"| I["设置默认启动项<br/>grub2-set-default 0"]
    I --> J["检查 DKMS 模块<br/>NVIDIA / VirtualBox / ZFS 是否需重编译"]
    J --> K["重启<br/>reboot"]
    K --> L{"新内核正常启动?"}
    L -->|"是"| M["uname -r 确认<br/>业务验证通过"]
    L -->|"否"| N["GRUB 菜单选旧内核启动"]
    N --> O["把旧内核设为默认<br/>grub2-set-default / update-grub"]
    O --> P["排查失败原因<br/>驱动 / initramfs / 第三方模块"]
    P --> Q["修好后再试<br/>旧内核始终保留作为兜底"]
```

图解说明：

- 整条流程里最关键的两条红线是：**旧内核必须保留**（否则无法回滚）、**`/boot` 必须有空间**（否则安装直接失败）。
- 升级内核不是「替换」而是「新增启动项」—— 所以出问题时的回滚手段是「在 GRUB 菜单里选旧内核」，成本极低，前提是旧内核还在。
- 第三方内核模块（DKMS 管理的 NVIDIA、VirtualBox、ZFS）与内核版本强绑定，升级后不重编译就会报 `Invalid module format`，这是「升级后服务起不来」的常见原因。
- 生产环境跨大版本升级（3.10 → 5.10）必须充分测试：cgroup v1/v2、网络栈默认参数、sysctl 默认值都可能不同。

## 四、典型示例

### 示例 1：拿到一台陌生机器，先摸清版本

```bash
# 内核版本与架构
uname -a
# 输出：Linux centos7 3.10.0-1160.el7.x86_64 #1 SMP Mon Oct 19 16:18:59 UTC 2020 x86_64 GNU/Linux

# 发行版
cat /etc/os-release | head -3
# 输出：
# NAME="CentOS Linux"
# VERSION="7 (Core)"
# ID="centos"

# 已安装的内核
rpm -qa | grep '^kernel-'
# 输出：
# kernel-3.10.0-1160.el7.x86_64
# kernel-3.10.0-1160.119.1.el7.x86_64
```

从 `3.10.0-1160.el7` 可以读出：主线 3.10、发行版修订 0、构建号 1160、Enterprise Linux 7、x86_64 架构。

### 示例 2：确认容器看到的内核版本

```bash
# 宿主机上
uname -r
# 输出：5.15.0-91-generic

# 容器内（注意：与宿主机一致）
docker run --rm alpine uname -r
# 输出：5.15.0-91-generic

# 容器内的"系统版本"（与内核无关）
docker run --rm alpine cat /etc/os-release
# 输出：NAME="Alpine Linux"  VERSION_ID=3.18.4
```

结论：镜像里的 Alpine 版本和内核版本是两件事。内核特性看宿主机。

### 示例 3：排查"特性不支持"的问题

```bash
# 场景：程序启动报 "io_uring not supported"

# 1. 看内核版本
uname -r
# 输出：4.19.0-21-amd64

# 2. 查编译配置
grep CONFIG_IO_URING /boot/config-$(uname -r)
# 无输出 → 该内核编译时未开启 io_uring

# 3. 换用运行时探测
# （示例：检查 /proc 中是否有相关接口）
ls /proc/sys/kernel/ | grep -i io_uring

# 4. 结论：需要升级内核到支持 io_uring 的版本（如 5.1+），
#    或改用 epoll 等其他 I/O 机制
```

### 示例 4：升级内核并保留回滚能力

```bash
# 1. 安装新内核（旧内核保留）
sudo yum install kernel

# 2. 确认安装结果
rpm -qa | grep '^kernel-' | sort
# 输出：
# kernel-3.10.0-1160.el7.x86_64
# kernel-3.10.0-1160.119.1.el7.x86_64

# 3. 设置默认启动项为新内核
sudo grub2-set-default 0

# 4. 重启
sudo reboot

# 5. 重启后确认
uname -r
# 输出：3.10.0-1160.119.1.el7.x86_64

# 6. 若新内核有问题，重启在 GRUB 菜单选择旧内核，再把旧内核设为默认
```

### 示例 5：清理旧内核释放 /boot 空间

```bash
# 1. 看 /boot 占用
df -h /boot
# 输出示例：
# Filesystem      Size  Used Avail Use% Mounted on
# /dev/sda1       497M  460M   37M  93% /boot

# 2. 列出所有已安装内核
rpm -qa | grep '^kernel-'

# 3. 保留最近 2 个内核，清理其余
sudo package-cleanup --oldkernels --count=2

# 4. 确认空间已释放
df -h /boot
```

`/boot` 分区空间不足是升级内核失败的常见原因，安装前应先检查。

## 五、常见问题与注意事项

1. **`uname -r` 显示的版本和发行版版本不一样**
   这是正常的。`uname -r` 是内核版本，`cat /etc/os-release` 才是发行版版本。两者独立演进：CentOS 7 可以跑 3.10 内核，Ubuntu 22.04 默认 5.15。

2. **同一个版本号，内核行为不同**
   发行版会 backport 补丁与特性。RHEL 7 的 3.10 内核与主线 3.10 内核差别很大。**判断能力时不要只看版本号**，要查 `config`、查运行时接口，或查阅发行版的发行说明。

3. **内核版本很高但功能不支持**
   可能编译时未开启该特性（`CONFIG_XXX=n`），或启动参数屏蔽了它。查 `/boot/config-$(uname -r)` 与 `/proc/cmdline`。

4. **升级内核后无法启动**
   常见原因：新内核缺少驱动（尤其是 RAID 控制器、显卡驱动）、initramfs 生成失败、第三方内核模块（DKMS、NVIDIA 驱动）未针对新内核重新编译。**保留旧内核**是最重要的兜底手段。

5. **`/boot` 分区满了**
   清理旧内核：`package-cleanup --oldkernels --count=2`（RHEL 系）或 `apt-get autoremove --purge`（Debian 系）。不要手工删除 `/boot/vmlinuz-*`，否则引导项会指向不存在的文件。

6. **第三方内核模块与内核版本强绑定**
   内核模块（`.ko`）与内核版本、编译配置强绑定。升级内核后，DKMS 管理的模块（NVIDIA、VirtualBox、ZFS）需要重新编译；未重新编译的模块在新内核上 `modprobe` 会报 `Invalid module format`。

7. **`uname -r` 与 `/proc/version` 不一致**
   极少见，通常意味着 `/boot` 与运行中的内核不匹配（例如从旧内核启动但文件系统被更新过）。以 `uname -r`（运行中的内核）为准，并检查 `ls /lib/modules/` 是否包含该版本目录。

8. **容器内改不了内核版本**
   容器共享宿主机内核，`uname -r` 是宿主机决定的。要换内核只能换宿主机或在虚拟机层面处理。

9. **不要在生产环境随意升级大版本内核**
   跨主版本（如 3.10 → 5.10）涉及大量行为变化：cgroup v1/v2、网络栈默认参数、文件系统默认挂载选项、`sysctl` 默认值都可能不同。必须充分测试。

10. **内核 EOL（End of Life）风险**
    非 LTS 的主线内核通常只维护到下一个版本发布为止。生产环境应选择 LTS 版本或发行版官方维护的内核，并关注发行版的生命周期公告。**各版本的具体 EOL 时间以 kernel.org 与发行版公告为准**。

11. **虚拟化环境下的内核**
    虚拟机 Guest 的内核由镜像决定（云厂商通常提供定制内核）。云主机上升级内核要格外小心：部分云厂商的 initramfs、网卡驱动（如 virtio）依赖特定内核，升级后可能失联。建议先在测试机验证，并确认有控制台/VNC 等带外登录手段。

12. **`ls /proc/kallsyms` 等文件需要 root**
    内核导出的符号、配置等接口多数需要 root 权限才能完整读取，普通用户看到的内容会被裁剪。

13. **版本号本身不反映"新旧程度"的绝对判断**
    5.10 与 5.15 都是 LTS，能力差异明显；4.19 与 4.20 相差只有一个版本，却可能有重要特性（如 4.20 的 KSM 改进、cgroup 相关调整）。选择内核时应明确自己需要哪个特性，再查它最早出现在哪个版本。

## 六、小结

- **Linux 内核是操作系统核心**，负责进程调度、内存管理、文件系统、驱动与网络；发行版 = 内核 + 用户态。
- **版本号规则经历过演变**：
  - 2.6.0 之前采用"奇数开发、偶数稳定"的奇偶规则；
  - 2.6.0（2003 年 12 月）到 2.6.39（2011 年 5 月）采用单一主线 + `-rc` 候选流程，跨越 40 个次版本，是持续最久的主系列；
  - 3.0（2011 年 7 月，原计划的 2.6.40）到 3.19（2015 年 2 月）；
  - 4.0（2015 年 4 月）继续演进；
  - 5.x、6.x 延续 `x.y.z` 规则，约 9~10 周一个次版本。
- **3.0、4.0、5.0、6.0 这些"整版本"并非架构级重写**，主要是版本号进位。
- **2.6 的关键改进**：多处理器（SMP）与 64 位支持、NPTL 线程库、调度器（O(1) → CFS）、大量驱动与安全性改进。
- **2.6.x 至今未完全退出生产**：RHEL 6 / CentOS 6 基于 2.6.32，且发行版会 backport 补丁，所以版本号低不等于功能旧。
- **常用命令**：`uname -r`（内核版本）、`uname -a`（完整信息）、`cat /proc/version`、`cat /etc/os-release`（发行版）、`rpm -qa | grep kernel` / `dpkg -l | grep linux-image`（已装内核）、`/boot/config-$(uname -r)`（编译配置）。
- **判断特性是否可用**：查编译配置 + 查运行时接口，不要只看版本号。
- **升级内核**：优先用发行版内核包；保留旧内核以便回滚；注意 `/boot` 空间、DKMS 模块重编译、GRUB 默认项设置。生产环境跨大版本升级需充分验证。
- 容器共享宿主机内核，容器内 `uname -r` 反映的是宿主机。

## 相关笔记

- [curl 安装](curl-install.md)
- [linux-jdk 安装](linux-jdk-install.md)
- [linux-nginx安装](linux-nginx-install.md)
- [linux-redis安装和部署](linux-redis-install-deploy.md)
- [linux-svn 安装启动](linux-svn-install-start.md)
