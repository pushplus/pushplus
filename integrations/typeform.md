# Typeform + pushplus：表单提交推到微信

> 效果：有人提交 Typeform 后，微信收到一条提醒。Typeform Webhook 会 POST 自己的 `form_response` JSON，不会自动映射为 pushplus 字段。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- Typeform 表单的 Connect / 集成权限

## 配置步骤

### 方式一：Webhook 固定文案

1. 打开表单 → **Connect → Webhooks**，添加 endpoint。
2. URL 填：

```text
https://www.pushplus.plus/send?token=你的token&title=Typeform有新提交&content=请打开Typeform查看答卷
```

3. 保存并发送一条测试提交。对方 POST 的答卷 JSON 不会成为 `content`。

### 方式二：自动化里 HTTP POST JSON

要在正文里带上某几题的答案，用 Zapier / Make 等接到 Typeform，再 HTTP POST：

```json
{
  "token": "你的token",
  "title": "Typeform 新提交",
  "content": "把触发器里的题目字段映射到这里",
  "template": "txt"
}
```

请求地址：`https://www.pushplus.plus/send`，`Content-Type` 为 `application/json`。步骤见 [Zapier](zapier.md)。

会员也可用 [预处理](/function/pre.md) 解析 Typeform 原始 body。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Typeform 配置测试","content":"token 可用","template":"markdown"}'
```

返回 JSON 的 `code` 为 `200` 后，再在 Webhook 面板发 Test 或真实提交一次。

## 常见问题

**收到了但没有答案内容？** 直连就是固定文案。动态字段走方式二或预处理。

**重复推送？** 不要同时开多个指向同一 token 的 Webhook；Typeform 重试失败请求时也会再打一次。

**token 写在 URL 里？** 不要把完整 URL 发到公开文档或截图。能用自动化平台的私密字段就不要明文贴在表单描述里。
