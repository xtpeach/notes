---
title: JavaScript<百度地图>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<百度地图>

> **一句话**：接入百度地图 JS API 只有五步（申请 AK → 引脚本 → 建地图 → 加覆盖物/控件 → 调服务），但真正会踩坑的只有两件事——坐标系要转换、密钥权限要收窄。

## 背景：为什么会有这一篇

做 Web 端“附近的人”“门店定位”“路径规划”“轨迹回放”这类需求时，最常见的做法是在页面里嵌入地图 SDK。百度地图开放平台提供了浏览器端 JavaScript API（业内常称 JSAPI），开发者只需要引入一个脚本、传入一个密钥（AK，Access Key），就能在页面上创建地图、添加标注、搜索地点、规划路线。

本篇笔记记录接入百度地图 JS API 的完整链路：申请密钥 → 引入脚本 → 创建地图 → 添加覆盖物与控件 → 事件与坐标转换 → 定位与地理编码 → 常见坑。接口名称、参数与配额都会随版本调整，**实际使用时请以百度地图开放平台官方文档及所选 API 版本为准**。

## 一、开发者控制台与 AK

原文要点（保留）：

> 开发者控制台
>
> http://lbsyun.baidu.com/apiconsole/key

在百度地图开放平台（lbsyun.baidu.com）注册并完成开发者认证后，进入“控制台 → 应用管理 → 我的应用”创建应用，即可得到一个 AK。创建应用时最关键的一步是选择**应用类型**，它决定了 AK 能用在哪些场景：

| 应用类型 | 典型用途 | 校验方式 |
| --- | --- | --- |
| 浏览器端 | 页面里直接用 JS API | Referer 白名单 |
| 服务端 | 后端调用 Web 服务 API（地理编码、路线规划、IP 定位等） | IP 白名单 / 签名校验 |
| 微信小程序 | 小程序内调用 | 小程序 AppID 绑定 |
| Android / iOS | 移动端 SDK | 包名 / Bundle ID 校验 |

浏览器端 AK 必须配置 **Referer 白名单**，只有从白名单里的域名加载的页面才能使用该 AK。这是防止 AK 被别人“复制粘贴就用”的主要手段：浏览器端 AK 无法保密（它就写在页面脚本里），所以只能靠 Referer 限制。

配置时常见的两种写法：

- `*.example.com` —— 允许所有子域名（方便，但范围大）；
- 精确域名 `www.example.com` —— 更严格，推荐生产环境使用。

注意 Referer 只在浏览器发起请求时由浏览器附加，**它不是安全边界**（可以被伪造），只是防滥用的第一道闸门。真正的敏感操作（需要密钥签名、额度控制）应当放在服务端，用服务端 AK 完成。

## 二、引入脚本与创建地图

### 2.1 引入 API

最简单的方式是在页面里直接用 `<script>` 引入：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>百度地图示例</title>
  <style>
    html, body { margin: 0; height: 100%; }
    #map { width: 100%; height: 100%; }
  </style>
</head>
<body>
  <div id="map"></div>

  <!-- v 为 API 版本号，ak 换成你自己的浏览器端 AK -->
  <script src="https://api.map.baidu.com/api?v=3.0&ak=你的AK"></script>
  <script>
    // 引入后全局会多出 BMap 命名空间
    const map = new BMap.Map('map');          // 参数是容器元素的 id
    const point = new BMap.Point(116.404, 39.915); // 经度在前，纬度在后
    map.centerAndZoom(point, 15);             // 中心点 + 缩放级别
  </script>
</body>
</html>
```

要点：

- **容器必须有明确的宽高**。如果容器高度为 0（常见于父元素没设高度或用了 `height: 100%` 但父级没高度），地图会显示为空白。这是最常见的“地图不出来”原因。
- **`BMap.Point(经度, 纬度)`** —— 经度在前、纬度在后，写反了会定位到海上或境外。
- 缩放级别越大越详细，具体范围与地图类型有关。
- 版本号 `v` 支持多个取值（如 2.0、3.0 等），不同版本能力不同，**以官方文档为准**；不要在不同版本之间混用 API。

### 2.2 异步加载

如果不想阻塞页面解析，可以动态创建 `<script>`，等它加载完成后再初始化：

```js
function loadBaiduMap(ak, version = '3.0') {
  return new Promise((resolve, reject) => {
    if (window.BMap) { resolve(window.BMap); return; }

    const script = document.createElement('script');
    script.src = `https://api.map.baidu.com/api?v=${version}&ak=${ak}`;
    script.async = true;
    script.onload = () => (window.BMap ? resolve(window.BMap) : reject(new Error('BMap 未就绪')));
    script.onerror = () => reject(new Error('百度地图脚本加载失败'));
    document.head.appendChild(script);
  });
}

loadBaiduMap('你的AK').then((BMap) => {
  const map = new BMap.Map('map');
  map.centerAndZoom(new BMap.Point(116.404, 39.915), 15);
});
```

这种写法适合单页应用：把地图当作“按需加载的重资源”，只有用户真正打开地图页面时才下载。

```mermaid
flowchart TD
    A[控制台创建应用] --> A1[选应用类型: 浏览器端]
    A1 --> A2[配置 Referer 白名单<br/>生产环境写精确域名]
    A2 --> B[拿到浏览器端 AK]
    B --> C{同步还是异步引入?}
    C -->|同步 script 标签| D[页面解析时直接下载 API]
    C -->|动态注入 script| E[loadBaiduMap 返回 Promise<br/>按需加载不阻塞首屏]
    D --> F[全局出现 BMap 命名空间]
    E --> F
    F --> G{容器有高度吗?}
    G -->|没有| H[地图空白 ← 最常见故障]
    G -->|有| I["new BMap.Map('map')"]
    I --> J["new BMap.Point(经度, 纬度)"]
    J --> K["centerAndZoom(point, zoom)"]
    K --> L[addControl / addOverlay / addEventListener]
    L --> M{需要在线服务?}
    M -->|定位/地理编码/搜索/路线| N[调用服务类, 回调里处理失败与配额]
    M -->|不需要| O[完成]
    N --> P[结果坐标统一走 BD-09]
```

图解说明：

- 整条链路上有两个「必须先做对」的节点：Referer 白名单（否则鉴权失败）和容器高度（否则地图空白）。
- 同步引入会阻塞页面解析，地图 SDK 体积不小，单页应用应优先走动态注入的按需加载。
- `BMap.Point(经度, 纬度)` 的参数顺序与直觉相反，写反了会定位到海上或境外，这是初始化阶段最高频的错误。

## 三、核心概念

### 3.1 BMap 命名空间

所有 API 都挂在全局对象 `BMap` 下，可以粗略分成几类：

| 类别 | 常见构造 | 作用 |
| --- | --- | --- |
| 地图 | `BMap.Map` | 地图实例本身 |
| 坐标 | `BMap.Point` | 经纬度点 |
| 覆盖物 | `BMap.Marker`、`BMap.Label`、`BMap.Polygon`、`BMap.Polyline`、`BMap.Circle`、`BMap.InfoWindow` | 画在地图上的东西 |
| 控件 | `BMap.NavigationControl`、`BMap.ScaleControl`、`BMap.MapTypeControl`、`BMap.OverviewMapControl`、`BMap.Geolocation` | 地图上的工具条 |
| 服务 | `BMap.Geocoder`、`BMap.LocalSearch`、`BMap.DrivingRoute`、`BMap.WalkingRoute`、`BMap.TransitRoute` | 地理编码、搜索、路线 |
| 工具 | `BMap.Convertor`、`BMap.Icon`、`BMap.Size` | 坐标转换、自定义图标 |

> 这张表只是入门索引，实际类名、构造参数与可用方法请查阅官方 API 参考。

```mermaid
mindmap
  root((BMap 命名空间))
    地图
      Map 实例
      centerAndZoom
      addOverlay / removeOverlay
      addControl
      enableScrollWheelZoom
    坐标
      Point 经度在前纬度在后
      坐标系 WGS-84 / GCJ-02 / BD-09
      Convertor 转换
    覆盖物
      Marker 标注
      Label
      Polyline 轨迹
      Polygon
      Circle 范围
      InfoWindow 信息窗口
    控件
      NavigationControl
      ScaleControl
      MapTypeControl
      OverviewMapControl
      Geolocation
    服务
      Geocoder 地理编码
      LocalSearch 搜索
      DrivingRoute
      WalkingRoute
      TransitRoute
    工具
      Icon 自定义图标
      Size
```

图解说明：

- 六个类别的职责边界很清楚：地图是容器，覆盖物与控件挂在地图上，坐标贯穿所有 API，服务是联网能力。
- 覆盖物是「画在地图上的东西」，控件是「地图上的工具条」，二者都通过 `addOverlay` / `addControl` 挂到地图实例上。
- 服务类都是异步回调且消耗配额，属于「要单独做缓存与失败兜底」的一类，与纯渲染类的覆盖物不同。

### 3.2 坐标系（最容易踩的坑）

业界常见的坐标体系有三种：

- **WGS-84**：GPS 设备原始坐标，国际通用；
- **GCJ-02**：国内常见的加密坐标系（火星坐标），手机定位、高德/腾讯地图常用；
- **BD-09**：百度地图在 GCJ-02 基础上再做一次加密得到的坐标系。

也就是说：**设备定位拿到的坐标、第三方接口给的坐标，和百度地图上用的坐标不是同一套**。直接把 WGS-84 坐标丢给百度地图，会出现几百米级别的偏移（典型表现是“明明在小区门口，标记却落在马路对面”）。解决办法是用官方提供的坐标转换接口：

```js
// 把设备坐标转换成百度坐标
// translate(points, from, to, callback)
const raw = [new BMap.Point(116.39, 39.91)]; // 假设这是 GPS 原始坐标
BMap.Convertor.translate(raw, 1, 5, function (data) {
  if (data && data.status === 0) {
    const bdPoint = data.points[0];
    console.log('转换后的百度坐标：', bdPoint.lng, bdPoint.lat);
    map.centerAndZoom(bdPoint, 16);
  } else {
    console.error('坐标转换失败');
  }
});
```

其中 `from` / `to` 是坐标类型编号（业界常见的约定是 1 表示 GPS 设备坐标、5 表示百度坐标），**具体取值以官方文档为准**。批量转换时一次传入多个点比逐个转换更高效，且注意转换接口本身可能有频率与数量限制。

```text
三套坐标系的来源与转换关系

WGS-84            GCJ-02              BD-09
(GPS 原始坐标) ──加密──> (火星坐标) ──再加密──> (百度坐标)
                       高德/腾讯/手机定位        百度地图使用

数据从哪来, 决定了要不要转:

  浏览器 navigator.geolocation  →  WGS-84  →  需要转
  手机 SDK / 第三方定位接口      →  多为 GCJ-02 →  需要转
  后端业务库里的门店坐标         →  取决于入库时用了哪套
  BMap.Geolocation 控件返回      →  已是 BD-09  →  不用转
  BMap.Geocoder.getPoint 返回    →  已是 BD-09  →  不用转

典型偏移表现: 「明明在小区门口, 标记却落在马路对面」
→ 不是精度问题, 是坐标系没转, 偏差可达几百米

批量转换的正确姿势: Convertor.translate(points数组, from, to, cb)
  ✓ 一次传一组点, 回调里逐个取结果
  ✗ for 循环里逐个调用 → 触发频率限制
```

图解说明：

- 关键判断是「这份坐标从哪来」：只要不是百度地图自己返回的，默认都不能直接用。
- 偏移表现具有欺骗性——它看起来像「定位精度不够」，实际是坐标系不匹配，换更高精度定位也没用。
- 转换应当收敛到一处（封装层统一做），业务代码只接触百度坐标，避免转换逻辑散落到各个页面。

### 3.3 覆盖物（Overlay）

覆盖物是画在地图上的元素。最常用的是标注 `BMap.Marker`：

```js
const map = new BMap.Map('map');
const point = new BMap.Point(116.404, 39.915);
map.centerAndZoom(point, 15);

const marker = new BMap.Marker(point);   // 默认红色水滴图标
map.addOverlay(marker);                  // 添加到地图
// map.removeOverlay(marker);            // 从地图移除
```

自定义图标用 `BMap.Icon` + `BMap.Size`：

```js
const icon = new BMap.Icon('/static/pin.png', new BMap.Size(32, 40), {
  // 可选参数：偏移量、锚点等，具体字段以官方文档为准
  anchor: new BMap.Size(16, 40)
});
const marker2 = new BMap.Marker(point, { icon });
map.addOverlay(marker2);
```

信息窗口 `BMap.InfoWindow` 用于点击标注后弹出详情：

```js
const info = new BMap.InfoWindow('这里是<b>天安门</b>附近');
marker.addEventListener('click', function () {
  map.openInfoWindow(info, point);
});
```

> 注意：`InfoWindow` 的内容如果来自用户输入，直接拼 HTML 会产生 XSS 风险，应先转义或改用纯文本。

折线、圆形、多边形用于轨迹和范围展示：

```js
// 轨迹折线
const path = [
  new BMap.Point(116.399, 39.910),
  new BMap.Point(116.404, 39.915),
  new BMap.Point(116.410, 39.920)
];
const polyline = new BMap.Polyline(path, { strokeColor: '#2a7', strokeWeight: 4 });
map.addOverlay(polyline);

// 圆形范围（半径单位为米）
const circle = new BMap.Circle(point, 500, {
  strokeColor: '#f00', fillColor: '#f00', fillOpacity: 0.15
});
map.addOverlay(circle);
```

### 3.4 控件

控件通过 `map.addControl()` 添加，位置由构造参数中的 `anchor` 决定（`BMAP_ANCHOR_TOP_LEFT` 等常量）：

```js
map.addControl(new BMap.NavigationControl());  // 平移缩放控件
map.addControl(new BMap.ScaleControl());       // 比例尺
map.addControl(new BMap.MapTypeControl());     // 地图/卫星/混合切换
map.addControl(new BMap.OverviewMapControl()); // 缩略地图
```

如果希望地图支持鼠标滚轮缩放，需要显式开启：

```js
map.enableScrollWheelZoom();   // 默认不开启
map.enableDragging();          // 拖拽（通常默认开启）
map.enableDoubleClickZoom();   // 双击放大
```

## 四、事件

地图和覆盖物都支持 `addEventListener` / `removeEventListener`：

```js
// 地图点击：拿到点击处的坐标
map.addEventListener('click', function (e) {
  console.log('点击坐标：', e.point.lng, e.point.lat);
  // 在点击处放一个标注
  const m = new BMap.Marker(e.point);
  map.addOverlay(m);
});

// 地图加载完成
map.addEventListener('tilesloaded', function () {
  console.log('瓦片加载完成');
});

// 拖拽结束
map.addEventListener('dragend', function () {
  console.log('当前中心：', map.getCenter().lng, map.getCenter().lat);
});

// 缩放结束
map.addEventListener('zoomend', function () {
  console.log('当前缩放级别：', map.getZoom());
});
```

如果地图容器是隐藏的（`display: none`）状态下初始化的，切换显示后可能出现偏移或空白，需要在显示后调用 `map.checkResize()`（部分版本提供）重新计算尺寸，具体方法名以文档为准。

```mermaid
sequenceDiagram
    participant U as 用户
    participant M as 地图实例
    participant O as 覆盖物
    participant S as 在线服务
    U->>M: 点击地图
    M-->>U: click 事件, e.point 给出坐标
    U->>O: new BMap.Marker(e.point) + addOverlay
    U->>O: marker.addEventListener('click')
    O-->>U: 触发 → map.openInfoWindow(info, point)
    U->>M: 拖拽地图
    M-->>U: dragend → map.getCenter()
    U->>M: 滚轮缩放(需 enableScrollWheelZoom)
    M-->>U: zoomend → map.getZoom()
    M-->>U: tilesloaded → 瓦片加载完成
    U->>S: 搜索/地理编码/路线(消耗配额)
    S-->>U: 异步回调(可能失败/限流)
    Note over M,U: 容器曾 display:none 时<br/>显示后需 checkResize 重新计算
```

图解说明：

- 地图事件与普通 DOM 事件最大的差别是事件对象里直接带着坐标（`e.point`），不需要自己换算。
- 覆盖物也可以单独监听事件（`marker.addEventListener('click')`），这是实现「点标注弹详情」的标准做法。
- 在线服务的回调必须处理失败与限流，它们不是纯本地渲染，出错时不会抛异常而是回调参数为空或状态码异常。

## 五、定位、地理编码与路线

### 5.1 浏览器定位

浏览器端定位可以直接用 HTML5 的 `navigator.geolocation`，也可以用百度提供的定位控件：

```js
const geolocation = new BMap.Geolocation();
geolocation.getCurrentPosition(function (r) {
  if (this.getStatus() === BMAP_STATUS_SUCCESS) {
    const point = r.point;           // 已经是百度坐标系
    map.centerAndZoom(point, 16);
    map.addOverlay(new BMap.Marker(point));
    console.log('地址：', r.address ? r.address.province + r.address.city : '未知');
  } else {
    console.warn('定位失败，状态码：', this.getStatus());
  }
}, { enableHighAccuracy: true, timeout: 5000 });
```

定位失败常见原因：用户拒绝授权、页面非 HTTPS（现代浏览器要求安全上下文）、系统定位服务关闭、超时。定位结果同样受坐标系影响（见 3.2）。

### 5.2 地理编码与逆地理编码

- **地理编码**：地址文字 → 坐标（“北京市海淀区中关村大街1号” → 经纬度）；
- **逆地理编码**：坐标 → 地址描述。

```js
const geocoder = new BMap.Geocoder();

// 地址 → 坐标
geocoder.getPoint('北京市海淀区中关村大街1号', function (point) {
  if (point) {
    console.log('坐标：', point.lng, point.lat);
    map.centerAndZoom(point, 16);
    map.addOverlay(new BMap.Marker(point));
  } else {
    console.warn('未找到该地址');
  }
}, '北京市'); // 第三个参数为城市限定，可选

// 坐标 → 地址
geocoder.getLocation(new BMap.Point(116.404, 39.915), function (rs) {
  console.log('地址描述：', rs.address);
  console.log('行政区：', rs.addressComponents.city, rs.addressComponents.district);
});
```

### 5.3 搜索与路线规划

```js
// 关键字检索（在当前城市内）
const local = new BMap.LocalSearch(map, {
  onSearchComplete: function (results) {
    console.log('结果数量：', results ? results.getCurrentNumPois() : 0);
  }
});
local.search('咖啡');

const origin = new BMap.Point(116.399, 39.910);
const destination = new BMap.Point(116.420, 39.930);

// 驾车路线
const driving = new BMap.DrivingRoute(map, {
  onSearchComplete: function (results) {
    console.log('路线规划完成');
  }
});
driving.search(origin, destination);

// 步行 / 公交同理：new BMap.WalkingRoute(...)、new BMap.TransitRoute(...)
```

路线与搜索属于**在线服务**，会消耗配额并受频率限制；它们的结果回调是异步的，务必在回调里处理失败情况（网络异常、配额耗尽、无结果）。

```mermaid
flowchart TD
    A[有一个「位置相关」的需求] --> B{输入是什么?}
    B -->|用户的当前位置| C{用哪种定位?}
    C -->|百度定位控件| D["BMap.Geolocation<br/>结果已是 BD-09"]
    C -->|原生 geolocation| E["navigator.geolocation<br/>结果是 WGS-84, 需转换"]
    D --> F[安全上下文要求: HTTPS]
    E --> F
    F --> G{定位成功?}
    G -->|否| H[提示用户: 授权/系统定位/超时]
    G -->|是| I[centerAndZoom + addOverlay]
    B -->|地址文字| J["Geocoder.getPoint(地址, cb, 城市)"]
    J --> K{point 是否为空?}
    K -->|空| L[未找到该地址 → 提示或放宽城市限定]
    K -->|有| I
    B -->|坐标| M["Geocoder.getLocation(坐标, cb)"]
    M --> N[拿 rs.address 与 addressComponents]
    B -->|关键字| O["LocalSearch(map, {onSearchComplete})"]
    B -->|起点+终点| P["DrivingRoute / WalkingRoute / TransitRoute"]
    O --> Q[回调里读结果数量, 处理无结果]
    P --> Q
    Q --> R[路线/结果直接渲染在地图上]
```

图解说明：

- 定位、地理编码、搜索、路线是四种不同的输入形态，入口类各不相同，但都遵循「异步回调 + 可能无结果」的统一模式。
- 定位失败的原因多半不在代码：用户拒绝授权、非 HTTPS、系统定位服务关闭、超时，提示文案要覆盖这几种。
- 只有 `BMap.Geolocation` 和 `Geocoder` 返回的坐标已经是百度坐标系，原生 `navigator.geolocation` 必须转换。

## 六、工程化落地与选型

### 6.1 在项目里如何封装地图

直接把 `BMap` 的调用散落在页面脚本里，是最省事但最难维护的做法。实际项目中通常会做一层薄封装，把地图相关的细节（容器、初始化、覆盖物管理、坐标转换、错误兜底）收拢到一处：

- **对外暴露业务语义**。对外提供 `showStores(list)`、`focusStore(id)`、`drawRoute(from, to)` 这类方法，而不是让调用方直接 `map.addOverlay`。这样将来更换地图供应商时，只需改封装层。
- **内部管理生命周期**。封装层负责在组件销毁时移除监听器、清理覆盖物、释放实例，避免单页应用切换路由后旧的地图实例继续持有 DOM 引用。
- **统一处理坐标系**。在数据进入地图之前统一做一次转换，业务代码永远只接触“百度坐标”，避免转换逻辑散落各处。
- **统一处理加载失败**。脚本加载失败、AK 鉴权失败、在线服务超时的提示文案与降级方案在封装层统一实现，而不是每个页面各写一遍。
- **按需加载**。地图脚本体积不小，应当在用户真正需要时再动态注入（见 2.2），而不是随主包一起加载。

```text
地图封装层的分层（业务代码只接触最上面一层）

┌───────────────────────────────────────────────────────┐
│ 业务层: showStores(list) / focusStore(id) / drawRoute  │  ← 只讲业务语义
├───────────────────────────────────────────────────────┤
│ 封装层 (map-sdk.js)                                    │
│  ├─ 生命周期: 初始化 / 销毁 / 移除监听 / 清理覆盖物     │
│  ├─ 坐标统一: 入口处 WGS-84/GCJ-02 → BD-09             │
│  ├─ 覆盖物管理: 增删改查, 批量渲染, 聚合                │
│  ├─ 错误兜底: 脚本加载失败 / AK 鉴权失败 / 服务超时    │
│  └─ 按需加载: 动态注入 SDK 脚本                        │
├───────────────────────────────────────────────────────┤
│ 百度地图 JSAPI (BMap.*)                                │  ← 可替换的供应商
└───────────────────────────────────────────────────────┘

不做封装的后果:
  BMap 调用散落各页面 → 换供应商要改 N 处
  坐标转换散落各处   → 某处漏转, 线上偏移难排查
  销毁逻辑重复写     → SPA 切路由后旧实例泄漏
```

图解说明：

- 封装层的核心价值不是「少写几行代码」，而是把坐标系转换、失败兜底、生命周期这三类容易出错且重复的逻辑收拢到一处。
- 对外暴露业务语义（`showStores`）而不是 SDK 动作（`addOverlay`），这样将来换地图供应商只需改封装层。
- 销毁清理在单页应用里尤其重要：不移除监听器、不清理覆盖物会让旧地图实例持续持有 DOM 引用造成内存泄漏。

### 6.2 与其他地图方案的对比与选型

国内常见的方案大致有三类：百度地图开放平台、高德开放平台、腾讯位置服务，以及面向全球的 Mapbox、OpenStreetMap 生态。选型时建议从下面几个维度评估，而不是只看 API 是否顺手：

- **坐标系与数据一致性**。这是首要因素。如果后端数据、第三方定位、其他地图渠道的坐标与所选平台坐标系不一致，转换成本会贯穿整个链路，长期维护成本很高。
- **覆盖范围与数据质量**。本地生活类业务对国内 POI 的丰富度敏感，出海业务则要看目标国家的地图覆盖。
- **配额与成本模型**。免费额度、超出后的计费方式、并发限制都会直接影响架构设计（例如是否需要在服务端做缓存与代理）。
- **授权条款**。商用是否需要额外授权、是否允许离线使用、是否允许缓存瓦片，必须在立项阶段确认，避免上线后返工。
- **功能完备度**。路径规划、实时路况、地理围栏、轨迹纠偏、离线地图等能力是否满足业务需求。
- **前端体积与性能**。SDK 大小、渲染方式（栅格瓦片还是矢量/WebGL）、对低端机的友好程度。

一个务实的建议是：**先用最小成本验证核心场景**（定位、标注、路线），确认坐标系与配额没问题，再决定是否全面铺开。地图接入的风险往往不在 API 有多难，而在于坐标系和授权这两类“一旦选错就很难回头”的问题。

### 6.3 常见的三种反模式

- **把 AK 写死在公共代码里并提交到公开仓库**。即使配了 Referer 白名单，泄露的 AK 仍可能被用于白名单范围内的滥用。应当通过构建时的环境变量注入，并配置好 Referer 白名单。
- **在循环里逐个调用在线服务**。搜索、地理编码、路线规划都是在线接口，循环调用极易触发限流。应当合并请求、批量转换，并在服务端做缓存。
- **把地图当作数据源**。前端直接从地图接口取业务数据并展示，一旦接口变更或配额用尽，页面就空了。地图只负责“展示与交互”，业务数据应当来自自己的后端。

## 七、常见问题与注意事项

1. **地图空白**。九成是容器没有高度。检查 `#map` 及其父元素链是否都能算出高度；用 `height: 100%` 时父级必须也有高度。
2. **坐标偏移**。设备坐标（WGS-84）、第三方坐标（多为 GCJ-02）与百度坐标（BD-09）不一致，必须做转换；转换参数以官方文档为准。
3. **AK 报错 / 鉴权失败**。常见原因：AK 类型选错（浏览器端 AK 不能用于服务端接口）、Referer 白名单没配或没生效（本地调试用 `localhost`、线上域名不一致）、配额用尽。
4. **AK 泄露**。前端 AK 一定会暴露在页面源码里。不要把服务端 AK 写进前端；不要把 AK 提交到公开仓库；白名单尽量收窄。
5. **配额与并发限制**。在线服务（搜索、路线、地理编码）有 QPS 与日配额限制，页面刷新频繁时容易触发限流；必要时做缓存与防抖。
6. **商用授权**。个人开发者与小规模使用与商业使用在配额和授权条款上不同，正式商用前请在开放平台确认当前条款。
7. **HTTPS 与混合内容**。页面是 HTTPS 时，地图相关资源也应走 HTTPS，否则可能被浏览器拦截或降级。
8. **性能**。标注数量很大（上万）时逐个 `addOverlay` 会卡顿，应考虑聚合、按可视区域懒加载，或改用更高性能的渲染方案；具体方案以官方文档为准。
9. **版本差异**。2.x、3.x 以及基于 WebGL 的新版本（如 `BMapGL` 系列）在类名与能力上有差别，升级前先读迁移说明，不要混用。
10. **销毁与内存**。单页应用里切换路由后应移除监听器、清理覆盖物与定时器，避免旧地图实例继续持有 DOM 引用。

## 八、小结

接入百度地图 JS API 的主干流程可以浓缩为五步：

1. 在开发者控制台（http://lbsyun.baidu.com/apiconsole/key ）创建应用，取得浏览器端 AK 并配置 Referer 白名单；
2. 在页面中引入 API 脚本（同步 `<script>` 或动态注入），保证容器有明确宽高；
3. 用 `new BMap.Map(id)` 创建地图，`centerAndZoom(point, zoom)` 设定中心与缩放；
4. 用 `addOverlay` / `addControl` 添加覆盖物与控件，用 `addEventListener` 处理交互事件；
5. 需要定位、地理编码、搜索、路线时调用相应服务类，并处理好异步失败与配额限制。

再叠加两条最容易忽略的底线：**坐标系要转换**、**密钥要收窄权限**。把这两点做对，绝大多数地图接入问题都能避免。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
