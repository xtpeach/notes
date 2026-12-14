---
title: Java<安装>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<安装>

Java<安装>

1.JDK下载

--------------------------------------------------------------------------------

登陆 Oracle jdk-downloads 页面，点击 Accept“接受”，之后点击需要下载的jdk版本。

http://www.oracle.com/technetwork/java/javase/downloads/index.html

2.环境变量配置

--------------------------------------------------------------------------------

Windows:（大坑：JAVA_HOME 路径中间不要有空格）

JAVA_HOME

D:\Java\jdk1.8.0_31

Classpath

%JAVA_HOME%\lib

path

%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;

Linux 先删除系统自带安装的 jdk:

rpm -qa | grep java

rpm -e --nodeps …

Linux(/etc/profile):

export JAVA_HOME=/home/jdk1.8.0_171

export JRE_HOME=${JAVA_HOME}/jre

export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib

export PATH=${JAVA_HOME}/bin:$PATH

有的些时候陪完上述 profile 添加就不能使用基础命令了：

export PATH=${JAVA_HOME}/bin:/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/root/bin

3.配置 JAVA_HOME

--------------------------------------------------------------------------------

新建系统变量“JAVA_HOME”指向自己的Java安装路径。

4.配置 Classpath

--------------------------------------------------------------------------------

新建系统变量，指向自己的Java安装路径的lib文件夹。

5.配置 path

--------------------------------------------------------------------------------

编辑系统变量“path”,添加Java安装路径的bin文件夹和Java安装路径的jre\bin路径。
