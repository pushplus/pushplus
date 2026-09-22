# Activepieces + pushplus：工作流跑完推到微信

> 效果：Flow 触发或某一步成功后，按你拼好的字段向 pushplus 发一条 JSON，微信立刻收到通知。

Activepieces 没有内置 pushplus 组件，用自带的 HTTP 步骤即可。第三方 Webhook 原样 JSON **不会**自动变成 `title` / `content`，必须在这一步自己组包。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 能编辑 Flow 的 Activepieces 项目

## 配置步骤

1. 打开 **Flows** → **Create Flow**（或编辑已有 Flow），配好触发器（Webhook、定时、表格等）。
2. 点击 **+** → 搜索 **HTTP** → 选择 **Send HTTP Request**。
3. 填写：
   - Method：`POST`
   - URL：`https://www.pushplus.plus/send`
   - Headers：`Content-Type` = `application/json`
   - Body Type：`JSON`，内容：

```json
{
  "token": "你的token",
  "title": "Activepieces 通知",
  "content": "{{trigger.data}}",
  "template": "markdown"
}
```

4. 用左侧步骤输出替换 `content`（`content` 必填，不能空）。token 建议放进 **Connections / Secret**，不要写进公开 Flow。
5. 点 **Test Step**，确认返回 JSON 的 `code` 为 `200`，再 **Publish**。

只能填一个 URL、且不能自定义 Body 时，改用 GET 固定文案：

```text
https://www.pushplus.plus/send?token=你的token&title=Activepieces通知&content=请打开Activepieces查看
```

完整字段见 [消息接口](/guide/api.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Activepieces 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**Test 成功但微信没消息？** 看当天额度与网络，见 [收不到消息](/help/message.md) 和 [接口限制](/help/limit.md)。

**正文是整段 JSON？** 那是你把上游对象直接塞进了 `content`。先用 Activepieces 的字段选择器取出需要的键。
