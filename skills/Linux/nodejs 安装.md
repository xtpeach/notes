---
title: Nodejs 安装
notebook: 专业技能
section: Linux
source: OneNote 本地全文索引导出
---

# Nodejs 安装

Nodejs 安装

我们在window上是直接下载exe，双击安装就可以了，而在linux上不太一样。我们先打开nodejs下载页面：http://nodejs.cn/download/，选择合适的linux版本编译包

选择linux二进制编译包

点击下载就可以了，这里提供两种方式，第一种是下载到window本机，然后通过pscp.exe上传到服务器，第二种是直接在linux服务器上使用wget下载，推荐使用第二种

如前面拿到下载地址为：https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz

wget   -c   https://npm.taobao.org/mirrors/node/v10.13.0/node-v10.13.0-linux-x64.tar.xz

我们远程linux，输入（putty工具右键直接粘贴复制的内容）

即可下载，如

使用wget下载文件

ls

查看一下文件

ls

发现目标文件以及下载完成了，接着我们就要解压文件了

解压编译包

前面也说到，软件就是文件和目录的一个集合，所以我们下载的node-v10.13.0-linux-x64.tar.xz解压后就可以正常执行了，当然了，目录也不要随便放，不好维护。

tar    -xvf    node-v10.13.0-linux-x64.tar.xz

首先我们解压文件到当前目录

解压文件

（PS：说一个小tip，在关于路径和文件名时，主要输入了前面几个字符后，按一下tap键，系统会自动补全，这在window的cmd和一些代码编辑器上也是通用的）

很愉快就把文件解压到了当前目录（/root/），可是我们的软件需要放到合适的地方才好，就像在window下安装软件的时候我们一般都不装在C盘一个意思，所以我们现在把这个文件夹复制或者剪切到另一个目录下。

在linux下有一个目录是专门拿来放软件的，那就是/usr/，注意不是/user/，如果我们去查看它的文件结构我们会注意下面又有几个比较特殊的文件夹，分别是/bin、/local、/sbin等。

查看/usr/目录结构

/usr/bin    系统预设的可执行文件，如开关机在这里，优先级最高

/usr/local/bin   用户本身相关的可执行文件，如自己安装的软件推荐放在这里，会提升到全局

/usr/sbin    基本同上

这几个特殊目录下都是放一下可执行文件的，如

可以把我们刚刚的文件放到/usr/local/bin下，这样就可以直接全局使用，而且不用设置软连接，不过我这里由于习惯问题，我会把文件放到/usr/sbin文件夹下，具体流程是一样的。

cd   ~

mv   node-v10.13.0-linux-x64   nodejs

我们还是回到刚刚下载解压的文件那里，为了方便，我们先把文件重命名成nodejs

重命名nodejs

linux下的重命名命令是（mv   源文件路径   新文件路径），和移动文件move的命令一样

当然机智的你肯定是用tap键自动补全命令的，不要一个字母一个字母这样敲

重命名后我们查看一下nodejs的bin文件夹有什么可执行文件

ls

可以看到有npm、node和npx三个，这三个都是可执行文件

mv    /root/nodejs/     /usr/sbin/

那么重头戏来了，我们需要把/root/nodejs文件夹移动到/usr/sbin/目录下

移动

推荐使用绝对路径，而不是相对路径。执行完成后root路径下的nodejs文件夹会被移动到/usr/sbin/下。

配置软链接

为了使nodejs能够全局使用，我们需要配置一下软链接（类似于快捷方式，如果安装的路径在/usr/local/bin/下不需要这一步操作），当然也是软连接到用户目录下/usr/local/bin/

ln -s  /usr/sbin/nodejs/bin/node    /usr/local/bin/

ln -s  /usr/sbin/nodejs/bin/npm    /usr/local/bin/

软链接的命令很简单： ln    -s   源文件   目标路径

上面两句命令就是把node和npm可执行文件链接到/usr/local/bin/目录下，相当在全局环境中加了两个快捷方式（也可以理解成系统变量）

检查安装结果

node  -v

npm   -version

配置了这么久，我们看一下效果怎么样。因为前面我们配的是全局路径，所以应该在任意一个路径执行node或者npm都应该是可行的，我们可以试一下下面两句命令
