---
title: Docker-Compose 安装
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker-Compose 安装

Docker-Compose 安装

官方网址： https://docs.docker.com/compose/install/

## 一、背景与是什么

### 1.1 Docker Compose 解决什么问题

单容器用一条 `docker run` 就能跑起来。但真实项目往往是「应用 + 数据库 + 缓存 + 消息队列」一起工作，用 `docker run` 就得：

- 手写多条长命令，参数一多就容易漏；
- 手工控制启动顺序（先起数据库，再起应用）；
- 手工管理网络互联与数据卷；
- 没法把配置纳入版本管理，也没法让同事一键复现。

**Docker Compose 是一个「用 YAML 文件定义并运行多容器应用」的工具**。你写一份 `compose.yaml`（旧名 `docker-compose.yml`），描述有哪些服务、用什么镜像、映射哪些端口、挂哪些卷、连哪个网络，然后：

```bash
docker compose up -d      # 一条命令创建网络、卷、容器并启动
docker compose down       # 一条命令全部停掉并清理
```

Compose 是**单机**工具（不是集群编排，跨主机编排是 Swarm / Kubernetes 的事），定位是「开发环境、测试环境、单机部署的标准化交付」。

### 1.2 v1 与 v2：必须先分清

安装前一定要知道你要装的是哪一代，因为**命令写法、文件名、安装方式都不同**：

| | Compose v1 | Compose v2 |
| --- | --- | --- |
| 命令 | `docker-compose`（带连字符） | `docker compose`（空格） |
| 实现 | Python，独立的可执行文件 | Go，作为 Docker CLI 的**插件** |
| 安装方式 | 单独下载二进制 / `pip install docker-compose` | 随 Docker Engine 安装，或装 `docker-compose-plugin` |
| 状态 | 已停止维护（最后版本为 1.29.x 系列），官方已不推荐 | 当前主流，持续更新 |
| 配置文件 | `docker-compose.yml` | `compose.yaml`（也兼容 `docker-compose.yml`） |

**结论：新装环境一律用 v2。** 原始笔记记录的是 v1 的手工安装方式（`1.25.0` + 下载独立二进制 + 建软链），本篇会完整保留并说明，同时给出 v2 的安装方式。

> 版本敏感提醒：Compose 的安装路径、插件目录、YAML 字段（尤其是 `version:` 字段是否还需要写）都在随版本变化，**一切以 `https://docs.docker.com/compose/install/` 与你本机 `docker compose version` 的输出为准**。

## 二、v2 的安装方式（推荐）

### 2.1 方式一：用包管理器安装插件（最省事）

如果你已经按官方文档装好了 Docker Engine（`docker-ce`），那么 Compose v2 插件通常也在同一个软件源里，直接装即可。

**Debian / Ubuntu 系：**

```bash
# 更新索引并安装插件
sudo apt-get update
sudo apt-get install -y docker-compose-plugin

# 验证
docker compose version
```

**CentOS / RHEL 系：**

```bash
sudo yum install -y docker-compose-plugin

# 验证
docker compose version
```

说明：

- 安装包名是 **`docker-compose-plugin`**（注意不是 `docker-compose`，后者在某些源里指向 v1）。
- 装完之后命令是 `docker compose`（中间是**空格**，不是连字符），这是 v2 作为 CLI 插件的典型特征。
- 如果 `apt`/`yum` 源里找不到，说明你的 Docker 源没配好，需要先按官方文档配置 Docker 的软件仓库。

### 2.2 方式二：手工下载 v2 二进制（离线/受限环境）

官方推荐的「手工安装」做法是把二进制放到 **CLI 插件目录**：

```bash
# 1) 下载（版本号与架构按实际替换；下面以 x86_64 为例）
sudo curl -L "https://github.com/docker/compose/releases/download/v2.29.0/docker-compose-linux-x86_64" \
  -o /usr/local/lib/docker/cli-plugins/docker-compose

# 2) 赋予可执行权限
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

# 3) 验证
docker compose version
```

几个关键点：

- **文件名**：v2 的发布包命名是 `docker-compose-<系统>-<架构>`，Linux x86_64 即 `docker-compose-linux-x86_64`。而 v1 的命名是 `docker-compose-$(uname -s)-$(uname -m)`（即 `docker-compose-Linux-x86_64`），两者大小写和前缀都不同，别混。
- **目录**：Docker CLI 会在一组固定目录里查找插件，常见的包括：
  - 系统级：`/usr/local/lib/docker/cli-plugins/`、`/usr/local/libexec/docker/cli-plugins/`、`/usr/lib/docker/cli-plugins/`、`/usr/libexec/docker/cli-plugins/`
  - 用户级：`~/.docker/cli-plugins/`
  **具体搜索路径与优先级随 Docker 版本变化，以具体版本为准**（可用 `docker info` 或官方文档核对）。
- 只想给当前用户用，可以装到用户级目录（不需要 sudo）：

```bash
mkdir -p ~/.docker/cli-plugins
curl -L "https://github.com/docker/compose/releases/download/v2.29.0/docker-compose-linux-x86_64" \
  -o ~/.docker/cli-plugins/docker-compose
chmod +x ~/.docker/cli-plugins/docker-compose
docker compose version
```

### 2.3 方式三：Docker Desktop

在 Windows / macOS 上，**Docker Desktop 已内置 Compose v2**，装好 Docker Desktop 就有 `docker compose`，无需单独安装。Linux 上如果装了 Docker Desktop 同样自带。

## 三、v1 的安装方式（原始笔记记录）

原始笔记用的是「下载独立二进制 + 赋权 + 建软链」的做法，属于 Compose v1：

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

chmod 777 docker-compse

ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

逐步解析与勘误：

### 3.1 下载

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.25.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

- `-L`：跟随重定向。GitHub Releases 的下载地址会 302 到 CDN，**不加 `-L` 会下到一个几行的 HTML 跳转页**，后续执行会报 `Syntax error` 之类莫名其妙的问题。
- `$(uname -s)`：系统名，Linux 上得到 `Linux`。
- `$(uname -m)`：架构，x86_64 上得到 `x86_64`；ARM64 上是 `aarch64`。
- `-o /usr/local/bin/docker-compose`：直接保存为目标文件名（它不是 tar 包，是**单个可执行文件**，v1 早期版本曾提供过 `docker-compose-Linux-x86_64` 单文件形式）。

> 注意：`uname -s` 在 Linux 上返回的 `Linux` 首字母大写，而 v2 的发布包名是小写 `linux`，这正是 v1/v2 包名容易搞混的地方之一。

### 3.2 赋权

```bash
chmod 777 docker-compse
```

原始笔记这里有**两处问题**：

1. **文件名拼错**：写的是 `docker-compse`，缺少字母 `o`，应为 `docker-compose`。执行会报 `chmod: cannot access 'docker-compse': No such file or directory`，等于这一步没生效。
2. **权限过大且路径不对**：`777` 让所有用户可读可写可执行，既不必要也不安全；而且是相对路径，**必须在 `/usr/local/bin` 目录下执行**才对。

正确写法（任选其一）：

```bash
# 推荐：只加可执行权限，用绝对路径
sudo chmod +x /usr/local/bin/docker-compose

# 或者更明确地给 755（属主可写，其他人只读可执行）
sudo chmod 755 /usr/local/bin/docker-compose
```

补充：下载下来的文件默认属主是 root（因为用了 `sudo`），用 `chmod +x` 即可；不需要 `chown`。

### 3.3 建软链

```bash
ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

作用：在 `/usr/bin` 下创建一个指向 `/usr/local/bin/docker-compose` 的符号链接，这样即使 `/usr/local/bin` 不在某些用户的 `PATH` 里（例如 root 用户的精简 PATH、cron 任务、某些 CI 脚本环境），也能直接执行 `docker-compose`。

要点：

- 命令需要 root 权限，**应加 `sudo`**（原笔记漏了）。
- 链接目标已存在时会报 `ln: failed to create symbolic link '/usr/bin/docker-compose': File exists`。先确认：`ls -l /usr/bin/docker-compose`，若是残留的旧文件用 `sudo rm /usr/bin/docker-compose` 再建。
- **现代 Linux 上 `/usr/local/bin` 通常已在 PATH 中**，软链不是必须的。是否需要取决于 `echo $PATH`。
- 用软链的另一个好处是升级时只需替换 `/usr/local/bin` 下的文件。

### 3.4 验证安装

```bash
# v1
docker-compose --version
# 预期输出类似：docker-compose version 1.25.0, build xxxxxxx

# v2
docker compose version
# 预期输出类似：Docker Compose version v2.29.0
```

> `docker-compose version`（不带 `-`）在 v2 里会报 `docker: 'compose' is not a docker command`，因为 v2 是子命令不是独立程序。

### 3.5 v1 的另一种装法：pip

如果你的环境不方便从 GitHub 下载，也可以用 Python 安装 v1：

```bash
# 需要 Python 3 与 pip
sudo pip3 install docker-compose

# 验证
docker-compose --version
```

注意：pip 装的 v1 依赖较老版本的 `docker` Python SDK 和 `requests`，在较新的 Python 3.10+/3.12+ 上常出现兼容问题（例如 `from collections import Mapping` 之类的报错）。**v1 已停止维护，不建议新装**；已有 v1 环境迁移到 v2 是更划算的选择。

## 四、验证与快速上手

### 4.1 写一个最小 compose 文件

```yaml
# compose.yaml
services:
  web:
    image: nginx:1.25
    ports:
      - "8080:80"
```

### 4.2 启动与管理

```bash
# 后台启动（首次会拉镜像）
docker compose up -d

# 查看本项目的容器
docker compose ps

# 查看日志（-f 跟随）
docker compose logs -f web

# 校验/渲染最终配置（含变量替换）
docker compose config

# 进入容器
docker compose exec web sh

# 停止并删除容器、网络（默认保留卷）
docker compose down

# 停止但保留容器
docker compose stop
```

`docker compose up -d` 的预期输出类似：

```
[+] Running 3/3
 ✔ Network myproj_default  Created
 ✔ Container myproj-web-1  Started
```

其中 `myproj` 是**项目名**，默认取 compose 文件所在目录名；`myproj-web-1` 是容器名（`<项目名>-<服务名>-<序号>`）。可以用 `docker compose -p <项目名>` 或环境变量 `COMPOSE_PROJECT_NAME` 覆盖。

### 4.3 v1 写法对照

```bash
docker-compose up -d
docker-compose ps
docker-compose logs -f web
docker-compose config
docker-compose exec web sh
docker-compose down
```

绝大多数子命令名称一致，**个别参数和输出格式有差异**（v2 输出更简洁，v1 会打印 `Creating network ...` 这类文本）。迁移时逐条核对即可。

## 五、常见问题与注意事项

1. **`docker: 'compose' is not a docker command` / `docker-compose: command not found`**。
   - 前者：没装 v2 插件，或插件没放在 CLI 能找到的目录。
   - 后者：没装 v1，或 PATH 里没有 `/usr/local/bin`。
   先确认：`docker version`（引擎是否正常）、`docker compose version`、`ls -l /usr/local/lib/docker/cli-plugins/`、`echo $PATH`。

2. **下载下来的是 HTML 而不是二进制**。忘了 `curl -L`。检查：`file /usr/local/bin/docker-compose`，如果是 `HTML document` 就说明下载错了，需要重下。

3. **`Permission denied`（执行时）**。没加可执行权限（或者原始笔记里 `chmod 777 docker-compse` 拼错文件名导致赋权失败）。用 `sudo chmod +x /usr/local/bin/docker-compose` 修复。

4. **`Syntax error: "(" unexpected` / `cannot execute binary file`**。下载的版本与系统架构不匹配（比如在 ARM 机器上下了 x86_64 的包），或下载的文件损坏。核对 `uname -m` 后重新下载对应架构的包。

5. **GitHub 下载慢或失败**。国内网络常见。可以：换用国内镜像/代理下载后用 `scp` 传上去；或用包管理器方式（`apt`/`yum`）安装；或用离线安装包。注意**校验下载文件的完整性**（官方 Releases 页面提供校验和，**具体校验方式以该版本发布页为准**）。

6. **`curl: command not found`**。最小化安装的 CentOS 可能没装 curl。先 `sudo yum install -y curl` 或 `sudo apt-get install -y curl`，或者改用 `wget -O`。

7. **`ln` 报 File exists**。`/usr/bin/docker-compose` 已存在。先 `ls -l` 看是什么，再决定是否删除重建。

8. **v1 与 v2 共存**。可以同时装，命令不同互不冲突（`docker-compose` 走 v1，`docker compose` 走 v2）。但**同一个 compose 文件在两代之间可能行为不同**（例如 `version:` 字段、网络命名、资源限制字段）。团队里要统一用哪一代。

9. **`version:` 字段要不要写**。v2 已不再需要 `version:`，写了会给出警告并忽略；保留是为了兼容老工具。新文件可以不写，**以具体版本的提示为准**。

10. **compose 文件名**。v2 支持 `compose.yaml`（优先）、`compose.yml`、`docker-compose.yaml`、`docker-compose.yml`。v1 只认 `docker-compose.yml`。为了两代兼容，可以继续用 `docker-compose.yml`。

11. **不要用 root 直接跑**。在 root 下执行会把生成的文件（比如 `docker compose` 创建的网络/卷，以及绑定挂载目录）属主变成 root，后续普通用户操作会权限报错。建议把用户加进 `docker` 组，或统一用 `sudo`。

12. **升级方式**。
    - 包管理器装的：`sudo apt-get update && sudo apt-get upgrade docker-compose-plugin`。
    - 手工装的：重新下载新版本二进制覆盖同名文件即可（软链不受影响）。
    - v1 → v2 迁移：装好 v2 后把命令里的连字符改成空格，并逐个核对 compose 文件字段。

13. **卸载**。
    ```bash
    # 包管理器装的
    sudo apt-get remove docker-compose-plugin
    sudo yum remove docker-compose-plugin

    # 手工装的
    sudo rm /usr/local/bin/docker-compose
    sudo rm /usr/bin/docker-compose                       # 软链
    sudo rm /usr/local/lib/docker/cli-plugins/docker-compose
    rm ~/.docker/cli-plugins/docker-compose
    ```

## 六、小结

- Compose = **用一份 YAML 描述并运行多容器应用**的单机工具；配置可版本化、环境可一键复现。
- **优先装 v2**：`apt/yum install docker-compose-plugin`，或把 `docker-compose-linux-<arch>` 放进 CLI 插件目录并 `chmod +x`；命令是 `docker compose`（空格）。
- 原始笔记记录的是 **v1 手工安装**：`curl -L` 下载单文件到 `/usr/local/bin/docker-compose` → 赋可执行权限 → 可选建软链到 `/usr/bin`。其中 `chmod 777 docker-compse` 有**文件名拼写错误**和**权限过大**两个问题，应改为 `sudo chmod +x /usr/local/bin/docker-compose`。
- `curl` 必须带 `-L`；包名里的系统/架构由 `uname -s` / `uname -m` 决定，注意 v1 是 `Linux-x86_64`（大写），v2 是 `linux-x86_64`（小写）。
- 验证用 `docker compose version` / `docker-compose --version`；用 `docker compose config` 校验文件、`up -d` / `ps` / `logs` / `down` 完成生命周期管理。
- 版本敏感内容（插件目录、YAML 字段、`version:` 是否必需、可用版本号）**一律以官方安装文档与本机实际输出为准**。

## 相关笔记

- [docker run转 docker-compose](docker%20run%E8%BD%AC%20docker-compose.md)
- [docker 基础概念](docker%20%E5%9F%BA%E7%A1%80%E6%A6%82%E5%BF%B5.md)
- [docker 安装(linux)](docker%20%E5%AE%89%E8%A3%85%28linux%29.md)
- [docker 执行容器内命令](docker%20%E6%89%A7%E8%A1%8C%E5%AE%B9%E5%99%A8%E5%86%85%E5%91%BD%E4%BB%A4.md)
- [docker 装 sonar](docker%20%E8%A3%85%20sonar.md)
