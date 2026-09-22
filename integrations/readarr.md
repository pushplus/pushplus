# Readarr + pushplus：电子书入库推到微信

> 效果：Readarr 抓取、导入或健康检查失败时，通过 Connect Webhook 或脚本调 pushplus。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- Readarr 管理权限

## 配置步骤

1. 打开 Readarr → **Settings → Connect** → `+`。
2. 选 **Webhook**。Readarr POST 的 JSON **不会**自动变成正文。URL 填：

```text
https://www.pushplus.plus/send?token=你的token&title=Readarr通知&content=请打开Readarr查看图书与队列
```

3. 勾选 On Grab、On Import、On Health Issue 等。入库提醒建议只开 Import；故障只开 Health Issue。保存后 Test。

动态书名用 **Custom Script**，在脚本里 curl：

```bash
curl -s -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"Readarr ${readarr_eventtype}\",\"content\":\"${readarr_author_name} ${readarr_book_title}\",\"template\":\"txt\"}"
```

环境变量名以当前 Readarr 文档为准。也可经 Apprise：`pushplus://你的token`，见 [Apprise](apprise.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Readarr 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**Webhook 只有固定句？** 预期如此。要书名请用 Custom Script、中转或 [预处理](/function/pre.md)。

**和 Sonarr 一样吵？** 关掉 Grab，只留 Import 与 Health。
