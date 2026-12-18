---
title: JavaScript<使用 Canvas 绘图>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<使用 Canvas 绘图>

> **一句话**：`<canvas>` 只是一块位图画布，所有绘制都通过 `getContext("2d")` 返回的上下文完成；它采用「立即模式」，画完就变成像素，不像 SVG 那样保留可交互的节点。

不用说，HTML5 添加的最受欢迎的功能就是 `<canvas>` 元素。这个元素负责在页面中设定一个区域，然后就可以通过 JavaScript 动态地在这个区域中绘制图形。`<canvas>` 元素最早是由苹果公司推出的，当时主要用在其 Dashboard 微件中。很快，HTML5 加入了该元素，主流浏览器也迅速开始支持它。IE9+、Firefox 1.5+、Safari 2+、Opera 9+、Chrome、iOS 版 Safari 以及 Android 版 WebKit 都在某种程度上支持 `<canvas>`。

## 一、背景与基本认识

### 1.1 canvas 是什么

`<canvas>` 本质上是页面上的一块**位图画布**：它本身不包含任何图形内容，只提供一块可绘制的像素区域，真正的绘图工作由 JavaScript 通过“绘图上下文（context）”完成。这一设计与 SVG 恰好相反——SVG 是保留模式（声明式、每个图形都是 DOM 节点、可被 CSS 与事件系统处理），canvas 是立即模式（一次性绘制、画完即成为像素）。

两种模式的取舍：

| 维度 | Canvas | SVG |
| --- | --- | --- |
| 图形数量 | 适合成千上万个图元 | 适合数量较少、结构化的图形 |
| 缩放 | 放大后失真（位图） | 无损缩放（矢量） |
| 事件交互 | 需要自己计算命中区域 | 每个图形都是 DOM 节点，天然支持事件 |
| 可访问性 | 需自行提供替代文本 | 可用 `<title>` / `<desc>` |
| 动画与像素处理 | 逐帧重绘，可读写像素 | 靠 CSS / SMIL 动画 |
| 导出 | `toDataURL()` 导出位图 | 需先渲染到 canvas |

```mermaid
flowchart LR
    subgraph SVG[SVG 保留模式]
      S1[声明式 图形即 DOM 节点] --> S2[CSS 可选中 可绑定事件]
      S2 --> S3[放大无损 但节点多时开销大]
    end
    subgraph CAN[Canvas 立即模式]
      C1[脚本调用绘图指令] --> C2[一次性写入像素]
      C2 --> C3[画完即失忆 交互与命中要自己算]
      C3 --> C4[可读写像素 适合大量图元与特效]
    end
```

图解说明：

- 保留模式（SVG）记得「画了什么」，所以事件、样式、可访问性都自动具备；立即模式（Canvas）只记得「现在长什么样」。
- Canvas 换来的是性能与像素控制能力，代价是命中测试、可访问性、导出污染等都要自己处理。
- 选型判据很简单：图元数量巨大或需要像素级处理选 Canvas；图元少且需要交互/缩放无损选 SVG。

### 1.2 浏览器支持与降级

现代浏览器基本都支持 2D 上下文；3D 方面则有 WebGL（`getContext("webgl")`）以及较新的 WebGPU（以具体版本为准）。作为降级手段，可以：

- 在 `<canvas>` 标签内部写替代内容（不支持的浏览器会显示它）：

```html
<canvas id="chart" width="400" height="300">
  您的浏览器不支持 canvas，请查看下面的文字描述：……
</canvas>
```

- 用能力检测判断：

```javascript
var canvas = document.getElementById("chart");
var ctx = canvas.getContext && canvas.getContext("2d");
if (!ctx) {
  console.warn("当前环境不支持 2D 上下文，已降级为文字描述");
}
```

## 二、基本用法

### 2.1 创建画布与获取上下文

```html
<canvas id="drawing" width="400" height="300"></canvas>
```

```javascript
var canvas = document.getElementById("drawing");

// width / height 是画布的像素尺寸，必须通过特性设置
if (canvas.getContext) {
  var ctx = canvas.getContext("2d");
  // 之后的一切绘图操作都通过 ctx 完成
}
```

几个必须记住的要点：

1. **`width` 和 `height` 决定画布的实际像素尺寸**。如果用 CSS 改它的显示大小而不同步修改特性，画布会被**拉伸**而不是放大，画质变差。
2. **坐标系原点在左上角**，x 轴向右、y 轴向下，单位是像素。
3. **画布初始是透明**的，页面上看到的是它背后的内容。
4. **`getContext()` 多次调用返回同一个上下文对象**（同一类型），不需要重复获取。

```text
canvas 坐标系（原点在左上角，x 向右，y 向下，单位像素）

  (0,0) ────────────────────────────────► x
    │
    │   ┌──────────────┐
    │   │ fillRect     │
    │   │ (10,10,100,60)│  ← 参数依次是 x, y, width, height
    │   └──────────────┘
    │            ● (130,10)  strokeRect 的左上角
    │
    ▼
    y
  注意：角度用弧度；arc 的 0 弧度指向正右方，默认顺时针

  画布像素尺寸 ≠ CSS 显示尺寸
    canvas.width/height  → 实际像素（改了会清空画布）
    style.width/height   → 页面上显示多大（只改它 = 拉伸画面）
```

图解说明：

- y 轴向下是 canvas 与数学坐标系最大的差别，也是「画出来的东西为什么在下面」这类困惑的根源。
- 矩形方法的前两个参数是**左上角**坐标而不是中心，所以旋转时通常要先 `translate` 到中心再画。
- 尺寸那一行是高清屏适配的关键：只改 CSS 尺寸等于把位图拉伸，画面会发虚。

### 2.2 导出图像：toDataURL()

画布内容可以导出成图片：

```javascript
var img = new Image();
img.src = canvas.toDataURL("image/png");   // 默认也是 "image/png"
document.body.appendChild(img);
```

`toDataURL()` 支持 `"image/png"`、`"image/jpeg"`、`"image/webp"` 等 MIME 类型（`image/webp` 的支持以具体版本为准）。

**重要限制**：如果画布上绘制过**跨域图像**，画布会被标记为“被污染（tainted）”，此时调用 `toDataURL()` 或 `getImageData()` 会抛出 `SecurityError`。这是浏览器防止跨站读取图像数据的手段，解决方案是图像服务端配置 CORS 并使用 `crossOrigin` 属性加载：

```javascript
var img = new Image();
img.crossOrigin = "anonymous";       // 请求时带上 Origin 头
img.src = "https://cdn.example.com/pic.png";
img.onload = function () {
  ctx.drawImage(img, 0, 0);
  var url = canvas.toDataURL();     // 不再抛异常
};
```

### 2.3 画布尺寸与 CSS 尺寸

```javascript
// 逻辑尺寸（CSS 像素）与设备像素比
var dpr = window.devicePixelRatio || 1;
canvas.width = 400 * dpr;
canvas.height = 300 * dpr;
canvas.style.width = "400px";
canvas.style.height = "300px";
ctx.scale(dpr, dpr);   // 之后按 CSS 像素坐标绘图即可
```

这段代码是高清屏适配的标准写法：**把画布的像素尺寸乘以设备像素比，再把绘图坐标系缩放回去**，这样线条与文字在高分屏上才清晰。

## 三、2D 上下文：填充与描边

2D 上下文的绝大部分绘图操作可以归为两类：

- **填充（fill）**：用某种样式填充图形的**内部**。
- **描边（stroke）**：沿着图形的**轮廓**画线。

对应的样式属性：

```javascript
ctx.fillStyle = "#ff0000";        // 填充样式：颜色、渐变或图案
ctx.strokeStyle = "rgba(0,0,0,0.5)"; // 描边样式
ctx.lineWidth = 4;                // 线条宽度
ctx.lineCap = "butt";             // 线帽："butt" | "round" | "square"
ctx.lineJoin = "miter";           // 线连接："miter" | "round" | "bevel"
ctx.miterLimit = 10;              // 斜接长度限制
```

样式可以接受 CSS 颜色值（`#rgb`、`#rrggbb`、`rgb()`、`rgba()`、`hsl()` 等），也可以接受渐变对象或图案对象。

### 3.1 绘制矩形

矩形是唯一一类“一步完成”的图形，不需要先构建路径：

```javascript
// 填充矩形
ctx.fillStyle = "#f0a030";
ctx.fillRect(10, 10, 100, 60);        // x, y, width, height

// 描边矩形
ctx.strokeStyle = "#3060f0";
ctx.lineWidth = 3;
ctx.strokeRect(130, 10, 100, 60);

// 清除矩形区域（变回透明）
ctx.clearRect(120, 0, 120, 80);
```

输出说明：`fillRect()` 在画布左上区域画一个橙色实心矩形；`strokeRect()` 在其右侧画一个蓝色边框矩形；`clearRect()` 擦除两块矩形重叠的一块区域，露出透明背景（可以看到页面底色）。

`clearRect()` 是逐帧动画中“清屏”的标准手段——每帧先 `clearRect(0, 0, canvas.width, canvas.height)`，再重新绘制。

## 四、绘制路径

### 4.1 路径的构建流程

复杂图形需要通过路径绘制，基本流程固定为五步：

```javascript
ctx.beginPath();          // 1. 开始新路径（丢弃之前的子路径）
ctx.moveTo(50, 50);       // 2. 移动到起点（不画线）
ctx.lineTo(150, 50);      // 3. 连线
ctx.lineTo(100, 150);
ctx.closePath();          // 4. 闭合路径（回到起点）
ctx.stroke();             // 5. 描边或填充
```

常见路径方法：

```mermaid
flowchart TD
    A[beginPath 开始新路径<br/>丢弃之前残留的子路径] --> B[moveTo 移动画笔<br/>只定位 不画线]
    B --> C[lineTo arc bezierCurveTo 等<br/>逐段追加线段]
    C --> D{要闭合吗?}
    D -->|是| E[closePath 回到起点]
    D -->|否| F[保持开放]
    E --> G[stroke 描边 或 fill 填充]
    F --> G
    G --> H{要裁剪吗?}
    H -->|是| I[clip 把后续绘制限制在路径内]
    H -->|否| J[绘制完成]
```

图解说明：

- 路径是一条**未提交的几何描述**：`beginPath` 到 `stroke`/`fill` 之间只是记账，真正的像素写入发生在最后一步。
- `beginPath` 不能省：上一条路径的子路径会残留，导致两个本不相干的图形之间出现意外连线。
- `clip()` 会把当前路径变成裁剪区并**持续生效**，属于全局状态，务必用 `save()` / `restore()` 包裹。

| 方法 | 作用 |
| --- | --- |
| `beginPath()` | 开始一条新路径 |
| `moveTo(x, y)` | 把“画笔”移到某点 |
| `lineTo(x, y)` | 画直线到某点 |
| `arc(x, y, r, startAngle, endAngle, counterclockwise)` | 画圆弧（弧度制） |
| `arcTo(x1, y1, x2, y2, radius)` | 以切线方式连接两条线的圆角 |
| `rect(x, y, w, h)` | 向路径追加一个矩形子路径 |
| `bezierCurveTo(cp1x, cp1y, cp2x, cp2y, x, y)` | 三次贝塞尔曲线 |
| `quadraticCurveTo(cpx, cpy, x, y)` | 二次贝塞尔曲线 |
| `closePath()` | 闭合当前子路径 |
| `fill()` / `stroke()` | 填充 / 描边 |
| `clip()` | 把后续绘制限制在当前路径内 |
| `isPointInPath(x, y)` | 判断某点是否在路径内 |

### 4.2 绘制圆与圆弧

```javascript
// 整圆：起始角 0，结束角 2π
ctx.beginPath();
ctx.arc(200, 200, 60, 0, Math.PI * 2, false);
ctx.fillStyle = "#4caf50";
ctx.fill();

// 扇形：从 -90°（正上方）到 0°（正右方）
ctx.beginPath();
ctx.moveTo(400, 200);                       // 先回到圆心
ctx.arc(400, 200, 60, -Math.PI / 2, 0, false);
ctx.closePath();
ctx.strokeStyle = "#e91e63";
ctx.lineWidth = 4;
ctx.stroke();
```

角度使用**弧度**，方向默认顺时针（`counterclockwise` 传 `true` 为逆时针）。绘制扇形时一定要先 `moveTo()` 到圆心并 `closePath()`，否则会得到一条弦而不是扇形。

### 4.3 曲线

```javascript
// 二次贝塞尔曲线：一个控制点
ctx.beginPath();
ctx.moveTo(50, 300);
ctx.quadraticCurveTo(200, 200, 350, 300);
ctx.stroke();

// 三次贝塞尔曲线：两个控制点
ctx.beginPath();
ctx.moveTo(50, 350);
ctx.bezierCurveTo(150, 250, 250, 450, 350, 350);
ctx.stroke();
```

控制点决定了曲线在端点处的切线方向，这是它与折线最本质的区别。实际项目中常用它们绘制平滑折线图、手写笔迹拟合等。

### 4.4 命中测试：isPointInPath()

`isPointInPath(x, y)` 可以判断坐标是否落在当前路径内，这为“点击画布上的某个图形”提供了最简单的实现方式：

```javascript
var circle = { x: 200, y: 200, r: 60 };

canvas.addEventListener("click", function (event) {
  var rect = canvas.getBoundingClientRect();
  var x = event.clientX - rect.left;
  var y = event.clientY - rect.top;

  // 每次判断前都要重新构建路径，因为路径会被后续绘制清空
  ctx.beginPath();
  ctx.arc(circle.x, circle.y, circle.r, 0, Math.PI * 2, false);

  if (ctx.isPointInPath(x, y)) {
    console.log("点中了圆形");
  }
});
```

注意两点：判断前必须**重建路径**；坐标必须换算到**画布坐标系**（用 `getBoundingClientRect()` 得到画布在视口中的位置）。对于图形较多或频繁点击的场景，自己用数学公式判断通常更快。

## 五、绘制文本

2D 上下文提供两个文本绘制方法和一个测量方法：

```javascript
ctx.font = "bold 20px 'Microsoft YaHei', sans-serif";
ctx.textAlign = "center";       // "left" | "right" | "center" | "start" | "end"
ctx.textBaseline = "middle";    // "top" | "hanging" | "middle" | "alphabetic" | "ideographic" | "bottom"

ctx.fillStyle = "#333";
ctx.fillText("Hello Canvas", 200, 100);     // 填充文字
ctx.strokeStyle = "#999";
ctx.strokeText("Hello Canvas", 200, 140);   // 描边文字

var metrics = ctx.measureText("Hello Canvas");
console.log(metrics.width);     // 文字宽度（像素）
```

- `fillText(text, x, y)` / `strokeText(text, x, y)` 还可以接受第四个参数 `maxWidth`，超出宽度时浏览器会压缩或截断文字（具体行为以具体版本为准）。
- `textAlign` 以 `x` 为基准决定水平对齐，`textBaseline` 以 `y` 为基准决定垂直对齐，绘制居中文字时把 `textAlign` 设为 `"center"`、`textBaseline` 设为 `"middle"` 最省事。
- `measureText()` 返回 `TextMetrics`，其 `width` 是最常用的值，可用于“文字两端对齐”“气泡框自适应宽度”等需求。较新的浏览器还在 `TextMetrics` 上提供了 `actualBoundingBoxAscent` 等指标，以具体版本为准。

文字绘制性能开销较大，频繁重绘大量文字时应当缓存到离屏画布上，或使用 DOM 元素叠加。

## 六、变换

变换（transformation）改变的是**后续所有绘制操作的坐标系**，而不是某个图形本身。常用方法：

```javascript
ctx.translate(100, 50);      // 平移原点
ctx.rotate(Math.PI / 4);     // 绕原点旋转（弧度，顺时针）
ctx.scale(2, 0.5);           // 缩放（x 方向 2 倍，y 方向 0.5 倍）
ctx.transform(a, b, c, d, e, f);    // 直接乘以变换矩阵
ctx.setTransform(a, b, c, d, e, f); // 先重置为单位矩阵，再应用变换
```

### 6.1 save() 与 restore()

变换会持续影响后续绘制，因此必须用 `save()` / `restore()` 管理状态：

```javascript
ctx.save();                       // 保存当前状态（变换、样式、裁剪区、阴影等）

ctx.translate(150, 150);
ctx.rotate(Math.PI / 6);
ctx.fillStyle = "#ff9800";
ctx.fillRect(-50, -50, 100, 100); // 以 (150,150) 为中心旋转 30° 的矩形

ctx.restore();                    // 恢复到 save() 时的状态
```

`save()` 压栈、`restore()` 出栈，可以嵌套使用。除了变换矩阵，**样式属性、线宽、裁剪区域、阴影设置、全局透明度**等也都属于被保存的状态。

```text
save / restore 是一棵状态栈

  绘制开始
    │
    ├─ ctx.save()            栈: [S0 默认状态]
    │    translate + rotate  ← 变换只影响这层之后
    │    fillRect(...)
    │
    ├─ ctx.save()            栈: [S0, S1]
    │    scale + clip        ← 嵌套：这一层再叠加新的变换
    │    stroke()
    │
    ├─ ctx.restore()         栈: [S0]   ← 撤销 scale/clip，回到 S1 之前的 S0
    └─ ctx.restore()         栈: []     ← 完全回到初始状态

  被保存的状态：变换矩阵、fillStyle/strokeStyle、lineWidth、
               lineCap/lineJoin、裁剪区、阴影四项、globalAlpha、
               globalCompositeOperation、font/textAlign/textBaseline
```

图解说明：

- 变换、样式、裁剪区都是**持续生效的全局状态**，不是「画完这个图形就结束」，这是 canvas 最常见的 bug 来源。
- `save()` / `restore()` 必须成对且按栈的顺序使用：一次 `restore()` 只弹出一层，不会「一次性清空」。
- 把「一段需要特殊变换的绘制」整体包在 `save/restore` 里，是让多次调用互不污染的标准做法（如指针绘制示例）。

### 6.2 绘制一个旋转的钟表指针

```javascript
function drawHand(ctx, centerX, centerY, length, angle) {
  ctx.save();
  ctx.translate(centerX, centerY);   // 把原点移到表盘中心
  ctx.rotate(angle);                 // 旋转到指定角度
  ctx.beginPath();
  ctx.moveTo(0, 0);
  ctx.lineTo(0, -length);            // 沿 y 轴负方向画线
  ctx.lineWidth = 4;
  ctx.lineCap = "round";
  ctx.stroke();
  ctx.restore();                     // 还原，避免影响下一次绘制
}

drawHand(ctx, 200, 200, 80, Math.PI / 6);   // 指向 2 点方向
```

输出说明：在以 (200, 200) 为圆心、半径 80 的位置画出一根指针，角度 30°（从正上方顺时针）。每次调用都独立保存与还原状态，重复调用不会累积变换。

## 七、阴影

2D 上下文支持为图形和文字添加阴影：

```javascript
ctx.shadowColor = "rgba(0, 0, 0, 0.5)";  // 阴影颜色
ctx.shadowOffsetX = 5;                   // x 方向偏移
ctx.shadowOffsetY = 5;                   // y 方向偏移
ctx.shadowBlur = 10;                     // 模糊程度（不是半径）

ctx.fillStyle = "#2196f3";
ctx.fillRect(50, 50, 120, 80);
```

要点：

- 四个属性都是**全局状态**，会作用于之后的所有绘制，用完记得复位（或用 `save()` / `restore()` 包裹）。
- `shadowBlur` 与 `shadowColor` 一起才有意义，`shadowColor` 设为透明可以关闭阴影。
- **阴影开销很大**，尤其在大面积、模糊值高时；动画中应尽量避免，或先渲染到离屏画布再贴图。

## 八、渐变

### 8.1 线性渐变

```javascript
// createLinearGradient(x0, y0, x1, y1)：渐变线的起点与终点
var gradient = ctx.createLinearGradient(0, 0, 0, 200);
gradient.addColorStop(0, "#ff0000");    // 偏移 0 处
gradient.addColorStop(0.5, "#ffff00");  // 中间
gradient.addColorStop(1, "#0000ff");    // 偏移 1 处

ctx.fillStyle = gradient;               // 把渐变赋给样式
ctx.fillRect(10, 10, 200, 200);
```

渐变坐标定义的是**渐变方向与跨度**，与填充的图形形状无关：同一条渐变线既可以填充矩形，也可以填充圆。偏移量必须在 0 到 1 之间，可以多次调用 `addColorStop()` 添加色标。

### 8.2 径向渐变

```javascript
// createRadialGradient(x0, y0, r0, x1, y1, r1)：起始圆与结束圆
var radial = ctx.createRadialGradient(150, 150, 10, 150, 150, 100);
radial.addColorStop(0, "#ffffff");
radial.addColorStop(1, "#1976d2");

ctx.fillStyle = radial;
ctx.beginPath();
ctx.arc(150, 150, 100, 0, Math.PI * 2, false);
ctx.fill();
```

两个圆**同心**时得到标准的径向渐变；把两个圆的圆心错开，则得到偏心渐变，常用于模拟立体光感。结束圆半径为 0 时行为不稳定，应避免。

## 九、图案

图案（pattern）用于把一张图像平铺到某个区域：

```javascript
var img = new Image();
img.onload = function () {
  // createPattern(image, repetition)
  // repetition: "repeat" | "repeat-x" | "repeat-y" | "no-repeat"
  var pattern = ctx.createPattern(img, "repeat");
  ctx.fillStyle = pattern;
  ctx.fillRect(0, 0, 300, 300);
};
img.src = "texture.png";
```

注意：图像必须**加载完成**后才能创建图案，否则得到的是空图案。图案同样可以赋给 `strokeStyle`，实现“图片描边”。跨域图像会让画布被污染（见 2.2 节）。

## 十、使用图像

`drawImage()` 是把图像绘制到画布上的通用方法，有三种重载形式：

```javascript
// 形式一：原样绘制到 (x, y)
ctx.drawImage(img, 10, 10);

// 形式二：缩放绘制到 (x, y, width, height)
ctx.drawImage(img, 10, 10, 200, 100);

// 形式三：裁剪源图 + 缩放绘制
// sx, sy, sWidth, sHeight —— 源图上要截取的区域
// dx, dy, dWidth, dHeight —— 目标画布上的位置与尺寸
ctx.drawImage(img, 50, 50, 100, 100, 0, 0, 400, 400);
```

形式三在**精灵图（sprite）**动画中非常常用：从大图中截取一帧，放大或缩小后画到画布上。

```javascript
var sprite = new Image();
sprite.onload = function () {
  // 假设精灵图里有 4 帧，每帧 64x64
  var frame = 0;
  function drawFrame() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.drawImage(sprite, frame * 64, 0, 64, 64, 100, 100, 128, 128);
    frame = (frame + 1) % 4;
  }
  setInterval(drawFrame, 150);      // 约 6~7 帧每秒
};
sprite.src = "sprite.png";
```

`drawImage()` 的第一个参数还可以是另一个 `<canvas>` 或 `<video>` 元素，这使得“离屏画布缓存”“视频帧截图”成为可能。图像必须先加载完成再绘制，画之前务必等待 `onload`（或用 `img.complete` 判断）。

## 十一、图像数据

### 11.1 getImageData 与 putImageData

2D 上下文允许直接读写像素：

```javascript
// getImageData(x, y, width, height)
var imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);

console.log(imageData.width, imageData.height);
// data 是一个 Uint8ClampedArray，长度 = width * height * 4
console.log(imageData.data.length);

var data = imageData.data;
for (var i = 0; i < data.length; i += 4) {
  var r = data[i], g = data[i + 1], b = data[i + 2], a = data[i + 3];
  // 每个像素占 4 个字节：R、G、B、A，取值 0~255
}

// 修改后写回画布
imageData.data[0] = 255;              // 把第一个像素的红色分量改为 255
ctx.putImageData(imageData, 0, 0);    // putImageData(imageData, dx, dy)
```

`createImageData(width, height)` 可以创建一块新的空白图像数据。

```text
ImageData 的内存布局（width * height * 4 字节）

  像素 0        像素 1        像素 2
  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
  │ R │ G │ B │ A │ R │ G │ B │ A │ R │ G │ B │ A │  …
  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
   i  i+1 i+2 i+3  i+4 …            i += 4 步进

  data 是 Uint8ClampedArray：赋值自动钳制到 0~255，不会溢出回绕
  所以滤镜循环几乎总是写成 for (i = 0; i < data.length; i += 4)

  三条铁律
    1) 跨域图像会污染画布 → getImageData 抛 SecurityError
    2) putImageData 忽略变换与裁剪 → 需要变换请改用 drawImage
    3) 百万级像素逐个遍历会阻塞主线程 → 分块处理或改用 WebGL
```

图解说明：

- 像素在内存里是**按行平铺的 RGBA 四元组**，没有「行」的概念，循环步长固定为 4。
- `Uint8ClampedArray` 的钳制行为让「算错也不炸」：写 300 会变成 255，写 -5 会变成 0。
- `putImageData()` 直接按像素覆盖写入，之前的 `translate`/`rotate`/`clip` 一律不生效，这是它与 `drawImage()` 最容易混淆的差别。

### 11.2 灰度滤镜示例

```javascript
function toGrayscale(ctx, canvas) {
  var imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
  var data = imageData.data;

  for (var i = 0; i < data.length; i += 4) {
    var avg = (data[i] + data[i + 1] + data[i + 2]) / 3;  // 简单平均
    data[i] = data[i + 1] = data[i + 2] = avg;             // R=G=B 得到灰色
    // data[i + 3] 保持不变（透明度）
  }

  ctx.putImageData(imageData, 0, 0);
}
```

像素操作的注意点：

1. **性能开销大**。逐像素遍历百万级数据会明显阻塞主线程，做滤镜时可考虑分块处理，或改用 WebGL 着色器。
2. **受同源策略约束**。绘制过跨域图像的画布调用 `getImageData()` 会抛 `SecurityError`。
3. **`putImageData()` 不受变换与裁剪影响**。它直接按像素覆盖写入，之前的 `translate()` / `rotate()` / `clip()` 都不起作用（这一点与 `drawImage()` 相反）。
4. **`data` 是 `Uint8ClampedArray`**，赋值会自动钳制到 0~255，不会溢出回绕。

## 十二、合成

### 12.1 全局透明度

```javascript
ctx.globalAlpha = 0.5;      // 0.0 ~ 1.0
ctx.fillRect(10, 10, 100, 100);
ctx.globalAlpha = 1.0;      // 记得复位
```

`globalAlpha` 会影响之后所有绘制，同样是全局状态。

### 12.2 合成操作

`globalCompositeOperation` 决定新绘制的图形如何与已有内容混合，常见取值：

| 取值 | 效果 |
| --- | --- |
| `source-over` | 默认值，新图形绘制在已有内容之上 |
| `destination-over` | 新图形绘制在已有内容之下 |
| `source-in` | 只保留新图形与已有内容重叠的部分（以新图形为准） |
| `destination-in` | 只保留已有内容与新图形重叠的部分 |
| `source-out` | 只保留新图形不与已有内容重叠的部分 |
| `destination-out` | 只保留已有内容不与新图形重叠的部分（相当于擦除） |
| `source-atop` | 新图形只画在已有内容上方的重叠区域 |
| `destination-atop` | 已有内容只保留新图形覆盖到的部分 |
| `lighter` | 叠加（相加），常用于发光效果 |
| `xor` | 重叠区域变透明 |
| `copy` | 只保留新图形，清除其余内容 |

```javascript
// 用 destination-out 实现“橡皮擦”效果
ctx.globalCompositeOperation = "destination-out";
ctx.beginPath();
ctx.arc(150, 150, 40, 0, Math.PI * 2, false);
ctx.fill();
ctx.globalCompositeOperation = "source-over";   // 还原
```

完整取值还包含 `copy`、`multiply`、`screen`、`overlay`、`darken`、`lighten` 等混合模式（混合模式的支持情况以具体版本为准）。

```mermaid
mindmap
  root((2D 上下文能力全景))
    基本图形
      fillRect strokeRect clearRect
      路径 beginPath moveTo lineTo
      arc arcTo
      贝塞尔曲线
    样式
      fillStyle strokeStyle
      lineWidth lineCap lineJoin
      渐变 线性与径向
      图案 createPattern
      阴影 shadow 四项
    文本
      fillText strokeText
      measureText
      textAlign textBaseline
    变换与状态
      translate rotate scale transform
      save restore 状态栈
      clip 裁剪区
    图像与像素
      drawImage 三种重载
      getImageData putImageData
      toDataURL 导出
    合成
      globalAlpha
      globalCompositeOperation
```

图解说明：

- 这张脑图就是 2D 上下文 API 的全部骨架：任何复杂绘制都落在其中某一支上。
- 样式、变换、合成三支都是**全局状态**，用完必须复位或用 `save/restore` 包裹——这是 canvas 三大坑之一。
- 图像与像素这一支受同源策略约束：一旦画过跨域图像，导出与读像素都会被 `SecurityError` 拦住。

## 十三、典型示例：简易画板

把前面的知识点组合起来，下面实现一个支持拖动画线、清屏与导出图片的画板：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8" />
  <title>Canvas 画板示例</title>
  <style>
    canvas { border: 1px solid #ccc; touch-action: none; cursor: crosshair; }
  </style>
</head>
<body>
  <canvas id="pad" width="600" height="400"></canvas>
  <p>
    <button id="clear">清屏</button>
    <button id="export">导出 PNG</button>
  </p>

  <script>
    var canvas = document.getElementById("pad");
    var ctx = canvas.getContext("2d");
    var drawing = false;

    // 统一的坐标换算：把浏览器坐标转换为画布坐标
    function getPos(event) {
      var rect = canvas.getBoundingClientRect();
      return {
        x: event.clientX - rect.left,
        y: event.clientY - rect.top
      };
    }

    function start(event) {
      drawing = true;
      var p = getPos(event);
      ctx.beginPath();
      ctx.moveTo(p.x, p.y);
    }

    function move(event) {
      if (!drawing) return;
      var p = getPos(event);
      ctx.lineTo(p.x, p.y);
      ctx.lineWidth = 3;
      ctx.lineCap = "round";
      ctx.lineJoin = "round";
      ctx.strokeStyle = "#1976d2";
      ctx.stroke();
    }

    function end() {
      drawing = false;
    }

    // 鼠标事件
    canvas.addEventListener("mousedown", start);
    canvas.addEventListener("mousemove", move);
    window.addEventListener("mouseup", end);

    // 触摸事件（passive: false 以便阻止默认滚动）
    canvas.addEventListener("touchstart", function (e) { e.preventDefault(); start(e.touches[0]); }, { passive: false });
    canvas.addEventListener("touchmove", function (e) { e.preventDefault(); move(e.touches[0]); }, { passive: false });
    canvas.addEventListener("touchend", end);

    // 清屏
    document.getElementById("clear").addEventListener("click", function () {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
    });

    // 导出
    document.getElementById("export").addEventListener("click", function () {
      var url = canvas.toDataURL("image/png");
      var a = document.createElement("a");
      a.href = url;
      a.download = "drawing.png";
      a.click();
    });
  </script>
</body>
</html>
```

输出说明：按住鼠标或手指在画布上拖动即可画出蓝色圆头线条；点击“清屏”擦除全部内容；点击“导出 PNG”把当前画布下载为 `drawing.png`。`touch-action: none` 与 `preventDefault()` 用来阻止移动端的页面滚动。

这个例子体现了几个实践细节：**坐标必须换算到画布坐标系**、`mouseup` 绑在 `window` 上以免拖出画布后无法结束、`lineCap` / `lineJoin` 设为 `round` 让线条更自然、导出前要确认画布没有被跨域图像污染。

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as canvas 元素
    participant X as 2D 上下文
    participant W as window
    U->>C: mousedown / touchstart
    C->>X: getPos 换算坐标
    C->>X: beginPath + moveTo
    U->>C: mousemove / touchmove
    C->>X: lineTo + stroke 逐段描线
    U->>W: mouseup（绑在 window 上）
    W->>C: drawing = false 结束本笔
    U->>C: 点击「清屏」
    C->>X: clearRect 全画布
    U->>C: 点击「导出 PNG」
    C->>X: toDataURL
    X-->>U: 触发下载 drawing.png
```

图解说明：

- 一次「笔画」的生命周期是：`mousedown` 开始 → 若干次 `mousemove` 追加线段 → `mouseup` 结束。
- `mouseup` 绑在 `window` 而不是 canvas 上，是为了防止「拖出画布后松手」导致 `drawing` 永远为 true。
- 触摸分支必须 `preventDefault()` 并配合 `touch-action: none`，否则移动端会把手势当成页面滚动。

## 十四、WebGL 简述

除了 2D 上下文，`getContext()` 还可以获取 WebGL 上下文，用于 GPU 加速的 3D 渲染：

```javascript
var canvas = document.getElementById("gl");
var gl = canvas.getContext("webgl") || canvas.getContext("experimental-webgl");

if (!gl) {
  console.warn("当前环境不支持 WebGL");
} else {
  gl.clearColor(0.0, 0.0, 0.0, 1.0);   // 设定清屏颜色
  gl.clear(gl.COLOR_BUFFER_BIT);       // 用该颜色清屏
}
```

WebGL 的编程模型与 2D 上下文完全不同：需要编写顶点着色器与片元着色器（GLSL）、管理缓冲区与纹理、处理矩阵变换。2D 上下文适合图表、绘图、简单特效；WebGL 适合 3D 场景、复杂滤镜、粒子系统。较新的浏览器还提供了 WebGPU，性能更强但支持范围与 API 仍在演进，**以具体版本为准**。

## 十五、常见问题与注意事项

1. **`width` / `height` 必须用特性设置**，用 CSS 改只会拉伸画面。
2. **必须先 `getContext("2d")`**。在 `<canvas>` 元素本身上调用绘图方法是不存在的，所有方法都在上下文上。
3. **绘制前确认图像已加载**。`drawImage()`、`createPattern()` 在图像未就绪时不会报错，但什么也画不出来。
4. **画布被跨域图像污染后不能导出**。`toDataURL()` / `getImageData()` 会抛 `SecurityError`，需要 CORS 与 `crossOrigin`。
5. **样式与变换是全局状态**。改完记得复位，或用 `save()` / `restore()` 成对包裹。
6. **`beginPath()` 不能省**。不调用它，前一次路径的子路径会残留，导致意外连线。
7. **角度用弧度**，不是度数；`Math.PI` 是 180°。
8. **`putImageData()` 忽略变换与裁剪**，需要变换时请改用 `drawImage()`。
9. **阴影与像素操作性能开销大**，动画里要谨慎使用，必要时缓存到离屏画布。
10. **文字绘制开销大**，大量文字建议分层或缓存。
11. **高分屏适配**：乘以 `devicePixelRatio` 设置画布尺寸并 `scale()`，否则画面发虚。
12. **画布内容不会自动保存**。清空或改变 `width` / `height` 都会清空全部内容（重设尺寸等于重置画布）。
13. **可访问性要自己负责**。canvas 内部内容对读屏器不可见，应提供 `<canvas>` 内的替代文本或 `aria-label`。
14. **动画用 `requestAnimationFrame()`** 而不是 `setInterval()`，它会与屏幕刷新同步，更省电、更流畅。
15. **注意内存**。长时间动画应复用画布，避免频繁创建销毁；离屏缓存也要及时释放。

## 十六、小结

- `<canvas>` 是 HTML5 提供的**位图画布**，本身没有内容，绘图全部通过 `getContext("2d")` 返回的上下文完成；坐标系原点在左上角，单位是像素。
- **矩形**可以直接 `fillRect()` / `strokeRect()` / `clearRect()`；**其他图形**必须先 `beginPath()` 构建路径，再用 `fill()` / `stroke()` 绘制。
- **样式**由 `fillStyle` / `strokeStyle` / `lineWidth` / `lineCap` / `lineJoin` 控制；样式可以是颜色、渐变或图案。
- **文本**用 `fillText()` / `strokeText()` 绘制，`measureText()` 测量宽度，`textAlign` / `textBaseline` 控制对齐。
- **变换**（`translate` / `rotate` / `scale` / `transform`）作用于坐标系，配合 `save()` / `restore()` 管理状态。
- **阴影**、**渐变**、**图案**、**合成**分别对应 `shadow*` 属性、`createLinearGradient()` / `createRadialGradient()`、`createPattern()`、`globalCompositeOperation`。
- **图像**用 `drawImage()`（三种重载）绘制，**像素**用 `getImageData()` / `putImageData()` 读写，**导出**用 `toDataURL()`。
- 三大坑分别是：**未加载完就绘制**、**跨域污染导致无法导出**、**全局状态忘记复位**；掌握这三点基本就能避开 canvas 开发中绝大多数问题。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
