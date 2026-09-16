# 新消息ClawBot渠道使用说明

## 引言
　&emsp;&emsp;中国移动「新消息」在 5G 消息中提供了「新消息ClawBot」应用号。pushplus 对接该通道后，可以把消息以短信形式免费推送到中国移动手机，适合需要强提醒、不依赖微信的场景。发送渠道(channel)参数填写 `cmcc`。

　&emsp;&emsp;本教程按 [PC 官网](https://www.pushplus.plus) 的操作路径编写。绑定入口在个人中心的渠道配置，发送可在「一对一消息」页面直接试一试。

## 效果展示
绑定并发送成功后，手机会在 5G 消息的「新消息ClawBot」应用号中收到推送，示意如下：

![手机5G消息中收到pushplus推送的示意](../images/cmcc-5.png)

## 操作流程

### 第一步：获取 Channel API Key

**<font color="red">可以直接用短信发送“绑定龙虾”到12520098，回复短信里面点击“立
即授权”按钮</font>**

1. 确认当前手机卡为中国移动号码。
2. 打开系统短信，进入「5G消息 / 新消息」。
   
![进入「5G消息 / 新消息」](../images/cmcc-b1.png)

3. 搜索并打开「新消息ClawBot」应用号。尚未开通 5G 消息时，可按手机提示开通。

![搜索并打开「新消息ClawBot」应用号](../images/cmcc-b2.png)

![搜索并打开「新消息ClawBot」应用号](../images/cmcc-b3.png)
 
4. 在应用号中复制 Channel API Key。合法 Key 以 `ak_` 或 `app_` 开头，请完整复制，不要带空格或短信前后缀。

![在应用号中复制 Channel API Key](../images/cmcc-b4.png)

### 第二步：在 PC 站绑定
登录 [pushplus 官网](https://www.pushplus.plus)，进入 **个人中心 → 渠道配置 → 新消息ClawBot**。未绑定时报如下空状态：

![个人中心渠道配置中尚未绑定新消息ClawBot](../images/cmcc-1.png)

点击「立即绑定」，把上一步复制的 API Key 粘贴进去，再点「保存绑定」。

![在PC站填写新消息ClawBot的API Key](../images/cmcc-2.png)

绑定成功后，页面会显示脱敏后的 API Key 和绑定时间：

![新消息ClawBot绑定成功后的状态](../images/cmcc-3.png)

可先点「发送测试消息」，手机应用号里应收到 `pushplus 测试消息`。确认能收到后，即可用接口或官网页面正式推送。

### 第三步：在官网发送一条消息
打开 [一对一消息](https://www.pushplus.plus/push1.html)，在「试一试」中填写标题和内容，消息模板建议选 `txt`，发送渠道选「新消息ClawBot」，点击「发送消息」。

![PC站一对一消息页面选择新消息ClawBot发送](../images/cmcc-4.png)

一对多、好友消息同样把发送渠道选成「新消息ClawBot」。接收方也必须各自完成绑定，否则该用户收不到。

## 接口请求示例
- 请求地址：https://www.pushplus.plus/send/{token}
- 请求方式：POST
- 请求内容：

```
{
    "token":"{token}",
    "title":"消息标题",
    "content":"消息正文内容",
    "channel":"cmcc",
    "template":"txt"
}
```

- 说明：
1. 渠道值使用 `cmcc`，不需要填写 `option`。
2. 支持一对一、一对多和好友消息。一对多填 `topic`，好友消息填 `to`，二者不要同时使用。
3. 建议 `template` 使用 `txt`，正文会尽量完整展示；其他模板会转成纯文本摘要，详情需点击消息中的链接查看。
