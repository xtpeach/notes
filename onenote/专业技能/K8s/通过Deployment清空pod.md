---
title: 通过Deployment清空pod
notebook: 专业技能
section: K8s
source: OneNote 本地全文索引导出
---

# 通过Deployment清空pod

通过Deployment清空pod

kubectl scale --replicas=0 -n pro "$RESOURCE_NAME" --timeout=360s
