---
title: Docker run转 Docker-compose
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker run转 Docker-compose

Docker run转 Docker-compose

composerize docker run -d --privileged -p 80:80 -p 443:443 -v /home/rancher_date:/var/lib/rancher/ -- restart=always --name rancher rancher/rancher:v2.7.0-rc1-linux-amd64
