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

- [tcp - udp](tcp%20-%20udp.md)
- [tcp keep-alive](tcp%20keep-alive.md)
- [tcp rtt 往返时延](tcp%20rtt%20%E5%BE%80%E8%BF%94%E6%97%B6%E5%BB%B6.md)
- [tcpdump -i any host 180.101.46.14](tcpdump%20-i%20any%20host%20180.101.46.14.md)
- [tcp报文时间戳](tcp%E6%8A%A5%E6%96%87%E6%97%B6%E9%97%B4%E6%88%B3.md)
