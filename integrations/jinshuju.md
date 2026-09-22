# 金数据 + pushplus：表单提交推到微信

> 效果：金数据表单有新提交时，微信收到通知。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 该表单的编辑权限（能配置数据推送 / Webhook）

金数据默认推送的字段 JSON **不会**自动变成 `title` / `content`。

## 配置步骤

1. 打开表单 → **设置 → 数据推送 / Webhook**（名称因套餐而异）。
2. 若支持自定义请求体，URL 填 `https://www.pushplus.plus/send`，方法 `POST`，`Content-Type` 为 `application/json`：

```json
{
  "token": "你的token",
  "title": "金数据有新提交",
  "content": "请打开金数据查看答卷",
  "template": "markdown"
}
```

把金数据提供的字段占位符拼进 `content`（以表单里实际字段名为准），但拼完不能为空。

3. 不能自定义 JSON 时，推送 URL 用固定文案：

```text
https://www.pushplus.plus/send?token=你的token&title=金数据有新提交&content=请打开金数据查看
```

4. 只勾「新提交」，保存。token 不要写进对外分享的表单说明。

需要把原始推送 JSON 转成正文时，可用会员 [预处理](/function/pre.md)。完整参数见 [消息接口文档](/guide/api.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"金数据配置测试","content":"token 可用","template":"markdown"}'
```

返回 `code` 为 `200` 后，预览表单再提交一条测试。

## 常见问题

**推送成功但没有题目内容？** 对方原始 JSON 不会入正文。要动态字段必须自定义 body 或预处理。

**重复推送？** 关闭「修改答卷也推送」，只留新提交。见 [接口限制](/help/limit.md)。

收不到消息见 [排查说明](/help/message.md)。
