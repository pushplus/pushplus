# 飞书多维表格 + pushplus：记录变化推到微信

> 效果：多维表格新增一行或关键字段被改后，微信收到你在自动化里插入的字段内容。

用自动化的 **发送 HTTP 请求**。不要把飞书默认 Webhook 包体直接打到 `/send`，那些字段**不会**映射为 `title` / `content`。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 能编辑该多维表格自动化的权限

## 配置步骤

1. 打开多维表格 → 右上角 **自动化** → **创建自动化**。
2. 触发器选 **当记录被创建** 或 **当记录被修改**（可再加「字段等于某值」条件）。
3. 添加步骤 → **发送 HTTP 请求**（有的界面写作「调用 HTTP」）：
   - 请求方法：`POST`
   - URL：`https://www.pushplus.plus/send`
   - 请求头：`Content-Type` = `application/json`
   - 请求体：

```json
{
  "token": "你的token",
  "title": "多维表格有更新",
  "content": "标题：{{记录.标题}} 状态：{{记录.状态}}",
  "template": "markdown"
}
```

4. 用编辑器的 **插入字段** 替换占位符，字段名以你表里的列为准。`content` 必填。
5. token 建议放在自动化的保密变量里。点 **测试**，确认返回 `code` 为 `200`，再启用。

只能填一个 URL 时用 GET 固定文案：

```text
https://www.pushplus.plus/send?token=你的token&title=多维表格有更新&content=请打开飞书多维表格查看
```

完整字段见 [消息接口](/guide/api.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"飞书多维表格 配置测试","content":"token 可用","template":"markdown"}'
```

再在表里新增一行走自动化。

## 常见问题

**测试失败？** 看自动化运行记录的 HTTP 状态；Body 必须是 JSON。额度与网络见 [收不到消息](/help/message.md)、[接口限制](/help/limit.md)。

**每次改一个单元格都推？** 把触发条件收到「状态变为已完成」，不要监听全部字段。
