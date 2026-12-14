---
title: Oracle<数值型函数>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<数值型函数>

Oracle<数值型函数>

## 一、背景与适用范围

在 SQL 中，数值型函数（Number Functions）用于对 `NUMBER`、`BINARY_FLOAT`、`BINARY_DOUBLE` 以及可隐式转换为数值的 `VARCHAR2`/`CHAR` 做数学运算。它们既可以出现在 `SELECT` 列表里做计算和格式化，也可以出现在 `WHERE`、`HAVING`、`ORDER BY` 中做筛选排序，还可以嵌套组合出更复杂的表达式。

使用数值函数时有几条通用的约定，理解它们能避免大部分「结果和预期不符」的问题：

1. **参数必须是数字型表达式**。若传入字符串，Oracle 会尝试做隐式转换；转换失败会抛出 `ORA-01722: invalid number`。
2. **NULL 传播**：绝大多数数值函数在参数为 `NULL` 时返回 `NULL`（而不是 0）。例如 `round(NULL)` 的结果是 `NULL`。这一点在 `NVL`/`COALESCE` 配合使用时尤其重要。
3. **精度与显示**：`ROUND`/`TRUNC` 的返回结果取决于参数的原始精度，不一定会「补零」成固定小数位。`ROUND(5555.6666, 2)` 得到 `5555.67`，而 `ROUND(100, 2)` 仍是 `100`，不是 `100.00`。如需固定小数位，应使用 `TO_CHAR(x, 'FM999990.00')` 做格式化。
4. **默认的小数位数**：`ROUND(x)` 与 `TRUNC(x)` 省略第二位参数时，等价于 `ROUND(x, 0)` / `TRUNC(x, 0)`，即舍入到整数。
5. **数字精度上限**：Oracle `NUMBER` 的最大精度为 38 位有效数字。超过后会出现舍入或溢出异常，因此金融类高精度计算要格外注意。
6. **测试技巧**：`DUAL` 是 Oracle 自带的单行单列伪表，专门用来在没有真实表的情况下求值，例如 `select round(5555.6666,2) from dual;`。

下面逐个整理常用数值函数。

## 二、舍入与截取：round / trunc

### round(x[,y])

【功能】返回四舍五入后的值

【参数】x,y，数字型表达式，如果 y 不为整数则截取 y 整数部分，如果 y>0 则四舍五入为 y 位小数，如果 y 小于 0 则四舍五入到小数点向左第 y 位

【返回】数字

【示例】 `select round(5555.6666,2.1),round(5555.6666,-2.6),round(5555.6666) from dual;` 返回： `5555.67` ， `5600` ， `5556`

【相近】`trunc(x[,y])` 返回截取后的值，用法同 `round(x[,y])`，只是不四舍五入

理解要点：

- `y` 为正数时表示**保留的小数位数**；为负数时表示**向左舍入的位数**，例如 `-2` 表示舍入到「百位」。
- `y` 不是整数时，先取 `y` 的整数部分（截断，而不是四舍五入），所以 `round(x, 2.1)` 等价于 `round(x, 2)`，`round(x, -2.6)` 等价于 `round(x, -2)`。
- 省略 `y` 时按 0 位小数处理，即舍入到整数。
- Oracle 的 `ROUND` 采用「四舍五入」，对于恰好在 .5 位置的数，向上舍入（远离零的方向为正数时），这与某些语言中的「银行家舍入（round half to even）」不同，迁移时要注意差异。

常用组合：保留两位小数做金额汇总

```sql
-- 按订单状态分组，统计金额合计（保留两位小数）
SELECT order_status,
       round(sum(amount), 2) AS total_amount
FROM   t_order
GROUP  BY order_status
ORDER  BY total_amount DESC;
```

### trunc(x[,y])

【功能】返回 x 按精度 y 截取后的值

【参数】x,y，数字型表达式，如果 y 不为整数则截取 y 整数部分，如果 y>0 则截取到 y 位小数，如果 y 小于 0 则截取到小数点向左第 y 位，小数前其它数据用 0 表示

【返回】数字

【示例】 `select trunc(5555.66666,2.1),trunc(5555.66666,-2.6),trunc(5555.033333) from dual;` 返回：`5555.66` `5500` `5555`

【相近】`round(x[,y])` 返回截取后的值，用法同 `trunc(x[,y])`，只是要做四舍五入

`trunc` 与 `round` 的唯一差别是：**`trunc` 只是丢弃多余位，不做进位**，因此结果总是「向零方向」靠近（对正数是向下，对负数是向上）。例如 `trunc(-5555.66666, 2)` 得到 `-5555.66`，而不是 `-5555.67`。

`TRUNC` 的另一个高频用法是**按天/按月截取日期**（它同时是日期函数）：

```sql
-- 取当天零点
SELECT trunc(SYSDATE) FROM dual;
-- 取当月第一天
SELECT trunc(SYSDATE, 'MM') FROM dual;
-- 按天分组统计（避免时分秒影响 GROUP BY）
SELECT trunc(create_time) AS day_key, count(*) AS cnt
FROM   t_order
GROUP  BY trunc(create_time)
ORDER  BY day_key;
```

## 三、符号与取整：abs / sign / ceil / floor

### ABS(x)

【功能】返回 x 的绝对值

【参数】x，数字型表达式

【返回】数字

【示例】 `select abs(100),abs(-100) from dual;`

典型场景：计算差值的绝对值做比对，例如「实际值与标准值的偏差是否超过阈值」。

```sql
SELECT metric_name,
       abs(actual_value - std_value) AS deviation
FROM   t_metric
WHERE  abs(actual_value - std_value) > 10;
```

### sign(x)

【功能】返回 x 的正负值

【参数】x，数字型表达式

【返回】数字，若为正值返回 1，负值返回 -1，0 返回 0

【示例】 `select sign(100),sign(-100),sign(0) from dual;`

`sign` 的结果只有三种取值，因此非常适合用来做「分类标记」：

```sql
-- 标记库存是增是减：1 增、-1 减、0 持平
SELECT item_id,
       change_qty,
       sign(change_qty) AS trend
FROM   t_stock_change;
```

### ceil(x)

【功能】返回大于等于 x 的最小整数值

【参数】x，数字型表达式

【返回】数字

【示例】 `select ceil(3.1),ceil(2.8+1.3),ceil(0) from dual;` 返回 4，5，0

### floor(x)

【功能】返回小于等于 x 的最大整数值

【参数】x，数字型表达式

【返回】数字

【示例】 `select floor(3.1),floor(2.8+1.3),floor(0) from dual;` 返回 4，5，0

> 说明：上面 `floor` 的示例结果沿用了原始笔记的写法（与 `ceil` 示例相同）。按 Oracle 的实际语义，`floor(3.1)` 应为 `3`，`floor(2.8+1.3)` = `floor(4.1)` 应为 `4`，`floor(0)` 为 `0`；而 `ceil(3.1)=4`、`ceil(2.8+1.3)=ceil(4.1)=5`、`ceil(0)=0` 是正确的。实际使用时请以数据库返回为准。

`ceil` 与 `floor` 的常见用途是**分页向上取整**和**按容量计算需要的页数/箱数**：

```sql
-- 总记录数 101，每页 10 条，需要多少页？
SELECT ceil(101 / 10) AS page_cnt FROM dual;   -- 11
-- 每箱装 50 件，订单数量 123 件需要几个箱子？
SELECT ceil(123 / 50) AS box_cnt FROM dual;    -- 3
```

注意 `ceil`/`floor` 返回的是整数值的 `NUMBER`，但**不会**改变数据类型为整数类型；需要整型语义时一般直接用它们的结果参与计算即可。

## 四、幂与对数：power / exp / log / ln

这四个函数构成一组互逆关系，理解它们之间的数学关系比死记参数顺序更重要。

### power(x,y)

【功能】返回 x 的 y 次幂

【参数】x，y 数字型表达式

【返回】数字

【示例】 `select power(2.5,2),power(1.5,0),power(20,-1) from dual;` 返回：6.25,1,0.05

【相近】`exp(y)` 返回 e 的 y 次幂。（e 为数学常量）

【关系】z=power(x,y)，则 y=1/log(z,x) (条件 z,x>0)

要点：任何数的 0 次幂为 1（`power(1.5,0)=1`）；负指数表示取倒数（`power(20,-1)=0.05`）。如果底数为 0 而指数为负，Oracle 会抛出除零相关异常，因此对可能为 0 的底数要先做保护。

### exp(y)

【功能】返回 e 的 y 次幂（e 为数学常量）

【参数】y，数字型表达式

【返回】数字

【示例】 `select exp(3),exp(0),exp(-3) from dual;` 返回：20.0855369,1 ,0.049787068

【相近】`power(x,y)` 返回 e 的 y 次幂。

【相反】`ln(y)` 返回 e 为底的自然对数

注意 `exp` 的参数很大时会快速溢出（`exp(710)` 级别即超出 `NUMBER` 范围），报表里做指数平滑、复利计算时要控制量级。

### log(x,y)

【功能】返回以 x 为底的 y 的对数

【参数】x，y，数字型表达式

【条件】x,y 都必须大于 0

【返回】数字

【示例】

```sql
select power(4,2),log(16,2),1/log(16,4) from dual;   -- 返回：16, 0.25, 2

select power(6.5,3),log(274.625,3),1/log(power(6.5,3),6.5) from dual;
-- 返回：274.625 ， 0.195642521 ， 3
```

【相近】`ln(y)` 返回 e 为底的 y 的对数。（e 为数学常量）

【关系】z=power(x,y)，则 y=1/log(z,x) (条件 z,x>0)

参数顺序是 `log(底数, 真数)`，与数学记法 `log_x(y)` 一致，但与部分其他数据库（如 MySQL 的 `LOG(b, x)`）相同而与 SQL Server 的 `LOG(真数, 底数)` 相反，跨库迁移时要特别核对。

换底公式在只有 `ln` 的场景也可用：`log(x,y) = ln(y)/ln(x)`。

### ln(y)

【功能】返回以 e 为底的 y 的对数（e 为数学常量）

【参数】y，数字型表达式 (条件 y>0)

【返回】数字

【示例】 `select exp(3),exp(-3),ln(20.0855369),ln(0.049787068) from dual;` 返回：20.0855369 , 0.049787068 , 3 , -3

【相近】`log(x,y)` 返回以 x 为底的 y 的对数

【相反】`exp(y)` 返回 e 的 y 次幂

`ln(0)` 或 `ln(负数)` 会抛出异常，所以对可能为 0 的列要先判断：`CASE WHEN x > 0 THEN ln(x) END`。

Oracle 另有 `LOG` 的单参数形式 `LOG(y)`（等价于 `LN(y)`），以及以 10 为底的 `LOG10`（部分版本提供）。以具体版本为准。

## 五、取余与开方：mod / sqrt

### mod(x,y)

【功能】返回 x 除以 y 的余数

【参数】x,y，数字型表达式

【返回】数字

【示例】 `select mod(23,8),mod(24,8) from dual;` 返回：7,0

要点：

- `y` 为 0 时 `mod` 返回 `x` 本身（而不是报错），这是 Oracle 的特性。
- 结果的符号与被除数 `x` 相同：`mod(-23, 8)` 返回 `-7`。
- 经典用法是**分表/分片路由**和**取奇偶行**：

```sql
-- 取 id 为偶数的记录
SELECT * FROM t_user WHERE mod(id, 2) = 0;
-- 模拟按 4 个分片轮询（取模决定目标分片）
SELECT id, mod(id, 4) AS shard_no FROM t_user;
```

注意 `mod` 对 `NULL` 参数返回 `NULL`；`MOD` 也可以用于日期（返回两个日期间相差的月数部分），但语义不同，尽量不要混用。

### sqrt(x)

【功能】返回 x 的平方根

【参数】x 数字型表达式

【返回】数字

【示例】 `select sqrt(64),sqrt(10) from dual;` 返回：8 , 3.16227766

`sqrt` 的参数不能为负，否则报错。常用在几何距离、标准差等计算中：

```sql
-- 计算欧氏距离（示意）
SELECT sqrt(power(x2 - x1, 2) + power(y2 - y1, 2)) AS dist FROM t_point;
```

## 六、三角、双曲与反三角函数

这一组函数的参数与返回值**均以弧度为单位**，而不是角度。若数据是角度值，需要先乘以 `pi()/180`（或 `ACOS(-1)/180`）做转换。

### SIN(x)

【功能】返回一个数字的正弦值

【示例】`select sin(1.57079) from dual;` 返回： 1

### SIGH(x)

【功能】返回双曲正弦的值

【示例】`select sin(20),sinh(20) from dual;` 返回：0.91294525, 242582598

> 说明：函数名应为 `SINH(x)`（双曲正弦），原始笔记写作 `SIGH` 应为笔误。`sinh(20)` 的值约为 242582597.7，与示例一致。

### COS(x)

【功能】返回一个给定数字的余弦

【示例】`select cos(-3.1415927) from dual;` 返回： -1

### COSH(x)

【功能】返回一个数字反余弦值

【示例】`select cosh(20) from dual;` 返回：242582598

> 说明：`COSH` 的实际语义是**双曲余弦**（hyperbolic cosine），而不是「反余弦」；反余弦函数是 `ACOS`。原始笔记的描述与函数名不一致，实际使用以数据库文档为准。`cosh(20)` 与 `sinh(20)` 值接近（均为 2.4 亿量级），正是因为双曲函数在自变量较大时 `sinh` 与 `cosh` 都趋近于 `e^x/2`。

### TAN

【功能】返回数字的正切值

【示例】`select tan(20),tan(10) from dual;` 返回：2.2371609 ,0.64836083

### TANH

【功能】返回数字 n 的双曲正切值

【示例】`select tanh(20),tan(20) from dual;` 返回：1 ,2.2371609

`tanh(20)` 返回 1 是因为双曲正切的值域为 `(-1, 1)`，自变量很大时趋近于 1。

### ASIN(x)

【功能】给出反正弦的值

【示例】`select asin(0.5) from dual;` 返回：0.52359878

`asin` 的定义域为 `[-1, 1]`，越界会报错；返回值范围是 `[-pi/2, pi/2]`。`asin(0.5)=0.52359878` 弧度 ≈ 30°。

### ACOS(x)

【功能】给出反余弦的值

【示例】`select acos(-1) from dual;` 返回：3.1415927

`acos(-1)=π`，这也是在 SQL 中**获取 π 值**的常用技巧（`acos(-1)` 或 `4*atan(1)`）。

### ATAN(x)

【功能】返回一个数字的反正切值

【示例】 `select atan(1) from dual;` 返回：0.78539816

`atan(1)=π/4≈0.78539816`。Oracle 还提供双参数形式 `ATAN2(y, x)`，返回 `y/x` 的反正切并且能正确处理象限（比 `atan(y/x)` 更安全，因为不会被除零影响），在计算方位角时推荐使用。

## 七、常见问题与注意事项

1. **隐式转换导致索引失效**。在 `WHERE` 子句中对索引列套函数（如 `WHERE round(amount) = 100`）会使该列上的普通 B 树索引失效。正确做法是把计算移到等号右侧：`WHERE amount BETWEEN 99.5 AND 100.5`。

2. **`NULL` 参与运算**。`round(NULL)`、`abs(NULL)` 都返回 `NULL`，做 `SUM` 时虽不影响结果，但做算术表达式时会传染。必要时使用 `NVL(x, 0)`、`COALESCE` 兜底。

3. **浮点误差**。`BINARY_DOUBLE`/`BINARY_FLOAT` 是二进制浮点，存在精度误差（如 `0.1+0.2≠0.3`）；涉及金额、税费等需要精确十进制的场景应使用 `NUMBER`，并把精度设计在表结构里。

4. **结果位数不符合预期**。`ROUND(x,2)` 不会补齐尾随零，要固定格式请配合 `TO_CHAR`。

5. **除零**。`x/0`、`mod(x,0)` 之外的除法会抛出 `ORA-01476: divisor is equal to zero`（`mod(x,0)` 特例返回 `x`）。报表 SQL 中建议用 `NULLIF(divisor, 0)` 保护。

6. **角度/弧度混淆**。三角函数一律接收弧度，角度值需先转换。

7. **`log` 的参数顺序**。Oracle 是 `log(底数, 真数)`；跨数据库迁移时务必核对，否则结果会「看起来合理但完全错误」。

8. **性能**。函数本身开销很小，但在大表上对列逐行调用会显著增加 CPU 与 LIO。能在写入时就算好的值，尽量预计算并冗余存储。

## 八、小结

Oracle 数值函数可以按用途归为五类：

| 类别 | 函数 | 关键点 |
| --- | --- | --- |
| 舍入/截取 | `ROUND`、`TRUNC` | `y` 的正负决定舍入方向；`y` 非整数先截断 |
| 符号/取整 | `ABS`、`SIGN`、`CEIL`、`FLOOR` | `SIGN` 只返回 -1/0/1 |
| 幂/对数 | `POWER`、`EXP`、`LOG`、`LN` | `LOG(底, 真数)`；参数必须大于 0 |
| 取余/开方 | `MOD`、`SQRT` | `MOD(x,0)=x`；`SQRT` 参数非负 |
| 三角/反三角 | `SIN`/`COS`/`TAN`、双曲、`ASIN`/`ACOS`/`ATAN` | 参数为弧度；`ACOS(-1)` 可取 π |

掌握这五类函数的语义、参数顺序与边界行为（负数、0、NULL、精度），就能覆盖绝大多数报表、统计与科学计算场景。具体函数的支持情况与返回精度在不同 Oracle 版本间可能存在细微差异，落地时以具体版本为准。

## 相关笔记

- [oracle-centos6.5_x86_64安装oracle](oracle-centos6.5_x86_64%E5%AE%89%E8%A3%85oracle.md)
- [oracle-centos6.5安装oracle11g](oracle-centos6.5%E5%AE%89%E8%A3%85oracle11g.md)
- [oracle-centos7.0_x86_64安装oracle](oracle-centos7.0_x86_64%E5%AE%89%E8%A3%85oracle.md)
- [oracle-命令行sqlplus登陆](oracle-%E5%91%BD%E4%BB%A4%E8%A1%8Csqlplus%E7%99%BB%E9%99%86.md)
- [oracle-导数据操作步骤](oracle-%E5%AF%BC%E6%95%B0%E6%8D%AE%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4.md)
