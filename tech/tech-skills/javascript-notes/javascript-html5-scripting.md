---
title: JavaScript<HTML5脚本编程>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<HTML5脚本编程>

> **一句话**：HTML5 把一批「原本要靠 hack 才能做到」的能力纳入标准——跨文档消息、原生拖放、媒体播放、历史状态管理；用它们的共同前提是安全校验与能力检测。

HTML5 规范定义了很多新 HTML 标记。为了配合这些标记的变化，HTML5 规范也用显著篇幅定义了很多 JavaScript API。定义这些 API 的用意就是简化此前实现起来困难重重的任务，最终简化创建动态 Web 界面的工作。

## 一、背景与定位

在 HTML5 之前，浏览器已经提供了大量事实上的 API（`getElementById()`、`XMLHttpRequest`、`setTimeout()` 等），但它们要么散落在各自的实现里，要么只属于某一家浏览器，没有统一规范。HTML5 做的事情是把其中一部分“收编”进规范，同时补上若干此前只能靠插件或黑魔法实现的能力。

对前端开发者而言，HTML5 带来的脚本能力大致可以分成四类：

1. **跨文档消息传递（Cross Document Messaging，XDM）**：在不破坏同源策略的前提下，让不同窗口、标签页、iframe 之间安全地通信。
2. **原生拖放（Drag and Drop）**：用一套标准事件和 `dataTransfer` 数据载体实现拖拽交互，不再需要自己用鼠标事件拼装。
3. **媒体元素（`<audio>` / `<video>`）**：浏览器内置音视频播放能力，替代 Flash 等插件。
4. **历史状态管理（History State Management）**：在不刷新页面的前提下修改地址栏 URL 并支持前进/后退，这是单页应用（SPA）路由的基础。

此外，HTML5 还标准化了约束校验（Constraint Validation）、`classList`、`dataset` 等与表单和 DOM 相关的脚本接口。这些能力各有边界，但共同点是把“以前要写几十行 hack 才能做到的事情”变成“调用一个 API”。

需要注意：HTML5 是一个持续演进的“活标准”，各家浏览器对其中 API 的支持进度并不一致。涉及版本敏感的行为时，应当以具体版本为准，并尽量用能力检测（feature detection）而不是 UA 嗅探来决定分支。

```mermaid
mindmap
  root((HTML5 脚本能力))
    跨文档消息 XDM
      postMessage 发送
      message 事件接收
      校验 event.origin
      targetOrigin 安全阀
    原生拖放
      draggable 特性
      七个拖放事件
      dataTransfer 数据载体
      目标默认不可放置
    媒体元素
      audio / video
      HTMLMediaElement
      canPlayType 探测
      加载与播放事件
    历史状态管理
      pushState / replaceState
      popstate 事件
      event.state 状态对象
      SPA 路由基石
    其他标准化接口
      约束校验
      classList / dataset
      requestAnimationFrame
      全屏 API
```

图解说明：

- 四大块能力解决的是四类不同问题：跨窗口通信、拖拽交互、媒体播放、URL 与视图解耦。
- 「其他标准化接口」虽然零散，但把此前大量 jQuery 时代的 hack（类名拼接、`data-*` 读取、动画帧调度）变成了原生 API。
- 它们的共同点是**无需插件、与 DOM 深度集成**，但支持进度不一致，使用前应做能力检测。

## 二、跨文档消息传递（XDM）

### 2.1 解决的问题

浏览器的同源策略（Same-Origin Policy）禁止来自不同源的文档互相访问对方的 DOM。早期要想让两个不同源的页面交换数据，只能借助 `window.name`、`location.hash` 变化、轮询等“旁门左道”，既脆弱又难以保证安全。

XDM 的思路是：**只允许传递数据，不允许直接操作对方文档**。数据被放在一个消息事件里，由接收方自己决定如何处理，这样同源策略的边界仍然成立。

### 2.2 发送消息：postMessage()

核心 API 是窗口对象上的 `postMessage()`：

```javascript
// 在发送方窗口中调用
// 参数一：要传递的消息，可以是字符串，也可以是可结构化克隆的对象（对象、数组、Date 等）
// 参数二：目标窗口的源（协议 + 域名 + 端口），用于限制谁有资格接收
iframe.contentWindow.postMessage("Hello, world!", "https://example.com");
```

第二个参数是安全阀：

- 写具体源（如 `"https://example.com"`）时，只有该源的窗口才会真正收到消息，其他源会直接丢弃。
- 写 `"*"` 表示任意源都可以接收，**在生产环境应谨慎使用**，否则可能被第三方页面通过 iframe 嵌套并窃取数据。
- 在较新的规范中，`postMessage()` 还支持第三个参数（`transfer`，用于转移 `MessagePort`/`ArrayBuffer` 等可转移对象），以及用 `targetOrigin` 加上 `windowProxy` 的写法；这些细节以具体版本为准。

常见的发送目标写法：

```javascript
// 发给 iframe 内的文档
document.getElementById("myFrame").contentWindow.postMessage(data, "https://example.com");

// 发给打开当前窗口的父窗口
window.opener.postMessage(data, "https://example.com");

// 发给自己（多用于页面内部解耦）
window.postMessage(data, window.location.origin);
```

### 2.3 接收消息：message 事件

接收方需要订阅 `message` 事件：

```javascript
window.addEventListener("message", function (event) {
  // event.data    —— 发送方传过来的消息内容
  // event.origin  —— 发送方文档的源，形如 "https://example.com"
  // event.source  —— 发送方窗口的代理对象，可用于回传消息
  // event.ports   —— 与消息一起转移的 MessagePort 列表（较新规范）

  // 第一件事永远是校验来源
  if (event.origin !== "https://trusted.example.com") {
    return;
  }

  console.log("收到消息：", event.data);

  // 可以在校验通过后回复对方
  event.source.postMessage("已收到", event.origin);
}, false);
```

**校验 `event.origin` 是使用 XDM 的铁律**。任何窗口（包括你不认识的第三方页面）都可以给你发 `message`，如果不校验来源就直接把 `event.data` 拼进 `innerHTML` 或 `eval`，就等于打开了一个跨站脚本（XSS）入口。

```mermaid
sequenceDiagram
    participant A as 父页面 app.example.com
    participant I as iframe  trusted.example.com
    Note over A,I: 不同源, DOM 互相不可访问
    A->>A: 获取 iframe.contentWindow
    A->>I: postMessage(data, "https://trusted.example.com")
    Note over I: 浏览器核对 targetOrigin
    alt origin 匹配
        I-->>I: 触发 message 事件
        I->>I: 第一件事: 校验 event.origin
        I->>I: 解析 data(优先 JSON + try-catch)
        I->>I: 用 textContent 渲染, 不用 innerHTML
        I->>A: event.source.postMessage("已收到", event.origin)
        A->>A: 同样校验 origin 后再处理回复
    else origin 不匹配
        I-->>I: 消息被浏览器直接丢弃
    end
```

图解说明：

- XDM 只传递数据、不允许操作对方文档，这是同源策略边界仍然成立的前提。
- 发送方的 `targetOrigin` 与接收方的 `event.origin` 是两道独立的闸门，两边都写具体源才能形成闭环。
- 收到消息后的三条安全动作缺一不可：校验来源、解析包异常、渲染用 `textContent`。

### 2.4 与 JSON 的配合

`postMessage()` 传递结构化数据时，接收方拿到的是数据的深拷贝，双方修改互不影响。实践中常见做法是先 `JSON.stringify()` 再传字符串，兼容性最好；现代浏览器也可以直接传对象，但要确认目标浏览器支持结构化克隆。

```javascript
// 发送结构化数据
var payload = { type: "resize", width: 800, height: 600 };
iframe.contentWindow.postMessage(JSON.stringify(payload), "https://example.com");

// 接收并解析
window.addEventListener("message", function (event) {
  if (event.origin !== "https://example.com") return;
  var msg = JSON.parse(event.data);
  if (msg.type === "resize") {
    console.log(msg.width, msg.height); // 800 600
  }
}, false);
```

## 三、原生拖放

### 3.1 让元素可拖动

HTML5 允许给任意元素加上 `draggable` 特性来开启拖放能力：

```html
<!-- 默认情况下，图像、链接和选中的文本是可拖动的 -->
<img src="logo.png" alt="" />

<!-- 普通元素默认不可拖动，需要显式声明 -->
<div id="dragSource" draggable="true">拖我</div>
```

`draggable` 的取值是 `"true"`、`"false"` 或 `"auto"`（默认）。注意：给它加 CSS 样式（如 `cursor: move`）不会让它变得可拖动。

### 3.2 拖放事件

拖放过程由两组事件组成：一组在**被拖动的元素**上触发，另一组在**放置目标**上触发。

| 事件 | 触发对象 | 触发时机 |
| --- | --- | --- |
| `dragstart` | 被拖动元素 | 开始拖动时触发一次 |
| `drag` | 被拖动元素 | 拖动过程中持续触发 |
| `dragend` | 被拖动元素 | 拖动结束（无论成功放置与否） |
| `dragenter` | 放置目标 | 被拖动元素进入其范围时 |
| `dragover` | 放置目标 | 被拖动元素在其范围内持续移动时 |
| `dragleave` | 放置目标 | 被拖动元素离开其范围时 |
| `drop` | 放置目标 | 在其范围内释放鼠标时 |

关键点：**默认情况下任何元素都不是有效的放置目标**。必须在 `dragenter` 和 `dragover` 事件处理程序中调用 `preventDefault()`，浏览器才会认为该元素允许放置，`drop` 事件也才会触发。

```javascript
var target = document.getElementById("dropTarget");

target.addEventListener("dragenter", function (event) {
  event.preventDefault();           // 允许进入
}, false);

target.addEventListener("dragover", function (event) {
  event.preventDefault();           // 允许悬停
  // 可用 event.dataTransfer.dropEffect 提示视觉反馈
}, false);

target.addEventListener("drop", function (event) {
  event.preventDefault();           // 阻止浏览器默认处理（如打开链接）
  var data = event.dataTransfer.getData("text/plain");
  console.log("放下内容：", data);
}, false);
```

```mermaid
sequenceDiagram
    participant S as 被拖动元素(draggable=true)
    participant D as 放置目标
    Note over S: 按下并开始移动
    S->>S: dragstart —— 唯一能 setData 的时机
    S->>S: 设置 effectAllowed / setDragImage
    S->>D: 鼠标进入目标范围
    D->>D: dragenter —— 必须 preventDefault
    S->>D: 在目标上移动
    D->>D: dragover —— 必须 preventDefault<br/>可设置 dropEffect 做视觉反馈
    S->>D: 鼠标移出又移入
    D->>D: dragleave / dragenter 交替
    alt 在目标上释放
        D->>D: drop —— getData 读取数据<br/>preventDefault 阻止默认行为
        S->>S: dragend —— 无论成功与否都触发
    else 在目标外释放
        S->>S: dragend —— dataTransfer 数据被清空
    end
```

图解说明：

- 拖放是两套事件并行：`dragstart` / `drag` / `dragend` 在源元素上，`dragenter` / `dragover` / `dragleave` / `drop` 在目标元素上。
- `dragenter` 与 `dragover` 里不调用 `preventDefault()`，目标就永远是「不可放置」的，`drop` 事件根本不会触发——这是拖不进去最常见的原因。
- 数据只能在 `dragstart` 里写入，`dragend` 之后 `dataTransfer` 会被清空，指望在异步回调里读它一定是空的。

### 3.3 dataTransfer 对象

拖放过程中的数据载体是事件对象的 `dataTransfer` 属性，它只在拖放事件期间有效。主要成员：

- `setData(format, data)`：设置数据。早期 IE 使用 `"text"` 和 `"URL"` 两种格式，标准写法是 `"text/plain"` 和 `"text/uri-list"`，实际项目中两种都写上可以兼容老代码。
- `getData(format)`：读取数据，格式不匹配返回空字符串。
- `clearData(format)`：清除指定格式（或全部）的数据。
- `types`：当前已保存的数据格式列表（数组）。
- `dropEffect`：期望的放置效果，取值 `"none"`、`"copy"`、`"link"`、`"move"`，影响鼠标指针样式。
- `effectAllowed`：在 `dragstart` 中声明允许的操作，取值包括 `"uninitialized"`、`"none"`、`"copy"`、`"copyLink"`、`"copyMove"`、`"link"`、`"linkMove"`、`"move"`、`"all"`。
- `setDragImage(image, x, y)`：自定义拖动时跟随鼠标的图像。
- `files`：拖入的是文件时（例如从桌面拖入浏览器），该属性包含一个 `FileList`。

```javascript
var source = document.getElementById("dragSource");

source.addEventListener("dragstart", function (event) {
  event.dataTransfer.setData("text/plain", "被拖动的数据");
  event.dataTransfer.effectAllowed = "move";   // 只允许移动
  // 自定义拖动预览图
  var img = document.createElement("img");
  img.src = "ghost.png";
  event.dataTransfer.setDragImage(img, 10, 10);
}, false);
```

只有 `dragstart` 事件里可以设置数据；`dragend` 之后 `dataTransfer` 中的数据会被清空，因此不要指望在异步回调里还读得到它。

```text
dataTransfer 的生命周期与成员分工

时间轴:
  dragstart ─────────> dragover ─────────> drop ─────────> dragend
     │                    │                  │                │
   可写                 只读/改效果          只读             数据已清空
   setData            dropEffect          getData          读不到任何值
   effectAllowed      types               files
   setDragImage

成员:
  数据通道   : setData / getData / clearData / types / files
  效果协商   : effectAllowed(在 dragstart 声明)  ←→  dropEffect(在 dragover 声明)
  视觉       : setDragImage(image, x, y)

数据格式:
  早期 IE    : "text"      / "URL"
  标准写法   : "text/plain" / "text/uri-list"
  实战做法   : 两种都写一遍, 兼容老代码
```

图解说明：

- `dataTransfer` 是「事件期间有效」的临时载体，跨事件、跨异步回调读取都会得到空数据。
- `effectAllowed` 与 `dropEffect` 是一对协商机制：源声明允许什么操作，目标在 `dragover` 里决定实际效果，二者共同决定鼠标指针样式。
- 写数据只在 `dragstart`，读数据只在 `drop`，中间过程只能读 `types` 来决定要不要高亮目标。

## 四、媒体元素

### 4.1 基本用法

`<audio>` 与 `<video>` 提供了浏览器原生的媒体播放能力：

```html
<video id="myVideo" src="movie.mp4" controls width="640" height="360" poster="cover.jpg"></video>
<audio id="myAudio" src="song.mp3" controls></audio>
```

常用特性：

- `src`：媒体资源地址（也可以用 `<source>` 子元素提供多个候选源，按顺序尝试）。
- `controls`：显示浏览器自带控制条。
- `autoplay`：加载完成后自动播放；多数浏览器已默认禁止带声音的自动播放。
- `loop`：循环播放。
- `preload`：`"none"` / `"metadata"` / `"auto"`，提示浏览器预加载策略。
- `muted`：静音。
- `poster`（仅 `<video>`）：视频未播放时显示的封面图。

### 4.2 脚本控制

媒体元素实现了 `HTMLMediaElement` 接口，脚本可以读写其属性并调用其方法：

```javascript
var video = document.getElementById("myVideo");

video.play();          // 开始播放
video.pause();         // 暂停
video.currentTime = 30;        // 跳转到第 30 秒
video.volume = 0.5;            // 音量 0 ~ 1
video.muted = true;            // 静音
video.playbackRate = 1.5;      // 倍速播放（是否支持以具体版本为准）
```

只读属性常用于展示进度：`duration`（总时长，秒）、`currentTime`、`paused`、`ended`、`buffered`、`played`、`readyState`、`networkState`、`videoWidth` / `videoHeight`。

### 4.3 检测编码支持：canPlayType()

不是所有浏览器都能播放所有格式，因此标准做法是准备多份资源并让浏览器自己挑：

```html
<video id="myVideo" controls>
  <source src="movie.webm" type="video/webm; codecs='vp8, vorbis'" />
  <source src="movie.mp4" type="video/mp4; codecs='avc1.42E01E, mp4a.40.2'" />
  <source src="movie.ogv" type="video/ogg; codecs='theora, vorbis'" />
  您的浏览器不支持 HTML5 视频。
</video>
```

也可以用脚本判断：

```javascript
var video = document.getElementById("myVideo");

// 返回值有三种：空字符串（不支持）、"maybe"（可能支持）、"probably"（基本确定支持）
var canPlay = video.canPlayType("video/mp4; codecs='avc1.42E01E'");
console.log(canPlay); // 例如 "probably"

if (canPlay === "") {
  console.log("该浏览器不支持此编码，回退到其他方案");
}
```

`canPlayType()` 只给出“可能性”，最终能不能播还会受系统解码器、DRM 等因素影响，属于以具体版本与环境为准的判断。

### 4.4 媒体事件

媒体元素有一整套事件，常用的包括：

- 加载相关：`loadstart`、`progress`、`loadedmetadata`、`loadeddata`、`canplay`、`canplaythrough`、`error`、`stalled`、`waiting`。
- 播放相关：`play`、`playing`、`pause`、`ended`、`timeupdate`、`seeked`、`ratechange`、`volumechange`、`durationchange`。

```javascript
var video = document.getElementById("myVideo");

video.addEventListener("loadedmetadata", function () {
  console.log("时长：" + video.duration + " 秒");
}, false);

video.addEventListener("timeupdate", function () {
  // 每隔一段时间触发，用于刷新进度条
  console.log("当前进度：" + video.currentTime);
}, false);

video.addEventListener("error", function () {
  console.log("媒体加载失败");
}, false);
```

```mermaid
flowchart TD
    A[设置 src 或多个 source] --> B[loadstart]
    B --> C[progress 周期性触发<br/>缓冲进度]
    C --> D[loadedmetadata<br/>duration / videoWidth 可读]
    D --> E[loadeddata]
    E --> F{能播放了吗?}
    F -->|canplay| G[可以开始播放]
    G --> H[canplaythrough<br/>能流畅播完]
    F -->|缓冲不足| I[waiting<br/>播放被迫暂停]
    I --> C
    G --> J[play → playing]
    J --> K[timeupdate 刷新进度条]
    K --> L{用户操作}
    L -->|暂停| M[pause]
    L -->|跳转| N[seeked]
    L -->|改倍速| O[ratechange]
    L -->|播完| P[ended]
    C --> Q{加载失败?}
    Q -->|是| R[error 事件<br/>读 video.error 码]
    Q -->|网络卡住| S[stalled]
```

图解说明：

- 加载事件按「元数据 → 首帧 → 可播放 → 可流畅播完」的顺序推进，`duration` 必须等到 `loadedmetadata` 之后才有值。
- `waiting` 与 `playing` 的交替就是「转圈」现象的来源，进度条和加载动画应当挂在这两个事件上。
- `timeupdate` 触发频率由浏览器决定，不要指望它每帧触发，做进度条足够，做逐帧动画则应使用 `requestAnimationFrame`。

## 五、历史状态管理

### 5.1 为什么需要它

在单页应用中，页面内容由脚本动态切换，但地址栏不变会带来两个问题：用户无法把某个“视图”加入书签，也无法使用浏览器的前进/后退按钮。早期方案是修改 URL 的哈希（hash）并监听 `hashchange`，但哈希 URLs 不够美观，而且服务端无法据此做预渲染。

HTML5 引入了 History API，允许脚本直接修改 URL 并维护历史记录。

### 5.2 pushState 与 replaceState

```javascript
// 三个参数：状态对象、标题、URL（相对或绝对地址，必须与当前页面同源）
history.pushState({ page: 1 }, "第 1 页", "/page/1");
history.replaceState({ page: 2 }, "第 2 页", "/page/2");
```

- `pushState()`：新增一条历史记录，浏览器后退按钮可以回到上一个 URL。
- `replaceState()`：替换当前历史记录，URL 变化但不会新增后退步骤，适合“修正”当前地址。
- 第一个参数是状态对象，可以是任意可序列化的数据，它不会出现在地址栏里，但会被保存到会话历史中，供 `popstate` 事件读取。状态对象的大小通常有限制（各浏览器不同），不要往里塞大量数据。
- 第二个参数是标题，目前大多数浏览器都忽略它，传空字符串即可。
- 第三个参数如果省略，表示不改变 URL。

调用这两个方法**不会触发 `popstate` 事件，也不会刷新页面**，页面脚本需要自己负责更新界面。

### 5.3 popstate 事件

当用户点击前进/后退按钮，或者脚本调用 `history.back()` / `history.forward()` / `history.go()` 时，`window` 上会触发 `popstate` 事件，其 `event.state` 保存着对应历史记录项的状态对象：

```javascript
window.addEventListener("popstate", function (event) {
  var state = event.state;
  if (state) {
    // 根据状态对象还原界面
    render(state.page);
  } else {
    // 首次加载的记录项通常没有状态对象
    render("home");
  }
}, false);
```

注意两个细节：

1. 直接在地址栏输入 URL、刷新页面时不会触发 `popstate`，首次加载的逻辑要单独处理。
2. `event.state` 可能是 `null`（初始记录项），代码里务必做判空。

```mermaid
sequenceDiagram
    participant U as 用户
    participant H as 浏览器历史栈
    participant P as 页面脚本
    Note over H,P: 首次加载 /home
    P->>H: replaceState({route:'home'}, '', '/home')
    P->>P: render('home')
    U->>P: 点击「关于」链接
    P->>P: preventDefault() 阻止整页跳转
    P->>H: pushState({route:'about'}, '', '/about')
    Note over H: 历史栈 = [/home, /about]
    P->>P: render('about') —— 界面要自己更新
    U->>H: 点击浏览器「后退」
    H-->>P: popstate 事件, event.state={route:'home'}
    P->>P: render(event.state.route)
    U->>H: 点击「前进」
    H-->>P: popstate, event.state={route:'about'}
    P->>P: render('about')
    Note over H,P: 直接在地址栏输入 /about 或刷新<br/>不会触发 popstate, 需服务端 fallback
```

图解说明：

- `pushState` / `replaceState` 只改 URL 和历史栈，**不会刷新页面也不会触发 `popstate`**，界面必须由脚本自己更新。
- `popstate` 只在用户点击前进/后退或脚本调用 `history.back()` 等时触发，首次加载与刷新都要单独处理。
- 首次加载用 `replaceState` 补上初始状态，是让后退行为一致的小技巧，否则第一条记录的 `event.state` 会是 `null`。
- 服务端必须能把 `/about` 之类的地址指回同一个 HTML（SPA fallback），否则直接访问会 404。

```mermaid
stateDiagram-v2
    [*] --> 首页: 直接加载
    首页 --> 关于页: pushState
    关于页 --> 详情页: pushState
    详情页 --> 关于页: 后退 → popstate
    关于页 --> 首页: 后退 → popstate
    首页 --> 关于页: 前进 → popstate
    关于页 --> 详情页: 前进 → popstate
    详情页 --> 详情页: replaceState(改参数不新增记录)
    首页 --> 首页: replaceState(补初始状态)
```

图解说明：

- 历史栈是一条线性序列，`pushState` 追加一项并把指针后移，`replaceState` 只改当前项不移动指针。
- 后退/前进只是在栈上移动指针并触发 `popstate`，页面本身从不卸载。
- 需要「改地址但不该新增后退步骤」时用 `replaceState`，典型场景是筛选条件、分页参数这类不该让后退按钮变啰嗦的更新。

### 5.4 完整示例：极简路由

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8" />
  <title>History API 示例</title>
</head>
<body>
  <nav>
    <a href="/home" data-route="home">首页</a>
    <a href="/about" data-route="about">关于</a>
  </nav>
  <main id="view">加载中…</main>

  <script>
    var view = document.getElementById("view");

    // 根据状态渲染视图
    function render(route) {
      view.textContent = route === "about" ? "这是“关于”页" : "这是首页";
      document.title = route === "about" ? "关于" : "首页";
    }

    // 拦截导航链接，改用 pushState 而不是整页跳转
    document.querySelector("nav").addEventListener("click", function (event) {
      var link = event.target.closest("a[data-route]");
      if (!link) return;

      event.preventDefault();                       // 阻止默认跳转
      var route = link.getAttribute("data-route");
      history.pushState({ route: route }, "", link.getAttribute("href"));
      render(route);
    }, false);

    // 响应浏览器前进/后退
    window.addEventListener("popstate", function (event) {
      render(event.state && event.state.route ? event.state.route : "home");
    }, false);

    // 首次加载：用 replaceState 补上初始状态，保证前进/后退行为一致
    history.replaceState({ route: "home" }, "", window.location.href);
    render("home");
  </script>
</body>
</html>
```

输出说明：点击“关于”后地址栏变为 `/about`、页面内容切换但不刷新；点击浏览器后退按钮，地址栏回到原地址，`popstate` 触发，视图恢复为首页。

服务端配合要点：直接访问 `/about` 时，服务器必须能把该请求指向同一个 HTML 文件（通常称为 SPA 的 fallback），否则会得到 404。

## 六、其他与 HTML5 相关的脚本能力（概览）

除上述四大块外，HTML5 还标准化了一批“锦上添花”的接口，简要了解即可，用到时再查文档：

- **约束校验（Constraint Validation）**：表单元素新增 `checkValidity()`、`setCustomValidity()`、`validity`（`ValidityState` 对象）与 `invalid` 事件，配合 `required`、`pattern`、`min`、`max`、`type="email"` 等特性在提交前做校验。
- **`classList`**：以 `add()` / `remove()` / `toggle()` / `contains()` / `replace()` 操作类名，取代笨重的 `className` 字符串拼接。
- **`dataset`**：通过 `data-*` 自定义特性读写数据，例如 `el.dataset.userId` 对应 `data-user-id`。
- **`requestAnimationFrame()`**：按屏幕刷新频率调度动画帧，比 `setInterval()` 更省电、更平滑（该接口后来被移出 HTML5，纳入更通用的动画帧规范）。
- **全屏 API**：`element.requestFullscreen()` 与 `document.exitFullscreen()`，早期存在带前缀的实现。
- **`hidden` 特性、`details/summary`、`<dialog>`** 等标记配合的脚本行为。

这些 API 的具体命名、参数与支持情况变化较快，**以具体版本为准**，使用前请确认目标浏览器的支持矩阵。

## 七、常见问题与注意事项

1. **XDM 必须校验来源**。`event.origin` 的校验要精确到协议、域名和端口，`"http://example.com"` 与 `"https://example.com"` 是不同的源。
2. **`postMessage()` 的第二个参数不要长期使用 `"*"`**。它会让任何窗口都能收到消息，在涉及用户数据的场景中是明显的越权风险。
3. **拖放默认不可放置**。忘了在 `dragenter` / `dragover` 中 `preventDefault()`，是最常见的“拖不进去”原因。
4. **`dataTransfer` 只在拖放事件内有效**。跨事件、跨异步回调读取会得到空数据。
5. **媒体自动播放受限**。现代浏览器默认拦截带声音的自动播放，通常需要用户手势（点击）后才能 `play()`，否则 Promise 会被拒绝（以具体版本为准）。
6. **History API 只改 URL 不改内容**。`pushState()` 之后界面要自己更新；并且后端要能处理这些 URL 的直接访问。
7. **状态对象有体积限制**。大对象应存在内存或服务端，不要塞进历史状态。
8. **能力检测优先于 UA 判断**。写 `if (window.postMessage)` 而不是判断浏览器版本号。
9. **不要假设所有 HTML5 API 同时可用**。旧环境（尤其是仍在使用的旧版 IE）缺少其中很多能力，必要时提供降级方案。

## 八、小结

HTML5 脚本编程的核心价值，是把一批“原本要靠 hack 才能实现”的能力纳入标准：

- **跨文档消息传递**用 `postMessage()` + `message` 事件，在同源策略之外提供了一条受控的数据通道，安全关键在于校验 `event.origin`。
- **原生拖放**通过 `draggable` 特性、七个拖放事件和 `dataTransfer` 对象，把拖拽交互标准化；记住“目标元素默认不接收放置”。
- **媒体元素**让浏览器原生播放音视频，脚本可以通过属性、方法和一整套事件精细控制播放行为，`canPlayType()` 用于探测格式支持。
- **历史状态管理**用 `pushState()` / `replaceState()` / `popstate` 实现了无刷新 URL 变更，是单页应用路由的基石。

这些 API 的共同特点是与 DOM 深度集成、无需插件、语义清晰。掌握它们之后，写动态 Web 界面时更多是在“组合标准能力”，而不是“绕开浏览器限制”。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
