---
title: Maven<聚合>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<聚合>

Maven<聚合>

一个项目往往由多个模块构成的，在进行编译时，针对每个模块都进行构建命令是一件非常繁琐又容易出错的事情，所以Maven的聚合功能能够替我们完成进行一次构建命令完成全部模块的构建。

Maven的聚合功能可以通过一个父模块将所有的要构建的模块整合起来，将父模块的打包类型声明为POM，通过<modules>将各模块集中到父POM中。

<module>user-core</module>

<module>user-log</module>

<module>user-service</module>

<modules>

</modules>
