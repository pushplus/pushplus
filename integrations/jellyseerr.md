# Jellyseerr + pushplus：求片通知推到微信

> 效果：有人求片、审批通过或片源可用时，微信收到提醒。Jellyseerr 与 Overseerr 的通知配置相同。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- Jellyseerr 或 Overseerr 管理员

系统 Webhook 会 POST 自己的 JSON（`notification_type`、`subject` 等），**不会**自动映射为 pushplus 字段。

## 配置步骤

1. 打开 **Settings → Notifications → Webhook**，启用。
2. Webhook URL 填固定文案（推荐直连）：

```text
https://www.pushplus.plus/send?token=你的token&title=有新的求片&content=请打开Jellyseerr查看
```

3. 勾选需要的事件：请求、审批、上架可用等。不要勾播放类无关项。
4. 保存并点 Test。

若该版本允许自定义 JSON body，改为 POST `https://www.pushplus.plus/send`：

```json
{
  "token": "你的token",
  "title": "求片通知",
  "content": "有新的请求或状态变化，请打开 Jellyseerr",
  "template": "markdown"
}
```

需要把片名动态写进正文时，用会员 [预处理](/function/pre.md) 解析对方 JSON，或自建一个很小的中转再调 `/send`。完整参数见 [消息接口文档](/guide/api.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Jellyseerr 配置测试","content":"token 可用","template":"markdown"}'
```

返回 `code` 为 `200` 后，再点通知页的 Test。

## 常见问题

**测试成功但没有片名？** 直连 GET 只有固定 `content`。这是预期行为。

**和 Jellyfin 重复通知？** 求片状态放 Jellyseerr，入库完成放 [Jellyfin](jellyfin.md)，各管一段。

收不到消息见 [排查说明](/help/message.md)。
