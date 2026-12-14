---
title: Docker容器启动报错
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker容器启动报错

Docker容器启动报错

docker: Error response from daemon: OCI runtime create failed: container_linux.go:449；container init caused "write /proc/self/attr/keycreate: permission denied"": unknown.

1 问题描述

1.1 报错完整信息

docker: Error response from daemon: OCI runtime create failed: container_linux.go:449；container init caused "write /proc/self/attr/keycreate: permission denied"": unknown.

1

linux环境下使用离线方式（tgz安装包形式）安装docker

使用了docker load < xx.tar导入镜像

输入docker images和docker ps -a显示该镜像已正常导入，且已经通过docker run生成了容器

1.2 报错背景

2 解决措施

如背景以及报错信息与问题描写基本一致，可以考虑如下解决方法

2.1 永久更改

编辑config文件：vi /etc/selinux/config

将SELINUX=enforcing改为SELINUX=disabled

重启服务器

启动docker容器docker start container-id

需要重启服务器，慎重选用：

输入setenforce 0

启动docker容器docker start container-id

2.2 临时更改
