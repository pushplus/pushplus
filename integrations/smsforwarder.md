# SmsForwarder + pushplus：短信 / 验证码转发到微信

> 效果：安卓手机收到短信后，内容转发到微信。请使用 pushplus 专供版，不要用其他渠道的「短信转发器」。

完整安装包、权限、规则和效果图见 [使用 pushplus 接收短信内容](/extend/smsforward.md)。

## 前置条件

- 安卓手机（无需 root）
- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）

## 配置步骤

1. 安装 **SmsForwarder pushplus（推送加）专供版**。
   - Github：[https://github.com/perk-net/SmsForwarder](https://github.com/perk-net/SmsForwarder)
   - Gitee：[https://gitee.com/pushplus/SmsForwarder](https://gitee.com/pushplus/SmsForwarder)
2. 打开应用，按提示授予短信、通知等权限，并加入电池优化白名单。
3. 在发送通道里填写 pushplus token，发送一条测试短信或点测试。
4. 按需配置转发规则（验证码、银行、指定号码等），避免把所有短信都推过来。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"SmsForwarder 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**一定要用专供版。** 普通「短信转发器」的通道字段和专供版不一致，按本文档会配不上。

**收不到？** 先看手机是否拦截后台、权限是否被收回，再按 [收不到消息](/help/message.md) 查 token 与额度。
