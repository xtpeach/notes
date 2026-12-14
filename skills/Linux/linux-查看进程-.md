---
title: Linux<查看进程>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<查看进程>

Linux<查看进程>

1.查看tomcat对应的进程号

ps aux | grep tomcat

ps -ef | grep tomcat

2.查看端口对应的进程号

lsof  -i:9092

3.根据进程号查看对应的信息，比如端口信息

netstat -anop | grep PID
