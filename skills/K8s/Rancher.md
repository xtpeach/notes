---
title: Rancher
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# Rancher

Rancher

docker pull rancher/rancher:stable

sudo docker run --privileged -d --restart=unless-stopped -p 80:80 -p 443:443 rancher/rancher:stable

sudo docker run --privileged -d --restart=unless-stopped -p 80:80 -p 443:443 rancher/rancher:v2.5.2
