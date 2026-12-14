---
title: Linux<yum离线包>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<yum离线包>

Linux<yum离线包>

方法一:downloadonly插件

1.安装插件

yum -y install yum-download

2.下载httpd软件包到当前文件夹内

yum -y install httpd -downloadonly -downloaddir=./

注：此方法实测阿里云Centos 7.3未找到安装包，可能镜像源没有。

方法二:yum-utils中的yumdownloader

1.安装yum-utils

yum -y install yum-utils

2.使用yumdownloader下载软件包httpd

yumdownloader httpd

注：此方法下载的rpm在当前目录下，也可以根据包名进行find命令查找

***下载包以及其依赖包

sudo yumdownloader ffmpeg-devel --resolve --destdir=/home/ffmpeg

方法三:利用yum的缓存功能

默认情况下,yum在安装软件包后会自动清理软件包,修改配置,使yum不再清理软件包

vim /etc/yum.conf中修改keepcache = 0改为keepcache = 1

/etc/init.d/yum-updatesd restart

yum -y install httpd

这时软件包已经安装下载,目录为/var/cache/yum
