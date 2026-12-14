---
title: Linux<Redis安装和部署>
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Linux<Redis安装和部署>

Linux<Redis安装和部署>

1.上传redis包并解压：

>tar -zxvf redis-5.0.3.tar.gz

2.安装redis：

>cd /home/redis/redis-5.0.3

>make

修改redis配置：

配置文件位置为：/home/redis/redis-5.0.3/redis.conf

将daemonize属性改为yes（表明需要在后台运行）

若想让其他机器访问该机器redis服务请关闭 127.0.0.1 绑定：

关闭保护模式 protected-mode：

设置密码 requirepass  ：

3.启动redis：

>cd /home/redis/redis-5.0.3/src

>./redis-server /home/redis/redis-5.0.3/redis.conf

4.关闭redis:

>cd /home/redis/redis-5.0.3/src

>./redis-cli shutdown

连接redis：
