# Lidarr + pushplus：专辑入库推到微信

> 效果：Lidarr 抓取或导入专辑后，微信收到通知。用 Connect 的 Webhook / 脚本，或本机 Apprise。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- Lidarr 管理员（Settings → Connect）

Lidarr Webhook 默认 POST 的 JSON **不会**自动映射为 `title` / `content`。

## 配置步骤

### 方式一：Connect Webhook 固定文案

1. **Settings → Connect → + → Webhook**。
2. URL 填：

```text
https://www.pushplus.plus/send?token=你的token&title=Lidarr专辑入库&content=请打开Lidarr查看
```

3. 勾选 On Import / On Upgrade / Health Issue 等，不要勾 On Grab 以免重复。保存后 Test。

### 方式二：Custom Script + Apprise 或 curl

Connect 选 **Custom Script**，脚本里：

```bash
#!/bin/sh
# 需要本机已安装 apprise
apprise -t "Lidarr" -b "${lidarr_artist_name} ${lidarr_album_title}" "pushplus://你的token"
```

环境变量名以 Lidarr 文档为准。没有 Apprise 时：

```bash
curl -s -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"你的token\",\"title\":\"Lidarr\",\"content\":\"专辑已处理，请打开 Lidarr\",\"template\":\"markdown\"}"
```

Apprise URL 说明见 [Apprise](apprise.md)。完整参数见 [消息接口文档](/guide/api.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Lidarr 配置测试","content":"token 可用","template":"markdown"}'
```

返回 `code` 为 `200` 后，在 Connect 里点 Test。

## 常见问题

**测试成功但没有艺人名？** GET 固定文案不会带 Lidarr 字段。要动态正文用方式二。

**Grab 和 Import 各推一次？** 只留 On Import。见 [接口限制](/help/limit.md)。

收不到消息见 [排查说明](/help/message.md)。
