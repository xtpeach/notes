---
title: JVM类运行机制
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# JVM类运行机制

JVM类运行机制

> **一句话**：`java` 命令先把 JVM 这个 C++ 程序拉起来，JVM 再用「双亲委派」的类加载器体系把 `.class` 字节码读进内存，经过加载、验证、准备、解析、初始化五个阶段，类才真正可用。

## 一、原笔记要点

原文记录了从 `HelloWorld.class` 出发的一条链路：

> HelloWorld.class
>
> windows系统下java.exe调用底层的jvm.dll文件创建Java虚拟机（C或C++实现）
>
> 创建一个引导类加载器实例（C++实现）
>
> 加载 -> 验证 -> 准备 -> 解析 -> 初始化
>
> ·加载：在硬盘上查找并通过IO读入字节码文件，使用到类时才会加载，例如调用类的main()方法，new对象等等，在加载阶段会在内存中生成一个代表这个类的java.lang.Class对象，作为方法区这个类的各种数据的访问入口。
>
> ·验证：校验字节码文件的正确性。
>
> ·准备：给类的静态变量分配内存，并赋予默认值。
>
> ·解析：将符号引用替换为直接引用，该阶段会把一些静态方法（符号引用，比如main()方法）替换为指向数据所在内存的指针或句柄（直接引用），这是所谓的静态链接过程（类加载期间完成），动态链接是在程序运行期间完成的将符号引用替换为直接引用。
>
> ·初始化：对类的静态变量初始化为指定的值，执行静态代码块。
>
> 引导类加载器
>
> 扩展类加载器

下面把这条链路完整展开：从 `java` 命令启动，到 JVM 进程创建，到类加载器体系，再到类加载五个阶段，最后到类的生命周期与卸载。

## 二、从 `java HelloWorld` 到 JVM 进程

### 2.1 启动链路（Windows）

```text
命令行：java HelloWorld
   │
   ▼
java.exe（启动器，C/C++ 实现）
   │  解析命令行参数（-Xmx、-classpath、-jar 等）
   │  定位 JRE/JDK 目录
   ▼
jvm.dll（Windows 上的 JVM 动态库，C++ 实现）
   │  JNI_CreateJavaVM() 入口
   │  创建 JVM 实例
   ▼
JVM 初始化
   │  1. 初始化运行时数据区（堆、方法区/元空间、线程栈）
   │  2. 初始化 GC（创建 GC 线程、分代结构）
   │  3. 初始化 JIT 编译器线程
   │  4. 加载核心类（java.lang.Object 等）
   │  5. 创建【引导类加载器 Bootstrap ClassLoader】实例（C++ 实现）
   │  6. 创建扩展类加载器、应用程序类加载器（Java 实现）
   ▼
查找并加载主类 HelloWorld
   │
   ▼
执行 HelloWorld.main()
```

关键点：

- **`java.exe` 不是 JVM**。它只是一个**启动器（launcher）**，负责解析参数、定位 JVM、加载 `jvm.dll` 并调用 `JNI_CreateJavaVM`。真正的虚拟机在 `jvm.dll` 里。
- **JVM 本身是 C/C++ 实现的**。`java.lang.Object`、`java.lang.Class` 等核心类是 Java 写的，但它们要靠 C++ 写的 HotSpot 引擎才能跑。JVM 的 GC、JIT、内存管理全在 C++ 层。
- **引导类加载器（Bootstrap ClassLoader）是 C++ 实现的**，不在 Java 的类加载器继承体系里（它在 Java 里的引用是 `null`）。这是后面 `getClassLoader()` 返回 `null` 的原因。
- 其它平台对应关系：Linux 是 `libjvm.so`，macOS 是 `libjli.dylib`/`libjvm.dylib`。

### 2.2 启动参数与 `-Xshare`

```bash
# 打印启动过程（JDK 8：-XX:+TraceClassLoading；JDK 9+：-Xlog:class+load=info）
java -XX:+TraceClassLoading HelloWorld
java -Xlog:class+load=info HelloWorld

# 打印类加载器层级
java -verbose:class HelloWorld
```

启动阶段加载的核心类包括 `java.lang.Object`、`java.lang.String`、`java.lang.Class`、`java.lang.ClassLoader`、`java.lang.System`、`java.lang.Thread` 等。它们由**引导类加载器**从 `rt.jar`（JDK 8）或 `java.base` 模块（JDK 9+）加载。

## 三、类加载器体系

### 3.1 层级结构

```text
                    ┌──────────────────────────────┐
                    │  引导类加载器 Bootstrap       │  C++ 实现，parent = null
                    │  加载 $JAVA_HOME/lib/*.jar   │  rt.jar（JDK 8）/ java.base（JDK 9+）
                    └──────────────┬───────────────┘
                                   │ parent
                    ┌──────────────▼───────────────┐
                    │  扩展类加载器 Extension       │  Java 实现
                    │  加载 $JAVA_HOME/lib/ext/*   │  JDK 9+ 改名为 Platform ClassLoader
                    └──────────────┬───────────────┘
                                   │ parent
                    ┌──────────────▼───────────────┐
                    │  应用程序类加载器 Application │  Java 实现，默认 parent = Ext
                    │  加载 -classpath / -cp 下的类 │
                    └──────────────┬───────────────┘
                                   │ parent
                    ┌──────────────▼───────────────┐
                    │  自定义类加载器 Custom        │  继承 ClassLoader
                    │  网络、加密类、OSGi、热部署   │
                    └──────────────────────────────┘
```

**各层的具体职责**：

| 加载器 | 实现 | 加载范围 | Java 层引用 |
| --- | --- | --- | --- |
| 引导类加载器（Bootstrap） | **C++** | `$JAVA_HOME/lib/` 下的核心类（`rt.jar`、`resources.jar`、`charsets.jar` 等） | **`null`** |
| 扩展类加载器（Extension） | Java（`sun.misc.Launcher$ExtClassLoader`，JDK 9+ `jdk.internal.loader.ClassLoaders$PlatformClassLoader`） | `$JAVA_HOME/lib/ext/` 下的 jar | `ClassLoader.getSystemClassLoader().getParent()` |
| 应用程序类加载器（Application / System） | Java（`sun.misc.Launcher$AppClassLoader`，JDK 9+ `ClassLoaders$AppClassLoader`） | `-classpath` / `-cp` / `CLASSPATH` 指定的路径 | `ClassLoader.getSystemClassLoader()` |
| 自定义类加载器 | Java（继承 `ClassLoader`） | 由 `findClass` 决定 | 自己控制 |

注意：

- **引导类加载器不是 `ClassLoader` 的子类**，它由 C++ 实现，所以 `Object.class.getClassLoader()` 返回 `null`（表示「由引导类加载器加载」，不是「没有加载器」）。
- **JDK 9 移除了 `rt.jar`**，核心类改为从 `lib/modules` 的模块镜像加载；扩展类加载器改名为**平台类加载器（Platform ClassLoader）**，负责加载平台模块（不再局限于 `lib/ext`）。
- 加载器的类名在不同 JDK 版本中不同（`sun.misc.Launcher` vs `jdk.internal.loader.ClassLoaders`），**涉及内部类名时以具体版本为准**，业务代码不要直接引用。

### 3.2 双亲委派模型（Parent Delegation Model）

**核心规则**：一个类加载器在尝试自己加载类之前，先把请求**委派给父加载器**；父加载器加载失败（在自己的搜索范围内找不到），才由自己加载。

```text
ClassLoader.loadClass("com.demo.User")
   │
   ├─ 1. 检查已加载缓存（findLoadedClass）
   │      已加载 → 直接返回（保证唯一性）
   │
   ├─ 2. 委派给父加载器 parent.loadClass(name)
   │      └─ 父加载器重复同样过程，直到 Bootstrap
   │      Bootstrap 找不到 → 抛 ClassNotFoundException
   │
   ├─ 3. 父加载失败 → 自己尝试加载 findClass(name)
   │      找到 → defineClass 生成 Class 对象
   │      找不到 → 抛 ClassNotFoundException
   │
   └─ 4. 解析阶段 resolveClass（可选）
```

```mermaid
sequenceDiagram
    participant C as 自定义加载器 Custom
    participant A as 应用程序加载器 App
    participant E as 扩展/平台加载器 Ext
    participant B as 引导加载器 Bootstrap
    Note over C,B: 加载 com.demo.User
    C->>A: loadClass(name) 委派给 parent
    A->>E: loadClass(name) 委派给 parent
    E->>B: loadClass(name) 委派给 parent
    B-->>E: 找不到，抛 ClassNotFoundException
    E-->>A: 自己 findClass，也找不到
    A-->>C: 自己 findClass，找不到
    C->>C: findClass → defineClass 生成 Class 对象
    C-->>C: 返回 Class
```

图解说明：

- 请求是**自下而上**逐层委派（Custom → App → Ext → Bootstrap），真正的加载却是**自上而下**逐层兜底。
- 只有当所有父加载器都失败时，最底层那个加载器才会自己动手 `findClass` + `defineClass`。
- 正是这个「先问父亲」的动作，保证了 `java.lang.Object` 这类核心类永远只有一个实现。

```mermaid
flowchart TD
    A["loadClass(name)"] --> B{"findLoadedClass<br/>已加载过?"}
    B -->|是| C[直接返回缓存的 Class]
    B -->|否| D{"parent != null ?"}
    D -->|是| E["parent.loadClass(name)"]
    D -->|否| F["findBootstrapClassOrNull(name)"]
    E --> G{"父加载器返回了 Class ?"}
    F --> G
    G -->|是| C
    G -->|否| H["自己 findClass(name)"]
    H --> I{"找得到?"}
    I -->|是| J["defineClass 生成 Class 对象"]
    I -->|否| K["抛 ClassNotFoundException"]
    J --> C
```

图解说明：

- 整条链路上有**两道缓存**：第一道是 `findLoadedClass`（避免重复加载），第二道是解析结果缓存（常量池条目被改写为直接引用）。
- 父加载器抛出的 `ClassNotFoundException` 会被**吞掉**，不是失败终止，而是「让位」信号。
- `parent == null` 并不代表没有父加载器，而是代表「父加载器是 Bootstrap」——这是 `Object.class.getClassLoader()` 返回 `null` 的原因。

`ClassLoader.loadClass` 的源码骨架（JDK 8 风格，逻辑在后续版本基本一致）：

```java
protected Class<?> loadClass(String name, boolean resolve) throws ClassNotFoundException {
    synchronized (getClassLoadingLock(name)) {
        // 1. 先查已加载缓存
        Class<?> c = findLoadedClass(name);
        if (c == null) {
            try {
                // 2. 委派给父加载器
                if (parent != null) {
                    c = parent.loadClass(name, false);
                } else {
                    // parent 为 null 表示父加载器是 Bootstrap
                    c = findBootstrapClassOrNull(name);
                }
            } catch (ClassNotFoundException e) {
                // 父加载器找不到，吞掉异常，尝试自己加载
            }
            if (c == null) {
                // 3. 自己加载（模板方法，子类覆盖 findClass）
                c = findClass(name);
            }
        }
        if (resolve) {
            resolveClass(c);
        }
        return c;
    }
}
```

**为什么需要双亲委派**：

1. **保证类的唯一性（同一个全限定名只有一个 Class 对象）**。否则同一个 `java.lang.Object` 被应用类加载器和自定义加载器各加载一次，JVM 里就有两个 `Object` 类，类型判断全乱（`instanceof` 失效、`ClassCastException` 莫名出现）。
2. **保护核心类库不被篡改**。自定义的 `java.lang.String` 永远不会被应用类加载器加载（因为 Bootstrap 先加载了 `rt.jar` 里的那个）。写一个同名 `java.lang.String` 放到 classpath，`java` 命令会直接报 `Prohibited package name: java.lang`。
3. **避免重复加载**，节省内存。

**双亲委派的「破坏」场景**（需要理解，因为它们是框架的基石）：

| 场景 | 原因 | 代表 |
| --- | --- | --- |
| **SPI（Service Provider Interface）** | 接口在核心库（Bootstrap 加载），实现在应用 classpath（AppClassLoader 加载）。Bootstrap 加载器看不到实现类。 | JDBC `DriverManager`、`javax.xml.parsers`、`JCE` |
| **线程上下文类加载器（TCCL）** | 解决 SPI 问题：让核心库通过 `Thread.currentThread().getContextClassLoader()` 拿到 AppClassLoader 去加载实现。 | JDBC、JNDI、JAXP |
| **OSGi / 模块化** | 每个 bundle 有自己的类加载器，查找顺序是「bundle 自己 → 依赖的 bundle → 父加载器」，是网状而非树状。 | OSGi、Equinox |
| **热部署 / 代码隔离** | 同一个类被不同 ClassLoader 加载，得到不同的 Class 对象，实现版本隔离。 | Tomcat（每个 webapp 一个 WebAppClassLoader）、Spring Boot DevTools、JRebel |
| **自定义加载器** | 覆盖 `loadClass` 改为「先自己找，找不到再委派」。 | `URLClassLoader` 的某些变体、热加载框架 |

Tomcat 的类加载器结构是典型的「破坏双亲委派」：

```text
Bootstrap
   └── System（AppClassLoader）
          └── Common（Tomcat 公共类）
                 └── WebAppClassLoader（每个 webapp 一个）
                        ├── 先查 WEB-INF/classes、WEB-INF/lib
                        └── 再委派给父加载器（顺序与标准相反）
```

这样不同 webapp 里的同名类互不干扰，同时防止 webapp 里的类覆盖 Tomcat 自身的类。

### 3.3 类的唯一性判据

**JVM 判断两个类是否「相同」，不看类名，只看「类全限定名 + 加载它的类加载器实例」**：

```java
// 两个不同的类加载器加载同一个 class 文件
ClassLoader cl1 = new URLClassLoader(new URL[]{url});
ClassLoader cl2 = new URLClassLoader(new URL[]{url});

Class<?> c1 = cl1.loadClass("com.demo.User");
Class<?> c2 = cl2.loadClass("com.demo.User");

System.out.println(c1 == c2);                    // false！不同 Class 对象
System.out.println(c1.getName().equals(c2.getName()));  // true，名字一样

Object o = c2.getDeclaredConstructor().newInstance();
System.out.println(c1.isInstance(o));            // false！类型不兼容
// (User) o  → ClassCastException
```

这是实现**类隔离**、**热部署**、**沙箱**的基础，也是排查「`ClassCastException: com.demo.User cannot be cast to com.demo.User`」这类诡异错误的钥匙（类名一样但加载器不同）。

### 3.4 常用 API

```java
// 获取某个类的类加载器
ClassLoader cl = User.class.getClassLoader();   // AppClassLoader
ClassLoader bootstrap = Object.class.getClassLoader();  // null（Bootstrap）

// 获取系统类加载器
ClassLoader sys = ClassLoader.getSystemClassLoader();

// 获取线程上下文类加载器
ClassLoader tccl = Thread.currentThread().getContextClassLoader();

// 获取某个类加载器加载的类（JDK 9+）
cl.getDefinedPackage("com.demo");

// 打印类加载器层级
static void printHierarchy(ClassLoader cl) {
    for (ClassLoader c = cl; c != null; c = c.getParent()) {
        System.out.println(c.getClass().getName() + " -> " + c);
    }
    System.out.println("Bootstrap ClassLoader (null)");
}
```

典型输出：

```text
sun.misc.Launcher$AppClassLoader -> sun.misc.Launcher$AppClassLoader@2a139a55
sun.misc.Launcher$ExtClassLoader -> sun.misc.Launcher$ExtClassLoader@4554617c
Bootstrap ClassLoader (null)
```

## 四、类加载的五个阶段

JVM 规范把类的生命周期分为：**加载（Loading）→ 验证（Verification）→ 准备（Preparation）→ 解析（Resolution）→ 初始化（Initialization）→ 使用（Using）→ 卸载（Unloading）**。前五个阶段中的**加载、验证、准备、初始化**顺序是确定的（解析可以与初始化交错），统称「类加载过程」。

```text
  加载        验证        准备        解析        初始化
Loading → Verification → Preparation → Resolution → Initialization
   │         │           │            │             │
 读入字节码   校验格式与   分配静态变量   符号引用 →    执行 <clinit>
 生成 Class  语义        赋零值        直接引用      静态变量赋值
 对象                                               + 静态代码块
   └─────────────── 非强制开始，可延迟 ──────────────┘
```

```mermaid
flowchart LR
    A["加载 Loading<br/>读字节码 → 方法区数据结构<br/>生成 java.lang.Class 对象"] --> B["验证 Verification<br/>文件格式 / 元数据 / 字节码 / 符号引用"]
    B --> C["准备 Preparation<br/>static 变量分配内存 + 赋零值"]
    C --> D["解析 Resolution<br/>符号引用 → 直接引用"]
    D --> E["初始化 Initialization<br/>执行 &lt;clinit&gt;()"]
    E --> F["使用 Using<br/>new / 调用 / 反射"]
    F --> G["卸载 Unloading<br/>实例 + Class + ClassLoader 全不可达"]
    C -.->|"可与初始化交错<br/>用到时才解析"| D
    D -.->|"静态链接在类加载期<br/>动态链接在运行期"| E
```

图解说明：

- 实线是**确定的先后顺序**，虚线表示解析阶段可以推迟到初始化之后（HotSpot 采用「用到才解析」）。
- 前三个阶段（加载、验证、准备）**都不执行任何 Java 代码**，只有初始化阶段才真正跑 `<clinit>`。
- 「准备赋零值、初始化赋真值」这条分界线，是 `static final` 编译期常量与普通静态变量行为差异的根源。

### 4.1 加载（Loading）

原笔记：「在硬盘上查找并通过 IO 读入字节码文件，使用到类时才会加载，例如调用类的 main() 方法，new 对象等等，在加载阶段会在内存中生成一个代表这个类的 java.lang.Class 对象，作为方法区这个类的各种数据的访问入口。」

**加载阶段做的三件事**：

1. **通过类的全限定名获取定义此类的二进制字节流**。
   - 来源不限于本地文件：可以是 jar/zip、**网络**（Applet）、**运行时动态生成**（CGLIB/ASM/ByteBuddy 生成的代理类，字节码在内存里根本没有文件）、**加密文件**（自定义类加载器解密）、数据库、甚至其它语言编译的 class 文件。
2. **把字节流表示的静态存储结构转换为方法区的运行时数据结构**（类信息、字段表、方法表、运行时常量池）。
3. **在内存中生成一个代表这个类的 `java.lang.Class` 对象**，作为方法区中这个类的各种数据的**访问入口**。

关于 `Class` 对象：

- **它存储在堆中**（不是方法区），但它是访问方法区类元数据的「门」。
- 每个类**有且只有一个** `Class` 实例（由同一个类加载器加载时）。
- 获取方式：`User.class`、`obj.getClass()`、`Class.forName("com.demo.User")`、`ClassLoader.loadClass(name)`。
- `Class` 对象是反射的入口，`getDeclaredFields()`/`getDeclaredMethods()`/`getAnnotations()` 都要经过它。

**「使用时才加载」**——规范规定类加载的时机由 JVM 自行决定，HotSpot 采用**懒加载**：

```java
// 下面这行代码不会触发 Helper 的加载
System.out.println("start");
// 只有真正用到时才加载
Helper h = new Helper();   // 触发加载
```

验证一下：

```bash
java -verbose:class LazyLoadDemo 2>&1 | grep -i helper
```

只有当 `Helper` 被用到时，日志里才会出现 `[Loaded com.demo.Helper from ...]`。

**数组类特殊**：数组类本身不由类加载器加载，由 JVM 直接创建。但**数组的元素类型**会被加载：

```java
User[] arr = new User[10];   // 会加载 User，但 User[] 这个类由 JVM 自动生成
System.out.println(arr.getClass().getClassLoader());  // 与 User 的加载器相同
```

### 4.2 验证（Verification）

原笔记：「校验字节码文件的正确性。」

验证是连接阶段的第一步，目的是**确保 class 文件的字节流符合当前 JVM 的要求，不会危害虚拟机自身安全**。它是「Java 安全性」的第一道防线。

验证的四个方面（规范定义，HotSpot 实现大致对应）：

**（1）文件格式验证**

检查 class 文件自身的格式合法性，直接基于字节流：

- 魔数是否为 `0xCAFEBABE`；
- 主/次版本号是否在当前 JVM 支持范围内；
- 常量池里的 tag 是否合法、索引是否越界；
- 各表项数量、属性长度是否合理；
- `CONSTANT_Utf8` 的编码是否是合法 modified UTF-8。

失败抛出 **`ClassFormatError`** 或 **`UnsupportedClassVersionError`**。

**（2）元数据验证**

基于方法区中的数据结构，检查**语义**是否合法：

- 类是否有父类（除 `java.lang.Object` 外）；
- 父类是否为 `final`（final 类不能被继承）；
- 类是否继承了 final 方法；
- 抽象类/接口的实现是否完整；
- 是否覆盖了父类的 final 方法；
- 访问修饰符是否合法（`private`/`protected`/`public` 组合）。

失败抛出 **`IncompatibleClassChangeError`** 及其子类（如 `VerifyError`）。

**（3）字节码验证**

**最复杂的一步**，通过**数据流分析**检查方法体的字节码：

- 操作数栈的**类型是否始终匹配**：`iadd` 要求栈顶两个都是 int，不能是 String；
- **栈深度**不会超过 `max_stack`，**局部变量表**索引不超 `max_locals`；
- **跳转指令**的目标地址必须在方法体内且是合法指令边界；
- **控制流**不出现非法结构（不能跳到指令中间、不能进入 `try` 块中间）；
- **类型转换**合法（不能把 `int` 当 `Object` 用）；
- **方法调用**的参数个数与类型匹配；
- 不会访问无权访问的类/方法/字段。

失败抛出 **`VerifyError`**。

**StackMapTable 与类型检查**：为了避免昂贵的全量数据流分析，class 文件里带一个 `StackMapTable` 属性（记录每个跳转目标处的栈帧状态），验证器只需**做类型检查**而非完整推导。class 文件版本 50（JDK 6）及以上必须带，否则用旧的类型推导验证器。

**（4）符号引用验证**

在**解析阶段**发生，检查符号引用能否被正确解析：

- 类/接口的全限定名能否找到对应 class 文件；
- 字段/方法是否存在、签名是否一致；
- 访问权限是否允许。

失败抛出 **`NoClassDefFoundError`**、**`NoSuchMethodError`**、**`NoSuchFieldError`**、**`IllegalAccessError`**。

**验证可以关闭**（`-Xverify:none` / `-XX:-BytecodeVerificationRemote` / `-XX:-BytecodeVerificationLocal`），能加快启动（HotSpot 有时会打印 `-Xverify:none is deprecated`）。**生产环境强烈不建议关闭**：字节码验证成本很低（一次性的），而它挡住了恶意/损坏的 class 文件。

### 4.3 准备（Preparation）

原笔记：「给类的静态变量分配内存，并赋予默认值。」

准备阶段正式为**类变量（static 变量）**在方法区（元空间/永久代）中**分配内存并设置零值**。

**关键：这里是「零值」，不是「显式初始值」。**

```java
public class PrepareDemo {
    public static int value = 123;
    public static final int CONST = 456;   // 编译期常量
    public static String s = "hello";
    public static Object o = new Object();
    public static boolean b = true;
}
```

准备阶段结束后（初始化阶段之前），内存中的状态：

```text
value = 0          （int 零值）
s     = null       （引用零值）
o     = null       （引用零值）
b     = false      （boolean 零值）
CONST = 456        ← 例外！编译期常量在准备阶段就已是 456
```

**各基本类型的零值**：

| 类型 | 零值 |
| --- | --- |
| byte / short / int | 0 |
| long | 0L |
| float | 0.0f |
| double | 0.0d |
| char | `'\u0000'` |
| boolean | false |
| 引用类型 | null |

**`static final` 的特殊情况**：如果一个 `static final` 字段的初始值是**编译期常量**（基本类型或 String 字面量，编译期可确定），javac 会把它放进 class 文件的 `ConstantValue` 属性，JVM 在准备阶段就**直接赋值**（上例 `CONST` 在准备阶段就是 456）。若初始值需要运行时计算（如 `static final int[] ARR = new int[]{1,2}`），则仍在 `<clinit>` 中赋值。

这也解释了下面这个经典面试题：

```java
public class Singleton {
    // 顺序很重要！
    private static Singleton instance = new Singleton();  // ①
    private static int x = 0;                              // ②
    private static int y;                                  // ③

    private Singleton() {
        x++;
        y++;
    }

    public static Singleton getInstance() { return instance; }

    public static void main(String[] args) {
        Singleton s = getInstance();
        System.out.println("x=" + s.x + ", y=" + s.y);   // x=0, y=1
    }
}
```

执行顺序：准备阶段 `instance=null, x=0, y=0` → 初始化 `<clinit>`：先执行 ①（构造器里 `x++`→1，`y++`→1）→ 再执行 ② `x=0`（**覆盖了 1**）→ ③ `y` 无显式赋值保持 1。结果 `x=0, y=1`。

**注意：实例变量（非 static）不在准备阶段分配**，它们随对象实例在堆中分配，分配时同样赋零值。

**JDK 8 之后静态变量的位置**：JDK 7 及更早静态变量在永久代；**JDK 8 起静态变量与字符串常量池移到了堆中**（方法区的类元数据仍在元空间）。所以「准备阶段在方法区分配」在 JDK 8+ 需要理解为「在堆中分配」。

### 4.4 解析（Resolution）

原笔记：「将符号引用替换为直接引用，该阶段会把一些静态方法（符号引用，比如 main() 方法）替换为指向数据所在内存的指针或句柄（直接引用），这是所谓的静态链接过程（类加载期间完成），动态链接是在程序运行期间完成的将符号引用替换为直接引用。」

**符号引用（Symbolic Reference）vs 直接引用（Direct Reference）**：

| | 符号引用 | 直接引用 |
| --- | --- | --- |
| 形式 | 一组**字符串**（全限定名 + 方法名 + 描述符） | **指针 / 句柄 / 偏移量** |
| 位置 | class 文件的常量池、运行时常量池 | 内存中的实际地址 |
| 与内存布局的关系 | **无关**（与虚拟机内存布局解耦） | **强相关** |
| 确定性 | 编译期确定 | 运行期确定 |

示例：

```java
public void call() {
    helper.doWork();
}
```

class 文件里的常量池项：

```text
#25 = Methodref  #26.#27   // com/demo/Helper.doWork:()V
#26 = Class     #28        // com/demo/Helper
#27 = NameAndType #29:#30  // doWork:()V
#28 = Utf8      com/demo/Helper
#29 = Utf8      doWork
#30 = Utf8      ()V
```

`#25` 是一个**符号引用**——全是名字，没有任何内存地址。解析阶段它被替换为**直接引用**：一个指向 `Helper` 类方法表中 `doWork` 入口的指针（或 vtable 槽位索引）。

**解析的对象**：类或接口（`CONSTANT_Class`）、字段（`CONSTANT_Fieldref`）、方法（`CONSTANT_Methodref`）、接口方法（`CONSTANT_InterfaceMethodref`）、方法类型（`CONSTANT_MethodType`）、方法句柄（`CONSTANT_MethodHandle`）、调用点限定符（`CONSTANT_InvokeDynamic`）。

**静态链接 vs 动态链接**（原笔记的要点）：

- **静态链接**：类加载期间（解析阶段）完成的符号引用 → 直接引用的转换。典型是 `invokestatic`（静态方法）、`invokespecial`（构造器、私有方法、super 调用）以及能被确定解析的 `invokevirtual`/`invokeinterface`。
- **动态链接**：程序运行期间完成的转换。典型是**虚方法分派**——`invokevirtual` 的目标方法取决于**运行期对象的实际类型**；以及 `invokedynamic`（Lambda、`StringConcatFactory`）由引导方法（bootstrap method）在首次执行时动态确定调用点目标。

```java
class Animal { void speak() { System.out.println("..."); } }
class Dog extends Animal { @Override void speak() { System.out.println("woof"); } }

Animal a = new Dog();
a.speak();   // invokevirtual Animal.speak  ← 编译期只知道 Animal
              // 运行期按实际类型 Dog 查 vtable → Dog.speak
```

**解析的时机是「按需」的**：规范允许解析阶段与初始化阶段交错，HotSpot 采取「**用到时才解析**」的策略，解析结果会缓存到常量池（`CONSTANT_*` 条目被改写为直接引用），下次调用不再解析。

**解析失败的表现**：

- `NoClassDefFoundError`：类找不到（编译时在、运行时不在，比如依赖 jar 缺失）；
- `NoSuchMethodError`：方法签名不匹配（典型是依赖版本冲突，编译期用的高版本 API，运行时是低版本);
- `NoSuchFieldError`：字段找不到；
- `IllegalAccessError`：访问权限不足（典型是 JDK 17 强封装后访问 `sun.misc.Unsafe` 之类内部 API);
- `IncompatibleClassChangeError`：类/接口类型变化（如编译期是 class，运行期变成了 interface）。

### 4.5 初始化（Initialization）

原笔记：「对类的静态变量初始化为指定的值，执行静态代码块。」

初始化是类加载过程的**最后一步**，也是「**真正执行 Java 代码**」的阶段。执行的是类的构造器 `<clinit>()` 方法。

**`<clinit>` 的生成规则**：

- 由 javac **自动生成**，收集类中所有**静态变量的显式赋值动作**和**静态代码块**，按**源码顺序**合并。
- 顺序：先父类 `<clinit>`（除非父类已初始化），再子类。
- **编译器保证 `<clinit>` 的线程安全**（JVM 层面用类初始化锁 `LC` 实现），多线程并发初始化同一个类时，只有一个线程执行，其余阻塞等待。
- **不是所有类都有 `<clinit>`**：如果类没有静态变量赋值也没有静态代码块，编译器不生成 `<clinit>`。接口同样可以生成 `<clinit>`（接口的字段都是 `public static final`）。
- **`<clinit>` 不会被继承**，也不会被主动调用，只能由 JVM 在类初始化时执行。

```java
public class ClinitOrder {
    static { System.out.println("① 静态代码块 A"); }
    static int a = init("② 静态变量 a", 1);
    static { System.out.println("③ 静态代码块 B"); }
    static int b = init("④ 静态变量 b", 2);

    static int init(String label, int v) {
        System.out.println(label);
        return v;
    }

    // 构造器属于 <init>，不是 <clinit>
    ClinitOrder() { System.out.println("⑤ 构造器"); }
    static { System.out.println("⑥ 静态代码块 C"); }

    public static void main(String[] args) {
        new ClinitOrder();
    }
}
```

输出：

```text
① 静态代码块 A
② 静态变量 a
③ 静态代码块 B
④ 静态变量 b
⑥ 静态代码块 C
⑤ 构造器
```

顺序完全按源码书写顺序；构造器（`<init>`）在类初始化完成之后才执行。

**触发类初始化的 6 种情况**（规范定义的「主动引用」）：

1. 遇到 `new`、`getstatic`、`putstatic`、`invokestatic` 四条字节码指令时（对应 new 对象、读写静态字段、调用静态方法）。
   - 例外：读取**编译期常量**（`static final` 基本类型/String 的 `ConstantValue`）**不会**触发初始化。
2. 使用 `java.lang.reflect` 包的方法对类进行**反射调用**时（`Class.forName("...")` 默认 `initialize=true`）。
3. 初始化一个类时，**父类先初始化**（接口除外：接口在「被用到」时才初始化其父接口）。
4. 虚拟机启动时，**主类**（`main` 所在类）被初始化。
5. JDK 7+：`MethodHandle` 解析到 `REF_getStatic` 等类型的方法句柄时，对应类被初始化。
6. 接口中定义了 **default 方法**（JDK 8+）时，该接口的实现类初始化前，接口要先初始化。

```mermaid
flowchart TD
    A[执行到某条字节码或反射调用] --> B{是 new / getstatic / putstatic / invokestatic ?}
    B -->|是| C{目标是 static final 编译期常量 ?}
    C -->|是| D["不触发初始化<br/>ConstantValue 已在准备阶段赋值"]
    C -->|否| E[触发初始化]
    B -->|否| F{"是 Class.forName 反射调用 ?"}
    F -->|是| E
    F -->|否| G{"是主类 / MethodHandle / default 方法 ?"}
    G -->|是| E
    G -->|否| H[不触发初始化<br/>被动引用]
    E --> I{"父类已初始化 ?"}
    I -->|否| J[先初始化父类的 &lt;clinit&gt;]
    I -->|是| K[执行本类 &lt;clinit&gt;]
    J --> K
    K --> L{"&lt;clinit&gt; 抛异常 ?"}
    L -->|是| M["类标记为 Erroneous<br/>首次 ExceptionInInitializerError<br/>后续 NoClassDefFoundError"]
    L -->|否| N[类初始化完成，可正常使用]
```

图解说明：

- 判断「主动引用 vs 被动引用」的关键是**谁声明了这个静态字段**，而不是从哪个子类去访问它。
- 编译期常量（`static final` 基本类型/String 字面量）走的是 `ConstantValue` 属性，属于**准备阶段**的产物，所以不触发 `<clinit>`。
- `<clinit>` 一旦失败，类就进入 Erroneous 状态：第一次报 `ExceptionInInitializerError`，之后再用就是 `NoClassDefFoundError`——这条线索是排查线上「类明明在却加载不了」的关键。

**不触发初始化的情况**（被动引用，经典面试题）：

```java
class Parent {
    static { System.out.println("Parent init"); }
    public static int a = 1;
    public static final int B = 2;              // 编译期常量
    public static final int[] ARR = {1, 2, 3};   // 非编译期常量
}
class Child extends Parent {
    static { System.out.println("Child init"); }
    public static int c = 3;
}

public class PassiveRefDemo {
    public static void main(String[] args) {
        System.out.println(Child.a);     // 输出 "Parent init" + 1；Child 不初始化！
        // System.out.println(Child.B);  // 只输出 2；Parent 也不初始化（B 已在编译期常量池）
        // Parent[] arr = new Parent[10];// 只加载，不初始化 Parent
        // System.out.println(Parent.ARR[0]); // 触发 Parent 初始化
    }
}
```

- `Child.a` → 静态字段属于**声明它的类**（Parent），所以只初始化 Parent，Child 不初始化。
- `Child.B`（编译期常量）→ 通过 `ConstantValue` 在准备阶段就赋值，**不触发任何初始化**（javac 还会把 `Child.B` 直接替换为字面量 2）。
- `new Parent[10]` → 数组类由 JVM 创建，Parent 只加载不初始化。
- `Parent.ARR[0]` → `ARR` 不是编译期常量，触发 Parent 初始化。

**`<clinit>` 抛异常的后果**：

```java
class Bad {
    static int x = 1 / 0;   // ArithmeticException
}
```

- `<clinit>` 抛出异常 → 类初始化失败 → 该类被标记为**不可用**（Erroneous）。
- 之后**任何**再次使用该类都会抛 `NoClassDefFoundError`（而不是重复抛 `ExceptionInInitializerError`）。
- 第一次是 `ExceptionInInitializerError`（包装了原始异常），后续是 `NoClassDefFoundError`。

这个特性在排查线上问题时很重要：**看到 `NoClassDefFoundError` 且没有 `ClassNotFoundException` 根因，要怀疑是 `<clinit>` 失败**（而不是类找不到）。

## 五、类的完整生命周期与卸载

```text
加载 → 验证 → 准备 → 解析 → 初始化 → 使用 → 卸载
 │                              │         │      │
 └─ 由 ClassLoader 完成         └─ <clinit>  └─ new/调用  └─ ClassLoader 被回收
```

```mermaid
stateDiagram-v2
    [*] --> 已加载: ClassLoader.loadClass
    已加载 --> 已验证: 验证字节码
    已验证 --> 已准备: static 分配内存 + 零值
    已准备 --> 已解析: 符号引用 → 直接引用（可延后）
    已解析 --> 已初始化: 执行 <clinit>
    已初始化 --> 使用中: new / 调用 / 反射
    使用中 --> 已卸载: 实例 + Class + ClassLoader 全不可达
    已卸载 --> [*]
    已解析 --> 初始化失败: <clinit> 抛异常
    初始化失败 --> 初始化失败: 再次使用 → NoClassDefFoundError
```

图解说明：

- 状态只能**单向推进**，没有任何一条边能回到「已加载」——同一个 ClassLoader 不会把一个类加载两次。
- 唯一的「卡死」出口是**初始化失败**：类被永久标记为 Erroneous，除非重启 JVM。
- 「已卸载」只对自定义类加载器加载的类可达；Bootstrap / Ext / App 加载器的类在整个 JVM 生命周期内都停在「使用中」。

**类卸载的条件**（必须**同时**满足）：

1. 该类的**所有实例**都已被回收（堆中没有任何该类的对象）；
2. 加载该类的 **ClassLoader 已被回收**；
3. 该类对应的 **`java.lang.Class` 对象**没有被任何地方引用（包括反射）。

**关键点**：`ClassLoader` 被回收是前提。Bootstrap / Extension / Application 类加载器在 JVM 生命周期内**永远不会被回收**，所以**它们加载的类永远不会被卸载**。只有**自定义类加载器**加载的类才可能被卸载。

```java
// 可卸载的类
ClassLoader cl = new URLClassLoader(new URL[]{url});
Class<?> c = cl.loadClass("com.demo.Plugin");
Object o = c.getDeclaredConstructor().newInstance();
o = null;     // 1. 实例被回收
c = null;     // 3. Class 对象无引用
cl = null;    // 2. ClassLoader 无引用
System.gc();  // 触发 Full GC + 类卸载
```

验证类卸载：

```bash
# JDK 8
java -verbose:class -XX:+TraceClassUnloading Demo
# JDK 9+
java -Xlog:class+unload=info Demo
```

输出（卸载时）：

```text
[Unloading class com.demo.Plugin 0x00000007c0060000]
```

**类卸载的意义**：防止动态生成类（CGLIB 代理、大量反射 Proxy）撑爆元空间。这也是「ClassLoader 泄漏 → 元空间 OOM」的根源（见「JVM内存划分」笔记）。

## 六、典型示例

### 6.1 观察类加载全过程

```java
package com.demo;

public class LoadTraceDemo {
    static { System.out.println("【初始化】LoadTraceDemo.<clinit>"); }

    public static void main(String[] args) throws Exception {
        System.out.println("=== 1. 准备阶段后（未初始化） ===");
        // 打印 static 变量默认值：只触发加载+验证+准备，不触发初始化
        System.out.println("value = " + Target.value);   // 此时若 Target 未初始化，会触发初始化

        System.out.println("=== 2. 通过 ClassLoader.loadClass（不初始化） ===");
        ClassLoader cl = LoadTraceDemo.class.getClassLoader();
        Class<?> c1 = cl.loadClass("com.demo.Target");   // 只加载，不初始化
        System.out.println("loadClass 完成，class = " + c1);
        System.out.println("已初始化？" + isInitialized(c1));

        System.out.println("=== 3. Class.forName（初始化） ===");
        Class<?> c2 = Class.forName("com.demo.Target");  // initialize=true，触发初始化
        System.out.println("forName 完成");
        System.out.println("已初始化？" + isInitialized(c2));
        System.out.println("c1 == c2 ? " + (c1 == c2));   // true，同一个 Class 对象

        System.out.println("=== 4. Class.forName(name, false, cl)（不初始化） ===");
        Class<?> c3 = Class.forName("com.demo.Target", false, cl);
        System.out.println("c2 == c3 ? " + (c2 == c3));   // true
    }

    // 反射读取「是否已初始化」标志（JDK 8+ 可用；注意这是内部 API）
    static boolean isInitialized(Class<?> c) {
        try {
            // ClassLoader 内部通过 JVM_GetClassStatus / 状态位判断
            // 这里用 JMX/反射不可靠，演示用：访问静态字段是否触发 <clinit>
            return false; // 占位
        } catch (Throwable t) {
            return false;
        }
    }
}

class Target {
    static { System.out.println("【初始化】Target.<clinit> 执行！"); }
    static int value = 42;
}
```

运行并观察加载日志：

```bash
# JDK 8
java -verbose:class -XX:+TraceClassLoading com.demo.LoadTraceDemo 2>&1 | grep -E "Loaded|初始化|==="

# JDK 9+
java -Xlog:class+load=info -Xlog:class+init=info com.demo.LoadTraceDemo
```

典型输出（简化的关键行）：

```text
[Loaded com.demo.LoadTraceDemo from file:/app/classes/]
【初始化】LoadTraceDemo.<clinit>
=== 1. 准备阶段后（未初始化） ===
【初始化】Target.<clinit> 执行！      ← 访问静态字段触发初始化
value = 42
=== 2. 通过 ClassLoader.loadClass（不初始化） ===
loadClass 完成，class = class com.demo.Target
=== 3. Class.forName（初始化） ===
forName 完成                            ← <clinit> 只执行一次（已初始化过）
c1 == c2 ? true
=== 4. Class.forName(name, false, cl)（不初始化） ===
c2 == c3 ? true
```

**关键结论**：`ClassLoader.loadClass(name)` **不会初始化**类；`Class.forName(name)` **默认会初始化**（`initialize=true`）。这是两者最核心的区别，也是 `Class.forName` 加载 JDBC 驱动能触发 `DriverManager.registerDriver`（写在驱动的静态代码块里）的原因。

### 6.2 自定义类加载器

```java
import java.io.*;
import java.nio.file.*;

/**
 * 自定义类加载器：从指定目录读取 .class 文件
 * 遵循双亲委派（只覆盖 findClass，不覆盖 loadClass）
 */
public class MyClassLoader extends ClassLoader {
    private final Path classDir;

    public MyClassLoader(Path classDir, ClassLoader parent) {
        super(parent);
        this.classDir = classDir;
    }

    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        try {
            // 全限定名 -> 路径：com.demo.User -> com/demo/User.class
            Path file = classDir.resolve(name.replace('.', '/') + ".class");
            if (!Files.exists(file)) {
                throw new ClassNotFoundException("找不到类文件：" + file);
            }
            byte[] bytes = Files.readAllBytes(file);
            // defineClass：把字节数组转换成 Class 对象
            return defineClass(name, bytes, 0, bytes.length);
        } catch (IOException e) {
            throw new ClassNotFoundException(name, e);
        }
    }
}
```

使用：

```java
public class CustomLoaderDemo {
    public static void main(String[] args) throws Exception {
        Path dir = Paths.get("/tmp/plugin-classes");

        // 用不同的类加载器加载同一个类 -> 两个不同的 Class 对象
        ClassLoader cl1 = new MyClassLoader(dir, CustomLoaderDemo.class.getClassLoader());
        ClassLoader cl2 = new MyClassLoader(dir, CustomLoaderDemo.class.getClassLoader());

        Class<?> c1 = cl1.loadClass("com.demo.Plugin");
        Class<?> c2 = cl2.loadClass("com.demo.Plugin");

        System.out.println("c1 == c2 : " + (c1 == c2));                     // false
        System.out.println("c1.getName() : " + c1.getName());                // com.demo.Plugin
        System.out.println("c1.getClassLoader() : " + c1.getClassLoader());  // MyClassLoader@...
        System.out.println("c1.isInstance(c2.newInstance()) : " + c1.isInstance(c2.getDeclaredConstructor().newInstance())); // false
    }
}
```

**注意事项**：

- **只覆盖 `findClass`，不要覆盖 `loadClass`**，这样才能保留双亲委派。
- `defineClass` 之前，`ClassLoader` 还会检查**包名**（`definePackage`）；跨包访问会受包可见性限制。
- 自定义类加载器要能被 GC 回收（**不能被强引用持有**），否则类永远不卸载 → 元空间泄漏。

### 6.3 沙箱/加密类加载

```java
/**
 * 解密类加载器：class 文件被加密，运行时解密后加载
 */
public class DecryptClassLoader extends ClassLoader {
    private final Path dir;
    private final byte[] key;

    public DecryptClassLoader(Path dir, byte[] key, ClassLoader parent) {
        super(parent);
        this.dir = dir;
        this.key = key;
    }

    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        try {
            byte[] encrypted = Files.readAllBytes(dir.resolve(name.replace('.', '/') + ".class"));
            byte[] plain = xor(encrypted, key);
            return defineClass(name, plain, 0, plain.length);
        } catch (IOException e) {
            throw new ClassNotFoundException(name, e);
        }
    }

    private byte[] xor(byte[] data, byte[] key) {
        byte[] out = new byte[data.length];
        for (int i = 0; i < data.length; i++) {
            out[i] = (byte) (data[i] ^ key[i % key.length]);
        }
        return out;
    }
}
```

> **安全提醒**：简单的 XOR 只是演示。真实的代码保护需要 AES 等强加密 + 完整性校验，而且**类加密只能提高逆向门槛，不能保证绝对安全**（JVM 最终要在内存里还原出明文字节码）。真正敏感的逻辑应放在服务端。

### 6.4 观察类初始化顺序的综合示例

```java
class Base {
    static { System.out.println("1. Base.<clinit>"); }
    { System.out.println("3. Base 实例代码块"); }
    Base() { System.out.println("4. Base 构造器"); }
}

class Derived extends Base {
    static { System.out.println("2. Derived.<clinit>"); }
    { System.out.println("5. Derived 实例代码块"); }
    Derived() {
        super();   // 隐式调用
        System.out.println("6. Derived 构造器");
    }
}

public class InitOrderDemo {
    public static void main(String[] args) {
        System.out.println("--- 第一次 new ---");
        new Derived();
        System.out.println("--- 第二次 new（<clinit> 不再执行） ---");
        new Derived();
    }
}
```

输出：

```text
--- 第一次 new ---
1. Base.<clinit>
2. Derived.<clinit>
3. Base 实例代码块
4. Base 构造器
5. Derived 实例代码块
6. Derived 构造器
--- 第二次 new（<clinit> 不再执行） ---
3. Base 实例代码块
4. Base 构造器
5. Derived 实例代码块
6. Derived 构造器
```

规则总结：

- **类初始化**：父类 `<clinit>` → 子类 `<clinit>`，只执行一次；
- **实例初始化**：父类实例代码块 → 父类构造器 → 子类实例代码块 → 子类构造器（因为 `super()` 是构造器第一条语句）；
- 实例代码块与字段初始化按源码顺序合并进 `<init>`。

## 七、常见问题与注意事项

```mermaid
flowchart TD
    A[类相关报错] --> B{异常类型?}
    B -->|ClassNotFoundException| C["类加载器主动加载找不到<br/>查 classpath / 依赖 jar"]
    B -->|NoClassDefFoundError| D{"有 Caused by 根因?"}
    D -->|有 ExceptionInInitializerError| E["&lt;clinit&gt; 执行失败<br/>看静态初始化代码"]
    D -->|无根因| F["编译期有、运行期缺 jar<br/>或类被重复加载"]
    B -->|NoSuchMethodError / NoSuchFieldError| G["编译期与运行期签名不一致<br/>依赖版本冲突，用 javap 对比"]
    B -->|IllegalAccessError| H["JDK 9+ 模块强封装<br/>改标准 API 或 --add-opens"]
    B -->|ClassCastException 类名相同| I["类名一样但 ClassLoader 不同<br/>打印双方 getClassLoader 对比"]
    B -->|OutOfMemoryError: Metaspace| J["ClassLoader 泄漏导致类不卸载<br/>查 -Xlog:class+unload 与堆 dump"]
```

图解说明：

- 先分清**是可检查异常还是 Error**：`ClassNotFoundException` 是主动加载失败，其余都是 JVM 在解析符号引用阶段的链接错误。
- 同一个类报错可能落在不同阶段：找不到类（加载）、找不到方法（解析）、权限不足（解析）、类型不兼容（使用）。
- 排查的通用动作是：**看根因链 → 打印类加载器 → 打开 `-verbose:class` / `-Xlog:class+load=info` 看类从哪来**。

1. **`ClassNotFoundException` vs `NoClassDefFoundError`**
   - `ClassNotFoundException`：类加载器**主动**找不到类（`loadClass`/`forName`），是可检查异常。
   - `NoClassDefFoundError`：JVM 在**解析符号引用**时找不到类（链接错误），是 Error。常见于「编译期有、运行时缺 jar」或「`<clinit>` 失败后再次使用该类」。
   - 排查：看根因链（`Caused by`），检查 classpath、依赖冲突、`-verbose:class` 加载来源。

2. **`NoSuchMethodError` / `NoSuchFieldError`**
   - 编译期与运行期的类签名不一致，典型是**依赖版本冲突**。用 `javap` 对比两个 jar 中同名类的方法描述符，用 `mvn dependency:tree` 看冲突。

3. **`IllegalAccessError`（JDK 17+ 高发）**
   - JDK 9 引入模块系统，JDK 16 强封装 JDK 内部 API，JDK 17 进一步收紧。反射访问 `sun.misc.Unsafe`、`jdk.internal.*` 会失败。
   - 解决：改用标准 API；或短期用 `--add-opens` / `--add-exports`。

4. **`ClassCastException: com.demo.User cannot be cast to com.demo.User`**
   - **类名相同但类加载器不同**。典型场景：热部署、OSGi、多个 jar 重复、Tomcat 多 webapp、Spring Boot fat-jar 的类加载边界。
   - 排查：打印 `obj.getClass().getClassLoader()` 与目标类的加载器对比。

5. **自定义类加载器导致元空间 OOM**
   - 类卸载要求 ClassLoader 被回收。如果自定义 ClassLoader 被静态集合、ThreadLocal、监听器注册表持有 → 类永不卸载 → `OutOfMemoryError: Metaspace`。
   - 排查：`-Xlog:class+unload=info` 看卸载是否发生；堆 dump 里找 `ClassLoader` 实例的 GC Roots。

6. **误以为「加载即初始化」**
   - `ClassLoader.loadClass` 只加载不初始化；`Class.forName` 默认初始化。JDBC 驱动注册依赖这个区别。

7. **`static final` 编译期常量不触发初始化**
   - `static final int B = 2` 会在准备阶段赋值，访问它不触发 `<clinit>`；`static final int[] ARR = {...}` 不是编译期常量，访问会触发。改常量值要**重新编译所有引用它的类**，否则旧值会一直生效（编译期被内联进引用方）。这是「改了常量却没生效」的经典原因。

8. **`-Xverify:none` 不要在生产用**
   - 关闭字节码验证会让恶意/损坏的 class 文件有机会破坏 JVM。验证成本很低，收益很大。

9. **静态变量的线程安全**
   - `<clinit>` 由 JVM 保证线程安全（同一时间只有一个线程执行，其它阻塞）。但「类初始化完成」之后的静态变量读写**没有任何同步保证**，需要自己加 `volatile` / 锁，或用静态内部类holder / 枚举实现单例。

10. **单例与 `<clinit>` 顺序陷阱**
    - `private static Singleton instance = new Singleton();` 写在其它静态字段之前，构造器里对那些字段的修改会被后续赋值覆盖（见 4.3 节 `x=0, y=1` 示例）。**静态字段按源码顺序初始化**，顺序错了就是 bug。

11. **类加载器层级随 JDK 版本变化**
    - `sun.misc.Launcher$ExtClassLoader`（JDK 8）→ `jdk.internal.loader.ClassLoaders$PlatformClassLoader`（JDK 9+）。不要在业务代码里直接引用这些内部类名，**以具体版本为准**。

12. **引导类加载器在 Java 层是 `null`**
    - `Object.class.getClassLoader()` 返回 `null` **不代表没有加载器**，而是「由 Bootstrap 加载」。这个 `null` 是判断「是否为核心类」的唯一方式。

## 八、小结

JVM 类运行机制可以归纳为一条链路和五个阶段：

**启动链路**：`java HelloWorld` → `java.exe`（启动器）→ `jvm.dll`（C++ 实现的 JVM）→ `JNI_CreateJavaVM` → 初始化运行时数据区/GC/JIT → 创建**引导类加载器（C++ 实现）**→ 创建扩展/平台类加载器、应用程序类加载器（Java 实现）→ 加载主类 → 执行 `main()`。

**类加载器体系**：Bootstrap（C++，`null`）→ Extension/Platform → Application → Custom。核心机制是**双亲委派**（保证类唯一性、保护核心类），SPI/热部署/OSGi/Tomcat 等场景会「破坏」它。**类的唯一性判据是「全限定名 + 类加载器实例」**。

**类加载五阶段**：

| 阶段 | 做什么 | 关键点 | 典型异常 |
| --- | --- | --- | --- |
| 加载 | 读入字节码 → 方法区数据结构 → 生成 `Class` 对象 | 懒加载；`Class` 对象是访问入口 | ClassNotFoundException |
| 验证 | 文件格式 / 元数据 / 字节码 / 符号引用 | StackMapTable 做类型检查；`-Xverify:none` 不建议 | ClassFormatError、VerifyError、UnsupportedClassVersionError |
| 准备 | 静态变量分配内存，**赋零值** | `static final` 编译期常量例外（ConstantValue） | — |
| 解析 | 符号引用 → 直接引用 | **静态链接**在类加载期，**动态链接**（虚分派、invokedynamic）在运行期；按需解析+缓存 | NoClassDefFoundError、NoSuchMethodError、IllegalAccessError |
| 初始化 | 执行 `<clinit>`：静态变量显式赋值 + 静态代码块 | 父类先；源码顺序；JVM 保证线程安全；只执行一次 | ExceptionInInitializerError → 后续 NoClassDefFoundError |

**使用与卸载**：实例与 `Class` 对象都被回收、**且 ClassLoader 被回收**后类才卸载。Bootstrap/Ext/App 加载器永不回收，所以它们的类永不卸载；只有自定义加载器加载的类才可能被卸载——这正是元空间 OOM 的关键所在。

掌握这条链路后，`ClassNotFoundException` / `NoClassDefFoundError` / `NoSuchMethodError` / `IllegalAccessError` / `ClassCastException` 这些「看不明白的错误」都能定位到具体阶段；框架的热部署、SPI、类隔离机制也都变得可以推理。

## 相关笔记

- [class文件中的各组成字段简单说明](class-file-fields.md)
- [gc 参数设置](gc-parameters.md)
- [jvm内存划分](jvm-memory-layout.md)
- [jvm参数设置](jvm-parameters.md)
- [jvm虚拟机20-内存区域详解(eden space、survivor space、old gen、code cache和perm gen)](jvm-memory-regions-detail.md)
