---
title: class文件中的各组成字段简单说明
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# class文件中的各组成字段简单说明

class文件中的各组成字段简单说明

> **一句话**：class 文件就是「一个魔数 + 一个版本门禁 + 一张常量池 + 几个索引 + 三张成员表 + 一张可扩展属性表」的紧凑二进制结构，读懂它就等于读懂了 `javap -v` 的全部输出。

## 一、背景：为什么需要理解 class 文件格式

Java 之所以能够实现「一次编写，到处运行」（Write Once, Run Anywhere），核心在于它把源代码编译成了一种与平台无关的中间格式——字节码（bytecode）。javac 编译器把 `.java` 源文件编译成 `.class` 文件，JVM 再把 `.class` 文件解释执行或即时编译成本地机器码。

`.class` 文件并不是给人类阅读的，而是给 JVM 看的，因此它采用了一套**紧凑的二进制格式**：

- 所有数据都以**字节（byte）**为单位紧密排列，**没有对齐填充**（这一点与 C 语言结构体不同）。
- 采用**大端序（Big-Endian）**存储，即高位字节在前。
- 数值用**无符号数**（u1、u2、u4、u8）表示，没有符号位。
- 用一个**表（table）**的概念描述复合结构，表由若干个条目（entry）组成，条目的个数由前面的计数（count）字段给出。

因此，一个 class 文件在逻辑上就是「一个结构体 + 若干个表」。理解这个格式，是理解类加载过程（验证、准备、解析）、字节码指令、常量池解析、以及 ASM、ByteBuddy 等字节码操作框架的前提。

## 二、class 文件整体结构总览

按《Java Virtual Machine Specification》（Java SE 8 及之后版本，Chapter 4. The `class` File Format）的定义，class 文件由以下部分顺序组成：

```text
ClassFile {
    u4             magic;                 // 魔数
    u2             minor_version;         // 次版本号
    u2             major_version;         // 主版本号
    u2             constant_pool_count;   // 常量池容量计数
    cp_info        constant_pool[constant_pool_count-1];  // 常量池
    u2             access_flags;          // 访问标志
    u2             this_class;            // 类索引
    u2             super_class;           // 父类索引
    u2             interfaces_count;      // 接口计数
    u2             interfaces[interfaces_count];          // 接口索引表
    u2             fields_count;          // 字段计数
    field_info     fields[fields_count];  // 字段表
    u2             methods_count;         // 方法计数
    method_info    methods[methods_count];// 方法表
    u2             attributes_count;      // 属性计数
    attribute_info attributes[attributes_count];          // 属性表
}
```

注意几个关键点：

1. `constant_pool_count` 的值是「常量池条目数 + 1」，真正的条目数是 `constant_pool_count - 1`。这是历史遗留设计：索引 0 被保留为「不指向任何常量」的哨兵值，方便表示 `this_class` 等字段为空的情况。
2. `interfaces`、`fields`、`methods`、`attributes` 都是「计数 + 数组」的形式，前一个 u2 指明个数。
3. 常量池是唯一一个条目长度**不固定**的结构，所以它的每个条目都自带一个 tag 字节指明类型。

```text
class 文件的物理排布（从偏移 0 开始，大端序，无对齐填充）

 偏移  长度   字段                        说明
 ──────────────────────────────────────────────────────────────
  0     4    magic                       0xCAFEBABE，文件格式识别
  4     2    minor_version               次版本号（在前）
  6     2    major_version               主版本号（在后），52 = JDK 8
  8     2    constant_pool_count         常量池条目数 + 1
 10     *    constant_pool[...]          条目长度不固定，靠 tag 自描述
  *     2    access_flags                位掩码，public/final/interface/abstract...
  *     2    this_class                  → CONSTANT_Class
  *     2    super_class                 → CONSTANT_Class（Object 为 0）
  *     2    interfaces_count            直接实现的接口个数
  *     *    interfaces[...]             每个 u2 → CONSTANT_Class
  *     2    fields_count                本类声明的字段数
  *     *    fields[...]                 field_info：标志 + name_index + descriptor_index + 属性
  *     2    methods_count               本类声明的方法数
  *     *    methods[...]                method_info：结构同 field_info，Code 属性在属性里
  *     2    attributes_count            类级属性个数
  *     *    attributes[...]             SourceFile / InnerClasses / BootstrapMethods / Signature...
 ──────────────────────────────────────────────────────────────
  长度不固定的只有三处：常量池、四个「计数 + 数组」、以及每张表里的属性
```

图解说明：

- 除常量池与属性外，其余字段**长度都是编译期固定的**，所以解析器可以按偏移顺序一路读下去。
- 「计数 + 数组」这个模式出现四次（interfaces / fields / methods / attributes），是 class 格式最主要的结构套路。
- 字段表与方法表**只包含本类声明的成员**，继承来的要靠 `super_class` 一层层往上找。

```mermaid
flowchart TD
    A["读取 class 文件字节流"] --> B{"magic == 0xCAFEBABE ?"}
    B -->|否| C["ClassFormatError<br/>Incompatible magic value"]
    B -->|是| D{"major_version <= 当前 JVM 支持的最高版本 ?"}
    D -->|否| E["UnsupportedClassVersionError"]
    D -->|是| F["解析 constant_pool_count<br/>与 constant_pool 条目"]
    F --> G["解析 access_flags / this_class / super_class / interfaces"]
    G --> H["解析 fields 表"]
    H --> I["解析 methods 表<br/>取出 Code 属性里的字节码"]
    I --> J["解析 attributes 表<br/>未知属性静默忽略"]
    J --> K["进入类加载：验证 → 准备 → 解析 → 初始化"]
    F -.->|"Long / Double 占两个槽位<br/>遍历必须跳过一个索引"| F
```

图解说明：

- 前两道关卡（魔数、版本）都是**格式门禁**，通过之后才轮到常量池与成员表的语义解析。
- 常量池遍历时最容易错的就是 `CONSTANT_Long` / `CONSTANT_Double` 占双槽——漏跳一个索引，后面全部错位。
- 属性表「未知属性静默忽略」这条规则，正是 Java 能在不破坏二进制兼容的前提下持续演进的根本原因。

## 三、逐字段详解

### 1. MagicNumber（魔数）

MagicNumber 是用来标志 class 文件的，位于每一个 Java class 文件的最前面 4 个字节，值固定为 `0xCAFEBABE`。注意这个是十六进制数值，并非字符串，其对应的二进制数是 `11001010 11111110 10111010 10111110B`，一共占 32 比特，即 4 字节。虚拟机加载 class 文件时会先检查这 4 字节，如果不是 `0xCAFEBABE`，则虚拟机拒绝加载该文件，这样就可以防止加载非 class 文件而造成虚拟机崩溃。

补充说明：

- `0xCAFEBABE` 这个值有历史渊源。Java 之父 James Gosling 提到，「CAFEBABE」是咖啡馆里的一首歌名（Peet's Coffee 的「Coffee, Baby」），同时也呼应 Java 的咖啡杯 logo。之所以不用更短的 `0xCAFE`（2 字节），是因为早期设计者希望魔数尽量长，以降低与其它文件格式冲突的概率。
- 魔数是「文件格式识别」的通用做法：PNG 是 `0x89504E47`（`%PNG`），ZIP 是 `0x504B0304`（`PK`），PDF 是 `%PDF`。操作系统通常按扩展名识别文件，而 JVM 按魔数识别，因此扩展名改成 `.txt` 也照样能被 `java` 命令加载（前提是内容合法）。
- 实际报错形态：如果用一个文本文件冒充 class 文件，`java` 会抛出 `java.lang.ClassFormatError: Incompatible magic value ... in class file ...`。看到这个错误，第一反应就应该是「文件不是 class 文件」或「文件被传输过程损坏」（如 FTP 文本模式传输、Git 换行符转换导致二进制被破坏）。

### 2. Version（版本号）

Version 字段由 2 个长度为 2 字节的字段组成，分别是 Major Version（主版本号）和 Minor Version（次版本号），代表当前 class 文件的主版本号和次版本号。

顺序上要注意：**次版本号在前，主版本号在后**。也就是说，偏移量 4~5 是 `minor_version`，偏移量 6~7 是 `major_version`。这个反直觉的排列顺序是 JDK 1.0 时代遗留的（当时只有 1.0.2 一个次版本），一直沿用至今。

随着 Java 技术的不断发展，Java class 会增加一些新的内容来支持 Java 语言的新特性。同时，不同的虚拟机支持的 Java class 文件的版本范围是不同的，所以在加载 class 文件之前可以先看看该 class 文件是否在当前虚拟机的支持范围之内，避免加载不支持的 class 文件。高版本的 JVM 可以加载低版本的 class，但反之就不行。

主版本号与 JDK 版本的对应关系（业界公认、长期稳定的部分）：

| 主版本号 | 对应 JDK |
| --- | --- |
| 45 | JDK 1.0.2 ~ 1.1 |
| 46 | JDK 1.2 |
| 47 | JDK 1.3 |
| 48 | JDK 1.4 |
| 49 | JDK 5 |
| 50 | JDK 6 |
| 51 | JDK 7 |
| 52 | JDK 8 |
| 53 | JDK 9 |
| 54 | JDK 10 |
| 55 | JDK 11 |
| 56 | JDK 12 |
| 57 | JDK 13 |
| 58 | JDK 14 |
| 59 | JDK 15 |
| 60 | JDK 16 |
| 61 | JDK 17 |
| 65 | JDK 21 |

版本号不是随便取的：JVM 规范要求 class 文件版本号必须**等于或小于**虚拟机所支持的最高版本，否则拒绝加载。典型的报错是：

```text
java.lang.UnsupportedClassVersionError: Demo has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 52.0
```

这条报错的含义是：class 文件是 JDK 17（61.0）编译的，而当前运行环境只支持到 JDK 8（52.0）。解决方案是升级运行环境的 JDK，或者用 `-source`/`-target`（或 `--release`）把源码编译目标降级。

需要注意：所谓「高版本 JVM 能加载低版本 class」也不是无条件成立的。新版 JVM 可能已经移除了某些旧特性（例如 JDK 9 移除了 `invokespecial` 对接口方法的旧语义、JDK 11 移除了 CORBA、JDK 17 强封装了 JDK 内部 API），这些会导致旧 class 文件在新 JVM 上运行时报 `NoSuchMethodError`、`IllegalAccessError` 等错误。所以「能加载」不等于「能正确运行」。

另外，从 JDK 9 开始，`javac` 推荐使用 `--release <N>` 代替 `-source`/`-target`。`--release` 会同时约束「语法级别」和「可用的 API 集合」，能避免「用 JDK 17 编译却调用了 JDK 8 没有的 API」这类隐患。

### 3. 常量池（Constant Pool）

常量池信息从 class 文件的第 9 字节开始（偏移量 8，即魔数 4 字节 + 次版本 2 字节 + 主版本 2 字节之后）。

首先是 2 字节的长度字段 `constant_pool_count`，表明常量池包含了多少个常量。

接下来的二进制信息描述 `[constant_pool_count-1]` 个常量，常量池里放的是**字面常量**和**符号引用**。

字面常量主要包含文本串以及被声明为 `final` 的常量。符号引用包含类和接口的全局限定名、字段和名称和描述符、方法的名称和描述符，因为 Java 语言在编译的时候没有连接这一步，所有的引用都是运行时动态加载的，所以就需要把这些引用的信息保存在 class 文件里面。

字面常量根据具体的类型分成字符串、整型、长整型、浮点型、双精度浮点型这几种基本类型。

符号引用保存的是引用的全局限定名，所以保存的是字符串。

#### 3.1 常量池的 tag 类型

每个常量池条目都是一个 `cp_info` 结构，格式统一为：

```text
cp_info {
    u1 tag;      // 指明常量类型
    u1 info[];   // 随 tag 变化的具体内容
}
```

《JVM 规范》定义的常量 tag（以 Java SE 8 为例，后续版本有新增，如 JDK 7 引入了 `CONSTANT_MethodHandle`/`MethodType`/`InvokeDynamic`）：

| tag | 名称 | 内容 | 引入时间 |
| --- | --- | --- | --- |
| 1 | CONSTANT_Utf8 | u2 length + u1 bytes[] | JDK 1.0 |
| 3 | CONSTANT_Integer | u4 value | JDK 1.0 |
| 4 | CONSTANT_Float | u4 value | JDK 1.0 |
| 5 | CONSTANT_Long | u8 value | JDK 1.0 |
| 6 | CONSTANT_Double | u8 value | JDK 1.0 |
| 7 | CONSTANT_Class | u2 name_index | JDK 1.0 |
| 8 | CONSTANT_String | u2 string_index | JDK 1.0 |
| 9 | CONSTANT_Fieldref | u2 class_index + u2 name_and_type_index | JDK 1.0 |
| 10 | CONSTANT_Methodref | u2 class_index + u2 name_and_type_index | JDK 1.0 |
| 11 | CONSTANT_InterfaceMethodref | u2 class_index + u2 name_and_type_index | JDK 1.0 |
| 12 | CONSTANT_NameAndType | u2 name_index + u2 descriptor_index | JDK 1.0 |
| 15 | CONSTANT_MethodHandle | u1 reference_kind + u2 reference_index | JDK 7 |
| 16 | CONSTANT_MethodType | u2 descriptor_index | JDK 7 |
| 17 | CONSTANT_Dynamic | u2 bootstrap_method_attr_index + u2 name_and_type_index | JDK 11 |
| 18 | CONSTANT_InvokeDynamic | u2 bootstrap_method_attr_index + u2 name_and_type_index | JDK 7 |
| 19 | CONSTANT_Module | u2 name_index | JDK 9 |
| 20 | CONSTANT_Package | u2 name_index | JDK 9 |

需要特别强调的几点：

- **`CONSTANT_Long` 和 `CONSTANT_Double` 占两个常量池槽位。** 因为它们是 8 字节（u8），而其它常量最多 4 字节。为了保证索引能对齐到槽位，规范规定这两种常量占 2 个索引位，其后的索引要跳过 1 个。理解了这一点，才能理解为什么 `constant_pool_count` 与实际条目数不总是简单地差 1。这是排查「常量池索引错位」的经典坑。
- `CONSTANT_Utf8` 的长度是 u2，因此单个字符串最长 65535 字节（按字节计，不是按字符计）。所以 Java 的标识符、字符串字面量、`Signature` 属性长度都受此限制，标识符超长会编译报错 `identifier too long`，方法签名超长会报 `code too large` 一类的错误。
- 常量池的「引用链」结构：`CONSTANT_Methodref` → `CONSTANT_Class`（类名，指向 `CONSTANT_Utf8`）+ `CONSTANT_NameAndType`（方法名 + 描述符，两者都指向 `CONSTANT_Utf8`）。也就是说**方法引用本身不含任何内存地址**，只有名字和签名，这就是「符号引用」的字面含义。

```mermaid
flowchart LR
    M["#25 CONSTANT_Methodref<br/>tag=10"] --> C["#26 CONSTANT_Class<br/>tag=7"]
    M --> NT["#27 CONSTANT_NameAndType<br/>tag=12"]
    C --> U1["#28 CONSTANT_Utf8<br/>com/demo/Helper"]
    NT --> U2["#29 CONSTANT_Utf8<br/>doWork"]
    NT --> U3["#30 CONSTANT_Utf8<br/>()V"]
    U1 -.->|"解析阶段"| D1["类元数据地址"]
    U2 -.->|"解析阶段"| D2["方法表项 / vtable 槽位"]
    U3 -.->|"解析阶段"| D2
    M -.->|"符号引用 → 直接引用"| D2
```

图解说明：

- 整条链上**一个内存地址都没有**，全是名字与描述符——这就是「符号引用」与平台无关、可以写死在 class 文件里的原因。
- 真正的地址要到**解析阶段**才填上，而且解析是惰性的：第一次执行到该调用点才解析，结果会缓存进常量池条目。
- `CONSTANT_Utf8` 是这条链的叶子节点，所有名字最终都落在它身上，所以它也是常量池里数量最多的条目。

```text
常量池条目结构（每个条目都是 cp_info）

  ┌─────┬──────────────────────────────┐
  │ tag │ info[]（长度随 tag 变化）      │
  │ u1  │                              │
  └─────┴──────────────────────────────┘
   1  Utf8          u2 length + bytes[]
   3  Integer       u4
   4  Float         u4
   5  Long          u8   ← 占两个常量池槽位
   6  Double        u8   ← 占两个常量池槽位
   7  Class         u2 name_index
   8  String        u2 string_index
   9  Fieldref      u2 class_index + u2 name_and_type_index
  10  Methodref     u2 class_index + u2 name_and_type_index
  11  InterfaceMethodref  同上
  12  NameAndType   u2 name_index + u2 descriptor_index
  15  MethodHandle  u1 reference_kind + u2 reference_index
  16  MethodType    u2 descriptor_index
  17  Dynamic       u2 bootstrap_method_attr_index + u2 name_and_type_index
  18  InvokeDynamic 同上
  19  Module        u2 name_index
  20  Package       u2 name_index
```

图解说明：

- tag 是**自描述**的关键：解析器读到 1 字节 tag 才知道后面该读多长，因此常量池不能按固定步长遍历。
- `Long` 与 `Double` 占两个槽位，意味着 `constant_pool_count` 与「条目个数」之间还差一个由它们引入的偏移量。
- `15/16/17/18` 这几个 tag 是 Java 7 之后才有的（`Dynamic` 是 JDK 11），老版本 class 文件里不会出现——这也是版本号与 tag 合法性检查要放在一起做的原因。

#### 3.2 描述符（Descriptor）速查

符号引用里的字段描述符、方法描述符是另一套紧凑编码：

```text
// 字段描述符
B  byte      C  char      D  double    F  float
I  int       J  long      S  short     Z  boolean
V  void      L<类名>;  引用类型    [   数组（可多维）

// 示例
int                -> I
long               -> J
String             -> Ljava/lang/String;
int[]              -> [I
String[][]         -> [[Ljava/lang/String;
Object             -> Ljava/lang/Object;

// 方法描述符：参数描述符 + 返回值描述符
void foo(int, String)        -> (ILjava/lang/String;)V
int bar(long[], Object)      -> ([JLjava/lang/Object;)I
void main(String[])         -> ([Ljava/lang/String;)V
```

注意类名用 `/` 分隔而非 `.`，这是 JVM 内部表示（internal name）；`.` 只在 Java 源码和 `Class.forName` 的参数里使用。

#### 3.3 运行时常量池与字符串驻留

class 文件里的常量池是**静态**的，加载进 JVM 后会变成**运行时常量池（Runtime Constant Pool）**，位于方法区（HotSpot JDK 8 起为元空间 Metaspace）。

- `CONSTANT_Utf8` 在加载时被解析为 `java.lang.String` 实例并驻留（intern）。
- `CONSTANT_Integer`/`Float`/`Long`/`Double` 在加载时变成装箱对象缓存（`Integer.valueOf` 的 -128~127 缓存就源于此）。
- 符号引用在**解析阶段**被替换为直接引用；未解析的符号引用在运行时常量池里以「待解析」状态保存。

### 4. Access_flag（访问标志）

主要保存当前类的访问权限。

`access_flags` 是 u2，用**位掩码**表示，可以叠加。常用取值：

| 标志 | 值 | 含义 |
| --- | --- | --- |
| ACC_PUBLIC | 0x0001 | 声明为 public |
| ACC_FINAL | 0x0010 | 声明为 final，不允许有子类 |
| ACC_SUPER | 0x0020 | 调用 `invokespecial` 时使用新语义（现代 javac 总是设置） |
| ACC_INTERFACE | 0x0200 | 是接口，不是类 |
| ACC_ABSTRACT | 0x0400 | 抽象类，不能被实例化 |
| ACC_SYNTHETIC | 0x1000 | 编译器生成的，不是源码里写的 |
| ACC_ANNOTATION | 0x2000 | 是注解 |
| ACC_ENUM | 0x4000 | 是枚举 |
| ACC_MODULE | 0x8000 | 是模块描述文件（module-info.class，JDK 9+） |

因为是位掩码，判断某标志是否置位要用 `&`：

```java
// 读取 class 文件后判断是否为接口
boolean isInterface = (accessFlags & 0x0200) != 0;
```

常见组合：`public class` → `ACC_PUBLIC | ACC_SUPER`（0x0021）；`public interface` → `ACC_PUBLIC | ACC_INTERFACE | ACC_ABSTRACT`（0x0601）；`public abstract class` → `ACC_PUBLIC | ACC_SUPER | ACC_ABSTRACT`（0x0421）。

### 5. This_class

主要保存当前类的全局限定名在常量池里的索引。

`this_class` 是 u2，它的值是一个指向 `CONSTANT_Class` 常量的索引，而 `CONSTANT_Class` 内部又通过 `name_index` 指向一个 `CONSTANT_Utf8`，那里才是真正的类名（内部名，如 `com/demo/User`）。

```text
this_class (u2)  ──►  CONSTANT_Class(#7)  ──►  CONSTANT_Utf8(#8) = "com/demo/User"
```

「全局限定名」在这套格式里严格来说叫**全限定名（fully qualified name）**，即「包名 + 类名」，用 `/` 作分隔符。

### 6. Super_class

主要保存当前类的父类的全局限定名在常量池里的索引。

`super_class` 同样是 u2，指向一个 `CONSTANT_Class`。两点需要注意：

- 所有类的根 `java.lang.Object` 的 `super_class` 值为 **0**，表示没有父类。这就是常量池索引 0 被保留为「空」的原因之一。
- **接口的 `super_class` 也是 `java.lang.Object`**（不是 0）。这是历史设计：早期接口被视作一种特殊的类，JVM 允许对接口做 `super_class` 的存在性检查。
- `java.lang.Object` 的 `super_class` 是 0，只有它自己是这样。

### 7. Interfaces

主要保存当前类实现的接口列表，包含两部分内容：`interfaces_count` 和 `interfaces[interfaces_count]`。

- `interfaces_count` 指的是当前类实现的接口数目。
- `interfaces[]` 是包含 `interfaces_count` 个接口的全局限定名的索引的数组。

补充：`interfaces[]` 的每一项是 u2，指向 `CONSTANT_Class`。数组**只记录直接实现的接口**，不记录父类实现的接口，也不记录接口继承的父接口——继承关系要靠遍历 `super_class` 和每个接口自己的 `interfaces` 来还原。

对于接口类型，`interfaces[]` 记录的是**直接继承的父接口**（可多个）。

### 8. Fields

主要保存当前类的成员列表，包含两部分的内容：`fields_count` 和 `fields[fields_count]`。

- `fields_count` 是类变量和实例变量的字段和数量综合。
- `fields[]` 是包含字段详细信息的列表。

每个 `field_info` 的结构是：

```text
field_info {
    u2             access_flags;
    u2             name_index;
    u2             descriptor_index;
    u2             attributes_count;
    attribute_info attributes[attributes_count];
}
```

要点：

- `fields[]` 只包含**当前类自己声明**的字段，不包含从父类或接口继承来的字段。
- 字段表**不包含**方法内部的局部变量——局部变量在方法属性里的 `LocalVariableTable` 中记录。
- 字段的 `access_flags` 与类不同，用的是另一套掩码：`ACC_PUBLIC(0x0001)`、`ACC_PRIVATE(0x0002)`、`ACC_PROTECTED(0x0004)`、`ACC_STATIC(0x0008)`、`ACC_FINAL(0x0010)`、`ACC_VOLATILE(0x0040)`、`ACC_TRANSIENT(0x0080)`、`ACC_SYNTHETIC(0x1000)`、`ACC_ENUM(0x4000)`。
- 字段属性常见的有：`ConstantValue`（保存 `static final` 基本类型/字符串的编译期常量值）、`Synthetic`、`Deprecated`、`Signature`（泛型信息）、`RuntimeVisibleAnnotations`。
- 内部类会持有一个**合成字段** `this$0`，指向外部类实例；`ACC_SYNTHETIC` 标志会标记它，IDE 反编译时通常会隐藏。

### 9. Methods

主要保存当前类的方法列表，包含两部分内容：`methods_count` 和 `methods[methods_count]`。

- `methods_count` 是该类或者接口显式定义的方法的数量。
- `methods[]` 是包含方法信息的一个详细列表。

每个 `method_info` 结构与 `field_info` 相同：

```text
method_info {
    u2             access_flags;
    u2             name_index;
    u2             descriptor_index;
    u2             attributes_count;
    attribute_info attributes[attributes_count];
}
```

要点：

- `methods[]` 同样**只包含当前类声明的方法**，不含继承来的方法。
- 编译器会为每个类自动生成 `<init>`（实例构造器，对应源码的构造函数）和 `<clinit>`（类构造器，由静态变量初始化语句和静态代码块编译而来）。这两个方法名带尖括号，是「非法的 Java 标识符」，因此无法从 Java 源码中直接调用，只能由 JVM 内部在 `new` 和类初始化时调用。
- 构造器 `<init>` 的描述符返回值是 `V`，但 `invokespecial` 调用它时不会消费返回值。
- 方法属性最关键的是 `Code`，它保存**字节码指令序列**；此外还有 `Exceptions`（声明的受检异常）、`LineNumberTable`（字节码与源码行号映射，异常栈里显示行号就靠它）、`LocalVariableTable`（局部变量名与槽位映射，调试时看变量名靠它）、`StackMapTable`（类型验证帧，供验证器使用）、`MethodParameters`、`RuntimeVisibleAnnotations` 等。
- `abstract` 和 `native` 方法**没有 `Code` 属性**，因为它们没有方法体。

`Code` 属性内部还包含三个重要部分，直接影响栈深度的计算与验证：

```text
Code_attribute {
    u2 attribute_name_index;
    u4 attribute_length;
    u2 max_stack;        // 操作数栈最大深度
    u2 max_locals;       // 局部变量表最大槽位数
    u4 code_length;      // 字节码长度（u4，上限 65535 字节）
    u1 code[code_length];
    u2 exception_table_length;
    {   u2 start_pc; u2 end_pc; u2 handler_pc; u2 catch_type; } exception_table[exception_table_length];
    u2 attributes_count;
    attribute_info attributes[attributes_count];
}
```

### 10. Attributes

主要保存当前类 `attributes` 列表，包含两部分内容：`attributes_count` 和 `attributes[attributes_count]`。

属性表是 class 文件格式中**扩展性最强**的部分：规范定义了若干标准属性，但允许实现自定义属性，未被识别的属性会被**静默忽略**。这正是 Java 语言能不断演进而不破坏二进制兼容性的关键。

每个属性的通用结构：

```text
attribute_info {
    u2 attribute_name_index;   // 指向 CONSTANT_Utf8，属性名
    u4 attribute_length;       // 后续内容字节数
    u1 info[attribute_length]; // 随属性名变化
}
```

class 级常见属性：

| 属性名 | 作用 |
| --- | --- |
| `SourceFile` | 源文件名，用于异常栈显示文件名 |
| `InnerClasses` | 内部类与外部类的关系表 |
| `EnclosingMethod` | 匿名类/局部类所在的外部方法 |
| `Signature` | 类/字段/方法的泛型签名（擦除前的信息） |
| `SourceDebugExtension` | 扩展调试信息（SMAP 等） |
| `BootstrapMethods` | `invokedynamic` 的引导方法表（JDK 7+） |
| `RuntimeVisibleAnnotations` | 运行时可见注解（`@Retention(RUNTIME)`） |
| `RuntimeInvisibleAnnotations` | 运行时不可见注解 |
| `RuntimeVisibleTypeAnnotations` | 类型注解（JDK 8+） |
| `Deprecated` | 已废弃标记 |
| `Synthetic` | 编译器生成 |
| `Module` / `ModulePackages` / `ModuleMainClass` | module-info.class 的模块描述（JDK 9+） |

```mermaid
mindmap
  root((属性表 attributes))
    类级
      SourceFile 源文件名
      InnerClasses 内部类关系
      EnclosingMethod 匿名类所在方法
      BootstrapMethods invokedynamic 引导方法
      Signature 泛型签名
      RuntimeVisibleAnnotations 注解
      Module / ModulePackages 模块描述
    字段级
      ConstantValue 编译期常量值
      Signature 泛型签名
      Synthetic 编译器生成
      Deprecated 废弃标记
    方法级
      Code 字节码 + max_stack / max_locals
      Exceptions 声明的受检异常
      LineNumberTable 字节码与源码行号映射
      LocalVariableTable 局部变量名与槽位
      StackMapTable 类型验证帧
      MethodParameters 参数名
    扩展性
      未识别属性静默忽略
      二进制向后兼容的关键
```

图解说明：

- 属性表是 class 格式中**扩展性最强的部分**：规范定义标准属性，但实现可以自定义，未识别的属性会被静默忽略。
- 调试体验几乎全靠属性：`LineNumberTable` 决定异常栈能不能打印行号，`LocalVariableTable` 决定调试器能不能看到变量名。
- `Code` 属性只挂在方法上，`abstract` / `native` 方法没有它——因为它们根本没有方法体。

## 四、典型示例：手工解析一个 class 文件

### 4.1 准备

先写一个最小的类，编译后用 `javap` 与十六进制对照：

```java
// Demo.java
public class Demo {
    public static final int MAX = 100;
    private String name;

    public Demo(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public static void main(String[] args) {
        System.out.println("hello, class file");
    }
}
```

```bash
javac Demo.java
```

### 4.2 查看十六进制

```bash
# Linux / macOS
xxd Demo.class | head -20
# Windows（Git Bash 下可用 od；PowerShell 用 Format-Hex）
od -A d -t x1z -v Demo.class | head -20
```

输出（示意，实际字节会因 JDK 版本而略有差异）：

```text
0000000 ca fe ba be 00 00 00 34 00 1a 0a 00 05 00 11 09
0000016 00 12 00 13 08 00 14 0a 00 15 00 16 07 00 17 07
0000032 00 18 01 00 03 4d 41 58 01 00 01 49 01 00 0d 43
...
```

逐段解读：

- `ca fe ba be`：魔数 `0xCAFEBABE`。
- `00 00`：次版本号 `minor_version = 0`。
- `00 34`：主版本号 `0x34 = 52`，即 JDK 8 编译。
- `00 1a`：常量池计数 `0x1a = 26`，实际条目 25 个。
- 之后的 `0a 00 05 00 11`：tag `0x0a` = 10 = `CONSTANT_Methodref`，`class_index = 5`，`name_and_type_index = 0x0011 = 17`。

### 4.3 用 javap 反汇编

```bash
javap -v Demo.class
```

`-v`（verbose）会打印魔数、版本、常量池全表、访问标志、字段、方法字节码、行号表等。典型输出节选：

```text
Classfile /path/to/Demo.class
  Last modified 2026-01-01; size 729 bytes
  MD5 checksum 0a1b2c3d4e5f60718293a4b5c6d7e8f9
  Compiled from "Demo.java"
  major version: 52
  minor version: 0
  flags: (0x0021) ACC_PUBLIC, ACC_SUPER
  this_class: #15                         // Demo
  super_class: #16                        // java/lang/Object
  interfaces: 0, fields: 2, methods: 4, attributes: 1

Constant pool:
   #1 = Methodref          #5.#17         // java/lang/Object."<init>":()V
   #2 = Fieldref           #18.#19        // Demo.name:Ljava/lang/String;
   #3 = String             #20            // hello, class file
   #4 = Fieldref           #21.#22        // java/lang/System.out:Ljava/io/PrintStream;
   #5 = Class              #23            // java/lang/Object
   #6 = Class              #24            // Demo
   #7 = Utf8               name
   #8 = Utf8               Ljava/lang/String;
   #9 = Utf8               <init>
  #10 = Utf8               ()V
  #11 = Utf8               Code
  #12 = Utf8               LineNumberTable
  #13 = Utf8               SourceFile
  #14 = Utf8               Demo.java
  #15 = Class              #24            // Demo
  #16 = Class              #23            // java/lang/Object
  ...
  #26 = Utf8               ConstantValue
```

读法说明：

- `#1 = Methodref #5.#17` 表示一个方法符号引用，指向「类 #5 + 名称与类型 #17」。
- `flags: (0x0021) ACC_PUBLIC, ACC_SUPER` 与前面第 4 节讲的位掩码完全对应。
- `this_class: #15`、`super_class: #16` 就是 u2 索引。

看 `main` 的字节码：

```text
  public static void main(java.lang.String[]);
    descriptor: ([Ljava/lang/String;)V
    flags: (0x0009) ACC_PUBLIC, ACC_STATIC
    Code:
      stack=2, locals=1, args_size=1
         0: getstatic     #4                  // Field java/lang/System.out:Ljava/io/PrintStream;
         3: ldc           #3                  // String hello, class file
         5: invokevirtual #25                 // Method java/io/PrintStream.println:(Ljava/lang/String;)V
         8: return
      LineNumberTable:
        line 14: 0
        line 15: 8
```

- `stack=2` 即 `max_stack`，`locals=1` 即 `max_locals`（`main` 是静态方法，`args` 占 1 个槽）。
- `getstatic #4` 把 `System.out` 压栈，`ldc #3` 把字符串常量压栈，`invokevirtual #25` 调用 `println`，`return` 返回。
- `LineNumberTable` 把偏移 0 映射到源码第 14 行——这就是异常栈能打印行号的原因；如果用 `-g:none` 编译，这一表会被去掉。

### 4.4 其它常用命令

```bash
# 只看结构概要（常量池不展开）
javap -p Demo.class

# 显示所有成员（含 private）
javap -p -c Demo.class

# 常量池 + 字节码 + 行号
javap -c -l -constants Demo.class

# 校验 class 文件合法性（JDK 自带的 class 文件格式检查器）
java com.sun.tools.classfile.Main Demo.class
```

> 说明：`com.sun.tools.classfile` 属于 JDK 内部 API（JDK 9+ 位于 `jdk.jdeps` 模块），跨版本可用性不稳定，生产代码不要依赖，排查问题时再用；具体的可用性以具体 JDK 版本为准。

## 五、常见问题与注意事项

1. **class 文件损坏 / `ClassFormatError`**
   - 症状：`java.lang.ClassFormatError: Incompatible magic value ...`、或 `Truncated class file`。
   - 排查：确认文件不是被文本模式传输破坏（FTP ASCII 模式、Git 的 `core.autocrlf` 把 `\n` 转成 `\r\n` 都会破坏二进制）。`.gitattributes` 里对 `*.class` 显式声明 `binary` 可避免。

2. **`UnsupportedClassVersionError`**
   - 症状：`class file version 61.0, this version ... up to 52.0`。
   - 排查：编译 JDK 比运行 JDK 新。用 `--release` 或 `-target` 降级，或升级运行环境。
   - 附带陷阱：Maven/Gradle 里 `maven.compiler.source/target` 与 `maven.compiler.release` 语义不同，后者更严格。

3. **`NoSuchMethodError` / `NoClassDefFoundError`**
   - 症状：class 文件能加载（版本没问题），但运行时报找不到方法/类。
   - 排查：符号引用在解析阶段找不到目标。典型原因是依赖版本冲突（同一类多份、fat-jar 里旧版本覆盖新版本）。用 `javap` 对比两个 jar 中同名类的描述符是否一致。

4. **方法体过大：`code too large`**
   - `Code` 属性的 `code_length` 是 u4，但 JVM 规范限制单个方法字节码**不得超过 65535 字节**。超长方法（常见于大型 switch、大量内联、生成代码）编译会失败，需要拆分方法。

5. **常量池过大：Too many constants**
   - 每个 class 文件的常量池索引是 u2，条目数上限 65535。极端场景（如超大枚举、超大生成类）会报 `too many constants`，需要拆分。

6. **`Long`/`Double` 常量占双槽**
   - 写字节码生成/解析工具时，遍历常量池要按 tag 跳过两个索引，否则后续全部错位。

7. **混淆与反混淆**
   - 混淆工具（ProGuard、R8）会改写类名、方法名、字段名，但**不能改动** JVM 规范保留的方法名（`<init>`、`<clinit>`）和保留字。反射调用被混淆的方法会失败，需要保留映射表（mapping）。

8. **「class 文件只是规范的一个实现」**
   - class 文件格式是**规范**层面的，与实现无关。HotSpot、OpenJ9、JRockit 都能解析同一份 class 文件；但各实现的内存布局（对象头大小、堆结构）完全不同，所以不要把「class 文件格式」与「运行时内存布局」混为一谈。

9. **不要把 `SourceFile` 属性当安全边界**
   - class 文件可以被任意修改，校验和、签名只防传输损坏不防恶意篡改。加载不可信 class 文件要靠 `SecurityManager`/模块边界/`ClassLoader` 隔离，而不是靠 class 文件本身的检查。

## 六、小结

class 文件的格式可以概括为「**一次魔数校验 + 一个版本门禁 + 一个常量池 + 四个索引/标志 + 三张成员表 + 一张可扩展的属性表**」：

- **魔数** 4 字节 `0xCAFEBABE`，做文件格式识别，防止 JVM 加载非 class 文件。
- **版本号** 由次版本 + 主版本两个 u2 组成，决定了「高版本 JVM 可加载低版本 class，反之不行」。
- **常量池**从偏移 8 开始，是「字面量 + 符号引用」的仓库，条目长度不固定，靠 tag 自描述；`Long`/`Double` 占两个槽位；它的存在是因为 Java 编译期不做链接，引用要留到运行时解析。
- **访问标志、类索引、父类索引、接口表** 描述类的身份与继承关系，全部以常量池索引的形式存在。
- **字段表、方法表** 只包含本类声明的成员，每个成员带自己的访问标志与属性表。
- **属性表** 是扩展性的来源，`Code`、`LineNumberTable`、`LocalVariableTable`、`Signature`、`Annotations` 等关键信息都挂在属性上；未知属性被忽略，从而保证二进制向后兼容。

掌握这套格式后，`javap -v` 的输出就不再是天书，类加载各阶段（验证、准备、解析）做什么、字节码工具（ASM、ByteBuddy）如何改写类、以及各种 `ClassFormatError`/`UnsupportedClassVersionError` 的成因，都能从这份结构图里直接推导出来。

## 相关笔记

- [gc 参数设置](gc-parameters.md)
- [jvm内存划分](jvm-memory-layout.md)
- [jvm参数设置](jvm-parameters.md)
- [jvm类运行机制](jvm-class-loading.md)
- [jvm虚拟机20-内存区域详解(eden space、survivor space、old gen、code cache和perm gen)](jvm-memory-regions-detail.md)
