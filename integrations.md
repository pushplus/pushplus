# 软件接入

把常用软件的通知接到 pushplus：站点宕机、任务失败、下载完成、表单提交，都可以推到微信或其他渠道。

先到 [pushplus 官网](https://www.pushplus.plus/push2.html) 扫码登录，拿到 token。不要把 token 写进代码仓库或日志。

## 通用接口

- 请求地址：`https://www.pushplus.plus/send`
- 请求方式：GET / POST
- 成功时返回 JSON 的 `code` 为 `200`
- `title` 可选；`content` 必填

```bash
curl -X POST "https://www.pushplus.plus/send" \
  -H "Content-Type: application/json" \
  -d '{"token":"你的token","title":"配置测试","content":"token 可用","template":"markdown"}'
```

完整参数见 [消息接口文档](/guide/api.md)。收不到消息时先看 [排查说明](/help/message.md) 和 [接口限制](/help/limit.md)。

支持 Apprise 的软件，可直接填：

```text
pushplus://你的token
```

只能填一个 Webhook URL、且无法自定义 JSON 时，用固定文案：

```text
https://www.pushplus.plus/send?token=你的token&title=固定标题&content=请打开原系统查看详情
```

第三方系统 POST 过来的 JSON **不会**自动变成 `title` / `content`。需要动态正文时，用软件自带的 HTTP 请求、脚本里的 curl，或会员 [预处理](/function/pre.md)。

## 接入清单

### 监控告警

- [Uptime Kuma](/integrations/uptime-kuma.md) - 站点宕机与恢复
- [哪吒监控](/integrations/nezha.md) - VPS 告警
- [UptimeRobot](/integrations/uptimerobot.md) - 拨测告警
- [Healthchecks](/integrations/healthchecks.md) - 定时任务没打卡
- [changedetection.io](/integrations/changedetection.md) - 网页变更
- [Grafana](/integrations/grafana.md) - 监控告警
- [Zabbix](/integrations/zabbix.md) - 基础设施告警
- [Datadog](/integrations/datadog.md) - 云监控告警
- [Netdata](/integrations/netdata.md) - 服务器告警
- [Better Stack](/integrations/betterstack.md) - 拨测告警
- [Sentry](/integrations/sentry.md) - 报错告警
- [Elastic](/integrations/elastic.md) - Elastic / Kibana 告警
- [NetAlertX](/integrations/netalertx.md) - 局域网新设备
- [雷池 WAF](/integrations/safeline.md) - 攻击告警

### 面板与运维

- [青龙面板](/integrations/qinglong.md) - 定时任务结果
- [宝塔面板](/integrations/baota.md) - 系统告警
- [群晖 Synology DSM](/integrations/synology.md) - 系统事件
- [Proxmox VE](/integrations/proxmox.md) - 备份与告警
- [ddns-go](/integrations/ddns-go.md) - 公网 IP 变更
- [dockcheck](/integrations/dockcheck.md) - 镜像更新
- [Watchtower](/integrations/watchtower.md) - 容器更新
- [Duplicati](/integrations/duplicati.md) - 备份结果
- [borgmatic](/integrations/borgmatic.md) - 备份结果
- [Mailrise](/integrations/mailrise.md) - 邮件转通知

### 影音下载

- [qBittorrent](/integrations/qbittorrent.md) - 下载完成
- [Transmission](/integrations/transmission.md) - 下载完成
- [Sonarr / Radarr](/integrations/sonarr.md) - 影视入库
- [Lidarr](/integrations/lidarr.md) - 专辑入库
- [Readarr](/integrations/readarr.md) - 电子书入库
- [Prowlarr](/integrations/prowlarr.md) - 索引器异常
- [Bazarr](/integrations/bazarr.md) - 字幕下载
- [Jellyfin](/integrations/jellyfin.md) - 媒体库通知
- [Jellyseerr / Overseerr](/integrations/jellyseerr.md) - 求片通知
- [Tautulli](/integrations/tautulli.md) - Plex 播放事件
- [Audiobookshelf](/integrations/audiobookshelf.md) - 有声书库
- [TubeArchivist](/integrations/tubearchivist.md) - YouTube 归档
- [Pinchflat](/integrations/pinchflat.md) - YouTube 下载
- [FileFlows](/integrations/fileflows.md) - 转码完成
- [Cleanuparr](/integrations/cleanuparr.md) - *arr 队列清理
- [qbit_manage](/integrations/qbit-manage.md) - 种子整理
- [LazyLibrarian](/integrations/lazylibrarian.md) - 电子书入库
- [beets](/integrations/beets.md) - 音乐入库
- [Mealie](/integrations/mealie.md) - 菜谱与购物清单

### DevOps 与代码托管

- [GitHub Actions](/integrations/github-actions.md) - 构建结果
- [GitLab](/integrations/gitlab.md) - 仓库事件与 CI
- [Gitea](/integrations/gitea.md) - 仓库事件
- [Gitee](/integrations/gitee.md) - 仓库事件
- [Jenkins](/integrations/jenkins.md) - 构建结果
- [CircleCI](/integrations/circleci.md) - 构建结果
- [Argo CD](/integrations/argocd.md) - 部署状态
- [Docker Hub](/integrations/dockerhub.md) - 镜像推送
- [Vercel](/integrations/vercel.md) - 部署结果
- [Cloudflare](/integrations/cloudflare.md) - 告警与 Workers

### 自动化

- [Apprise](/integrations/apprise.md) - 通用通知 URL
- [IFTTT](/integrations/ifttt.md) - 自动化转发
- [Zapier](/integrations/zapier.md) - Zap 流程
- [Make](/integrations/make.md) - 场景自动化
- [Microsoft Power Automate](/integrations/power-automate.md) - 办公流程
- [Node-RED](/integrations/nodered.md) - 流程推送
- [Pipedream](/integrations/pipedream.md) - 工作流
- [Activepieces](/integrations/activepieces.md) - 自动化
- [Huginn](/integrations/huginn.md) - 网页 / RSS 监控
- [iOS 快捷指令](/integrations/ios-shortcuts.md) - 手机自动化
- [Tasker](/integrations/tasker.md) - Android 自动化
- [Home Assistant](/integrations/homeassistant.md) - 智能家居
- [SmsForwarder](/integrations/smsforwarder.md) - 短信转发

### 其他

- [MAA 明日方舟助手](/integrations/maa.md) - 任务完成
- [Apache Airflow](/integrations/airflow.md) - DAG 失败
- [Prefect](/integrations/prefect.md) - Flow 失败
- [Plombery](/integrations/plombery.md) - Python 任务调度
- [Robot Framework](/integrations/robot-framework.md) - 测试结果
- [InvenTree](/integrations/inventree.md) - 库存告警
- [Nextcloud](/integrations/nextcloud.md) - 网盘事件
- [Jira](/integrations/jira.md) - 工单变化
- [Notion](/integrations/notion.md) - 数据库更新
- [WordPress](/integrations/wordpress.md) - 评论 / 订单
- [飞书多维表格](/integrations/feishu-bitable.md) - 记录变化
- [Airtable](/integrations/airtable.md) - 记录变化
- [Stripe](/integrations/stripe.md) - 支付事件
- [Shopify](/integrations/shopify.md) - 订单事件
- [Typeform](/integrations/typeform.md) - 表单提交
- [Google Forms](/integrations/google-forms.md) - 表单提交
- [金数据](/integrations/jinshuju.md) - 表单提交
- [Google Apps Script](/integrations/google-apps-script.md) - 脚本事件
- [TradingView](/integrations/tradingview.md) - 行情警报
- [Freqtrade](/integrations/freqtrade.md) - 交易信号
- [聚宽 JoinQuant](/integrations/joinquant.md) - 策略信号
- [ESPHome](/integrations/esphome.md) - 设备事件
- [EMQX](/integrations/emqx.md) - MQTT 告警
- [mqttwarn](/integrations/mqttwarn.md) - MQTT 转通知
- [ThingsBoard](/integrations/thingsboard.md) - IoT 告警
- [Moonraker](/integrations/moonraker.md) - 3D 打印完成
- [Obico](/integrations/obico.md) - 打印失败告警
- [Speedtest Tracker](/integrations/speedtest-tracker.md) - 网速异常
- [The Lounge](/integrations/thelounge.md) - IRC 高亮 / 私信
- [BirdNET-Pi](/integrations/birdnet-pi.md) - 鸟鸣识别
- [camply](/integrations/camply.md) - 营地空位
- [tgtg-scanner](/integrations/tgtg-scanner.md) - 剩菜余量
- [MS-Rewards-Farmer](/integrations/ms-rewards-farmer.md) - 积分任务
- [free-games-claimer](/integrations/free-games-claimer.md) - 领游戏结果
- [Embykeeper](/integrations/embykeeper.md) - 签到保号
- [Cyberdrop-DL](/integrations/cyberdrop-dl.md) - 批量下载
- [unifi-protect-backup](/integrations/unifi-protect-backup.md) - 录像备份
- [Local Deep Research](/integrations/local-deep-research.md) - AI 研究完成
- [mcp-server-notify](/integrations/mcp-server-notify.md) - MCP 任务完成

### AI Agent 与工具

- [AMP（Sourcegraph）](/integrations/amp.md) - 任务结束通知
- [Antigravity（Google）](/integrations/antigravity.md) - 任务结束通知
- [Claude Code](/integrations/claude-code.md) - 任务结束通知
- [Cline](/integrations/cline.md) - 任务结束通知
- [腾讯 CodeBuddy](/integrations/codebuddy.md) - 任务结束通知
- [OpenAI Codex CLI](/integrations/codex.md) - 任务结束通知
- [扣子](/integrations/coze.md) - 工作流结束通知
- [Cursor](/integrations/cursor.md) - Agent 任务结束通知
- [Devin Desktop](/integrations/devin.md) - 任务结束通知
- [Dify](/integrations/dify.md) - 工作流结束通知
- [Droid（Factory）](/integrations/droid.md) - 任务结束通知
- [FastGPT](/integrations/fastgpt.md) - 工作流结束通知
- [Gemini CLI](/integrations/gemini-cli.md) - 任务结束通知
- [GitHub Copilot（VS Code）](/integrations/github-copilot.md) - Agent 任务结束通知
- [Goose](/integrations/goose.md) - 任务结束通知
- [Kilo Code](/integrations/kilo-code.md) - 任务结束通知
- [Kiro CLI](/integrations/kiro.md) - 任务结束通知
- [n8n](/integrations/n8n.md) - 工作流成功或失败
- [Nous Research Agent](/integrations/nous.md) - 任务结束通知
- [OpenClaw](/integrations/openclaw.md) - Skill 任务通知
- [OpenCode](/integrations/opencode.md) - 任务结束通知
- [Qoder](/integrations/qoder.md) - 任务结束通知
- [Roo Code](/integrations/roo-code.md) - 任务结束通知
- [通义灵码](/integrations/tongyi.md) - 任务结束通知
- [Trae](/integrations/trae.md) - 任务结束通知
- [VS Code（Agent 模式）](/integrations/vscode-agent.md) - Agent 任务结束通知
- [Zed](/integrations/zed.md) - 任务结束通知
