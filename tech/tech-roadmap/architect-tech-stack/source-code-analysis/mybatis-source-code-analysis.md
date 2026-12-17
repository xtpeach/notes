---
title: Mybatis源码分析
notebook: 专业路线
section: 架构师技术栈 / 源码分析
source: OneNote 本地全文索引导出
---

# Mybatis源码分析

> **一句话**：MyBatis 整个框架就是一条固定流水线——`SqlSession → Executor → StatementHandler → JDBC → ResultSetHandler`，插件、缓存、动态 SQL 全都是挂在这条线上的装饰器和拦截器。

## 核心对象关系

```mermaid
classDiagram
    class SqlSessionFactoryBuilder {
        +build(InputStream) SqlSessionFactory
    }
    class SqlSessionFactory {
        <<interface>>
        +openSession() SqlSession
        +getConfiguration() Configuration
    }
    class DefaultSqlSessionFactory
    class SqlSession {
        <<interface>>
        +selectOne(String, Object)
        +selectList(String, Object)
        +insert(String, Object)
        +update(String, Object)
        +delete(String, Object)
        +commit()
        +rollback()
        +close()
        +getMapper(Class)
    }
    class DefaultSqlSession {
        -Configuration configuration
        -Executor executor
        -boolean autoCommit
    }
    class Configuration {
        +Map mappedStatements
        +Map resultMaps
        +Map typeAliases
        +TypeHandlerRegistry typeHandlerRegistry
        +InterceptorChain interceptorChain
        +Cache cacheMap
        +Environment environment
    }
    class Executor {
        <<interface>>
        +update(MappedStatement, Object)
        +query(MappedStatement, Object, RowBounds, ResultHandler)
        +commit()
        +rollback()
        +close()
    }
    class MappedStatement {
        +String id
        +SqlSource sqlSource
        +SqlCommandType sqlCommandType
        +Cache cache
        +ResultMap resultMaps
    }

    SqlSessionFactoryBuilder ..> SqlSessionFactory
    SqlSessionFactory <|.. DefaultSqlSessionFactory
    DefaultSqlSessionFactory ..> SqlSession
    SqlSession <|.. DefaultSqlSession
    DefaultSqlSession --> Configuration
    DefaultSqlSession --> Executor
    DefaultSqlSessionFactory --> Configuration
    Configuration --> MappedStatement
    MappedStatement --> Executor
```

图解说明：

- **三层入口**：`SqlSessionFactoryBuilder`（一次性，解析配置用）→ `SqlSessionFactory`（全局单例）→ `SqlSession`（每次请求一个，用完关闭）。这个生命周期划分是理解 MyBatis 的起点。
- `Configuration` 是**全局大管家**：所有解析结果（SQL、结果映射、类型处理器、插件、缓存）都存在这里，读源码时看到 `configuration.getXXX()` 基本就是在查这张注册表。
- `MappedStatement` 是**一条 SQL 的完整描述**：id、SqlSource、命令类型、结果映射、缓存。它在解析 XML 时生成，之后每次执行都是拿它。
- `DefaultSqlSession` 本身**几乎不做实事**，它只是把请求转给 `Executor`，然后管事务提交/回滚。

## 一次查询的完整链路

```mermaid
sequenceDiagram
    participant M as Mapper 代理
    participant S as SqlSession
    participant E as Executor
    participant C as 二级缓存
    participant SH as StatementHandler
    participant PH as ParameterHandler
    participant DB as 数据库
    participant RH as ResultSetHandler

    M->>S: selectList("user.findById", 1)
    S->>E: query(mappedStatement, param, rowBounds)
    E->>C: 查询二级缓存（namespace 级）
    alt 二级缓存命中
        C-->>E: 返回结果
    else 未命中
        E->>E: 查一级缓存（SqlSession 级，CacheKey 匹配）
        alt 一级缓存命中
            E-->>S: 返回结果
        else 未命中
            E->>E: 查询数据库 queryFromDatabase
            E->>SH: prepareStatement 创建 Statement
            SH->>PH: parameterize 设置参数
            PH->>DB: 绑定参数（TypeHandler 转换）
            SH->>DB: execute 执行 SQL
            DB-->>SH: ResultSet
            SH->>RH: handleResultSets 结果映射
            RH-->>E: List 结果对象
            E->>E: 写入一级缓存
            E-->>S: 返回结果
        end
    end
    E->>C: 事务提交时写入二级缓存
    S-->>M: 返回 List
```

图解说明：

- **缓存查询顺序是「二级 → 一级 → 数据库」**。二级缓存在 Executor 最外层（CachingExecutor），一级缓存在里面（BaseExecutor）。
- `CacheKey` 由 statementId、offset、limit、BoundSql、参数值共同组成，所以同一条 SQL 不同参数不会互相命中。
- 参数绑定和结果映射是**两个独立的阶段**，分别由 `ParameterHandler` 和 `ResultSetHandler` 负责，`TypeHandler` 在这两处都要用。
- 二级缓存**不是查询后立刻写入**，而是等事务提交（`TransactionalCache` 机制），这是为了避免未提交数据被其他会话读到。

## Executor 体系

```mermaid
classDiagram
    class Executor {
        <<interface>>
        +update()
        +query()
        +commit()
        +rollback()
        +clearLocalCache()
    }
    class BaseExecutor {
        <<abstract>>
        #PerpetualCache localCache
        #PerpetualCache localOutputCache
        #Transaction transaction
        +query() 模板方法
        #doQuery() 抽象
        #doUpdate() 抽象
    }
    class SimpleExecutor {
        #doQuery()
        #doUpdate()
    }
    class ReuseExecutor {
        #Map statementMap
        #doQuery()
        #doUpdate()
    }
    class BatchExecutor {
        #List statementList
        #List parameterValues
        #doQuery()
        #doUpdate()
    }
    class CachingExecutor {
        -Executor delegate
        +query()
        +update()
        +commit()
    }

    Executor <|.. BaseExecutor
    BaseExecutor <|-- SimpleExecutor
    BaseExecutor <|-- ReuseExecutor
    BaseExecutor <|-- BatchExecutor
    Executor <|.. CachingExecutor
    CachingExecutor --> Executor : 装饰 delegate
```

图解说明：

- `BaseExecutor` 用**模板方法模式**：`query()` 里处理一级缓存、延迟加载、缓存 key 生成，具体 `doQuery()` 交给子类。这就是 MyBatis 里最清晰的一处模式应用。
- `SimpleExecutor` 每次执行都新建 Statement；`ReuseExecutor` 缓存 Statement（按 SQL 字符串复用）；`BatchExecutor` 攒批后一起提交，只适合 insert/update。
- `CachingExecutor` 是**装饰器**：它自己不执行 SQL，只在 `delegate` 外面加一层二级缓存。启用二级缓存时，Executor 实际是 CachingExecutor 套着 Simple/Reuse/Batch。
- 一级缓存（`localCache`）在 `BaseExecutor` 里，所以**无论哪种 Executor 都有一级缓存**；二级缓存是可选的，取决于是否配了 `<cache/>`。

| Executor | 特点 | 适用 | 何时选择 |
|---|---|---|---|
| SimpleExecutor | 每次新建 Statement | 常规查询 | 默认 |
| ReuseExecutor | 复用 PreparedStatement | 同 SQL 反复执行 | 手工指定 |
| BatchExecutor | 批量提交 | 大批量写入 | 需显式 `ExecutorType.BATCH` |
| CachingExecutor | 装饰器，加二级缓存 | 读多写少的 namespace | 配了 `<cache/>` 时自动套上 |

图解说明：

- BatchExecutor 批量写时要注意：它攒批期间不立即执行，所以**拿不到自增主键**（取决于驱动和配置），且中途出错整批受影响。
- ReuseExecutor 复用的是 PreparedStatement 对象，如果 SQL 文本不同就换一个 key，本质是省掉编译开销。
- 生产上大部分场景默认 SimpleExecutor 就够，Batch 只在批量导入时专门开一个 SqlSession 使用。
- 一级缓存由 `clearLocalCache()` 清空，任何 update 操作都会触发——这是「同一个 SqlSession 里先查后改再查不到最新数据」的原因。

## StatementHandler 与四大对象

```text
MyBatis 的「四大对象」（插件可拦截的目标）

  Executor
     │ 负责整体执行流程与缓存
     ▼
  StatementHandler
     │ 负责创建 Statement、设置超时、fetchSize
     ├─ BaseStatementHandler（模板）
     │    ├─ SimpleStatementHandler      无参数占位符，直接拼接 SQL
     │    ├─ PreparedStatementHandler    用 ? 占位符（最常用）
     │    └─ CallableStatementHandler    调存储过程
     └─ RoutingStatementHandler（按类型路由的装饰器）
            │
            ├─► ParameterHandler          把 Java 对象按 TypeHandler 绑到 ?
            │      └─ DefaultParameterHandler
            │
            └─► ResultSetHandler          把 ResultSet 映射成 Java 对象
                   └─ DefaultResultSetHandler
                          ├─ 创建对象（ObjectFactory）
                          ├─ 字段赋值（TypeHandler）
                          └─ 嵌套映射 / 延迟加载

  插件只能在这四个对象上拦截，这是 MyBatis 插件机制的硬约束。
```

图解说明：

- 「四大对象」是插件机制的记忆口诀：**Executor、StatementHandler、ParameterHandler、ResultSetHandler**。
- `RoutingStatementHandler` 是个装饰器/路由：它内部持有真实 handler，按配置决定用哪个，所以插件拦截 `StatementHandler` 时拿到的是 Routing 的，需要再取 delegate。
- `ParameterHandler` 和 `ResultSetHandler` 都依赖 `TypeHandlerRegistry` 做类型转换——Java 类型与 JDBC 类型的所有映射规则都在那里。
- `ObjectFactory` 负责创建结果对象，默认用无参构造器；需要调用有参构造器时要自定义。

## 一级缓存与二级缓存

```text
一级缓存（SqlSession 级，默认开启）
  ┌──────────────────────────────────────┐
  │ SqlSession 1                          │
  │   PerpetualCache localCache           │
  │   key: CacheKey(statementId+sql+参数)  │
  │   生命周期：SqlSession 关闭即销毁        │
  └──────────────────────────────────────┘
  特点：同会话内相同查询第二次直接返回内存对象
  注意：任何 update 会清空整个一级缓存
       两次查询返回的是同一个对象引用（改一个影响另一个）

二级缓存（namespace 级，需显式开启）
  ┌──────────────────────────────────────────────────────┐
  │  namespace: user                                      │
  │    Cache（默认 PerpetualCache，可装饰 LRU/FIFO/软引用） │
  │    key 同样是 CacheKey                                  │
  │    生命周期：SqlSessionFactory 级，跨会话共享            │
  └──────────────────────────────────────────────────────┘
  开启方式：XML 加 <cache/> 或 @CacheNamespace
  写入时机：SqlSession commit/close 时（TransactionalCache）
  跨会话要求：对象必须可序列化（默认 SerializedCache 装饰）
```

图解说明：

- 一级缓存**默认开、无法关闭**（只能通过 `flushCache` 行为影响），这是很多「为什么数据没更新」问题的根源。
- 二级缓存必须显式配置，而且**要求 POJO 可序列化**，因为默认会做序列化拷贝（否则跨会话共享对象会互相污染）。
- 二级缓存的写入时机是 `TransactionalCache`：查询结果先暂存，commit 时才真正放进共享 Cache，rollback 时丢弃。这是为了事务隔离。
- 一级缓存返回的是**同一个对象引用**，所以改了返回对象会影响缓存里的对象；二级缓存因为序列化拷贝没有这个问题。

| 维度 | 一级缓存 | 二级缓存 |
|---|---|---|
| 作用域 | SqlSession | namespace（Mapper） |
| 默认状态 | 开启 | 关闭，需配置 |
| 生命周期 | 会话结束 | SqlSessionFactory 生命周期 |
| 清空时机 | 任何 update / clearLocalCache | 同一 namespace 下的 update |
| 跨会话 | 否 | 是 |
| 序列化要求 | 无 | 一般需要 |
| 实际可用性 | 高（同事务内减少重复查询） | 低（一致性风险，常被禁用） | 

图解说明：

- 二级缓存在生产中**通常建议关闭**：它跨会话共享，一个 namespace 的 update 会清掉整个缓存，命中率往往不高，还带来脏数据风险。
- 一级缓存反而很有用：同一个事务内多次查同一对象，只打一次库，减少了数据库压力。
- 分布式场景下两级缓存都是**进程内缓存**，多实例之间不共享，会出现一个实例改了另一个实例还读到旧值的情况。要跨实例一致得靠 Redis 等外部缓存。
- 排查缓存问题先确认三件事：作用域是什么、key 怎么算的、什么操作会清空。

## 动态 SQL 与 SqlSource

```mermaid
flowchart TD
    A[XML / 注解里的 SQL] --> B{是否含动态标签}
    B -->|含 if where foreach choose set| C[DynamicSqlSource]
    B -->|不含| D[RawSqlSource]
    C --> E[SqlNode 树<br/>IfSqlNode ForEachSqlNode TextSqlNode ...]
    E --> F[运行时按参数求值<br/>DynamicContext 拼接]
    F --> G[SqlSourceBuilder 生成 BoundSql]
    D --> G
    G --> H[BoundSql<br/>sql 文本 + parameterMappings + 参数值]
    H --> I[StatementHandler 创建 PreparedStatement]
    H --> J[生成 CacheKey]
```

图解说明：

- `SqlSource` 的两种实现区别在**解析时机**：RawSqlSource 在启动期就把 SQL 定死了，DynamicSqlSource 必须运行时按参数求值。
- 动态 SQL 是一棵 `SqlNode` 树，每个标签对应一个节点（`IfSqlNode`、`ForEachSqlNode`、`TrimSqlNode` 等），执行时按参数决定拼不拼。
- `BoundSql` 是最终产物：SQL 文本 + 参数映射 + 参数值。**它是缓存 key 的一部分**，所以动态 SQL 变化会导致缓存不命中。
- `foreach` 生成的 `?` 数量随集合大小变化，这也是动态 SQL 难以做 SQL 预编译优化的原因。

## Mapper 代理

```mermaid
flowchart TD
    A[sqlSession.getMapper(UserMapper.class)] --> B[Configuration.getMapper]
    B --> C[MapperRegistry.getMapper]
    C --> D[MapperProxyFactory.newInstance]
    D --> E[JDK Proxy.newProxyInstance<br/>InvocationHandler = MapperProxy]
    E --> F[业务拿到 UserMapper 接口实例]
    F --> G[调用 findById]
    G --> H[MapperProxy.invoke]
    H --> I{是 Object 的方法<br/>toString equals hashCode?}
    I -->|是| J[直接处理]
    I -->|否| K[MapperMethod<br/>SqlCommand + MethodSignature]
    K --> L{SqlCommand 类型}
    L -->|SELECT| M[sqlSession.selectList / selectOne]
    L -->|INSERT UPDATE DELETE| N[sqlSession.insert / update / delete]
    M --> O[结果按 MethodSignature 转换<br/>单个对象 / List / Map / Cursor]
```

图解说明：

- Mapper 接口**不需要实现类**：MyBatis 用 JDK 动态代理生成，InvocationHandler 是 `MapperProxy`。这是「接口即 DAO」的底层原理。
- `MapperMethod` 在首次调用时创建并缓存，它包含 `SqlCommand`（statement id、命令类型）和 `MethodSignature`（返回值类型、参数名解析方式）。
- 返回值适配在 `MethodSignature` 里做：接口声明 `User` 就调 `selectOne`，声明 `List<User>` 就调 `selectList`，声明 `Map` 就用 `selectMap`。
- 因为是 JDK 动态代理，**Mapper 必须是接口**且方法不能是 `default`/`private` 之外的形式（default 方法走代理的 default 分支）。

## 插件机制

```mermaid
flowchart LR
    A[自定义 Interceptor<br/>@Intercepts + @Signature] --> B[注册到 Configuration.interceptorChain]
    B --> C[InterceptorChain.pluginAll 依次包装]
    C --> D[Plugin.wrap<br/>JDK 动态代理目标对象]
    D --> E{拦截点匹配?}
    E -->|匹配| F[执行 intercept<br/>Invocation.proceed 放行]
    E -->|不匹配| G[直接执行目标方法]
    F --> H[可在放行前后改写<br/>参数 / SQL / 结果]
```

图解说明：

- 插件本质是**动态代理**：对四大对象逐层包装，所以多个插件会形成嵌套的代理链（代理里套代理）。
- 拦截点用 `@Signature(type = Executor.class, method = "query", args = {...})` 精确声明，**参数类型数组必须完全匹配**否则不生效。
- 最常见的插件场景：SQL 改写（分页）、SQL 监控（慢查询日志）、数据脱敏、多租户条件注入。
- 插件能力很强但**风险也高**：改写 SQL 容易出错，嵌套代理层数多会影响性能，插件顺序依赖 `@Order` 或注册顺序。

```text
分页插件的工作位置（最典型的插件场景）

  Executor.query(...)          ← 插件拦截这里
       │
       ├─ ① 拦截并解析分页参数（pageNum / pageSize）
       ├─ ② 改写 SQL：外包一层 count 查询 + 加 limit
       ├─ ③ 修改 BoundSql 与 parameterMappings
       ├─ ④ invocation.proceed() 放行执行
       └─ ⑤ 拿到结果后处理（总记录数、结果集封装）

  关键点：分页插件改的是 BoundSql，
         而 BoundSql 是缓存 key 的一部分，
         所以分页查询通常不会误命中「不分页」的缓存。
```

图解说明：

- 分页插件必须在 `Executor.query` 拦截，而不是在 StatementHandler——因为 Executor 层还能拿到 `MappedStatement` 和 RowBounds。
- 「count 查询」是分页插件自己拼出来的，这带来一个隐患：复杂 SQL 的 count 写法可能有性能问题。
- 物理分页（改 SQL 加 limit）比内存分页（查全量再截取）好得多，后者数据量一大就 OOM。
- 插件改写 SQL 后要同步改 `parameterMappings`，否则参数绑定会错位。

## 与 Spring 整合

```text
MyBatis 原生                          MyBatis-Spring 整合后
─────────────────────────            ─────────────────────────
SqlSessionFactoryBuilder             SqlSessionFactoryBean
  ↓ 手动 build()                       ↓ 由 Spring 管理，注入 DataSource
SqlSessionFactory                    SqlSessionFactory（单例）
  ↓ 手动 openSession()                 ↓ SqlSessionTemplate 代理
SqlSession（每次手动开/关）             SqlSessionTemplate（线程安全，Spring 管理）
  ↓ 手动 commit()                      ↓ 自动参与 Spring 事务
Mapper 代理                           MapperFactoryBean / @MapperScan 扫描

关键差异
  · SqlSessionTemplate 是线程安全的：它每次调用都从 ThreadLocal 取当前 SqlSession
  · 事务交给 Spring 管：SqlSessionUtils 在 Spring 事务开启时绑定 SqlSession 到 ThreadLocal
  · 一级缓存因此变成「事务级」而不是「会话级」
  · Mapper 接口通过 @MapperScan 批量注册为 BeanDefinition（走 ImportBeanDefinitionRegistrar）
```

图解说明：

- 原生 MyBatis 的 SqlSession **不是线程安全的**，必须每次新建；`SqlSessionTemplate` 用代理 + ThreadLocal 解决并发问题。
- 整合 Spring 后一级缓存作用域**事实上变成事务级**：同一个 Spring 事务里多个 DAO 共享一个 SqlSession，事务结束才关闭。
- `@MapperScan` 的底层就是 Spring 的 `ImportBeanDefinitionRegistrar` 扩展点：扫描接口，为每个接口注册 `MapperFactoryBean`。
- 常见报错「Invalid bound statement (not found)」通常是 Mapper 接口和 XML 的 namespace / id 不匹配，或 XML 没被打包进 classpath。

## 常见误区

- **「MyBatis 有两级缓存所以查询很快」**：二级缓存一致性风险高、命中率低，生产上多数禁用；一级缓存只在同事务内有效。
- **「插件可以拦截任意方法」**：只能拦截四大对象的指定方法，参数签名必须精确匹配。
- **「Mapper 接口需要实现类」**：不需要，JDK 动态代理生成；但接口必须是 public 且不能是 final 类。
- **「一级缓存能关掉」**：不能完全关，只能靠 `flushCache="true"` 或 update 操作间接清空。
- **「读源码从 SqlSession 开始就行」**：还要先看 Configuration 的解析流程（XML → MappedStatement），否则不知道 SQL 从哪来。

## 相关笔记

- [spring源码分析](spring-source-code-analysis.md)
- [分库分表](../distributed-architecture/database-sharding.md)
- [分布式缓存技术](../distributed-architecture/distributed-cache-technology.md)
- [设计原则](../software-architecture/design-principles.md)
