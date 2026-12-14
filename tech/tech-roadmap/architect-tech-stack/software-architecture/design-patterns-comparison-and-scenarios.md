---
title: 各设计模式对比总结及应用场景
notebook: 专业路线
section: 架构师技术栈 / 软件架构设计
source: OneNote 本地全文索引导出
---

# 各设计模式对比总结及应用场景

各设计模式对比总结及应用场景

【Factory工厂模式】

【Singleton单例模式】

保证一个类只有一个实例，并且提供一个全局访问点。

1.懒汉模式：延迟加载，只有在真正使用的时候，才开始实例化。

（1）线程安全问题

（2）double check 加锁优化

（3）编译器（JIT）,CPU有可能对指令进行重排序，导致使用到尚未初始化的实例，可以通过添加volatile关键字进行修饰，对于volatile修饰的字段，可以防止指令重排。

2.饿汉模式：

类加载的初始化阶段就完成了实例的初始化。本质上就是借助于jvm类加载机制，保证实例的唯一性。

类的加载过程：

1.加载二进制数据到内存中，生成对应的Class数据结构；

2.连接：a.验证，b.准备（给类的静态成员变量赋默认值），c.解析

3.初始化：给类的静态变量赋初值

【Prototype原型模式】

【Adapter适配器模式】

【Decorator装饰器模式】

【Proxy代理模式】

【Strategy策略模式】

【Template模板模式】

【Delegate委派模式】

【Observer观察者模式】

## 相关笔记

- [什么是设计模式？](what-are-design-patterns.md)
- [创建型模式](creational-patterns.md)
- [结构型模式](structural-patterns.md)
- [行为型模式](behavioral-patterns.md)
- [设计原则](design-principles.md)
