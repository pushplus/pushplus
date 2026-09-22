# Speedtest Tracker + pushplus：网速异常推到微信

> 效果：测速低于阈值或任务失败时，用内置 Apprise 把结果发到 pushplus。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已部署的 Speedtest Tracker

## 配置步骤

1. 打开 Speedtest Tracker → **Settings → Notifications**（或 Integrations）。
2. 启用 **Apprise**，URL 填：

```text
pushplus://你的token
```

一对多：`pushplus://你的token/群组编码`。说明见 [Apprise](apprise.md)。

3. 配置触发条件：下载 / 上传 / 延迟阈值，以及是否只在失败时通知。保存并发送测试。

没有 Apprise、只能填 Webhook 时：

```text
https://www.pushplus.plus/send?token=你的token&title=Speedtest异常&content=请打开SpeedtestTracker查看最近一次测速
```

对方 POST 的测速 JSON **不会**自动变成 `content`。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Speedtest Tracker 配置测试","content":"token 可用","template":"markdown"}'
```

命令行：`apprise -t "测试" -b "正文" "pushplus://你的token"`。

## 常见问题

**每次定时测速都推？** 把条件改成低于阈值或失败，不要「每次完成」。

**Apprise 测试失败？** 确认容器能访问 `www.pushplus.plus`；自建 apprise-api 时检查 Docker 网络。
