---
title: JavaScript<Ajax 与 Comet>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<Ajax 与 Comet>

> **一句话**：Ajax 解决「页面不卸载就能换数据」，Comet 反过来解决「服务器主动把数据推给页面」；两者今天都被 `fetch` / `EventSource` / `WebSocket` 封装了一层，但底层机制没变。

## 一、背景：Ajax 是怎么来的

2005年，Jesse James Garrett 发表了一篇在线文章，题为“Ajax: A new Approach to Web Application”。他在这篇文章里面介绍了一种技术，用他的话说，就叫 Ajax，是对 Asynchronous JavaScript + XML 的简写。这一技术能够像服务器请求额外的数据而无须卸载页面，会带来更好的用户体验。Garrett 还解释了怎样使用这一技术改变自从 Web 诞生以来就一直沿用的“单击，等待”的交互模式。

在没有 Ajax 的年代，Web 的基本交互模型是“提交表单 → 整页跳转 → 等待重新渲染”。每一次数据更新都要卸载整个页面、重建整个 DOM，用户看到的是一次明显的白屏或刷新，交互被打断。Ajax 的核心贡献不在于某项新技术（HTTP 请求早就可以通过隐藏 iframe、`Image` 对象等手段在后台发出），而在于它把**在页面不卸载的前提下向服务器请求额外数据**这件事，变成了浏览器内置、语言层面一等公民支持的编程模型。

Ajax 这个名字里的三个词分别对应：

- **Asynchronous（异步）**：请求发出后脚本不阻塞，可以继续响应用户操作，响应到达时再通过事件回调处理。
- **JavaScript**：由脚本发起请求、由脚本处理响应。
- **XML**：早期响应数据的主要载体（实际上今天绝大多数场景已经改用 JSON）。

## 二、核心概念与原理

### 2.1 请求的完整生命周期

一次 Ajax 请求在浏览器内部大致经历这几个阶段：

1. 脚本创建 `XMLHttpRequest` 对象；
2. 调用 `open()` 初始化请求（此时并未真正发出）；
3. （可选）调用 `setRequestHeader()` 追加请求头；
4. 调用 `send()` 真正把请求送到网络层；
5. 浏览器在后台等待，期间 `readyState` 从 1 逐步推进到 4；
6. 响应到达，`readyState` 变为 4，触发 `readystatechange`（以及更现代的 `load`）事件；
7. 脚本读取 `status`、`responseText` / `responseXML` 等属性，把数据写进页面。

关键点：**页面始终没有被卸载**。浏览器的历史记录、滚动位置、已输入的表单内容、JS 运行时状态都保持不变，只更新需要更新的那一小块 DOM。

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as 页面脚本(主线程)
    participant X as XMLHttpRequest
    participant N as 浏览器网络层
    participant S as 服务器
    U->>P: 点击「查询」
    P->>X: new XMLHttpRequest()
    P->>X: open('GET', url, true)
    P->>X: setRequestHeader(...)
    P->>X: send(null)
    X->>N: 请求进入网络层
    Note over P,U: 主线程空闲, 用户可继续操作
    N->>S: HTTP 请求
    S-->>N: 响应头
    N-->>X: readyState=2 触发 readystatechange
    S-->>N: 响应体分块
    N-->>X: readyState=3 触发 progress
    S-->>N: 响应结束
    N-->>X: readyState=4 触发 load
    X-->>P: onload / onreadystatechange 回调
    P->>P: 判断 status, 读 responseText/response
    P-->>U: 局部更新 DOM(页面不卸载)
```

图解说明：

- 从 `send()` 到回调之间，主线程完全空闲——这正是「异步」的意义，用户可以继续滚动、输入、点别的按钮。
- 一次请求会触发多次 `readystatechange`（2、3、4），只有 readyState 为 4 时才可能读到完整响应。
- 整个过程中页面从未卸载，所以历史记录、滚动位置、已输入内容全部保留，这就是 Ajax 体验优于整页跳转的根本原因。

```mermaid
stateDiagram-v2
    [*] --> UNSENT: new XMLHttpRequest()
    UNSENT --> OPENED: open(method,url,async)
    OPENED --> OPENED: setRequestHeader / overrideMimeType
    OPENED --> HEADERS_RECEIVED: send() 后收到响应头
    HEADERS_RECEIVED --> LOADING: 响应体开始到达
    LOADING --> LOADING: progress 持续触发
    LOADING --> DONE: 响应完整接收
    HEADERS_RECEIVED --> DONE: 响应体为空
    OPENED --> DONE: abort() / 超时 / 网络错误
    LOADING --> DONE: abort() / 超时 / 网络错误
    DONE --> [*]
    note right of DONE
        DONE 只表示「通信结束」
        必须再判断 status 才知道业务成败
    end note
```

图解说明：

- `setRequestHeader()` 只能在 OPENED 状态调用，状态机从图上就能看出它必须在 `open()` 之后、`send()` 之前。
- DONE 是一个「汇聚态」：正常完成、`abort()`、超时、网络错误都会走到 4，所以单看 `readyState === 4` 无法区分成功与失败。
- 这也是为什么 `onerror` 捕获不到 404/500——那些属于「通信成功、业务失败」，只能靠 `status` 判断。

### 2.2 `readyState` 五个状态

| 值 | 常量 | 含义 |
| --- | --- | --- |
| 0 | UNSENT | 已创建对象，尚未调用 `open()` |
| 1 | OPENED | 已调用 `open()`，尚未调用 `send()` |
| 2 | HEADERS_RECEIVED | 已调用 `send()`，已收到响应头 |
| 3 | LOADING | 正在接收响应体（数据可能不完整） |
| 4 | DONE | 响应完成，可以读取完整数据 |

实战中通常只关心 `readyState === 4`，并且**必须同时检查 HTTP 状态码**，因为 `readyState === 4` 只表示“通信结束”，不代表“业务成功”。

```js
var xhr = new XMLHttpRequest();
xhr.onreadystatechange = function () {
  // 只有 DONE 状态才可能拿到完整响应
  if (xhr.readyState === 4) {
    if (xhr.status >= 200 && xhr.status < 300) {
      console.log('成功：', xhr.responseText);
    } else {
      console.log('失败，状态码：', xhr.status, xhr.statusText);
    }
  }
};
xhr.open('GET', '/api/user?id=1', true); // true 表示异步
xhr.send(null);
```

**输出说明**：如果接口正常返回，依次会看到一次 `readyState` 为 2、3、4 的回调；只有最后一次满足 `status` 判断，控制台打印“成功：”以及响应体文本。若服务器返回 404，则打印“失败，状态码：404 Not Found”。

### 2.3 同步与异步

`open()` 的第三个参数为 `true` 表示异步（推荐），为 `false` 表示同步。同步请求会**冻结整个页面**：在这期间用户无法滚动、点击、输入，JS 主线程被完全占用。因此现代规范已不鼓励同步 XHR，实践上应当始终使用异步。

### 2.4 常用 API 速查

| 方法 / 属性 | 作用 |
| --- | --- |
| `open(method, url, async)` | 初始化请求，不发送 |
| `send(body)` | 发送请求，`GET` 一般传 `null` |
| `setRequestHeader(name, value)` | 设置请求头（必须在 `open()` 之后、`send()` 之前调用） |
| `getResponseHeader(name)` | 读取指定响应头 |
| `getAllResponseHeaders()` | 读取全部响应头（一个长字符串） |
| `abort()` | 中止请求 |
| `status` / `statusText` | HTTP 状态码与原因短语 |
| `responseText` | 字符串形式的响应体 |
| `responseXML` | 解析为 XML 文档的响应体（仅当 MIME 类型合适时可用） |
| `responseType` / `response` | 设定响应解析方式（`''`、`text`、`json`、`blob`、`arraybuffer`、`document`） |
| `timeout` | 超时时间（毫秒），需配合 `timeout` 事件 |
| `withCredentials` | 跨域请求时是否携带 Cookie |
| `overrideMimeType(mime)` | 强制覆盖服务器返回的 MIME 类型 |

**兼容性提示**：`XMLHttpRequest` 对象在 IE6 及更早版本需要通过 `new ActiveXObject("Microsoft.XMLHTTP")` 创建。写法：

```js
function createXHR() {
  if (typeof XMLHttpRequest !== 'undefined') {
    return new XMLHttpRequest();
  } else if (typeof ActiveXObject !== 'undefined') {
    if (typeof arguments.callee.activeXString !== 'string') {
      var versions = ['MSXML2.XMLHttp.6.0', 'MSXML2.XMLHttp.3.0',
                      'MSXML2.XMLHttp'];
      for (var i = 0, len = versions.length; i < len; i++) {
        try {
          new ActiveXObject(versions[i]);
          arguments.callee.activeXString = versions[i];
          break;
        } catch (ex) { /* 继续尝试下一个版本 */ }
      }
    }
    return new ActiveXObject(arguments.callee.activeXString);
  } else {
    throw new Error('No XHR object available.');
  }
}
```

这段代码用「能力检测」而非「浏览器嗅探」决定创建方式，并把成功过的 ActiveX 版本缓存起来，避免每次都遍历。现代项目可以直接用 `new XMLHttpRequest()`，无需再处理 ActiveX。

## 三、详细用法与机制

### 3.1 发送数据：GET、POST 与表单编码

- **GET**：参数拼在 URL 查询串中，`send()` 不带主体。注意不要把敏感信息放在 URL 上。
- **POST**：数据放在请求体中，并且**必须**把 `Content-Type` 设为 `application/x-www-form-urlencoded`（除非发送的是 JSON 或文件）。

服务器端（尤其是 PHP、Java 的表单解析器）通常只认这种编码，因此前端需要手工序列化表单：

```js
// 把表单数据序列化为 name1=value1&name2=value2 形式
function serialize(form) {
  var parts = [], field = null, optLen, optIndex, option;
  for (var i = 0, len = form.elements.length; i < len; i++) {
    field = form.elements[i];
    switch (field.type) {
      case 'select-one':
      case 'select-multiple':
        if (field.name.length) {
          for (var j = 0, optLen = field.options.length; j < optLen; j++) {
            option = field.options[j];
            if (option.selected) {
              var optValue = '';
              if (option.hasAttribute) optValue = option.hasAttribute('value') ? option.value : option.text;
              else optValue = option.attributes.value ? option.value : option.text;
              parts.push(encodeURIComponent(field.name) + '=' + encodeURIComponent(optValue));
            }
          }
        }
        break;
      case undefined:  // 字段集
      case 'file':
      case 'submit':
      case 'reset':
      case 'button':
        break;
      case 'radio':
      case 'checkbox':
        if (!field.checked) break;
        /* falls through */
      default:
        if (field.name.length) {
          parts.push(encodeURIComponent(field.name) + '=' + encodeURIComponent(field.value));
        }
    }
  }
  return parts.join('&');
}
```

配合 POST 使用：

```js
var xhr = createXHR();
xhr.open('POST', '/submit', true);
xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
xhr.send(serialize(document.forms[0]));
```

**要点**：`setRequestHeader()` 必须在 `open()` 之后调用，否则会抛错；`Content-Type` 一旦被脚本设置就以脚本为准，设置不当会导致服务器端拿不到 `$_POST` / `@RequestParam`。

### 3.2 响应数据的处理

- **`responseText`**：无论响应是什么类型，都可以作为字符串读取。
- **`responseXML`**：当响应的 `Content-Type` 是 `text/xml` 或 `application/xml` 时，会自动解析为 XML DOM，可以用 `getElementsByTagName()` 之类的方法读取。
- **`responseType` + `response`**：较新的用法，`responseType = 'json'` 时浏览器直接解析 JSON 并在 `response` 中给出对象，省去手工 `JSON.parse()`。

```js
var xhr = new XMLHttpRequest();
xhr.responseType = 'json';      // 让浏览器代为解析
xhr.onload = function () {
  if (xhr.status === 200) {
    var data = xhr.response;     // 已经是对象，无需 JSON.parse
    console.log(data.name, data.age);
  }
};
xhr.open('GET', '/api/profile', true);
xhr.send(null);
```

### 3.3 进度事件

XHR2 引入了更细粒度的事件，用来替代单一 `readystatechange`：

| 事件 | 触发时机 |
| --- | --- |
| `loadstart` | 开始接收响应 |
| `progress` | 接收过程中周期性触发，可通过 `event.lengthComputable` / `event.loaded` / `event.total` 计算百分比 |
| `abort` | 请求被 `abort()` 中止 |
| `error` | 请求失败（网络错误） |
| `load` | 响应完整接收（相当于 `readyState === 4`） |
| `loadend` | 上述任一终止事件结束后触发（成功、失败、中止都会触发） |

```js
var xhr = new XMLHttpRequest();
xhr.onprogress = function (e) {
  if (e.lengthComputable) {
    var percent = Math.round(e.loaded / e.total * 100);
    console.log('已下载 ' + percent + '%');
  }
};
xhr.onload = function () { console.log('完成'); };
xhr.onerror = function () { console.log('网络错误'); };
xhr.onloadend = function () { console.log('收尾清理'); };
xhr.open('GET', '/big-file', true);
xhr.send(null);
```

**注意**：`progress` 事件只对**下载**有效；上传进度要用 `xhr.upload` 上的同名事件（`xhr.upload.onprogress`）。

### 3.4 FormData 与文件上传

`FormData` 把表单字段与文件打包成 `multipart/form-data` 请求体，浏览器会自动生成带 `boundary` 的 `Content-Type`，脚本不需要（也不应该）手工设置。

```js
var xhr = new XMLHttpRequest();
xhr.open('POST', '/upload', true);

var form = document.getElementById('uploadForm');
var data = new FormData(form);          // 直接从表单构造
data.append('bizType', 'avatar');        // 追加额外字段
// data.append('file', fileInput.files[0]); // 也可以直接追加 File 对象

xhr.upload.onprogress = function (e) {
  if (e.lengthComputable) {
    console.log('已上传 ' + Math.round(e.loaded / e.total * 100) + '%');
  }
};
xhr.onload = function () {
  console.log('服务器返回：', xhr.status, xhr.responseText);
};
xhr.send(data);                          // 注意：不要再设置 Content-Type
```

**注意**：用 `FormData` 时如果手动 `setRequestHeader('Content-Type', 'multipart/form-data')`，会丢掉浏览器生成的 `boundary`，服务器无法解析请求体。构造空 `FormData` 后逐个 `append()` 字段，是脱离表单元素拼数据的常用写法。

### 3.5 响应格式的选择

| 格式 | 优点 | 缺点 |
| --- | --- | --- |
| 纯文本 / HTML 片段 | 直接 `innerHTML` 即可渲染，服务端模板友好 | 耦合视图，跨端复用性差 |
| JSON | 体积小、解析快（原生 `JSON.parse`）、前后端通用 | 不能表达注释与严格结构 |
| XML | 结构严谨、自描述，遗留系统常见 | 冗余大、解析与遍历较繁琐 |

实践建议：接口一律返回 JSON（统一响应结构，如 `{ code, message, data }`），由前端渲染视图；只有在对接遗留 SOAP/XML 服务时才保留 XML 解析分支。

```js
// 解析 JSON 时必须包 try-catch：服务器可能返回的不是合法 JSON
xhr.onload = function () {
  var data = null;
  try {
    data = JSON.parse(xhr.responseText);
  } catch (ex) {
    console.error('响应不是合法 JSON：', xhr.responseText);
    return;
  }
  render(data);
};
```

### 3.6 超时与中止

```js
var xhr = new XMLHttpRequest();
xhr.timeout = 5000;                      // 5 秒未完成即超时
xhr.ontimeout = function () {
  console.log('请求超时，放弃本次操作');
  xhr.abort();                           // 主动中止，释放连接
};
xhr.onload = function () { /* ... */ };
xhr.open('GET', '/slow-api', true);
xhr.send(null);
```

`abort()` 会把 `readyState` 置为 4 并触发 `abort` 事件，随后触发 `loadend`。中止后读取 `responseText` 通常是空字符串，判断逻辑里要考虑这种「正常中止」的情形。

```mermaid
flowchart TD
    A[请求结束] --> B{哪个事件触发了?}
    B -->|onload| C{status 在 200~299?}
    C -->|是| D[成功: 读 response / responseText]
    C -->|否 401/403| E[鉴权失败: 引导登录]
    C -->|否 4xx| F[参数/资源问题: 提示用户]
    C -->|否 5xx| G[服务端异常: 提示稍后重试]
    B -->|ontimeout| H[超时: 提示 + 可重试]
    B -->|onerror| I[网络层失败: 断网/CORS/被拦截]
    B -->|onabort| J[主动中止: 不算错误, 静默处理]
    D --> K{responseType 是 json?}
    K -->|是| L[response 已是对象]
    K -->|否| M[JSON.parse 必须包 try-catch]
    M --> N{解析成功?}
    N -->|否| O[打印响应体前若干字符, 多半是 HTML 错误页]
    H --> P[loadend 统一做收尾: 隐藏 loading / 解锁按钮]
    I --> P
    J --> P
    E --> P
    F --> P
    G --> P
```

图解说明：

- 判断成败必须「先看事件、再看状态码」，只有 `onload` 才需要检查 `status`，`onerror` / `ontimeout` 里 `status` 通常是 0。
- `onabort` 是主动中止，不应当当作错误弹提示，否则「搜索框连续输入」这类场景会疯狂报错。
- `loadend` 是统一收尾点：无论成功、失败、中止都会触发，隐藏 loading、恢复按钮这类清理放在这里最省事。
- 解析 JSON 一定要 `try-catch`，网关返回 HTML 错误页时 `JSON.parse` 会直接抛 `SyntaxError`。

### 3.7 跨源资源共享（CORS）

浏览器有**同源策略（Same-Origin Policy）**：协议、域名、端口三者完全相同才算同源。默认情况下 XHR 只能请求同源资源。CORS（Cross-Origin Resource Sharing）是标准化的放行机制：

- 简单请求（`GET` / `POST` / `HEAD`，且只使用安全请求头、`Content-Type` 为表单三种之一）：浏览器直接发出，服务器通过响应头 `Access-Control-Allow-Origin: https://example.com` 声明允许。
- 预检请求（preflight）：涉及自定义头、`PUT`/`DELETE`、`Content-Type: application/json` 等时，浏览器先自动发一个 `OPTIONS` 请求，服务器需回应 `Access-Control-Allow-Methods`、`Access-Control-Allow-Headers`，以及可用 `Access-Control-Max-Age` 缓存预检结果。
- 携带凭据：前端设置 `xhr.withCredentials = true`，服务器必须返回 `Access-Control-Allow-Credentials: true` 且 `Access-Control-Allow-Origin` **不能**是 `*`。

```js
var xhr = new XMLHttpRequest();
xhr.open('GET', 'https://api.example.com/data', true);
xhr.withCredentials = true;            // 允许带上 Cookie
xhr.onload = function () { /* ... */ };
xhr.send(null);
```

对应的服务器响应头形如：

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

### 3.8 其他跨域手段

- **图像 Ping**：用 `new Image().src = 'http://other.com/ping?x=1'` 发请求，服务器可统计点击量等。只能 `GET`，且**读不到响应**，属于单向通信。
- **JSONP**：利用 `<script>` 标签不受同源限制的特点，动态插入脚本，服务器返回形如 `callback({...})` 的内容，由页面预先定义的函数接收。

```js
function handleResponse(data) {
  console.log('收到：', data);
}

var script = document.createElement('script');
script.src = 'http://other.com/jsonp?callback=handleResponse';
document.body.insertBefore(script, document.body.firstChild);
```

**JSONP 的风险**：服务器返回的是可执行代码，等于把信任交给了对方，因此只应与可信的服务器配合；且它不支持 `POST`、不支持错误处理（脚本加载失败只有 `onerror` 可用），这些局限推动了 CORS 的普及。

```mermaid
flowchart TD
    A[需要请求另一个源的资源] --> B{能改服务端吗?}
    B -->|能, 且对方支持| C[CORS<br/>标准方案]
    B -->|不能, 但接口支持 callback| D[JSONP<br/>仅 GET, 等于执行对方代码]
    B -->|完全不能| E[自建代理<br/>后端转发, 同源返回]
    C --> F{是简单请求吗?}
    F -->|GET/POST/HEAD + 安全头| G[浏览器直接发出<br/>看 Access-Control-Allow-Origin]
    F -->|自定义头 / PUT / DELETE<br/>Content-Type: json| H[先发 OPTIONS 预检<br/>看 Allow-Methods / Allow-Headers]
    H --> I[可用 Max-Age 缓存预检结果]
    C --> J{要带 Cookie 吗?}
    J -->|要| K["withCredentials=true<br/>且 Allow-Origin 不能是 *"]
    J -->|不要| L[普通请求即可]
```

图解说明：

- CORS 是唯一「标准且双向」的方案：既能发也能读，优先选它。
- 预检请求是浏览器自动发的额外 OPTIONS 请求，代价是一次额外往返；用 `Access-Control-Max-Age` 可以把它缓存掉。
- 带凭据时 `Access-Control-Allow-Origin` 必须写具体源，写 `*` 浏览器会直接拒绝——这是配置 CORS 时最常见的报错。
- JSONP 和代理都是「绕过去」而不是「放行」，JSONP 还把「执行对方代码」的信任交给了对方，只适合可信服务器。

```text
四种「跨域」手段的能力对照

手段        方法    能否读响应   是否执行对方代码   是否需要对方配合
------------------------------------------------------------
图像 Ping    GET      ✗            ✗               否(只要能访问)
JSONP        GET      ✓(间接)      ✓ 危险           是(返回 callback 包裹)
CORS         任意     ✓            ✗               是(响应头)
后端代理     任意     ✓            ✗               否(自己服务端)

   图像 Ping  :  new Image().src='...ping'  → 只统计, 拿不到数据
   JSONP      :  <script src='...?cb=fn'>   → 服务器返回 fn({...})
   CORS       :  浏览器发请求, 响应头放行     → 今天的默认答案
   后端代理   :  前端请求同源 /proxy, 后端转发 → 对方零改动
```

图解说明：

- 图像 Ping 是单向的，只能用于统计曝光、点击量这类「不需要回数据」的场景。
- JSONP 的实现方式决定了它必然执行对方返回的代码，安全边界完全依赖对方是否可信。
- 后端代理是「对方完全无法配合」时的兜底，代价是多一跳延迟和后端运维成本。

## 四、Comet：服务器向浏览器推送

Ajax 解决的是「浏览器主动问」。Comet 则反过来：**服务器主动把新数据推给页面**。Comet 在实现上有两条主要路线。

### 4.1 轮询与长轮询

- **轮询（polling）**：页面每隔 N 秒发一次 XHR 问「有更新吗」。实现最简单，但大量空请求浪费带宽与连接。
- **长轮询（long polling）**：页面发出请求后服务器**不立即响应**，而是挂起连接，直到有新数据（或超时）才返回；页面收到响应后立刻再发起下一次请求。这样请求次数与数据更新次数相当，实时性也更好。

```js
// 长轮询骨架
function poll() {
  var xhr = new XMLHttpRequest();
  xhr.onload = function () {
    if (xhr.status === 200) {
      render(JSON.parse(xhr.responseText));
    }
    poll();               // 无论成功失败都继续下一轮
  };
  xhr.onerror = function () {
    setTimeout(poll, 3000); // 出错时退避重试，避免立即重连打爆服务器
  };
  xhr.open('GET', '/events/poll', true);
  xhr.send(null);
}
poll();
```

```text
轮询 vs 长轮询 vs HTTP 流（时间轴示意，※ = 服务器有新数据）

轮询 polling
 浏览器 ──请求──> 服务器      (空响应)
 浏览器 ──请求──> 服务器      (空响应)
 浏览器 ──请求──> 服务器 ※    (有数据)
 浏览器 ──请求──> 服务器      (空响应)
 → 固定间隔, 大量空请求, 实时性取决于间隔长短

长轮询 long polling
 浏览器 ──请求──> 服务器 ......挂起...... ※ 有数据才返回
 浏览器 ──请求──> 服务器 ......挂起...... ※
 浏览器 ──请求──> 服务器 ......挂起...... (超时返回空)
 → 请求次数 ≈ 数据更新次数, 实时性好, 但连接不断重建

HTTP 流 / SSE
 浏览器 ══建立一次连接══> 服务器
        <══ data: 第 1 条
        <══ data: 第 2 条
        <══ data: 第 3 条
        <══ (连接保持, 断开后自动重连)
 → 一条连接持续推送, 最省资源, 要求服务器支持流式响应
```

图解说明：

- 轮询的浪费在于「大多数请求是空的」，间隔调长则实时性变差，间隔调短则带宽和连接数爆炸。
- 长轮询把「空请求」消除掉了，但每次有数据都要重新建立一次请求，连接建立的开销仍在。
- SSE 只建一次连接并持续推送，语义清晰且浏览器自动重连，代价是服务器要能维持长连接与流式响应。
- 三者都只能「服务器 → 浏览器」单向推，需要双向实时通信时应使用 WebSocket。

### 4.2 HTTP 流与 Server-Sent Events

**HTTP 流**：连接保持打开，服务器周期性发送数据块，页面通过 `readystatechange` 中 `readyState === 3` 的阶段增量读取 `responseText`，实现真正的实时推送。

**Server-Sent Events（SSE）** 是流式推送的标准化封装，浏览器端对应 `EventSource`：

```js
var source = new EventSource('/events/stream');

source.onopen = function () {
  console.log('连接已建立');
};
source.onmessage = function (event) {
  // event.data 永远是字符串（"data:" 之后的文本）
  console.log('收到消息：', event.data);
};
source.onerror = function () {
  console.log('连接出错');
  source.close();          // 主动关闭，避免无意义重连
};
```

`EventSource` 的 `readyState` 有三个值：`0`（CONNECTING）、`1`（OPEN）、`2`（CLOSED）。连接断开后浏览器会自动重连，服务器也可通过 `retry:` 字段建议重连间隔。服务器返回的 `Content-Type` 应为 `text/event-stream`，数据格式为若干行 `data: 内容` 加一个空行。

**长轮询 vs SSE**：长轮询兼容性好、无需特殊服务器支持；SSE 语义更清晰、自动重连，但要求服务器支持流式响应。两者都只支持文本、单向（服务器→浏览器）；若需要双向通道，应使用 WebSocket。

```mermaid
sequenceDiagram
    participant P as 页面
    participant E as EventSource
    participant S as 服务器
    P->>E: new EventSource('/events/stream')
    E->>S: GET /events/stream
    S-->>E: 200 text/event-stream
    E-->>P: onopen (readyState=1 OPEN)
    S-->>E: data: 第一条消息\n\n
    E-->>P: onmessage (event.data 字符串)
    S-->>E: data: 第二条消息\n\n
    E-->>P: onmessage
    Note over E,S: 网络抖动, 连接断开
    E-->>P: onerror
    E->>S: 浏览器自动重连(可读 retry: 字段)
    S-->>E: 200 text/event-stream
    P->>E: close() 主动关闭, 不再重连
```

图解说明：

- `EventSource` 把「重连」做进了浏览器：连接断开会自动重试，服务器可以通过 `retry:` 字段建议重连间隔。
- `event.data` 永远是字符串，需要自己 `JSON.parse`，且每个事件以空行结尾。
- 主动 `close()` 后浏览器不会重连；如果 `onerror` 里不调用 `close()`，页面会在后台不断重试，需要注意关闭时机。

```mermaid
flowchart TD
    A[需要服务器推数据] --> B{需要双向通信吗?}
    B -->|需要, 如聊天/协同| C[WebSocket]
    B -->|不需要, 只要服务器→浏览器| D{服务器能改吗?}
    D -->|能, 支持流式响应| E[SSE / EventSource<br/>自动重连, 语义清晰]
    D -->|不能, 只能普通接口| F[长轮询<br/>兼容性好, 自己写重试]
    D -->|不确定| G[先长轮询上线, 后续换 SSE]
    F --> H[注意: 出错要退避重试<br/>否则重连风暴]
    E --> I[注意: 单向 + 纯文本]
    C --> J[注意: 需处理心跳/重连/鉴权]
```

图解说明：

- 选型的第一问永远是「要不要双向」，只要需要客户端也往服务器推，Comet 系列就都不合适。
- 第二问是「服务器能不能改」，这是长轮询与 SSE 的分水岭。
- 无论选哪条路，重连与退避都必须自己考虑：自动重连在服务器重启瞬间会形成风暴。

## 五、典型示例：完整的「无刷新提交 + 局部渲染」

```js
// 1. 绑定提交事件，阻止表单默认的整页提交
document.getElementById('orderForm').addEventListener('submit', function (e) {
  e.preventDefault();

  var xhr = new XMLHttpRequest();
  xhr.responseType = 'json';

  xhr.onload = function () {
    var result = document.getElementById('result');
    if (xhr.status === 200) {
      var data = xhr.response;
      // 2. 只更新局部 DOM，页面不卸载
      result.textContent = '下单成功，订单号：' + data.orderId;
    } else if (xhr.status === 422) {
      result.textContent = '提交有误：' + xhr.response.message;
    } else {
      result.textContent = '服务异常（' + xhr.status + '），请稍后重试';
    }
  };

  xhr.onerror = function () {
    document.getElementById('result').textContent = '网络异常，请检查连接';
  };

  xhr.open('POST', '/api/orders', true);
  xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
  xhr.send(serialize(this));   // this 即表单
});
```

**输出说明**：提交后页面不会跳转，`#result` 区域会分别出现「下单成功，订单号：xxx」、「提交有误：xxx」或「服务异常（500），请稍后重试」之一；断网时显示「网络异常，请检查连接」。

## 六、常见问题与注意事项

1. **缓存**：部分浏览器会对 GET 请求做缓存，导致「数据不刷新」。可在 URL 上追加随机参数或时间戳（`?t=Date.now()`），更规范的做法是让服务器返回 `Cache-Control: no-store`。
2. **字符编码**：响应乱码通常是服务器未声明 `charset=utf-8`。可用 `xhr.overrideMimeType('text/plain; charset=utf-8')` 强制按 UTF-8 解析（必须在 `send()` 之前调用）。
3. **不要滥用 `innerHTML` 拼接响应**：服务器返回的内容若直接写入页面，会造成 XSS。应优先使用 `textContent`，或对内容做转义。
4. **不要依赖客户端校验**：表单校验只是为了体验，服务端必须重新校验，因为请求可以任意伪造。
5. **CSRF 防护**：若接口依赖 Cookie 鉴权，跨站请求可能伪造操作。应使用 CSRF Token 放在请求头或请求体中，或使用 `SameSite` Cookie 属性。
6. **错误处理的完整性**：`onerror` 捕获不到 HTTP 404/500（那属于「通信成功、业务失败」），必须同时判断 `status`。
7. **并发与竞态**：用户快速连续点击可能发出多个请求，后到的响应可能覆盖先到的结果。可在发出新请求前 `abort()` 上一次请求，或用递增的序号丢弃过期响应。
8. **连接数限制**：同一域名下浏览器并发连接数有限（常见为 6 个左右，具体以浏览器为准），大量长连接会阻塞其他请求。
9. **现代替代方案**：现在更推荐 `fetch()` + `Promise`（或 `async/await`）+ `AbortController`；`axios` 等库在此之上封装了拦截器、取消、自动 JSON 解析等能力。XHR 仍是所有这些方案的底层基础，理解它有助于排查问题。
10. **版本差异**：`responseType`、`timeout`、进度事件、`withCredentials`、CORS 等属于 XHR Level 2，老旧浏览器支持不全；生产代码请以目标浏览器为准做兼容评估。

## 七、小结

- Ajax 的本质是「在不卸载页面的情况下与服务器交换数据」，由 `XMLHttpRequest`（以及今天的 `fetch`）提供能力。
- 一次请求要掌握的关键点：`open()` → `setRequestHeader()` → `send()` → 监听 `readyState`/事件 → 读取 `status` 与响应体。
- 发送表单数据必须设置 `Content-Type: application/x-www-form-urlencoded`；要发送文件用 `FormData`。
- 跨域优先用 CORS，JSONP 仅作为兼容手段且要注意安全风险。
- Comet 把方向反过来（服务器 → 浏览器），实现方式有轮询、长轮询、HTTP 流与 SSE；双向实时通信应考虑 WebSocket。
- 永远不要信任客户端、永远要处理失败分支，这是写任何网络交互代码的基本纪律。

## 相关笔记

- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
- [javascript-e4xa](javascript-e4xa.md)
