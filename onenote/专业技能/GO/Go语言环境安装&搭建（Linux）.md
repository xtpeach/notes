---
title: Go语言环境安装&搭建（Linux）
notebook: 专业技能
section: GO
source: OneNote 本地全文索引导出
---

# Go语言环境安装&搭建（Linux）

Go语言环境安装&搭建（Linux）

1.下载链接：

https://golang.org/dl/

2.链接服务器下载安装包：

wget https://dl.google.com/go/go1.11.2.linux-amd64.tar.gz

3.解压：

gzip -d go1.11.2.linux-amd64.tar.gz

tar -xvf go1.11.2.linux-amd64.tar

4.配置环境变量：

vim /etc/profile

export GOROOT=/usr/go   （你的安装路径）
export PATH=$PATH:$GOROOT/bin

source /etc/profile
