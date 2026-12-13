---
title: Oracle<导数据操作步骤>
notebook: 专业技能
section: Oracle
source: OneNote 本地全文索引导出
---

# Oracle<导数据操作步骤>

Oracle<导数据操作步骤>

1.创建表空间

--------------------------------------------------------------------------------

chown -R oracle:oinstall /home/oradata/（缺少权限的情况下）

create tablespace bdcdj_platform

datafile 'D:\app\user\oradata\orcl\bdcdj_platform.dbf' size 500M

autoextend on next 10M maxsize unlimited

LOGGING EXTENT MANAGEMENT LOCAL SEGMENT SPACE MANAGEMENT AUTO

2.创建用户名（dba管理员权限）

--------------------------------------------------------------------------------

create user bdcdj_platform identified by bdcdj_platform default tablespace bdcdj_platform;

grant create session ,connect, resource,dba to bdcdj_platform;

GRANT CREATE ANY TABLE TO bdcdj_platform;

GRANT SELECT ANY TABLE TO bdcdj_platform;

GRANT COMMENT ANY TABLE TO bdcdj_platform;

GRANT LOCK ANY TABLE TO bdcdj_platform;

GRANT SELECT ANY DICTIONARY TO bdcdj_platform;

3.导出、导入dmp数据文件（即数据备份）

--------------------------------------------------------------------------------

$EXP(命令前面需要加上'$')

$EXP bdcdy_platform/sys@ORCL20 BUFFER=64000 FILE=D:\bdcdy_platform.dmp OWNER=(bdcdy_platform) tables=(xxx%);

注意：owner 和 tables 不能同时存在

$EXP dev/dev@orcl_153 tables=(ba_rzjl) file=E:\ba_rzjl.dmp

$EXP bdcdj_typt/bdcdj_typt@192.168.8.234:1521/orcl tables=(ba_rzjl) file=E:\ba_rzjl.dmp

$EXP bdcdj_typt/bdcdj_typt@orcl tables=(ba_rzjl) file=E:\ba_rzjl.dmp owner=(gaofeng)

$IMP

$IMP bdcdy_platform/sys@ORCL_153 file=D:\bdcdy_platform.dmp full=y

$IMP bdcdj_platform_bz/gtis@orcl file=C:\Users\Administrator\Desktop\bdcdj_platform_bz.dmp full=y

$IMP bdcdj_typt/bdcdj_typt@orcl file=C:\Users\Administrator\Desktop\bdcdj_platform_bz.dmp full=y

$IMP gaofeng/gaofeng@orcl file=E:\ba_rzjl.dmp full=y

4.删除用户

--------------------------------------------------------------------------------

alter user zsjg account lock;

select username,sid,serial# from v$session where username = 'ZSJG';

alter system kill session'8,3884';

以system用户登录，查找需要删除的用户：

--查找用户

select  *　from dba_users;

--查找工作空间的路径

select * from dba_data_files;

--删除用户

drop user 用户名称 cascade;

--删除表空间

drop tablespace 表空间名称 including contents and datafiles cascade constraint;

例如：删除用户名成为LYK，表空间名称为LYK

--删除用户，及级联关系也删除掉

drop user LYK cascade;

--删除表空间，及对应的表空间文件也删除掉

drop tablespace LYK including contents and datafiles cascade constraint;
