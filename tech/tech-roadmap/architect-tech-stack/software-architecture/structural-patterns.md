---
title: 结构型模式
notebook: 专业路线
section: 架构师技术栈 / 软件架构设计
source: OneNote 本地全文索引导出
---

# 结构型模式

> **一句话**：结构型模式关心的是「类和对象怎么拼在一起」——七种模式，七种拼法，各自解决一种「结构上的不匹配」。

## 七种模式总览

```mermaid
mindmap
  root((结构型模式<br/>7 种))
    接口适配
      适配器 Adapter
      桥接 Bridge
    对象包装
      装饰器 Decorator
      代理 Proxy
    结构组织
      组合 Composite
      外观 Facade
    资源优化
      享元 Flyweight
```

图解说明：

- 七种模式按「解决什么结构问题」分成四组，比按字母顺序记要有意义。
- **接口适配组**解决「两边接口对不上」；**对象包装组**解决「怎么给对象加东西」；**结构组织组**解决「怎么组织一堆对象」；**享元**单独解决「对象太多内存不够」。
- 结构型模式共同的技术手段是**组合（包装/持有）而不是继承**，这也是「合成复用原则」的直接体现。
- 最容易被混的是包装组（装饰器 vs 代理），它们类图几乎一样，区别只在意图。

## 适配器模式（Adapter）

【Adapter适配器模式】将一个类的接口，转换成客户期望的另一个接口。适配器让原本接口不兼容的类可以合作无间。

如果它走起来像只鸭子，叫起来像只鸭子，那么它可能是一只包装了鸭子适配器的火鸡。

```mermaid
classDiagram
    class Duck {
        <<interface>>
        +quack()
        +fly()
    }
    class Turkey {
        <<interface>>
        +gobble()
        +fly()
    }
    class WildTurkey {
        +gobble()
        +fly()
    }
    class TurkeyAdapter {
        -Turkey turkey
        +quack()
        +fly()
    }
    class MallardDuck {
        +quack()
        +fly()
    }
    Duck <|.. MallardDuck
    Duck <|.. TurkeyAdapter
    Turkey <|.. WildTurkey
    TurkeyAdapter --> Turkey : 持有（对象适配器）
```

图解说明：

- `TurkeyAdapter` 实现客户期望的 `Duck` 接口，内部**持有**一个 `Turkey`——这是「对象适配器」，用组合实现。
- 调用链是：客户调 `quack()` → 适配器转成 `gobble()`；客户调 `fly()` → 适配器转成 `fly()`（可能只飞一小段）。
- 另一种实现是「类适配器」，用**继承**同时实现两个接口，Java 只能继承一个类所以受限，实际中对象适配器更常用。
- 火鸡适配鸭这个例子的重点：适配器**不改变**原有的两个类，只是在中间加一层翻译。

```java
// 客户期望的接口
public interface Duck {
    void quack();
    void fly();
}

// 已有的、接口不兼容的类
public interface Turkey {
    void gobble();
    void fly();
}

public class WildTurkey implements Turkey {
    public void gobble() { System.out.println("Gobble gobble"); }
    public void fly() { System.out.println("I'm flying a short distance"); }
}

// 适配器：把 Turkey 伪装成 Duck
public class TurkeyAdapter implements Duck {
    private final Turkey turkey;

    public TurkeyAdapter(Turkey turkey) { this.turkey = turkey; }

    public void quack() { turkey.gobble(); }     // 行为转译

    public void fly() {
        // 语义转译：火鸡飞不远，适配器需要「多飞几次」才能达到鸭子的效果
        for (int i = 0; i < 5; i++) { turkey.fly(); }
    }
}
```

图解说明：

- 适配器不只是「改名」，还可以**做语义补偿**——上面 `fly()` 里循环 5 次就是典型例子。
- 骨架里 `turkey` 字段用 `final`，适配器本身无状态，只做转译。

**适用场景**：

- 引入第三方库/遗留代码，接口与现有代码不一致。
- 想复用已有的类，但它的方法名、参数、返回类型都不匹配。
- 多个类功能相似但接口各异，希望统一调用入口。
- 典型真实用例：`Arrays.asList` 把数组适配成 List、Spring 的 `HandlerAdapter`、JDBC 的驱动适配、`InputStreamReader` 把字节流适配成字符流。

## 桥接模式（Bridge）

```mermaid
classDiagram
    class Shape {
        <<abstract>>
        -DrawApi drawApi
        +draw()
    }
    class Circle {
        +draw()
    }
    class Rectangle {
        +draw()
    }
    class DrawApi {
        <<interface>>
        +drawCircle(int, int, int)
        +drawRectangle(int, int, int, int)
    }
    class RedDrawApi {
        +drawCircle()
        +drawRectangle()
    }
    class GreenDrawApi {
        +drawCircle()
        +drawRectangle()
    }
    Shape <|-- Circle
    Shape <|-- Rectangle
    Shape --> DrawApi : 组合（桥）
    DrawApi <|.. RedDrawApi
    DrawApi <|.. GreenDrawApi
```

图解说明：

- 桥接解决的是**类爆炸**：如果用继承，「形状 × 颜色」会组合出 N×M 个子类（红色圆形、绿色圆形、红色矩形……）。
- 做法是**把两个独立变化的维度拆开**：形状一个继承树，颜色另一个实现树，中间用一个 `drawApi` 字段「搭桥」。
- 判断桥接的关键：**两个维度都要独立变化**。只有一个维度变化时用继承就够了。
- 桥接和适配器都是「接口不匹配」，但桥接是**设计时就规划**让两边独立演化，适配器是**事后补救**已有代码。

```java
// 实现维度：怎么画
public interface DrawApi {
    void drawCircle(int x, int y, int radius);
}

// 抽象维度：画什么
public abstract class Shape {
    protected final DrawApi drawApi;   // 这就是「桥」
    protected Shape(DrawApi drawApi) { this.drawApi = drawApi; }
    public abstract void draw();
}

public class Circle extends Shape {
    private final int x, y, radius;
    public Circle(DrawApi api, int x, int y, int radius) {
        super(api);
        this.x = x; this.y = y; this.radius = radius;
    }
    @Override public void draw() { drawApi.drawCircle(x, y, radius); }
}

// 新增一种颜色只需加一个 DrawApi 实现，Shape 一行不改
public class RedDrawApi implements DrawApi {
    public void drawCircle(int x, int y, int radius) {
        System.out.printf("red circle at (%d,%d) r=%d%n", x, y, radius);
    }
}
```

图解说明：

- 加一种新颜色 = 加一个 `DrawApi` 实现类；加一种新形状 = 加一个 `Shape` 子类。**两边互不影响，这是桥接的核心收益**。
- 如果用继承：M 种形状 × N 种颜色 = M×N 个类，加一种颜色要改 M 处。
- 桥接的代价是**多了一层间接**，调用链变成 `Shape.draw() → DrawApi.drawCircle()`。

**适用场景**：

- 类的功能有两个或多个独立变化的维度，用继承会产生类爆炸。
- 需要在运行时切换实现（比如随时换底层驱动、换渲染引擎）。
- 不想让抽象和实现之间形成永久绑定。
- 典型真实用例：JDBC 的 `DriverManager`（JDBC API 是抽象，各数据库驱动是实现）、SLF4J 日志门面、AWT 的图形抽象。

## 组合模式（Composite）

【组合模式】允许你将对象组合成树形结构来表现"整体/部分"层次结构。组合能让客户以一致的方式处理个别对象以及对象组合。

```mermaid
classDiagram
    class Component {
        <<abstract>>
        +operation()
        +add(Component)
        +remove(Component)
        +getChild(int)
    }
    class Leaf {
        +operation()
    }
    class Composite {
        -List children
        +operation()
        +add(Component)
        +remove(Component)
        +getChild(int)
    }
    class Client
    Component <|-- Leaf
    Component <|-- Composite
    Composite --> Component : 持有子节点
    Client --> Component : 只认 Component
```

图解说明：

- 组合模式让**叶子节点和容器节点实现同一个接口**，客户代码不需要区分「这是一个文件还是一个文件夹」。
- `Composite.operation()` 的实现是**递归遍历**：`for (child : children) child.operation()`。
- 设计上有两种取舍：透明式（`add/remove` 放在 Component 上，叶子调用时抛异常）和安全式（只在 Composite 上）。透明式更统一，安全式更严谨。
- 组合的代价是**叶子节点也带了它不需要的方法**，这是为了一致性做的妥协。

```java
public abstract class Component {
    protected String name;
    protected Component(String name) { this.name = name; }

    public abstract void operation();

    // 透明式：叶子也继承这些方法，默认抛异常
    public void add(Component c) { throw new UnsupportedOperationException(); }
    public void remove(Component c) { throw new UnsupportedOperationException(); }
    public List<Component> getChildren() { return Collections.emptyList(); }
}

public class Leaf extends Component {
    public Leaf(String name) { super(name); }
    @Override public void operation() { System.out.println("leaf: " + name); }
}

public class Composite extends Component {
    private final List<Component> children = new ArrayList<>();
    public Composite(String name) { super(name); }

    @Override public void operation() {
        System.out.println("composite: " + name);
        for (Component child : children) { child.operation(); }   // 递归
    }
    @Override public void add(Component c) { children.add(c); }
    @Override public void remove(Component c) { children.remove(c); }
    @Override public List<Component> getChildren() { return children; }
}
```

图解说明：

- `operation()` 里的递归是组合模式的全部精髓：**树的遍历被封装在节点自己身上**，客户只调一次根节点。
- 透明式的 `UnsupportedOperationException` 是个设计妥协：如果用安全式，客户就必须在调用前做 `instanceof` 判断，破坏一致性。
- 组合模式最大的价值是**把递归结构藏在统一接口背后**。

**适用场景**：

- 数据天然是树形的：文件系统、组织架构、菜单、多级分类、UI 控件树。
- 希望客户代码对「单个对象」和「对象集合」一视同仁。
- 典型真实用例：Spring 的 `CompositeCacheManager`、MyBatis 的 `SqlNode` 树、Java 的 `Container`/`Component`（AWT）、前端虚拟 DOM 树。

## 装饰器模式（Decorator）

【Decorator装饰器模式】wrapper

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation()
    }
    class ConcreteComponent {
        +operation()
    }
    class Decorator {
        <<abstract>>
        #Component component
        +operation()
    }
    class ConcreteDecoratorA {
        -String addedState
        +operation()
    }
    class ConcreteDecoratorB {
        +operation()
        +addedBehavior()
    }
    Component <|.. ConcreteComponent
    Component <|.. Decorator
    Decorator --> Component : 包装
    Decorator <|-- ConcreteDecoratorA
    Decorator <|-- ConcreteDecoratorB
```

图解说明：

- 装饰器和被装饰者**实现同一个接口**，装饰器内部持有被装饰者的引用，调用时先/后加自己的逻辑再转发。
- 装饰器可以**层层嵌套**：`new DecoratorB(new DecoratorA(new ConcreteComponent()))`，每层只管自己那一点职责。
- 与继承的关键区别：继承是编译期固定的，装饰器是**运行期可组合**的，可以任意顺序任意层数地叠加。
- 与代理的区别在**意图**：装饰器是「我要给它加功能」（客户主动包装），代理是「我要控制它的访问」（通常由框架悄悄包上）。

```java
public interface DataSource {
    Connection getConnection() throws SQLException;
}

// 抽象装饰器：持有被装饰者
public abstract class DataSourceDecorator implements DataSource {
    protected final DataSource delegate;
    protected DataSourceDecorator(DataSource delegate) { this.delegate = delegate; }
    public Connection getConnection() throws SQLException {
        return delegate.getConnection();
    }
}

// 具体装饰器：加一层耗时统计
public class TimingDataSource extends DataSourceDecorator {
    public TimingDataSource(DataSource d) { super(d); }

    @Override public Connection getConnection() throws SQLException {
        long start = System.currentTimeMillis();
        try {
            return delegate.getConnection();
        } finally {
            System.out.println("getConnection cost " + (System.currentTimeMillis() - start) + "ms");
        }
    }
}

// 具体装饰器：加一层缓存
public class CachingDataSource extends DataSourceDecorator {
    private volatile Connection cached;
    public CachingDataSource(DataSource d) { super(d); }

    @Override public Connection getConnection() throws SQLException {
        if (cached == null) { cached = delegate.getConnection(); }
        return cached;
    }
}

// 使用：任意组合，顺序由客户决定
DataSource ds = new CachingDataSource(new TimingDataSource(realDataSource));
```

图解说明：

- 骨架里 `TimingDataSource` 和 `CachingDataSource` 各自只做一件事，组合起来就有两个能力——这正是「组合优于继承」。
- 装饰器**不改变接口**，所以客户代码完全感知不到自己用的是原始对象还是包装后的。
- 注意 `finally` 里统计耗时：装饰器要保证异常路径也正确，否则包装会吞掉语义。
- JDK 的 IO 流是最经典的装饰器：`new BufferedReader(new InputStreamReader(new FileInputStream(f)))`。

**适用场景**：

- 需要给对象动态添加职责，且职责的组合方式不固定。
- 用继承会导致子类爆炸（各种功能组合都要一个子类）。
- 不改变原类的前提下加功能（不能改第三方代码）。
- 典型真实用例：JDK IO 流、Servlet 的 `HttpServletRequestWrapper`、Spring 的 `BeanWrapper`、MyBatis 的 `CachingExecutor`。

## 外观模式（Facade）

```mermaid
classDiagram
    class Client {
        +doWork()
    }
    class Facade {
        -SubsystemA a
        -SubsystemB b
        -SubsystemC c
        +simpleOperation()
    }
    class SubsystemA {
        +complexA1()
        +complexA2()
    }
    class SubsystemB {
        +complexB1()
        +complexB2()
    }
    class SubsystemC {
        +complexC1()
    }
    Client --> Facade : 只调外观
    Facade --> SubsystemA
    Facade --> SubsystemB
    Facade --> SubsystemC
```

图解说明：

- 外观模式的核心是**把一堆子系统的复杂调用序列封装成一个简单方法**，客户只调一次。
- 注意：`Client` **没有直接依赖任何 Subsystem**，这是外观模式和「封装一个工具类」的本质区别——它切断了客户与子系统的耦合。
- 外观**不禁止**客户直接访问子系统：这是与「信息隐藏」的区别，它只是提供一个更简单的入口。
- 一个子系统可以提供多个外观（不同场景的简化入口），这很常见。

```java
// 三个复杂的子系统
public class OrderValidator { public void validate(Order o) { /* 复杂规则 */ } }
public class InventoryService { public void reserve(Order o) { /* 扣库存 */ } }
public class PaymentService { public void charge(Order o) { /* 扣款 */ } }

// 外观：把正确顺序和错误处理封装起来
public class OrderFacade {
    private final OrderValidator validator = new OrderValidator();
    private final InventoryService inventory = new InventoryService();
    private final PaymentService payment = new PaymentService();

    public void placeOrder(Order order) {
        validator.validate(order);
        inventory.reserve(order);
        try {
            payment.charge(order);
        } catch (RuntimeException e) {
            inventory.release(order);   // 补偿：外观负责处理顺序与回滚
            throw e;
        }
    }
}
```

图解说明：

- 外观的价值不只是「少写几行调用」，而是**把顺序、依赖、补偿逻辑集中到一处**——这在裸调用时最容易写错。
- 上例里「扣库存后扣款失败要回滚库存」这个补偿逻辑如果散在每个调用点，一定会有漏的。
- 外观模式是最没有技术含量但**收益最直接**的模式：改动小、风险低、立刻降低理解成本。

**适用场景**：

- 子系统复杂、调用步骤多，客户不需要理解内部细节。
- 需要隔离客户与子系统的耦合，减少依赖数量。
- 给老系统/第三方 SDK 加一层「防腐层」（Anti-Corruption Layer）。
- 典型真实用例：SLF4J 门面、Spring 的 `JdbcTemplate`、Tomcat 的 `RequestFacade`、MyBatis 的 `SqlSession`（封装 Executor/StatementHandler）。

## 享元模式（Flyweight）

```mermaid
classDiagram
    class FlyweightFactory {
        -Map pool
        +getFlyweight(String key)
    }
    class Flyweight {
        <<interface>>
        +operation(Object extrinsicState)
    }
    class ConcreteFlyweight {
        -String intrinsicState
        +operation(Object extrinsicState)
    }
    class UnsharedConcreteFlyweight {
        +operation(Object extrinsicState)
    }
    FlyweightFactory --> Flyweight : 缓存复用
    Flyweight <|.. ConcreteFlyweight
    Flyweight <|.. UnsharedConcreteFlyweight
```

图解说明：

- 享元的关键是**区分内部状态和外部状态**：内部状态可共享（存在享元对象里），外部状态不可共享（由调用方每次传入）。
- `FlyweightFactory` 负责池化：key 存在就返回已有对象，不存在才创建。**判断能否共享是享元的核心**。
- 享元和单例的区别：单例是「整个系统只有一个」，享元是「每个 key 一个，多个 key 共存但相同 key 共享」。
- 享元要求内部状态**不可变**，否则多个调用方会互相影响。

```java
public class Color {
    private final String name;            // 内部状态：可共享、不可变
    private Color(String name) { this.name = name; }
    public String getName() { return name; }
}

public class ColorFactory {
    private static final Map<String, Color> POOL = new ConcurrentHashMap<>();

    public static Color of(String name) {
        return POOL.computeIfAbsent(name, Color::new);   // 存在则复用，不存在才创建
    }
}

// 使用：外部状态（坐标、形状）由调用方传，不存进享元
public class Shape {
    private final Color color;        // 内部状态，共享
    private final int x, y;           // 外部状态，每次不同

    public Shape(Color color, int x, int y) { this.color = color; this.x = x; this.y = y; }

    public void draw() {
        System.out.printf("%s at (%d,%d)%n", color.getName(), x, y);
    }
}
```

图解说明：

- `Color` 是享元（内部状态是颜色名，`final` 且不可变），`Shape` 的坐标是外部状态，不进享元。
- `computeIfAbsent` 是享元池的标准写法，天然线程安全且简洁。
- 享元节省内存的前提是**对象数量巨大且内部状态重复率高**；对象少的时候用享元纯属增加复杂度。
- JDK 里的 `Integer.valueOf` 缓存 -128~127 就是典型的享元（IntegerCache）。

**适用场景**：

- 系统中存在大量相似对象，内存占用成为瓶颈。
- 对象状态可以拆成可共享的内部状态和不可共享的外部状态。
- 内部状态可以不可变（否则共享会出问题）。
- 典型真实用例：`Integer`/`Long` 缓存池、字符串常量池、线程池、连接池、Java 的字体/字符渲染缓存。

## 代理模式（Proxy）

【Proxy代里模式】为另一个对象提供一个替身或占位符以控制这个对象的访问。

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +request()
    }
    class RealSubject {
        +request()
    }
    class Proxy {
        -RealSubject realSubject
        +request()
    }
    class Client
    Subject <|.. RealSubject
    Subject <|.. Proxy
    Proxy --> RealSubject : 控制访问
    Client --> Subject : 只认接口
```

图解说明：

- 代理和真实对象**实现同一个接口**，客户无感知。代理在转发前后插入控制逻辑。
- 与装饰器的区别在**意图和创建者**：代理通常由框架/容器创建，客户拿到的从一开始就是代理；装饰器是客户自己一层层包上去的。
- 代理的控制逻辑关注的是「**能不能访问、什么时候访问、怎么访问**」，而不是「增加新业务能力」。
- 代理的主要变体：远程代理（RPC）、虚拟代理（延迟加载）、保护代理（权限）、智能引用（引用计数/缓存）。

```java
public interface UserService {
    User findById(Long id);
}

public class UserServiceImpl implements UserService {
    public User findById(Long id) { return DB.query(id); }
}

// 保护代理：控制访问（权限校验）
public class AuthUserServiceProxy implements UserService {
    private final UserService target;
    private final CurrentUser currentUser;

    public AuthUserServiceProxy(UserService target, CurrentUser currentUser) {
        this.target = target;
        this.currentUser = currentUser;
    }

    public User findById(Long id) {
        if (!currentUser.hasPermission("user:read")) {
            throw new SecurityException("no permission");
        }
        return target.findById(id);
    }
}

// 虚拟代理：延迟加载真实对象
public class LazyUserServiceProxy implements UserService {
    private volatile UserService target;
    private final Supplier<UserService> factory;

    public LazyUserServiceProxy(Supplier<UserService> factory) { this.factory = factory; }

    public User findById(Long id) {
        if (target == null) { synchronized (this) { if (target == null) { target = factory.get(); } } }
        return target.findById(id);
    }
}
```

图解说明：

- `AuthUserServiceProxy` 是**保护代理**：控制「能不能访问」，这是代理的经典职责。
- `LazyUserServiceProxy` 是**虚拟代理**：控制「什么时候创建真实对象」，双重检查锁保证只初始化一次。
- 手写代理在业务代码里已经很少见了，因为 JDK 动态代理 + CGLIB 能自动生成，但**理解手写版本是理解动态代理的前提**。
- Spring AOP 的本质就是动态代理：事务、缓存、异步、日志全是通过代理实现的。

**适用场景**：

- 需要控制对对象的访问：权限、频率、并发数。
- 真实对象创建代价高，需要延迟加载。
- 真实对象在远程，需要屏蔽网络细节（RPC）。
- 需要在不改原类的前提下加监控、缓存、事务（AOP）。
- 典型真实用例：Spring AOP、MyBatis Mapper 代理、RMI/HTTP 远程代理、Hibernate 的延迟加载代理。

## 七种模式对比

| 模式 | 核心意图 | 主要手段 | 是否改变接口 | 客户感知 |
|---|---|---|---|---|
| 适配器 | 让不兼容的接口能协作 | 包装 + 转译 | 是（转成客户要的） | 明显 |
| 桥接 | 抽象与实现独立变化 | 组合拆维度 | 否 | 无 |
| 组合 | 树形结构统一处理 | 递归 + 统一接口 | 否 | 无 |
| 装饰器 | 动态添加职责 | 同接口包装（可嵌套） | 否 | 主动包装 |
| 外观 | 简化复杂子系统 | 封装调用序列 | 是（提供新入口） | 明显 |
| 享元 | 共享对象省内存 | 池化 + 状态分离 | 否 | 无 |
| 代理 | 控制对象访问 | 同接口包装 | 否 | 通常无感知 |

图解说明：

- 「是否改变接口」这一列区分了两种思路：适配器和外观**提供新接口**（转换/简化），其余五种**保持接口不变**（包装/组合）。
- 「客户感知」这一列决定模式是否透明：代理、桥接、组合、享元对客户透明；适配器和外观客户是知道它们存在的。
- **装饰器和代理的类图几乎相同**，唯一区别在「谁创建的、意图是什么」——这是面试和实践中最常问的一对。
- 组合和装饰器都涉及递归结构：组合是「容器包含子节点」（树），装饰器是「每层包一个」（链）。

## 常见误区

- **「装饰器和代理是同一个模式」**：结构相同、意图不同。装饰器为增强（客户主动包装），代理为控制（框架隐式代理）。
- **「适配器和桥接一样」**：适配器是事后补救已有代码的接口不匹配；桥接是设计时主动拆分两个变化维度。
- **「外观就是封装一个工具类」**：外观的关键是切断客户对子系统的直接依赖，工具类只是把静态方法归拢。
- **「享元等于单例」**：单例全局一个；享元是每个 key 一个，池里有多个共享对象。
- **「组合模式会让叶子节点不安全」**：透明式确实带来 `add/remove` 的误用风险，这是为一致性付的代价；需要更严格时改用安全式。

## 相关笔记

- [什么是设计模式？](what-are-design-patterns.md)
- [创建型模式](creational-patterns.md)
- [各设计模式对比总结及应用场景](design-patterns-comparison-and-scenarios.md)
- [行为型模式](behavioral-patterns.md)
- [设计原则](design-principles.md)
- [Spring 源码分析](../source-code-analysis/spring-source-code-analysis.md)
