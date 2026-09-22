# Bazarr + pushplus：字幕下载结果推到微信

> 效果：字幕下载成功或失败后，微信收到剧集/电影名和结果，不用打开 Bazarr 翻历史。

Bazarr 没有内置 pushplus 类型。在 **Settings → Notifications** 用 Apprise 或 Webhook。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 能进 Bazarr 后台的管理员

## 配置步骤

1. 打开 **Settings → Notifications**，点 **+** 新增。
2. 优先选 **Apprise**，URL 填：

```text
pushplus://你的token
```

保存后点该通知的 **Test**。Apprise 会把 Bazarr 的标题/正文映射为 `title` / `content`。
3. 没有 Apprise 时选 **Webhook**。只能填 URL 则用 GET 固定文案（Bazarr 自己的 POST JSON **不会**映射字段）：

```text
https://www.pushplus.plus/send?token=你的token&title=Bazarr字幕通知&content=请打开Bazarr查看下载结果
```

若该 Webhook 支持自定义 Body，改为 POST `https://www.pushplus.plus/send`，JSON：

```json
{
  "token": "你的token",
  "title": "Bazarr 字幕",
  "content": "请把Bazarr提供的剧集名变量放在这里",
  "template": "markdown"
}
```

`content` 必填。变量名以你当前 Bazarr 版本文档为准。
4. 在通知选项里勾选成功 / 失败，避免「每次搜索」都推。

完整字段见 [消息接口](/guide/api.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Bazarr 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**测试成功但字幕任务没推？** 确认该通知已启用，且事件包含 Download / Error。网络与额度见 [收不到消息](/help/message.md)、[接口限制](/help/limit.md)。

**和 Sonarr 重复推？** 只在 Bazarr 开字幕结果，入库消息留给 Sonarr / Radarr。
