# AMP + pushplus：Sourcegraph AMP 任务结束推微信

> 效果：AMP 完成代码任务后，微信收到一条结果通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已能使用 Sourcegraph AMP

```bash
export PUSHPLUS_TOKEN="你的token"
```

## 方式一：Skill / MCP（推荐）

若客户端支持技能或 MCP，优先装官方能力：

- [pushplus Skill 使用说明](/guide/skill.md)
- [pushplus MCP Server](/guide/mcp.md)

然后说：「任务结束后用 pushplus 通知我」。

## 方式二：结束时 curl

在任务说明或系统提示里约定：长任务结束后执行

```bash
curl -sS -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"AMP 任务完成\",\"content\":\"结果摘要\",\"template\":\"markdown\"}"
```

- 只发 1 条摘要
- 不要打印 token
- 失败时 title 改成「AMP 任务失败」

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"AMP 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**收不到？** 终端确认 `echo $PUSHPLUS_TOKEN`，再按 [收不到消息](/help/message.md) 排查。
