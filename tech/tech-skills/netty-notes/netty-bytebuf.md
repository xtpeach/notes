---
title: Netty<ByteBuf>
notebook: 专业技能
section: Netty
source: OneNote 本地全文索引导出
---

# Netty<ByteBuf>

> **一句话**：`ByteBuf` 用「读写双索引 + 引用计数 + 池化 + 复合零拷贝」替换了 JDK `ByteBuffer` 的「单 position + flip()」，让网络字节容器既能自动扩容，又能被安全地传递和复用。

## 背景：为什么需要 ByteBuf

网络数据的基本单位总是字节。Java NIO 提供了 `ByteBuffer` 作为它的字节容器，但是这个类使用起来过于复杂，而且也有些繁琐。

Netty 的 `ByteBuffer` 替代品是 `ByteBuf`，一个强大得实现，既解决了 JDK API 的局限性，又为网络应用程序的开发者提供了更好的 API。

JDK `ByteBuffer` 在网络编程中确实有几处让人头疼的地方：

1. **读/写模式切换必须调用 `flip()`**。`ByteBuffer` 只有一个 `position`，写入后再读取必须先 `flip()`，再 `compact()` 才能继续写，一旦漏掉就会读到错位数据，而且这种错误很难定位。
2. **容量固定**。`ByteBuffer.allocate(n)` 之后容量不可变，容量不够只能新建一个更大的 buffer 并手动拷贝。
3. **API 语义不直观**。`put`/`get` 混用绝对索引与相对索引的重载，容易误用。
4. **无法池化、引用计数能力弱**。堆外（direct）buffer 的分配与释放代价高，JDK 只能依赖 GC 回收，容易造成堆外内存堆积。

`ByteBuffer` 与 `ByteBuf` 的逐项对比：

| 维度 | JDK `ByteBuffer` | Netty `ByteBuf` |
| --- | --- | --- |
| 索引模型 | 单 `position` + `limit` | `readerIndex` + `writerIndex` 双索引 |
| 读写切换 | 必须 `flip()`，续写要先 `compact()` | 无需任何切换，直接读写 |
| 容量 | 固定，扩容要新建 + 拷贝 | 可按需增长（有 `maxCapacity` 上限） |
| 溢出行为 | `BufferOverflowException` | 可写空间不足时抛 `IndexOutOfBoundsException`，或自动扩容 |
| 内存位置 | 堆内（`allocate`）/ 堆外（`allocateDirect`） | 堆内 / 堆外 / 复合三种模式 |
| 生命周期 | 依赖 GC | 引用计数（`retain` / `release`）+ 可池化 |
| 零拷贝 | 仅 `transferTo` 等系统级手段 | `slice` / `duplicate` / `CompositeByteBuf` 均为零拷贝 |
| 链式调用 | 不支持 | 支持 |
| 字节序 | `order()` 可切换（视版本而定） | 默认大端，提供 `readIntLE` / `writeIntLE` 系列 |
| 泄漏定位 | 无 | `ResourceLeakDetector` 分级检测 |

图解说明：

- 最核心的差异是索引模型：双索引让「可读区」「可写区」同时可见，直接消灭了 `flip()` 这一类错误。
- 引用计数 + 池化让堆外内存可以「立刻还」，而不是等 GC，这是高吞吐场景的关键。
- `CompositeByteBuf` 提供了**逻辑拼接**的零拷贝能力，是 HTTP 头 + 体分开发送的标准做法。
- 代价是生命周期管理变复杂：必须成对 `retain` / `release`，否则泄漏或 `IllegalReferenceCountException`。

## ByteBuf 的 API

Netty 的数据处理 API 通过两个组件暴露——`abstract class ByteBuf` 和 `interface ByteBufHolder`。

下面是一些 ByteBuf API 的优点：

- 它可以被用户自定义的缓冲区类型扩展；
- 通过内置的复合缓冲区类型实现了透明的零拷贝；
- 容量可以按需增长（类似于 JDK 的 `StringBuilder`）；
- 在读和写这两种模式之间切换不需要调用 `ByteBuffer` 的 `flip()` 方法；
- 读和写使用了不同的索引；
- 支持方法的链式调用；
- 支持引用计数；
- 支持池化。

其他类可用于管理 ByteBuf 实例的分配，以及执行各种针对于数据容器本身和它所持有的数据的操作。

`ByteBufHolder` 则是“为带有元数据的消息”提供的容器接口：它持有一个 `ByteBuf` 负载，并提供 `content()`、`copy()`、`duplicate()`、`retain()`、`replace()` 等方法。典型实现有 `DefaultHttpRequest`、`DefaultSstHttpContent`（具体类名以具体版本为准）以及各类 `FullHttpMessage`——凡是既需要字节内容、又需要头信息的协议消息，基本都实现该接口。

## ByteBuf 类——Netty 的数据容器

因为所有的网络通信都涉及字节序列的移动，所以高效易用的数据结构明显是必不可少的。Netty 的 ByteBuf 实现满足并超越了这些需求。

### 它是如何工作的

ByteBuf 维护了两个不同的索引：一个用于读取，一个用于写入。当你从 ByteBuf 读取时，它的 `readerIndex` 将会被递增已经被读取的字节数。同样地，当你写 ByteBuf 时，它的 `writerIndex` 也会被递增。名称以 `read` 或 `write` 开头的方法将推进对应的索引，而以 `get` 或 `set` 开头的方法则不会。

```
 +-------------------+------------------+------------------+
 | discardable bytes |  readable bytes  |  writable bytes  |
 +-------------------+------------------+------------------+
 0      <=      readerIndex   <=   writerIndex    <=    capacity
```

三个关键推论：

- **可丢弃字节（discardable bytes）**：`0 ~ readerIndex` 之间的数据已经被读过，可以通过 `discardReadBytes()` 回收这段空间（它会移动可读区域，代价是一次内存拷贝）。
- **可读字节（readable bytes）**：`readerIndex ~ writerIndex`，`readableBytes()` 返回其长度，`read*()` 方法从这里取数据。
- **可写字节（writable bytes）**：`writerIndex ~ capacity`，`writableBytes()` 返回其长度，`write*()` 方法往这里写数据。

读取时如果 `readableBytes()` 不足，`read*()` 会抛 `IndexOutOfBoundsException`；写入时如果 `writableBytes()` 不足，`write*()` 会抛 `IndexOutOfBoundsException`（除非缓冲区可自动扩容）。`ensureWritable(int)` 可以显式保证有足够可写空间，`capacity(int)` 则可以调整总容量。

两个索引在一次「写 5 读 2」过程中的移动轨迹：

```text
初始：capacity=16，全部可写
 +--------------------------------------------------------+
 |                    (writable 16)                        |
 +--------------------------------------------------------+
 0                   ri=0               wi=0            cap=16

写入 5 字节后（writeBytes 推进 writerIndex）：
 +---------------+---------------------------------------+
 | readable (5)  |            writable (11)              |
 +---------------+---------------------------------------+
 0             ri=0                  wi=5              cap=16
               |<-- readableBytes -->|<-- writableBytes -->|

读走 2 字节后（readByte 推进 readerIndex）：
 +---------+-----------+--------------------------------+
 |discard(2)|readable(3)|        writable (11)           |
 +---------+-----------+--------------------------------+
 0       ri=2        wi=5                           cap=16
           |<-- 3 -->|

discardReadBytes() 之后（整体前移，代价是一次内存拷贝）：
 +-----------+------------------------------------------+
 |readable(3)|               writable (13)               |
 +-----------+------------------------------------------+
 0       ri=0  wi=3                                 cap=16

对比 JDK ByteBuffer：只有 position 一个游标，写完必须 flip() 才能读
 +--------------------------------------------------------+
 |  [已写数据 ...        position              ]  空白     |
 +--------------------------------------------------------+
        写入时 position 右移 → 读取前必须 flip() 把 limit=position、position=0
```

图解说明：

- `ByteBuf` 的两个索引把「可读区」和「可写区」天然分开，因此**不需要 `flip()`**，也就不存在「忘了 flip 读到错位数据」这类 bug。
- `discardReadBytes()` 能回收空间，但会把可读数据整体前移（一次拷贝），所以只在确实需要更多可写空间时使用。
- `read*` / `write*` 移动索引，`get*` / `set*` 不移动——这是两个索引模型下最常见的混淆点。
- `capacity` 是当前容量，`maxCapacity` 是扩容上限；写入超出 `capacity` 但未超 `maxCapacity` 时会自动扩容。

### 读写索引示例

```java
// 创建一个初始容量为 16 的缓冲区
ByteBuf buf = Unpooled.buffer(16);
// 写入 5 个字节
buf.writeBytes(new byte[]{1, 2, 3, 4, 5});
System.out.println("capacity=" + buf.capacity());          // 16
System.out.println("readerIndex=" + buf.readerIndex());    // 0
System.out.println("writerIndex=" + buf.writerIndex());    // 5
System.out.println("readableBytes=" + buf.readableBytes());// 5

// 读取 2 个字节（注意：不需要 flip()）
int b1 = buf.readByte();
int b2 = buf.readByte();
System.out.println("readerIndex=" + buf.readerIndex());    // 2
System.out.println("readableBytes=" + buf.readableBytes());// 3

// 绝对索引读取：不会移动 readerIndex
int b3 = buf.getByte(2);
System.out.println("readerIndex=" + buf.readerIndex());    // 仍然是 2

// 回收已读空间
buf.discardReadBytes();
System.out.println("readerIndex=" + buf.readerIndex());    // 0
System.out.println("writerIndex=" + buf.writerIndex());    // 3

// 释放（Unpooled 缓冲区的引用计数管理）
buf.release();
```

## ByteBuf 的使用模式

ByteBuf 常见有三种使用模式（不同模式在分配位置、是否依赖 GC、是否池化上各有取舍）：

### 1. 堆缓冲区（Heap Buffer）

数据存放在 JVM 堆内，由 GC 管理：

```java
ByteBuf heapBuf = Unpooled.copiedBuffer("Netty rocks!", CharsetUtil.UTF_8);
if (heapBuf.hasArray()) {
    byte[] array = heapBuf.array();                       // 拿到底层数组
    int offset = heapBuf.arrayOffset() + heapBuf.readerIndex();
    int length = heapBuf.readableBytes();
    // 注意：arrayOffset() 返回的是数组中对应 ByteBuf 起始位置 0 的偏移
    handleArray(new String(array, offset, length, CharsetUtil.UTF_8));
}
```

- **优点**：分配快、有数组支撑、可以直接操作数组、生命周期由 GC 兜底。
- **缺点**：若要把数据发到网络，需要先从堆内拷贝到堆外的中间缓冲（socket 只能直接访问堆外内存），多一次拷贝。

### 2. 直接缓冲区（Direct Buffer）

数据存放在堆外内存（off-heap），地址在分配时就已确定，不随 GC 移动：

```java
ByteBuf directBuf = Unpooled.directBuffer(1024);
directBuf.writeBytes("Netty rocks!".getBytes(CharsetUtil.UTF_8));
// 直接缓冲区没有 array()，hasArray() 返回 false
int readable = directBuf.readableBytes();
byte[] copy = new byte[readable];
directBuf.readBytes(copy);                                // 必须显式读到数组
handleArray(new String(copy, CharsetUtil.UTF_8));
directBuf.release();                                      // 必须手动释放
```

- **优点**：少一次拷贝、适合网络 I/O。
- **缺点**：分配/释放成本高（涉及系统调用）、不受 GC 直接管理、需要引用计数正确释放、不能直接通过数组访问。

### 3. 复合缓冲区（Composite Buffer）

`CompositeByteBuf` 把多个 `ByteBuf` 在**逻辑上**合并成一个，不做内存拷贝：

```java
// 把 header 与 body 拼成一个逻辑缓冲区，零拷贝
ByteBuf header = Unpooled.copiedBuffer("HEADER", CharsetUtil.UTF_8);
ByteBuf body   = Unpooled.copiedBuffer("BODY",   CharsetUtil.UTF_8);
CompositeByteBuf composite = Unpooled.compositeBuffer();
composite.addComponents(true, header, body);   // true 表示自动移动 writerIndex
// 可以像普通 ByteBuf 一样读/写/发送
byte[] bytes = new byte[composite.readableBytes()];
composite.readBytes(bytes);
System.out.println(new String(bytes, CharsetUtil.UTF_8));  // HEADERBODY
composite.release();
```

这也是 HTTP 分块（chunked）传输、协议头 + 协议体拼装时的标准做法。注意 `CompositeByteBuf` 并不真正把数据搬到一起，**如果调用 `array()` 会抛 `UnsupportedOperationException`**（因为可能并不存在单一支撑数组）。

三种模式在「数据落点」和「是否需要拷贝」上的差别：

```mermaid
flowchart TD
    A["需要一块 ByteBuf"] --> B{"数据要发到网络?"}
    B -->|是| C{"是否只是拼装多段已有数据?"}
    C -->|是| D["CompositeByteBuf<br/>逻辑拼接，零拷贝"]
    C -->|否| E["Direct Buffer 堆外<br/>少一次拷贝，必须手动释放"]
    B -->|否，仅进程内处理| F{"需要频繁读写/访问数组?"}
    F -->|是| G["Heap Buffer 堆内<br/>有 array()，分配快，GC 兜底"]
    F -->|否| E
    D --> H["注意：array() 会抛<br/>UnsupportedOperationException"]
    E --> I["注意：不受 GC 管理<br/>泄漏要靠 ResourceLeakDetector 查"]
    G --> J["注意：发往网络时要多一次<br/>堆内 → 堆外的拷贝"]
```

图解说明：

- 判定的第一条分界线是「数据最终要不要进内核」：要，就优先堆外，避免堆内到堆外的额外拷贝。
- `CompositeByteBuf` 适合「头部 + 体」「多个分片」这类拼接场景，它只是把多个 `ByteBuf` 串成一条逻辑链，不搬动任何字节。
- 堆内缓冲的唯一优势是 `array()` 可以直接拿到数组、分配便宜，适合短生命周期、纯进程内处理。
- 三种模式都受引用计数管理，差别只在**分配成本、拷贝次数与访问方式**。

## 字节级操作

### 随机访问索引

```java
ByteBuf buf = Unpooled.buffer(16);
buf.writeBytes(new byte[]{10, 20, 30});
int v = buf.getByte(1);      // 20，读索引不变
buf.setByte(1, 99);
System.out.println(buf.getByte(1));  // 99
```

### 顺序访问索引

```java
ByteBuf buf = Unpooled.buffer(16);
buf.writeBytes(new byte[]{1, 2, 3, 4});
while (buf.isReadable()) {
    System.out.print(buf.readByte() + " ");   // 1 2 3 4
}
```

### 可丢弃字节

`discardReadBytes()` 把已读数据丢弃并把可读区域整体前移，回收空间以便继续写；代价是一次内存拷贝。Netty 在读取网络数据时也会自动调整这两个索引。

### 可读字节

`readableBytes()` 决定能否继续读；`readBytes(byte[])`、`readInt()`、`readLong()`、`readBoolean()` 等会移动 `readerIndex`。注意**网络 I/O 中 `channelRead` 拿到的消息可能只包含一个完整业务包的一部分**（半包），也可能包含多个包（粘包），这是 TCP 字节流特性导致的，解析器必须处理。

### 可写字节

`writableBytes()` 决定还能写多少；`writeBytes()`、`writeInt()` 等会移动 `writerIndex`。容量不足时抛 `IndexOutOfBoundsException`，可用 `ensureWritable()` 或构造时给足容量来避免。

### 索引管理

| 方法 | 说明 |
| --- | --- |
| `markReaderIndex()` / `resetReaderIndex()` | 标记 / 还原读索引 |
| `markWriterIndex()` / `resetWriterIndex()` | 标记 / 还原写索引 |
| `clear()` | 把两个索引都置 0（**不清空数据内容**） |
| `readerIndex(int)` / `writerIndex(int)` | 显式设置索引 |

```java
ByteBuf buf = Unpooled.copiedBuffer("abcdef", CharsetUtil.UTF_8);
buf.markReaderIndex();
buf.readBytes(new byte[2]);
buf.resetReaderIndex();          // 回到标记位置，可重新读取
buf.clear();                     // readerIndex = writerIndex = 0，数据仍在
```

### 查找操作

- `indexOf(byte)` / `bytesBefore(byte)`：单字节查找；
- `forEachByte(ByteProcessor)`：按自定义规则遍历；
- `readBytes` + 自定义逻辑：处理分隔符协议。

```java
ByteBuf buf = Unpooled.copiedBuffer("GET / HTTP/1.1", CharsetUtil.UTF_8);
int idx = buf.bytesBefore((byte) ' ');     // 第一个空格之前的字节数
System.out.println(idx);                   // 3
```

### 派生缓冲区

派生缓冲区共享（部分或全部）底层数据，但**不改变原缓冲区的引用计数之外的状态**；要特别小心它带来的副作用：

| 方法 | 说明 |
| --- | --- |
| `duplicate()` | 复制整个缓冲区，共享内存，独立维护索引 |
| `slice()` | 复制可读区域的一个切片，共享内存 |
| `slice(int, int)` | 指定起止的切片 |
| `readSlice(int)` | 读取并返回长度为 n 的切片，同时推进读索引 |
| `copy()` | **完整拷贝数据**（独立内存），不共享 |
| `copy(int, int)` | 拷贝指定区间 |
| `retainedSlice()` / `retainedDuplicate()` | 同上，但会增加原缓冲区引用计数 |

**关键区别**：`duplicate()` / `slice()` 是零拷贝（共享数据），因此修改派生缓冲区的内容会影响原缓冲区；`copy()` 是真拷贝，会额外占用内存。

```java
ByteBuf buf = Unpooled.copiedBuffer("Netty", CharsetUtil.UTF_8);
ByteBuf slice = buf.slice(0, 2);     // "Ne"，共享内存
ByteBuf copy  = buf.copy(0, 2);      // "Ne"，独立内存
slice.setByte(0, (byte) 'X');        // 会影响 buf
System.out.println(buf.toString(CharsetUtil.UTF_8));   // Xetty
```

### 读/写操作

- **读**：`readBoolean()`、`readByte()`、`readUnsignedByte()`、`readShort()`、`readUnsignedShort()`、`readInt()`、`readUnsignedInt()`、`readLong()`、`readFloat()`、`readDouble()`、`readBytes(...)`、`readSlice(...)`。
- **写**：`writeBoolean()`、`writeByte()`、`writeShort()`、`writeInt()`、`writeLong()`、`writeFloat()`、`writeDouble()`、`writeBytes(...)`、`writeZero(int)`。
- **设置**：`setXxx(index, value)`，不移动索引。

多字节类型默认使用**大端序（big-endian）**；如需小端序，使用 `readIntLE()` / `writeIntLE()` 系列，或用 `order(ByteOrder.LITTLE_ENDIAN)`（`ByteBuf` 是不可变的 `order()` 返回视图，具体以具体版本为准）。

### 更多的操作

- `isReadable()` / `isWritable()`：是否还有可读/可写字节；
- `readableBytes()` / `writableBytes()` / `maxWritableBytes()`；
- `capacity()` / `capacity(int)` / `maxCapacity()`；
- `hasArray()` / `array()` / `arrayOffset()`；
- `isDirect()` / `hasMemoryAddress()` / `memoryAddress()`；
- `toString(Charset)` / `toString(int, int, Charset)`；
- `equals()` / `hashCode()` / `compareTo()`；
- `retain()` / `release()` / `refCnt()`。

## ByteBufAllocator——分配器

Netty 通过 `ByteBufAllocator` 管理缓冲区的分配，它同时决定用**堆内还是堆外**、**池化还是非池化**。可以通过 `Channel.config().getAllocator()` 拿到当前 Channel 使用的分配器，也可以在引导时通过 `option(ChannelOption.ALLOCATOR, new PooledByteBufAllocator())` 指定。

### 两种分配器

| 分配器 | 说明 |
| --- | --- |
| `PooledByteBufAllocator` | 池化：复用已分配的缓冲区，减少分配/释放开销与 GC 压力，适合高负载生产环境 |
| `UnpooledByteBufAllocator` | 非池化：每次分配都新建，生命周期简单，调试方便 |

`Unpooled` 工具类也提供了大量静态工厂方法：`Unpooled.buffer()`、`Unpooled.directBuffer()`、`Unpooled.wrappedBuffer()`、`Unpooled.copiedBuffer()`、`Unpooled.EMPTY_BUFFER`、`Unpooled.compositeBuffer()` 等。

```java
// 非池化分配
ByteBuf heapBuf   = Unpooled.buffer(1024);
ByteBuf directBuf = Unpooled.directBuffer(1024);
// 池化分配（等价于 ChannelConfig 默认的分配器行为）
ByteBufAllocator alloc = PooledByteBufAllocator.DEFAULT;
ByteBuf pooled = alloc.directBuffer(1024);
```

池化分配器的大致结构（示意，具体分层与参数以具体版本为准）：

```text
PooledByteBufAllocator
 └── 每个 EventLoop 线程一份 PoolThreadCache（线程本地缓存，避免竞争）
      └── Arena（区域）
           └── Chunk（一次向系统申请的大块内存，按页切分）
                └── Page / Subpage（按尺寸类别继续细分）
                     └── Run（真正分配给某个 ByteBuf 的连续内存）

非池化：
  每次 alloc → 直接向 OS 申请 → release 时直接归还
   └─ 优点：生命周期简单、便于调试
   └─ 缺点：堆外 malloc/free 是系统调用，高频分配时开销明显

池化：
  alloc → 先查线程本地缓存 → 命中则直接复用，否则从 Arena 的 Chunk 里切一段
  release → 引用计数归零后把这段内存放回 Chunk，不还给 OS
   └─ 优点：大幅减少系统调用与内存碎片，GC 压力低
   └─ 缺点：长期持有不还会让池无意义地膨胀；跨线程长期持有会降低命中率
```

图解说明：

- 池化的核心思想是「**内存不还给操作系统，只在池内循环复用**」，因此分配/释放都变成纯内存操作。
- 每个 EventLoop 线程有自己的一份线程本地缓存，这正好契合「单线程串行」的线程模型，分配路径上几乎无锁竞争。
- 内存按尺寸类别（size class）切分，避免产生外部碎片；碎片率可用 `INFO` 之外的 Netty 指标观测。
- 池化缓冲区**不适合长期持有**（比如放进缓存、放进异步队列），那样会让池不断扩张，抵消池化收益。
## 引用计数

ByteBuf 实现了 `ReferenceCounted` 接口，通过引用计数管理生命周期（尤其是堆外内存）：

- `retain()`：引用计数 +1；
- `release()`：引用计数 -1，减到 0 时回收内存；
- `refCnt()`：当前引用计数。

```java
ByteBuf buf = alloc.directBuffer(1024);
buf.retain();          // refCnt = 2
System.out.println(buf.refCnt());
buf.release();         // refCnt = 1
buf.release();         // refCnt = 0，内存被回收，之后再访问会抛 IllegalReferenceCountException
```

引用计数的生命周期是一个单向递减的状态机：

```mermaid
stateDiagram-v2
    [*] --> refCnt1: 分配（refCnt = 1）
    refCnt1 --> refCnt2: retain() 引用计数 +1
    refCnt2 --> refCntN: 继续 retain()（异步持有/派生出切片）
    refCntN --> refCnt2: release()
    refCnt2 --> refCnt1: release()
    refCnt1 --> 已回收: release() 归零 → 归还内存池或释放堆外内存
    refCnt1 --> refCnt1: 重复 retain 但未配对 release → 泄漏
    已回收 --> [*]
    note right of 已回收
        归零后再访问会抛
        IllegalReferenceCountException
    end note
```

图解说明：

- 计数只增不减的路径只有 `retain()`；每多一个「持有者」就必须配一次 `retain()`，否则原持有者 `release()` 后对象已被回收。
- 归零是**不可逆**的终局：内存要么回到池里，要么直接释放给操作系统。
- 泄漏（retain 多于 release）与过度释放（release 多于 retain）是两类相反的错误，前者表现为堆外内存缓慢增长，后者表现为 `IllegalReferenceCountException`。
- `slice()` / `duplicate()` 共享同一份引用计数，只有 `retainedSlice()` / `retainedDuplicate()` 会独立 +1。
**责任归属原则**（非常重要）：

- `channelRead()` 收到消息后，如果 handler 把消息传给下一个 handler，就交给下游负责释放；
- 如果 handler 消费完就结束，必须自己释放（或继承 `SimpleChannelInboundHandler`，由框架自动释放）；
- 出站时若把消息交给 `ctx.write()`，责任转移给 pipeline，handler 不应再释放；
- 派生缓冲区（`slice()`/`duplicate()`）共享引用计数（除非用 `retainedSlice()` 等），释放时会影响原缓冲区。

**内存泄漏检测**：Netty 提供 `ResourceLeakDetector`，通过 `-Dio.netty.leakDetection.level=simple|advanced|paranoid` 控制级别（具体取值与默认行为以具体版本为准）。`paranoid` 级别会为每次分配记录调用栈，开销大但最容易定位泄漏点，适合在测试环境使用。

```java
// 代码里动态设置（仅用于调试）
ResourceLeakDetector.setLevel(ResourceLeakDetector.Level.ADVANCED);
```

## 典型示例：Echo 处理器中的 ByteBuf

```java
// 服务端回声：直接把收到的 ByteBuf 写回客户端
public class EchoServerHandler extends ChannelInboundHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        // msg 通常是 ByteBuf；直接写出，不做拷贝
        ctx.writeAndFlush(msg);
        // 注意：不能在这里 release(msg)，因为责任已转移给出站 pipeline
    }

    @Override
    public void channelReadComplete(ChannelHandlerContext ctx) {
        ctx.flush();   // 批量刷新
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        cause.printStackTrace();
        ctx.close();
    }
}

// 客户端：读完就释放（继承 SimpleChannelInboundHandler 时框架自动释放）
public class EchoClientHandler extends SimpleChannelInboundHandler<ByteBuf> {
    @Override
    protected void channelRead0(ChannelHandlerContext ctx, ByteBuf in) {
        System.out.println("Client received: " + in.toString(CharsetUtil.UTF_8));
        // 方法返回后，框架自动 release(in)
    }
}
```

运行验证：

```bash
# 服务端启动后
nc 127.0.0.1 9999
hello
```

预期输出：客户端终端收到原样回送的 `hello`；服务端无 `LEAK: ByteBuf.release() was not called before it's garbage-collected` 之类的告警。

## 常见问题与注意事项

1. **忘记释放导致堆外内存泄漏。** 堆外内存不受 GC 管理，泄漏会表现为进程 RSS 持续增长、最终 `OutOfDirectMemoryError`。请严格遵循“谁最后使用谁释放”，并在测试环境开启泄漏检测。
2. **过度释放导致 `IllegalReferenceCountException`。** `release()` 次数超过 `retain()` 次数时，对象已被回收但仍被访问。常见于 `ctx.write(msg)` 之后又手动 `release(msg)`。
3. **`retain()` 的典型场景**：在 `channelRead` 里把消息放进异步任务、队列或缓存时，必须 `retain()`，否则 `channelRead` 返回后消息会被释放。
4. **不要混淆 `read*` 与 `get*`、`write*` 与 `set*`。** 前者移动索引，后者不移动。
5. **`clear()` 不清空数据。** 它只是把索引归零，底层字节仍然存在。
6. **派生缓冲区共享数据。** `slice()`/`duplicate()` 是零拷贝，修改会相互影响；需要独立数据时用 `copy()`。
7. **注意 `toString(Charset)` 不会移动读索引。** 调试很方便，但它依赖 `readerIndex`～`writerIndex` 区间的数据。
8. **池化缓冲区不要跨线程随意长期持有。** 池化的意义是“用完马上还”，长期持有会抵消池化收益，甚至让池不断扩张。
9. **字节序问题。** 协议文档中的字节序必须与代码一致，默认大端序；跨语言对接时最常见的 bug 就是字节序不一致。
10. **版本差异。** `ByteBuf` 的部分方法（如 `order()`、各 `read*LE()` 系列、分配器的默认池化策略）在不同 Netty 版本间有变化，具体以具体版本为准。

## 小结

- `ByteBuf` 是 Netty 对 JDK `ByteBuffer` 的替代品，核心改进是**读/写双索引**（无需 `flip()`）、**容量可按需增长**、**支持引用计数与池化**、**支持复合缓冲区零拷贝**、**支持链式调用**。
- 三种使用模式：**堆缓冲区**（分配快、有数组支撑、适合短生命周期）、**直接缓冲区**（少一次拷贝、适合 I/O、必须手动释放）、**复合缓冲区**（零拷贝拼装）。
- 生命周期靠**引用计数**：`retain()` 增加、`release()` 减少，归零回收。责任划分清晰是避免内存泄漏的关键。
- 分配器决定池化与非池化：**生产环境一般用 `PooledByteBufAllocator`**。
- 派生缓冲区要分清 `slice()`/`duplicate()`（共享）与 `copy()`（独立）。

## 相关笔记

- [netty-websocket](netty-websocket.md)
- [netty-介绍](netty-introduction.md)
- [netty-传输](netty-transport.md)
- [netty-异步和事件驱动](netty-async-event-driven.md)
- [netty-第一款 netty 应用程序](netty-first-application.md)
