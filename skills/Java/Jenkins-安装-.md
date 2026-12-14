---
title: Jenkins<安装>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Jenkins<安装>

Jenkins<安装>

1.下载 jenkins.war 包

--------------------------------------------------------------------------------

下载地址：https://jenkins.io/download/

将下载好的jenkins.war放进tomcat/webapps目录下，并启动 toncat。

2.初始化配置

--------------------------------------------------------------------------------

登入http://localhost:8080/jenkins，进入Jenkins初始化页面，第一次启动时间可能有点长，耐心等待。进入成功后会看到如下画面，按提示路径打开密码文件，输入密码。密码存放位置会在页面提示。（/root/.jenkins/secrets/initialAdminPassword）

解锁后又是一长段时间等待，此后可能出现如下图所示界面：

表示无法下载Jenkins插件，可能是因为防火墙导致，而Jenkins插件的安装非常重要，建议翻墙。如无法翻墙，则选择Skip Plugin Installations跳过插件安装。进入以下页面，设置登陆用户：
