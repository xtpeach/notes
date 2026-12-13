---
title: Docker常用命令
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker常用命令

Docker常用命令

拉取：

docker pull yandex/clickhouse-server:20.8.18.32

docker pull yandex/clickhouse-client:21.2.10.48

导出镜像：

docker save > clickhouse-server.tar yandex/clickhouse-server:20.8.18.32

docker save > clickhouse-client.tar yandex/clickhouse-client:21.2.10.48

导入镜像：

docker load < clickhouse-server.tar

docker load < clickhouse-client.tar

docker run -it ubuntu:22.04 /bin/bash
