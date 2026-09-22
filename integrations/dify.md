# Dify + pushplus：应用或工作流结束推微信

> 效果：Dify 对话 / Workflow 跑完后，微信收到一条结果通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已有 Dify 应用或工作流

token 放到 Dify 环境变量或密钥里。

## 配置步骤

1. 在 Workflow 末尾加 HTTP 请求节点。
2. 方法 `POST`，URL `https://www.pushplus.plus/send`。
3. Header：`Content-Type: application/json`。
4. Body：

```json
{
  "token": "你的token",
  "title": "Dify 运行通知",
  "content": "运行结果",
  "template": "markdown"
}
```

`content` 引用上游节点输出。成功时 `code` 为 `200`。

失败分支同样 POST，`title` 用「Dify 运行失败」。

Chatflow 也可在结束节点后接同一 HTTP 请求。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Dify 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**变量没带上？** 先用固定文案测通，再换成节点变量。

**超时？** 通知节点放在业务结束之后，失败不要卡住主流程时可设为可忽略错误。
