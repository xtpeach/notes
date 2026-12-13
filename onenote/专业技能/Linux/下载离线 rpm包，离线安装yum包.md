---
title: 下载离线 rpm包，离线安装yum包
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# 下载离线 rpm包，离线安装yum包

下载离线 rpm包，离线安装yum包

下载

yum install -y yum-utils

repotrack ansible

（ansible 是一个软件的名字，例如 nginx）

安装

rpm -ivh *.rpm --force --nodeps

前提：

通常生产环境由于安全原因都无法访问互联网。此时就需要进行离线安装，主要有两种方式：源码编译、rpm包安装。源码编译耗费时间长且缺乏编译环境，所以一般都选择使用离线 rpm 包安装。

必须先下载yum -utils，才可以使用这两个命令。

yum -y install yum-utils

yumdownloader –resolve --destdir=/tmp ansible用于解析所有依赖项并下载软件包

--resolve 下载依赖包

--destdir 指定下载目录

repotrack ansible

区别：

yumdownloader解决了ansible的依赖包，但是无法解决依赖包的依赖包；

repotrack不仅解决了ansible的依赖包，还解决了依赖包和依赖包之间的关系；
