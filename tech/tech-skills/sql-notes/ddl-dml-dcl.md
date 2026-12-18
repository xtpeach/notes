---
title: DDL/DML/DCL
notebook: 专业技能
section: SQL
source: OneNote 本地全文索引导出
---

# DDL/DML/DCL

> **一句话**：DDL 管「结构」、DML 管「数据」、DCL 管「权限」——分清这三层，就能判断一条 SQL 该由谁执行、能不能回滚、会锁住什么。

SQL（Structured Query Language，结构化查询语言）并不是一种单一性质的语言，而是一组「子语言」的集合。按照语句所作用的层次不同，业界普遍把它划分为 DDL、DML、DCL（部分资料还会再列出 DQL、TCL）。理解这组划分的关键，不是背下每个语句属于哪一类，而是理解**它们各自站在哪个抽象层次上操作**：DDL 操作的是「对象和对象的属性」，DML 操作的是「对象里包含的数据」，DCL 操作的是「谁有资格去碰这些对象和数据」。

原笔记的核心观点是：DDL 操作的「对象」包括对象本身及对象的属性，而且对象最小也比「记录」高一个层次。以表为例，CREATE 创建数据表，ALTER 更改该表的字段，DROP 删除这个表——从这里可以看出 DDL 所站的高度，它不会对具体的数据进行操作。DML 则相反，操作单位就是记录（行）。DCL 操作的则是数据库对象的权限，这些操作的确定使数据更加安全。

## 一、划分全景

| 类别 | 全称 | 操作对象 | 典型语句 |
| --- | --- | --- | --- |
| DDL | Data Definition Language，数据定义语言 | 数据库、表、视图、索引、序列等对象及其属性 | CREATE / ALTER / DROP / TRUNCATE / COMMENT / RENAME |
| DML | Data Manipulation Language，数据操控语言 | 对象中包含的数据（记录/行） | INSERT / UPDATE / DELETE / MERGE |
| DCL | Data Control Language，数据控制语言 | 数据库对象的权限 | GRANT / REVOKE |
| DQL | Data Query Language，数据查询语言 | 数据的读取 | SELECT |
| TCL | Transaction Control Language，事务控制语言 | 事务边界 | COMMIT / ROLLBACK / SAVEPOINT |

需要说明的是：把 SELECT 单独归为 DQL、把 COMMIT/ROLLBACK 归为 TCL，是国内教材常见的说法；在部分国外资料里，SELECT 被并入 DML，事务控制语句被并入 DCL。两种划分方式都不算错，只要在同一份文档内部保持一致即可。此外，TRUNCATE 究竟算 DDL 还是 DML 在不同数据库与不同资料里也有分歧（详见下文「常见问题」）。

```mermaid
mindmap
  root((SQL 子语言))
    DDL 数据定义
      作用对象 结构 schema
      CREATE
      ALTER
      DROP
      TRUNCATE
      RENAME / COMMENT
    DML 数据操控
      作用对象 记录 行
      INSERT
      UPDATE
      DELETE
      MERGE
    DQL 数据查询
      SELECT
    DCL 数据控制
      作用对象 权限
      GRANT
      REVOKE
    TCL 事务控制
      COMMIT
      ROLLBACK
      SAVEPOINT
```

图解说明：

- 脑图按「作用层次」分层：最外层是结构（DDL），往里是数据（DML/DQL），再往外一层是权限（DCL），TCL 则横跨 DML 的执行边界。
- 同一个动词在不同层次含义不同：`CREATE TABLE` 是造容器（DDL），`INSERT` 是往容器里放行（DML），`GRANT` 是决定谁能碰容器（DCL）。
- 分类有争议的只有边界项（SELECT 归 DQL 还是 DML、TRUNCATE 归 DDL 还是 DML、事务语句归 TCL 还是 DCL），主干部分各派一致。

```text
三类语句的作用范围（同心层）

   ┌─────────────────────────────────────────────┐
   │  DCL：谁有资格碰  （用户 / 角色 × 对象 × 权限）│
   │   ┌─────────────────────────────────────┐   │
   │   │ DDL：容器与容器的属性                │   │
   │   │   ┌─────────────────────────────┐   │   │
   │   │   │ DML：容器里的一行行记录      │   │   │
   │   │   │  ┌───┬───┬───┬───┐          │   │   │
   │   │   │  │行1│行2│行3│行4│  ← 操作单位 │   │   │
   │   │   │  └───┴───┴───┴───┘          │   │   │
   │   │   └─────────────────────────────┘   │   │
   │   │  表 / 列 / 索引 / 约束 / 视图         │   │
   │   └─────────────────────────────────────┘   │
   │  库 / 表空间 / 用户 / 角色                    │
   └─────────────────────────────────────────────┘

   越往里，粒度越细、操作越频繁、越依赖事务；
   越往外，粒度越粗、影响面越大、越难回滚。
```

图解说明：

- 这张同心图说明的是「DDL 站的高度比记录高一层」：DDL 改的是框本身，DML 改的是框里的格子，DCL 改的是「谁能看到这个框」。
- 影响面与粒度成反比：一条 DML 影响几行且可回滚，一条 `DROP TABLE` 影响整张表及其中全部数据且多数数据库不可回滚。
- 判断「该不该由应用执行」的依据也在这张图上：应用账号通常只被授予 DML/DQL 权限，DDL 与 DCL 留在 DBA 侧——这也是最小权限原则的落点。

## 二、DDL：数据定义语言

### 2.1 是什么

DDL 用于操作对象和对象的属性。这种对象包括数据库本身，以及数据库对象，像：表、视图等等。DDL 对这些对象和属性的管理和定义具体表现在 CREATE、DROP 和 ALTER 上。特别注意 DDL 操作的「对象」的概念——「对象」包括对象及对象的属性，而且对象最小也比记录大一个层次。

换句话说，DDL 关心的是**结构（schema）**，而不是**内容（data）**。它的操作粒度是「表」「列」「索引」「约束」这类容器与容器上的定义，而不是表里的某一行。

### 2.2 核心机制：隐式提交

DDL 在大多数关系型数据库中具有**隐式提交（implicit commit）**的特性：执行一条 DDL 语句前后，当前事务会被自动提交，因此 DDL 一般不能回滚。这是一条非常容易被忽视、却频繁在生产环境造成事故的性质。

- **Oracle**：DDL 前后自动提交，DDL 不可回滚。
- **MySQL / MariaDB**：DDL 同样隐式提交，`BEGIN` 开启的事务遇到 `CREATE TABLE` 会被立刻提交。
- **SQL Server**：DDL 在多数情况下可回滚（属于可回滚的 DDL），但也会在执行前后影响事务状态，具体行为以具体版本为准。
- **PostgreSQL**：DDL 是事务性的，可以在事务块内执行并 `ROLLBACK`，这是它与上述产品的显著差异。

因此，**不要指望用 ROLLBACK 撤销一条 DROP TABLE 或 ALTER TABLE**。在生产环境执行 DDL 之前，正确的做法是先备份、先在测试环境验证、准备好回滚脚本（反向 DDL），而不是依赖事务。

```mermaid
sequenceDiagram
    participant App as 客户端
    participant DB as 数据库（MySQL / Oracle 行为）
    App->>DB: BEGIN
    App->>DB: UPDATE t_employee SET salary = salary * 1.1
    Note over DB: 事务内，未提交
    App->>DB: CREATE TABLE t_log (...)
    Note over DB: DDL 触发隐式提交！<br/>前面的 UPDATE 被一并提交
    App->>DB: ROLLBACK
    Note over DB: 只回滚 DDL 之后的内容<br/>UPDATE 已经永久生效
```

图解说明：

- 隐式提交的时机在 DDL **执行前后**：DDL 之前的未提交 DML 被强制提交，DDL 本身也不进入事务日志的回滚范围。
- 因此「先改数据、再改结构、最后一起回滚」这种写法在 MySQL、Oracle 里根本不成立，PostgreSQL 因支持事务性 DDL 才是例外。
- 生产上执行 DDL 的安全姿势是把它当成**不可撤销的发布动作**：提前备份、预演、准备好反向 DDL 脚本，而不是包在事务里。

### 2.3 常用语句与示例

**创建表**

```sql
-- 创建员工表：DDL 定义的是结构（列名、类型、约束）
CREATE TABLE t_employee (
    id          BIGINT       NOT NULL,          -- 主键，非空
    emp_no      VARCHAR(32)  NOT NULL,          -- 工号
    emp_name    VARCHAR(64)  NOT NULL,
    dept_id     INT          NULL,              -- 允许为空
    salary      DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    hire_date   DATE         NOT NULL,
    CONSTRAINT pk_t_employee PRIMARY KEY (id),
    CONSTRAINT uk_t_employee_emp_no UNIQUE (emp_no)
);
```

说明：上面这条语句成功执行后，数据库中多了一个名叫 `t_employee` 的对象；它不产生任何数据行。不同数据库在自增主键、注释语法上写法不一（MySQL 用 `AUTO_INCREMENT`，Oracle/PostgreSQL 常用序列或 `GENERATED ... AS IDENTITY`），具体以具体版本为准。

**修改表结构**

```sql
-- 增加一个列：对象属性的增补
ALTER TABLE t_employee ADD COLUMN email VARCHAR(128);

-- 修改列类型（不同数据库语法不同，MySQL 用 MODIFY，Oracle 用 MODIFY，SQL Server/PostgreSQL 用 ALTER COLUMN）
ALTER TABLE t_employee ALTER COLUMN email VARCHAR(256);

-- 删除列
ALTER TABLE t_employee DROP COLUMN email;

-- 增加约束
ALTER TABLE t_employee ADD CONSTRAINT ck_salary CHECK (salary >= 0);
```

注意：ALTER 在大表上通常是「重写表」级别的操作，可能长时间锁表并产生大量日志。在 MySQL 中，`ADD COLUMN` 是否需要重建整表取决于版本与列位置（8.0 支持 INSTANT/INPLACE 算法），生产上务必先确认。

**删除表**

```sql
-- 删除表结构及其数据
DROP TABLE t_employee;

-- 加 IF EXISTS 避免对象不存在时报错（并非所有数据库都支持）
DROP TABLE IF EXISTS t_employee;
```

**其他常见 DDL**

```sql
-- 创建视图：DDL 作用于视图这一对象
CREATE VIEW v_employee_dept AS
SELECT e.emp_no, e.emp_name, d.dept_name
FROM   t_employee e
JOIN   t_department d ON d.id = e.dept_id;

-- 创建索引：索引也是对象，其属性包括列组合、是否唯一等
CREATE INDEX idx_t_employee_dept ON t_employee (dept_id);

-- 注释：给对象或列加上说明属性
COMMENT ON TABLE t_employee IS '员工主表';

-- 重命名对象
ALTER TABLE t_employee RENAME TO t_emp;
```

### 2.4 DDL 的典型输出与验证

DDL 执行成功通常只返回「影响行数」类之外的结构性反馈，例如 `Query OK, 0 rows affected`（MySQL）或 `Table created.`（Oracle SQL*Plus）。验证方式是查询数据字典：

```sql
-- MySQL / PostgreSQL：查看表结构
DESC t_employee;

-- 标准 SQL（PostgreSQL、SQL Server、Oracle 12c+）：查数据字典
SELECT column_name, data_type, is_nullable
FROM   information_schema.columns
WHERE  table_name = 't_employee';
```

## 三、DML：数据操控语言

### 3.1 是什么

DML（Data Manipulation Language 数据操控语言）用于操作数据库对象中包含的数据，也就是说操作的单位是记录。INSERT 增记录、UPDATE 改记录、DELETE 删记录（以及 MERGE 做「有则更新、无则插入」），它们都不改变表的结构，只改变表里的内容。

DML 与 DDL 的关键差别有三点：

1. **粒度不同**：DML 以行为单位，DDL 以对象/属性为单位。
2. **可回滚性不同**：DML 属于事务范畴，可以通过 `ROLLBACK` 撤销；DDL 在多数数据库中不可回滚（见 2.2）。
3. **锁的范围不同**：DML 加的是行级锁（具体取决于隔离级别与存储引擎），DDL 往往需要更重的结构锁。

### 3.2 常用语句与示例

**插入**

```sql
-- 显式指定列名（推荐：列顺序变化时不受影响）
INSERT INTO t_employee (id, emp_no, emp_name, dept_id, salary, hire_date)
VALUES (1, 'E0001', '张三', 10, 15000.00, DATE '2020-03-01');

-- 一次插入多行
INSERT INTO t_employee (id, emp_no, emp_name, dept_id, salary, hire_date)
VALUES (2, 'E0002', '李四', 10, 12000.00, DATE '2021-07-15'),
       (3, 'E0003', '王五', 20, 18000.00, DATE '2019-01-20');
```

输出说明：成功时返回受影响行数，例如 `3 rows affected`；数据行数发生变化，但表结构不变。

**更新**

```sql
-- 给 10 号部门的员工统一涨薪 10%
UPDATE t_employee
SET    salary = salary * 1.10
WHERE  dept_id = 10;
```

**这是 DML 中最危险的操作**：`WHERE` 写漏或写错会导致全表被改。生产上建议：先写 `SELECT` 验证 `WHERE` 命中的行，确认无误后再把 `SELECT` 改成 `UPDATE`；并在事务里执行、确认结果后再 `COMMIT`。

```mermaid
flowchart TD
    A[要改一批数据] --> B[先用 SELECT 写好 WHERE 条件]
    B --> C{命中行数符合预期?}
    C -->|否| B
    C -->|是| D[BEGIN 开启事务]
    D --> E[把 SELECT 改成 UPDATE / DELETE]
    E --> F[再 SELECT 一次核对结果]
    F --> G{结果正确?}
    G -->|否| H[ROLLBACK 撤销]
    G -->|是| I[COMMIT 提交]
    H --> B
    I --> J[结束]
    E -.漏写 WHERE.-> K[全表被改<br/>靠事务回滚兜底]
```

图解说明：

- 核心习惯只有一条：**先 SELECT 验证再改成写语句**，把「猜命中范围」变成「看命中行数」，这是成本最低的防呆手段。
- 事务是兜底不是保障：它能把写错的 UPDATE 撤回来，但前提是还没有 COMMIT，且后续没有 DDL 把事务隐式提交掉。
- 客户端层的额外保险（`sql_safe_updates`、`--safe-updates`）会在没有 WHERE 或未走索引时直接拒绝执行，适合作为团队默认开关。

```sql
-- 先验证
SELECT id, emp_no, salary FROM t_employee WHERE dept_id = 10;

-- 再执行
BEGIN;   -- 或 START TRANSACTION
UPDATE t_employee SET salary = salary * 1.10 WHERE dept_id = 10;
-- 检查结果，确认后再提交
COMMIT;  -- 有问题则 ROLLBACK;
```

**删除**

```sql
-- 删除指定行
DELETE FROM t_employee WHERE id = 3;

-- 清空整表数据但保留结构
DELETE FROM t_employee;
```

`DELETE` 是逐行删除（会写日志、触发器会被逐行触发），属于 DML，可在事务中回滚。

**查询（DQL）**

```sql
SELECT dept_id, COUNT(*) AS cnt, AVG(salary) AS avg_salary
FROM   t_employee
GROUP  BY dept_id
HAVING COUNT(*) > 1
ORDER  BY avg_salary DESC;
```

### 3.3 DML 与事务

DML 语句天然处在事务之中，遵循 ACID：

- **原子性（Atomicity）**：一组 DML 要么全部生效，要么全部撤销。
- **一致性（Consistency）**：约束（主键、唯一、外键、CHECK）在事务前后都成立。
- **隔离性（Isolation）**：并发事务之间互不干扰，由隔离级别控制。
- **持久性（Durability）**：提交后即使掉电也不丢（依赖日志与刷盘策略）。

```sql
BEGIN;
INSERT INTO t_employee (id, emp_no, emp_name, dept_id, salary, hire_date)
VALUES (10, 'E0010', '赵六', 30, 9000.00, DATE '2023-05-01');
SAVEPOINT sp1;                       -- 设置保存点
UPDATE t_employee SET salary = -1 WHERE id = 10;   -- 假设这条会违反 CHECK 约束
ROLLBACK TO SAVEPOINT sp1;           -- 只撤销到保存点，插入保留
COMMIT;
```

## 四、DCL：数据控制语言

### 4.1 是什么

DCL（Data Control Language 数据控制语句）的操作是数据库对象的权限，这些操作的确定使数据更加的安全。它的作用对象不是数据本身，而是「谁能对哪些对象做什么」。

### 4.2 DCL 的主要语句（操作）

- **GRANT 语句**：允许对象的创建者给某用户或某组或所有用户（PUBLIC）某些特定的权限。
- **REVOKE 语句**：可以废除某用户或某组或所有用户访问权限。

### 4.3 DCL 的操作对象（用户）

此时的用户指的是**数据库用户**。注意它不是操作系统用户（尽管某些数据库如 PostgreSQL、Oracle 可以配置为「外部认证」把二者关联起来），也不是某个应用里的业务账号角色。一个数据库用户可以拥有自己的 schema、可以被授予若干系统权限和对象权限，也可以被授予角色（Role），再由角色批量承载权限。

权限通常分两类：

- **系统权限 / 全局权限**：不针对具体对象，如 `CREATE TABLE`、`CREATE SESSION`（Oracle）、`CREATE USER`。
- **对象权限**：针对具体对象，如对某张表的 `SELECT`/`INSERT`/`UPDATE`/`DELETE`，对某视图的 `SELECT`，对存储过程的 `EXECUTE`。

### 4.4 典型示例

标准 SQL 写法（PostgreSQL、SQL Server、Oracle 的基本形式一致，细节以具体版本为准）：

```sql
-- 创建用户（多数数据库需要先建用户，MySQL 中 CREATE USER 属于用户管理语句）
CREATE USER app_reader IDENTIFIED BY 'YourStrongPassword';

-- 授予对单张表的查询权限
GRANT SELECT ON t_employee TO app_reader;

-- 授予多张表的读写权限
GRANT SELECT, INSERT, UPDATE, DELETE ON t_employee TO app_writer;

-- 授予带授权能力的权限：被授予者可把该权限再授予他人
GRANT SELECT ON t_employee TO app_reader WITH GRANT OPTION;

-- 授予所有权限（不同数据库对 ALL 的范围定义不同，慎用）
GRANT ALL PRIVILEGES ON t_employee TO app_admin;

-- 授予 PUBLIC：所有用户都获得该权限
GRANT SELECT ON t_department TO PUBLIC;

-- 授予系统权限（Oracle 风格）
GRANT CREATE TABLE, CREATE VIEW TO app_dev;

-- 回收权限
REVOKE INSERT, UPDATE, DELETE ON t_employee FROM app_writer;

-- 回收授权能力（SQL Server 语法）
REVOKE GRANT OPTION FOR SELECT ON t_employee FROM app_reader CASCADE;

-- 回收角色
REVOKE role_readonly FROM app_reader;
```

MySQL 的语法风格略有差异（权限名与 ON 的对象写法不同）：

```sql
-- MySQL：对某个库的全部表授予权限
GRANT SELECT, INSERT ON demo.* TO 'app_reader'@'%';

-- 查看某个用户的权限
SHOW GRANTS FOR 'app_reader'@'%';

-- 回收
REVOKE INSERT ON demo.* FROM 'app_reader'@'%';

-- 权限变更后刷新（多数情况下 GRANT/REVOKE 即时生效，某些场景需要刷新）
FLUSH PRIVILEGES;
```

说明：MySQL 中「用户」由 `用户名@主机名` 共同标识，`'app_reader'@'%'` 与 `'app_reader'@'localhost'` 是两个不同的用户，这是新手最常踩的坑之一。

```mermaid
flowchart LR
    A[数据库管理员 DBA] -->|GRANT CREATE TABLE<br/>系统权限| B[用户 app_dev]
    A -->|GRANT SELECT<br/>对象权限| C[用户 app_reader]
    A -->|GRANT SELECT,INSERT<br/>UPDATE,DELETE| D[用户 app_writer]
    A -->|GRANT SELECT| E[PUBLIC 所有用户]
    F[角色 role_readonly] -->|承载一组权限| C
    A -->|GRANT role_readonly| C
    C -->|WITH GRANT OPTION<br/>可再转授| G[其他用户]
    A -->|REVOKE INSERT,UPDATE| D
    D -->|权限收回后| H[仅剩 SELECT / DELETE]
```

图解说明：

- 权限授予是一条**可传递的链**：角色把一组权限打包再授予用户，`WITH GRANT OPTION` 又允许用户继续往下传，所以权限的扩散路径必须被记录和审计。
- `REVOKE` 只摘掉被点名的权限项，不会连带收回通过该权限再转授出去的部分（除非显式使用 `CASCADE`），因此回收时要沿着链路逐级处理。
- 把权限授予 `PUBLIC` 等于授予所有未来用户，是最容易被忽略的权限放大方式；常规做法是只给角色授权，再把角色授予具体用户。

### 4.5 权限验证

```sql
-- Oracle：查看当前用户拥有的对象权限
SELECT * FROM user_tab_privs;

-- PostgreSQL / SQL Server：查看表上的授权情况
SELECT grantee, privilege_type
FROM   information_schema.role_table_grants
WHERE  table_name = 't_employee';
```

## 五、三者的对比与协同

| 维度 | DDL | DML | DCL |
| --- | --- | --- | --- |
| 操作对象 | 数据库对象及属性 | 对象中的记录 | 对象的权限 |
| 典型语句 | CREATE / ALTER / DROP | INSERT / UPDATE / DELETE | GRANT / REVOKE |
| 粒度 | 对象、属性 | 行 | 用户/角色 × 对象 × 权限 |
| 是否改变结构 | 是 | 否 | 否 |
| 是否可回滚 | 多数数据库不可 | 可 | 多数数据库隐式提交，不可回滚 |
| 典型使用者 | DBA、建模人员 | 业务开发、业务程序 | DBA、安全管理员 |

一个完整的业务生命周期往往三类语句都要用到：先用 DDL 建表建索引，再用 DCL 给应用账号开通最小权限，最后由应用通过 DML 读写数据。理解它们的分工，有助于判断一条语句「什么时候能撤销」「会不会锁表」「需要什么权限」。

```text
一条语句的"执行影响面"排序（从轻到重）

  语句                         影响面                能否撤销
  ────────────────────────────────────────────────────────────
  SELECT ... WHERE id = 1      一行（读）            无需撤销
  UPDATE ... WHERE id = 1      一行                  ROLLBACK
  UPDATE ... WHERE dept = 10   若干行                ROLLBACK
  UPDATE 漏写 WHERE            整表所有行            ROLLBACK（别依赖）
  DELETE FROM 整表             整表数据，结构保留    ROLLBACK，但很慢
  TRUNCATE TABLE               整表数据，结构保留    多数库不可回滚
  ALTER TABLE ADD COLUMN       表结构 + 可能重写表  多数库不可回滚
  DROP TABLE                   表结构 + 全部数据    多数库不可回滚
  GRANT / REVOKE               权限体系              多数库不可回滚
  ────────────────────────────────────────────────────────────
  锁的范围：行锁 → 表数据锁 → 元数据锁（MDL）→ 库级
  常见误解："DELETE 一行只是行锁" —— DDL 排的是 MDL，
          一条 ALTER 就能把整表的所有读写全部堵住。
```

图解说明：

- 影响面排序可以作为「审批级别」的依据：读与单行写归业务开发，整表变更与结构变更归 DBA，权限变更归安全管理员。
- 关键分水岭在 `TRUNCATE` 与 `ALTER`/`DROP`：它们不仅影响面大，而且在多数数据库里脱离了事务的保护。
- 锁的层次同样要留意：DML 的行锁只阻塞同行，而 DDL 需要的元数据锁会让整表的读写排队，这就是「大表 ALTER 期间业务全线卡死」的成因。

```mermaid
flowchart LR
    A[业务需求] --> B[DDL 建表 / 建索引]
    B --> C[DCL 给应用账号最小权限]
    C --> D[应用通过 DML 读写数据]
    D --> E{需要加字段?}
    E -->|是| F[DDL ALTER<br/>需 DBA + 变更窗口]
    F --> C
    E -->|否| G[TCL COMMIT / ROLLBACK]
    G --> D
    D --> H{要下线?}
    H -->|是| I[DCL REVOKE 回收权限]
    I --> J[DDL DROP 归档清理]
```

图解说明：

- 这条链路对应真实的系统生命周期：结构先行、权限其次、数据最后；下线时顺序相反——先断权限再删结构，避免遗留账号还能访问已无人维护的对象。
- 每一环的「执行者」不同：DDL 与 DCL 在 DBA/安全侧，DML 与 TCL 在应用侧，职责边界由权限配置（而不是约定）来保证。
- 权限回收是最容易漏掉的一步：对象删了但授权还在，会在下次重建同名对象时被自动继承，形成隐蔽的权限残留。

## 六、常见问题与注意事项

**1. TRUNCATE 算 DDL 还是 DML？**

这是最常被追问的一条。`TRUNCATE TABLE` 清空表数据、保留表结构，从效果看像 DML；但在多数数据库实现中它走的是「重建/重置存储」的路径，不逐行写日志、不能按行回滚，且会隐式提交，因此很多资料把它归为 DDL。实务结论：无论归哪一类，**都不要把它当作可以 ROLLBACK 的 DELETE 来用**。

```sql
-- DML：逐行删除，可回滚，触发器逐行触发
DELETE FROM t_employee;

-- 通常视为 DDL：整体清空，多数数据库中隐式提交、不可回滚
TRUNCATE TABLE t_employee;
```

**2. 执行 DDL 后之前的事务「消失」了**

在 MySQL、Oracle 中，一个未提交的 DML 事务后面跟着一条 DDL，DDL 会把前面的 DML 一并提交。所以「先改数据再改结构、最后一起回滚」的写法在这些数据库里是不成立的。

**3. DML 不写 WHERE**

`UPDATE`/`DELETE` 漏写 `WHERE` 等于全表操作。防御措施：用事务包裹、设置 `sql_safe_updates`（MySQL 客户端的 `--safe-updates` 模式）、执行前先 `SELECT` 计数。

**4. 权限过大**

`GRANT ALL`、把应用账号给成 DBA、把对象权限授予 `PUBLIC`，都会放大事故半径。推荐做法是**最小权限原则**：只授予必需的权限、只授予必需的对象，并且优先通过角色（Role）批量管理，避免逐个用户授权。

**5. 忘记回收权限**

人员离职、系统下线后权限不回收，是常见的安全隐患。建议定期审计权限清单（查询数据字典），把「谁有什么权限」纳入变更流程。

**6. 版本差异**

本文给出的语法以标准 SQL 与主流关系型数据库的通用写法为主。各产品的具体关键字、数据字典视图名、权限名、是否支持 `IF EXISTS`、是否支持事务性 DDL，都存在差异，**以具体版本与官方文档为准**，上线前务必在目标环境上实测。

## 七、小结

- **DDL** 操作对象与对象的属性（库、表、视图、索引及其定义），典型语句是 CREATE / ALTER / DROP，它站在比记录更高的层次上，不触碰具体数据；多数数据库中 DDL 会隐式提交、不可回滚。
- **DML** 操作对象中包含的数据，单位是记录，典型语句是 INSERT / UPDATE / DELETE；它处在事务之中，可以 COMMIT / ROLLBACK。
- **DCL** 操作数据库对象的权限，核心就是两条：**GRANT 授权、REVOKE 收回**，操作对象是数据库用户（或角色、PUBLIC）。
- 三者的分层，本质上是「结构 / 数据 / 权限」的分层。把这三层分清楚，就能判断一条 SQL 该由谁执行、能否撤销、会锁住什么、需要什么权限。

## 相关笔记

- 无（本主题暂无其他笔记）
