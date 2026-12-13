---
title: k8s使用本地镜像-不拉取远程镜像
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# k8s使用本地镜像-不拉取远程镜像

k8s使用本地镜像-不拉取远程镜像

imagePullPolicy: Never

背景

在机器上使用Dockerfile，打包了自己的镜像，但是没有push到仓库里，想本地直接通过k8s测试一下，但是通过yaml文件创建rc后，一直显示镜像拉取错误。从describe的信息看，k8s一直从远端拉取。

解决方案

实际上，k8s默认会从远端拉取镜像，其配置参数 imagePullPolicy 为Always。所以，如果yaml文件中没有定义那就是使用默认的，因此我们可以通过将该参数显示设置为Never或者IfNotPresent，k8s就会从本地拉取镜像了。

containers:

- name: myweb

image: myweb-image

imagePullPolicy: Never
