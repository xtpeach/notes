---
title: IntelliJ IDEA<快捷键>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# IntelliJ IDEA<快捷键>

IntelliJ IDEA<快捷键>

> 说明：本篇快捷键以 **Windows / Linux 的 Default keymap** 为准（macOS 通常把 `Ctrl` 换成 `Cmd`、`Alt` 换成 `Option`）。不同版本、不同 Keymap（Eclipse、VS Code、macOS 等）以及用户自定义设置会存在差异，**以具体版本为准**；随时可用 `Help → Find Action`（或 `Ctrl+Shift+A`）搜索动作名来确认当前键位。

## 一、为什么快捷键值得专门记

IntelliJ IDEA 的核心竞争力是「让手不离键盘」。它把几乎所有操作都暴露成**动作（Action）**，每个动作都可以绑定快捷键，也可以通过 `Find Action` 搜索执行。因此：

- 快捷键不是死记硬背的清单，而是「动作 → 键位」的映射；
- 忘记键位时，**连续按两下 `Shift`（Search Everywhere）** 或 `Ctrl+Shift+A`（Find Action）输入动作名，比翻菜单快得多；
- 可以在 `Settings → Keymap` 中给常用动作自定义键位、导出/导入 keymap。

## 二、非常重要的快捷键

```text
Alt+回车            导入包, 自动修正（Show Intention Actions / Quick Fix）
Ctrl+N              查找类
Ctrl+Shift+N        查找文件
Ctrl+Alt+L          格式化代码
Ctrl+Alt+O          优化导入的类和包
Alt+Insert          生成代码(如 get, set 方法, 构造函数等)
Ctrl+E 或者 Alt+Shift+C   最近更改的代码
Ctrl+R              替换文本
Ctrl+F              查找文本
Ctrl+Shift+Space    自动补全代码（Smart Type Completion）
Ctrl+空格           代码提示（Basic Completion）
Ctrl+Alt+Space      类名或接口名提示
Ctrl+P              方法参数提示
Ctrl+Shift+Alt+N    查找类中的方法或变量
Alt+Shift+C         对比最近修改的代码
Shift+F6            重构-重命名
Ctrl+Shift+先上键   （上下方向键配合选择/移动，配合 Ctrl+Shift 使用）
Ctrl+X              删除行（未选中文本时剪切整行）
Ctrl+D              复制行
Ctrl+/ 或 Ctrl+Shift+/   注释（// 或者 /**/）
Ctrl+J              自动代码（Insert Live Template）
Ctrl+E              最近打开的文件
Ctrl+H              显示类结构图（Type Hierarchy）
Ctrl+Q              显示注释文档（Quick Documentation）
Alt+F1              查找代码所在位置（Select In）
Alt+1              快速打开或隐藏工程面板
Ctrl+Alt+ left/right    返回至上次浏览的位置
Alt+ left/right     切换代码视图
Alt+ Up/Down        在方法间快速移动定位
Ctrl+Shift+Up/Down  代码向上/下移动
F2 或 Shift+F2      高亮错误或警告快速定位
```

补充几条「操作感」很强的用法：

- **代码标签输入完成后，按 `Tab`，生成代码。** 这是 Live Template 的核心机制：输入缩写（例如 `sout`、`psvm`）后按 `Tab` 展开成完整代码片段。
- **选中文本，按 `Ctrl+Shift+F7`，高亮显示所有该文本，按 `Esc` 高亮消失。** 常用于在当前文件里追踪某个变量或方法的所有出现位置。
- **`Ctrl+W` 选中代码，连续按会有其他效果。** 它按「单词 → 表达式 → 语句 → 行 → 块 → 方法 → 类」逐级扩大选区，是 IDEA 最有特色的操作之一。
- **选中文本，按 `Alt+F3`，逐个往下查找相同文本，并高亮显示。** 相当于「Find Next Occurrence」的快捷版。
- **`Ctrl+Up/Down` 光标跳转到第一行或最后一行下**（实际表现为滚动视图/跳到文件首尾，行为随版本略有差异，以具体版本为准）。
- **`Ctrl+B` 快速打开光标处的类或方法**（Go to Declaration，等价于 `Ctrl+Click`）。

## 三、IntelliJ IDEA 最常用快捷键

```text
1.  Ctrl+E                 可以显示最近编辑的文件列表
2.  Shift+Click            可以关闭文件（点击编辑器标签页上的 ×）
3.  Ctrl+[ 或 ]            可以跳到大括号的开头结尾
4.  Ctrl+Shift+Backspace   可以跳转到上次编辑的地方
5.  Ctrl+F12               可以显示当前文件的结构
6.  Ctrl+F7                可以查询当前元素在当前文件中的引用，然后按 F3 可以选择
7.  Ctrl+N                 可以快速打开类
8.  Ctrl+Shift+N           可以快速打开文件
9.  Alt+Q                  可以看到当前方法的声明
10. Ctrl+W                 可以选择单词继而语句继而行继而函数
11. Alt+F1                 可以将正在编辑的元素在各个面板中定位
12. Ctrl+P                 可以显示参数信息
13. Ctrl+Shift+Insert      可以选择剪贴板内容并插入（剪贴板历史）
14. Alt+Insert             可以生成构造器/Getter/Setter 等
15. Ctrl+Alt+V             可以引入变量。例如把括号内的 SQL 赋成一个变量
16. Ctrl+Alt+T             可以把代码包在一块内，例如 try/catch
17. Alt+Up / Alt+Down      可在方法间快速移动
```

其中第 13 条的剪贴板历史特别实用：复制过多次内容后，用 `Ctrl+Shift+Insert` 打开历史面板挑选粘贴，能显著减少「复制-粘贴被覆盖」的挫败感。第 15 条 `Ctrl+Alt+V`（Introduce Variable）与第 16 条 `Ctrl+Alt+T`（Surround With）属于 IDEA 的「重构 + 意图」体系，是把「写代码」变成「让 IDE 改代码」的关键。

## 四、查询快捷键（查找 / 导航）

```text
CTRL+N                 查找类
CTRL+SHIFT+N           查找文件
CTRL+SHIFT+ALT+N       查找类中的方法或变量（Go to Symbol）
CIRL+B                 找变量的来源（Go to Declaration）
CTRL+ALT+B             找所有的子类（Go to Implementation）
CTRL+SHIFT+B           找变量的类（Go to Type Declaration）
CTRL+G                 定位行（Go to Line/Column）
CTRL+F                 在当前窗口查找文本
CTRL+SHIFT+F           在指定窗口（Find in Files）查找文本
CTRL+R                 在当前窗口替换文本
CTRL+SHIFT+R           在指定窗口（Replace in Files）替换文本
ALT+SHIFT+C            查找修改的文件（Recent Changes）
CTRL+E                 最近打开的文件
F3                     向下查找关键字出现位置
SHIFT+F3               向上一个关键字出现位置
F4                     查找变量来源（跳转到定义处编辑）
CTRL+ALT+F7            选中的字符查找工程出现的地方（Show Usages）
CTRL+SHIFT+O           弹出显示查找内容（该键位可能为自定义 keymap，以具体版本为准）
```

导航类快捷键的典型配合方式：

```text
Ctrl+Shift+F  → 全工程搜文本 → 选中结果回车 → 跳到目标文件
Ctrl+Alt+F7   → 光标在方法上 → 弹出所有调用点 → 逐个查看
Ctrl+H        → 打开类型继承树，判断该类的父类/子类关系
Ctrl+F12      → 查看当前文件结构，快速跳到某个方法
```

## 五、自动代码

```text
ALT+回车             导入包, 自动修正
CTRL+ALT+L           格式化代码
CTRL+ALT+I           自动缩进
CTRL+ALT+O           优化导入的类和包
ALT+INSERT           生成代码(如 GET, SET 方法, 构造函数等)
CTRL+E               最近更改的代码
CTRL+SHIFT+SPACE     自动补全代码
CTRL+空格            代码提示
CTRL+ALT+SPACE       类名或接口名提示
CTRL+P               方法参数提示
CTRL+J               自动代码（Live Template 列表）
CTRL+ALT+T           把选中的代码放在 TRY{} IF{} ELSE{} 里
```

关于 `Alt+回车`：它是 IDEA 里使用频率最高的按键之一。光标处出现问题（红波浪线）时按它，IDEA 会给出可一键修复的选项（导入缺失的类、修正类型、添加 `final`、把语句转成 lambda 等）；光标处没有问题时，它也会提供可优化项（例如「抽取为局部变量」「替换为 StringBuilder」）。

## 六、复制 / 编辑类快捷方式

```text
CTRL+D    复制行
CTRL+X    剪切, 删除行
```

`Ctrl+X` / `Ctrl+D` 在**没有选中内容**时作用的是整行，这是 IDEA 与多数编辑器不同的地方（很多编辑器没有选区时剪切/复制的是光标所在词）。另有常用组合：`Ctrl+Y` 删除整行、`Ctrl+Shift+Enter` 补全语句并换行（以具体版本为准）。

## 七、其他快捷方式

```text
CIRL+U               大小写切换（Toggle Case）
CTRL+Z               倒退（Undo）
CTRL+SHIFT+Z         向前（Redo）
CTRL+ALT+F12         资源管理器打开文件夹（Show in Explorer/Finder）
ALT+F1               查找文件所在目录位置
SHIFT+ALT+INSERT     竖编辑模式（列选择 / Column Selection Mode）
CTRL+/               注释 //
CTRL+SHIFT+/         注释 /**/
CTRL+W               选中代码，连续按会有其他效果
CTRL+B               快速打开光标处的类或方法
ALT+ ←/→             切换代码视图
CTRL+ALT ←/→         返回上次编辑的位置
ALT+ ↑/↓             在方法间快速移动定位
SHIFT+F6             重构-重命名
CTRL+H               显示类结构图
CTRL+Q               显示注释文档
ALT+1                快速打开或隐藏工程面板
CTRL+SHIFT+UP/DOWN   代码向上/下移动
CTRL+UP/DOWN         光标跳转到第一行或最后一行下
ESC                  光标返回编辑框
SHIFT+ESC            光标返回编辑框, 关闭无用的窗口
F1                   帮助（千万别按, 很卡!）
CTRL+F4              非常重要（关闭当前标签页，下班都用）
```

补充说明：

- **列选择模式**（`Shift+Alt+Insert`）：进入后光标变为列选区，可对多行同一位置同时编辑（也可用 `Alt+鼠标拖拽`）。批量加前缀/改缩进/改分隔符时极其高效。
- **`Esc` 与 `Shift+Esc`**：前者把焦点从工具窗口/弹窗拉回编辑器；后者还会顺手关掉工具窗口，是保持界面干净的利器。
- **`F1` 千万别按**：IDEA 的帮助文档会触发联网/索引行为，响应很慢。
- **`Ctrl+F4` 关闭当前编辑器标签**：这是最常用的「清理现场」操作，写代码时保持只留当前文件。

## 八、IDEA 内存优化（vmoptions）

因机器本身的配置而配置：

```text
\IntelliJ IDEA 8\bin\idea.exe.vmoptions
```

```text
-Xms64m
-Xmx256m
-XX:MaxPermSize=92m
-ea
-server
-Dsun.awt.keepWorkingSetOnMinimize=true
```

逐项解释：

| 参数 | 含义 |
| --- | --- |
| `-Xms64m` | JVM 初始堆大小 |
| `-Xmx256m` | JVM 最大堆大小，决定 IDEA 能吃多少内存 |
| `-XX:MaxPermSize=92m` | 永久代（方法区）上限，**旧版本（JDK 7 及以前）参数**，JDK 8 起被 Metaspace 取代，此参数会被忽略 |
| `-ea` | 开启断言（assert）检查，便于早期发现内部状态异常 |
| `-server` | 使用 Server VM，偏向长时间运行与 JIT 优化 |
| `-Dsun.awt.keepWorkingSetOnMinimize=true` | 窗口最小化时不释放工作集内存，避免切回来时卡顿 |

现代版本的注意事项（以具体版本为准）：

- 新版 IDEA 的配置文件不再是 `bin\idea.exe.vmoptions`，而是 64 位专用文件 `bin\idea64.exe.vmoptions`，并且可以通过菜单 `Help → Edit Custom VM Options...` 直接打开用户级配置（位于用户配置目录下），会覆盖安装目录里的同名文件；
- `-XX:MaxPermSize` 在 JDK 8 之后已失效，改为 `-XX:MaxMetaspaceSize`；
- 大型项目（Spring 全家桶、多模块）建议调大 `-Xmx`（例如 2048m~4096m），但**不要超过物理内存的一半**，否则会挤压操作系统与文件系统缓存；
- 除了堆，IDEA 的索引与搜索还依赖**文件系统缓存**与 CPU，安装在 SSD 上提升明显。

## 九、补充：运行、调试与版本控制常用键位

上面是原笔记整理的清单，下面补充一组日常同样高频的默认键位（Windows / Linux Default keymap，**以具体版本与当前 Keymap 为准**）：

```text
Shift+F10            Run（运行当前运行配置）
Shift+F9             Debug（调试启动）
Ctrl+F9              Build Project（编译工程）
F8                   Step Over（单步跳过）
F7                   Step Into（单步进入）
Shift+F7             Smart Step Into（智能进入，链式调用时可选进入哪一个）
F9                   Resume Program（继续运行到下一个断点）
Alt+F9               Run to Cursor（运行到光标处）
Ctrl+F8              Toggle Line Breakpoint（切换行断点）
Ctrl+K               Commit（提交）
Ctrl+T               Update Project（更新/拉取）
Ctrl+Shift+A         Find Action（按动作名搜索，等价于菜单 Help → Find Action）
连续按两次 Shift      Search Everywhere（全局搜索类、文件、动作、设置）
```

调试键位的实战配合：

- `F8` 用来逐行推进，`F7` 进入方法内部；遇到第三方库方法不想进，用 `F8` 跳过；
- `Alt+F9` 让程序直接跑到光标所在行，配合条件断点（断点上右键设置条件）可以省掉大量单步；
- 调试过程中可在 `Variables` 窗口右键变量修改值（Set Value），或用 `Evaluate Expression` 临时执行一段代码验证假设——**这是排查「为什么进不去这个分支」最快的方式**；
- `Ctrl+F9` 编译 + `Shift+F10` 运行是最基础的循环；改完代码若没生效，先确认是否触发编译（IDEA 的「自动构建」可在 `Settings → Build, Execution, Deployment → Compiler` 中开启）。

## 十、Keymap 的自定义与迁移

快捷键不满足习惯时可以改：

1. `Settings → Keymap`，左上选择父 Keymap（如 `Windows`、`Eclipse`、`macOS`）；
2. 搜索动作名（支持按快捷键反查），右键 → `Add Keyboard Shortcut` 绑定新键位；
3. 冲突时 IDEA 会提示已被哪个动作占用，可选择移除旧绑定；
4. 常用配置可 `File → Manage IDE Settings → Export Settings` 导出，团队共享同一套键位。

从 Eclipse 迁移过来的同学，可以先用 `Eclipse` keymap 过渡一周，再切回 Default——**因为大量 IDEA 的高级功能（重构、意图动作）只有 Default keymap 下才有配套的顺手键位**。导入 keymap 后建议再跑一遍「Key Promoter X」插件，让它在你用鼠标点菜单时提示对应快捷键，两三周就能形成肌肉记忆。

## 十一、常见问题与注意事项

1. **快捷键无效 / 被占用**：输入法（尤其中文输入法）、QQ/微信等软件会抢占 `Ctrl+Alt+L`、`Ctrl+Shift+F` 等组合。先关掉冲突软件，或在 `Settings → Keymap` 里重绑。
2. **不同 Keymap 键位不同**：从 Eclipse 迁来的同学可切换到 `Eclipse` keymap，但建议尽早适应 Default。
3. **自定义键位后忘记**：搜索动作名（`Ctrl+Shift+A`）比回忆键位可靠；也可以在 Keymap 里按快捷键反查动作（搜索框右侧的「按快捷键搜索」）。
4. **Tab 补全不展开**：Live Template 缩写需在正确上下文（例如 `psvm` 必须在方法体内）；模板可在 `Settings → Editor → Live Templates` 中自定义。
5. **格式化与导入冲突**：提交前统一执行 `Ctrl+Alt+L` + `Ctrl+Alt+O`，并开启 `Settings → Tools → Actions on Save` 的自动格式化/自动优化导入，避免代码风格噪音进入 diff。
6. **大文件/大项目卡顿**：优先调 `-Xmx`、把项目放 SSD、排除不需要索引的目录（右键目录 → `Mark Directory as → Excluded`），不要一味重启。
7. **快捷键只在本 IDE 生效**：VS Code 等其他编辑器需要单独配置 keymap 插件，不要照搬。

## 十二、记忆与练习方法

快捷键条目很多，死记硬背容易忘，可以按「一个动作链」来练：

1. **第一步只练导航**：`Ctrl+N`、`Ctrl+Shift+N`、`Ctrl+B`、`Ctrl+E`、`Ctrl+F12`、`Alt+1`。目标是「手不离键盘到达任意文件」。
2. **第二步练生成与修正**：`Alt+Enter`、`Alt+Insert`、`Ctrl+Alt+V`、`Ctrl+Alt+T`、`Tab`（Live Template）。目标是「让 IDE 替你写样板代码」。
3. **第三步练重构**：`Shift+F6`、`Ctrl+Alt+M`、`Ctrl+Alt+C`。目标是「改代码结构不靠全局替换」。
4. **第四步练调试**：`Shift+F9`、`F8`、`F7`、`Alt+F9`、`Ctrl+F8`。目标是「断点 + 求值解决线上逻辑问题」。
5. **全程配合双击 `Shift`**：遇到没记住的动作直接搜名字，用搜索结果反查键位。

练习时可以在 IDE 里打开 `Settings → Keymap`，把已掌握的动作标记/排序，剩下的重点突破；也可以用 Key Promoter X 插件在你点击菜单时弹出对应快捷键提示，形成「看到提示 → 下次用键盘」的反馈闭环。

## 十三、小结

IDEA 的快捷键可以按「四类」记忆：**补全与修正**（`Alt+Enter`、`Ctrl+Space`、`Ctrl+Shift+Space`、`Ctrl+P`、`Tab`）、**导航与查找**（`Ctrl+N`、`Ctrl+Shift+N`、`Ctrl+Shift+Alt+N`、`Ctrl+B`、`Ctrl+Alt+B`、`Ctrl+F/Ctrl+Shift+F`、`Ctrl+E`、`Ctrl+F12`、`Ctrl+H`）、**生成与重构**（`Alt+Insert`、`Shift+F6`、`Ctrl+Alt+V`、`Ctrl+Alt+T`、`Ctrl+Alt+L`、`Ctrl+Alt+O`）、**编辑与窗口**（`Ctrl+D`、`Ctrl+X`、`Ctrl+W`、`Ctrl+/`、`Esc/Shift+Esc`、`Ctrl+F4`、`Alt+1`）。先掌握「非常重要」和「最常用」两组，遇到没记住的动作就用双击 `Shift` 搜索，形成正向循环。内存方面，旧的 `idea.exe.vmoptions` 写法仍可参考，但现代版本请改用 `idea64.exe.vmoptions` 或 `Help → Edit Custom VM Options`，并注意 `-XX:MaxPermSize` 已被 Metaspace 取代。

## 相关笔记

- [gradle 下载](gradle%20%E4%B8%8B%E8%BD%BD.md)
- [gradle环境变量配置](gradle%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E9%85%8D%E7%BD%AE.md)
- [intellij idea-简介](intellij%20idea-%E7%AE%80%E4%BB%8B.md)
- [java-jvm 内存模型](java-jvm%20%E5%86%85%E5%AD%98%E6%A8%A1%E5%9E%8B.md)
- [java-oracle](java-oracle.md)
