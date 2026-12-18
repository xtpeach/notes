---
title: 指针函数与函数指针
notebook: 专业技能
section: JVM
source: OneNote 本地全文索引导出
---

# 指针函数与函数指针

> **一句话**：`int *f(int)` 声明的是**函数**（返回指针），`int (*f)(int)` 声明的是**指针**（指向函数）——只差一对括号，判断标准是「最内层那个标识符是什么类型」。

## 一、背景与两个基本定义

原文笔记只有两句结论，但这两句是 C/C++ 声明语法里最容易混淆的一组概念：

> - 指针函数声明的是一个函数，与一般的函数声明并无多大区别，唯一有区别的就是指针函数的返回是一个指针，而一般的函数声明所返回的则是普通变量类型。
> - 函数指针声明的是一个指针，只不过这个指针与一般的指针不同，一般的指针指向一个变量的内存地址，而函数指针则指向一个函数的首地址。

用一句话概括区别：**看"最内层的那个标识符"是什么类型**。

| 名称 | 声明的是 | 关键特征 | 示例 |
| --- | --- | --- | --- |
| 指针函数（function returning pointer） | **函数** | 返回值类型是指针 | `int *foo(int);` |
| 函数指针（pointer to function） | **指针** | 指针的基类型是函数 | `int (*foo)(int);` |

两者的语法差别只有一对括号，但含义天差地别。`int *foo(int);` 声明的是函数 `foo`，它接收一个 `int`，返回 `int *`；`int (*foo)(int);` 声明的是变量 `foo`，它是一个指针，指向"接收 `int`、返回 `int`"的那类函数。

为什么需要函数指针？因为在很多场景下，"调用哪个函数"要到**运行期**才能决定：排序函数需要一个比较策略、事件系统需要一个回调、解释器需要一个指令分发表、虚拟机需要一个已编译代码的入口。函数指针就是 C 语言提供的"把代码当数据传递"的机制。

## 二、核心概念：如何读懂复杂声明

### 2.1 右左法则（right-left rule）

读 C 声明的通用方法：**从标识符出发，先向右读（遇到右括号为止），再向左读（遇到左括号为止），反复交替，最后把类型说明符读掉。** 遇到 `*` 读作"指向……的指针"，遇到 `()` 读作"返回……的函数"，遇到 `[]` 读作"……的数组"。

以 `int (*fp)(int)` 为例：

1. 从 `fp` 出发，向右遇到 `)` 停下；
2. 向左遇到 `*`，读作"`fp` 是指针"；
3. 括号读完，向右遇到 `(int)`，读作"指向一个接收 `int` 的函数"；
4. 向左读掉 `int`，完整含义是：**`fp` 是指向"接收 `int`、返回 `int`"的函数的指针**。

```mermaid
flowchart TD
    A["拿到一个声明<br/>int (*fp)(int)"] --> B["从标识符 fp 出发"]
    B --> C{"向右看：遇到什么?"}
    C -->|"右括号 )"| D["被括号挡住，转向左"]
    C -->|"( 参数列表 )"| E["读作：fp 是函数"]
    C -->|"[ n ]"| F["读作：fp 是数组"]
    D --> G{"向左看"}
    G -->|"*"| H["读作：fp 是指针"]
    G -->|"类型名"| I["类型说明符读掉，读完"]
    H --> J["括号已读完，继续向右"]
    J --> K{"向右看"}
    K -->|"( 参数列表 )"| L["读作：指向一个接收这些参数的函数"]
    K -->|"[ n ]"| M["读作：指向一个元素为数组的指针"]
    L --> N["向左读掉 int → 返回 int"]
    N --> O["结论：fp 是指向『接收 int、返回 int』的函数的指针"]
    E --> P["再向左：* → 返回类型是指针<br/>= 指针函数"]
    F --> Q["再向左：* → 元素类型是指针<br/>= 指针数组"]
```

图解说明：

- 右左法则的**唯一起点是标识符**，不是最左边的类型名——这是大多数人读错声明的根源。
- `*` 永远读作「指向……的指针」，`()` 读作「返回……的函数」，`[]` 读作「……的数组」；三个符号决定一切。
- 括号的作用是**改变结合顺序**：有括号时 `*` 先和标识符结合（指针），无括号时标识符先和 `()` 结合（函数）。

### 2.2 四个必须分清的声明

```c
int  *f1(int);            /* 指针函数：f1 是函数，返回 int*            */
int (*f2)(int);           /* 函数指针：f2 是指针，指向 int(int)         */
int (*f3[5])(int);        /* 函数指针数组：f3 是数组，元素是函数指针    */
int *f4[5](int);          /* 非法：数组元素不能是函数类型              */
int (*f5(int))(int);      /* 指针函数：f5 是函数，返回"指向函数的指针" */
```

`f5` 比较绕：`f5` 先和 `(int)` 结合，说明它是函数；它的返回类型是 `int (*)(int)`，即函数指针。函数指针数组 `f3` 则是解释器、状态机、插件表的标准写法。

```text
用右左法则逐个拆解（从标识符出发，先右后左）

 int  *f1(int);
      │  └─ 向右遇到 (int) → f1 是函数，接收 int
      └── 向左遇到 *      → 返回类型是 int*        ⇒ 指针函数

 int (*f2)(int);
     ││
     │└─ 括号把 * 绑在 f2 上 → f2 是指针
     └─ 向右 (int)           → 指向接收 int 的函数
                              ⇒ 函数指针

 int (*f3[5])(int);
        │
        └─ 向右 [5] → f3 是数组（注意 [] 优先于 *）
           向左 *    → 元素是函数指针               ⇒ 函数指针数组

 int *f4[5](int);   ✗ 非法
        │  └─ 数组元素不能是函数类型

 int (*f5(int))(int);
        │ └─ 向右 (int) → f5 是函数，接收 int
        └─ 向左 *       → 返回值是指针
           外层 (int)   → 该指针指向「接收 int 返回 int」的函数
                          ⇒ 返回函数指针的函数

 记忆口诀：先看标识符右边有没有 ( 或 [，有就是函数/数组；
           左边有 * 且被括号保护，就是指针；否则 * 修饰的是返回值/元素类型
```

图解说明：

- 决定「是什么」的是**标识符最先结合的那个符号**：`()` → 函数，`[]` → 数组，`*`（被括号包住）→ 指针。
- `[]` 的优先级高于 `*`，所以 `int *f4[5]` 是「指针数组」而不是「数组指针」，这正是 `f3` 必须加括号的原因。
- 「返回函数指针的函数」`f5` 这类声明在工程里应一律用 `typedef` 拆开写，否则可读性极差。

### 2.3 函数指针的赋值与调用

```c
int add(int a, int b) { return a + b; }

int (*op)(int, int) = add;      /* 取函数名即得到函数地址；也可写 &add */
int (*op2)(int, int) = &add;    /* &add 与 add 在这里等价（函数类型例外规则） */
int r1 = op(2, 3);              /* 6，直接调用 */
int r2 = (*op)(2, 3);           /* 6，显式解引用调用，语义相同 */
```

C 标准规定：函数类型的表达式（函数名）**在任何语境下都会退化成指向该函数的指针**，所以 `add` 与 `&add` 得到的是同一个指针，`op(...)` 与 `(*op)(...)` 也是同一回事。但**声明语法没有退化规则**：`int (g)(int);` 声明的仍是函数而不是变量，赋值必须显式写成 `int (*g)(int)`。

函数指针的值，就是被指函数在代码段（text segment）的**入口地址**——这正对应原文说的"指向一个函数的首地址"。在存在 PLT/GOT 的平台上，链接器可能让指针指向一个跳板（thunk），由它再跳到真正实现，但对调用方而言透明。

### 2.4 用 typedef 简化

```c
typedef int (*BinOp)(int, int);   /* BinOp 现在是"函数指针类型" */

BinOp ops[4] = { add, sub, mul, div };
int r = ops[0](2, 3);             /* 6 */
```

`typedef` 是处理函数指针的实用武器，尤其当签名很长时。注意 `typedef` 与 `#define` 的区别：`#define BinOp int(*)(int)` 这种写法在声明多个变量时会出错（`BinOp a, b;` 展开后只有 `a` 是指针），所以应优先用 `typedef` 或 C++ 的 `using`。

## 三、详细用法与机制

### 3.1 回调（callback）

函数指针最经典的用途是回调：把"做什么"的决定权交给调用方。

```c
#include <stdio.h>

/* 遍历数组，对每个元素调用回调；回调返回非 0 表示提前终止 */
void for_each(const int *arr, size_t n, int (*visit)(int, void *), void *ctx)
{
    for (size_t i = 0; i < n; i++) {
        if (visit(arr[i], ctx) != 0) {
            return;
        }
    }
}

static int print_if_even(int v, void *ctx)
{
    int *count = (int *)ctx;
    if (v % 2 == 0) {
        printf("even: %d\n", v);
        (*count)++;
    }
    return 0;
}

int main(void)
{
    int data[] = { 1, 2, 3, 4, 5, 6 };
    int count = 0;
    for_each(data, sizeof(data) / sizeof(data[0]), print_if_even, &count);
    printf("total even = %d\n", count);
    return 0;
}
```

编译运行：

```bash
gcc -Wall -o callback_demo callback_demo.c
./callback_demo
```

输出：

```text
even: 2
even: 4
even: 6
total even = 3
```

`void *ctx`（上下文参数）是回调接口设计的惯例：它让回调函数在不带全局变量的情况下访问自己的状态，同时保持接口签名统一。

### 3.2 函数指针数组：指令分发表

数组 + 函数指针 = 查表驱动，典型应用是状态机与解释器：

```c
#include <stdio.h>

typedef void (*Handler)(const char *arg);

static void cmd_ping(const char *a)  { printf("pong %s\n", a ? a : ""); }
static void cmd_echo(const char *a)  { printf("echo %s\n", a ? a : ""); }
static void cmd_quit(const char *a)  { (void)a; printf("bye\n"); }

static void cmd_unknown(const char *a) { (void)a; printf("unknown command\n"); }

/* 指令名与处理函数的对应表 */
static struct { const char *name; Handler h; } table[] = {
    { "ping", cmd_ping }, { "echo", cmd_echo }, { "quit", cmd_quit }
};

static Handler lookup(const char *name)
{
    for (size_t i = 0; i < sizeof(table) / sizeof(table[0]); i++) {
        if (strcmp(table[i].name, name) == 0) return table[i].h;
    }
    return cmd_unknown;
}

int main(void)
{
    const char *cmds[] = { "ping", "hello", "echo", "world", "quit" };
    for (size_t i = 0; i < 5; i++) {
        Handler h = lookup(cmds[i]);
        h("arg");          /* 间接调用 */
    }
    return 0;
}
```

输出：

```text
pong arg
unknown command
echo arg
unknown command
bye
```

这个结构正是 **JVM 解释器 dispatch table** 的简化版：字节码 opcode 作为下标，表里放"该 opcode 对应的处理代码入口"。本目录《中间语言翻译》那篇里"把字节码逐条翻译成 C 程序"的做法，在实现上就是一张函数指针表加上间接跳转。区别只在性能优化：HotSpot 用模板解释器把"表 + 跳转"进一步固化成机器码，避免逐条指令的中央分发。

### 3.3 标准库里的函数指针：`qsort`

`qsort` 是函数指针最常见的现成用例：

```c
#include <stdio.h>
#include <stdlib.h>

static int cmp_int_asc(const void *p, const void *q)
{
    int a = *(const int *)p;
    int b = *(const int *)q;
    return (a > b) - (a < b);        /* 避免 a-b 的溢出风险 */
}

static int cmp_int_desc(const void *p, const void *q)
{
    return -cmp_int_asc(p, q);
}

int main(void)
{
    int data[] = { 5, 3, 9, 1, 7 };
    size_t n = sizeof(data) / sizeof(data[0]);

    qsort(data, n, sizeof(int), cmp_int_asc);
    for (size_t i = 0; i < n; i++) printf("%d ", data[i]);
    printf("\n");                    /* 1 3 5 7 9 */

    qsort(data, n, sizeof(int), cmp_int_desc);
    for (size_t i = 0; i < n; i++) printf("%d ", data[i]);
    printf("\n");                    /* 9 7 5 3 1 */
    return 0;
}
```

输出：

```text
1 3 5 7 9
9 7 5 3 1
```

注意事项：

- 比较函数返回**负数 / 0 / 正数**表示小于 / 等于 / 大于，不要直接 `return a - b`（`int` 极值时会溢出）；
- `qsort` 不保证稳定排序，需要稳定排序时用 `qsort_r`（GNU/BSD 扩展）或自己实现；
- 参数必须是 `const void *`，内部自行转换，避免别名问题。

### 3.4 C++ 中的扩展

C++ 在 C 函数指针之上做了几层扩展：

```cpp
#include <functional>
#include <iostream>
#include <vector>

struct Adder {
    int base;
    int add(int v) const { return base + v; }
    static int twice(int v) { return v * 2; }
};

int main()
{
    // 1) 普通函数指针
    int (*f)(int) = &Adder::twice;
    std::cout << f(21) << "\n";                     // 42

    // 2) 成员函数指针：语法多一个类名和一个 &
    int (Adder::*m)(int) const = &Adder::add;
    Adder a{10};
    std::cout << (a.*m)(5) << "\n";                  // 15
    Adder *pa = &a;
    std::cout << (pa->*m)(5) << "\n";                // 15

    // 3) std::function：可容纳函数指针、lambda、仿函数、成员函数绑定
    std::function<int(int)> g = [](int v) { return v + 1; };
    std::function<int(int)> h = std::bind(&Adder::add, Adder{100}, std::placeholders::_1);
    std::cout << g(1) << " " << h(1) << "\n";        // 2 101

    // 4) 作为算法参数
    std::vector<int> v{3, 1, 2};
    std::sort(v.begin(), v.end(), [](int x, int y) { return x < y; });
    std::cout << v[0] << v[1] << v[2] << "\n";       // 123
    return 0;
}
```

要点：

- **成员函数指针不是普通函数指针**：它需要额外携带"对象上下文"，因此类型不同（`int (Adder::*)(int) const` vs `int (*)(int)`），不能互相转换；调用语法是 `obj.*p` / `ptr->*p`，或用 `std::bind`/`std::mem_fn` 绑定对象。
- **`std::function` 是类型擦除容器**：可以统一持有可调用对象，代价是一次间接调用与可能的堆分配（多数实现对小对象用小缓冲优化）；它本身不是函数指针。
- **lambda 表达式**在"不捕获或只捕获可转为捕获副本"的场景下可以转换为函数指针（无捕获 lambda 可隐式转换为函数指针），捕获了变量则不行。

### 3.5 与 JVM 的关系：Java 里有没有函数指针

Java 语言层面**没有函数指针**，但"指向可执行入口"这个概念以其他形式存在：

1. **字节码层面的调用指令**：`invokevirtual`/`invokespecial`/`invokestatic`/`invokeinterface`/`invokedynamic`，本质都是"到某个入口地址取指"，由虚拟机完成解析。`invokeinterface` 走接口方法表（itable），`invokevirtual` 走虚方法表（vtable）——这就是 Java 版的"函数指针表"。
2. **JIT 编译产物**：JIT 把热点方法编译成机器码后，调用点通过内部指针直接跳到已编译代码。HotSpot 为了让间接调用也能内联，会在调用点记录"上次实际接收者类型"，这叫**内联缓存（inline cache）**；C/C++ 里的函数指针调用在编译器看来是"不可见目标"，通常无法内联，这是两者性能差异的一个来源。
3. **方法句柄（MethodHandle，Java 7 起）**：这是 JVM 规范里"可调用入口"的一等公民。
   ```java
   import java.lang.invoke.MethodHandle;
   import java.lang.invoke.MethodHandles;
   import java.lang.invoke.MethodType;

   public class MhDemo {
       public static int twice(int v) { return v * 2; }

       public static void main(String[] args) throws Throwable {
           MethodHandles.Lookup lookup = MethodHandles.lookup();
           MethodType type = MethodType.methodType(int.class, int.class);
           MethodHandle mh = lookup.findStatic(MhDemo.class, "twice", type);
           int r = (int) mh.invokeExact(21);      // invokeExact 要求实参与声明类型严格一致
           System.out.println(r);                   // 42
       }
   }
   ```
   `MethodHandle` 在语义上最接近函数指针：它是"类型化的、可直接调用的入口"，并且 JVM 会尽力把它内联、使其性能接近直接调用。此外 `java.lang.invoke.LambdaMetafactory` 正是借助 `invokedynamic` 把 lambda 与方法引用转换成底层实现，`StringConcatFactory` 也用同一机制实现字符串拼接。
4. **Native 层**：JNI 的 `RegisterNatives` 把 Java 方法与 C/C++ 函数指针绑定；`dlsym`/`GetProcAddress` 动态加载的符号也是函数指针。

```mermaid
flowchart LR
    subgraph C["C / C++ 世界"]
        C1["函数指针<br/>int (*fp)(int)"]
        C2["指向代码段入口地址"]
        C3["类型 = 返回值 + 参数列表<br/>（+ 调用约定）"]
        C4["编译期目标未知<br/>无法内联"]
        C1 --> C2 --> C3 --> C4
    end
    subgraph J["JVM 世界"]
        J1["MethodHandle<br/>类型化的可调用入口"]
        J2["vtable / itable<br/>虚方法表 / 接口方法表"]
        J3["invokedynamic<br/>运行时绑定调用点"]
        J4["JIT 内联缓存<br/>部分弥补无法内联"]
        J1 --> J4
        J2 --> J4
        J3 --> J4
    end
    C2 -.->|"同一件事的两端<br/>入口地址 + 修改 IP"| J2
    C1 -.->|"语义最接近"| J1
    C4 -.->|"JVM 用内联缓存缓解"| J4
```

图解说明：

- Java 语言层没有函数指针，但「指向可执行入口」这个概念在 JVM 里以**方法句柄、虚方法表、invokedynamic** 三种形式存在。
- `MethodHandle` 在语义上最接近函数指针，差别是它**带类型信息**，JVM 会尽力内联它。
- C 的函数指针表要手工维护，JVM 的 vtable/itable 由虚拟机自动维护并优化——这也是「C 手工多态」与「Java 多态」的本质区别。

### 3.6 用结构体 + 函数指针实现"多态"与插件表

C 语言没有虚函数，但"结构体 + 函数指针"就是手工版的虚方法表：把一组操作（接口）放进结构体，不同实现填入不同的函数指针，上层代码只面向接口编程。

```c
#include <stdio.h>
#include <string.h>

/* 接口：一组操作 */
typedef struct {
    const char *name;
    void (*open)(void *ctx);
    int  (*read)(void *ctx, char *buf, int n);
    void (*close)(void *ctx);
} Storage;

/* 实现一：内存存储 */
static char mem_data[] = "hello from memory";
static int  mem_pos = 0;

static void mem_open(void *ctx) { (void)ctx; mem_pos = 0; }
static int  mem_read(void *ctx, char *buf, int n)
{
    (void)ctx;
    int left = (int)strlen(mem_data) - mem_pos;
    if (left <= 0) return 0;
    int take = left < n ? left : n;
    memcpy(buf, mem_data + mem_pos, (size_t)take);
    mem_pos += take;
    return take;
}
static void mem_close(void *ctx) { (void)ctx; }

static const Storage MEM_STORAGE = { "memory", mem_open, mem_read, mem_close };

/* 实现二：什么都不做的空实现（也可换成文件、网络实现） */
static void null_open(void *ctx)  { (void)ctx; }
static int  null_read(void *ctx, char *buf, int n) { (void)ctx; (void)buf; (void)n; return 0; }
static void null_close(void *ctx) { (void)ctx; }

static const Storage NULL_STORAGE = { "null", null_open, null_read, null_close };

/* 面向接口的通用逻辑，不关心具体实现 */
static void dump(const Storage *s)
{
    char buf[32] = {0};
    s->open(NULL);
    int n = s->read(NULL, buf, (int)sizeof(buf) - 1);
    printf("[%s] read %d bytes: %s\n", s->name, n, buf);
    s->close(NULL);
}

int main(void)
{
    const Storage *all[] = { &MEM_STORAGE, &NULL_STORAGE };
    for (size_t i = 0; i < sizeof(all) / sizeof(all[0]); i++) {
        dump(all[i]);
    }
    return 0;
}
```

编译运行：

```bash
gcc -Wall -o plugin_demo plugin_demo.c
./plugin_demo
```

输出：

```text
[memory] read 17 bytes: hello from memory
[null] read 0 bytes:
```

这是插件机制、驱动抽象层、日志后端（logback 那种"门面 + 实现"）的通用写法，在 JVM 里对应的就是接口方法表（itable）——`invokeinterface` 通过接口方法表找到实现类的方法入口。差别是 JVM 的表由虚拟机自动维护与优化，而 C 里要手工维护。

### 3.7 间接调用的性能代价

函数指针调用意味着**目标在编译期未知**，编译器无法：

- 内联被调函数（看不到函数体）；
- 做常量传播、循环不变量外提等跨越调用的优化；
- 提前完成分支预测与指令布局。

```mermaid
flowchart TD
    A["调用点 call *%rax（函数指针）"] --> B["编译期：目标未知<br/>看不到函数体"]
    B --> C["无法内联"]
    B --> D["无法常量传播 / 循环不变量外提"]
    B --> E["无法提前做指令布局与分支预测"]
    C --> F["运行期：间接跳转<br/>目标由寄存器决定"]
    F --> G["分支预测器猜错 → 流水线冲刷"]
    G --> H["热点路径上比直接调用慢一档"]
    I["JIT 的补救：内联缓存"] --> J{"调用点记录的上次接收者类型<br/>与本次一致?"}
    J -->|命中| K["直接跳到（并内联）该实现"]
    J -->|未命中| L["退回一次虚表查找<br/>并更新缓存"]
    K --> M["接近直接调用的性能"]
```

图解说明：

- 间接调用的代价不在「多一次寻址」，而在**编译器看不到目标**：内联、常量传播、指令布局全部失效。
- 缓解思路只有两条：**把间接调用移出热点循环**（循环外取一次），或**按类型分流后直接调用**（手工内联缓存）。
- HotSpot 的内联缓存正是「按类型分流」的自动化版本：命中时直接跳到并内联该实现，未命中才走虚表。

因此在热点路径上，函数指针调用通常比直接调用慢一个档次。工程上的缓解办法：

1. **在循环外做一次间接调用**，把结果存下来，避免在循环体内反复间接调用；
2. **按类型分流**：用 `switch` 或 `if` 判断少数几种热类型，再直接调用（相当于手工内联缓存）；
3. **用宏或 `static inline` 消除间接层**，代价是失去运行期灵活性；
4. **C++ 用模板参数或 `std::function` + lambda**，让编译器在实例化时把间接层消掉；
5. **注意指令缓存与分支预测**：分发表如果很大且访问模式无规律，缓存未命中会成为主要开销，解释器场景尤其明显。

JIT 编译器的做法正是第 2 条的自动化：HotSpot 在虚方法调用点维护**内联缓存**，记录最近实际接收者的类型，命中时直接跳到（并内联）该实现，未命中才退回一次虚表查找。

## 四、常见问题与注意事项

1. **声明语法写错是最常见的问题。** `int *f(int)` 和 `int (*f)(int)` 只差括号。写函数指针时，括号必须存在。声明函数指针数组时括号更不能省。
2. **签名必须完全匹配。** 函数指针类型由"返回类型 + 参数类型列表（含调用约定、`const`、`noexcept`、变参）"共同决定。类型不匹配的赋值在 C 中需要显式转换，且转换后的调用是**未定义行为**（UB），可能造成栈失衡或参数错乱。特别注意 Windows x86 上 `__cdecl` 与 `__stdcall` 混用会破坏栈平衡。
3. **不要把函数指针与数据指针混用。** C 标准没有保证 `void *` 与函数指针可以互相转换（POSIX 允许，但标准不保证）。正确做法是保留原函数指针类型，或通过 `uintptr_t` 这类整型做中转（同样依赖实现）。
4. **空指针与野指针。** 函数指针为 `NULL` 时调用会直接崩溃；动态加载场景下必须检查 `dlsym`/`GetProcAddress` 的返回值。指向已卸载动态库的函数指针同样是野指针。
5. **可变参数函数不能做函数指针类型匹配的转换。** `int (*)(const char *, ...)` 与 `int (*)(const char *)` 是不同类型。
6. **`qsort` 的比较函数不要直接相减。** 溢出是真实存在的 bug（`INT_MAX - (-1)` 会回绕）。
7. **性能考虑。** 间接调用无法被编译器内联与常量传播，可能成为热点路径的瓶颈；此时可用模板、宏、内联函数或"消除间接层"的办法优化。JVM 的 JIT 则靠内联缓存与类型推测部分弥补这一缺陷。
8. **现代 C/C++ 优先用更高层的抽象。** C++ 中优先 `std::function`、`std::bind`、`std::mem_fn`、lambda；C 中优先 `typedef` + 函数指针表。函数指针是"能不用就不用，必须用时一定用对"的工具。
9. **安全性。** 从外部输入构造函数指针（如插件表由配置驱动）要严格校验来源；攻击者若能控制函数指针的值，就等于能劫持控制流。

## 五、小结

- **指针函数**是"返回指针的函数"，声明的是一个函数；**函数指针**是"指向函数的指针"，声明的是一个指针，指向函数的首地址。
- 读复杂声明用**右左法则**：从标识符出发，先右后左交替；`()` 是函数，`[]` 是数组，`*` 是指针。
- 函数名在表达式中会退化为函数指针，所以 `f` 与 `&f`、`fp(...)` 与 `(*fp)(...)` 等价；但声明语法不会退化。
- 三大典型用法：**回调**（把行为交给调用方）、**函数指针数组**（分发表，解释器与状态机的核心）、**标准库算法参数**（`qsort`、`bsearch`）。
- C++ 额外提供成员函数指针（需对象上下文）、`std::function`、`std::bind`、lambda；Java 侧对应的是方法句柄（`MethodHandle`）、虚方法表/接口方法表、`invokedynamic` 与 JIT 内联缓存。
- 函数指针在机器层面的本质是"把某个地址写入程序计数器"——这与《中间语言翻译》那篇里的 CS:IP 是同一件事的两种视角。

## 相关笔记

- [class文件中的各组成字段简单说明](class-file-fields.md)
- [gc 参数设置](gc-parameters.md)
- [jvm内存划分](jvm-memory-layout.md)
- [jvm参数设置](jvm-parameters.md)
- [jvm类运行机制](jvm-class-loading.md)
