---
title: Subversion<不显示图标状态>
notebook: 专业技能
section: Subversion
source: OneNote 本地全文索引导出
---

# Subversion<不显示图标状态>

> **一句话**：TortoiseSVN 图标不显示的根因是 **Windows 资源管理器只给 15 个 Overlay 名额、按注册表键名字母序分配**，而网盘类软件靠前导空格抢位，把纯字母命名的 `Tortoise*` 挤出前 15；解法是给 Tortoise 系列键名也加足够多的前导空格并重启 `explorer.exe`。

## 零、先看图：15 个名额的零和博弈

### 0.1 名额分配机制

```text
注册表节点：
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellIconOverlayIdentifiers

该节点下的子键按【键名字母序】排序，排序规则是逐字符比较，
且【前导空格排在所有字母之前】——这就是网盘抢位的手段。

    排序（实际生效的是前 15 个）
    ┌────┬──────────────────────────────┬────────┐
    │ #  │ 键名                          │ 生效?  │
    ├────┼──────────────────────────────┼────────┤
    │  1 │ "   OneDrive1"                │  ✓     │  ← 前导空格抢位
    │  2 │ "   OneDrive2"                │  ✓     │
    │  3 │ "  DropboxExt1"               │  ✓     │
    │  4 │ "  DropboxExt2"               │  ✓     │
    │  5 │ "  BaiduYunGuanjia"           │  ✓     │
    │  6 │ "  NutstoreExt"               │  ✓     │
    │  7 │ " 360Cloud..."                │  ✓     │
    │  8 │ " GrooveExplorerIcon"         │  ✓     │
    │  9 │ "  LocalD2"                   │  ✓     │
    │ 10 │ "  BoxSync"                   │  ✓     │
    │ 11 │ "  Owncloud"                  │  ✓     │
    │ 12 │ "  TortoiseNormal"            │  ✓     │  ← 只有加空格才能挤进来
    │ 13 │ "  TortoiseModified"          │  ✓     │
    │ 14 │ "  TortoiseAdded"             │  ✓     │
    │ 15 │ "  TortoiseConflict"          │  ✓     │
    ├────┼──────────────────────────────┼────────┤
    │ 16 │ TortoiseDeleted              │  ✗ 失效│  ← 纯字母开头，排在 16 名后
    │ 17 │ TortoiseReadOnly             │  ✗     │
    │ 18 │ TortoiseLocked               │  ✗     │
    │ ...│ ...                          │  ✗     │
    └────┴──────────────────────────────┴────────┘
    （Windows 自身已占用约 4 个，第三方实际只剩约 11 个位置）
```

图解说明：

- 资源管理器支持 Overlay Icon **最多 15 个**，Windows 系统自身已占约 4 个，所以第三方软件只能共享剩下约 11 个位置。
- 分配依据是**键名的字母序**，而注册表排序是逐字符比较、**前导空格排在所有字母之前**——这就是 OneDrive/Dropbox/百度网盘/坚果云故意在键名前加空格的原因。
- TortoiseSVN 的键名默认是 `TortoiseNormal`、`TortoiseAdded` 等**纯字母开头**，一旦前面挤了 11 个以上带空格前缀的键名，它就全部排到 16 名之后，**一个图标都不显示**。
- 这也解释了为什么"升级版本""Repair 修复"都无效：它们修的是组件注册，改变不了**排序**。

### 0.2 SVN 状态与角标对应表

| `svn status` 列字符 | 状态含义 | TortoiseSVN 角标 | 说明 |
| --- | --- | --- | --- |
| （无输出） | 正常 normal，与 BASE 一致 | 绿色对勾 | 未修改 |
| `M` | 已修改 modified | 红色感叹号 | 内容与基线不同，待提交 |
| `A` | 已新增 added | 蓝色加号 | 已 `svn add`，待提交 |
| `D` | 已删除 deleted | 红色叉号 | 已 `svn delete`，待提交 |
| `?` | 未版本控制 unversioned | 灰色问号（可设） | 目录里新出现、还没 `svn add` |
| `C` | 冲突 conflicted | 黄色感叹号 | 更新时与他人提交冲突，需人工解决 |
| `!` | 缺失/不完整 | 红色感叹号类 | 文件被外部删掉，工作副本不一致 |
| `I` | 已忽略 ignored | 无角标 | 命中 svn:ignore 规则 |
| `R` | 已替换 replaced | 类蓝色加号 | 删除后重新添加同名文件 |
| `L` | 已锁定 locked | 锁形角标 | 需 `svn cleanup` 解除 |

图解说明：

- 图形角标本质就是 **`svn status` 结果的可视化**：图标不显示时，随时可以用命令行顶替排查。
- 角标的前提是**当前目录是 SVN 工作副本**（含 `.svn` 元数据目录），对普通目录当然不会显示任何角标。
- `?`（未版本控制）与 `!`（缺失）最容易混淆：前者是"新文件还没纳入版本"，后者是"版本库里有但本地文件没了"。
- `L`（locked）状态常见于操作中断后，需要 `svn cleanup` 才能解除——这也是"工作副本损坏"的典型信号。

### 0.3 排查与修复流程

```mermaid
flowchart TD
    A[图标角标全部消失] --> B{右键菜单与提交更新还正常吗?}
    B -->|不正常| C[组件问题<br/>升级版本 / Repair 重注册<br/>检查服务与安装完整性]
    B -->|正常| D[只是角标不显示 → 先看 Settings]
    D --> E{Settings → Icon Overlays<br/>Status cache 是什么?}
    E -->|None| F[改成 Default 或 Shell<br/>None 等于关闭角标]
    E -->|Default / Shell| G[打开注册表 ShellIconOverlayIdentifiers]
    G --> H{数一下总共有多少个子键?}
    H -->|超过 15 个| I[Tortoise* 排进前 15 了吗?]
    I -->|没有| J[给 Tortoise 系列键名加前导空格<br/>空格数超过网盘键名的前缀]
    I -->|有| K[检查 Exclude paths 与驱动器类型设置]
    H -->|不超过 15 个| K
    J --> L[先导出注册表节点备份 .reg]
    L --> M[任务管理器结束 explorer.exe<br/>再 文件→运行新任务 输入 explorer]
    M --> N[图标恢复]
    F --> N
    K --> N
    N --> O{父文件夹图标不随文件变化?}
    O -->|是| P[Status cache 从 shell 改回 Default 或 None]
    O -->|否| Q[完成]
    P --> Q
    C --> Q
```

图解说明：

- 第一个分叉（右键菜单是否正常）用来区分"**组件坏了**"与"**名额没了**"——后者右键、提交、更新全都正常，只是没有角标。
- Status cache = `None` 是"自己把功能关了"，改注册表也没用，必须先排除。
- 走到注册表这一步时，**先数总数再动手**：超过 15 个才需要抢位；不超过 15 个说明问题在别处（排除路径、驱动器类型设置）。
- 加空格前**先导出注册表备份**，改完只需重启 `explorer.exe`（不必重启系统）；末端的"父文件夹图标不变"用 Status cache 切回 Default 解决。

### 0.4 三种状态缓存模式的取舍

| Status cache | 谁负责刷新 | 角标显示 | 父文件夹联动 | 适用场景 |
| --- | --- | --- | --- | --- |
| Default | TortoiseSVN 自身管理 | 正常 | 正常联动 | 绝大多数场景（推荐） |
| Shell | Shell 扩展层缓存 | 正常 | **可能滞后**（父文件夹不更新） | 需要与资源管理器强联动时 |
| None | 不缓存 | **不显示角标** | 无 | 超大工作副本、性能敏感场景 |

图解说明（读表要点）：

- 原文末尾那个"文件改了父文件夹图标不变"的问题，根因就是 **Shell 模式下父文件夹状态的重新计算滞后**，切回 Default 即解决。
- `None` 不是"修好了"，而是"把功能关了"——它只适合临时缓解巨型工作副本的性能问题。
- 排查"图标不显示"时必须先确认不是 `None`，否则改注册表白费力气。
- 除了缓存模式，Settings 里还能按驱动器类型（固定/可移动/网络）关闭状态获取，并用 Exclude paths 排除非工作副本目录，既提速又减少干扰。

### 0.5 工作副本"坏了"的清理与修复

```text
现象：提交/更新报错（工作副本锁定、文件缺失、校验失败）

    1) 状态确认
        svn status          看是否有 ! L C 等异常标记
        svn info            确认工作副本 URL 与版本号

    2) 清理（解除锁、修复中断的记录）
        svn cleanup                 清理当前目录
        svn cleanup --remove-unversioned   顺带清掉未版本控制的文件（谨慎）
        svn cleanup --vacuum-pristines     清掉 .svn 里无用的 pristine 副本

    3) 冲突处理
        svn status | grep ^C      找出冲突文件
        人工编辑解决冲突标记（或用 TortoiseSVN 的冲突编辑器）
        svn resolve --accept working <文件>    标记为已解决
        svn commit

    4) 仍未恢复 → 备份本地改动后重新检出
        把未提交的文件另存
        删除整个工作副本目录
        重新 svn checkout
        把改动拷回去再提交

    注意：
        · cleanup 不会丢已提交的内容，但 --remove-unversioned 会删掉未纳入版本的文件
        · 角标问题与工作副本损坏是两回事：角标没了不影响提交，cleanup 也修不好角标
```

图解说明：

- 角标不显示**不影响版本控制功能**：提交、更新、查看历史都正常，所以不要把图标问题与工作副本损坏混为一谈。
- `svn cleanup` 主要解决"操作中断留下的锁与残留记录"，是 `L`（locked）状态的标准解法。
- `--remove-unversioned` 会删除未纳入版本控制的文件（也就是那些 `?` 状态的新文件），执行前务必确认它们不需要保留。
- 最后的"重新检出"是终极手段：先备份本地未提交改动，再删目录重检，然后把改动拷回——顺序不能反。

## 一、背景与概述

TortoiseSVN 是 Windows 平台上最流行的 Subversion（SVN，一种集中式版本控制系统）图形化客户端，它与 Windows 资源管理器深度集成：右键菜单提供检出（Checkout）、提交（Commit）、更新（Update）等操作，同时在文件和文件夹图标上叠加一个小的"角标"（icon overlay，覆盖图标），用来直观展示版本控制状态——绿色对勾表示文件未修改（正常），红色感叹号表示文件已被修改待提交，蓝色加号表示新增文件，红色叉号表示已删除，黄色感叹号表示冲突，灰色对勾表示只读等。

所谓"不显示图标状态"问题，指的是这些角标全部消失（或部分消失），右键菜单还能用、提交更新也正常，但文件/文件夹上看不出哪些改过、哪些是新增的，只能靠肉眼对比或手动执行 `svn status`，效率大打折扣。这是 TortoiseSVN 在 Windows 上最经典的故障之一，根源在于 **Windows 资源管理器对 Overlay Icon 数量的硬性限制**（详见第四节原理）。原文记录了按网上常见教程逐个尝试四种解决方法的过程：前三种失败，第四种通过修改注册表成功。本篇在保留这一完整排查记录的基础上，补充原理说明与正确的操作姿势。

## 二、核心概念与原理

### 2.0 SVN 工作副本的状态从哪来

TortoiseSVN 显示角标的前提是：当前目录是一个 **SVN 工作副本（working copy）**，即通过 `svn checkout` 或右键 SVN Checkout 检出的、带有 `.svn` 元数据目录的目录树。TortoiseSVN 会对比工作副本当前内容与 `.svn` 中记录的基线版本（BASE），得出每个文件的状态：

- **正常（normal）**：与基线一致，绿色对勾；
- **已修改（modified）**：内容与基线不同，红色感叹号；
- **新增（added）**：`svn add` 后待提交，蓝色加号；
- **未版本控制（unversioned）**：目录里新出现但未 `svn add` 的文件，通常不显示角标或显示灰色问号（取决于设置）；
- **冲突（conflicted）**：更新时与别人提交冲突，黄色感叹号；
- **已删除（deleted）**：`svn delete` 后待提交，红色叉号。

同一套信息在命令行下用 `svn status`（缩写 `svn st`）可以看到：`M` 修改、`A` 新增、`?` 未版本化、`C` 冲突、`D` 删除。图形角标其实就是 `svn status` 结果的可视化，因此图标不显示时，随时可以用命令行顶替排查：

```bash
svn status          # 查看本地改动
svn info            # 查看工作副本的 URL、版本号等元信息
```

### 2.1 Icon Overlay 是什么

Windows Shell（资源管理器）允许"Shell 扩展"组件通过实现 `IShellIconOverlayIdentifier` 接口，向系统注册若干覆盖图标。资源管理器在绘制每个文件/文件夹图标时，会查询所有已注册的 overlay，命中规则者把对应小角标叠加在基础图标右下角。所有 overlay 的注册信息集中存放在注册表的这一个节点下：

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellIconOverlayIdentifiers
```

该节点下的每个子键就是一个 overlay 项，键名形如 `TortoiseNormal`、`GrooveExplorerIcon` 等，子键默认值指向实现该 overlay 的 COM 组件 CLSID。

### 2.2 为什么会"轮不到 Tortoise"

关键限制：**Windows Explorer Shell 支持的 Overlay Icon 最多 15 个，且系统自身已占用约 4 个**，因此第三方软件总共只能共享剩下的 11 个位置。

资源管理器按 overlay 注册键名在注册表中的**字母排序**来分配这 15 个位置：排序靠前的 15 个生效，排在第 16 名及以后的直接被忽略。而注册表键名排序规则是逐字符比较，**前导空格参与排序且排在所有字母之前**，所以很多软件（如 OneDrive/Groove、Dropbox、百度网盘、坚果云等同步网盘）会故意在键名前面加一两个空格，把自己的 overlay 排到最前面——它们也面临同样的 15 个位置竞争。

TortoiseSVN 的 overlay 键名默认是 `TortoiseNormal`、`TortoiseAdded`、`TortoiseModified`、`TortoiseConflict`、`TortoiseDeleted`、`TortoiseReadOnly`、`TortoiseLocked` 等，纯字母开头。当用户机器上装了多个同步网盘、云盘、其他版本控制工具后，这些带空格或特殊字符前缀的键名全部排在 `Tortoise*` 之前，把 15 个名额占满，Tortoise 系列排到 11 名之后，图标自然一个都不显示。

### 2.3 Status cache 设置的影响

TortoiseSVN 自身还提供三种状态缓存策略（Settings → Icon Overlays → Status cache）：

- **Default**：默认策略，由 TortoiseSVN 自行选择（新版本即 shell 缓存）；
- **Shell**：由 shell 扩展负责刷新状态，状态与资源管理器联动最快，但部分场景下父文件夹状态的重新计算可能滞后；
- **None**：关闭缓存，不显示状态角标（速度最快，适合超大工作副本或性能敏感场景）。

这个设置决定了"图标不显示"时第一步该看哪里：如果被误设为 None，改注册表也没用。同时它也解释了原文末尾那个反向问题——文件修改后**上级文件夹**图标不变：不同缓存策略下，父文件夹状态的重新计算时机不同，换一个 Status cache 模式（shell 与 Default/None 之间切换）即可改变这一行为。

### 2.4 Overlay 名额是零和博弈

15 个名额被所有注册了 overlay 的软件瓜分：Windows 系统功能、OneDrive、Dropbox、百度网盘、坚果云、TortoiseSVN、TortoiseGit、TortoiseHg、Dropbox 类工具、杀毒软件……谁排前面谁生效。这意味着：

- 没有任何"既让 SVN 显示、又让所有网盘都显示"的两全方案——除非把总数压回 15 个以内；
- 任何新装一个网盘类软件，都可能再次挤掉某个 overlay，问题会"复发"。

## 三、解决方法四连（原文排查实录）

以下按原文顺序记录，前三种失败、第四种成功。保留"成功/失败"结论是为了说明排查路径的优先级。

### 解决方法一（失败）：升级到最新版本

思路是旧版本可能与新版 Windows 不兼容，升级 TortoiseSVN 到最新版本。作者的情况是"我的本来就是最新版本"，此路不通。

**整理者注**：升级仍值得放在第一步尝试——新版本对 Windows 10/11 兼容性确实更好，且安装程序会重新注册 shell 扩展，能顺手修复一些注册问题。但若是名额被占满的问题，升级无效。

### 解决方法二（失败）：检查 Status cache 设置

路径：右键 → TortoiseSVN → Settings → Icon Overlays → Status cache，确认不是 none（原文写的是"看看是不是 default 和 none，如果是则设置为 shell"）。作者设置为 shell 之后仍然没显示。

**整理者注**：这一步检查本身是对的（先排除 None），但在 overlay 名额被抢的场景下，cache 模式怎么调都无效——图标的"生成"没问题，是"名额"没了。

### 解决方法三（失败）：安装包修复（Repair）

找到 TortoiseSVN 安装包，双击打开，点击 Next → 选择 Repair（修复）→ Repair，修复完成后重新启动系统。依然没有状态显示。

**整理者注**：Repair 会重新注册 shell 扩展 DLL，可修复"注册损坏"类问题，但同样解决不了名额竞争。作者连重启系统都做了，仍无效——这也反证了问题出在注册表排序而非组件损坏。

### 解决方法四（成功）：修改注册表键名，把 Tortoise 系列排到前面

这是最终生效的方法，操作细节如下（原文为口语化记录，此处整理为规范步骤）：

1. `Win + R` 呼出运行窗口，输入 `regedit`，回车打开注册表编辑器；
2. 定位到：

   ```text
   HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellIconOverlayIdentifiers
   ```

3. 打开后发现 Tortoise 系列（`TortoiseNormal`、`TortoiseAdded` 等）前面有好多项（网盘、云盘等带空格前缀的键名），Tortoise 系列排到了 15 名开外，难怪不显示；
4. 观察第一项的前缀——带有空格，说明空格字符排序靠前。于是给 Tortoise 系列键名前面**添加若干空格**：逐个重命名（F2 或右键 → 重命名）为类似 `   TortoiseNormal`（前面加空格）的样子，空格数量要超过那些网盘键名的前缀空格数，确保 Tortoise 系列排进前 15；
5. 关闭再打开注册表确认排序已变；此时资源管理器中 SVN 图标可能仍未显示，需要**重启 Explorer**：在任务管理器中结束 `explorer.exe` 进程，再通过任务管理器的"文件 → 运行新任务"输入 `explorer` 回车（当然也可以直接重启电脑，不过没有必要）；
6. 重启 Explorer 后，SVN 的状态图标就全部回来了。

注意事项：

- 修改注册表前建议先选中该节点，"文件 → 导出"备份一份 `.reg` 文件，改坏了可以双击还原；
- 键名里加空格是"以毒攻毒"，和网盘厂商的套路一样，并不优雅，但对 TortoiseSVN/TortoiseGit 都有效；
- 也可以反向操作：删掉/改名那些不再使用的网盘 overlay（例如已卸载软件残留的注册项），同样能腾出名额，且比加空格更干净；
- 如果机器是多人使用，注意 HKLM 下的修改会影响所有用户。

## 四、原理小结

Windows Explorer Shell 支持 Overlay Icon 最多 15 个，Windows 自身已经使用了约 4 个，所以就只剩下了 11 个供第三方软件使用。如果你之前安装了例如 Groove（OneDrive 的前身组件）这样的软件，那么可利用的名额就更少了，轮不到 Tortoise。

像这样的情况，可以调整 Tortoise 图标注册键名的字母顺序来提高优先位置——因为 **Windows 内部就是按照键名的字母排序来优先分配 overlay 的**。这是"额度竞争 + 字母序分配"两个机制叠加的结果，也解释了为什么升级、修复注册都无效：它们没有改变排序，只要前面挤着 11 个以上的其他 overlay，Tortoise 就永远上不了场。

## 五、问题延伸：文件修改后上级文件夹图标不变

图标显示正常之后，作者又遇到了新问题：**在文件和文件夹显示状态后，文件修改了，其上级文件夹的图标不变，始终显示"未修改"（绿色对勾）**。

解决方法：右键 → TortoiseSVN → Settings → Icon Overlays → Status cache，将之前设置的 shell 改为 Default 或 None，问题解决。

**原因分析（整理者补充）**：Status cache 的 shell 模式下，文件状态的更新由 shell 层缓存维护，子文件变化后父文件夹状态的重新计算存在滞后；切到 Default（新版默认策略）后由 TortoiseSVN 自身管理缓存刷新，父文件夹状态恢复正常联动。None 模式不显示角标，自然也不存在"不更新"的问题，但等于关闭了该功能，一般只在巨型工作副本上临时使用。

## 六、常见问题与注意事项

1. **先数名额再动手**：打开注册表 `ShellIconOverlayIdentifiers` 节点数一下总共有多少项。超过 15 个时，排在 16 名以后的 overlay 全部失效——不一定是 Tortoise 的锅，卸载不用的网盘往往是更干净的解法；
2. **一键参照**：网络上也有现成的 `.reg` 脚本可给 Tortoise 系列批量加空格，使用前同样先备份注册表；
3. **重启 Explorer 即可**：大多数 shell 扩展相关改动不需要重启系统，重启 explorer.exe 就能生效；
4. **改完后其他软件图标可能消失**：原文总结得很到位——"这样 SVN 的图标是显示了，但是肯定其他什么软件的图标又会不显示了"。15 个名额是零和博弈，解法不是消灭冲突，而是取舍：保留最常用工具的 overlay，其余卸载或让其靠后；
5. **减少 TortoiseSVN 自身的开销**：Settings → Icon Overlays 里可按驱动器类型（固定磁盘/可移动磁盘/网络驱动器）关闭状态获取，并用 Exclude paths 排除非工作副本目录，既提速又减少干扰；
6. **Windows 更新或新装软件后可能复发**：新的云盘/杀毒软件注册新 overlay 后，排序可能再次变化，重新检查注册表该节点即可；
7. **同类问题在 TortoiseGit 上同样存在**：TortoiseGit 的 overlay 键名同为 `Tortoise*` 前缀，两者并存时名额与排序策略要统筹考虑。

## 七、小结

TortoiseSVN 图标不显示的经典排查路径可以浓缩为四步：**① 看版本 → ② 看 Status cache（不是 None）→ ③ Repair 重注册 → ④ 查注册表排序**。前三步解决的是"组件坏没坏"，第四步解决的是"名额够不够"——而绝大多数久治不愈的案例都卡在第四步：Windows 只给 15 个 overlay 名额、系统自占约 4 个、字母序决定归属，各种网盘靠前导空格抢位，把纯字母命名的 Tortoise 系列挤出局。解法就是以其人之道还治其人之身：给 `TortoiseNormal`、`TortoiseAdded` 等键名也加上足够多的前导空格，重启 explorer.exe 生效。附带还要记住两个细节：shell 缓存模式下父文件夹状态可能不联动，把 Status cache 改回 Default 即可；overlay 名额是零和博弈，装一个新网盘就可能让旧问题复发，保持注册表该节点干净才是治本之道。

## 相关笔记

- 无（本主题暂无其他笔记）
