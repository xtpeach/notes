---
title: ElasticSearch 环境安装（Linux）
notebook: 专业技能
section: Elasticsearch
source: OneNote 本地全文索引导出
---

# ElasticSearch 环境安装（Linux）

ElasticSearch 环境安装（Linux）

1.Elasticsearch下载地址：

https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.1.1-linux-x86_64.tar.gz

2.解压elasticsearch-7.1.1-linux-x86_64.tar.gz到/usr/local/目录：

tar -avxf elasticsearch-7.1.1-linux-x86_64.tar.gz -C /usr/local/

3.进入解压后的elasticsearch目录：

（1）新建data目录：

mkdir data

（2）修改config/elasticsearch.yml：

vim config/elasticsearch.yml

取消下列项注释并修改：
