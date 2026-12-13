---
title: 删除异常pod
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# 删除异常pod

删除异常pod

kubectl get pods 发现有很多pod出问题了

Evicted可使用kubectl中的强制删除命令

# 打印所有Evicted  的 pod

kubectl get pods | grep Evicted | awk '{print $1}'

# 批量删掉pod

kubectl get pods | grep Evicted | awk '{print $1}' | xargs kubectl delete pod

OutOfCpu可使用kubectl中的强制删除命令

# 打印所有OutOfCpu 的 pod

kubectl get pods | grep OutOfcpu | awk '{print $1}'

# 批量删掉pod

kubectl get pods | grep OutOfcpu | awk '{print $1}' | xargs kubectl delete pod

Terminating可使用kubectl中的强制删除命令

# 删除POD

kubectl delete pod PODNAME --force --grace-period=0

# 删除NAMESPACE

kubectl delete namespace NAMESPACENAME --force --grace-period=0
