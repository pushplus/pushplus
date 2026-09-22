# Apprise + pushplus：一条 URL，一批开源应用推到微信

> 效果：凡是支持 Apprise 的应用，填一条 `pushplus://你的token` 就能把通知发到微信，不用写代码。

Apprise 是开源通知聚合库，pushplus 是它的内置服务之一。大量自托管应用可以直接填这条 URL。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 一个支持 Apprise 的应用

## 通用接法

```text
pushplus://你的token
```

一对多时带上群组编码：

```text
pushplus://你的token/群组编码
```

在应用的通知设置里找到 Apprise URL 输入框，粘贴即可。应用产生的标题/正文会映射为 pushplus 的 `title` / `content`。

命令行验证：

```bash
pip install apprise
apprise -t "测试标题" -b "测试正文" "pushplus://你的token"
```

微信收到消息即验证通过。也可用原生接口：

```bash
apprise -t "测试标题" -b "测试正文" \
  "https://www.pushplus.plus/send?token=你的token"
```

## 三种接入形态

| 形态 | 说明 | 例子 |
| --- | --- | --- |
| 内置 apprise 库 | 应用设置里直接有 Apprise URL 输入框 | Uptime Kuma、changedetection.io、Healthchecks、Mealie |
| 对接 Apprise API | 应用连接独立部署的 apprise-api 容器，URL 配在 API 侧或应用侧 | NetAlertX 等 |
| 插件 | 先装 Apprise 插件再填 URL | Home Assistant（apprise 集成） |

## 支持 Apprise 的应用（部分）

[Uptime Kuma](uptime-kuma.md) · [Home Assistant](homeassistant.md) · [Apache Airflow](airflow.md) · [changedetection.io](changedetection.md) · [Sonarr / Radarr](sonarr.md) · [Audiobookshelf](audiobookshelf.md) · [Mealie](mealie.md) · [Healthchecks](healthchecks.md) · [Speedtest Tracker](speedtest-tracker.md) · [Moonraker](moonraker.md) · [borgmatic](borgmatic.md) · [Mailrise](mailrise.md)

各应用的配置入口见对应接入页。

## 常见问题

**消息没收到？** 先用 `apprise -vv` 看详细错误；再检查 token、额度与网络。见 [收不到消息](/help/message.md)。

**通知太频繁？** 优先在应用侧收敛触发条件（多数支持只在失败/恢复时通知）。

**应用没有 Apprise？** 看它是否支持自定义 HTTP / Webhook，或用 [Mailrise](mailrise.md) 把邮件通知转过来。
