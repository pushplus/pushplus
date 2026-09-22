# 扣子 + pushplus：工作流结束推到微信

> 效果：扣子（Coze）工作流跑完或失败时，微信收到一条包含结果的消息。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 扣子空间里已有工作流

token 放到扣子变量或密钥里，不要写死在多个节点。

## 配置步骤

1. 在工作流里加「HTTP 请求」节点。
2. 方法选 `POST`，地址填 `https://www.pushplus.plus/send`。
3. Header 加 `Content-Type: application/json`。
4. Body 用 JSON：

```json
{
  "token": "你的token",
  "title": "扣子工作流通知",
  "content": "处理结果",
  "template": "markdown"
}
```

`content` 必填，可引用上游节点输出。成功时接口返回 `code` 为 `200`。

失败分支再挂一个同样的 HTTP 节点，`title` 改成「扣子工作流失败」，`content` 写错误原因。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"扣子配置测试","content":"token 可用","template":"markdown"}'
```

再在扣子里单独运行该 HTTP 节点。

## 常见问题

**节点失败？** 看返回 JSON。`content` 不能为空。变量没取到时先写成固定测试文案。

**通知太勤？** 只在结束或失败时发。见 [接口限制](/help/limit.md)。
