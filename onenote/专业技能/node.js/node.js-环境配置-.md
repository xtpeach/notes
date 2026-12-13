---
title: node.js<环境配置>
notebook: 专业技能
section: node.js
source: OneNote 本地全文索引导出
---

# node.js<环境配置>

node.js<环境配置>

Windows:

--------------------------------------------------------------------------------

path

D:\nodejs;

Linux:

--------------------------------------------------------------------------------

export NODE_HOME=/nodejs路径

export PATH=$PATH:$NODE_HOME/bin

export NODE_PATH=$NODE_HOME/lib/node_modules

# ln -s /nodejs路径/node-v8.3.0-linux-x64/bin/node /usr/local/bin/node

# ln -s /nodejs路径/node-v8.3.0-linux-x64/bin/npm /usr/local/bin/npm

在Linux下安装nodejs遇到Cannot find module 'npmlog'问题的解决方法

--------------------------------------------------------------------------------

cd 命令进入 /home/TECS/nodejs/node-v6.11.1-linux-x64/bin

然后执行如下命令，建立软连接：

ln -s ../lib/node_modules/npm/bin/npm-cli.js

然后把生成的 npm-cli.js 软连接改名为npm。原来的npm文件不要了。

mv npm-cli.js npm
