---
title: JavaScript<新兴的 API>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<新兴的 API>

> **一句话**：这些 API 都不属于 ECMAScript，而是浏览器各自独立规范提供的宿主能力（动画帧、页面可见性、文件读取、后台线程、服务端推送）；使用它们的前提永远是先做能力检测。

随着 HTML5的出现，面向位来 Web 应用的 JavaScript API 也得到了极大的发展。这些 API 没有包含在 HTML5规范中，而是各自有各自的规范。但是，它们都属于“HTML5相关的 API”。无论如何，浏览器已经着手实现这些 API，而 Web 应用开发人员也都开始使用它们了。很多 API 都带有特定于浏览器的前缀，比如微软是 ms，而 Chrome 和 Safari 是 webkit。通过添加这些前缀，不同的浏览器可以测试还在开发中的新 API，不过请记住，去掉前缀之后的部分在所有浏览器中都是一致的。

## 背景：这些 API 从哪里来

「HTML5」在很长一段时间里被当成一个营销词，用来笼统指代「新一代 Web 技术」。从规范角度看，除了 HTML 标记语言本身之外，多数新 API 并不在 HTML 规范里，而是各自独立成篇：定时与动画、页面可见性、文件读取、多线程、服务端推送……它们由不同的工作组维护、各自有独立的规范文档与实现节奏。

因此本篇笔记讨论的 API 具有两个共同特征：

1. **它们不是 ECMAScript 的一部分**，而是宿主环境（浏览器）提供的扩展能力。
2. **它们的实现进度在各浏览器中并不一致**。历史上很多 API 带有厂商前缀（如 `moz`、`webkit`、`ms`），前缀之外的部分在各浏览器中保持一致，所以做兼容时通常的做法是「逐个探测带前缀的版本，再回退到标准版本」。

> 关于前缀：Firefox 使用 `moz` 前缀，Chrome 与 Safari 使用 `webkit` 前缀，微软（旧版 IE/Edge）使用 `ms` 前缀。这些前缀目前大多已经去掉，但在遗留代码与老版本浏览器中仍然会遇到。**具体去前缀的时间点以具体版本为准**。

本篇覆盖五组 API：`requestAnimationFrame()`、Page Visibility API、File API、Web Workers、Server-Sent Events（SSE）。

```mermaid
mindmap
  root((新兴的宿主 API))
    requestAnimationFrame
      把重绘时机交给浏览器
      每帧都要重新请求
      取消用 cancelAnimationFrame
    Page Visibility
      document.hidden
      document.visibilityState
      visibilitychange 事件
    File API
      File 与 FileList
      Blob 与 slice 分片
      FileReader 异步读取
      createObjectURL
    Web Workers
      后台线程做耗时计算
      postMessage 结构化克隆
      不能访问 DOM
    Server-Sent Events
      EventSource 单向推送
      事件流格式
      自动重连 Last-Event-ID
    共同前提
      能力检测
      前缀回退
      以具体版本为准
```

图解说明：

- 五组 API 解决的是五类不同的痛点：动画卡顿、后台浪费资源、无法读本地文件、主线程被阻塞、需要服务端主动推送。
- 它们全部由宿主提供，因此都面临「支持不一致 + 历史上带前缀」的共同问题，落地前必须能力检测。
- 最后一支是使用纪律：不要假设某能力一定存在，也不要把「带前缀的写法」当成永久方案。

## 一、requestAnimationFrame()

### 1.1 早期动画循环

很长时间以来，计时器和循环间隔一直都是 JavaScript 动画的最核心技术。虽然 CSS 变换及动画为 Web 开发人员提供了实现动画的简单手段，但 JavaScript 动画开发领域的状况这些年来并没有大的变化。Firefox 4最早为 JavaScript 动画添加了一个新 API，即 mozRequestAnimationFrame()。这个方法会告诉浏览器：有一个动画开始了。进而浏览器就可以确定重绘的最佳方式。

在 JavaScript 中创建动画的典型方式，就是使用 setInterval()方法来控制所有动画。以下是一个使用 setInterval()的基本动画循环：

```js
(function () {
    function updateAnimations() {
        doAnimation1();
        doAnimation2();
        // 其他动画
    }

    // 每 100ms 跑一次所有动画
    setInterval(updateAnimations, 100);
})();
```

为了创建一个小型动画库，updateAnimations()方法就得不断循环地运行每个动画，并相应地改变不同元素的状态（例如，同时显示一个新闻跑马灯和一个进度条）。如果没有动画需要更新，这个方法可以退出，什么也不用做，甚至可以把动画循环停下来，等待下一次需要更新的动画。

### 1.2 循环间隔的问题

用 `setInterval()` 驱动动画有两个固有缺陷：

- **帧率与刷新率脱节**。多数显示器的刷新率是 60Hz（每帧约 16.7ms），而 `setInterval` 的间隔由人指定。间隔设得比一帧还短，就会有多次更新被丢弃（浏览器来不及重绘），表现为卡顿；设得比一帧长，就会丢失中间帧，表现为不流畅。
- **与浏览器调度不协同**。定时器的触发时刻由 JS 引擎的定时器队列决定，并不与屏幕的垂直同步信号对齐，因此动画常常出现「一帧长一帧短」的抖动。同时，即使页面处于后台标签页，定时器仍可能继续触发，白白消耗 CPU 与电量。

`requestAnimationFrame()` 的价值正在于此：它把「什么时候重绘」的决定权交给浏览器，浏览器会按照显示器的刷新节奏，在每一帧开始前调用你传入的回调。

```mermaid
sequenceDiagram
    participant B as 浏览器调度
    participant C as 你的回调
    Note over B: 一帧约 16.7ms 60Hz
    B->>C: 第 1 帧 传入 timestamp t0
    C->>B: 计算进度并写样式
    C->>B: requestAnimationFrame 请求下一帧
    B->>C: 第 2 帧 传入 timestamp t1
    C->>B: elapsed = t1 - t0 决定进度
    C->>B: 再次请求
    Note over B: 页面切到后台 回调被暂停或降频
    B-->>C: 恢复可见后继续
```

图解说明：

- 与 `setInterval` 的根本差别是：回调**由浏览器在重绘前调用**，因此天然与屏幕刷新对齐，不会出现「一帧长一帧短」。
- 每一帧结束时都要**重新请求**，否则动画立刻停止——这是最容易漏写的一行。
- 后台标签页会被暂停或降频，所以它不能当计时器用；按时间而不是按帧计算进度，才能在不同刷新率下保持同样速度。

### 1.3 基本用法

标准调用形式是向 `window.requestAnimationFrame()` 传入一个回调函数，浏览器会在下一次重绘之前执行它，并且向回调传入一个时间戳参数（高精度时间，单位毫秒，起点与 `performance.now()` 一致）：

```js
// 基本用法：回调接收一个时间戳
function onAnimationFrame(timestamp) {
    // timestamp：本次重绘开始的时间点（毫秒）
    console.log(timestamp);
    // 计算基于时间而不是基于帧的动画进度
    requestAnimationFrame(onAnimationFrame); // 请求下一帧
}

requestAnimationFrame(onAnimationFrame);
```

关键点：**每一帧都要重新请求**。`requestAnimationFrame()` 只注册一次回调，执行完就结束；要持续动画必须在回调内部再次调用它。

### 1.4 取消动画

`requestAnimationFrame()` 返回一个请求 ID（整数），可以用 `cancelAnimationFrame(id)` 取消尚未执行的回调：

```js
var rafId = requestAnimationFrame(function step(ts) {
    // …动画逻辑…
    if (shouldContinue) {
        rafId = requestAnimationFrame(step);
    }
});

// 某个时刻停止动画
cancelAnimationFrame(rafId);
```

### 1.5 跨浏览器封装

历史上带前缀的写法需要逐个探测。典型的兼容封装如下：

```js
// 跨浏览器的 requestAnimationFrame / cancelAnimationFrame
window.requestAnimationFrame = window.requestAnimationFrame
    || window.mozRequestAnimationFrame
    || window.webkitRequestAnimationFrame
    || window.msRequestAnimationFrame;

window.cancelAnimationFrame = window.cancelAnimationFrame
    || window.mozCancelAnimationFrame
    || window.webkitCancelAnimationFrame
    || window.msCancelAnimationFrame;

// 使用
var animId = requestAnimationFrame(function (timestamp) {
    // 动画逻辑
});

// 需要停止时
cancelAnimationFrame(animId);
```

说明：这个模式在现代浏览器中已经可以简化为直接调用标准方法，保留它主要是为了兼容遗留环境与理解前缀机制。

### 1.6 完整示例：基于时间的补间动画

下面是一个不依赖任何库的补间动画示例，演示「按时间计算进度」这一核心思想（用时间而不是帧数计算，才能在 60Hz、120Hz 显示器上保持相同速度）：

```js
function animate(element, from, to, duration, onDone) {
    var start = null;
    var rafId = null;

    function step(timestamp) {
        if (start === null) {
            start = timestamp;           // 以第一帧的时间戳作为起点
        }
        var elapsed = timestamp - start;
        var progress = Math.min(elapsed / duration, 1);   // 0~1

        // 线性插值
        var current = from + (to - from) * progress;
        element.style.left = current + "px";

        if (progress < 1) {
            rafId = requestAnimationFrame(step);   // 继续下一帧
        } else {
            rafId = null;
            if (typeof onDone === "function") {
                onDone();
            }
        }
    }

    rafId = requestAnimationFrame(step);
    // 返回一个可取消的句柄
    return function cancel() {
        if (rafId !== null) {
            cancelAnimationFrame(rafId);
            rafId = null;
        }
    };
}

// 用法：把 #box 在 1000ms 内从 0px 移动到 300px
var stop = animate(document.getElementById("box"), 0, 300, 1000, function () {
    console.log("动画结束");   // 输出：动画结束
});

// 如果需要提前中断
// stop();
```

输出说明：`#box` 会在 1 秒内平滑移动到 300px；动画结束后控制台输出「动画结束」。如果 `cancel()` 在动画中途被调用，元素会停在当前位置。

### 1.7 注意事项

- **回调函数里不要做长耗时同步计算**。一帧只有约 16.7ms 的预算，超时就会掉帧。
- **不要在回调里直接读取布局属性**（`offsetTop`、`getBoundingClientRect()` 等）后再写样式，这会强制同步布局，容易造成抖动。
- **`requestAnimationFrame` 不是定时器**，它不会保证「至少每 16ms 调一次」；后台标签页会被暂停或降频。因此**不要用它做计时器**（如倒计时），计时仍应使用 `setTimeout`/`setInterval` 或 `performance.now()` 自行计算。
- 与 CSS 动画相比，JS 动画的优势是逻辑可控（可打断、可与数据绑定），劣势是代码量大。如果只是简单的位移/淡入淡出，优先考虑 CSS transition/animation。

## 二、Page Visibility API（页面可见性）

### 2.1 解决什么问题

在多标签页浏览器中，页面可能处于「看不见」的状态（被切到后台、窗口被最小化、被其他窗口完全遮挡）。传统上开发者只能通过 `blur`/`focus` 事件或 `document.hidden` 之类的私有属性来猜测，但这些信号都不准确——`blur` 在用户切到另一个窗口时也会触发，而页面其实还可见。

Page Visibility API 提供了标准方式，用来判断页面当前是否对用户可见。它的核心是三个成员：

| 成员 | 说明 |
| --- | --- |
| `document.hidden` | 布尔值，页面当前是否不可见（被隐藏） |
| `document.visibilityState` | 字符串，表示当前可见状态，常见取值为 `"visible"` / `"hidden"` |
| `visibilitychange` 事件 | 当可见状态发生变化时在 `document` 上触发 |

> 历史上有带前缀的版本：`document.webkitHidden`、`document.webkitVisibilityState` 以及 `webkitvisibilitychange` 事件。标准版本已在现代浏览器中普遍支持，**具体前缀支持情况以具体版本为准**。

### 2.2 基本用法

```js
// 兼容封装：探测带前缀的版本
function getHiddenProp() {
    var prefixes = ["webkit", "moz", "ms", "o"];
    if ("hidden" in document) return "hidden";
    for (var i = 0; i < prefixes.length; i++) {
        if ((prefixes[i] + "Hidden") in document) {
            return prefixes[i] + "Hidden";
        }
    }
    return null;
}

var hiddenProp = getHiddenProp();

function isPageHidden() {
    return hiddenProp ? document[hiddenProp] : false;
}

// 监听可见性变化
document.addEventListener("visibilitychange", function () {
    if (isPageHidden()) {
        // 页面不可见：暂停轮询、暂停动画、暂停音视频
        console.log("页面进入后台");
    } else {
        // 页面重新可见：恢复
        console.log("页面回到前台");
    }
});
```

输出说明：切换标签页时，控制台会依次输出「页面进入后台」「页面回到前台」。

### 2.3 典型用途与注意事项

- **暂停轮询与定时器**：后台标签页的定时器会被降频，但网络请求仍在消耗流量。可见性变化时停掉轮询可显著节省流量与电量。
- **暂停音视频**：视频播放在页面切走后自动暂停，回到前台再恢复。
- **停止动画循环**：切到后台时 `cancelAnimationFrame`，回到前台重新启动。
- **注意**：可见性描述的是「是否被用户看到」，与「窗口是否获得焦点」不是一回事。判断焦点仍应使用 `focus`/`blur` 事件。

```mermaid
stateDiagram-v2
    [*] --> visible: 页面加载完成
    visible --> hidden: 切到别的标签页 或最小化
    hidden --> visible: 用户切回本页
    hidden: document.hidden 为 true
    visible: document.hidden 为 false
    note right of hidden
      在这里暂停轮询 动画 音视频
      定时器会被浏览器降频
    end note
    note right of visible
      恢复播放与轮询
      注意 不等于拥有焦点
    end note
```

图解说明：

- 只有两个状态，切换时在 `document` 上触发 `visibilitychange`，判断依据是 `document.hidden` 或 `document.visibilityState`。
- 「可见」不等于「有焦点」：窗口并排摆放时页面可见但焦点在别处，判断焦点仍要用 `focus`/`blur`。
- 状态机给了暂停/恢复一个明确挂载点：进入 hidden 时停掉轮询、动画与音视频，回到 visible 时再启动。

## 三、File API

### 3.1 解决什么问题

File API 允许网页在**不经过服务器**的情况下读取用户本地文件的内容。它是文件上传预览、拖放上传、客户端图片处理等功能的基石。相关成员包括：

| 成员 | 说明 |
| --- | --- |
| `File` | 表示一个文件对象，含 `name`、`size`、`type`、`lastModifiedDate` 等属性 |
| `FileList` | 类数组对象，表示一组文件（常见于 `<input type="file">` 的 `files` 属性） |
| `FileReader` | 以异步方式把文件内容读入内存 |
| `Blob` | 「二进制大对象」，表示一段不可变的原始数据，是 `File` 的基类 |
| `URL.createObjectURL()` | 为 Blob/File 创建临时对象 URL，可直接用于 `<img src>` 等场景 |

### 3.2 取得文件

文件通常来自两个入口：

```html
<!-- 入口一：<input type="file"> -->
<input type="file" id="fileInput" multiple>
```

```js
var input = document.getElementById("fileInput");

input.addEventListener("change", function (event) {
    var files = event.target.files;   // FileList

    // FileList 是类数组对象，按索引访问
    for (var i = 0; i < files.length; i++) {
        var file = files[i];
        console.log("文件名：", file.name);          // 例如 photo.png
        console.log("字节数：", file.size);          // 例如 204800
        console.log("MIME 类型：", file.type);       // 例如 image/png
        console.log("最后修改：", file.lastModifiedDate);
    }
});
```

```js
// 入口二：拖放（drag & drop）
var dropZone = document.getElementById("dropZone");

dropZone.addEventListener("dragover", function (event) {
    event.preventDefault();   // 必须阻止默认行为，否则不会触发 drop
});

dropZone.addEventListener("drop", function (event) {
    event.preventDefault();
    var files = event.dataTransfer.files;   // 同样得到 FileList
    console.log("拖入文件数：", files.length);
});
```

注意：`<input type="file">` 上可以通过 `accept` 属性限制可选文件类型（只是过滤，**不是校验**，服务端仍需校验）；文件读取全程在客户端完成，**上传到服务器后仍需在服务端重新校验类型与大小**。

### 3.3 FileReader

`FileReader` 以异步方式读取文件，读取结果通过 `load` 事件取得，`error` 事件表示失败，`progress` 事件报告进度。

| 方法 | 结果类型 | 说明 |
| --- | --- | --- |
| `readAsText(file, [encoding])` | 字符串 | 按文本读取，可指定编码 |
| `readAsDataURL(file)` | data URL 字符串 | 结果形如 `data:image/png;base64,…` |
| `readAsArrayBuffer(file)` | `ArrayBuffer` | 读取为字节数组，适合二进制处理 |
| `readAsBinaryString(file)` | 二进制字符串 | 每个字符对应一个字节（历史接口） |

`FileReader` 的结果保存在 `reader.result` 中。示例：

```js
var input = document.getElementById("fileInput");

input.addEventListener("change", function (event) {
    var file = event.target.files[0];
    if (!file) return;

    var reader = new FileReader();

    // 读取进度
    reader.onprogress = function (evt) {
        if (evt.lengthComputable) {
            var percent = Math.round((evt.loaded / evt.total) * 100);
            console.log("读取进度：" + percent + "%");
        }
    };

    // 读取成功
    reader.onload = function (evt) {
        // evt.target.result 与 reader.result 相同
        console.log("内容长度：", evt.target.result.length);
        document.getElementById("preview").textContent = evt.target.result;
    };

    // 读取失败
    reader.onerror = function () {
        // reader.error 是一个 DOMError 对象，包含 code 字段
        console.error("读取失败：", reader.error && reader.error.code);
    };

    // 开始读取
    reader.readAsText(file, "UTF-8");
});
```

输出说明：选择文本文件后，控制台先输出若干条进度百分比，读取完成后输出内容长度，并在 `#preview` 中显示文件内容；如果文件被删除或无权限读取，则输出错误码。

读取图片预览时使用 `readAsDataURL`：

```mermaid
classDiagram
    class Blob {
      +size
      +type
      +slice(start, end)
    }
    class File {
      +name
      +lastModifiedDate
    }
    class FileList {
      +length
      +item(i)
    }
    class FileReader {
      +result
      +error
      +readAsText()
      +readAsDataURL()
      +readAsArrayBuffer()
      +abort()
    }
    class URL {
      +createObjectURL(blob)
      +revokeObjectURL(url)
    }
    Blob <|-- File
    FileList "1" o-- "many" File
    FileReader ..> Blob : 异步读取
    URL ..> Blob : 生成临时对象地址
```

图解说明：

- `File` 继承自 `Blob`，所以 `slice()` 分片、`createObjectURL()` 这些能力对文件同样可用——大文件分片上传就建立在这条继承关系上。
- `FileList` 是类数组（来自 `input.files` 或 `dataTransfer.files`），它只是入口，真正干活的只有 `FileReader`。
- `FileReader` 是**异步**的：结果只在 `load` 事件之后才可用，读取途中可以用 `abort()` 取消。

```js
var reader = new FileReader();
reader.onload = function (evt) {
    var img = document.createElement("img");
    img.src = evt.target.result;    // data URL，可直接作为图片源
    document.body.appendChild(img);
};
reader.readAsDataURL(file);
```

### 3.4 读取部分文件与 Blob

`File` 继承自 `Blob`，因此支持 `slice()` 方法，可以只读取文件的某一段（大文件分片上传、断点续传的基础）：

```js
var file = document.getElementById("fileInput").files[0];

// 只读取前 1024 字节
var blob = file.slice(0, 1024);
// 历史上存在带前缀的版本：file.webkitSlice(0, 1024) / file.mozSlice(0, 1024)

var reader = new FileReader();
reader.onload = function (evt) {
    console.log("读取到 " + blob.size + " 字节");
    console.log("片段内容：", evt.target.result);
};
reader.readAsBinaryString(blob);
```

`Blob` 也可以直接由代码构造，用于把内存中的数据当成文件处理：

```js
// 由字符串构造 Blob
var blob = new Blob(["Hello, File API!"], { type: "text/plain" });
console.log(blob.size);   // 16
console.log(blob.type);   // "text/plain"

// 由 Blob 生成临时对象 URL，可直接赋给 <a href> 或 <img src>
var url = URL.createObjectURL(blob);
console.log(url);         // 形如 blob:http://example.com/uuid

// 用完记得释放
URL.revokeObjectURL(url);
```

对象 URL 与 data URL 的区别：data URL 把内容内嵌在字符串里，大文件会让页面体积暴涨；对象 URL 只是指向内存中 Blob 的一个引用，更适合大文件与流式处理。

### 3.5 注意事项

- **读取是异步的**，不要在 `readAsText()` 之后立刻读 `reader.result`。
- **大文件要分片读取**，一次性 `readAsDataURL` 几 GB 的文件会直接撑爆内存。
- **文件读取完全在客户端**，因此任何「客户端校验」都不能替代服务端校验。
- **`FileReader` 的结果在 `load` 之后才可用**，`abort()` 可以中途取消读取（会触发 `abort` 事件）。

## 四、Web Workers

### 4.1 解决什么问题

JavaScript 是单线程语言：一个页面只有一条主线程同时做渲染、事件响应与脚本执行。任何长耗时计算（大数据排序、图像处理、加密）都会阻塞主线程，表现为页面卡死、动画停住、滚动无响应。

Web Workers 提供了「后台线程」：脚本可以启动一个独立的 Worker 线程，把耗时计算放进去，主线程继续响应用户操作。Worker 与主线程**不共享内存**，只能通过消息传递数据。

### 4.2 基本用法

```js
// 主线程
var worker = new Worker("worker.js");

// 发送消息
worker.postMessage({ type: "start", data: [5, 1, 4, 2, 3] });

// 接收消息
worker.onmessage = function (event) {
    console.log("Worker 返回：", event.data);   // 例如 [1,2,3,4,5]
};

// 错误处理
worker.onerror = function (event) {
    console.error("Worker 出错：", event.message, event.filename, event.lineno);
};

// 结束 Worker
worker.terminate();
```

```js
// worker.js —— 运行在 Worker 线程中
self.onmessage = function (event) {
    var msg = event.data;

    if (msg.type === "start") {
        // 在后台线程里放心地做耗时计算
        var sorted = msg.data.slice().sort(function (a, b) {
            return a - b;
        });
        // 把结果发回主线程
        self.postMessage(sorted);
    }
};
```

输出说明：主线程把数组发给 Worker，Worker 排序后回传，主线程在 `onmessage` 中拿到 `[1,2,3,4,5]`；主线程在此期间不会被阻塞。

```mermaid
sequenceDiagram
    participant M as 主线程 window
    participant W as Worker 线程 self
    M->>W: new Worker 注册 onmessage
    M->>W: postMessage 数据 结构化克隆
    Note over M: 主线程继续响应事件与渲染 不被阻塞
    W->>W: 在自己的全局作用域里做耗时计算
    W->>M: postMessage 结果
    M->>M: onmessage 拿到结果 再更新 DOM
    Note over W: Worker 里没有 document 无法改界面
    M->>W: terminate 结束线程
```

图解说明：

- 两边**不共享内存**：消息会被结构化克隆，所以改一边的对象不会影响另一边（代价是大数组的拷贝开销，可用 Transferable 转移缓冲区）。
- Worker 拿不到 `document`，任何界面更新都必须 `postMessage` 回主线程由主线程执行。
- 主线程不被阻塞是全部价值所在：排序、图像处理、加密这类重计算都适合搬进 Worker。

### 4.3 传递数据

`postMessage` 的数据会被**结构化克隆**（structured clone），而不是共享引用。这意味着：

- 主线程与 Worker 中的对象互相独立，修改对方不会影响自己。
- **不能传递函数**（函数不可克隆），也不能传递 DOM 节点。
- 传统上不支持传递函数与 DOM 节点；大数组的拷贝有开销。较新的实现支持 `Transferable`（如 `ArrayBuffer`）零拷贝转移：`worker.postMessage(buffer, [buffer])`，转移后主线程中的原缓冲区会失效（**以具体版本为准**）。

### 4.4 Worker 的全局作用域

Worker 脚本运行在自己的全局作用域中，**不是** `window`：

| 可用 | 不可用 |
| --- | --- |
| `self`（即 Worker 全局对象） | `window`、`document`（无法访问 DOM） |
| `postMessage` / `onmessage` | `alert`、`confirm` |
| `importScripts(url1, url2)`（引入依赖脚本） | 父页面上的任何变量（不共享） |
| `navigator`、`location`（只读） | `localStorage`、`sessionStorage` |
| `setTimeout` / `setInterval` | 大部分 BOM 对象 |
| `XMLHttpRequest`（可发网络请求） | DOM 事件模型 |

Worker 内的错误不会冒泡到主线程，必须通过 `onerror` 监听。

### 4.5 注意事项

- **Worker 不能操作 DOM**。要更新界面必须把结果 `postMessage` 回主线程，由主线程改 DOM。
- **每个 Worker 都是一个独立的 JS 环境**，启动有成本（脚本加载与初始化），不要为很小的计算创建 Worker。
- **Worker 里的全局变量在任务之间保留**，长期运行的 Worker 要注意内存泄漏。
- **同源限制**：Worker 脚本通常必须与页面同源（可通过 `Blob` URL 变通，**以具体版本与 CSP 配置为准**）。
- 调试时注意浏览器开发者工具中 Worker 线程的断点与控制台是独立面板。

## 五、Server-Sent Events（SSE）

### 5.1 解决什么问题

SSE 让服务器可以**主动向浏览器推送**文本数据，浏览器只需发起一次 HTTP 请求，之后服务器可持续向这条连接写入消息。典型场景：实时新闻推送、股票行情、进度通知、日志流。

与 WebSocket 的区别：

| 维度 | SSE | WebSocket |
| --- | --- | --- |
| 方向 | 服务器 → 浏览器（单向） | 双向 |
| 协议 | 普通 HTTP | 独立的 WebSocket 协议 |
| 数据 | 文本（UTF-8） | 文本与二进制 |
| 断线重连 | 浏览器自动重连 | 需自行实现 |

SSE 的数据格式称为「事件流（event stream）」：服务器响应 `Content-Type: text/event-stream`，每条消息以空行结束，字段以 `data:`、`event:`、`id:`、`retry:` 开头。浏览器解析后触发对应事件。

### 5.2 基本用法

```js
var source = new EventSource("events.php");

// 默认消息事件（对应没有 event: 字段的消息）
source.onmessage = function (event) {
    console.log("收到：", event.data);          // 消息正文
    console.log("消息 ID：", event.lastEventId); // 服务器给出的 id
};

// 连接建立
source.onopen = function () {
    console.log("连接已打开");
};

// 错误与断线
source.onerror = function () {
    // 默认会自动重连；如需彻底关闭应调用 close()
    console.log("连接出错或已断开");
};

// 关闭连接
// source.close();
```

服务器端返回的响应形如：

```text
data: 第一条消息

data: 第二条消息
data: 续行也属于同一条消息

event: add
data: 自定义事件的消息

id: 42
data: 带 ID 的消息

retry: 5000
data: 指定重连间隔（毫秒）
```

说明：`data:` 行的内容会被拼成一条消息（多行以换行连接），以空行结束；`event:` 指定的事件名需要用 `addEventListener` 监听；`id:` 用于断线重连时告诉服务器「我收到哪了」（服务器应把它作为 `Last-Event-ID` 请求头读出来）。

```text
一次 SSE 会话的生命周期

  浏览器                                   服务器
    │── GET /events ───────────────────────►│
    │◄─ 200 Content-Type: text/event-stream ─│
    │◄─ data: 第一条消息 ───────────────────│  ← 空行代表一条结束
    │◄─ event: add / data: 新增 ────────────│  ← 自定义事件 用 addEventListener
    │◄─ id: 42 / data: 带 ID ───────────────│  ← 记录进度
    │                                       │
    │ ✂ 网络中断                             │
    │── GET /events  Last-Event-ID: 42 ────►│  ← 浏览器自动重连并带上进度
    │◄─ 补发 42 之后的消息 ──────────────────│
    │                                       │
    └─ source.close()  → 不再重连            │

  关键约束：单向 只支持文本 连接数有限 必须关闭缓冲
```

图解说明：

- 整条通道是「一次 HTTP 请求 + 持续写入响应」，浏览器侧只负责解析事件流并触发事件。
- `id:` 与 `Last-Event-ID` 是一对：有了它，服务器才能在重连后补发遗漏消息，否则客户端会出现消息缺口。
- `close()` 之后不会自动重连；如果在 `onerror` 里决定放弃重连，也必须显式调用 `close()`。

### 5.3 自定义事件

服务器端用 `event:` 字段指定事件名，浏览器端用 `addEventListener` 监听：

```js
var source = new EventSource("events.php");

source.addEventListener("add", function (event) {
    console.log("新增事件：", event.data);
}, false);

source.addEventListener("remove", function (event) {
    console.log("删除事件：", event.data);
}, false);

// 未指定 event: 的消息走 onmessage
source.onmessage = function (event) {
    console.log("普通消息：", event.data);
};
```

注意：**自定义事件必须用 `addEventListener` 监听**，`onmessage` 只接收没有 `event:` 字段的消息。

### 5.4 注意事项

- **SSE 是单向的**，浏览器要发数据仍走普通 HTTP 请求。
- **只支持文本**。需要二进制请改用 WebSocket，或自行做 Base64 编解码。
- **连接数有上限**。HTTP/1.1 下同一域名并发连接数有限（常见为 6 个，具体以浏览器为准），SSE 会长期占用一条，因此不要为每个小部件各开一条 SSE。
- **必须设置正确的响应头**：`Content-Type: text/event-stream`，并且通常需要关闭缓冲（否则消息会被攒起来一批才发出）。响应不可被中间缓存。
- **断线重连是自动的**，服务器端需要能根据 `Last-Event-ID` 补发遗漏的消息，否则客户端会出现消息缺口。
- **`close()` 后不会自动重连**；`onerror` 中若要放弃重连，应显式调用 `close()`。

## 六、常见问题与注意事项（汇总）

1. **前缀不等于标准**。带前缀的 API 说明它仍在演进，行为可能变化。生产代码应优先探测标准版本，再回退到带前缀的版本。
2. **动画用 `requestAnimationFrame`，计时用定时器**。两者职责不同，混用会导致后台标签页电量问题或掉帧。
3. **可见性不等于焦点**。Page Visibility 判断「用户是否看得到」，焦点判断用 `focus`/`blur`。
4. **文件读取全在客户端**，服务端必须重新校验文件类型、大小与内容；也不要信任 `file.type`（它来自扩展名与系统登记）。
5. **Worker 不共享内存、不碰 DOM**。数据必须克隆，界面更新必须回到主线程。
6. **SSE 是单向文本推送**，需要双向或二进制时改用 WebSocket。
7. **所有「新兴 API」都应做能力检测**（参见客户端检测笔记）：`if (typeof window.requestAnimationFrame === "function") { … }`。
8. **API 的具体形态以具体版本为准**。本笔记中的前缀支持、可用字段与限制（如 Transferable、UA-CH、SSE 连接数）都会随浏览器演进变化，落地时务必核对目标浏览器的实际支持情况。

## 七、小结

- 新兴 API 大多不属于 HTML 规范本身，而是各自独立的规范；在实现进度上各浏览器长期不一致，因此**能力检测是使用它们的前提**。
- **`requestAnimationFrame()`** 把重绘时机交给浏览器，替代 `setInterval` 动画循环；每帧都要重新请求，取消用 `cancelAnimationFrame`；动画应按时间而不是按帧计算进度。
- **Page Visibility API** 用 `document.hidden`、`document.visibilityState` 与 `visibilitychange` 事件描述页面是否可见，可用于暂停轮询、动画与音视频。
- **File API** 提供 `File`/`FileList`/`FileReader`/`Blob`，让浏览器能直接读取用户本地文件；读取是异步的，大文件应配合 `slice()` 分片处理。
- **Web Workers** 提供后台线程执行耗时计算，与主线程通过 `postMessage` 传递（克隆）数据，不能访问 DOM。
- **Server-Sent Events** 通过 `EventSource` 建立单向文本推送通道，支持自动重连与自定义事件，适合服务器主动推送场景。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
