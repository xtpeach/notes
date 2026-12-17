---
title: 浏览器跨域
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# 浏览器跨域

> **一句话**：跨域是浏览器侧的拦截，Web 服务器能做的是「在响应里点头」（CORS 头）或「替浏览器去取」（反向代理）——本篇从 Tomcat / Nginx 的服务器视角把这两条路走通。

浏览器跨域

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

### 从服务器视角看：请求到了，响应被扣了

```mermaid
sequenceDiagram
    participant P as 页面 http://boy.com
    participant B as 浏览器
    participant T as Tomcat http://girl.com
    P->>B: $.ajax POST /account/login
    Note over B: 目标源 ≠ 页面源<br/>但请求照发
    B->>T: POST /account/login<br/>Origin: http://boy.com
    Note over T: 业务逻辑照常执行<br/>登录状态可能已写入数据库
    T-->>B: 200 OK + JSON<br/>（无 Access-Control-Allow-Origin）
    Note over B: 响应被拦截<br/>JS 只拿到 status=0
    B-->>P: error 回调触发
```

图解说明：

- 站在 Tomcat 视角看，这条请求**完全正常**：进了过滤器、进了 Controller、写进了数据库，日志里是一条普通的 200。
- 差别只在响应头：没有 `Access-Control-Allow-Origin`，浏览器就把响应体扣下，JS 只能拿到 `status === 0`。
- 这就是「很多博客没提到的坑」：服务端日志一切正常，容易让人误判成前端问题或网络问题。
- 结论：跨域要改的是**响应头**，改请求、改路径、改 DNS 都不解决问题。

### 同源判定速查

```text
页面源: http://boy.com:80/index.html

  http://boy.com/a.html        同源   路径不算
  https://boy.com/a.html       跨域   协议不同
  http://girl.com/a.html       跨域   域名不同
  http://boy.com:8080/a.html   跨域   端口不同
  http://www.boy.com/a.html    跨域   子域也是不同主机名

不受同源限制的标签（src 可指向任意域）:
  <img>   <script>   <style>   <link>   <iframe>（但 iframe 内文档有独立源）
```

图解说明：

- 只有协议、域名、端口三项参与判定，路径、参数、锚点一律不算。
- 开发环境最常见的误判：前端 `localhost:8080`、后端 `localhost:7001`，域名一样但端口不同，仍然跨域。
- 第二段列出的标签是同源策略的"法外开恩"，JSONP 正是借 `<script>` 这条口子绕过去的。
- `<iframe>` 要特别小心：能加载不代表能访问其内部文档，跨源 iframe 的 `contentDocument` 会被浏览器拦掉。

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

### 四种方案在服务器侧的位置

```mermaid
flowchart TD
    A[浏览器发起跨域请求] --> B{服务端如何应对?}
    B --> C[方案1: 响应头加<br/>Access-Control-Allow-Origin]
    B --> D[方案2: 返回 JS 回调<br/>JSONP]
    B --> E[方案3: document.domain<br/>双方页面都设置]
    B --> F[方案4: 服务器代理]
    C --> C1[Tomcat: CorsFilter / 代码 setHeader]
    C --> C2[Nginx: add_header]
    F --> F1[正向代理<br/>同源服务器代取]
    F --> F2[反向代理<br/>Nginx location 映射]
    F1 --> G[前端只见同源地址<br/>浏览器不触发同源检查]
    F2 --> G
```

图解说明：

- 四个方案里，**三个都落在服务器侧**（CORS 头、JSONP 回调、代理），只有 `document.domain` 纯前端——但它要求两个页面同父域，微服务场景用不上。
- 方案 1 与方案 4 是现代项目的主流：前者改响应头、后者改路由，都不需要动业务代码。
- 反向代理之所以"看起来和正向代理一样"，是因为**对浏览器而言都是同源请求**，差别只在于代理服务在拓扑中的位置与面向的对象。
- 选型口诀：能改后端配置就上 CORS，改不了后端或需要统一收敛就走 Nginx 反代。

### 方案一：Tomcat / Nginx 上怎么加 CORS 头

```text
① 代码里逐个接口加（最原始，容易漏）
   response.setHeader("Access-Control-Allow-Origin", "*");

② Tomcat 全局 Filter（web.xml 里挂 CorsFilter）
   <filter>
     <filter-name>CorsFilter</filter-name>
     <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
     <init-param>
       <param-name>cors.allowed.origins</param-name>
       <param-value>http://boy.com</param-value>
     </init-param>
     <init-param>
       <param-name>cors.allowed.methods</param-name>
       <param-value>GET,POST,PUT,DELETE,OPTIONS</param-value>
     </init-param>
     <init-param>
       <param-name>cors.allowed.headers</param-name>
       <param-value>Content-Type,Authorization,X-Requested-With</param-value>
     </init-param>
     <init-param>
       <param-name>cors.allowed.credentials</param-name>
       <param-value>true</param-value>
     </init-param>
     <init-param>
       <param-name>cors.max.age</param-name>
       <param-value>86400</param-value>
     </init-param>
   </filter>
   <filter-mapping>
     <filter-name>CorsFilter</filter-name>
     <url-pattern>/*</url-pattern>
   </filter-mapping>

③ Nginx 统一加响应头（对后端零侵入）
   location /api/ {
     proxy_pass http://backend;
     add_header Access-Control-Allow-Origin  $http_origin always;
     add_header Access-Control-Allow-Credentials true always;
     add_header Access-Control-Allow-Methods "GET,POST,PUT,DELETE,OPTIONS" always;
     add_header Access-Control-Allow-Headers "Content-Type,Authorization,X-Requested-With" always;
     add_header Vary Origin always;
     if ($request_method = OPTIONS) { return 204; }   # 预检直接短路
   }
```

图解说明：

- 三种写法覆盖了三种处境：接口少用代码加、Tomcat 项目用 Filter、多服务统一收敛用 Nginx。
- `cors.allowed.origins` **必须精确**到协议+域名+端口，写 `*` 时不能同时开 `allowCredentials`，这是规范禁止的组合。
- Nginx 方案里的 `always` 参数很重要：默认 `add_header` 只在 2xx/3xx 生效，4xx/5xx 的响应会漏掉 CORS 头，导致错误信息前端也读不到。
- `if ($request_method = OPTIONS) { return 204; }` 让预检请求在 Nginx 层直接返回，不再打到后端——很多框架默认对 OPTIONS 返回 405，预检就是这样失败的。

### 方案四：Nginx 反向代理配置

```nginx
# 把 girl.com 的服务映射到 boy.com 的一个路径下
server {
    listen 80;
    server_name boy.com;

    # 静态页面所在目录
    root /var/www/boy;

    location /expresslove {
        proxy_pass         http://girl.com/accept;   # 实际转发到源 B
        proxy_set_header   Host            girl.com;
        proxy_set_header   X-Real-IP       $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
    }
}
```

图解说明：

- 前端只看到 `http://boy.com/expresslove`，对浏览器而言这是**同源请求**，CORS 逻辑完全不触发。
- `proxy_set_header Host girl.com` 决定后端按哪个域名处理请求；不改的话后端拿到的是 `boy.com`，可能路由或签发 Cookie 出错。
- 透传 `X-Real-IP` / `X-Forwarded-For` 才能让后端拿到真实客户端 IP，否则全是 Nginx 自己的地址。
- 代价是 Nginx 承担了这段流量与连接数，大文件或高并发要关注缓冲区与超时设置。

### 两种服务端方案对比

| 维度 | CORS 响应头 | Nginx 反向代理 |
| --- | --- | --- |
| 后端改动 | 需要（代码/配置/网关） | 不需要，对后端透明 |
| 浏览器是否感知跨域 | 是，仍受同源策略管辖 | 否，视为同源 |
| 带 Cookie | 需 `Allow-Credentials` + 精确源 + 前端 `credentials: 'include'` | 天然同源，Cookie 直接带 |
| 性能 | 无额外跳数 | 多一跳，Nginx 承担带宽 |
| 排障难度 | 需逐个核对响应头 | 看 Nginx 转发与后端日志即可 |
| 适用场景 | 后端可控、接口跨多个前端源 | 后端难改、统一网关收敛 |

图解说明（读表要点）：

- 最本质的差别是「浏览器是否仍受同源策略管辖」：反代把跨域问题消解在服务端，浏览器全程无感。
- 带 Cookie 的场景反代省心得多——CORS 要三处对齐（服务端两个头 + 前端一个选项），漏一处就失败。
- CORS 的优势是没有额外跳数，适合接口性能敏感、且后端可控的项目。
- 实践中两者常混用：对外 API 走 CORS，内部多服务收敛走网关反代。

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

### 实验拓扑

```text
┌─────────────────────────────────────────────────────────────┐
│ 浏览器                                                        │
│  打开 http://localhost:8080/test.htm                         │
└───────────────┬──────────────────────────┬──────────────────┘
                │ 取静态页                   │ POST /account/login
                ▼                          ▼
     ┌─────────────────────┐    ┌──────────────────────────┐
     │ Tomcat              │    │ Spring Cloud 服务         │
     │ localhost:8080      │    │ localhost:7001           │
     │ 提供 test.htm        │    │ @PostMapping /account/login│
     └─────────────────────┘    └──────────────────────────┘
       源 = http://localhost:8080   源 = http://localhost:7001
                    └──── 端口不同 → 不同源 ────┘

对照实验：
  ① 注释掉 setHeader  → 响应无 CORS 头 → 浏览器拦截 → error 回调
  ② 解开 setHeader    → 响应带 CORS 头 → 浏览器放行 → success 回调
  唯一变量：响应头里那一行 Access-Control-Allow-Origin
```

图解说明：

- 两个服务只差端口就已经不同源，这是开发环境最典型的跨域现场。
- Fiddler 抓包能同时看到完整请求与响应报文，证明**服务端确实收到了、也确实处理并返回了**。
- 对照实验的干净之处在于只有响应头一个变量，结论毫无歧义：CORS 头决定浏览器放不放行。
- 这个实验也说明了为什么"后端有日志但前端没数据"是跨域的黄金判定信号。

### 常见报错对照表

| 控制台报错 | 原因 | 服务端要改什么 |
| --- | --- | --- |
| `No 'Access-Control-Allow-Origin' header is present` | 响应完全没带 CORS 头 | 加 `Access-Control-Allow-Origin` |
| `The value ... is invalid` | 回了 `*` 但请求带凭据 | 改成精确源 + `Allow-Credentials: true` |
| `Method PUT is not allowed by Access-Control-Allow-Methods` | 允许方法列表不含该方法 | 补 `Access-Control-Allow-Methods` |
| `Request header field authorization is not allowed` | 允许头白名单漏了 | 补 `Access-Control-Allow-Headers` |
| `Response to preflight request doesn't pass` | OPTIONS 本身返回 404/405 | 给 OPTIONS 单独放行 |
| 4xx/5xx 响应前端读不到错误体 | `add_header` 未加 `always` | Nginx 的 `add_header` 加 `always` |
| 预检每个请求都发一次 | 未设 `Max-Age` | 加 `Access-Control-Max-Age` 缓存预检 |

图解说明（读表要点）：

- 报错措辞通常精确指出了缺哪个头，**逐字读报错**比盲改配置快得多。
- 倒数第二行是 Nginx 特有的坑：默认只对 2xx/3xx 加头，错误响应反而没有 CORS 头，前端连错误信息都读不到。
- 预检缓存（`Max-Age`）是最容易被忽略的性能优化，不设的话每个非简单请求都要多一次往返。
- 排查顺序：Network 面板看有没有 OPTIONS → 看 OPTIONS 响应头 → 看真实请求响应头 → 再考虑代理。

————————————————

版权声明：本文为CSDN博主「won-king」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。

原文链接：https://blog.csdn.net/wonking666/article/details/79159180

## 相关笔记

- [tomcat-apache](tomcat-apache.md)
- [tomcat-filter](tomcat-filter.md)
- [tomcat-server.xml](tomcat-server-xml.md)
- [tomcat-server处理一个http请求的过程](tomcat-http-request-processing.md)
- [tomcat-启动过程](tomcat-startup-process.md)
