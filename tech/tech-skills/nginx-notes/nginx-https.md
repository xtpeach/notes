---
title: Nginx<HTTPS>
notebook: 专业技能
section: Nginx
source: OneNote 本地全文索引导出
---

# Nginx<HTTPS>

> **一句话**：HTTPS = HTTP over TLS，靠「证书验证身份 + 非对称加密协商密钥 + 对称加密承载数据」三件事解决窃听、篡改、冒充；Nginx 是最常见的 TLS 终结点。

Nginx<HTTPS>

http://www.nginx.cn/doc/

## 〇、背景与适用范围

HTTP 是明文传输协议，客户端与服务器之间经过的任何一跳（交换机、路由器、运营商网关、公共 Wi-Fi 热点）都能直接看到甚至篡改报文内容。这带来了三类风险：窃听（内容泄露）、篡改（注入广告或恶意脚本）、冒充（钓鱼站点无法被识别）。

HTTPS 的目标就是在不安全的网络上提供一条可信的加密通道。Nginx 在这里扮演的角色是 **TLS 终结点（TLS termination）**：客户端与 Nginx 之间建立 TLS 连接，Nginx 解密后把明文 HTTP 交给后端应用（或者继续以明文转发到内网）。这样既把证书管理的复杂度收敛到 Nginx 一层，也避免了在每台应用服务器上部署证书。

本篇笔记覆盖四件事：HTTPS 的组成与握手原理、用 OpenSSL 自签发证书、Nginx 中的 HTTPS 站点配置、以及编译时补齐 `ngx_http_ssl_module` 模块的方法。

---

## 一、HTTPS 简介

### 1. HTTPS 是什么

HTTPS 其实是有两部分组成：HTTP + SSL / TLS，也就是在 HTTP 上又加了一层处理加密信息的模块。服务端和客户端的信息传输都会通过 TLS 进行加密，所以传输的数据都是加密后的数据。

需要区分三个常被混用的名词：

- **SSL（Secure Sockets Layer）**：Netscape 在 1990 年代提出的协议，SSL 2.0/3.0 已被废弃，不应再使用。
- **TLS（Transport Layer Security，传输层安全性协议）**：SSL 的继任者，目前主流是 TLS 1.2 与 TLS 1.3。
- **HTTPS**：HTTP over TLS，即在 TLS 通道之上承载 HTTP 报文，默认端口 443（HTTP 默认 80）。

日常口语里说的「SSL 证书」「SSL 模块」大多指 TLS，只是历史名称沿用至今。

### 2. HTTPS 协议原理（原文描述）

原文的直观描述如下：

> 首先，客户端与服务器建立连接，各自生成私钥和公钥，是不同的。服务器返给客户端一个公钥，然后客户端拿着这个公钥把要搜索的东西加密，称之为密文，并连并自己的公钥一起返回给服务器，服务器拿着自己的私钥解密密文，然后把响应到的数据用客户端的公钥加密，返回给客户端，客户端拿着自己的私钥解密密文，把数据呈现出来。

这段描述抓住了一个核心直觉——**非对称加密（公钥加密、私钥解密）用于安全地协商密钥**。但真实 TLS 并不是「每次请求都用非对称加密收发业务数据」，原因是：

- 非对称加密（如 RSA）运算开销比对称加密高几个数量级，无法支撑大流量；
- 原文描述里客户端也生成了一对密钥并把公钥交给服务器，这在真实 TLS 中并不发生（客户端身份由可选的客户端证书机制处理，普通浏览器场景不启用）；
- 原文没有涉及「证书」这一环——公钥必须被证明确实属于该域名，否则攻击者可以把自己的公钥塞给客户端，中间人攻击照样成立。

### 3. 更准确的 TLS 握手过程

以 TLS 1.2 的典型 RSA 密钥交换为例，一次完整握手可以概括为：

1. **ClientHello**：客户端发送支持的 TLS 版本、密码套件（cipher suite）列表、随机数 `client_random`，以及（TLS 1.2 之后）SNI（Server Name Indication）扩展，用来说明自己访问的是哪个域名。
2. **ServerHello**：服务器选定 TLS 版本与密码套件，返回自己的随机数 `server_random`。
3. **Certificate**：服务器下发证书链。证书中包含服务器公钥、域名（CN 或 SAN 字段）、有效期，以及 CA（Certificate Authority，证书颁发机构）的签名。
4. **证书校验**：客户端沿证书链向上验证签名，直到操作系统/浏览器内置的受信根 CA；并核对证书里的域名是否与正在访问的域名一致、证书是否在有效期内、是否被吊销。校验通过，服务器公钥才被信任。
5. **密钥交换**：客户端生成一个预备主密钥（pre-master secret），用服务器公钥加密后发给服务器；服务器用私钥解密。至此双方都拿到了相同的预备主密钥。（TLS 1.2 也常用 ECDHE 交换，它具备前向安全性；TLS 1.3 则只保留 ECDHE 类密钥交换。）
6. **会话密钥派生**：双方用 `client_random`、`server_random` 与预备主密钥派生出同一份对称的会话密钥（session key）。后续 HTTP 报文的加解密全部走对称算法（如 AES），因为它快。
7. **Finished**：双方发送校验消息确认握手完整，然后开始正式传输应用数据。

因此更精确的一句话总结是：**非对称加密负责「验证身份 + 安全协商密钥」，对称加密负责「高效承载数据」**。这也是为什么握手阶段会有明显的额外往返（TLS 1.2 需要 2 个 RTT，TLS 1.3 优化到 1 个 RTT），而握手完成后的传输开销很小。

```mermaid
sequenceDiagram
    participant C as 客户端（浏览器）
    participant S as Nginx（TLS 终结点）
    Note over C,S: ① TCP 三次握手（1 个 RTT，不属于 TLS）
    C->>S: ClientHello<br/>版本 / 密码套件列表 / client_random / SNI
    S->>S: 按 SNI 选 server 块与证书
    S-->>C: ServerHello（选定版本与套件 / server_random）
    S-->>C: Certificate（服务器证书 + 中间 CA 链）
    C->>C: ② 校验证书链：签名 → 根 CA<br/>核对域名（CN/SAN）、有效期、吊销状态
    alt 校验失败
        C-->>S: 报警告 / 直接断开
        Note over C: 浏览器显示「不安全连接」
    else 校验通过
        C->>S: ClientKeyExchange（用服务器公钥加密的 pre-master secret）
        Note over C,S: 双方用 client_random + server_random + pre-master<br/>派生同一份对称会话密钥
        C->>S: ChangeCipherSpec + Finished
        S-->>C: ChangeCipherSpec + Finished
        Note over C,S: ③ 之后全部走对称加密（AES 等），开销很小
        C->>S: HTTP 请求（加密）
        S-->>C: HTTP 响应（加密）
    end
```

图解说明：

- 整个握手里**最贵的是证书校验与私钥运算**（RSA 私钥解密、签名验证），这也是 TLS 消耗 CPU 的来源。
- 非对称加密只在握手阶段出现一次，用来「验证身份 + 协商密钥」；业务数据一律走对称加密，所以传输阶段开销很小。
- SNI 让服务器在 ClientHello 阶段就知道客户端要哪个域名，从而在同一个 IP 上选对证书。
- 证书链校验失败会直接中断握手，浏览器报错；常见原因是自签名、缺中间 CA、域名不匹配、证书过期、系统时间不准。

```text
握手往返次数与「首次访问延迟」

  明文 HTTP：
    [TCP 1 RTT] ──▶ [HTTP 请求/响应]                = 1 RTT 即可拿到数据

  HTTPS（TLS 1.2，完整握手）：
    [TCP 1 RTT] ──▶ [TLS 2 RTT] ──▶ [HTTP 请求/响应]  = 3 RTT 才拿到数据

  HTTPS（TLS 1.3）：
    [TCP 1 RTT] ──▶ [TLS 1 RTT] ──▶ [HTTP 请求/响应]  = 2 RTT

  HTTPS + 会话复用（ssl_session_cache 命中）：
    [TCP 1 RTT] ──▶ [简化握手 1 RTT] ──▶ [HTTP]       = 2 RTT，省掉证书传输与校验
```

图解说明：

- 握手多出来的 RTT 就是「HTTPS 比 HTTP 慢」的直觉来源，但只发生在**建立连接的阶段**。
- TLS 1.3 把完整握手压到 1 个 RTT，是优先启用它的主要理由之一。
- `ssl_session_cache` + `ssl_session_timeout` 让老客户端跳过完整握手，对高并发站点收益明显。
- 真正影响体验的往往不是 RTT 次数，而是握手期间的 CPU 开销与证书体积（证书链越长，传输越多）。

### 4. 证书体系与信任链

证书链通常是这样的三层结构：

```text
根 CA 证书（操作系统/浏览器内置，自签名）
   └── 中间 CA 证书（由根 CA 签发）
          └── 服务器证书（由中间 CA 签发，绑定具体域名）
```

服务器在 `Certificate` 阶段一般会把「服务器证书 + 中间 CA 证书」一起下发，客户端用本地已有的根 CA 完成验证。配置 Nginx 时 `ssl_certificate` 指向的往往就是合并后的证书链文件（fullchain）。

常见的证书类型：

- **DV（Domain Validation，域名验证）**：只验证域名控制权，签发快，免费证书多属此类。
- **OV（Organization Validation，组织验证）**：额外验证组织真实身份。
- **EV（Extended Validation，扩展验证）**：验证最严格，历史上浏览器会显示绿色地址栏，现在已基本不再有视觉差异。

```text
证书链的验证方向（客户端视角）

  操作系统/浏览器内置信任库
      └── 根 CA 证书（自签名，公钥公开分发）
             │  用根 CA 公钥验证中间 CA 证书上的签名
             ▼
          中间 CA 证书
             │  用中间 CA 公钥验证服务器证书上的签名
             ▼
          服务器证书  —— 里面装着：域名(CN/SAN) + 服务器公钥 + 有效期
             │
             ▼
   客户端再用这张证书里的【公钥】加密 pre-master secret 发给服务器
   服务器用【私钥】解密 —— 私钥永远不离开服务器

  ⚠ 信任的根不是「证书本身」，而是「从根 CA 一路签下来的签名链」
```

图解说明：

- 证书本身不「可信」，可信的是「签名链能一路验到内置根 CA」；这就是自签名证书浏览器不认的原因。
- 服务器在握手时下发的通常是「服务器证书 + 中间 CA」，根 CA 一般不下发（客户端本地已有）。
- 因此 Nginx 的 `ssl_certificate` 指向的应该是**合并后的 fullchain**；只放服务器证书会让部分客户端报 `unable to get local issuer certificate`。
- 校验除了签名还看三件事：域名是否匹配（现代浏览器主要看 SAN）、是否在有效期内、是否被吊销。

```text
证书、私钥、配置三者必须对齐

  server_name www.daj.com
        │  必须与证书里的域名一致
        ▼
  ssl_certificate     ssl/server.crt   ← 证书链（含中间 CA），发给客户端
  ssl_certificate_key ssl/server.key   ← 私钥，与证书成对，只留在服务器
        │
        ├─ 权限：chmod 600，属主设为运行 Nginx 的用户
        ├─ 不能带口令（否则启动/reload 要人工输入）
        └─ 不进版本库、不进日志

  常见错配：
    证书域名 ≠ server_name        → 浏览器报域名不匹配
    私钥与证书不是一对            → 启动报 key mismatch
    证书链缺中间 CA               → 部分客户端报 unable to get local issuer
    证书过期                      → 全站 HTTPS 直接失效
```

图解说明：

- 域名一致性是硬要求：证书绑定的是域名，不是 IP 也不是端口，换域名必须重签。
- 私钥去掉口令是为了让 systemd 能自动拉起与 reload，代价是文件本身不再有口令保护，只能靠文件权限兜底。
- `ssl_certificate` / `ssl_certificate_key` 的路径相对 **prefix** 解析（不是相对配置文件目录），写相对路径时最容易踩坑。
- 证书续期必须自动化（ACME 客户端 + reload 钩子），手动续期迟早会忘。


---

## 二、证书和私钥的生成

> 注意：一般生成的目录，应该放在 `nginx/conf/ssl` 目录。

下面是用 OpenSSL 自签发一套证书的完整流程。这套流程生成的是 **自签名证书**，只适合本地开发、内网测试或自建 CA 的场景；生产环境的公网站点应当使用受信任 CA 签发的证书。

### 1. 创建服务器证书密钥文件 server.key

```bash
openssl genrsa -des3 -out server.key 1024
```

输入密码，确认密码，自己随便定义，但是要记住，后面会用到。

说明：

- `-des3` 表示用 3DES 算法给私钥加口令保护，Nginx 启动时需要你交互输入口令才能加载私钥。
- `1024` 是密钥长度。这个值在今天已经偏弱（2048 位以下不建议用于生产），原文保留的是当时的做法；生产环境请使用 2048 或 4096。
- 实际命令行工具是否支持 `-des3`，以及默认的摘要算法，**以具体 OpenSSL 版本为准**（OpenSSL 3.x 的行为与 1.x 略有差异）。

### 2. 创建服务器证书的申请文件 server.csr

```bash
openssl req -new -key server.key -out server.csr
```

执行后 OpenSSL 会以交互方式询问一系列信息，输出内容为：

```text
Enter pass phrase for root.key: ← 输入前面创建的密码
Country Name (2 letter code) [AU]:CN ← 国家代号，中国输入CN
State or Province Name (full name) [Some-State]:BeiJing ← 省的全名，拼音
Locality Name (eg, city) []:BeiJing ← 市的全名，拼音
Organization Name (eg, company) [Internet Widgits Pty Ltd]:MyCompany Corp. ← 公司英文名
Organizational Unit Name (eg, section) []: ← 可以不输入
Common Name (eg, YOUR name) []: ← 此时不输入
Email Address []:admin@mycompany.com ← 电子邮箱，可随意填
Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []: ← 可以不输入
An optional company name []: ← 可以不输入
```

> 提示：第一行提示里的文件名取决于你实际打开的是哪个密钥（这里是 `server.key`）。另外原文在 `Common Name` 处写「此时不输入」，实际含义应当是「此处填写你的域名」，例如 `www.daj.com`；`Common Name` 是老式做法，现代浏览器主要依据 SAN（Subject Alternative Name）字段判断域名，因此更稳妥的方式是在生成 CSR 时通过配置文件附带 SAN，详见下文「一步到位的写法」。

CSR（Certificate Signing Request，证书签名请求）里包含公钥和上述身份信息，但还没有被 CA 签名，所以它还不是证书。

> 原文编号从 2 直接跳到了 4，中间缺了第 3 步；这里按原文编号保留，实际操作并无缺失。

### 4. 备份一份服务器密钥文件

```bash
cp server.key server.key.org
```

`server.key.org` 是带口令保护的原始私钥备份。后面第 5 步会生成一份去掉口令的 `server.key` 覆盖当前文件，备份留底是为了在口令忘记或需要重新生成证书时仍能找回。

### 5. 去除文件口令

```bash
openssl rsa -in server.key.org -out server.key
```

这一步会提示输入原口令，然后输出一份不带口令的私钥。

为什么要去掉口令？因为 Nginx 启动、reload 时都要读取私钥，如果私钥带口令，每次启动都要人工输入，无法做成 systemd 服务自动拉起，也无法在无人值守时 reload。代价是：**私钥文件本身不再有口令保护，必须靠文件权限（`chmod 600`、属主设为运行 Nginx 的用户）来保证安全**。

### 6. 生成证书文件 server.crt

```bash
openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
```

- `-req` 表示输入是 CSR；
- `-days 365` 是证书有效期（天）；
- `-signkey server.key` 表示用这个私钥自签名，所以生成的是自签名证书，浏览器会提示「不受信任的证书」。

命令输出中通常会看到 `Certificate not trusted` 之类的提示，属正常现象。校验一下生成结果：

```bash
openssl x509 -in server.crt -noout -text | head -40
# 可以看到 Subject、Issuer（自签名时两者相同）、Validity、Public-Key 等字段
```

### 7. 补充：一步到位的写法（含 SAN）

现代浏览器要求证书包含 SAN，否则即使 CN 正确也会报错。可以一次性生成带 SAN 的自签名证书：

```bash
# 先准备一个最小的 openssl 配置，声明 SAN
cat > openssl-san.cnf <<'EOF'
[req]
distinguished_name = dn
x509_extensions = v3_req
prompt = no

[dn]
C  = CN
ST = BeiJing
L  = BeiJing
O  = MyCompany Corp.

[v3_req]
subjectAltName = @alt_names
basicConstraints = CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth

[alt_names]
DNS.1 = www.daj.com
DNS.2 = daj.com
EOF

# 生成无口令私钥 + 自签名证书（有效期 365 天）
openssl req -x509 -nodes -newkey rsa:2048 \
  -keyout server.key -out server.crt -days 365 \
  -config openssl-san.cnf
```

`-nodes` 表示不给私钥加口令；`-x509` 表示直接输出自签名证书而不再经过 CSR。

### 8. 生产环境证书的获取

自签名证书无法被公众浏览器信任。生产环境常见做法：

- 向商业 CA 购买证书，按其流程提交 CSR、域名验证后拿到证书文件与证书链；
- 使用 ACME 协议的免费证书服务（如 Let's Encrypt），配合 `certbot`、`acme.sh` 等客户端自动签发和续期，通常还能自动改写 Nginx 配置；
- 企业内网自建 CA，把根证书分发到员工设备的信任库中。

```mermaid
flowchart TD
    A[需要证书] --> B{用途?}
    B -->|本地开发 / 内网测试| C[自签名证书]
    B -->|公网生产站点| D[受信任 CA 签发]
    C --> C1[openssl genrsa 生成私钥<br/>-des3 加口令保护]
    C1 --> C2[openssl req -new 生成 CSR<br/>填写身份信息与域名]
    C2 --> C3[cp 备份带口令的原始私钥<br/>server.key.org]
    C3 --> C4[openssl rsa 去掉口令<br/>覆盖 server.key]
    C4 --> C5[openssl x509 -req -signkey 自签名<br/>产出 server.crt]
    C5 --> C6[chmod 600 收紧私钥权限]
    D --> D1{渠道?}
    D1 -->|商业 CA| E[提交 CSR + 域名验证<br/>拿到证书与证书链]
    D1 -->|免费 ACME| F[certbot / acme.sh 自动签发<br/>配置自动续期与 reload 钩子]
    D1 -->|企业内网| G[自建 CA<br/>根证书分发到员工信任库]
    E --> H[拼成 fullchain<br/>服务器证书在前]
    F --> H
    G --> H
    H --> I[Nginx 配置 ssl_certificate / ssl_certificate_key]
    I --> J[nginx -t → reload]
    C6 --> I
```

图解说明：

- 自签名链路的五步对应原文第 1~6 步：genrsa → req → 备份 → 去口令 → x509 自签名，顺序不能颠倒（后一步依赖前一步的产物）。
- 备份 `server.key.org` 是为了在口令忘记时仍能救回私钥；去口令那一步会覆盖 `server.key`。
- 公网生产必须用受信任 CA：免费 ACME 客户端能自动签发与续期，是目前的主流做法。
- 无论哪种渠道，最终产物都是两个文件：**证书链（fullchain）** 与 **私钥**，权限必须收紧。

，最终你都会得到两个文件：**证书链文件**（服务器证书 + 中间 CA，常见后缀 `.crt`/`.pem`/`.fullchain.pem`）与**私钥文件**（`.key`）。这两个文件的权限务必收紧：

```bash
chmod 600 server.key
chown www:www server.key   # 属主换成运行 Nginx 的用户
```

---

## 三、配置文件

### 1. 下面为配置文件 /usr/local/nginx/conf/vhost/daj.conf

```nginx
server {

    # 比起默认的 80，使用了 443，默认是 ssl 方式，多出 default 之后的 ssl
    listen 443 default ssl;

    # default 可省略

    # 开启；如果把 ssl on; 这行去掉，ssl 写在 443 端口后面，这样 http 和 https 的链接都可以用
    ssl on;

    # 证书（公钥，发送到客户端的）
    ssl_certificate ssl/server.crt;

    # 私钥
    ssl_certificate_key ssl/server.key;

    # 下面是绑定域名
    server_name www.daj.com;

    location / {

        # 禁止跳转
        proxy_redirect off;

        # 代理淘宝
        proxy_pass https://www.tao.com/;

    }

}
```

逐条解读：

- **`listen 443 default ssl;`**：监听 443 端口；`ssl` 参数表示该端口上的连接按 TLS 处理；`default` 表示这是该端口的默认虚拟主机（当请求的 SNI/Host 没有匹配任何 `server_name` 时由它兜底）。在较新的 Nginx 版本中 `default` 已被 `default_server` 取代，`ssl on;` 指令也已被废弃（自 1.15.0 起弃用，后续版本已移除），推荐只写 `listen 443 ssl;`。**具体行为以你所用 Nginx 版本为准**，用 `nginx -v` 确认。
- **`ssl_certificate` / `ssl_certificate_key`**：分别指向证书（链）与私钥，路径相对 `prefix` 目录（即 `nginx.conf` 所在目录的上一级，通常是 `/usr/local/nginx`）。证书可以是 PEM 格式的证书链文件；私钥必须与证书配套。
- **`server_name`**：绑定的域名。证书里的域名必须与之一致，否则浏览器会报域名不匹配。
- **`proxy_redirect off;`**：关闭对后端响应 `Location`、`Refresh` 头中 URL 的自动改写，避免后端返回的地址被 Nginx 改坏。
- **`proxy_pass https://www.tao.com/;`**：把请求反向代理到上游。**注意**：这要求 Nginx 能验证上游证书，否则会报 `502 Bad Gateway`；同时上游域名解析也必须在 Nginx 所在机器上可用。这类「用 Nginx 做正向/反向代理到外部站点」的用法常见于测试。

### 2. HTTP 与 HTTPS 共存

原文提到「如果把 `ssl on;` 这行去掉，ssl 写在 443 端口后面，这样 http 和 https 的链接都可以用」。准确地说，是让同一个 `server` 块同时监听两个端口：

```nginx
server {
    listen 80;              # 明文 HTTP
    listen 443 ssl;         # TLS
    server_name www.daj.com;

    ssl_certificate     ssl/server.crt;
    ssl_certificate_key ssl/server.key;

    location / {
        root  /usr/local/nginx/html;
        index index.html;
    }
}
```

此时 80 端口同样接受请求，页面里的资源如果写死 `http://` 会被浏览器视为混合内容（mixed content）而拦截。

### 3. 强制跳转 HTTPS

更推荐的做法是让 80 端口只负责重定向：

```nginx
server {
    listen 80;
    server_name www.daj.com;
    # 把所有 http 请求 301 到 https
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name www.daj.com;

    ssl_certificate     ssl/server.crt;
    ssl_certificate_key ssl/server.key;

    # 仅允许较新的 TLS 版本（具体取值以版本为准，务必实测兼容性）
    ssl_protocols       TLSv1.2 TLSv1.3;
    # 密码套件交给服务端偏好
    ssl_prefer_server_ciphers on;

    # 会话复用，减少重复握手的开销
    ssl_session_cache    shared:SSL:10m;
    ssl_session_timeout  10m;

    location / {
        root  /usr/local/nginx/html;
        index index.html;
    }
}
```

- `return 301` 比 `rewrite ^/(.*)$ https://$host/$1 permanent;` 更简洁，且不会丢失原始路径与查询串（这里用了 `$request_uri`）。
- `ssl_session_cache` 让同一客户端在超时时间内复用会话，跳过完整握手，对高并发站点收益明显。

### 4. 证书链的坑

如果 `ssl_certificate` 只放了服务器证书而漏了中间 CA 证书，部分客户端（尤其是 Android、curl、某些语言的 HTTP 库）会报「unable to get local issuer certificate」。排查方式：

```bash
# 查看服务器实际下发的证书链，应能看到多张证书
openssl s_client -connect www.daj.com:443 -servername www.daj.com </dev/null
```

若输出只有一张证书，就要把中间 CA 证书追加到证书文件末尾（顺序为「服务器证书在最前，根证书一般不放」）。

---

## 四、开启 Nginx 的 SSL 模块

### 1. 报错信息与原因

启动时报错：

```text
the "ssl" parameter requires ngx_http_ssl_module in /usr/local/nginx/conf/nginx.conf:37
```

原因是 Nginx 缺少 `http_ssl_module` 模块，编译安装时带上 `--with-http_ssl_module` 配置就可以了。

预编译包（发行版自带）通常已内置 SSL 模块，可以先确认：

```bash
/usr/local/nginx/sbin/nginx -V
```

`nginx -V`（大写 V）除了版本号，还会输出 `configure arguments`，其中包含编译时启用的所有模块。若能看到 `--with-http_ssl_module`，说明模块已就绪，不需要重新编译。

### 2. 如果已经安装过 Nginx，想要添加模块

对于已经上线的实例，重装会覆盖配置与二进制，通常按下面「只重编译不重装」的方式处理。

1) 切换到 Nginx 源码包

```bash
cd /usr/local/src/nginx-1.11.3
```

2) 查看 Nginx 原有的模块

```bash
/usr/local/nginx/sbin/nginx -V
```

把输出里的 `configure arguments` **完整复制下来**，后面重新 configure 时要在此基础上追加 `--with-http_ssl_module`，否则会把原有模块（比如 `--with-http_stub_status_module`、`--with-pcre=...`）弄丢。

3) 重新配置

```bash
./configure --prefix=/usr/local/nginx --with-http_stub_status_module --with-http_ssl_module
```

4) 重新编译，不需要 `make install` 安装。否则会覆盖

```bash
make
```

5) 备份原有已经安装好的 Nginx

```bash
cp /usr/local/nginx/sbin/nginx /usr/local/nginx/sbin/nginx.bak
```

6) 将刚刚编译好的 Nginx 覆盖掉原来的 Nginx（Nginx 必须停止）

```bash
cp ./objs/nginx /usr/local/nginx/sbin/
```

这时，会提示是否覆盖，请输入 `yes`，直接回车默认不覆盖。

7) 启动 Nginx，查看 Nginx 模块，发现已经添加

```bash
/usr/local/nginx/sbin/nginx -V
```

### 3. 操作要点与风险

- **必须保留原有 configure 参数**，否则可能连带丢掉 stub_status、gzip、realip 等已启用模块。
- **源码版本必须与已安装的版本一致**，用 `nginx -v` 确认后再下载对应源码包；跨版本替换二进制可能因配置项或模块行为差异引发故障。
- **替换二进制前先 `nginx -t` 验证**用新二进制加载现有配置是否通过；替换后立刻做一次 `nginx -t` 再启动。
- **`make` 而不是 `make install`**：只生成 `objs/nginx` 二进制，不触碰已安装的配置文件、日志与站点目录。
- **保持旧二进制备份**（`nginx.bak`），一旦新二进制异常可快速回滚。
- 替换期间服务会短暂中断，若有高可用要求，应先在备用节点验证。

---

## 五、常见问题与注意事项

1. **浏览器提示「不安全连接 / 证书无效」**
   - 自签名证书必然如此，可手动添加例外，或把自建 CA 根证书导入系统信任库；
   - 证书过期、域名与 `server_name` 不一致、缺少中间 CA、系统时间不准，也都会触发同类报错。

2. **`502 Bad Gateway`，error.log 里有 `upstream SSL certificate verify failed`**
   反向代理到 HTTPS 上游时，Nginx 默认会校验上游证书。可以把上游证书加入信任链，或（仅内网可信环境）关闭校验：

   ```nginx
   location / {
       proxy_pass https://upstream.example.com;
       # 仅在内网可信环境使用
       proxy_ssl_verify off;
   }
   ```

3. **`no shared cipher` / 握手失败**
   `ssl_ciphers` 与 `ssl_protocols` 组合不当，或客户端过旧。做法是只保留 TLSv1.2/TLSv1.3 并使用通用套件列表，不要自己拼凑冷门算法。

4. **私钥带口令导致无法自动启动**
   现象是 systemd 启动卡住等待输入。按第 5 步用 `openssl rsa -in server.key.org -out server.key` 去掉口令，同时收紧文件权限。

5. **证书续期忘记**
   证书有有效期，到期即失效。建议用 ACME 客户端自动续期并配置 `reload` 钩子；自签名证书则在日历上记录到期时间，重新执行第二节的生成步骤后 reload。

6. **`ssl on;` 在新版本上报警告或报错**
   该指令已废弃并在较新版本移除，改用 `listen 443 ssl;`。迁移时去掉 `ssl on;`，确保 `ssl` 参数写在 `listen` 上。

7. **性能**
   TLS 握手有 CPU 开销（尤其是 RSA 私钥运算）。缓解手段：`ssl_session_cache` 会话复用、ECDHE 密钥交换、把证书放在 CDN 或边缘节点、服务器端启用多 worker。TLS 1.3 的握手往返更少，优先启用。

8. **安全基线**
   不再使用 SSLv2/SSLv3/TLSv1.0/TLSv1.1；私钥不进版本库、不进日志；证书文件权限最小化；对外只暴露 443，80 仅用于重定向。

---

## 六、小结

- HTTPS = HTTP + TLS。它解决的是**窃听、篡改、冒充**三类问题，靠的是「证书验证身份 + 非对称加密协商密钥 + 对称加密承载数据」这一组合。
- 证书有 DV/OV/EV 之分，生产环境应使用受信任 CA 签发的证书；自签名证书仅适合开发与内网。
- OpenSSL 自签发的完整链路是：`genrsa` 生成带口令私钥 → `req -new` 生成 CSR → 备份私钥 → `rsa` 去掉口令 → `x509 -req -signkey` 自签名成证书。目录通常放在 `nginx/conf/ssl`。
- Nginx 配置的核心是四行：`listen 443 ssl;`、`ssl_certificate`、`ssl_certificate_key`、`server_name`。旧写法里的 `ssl on;` 与 `listen 443 default ssl;` 中的 `default` 在新版本中已不推荐，**以具体版本为准**。
- 缺 SSL 模块时报 `the "ssl" parameter requires ngx_http_ssl_module`，需要用**与已安装版本一致的源码**、**保留原有 configure 参数**重新 `configure` + `make`，备份旧二进制后只替换 `objs/nginx`，不要 `make install`。

## 相关笔记

- [nginx-linux安装配置](nginx-linux-install-config.md)
- [nginx-为什么选择 nginx](nginx-why-choose-nginx.md)
- [nginx-介绍](nginx-introduction.md)
- [nginx-配置](nginx-configuration.md)
- [nginx-配置文件详解](nginx-config-file-explained.md)
