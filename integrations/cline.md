# Cline + pushplus：VS Code / Cursor 里任务结束推微信

> 效果：Cline 跑完长任务后，微信收到一条结果摘要。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- VS Code 或 Cursor 已装 Cline

```bash
export PUSHPLUS_TOKEN="你的token"
```

## 方式一：MCP（推荐）

Cline 支持 MCP。按 [pushplus MCP Server](/guide/mcp.md) 配置后，对 Cline 说「完成后通知我」。

也可用 [Skill](/guide/skill.md)。

## 方式二：规则 + curl

在 Cline 自定义指令或项目规则里写：

```markdown
长任务结束后执行：

curl -sS -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"Cline 任务完成\",\"content\":\"结果摘要\",\"template\":\"markdown\"}"

只发 1 条摘要，不要打印 token。
```

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Cline 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**MCP 没出现？** 确认 Cline 的 MCP 配置文件已保存并重启插件。详见 [MCP 文档](/guide/mcp.md)。

**收不到？** 先确认 `PUSHPLUS_TOKEN`，再看 [收不到消息](/help/message.md)。
