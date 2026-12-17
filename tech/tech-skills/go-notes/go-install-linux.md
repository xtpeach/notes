---
title: Go语言环境安装&搭建（Linux）
notebook: 专业技能
section: GO
source: OneNote 本地全文索引导出
---

# Go语言环境安装&搭建（Linux）

> **一句话**：Linux 上装 Go 就是「解压一个 tar 包 + 配两个环境变量」，真正的难点不在安装，而在分清 GOROOT（官方家当）、GOPATH（缓存与工具）、PATH（把 go 送到指尖）这三者。

## 一、背景与概述

Go（又称 Golang）是 Google 设计的静态编译型语言，语法简洁、原生支持并发（goroutine/channel）、编译产物是单个静态二进制文件，特别适合后端服务、命令行工具与云原生基础设施（Docker、Kubernetes 本身就是 Go 写的）。在 Linux 服务器上搭建 Go 开发/运行环境是最常见的部署场景之一，也是学习这门语言的第一步。

本笔记保留原文以 Go 1.11.2 为例的完整安装过程，并补充关键概念（GOROOT/GOPATH/PATH）、其他安装方式对比、Go Modules 时代的常用配置与验证方法。注意 Go 1.11.2 是 2018 年的版本，官方 tar 包安装流程与目录结构在新版本中不变，版本号按需替换即可；具体行为以所用版本为准。

原文下载链接：

`https://golang.org/dl/`（Go 官方下载页，国内可访问镜像 `https://golang.google.cn/dl/`）

## 二、安装方式对比（先选路线再动手）

Linux 上安装 Go 常见三条路线，各有适用场景：

1. **官方 tar 包（原文采用）**：从官网下载 `linux-amd64.tar.gz` 解压即用。优点是版本任选、目录统一、升级就是换个目录；适合服务器与需要特定版本的场合。
2. **发行版包管理器**：Debian/Ubuntu 用 `apt install golang-go`，CentOS/RHEL 用 `yum install golang` 或 `dnf install golang`。优点是一条命令；缺点是仓库里的版本往往落后于官方，且路径由发行版接管。
3. **源码编译**：从下载页拿 Source 源码包，先要有一个可用的旧版 Go 引导编译。仅特殊需求（定制、交叉研究）才用，日常不建议。

个人与服务器场景推荐路线 1，即原文流程；下面逐步展开。

```mermaid
flowchart TD
    A[要在 Linux 上装 Go] --> B{需要指定/最新版本?}
    B -->|是，服务器/开发机首选| C[路线1 官方 tar 包]
    B -->|否，只要能跑| D[路线2 发行版包管理器]
    B -->|要改工具链源码| E[路线3 源码编译]
    C --> C1[版本任选，目录统一]
    C1 --> C2[升级 = 删旧目录 + 解压新目录]
    D --> D1[apt / yum / dnf 一条命令]
    D1 --> D2[版本落后，路径被发行版接管]
    E --> E1[需要先有一个可用旧版 Go 引导]
    E1 --> E2[耗时最长，日常不建议]
    C2 --> F[go version / go env / which go 验证]
    D2 --> F
```

图解说明：

- 三条路线不是互斥的，机器上可以并存，**谁生效取决于 `PATH` 里的先后顺序**，所以验证必须用 `which go`。
- 路线 1 的最大好处是「目录即版本」：`/usr/local/go` 换掉就是升级，环境变量一行都不用改。
- 路线 2 的隐患是发行版仓库里的 Go 往往落后好几个版本，而 `go.mod` 里的 `go 1.xx` 指令可能要求更高版本。
- 路线 3 只有在要改工具链本身（定制编译器、研究实现）时才值得，它还需要一个可用的旧 Go 做引导。


## 三、安装步骤（原文流程，逐条注释）

### 1. 选择并下载安装包

先明确机器架构（`uname -m` 输出 x86_64 选 amd64，aarch64 选 arm64），再下载对应的 linux 压缩包：

```bash
# 原文命令：下载 go1.11.2 的 linux-amd64 版本
wget https://dl.google.com/go/go1.11.2.linux-amd64.tar.gz
```

说明：官方压缩包命名规律为 `go<版本>.<系统>-<架构>.tar.gz`，例如新版替换为 `go1.22.x.linux-amd64.tar.gz` 即可。如果 wget 直连官方 CDN 较慢，可改用国内镜像地址下载相同文件，或本地下载后通过 scp 上传到服务器。

### 2. 解压

原文分两步：先用 gzip 解压 `.gz`，再用 tar 解开 `.tar`：

```bash
gzip -d go1.11.2.linux-amd64.tar.gz   # 得到 go1.11.2.linux-amd64.tar
tar -xvf go1.11.2.linux-amd64.tar     # 解出 go/ 目录
```

说明：这两条等价于一条 `tar -xzvf go1.11.2.linux-amd64.tar.gz`（tar 的 `z` 选项会自动调用 gzip）；配合 `-C` 可直接指定目标目录，这也是官方文档推荐的方式：

```bash
# 官方推荐写法：解压到 /usr/local，得到 /usr/local/go
tar -C /usr/local -xzvf go1.11.2.linux-amd64.tar.gz
```

解压后的 `go` 目录就是 Go 的发行目录，内含 `bin`（`go`、`gofmt` 等可执行文件）、`src`（标准库源码）、`doc`、`misc` 等子目录。

### 3. 配置环境变量

编辑全局环境变量文件：

```bash
vim /etc/profile
```

在文件末尾追加（原文内容，按实际安装路径调整）：

```bash
export GOROOT=/usr/local/go     # 原文写作 /usr/go（你的安装路径），指向 Go 的安装目录
export PATH=$PATH:$GOROOT/bin    # 把 go 可执行文件加入 PATH
```

使配置生效：

```bash
source /etc/profile
```

### 4. 验证安装

```bash
go version
# 输出类似：go version go1.11.2 linux/amd64
go env          # 查看 GOROOT、GOPATH、GOPROXY 等全部环境变量
which go        # 确认生效的是哪个 go（防止多版本冲突）
```

能打印出版本号即安装成功；`go env` 的输出可用于核对 GOROOT 是否指向预期目录。

```mermaid
flowchart LR
    A[uname -m 确认架构] --> B{架构?}
    B -->|x86_64| B1[下载 linux-amd64.tar.gz]
    B -->|aarch64| B2[下载 linux-arm64.tar.gz]
    B1 --> C[解压到 /usr/local<br/>得到 /usr/local/go]
    B2 --> C
    C --> D["/etc/profile 追加<br/>GOROOT=/usr/local/go<br/>PATH=$PATH:$GOROOT/bin"]
    D --> E[source /etc/profile]
    E --> F[go version 打印版本号]
    F --> G{成功?}
    G -->|是| H[go env / which go 核对]
    G -->|command not found| I[echo $PATH 检查<br/>是否含 $GOROOT/bin 实际路径]
    I --> D
```

图解说明：

- 整条链路只有两个「必须做对」的决策点：**架构选对**（选错直接无法执行二进制）和 **PATH 配对**（配错就是 `go: command not found`）。
- `source /etc/profile` 只是让当前 shell 立刻生效；其他已登录的会话和新开的终端要重新登录才会读到。
- 验证三连的分工：`go version` 看版本、`which go` 看是哪个二进制在生效、`go env` 看 GOROOT/GOPATH/GOPROXY 等实际取值。
- 出问题时回到 D 步骤而不是重装：绝大多数「装完不能用」都是环境变量没生效或写错路径。


## 四、关键环境变量解读

- **GOROOT**：Go 安装目录，标准库与 go 工具链都在里面。一般只需在 `PATH` 里加 `$GOROOT/bin`，其他场景较少直接用到；不要把项目代码放进来。
- **GOPATH**：工作区目录。早期（Go 1.11 之前）所有项目代码必须放在 `$GOPATH/src` 下，第三方包也下载到 GOPATH。Go 1.11 引入 **Go Modules** 后，项目可以在任意目录开发，GOPATH 退居幕后：默认作为模块缓存（`$GOPATH/pkg/mod`）与工具目录（`$GOPATH/bin`，存放 `go install` 安装的工具）。GOPATH 默认值为 `~/go`，一般无需改动。
- **PATH**：系统可执行文件搜索路径。把 `$GOROOT/bin`（以及常用 `$GOPATH/bin`）追加进去后，任何位置都能直接敲 `go` 命令与 go 安装的工具。
- **GO111MODULE**：是否启用 Modules 的开关（on/off/auto），Go 1.16 起 auto 行为已默认按 Modules 处理，1.21 前后旧开关逐步淡出，新版本一般不用再设置。
- **GOPROXY**：模块下载代理；`direct` 表示不在代理里的模块直连源仓库。多值用逗号分隔，按顺序尝试。
- **GOPRIVATE**：私有仓库路径匹配模式，命中后不走代理、不校验公开 sums，公司内网模块常用。

Go Modules 时代的补充配置（可选但常用）：

```bash
# 开启 Go Modules（旧版本需要手动设置；新版本默认开启）
export GO111MODULE=on
# 配置国内模块代理，加速依赖下载
export GOPROXY=https://goproxy.cn,direct
# 公司私有仓库不走代理（示例，按实际仓库域名修改）
export GOPRIVATE=git.mycompany.com
```

写入 `/etc/profile` 后同样 `source /etc/profile` 生效。注意 `/etc/profile` 对所有用户生效；若只想对当前用户生效，写 `~/.bashrc` 或 `~/.profile` 即可，两者不要重复配置，避免 PATH 重复叠加。也可以不改环境文件，用 `go env -w GOPROXY=https://goproxy.cn,direct` 持久写入 go 自身的配置（存于用户目录，优先级高于环境变量，排查问题时两者都要看）。

## 五、常用 go 命令速查（搭建完即用）

| 命令 | 作用 |
|---|---|
| `go version` | 查看版本 |
| `go env` / `go env -w` | 查看 / 持久设置 Go 环境变量 |
| `go mod init 模块名` | 初始化模块，生成 go.mod |
| `go mod tidy` | 按 import 自动增删依赖 |
| `go run main.go` | 编译并立即运行 |
| `go build` / `go build -o app` | 编译出可执行文件（`-o` 指定名字） |
| `go install` | 编译并安装到 `$GOPATH/bin` |
| `go test ./...` | 运行当前模块全部测试 |
| `go get 仓库路径` | 添加/升级依赖 |
| `go fmt ./...` | 按 Go 官方风格格式化代码 |
| `go vet ./...` | 静态检查常见可疑写法 |

## 六、典型示例：装完后写第一个程序并测试

```bash
mkdir -p ~/hello && cd ~/hello   # 任意目录即可，Modules 时代不再要求在 GOPATH 下
go mod init hello                # 初始化模块，生成 go.mod
```

创建 `main.go`：

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Go on Linux")
}
```

编译并运行：

```bash
go run main.go    # 直接编译并运行，输出：Hello, Go on Linux
go build          # 生成可执行文件 hello，可拷贝到同架构无 Go 环境的机器直接运行
go build -o app && ./app   # 指定输出名并运行，输出同上
```

再体验一次带测试的开发流程——创建 `main_test.go`：

```go
package main

import "testing"

func TestGreet(t *testing.T) {
    if got := "Hello"; got != "Hello" {
        t.Errorf("got %q", got)
    }
}
```

执行 `go test ./...`，输出 `ok   hello  ...` 即测试通过。`go build` 产出的静态二进制不依赖任何运行时库，拷贝即用，这也是 Go 在服务器部署上“一个文件扔上去就能跑”的著名优势；交叉编译也很简单：`GOOS=linux GOARCH=amd64 go build`（在 macOS/Windows 上为 Linux 编译）。

## 七、Go Modules 的依赖机制（为什么 go.mod 值得花三分钟）

`go mod init` 生成的 `go.mod` 是模块的“户口本”，声明模块名与依赖清单；`go.sum` 则记录每个依赖的校验和，保证“你下载的依赖和别人（以及 CI）下载的完全一致”。一次典型的添加依赖过程：

```bash
# 方式一：代码里先 import，再让 go 自动补全依赖
go mod tidy
# 方式二：显式添加某个版本
go get github.com/gin-gonic/gin@v1.9.1
```

理解三个行为，日常依赖问题基本都能自查：

1. **最小版本选择（MVS）**：Go 会选用满足所有依赖要求的“最小”版本，而不是最新版本，因此不同项目升级依赖要各自显式 `go get`；
2. **模块缓存只读**：`$GOPATH/pkg/mod` 里的内容默认只读，避免构建结果被意外篡改；怀疑缓存损坏时用 `go clean -modcache` 清掉重来；
3. **replace 指令**：`go.mod` 里可以把某个依赖指向本地目录（开发调试 fork 版本时常用），提交前记得清理。

团队协作的最低要求：`go.mod` 与 `go.sum` 必须一起提交进版本库，任何人克隆后 `go build` 即可复现一致的依赖环境——这也是原文安装 Go 之后写第一行代码前值得养成的习惯。

## 八、目录布局速查（安装完心里有张图）

安装与首次使用后，磁盘上会形成两棵目录树，各自的角色要分清：

```text
/usr/local/go/                  ← GOROOT：Go 发行版本体（装的是“官方家当”）
├── bin/go, bin/gofmt           go 工具与格式化工具
├── src/                        标准库源码（fmt、net/http……）
└── pkg/                        预编译的标准库包

~/go/                           ← GOPATH（默认 $HOME/go）：用户工作区
├── pkg/mod/                    模块缓存：所有下载的第三方依赖（只读复用）
└── bin/                        go install 安装的可执行工具
```

容易犯的错：把项目建到 GOROOT 里（升级会被清掉）、把 GOPATH 当成“必须放代码的地方”（Modules 时代项目可以放任意目录）。记住口诀：**GOROOT 是官方的，别动；GOPATH 是缓存的，不用管；项目在哪都行**。

## 九、Linux 服务器的两件配套小事

**1. 让 gofmt 成为习惯**：Go 官方工具链自带格式化工具，团队代码风格零争论。装完环境后先跑一遍 `gofmt -l .`（列出未格式化的文件）与 `gofmt -w .`（直接改写），编辑器里也可以配置保存即格式化。这是 Go 社区少有的“没有争议”的规范，省下的口水仗远比安装成本值钱。

**2. 服务器上的安全更新意识**：官方 tar 包装的 Go 不会随系统更新自动升级，而 Go 工具链与标准库同样有安全修复。长期服役的服务器要定期关注官方版本公告、按第三节的“删除旧目录 + 解压新目录”方式升级；再用 `go version -m 二进制名` 可以查看某个已编译产物是用哪个版本的 Go 构建的，便于排查哪些产物需要重新编译。

## 十、常见问题与注意事项

1. **`go: command not found`**：多半是 `PATH` 没配对或没 `source /etc/profile`；用 `echo $PATH` 检查是否包含 `$GOROOT/bin` 的实际路径。
2. **版本冲突**：机器上若已有旧版 Go（或发行版包管理器装的 golang），新旧 `go` 在 PATH 里的先后顺序决定实际生效版本，用 `which go` 与 `go version` 核对；建议统一由官方压缩包管理，升级前先删旧的 `/usr/local/go` 再解压新版本。
3. **升级方式**：官方 tar 包升级 = 删除旧目录 + 解压新目录到同一位置，环境变量不变；用包管理器安装的则用包管理器升级。卸载即删除安装目录并从配置文件移除相关 export 行。
4. **架构选错**：在 aarch64（ARM）机器上下载 amd64 包会无法执行（报“无法执行二进制文件”之类错误），先 `uname -m` 确认架构再下载对应包。
5. **权限**：安装到 `/usr/local` 需要 root 权限；普通用户可解压到家目录（如 `~/go-toolchain`），再相应修改 `GOROOT` 的取值即可，功能完全一致。
6. **依赖下载慢/失败**：配置 `GOPROXY` 国内代理后重试；私有仓库记得配 `GOPRIVATE`，否则代理拉不到还会报认证错误。
7. **磁盘位置**：模块缓存在 `$GOPATH/pkg/mod`，长期使用体积可观，可用 `go clean -modcache` 清理。
8. **版本时效**：原文的 go1.11.2 与今天的版本差异很大（Modules 默认开启、泛型等都是后续版本引入），本文安装命令骨架通用，具体版本行为以所用版本的官方文档为准。

## 十A、从单机环境到团队协作的三条建议

环境装好只是起点，写给在 Linux 服务器上长期做 Go 开发的你三条：

1. **统一工具链版本**：团队所有成员与 CI 使用同一个 Go 版本（可以在仓库里放一个说明文件注明版本，或用 go.mod 的 `go 1.xx` 指令声明语言版本底线），避免“他机器上能编译”的隐性差异；
2. **善用官方 playground 与本地文档**：装好的工具链自带文档能力，`go doc fmt.Println` 可以直接在终端查标准库用法，无网环境也能查；配合 `go doc -all fmt` 可看整个包的说明，标准库就是最好的教材；
3. **定期清理与归档**：模块缓存、旧版本工具链、历史构建产物都会随时间膨胀；把“删除旧目录 + 解压新目录”的升级动作、`go clean -modcache` 的缓存清理写进运维手册，服务器磁盘才不会莫名其妙被吃满。建议把这套动作做成文档或脚本固定下来，新人接手也能照做。

这三条都不涉及额外安装，用的全是本篇装好的工具链，属于“装完顺手做对”的低成本习惯。

## 十一、小结

Linux 下安装 Go 的主线四步：`wget` 下载对应系统架构的 tar.gz → 解压到统一位置（如 `/usr/local/go`）→ 在 `/etc/profile` 里设置 `GOROOT` 并把 `$GOROOT/bin` 加入 `PATH` → `source` 后用 `go version` 验证。装完即得一套自包含的工具链：`gofmt` 统一风格、`go mod` 管理依赖（配合 `GOPROXY` 加速、`GOPRIVATE` 兼容私有仓库）、`go test` 跑测试、`go build` 产出免安装的静态二进制。

原文的 1.11.2 版本虽旧，但这条 tar 包安装路径至今通用，替换版本号即可复用；多版本共存、卸载升级、代理配置都在“目录 + 环境变量”这套体系内解决，思路清晰且零额外依赖。环境变量的心智模型一句话：GOROOT 是家（官方安装目录，别动）、GOPATH 是仓库（缓存与工具，不用管）、PATH 是路（把 go 送到你的指尖），三者各司其职，遇到问题用 `go env` 与 `which go` 两条命令即可定位。

## 相关笔记

- 无（本主题暂无其他笔记）
