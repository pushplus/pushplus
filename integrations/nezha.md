# 哪吒监控 + pushplus：VPS 告警推到微信

> 效果：哪吒监控发现主机离线、流量或负载异常时，微信收到告警。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已部署的哪吒监控（Dashboard + Agent）

## 配置步骤

1. 打开哪吒 Dashboard → 通知 / 告警渠道（具体菜单以你的版本为准，常见在「通知方式」或「Alarm」）。
2. 新增通知，类型选 Webhook 或自定义 HTTP。
3. 若支持自定义 JSON：
   - URL：`https://www.pushplus.plus/send`
   - Method：`POST`
   - Body：

```json
{
  "token": "你的token",
  "title": "哪吒监控告警",
  "content": "{{.Name}} {{.Message}}",
  "template": "markdown"
}
```

字段名以哪吒模板语法为准，把主机名、告警内容拼进 `content`。

4. 若只能填一个 URL，用固定文案：

```text
https://www.pushplus.plus/send?token=你的token&title=哪吒监控告警&content=请打开哪吒查看详情
```

5. 在告警规则里勾选该通知，保存后点测试。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"哪吒配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**只有固定文案、没有主机名？** 哪吒必须支持自定义请求体才能带动态字段；否则用 Webhook + 会员 [预处理](/function/pre.md)，或升级到支持 HTTP Body 的版本。

**告警太密？** 在哪吒规则里加持续时长、冷却时间，只对关键主机开启。
