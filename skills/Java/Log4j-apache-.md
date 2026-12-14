---
title: Log4j<apache>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Log4j<apache>

Log4j<apache>

log4j

log for java

1.导入jar包

2.配置文件

log4j.rootLogger = info, A, B, C

log4j.rootLogger = [ level ], appendName1, appendName2, …

level：是日志记录的优先级，分为OFF、FATAL、ERROR、WARN、INFO、DEBUG、ALL或者自定义的级别。

log4j建议只使用四个级别，优先级从高到低分别是ERROR、WARN、INFO、DEBUG。通过在这里定义的级别，你可以控制到应用程序中相应级别的日志信息的开关。比如在这里定义了INFO级别，则应用程序中所有DEBUG级别的日志信息将不被打印出来。例如：log4j.rootLogger = info, A, B, C 配置了3个输出的地方，这个名字可以任意（如上面的A），但必须与我们在后面进行的设置名字对应：

log4j.appender.A = org.apache.log4j.ConsoleAppender

此句为定义名为A的输出端是哪种类型，可以是（一下都是等号右侧的值）

org.apache.log4j.ConsoleAppender（控制台）

org.apache.log4j.FileAppender（文件）

org.apache.log4j.DailyRollingFileAppender（每天产生一个日志文件）

org.apache.log4j.RollingFileAppender（文件大小到达指定尺寸的时候产生一个新的文件）

org.apache.log4j.WriterAppender（将日志信息以流格式发送到任意指定的地方）

log4j.appender.A.Target = System.out

此句为定义名为A的输出端的layout是哪种类型，可以是

org.apache.log4j.HTMLLayout（以HTML表格形式布局）

org.apache.log4j.PatternLayout（可以灵活地指定布局模式）

org.apache.log4j.SimpleLayout（包含日志信息的级别和信息字符串）

org.apache.log4j.TTCCLayout（包含日志产生的时间、线程、类别等信息）

log4j.appender.A.layout = org.apache.log4j.PatternLayout

log4j.appender.A.layout.ConversionPattern = %d{yyyy-MM-dd HH:mm:ss,SSS} [%t] [%p] : %l - %m%n

打印参数如下：

%m 输出代码中指定的消息；

%M 输出打印该条日志的方法名；

%p 输出优先级，即DEBUG，INFO，WARN，ERROR，FATAL；

%r 输出自应用启动到输出该log信息耗费的毫秒数；

%c 输出所属的类目，通常就是所在类的全名；

%t 输出产生该日志事件的线程名；

%n 输出一个回车换行符，Windows平台为“rn”，Unix平台为“n”；

%d 输出日志时间点的日期或时间，默认格式为ISO8601，也可以在其后指定格式，比如：%d{yyyy-MM-dd HH:mm:ss,SSS}，输出类似：2017-11-22 22:10:28,921；

%l 输出日志事件的发生位置，及在代码中的行数；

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

log4j.logger.org.apache=INFO

log4j.logger.com.ibatis=INFO

log4j.logger.org.springframework=INFO

log4j.logger.java.sql.ResultSet=INFO

log4j.logger.java.sql.Statement=INFO

log4j.logger.java.sql.Connection=INFO

log4j.logger.java.sql.PreparedStatement = DEBUG
