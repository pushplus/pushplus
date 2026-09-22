# Roo Code + pushplus：VS Code Agent 完成后推微信

> 效果：Roo Code 跑完长任务后，微信收到一条结果摘要。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- VS Code 已装 Roo Code

```bash
export PUSHPLUS_TOKEN="你的token"
```

## 方式一：MCP（推荐）

Roo Code 支持 MCP。按 [pushplus MCP Server](/guide/mcp.md) 配置后，说「完成后通知我」。

也可用 [Skill](/guide/skill.md)。

## 方式二：规则 + curl

在自定义指令或项目规则里写：

```bash
curl -sS -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"Roo Code 任务完成\",\"content\":\"结果摘要\",\"template\":\"markdown\"}"
```

只发 1 条，不要打印 token。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Roo Code 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**MCP 没出现？** 确认 MCP 配置已保存并重启扩展，见 [MCP 文档](/guide/mcp.md)。
