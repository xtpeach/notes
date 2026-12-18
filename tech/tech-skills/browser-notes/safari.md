---
title: Safari
notebook: 专业技能
section: Browser
source: OneNote 本地全文索引导出
---

# Safari

> **一句话**：Safari 的兼容性问题本质是「iOS 版本问题」——iPhone 上所有浏览器共享 WebKit，所以测试主战场是 iOS 版本而不是浏览器品牌。

Safari

## 〇、全景：为什么 iOS 上只有 WebKit

```mermaid
flowchart TD
    A[苹果生态内的网页渲染] --> B[macOS Safari]
    A --> C[iOS Safari]
    A --> D[iOS 第三方浏览器<br/>Chrome / Edge / Firefox for iOS]
    A --> E[WKWebView<br/>App 内嵌网页]
    B --> F[WebKit 渲染 + JavaScriptCore]
    C --> F
    D -->|App Store 审核规则<br/>必须使用系统 WebKit| F
    E -->|与同版 Safari 同内核<br/>但 UA 与权限不同| F
    F --> G[同一个内核 = 同样的兼容性问题]
    G --> H[测试矩阵按 iOS / macOS 版本划分<br/>而不是按浏览器品牌]
    F --> I[Blink 分流：2013 后与 Chrome 各自演进<br/>差异逐年累积]
```

图解说明：

- **iOS 上所有第三方浏览器都被强制使用系统 WebKit**，所以「iPhone 上的 Chrome」内核就是当版 iOS 的 Safari，在哪个 App 里跑结果都一样。
- Safari 的兼容性问题实为 **iOS 版本问题**：WebKit 随系统更新走，没有独立升级通道，用户分散在多个 iOS 大版本上。
- 2013 年 Blink 从 WebKit 分流后两条引擎各自演进，「Chrome 能跑 Safari 就能跑」的假设早已不成立，caniuse 上 Safari 与 Chrome 是分列的。
- WKWebView 与 Safari 同内核但环境不同（UA 不含 `Version/x.x Safari`、部分能力不可用），排障顺序是「先 Safari 复现 → 再 WebView 对照 → 差异先查 UA 分流与权限」。

## 一、背景

Safari 是苹果公司开发的默认浏览器，2003 年随 Mac OS X 10.3（Panther）发布，2007 年 iPhone 问世后成为 iOS 系统默认浏览器。苹果在网页标准上长期扮演激进推动者（早年率先落地不少 CSS 与 HTML 新特性），但生态相对封闭，前端圈常说的「Safari 不支持某新 API」大多发生在 iOS 平台上。

一个必须先建立的认识：**iOS 上所有第三方浏览器（Chrome for iOS、Edge for iOS、Firefox for iOS 等）的渲染引擎都必须使用系统提供的 WebKit**——这是 App Store 审核规则的约束。所以「iPhone 上的 Chrome」内核其实就是当版 iOS 的 Safari，前端测试在哪个 App 里跑结果都一样。这决定了 Safari 兼容性测试的主战场是「iOS 版本」，而非浏览器品牌。

## 二、内核与 JS 引擎

### 2.1 WebKit 渊源

- **WebKit** 源自 KDE 的 KHTML/KJS：苹果 2001 年前后 fork 后大幅重写，2003 年随 Safari 1.0 问世，2005 年开源。它由渲染部分 **WebCore** 与 JS 引擎 **JavaScriptCore** 等组成，是 Safari 的技术底座。
- **Blink 分流**：2013 年 Google 从 WebKit fork 出 Blink 用于 Chrome/Opera。此后两条引擎各自演进：WebKit 保留多进程模型但实现路线独立（如早年 WebKit2 的进程架构、后来的智能防跟踪），Blink 走自己的标准节奏。二者差异逐年累积——**「Chrome 能跑，Safari 就能跑」这个假设从 2013 年起就不成立了**，caniuse 上 Safari 与 Chrome 是分列的。
- 苹果生态各处的 Web 视图同源：macOS 的 WKWebView、iOS 的 WKWebView（替代老 UIWebView）、Electron 之外的许多 Mac 应用内嵌浏览器，都与 Safari 共享 WebKit，**Safari 的问题大概率会在 App 内嵌 WebView 上复现**。

### 2.2 JavaScriptCore 与版本节奏

- Safari 的 JS 引擎是 **JavaScriptCore（JSC，历史代号 Nitro/SquirrelFish 系）**，与 V8 并列的主流引擎。新 ES 标准的实现时间线与 V8 不同，`Intl` 细节、新数组方法、正则 lookbehind 等特性常出现「V8 已支持、JSC 未支持」或相反的窗口期，涉及新特性时查 caniuse 的 Safari/Safari on iOS 两列。
- **版本与系统强绑定**：Safari 随 macOS/iOS 系统更新走，没有独立升级通道（macOS 上 Safari 更新含在系统更新中；iOS 上 WebKit 随系统更新）。这意味着用户群分散在多个 iOS 大版本上，测试矩阵要覆盖近几个 iOS 版本，具体支持情况以各版本官方发布说明为准。

```text
WebKit 家族结构与分支

                KDE KHTML / KJS（历史源头）
                          │
                   苹果 2001 前后 fork 并大幅重写
                          │
              ┌───────────▼───────────┐
              │        WebKit         │  2005 开源
              │  ┌─────────────────┐  │
              │  │ WebCore（渲染） │  │
              │  └─────────────────┘  │
              │  ┌─────────────────┐  │
              │  │ JavaScriptCore  │  │  Nitro / SquirrelFish 系
              │  └─────────────────┘  │
              └─────┬───────────┬─────┘
                    │           │
        2013 fork   │           │  WebKit2 多进程架构
                    ▼           ▼
            ┌───────────┐   ┌───────────────────────────┐
            │   Blink   │   │  Safari / WKWebView /     │
            │  (Chrome  │   │  iOS 全浏览器 /           │
            │  /Opera)  │   │  macOS App 内嵌 WebView   │
            └───────────┘   └───────────────────────────┘
             各自独立演进     智能防跟踪（ITP）等苹果策略
             差异逐年累积     版本随 macOS / iOS 系统更新
```

图解说明：

- WebKit = **WebCore（渲染）+ JavaScriptCore（脚本）**，源自 KDE 的 KHTML/KJS；苹果 fork 后重写并于 2005 年开源。
- Blink 是 2013 年从 WebKit fork 出去的分支，此后两条引擎**各自演进**，所以 caniuse 上 Safari 与 Chrome 必须分列查看。
- 苹果生态里 WebKit 无处不在：macOS Safari、iOS Safari、iOS 第三方浏览器、WKWebView、许多 Mac 应用内嵌浏览器——**Safari 的问题大概率会在 App 内嵌 WebView 上复现**。
- 「版本与系统强绑定」意味着没有像 Chrome 那样的独立升级通道，测试矩阵必须按 **iOS/macOS 版本** 铺开，而不是按浏览器版本。

## 三、开发者工具（Web Inspector）

### 3.1 开启与打开

1. 先开启「开发」菜单：Safari「设置（偏好设置）→ 高级」→ 勾选「在菜单栏中显示"开发"菜单」（Show Develop menu in menu bar）；
2. 打开检查器：页面内右键选「检查元素」，或按 `Option+Cmd+I`；
3. 「开发」菜单本身是调试开关集合：禁用缓存、禁用图片、禁用 JavaScript、禁用运行时元素检查限制、切换用户代理、忽略缓存刷新（`Option+Cmd+R`）等。

### 3.2 主要标签页

- **元素（Elements）**：DOM 树、样式（含伪元素与继承链）、盒模型、字体标签页；
- **控制台（Console）**：日志与报错，支持 `$0` 引用当前选中元素、`copy()` 等工具函数；
- **网络（Network）**：请求瀑布、请求/响应头与体、模拟离线与弱网；顶部「保留日志」开关在 SPA 路由跳转时保住跳转前请求；
- **源代码（Sources）**：断点、条件断点、事件断点、单步与监视；`debugger;` 语句同样生效；
- **时间轴（Timelines）**：录制脚本/渲染/布局耗时，定位长任务与掉帧，对应 Chrome 的 Performance 面板；
- **存储（Storage）**：Cookie、localStorage、sessionStorage、IndexedDB、Cache Storage 查看；
- **图层（Layers）**：合成层与 GPU 内存可视化，排查滚动卡顿、层爆炸；
- **无障碍（Accessibility）**：无障碍树审计，验证 VoiceOver 语义。

各标签名与分组随 Safari 版本演进略有差异，以所用版本界面为准。

```mermaid
mindmap
  root((Safari Web Inspector))
    看结构
      元素 Elements
      样式与继承链
      盒模型 字体
      存储 Storage
    看行为
      控制台 Console
      源代码 Sources
      条件断点 事件断点
      网络 Network
    看性能
      时间轴 Timelines
      图层 Layers
      GPU 内存
    看环境
      响应式设计模式
      开发菜单
      功能标志 Feature Flags
    无障碍
      Accessibility 树
      VoiceOver 语义
```

图解说明：

- 打开检查器的前置动作是**先在「设置 → 高级」里勾选显示「开发」菜单**，很多新手找不到工具就是卡在这一步。
- 「开发」菜单本身是**调试开关集合**：禁用缓存、禁用图片、禁用 JavaScript、切换 UA、忽略缓存刷新（`Option+Cmd+R`），比在面板里翻找更直接。
- **图层（Layers）** 是 Safari 排查滚动卡顿与「层爆炸」的专用面板，配合 Timelines 看脚本/渲染/合成三段占比；WebKit 的合成层策略与 Blink 不同，Chrome 的调优结论不能照搬。
- 元素、网络、存储面板的语义与 Chrome DevTools 基本对应，但标签名与分组随版本变化，**以所用版本界面为准**。

## 四、调试技巧

### 4.1 远程调试 iOS 真机与模拟器（核心技巧）

排查「手机上白屏、接口异常、样式错乱」的标准流程：

1. iPhone/iPad 上开启检查器：「设置 → Safari → 高级 → Web 检查器（Web Inspector）」打开；
2. 数据线连接 Mac（首次需在手机上信任此电脑）；
3. Mac Safari 的「开发」菜单下会出现设备名称，展开列出该设备 Safari 与各 App WebView 中打开的页面，点选即可在 Mac 的 Web Inspector 中检查手机页面；
4. 无真机时用 Xcode 的 iOS 模拟器：模拟器里的 Safari 同样出现在「开发」菜单中，流程一致。

这套「Mac 检查 iPhone」的能力是 Safari 生态独有（对应 Chrome 的 chrome://inspect 远程调试），跨端联调时必开。

```mermaid
sequenceDiagram
    participant M as Mac Safari（开发菜单）
    participant X as Xcode / USB
    participant I as iPhone 或 iOS 模拟器
    Note over I: 设置 → Safari → 高级 → 打开「Web 检查器」
    Note over I,X: 数据线连接，首次需在手机上「信任此电脑」
    I->>X: USB 连接
    X->>M: 设备出现在「开发」菜单
    M->>I: 展开设备，列出 Safari 与各 App WebView 中打开的页面
    M->>I: 点选目标页面
    I-->>M: 页面调试会话建立
    M->>I: Web Inspector 操作（元素/控制台/网络/时间轴）
    I-->>M: 实时 DOM、日志、请求与性能数据
    Note over M,I: iOS WebView 的报错只在真机远程调试的 Console 可见<br/>App 用户侧是静默失败
```

图解说明：

- 这条链路是 **Safari 生态独有**的跨端调试能力：Mac 的 Web Inspector 直接检视手机上的页面，等价于 Chrome 的 `chrome://inspect`。
- 三个前置条件缺一不可：手机上打开「Web 检查器」、数据线连接并**信任此电脑**、Mac 上已开启「开发」菜单；模拟器流程一致，可作为无真机时的替代。
- **iOS WebView 的报错只在真机远程调试的 Console 里可见**（App 用户侧是静默失败），所以「本地 Mac 上好好的」类问题一律要接真机看日志。
- App 内的 WebView 需以调试模式打包，且真机调试要在 Xcode 中允许；排查 WebView 与 Safari 的差异时先看 UA 分流与权限，最后才怀疑 WebKit 行为不同。

### 4.2 日常技巧

- **禁用缓存刷新**：「开发 → 禁用缓存」配合 `Option+Cmd+R`，排查静态资源更新不生效、Service Worker 缓存旧版本等问题；
- **响应式设计模式**：「开发 → 进入响应式设计模式」，模拟不同窗口尺寸、触屏交互与 UA；
- **保留日志**：Console 与 Network 面板都勾选保留（Preserve Log），调试跳转、登录回调类流程不丢现场；
- **实验性特性开关**：「开发 → 功能标志（Feature Flags）」可启停实验性 Web 特性（位置与名称随版本变化），用于提前验证新特性或临时绕过某特性的 Bug；
- **控制台定位 iOS 特有报错**：iOS WebView 的报错只在真机远程调试的 Console 里可见（App 用户侧是静默失败），「本地 Mac 上好好的」类问题一律接真机看日志。

## 五、常见问题与注意事项

以下是 Safari/WebKit 高频兼容性问题的清单，多数与 IE/Chrome 无关、为 Safari 独有：

1. **`-webkit-` 私有前缀**：部分新 CSS 特性先以 `-webkit-` 前缀提供（如 `-webkit-line-clamp` 多行省略、早期的 `-webkit-flex`）。多行省略的完整写法（`display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: n; overflow: hidden;`）至今仍是 Safari 系的必要写法。
2. **`new Date` 字符串解析**：`new Date("2024-01-01 10:00:00")` 这类带空格的非 ISO 格式在旧版 Safari 返回 `Invalid Date`（其他浏览器宽松解析）。统一用 ISO 格式 `new Date("2024-01-01T10:00:00")` 或显式 `new Date(2024, 0, 1, 10, 0, 0)`（注意月份从 0 起）。这是 Safari 端「日期功能直接不工作」的头号原因。
3. **`100vh` 与动态地址栏**：iOS Safari 顶部/底部工具栏动态收展，`100vh` 比可视高度大，页面底部被裁切。解法：`window.innerHeight` 动态设置、`min-height: 100dvh`（动态视口单位，新标准，以 iOS 版本支持为准）、或 CSS 变量 + `resize` 监听。
4. **软键盘与 `position: fixed`**：输入框聚焦弹起软键盘时，fixed 元素错位、页面可被整体拖动是老问题；常用 `visualViewport` API 监听视口变化做适配。
5. **点击与输入事件**：iOS 上动态插入的非交互元素上绑定 `click` 可能不触发（需加 `cursor: pointer` 或用 touch 事件）；表单的 `focus()` 必须发生在用户手势的同步调用栈内，异步唤起键盘会被拒绝。
6. **滚动体验**：旧 iOS 上 `overflow` 滚动容器默认无惯性，需 `-webkit-overflow-scrolling: touch`（新版本已默认流畅）；`body` 滚动锁定（弹窗背景不滚动）要用 `touchmove` 的 preventDefault 或锁 `position` 方案。
7. **音视频自动播放**：iOS 禁止无用户手势的自动播放，`video.play()` 返回的 Promise 常被拒绝，需在触摸/点击事件里触发；内联播放需 `playsinline` 属性（旧写法 `webkit-playsinline`），否则全屏接管。
8. **ITP 智能防跟踪**：Safari 的隐私策略限制第三方 Cookie、CNAME 伪装域名，并对 localStorage 设置「7 天不交互即清除」类策略（细节随版本调整）。依赖跨站会话与持久存储的 Web App 要做降级与到期重置设计。
9. **PWA 差异**：iOS 主屏 Web App 的存储隔离、推送通知（较新 iOS 版本才逐步支持，能力受限）与 Android Chrome 差异大，涉及 PWA 的项目要按 iOS 单独验收。
10. **交付纪律**：只要目标用户含苹果设备，就必须真机或模拟器回归；纯 Chrome 验证交付的移动端页面，遇到 iOS 用户问题只是时间问题。caniuse 上 Safari/Safari on iOS 两列应纳入需求评审的检查项。

```mermaid
flowchart TD
    A[页面在 iOS Safari 上出问题] --> B{是崩溃 / 重载?}
    B -->|是| C[超大图片解码<br/>iOS 内存上限远低于桌面<br/>查 Layers 面板 GPU 内存]
    B -->|否| D{症状类型}
    D -->|日期 Invalid Date| E[非 ISO 日期字符串<br/>统一 ISO 8601 或显式各字段]
    D -->|底部被裁切 / 高度不对| F[100vh 与动态工具栏<br/>用 visualViewport / 100dvh]
    D -->|输入时 fixed 元素错位| G[软键盘推起视口<br/>监听 visualViewport 变化]
    D -->|click 不触发| H[动态插入的非交互元素<br/>加 cursor:pointer 或用 touch 事件]
    D -->|focus 不弹键盘| I[focus 必须在用户手势同步栈内<br/>异步唤起被拒绝]
    D -->|视频不能自动播放| J[需用户手势触发<br/>内联播放加 playsinline]
    D -->|滚动无惯性| K[加 -webkit-overflow-scrolling: touch<br/>新版本已默认流畅]
    D -->|登录态丢失 / 第三方 Cookie 失效| L[ITP 智能防跟踪<br/>7 天不交互清除等策略]
    D -->|多行省略不生效| M[仍需 -webkit-box 写法<br/>加前缀解决不了行为差异]
    E --> N[caniuse 查 Safari 与 Safari on iOS 两列]
    F --> N
    L --> N
```

图解说明：

- Safari 侧的兼容坑大多**不是内核能力缺失而是行为差异**：日期解析、视口高度、事件时机、隐私策略，加 `-webkit-` 前缀解决不了任何一条。
- **日期解析是头号原因**：`new Date("2024-01-01 10:00:00")` 在旧版 Safari 返回 `Invalid Date`，统一用 ISO 格式或显式构造最省事。
- `100vh` 与动态地址栏、软键盘推起视口这两个坑同源——**iOS 的可视区域会随工具栏收展而变化**，用 `visualViewport` 动态校正比写死 vh 更稳。
- ITP 属于**每年都在收紧**的隐私策略，依赖跨站会话与持久存储的 Web App 必须做降级与到期重置设计，而不是假设 Cookie 长期有效。

## 六、iOS WebView 与混合开发补充

### 6.1 WKWebView：App 内的「半个 Safari」

iOS App 内嵌网页用的是系统 **WKWebView**（老的 UIWebView 已废弃移除），内核与同版本 Safari 相同但环境略有差异：

- UA 不同：WebView 的 UA 不含 `Version/x.x Safari` 标记，服务端按 UA 区分「真 Safari」与「App 内 WebView」时以此判断（标记随版本有变化，以实测为准）；
- 能力差异：部分 Safari 独有功能（某些分享、下载管理、扩展）在 WebView 中不可用；`WKScriptMessageHandler` 提供原生与 JS 的双向通信（对应安卓的 `addJavascriptInterface`）；
- 调试方式相同：Mac Safari「开发」菜单能看到 App 里的 WebView 页面（App 需以调试模式打包，真机调试需在 Xcode 中允许）。

混合开发排障的口诀：**先在 Safari 里复现 → 再到 WebView 里对照 → 差异点先查 UA 分流与权限差异，最后才怀疑 WebKit 行为不同**。

### 6.2 前端适配 iOS 的代码模式集

几个高频场景的标准写法（节选自常见兼容层实践）：

```javascript
// 1) 日期解析统一走 ISO/显式参数，杜绝 Safari Invalid Date
function parseDate(s) {
  return new Date(s.replace(' ', 'T'));   // "2024-01-01 10:00:00" → ISO 形态
}

// 2) 视口高度：用 visualViewport 动态校正 100vh 问题
const setVh = () => document.documentElement
  .style.setProperty('--vh', window.visualViewport
    ? visualViewport.height + 'px' : window.innerHeight + 'px');
visualViewport?.addEventListener('resize', setVh); setVh();
// CSS 侧改用 height: calc(var(--vh) * 100) 或直接 min-height: 100dvh（版本支持时）

// 3) 自动播放兜底：失败后挂到首次触摸
video.play().catch(() => {
  const kick = () => { video.play(); document.removeEventListener('touchstart', kick); };
  document.addEventListener('touchstart', kick, { once: true });
});
```

这类垫片建议集中放在统一的兼容模块里并注明针对的 iOS 版本区间，iOS 大版本升级后逐条复核是否仍必要。

### 6.3 macOS 侧的补充场景

- **Safari 扩展**：macOS 的扩展走 App Extensions 体系（Safari Web Extensions，兼容 Chrome 扩展 API 大部分接口），与 iOS 扩展共用一套打包机制；测试扩展行为与 Chrome 有出入时先看权限（host permissions）映射；
- **开发菜单的更多工具**：「开发」菜单里还有「显示 JavaScript 控制台」「显示页面资源」「显示 Web 检查器」等入口，以及「使用 ApplePay 沙盒测试」这类平台特性（以版本菜单为准）；
- ** certificates/证书问题**：内网自签证书在 Safari 上的信任链配置走「钥匙串访问」手动信任，与 Chrome/Firefox 的信任库关系也要注意（macOS 大版本后浏览器各自维护策略）。

### 6.4 测试矩阵建议

苹果设备驱动的前端项目，发布前至少覆盖：

```text
- 最新 iOS + 上一代 iOS 的 iPhone 真机各一台（Safari 直连 + 一个 App 内 WebView）
- 一台 iPad（分屏/浮窗下的视口行为）
- macOS 最新版 Safari + 开发菜单的响应式模式
- 如有弱网用户：Safari 的离线/慢速模拟跑一遍核心链路
```

预算有限时优先保证「最新 iOS Safari 真机」——iOS 用户升级率高，旧版本暴露面远小于 Android 阵营；具体取舍按产品的用户分布数据定。

## 七、性能与验收的 Safari 专项

### 7.1 性能验收要点

Safari 的性能画像与 Chrome 有几点系统性差异，验收时单独关注：

- **长任务与掉帧**：用 Web Inspector 的 Timelines 录制滚动/动画场景，观察「脚本」「渲染」「合成」三段的占比；WebKit 的合成层策略与 Blink 不同，`will-change`/大图层的收益要实测，不要照搬 Chrome 的调优结论；
- **内存**：iOS 上 WebView/Safari 可用内存远小于桌面 Chrome，`Layers` 面板看 GPU 内存、页面切后台再回来观察内存释放；图片解码是 iOS 内存大户，超大长图是移动端 Safari 崩溃（直接重载页面）的头号原因；
- **启动链路**：iOS 上首次访问的 DNS/TLS/主文档瀑布比桌面慢，关键 CSS 内联、预连接（`<link rel="preconnect">`）的收益更明显；
- **能耗**：macOS Safari 有能效标签，无谓的定时器/动画会显著耗电，「后台标签页的定时器被节流」在 Safari 中执行得更严格（后台 `setInterval` 暂停类行为随版本收紧），轮询类逻辑要兼容「切后台后再回来」的时间跳变。

### 7.2 版本升级的回归清单

iOS 大版本升级后（每年秋季），按此清单回归存量页面：

```text
1) 登录与 Cookie：登录态保持、第三方跳转回登录（ITP 每年都在收紧）
2) 表单：日期控件（input[type=date]）、文件上传、软键盘遮挡
3) 音视频：自动播放策略、内联播放、直播流（HLS 是 Safari 原生支持的协议）
4) 布局：底部安全区（env(safe-area-inset-*)）、100vh、横竖屏切换
5) 新 API 依赖：用到的较新 Web API 在新版是否变更行为（查 Release Notes 与 caniuse）
6) PWA/主屏 App：图标、启动画面、离线缓存是否仍正常
```

苹果每年 WWDC 后发布 Safari Release Notes（官方文档），升级前浏览一遍「已知问题与移除项」可以提前避开大坑；具体行为以当版实测为准。

### 7.3 常见误判澄清

- **「Safari 是小众浏览器」**：在北美/日本等市场 Safari 份额常居第二甚至与 Chrome 接近；面向 C 端的国际化产品，Safari 是一级兼容目标而非可选项；
- **「iOS 上用 Chrome 就测不了 Safari」**：iOS 全浏览器共享 WebKit，Chrome for iOS 的表现≈Safari；但反过来**桌面 Chrome 测不了 iOS Safari**（引擎与视口都不同），别被「都是 Chrome 图标」迷惑；
- **「加 -webkit- 前缀就能兼容」**：前缀只解决「实验期特性」的语法差异，解决不了行为差异（日期解析、事件时机、隐私策略）；兼容 Safari 靠的是 5.1~6.2 节那类逐项适配，不是批量加前缀。

### 7.4 各内核定位对比

| 浏览器 | 渲染引擎 | JS 引擎 | 进程模型 | 调试工具 | 差异化定位 |
| --- | --- | --- | --- | --- | --- |
| Safari（macOS/iOS） | WebKit | JavaScriptCore | 多进程（WebKit2） | Web Inspector（Mac 远程调试 iOS） | 苹果生态默认，iOS 上唯一内核，ITP 隐私策略 |
| iOS 第三方浏览器 | 系统 WebKit | JavaScriptCore | 同 iOS Safari | Mac Safari「开发」菜单 | 审核规则约束，表现 ≈ 同版 Safari |
| Chrome / Edge / Opera | Blink | V8 | 多进程 + 站点隔离 | DevTools（CDP） | 标准推动者，扩展与自动化生态最全 |
| Firefox | Gecko | SpiderMonkey | 多进程（Quantum / e10s） | Firefox DevTools | 独立内核，隐私优先，兼容性参照系 |

图解说明：

- Safari 的独特之处不在内核本身，而在于它**绑定了操作系统**：版本随 macOS/iOS 更新走，测试矩阵要按系统版本铺开。
- iOS 第三方浏览器因为被强制使用系统 WebKit，**测哪个 App 结果都一样**；反过来桌面 Chrome 测不了 iOS Safari（引擎与视口都不同）。
- JavaScriptCore 与 V8 的新特性落地节奏不同，`Intl` 细节、新数组方法、正则 lookbehind 等常出现支持窗口期差异，涉及新特性时查 caniuse 的 **Safari / Safari on iOS 两列**。
- 交付纪律：只要目标用户含苹果设备，就必须真机或模拟器回归；纯 Chrome 验证交付的移动端页面，遇到 iOS 用户问题只是时间问题。

## 八、小结

Safari 的技术底座是苹果系共享的 **WebKit + JavaScriptCore**，且因 iOS 的审核规则成为「iPhone 上唯一内核」，其兼容性问题实为「iOS 版本」问题。调试主路径：开启「开发」菜单 → `Option+Cmd+I` 打开 Web Inspector；移动端用 Mac Safari 远程调试真机与模拟器。高频兼容性坑集中在 `-webkit-` 前缀、非 ISO 日期解析、`100vh` 与动态工具栏、软键盘与 fixed、自动播放限制、ITP 隐私策略这几处；把「真机/模拟器回归 + caniuse 的 Safari 两列」纳入交付流程，即可规避绝大多数「Chrome 正常、iPhone 出问题」的事故。

## 相关笔记

- [chrome](chrome.md)
- [firefox](firefox.md)
- [ie](ie.md)
- [opera](opera.md)
