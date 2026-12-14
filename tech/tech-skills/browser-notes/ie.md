---
title: IE
notebook: 专业技能
section: Browser
source: OneNote 本地全文索引导出
---

# IE

IE

## 一、背景与现状

Internet Explorer（IE）是微软的图形化网页浏览器，1995 年随 Windows 95 的 Plus! 套件首次发布。凭借与 Windows 的捆绑分发，IE 在 2000 年代初一度占据全球九成以上市场份额，也因此卷入美国司法部的浏览器反垄断诉讼。微软官方最后一个正式版本是 **IE 11**（2013 年随 Windows 8.1 发布）；2022 年 6 月 15 日起 Windows 10 桌面版 IE 11 停止支持，浏览器入口重定向到 Microsoft Edge，遗留内网应用由 Edge 的 **IE 兼容模式（IE mode）** 承接。

本文作为维护遗留系统的速查笔记，聚焦 IE 自身的内核架构、文档模式兼容体系、F12 开发者工具、调试技巧与高频兼容性问题。虽然新项目不再兼容 IE，但存量内网系统（依赖 ActiveX、老 OA、旧监控大屏）在可预见的时期内仍需这类知识。

## 二、内核与渲染架构

### 2.1 Trident 内核

- IE 自 4.0 起使用自研排版引擎 **Trident**（又称 MSHTML，核心 DLL 为 `mshtml.dll`），负责 HTML 解析、CSS 渲染、DOM 实现。IE 各版本不断修修补补，但历史包袱极重：为了不破坏老页面，Trident 累积了大量非标准行为，这也是「IE 兼容」问题的根源。
- JS 引擎方面：IE 8 及之前是 JScript（`jscript.dll`），实现停留在 ES3 时代，无原生 JSON、无 `addEventListener`；IE 9 起换用 **Chakra** 引擎，支持 ES5 大部分特性（`JSON`、严格模式等），性能大幅提升；IE 11 的 Chakra 加入了少量 ES6 能力（如 `Promise`）。**IE 9 是 IE 兼容性的一次分水岭**：IE 9 以下与以上是完全不同的两套代码生态。

### 2.2 文档模式（Document Mode）

IE 8 起引入「文档模式」：同一浏览器可以模拟多个旧版本的渲染与脚本行为。这是理解 IE 页面表现异常的钥匙。

- **怪异模式（Quirks Mode）**：页面缺少 doctype 或触发怪异条件时进入，盒模型（width 含 padding 与 border）、行高等行为模拟 IE 5；
- **IE 7/8/9/10/11 各档标准模式**：由 doctype、HTTP 头 `X-UA-Compatible`、兼容性视图设置共同决定；
- 读取当前模式：`document.documentMode`（IE 8+ 返回 5~11 的整数），是排查「页面在 IE 下错乱」的第一步；
- 强制最高模式的标准做法（放在 `<head>` 最前）：

```html
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  ...
</head>
```

- **兼容性视图（Compatibility View）**：对内网站点/旧列表站点自动回落旧模式的机制，「工具 → 兼容性视图设置」可管理；企业可用组策略统一下发站点列表。

### 2.3 版本与 Windows 的对应关系

| IE 版本 | 支持的典型系统 | 备注 |
|---------|----------------|------|
| IE 6 | Windows XP | 2001 年发布，长期霸榜、安全漏洞众多 |
| IE 7 | Windows Vista | 引入标签页、RSS |
| IE 8 | Windows 7 初始版 | XP 上的 IE 最高只能到 IE 8 |
| IE 9 | Windows 7 SP1 | Chakra 引擎、ES5、硬件加速起点 |
| IE 10 | Windows 7/8 | `documentMode` 最高为 10 |
| IE 11 | Windows 8.1/10 | 最后版本，F12 工具重写，支持部分 ES6 |

XP 只能用 IE 8 意味着老工控机、老收银机上跑的是「ES3 时代」的页面，这是许多老项目「必须兼容 IE8」的现实原因。

## 三、开发者工具（F12 工具）

### 3.1 打开方式

- 快捷键 **F12**，或菜单「工具 → F12 开发人员工具」；
- Ctrl+P 可切换工具停靠方式（固定在窗口底部 / 独立窗口）；
- IE 11 的 F12 工具是完全重写的新版（界面含 DOM 资源管理器、控制台、调试程序、网络、性能、仿真等面板，支持中文）；IE 8~10 是旧版 F12 工具，面板较少、功能较弱，两者界面差异很大。

### 3.2 主要面板（以 IE 11 为准）

- **DOM 资源管理器（DOM Explorer）**：查看/实时编辑 DOM 树与 CSS，元素定位（Ctrl+B 点选），「布局」标签看盒模型；
- **控制台（Console）**：查看 `console.log/warn/error` 与 JS 报错，支持在底部直接执行脚本；IE 的控制台消息分类与 Chrome 类似，但 API 面窄（无 `console.table` 等新方法，以版本为准）；
- **调试程序（Debugger）**：JS 断点（点击行号）、`F10/F11` 单步、监视（Watch）、调用堆栈、局部变量；「遇到异常时中断（Break on exception）」需要手动在调试器工具栏开启，否则脚本异常只打日志不暂停；
- **网络（Network）**：IE 9+ 提供。记录请求 URL、状态码、耗时、请求/响应头与响应体；「始终从服务器中刷新」按钮可绕过缓存抓取真实响应；
- **探查器/性能（Profiler/Performance）**：对函数耗时采样，找出慢函数；IE 11 里归入「性能」工具；
- **内存（Memory）**：IE 11 提供堆快照，排查页面内存增长；
- **仿真（Emulation）**：IE 11 独有重点面板——切换文档模式（5~11/Edge）、浏览器配置文件（桌面/企业/手持）、用户代理字符串、屏幕分辨率与 GPS。**「换文档模式快速复现兼容性问题」就在这里做**。

### 3.3 调试技巧

1. **先定文档模式**：页面错乱时先在「仿真」里切换模式对比。若发现是模式回落导致，修复手段是固化 doctype + `X-UA-Compatible: IE=edge`，而不是逐条 CSS 打补丁。
2. **`debugger;` 语句是最稳的断点**：IE 8/9 默认禁用脚本调试（需在「Internet 选项 → 高级」取消勾选「禁用脚本调试(Internet Explorer)」），F12 断点不可用时代码里写 `debugger;`，打开 F12 后刷新即停在断点。
3. **抓包排查缓存**：IE 缓存极激进。Ctrl+F5 强刷；F12 网络面板开启「始终从服务器中刷新」再复现请求；必要时「Internet 选项 → 常规 → 删除浏览的历史记录」清临时文件。
4. **console 兜底**：IE 9 及以下未打开 F12 时 `console` 对象不存在，调试老项目时先确认代码里有没有裸调 `console.log`（见第四节），否则一开日志就白屏。
5. **仿真面板模拟企业环境**：企业模式（Enterprise Mode）是微软为企业旧应用提供的更高保真模拟（IE 11 功能，配合企业模式站点列表管理），排障时确认目标机器是否启用了企业模式。

## 四、常见问题与注意事项

1. **`console` 未定义**：IE 9- 未开 F12 时 `console` 不存在，直接调用报 `console is undefined`。生产代码写成 `window.console && window.console.log(...)`，或封装日志函数按环境开关。
2. **事件绑定差异**：IE 8 及以下只有 `attachEvent`（事件名带 on、无捕获阶段、事件对象在 `window.event`、回调内 `this` 指向 window）：
   ```javascript
   function addHandler(el, type, fn) {
     if (el.addEventListener) {
       el.addEventListener(type, fn, false);        // 标准浏览器
     } else if (el.attachEvent) {
       el.attachEvent('on' + type, function () {    // IE8-
         fn.call(el, window.event);                 // 修正 this 与事件对象
       });
     }
   }
   ```
3. **AJAX 老对象**：IE 6/7 靠 ActiveX `new ActiveXObject('Microsoft.XMLHTTP')` 创建请求；IE 7+ 才有原生 `XMLHttpRequest`。维护上古代码时先确认创建方式；IE 对 GET 响应缓存严重，常见解法是请求 URL 加时间戳参数或服务端回 `Cache-Control: no-cache`。
4. **CSS 兼容面**：怪异模式盒模型差异；圆角/阴影/渐变 IE 9- 不支持，IE 9 需 `-ms-` 前缀的写法（如 IE 10 之前的弹性盒草案语法）；`position: fixed` 在怪异模式/某些容器内表现异常；老项目惯用条件注释按版本加载补丁：
   ```html
   <!--[if IE 8]>
   <link rel="stylesheet" href="ie8-patch.css" />
   <![endif]-->
   ```
   （条件注释仅 IE 9 及以下识别，IE 10+ 按普通注释忽略。）
5. **ES 语法层面白屏**：IE 11 不支持 ES6 模块、箭头函数、`let/const`（部分支持）、模板字符串等；现代框架产物直接在 IE 上多为「语法错误 + 白屏」。需要 Babel 转译 + `core-js` polyfill 的完整链路，且项目立项时就确认 IE 支持目标，后补成本极高。
6. **企业遗留能力**：ActiveX 控件、VBScript、`showModalDialog`（IE 11 中已受限）、私有滤镜（`filter`）等都是 IE 专属；迁移到 Edge IE mode 时这些能力部分可用、部分禁用（以微软兼容性文档与实际策略版本为准），迁移前先盘点清单逐项验证。
7. **安全设置干扰调试**：内网/跨域请求被「保护模式」「增强保护模式」、区域安全级别拦截时，报错信息晦涩；排查时可对比「Internet 选项 → 安全」各区域设置，但正式环境安全策略不能随意降级。

## 五、遗留系统维护实战清单

### 5.1 拿到一个「只支持 IE」的老系统后

按下面的顺序建立环境与认知（多数坑在第一步就能暴露）：

1. **确认目标文档模式**：打开页面按 F12 看右下角（IE 11）或「文档模式」菜单，记录是 5/7/8/11 还是企业模式；这决定了页面预期行为基线；
2. **确认兼容性视图与企业模式站点列表**：组策略下发的站点列表（`HKLM\SOFTWARE\Policies\Microsoft\...EnterpriseMode` 注册表路径体系，具体键名以微软文档为准）可能强制某些站点走旧模式，本地复现不出来时先查策略；
3. **盘点技术依赖**：View Source 与 F12 里找 ActiveX（`<object classid=...>`）、VBScript（`<script type="text/vbscript">`）、`new ActiveXObject`、`showModalDialog` 等关键词，列一张依赖清单——迁移评估的核心输出；
4. **固定调试环境**：XP/Win7 虚拟机 + 对应 IE 版本，或本机 IE 11 的「仿真」面板切模式；不要在真机生产环境上做破坏性调试。

### 5.2 IE 调试工具链的替代与补充

- **F12 之外的网络抓包**：老 F12 网络面板弱（IE 8 无网络面板），装 Fiddler 抓 HTTP(S)（需信任其证书）比折腾 IE 自带工具高效得多；抓不到时注意 IE 代理设置与「自动检测设置」的干扰；
- **JS 报错不进断点**：勾选调试器的「遇到异常时中断」；压缩代码难读时，用 IE 11 的「格式化 JavaScript（花括号按钮）」先美化；
- **多版本共存**：一台机器只能装一个 IE 主版本，多版本测试用微软官方 Virtual PC 镜像/虚拟机快照，第三方「IE Tester」类工具行为保真度有限，结论以真版本为准；
- **console 兼容垫片**：调试老系统时先在页面顶部注入垫片，避免控制台问题掩盖真实报错：
  ```javascript
  window.console = window.console || { log: function(){}, warn: function(){}, error: function(){} };
  ```

### 5.3 Edge IE mode 下的注意事项

遗留站点迁移到 Edge 后，不是「装了 Edge 就能跑」：

- IE mode 需要在 Edge 策略里配置站点列表（XML 格式的 Enterprise Mode Site List，由组策略/Intune 下发），命中列表的标签页才会以 IE 内核渲染（地址栏出现 IE 图标）；
- ActiveX 在 IE mode 中支持有限且需额外策略放开（以微软兼容性文档与实际版本为准），重 ActiveX 的系统可能必须保留独立 IE 虚拟机；
- 调试方式变化：IE mode 页面用 Edge DevTools 的「IE 模式」调试入口（Edge 开发者工具中专门的面板），老 F12 面板体系不再适用；
- Cookie/会话在 IE mode 与 Edge 主进程间共享有专门机制，登录态丢失类问题先查站点列表配置与共享 Cookie 策略。

### 5.4 从 IE 迁走的检查单（新项目视角）

新项目若要声明「不再支持 IE」，除了对内发公告，技术侧至少做四件事：HTML 模板去掉 `X-UA-Compatible` 头；构建链移除 Babel 的 IE target 与相关 polyfill（减包体）；删除 `attachEvent`/条件注释/ActiveX 兼容代码；清理老 CSS hack（`_property`、`*property`、`filter`）。反之，若必须兼容 IE 11，构建产物要按 ES5 输出，且在 CI 中加「IE 11 语法检查」（如 `browserslist` 含 IE 11 让工具链自动把关）。

## 六、企业环境运维补充

### 6.1 组策略与站点列表管理

企业里 IE 的行为大多由策略而非用户设置决定，运维侧需要认识的配置面：

- **兼容性视图站点列表**：组策略「计算机配置 → 管理模板 → Windows 组件 → Internet Explorer → 兼容性视图」下发的域名列表（完整路径随系统版本有差异，以对应版本的策略模板为准），命中列表的内网站点强制旧模式渲染；
- **企业模式站点列表（EMIE）**：XML 文件（含 `<emie><domainList>` 结构）由「企业模式 IE 网站列表」策略指定位置（HTTP/HTTPS/本地文件），IE 11 与 Edge IE mode 共用这套列表，是「哪些站点走旧内核」的唯一权威来源；
- **安全区域**：站点归属（Internet/本地 Intranet/受信任站点）决定安全级别与「用户名密码自动登录」等行为，内网站点进不进「本地 Intranet」区域是老系统登录框反复弹出的常见原因。

排障时先确认「用户机器上的策略是什么」，再谈页面本身——同一页面在不同策略的机器上表现不同是常态。

### 6.2 自动化测试与回归

遗留 IE 系统的回归手段（按投入从低到高）：

- **IE 11 的仿真模式**：日常冒烟，验证文档模式相关问题；
- **Selenium + IEDriver**：自动化用例跑真 IE，注意「Internet 选项 → 安全」四个区域统一勾选「启用保护模式」（IEDriver 的经典要求）、缩放 100%；
- **虚拟机镜像矩阵**：XP+IE8 / Win7+IE10 / Win10+IE11 各留快照，按系统分布挑重点用例执行；
- **记录基线**：老系统没有单测时，用「关键页面截图 + 关键接口响应快照」做变更前后的肉眼比对，是性价比最高的回归方式。

### 6.3 用户体验与性能的老套路

IE 时代的性能经验今天仍在低配终端上有效：

- **请求合并**：老 IE（6/7）对同域名并发连接数限制为 2，资源合并、域名分片是当年标配（IE 8+ 放宽到 6，现代意义不大但老环境仍受影响）；
- **CSS 表达式与滤镜避免**：`expression()` 与 AlphaImageLoader 滤镜是 IE 专属性能黑洞，老代码 review 时优先清理；
- **JS 执行预算**：IE 的 GC 与解释执行都慢，长列表用分页/虚拟滚动，避免一次性挂载数千 DOM 节点；
- **HTTP 缓存策略**：静态资源带版本号 + 长缓存，接口响应禁缓存——既防「改了不生效」又防「接口数据陈旧」两个极端。

### 6.4 知识定位的边界

需要诚实标注边界的内容：IE 各小版本（如 11 的各月度补丁）之间的行为差异、企业模式的具体渲染修正清单、Edge IE mode 各策略项的确切名称，都随微软的月度更新演进，本文不逐项罗列；落地时以微软官方文档与目标机器的实际补丁级别为准。本篇提供的是「方法论与排查路径」，具体配置项名称永远回官方原文核对——这与本仓库其他笔记「精确事实回源码/官方文档核验」的约定一致。

## 七、小结

IE 的技术主线是 **Trident 内核 + 文档模式兼容体系**：渲染与脚本行为由 `document.documentMode` 一锤定音，兼容性问题的排查起点永远是「先看当前文档模式，再谈 CSS/JS 补丁」。F12 工具按 IE 11 的新面板体系使用（DOM 资源管理器/控制台/调试程序/网络/仿真），老版本 IE 则靠 `debugger;` 语句与禁用脚本调试开关兜底。代码层面的高频坑集中在 `attachEvent`、ActiveX AJAX、激进缓存、`console` 未定义与 ES6 白屏，条件注释与特性检测是主要的历史应对手段。IE 11 已停止支持，存量内网统一走 Edge IE mode 过渡；新项目不设 IE 兼容目标，但运维侧仍需掌握以上知识以支撑遗留系统。

## 相关笔记

- [chrome](chrome.md)
- [firefox](firefox.md)
- [opera](opera.md)
- [safari](safari.md)
