# Devin Desktop + pushplus：桌面 Agent 完成后推微信

> 效果：Devin Desktop 跑完任务后，微信收到一条结果摘要。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已安装 Devin Desktop

```bash
export PUSHPLUS_TOKEN="你的token"
```

## 方式一：Skill / MCP（推荐）

客户端支持时：

- [pushplus Skill 使用说明](/guide/skill.md)
- [pushplus MCP Server](/guide/mcp.md)

对 Agent 说「完成后通知我」。

## 方式二：结束时 curl

在任务说明或系统提示里约定：

```bash
curl -sS -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"Devin 任务完成\",\"content\":\"结果摘要\",\"template\":\"markdown\"}"
```

只发 1 条，不要打印 token。

若 Devin 提供 Webhook / HTTP 出口，也可直接 `POST https://www.pushplus.plus/send`，JSON 带 `token`、`title`、`content`。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Devin 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**收不到？** 确认 Devin 运行环境能访问公网，且有 `PUSHPLUS_TOKEN`。
