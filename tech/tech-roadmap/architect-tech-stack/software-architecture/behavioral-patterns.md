---
title: 行为型模式
notebook: 专业路线
section: 架构师技术栈 / 软件架构设计
source: OneNote 本地全文索引导出
---

# 行为型模式

> **一句话**：创建型管「怎么造对象」，结构型管「怎么拼对象」，**行为型管「对象之间怎么协作、职责怎么分配、算法怎么替换」**。

行为型模式

## 全景：行为型模式在解决哪几类问题

```mermaid
mindmap
  root((行为型模式))
    封装变化的行为
      Strategy 策略
      State 状态
      Command 命令
      Template 模板
    对象间通信
      Observer 观察者
      Delegate 委派
      Mediator 中介者
    遍历与访问
      Iterator 迭代器
      Visitor 访问者
    责任链与算法骨架
      Chain of Responsibility 责任链
      Template 模板
```

图解说明：

- 行为型模式可以按「解决什么」粗分四类：把会变的算法封装起来（策略/状态/命令）、让对象解耦通信（观察者/委派/中介者）、遍历容器（迭代器/访问者）、组织流程（责任链/模板）。
- 它们共同的思路是**把「谁来做」和「什么时候做」分离**：策略分离了算法与使用者，命令分离了请求与执行者，观察者分离了事件与响应者。
- 行为型模式最容易互相混淆的是 Strategy / State / Command 三兄弟，以及 Template / Delegate / 责任链，都放到后面专门对比。
- 选型口诀：**同一个行为有多种实现 → 策略；行为随状态变化 → 状态；要把请求排队/撤销 → 命令；流程固定步骤可变 → 模板；一对多通知 → 观察者**。

## 【Strategy 策略模式】接口 ----> 多个实现类（相同的接口，不同的实现）

定义了算法簇，分别封装起来，让它们之间可以相互替换，此模式让算法的变化独立于使用算法的客户。

策略模式是一种面向接口的编程模式，其行为接口实现类也被独立了出来，接口有多种不同的实现。而不是让具体的类去实现这些行为接口。创建对象时，指定其行为接口的具体实现类。

```mermaid
classDiagram
    class Strategy {
        <<interface>>
        +doAlgorithm(data) result
    }
    class ConcreteStrategyA {
        +doAlgorithm(data) result
    }
    class ConcreteStrategyB {
        +doAlgorithm(data) result
    }
    class ConcreteStrategyC {
        +doAlgorithm(data) result
    }
    class Context {
        -Strategy strategy
        +setStrategy(Strategy)
        +execute(data) result
    }
    Strategy <|.. ConcreteStrategyA
    Strategy <|.. ConcreteStrategyB
    Strategy <|.. ConcreteStrategyC
    Context o-- Strategy : 持有（组合）
```

图解说明：

- `Context` 持有的是 `Strategy` **接口**，不是任何具体类，所以运行时可以随意替换具体策略。
- 关键点：`Context.execute()` 里只写「调用 strategy.doAlgorithm()」，所有 if-else 分支都被消灭到策略实现类内部。
- 注意箭头是**组合（实心菱形）而非继承**——这正是「多用组合，少用继承」的体现。
- 「创建对象时，指定其行为接口的具体实现类」说的是：策略的选择发生在**装配期**（构造 Context 时），而不是运行期硬编码。

Java 骨架：

```java
// 策略接口
public interface DiscountStrategy {
    BigDecimal apply(BigDecimal originPrice);
}

public class NoDiscount implements DiscountStrategy {
    @Override public BigDecimal apply(BigDecimal p) { return p; }
}

public class PercentDiscount implements DiscountStrategy {
    private final BigDecimal rate;
    public PercentDiscount(BigDecimal rate) { this.rate = rate; }
    @Override public BigDecimal apply(BigDecimal p) {
        return p.multiply(rate).setScale(2, RoundingMode.HALF_UP);
    }
}

public class FullReduction implements DiscountStrategy {
    private final BigDecimal threshold, minus;
    public FullReduction(BigDecimal threshold, BigDecimal minus) {
        this.threshold = threshold; this.minus = minus;
    }
    @Override public BigDecimal apply(BigDecimal p) {
        return p.compareTo(threshold) >= 0 ? p.subtract(minus) : p;
    }
}

// 上下文：只依赖接口
public class OrderPricing {
    private DiscountStrategy strategy;

    public OrderPricing(DiscountStrategy strategy) { this.strategy = strategy; }

    public void setStrategy(DiscountStrategy s) { this.strategy = s; }

    public BigDecimal settle(BigDecimal originPrice) {
        return strategy.apply(originPrice);   // 没有任何 if-else
    }
}

// 使用
OrderPricing pricing = new OrderPricing(new PercentDiscount(new BigDecimal("0.8")));
pricing.setStrategy(new FullReduction(new BigDecimal("200"), new BigDecimal("30")));
```

图解说明（代码细节）：

- `OrderPricing` 里**没有 import 任何具体策略类**，新增打折方式只需新加一个实现类，`OrderPricing` 一行不改。
- `setStrategy()` 让策略可以在运行时切换（比如会员等级变化时），这是策略与「模板/继承」相比的最大优势。
- 策略对象通常是无状态的，可以做成单例或 Spring Bean 复用；带参数的策略（如 `PercentDiscount`）则按需 new。
- 反例：如果 `settle()` 里写 `if (type == PERCENT) {...} else if (type == FULL) {...}`，那就是把策略又塞回上下文，等于没用模式。

### 策略模式与 if-else 的对照

```text
改造前（条件分支膨胀）              改造后（策略 + 注册表）
                                     
if (type == 1) { ... }               Map<Integer, DiscountStrategy> registry;
else if (type == 2) { ... }          registry.put(1, new PercentDiscount(...));
else if (type == 3) { ... }          registry.put(2, new FullReduction(...));
else if (type == 4) { ... }  ← 加分支  registry.put(3, new CouponDiscount(...));
  ↑ 改一处影响所有分支                       ↑ 加一行，不动已有代码
  ↑ 圈复杂度随分支线性增长                   ↑ 圈复杂度恒定
```

图解说明：

- 策略模式最直接的价值是**让圈复杂度停止增长**：原来加一个分支全量方法都要回归测试，改完只需测新策略类。
- 配合 Spring 时可以用 `Map<String, DiscountStrategy>` 自动注入，Bean 名字就是策略 key，连注册表都省了。
- 但要克制：**只有 2~3 个稳定分支且不常变时，if-else 更易读**，过早策略化是另一种形式的过度设计。

## 【Command 命令模式】

将"请求"封装成对象，以便使用不同的请求、队列或者日志来参数化其他对象。命令模式也支持可撤销的操作。

```mermaid
sequenceDiagram
    participant C as 客户端 Invoker
    participant Q as 命令队列
    participant Cmd as Command 对象
    participant R as Receiver 接收者
    C->>Cmd: 创建具体命令（绑定 Receiver）
    C->>Q: 放入队列
    Q->>Cmd: execute()
    Cmd->>R: 调用真正的业务方法
    R-->>Cmd: 执行结果
    Note over C,Cmd: 需要撤销时调用 Cmd.undo()
```

图解说明：

- 命令模式把「一次请求」变成一个**一等对象**：可以存进队列、可以写进日志、可以序列化重放、可以 `undo()`。
- 三个角色必须分清：`Invoker`（发起者，只管调用）、`Command`（封装请求）、`Receiver`（真正干活的对象）。
- 因为请求成了数据，**排队、异步、延迟执行、事务回滚**这些能力才成为可能——这是命令模式不可替代的地方。
- `undo()` 的实现方式通常是命令对象内部记下执行前的状态（备忘录），或做反向操作。

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute()
        +undo()
    }
    class LightOnCommand {
        -Light light
        +execute()
        +undo()
    }
    class LightOffCommand {
        -Light light
        +execute()
        +undo()
    }
    class RemoteControl {
        -Command[] slots
        -Deque~Command~ history
        +pressButton(int)
        +pressUndo()
    }
    class Light {
        +on()
        +off()
    }
    Command <|.. LightOnCommand
    Command <|.. LightOffCommand
    RemoteControl o-- Command : 持有多个
    LightOnCommand --> Light : 绑定接收者
    LightOffCommand --> Light : 绑定接收者
```

图解说明：

- `RemoteControl`（Invoker）**完全不知道 Light 的存在**，它只认识 `Command` 接口，所以换设备只需换命令。
- `history` 栈是撤销能力的关键：每次 `execute()` 前 `push`，`undo()` 时 `pop` 并调用命令自己的反向操作。
- 命令对象可以组合成「宏命令」（一个 Command 内部持有一组 Command），实现「一键执行多个动作 + 一键撤销」。
- 典型应用：GUI 按钮/菜单、线程池任务（`Runnable`）、消息队列消息、数据库事务日志。

Java 骨架：

```java
public interface Command {
    void execute();
    void undo();
}

public class Light {
    public void on()  { System.out.println("灯亮了"); }
    public void off() { System.out.println("灯灭了"); }
}

public class LightOnCommand implements Command {
    private final Light light;
    public LightOnCommand(Light light) { this.light = light; }
    @Override public void execute() { light.on(); }
    @Override public void undo()    { light.off(); }   // 反向操作即撤销
}

// 调用者：只认识 Command
public class RemoteControl {
    private final Command[] slots = new Command[7];
    private final Deque<Command> history = new ArrayDeque<>();

    public void setCommand(int slot, Command cmd) { slots[slot] = cmd; }

    public void pressButton(int slot) {
        Command cmd = slots[slot];
        if (cmd == null) return;
        cmd.execute();
        history.push(cmd);          // 记录历史，供撤销
    }

    public void pressUndo() {
        if (history.isEmpty()) return;
        history.pop().undo();
    }
}
```

图解说明（代码细节）：

- `undo()` 实现为 `light.off()` 是最简情形；真实撤销（如「删除文件」）需要在命令里保存被删内容，这就要配合备忘录模式。
- `history` 用栈（`Deque` 的 `push/pop`）保证「后执行的先撤销」，这是撤销栈的标准做法。
- `slots` 数组让遥控器可以预置多个命令，运行时再按按钮——这就是「用不同的请求参数化其他对象」。
- 反例：把 `pressButton` 写成 `if (slot == 0) light.on(); else if (slot == 1) light.off();`，Invoker 就和 Receiver 绑死了，命令模式的价值归零。

## 【Template 模板模式】

在一个方法中定义一个算法的骨架，而将一些步骤延迟到子类中。模板方法使得子类可以在不改变算法结构的情况下，重新定义算法中的某些步骤。

```mermaid
flowchart TD
    A[模板方法 process 固定骨架] --> B[step1 固定实现]
    B --> C{step2 钩子<br/>是否需要?}
    C -->|是| D[调用抽象方法 doStep2<br/>由子类实现]
    C -->|否| E[跳过]
    D --> F[step3 固定实现<br/>如释放资源]
    E --> F
    F --> G[结束]
```

图解说明：

- 模板方法的本质是**「流程固定、细节可变」**：骨架在父类的普通方法里，可变点以抽象方法或钩子方法暴露。
- 有两类可变点：**抽象方法**（子类必须实现）和**钩子方法**（父类给默认实现，子类可选覆盖）。
- 它是「好莱坞原则」的典型：「别调用我们，我们会调用你」——子类不主动调父类，而是父类在合适时机回调子类。
- 与策略模式的核心差别：模板用**继承**在编译期绑定，策略用**组合**在运行期替换。

Java 骨架：

```java
public abstract class DataProcessor {

    // 模板方法：final，禁止子类改变流程
    public final void process() {
        readData();                 // 固定
        if (needValidate()) {       // 钩子：子类可选覆盖
            validate();
        }
        doTransform();              // 抽象：子类必须实现
        writeData();                // 固定
    }

    protected void readData()  { System.out.println("读取数据"); }
    protected void writeData() { System.out.println("写出数据"); }
    protected void validate()  { System.out.println("默认校验"); }

    // 钩子：默认不校验
    protected boolean needValidate() { return false; }

    // 抽象步骤
    protected abstract void doTransform();
}

public class CsvProcessor extends DataProcessor {
    @Override protected void doTransform() { System.out.println("按逗号切分"); }
    @Override protected boolean needValidate() { return true; }
}

public class JsonProcessor extends DataProcessor {
    @Override protected void doTransform() { System.out.println("解析 JSON 树"); }
}
```

图解说明（代码细节）：

- `process()` 必须声明 `final`，否则子类会覆盖整个流程，模板模式就退化成普通继承。
- 钩子 `needValidate()` 提供默认值 `false`，子类按需覆盖——比强制实现一堆抽象方法灵活得多。
- 缺点是**继承带来的强耦合**：父类改流程要编译所有子类，所以模板方法适合流程确实稳定的场景。
- JDK 里的 `AbstractList`、`InputStream`、`HttpServlet` 都是模板方法；Spring 的 `JdbcTemplate`、`AbstractApplicationContext.refresh()` 也是同一思路。

## 【Delegate 委派模式】

委派模式的核心是「**任务来了，我判断该谁做，然后转交出去**」——调用方和执行方都不需要知道对方，委派者负责分派。

```mermaid
sequenceDiagram
    participant C as 调用方 BOSS
    participant D as 委派者 Dispatcher
    participant W1 as Worker A
    participant W2 as Worker B
    C->>D: doTask(task)
    D->>D: 判断任务类型 / 负载
    alt 属于 A 的领域
        D->>W1: execute(task)
        W1-->>D: 结果
    else 属于 B 的领域
        D->>W2: execute(task)
        W2-->>D: 结果
    end
    D-->>C: 结果（调用方不知道谁做的）
```

图解说明：

- 委派者**不干活只分派**，它持有一组 Worker 引用，按规则（类型、负载、优先级）把任务转交。
- 与策略模式的区别：策略是「上下文主动选一个算法用」，委派是「接收任务后转交给合适的执行者」，委派者自己承担路由职责。
- 与代理（Proxy）的区别：代理是**一对一**且不改变接口语义（做增强），委派是**一对多**的路由分派。
- 实践中常与策略模式叠用：委派者用 `Map<String, Worker>` 注册表做路由，每个 Worker 内部又是一个策略实现。

Java 骨架：

```java
public interface Worker {
    void execute(String task);
}

public class BackendWorker implements Worker {
    @Override public void execute(String task) { System.out.println("后端处理: " + task); }
}

public class FrontendWorker implements Worker {
    @Override public void execute(String task) { System.out.println("前端处理: " + task); }
}

// 委派者：只做路由，不实现业务
public class Dispatcher {
    private final Map<String, Worker> registry = new HashMap<>();

    public Dispatcher() {
        registry.put("backend", new BackendWorker());
        registry.put("frontend", new FrontendWorker());
    }

    public void dispatch(String type, String task) {
        Worker worker = registry.get(type);
        if (worker == null) {
            throw new IllegalArgumentException("未知任务类型: " + type);
        }
        worker.execute(task);   // 转交，自己不干活
    }
}
```

图解说明（代码细节）：

- `Dispatcher` 里没有任何业务逻辑，只有「查表 + 转发」，这是委派模式的标志。
- `registry` 可以改成 Spring 的 `Map<String, Worker>` 注入，新增 Worker 自动注册，无需改 `Dispatcher`。
- 反例是在 `dispatch()` 里写业务逻辑（校验、事务、计算），那就变成了「胖委派者」，职责不清。
- 委派与外观（Facade）也不同：外观是把多个子系统封装成一个入口，委派是在多个执行者之间做选择。

## 【Observer 观察者模式】（发布/订阅模式）注册观察者列表，调用观察者方法

观察者模式定义了对象之间一对多的关系。

主题（也就是可观察者）用一个共同的接口来更新观察者。

观察者和可观察者之间用松耦合方式结合，可观察者不知道观察者的细节，只知道观察者实现了观察者接口。

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +registerObserver(Observer o)
        +removeObserver(Observer o)
        +notifyObservers()
    }
    class ConcreteSubject {
        -List~Observer~ observers
        -state
        +registerObserver(Observer o)
        +removeObserver(Observer o)
        +notifyObservers()
        +getState()
        +setState(state)
    }
    class Observer {
        <<interface>>
        +update()
    }
    class ConcreteObserverA {
        +update()
    }
    class ConcreteObserverB {
        +update()
    }
    Subject <|.. ConcreteSubject
    Observer <|.. ConcreteObserverA
    Observer <|.. ConcreteObserverB
    ConcreteSubject o-- Observer : 观察者列表
```

图解说明：

- 主题持有 `List<Observer>`，状态变化时遍历调用 `update()`——这就是「一对多」的物理实现。
- 松耦合体现在：主题**只知道 `Observer` 接口**，不知道观察者具体类、不知道有几个、不知道它们做什么。
- 观察者可以随时 `register` / `remove`，主题代码完全不用改，符合开闭原则。
- 注意观察者模式是**同步阻塞**的：`notifyObservers()` 会一个一个顺序调用，慢观察者会拖慢主题。

Subject(主题) Observer(观察者)

```java
public interface Subject {

    public void registerObserver(Observer o);

    public void removeObserver(Observer o);

    public void notifyObservers();

}

public interface Observer {

    public void update();

}
```

图解说明（接口设计要点）：

- `Subject` 三个方法对应「增、删、通知」，是最经典的最小接口；Java 内置的 `Observable` 也是这个形状。
- `Observer.update()` 无参的写法依赖观察者**反查主题状态**（`subject.getState()`），好处是接口稳定，坏处是观察者必须持有主题引用。
- 另一种写法是 `update(Object arg)` 把数据推给观察者（推模型），反查的叫拉模型；推模型解耦更彻底，拉模型数据更全。
- `registerObserver` 用 `List` 存即可，但要注意**在遍历时修改列表**会抛 `ConcurrentModificationException`。

```mermaid
sequenceDiagram
    participant S as 主题 Subject
    participant A as 观察者 A
    participant B as 观察者 B
    participant C as 观察者 C
    A->>S: registerObserver(A)
    B->>S: registerObserver(B)
    C->>S: registerObserver(C)
    Note over S: setState 触发变化
    S->>A: update()
    S->>B: update()
    S->>C: update()
    Note over S,B: B 取消订阅
    B->>S: removeObserver(B)
    Note over S: 再次变化
    S->>A: update()
    S->>C: update()
    Note over S: B 不再收到通知
```

图解说明：

- 图中展示了完整的生命周期：注册 → 状态变更通知 → 取消注册 → 后续不再通知。
- **顺序调用是观察者模式的默认行为**，所以如果某个观察者做耗时操作，会阻塞后续所有观察者。
- 改进方式：通知前拷贝一份列表（`new ArrayList<>(observers)`）避免并发修改；或改成异步（线程池 / 事件总线 / 消息队列）。
- 现实中的「发布/订阅」通常比观察者更松：发布者和订阅者之间隔着一个 Broker（Kafka、Redis pub/sub、MQ），双方互不可见。

Java 骨架：

```java
public class WeatherStation implements Subject {
    private final List<Observer> observers = new ArrayList<>();
    private float temperature;

    @Override public void registerObserver(Observer o) {
        if (o != null && !observers.contains(o)) observers.add(o);
    }

    @Override public void removeObserver(Observer o) { observers.remove(o); }

    @Override public void notifyObservers() {
        // 遍历副本，避免观察者在 update 中注销自己导致 ConcurrentModificationException
        for (Observer o : new ArrayList<>(observers)) {
            o.update();
        }
    }

    public void setTemperature(float t) {
        this.temperature = t;
        notifyObservers();          // 状态变化即通知
    }

    public float getTemperature() { return temperature; }
}

// 观察者：反查主题（拉模型）
public class PhoneDisplay implements Observer {
    private final WeatherStation station;
    public PhoneDisplay(WeatherStation station) {
        this.station = station;
        station.registerObserver(this);   // 构造时自动注册
    }
    @Override public void update() {
        System.out.println("手机显示温度: " + station.getTemperature());
    }
}
```

图解说明（代码细节）：

- `new ArrayList<>(observers)` 是**必须**的防御：如果观察者在 `update()` 里调 `removeObserver(this)`，直接遍历原列表会抛并发修改异常。
- `registerObserver` 里的 `contains` 检查避免重复注册同一对象（依赖 `equals`，注意重写风险）。
- 观察者持有主题引用（拉模型）会让两者双向依赖；想彻底解耦就改成 `update(Object arg)` 推模型。
- 反例：主题直接 `new PhoneDisplay()` 并调用它的方法——那就退化成硬编码调用，不是观察者模式。

### 观察者 vs 发布订阅

| 维度 | 观察者 Observer | 发布订阅 Pub/Sub |
|---|---|---|
| 中间人 | 无，主题直接持有观察者列表 | 有 Broker（消息队列/事件总线） |
| 耦合 | 发布者知道订阅者接口 | 发布者与订阅者互不可见 |
| 跨进程 | 不支持（同进程） | 支持（跨进程、跨机器） |
| 时序 | 同步阻塞 | 可异步、可削峰 |
| 典型实现 | JDK Observable、Spring Event | Kafka、RabbitMQ、Redis pub/sub |

图解说明（读表要点）：

- 两者常被混称，但**中间人**是关键区别：观察者没有 Broker，主题必须自己维护订阅列表。
- 需要削峰填谷、跨服务通知时必须用发布订阅；进程内的 UI 事件、领域事件用观察者更轻。
- Spring 的 `ApplicationEvent` 是进程内观察者（同步），要异步就加 `@Async` 或换成 MQ。
- 观察者模式的一个隐患是**内存泄漏**：观察者注册后忘记注销，主题会一直持有它的引用。

## 【迭代器模式】提供一种方法顺序访问一个聚合对象中的各个元素，而又不暴露其内部的表示。

```mermaid
classDiagram
    class Aggregate {
        <<interface>>
        +iterator() Iterator
    }
    class ConcreteAggregate {
        -items
        +iterator() Iterator
    }
    class Iterator {
        <<interface>>
        +hasNext() boolean
        +next() Object
    }
    class ConcreteIterator {
        -aggregate
        -cursor
        +hasNext() boolean
        +next() Object
    }
    Aggregate <|.. ConcreteAggregate
    Iterator <|.. ConcreteIterator
    ConcreteAggregate ..> ConcreteIterator : 创建
    ConcreteIterator --> ConcreteAggregate : 持有引用
```

图解说明：

- 迭代器把「遍历逻辑」从容器里抽出来，容器只负责存数据，迭代器负责「游标 + 下一个」。
- 核心价值：**不暴露内部表示**。调用方用 `while (it.hasNext())` 遍历，不需要知道底层是数组、链表还是树。
- 好处是容器可以换内部实现（数组 → 链表）而遍历代码一行不改，同时一个容器可以有多个独立游标。
- Java 的 `java.util.Iterator` 就是这个接口，enhanced for 循环（for-each）编译后就是用迭代器实现的。

```java
// Java 自带迭代器接口
public interface Iterator<E> {
    boolean hasNext();
    E next();
    default void remove() { throw new UnsupportedOperationException(); }
}

// 自定义聚合与迭代器
public class NameBag implements Iterable<String> {
    private final String[] items;
    private int size = 0;

    public NameBag(int capacity) { items = new String[capacity]; }

    public void add(String s) { items[size++] = s; }

    @Override
    public Iterator<String> iterator() {
        return new Iterator<String>() {
            private int cursor = 0;      // 游标独立于容器

            @Override public boolean hasNext() { return cursor < size; }
            @Override public String next() {
                if (!hasNext()) throw new NoSuchElementException();
                return items[cursor++];
            }
        };
    }
}

// 使用：遍历代码完全不关心内部是数组
for (String s : bag) { System.out.println(s); }
```

图解说明（代码细节）：

- 实现 `Iterable<T>` 就能用 for-each 语法糖，编译器会自动翻译成迭代器调用。
- 匿名内部类里的 `cursor` 是**每次调用 `iterator()` 新建的独立游标**，所以可以多个线程各持一个迭代器（容器本身仍非线程安全）。
- `next()` 在无元素时必须抛 `NoSuchElementException`，不能返回 null（null 可能是合法元素）。
- 反例：给容器加 `getByIndex(int)` 让调用方自己 `for (int i=0; i<bag.size(); i++)` 遍历——一旦换成链表，调用代码全废。

## 【状态模式】允许对象在内部状态改变时改变它的行为，对象看起来好像修改了它的类。

```mermaid
stateDiagram-v2
    [*] --> 空闲
    空闲 --> 行驶: 启动
    行驶 --> 空闲: 停车
    行驶 --> 倒车: 挂倒挡
    倒车 --> 空闲: 停车
    空闲 --> 故障: 抛锚
    行驶 --> 故障: 抛锚
    故障 --> 空闲: 维修完成
    note right of 行驶
      每种状态下 同样的方法
      (如 speedUp) 行为不同
    end note
```

图解说明：

- 状态模式把「状态相关的行为」拆成若干状态类，Context 持有一个当前状态对象，方法调用直接委托给它。
- 效果是「对象看起来好像修改了它的类」：同一个 `speedUp()` 调用，在「空闲」态和「行驶」态表现完全不同。
- 它消灭的是**状态相关的巨型 if-else / switch**（`if (state == A) {...} else if (state == B) {...}`），把每个分支变成一个状态类。
- 状态转换可以放在 Context 里集中管理（清晰），也可以放在各状态类里（灵活但容易散乱）。

```mermaid
classDiagram
    class State {
        <<interface>>
        +handle(Context ctx)
    }
    class IdleState {
        +handle(Context ctx)
    }
    class RunningState {
        +handle(Context ctx)
    }
    class Context {
        -State state
        +setState(State)
        +request()
    }
    State <|.. IdleState
    State <|.. RunningState
    Context o-- State : 当前状态
    IdleState ..> Context : 触发转换
    RunningState ..> Context : 触发转换
```

图解说明：

- `Context.request()` 里只有一行 `state.handle(this)`，所有状态分支都进了状态类。
- 状态类通常会调用 `ctx.setState(new XxxState())` 触发转换，这就是状态机在代码里的落点。
- 注意 `Context` 与 `State` 是**双向依赖**（Context 持有状态，状态要改 Context），这是状态模式与策略模式的重要差别。
- 新增一个状态只需加一个类并修改相邻状态的转换代码，改动范围局部。

Java 骨架：

```java
public interface State {
    void handle(Context ctx);
}

public class Context {
    private State state;
    public Context(State initial) { this.state = initial; }
    public void setState(State s) { this.state = s; }
    public void request() { state.handle(this); }   // 委托给当前状态
}

public class IdleState implements State {
    @Override public void handle(Context ctx) {
        System.out.println("空闲态：启动发动机");
        ctx.setState(new RunningState());      // 转换由状态类自己触发
    }
}

public class RunningState implements State {
    @Override public void handle(Context ctx) {
        System.out.println("行驶态：踩刹车停车");
        ctx.setState(new IdleState());
    }
}
```

图解说明（代码细节）：

- 同样的 `request()` 调用，第一次打印「启动」并切到行驶态，第二次打印「踩刹车」并切回空闲态——行为随状态变化。
- 如果状态类很多且转换复杂，可以把转换表抽出来做成配置（状态 + 事件 → 新状态），避免状态类之间互相引用。
- 反例：`request()` 里写 `switch (state) { case IDLE: ...; case RUNNING: ...; }`，每加一个状态都要改这个 switch，违反开闭原则。
- 工程提示：状态对象若无状态字段可以做成单例复用，避免每次转换都 `new`。

## 策略 / 状态 / 命令 三兄弟对比

| 维度 | Strategy 策略 | State 状态 | Command 命令 |
|---|---|---|---|
| 意图 | 算法可互换 | 行为随状态变化 | 请求封装成对象 |
| 谁决定切换 | 客户端显式 `setStrategy` | 状态类/Context 内部自动转换 | Invoker 调度执行 |
| 客户端是否知道 | 知道有多个策略可选 | 通常不知道状态机细节 | 不需要知道 Receiver |
| 对象关系 | Context → Strategy 单向 | Context ⇄ State 双向 | Invoker → Command → Receiver |
| 附加能力 | 无 | 状态转换约束 | 排队、日志、撤销、宏命令 |
| 典型场景 | 折扣、支付渠道、排序算法 | 订单状态机、TCP 连接、电梯 | 按钮、任务队列、事务 |

图解说明（读表要点）：

- 三个模式的**类图几乎一样**（都是 Context 持有接口），区别在**语义与谁触发切换**。
- 策略模式里切换是外部显式的（客户挑算法）；状态模式里切换是内部自动的（对象自己变）。
- 命令模式多了一层 Receiver，并且命令对象本身是「可存储的数据」，所以能排队和撤销。
- 判断口诀：**同样的方法不同实现选策略，同样的方法在不同阶段表现不同选状态，要排队撤销选命令**。

## 模板 / 委派 / 责任链 对比

| 维度 | Template 模板 | Delegate 委派 | Chain of Responsibility 责任链 |
|---|---|---|---|
| 机制 | 继承 + 抽象方法/钩子 | 组合 + 路由注册表 | 组合 + 链式传递 |
| 绑定时机 | 编译期（继承） | 运行期（查表） | 运行期（沿链传递） |
| 扩展方式 | 加子类 | 加 Worker 注册 | 加链节点 |
| 是否处理请求 | 父类控制全流程 | 委派者只选人 | 每个节点决定处理或传递 |
| 典型场景 | 固定流程的数据处理 | 按类型分派任务 | 过滤器、拦截器、审批流 |

图解说明（读表要点）：

- 模板是唯一用**继承**的，绑定在编译期，所以灵活性最低但结构最清晰。
- 委派是「一对一选一个」，责任链是「沿链依次询问，直到有人处理」——前者是路由，后者是筛选。
- Spring MVC 的 `HandlerInterceptor`、Servlet 的 `Filter`、Netty 的 `ChannelPipeline` 都是责任链。
- 三者常组合：责任链的每个节点内部用模板方法定流程，用委派选具体执行者。

## 行为型模式常见误区

- **「策略模式就是消除 if-else」**：策略消除的是**变化的算法分支**，只有两三个稳定分支时 if-else 更好读。
- **「观察者不会泄漏」**：忘记 `removeObserver` 会让主题一直强引用观察者，是典型的内存泄漏源。
- **「模板方法可以随便覆盖流程」**：覆盖 `final` 模板方法会破坏整个模式的契约，子类只能覆盖钩子和抽象步骤。
- **「状态模式和策略模式一样」**：状态是对象自己随生命周期变，策略是外部挑；状态模式里 Context 与 State 互相依赖。
- **「命令模式就是为了撤销」**：撤销只是能力之一，排队、日志、异步、事务才是它更常见的用途。
- **「迭代器模式已经过时」**：只要容器内部结构可能变、且需要多种遍历方式，迭代器仍然是最干净的解法。

## 相关笔记

- [什么是设计模式？](what-are-design-patterns.md)
- [创建型模式](creational-patterns.md)
- [各设计模式对比总结及应用场景](design-patterns-comparison-and-scenarios.md)
- [结构型模式](structural-patterns.md)
- [设计原则](design-principles.md)
