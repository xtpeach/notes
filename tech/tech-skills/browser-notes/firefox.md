---
title: Firefox
notebook: 专业技能
section: Browser
source: OneNote 本地全文索引导出
---

# Firefox

> **一句话**：Firefox = Gecko（渲染）+ SpiderMonkey（脚本）+ Quantum 多进程与 Rust 化改造；它是主流浏览器里唯一的独立内核，兼容性测试绕不开它。

## 0. 全景图

```mermaid
flowchart TD
    A[输入 URL] --> B[父进程 / UI 进程<br/>窗口 标签页 地址栏 about: 页面]
    B --> C[网络栈 Necko<br/>DNS / DoH / TLS / HTTP / 缓存]
    C --> D[内容进程 content process<br/>独立进程，按站点分配]
    D --> D1[Gecko 解析 HTML → DOM]
    D --> D2[Stylo（Rust）并行样式计算]
    D1 --> E[布局 Layout / Reflow]
    D2 --> E
    E --> F[SpiderMonkey<br/>Baseline 解释 → IonMonkey/Warp 优化]
    F -.->|JS 改 DOM/CSSOM| D2
    E --> G[WebRender<br/>GPU 绘制管线]
    G --> H[合成上屏]
    B -.->|IPC 消息| D
    C -.->|IPC 消息| B
    D --> I[ETP 跟踪保护 / 指纹拦截<br/>在请求与脚本层拦截]
    I --> C
```

图解说明：

- Firefox 的内容（网页）跑在独立的 **content process** 里，与 UI 父进程通过 IPC 通信；一个页面卡死不再拖垮整个浏览器。
- **Stylo**（Rust 编写）把 CSS 样式匹配并行化，是 Quantum 重构里对大页面样式计算时间影响最大的一项。
- **WebRender** 把绘制与合成更多下放到 GPU，减少主线程负担；它也是显卡驱动异常时 Firefox 花屏/崩溃的怀疑对象。
- 隐私机制（ETP、指纹拦截）作用在**请求与脚本层**，会真实改变网络行为——排障时它和 DoH 都属于「先确认是否开启」的变量。
- JS 引擎 SpiderMonkey 与 V8 同为「解释器 + 多级优化编译器」架构，但 ES 新特性落地节奏、报错措辞、`Error.stack` 格式都可能不同。

## 1. 背景与定位

Firefox 是 Mozilla 基金会及其子公司 Mozilla Corporation 主导开发的开源网页浏览器，2004 年 11 月发布首个正式版 1.0。它的前身是 Netscape Communicator 中的 Mozilla 套件，继承了 Netscape 的历史代码与 Gecko 渲染引擎。

与由商业公司完全掌控的浏览器不同，Firefox 有几个鲜明的定位特征：

- **完全开源**：源码公开，接受社区贡献，决策过程相对透明。
- **隐私优先**：默认启用增强型跟踪保护（Enhanced Tracking Protection，ETP），内置指纹识别拦截与 DNS over HTTPS（DoH）。
- **独立内核**：坚持使用自研的 Gecko 引擎，不跟随 Blink/WebKit，是当前主流浏览器中唯一拥有独立内核与独立 JS 引擎的产品。这使它在兼容性测试中具有不可替代的参照价值。
- **高度可定制**：从工具栏布局、主题、容器标签页到 `about:config` 中的成千上万个首选项，都可以调整。

Firefox 的发行通道包括 Release、Beta、Developer Edition（开发者版，默认开启更多调试能力）与 Nightly（每夜构建），此外还有面向 Android 的移动版以及 iOS 版（iOS 版受系统限制使用 WebKit 内核，**与其桌面版行为存在差异**）。

## 2. 内核与核心原理

### 2.1 Gecko 渲染引擎

**Gecko** 是 Firefox 的渲染引擎，负责 HTML 解析、样式计算、布局、绘制与合成。它由 C++ 编写，历史上以「严格遵循标准」著称，在 CSS 与 DOM 标准的实现上常常是先行者。

Gecko 使用的是自研的排版与渲染模型，与 Blink 的实现路径差异明显，这也是同一份 CSS 在不同浏览器中表现不完全一致的根源之一。Firefox 中可以通过 CSS 私有前缀 `-moz-` 使用实验特性。

### 2.2 SpiderMonkey JavaScript 引擎

Firefox 的 JS 引擎是 **SpiderMonkey**，它是世界上最早的 JavaScript 引擎（可追溯到 Brendan Eich 的最初实现）。与 V8 类似，SpiderMonkey 也是多级架构：解释器（Baseline）先执行并收集反馈，IonMonkey 做优化编译，Warp 等后续优化手段持续演进。

**JavaScriptCore**（Safari）与 **V8**（Chrome/Edge/Opera）是另外两大引擎。三者在 ES 新特性的支持进度、错误信息措辞、`Error.stack` 格式、整数溢出与浮点行为等细节上都可能存在差异，跨浏览器测试时需要留意。

### 2.3 多进程与 Quantum 改造

早期 Firefox 是单进程架构，一个页面卡死可能导致整个浏览器失去响应。2017 年发布的 **Firefox 57（代号 Quantum）** 是一次里程碑式重构，引入了多项重大改进：

- **多进程架构（Electrolysis，简称 e10s）**：UI 进程与内容进程分离，网页内容运行在独立的 content process 中，UI 进程与网页互不阻塞。
- **Stylo**：用 Rust 编写的并行 CSS 样式计算引擎，可以利用多核并行完成样式匹配，大幅缩短大页面的样式计算时间。
- **WebRender**：基于 GPU 的渲染管线，把绘制与合成的更多工作下放到 GPU，减少主线程负担。
- 大量组件用 **Rust** 重写（如 Stylo、webrender），提升内存安全与并发能力。

内容进程数量由浏览器根据 CPU 核数自动选择，也可以在「设置 → 常规 → 性能」中手动调整（勾选「使用推荐的性能设置」后取消，再指定内容进程数）。进程越多隔离性越好但内存占用越高。

```text
Firefox Quantum 多进程模型（e10s）

┌──────────────────────────────────────────────────────────┐
│  父进程 / UI 进程（Parent）                               │
│  地址栏 · 标签页 · 书签 · 设置界面 · about:* 页面 · 扩展 UI │
└───┬──────────────┬──────────────┬───────────────┬────────┘
    │IPC           │IPC           │IPC            │IPC
┌───▼────────┐ ┌───▼────────┐ ┌───▼─────────┐ ┌──▼──────────┐
│content #1  │ │content #2  │ │content #3   │ │ GPU / RDD   │
│站点 A      │ │站点 B      │ │站点 C       │ │WebRender    │
│Gecko+Spider│ │Gecko+Spider│ │Gecko+Spider │ │媒体解码     │
│Monkey      │ │Monkey      │ │Monkey       │ └─────────────┘
│ ┌────────┐ │ │ ┌────────┐ │ │ ┌────────┐  │
│ │Stylo   │ │ │ │Stylo   │ │ │ │Stylo   │  │  ← Rust 并行样式
│ └────────┘ │ │ └────────┘ │ │ └────────┘  │
└────────────┘ └────────────┘ └─────────────┘
  ↑ 每个 content process 独立崩溃；UI 进程不受影响
  ↑ 进程数由 CPU 核数自动决定，可在 设置 → 常规 → 性能 手动调整
  ↑ 进程越多隔离越好、内存占用越高（存在明确的取舍）
```

图解说明：

- 与 Chrome 的「每标签页一进程 + 站点隔离」不同，Firefox 的 content process 数量是**有限的**（默认按核数取），多个站点可能共享一个进程，这是内存与隔离之间的折中。
- 单个 content process 崩溃表现为对应标签页「页面已崩溃」，UI、父进程与其他进程不受影响——若整个浏览器都无响应，那问题多半在 UI 进程或某个扩展。
- 内容进程数手动调高能提升隔离性但直接抬高内存；调低则相反。「性能明显下降」时既要看 `about:performance` 找拖后腿的标签页/扩展，也要回头确认进程数设置是否被调得过激。
- Stylo 与 WebRender 都是 Rust 重写组件，它们带来的内存安全与并发能力是 Quantum 的核心收益，也是版本升级后行为变化的可能来源。

### 2.4 隐私机制

- **增强型跟踪保护（ETP）**：分「标准」「严格」「自定义」三档，默认标准档已会拦截已知跨站跟踪器与社交跟踪器；严格档会拦截所有第三方 Cookie，可能导致部分站点登录异常。
- **指纹识别拦截（Fingerprinting）**：通过限制脚本读取高熵值的设备特征来降低被指纹识别的概率。
- **DNS over HTTPS（DoH）**：把 DNS 查询加密后经由 HTTPS 传输，避免 DNS 明文被网络中间人观察。可能在个别网络环境下造成解析异常，可在设置中随时关闭或改为「增强保护」模式。
- **容器标签页（Multi-Account Containers）**：在同一窗口内为不同标签页分配相互隔离的 Cookie 存储，常用于同时登录同一站点的多个账号。

```mermaid
flowchart LR
    A[页面发起请求 / 脚本读取设备特征] --> B{ETP 增强型跟踪保护档位}
    B -->|标准（默认）| C[拦截已知跨站跟踪器<br/>社交跟踪器]
    B -->|严格| D[拦截所有第三方 Cookie<br/>可能影响登录与支付]
    B -->|自定义| E[按类型逐项勾选<br/>Cookie / 跟踪脚本 / 指纹]
    C --> F[请求被阻断<br/>Network 面板可见被拦请求]
    D --> F
    E --> F
    A --> G{指纹识别拦截}
    G -->|开启| H[限制读取高熵值设备特征<br/>Canvas / 字体 / 时区等]
    A --> I{DNS over HTTPS}
    I -->|开启| J[DNS 查询加密走 HTTPS<br/>内网域名可能解析失败]
    F --> K[排障：先降档或对该站点单独关闭保护]
    H --> K
    J --> L[排障：关闭 DoH 或改「增强保护」]
```

图解说明：

- 三项隐私机制作用在不同层：**ETP 拦请求**、**指纹拦截限脚本读设备特征**、**DoH 改 DNS 解析路径**——症状不同，别混为一谈。
- 「页面在 Firefox 里登录失败 / 第三方资源没加载」优先怀疑 ETP 严格档；「内网域名解析不了」优先怀疑 DoH。
- 排障手段是**逐项降级对比**：把 ETP 调回标准档或对该站点单独关闭保护、看被拦请求列表，再确认是不是隐私机制导致，而不是直接下结论说页面有 Bug。
- 容器标签页只隔离 **Cookie 与存储上下文**，不提供网络层匿名性，也不等同于隐私窗口——这是最容易误解的一点。

## 3. 开发者工具总览

按 `F12` 或 `Ctrl + Shift + I` 打开开发者工具。常用快捷键（**随版本可能有调整，以具体版本为准**）：

| 快捷键 | 作用 |
| --- | --- |
| `F12` / `Ctrl + Shift + I` | 打开或关闭开发者工具 |
| `Ctrl + Shift + K` | 直接打开 Web Console |
| `Ctrl + Shift + C` | 打开 Inspector 并进入元素拾取模式 |
| `Ctrl + Shift + E` | 打开 Network 面板 |
| `Ctrl + Shift + M` | 进入响应式设计模式（Responsive Design Mode） |
| `Shift + F7` | 打开样式编辑器（Style Editor） |
| `F5` | 刷新页面 |
| `Ctrl + Shift + R` / `Ctrl + F5` | 强制刷新，绕过缓存 |
| `Ctrl + U` | 查看网页源代码 |
| `Ctrl + Shift + P` | 打开隐私窗口 |
| `Ctrl + Shift + Delete` | 打开「清除最近的历史记录」 |

面板职责：

- **Inspector（检查器）**：查看和编辑 DOM 与 CSS，支持盒模型可视化、网格（Grid）与弹性（Flexbox）布局的可视化叠加层，这对调试布局问题非常直观。
- **Console**：输出日志与错误、执行 JS、查看网络与安全提示。
- **Debugger**：断点、单步、作用域变量、监视表达式、事件监听器断点、黑盒化脚本。
- **Network**：请求列表、头信息、响应体、耗时、缓存状态、重新发送请求。
- **Storage**：Cookie、localStorage、sessionStorage、IndexedDB、Cache Storage。
- **Performance**：基于内置采样分析器（Profiler）录制，产出调用树（Call Tree）、火焰图（Flame Graph）与标记图表（Marker Chart）。
- **Memory**：堆快照与分配时间线，用于排查内存泄漏。
- **Accessibility**：可访问性树检查、对比度检查、键盘焦点顺序提示。
- **Application**：Service Worker、Web App Manifest、缓存。
- **Responsive Design Mode**：模拟不同设备视口、UA、DPR 与触摸。

```mermaid
mindmap
  root((Firefox 开发者工具))
    看结构
      Inspector 检查器
      Grid / Flexbox 叠加层
      Storage 存储
      Accessibility 无障碍
    看行为
      Console 控制台
      Debugger 调试器
      Network 网络
      Application SW 与缓存
    看性能
      Performance 采样分析器
      调用树 火焰图 标记图表
      Memory 堆快照
      about:profiling
    看环境
      响应式设计模式
      远程调试 about:debugging
      about:config 首选项
```

图解说明：

- Firefox 的 **Inspector 对现代布局最友好**：选中元素后 Grid 会画出网格线与轨道尺寸、Flex 会标出主轴/交叉轴，定位「为什么没对齐」比读 CSS 更快。
- **Performance 面板基于采样分析器**，录制开销低、可长时间录；产出调用树（看函数自身/总耗时）、火焰图（看调用栈宽度）、标记图表（看 Layout/Paint/GC 分布）三种视图。
- `about:profiling` 可以在不开 DevTools 的情况下录制当前标签页或整个浏览器，适合「问题只在日常使用中出现、开了工具就消失」的场景。
- 远程调试与自动化有三条路径：Marionette（Selenium/GeckoDriver 底座）、WebDriver BiDi（未来方向）、有限 CDP 兼容；**具体支持范围以官方说明为准**。

## 4. 调试技巧

### 4.1 布局调试

Firefox 的 Inspector 对现代布局提供了图形化辅助：选中元素后，Grid 容器会显示网格线与轨道尺寸，Flex 容器会显示主轴/交叉轴方向与子项尺寸。配合「Rules」面板里的 Flexbox/Grid 按钮开关叠加层，可以快速定位「元素为什么没对齐」的问题。

### 4.2 网络调试

Network 面板的常用手法与多数浏览器一致，但有几个 Firefox 特有的点：

- 面板顶部可以切换是否**禁用缓存（Disable Cache）**，以及是否**持久化日志（Persist Logs）**跨导航保留。
- 可按类型筛选（HTML/CSS/JS/XHR/Fonts/Media/WS 等），也可按域名、状态码过滤。
- 请求可「重新发送（Resend）」或「以 cURL 复制」，便于脱离浏览器复现。
- **HAR 导出**：右键请求列表可导出 HAR，或导入已有 HAR 做对比分析。

### 4.3 性能分析

Firefox 的性能工具基于采样 profiler，录制开销较低：

1. 打开 Performance 面板，点击「开始录制」。
2. 执行要分析的操作，然后停止。
3. 在「调用树」中看各函数的自身耗时与总耗时；在「火焰图」中看调用栈宽度；在「标记图表」中看 Layout、Paint、GC 等浏览器内部事件的分布。
4. 右键帧率图表可定位长卡顿对应的调用栈。
5. 录制结果可保存为文件，便于团队间分享分析。

此外，Firefox 提供了独立的 `about:profiling` 页面，可在不打开 DevTools 的情况下录制当前标签页或整个浏览器的运行状况。

### 4.4 远程调试与自动化

Firefox 的自动化与远程调试路径有三条：

- **Marionette**：Firefox 自研的自动化协议，Selenium 的 GeckoDriver 就是基于它实现的。
- **WebDriver BiDi**：由 W3C 推动的新一代双向协议，Firefox 支持较早，是未来的方向。
- **Remote Agent / CDP**：较新版本提供了 WebDriver BiDi 与有限 CDP 兼容能力，**具体支持的协议与版本以官方说明为准**。

调试移动端 Firefox：

1. 在 Android 设备上启用「USB 调试」。
2. 在桌面版 Firefox 打开 `about:debugging#/setup`，按提示连接设备。
3. 连接成功后即可在 `about:debugging#/runtime/this-firefox` 看到设备并附加调试器。

### 4.5 about: 内部页面

| 地址 | 用途 |
| --- | --- |
| `about:config` | 读写全部首选项（修改前务必记录原值） |
| `about:support` | 排障信息、已安装扩展、特性开关、关键配置快照 |
| `about:debugging` | 本机与远程调试入口 |
| `about:profiles` | 管理多个用户配置文件 |
| `about:performance` | 查看拖累性能的标签页与扩展 |
| `about:memory` | 内存占用明细 |
| `about:networking` | 网络状态、连接与 DNS 相关信息 |
| `about:serviceworkers` | 查看已注册的 Service Worker |
| `about:crashes` | 崩溃报告记录 |
| `about:preferences` | 打开设置页 |

`about:config` 中几个常被调整的项（**名称与默认值可能随版本变化**）：

```text
# 强制开启多进程（较新版本默认已开启）
browser.tabs.remote.autostart

# 媒体自动播放策略
media.autoplay.default

# 是否启用磁盘缓存
browser.cache.disk.enable

# WebDriver 自动化相关开关
dom.webdriver.enabled

# 最小 TLS 版本
security.tls.version.min
```

## 5. 典型示例

### 示例一：排查「Firefox 里样式正常、Chrome 里不对」

1. 在 Firefox 打开问题页面，`Ctrl + Shift + C` 拾取元素。
2. 在 Rules 面板确认哪些声明被划掉、哪些属性带有 `-moz-` 前缀或被 Firefox 不支持。
3. 打开「计算值（Computed）」面板，查看实际生效的属性值。
4. 若怀疑是某条 CSS 特性支持差异，可查阅 MDN 的兼容性表格（MDN 的 Browser Compatibility 数据是跨浏览器排查的首选参考）。
5. 对 CSS 特性做特性检测（feature detection）而非浏览器嗅探，是保证跨浏览器一致的根本手段。

### 示例二：清除顽固的站点数据

某个站点登录态错乱或 Service Worker 行为异常时：

1. 打开 Storage 面板，选中对应站点。
2. 依次展开 Cookie、Local Storage、Session Storage、IndexedDB、Cache Storage，右键删除相关条目。
3. 打开 Application 面板，取消注册该站点的 Service Worker。
4. 按 `Ctrl + Shift + Delete` 清理缓存（注意勾选范围，避免误删其他数据）。

### 示例三：用无界面 Firefox 做自动化

```bash
# 无界面模式（headless）
firefox --headless

# 截取网页截图（部分版本支持，具体参数以具体版本为准）
firefox --headless --screenshot /tmp/shot.png --window-size=1280,800 https://example.com

# 指定独立的用户配置文件，避免影响日常配置
firefox --profile /tmp/ff-profile

# 配合 geckodriver 使用 WebDriver
geckodriver --port 4444
```

## 6. 常见问题与注意事项

- **网页在 Firefox 中布局错乱**：优先怀疑使用了 Chrome 私有前缀（`-webkit-`）或浏览器嗅探逻辑；Firefox 对 `-webkit-` 有一小部分兼容别名，但不应依赖。
- **性能明显下降**：打开 `about:performance` 查看是否某个标签页或扩展占用过高；也可能是内容进程数量设置过多。
- **视频无法播放**：开源版 Firefox 可能缺少某些专有编解码器支持，需要确认版本是否包含 H.264/AAC 支持。
- **DoH 导致某些内网域名解析失败**：在设置中把 DoH 关闭或改为「增强保护」模式，并确认企业网络是否要求使用内部 DNS。
- **`about:config` 改坏**：改前记录原值；出现异常时可用安全模式（按住 Shift 启动）排查或新建配置文件。
- **启动卡顿、配置文件损坏**：可在 `about:profiles` 中新建配置文件验证，或备份后重置。
- **扩展与隐私设置的冲突**：严格档 ETP 会拦截更多第三方请求，部分站点（尤其是登录、支付）可能需要临时降档或对该站点单独关闭保护。
- **Firefox 的截图、屏幕阅读器、容器标签页等能力**与系统权限、Wayland/X11 环境相关，在 Linux 下表现可能与 Windows/macOS 不同。
- **iOS 版 Firefox 使用 WebKit 内核**，因此在 iOS 上测试并不能代表桌面版 Firefox 的渲染行为。

```mermaid
flowchart TD
    A[Firefox 上出问题] --> B{问题是 Firefox 独有?}
    B -->|Chrome 也错| C[代码 / 数据 / 服务端问题<br/>与内核无关]
    B -->|只有 Firefox 错| D{症状类型}
    D -->|布局错乱| E[查 -webkit- 前缀<br/>是否只写了私有前缀缺标准写法]
    D -->|日期 Invalid Date| F[非 ISO 日期格式解析差异<br/>统一 ISO 8601]
    D -->|登录失败 / 第三方资源没加载| G[ETP 严格档拦截<br/>降档或单站关闭保护]
    D -->|内网域名解析失败| H[DoH 干扰<br/>关闭或改「增强保护」]
    D -->|视频无法播放| I[开源版缺少专有编解码器<br/>确认 H.264/AAC 支持]
    D -->|性能明显下降| J[about:performance 找拖累的标签页/扩展<br/>并确认内容进程数设置]
    D -->|启动卡顿 / 配置异常| K[about:profiles 新建配置文件<br/>或 Shift 启动安全模式]
    E --> L[MDN 兼容性表核对特性支持度]
    F --> L
    L --> M[用特性检测替代 UA 嗅探]
```

图解说明：

- 第一分叉仍然是「**是不是 Firefox 独有**」：Chrome 也错的问题与内核无关，去查 Network 与服务端。
- Firefox 独有的问题里，「日期解析」和「`-webkit-` 前缀」是最高频的两类，且都源于「写法依赖了 Chrome 的宽松行为」。
- 隐私机制相关症状（登录失败、第三方资源缺失、内网域名解析失败）要先降级保护级别做对照，否则会误判为页面 Bug。
- `about:support` / `about:performance` / `about:debugging` / `about:profiles` 是排障四件套；改 `about:config` 前务必记录原值。

## 7. 扩展开发与附加组件调试

Firefox 的扩展（Add-on）采用 WebExtension API，与 Chrome 的扩展 API 高度相似，因此同一套扩展代码通常可以较小改动移植。调试流程通常是：

1. 打开 `about:debugging#/runtime/this-firefox`。
2. 点击「临时载入附加组件（Load Temporary Add-on）」，选择扩展目录下的 `manifest.json`。
3. 载入后可在同一页面看到扩展的背景脚本、弹出页面等入口，点击即可打开对应的调试工具。
4. 修改代码后点击「重新载入（Reload）」重新加载扩展；临时载入的扩展在浏览器关闭后会失效。

Mozilla 提供的 `web-ext` 命令行工具可以自动化上述流程（安装、运行、打包、代码检查），是扩展开发的常用配套工具，具体命令与参数以该工具的当前版本文档为准。

## 8. 容器标签页与多账号

Firefox 的「多账户容器（Multi-Account Containers）」把 Cookie 存储按容器隔离，一个站点可以在不同容器中同时登录不同账号：

1. 安装官方提供的「Multi-Account Containers」附加组件，或在部分版本中直接右键标签页选择「在容器中打开」。
2. 为不同用途建立容器，例如「工作」「个人」「购物」。
3. 右键链接选择「在容器标签页中打开」，该标签页即使用对应容器的 Cookie 与存储。
4. 可以为容器设置不同的颜色与图标，便于区分。

容器本质上是**同一浏览器内的多个独立 Cookie 上下文**，它不提供网络层面的匿名性，也不等同于隐私窗口。

## 9. 跨浏览器调试要点

由于 Firefox 使用独立内核，很多在 Chrome 中表现正常的页面在 Firefox 中可能出问题，常见根因包括：

- 使用了只有 Chrome 才支持的 API，或依赖了 Chrome 的实现细节。
- 样式只写了 `-webkit-` 前缀，缺少标准写法或 `-moz-` 前缀（对于已标准化的属性，直接写无前缀的标准写法即可）。
- 依赖了 UA 嗅探逻辑，UA 字符串格式或内容变化导致走错分支。
- 日期字符串解析差异：Firefox 与 Chrome 对非标准日期格式的宽容度不同，**推荐统一使用 ISO 8601 格式**（如 `2024-01-31T10:00:00Z`）或显式解析各字段。
- 滚动与视口行为差异，尤其是移动端视口高度与滚动容器嵌套的处理。

因此，兼容性测试应在 Firefox 上真实跑一遍，而不是只依赖 Chrome 模拟器。MDN 的浏览器兼容性表格是判断「某个特性 Firefox 是否支持」的首选参考。

## 9.1 各内核定位对比

| 浏览器 | 渲染引擎 | JS 引擎 | 进程模型 | 调试工具 | 差异化定位 |
| --- | --- | --- | --- | --- | --- |
| Firefox | Gecko | SpiderMonkey | 多进程（Quantum / e10s） | Firefox DevTools（Marionette / BiDi） | 独立内核、隐私优先、兼容性参照系 |
| Chrome / Edge / Opera | Blink | V8 | 多进程 + 站点隔离 | DevTools（CDP） | 标准推动者，扩展与自动化生态最全 |
| Safari | WebKit | JavaScriptCore | 多进程（WebKit2） | Web Inspector（Mac 远程调试 iOS） | 苹果生态默认，iOS 上唯一内核 |
| IE（已停止支持） | Trident | JScript / Chakra | 单进程多线程 | F12 工具 | 遗留内网兼容，Edge IE mode 承接 |

图解说明：

- Firefox 是主流浏览器中**唯一同时拥有独立渲染内核与独立 JS 引擎**的产品，因此任何兼容性测试矩阵里它都不可替代。
- 与 Blink 系的差异会随标准演进逐年累积，「Chrome 正常」不能外推到 Firefox；MDN 的浏览器兼容性表是判断「Firefox 是否支持某特性」的首选参考。
- 自动化路径上 Firefox 走的是 **Marionette / WebDriver BiDi**，与 Blink 系的 CDP 不是同一套协议，跨内核写自动化脚本时要注意驱动差异。
- iOS 版 Firefox 受系统限制使用 WebKit 内核，**在 iOS 上测 Firefox 并不代表桌面 Firefox 的渲染行为**。

## 10. 小结

Firefox 的技术关键词是 **Gecko + SpiderMonkey + 多进程 Quantum 架构 + Rust 化改造**；它的差异化优势在于独立内核与隐私保护能力，这也让它成为前端兼容性测试中不可跳过的一环。排查 Firefox 相关问题时，`about:support`、`about:performance`、`about:debugging` 与开发者工具的 Performance/Network/Inspector 面板是最常用的组合；而在调整 `about:config` 之前，务必先记录原值并理解其影响范围。

## 相关笔记

- [chrome](chrome.md)
- [ie](ie.md)
- [opera](opera.md)
- [safari](safari.md)
