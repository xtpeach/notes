---
title: Python<Linux 环境升级>
notebook: 专业技能
section: Python
source: OneNote 本地全文索引导出
---

# Python<Linux 环境升级>

Python<Linux 环境升级>

yum install -y gcc gcc-c++ oepnssl opensll-devel zlib*

tar -xf

./configure --prefix=/usr/local/python

mv /usr/bin/python /usr/bin/python_old

ln -s /usr/local/python3/bin/python3.10 /usr/bin/python

ln -s /usr/local/python3/bin/pip3.10 /usr/bin/pip
