---
title: 设计原则
notebook: 专业路线
section: 架构师技术栈 / 软件架构设计
source: OneNote 本地全文索引导出
---

# 设计原则

> **一句话**：设计模式是「招式」，设计原则是「内功」。原则回答的是「什么样的代码结构在需求变化时不会崩」，模式只是这些原则在特定场景下的成熟解法。

设计原则

## 全景：七条原则分别治什么病

```mermaid
mindmap
  root((设计原则))
    管「改不改」
      开闭原则 OCP
      里氏替换 LSP
    管「职责大小」
      单一职责 SRP
      接口隔离 ISP
    管「依赖方向」
      依赖倒置 DIP
      迪米特法则 LoD
    管「复用方式」
      合成复用 CRP
```

图解说明：

- 七条原则可以归成四组：**改不改**（开闭、里氏）、**职责大小**（单一职责、接口隔离）、**依赖方向**（依赖倒置、迪米特）、**复用方式**（合成复用）。
- 开闭原则是**目标**，其他原则是**手段**：单一职责让改动局部化，依赖倒置让扩展不需要改源码，里氏替换保证扩展不出错。
- 原则之间会相互支撑也会相互冲突：单一职责要求拆细，迪米特要求少依赖，拆得太细反而增加依赖——所以要权衡，不是全部拉满。
- 判断代码好坏的最终标准只有一个：**需求变化时，需要改动的文件数量**。原则都是为这个指标服务的。

## 【开闭原则】

定义：一个软件实体，如：类，模块和函数，应该对扩展开放，对修改关闭。

问题由来：在软件的生命周期内，因为变化、升级和维护等原因，需要对软件原有代码进行修改时，可能会给旧代码中引入错误，也可能会使我们不得不对整个功能进行重构，并且需要原有代码经过重新测试。

解决方案：尽量通过扩展软件实体的行为来实现变化，而不是通过修改已有的代码来实现变化。

```mermaid
flowchart LR
    A[新需求来了] --> B{怎么实现?}
    B -->|改已有代码| C[改动风险]
    C --> C1[引入回归 bug]
    C --> C2[需要全量重测]
    C --> C3[影响所有调用方]
    B -->|扩展新类| D[扩展收益]
    D --> D1[老代码零改动]
    D --> D2[只需测新类]
    D --> D3[老功能不受影响]
```

图解说明：

- 开闭原则的「关闭」指的是**对已有源码的修改关闭**，「开放」指的是**对新增代码的扩展开放**。
- 「修改」和「扩展」的区别不在于动了几行，而在于**有没有动已经验证过的、别人正在依赖的代码**。
- 达成开闭的常见手段：抽象接口 + 多态实现、策略/工厂/观察者模式、配置化与注册表、插件机制。
- 现实约束：完全不改是不可能的，开闭原则追求的是**把改动面收窄到最小的、最不稳定的那些地方**。

正例（对扩展开放）：

```java
// 抽象
public interface Shape {
    double area();
}

public class Circle implements Shape {
    private final double r;
    public Circle(double r) { this.r = r; }
    @Override public double area() { return Math.PI * r * r; }
}

public class Rectangle implements Shape {
    private final double w, h;
    public Rectangle(double w, double h) { this.w = w; this.h = h; }
    @Override public double area() { return w * h; }
}

// 使用方：新增 Triangle 时，这个类一行都不用改
public class AreaCalculator {
    public double total(List<Shape> shapes) {
        return shapes.stream().mapToDouble(Shape::area).sum();
    }
}
```

反例（对修改开放）：

```java
public class AreaCalculator {
    public double total(List<Object> shapes) {
        double sum = 0;
        for (Object o : shapes) {
            if (o instanceof Circle) {                        // 新增类型 → 改这里
                sum += Math.PI * ((Circle) o).getR() * ((Circle) o).getR();
            } else if (o instanceof Rectangle) {              // 新增类型 → 改这里
                sum += ((Rectangle) o).getW() * ((Rectangle) o).getH();
            }
            // 每加一种形状，这个方法就要改一次并全量重测
        }
        return sum;
    }
}
```

图解说明（代码对比）：

- 正例里 `AreaCalculator` 只依赖 `Shape` 接口，新增 `Triangle` 只需加一个类，属于「扩展」。
- 反例里每加一种形状都要改 `total()`，且用 `instanceof` 做类型判断，编译期无法发现拼写错误。
- 反例还有隐藏代价：所有用到 `AreaCalculator` 的地方都要回归测试，因为它的行为可能已经变了。
- 折中方案：把 `instanceof` 分支挪进工厂，工厂内部用注册表，这样「改」被限制在启动装配层。

## 【依赖倒置原则】

定义：高层模块不应该依赖低层模块，两者都应该依赖其抽象；抽象不应该依赖细节；细节应该依赖抽象；

```mermaid
flowchart TD
    subgraph 坏[错误：高层直接依赖低层]
        A1[OrderService 高层] --> B1[MySQLOrderDao 低层]
        A1 --> B2[AlipayClient 低层]
    end
    subgraph 好[正确：都依赖抽象]
        A2[OrderService 高层] --> I1[OrderRepository 接口]
        A2 --> I2[PayClient 接口]
        I1 -.实现.-> B3[MySQLOrderDao]
        I2 -.实现.-> B4[AlipayClient]
    end
```

图解说明：

- 「倒置」倒的是**依赖方向**：传统结构化设计里高层调用低层，依赖箭头从上指下；倒置后箭头指向抽象，抽象归高层所有。
- 「抽象不应该依赖细节」意味着接口的形状由**高层业务需求**决定，而不是由某个具体实现的方便程度决定。
- 依赖倒置是依赖注入（DI）和控制反转（IoC）的理论基础，Spring 容器就是这条原则的工程化实现。
- 常见违反症状：高层模块 import 了一堆具体实现类、抽象层接口出现「只有某个实现才用得上」的方法。

正例：

```java
// 抽象由高层定义
public interface OrderRepository {
    Order findById(String id);
    void save(Order order);
}

public interface PayClient {
    PayResult pay(Order order);
}

// 高层：只依赖抽象
public class OrderService {
    private final OrderRepository repo;
    private final PayClient payClient;

    // 构造器注入：依赖由外部装配
    public OrderService(OrderRepository repo, PayClient payClient) {
        this.repo = repo;
        this.payClient = payClient;
    }

    public void submit(Order order) {
        payClient.pay(order);
        repo.save(order);
    }
}

// 细节：依赖抽象
public class MySQLOrderRepository implements OrderRepository {
    @Override public Order findById(String id) { /* SQL 查询 */ return null; }
    @Override public void save(Order order) { /* SQL 写入 */ }
}
```

反例：

```java
// 高层直接 new 低层：换存储/换支付渠道必须改 OrderService
public class OrderService {
    private final MySQLOrderRepository repo = new MySQLOrderRepository();
    private final AlipayClient payClient = new AlipayClient();

    public void submit(Order order) {
        payClient.pay(order);   // 想换成微信支付？改源码
        repo.save(order);       // 想换成 MongoDB？改源码
    }
}
```

图解说明（代码对比）：

- 正例的 `OrderService` 可以脱离数据库和支付渠道做单元测试：传两个 mock 实现即可，不需要真实环境。
- 反例里 `OrderService` 与 MySQL、支付宝**编译期绑定**，测试必须起数据库、连网关。
- 注意抽象接口的归属：`OrderRepository` 应该放在高层模块包里，而不是放在 MySQL 实现包里，否则依赖方向仍然指向低层。
- 反例的 `new` 是「依赖倒置」的直接杀手——只要高层里有 `new 具体类`，就必然持有具体类引用。

## 【单一职责原则】

定义：不要存在多于一个导致类变更的原因。通俗地说，即一个类只负责一项职责。

```mermaid
flowchart TD
    A[一个类 UserService] --> B{有几个变化原因?}
    B -->|1 个| C[职责内聚<br/>改一处只动一处]
    B -->|多个| D[职责发散<br/>订单规则变了也要改它<br/>日志格式变了也要改它]
    D --> E[拆分]
    E --> F[UserService 用户业务]
    E --> G[UserAuthService 认证]
    E --> H[UserNotifyService 通知]
```

图解说明：

- 单一职责的判断依据不是「这个类有几个方法」，而是「**这个类会因为几种不同的原因被修改**」。
- 违反时最典型的症状是：改一个业务规则，结果要动一个和它毫无关系的类；或者两个人同时改同一个文件导致冲突。
- 拆分的收益：**变化局部化**（改认证只动认证类）、**并行开发**（不同人改不同文件）、**复用**（通知类可以给别的业务用）。
- 过度拆分的代价：类爆炸、调用链变长、跨类跳转增加阅读成本。粒度标准是「这批变化是否会一起发生」。

反例（一个类承担三种职责）：

```java
public class UserService {
    // 职责 1：用户 CRUD
    public User createUser(String name, String pwd) {
        User u = new User(name, hashPwd(pwd));
        saveToDb(u);                       // 职责 2：持久化
        sendWelcomeEmail(u);               // 职责 3：通知
        return u;
    }

    private String hashPwd(String pwd) { /* 密码策略变化 → 改这里 */ return pwd; }
    private void saveToDb(User u)    { /* 表结构变化 → 改这里 */ }
    private void sendWelcomeEmail(User u) { /* 邮件模板变化 → 改这里 */ }
}
```

正例（拆分后）：

```java
public class UserService {
    private final UserRepository repo;
    private final PasswordEncoder encoder;
    private final Notifier notifier;

    public UserService(UserRepository repo, PasswordEncoder encoder, Notifier notifier) {
        this.repo = repo; this.encoder = encoder; this.notifier = notifier;
    }

    public User createUser(String name, String rawPwd) {
        User u = new User(name, encoder.encode(rawPwd));
        repo.save(u);
        notifier.welcome(u);
        return u;
    }
}
```

图解说明（代码对比）：

- 反例里密码算法、数据库表结构、邮件模板是**三种独立的变化原因**，任何一个变了都要动 `UserService`。
- 正例把这些变化分别隔离到 `PasswordEncoder`、`UserRepository`、`Notifier`，`UserService` 只负责编排流程。
- 正例还带来测试优势：可以给三个依赖分别传 mock，测试 `createUser` 的编排逻辑而不触碰真实基础设施。
- 注意单一职责不等于「一个方法只做一件事」——方法级拆分的粒度由可读性决定，类级拆分才由变化原因决定。

## 【接口隔离原则】

定义：客户端不应该强迫依赖它不需要的接口。其中的"客户端"可以理解为接口的调用者或者使用者。

```mermaid
flowchart TD
    A[胖接口 Machine] --> B[print]
    A --> C[scan]
    A --> D[fax]
    A --> E[staple]
    B --> F[简单打印机<br/>只需要 print]
    C --> G[扫描仪<br/>只需要 scan]
    D --> H[传真机<br/>只需要 fax]
    F --> I[被迫实现 4 个方法<br/>3 个抛异常]
    G --> I
    H --> I
    I --> J[违反 ISP<br/>也违反 LSP]
```

图解说明：

- 「胖接口」的问题是：所有实现类都被迫实现全部方法，用不到的就写成空实现或抛 `UnsupportedOperationException`。
- 这同时违反了里氏替换原则：调用方按接口契约调 `scan()`，某些实现却抛异常，行为不一致。
- 拆法是把胖接口按**使用方**切成若干细接口：`Printable`、`Scannable`、`Faxable`，需要哪个实现哪个。
- 判断标准：看接口的**调用者**有几种不同用法，每种用法需要的方法集合就是一组应该拆出来的接口。

反例：

```java
public interface Machine {
    void print(Document d);
    void scan(Document d);
    void fax(Document d);
    void staple(Document d);
}

// 简单打印机被迫实现 4 个方法，3 个抛异常
public class SimplePrinter implements Machine {
    @Override public void print(Document d) { System.out.println("打印"); }
    @Override public void scan(Document d)  { throw new UnsupportedOperationException(); }
    @Override public void fax(Document d)   { throw new UnsupportedOperationException(); }
    @Override public void staple(Document d){ throw new UnsupportedOperationException(); }
}
```

正例：

```java
public interface Printable { void print(Document d); }
public interface Scannable { void scan(Document d); }
public interface Faxable   { void fax(Document d); }

// 简单打印机只实现它需要的
public class SimplePrinter implements Printable {
    @Override public void print(Document d) { System.out.println("打印"); }
}

// 多功能一体机实现多个
public class MultiFunction implements Printable, Scannable, Faxable {
    @Override public void print(Document d) { System.out.println("打印"); }
    @Override public void scan(Document d)  { System.out.println("扫描"); }
    @Override public void fax(Document d)   { System.out.println("传真"); }
}
```

图解说明（代码对比）：

- 反例的 `SimplePrinter` 里有三个方法**永远不会成功**，这是「假实现」，会让调用方写出充满 `if (x instanceof ...)` 的防御代码。
- 正例用「接口组合」替代「胖接口」，一个类可以按需实现多个细接口，粒度可控。
- 这也是 Java 8 之后推崇的做法：`Comparator`、`Function` 这些单方法接口都是 ISP 的极致体现（函数式接口）。
- 注意不要走极端：把接口拆到「每个方法一个接口」会让类型声明泛滥，失去接口的语义聚合价值。

## 【里氏替换原则】

定义：只要有父类能出现的地方，子类就可以出现，而且替换为子类也不会产生任何错误或异常，使用者可能不需要知道是父类还是子类。但是，反过来就不行，有子类出现的地方，父类未必能适应。

```mermaid
flowchart TD
    A[调用方按父类契约写代码] --> B{换成子类}
    B -->|行为符合契约| C[替换成功<br/>符合 LSP]
    B -->|抛异常/返回意外结果| D[替换失败<br/>违反 LSP]
    D --> E[调用方被迫 instanceof 判类型]
    E --> F[多态失效<br/>退化成 if-else]
```

图解说明：

- LSP 的核心是**契约一致性**：子类必须满足父类的前置条件（不能更严）、后置条件（不能更弱）和不变式。
- 违反 LSP 的常见信号：子类方法抛 `UnsupportedOperationException`、子类加强参数校验导致原来能传的参数不能传、子类改变返回值的业务含义。
- 违反 LSP 后调用方只能用 `instanceof` 做类型判断，这实际上**摧毁了多态的价值**。
- 经典反例是「正方形继承长方形」：`Rectangle.setWidth/setHeight` 的契约是「互不影响」，`Square` 覆写后破坏了这个契约。

经典反例（正方形不是长方形）：

```java
public class Rectangle {
    protected int width, height;
    public void setWidth(int w)  { this.width = w; }
    public void setHeight(int h) { this.height = h; }
    public int area() { return width * height; }
}

public class Square extends Rectangle {
    @Override public void setWidth(int w)  { this.width = w; this.height = w; }   // 违反契约
    @Override public void setHeight(int h) { this.width = h; this.height = h; }   // 违反契约
}

// 调用方按父类契约写的代码
public class AreaChecker {
    public void assertArea(Rectangle r) {
        r.setWidth(5);
        r.setHeight(4);
        // 契约预期：area() == 20。传 Square 时得到 16 → 断言失败
        System.out.println(r.area());
    }
}
```

正例（改成同级兄弟，或改用抽象）：

```java
// 方案一：不继承，Square 与 Rectangle 成为兄弟
public interface Shape { int area(); }

public class Rectangle implements Shape {
    private int width, height;
    public Rectangle(int w, int h) { this.width = w; this.height = h; }
    public void setWidth(int w)  { this.width = w; }
    public void setHeight(int h) { this.height = h; }
    @Override public int area() { return width * height; }
}

public class Square implements Shape {
    private int side;
    public Square(int side) { this.side = side; }
    public void setSide(int s) { this.side = s; }
    @Override public int area() { return side * side; }
}
```

图解说明（代码对比）：

- 反例里 `Square` 的 `setWidth` 偷偷改了 `height`，破坏了父类「宽高互不影响」的不变式，这就是 LSP 违反。
- 注意这个错误**在语法和编译期完全看不出来**，只有运行期断言才会炸，是最难查的一类设计缺陷。
- 正例把 `Square` 和 `Rectangle` 变成实现同一接口的兄弟类，各自保留自己的不变式，调用方用 `Shape` 接口就安全。
- 实践口诀：**先看两个类是否真的是「is-a」关系且行为契约一致**，不完全一致时用组合或共同接口，而不是强行继承。

## 【合成复用原则】

定义：又叫组合/聚合复用原则。它要求在软件复用时，要尽量先使用组合或者聚合等关联关系来实现，其次才考虑使用继承关系来实现。（多用组合，少用继承。）

```mermaid
flowchart TD
    A[需要复用已有功能] --> B{用继承还是组合?}
    B -->|继承| C[编译期绑定<br/>子类依赖父类内部细节<br/>父类改 → 子类抖]
    B -->|组合| D[运行期注入<br/>只依赖接口<br/>可替换 可 mock]
    C --> E[白盒复用<br/>能看到并覆盖 protected 成员]
    D --> F[黑盒复用<br/>只能通过公开接口交互]
```

图解说明：

- 继承是**白盒复用**：子类能看到父类的 protected 成员并覆盖它们，耦合极强，父类一改子类就可能坏。
- 组合是**黑盒复用**：持有接口引用，只能通过公开方法交互，实现可替换、可 mock、可用装饰器增强。
- 「继承」适合真正的 is-a 且契约稳定的关系；其余情况一律优先组合。
- 组合还有一个继承做不到的能力：**运行期动态更换**（换策略、换实现），继承在编译期就定死了。

反例（继承复用）：

```java
// 想复用 HashMap 的存储能力来做一个带过期时间的缓存
public class ExpiringCache<K, V> extends HashMap<K, V> {
    private final long ttlMs;

    public ExpiringCache(long ttlMs) { this.ttlMs = ttlMs; }

    @Override
    public V put(K key, V value) {
        // 覆盖父类已实现的方法 → 违反里氏替换，破坏 HashMap 契约
        scheduleExpire(key);
        return super.put(key, value);
    }

    // 问题：putAll、putIfAbsent、compute 等都没被拦截，缓存会漏过期逻辑
}
```

正例（组合复用）：

```java
public class ExpiringCache<K, V> {
    private final Map<K, V> delegate;      // 组合，不继承
    private final long ttlMs;

    public ExpiringCache(long ttlMs) {
        this.delegate = new ConcurrentHashMap<>();
        this.ttlMs = ttlMs;
    }

    public void put(K key, V value) {
        delegate.put(key, value);
        scheduleExpire(key);                // 所有写入路径都经过这里
    }

    public V get(K key) { return delegate.get(key); }

    private void scheduleExpire(K key) { /* 定时清理 */ }
}
```

图解说明（代码对比）：

- 反例是继承复用的经典灾难：`HashMap` 有多个写入入口（`put`/`putAll`/`putIfAbsent`/`compute`），只覆盖 `put` 会**漏掉其余路径**，导致过期逻辑不生效。
- 更糟的是 `ExpiringCache` 现在是一个 `HashMap`，调用方可以绕过缓存逻辑直接用 `Map` 接口的各种方法，封装被破坏。
- 正例把 `Map` 当字段持有，只暴露 `put`/`get`，所有写入都被拦截，且底层可以随时换成 `ConcurrentHashMap`。
- 这也解释了为什么「不要覆盖基类中已实现的方法」是一条硬准则。

## 【迪米特法则】

定义：迪米特法则（Law of Demeter，LoD）是1987年秋天由lan holland在美国东北大学一个叫做迪米特的项目设计得出的，它要求一个对象应该对其他对象有最少的了解，所以迪米特法则又叫做最少知识原则（Least Knowledge Principle，LKP）。

```mermaid
flowchart TD
    A[你的对象] --> B[直接朋友]
    B --> B1[自己的字段]
    B --> B2[方法参数]
    B --> B3[方法内 new 的对象]
    B --> B4[方法的返回值]
    B --> B5[全局/静态对象]
    C[陌生对象] --> C1[朋友的朋友]
    C --> C2[点号链尾部的对象]
    A -.应该只和 B 说话.-> B
    A -.不该直接找.-> C
```

图解说明：

- 「朋友」指：自己的字段、方法参数、方法内创建的对象、方法返回值、静态/全局对象。**只和这五类对象说话**。
- 违反迪米特法则的典型写法是「**点号链**」：`order.getCustomer().getAddress().getCity().getName()`，一行代码依赖了 4 个类。
- 点号链的代价：中间任何一层的结构调整都会波及你；而且你被迫知道这些类的内部导航方式。
- 解法是**加一个方法**：让 `Order` 提供 `getShippingCityName()`，把内部导航封装在拥有数据的一方，调用方只和 `Order` 说话。

反例（火车残骸）：

```java
public class ShippingCalculator {
    public Money calc(Order order) {
        // 4 层点号，依赖 Customer / Address / City 三个类的内部结构
        String city = order.getCustomer().getAddress().getCity().getName();
        return rateTable.get(city).multiply(order.getWeight());
    }
}
```

正例（委托给拥有数据的一方）：

```java
public class Order {
    private final Customer customer;
    // Order 自己知道怎么拿到城市名，外部不需要知道内部结构
    public String getShippingCityName() {
        return customer.getAddress().getCity().getName();
    }
}

public class ShippingCalculator {
    public Money calc(Order order) {
        String city = order.getShippingCityName();   // 只和 Order 说话
        return rateTable.get(city).multiply(order.getWeight());
    }
}
```

图解说明（代码对比）：

- 反例里 `ShippingCalculator` 知道 `Order→Customer→Address→City` 这条完整导航路径，任何一层重构都会波及它。
- 正例把导航逻辑收进 `Order`，`ShippingCalculator` 只依赖 `Order` 一个类，耦合面大幅收窄。
- 这条法则常被误读为「不要调用别的对象的方法」——不是的，是「不要**穿越**多个对象去拿数据」。
- 过度遵守也会变差：为了不出现点号链而到处加转发方法，会让类的接口膨胀。原则要求的是「最少了解」，不是「零了解」。

## 七条原则对照表

| 原则 | 一句话 | 判断违反的信号 | 主要手段 |
|---|---|---|---|
| 开闭 OCP | 对扩展开放，对修改关闭 | 加功能要改已有方法 | 抽象接口 + 多态 + 注册表 |
| 依赖倒置 DIP | 都依赖抽象，抽象不依赖细节 | 高层模块里出现 `new 具体类` | 构造器注入 / DI 容器 |
| 单一职责 SRP | 一个类只因一个原因变化 | 改业务规则要动无关类 | 按变化原因拆分 |
| 接口隔离 ISP | 不强迫依赖用不到的接口 | 实现类里有方法抛 `UnsupportedOperationException` | 拆细接口，按需实现 |
| 里氏替换 LSP | 子类必须能替换父类 | 调用方需要 `instanceof` 判类型 | 改用组合或共同接口 |
| 合成复用 CRP | 多用组合，少用继承 | 继承只为了复用方法 | 持有接口引用 |
| 迪米特 LoD | 只和你的密友谈话 | 代码里出现长点号链 | 加转发方法，封装导航 |

图解说明（读表要点）：

- 「判断违反的信号」这一列最实用：看到这些信号就说明对应原则已经破了。
- 原则之间有**因果链**：单一职责做好 → 改动局部化 → 更容易满足开闭；依赖倒置做好 → 扩展只需加类 → 开闭自然达成。
- 原则之间也有**张力**：ISP 要求接口拆细，LoD 要求少依赖，SRP 要求类拆细——拆得越细依赖越多，需要平衡。
- 实践建议：**用开闭原则做最终检验**（改动一个需求要动几个文件），其他原则作为达成它的手段。

## 【总结】

在观察者模式中，会改变的是主题的状态，以及观察者的数目和类型。用这个模式，你可以改变依赖于主题状态的对象，却不必改变主题。这就叫提前规划。

1.找出程序中会变化的方面，然后将其和固定不变的方面相分离；

主题与观察者都使用接口：观察者利用主题的接口向主题注册，而主题利用观察者接口通知观察者。这样可以让两者之间运作正常，又同时具有松耦合的优点。

2.针对接口编程，不针对实现编程；

观察者模式利用"组合"将许多观察者组合进主题中。对象之间的这种关系不是通过继承产生的，而是在运行时利用组合方式而产生的。

3.多用组合，少用继承；

```mermaid
flowchart TD
    A[需求变化先问: 什么会变?] --> B[把会变的独立出来]
    B --> C[会变的与不变的分层]
    C --> D[用接口定义边界]
    D --> E[用组合在运行时装配]
    E --> F[新增实现类, 不改老代码]
    F --> G{是否需要让高层<br/>不依赖具体类?}
    G -->|是| H[依赖抽象 / 依赖注入]
    G -->|否| I[保持简单]
```

图解说明：

- 这张图把九条建议串成一条**从需求到代码的推导链**：先识别变化点，再分离，再抽象，再用组合装配。
- 「找出变化点」是整条链的起点，也是最难的一步——它需要对业务的理解，而不是对模式的记忆。
- 「用接口定义边界」和「用组合在运行时装配」是实现手段，对应第 2、3 条建议。
- 最后的分支是**克制**：不是所有代码都需要抽象层，简单稳定的代码保持简单才是对的。

（1）找出应用中可能需要变化之外，把它们独立出来，不要和那些不需要变化的代码混在一起。

（2）针对接口编程，而不是针对实现编程。

（3）多用组合，少用继承。

（4）为了交互对象之间的松耦合设计而努力。

（5）类应该对扩展开放，对修改关闭。

（6）要依赖抽象，不要依赖具体类。（依赖倒置原则：Dependency Inversion Principle）

（7）最少知识原则：只和你的密友谈话。

（8）别调用我们，我们会调用你。

（9）一个类应该只有一个引起变化的原因。

```mermaid
flowchart LR
    subgraph 前三条[识别与封装变化]
        P1[1 分离变化与不变]
        P2[2 针对接口编程]
        P3[3 多用组合少用继承]
    end
    subgraph 中三条[约束依赖方向]
        P4[4 松耦合设计]
        P5[5 对扩展开放对修改关闭]
        P6[6 依赖抽象不依赖具体]
    end
    subgraph 后三条[控制知识与职责]
        P7[7 只和密友谈话]
        P8[8 别调用我们 我们调用你]
        P9[9 单一变化原因]
    end
    P1 --> P2 --> P3
    P3 --> P4 --> P5 --> P6
    P6 --> P7 --> P8 --> P9
```

图解说明：

- 九条建议按**递进关系**分成三组：前三条讲「怎么封装变化」，中三条讲「依赖往哪个方向指」，后三条讲「知道多少、职责多大」。
- 第 8 条「别调用我们，我们会调用你」（好莱坞原则）是**模板方法、依赖注入、事件回调**的共同表述：框架掌握控制流，扩展点由框架回调。
- 第 7、9 条是「收窄」的思路：少知道别人（迪米特）、少因不同原因变化（单一职责），本质都是**减小耦合面**。
- 九条不是并列的清单而是一条路径：从「识别变化」出发，最终落到「每个类只因一个原因变化」。

## 常见误区

- **「原则必须全部满足」**：原则之间有张力，SRP 拆太细会违反 LoD，需要权衡。
- **「用了接口就满足依赖倒置」**：抽象接口如果由低层实现决定形状（暴露了实现细节），依赖方向仍然是错的。
- **「继承一律不能用」**：真正的 is-a 且契约稳定时（如 `Exception` 体系、`AbstractList`）继承是合适的。
- **「开闭原则意味着永不改代码」**：不可能，目标是**把改动面收窄到最不稳定的地方**，而不是零改动。
- **「单一职责就是方法要短」**：SRP 说的是类因几种原因变化，与方法长短无关。
- **「迪米特法则禁止调用别的对象」**：它禁止的是「穿越多个对象取数据」的点号链，不是禁止协作。

## 相关笔记

- [什么是设计模式？](what-are-design-patterns.md)
- [创建型模式](creational-patterns.md)
- [各设计模式对比总结及应用场景](design-patterns-comparison-and-scenarios.md)
- [结构型模式](structural-patterns.md)
- [行为型模式](behavioral-patterns.md)
