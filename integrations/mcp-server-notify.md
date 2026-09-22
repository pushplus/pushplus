# mcp-server-notify + pushplus：MCP 任务完成推到微信

> 效果：编辑器或智能体通过 MCP 工具跑完任务后，调用 pushplus `/send`，微信收到结束通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- MCP 客户端（Cursor、Claude Desktop 等）能装 MCP Server

官方 pushplus MCP 的安装与密钥见 [pushplus MCP Server](/guide/mcp.md)。下文是「任务结束时调 `/send`」的通用接法。

## 配置步骤

### 方式一：官方 MCP 工具

按 [MCP 说明](/guide/mcp.md) 配好 `PUSHPLUS_TOKEN` 后，在对话里让模型在任务收尾调用发送工具，传入标题和正文。`content` 不能为空。token 走环境变量，不要写进提示词。

### 方式二：通用 HTTP / notify 工具

若使用会发 HTTP 的 notify 类 MCP，让它 POST：

- URL：`https://www.pushplus.plus/send`
- Header：`Content-Type: application/json`
- Body：

```json
{
  "token": "你的token",
  "title": "MCP 任务完成",
  "content": "请打开客户端查看结果",
  "template": "markdown"
}
```

在客户端的 MCP 配置里用环境变量注入 token。一次长任务只在结束时调 1 次，不要逐步推送。完整参数见 [消息接口文档](/guide/api.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"MCP 配置测试","content":"token 可用","template":"markdown"}'
```

返回 `code` 为 `200` 后，在 MCP 客户端让模型发一条测试通知。

## 常见问题

**模型说调用了但没消息？** 看 MCP 日志是否真的 POST 成功，以及返回 JSON 的 `code` 是不是 `200`。

**Secret Key 要不要？** 走官方 MCP 时按 [MCP 说明](/guide/mcp.md) 配；直接调 `/send` 只需 token。

收不到消息见 [排查说明](/help/message.md)。
