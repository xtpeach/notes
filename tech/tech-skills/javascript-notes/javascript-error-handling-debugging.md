---
title: JavaScript<错误处理与调试>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<错误处理与调试>

> **一句话**：错误处理要回答三件事——「这是什么错」（分类）、「谁该处理它」（捕获与传播）、「怎么处理才算对」（兜底、上报、可观测），核心纪律是既不掩盖问题也不到处糊 try。

## 背景：为什么 JavaScript 难调试

由于 JavaScript 本身是动态语言，而且多年来一直没有固定的开发工具，因此人们普遍认为它是一种最难于调试的编程语言。脚本出错时，浏览器通常会给出类似于“object expected”（缺少对象）这样的消息，没有上下文信息，让人摸不着头脑。ECMAScript 第 3 版致力于解决这个问题，专门引入了 `try-catch` 和 `throw` 语句以及一些错误类型，意在让开发人员能够适当地处理错误。几年之后，Web 浏览器中也出现了一些 JavaScript 调试程序和工具。2008 年以来，大多数 Web 浏览器都已经具备了一些调试 JavaScript 代码的能力。

这段历史说明了错误处理的两条主线：

1. **语言层面**：用 `try-catch-finally` 捕获运行时错误，用 `throw` 主动抛出，用标准错误类型分类，用自定义错误携带业务语义；
2. **工具层面**：用浏览器开发者工具断点调试，用 `console` 输出，用全局错误事件做兜底与上报。

要建立正确的处理策略，必须先分清两类错误：

- **语法错误（SyntaxError）**：代码根本解析不过，在**解析阶段**就失败，整段脚本不会执行，`try-catch` 也捕获不到（除非用 `eval` 或 `new Function` 动态解析）；
- **运行时错误**：解析通过、运行过程中才抛出（访问 `undefined` 的属性、类型不匹配、JSON 解析失败等），这类才可以用 `try-catch` 捕获。

## 一、标准错误类型

ECMAScript 内置了一组错误类型，它们都继承自 `Error`。常见的有：

| 类型 | 触发场景 |
| --- | --- |
| `Error` | 所有错误的基类，一般不直接使用 |
| `EvalError` | 与 `eval()` 相关的错误（现代实现中很少直接抛出） |
| `RangeError` | 数值超出允许范围，如 `new Array(-1)`、栈溢出、非法小数位数 |
| `ReferenceError` | 访问未声明的变量 |
| `SyntaxError` | 语法非法，如 `JSON.parse('{bad}')`、`new Function('a b')` |
| `TypeError` | 类型不对，如 `undefined.foo`、`null.foo`、把非函数当函数调用 |
| `URIError` | `encodeURI` / `decodeURIComponent` 遇到非法序列 |
| `AggregateError` | 多个错误被聚合成一个（如 `Promise.any` 全部失败） |

错误对象的属性（具体字段因引擎而异，以下为通用部分）：

```js
try {
  JSON.parse('{ bad json }');
} catch (err) {
  console.log('name    :', err.name);      // "SyntaxError"
  console.log('message :', err.message);   // 引擎生成的说明文字
  console.log('instanceof Error :', err instanceof Error);         // true
  console.log('instanceof SyntaxError :', err instanceof SyntaxError); // true
  console.log('stack   :', err.stack);     // 调用栈文本（各引擎格式不同，非标准但普遍支持）
}
```

`name` 和 `message` 是 `Error` 规定的两个属性；`stack` 虽非早期标准的一部分，但所有主流引擎都提供，是定位问题最重要的信息。较新的标准还增加了 `cause` 属性，用于在包装错误时保留原始错误。

```mermaid
mindmap
  root((Error))
    运行时错误
      TypeError
        undefined.foo / null.foo
        把非函数当函数调用
      ReferenceError
        访问未声明变量
        严格模式下隐式全局
      RangeError
        new Array 负长度
        栈溢出 / 非法小数位
      URIError
        decodeURIComponent 非法序列
      EvalError
        与 eval 相关, 现代很少直接抛
      AggregateError
        Promise.any 全部失败
    语法错误
      SyntaxError
        JSON.parse 非法
        new Function 非法
        整段脚本不执行
        try-catch 捕获不到
    自定义错误
      ValidationError
      NetworkError
      业务错误携带字段
```

图解说明：

- 所有标准错误类型都继承自 `Error`，所以 `err instanceof Error` 恒为真，`err.name` 才是区分类型的主要依据。
- 语法错误是唯一的「例外」：它发生在解析阶段，整段脚本不执行，`try-catch` 和 `window.onerror` 都拿不到它。
- 自定义错误继承 `Error` 的价值在于既能用 `instanceof` 精确分流，又能带上业务字段（如出错的表单字段名）。

## 二、try-catch-finally

### 2.1 基本用法

```js
try {
  // 可能出错的代码
  const data = JSON.parse(rawText);
  console.log('解析成功：', data);
} catch (err) {
  // 出错时执行；err 是被抛出的值（不一定是 Error 实例）
  console.error('解析失败：', err.name, err.message);
} finally {
  // 无论是否出错都会执行，常用于释放资源
  console.log('清理完成');
}
```

关键规则：

- **`finally` 一定执行**（除非进程被终止）。即使 `try` 或 `catch` 里有 `return`，`finally` 仍会在函数返回前执行；
- `finally` 里的 `return` 会**覆盖** `try`/`catch` 中的返回值，这是常见的隐蔽 bug，应当避免；
- `catch` 绑定的变量只在 catch 块内可见（ES2019 起可省略绑定，写成 `catch { }`）；
- **`try-catch` 只能捕获同步错误**。异步回调里抛出的错误不会冒泡到这个 `try` 里。

```mermaid
flowchart TD
    A[进入 try 块] --> B{执行中抛出值?}
    B -->|否| C[try 块正常走完]
    C --> D[执行 finally]
    B -->|是| E{有 catch 块吗?}
    E -->|没有| F[finally 仍执行<br/>然后向上抛出]
    E -->|有| G[绑定 err, 执行 catch]
    G --> H{catch 里做了什么?}
    H -->|处理掉, 不再抛| D
    H -->|重新 throw| I[finally 执行<br/>然后继续向上抛]
    H -->|return| D
    D --> J{finally 里有 return 吗?}
    J -->|有| K[返回值被 finally 覆盖<br/>隐蔽 bug, 应避免]
    J -->|没有| L[按 try/catch 的结果返回]
```

图解说明：

- `finally` 在图上有三条汇入路径（正常走完、catch 处理完、catch 里 return），这正是「finally 一定执行」的字面含义。
- `finally` 里的 `return` 会把函数返回值整个替换掉，且上层不会收到异常——这是最隐蔽的一类 bug。
- `catch` 里不认识错误时重新 `throw`，是「不该在这一层处理」的标准表达方式，不要为了省事吞掉。

```text
错误传播的两条路（同步 vs 异步）

同步调用栈 —— try-catch 能接住
  调用方
    └─ try {
         └─ 被调函数 A
              └─ 被调函数 B  ──throw──> 冒泡回最近的 catch ✓
       } catch (err) { 接住 }

异步回调 —— try-catch 接不住
  调用方
    └─ try {
         └─ setTimeout(() => { throw })   ← 定时器到期时调用栈早已清空
       } catch (err) { 永远走不到 ✗ }

  正确做法：把 try-catch 搬进回调内部
    setTimeout(() => {
      try { ... } catch (err) { 在回调内处理 }   ✓
    })

  Promise / async-await 另有一套传播规则
    then 里 throw   →  变成 rejection  →  .catch() 接住
    await 的函数抛 →  在当前 async 函数内被 try-catch 接住
    顶层忘记 catch →  unhandledrejection 事件
```

图解说明：

- 异步回调执行时，外层的 `try` 早就出栈了，所以「包一层 try 就万事大吉」这种直觉是错的。
- Promise 把同步抛出自动转成 rejection，这是它比裸回调好用的一个重要原因。
- 兜底位置各不相同：回调时代靠回调内部 try，Promise 时代靠 `unhandledrejection` 事件。

```js
// 常见误区：捕获不到异步错误
try {
  setTimeout(() => {
    throw new Error('异步错误'); // 这个错误不会落到下面的 catch
  }, 0);
} catch (err) {
  console.log('永远走不到这里');
}

// 正确做法：在异步回调内部自己处理
setTimeout(() => {
  try {
    throw new Error('异步错误');
  } catch (err) {
    console.log('在回调内捕获：', err.message); // 输出 "在回调内捕获：异步错误"
  }
}, 0);
```

### 2.2 什么时候该用 try-catch

不要把整个函数都包进 `try`。正确原则是：**只在“预期可能失败、并且失败后有恢复/降级方案”的地方用**。

适合用：

- 解析外部输入（`JSON.parse`、正则、日期字符串）；
- 访问可能不存在的对象属性（可选链 `?.` 之外需要兜底的场景）；
- 调用第三方 SDK / 浏览器 API（`localStorage`、权限相关 API）；
- 网络请求后的数据处理。

不适合用：

- 把类型错误这类**代码 bug** 静默吞掉——那样只会让错误更难查；
- 用空 `catch {}` 掩盖问题而不记录日志。

```js
// 不好：把 bug 也吞掉了
try {
  render();
} catch (e) { /* 什么都不做 */ }

// 好：区分“预期内的失败”与“意料之外的错误”
function loadSettings(raw) {
  let settings;
  try {
    settings = JSON.parse(raw);
  } catch (err) {
    console.warn('本地设置损坏，使用默认设置：', err.message);
    settings = {};
  }
  return Object.assign({ theme: 'light', fontSize: 14 }, settings);
}
console.log(loadSettings('{"theme":"dark"}')); // { theme: 'dark', fontSize: 14 }
console.log(loadSettings('not json'));         // { theme: 'light', fontSize: 14 }
```

```mermaid
flowchart TD
    A[这段代码可能抛错] --> B{失败是「预期内」的吗?}
    B -->|是: 外部输入/第三方 API/存储不可用| C{这一层能做决策吗?}
    C -->|能: 有降级方案| D[try-catch + 降级<br/>并记一条 warn]
    C -->|不能: 只能判断成败| E[包装成业务错误带上 cause<br/>继续向上抛]
    B -->|否: 是代码 bug| F[不要 catch<br/>让它暴露出来]
    F --> G[靠严格模式 / Linter / 测试提前发现]
    D --> H{需要上报吗?}
    H -->|需要| I[带上足够上下文上报]
    H -->|不需要, 已降级| J[用户侧有提示即可]
    E --> K[上层在能决策的那一层处理]
```

图解说明：

- 判断标准是「失败是否预期内」：外部输入失败是预期内的，类型错误这种代码 bug 不是。
- 把代码 bug 用空 `catch` 吞掉，是把「立刻能发现的错误」变成「线上几个月后才被用户报出来的问题」。
- 错误应当在「能做决策的那一层」处理，底层过早 catch 会让上层误以为操作成功。

```text
三种「处理」方式的对照

空 catch（最差）
  try { render() } catch (e) {}
  → 错误消失, bug 变成静默的数据错乱
  → 唯一可接受的例外: 已经确认可忽略且写明理由

降级（正确）
  try { settings = JSON.parse(raw) }
  catch { settings = {}; console.warn('设置损坏, 用默认值') }
  → 用户不受影响, 开发能看到 warn

包装上抛（分层架构推荐）
  catch (err) { throw new Error('配置加载失败', { cause: err }) }
  → 上层拿到业务语义, 排查时还能看到根因
```

图解说明：

- 三种写法不是风格差异，而是「信息保留程度」的差异：越靠后，排查线索越多。
- 降级方案必须配日志，否则「用户没报错」会掩盖数据源已经损坏的事实。
- `cause` 是分层架构的关键：既不把底层实现细节暴露给上层，又不丢掉原始错误。

### 2.3 throw 与自定义错误

`throw` 后面可以跟任意值，但**强烈建议只抛 `Error` 实例**。抛出字符串或普通对象会丢失堆栈信息，也不便于 `instanceof` 判断。

```js
// 不好
throw '参数错误';

// 好
throw new Error('参数错误');
throw new TypeError('参数必须是字符串');
```

自定义错误类型（ES5 兼容写法）：

```js
function ValidationError(field, message) {
  Error.call(this, message);
  this.name = 'ValidationError';
  this.field = field;
  this.message = message;
  this.stack = new Error(message).stack;
}
ValidationError.prototype = Object.create(Error.prototype);
ValidationError.prototype.constructor = ValidationError;

function validateAge(age) {
  if (typeof age !== 'number' || Number.isNaN(age)) {
    throw new ValidationError('age', '年龄必须是数字');
  }
  if (age < 0 || age > 150) {
    throw new ValidationError('age', '年龄超出合理范围');
  }
  return true;
}

try {
  validateAge('abc');
} catch (err) {
  if (err instanceof ValidationError) {
    console.log(`字段 ${err.field} 校验失败：${err.message}`);
    // 输出 "字段 age 校验失败：年龄必须是数字"
  } else {
    throw err; // 不认识的错误原样抛出，不要吞掉
  }
}
```

> 用 ES2015+ 的 `class extends Error` 写自定义错误更简洁，但需要注意：在转译为 ES5 的旧环境中，`extends Error` 可能导致 `instanceof` 失效，具体取决于转译配置，以实际构建结果为准。

### 2.4 错误包装与 cause

在分层架构里，上层通常不希望暴露底层的实现细节，但又要保留排查线索。较新的标准提供了 `cause` 选项：

```js
function readConfig() {
  try {
    return JSON.parse(rawConfig);
  } catch (err) {
    throw new Error('配置加载失败', { cause: err }); // 保留原始错误
  }
}

try {
  readConfig();
} catch (err) {
  console.log('外层：', err.message);                  // "配置加载失败"
  console.log('根因：', err.cause && err.cause.message); // JSON 的原始报错
}
```

> `cause` 是较新加入的特性，旧引擎可能不支持，需要确认目标环境或使用 Polyfill，以具体版本为准。

## 三、异步错误处理

Promise 体系有自己的错误传播规则：**Promise 内的同步错误会被自动转成 rejected**。

```js
// 同步抛出也会变成 rejection
Promise.resolve().then(() => {
  throw new Error('在 then 中出错');
}).catch((err) => {
  console.log('被 catch 捕获：', err.message);
});

// async/await：用 try-catch 即可
async function fetchUser(id) {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) {
      // fetch 对 4xx/5xx 不会 reject，需要自己判断
      throw new Error(`请求失败，状态码 ${res.status}`);
    }
    return await res.json();
  } catch (err) {
    console.error('获取用户失败：', err.message);
    throw err; // 继续向上抛，让调用方决定
  }
}
```

必须记住的两条：

- **`await` 只在当前 async 函数内生效**，最外层 async 函数的返回值仍是一个 Promise，必须 `.catch()`；
- **未处理的 Promise 拒绝**不会自动变成全局 `error` 事件，而是触发 `unhandledrejection`。

```js
// 顶层兜底：任何 Promise 忘记 catch 都能被发现
window.addEventListener('unhandledrejection', (event) => {
  console.error('未处理的 Promise 拒绝：', event.reason);
  // event.preventDefault(); // 阻止浏览器默认的控制台报错
  reportError({ type: 'unhandledrejection', reason: String(event.reason) });
});
```

## 四、全局错误捕获

### 4.1 error 事件与 window.onerror

```js
window.onerror = function (message, source, lineno, colno, error) {
  console.log('错误信息：', message);
  console.log('来源文件：', source);
  console.log('行列：', lineno, colno);
  console.log('错误对象：', error);       // 跨域脚本可能拿不到
  // 返回 true 可以阻止浏览器默认的错误提示
  return false;
};
```

`window.onerror` 是**同步运行错误**的统一入口（语法错误发生在解析阶段，无法捕获）。它的局限：

- 跨域脚本的 `error` 对象会被屏蔽为 “Script error.”，需要给脚本标签加 `crossorigin="anonymous"` 并让服务器返回 CORS 头，才能拿到详细信息；
- 资源加载错误（图片、脚本、样式表）**不会冒泡到 `window.onerror`**，需要用捕获阶段监听：

```js
// 资源加载失败（img / script / link 等）
window.addEventListener('error', (event) => {
  const target = event.target;
  if (target && target !== window) {
    console.warn('资源加载失败：', target.src || target.href);
  }
}, true); // 必须捕获阶段
```

```mermaid
flowchart TD
    A[页面上发生了错误] --> B{错误发生在哪?}
    B -->|同步运行时代码| C[window.onerror<br/>或 window 'error' 事件]
    B -->|资源加载失败<br/>img/script/link| D[window 'error' 监听<br/>必须捕获阶段]
    B -->|Promise 被拒绝且无人 catch| E[unhandledrejection 事件]
    B -->|语法错误| F[谁也接不住<br/>整段脚本不执行]
    C --> G{跨域脚本?}
    G -->|是| H[只拿到 'Script error.'<br/>需 crossorigin + CORS 头]
    G -->|否| I[拿到 message/source/lineno/error]
    D --> J[event.target 是资源元素<br/>读 src / href]
    E --> K[event.reason 是拒绝原因]
    C --> L[统一进上报函数]
    D --> L
    E --> L
    F --> M[只能靠构建期检查<br/>Linter / 编译报错]
```

图解说明：

- 三条捕获通道各管一段：同步错误、资源错误、Promise 拒绝，缺一条就有一类错误永远消失在视野里。
- 资源加载错误**不冒泡**，必须用捕获阶段监听，否则监听器根本不会触发。
- 语法错误是唯一无法在运行时捕获的一类，只能靠构建期工具拦截。

```mermaid
sequenceDiagram
    participant U as 用户操作
    participant P as 页面
    participant G as 全局捕获器
    participant R as 上报函数
    participant L as 日志服务
    U->>P: 触发一段有 bug 的代码
    P-->>G: error / unhandledrejection
    G->>G: 提取 message / stack / url / ua / 版本号
    G->>G: 采样 + 限频 + 指纹去重
    G->>R: reportError(payload)
    alt 支持 sendBeacon
        R->>L: navigator.sendBeacon(可跨页面卸载)
    else 不支持
        R->>L: fetch keepalive: true
    end
    L-->>L: 按指纹聚合, 计算错误率
    L-->>G: 告警(仅新增指纹 / 错误率突增)
```

图解说明：

- 上报链路里「采样、限频、指纹去重」比「发出去」更重要：一个死循环能把日志服务直接打满。
- `sendBeacon` 的价值在于页面卸载时仍能发出，这正是用户「点了就关」的典型场景。
- 告警要克制：只对新增指纹和错误率突增告警，并设最小样本量，否则误报多了团队会开始忽略告警。

### 4.2 上报与降级

生产环境的标准做法是：全局捕获 → 采样/去重 → 上报到日志服务 → 在监控面板上聚合告警。

```js
function reportError(payload) {
  const body = JSON.stringify(Object.assign({
    url: location.href,
    ua: navigator.userAgent,
    time: Date.now()
  }, payload));

  // 优先用 sendBeacon（页面卸载时也能发出），失败则退回 fetch
  if (navigator.sendBeacon) {
    navigator.sendBeacon('/api/log', body);
  } else {
    fetch('/api/log', { method: 'POST', body, keepalive: true }).catch(() => {});
  }
}

window.addEventListener('error', (e) => {
  reportError({ type: 'error', message: e.message, stack: e.error && e.error.stack });
});
window.addEventListener('unhandledrejection', (e) => {
  reportError({ type: 'rejection', reason: String(e.reason) });
});
```

上报时注意：不要上报用户隐私数据；要做采样与频率限制，避免错误风暴打垮日志服务；给错误分指纹（按 message + 堆栈首帧），便于聚合去重。

## 五、调试工具

### 5.1 console API

`console` 不只是 `log`，常用的还有：

```js
console.log('普通输出');
console.info('提示信息');
console.warn('警告');
console.error('错误');

console.assert(1 === 2, '断言失败：1 不等于 2'); // 条件为假时才输出

// 分组
console.group('订单详情');
console.log('编号：10086');
console.log('金额：99.00');
console.groupEnd();

// 表格：展示对象数组非常直观
console.table([
  { id: 1, name: '张三', score: 90 },
  { id: 2, name: '李四', score: 78 }
]);

// 计时
console.time('render');
for (let i = 0; i < 1e5; i++) { /* 模拟耗时操作 */ }
console.timeEnd('render'); // 输出类似 "render: 3.21ms"

// 计数
console.count('click');  // click: 1
console.count('click');  // click: 2

// 调用栈
console.trace('这里是怎么被调用到的');
```

> `console.log` 在不同浏览器中的格式化输出、对象是否实时引用等细节存在差异；生产环境应移除调试日志，避免泄露信息与拖慢性能。

### 5.2 debugger 语句与断点

`debugger;` 语句写在代码中，当开发者工具打开时，解释器会在此处暂停：

```js
function calc(a, b) {
  const sum = a + b;
  debugger;            // 打开开发者工具后会在此暂停
  return sum * 2;
}
calc(1, 2);
```

断点的几种形式：

- **行断点**：在 Sources/源代码面板点击行号；
- **条件断点**：右键行号设置表达式，只有条件为真才停（例如循环里只在 `i === 50` 时停）；
- **日志断点**（部分浏览器支持）：不断点，只在控制台打印；
- **DOM 断点**：元素被修改、属性变化、子节点变化时暂停；
- **事件断点**：某个事件（如 `click`）触发时暂停；
- **XHR/Fetch 断点**：请求包含指定字符串时暂停；
- **异常断点**：抛出异常时暂停（可选择“仅未捕获”）。

### 5.3 Source Map

线上代码经过压缩打包后，报错堆栈里的行列号和变量名都不可读。**Source Map** 是解决这个问题的标准手段：构建时生成 `.map` 文件，浏览器按它把压缩后的位置映射回源码。

- 构建工具需开启 source map 生成；
- 线上要正确设置 `SourceMap` 响应头；
- 生产环境是否公开 `.map` 文件需权衡：公开便于排查但会暴露源码结构，可考虑只在内网或带鉴权的地址提供。

### 5.4 其他实用手段

- **严格模式**（`'use strict'` 或 ES Module）：把静默失败变成显式错误，例如给未声明变量赋值会直接抛 `ReferenceError`，重复参数名、给只读属性赋值都会报错；
- **Linter / 类型检查**：在运行前就发现未定义变量、拼写错误、隐式类型转换；
- **网络面板**：排查请求失败、CORS、状态码；
- **性能面板**：定位长任务与内存泄漏；
- **"Pause on exceptions"** 与 `console.trace()` 组合定位调用链。

```mermaid
flowchart TD
    A[线上/本地出现一个问题] --> B{能稳定复现吗?}
    B -->|能, 且代码是你写的| C[Sources 面板打断点]
    B -->|能, 但不知道在哪触发| D[异常断点<br/>Pause on exceptions]
    B -->|不能, 只在用户环境出现| E[先看上报的堆栈 + 环境信息]
    E --> F{堆栈可读吗?}
    F -->|不可读, 代码被压缩| G[加载 Source Map 还原行列]
    F -->|可读| H[按堆栈定位文件与行号]
    C --> I{需要条件吗?}
    I -->|循环里特定一次| J[条件断点]
    I -->|只想打日志不想停| K[日志断点]
    I -->|值被谁改了| L[DOM 断点 / 事件断点]
    I -->|想看是谁调用的| M[console.trace 调用栈]
    D --> N{错误来自网络数据吗?}
    N -->|是| O[XHR/Fetch 断点<br/>URL 含关键字时暂停]
    N -->|否| P[逐步执行, 看作用域变量]
```

图解说明：

- 调试的第一分岔是「能不能复现」：能复现就直接断点，不能复现就得依赖上报的堆栈与环境信息。
- 线上堆栈读不懂时，Source Map 是唯一解，没有它压缩后的行列号和变量名基本没有排查价值。
- 断点类型的选择依据是「你想知道什么」：条件断点解决「只看某一次」，DOM 断点解决「谁改了这个节点」，XHR 断点解决「这个请求是谁发的」。

```js
'use strict';
// 严格模式下，这行会抛 ReferenceError 而不是悄悄创建全局变量
undeclaredVariable = 1;
```

## 六、防御性编程

良好的错误处理不只是“出错了能捕获”，更是“尽量不出错”：

```js
// 1) 参数默认值与类型检查
function paginate(list, page = 1, size = 20) {
  if (!Array.isArray(list)) throw new TypeError('list 必须是数组');
  const start = (page - 1) * size;
  return list.slice(start, start + size);
}
console.log(paginate([1, 2, 3, 4, 5], 2, 2)); // [3, 4]

// 2) 可选链与空值合并：避免访问 undefined 的属性
const user = { profile: null };
console.log(user.profile?.nickname ?? '未设置'); // "未设置"

// 3) 对外部数据保持怀疑
function render(users) {
  if (!Array.isArray(users)) {
    console.warn('渲染失败：users 不是数组');
    return;
  }
  users.forEach((u) => console.log(u?.name ?? '匿名'));
}
render(null);  // 只警告，不崩溃

// 4) 网络请求永远处理失败分支
async function safeFetch(url) {
  try {
    const res = await fetch(url);
    if (!res.ok) return { ok: false, error: `HTTP ${res.status}` };
    return { ok: true, data: await res.json() };
  } catch (err) {
    return { ok: false, error: err.message };   // 转成可处理的返回值
  }
}
```

## 七、错误的可观测性与测试

### 7.1 把错误变成可观测的指标

捕获错误只是第一步，真正有价值的是把错误变成可以统计、可以告警、可以下钻的数据。一个可用的错误监控体系至少需要回答四个问题：

1. **发生了多少次？** 总量与趋势，防止“错误数量稳定增长但没人注意”。
2. **影响多少用户？** 错误率应当以“受影响会话数 / 总会话数”衡量，而不是单纯的绝对次数——一次死循环产生的十万条日志可能只影响一个用户，而十个不同用户各触发一次才是真正的高优先级问题。
3. **是什么错误？** 按错误类型、消息、堆栈首帧生成指纹并聚合，避免同一个问题被拆成几百条记录。
4. **在什么环境下出现？** 记录版本号、浏览器与系统、页面路径、用户操作标识。绝大多数“只在某个版本出现”的错误都是靠这层信息定位的。

告警策略要克制：只对“新增错误指纹”和“错误率突增”告警，并设置最小样本量阈值，否则上线期间的一次网络抖动就会触发大量误报，久了之后团队就会开始忽略告警。

### 7.2 在测试里覆盖错误路径

错误处理代码本身也需要被测试，否则它往往是“写了但从未生效”。常见做法：

- **单元测试覆盖异常分支**。用 `assert.throws` 验证非法输入会抛出预期类型的错误，用 `assert.doesNotThrow` 验证合法输入不会误报。这两类断言能防止“校验过严”与“校验失效”两种反向退化。
- **为全局兜底写集成测试**。模拟一次未捕获错误，验证它确实被上报、上报内容包含必要字段、上报失败时不影响主流程。
- **故意注入失败**。在测试环境通过配置项让依赖“必然失败”，验证降级路径（空态提示、默认值、重试）确实工作，而不是只有成功路径被测过。
- **端到端检查控制台**。有些自动化测试框架会在用例结束时断言控制台没有 `error` 级别输出，这能及时发现“被吞掉的错误”。

### 7.3 灰度与回滚也是错误处理

再完善的捕获与上报都只是事后手段。对稳定性影响最大的往往不是 try-catch，而是发布策略：分批灰度让问题在小流量下暴露；保留快速回滚能力让问题可以在几分钟内止血；开关（feature flag）让某个出问题的功能可以单独关闭而不必回滚整个版本。

与之配套的还有**错误预算**的思路：先定义可接受的错误率，消耗过快时暂停新功能发布、转而修复稳定性。没有这个约定，团队很容易在“功能优先”的惯性下把稳定性一点点透支掉。

## 八、常见问题与注意事项

1. **`try-catch` 捕获不到异步错误**。定时器、事件回调里的异常必须在其内部处理，或走 `unhandledrejection` / 全局 `error` 事件。
2. **`try-catch` 捕获不到语法错误**。语法错误发生在解析阶段，整段脚本不执行。
3. **空 `catch` 掩盖问题**。至少要记录日志，并且区分“预期失败”和“意料之外的错误”，后者应重新抛出。
4. **`finally` 里写 `return`**。会覆盖 `try`/`catch` 的返回值，属于隐蔽 bug。
5. **抛出非 Error 值**。丢失堆栈，无法 `instanceof` 判断，务必抛 `Error` 实例。
6. **自定义错误 `instanceof` 失效**。使用 `class extends Error` 并转译到 ES5 时可能出问题，要实际验证。
7. **跨域脚本报 “Script error.”**。需要 `crossorigin` 属性 + 服务器 CORS 头配合。
8. **资源加载错误不冒泡**。要用捕获阶段监听 `error` 事件。
9. **`fetch` 对 4xx/5xx 不 reject**。必须自己检查 `res.ok` / `res.status`，否则错误会被静默忽略。
10. **忘记处理 Promise 拒绝**。顶层加 `unhandledrejection` 兜底，避免错误“消失”。
11. **线上堆栈不可读**。压缩后的代码没有 source map 几乎无法排查。
12. **日志泄露隐私**。上报内容不要包含身份证号、令牌、完整请求体等敏感信息。
13. **错误风暴**。全局错误上报要做采样、去重、限频，否则一个死循环就能把日志服务打满。
14. **过早 catch**。在底层吞掉错误会让上层误以为操作成功；错误应当尽量在“能做决策的那一层”处理。

## 九、小结

JavaScript 错误处理与调试可以归纳为四件事：

- **分类**：分清语法错误与运行时错误；认识 `Error`、`TypeError`、`ReferenceError`、`RangeError`、`SyntaxError`、`URIError` 等标准类型，必要时自定义业务错误类型；
- **捕获**：`try-catch-finally` 处理同步错误；Promise 用 `.catch()` / `async-await` + `try-catch`；`window.onerror`（同步错误）、捕获阶段 `error`（资源错误）、`unhandledrejection`（Promise 拒绝）做全局兜底；
- **抛出与传播**：`throw` 只抛 `Error` 实例；错误包装时保留 `cause`；不认识错误要重新抛出，不要吞掉；
- **调试**：`console` 系列方法、`debugger`、各类断点、source map、严格模式与静态检查工具。

一条贯穿始终的原则是：**错误信息要保留，错误处理要有决策**——既不能让错误悄无声息地消失（掩盖问题），也不能把所有东西都包进 `try` 里糊掉（降低可维护性）。该兜底的地方兜底，该暴露的地方暴露，线上靠全局捕获与监控兜住，开发期靠工具与测试提前发现。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
