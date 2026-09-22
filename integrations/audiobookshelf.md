# Audiobookshelf + pushplus：新书入库推到微信

> 效果：有声书或播客新集加入书库后，微信收到一条入库提醒。

Audiobookshelf 支持 Apprise。在通知里填 `pushplus://你的token` 即可，不必写代码。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已部署的 Audiobookshelf，管理员账号

## 配置步骤

1. 打开 Audiobookshelf → **Settings → Notifications**（有的版本在 **Settings → Server → Notifications**）。
2. 新增通知，类型选 **Apprise**（或 Apprise URL 输入框）。
3. URL 填：

```text
pushplus://你的token
```

一对多时：`pushplus://你的token/群组编码`。应用给出的标题/正文会映射为 `title` / `content`。
4. 勾选事件，例如 **New library item**、**Podcast episode downloaded**，先点 **Test** 再保存。

没有 Apprise、只有 Webhook URL 时，用 GET 固定文案（对方 POST 的 JSON **不会**自动当 `content`）：

```text
https://www.pushplus.plus/send?token=你的token&title=Audiobookshelf有更新&content=请打开书库查看
```

完整字段见 [消息接口](/guide/api.md)。Apprise 说明见 [Apprise](apprise.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Audiobookshelf 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**Test 没收到？** 先用上面 curl 确认 token；再看容器能否访问 `www.pushplus.plus`。见 [收不到消息](/help/message.md)、[接口限制](/help/limit.md)。

**入库很勤，怕刷屏？** 只给主书库开「新条目」，关闭扫描过程中的调试事件。
