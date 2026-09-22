# NetAlertX + pushplus：局域网新设备立刻推到微信

> 效果：有未知设备入网、设备上线或离线时，通过 Apprise 发到 pushplus。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已部署的 NetAlertX；推荐同时跑 [apprise-api](https://github.com/caronc/apprise-api) 容器

## 配置步骤

1. 打开 NetAlertX → **Settings → Notifications / Apprise**。
2. 启用 Apprise。若界面要求 Apprise API 地址，填你的 apprise-api，例如 `http://apprise:8000`。
3. Apprise URL 填：

```text
pushplus://你的token
```

一对多时用 `pushplus://你的token/群组编码`。详见 [Apprise](apprise.md)。

4. 勾选需要的事件：新设备、离线、IP 变更等。保存后发一条测试通知。

只能填一个普通 Webhook、且无法走 Apprise 时，用固定文案：

```text
https://www.pushplus.plus/send?token=你的token&title=NetAlertX告警&content=请打开NetAlertX查看设备详情
```

第三方 POST 过来的 JSON **不会**自动变成 `title` / `content`。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"NetAlertX 配置测试","content":"token 可用","template":"markdown"}'
```

命令行也可：`apprise -t "测试" -b "正文" "pushplus://你的token"`。

## 常见问题

**保存后测试失败？** 看 NetAlertX 能否访问 apprise-api 和 `www.pushplus.plus`；Docker 网络里不要用 `localhost` 指邻居容器。

**扫描一轮推太多？** 先建立设备白名单，只对「未审批 / 新 MAC」告警。
