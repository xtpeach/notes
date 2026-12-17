---
title: Mysql<密码过期>
notebook: 专业技能
section: MySql
source: OneNote 本地全文索引导出
---

# Mysql<密码过期>

> **一句话**：MySQL 密码过期的典型表现是「能连不能查」——登录可能成功，但一执行语句就报 `ERROR 1820`，必须先用 `ALTER USER`（8.0）或 `SET PASSWORD`（5.7 及更早）改密才能恢复。

MySQL 从 5.6.6 起引入了**密码过期策略（password expiration）**机制：账号的密码可以被设定"有效期"，到期后账号在登录后第一次执行语句时会被拒绝，必须先修改密码。这个特性在 5.7 之后被广泛默认开启，也是新手最常撞上的报错之一——"ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement."

## 一、原文要点

> 使用命令行打开 mysql
>
> ```sql
> SET PASSWORD = PASSWORD('root');
> ```

即：用命令行登录 MySQL 后，执行 `SET PASSWORD` 为**当前登录账号**重设密码，从而解除过期状态。注意这里没有写 `FOR 'user'@'host'`，所以作用对象是当前会话的账号。

> 重要版本差异：`SET PASSWORD = PASSWORD('...')` 这种带 `PASSWORD()` 函数的写法在 MySQL 5.7 及更早可用；**MySQL 8.0 已移除 `PASSWORD()` 函数**，必须改用 `ALTER USER ... IDENTIFIED BY ...` 或不带函数的 `SET PASSWORD = '...'`。**以具体版本为准。**

## 二、背景与现象

### 2.1 什么时候会遇到

1. **MySQL 5.7 / 8.0 新装实例**：某些安装方式（尤其 `mysql_install_db` 初始化或 RPM/DEB 包默认配置）会给所有账号设置 `password_lifetime = 360`（约一年），于是到了时间就过期。
2. **DBA 主动设置**：为满足合规要求，给账号配置密码最长使用天数。
3. **从 5.6/5.7 升级到 8.0**：某些升级路径会继承旧账号的过期属性。
4. **容器镜像**：官方 MySQL 镜像在某些版本里 root 密码被标记为 `expired`，首次登录必须改密。

### 2.2 典型报错

登录时不一定报错（有时能连上），但一执行任何语句就失败：

```text
mysql> SELECT 1;
ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.
```

客户端工具（Navicat、DataGrip、JDBC 连接池）上的表现则是"能连上但任何查询都报权限/密码错误"，排查时很容易误判成权限问题。JDBC 通常会抛出类似 `java.sql.SQLException: Your password has expired. To log in you must change it using a client that supports expired passwords.` 的异常。

### 过期账号的状态机

```mermaid
stateDiagram-v2
    [*] --> 正常: 账号创建<br/>password_expired = N
    正常 --> 到期: password_lifetime 到点<br/>或 ALTER USER ... PASSWORD EXPIRE
    到期 --> 降权连接: 客户端连接成功<br/>disconnect_on_expired_password=OFF
    到期 --> 直接断开: disconnect_on_expired_password=ON<br/>或客户端不支持过期登录
    降权连接 --> 改密: 执行 ALTER USER / SET PASSWORD
    降权连接 --> 拒绝: 执行 SELECT / SHOW 等其他语句<br/>ERROR 1820
    改密 --> 正常: 密码更新<br/>password_expired = N
    直接断开 --> 降权连接: 用 --connect-expired-password 重连
    正常 --> 永不过期: PASSWORD EXPIRE NEVER
    永不过期 --> 正常
```

图解说明：

- 「到期」不等于「锁定」：过期账号默认仍能建立连接，只是被限制成**只能改密**这一种语句，这正是「能连不能查」现象的来源。
- `disconnect_on_expired_password` 决定到期后是「降权连接」还是「直接断开」，后者必须靠 `--connect-expired-password` 或另一个管理账号把开关关掉才能进。
- 改密成功后状态立即回到「正常」，同一会话后续语句即可执行，不需要重连。
- 右下角的 `PASSWORD EXPIRE NEVER` 是长期治理手段：巡检账号、监控账号尤其应该显式设置，避免某天全线报错。

## 三、核心概念与原理

### 3.1 相关系统变量

密码过期由以下几个全局变量控制（`SHOW VARIABLES LIKE 'default_password_lifetime'` 等）：

| 变量 | 含义 |
| --- | --- |
| `default_password_lifetime` | 新建账号的默认密码有效期（天）。`0` 表示永不过期；`>0` 表示天数。MySQL 5.7/8.0 默认值曾为 360，某些版本/发行版为 0，**以实际版本与配置为准**。 |
| `disconnect_on_expired_password` | 密码过期后是否直接断开连接。`ON` 时客户端一登录就被踢；`OFF`（默认）时允许连接但只能执行改密语句。 |
| `validate_password.policy` 等 | 密码复杂度校验（与过期是两件事，但改密时会被一起校验）。 |

注意 `default_password_lifetime` 只影响**之后新建**的账号；已经存在的账号，其过期策略存在账号自身的 `password_lifetime` 属性里，需要用 `ALTER USER` 单独改。

### 3.2 账号级属性

每个账号除了全局默认，还可以单独设置：

- `PASSWORD EXPIRE` — 立即把该账号标记为过期；
- `PASSWORD EXPIRE INTERVAL N DAY` — N 天后过期；
- `PASSWORD EXPIRE NEVER` — 永不过期；
- `PASSWORD EXPIRE DEFAULT` — 跟随全局 `default_password_lifetime`。

查看方式：

```sql
-- MySQL 5.7/8.0 可用，查看账号的密码过期状态
SELECT user, host, password_expired, password_last_changed, password_lifetime
FROM mysql.user;

-- 8.0 中也可以查看更完整的认证信息（列名以具体版本为准）
SELECT user, host, plugin, account_locked, password_expired
FROM mysql.user;
```

`password_expired = 'Y'` 即表示该账号密码已过期。

### 3.3 过期账号到底能做什么

密码过期 ≠ 账号锁定。过期账号在 `disconnect_on_expired_password=OFF`（默认）时：

- 可以建立连接；
- 可以执行 `ALTER USER` / `SET PASSWORD` 修改自己的密码；
- **不能执行其他任何语句**（SELECT、SHOW DATABASES 也不行）；
- 不能在同一个会话里改完密码后立刻恢复全部权限吗？——实际上改密成功后，账号立即恢复正常，同一会话后续语句即可正常执行。

## 四、详细用法

### 4.1 情形一：root 账号密码过期，仍能登录（最常见）

命令行登录：

```bash
mysql -u root -p
# 输入当前（过期的）密码，进入交互界面
```

然后按原文执行：

```sql
-- MySQL 5.7 及更早（原文写法）
SET PASSWORD = PASSWORD('root');
```

MySQL 8.0 写法：

```sql
-- 8.0：PASSWORD() 已移除，用 ALTER USER
ALTER USER USER() IDENTIFIED BY 'root';

-- 或者用 CURRENT_USER()
ALTER USER CURRENT_USER() IDENTIFIED BY 'root';

-- 8.0 也支持不带函数的 SET PASSWORD
SET PASSWORD = 'root';
```

输出说明：执行成功后无返回值、无报错；再执行 `SELECT 1;` 应能正常返回 `1`，说明过期状态已解除。

> 安全提醒：示例里的 `'root'` 作为密码只是占位（也恰好是原文写法），生产环境请设置符合密码策略的强密码。

### 4.2 情形二：连不上去 / 一登录就被踢

当 `disconnect_on_expired_password=ON`，或客户端不支持"过期密码登录"时，连接会被直接断开。处理方式：

**方式 A：用 `--connect-expired-password` 选项登录**

```bash
# mysql 客户端提供该选项，允许以过期密码建立连接以便改密（5.7+ 支持）
mysql -u root -p --connect-expired-password
```

登录后立刻执行 `ALTER USER` 改密。

**方式 B：先关掉断开行为**

需要另一个有管理权限的账号登录后执行：

```sql
SET GLOBAL disconnect_on_expired_password = OFF;
```

**方式 C：用 mysqladmin 改密**（部分版本支持）

```bash
mysqladmin -u root -p password 'NewPass@2024!'
```

**方式 D：走安全模式重置（忘记密码 / root 已无法登录时）**

这是"密码过期"之外的兜底方案，流程为：停库 → 以跳过权限表的方式启动 → 改密 → 正常重启。

```bash
# 1) 停止服务
systemctl stop mysql          # 或 net stop mysql（Windows）

# 2) 跳过权限与认证启动（不要在生产长期这样跑，注意加 skip-networking）
mysqld_safe --skip-grant-tables --skip-networking &
# 或：mysqld --skip-grant-tables --skip-networking

# 3) 免密登录并刷新权限
mysql -u root
FLUSH PRIVILEGES;

# 4) 改密（skip-grant-tables 模式下必须先 FLUSH 才能执行 ALTER USER）
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewPass@2024!';

# 5) 退出，正常重启
systemctl start mysql
```

> Windows 下若用 `--skip-grant-tables`，注意以管理员权限打开 cmd/powershell，并确认 `my.ini` 路径与数据目录正确。不同版本启动参数（`mysqld_safe` 是否仍可用、`--skip-grant-tables` 与 `--skip-networking` 组合）**以具体版本为准**。

### 4.3 情形三：给某个账号设置 / 取消过期策略

```sql
-- 立即标记为过期（下次登录必须改密）
ALTER USER 'app'@'%' PASSWORD EXPIRE;

-- 90 天后过期
ALTER USER 'app'@'%' PASSWORD EXPIRE INTERVAL 90 DAY;

-- 永不过期
ALTER USER 'app'@'%' PASSWORD EXPIRE NEVER;

-- 跟随全局默认
ALTER USER 'app'@'%' PASSWORD EXPIRE DEFAULT;

-- 强制该账号下次登录必须改密（8.0 常用，配合临时密码下发）
ALTER USER 'app'@'%' PASSWORD EXPIRE;
```

### 4.4 情形四：修改全局默认策略

```sql
-- 新账号默认永不过期（生产中常见做法，尤其与外部账号体系/密钥轮转配合时）
SET GLOBAL default_password_lifetime = 0;

-- 或设置为 180 天
SET GLOBAL default_password_lifetime = 180;

-- 持久化到配置文件 my.cnf / my.ini 的 [mysqld] 段
-- [mysqld]
-- default_password_lifetime = 0
```

`SET GLOBAL` 只在本次运行有效，重启后失效；要永久生效必须写配置文件。

### 4.5 情形五：批量处理所有过期账号

```sql
-- 先看哪些账号过期了
SELECT user, host, password_expired, password_last_changed
FROM mysql.user
WHERE password_expired = 'Y';
```

确认后逐个处理（脚本拼装更高效，注意不要误伤系统账号）：

```sql
ALTER USER 'app1'@'%' PASSWORD EXPIRE NEVER;
ALTER USER 'app2'@'%' PASSWORD EXPIRE NEVER;
```

### 排查与修复决策树

```mermaid
flowchart TD
    A["应用/命令行报密码相关错误"] --> B{"报错是什么?"}
    B -->|ERROR 1820 must reset your password| C["典型过期：能连不能查"]
    B -->|Your password has expired<br/>JDBC 异常| C
    B -->|ERROR 1305 FUNCTION PASSWORD does not exist| D["8.0 上用了 5.7 的写法"]
    B -->|password does not satisfy policy| E["复杂度校验，与过期无关"]
    B -->|完全连不上| F["可能是 disconnect_on_expired_password=ON<br/>或根本不是过期问题"]
    C --> G["SHOW VARIABLES LIKE default_password_lifetime"]
    G --> H["查 mysql.user 的 password_expired / password_last_changed"]
    H --> I{"用哪个版本?"}
    I -->|5.7 及更早| J["SET PASSWORD = PASSWORD('新密码')"]
    I -->|8.0| K["ALTER USER USER() IDENTIFIED BY '新密码'"]
    J --> L["验证：SELECT 1 能正常返回"]
    K --> L
    L --> M["长期方案：PASSWORD EXPIRE NEVER<br/>或合理周期 + 监控过期账号数"]
    D --> K
    E --> N["换更强的密码，或仅开发环境调低策略"]
    F --> O["--connect-expired-password 重连<br/>或临时 SET GLOBAL disconnect_on_expired_password=OFF"]
    O --> G
```

图解说明：

- 树的第一层仍然是「读准报错」：`ERROR 1820` 与 JDBC 的 "Your password has expired" 是同一件事的两种表现，而 `ERROR 1305` 是写错了版本语法。
- 版本分叉点（5.7 vs 8.0）是这篇笔记最实用的一条：`PASSWORD()` 函数在 8.0 已被移除，照抄原文命令会直接报错。
- 复杂度校验与过期是两套机制，但它们总在改密那一刻同时生效，所以「改密失败」要先分清是哪一套在拦。
- 最后一层的「长期方案」不能省：只改密不设策略，明年同一时间会再来一次，而且往往是全站同时爆。

### 全局默认与账号属性的关系

```text
default_password_lifetime（全局变量，只影响"之后新建"的账号）
        │
        │  CREATE USER 不显式指定时继承
        ▼
账号级属性（存在 mysql.user 里，每个账号独立）
   ├── PASSWORD EXPIRE DEFAULT  → 跟随全局（默认状态）
   ├── PASSWORD EXPIRE INTERVAL N DAY → N 天后过期
   ├── PASSWORD EXPIRE NEVER    → 永不过期（巡检/监控账号推荐）
   └── PASSWORD EXPIRE          → 立即标记过期（临时密码下发常用）

  关键：改全局变量救不了已经过期的老账号，
        必须对每个账号单独 ALTER USER（可先用 WHERE password_expired='Y' 找出清单）

  持久化提醒：SET GLOBAL 只在本次运行有效 → 要写进 my.cnf 的 [mysqld] 段
```

图解说明：

- 全局默认值与账号属性是「默认 + 覆盖」关系，且全局值**只影响之后新建的账号**，这是最常见的误解来源。
- 因此线上出现批量过期时，正确的动作是：先 `SELECT ... WHERE password_expired='Y'` 列出清单，再逐个 `ALTER USER` 处理，而不是去调全局变量。
- `SET GLOBAL` 不持久化：重启后回到配置文件的值，要长期生效必须写 `my.cnf`/`my.ini`。
- `PASSWORD EXPIRE`（立即过期）不是故障，而是发放临时密码的常用手段：用户首次登录必须改密。

## 五、典型示例：一次完整的排查与修复

假设应用连接 MySQL 8.0 时所有查询报 "Your password has expired"。

```sql
-- 1) 用有管理权限的账号登录，先确认全局配置
SHOW VARIABLES LIKE 'default_password_lifetime';
-- +-------------------------+-------+
-- | Variable_name           | Value |
-- +-------------------------+-------+
-- | default_password_lifetime | 360  |
-- +-------------------------+-------+

-- 2) 确认应用账号的过期状态
SELECT user, host, password_expired, password_last_changed, password_lifetime
FROM mysql.user WHERE user = 'app';
-- 假设输出 password_expired = 'Y'，password_last_changed 为一年前

-- 3) 给应用账号重设密码（业务侧同步更新配置）
ALTER USER 'app'@'%' IDENTIFIED BY 'App@New2024!';
-- 输出：Query OK, 0 rows affected

-- 4) 确认已解除
SELECT user, host, password_expired FROM mysql.user WHERE user = 'app';
-- password_expired 变为 'N'

-- 5) 为避免再次"一年后突然全站报错"，设置策略
ALTER USER 'app'@'%' PASSWORD EXPIRE NEVER;
```

如果是在**命令行直接以该过期账号登录**的场景，则对应原文做法：

```bash
mysql -u app -p
```

```sql
-- 8.0
ALTER USER USER() IDENTIFIED BY 'App@New2024!';
-- 5.7 及更早（原文写法）
SET PASSWORD = PASSWORD('App@New2024!');
```

### 5.7 与 8.0 的写法对照

```text
同一个需求（给当前登录账号改密）在两个版本上的样子

  MySQL 5.7 及更早（原文写法）
     SET PASSWORD = PASSWORD('root');
     └─ PASSWORD() 是内置函数，对明文做散列后写入

  MySQL 8.0
     ALTER USER USER() IDENTIFIED BY 'root';
     ALTER USER CURRENT_USER() IDENTIFIED BY 'root';   ← 等价写法
     SET PASSWORD = 'root';                            ← 不带函数的简写
     └─ PASSWORD() 函数已被移除，照抄原文会报：
        ERROR 1305 (42000): FUNCTION PASSWORD does not exist

  为什么 8.0 要移除：把散列算法从 SQL 里拿掉，改由服务端按账号的认证插件处理，
                    这样才能支持 caching_sha2_password 等新的认证方式。

  其它易混的版本差异（以具体版本为准）
     · 查位点：SHOW MASTER STATUS（8.0.22 前） / SHOW BINARY LOG STATUS（之后）
     · 授权：8.0 的 GRANT 不再隐式建账号，必须先 CREATE USER
     · 默认认证插件：8.0 默认 caching_sha2_password，老客户端可能连不上
```

图解说明：

- 对照表把「同一个需求、两种写法」放在一行，重点是那句报错：`ERROR 1305 FUNCTION PASSWORD does not exist` 就是照抄了旧版写法的直接证据。
- `USER()` 与 `CURRENT_USER()` 都能自动取当前账号，避免手写 `user@host` 出错，是 8.0 上最推荐的写法。
- 最后一块列出的其它版本差异与密码过期没有直接关系，但都出现在同一批「从 5.7 迁到 8.0」的故障里，一起记住更省事。
- 判断版本最可靠的方式始终是 `SELECT VERSION();` 与 `SHOW VARIABLES`，不要凭印象。

## 六、常见问题与注意事项

1. **`PASSWORD()` 函数在 8.0 不存在**：`ERROR 1305 (42000): FUNCTION PASSWORD does not exist`。原文写法只适用于 5.7 及更早，8.0 必须换 `ALTER USER`/`SET PASSWORD = '明文'`。**以具体版本为准。**

2. **改密时报 "Your password does not satisfy the current policy requirements"**：这是 `validate_password` 插件的复杂度校验，与过期无关。解决方式是换更强的密码，或（仅开发环境）调低策略变量。

3. **`ALTER USER` 报 "Operation ALTER USER failed"**：常见于用 `skip-grant-tables` 启动后未先 `FLUSH PRIVILEGES`；或账号的 host 写法不对（`'app'` 少了 `'@'%'`）。`ALTER USER` 必须写完整的 `user@host`（用 `USER()`/`CURRENT_USER()` 可以自动取当前账号）。

4. **改了密码应用还是连不上**：应用侧连接池/配置缓存了旧密码，需同步更新配置并重启或刷新连接池；同时检查是否有多套环境用了不同账号。

5. **不要为了省事全局关闭密码过期**：`default_password_lifetime = 0` 虽然方便，但如果所在组织有合规要求（等保、金融行业规范要求定期改密），应改为"合理周期 + 自动化轮转"，而不是一刀切关闭。

6. **过期策略只对"密码认证"有意义**：如果账号使用 `auth_socket`、证书认证、`caching_sha2_password` 配合外部认证插件等方式，密码过期概念的适用性会不同。认证插件行为**以具体版本为准**。

7. **自动化运维中的坑**：巡检脚本如果用过期账号执行 `SELECT`，会因为密码过期而整体失败。建议巡检账号设置为 `PASSWORD EXPIRE NEVER`，并单独纳入监控（监控 `mysql.user` 中 `password_expired='Y'` 的账号数量）。

8. **MySQL 5.7 与 8.0 默认值差异**：5.7 引入过期策略后，某些安装路径默认 360 天；8.0 的默认值同样是 360，但发行版/容器镜像可能改写。判断唯一可靠的方法是 `SHOW VARIABLES LIKE 'default_password_lifetime';`，不要凭印象。

## 七、小结

- 密码过期是 MySQL 5.6.6+ 的账号级策略，由 `default_password_lifetime`（全局默认）和账号自身的 `PASSWORD EXPIRE ...` 属性共同决定；
- 现象是"能连不能查"，报 `ERROR 1820`；命令行可用 `mysql --connect-expired-password` 登录后改密；
- 改密：5.7 及更早用原文的 `SET PASSWORD = PASSWORD('新密码')`；8.0 用 `ALTER USER USER() IDENTIFIED BY '新密码'`（`PASSWORD()` 已移除，**以具体版本为准**）；
- 排查三步：`SHOW VARIABLES LIKE 'default_password_lifetime'` → 查 `mysql.user.password_expired` → `ALTER USER` 修复；
- 长期方案：为账号明确设置 `PASSWORD EXPIRE NEVER` 或合理周期，并在监控中纳入"过期账号数"，避免业务在毫无预警的情况下整体报密码错误。

## 相关笔记

- [mysql-创建用户](mysql-create-user.md)
- [mysql-备份](mysql-backup.md)
- [命令行创建database](create-database-cli.md)
- [数据库引擎](database-engines.md)
- [redis-redis 命令](../redis-notes/redis-commands.md)
