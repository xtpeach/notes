---
title: LOCALE->LC_CTYPE
notebook: 专业技能
section: Postgres
source: OneNote 本地全文索引导出
---

# LOCALE->LC_CTYPE

## 一、问题现象

在执行建库脚本时遇到报错：

```text
ERROR:  option "locale" not recognized
```

（不同环境下也可能是 `ERROR: unrecognized configuration parameter` 或 `syntax error at or near "locale"` 一类形式，核心信息是：**当前 PostgreSQL 版本不认识 `LOCALE` 这个选项**。）

原始笔记给出的结论是：

- 小于等于 pg 12 的版本 > `LC_CTYPE`
- pg 13 及以后的版本 > `LOCALE`

本篇把这个结论展开，讲清楚 `LOCALE`、`LC_COLLATE`、`LC_CTYPE` 三者的关系、版本差异，以及在各类场景下该怎么写。

## 二、背景：PostgreSQL 的 locale 是什么

Locale（区域设置）决定了两类行为：

1. **排序规则（collation）**——字符串怎么比较大小、怎么 `ORDER BY`、怎么做 `LIKE`/`~` 匹配、索引怎么组织。由 `LC_COLLATE` 控制。
2. **字符分类（character classification）**——哪些字符算字母、数字、空白、大小写转换怎么进行、多字节字符怎么识别。由 `LC_CTYPE` 控制。

此外还有 `LC_MESSAGES`（服务端消息语言）、`LC_MONETARY`（货币格式）、`LC_NUMERIC`（数字格式）、`LC_TIME`（时间格式）等，但**它们不影响数据的存储和排序**，PostgreSQL 只要求 `LC_COLLATE` 与 `LC_CTYPE` 必须是数据库级的、不可变（建库后不能 `ALTER DATABASE` 修改），其余几个是会话级可改的 GUC。

常见取值示例：

| 取值 | 含义 |
| --- | --- |
| `C` / `POSIX` | 按字节码值比较，最快，最可预测，但中文会按 UTF-8 字节序排列 |
| `en_US.UTF-8` | 美国英语，UTF-8 编码 |
| `zh_CN.UTF-8` | 简体中文，UTF-8 编码 |
| `C.UTF-8` | UTF-8 编码但使用 C 排序规则（很多发行版自带） |

### 为什么 PostgreSQL 对 locale 特别敏感

PostgreSQL 的索引（例如 B 树、`text_pattern_ops` 索引）**依赖排序规则**。如果允许随意修改 `LC_COLLATE`，已建好的索引就会失效甚至给出错误结果。因此 PostgreSQL 把 `LC_COLLATE`/`LC_CTYPE` 固化在数据库元数据里：

```sql
-- 查看当前数据库的 locale 设置
SELECT datname, datcollate, datctype, pg_encoding_to_char(encoding) AS encoding
FROM   pg_database;
```

同时提供 `datcollate`/`datctype` 这两个字段供 `CREATE DATABASE ... TEMPLATE` 时继承。

> 注意 `LC_COLLATE`/`LC_CTYPE` 必须与**服务器上已安装的 locale** 一致，否则会报 `ERROR: invalid locale name: "zh_CN.UTF-8"`。可用 `locale -a`（Linux）查看系统可用 locale。

## 三、版本差异：`LOCALE` 与 `LC_CTYPE`/`LC_COLLATE`

### pg 12 及更早版本

`CREATE DATABASE` 语法里**没有** `LOCALE` 选项。要指定区域设置，必须分别写 `LC_COLLATE` 和 `LC_CTYPE`：

```sql
-- pg 12 及以前：正确写法
CREATE DATABASE mydb
    WITH ENCODING 'UTF8'
         LC_COLLATE 'zh_CN.UTF-8'
         LC_CTYPE   'zh_CN.UTF-8'
         TEMPLATE template0;
```

要点：

- 指定 `LC_COLLATE`/`LC_CTYPE` 时，**必须同时指定 `TEMPLATE template0`**（或另一个非默认模板），否则报 `ERROR: new encoding is incompatible with the encoding of the template database` 或 `ERROR: new collation is incompatible with the encoding of the template database`。因为默认的 `template1` 已经固化了编码与排序规则，不能被覆盖。
- `LC_COLLATE` 与 `LC_CTYPE` 一般要写成**相同的值**，除非有特殊需求（例如想要 `C` 的排序性能但保留 UTF-8 的字符分类）。

因此，在 pg 12 及更早版本里执行：

```sql
-- pg 12 上会报： ERROR:  option "locale" not recognized
CREATE DATABASE mydb WITH ENCODING 'UTF8' LOCALE 'zh_CN.UTF-8' TEMPLATE template0;
```

就得到了本篇开头那个报错。

### pg 13 及以后版本

PostgreSQL 13 起为 `CREATE DATABASE` 引入了 `LOCALE` 选项，它是 `LC_COLLATE` 与 `LC_CTYPE` 的**简写**：写一个 `LOCALE` 等价于把两者都设成同一个值。

```sql
-- pg 13 及以后：推荐写法
CREATE DATABASE mydb
    WITH ENCODING 'UTF8'
         LOCALE 'zh_CN.UTF-8'
         TEMPLATE template0;
```

仍然可以继续使用老的分项写法，**向后兼容**：

```sql
-- pg 13+ 也同样有效
CREATE DATABASE mydb
    WITH ENCODING 'UTF8'
         LC_COLLATE 'zh_CN.UTF-8'
         LC_CTYPE   'zh_CN.UTF-8'
         TEMPLATE template0;
```

注意两种写法是**互斥**的：同时指定 `LOCALE` 和 `LC_COLLATE`/`LC_CTYPE` 会被当作冲突或冗余选项而报错（具体报错文案以版本为准）。所以要么用 `LOCALE` 一个，要么用 `LC_COLLATE` + `LC_CTYPE` 两个。

一句话总结原始笔记：

| 版本 | 建库时设置区域的方式 |
| --- | --- |
| ≤ pg 12 | `LC_COLLATE` + `LC_CTYPE`（无 `LOCALE` 选项） |
| ≥ pg 13 | `LOCALE`（等价于同时设置前两者），旧写法仍可用 |

## 四、相关命令与场景

### 1. initdb（初始化集群）

`initdb` 一直支持 `--locale`（它是 `--lc-collate`、`--lc-ctype` 等的汇总）：

```bash
# 全局设置（一直可用）
initdb -D /data/pgdata --encoding=UTF8 --locale=zh_CN.UTF-8

# 也可以分项设置
initdb -D /data/pgdata --encoding=UTF8 \
       --lc-collate=zh_CN.UTF-8 --lc-ctype=zh_CN.UTF-8
```

`initdb` 设置的是**集群默认值**，`template0` 之外新建的库会继承它。也就是：只要集群默认 locale 就是想要的，创建数据库时可以什么都不写。

### 2. 查看集群默认 locale

```sql
SHOW lc_collate;
SHOW lc_ctype;
-- 或者
SELECT name, setting FROM pg_settings WHERE name IN ('lc_collate','lc_ctype');
```

注意 `SHOW lc_collate` 在部分版本上返回的是**数据库级**的值（每个库不同），而 `pg_settings` 里的 `source` 字段可以区分是默认配置还是数据库覆盖。

### 3. 按数据库覆盖（pg 15+ 的 `pg_database_create` 之外）

PostgreSQL 没有 `ALTER DATABASE ... SET LC_COLLATE` 这类语句来修改已有库的排序规则。要改变一个数据库的 `LC_COLLATE`/`LC_CTYPE`，只能：

1. `pg_dump` 导出数据；
2. 新建一个用目标 locale 的数据库；
3. `pg_restore` / 导入回新库。

在升级场景下常见的做法就是「导库 + 重建」，因为 pg_upgrade 也要求新旧集群的 locale 兼容。

### 4. 表达式级排序规则（不改变数据库设置）

如果只是想让某条查询用不同排序规则，不必改库：

```sql
-- 按 C 排序规则排序（字节序，最快）
SELECT * FROM t_user ORDER BY name COLLATE "C";
-- 指定中文排序规则
SELECT * FROM t_user ORDER BY name COLLATE "zh_CN.utf8";
-- 查询可用排序规则
SELECT collname, collencoding, collcollate, collctype FROM pg_collation LIMIT 20;
```

要让索引能利用表达式级排序规则，需要建**函数索引**或使用 `COLLATE` 指定的索引：

```sql
CREATE INDEX idx_user_name_c ON t_user (name COLLATE "C");
```

### 5. ICU 提供者（更高版本）

较新的 PostgreSQL 版本引入了 **ICU** 作为排序规则提供者（locale provider），可以在不依赖操作系统 locale 的情况下获得一致的排序行为。相关选项名（如 `LOCALE_PROVIDER`、`ICU_LOCALE`）与可用性随版本变化较大，**以具体版本的官方文档为准**。

## 五、典型示例

### 示例 1：在 pg 12 上写 LOCALE 报错并修正

```sql
-- 报错的写法（pg 12）
CREATE DATABASE demo
    WITH ENCODING 'UTF8' LOCALE 'zh_CN.UTF-8' TEMPLATE template0;
-- ERROR:  option "locale" not recognized

-- 修正后（pg 12）
CREATE DATABASE demo
    WITH ENCODING 'UTF8'
         LC_COLLATE 'zh_CN.UTF-8'
         LC_CTYPE   'zh_CN.UTF-8'
         TEMPLATE template0;
-- CREATE DATABASE
```

### 示例 2：在 pg 13+ 上直接用 LOCALE

```sql
CREATE DATABASE demo
    WITH ENCODING 'UTF8' LOCALE 'zh_CN.UTF-8' TEMPLATE template0;
-- CREATE DATABASE
```

### 示例 3：验证结果

```sql
SELECT datname, datcollate, datctype, pg_encoding_to_char(encoding) AS encoding
FROM   pg_database
WHERE  datname = 'demo';
```

预期输出（示意）：

```text
 datname |  datcollate  |   datctype    | encoding
---------+--------------+---------------+----------
 demo    | zh_CN.UTF-8  | zh_CN.UTF-8   | UTF8
```

### 示例 4：让脚本同时兼容多个版本

工程实践中经常遇到「同一份建库脚本要跑在不同版本的 PG 上」。有几种做法：

```bash
# 方式 A：查询版本后分支（在 shell 里）
PGVER=$(psql -Atqc "SHOW server_version_num;")
if [ "$PGVER" -ge 130000 ]; then
  LOCALE_OPT="LOCALE 'zh_CN.UTF-8'"
else
  LOCALE_OPT="LC_COLLATE 'zh_CN.UTF-8' LC_CTYPE 'zh_CN.UTF-8'"
fi
psql -c "CREATE DATABASE demo WITH ENCODING 'UTF8' $LOCALE_OPT TEMPLATE template0;"
```

```sql
-- 方式 B：直接用兼容性更好的分项写法（pg 12 与 pg 13+ 都能跑）
CREATE DATABASE demo
    WITH ENCODING 'UTF8'
         LC_COLLATE 'zh_CN.UTF-8'
         LC_CTYPE   'zh_CN.UTF-8'
         TEMPLATE template0;
```

**推荐方式 B**：老写法在新版本上并未被废弃，跨版本兼容性最好。这也是「最稳妥」的写法。

## 六、常见问题与注意事项

1. **报错 `invalid locale name`**。说明系统里没有该 locale。执行 `locale -a` 确认；若缺失，需要安装对应 locale 包（如 `locales` / `glibc-all-langpacks`），或改用系统已有的 `C.UTF-8`。

2. **忘记加 `TEMPLATE template0`**。只要显式指定了 `LC_COLLATE`/`LC_CTYPE`/`LOCALE` 或 `ENCODING`，就必须从 `template0` 建库，否则会因为与 `template1` 的设置冲突而报错。

3. **`LC_COLLATE` 与 `LC_CTYPE` 不一致**。技术上允许，但容易引发意外：排序按一种规则、大小写转换与正则字符类按另一种规则。**除非明确需要，否则两者保持相同**。

4. **`C` 与 `C.UTF-8` 的差别**。`C` 在某些系统上是纯 ASCII 语义，遇到多字节字符的分类会有问题；`C.UTF-8` 既保留了 C 的字节序排序，又支持 UTF-8 字符分类，是「想要可预测排序 + 完整 Unicode 支持」的常见折中。

5. **用 `C` 排序规则提升性能**。`C`/`POSIX` 排序规则比较是纯字节比较，不需要调用 strcoll，通常比 `zh_CN.UTF-8` 快不少。在「只做等值查询、不做本地化排序」的系统里是常见优化手段。

6. **索引与排序规则绑定**。修改列的排序规则（`ALTER TABLE ... ALTER COLUMN ... TYPE text COLLATE "C"`）会重建索引，属于重操作；大表上要提前评估时间与锁影响。

7. **`datcollate` 与 `SHOW lc_collate` 不一致**。前者是数据库固化的值，后者在部分版本上可能显示会话/服务器层配置。排查时以 `pg_database.datcollate` 为准。

8. **Windows 上的 locale 名**。Windows 的 locale 命名与 Linux 不同（常见形如 `Chinese (Simplified)_China.936` 或 `Chinese (Simplified)_China.utf8`），跨平台脚本不要硬编码 locale 名。

9. **升级兼容性**。`pg_upgrade` 对 locale 与编码有兼容性要求；跨版本升级前先核对 `datcollate`/`datctype`/`encoding` 是否一致。

## 七、小结

- 报错 `option "locale" not recognized` 的根因是：**在 PostgreSQL 12 及更早版本上使用了 `CREATE DATABASE` 的 `LOCALE` 选项**。
- **pg 12 及以前**：用 `LC_COLLATE` + `LC_CTYPE`，并配合 `TEMPLATE template0`。
- **pg 13 及以后**：可以用 `LOCALE` 简写（等价于同时设置前两者），旧写法仍然有效，但 `LOCALE` 与 `LC_COLLATE`/`LC_CTYPE` 不能同时出现。
- locale 一旦建库就不可变，改动需要重建库 + 导数据；查询级别的差异可用 `COLLATE` 表达式与函数索引解决。
- 更高版本还有 ICU locale provider 等能力，选项名称与行为**以具体版本为准**。

跨版本写脚本时，最保险的选择是始终使用 `LC_COLLATE` + `LC_CTYPE` 的分项写法。

## 相关笔记

- [timescaledb时区压缩](timescaledb%E6%97%B6%E5%8C%BA%E5%8E%8B%E7%BC%A9.md)
- [修改字段长度](%E4%BF%AE%E6%94%B9%E5%AD%97%E6%AE%B5%E9%95%BF%E5%BA%A6.md)
- [修改最大连接数](%E4%BF%AE%E6%94%B9%E6%9C%80%E5%A4%A7%E8%BF%9E%E6%8E%A5%E6%95%B0.md)
- [外表修改](%E5%A4%96%E8%A1%A8%E4%BF%AE%E6%94%B9.md)
- [常用命令](%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4.md)
