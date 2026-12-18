---
title: Log4j<apache>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Log4j<apache>

> **一句话**：Log4j 把「记不记（Logger）」「记到哪（Appender）」「记成什么样（Layout）」三件事拆成正交的三个部件，用一份配置文件把日志从 `println` 变成可运维的基础设施。

log4j = log for java，是 Apache 基金会下的 Java 日志框架，也是 Java 生态里历史最悠久、使用最广泛的日志组件之一。早期 Java 项目几乎清一色用 Log4j 1.x；如今新项目更多使用 Log4j 2.x 或 SLF4J + Logback 组合。本文以 **Log4j 1.x（`org.apache.log4j.*`）** 为主线，因为它正是原始笔记中配置示例所用的版本，并在最后补充 Log4j 2 与安全相关的重要说明。

使用 Log4j 的基本两步：

1. 导入 jar 包
2. 配置文件

## 一、背景与核心概念

### 1.1 为什么需要日志框架

在 Log4j 之前，Java 程序员最朴素的日志方式是 `System.out.println`。它的问题是：

- 无法按级别过滤（生产环境想关掉调试信息只能改代码）；
- 无法输出到文件、数据库、邮件等多样目的地；
- 无法控制输出格式（时间、线程、类名、行号）；
- 无法按包/类做细粒度控制；
- 性能开销不可控。

Log4j 的核心设计就是把日志这件事拆成三个正交的关注点：

| 组件 | 英文 | 职责 |
| --- | --- | --- |
| Logger（日志器） | Logger | 决定"这条日志要不要记"（按级别与包名） |
| Appender（输出端） | Appender | 决定"记到哪里"（控制台、文件、邮件、Socket） |
| Layout（布局） | Layout | 决定"记成什么样"（格式、字段顺序） |

三者的关系是：**Logger 收到日志请求 → 级别够格 → 交给所有绑定的 Appender → 每个 Appender 用自己的 Layout 格式化后输出**。

```mermaid
flowchart LR
    APP["业务代码<br/>log.info(...)"] --> L["Logger<br/>按 level 与包名决定记不记"]
    L -->|级别不够| DROP["直接丢弃<br/>不产生格式化开销"]
    L -->|级别够格| A1["Appender A<br/>ConsoleAppender"]
    L --> A2["Appender B<br/>DailyRollingFileAppender"]
    L --> A3["Appender C<br/>Socket / JDBC / SMTP"]
    A1 --> LA["Layout A<br/>PatternLayout"]
    A2 --> LB["Layout B<br/>HTMLLayout"]
    A3 --> LC["Layout C<br/>SimpleLayout"]
    LA --> OUT1["System.out"]
    LB --> OUT2["logs/info.log"]
    LC --> OUT3["远端 / 数据库 / 邮件"]
```

图解说明：

- 三个部件是**正交**的：同一个 Logger 可以同时挂多个 Appender，每个 Appender 又可以用不同 Layout，所以「一条日志同时出现在控制台和文件、格式还不一样」是正常现象。
- 「记不记」只由 Logger 的级别决定，「记成什么样」由 Appender 绑定的 Layout 决定，两者互不影响。
- 级别不够时 Logger 在第一关就返回，Appender 与 Layout 完全不参与——这是日志框架「便宜」的前提，但调用处不能提前做字符串拼接。

### 1.2 日志级别（Level）

Log4j 的级别按优先级**从高到低**排列：

```text
OFF > FATAL > ERROR > WARN > INFO > DEBUG > ALL
```

- `OFF`：关闭所有日志
- `FATAL`：严重错误，导致程序终止
- `ERROR`：错误，但程序可以继续
- `WARN`：警告，潜在问题
- `INFO`：一般信息，里程碑事件
- `DEBUG`：调试细节
- `ALL`：开启所有日志

原笔记中的建议：**log4j 建议只使用四个级别，优先级从高到低分别是 ERROR、WARN、INFO、DEBUG。** 这是因为 FATAL 与 ERROR 语义高度重叠，ALL/OFF 只在特殊场景使用。

级别的判定是"**高于或等于配置的级别才输出**"。例如配置为 `INFO`，那么 `DEBUG` 及其以下不打印，`INFO`、`WARN`、`ERROR`、`FATAL` 都会打印。

```text
                    ┌───────────┐
                    │    OFF    │  关闭一切
                    ├───────────┤
                    │   FATAL   │  程序无法继续
                    ├───────────┤
                    │   ERROR   │  出错但能继续   ← 常用
                    ├───────────┤
                    │   WARN    │  潜在问题       ← 常用
                    ├───────────┤
                    │   INFO    │  里程碑事件     ← 常用
                    ├───────────┤
                    │   DEBUG   │  调试细节       ← 常用
                    ├───────────┤
                    │    ALL    │  开启一切
                    └───────────┘
      越往上越严重、越应该少打；配某个级别 = 「该级别及以上」全部输出
```

图解说明：

- 判定规则是「高于或等于配置级别才输出」，所以配 `INFO` 时 `DEBUG` 被丢弃，而 `INFO`/`WARN`/`ERROR`/`FATAL` 都会输出。
- 金字塔越往上越严重、越应该少打：生产环境通常停在 INFO 或 WARN，排查问题时才临时下探 DEBUG。
- FATAL 与 ERROR 语义高度重叠、ALL/OFF 只在极端场景使用，所以工程上只推荐中间四级。

## 二、配置文件与基本语法

Log4j 1.x 常用的配置方式有三种：

1. `log4j.properties`（最常用，键值对格式）
2. `log4j.xml`（功能更全，如过滤器）
3. 代码中调用 `PropertyConfigurator` / `DOMConfigurator` 手动加载

默认情况下，Log4j 会在 classpath 根目录下找 `log4j.properties`；找不到就输出 `log4j:WARN No appenders could be found for logger`。

```mermaid
flowchart TD
    S["JVM 启动 / 首次取 Logger"] --> Q{"代码里调用了<br/>PropertyConfigurator / DOMConfigurator ?"}
    Q -->|是| C1["按指定路径加载配置文件"]
    Q -->|否| P{"有 -Dlog4j.configuration<br/>系统属性?"}
    P -->|有| C2["按属性指定的 URL 加载"]
    P -->|没有| D{"classpath 根目录有<br/>log4j.properties / log4j.xml ?"}
    D -->|有| C3["自动加载"]
    D -->|没有| W["输出 log4j:WARN<br/>No appenders could be found"]
    C1 --> R["解析成 Logger / Appender / Layout 对象树"]
    C2 --> R
    C3 --> R
    R --> OK["此后所有 log.xxx 调用按配置生效"]
```

图解说明：

- 三条加载路径的优先级：代码显式加载 > `-Dlog4j.configuration` > classpath 自动发现；显式加载之后再次调用即可热更新配置。
- 「找不到配置文件」**不会抛异常中断应用**，只是打印一条 `log4j:WARN` 然后所有日志静默丢弃——「日志突然全没了」要先查这条警告。
- 配置解析发生在启动期，是应用里较重的一次 IO；单元测试里频繁重建配置会明显拖慢用例。

### 2.1 rootLogger

```properties
log4j.rootLogger = info, A, B, C
```

通用格式：

```properties
log4j.rootLogger = [ level ], appendName1, appendName2, …
```

- `level`：日志记录的优先级，分为 OFF、FATAL、ERROR、WARN、INFO、DEBUG、ALL 或者自定义的级别。
- 后面跟的是**输出端（Appender）的名字**，名字可以任意取（如上面的 A、B、C），但必须与后面进行的设置名字对应。

通过在这里定义的级别，你可以控制到应用程序中相应级别的日志信息的开关。比如在这里定义了 INFO 级别，则应用程序中所有 DEBUG 级别的日志信息将不被打印出来。例如：`log4j.rootLogger = info, A, B, C` 配置了 3 个输出的地方，这个名字可以任意（如上面的 A），但必须与我们在后面进行的设置名字对应。

### 2.2 Appender 类型

```properties
log4j.appender.A = org.apache.log4j.ConsoleAppender
```

此句为定义名为 A 的输出端是哪种类型，可以是（一下都是等号右侧的值）：

| Appender 类 | 说明 |
| --- | --- |
| `org.apache.log4j.ConsoleAppender` | 控制台 |
| `org.apache.log4j.FileAppender` | 文件 |
| `org.apache.log4j.DailyRollingFileAppender` | 每天产生一个日志文件 |
| `org.apache.log4j.RollingFileAppender` | 文件大小到达指定尺寸的时候产生一个新的文件 |
| `org.apache.log4j.WriterAppender` | 将日志信息以流格式发送到任意指定的地方 |

此外 Log4j 1.x 还有 `org.apache.log4j.net.SocketAppender`（发到远端）、`org.apache.log4j.jdbc.JDBCAppender`（写数据库）、`org.apache.log4j.net.SMTPAppender`（发邮件）等，**具体可用类与配置项以具体版本为准**。

### 2.3 Target

```properties
log4j.appender.A.Target = System.out
```

指定控制台输出到标准输出（`System.out`）还是标准错误（`System.err`）。日志通常输出到 `System.err`，避免与业务正常输出混在一起。

### 2.4 Layout 类型

原笔记中这一句的注释有笔误（写的是"此句为定义名为A的输出端的layout是哪种类型"，但 `Target` 实际是输出目标；layout 的定义在下面那条），实际含义是"定义名为 A 的输出端使用哪种布局"。

Log4j 1.x 提供的 Layout 可以是：

| Layout 类 | 说明 |
| --- | --- |
| `org.apache.log4j.HTMLLayout` | 以 HTML 表格形式布局 |
| `org.apache.log4j.PatternLayout` | 可以灵活地指定布局模式 |
| `org.apache.log4j.SimpleLayout` | 包含日志信息的级别和信息字符串 |
| `org.apache.log4j.TTCCLayout` | 包含日志产生的时间、线程、类别等信息 |

实际开发中几乎都用 `PatternLayout`，因为它可以自由拼装字段：

```properties
log4j.appender.A.layout = org.apache.log4j.PatternLayout
log4j.appender.A.layout.ConversionPattern = %d{yyyy-MM-dd HH:mm:ss,SSS} [%t] [%p] : %l - %m%n
```

### 2.5 ConversionPattern 打印参数

PatternLayout 的转换符说明如下（这是原笔记的完整清单）：

| 转换符 | 含义 |
| --- | --- |
| `%m` | 输出代码中指定的消息 |
| `%M` | 输出打印该条日志的方法名 |
| `%p` | 输出优先级，即 DEBUG，INFO，WARN，ERROR，FATAL |
| `%r` | 输出自应用启动到输出该 log 信息耗费的毫秒数 |
| `%c` | 输出所属的类目，通常就是所在类的全名 |
| `%t` | 输出产生该日志事件的线程名 |
| `%n` | 输出一个回车换行符，Windows 平台为 `\r\n`，Unix 平台为 `\n` |
| `%d` | 输出日志时间点的日期或时间，默认格式为 ISO8601，也可以在其后指定格式，比如 `%d{yyyy-MM-dd HH:mm:ss,SSS}`，输出类似 `2017-11-22 22:10:28,921` |
| `%l` | 输出日志事件的发生位置，及在代码中的行数 |

补充几个实用但原笔记未列出的转换符（Log4j 1.x 通用）：

| 转换符 | 含义 |
| --- | --- |
| `%C` | 输出类名（**性能开销大，慎用**） |
| `%L` | 输出行号（**性能开销大，慎用**） |
| `%F` | 输出文件名（**性能开销大，慎用**） |
| `%x` | 输出与当前线程关联的 NDC（Nested Diagnostic Context） |
| `%X{key}` | 输出 MDC 中指定 key 的值 |
| `%%` | 输出一个 `%` 字符 |

注意 `%l`、`%C`、`%L`、`%F` 都需要遍历调用栈才能拿到信息，**在高频日志路径上会明显拖慢性能**，生产环境建议只保留 `%l` 或干脆用 `%c` 代替。

用原笔记的 pattern 举例，输出一行日志：

```text
2017-11-22 22:10:28,921 [main] [INFO] : com.example.Demo.main(Demo.java:12) - 应用启动完成
```

拆解：`%d{...}` = 时间，`[%t]` = 线程名 main，`[%p]` = 级别 INFO，`%l` = 类.方法(文件:行号)，`%m` = 消息，`%n` = 换行。

## 三、完整配置示例（多级别分文件输出）

下面是原笔记给出的完整配置：按 DEBUG / INFO / WARN / ERROR 四个级别分别写不同文件，外加一个控制台输出。

```properties
log4j.rootLogger=DEBUG,INFO,WARN,ERROR,CONSOLE

#DEBUG
log4j.appender.DEBUG=org.apache.log4j.DailyRollingFileAppender
log4j.appender.DEBUG.Threshold=DEBUG
log4j.appender.DEBUG.file=${webApp.root}/logs/debug/debug.log
log4j.appender.DEBUG.DatePattern='_'yyyy-MM-dd'.log'
log4j.appender.DEBUG.Encoding=UTF-8
log4j.appender.DEBUG.layout=org.apache.log4j.PatternLayout
log4j.appender.DEBUG.layout.ConversionPattern=%d{yyyy-MM-dd HH\:mm\:ss,SSS} [%p][%t] method\:%l%n  -  %m%n

#INFO
log4j.appender.INFO=org.apache.log4j.DailyRollingFileAppender
log4j.appender.INFO.Threshold=INFO
log4j.appender.INFO.file=${webApp.root}/logs/info/info.log
log4j.appender.INFO.DatePattern='_'yyyy-MM-dd'.log'
log4j.appender.INFO.Encoding=UTF-8
log4j.appender.INFO.layout=org.apache.log4j.PatternLayout
log4j.appender.INFO.layout.ConversionPattern=%d{yyyy-MM-dd HH\:mm\:ss,SSS} [%p][%t] method\:%l%n  -  %m%n

#WARN
log4j.appender.WARN=org.apache.log4j.DailyRollingFileAppender
log4j.appender.WARN.Threshold=WARN
log4j.appender.WARN.file=${webApp.root}/logs/warn/warn.log
log4j.appender.WARN.DatePattern='_'yyyy-MM-dd'.log'
log4j.appender.WARN.Encoding=UTF-8
log4j.appender.WARN.layout=org.apache.log4j.PatternLayout
log4j.appender.WARN.layout.ConversionPattern=%d{yyyy-MM-dd HH\:mm\:ss,SSS} [%p][%t] method\:%l%n  -  %m%n

#ERROR
log4j.appender.ERROR=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ERROR.Threshold=ERROR
log4j.appender.ERROR.file=${webApp.root}/logs/error/error.log
log4j.appender.ERROR.DatePattern='_'yyyy-MM-dd'.log'
log4j.appender.ERROR.Encoding=UTF-8
log4j.appender.ERROR.layout=org.apache.log4j.PatternLayout
log4j.appender.ERROR.layout.ConversionPattern=%d{yyyy-MM-dd HH\:mm\:ss,SSS} [%p][%t] method\:%l%n  -  %m%n

#CONSOLE
log4j.appender.CONSOLE=org.apache.log4j.ConsoleAppender
log4j.appender.CONSOLE.Target=System.out
log4j.appender.CONSOLE.layout=org.apache.log4j.PatternLayout
log4j.appender.CONSOLE.layout.ConversionPattern=%d{yyyy-MM-dd HH\:mm\:ss,SSS} [%p][%t] method\:%l%n  -  %m%n
```

### 3.1 逐项解读

- `log4j.rootLogger=DEBUG,INFO,WARN,ERROR,CONSOLE`：根日志器级别为 DEBUG（最低，即全开），并挂载 5 个输出端。**注意 Appender 名与级别名同名只是巧合**，它们是两个独立概念。
- `log4j.appender.X.Threshold=LEVEL`：**Appender 级别的二次过滤**。rootLogger 是"总闸"，Threshold 是"分闸"。例如 rootLogger 是 DEBUG，但 `WARN` 这个 appender 的 Threshold 是 WARN，那么只有 WARN 及以上级别的日志会写进 warn.log。
  - 关键细节：`INFO` appender 的 Threshold=INFO 意味着 **INFO、WARN、ERROR、FATAL 都会进 info.log**，不是"只有 INFO"。所以这套配置会出现**日志重复落盘**（一条 ERROR 会同时写进 info.log、warn.log、error.log）。如果希望严格隔离，需要额外配 `Filter`（如 `LevelMatchFilter` / `LevelRangeFilter`），**具体可用 Filter 类与参数以具体版本为准**。
- `log4j.appender.X.file`：日志文件路径。`${webApp.root}` 是 Web 容器注入的系统属性（Tomcat/WebLogic 会在启动时设置），普通 Java 应用里没有这个变量，需要自己改成实际路径或用 `-DwebApp.root=...` 传入。
- `log4j.appender.X.DatePattern='_'yyyy-MM-dd'.log'`：按天滚动的后缀。午夜后 `debug.log` 会被重命名为 `debug.log_2026-12-13.log` 之类（**实际命名规则由 DatePattern 决定，且与 DailyRollingFileAppender 的实现细节有关，以具体版本为准**）。
- `log4j.appender.X.Encoding=UTF-8`：写文件的字符编码。不指定时用平台默认编码，中文日志在跨平台迁移时容易乱码。
- `ConversionPattern` 中的 `\:`、`\n` 是 **properties 文件的转义**：`:` 和 `=` 在 properties 里是键值分隔符，所以出现在值里要转义。写成 `\\:` 也可（properties 解析时 `\:` 等价于 `:`）。
- 该 pattern 用了 `%l`（含行号），每条日志都要抓栈，**吞吐高的服务要注意性能**。

```text
一条 ERROR 日志经过的关卡（对应上面的示例配置）

  log.error(...)
        │
        ▼
  rootLogger 级别 = DEBUG  ──► 通过（DEBUG 已是最低的常用级别）
        │
        ├──► CONSOLE appender（无 Threshold）──► 控制台      ✔
        ├──► DEBUG   appender  Threshold=DEBUG ──► debug.log  ✔
        ├──► INFO    appender  Threshold=INFO  ──► info.log   ✔
        ├──► WARN    appender  Threshold=WARN  ──► warn.log   ✔
        └──► ERROR   appender  Threshold=ERROR ──► error.log  ✔

  结论：一条 ERROR 会写进 4 个文件 + 控制台 = 日志重复落盘
  要严格隔离必须加 Filter（LevelMatchFilter / LevelRangeFilter），以具体版本为准
```

图解说明：

- rootLogger 是「总闸」，Appender 的 Threshold 是「分闸」，两级都通过才真正写出。
- Threshold 用的是「高于等于」语义而不是「等于」，所以按级别分文件一定会重复，这是磁盘被日志撑爆最常见的原因。
- 真要「只收某一个级别」，得靠 Filter 而不是 Threshold。

### 3.2 按包名细粒度控制

```properties
log4j.logger.org.apache=INFO
log4j.logger.com.ibatis=INFO
log4j.logger.org.springframework=INFO
log4j.logger.java.sql.ResultSet=INFO
log4j.logger.java.sql.Statement=INFO
log4j.logger.java.sql.Connection=INFO
log4j.logger.java.sql.PreparedStatement=DEBUG
```

`log4j.logger.<包名>=<级别>` 为某个包（或类）单独设置级别，**优先级高于 rootLogger**，且遵循**就近匹配**（最长前缀匹配）。

含义：

- 第三方框架（Apache 组件、Spring、iBATIS）的日志压到 INFO，减少噪音；
- JDBC 相关（`java.sql.*`）默认压到 INFO，避免每条 SQL 都刷屏；
- `PreparedStatement` 单独开 DEBUG，便于排查 SQL 参数问题——需要时把它临时改成 DEBUG 就能看到绑定的参数值。

## 四、Java 代码用法

### 4.1 获取 Logger 与打日志

```java
import org.apache.log4j.Logger;

public class Demo {
    // 约定：Logger 声明为 private static final，名字用当前类
    private static final Logger log = Logger.getLogger(Demo.class);

    public static void main(String[] args) {
        log.debug("调试信息：进入 main");
        log.info("应用启动完成");
        log.warn("配置项使用了默认值");
        log.error("业务处理失败", new RuntimeException("模拟异常"));

        // 字符串拼接会无条件执行，高频路径应使用 isDebugEnabled 保护
        if (log.isDebugEnabled()) {
            log.debug("详细数据: " + buildExpensiveString());
        }

        // 用占位符方式（Log4j 1.x 没有 SLF4J 的 {} 语法，需自行拼接）
        log.info("用户 " + userId + " 登录成功");
    }

    private static String buildExpensiveString() {
        return "...";
    }
}
```

```mermaid
sequenceDiagram
    participant B as 业务代码
    participant L as Logger
    participant A as Appender
    participant Y as Layout
    participant O as 输出目标
    B->>L: log.info("应用启动完成")
    L->>L: 级别判定（配置级别不高于 INFO ?）
    alt 级别不够
        L-->>B: 直接返回，不产生格式化开销
    else 级别够格
        L->>A: 生成 LoggingEvent 并分发给所有绑定的 Appender
        A->>A: Threshold 二次过滤
        A->>Y: 交给绑定的 Layout
        Y->>Y: 按 ConversionPattern 拼串<br/>(%l / %C / %L / %F 需抓调用栈)
        Y->>O: 写出（控制台 / 文件 / 网络）
    end
```

图解说明：

- 级别不够时 Logger 在第一关就返回，Appender 与 Layout 完全不参与——前提是调用处没有先做字符串拼接。
- 一旦级别通过，成本主要落在 Layout 的 pattern 拼串上，其中 `%l`/`%C`/`%L`/`%F` 需要遍历调用栈，是最贵的一项。
- Appender 的 Threshold 是第二道闸，「Logger 开得低 + Appender Threshold 高」是最省 IO 的组合。

### 4.2 加载外部配置文件

```java
import org.apache.log4j.PropertyConfigurator;
import org.apache.log4j.xml.DOMConfigurator;

// 加载 properties 配置
PropertyConfigurator.configure("config/log4j.properties");

// 或加载 xml 配置
DOMConfigurator.configure("config/log4j.xml");
```

也可以在启动参数里指定：

```bash
java -Dlog4j.configuration=file:./config/log4j.properties com.example.Demo
```

### 4.3 MDC：给日志加上下文字段

MDC（Mapped Diagnostic Context）可以把 traceId、userId 之类上下文放进当前线程，日志 pattern 里用 `%X{key}` 取出来，在多线程/异步场景排查问题时非常有用。

```java
import org.apache.log4j.MDC;

MDC.put("traceId", "abc-123");
log.info("处理订单");   // pattern 里配 %X{traceId} 即可输出
MDC.remove("traceId"); // 必须清理，否则线程池复用会串数据
```

## 五、Log4j 2 与现代替代方案

Log4j 1.x 已经**停止维护（EOL）**，官方明确不建议新项目使用。目前主流选择：

| 方案 | 说明 |
| --- | --- |
| Log4j 2.x | 重新设计的版本，配置文件通常是 `log4j2.xml`，API 为 `org.apache.logging.log4j.*`，支持异步日志、Lambda 延迟求值 |
| SLF4J + Logback | SLF4J 是日志**门面（Facade）**，Logback 是实现；`logback.xml` 配置；Spring Boot 默认组合 |
| SLF4J + Log4j 2 | 门面 + 高性能实现，常见于大吞吐服务 |

用 SLF4J 门面最大的好处是**实现可替换**：业务代码只依赖 `org.slf4j.Logger`，底层换成 Logback 还是 Log4j 2 都不用改代码。

```mermaid
mindmap
  root((Java 日志选型))
    日志门面
      SLF4J
        业务代码只依赖 API
        实现可替换
      commons-logging
        历史遗留
    实现
      Logback
        Spring Boot 默认
        logback.xml
      Log4j 2
        异步日志
        Lambda 延迟求值
        注意 Log4Shell
      Log4j 1.x
        已 EOL
        存在未修复漏洞
    桥接与绑定
      logback-classic
      log4j-slf4j-impl
      jul-to-slf4j
```

图解说明：

- 门面（SLF4J）与实现（Logback / Log4j 2）是两层：业务代码只 import `org.slf4j.Logger`，换实现不改代码。
- 同一个项目里混进多个绑定实现时，会出现「日志打两遍」或「绑定到错误的实现」，用 `mvn dependency:tree` 查绑定。
- Log4j 1.x 已 EOL 且有未修复的安全问题，只应在维护老项目时保留；新项目直接选 SLF4J + Logback / Log4j 2。

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

private static final Logger log = LoggerFactory.getLogger(Demo.class);

log.info("用户 {} 登录成功", userId);   // SLF4J 支持 {} 占位符，参数为 null 时才拼接
log.error("业务处理失败", e);
```

### 5.1 安全提醒（重要）

- **Log4j 2 的远程代码执行漏洞（CVE-2021-44228，俗称 Log4Shell）**：由日志消息中的 JNDI Lookup（如 `${jndi:ldap://...}`）触发，影响 Log4j 2.0-beta9 ~ 2.14.1。**修复方式是升级到 2.17.1 及以上版本**（2.17.0 仍有后续 CVE-2021-45105/CVE-2021-44832），临时缓解可设置 `log4j2.formatMsgNoLookups=true` 或 `-Dlog4j2.formatMsgNoLookups=true`，并移除 `JndiLookup` 类。
- **Log4j 1.x 也有安全风险**：`SocketServer` 反序列化（CVE-2019-17571）、`JMSAppender`（CVE-2021-4104）等。Log4j 1.x 已 EOL，**不会再有官方修复**，应尽快迁移。
- 通用原则：**绝不要把不可信输入直接拼进日志消息**；日志框架配置里关闭不必要的 lookup、禁用 JNDI 相关 Appender。

**具体受影响的版本范围与修复版本请以官方安全公告为准**，不要依赖二手资料。

## 六、常见问题与注意事项

1. **`log4j:WARN No appenders could be found for logger`**：classpath 下没找到 `log4j.properties`/`log4j.xml`，或路径放错了。确认配置文件在编译产物的 classpath 根目录（或显式用 `PropertyConfigurator.configure` 加载）。

2. **中文日志乱码**：多为文件编码问题。检查 `log4j.appender.X.Encoding=UTF-8`，并确保源码文件与控制台编码一致（Windows 控制台可用 `chcp 65001`）。

3. **日志文件没有生成**：
   - `File` 属性大小写（properties 是大小写敏感的，`file` 和 `File` 在不同版本行为不同，**以具体版本为准**，建议统一用官方文档写法）；
   - 目录不存在且 Appender 不会自动创建多层目录；
   - 路径里的 `${webApp.root}` 系统属性未设置。

4. **日志量爆炸 / 磁盘写满**：按天滚动不等于按大小限流。`DailyRollingFileAppender` 只按时间滚动，不限制单文件大小。需要按大小滚动并保留 N 个备份时用 `RollingFileAppender`（配 `MaxFileSize`、`MaxBackupIndex`）。

5. **`%l`/`%C`/`%L`/`%F` 拖慢性能**：这些转换符需要抓取调用栈，生产环境高频日志路径上应避免。

6. **日志重复输出**：同一个类被加载两次（比如重复的 jar），或多个 Appender 的 Threshold 重叠（如上面示例）。用 `mvn dependency:tree` 排查重复依赖。

7. **异步/线程池场景 MDC 串数据**：MDC 基于 ThreadLocal，线程池复用线程时必须在线程任务结束时 `MDC.clear()`。

8. **不要在生产环境开 DEBUG**：DEBUG 可能打印敏感信息（密码、身份证、token）并造成 IO 压力。生产默认 INFO 或 WARN，排查问题时临时动态调级别。

## 七、Log4j 2 配置示例

Log4j 2 的配置文件默认是 `log4j2.xml`（放在 classpath 根目录），API 是 `org.apache.logging.log4j.*`。语法与 1.x 完全不同，采用了 `<Appenders>` / `<Loggers>` 的树形结构。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- status 是 Log4j 2 自身内部日志的级别，不是业务日志级别 -->
<Configuration status="WARN">

    <Properties>
        <Property name="LOG_PATTERN">%d{yyyy-MM-dd HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n</Property>
        <Property name="LOG_DIR">${sys:log.dir:-./logs}</Property>
    </Properties>

    <Appenders>
        <!-- 控制台 -->
        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout pattern="${LOG_PATTERN}"/>
        </Console>

        <!-- 按天 + 按大小滚动 -->
        <RollingFile name="RollingFile"
                     fileName="${LOG_DIR}/app.log"
                     filePattern="${LOG_DIR}/app-%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="${LOG_PATTERN}"/>
            <Policies>
                <!-- 每天滚动一次 -->
                <TimeBasedTriggeringPolicy interval="1" modulate="true"/>
                <!-- 单文件超过 100MB 也滚动 -->
                <SizeBasedTriggeringPolicy size="100MB"/>
            </Policies>
            <!-- 最多保留 30 个归档文件 -->
            <DefaultRolloverStrategy max="30"/>
        </RollingFile>

        <!-- 异步 Appender：日志先入队，由后台线程写盘 -->
        <Async name="AsyncFile" bufferSize="8192">
            <AppenderRef ref="RollingFile"/>
        </Async>
    </Appenders>

    <Loggers>
        <!-- 第三方框架降噪 -->
        <Logger name="org.springframework" level="WARN"/>
        <Logger name="java.sql.PreparedStatement" level="DEBUG"/>

        <!-- 根 Logger -->
        <Root level="INFO">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="AsyncFile"/>
        </Root>
    </Loggers>
</Configuration>
```

关键概念对比：

| Log4j 1.x | Log4j 2 |
| --- | --- |
| `log4j.rootLogger=INFO,A` | `<Root level="INFO"><AppenderRef ref="A"/></Root>` |
| `log4j.appender.A=...` | `<Appenders><Console name="A">...</Console></Appenders>` |
| `log4j.appender.A.Threshold` | Appender 内的 `<ThresholdFilter level="WARN"/>` |
| `log4j.logger.com.foo=DEBUG` | `<Logger name="com.foo" level="DEBUG"/>` |
| `DailyRollingFileAppender` | `RollingFile` + `TimeBasedTriggeringPolicy` |
| 无内置异步（需 AsyncAppender） | 原生异步 Logger（`AsyncLogger` / `AsyncRoot`）与异步 Appender |

代码用法：

```java
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

public class Demo2 {
    private static final Logger log = LogManager.getLogger(Demo2.class);

    public static void main(String[] args) {
        log.info("用户 {} 登录成功", "banseon");   // Log4j 2 支持 {} 占位符
        log.error("业务处理失败", new RuntimeException("模拟异常"));
        // Lambda 延迟求值：参数里的开销只在 level 满足时才发生
        log.debug("详细数据: {}", () -> buildExpensiveString());
    }

    private static String buildExpensiveString() { return "..."; }
}
```

**注意**：`log.error(msg, throwable)` 这种两参数形式，第二个参数是 Throwable 时会被识别为异常而不是格式化参数，堆栈才会正常打印。写成 `log.error("失败: {}", e)` 反而会丢失堆栈。

## 八、性能与运维实践

### 8.1 日志性能开销

日志框架的开销主要来自三处：

1. **格式化**：pattern 越复杂越慢。`%l`、`%C`、`%L`、`%F` 需要抓调用栈，是最贵的转换符。
2. **字符串拼接**：`log.debug("x=" + a + ", y=" + b)` 无论级别是否开启都会先做拼接。应该用 `isDebugEnabled()` 保护，或使用 SLF4J/Log4j 2 的 `{}` 占位符 / Lambda 延迟求值。
3. **IO**：同步写盘会把业务线程阻塞在 write 上。高吞吐场景应使用异步 Appender / 异步 Logger。

优化清单：

```java
// 差：字符串无条件拼接 + 抓栈
log.debug("detail: " + expensive());
// 好：isXxxEnabled 保护
if (log.isDebugEnabled()) { log.debug("detail: " + expensive()); }
// 更好：SLF4J 占位符（参数为 null 时不拼接）
log.debug("detail: {}", expensive());
// 最好：Lambda 延迟求值（Log4j 2 / SLF4J 2 部分支持）
log.debug("detail: {}", () -> expensive());
```

```mermaid
flowchart TD
    S["要打一条日志"] --> Q1{"这条级别会被输出吗?<br/>isDebugEnabled()"}
    Q1 -->|不会| E1["什么都不做<br/>前提：参数没有提前拼接"]
    Q1 -->|会| Q2{"要不要动态字符串 / 抓栈?"}
    Q2 -->|要| E2["用 {} 占位符或 Lambda 延迟求值<br/>避免无条件调用 expensive()"]
    Q2 -->|不要| Q3{"吞吐高不高?"}
    Q3 -->|一般| E3["同步 Appender 即可"]
    Q3 -->|高| E4["异步 Appender / AsyncLogger<br/>业务线程只入队"]
    E4 --> E5["注意队列满的丢弃策略<br/>与进程退出前的 flush"]
```

图解说明：

- 优化第一原则不是「少打日志」，而是**让不该打的那条日志尽早失败**（`isXxxEnabled` 或延迟求值）。
- 异步日志把写盘从业务线程挪到后台线程，代价是进程被 kill 时队列里的日志会丢，需要正确的 shutdown hook。
- pattern 里每多一个抓栈转换符（`%l`/`%C`/`%L`/`%F`），成本按条计，高频路径应全部去掉。

### 8.2 动态调整日志级别

生产环境排查问题时不想重启应用，需要能动态调级别。

Log4j 1.x：

```java
import org.apache.log4j.Level;
import org.apache.log4j.LogManager;

// 把 com.example 包的级别临时调成 DEBUG
LogManager.getLogger("com.example").setLevel(Level.DEBUG);
// 恢复
LogManager.getLogger("com.example").setLevel(Level.INFO);
```

Log4j 2：

```java
import org.apache.logging.log4j.core.config.Configurator;

// 直接改配置中心的 Logger 级别
Configurator.setLevel("com.example", org.apache.logging.log4j.Level.DEBUG);
// 重新加载配置文件
Configurator.reconfigure();
```

也可以通过 JMX 或 Spring Boot Actuator 的 `/actuator/loggers/{name}` 端点在线修改（**端点路径与可用性以具体版本为准**）。

### 8.3 日志安全与合规

1. **敏感信息脱敏**：密码、token、身份证、银行卡、手机号不应原样进日志。可以在 Layout 里加自定义脱敏规则，或在打日志前统一处理。
2. **不要打印完整请求体/响应体**：体积大且可能含隐私数据。
3. **日志注入**：用户输入里的换行符可以伪造日志行（log forging），应做转义或使用结构化日志（JSON）。
4. **保留期限与轮转**：用 `RollingFileAppender`（1.x）或 `RollingFile` + `DefaultRolloverStrategy`（2.x）限制磁盘占用，避免"日志写满磁盘"。
5. **异常堆栈不要重复打印**：在 catch 里 `log.error` 后又 `throw`，会导致同一异常被多层重复记录。约定"只在最外层记录一次"或"记录后包装再抛"。

## 九、小结

- Log4j = log for java，三大核心组件：**Logger（记不记）、Appender（记到哪）、Layout（记成什么样）**。
- 级别优先级：`OFF > FATAL > ERROR > WARN > INFO > DEBUG > ALL`，实际只用 ERROR/WARN/INFO/DEBUG 四级。
- 配置核心是 `log4j.rootLogger = [level], appender1, appender2`，Appender 名可任意但必须与后续设置对应。
- 常用 Appender：ConsoleAppender、FileAppender、DailyRollingFileAppender、RollingFileAppender、WriterAppender。
- 常用 Layout：PatternLayout、SimpleLayout、HTMLLayout、TTCCLayout。
- `Threshold` 是 Appender 级的二次过滤，注意它"高于等于"的语义会造成多文件重复落盘。
- 用 `log4j.logger.<包名>=<级别>` 做包级细粒度控制，就近匹配优先于 rootLogger。
- Log4j 1.x 已 EOL 且存在未修复的安全问题，新项目应选 **SLF4J 门面 + Logback/Log4j 2**；若用 Log4j 2，务必升级到已修复 Log4Shell 的版本。**版本与参数细节以具体版本为准。**

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
