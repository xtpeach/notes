---
title: Tomcat<server.xml>
notebook: 专业技能
section: Web_Server(Tomcat、Nginx…)
source: OneNote 本地全文索引导出
---

# Tomcat<server.xml>

Tomcat<server.xml>

<Server><\Server>元素

--------------------------------------------------------------------------------

它代表整个容器，是Tomcat实例的顶层元素，由org.apache.catalina.Server接口来定义，它包含一个元素，并且不能作为任何元素的子元素。一个“Server”是一个完整的JVM独立组件，它可以包含一个或多个“Service”实例。服务器在指定的端口上监听shutdown命令。

*注意：“Server”自身不是一个“Container”（容器），因此在这里你不可以定义诸如“Value”或者“Loggers”子组件。

<Service><\Service>元素

--------------------------------------------------------------------------------

该元素由org.apache.catalina.Service接口定义，它包含一个元素，以及一个或多个，这些Connector元素共享同一个Engine元素。一个“Service”是一个或多个共用一个单独“Container”（容器）的“Connectors”组合，因此，应用程序在容器中可见。通常，这个容器是一个“Engine”（引擎），但这不是必须的。

*注意：一个“Service”自身不是一个容器，因此，在这个级别上你不可定义诸如“Values”或“Loggers”子组件。
