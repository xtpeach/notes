---
title: Sonar<安装>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Sonar<安装>

Sonar<安装>

1.下载

--------------------------------------------------------------------------------

sonar下载地址：http://www.sonarqube.org/downloads/

2.配置

--------------------------------------------------------------------------------

打开mysql，新建一个数据库 sonar，用户/密码： sonar/sonar。

打开sonarqube安装目录下的D:\sonar\sonarqube-5.3\sonarqube-5.3\conf\sonar.properties文件

sonar.jdbc.url=jdbc:mysql://172.16.30.228:3306/qjfsonar?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance
sonar.jdbc.username=sonar

sonar.jdbc.password=sonar
sonar.sorceEncoding=UTF-8
sonar.login=admin
sonar.password=admin

3.启动

--------------------------------------------------------------------------------

选择相应操作系统的对应启动方式：

访问地址：

http://localhost:9000
