---
title: JavaScript<最佳实践>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<最佳实践>

## 背景：为什么需要“最佳实践”

自从 2000 年以来，Web 开发方面的种种规范、条例正在高速发展。Web 开发过去曾是荒芜地带，里面东西还都凑合，而现在已经演化成了完整的研究规范，并建立了种种最佳实践。随着简单网站成长为更加复杂的 Web 应用，同时 Web 爱好者成为了有收入的专业人士，Web 开发的世界充满了各种关于最新技术和开发方法的信息。尤其是 JavaScript，它从大量的研究和推断中获益。JavaScript 的最佳实践分成若干类，并在开发过程的不同点上进行处理。

这段话点出了最佳实践的本质：它不是某条“银弹规则”，而是**按开发阶段分类**的一组约定。写代码时关心的是可维护性和性能；联调时关心的是可调试性；上线时关心的是部署体积和安全性；面向真实用户时还要关心可访问性和国际化。把这些关注点分开，就不会陷入“为了性能牺牲可读性、为了可读性牺牲安全”的两难。

需要先说明两点前提：

1. 最佳实践会随工具链和引擎演进而变化（例如模块化从 IIFE 到 AMD/CommonJS 再到 ES Module，构建从手工合并到打包器），笔记里的结论应结合当前技术栈再确认一次，以具体版本为准。
2. 最佳实践的目标是**降低长期成本**，不是让代码看起来“高级”。能被别人读懂、能被安全修改、性能达标、行为可预测，就是好代码。

## 一、可维护性：让代码能被“下一个人”读懂

可维护性的核心是：代码写完不是结束，而是被阅读和修改的开始。

### 1.1 遵循一致的代码约定

- **命名一致**：变量用小驼峰（`userName`），构造函数/类用大驼峰（`UserCard`），常量用全大写加下划线（`MAX_RETRY`），私有成员用前导下划线（`_cache`）或放在模块作用域内不导出。
- **缩进与格式统一**：团队内统一 2 或 4 空格，统一分号策略，统一大括号位置。格式化交给工具（如 linter / formatter），不要靠人肉对齐。
- **文件与目录结构一致**：同类职责放一起，文件名反映内容（`user-service.js` 而不是 `util2.js`）。
- **风格规则工具化**：把规则写进配置文件并接入 CI，争论风格的问题交给机器。

```js
// 不好：命名无意义、职责混杂
function f(a, b) {
  var c = a * b;
  document.getElementById('x').innerHTML = c;
  return c;
}

// 好：命名表达意图，职责单一
function renderOrderTotal(unitPrice, quantity, containerId) {
  const total = unitPrice * quantity;
  const container = document.getElementById(containerId);
  if (container) {
    container.textContent = String(total); // 用 textContent 避免注入
  }
  return total;
}
```

### 1.2 写有价值的注释

- 注释解释**为什么**，不要复述**做了什么**。`i++ // i 加一` 是噪音；`// 之所以用 15ms 而不是 16ms，是因为旧版浏览器定时器精度被截断` 才有价值。
- 注释掉的代码直接删掉，历史交给版本控制。
- 公共 API 用 JSDoc 标注参数、返回值、异常，方便 IDE 提示与文档生成。
- TODO 注释带上责任人和上下文，便于检索清理。

```js
/**
 * 计算含税总价。
 * @param {number} subtotal 不含税小计
 * @param {number} taxRate  税率，0~1 之间的小数
 * @returns {number} 含税总价
 */
function calcTotal(subtotal, taxRate) {
  return subtotal * (1 + taxRate);
}
```

### 1.3 松散耦合

模块之间只通过明确的接口交互，不依赖对方的内部实现。常见做法：

- **避免直接操作别的模块的 DOM**：页面结构一变，脚本就全崩。应该由“拥有该 DOM 的模块”暴露操作方法。
- **避免全局变量**：全局名字空间是所有模块的共享可变状态，改一处、崩一片。用模块作用域 + 显式导入导出。
- **事件解耦**：模块之间通过自定义事件或消息传递通信，而不是互相直接调用。
- **把“容易变的部分”抽成配置**：阈值、选择器、接口地址等集中管理。

```js
// 不好：直接伸手去改别人的 DOM 和全局状态
window.cartTotal = 99;
document.querySelector('.header .count').innerHTML = '1';

// 好：模块暴露接口，状态封装在闭包里
const cart = (function () {
  let total = 0;
  const listeners = [];
  return {
    add(price) {
      total += price;
      listeners.forEach((fn) => fn(total));
    },
    onChange(fn) { listeners.push(fn); },
    getTotal() { return total; }
  };
})();

cart.onChange((t) => {
  document.querySelector('.header .count').textContent = String(t);
});
```

### 1.4 其他可维护性习惯

- 每个函数只做一件事，长度以“能一屏看完”为参考。
- 早返回（early return）减少嵌套层数。
- 魔术数字抽成具名常量。
- 避免“聪明过头”的写法，可读性优先于炫技。

## 二、性能：让代码跑得快，但先别过早优化

性能优化的前提是**测量**。没有 profile 数据就改代码，通常只是把代码变丑。

### 2.1 注意作用域

- **避免全局查找**：函数内反复用到的全局对象，先缓存到局部变量。局部变量查找比全局作用域链查找快，尤其是循环体内。
- **避免 `with` 语句**：`with` 会临时把一个对象插入作用域链，使引擎无法在编译期确定标识符解析位置，性能差且语义容易出错，严格模式下直接报错。
- **避免 `eval`**：`eval` 同样阻止引擎优化，还有注入风险。
- 变量声明集中在函数顶部（`var` 时代是必须的，`let/const` 时代仍是好习惯），便于看清作用域内有哪些名字。

```js
// 不好：循环体内反复解析全局对象
function bad(nodes) {
  for (let i = 0; i < nodes.length; i++) {
    document.getElementById('msg').innerHTML += nodes[i].name; // 还触发了重复 DOM 写入
  }
}

// 好：缓存全局引用 + 缓存长度 + 一次性写入
function good(nodes) {
  const msg = document.getElementById('msg');
  const len = nodes.length;
  let html = '';
  for (let i = 0; i < len; i++) {
    html += nodes[i].name;
  }
  msg.innerHTML = html; // 注意：内容必须是已转义/可信的
}
```

### 2.2 避免不必要的属性查找

对象属性查找的代价高于局部变量。对同一个对象属性反复使用时，用局部变量缓存：

```js
// 不好：每次循环都做一次属性查找
for (let i = 0, len = arr.length; i < len; i++) { /* 已缓存长度，较好 */ }

// 不好：深层属性链在循环里被反复求值
for (let i = 0; i < items.length; i++) {
  total += items[i].price.value * config.currency.rate;
}

// 好：把不变的链条提到循环外
const rate = config.currency.rate;
let total = 0;
for (let i = 0, len = items.length; i < len; i++) {
  total += items[i].price.value * rate;
}
```

### 2.3 优化循环

- 循环体里不要做可以提到循环外的计算（属性查找、函数创建、DOM 查询、正则编译）。
- 倒序循环在某些引擎上略快，因为和零比较比和变量比较更简单，但收益有限，**不要为此牺牲可读性**；现代引擎大多能自行优化。
- `forEach`/`map` 可读性好，但存在闭包调用开销；性能敏感的热路径可用经典 `for` 循环。

### 2.4 最小化语句数

- 合并声明：`let a = 1, b = 2;`
- 使用数组字面量和对象字面量，而不是 `new Array()` / `new Object()`（字面量更快也更短）。
- 用增量赋值 `count++`、复合赋值 `n += 2`。
- 用模板字符串或数组 `join` 拼接字符串，避免在大循环里反复做字符串连接（引擎一般已优化，但仍应先构建片段再一次写入 DOM）。

### 2.5 DOM 相关性能

- **减少 DOM 操作次数**：批量修改时先把节点移出文档（`DocumentFragment` 或先 `removeChild`），改完再插回；避免“读—写—读—写”交替导致的强制同步布局（layout thrashing）。
- **事件委托**：利用事件冒泡，在祖先节点上只绑定一个处理函数，通过 `event.target` 判断来源。节点多时能显著减少监听器数量和内存占用。
- **避免在循环中查询 DOM**：查询结果缓存到变量。
- **慎用 `innerHTML` 拼接大量内容**：性能上尚可，但有注入风险，必须先转义。

```js
// 事件委托示例：一个监听器处理任意数量的按钮
document.getElementById('list').addEventListener('click', function (event) {
  const btn = event.target.closest('[data-id]');
  if (!btn) return;                 // 点到空白处直接返回
  console.log('点击了条目：', btn.dataset.id);
});
```

```js
// 批量插入节点：DocumentFragment 一次性挂载
const fragment = document.createDocumentFragment();
for (const item of data) {
  const li = document.createElement('li');
  li.textContent = item.title;
  fragment.appendChild(li);
}
document.getElementById('list').appendChild(fragment); // 只触发一次重排
```

### 2.6 避免重复查询与重复计算

- 缓存 DOM 引用、缓存计算结果（memoization）。
- 不要在每次事件回调里重新创建正则表达式和大对象。
- 定时器用完及时 `clearTimeout` / `clearInterval`。

## 三、部署：让代码安全、尽快地到达用户

### 3.1 构建步骤

- **代码检查**：静态检查（linter）提前暴露未定义变量、隐式全局、不可达代码等问题。
- **测试**：单元测试 + 关键路径的集成测试，自动化跑在 CI 上。
- **合并与压缩**：减少文件数与体积。压缩（minify）会去掉空白、注释、缩短局部变量名；混淆（mangle）强度更高但排查问题困难，二者不要混为一谈。
- **保留 source map**：线上代码报错时能定位到源码位置。

### 3.2 HTTP 与加载优化

- **减少 HTTP 请求**：合并文件、内联小图标（SVG 雪碧图、内联 SVG）。
- **使用 CDN**：把静态资源放到离用户近的节点。
- **合理设置缓存**：对带内容哈希的文件名设置长缓存，对入口 HTML 设置短缓存或协商缓存。
- **脚本放底部或加 `defer`**：避免阻塞解析。
- **开启压缩传输**：gzip / brotli 体积能显著下降。

```html
<!-- 阻塞解析：脚本下载并执行完才继续 -->
<script src="app.js"></script>

<!-- defer：并行下载，DOM 解析完成后按顺序执行 -->
<script src="app.js" defer></script>

<!-- async：并行下载，下载完立刻执行，顺序不保证 -->
<script src="analytics.js" async></script>

<!-- type="module"：默认 defer，且按模块依赖图加载 -->
<script type="module" src="main.js"></script>
```

### 3.3 容量与监控

- 关注包体积（构建产物分析），警惕“为了一个小功能引入一个大库”。
- 上线后保留错误上报与性能指标，性能优化要基于真实数据闭环。

## 四、安全性：不要信任任何输入

### 4.1 注入与 XSS（跨站脚本）

原则：**数据永远不要当代码执行**。

- **慎用 `eval`、`new Function`、`setTimeout("字符串")`**：它们把字符串当代码执行。
- **`innerHTML` / `outerHTML` / `document.write` 只能插入可信内容**。插入用户输入前必须转义。安全的首选是 `textContent`，它只写入文本。
- 使用框架时优先用默认的转义机制，不要随手用“跳过转义”的 API。

```js
// 危险：用户输入被当作 HTML 解析
commentBox.innerHTML = userInput;

// 安全：只作为文本写入
commentBox.textContent = userInput;

// 需要富文本时：先转义或用成熟的净化库
function escapeHtml(str) {
  return str.replace(/[&<>"']/g, (ch) => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
  }[ch]));
}
```

### 4.2 跨站请求伪造（CSRF）与 Cookie

- 涉及状态变更的请求使用合适的动词（非 GET），并配合服务端校验的令牌（CSRF token）。
- Cookie 设置 `HttpOnly`（脚本不可读，降低 XSS 窃取风险）、`Secure`（仅 HTTPS 传输）、`SameSite`（限制第三方上下文携带）。

### 4.3 跨域与数据

- **不要为了绕开同源策略而使用 `JSONP`**：它本质上就是“执行对方返回的代码”，已被 CORS 取代。
- 敏感数据不要放在前端可读的地方；前端校验只是为了体验，服务端必须重新校验。
- 不要把密钥、令牌硬编码进前端代码或提交到仓库。

### 4.4 其他

- 依赖库及时更新，关注安全公告；锁定版本并审查新增依赖。
- 启用 CSP（内容安全策略）限制脚本来源，作为 XSS 的纵深防御。

## 五、可访问性与国际化

- **可访问性**：语义化标签、键盘可达、可见焦点、图片有 `alt`、表单控件有关联 `label`；动态更新内容时考虑 `aria-live`。用真实读屏软件或自动化工具检查。
- **国际化**：避免把文案硬编码进脚本；日期、金额、数字用 `Intl` 系列 API 按 locale 格式化；布局预留文案长度变化的余量；字符编码统一为 UTF-8。

```js
// 数字与日期按地区格式化
console.log(new Intl.NumberFormat('zh-CN', {
  style: 'currency', currency: 'CNY'
}).format(1234.5));   // 输出 "¥1,234.50"

console.log(new Intl.DateTimeFormat('zh-CN', {
  dateStyle: 'long'
}).format(new Date('2026-01-01')));
// 输出类似 "2026年1月1日"（具体格式以运行时 ICU 数据为准）
```

## 六、测试与质量保障

前面几节讲的是“写的时候怎么做”，这一节讲“怎么确认做对了”。可维护性之所以重要，很大程度上是因为它决定了代码**可不可以被测试**；而性能与安全约定也只有在有自动化验证的前提下才不会随时间腐化。

**分层测试。** 纯逻辑（数据转换、计算、格式化）应当抽成不依赖 DOM 的函数，用单元测试覆盖边界值与异常分支；与 DOM、事件相关的部分用少量集成测试覆盖关键交互；端到端测试只覆盖最核心的用户路径（登录、下单、支付），因为它最慢也最容易不稳定。测试金字塔的常见比例是“单元多、集成少、端到端更少”，具体比例依项目而定。

**测试要测行为，不要测实现。** 断言“函数返回了正确结果”比断言“内部调用了某个方法”更有价值：后者会让重构变成改测试。命名上用“场景 + 期望”的句式，例如“当金额为负数时应当抛出参数错误”，这样失败时的报错信息本身就能说明问题。

**把约定变成可执行的检查。** 代码风格、禁止使用某类危险 API、禁止引入过大的依赖，这些都不应该只写在文档里。正确做法是写进配置文件并接入 CI：提交时自动跑检查，不通过就不允许合并。文档会过期，CI 不会。

**错误路径也要测。** 很多项目只测成功路径，结果一上线遇到超时、空数据、格式错误就崩。至少要覆盖三类：输入非法（空值、类型不对、超长）、依赖失败（接口报错、超时）、环境受限（存储不可用、权限被拒）。

**可调试性也是质量的一部分。** 保留 source map、为关键流程留下结构化日志、错误上报带上足够上下文（版本号、用户操作步骤标识、请求 ID）。没有这些，线上问题只能靠猜。日志内容要脱敏，不能把用户隐私写进日志。

**定期做评审与重构。** 代码评审的重点不是挑格式毛病（那是工具的事），而是看：职责是否清晰、边界是否考虑周全、有没有重复逻辑、有没有把不该耦合的东西耦合在一起。评审意见要落到具体行与理由上，避免“感觉不好”这类无法执行的反馈。

## 七、常见问题与注意事项

1. **过早优化**：没有测量就重构，收益不明却降低了可读性。先 profile，再优化热点。
2. **为了“性能”写反人类代码**：现代引擎对常见模式已有很多优化，收益微小的技巧不值得。
3. **`innerHTML` 一把梭**：既是性能问题也是安全问题，且会清空元素上已绑定的事件监听器（事件委托不受影响，挂在父节点上的监听器仍在）。
4. **缓存 DOM 引用后页面被替换**：单页应用里节点被替换后，缓存的引用会指向已脱离文档的节点，需要重新查询或改用事件委托。
5. **全局变量泄漏**：忘写 `var/let/const` 在非严格模式下会创建全局变量，开启严格模式（`'use strict'` 或 ES Module）可以让它直接报错。
6. **压缩后无法调试**：务必生成 source map，并在测试环境保留未压缩版本。
7. **缓存策略错误**：入口文件加长缓存会导致发版后用户拿不到新版本。
8. **把前端校验当安全边界**：前端校验只影响体验，真正的校验必须在服务端。

## 八、小结

JavaScript 的最佳实践可以归到四个筐里：

- **可维护性**：统一约定、有价值的注释、松散耦合、职责单一；
- **性能**：注意作用域、避免全局查找与 `with`、避免不必要的属性查找、优化循环、最小化语句数、减少 DOM 操作与事件委托、避免重复查询；
- **部署**：构建检查与测试、合并压缩、source map、CDN 与缓存、合理的加载策略；
- **安全性与通用质量**：不信任输入、避免 `eval`、谨慎使用 `innerHTML`、正确处理 Cookie 与跨域，再加上可访问性与国际化。

它们在开发过程的不同点上生效：编码时遵守可维护性与性能约定，联调时依赖调试工具与测试，上线时落实部署与安全策略，面向用户时补齐可访问性与国际化。最后一条元规则是：**规则会变，测量与验证不会过时**——任何结论都应以具体版本、具体业务场景下的实测为准。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax%20%E4%B8%8E%20comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom%20%E6%89%A9%E5%B1%95.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2%20%E5%92%8C%20dom3.md)
