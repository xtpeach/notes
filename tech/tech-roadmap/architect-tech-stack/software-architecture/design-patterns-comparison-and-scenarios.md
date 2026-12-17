---
title: 各设计模式对比总结及应用场景
notebook: 专业路线
section: 架构师技术栈 / 软件架构设计
source: OneNote 本地全文索引导出
---

# 各设计模式对比总结及应用场景

> **一句话**：模式记不记得住不重要，重要的是遇到需求时能问出对的问题——「这个变化是从哪个方向来的」，方向对了，模式自然选得出来。

## 模式速查总表

| 模式 | 一句话定义 | 解决的变化方向 |
|---|---|---|
| Factory 工厂 | 定义创建对象的接口，由子类决定实例化哪个类 | 新增具体产品类 |
| Singleton 单例 | 保证一个类只有一个实例，并提供全局访问点 | 无（控制实例数） |
| Prototype 原型 | 通过复制已有实例来创建新对象 | 创建过程代价高 |
| Adapter 适配器 | 把一个类的接口转换成客户期望的另一个接口 | 接口不兼容 |
| Decorator 装饰器 | 动态地给对象添加职责（wrapper） | 功能组合方式不定 |
| Proxy 代理 | 为另一个对象提供替身或占位符以控制其访问 | 访问控制需求 |
| Strategy 策略 | 封装算法簇，让它们可以互相替换 | 算法种类增加 |
| Template 模板方法 | 骨架固定，某些步骤延迟到子类 | 流程相同、步骤细节不同 |
| Delegate 委派 | 把任务交给合适的执行者，调用方不关心谁执行 | 执行者选择逻辑 |
| Observer 观察者 | 一对多依赖，状态变化时自动通知所有依赖者 | 依赖者数量与类型变化 |

图解说明：

- 「解决的变化方向」这一列是选型的**第一依据**：先判断变化从哪个方向来，再去这一列找模式。
- 很多模式解决的变化方向相似（策略 / 模板 / 委派），这时才需要第二层判别标准，后面逐组展开。
- 注意单例是个例外：它不解决「变化」，它解决「数量控制」，所以它经常和别的模式叠加使用（比如工厂常做成单例）。

## 单例模式详解

保证一个类只有一个实例，并且提供一个全局访问点。

1.懒汉模式：延迟加载，只有在真正使用的时候，才开始实例化。

（1）线程安全问题

（2）double check 加锁优化

（3）编译器（JIT）,CPU有可能对指令重排序，导致使用到尚未初始化的实例，可以通过添加volatile关键字进行修饰，对于volatile修饰的字段，可以防止指令重排。

2.饿汉模式：

类加载的初始化阶段就完成了实例的初始化。本质上就是借助于jvm类加载机制，保证实例的唯一性。

类的加载过程：

1.加载二进制数据到内存中，生成对应的Class数据结构；

2.连接：a.验证，b.准备（给类的静态成员变量赋默认值），c.解析

3.初始化：给类的静态变量赋初值

```mermaid
flowchart TD
    A[需要一个全局唯一实例] --> B{是否要求延迟加载?}
    B -->|不要求，启动就创建| C[饿汉<br/>静态常量 / 静态代码块]
    B -->|要求| D{是否需要并发安全?}
    D -->|需要| E[双重检查锁 DCL<br/>volatile + synchronized]
    D -->|需要，最简洁| F[静态内部类<br/>Initialization-on-demand Holder]
    E --> G[枚举单例<br/>防反射与反序列化攻击]
    F --> G
    C --> G
```

图解说明：

- 饿汉最简单也最安全：靠 JVM 类加载机制保证唯一，**没有任何同步开销**，代价是启动就占内存。
- DCL（double-checked locking）的两个检查缺一不可：外层检查避免每次都加锁，内层检查保证只创建一次；`volatile` 防止指令重排导致别的线程拿到未初始化完的对象。
- **静态内部类是 DCL 的替代品**：内部类只有在被访问时才加载，类加载过程由 JVM 保证线程安全，代码更短且没有 `volatile`。
- 枚举是唯一能防住**反射和反序列化攻击**的单例写法（JVM 保证枚举不可反射创建、反序列化返回同一实例），需要强安全时用它。

```text
为什么 DCL 必须加 volatile？

  instance = new Singleton() 实际是三步：
    ① 分配内存空间
    ② 调用构造器初始化
    ③ 把引用指向内存地址

  JIT/CPU 允许重排成 ① → ③ → ②

  线程 A 执行到 ③（引用已非 null，但对象还没初始化）
  线程 B 在第一层检查看到 instance != null，直接返回
  → B 拿到一个未初始化完成的对象，使用时行为不可预测

  加 volatile 后，禁止重排，保证 ② 在 ③ 之前完成

  懒汉（线程安全版）写法对照
  ┌──────────────────────────────────────────────────┐
  │  synchronized 方法   每次 getInstance 都加锁，慢   │
  │  DCL + volatile      只在创建时加锁，推荐          │
  │  静态内部类           无锁，靠类加载，推荐          │
  │  枚举                 最强，防反射/反序列化         │
  └──────────────────────────────────────────────────┘
```

图解说明：

- 这段解释了原文里「编译器 JIT、CPU 有可能对指令重排序」的具体机制：`new` 对象是三步，重排后引用可能先于构造完成。
- 「线程不安全」的具体后果是别的线程拿到半初始化对象，这类 bug 极难复现（只在高并发 + 特定时序下触发）。
- 单例的三条实现路线各有时机：饿汉（启动快、无并发问题）→ 静态内部类（延迟 + 安全）→ 枚举（最安全）。
- 注意反射可以打破单例（`setAccessible(true)` 后 `newInstance()`），除非用枚举或构造器里做防御检查。

```java
// 1. 饿汉：类加载时初始化，JVM 保证线程安全
public class HungrySingleton {
    private static final HungrySingleton INSTANCE = new HungrySingleton();
    private HungrySingleton() {}
    public static HungrySingleton getInstance() { return INSTANCE; }
}

// 2. 懒汉 + DCL：延迟加载 + 线程安全 + 高并发
public class LazySingleton {
    private static volatile LazySingleton instance;   // volatile 防止指令重排
    private LazySingleton() {}

    public static LazySingleton getInstance() {
        if (instance == null) {                       // 第一重：避免每次加锁
            synchronized (LazySingleton.class) {
                if (instance == null) {               // 第二重：保证只创建一次
                    instance = new LazySingleton();
                }
            }
        }
        return instance;
    }
}

// 3. 静态内部类：无锁延迟加载，推荐
public class HolderSingleton {
    private HolderSingleton() {}

    private static class Holder {
        private static final HolderSingleton INSTANCE = new HolderSingleton();
    }

    public static HolderSingleton getInstance() { return Holder.INSTANCE; }
}
```

图解说明：

- 三段骨架对应三种取舍，**实际项目里推荐 3（静态内部类）**，因为它同时满足延迟加载、线程安全、代码简洁。
- DCL 的 `volatile` **不能省**：省掉之后在某些 JVM 实现和 CPU 架构下就是有 bug 的，不是「理论上可能」而是「实际会发生」。
- 三种写法构造器都是 `private`，这是单例的基本要求，但**挡不住反射**——需要防御时在构造器里判断实例已存在则抛异常。

## 工厂模式 vs 建造者

```mermaid
classDiagram
    class Product
    class Creator {
        <<abstract>>
        +factoryMethod() Product
        +anOperation()
    }
    class ConcreteCreatorA {
        +factoryMethod() Product
    }
    class ConcreteCreatorB {
        +factoryMethod() Product
    }
    class ProductA
    class ProductB
    Creator <|-- ConcreteCreatorA
    Creator <|-- ConcreteCreatorB
    Creator ..> Product
    Product <|-- ProductA
    Product <|-- ProductB
    ConcreteCreatorA ..> ProductA
    ConcreteCreatorB ..> ProductB
```

图解说明：

- 工厂方法的结构是「**抽象创建者 + 抽象产品**，子类成对出现」：哪个 Creator 决定造哪种 Product。
- 抽象工厂是工厂方法的升级：一次造**一族**产品（保证配套），新增产品族容易，新增产品种类难。
- 建造者与工厂的关注点完全不同：工厂关注「造哪个类」，建造者关注「**分步构造一个复杂对象**」。

| 维度 | 工厂方法 | 抽象工厂 | 建造者 |
|---|---|---|---|
| 核心问题 | 造哪个具体类 | 造一整族配套对象 | 复杂对象怎么一步步拼起来 |
| 产出 | 一个对象 | 多个对象（一族） | 一个复杂对象 |
| 构造方式 | 一步 new | 一步 new 多个 | 多步，最后 build() |
| 新增产品种类 | 容易（加子类） | 难（要改所有工厂） | 不适用 |
| 新增产品族 | 不适用 | 容易（加一个工厂） | 不适用 |
| 适用 | 单一产品有多种实现 | 配套产品必须一起用 | 构造参数多且可选 |
| 典型用例 | Spring BeanFactory | JDBC Connection 各实现、GUI 主题 | StringBuilder、MyBatis SqlSessionFactoryBuilder、Lombok @Builder |

图解说明：

- **判别标准**：只造一个对象且种类会变 → 工厂方法；必须造配套的一组 → 抽象工厂；参数很多且大部分可选 → 建造者。
- 抽象工厂的「新增产品种类难」是它的固有代价：加一个产品方法要改所有具体工厂，违反开闭原则。
- 建造者解决的是**构造器参数过多**的问题：当一个类有 10 个构造参数、其中 7 个可选时，建造者比重叠构造器清晰得多。
- 工厂常和单例一起用（工厂本身做成单例），也常和原型一起用（工厂内部靠 clone 创建）。

## 代理 vs 装饰器 vs 适配器

```text
三者都是「包装」，区别在包装的目的

  代理 Proxy          装饰器 Decorator       适配器 Adapter
  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
  │  Proxy       │   │  Decorator   │   │  Adapter     │
  │  ┌────────┐  │   │  ┌────────┐  │   │  ┌────────┐  │
  │  │ Target │  │   │  │Target  │  │   │  │Adaptee │  │
  │  └────────┘  │   │  └────────┘  │   │  └────────┘  │
  │  目的：控制访问│   │  目的：增强功能│   │  目的：转换接口│
  └──────────────┘   └──────────────┘   └──────────────┘
    接口相同            接口相同             接口不同
    客户通常无感知       客户主动包装          客户明确知道

  判断三连问
    ① 包完接口变了吗？  变了 → 适配器
    ② 没变 → 谁包的？   框架/容器包的 → 代理
    ③ 客户自己包的       → 装饰器
```

图解说明：

- 这是最容易混的一组，**判别标准是「意图」而不是结构**——三者类图几乎一样，光看代码区分不出来。
- 第一问最有效：**接口变了就是适配器**（它要把 Adaptee 转成客户要的接口），不变才可能是代理或装饰器。
- 第二问看「谁创建包装」：Spring 给你注入的是代理；你自己写 `new XxxDecorator(new Xxx())` 是装饰器。
- 装饰器和代理甚至可以叠加：`new TimingDecorator(aopProxy)` 就是装饰器包代理。

| 维度 | 代理 Proxy | 装饰器 Decorator | 适配器 Adapter |
|---|---|---|---|
| 意图 | 控制访问 | 增强功能 | 转换接口 |
| 接口 | 与目标相同 | 与目标相同 | 与源不同 |
| 创建者 | 框架/容器/隐藏 | 客户显式组合 | 客户或框架 |
| 能否多层嵌套 | 一般一层 | 可以无限嵌套 | 一般一层 |
| 客户是否感知 | 通常不感知 | 感知（自己包的） | 感知（要转换） |
| 关注点 | 能不能访问、何时访问 | 加什么能力 | 怎么转译 |
| 典型用例 | Spring AOP、RPC、延迟加载 | JDK IO 流、ServletWrapper | Arrays.asList、InputStreamReader |

图解说明：

- 「能否多层嵌套」是装饰器的标志特征：`new BufferedReader(new InputStreamReader(new FileInputStream(f)))` 三层叠加。
- 代理虽然技术上也能嵌套（AOP 代理套 AOP 代理），但语义上一般只有一层——它代表「对某个对象的访问入口」。
- 适配器不做功能增强也不做控制，**它只做翻译**，这是它最纯粹的地方。
- 实践中区分代理和装饰器的实际意义：装饰器应该允许任意组合且职责单一；代理通常承载基础设施关注点（事务、权限、日志）。

## 策略 vs 状态 vs 命令

```mermaid
stateDiagram-v2
    [*] --> 待支付
    待支付 --> 已支付: pay
    已支付 --> 已发货: ship
    已发货 --> 已完成: confirm
    待支付 --> 已取消: cancel
    已支付 --> 已退款: refund
    已取消 --> [*]
    已退款 --> [*]
    已完成 --> [*]
```

图解说明：

- 这张状态图是**状态模式**的典型场景：订单的行为（能做什么操作）随状态改变，状态迁移由内部状态决定。
- 对比之下策略模式是「客户**从外部**选一个算法」，状态模式是「对象**从内部**自动切换行为」。
- 命令模式是第三种：把「一个请求」封装成对象，从而可以排队、记录、撤销。

| 维度 | 策略 Strategy | 状态 State | 命令 Command |
|---|---|---|---|
| 封装的东西 | 一个算法 | 一个状态下的行为 | 一个请求 |
| 谁决定用哪个 | 客户显式指定 | 对象内部状态自动切 | 调用方传命令对象 |
| 切换时机 | 运行时任意换 | 状态迁移触发 | 每次调用传入 |
| 是否有状态流转 | 无，算法互相独立 | 有，严格的迁移规则 | 无 |
| 客户端是否感知 | 感知（要选策略） | 不感知（自动切） | 感知（要发命令） |
| 能否撤销/排队 | 不支持 | 不支持 | 支持（撤销、队列、日志） |
| 典型用例 | 支付方式选择、促销计算、压缩算法 | 订单状态机、TCP 连接状态、审批流 | 线程池任务、撤销操作、菜单点击 |

图解说明：

- **最有效的判别：有没有状态流转**。有迁移规则（支付后才能发货）就是状态模式；算法之间平等可互换就是策略。
- 状态模式下「把 `if (state == X)` 换成一堆状态类」，如果状态迁移很简单（只有两三种且很少变），用 `if` 反而更好——不要为了模式而模式。
- 命令模式的核心价值是**把「做什么」变成数据**：命令对象可以被存起来（队列）、被重放（日志）、被撤销（备忘录）。
- 三者可以组合：状态模式里的每个状态可以用策略实现行为，命令模式里的命令可以用策略选择执行方式。

```java
// 策略：客户选算法
public interface PayStrategy { void pay(int amount); }
public class AlipayStrategy implements PayStrategy { public void pay(int a) { /* ... */ } }
public class WechatStrategy  implements PayStrategy { public void pay(int a) { /* ... */ } }

public class Order {
    private PayStrategy strategy;
    public void setStrategy(PayStrategy s) { this.strategy = s; }   // 外部显式切换
    public void checkout(int amount) { strategy.pay(amount); }
}

// 状态：内部自动切行为
public interface OrderState { void pay(Order o); void ship(Order o); }

public class PendingState implements OrderState {
    public void pay(Order o) { o.setState(new PaidState()); }       // 支付后迁移状态
    public void ship(Order o) { throw new IllegalStateException("未支付不能发货"); }
}

// 命令：把请求封装成对象
public interface Command { void execute(); void undo(); }

public class PayCommand implements Command {
    private final Order order; private final int amount;
    public PayCommand(Order o, int a) { order = o; amount = a; }
    public void execute() { order.pay(amount); }
    public void undo() { order.refund(amount); }                     // 支持撤销
}
```

图解说明：

- 策略的 `setStrategy` 由**客户调**，状态的 `setState` 由**状态自己调**——这个差别就是两者的分界线。
- 状态模式里「未支付不能发货」这类约束被**分散到各状态类**，比集中在一个大 `if` 里更清晰，但也更容易漏掉非法迁移。
- 命令模式有 `undo()`，这是它区别于前两者的独特能力（撤销需要状态记录，常配合备忘录）。
- 三段代码的骨架都刻意很短：实际项目里策略和状态的行为实现会很长，但**结构**就是这样。

## 模板方法 vs 策略 vs 委派

```text
  模板方法 Template            策略 Strategy            委派 Delegate
  ──────────────────          ──────────────          ──────────────
  继承实现                      组合实现                  组合 + 路由
  ┌──────────────┐            ┌──────────────┐        ┌──────────────┐
  │ AbstractClass│            │ Context      │        │ Dispatcher   │
  │  step1()     │            │  Strategy s  │        │  按条件选执行者│
  │  step2() {}  │ ← 子类覆盖  │  execute()   │        │  delegate()   │
  │  step3()     │            └──────────────┘        └──────────────┘
  └──────────────┘                 ▲                        ▲
    编译期绑定                      │ 运行时注入              │ 运行时路由
                              客户自己选               框架按规则选

  共同点：都是「流程固定、某一步可变」
  区别：变的那一步怎么注入
```

图解说明：

- 模板方法用**继承**（子类覆盖钩子方法），策略用**组合**（注入接口实现），委派用**组合 + 路由**（按条件转发给不同执行者）。
- 模板方法的问题：编译期绑定，无法运行时切换，且受单继承限制。
- 委派模式不是 GoF 23 种之一，但**在框架里极其常见**：Spring MVC 的 `DispatcherServlet`、Spring 的 `BeanDefinitionParserDelegate`、MyBatis 的 `RoutingStatementHandler` 都是委派。
- 判别标准：**谁决定用哪个实现**。子类自己决定 → 模板；客户指定 → 策略；框架按规则判断 → 委派。

| 维度 | 模板方法 Template | 策略 Strategy | 委派 Delegate |
|---|---|---|---|
| 实现手段 | 继承 | 组合 | 组合 |
| 绑定时机 | 编译期 | 运行期 | 运行期 |
| 谁决定 | 子类（写代码时） | 客户（调用时） | 框架（按规则路由） |
| 流程控制 | 父类掌握骨架 | 客户掌握顺序 | 委派方掌握 |
| 运行时可换 | 不能 | 能 | 能 |
| 是否 GoF 模式 | 是 | 是 | 否（框架常用） |
| 典型用例 | Spring 容器 refresh()、Servlet service()、JdbcTemplate | 支付方式、促销计算 | DispatcherServlet、MyBatis RoutingStatementHandler |

图解说明：

- Spring 的 `AbstractApplicationContext.refresh()` 是模板方法最经典的例子：12 步流程固定，个别钩子（`onRefresh()`）留给子类。
- `JdbcTemplate` 也是模板方法：`execute()` 固定了「取连接 → 建 Statement → 执行 → 处理异常 → 归还连接」，可变部分用回调接口传入。
- 委派和策略的界限有时模糊：简单说，委派强调「**决定谁执行**」这个路由动作，策略强调「**算法可替换**」这个设计。
- 三者可以叠加：`JdbcTemplate` 是模板方法，它内部用回调（策略的一种形式）处理可变部分。

## 观察者 vs 发布订阅

```mermaid
flowchart LR
    subgraph 观察者模式
        A1[Subject 主题] -->|直接调用 update| B1[Observer 1]
        A1 -->|直接调用 update| B2[Observer 2]
    end
    subgraph 发布订阅
        C1[Publisher] --> D[Broker 消息代理]
        D --> E1[Subscriber 1]
        D --> E2[Subscriber 2]
    end
```

图解说明：

- **观察者模式：主题直接持有观察者列表并逐个调用**，两者互相知道对方存在（虽然只通过接口）。
- **发布订阅：发布者和订阅者互相不知道**，中间隔着一个 Broker（消息队列、事件总线），耦合更松。
- 观察者是**同步**的（主题线程里逐个调 update），发布订阅通常是**异步**的（跨线程/跨进程）。
- Spring 的 `ApplicationEvent` 是观察者（同步广播器），而 `ApplicationEventMulticaster` 配线程池后变成异步；MQ 才是真正的发布订阅。

| 维度 | 观察者 Observer | 发布订阅 Publish-Subscribe |
|---|---|---|
| 耦合 | 主题持有观察者列表 | 发布者与订阅者互不知 |
| 中间人 | 无 | 有 Broker |
| 调用方式 | 同步（同一线程） | 通常异步 |
| 跨进程 | 不支持 | 支持 |
| 观察者能否拒绝 | 不能（通知必须处理） | 可以（不订阅就不收） |
| 典型实现 | Spring ApplicationListener、Guava EventBus | Kafka、RabbitMQ、Redis Pub/Sub |

图解说明：

- 判别标准：**有没有 Broker**。有中间件隔开就是发布订阅，没有就是观察者。
- Spring 的事件机制常被误称为「发布订阅」，实际上默认是同步观察者——**监听器里的异常会抛回给发布者**，这一点在用的时候必须注意。
- 观察者的通知是「必须处理」的，主题不管观察者死活；所以**慢观察者会拖慢主题**。
- 需要异步/削峰/跨进程时，就该从观察者升级成消息队列。

## 原型模式与深浅拷贝

```text
浅拷贝（Object.clone 默认）
  原对象 ─┬─> 基本类型字段      复制值
          └─> 引用类型字段      只复制引用
                 ↓
          原对象和副本指向同一个子对象 ← 改一个影响另一个

深拷贝
  原对象 ─┬─> 基本类型字段      复制值
          └─> 引用类型字段      递归复制整个子对象树
                 ↓
          两个对象完全独立

实现深拷贝的三种方式
  ① 递归 clone 每个引用字段（要求所有类都实现 Cloneable）
  ② 序列化 + 反序列化（要求 Serializable，慢但通用）
  ③ 手动 new 一个新对象逐字段赋值（最笨但最可控）

注意：clone 不调用构造器！
  所以 final 字段、构造器里的校验逻辑都会被绕过
```

图解说明：

- 浅拷贝的坑是**共享引用字段**：克隆出来的对象改了子对象，原对象也变了。
- `Object.clone()` 是 native 方法，**不调用构造器**，直接按内存布局复制——所以构造器里的校验和初始化逻辑不会执行。
- 序列化深拷贝通用但慢，且要求所有字段可序列化；性能敏感时用手动复制。
- 原型模式的适用前提是「创建代价高于拷贝代价」，如果对象很简单，`new` 就够了。

## 怎么选模式

```mermaid
flowchart TD
    A[遇到一个设计需求] --> B{是创建对象的问题吗?}
    B -->|是| C{要控制实例数?}
    C -->|是| D[单例]
    C -->|否| E{构造参数多且可选?}
    E -->|是| F[建造者]
    E -->|否| G{创建代价高且对象相似?}
    G -->|是| H[原型]
    G -->|否| I[工厂方法 / 抽象工厂]
    B -->|否| J{是结构问题吗?}
    J -->|接口不兼容| K[适配器 事后 / 桥接 事前]
    J -->|要加功能| L[装饰器]
    J -->|要控制访问| M[代理]
    J -->|树形结构| N[组合]
    J -->|子系统太复杂| O[外观]
    J -->|对象太多| P[享元]
    J -->|否，行为问题| Q{有没有状态流转?}
    Q -->|有| R[状态]
    Q -->|无| S{算法可替换?}
    S -->|是| T[策略]
    S -->|否| U{需要撤销/排队?}
    U -->|是| V[命令]
    U -->|否| W{流程固定步骤可变?}
    W -->|是| X[模板方法]
    W -->|否| Y{一对多通知?}
    Y -->|是| Z[观察者]
    Y -->|否| AA[可能不需要模式]
```

图解说明：

- 这棵决策树按「问题类型 → 变化方向 → 关键判别问题」逐层收敛，每层只问一个可回答的问题。
- 最后的出口「可能不需要模式」很重要：**很多代码不需要任何模式**，直接写 if-else 更清楚。
- 决策树的价值不在于自动化选型，而在于**逼你把问题说清楚**——当你说不出「变化从哪个方向来」时，说明需求还没搞明白。
- 建议把这棵树记成几个判别问题而不是整棵树：接口变了吗？谁创建的？有状态流转吗？谁决定用哪个？

## 场景选型速查

| 业务场景 | 推荐模式 | 理由 |
|---|---|---|
| 支付方式（支付宝/微信/银行卡） | 策略 | 算法平等可换，客户选择 |
| 订单状态流转 | 状态 | 有严格迁移规则，行为随状态变 |
| 审批流多级处理 | 责任链 | 处理者依次尝试，谁处理谁负责 |
| 给 HTTP 请求加日志/鉴权/限流 | 代理（AOP） | 控制访问，客户无感知 |
| 给 IO 流加缓冲/压缩/加密 | 装饰器 | 功能可任意叠加 |
| 对接多个第三方支付 SDK | 适配器 | 各 SDK 接口不一，需要统一 |
| 文件系统/菜单/组织架构 | 组合 | 天然树形，统一处理 |
| 封装一组复杂初始化步骤 | 外观 | 简化调用，集中处理顺序与补偿 |
| 大批量字符串拼接 | 建造者（StringBuilder） | 分步构造复杂对象 |
| 配置中心推送变更通知 | 观察者 / 发布订阅 | 一对多依赖 |
| 数据库连接池 | 享元（池化） | 共享昂贵对象 |
| Spring 容器启动流程 | 模板方法 | 骨架固定，钩子可变 |
| 框架按规则选择处理器 | 委派 | 运行时路由到不同执行者 |
| 撤销/重做功能 | 命令 + 备忘录 | 请求对象化 + 状态快照 |
| 全局唯一配置对象 | 单例 | 控制实例数 |

图解说明：

- 这张表是**从场景反查模式**，比从模式正查更符合日常工作的思维方式。
- 同一场景可能对应多个模式（配置推送既是观察者也可以是发布订阅），选哪个取决于**是否需要异步/跨进程**。
- 「理由」这一列比模式名更重要：它记录了判别标准，忘了模式名时看理由就能想起来。
- 遇到表格里没有的场景，回到上面的决策树按问题类型逐层判断。

## 常见误区

- **「模式越多越专业」**：相反，能不用模式解决的问题用了模式，就是给团队增加理解成本。
- **「装饰器和代理是同一个」**：结构一样、意图不同；装饰器增强、代理控制，一个客户主动包一个框架隐式包。
- **「策略和状态一样」**：策略是客户从外部选，状态是内部自动切；状态有迁移规则，策略没有。
- **「单例用 DCL 就够了」**：DCL 必须配 `volatile`，且挡不住反射和反序列化；需要强保证时用枚举。
- **「模板方法比策略好」**：模板用继承（编译期绑定、占继承位），策略用组合（运行时可换），优先组合。
- **「观察者就是发布订阅」**：有没有 Broker、是否异步、能否跨进程，三条都不一样。

## 相关笔记

- [什么是设计模式？](what-are-design-patterns.md)
- [创建型模式](creational-patterns.md)
- [结构型模式](structural-patterns.md)
- [行为型模式](behavioral-patterns.md)
- [设计原则](design-principles.md)
