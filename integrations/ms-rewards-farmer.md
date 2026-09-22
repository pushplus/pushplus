# MS-Rewards-Farmer + pushplus：积分任务结果推到微信

> 效果：每日 Microsoft Rewards 自动任务跑完或失败时，微信收到摘要。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已能跑通的 MS-Rewards-Farmer（或同系列 fork）

## 配置步骤

多数版本用 Apprise 发通知。打开配置文件（常见为 `config.yaml` / `accounts.json` 旁的通知段），启用 Apprise 并填：

```yaml
apprise:
  enabled: true
  notify: all
  urls:
    - "pushplus://你的token"
```

`notify` 若支持 `errors` / `failure`，建议只在失败时推，避免每天成功也占额度。字段名以你所用 fork 的示例配置为准，在仓库里搜 `apprise` 即可。

没有 Apprise 时，在任务脚本末尾自行调用接口：

```bash
curl -s -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"Rewards 任务完成\",\"content\":\"请查看运行日志\",\"template\":\"markdown\"}"
```

把 `PUSHPLUS_TOKEN` 配成环境变量，不要写进 git。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"MS-Rewards-Farmer 配置测试","content":"token 可用","template":"markdown"}'
```

再手动跑一轮任务，确认结束或失败时能收到。

## 常见问题

**跑完没消息？** 确认通知开关已开，且 Apprise URL 是 `pushplus://` 而不是随便一个 Webhook。先用 [Apprise](apprise.md) 命令行测同一条 URL。

**账号多、消息刷屏？** 打开脚本自带的合并推送，或改成只报失败。额度见 [接口限制](/help/limit.md)。
