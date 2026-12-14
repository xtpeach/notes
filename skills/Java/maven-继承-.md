---
title: Maven<继承>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<继承>

Maven<继承>

Maven中继承的概念与面向对象的继承概念是一致的，通过继承消除重复编码的行为。在这里，我们也可以用一个父模块来完成父模块与子模块共用依赖的继承关系。父模块的POM文件声明与平常一样，提取公共地方，子模块需要继承父模块。

做法：子模块中加入parent标签进行继承。

<!--parent-->

<!--parentgroupid-->

<groupId>com.xtpeach</groupId>

<!--parentartifactid-->

<artifactId>webapp-demo</artifactId>

<!--parentversion-->

<version>1.0.1</version>

<!--pom.xmllocation-->

<relativePath>../pom.xml</relativePath>

<parent>

</parent>

注意：

1.子模块没有声明groupId和version，这两个属性继承至父模块。但如果子模块有不同于父模块的groupId、version，也可指定；

2.不应该继承artifactId，如果groupId，version，artifactId完全继承的话会造成坐标冲突；另外即使使用不同的groupId或version，同样的artifactId也容易产生混淆。

3.使用继承后parent也必须像子模块一样加入到聚合模块中。
