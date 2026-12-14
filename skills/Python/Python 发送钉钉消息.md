---
title: Python 发送钉钉消息
notebook: 专业技能
section: Python
source: OneNote 本地全文索引导出
---

# Python 发送钉钉消息

Python 发送钉钉消息

----------------------------------------------------------------------------

import requests

import json

import sys

def getDingMes():

baseUrl = "https://oapi.dingtalk.com/robot/send?access_token=c8c2a528af0646ecd778b9efa68595ab748a9a93939415ac290a61472323a5ac"

# please set charset= utf-8

HEADERS = {

"Content-Type": "application/json ;charset=utf-8 "

}

# 这里的message是你想要推送的文字消息

message = "ithmp:" + sys.argv[1]

stringBody ={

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
