---
title: Maven<Apache>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<Apache>

Maven<Apache>

1.Maven相关网址

--------------------------------------------------------------------------------

Home Page:

https://maven.apache.org/

Downloads:

https://maven.apache.org/download.html

Release Notes:

https://maven.apache.org/docs/history.html

Mailing Lists:

https://maven.apache.org/mail-lists.html

Source Code:

https://git-wip-us.apache.org/repos/asf/maven.git

Issue Tracking:

https://issues.apache.org/jira/browse/MNG

Wiki:

https://cwiki.apache.org/confluence/display/MAVEN/

Available Plugins:

https://maven.apache.org/plugins/index.html

Maven repository：

https://www.mvnrepository.com

2.Maven是什么？（n.<美口>专家，内行）

--------------------------------------------------------------------------------

Maven是一个项目管理和整合的工具。Maven为开发者提供了一套完整的构建生命周框架。开发团队基本上不用花多少时间就能自动完成工程构建配置，因为Maven使用了一个标准的目录结构和一个默认的构建生命周期。在创建报告、检查、构建和测试自动配置时，Maven可以让开发者的工作变得更简单。

3.Maven好处

--------------------------------------------------------------------------------

管理项目更容易，构建项目更快，项目的体积会变小，因为使用了仓库概念去管理jar，所以在用git或者是svn的时候，存储项目的体积会更小。

4.apache-maven文件夹

--------------------------------------------------------------------------------

bin

Maven的运行脚本。mvn.bat是基于windows的脚本。在CMD中每次输入一条MVN的命令都是在调用并执行这些脚本。

boot

该条目录只有一个文件plexus-classworlds-x.x.x.jar。他是一个类加载器的框架，相对于JDK中的类加载器，它提供了更丰富的语法以方便配置，Maven使用该框架加载自己的类库。

conf

该目录包含了一个非常重要的文件setting.xml。配置该文件就能在Project中定制Maven的行为。

lib

包含了所有Maven运行时需要的Java类库以及用到的第三方类库。

LICENSE

软件许可证。

NOTICE.txt

所包含的第三方软件。

README.txt

包含了Maven的简介。

5.Maven常用命令

--------------------------------------------------------------------------------

创建Java工程

mvn archetype:generate

编译源代码

mvn clean

生成站点目录

mvn site

安装当前工程的输出文件到本地仓库

mvn install

打包

mvn package

先清楚再打包

mvn clean package

打成jar包

mvn jar:jar

mvn archetype:generate    固定格式

-groupId

公司名

-artifactId

项目名称

-archetypeArtifactId

利用archetypeArtifactId模型（骨架）

命令说明

-DinteractiveMode

是否使用交互模式

指定ArchetypeId，maven-archetype-quickstart，创建一个Java Project；maven-archetype-webapp，创建一个Web Project。

6.约定优于配置：

--------------------------------------------------------------------------------

Maven使用约定而不是配置，意味着开发者不需要再自己创建构建过程。

当创建Maven工程时，Maven会创建默认的工程结构，开发者只需要合理的放置配置文件而在pom.xml中无需做任何配置。

src/main/java

Application/Library sources

src/main/resource

Application/Library resources

src/main/filters

Resource filter files

src/main/assembly

Assembly descriptors

src/main/config

Configuration files

src/test/java

Test sources

src/test/resource

Test resources

src/test/filters

Test resource filter files

src/site

Site

LICENSE.txt

Project's license

README.txt

Project's readme
