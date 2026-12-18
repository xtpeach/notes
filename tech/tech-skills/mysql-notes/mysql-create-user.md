---
title: Mysql<创建用户>
notebook: 专业技能
section: MySql
source: OneNote 本地全文索引导出
---

# Mysql<创建用户>

> **一句话**：MySQL 账号身份是 `user@host` 二元组，权限按「全局 → 库 → 表 → 列」分层存储；`GRANT` 与 `REVOKE` 必须落在同一层级才互相生效。

## 〇、全景：账号匹配与权限分层

```mermaid
flowchart TD
    A[客户端发起连接] --> B[携带用户名 + 来源 IP/主机名]
    B --> C[遍历 mysql.user<br/>按 host 最具体优先匹配]
    C --> D{命中哪个账号?}
    D -->|'u'@'localhost'| E[本机 socket 账号]
    D -->|'u'@'192.168.1.101'| F[指定 IP 账号]
    D -->|'u'@'192.168.1.%'| G[网段账号]
    D -->|'u'@'%'| H[任意主机账号]
    D -->|匿名 ''@'localhost'| I[匿名账号<br/>可能抢匹配]
    E --> J[确定身份 = user@host]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K[权限判定：从粗到细逐层叠加]
    K --> L1[全局 mysql.user<br/>*.*]
    K --> L2[库级 mysql.db<br/>db.*]
    K --> L3[表级 mysql.tables_priv<br/>db.tbl]
    K --> L4[列级 mysql.columns_priv<br/>db.tbl(col)]
    L1 --> M[有一层给了权限即可执行<br/>各层权限取并集，不互相覆盖]
    L2 --> M
    L3 --> M
    L4 --> M
```

图解说明：

- 身份由 **user + host 二元组**唯一确定：同一个用户名从不同主机连进来是两个完全独立的账号，权限互不干扰，这是 MySQL 与多数数据库最不一样的地方。
- host 匹配遵循**「最具体优先」**：`'u'@'localhost'` 优先于 `'u'@'192.168.1.%'`，后者优先于 `'u'@'%'`；老版本自带的匿名账号 `''@'localhost'` 可能抢走匹配，导致「明明建了账号却登录成匿名用户」。
- 权限按**全局 → 库 → 表 → 列**四层存储，判定时取**并集**：任何一层给了权限，操作就允许，高层不会覆盖低层。
- 因为权限是分层存储的记录，`GRANT` 与 `REVOKE` **只有落在同一层级才互相生效**——这是第五节「粒度不匹配」陷阱的根因。

MySQL 的账号体系是"用户名 + 主机名"（user@host）二维的：同一个用户名从不同主机连进来是两个完全独立的账号，权限互不干扰。这是 MySQL 与多数数据库（只按用户名区分账号）最不一样的地方，也是日常运维里最容易踩坑的地方。本文按"创建 → 授权 → 改密 → 撤销 → 删除"的完整生命周期梳理一遍，并把原文中的所有命令与权限清单保留下来。

## 一、背景与前置：root 密码

刚装好的 MySQL（尤其是 5.7 之后）会为 root 生成一个随机初始密码，或要求你在安装时设置。拿到 root 之后，通常第一件事就是改成自己记得住的密码：

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '123456';
```

`ALTER USER ... IDENTIFIED BY` 是 MySQL 5.7.6 之后推荐的标准改密语句；在此之前的老版本（5.6 及更早）用 `SET PASSWORD FOR ... = PASSWORD('...')`。二者语义一致，区别主要在于新语法支持更完整的账号属性修改。**版本敏感，具体以实际安装的版本为准。**

> 安全提醒：示例里的 `123456` 只是占位，生产环境务必使用足够长、包含大小写字母/数字/符号的强密码，并且不要让 root 账号对外开放远程登录。

## 二、创建用户

### 2.1 基本语法

```sql
CREATE USER 'username'@'host' IDENTIFIED BY 'password';
```

各参数含义（原文说明保留）：

- `username` — 你将创建的用户名；
- `host` — 指定该用户在哪个主机上可以登录，如果是本地用户可用 `localhost`；如果想让该用户可以从任意远程主机登录，可以使用通配符 `%`；
- `password` — 该用户的登录密码，密码可以为空，如果为空则该用户可以不需要密码登录服务器。

### 2.2 原文示例

```sql
-- 本机登录的账号
CREATE USER 'dog'@'localhost' IDENTIFIED BY '123456';

-- 指定某台远程主机（原文写作 192.168.1.101_，实际使用时应写成完整 IP，如 '192.168.1.101'）
CREATE USER 'pig'@'192.168.1.101_' IDENDIFIED BY '123456';

-- 允许任意远程主机登录
CREATE USER 'pig'@'%' IDENTIFIED BY '123456';

-- 允许任意主机登录，且密码为空
CREATE USER 'pig'@'%' IDENTIFIED BY '';

-- 允许任意主机登录，不设置密码（等价于空密码）
CREATE USER 'pig'@'%';
```

> 注意：上面第二例原文写的是 `IDENDIFIED`，这是笔误，正确的是 `IDENTIFIED`；主机部分 `192.168.1.101_` 末尾的下划线不是合法的 IP 写法（主机名部分 MySQL 支持 `%` 和 `_` 通配，但 IP 地址必须写完整）。使用时请改成 `'pig'@'192.168.1.101'`。

### 2.3 一条老式写法：GRANT 同时建号并授权

原文还记录了一条常见的"创建 + 授权"一步到位的写法：

```sql
GRANT ALL PRIVILEGES ON sonar.* TO 'sonar'@'localhost' IDENTIFIED BY 'sonar';
FLUSH PRIVILEGES;
```

这是 MySQL 5.7 及更早版本里被广泛使用的"偷懒"写法：账号不存在时 GRANT 会顺带创建它。

**但从 MySQL 8.0 起，这种写法已被移除**——`GRANT` 不再隐式创建用户，且不再接受 `IDENTIFIED BY`，必须先 `CREATE USER` 再 `GRANT`：

```sql
CREATE USER 'sonar'@'localhost' IDENTIFIED BY 'sonar';
GRANT ALL PRIVILEGES ON sonar.* TO 'sonar'@'localhost';
```

`FLUSH PRIVILEGES` 用于让权限变更立即生效。执行 `GRANT`/`CREATE USER`/`DROP USER` 这类账号管理语句时，服务器会自动刷新权限缓存，一般不需要手动 flush；只有直接去改 `mysql.user`、`mysql.db` 等系统表时，才必须显式 `FLUSH PRIVILEGES`。**版本差异以具体版本为准。**

### 2.4 密码策略与账号属性

MySQL 5.7 之后引入了密码校验插件（`validate_password`），默认会校验长度、复杂度等。密码太简单会报错，常见处理是调整策略变量（生产环境不建议长期调低）：

```sql
-- 查看密码策略相关变量
SHOW VARIABLES LIKE 'validate_password%';

-- 临时调低策略（示例，MySQL 5.7/8.0 变量名可能略有差异，以实际版本为准）
SET GLOBAL validate_password.policy = LOW;
SET GLOBAL validate_password.length = 6;
```

`CREATE USER` 还可以一次指定多个账号，或者带上账号属性（如资源限制、SSL 要求、密码过期策略）：

```sql
CREATE USER 'app'@'%' IDENTIFIED BY 'App@2024!'
  WITH MAX_USER_CONNECTIONS 100;
```

关于密码过期、账号锁定等细节，可参考同目录下的《Mysql\<密码过期\>》一文。

## 三、授权

### 3.1 基本语法

```sql
GRANT privileges ON databasename.tablename TO 'username'@'host';
```

- `privileges` — 用户的操作权限，如 `SELECT`、`INSERT`、`UPDATE` 等（详细列表见文末附表）。如果要授予所有权限则使用 `ALL`；
- `databasename` — 数据库名；
- `tablename` — 表名。如果要授予该用户对所有数据库和表的相应操作权限，则可用 `*` 表示，如 `*.*`。

原文示例：

```sql
-- 只给 test 库 user 表的查询和插入权限
GRANT SELECT, INSERT ON test.user TO 'pig'@'%';

-- 给所有库所有表的全部权限（非常危险，慎用）
GRANT ALL ON *.* TO 'pig'@'%';
```

权限粒度从粗到细可以是：全局（`*.*`）→ 库级（`db.*`）→ 表级（`db.table`）→ 列级（`GRANT SELECT(col1, col2) ON db.tbl`）→ 存储过程/函数级（`GRANT EXECUTE ON PROCEDURE db.sp`）。粒度越细越安全，也越难维护，实践中建议"按库授权、按需最小化"。

```text
授权生效范围示意：ON 后面的写法决定落在哪一层

  GRANT SELECT ON *.*            TO 'pig'@'%';   ──▶ 全局   → mysql.user
  GRANT SELECT ON test.*         TO 'pig'@'%';   ──▶ 库级   → mysql.db
  GRANT SELECT ON test.user      TO 'pig'@'%';   ──▶ 表级   → mysql.tables_priv
  GRANT SELECT(name) ON test.user TO 'pig'@'%';  ──▶ 列级   → mysql.columns_priv

  ┌──────────────────────────── 生效范围（并集）────────────────────────────┐
  │  全局 *.*      :  所有库所有表                                            │
  │  库级 test.*   :  test 库下所有表                                          │
  │  表级 test.user:  仅 test.user 一张表                                     │
  │  列级 (name)   :  仅 test.user 的 name 列（SELECT 其他列仍被拒绝）         │
  └──────────────────────────────────────────────────────────────────────────┘

  撤销同理，且必须对同一层级操作：
     GRANT SELECT ON test.user  →  只能  REVOKE SELECT ON test.user
     用 REVOKE SELECT ON *.* 撤销不了表级那条记录（两层不是同一条）
     兜底： REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'pig'@'%';   一把清空

  验证入口：
     SHOW GRANTS FOR 'pig'@'%';       看实际授予情况（含层级写法）
     SELECT CURRENT_USER();           确认当前登录的真实身份
```

图解说明：

- `ON` 后面的写法**直接决定权限落在哪张系统表**，也决定它的生效范围；四层权限彼此独立存储、判定时取并集。
- 撤销必须**按同样的层级**执行：用 `REVOKE SELECT ON *.*` 去撤一个只在表层级授予的 `test.user` 权限，两层不是同一条记录，自然不会生效。
- 正确姿势是**先 `SHOW GRANTS` 看清当初怎么授的，再按同样层级撤销**；实在理不清就用 `REVOKE ALL PRIVILEGES, GRANT OPTION FROM ...` 一把清空后重新按最小权限授予。
- 排查「权限改了不生效」时，用 `SELECT CURRENT_USER();` 确认实际登录身份——改错 `user@host` 组合是最常见的低级失误。

### 3.2 允许被授权者继续授权

注意：用以上命令授权的用户不能给其他用户授权。如果想让该用户可以授权，用以下命令：

```sql
GRANT privileges ON databasename.tablename TO 'username'@'host' WITH GRANT OPTION;
```

`WITH GRANT OPTION` 意味着该用户可以把自己拥有的权限再转授给别的账号，等价于权限的"传染"。因为它实际上是权限放大，生产环境一般只在搭建 DBA 团队分级账号时才用。

### 3.3 查看与验证权限

```sql
-- 查看某个账号当前拥有的权限
SHOW GRANTS FOR 'pig'@'%';

-- 查看当前登录账号的权限
SHOW GRANTS;

-- 权限变更后刷新（仅在直接改系统表时才必需）
FLUSH PRIVILEGES;
```

一个完整的验证流程：

```sql
-- 建库建表
CREATE DATABASE IF NOT EXISTS demo DEFAULT CHARSET utf8mb4;
USE demo;
CREATE TABLE t (id INT PRIMARY KEY, name VARCHAR(50));

-- 建只读账号并授权
CREATE USER 'reader'@'localhost' IDENTIFIED BY 'Read@2024!';
GRANT SELECT ON demo.* TO 'reader'@'localhost';

-- 之后用 reader 登录验证
-- SELECT * FROM demo.t;   -- 成功
-- INSERT INTO demo.t VALUES (1,'a');  -- 报错：INSERT command denied
```

## 四、设置与更改用户密码

原文命令：

```sql
-- 为指定账号改密
SET PASSWORD FOR 'username'@'host' = PASSWORD('newpassword');

-- 当前登录用户改密
SET PASSWORD = PASSWORD('newpassword');
```

示例：

```sql
SET PASSWORD FOR 'pig'@'%' = PASSWORD("123456");
```

说明：

- `SET PASSWORD` 是老版本（5.6 及更早）以及 5.7 中仍然可用的语法；`PASSWORD()` 函数把明文转成哈希值存入系统表。
- **MySQL 8.0 起 `PASSWORD()` 函数已被移除**，`SET PASSWORD = PASSWORD('...')` 会直接报函数不存在的错误。8.0 推荐写法是：

```sql
-- 8.0 推荐
ALTER USER 'pig'@'%' IDENTIFIED BY '123456';
-- 或（8.0 仍支持不带 PASSWORD() 的写法）
SET PASSWORD FOR 'pig'@'%' = '123456';
```

- 管理员也可以用 `mysqladmin` 在命令行改密：

```bash
mysqladmin -u root -p password 'NewPass@2024!'
```

**版本差异较多，请以实际版本为准。**

## 五、撤销用户权限

```sql
REVOKE privilege ON databasename.tablename FROM 'username'@'host';
```

其中 `privilege`、`databasename`、`tablename` 与授权部分含义相同。

示例：

```sql
REVOKE SELECT ON *.* FROM 'pig'@'%';
```

### 5.1 撤销时的"粒度不匹配"陷阱（重要）

原文特别记录了一个关键注意事项：

> 假如你在给用户 `'pig'@'%'` 授权的时候是这样的（或类似的）：`GRANT SELECT ON test.user TO 'pig'@'%'`，则在使用 `REVOKE SELECT ON *.* FROM 'pig'@'%'` 命令并不能撤销该用户对 test 数据库中 user 表的 SELECT 操作。相反，如果授权使用的是 `GRANT SELECT ON *.* TO 'pig'@'%'`，则 `REVOKE SELECT ON test.user FROM 'pig'@'%'` 命令也不能撤销该用户对 test 数据库中 user 表的 Select 权限。

原因是 MySQL 的权限是**分层存储**的：全局权限存在 `mysql.user`，库级权限在 `mysql.db`，表级权限在 `mysql.tables_priv`，列级在 `mysql.columns_priv`。`REVOKE` 只能撤销**与授权时同一层级**的那份记录。用更高层级（`*.*`）的 REVOKE 去撤销一个只在表层级授予的权限，两层根本不是同一条记录，自然不会生效。

正确做法：**先 `SHOW GRANTS` 看清楚是怎么授的，再按同样的层级撤销**；或者干脆 `REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'pig'@'%'` 一把清空。

```sql
-- 查看实际授权情况
SHOW GRANTS FOR 'pig'@'%';

-- 彻底清空某账号的所有权限
REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'pig'@'%';
```

## 六、删除用户

```sql
DROP USER 'username'@'host';
```

说明：

- `DROP USER` 是 MySQL 5.0.2 之后引入的标准做法，会同时清理该账号在各层权限表中的记录，比老式的 `DELETE FROM mysql.user WHERE ...` + `FLUSH PRIVILEGES` 更安全、更干净。
- 删除的账号必须写全 `user@host`，只写用户名会报 `Operation DROP USER failed` 之类的错误；如果不确定有哪些 host 组合，可以先 `SELECT user, host FROM mysql.user;`。
- 被删除账号当前仍在线的连接不会被强制断开，会一直保持到连接结束；`FLUSH PRIVILEGES` 之后才真正拒绝新连接。
- MySQL 5.7 及更早可以用 `DROP USER IF EXISTS`；MySQL 8.0 也支持 `IF EXISTS`，避免账号不存在时报错中断脚本。

```sql
DROP USER IF EXISTS 'pig'@'%';
```

```mermaid
stateDiagram-v2
    [*] --> 不存在
    不存在 --> 已创建无权限: CREATE USER 'u'@'h' IDENTIFIED BY '...'
    已创建无权限 --> 已授权: GRANT 权限 ON db.tbl TO 'u'@'h'
    已授权 --> 可再授权: GRANT ... WITH GRANT OPTION
    可再授权 --> 已授权: REVOKE GRANT OPTION
    已授权 --> 部分授权: REVOKE 单项权限（同层级）
    部分授权 --> 已授权: 再次 GRANT
    已授权 --> 无权限: REVOKE ALL PRIVILEGES, GRANT OPTION
    无权限 --> 已授权: GRANT 重新授予
    已创建无权限 --> 密码已改: ALTER USER ... IDENTIFIED BY
    已授权 --> 密码已改: ALTER USER ... IDENTIFIED BY
    密码已改 --> 已授权: 正常使用
    无权限 --> 已删除: DROP USER 'u'@'h'
    已授权 --> 已删除: DROP USER 'u'@'h'
    密码已改 --> 已删除: DROP USER 'u'@'h'
    已删除 --> 不存在
    note right of 无权限
        USAGE = 仅允许连接，不带任何具体权限
        是 GRANT 的默认权限
    end note
    note right of 已删除
        在线连接不会立即断开
        直到连接结束才失效
    end note
```

图解说明：

- 账号生命周期的闭环是 **建号 → 授权 → 改密 → 撤销 → 删除**；`CREATE USER` 只建号，权限为 `USAGE`（仅允许连接）。
- **8.0 起 `GRANT` 不再隐式建号**，也**不再接受 `IDENTIFIED BY`**，必须 `CREATE USER` 先行；5.7 及更早的「偷懒写法」在 8.0 上会直接报错。
- 撤销可以在不同状态间来回切换（单撤、撤 `GRANT OPTION`、一把清空），但**撤销只对同层级授权生效**；清空后重新按最小权限授予是最稳妥的做法。
- `DROP USER` 会同时清理各层权限表中的记录，比老式 `DELETE FROM mysql.user` + `FLUSH PRIVILEGES` 更干净；**已被删除账号的在线连接不会立即断开**，会保持到连接结束。

## 七、常见问题与注意事项

1. **本地能连、远程连不上**：最常见原因是账号只建了 `'user'@'localhost'`，而远程走的是 `'user'@'%'` 或具体 IP。另外还要检查 MySQL 自身的 `bind-address`（默认常为 `127.0.0.1`，只监听本机）以及防火墙是否放行 3306 端口。`localhost` 在 MySQL 里通常意味着走 Unix socket / 命名管道，不等于 `127.0.0.1`，这两者也是不同的 host。

2. **`CREATE USER` 报 "You are not allowed to create a user with GRANT"**：MySQL 8.0 中 `GRANT` 不再隐式创建账号，必须先 `CREATE USER`。另外用 `root@localhost` 登录后尝试建 `'x'@'%'` 也可能受权限限制。

3. **权限改了不生效**：先确认改的是同一个 `user@host` 组合（`SELECT CURRENT_USER();` 看实际身份），再确认是否用了不同层级；必要时 `FLUSH PRIVILEGES`。

4. **匿名账号**：老版本 MySQL 可能自带 `''@'localhost'` 匿名账号，它会"抢匹配"，导致你明明建了 `'user'@'localhost'` 却登录成了匿名用户，权限不对。排查方式：`SELECT user, host FROM mysql.user WHERE user='';`，有则删除。

5. **最小权限原则**：应用账号只给业务库所需的 `SELECT/INSERT/UPDATE/DELETE`，不要图省事给 `ALL ON *.*`。`FILE`、`SUPER`、`PROCESS`、`SHUTDOWN` 这类管理权限尤其不要给应用。

6. **主机通配符**：host 部分支持 `%`（任意长度任意字符）和 `_`（单个字符）通配，`'192.168.1.%'` 表示该网段。通配范围越大风险越高。

7. **密码明文与日志**：在命令行里直接写密码（`mysql -p123456`）会进 shell 历史，建议用 `-p` 交互输入或配置文件中的 `password=` 配合权限保护；`GRANT ... IDENTIFIED BY` 这类语句也会被写进 binlog 与查询日志，注意日志脱敏。

```mermaid
flowchart TD
    A[连不上 / 权限不对] --> B{能连上吗?}
    B -->|连接被拒绝| C[查 bind-address 是否只监听 127.0.0.1<br/>查防火墙 3306 端口]
    B -->|连接被拒 Access denied| D{账号存在吗?}
    D -->|SELECT user, host FROM mysql.user| E{有对应 host 组合?}
    E -->|没有| F[建号：CREATE USER 'u'@'正确host'<br/>注意 localhost ≠ 127.0.0.1]
    E -->|有但仍失败| G{是匿名账号抢匹配?}
    G -->|SELECT ... WHERE user=''| H[DROP USER ''@'localhost']
    G -->|不是| I[重置密码<br/>ALTER USER ... IDENTIFIED BY]
    B -->|能连但报权限错误| J{查 CURRENT_USER 身份对吗?}
    J -->|不对| K[改的是另一个 user@host<br/>按真实身份重新授权]
    J -->|对| L[SHOW GRANTS 看授了什么]
    L --> M{层级对吗?}
    M -->|撤销没生效| N[REVOKE 层级与 GRANT 不一致<br/>先 SHOW GRANTS 再按同层级撤]
    M -->|权限不足| O[按最小权限补 GRANT<br/>库级 db.* 优先于 *.*]
    B -->|CREATE USER 报 not allowed to create a user with GRANT| P[8.0 起 GRANT 不隐式建号<br/>先 CREATE USER 再 GRANT]
    C --> Q[确认网络策略后放行]
    F --> Q
    H --> Q
    I --> Q
    K --> Q
    N --> Q
    O --> Q
    P --> Q
```

图解说明：

- 「连接被拒绝」与「Access denied」是两类问题：前者通常是**监听地址/防火墙**，后者才是账号与密码问题，先分清能省一半时间。
- **host 匹配是最易踩的坑**：只建了 `'u'@'localhost'` 时远程必然连不上；`localhost` 在 MySQL 里通常意味着走 Unix socket/命名管道，**不等于 `127.0.0.1`**，两者是不同的 host。
- 「权限改了不生效」先查两件事：`SELECT CURRENT_USER();` 确认真实身份，`SHOW GRANTS` 确认授权层级——绝大多数情况是改错了 `user@host` 或撤销层级不匹配。
- 8.0 的行为变化（`GRANT` 不建号、`PASSWORD()` 被移除、`FLUSH PRIVILEGES` 一般非必需）会造成「老脚本突然报错」，**版本差异以实际版本为准**。

### 7.1 版本差异速查

| 能力 | 5.6 及更早 | 5.7 | 8.0 |
| --- | --- | --- | --- |
| 改密推荐语法 | `SET PASSWORD ... = PASSWORD('x')` | `ALTER USER ... IDENTIFIED BY` | `ALTER USER ... IDENTIFIED BY` |
| `PASSWORD()` 函数 | 可用 | 可用 | **已移除** |
| `GRANT ... IDENTIFIED BY` 隐式建号 | 支持 | 支持 | **已移除**，须先 `CREATE USER` |
| `DROP USER IF EXISTS` | 不支持（5.7 之前） | 支持 | 支持 |
| 匿名账号 | 可能自带 | 可能自带 | 默认不再创建 |
| `WITH GRANT OPTION` | 支持 | 支持 | 支持 |
| 新增动态权限 | 无 | 少量 | `ROLE_ADMIN`、`SYSTEM_USER`、`BINLOG_ADMIN` 等 |

图解说明：

- 这张表只标方向，**落地前务必以实际安装版本的官方文档为准**——本仓库所有 MySQL 笔记都遵循「精确事实回官方文档核验」的约定。
- 最容易在升级后炸掉的是两条：**`GRANT ... IDENTIFIED BY` 隐式建号**与 **`PASSWORD()` 函数**，它们是无数运维脚本在 8.0 上突然报错的根因。
- 匿名账号在老版本可能自带并「抢匹配」，升级到 8.0 后默认不再创建，这也是升级后某些「玄学登录问题」消失的原因。
- 8.0 的动态权限（如 `SYSTEM_USER`）会改变「谁是真正的管理员」的判定，高权限账号管理体系在升级时需要重新评估。

## 八、小结

MySQL 用户管理的完整闭环是：`CREATE USER` 建号 → `GRANT` 授权（必要时 `WITH GRANT OPTION`）→ `ALTER USER`/`SET PASSWORD` 改密 → `REVOKE` 按同层级撤销 → `DROP USER` 删除。四个要点务必记住：

- 账号身份是 `user@host` 二元组，不是只有用户名；
- 8.0 起 GRANT 不再自动建号，必须 CREATE USER 先行（版本差异以实际为准）；
- REVOKE 只对同层级授权生效，撤销前先 `SHOW GRANTS`；
- 生产环境坚持最小权限，避免 `ALL ON *.*` 与 `WITH GRANT OPTION`。

---

```mermaid
mindmap
  root((MySQL 权限分类))
    数据操作 DML
      SELECT
      INSERT
      UPDATE
      DELETE
    结构操作 DDL
      CREATE
      ALTER
      DROP
      INDEX
      CREATE VIEW
      SHOW VIEW
    存储程序
      CREATE ROUTINE
      ALTER ROUTINE
      EXECUTE
    账号管理
      CREATE USER
      USAGE
      RELOAD
      GRANT OPTION
    高危管理权限
      FILE 读写服务器文件
      SUPER KILL SET GLOBAL
      PROCESS 看连接
      SHUTDOWN 关机
      REPLICATION CLIENT / SLAVE
    辅助
      LOCK TABLES
      CREATE TEMPORARY TABLE
      SHOW DATABASES
```

图解说明：

- 给应用账号授权时**只从「数据操作 DML」里挑**（`SELECT`/`INSERT`/`UPDATE`/`DELETE`），按库级 `db.*` 授予即可满足绝大多数业务。
- 「高危管理权限」绝对不要给应用：`FILE` 能读写服务器端文件、`SUPER` 能 `KILL` 连接与 `SET GLOBAL`、`SHUTDOWN` 能直接停服务、`PROCESS` 能看全部连接信息。
- 账号管理类权限（`CREATE USER`、`GRANT OPTION`）意味着权限可被转授，等价于权限放大，只在搭建 DBA 分级账号时使用。
- `USAGE` 是 `GRANT` 的默认权限，表示**仅允许连接、不带任何具体权限**——新建账号在授权之前就是这个状态。

## 附表：在 MySQL 中的操作权限

（保留原文权限清单，并补充中文说明）

| 权限 | 允许的操作 |
| --- | --- |
| `ALTER` | Allows use of `ALTER TABLE`. 允许使用 `ALTER TABLE` 修改表结构。 |
| `ALTER ROUTINE` | Alters or drops stored routines. 允许修改或删除存储过程、存储函数。 |
| `CREATE` | Allows use of `CREATE TABLE`. 允许创建表。 |
| `CREATE ROUTINE` | Creates stored routines. 允许创建存储过程、存储函数。 |
| `CREATE TEMPORARY TABLE` | Allows use of `CREATE TEMPORARY TABLE`. 允许创建临时表。 |
| `CREATE USER` | Allows use of `CREATE USER`, `DROP USER`, `RENAME USER`, and `REVOKE ALL PRIVILEGES`. 允许创建、删除、重命名用户，以及 `REVOKE ALL PRIVILEGES`。 |
| `CREATE VIEW` | Allows use of `CREATE VIEW`. 允许创建视图。 |
| `DELETE` | Allows use of `DELETE`. 允许删除数据行。 |
| `DROP` | Allows use of `DROP TABLE`. 允许删除表。 |
| `EXECUTE` | Allows the user to run stored routines. 允许执行存储过程、存储函数。 |
| `FILE` | Allows use of `SELECT INTO OUTFILE` and `LOAD DATA INFILE`. 允许读写服务器端文件（高危权限）。 |
| `INDEX` | Allows use of `CREATE INDEX` and `DROP INDEX`. 允许创建、删除索引。 |
| `INSERT` | Allows use of `INSERT`. 允许插入数据。 |
| `LOCK TABLES` | Allows use of `LOCK TABLES` on tables for which the user also has `SELECT` privileges. 允许对已有 SELECT 权限的表加锁。 |
| `PROCESS` | Allows use of `SHOW FULL PROCESSLIST`. 允许查看完整连接/线程列表。 |
| `RELOAD` | Allows use of `FLUSH`. 允许执行 `FLUSH` 系列操作。 |
| `REPLICATION CLIENT` | Allows the user to ask where slave or master servers are. 允许查询主从服务器的位点信息。 |
| `REPLICATION SLAVE` | Needed for replication slaves. 从库复制所必需的权限。 |
| `SELECT` | Allows use of `SELECT`. 允许查询数据。 |
| `SHOW DATABASES` | Allows use of `SHOW DATABASES`. 允许列出所有数据库。 |
| `SHOW VIEW` | Allows use of `SHOW CREATE VIEW`. 允许查看视图定义。 |
| `SHUTDOWN` | Allows use of `mysqladmin shutdown`. 允许关闭 MySQL 服务。 |
| `SUPER` | Allows use of `CHANGE MASTER`, `KILL`, `PURGE MASTER LOGS`, and `SET GLOBAL` SQL statements. Allows `mysqladmin debug` command. Allows one extra connection to be made if maximum connections are reached. 允许 `CHANGE MASTER`、`KILL`、`PURGE MASTER LOGS`、`SET GLOBAL` 等管理操作，允许 `mysqladmin debug`，并允许在连接数打满时额外建立一个管理连接。 |
| `UPDATE` | Allows use of `UPDATE`. 允许更新数据。 |
| `USAGE` | Allows connection without any specific privileges. 仅允许连接，不带任何具体权限（是 `GRANT` 的默认权限）。 |

> 说明：原文的 `REPLICATION` / `CLIENT` 被断行拆开，实际权限名是 `REPLICATION CLIENT`。权限清单与具体版本有关（例如 MySQL 8.0 新增了 `ROLE_ADMIN`、`SYSTEM_USER`、`BINLOG_ADMIN` 等动态权限），**以具体版本的官方文档为准**。

## 相关笔记

- [mysql-备份](mysql-backup.md)
- [mysql-密码过期](mysql-password-expiry.md)
- [命令行创建database](create-database-cli.md)
- [数据库引擎](database-engines.md)
- [redis-redis 命令](../redis-notes/redis-commands.md)
