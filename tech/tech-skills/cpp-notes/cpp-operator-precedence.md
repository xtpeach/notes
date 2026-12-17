---
title: C++<运算符优先级>
notebook: 专业技能
section: C++
source: OneNote 本地全文索引导出
---

# C++<运算符优先级>

> **一句话**：C++ 的优先级表比 C 多出 `::`、`.*`/`->*`、`throw` 三层，还多了一列「能否重载」——**重载不改优先级、不改结合性、不改操作数个数，但会改掉短路求值**，这是 C++ 独有的坑。

C++<运算符优先级>

## 一、背景与是什么

C++ 在 C 的运算符体系之上**新增了一大批运算符**（作用域解析 `::`、成员指针 `.*` / `->*`、动态内存 `new` / `delete`、四种显式类型转换、`typeid`、`throw` 等），同时引入了**运算符重载（operator overloading）**——程序员可以为自己定义的类赋予 `+`、`[]`、`()`、`->`、`<<` 等运算符的新含义。

这两点决定了 C++ 的优先级表与 C 有三处本质区别：

1. **层级划分更细**：常见划分是 18 个 Group（C 语言通常说 15 级），且 `::` 与 `.*`/`->*` 是 C 完全没有的独立层级。
2. **表中带有“是否可重载（Overloadable）”一列**：这是 C 完全没有的概念。能否重载决定了哪些运算符的行为**可以被用户改写**，因而也决定了“优先级表在什么意义上是可靠的”。
3. **存在“关键字形式的替代拼写”**：`and`、`or`、`not`、`bitand`、`compl`、`xor`、`bitor`、`and_eq`、`or_eq`、`xor_eq`、`not_eq`。它们是**完全等价的运算符**（不是宏），因此优先级与原符号完全相同。

```mermaid
mindmap
  root(("C++ 相对 C 的<br/>运算符变化"))
    新增层级
      Group 1 "::" 作用域解析
        优先级最高
        无结合性
        不可重载
      Group 4 ".*" 与 "->*"
        成员指针访问
        C 中不存在
        .* 不可重载 / ->* 可重载
      Group 17 throw
        位于赋值之后 逗号之前
        不可重载
    新增成员
      Group 2 四个命名转换
        static_cast
        dynamic_cast
        const_cast
        reinterpret_cast
      Group 2 typeid
      Group 3 new / delete / new[] / delete[]
    新增维度
      可重载性 Overloadable
        改变的是行为 不是分组
        重载 && || , 会丢短路
      替代拼写
        and or not
        bitand xor bitor
        and_eq or_eq xor_eq not_eq
        与符号完全等价 优先级相同
```

图解说明：

- 三大「新增层级」（`::` / `.*`·`->*` / `throw`）是 C 表里完全没有的，也是 C++ 表格通常标 18 组而 C 标 15 级的主要原因。
- 「可重载性」是 C++ 独有的维度：它决定运算符的**行为**能否被改写，但**永远不会改变优先级与结合性**。
- 替代拼写是**关键字级运算符**而非宏，所以它们的优先级与对应符号逐格相同，写 `a and b` 与 `a && b` 完全等价。
- 读 C++ 表达式时先问「这个运算符被重载了吗」：如果重载了，`&&` 不再短路、`a << b` 可能是在输出而不是移位。

原始笔记中的表格（Operator / Description / Example / Overloadable）完整保留如下：

| Group | Operator | Description | Example | Overloadable |
| --- | --- | --- | --- | --- |
| Group 1（no associativity） | `::` | Scope resolution operator | `Class::age = 2;` | NO |
| Group 2 | `()` | Function call | `isdigit('1')` | YES |
| Group 2 | `()` | Member initalization | `c_tor(int x, int y) : _x(x), _y(y*10){};` | YES |
| Group 2 | `[]` | Array access | `array[4] = 2;` | YES |
| Group 2 | `->` | Member access from a pointer | `ptr->age = 34;` | YES |
| Group 2 | `.` | Member access from an object | `obj.age = 34;` | NO |
| Group 2 | `++` | Post-increment | `for( int i = 0; i < 10; i++ ) cout << i;` | YES |
| Group 2 | `--` | Post-decrement | `for( int i = 10; i > 0; i-- ) cout << i;` | YES |
| Group 2 | `const_cast` | Special cast | `const_cast<type_to>(type_from);` | NO |
| Group 2 | `dynamic_cast` | Special cast | `dynamic_cast<type_to>(type_from);` | NO |
| Group 2 | `static_cast` | Special cast | `static_cast<type_to>(type_from);` | NO |
| Group 2 | `reinterpret_cast` | Special cast | `reinterpret_cast<type_to>(type_from);` | NO |
| Group 2 | `typeid` | Runtime type information | `cout << typeid(var).name();` / `cout << typeid(type).name();` | NO |
| Group 3（right-to-left associativity） | `!` | Logical negation | `if( !done ) …` | YES |
| Group 3 | `not` | Alternate spelling for `!` | | |
| Group 3 | `~` | Bitwise complement | `flags = ~flags;` | YES |
| Group 3 | `compl` | Alternate spelling for `~` | | |
| Group 3 | `++` | Pre-increment | `for( i = 0; i < 10; ++i ) cout << i;` | YES |
| Group 3 | `--` | Pre-decrement | `for( i = 10; i > 0; --i ) cout << i;` | YES |
| Group 3 | `-` | Unary minus | `int i = -1;` | YES |
| Group 3 | `+` | Unary plus | `int i = +1;` | YES |
| Group 3 | `*` | Dereference | `int data = *intPtr;` | YES |
| Group 3 | `&` | Address of | `int *intPtr = &data;` | YES |
| Group 3 | `new` | Dynamic memory allocation | `long *pVar = new long;` / `MyClass *ptr = new MyClass(args);` | YES |
| Group 3 | `new []` | Dynamic memory allocation of array | `long *array = new long[n];` | YES |
| Group 3 | `delete` | Deallocating the memory | `delete pVar;` | YES |
| Group 3 | `delete []` | Deallocating the memory of array | `delete [] array;` | YES |
| Group 3 | `(type)` | Cast to a given type | `int i = (int) floatNum;` | YES |
| Group 3 | `sizeof` | Return size of an object or type | `int size = sizeof floatNum;` / `int size = sizeof(float);` | NO |
| Group 4 | `->*` | Member pointer selector | `ptr->*var = 24;` | YES |
| Group 4 | `.*` | Member object selector | `obj.*var = 24;` | NO |
| Group 5 | `*` | Multiplication | `int i = 2 * 4;` | YES |
| Group 5 | `/` | Division | `float f = 10.0 / 3.0;` | YES |
| Group 5 | `%` | Modulus | `int rem = 4 % 3;` | YES |
| Group 6 | `+` | Addition | `int i = 2 + 3;` | YES |
| Group 6 | `-` | Subtraction | `int i = 5 - 1;` | YES |
| Group 7 | `<<` | Bitwise shift left | `int flags = 33 << 1;` | YES |
| Group 7 | `>>` | Bitwise shift right | `int flags = 33 >> 1;` | YES |
| Group 8 | `<` | Comparison less-than | `if( i < 42 ) …` | YES |
| Group 8 | `<=` | Comparison less-than-or-equal-to | `if( i <= 42 )` | YES |
| Group 8 | `>` | Comparison greater-than | `if( i > 42 ) …` | YES |
| Group 8 | `>=` | Comparison greater-than-or-equal-to | `if( i >= 42 )` | YES |
| Group 9 | `==` | Comparison equal-to | `if( i == 42 )` | YES |
| Group 9 | `eq` | Alternate spelling for `==` | | |
| Group 9 | `!=` | Comparison not-equal-to | `if( i != 42 ) …` | YES |
| Group 9 | `not_eq` | Alternate spelling for `!=` | | |
| Group 10 | `&` | Bitwise AND | `flags = flags & 42;` | YES |
| Group 10 | `bitand` | Alternate spelling for `&` | | |
| Group 11 | `^` | Bitwise exclusive OR (XOR) | `flags = flags ^ 42;` | YES |
| Group 11 | `xor` | Alternate spelling for `^` | | |
| Group 12 | `|` | Bitwise inclusive (normal) OR | `flags = flags \| 42;` | YES |
| Group 12 | `bitor` | Alternate spelling for `\|` | | |
| Group 13 | `&&` | Logical AND | `if( conditionA && conditionB ) …` | YES |
| Group 13 | `and` | Alternate spelling for `&&` | | |
| Group 14 | `\|\|` | Logical OR | `if( conditionA \|\| conditionB )` | YES |
| Group 14 | `or` | Alternate spelling for `\|\|` | | |
| Group 15（right-to-left associativity） | `? :` | Ternary conditional (if-then-else) | `int i = (a > b) ? a : b;` | NO |
| Group 16（right-to-left associativity） | `=` | Assignment operator | `int a = b;` | YES |
| Group 16 | `+=` | Increment and assign | `a += 3;` | YES |
| Group 16 | `-=` | Decrement and assign | `b -= 4;` | YES |
| Group 16 | `*=` | Multiply and assign | `a *= 5;` | YES |
| Group 16 | `/=` | Divide and assign | `a /= 2;` | YES |
| Group 16 | `%=` | Modulo and assign | `a %= 3;` | YES |
| Group 16 | `&=` | Bitwise AND and assign | `flags &= new_flags;` | YES |
| Group 16 | `and_eq` | Alternate spelling for `&=` | | |
| Group 16 | `^=` | Bitwise exclusive or (XOR) and assign | `flags ^= new_flags;` | YES |
| Group 16 | `xor_eq` | Alternate spelling for `^=` | | |
| Group 16 | `\|=` | Bitwise normal OR and assign | `flags \|= new_flags;` | YES |
| Group 16 | `or_eq` | Alternate spelling for `\|=` | | |
| Group 16 | `<<=` | Bitwise shift left and assign | `flags <<= 2;` | YES |
| Group 16 | `>>=` | Bitwise shift right and assign | `flags >>= 2;` | YES |
| Group 17 | `throw` | throw exception | `throw EClass("Message");` | NO |
| Group 18 | `,` | Sequential evaluation operator | `for( i = 0, j = 0; i < 10; i++, j++ ) …` | YES |

> 说明：原始导出中 `typeid` 一行的示例被写成了 HTML 实体 `cout &laquo; typeid(var).name();`，其真实意图是 `cout << typeid(var).name();`，上表已按此还原。原表中的 `eq` 是 `==` 的替代拼写（标准替代拼写中对应 `==` 的是 `eq`）；`eq`/`not_eq` 等替代拼写没有单独示例，原表即留空。
>
> 原表把 `()`（Member initalization，成员初始化列表）列在 Group 2 并标注可重载，这是常见的旧表格写法：初始化列表写在构造函数形参表之后，语法上位于 `()` 之后，属于**初始化阶段**而非普通表达式求值，因此它并不真正参与表达式的优先级运算；`:` 在此处的用法是初始化列表语法，不是作用域解析运算符。`sizeof`、`typeid`、四个 `*_cast` 在现代 C++ 中是**运算符/关键字**，其中 `sizeof` 在 C++11 起还可以用于**求值上下文**（`sizeof(expr)` 不求值，但参数包展开 `sizeof...(Args)` 需要类型信息）。

## 二、核心概念与原理

### 2.1 优先级与结合性（与 C 相同的部分）

C++ 完整保留了 C 的分组规则：

- 后缀 > 前缀单目 > 乘除模 > 加减 > 移位 > 关系 > 相等 > 按位与 > 按位异或 > 按位或 > 逻辑与 > 逻辑或 > 条件 > 赋值 > 逗号。
- 左结合为主，只有前缀单目（Group 3）、条件（Group 15）、赋值（Group 16）是右结合。
- `::` **无结合性**：因为 `a::b::c` 本身不合法（`::` 的左右操作数分别是**类型名/命名空间名**与**标识符**，不会连续出现），所以标准规定它没有结合性。

### 2.2 “优先级只管分组，不管求值顺序”在 C++ 里更重要

C++17 起引入了**求值顺序规则**（P0145）：在 `a.f(b)` 中，`a` 先于 `b` 求值；在 `a << b` 中，`a` 先于 `b` 求值；在 `a = b` 中，`b` 先于 `a` 求值；赋值表达式的**右操作数先于左操作数**求值。这些规则与 C++17 之前不同，**跨标准版本的差异需要以具体编译器与 `-std=` 选项为准**。但 `f() + g()` 中 `f` 与 `g` 的先后仍**未被指定**。

### 2.3 运算符重载带来的“隐藏陷阱”

重载**不改变优先级，也不改变结合性和操作数个数**。所以：

- 重载 `&&`、`||` 会**失去短路求值**：重载后的 `a && b` 是一次函数调用，实参必须全部求值，因此 `if (p != nullptr && p->ok)` 在 `p` 是重载了 `&&` 的类对象时**不再安全**。
- 重载 `&&` / `||` / `,` 会失去**确定的求值顺序**（虽然 C++17 对内建运算符规定了顺序，但对重载版本的实参求值顺序仍不保证）。
- `operator,` 被重载后，模板实参列表或函数实参中的逗号会变成函数调用，可能引发意外行为，所以**不建议重载 `,`**（Google / LLVM 风格指南均明确反对）。
- 重载 `operator&&`/`operator||` 同样被主流风格指南明确反对。

不可重载的运算符（表中标 NO 的）：`::`、`.`、`.*`、`?:`、`sizeof`、`typeid`、`const_cast`/`dynamic_cast`/`static_cast`/`reinterpret_cast`、`throw`。其中 `->` 可以重载但**必须返回指针或另一个重载了 `->` 的对象**（链式 `operator->`），这是 C++ 的重要特性。

## 三、详细用法与机制（分小节）

### 3.1 Group 1：`::` 作用域解析

`::` 优先级最高、无结合性、无左结合/右结合之分：

```cpp
Class::age = 2;          // 静态成员或命名空间限定
::global_func();         // 全局作用域（不带前缀时为全局限定）
namespace A { int v; }
A::v = 10;               // 命名空间成员
struct B { static int c; };
int B::c = 0;            // 类外定义静态成员
```

在 `Class::age = 2` 这类表达式中，`::` 先把左边解析为类型/命名空间，右边是成员名，因此不可能出现 `a::b::c` 的连续结合。

### 3.2 Group 2：后缀运算符、函数调用、下标、成员访问与转换

- `()` 有三种含义：函数调用 `isdigit('1')`、**函数对象调用**（重载 `operator()` 的仿函数）、以及构造/初始化列表 `c_tor(int x, int y) : _x(x), _y(y*10) {}`。
- `[]` 下标：重载为 `T& operator[](std::size_t)`；C++23 起支持**多维下标** `a[i, j]`（以具体编译器与标准版本为准）。
- `.` 不可重载，`->` 可以重载；`obj.age` 与 `ptr->age` 优先级相同且左结合。
- 后缀 `++`/`--` 在 Group 2，**优先级高于** Group 3 的前缀形式。因此 `*p++` 是 `*(p++)`，与 C 一致。
- 四个转换运算符优先级同为 Group 2，但**它们是编译期或运行期的类型转换操作**，语法形如 `static_cast<int>(x)`，其中 `<>` 部分不是模板实参列表。
- `typeid` 返回 `std::type_info`；`typeid(var).name()` 的返回值是**实现定义的字符串**（GCC/Clang 返回 mangled 名，MSVC 返回较友好的名称），不能依赖其格式做跨平台逻辑。

### 3.3 Group 3：前缀单目、`new`/`delete`、C 风格转换、`sizeof`

- 前缀 `++`/`--` 返回**引用**（一般返回 `T&`），后缀返回**值**（`T`）。所以 `++(++i)` 合法，而 `(i++)++` 非法。
- `new` / `new[]` / `delete` / `delete[]` 可重载（`operator new`、`operator delete`），但**必须成对使用**：`new[]` 对应 `delete[]`，混用是未定义行为。
- `(type)` C 风格转换在 C++ 中**功能过强**：它会按 `static_cast` → `const_cast` → `reinterpret_cast` 的顺序尝试，因此难以读懂并可能绕过类型检查。C++ 代码中建议优先使用 `static_cast`（值转换/上行转换）、`dynamic_cast`（带运行期检查的下行转换，需多态类型）、`const_cast`（仅去 const）、`reinterpret_cast`（位级重新解释，最危险）。
- `sizeof` 不可重载。`sizeof(float)` 是类型大小，`sizeof floatNum` 是对象大小；`sizeof` 的结果是 `std::size_t`。C++ 中 `sizeof` 不求值，但**在 `sizeof...(Args)` 中涉及参数包展开**。

### 3.4 Group 4：成员指针 `.*` 与 `->*`

这是 C++ 独有、C 中不存在的层级：

```cpp
struct S { int a; void f(int) {} };
int S::*pm = &S::a;          // 指向成员的指针（数据成员）
void (S::*pf)(int) = &S::f;  // 指向成员函数的指针

S obj{1};
S* p = &obj;

obj.*pm = 2;                 // 对象 + 数据成员指针
p->*pm = 3;                  // 指针 + 数据成员指针
(obj.*pf)(5);                // 对象 + 成员函数指针
(p->*pf)(6);                  // 指针 + 成员函数指针
```

`.*` 不可重载，`->*` 可以重载。它们的优先级低于单目运算符、高于乘除，这使得 `p->*pm = 24`（原表示例）解析为 `(p->*pm) = 24`，而无需额外括号。

### 3.5 Group 5～7：乘除模、加减、移位（含流插入/提取）

- `* / %` > `+ -` > `<< >>`，层级与 C 一致。
- **关键差异**：`<<` 与 `>>` 在 C++ 中还被重载为**流插入/提取**：`cout << i`、`cin >> x`。它们的优先级同样低于加减，因此 `cout << a + b` 会输出 `a + b` 的结果（符合预期）；但 `cout << a & b` 会被解析为 `(cout << a) & b`，因为 `<<` 高于 `&`——这是 C++ 中最容易踩的坑，必须写成 `cout << (a & b)`。
- 另外 `cout << a << b` 是**左结合**的，因此等价于 `(cout << a) << b`，这正是链式输出的基础。

### 3.6 Group 8～9：关系与相等

- `<` `<=` `>` `>=` 高于 `==` `!=`。
- C++ 中 `if (a < b < c)` 是**语法合法**的，但语义是 `(a < b) < c`，即把布尔值（0/1）与 `c` 比较，通常不是本意。
- 替代拼写 `eq` / `not_eq` 与 `==` / `!=` 完全等价，优先级相同。

### 3.7 Group 10～14：位运算与逻辑运算

`&` > `^` > `|` > `&&` > `||`，与 C 相同。因此 `a & b == c` 仍是 `a & (b == c)`，`a | b && c` 仍是 `a | (b && c)`。

替代拼写 `bitand`、`xor`、`bitor`、`and`、`or` 是**关键字级运算符**（不是宏），在 `<iso646.h>` 早已被 C++ 吸收为语言的一部分，`#include <ciso646>` 在现代 C++ 中是空操作。

### 3.8 Group 15～18：条件、赋值、`throw`、逗号

- `?:` 右结合、不可重载。它的两个分支在 C++ 中会做**条件表达式类型统一**（可能是左值），赋值给同一类型时才会合法。
- 赋值族右结合，`a = b = c` 合法；`a += b += c` 也合法（但通常不建议连写）。
- `throw` 的优先级排在赋值之后、逗号之前，不可重载。
- `,` 优先级最低，可重载但不建议。

## 四、典型示例

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <memory>

struct Node {
    int value = 0;
    Node* next = nullptr;
};

int main()
{
    // 1. 移位低于加法（与 C 相同的陷阱）
    std::cout << "1 << 2 + 3 = " << (1 << 2 + 3) << "\n";        // 32

    // 2. << 高于 &，流插入必须加括号
    int a = 0b110, b = 0b011;
    std::cout << "a & b = " << (a & b) << "\n";                  // 2
    std::cout << "a & b == 2 ? " << ((a & b) == 2) << "\n";      // 1

    // 3. 链式 << 依赖左结合
    std::cout << "x=" << 1 << ", y=" << 2 << "\n";               // x=1, y=2

    // 4. *p++ 等价于 *(p++)（后缀优先级高于前缀）
    Node n3{3, nullptr};
    Node n2{2, &n3};
    Node n1{1, &n2};
    Node* p = &n1;
    std::cout << (*p++).value << " -> " << p->value << "\n";     // 1 -> 2

    // 5. 关系高于相等：a < b == c 是 (a < b) == c
    int x = 1, y = 2, z = 1;
    std::cout << std::boolalpha
              << "(x < y == z) = " << (x < y == z) << "\n";      // true

    // 6. 条件运算符右结合
    int m = x > y ? x : y > z ? y : z;
    std::cout << "m = " << m << "\n";                            // 2

    // 7. 赋值右结合
    int i, j;
    i = j = 5;
    std::cout << "i=" << i << ", j=" << j << "\n";               // i=5, j=5

    // 8. 逗号运算符从左到右，取最后一个值
    int k = (std::cout << "comma\n", 10, 20);
    std::cout << "k = " << k << "\n";                            // 20

    // 9. new/delete 必须成对
    long* arr = new long[3]{1, 2, 3};
    std::cout << "arr[2] = " << arr[2] << "\n";                  // 3
    delete[] arr;

    // 10. 智能指针重载 -> ，但 && 仍是内建语义（不会短路在重载版本上）
    auto sp = std::make_unique<Node>();
    sp->value = 42;
    std::cout << "sp->value = " << sp->value << "\n";            // 42

    return 0;
}
```

输出：

```text
1 << 2 + 3 = 32
a & b = 2
a & b == 2 ? 1
x=1, y=2
1 -> 2
(x < y == z) = true
m = 2
i=5, j=5
comma
k = 20
arr[2] = 3
sp->value = 42
```

运算符重载示例（展示重载不改优先级、也不改短路语义）：

```cpp
#include <iostream>
#include <stdexcept>

struct Vec2 {
    double x = 0, y = 0;

    // 二元 + ，优先级仍为 Group 6，左结合
    Vec2 operator+(const Vec2& o) const { return {x + o.x, y + o.y}; }

    // 下标运算符必须是成员函数
    double& operator[](std::size_t i) {
        if (i == 0) return x;
        if (i == 1) return y;
        throw std::out_of_range("index");
    }

    // 前缀 ++ 返回引用
    Vec2& operator++() { ++x; ++y; return *this; }

    // 后缀 ++ 多一个 int 形参作区分，返回值
    Vec2 operator++(int) { Vec2 old = *this; ++x; ++y; return old; }

    // 函数调用运算符：仿函数
    double operator()() const { return x * x + y * y; }
};

std::ostream& operator<<(std::ostream& os, const Vec2& v)
{
    return os << "(" << v.x << ", " << v.y << ")";
}

int main()
{
    Vec2 a{1, 2}, b{3, 4};
    Vec2 c = a + b;                 // (4, 6)
    std::cout << c << "\n";
    std::cout << "a[1] = " << a[1] << "\n";      // 2
    Vec2 before = a++;               // 后缀：先返回旧值
    std::cout << before << ", " << a << "\n";    // (1, 2), (2, 3)
    std::cout << "len2(a) = " << a() << "\n";    // 13
    return 0;
}
```

输出：

```text
(4, 6)
a[1] = 2
(1, 2), (2, 3)
len2(a) = 13
```

## 五、常见问题与注意事项

1. **`cout << a & b` 不加括号**：`<<`（Group 7）高于 `&`（Group 10），必须写成 `cout << (a & b)`。
2. **`a < b < c` 误用**：合法但几乎总是 bug，写成 `a < b && b < c`。C++20 起引入了 `<=>`（三路比较）运算符，其优先级与关系运算符同级，**以具体编译器与标准版本为准**。
3. **重载 `&&` / `||` / `,`**：会丢失短路与求值顺序保证，几乎总是坏主意。
4. **`new[]` 配 `delete`**：未定义行为；优先使用 `std::vector`、`std::unique_ptr`、`std::make_unique` 等 RAII 手段。
5. **C 风格转换 `(type)`**：功能过强、难以审查。优先使用四个命名转换；尤其不要用 `(T*)` 替代 `static_cast` / `reinterpret_cast`。
6. **`typeid(...).name()`**：返回实现定义的名称，跨编译器不一致，不要用于序列化、哈希或逻辑判断；需要稳定名称时用 `type_index` 或自定义映射。
7. **默认实参中的逗号**：`f(a, b)` 中的逗号是分隔符，不是运算符；但 `f((a, b))` 括号内是逗号运算符，只传一个实参。
8. **`sizeof` 返回 `std::size_t`**：与有符号数比较会触发无符号提升（与 C 相同的陷阱）。
9. **`.` 不能重载而 `->` 可以**：自定义智能指针/迭代器通过 `operator->` 提供成员访问。
10. **求值顺序随标准版本变化**：C++17 之前 `i = i++` 属未定义行为；C++17 起有了更明确的规则，但仍**不应依赖**在同一表达式中既读又写同一对象。
11. **不同资料表格分组数不同**：18 组、16 组、15 级都存在，差别主要在于是否把 `::`/`.*` 单独列出、是否把后缀与单目合并。判断依据是标准的分组规则，而非编号。
12. **编译器告警是重要防线**：使用 `-Wall -Wextra -Wparentheses`（GCC/Clang）或 `/W4`（MSVC），能自动提示可疑的优先级写法。

## 六、反直觉优先级速查表（高频踩坑合集）

| 表达式写法 | 直觉以为 | 实际等价 | 正确写法 |
|---|---|---|---|
| `x & 1 == 0` | `(x & 1) == 0` | `x & (1 == 0)` → 恒为 0 | `(x & 1) == 0` |
| `1 << k + 1` | `(1 << k) + 1` | `1 << (k + 1)` | `(1 << k) + 1` |
| `x & 3 == 2` | `(x & 3) == 2` | `x & (3 == 2)` → 恒为 0 | `(x & 3) == 2` |
| `a \|\| b && c` | `(a \|\| b) && c` | `a \|\| (b && c)` | 按需加括号 |
| `*p.f` | `(*p).f` | `*(p.f)` | `(*p).f` 或 `p->f` |
| `cout << a > b` | 输出比较结果 | `(cout << a) > b`，语义错误 | `cout << (a > b)` |
| `sizeof x + 1` | `sizeof(x + 1)` | `(sizeof x) + 1` | `sizeof(x + 1)` |

这张表值得贴在显示器旁边：位运算与相等判断、移位与加减的相对位置，几乎年年都能坑到新人与旧人。记忆总纲是一条从「贴得最紧」到「最松散」的链——**后缀/成员访问 → 单目 → 乘除模 → 加减 → 移位 → 关系 → 相等 → 位与 → 位异或 → 位或 → 逻辑与 → 逻辑或 → 三目 → 赋值 → 逗号**；结合方向上只有单目、三目、赋值三类是右到左。

读表达式训练（判断实际语义，答案在注释里）：

```cpp
int a = 1, b = 2, c = 3;
int x1 = a + b << c;        // (a+b)<<c = 3<<3 = 24
int x2 = a & b == c;        // a & (b==c) = 1 & 0 = 0 —— 典型反直觉
int x3 = a < b < c;         // (a<b)<c = 1<3 = 1 —— 连续比较合法但通常错误
int x4 = a = b = c;         // 右结合赋值，三者都为 3
int x5 = a, b, c;           // 声明变量！不是逗号运算符表达式
bool y1 = a++ || ++b;       // 短路：a++ 为真(1)，++b 不执行，b 仍是 2
```

`x3` 一行尤其值得记住：数学里的 `1 < b < 3` 在 C++ 中不是「b 介于 1 和 3 之间」，而是两次比较的链式组合，区间判断必须写成 `1 < b && b < 3`。

## 七、小结

- C++ 优先级表常见划分 18 组，比 C 多出 `::`（Group 1，无结合性）、`.*`/`->*`（Group 4）、`throw`（Group 17），并把四种命名转换、`typeid`、后缀 `++`/`--` 归入 Group 2。
- 可重载性是 C++ 独有的一列：`::`、`.`、`.*`、`?:`、`sizeof`、`typeid`、`throw` 与四个 `*_cast` **不可重载**，其余大多可以。
- 重载**不改变优先级、结合性与操作数个数**；重载 `&&`、`||`、`,` 会丢失短路与求值顺序保证。
- `<<` / `>>` 在 C++ 中兼任流插入/提取，优先级与移位相同（Group 7），低于加减、高于比较和位运算 —— 一切表达式输出都请加括号。
- 成员指针 `.*` / `->*` 是 C 中不存在的层级，是 C++ 表与 C 表最容易忽略的差异。
- 替代拼写（`and`/`or`/`not`/`bitand`/`compl`/`xor`/`bitor`/`and_eq`/`or_eq`/`xor_eq`/`not_eq`/`eq`）与对应符号**完全等价**，优先级相同。
- 求值顺序、C++20 `<=>`、C++23 多维下标等细节**以具体标准版本与编译器为准**。

## 相关笔记

- 无（本主题暂无其他笔记）
