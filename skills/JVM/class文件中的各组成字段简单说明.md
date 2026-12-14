---
title: class文件中的各组成字段简单说明
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# class文件中的各组成字段简单说明

class文件中的各组成字段简单说明

1.MagicNumber

MagicNumber是用来标志class文件的，位于每一个Java class文件的最前面4个字节，值固定为0xCAFEBABE。注意这个是十六进制数值，并非字符串，其对应的二进制数是11001010 11111110 10111010 10111110B，一共占32为比特，即4字节。虚拟机加载class文件时会先检查这4字节，如果不是0xCAFEBABE，则虚拟机拒绝加载该文件，这样就可以防止加载非class文件而造成虚拟机崩溃。

2.Version

Version字段由2个长度为2字节的字段组成，分别是Major Version和Minor Version，代表当前class文件的主版本号和次版本号。随着Java技术的不断发展，Java class会增加一些新的内容来支持Java语言的新特性。同时，不同的虚拟机支持的Java class文件的版本范围是不同的，所以在加载class文件之前可以先看看该class文件是否在当前虚拟机的支持范围之内，避免加载不支持的class文件。高版本的JVM可以加载低版本的class，但反之就不行。

3.常量池（Constant_pool）

常量池信息从class文件的第9字节开始。

首先是2字节的长度字段constant_pool_count，表明常量池包含了多少个常量。

接下来的二进制信息描述[constant_pool_count-1]个常量，常量池里放的是字面常量和符号引用。

字面常量主要包含文本串以及被声明为final的常量。符号引用包含类和接口的全局限定名、字段和名称和描述符、方法的名称和描述符，因为Java语言在编译的时候没有连接这一步，所有的引用都是运行时动态加载的，所以就需要把这些应用的信息保存在class文件里面。

字面常量根据具体的类型分成字符串、整形、长整型、浮点型、双精度浮点型这几种基本类型。

符号引用保存的是引用的全局限定名，所以保存的是字符串。

4.Access_flag

主要保存当前类的访问权限。

5.This_cass

主要保存当前类的全局限定名在常量池里的索引。

6.Super_class

主要保存当前类的父类的全局限定名在常量池里的索引。

7.Interfaces

主要保存当前类实现的接口列表，包含两部分内容：interfaces_count和interfaces[interfaces_count]。

·interfaces_count指的是当前类实现的接口数目。

·interfaces[]是包含interfaces_count个接口的全局限定名的索引的数组。

8.Fields

主要保存当前类的成员列表，包含两部分的内容：fields_count和fields[fields_count]。

·fields_count是类变量和实例变量的字段和数量综合。

·fields[]是包含字段详细信息的列表。

9.Methods

主要保存当前类的方法列表，包含两部分内容：methods_count和methods[methods_count]。

·methods_count是该类或者接口显示定义的方法的数量。

·method[]是包含方法信息的一个详细列表。

10.Attributes

主要保存当前类attributes列表，包含两部分内容：attributes_count和attributes[attributes_count]。
