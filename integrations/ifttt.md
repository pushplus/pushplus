# IFTTT + pushplus：自动化事件转发成微信通知

> 效果：IFTTT 的 Applet 被触发后，向 pushplus 发一条 HTTP 请求，微信收到通知。

注意：本文是 **IFTTT → pushplus**。若要从 pushplus 去触发 IFTTT，见 [调用 IFTTT 的 webhook](/extend/ifttt.md)。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- IFTTT 账号，并能使用 Webhooks 服务

## 配置步骤

1. 新建 Applet，This 选你需要的触发器（RSS、邮件、日历、Webhook 等）。
2. That 选择 **Webhooks** → **Make a web request**。
3. 填写：
   - URL：`https://www.pushplus.plus/send`
   - Method：`POST`
   - Content Type：`application/json`
   - Body：

```json
{
  "token": "你的token",
  "title": "IFTTT 通知",
  "content": "{{EventName}} {{OccurredAt}}",
  "template": "txt"
}
```

4. 用该 Applet 支持的字段（Ingredient）替换 `content` 里的占位符，保存并开启。

token 建议放在 IFTTT 的私有字段或单独保管，不要发到公开 Applet。

## 验证

先单独打通接口：

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"IFTTT 配置测试","content":"token 可用","template":"markdown"}'
```

再手动 Run 一次 Applet。

## 常见问题

**触发了但没消息？** 打开 IFTTT 的 Activity 看 Webhooks 是否 200；Body 必须是 JSON，`content` 不能为空。

**只想固定文案？** URL 写成 GET 即可：

```text
https://www.pushplus.plus/send?token=你的token&title=IFTTT通知&content=有新事件
```
