---
title: Git 删除文件
notebook: 专业技能
section: Git
source: OneNote 本地全文索引导出
---

# Git 删除文件

Git 删除文件

1、在本地仓库删除指定文件

1

git rm 文件名名称

2、在本地仓库删除指定文件夹

1

git rm -r 文件夹/

3、提交修改

1

git commit -m"删除文件夹"

4、推送到远程仓库

1

git push origin 远程仓库连接

5、git  rm命令

1

2

3

4

5

6

7

8

9

git rm -h

用法：git rm [<选项>] [--] <文件>

-n, --dry-run         演习

-q, --quiet           不列出删除的文件

--cached              只从索引区删除

-f, --force           忽略文件更新状态检查

-r                    允许递归删除

--ignore-unmatch      即使没有匹配，也以零状态退出
