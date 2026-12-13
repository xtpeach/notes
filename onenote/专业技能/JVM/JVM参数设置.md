---
title: JVM参数设置
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# JVM参数设置

JVM参数设置

-Duser.timezone=Asia/Shanghai

-Dclient.encoding.override=UTF-8

-Dfile.encoding=UTF-8

-Djava.security.egd=file:/dev/./urandom

-XX:+UnlockExperimentalVMOptions

-XX:+UseCGroupMemoryLimitForHeap

-XX:MaxRAMFraction=1

(-Xms1024m -Xmx1024m -Xmn400m -Xss1M -XX:MetaspaceSize=256M -XX:MaxMetaspaceSize=256M)

-XX:SurvivorRatio=8

-XX:MaxTenuringThreshold=5

-XX:PretenureSizeThreshold=1M

(-XX:SoftRefLRUPolicyMSPerMB=0)

(-XX:-OmitStackTraceInFastThrow)

(-XX:ParallelGCThreads=4)

(-XX:+DisableExplicitGC)

-XX:+ExplicitGCInvokesConcurrent

-XX:+ScavengeBeforeFullGC

-XX:+UseParNewGC

-XX:+UseConcMarkSweepGC

-XX:+UseCMSCompactAtFullCollection

-XX:CMSFullGCsBeforeCompaction=9

(-XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=92)

-XX:+CMSScavengeBeforeRemark

-XX:+CMSParallelInitialMarkEnabled

-XX:+CMSParallelRemarkEnabled

(-XX:+CMSClassUnloadingEnabled)

-XX:+HeapDumpOnOutOfMemoryError

-XX:HeapDumpPath=/var/log/HeapDumpOnOutOfMemoryError/

-XX:+PrintGCDetails

-XX:+PrintGCDateStamps

-XX:+PrintGCTimeStamps

-XX:+PrintHeapAtGC

-XX:+PrintTenuringDistribution

-XX:+PrintGCApplicationConcurrentTime

-XX:+PrintGCApplicationStoppedTime

-XX:+UseGCLogFileRotation

-Xloggc:/var/log/gc.log

-XX:NumberOfGCLogFiles=5

-XX:GCLogFileSize=5M
