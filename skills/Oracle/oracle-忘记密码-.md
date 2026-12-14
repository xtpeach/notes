---
title: Oracle<忘记密码>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<忘记密码>

Oracle<忘记密码>

忘记除SYS、SYSTEM用户之外的用户的登录密码

--------------------------------------------------------------------------------

--用SYS (或SYSTEM)用户登录

CONN SYS/PASS_WORD AS SYSDBA;

--修改用户的密码，密码不能是数字开头，否则会出现：ORA-00988: 口令缺失或无效

ALTER USER user_name IDENTIFIED BY "newpassword";

忘记SYS用户，或者是SYSTEM用户的密码

--------------------------------------------------------------------------------

--如果是忘记SYSTEM用户的密码，可以用SYS用户登录。

CONN SYS/PASS_WORD AS SYSDBA;

ALTER USER SYSTEM IDENTIFIED BY "newpassword";

--如果是忘记SYS用户的密码，可以用SYSTEM用户登录。

CONN SYSTEM/PASS_WORD AS SYSDBA;

ALTER USER SYS IDENTIFIED BY "newpassword";

SYS,SYSTEM用户的密码都忘记

--------------------------------------------------------------------------------

sqlplus /nolog;

connect / as sysdba

alter user sys identified by newpassword;

alter user system identified by newpassword;
