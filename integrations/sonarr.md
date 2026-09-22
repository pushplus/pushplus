# Sonarr / Radarr + pushplus：影视入库推到微信

> 效果：剧集 / 电影抓取或入库时，通过 Connect Webhook、Custom Script 或 Apprise 调 pushplus。

## 前置条件

- 一个 pushplus token（[官网扫码获取](https://www.pushplus.plus/push2.html)）
- Sonarr 或 Radarr 的管理权限（两者 Connect 界面相同）

## 配置步骤

1. **Settings → Connect** → `+` → **Webhook**。
2. 它们会 POST 自己的 JSON，**不会**自动映射字段。固定文案 URL：

```text
https://www.pushplus.plus/send?token=你的token&title=Sonarr通知&content=请打开Sonarr或Radarr查看队列
```

Radarr 把标题换成 `Radarr通知` 即可。勾选 On Import；故障再开 On Health Issue。Test 保存。

3. 需要片名时用 **Custom Script**：

```bash
curl -s -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d "{\"token\":\"$PUSHPLUS_TOKEN\",\"title\":\"入库 ${sonarr_eventtype}\",\"content\":\"${sonarr_series_title} S${sonarr_episodefile_seasonnumber}E${sonarr_episodefile_episodenumbers}\",\"template\":\"txt\"}"
```

Radarr 对应 `radarr_movie_title` 等变量，以官网 Connect 文档为准。

4. 已有 Apprise 时，通知 URL 填 `pushplus://你的token`，见 [Apprise](apprise.md)。

## 验证

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"Sonarr 配置测试","content":"token 可用","template":"markdown"}'
```

## 常见问题

**每集抓取都推？** 关掉 On Grab，只留 On Import / On Upgrade。

**Webhook 没有剧名？** 预期行为。用脚本、Apprise 或 [预处理](/function/pre.md)。
