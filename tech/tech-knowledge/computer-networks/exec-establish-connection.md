---
title: exec 建立连接
notebook: 专业知识
section: 计算机网络
source: OneNote 本地全文索引导出
---

# exec 建立连接

exec 建立连接

exec 8<> /dev/tcp/www.baidu.com/80

echo -e "GET / HTTP/1.0\n" >& 8

cat <& 8

exec 8<& -

## 相关笔记

- [tcp - udp](tcp-vs-udp.md)
- [tcp keep-alive](tcp-keep-alive.md)
- [tcp rtt 往返时延](tcp-rtt.md)
- [tcpdump -i any host 180.101.46.14](tcpdump-capture-host.md)
- [tcp报文时间戳](tcp-packet-timestamp.md)
