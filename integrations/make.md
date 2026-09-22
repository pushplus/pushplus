# Make + pushplus：场景自动化推到微信

> 效果：Make（原 Integromat）场景被触发后，用 HTTP 模块向 pushplus POST JSON，微信收到通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- Make 账号，场景里能使用 HTTP 模块

把 token 放进 Make 的变量 / 密钥，不要写进可公开克隆的场景模板。

## 配置步骤

1. 新建 Scenario，第一模块选你的触发器（表格、邮件、Webhook 等）。
2. 增加 **HTTP → Make a request**：
   - URL：`https://www.pushplus.plus/send`
   - Method：`POST`
   - Body type：`Raw` → `JSON`
   - Request content：

```json
{
  "token": "你的token",
  "title": "Make 通知",
  "content": "{{1.summary}}",
  "template": "markdown"
}
```

3. 用前序模块的映射字段替换 `content`。`content` 不能为空，没有字段时写一句固定说明。
4. 保存并 **Run once**。

只能发 GET 时：

```text
https://www.pushplus.plus/send?token=你的token&title=Make通知&content=有新的场景触发
```

完整参数见 [消息接口文档](/guide/api.md)。从 pushplus 去触发其他系统，见各渠道文档，不是本文方向。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Make 配置测试","content":"token 可用","template":"markdown"}'
```

返回 `code` 为 `200` 后，再在 Make 里 Run once。HTTP 模块应看到对方返回 `code: 200`。

## 常见问题

**场景成功但没消息？** 打开 HTTP 模块输出，确认不是把对方 JSON 原样当 body；必须带 `token` 和 `content`。

**映射字段为空？** 给 `content` 加 fallback 文本。见 [接口限制](/help/limit.md)。

收不到消息见 [排查说明](/help/message.md)。
