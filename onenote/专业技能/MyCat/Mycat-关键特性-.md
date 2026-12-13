---
title: Mycat<关键特性>
notebook: 专业技能
section: MyCat
source: OneNote 本地全文索引导出
---

# Mycat<关键特性>

Mycat<关键特性>

关键特性

支持 SQL92标准

支持 MySQL、Oracle、DB2、SQL Server、PostgreSQL 等 DB 的常见 SQL 语法

遵守 Mysql 原生协议，跨语言，跨平台，跨数据库的通用中间件代理。

基于心跳的自动故障切换，支持读写分离，支持 MySQL 主从，以及 galera cluster 集群。

支持 Galera for MySQL 集群，Percona Cluster 或者 MariaDB cluster

基于 Nio 实现，有效管理线程，解决高并发问题。

支持数据的多片自动路由与聚合，支持 sum,count,max 等常用的聚合函数,支持跨库分页。

支持单库内部任意 join，支持跨库2表 join，甚至基于 caltlet 的多表 join。

支持通过全局表，ER 关系的分片策略，实现了高效的多表 join 查询。

支持多租户方案。

支持分布式事务（弱xa）。

支持XA分布式事务（1.6.5）。

支持全局序列号，解决分布式下的主键生成问题。

分片规则丰富，插件化开发，易于扩展。

强大的 web，命令行监控。

支持前端作为 MySQL 通用代理，后端 JDBC 方式支持 Oracle、DB2、SQL Server 、 mongodb 、巨杉。

支持密码加密

支持服务降级

支持 IP 白名单

支持 SQL 黑名单、sql 注入攻击拦截

支持 prepare 预编译指令（1.6）

支持非堆内存(Direct Memory)聚合计算（1.6）

支持 PostgreSQL 的 native 协议（1.6）

支持 mysql 和 oracle 存储过程，out 参数、多结果集返回（1.6）

支持 zookeeper 协调主从切换、zk序列、配置zk化（1.6）

支持库内分表（1.6）

集群基于 ZooKeeper 管理，在线升级，扩容，智能优化，大数据处理（2.0开发版）。
