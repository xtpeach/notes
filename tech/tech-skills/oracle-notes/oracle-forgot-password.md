---
title: Oracle<忘记密码>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<忘记密码>

Oracle<忘记密码>

> **一句话**：忘谁就用「另一个还能登录的最高权限账号」去 `ALTER USER` 重置它；SYS 与 SYSTEM 全忘时，走操作系统认证 `connect / as sysdba` 这条免密旁路——能登录数据库服务器本机的人，事实上就拥有最高权限。

## 一、背景与总体思路

Oracle 数据库的用户密码与操作系统账号无关，全部存储在数据库内部的数据字典中（`USER$` 等基表，经过不可逆散列处理）。日常运维中最常见的状况是：应用账号、开发账号长期不用，密码遗忘；也可能是接手了一个没有交接文档的历史库，SYS/SYSTEM 密码无从得知。处理思路按「忘了谁」分三种情况，由易到难：

1. **忘记普通用户**（除 SYS、SYSTEM 之外的用户）的登录密码——用 SYS 或 SYSTEM 登录后重置即可；
2. **忘记 SYS 或 SYSTEM 之一**的密码——两者互为备份，用另一个登录重置；
3. **SYS 和 SYSTEM 都忘记**——不再需要旧密码，利用操作系统认证（本机管理员身份）以 `sysdba` 免密登录后重置。

重置密码的通用语句是 `ALTER USER ... IDENTIFIED BY ...`，该操作不需要旧密码，属于 DBA 权限操作。下面的操作均在 SQL*Plus（`sqlplus`）中执行。整体可以记成一个矩阵：**忘谁就用「另一个能登录的最高权限账号」去重置它；全都进不去时，就走操作系统认证这条旁路**。三条路径的权限来源不同——前两条靠数据库内已知的 DBA 账号，第三条靠「能登录数据库服务器本机的操作系统账号」——但殊途同归，最终都落到同一条 ALTER USER 命令上。

在动手之前，先确认两件准备工作，能让后续流程顺畅很多：

- **确认目标库**：`tnsping <服务名>` 或查看 `tnsnames.ora`，明确要操作的是哪个实例/服务；在数据库服务器本机则确认 `ORACLE_SID` 环境变量指向正确。
- **确认账号现状**：如果手里还有任一可登录的 DBA 账号，先查 `DBA_USERS` 看目标账号的 `ACCOUNT_STATUS`——有时根本不是密码忘了，而是账号被 Profile 策略锁定或过期了，处理动作完全不同。

### 处理路径决策树

```mermaid
flowchart TD
    A["某个账号登录不上"] --> B{"先查 DBA_USERS.ACCOUNT_STATUS<br/>能查到的话"}
    B -->|LOCKED| B1["ALTER USER ... ACCOUNT UNLOCK"]
    B -->|EXPIRED| B2["重置密码即解除过期"]
    B -->|OPEN 但报 ORA-01017| C["确实是密码问题"]
    B -->|查不到：没有可用 DBA 账号| D
    C --> E{"忘了谁的密码?"}
    E -->|普通业务用户| F["用 SYS 或 SYSTEM 登录<br/>ALTER USER 目标账号"]
    E -->|SYSTEM| G["用 SYS 登录<br/>ALTER USER SYSTEM"]
    E -->|SYS| H["用 SYSTEM 或任意 SYSDBA 登录<br/>ALTER USER SYS"]
    E -->|SYS 与 SYSTEM 都忘| D["服务器本机 + 操作系统认证"]
    D --> D1["su - oracle<br/>确认 ORACLE_SID / ORACLE_HOME"]
    D1 --> D2["sqlplus /nolog<br/>connect / as sysdba"]
    D2 --> D3["实例未启动则先 STARTUP<br/>再执行 ALTER USER"]
    F --> Z["用新密码试连验证<br/>并同步应用侧连接池配置"]
    G --> Z
    H --> Z
    D3 --> Z
    B1 --> Z
    B2 --> Z
```

图解说明：

- 第一步不是改密码，而是**先看账号状态**：`ACCOUNT_STATUS` 里的 `LOCKED` / `EXPIRED` / `EXPIRED & LOCKED` 分别对应不同动作，很多时候根本不是密码忘了。
- 决策树的三条主干对应三种权限来源：数据库内 DBA 账号（前两支）→ 服务器本机操作系统账号（第三支）；无论走哪支，最后都落到同一条 `ALTER USER ... IDENTIFIED BY ...`。
- 最后一步「用新密码试连 + 同步应用连接池」不能省：只改数据库不改应用，连接池会拿旧密码反复重试，把刚解锁的账号再锁回去。
- 走操作系统认证那条支路时有个前置条件：实例未启动时 `connect / as sysdba` 连到的是 idle 实例，必须先 `STARTUP` 才能改密（改密要读写数据字典）。

## 二、场景一：忘记除 SYS、SYSTEM 用户之外的用户的登录密码

用 SYS（或 SYSTEM）用户登录，然后重置目标用户密码：

```sql
--用SYS (或SYSTEM)用户登录
CONN SYS/PASS_WORD AS SYSDBA;

--修改用户的密码，密码不能是数字开头，否则会出现：ORA-00988: 口令缺失或无效
ALTER USER user_name IDENTIFIED BY "newpassword";
```

说明：

- `CONN` 是 `CONNECT` 的缩写，`AS SYSDBA` 表示以数据库管理员身份连接（此时连接进的是 SYS 的 schema，拥有最高权限）。
- 修改后立即生效，**该用户当前已建立的会话不会被踢出，新密码只影响后续登录**；如需强制该用户下线，可查询 `V$SESSION` 拿到 SID/SERIAL# 后执行 `ALTER SYSTEM KILL SESSION 'sid,serial#';`。
- 用双引号包住密码可以避免密码中含特殊字符导致的解析问题；双引号内的密码会区分大小写。
- 命令末尾的分号在 SQL*Plus 中是语句结束符，不能省。
- 重置完成后用新密码试连一次（`CONN user_name/newpassword`）验证，再通知使用方。
- 如果只是临时替用户登录排障而不想改密码，DBA 也可以用代理认证（`CONN dba_user[user_name]/...`）的方式，视版本支持情况而定，此处不展开。

## 三、场景二：忘记 SYS 用户，或者是 SYSTEM 用户的密码

SYS 与 SYSTEM 是两个内置的最高权限账号，两者可以互相重置。两者的定位略有差别：SYS 是数据字典的所有者，必须以 SYSDBA 身份登录（不能以普通方式连接）；SYSTEM 则是辅助管理账号，用于日常管理操作，避免直接动 SYS。重置方式：

```sql
--如果是忘记SYSTEM用户的密码，可以用SYS用户登录。
CONN SYS/PASS_WORD AS SYSDBA;
ALTER USER SYSTEM IDENTIFIED BY "newpassword";

--如果是忘记SYS用户的密码，可以用SYSTEM用户登录。
CONN SYSTEM/PASS_WORD AS SYSDBA;
ALTER USER SYS IDENTIFIED BY "newpassword";
```

注意：

- 重置 SYS 密码也可以不用 SYSTEM，而是以任意拥有 SYSDBA 权限的账号 `AS SYSDBA` 登录（此时操作的其实是 SYS schema）。
- 修改 SYS 密码会涉及密码文件（`orapwd` 生成的口令文件）：远程通过监听以 SYSDBA 登录时校验的是密码文件。新版数据库重置后库内密码与密码文件会自动同步；若使用的是手工维护或旧版本的密码文件出现不一致，可用 `orapwd` 重建，以具体版本为准。
- 生产环境重置内置账号密码前，先确认应用连接串、监控探针、备份脚本（RMAN）是否在使用该账号，避免连锁故障；重置属于敏感变更，应走变更流程并留痕。

## 四、场景三：SYS、SYSTEM 用户的密码都忘记

此时已经无法用数据库账号登录，改用**操作系统认证（OS Authentication）**：只要能在数据库服务器本机以安装 Oracle 的用户（或 Administrators/oinstall 组成员）身份登录，就能免密码以 SYSDBA 连接本地实例。这个机制的设计初衷是「能物理接触服务器的人，理应能管理这台服务器上的数据库」——所以真正的安全边界不在于数据库密码，而在于服务器本身的登录控制。

完整操作步骤如下：

```bash
# 第 1 步：在数据库服务器本机，用 oracle 属主账号登录（Linux/Unix）
su - oracle
# 确认环境变量指向目标库（示例，以实际安装为准）
echo $ORACLE_SID
echo $ORACLE_HOME

# 第 2 步：启动 SQL*Plus 但不连接
sqlplus /nolog;
```

```sql
-- 第 3 步：用操作系统认证以 SYSDBA 身份连接本地实例
connect / as sysdba

-- 第 4 步：重置两个内置账号的密码
alter user sys identified by newpassword;

alter user system identified by newpassword;
```

输出说明：连接成功会显示 `Connected to an idle instance`（实例未启动）或 `Connected.`（实例已启动）；两条 ALTER 执行后均返回 `User altered.`，密码即刻生效。

说明：

- `sqlplus /nolog` 只启动 SQL*Plus 而不立即连接；`connect / as sysdba` 中的空用户名表示使用操作系统认证，数据库不会去校验任何密码。
- Windows 上通常直接以管理员运行 `sqlplus / as sysdba` 即可；Linux/Unix 上要用 oracle 软件属主账号（如 `su - oracle`）执行，并配置好 `ORACLE_SID`/`ORACLE_HOME` 环境变量。
- 该方式能成功的前提：当前操作系统用户属于 DBA 组（Windows 为 ORA_DBA 组，Unix/Linux 为 dba 组），且通过本地 IPC/本地监听连接本机实例。远程机器上没有操作系统认证资格，不能用此方法。
- 若登录时报「insufficient privileges」，基本就是当前操作系统用户不在 DBA 组，切换用户或加入相应组后再试。
- 实例未启动时 `connect / as sysdba` 会连到 idle 实例，此时不能改密码，先 `STARTUP`（改密码需要数据库处于打开状态，因为要读写数据字典）。
- 多实例环境注意先确认连到的实例（`SELECT instance_name FROM v$instance;`）是目标库，避免改错环境。
- 完成后建议立即评估新密码强度，并检查审计日志中是否有异常登录记录。

### 操作系统认证的完整时序

```mermaid
sequenceDiagram
    participant OS as 操作系统用户 oracle
    participant SP as SQL*Plus
    participant DB as 实例 orcl
    OS->>OS: su - oracle<br/>确认 ORACLE_SID / ORACLE_HOME
    OS->>SP: sqlplus /nolog
    SP-->>OS: 进入 SQL> 但未连接
    OS->>SP: connect / as sysdba
    SP->>DB: 本地 IPC 连接，携带 OS 用户身份
    DB->>DB: 检查 OS 用户是否属于 dba 组
    alt 属于 dba 组
        DB-->>SP: Connected. 或 Connected to an idle instance.
        OS->>SP: alter user sys identified by newpassword;
        SP->>DB: 写数据字典（要求数据库 OPEN）
        DB-->>SP: User altered.
        OS->>SP: alter user system identified by newpassword;
        DB-->>SP: User altered.
    else 不属于 dba 组
        DB-->>SP: insufficient privileges
    end
```

图解说明：

- `connect / as sysdba` 里的空用户名就是「用操作系统身份代替口令」的信号：数据库此时不去校验任何密码，只看当前 OS 用户是否在 dba 组。
- 两处失败点要分清：`insufficient privileges` 是身份不被认可（用户组问题）；`Connected to an idle instance` 是连上了但库没打开，此时必须先 `STARTUP` 才能改密（改密要读写数据字典）。
- 远程机器没有操作系统认证资格，这条路径只在本机有效；远程 SYSDBA 只能靠口令文件。
- 两条 `ALTER USER` 返回 `User altered.` 后密码立即生效，无需重启实例，也不需要刷新口令文件（新版本会自动同步）。

### 应用连接池的旧密码死循环

```text
  1. DBA 重置密码  ──►  2. 应用配置未同步
                              │
                              ▼
              3. 连接池用旧密码重建连接 → ORA-01017
                              │
                              ▼
              4. FAILED_LOGIN_ATTEMPTS 计数 +1（Profile 策略）
                              │
                              ▼
              5. 达到上限 → 账号被锁定 ORA-28000
                              │
                              ▼
              6. DBA 解锁 → 回到第 3 步，无限循环 ♻

  正确顺序（把影响控制在秒级）：
    ① 与应用方约定变更窗口
    ② 先改应用配置（配置中心 / 密钥管理）
    ③ 再改数据库密码
    ④ 刷新或重启连接池，验证连接恢复
    ⑤ 观察审计日志，确认没有旧凭据仍在重试
```

图解说明：

- 死循环的根因是「数据库侧改了、应用侧没改」，而 Profile 的失败次数限制会把「重试」放大成「锁定」，让问题从「连不上」升级成「账号被锁」。
- 因此重置被应用使用的账号时，**顺序**比命令本身更重要：先应用后数据库，中间窗口内新旧密码同时有效才安全。
- 解锁只是治标；只要旧凭据还在被使用，账号就会再次被锁——排障时一定要去应用侧确认配置是否真的生效（含多套环境、多份配置文件的可能）。
- 审计日志是验证手段：重置完成后观察是否仍有 `ORA-01017` 的失败登录记录，能确认有没有漏改的调用方。

## 五、三种场景处理路径速查

| 场景 | 入口 | 关键命令 |
| --- | --- | --- |
| 忘普通用户密码 | SYS 或 SYSTEM 账号 | `ALTER USER user_name IDENTIFIED BY "newpassword";` |
| 忘 SYSTEM 密码 | SYS 账号 | `ALTER USER SYSTEM IDENTIFIED BY "newpassword";` |
| 忘 SYS 密码 | SYSTEM 账号 | `ALTER USER SYS IDENTIFIED BY "newpassword";` |
| SYS、SYSTEM 全忘 | 服务器本机 + 操作系统认证 | `connect / as sysdba` 后执行上述 ALTER |

## 六、常见问题与注意事项

1. **ORA-00988: 口令缺失或无效**：密码以数字开头、含未加引号的特殊字符、或超过长度限制都会触发。稳妥做法是给密码加双引号，且不要用数字开头（如笔记要点所提醒）。
2. **ORA-01017: invalid username/password**：用户名或密码错误。注意大小写校验行为随版本与参数不同（如 11g 起 `sec_case_sensitive_logon`），以具体版本为准。多次输错可能触发账号锁定（Profile 中 FAILED_LOGIN_ATTEMPTS 限制）。
3. **账号被锁定与密码过期**：Profile 策略可能导致 `ORA-28000: the account is locked` 或 `ORA-28001: the password has expired`。重置密码即可同时解除过期状态；仅锁定可用 `ALTER USER user_name ACCOUNT UNLOCK;` 解锁。想查某账号的 Profile 与限制，可查 `DBA_USERS`、`DBA_PROFILES` 视图。
4. **权限越级要克制**：`AS SYSDBA` 操作会写审计日志，重置他人密码属于敏感变更，生产环境请走变更流程并提前通知使用方，操作留痕。
5. **安全管理建议**：不要在脚本、shell 历史或聊天工具中明文留密码；重置完毕用新密码验证登录；对不再使用的账号先 `ALTER USER ... ACCOUNT LOCK` 观察，而不是直接 DROP；有条件时启用统一口令策略（Profile 的密码复杂度与生命周期校验函数）。
6. **版本差异**：本文以经典 SQL*Plus 用法为准。12c 及以后的多租户（CDB/PDB）架构下需先确认连接的是哪个容器（`SHOW CON_NAME` / `ALTER SESSION SET CONTAINER=...`），普通业务用户定义在 PDB 中，重置要在对应 PDB 里执行；CDB 下的通用用户（C## 开头）才在根容器操作。PDB 未打开（`OPEN MODE` 不为 READ WRITE）时先 `ALTER PLUGGABLE DATABASE ... OPEN;`。

## 七、常用辅助命令速查

配合重置密码，这几个命令在排障时经常一起用到：

```sql
-- 查看账号状态（OPEN / LOCKED / EXPIRED 等在 account_status 列）
SELECT username, account_status, profile FROM dba_users WHERE username = 'USER_NAME';

-- 查看该账号所属 Profile 的密码策略（失败锁定次数、过期天数等）
SELECT resource_name, limit FROM dba_profiles
 WHERE profile = (SELECT profile FROM dba_users WHERE username = 'USER_NAME')
   AND resource_type = 'PASSWORD';

-- 解锁账号
ALTER USER user_name ACCOUNT UNLOCK;

-- 手工踢掉该用户的现存会话（先查 V$SESSION 取 SID, SERIAL#）
ALTER SYSTEM KILL SESSION 'sid,serial#' IMMEDIATE;
```

`account_status` 常见取值的组合含义：`OPEN` 正常；`EXPIRED` 密码已过期（重置即恢复）；`LOCKED` 已锁定；`EXPIRED & LOCKED` 两者兼有——重置密码后再 `ACCOUNT UNLOCK` 即可。查完策略再动手，能避免「重置完第二天又过期」的循环。

另一个常见的连带问题是「应用连接池里的旧密码」：重置密码后，应用侧必须同步更新配置并重启或刷新连接池，否则连接池会用旧密码不断重建连接，反复触发 `ORA-01017` 与 FAILED_LOGIN_ATTEMPTS 计数，最终把刚解锁的账号又锁回去。重置任何被应用使用的账号前，先和负责该应用的同事对好变更窗口，按「先改应用配置、再改数据库密码、最后验证连接池恢复」的顺序执行，把影响控制在秒级。

另一个常见的连带问题是「应用连接池里的旧密码」：重置密码后，应用侧必须同步更新配置并重启或刷新连接池，否则连接池会用旧密码不断重建连接，反复触发 `ORA-01017` 与 FAILED_LOGIN_ATTEMPTS 计数，最终把刚解锁的账号又锁回去。重置任何被应用使用的账号前，先和负责该应用的同事对好变更窗口。

### 密码的完整生命周期

```mermaid
stateDiagram-v2
    [*] --> 创建: CREATE USER ... IDENTIFIED BY
    创建 --> 正常使用: 登录成功，FAILED_LOGIN_ATTEMPTS 计数归零
    正常使用 --> 失败累计: 连续输错密码
    失败累计 --> 正常使用: 成功登录一次即清零
    失败累计 --> 锁定: 达到 FAILED_LOGIN_ATTEMPTS
    锁定 --> 自动解锁: PASSWORD_LOCK_TIME 到期
    锁定 --> 手工解锁: ALTER USER ... ACCOUNT UNLOCK
    自动解锁 --> 正常使用
    手工解锁 --> 正常使用
    正常使用 --> 临期: 接近 PASSWORD_LIFE_TIME
    临期 --> 宽限期: 过期后进入 PASSWORD_GRACE_TIME<br/>登录时提示改密
    宽限期 --> 正常使用: 用户自行改密
    宽限期 --> 过期锁定: 宽限期结束仍未改
    过期锁定 --> 正常使用: DBA 重置密码
    正常使用 --> 禁用: ALTER USER ... ACCOUNT LOCK<br/>（僵尸账号先锁观察）
    禁用 --> [*]: 确认无用后 DROP
```

图解说明：

- 这张状态图解释了为什么「改密」能一次解决多个问题：重置密码同时解除过期状态，而锁定需要单独 `ACCOUNT UNLOCK`。
- 两条独立的失败路径值得注意：**失败次数**导致锁定、**生命周期**导致过期，它们互不影响但都会表现为「登不上」。
- 宽限期是容易被忽略的一环：过期后并非立刻不可用，而是先进入提示改密的窗口，监控告警应该在这个阶段就介入。
- 治理视角看这张图：僵尸账号的正确处置是「先 LOCK 观察、再 DROP」，而不是直接删除。

```text
Profile 密码参数速查（阈值按企业安全规范调整）

  ┌──────────────────────────┬────────────────────────────────────┐
  │ 参数                       │ 含义                                │
  ├──────────────────────────┼────────────────────────────────────┤
  │ FAILED_LOGIN_ATTEMPTS     │ 连续失败多少次锁定                    │
  │ PASSWORD_LOCK_TIME        │ 锁定持续多久后自动解锁（天）           │
  │ PASSWORD_LIFE_TIME        │ 密码有效期（天）                       │
  │ PASSWORD_GRACE_TIME       │ 过期后的宽限期（天），期间提示改密      │
  │ PASSWORD_REUSE_TIME       │ 多少天内不许复用旧密码                 │
  │ PASSWORD_REUSE_MAX        │ 至少改过多少次才能复用                 │
  │ PASSWORD_VERIFY_FUNCTION  │ 复杂度校验函数（如 verify_function_11G）│
  └──────────────────────────┴────────────────────────────────────┘

  查某账号的策略：
    SELECT resource_name, limit FROM dba_profiles
     WHERE profile = (SELECT profile FROM dba_users WHERE username='X')
       AND resource_type = 'PASSWORD';

  查账号状态：
    SELECT username, account_status, profile FROM dba_users WHERE username='X';
    account_status：OPEN / LOCKED / EXPIRED / EXPIRED & LOCKED
```

图解说明：

- 表格把 Profile 的口令参数按「生命周期」归类：失败锁定类、有效期类、复用限制类、复杂度校验类。
- `PASSWORD_REUSE_TIME` 与 `PASSWORD_REUSE_MAX` 是「或」的关系，实践中通常二选一或同时设置以加强限制。
- 排查「重置完第二天又过期」的循环时，就要用上面的两条查询先看清策略，再决定是改密还是调 Profile。
- `account_status` 的四种组合是判断入口：只有先分清是锁定还是过期，才不会做无用功。

## 八、密码策略与长期治理：从「忘密码」到「不再忘」

密码重置是应急，治理才是长效方案。忘记密码的频率高，通常反映两类问题：一是账号太多且长期不用（僵尸账号），二是没有统一的密码托管机制。这两个问题解决了，本文前面的应急场景出现频率自然会降下来。Oracle 提供了 Profile 来做口令策略管理：

```sql
-- 创建一个口令策略 Profile（示例，阈值按企业安全规范调整）
CREATE PROFILE app_profile LIMIT
  FAILED_LOGIN_ATTEMPTS 5          -- 连续失败 5 次锁定
  PASSWORD_LOCK_TIME 1             -- 锁定持续 1 天后自动解锁
  PASSWORD_LIFE_TIME 90            -- 密码有效期 90 天
  PASSWORD_GRACE_TIME 7            -- 过期后 7 天宽限期，登录时提示修改
  PASSWORD_REUSE_TIME 365          -- 365 天内不许复用旧密码
  PASSWORD_REUSE_MAX 5             -- 或至少改过 5 次才能复用
  PASSWORD_VERIFY_FUNCTION verify_function_11G;  -- 复杂度校验函数

-- 把 Profile 绑定到用户
ALTER USER user_name PROFILE app_profile;

-- 查看某个 Profile 的完整策略
SELECT resource_name, limit FROM dba_profiles
 WHERE profile = 'APP_PROFILE' AND resource_type = 'PASSWORD';
```

其中 `PASSWORD_VERIFY_FUNCTION` 指向的校验函数负责检查密码复杂度（长度、字符类别等），Oracle 自带 `verify_function_11G` 等脚本，也可自建。配合策略之外，管理习惯上建议：

1. **应用账号与人的账号分离**：应用账号密码托管到配置中心/密钥管理服务，变更走流程；个人不共享应用账号。
2. **定期盘点**：用 `DBA_USERS` 的 `LAST_LOGIN`（较新版本提供）或审计记录找出长期未登录的账号，先 LOCK 观察再清理。
3. **有效期与告警联动**：PASSWORD_LIFE_TIME 到期前通过监控告警提醒换密码，避免「过期才发现」。
4. **把本篇的三种重置场景写进运维手册**：含服务器本机操作步骤与权限申请路径，真正遇到时按手册执行即可。

## 九、小结

忘记 Oracle 密码的处理矩阵很简单：忘普通用户找 SYS/SYSTEM，忘 SYSTEM 找 SYS，忘 SYS 找 SYSTEM，两者全忘就用操作系统认证 `connect / as sysdba` 免密进入。核心命令只有一条——`ALTER USER user_name IDENTIFIED BY "newpassword";`。操作中注意密码规则（不以数字开头、特殊字符加引号）、账号锁定与过期状态的处理，以及在 CDB/PDB 架构下先选对容器。最后强调：免密进入数据库的能力同时意味着风险，凡是能在本机免密 `AS SYSDBA` 连接的操作系统账号都在事实上拥有最高权限，务必做好服务器登录控制、账号审计与变更留痕，密码重置只是应急手段，日常还是要靠规范的密码管理与密钥托管。

## 相关笔记

- [oracle-centos6.5_x86_64安装oracle](oracle-centos65-x8664-install.md)
- [oracle-centos6.5安装oracle11g](oracle-centos65-oracle11g-install.md)
- [oracle-centos7.0_x86_64安装oracle](oracle-centos70-x8664-install.md)
- [oracle-命令行sqlplus登陆](oracle-sqlplus-cli-login.md)
- [oracle-导数据操作步骤](oracle-data-import-steps.md)
