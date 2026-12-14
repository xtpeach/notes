---
title: 数据发送过程
notebook: 专业技能
section: HTML
source: OneNote 本地全文索引导出
---

# 数据发送过程

> 原文留档：这条笔记最初记录的是一张演示「数据发送过程」的 GIF 动图，OneNote 导出时图片没有跟着出来，只留下了这样一句备注——**这张图是 gif，需要另存为之后再观看**。下面把图里想表达的内容用文字和代码完整还原，并展开成一篇可以直接查阅的技术笔记。

## 一、背景：前端「把数据发出去」到底发生了什么

在 HTML 页面里，用户点一个按钮、填一个表单，数据就「发出去了」。这个动作看起来只有一瞬间，但背后是一条完整的链路：

1. 浏览器先把用户输入整理成**请求报文**（请求行 + 请求头 + 请求体）；
2. 通过 DNS 解析出服务器 IP，建立 TCP 连接（若是 HTTPS 还要先做 TLS 握手）；
3. 把报文写进连接，等待服务端处理；
4. 服务端返回**响应报文**（状态行 + 响应头 + 响应体）；
5. 浏览器根据响应决定是跳转页面、刷新局部 DOM，还是提示错误。

前端能控制的只有「第一步怎么组织数据」和「第五步怎么消费结果」，中间的传输由网络协议栈负责。日常开发中 90% 的「数据发不出去」「后端收不到参数」「中文变乱码」问题，都出在请求报文的组织方式上，所以这篇笔记围绕**数据从页面到服务器的组织与发送**展开。

## 二、核心概念

### 2.1 HTTP 请求报文的结构

```http
POST /api/order/create HTTP/1.1
Host: example.com
Content-Type: application/json;charset=UTF-8
Content-Length: 57
Cookie: JSESSIONID=4F1A2C...

{"skuId":10086,"count":2,"remark":"尽快发货"}
```

- **请求行**：方法（POST）、路径（/api/order/create）、协议版本。
- **请求头**：Host、Content-Type、Content-Length、Cookie、Authorization、Accept、Origin 等，描述「这次请求长什么样」。
- **请求体**：真正要发送的数据，格式由 Content-Type 决定。

响应同理：

```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Content-Length: 31

{"code":0,"msg":"ok","orderId":9}
```

### 2.2 Content-Type 决定后端怎么解析

这是最容易踩坑的一环。常见的几种：

| Content-Type | 用途 | 典型后端解析方式 |
| --- | --- | --- |
| `application/x-www-form-urlencoded` | 普通表单，键值对被编码成 `a=1&b=2` | Spring 的 `@RequestParam`、Servlet 的 `request.getParameter` |
| `multipart/form-data` | 文件上传，或表单里同时有文件和文本 | `MultipartHttpServletRequest`、`@RequestParam("file") MultipartFile` |
| `application/json` | 前后端分离最常用，结构化数据 | `@RequestBody` 配合 Jackson/Gson |
| `text/plain` | 纯文本 | 按字符串读取 |

**关键点**：`Content-Type` 不是浏览器替你猜的，而是你用什么 API 发送就得到什么。用 `FormData` 提交时浏览器会自动带上 `multipart/form-data` 及其 boundary，**此时不要手动设置 Content-Type**，否则 boundary 丢失，后端就解析不出来。

### 2.3 编码（Encoding）

- URL 里的中文、空格、`&`、`=`、`+` 都必须编码，否则会被当成分隔符。标准做法是 `encodeURIComponent()`，它会编码 `&`、`=`、`+`、`/` 等保留字符；`encodeURI()` 只编码非保留字符，用于整条 URL。
- `application/x-www-form-urlencoded` 提交时，空格会被编码成 `+` 而不是 `%20`，这是历史约定，后端框架一般都会自动还原。
- 表单 `accept-charset` 属性与页面 `<meta charset>` 共同决定表单的编码；老系统常见坑是页面是 UTF-8 而后端按 GBK 解析。
- 响应头 `Content-Type: text/html; charset=UTF-8` 与 `<meta charset="utf-8">` 一起决定浏览器怎么解码页面；两者不一致时会出现乱码。

### 2.4 方法的语义

- `GET`：只读，参数放 URL 查询串（Query String），有长度限制（不是协议规定，而是浏览器与服务器实现限制，通常在 2KB～8KB 量级，具体以具体环境为准），可被缓存、可被书签保存。
- `POST`：提交数据，参数放请求体，不被缓存，语义上不幂等。
- `PUT` / `DELETE` / `PATCH`：分别对应整体替换、删除、局部更新，语义上幂等（PATCH 一般也按幂等设计）。

幂等（Idempotent）指同一个请求执行多次和执行一次产生的副作用相同。设计「提交订单」这类接口时，通常会要求前端生成一个**幂等键**（如 `requestId`）随请求带上，后端据此去重。

## 三、详细用法与机制

### 3.1 表单提交（form）

最原始、兼容性最好的方式，不需要任何 JS 就能工作。

```html
<form action="/login" method="post" enctype="application/x-www-form-urlencoded">
  <label>用户名：<input type="text" name="username" required /></label>
  <label>密码：<input type="password" name="password" required /></label>
  <!-- 文件上传必须用 multipart/form-data -->
  <input type="file" name="avatar" />
  <button type="submit">登录</button>
</form>
```

- `action` 为空表示提交到当前 URL；`method` 缺省是 `get`。
- 提交后浏览器会**整页跳转**，页面状态丢失，体验不如 AJAX。
- `target="_blank"` 可以让响应开在新窗口；配合一个隐藏 `<iframe>` 还能实现「无刷新提交」的老式技巧。
- 校验靠 `required`、`pattern` 等 HTML5 属性，以及 `onsubmit` 里返回 `false` 拦截。

### 3.2 AJAX：XMLHttpRequest

AJAX（Asynchronous JavaScript and XML）是「不刷新页面就收发数据」的技术统称，底层对象是 `XMLHttpRequest`（简称 XHR）。

```javascript
const xhr = new XMLHttpRequest();
xhr.open('POST', '/api/order/create', true);       // 第三个参数 true 表示异步
xhr.setRequestHeader('Content-Type', 'application/json;charset=UTF-8');
xhr.setRequestHeader('X-Requested-With', 'XMLHttpRequest'); // 告诉后端这是 AJAX 请求

xhr.onreadystatechange = function () {
  // readyState: 0 未初始化 1 已打开 2 已发送 3 接收中 4 完成
  if (xhr.readyState !== 4) return;
  if (xhr.status >= 200 && xhr.status < 300) {
    console.log('成功：', JSON.parse(xhr.responseText));
  } else {
    console.error('失败：', xhr.status, xhr.statusText);
  }
};
xhr.timeout = 10000;                                  // 10 秒超时
xhr.ontimeout = () => console.error('请求超时');
xhr.onerror   = () => console.error('网络错误');
xhr.send(JSON.stringify({ skuId: 10086, count: 2 })); // 发送请求体
```

要点：

- `readyState` 从 0 到 4 依次变化，**只有 4 才是完成**；此时才能读 `responseText` / `responseXML`。
- `xhr.status` 是 HTTP 状态码，`0` 通常意味着跨域被拦或网络断开。
- `responseType = 'json'` 可以让浏览器自动解析 JSON。
- `xhr.abort()` 可以中止请求；`xhr.upload.onprogress` 可做上传进度条。

### 3.3 fetch API

`fetch` 是 XHR 的现代替代，返回 Promise，配合 `async/await` 写起来更清爽。

```javascript
async function createOrder(payload) {
  try {
    const resp = await fetch('/api/order/create', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
      credentials: 'same-origin', // 携带同源 Cookie；跨域需要 'include'
    });

    // 注意：fetch 只在网络层失败时 reject，4xx/5xx 仍然 resolve，必须自己判断 ok
    if (!resp.ok) {
      throw new Error(`HTTP ${resp.status} ${resp.statusText}`);
    }
    const data = await resp.json(); // 只能读一次，body 是流
    return data;
  } catch (err) {
    console.error('下单失败：', err.message);
    throw err;
  }
}
```

常见配套写法：

```javascript
// 超时控制：用 AbortController
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 10000);
try {
  const resp = await fetch('/api/slow', { signal: controller.signal });
  console.log(await resp.text());
} catch (e) {
  if (e.name === 'AbortError') console.error('已超时中止');
} finally {
  clearTimeout(timer);
}
```

### 3.4 序列化：三种常见的请求体

```javascript
// 1) JSON：前后端分离首选
const body1 = JSON.stringify({ skuId: 10086, count: 2 });

// 2) URL 编码的键值对：等价于表单提交
const params = new URLSearchParams();
params.append('skuId', 10086);
params.append('remark', '尽快发货');
const body2 = params.toString();  // "skuId=10086&remark=%E5%B0%BD%E5%BF%AB%E5%8F%91%E8%B4%A7"

// 3) FormData：文件上传 / 混合表单
const fd = new FormData();
fd.append('skuId', 10086);
fd.append('file', document.querySelector('#avatar').files[0]);
// 发送时不要设 Content-Type，浏览器会自动带 boundary
await fetch('/api/upload', { method: 'POST', body: fd });
```

### 3.5 其他发送通道

- **WebSocket**：一次握手后建立双向长连接，服务端可以主动推数据。`new WebSocket('wss://example.com/ws')`，收发用 `send()` / `onmessage`，适合聊天、实时看板。
- **Server-Sent Events（SSE）**：单向推送，`new EventSource('/api/stream')`，比 WebSocket 轻量，天然走 HTTP，适合大模型流式输出、日志推送。
- **`navigator.sendBeacon()`**：页面卸载时可靠地发一条数据（埋点、统计），浏览器保证尽力投递，不会因为页面关闭而中断。
- **表单 / iframe 跨域**：老式 JSONP 用 `<script src>` 绕开同源限制，只支持 GET，且有安全隐患，新项目不建议使用。

## 四、典型示例：一个完整的「提交 + 反馈」流程

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8" />
  <title>数据发送过程示例</title>
</head>
<body>
  <form id="orderForm">
    <input type="text"   name="skuId" value="10086" />
    <input type="number" name="count" value="2" min="1" />
    <button type="submit">提交订单</button>
  </form>
  <pre id="result">等待提交…</pre>

  <script>
    const form = document.getElementById('orderForm');
    const out  = document.getElementById('result');

    form.addEventListener('submit', async (e) => {
      e.preventDefault();                       // 阻止默认的整页跳转
      const btn = form.querySelector('button');
      btn.disabled = true;                      // 防重复提交
      out.textContent = '提交中…';

      const payload = {
        skuId: Number(form.skuId.value),
        count: Number(form.count.value),
      };

      try {
        const resp = await fetch('/api/order/create', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload),
        });
        const data = await resp.json();
        if (!resp.ok) throw new Error(data.msg || `HTTP ${resp.status}`);
        out.textContent = '下单成功，订单号：' + data.orderId;
      } catch (err) {
        out.textContent = '提交失败：' + err.message;
      } finally {
        btn.disabled = false;
      }
    });
  </script>
</body>
</html>
```

运行说明：点击「提交订单」后，控制台会看到一次 `POST /api/order/create` 请求，Network 面板里可以核对请求头中的 `Content-Type: application/json` 和请求体是否与 `payload` 一致；成功时 `<pre>` 显示订单号，失败时显示错误原因。如果把后端改成 `@RequestParam` 接收，页面就会一直报「提交失败」，因为服务端按表单而非 JSON 解析——这正是第 2.2 节强调的匹配问题。

## 五、常见问题与注意事项

1. **后端收不到参数**：先看 Network 面板的 Request Payload。`Content-Type` 与后端注解不匹配是最常见原因；`fetch` 默认不带 `Content-Type`，JSON 请求一定要显式设置。
2. **中文乱码**：检查三处——页面 `<meta charset>`、请求体编码、响应头 `charset`。统一用 UTF-8；URL 参数一律 `encodeURIComponent`。
3. **跨域（CORS）**：浏览器同源策略要求协议、域名、端口三者一致，否则需要服务端返回 `Access-Control-Allow-Origin` 等响应头。带自定义请求头（如 `Authorization`）会触发**预检请求**（OPTIONS），预检失败时 Network 面板往往看不到真正的请求。另外 `fetch` 默认不携带跨域 Cookie，需要 `credentials: 'include'` 且服务端 `Access-Control-Allow-Credentials: true`。
4. **CSRF 防护**：表单提交天然会带 Cookie，容易被跨站伪造请求利用。常见做法是服务端下发 CSRF Token，表单里放隐藏域，AJAX 放在 `X-CSRF-Token` 请求头中；另一条思路是给 Cookie 加 `SameSite=Lax/Strict`。
5. **重复提交**：按钮没禁用、网络慢时用户连点，会产生多笔订单。前端做 loading 禁用，后端做幂等键去重，两层都要有。
6. **超时与重试**：`fetch` 默认永不超时，必须自己用 `AbortController` 控制；重试要区分「连接失败」和「业务失败」，并给后端留出幂等保障，否则重试会放大写操作。
7. **大文件上传**：用 `FormData` 分块或直传对象存储，注意 `Content-Length` 与服务端限制（如 Spring 的 `multipart.max-file-size`），并用 `upload.onprogress` 给用户进度反馈。
8. **`response.json()` 只能调用一次**：响应体是流，读完就没了，需要多次读取时先 `await resp.clone().text()` 或用 `resp.clone()`。
9. **不要在 GET 里放敏感数据**：URL 会进入浏览器历史、服务器访问日志和 Referer 头。

## 六、小结

数据发送过程的本质，是把页面上的结构化数据按 HTTP 约定的格式打包、选择合适的方法与 `Content-Type`、通过某种 API（form / XHR / fetch / WebSocket / SSE）送出去，再对响应做出正确处理。掌握三条主线即可应对绝大多数场景：**方法语义**（读用 GET、写用 POST/PUT/DELETE）、**Content-Type 与后端解析方式必须匹配**、**失败与超时必须显式处理**（`resp.ok` 判断 + `AbortController`）。原文那张 GIF 演示的正是这条链路，图文对照看会更直观。

## 相关笔记

- 无（本主题暂无其他笔记）
