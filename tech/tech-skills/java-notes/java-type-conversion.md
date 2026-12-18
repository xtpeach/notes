---
title: Java<类型转换>
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# Java<类型转换>

> **一句话**：编译器能拦住显式的类型错误，拦不住隐式的精度丢失、拆箱 NPE 与编码不一致——写转换代码时，把「值可能是什么」的范围想清楚，比记住语法更重要。

## 一、背景：为什么类型转换是 Java 里最容易出错的地方

Java 是**静态强类型**语言：变量在编译期就有确定的类型，编译器会拦住绝大部分类型不匹配的赋值。但类型转换仍然无处不在——从数据库读出的 `BigDecimal` 要变成 `long`、HTTP 传来的字符串要变成 `Integer`、多态场景下父类引用要还原成子类、序列化框架要在 `byte[]`、`String` 与对象之间来回转换。

类型转换出错的代价通常很高：一部分是**编译期错误**（编译器直接拒绝，成本很低），另一部分是**运行期错误或静默的错误结果**——`ClassCastException`、`NullPointerException`、精度丢失、数值溢出、编码乱码。这些问题往往在特定数据或特定并发时序下才暴露，排查成本远高于编译错误。

因此本笔记把 Java 中的类型转换系统性地分成六类逐一说明：**基本类型的隐式/显式转换、装箱与拆箱、引用类型转换（向上/向下转型）、字符串与数值互转、日期时间转换、二进制与文本编码转换**。

```mermaid
mindmap
  root((Java 类型转换))
    基本类型
      隐式提升
        I1["byte 到 short 到 int"]
        I2["int 到 long 到 float 到 double"]
        I3["char 到 int"]
      显式强转
        N1["截断小数"]
        N2["高位溢出回绕"]
      表达式提升
        E1["双目运算至少提升为 int"]
        E2["优先级 double float long int"]
    装箱拆箱
      B1["valueOf 与 xxxValue"]
      B2["Integer 缓存 -128 到 127"]
      B3["null 拆箱抛 NPE"]
    引用转型
      C1["向上转型自动安全"]
      C2["向下转型需 instanceof"]
      C3["泛型类型擦除"]
    跨边界
      X1["字符串与数值互转"]
      X2["日期与文本互转"]
      X3["字符串与字节数组"]
      X4["对象与字节数组"]
```

图解说明：

- 六类转换的风险分布很不均匀：基本类型转换**不会抛异常**（静默丢精度），引用转型**会抛异常**（`ClassCastException`）。
- 数值主线与对象主线各自有「隐式」陷阱：前者是提升与截断，后者是缓存与拆箱。
- 跨边界转换（字符串、日期、字节）没有编译器保护，全靠显式指定格式与编码。

## 二、基本数据类型的转换

### 2.1 隐式转换（自动类型提升）

基本类型按取值范围从小到大排列：

```text
byte → short → int → long → float → double
        char ↗
```

**范围小的类型向范围大的类型赋值时，编译器自动完成转换**，不需要写任何语法：

```java
byte b = 10;
int i = b;        // 自动，byte → int
long l = i;       // 自动，int → long
double d = l;     // 自动，long → double
char c = 'A';
int ci = c;       // 自动，char → int，ci == 65
```

注意 `char` 的特殊性：`char` 是无符号的 16 位整型，可以自动提升到 `int`，但 `short` 与 `char` 之间**不能**自动转换，因为两者取值范围互不包含。

```text
基本类型转换方向与精度损失（越往右范围越大）

   byte(8) → short(16) → int(32) → long(64) → float(32) → double(64)
                ↑             ↑
                char(16) ─────┘（char 可自动到 int，但 short ↔ char 互不包含）

   ──── 隐式转换（自动，无信息损失）────►
   ◄──── 显式强转（手动，可能丢信息）────

   精度损失点（强转时的坑）：
     double → float      有效位数减少（double 约 15~17 位，float 约 7 位）
     double/float → 整数  小数部分被截断（向零取整，不是四舍五入）
     long → int          高位按位截断，可能变成负数
     int → byte/short    保留低 8/16 位，超范围时结果「对不上」

   例：int 300 = 0b1_0010_1100 → (byte) 300 = 0b0010_1100 = 44
```

图解说明：

- 方向图中「自动」与「强转」的分界不是按位数，而是按**取值范围是否完全包含**——所以 `short` 与 `char` 位数相同却不能互转。
- `float` 位数比 `long` 少，却排在 `long` 右边，说明隐式转换看的是「范围」而不是「精度」，因此 `long → float` 是**自动但会丢精度**的转换。
- 所有强转都**不抛异常**，只是安静地给出一个「不对」的值，所以强转前必须自己判范围。

```mermaid
flowchart LR
    A["byte / short / char"] --> B["int"]
    B --> C["long"]
    C --> D["float"]
    D --> E["double"]
    A -.->|"自动"| B
    B -.->|"自动"| C
    C -.->|"自动但丢精度"| D
    D -.->|"自动"| E
    E ==>|"必须强转 (T)"| D
    D ==>|"必须强转"| C
    C ==>|"必须强转"| B
    B ==>|"必须强转"| A
```

图解说明：

- 虚线（自动）方向永远安全，实线（强转）方向每一段都有信息损失风险。
- 二元运算时会先做**二进制数值提升**：`byte`/`short`/`char` 一律先变 `int`，所以 `byte + byte` 的结果是 `int`。
- 表达式里的隐式提升是「不可见」的，排查数值结果异常时要先看最终类型是什么。

### 2.2 表达式中的自动提升规则

当二元运算符两侧类型不同时，Java 会先做「二进制数值提升」：

1. 如果任一操作数是 `double`，另一个转成 `double`；
2. 否则如果任一是 `float`，另一个转成 `float`；
3. 否则如果任一是 `long`，另一个转成 `long`；
4. 否则**两者都转成 `int`**。

第 4 条是最容易踩坑的地方：

```java
byte a = 1, b = 2;
// byte c = a + b;     // 编译错误：a + b 的结果是 int
byte c = (byte) (a + b); // 必须显式强转

int i = 1;
long l = 2L;
long r = i + l;      // i 被提升为 long，结果是 long
```

### 2.3 显式转换（强制类型转换 / 窄化）

范围大的类型转成范围小的类型，编译器不允许自动完成，必须显式强转，**并且可能丢失信息**：

```java
int i = 300;
byte b = (byte) i;   // b == 44，不是 300

long big = 2147483648L;      // 2^31，超出 int 范围
int truncated = (int) big;   // -2147483648，发生溢出回绕
```

要点：

- 整数强转是**按位截断**（保留低 N 位），结果可能变成负数；
- `double` → `float` 或 `double`/`float` → 整数会**截断小数部分**（向零取整），不是四舍五入；
- 超出目标类型范围时不会抛异常，只是得到一个「不对」的值，所以**强转前必须自己判断范围**。

```java
double d = 3.99;
int n = (int) d;      // 3，向零取整
int rounded = (int) Math.round(d);  // 4，四舍五入后再转
```

### 2.4 浮点数精度问题

`float` 与 `double` 是二进制浮点，**不能精确表示十进制小数**：

```java
System.out.println(0.1 + 0.2);   // 0.30000000000000004
System.out.println(0.1f == 0.1); // false
```

金额、汇率等需要精确计算的场景必须使用 `BigDecimal`，并且**一定要用字符串构造**：

```java
// 错误：double 本身已经不精确
BigDecimal bad = new BigDecimal(0.1);          // 0.1000000000000000055511151231257827021181583404541015625

// 正确：用字符串或 valueOf
BigDecimal good = new BigDecimal("0.1");
BigDecimal alsoOk = BigDecimal.valueOf(0.1);   // 内部走 Double.toString，通常等于 0.1

// 加减乘用 add/subtract/multiply
BigDecimal sum = new BigDecimal("0.1").add(new BigDecimal("0.2"));  // 0.3

// 除法必须指定精度与舍入模式，否则除不尽会抛 ArithmeticException
BigDecimal q = new BigDecimal("1").divide(new BigDecimal("3"), 2, RoundingMode.HALF_UP);  // 0.33
```

## 三、装箱与拆箱（基本类型 ↔ 包装类型）

### 3.1 机制

每个基本类型都有对应的包装类：

| 基本类型 | 包装类 |
| --- | --- |
| byte / short / int / long | Byte / Short / Integer / Long |
| float / double | Float / Double |
| char | Character |
| boolean | Boolean |

JDK 5 引入自动装箱（autoboxing）与自动拆箱（unboxing），让两者可以自动互转：

```java
Integer boxed = 100;          // 自动装箱，等价于 Integer.valueOf(100)
int unboxed = boxed;          // 自动拆箱，等价于 boxed.intValue()

List<Integer> list = new ArrayList<>();
list.add(1);                  // 自动装箱（泛型只能是引用类型）
int first = list.get(0);      // 自动拆箱
```

编译器实际生成的字节码是 `Integer.valueOf` / `Integer.intValue`，所以「自动」只是语法糖，行为与手写一致。

```text
装箱 / 拆箱的真实过程

  装箱（基本 → 包装）
     int 100 ──Integer.valueOf(100)──► Integer 对象
                    │
                    ├─ -128 ~ 127 ：命中 IntegerCache，返回同一个对象
                    └─ 其他值      ：在堆上 new 一个新对象

  拆箱（包装 → 基本）
     Integer 对象 ──intValue()──► int
                    │
                    └─ 对象为 null 时 → NullPointerException

  常见触发点（编译器自动插入拆箱）：
     Integer x = null;
     int y = x;              赋值
     int z = x + 1;          算术运算
     if (x > 0) { }          关系运算
     (flag) ? 1 : x          三目混合类型
```

图解说明：

- 「自动」只是语法糖：字节码里就是 `valueOf`/`intValue`，所有语义（包括缓存与 NPE）都真实存在。
- 缓存只覆盖 `Integer` 的 -128~127（以及 `Long`/`Short`/`Byte`/`Character` 的对应区间），`Float`/`Double` 没有缓存。
- 拆箱 NPE 最隐蔽的位置是三目运算符与算术运算——代码里看不到任何 `intValue()`，但它就在那里执行。

### 3.2 陷阱一：Integer 缓存与 `==`

`Integer.valueOf` 对 **-128 ~ 127** 范围内的值走缓存（`IntegerCache`），返回同一个对象：

```java
Integer a = 127, b = 127;
System.out.println(a == b);          // true：命中缓存，是同一个对象

Integer c = 128, d = 128;
System.out.println(c == d);          // false：超出缓存范围，堆上两个对象
System.out.println(c.equals(d));     // true：equals 比较值
```

结论：**包装类之间的值比较一律用 `equals`**，永远不要用 `==`。`Long`、`Short`、`Byte`、`Character` 也有类似缓存，而 `Float`、`Double` 没有。

### 3.3 陷阱二：拆箱导致 NPE

```java
Integer x = null;
int y = x;   // 运行时抛出 NullPointerException
```

凡是「包装类型 → 基本类型」的赋值、参与算术运算、被当作条件判断，都可能触发拆箱并抛出 NPE。这也是为什么阿里巴巴 Java 开发手册要求 **POJO 类属性、RPC 参数与返回值必须使用包装类型**，而局部变量用基本类型——前者用 `null` 表达「没有值」，后者避免意外拆箱。

```java
// 安全做法：显式判空并给默认值
int y = (x != null) ? x : 0;
```

### 3.4 陷阱三：三目运算符的隐式拆箱

```java
Integer i = null;
Integer result = (flag) ? 1 : i;  // 第二个分支是 Integer，不会拆箱
int r = (flag) ? 1 : i;           // 编译后两个分支统一为 int，i 被拆箱 → NPE
```

这是 JDK 规范里明确提到过的经典坑：当三目运算符的两个分支一个是 `int`、一个是 `Integer` 时，会做二进制数值提升，`Integer` 被强制拆箱。为避免歧义，**两个分支保持类型一致**。

## 四、引用类型转换（向上转型与向下转型）

### 4.1 向上转型（upcasting）

子类对象赋值给父类（或接口）引用，**自动完成、永远安全**：

```java
class Animal { void eat() {} }
class Dog extends Animal { void bark() {} }

Dog dog = new Dog();
Animal animal = dog;   // 向上转型，自动
animal.eat();          // 可以调用父类方法
// animal.bark();      // 编译错误：父类引用看不到子类特有方法
```

注意：转型后**对象本身没有变**（依然是 `Dog` 实例），只是「视图」变窄了。运行时的实际类型通过 `animal.getClass()` 仍然得到 `Dog`。

### 4.2 向下转型（downcasting）

把父类引用还原成子类引用，必须显式强转，并且**运行时会检查类型**，不匹配则抛 `ClassCastException`：

```java
Animal animal = new Dog();
Dog dog = (Dog) animal;   // OK，实际对象是 Dog

Animal cat = new Animal();
// Dog bad = (Dog) cat;    // 运行时抛 ClassCastException
```

为了避免异常，转型前必须用 `instanceof` 判断：

```mermaid
flowchart TD
    A["父类/接口引用 ref"] --> B{"直接 (Dog) ref ?"}
    B -->|实际对象是 Dog| C["转型成功，拿到子类引用"]
    B -->|实际对象不是 Dog| D["运行期抛 ClassCastException"]
    A --> E{"先 instanceof 判断"}
    E -->|ref instanceof Dog 为 true| F["(Dog) ref 安全转型"]
    E -->|false| G["走 else 分支或提前 return"]
    E -->|null| H["instanceof 对任何类型都返回 false<br/>不会 NPE"]
    C --> I["对象本身没变<br/>getClass() 仍是 Dog"]
    F --> I
```

图解说明：

- 转型改的只是**引用的静态类型（视图）**，堆里的对象一个字节都没变，`getClass()` 仍然返回真实类型。
- 向下转型的风险在运行期：编译期只看引用类型，编译器拦不住 `Animal → Dog` 这种可能失败的转换。
- `instanceof` 天然对 `null` 安全（返回 `false`），所以它是转型前唯一可靠的护栏。

```java
if (animal instanceof Dog) {
    Dog d = (Dog) animal;
    d.bark();
}
```

### 4.3 instanceof 与模式匹配

JDK 16 起 `instanceof` 支持**模式匹配**，判断与绑定合二为一：

```java
// 传统写法
if (animal instanceof Dog) {
    Dog d = (Dog) animal;
    d.bark();
}

// JDK 16+ 模式匹配
if (animal instanceof Dog d) {
    d.bark();   // d 已在作用域内，类型安全
}

// 带否定条件时变量同样可用（作用域为 else 分支）
if (!(animal instanceof Dog d)) {
    return;
}
d.bark();
```

JDK 17 进一步支持 `switch` 模式匹配（需配合密封类 `sealed` 使用效果最佳），具体语法**以具体版本为准**。

```java
// JDK 17+ switch 模式匹配（示例，具体以版本文档为准）
String desc = switch (animal) {
    case Dog d    -> "dog: " + d.name();
    case Cat c    -> "cat: " + c.name();
    default       -> "unknown";
};
```

### 4.4 泛型中的类型转换

泛型在编译期做类型检查，但运行期因**类型擦除**无法检查某些转换，因此会出现「堆污染」和 `ClassCastException`：

```java
List<String> list = new ArrayList<>();
// list.add(1);        // 编译错误：泛型检查生效
List raw = list;       // 用原始类型绕开检查
raw.add(1);             // 编译通过，运行期才出问题
String s = list.get(0); // ClassCastException：实际是 Integer
```

要点：

- 不要使用原始类型（raw type）绕开泛型检查；
- `List<String>` **不是** `List<Object>` 的子类型（泛型不协变），需要用 `List<?>` 或 `List<? extends Object>`；
- 数组是协变的（`String[]` 是 `Object[]` 的子类型），因此往 `Object[]` 里放 `Integer` 会在运行期抛 `ArrayStoreException`。这是数组与泛型的重要区别。

## 五、字符串与数值的互转

### 5.1 数值 → 字符串

```java
int i = 42;
String s1 = String.valueOf(i);   // 推荐
String s2 = Integer.toString(i);
String s3 = "" + i;              // 可行但不推荐，语义不清

double d = 3.14159;
String s4 = String.valueOf(d);   // "3.14159"
String s5 = String.format("%.2f", d);  // "3.14"，控制格式
```

### 5.2 字符串 → 数值

```java
int i = Integer.parseInt("42");        // 失败抛 NumberFormatException
long l = Long.parseLong("42");
double d = Double.parseDouble("3.14");
Integer boxed = Integer.valueOf("42"); // 返回包装对象
int hex = Integer.parseInt("ff", 16);  // 255，指定进制
```

注意：

- `parseInt` 抛 `NumberFormatException`（受检之外的运行时异常），必须捕获或提前校验；
- **不要用 `Integer.parseInt` 处理可能为 `null` 的字符串**（会 NPE）；
- 字符串前后有空格要先 `trim()`；
- `Boolean.parseBoolean("yes")` 返回 `false`（只有忽略大小写的 `"true"` 才是 true），不要误以为它能解析 "yes"/"1"。

安全的转换工具方法：

```java
/** 解析失败返回默认值，避免异常中断流程 */
public static int parseIntSafe(String s, int defaultValue) {
    if (s == null || s.trim().isEmpty()) {
        return defaultValue;
    }
    try {
        return Integer.parseInt(s.trim());
    } catch (NumberFormatException e) {
        return defaultValue;
    }
}
```

### 5.3 字符串 ↔ char[] / char

```java
String s = "abc";
char[] chars = s.toCharArray();
char first = s.charAt(0);
String back = new String(chars);
```

## 六、日期时间的转换

### 6.1 旧 API（Date / Calendar / SimpleDateFormat）

```java
Date now = new Date();
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
String text = sdf.format(now);                 // Date → String
Date parsed = sdf.parse("2026-12-14 10:23:11"); // String → Date
```

问题：

- `Date` 可变、`SimpleDateFormat` **线程不安全**，共享使用必然出错；
- 月份从 0 开始、时区处理混乱，设计上就容易用错。

### 6.2 新 API（java.time，JDK 8+）

```java
// 当前时间
LocalDateTime now = LocalDateTime.now();
LocalDate today = LocalDate.now();

// 格式化（DateTimeFormatter 不可变、线程安全，可定义为 static final）
private static final DateTimeFormatter FMT =
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
String text = now.format(FMT);
LocalDateTime parsed = LocalDateTime.parse("2026-12-14 10:23:11", FMT);

// 与时间戳互转（需要指定时区）
long epochMilli = now.atZone(ZoneId.systemDefault()).toInstant().toEpochMilli();
LocalDateTime fromTs = LocalDateTime.ofInstant(
        Instant.ofEpochMilli(epochMilli), ZoneId.systemDefault());

// 与旧 API 互转
Date legacy = Date.from(now.atZone(ZoneId.systemDefault()).toInstant());
LocalDateTime fromLegacy = legacy.toInstant()
        .atZone(ZoneId.systemDefault()).toLocalDateTime();
```

原则：**新代码一律用 `java.time`**；只在与老代码、老框架（要求传 `java.util.Date`）交互时才做转换。`Date` → 新 API 是常见迁移方向。

## 七、二进制与文本编码转换

### 7.1 String ↔ byte[]

这是最常被忽视、也最常出乱码的地方：

```java
// 推荐：显式指定字符集
byte[] bytes = "你好".getBytes(StandardCharsets.UTF_8);
String back = new String(bytes, StandardCharsets.UTF_8);

// 不推荐：依赖平台默认编码（Windows 与 Linux 默认不同，跨环境必出乱码）
byte[] bad = "你好".getBytes();
```

要点：**任何 `String` ↔ `byte[]` 的转换都必须显式指定 `Charset`**，否则行为取决于 JVM 的 `file.encoding`，Windows 上通常是 GBK，Linux 容器里常是 UTF-8。

```text
编码转换链路（乱码是怎么产生的）

  编码（写）                                解码（读）
  "你好"                                    byte[]
    │ getBytes(UTF-8)                         │ new String(bytes, UTF-8)
    ▼                                         ▼
  E4 BD A0 E5 A5 BD  ──────►  一致  ──────►  "你好"   ✔
    │ getBytes(GBK)                            │ new String(bytes, UTF-8)
    ▼                                         ▼
  C4 E3 BA C3        ──────► 不一致 ──────►  "��"    ✘ 乱码

  规则：编码端与解码端必须用同一个 Charset；
        省略 Charset → 依赖 file.encoding → 跨平台必炸
```

图解说明：

- 乱码不是「编码错了」，而是**两端 Charset 不一致**：字节本身是对的，用错字符集解读就会得到无意义的字符。
- 一旦字节已经按错误编码写出并落盘/发到网络上，事后无法「无损还原」，只能重传或重写。
- 因此所有 `getBytes()` / `new String(byte[])` 都必须带 `StandardCharsets` 常量，代码评审时把它当成硬性检查项。

### 7.2 基本类型 ↔ byte[]（网络传输场景）

没有直接方法，需要手工按位拆分或借助 `ByteBuffer`：

```java
// 手工拆分（大端序）
int value = 0x01020304;
byte[] bytes = new byte[] {
    (byte) (value >>> 24), (byte) (value >>> 16),
    (byte) (value >>> 8),  (byte) value
};

// 用 ByteBuffer 更清晰
ByteBuffer buf = ByteBuffer.allocate(4).order(ByteOrder.BIG_ENDIAN);
buf.putInt(value);
byte[] result = buf.array();

ByteBuffer read = ByteBuffer.wrap(result).order(ByteOrder.BIG_ENDIAN);
int restored = read.getInt();   // 0x01020304
```

**字节序（endianness）必须两端一致**，网络协议通常规定大端序（Big Endian / Network Byte Order）。用 `DataOutputStream.writeInt` 写出的一定是大端序。

### 7.3 对象 ↔ byte[]（序列化）

```java
// Java 原生序列化（要求类实现 Serializable）
ByteArrayOutputStream bos = new ByteArrayOutputStream();
try (ObjectOutputStream oos = new ObjectOutputStream(bos)) {
    oos.writeObject(obj);
}
byte[] data = bos.toByteArray();

try (ObjectInputStream ois =
             new ObjectInputStream(new ByteArrayInputStream(data))) {
    MyObject restored = (MyObject) ois.readObject();
}
```

工程上更常用 JSON（Jackson）或 Protobuf 做跨语言序列化。JSON 转换的坑主要在**日期格式**、**null 字段是否输出**、**数字精度**（`long` 超过 2^53 传到前端 JS 会丢精度，需要序列化成字符串）。

## 八、常见问题与注意事项

1. **强转前先判断范围与类型**。数值强转是静默截断，不抛异常；引用强转失败会抛 `ClassCastException`，先 `instanceof` 再转。
2. **包装类比较永远用 `equals`**，不要依赖 `IntegerCache` 的缓存行为（它只覆盖 -128~127，且可通过 JVM 参数调整上限）。
3. **警惕隐式拆箱**：`Integer` 为 `null` 时参与算术、赋值给 `int`、三目运算混用，都会 NPE。
4. **金额一律用 `BigDecimal(String)`**，不要用 `double`，也不要 `new BigDecimal(double)`；除法必须指定精度与舍入模式。
5. **字符串转数字要处理异常与 null**，用工具方法兜底默认值，或用 Apache Commons 的 `NumberUtils`。
6. **编码转换必须显式指定 Charset**，不要用无参 `getBytes()` / `new String(byte[])`。
7. **泛型不要用原始类型**绕过检查，否则运行期 `ClassCastException` 会出现在离现场很远的地方。
8. **框架的类型转换能力有边界**。Spring MVC 的 `Converter`、Jackson 的 `@JsonFormat`、MyBatis 的 `TypeHandler` 都能自动转换，但遇到 `String → Enum`、复杂格式日期时需要自定义转换器，并注意 `null` 与非法值的处理。
9. **版本差异**：模式匹配的 `instanceof`（JDK 16）、`switch` 模式匹配（JDK 17）、`record`（JDK 16）、`var`（JDK 10）等特性会影响类型转换的写法，**具体语法以实际 JDK 版本为准**。

## 八、框架中的自动类型转换

实际开发里大量类型转换由框架完成，但**边界条件仍需自己把关**：

**Spring MVC 参数绑定**

```java
@GetMapping("/users/{id}")
public UserVO get(@PathVariable Long id,
                  @RequestParam(required = false) Integer status,
                  @RequestParam(defaultValue = "1") int page) {
    // "/users/abc" → 转换失败，抛 MethodArgumentTypeMismatchException（默认返回 400）
    // status 缺失 → null；page 缺失 → 取默认值 1
    return service.find(id, status, page);
}
```

要点：

- `required = false` 且参数为包装类型时，缺失就是 `null`；若声明成基本类型 `int` 而未设默认值，框架会因无法赋值而报错；
- `defaultValue` 是最稳妥的写法，避免拆箱 NPE；
- 全局异常处理器里把 `MethodArgumentTypeMismatchException`、`HttpMessageNotReadableException` 统一转成友好的错误码。

**Jackson JSON 转换**

```java
public class OrderVO {
    private Long id;

    // 日期格式与时区必须显式声明，否则依赖全局配置，跨服务时容易出错
    @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss", timezone = "GMT+8")
    private LocalDateTime createTime;

    // null 字段是否输出由全局 @JsonInclude 决定
    private String remark;

    // 反序列化时忽略未知字段，避免对端加字段导致失败
    @JsonIgnoreProperties(ignoreUnknown = true)
    private transient String internal;
}
```

**枚举的自定义转换**

```java
public enum OrderStatusEnum {
    UNPAID(0, "未支付"), PAID(1, "已支付");

    private final int code;
    private final String label;
    OrderStatusEnum(int code, String label) { this.code = code; this.label = label; }

    /** 把数据库里的数字安全地转成枚举，非法值返回 null 而不是抛异常 */
    public static OrderStatusEnum of(Integer code) {
        if (code == null) {
            return null;
        }
        for (OrderStatusEnum e : values()) {
            if (e.code == code) {
                return e;
            }
        }
        return null;
    }
    public int getCode() { return code; }
    public String getLabel() { return label; }
}
```

MyBatis 中还可用 `TypeHandler` 自定义 Java 类型与 JDBC 类型的映射，例如把 `List<String>` 存成逗号分隔的字符串。注意：加了 `TypeHandler` 后，XML 里的 `javaType`/`jdbcType` 写法要与之匹配，具体配置**以所用版本文档为准**。

## 八、附：一页速查表

| 场景 | 推荐写法 | 避免写法 |
| --- | --- | --- |
| 整数转字符串 | `String.valueOf(i)` | `"" + i` 混用语义 |
| 字符串转整数 | `Integer.parseInt(s.trim())` + 捕获 `NumberFormatException` | 不判空直接转 |
| 包装类比较 | `a.equals(b)` 或 `Objects.equals(a, b)` | `a == b` |
| 包装类转基本类型 | 先判空再拆箱，或 `Objects.requireNonNullElse` | 直接赋值给 `int` |
| 精确小数 | `new BigDecimal("0.1")` | `new BigDecimal(0.1)`、`double` 运算 |
| 除法 | `divide(b, 2, RoundingMode.HALF_UP)` | 不指定精度 |
| 父类转子类 | `if (o instanceof Dog d) { ... }` | 无判断直接强转 |
| 字符串转字节 | `s.getBytes(StandardCharsets.UTF_8)` | `s.getBytes()` |
| 日期格式化 | `DateTimeFormatter`（线程安全） | 共享 `SimpleDateFormat` |
| 对象转数组 | `list.toArray(new String[list.size()])` | `list.toArray()` 强转 |

## 九、小结

Java 的类型转换可以归纳为三条主线：

- **数值主线**：小范围自动转大范围（隐式提升），大范围转小范围必须显式强转并承担截断/溢出风险；表达式中按 `double > float > long > int` 提升，`byte/short/char` 运算前一律提升为 `int`；精确小数用 `BigDecimal(String)`。
- **对象主线**：装箱拆箱是 `valueOf`/`xxxValue` 的语法糖，缓存区间与 `null` 拆箱是两大陷阱；引用转型中向上转型自动安全，向下转型必须 `instanceof` 判断（JDK 16+ 用模式匹配简化）；泛型因类型擦除无法在运行期完全约束。
- **跨边界主线**：字符串 ↔ 数值、日期 ↔ 文本、字符串 ↔ 字节数组、对象 ↔ 字节数组，这些转换的共同要求是**显式指定格式与编码**，并对 `null`、非法值、超范围值做出明确处理。

一句话总结：**编译器能帮你拦住显式的类型错误，拦不住隐式的精度丢失、拆箱 NPE 与编码不一致。写转换代码时，把「值可能是什么」的范围想清楚，比记住语法更重要。**

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
