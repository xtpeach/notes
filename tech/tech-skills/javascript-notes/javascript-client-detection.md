---
title: JavaScript<客户端检测>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<客户端检测>

> **一句话**：客户端检测的三级火箭是「能力检测 → 怪癖检测 → 用户代理检测」，越靠后越脆弱；能用前一级解决的问题，绝不要退到后一级。

浏览器提供商虽然在实现公共接口方面投入了很多精力，但结果仍然是每一种浏览器都有各自的长处，也都有各自的缺点。即使是那么跨平台的浏览器，虽然从技术上看版本相同，也照样存在不一致性问题。面对普遍存在的不一致性问题，开发人员要么采用迁就各方“最小公分母”粗略，要么（也是更常见的）就得利用各种客户端检测方法，来突破或者规避种种局限性。

## 背景：为什么需要客户端检测

Web 开发的本质困难在于「同一份代码跑在无数种宿主环境里」。标准（ECMAScript、DOM、BOM）只规定了接口应当如何工作，但各家浏览器对标准的实现进度、实现细节、甚至对未定义行为的处理都不完全一致。常见的不一致来源有：

- **实现进度不同**：某 API 在 A 浏览器已经稳定，在 B 浏览器还处于带前缀的实验阶段，或者干脆没有实现。
- **Bug 不同**：同一个标准接口，在某个版本的浏览器里存在缺陷（例如早期 IE 的 `getElementsByClassName`、早期 WebKit 的 `for-in` 重复返回属性）。
- **默认值与边界行为不同**：同一个 DOM 属性在不同浏览器中的默认值不同、遇到非法输入时的兜底策略不同。
- **宿主环境不同**：桌面浏览器、移动浏览器、游戏机内置浏览器（内置 WebView）、电视浏览器，对插件、文件接口、离线存储的支持差异极大。

面对这些差异，历史上出现过一种「最小公分母」策略：只使用所有目标浏览器都支持的功能。这个策略的问题在于它主动放弃了大量已经可用的高级能力，页面功能被迫退化成最保守的形态。于是更常见的做法是**客户端检测（client detection）**：在运行时判断当前环境究竟支持什么、有什么缺陷、是哪一种浏览器，然后选择最合适的代码路径。

客户端检测不是「检测浏览器」这一件事，而是一整套由浅入深的手段。按可靠性与推荐程度排序，依次是：

1. **能力检测（feature detection）**：检测某个具体能力是否存在。
2. **怪癖检测（quirks detection）**：检测某个已知缺陷是否存在。
3. **用户代理检测（user-agent detection）**：读取 `navigator.userAgent` 识别浏览器/引擎/平台。

一般原则是：**能用能力检测解决就不要用怪癖检测，能用怪癖检测解决就不要用用户代理检测**。用户代理检测应当是最后手段，因为它依赖字符串格式，而字符串格式可以被伪造、可能变化、且各家厂商正在逐步削减其中的信息量。

```mermaid
flowchart TD
    A[代码需要适应不同宿主] --> B{需要的能力<br/>能直接检测吗?}
    B -->|能| C[能力检测<br/>问 有没有这项功能]
    C --> C1[最可靠 首选]
    B -->|不能 能力存在但行为不对| D{差异是已知缺陷吗?}
    D -->|是| E[怪癖检测<br/>问 有没有这个 bug]
    E --> E1[需要一次无害探测<br/>且要随版本更新清理]
    D -->|否| F[用户代理检测<br/>读 navigator.userAgent]
    F --> F1[最后手段 可伪造 信息被削减]
    F1 --> G[每条规则都要写清历史依据<br/>大版本升级后回归验证]
```

图解说明：

- 这棵树的每个分叉都在问「能不能把判断收敛得更具体」：先问功能、再问缺陷、最后才问身份。
- 能力检测的结论只依赖「一个 API 能不能用」，因此浏览器升级后自动适配；UA 检测的结论依赖一整串历史沉积的字符串，升级即可能失效。
- 越靠下的方案维护成本越高：怪癖检测要跟着版本清理，UA 检测要跟着浏览器大版本回归验证。

## 一、能力检测（Feature Detection）

### 1.1 能力检测的基本模式

能力检测的目标是判断当前环境是否具备某一项具体功能，而不是判断「这是不是 IE」。它的通用写法可以归纳为一个模式：

```js
// 模式：if (object.property) { /* 使用该能力 */ }
if (document.getElementById) {
    // 浏览器支持 getElementById，走现代路径
} else {
    // 不支持，走降级路径
}
```

这个模式的关键点在于：**先检测能力，再使用能力**。不要写「先判断是不是某个浏览器，再假定它一定支持某能力」，因为同一个浏览器的不同版本能力并不相同。

另一个常见模式是「探测对象是否可调用」：

```js
// 正确：检测的是「函数是否存在」
if (typeof window.addEventListener === "function") {
    // 标准事件模型
} else if (typeof window.attachEvent === "function") {
    // IE8 及更早的事件模型
} else {
    // 极老的浏览器，只能用 DOM0 事件
}
```

用 `typeof x === "function"` 而不是 `if (x)`，好处是可以避免把「存在但不是函数」的值（例如某些浏览器把属性实现成了对象）误判为可用。

### 1.2 更可靠的能力检测

仅仅判断属性是否存在往往不够稳妥，因为有些浏览器会「存在该属性但行为不对」或者「存在该属性但不真正可用」。此时应当检测**能力是否真的可工作**，也就是「检测行为的产出」而不是「检测声明的存在」。典型做法是先在一次无副作用的调用中验证行为，再决定是否使用：

```js
// 更可靠：验证行为，而不仅是验证属性存在
function hasWorkingGetElementsByClassName() {
    var probe = document.createElement("div");
    // 先构造一个用于验证的节点
    try {
        var list = probe.getElementsByClassName("probe");
        // 再验证返回值是否符合预期：应当是类数组且长度为 0
        return !!list && typeof list.length === "number" && list.length === 0;
    } catch (e) {
        // 一旦抛错，说明该能力不可用
        return false;
    }
}
```

要点：

- **用临时节点做验证**，验证完丢弃，不污染文档。
- **用 try/catch 包裹**，因为「属性存在但调用会抛异常」在现实中确实存在。
- **检查返回值的形态**（`length`、`item`、`typeof`），而不仅仅是「有没有返回真值」。

再看一个广为人知的例子：检测 DOM 元素是否支持某组特性，可以一次性验证多个字段：

```js
// 一次性验证多个相关能力
function isHostMethod(object, property) {
    var t = typeof object[property];
    return t === "function" || (!!(t === "object" && object[property])) || t === "unknown";
}

// 用法
if (isHostMethod(document, "getElementById")) {
    // 可以放心使用
}
```

`isHostMethod` 这个辅助函数的价值在于：宿主对象（host object）的 `typeof` 结果在历史上并不规范（可能是 `"unknown"`、`"object"` 甚至 `"function"`），直接写 `if (document.getElementById)` 容易被异常值误导。

```text
能力检测的三档强度（越往下越可靠，成本也越高）

  第 1 档：真值判断
    if (document.getElementById) { … }
    └─ 风险：属性存在但不是函数、存在但调用抛错

  第 2 档：类型判断
    if (typeof el.addEventListener === "function") { … }
    └─ 避开「存在但不可调用」，是日常推荐写法

  第 3 档：行为验证
    try { var list = probe.getElementsByClassName("x"); return list.length === 0; }
    catch (e) { return false; }
    └─ 验证真实产出，用临时节点 + try/catch，探测完即丢弃

  共同底线：探测必须无副作用 —— 不发请求、不改用户数据、不动可见状态
```

图解说明：

- 三档的差别是「你验证到了哪一层」：存在 → 可调用 → 真的能工作。
- 日常代码停在第 2 档就够了；只有当某个 API 历史上出现过「存在但行为不对」时，才值得写第 3 档。
- 第 3 档的两个必备要素是**临时节点**（不污染文档）和 **try/catch**（属性存在但调用抛异常在现实中确实存在）。

### 1.3 能力检测不是浏览器检测

这是能力检测最重要的实践纪律：**只检测你马上要用的那项能力，不要绕道去检测浏览器再推论能力**。

```js
// 反例：通过浏览器间接判断能力
if (isIE) {
    // 假定 IE 支持某特性 —— 但 IE 各版本能力不同，结论不可靠
}

// 正例：直接检测能力
if (typeof element.addEventListener === "function") {
    element.addEventListener("click", handler, false);
}
```

反例的问题在于它把「浏览器身份」当成了「能力」的代理变量。一旦浏览器升级、新版本移除或新增了某个特性，这段代码就会悄悄失效，而直接的能力检测会自动适配。

## 二、怪癖检测（Quirks Detection）

### 2.1 基本模式

怪癖检测是能力检测的孪生兄弟：能力检测问「有没有这个功能」，怪癖检测问「有没有这个缺陷」。它的目标是发现某个具体浏览器中已知的实现 Bug，从而绕开它。

基本模式同样是「先跑一次、观察结果」：

```js
// 模式：执行一段无害代码，观察是否出现已知的错误行为
var hasQuirk = (function () {
    // 在这里执行一段可安全执行的代码
    // 返回 true 表示存在该缺陷
    return false;
})();
```

与能力检测一样，怪癖检测也必须**无副作用**或**副作用可控**：不能为了检测一个缺陷而修改用户数据、不能触发网络请求、不能改变页面可见状态。

### 2.2 怪癖检测实例

经典例子是早期 IE 的一个著名缺陷：在 DOM 元素上设置 `id` 后，该元素会「泄漏」为同名的全局变量（当时是「自定义属性」行为被误认为标准行为）。可以用如下方式探测：

```js
// 探测：元素是否会因为 id 而变成全局变量
function hasIdLeakQuirk() {
    var probe = document.createElement("div");
    probe.id = "__quirk_probe__";
    document.body.appendChild(probe);
    var leaked = (typeof window["__quirk_probe__"] !== "undefined");
    document.body.removeChild(probe);
    try { delete window["__quirk_probe__"]; } catch (e) {}
    return leaked;
}
```

另一个被大量讨论过的怪癖是「`typeof` 对正则表达式返回 `"function"`」：早期 Safari/Chrome 因为给正则对象实现了内部 `[[Call]]` 方法，导致 `typeof /re/` 返回 `"function"`，而 IE/Firefox 返回 `"object"`。这种差异如果用能力检测去查会很难表达，用怪癖检测则一目了然：

```js
var regexIsFunction = (typeof /a/ === "function"); // 少数旧实现为 true
```

再如「`parseInt` 对前导零的处理」「数组字面量尾随逗号被算作一项」等历史差异，本质上都是可以通过一次无害求值来观察的怪癖。检测出来之后，代码应当采取对应分支，而不是简单地把结果当成标准行为。

> 提示：怪癖检测往往只对特定版本的浏览器有意义。如果你的目标浏览器集合已经不包括那些版本，最稳妥的做法是直接删除对应的怪癖检测代码——死掉的分支会持续消耗维护成本。

```mermaid
flowchart LR
    A[发现某个版本有 bug] --> B[写一次无害探测<br/>返回是否存在该缺陷]
    B --> C{探测结果}
    C -->|true 存在缺陷| D[走绕行分支]
    C -->|false 正常| E[走标准分支]
    D --> F[定期复查<br/>目标浏览器升级后<br/>删掉整段探测]
    E --> F
```

图解说明：

- 怪癖检测的输入是「一个已知 bug」，输出是「这次有没有踩到」，因此它天然绑定特定版本。
- 探测必须能安全执行且可回滚：临时节点用完移除，被意外创建的全局变量用完删除。
- 生命周期很短是关键：一旦最低支持版本提高，整段探测连同绕行分支都应删除，否则死代码会一直消耗维护成本。

## 三、用户代理检测（User-Agent Detection）

### 3.1 为什么它是「最后手段」

用户代理检测读取 `navigator.userAgent`，通过字符串模式识别呈现引擎、浏览器、版本、平台。它的问题非常明确：

- **可伪造**：很多浏览器允许用户自定义 UA；爬虫、代理、隐私插件会随意改写。
- **格式不稳定**：厂商为了兼容性会故意在 UA 中塞入竞争对手的标记（历史上「Mozilla」几乎出现在所有 UA 里）。
- **信息正在被削减**：现代浏览器逐步引入 UA 冻结与 User-Agent Client Hints（UA-CH）机制，UA 中的版本号与平台字段趋于固定或被拆分成按需协商的字段（具体策略**以具体版本为准**）。

因此推荐顺序始终是：能力检测 → 怪癖检测 → 用户代理检测。只有在「能力本身无法表达」的场景（例如必须区分两个实现了相同 API 但行为有细微差别的浏览器，或者需要针对某个版本的特定 Bug 打补丁）才使用 UA 检测。

### 3.2 用户代理字符串的发展历史

理解 UA 字符串为什么长成今天这个样子，比记住它更重要。几个关键节点：

- **早期 Netscape**：UA 以 `Mozilla/` 开头，后面跟版本号与平台信息。
- **IE 的模仿**：IE 为了让「只认 Netscape」的站点正常服务，在 UA 里也加上 `Mozilla/` 前缀，并加入 `compatible` 标记与 `MSIE` 版本号。
- **Gecko 的妥协**：Firefox 使用 `Gecko/日期` 标识引擎，但为了兼容老站点，UA 里同样以 `Mozilla/5.0` 开头，并带有 `like Gecko` 这种自嘲式的兼容标记。
- **WebKit 的叠加**：Safari/Chrome 的 UA 中既保留 `AppleWebKit/…`，又保留 `Safari/…` 或 `Chrome/…` 标记，于是字符串里往往同时出现多个互相矛盾的引擎名。
- **移动端与 WebView**：移动浏览器与内嵌 WebView 通常在 UA 中追加设备型号、`Mobile`、`Android`、`wv` 之类的标记。

结论：**UA 字符串是历史兼容性的沉积层**，直接用「字符串里包含某关键字」做判断是可行但脆弱的，务必写清楚每条规则对应什么历史事实，并在浏览器大版本升级时回归验证。

### 3.3 典型 UA 字符串示例（历史参考）

下面是历史上常见的几类 UA 字符串，用于说明结构（**具体内容以具体版本为准，不要写死在生产代码里**）：

```text
# IE（Windows）
Mozilla/5.0 (compatible; MSIE 9.0; Windows NT 6.1; Trident/5.0)

# Firefox（Gecko 引擎）
Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US; rv:1.9.1.7) Gecko/20091221 Firefox/3.5.7

# Safari（WebKit 引擎，Mac）
Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10_6_2; en-us) AppleWebKit/533.16 (KHTML, like Gecko) Version/5.0 Safari/533.16

# Chrome（WebKit/Blink 引擎）
Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US) AppleWebKit/533.16 (KHTML, like Gecko) Chrome/5.0.335.1 Safari/533.16

# Opera（旧版 Presto 引擎）
Opera/9.80 (Windows NT 6.0; U; en) Presto/2.8.131 Version/11.10
```

可以观察到几个稳定特征：

```text
一条 UA 字符串的沉积层结构（以 WebKit 系为例）

  Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US) AppleWebKit/533.16 (KHTML, like Gecko) Chrome/5.0.335.1 Safari/533.16
  └──┬───┘ └──────────────┬───────────────┘ └──────┬──────┘ └───────┬───────┘ └──┬───┘ └────────┬────────┘
     │                    │                        │                │            │              │
  遗产前缀             平台与语言                真正的引擎       兼容标记     浏览器标识     兼容标记
  Netscape 时代        Windows / en-US          AppleWebKit    like Gecko    Chrome/…      Safari/…

  ⇒ 同一条字符串里同时出现 Mozilla、Gecko、WebKit、Safari 四个「身份」
  ⇒ 靠「包含某关键字」判断身份，必须注意顺序与互相包含关系
```

图解说明：

- UA 不是一份诚实的身份声明，而是**历次兼容妥协叠加出来的沉积层**：每个厂商为了通过老站点的检查，都在后面追加自己的标记。
- 真正有辨识度的往往只有一小段（`Chrome/` 与 `Version/` 的区别、`rv:` 与 `Gecko/` 的搭配），其余都是历史包袱。
- 这也解释了判断顺序为什么重要：`like Gecko` 会被误当成 Gecko，`Safari/` 在 Chrome 的 UA 里同样存在。

- Firefox 的 UA 中 `rv:` 之后是 Gecko 版本，且带有 `Firefox/` 标记；
- Safari/Chrome 的 UA 中有 `AppleWebKit/`，但**Chrome 带有 `Chrome/` 而 Safari 带有 `Version/`**；
- 旧版 Opera 的 UA 以 `Opera/` 开头，且暴露 `window.opera` 对象；
- IE 的 UA 中有 `MSIE <版本>`，新版本还带 `Trident/<版本>`。

### 3.4 识别呈现引擎

识别呈现引擎（layout engine）比识别浏览器更稳定，因为多个浏览器共享同一引擎：Gecko（Firefox）、WebKit/Blink（Safari、Chrome、Edge 新版）、Trident（IE）、Presto（旧 Opera）。判断引擎通常比判断具体浏览器更有用，因为「同引擎的浏览器在 DOM/CSS 行为上更相似」。

一个典型的引擎识别实现思路如下（每个分支都应当写清注释说明依据）：

```js
var client = (function () {
    // 呈现引擎
    var engine = {
        ie: 0,      // Trident
        gecko: 0,   // Gecko
        webkit: 0,  // WebKit / Blink
        khtml: 0,   // KHTML（Konqueror）
        opera: 0,   // Presto
        ver: null   // 引擎版本号
    };

    var ua = navigator.userAgent;

    // 1) 旧版 Opera 暴露了全局的 window.opera，优先判断
    if (window.opera) {
        engine.ver = window.opera.version();
        engine.opera = parseFloat(engine.ver);
    }
    // 2) WebKit（含 Blink）：UA 中有 AppleWebKit/<版本>
    else if (/AppleWebKit\/(\S+)/.test(ua)) {
        engine.ver = RegExp["$1"];
        engine.webkit = parseFloat(engine.ver);
    }
    // 3) KHTML：UA 中有 KHTML/<版本>
    else if (/KHTML\/(\S+)/.test(ua)) {
        engine.ver = RegExp["$1"];
        engine.khtml = parseFloat(engine.ver);
    }
    // 4) Gecko：UA 中有 rv:<版本> ) Gecko/<日期>
    //    必须排除 "like Gecko"，那是 WebKit 的兼容标记
    else if (/rv:([^\)]+)\) Gecko\/\d{8}/.test(ua)) {
        engine.ver = RegExp["$1"];
        engine.gecko = parseFloat(engine.ver);
    }
    // 5) Trident：UA 中有 MSIE <版本>
    else if (/MSIE ([^;]+)/.test(ua)) {
        engine.ver = RegExp["$1"];
        engine.ie = parseFloat(engine.ver);
    }

    return { engine: engine };
})();

console.log(client.engine.webkit); // 例如 533.16
```

```mermaid
flowchart TD
    A[读取 navigator.userAgent] --> B{window.opera 存在?}
    B -->|是| C[引擎 = Presto<br/>旧版 Opera]
    B -->|否| D{UA 含 AppleWebKit ?}
    D -->|是| E[引擎 = WebKit 或 Blink]
    D -->|否| F{UA 含 KHTML ?}
    F -->|是| G[引擎 = KHTML]
    F -->|否| H{UA 含 rv 冒号 加 Gecko 日期?}
    H -->|是| I[引擎 = Gecko]
    H -->|否| J{UA 含 MSIE 版本?}
    J -->|是| K[引擎 = Trident]
    J -->|否| L[未识别 保持 0]
    E --> M[再在引擎内部细分浏览器<br/>Chrome / Safari / Opera]
    I --> N[再细分 Firefox]
```

图解说明：

- 这是一条**有顺序的短路链**：前面的判断一旦命中就不再往下走，所以把最容易误判的放在最前面。
- `window.opera` 必须排第一，是因为旧版 Opera 的 UA 里同样带 WebKit 兼容标记；Gecko 的正则必须排除 `like Gecko`，否则 WebKit 会被误判。
- 链尾的「未识别」要保留原值 0，不要抛错——UA 检测永远只是兜底手段，识别不出就走能力检测路径。

需要注意的实现细节：

- **顺序很重要**。必须先判断 `window.opera`，再判断 WebKit——因为旧版 Opera 的 UA 里也带 `AppleWebKit` 兼容标记的情况并不鲜见，前置判断能避免误判。
- **Gecko 的正则必须排除 `like Gecko`**，否则 WebKit 会被误判成 Gecko。
- **版本号一律 `parseFloat`**。UA 里的版本常形如 `533.16.1`，`parseFloat` 只会取到 `533.16`，这在比较主版本时足够，代价是丢失次版本信息。
- **Blink 与 WebKit 无法通过 UA 区分**：Blink 的 UA 依然带 `AppleWebKit`。如需区分，应优先使用能力检测（例如是否存在 `CSS.supports` 之外的新特性），或使用 UA-CH（`navigator.userAgentData`，Chrome 89+ 提供，具体以版本为准）。

### 3.5 识别浏览器

在引擎识别的基础上再识别具体浏览器，常见规则如下：

- **IE**：`engine.ie > 0`，版本取 `MSIE` 后的数字（IE11 起 UA 中不再有 `MSIE`，改用 `Trident/7.0; rv:11.0`，需单独处理）。
- **Firefox**：`engine.gecko > 0`，UA 中存在 `Firefox/`，版本取其后的数字。
- **Safari**：`engine.webkit > 0`，UA 中存在 `Safari/` 且**不存在** `Chrome/`。
- **Chrome**：`engine.webkit > 0`，UA 中存在 `Chrome/`。
- **Opera**：`engine.opera > 0`；新版本 Opera（基于 Blink）UA 中同时有 `Chrome/` 与 `OPR/`。
- **Konqueror**：`engine.khtml > 0`，UA 中存在 `Konqueror/`。

写成代码大致如下：

```js
var browser = { ie: 0, firefox: 0, safari: 0, konq: 0, opera: 0, chrome: 0, ver: null };
var ua = navigator.userAgent;

if (client.engine.opera) {                     // 旧版 Opera
    browser.ver = client.engine.ver;
    browser.opera = parseFloat(browser.ver);
} else if (client.engine.webkit) {
    // WebKit 系内部再细分
    if (/Chrome\/(\S+)/.test(ua)) {            // Chrome（及基于 Blink 的浏览器）
        browser.ver = RegExp["$1"];
        browser.chrome = parseFloat(browser.ver);
    } else if (/Version\/(\S+)/.test(ua)) {    // Safari 用 Version/ 表示版本
        browser.ver = RegExp["$1"];
        browser.safari = parseFloat(browser.ver);
    } else {
        // 仅 WebKit，无法细分
        browser.ver = client.engine.ver;
    }
} else if (client.engine.gecko) {
    if (/Firefox\/(\S+)/.test(ua)) {
        browser.ver = RegExp["$1"];
        browser.firefox = parseFloat(browser.ver);
    } else {
        browser.ver = client.engine.ver;       // 其他 Gecko 浏览器
    }
} else if (client.engine.ie) {
    browser.ver = client.engine.ver;
    browser.ie = parseFloat(browser.ver);
}
```

关键点：**先确定引擎，再在引擎内部细分浏览器**。这样可以大幅减少需要穷举的 UA 模式，并且当出现新浏览器时，只要它基于已知引擎，就不需要重写整个判定逻辑。

### 3.6 识别平台

识别平台（操作系统）通常用 `navigator.platform` 比用 UA 更直接，因为它的历史包袱更少：

```js
var system = { win: false, mac: false, x11: false };

var p = navigator.platform;
system.win = p.indexOf("Win") === 0;      // "Win32"、"Windows"
system.mac = p.indexOf("Mac") === 0;      // "MacIntel"、"MacPPC"
system.x11 = (p === "X11") || p.indexOf("Linux") === 0;
```

实践要点：

- **`navigator.platform` 在现代浏览器中正逐步被削减精度**（很多实现开始返回统一值），因此它只适合做「粗粒度平台分支」，不适合作为安全判断依据。
- **不要用平台推断能力**。例如「Mac 上没有右键菜单」这类假设在触摸设备与多平台浏览器上早已不成立，能力检测更可靠。

### 3.7 识别移动设备

移动设备的 UA 中通常带有 `Mobile`、`Android`、`iPhone`、`iPad`、`Windows Phone` 等标记，因此可以用一组正则一次性判定：

```js
var system = {
    win: false, mac: false, x11: false,
    iphone: false, ipod: false, ipad: false,
    ios: false, android: false, nokiaN: false, winMobile: false
};

var ua = navigator.userAgent;

// 桌面平台
var p = navigator.platform;
system.win = p.indexOf("Win") === 0;
system.mac = p.indexOf("Mac") === 0;
system.x11 = (p === "X11") || p.indexOf("Linux") === 0;

// 移动设备（注意 iPadOS 13+ 默认请求桌面版 UA，会伪装成 MacIntel）
system.iphone = ua.indexOf("iPhone") > -1;
system.ipod = ua.indexOf("iPod") > -1;
system.ipad = ua.indexOf("iPad") > -1;
system.nokiaN = ua.indexOf("NokiaN") > -1;
system.winMobile = system.win && (ua.indexOf("IEMobile") > -1 || ua.indexOf("Windows Phone") > -1);
system.android = ua.indexOf("Android") > -1;
system.ios = system.iphone || system.ipod || system.ipad;

console.log("是否为 iOS 设备：", system.ios);
```

需要特别注意的两个坑：

- **iPadOS 默认请求桌面站点**，UA 与 Mac 完全一致，只能靠触摸点数量等能力检测（`navigator.maxTouchPoints > 1`）来辅助判断。
- **平板设备会同时带有桌面与移动特征**，纯粹基于 UA 的分支很容易误判，务必在真机上验证。

### 3.8 识别游戏系统

历史上部分游戏主机内置浏览器（如 Wii、PlayStation）会在 UA 中带特征标记：

```js
system.wii = ua.indexOf("Wii") > -1;
system.ps = /playstation/i.test(ua);
```

这类检测的实用价值已经很低（游戏机浏览器份额极小，且 UA 可能变化）。**如果确实需要覆盖这些环境，应当先做能力检测**——它们对 CSS、DOM 的支持往往非常有限，靠 UA 分支写一堆专用代码性价比很低。

### 3.9 完整检测脚本示例

把上面几节组合起来，就得到一个「一次性完成引擎、浏览器、平台的探测」的模块：

```js
var client = (function () {
    // 1) 呈现引擎
    var engine = { ie: 0, gecko: 0, webkit: 0, khtml: 0, opera: 0, ver: null };
    // 2) 浏览器
    var browser = { ie: 0, firefox: 0, safari: 0, konq: 0, opera: 0, chrome: 0, ver: null };
    // 3) 平台与设备
    var system = { win: false, mac: false, x11: false, iphone: false, ipod: false,
                   ipad: false, ios: false, android: false, winMobile: false };

    var ua = navigator.userAgent;

    // ---- 引擎 ----
    if (window.opera) {
        engine.ver = window.opera.version();
        engine.opera = parseFloat(engine.ver);
    } else if (/AppleWebKit\/(\S+)/.test(ua)) {
        engine.ver = RegExp["$1"];
        engine.webkit = parseFloat(engine.ver);
    } else if (/KHTML\/(\S+)/.test(ua)) {
        engine.ver = RegExp["$1"];
        engine.khtml = parseFloat(engine.ver);
    } else if (/rv:([^\)]+)\) Gecko\/\d{8}/.test(ua)) {
        engine.ver = RegExp["$1"];
        engine.gecko = parseFloat(engine.ver);
    } else if (/MSIE ([^;]+)/.test(ua)) {
        engine.ver = RegExp["$1"];
        engine.ie = parseFloat(engine.ver);
    }

    // ---- 浏览器 ----
    if (engine.opera) {
        browser.ver = engine.ver;
        browser.opera = parseFloat(browser.ver);
    } else if (engine.webkit) {
        if (/Chrome\/(\S+)/.test(ua)) {
            browser.ver = RegExp["$1"];
            browser.chrome = parseFloat(browser.ver);
        } else if (/Version\/(\S+)/.test(ua)) {
            browser.ver = RegExp["$1"];
            browser.safari = parseFloat(browser.ver);
        } else {
            browser.ver = engine.ver;
        }
    } else if (engine.gecko) {
        if (/Firefox\/(\S+)/.test(ua)) {
            browser.ver = RegExp["$1"];
            browser.firefox = parseFloat(browser.ver);
        } else {
            browser.ver = engine.ver;
        }
    } else if (engine.ie) {
        browser.ver = engine.ver;
        browser.ie = parseFloat(browser.ver);
    }

    // ---- 平台与设备 ----
    var p = navigator.platform;
    system.win = p.indexOf("Win") === 0;
    system.mac = p.indexOf("Mac") === 0;
    system.x11 = (p === "X11") || p.indexOf("Linux") === 0;

    system.iphone = ua.indexOf("iPhone") > -1;
    system.ipod = ua.indexOf("iPod") > -1;
    system.ipad = ua.indexOf("iPad") > -1;
    system.android = ua.indexOf("Android") > -1;
    system.winMobile = system.win && (ua.indexOf("IEMobile") > -1 || ua.indexOf("Windows Phone") > -1);
    system.ios = system.iphone || system.ipod || system.ipad;

    return { engine: engine, browser: browser, system: system };
})();

// 使用示例：先看能力，再看引擎
function addEvent(el, type, handler) {
    if (typeof el.addEventListener === "function") {
        el.addEventListener(type, handler, false);   // 标准路径
    } else if (typeof el.attachEvent === "function") {
        el.attachEvent("on" + type, handler);       // IE8-
    } else {
        el["on" + type] = handler;                   // DOM0 兜底
    }
}
```

说明：注意 `addEvent` 这个例子**只用了能力检测**，完全没有用到 `client`。这正是应当追求的形态——`client` 只在能力检测无法表达差异时才登场。

```mermaid
mindmap
  root((client 探测结果))
    engine 呈现引擎
      ie Trident
      gecko
      webkit 含 Blink
      khtml
      opera Presto
      ver
    browser 浏览器
      ie
      firefox
      safari
      chrome
      opera
      konq
    system 平台与设备
      win mac x11
      iphone ipod ipad
      android winMobile
    使用纪律
      业务代码只调用能力检测
      client 仅在能力无法表达时登场
      过期分支定期清理
```

图解说明：

- 三个对象对应三层信息：**引擎**最稳定（多个浏览器共享）、**浏览器**次之、**平台与设备**最易过期。
- 正确的用法是「先看能力，再看引擎」：`addEvent` 这类函数只用能力检测，`client` 留给能力检测表达不了的差异。
- 把探测结果收敛成这样一个模块（而不是散落在业务代码里），是为了能在支持范围变化时一次性清理死分支。

## 四、典型示例：按能力选择代码路径

下面是一个把「能力检测优先」落到实处的完整小例子：实现一个跨浏览器的文本占位符（placeholder）功能。

```js
function setPlaceholder(input, text) {
    // 1) 优先使用原生能力
    if ("placeholder" in input) {
        input.placeholder = text;
        return;
    }

    // 2) 降级：自己模拟占位符
    var isPlaceholderShowing = false;

    function show() {
        if (input.value === "") {
            input.value = text;
            input.style.color = "#999";
            isPlaceholderShowing = true;
        }
    }
    function hide() {
        if (isPlaceholderShowing) {
            input.value = "";
            input.style.color = "";
            isPlaceholderShowing = false;
        }
    }

    addEvent(input, "focus", hide);
    addEvent(input, "blur", show);
    show();
}
```

输出说明：支持 `placeholder` 的浏览器走第一分支，行为与原生一致；不支持的浏览器走降级分支，通过 focus/blur 模拟。如果不判断 `isPlaceholderShowing`，用户清空输入后再失焦会把占位符当成真实值提交——这是降级实现中最常见的缺陷。

## 五、常见问题与注意事项

1. **不要用浏览器名代替能力**。`if (isIE) { … }` 这类代码在浏览器升级后必然腐坏。写清「我需要什么能力」，让代码自适配。
2. **UA 字符串只作为最后手段**。它可伪造、正在被削减精度，而且每条规则背后都有一段历史包袱。如果必须使用，务必给每条正则写注释说明依据，并在浏览器大版本发布后回归验证。
3. **检测代码必须无副作用**。不要为了探测而修改页面可见状态、发起网络请求或改动用户数据；探测用的节点/变量用完即弃。
4. **用 `typeof` 而不是真值判断**。`if (obj.method)` 会被「存在但不可调用」的值骗过，`typeof obj.method === "function"` 更稳妥。
5. **注意顺序与互相包含的标记**。UA 中 `like Gecko`、`Safari/`、`Chrome/` 会同时出现在同一条字符串里，判断顺序错了就会误判。
6. **区分「引擎版本」与「浏览器版本」**。Safari 的版本号在 `Version/` 里，WebKit 版本在 `AppleWebKit/` 里，两者不同，混用会得到错误结论。
7. **移动端判断容易过期**。iPadOS 桌面 UA、折叠屏、桌面模式切换都会打破静态规则；触摸相关判断优先用 `navigator.maxTouchPoints` 等能力。
8. **及时删除过期的检测分支**。当最低支持版本提高后，死掉的怪癖/UA 分支会增加维护与理解成本，应当定期清理。
9. **UA 冻结与 UA-CH**。现代 Chrome 提供 `navigator.userAgentData`（Client Hints）以替代部分 UA 信息，可按需请求更高精度的平台/版本数据。**具体可用字段与启用策略以具体版本为准**，不要把它当作跨浏览器的通用能力。
10. **隐私与合规**。UA 与 Client Hints 都属于环境指纹的一部分，不要把指纹用于安全决策或跨站追踪。

## 六、小结

- 客户端检测用于应对「同一份代码跑在不同宿主环境」的差异，手段按推荐程度排序为：**能力检测 → 怪癖检测 → 用户代理检测**。
- **能力检测**只问「有没有这项能力」，是首选方案；要注意用 `typeof` 判断可调用性、必要时验证实际行为、并用 try/catch 兜底。
- **怪癖检测**只问「有没有这个缺陷」，用于绕开特定版本的已知 Bug；探测必须无副作用，并且应当随支持范围变化及时清理。
- **用户代理检测**是最后手段。UA 字符串是历史兼容性的沉积层，可伪造且信息正被削减；识别时应「先引擎、再浏览器、再平台/设备」，每条规则都要有依据。
- 真正成熟的实践是：**把检测代码收敛到少数几个模块里，业务代码只调用能力检测结果**；随着目标浏览器集合的演进，不断删除不再需要的检测分支。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
