---
title: Docker 执行容器内命令
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker 执行容器内命令

Docker 执行容器内命令

docker exec -it timescaledb psql -U postgres -f /home/db.sql

docker exec ：在运行的容器中执行命令

语法

docker exec [OPTIONS] CONTAINER COMMAND [ARG]

OPTIONS说明：

-d :分离模式: 在后台运行

-i :即使没有附加也保持STDIN 打开

-t :分配一个伪终端
