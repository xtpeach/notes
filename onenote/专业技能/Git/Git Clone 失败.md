---
title: Git Clone 失败
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# Git Clone 失败

Git Clone 失败

方法1：增加git缓冲区大小

git config --global http.postBuffer 524288000

git config --list

方法2：浅层克隆，深度设置为1

git clone http://github.com/target.git --depth 1 # target.git 为目标地址

cd target

git fetch --unshallow
