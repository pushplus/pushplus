# VS Code Agent + pushplus：内置代理完成后推微信

> 效果：VS Code Agent 模式跑完长任务后，微信收到一条结果通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- VS Code 已启用 Agent / 聊天代理能力

```bash
export PUSHPLUS_TOKEN="你的token"
```

## 方式一：MCP（推荐）

VS Code 支持 MCP 时，按 [pushplus MCP Server](/guide/mcp.md) 配置，然后说「完成后通知我」。

也可用 [Skill](/guide/skill.md)。

## 方式二：规则 + curl

在项目说明或自定义指令里写：

```markdown
长任务结束后执行：

curl -sS -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"VS Code Agent 任务完成\",\"content\":\"结果摘要\",\"template\":\"markdown\"}"

只发 1 条摘要，不要打印 token。
```

首次跑终端命令时按提示允许。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"VS Code Agent 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**和 Copilot 页有什么区别？** 本页面向 VS Code 内置 Agent；GitHub Copilot 见 [GitHub Copilot](/integrations/github-copilot.md)。
