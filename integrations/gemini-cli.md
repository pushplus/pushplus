# Gemini CLI + pushplus：命令行任务完成推微信

> 效果：Gemini CLI 跑完长任务后，微信收到一条结果摘要。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已安装 Gemini CLI

```bash
export PUSHPLUS_TOKEN="你的token"
```

## 方式一：Skill / MCP（推荐）

若当前版本支持技能或 MCP：

- [pushplus Skill 使用说明](/guide/skill.md)
- [pushplus MCP Server](/guide/mcp.md)

然后说「结束后通知我」。

## 方式二：结束时 curl

在指令或项目约定里写：

```bash
curl -sS -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"Gemini CLI 任务完成\",\"content\":\"结果摘要\",\"template\":\"markdown\"}"
```

也可在自己的脚本里，CLI 退出后再接一条 curl，不经过模型。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Gemini CLI 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**新开终端没变量？** 把 `PUSHPLUS_TOKEN` 写进 `~/.zshrc` 或 `~/.bashrc` 后重新 source。
