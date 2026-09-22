# 腾讯 CodeBuddy + pushplus：编码任务结束推微信

> 效果：CodeBuddy 完成重构或生成后，微信收到一条结果通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已安装腾讯 CodeBuddy

```bash
export PUSHPLUS_TOKEN="你的token"
```

## 方式一：Skill / MCP（推荐）

若当前版本支持技能或 MCP，按下面文档配置：

- [pushplus Skill 使用说明](/guide/skill.md)
- [pushplus MCP Server](/guide/mcp.md)

然后说：「任务结束后通知我」。

## 方式二：规则 + curl

在 CodeBuddy 自定义指令或项目说明里写：

```markdown
长任务结束后执行：

curl -sS -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"CodeBuddy 任务完成\",\"content\":\"结果摘要\",\"template\":\"markdown\"}"

只发 1 条摘要，不要打印 token。
```

也可在对话里直接吩咐「完成后用 curl 调 pushplus」。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"CodeBuddy 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**客户端拦命令？** 首次执行 curl 时按提示允许。token 放环境变量，不要贴进对话。
