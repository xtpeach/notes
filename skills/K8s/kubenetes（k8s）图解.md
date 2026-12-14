---
title: Kubenetes（K8S）图解
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# Kubenetes（K8S）图解

Kubenetes（K8S）图解

Pod 容器组 是一个k8s中一个抽象的概念，用于存放一组 container（可包含一个或多个 container 容器，即图上正方体)，以及这些 container （容器）的一些共享资源。这些资源包括：

共享存储，称为卷(Volumes)，即图上紫色圆柱

网络，每个 Pod（容器组）在集群中有个唯一的 IP，pod（容器组）中的 container（容器）共享该IP地址

container（容器）的基本信息，例如容器的镜像版本，对外暴露的端口等
