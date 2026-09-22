# FastGPT + pushplus：工作流结束推到微信

> 效果：FastGPT 应用或工作流跑完后，微信收到一条结果通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已有 FastGPT 应用或工作流

token 放到 FastGPT 变量或密钥里。

## 配置步骤

1. 在工作流末尾加 HTTP 请求节点。
2. 方法 `POST`，URL `https://www.pushplus.plus/send`。
3. Header：`Content-Type: application/json`。
4. Body：

```json
{
  "token": "你的token",
  "title": "FastGPT 运行通知",
  "content": "运行结果",
  "template": "markdown"
}
```

`content` 必填，引用上游输出。成功时 `code` 为 `200`。

失败分支同样 POST，`title` 用「FastGPT 运行失败」。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"FastGPT 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**节点失败？** 先固定文案测通，再换成变量。`content` 不能为空。
