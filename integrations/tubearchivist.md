# TubeArchivist + pushplus：YouTube 归档结果推到微信

> 效果：订阅频道有新视频下载完成或任务失败时，微信收到通知。TubeArchivist 使用 Apprise 发通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已部署的 TubeArchivist

## 配置步骤

1. 打开 TubeArchivist → **Settings → Application**（或配置里的 Notifications）。
2. 通知 URL 填 Apprise 格式：

```text
pushplus://你的token
```

3. 保存后点测试通知。微信收到即成功。
4. 按版本勾选要推的事件（下载完成、任务失败等），避免每条切片都推。

详见 [Apprise](apprise.md)。

若你的版本没有 Apprise、只能填一个 Webhook URL，用固定文案：

```text
https://www.pushplus.plus/send?token=你的token&title=TubeArchivist&content=请打开TubeArchivist查看任务
```

对方 POST 的任务 JSON **不会**自动变成 `title` / `content`。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"TubeArchivist 配置测试","content":"token 可用","template":"markdown"}'
```

返回 JSON 的 `code` 为 `200` 后，再在设置里发测试通知。

## 常见问题

**没有通知输入框？** 升级 TubeArchivist 后再看 Settings。或在下载完成后用外部脚本 curl，写法同 [Transmission](transmission.md)。

**通知太勤？** 只开失败或「订阅更新汇总」，不要对每个文件开火。

**Apprise 报错？** 先本机 `apprise -t t -b b "pushplus://你的token"` 验证，再查容器能否访问 `www.pushplus.plus`。
