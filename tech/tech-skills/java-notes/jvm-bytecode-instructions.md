---
title: jvm字节码指令集
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# jvm字节码指令集

JVM 字节码指令手册 - 查看 Java 字节码

> **一句话**：字节码是 JVM 的「汇编语言」——1 字节操作码 + 栈式运算，读懂它就能看懂 `i++`、泛型擦除、`finally`、lambda 这些语法糖背后真正发生了什么。

## 0. 前言：为什么要学字节码

`javac` 编译生成的 `.class` 是 16 进制数据文件，不利于学习分析。通过下命令

```bash
javap -c Demo.class > Demo.txt
```

或者其他方式可反汇编，得到字节码文件。

字节码是 Java 平台的"中间语言"：它屏蔽了 CPU 架构差异，让"一次编写，到处运行"成为可能。掌握字节码能带来几个直接收益：

- 理解 `i++` 与 `++i`、`for-each` 背后到底生成了什么；
- 看懂 `try-finally`、泛型擦除、自动装箱、lambda 的实现机制；
- 定位 `NoSuchMethodError`、`VerifyError`、字节码增强（ASM、Javassist）相关问题；
- 理解 JIT 的优化前提（内联、逃逸分析都建立在字节码形态之上）。

常用反汇编命令：

```bash
# 只反汇编方法字节码（Code 属性）
javap -c Demo.class

# 反汇编 + 常量池 + 行号表 + 局部变量表 + 异常表（最常用）
javap -c -p -v Demo.class

# 反汇编整个 jar
javap -c -p -v -cp demo.jar com.example.Demo

# 输出到文件便于阅读
javap -c -p -v Demo.class > Demo.txt
```

参数含义：`-c` 反汇编代码、`-p` 显示 private 成员、`-v`（或 `-verbose`）显示常量池、行号表、局部变量表、异常表等附加信息。**具体输出格式随 JDK 版本略有差异，以具体版本为准。**

## 1. 字节码的基本模型

### 1.1 栈帧与操作数栈

JVM 是**基于栈（stack-based）**的虚拟机。每个方法调用对应一个栈帧，栈帧里有：

- **局部变量表（Local Variable Table）**：按 slot 存放方法参数与局部变量；`long`/`double` 占 2 个 slot，其余占 1 个。实例方法的 slot 0 固定是 `this`。
- **操作数栈（Operand Stack）**：指令的工作台。**所有运算都在操作数栈上完成**：先把操作数压栈，再执行运算，结果再压回栈顶。
- **动态链接**：指向运行时常量池中本方法的引用。
- **方法返回地址**。

一个直观的例子。源码：

```java
int c = a + b;
```

字节码：

```text
iload_1     // 把局部变量 1（a）压入操作数栈
iload_2     // 把局部变量 2（b）压入操作数栈
iadd        // 弹出栈顶两个 int，相加，结果压回栈顶
istore_3    // 弹出栈顶值，存入局部变量 3（c）
```

可以看到：**字节码指令本身不带操作数**（少数除外），操作数隐含在栈里。这是"基于栈"与"基于寄存器"（如 x86）的根本区别——栈式指令更短更紧凑，但需要更多 push/pop。

栈帧的整体布局（一个方法调用 = 一个栈帧）：

```text
        JVM 虚拟机栈（线程私有，每线程一条）
   ┌───────────────────────────────────────────┐  ← 栈底（最先入栈）
   │  main() 的栈帧                            │
   │   ┌──────────────┬─────────────────────┐  │
   │   │ 局部变量表    │ slot0: args / this   │  │
   │   │ (LocalVars)  │ slot1: a             │  │
   │   │              │ slot2: b             │  │
   │   │              │ slot3: c             │  │
   │   ├──────────────┼─────────────────────┤  │
   │   │ 操作数栈      │   ↑ 栈顶（指令工作台）│  │
   │   │ (Operand     │   │  iadd 在这里弹出  │  │
   │   │  Stack)      │   │  两个值再压回一个  │  │
   │   ├──────────────┴─────────────────────┤  │
   │   │ 动态链接 → 运行时常量池中的方法引用    │  │
   │   │ 方法返回地址（调用者下一条指令的位置）   │  │
   │   └────────────────────────────────────┘  │
   ├───────────────────────────────────────────┤
   │  add() 的栈帧   ← 当前正在执行的栈帧        │
   ├───────────────────────────────────────────┤
   │  toString() 的栈帧 ...                     │
   └───────────────────────────────────────────┘  ← 栈顶方向（后入栈）

  iload_1 / iload_2 / iadd / istore_3 的栈变化：
     局部变量表           操作数栈（栈顶在右）
     [a][b][c]            [ ]
     [a][b][c]  iload_1 → [ a ]
     [a][b][c]  iload_2 → [ a, b ]
     [a][b][c]  iadd    → [ a+b ]        ← 弹出两个，压回一个
     [a][b][c]  istore_3→ [ ]   同时 c 槽被写入
```

图解说明：

- 一次方法调用对应一个栈帧，栈帧里**局部变量表**按 slot 存参数与变量，**操作数栈**是所有运算的工作台。
- `iload_*` 是「局部变量 → 操作数栈」，`istore_*` 是「操作数栈 → 局部变量」，`iadd` 这类运算指令**只跟操作数栈打交道**，所以指令本身不需要带操作数字节。
- `long`/`double` 占 2 个 slot，所以带 `l`/`d` 前缀的 load/store 一次移动的是两个槽位。
- 方法返回时整个栈帧弹出，调用者的栈帧恢复为当前帧——这就是「栈式虚拟机」天然支持方法嵌套与递归的原因。

栈式 vs 寄存器式：

```mermaid
flowchart LR
    subgraph S["基于栈（JVM）"]
        S1["iload_1"] --> S2["iload_2"]
        S2 --> S3["iadd"]
        S3 --> S4["istore_3"]
    end
    subgraph R["基于寄存器（x86）"]
        R1["mov eax, [rbp-4]"] --> R2["add eax, [rbp-8]"]
        R2 --> R3["mov [rbp-12], eax"]
    end
    S4 --> C["结果：c = a + b"]
    R3 --> C
    C --> D["栈式：指令短、平台无关、无寄存器分配<br/>寄存器式：指令少、执行快、依赖硬件"]
```

图解说明：

- 同一个 `c = a + b`，栈式要 4 条指令，寄存器式只要 3 条——栈式多出来的就是压栈/出栈。
- 栈式的收益是**指令编码与硬件解耦**：JVM 不需要知道目标 CPU 有几个寄存器、叫什么名字，这是「一次编写，到处运行」的前提。
- 代价由 JIT 弥补：JIT 会把字节码编译成寄存器机器码并做寄存器分配，运行时基本看不到栈式开销。

### 1.2 指令格式

每条指令由 **1 字节操作码（opcode）** + **0 到多个操作数（operand）** 组成：

```text
opcode [operand1 [operand2 ...]]
```

- 操作码只占 1 字节，所以理论上最多 256 条指令，实际用了约 200 条。
- 操作数长度不等：1 字节（`bipush`）、2 字节（`sipush`）、4 字节（`goto_w`）、可变长（`tableswitch`/`lookupswitch`，还要求按 4 字节对齐填充）。
- 因为操作码只有 1 字节，某些指令有"**窄/宽**"两个版本：窄版用 1 字节索引（`ldc`、`goto`、`jsr`），宽版用 2/4 字节索引（`ldc_w`、`ldc2_w`、`goto_w`、`jsr_w`）。超过索引上限时编译器自动选宽版；`wide` 指令则用于把局部变量索引扩展到 16 位。
- **类型前缀约定**：指令助记符的首字母表示操作类型——`i`=int（也用于 boolean/byte/char/short）、`l`=long、`f`=float、`d`=double、`a`=reference（引用）、`b`=byte、`c`=char、`s`=short。这是为了在 1 字节操作码的约束下尽量复用指令。

指令最终存放在 `.class` 文件的 `Code` 属性里，`.class` 文件的整体结构如下：

```text
ClassFile {
    magic            u4   // 0xCAFEBABE，class 文件的魔数
    minor_version    u2
    major_version    u2   // 决定能跑在哪个版本的 JVM 上
    constant_pool_count u2
    constant_pool[]       // 常量池：类名、方法名、字段名、字面量都放这里
    access_flags     u2   // ACC_PUBLIC / ACC_STATIC / ACC_SYNCHRONIZED ...
    this_class       u2   // 常量池索引
    super_class      u2
    interfaces[]     u2[]
    fields[]             // 字段表
    methods[]             // 方法表，每个方法里带 Code 属性
    attributes[]          // SourceFile、InnerClasses、BootstrapMethods 等
}

  methods[].attributes → Code 属性（字节码真正所在）
    ┌────────────────────────────────────────────┐
    │ max_stack        操作数栈最大深度            │  ← javap 里的 stack=
    │ max_locals       局部变量表 slot 总数        │  ← javap 里的 locals=
    │ code_length      字节码长度（字节）           │
    │ code[]           字节码指令序列              │  ← javap -c 反汇编的对象
    │ exception_table  异常表 from/to/target/type  │  ← finally 的兜底 handler
    │ attributes       LineNumberTable /           │
    │                  LocalVariableTable /        │
    │                  StackMapTable               │
    └────────────────────────────────────────────┘
```

图解说明：

- 字节码指令**不是**直接裸放在 `.class` 里，而是放在 `methods[].attributes` 的 `Code` 属性中，`max_stack` / `max_locals` 是方法级的硬约束。
- 指令里的 `#2`、`#5` 这类操作数全部是**常量池索引**——所以 `putfield #2` 的实际含义要回常量池里查（javap 会贴心地打印 `// Field count:I`）。
- `exception_table` 决定异常往哪跳，`LineNumberTable` 决定异常堆栈能否打印行号，`StackMapTable` 是类型校验器做验证用的。
- `magic = 0xCAFEBABE` 是最快的 class 文件判别方式；`major_version` 则是「这个 class 能不能被当前 JVM 加载」的依据。

### 1.3 分类速览

按功能，指令可以分为五大类（对应原笔记的分类）：

| 类别 | 作用 | 指令数量（大致） |
| --- | --- | --- |
| 加载与存储 | 局部变量 ↔ 操作数栈、常量入栈、数组存取 | 最多 |
| 运算与转换 | 算术、位运算、比较、类型转换 | 较多 |
| 条件转移与控制 | if/goto/switch/return/异常 | 中等 |
| 类与数组 | new/getfield/putfield/arraylength/checkcast | 中等 |
| 方法调用与同步 | invoke*/return/monitor*/athrow | 较少 |

```mermaid
mindmap
  root((JVM 指令集<br/>约 200 条))
    加载与存储
      局部变量到栈
        iload / iload_n
        aload / aload_n
        lload / fload / dload
      栈到局部变量
        istore / astore
        lstore / fstore / dstore
      常量入栈
        iconst / lconst / fconst / dconst
        bipush / sipush / ldc / aconst_null
      数组存取
        iaload / aaload
        iastore / aastore
      栈管理
        pop / pop2 / dup / dup2 / swap
    运算与转换
      算术
        iadd / isub / imul / idiv / irem
        ladd / fadd / dadd
      位运算
        iand / ior / ixor
        ishl / ishr / iushr
      类型转换
        放宽 i2l / i2f / i2d
        缩窄 i2b / i2c / i2s / l2i
      比较
        lcmp / fcmpl / fcmpg / dcmpl / dcmpg
    条件转移与控制
      条件
        ifeq / ifne / iflt / ifge
        ifnull / ifnonnull
        if_icmpeq / if_acmpeq
      开关
        tableswitch 连续
        lookupswitch 稀疏
      无条件
        goto / goto_w
      遗留
        jsr / jsr_w / ret
    类与数组
      new / newarray / anewarray / multianewarray
      getfield / putfield
      getstatic / putstatic
      arraylength
      instanceof / checkcast
    方法调用与同步
      invokevirtual
      invokeinterface
      invokespecial
      invokestatic
      invokedynamic
      return 系列
      athrow
      monitorenter / monitorexit
```

图解说明：

- 这张脑图是**速查索引**：看到 `putfield` 就知道在「类与数组」分支，看到 `dup` 就知道在「栈管理」。
- 五条 `invoke*` 是最常考的一组，区别只在**分派方式**（动态 / 静态 / 引导方法）。
- `jsr`/`ret` 那一支标注为「遗留」，现代 javac 已不再生成，只在老字节码或字节码增强产物里出现。
- 加载与存储类指令数量最多（占指令表一半左右），因为 `load`/`store` 都要为每种类型提供特化版本。

## 2. JVM 指令分类

### 2.1 操作数栈

| 过程 | 符号 |
| --- | --- |
| 变量到操作数栈 | `iload, iload_, lload, lload_, fload, fload_, dload, dload_, aload, aload_` |
| 操作数栈到变量 | `istore, istore_, lstore, lstore_, fstore, fstore_, dstore, dstor_, astore, astore_` |
| 常数到操作数栈 | `bipush, sipush, ldc, ldc_w, ldc2_w, aconst_null, iconst_ml, iconst_, lconst_, fconst_, dconst_` |
| 把数据装载到操作数栈（从数组读取） | `baload, caload, saload, iaload, laload, faload, daload, aaload` |
| 从操作数栈存存储到数组 | `bastore, castore, sastore, iastore, lastore, fastore, dastore, aastore` |
| 操作数栈管理 | `pop, pop2, dup, dup2, dup_xl, dup2_xl, dup_x2, dup2_x2, swap` |

说明：

- 带下划线的（如 `iload_0`~`iload_3`）是**带隐含索引的特化版本**，比 `iload n` 少一个操作数字节，属于"用操作码换空间"的优化。
- "数组读取"类指令（`*aload`）需要栈上先有**数组引用**和**索引**两个操作数。
- "数组写入"类指令（`*astore`）需要栈上有**数组引用、索引、值**三个操作数。
- `dup`/`swap`/`pop` 这类栈管理指令在编译 `a = b = c`、方法链式调用、`finally` 块时会频繁出现。

**dup 家族速记**（`dup_x1` 里的 `x1` 表示"插入到栈顶下第 1 个值之下"）：

| 指令 | 栈形态变化（栈顶在右） | 典型用途 |
| --- | --- | --- |
| `dup` | `..., v → ..., v, v` | 复制栈顶一个值 |
| `dup_x1` | `..., v2, v1 → ..., v1, v2, v1` | 复制栈顶并插入到第二个值之下 |
| `dup_x2` | `..., v3, v2, v1 → ..., v1, v3, v2, v1` | 复制栈顶并插入到第三个值之下 |
| `dup2` | 复制栈顶 1 个（long/double）或 2 个（其他）值 | 复制两个值 |
| `dup2_x1` | 复制栈顶两个值并插入到第三个值之下 | 复合操作 |
| `dup2_x2` | 复制栈顶两个值并插入到第四个值之下 | 复合操作 |

`dup` 系列最常见的场景是**赋值表达式的链式调用**：

```java
obj.setName("x").setAge(1);
```

`setName` 返回 `this` 引用，编译器用 `dup` 把这个引用留在栈上，供下一步 `setAge` 使用。

栈管理指令的「栈形态」示意（栈顶在右，`...` 表示更深的元素）：

```text
pop     ... , v1            →  ...               弹出 1 个（int/float/引用）
pop2    ... , v2 , v1       →  ...               弹出 2 个，或 1 个 long/double
dup     ... , v1            →  ... , v1 , v1     复制栈顶
dup_x1  ... , v2 , v1       →  ... , v1 , v2 , v1
dup_x2  ... , v3 , v2 , v1  →  ... , v1 , v3 , v2 , v1
swap    ... , v2 , v1       →  ... , v1 , v2     交换栈顶两个（仅限非 long/double）

为什么需要它们？——「一个值要用两次」的典型场景
  ① new Demo()      → new 压入引用，后面既要被 <init> 用掉，又要留给 astore
                     字节码：new / dup / invokespecial <init> / astore_1
                     栈：    [r] → [r, r] → [r] → []
  ② a = b = c       → 先算 b = c，赋值表达式本身还要返回值
                     字节码：iload c / dup / istore b / istore a
  ③ obj.setX().setY() → setX 的返回值 this 还要继续用，必须 dup 留一份
  ④ finally 块里    → 保存待返回的异常对象，finally 执行完再 aload 回来 athrow
```

图解说明：

- `dup` 家族存在的根本原因是**栈是消耗式的**：一个值被指令消费掉就没了，需要用两次就得先复制一份。
- `dup_x1` / `dup_x2` 的 `xN` 表示「复制栈顶后，插到栈顶下第 N 个值**之下**」，目的同样是保持参数顺序。
- `pop` / `pop2` 的 1 或 2 说的是**占几个 slot**，不是「弹几个值」：一个 `long`/`double` 就是 `pop2`。
- 读字节码时看到 `dup` 先别慌，它几乎总是「这个引用/值后面还要用一次」的信号。



### 2.2 运算与转换

| 过程 | 符号 |
| --- | --- |
| 加 | `iadd, ladd, fadd, dadd` |
| 减 | `is, ls, fs, ds` |
| 乘 | `imul, lmul, fmul, dmul` |
| 除 | `idiv, ldiv, fdiv, ddiv` |
| 余数 | `irem, lrem, frem, drem` |
| 取负 | `ineg, lneg, fneg, dneg` |
| 移位 | `ishl, lshr, iushr, lshl, lshr, lushr` |
| 按位或 | `ior, lor` |
| 按位与 | `iand, land` |
| 按位异或 | `ixor, lxor` |
| 类型转换 | `i2l, i2f, i2d, l2f, l2d, f2d`(放宽数值转换); `i2b, i2c, i2s, l2i, f2i, f2l, d2i, d2l, d2f`(缩窄数值转换) |

说明：

- **整数运算只有 int 和 long**，`byte`/`short`/`char`/`boolean` 在运算前都会先被提升为 `int`。
- `int`/`long` 的除法与取模在除数为 0 时抛 `ArithmeticException`；浮点除法不抛异常，`0.0/0.0` 得到 `NaN`。
- 移位指令的位数**只取低 5 位（int）或低 6 位（long）**，即 `1 << 33` 等价于 `1 << 1`。
- `i2b`/`i2c`/`i2s` 是**缩窄转换**，会截断高位（`i2b` 相当于 `(byte)` 强转）。这正是 `byte b = (byte) 200;` 得到 `-56` 的原因。
- 浮点比较（`fcmpl`/`fcmpg`/`dcmpl`/`dcmpg`）在遇到 `NaN` 时行为不同，这是 `NaN == NaN` 为 false 的底层实现。

类型提升与转换在字节码上的样子：

```text
byte b1 = 1, b2 = 2;
int  c  = b1 + b2;          // 编译期就把 b1/b2 提升为 int

  iload_1        // b1（byte 在局部变量表里仍占 1 个 slot，值已是 int 形态）
  iload_2
  iadd           // 没有 iadd 之外的 badd —— 字节码里根本没有 byte 运算指令
  istore_3

缩窄转换（强转）会截断高位：
  (byte) 200   →  i2b   →  200 的补码 0x000000C8 → 截断为 0xC8 → -56
  (char) -1    →  i2c   →  0xFFFFFFFF → 0x0000FFFF → 65535
  (short) 70000 →  i2s   →  截断低 16 位 → 结果为负数

放宽转换是「无损」的，但要占更多 slot：
  int → long  : i2l  （long 从此占 2 个 slot，locals 计数 +1）
  int → float : i2f  （可能有精度损失：int 有 32 位有效位，float 只有 24 位尾数）
  int → double: i2d
```

图解说明：

- 字节码里**没有 byte/short/char/boolean 的运算指令**，它们一律先被提升为 `int` 再运算，所以 `b1 + b2` 的结果类型本来就是 `int`。
- `i2b` / `i2c` / `i2s` 是缩窄转换，只保留低位，符号位由目标类型决定——这就是 `byte b = (byte) 200` 得到 `-56` 的原因。
- `i2f` 这类「放宽」在数值上并不总是无损：超过 24 位有效位的 `int` 转 `float` 会丢精度。
- 除法/取模的差异也要记住：整数除数为 0 抛 `ArithmeticException`，浮点除零得到 `Infinity` 或 `NaN`，不会抛异常。

### 2.3 条件转移

| 过程 | 符号 |
| --- | --- |
| 有条件转移 | `ifeq, iflt, ifle, ifne, ifgt, ifge, ifnull, ifnonnull, if_icmpeq, if_icmpene, if_icmplt, if_icmpgt, if_icmple, if_icmpge, if_acmpeq, if_acmpne, lcmp, fcmpl, fcmpg, dcmpl, dcmpg` |
| 复合条件转移 | `tableswitch, lookupswitch` |
| 无条件转移 | `goto, goto_w, jsr, jsr_w, ret` |

说明：

- `ifeq`~`ifge` 系列**只吃栈顶一个 int**（与 0 比较）；`if_icmp*` **吃栈顶两个 int**；`if_acmp*` 比较两个**引用**（即 `==` / `!=`，不是 `equals`）。
- `lcmp` / `fcmpl` / `fcmpg` / `dcmpl` / `dcmpg` 本身**不跳转**，它们把比较结果（1/0/-1）压栈，然后配合 `if*` 指令跳转。
- `tableswitch` 用于 **case 值连续** 的 switch（内部用跳转表，O(1) 查找）；`lookupswitch` 用于 **case 值稀疏** 的 switch（内部用有序键值表，二分查找）。**编译器根据 case 值的密度自动选择**。
- `jsr` / `jsr_w` / `ret` 是旧版 `finally` 的实现方式（把返回地址存进局部变量再 `ret` 回来），**JDK 6 之后 javac 已不再生成**，改用**异常表 + 复制 finally 代码块**实现，因此现代字节码里基本见不到这三条指令。

`tableswitch` 与 `lookupswitch` 的结构差异（同一个 switch 的两种编译结果）：

```text
case 1, 2, 3, 4  → 连续，编译器用 tableswitch

  tableswitch      // 跳转表：default + low/high + 连续的 offset 表
    1: 28          ← low
    4: 40          ← high
    default: 52
    28 / 32 / 36 / 40     ← 4 个连续槽位，直接用 case 值做下标，O(1)

case 1, 100, 10000  → 稀疏，编译器用 lookupswitch

  lookupswitch     // 键值表：default + npairs + 有序的 (match, offset) 对
    3: 28
    100: 36
    10000: 44
    default: 52
  ↑ 按 match 值二分查找，O(log n)；若用 tableswitch 要填 10000 个槽位，class 体积爆炸

两者共同点：
  操作数前有 0~3 字节填充，使后续操作数按 4 字节对齐；
  跳转目标都是「相对当前 switch 指令起始偏移」的值。
```

图解说明：

- 选哪一种**由编译器按 case 值的稠密程度决定**，源码里写的是同一个 `switch`，字节码却可能完全不同。
- `tableswitch` 用空间换时间（下标直取，O(1)），`lookupswitch` 用时间换空间（二分，O(log n)）。
- 两个指令都要求操作数按 4 字节对齐，所以前面会有填充字节，这也是它们在字节码里偏移跨度大的原因。
- `switch` 作用于 `String` 时字节码会明显变长：编译器先 `hashCode()` 分派一次，再用 `equals()` 二次确认。



### 2.4 类与数组

| 过程 | 符号 |
| --- | --- |
| 创建类实便 | `new` |
| 创建新数组 | `newarray, anewarray, multianwarray` |
| 访问类的域和类实例域 | `getfield, putfield, getstatic, putstatic` |
| 获取数组长度 | `arraylength` |
| 检相类实例或数组属性 | `instanceof, checkcast` |

说明：

- `new` **只分配内存并把引用压栈，不调用构造器**；构造器由随后的 `invokespecial <init>` 调用。这就是"对象创建分两步"的字节码体现。
- `newarray` 创建基本类型数组（操作数是类型码），`anewarray` 创建引用类型数组（操作数是常量池索引），`multianewarray` 创建多维数组。
- `getfield`/`putfield` 操作**实例字段**（需要栈顶有对象引用），`getstatic`/`putstatic` 操作**静态字段**（不需要对象引用）。
- `checkcast` 失败抛 `ClassCastException`；`instanceof` 不抛异常，而是压入 1 或 0。

### 2.5 调度与返回加 finally

| 过程 | 符号 |
| --- | --- |
| 调度对象的实便方法 | `invokevirt l` |
| 调用由接口实现的方法 | `invokeinterface` |
| 调用需要特殊处理的实例方法 | `invokespecial` |
| 调用命名类中的静态方法 | `invokestatic` |
| 方法返回 | `ireturn, lreturn, freturn, dreturn, areturn, return` |
| 异常 | `athrow` |
| finally 关键字的实现使用 | `jsr, jsr_w, ret` |

**五条 invoke 指令的分工**（这是字节码里最常考的部分）：

| 指令 | 用于 | 分派方式 | 栈上是否需要对象引用 |
| --- | --- | --- | --- |
| `invokevirtual` | 普通实例方法（非 private、非 final、非构造器） | 动态分派（虚方法表） | 是 |
| `invokeinterface` | 接口方法 | 动态分派（itable） | 是 |
| `invokespecial` | 构造器 `<init>`、private 方法、`super.xxx()` 调用 | 静态分派（不查找子类重写） | 是 |
| `invokestatic` | 静态方法 | 静态分派 | 否 |
| `invokedynamic` | lambda、`String` 拼接（Java 9+）、动态语言支持 | 由 `BootstrapMethods` 决定 | 视情况 |

`invokespecial` 的三种用途正好解释了它的名字——"需要特殊处理的实例方法"：

1. **构造器** `<init>`：绝不能被多态分派；
2. **private 方法**：不可被重写；
3. **super 调用**：`super.toString()` 必须调用父类实现而不是子类重写。

调用指令的选型决策：

```mermaid
flowchart TD
    A["要调用一个方法"] --> B{方法有没有 static 修饰?}
    B -->|有| C["invokestatic<br/>静态分派，栈上不需要对象引用"]
    B -->|没有| D{是构造器 / private / super.xxx 吗?}
    D -->|是| E["invokespecial<br/>静态分派，不查子类重写"]
    D -->|否| F{声明类型是接口还是类?}
    F -->|接口| G["invokeinterface<br/>查 itable，动态分派"]
    F -->|类| H["invokevirtual<br/>查虚方法表，动态分派"]
    C --> I["编译期就绑定目标方法"]
    E --> I
    G --> J["运行期按对象实际类型选实现"]
    H --> J
    J --> K{目标是 lambda / 动态调用点?}
    K -->|是| L["invokedynamic<br/>由 BootstrapMethods 决定目标"]
    K -->|否| M["按虚方法表 / itable 分派"]
```

图解说明：

- 判断顺序可以记成一句话：**先看 static，再看是否「不可重写」，最后看是类还是接口**。
- 只有 `invokevirtual` / `invokeinterface` 才是真正的「多态」——运行期按对象的实际类型挑实现。
- `invokespecial` 的三种用途（构造器、private、super）本质都是**不能被多态改写**，所以编译期直接绑定。
- `invokedynamic` 的目标在**第一次执行**时由引导方法（`BootstrapMethods` 属性）决定并链接，之后复用同一个调用点，lambda 与 Java 9+ 的字符串拼接都靠它。

**方法返回指令**按返回值类型选择：`ireturn`（int/byte/char/short/boolean）、`lreturn`、`freturn`、`dreturn`、`areturn`（引用）、`return`（void）。注意 **`return` 只用于 void 方法**，有返回值的方法必须用对应类型的 return，否则校验失败。

**异常**：`athrow` 把栈顶的异常对象抛出，JVM 会在当前方法的异常表中查找匹配的 handler；找不到就弹出当前栈帧，继续在调用者栈帧中查找。

**finally 的实现**：现代 javac 不使用 `jsr`/`ret`，而是把 finally 块**复制**到每个可能的出口（正常返回路径 + 每个 catch 块末尾 + 异常路径），配合异常表里的 `any` 类型 handler 兜底。

## 3. JVM 指令集表

以下按操作码顺序列出全部指令（0x00 ~ 0xc9）。原笔记中标注为"`<待补充>`"的条目已补全；原笔记中被截断的描述已补全并保留原文信息。

操作码区间地图（记住区间就等于记住了整张表的骨架）：

```text
0x00 ─┬─ 0x14  常量入栈      nop / aconst_null / iconst_* / ldc / ldc_w / ldc2_w
0x15 ─┼─ 0x35  加载           iload / lload / fload / dload / aload（+ _0~_3 特化版）
0x36 ─┼─ 0x56  存储           istore / lstore / fstore / dstore / astore（+ _0~_3 特化版）
0x57 ─┼─ 0x5f  栈管理         pop / pop2 / dup / dup_x1 / dup_x2 / dup2 / swap
0x60 ─┼─ 0x83  算术运算       iadd … irem、ineg、移位、位运算（每种类型一套）
0x84 ─┤       iinc            唯一直接改局部变量的指令（不经过操作数栈）
0x85 ─┼─ 0x93  类型转换       i2l / i2f / i2d …（放宽）与 i2b / i2c / i2s（缩窄）
0x94 ─┼─ 0x98  比较           lcmp / fcmpl / fcmpg / dcmpl / dcmpg
0x99 ─┼─ 0xa9  条件与跳转     ifeq…if_acmpne / goto / jsr / ret
0xaa ─┼─ 0xab  switch         tableswitch / lookupswitch
0xac ─┼─ 0xb1  返回           ireturn / lreturn / freturn / dreturn / areturn / return
0xb2 ─┼─ 0xb5  字段访问       getstatic / putstatic / getfield / putfield
0xb6 ─┼─ 0xba  方法调用       invokevirtual / invokespecial / invokestatic / invokeinterface / invokedynamic
0xbb ─┼─ 0xc5  对象与数组     new / newarray / anewarray / arraylength / athrow /
                            checkcast / instanceof / monitorenter / monitorexit / wide / multianewarray
0xc6 ─┼─ 0xc7  空值判断       ifnull / ifnonnull
0xc8 ─┼─ 0xc9  宽版跳转       goto_w / jsr_w（遗留）
0xca ─┴─ 0xff  保留 / 未使用  （0xca 为 breakpoint；HotSpot 另有 fast_ 开头的高速指令，不在规范内）
```

图解说明：

- 区间是**按功能聚类**的，记忆时按段记比按条记省力得多：常量→加载→存储→栈管理→运算→转换→比较→跳转→返回→字段→调用→对象。
- 加载与存储区间最长（0x15~0x56），因为每种类型都要提供 `load`/`store` 两个方向，加上 `_0`~`_3` 的特化版本。
- `iinc`（0x84）单独占一格很显眼：它是唯一**不碰操作数栈**就修改局部变量的指令。
- `0xca` 之后是保留区；HotSpot 有 `fast_` 前缀的内部指令用于 JIT 优化，但不属于《Java 虚拟机规范》，跨 JVM 不通用。

### 3.1 常量（0x00 ~ 0x14）

| 指令码 | 助记符 | 说明 |
| --- | --- | --- |
| 0x00 | `nop` | 什么都不做 |
| 0x01 | `aconst_null` | 将 null 推送至栈顶 |
| 0x02 | `iconst_m1` | 将 int 型 -1 推送至栈顶 |
| 0x03 | `iconst_0` | 将 int 型 0 推送至栈顶 |
| 0x04 | `iconst_1` | 将 int 型 1 推送至栈顶 |
| 0x05 | `iconst_2` | 将 int 型 2 推送至栈顶 |
| 0x06 | `iconst_3` | 将 int 型 3 推送至栈顶 |
| 0x07 | `iconst_4` | 将 int 型 4 推送至栈顶 |
| 0x08 | `iconst_5` | 将 int 型 5 推送至栈顶 |
| 0x09 | `lconst_0` | 将 long 型 0 推送至栈顶 |
| 0x0a | `lconst_1` | 将 long 型 1 推送至栈顶 |
| 0x0b | `fconst_0` | 将 float 型 0 推送至栈顶 |
| 0x0c | `fconst_1` | 将 float 型 1 推送至栈顶 |
| 0x0d | `fconst_2` | 将 float 型 2 推送至栈顶 |
| 0x0e | `dconst_0` | 将 double 型 0 推送至栈顶 |
| 0x0f | `dconst_1` | 将 double 型 1 推送至栈顶 |
| 0x10 | `bipush` | 将单字节的常量值 (-128~127) 推送至栈顶 |
| 0x11 | `sipush` | 将一个短整型常量值 (-32768~32767) 推送至栈顶 |
| 0x12 | `ldc` | 将 int, float 或 String 型常量值从常量池中推送至栈顶（原文截断为"将int,"） |
| 0x13 | `ldc_w` | 将 int, float 或 String 型常量值从常量池中推送至栈顶（宽索引）（原文截断为"将int,"） |
| 0x14 | `ldc2_w` | 将 long 或 double 型常量值从常量池中推送至栈顶（宽索引） |

### 3.2 加载（0x15 ~ 0x35）

| 指令码 | 助记符 | 说明 |
| --- | --- | --- |
| 0x15 | `iload` | 将指定的 int 型本地变量推送至栈顶 |
| 0x16 | `lload` | 将指定的 long 型本地变量推送至栈顶 |
| 0x17 | `fload` | 将指定的 float 型本地变量推送至栈顶 |
| 0x18 | `dload` | 将指定的 double 型本地变量推送至栈顶 |
| 0x19 | `aload` | 将指定的引用类型本地变量推送至栈顶 |
| 0x1a | `iload_0` | 将第一个 int 型本地变量推送至栈顶 |
| 0x1b | `iload_1` | 将第二个 int 型本地变量推送至栈顶 |
| 0x1c | `iload_2` | 将第三个 int 型本地变量推送至栈顶 |
| 0x1d | `iload_3` | 将第四个 int 型本地变量推送至栈顶 |
| 0x1e | `lload_0` | 将第一个 long 型本地变量推送至栈顶 |
| 0x1f | `lload_1` | 将第二个 long 型本地变量推送至栈顶 |
| 0x20 | `lload_2` | 将第三个 long 型本地变量推送至栈顶 |
| 0x21 | `lload_3` | 将第四个 long 型本地变量推送至栈顶 |
| 0x22 | `fload_0` | 将第一个 float 型本地变量推送至栈顶 |
| 0x23 | `fload_1` | 将第二个 float 型本地变量推送至栈顶 |
| 0x24 | `fload_2` | 将第三个 float 型本地变量推送至栈顶 |
| 0x25 | `fload_3` | 将第四个 float 型本地变量推送至栈顶 |
| 0x26 | `dload_0` | 将第一个 double 型本地变量推送至栈顶 |
| 0x27 | `dload_1` | 将第二个 double 型本地变量推送至栈顶 |
| 0x28 | `dload_2` | 将第三个 double 型本地变量推送至栈顶 |
| 0x29 | `dload_3` | 将第四个 double 型本地变量推送至栈顶 |
| 0x2a | `aload_0` | 将第一个引用类型本地变量推送至栈顶 |
| 0x2b | `aload_1` | 将第二个引用类型本地变量推送至栈顶 |
| 0x2c | `aload_2` | 将第三个引用类型本地变量推送至栈顶 |
| 0x2d | `aload_3` | 将第四个引用类型本地变量推送至栈顶 |
| 0x2e | `iaload` | 将 int 型数组指定索引的值推送至栈顶 |
| 0x2f | `laload` | 将 long 型数组指定索引的值推送至栈顶 |
| 0x30 | `faload` | 将 float 型数组指定索引的值推送至栈顶 |
| 0x31 | `daload` | 将 double 型数组指定索引的值推送至栈顶 |
| 0x32 | `aaload` | 将引用型数组指定索引的值推送至栈顶 |
| 0x33 | `baload` | 将 boolean 或 byte 型数组指定索引的值推送至栈顶 |
| 0x34 | `caload` | 将 char 型数组指定索引的值推送至栈顶 |
| 0x35 | `saload` | 将 short 型数组指定索引的值推送至栈顶 |

### 3.3 存储（0x36 ~ 0x56）

| 指令码 | 助记符 | 说明 |
| --- | --- | --- |
| 0x36 | `istore` | 将栈顶 int 型数值存入指定本地变量 |
| 0x37 | `lstore` | 将栈顶 long 型数值存入指定本地变量 |
| 0x38 | `fstore` | 将栈顶 float 型数值存入指定本地变量 |
| 0x39 | `dstore` | 将栈顶 double 型数值存入指定本地变量 |
| 0x3a | `astore` | 将栈顶引用型数值存入指定本地变量 |
| 0x3b | `istore_0` | 将栈顶 int 型数值存入第一个本地变量 |
| 0x3c | `istore_1` | 将栈顶 int 型数值存入第二个本地变量 |
| 0x3d | `istore_2` | 将栈顶 int 型数值存入第三个本地变量 |
| 0x3e | `istore_3` | 将栈顶 int 型数值存入第四个本地变量 |
| 0x3f | `lstore_0` | 将栈顶 long 型数值存入第一个本地变量 |
| 0x40 | `lstore_1` | 将栈顶 long 型数值存入第二个本地变量 |
| 0x41 | `lstore_2` | 将栈顶 long 型数值存入第三个本地变量 |
| 0x42 | `lstore_3` | 将栈顶 long 型数值存入第四个本地变量 |
| 0x43 | `fstore_0` | 将栈顶 float 型数值存入第一个本地变量 |
| 0x44 | `fstore_1` | 将栈顶 float 型数值存入第二个本地变量 |
| 0x45 | `fstore_2` | 将栈顶 float 型数值存入第三个本地变量 |
| 0x46 | `fstore_3` | 将栈顶 float 型数值存入第四个本地变量 |
| 0x47 | `dstore_0` | 将栈顶 double 型数值存入第一个本地变量 |
| 0x48 | `dstore_1` | 将栈顶 double 型数值存入第二个本地变量 |
| 0x49 | `dstore_2` | 将栈顶 double 型数值存入第三个本地变量 |
| 0x4a | `dstore_3` | 将栈顶 double 型数值存入第四个本地变量 |
| 0x4b | `astore_0` | 将栈顶引用型数值存入第一个本地变量 |
| 0x4c | `astore_1` | 将栈顶引用型数值存入第二个本地变量 |
| 0x4d | `astore_2` | 将栈顶引用型数值存入第三个本地变量 |
| 0x4e | `astore_3` | 将栈顶引用型数值存入第四个本地变量 |
| 0x4f | `iastore` | 将栈顶 int 型数值存入指定数组的指定索引位置 |
| 0x50 | `lastore` | 将栈顶 long 型数值存入指定数组的指定索引位置 |
| 0x51 | `fastore` | 将栈顶 float 型数值存入指定数组的指定索引位置 |
| 0x52 | `dastore` | 将栈顶 double 型数值存入指定数组的指定索引位置 |
| 0x53 | `aastore` | 将栈顶引用型数值存入指定数组的指定索引位置 |
| 0x54 | `bastore` | 将栈顶 boolean 或 byte 型数值存入指定数组的指定索引位置 |
| 0x55 | `castore` | 将栈顶 char 型数值存入指定数组的指定索引位置 |
| 0x56 | `sastore` | 将栈顶 short 型数值存入指定数组的指定索引位置 |

### 3.4 栈管理（0x57 ~ 0x5f）

| 指令码 | 助记符 | 说明 |
| --- | --- | --- |
| 0x57 | `pop` | 将栈顶数值弹出 |
| 0x58 | `pop2` | 将栈顶的一个（long 或 double 类型的)或两个数值弹出（其它） |
| 0x59 | `dup` | 复制栈顶数值并将复制值压入栈顶 |
| 0x5a | `dup_x1` | 复制栈顶数值并将两个复制值压入栈顶（规范表述：复制栈顶数值并插入到栈顶第二个数值之下） |
| 0x5b | `dup_x2` | 复制栈顶数值并将三个（或两个）复制值压入栈顶（规范表述：复制栈顶数值并插入到栈顶第三个数值之下） |
| 0x5c | `dup2` | 复制栈顶一个（long 或 double 类型的)或两个（其它）数值并将复制值压入栈顶 |
| 0x5d | `dup2_x1` | （原注"待补充"）复制栈顶一个（long/double）或两个（其它）数值，并插入到栈顶第三个（或第四个）数值之下 |
| 0x5e | `dup2_x2` | （原注"待补充"）复制栈顶一个（long/double）或两个（其它）数值，并插入到栈顶第四个（或第五个）数值之下 |
| 0x5f | `swap` | 将栈最顶端的两个数值互换(数值不能是 long 或 double 类型的) |

### 3.5 运算与转换（0x60 ~ 0x93）

| 指令码 | 助记符 | 说明 |
| --- | --- | --- |
| 0x60 | `iadd` | 将栈顶两 int 型数值相加并将结果压入栈顶 |
| 0x61 | `ladd` | 将栈顶两 long 型数值相加并将结果压入栈顶 |
| 0x62 | `fadd` | 将栈顶两 float 型数值相加并将结果压入栈顶 |
| 0x63 | `dadd` | 将栈顶两 double 型数值相加并将结果压入栈顶 |
| 0x64 | `isub` | 将栈顶两 int 型数值相减并将结果压入栈顶 |
| 0x65 | `lsub` | 将栈顶两 long 型数值相减并将结果压入栈顶 |
| 0x66 | `fsub` | 将栈顶两 float 型数值相减并将结果压入栈顶 |
| 0x67 | `dsub` | 将栈顶两 double 型数值相减并将结果压入栈顶 |
| 0x68 | `imul` | 将栈顶两 int 型数值相乘并将结果压入栈顶 |
| 0x69 | `lmul` | 将栈顶两 long 型数值相乘并将结果压入栈顶 |
| 0x6a | `fmul` | 将栈顶两 float 型数值相乘并将结果压入栈顶 |
| 0x6b | `dmul` | 将栈顶两 double 型数值相乘并将结果压入栈顶 |
| 0x6c | `idiv` | 将栈顶两 int 型数值相除并将结果压入栈顶 |
| 0x6d | `ldiv` | 将栈顶两 long 型数值相除并将结果压入栈顶 |
| 0x6e | `fdiv` | 将栈顶两 float 型数值相除并将结果压入栈顶 |
| 0x6f | `ddiv` | 将栈顶两 double 型数值相除并将结果压入栈顶 |
| 0x70 | `irem` | 将栈顶两 int 型数值作取模运算并将结果压入栈顶 |
| 0x71 | `lrem` | 将栈顶两 long 型数值作取模运算并将结果压入栈顶 |
| 0x72 | `frem` | 将栈顶两 float 型数值作取模运算并将结果压入栈顶 |
| 0x73 | `drem` | 将栈顶两 double 型数值作取模运算并将结果压入栈顶 |
| 0x74 | `ineg` | 将栈顶 int 型数值取负并将结果压入栈顶 |
| 0x75 | `lneg` | 将栈顶 long 型数值取负并将结果压入栈顶 |
| 0x76 | `fneg` | 将栈顶 float 型数值取负并将结果压入栈顶 |
| 0x77 | `dneg` | 将栈顶 double 型数值取负并将结果压入栈顶 |
| 0x78 | `ishl` | 将 int 型数值左移位指定位数并将结果压入栈顶 |
| 0x79 | `lshl` | 将 long 型数值左移位指定位数并将结果压入栈顶 |
| 0x7a | `ishr` | 将 int 型数值右（符号）移位指定位数并将结果压入栈顶 |
| 0x7b | `lshr` | 将 long 型数值右（符号）移位指定位数并将结果压入栈顶 |
| 0x7c | `iushr` | 将 int 型数值右（无符号）移位指定位数并将结果压入栈顶 |
| 0x7d | `lushr` | 将 long 型数值右（无符号）移位指定位数并将结果压入栈顶 |
| 0x7e | `iand` | 将栈顶两 int 型数值作"按位与"并将结果压入栈顶 |
| 0x7f | `land` | 将栈顶两 long 型数值作"按位与"并将结果压入栈顶 |
| 0x80 | `ior` | 将栈顶两 int 型数值作"按位或"并将结果压入栈顶 |
| 0x81 | `lor` | 将栈顶两 long 型数值作"按位或"并将结果压入栈顶 |
| 0x82 | `ixor` | 将栈顶两 int 型数值作"按位异或"并将结果压入栈顶 |
| 0x83 | `lxor` | 将栈顶两 long 型数值作"按位异或"并将结果压入栈顶 |
| 0x84 | `iinc` | 将指定 int 型变量增加指定值（i++, i-- 等；原文截断为"将指定 int 型变量增加指定值（i++,"） |
| 0x85 | `i2l` | 将栈顶 int 型数值强制转换成 long 型数值并将结果压入栈顶 |
| 0x86 | `i2f` | 将栈顶 int 型数值强制转换成 float 型数值并将结果压入栈顶 |
| 0x87 | `i2d` | 将栈顶 int 型数值强制转换成 double 型数值并将结果压入栈顶 |
| 0x88 | `l2i` | 将栈顶 long 型数值强制转换成 int 型数值并将结果压入栈顶 |
| 0x89 | `l2f` | 将栈顶 long 型数值强制转换成 float 型数值并将结果压入栈顶 |
| 0x8a | `l2d` | 将栈顶 long 型数值强制转换成 double 型数值并将结果压入栈顶 |
| 0x8b | `f2i` | 将栈顶 float 型数值强制转换成 int 型数值并将结果压入栈顶 |
| 0x8c | `f2l` | 将栈顶 float 型数值强制转换成 long 型数值并将结果压入栈顶 |
| 0x8d | `f2d` | 将栈顶 float 型数值强制转换成 double 型数值并将结果压入栈顶 |
| 0x8e | `d2i` | 将栈顶 double 型数值强制转换成 int 型数值并将结果压入栈顶 |
| 0x8f | `d2l` | 将栈顶 double 型数值强制转换成 long 型数值并将结果压入栈顶 |
| 0x90 | `d2f` | 将栈顶 double 型数值强制转换成 float 型数值并将结果压入栈顶 |
| 0x91 | `i2b` | 将栈顶 int 型数值强制转换成 byte 型数值并将结果压入栈顶 |
| 0x92 | `i2c` | 将栈顶 int 型数值强制转换成 char 型数值并将结果压入栈顶 |
| 0x93 | `i2s` | 将栈顶 int 型数值强制转换成 short 型数值并将结果压入栈顶 |

### 3.6 比较与转移（0x94 ~ 0xab）

| 指令码 | 助记符 | 说明 |
| --- | --- | --- |
| 0x94 | `lcmp` | 比较栈顶两 long 型数值大小，并将结果（1，0，-1）压入栈顶 |
| 0x95 | `fcmpl` | 比较栈顶两 float 型数值大小，并将结果（1，0，-1）压入栈顶；当其中一个数值为 NaN 时，将 -1 压入栈顶 |
| 0x96 | `fcmpg` | 比较栈顶两 float 型数值大小，并将结果（1，0，-1）压入栈顶；当其中一个数值为 NaN 时，将 1 压入栈顶 |
| 0x97 | `dcmpl` | 比较栈顶两 double 型数值大小，并将结果（1，0，-1）压入栈顶；当其中一个数值为 NaN 时，将 -1 压入栈顶 |
| 0x98 | `dcmpg` | 比较栈顶两 double 型数值大小，并将结果（1，0，-1）压入栈顶；当其中一个数值为 NaN 时，将 1 压入栈顶 |
| 0x99 | `ifeq` | 当栈顶 int 型数值等于 0 时跳转 |
| 0x9a | `ifne` | 当栈顶 int 型数值不等于 0 时跳转 |
| 0x9b | `iflt` | 当栈顶 int 型数值小于 0 时跳转 |
| 0x9c | `ifge` | 当栈顶 int 型数值大于等于 0 时跳转 |
| 0x9d | `ifgt` | 当栈顶 int 型数值大于 0 时跳转 |
| 0x9e | `ifle` | 当栈顶 int 型数值小于等于 0 时跳转 |
| 0x9f | `if_icmpeq` | 比较栈顶两 int 型数值大小，当结果等于 0 时跳转 |
| 0xa0 | `if_icmpne` | 比较栈顶两 int 型数值大小，当结果不等于 0 时跳转 |
| 0xa1 | `if_icmplt` | 比较栈顶两 int 型数值大小，当结果小于 0 时跳转 |
| 0xa2 | `if_icmpge` | 比较栈顶两 int 型数值大小，当结果大于等于 0 时跳转 |
| 0xa3 | `if_icmpgt` | 比较栈顶两 int 型数值大小，当结果大于 0 时跳转 |
| 0xa4 | `if_icmple` | 比较栈顶两 int 型数值大小，当结果小于等于 0 时跳转 |
| 0xa5 | `if_acmpeq` | 比较栈顶两引用型数值，当结果相等时跳转 |
| 0xa6 | `if_acmpne` | 比较栈顶两引用型数值，当结果不相等时跳转 |
| 0xa7 | `goto` | 无条件跳转 |
| 0xa8 | `jsr` | 跳转至指定 16 位 offset 位置，并将 jsr 下一条指令地址压入栈顶 |
| 0xa9 | `ret` | 返回至本地变量指定的 index 的指令位置（一般与 jsr, jsr_w 联合使用） |
| 0xaa | `tableswitch` | 用于 switch 条件跳转，case 值连续（可变长度指令） |
| 0xab | `lookupswitch` | 用于 switch 条件跳转，case 值不连续（可变长度指令） |

### 3.7 返回、字段访问、方法调用（0xac ~ 0xb9）

| 指令码 | 助记符 | 说明 |
| --- | --- | --- |
| 0xac | `ireturn` | 从当前方法返回 int |
| 0xad | `lreturn` | 从当前方法返回 long |
| 0xae | `freturn` | 从当前方法返回 float |
| 0xaf | `dreturn` | 从当前方法返回 double |
| 0xb0 | `areturn` | 从当前方法返回对象引用 |
| 0xb1 | `return` | 从当前方法返回 void |
| 0xb2 | `getstatic` | 获取指定类的静态域，并将其值压入栈顶 |
| 0xb3 | `putstatic` | 为指定的类的静态域赋值 |
| 0xb4 | `getfield` | 获取指定类的实例域，并将其值压入栈顶 |
| 0xb5 | `putfield` | 为指定的类的实例域赋值 |
| 0xb6 | `invokevirtual` | 调用实例方法 |
| 0xb7 | `invokespecial` | 调用超类构造方法，实例初始化方法，私有方法 |
| 0xb8 | `invokestatic` | 调用静态方法 |
| 0xb9 | `invokeinterface` | 调用接口方法 |

### 3.8 对象与数组（0xba ~ 0xc9）

| 指令码 | 助记符 | 说明 |
| --- | --- | --- |
| 0xba | `--`（原注为 `--`；自 Java 7 起该操作码为 `invokedynamic`，用于 lambda、`String` 拼接等动态调用点） | -- |
| 0xbb | `new` | 创建一个对象，并将其引用值压入栈顶 |
| 0xbc | `newarray` | 创建一个指定原始类型（如int, float, char…）的数组，并将其引用值压入栈顶 |
| 0xbd | `anewarray` | 创建一个引用型（如类，接口，数组）的数组，并将其引用值压入栈顶 |
| 0xbe | `arraylength` | 获得数组的长度值并压入栈顶 |
| 0xbf | `athrow` | 将栈顶的异常抛出 |
| 0xc0 | `checkcast` | 检验类型转换，检验未通过将抛出 ClassCastException |
| 0xc1 | `instanceof` | 检验对象是否是指定的类的实例，如果是将 1 压入栈顶，否则将 0 压入栈顶 |
| 0xc2 | `monitorenter` | 获得对象的锁，用于同步方法或同步块 |
| 0xc3 | `monitorexit` | 释放对象的锁，用于同步方法或同步块 |
| 0xc4 | `wide` | （原注"待补充"）扩展指令：使紧随其后的 `iload`/`fload`/`aload`/`lload`/`dload`/`istore`/`fstore`/`astore`/`lstore`/`dstore`/`ret` 使用 16 位局部变量索引，或使 `iinc` 使用 16 位索引与 16 位常量 |
| 0xc5 | `multianewarray` | 创建指定类型和指定维度的多维数组（执行该指令时，操作栈中必须包含各维度的长度值），并将其引用值压入栈顶 |
| 0xc6 | `ifnull` | 为 null 时跳转 |
| 0xc7 | `ifnonnull` | 不为 null 时跳转 |
| 0xc8 | `goto_w` | 无条件跳转（宽索引） |
| 0xc9 | `jsr_w` | 跳转至指定 32 位 offset 位置，并将 jsr_w 下一条指令地址压入栈顶 |

## 4. 典型示例：反汇编读字节码

### 4.1 准备一个示例类

```java
public class Demo {
    private int count;

    public int add(int a, int b) {
        int c = a + b;
        this.count = c;
        return c;
    }

    public static void main(String[] args) {
        Demo d = new Demo();
        System.out.println(d.add(1, 2));
    }
}
```

### 4.2 反汇编

```bash
javac Demo.java
javap -c -p -v Demo.class > Demo.txt
```

`Demo.txt` 中 `add` 方法的 Code 部分（**不同 JDK 版本输出格式可能略有差异**）：

```text
  public int add(int, int);
    descriptor: (II)I
    flags: (0x0001) ACC_PUBLIC
    Code:
      stack=2, locals=4, args_size=3
         0: iload_1
         1: iload_2
         2: iadd
         3: istore_3
         4: aload_0
         5: iload_3
         6: putfield      #2                  // Field count:I
         9: iload_3
        10: ireturn
      LineNumberTable:
        line 5: 0
        line 6: 4
        line 7: 9
      LocalVariableTable:
        Start  Length  Slot  Name   Signature
            0      11     0  this   LDemo;
            0      11     1     a   I
            0      11     2     b   I
            4       7     3     c   I
```

逐行解读：

| 偏移 | 指令 | 栈变化（栈顶在右） | 含义 |
| --- | --- | --- | --- |
| 0 | `iload_1` | `[] → [a]` | 取参数 a（slot 1） |
| 1 | `iload_2` | `[a] → [a, b]` | 取参数 b（slot 2） |
| 2 | `iadd` | `[a, b] → [c]` | 相加，结果压栈 |
| 3 | `istore_3` | `[c] → []` | 存入局部变量 c（slot 3） |
| 4 | `aload_0` | `[] → [this]` | 取 this（slot 0） |
| 5 | `iload_3` | `[this] → [this, c]` | 取 c |
| 6 | `putfield #2` | `[this, c] → []` | 给 this.count 赋值 |
| 9 | `iload_3` | `[] → [c]` | 取返回值 c |
| 10 | `ireturn` | `[c] → 弹出返回` | 返回 int |

注意几个关键点：

- `stack=2`：该方法最大操作数栈深度为 2（`iload_1` + `iload_2` 后栈上有两个值）。
- `locals=4`：局部变量表共 4 个 slot（this、a、b、c）。
- `args_size=3`：**实例方法**的参数个数含隐含的 `this`。
- `putfield` 的操作数 `#2` 是**常量池索引**，注释里的 `// Field count:I` 是 javap 帮我们解析出来的（`I` 表示 `int`）。
- `LineNumberTable` 把字节码偏移映射回源码行号，这是异常堆栈能打印行号的原因。
- `LocalVariableTable` 默认需要 `-g`（或 `-g:vars`）编译才生成，否则只有 slot 编号没有名字。

`main` 方法：

```text
  public static void main(java.lang.String[]);
    descriptor: ([Ljava/lang/String;)V
    flags: (0x0009) ACC_PUBLIC, ACC_STATIC
    Code:
      stack=3, locals=2, args_size=1
         0: new           #3                  // class Demo
         3: dup
         4: invokespecial #4                  // Method "<init>":()V
         7: astore_1
         8: getstatic     #5                  // Field java/lang/System.out:Ljava/io/PrintStream;
        11: aload_1
        12: iconst_1
        13: iconst_2
        14: invokevirtual #6                  // Method add:(II)I
        17: invokevirtual #7                  // Method java/io/PrintStream.println:(I)V
        20: return
```

看点：

- `new` + `dup` + `invokespecial <init>`：这是**所有 Java 对象创建的标准三连**。`new` 压入引用，`dup` 复制一份留给后面的 `astore_1`，`invokespecial` 用掉一份调用构造器。
- `getstatic #5`：取 `System.out` 静态字段。
- `iconst_1` / `iconst_2`：小整数用特化常量指令，不用 `bipush`。
- `invokevirtual #6` 调用 `add`，`#7` 调用 `println`。
- 偏移从 0 到 3 有跳跃，因为 `new` 带 2 字节操作数、`dup` 无操作数、`invokespecial` 带 2 字节——**指令长度不等导致偏移不连续**，这在读字节码时很常见。

`main` 执行的完整栈帧推演（操作数栈在右）：

```text
偏移  指令                 操作数栈                  局部变量表
 0:   new #3               [r]                       args=[arr]          ← 只分配内存，不调构造器
 3:   dup                  [r, r]                    args=[arr]          ← 留一份给 astore_1
 4:   invokespecial <init> [r]                       args=[arr]          ← 用掉一份调构造器
 7:   astore_1             []                        args=[arr], d=r     ← 引用存进 slot 1
 8:   getstatic #5         [out]                     同上                 ← 取 System.out
11:   aload_1              [out, r]                  同上
12:   iconst_1             [out, r, 1]               同上
13:   iconst_2             [out, r, 1, 2]            同上
14:   invokevirtual add    [out, 3]                  同上                 ← 压入新栈帧执行 add，返回值压回
17:   invokevirtual println []                        同上
20:   return               []                        同上                 ← void 方法用 return

方法调用时发生了什么：
  ┌── 调用者栈帧（main）──────────────────────────┐
  │ 局部变量表  |  操作数栈  [out, r, 1, 2]        │
  │             |  ↑ 实参已按序压栈                 │
  ├──────────────────────────────────────────────┤
  │ 被调用者栈帧（add）  ← 新建，压在调用者之上     │
  │   局部变量表: slot0=this, slot1=a, slot2=b     │
  │   操作数栈:  []  → iload_1/iload_2/iadd/istore_3 │
  │   返回地址: 15（main 中下一条指令）            │
  └──────────────────────────────────────────────┘
  add 执行 ireturn：弹出整个栈帧，把返回值 3 压回 main 的操作数栈
```

图解说明：

- `new` + `dup` + `invokespecial <init>` 是 Java 对象创建的固定三连：`new` 只分配内存，`dup` 留一份引用，`invokespecial` 才真正跑构造器。
- 方法调用前**实参必须先全部压栈**，被调用方法的局部变量表 slot 从 0 开始重新编号，所以 `add` 里的 `iload_1` 和 `main` 里的 `iload_1` 完全不是一回事。
- `invokevirtual` 会新建一个栈帧压到虚拟机栈上，`ireturn` 时整帧弹出、返回值压回调用者的操作数栈——这就是「栈式虚拟机天然支持嵌套调用与递归」的机制。
- 读字节码时把「偏移 + 指令 + 栈变化」三列对着看，比逐条查指令表快得多。

### 4.3 try-finally 的字节码

```java
public void demo() {
    try {
        System.out.println("body");
    } finally {
        System.out.println("finally");
    }
}
```

反汇编（简化）：

```text
   0: getstatic     #2    // System.out
   3: ldc           #3    // String body
   5: invokevirtual #4    // println
   8: getstatic     #2
  11: ldc           #5    // String finally
  13: invokevirtual #4
  16: return
  17: astore_1              // 异常路径：保存异常对象
  18: getstatic     #2
  21: ldc           #5    // String finally
  23: invokevirtual #4
  26: aload_1
  27: athrow                // 重新抛出

Exception table:
   from    to  target type
       0     8    17   any
```

可见：**finally 块被复制了两份**（正常路径一份、异常路径一份），异常表里 `type = any` 表示捕获所有异常。这正是"finally 一定会执行"的实现机制——**不是靠 `jsr`/`ret`，而是靠代码复制 + 异常表**。

异常表的查找与栈帧展开：

```mermaid
flowchart TD
    A["方法内抛出异常（或 athrow）"] --> B["拿当前 PC 去查本方法的 exception_table"]
    B --> C{"from ≤ PC < to<br/>且 type 匹配?"}
    C -->|命中| D["清空操作数栈<br/>把异常对象压栈"]
    D --> E["跳到 target 处的 handler"]
    E --> F{"handler 是 finally 的 any 分支?"}
    F -->|是| G["执行 finally 代码<br/>再 aload 异常对象 + athrow 重新抛出"]
    F -->|否| H["catch 块处理完毕<br/>正常往下走"]
    C -->|没命中| I["弹出当前栈帧<br/>回到调用者的 PC"]
    I --> J{"调用者还有栈帧吗?"}
    J -->|有| B
    J -->|没有| K["线程终止<br/>打印异常堆栈（靠 LineNumberTable）"]
```

图解说明：

- 异常表是一张**区间表**：`from`~`to` 是受保护的字节码偏移范围，`target` 是 handler 入口，`type` 是能捕获的异常类型。
- 找不到 handler 就**弹出当前栈帧**，到调用者栈帧里继续查——这条链就是异常堆栈里「at xxx」一行的来源。
- `type = any` 是 finally 的兜底：无论抛什么都能落到这份复制的 finally 代码上，执行完再 `athrow` 把异常原样抛回去。
- 堆栈能打印源码行号，靠的是 `LineNumberTable`（字节码偏移 → 源码行）的映射，而不是异常表。

异常处理的两种写法在字节码上的差别：

```text
try-finally（无 catch）           try-catch-finally
  正常路径: body → finally副本      try 范围: 0 ~ to
  异常路径: handler → finally副本   异常表有两行：
  异常表只有一行 type=any            type=具体异常 → catch 块
                                    type=any     → finally 兜底
  → finally 代码出现 2 次            → finally 代码出现 3 次
                                     （正常 + catch 末尾 + any 兜底）
```

图解说明：

- 每多一条能到达 finally 的路径，finally 的字节码就**多复制一份**——这就是 finally 块写得太长会显著增大 class 文件体积的原因。
- `try-catch-finally` 的异常表通常有两行：一行捕获具体异常进 catch，一行 `any` 兜底进 finally。
- 理解这一点就能解释一个常见现象：**finally 里写 `return` 会吞掉异常**——因为返回值已经压栈准备返回，异常被覆盖丢弃了。

## 5. 常见问题与注意事项

1. **`javap` 看到的是"编译结果"而非"运行行为"**：JIT 会重排、内联、消除大量字节码。排查性能问题不能只看字节码，要结合 `-XX:+PrintCompilation`、JIT 日志。

2. **`iload_0` 在实例方法里是 `this`，在静态方法里是第一个参数**：判断方法类型看 `flags` 里有没有 `ACC_STATIC`。

3. **slot 复用**：局部变量表按 slot 分配，离开作用域的变量 slot 会被后续变量复用，所以 `LocalVariableTable` 里 `Start` 列可能大于 0。

4. **`long`/`double` 占两个 slot**：因此 `lload_0` 实际取的是 slot 0 和 slot 1 两个位置，紧随其后的变量从 slot 2 开始。

5. **`iinc` 不操作操作数栈**：这是唯一直接修改局部变量的指令（`i++` 的实现），所以效率高。

6. **`i++` 与 `++i` 的字节码差异**：
   - `a = i++`：先 `iload_i` 压栈，再 `iinc`，再 `istore_a`——存入的是自增前的值。
   - `a = ++i`：先 `iinc`，再 `iload_i`，再 `istore_a`——存入的是自增后的值。
   单独作为语句时（`i++;`）两者生成的字节码完全相同。

`i++` / `++i` 的字节码对照（设 i 在 slot 1，a 在 slot 2）：

```text
a = i++;                          a = ++i;
  iload_1     // 先把 i 的旧值压栈     iinc 1, 1   // 先自增
  iinc 1, 1   // 再自增（不动栈）      iload_1     // 再把新值压栈
  istore_2    // 存入的是旧值          istore_2    // 存入的是新值

  局部变量表 [i=1] → [i=2]           局部变量表 [i=1] → [i=2]
  操作数栈   [1]  → []  → a=1        操作数栈   [2] → []  → a=2

关键点：iinc 直接改局部变量表，不经过操作数栈
  → 「先取值还是先自增」只取决于 iload 与 iinc 的先后顺序
  → 单独一条 i++; 时两者都只有 iinc 1, 1，字节码完全一样

顺带：for (int i = 0; i < n; i++) 的循环体字节码骨架
  iconst_0 / istore_1        ← 初始化
  iload_1 / iload_2 / if_icmpge → 跳出循环
  ...循环体...
  iinc 1, 1                  ← 自增（不压栈，比 istore 少一次出入栈）
  goto → 回到条件判断
```

图解说明：

- 差异的全部来源就是 `iload` 与 `iinc` 的**先后顺序**：`i++` 是「先读后加」，`++i` 是「先加后读」。
- `iinc` 是唯一直接修改局部变量表的指令，不走操作数栈，所以自增本身没有出入栈开销。
- 单独成语句时（`i++;`）两者编译结果完全相同，只有当**自增表达式本身的值被使用**（赋值、传参、比较）时才有区别。
- 这也是读字节码时判断「源码到底写的是 `i++` 还是 `++i`」的唯一可靠依据——变量名和行号都看不出来。

7. **`tableswitch` 与 `lookupswitch` 由编译器自动选**：case 值连续用 `tableswitch`（跳转表，O(1)），稀疏用 `lookupswitch`（二分，O(log n)）。`switch` 作用于 `String` 时会先比较 `hashCode()` 再 `equals()`，字节码会明显变长。

8. **`invokeinterface` 比 `invokevirtual` 略慢**：接口方法无法用虚方法表直接索引，需要查 itable。

9. **`monitorenter`/`monitorexit` 与 `synchronized`**：同步**方法**靠方法访问标志 `ACC_SYNCHRONIZED` 实现，字节码里没有 monitor 指令；同步**代码块**才用 `monitorenter`/`monitorexit`（并且编译器会生成异常表来保证异常时也能释放锁）。

10. **`jsr`/`ret` 基本见不到了**：JDK 6+ 的 javac 用异常表实现 finally，不再生成这三条指令。只有处理老版本字节码或某些字节码增强工具生成的代码时才会遇到。

11. **`wide` 只在索引超范围时出现**：方法局部变量超过 256 个 slot 时才会看到它。

12. **校验器限制**：单方法的操作数栈深度上限、局部变量 slot 上限（65535）、方法长度上限（65535 字节）都可能导致编译失败，报 `code too large` / `too many locals`。**具体上限以 JVM 规范为准。**

13. **不要手写字节码除非必要**：用 ASM / ByteBuddy / Javassist 等成熟库，它们会处理常量池、栈深度计算、校验等细节。

## 6. 原文勘误（保留原信息并标注更正）

原笔记存在若干拼写/排版错误，以下是识别与更正，**原条目已在上文表格中按规范名保留原写法并加注**：

| 原笔记写法 | 正确写法 | 说明 |
| --- | --- | --- |
| `iconst_ml` | `iconst_m1` | 字母 l 误作 数字 1，`m1` 表示 -1 |
| `dstor_` | `dstore_` | 漏字母 e |
| `is, ls, fs, ds` | `isub, lsub, fsub, dsub` | 减法指令被截断 |
| `if_icmpene` | `if_icmpne` | 多字母 e |
| `multianwarray` | `multianewarray` | 字母顺序错误 |
| `invokevirt l` | `invokevirtual` | 中间多了空格 |
| 移位列表 `ishl, lshr, iushr, lshl, lshr, lushr` | `ishl, lshl, ishr, lshr, iushr, lushr` | 原文顺序错乱且 `lshr` 重复出现两次 |
| `dup_xl`、`dup2_xl` | `dup_x1`、`dup2_x1` | 字母 l 误作 数字 1 |
| "调度对象的实便方法" | "调用对象的实例方法" | 错别字（实便 → 实例） |
| "创建类实便：new" | "创建类实例：new" | 同上 |
| "检相类实例或数组属性" | "检查类实例或数组属性" | 错别字（检相 → 检查） |

## 7. 小结

- `.class` 是 16 进制数据文件，用 `javap -c Demo.class > Demo.txt`（配合 `-p -v`）反汇编成可读文本。
- JVM 是**基于栈**的虚拟机：所有运算先压操作数栈再执行，指令本身通常不带操作数。
- 指令 = 1 字节操作码 + 0~多个操作数；因为只有 1 字节，所以有"窄/宽"成对指令（`ldc`/`ldc_w`、`goto`/`goto_w`）和 `wide` 扩展指令。
- 助记符**首字母表示类型**：`i`/`l`/`f`/`d`/`a`/`b`/`c`/`s`。
- 五大类指令：**操作数栈管理**、**运算与转换**、**条件转移**、**类与数组**、**方法调用与返回**。
- 五条 invoke 分工：`invokevirtual`（普通实例方法，动态分派）、`invokeinterface`（接口方法）、`invokespecial`（构造器/private/super，静态分派）、`invokestatic`（静态方法）、`invokedynamic`（lambda、动态调用点）。
- `new` 只分配内存，构造器由 `invokespecial <init>` 调用，所以"创建对象"在字节码里是 `new` + `dup` + `invokespecial` 三连。
- **finally 靠代码复制 + 异常表实现**（`type=any`），现代 javac 不再生成 `jsr`/`ret`。
- 读字节码的三个抓手：`stack=`/`locals=`/`args_size=` 判断方法形态，`LineNumberTable` 回溯源码行，`LocalVariableTable` 还原变量名（需 `-g`）。
- **所有指令语义以《Java 虚拟机规范》为准；`javap` 输出格式与细节随 JDK 版本变化，以具体版本为准。**

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
