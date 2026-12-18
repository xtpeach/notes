---
title: java并发内存模型以及内存操作规则（八种原子操作）
notebook: 专业技能
section: Java
source: OneNote 本地全文索引导出
---

# java并发内存模型以及内存操作规则（八种原子操作）

> **一句话**：JMM 把共享变量放主内存、每个线程一份工作内存，用八种原子操作描述读写过程；可见性靠 `volatile`/`synchronized` 约束，推理代码则用 happens-before。

## 1. 背景：为什么需要内存模型

写单线程程序时，我们默认「代码怎么写，变量就怎么变」。但一旦引入多线程，这个直觉就失效了，原因有三：

1. **编译器优化**：JIT 会做指令重排、寄存器缓存、公共子表达式消除等优化，只要不影响单线程内的语义即可。
2. **CPU 缓存与写缓冲**：现代 CPU 有多级缓存（L1/L2/L3）和 store buffer，一个线程写入的值可能很久才真正落到主存／对其他核可见。
3. **硬件本身不保证可见性与有序性**：x86 有较强的内存模型（TSO），ARM 相对更弱，同一段代码在不同架构上可能表现不同。

为了让 Java 程序「一次编写，到处运行」在并发场景下也成立，必须在语言层面定义一套**与平台无关的抽象规则**——这套规则就是 **Java 内存模型（Java Memory Model，简称 JMM）**。JMM 屏蔽了底层硬件差异，规定了多线程下共享变量的读写语义。

从「写的代码」到「别的线程看到什么」，中间隔了三层不确定性：

```mermaid
flowchart TD
    SRC["你写的 Java 源码<br/>a = 1; flag = true;"] --> JIT["① 编译器优化<br/>JIT 指令重排 / 寄存器缓存<br/>只保证单线程 as-if-serial"]
    JIT --> CPU["② CPU 缓存与写缓冲<br/>L1 / L2 / L3 + store buffer<br/>写入可能迟迟不落到主存"]
    CPU --> HW["③ 硬件内存模型差异<br/>x86 TSO 较强，ARM 较弱<br/>同一段代码表现可能不同"]
    HW --> OTHER["其他线程实际看到的值<br/>可能是旧值、可能是乱序结果"]
    OTHER --> Q["所以需要 JMM：<br/>在语言层面定义与平台无关的读写语义"]
    Q --> R1["约束 1：可见性<br/>一个线程的写入何时对别人可见"]
    Q --> R2["约束 2：有序性<br/>哪些重排必须被禁止"]
    Q --> R3["约束 3：原子性<br/>哪些操作不可分割"]
```

图解说明：

- 三层不确定性层层叠加：编译器重排、CPU 缓存、硬件模型差异，任何一层都可能让「我以为的顺序」与「别人看到的顺序」不一致。
- 编译器的优化前提是「单线程语义不变」，它完全有权把变量提升到寄存器、调整语句顺序。
- x86 的强内存模型掩盖了很多问题，但 ARM/POWER 上同样的代码可能暴露出来——这就是为什么不能靠「在我机器上跑对了」来判断并发正确性。
- JMM 的价值就是把这三层抽象掉，只留下**可观察行为**层面的规则（可见性、有序性、原子性）。



需要强调：JMM 是一个**规范层面的抽象模型**，不是某个具体实现的内存布局。HotSpot 的实现细节（TLAB、逃逸分析、寄存器分配等）可以与抽象模型不同，但必须保证可观察行为与模型一致。

## 2. 主内存与工作内存

Java 内存模型中规定了所有变量都存贮到**主内存**（如虚拟机物理内存中的一部分）中。每一个线程都有一个自己的**工作内存**（如 CPU 中的高速缓存）。线程中的工作内存保存了该线程使用到的变量的主内存的副本拷贝。线程对变量的所有操作（读取、赋值等）必须在该线程的工作内存中进行。不同线程之间无法直接访问对方工作内存中变量。线程间变量的值传递均需要通过主内存来完成。

用一张示意关系来概括：

```
        线程 A                          线程 B
   ┌──────────────┐                ┌──────────────┐
   │  工作内存 A   │                │  工作内存 B   │
   │  变量副本 x'  │                │  变量副本 x'' │
   │  ↕ use/assign│                │  ↕ use/assign│
   │  执行引擎     │                │  执行引擎     │
   └──────┬───────┘                └──────┬───────┘
          │ read/load            store/write
          ↓                               ↑
   ┌──────────────────────────────────────────────┐
   │                 主内存                        │
   │             共享变量 x、flag …                │
   │              lock / unlock                    │
   └──────────────────────────────────────────────┘
```

几个必须澄清的概念：

- **主内存**对应 JMM 规范里的抽象共享存储，物理上大致对应「堆中的对象实例、静态字段、数组元素」等共享数据区域。
- **工作内存**对应每线程私有的抽象存储，物理上大致对应「CPU 寄存器、CPU 缓存、store buffer」。JMM 规范里工作内存还包含「局部变量表」的概念，局部变量不会出现在主内存中，因此天然线程私有、不存在可见性问题。
- 「副本拷贝」是逻辑意义上的说法：实际实现中并不一定真的拷贝一份，可能只是缓存行、也可能是寄存器里的临时值。

## 3. 八种原子操作

关于主内存与工作内存之间的交互协议，即一个变量如何从主内存拷贝到工作内存、如何从工作内存同步到主内存中的实现细节，Java 内存模型定义了 8 种操作来完成。**这 8 种操作每一种都是原子操作**（不可再分、不可被打断）。8 种操作如下：

**lock（锁定）**：作用于主内存，它把一个变量标记为一条线程独占状态；

**read（读取）**：作用于主内存，它把变量值从主内存传送到线程的工作内存中，以便随后的 load 动作使用；

**load（载入）**：作用于工作内存，它把 read 操作的值放入工作内存中的变量副本中；

**use（使用）**：作用于工作内存，它把工作内存中的值传递给执行引擎，每当虚拟机遇到一个需要使用这个变量的指令时候，将会执行这个动作；

**assign（赋值）**：作用于工作内存，它把从执行引擎获取的值赋值给工作内存中的变量，每当虚拟机遇到一个给变量赋值的指令时候，执行该操作；

**store（存储）**：作用于工作内存，它把工作内存中的一个变量传送给主内存中，以备随后的 write 操作使用；

**write（写入）**：作用于主内存，它把 store 传送值放到主内存中的变量中。

**unlock（解锁）**：作用于主内存，它将一个处于锁定状态的变量释放出来，释放后的变量才能够被其他线程锁定。

八个操作的分工与数据流向：

```mermaid
flowchart LR
    subgraph WM["线程工作内存"]
        direction TB
        COPY["变量副本 x'"]
        ENG["执行引擎<br/>（字节码指令）"]
    end
    subgraph MM["主内存"]
        direction TB
        VAR["共享变量 x"]
    end
    VAR -->|read 传送| COPY
    COPY -->|load 落地到副本| COPY
    COPY -->|use 交给引擎| ENG
    ENG -->|assign 写回副本| COPY
    COPY -->|store 传送| VAR
    VAR -->|write 落地到变量| VAR
    VAR -.lock 标记独占.-> VAR
    VAR -.unlock 释放.-> VAR
```

图解说明：

- 读路径固定为 `read → load → use`，写路径固定为 `assign → store → write`，两条路径方向相反、不可混用。
- `read`/`store` 只是**传送**动作，真正落地到变量上的是 `load`/`write`，这是最容易记混的一点。
- `use`/`assign` 发生在工作内存与执行引擎之间，是唯一与「计算」相关的两个操作。
- `lock`/`unlock` 作用于主内存的变量本身，它们标记独占状态，是 `synchronized` 可见性的理论落点。

按作用位置与数据流向归类：

| 作用位置 | 操作 | 方向 | 配对关系 |
| --- | --- | --- | --- |
| 主内存 | lock | — | 与 unlock 配对，标记独占 |
| 主内存 | read | 主内存 → 工作内存（传送） | 后续必有 load |
| 工作内存 | load | 接收 read 的值，写入变量副本 | 与 read 成对 |
| 工作内存 | use | 变量副本 → 执行引擎 | — |
| 工作内存 | assign | 执行引擎 → 变量副本 | — |
| 工作内存 | store | 工作内存 → 主内存（传送） | 后续必有 write |
| 主内存 | write | 接收 store 的值，写入主内存变量 | 与 store 成对 |
| 主内存 | unlock | — | 与 lock 配对，释放独占 |

读路径是 `read → load → use`，写路径是 `assign → store → write`，互斥由 `lock`／`unlock` 表达。注意 `read`/`store` 只是「传送」动作，真正落地到变量上的是 `load`/`write`。

## 4. 执行八种操作必须满足的规则

Java 内存模型还规定了执行上述 8 种基本操作时必须满足如下规则：

**1、不允许 read 和 load、store 和 write 操作之一单独出现**（即不允许一个变量从主存读取了但是工作内存不接受，或者从工作内存发起回写了但是主存不接受的情况），以上两个操作必须按顺序执行，但没有保证必须连续执行，也就是说，read 与 load 之间、store 与 write 之间是可插入其他指令的。

**2、不允许一个线程丢弃它的最近的 assign 操作**，即变量在工作内存中改变了之后必须把该变化同步回主内存。

**3、不允许一个线程无原因地（没有发生过任何 assign 操作）把数据从线程的工作内存同步回主内存中。**

**4、一个新的变量只能从主内存中「诞生」**，不允许在工作内存中直接使用一个未被初始化（load 或 assign）的变量，换句话说就是对一个变量实施 use 和 store 操作之前，必须先执行过了 assign 和 load 操作。

**5、一个变量在同一个时刻只允许一条线程对其执行 lock 操作**，但 lock 操作可以被同一个条线程重复执行多次，多次执行 lock 后，只有执行相同次数的 unlock 操作，变量才会被解锁。

**6、如果对一个变量执行 lock 操作，将会清空工作内存中此变量的值**，在执行引擎使用这个变量前，需要重新执行 load 或 assign 操作初始化变量的值。

**7、如果一个变量实现没有被 lock 操作锁定，则不允许对它执行 unlock 操作**，也不允许去 unlock 一个被其他线程锁定的变量。

**8、对一个变量执行 unlock 操作之前，必须先把此变量同步回主内存（执行 store 和 write 操作）。**

这八条规则可以归纳为四类约束：

- **配对性**（规则 1）：传送与落地必须成对，且顺序固定。
- **不丢不重**（规则 2、3）：写出去的必须落地，没写过的不许凭空回写。这两条保证了「工作内存不会比主内存更新」或「主内存不会莫名被旧值覆盖」。
- **先初始化后使用**（规则 4）：堵住了「读到未定义值」的路径。
- **锁的互斥与可见性**（规则 5~8）：锁可重入、lock 会清空工作内存、unlock 前必须回写。规则 6 与规则 8 一起构成了「加锁后一定读到最新值、释放锁前一定把修改写回」的保证——这正是 `synchronized` 可见性的理论依据。

八条规则归到四类约束之后，记忆负担会小很多：

```mermaid
mindmap
  root((JMM 八条规则))
    配对性
      规则1 read 与 load 必须成对
      规则1 store 与 write 必须成对
      顺序固定但允许中间插入其他指令
    不丢不重
      规则2 assign 后必须同步回主内存
      规则3 没 assign 过不许回写
      效果：工作内存不会比主内存旧
    先初始化后使用
      规则4 变量只能从主内存诞生
      规则4 use/store 前必须 load 或 assign 过
      效果：堵住读到未定义值
    锁的互斥与可见性
      规则5 同一时刻只允许一条线程 lock
      规则5 lock 可重入，unlock 次数要匹配
      规则6 lock 会清空工作内存中的副本
      规则7 未锁定不许 unlock
      规则8 unlock 前必须 store+write 回写
```

图解说明：

- 前三类约束管的是**单个线程的读写合法性**，第四类才是跨线程的互斥与可见性。
- 规则 6 与规则 8 是一对：`lock` 清空副本保证「加锁后读到最新值」，`unlock` 前回写保证「修改对下一个持锁者可见」。
- 规则 6 + 规则 8 合起来就是 `synchronized` 可见性的完整推导链，不需要额外机制。
- 规则 1 的「顺序固定但不必连续」常被误读成「read 和 load 之间不能有别的操作」，实际上插入其他指令是允许的。

## 5. 从八种操作看单线程读写

把上面的操作串起来，一次最简单的读操作是：

```java
int a = shared;   // 字节码大致：getstatic/getfield
```

对应的 JMM 动作序列是：

```
read(shared)  →  load(shared)  →  use(shared)
```

一次最简单的写操作：

```java
shared = 42;    // 字节码大致：putstatic/putfield
```

对应的动作序列是：

```
assign(shared)  →  store(shared)  →  write(shared)
```

在没有同步原语介入的情况下，JMM 只要求单线程内部「as-if-serial」（结果与按程序顺序执行一致），**并不保证 `store/write` 何时对其他线程可见**。也就是说，光靠这八种操作的规定，并不能推出「线程 A 写完之后线程 B 立刻读到新值」。可见性问题必须由 `volatile`、`synchronized`、`final`、原子类等机制来约束——它们通过禁止特定的重排与缓存长期驻留来达到目的。

## 6. 典型示例：可见性问题与修复

### 6.1 复现可见性问题

```java
public class VisibilityDemo {
    private static boolean stop = false;      // 不加 volatile 时可能永不结束
    private static int counter = 0;

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            long n = 0;
            while (!stop) {        // 工作内存里一直缓存着 stop 的旧值 false
                n++;
            }
            counter = (int) Math.min(n, Integer.MAX_VALUE);
            System.out.println("worker 结束，循环次数 = " + n);
        });
        worker.start();

        Thread.sleep(1000);
        stop = true;               // 主线程执行 assign → store → write
        System.out.println("main 已设置 stop = true");
        worker.join(3000);
        System.out.println("worker 状态 = " + worker.getState());
    }
}
```

输出说明：在没有 `volatile` 的情况下，worker 线程极可能一直不结束，`worker 状态 = RUNNABLE`。原因是 JIT 把 `stop` 提升到寄存器（相当于重复 `use` 而不再 `read`/`load`），主线程的修改对它不可见。这就是典型的「读到过期值」。

把这段代码里两个线程的动作按时间线摊开：

```mermaid
sequenceDiagram
    participant M as main 线程
    participant WM as 主内存（stop / counter）
    participant W as worker 线程
    W->>WM: read(stop) → load → use
    WM-->>W: stop = false（副本留在工作内存）
    Note over W: 循环开始：JIT 把 stop 提升到寄存器<br/>不再重复 read/load
    W->>W: use(stop) 一直是 false，n++ 无限循环
    M->>M: sleep 1s
    M->>WM: assign → store → write：stop = true
    Note over WM: 主内存里的值已经变了
    M--xW: worker 的工作内存里仍是旧值 false<br/>（没有同步原语，无人通知它）
    Note over W: worker 永远读不到 true，循环不结束<br/>状态保持 RUNNABLE
```

图解说明：

- 关键在第 2 步：JIT 认为 `stop` 在循环里不变，于是把它提升到寄存器，相当于只做 `use` 而不再 `read`/`load`。
- main 线程确实完成了 `assign → store → write`，主内存的值是新的——**但没人规定 worker 什么时候重新去读**。
- 这就是「读到过期值」：不是写入丢失，而是读取方一直用自己工作内存里的旧副本。
- `sleep` 不会让缓存刷新，延长时间只是降低了复现概率，不能当作同步手段。

用 ASCII 表达同一条链路会更直观：

```text
  线程 main                    主内存                线程 worker
  ┌──────────┐            ┌──────────┐          ┌──────────────┐
  │ stop=true│──assign───►│          │          │ 寄存器/缓存   │
  │          │──store────►│ stop=true│          │ stop=false   │
  │          │──write────►│          │          │（旧副本，一直用）│
  └──────────┘            └──────────┘          └──────────────┘
       │                        │                      │
       │  写入完成              │  没有同步原语         │  永不重新 read
       └────────────────────────┴──────────────────────┘
                     worker 永远看不到 true

  加 volatile 之后：
   写方：assign → store → write 后插入屏障，强制立即刷出
   读方：use 之前必须重新 read → load，不许用旧副本
   ⇒ worker 立刻读到 true，循环正常结束
```

图解说明：

- ASCII 图里最重要的信息是「**没有同步原语就没有通知**」——写入方不知道谁在读，读取方不知道值已变。
- `volatile` 做的正是补上这条通知链：写方强制刷出，读方强制重读。
- 可见性问题与「写入是否成功」无关，main 线程的写入是成功的，问题出在读取方用旧副本。
- 这也是为什么「加个 sleep 等一等」不靠谱：它不改变缓存刷新规则，只是碰运气。

### 6.2 用 volatile 修复

```java
private static volatile boolean stop = false;
```

`volatile` 在 JMM 层面的语义可以粗略理解为：

- 写操作：`assign → store → write` 之后对其他线程立即可见（实现上通过插入内存屏障，禁止把写缓存起来）。
- 读操作：`use` 之前必须重新 `read`/`load`，不允许使用工作内存中的旧副本。
- 同时禁止与 volatile 变量读写相关的指令重排。

给 `stop` 加上 `volatile` 后，程序会在 1 秒左右正常结束，输出类似 `worker 结束，循环次数 = 1000000000`（具体数值随机器而异）。

注意：`volatile` **只保证可见性与有序性，不保证复合操作的原子性**。`counter++` 这样的「读-改-写」即使加了 `volatile` 仍然是线程不安全的，需要用 `AtomicInteger` 或加锁。

### 6.3 八种操作与锁

```java
public class LockDemo {
    private int shared = 0;

    public synchronized void inc() {   // monitorenter ≈ lock（规则 6：清空工作内存中的副本）
        shared = shared + 1;           // read → load → use → assign → store → write
    }                                  // monitorexit ≈ unlock（规则 8：必须先同步回主内存）
}
```

`synchronized` 的进入对应 lock、退出对应 unlock。规则 6 保证加锁后看到的是最新值，规则 8 保证解锁前修改已回写，于是「一个线程在锁内做的修改，对下一个获得同一把锁的线程一定可见」。

## 7. happens-before：JMM 的实用视角

八种操作与八条规则是 JMM 的底层定义，但直接拿它推理代码很繁琐。JMM 提供了更上层的表达方式——**happens-before** 关系：若操作 A happens-before 操作 B，则 A 的结果对 B 可见，且 A 在 B 之前发生。

常见的 happens-before 来源：

1. **程序次序规则**：单线程内按程序顺序，前面的操作 happens-before 后面的操作（仅指结果可见性，不禁止重排）。
2. **监视器锁规则**：对一个锁的解锁 happens-before 后续对同一锁的加锁。
3. **volatile 规则**：对一个 volatile 变量的写 happens-before 后续对它的读。
4. **线程启动规则**：`Thread.start()` happens-before 该线程内的任何操作。
5. **线程终止规则**：线程内的所有操作 happens-before 其他线程从 `Thread.join()` 成功返回。
6. **中断规则**：对线程调用 `interrupt()` happens-before 被中断线程检测到中断事件。
7. **对象终结规则**：对象构造完成（构造函数结束）happens-before 它的 `finalize()` 开始。
8. **传递性**：A hb B 且 B hb C，则 A hb C。

八条来源可以按「谁提供的保证」分成三组：

```mermaid
flowchart TD
    HB["happens-before 来源"] --> G1["① 单线程内"]
    G1 --> G1A["程序次序规则<br/>前面的操作 hb 后面的操作"]
    HB --> G2["② 线程之间靠同步原语"]
    G2 --> G2A["监视器锁规则<br/>unlock hb 后续对同一锁的 lock"]
    G2 --> G2B["volatile 规则<br/>volatile 写 hb 后续的 volatile 读"]
    G2 --> G2C["线程启动规则<br/>Thread.start() hb 该线程内任何操作"]
    G2 --> G2D["线程终止规则<br/>线程内所有操作 hb join() 返回"]
    G2 --> G2E["中断规则<br/>interrupt() hb 被中断线程检测到事件"]
    G2 --> G2F["对象终结规则<br/>构造完成 hb finalize() 开始"]
    HB --> G3["③ 组合"]
    G3 --> G3A["传递性：A hb B 且 B hb C ⇒ A hb C"]
    G1A --> T["任意一条 hb 链<br/>都意味着：前者结果对后者可见，且前者先发生"]
    G2A --> T
    G2B --> T
    G2C --> T
    G2D --> T
    G2E --> T
    G2F --> T
    G3A --> T
```

图解说明：

- 单线程内天然有 hb（程序次序），但它只保证**结果可见性**，并不禁止编译器重排。
- 跨线程的 hb 必须由某个同步原语「搭桥」：锁、volatile、start/join、interrupt、finalize。
- 传递性是把这些桥串成链的关键，它让「一个普通变量」也能被间接保证（见下面的例子）。
- 工程上推理并发正确性时，优先用 hb 而不是逐条套八种操作，快得多也不容易错。

举例说明传递性的威力：

```java
int a = 0;
volatile boolean flag = false;

// 线程 1
a = 1;          // (1) 普通写
flag = true;    // (2) volatile 写

// 线程 2
if (flag) {     // (3) volatile 读
    assert a == 1;  // (4) 一定成立
}
```

(1) hb (2)（程序次序），(2) hb (3)（volatile 规则），(3) hb (4)（程序次序），由传递性得 (1) hb (4)，所以 `a == 1` 一定成立，尽管 `a` 本身不是 volatile。

## 8. 常见问题与注意事项

1. **八种原子操作是不是真正的 CPU 原子指令？** 不是。它们是 JMM 的抽象动作。真实实现可能由一条指令完成，也可能由多条指令加屏障完成，但对 JMM 的观察者而言必须表现成不可分割。
2. **「volatile 能保证原子性」是常见误解**。`volatile int count; count++;` 仍然会丢数据。原子性要靠 `AtomicInteger`、`LongAdder` 或锁。
3. **64 位变量的非原子读写**：JMM 允许把非 volatile 的 `long`/`double` 的 32 位读写拆成两次（历史规范称为 non-atomic treatment）。在 32 位 JVM 上可能出现「字撕裂」。因此共享的 `long`/`double` 建议用 `volatile` 或原子类。**以具体 JVM 实现为准**，现代 HotSpot 的 64 位读写通常是原子的，但规范不强制保证。
4. **final 字段的安全发布**：对象构造完成前把 `this` 逸出（如在构造函数里启动线程或注册监听），其他线程可能看到未初始化完的字段。`final` 字段的「冻结」语义要求该字段在构造函数内完成赋值且构造期间 `this` 不逸出。
5. **单例双重检查锁定必须加 volatile**：`instance = new Singleton()` 实际分三步（分配内存、初始化、赋值引用），可能重排为「分配内存 → 赋值引用 → 初始化」，导致其他线程拿到未初始化的对象。`volatile` 禁止这个重排。
6. **工作内存不是「每线程一块内存区域」**：它是抽象概念，不要试图在堆里找它。也不要以为「加个 sleep 就能让缓存刷新」——sleep 不能替代同步原语。
7. **ThreadLocal 不参与主内存共享**：它把数据放在线程私有结构中，因此天然不存在可见性问题，但也会导致线程池场景下的脏数据与内存泄漏（用完记得 `remove()`）。
8. **JMM 与硬件内存模型的差异以规范为准**：不要用 x86 的强内存模型经验去推断 ARM／PowerPC 上的行为。

上面这些坑对应的选型思路：

```mermaid
flowchart TD
    A["共享变量在多线程间读写"] --> B{是什么类型的操作?}
    B -->|单一读 / 单一写<br/>状态标志、配置开关| C{需要可见性 + 有序性?}
    C -->|是| C1["volatile<br/>禁止重排 + 强制回写重读"]
    C -->|否| C2["普通变量即可<br/>（但要确认真没有跨线程读）"]
    B -->|读-改-写复合操作<br/>count++ / check-then-act| D{竞争激烈程度?}
    D -->|低| D1["AtomicInteger / AtomicReference<br/>CAS 无锁"]
    D -->|高、计数场景| D2["LongAdder<br/>分段累加，减少 CAS 冲突"]
    D -->|需要一段临界区| D3["synchronized 或 Lock<br/>lock/unlock 带来可见性"]
    B -->|对象安全发布| E{构造期间 this 会逸出吗?}
    E -->|不会| E1["final 字段冻结语义<br/>安全发布"]
    E -->|会| E2["改造设计：别在构造器里启动线程/注册监听"]
    B -->|单例双重检查| F["instance 必须 volatile<br/>禁止『分配→赋值→初始化』重排"]
    F --> G["否则其他线程可能拿到<br/>未初始化的对象引用"]
    B -->|线程私有数据| H["ThreadLocal<br/>不参与主内存共享<br/>用完记得 remove()"]
```

图解说明：

- 选型的第一刀是「**是不是复合操作**」：`volatile` 只解决可见性与有序性，对 `count++` 这类读-改-写无能为力。
- 原子类与锁的区别在于范围：原子类只保护单个变量的单步更新，锁保护一整段临界区。
- 单例双重检查的 `volatile` 不是为了可见性，而是为了**禁止构造过程的重排**——这是最常被误解的一处。
- `ThreadLocal` 天然没有可见性问题，但代价是线程池场景下的脏数据与内存泄漏，用完必须 `remove()`。

## 9. 小结

JMM 把共享变量放在主内存、每个线程拥有自己的工作内存，线程只能在自己的工作内存里读改变量，跨线程通信必须经过主内存。为了描述这一过程，JMM 定义了 **lock、unlock、read、load、use、assign、store、write** 八种原子操作，并规定了八条约束：传送与落地必须成对、写后必须回写、没写过不得回写、变量必须先初始化后使用、锁互斥且可重入、lock 清空工作内存副本、未锁定不得 unlock、unlock 前必须回写。

这八条规则是 JMM 可见性与有序性的基石，也是理解 `volatile`（强制定期回写与重读、禁止重排）与 `synchronized`（lock/unlock 配对带来的可见性）的关键。实际工程中不必逐条套用规则，直接用 happens-before 的八条来源（程序次序、锁、volatile、线程启动／终止、中断、终结、传递性）来推理，更快也更不容易出错。

## 相关笔记

- [gradle 下载](gradle-download.md)
- [gradle环境变量配置](gradle-env-variables.md)
- [intellij idea-快捷键](intellij-idea-shortcuts.md)
- [intellij idea-简介](intellij-idea-introduction.md)
- [java-jvm 内存模型](java-jvm-memory-model.md)
