---
title: redis<安装>
notebook: 专业技能
section: Redis
source: OneNote 本地全文索引导出
---

# redis<安装>

redis<安装>

windows 安装：

--------------------------------------------------------------------------------

下载地址：https://github.com/MSOpenTech/redis/releases。

Redis 支持 32 位和 64 位。这个需要根据你系统平台的实际情况选择，这里我们下载 Redis-x64-xxx.zip压缩包到 C 盘，解压后，将文件夹重新命名为 redis。

运行服务端：

这时候另启一个cmd窗口，原来的不要关闭，不然就无法访问服务端了。

切换到redis目录下运行 redis-cli.exe 。

C:\redis>redis-cli.exe

127.0.0.1:6379> ping

PONG

以上说明我们已经成功安装了redis。

Linux 安装：

--------------------------------------------------------------------------------

1.上传redis包并解压：

>tar -zxvf redis-5.0.3.tar.gz

2.安装redis：

>cd /home/redis/redis-5.0.3

>make

3.修改redis配置：

配置文件位置为：/home/redis/redis-5.0.3/redis.conf

将daemonize属性改为yes（表明需要在后台运行）

若想让其他机器访问该机器redis服务请关闭 127.0.0.1 绑定：

关闭保护模式 protected-mode：

设置密码 requirepass  ：

4.启动redis：

>cd /home/redis/redis-5.0.3/src

>./redis-server /home/redis/redis-5.0.3/redis.conf

5.关闭redis:

>cd /home/redis/redis-5.0.3/src

>./redis-cli shutdown

6.连接redis：
