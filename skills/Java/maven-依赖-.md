---
title: Maven<依赖>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Maven<依赖>

Maven<依赖>

依赖特性

--------------------------------------------------------------------------------

1.路径最近者优先，c->b->a，c依赖b，b依赖a，c会优先用b的jar包。

2.路径相同配置最前者优先，c->b，c->a，c依赖b，c也依赖a，必须要看b、a在c中哪个先声明，优先使用先声明的jar包。

选择性依赖

--------------------------------------------------------------------------------

在依赖中用<optional>直接去除这种依赖传递的特性，也就是说，如果别的项目引用设置了此依赖的项目，这个commons-logging不会被依赖到。例如在项目A中配置commons-logging的依赖，如果项目B依赖项目A，那么，此时项目B中不会依赖commons-logging了。

<groupId>commons-logging</groupId>

<artifactId>commons-logging</artifactId>

<version>1.1.1</version>

<optional>true</optional>

<dependency>

</dependency>

排除依赖

--------------------------------------------------------------------------------

如果第三方的jar包没有用<optional>去除依赖的传递性，那么我们可以在当前的项目中使用<exclusion>元素声明排除依赖。例如，项目A中配置了 spring-core 的依赖，如果项目B需要引用项目A，但是同时又不需要commons-logging 的包，这个时候使用<exclusion>元素排除即可，这种用法可以立刻解决包版本冲突的问题。

<groupId>org.springframework</groupId>

<artifactId>spring-core</artifactId>

<groupId>commons-logging</groupId>

<artifactId>commons-logging</artifactId>

<exclusion>

</exclusion>

<exclusions>

</exclusions>

<dependency>

</dependency>
