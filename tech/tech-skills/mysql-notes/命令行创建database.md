---
title: 命令行创建Database
notebook: 专业技能
section: MySql
source: OneNote 本地全文索引导出
---

# 命令行创建Database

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

## 五、小结

- 原文命令 `CREATE DATABASE IF NOT EXISTS yourdbname DEFAULT CHARSET utf8 COLLATE utf8_general_ci;` 是 5.x 时代的标准写法，能用但已不是最佳实践；
- 新建库优先：`CREATE DATABASE IF NOT EXISTS db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;`；MySQL 8.0 可用 `utf8mb4_0900_ai_ci`；
- 字符集 4 级继承：服务器 → 库 → 表 → 列，建库时指定的只是"默认值"，`ALTER DATABASE` 不会转换存量表；
- 用 `SHOW CREATE DATABASE` / `SHOW CREATE TABLE` 确认实际生效配置，用 4 字节字符（emoji）做插入验证；
- 库名建议全小写、避免保留字；`DROP DATABASE` 前先备份；
- 字符集、排序规则名称与默认值随版本变化（`utf8` 在 8.0 已是 `utf8mb3` 别名并弃用），**落地前以具体版本为准**。

## 相关笔记

- [mysql-创建用户](mysql-%E5%88%9B%E5%BB%BA%E7%94%A8%E6%88%B7.md)
- [mysql-备份](mysql-%E5%A4%87%E4%BB%BD.md)
- [mysql-密码过期](mysql-%E5%AF%86%E7%A0%81%E8%BF%87%E6%9C%9F.md)
- [数据库引擎](%E6%95%B0%E6%8D%AE%E5%BA%93%E5%BC%95%E6%93%8E.md)
- [redis-redis 命令](../redis-notes/redis-redis%20%E5%91%BD%E4%BB%A4.md)
