# free-games-claimer + pushplus：领游戏结果推到微信

> 效果：自动领取商店免费游戏结束后，微信收到成功或失败摘要。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已能跑通 free-games-claimer（本机或容器）

## 配置步骤

### 方式一：Apprise URL（推荐）

项目若支持 Apprise / `NOTIFY` 一类通知地址，填：

```text
pushplus://你的token
```

一对多时带上群组编码：`pushplus://你的token/群组编码`。应用给出的标题和正文会映射为 pushplus 的 `title` / `content`。详见 [Apprise](apprise.md)。

把 token 放进环境变量或本地配置，不要写进公开仓库。

### 方式二：任务结束 curl

没有 Apprise 入口时，在领取脚本之后追加：

```bash
curl -s -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"领游戏结束","content":"请打开日志查看领取结果","template":"markdown"}'
```

定时任务里可以按退出码分支，只在失败时推送。完整参数见 [消息接口文档](/guide/api.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"free-games-claimer 配置测试","content":"token 可用","template":"markdown"}'
```

返回 `code` 为 `200` 后再手动跑一轮领取。

## 常见问题

**商店没游戏可领也推？** 在脚本侧判断「有领取动作」再通知，或只推失败。

**容器里 curl / Apprise 失败？** 确认出网能访问 `www.pushplus.plus`。

**怕刷屏？** 每周领取次数有限，仍建议失败才推。额度见 [接口限制](/help/limit.md)。

收不到消息见 [排查说明](/help/message.md)。
