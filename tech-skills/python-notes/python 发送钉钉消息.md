---
title: Python 发送钉钉消息
notebook: 专业技能
section: Python
source: OneNote 本地全文索引导出
---

# Python 发送钉钉消息

## 一、背景与适用场景

在日常运维、CI/CD 流水线、定时任务、监控告警等场景中，经常需要把「某个事件发生了」这件事主动推送给相关人员。常见方案有邮件、短信、企业微信、飞书、钉钉机器人等，其中**钉钉自定义机器人（Custom Robot）**是成本最低、接入最快的一种：只要在群里创建一个机器人，拿到一个 Webhook 地址，任何能发 HTTP 请求的程序都可以往群里发消息。

Python 侧实现起来非常轻量，只需要一个第三方库 `requests`，几十行代码就能跑通，因此非常适合：

- 定时任务跑完后的结果通知（例如数据同步、报表生成是否成功）；
- 监控脚本发现异常后的告警（磁盘满、服务不可用、接口超时）；
- 自动化测试或发布流程的关键节点广播；
- 个人在服务器上跑长任务时「跑完提醒我」。

原始笔记里记录的就是一个最小雏形：用 `requests` 向 Webhook POST 一段 JSON，消息内容从命令行参数 `sys.argv[1]` 读取，并在前面拼接固定前缀 `ithmp:`。下面在保留原始要点的基础上，把它整理成一份可以直接落地使用的完整笔记。

> 安全提示：原始笔记的 `baseUrl` 中直接写死了一串 `access_token`。这串值等同于机器人的密码，一旦进入 Git 仓库、日志或聊天记录，任何拿到它的人都能向该群发送任意消息。本笔记已对该 token 做脱敏处理，实际使用时请改成从环境变量或配置中心读取，并及时在钉钉后台重置已泄露的 token。

## 二、核心概念

### 2.1 自定义机器人与 Webhook

钉钉群机器人本质上是一个**入站 Webhook**：钉钉服务端暴露一个固定 URL，调用方用 HTTP POST 把 JSON 请求体发过去，钉钉再把消息投递到群里。

典型的 URL 形态为：

```text
https://oapi.dingtalk.com/robot/send?access_token=<你的机器人 access_token>
```

注意几个关键点：

- 请求方法是 `POST`，不是 `GET`；用浏览器直接打开这个地址通常只会得到报错。
- `access_token` 是这个机器人的唯一身份标识，URL 本身就是凭据。
- 机器人是**群维度**的，一个机器人只能往它所在的那个群发消息；想发到别的群需要另外创建机器人。
- 机器人只能「发消息」，不能读取群里的历史消息，这是它与「企业内部应用」最大的区别。

### 2.2 消息类型（msgtype）

请求体是一个 JSON 对象，其中 `msgtype` 字段决定消息的渲染形态。常用的有：

| msgtype | 说明 | 关键字段 |
| --- | --- | --- |
| `text` | 纯文本，最简单 | `text.content` |
| `markdown` | 支持 Markdown 子集 | `markdown.title`、`markdown.text` |
| `link` | 带跳转链接的消息卡片 | `link.title`、`link.text`、`link.messageUrl`、`link.picUrl` |
| `actionCard` | 带按钮的互动卡片 | `actionCard.title`、`actionCard.text`、`actionCard.btns` |
| `feedCard` | 多条目列表卡片 | `feedCard.links` |

原始笔记使用的是 `text`，这也是告警类消息最常用的类型：结构简单、兼容性最好。

### 2.3 安全设置：关键词、加签、IP 白名单

钉钉机器人创建后默认可能被限制发送，常见的三种安全设置如下（实际可选项目与数量以钉钉后台当前版本为准）：

1. **自定义关键词**：只有消息内容中包含指定关键词时才会被放行。
   原始笔记里 `message = "ithmp:" + sys.argv[1]` 这种拼固定前缀的写法，很可能就是为关键词校验服务的——如果把 `ithmp` 配置为自定义关键词，那么所有消息都会以它开头，从而稳定通过校验。这是一个非常实用的技巧。
2. **加签（签名）**：钉钉给出一段以 `SEC` 开头的密钥，调用方必须用当前毫秒时间戳和密钥计算 HMAC-SHA256 签名，并把 `timestamp` 与 `sign` 追加到 URL 上。这是安全性最高的方式。
3. **IP 地址（段）白名单**：只有来自指定公网出口 IP 的请求才被放行，适合有固定出口 IP 的服务器。

三种方式可以叠加使用，任一不满足都会被拒绝。

### 2.4 调用频率限制

钉钉对单个机器人有发送频率限制，业界普遍的经验值是「每个机器人每分钟最多 20 条消息」，超出后消息会被丢弃并返回错误码。**具体阈值以钉钉官方文档为准**。因此告警类场景要特别注意：

- 不要在循环里逐条发送；
- 同一类告警要做聚合（去重、限流、合并成一条）；
- 批量数据应汇总成一条 Markdown 消息，而不是发几百条文本。

## 三、原始脚本梳理

原始笔记留下的代码片段（OneNote 导出后缩进丢失）大致如下：

```python
import requests
import json
import sys

def getDingMes():
    baseUrl = "https://oapi.dingtalk.com/robot/send?access_token=<你的机器人 access_token>"
    # please set charset= utf-8
    HEADERS = {
        "Content-Type": "application/json ;charset=utf-8 "
    }
    # 这里的message是你想要推送的文字消息
    message = "ithmp:" + sys.argv[1]
    stringBody = {
        "msgtype": "text",
        "content": message
    }
    "text": {
    }
    MessageBody = json.dumps(stringBody)
    result = requests.post(url=baseUrl, data=MessageBody, headers=HEADERS)
    print(result.text)

getDingMes()

try :
    print(e)
except Exception as e :
    if __name__ == '__main__':
```

这段代码能看出作者的真实意图，但存在几处明显问题，需要在正式使用前修正：

1. **请求体结构错误**。钉钉要求文本内容放在 `text.content` 里，而原文写成了顶层的 `"content": message`，并且额外留下了一个空的 `"text": {}`（这是 OneNote 导出时丢失缩进造成的碎片）。按这个结构发送，钉钉会返回参数错误，消息不会出现在群里。正确写法是 `{"msgtype": "text", "text": {"content": "..."}}`。
2. **`try/except` 顺序颠倒**。原文里 `try` 在前、`except` 在后，但 `print(e)` 又出现在 `try` 之前，这在 Python 里是语法错误（`try` 必须紧跟 `except` 或 `finally`）。正确结构是先 `try:` 块，再 `except Exception as e:` 块。
3. **函数调用与入口混在一起**。`getDingMes()` 被直接写在模块层，同时又有 `if __name__ == '__main__':`，两者只需保留一处。
4. **没有超时、没有状态判断**。`requests.post` 默认不设超时，网络异常时可能长时间挂起；`print(result.text)` 也不区分成功与失败。
5. **token 硬编码**，见前面的安全提示。
6. **`sys.argv[1]` 没有做长度校验**，参数缺失时会直接抛 `IndexError`。

## 四、详细用法

### 4.1 环境准备

```bash
pip install requests
```

建议在虚拟环境里安装，避免污染系统 Python：

```bash
python -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install requests
```

### 4.2 请求头与编码

原始笔记特别标注了 `# please set charset= utf-8`，这一点是对的。JSON 消息里经常带中文，必须明确声明 UTF-8，否则部分网关可能按 Latin-1 解析导致乱码。

```python
HEADERS = {
    "Content-Type": "application/json; charset=utf-8"
}
```

关于 `data=` 与 `json=` 的区别，这是使用 `requests` 时最值得记清楚的一点：

- `json=obj`：`requests` 内部调用 `json.dumps` 序列化，并**自动**加上 `Content-Type: application/json`。绝大多数场景推荐用它。
- `data=dict`：按 `application/x-www-form-urlencoded` 编码成表单，**不适合**钉钉。
- `data=str`：把字符串原样作为请求体发送，`requests` **不会**替你设置 `Content-Type`。此时必须像原始笔记那样手工把 header 写成 `application/json`，否则服务端不知道该怎么解析。

所以原始笔记的 `json.dumps(...) + data= + 显式 header` 组合是可以工作的，只是比 `json=` 更繁琐。

### 4.3 文本消息与 @ 群成员

`text` 类型的完整结构如下：

```json
{
  "msgtype": "text",
  "text": {
    "content": "任务已完成 @13800138000"
  },
  "at": {
    "atMobiles": ["13800138000"],
    "atUserIds": ["user123"],
    "isAtAll": false
  }
}
```

要点：

- `at` 与 `text` 是**同级**字段，不是嵌在 `text` 里面。
- 仅仅在 `at.atMobiles` 里填手机号还不够，**消息正文中也必须包含 `@手机号` 这个字符串**，@ 才会真正生效。这是新手最常踩的坑。
- `isAtAll` 设为 `true` 会 @所有人，属于强打扰行为，告警场景请谨慎使用，并建议配合关键词与限流。
- `@` 的三种方式（`atMobiles`、`atUserIds`、`isAtAll`）在不同钉钉版本下的支持情况可能不同，**以具体版本为准**。

### 4.4 Markdown 消息

Markdown 更适合结构化的告警内容（标题、列表、代码块、链接）：

```python
payload = {
    "msgtype": "markdown",
    "markdown": {
        "title": "发布通知",
        "text": (
            "### 发布通知\n"
            "- **服务**：order-service\n"
            "- **版本**：v1.2.3\n"
            "- **结果**：成功\n\n"
            "> 回滚命令：`kubectl rollout undo deploy/order-service`\n"
        ),
    },
}
```

钉钉 Markdown 支持的是**子集**（标题、引用、文字加粗、斜体、链接、图片、无序/有序列表、代码块等），不支持表格等复杂语法。`title` 只用于在会话列表和通知栏中展示，**正文必须放在 `text` 里**。

如果需要在 Markdown 中 @ 人，同样要把 `@手机号` 写进正文，并在 `at` 字段中声明。

### 4.5 加签（HMAC-SHA256）

启用加签后，URL 需要追加 `timestamp` 与 `sign` 两个参数。计算方式（业界通用做法，以钉钉官方文档为准）：

1. 取当前毫秒级时间戳 `timestamp`；
2. 拼接待签名字符串：`string_to_sign = f"{timestamp}\n{secret}"`（`secret` 是 `SEC` 开头的那串密钥）；
3. 用 `secret` 作为 key，对 `string_to_sign` 做 **HMAC-SHA256**，得到二进制摘要；
4. 对摘要做 **Base64** 编码得到 `sign`；
5. 对 `sign` 做 URL 编码（`urllib.parse.quote_plus`），连同 `timestamp` 拼到 Webhook 后面。

```python
import base64
import hashlib
import hmac
import time
import urllib.parse

def build_signed_url(webhook: str, secret: str) -> str:
    timestamp = str(round(time.time() * 1000))
    string_to_sign = f"{timestamp}\n{secret}"
    hmac_code = hmac.new(
        secret.encode("utf-8"),
        string_to_sign.encode("utf-8"),
        digestmod=hashlib.sha256,
    ).digest()
    sign = urllib.parse.quote_plus(base64.b64encode(hmac_code))
    return f"{webhook}&timestamp={timestamp}&sign={sign}"
```

钉钉服务端会校验时间戳与服务器时间的偏差，超出窗口（通常为 1 小时量级，**以官方为准**）会直接拒绝。因此**服务器时钟必须与 NTP 同步**；用 `ntpdate` 或 `systemd-timesyncd` 校准即可。

### 4.6 响应解析与错误处理

钉钉的响应是一个 JSON：

```json
{"errcode": 0, "errmsg": "ok"}
```

判断成功**不能只看 HTTP 状态码**——参数错误、签名错误、关键词不匹配等情况，HTTP 层往往仍然返回 200，真正的失败信息在 `errcode` 里。正确做法是解析 JSON 并检查 `errcode == 0`：

```python
resp = requests.post(url, json=payload, headers=HEADERS, timeout=5)
resp.raise_for_status()              # 处理 4xx / 5xx
body = resp.json()                   # 解析响应体
if body.get("errcode") != 0:
    raise RuntimeError(f"钉钉返回错误：{body}")
```

常见错误码（具体含义与取值以官方文档为准）：

| errcode | 常见原因 |
| --- | --- |
| `0` | 成功 |
| `300001` | `access_token` 无效或已失效 |
| `310000` | 发送失败，常见于安全校验未通过（关键词不匹配、签名错误、IP 不在白名单） |
| `130101` | 发送频率超限（触发限流） |
| `400013` | 群已被解散或机器人已被移出群 |

网络层面的异常（`requests.exceptions.Timeout`、`ConnectionError`）则要单独兜住，建议重试 2～3 次并带退避间隔，避免瞬时抖动导致告警丢失。

## 五、典型示例

### 5.1 最小可运行脚本（修正版）

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""钉钉群机器人文本消息推送（修正原始笔记中的结构与语法问题）。"""

import json
import sys

import requests

# 机器人 Webhook。access_token 属于凭据，建议改为从环境变量读取
WEBHOOK = "https://oapi.dingtalk.com/robot/send?access_token=<你的机器人 access_token>"

HEADERS = {
    # 显式声明 UTF-8，避免中文乱码
    "Content-Type": "application/json; charset=utf-8"
}


def getDingMes(message: str) -> dict:
    """发送一条 text 类型消息，返回钉钉的响应体。"""
    stringBody = {
        "msgtype": "text",
        # 注意：内容必须放在 text.content 下面
        "text": {
            "content": message
        },
    }
    MessageBody = json.dumps(stringBody, ensure_ascii=False)
    # data= 传字符串时不会自动设置 Content-Type，因此必须显式传 HEADERS
    result = requests.post(url=WEBHOOK, data=MessageBody, headers=HEADERS, timeout=5)
    return result.json()


if __name__ == '__main__':
    try:
        if len(sys.argv) < 2:
            print("用法: python ding.py <消息内容>")
            sys.exit(1)
        # 保留原始笔记的固定前缀，用于通过自定义关键词校验
        content = "ithmp:" + sys.argv[1]
        print(getDingMes(content))
    except Exception as e:
        print(e)
        sys.exit(1)
```

运行与输出说明：

```bash
python ding.py "同步任务执行完成"
```

- 成功时终端会打印 `{'errcode': 0, 'errmsg': 'ok'}`，同时群里出现一条以 `ithmp:` 开头的文本消息。
- 参数缺失时打印用法并以退出码 1 结束，不会向群里发消息。
- 网络异常或 `errcode` 非 0 时会被 `except` 捕获并打印异常信息。

### 5.2 带加签、环境变量与 @ 的完整脚本

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""带加签校验、@提醒与错误处理的钉钉机器人封装。"""

import base64
import hashlib
import hmac
import json
import os
import sys
import time
import urllib.parse

import requests

WEBHOOK = os.environ["DINGTALK_WEBHOOK"]          # 不含 timestamp/sign 的原始地址
SECRET = os.environ["DINGTALK_SECRET"]            # SEC 开头的加签密钥
AT_MOBILES = os.environ.get("DINGTALK_AT", "").split(",")  # 需要 @ 的手机号，逗号分隔

HEADERS = {"Content-Type": "application/json; charset=utf-8"}


def signed_url(webhook: str, secret: str) -> str:
    """按钉钉加签规则生成带 timestamp 与 sign 的 URL。"""
    timestamp = str(round(time.time() * 1000))
    string_to_sign = f"{timestamp}\n{secret}"
    digest = hmac.new(
        secret.encode("utf-8"),
        string_to_sign.encode("utf-8"),
        digestmod=hashlib.sha256,
    ).digest()
    sign = urllib.parse.quote_plus(base64.b64encode(digest))
    return f"{webhook}&timestamp={timestamp}&sign={sign}"


def send_text(content: str, at_mobiles=None, at_all: bool = False) -> dict:
    """发送文本消息；at_mobiles 中的手机号会被追加到正文以便 @ 生效。"""
    at_mobiles = [m for m in (at_mobiles or []) if m]
    body = content + "".join(f" @{m}" for m in at_mobiles)
    payload = {
        "msgtype": "text",
        "text": {"content": body},
        "at": {
            "atMobiles": at_mobiles,
            "isAtAll": at_all,
        },
    }
    url = signed_url(WEBHOOK, SECRET)
    resp = requests.post(url, data=json.dumps(payload, ensure_ascii=False),
                         headers=HEADERS, timeout=5)
    resp.raise_for_status()
    result = resp.json()
    # HTTP 200 不代表业务成功，必须校验 errcode
    if result.get("errcode") != 0:
        raise RuntimeError(f"钉钉返回错误: {result}")
    return result


if __name__ == '__main__':
    try:
        if len(sys.argv) < 2:
            print("用法: python ding_signed.py <消息内容>")
            sys.exit(1)
        message = "ithmp:" + sys.argv[1]
        print(send_text(message, at_mobiles=AT_MOBILES))
    except Exception as e:
        print(f"发送失败: {e}")
        sys.exit(1)
```

运行方式：

```bash
export DINGTALK_WEBHOOK='https://oapi.dingtalk.com/robot/send?access_token=<token>'
export DINGTALK_SECRET='SECxxxxxxxxxxxxxxxxxxxxxxxx'
export DINGTALK_AT='13800138000,13900139000'
python ding_signed.py "订单同步失败，请及时处理"
```

预期输出：`{'errcode': 0, 'errmsg': 'ok'}`；群里会收到带 @ 提醒的消息。Windows PowerShell 下用 `$env:DINGTALK_WEBHOOK='...'` 的形式设置环境变量。

## 六、常见问题与注意事项

1. **消息没出现在群里，但 HTTP 返回 200**。这是最典型的问题，原因是只看状态码不校验 `errcode`。请打印并检查完整响应体。
2. **`errcode: 310000`**。多半是安全校验未通过：关键词没配或没带、加签算错、服务器 IP 不在白名单。排查顺序：先关掉所有安全设置确认链路通不通，再逐项打开。
3. **@ 人不生效**。正文里没有 `@手机号` 字符串，或把 `at` 错放在 `text` 内部。
4. **中文乱码**。请求头缺少 `charset=utf-8`，或序列化时用了默认的 `ensure_ascii=True`（虽不影响解析，但可读性差）。
5. **加签失败**。常见于服务器时钟漂移、用了秒级时间戳（应为毫秒）、对 `sign` 忘记做 URL 编码、或者把 `secret` 和 `access_token` 搞混。
6. **token 泄露**。一旦 Webhook 进入仓库或日志，请立刻在钉钉后台「删除并重建」机器人，不要试图靠改 URL 隐藏。
7. **触发频率限制**。批量告警必须聚合，不要在循环里逐条发。
8. **Python 版本**。`f-string` 需要 Python 3.6+；`hmac`、`base64`、`urllib.parse` 均为标准库，无需额外安装。不同 Python 版本下 `hmac.new` 的参数命名一致，但 `requests` 版本的差异可能影响连接复用行为，**以具体版本为准**。
9. **内网环境**。钉钉是公网服务，机器所在网络必须能出公网并解析 `oapi.dingtalk.com`；纯内网机器需要走代理或改用自建通知渠道。
10. **不要用机器人做高频日志推送**。它面向的是「人」而不是「日志系统」，真正的日志请写到文件或 ELK 一类平台。

## 七、小结

- 钉钉自定义机器人是一个**入站 Webhook**，`POST` 一段 JSON 即可发消息，URL 中的 `access_token` 即凭据。
- 消息类型由 `msgtype` 决定，告警常用 `text` 和 `markdown`。
- 安全设置有**关键词、加签、IP 白名单**三种；固定前缀拼接（如原文的 `ithmp:`）是配合关键词校验的实用技巧。
- 文本内容必须放在 `text.content` 里；@ 人时正文也要含 `@手机号`。
- 判断成功要看响应体里的 `errcode == 0`，而不是 HTTP 状态码。
- 加签流程：毫秒时间戳 → 拼 `timestamp\nsecret` → HMAC-SHA256 → Base64 → URL 编码 → 拼到 URL。
- 生产使用请：token 走环境变量、加超时、做重试、聚合告警、限制频率、保护密钥不外泄。

## 相关笔记

- [python-linux 环境升级-2](python-linux%20%E7%8E%AF%E5%A2%83%E5%8D%87%E7%BA%A7-2.md)
- [python-linux 环境升级](python-linux%20%E7%8E%AF%E5%A2%83%E5%8D%87%E7%BA%A7.md)
- [python-linux 环境配置](python-linux%20%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE.md)
- [python-windows 环境配置](python-windows%20%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE.md)
