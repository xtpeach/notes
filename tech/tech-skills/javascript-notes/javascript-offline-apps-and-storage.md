---
title: JavaScript<离线应用与客户端存储>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<离线应用与客户端存储>

> **一句话**：离线能力 = 「资源缓存」（Service Worker + Cache Storage，解决页面能不能打开）+「数据持久化」（localStorage / IndexedDB，解决打开后有没有数据），两者缺一不可。

## 背景：为什么要做离线

支持离线 Web 应用开发是 HTML5 的另一个重点。所谓离线 Web 应用，就是在设备不能上网的情况下仍然可以运行的应用。HTML5 把离线应用作为重点，主要是基于开发人员的心愿。前端开发人员一直希望 Web 应用能够与传统的客户端应用同台竞技，起码做到只要设备有电就能使用。

这句话背后是 Web 的一个长期短板：传统网页“必须连着服务器才能用”，网络一断就白屏。而原生应用把代码和数据都装在本地，飞行模式下照样能打开。离线能力的本质就是**把资源（代码、样式、图片、字体）和数据（用户内容、缓存结果）预先放到客户端**，并在断网时用本地副本顶上。

要实现这个目标，需要两条腿走路：

1. **资源离线**：把 HTML/CSS/JS/图片缓存到本地，拦截网络请求，返回缓存内容 —— 现代做法是 Service Worker + Cache Storage；
2. **数据持久化**：把用户数据、结构化数据存到本地 —— 做法是 `localStorage`、`IndexedDB`、Cookie 等客户端存储。

两条腿分工不同：前者解决“页面能不能打开”，后者解决“打开后有没有数据”。只做资源缓存不存数据，断网时页面是空的；只存数据不缓存资源，断网时页面根本打不开。

```mermaid
flowchart TD
    A[用户打开页面] --> B{网络可用?}
    B -->|是| C[正常请求服务器]
    C --> D[资源落 Cache Storage]
    C --> E[数据落 localStorage / IndexedDB]
    B -->|否| F[Service Worker 拦截请求]
    F --> G{缓存里有吗?}
    G -->|有| H[返回缓存资源 → 页面能打开]
    G -->|没有| I[返回离线兜底页]
    H --> J[从本地存储读数据 → 界面有内容]
    I --> K[白屏 / 提示无网络]
    E --> J
```

图解说明：

- 断网时的第一条路是 Service Worker：它把「请求服务器」这一步整个替换成「查缓存」，这是页面能打开的前提。
- 页面打开后，数据只能来自本地存储——本地没有数据，界面就是空壳，所以资源侧和数据侧必须成对设计。
- 缓存完全miss时的兜底页（`offline.html`）不是可选项：没有它，用户看到的是浏览器的错误页，体验等同于“没做离线”。

## 一、离线应用的技术演进

### 1.1 早期方案：AppCache（已被废弃）

HTML5 早期提供过一套基于 `<html manifest>` 的应用缓存机制：写一个 `.appcache` 清单文件，列出要缓存的资源，浏览器按清单下载并缓存，断网时直接用缓存。

```text
CACHE MANIFEST
# 注释行

CACHE:
/index.html
/static/app.js
/static/app.css

NETWORK:
/api/*

FALLBACK:
/ /offline.html
```

**需要明确的是：这套机制已经被标准废弃并从主流浏览器中逐步移除。** 它的问题在于更新逻辑脆弱（清单文件本身的更新依赖缓存校验机制，容易出现“改了代码用户却永远拿不到新版本”），且无法精细控制缓存策略。

结论：历史代码里可能还会见到，但新项目不要再用。今天的等价物是 Service Worker + Cache Storage。

```mermaid
flowchart LR
    A[首次访问页面] --> B[浏览器下载 manifest 清单]
    B --> C[按 CACHE 段逐个下载资源]
    C --> D[写入应用缓存]
    D --> E[再次访问]
    E --> F{manifest 文件本身变了?}
    F -->|没变| G[直接用缓存<br/>断网也能跑]
    F -->|变了| H[重新下载清单与全部资源]
    H --> D
    E2[NETWORK 段] -.->|不缓存, 必须联网| I[如 /api/*]
    E3[FALLBACK 段] -.->|缓存 miss 时替代| J[如 /offline.html]
```

图解说明：

- AppCache 的整个更新链条都挂在「清单文件本身有没有变」上，而清单文件自己也要走缓存校验，一旦这一步判定失败，用户就永远拿不到新版本。
- 三个段落分工是硬编码的：CACHE 缓存、NETWORK 强制联网、FALLBACK 兜底，开发者没有任何 JavaScript 层面的干预机会。
- 这就是它被 Service Worker 取代的原因：Service Worker 把缓存决策交给一段可编程的脚本，而不是一份静态清单。

### 1.2 现代方案：Service Worker

Service Worker 是运行在页面之外的独立脚本（浏览器后台线程），它可以拦截页面发出的网络请求，并决定返回网络结果、缓存结果还是自定义响应。这使它成为离线能力的核心。

它的生命周期：

```text
注册 register()
   ↓
安装 install()   —— 通常在这里预缓存核心资源
   ↓
等待（waiting）  —— 旧 Service Worker 仍在控制页面时不会立即接管
   ↓
激活 activate()  —— 通常在这里清理旧版本缓存
   ↓
运行 fetch 事件   —— 拦截并响应页面请求
```

基本示例：

```js
// sw.js（必须放在站点根目录或能覆盖作用域的路径下）
const CACHE_NAME = 'app-v1';
const PRECACHE = ['/', '/index.html', '/static/app.js', '/static/app.css'];

self.addEventListener('install', (event) => {
  // waitUntil 告诉浏览器：这些异步工作完成前不要认为安装结束
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => cache.addAll(PRECACHE))  // 逐个下载并缓存
      .then(() => self.skipWaiting())            // 可选：跳过等待，立即接管
  );
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((names) =>
      Promise.all(
        names
          .filter((n) => n !== CACHE_NAME)       // 只保留当前版本
          .map((n) => caches.delete(n))
      )
    ).then(() => self.clients.claim())          // 可选：立即控制已打开的页面
  );
});

self.addEventListener('fetch', (event) => {
  // 只处理 GET；POST 等请求直接放行
  if (event.request.method !== 'GET') return;

  event.respondWith(
    caches.match(event.request).then((cached) => {
      // 缓存优先：有缓存就用缓存，没有再走网络
      return cached || fetch(event.request);
    })
  );
});
```

在页面里注册：

```js
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/sw.js')
      .then((reg) => console.log('SW 注册成功，作用域：', reg.scope))
      .catch((err) => console.error('SW 注册失败：', err));
  });
}
```

> **硬性前提：Service Worker 只在安全上下文（HTTPS，localhost 除外）中可用**，因为它能拦截页面所有请求，权限极高，浏览器不允许在明文 HTTP 上开放。Cache Storage 也同样要求安全上下文。

```mermaid
stateDiagram-v2
    [*] --> 解析脚本: register('/sw.js')
    解析脚本 --> installing: 浏览器下载并解析成功
    解析脚本 --> redundant: 下载失败 / 语法错误
    installing --> installed: install 事件完成 waitUntil
    installed --> activating: 旧 SW 已释放 或 skipWaiting()
    installed --> waiting: 旧 SW 仍在控制页面
    waiting --> activating: 旧 SW 被注销 / 页面全部关闭
    activating --> activated: activate 事件完成 clients.claim()
    activated --> 拦截fetch: 页面请求走 SW
    拦截fetch --> activated: 返回缓存或网络响应
    activated --> redundant: 被新版本替换
    redundant --> [*]
```

图解说明：

- `waiting` 是最容易卡住的中间态：只要还有标签页被旧版本控制着，新版本就不会接管，表现为「改了 sw.js 但页面毫无变化」。
- `skipWaiting()` + `clients.claim()` 可以强行跳过等待立即接管，代价是正在运行的页面可能拿到「一半新一半旧」的资源组合。
- `redundant` 不是错误态，而是「被替换/安装失败」的终态；一个 SW 一生只会安装一次，升级必须注册新的脚本内容。
- 整个状态机决定了离线能力的生效时机：**没有走到 `activated`，缓存与拦截就完全不生效**。

### 1.3 常见缓存策略

| 策略 | 做法 | 适用 |
| --- | --- | --- |
| 缓存优先（Cache First） | 有缓存直接返回，没有再请求网络 | 静态资源、版本化文件 |
| 网络优先（Network First） | 先请求网络，失败再回退缓存 | 需要最新内容的接口、HTML |
| 先缓存后更新（Stale-While-Revalidate） | 立刻返回缓存，同时后台请求网络更新缓存 | 资讯类内容、图片 |
| 仅缓存（Cache Only） | 只读缓存 | 预缓存的固定资源 |

“先缓存后更新”的写法：

```js
self.addEventListener('fetch', (event) => {
  if (event.request.method !== 'GET') return;

  event.respondWith(
    caches.open(CACHE_NAME).then(async (cache) => {
      const cached = await cache.match(event.request);
      const networkFetch = fetch(event.request)
        .then((response) => {
          // 只缓存成功的响应，避免把 404/500 存进去
          if (response && response.status === 200) {
            cache.put(event.request, response.clone()); // 响应体只能读一次，必须 clone
          }
          return response;
        })
        .catch(() => cached);   // 网络失败时退回缓存

      // 有缓存就先给缓存，同时等待网络更新；没有缓存就等网络
      return cached || networkFetch;
    })
  );
});
```

> `response.clone()` 这一行很关键：响应体是一个流，只能消费一次。要既写入缓存又返回给页面，必须先克隆一份。

```mermaid
flowchart TD
    A[SW 收到 fetch 事件] --> B{这个资源允许过期吗?}
    B -->|绝不能过期<br/>入口 HTML / 鉴权接口| C[网络优先 Network First]
    B -->|可以过期一会儿<br/>资讯 / 图片| D[先缓存后更新 SWR]
    B -->|带内容哈希, 永不变| E[缓存优先 Cache First]
    B -->|预缓存的固定壳| F[仅缓存 Cache Only]
    C --> C1{网络成功?}
    C1 -->|是| C2[返回网络结果 + 顺便更新缓存]
    C1 -->|否| C3[回退缓存; 缓存也没有 → 兜底页]
    D --> D1[立刻返回缓存]
    D1 --> D2[后台请求网络并写入缓存<br/>下次访问生效]
    E --> E1{缓存命中?}
    E1 -->|是| E2[直接返回, 不发请求]
    E1 -->|否| E3[请求网络并缓存]
```

图解说明：

- 选策略的判断标准只有一条：**这份内容过期多久用户能接受**。入口 HTML 过期会直接导致版本错乱，所以必须网络优先。
- 缓存优先必须配合「文件名带内容哈希」，否则资源更新后用户永远拿到旧文件。
- SWR 的「立刻返回缓存」意味着本次展示的仍是旧内容，更新只对下一次访问生效，界面需要时可用事件通知刷新。

### 1.4 网络状态检测

```js
console.log('当前是否在线：', navigator.onLine);

window.addEventListener('online', () => console.log('网络恢复'));
window.addEventListener('offline', () => console.log('网络断开'));
```

需要强调：`navigator.onLine` 只能反映“网卡是否连接”，**不能证明真的能访问到服务器**（连上 Wi-Fi 但没外网时它仍然是 `true`）。可靠的做法是发一个真实的探测请求（HEAD 心跳），以它的成败为准。

### 1.5 渐进式 Web 应用（PWA）

离线能力的完整形态通常被称为 PWA，它由三块拼成：

- **Service Worker**：离线与缓存；
- **Web App Manifest**（`manifest.json`）：应用名称、图标、启动方式、主题色，让网页可以“添加到主屏幕”并以独立窗口运行；
- **HTTPS**：安全基础。

```html
<link rel="manifest" href="/manifest.json">
<meta name="theme-color" content="#2a7">
```

```json
{
  "name": "示例应用",
  "short_name": "示例",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#2a7",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

## 二、客户端存储总览

浏览器提供多种存储机制，选错了会带来容量、性能、生命周期上一系列问题。

| 机制 | 容量（大致） | 生命周期 | 同步/异步 | 存什么 | 是否随请求发送 |
| --- | --- | --- | --- | --- | --- |
| Cookie | 每条约 4KB，域名下数量有限 | 可设过期时间 | 同步 | 短字符串 | 是（自动附带） |
| localStorage | 每源约 5MB（因浏览器而异） | 手动清除前一直存在 | 同步 | 字符串 | 否 |
| sessionStorage | 同上 | 标签页关闭即清除 | 同步 | 字符串 | 否 |
| IndexedDB | 远大于前两者，受磁盘与配额限制 | 手动清除前一直存在 | 异步 | 结构化对象 | 否 |
| Cache Storage | 与源配额相关 | 手动清除前一直存在 | 异步 | 请求/响应对 | 否 |
| Web SQL | — | — | — | — | **已废弃，不要使用** |

> 容量数值随浏览器与版本变化，具体上限以实际环境为准。实际可用空间还受“源配额”和用户磁盘状况影响，可用 `navigator.storage.estimate()` 粗略查询。

```text
客户端存储的「形态」对照（按存什么 / 怎么存）

Cookie          : name=value; max-age=...; path=/; SameSite=Lax
                  └─ 一条约 4KB 的字符串，且每次请求自动附带
                  └─ 真正职责 = 会话标识，不是前端存储

localStorage    : "settings" -> '{"fontSize":16,"dark":true}'
                  └─ 纯字符串，值要自己 JSON.stringify / parse
                  └─ 同步阻塞主线程；跨标签页共享；长期存在

sessionStorage  : "filter" -> '{"keyword":"笔记","page":3}'
                  └─ 接口同上，但每个标签页一份，关闭即弃

IndexedDB       : notes(objectStore)
                    ├─ key=1  { title, content, updatedAt }
                    ├─ key=2  { ... }
                    └─ index: by_updated ──> 可范围/游标查询
                  └─ 异步、事务、可存结构化对象，容量最大

Cache Storage   : Request('/static/app.js') ──> Response(200, body)
                  └─ 存的是「请求/响应对」，为 SW 而生
```

图解说明：

- 形态决定了能力边界：Cookie 和 localStorage 只能存字符串，IndexedDB 存的是对象，Cache Storage 存的是请求/响应对。
- 「是否随请求自动发送」是 Cookie 与其他几种最本质的差别，也是它不适合放大数据的原因。
- 容量阶梯大致是 Cookie（KB 级）< localStorage（MB 级）< IndexedDB / Cache Storage（受源配额与磁盘限制），跨了量级就该换方案。

```mermaid
flowchart TD
    A[要存一份数据] --> B{需要服务器读到吗?}
    B -->|是, 会话/鉴权| C[Cookie<br/>HttpOnly + Secure + SameSite]
    B -->|否| D{数据结构化吗?}
    D -->|纯字符串 / 小配置| E{需要跨标签页吗?}
    E -->|需要, 且要长期保留| F[localStorage]
    E -->|不需要, 关闭即弃| G[sessionStorage]
    D -->|对象 / 列表 / 需要按条件查询| H[IndexedDB]
    A2[要缓存的是 HTTP 资源吗?] --> I[Cache Storage + Service Worker]
    H --> J{数据量会超过几 MB 吗?}
    J -->|会| K[必须 IndexedDB<br/>localStorage 会卡顿/超配额]
```

图解说明：

- 决策树的第一个岔口是「服务器要不要读到」，这直接排除掉把 Cookie 当存储用的想法。
- 第二个岔口是「是不是结构化数据」，只要需要按条件查询、排序、分页，就只能上 IndexedDB。
- 最后一个岔口是数据量：超过几百 KB 的同步读写就会明显卡顿，此时不是「能不能存」的问题，而是「该不该用 localStorage」的问题。

### 2.1 Cookie

Cookie 是最早的客户端存储，主要用途是**会话标识**——服务器靠它认出“这是同一个用户”。

```js
// 写入（值必须做 URL 编码）
document.cookie = 'theme=dark; max-age=2592000; path=/; SameSite=Lax; Secure';

// 读取：返回一个长字符串，需要自己解析
console.log(document.cookie); // 例如 "theme=dark; lang=zh-CN"

function getCookie(name) {
  const target = encodeURIComponent(name) + '=';
  const parts = document.cookie ? document.cookie.split('; ') : [];
  for (const part of parts) {
    if (part.startsWith(target)) {
      return decodeURIComponent(part.slice(target.length));
    }
  }
  return null;
}
console.log(getCookie('theme')); // 输出 "dark"
```

属性要点：

- `expires`（绝对时间）/ `Max-Age`（相对秒数）控制过期；不设则为会话 Cookie，浏览器关闭即失效；
- `path`、`domain` 控制作用域；
- `Secure`：只在 HTTPS 传输；
- `HttpOnly`：脚本不可读，只能由服务器设置，能显著降低 XSS 窃取 Cookie 的风险；
- `SameSite=Strict|Lax|None`：限制第三方上下文是否携带 Cookie，是防御 CSRF 的主要手段。

**注意：现代开发中不应把 Cookie 当作“前端存储”大量使用**——容量小、每次请求都要附带、明文可见。Cookie 应当只承担“会话标识”职责，其余数据放到 localStorage 或 IndexedDB。

### 2.2 localStorage

`localStorage` 以“源（协议 + 域名 + 端口）”为隔离单位，跨标签页、跨会话持久保存。

```js
// 存：值会被强制转成字符串
localStorage.setItem('nickname', '小明');
localStorage.setItem('settings', JSON.stringify({ fontSize: 16, dark: true }));

// 取
const nickname = localStorage.getItem('nickname');           // "小明"
const settings = JSON.parse(localStorage.getItem('settings')); // { fontSize: 16, dark: true }
console.log(settings.fontSize);  // 输出 16

// 删
localStorage.removeItem('nickname');
localStorage.clear();            // 清空当前源下全部键

console.log(localStorage.length);           // 剩余条目数
console.log(localStorage.key(0));           // 第 0 个键名
```

要点：

- **只存字符串**。存对象必须 `JSON.stringify`，取的时候 `JSON.parse`；存数组同理。
- **同步阻塞**：读写是同步的，主线程要等它完成。数据量大（几百 KB 以上）或读写频繁时会卡顿，别把大数据或高频写入放进 localStorage。
- **访问可能抛异常**：隐私模式、存储被禁用、配额超限时会抛 `QuotaExceededError` 或 `SecurityError`，因此读写都应包在 `try-catch` 里。
- **跨标签页同步**：其他标签页修改 localStorage 时，当前页面会收到 `storage` 事件。

```js
window.addEventListener('storage', (event) => {
  // 注意：storage 事件只在“其他”标签页触发，当前页面的写入不会触发
  console.log('键：', event.key);
  console.log('旧值：', event.oldValue);
  console.log('新值：', event.newValue);
  console.log('来源：', event.url);
});
```

### 2.3 sessionStorage

接口与 localStorage 完全相同，区别只有两点：

- 生命周期：**标签页（或窗口）关闭即清除**；
- 作用域：每个标签页独立，**不跨标签页共享**。

典型用途：多步骤表单的临时数据、列表页的滚动位置与筛选条件（刷新不丢、关闭即弃）。

```js
// 记住列表页状态，刷新后恢复
sessionStorage.setItem('filter', JSON.stringify({ keyword: '笔记', page: 3 }));
const filter = JSON.parse(sessionStorage.getItem('filter') || '{}');
console.log(filter.page); // 输出 3
```

### 2.4 IndexedDB

当数据量变大、或者需要按条件查询时，localStorage 就力不从心了。IndexedDB 是浏览器内置的**异步、事务型、面向对象**数据库，支持索引、游标和范围查询，是离线应用的主力数据存储。

核心概念：

- **数据库（database）**：一个源下可以有多个，版本号递增；
- **对象仓库（object store）**：类似表；
- **索引（index）**：用于按某个字段快速查找；
- **事务（transaction）**：一组读写要么都成功要么都回滚；
- **键（key）**：每条记录的唯一标识。

使用方式（基于原生回调 API 的通用写法，不同浏览器可能存在细节差异）：

```js
const DB_NAME = 'notes-db';
const DB_VERSION = 1;
const STORE = 'notes';

// 1) 打开数据库（版本号升级时触发 onupgradeneeded）
const request = indexedDB.open(DB_NAME, DB_VERSION);

request.onupgradeneeded = (event) => {
  const db = event.target.result;
  if (!db.objectStoreNames.contains(STORE)) {
    const store = db.createObjectStore(STORE, { keyPath: 'id', autoIncrement: true });
    store.createIndex('by_updated', 'updatedAt', { unique: false }); // 按更新时间建索引
  }
};

request.onsuccess = (event) => {
  const db = event.target.result;

  // 2) 写入：必须在事务里进行
  const tx = db.transaction(STORE, 'readwrite');
  const store = tx.objectStore(STORE);
  store.add({ title: '离线笔记', content: '断网也能写', updatedAt: Date.now() });

  tx.oncomplete = () => console.log('写入成功');
  tx.onerror = () => console.error('写入失败：', tx.error);

  // 3) 查询：按索引范围读取
  const readTx = db.transaction(STORE, 'readonly');
  const idx = readTx.objectStore(STORE).index('by_updated');
  const range = IDBKeyRange.lowerBound(0);
  const all = idx.getAll(range); // 取全部（数量大时应使用游标）
  all.onsuccess = () => console.log('查询结果：', all.result);
};

request.onerror = () => console.error('打开数据库失败：', request.error);
```

工程建议：原生 IndexedDB API 回调嵌套较深，实际项目通常会封装一层 Promise 风格的轻量封装库，减少样板代码；自己封装时注意**事务不能跨异步回调边界**（在事务里 `await` 一个非 IDB 的异步操作会导致事务自动提交）。

### 2.5 Cache Storage

Cache Storage 原本是给 Service Worker 用的，但页面脚本也能直接访问 `caches`（同样要求安全上下文）：

```js
// 预缓存一组资源
caches.open('static-v1').then((cache) => cache.addAll([
  '/static/app.js', '/static/app.css', '/static/logo.png'
]));

// 手动写入一个自定义响应
caches.open('static-v1').then(async (cache) => {
  const res = new Response('hello', { headers: { 'Content-Type': 'text/plain' } });
  await cache.put('/greeting', res);
});

// 查询并读取
caches.match('/greeting').then(async (res) => {
  console.log(res ? await res.text() : '未命中'); // 输出 "hello"
});

// 删除整个缓存
caches.delete('static-v1');
```

它的特点是**以请求/响应对为单位**存储，天然适合缓存静态资源和接口返回。

## 三、典型综合示例：带离线兜底的笔记应用

下面把前面的知识串起来：资源走 Service Worker 缓存，数据存 IndexedDB，状态用 localStorage 记录上次同步时间。

```js
// sw.js —— 网络优先，断网回退缓存，保证页面始终能打开
const CACHE = 'notes-shell-v1';
const SHELL = ['/', '/index.html', '/static/app.js', '/static/app.css'];

self.addEventListener('install', (e) => {
  e.waitUntil(caches.open(CACHE).then((c) => c.addAll(SHELL)));
});

self.addEventListener('fetch', (e) => {
  if (e.request.method !== 'GET') return;
  e.respondWith(
    fetch(e.request)
      .then((res) => {
        const copy = res.clone();
        caches.open(CACHE).then((c) => c.put(e.request, copy)); // 后台更新缓存
        return res;
      })
      .catch(() => caches.match(e.request))  // 断网：用缓存顶上
  );
});
```

```js
// app.js —— 数据层：写入本地 + 记录同步时间
function saveNote(title, content) {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open('notes-db', 1);
    req.onupgradeneeded = (e) => {
      const db = e.target.result;
      if (!db.objectStoreNames.contains('notes')) {
        db.createObjectStore('notes', { keyPath: 'id', autoIncrement: true });
      }
    };
    req.onsuccess = (e) => {
      const db = e.target.result;
      const tx = db.transaction('notes', 'readwrite');
      tx.objectStore('notes').add({ title, content, updatedAt: Date.now() });
      tx.oncomplete = () => {
        try {
          localStorage.setItem('lastSavedAt', String(Date.now())); // 记录时间
        } catch (err) {
          console.warn('localStorage 不可用：', err);
        }
        resolve();
      };
      tx.onerror = () => reject(tx.error);
    };
    req.onerror = () => reject(req.error);
  });
}

// 界面层：离线时给出明确提示，而不是默默失败
function updateStatus() {
  const el = document.getElementById('status');
  if (navigator.onLine) {
    el.textContent = '在线，数据已保存到本地';
  } else {
    el.textContent = '当前离线，内容会保存在本机，恢复网络后再同步';
  }
}
window.addEventListener('online', updateStatus);
window.addEventListener('offline', updateStatus);
updateStatus();
```

## 四、配额、持久化与数据同步

### 4.1 配额与存储持久化

浏览器对每个源的存储总量设有限额，但这个限额不是固定值，它取决于设备剩余磁盘空间、浏览器自身策略以及站点在用户处的“受欢迎程度”。因此工程上不能假设“总能存下”，而要做两件事：

- **主动查询用量**。通过 `navigator.storage.estimate()` 拿到当前已用与大致上限，在接近上限时提示用户清理或触发服务端同步；
- **申请持久化**。默认情况下，浏览器在磁盘紧张时会按策略清理长时间不访问的站点数据（这种清理是按源进行的，且不会区分哪个数据更重要）。调用 `navigator.storage.persist()` 可以申请把当前源的存储标记为持久化，获批后数据一般不会被自动清除。注意这只是“申请”，是否批准由浏览器决定（通常与站点是否被用户安装为应用、是否有通知权限等信号有关），具体行为以具体浏览器版本为准。

### 4.2 离线写入与数据同步

离线应用真正的难点不在“存下来”，而在“恢复网络后怎么把数据正确地送回去”。常见做法是**离线操作队列**：

1. 用户在断网状态下的每一次写操作，都先落盘到本地数据库，同时写入一条“待同步”记录（包含操作类型、实体标识、负载、时间戳、幂等标识）；
2. 界面直接基于本地数据渲染，用户看到的是“操作已保存到本机”，而不是“提交失败”；
3. 监听 `online` 事件或定时轮询，队列非空时按顺序提交到服务端；
4. 提交成功则从队列移除；失败则保留并按退避策略重试（指数退避 + 抖动，避免服务端恢复瞬间被重试风暴打垮）。

```mermaid
sequenceDiagram
    participant U as 用户
    participant UI as 界面层
    participant DB as IndexedDB
    participant Q as 待同步队列
    participant S as 服务端
    Note over U,S: 断网阶段
    U->>UI: 新增/修改一条笔记
    UI->>DB: 写入本地记录
    UI->>Q: 追加待同步操作(带幂等标识)
    UI-->>U: 提示「已保存到本机」
    Note over U,S: 网络恢复
    Q->>S: 按序提交第 1 条(幂等标识)
    S-->>Q: 200 OK
    Q->>Q: 从队列移除
    Q->>S: 提交第 2 条
    S-->>Q: 超时 / 500
    Q->>Q: 保留, 指数退避 + 抖动
    Q->>S: 重试第 2 条(同一幂等标识)
    S-->>Q: 200 OK
    Q->>Q: 队列清空
    UI-->>U: 提示「已同步」
```

图解说明：

- 断网阶段的关键是**先落盘再反馈**：只有写进本地库并入队成功，界面才可以告诉用户「保存成功」。
- 恢复网络后是「队列驱动」而不是「界面驱动」，顺序提交保证服务端看到的操作次序与用户实际操作的次序一致。
- 失败重试必须复用同一个幂等标识，否则「请求发出去了但没收到响应」这种情况会被服务端当成两次真实操作。
- 退避 + 抖动不是可选项：大量客户端同时恢复网络时，不加抖动会形成同步风暴把服务端打垮。

```text
离线队列的几种典型状态（一条记录的生命周期）

[新建] ──写入本地──> [本地已存, 待同步]
                          │
                          │ 联网后提交
                          ▼
                 ┌────────┴────────┐
                 │                 │
              成功 200          失败/超时
                 │                 │
                 ▼                 ▼
          [已同步, 出队]     [保留在队列, 待重试]
                                   │
                                   │ 退避后重试(同一幂等标识)
                                   └──────> 回到提交

冲突时: 服务端返回最新数据 ──> [待用户合并] ──> 用户选择后重新入队
```

图解说明：

- 队列中每条记录的状态必须是显式的，不能靠「有没有在队列里」隐式判断，否则重复提交与丢失都很难排查。
- 「待用户合并」是一个独立状态：冲突不一定要自动解决，涉及用户数据的冲突多数时候需要用户拍板。
- 队列设计得越清晰，恢复网络后的行为就越可预测——这正是离线应用最难的部分，而不是存下来本身。

冲突处理是这条链路上最需要提前设计的地方，常用策略有三种：

- **服务端权威（last-write-wins by server）**：服务端以到达顺序为准，简单但可能丢用户数据；
- **基于版本号的乐观并发控制**：每条记录带版本号或更新时间戳，提交时校验，冲突则拒绝并把服务端最新数据返回给客户端，由界面提示用户合并或重新提交；
- **操作日志合并**：客户端提交的是操作序列而非最终状态，服务端按序重放，适合协同编辑类场景，复杂度最高。

无论采用哪种策略，都必须给每个请求带上**幂等标识**，这样网络超时导致的重复提交才不会被服务端当成两次真实操作。这条约束在弱网环境下尤其重要，因为“请求发出去了但没收到响应”恰恰是离线恢复阶段最常见的情况。

### 4.3 用户数据是“缓存”还是“真相”

设计上要明确一条界线：**服务端是数据的唯一真相，本地存储只是缓存与离线暂存区**。凡是只存在于本地的数据（未同步的草稿、队列中的操作），都必须有明确的丢失风险提示与恢复手段；凡是重要数据，都应当在联网时完成同步。客户端存储随时可能被用户清理、被浏览器回收、在换设备后彻底消失，不能把它当作备份。

## 五、常见问题与注意事项

1. **Service Worker 不生效**。先检查是不是 HTTPS（`localhost` 除外）；再检查脚本路径与作用域（`/sw.js` 默认只能控制 `/` 及其子路径）；还要注意浏览器不支持、隐私模式下受限。
2. **改了代码用户拿不到新版本**。这是离线应用最经典的问题。做法：静态资源用带内容哈希的文件名；HTML 用网络优先策略；每次发布都改 `CACHE_NAME` 并在 `activate` 中清理旧缓存；必要时提示用户“检测到新版本，请刷新”。
3. **缓存了错误响应**。`cache.put` 前务必检查 `response.status === 200`，否则 404、500 会被长期缓存下来。
4. **`navigator.onLine` 不可靠**。它只反映网卡状态，不代表能访问服务器；需要准确判断时应发探测请求。
5. **localStorage 存对象**。必须 `JSON.stringify` / `JSON.parse`，并且 `JSON.parse` 要防脏数据（`try-catch`）。
6. **localStorage 是同步的**。大数据量或高频读写会阻塞主线程，大数据应改用 IndexedDB。
7. **隐私模式与配额异常**。所有存储读写都应包裹 `try-catch`，并提供降级方案（内存中临时保存 + 提示用户）。
8. **存储按源隔离**。`http://a.com` 与 `https://a.com`、`a.com` 与 `www.a.com` 互相看不到对方的数据；本地开发时 `localhost:3000` 与 `localhost:8080` 也是不同的源。
9. **用户可能清除数据**。客户端存储不是备份，用户清理浏览器数据、卸载 PWA、长时间不访问都可能导致数据被删。重要数据必须同步到服务端，本地只做缓存与离线暂存。
10. **安全性**。存储在 localStorage / IndexedDB 里的数据对同源脚本完全可读，XSS 一旦发生，攻击者就能读走它们。敏感信息（令牌、身份证号）不要放前端存储；Cookie 应加 `HttpOnly`。
11. **不要用 Web SQL**。它已废弃，且并非所有浏览器都支持。
12. **不要用 AppCache**。同样已废弃，新项目用 Service Worker。

## 六、小结

离线 Web 应用的两根支柱是**资源缓存**与**数据持久化**：

- 资源侧：早期靠 `<html manifest>` 的 AppCache（已废弃），今天用 **Service Worker + Cache Storage**，配合缓存优先、网络优先、先缓存后更新等策略；
- 数据侧：**Cookie**（会话标识，随请求发送）、**localStorage**（跨会话、同步、字符串）、**sessionStorage**（标签页级、同步）、**IndexedDB**（异步、事务、结构化、大容量）、**Cache Storage**（请求/响应对）；
- 运行环境约束：Service Worker 与 Cache Storage 需要安全上下文；存储按源隔离；容量与是否可用因浏览器与版本而异，应以具体版本为准并做异常兜底。

工程上最重要的三条经验：**缓存要能失效**（版本化 + 清理旧缓存）、**存储要能兜底**（try-catch + 降级）、**本地数据要能同步**（本地只是缓存，服务端才是真相）。做到这三点，“只要有电就能用”才真正成立。

## 相关笔记

- [javascript-ajax 与 comet](javascript-ajax-and-comet.md)
- [javascript-bom](javascript-bom.md)
- [javascript-dom 扩展](javascript-dom-extensions.md)
- [javascript-dom](javascript-dom.md)
- [javascript-dom2 和 dom3](javascript-dom2-and-dom3.md)
