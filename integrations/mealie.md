# Mealie + pushplus：菜谱与购物清单推到微信

> 效果：新菜谱、购物清单变化等事件发生时，Mealie 通过 Apprise 把通知发到微信。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- Mealie 管理员（能改家庭 / 通知设置）

Mealie 内置 Apprise，不需要自己拼 JSON。

## 配置步骤

1. 打开 Mealie → **设置 → 通知 / Notifiers**（或家庭设置里的通知，文案因版本而异）。
2. 新增 Notifier，URL 填：

```text
pushplus://你的token
```

一对多时：`pushplus://你的token/群组编码`。说明见 [Apprise](apprise.md)。

3. 勾选需要的事件（新菜谱、购物清单等），保存并测试。
4. token 不要写进公开的菜谱导出文件。

没有 Apprise 输入框的旧版本，用自定义 Webhook 固定文案：

```text
https://www.pushplus.plus/send?token=你的token&title=Mealie通知&content=请打开Mealie查看
```

对方 POST 的 JSON **不会**自动映射。完整参数见 [消息接口文档](/guide/api.md)。

## 验证

```bash
pip install apprise
apprise -t "Mealie 配置测试" -b "token 可用" "pushplus://你的token"
```

或：

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Mealie 配置测试","content":"token 可用","template":"markdown"}'
```

返回 `code` 为 `200` 后，再在 Mealie 通知页点测试。

## 常见问题

**测试按钮没反应？** 确认 Mealie 容器能访问 `www.pushplus.plus`；先用上面的 `apprise` 排除 token 问题。

**通知太碎？** 只开清单变更或新菜谱。见 [接口限制](/help/limit.md)。

收不到消息见 [排查说明](/help/message.md)。
