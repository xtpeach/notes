---
title: Maven<阿里云中央仓库>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<阿里云中央仓库>

Maven<阿里云中央仓库>

修改maven根目录下的conf文件夹中的setting.xml文件

--------------------------------------------------------------------------------

<id>alimaven</id>

<name>aliyun maven</name>

<url>http://maven.aliyun.com/nexus/content/groups/public/</url>

<mirrorOf>central</mirrorOf>

<mirror>

</mirror>

注意：使用 apache 官方的 maven 仓库速度也还可以，有一些包却下载不到，例如 google.guava；整个 google 在国内是不能访问的，但是通过阿里云的 maven 仓库却可以顺利下载到。

或在pom文件中添加

--------------------------------------------------------------------------------

<id>maven-all</id>

<url>http://maven.aliyun.com/nexus/content/groups/public/</url>

<enabled>true</enabled>

<releases>

</releases>

<enabled>true</enabled>

<updatePolicy>always</updatePolicy>

<checksumPolicy>fail</checksumPolicy>

<snapshots>

</snapshots>

<repository>

</repository>

<repositories><!-- 代码库 -->

</repositories>
