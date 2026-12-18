---
title: Opera
notebook: 专业技能
section: Browser
source: OneNote 本地全文索引导出
---

# Opera

> **一句话**：2013 年起 Opera = 同版 Chromium + 一层会改写请求链路的定制功能；排障先关广告拦截/VPN/省流量，再按 Chrome 的方法处理。

Opera

## 〇、全景：内核变迁决定一切

```mermaid
flowchart TD
    A[Opera 12.x 及以前<br/>经典版] --> A1[Presto 排版引擎]
    A --> A2[Carakan JS 引擎]
    A1 --> A3[window.opera / -o- 前缀<br/>Dragonfly 调试器]
    A2 --> A3
    A3 --> A4[生态孤岛：网页只在 Opera 上坏]
    B[2013 年转向 Chromium<br/>15 起至今] --> B1[Blink 渲染引擎]
    B --> B2[V8 JS 引擎]
    B1 --> B3[DevTools / CDP / Chrome 扩展]
    B2 --> B3
    B3 --> B4[前端行为 ≈ 同版 Chrome]
    B4 --> B5[叠加 Opera 定制层]
    B5 --> C1[内置广告拦截]
    B5 --> C2[VPN / 省流量代理]
    B5 --> C3[GX 资源限制器]
    B5 --> C4[Opera Mini 服务端转码]
    C1 --> D[排障第一动作：全部关闭再复现]
    C2 --> D
    C3 --> D
    C4 --> D
```

图解说明：

- Opera 的历史分水岭是 2013 年：放弃自研 Presto/Carakan 转向 Chromium。**现代 Opera 的前端行为 ≈ 同版 Chromium**，老 Opera（12.x 及以前）则是完全不同的另一个世界。
- Presto 时代的代价是生态孤岛：独立 JS 引擎 + 私有 API（`window.opera`、`-o-` 前缀），开发者不愿单独适配，最终「只在 Opera 上坏」的页面越来越多。
- 转向 Chromium 后 Opera 坐享 DevTools、CDP、Chrome 扩展生态，但**在 Chromium 之上叠了一层会改写请求链路的定制功能**——这层才是现代 Opera 排障的重点。
- 判断用户是哪个 Opera 的唯一可靠线索是 UA：**有 `OPR/` → 现代 Chromium 系，有 `Presto` → 经典版**。

## 一、背景

Opera 是来自挪威的 Opera Software 公司（1995 年成立）开发的浏览器，是浏览器界公认的「功能发明者」：多标签页浏览、鼠标手势、快速拨号（Speed Dial）、内置搜索框、会话恢复、带宽压缩（Opera Turbo/省流量）等许多如今被 Chrome、Edge、国产浏览器广泛「致敬」的功能，最早都诞生于 Opera。它也曾以 Presto 时代的渲染性能与低内存占用著称。

2013 年是 Opera 历史的分水岭：放弃自研内核，全面转向 Chromium。今天无论桌面版还是移动版，Opera 都是「基于 Blink 引擎 + V8 引擎的 Chromium + 定制功能层」。理解这条内核变迁线，是理解 Opera 调试与兼容性问题的关键——**现代 Opera 的前端行为 ≈ 同版本 Chromium；老 Opera（12.x 及以前）则是另一个世界**。本文分别记录这两条线。

## 二、内核与版本线

### 2.1 Presto 时代（12.x 及以前）

- **Presto** 是 Opera 自研的排版引擎，配合自研 JS 引擎（早期 futhark，后为 Carakan）。它以激进的管线优化见长，内存占用低、渲染速度快，在拨号上网与弱网时代，「Opera 打开页面就是比别人快」是许多老用户的记忆。
- 标准支持一度领先：Opera 实验室较早在正式版本中带入了部分 CSS 新特性与 Acid2/Acid3 测试的高分。但 Presto 的代价是**生态孤岛**：JS 引擎独立、私有 API 独立，开发者不愿意单独适配，`window.opera` 私有对象、`-o-` 私有前缀、Opera 独有事件都是这一时代的产物。网页「只在 Opera 上坏」的问题越来越多。
- 12.16 是 Presto 稳定线的最后版本之一，即所谓「经典版 Opera」。在极老旧硬件与特定内网系统中偶有存量。

### 2.2 Chromium/Blink 时代（15 起至今）

- 2013 年起 Opera 基于 Chromium 重建：排版引擎换成 **Blink**，JS 引擎换成 **V8**，桌面版本号从 12.x 跳到 15+ 并随 Chromium 的节奏快速滚动。此后所有 Chromium 的能力（DevTools、扩展 API、新 Web 标准）Opera 坐享其成。
- `User-Agent` 随之改变：Presto 时代的 UA 含 `Opera/9.80 ... Presto/2.12` 字样，Blink 时代的 UA 形如 Chromium/Chrome，末尾带 `OPR/<版本>` 标记（移动版历史上用过 `OPiOS/`、`Mobile OPX/` 等，具体以版本为准）。服务端按 UA 分流时用 `OPR` 识别现代 Opera。
- 产品线概览：桌面版（Windows/macOS/Linux）、安卓版（Opera for Android）、主打弱网压缩的 Opera Mini（服务端转码/压缩架构，行为与普通浏览器差异较大）、面向玩家的 Opera GX（限 CPU/内存/带宽的特色版本）、以及集成 AI 能力的 Opera One 等。国内市场曾由「欧朋浏览器」代理运营。具体产品策略与发行细节以官方发布为准。

## 三、开发者工具与调试

### 3.1 DevTools：与 Chrome 同源

Chromium 化之后，Opera 直接集成 Chromium 的开发者工具（DevTools），使用体验与 Chrome 完全一致：

- 打开方式：**F12** 或 `Ctrl+Shift+I`（macOS：`Cmd+Option+I`）；`Ctrl+Shift+J` 直接打开 Console；页面元素右键「检查（Inspect）」可定位 DOM；菜单路径大致为「Opera 菜单 → 开发者 → 开发者工具」（不同版本菜单层级略有差异）。
- 主要面板（与 Chrome DevTools 同名同功能）：
  - **Elements（元素）**：DOM/CSS 查看、实时编辑、盒模型；
  - **Console（控制台）**：日志、报错、脚本执行；
  - **Sources（源代码）**：断点、单步、监视、条件断点、本地覆盖（Overrides）；
  - **Network（网络）**：请求瀑布图、限速模拟（Slow 3G 等）、禁用缓存、请求重放；
  - **Performance / Memory**：性能录制、火焰图、堆快照，定位卡顿与内存泄漏；
  - **Application（应用）**：Cookie、localStorage、IndexedDB、Cache Storage、Service Worker 管理；
  - **Lighthouse**：性能/可访问性/SEO 审计（随 Chromium 版本提供，面板入口以版本为准）。

也就是说，**Opera 的 JS 断点、性能分析、远程调试协议（CDP）等方法全部与 Chrome 通用**，可把 Chrome DevTools 的使用笔记直接复用，无需单独学习。

```text
现代 Opera 的分层结构（自下而上）

┌───────────────────────────────────────────────────────────┐
│  Opera 定制层（会改变请求链路 / 行为的部分）               │
│  ┌────────────┐ ┌─────────┐ ┌──────────┐ ┌──────────────┐ │
│  │ 内置广告拦截│ │ VPN/代理│ │ 省流量压缩│ │GX 资源限制器 │ │
│  │ EasyList   │ │出口切换 │ │服务端转码 │ │CPU/RAM/带宽 │ │
│  └────────────┘ └─────────┘ └──────────┘ └──────────────┘ │
├───────────────────────────────────────────────────────────┤
│  Chromium 层（与同版 Chrome 一致）                         │
│   DevTools / CDP / 扩展体系 / Web 标准支持 / 安全模型      │
├───────────────────────────────────────────────────────────┤
│  Blink 渲染引擎  +  V8 JS 引擎                             │
└───────────────────────────────────────────────────────────┘

  排障顺序：先怀疑最上面那层（定制功能）→ 再按 Chromium 通用方法处理
```

图解说明：

- 分层模型解释了为什么「Chrome 正常、Opera 异常」：底层 Chromium 相同，差异只能来自最上层的定制功能或用户装的扩展。
- 定制层的三类能力都会**改写请求链路**：广告拦截会直接取消请求，VPN/省流量会换出口甚至换响应内容，GX 限制器会压低 CPU/内存/带宽预算。
- 调试内网接口、验证 IP 归属、确认真实响应时**必须把定制层全部关闭**，否则看到的链路不是真实的。
- 因为底层相同，Opera 的断点、性能录制、CDP 远程调试方法可直接复用 Chrome 笔记，无需重复学习。

### 3.2 Opera 特有的调试干扰项

这是 Opera 调试笔记最有价值的部分——内置功能会悄悄改变请求链路，排障时必须先排除：

1. **内置广告拦截（ad blocker）**：地址栏左侧盾牌图标可查看拦截数、开关与白名单。它基于 EasyList 类过滤规则，**接口路径含 `ad`、`banner`、`analytics` 等词可能被误拦**，表现为 Network 面板请求直接取消、Console 显示被拦截。排查「资源/接口莫名没发出去」时第一步就是关掉它再复现。
2. **省流量/VPN 类功能**：Opera Turbo 式的流量压缩（含服务端代理转码）会改写资源与请求；内置 VPN（Proton 集成，版本相关）会把请求从代理出口发出。调试内网接口、验证 IP 归属、看真实响应时**全部关闭**，否则看到的请求链路不是真实的。
3. **UA 与设备模拟**：DevTools 的设备模拟与「开发 → 用户代理」切换即可验证服务端分流；注意现代 Opera UA 的 `OPR/xx` 标记不要被服务端正则漏判。

### 3.3 远程调试移动端

- **安卓版 Opera**：与 Chromium 体系一致，开启开发者选项后可通过 USB 用 `chrome://inspect` 类的远程调试入口（Chrome DevTools 通过 CDP 协议）连接调试页面与 WebView（需允许 USB 调试并信任，入口细节以版本为准）；
- **Opera Mini**：因服务端转码架构，页面在服务端渲染压缩后送达，客户端 DevTools 看到的不是完整原始页面，兼容性排查要在标准 Opera/Chrome 上先行，Mini 上重点验证「压缩降级后是否可用」；
- **Presto 时代的 Opera Dragonfly**：老 Opera 的内置调试器（ Opera 12 时代按 Ctrl+Shift+I 呼出，本质是远程加载的调试前端），已随内核退役，只在维护 12.x 经典版时才会遇到，知其名即可。

## 四、常见问题与注意事项

1. **兼容性判断顺序**：现代 Opera 出问题，先对照同版号 Chromium（看设置里的版本号）在 Chrome 上复现；Chrome 正常而 Opera 异常时，再排查 Opera 特有功能（广告拦截、VPN、省流量、GX 的资源限制器）的干扰。**不要再用 `window.opera` 或 `-o-` 前缀做浏览器判定**——那是 Presto 时代的遗物。
2. **老站点与经典版**：维护只适配 Opera 12 的老内网系统时，注意其 JS 引擎老（无现代 ES 语法）、CSS 私有前缀旧；验证需安装 12.x 经典版对照，且不要与新版混装默认浏览器设置。
3. **广告拦截误伤**：给接口/静态资源命名避开 `ad`、`banner`、`popup`、`tracker` 等敏感词；被误拦时把域名或路径加入浏览器拦截白名单（盾牌图标 → 站点设置），或由后端调整资源路径。
4. **扩展体系**：Blink 时代的 Opera 兼容 Chrome 扩展（Chrome Web Store 的扩展多数可直接装，官方另有 addons.opera.com 商店）；从 Presto 时代迁移过来的旧扩展（unite/widget 之类）早已不可用。
5. **自动更新与版本锁定**：Opera 更新随 Chromium 节奏很快，企业内如需锁定版本用官方离线安装包并按企业管理策略关闭自动更新（具体策略项以官方文档为准）；排障时先确认两端 Opera/Chromium 版本一致再比较行为。
6. **隐私与代理**：内置 VPN 是普通加密代理而非匿名工具，且默认按区域出口；在金融、政务等敏感内网环境按公司安全要求评估是否允许安装与开启。同步功能把书签等数据存于 Opera 账号服务端，涉密环境同样需评估。
7. **测试覆盖**：移动端注意区分 Opera（标准内核）与 Opera Mini（服务端转码）两条链路；目标用户在弱网地区时，Mini 上的降级表现要单独验收。

## 五、版本识别与调试实战

### 5.1 如何判断用户/环境用的是哪个 Opera

排查用户反馈时，第一步是把「他说用的 Opera」翻译成具体内核版本：

```text
Blink 时代桌面 UA 示例：
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)
  Chrome/120.0.0.0 Safari/537.36 OPR/106.0.0.0
                                            └─ OPR/ 后即 Opera 版本，对应同版 Chromium 能力

Presto 时代 UA 示例（仅老系统会见到）：
Opera/9.80 (Windows NT 6.1) Presto/2.12.388 Version/12.16
```

识别规则：UA 里**有 `OPR/`** → 现代 Chromium 系，按同版 Chrome 处理；**有 `Presto`** → 经典版，按 2013 年前的能力评估；移动端 UA 形态不同（含 `OPR/` 或历史 `OPiOS/` 标记），以实际抓包为准。服务端做浏览器统计时，别把 Opera 的 Chromium UA 当成 Chrome 完全合并——`OPR` 标记是区分产品线的唯一线索。

```mermaid
flowchart TD
    A[拿到一条 UA 字符串] --> B{含 Presto?}
    B -->|是| C[经典版 Opera 12.x<br/>Presto + Carakan]
    B -->|否| D{含 OPR/ ?}
    D -->|是| E[现代 Opera（桌面/安卓）<br/>Blink + V8]
    D -->|否| F{含 OPiOS / Mobile OPX ?}
    F -->|是| G[移动端 Opera 变体<br/>以实际抓包为准]
    F -->|否| H[其他浏览器<br/>不是 Opera]
    C --> C1[能力基线：2013 年前<br/>无现代 ES 语法 / 私有前缀 -o-]
    E --> E1[能力基线 = 同版本号 Chromium<br/>注意 OPR 与 Chrome 版本号不同步]
    G --> G1{是否 Opera Mini?}
    G1 -->|是| G2[服务端转码链路<br/>行为与普通浏览器差异大]
    G1 -->|否| G3[标准内核 按 Chromium 处理]
    C1 --> I[排障：装 12.x 经典版对照]
    E1 --> J[排障：同版 Chrome 复现 → 关定制功能]
    G2 --> K[排障：真机切极致省流模式验收]
```

图解说明：

- 判断顺序是先看 `Presto` 再看 `OPR`：**有 `Presto` 一律是经典版**，能力按 2013 年前评估，不要用现代 API 去推断它。
- 有 `OPR/` 说明是现代 Chromium 系，能力 ≈ 对应的 Chromium 版本；**Opera 版本号与 Chromium 版本号不是同一个数字**，比对行为时要以设置里显示的 Chromium 版本为准。
- 移动端 UA 形态多样（历史上有 `OPiOS/`、`Mobile OPX/` 等标记），判断链路类型时以实际抓包为准，尤其要区分**标准 Opera 与服务端转码的 Opera Mini**。
- 服务端统计与分流时不要把 Opera 的 Chromium UA 直接并入 Chrome——`OPR` 标记是区分产品线的唯一线索，漏判会让「只有 Opera 出问题」的反馈无法定位。

### 5.2 现代 Opera 的调试工作流（ checklist )

```text
1) 确认版本：菜单 → 关于 Opera，记下 Opera 与 Chromium 双版本号
2) 同版 Chrome 复现：问题在 Chrome 上出现吗？
   ├─ 出现 → 按 Chromium 通用问题处理（与 Opera 无关）
   └─ 不出现 → 进入 Opera 特有排查
3) 关内置功能复现：广告拦截关 → VPN 关 → 省流量关 → GX 限流器关
4) 看被拦请求：地址栏盾牌图标显示拦截数；DevTools Network 里被取消的请求
5) 扩展影响：无痕模式（默认不载扩展）复现，区分浏览器问题与扩展问题
6) 新旧配置隔离：新建用户目录（Opera 的「清理浏览器数据」或独立 profile）排除历史数据
```

绝大多数「只有 Opera 不行」的案例终点是第 3、4 步：内置广告拦截的规则误伤，或用户装了某个陈旧扩展。

### 5.3 广告拦截规则的坑：误拦接口的机理

Opera 内置拦截基于通用过滤规则（EasyList 生态），规则形如「URL 包含 `/ad`、`banner`、`analytics` 子串即拦」。因此：

- 接口路径 `/api/adverts/list`（本意是 advises/公告的缩写）会被拦——**命名接口与静态资源时避开这些子串**是最省事的预防；
- 判断某请求是否被浏览器侧拦截：Network 面板中该请求显示为取消/失败且无服务器响应；切换白名单后立刻恢复即确认；
- 企业内网系统被误拦时，让用户把域名加入站点白名单，或从服务端改名——不要指望说服用户关掉拦截。

```mermaid
flowchart TD
    A[某个请求/资源在 Opera 上没发出去] --> B[DevTools Network 面板看该请求状态]
    B --> C{请求状态?}
    C -->|被取消 / 失败且无服务器响应| D[怀疑客户端拦截]
    C -->|有状态码和响应| E[非拦截问题<br/>按 Chrome 通用方法排查]
    D --> F[地址栏左侧盾牌图标<br/>看拦截数与被拦规则]
    F --> G[关闭广告拦截后刷新复现]
    G --> H{恢复?}
    H -->|是| I[确认为误拦]
    H -->|否| J[继续排查 VPN / 省流量 / 扩展]
    I --> K{URL 含敏感词?}
    K -->|含 ad / banner / analytics / popup / tracker| L[服务端改名<br/>最省事的根治方案]
    K -->|不含| M[加站点白名单<br/>盾牌 → 站点设置]
    L --> N[纳入命名规范评审]
    M --> N
```

图解说明：

- 被浏览器侧拦截的请求在 Network 面板的典型特征是**请求被取消、完全没有服务器响应**；有状态码说明请求确实到了服务端，属于另一类问题。
- 规则按「URL 包含子串」匹配，所以 `/api/adverts/list`（本意是 advises/公告缩写）这类**命名撞词**的接口会被误伤，与代码逻辑无关。
- 两条修复路径的取舍：**服务端改名是根治**（对所有用户生效），白名单是止血（要逐个用户/域名配置，且会持续被规则更新打脸）。
- 预防胜于治疗：接口与静态资源命名时避开 `ad`、`banner`、`popup`、`tracker`、`analytics` 等过滤规则常见子串。

### 5.4 与国产/定制壳浏览器的关系

国内不少「定制浏览器」也基于 Chromium 且带自己的内核开关与广告过滤，行为与 Opera 类似（能力 ≈ 所基于的 Chromium 版本 + 厂商定制层）。排查思路完全通用：**先确认内核版本号，再按「同版 Chrome 是否复现 → 关定制功能 → 查厂商魔改点」的顺序走**。Opera 笔记的方法论可以平移到任何 Chromium 壳浏览器上。

### 5.5 无障碍与性能验收要点

- 性能验收与 Chrome 一致用 DevTools Performance/Lighthouse；Opera GX 的资源限制器（CPU/RAM/带宽上限）是它独有的变量，用户开着限流器时的「卡」先关限流再定性；
- 无障碍验收同样走 DevTools 的 Accessibility 面板与 Lighthouse 审计；Opera 不引入额外的无障碍实现，结论可从 Chrome 平移；
- 弱网地区项目如目标用户使用 Opera Mini，验收时用 Mini 的「极端省流」模式过一遍核心流程：服务端转码可能剥离 JS，页面要保证「无 JS 也能完成主流程或降级提示」。

## 六、Opera Mini 与弱网适配专题

### 6.1 Mini 的架构为什么特殊

Opera Mini（含早期「欧朋」手机版）的设计目标是 2G/低配功能机，采用**服务端转码架构**：页面请求由 Opera 的中转服务器代理抓取、渲染成压缩后的中间格式（obml 类私有格式）再下发到客户端显示。由此产生一系列与普通浏览器本质不同的行为：

- **JS 在服务端执行**：客户端拿到的多数情况下是「已渲染结果」，脚本交互能力受限（点击会回传服务端重新渲染），依赖客户端 JS 的 SPA 基本不可用；
- **看不到真实源码**：客户端审查元素看到的是中间格式；要看真实 DOM/请求需绕过压缩模式（新版 Opera for Android 的 Mini 模式可切换，或用桌面 UA 的「桌面版呈现」开关，入口随版本变化）；
- **位置信息、Cookie 等行为有服务端代理语义**：涉及登录态与隐私的功能要单独验证。

```mermaid
sequenceDiagram
    participant U as 用户手机 Opera Mini
    participant S as Opera 中转服务器
    participant W as 目标网站
    U->>S: 请求 http://example.com（2G 弱网）
    S->>W: 以服务器身份抓取原始页面
    W-->>S: 完整 HTML / CSS / JS / 图片
    S->>S: 服务端执行 JS 并渲染
    S->>S: 转码压缩为中间格式（obml 类）
    S-->>U: 下发压缩后的已渲染结果（体积小）
    U->>U: 显示；客户端 DevTools 看到的是中间格式
    U->>S: 用户点击
    S->>W: 服务端代为发起新请求
    W-->>S: 响应
    S-->>U: 重新渲染后下发
```

图解说明：

- Mini 的关键特征是**JS 在服务端执行**：客户端拿到的是「已渲染结果」，因此依赖客户端 JS 的 SPA 基本不可用，交互要回传服务端重新渲染。
- 因为架构是服务端代理，客户端看不到真实 DOM 与原始请求；要在 Mini 上验证，必须用真机切「极致省流」模式，桌面端无法模拟。
- 由此得出页面设计约束：**核心内容必须服务端可渲染**、主流程在无 JS 下可完成（表单靠服务端跳转而非 AJAX）、单页体积按百 KB 级预算。
- 登录态与位置信息走的是服务端代理语义，涉及会话与隐私的功能要单独验证，不能想当然按普通浏览器行为推断。

### 6.2 弱网页面的设计约束

目标用户可能走 Mini 链路时，页面设计遵守几条硬约束：

1. **核心内容服务端可渲染**：关键信息直接出现在 HTML 里，不依赖 JS 注入（Mini 模式下 JS 注入的内容可能不出现）；
2. **主流程降级可用**：查询、列表等只读流程在无 JS 下可完成；表单提交后靠服务端跳转而非 AJAX 刷新；
3. **资源克制**：图片懒加载 + 合适的压缩格式，单页体积按百 KB 级预算；Mini 的服务端本身会再压缩，但过大的页面会被截断或降级；
4. **验证方式**：真机装 Opera Mini，切「极致省流」模式走一遍核心路径；桌面端无法完全模拟其服务端行为，结论以真机为准。

### 6.3 弱网调试的通用手段

不限于 Mini，弱网优化与验证的常用工具链：

- DevTools Network 面板的限速预设（Slow 3G/Fast 3G）模拟高延迟低带宽；
- Lighthouse 的弱网性能评分（节流模拟）作为量化基线；
- 抓包工具（Charles/Fiddler/mitmproxy）做更真实的丢包/延迟整形；
- 服务端观察：压缩（gzip/brotli）是否生效、图片是否按需缩放、缓存头是否命中——弱网优化的收益大头在「少传字节」，前三种手段的对比数据直接指导资源瘦身。

## 七、隐私、安全与企业管理

### 7.1 内置功能的隐私语义

- **内置 VPN**：本质是浏览器内的加密代理（流量经 Opera/Proton 服务器中转），提升的是链路加密与出口切换能力，不是匿名；企业 DLP 视角它是「绕过出口审计的通道」，内网环境通常要求关闭；
- **广告拦截**：规则集本地更新，被拦域名统计在盾牌面板可见；拦截行为发生在客户端，服务端统计的「到达率」下降要与它区分（广告主侧看不到的曝光 ≠ 用户没打开页面）；
- **同步**：书签/密码/标签页经 Opera 账号云同步，密码本地加密传输但可被账号持有者导出——涉及公司资产的浏览器，密码管理走企业密码库而不是浏览器同步。

### 7.2 企业部署要点

- 用官方 MSI/离线包做标准化分发（Windows 企业部署常见做法），版本固定由 IT 控制更新节奏；
- 按官方企业管理文档配置策略（禁自动更新、禁 VPN/同步、统一主页等，策略项名称以对应版本的官方文档为准）；
- 与安全团队共同定义白名单场景：哪些内网系统允许用 Opera 访问、是否允许登录个人账号。

### 7.3 各内核定位对比

| 浏览器 | 渲染引擎 | JS 引擎 | 差异化能力 | 排障抓手 |
| --- | --- | --- | --- | --- |
| Opera（现代） | Blink | V8 | 内置广告拦截 / VPN / 省流量 / GX 限流 / Mini 转码 | 先关定制功能，再按同版 Chrome 处理 |
| Opera 12.x（经典） | Presto | Carakan | 私有 API `window.opera`、`-o-` 前缀、Dragonfly | 装 12.x 经典版对照，不与新版混装 |
| Chrome / Edge | Blink | V8 | 扩展生态、CDP 自动化 | DevTools 通用方法 |
| Firefox | Gecko | SpiderMonkey | 独立内核、隐私优先 | MDN 兼容性表 |
| Safari | WebKit | JavaScriptCore | 苹果生态默认、iOS 唯一内核 | Mac 远程调试真机 |

图解说明：

- 同一 Blink 内核下，Opera 的定位是「Chromium + 功能定制」，所以它的排障抓手是**先排除定制层**，而不是怀疑内核差异。
- 经典版 Opera（Presto）是完全独立的内核与 JS 引擎，行为与现代 Opera 无继承关系，验证必须装 12.x 对照。
- 这套「先确认内核版本 → 同版 Chrome 是否复现 → 关定制功能 → 查厂商魔改点」的顺序，可以平移到任何 Chromium 壳浏览器（国产定制浏览器同理）。
- 跨内核的兼容性问题以 MDN / caniuse 为准；判断某特性是否支持时不要凭「Chrome 能跑」外推。

## 八、小结

Opera 的关键词是「自研 Presto → 拥抱 Chromium」：12.x 及以前是自研 Presto/Carakan 的极客浏览器（`window.opera`、`-o-` 前缀、Dragonfly 是它的时代印记），2013 年起全面切换为 Blink + V8，前端行为与 Chrome 对齐，调试直接用同一套 F12 DevTools 与 CDP 远程调试。现代 Opera 排障的要点是先排除内置广告拦截、省流量与 VPN 对请求链路的干扰，再按 Chromium 通用方法处理；维护存量时留意 12.x 经典版与 Opera Mini 服务端转码这两条特殊链路即可。

## 相关笔记

- [chrome](chrome.md)
- [firefox](firefox.md)
- [ie](ie.md)
- [safari](safari.md)
