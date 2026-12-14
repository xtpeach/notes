---
title: windows bat
notebook: 专业技能
section: Windows
source: OneNote 本地全文索引导出
---

# windows bat

## 一、背景：什么是批处理

批处理（Batch Processing）是 Windows 命令解释器 `cmd.exe` 的脚本形式，文件扩展名为 `.bat`（早期还有 `.cmd`，语义基本一致）。它把一串命令按顺序写进文本文件，执行时由 `cmd.exe` 逐行读取、解析并执行。

它的定位类似于 Linux 下的 shell 脚本，但语言能力要弱得多：没有真正的函数（只能用 `call` 模拟）、没有数组、没有异常处理、字符串处理靠环境变量裁剪。不过因为它**零依赖、与系统深度集成**，在日常运维里依然不可替代：

- 批量改文件名、批量合并文件、批量拷贝备份；
- 开机自启动脚本、部署前的环境准备；
- 简单的自动化任务与日志收集；
- 调用其他命令行工具（`robocopy`、`schtasks`、`netsh` 等）做组合编排。

### 1.1 一个批处理文件长什么样

```bat
@echo off
REM 这是一行注释
echo 你好，批处理
pause
```

保存为 `hello.bat`，双击运行即可。三个要点：

- **编码与换行**：脚本文件必须是**ANSI（GBK）编码 + CRLF 换行**才能正确显示中文。用记事本另存为「ANSI」，或在 VS Code 里选 `GBK` 编码。UTF-8（尤其是带 BOM）在部分 `cmd.exe` 下会出现中文乱码，具体表现以系统版本为准。
- **CRLF 换行**：Unix 的 LF 换行有时会导致 `cmd.exe` 解析异常（尤其在 `goto` 标签匹配上），建议保持 CRLF。
- **不要用全角符号**：中文输入法下的 `，` `（` `）` 会被当成文本而不是语法，会直接报语法错误。

### 1.2 执行上下文与常见习惯

批处理默认「回显」——每执行一行命令，先把这行命令本身打印到屏幕上。生产脚本第一行几乎都是 `@echo off`。另外还有几条通用建议：

- 文件开头加 `@echo off`，必要时加 `setlocal`；
- 路径尽量用**绝对路径**，或用 `%~dp0` 取脚本所在目录；
- 涉及删除、覆盖的操作，先 `echo` 出来确认无误再执行；
- 用 `>nul 2>nul` 屏蔽噪音输出，用 `>>log.txt 2>&1` 收集日志。

## 二、回显、返回值与注释

### 2.1 echo 与 @

```bat
@                     # 关闭单行回显（只影响本行）
echo off              # 从下一行开始关闭回显
@echo off             # 从本行开始关闭回显。一般批处理第一行都是这个
echo on               # 从下一行开始打开回显
echo                  # 显示当前是 echo off 状态还是 echo on 状态
echo.                 # 输出一个"回车换行"，空白行
```

关于 `echo.`：后面紧跟的字符决定了它的行为，除了 `echo.` 之外，`echo,` `echo;` `echo+` `echo[` `echo]` `echo/` `echo\` 都能达到输出空行的效果（原理是这些字符本身不是重定向符或管道符，`echo` 会把其余部分当作空内容输出）。

需要注意 `echo` 后面紧跟的文本如果以数字开头或包含 `:`，可能被误解析。更稳妥的空行写法是 `echo/`，或者干脆用 `echo(`（兼容性好且在括号块内不易出错）。

### 2.2 errorlevel

```bat
echo %errorlevel%
```

每个命令运行结束后，可以查看它的返回码。默认值为 0，一般命令执行出错会把 `errorlevel` 设为 1（或其他非 0 值）。

注意事项：

- `errorlevel` 不是「变量」而是伪变量，读取用 `%errorlevel%`，判断用 `if errorlevel 1`（表示「>= 1」）或 `if %errorlevel% equ 1`（表示「等于 1」）；
- 有些命令成功时也返回非 0（历史遗留的 `choice`、`find` 等），不要假设「非 0 一定是失败」，要看具体命令文档；
- `if errorlevel N` 的语义是「errorlevel >= N」，要判断「等于」必须用 `if %errorlevel% equ N`。

### 2.3 rem 与 ::

```bat
rem 这是注释
:: 这也是注释
```

注释行不执行操作。区别在于：`rem` 是正式命令，会被解析（因此在括号块里可用）；`::` 是**标签行**的变体，标签不执行也基本不占解析时间，但**不能用在 `for`/`if` 的括号块内部**，否则会报错。

### 2.4 pause、title、ver、cls

```bat
pause                # 暂停，提示"请按任意键继续..."
title 新标题          # 可以看到 cmd 窗口的标题栏变了
ver                  # 显示系统版本
cls                  # 清屏
```

`pause` 常放在脚本末尾，防止双击运行后窗口一闪而过。`pause >nul` 可以只保留暂停效果而屏蔽提示文字。

## 三、文件与目录操作

### 3.1 dir —— 显示文件夹内容

```bat
dir                  # 显示当前目录中的文件和子目录
dir /a               # 显示当前目录中的文件和子目录，包括隐藏文件和系统文件
dir c: /a:d          # 显示 C 盘当前目录中的目录
dir c: /a:-d         # 显示 C 盘根目录中的文件
dir c: /b/p          # /b 只显示文件名，/p 分页显示
dir *.exe /s         # 显示当前目录和子目录里所有的 .exe 文件
```

`/a` 后面可以跟属性字符组合，`d` 目录、`-d` 非目录、`h` 隐藏、`s` 系统、`r` 只读、`a` 存档，属性前加 `-` 表示取反。`/b`（bare）只输出文件名不带日期大小，适合管道给 `for` 处理。`/s` 递归子目录。`/o` 可以排序（如 `/o:n` 按名、`/o:d` 按日期、`/o:-n` 逆序）。

### 3.2 cd —— 切换目录

```bat
cd                   # 显示当前目录
cd ..                # 进入上一级目录
cd \                 # 进入根目录
cd /d d:sdk          # 可以同时更改盘符和目录
```

关键点：**不带 `/d` 时，`cd` 无法跨盘符切换**。例如当前在 `C:\`，执行 `cd d:\sdk` 只会显示 `D:\sdk` 而不真正切换。`cd` 不带参数时显示当前目录（原文记作「进入根目录」，实际行为是显示当前目录；进入根目录应写 `cd \`）。

### 3.3 md —— 创建目录

```bat
md d:abc             # 如果 d:a 不存在，将会自动创建中级目录
```

`md` 等价于 `mkdir`，默认会自动创建中间级目录。如果命令扩展名被停用，则需要键入 `mkdir abc`（`md` 是扩展名启用时才可用的缩写）。

### 3.4 rd —— 删除目录

```bat
rd abc               # 删除当前目录里的 abc 子目录，要求为空目录
rd /s/q d:temp       # 删除 d:temp 文件夹及其子文件夹和文件，/q 安静模式
```

`/s` 表示递归删除子目录和文件，`/q` 表示不询问确认。注意 `rd` 只能删目录，删文件要用 `del`。

### 3.5 del —— 删除文件

```bat
del d:test.txt       # 删除指定文件，不能是隐藏、系统、只读文件
del /q/a/f d:temp*.*
REM 删除 d:temp 文件夹里面的所有文件，包括隐藏、只读、系统文件，不包括子目录
del /q/a/f/s d:temp*.*
REM 删除 d:temp 及子文件夹里面的所有文件，包括隐藏、只读、系统文件，不包括子目录
```

参数含义：`/q` 安静模式（不逐个确认）、`/f` 强制删除只读文件、`/a` 按属性筛选、`/s` 递归子目录。`del` 只删文件，**不会删除子目录本身**。

### 3.6 ren —— 重命名

```bat
ren d:temp tmp       # 支持对文件夹的重命名
```

`ren`（或 `rename`）的语法是 `ren [Drive:][path] filename1 filename2`。注意第二参数**只能是新文件名，不能带路径**，要移动位置得用 `move`。详细用法见《修改文件名bat》笔记。

### 3.7 type —— 显示文件内容

```bat
type c:boot.ini      # 显示指定文件的内容，程序文件一般会显示乱码
type *.txt           # 显示当前目录里所有 .txt 文件的内容
```

`type` 直接把文件按当前代码页输出到屏幕，二进制文件会显示乱码。配合 `more` 可以分屏。

### 3.8 copy —— 拷贝文件

```bat
copy c:test.txt d:test.bak
REM 复制 c:test.txt 文件到 d:，并重命名为 test.bak

copy con test.txt
REM 从屏幕上等待输入，按 Ctrl+Z 结束输入，输入内容存为 test.txt 文件

copy 1.txt + 2.txt 3.txt
REM 合并 1.txt 和 2.txt 的内容，保存为 3.txt 文件
REM 如果不指定 3.txt ，则保存到 1.txt

copy test.txt +
REM 复制文件到自己，实际上是修改了文件日期
```

关于设备名：`con` 代表屏幕（控制台），`prn` 代表打印机，`nul` 代表空设备（写入的任何内容都被丢弃）。它们是 DOS 时代遗留的保留设备名，至今在 `cmd.exe` 里仍然有效。

### 3.9 xcopy —— 增强拷贝

```bat
xcopy d:mp3 e:mp3 /s/e/i/y
REM 复制 d:mp3 文件夹、所有子文件夹和文件到 e:，覆盖已有文件
```

参数：`/s` 复制非空子目录、`/e` 连空目录一起复制、`/i` 目标不确定时当作目录、`/y` 覆盖时不提示。`xcopy` 比 `copy` 强在能复制目录树，但**不会保留文件权限（ACL）和创建时间等元数据**。Windows Vista 之后还提供了 `robocopy`，在大量文件、断点续传、镜像同步等场景下更健壮，日常备份优先考虑 `robocopy`。

### 3.10 tree —— 显示目录结构

```bat
tree d:              # 显示 D 盘的文件目录结构
tree /f              # 同时显示每个目录下的文件名
```

### 3.11 pushd 与 popd

```bat
@echo off
c: & cd & md mp3        # 在 C: 建立 mp3 文件夹
md d:mp4                # 在 D: 建立 mp4 文件夹
cd /d d:mp4             # 更改当前目录为 d:mp4
pushd c:mp3             # 保存当前目录，并切换当前目录为 c:mp3
popd                    # 恢复当前目录为刚才保存的 d:mp4
```

`pushd` / `popd` 是一个**目录栈**：每次 `pushd` 把当前目录压栈并切换，`popd` 弹出并恢复到上一次的目录。它们可以嵌套，适合「临时去别处干活，干完回原地」的脚本。额外好处是：`pushd` 到 UNC 网络路径会自动映射一个临时盘符，而 `cd` 不支持 UNC。

### 3.12 subst —— 映射磁盘

```bat
subst z: serverd      # 这样输入 z: 就可以访问 serverd 了
subst z: /d           # 取消该映射
subst                 # 显示目前所有的映射
```

`subst` 把一个本地路径「伪装」成一个盘符，对只能接受盘符的老程序很有用。注意它**不是真正的网络映射**，只在当前登录会话内有效，重启后消失（`net use` 才是网络映射，且可以设置开机自动恢复）。

## 四、日期时间与卷标

```bat
date           # 显示当前日期，并提示输入新日期，按"回车"略过输入
date/t         # 只显示当前日期，不提示输入新日期
time           # 显示当前时间，并提示输入新时间，按"回车"略过输入
time/t         # 只显示当前时间，不提示输入新时间

vol            # 显示卷标
label          # 显示卷标，同时提示输入新卷标
label c:system # 设置 C 盘的卷标为 system
```

重要提醒：修改系统日期/时间需要**管理员权限**；而且 `date` 的格式受系统区域设置影响（中文系统常见 `yyyy/MM/dd` 或 `yyyy-MM-dd`）。脚本里不要依赖 `date /t` 的输出格式去解析，因为不同区域设置下格式差异很大。更稳妥的方式是用 `wmic os get localdatetime`（较新系统上 `wmic` 已被标记为弃用，可改用 PowerShell 的 `Get-Date`）。

## 五、流程控制

### 5.1 goto 与标签

```bat
:label         # 行首为 : 表示该行是标签行，标签行不执行操作
goto label     # 跳转到指定的标签那一行
```

`:label` 是标签，`goto label` 跳转过去。常用于错误处理和「菜单循环」结构：

```bat
@echo off
:menu
echo 1. 查看目录
echo 2. 退出
set /p c=请选择:
if "%c%"=="1" ( dir & goto menu )
if "%c%"=="2" goto :eof
goto menu
```

`:eof` 是 `cmd.exe` 内置的特殊标签，`goto :eof` 表示直接跳到文件末尾（相当于退出当前脚本）。

### 5.2 if —— 条件判断

```bat
if "%1"=="/a" echo 第一个参数是/a
if /i "%1" equ "/a" echo 第一个参数是/a
REM /i 表示不区分大小写，equ 和 == 是一样的，其它运算符参见 if/?

if exist c:test.bat echo 存在 c:test.bat 文件

if not exist c:windows (
    echo 不存在 c:windows 文件夹
)

if exist c:test.bat (
    echo 存在 c:test.bat
) else (
    echo 不存在 c:test.bat
)
```

比较运算符：`equ` 等于、`neq` 不等于、`lss` 小于、`leq` 小于等于、`gtr` 大于、`geq` 大于等于。字符串比较用 `==`（或 `equ`），数值比较**必须**用 `equ/neq/lss/...` 这一组，否则是按字符串字典序比较，会得到反直觉的结果。

关键注意点：

- **字符串比较一定要加引号**，如 `if "%1"=="/a"`。如果 `%1` 为空，不加引号会变成 `if =="/a"`，直接语法报错；
- 括号块里 `else` 必须和 `)` 写在同一行，否则 `cmd.exe` 解析会出错；
- `if exist` 支持通配符，`if exist *.txt` 判断当前目录是否有 txt 文件。

### 5.3 for —— 循环

这是批处理里最强大也最绕的命令，务必对照 `for /?` 来看。

**基本形式：遍历一组值**

```bat
for %%i in (c: d: e: f:) do echo %%i
REM 依次调用小括号里的每个字符串，执行 do 后面的命令
REM 注意 %%i，在批处理中 for 语句调用参数用 2 个 %
REM 默认的字符串分隔符是"空格键"，"Tab键"，"回车键"
```

在**批处理文件**里循环变量必须写 `%%i`；在**命令行**里直接敲只用一个 `%i`。变量名必须是单个字母。

```bat
for %%i in (*.txt) do find "abc" %%i
REM 对当前目录里所有的 txt 文件执行 find 命令
```

**/r —— 递归目录**

```bat
for /r . %%i in (*.txt) do find "abc" %%i
REM 在当前目录和子目录里所有的 .txt 文件中搜索包含 abc 字符串的行

for /r . %%i in (.) do echo %%~pni
REM 显示当前目录名和所有子目录名，包括路径，不包括盘符

for /r d:mp3 %%i in (*.mp3) do echo %%i>>d:mp3.txt
REM 把 d:mp3 及其子目录里的 mp3 文件的文件名都存到 d:mp3.txt 里去
```

**/l —— 数字序列**

```bat
for /l %%i in (2,1,8) do echo %%i
REM 生成 2345678 的一串数字，2 是数字序列的开头，8 是结尾，1 表示每次加 1
```

语法是 `for /l %%i in (起始,步长,结束)`，步长可以为负。

**/f —— 解析文本、命令输出、字符串**

```bat
for /f %%i in ('set') do echo %%i
REM 对 set 命令的输出结果循环调用，每行一个

for /f "eol=P" %%i in ('set') do echo %%i
REM 取 set 命令的输出结果，忽略以 P 开头的那几行

for /f %%i in (d:mp3.txt) do echo %%i
REM 显示 d:mp3.txt 里的每个文件名，每行一个，不支持带空格的名称

for /f "delims=" %%i in (d:mp3.txt) do echo %%i
REM 显示 d:mp3.txt 里的每个文件名，每行一个，支持带空格的名称
```

`/f` 默认会**丢弃空行**、**跳过以 `;` 开头的行**，并按分隔符切分。`delims=`（等号后为空）表示「不做切分，整行作为第一个 token」，这是处理带空格路径的关键技巧。

```bat
for /f "skip=5 tokens=4" %%a in ('dir') do echo %%a
REM 对 dir 命令的结果，跳过前面 5 行，余下的每行取第 4 列
REM 每列之间的分隔符为默认的"空格"
REM 可以注意到 dir 命令输出的前 5 行是没有文件名的

for /f "tokens=1,2,3 delims=- " %%a in ('date /t') do (
    echo %%a
    echo %%b
    echo %%c
)
REM 对 date /t 的输出结果，每行取 1、2、3 列
REM 第一列对应指定的 %%a，后面的 %%b 和 %%c 是派生出来的，对应其它列
REM 分隔符指定为 - 和"空格"，注意 delims=- 后面有个"空格"
REM 其中 tokens=1,2,3 若用 tokens=1-3 替换，效果是一样的

for /f "tokens=2* delims=- " %%a in ('date /t') do echo %%b
REM 取第 2 列给 %%a，其后的列都给 %%b
```

`tokens` 支持 `1,2,3` 或 `1-3` 两种写法；`2*` 表示第 2 列给第一个变量，**第 2 列之后的所有内容**给下一个变量。`skip` 跳过前 N 行，`eol=X` 把以 X 开头的行当注释忽略，`usebackq` 用来处理带引号的文件名或命令。

## 六、变量：set、参数与延迟展开

### 6.1 set —— 变量的设置与字符串处理

引用变量可在变量名前后加 `%`，即 `%变量名%`。

```bat
set                     # 显示目前所有可用的变量，包括系统变量和自定义的变量
echo %SystemDrive%      # 显示系统盘盘符。系统变量可以直接引用
set p                   # 显示所有以 p 开头的变量，要是一个也没有就设 errorlevel=1
set p=aa1bb1aa2bb2      # 设置变量 p，并赋值为 = 后面的字符串，即 aa1bb1aa2bb2
echo %p%                # 显示变量 p 代表的字符串，即 aa1bb1aa2bb2
```

**子串截取与替换（重点）**

```bat
echo %p:~6%             # 显示变量 p 中第 6 个字符以后的所有字符，即 aa2bb2
echo %p:~6,3%           # 显示第 6 个字符以后的 3 个字符，即 aa2
echo %p:~0,3%           # 显示前 3 个字符，即 aa1
echo %p:~-2%            # 显示最后面的 2 个字符，即 b2
echo %p:~0,-2%          # 显示除了最后 2 个字符以外的其它字符，即 aa1bb1aa2b
echo %p:aa=c%           # 用 c 替换变量 p 中所有的 aa，即显示 c1bb1c2bb2
echo %p:aa=%            # 将变量 p 中的所有 aa 字符串置换为空，即显示 1bb12bb2
echo %p:*bb=c%          # 第一个 bb 及其之前的所有字符被替换为 c，即显示 c1aa2bb2
set p=%p:*bb=c%         # 设置变量 p，赋值为 %p:*bb=c% ，即 c1aa2bb2
```

语法归纳：

- `%var:~offset,length%`：从 offset（0 起）取 length 个字符。offset 为负表示从末尾倒数，length 为负表示「去掉末尾若干字符」。
- `%var:old=new%`：把全部 old 替换为 new，new 为空即删除。
- `%var:*sub=new%`：匹配**从开头到第一个 sub** 的所有内容并替换为 new。

**数值运算 /a**

```bat
set /a p=39             # 设置 p 为数值型变量，值为 39
set /a p=39/10          # 支持运算符，有小数时用去尾法，39/10=3.9，去尾得 3，p=3
set /a p=p/10           # 用 /a 参数时，在 = 后面的变量可以不加 % 直接引用
set /a p="1&0"          # "与"运算，要加引号。其它支持的运算符参见 set/?
```

`/a` 支持 `+ - * / %`（取余）、`& | ^`（位运算）、`<< >>`、`=` 复合赋值、`+= -=` 等，还支持逗号表达式。注意 `/a` 是**整数运算**，除法直接截断，没有浮点数。

**取消变量与交互输入**

```bat
set p=                  # 取消 p 变量
set /p p=请输入
REM 屏幕上显示"请输入"，并会将输入的字符串赋值给变量 p
REM 注意这条可以用来取代 choice 命令
```

`set p=`（等号后为空）是删除变量。`set /p` 是「从用户输入读取」，提示语就是等号后面的部分。

### 6.2 命令行参数 %0 ~ %9、%*

```bat
%0   # 批处理文件本身
%1   # 第一个参数
%9   # 第九个参数
%*   # 从第一个参数开始的所有参数
```

超过 9 个参数时，可以用 `shift` 逐个前移（`%1` 变 `%0`，以此类推）来访问。

**参数修饰符（增强的 %n 替换）**

| 写法 | 含义 |
| --- | --- |
| `%~1` | 删除引号（"），扩充 %1 |
| `%~f1` | 将 %1 扩充到一个完全合格的路径名 |
| `%~d1` | 仅将 %1 扩充到一个驱动器号 |
| `%~p1` | 仅将 %1 扩充到一个路径 |
| `%~n1` | 仅将 %1 扩充到一个文件名 |
| `%~x1` | 仅将 %1 扩充到一个文件扩展名 |
| `%~s1` | 扩充的路径指含有短名 |
| `%~a1` | 将 %1 扩充到文件属性 |
| `%~t1` | 将 %1 扩充到文件的日期/时间 |
| `%~z1` | 将 %1 扩充到文件的大小 |
| `%~$PATH:1` | 查找列在 PATH 环境变量的目录，并将 %1 扩充到找到的第一个完全合格的名称；如果环境变量名未被定义，或者没有找到文件，此组合键会扩充到空字符串 |

可以组合修定符来取得多重结果：

| 写法 | 含义 |
| --- | --- |
| `%~dp1` | 只将 %1 扩展到驱动器号和路径 |
| `%~nx1` | 只将 %1 扩展到文件名和扩展名 |
| `%~dp$PATH:1` | 在列在 PATH 环境变量中的目录里查找 %1，并扩展到找到的第一个文件的驱动器号和路径 |
| `%~ftza1` | 将 %1 扩展到类似 DIR 的输出行 |

可以参照 `call/?` 或 `for/?` 看出每个参数的含意。

`%~dp0` 是脚本里最常用的一个：取「当前脚本所在目录（含结尾反斜杠）」。写 `cd /d "%~dp0"` 就能保证脚本无论从哪个目录被调用，都在脚本所在目录里工作。

**在脚本里输出百分号**

```bat
echo load "%%1" "%%2">c:test.txt
REM 生成的文件内容为 load "%1" "%2"
REM 批处理文件里，用这个格式把命令行参数输出到文件
```

因为 `%%` 在批处理里会被转义成一个字面 `%`。

### 6.3 动态变量

这几个动态变量**运行 `set` 看不到**，但可以直接引用：

```bat
%CD%                   # 代表当前目录的字符串
%DATE%                 # 当前日期
%TIME%                 # 当前时间
%RANDOM%               # 随机整数，介于 0~32767
%ERRORLEVEL%           # 当前 ERRORLEVEL 值
%CMDEXTVERSION%        # 当前命令处理器扩展名版本号
%CMDCMDLINE%           # 调用命令处理器的原始命令行
```

可以用 `echo` 命令查看每个变量值，如 `echo %time%`。注意 `%time%` 精确到**厘秒（百分之一秒）**而非毫秒，在批处理需要延时处理时可以用到（经典写法是循环比较 `%time%` 前后差值）。

`%RANDOM%` 每次引用都会重新求值，所以要「取一次保存下来」才能重复使用同一个值：`set r=%RANDOM%`。

### 6.4 setlocal / endlocal 与延迟环境变量扩充

```bat
SETLOCAL ENABLEEXTENSIONS             # 启用"命令扩展名"
SETLOCAL DISABLEEXTENSIONS            # 停用"命令扩展名"
SETLOCAL ENABLEDELAYEDEXPANSION       # 启用"延缓环境变量扩充"
SETLOCAL DISABLEDELAYEDEXPANSION      # 停用"延缓环境变量扩充"
ENDLOCAL                              # 恢复到使用 SETLOCAL 语句以前的状态
```

- 「命令扩展名」默认为启用；
- 「延缓环境变量扩充」默认为停用；
- 批处理结束系统会自动恢复默认值。

可以修改注册表以禁用「命令扩展名」，详见 `cmd /?`。所以用到「命令扩展名」的程序，建议在开头和结尾加上 `SETLOCAL ENABLEEXTENSIONS` 和 `ENDLOCAL` 语句，以确保程序能在其它系统上正确运行。「延缓环境变量扩充」主要用于 `if` 和 `for` 的复合语句，在 `set` 的说明里有其实用例程。

### 6.5 变量在复合语句里的一次性替换（高频坑）

注意变量在 `if` 和 `for` 的复合语句里是**一次性全部替换**的：

```bat
@echo off
set p=aaa
if %p%==aaa (
    echo %p%
    set p=bbb
    echo %p%
)
```

结果将显示：

```text
aaa
aaa
```

因为在读取 `if` 语句时（也就是**整块解析阶段**）已经把所有 `%p%` 替换为 `aaa`。这里的「替换」，在 `/?` 帮助里就是指「扩充」、「环境变量扩充」。

可以启用「延缓环境变量扩充」，用 `!` 来引用变量，即 `!变量名!`：

```bat
@echo off
SETLOCAL ENABLEDELAYEDEXPANSION
set p=aaa
if %p%==aaa (
    echo %p%
    set p=bbb
    echo !p!
)
ENDLOCAL
```

结果将显示：

```text
aaa
bbb
```

理解要点：`%var%` 在**解析整条语句/整块之前**展开；`!var!` 在**真正执行到该语句时**展开。所以只要在循环体里修改了变量，就必须用 `!var!` 才能读到新值。

## 七、命令连接符、管道与重定向

### 7.1 & —— 无条件顺序执行

```bat
c: & cd & md mp3
```

顺序执行多条命令，而**不管命令是否执行成功**。

### 7.2 && —— 成功才继续

```bat
find "ok" c:test.txt && echo 成功
```

顺序执行多条命令，当碰到执行出错的命令后将不执行后面的命令。如果找到了 "ok" 字样，就显示「成功」，找不到就不显示。

### 7.3 || —— 失败才继续

```bat
find "ok" c:test.txt || echo 不成功
```

顺序执行多条命令，当碰到执行正确的命令后将不执行后面的命令。如果找不到 "ok" 字样，就显示「不成功」，找到了就不显示。

> 这三个连接符的判断依据是 `errorlevel` 是否为 0，因此配合 `if errorlevel` 逻辑要一致。

### 7.4 | —— 管道

```bat
dir *.* /s/a | find /c ".exe"
```

管道命令表示先执行 `dir` 命令，对其输出的结果执行后面的 `find` 命令。该命令行结果：输出当前文件夹及所有子文件夹里的 `.exe` 文件的个数。

```bat
type c:test.txt | more
```

这个和 `more c:test.txt` 的效果是一样的。

注意：管道两侧各自是一个独立的 `cmd.exe` 子进程，所以管道里设置的变量**不会**传回父进程。

### 7.5 > 与 >> —— 输出重定向

```bat
>   # 清除文件中原有的内容后再写入
>>  # 追加内容到文件末尾，而不会清除原有的内容
```

主要将本来显示在屏幕上的内容输出到指定文件中；指定文件如果不存在，则自动生成该文件。

```bat
type c:test.txt >prn
REM 屏幕上不显示文件内容，转向输出到打印机

echo hello world>con
REM 在屏幕上显示 hello world，实际上所有输出都是默认 >con 的

copy c:test.txt f: >nul
REM 拷贝文件，并且不显示"文件复制成功"的提示信息，但如果 f 盘不存在，还是会显示出错信息

copy c:test.txt f: >nul 2>nul
REM 不显示"文件复制成功"的提示信息，并且 f 盘不存在的话，也不显示错误提示信息
```

三个句柄要分清：`1` 标准输出（stdout）、`2` 标准错误（stderr）、`0` 标准输入（stdin）。常用组合：

- `>nul` 丢弃正常输出；
- `2>nul` 丢弃错误输出；
- `>nul 2>&1` 或 `2>&1 >nul` 全部丢弃（顺序有讲究，`2>&1` 要写在前面才能让错误也指向 nul）；
- `>log.txt 2>&1` 把正常和错误都写进同一个日志。

**转义符 ^**

```bat
echo ^^W ^> ^W>c:test.txt
REM 生成的文件内容为 ^W > W
```

`^` 和 `>` 是控制命令（转义符与重定向符），要把它们输出到文件，必须在前面加个 `^` 符号。同理 `&`、`|`、`<`、`%`（在批处理里用 `%%`）都需要转义。

### 7.6 < —— 输入重定向

从文件中获得输入信息，而不是从屏幕上。一般用于 `date`、`time`、`label` 等需要等待输入的命令：

```bat
@echo off
echo 2005-05-01>temp.txt
date <temp.txt
del temp.txt
```

这样就可以不等待输入直接修改当前日期。

> 提醒：这类「自动改系统时间」的写法在现代系统上既需要管理员权限，又可能因为区域日期格式不同而失败，仅作为输入重定向的语法示例。

## 八、查找、筛选与分页

### 8.1 find（外部命令）

```bat
find "abc" c:test.txt
REM 在 c:test.txt 文件里查找含 abc 字符串的行
REM 如果找不到，将设 errorlevel 返回码为 1

find /i "abc" c:test.txt
REM 查找含 abc 的行，忽略大小写

find /c "abc" c:test.txt
REM 显示含 abc 的行的行数
```

要点：`find` 的搜索串**必须加引号**；默认区分大小写，`/i` 忽略大小写；`/c` 只统计行数；`/n` 显示行号；`/v` 显示**不**包含的行。`find` 是纯文本查找，不支持正则，需要正则请用 `findstr`（支持 `/r`、`/c:`、`/s` 等）。

### 8.2 more（外部命令）

```bat
more c:test.txt     # 逐屏显示 c:test.txt 的文件内容
```

`more` 逐屏显示，按空格翻页。也可以接收管道输入：`dir | more`。`more +5 file` 表示从第 5 行开始显示。

## 九、程序调用：start 与 call

### 9.1 start

批处理中调用外部程序的命令，否则等外部程序完成后才继续执行剩下的指令。

`start` 会**异步**启动新进程，脚本立刻继续往下走。常用参数：

- `start "" notepad.exe`：注意第一个带引号的参数会被当作**窗口标题**，所以路径带空格时必须补一个空标题 `""`，这是最常见的坑；
- `/wait`：等程序结束才返回（这与 `start` 默认行为相反，需要异步又需要等待时很有用）；
- `/b`：不新开窗口，在当前控制台运行；
- `/max`、`/min`：最大化 / 最小化启动；
- `/d 路径`：指定工作目录。

### 9.2 call

批处理中调用另外一个批处理的命令，否则剩下的批处理指令将不会被执行。

如果不写 `call` 直接写另一个 `.bat` 的名字，控制权会**转移**过去，当前脚本剩下的部分根本不会执行。加上 `call` 后，子批处理执行完会返回继续往下走。

有时有的应用程序用 `start` 调用出错的，也可以用 `call` 调用。此外 `call` 还能用来**模拟函数**：`call :label 参数`，配合 `goto :eof` 返回。

## 十、交互选择：choice

```bat
choice /N /C y /T 5 /D y>nul
REM 延时 5 秒
```

选择命令：让用户输入一个字符，从而选择运行不同的命令，返回码 `errorlevel` 为 1、2、3、4……（按 `/C` 里字符的顺序）。

版本沿革：

- win98 里是 `choice.com`；
- win2000 pro 里没有，可以从 win98 里拷过来；
- win2003 里是 `choice.exe`；
- Vista 及以后的 Windows 中 `choice.exe` 已内置。

参数说明：`/C` 指定可选字符（默认 `YN`）、`/N` 不显示提示里的选项列表、`/T` 等待秒数、`/D` 超时后默认选哪个、`/M` 自定义提示文本、`/S` 区分大小写。

没有 `choice` 的环境可以用 `set /p` + `if` 手工实现选择，或用 `ping -n 6 127.0.0.1 >nul` 做延时（缺点是依赖网络栈行为，不够精准）。

## 十一、文件关联：assoc 与 ftype

```bat
assoc  # 设置'文件扩展名'关联，关联到'文件类型'
ftype  # 设置'文件类型'关联，关联到'执行程序和参数'
```

当你双击一个 `.txt` 文件时，Windows 并不是根据 `.txt` 直接判断用 `notepad.exe` 打开，而是先判断 `.txt` 属于 `txtfile` 「文件类型」，再调用 `txtfile` 关联的命令行 `txtfile=%SystemRoot%\system32\NOTEPAD.EXE %1`。可以在「文件夹选项」→「文件类型」里修改这 2 种关联（新版 Windows 中该界面已被「设置 → 应用 → 默认应用」取代，具体位置以版本为准）。

```bat
assoc            # 显示所有'文件扩展名'关联
assoc .txt       # 显示 .txt 代表的'文件类型'，结果显示 .txt=txtfile
assoc .doc       # 显示 .doc 代表的'文件类型'，结果显示 .doc=Word.Document.8
assoc .exe       # 显示 .exe 代表的'文件类型'，结果显示 .exe=exefile

ftype            # 显示所有'文件类型'关联
ftype exefile    # 显示 exefile 类型关联的命令行，结果显示 exefile="%1" %*

assoc .txt=Word.Document.8
REM 设置 .txt 为 word 类型的文档，可以看到 .txt 文件的图标都变了

assoc .txt=txtfile
REM 恢复 .txt 的正确关联

ftype exefile="%1" %*
REM 恢复 exefile 的正确关联
```

如果该关联已经被破坏，可以运行 `command.com`，再输入这条命令。

> **高危提醒**：`assoc .exe=exefile` 和 `ftype exefile="%1" %*` 是系统能正常运行的关键关联。改错它们会导致所有程序无法双击启动。修改前务必先 `assoc .exe` 和 `ftype exefile` 记录原值。修复方式可以是用管理员 CMD 手工改回，或者从另一台同版本系统导入注册表项。

## 十二、典型综合示例

### 12.1 批量重命名当前目录下的文件

```bat
@echo off
setlocal enabledelayedexpansion
set n=0
for %%f in (*.jpg) do (
    set /a n+=1
    set "name=000!n!"
    ren "%%f" "!name:~-3!_%%f"
)
echo 共处理 %n% 个文件
endlocal
```

说明：`enabledelayedexpansion` 是必须的，因为循环体里 `n` 在变；`set /a n+=1` 做计数；`!name:~-3!` 取编号后 3 位补零；`ren` 的目标名不能带路径。

### 12.2 带参数、日志和错误处理的备份脚本

```bat
@echo off
setlocal
REM %~dp0 = 脚本所在目录，%~1 = 源目录，%~2 = 目标目录
set "src=%~1"
set "dst=%~2"
if "%src%"=="" (
    echo 用法: %~nx0 源目录 目标目录
    exit /b 1
)
if not exist "%src%" (
    echo [错误] 源目录不存在: %src%
    exit /b 2
)
echo 开始备份 %src% -> %dst%
xcopy "%src%" "%dst%" /s/e/i/y >>backup.log 2>&1
if errorlevel 1 (
    echo [失败] xcopy 返回码 %errorlevel%，详见 backup.log
    exit /b %errorlevel%
)
echo [成功] 备份完成
endlocal
```

要点：路径全部加引号防止空格；`>>backup.log 2>&1` 收集全部输出；`exit /b N` 带返回码退出，便于被上层脚本判断。

### 12.3 统计并输出目录里的文件清单

```bat
@echo off
if exist list.txt del list.txt
for /r "%~dp0" %%i in (*) do echo %%i>>list.txt
echo 已生成 list.txt
```

`for /r` 递归当前脚本目录，`%%i` 是完整路径。

## 十三、常见问题与注意事项

1. **中文乱码**：脚本保存为 UTF-8 会乱码。用 ANSI/GBK 保存；或在新系统上先 `chcp 65001` 再执行（但会改变部分字符显示，不推荐混用）。
2. **路径含空格**：`"C:\Program Files\..."` 一律加双引号。`start` 还要额外补一个空标题参数。
3. **变量在循环里不更新**：99% 是延迟展开问题，加 `setlocal enabledelayedexpansion` 并把 `%var%` 改成 `!var!`。
4. **`if` 字符串比较报语法错误**：因为变量为空导致引号配对失效，务必写成 `if "%var%"=="x"`。
5. **`else` 位置错误**：`) else (` 必须在同一行，且 `else` 前要有空格。
6. **`goto` 找不到标签**：检查标签名是否拼写一致（标签名对大小写不敏感），以及换行是否为 CRLF。
7. **`for` 变量写成 `%i`**：在 `.bat` 文件里必须写 `%%i`，`%i` 会被当成普通环境变量而失效。
8. **`del` / `rd` 误删**：`del /q /f /s` 威力极大，脚本里请先 `echo` 目标确认，或先在测试目录跑一遍。
9. **特殊字符转义**：`& | < > ^ ( ) %` 在 `echo` 输出时需要 `^` 转义或 `%%` 双写。
10. **脚本闪退**：末尾加 `pause`；或在发生错误时 `pause` 而不是直接退出。
11. **权限不足**：涉及系统目录、注册表、服务、时间的命令需要以管理员身份运行（右键 → 以管理员身份运行）。
12. **64 位与 32 位差异**：32 位 CMD 访问 `C:\Windows\System32` 会被重定向到 `SysWOW64`，需要用 `%SystemRoot%\Sysnative` 绕过（仅 32 位进程访问时有效）。具体行为以具体版本为准。

## 十四、小结

批处理的核心知识可以归纳成四条主线：

1. **命令本身**：`dir/cd/md/rd/del/ren/type/copy/xcopy/tree/pushd/popd/subst` 负责文件与目录操作；
2. **流程控制**：`if` 判断、`for` 循环（`/r` `/l` `/f` 三种模式最常用）、`goto`/标签做跳转与错误处理；
3. **变量体系**：`set`（含 `~` 截取、`:` 替换、`/a` 运算、`/p` 输入）、参数 `%0~%9` 与修饰符 `%~dp0`、动态变量 `%CD% %TIME% %RANDOM% %ERRORLEVEL%`，以及延迟展开 `!var!`；
4. **输入输出**：`&` `&&` `||` `|` 连接与管道，`> >> <` 重定向，`nul`/`con`/`prn` 设备名，以及 `1/2` 句柄。

再加上 `call`/`start` 的程序调用、`choice` 的交互、`assoc`/`ftype` 的文件关联，就足以覆盖绝大多数日常自动化需求。写复杂脚本时最重要的一条经验是：**先想清楚变量展开时机（`%` 还是 `!`），再考虑路径和空格**，这两类问题占了批处理 bug 的大半。

更复杂的任务（正则、对象、异常、JSON/XML 处理）建议直接转向 PowerShell，批处理只做它擅长的「胶水」工作。

## 相关笔记

- [win10设置共享文件夹](win10%E8%AE%BE%E7%BD%AE%E5%85%B1%E4%BA%AB%E6%96%87%E4%BB%B6%E5%A4%B9.md)
- [windows-hotkey(热键)](windows-hotkey%28%E7%83%AD%E9%94%AE%29.md)
- [修改文件名bat](%E4%BF%AE%E6%94%B9%E6%96%87%E4%BB%B6%E5%90%8Dbat.md)
- [合并文件bat](%E5%90%88%E5%B9%B6%E6%96%87%E4%BB%B6bat.md)
