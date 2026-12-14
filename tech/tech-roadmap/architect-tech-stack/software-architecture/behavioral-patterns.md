---
title: 行为型模式
notebook: 专业路线
section: 架构师技术栈 / 软件架构设计
source: OneNote 本地全文索引导出
---

# 行为型模式

行为型模式

【Strategy策略模式】接口 ----> 多个实现类（相同的接口，不同的实现）

定义了算法簇，分别封装起来，让它们之间可以相互替换，此模式让算法的变化独立于使用算法的客户。

策略模式是一种面向接口的编程模式，其行为接口实现类也被独立了出来，接口有多种不同的实现。而不是让具体的类去实现这些行为接口。创建对象时，指定其行为接口的具体实现类。

【Command命令模式】

将“请求”封装成对象，以便使用不同的请求、队列或者日志来参数化其他对象。命令模式也支持可撤销的操作。

【Template模板模式】

在一个方法中定义一个算法的骨架，而将一些步骤延迟到子类中。模板方法使得子类可以在不改变算法结构的情况下，重新定义算法中的某些步骤。

【Delegate委派模式】

【Observer观察者模式】（发布/订阅模式）注册观察者列表，调用观察者方法

观察者模式定义了对象之间一对多的关系。

主题（也就是可观察者）用一个共同的接口来更新观察者。

观察者和可观察者之间用松耦合方式结合，可观察者不知道观察者的细节，只知道观察者实现了观察者接口。

Subject(主题) Observer(观察者)

public interface Subject {

public void registerObserver(Observer o);

public void removeObserver(Observer o);

public void notifyObservers();

}

public interface Observer {

public void update();

}

【迭代器模式】提供一种方法顺序访问一个聚合对象中的各个元素，而又不暴露其内部的表示。

【状态模式】允许对象在内部状态改变时改变它的行为，对象看起来好像修改了它的类。

## 相关笔记

- [什么是设计模式？](what-are-design-patterns.md)
- [创建型模式](creational-patterns.md)
- [各设计模式对比总结及应用场景](design-patterns-comparison-and-scenarios.md)
- [结构型模式](structural-patterns.md)
- [设计原则](design-principles.md)
