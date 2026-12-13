---
title: JVM<远程监控>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# JVM<远程监控>

JVM<远程监控>

JMX_OPT="-Djava.rmi.server.hostname=192.168.2.45 -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=10101 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false"

java ${JMX_OPT} -jar
