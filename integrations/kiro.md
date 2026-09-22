# Kiro CLI + pushplus：命令行 Agent 完成后推微信

> 效果：Kiro CLI 跑完长任务后，微信收到一条结果摘要。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已安装 Kiro CLI

```bash
export PUSHPLUS_TOKEN="你的token"
```

## 方式一：Skill（推荐）

支持技能时按 [Skill 使用说明](/guide/skill.md) 安装 `@pcstx/pushplus-notification`，然后说「结束后通知我」。

## 方式二：结束时 curl

在指令或项目约定里写：

```bash
curl -sS -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"Kiro 任务完成\",\"content\":\"结果摘要\",\"template\":\"markdown\"}"
```

也可在 CLI 退出后自己接一条 curl。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Kiro 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**新开终端没变量？** 把 token 写进 shell 配置后重新 source。
