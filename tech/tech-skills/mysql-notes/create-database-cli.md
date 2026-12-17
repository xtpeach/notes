---
title: 命令行创建Database
notebook: 专业技能
section: MySql
source: OneNote 本地全文索引导出
---

# 命令行创建Database

> **一句话**：建库只有一行 `CREATE DATABASE`，真正决定以后好不好用的是字符集与排序规则——新库一律 `utf8mb4`（老写法里的 `utf8` 其实是 3 字节的 `utf8mb3`，存不下 emoji），并记住库级默认值只被新建的表继承，不会转换存量表。

在 MySQL 里创建一个数据库，看似只有一行 `CREATE DATABASE`，但真正决定"这个库以后好不好用"的是随后的字符集与排序规则选择——选错了可能导致中文乱码、`=` 比较异常、索引失效甚至数据无法迁移。本文从原文那一条命令出发，把命令行建库的完整链路讲清楚。

## 一、原文要点

```sql
CREATE DATABASE IF NOT EXISTS yourdbname DEFAULT CHARSET utf8 COLLATE utf8_general_ci;
```

拆解这条命令的每个部分：

- `CREATE DATABASE` — 创建数据库（`SCHEMA` 是其同义词，`CREATE SCHEMA` 同样有效）；
- `IF NOT EXISTS` — 幂等保护：库已存在时不报错、也不改动已有库，脚本可重复执行；
- `yourdbname` — 数据库名；
- `DEFAULT CHARSET utf8` — 指定默认字符集（character set）；
- `COLLATE utf8_general_ci` — 指定默认排序规则（collation）。

这条命令在 MySQL 5.x 上是标准写法。**但需要注意版本差异**：MySQL 5.7 及更早的 `utf8` 实际上是 `utf8mb3`（最多 3 字节），存不下 4 字节 UTF-8 字符（如 emoji、部分生僻汉字）；从 MySQL 8.0 起，`utf8` 被明确视为 `utf8mb3` 的别名并逐步弃用，`utf8mb4` 成为推荐与默认。**以具体版本为准。**

## 二、背景与核心概念

### 2.1 字符集（Character Set）与排序规则（Collation）

- **字符集**：字符与二进制字节之间的映射方式。常见的有 `latin1`（西欧单字节）、`gbk`（中文双字节）、`utf8`/`utf8mb3`（UTF-8，最多 3 字节）、`utf8mb4`（完整 UTF-8，最多 4 字节）。
- **排序规则（collation）**：同一字符集下，字符串"比较和排序"的规则，决定 `ORDER BY` 的顺序、`WHERE name = 'x'` 是否命中、大小写是否敏感。

字符集与排序规则的层级关系：MySQL 有 4 个层级可以指定，**优先级从低到高**为 服务器级（`character_set_server`）→ 数据库级 → 表级 → 列级。建库时指定的 `DEFAULT CHARSET`/`COLLATE` 是"库级默认"，会被该库下新建的表继承；表里又可以单独覆盖。

### 2.2 `_ci` / `_cs` / `_bin` 的含义

排序规则名通常形如 `字符集_语言_后缀`：

- `_ci`（case-insensitive）：大小写不敏感。`utf8_general_ci` 下 `'ABC' = 'abc'` 为真；
- `_cs`（case-sensitive）：大小写敏感；
- `_bin`：按二进制字节值比较，最快、最"精确"，但无法利用某些排序优化；
- `_ai_ci` / `_as_cs`（8.0 常见）：accent insensitive/sensitive，是否区分重音符号。

### 2.3 常见排序规则对比

| 排序规则 | 特点 | 适用场景 |
| --- | --- | --- |
| `utf8mb4_general_ci` | 老的通用规则，比较快，比较逻辑较简化，扩展字符的排序结果可能不符合 Unicode 标准 | 性能敏感、老系统兼容 |
| `utf8mb4_unicode_ci` | 基于 UCA（Unicode Collation Algorithm），多语言排序更准确，速度略慢 | 多语言内容、正确性优先 |
| `utf8mb4_0900_ai_ci` | MySQL 8.0 默认，基于 UCA 9.0.0，区分度更好 | **8.0 新库推荐** |
| `utf8mb4_bin` / `utf8mb4_0900_bin` | 二进制比较，大小写与重音全部敏感 | 需要严格区分大小写、唯一约束按字节判定 |

**版本敏感**：`utf8mb4_0900_ai_ci` 等 `0900` 系列只存在于 MySQL 8.0；`utf8mb4_general_ci`、`utf8mb4_unicode_ci` 在 5.7 与 8.0 都可用。跨版本迁移（如 5.7 → 8.0）时，如果目标库排序规则与源库不同，可能出现索引失效或唯一约束冲突。**以具体版本为准。**

### 2.4 为什么推荐 `utf8mb4`

1. **完整支持 Unicode**：emoji（如 😀）、部分生僻汉字、少数民族文字需要 4 字节，`utf8`/`utf8mb3` 存不下，插入时会报 `ERROR 1366 (HY000): Incorrect string value`，或者在非严格模式下被截断成 `?`；
2. **兼容 JDBC / 应用层默认**：多数现代框架与驱动默认 UTF-8，库用 `utf8mb3` 会埋坑；
3. **面向未来**：`utf8` 在 8.0 已标记为弃用方向，新建库直接用 `utf8mb4` 成本几乎为零。

代价：相同内容下存储与内存占用略大（3 字节 → 最多 4 字节），索引键长度限制需注意（见注意事项）。

### 字符集四级继承与建库流程

```text
服务器级（character_set_server / collation_server）
   │  实例初始化时确定，改动需重启且影响全局默认
   ▼
数据库级  CREATE DATABASE ... DEFAULT CHARSET / COLLATE   ← 本文关注这一层
   │  只对"之后新建的表"生效；ALTER DATABASE 不转换存量表
   ▼
表级      CREATE TABLE ... DEFAULT CHARSET
   │  不写则继承库级
   ▼
列级      col VARCHAR(50) CHARACTER SET utf8mb4 COLLATE ...
        不写则继承表级；优先级最高，改列会重建表与索引

同一个字段最终生效的字符集 = 四级中"最靠近列"的那一个
```

图解说明：

- 四级是「就近覆盖」关系：建库时指定的只是**库级默认值**，它既不会修改服务器默认，也不会转换库里已有的表与列。
- 这就是「改了库字符集为什么老数据还是乱码」的原因：必须逐表 `ALTER TABLE ... CONVERT TO CHARACTER SET`（会重建表，大表要评估锁与耗时）。
- 列级优先级最高，一旦显式指定，库级/表级再改也不会影响它。
- 排查时用 `SHOW CREATE DATABASE` / `SHOW CREATE TABLE` 看实际生效值，而不是看建库时写了什么。

```mermaid
flowchart TD
    A["决定建库"] --> B["选字符集：默认 utf8mb4"]
    B --> C["选排序规则：8.0 用 utf8mb4_0900_ai_ci<br/>5.7 通用用 utf8mb4_general_ci"]
    C --> D["CREATE DATABASE ... DEFAULT CHARACTER SET ... COLLATE ..."]
    D --> E{"库已存在?"}
    E -->|是| F["IF NOT EXISTS 跳过<br/>只产生 Warning 1007"]
    E -->|否| G["创建成功<br/>Query OK, 1 row affected"]
    F --> H["如需修正：ALTER DATABASE 单独执行"]
    G --> I["SHOW CREATE DATABASE 核对"]
    H --> I
    I --> J["建测试表 + 插入 emoji 验证<br/>CHAR_LENGTH 与 LENGTH 不等"]
    J --> K["建账号并授权<br/>8.0 必须先 CREATE USER"]
```

图解说明：

- 流程里最容易被跳过的是最后的验证环节：插入一个 4 字节字符（如 emoji），用 `CHAR_LENGTH`（字符数）与 `LENGTH`（字节数）对比，才能证明 `utf8mb4` 真的生效。
- `IF NOT EXISTS` 只是「存在就跳过」，它**不会**把已有库修正成新字符集，需要修正时必须单独 `ALTER DATABASE`，而且仍不转换存量表。
- 排序规则选择与版本强相关：`0900` 系列只存在于 8.0，跨版本迁移时如果目标库排序规则与源库不同，可能出现索引失效或唯一约束冲突。
- 授权步骤在 8.0 与 5.7 写法不同（8.0 的 `GRANT` 不再隐式建账号），脚本化建库时要把版本差异考虑进去。

## 三、详细用法

### 3.1 命令行登录 MySQL

在 shell 中登录（注意 `-p` 后不要直接跟密码，避免进入 shell 历史）：

```bash
# 交互输入密码
mysql -u root -p

# 指定主机与端口
mysql -h 127.0.0.1 -P 3306 -u root -p

# 直接指定数据库（库尚不存在时不能用）
mysql -u root -p yourdbname
```

登录成功后看到 `mysql>` 提示符，即可执行 SQL。退出用 `exit;`、`quit;` 或 `\q`。

也可以不进入交互模式，直接在命令行执行一条语句（写脚本时很常用）：

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS yourdbname DEFAULT CHARSET utf8mb4 COLLATE utf8mb4_general_ci;"
```

### 3.2 建库语法全貌

```sql
CREATE {DATABASE | SCHEMA} [IF NOT EXISTS] db_name
    [DEFAULT] {CHARACTER SET | CHARSET} [=] charset_name
    [[DEFAULT] COLLATE [=] collation_name];
```

要点：

- `CHARACTER SET` 可简写为 `CHARSET`，`=` 可省略；
- 排序规则必须与字符集匹配（`utf8mb4` 配 `utf8mb4_*`），否则报错 `ERROR 1253 (42000): COLLATION 'xxx' is not valid for CHARACTER SET 'yyy'`；
- 只写 `CHARSET` 不写 `COLLATE` 时，MySQL 自动选用该字符集的默认排序规则；
- 库名在 Linux 下**大小写敏感**（取决于 `lower_case_table_names` 配置，Windows/macOS 默认不敏感），且库名对应一个同名目录名，因此不能包含 `/`、`\`、`?`、`*`、`:`、`"`、`<`、`>`、`|` 等字符，也不要用保留字（如 `order`、`user`），必须用时用反引号包起来。

### 3.3 原文命令与推荐写法

```sql
-- 原文写法（5.x 时代通用）
CREATE DATABASE IF NOT EXISTS yourdbname DEFAULT CHARSET utf8 COLLATE utf8_general_ci;

-- 5.7 / 8.0 通用推荐写法
CREATE DATABASE IF NOT EXISTS yourdbname
  DEFAULT CHARACTER SET utf8mb4
  COLLATE utf8mb4_general_ci;

-- MySQL 8.0 首选（使用 8.0 默认排序规则）
CREATE DATABASE IF NOT EXISTS yourdbname
  DEFAULT CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;
```

输出说明：创建成功时返回 `Query OK, 1 row affected (0.00 sec)`；若因 `IF NOT EXISTS` 而跳过，会返回 `Query OK, 1 row affected, 1 warning (0.00 sec)`，紧跟一条 `Warning (Code 1007): Can't create database 'yourdbname'; database exists`（可用 `SHOW WARNINGS;` 查看）。

### 3.4 查看数据库信息

```sql
-- 列出所有数据库
SHOW DATABASES;

-- 查看建库语句（包含实际生效的字符集与排序规则）
SHOW CREATE DATABASE yourdbname;
```

示例输出：

```text
+---------------+----------------------------------------------------------------------+
| Database      | Create Database                                                      |
+---------------+----------------------------------------------------------------------+
| yourdbname    | CREATE DATABASE `yourdbname` /*!40100 DEFAULT CHARACTER SET utf8mb4
                  COLLATE utf8mb4_general_ci */                                 |
+---------------+----------------------------------------------------------------------+
```

`/*!40100 ... */` 是 MySQL 的版本条件注释语法，表示"MySQL 4.01.00 及以上才执行这段"，属于正常现象。

```sql
-- 查看当前服务器支持的字符集与排序规则
SHOW CHARACTER SET;
SHOW COLLATION;

-- 查看某字符集下可用排序规则
SHOW COLLATION WHERE Charset = 'utf8mb4';

-- 查看服务器级默认值
SHOW VARIABLES LIKE 'character_set%';
SHOW VARIABLES LIKE 'collation%';
```

### 3.5 修改与删除数据库

```sql
-- 修改库的默认字符集/排序规则（只影响之后新建的表与列，已有列需逐表改）
ALTER DATABASE yourdbname DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 删除数据库（不可逆！会连同其中所有表与数据一起删除）
DROP DATABASE yourdbname;

-- 安全删除：不存在时不报错
DROP DATABASE IF EXISTS yourdbname;
```

> **重要**：`ALTER DATABASE` 改的是"库级默认值"，**不会**自动转换已存在的表与列。要真正转换存量数据，需要对每张表执行：
>
> ```sql
> -- 转换表（会重建表，大表耗时且可能锁表）
> ALTER TABLE t CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
> ```
>
> `CONVERT TO CHARACTER SET` 会同时转换列的数据类型（如 `TEXT` 可能需要变成 `MEDIUMTEXT` 以容纳更长内容）。生产大表建议用 `pt-online-schema-change` / `gh-ost` 等在线 DDL 工具。

### 3.6 在建库后立即验证

```sql
-- 切换到该库
USE yourdbname;

-- 建一张测试表验证字符集继承
CREATE TABLE t (id INT PRIMARY KEY, name VARCHAR(50));

-- 查看表与列的实际字符集
SHOW CREATE TABLE t\G

-- 插入 4 字节字符验证 utf8mb4
INSERT INTO t VALUES (1, '测试😀');
SELECT id, name, CHAR_LENGTH(name), LENGTH(name) FROM t;
```

`CHAR_LENGTH` 返回字符数，`LENGTH` 返回字节数。若两者不同（中文/emoji 占多字节），说明多字节字符集已生效。

### 3.7 建库的同时授权（常见组合操作）

```sql
-- 1) 建库
CREATE DATABASE IF NOT EXISTS appdb DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

-- 2) 建账号（8.0 必须先 CREATE USER）
CREATE USER 'app'@'%' IDENTIFIED BY 'App@2024!';

-- 3) 授权
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'app'@'%';

-- 4) 确认
SHOW GRANTS FOR 'app'@'%';
```

在 MySQL 5.7 及更早，第 2、3 步可合并为 `GRANT ... ON appdb.* TO 'app'@'%' IDENTIFIED BY '...'`；**8.0 起 GRANT 不再隐式创建账号，必须先 CREATE USER**。**以具体版本为准。**

### 3.8 命令行脚本化建库

把建库语句写进 SQL 脚本：

```bash
cat > init.sql <<'EOF'
CREATE DATABASE IF NOT EXISTS appdb
  DEFAULT CHARACTER SET utf8mb4
  COLLATE utf8mb4_general_ci;
USE appdb;
CREATE TABLE IF NOT EXISTS user (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(64) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
EOF

mysql -u root -p < init.sql
```

配合 `IF NOT EXISTS`，脚本可反复执行而不出错。

### utf8mb3 与 utf8mb4 的差别，以及排序规则怎么影响结果

```text
同一个 emoji 在两种字符集下的命运

  utf8 / utf8mb3（每字符最多 3 字节）
     '测'  → 3 字节   ✅ 存得下
     '😀'  → 4 字节   ❌ 存不下
        → 严格模式：ERROR 1366 Incorrect string value
        → 非严格模式：被截断成 '?'，且不报错（更危险）

  utf8mb4（完整 UTF-8，最多 4 字节）
     '测'  → 3 字节   ✅
     '😀'  → 4 字节   ✅
     '𠮷' 等生僻字 → 4 字节 ✅

  验证方法：
     INSERT INTO t VALUES (1, '测试😀');
     SELECT CHAR_LENGTH(name), LENGTH(name) FROM t;
       CHAR_LENGTH = 字符数，LENGTH = 字节数
       两者不等 → 多字节字符集确实生效

排序规则如何改变"相等"
  utf8mb4_general_ci : 'ABC' = 'abc'  → TRUE   （_ci 大小写不敏感）
  utf8mb4_0900_ai_ci : 'ABC' = 'abc'  → TRUE   （还忽略重音符号）
  utf8mb4_bin        : 'ABC' = 'abc'  → FALSE  （按字节比较）
  → UNIQUE 索引也按这个规则判重：_ci 下大小写不同会被判为重复而插入失败
```

图解说明：

- 上半部分说明「为什么必须用 utf8mb4」：3 字节上限不只是 emoji 的问题，生僻汉字同样存不下；更危险的是非严格模式下静默截断成 `?`。
- 下半部分说明排序规则不只是「排序」：它直接决定 `=` 的结果、唯一约束是否判重、`JOIN` 是否报 `Illegal mix of collations`。
- 因此选 `_ci` 还是 `_bin` 是一个**业务语义决策**：账号名、邮箱这类需要大小写不敏感就用 `_ci`，令牌、编码这类必须区分就用 `_bin`。
- 验证的两个函数要记住：`CHAR_LENGTH` 数字符、`LENGTH` 数字节，两者不等是多字节字符集生效的直接证据。

```mermaid
flowchart TD
    A["给新库选字符集与排序规则"] --> B{"MySQL 版本?"}
    B -->|5.7 或更早| C["utf8mb4 + utf8mb4_general_ci<br/>或 utf8mb4_unicode_ci"]
    B -->|8.0| D["utf8mb4 + utf8mb4_0900_ai_ci"]
    C --> E{"有跨版本迁移计划吗?"}
    D --> E
    E -->|有| F["统一用 5.7/8.0 都存在的<br/>utf8mb4_general_ci / unicode_ci"]
    E -->|无| G["按版本选默认即可"]
    F --> H{"需要严格区分大小写/重音吗?"}
    G --> H
    H -->|需要| I["用 utf8mb4_bin 或 _as_cs<br/>或仅对特定列指定 COLLATE"]
    H -->|不需要| J["保持 _ci"]
    I --> K["注意：JOIN 不同 collation 的列会报<br/>Illegal mix of collations"]
    J --> L["SHOW CREATE DATABASE 核对实际生效值"]
    K --> L
```

图解说明：

- 决策的三个输入是版本、迁移计划、是否需要大小写敏感；其中「迁移计划」最容易被忽略，却是排序规则选错后最难补救的一条。
- `0900` 系列只存在于 8.0：如果源库是 5.7、目标库是 8.0，两边排序规则不同会带来索引失效或唯一约束冲突。
- 需要严格区分大小写时，优先「只对特定列指定 `COLLATE`」而不是把整库改成 `_bin`，这样影响面最小。
- 混用排序规则的典型后果是 `JOIN` 报 `Illegal mix of collations`，这是「同一个实例里 5.7 与 8.0 风格混用」时的高频故障。

## 四、常见问题与注意事项

1. **`ERROR 1044 (42000): Access denied for user ... to database`**：当前账号没有 `CREATE` 权限。检查 `SHOW GRANTS;`，用 root 或有 `CREATE` 权限的账号执行。

2. **中文插入报 `ERROR 1366 (HY000): Incorrect string value`**：库/表/列是 `utf8`（mb3）或 `latin1`，存不下该字符。改用 `utf8mb4`，并确认**连接字符集**也正确（`SET NAMES utf8mb4;` 或连接串里 `characterEncoding=UTF-8`）。

3. **查询结果大小写"不对劲"**：`_ci` 排序规则下 `'ABC' = 'abc'` 为真，`UNIQUE` 索引也视为重复。需要严格区分时用 `utf8mb4_bin` / `utf8mb4_0900_as_cs`，或仅对某列指定 `COLLATE`。

4. **索引长度限制**：InnoDB 单个索引键最大 767 字节（旧格式）或 3072 字节（`DYNAMIC`/`COMPRESSED` 行格式），`utf8mb4` 每字符 4 字节，因此 `VARCHAR(255)` 的索引需 255×4=1020 字节，一般没问题；但 `VARCHAR(768)` 建索引会超限报错 `ERROR 1071 (42000): Specified key was too long`。可用前缀索引 `INDEX idx(name(191))` 规避。

5. **不同库的排序规则混用**：`JOIN` 两个不同 collation 的列时会报 `ERROR 1267 (HY000): Illegal mix of collations`。解决：统一库/表字符集，或在 SQL 中显式 `CONVERT(col USING utf8mb4)` / `COLLATE utf8mb4_general_ci`。同一实例里混用 5.7 与 8.0 风格的排序规则尤其容易中招。

6. **`IF NOT EXISTS` 不是"存在则更新"**：库已存在时它什么也不做（只产生一个 warning），如果你想"确保字符集正确"，需要单独执行 `ALTER DATABASE`。不要误以为它会修正已有库的设置。

7. **库名大小写**：Linux 下 `MyDb` 与 `mydb` 是两个不同的库；Windows 下默认不区分。这会导致跨平台迁移时找不到库。生产建议统一小写库名，并保持 `lower_case_table_names` 在初始化后不再改动（该变量在初始化数据目录后修改需要重建实例）。

8. **`DROP DATABASE` 不可逆**：删除库会直接删掉数据目录下对应目录及其中所有表文件，没有回收站，也没有 binlog 级别的便捷恢复。执行前务必先备份。

9. **磁盘空间与字符集**：从 `utf8mb3` 转 `utf8mb4` 后，`VARCHAR`/`TEXT` 的最大字节长度变化会影响行大小与临时表内存占用，大表转换前评估空间。

10. **驱动与连接层别忘了**：库是 `utf8mb4` 不代表连接就是 `utf8mb4`。老版本 JDBC 驱动需要 `useUnicode=true&characterEncoding=UTF-8`；8.0 的 `caching_sha2_password` 与字符集配置无直接关系，但同在连接串里一起配置。

### 建库前后的检查清单

```text
建库前
  □ 确认版本：SELECT VERSION();（决定 utf8 / utf8mb4 / 0900 系列是否可用）
  □ 确认服务器默认：SHOW VARIABLES LIKE 'character_set%';
  □ 确认当前账号有 CREATE 权限：SHOW GRANTS;
  □ 库名全小写、不含 / \ ? * : " < > | 等字符、避开保留字
  □ 决定排序规则：需要大小写敏感的列单独 COLLATE，而不是整库改 _bin

建库
  □ CREATE DATABASE IF NOT EXISTS db DEFAULT CHARACTER SET utf8mb4 COLLATE ...;
  □ 需要同时指定 ENCODING/COLLATE 时留意继承关系（库级只是默认值）

建库后
  □ SHOW CREATE DATABASE db;                 核对实际生效的字符集与排序规则
  □ 建测试表 + 插入 emoji，验证 CHAR_LENGTH 与 LENGTH 不等
  □ 建账号（8.0 先 CREATE USER）并 GRANT 最小权限
  □ SHOW GRANTS FOR 'app'@'%';                确认授权范围
  □ 连接层确认：SET NAMES utf8mb4 / 连接串 characterEncoding=UTF-8
  □ 客户端工具里跑一条中文查询，确认没有乱码

后续维护
  □ 改库字符集：ALTER DATABASE 只影响新表，存量表要逐表 CONVERT
  □ 大表转换用 pt-online-schema-change / gh-ost，避免长时间锁表
  □ DROP DATABASE 不可逆，执行前先备份
```

图解说明：

- 清单分四段对应时间轴：建库前的环境确认、建库语句、建库后验证、后续维护，每一段都有「忘了会踩的坑」。
- 「建库后」这一段是最容易被跳过的：`SHOW CREATE DATABASE` 能一眼看出实际生效值，比相信建库语句可靠得多。
- 连接层那一项提醒我们：库是 `utf8mb4` 不代表连接就是 `utf8mb4`，乱码问题有一半出在客户端。
- 维护段的两条都是高危操作：存量表转换会重建表、DROP 不可逆，两者都要先评估、先备份。

## 五、小结

- 原文命令 `CREATE DATABASE IF NOT EXISTS yourdbname DEFAULT CHARSET utf8 COLLATE utf8_general_ci;` 是 5.x 时代的标准写法，能用但已不是最佳实践；
- 新建库优先：`CREATE DATABASE IF NOT EXISTS db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;`；MySQL 8.0 可用 `utf8mb4_0900_ai_ci`；
- 字符集 4 级继承：服务器 → 库 → 表 → 列，建库时指定的只是"默认值"，`ALTER DATABASE` 不会转换存量表；
- 用 `SHOW CREATE DATABASE` / `SHOW CREATE TABLE` 确认实际生效配置，用 4 字节字符（emoji）做插入验证；
- 库名建议全小写、避免保留字；`DROP DATABASE` 前先备份；
- 字符集、排序规则名称与默认值随版本变化（`utf8` 在 8.0 已是 `utf8mb3` 别名并弃用），**落地前以具体版本为准**。

## 相关笔记

- [mysql-创建用户](mysql-create-user.md)
- [mysql-备份](mysql-backup.md)
- [mysql-密码过期](mysql-password-expiry.md)
- [数据库引擎](database-engines.md)
- [redis-redis 命令](../redis-notes/redis-commands.md)
