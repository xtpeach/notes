---
title: 创建型模式
notebook: 专业路线
section: 架构师技术栈 / 软件架构设计
source: OneNote 本地全文索引导出
---

# 创建型模式

> **一句话**：创建型模式解决的都是同一个问题——**如何把「new 具体类」这件事从业务代码里赶出去**，让「用哪个类」这个决定可以延后、可配置、可替换。

创建型模式

## 全景：五个模式各管哪一段

```mermaid
flowchart TD
    A[业务代码需要对象] --> B{创建的难度/关注点}
    B -->|只有一个类<br/>但要全局唯一| C[Singleton 单例]
    B -->|一个产品<br/>但要由子类决定具体类| D[Factory Method 工厂方法]
    B -->|一族相关产品<br/>要成组替换| E[Abstract Factory 抽象工厂]
    B -->|对象初始化代价极高<br/>且内容相似| F[Prototype 原型]
    B -->|构造过程很多步<br/>且步骤可变化| G[Builder 建造者]
    C --> H[控制实例个数]
    D --> I[控制「哪一个类」]
    E --> J[控制「哪一族类」]
    F --> K[控制「复制而非新建」]
    G --> L[控制「构造步骤」]
```

图解说明：

- 创建型模式的核心价值不是「创建对象」，而是**把创建的决定权和业务逻辑解耦**。业务代码只管「我要一个 Logger」，不管它是 FileLogger 还是 KafkaLogger。
- 五个模式分别管不同的自由度：单例管「几个」、工厂方法管「哪个类」、抽象工厂管「哪一族」、原型管「怎么复制」、建造者管「分几步」。
- 实际工程里它们经常叠着用：Spring 的 `BeanFactory` 本身是工厂方法 + 抽象工厂的混合体，Bean 的作用域（singleton / prototype）又是单例与原型语义的直接体现。
- 选错模式的典型症状：满地 `new XxxImpl()` 导致改一处实现要动几十个文件，说明该上工厂；`getInstance()` 到处出现且有并发问题，说明单例实现选错了。

## 【Factory 工厂模式】BeanDefinition BeanFactory

定义了一个创建对象的接口，但由子类决定要实例化的类是哪一个。工厂方法让类把实例化推迟到子类。

### 三条「远离 new」的具体准则

(1)变量不可以持有具体类的引用（如果使用new，就会持有具体类的引用。你可以改用工厂来避开这样的做法）。

(2)不要让类派生自具体类（如果派生自具体类，你就会依赖具体类。请派生自一个抽象，接口或抽象类）。

(3)不要覆盖基类中已实现的方法（如果覆盖基类已实现的方法，那么你的基类就不是一个真正适合被继承的抽象。基类中已实现的方法，应该由所有的子类共享）。

```text
三条准则分别对应三种「耦合」

  (1) 变量持有具体类引用        → 对象组合层面的耦合
      OrderService service = new AlipayOrderService();
      ~~~ 只要这一行在，业务代码就绑死在 Alipay 上

  (2) 派生自具体类              → 继承层面的耦合
      class MyList extends ArrayList
      ~~~ ArrayList 一改，MyList 就跟着抖

  (3) 覆盖基类已实现的方法      → 行为层面的耦合
      覆盖后子类实际行为 ≠ 基类承诺的行为，LSP 被破坏
```

图解说明：

- 三条准则不是「绝对禁令」，而是**默认规则**。标准库类、JDK 的 `ArrayList`、框架的基类，必要时是可以继承和覆盖的（模板方法模式就依赖覆盖钩子）。
- 准则 (1) 最常用：只要把 `new` 挪进工厂/注入容器，业务代码立刻只依赖接口。
- 准则 (2) 的成本是继承带来的强耦合——父类每加一个方法都可能破坏子类，所以才有「多用组合，少用继承」。
- 准则 (3) 是里氏替换原则的推论：如果子类覆盖了基类已实现的方法，调用方按基类契约写的代码在子类上可能失效。

### 工厂方法（Factory Method）

```mermaid
classDiagram
    class Product {
        <<interface>>
        +use()
    }
    class ConcreteProductA {
        +use()
    }
    class ConcreteProductB {
        +use()
    }
    class Creator {
        <<abstract>>
        +createProduct() Product
        +doWork()
    }
    class ConcreteCreatorA {
        +createProduct() Product
    }
    class ConcreteCreatorB {
        +createProduct() Product
    }
    Product <|.. ConcreteProductA
    Product <|.. ConcreteProductB
    Creator <|-- ConcreteCreatorA
    Creator <|-- ConcreteCreatorB
    ConcreteCreatorA ..> ConcreteProductA : 创建
    ConcreteCreatorB ..> ConcreteProductB : 创建
```

图解说明：

- `Creator` 把「用产品」写在 `doWork()` 里，把「造哪个产品」留给子类的 `createProduct()`——这就是「实例化推迟到子类」。
- 关键在于 `doWork()` **只依赖 `Product` 抽象**，所以新增 `ConcreteProductC` 完全不用改 `doWork()`，符合开闭原则。
- 工厂方法模式的问题：每加一个产品就要加一个 Creator 子类，类数量膨胀；产品很多时改用抽象工厂或配置驱动的简单工厂。
- Spring 的 `FactoryBean<T>` 就是这个模式的变形：`getObject()` 由实现类决定返回什么类型的 Bean。

Java 骨架：

```java
// 产品抽象
public interface Logger {
    void log(String msg);
}

public class FileLogger implements Logger {
    @Override public void log(String msg) {
        System.out.println("[FILE] " + msg);
    }
}

public class KafkaLogger implements Logger {
    @Override public void log(String msg) {
        System.out.println("[KAFKA] " + msg);
    }
}

// 创建者：把「造哪一个」留给子类
public abstract class LogService {
    // 工厂方法
    protected abstract Logger createLogger();

    // 模板逻辑：只用抽象，不关心具体实现
    public void record(String msg) {
        Logger logger = createLogger();
        logger.log(msg);
    }
}

public class FileLogService extends LogService {
    @Override protected Logger createLogger() { return new FileLogger(); }
}

public class KafkaLogService extends LogService {
    @Override protected Logger createLogger() { return new KafkaLogger(); }
}
```

图解说明（代码细节）：

- `record()` 里没有任何 `new XxxLogger()`，它只知道 `Logger` 接口，所以换成任何实现都不用改。
- 缺点也很明显：`FileLogService` 和 `KafkaLogger` 是**配对**的，产品与创建者一起增加，类数量翻倍。
- 如果只是「按类型参数选实现」，用简单工厂（`LoggerFactory.get(type)`）更省类，但会违反开闭原则（加实现要改 switch）。
- 工程上的折中：把 `createLogger()` 做成「查表 + 反射/注册」，既不增加类也不改 switch。

### 抽象工厂（Abstract Factory）

定义抽象工厂模式：抽象工厂模式提供一个接口，用于创建相关或依赖对象的家族，而不需要明确指定具体类。抽象工厂定义了一个接口，所有的具体工厂都必须实现此接口，这个接口包含一组方法用来生产产品。客户的代码中只需涉及抽象工厂，运行时将自动使用实际的工厂。

```mermaid
classDiagram
    class UIFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class DarkThemeFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class LightThemeFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class Button {
        <<interface>>
        +render()
    }
    class Checkbox {
        <<interface>>
        +render()
    }
    class DarkButton
    class LightButton
    class DarkCheckbox
    class LightCheckbox
    UIFactory <|.. DarkThemeFactory
    UIFactory <|.. LightThemeFactory
    Button <|.. DarkButton
    Button <|.. LightButton
    Checkbox <|.. DarkCheckbox
    Checkbox <|.. LightCheckbox
    DarkThemeFactory ..> DarkButton : 创建
    DarkThemeFactory ..> DarkCheckbox : 创建
    LightThemeFactory ..> LightButton : 创建
    LightThemeFactory ..> LightCheckbox : 创建
```

图解说明：

- 与工厂方法最大的区别：**抽象工厂一个工厂管一族产品**（Button + Checkbox 必须风格一致），工厂方法一个工厂只管一个产品。
- 约束力正是它的价值：`DarkThemeFactory` 不可能造出 `LightButton` + `DarkCheckbox` 的错配组合，产品族的一致性由工厂保证。
- 代价是**加产品族容易、加产品种类困难**：新增「Slider」要改 `UIFactory` 接口和所有实现类，这是对开闭原则的局部违反。
- JDK 里的 `DocumentBuilderFactory`、Spring 的 `BeanFactory`（getBean 可以造任意 Bean）都带有抽象工厂的影子。

Java 骨架：

```java
public interface Button  { void render(); }
public interface Checkbox { void render(); }

public class DarkButton implements Button {
    @Override public void render() { System.out.println("深色按钮"); }
}
public class LightButton implements Button {
    @Override public void render() { System.out.println("浅色按钮"); }
}
public class DarkCheckbox implements Checkbox {
    @Override public void render() { System.out.println("深色复选框"); }
}
public class LightCheckbox implements Checkbox {
    @Override public void render() { System.out.println("浅色复选框"); }
}

// 抽象工厂：一组方法生产一族产品
public interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

public class DarkThemeFactory implements UIFactory {
    @Override public Button createButton()     { return new DarkButton(); }
    @Override public Checkbox createCheckbox() { return new DarkCheckbox(); }
}

public class LightThemeFactory implements UIFactory {
    @Override public Button createButton()     { return new LightButton(); }
    @Override public Checkbox createCheckbox() { return new LightCheckbox(); }
}

// 客户端只认识 UIFactory
public class App {
    private final Button button;
    private final Checkbox checkbox;

    public App(UIFactory factory) {
        this.button = factory.createButton();
        this.checkbox = factory.createCheckbox();
    }

    public void draw() { button.render(); checkbox.render(); }
}
```

图解说明（代码细节）：

- `App` 的构造函数接收 `UIFactory`，全程没有出现任何 `Dark*` / `Light*` 具体类名——换肤只需要换一个工厂实例。
- 这也是**依赖注入**的最原始形态：把「用哪个实现」的决定权交给装配层（Spring 的配置类、`main` 方法）。
- 反例：如果 `App` 里写 `new DarkButton()`，那么 `LightThemeFactory` 就永远用不上，抽象工厂白设计了。
- 常见变体：抽象工厂退化成一个 `createXxx()` 方法时，它就变成了工厂方法；只有一个方法且用 `switch` 实现时，它就是简单工厂。

### 工厂方法 vs 抽象工厂

| 维度 | 工厂方法 | 抽象工厂 |
|---|---|---|
| 产出 | 一个产品 | 一族相关产品 |
| 扩展方向 | 加产品 = 加 Creator 子类 | 加产品族 = 加 Factory 实现 |
| 加产品种类的代价 | 小（只加一个子类） | 大（要改工厂接口 + 全部实现） |
| 保证 | 只保证「是 Product 类型」 | 保证「同一族、互相兼容」 |
| 典型场景 | 日志、连接池、单个策略 | UI 皮肤、跨数据库方言、跨云 SDK |

图解说明（读表要点）：

- 判断用哪个的关键问题是：**这些产品之间有没有「必须配套」的关系**。有就抽象工厂，没有就工厂方法。
- 「加产品族容易、加产品种类难」是抽象工厂的固有缺陷，选型前要想清楚哪个方向更常变。
- 两者可以组合：一个抽象工厂里的每个 `createXxx()` 内部再用工厂方法派发。
- Spring 的 `BeanFactory` 更像「抽象工厂 + 注册表」，因为它要支持任意类型的 Bean，产品种类无法预先枚举。

### 工厂模式的反例

```java
// 反例：业务代码里到处 new 具体类
public class OrderService {
    public void pay(Order order) {
        if ("alipay".equals(order.getChannel())) {
            new AlipayClient().pay(order);      // 绑定具体实现
        } else if ("wechat".equals(order.getChannel())) {
            new WechatPayClient().pay(order);  // 每加一个渠道就改这里
        }
        // 新增渠道 → 违反开闭原则，且测试要覆盖所有分支
    }
}
```

图解说明（反例分析）：

- 这段代码有三重问题：`if-else` 分支膨胀、`new` 绑定具体类、单元测试无法替换支付客户端。
- 改法一：把渠道判断挪到工厂里（简单工厂），业务代码只调 `PayClient client = payFactory.get(channel); client.pay(order);`。
- 改法二：注册表 + 接口，`Map<String, PayClient>`，新增渠道只需 `@Component` 注册一行，业务代码零改动。
- 注意「简单工厂」虽然解决了 `new` 的耦合，但**它自己违反开闭原则**（改 switch），所以它通常放在装配层/启动期，业务运行期不改动。

## 【Singleton 单例模式】

事实上，这个类对象只能有一个实例，如果制造出多个实例，就会导致许多问题产生，例如：程序的行为异常、资源使用过量，或者是不一致的结果。确保一个类只有一个实例，并提供一个全局访问点。

经典：*** double-checked locking *** 及安全，又可以在后续调用中减少访问锁。

静态初始化：

最不济的方法：

### 单例的四种实现与取舍

```mermaid
flowchart TD
    A[要一个全局唯一实例] --> B{是否要求延迟加载?}
    B -->|不需要<br/>类加载时就建| C[静态初始化 / 饿汉式]
    B -->|需要| D{是否要防御反射与序列化?}
    C --> C1[static final INSTANCE<br/>线程安全 写法最简]
    D -->|一般| E[静态内部类 Holder<br/>懒加载 + 线程安全]
    D -->|要求严格| F[枚举单例<br/>防反射 防序列化]
    E --> G{需要传入参数?}
    G -->|是| H[double-checked locking<br/>+ volatile]
    G -->|否| E
```

图解说明：

- 饿汉式（静态初始化）最简单，JVM 类加载机制天然保证线程安全，缺点是类一加载就占资源。
- 静态内部类 Holder 做到了「懒加载 + 线程安全 + 无锁」，是绝大多数场景的最优解。
- double-checked locking 必须配 `volatile`，否则可能读到「构造未完成」的半初始化对象；只有在需要延迟加载且要传参时才值得用。
- 枚举单例由 JVM 保证不会被反射创建第二个实例、序列化后仍是同一个对象，是「最严格」的单例。

### double-checked locking 完整实现

```java
public class ConfigCenter {

    // 必须 volatile：禁止指令重排，保证其他线程看到的是构造完成的对象
    private static volatile ConfigCenter instance;

    private final Map<String, String> config = new HashMap<>();

    private ConfigCenter() {
        // 私有构造器，外部无法 new
        loadFromDisk();
    }

    private void loadFromDisk() {
        config.put("timeout", "3000");
    }

    public static ConfigCenter getInstance() {
        if (instance == null) {                    // 第一重检查：无锁快速路径
            synchronized (ConfigCenter.class) {    // 只在首次创建时加锁
                if (instance == null) {            // 第二重检查：防止并发重复创建
                    instance = new ConfigCenter();
                }
            }
        }
        return instance;
    }

    public String get(String key) { return config.get(key); }
}
```

图解说明（代码细节）：

- 第一重 `if` 的作用是**性能**：实例创建之后，每次 `getInstance()` 都不进 `synchronized`，避免后续调用反复访问锁。
- 第二重 `if` 的作用是**正确性**：两个线程同时通过第一重检查时，只有一个能进同步块，第二个进来时必须再判一次。
- `volatile` 不是为了可见性（那部分 `synchronized` 已经保证），而是为了禁止 `instance = new ConfigCenter()` 的指令重排——否则别的线程可能拿到一个「构造器还没执行完」的引用。
- 私有构造器只是「君子协定」：反射 `setAccessible(true)` 仍能造出第二个实例，所以严格场景要枚举单例或构造器里做防御。

### 静态初始化（饿汉式）与最不济的方法

```java
// 静态初始化：类加载时即创建，天然线程安全
public class IdGenerator {
    private static final IdGenerator INSTANCE = new IdGenerator();
    private IdGenerator() {}
    public static IdGenerator getInstance() { return INSTANCE; }
}

// 最不济的方法：没有任何保护，线程不安全
public class BadSingleton {
    private static BadSingleton instance;
    private BadSingleton() {}
    public static BadSingleton getInstance() {
        if (instance == null) {          // 两个线程同时进来 → 两个实例
            instance = new BadSingleton();
        }
        return instance;
    }
}

// 另一种「最不济」：全方法 synchronized，每次调用都抢锁
public class SlowSingleton {
    private static SlowSingleton instance;
    private SlowSingleton() {}
    public static synchronized SlowSingleton getInstance() {
        if (instance == null) instance = new SlowSingleton();
        return instance;
    }
}
```

图解说明：

- 静态初始化版没有任何同步代码，却完全线程安全，因为 JVM 保证类加载过程的 `<clinit>` 只执行一次。
- `BadSingleton` 是**典型 bug**：多线程下 `instance` 可能被赋值两次，两个线程拿到不同对象，破坏「全局唯一」这个前提。
- `SlowSingleton` 线程安全但**性能差**：每次 `getInstance()` 都要拿锁，高并发下成为瓶颈。
- 结论：默认选「静态初始化」或「静态内部类」，需要传参再考虑 DCL。

### 静态内部类 Holder（推荐写法）

```java
public class Registry {
    private Registry() {}

    // Holder 类只有在 getInstance() 被调用时才加载
    private static class Holder {
        private static final Registry INSTANCE = new Registry();
    }

    public static Registry getInstance() {
        return Holder.INSTANCE;   // 类加载器保证线程安全，且不阻塞
    }
}
```

图解说明：

- JVM 只在第一次访问 `Holder.INSTANCE` 时才加载 `Holder` 类，实现懒加载。
- 类加载过程有隐式锁保护（类初始化锁），所以天然线程安全，且**不需要 `volatile` 和 `synchronized`**。
- 这是《Effective Java》推荐之外的另一条主流写法，代码量少、风险低。
- 局限：无法把构造参数传进去——`Holder` 的静态初始化在类加载时执行，此时拿不到运行期参数。

### 枚举单例（最严格）

```java
public enum CacheManager {
    INSTANCE;

    private final Map<String, Object> cache = new ConcurrentHashMap<>();

    public void put(String k, Object v) { cache.put(k, v); }
    public Object get(String k) { return cache.get(k); }
}

// 使用
CacheManager.INSTANCE.put("user:1", obj);
```

图解说明：

- 枚举常量在类加载时创建，天然单例且线程安全。
- Java 规范保证：枚举类型**不能被反射创建实例**（`Constructor.newInstance()` 会抛异常），也**不会因为序列化产生新实例**。
- 缺点是它不能继承其他类（枚举已继承 `Enum`），且写法上不像「类」那么直观。
- 严格来说，序列化破坏单例的问题在普通类里可以靠 `readResolve()` 解决：

```java
// 防御反序列化创建新实例
private Object readResolve() {
    return INSTANCE;
}
```

### 单例的常见坑

| 坑 | 现象 | 对策 |
|---|---|---|
| 反射创建第二个实例 | `getInstance()` 返回的对象被绕过 | 构造器里判空抛异常，或改用枚举 |
| 反序列化得到新对象 | 序列化读写后 `!=` 原实例 | 加 `readResolve()`，或改用枚举 |
| 多类加载器 | 每个 ClassLoader 各有一个实例 | 保证单例类与调用方在同一 ClassLoader |
| 分布式系统 | 每个 JVM 一个实例，不是全局唯一 | 单例只在单进程内有效，跨进程要用集中式存储 |
| 全局状态污染 | 单例持有可变状态，测试互相影响 | 提供重置方法，或改用依赖注入 |
| 与 DI 容器冲突 | Spring 已经管 Bean，自己又写单例 | 交给容器管（默认 singleton 作用域） |

图解说明（读表要点）：

- 「单例」永远只是**单 JVM 内**的保证，多副本部署时每个进程都有一个，跨进程唯一要靠 Redis / 分布式锁 / 数据库唯一索引。
- 单例最大的工程风险是它本质上是**全局可变状态**，会让单元测试难以隔离、能被任意代码随手改。
- 现代实践更推荐用 DI 容器（如 Spring 默认的 singleton 作用域）替代手写单例：容器负责唯一性，业务类保持普通类。
- 需要跨 JVM 唯一的场景（如发号器、分布式锁）不要用单例，要用外部协调服务。

## 【Prototype 原型模式】

用原型实例指定创建对象的种类，并且通过复制这些原型来创建新的对象——**不调构造器，而是复制已有实例**。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant F as PrototypeFactory
    participant P as 原型实例
    participant N as 新对象
    C->>F: getClone("defaultConfig")
    F->>P: 取出缓存的原型
    P-->>F: 原型引用
    F->>P: clone()
    P-->>N: 生成新对象（不执行构造器）
    F-->>C: 返回新对象
    Note over C,N: 之后各自独立修改，互不影响
```

图解说明：

- 原型模式把「创建」变成「复制」，适合**构造代价极高**（大量 IO、远程查询、复杂计算）而内容高度相似的对象。
- 复制不调用构造器，直接走 `Object.clone()`（浅拷贝）或手写的深拷贝（序列化 / 拷贝构造 / 手动递归）。
- 浅拷贝只复制基本类型与引用，引用字段会**共享同一对象**——这是原型模式最常见的 bug 来源。
- JDK 的 `Cloneable` 只是个标记接口，不实现它调 `clone()` 会抛 `CloneNotSupportedException`。

Java 骨架：

```java
public class ReportConfig implements Cloneable {
    private String title;
    private int pageSize;
    private List<String> columns;   // 引用类型，浅拷贝会共享

    public ReportConfig(String title, int pageSize, List<String> columns) {
        this.title = title;
        this.pageSize = pageSize;
        this.columns = columns;
    }

    @Override
    public ReportConfig clone() {
        try {
            return (ReportConfig) super.clone();   // 浅拷贝：columns 仍共享
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);
        }
    }

    // 深拷贝版本
    public ReportConfig deepClone() {
        try {
            ReportConfig c = (ReportConfig) super.clone();
            c.columns = new ArrayList<>(this.columns);  // 引用字段再拷一份
            return c;
        } catch (CloneNotSupportedException e) {
            throw new AssertionError(e);
        }
    }
}
```

图解说明（代码细节）：

- `super.clone()` 是浅拷贝：`title`、`pageSize` 复制值，`columns` 只复制引用，两个对象指向同一个 `List`。
- 改 `deepClone()` 里的 `columns` 才是真正的独立副本；嵌套更深（List 里的元素也是可变对象）时要逐层复制。
- 更省事的深拷贝做法是序列化往返（`ObjectOutputStream` / `ObjectInputStream`），但要求所有字段可序列化且性能较差。
- Spring 的 `prototype` 作用域每次 `getBean()` 都新建一个实例，名字叫 prototype 但**不一定会调 clone()**，注意别混淆。

### 原型模式的适用与反例

```text
适合
  - 构造对象需要大量 IO / 远程调用 / 复杂计算
  - 一批对象只有少量字段不同（模板 + 微调）
  - 运行时才知道要创建哪种类型（动态加载的类）

不适合
  - 对象含大量引用且需要完全独立 → 深拷贝成本可能高于 new
  - 对象有循环引用 → 深拷贝要额外处理，易栈溢出
  - 类没有 clone 方法 / 第三方类不可改 → 只能反射或序列化

反例
  class Order {
      // 只有一个可变字段，new 成本几乎为零
      // 用原型反而引入 clone 的浅拷贝陷阱，得不偿失
  }
```

图解说明：

- 原型模式的价值前提是「构造很贵」，如果构造很便宜，`new` 永远更清晰。
- 循环引用是深拷贝的经典坑：手写递归拷贝会无限递归，用序列化往返则能正确处理。
- 另一个常见反模式是把原型当缓存用——原型必须**只读**，否则一次修改会污染后续所有克隆体。

## 建造者（Builder）——创建型家族里最常用的补位

```mermaid
flowchart LR
    A[构造参数 8 个以上] --> B{是否必须一次性给全?}
    B -->|否 且多数可选| C[Builder 建造者]
    B -->|是 且参数类型不同| D[考虑拆分参数对象]
    C --> C1[链式 setter 返回 this]
    C1 --> C2[build 校验后构造]
    D --> D1[用 Param 对象封装]
```

图解说明：

- 建造者解决的是「构造参数太多、可选参数混杂、且想要不可变对象」的问题，属于创建型家族里工程价值最高的一个。
- 它的核心是 `build()` 里才真正 `new`，并把校验放在 `build()` 里，这样对象一旦构造出来就不可变、永远合法。
- Lombok 的 `@Builder`、Guava 的 `ImmutableList.Builder` 都是这个模式的自动化实现。
- 与工厂的区别：工厂决定「造哪个类」，建造者决定「这个对象的字段怎么填」。

```java
public class HttpRequest {
    private final String url;        // 必填
    private final String method;     // 必填
    private final int timeoutMs;     // 可选
    private final Map<String, String> headers;

    private HttpRequest(Builder b) {
        this.url = b.url;
        this.method = b.method;
        this.timeoutMs = b.timeoutMs;
        this.headers = Map.copyOf(b.headers);
    }

    public static class Builder {
        private final String url;
        private final String method;
        private int timeoutMs = 3000;                       // 默认值
        private final Map<String, String> headers = new HashMap<>();

        public Builder(String url, String method) {         // 必填项放构造器
            this.url = Objects.requireNonNull(url);
            this.method = Objects.requireNonNull(method);
        }

        public Builder timeoutMs(int v) { this.timeoutMs = v; return this; }
        public Builder header(String k, String v) { headers.put(k, v); return this; }

        public HttpRequest build() {
            if (timeoutMs <= 0) throw new IllegalStateException("timeout 必须为正");
            return new HttpRequest(this);
        }
    }
}

// 使用
HttpRequest req = new HttpRequest.Builder("https://x", "GET")
        .timeoutMs(5000)
        .header("Accept", "application/json")
        .build();
```

图解说明（代码细节）：

- 必填参数放 `Builder` 构造器，可选参数放链式方法，这样编译期就挡住「漏传必填项」。
- `Map.copyOf(b.headers)` 让最终对象持有不可变副本，避免外部通过 `b.headers` 引用继续修改已构建的对象。
- 校验集中在 `build()`，保证「要么拿到合法对象，要么抛异常」，不会出现构造到一半的不完整对象逃逸出去。
- 反例是「重叠构造器模式」：一堆参数个数不同的重载构造器，调用方要数参数位置，加一个参数就全乱套。

## 五个创建型模式对比

| 模式 | 核心问题 | 关键机制 | 主要代价 |
|---|---|---|---|
| 单例 Singleton | 保证只有一个实例 | 私有构造 + 静态访问点 | 全局状态、测试难隔离 |
| 工厂方法 Factory Method | 由子类决定实例化哪个类 | 抽象方法 `createXxx()` | 类数量随产品增加 |
| 抽象工厂 Abstract Factory | 成族创建相关对象 | 一个工厂多个 `createXxx()` | 加产品种类要改接口 |
| 原型 Prototype | 复制而非新建 | `clone()` / 深浅拷贝 | 引用共享陷阱、深拷贝成本 |
| 建造者 Builder | 分步构造复杂对象 | 链式 `Builder` + `build()` | 代码量增加 |

图解说明（读表要点）：

- 五个模式不是互斥的，真实项目经常组合：Spring 容器 = 工厂（造 Bean）+ 单例作用域（管数量）+ 原型作用域（管复制语义）。
- 「主要代价」这一列才是选型时真正要看的：单例的代价是全局状态，抽象工厂的代价是接口改不动。
- 绝大多数业务代码只需要**依赖注入 + 接口**就能解决，不必手写任何模式；模式的价值在框架和基础设施层最明显。
- 判断标准始终是：这段代码未来哪个方向最可能变？把变化方向隔离掉，就是对的模式。

## 相关笔记

- [什么是设计模式？](what-are-design-patterns.md)
- [各设计模式对比总结及应用场景](design-patterns-comparison-and-scenarios.md)
- [结构型模式](structural-patterns.md)
- [行为型模式](behavioral-patterns.md)
- [设计原则](design-principles.md)
