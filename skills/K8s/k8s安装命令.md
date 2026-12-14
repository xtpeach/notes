---
title: k8s安装命令
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# k8s安装命令

k8s安装命令

# 【查看操作系统版本】

# 在 master 节点和 worker 节点都要执行

cat /etc/redhat-release

# 此处 hostname 的输出将会是该机器在 Kubernetes 集群中的节点名字

# 不能使用 localhost 作为节点的名字

hostname

# 请使用 lscpu 命令，核对 CPU 信息

# Architecture: x86_64    本安装文档不支持 arm 架构

# CPU(s):       2         CPU 内核数量不能低于 2

lscpu

# 【重要：需要修改hostname】

# 修改 hostname

# ****【注意这里要修改！】****

hostnamectl set-hostname your-new-host-name

# ****************************

# 查看修改结果

hostnamectl status

# 设置 hostname 解析

echo "127.0.0.1   $(hostname)" >> /etc/hosts

# ----------------------------------------------

# 【安装 kubelet kubeadm kubectl】

#centos7 修改yum源为阿里源

#首先是到yum源设置文件夹里

#1. 查看yum源信息:

yum repolist

#2. 定位到base reop源位置

cd /etc/yum.repos.d

#3. 接着备份旧的配置文件

sudo mv CentOS-Base.repo CentOS-Base.repo.bak

#4. 下载阿里源的文件

sudo wget -O CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo

#5.清理缓存

yum clean all

#6.重新生成缓存

yum makecache

#7. 再次查看yum源信息

yum repolist

# 安装 kubelet kubeadm kubectl

cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo

[kubernetes]

name=Kubernetes

baseurl=http://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64

enabled=1

gpgcheck=0

repo_gpgcheck=0

gpgkey=http://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg

http://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg

EOF

# 【禁用SELinux】

# 将 SELinux 设置为 permissive 模式（相当于将其禁用）

sudo setenforce 0

sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

#sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes

sudo yum install -y kubelet-1.20.9 kubeadm-1.20.9 kubectl-1.20.9 --disableexcludes=kubernetes

sudo systemctl enable --now kubelet

# 【关闭 swap】

swapoff -a

sed -i '/swap/s/^/#/g' /etc/fstab

# ----------------------------------------------

# 【安装 Master】

# 只在 master 节点执行

# 替换 x.x.x.x 为 master 节点实际 IP（请使用内网 IP）

# export 命令只在当前 shell 会话中有效，开启新的 shell 窗口后，如果要继续安装过程，请重新执行此处的 export 命令

# ****【注意这里要修改！】****

export MASTER_IP=x.x.x.x

# ****************************

# 替换 apiserver.demo 为 您想要的 dnsName

export APISERVER_NAME=apiserver.demo

# Kubernetes 容器组所在的网段，该网段安装完成后，由 kubernetes 创建，事先并不存在于您的物理网络中

export POD_SUBNET=10.100.0.1/16

echo "${MASTER_IP}    ${APISERVER_NAME}" >> /etc/hosts

#curl -sSL https://kuboard.cn/install-script/v1.20.x/init_master.sh | sh -s 1.20.6

curl -sSL https://kuboard.cn/install-script/v1.20.x/init_master.sh | sh -s 1.20.6 /coredns

echo '[master install ok !]'

kubectl get nodes -o wide

# 【获得 join命令参数】 在 master 节点上执行

# 只在 master 节点执行

# 该 token 的有效时间为 2 个小时，2小时内，您可以使用此 token 初始化任意数量的 worker 节点。

kubeadm token create --print-join-command

# 检查初始化结果

# 只在 master 节点执行

kubectl get nodes -o wide

# ----------------------------------------------

# 【安装 Worker】

# 只在 worker 节点执行

# 替换 x.x.x.x 为 master 节点的内网 IP

# ****【注意这里要修改！】****

export MASTER_IP=x.x.x.x

# ****************************

# 替换 apiserver.demo 为初始化 master 节点时所使用的 APISERVER_NAME

export APISERVER_NAME=apiserver.demo

echo "${MASTER_IP}    ${APISERVER_NAME}" >> /etc/hosts

# ----------------------------------------------

# 【重新安装】

# kubeadm reset

# 【使用kubectl命令】

# kubectl get 资源类型

#获取类型为Deployment的资源列表

kubectl get deployments

#获取类型为Pod的资源列表

kubectl get pods

#获取类型为Node的资源列表

kubectl get nodes

# 查看所有名称空间的 Deployment

kubectl get deployments -A

kubectl get deployments --all-namespaces

# 查看 kube-system 名称空间的 Deployment

kubectl get deployments -n kube-system

# kubectl describe 资源类型 资源名称

#查看名称为nginx-XXXXXX的Pod的信息

kubectl describe pod nginx-XXXXXX

#查看名称为nginx的Deployment的信息

kubectl describe deployment nginx

# kubectl logs Pod名称

#查看名称为nginx-pod-XXXXXXX的Pod内的容器打印的日志

#本案例中的 nginx-pod 没有输出日志，所以您看到的结果是空的

kubectl logs -f nginx-pod-XXXXXXX

# kubectl exec Pod名称 操作命令

# 在名称为nginx-pod-xxxxxx的Pod中运行bash

kubectl exec -it nginx-pod-xxxxxx /bin/bash

# 观察 pod

watch kubectl get pods -l app=nginx
