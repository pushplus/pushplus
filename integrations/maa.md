# MAA + pushplus：明日方舟助手任务完成通知

> 效果：MAA 一轮作战 / 基建 / 任务结束时，微信收到提醒，不用守在电脑旁。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- 已安装 MAA（明日方舟助手），能改连接设置或通知

不要把 token 写进分享出去的配置备份。

## 配置步骤

打开 MAA **设置**，先看 **连接设置 / 通知 / 外部通知**（文案因版本而异）。

1. 如果通知类型里能直接看到 **pushplus**，选它，把 token 粘贴进去，点测试后保存。
2. 如果只有 HTTP / Webhook / 自定义请求：
   - URL：`https://www.pushplus.plus/send`
   - 方法：`POST`
   - `Content-Type`：`application/json`
   - 请求体：

```json
{
  "token": "你的token",
  "title": "MAA 任务结束",
  "content": "请打开 MAA 查看日志",
  "template": "markdown"
}
```

3. 以上都没有时，用「任务结束后执行脚本」（连接设置或启动设置里）：

```bash
curl -s -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"你的token\",\"title\":\"MAA 任务结束\",\"content\":\"请打开 MAA 查看结果\",\"template\":\"markdown\"}"
```

Windows 可把上面命令保存为 `.bat` / `.ps1` 再填路径。`content` 不能为空。完整参数见 [消息接口文档](/guide/api.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"MAA 配置测试","content":"token 可用","template":"markdown"}'
```

返回 `code` 为 `200` 后，跑一个最短任务或点通知测试。

## 常见问题

**每小步都推？** 只在整轮任务结束时通知，不要挂在单次作战回调上。见 [接口限制](/help/limit.md)。

**脚本闪退看不到错误？** 先在本机终端跑同一条 curl，确认能访问 `www.pushplus.plus`。

收不到消息见 [排查说明](/help/message.md)。
