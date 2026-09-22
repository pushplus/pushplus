# Prowlarr + pushplus：索引器异常推到微信

> 效果：Prowlarr 健康检查失败、索引器不可用时，通过 Connect 调 pushplus。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- Prowlarr 管理权限

## 配置步骤

1. 打开 Prowlarr → **Settings → Connect** → 点 `+`。
2. 类型选 **Webhook**。Prowlarr 会 POST 自己的 JSON，**不会**自动映射为 `title` / `content`。URL 用固定文案：

```text
https://www.pushplus.plus/send?token=你的token&title=Prowlarr告警&content=请打开Prowlarr查看索引器与健康状态
```

3. 通知条件勾选 **On Health Issue**（以及你需要的 Grab / Application Update）。保存后点 Test。

需要动态正文时，改用 **Custom Script**：脚本里读环境变量再 curl：

```bash
curl -s -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"Prowlarr ${prowlarr_eventtype}\",\"content\":\"${prowlarr_health_issue_message}\",\"template\":\"txt\"}"
```

变量名以当前 Prowlarr 版本文档为准。也可用 Apprise 封装：`pushplus://你的token`，见 [Apprise](apprise.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Prowlarr 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**Test 成功但日常很吵？** 只开 Health Issue；Grab 成功不必推。

**Webhook 只有固定那句？** 这是预期行为。要索引器名字请用 Custom Script 或预处理。
