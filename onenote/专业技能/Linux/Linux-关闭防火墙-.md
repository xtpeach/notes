---
title: Linux<关闭防火墙>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<关闭防火墙>

Linux<关闭防火墙>

关闭防火墙的方法为：

1. 永久性生效

开启：chkconfig iptables on

关闭：chkconfig iptables off

2. 即时生效，重启后失效

开启：service iptables start

关闭：service iptables stop

3.查看防火墙状态

service iptables status

注意：需要使用 root 用户

1:查看防火状态

systemctl status firewalld

service  iptables status

2:暂时关闭防火墙

systemctl stop firewalld

service  iptables stop

3:永久关闭防火墙

systemctl disable firewalld

chkconfig iptables off

4:重启防火墙

systemctl enable firewalld

service iptables restart

5:永久关闭后重启

//暂时还没有试过

chkconfig iptables on
