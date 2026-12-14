---
title: JVM<远程监控>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# JVM<远程监控>

## 1. 背景：为什么需要远程监控

生产环境的 JVM 通常跑在独立的服务器、容器甚至云上，出于安全与资源考虑，一般不会开放图形界面，也不方便在服务器上直接跑 `jvisualvm`／`jconsole`。但我们又确实需要在开发机上实时观察堆内存、GC、线程、类加载等指标。JMX（Java Management Extensions，Java 管理扩展）就是为此而生的标准方案：**被监控 JVM 开启 JMX 远程端口 → 监控工具通过 RMI 协议连接 → 读取 MBean 中的运行时数据**。

在 JDK 中，JMX 的能力主要体现在两类通道上：

- **JMX Agent（`com.sun.management.jmxremote`）**：功能最全，可读可写，支持触发 GC、获取线程栈、动态改配置，jconsole／jvisualvm／JMC 都走这条通道。
- **`jstatd`**：基于 RMI 的轻量级服务，只提供 `jstat` 所需的数据，无法做堆转储、线程分析等功能。

本笔记记录的是第一种（JMX Agent）方式，这是日常排障最常用的方案。

## 2. 核心概念

### 2.1 JMX 与 MBean

JMX 把 JVM 的运行时状态抽象成 **MBean**（Managed Bean）。常见的 MBean 包括：

- `java.lang:type=Memory`（堆／非堆使用量、各内存池）
- `java.lang:type=GarbageCollector,name=*`（各收集器次数与耗时）
- `java.lang:type=Threading`（线程数、线程栈、死锁检测）
- `java.lang:type=ClassLoading`（已加载／已卸载类数）
- `java.lang:type=OperatingSystem`（CPU、进程 CPU 占用）
- `java.lang:type=Runtime`（启动参数、classpath、JVM 名称）

监控工具就是通过读写这些 MBean 的属性和调用它们的操作来工作的。

### 2.2 RMI 的两段式连接

JMX 远程连接默认基于 RMI，流程是：

1. 客户端访问 **RMI Registry 端口**（即 `jmxremote.port` 指定的端口，例如 10101）；
2. Registry 返回一个 **RMI Server stub**，其中包含真正提供服务的地址与端口；
3. 客户端再根据 stub 里的地址去连接 **RMI Server 端口**。

这带来两个经典坑：

- **坑一：hostname 不对**。stub 里带的地址由 `java.rmi.server.hostname` 决定。如果 JVM 解析出的主机名是 `localhost` 或内网短名，客户端拿到 stub 后会去连一个它连不通的地址，表现为「连接成功 Registry 但随后超时／Connection refused」。
- **坑二：随机端口**。RMI Server 端口默认是随机分配的，防火墙没法提前放行，表现为「端口都放行了还是连不上」。

因此生产上「固定 hostname + 固定 RMI Server 端口」几乎是标配。

## 3. 详细用法

### 3.1 原笔记中的启动参数

```bash
JMX_OPT="-Djava.rmi.server.hostname=192.168.2.45 \
-Dcom.sun.management.jmxremote \
-Dcom.sun.management.jmxremote.port=10101 \
-Dcom.sun.management.jmxremote.ssl=false \
-Dcom.sun.management.jmxremote.authenticate=false"

java ${JMX_OPT} -jar your-app.jar
```

逐项解释：

| 参数 | 作用 |
| --- | --- |
| `-Djava.rmi.server.hostname=192.168.2.45` | 指定 RMI stub 中对外公布的地址，**必须填客户端能访问到的本机地址**（这里是服务器局域网 IP 192.168.2.45） |
| `-Dcom.sun.management.jmxremote` | 显式开启 JMX 远程（多数版本中只要设置了 `jmxremote.port` 就会自动开启，显式写出更保险） |
| `-Dcom.sun.management.jmxremote.port=10101` | RMI Registry 监听端口，客户端连接时填的就是这个端口 |
| `-Dcom.sun.management.jmxremote.ssl=false` | 关闭 SSL，连接为明文；仅适合内网调试 |
| `-Dcom.sun.management.jmxremote.authenticate=false` | 关闭用户名密码认证，任何能连到端口的人都可以操作 MBean |

注意 `java ${JMX_OPT} -jar your-app.jar` 这一行：**`-D` 系统属性必须写在 `-jar` 之前**，写在 `-jar` 之后会被当成应用参数传给主类，不生效。这是最常见的「配了没效果」原因之一。

### 3.2 补全：固定 RMI Server 端口

为了只放行一个端口，需要让 RMI Server 也用固定端口。部分 JDK 版本提供 `-Dcom.sun.management.jmxremote.rmi.port`，把它设成与 `jmxremote.port` 相同的值即可实现单端口连接：

```bash
JMX_OPT="-Djava.rmi.server.hostname=192.168.2.45 \
-Dcom.sun.management.jmxremote \
-Dcom.sun.management.jmxremote.port=10101 \
-Dcom.sun.management.jmxremote.rmi.port=10101 \
-Dcom.sun.management.jmxremote.ssl=false \
-Dcom.sun.management.jmxremote.authenticate=false"

java ${JMX_OPT} -jar your-app.jar
```

**该属性的可用性与行为以具体 JDK 版本为准**；如果所用版本不支持，替代方案有：

- 用 `socat`／`iptables` 做端口转发，把随机端口收敛到固定端口；
- 放通一个端口范围；
- 改用带认证的 JMX over SSL 或走 SSH 隧道（见 3.5）。

### 3.3 开启认证（推荐用于正式环境）

关闭认证的 JMX 端口等同于一扇敞开的门——任何人都可以触发 Full GC、读取内存数据，甚至通过 MBean 调用加载类执行代码。生产环境应至少开启认证：

```bash
JMX_OPT="-Djava.rmi.server.hostname=192.168.2.45 \
-Dcom.sun.management.jmxremote \
-Dcom.sun.management.jmxremote.port=10101 \
-Dcom.sun.management.jmxremote.ssl=false \
-Dcom.sun.management.jmxremote.authenticate=true \
-Dcom.sun.management.jmxremote.password.file=/opt/app/jmx/jmxremote.password \
-Dcom.sun.management.jmxremote.access.file=/opt/app/jmx/jmxremote.access"
```

- `jmxremote.password`：用户名密码对，每行形如 `monitorRole  somepassword`。
- `jmxremote.access`：角色权限，形如 `monitorRole readonly`、`controlRole readwrite`。
- 默认模板位于 JRE 的 `lib/management/` 目录下（`jmxremote.password.template`、`jmxremote.access.template`），复制后修改即可。
- **权限要求**：`jmxremote.password` 的权限必须是属主可读写（Linux 下通常 `chmod 600`），否则 JVM 启动时会直接报错退出。**具体文件路径与权限要求以所用 JDK 版本文档为准。**
- 角色名 `monitorRole`／`controlRole` 是模板默认值，自定义角色需同时在两个文件里配置。

### 3.4 开启 SSL（跨网段／不可信网络）

若监控流量需要经过不可信网络，应开启 SSL：

```bash
-Dcom.sun.management.jmxremote.ssl=true \
-Dcom.sun.management.jmxremote.ssl.keystore=/opt/app/jmx/keystore.jks \
-Dcom.sun.management.jmxremote.ssl.keystore.password=changeit \
-Dcom.sun.management.jmxremote.ssl.truststore=/opt/app/jmx/truststore.jks \
-Dcom.sun.management.jmxremote.ssl.truststore.password=changeit
```

需要先用 `keytool` 生成证书与 keystore，客户端导入对应证书。**证书生成方式与参数随 JDK 版本略有差异，以所用版本为准。**

### 3.5 通过 SSH 隧道连接（最省事的加固方案）

如果只是临时排障、又不想改启动参数，可以通过 SSH 把远端端口转发到本地。此时**必须把 `java.rmi.server.hostname` 设为 `127.0.0.1`**，否则客户端拿到的 stub 地址是服务器真实 IP，流量不会走隧道：

```bash
# 远端 JVM 启动参数（注意 hostname）
JMX_OPT="-Djava.rmi.server.hostname=127.0.0.1 \
-Dcom.sun.management.jmxremote.port=10101 \
-Dcom.sun.management.jmxremote.rmi.port=10101 \
-Dcom.sun.management.jmxremote.ssl=false \
-Dcom.sun.management.jmxremote.authenticate=false"

# 本地建立隧道（-L 本地端口:远端地址:远端端口）
ssh -N -L 10101:127.0.0.1:10101 user@192.168.2.45

# 然后本地工具连 127.0.0.1:10101
```

因为 RMI stub 里返回的是 `127.0.0.1:10101`，客户端会连本地转发端口，隧道即可生效。这就是为什么「固定 RMI Server 端口」在隧道场景下尤其重要。

### 3.6 用 jstatd 做只读监控

若只需要 `jstat` 级别的数据（各分代大小、GC 次数与耗时、编译统计），`jstatd` 更轻量：

```bash
# 写一个策略文件 jstatd.policy
# JDK 8（含 tools.jar）常见写法：
#   grant codebase "file:${java.home}/../lib/tools.jar" {
#     permission java.security.AllPermission;
#   };
# JDK 9+ 没有 tools.jar，常见写法：
#   grant {
#     permission java.security.AllPermission;
#   };
# 具体内容以所用 JDK 版本为准。

jstatd -J-Djava.security.policy=/opt/app/jstatd.policy -p 1099
```

然后在本地用 `jstat -gcutil <pid>@<host>:<port> 1000` 查看。注意 `jstatd` **功能有限**：不能做堆转储、线程栈、动态修改，也不能用 jvisualvm 的完整界面。

### 3.7 容器环境

在 Docker／Kubernetes 中，JMX 的两个坑会被放大：

- `java.rmi.server.hostname` 要填**容器内 IP 或集群内 Service 名**，而不是宿主机 IP；
- 端口需要显式 `EXPOSE`／`containerPort`，且最好固定 RMI Server 端口，否则 Service 无法转发随机端口。

```bash
# 容器里常见的启动参数
java -Djava.rmi.server.hostname=$(hostname -i) \
     -Dcom.sun.management.jmxremote.port=10101 \
     -Dcom.sun.management.jmxremote.rmi.port=10101 \
     -Dcom.sun.management.jmxremote.ssl=false \
     -Dcom.sun.management.jmxremote.authenticate=true \
     -Dcom.sun.management.jmxremote.password.file=/opt/app/jmx/jmxremote.password \
     -jar your-app.jar
```

更稳妥的做法是在容器里把 hostname 设为 `127.0.0.1`，然后用 `kubectl port-forward` 把端口转到本地（等同于 SSH 隧道）。

## 4. 典型示例

### 4.1 完整启动脚本

```bash
#!/usr/bin/env bash
# start-with-jmx.sh —— 以 JMX 远程监控方式启动应用

APP_JAR="/opt/app/your-app.jar"
SERVER_IP="192.168.2.45"      # 客户端访问本机时使用的地址

JMX_OPT="-Djava.rmi.server.hostname=${SERVER_IP} \
-Dcom.sun.management.jmxremote \
-Dcom.sun.management.jmxremote.port=10101 \
-Dcom.sun.management.jmxremote.rmi.port=10101 \
-Dcom.sun.management.jmxremote.ssl=false \
-Dcom.sun.management.jmxremote.authenticate=false"

# -D 必须写在 -jar 之前
nohup java ${JMX_OPT} -jar "${APP_JAR}" > /opt/app/logs/app.log 2>&1 &
echo "started, pid=$!"
```

验证端口是否真的监听：

```bash
# 服务器上查看
ss -lntp | grep 10101
# 或
netstat -lntp | grep 10101

# 客户端测试连通性
telnet 192.168.2.45 10101
```

### 4.2 用 jconsole 连接

本地执行 `jconsole`，在「远程进程」中填：

```
192.168.2.45:10101
```

若开启了认证，填入用户名／密码；若开启了 SSL，需要指定 `javax.net.ssl.*` 相关属性。

### 4.3 用 jvisualvm 连接

启动 `jvisualvm` → 在左侧 Applications 树的 **Remote** 上右键 → **Add JMX Connection** → 填入：

```
service:jmx:rmi:///jndi/rmi://192.168.2.45:10101/jmxrmi
```

或者直接填 `192.168.2.45:10101`，并在需要时勾选「Use security credentials」。连接成功后即可打开监视、线程、抽样器、Visual GC 等标签页（Visual GC 插件的安装见同目录另一篇笔记）。

### 4.4 用命令行连接

```bash
# jcmd 需在服务器本地执行（JDK 9+ 支持远程 jcmd，取决于版本）
jcmd <pid> VM.flags
jcmd <pid> GC.heap_info

# 本地通过 jstat 查看远端（需远端启动 jstatd）
jstat -gcutil <pid>@192.168.2.45:1099 1000
```

## 5. 常见问题与注意事项

1. **连不上，`Connection refused`**：检查服务是否启动、端口是否监听、防火墙与安全组是否放行。
2. **Registry 连上了但随后超时**：典型是 `java.rmi.server.hostname` 不对或 RMI Server 随机端口被拦。把它设为客户端可达的地址，并固定 RMI Server 端口。
3. **`-D` 写在 `-jar` 后面不生效**：系统属性必须位于 `-jar` 之前（或使用 `-Dkey=value` 放在 JVM 参数区）。
4. **`java.rmi.server.hostname` 填了域名但客户端解析不了**：填 IP 最稳妥；多网卡机器尤其要注意选对网卡地址。
5. **开启认证后启动直接失败**：多半是 `jmxremote.password` 权限过大或属主不对，按要求收紧为属主可读写。
6. **开启 SSL 后客户端连不上**：客户端需导入信任证书，或用 `-Dcom.sun.management.jmxremote.ssl.need.client.auth=false` 关闭双向认证（是否支持以具体版本为准）。
7. **监控本身有开销**：高频采样会消耗 CPU 并可能触发额外 GC，生产环境排查结束后应及时断开连接；JFR（Java Flight Recorder）通常比持续采样更轻量，适合长期采集。
8. **JDK 9+ 的模块系统**：部分深度诊断功能可能需要 `--add-opens` 或额外的 JMX 权限，表现为某些标签页无数据或抛 `AccessDeniedException`；**具体参数以所用 JDK 版本为准**。
9. **不要把 JMX 端口暴露到公网**：`authenticate=false` + `ssl=false` 等于把 JVM 的完全控制权开放出去。至少做到「内网可达 + 认证」，更好的做法是 SSH 隧道或只允许跳板机访问。
10. **`jstatd` 与 JMX Agent 可以并存**，但两者端口不同，注意防火墙规则。
11. **JVM 参数的默认值可能随版本变化**，例如较新的 JDK 已有默认开启部分安全选项的趋势。**所有参数行为以具体 JDK 版本为准**，上线前务必在测试环境验证。

## 6. 生产环境加固清单

在把远程监控用到正式环境之前，逐项确认下面这份清单：

| 检查项 | 要求 | 说明 |
| --- | --- | --- |
| 认证 | 必须开启 | `authenticate=true`，并使用自定义角色而非模板默认账号 |
| 传输加密 | 跨网段必须开启 SSL，内网可信网络可关闭 | 明文 JMX 等同于把内存数据与控制接口暴露出去 |
| 密码文件权限 | 属主可读写（通常 `chmod 600`） | 权限过大时 JVM 会直接启动失败 |
| 监听地址 | 仅内网可达 | 用安全组／防火墙限制来源 IP，避免公网暴露 |
| 端口 | 固定 Registry 与 RMI Server 端口 | 便于防火墙规则与审计 |
| hostname | 填客户端可达的本机地址 | 多网卡、容器环境下最容易配错 |
| 凭据管理 | 密码不入代码仓库、不入日志 | 启动脚本中的密码应来自环境变量或密钥管理 |
| 使用时长 | 排障结束即关闭或断开 | 持续采样有开销，且长期开放的端口是攻击面 |
| 审计 | 记录谁在什么时候连接过 | 可结合跳板机日志或堡垒机 |

## 7. 远程监控能拿到什么、拿不到什么

明确能力边界，能避免在错误的方向上浪费时间：

**JMX 能做到的**：

- 堆与非堆内存使用量、各内存池（Eden、Survivor、Old、Metaspace、CodeCache 等）的大小与占用；
- 各垃圾收集器的累计次数与累计耗时；
- 线程数量、线程栈快照、死锁检测；
- 已加载／已卸载类数量、类加载器情况；
- 操作系统层面的 CPU、物理内存、进程 CPU 占用；
- JIT 编译统计、运行时参数、启动参数与 classpath；
- 主动触发 GC、执行诊断命令（在允许的前提下）。

**JMX 做不到或不适合的**：

- **对象级的泄漏定位**：必须配合堆转储（Heap Dump）分析，JMX 只能告诉你「涨了」，不能告诉你「谁占着」。
- **分配热点与调用栈剖析**：需要 Profiler 或 JFR，JMX 的内存数据是汇总值。
- **细粒度的方法级耗时**：需要采样剖析器，JMX 不提供。
- **无开销的长期监控**：高频轮询 MBean 本身有成本，长期采集应优先考虑 JFR 或指标导出（把 MBean 数据定期写到监控系统）。

因此工程上常见的分工是：**JMX 远程连接用于临时排障与交互式诊断；长期指标采集用「MBean → 指标系统（如 Prometheus 生态的 exporter）」的方式；深度问题靠 JFR 与 Heap Dump**。

## 8. 排障流程速查

遇到「配了 JMX 但连不上」时，按下面的顺序逐条排除，通常几分钟就能定位：

```bash
# 第 1 步：确认 JVM 真的带了 JMX 参数（不是被 -jar 位置问题吃掉）
jcmd <pid> VM.flags | tr ' ' '\n' | grep -i jmx
# 若进程在远端，可用 ps 看启动命令行
ps -ef | grep -i jmxremote

# 第 2 步：确认端口在监听
ss -lntp | grep 10101
# 期望看到 java 进程监听 10101

# 第 3 步：从客户端测连通性
telnet 192.168.2.45 10101
# 或
nc -vz 192.168.2.45 10101

# 第 4 步：确认 hostname 配置与实际网卡地址一致
ip addr show          # 服务器上查看真实 IP
# 客户端 ping 通该 IP 才有意义

# 第 5 步：检查防火墙与安全组
sudo iptables -L -n | grep 10101
sudo firewall-cmd --list-ports
```

判断方向：

- **第 2 步就没有监听** → 参数没生效（`-D` 位置、参数名拼写、JVM 未重启）；
- **第 2 步有监听但第 3 步不通** → 防火墙／安全组拦截；
- **第 3 步通，但 JMX 客户端随后超时** → `java.rmi.server.hostname` 配错，或 RMI Server 随机端口被拦；
- **提示认证失败** → 用户名密码或 `jmxremote.password`／`jmxremote.access` 配置有误；
- **提示 SSL 相关异常** → 双方 SSL 配置不匹配，或证书未被信任。

## 9. 小结

JVM 远程监控的实质是「让目标 JVM 开启 JMX 远程端口，客户端通过 RMI 读取 MBean」。最小可用配置就是本笔记开头的那组参数：`java.rmi.server.hostname` 指定对外地址、`jmxremote.port` 指定端口、`ssl` 与 `authenticate` 先关掉以便调试。要在生产环境稳定使用，必须额外做三件事：**把 hostname 设为客户端可达的地址**、**固定 RMI Server 端口以便防火墙放行**、**开启认证（或改用 SSH 隧道）**。

`-D` 参数要写在 `-jar` 之前、端口要 `ss`/`telnet` 验证、容器里注意 hostname 与端口映射——做到这几点，绝大部分「配了连不上」的问题都能在几分钟内定位。涉及具体属性名与安全默认值时，**以实际使用的 JDK 版本文档为准**。

## 相关笔记

- [gradle 下载](gradle%20%E4%B8%8B%E8%BD%BD.md)
- [gradle环境变量配置](gradle%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E9%85%8D%E7%BD%AE.md)
- [intellij idea-快捷键](intellij%20idea-%E5%BF%AB%E6%8D%B7%E9%94%AE.md)
- [intellij idea-简介](intellij%20idea-%E7%AE%80%E4%BB%8B.md)
- [java-jvm 内存模型](java-jvm%20%E5%86%85%E5%AD%98%E6%A8%A1%E5%9E%8B.md)
