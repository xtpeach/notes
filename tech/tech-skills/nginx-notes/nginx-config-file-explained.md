---
title: Nginx<配置文件详解>
notebook: 专业技能
section: Nginx
source: OneNote 本地全文索引导出
---

# Nginx<配置文件详解>

> **一句话**：`nginx.conf` 是「全局 → events / http → server → location」四层嵌套的指令式配置，内层未声明时继承外层的值；全文最需要掌握的是各层作用域与 `location` 的匹配优先级。

Nginx<配置文件详解>

## 〇、先看整体：这份配置长什么样

下面正文是一份带中文注释的完整 `nginx.conf` 原文（逐行保留）。在逐行阅读之前，先建立整体地图。

```text
配置文件结构树（对应正文内容的层级）

  nginx.conf
  ├── 全局块（main 上下文）
  │   ├── user www www;                    ← worker 运行身份
  │   ├── worker_processes 8;              ← worker 数（≈ CPU 核心数）
  │   ├── error_log .../error.log info;    ← 错误日志路径 + 级别
  │   ├── pid .../nginx.pid;               ← 主进程 PID 文件
  │   └── worker_rlimit_nofile 65535;      ← 单 worker 文件描述符上限
  │
  ├── events {                             ← 事件模型与连接上限
  │   ├── use epoll;                       ← Linux 2.6+；BSD 用 kqueue
  │   ├── worker_connections 65535;        ← 单 worker 最大连接数
  │   ├── keepalive_timeout 60;
  │   ├── client_header_buffer_size 4k;
  │   └── open_file_cache max=65535 inactive=60s;
  │       open_file_cache_valid 80s;
  │       open_file_cache_min_uses 1;
  │       open_file_cache_errors on;
  │   }
  │
  └── http {                               ← 所有 HTTP 配置
      ├── include mime.types;              ← 扩展名 → Content-Type
      ├── default_type application/octet-stream;
      ├── server_names_hash_bucket_size 128;
      ├── client_header_buffer_size 32k;
      ├── large_client_header_buffers 4 64k;
      ├── client_max_body_size 8m;
      ├── sendfile on;  autoindex on;
      ├── tcp_nopush on; tcp_nodelay on; keepalive_timeout 120;
      ├── fastcgi_* （超时与缓冲区）
      ├── gzip_*    （压缩开关/级别/类型）
      │
      ├── upstream piao.jd.com {           ← 负载均衡节点组（必须在 server 外）
      │   ├── server 192.168.80.121:80 weight=3;
      │   ├── server 192.168.80.122:80 weight=2;
      │   └── server 192.168.80.123:80 weight=3;
      │   }
      │
      └── server {                         ← 一个虚拟主机
          ├── listen 80;
          ├── server_name www.jd.com jd.com;
          ├── index / root;
          ├── log_format access ...;
          ├── access_log ... main;  access_log ... log404;
          │
          ├── location ~ .*.(php|php5)?$ { fastcgi_pass 127.0.0.1:9000; }
          ├── location ~ .*.(gif|jpg|...)$ { expires 10d; }
          ├── location ~ .*.(js|css)?$    { expires 1h; }
          ├── location / {                  ← 反向代理到后端
          │     proxy_pass http://127.0.0.1:88;
          │     proxy_set_header / proxy_*_timeout / proxy_buffers ...
          │   }
          ├── location /NginxStatus { stub_status on; auth_basic ...; }
          ├── location ~ .(jsp|jspx|do)?$ { proxy_pass 127.0.0.1:8080; }
          └── location ~ .*.(htm|html|...)$ { expires 15d; }
        }
  }
```

图解说明：

- 四层嵌套是理解全文的钥匙：**全局 → events / http → server → location**，本篇正文就是按这个顺序展开的。
- `upstream` 必须写在 `http` 里、`server` **外面**；正文的 `upstream piao.jd.com` 正是放在 `http` 层级、`server` 之前。
- `events` 与 `http` 是并列的两个块，不是嵌套关系：`events` 管连接怎么接，`http` 管请求怎么处理。
- 这份配置同时演示了四种典型 `location`：FastCGI（PHP）、静态资源缓存、反向代理、状态统计（`stub_status`）。

指令的作用域与继承：

```mermaid
flowchart TD
    A[全局 main 上下文<br/>user / worker_processes / error_log / pid] --> B[events 块<br/>use / worker_connections<br/>只影响连接接入]
    A --> C[http 块<br/>sendfile / gzip_* / client_* / log_format / upstream]
    C --> D[server 块<br/>listen / server_name / root / index / access_log]
    D --> E[location 块<br/>proxy_pass / fastcgi_pass / expires / proxy_*]
    C -.->|内层未声明则继承外层的值| D
    D -.->|内层未声明则继承外层的值| E
    E -.->|在 location 里重写<br/>只影响该 location| E2[例如 client_max_body_size 10m<br/>覆盖 http 层的 8m]
    D -.->|server 层声明| D2[例如 access_log 只对本站点生效]
    C -.->|http 层声明| C2[例如 gzip on 对所有 server 生效]
```

图解说明：

- 继承方向是**从外到内**：内层没写就用外层的值，写了就覆盖外层，所以排查时必须问「实际生效的是哪一层」。
- 正文中 `client_max_body_size` 在 `http` 层是 `8m`、在 `location /` 里又写了 `10m`，说明同一个指令可以在不同层出现，**越靠内层优先级越高**。
- 有些指令只能出现在特定层级（例如 `use` 只在 `events`，`server_name` 只在 `server`），写错层级会直接 `nginx -t` 报错。
- `log_format` 只能定义在 `http` 层，但 `access_log` 可以在 `server` / `location` 层引用它——这就是「定义在哪」与「使用在哪」不必同层的典型例子。

######Nginx配置文件nginx.conf中文详解#####

#定义Nginx运行的用户和用户组

user www www;

#nginx进程数，建议设置为等于CPU总核心数。

worker_processes 8;

#全局错误日志定义类型，[ debug | info | notice | warn | error | crit ]

error_log /usr/local/nginx/logs/error.log info;

#进程pid文件

pid /usr/local/nginx/logs/nginx.pid;

#指定进程可以打开的最大描述符：数目

#工作模式与连接数上限

#这个指令是指当一个nginx进程打开的最多文件描述符数目，理论值应该是最多打开文件数（ulimit -n）与nginx进程数相除，但是nginx分配请求并不是那么均匀，所以最好与ulimit -n 的值保持一致。

#现在在linux 2.6内核下开启文件打开数为65535，worker_rlimit_nofile就相应应该填写65535。

#这是因为nginx调度时分配请求到进程并不是那么的均衡，所以假如填写10240，总并发量达到3-4万时就有进程可能超过10240了，这时会返回502错误。

worker_rlimit_nofile 65535;

events

{

#参考事件模型，use [ kqueue | rtsig | epoll | /dev/poll | select | poll ]; epoll模型

#是Linux 2.6以上版本内核中的高性能网络I/O模型，linux建议epoll，如果跑在FreeBSD上面，就用kqueue模型。

#补充说明：

#与apache相类，nginx针对不同的操作系统，有不同的事件模型

#A）标准事件模型

#Select、poll属于标准事件模型，如果当前系统不存在更有效的方法，nginx会选择select或poll

#B）高效事件模型

#Kqueue：使用于FreeBSD 4.1+, OpenBSD 2.9+, NetBSD 2.0 和 MacOS X.使用双处理器的MacOS X系统使用kqueue可能会造成内核崩溃。

#Epoll：使用于Linux内核2.6版本及以后的系统。

#/dev/poll：使用于Solaris 7 11/99+，HP/UX 11.22+ (eventport)，IRIX 6.5.15+ 和 Tru64 UNIX 5.1A+。

#Eventport：使用于Solaris 10。 为了防止出现内核崩溃的问题， 有必要安装安全补丁。

use epoll;

#单个进程最大连接数（最大连接数=连接数*进程数）

#根据硬件调整，和前面工作进程配合起来用，尽量大，但是别把cpu跑到100%就行。每个进程允许的最多连接数，理论上每台nginx服务器的最大连接数为。

worker_connections 65535;

#keepalive超时时间。

keepalive_timeout 60;

#客户端请求头部的缓冲区大小。这个可以根据你的系统分页大小来设置，一般一个请求头的大小不会超过1k，不过由于一般系统分页都要大于1k，所以这里设置为分页大小。

#分页大小可以用命令getconf PAGESIZE 取得。

#[root@web001 ~]# getconf PAGESIZE

#4096

#但也有client_header_buffer_size超过4k的情况，但是client_header_buffer_size该值必须设置为“系统分页大小”的整倍数。

client_header_buffer_size 4k;

#这个将为打开文件指定缓存，默认是没有启用的，max指定缓存数量，建议和打开文件数一致，inactive是指经过多长时间文件没被请求后删除缓存。

open_file_cache max=65535 inactive=60s;

#这个是指多长时间检查一次缓存的有效信息。

#语法:open_file_cache_valid time 默认值:open_file_cache_valid 60 使用字段:http, server, location 这个指令指定了何时需要检查open_file_cache中缓存项目的有效信息.

open_file_cache_valid 80s;

#open_file_cache指令中的inactive参数时间内文件的最少使用次数，如果超过这个数字，文件描述符一直是在缓存中打开的，如上例，如果有一个文件在inactive时间内一次没被使用，它将被移除。

#语法:open_file_cache_min_uses number 默认值:open_file_cache_min_uses 1 使用字段:http, server, location  这个指令指定了在open_file_cache指令无效的参数中一定的时间范围内可以使用的最小文件数,如果使用更大的值,文件描述符在cache中总是打开状态.

open_file_cache_min_uses 1;

#语法:open_file_cache_errors on | off 默认值:open_file_cache_errors off 使用字段:http, server, location 这个指令指定是否在搜索一个文件是记录cache错误.

open_file_cache_errors on;

}

#设定http服务器，利用它的反向代理功能提供负载均衡支持

http

{

#文件扩展名与文件类型映射表

include mime.types;

#默认文件类型

default_type application/octet-stream;

#默认编码

#charset utf-8;

#服务器名字的hash表大小

#保存服务器名字的hash表是由指令server_names_hash_max_size 和server_names_hash_bucket_size所控制的。参数hash bucket size总是等于hash表的大小，并且是一路处理器缓存大小的倍数。在减少了在内存中的存取次数后，使在处理器中加速查找hash表键值成为可能。如果hash bucket size等于一路处理器缓存的大小，那么在查找键的时候，最坏的情况下在内存中查找的次数为2。第一次是确定存储单元的地址，第二次是在存储单元中查找键 值。因此，如果Nginx给出需要增大hash max size 或 hash bucket size的提示，那么首要的是增大前一个参数的大小.

server_names_hash_bucket_size 128;

#客户端请求头部的缓冲区大小。这个可以根据你的系统分页大小来设置，一般一个请求的头部大小不会超过1k，不过由于一般系统分页都要大于1k，所以这里设置为分页大小。分页大小可以用命令getconf PAGESIZE取得。

client_header_buffer_size 32k;

#客户请求头缓冲大小。nginx默认会用client_header_buffer_size这个buffer来读取header值，如果header过大，它会使用large_client_header_buffers来读取。

large_client_header_buffers 4 64k;

#设定通过nginx上传文件的大小

client_max_body_size 8m;

#开启高效文件传输模式，sendfile指令指定nginx是否调用sendfile函数来输出文件，对于普通应用设为 on，如果用来进行下载等应用磁盘IO重负载应用，可设置为off，以平衡磁盘与网络I/O处理速度，降低系统的负载。注意：如果图片显示不正常把这个改成off。

#sendfile指令指定 nginx 是否调用sendfile 函数（zero copy 方式）来输出文件，对于普通应用，必须设为on。如果用来进行下载等应用磁盘IO重负载应用，可设置为off，以平衡磁盘与网络IO处理速度，降低系统uptime。

sendfile on;

#开启目录列表访问，合适下载服务器，默认关闭。

autoindex on;

#此选项允许或禁止使用socke的TCP_CORK的选项，此选项仅在使用sendfile的时候使用

tcp_nopush on;

tcp_nodelay on;

#长连接超时时间，单位是秒

keepalive_timeout 120;

#FastCGI相关参数是为了改善网站的性能：减少资源占用，提高访问速度。下面参数看字面意思都能理解。

fastcgi_connect_timeout 300;

fastcgi_send_timeout 300;

fastcgi_read_timeout 300;

fastcgi_buffer_size 64k;

fastcgi_buffers 4 64k;

fastcgi_busy_buffers_size 128k;

fastcgi_temp_file_write_size 128k;

#gzip模块设置

gzip on; #开启gzip压缩输出

gzip_min_length 1k;    #最小压缩文件大小

gzip_buffers 4 16k;    #压缩缓冲区

gzip_http_version 1.0;    #压缩版本（默认1.1，前端如果是squid2.5请使用1.0）

gzip_comp_level 2;    #压缩等级

gzip_types text/plain application/x-javascript text/css application/xml;    #压缩类型，默认就已经包含textml，所以下面就不用再写了，写上去也不会有问题，但是会有一个warn。

gzip_vary on;

#开启限制IP连接数的时候需要使用

#limit_zone crawler $binary_remote_addr 10m;

#负载均衡配置

upstream piao.jd.com {

#upstream的负载均衡，weight是权重，可以根据机器配置定义权重。weigth参数表示权值，权值越高被分配到的几率越大。

server 192.168.80.121:80 weight=3;

server 192.168.80.122:80 weight=2;

server 192.168.80.123:80 weight=3;

#nginx的upstream目前支持4种方式的分配

#1、轮询（默认）

#每个请求按时间顺序逐一分配到不同的后端服务器，如果后端服务器down掉，能自动剔除。

#2、weight

#指定轮询几率，weight和访问比率成正比，用于后端服务器性能不均的情况。

#例如：

#upstream bakend {

#    server 192.168.0.14 weight=10;

#    server 192.168.0.15 weight=10;

#}

#2、ip_hash

#每个请求按访问ip的hash结果分配，这样每个访客固定访问一个后端服务器，可以解决session的问题。

#例如：

#upstream bakend {

#    ip_hash;

#    server 192.168.0.14:88;

#    server 192.168.0.15:80;

#}

#3、fair（第三方）

#按后端服务器的响应时间来分配请求，响应时间短的优先分配。

#upstream backend {

#    server server1;

#    server server2;

#    fair;

#}

#4、url_hash（第三方）

#按访问url的hash结果来分配请求，使每个url定向到同一个后端服务器，后端服务器为缓存时比较有效。

#例：在upstream中加入hash语句，server语句中不能写入weight等其他的参数，hash_method是使用的hash算法

#upstream backend {

#    server squid1:3128;

#    server squid2:3128;

#    hash $request_uri;

#    hash_method crc32;

#}

#tips:

#upstream bakend{#定义负载均衡设备的Ip及设备状态}{

#    ip_hash;

#    server 127.0.0.1:9090 down;

#    server 127.0.0.1:8080 weight=2;

#    server 127.0.0.1:6060;

#    server 127.0.0.1:7070 backup;

#}

#在需要使用负载均衡的server中增加 proxy_pass http://bakend/;

#每个设备的状态设置为:

#1.down表示单前的server暂时不参与负载

#2.weight为weight越大，负载的权重就越大。

#3.max_fails：允许请求失败的次数默认为1.当超过最大次数时，返回proxy_next_upstream模块定义的错误

#4.fail_timeout:max_fails次失败后，暂停的时间。

#5.backup： 其它所有的非backup机器down或者忙的时候，请求backup机器。所以这台机器压力会最轻。

#nginx支持同时设置多组的负载均衡，用来给不用的server来使用。

#client_body_in_file_only设置为On 可以讲client post过来的数据记录到文件中用来做debug

#client_body_temp_path设置记录文件的目录 可以设置最多3层目录

#location对URL进行匹配.可以进行重定向或者进行新的代理 负载均衡

}

#虚拟主机的配置

server

{

#监听端口

listen 80;

#域名可以有多个，用空格隔开

server_name www.jd.com jd.com;

index index.html index.htm index.php;

root /data/www/jd;

#对******进行负载均衡

location ~ .*.(php|php5)?$

{

fastcgi_pass 127.0.0.1:9000;

fastcgi_index index.php;

include fastcgi.conf;

}

#图片缓存时间设置

location ~ .*.(gif|jpg|jpeg|png|bmp|swf)$

{

expires 10d;

}

#JS和CSS缓存时间设置

location ~ .*.(js|css)?$

{

expires 1h;

}

#日志格式设定

#$remote_addr与$http_x_forwarded_for用以记录客户端的ip地址；

#$remote_user：用来记录客户端用户名称；

#$time_local： 用来记录访问时间与时区；

#$request： 用来记录请求的url与http协议；

#$status： 用来记录请求状态；成功是200，

#$body_bytes_sent ：记录发送给客户端文件主体内容大小；

#$http_referer：用来记录从那个页面链接访问过来的；

#$http_user_agent：记录客户浏览器的相关信息；

#通常web服务器放在反向代理的后面，这样就不能获取到客户的IP地址了，通过$remote_add拿到的IP地址是反向代理服务器的iP地址。反向代理服务器在转发请求的http头信息中，可以增加x_forwarded_for信息，用以记录原有客户端的IP地址和原来客户端的请求的服务器地址。

log_format access '$remote_addr - $remote_user [$time_local] "$request" '

'$status $body_bytes_sent "$http_referer" '

'"$http_user_agent" $http_x_forwarded_for';

#定义本虚拟主机的访问日志

access_log  /usr/local/nginx/logs/host.access.log  main;

access_log  /usr/local/nginx/logs/host.access.404.log  log404;

#对 "/" 启用反向代理

location / {

proxy_pass http://127.0.0.1:88;

proxy_redirect off;

proxy_set_header X-Real-IP $remote_addr;

#后端的Web服务器可以通过X-Forwarded-For获取用户真实IP

proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

#以下是一些反向代理的配置，可选。

proxy_set_header Host $host;

#允许客户端请求的最大单文件字节数

client_max_body_size 10m;

#缓冲区代理缓冲用户端请求的最大字节数，

#如果把它设置为比较大的数值，例如256k，那么，无论使用firefox还是IE浏览器，来提交任意小于256k的图片，都很正常。如果注释该指令，使用默认的client_body_buffer_size设置，也就是操作系统页面大小的两倍，8k或者16k，问题就出现了。

#无论使用firefox4.0还是IE8.0，提交一个比较大，200k左右的图片，都返回500 Internal Server Error错误

client_body_buffer_size 128k;

#表示使nginx阻止HTTP应答代码为400或者更高的应答。

proxy_intercept_errors on;

#后端服务器连接的超时时间_发起握手等候响应超时时间

#nginx跟后端服务器连接超时时间(代理连接超时)

proxy_connect_timeout 90;

#后端服务器数据回传时间(代理发送超时)

#后端服务器数据回传时间_就是在规定时间之内后端服务器必须传完所有的数据

proxy_send_timeout 90;

#连接成功后，后端服务器响应时间(代理接收超时)

#连接成功后_等候后端服务器响应时间_其实已经进入后端的排队之中等候处理（也可以说是后端服务器处理请求的时间）

proxy_read_timeout 90;

#设置代理服务器（nginx）保存用户头信息的缓冲区大小

#设置从被代理服务器读取的第一部分应答的缓冲区大小，通常情况下这部分应答中包含一个小的应答头，默认情况下这个值的大小为指令proxy_buffers中指定的一个缓冲区的大小，不过可以将其设置为更小

proxy_buffer_size 4k;

#proxy_buffers缓冲区，网页平均在32k以下的设置

#设置用于读取应答（来自被代理服务器）的缓冲区数目和大小，默认情况也为分页大小，根据操作系统的不同可能是4k或者8k

proxy_buffers 4 32k;

#高负荷下缓冲大小（proxy_buffers*2）

proxy_busy_buffers_size 64k;

#设置在写入proxy_temp_path时数据的大小，预防一个工作进程在传递文件时阻塞太长

#设定缓存文件夹大小，大于这个值，将从upstream服务器传

proxy_temp_file_write_size 64k;

}

#设定查看Nginx状态的地址

location /NginxStatus {

stub_status on;

access_log on;

auth_basic "NginxStatus";

auth_basic_user_file confpasswd;

#htpasswd文件的内容可以用apache提供的htpasswd工具来产生。

}

#本地动静分离反向代理配置

#所有jsp的页面均交由tomcat或resin处理

location ~ .(jsp|jspx|do)?$ {

proxy_set_header Host $host;

proxy_set_header X-Real-IP $remote_addr;

proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

proxy_pass http://127.0.0.1:8080;

}

#所有静态文件由nginx直接读取不经过tomcat或resin

location ~ .*.(htm|html|gif|jpg|jpeg|png|bmp|swf|ioc|rar|zip|txt|flv|mid|doc|ppt|

pdf|xls|mp3|wma)$

{

expires 15d;

}

location ~ .*.(js|css)?$

{

expires 1h;

}

}

}

######Nginx配置文件nginx.conf中文详解#####

## 一、location 匹配优先级（最容易误判的部分）

正文的 `server` 块里有六个 `location`，它们并不是「谁写在前面谁生效」，而是按固定优先级判定：

```mermaid
flowchart TD
    A[请求 URI 进入 server 块] --> B{有 = 精确匹配的 location?}
    B -->|是| C[立即采用，匹配结束]
    B -->|否| D{有 ^~ 前缀匹配<br/>且是最长前缀?}
    D -->|是| E[立即采用，<br/>不再看后面的正则]
    D -->|否| F[记住「最长普通前缀匹配」的结果<br/>但先不采用]
    F --> G{按书写顺序逐个尝试正则<br/>~ 区分大小写 / ~* 不区分}
    G -->|命中第一个| H[采用该正则 location，匹配结束]
    G -->|全部不命中| I[采用前面记住的<br/>最长普通前缀 location]
    I --> J{没有前缀 location?}
    J -->|是| K[落到默认 / 或返回 404]
    A --> L[常见坑]
    L --> L1[多个正则都能匹配时<br/>书写顺序决定结果<br/>不是「更长更精确」]
    L --> L2[正则写成 .*.(js|css)?$ <br/>中间的 . 未转义，语义比预期宽]
    L --> L3[^~ 是「禁止正则再抢」的意思<br/>不是「更高优先级的前缀」]
```

图解说明：

- 优先级口诀：**`=` 精确 → `^~` 最长前缀 → 正则（按书写顺序）→ 普通最长前缀**，唯一例外是 `=` 命中即结束。
- 普通前缀匹配会被正则「抢走」：先记住最长前缀的结果，但只有所有正则都不命中时才采用它。
- `^~` 的作用正是**阻止正则来抢**——命中它就直接结束，不再看正则。
- 多个正则同时能匹配时，**书写顺序决定结果**，这与「更长更精确」的直觉相反，是最常见的误判来源。
- 正文里的正则写法（如 `location ~ .*.(php|php5)?$`）未转义 `.`，语义比预期宽，更精确的写法是 `location ~ \.php$`。

## 二、这份配置的请求分流路径

```text
请求 URI 进来后，按 location 规则被分流到四条不同的处理路径

  GET /index.php
      │  匹配 location ~ .*.(php|php5)?$
      └──> FastCGI ──> 127.0.0.1:9000（PHP-FPM）
                       fastcgi_index index.php; include fastcgi.conf;

  GET /css/main.css
      │  匹配 location ~ .*.(js|css)?$
      └──> Nginx 直接读文件返回 + expires 1h（浏览器缓存）

  GET /img/logo.png
      │  匹配 location ~ .*.(gif|jpg|jpeg|png|bmp|swf)$
      └──> Nginx 直接读文件返回 + expires 10d

  GET /api/order          （或任何没被上面正则命中的路径）
      │  落到 location /
      └──> 反向代理 ──> http://127.0.0.1:88
                        proxy_set_header X-Real-IP / X-Forwarded-For / Host
                        proxy_connect_timeout 90 / send 90 / read 90
                        proxy_buffers 4 32k / busy 64k
                        proxy_intercept_errors on

  GET /NginxStatus
      └──> stub_status on;  + auth_basic 认证（运维监控用）

  GET /xxx.jsp
      └──> 匹配 location ~ .(jsp|jspx|do)?$  ──> proxy_pass 127.0.0.1:8080（Tomcat）
```

图解说明：

- 这是典型的**动静分离**：静态资源（图片、JS/CSS、HTML）由 Nginx 直接返回并加 `expires`，动态请求（PHP、JSP）才转给后端。
- 静态资源不进后端，应用服务器就能把 CPU 全留给业务逻辑；带 `expires` 的资源还能被浏览器和 CDN 缓存。
- 所有没被正则命中的路径都落到 `location /`，所以它的 `proxy_*` 配置实际是「兜底代理」的参数。
- `location /NginxStatus` 单独用 `auth_basic` 保护，避免把连接数、请求数这类内部指标暴露给公网。

## 三、事件模型与并发上限

```mermaid
flowchart LR
    A[use 指令选事件模型] --> B{运行平台?}
    B -->|Linux 2.6+| C[epoll<br/>高效模型，正文采用]
    B -->|FreeBSD / OpenBSD / macOS| D[kqueue]
    B -->|Solaris 7+| E[/dev/poll]
    B -->|Solaris 10+| F[eventport<br/>需装安全补丁]
    B -->|无高效模型可用| G[select / poll<br/>标准模型，性能较差]
    C --> H[并发上限 = worker_processes × worker_connections]
    D --> H
    H --> I[8 × 65535 ≈ 52 万（理论值）]
    I --> J[实际受限于:<br/>worker_rlimit_nofile 与系统 ulimit -n<br/>内存 / 网卡 / 业务特征]
```

图解说明：

- `use` 决定内核事件模型，Nginx 通常能自动选最优，显式写出来只是更明确；写错平台会退化到 `select`/`poll`。
- 并发上限是**乘法关系**：`worker_processes × worker_connections`，注意 `worker_connections` 是「每个 worker」的量。
- 光放大 Nginx 侧参数没用：`worker_rlimit_nofile` 要与系统 `ulimit -n` 对齐，否则不生效；正文注释里也提到分配不均时可能出现 502。
- 「理论上限」与「实际能力」是两件事，真实吞吐还取决于后端处理能力、磁盘 I/O、带宽与 TLS 运算。

## 四、常见坑速查

```mermaid
mindmap
  root((nginx.conf 常见坑))
    层级与作用域
      同一指令多层出现 取最内层
      upstream 必须在 server 外
      log_format 只能定义在 http
      use 只能写在 events
    缓冲区与大小
      client_max_body_size 过小 → 413
      请求头过长 → 400 / 414
      server_names_hash_bucket_size 不足 → 启动报错
      分页大小用 getconf PAGESIZE 查
    location
      多个正则按书写顺序匹配
      ^~ 阻止正则抢占
      未转义的 . 使正则过宽
      proxy_pass 末尾斜杠影响路径
    性能开关
      sendfile on 静态必开
      tcp_nopush 与 sendfile 配合
      tcp_nodelay 降低小包延迟
      gzip 级别过高耗 CPU
      open_file_cache 减少重复打开
    安全
      autoindex on 会暴露目录结构
      stub_status 要加 auth_basic
      user 不要用 root
      client_max_body_size 防大文件打满磁盘
    版本差异
      ssl on 已废弃
      limit_zone 被 limit_conn_zone / limit_req_zone 取代
      listen default 改为 default_server
      第三方模块需自行编译
```

图解说明：

- 六类坑里「层级与作用域」和「location」最隐蔽，因为它们不会报错，只会让你以为配置生效了。
- 缓冲区相关的坑有明确症状：`413` 对应 `client_max_body_size`，`400`/`414` 对应请求头缓冲区，启动失败对应 `server_names_hash_bucket_size`。
- `autoindex on` 在生产环境应关闭，否则目录结构直接对外可见；正文里它是 `on`，仅适合下载站。
- 版本差异要格外留意：老指令（`ssl on`、`limit_zone`、`listen ... default`）在新版本里已废弃或改名，调参前先看 `nginx -V` 确认版本与编译进来的模块。

## 相关笔记

- [nginx-https](nginx-https.md)
- [nginx-linux安装配置](nginx-linux-install-config.md)
- [nginx-为什么选择 nginx](nginx-why-choose-nginx.md)
- [nginx-介绍](nginx-introduction.md)
- [nginx-配置](nginx-configuration.md)
