---
title: GC 参数设置
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# GC 参数设置

GC 参数设置

// 1. 内存大小分配

// - 堆大小

-XX:InitialHeapSize=5368709120

-XX:MaxHeapSize=5368709120

// - 新生代大小

-XX:NewSize=2684354560

-XX:MaxNewSize=2684354560

// -- survivor 大小

-XX:SurvivorRatio=4

// - 方法区大小

-XX:MetaspaceSize=134217728

-XX:MaxMetaspaceSize=268435456

// 2. 垃圾回收器

// - 新生代

-XX:+UseParNewGC

// - 老年代

-XX:+UseConcMarkSweepGC

// -- 允许并发标记，降低标记过程的停顿

-XX:+CMSParallelRemarkEnabled

// -- 并发线程数

-XX:ConcGCThreads=8

// -- 预留空间，超过这个比例就会触发 Full GC，设置过大可能导致 Concurrent Mode Failure，进而触发 Serial Old GC，记得那张图吗？CMS 是可以和 Serial Old 联合使用的，后者作为备选方案

-XX:CMSInitiatingOccupancyFraction=80

// -- 上述情况不触发 GC，而是开启内存碎片整理，合并过程无法并发，时间比较长

-XX:+UseCMSCompactAtFullCollection

// -- 与上面配合使用，执行多少次不压缩的 Full GC 后来一次压缩整理，如果为 0 则表示每次都不压缩

-XX:CMSFullGCsBeforeCompaction=0

// -- 让 CMS 对永久代进行回收

-XX:+CMSClassUnloadingEnabled

// -- 允许触发 Full GC，与 CMS 联合使用（一些 NIO 框架会使用对外内存，显式的调用 System.gc，进而影响服务性能，如果禁用，那么堆外内存就一直无法回收，开启的话，影响性能，于是提供了这个参数和 CMS 配合使用，使得 Full GC 性能更快）

-XX:+ExplicitGCInvokesConcurrent

// 疑问，听说过 TLAB，没听过 PLAB，PLAB 是晋升本地分配缓冲，是垃圾回收清理数据时基于线程分配的分区，应更是用于提升 CMS 效率的一个参数，进阶调优知识

-XX:OldPLABSize=16

// 3. 打印控制

// - 基本控制

-XX:+PrintGCDetails

-XX:+PrintGCDateStamps

-XX:+PrintGCTimeStamps

// - 堆信息（before after）

-XX:+PrintHeapAtGC

// - 年代分布

-XX:+PrintTenuringDistribution

// - 安全点

-XX:+PrintGCApplicationConcurrentTime

-XX:+PrintGCApplicationStoppedTime

// 4. 其他

// - 压缩类指针

-XX:+UseCompressedClassPointers

// - 压缩对象

-XX:+UseCompressedOops
