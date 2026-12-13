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
