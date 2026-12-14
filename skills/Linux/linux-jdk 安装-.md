---
title: Linux<jdk 安装>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<jdk 安装>

Linux<jdk 安装>

1.查看原来安装的jdk

rpm -qa | grep java

rpm -e --nodeps xxxxx

2.解压缩jdk安装包

# 解压缩安装文件

tar -zxvf jdk-8-linux-x64.tar.gz

# 把文件目录拷贝到/usr下

mv jdk1.8.0 /usr/java

3.引入PATH以及JAVA_HOME环境变量

# 编辑/etc/profile文件

vi /etc/profile

# 在末尾添加下面两行

export JAVA_HOME=/usr/java/jdk1.8.0_161

export JRE_HOME=${JAVA_HOME}/jre

export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib

export PATH=${JAVA_HOME}/bin:$PATH

# 当前配置手动触发生效

source /etc/profile

编辑完后，你就可以看到JAVA_HOME的变量了

echo $JAVA_HOME

4.查看安装是否成功

java -version

javac -version

5.修改security文件使得tomcat启动速度加快

vi $JAVA_HOME/jre/lib/security/java.security

securerandom.source=file:/dev/./urandom
