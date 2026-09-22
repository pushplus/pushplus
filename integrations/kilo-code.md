# Kilo Code + pushplus：编码任务结束推微信

> 效果：Kilo Code 完成任务后，微信收到一条结果通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已安装 Kilo Code

```bash
export PUSHPLUS_TOKEN="你的token"
```

## 方式一：Skill / MCP（推荐）

客户端支持时：

- [pushplus Skill 使用说明](/guide/skill.md)
- [pushplus MCP Server](/guide/mcp.md)

然后说「完成后通知我」。

## 方式二：规则 + curl

在自定义指令或项目规则里写：

```bash
curl -sS -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"Kilo Code 任务完成\",\"content\":\"结果摘要\",\"template\":\"markdown\"}"
```

只发 1 条摘要，不要打印 token。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Kilo Code 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**收不到？** 确认环境变量后再看 [收不到消息](/help/message.md)。
