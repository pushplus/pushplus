# Uptime Kuma + pushplus：站点宕机，微信立刻告警

> 效果：Uptime Kuma 监控的站点宕机或恢复时，微信收到告警。Uptime Kuma 内置 pushplus 通知类型，不用写代码。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已部署的 Uptime Kuma

## 配置步骤

1. 打开 Uptime Kuma → 右上角头像 → **设置** → **通知**，点击**设置通知**。
2. 通知类型选择 **pushplus**，易记名称随意填（如「微信告警」）。
3. 在 token 字段粘贴你的 token，点击**测试**。微信应立刻收到测试消息，然后**保存**。
4. 回到监控项（或新建监控项），在**通知**区域勾选刚创建的通知。宕机（Down）与恢复（Up）都会推送。

先验证 token 本身可用：

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Uptime Kuma 配置测试","content":"token 可用","template":"markdown"}'
```

返回 JSON 的 `code` 为 `200`，且手机收到消息，说明 token 没问题。

## 常见问题

**点「测试」没收到消息？** 先用上面的 curl 验证 token；再看当天额度是否用完，以及服务器能否访问 `www.pushplus.plus`。完整排查见 [收不到消息](/help/message.md)。

**监控项很多，怕刷屏？** 只给核心站点开通知；在监控项里调大**重试次数**再告警，避免网络抖动误报。

**没有 pushplus 通知类型？** 升级 Uptime Kuma 后再试。也可以在通知类型里选 Apprise，填 `pushplus://你的token`，见 [Apprise](apprise.md)。
