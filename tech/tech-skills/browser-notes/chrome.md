---
title: Chrome
notebook: 专业技能
section: Browser
source: OneNote 本地全文索引导出
---

# Chrome

> **一句话**：Chrome = Blink（渲染）+ V8（脚本）+ 多进程与站点隔离（安全），DevTools 是它对外暴露的「仪表盘」。

## 0. 全景图

```mermaid
flowchart TD
    A[输入 URL] --> B[浏览器进程<br/>UI / 地址栏 / 标签页]
    B --> C[网络服务进程<br/>DNS / TLS / HTTP / 缓存 / Cookie]
    C --> D[渲染进程<br/>Blink 解析 + V8 执行]
    D --> D1[HTML 解析 → DOM 树]
    D --> D2[CSS 解析 → CSSOM]
    D1 --> E[样式计算 Computed Style]
    D2 --> E
    E --> F[布局 Layout<br/>算出几何位置]
    F --> G[绘制 Paint<br/>生成绘制指令]
    G --> H[合成 Compositing<br/>分层 / 提交 GPU 进程]
    H --> I[GPU 进程<br/>光栅化并上屏]
    D -.->|JS 读写 DOM/CSSOM| E
    D -.->|重排/重绘触发| F
```

图解说明：

- 一条 URL 背后至少牵动 4 类进程：浏览器进程管 UI，网络进程管字节，渲染进程管解析与执行，GPU 进程管上屏。
- 渲染流水线是 **DOM + CSSOM → 样式 → 布局 → 绘制 → 合成** 的单向链条，JS 只能通过改 DOM/CSSOM 从中间「插队」，改完必然触发后续环节重跑。
- 改几何属性（宽高/位置）会触发 **重排 Layout**，只改颜色等外观属性只需 **重绘 Paint**，改 `transform/opacity` 只动合成层——这就是性能优化的全部抓手。
- 多进程与站点隔离的代价是内存：每个站点一个渲染进程，Chrome 内存占用高是架构选择的结果而非单纯泄漏。

## 1. 背景与定位

Google Chrome 是 Google 于 2008 年 9 月推出的一款跨平台网页浏览器，首个正式版面向 Windows 发布，随后扩展到 macOS 与 Linux，如今同时覆盖 Android、iOS 以及 ChromeOS。它在发布后很短的时间内就改变了浏览器市场的格局，把「多进程隔离」「沙箱」「独立标签页」「极简界面」「V8 高速 JavaScript 执行」等设计带入了主流。

理解 Chrome 必须先区分两个名字：

- **Chromium**：开源的浏览器工程，源码托管在 chromium.org 及其镜像仓库中，任何人都可以下载、修改、编译。Chromium 本身不含 Google 的品牌资源、专有编解码器、自动更新与部分 Google 服务集成。
- **Chrome**：Google 基于 Chromium 构建的正式产品，带品牌标识、自动更新、Google 账号同步、PDF 阅读器等附加能力。

两者共用同一套渲染引擎与同一套开发者工具（Chrome DevTools），因此在调试层面基本可以互相替代。Chrome 的发布采用固定的里程碑（milestone）节奏，每约 4 周推送一个正式版本，并行维护 Stable / Beta / Dev / Canary 四条通道，版本号与内核能力持续演进，**具体的菜单路径、快捷键与实验特性以具体版本为准**。

## 2. 内核与核心原理

### 2.1 Blink 渲染引擎

Chrome 的渲染引擎是 **Blink**。2013 年 Google 从 WebKit 分支（fork）出 Blink，原因是对 WebKit 的代码治理与架构方向有不同取舍；此后 Blink 与 WebKit 各自独立演进。

Blink 负责 HTML 解析、DOM 树构建、CSS 解析与样式计算、布局（layout）、绘制（paint）、合成（compositing）等整个渲染流水线。开发者工具里看到的「元素」面板，本质上就是对一个活的 DOM 树与 Computed 样式的检视。

### 2.2 V8 JavaScript 引擎

Chrome 的脚本引擎是 **V8**。它把 JavaScript 编译成机器码执行，采用「解释器 + 多级优化编译器」的混合架构：先由解释器快速启动并收集类型反馈，再由优化编译器对热点函数做投机优化，必要时发生去优化（deoptimization）回退。

V8 的影响远超浏览器：Node.js、Deno、Electron 以及大量服务端 JS 运行时都复用 V8，因此 Chrome 的 JS 行为（ES 特性支持进度、内存模型、`Error.stack` 格式）在很多环境下具有参考价值。

### 2.3 多进程架构与站点隔离

Chrome 是最早把「每标签页一个进程」做成默认行为的浏览器之一。典型进程分工如下：

| 进程 | 职责 |
| --- | --- |
| 浏览器进程（Browser） | 负责窗口、标签页、地址栏、书签等 UI，以及进程调度 |
| 渲染进程（Renderer） | 解析 HTML/CSS、执行 JS、排版绘制网页内容，运行在沙箱中 |
| GPU 进程 | 负责 GPU 加速与图形指令执行 |
| 网络服务进程（Network Service） | 统一处理 HTTP 请求、缓存、Cookie 存储 |
| 扩展进程（Extension） | 承载扩展的背景页与后台脚本 |
| 实用程序进程（Utility） | 音频、文件、代理等辅助能力 |

在此基础上，Chrome 实现了 **站点隔离（Site Isolation）**：不同站点（按 scheme + 注册域名划分）的内容被放进不同的渲染进程。其直接收益是安全隔离——一个站点的渲染进程即使被攻破，也无法读取另一站点的内存数据（这也是应对 Spectre 类侧信道攻击的重要缓解手段）；代价是进程数与内存占用上升。

打开任务管理器（`Ctrl + Shift + Esc`）可以直观看到每个标签页、扩展、GPU 占用的进程及其内存、CPU 指标，这是排查「Chrome 内存占用过高」的第一站。

```text
                    ┌──────────────────────────────────────┐
                    │        浏览器进程 (Browser)          │
                    │  窗口 / 标签页 / 地址栏 / 书签 / 调度 │
                    └───┬────────┬──────────┬─────────┬───┘
                        │IPC     │IPC       │IPC      │IPC
        ┌───────────────▼──┐ ┌───▼────────┐ ┌▼────────┐ ┌▼───────────┐
        │ 渲染进程 A       │ │ 渲染进程 B │ │GPU 进程 │ │网络服务进程│
        │ 站点 a.com       │ │ 站点 b.com │ │光栅化/合成│ │HTTP/缓存/  │
        │  Blink + V8      │ │ Blink + V8 │ │图形指令 │ │Cookie      │
        │ ┌──────────────┐ │ │ ┌────────┐ │ └─────────┘ └────────────┘
        │ │ 沙箱 Sandbox │ │ │ │ 沙箱   │ │
        │ └──────────────┘ │ │ └────────┘ │ ┌──────────┐ ┌──────────┐
        └──────────────────┘ └────────────┘ │扩展进程  │ │实用程序  │
        ▲ 站点隔离：不同站点 = 不同进程 = 内存不互通  │背景页    │ │音频/文件 │
        └────────────────────────────────────────┴──────────┴──────────┘
```

图解说明：

- 浏览器进程是「总指挥」，其余进程都通过 IPC 与它通信；任何渲染进程崩溃只会损失一个标签页，浏览器主进程与地址栏仍然可用，这就是「喔唷，崩溃了」不至于全局挂掉的原因。
- **站点隔离**把 `a.com` 与 `b.com` 放进两个渲染进程，两边内存物理不互通，一个站点被 XSS 攻破也读不到另一站点的 Cookie/令牌（同时也是 Spectre 类侧信道攻击的缓解手段）。
- 渲染进程跑在**沙箱**里：没有直接读写磁盘、访问任意网络端口的能力，必须经由浏览器进程代理，恶意网页因此难以直接落地为系统级破坏。
- 进程数多 = 隔离好但内存高；GPU 进程一旦异常（驱动问题），表现是「页面花屏/白屏但标签页没崩」，可用 `chrome://gpu` 与 `--disable-gpu` 验证。

## 3. 开发者工具（DevTools）总览

按 `F12` 或 `Ctrl + Shift + I`（macOS 为 `Cmd + Opt + I`）打开 DevTools。常用快捷键如下（**不同版本可能略有调整，以具体版本为准**）：

| 快捷键 | 作用 |
| --- | --- |
| `F12` / `Ctrl + Shift + I` | 打开或关闭 DevTools |
| `Ctrl + Shift + J` | 直接打开 Console 面板 |
| `Ctrl + Shift + C` | 进入元素拾取模式，鼠标悬停查看页面元素 |
| `Ctrl + Shift + M` | 切换设备模拟工具栏（Device Mode） |
| `Ctrl + P` 或 `Ctrl + Shift + P` | 打开命令菜单（Command Menu），DevTools 聚焦时可用 |
| `Ctrl + ]` / `Ctrl + [` | 在面板之间切换 |
| `F8` | 暂停 / 继续脚本执行 |
| `F10` | 单步跳过（Step over） |
| `F11` | 单步进入（Step into） |
| `Shift + F11` | 单步跳出（Step out） |

面板职责速览：

- **Elements（元素）**：查看与实时编辑 DOM 和 CSS，支持强制元素状态（`:hover` 等）、查看盒模型、编辑样式并实时预览。
- **Console（控制台）**：执行 JS、查看日志与错误、支持 `console.table`、断言与分组输出，还能筛选日志级别。
- **Sources（源代码）**：断点调试、查看源码映射（source map）、格式化压缩代码、Workspaces 本地文件映射、Snippets 片段。
- **Network（网络）**：查看请求瀑布流、请求头/响应体、耗时分布（Timing）、缓存命中情况，可导出 HAR。
- **Performance（性能）**：录制运行轨迹，查看火焰图（flame chart）、主线程任务、长任务与布局抖动。
- **Memory（内存）**：堆快照（heap snapshot）、分配时间线，用于定位内存泄漏。
- **Application（应用）**：管理 localStorage、sessionStorage、IndexedDB、Cookie、Cache Storage、Service Worker、Web App Manifest。
- **Security（安全）**：查看证书链、TLS 版本、混合内容问题。
- **Lighthouse**：对页面做性能、无障碍、最佳实践、SEO 的自动化审计并给出改进建议。

```mermaid
mindmap
  root((Chrome DevTools))
    看结构
      Elements 元素与样式
      Application 存储与 SW
      Security 证书与混合内容
    看行为
      Console 日志与报错
      Sources 断点调试
      Network 请求瀑布
    看性能
      Performance 火焰图
      Memory 堆快照
      Lighthouse 自动审计
    看环境
      设备模拟 Device Mode
      传感器 Sensors
      远程调试 chrome inspect
```

图解说明：

- 按「问题类型」选面板，比背快捷键重要：**长得不对 → Elements**，**跑得不对 → Sources/Console**，**加载不对 → Network**，**卡 → Performance/Memory**。
- 五个高频面板（Network、Sources、Performance、Memory、Application）覆盖了绝大多数前端排障场景，其余面板属于特定场景的补充。
- 面板之间不是孤立的：Elements 里选中元素后 Console 的 `$0` 可直接引用它，Network 里右键可「复制为 cURL」把请求搬到终端复现。
- 面板名称、位置与快捷键随版本调整，遇到找不到的入口先用 `Ctrl + Shift + P` 命令菜单搜关键词（**以具体版本为准**）。

## 4. 调试技巧

### 4.1 元素与样式

- 用 `Ctrl + Shift + C` 拾取元素，或在页面上右键选择「检查」。
- 选中元素后在 Styles 面板可直接改 CSS 值；勾选 `:hov` 可强制 `:hover`、`:focus`、`:active` 等伪类状态，用于调试悬停样式。
- 看到被划掉的样式说明被优先级更高的规则覆盖；借助 Computed 面板可以查看最终生效值及来源。
- 元素面板支持直接编辑 HTML 结构（右键 → Edit as HTML），便于快速验证结构改动。

### 4.2 断点调试

- 在 Sources 面板点击行号设置断点；右键行号可添加**条件断点**（表达式为真时才停）和 **Logpoint**（不暂停执行，直接打印日志）。
- 支持 DOM 断点（节点属性变化、子节点增删）与事件监听器断点（Event Listener Breakpoints）。
- 遇到第三方库代码时，可右键函数或脚本选择「Blackbox」，调试时自动跳过。
- 压缩后的线上代码建议配合 source map 使用；没有 source map 时可点击左下角 `{}` 按钮做美化格式化（Pretty print）。

### 4.3 网络调试

Network 面板常用的几个开关：

- **Disable cache**：勾选后刷新页面时强制走网络，用于排查缓存导致「改动不生效」。
- **Preserve log**：保留跨页面的日志，跳转或刷新时不清空，便于跟踪登录跳转链路。
- **网络限速（throttling）**：可模拟 Slow 3G / Fast 3G / Offline，检验弱网下的加载体验。
- **筛选栏**：按类型（XHR/Fetch、JS、CSS、Img、WS 等）筛选，或用关键字、状态码过滤。
- **右键请求**：可以复制为 cURL / fetch / Node.js 代码，便于脱离浏览器复现请求。
- **Block request URL / Block request domain**：屏蔽某个资源，用于验证「去掉这个脚本/图片」后的表现。
- **导出 HAR**：把整个会话的请求导出成 HAR 文件，用于与同事交换分析。

```mermaid
flowchart TD
    A[「改了代码页面没变」] --> B[Network 面板勾选 Disable cache]
    B --> C[Ctrl+Shift+R 强制刷新]
    C --> D{关键资源状态?}
    D -->|disk cache / memory cache| E[仍是本地缓存<br/>检查是否强刷成功]
    D -->|304| F[协商缓存<br/>看 ETag / Last-Modified 是否随新版更新]
    D -->|200| G[已拉到新资源]
    E --> H[清缓存或勾 Disable cache 后重试]
    F --> I[服务端缓存头没随发布更新]
    G --> J{页面行为还是旧的?}
    J -->|是| K[查 Service Worker<br/>Application → Unregister]
    J -->|是| L[无痕模式复现<br/>排除扩展脚本缓存]
    K --> M[修复：更新 SW 版本号 / skipWaiting]
    L --> N[定位到具体扩展后禁用]
```

图解说明：

- 判断顺序是「**先看资源状态码，再怀疑页面逻辑**」：`(memory cache)`/`(disk cache)` 说明根本没发请求，`304` 说明请求发了但服务端认为没变，`200` 才是真拿到了新文件。
- 三层缓存分别对应三层责任：**浏览器本地缓存**（前端/用户侧）、**协商缓存**（服务端 ETag/Last-Modified 策略）、**Service Worker / 扩展**（应用层拦截）。
- Service Worker 是最常见的「资源明明 200 了但页面还是旧的」元凶，因为它可以在 fetch 事件里自己返回旧响应。
- 用无痕模式（默认不载扩展）做一次对照，能快速把「扩展注入脚本导致行为陈旧」和「站点自身问题」分开。

### 4.4 性能与内存

- Performance 面板点击录制后操作页面，停止后查看 Main 主线程火焰图：红色三角表示长时间任务，Layout、Recalculate Style 等阶段一目了然。
- 关注 Core Web Vitals 相关指标：LCP（最大内容绘制）、INP（交互到下一次绘制）、CLS（累积布局偏移）。
- Memory 面板先记录堆快照，在做一轮「创建对象 → 释放对象」操作后记录第二份，用 Comparison 视图比较，找出只增不减的对象，是定位内存泄漏的标准套路。
- Console 面板里的 Performance monitor 可实时观察 JS 堆大小、DOM 节点数、事件监听器数量。

### 4.5 设备模拟

`Ctrl + Shift + M` 进入设备模式，可切换机型预设、调整视口尺寸、设置设备像素比（DPR）、覆盖 User-Agent、模拟触摸事件与网络限速。适合在没有真机的情况下快速验证响应式布局与移动端分支逻辑，但**不能完全替代真机测试**（尤其是滚动、性能与系统键盘行为）。

## 5. 命令行启动参数

日常调试中常用的 Chrome 启动参数如下（Windows 下为 `chrome.exe`，Linux/macOS 为 `google-chrome` / `chrome`，以下用占位写法）：

```bash
# 打开指定网址
chrome https://example.com

# 隐身模式：不保留浏览记录、Cookie 等
chrome --incognito

# 指定独立的数据目录（用户资料），用于多账号或避免污染现有配置
chrome --user-data-dir=/tmp/chrome-profile

# 打开远程调试端口，配合 Puppeteer / Playwright / CDP 客户端使用
chrome --remote-debugging-port=9222

# 无界面模式（新版 headless），常用于自动化截图与测试
chrome --headless=new --screenshot=/tmp/shot.png --window-size=1280,800 https://example.com

# 禁用 GPU 加速，排查图形渲染异常
chrome --disable-gpu

# 禁用全部扩展，排查扩展导致的页面异常
chrome --disable-extensions

# 启动后自动为每个标签页打开 DevTools
chrome --auto-open-devtools-for-tabs

# 指定代理服务器
chrome --proxy-server=http://127.0.0.1:8080

# 覆盖 User-Agent
chrome --user-agent="Mozilla/5.0 (Custom UA)"
```

> 注意：`--no-sandbox`、`--disable-web-security`、`--allow-file-access-from-files` 这类参数会显著削弱浏览器安全边界，仅限本地临时排查使用，**不要用于日常浏览或生产环境**。

## 6. chrome:// 内部页面

Chrome 提供了一批以 `chrome://` 开头的内部页面，是排查问题的重要入口：

| 地址 | 用途 |
| --- | --- |
| `chrome://version` | 查看版本号、命令行参数、可执行文件路径 |
| `chrome://settings` | 设置主页 |
| `chrome://extensions` | 扩展管理，可开启开发者模式 |
| `chrome://flags` | 实验性特性开关（改前务必记录原值） |
| `chrome://gpu` | 查看 GPU 加速与驱动状态 |
| `chrome://inspect` | 远程调试入口，可检查其他设备与页面 |
| `chrome://policy` | 查看企业策略生效情况 |
| `chrome://components` | 组件版本与手动更新 |
| `chrome://crashes` | 崩溃记录 |
| `chrome://net-export` | 导出网络日志（历史版本的 `chrome://net-internals` 能力已被拆分，**以具体版本为准**） |

在地址栏输入 `chrome://about` 可以列出当前版本支持的全部内部页面。

## 7. 典型示例

### 示例一：定位「改了代码页面没变」

1. 打开 DevTools → Network 面板，勾选 **Disable cache**。
2. 按 `Ctrl + Shift + R` 强制刷新（跳过缓存）。
3. 查看关键静态资源的状态码：`(disk cache)` / `(memory cache)` 说明仍是缓存，200 说明重新拉取，304 说明走了协商缓存。
4. 若仍是旧内容，检查响应头 `Cache-Control`、`ETag`，以及是否被 Service Worker 拦截（Application → Service Workers）。
5. 若资源正常但页面行为仍是旧的，多半是 Service Worker 或扩展脚本缓存，可临时在 Application 面板点击 Unregister 注销 Service Worker 验证。

### 示例二：断点调试异步逻辑

1. Sources 面板找到对应脚本（若无 source map，点 `{}` 格式化）。
2. 在可疑行点击设置断点；需要条件时右键 → Add conditional breakpoint。
3. 触发页面操作，执行到断点处暂停。
4. 用 `F10` 单步跳过、`F11` 进入函数、`Shift + F11` 跳出；右侧 Scope 面板查看当前作用域变量。
5. 在 Console 里可直接访问当前暂停位置的变量做验证。
6. 调试结束按 `F8` 继续执行。

### 示例三：用 CDP 做自动化

```bash
# 启动带调试端口的 Chrome
chrome --headless=new --remote-debugging-port=9222 --user-data-dir=/tmp/cdp-profile https://example.com

# 查看可调试目标（需本机访问）
curl http://127.0.0.1:9222/json/version
curl http://127.0.0.1:9222/json/list
```

拿到 `webSocketDebuggerUrl` 后即可用 Puppeteer、Playwright 或任意 WebSocket 客户端接入，通过 Chrome DevTools Protocol 控制页面、截图、采集性能数据。

```mermaid
sequenceDiagram
    participant S as 启动参数
    participant C as Chrome(headless)
    participant T as 自动化客户端
    Note over S,C: chrome --headless=new --remote-debugging-port=9222
    C->>C: 监听 127.0.0.1:9222
    T->>C: GET /json/version
    C-->>T: webSocketDebuggerUrl
    T->>C: WebSocket 握手
    C-->>T: 连接建立
    T->>C: Target.createTarget {url}
    C-->>T: targetId
    T->>C: Page.navigate / Runtime.evaluate
    C-->>T: 结果事件
    T->>C: Page.captureScreenshot
    C-->>T: base64 图片
```

图解说明：

- `--remote-debugging-port` 只是把 Chrome 变成一个「可被程序驱动的服务」，真正的控制协议是 CDP（Chrome DevTools Protocol），传输载体是 WebSocket。
- 端口默认只监听本机回环地址，**不要暴露到公网**：任何人都能通过该端口读取页面内容、执行脚本，等同于把浏览器交出去。
- `--user-data-dir` 必须指定独立目录，否则自动化会话会污染日常配置（书签、登录态、扩展），也可能因「另一个 Chrome 实例正在使用该配置」而启动失败。
- 同一套 CDP 也是 Puppeteer / Playwright 的底层，所以 DevTools 里能做的事（断点、Network 拦截、性能录制）自动化里几乎都能做。

## 8. 常见问题与注意事项

- **内存占用高**：先看任务管理器（`Ctrl + Shift + Esc`）里是哪个标签页或扩展占用；长期不关的标签页、内存泄漏的 SPA、大量图片视频是常见原因。排查内存泄漏用 Memory 面板的堆快照对比。
- **「喔唷，崩溃了」（Aw, Snap）**：单个标签页崩溃通常不影响其他标签页。多为渲染进程内存不足、GPU 驱动异常或网页自身脚本问题，可尝试禁用硬件加速、禁用扩展、更新浏览器或驱动。
- **跨域（CORS）报错**：这是浏览器的同源策略在起作用，不是浏览器缺陷。正确做法是服务端补齐 `Access-Control-Allow-Origin` 等响应头；用关闭安全检查的启动参数只是本地临时手段。
- **证书错误**：自签名证书会触发拦截页，切勿在生产环境点击「继续前往」。调试时可通过启动参数或 `chrome://flags` 临时放行。
- **扩展干扰**：出现难以解释的样式被改、请求被改写、页面被注入脚本，优先用无痕模式或 `--disable-extensions` 对比排查。
- **配置损坏**：书签丢失、启动崩溃时，可先用 `--user-data-dir` 指定一个全新目录验证是否与用户配置有关。
- **`chrome://flags` 里的实验项**可能随时被移除或变更，开启前记录默认值，出现异常后第一时间恢复。
- **无痕模式**并非完全匿名：它只是不把数据写入本机配置，下载的文件、书签、扩展等仍然保留，网络层面的可追踪性不受影响。
- **Headless 与有界面模式**在渲染与特性上仍有细微差异，做视觉回归或性能结论时尽量在两种模式下交叉验证。

## 9. 效率技巧

掌握一些 Console 与面板的内置能力，可以显著加快排查速度：

- **`$0`**：引用 Elements 面板中当前选中的元素；`$1`～`$4` 依次引用此前选中的元素。
- **`$()` / `$$()`**：分别是 `querySelector` 与 `querySelectorAll` 的简写，`$x()` 用于按 XPath 查询（这些是 DevTools 提供的便利函数，不是页面 JS 的标准 API）。
- **`copy()`**：把结果复制到系统剪贴板，例如 `copy(JSON.stringify(data))`。
- **`monitor(fn)` / `unmonitor(fn)`**：打印函数的每次调用及参数。
- **`monitorEvents(el, 'click')`**：监听并打印指定元素上的事件。
- **`getEventListeners(el)`**：查看元素上已绑定的事件监听器。
- **Snippets**：Sources 面板左侧的 Snippets 可保存常用调试脚本，随时运行。
- **Workspaces**：把本地目录映射进 DevTools，直接编辑并保存到磁盘文件。
- **Overrides（本地覆盖）**：在 Sources 的 Overrides 面板指定目录并授权后，可把线上资源替换为本地文件，无需改动服务器即可验证修复方案。
- **传感器模拟**：设备模式的 Sensors 面板可模拟地理位置、时区与设备朝向。
- **整页截图**：在命令菜单中搜索 screenshot 相关命令，可对可见区域或整页截图。
- **快捷键自定义**：DevTools 设置中可查看并调整键盘快捷键。

## 10. 与其他内核的差异点

Chrome、Edge、Opera 共享 Blink 内核，渲染与脚本行为高度一致；Firefox 使用 Gecko，Safari 使用 WebKit。因此在定位问题时可以按这个思路判断：

- **所有浏览器都出错**：大概率是代码逻辑、数据或服务端问题。
- **只有某一个内核出错**：大概率是特性支持差异（如某条 CSS 属性尚未实现）、边界行为差异（如日期解析、滚动惯性、字体渲染）或使用了厂商私有前缀。

跨浏览器兼容性的最佳实践是**特性检测（feature detection）**而不是**浏览器嗅探（user agent sniffing）**：用 `if (window.fetch)`、`CSS.supports()`、`'serviceWorker' in navigator` 这类判断决定分支，只有在确实无法特性检测时才退而使用 UA 判断。

| 浏览器 | 渲染引擎 | JS 引擎 | 进程模型 | 调试工具 | 差异化定位 |
| --- | --- | --- | --- | --- | --- |
| Chrome / Edge / Opera | Blink | V8 | 多进程 + 站点隔离 | DevTools（CDP） | 生态与标准推动者，扩展与自动化工具链最全 |
| Firefox | Gecko | SpiderMonkey | 多进程（Quantum/e10s） | Firefox DevTools（WebDriver BiDi / Marionette） | 独立内核，隐私优先，兼容性测试的参照系 |
| Safari | WebKit | JavaScriptCore | 多进程（WebKit2） | Web Inspector（Mac 远程调试 iOS） | 苹果生态默认，iOS 上唯一内核 |
| IE（已停止支持） | Trident | JScript / Chakra | 单进程多线程 | F12 工具 | 遗留内网兼容，Edge IE mode 承接 |

```mermaid
flowchart TD
    A[页面出问题] --> B{在哪些浏览器上出错?}
    B -->|所有浏览器都错| C[代码逻辑 / 数据 / 服务端问题<br/>不是浏览器问题]
    B -->|只有某一个内核错| D{哪个内核?}
    D -->|Blink 系<br/>Chrome/Edge/Opera| E[查特性支持度与 Blink 实现差异<br/>Blink 系内部差异多为扩展/策略]
    D -->|Gecko<br/>Firefox| F[查 -moz- / -webkit- 前缀与日期解析差异]
    D -->|WebKit<br/>Safari/iOS| G[查 -webkit- 前缀、100vh、ITP、日期解析]
    C --> H[Network 面板看响应 + Console 看报错]
    E --> I[用特性检测替代 UA 嗅探]
    F --> I
    G --> I
```

图解说明：

- **「所有内核都错」几乎总是服务端或数据问题**，只有单一内核错才是兼容性差异——这一条能挡掉大部分无谓的浏览器排查。
- Blink 系（Chrome/Edge/Opera）渲染与脚本行为高度一致，差异通常来自厂商定制层（扩展、策略、省流/拦截功能）而非内核。
- Gecko 与 WebKit 是两个独立内核，与 Blink 的差异会逐年累积；查某个特性是否支持时以 MDN 兼容性表 / caniuse 为准，不要凭「Chrome 能跑」推断。
- 结论落到写法上就是**特性检测优先**：`CSS.supports()`、`'x' in navigator`、try-catch 包裹新 API，比判断 UA 字符串更抗版本变化。

## 11. 小结

Chrome 的技术底座可以概括为三点：**Blink 负责渲染，V8 负责脚本执行，多进程 + 站点隔离负责安全与稳定**。日常开发中，DevTools 的 Network、Sources、Performance、Memory、Application 五个面板覆盖了绝大多数前端排障场景；命令行参数与 `chrome://` 内部页面则提供了更底层的控制与观测能力。掌握这两条主线，基本就能应对 Chrome 相关的各种调试与优化问题。

## 相关笔记

- [firefox](firefox.md)
- [ie](ie.md)
- [opera](opera.md)
- [safari](safari.md)
