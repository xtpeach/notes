---
title: Linux<固定ip地址>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<固定ip地址>

Linux<固定ip地址>

cd /etc/sysconfig/network-scripts/

TYPE=Ethernet

PROXY_METHOD=none

BROWSER_ONLY=no

BOOTPROTO=static

DEFROUTE=yes

IPV4_FAILURE_FATAL=no

IPV6INIT=yes

IPV6_AUTOCONF=yes

IPV6_DEFROUTE=yes

IPV6_FAILURE_FATAL=no

IPV6_ADDR_GEN_MODE=stable-privacy

NAME=ens33

UUID=4b630cbf-975e-427a-8a95-fa560e8f8ccd

DEVICE=ens33

ONBOOT=yes

IPADDR=192.168.145.160

GATEWAY=192.168.145.2

NETMASK=255.255.255.0

DNS1=8.8.8.8
