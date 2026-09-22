# Nextcloud + pushplus：网盘事件推到微信

> 效果：文件上传、分享、评论等 Flow 触发后，通过 Webhook 调 pushplus。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- Nextcloud 管理或个人 Flow / 自动化权限

## 配置步骤

1. 打开 Nextcloud → **设置 → Flow / 自动化**（部分版本在「管理工作流」）。
2. 新增流程：触发器选你需要的事件（文件创建、标签、评论等）。
3. 动作选 **Webhook** 或「发送 HTTP 请求」。

若动作允许自定义 Method 和 JSON：

- URL：`https://www.pushplus.plus/send`
- Method：`POST`
- Header：`Content-Type: application/json`
- Body：

```json
{
  "token": "你的token",
  "title": "Nextcloud 通知",
  "content": "有新的网盘事件，请打开 Nextcloud 查看",
  "template": "txt"
}
```

把 `content` 换成 Flow 提供的文件名、路径等占位符（以你版本的变量列表为准）。

4. 只能填一个 URL、不能改报文时：

```text
https://www.pushplus.plus/send?token=你的token&title=Nextcloud通知&content=请打开Nextcloud查看详情
```

Nextcloud POST 的 JSON **不会**自动变成 `content`。需要完整动态正文时，用可自定义 body 的 HTTP 动作，或会员 [预处理](/function/pre.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Nextcloud 配置测试","content":"token 可用","template":"markdown"}'
```

再上传一个测试文件触发 Flow。

## 常见问题

**找不到 Flow？** 确认已启用工作流相关应用；入口在「设置」里搜 Flow / Webhook。

**每次同步都推？** 收窄触发器（指定文件夹、标签），不要对全部文件变更开火。
