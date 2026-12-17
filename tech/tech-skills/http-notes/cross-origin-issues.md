---
title: 跨域问题
notebook: 专业技能
section: Http
source: OneNote 本地全文索引导出
---

# 跨域问题

> **一句话**：跨域不是「请求发不出去」，而是**浏览器主动拦下了响应**——同源策略是浏览器给页面套的沙箱，解法要么让服务端点头（CORS 响应头），要么让请求根本不出浏览器（代理 / JSONP）。

跨域问题

https://blog.csdn.net/wonking666/article/details/79159180

## 背景

最近公司组织了一场网络攻防演练，CSRF（跨站请求伪造攻击），XSS（跨站脚本攻击），SQL注入，cookie拦截修改，各种高大上的名词。最近专注于后台业务，前端知识都变得很模糊，在页面的提示下算是踉踉跄跄做完了。但做完还是一脸懵逼，为什么会存在这些漏洞？这些漏洞的根源在哪里？应对策略是什么？我想把他们全整个明白，特别是CSRF这东西，真的是神奇，就搜了几篇博客，看完又做亲自实验了一下，发现很多博客里并没有提到一个隐藏的比较深的坑，故记录下来供各位兄弟参考。

为什么说专注于后台会导致我对这些东西不甚理解？因为我仔细捋了一下，除了SQL注入是后台直接采用前端参数拼接SQL导致的，其实大部分漏洞都是前端和浏览器导致的。

PS: 其实在我的知识体系里，我是把后台直接与前端打交道的web应用也归为前端应用的。现在大部分网站都是采用前后端分离的架构，也就是所谓的微服务架构(这里不做扩展，有兴趣可以自己研究一下)。我现在手上的项目是分为前，中，后台（严格来说，我所在的部门是一个中台部门，我们只负责对外提供服务接口，从整个公司的层面来看，我所说的前，中，后台整个是一个中台项目）。前台都是一些controller负责分发http请求，中台服务层专注于业务逻辑的实现，一般使用分布式服务框架dubbo，Spring cloud等提供给前端调用。在这样的架构中，前台的controller中的一个个方法就称为一个个微服务。

这样的架构会带来什么问题？

1. 后台的服务接口域名可能和前端H5域名是完全不同的两个域名，那么在H5中访问中台服务接口就会出现跨域问题。

原谅我能想到的问题就这一个(逃~~)。真的是因为，微服务架构带来的利是远远大于弊的，高伸缩性，高可扩展性，高容错性等等等等不是这一篇文章能讲清楚的。

## 网络域和浏览器同源策略

广义上的域大概是单指一个网站域名，但在专业领域，我们把它叫源，所谓同源是指：

1.协议相同

2.域名相同

3.端口相同

三者同时成立才能叫同源。浏览器的同源策略从它诞生的那一刻就出现了，具体是指：

从域名A下的一个页面（一般是通过ajax请求）获取域名B下的一个资源，是不被浏览器允许的。

这句话需要注意四点：

1. A和B不同源

2. 同源策略是浏览器做的限制

3. 必须得是H5页面中发出的请求，因为是浏览器做的限制，这点也很好理解了，页面是在浏览器中显示，它发出的请求自然是要通过浏览器代为执行的，所以只要你的请求经过了浏览器这一关，是很容易通过浏览器做手脚的。

PS: 所以一开始我想，如果能开发出一个独立的网络请求工具(自己封装和解析http协议)，通过脚本直接调用发送网络请求而不经过浏览器，是不是就可以绕过这个限制？但是转念一想，脚本本身就是要通过浏览器来解释执行的啊喂！！！但是又一转念，脚本本身通过浏览器解释执行跟能不能通过脚本调用自己的网络请求工具有矛盾吗？浏览器又不知道我要调用的工具是要发送请求的，除非他能像wireshark那样神通广大拦截所有请求(不过也有它拦截不到的报文，猜猜是发给谁的报文~~)，但是这样做是很不讲道理的。哎，越想越多停不下来了，还是打住吧，我又不懂浏览器编程，鬼知道它还会有什么别的稀奇古怪的限制

4. 不被允许的意思是，浏览器还是会发出这个请求，但是它会拦截响应内容，如果发现响应header中"Access-Control-Allow-Origin"设置的允许访问的源没有包含当前源，则拒绝将数据返回给当前源。（这就是很多博客中没有提到的一个坑）

另：页面中的一些标签是不做同源限制的，比如<img> <script> <style>等标签，这些标签里的src地址可以与当前页不同源

### 同源判定：逐项比对

```text
当前页面源:  http://boy.com:80/index.html

候选 URL                                  协议   域名    端口   同源?
─────────────────────────────────────────────────────────────
http://boy.com/index.html                  ✔     ✔      ✔      是
https://boy.com/index.html                 ✘     ✔      ✔      否（协议不同）
http://girl.com/index.html                 ✔     ✘      ✔      否（域名不同）
http://boy.com:8080/index.html             ✔     ✔      ✘      否（端口不同）
http://www.boy.com/index.html              ✔     ✘      ✔      否（子域也算不同域名）
http://boy.com./index.html                 ✔     ✘      ✔      否（末尾根点也是另一个主机名）

注意：路径、查询串、锚点完全不参与同源判定。
     http://boy.com/a 与 http://boy.com/b 永远同源。
```

图解说明：

- 同源只看「协议 + 域名 + 端口」这三项，**路径和参数一个字节都不算**，所以同一个站点的不同页面天然同源。
- `http://boy.com` 和 `https://boy.com` 虽然只差一个字母，却是两个源——把 HTTP 页面里的 XHR 打到 HTTPS 接口照样跨域。
- 端口这一项最容易忽略：开发时前端跑在 `localhost:8080`、后端跑在 `localhost:7001`，哪怕域名都是 localhost，也是跨域。
- 子域名不共享：`www.boy.com` 与 `api.boy.com` 是两个源，只有显式设置 `document.domain`（老方案）或 CORS 白名单才能打通。

### 同源策略到底在拦什么

```mermaid
flowchart TD
    A[页面 JS 发起 fetch/XHR] --> B[浏览器检查目标源]
    B --> C{与当前页面同源?}
    C -->|是| D[直接放行<br/>读响应内容]
    C -->|否| E{是否"简单请求"?}
    E -->|是| F[直接发出请求]
    E -->|否| G[先发 OPTIONS 预检请求]
    G --> H{预检响应头是否放行?}
    H -->|否| I[预检失败<br/>真实请求根本不发]
    H -->|是| F
    F --> J[服务端处理并返回响应]
    J --> K{响应头有<br/>Access-Control-Allow-Origin<br/>且包含当前源?}
    K -->|是| L[浏览器把数据交给 JS]
    K -->|否| M[浏览器拦截响应体<br/>JS 只能拿到 status=0]
```

图解说明：

- 这张图最关键的一点：**请求是发出去了的**。服务端日志里能看到这条请求，数据库甚至已经被改写——只是浏览器不让 JS 读到结果。
- 预检（OPTIONS）失败时连真实请求都不会发，所以 Network 面板里往往只看得到一条 OPTIONS，这是「后端明明没报错、前端就是没数据」的常见原因。
- 判断是否放行只看响应头里的 `Access-Control-Allow-Origin`（以及带凭据时的 `Access-Control-Allow-Credentials`），与响应体内容、状态码无关。
- 被拦截时 JS 拿到的是 `status === 0` 的错误，控制台报 `No 'Access-Control-Allow-Origin' header is present`，而不是 HTTP 4xx/5xx。

### 简单请求 vs 预检请求

```text
┌──────────────────────────────┬──────────────────────────────────┐
│ 简单请求（不触发预检）        │ 预检请求（先发 OPTIONS）          │
├──────────────────────────────┼──────────────────────────────────┤
│ 方法: GET / HEAD / POST      │ 方法: PUT / DELETE / PATCH 等     │
│                              │                                  │
│ Content-Type 仅限三种:        │ 任意 Content-Type                │
│   application/x-www-form-    │ （如 application/json）          │
│     urlencoded               │                                  │
│   multipart/form-data        │                                  │
│   text/plain                 │                                  │
│                              │                                  │
│ 无自定义请求头               │ 带自定义头（Authorization、      │
│ （只有 CORS 安全名单里的头）  │ X-Requested-With、X-CSRF-Token） │
└──────────────────────────────┴──────────────────────────────────┘

预检请求长这样：
  OPTIONS /api/order/create HTTP/1.1
  Origin: http://boy.com
  Access-Control-Request-Method: POST
  Access-Control-Request-Headers: content-type, authorization

预检响应必须包含：
  Access-Control-Allow-Origin: http://boy.com
  Access-Control-Allow-Methods: POST, GET, OPTIONS
  Access-Control-Allow-Headers: content-type, authorization
  Access-Control-Max-Age: 86400        ← 缓存预检结果，减少往返
```

图解说明：

- 「简单请求」是历史兼容概念：只要方法、Content-Type、请求头都落在安全名单里，浏览器就按老规矩直接发，避免给所有跨域请求都加一次往返。
- 前后端分离最常用的 `application/json` **不在简单名单里**，所以带 JSON 体的 POST 一定会先发一次 OPTIONS——这是新手最常踩的坑。
- 只要加了自定义头（哪怕是 `X-Requested-With: XMLHttpRequest`）就会升级成预检请求。
- `Access-Control-Max-Age` 可以让浏览器缓存预检结果一段时间，期间同一条请求不再重复 OPTIONS，是最省事的性能优化。

### 一次带预检的完整时序

```mermaid
sequenceDiagram
    participant P as 页面 http://boy.com
    participant B as 浏览器
    participant S as 服务端 http://girl.com
    P->>B: fetch('/api/order', {method:'PUT',<br/>headers:{'Authorization':'Bearer x'}})
    Note over B: 发现跨域 + 非简单请求
    B->>S: OPTIONS /api/order<br/>Origin: http://boy.com<br/>Access-Control-Request-Method: PUT
    S-->>B: 200 OK<br/>Access-Control-Allow-Origin: http://boy.com<br/>Access-Control-Allow-Methods: PUT<br/>Access-Control-Allow-Headers: authorization
    Note over B: 预检通过，发真实请求
    B->>S: PUT /api/order<br/>Origin: http://boy.com<br/>Authorization: Bearer x
    S-->>B: 200 OK + JSON<br/>Access-Control-Allow-Origin: http://boy.com
    B-->>P: 200, JS 读到 JSON
```

图解说明：

- 整条链路有**两次**网络往返：一次 OPTIONS 探路，一次真实请求。预检失败时第二次根本不会发生。
- 浏览器自动加的 `Origin` 头由浏览器自己维护，**JS 无法伪造**，这也是为什么 CORS 是服务端说了算而不是前端说了算。
- 注意最后一条响应也必须带 `Access-Control-Allow-Origin`：预检通过 ≠ 真实响应通过，两者都要检查。
- 如果服务端对 OPTIONS 请求本身返回 404 或 405（很多框架默认如此），预检就会失败，需要单独给 OPTIONS 放行。

## 绕过同源策略的四种方案

根据以上分析，我们可以得出，H5页面绕过同源策略有如下几种办法：

1. 服务器端做手脚，在响应头header中添加"Access-Control-Allow-Origin"，指定允许访问的源。（强烈推荐）

2. 利用浏览器对<script>的法外开恩，通过把不同源的请求伪装成一个脚本请求，服务器端返回数据后，脚本会自动回调，这就是所谓的JSONP跨域。（个人不太喜欢这种，但它可能是最流行的一种方式，因为它被绝大部分浏览器支持）这种方式的缺点很明显，只适用GET方式请求。

3. document.domain。不过这种只能适用于不同源页面的访问，像微服务架构这种，服务接口是独立的，所以你没法在页面上设置document.domain。

4. 服务器代理。分为正向代理和反向代理

正向代理：与你页面同源的服务器代你向不同源的服务器去请求数据然后转发给你，前端是向同源的服务器请求，这样就不会受同源策略的限制。

反向代理：反向代理是使用ngix地址映射。具体做法是，将你要请求的不同源的服务接口映射到同源的一个地址，然后你是向这个同源的地址请求数据。举个梨子：

源A上的一个页面：http://boy.com/index

源B上的一个资源：http://girl.com/accept

源A上的这个页面要请求源B上的这个资源，直接请求肯定是不行的，所以我们在源A的服务器上虚拟出这样一个服务地址，假装我们提供这样一个服务，http://boy.com/expresslove，

但是其实我们偷偷的把这个地址映射到 http://girl.com/accept上面去了

这时候，源A的页面是请求 http://boy.com/expresslove 这个服务，源A服务器实际是向 http://girl.com/accept 接口请求，然后把数据返回给前端。

这么一看，其实正向代理和反向代理不特么是一回事吗，都是让同源的服务器代为请求。搞不懂有些人非要变着花样的造名词，哎，世界好复杂~~

我能想到的浏览器跨域的方案大概就是这么多了。

### 四种方案对比

| 方案 | 改动位置 | 支持方法 | 是否需要服务端配合 | 现状 |
| --- | --- | --- | --- | --- |
| CORS 响应头 | 服务端 | 全部 | 是（必须） | 官方标准方案，强烈推荐 |
| JSONP | 前端 + 服务端 | 仅 GET | 是（要返回 JS 回调） | 老方案，已被 CORS 取代 |
| `document.domain` | 前端页面 | 全部 | 需双方页面都设置 | 仅限同父域的两页面，且已被废弃 |
| 服务器代理 | 网关 / Nginx | 全部 | 否（对后端透明） | 生产环境最常用 |

图解说明（读表要点）：

- 只有 CORS 是**协议层原生支持**的方案，其余三种都是「绕」：JSONP 借 `<script>` 不受同源限制的漏洞，代理把跨域问题转移到服务端，`document.domain` 直接放宽同源判定。
- 代理方案最大的好处是对后端零改动——后端甚至不知道自己在被跨域调用，所以网关层的反向代理往往是「最快能上线」的方案。
- JSONP 只能 GET 且响应体是可执行 JS，服务端被拖成「任意 JS 执行器」，安全风险高，新项目不要再用。
- `document.domain` 需要两个页面互相设置，现代浏览器已将其标记为废弃，不应作为新方案。

### 方案一：CORS 响应头怎么配

```text
最宽松（仅开发/公开数据）:
  Access-Control-Allow-Origin: *
  注意：带 Cookie 时不能用 *，必须写具体源

带凭据（Cookie / Authorization）:
  Access-Control-Allow-Origin: http://boy.com     ← 必须精确，不能是 *
  Access-Control-Allow-Credentials: true
  前端: fetch(url, { credentials: 'include' })    ← 默认是 same-origin，不会带跨域 Cookie

白名单（生产推荐）:
  1. 读请求头 Origin
  2. 判断是否在白名单里
  3. 在则回写 Access-Control-Allow-Origin: <该 Origin> + Vary: Origin
     （Vary: Origin 告诉缓存「响应随 Origin 变化」，否则 CDN 会把 A 站的授权响应串给 B 站）
```

```java
// Spring 全局配置示意（Spring 5.3+ 的 CorsConfigurationSource）
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration cfg = new CorsConfiguration();
    cfg.setAllowedOrigins(Arrays.asList("http://boy.com"));   // 精确白名单
    cfg.setAllowedMethods(Arrays.asList("GET","POST","PUT","DELETE","OPTIONS"));
    cfg.setAllowedHeaders(Arrays.asList("Content-Type","Authorization","X-CSRF-Token"));
    cfg.setAllowCredentials(true);
    cfg.setMaxAge(86400L);                                    // 预检缓存一天
    UrlBasedCorsConfigurationSource src = new UrlBasedCorsConfigurationSource();
    src.registerCorsConfiguration("/**", cfg);
    return src;
}
```

图解说明：

- 最常见的错误是「写了 `*` 又开了 `Allow-Credentials: true`」——浏览器会直接拒绝，这是规范里明确禁止的组合。
- 忘记 `Vary: Origin` 是隐蔽的生产事故：中间缓存/CDN 会按 URL 缓存响应，导致某个源拿到给另一个源签发的授权头。
- `setAllowedHeaders` 要覆盖前端实际发的所有自定义头，漏一个就预检失败，而且报错信息往往只说「header not allowed」，不会告诉你差哪个。
- 用 `allowedOriginPatterns` 可以写通配（比如 `http://*.boy.com`），但要清楚它的匹配语义与精确白名单不同。

### 方案四：Nginx 反向代理配置

```nginx
# 在 boy.com 的站点配置里，把 /expresslove 映射到 girl.com
server {
    listen 80;
    server_name boy.com;

    location /expresslove {
        proxy_pass         http://girl.com/accept;
        proxy_set_header   Host            girl.com;
        proxy_set_header   X-Real-IP       $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        # 超时按后端实际耗时调，默认 60s 往往不够
        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
    }
}
```

图解说明：

- 前端只请求 `http://boy.com/expresslove`，浏览器视角下这是**同源请求**，根本不触发 CORS 检查。
- `proxy_set_header Host girl.com` 很关键：不改的话后端拿到的是 `boy.com`，可能按 Host 做路由或签发 Cookie 就会出错。
- 转发时透传 `X-Forwarded-For` / `X-Real-IP`，否则后端看到的客户端 IP 全是 Nginx 的。
- 代理的代价是**多一跳、且带宽和连接数算在 boy.com 头上**，大文件或高并发场景要考虑 Nginx 的缓冲区与超时。

### 方案二：JSONP 的原理与局限

```text
1. 前端动态创建 <script src="http://girl.com/accept?callback=handleData">
2. 浏览器发 GET 请求（<script> 不受同源策略限制）
3. 服务端返回:  handleData({"code":0,"msg":"ok"})
4. 浏览器把它当 JS 执行 → 全局函数 handleData 被调用，数据到手

局限：
  ✘ 只能 GET（<script src> 发不了 POST 请求体）
  ✘ 响应必须是可执行 JS，服务端被改造成"任意 JS 执行器"，若被劫持即 XSS
  ✘ 无法判断 HTTP 状态码，失败只能靠 timeout 兜底
  ✘ 需要服务端配合返回指定回调名
  ✘ 无法带自定义头（Authorization 也就用不了）
```

图解说明：

- JSONP 利用的是「`<script>` 标签的 src 可以指向任意域」这条历史遗留规则——它不是标准，是绕路。
- 因为 `<script>` 标签只能发 GET 且没有请求体，所以 JSONP 天然无法承载「创建订单」这类写操作。
- 服务端必须把数据拼进 `回调函数名(...)` 里，如果回调名没做白名单校验，攻击者可以注入任意 JS。
- 现在即使要用类似思路，也应改成 CORS 或后端代理；`fetch` + `mode: 'no-cors'` 只能拿到 opaque 响应（读不到内容），不解决问题。

## 同源策略的实验证明

首先写一个简单的H5页面test.htm

<!DOCTYPE html>

<html>

<head>

<meta charset="UTF-8">

<title>TEST CSRF</title>

<script type="text/javascript" src="http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.min.js"></script>

<script type="text/javascript">

var url="http://localhost:7001/account/login";

$.ajax({

url:url,

type:'POST',

data:'userId=root&password=root',

success:function (data) {

alert(data);

},

error:function (xhr,status,error) {

alert(status);

alert(error);

}

});

</script>

</head>

<body>

</body>

</html>

把这个页面放在tomcat上，启动tomcat，服务端口设为8080，使页面源与请求的资源源不同源。

http://localhost:7001/account/login是我本地的一个Spring cloud项目提供的服务接口。

@PostMapping("/account/login")
@ResponseBody
public ResultModel<String> login(
      HttpServletResponse response,
      HttpServletRequest request,
      @RequestParam String userId,
      @RequestParam String password ){
   //response.setHeader("Access-Control-Allow-Origin","*");
   return this.accountService.login(response, userId, password);
}

首先把response.setHeader("Access-Control-Allow-Origin","*");  注掉

两个应用同时启动，浏览器打开http://localhost:8080/test.htm，结果如下：

浏览器F12，控制台输出如下：

为了证明浏览器确实发出请求了，并且接收到数据了，用fidller抓包来分析一下，抓包结果如下：

请求报文

响应报文

真相大白，浏览器确实发出请求，并且接收到数据了。但是因为响应头没有"Access-Control-Allow-Origin"，所以拒绝把数据返回给前端。

响应头

我们把注释解开，再请求一下，结果如下：

现在响应头多了一行，再看H5前端，成功拿到数据

### 实验拓扑与结论

```mermaid
flowchart LR
    A["浏览器<br/>打开 http://localhost:8080/test.htm"] --> B["Tomcat<br/>localhost:8080<br/>提供静态页面"]
    A --> C["Spring Cloud 服务<br/>localhost:7001<br/>POST /account/login"]
    B -.->|页面源| D[源 = http://localhost:8080]
    C -.->|接口源| E[源 = http://localhost:7001]
    D --> F{端口相同?}
    E --> F
    F -->|否| G[跨域<br/>浏览器拦截响应]
    G -->|注释掉 setHeader| H[控制台报错<br/>xhr.status = 0]
    G -->|解开 setHeader| I[响应头带<br/>Access-Control-Allow-Origin<br/>前端 alert 成功]
```

图解说明：

- 两个应用只差端口（8080 vs 7001），就已经满足「不同源」——这是最容易被人误判为同源的情况。
- 注释掉 `setHeader` 时 Fiddler 抓包能看到完整的请求与响应报文，证明**服务端确实执行了登录逻辑**，只是响应被浏览器丢弃。
- 解开注释后响应头多出 `Access-Control-Allow-Origin`，同一条请求立刻成功，前后唯一变量就是这一个头。
- 这个实验最有价值的地方在于它揭示了跨域是**客户端侧拦截**：服务端日志和数据库状态在两种情况下完全一样。

### 常见报错与排查对照表

| 控制台报错 | 真实原因 | 处理方向 |
| --- | --- | --- |
| `No 'Access-Control-Allow-Origin' header is present` | 响应完全没带 CORS 头 | 服务端加响应头，或改走代理 |
| `The value of the 'Access-Control-Allow-Origin' header is invalid` | 回了 `*` 但请求带了凭据 | 改成精确源 + `Allow-Credentials: true` |
| `Method PUT is not allowed by Access-Control-Allow-Methods` | 预检通过的 methods 列表不含该方法 | 补 `Access-Control-Allow-Methods` |
| `Request header field authorization is not allowed` | `Allow-Headers` 白名单漏了 | 补 `Access-Control-Allow-Headers` |
| `Response to preflight request doesn't pass access control check` | OPTIONS 请求本身返回 404/405 | 给 OPTIONS 单独放行 |
| `xhr.status === 0` 且无任何响应 | 网络断开、DNS 失败或被拦截 | 看 Network 面板里是否有 OPTIONS |
| 后端有日志、前端无数据 | 典型跨域拦截 | 对照本表逐项查响应头 |

图解说明（读表要点）：

- 报错的措辞通常很精确地指出了缺哪个头，先**逐字读报错**再动手，比盲改配置快得多。
- 「后端有日志前端无数据」是判断跨域的黄金信号：请求确实到了服务端，问题一定在响应头或预检环节。
- 前端发 `mode: 'no-cors'` 可以让请求「发出去」，但拿到的是 opaque 响应，读不到任何内容，不能当解决方案用。
- 排查顺序建议：Network 面板看有没有 OPTIONS → 看 OPTIONS 响应头 → 看真实请求响应头 → 再考虑代理。

## 后记

以上，就是一场CSRF安全演练引发的血案。(突然发现全篇跟CSRF似乎只有半毛钱关系，以后有时间再单独写这个吧~~)可见，一个知识点可以引出非常多的关联知识，特别是在计算机这个及其庞大的领域，就看你愿不愿意不求甚解了。

后记： 很久没有写博客了，一直在积累知识点，都说厚积薄发，没有足够的知识积累强行ZB，是害己误人，现在看来，以前写的东西都如狗屎一般。但积累多了，我发现一个更严重的问题，就是光学习，不思考，不总结，会陷入一个永远出不来的死循环。你在不停的学习，却永远都觉得学不完，学不够，惯性会把你一步步拖向深渊。我之前就是这样一种状态，今天写完这篇博客，我觉得是时候改变了。其实这篇博客里面涉及到的很多东西以前都见过，也用过，当时只是纯粹把它们当作一个个独立的问题去解决，没有思考它们内部的原理和联系。这次把这些知识点都串起来了，一下子感觉豁然开朗。忽然想起了考研时候背的马原，事物是普遍联系的，事物是永恒发展的，真乃万年不变的真理啊。所以以后的学习思路应该是，不要孤立的看问题，要善于总结知识之间的联系，在大脑中构建一个庞大的知识网络。

## 相关笔记

- [什么是传输](what-is-transport.md)
- [什么是协议](what-is-protocol.md)
- [什么是超文本](what-is-hypertext.md)
