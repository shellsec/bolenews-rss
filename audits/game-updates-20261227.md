# 波乐 · 游戏更新精选验收记录

2026-12-27 UTC 在 Windows 主机直接 GET 各站公开 RSS，再将同一批响应送入客户端解析器。只记录统计，不上传第三方原文、图片、游戏文件或原始响应。公开订阅只作为个人阅读入口，未取得再分发许可。媒体来源使用 community 标记，官方发布渠道使用 upstream。游戏名称、官方博客及图片权利归原权利人。

[订阅地址](https://raw.githubusercontent.com/shellsec/bolenews-rss/master/catalogs/game-updates.json) · [机器可读记录](game-updates-20261227.json)

15 项均为 RSS 2.0，HTTP 200。195 条记录，标题、有效原文链接、日期及摘要各 195 条，去重后仍有 195 条。70 条含出版者在源内提供的正文，其余 125 条以摘要显示，38 条命中原生游戏更新规则。所有源默认关闭。滚动 7 日以每个请求时刻前 168 小时计算，日期为条目发布时间，不代表游戏更新实际生效日。

| 来源及原址 | 语言 | 最新 UTC | 7 日 | 总数 | 标题 | 摘要 | 源内正文 | 图片线索 | 原生封面 | 源内重复 |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [Perfectly Nintendo · 游戏更新](https://www.perfectly-nintendo.com/category/updates/feed/) | en | 2026-12-25 08:45 | 20 | 20 | 20 | 20 | 0 | 0 | 0 | 0 |
| [Nintendo Life · eShop 欧美促销](https://www.nintendolife.com/feeds/latest/tags/sales) | en | 2026-12-22 19:30 | 2 | 25 | 25 | 25 | 0 | 25 | 25 | 0 |
| [Gamereactor 中国 · 综合游戏新闻](https://www.gamereactor.cn/feed/) | zh-Hant | 2026-12-27 01:50 | 10 | 10 | 10 | 10 | 10 | 0 | 0 | 0 |
| [PlayStation Plus · 繁中](https://blog.zh-hant.playstation.com/category/ps-plus/feed/) | zh-Hant | 2026-12-22 02:06 | 1 | 10 | 10 | 10 | 10 | 9 | 9 | 0 |
| [PlayStation Store · 繁中](https://blog.zh-hant.playstation.com/category/ps-store/feed/) | zh-Hant | 2026-12-22 01:29 | 1 | 10 | 10 | 10 | 10 | 4 | 4 | 0 |
| [PlayStation · PS4 繁中](https://blog.zh-hant.playstation.com/category/ps4/feed/) | zh-Hant | 2026-12-22 01:29 | 1 | 10 | 10 | 10 | 10 | 8 | 8 | 0 |
| [PlayStation Plus · English](https://blog.playstation.com/tag/playstation-plus/feed/) | en | 2026-12-15 12:00 | 0 | 10 | 10 | 10 | 10 | 10 | 10 | 0 |
| [Microsoft Flight Simulator · 公告与服务状态](https://forums.flightsimulator.com/c/official/news-and-announcements/141.rss) | en | 2026-12-22 11:52 | 1 | 25 | 25 | 25 | 0 | 22 | 11 | 0 |
| [Age of Empires · 系列动态](https://www.ageofempires.com/feed/) | en | 2026-12-07 22:10 | 0 | 5 | 5 | 5 | 5 | 5 | 5 | 0 |
| [Steam Deck / SteamOS · 正式与测试频道](https://store.steampowered.com/feeds/news/app/1675200/?l=schinese) | zh-Hans | 2026-12-21 21:57 | 2 | 10 | 10 | 10 | 0 | 0 | 0 | 0 |
| [Warframe · Steam 动态](https://store.steampowered.com/feeds/news/app/230410/?l=schinese) | zh-Hans | 2026-12-24 19:02 | 2 | 10 | 10 | 10 | 0 | 10 | 10 | 0 |
| [Among Us · 官方动态](https://www.innersloth.com/category/among-us/feed/) | en | 2026-12-11 20:45 | 0 | 5 | 5 | 5 | 5 | 5 | 5 | 0 |
| [Mini Motorways · 工作室动态](https://dinopoloclub.com/category/mini-motorways/feed/) | en | 2026-12-01 01:38 | 0 | 10 | 10 | 10 | 10 | 1 | 1 | 0 |
| [Google Play · 游戏与商店动态](https://blog.google/products-and-platforms/platforms/google-play/rss/) | en | 2026-12-17 17:00 | 0 | 20 | 20 | 20 | 0 | 20 | 20 | 0 |
| [Old School RuneScape · 游戏动态](https://secure.runescape.com/m=news/latest_news.rss?oldschool=true) | en | 2026-12-24 00:00 | 2 | 15 | 15 | 15 | 0 | 15 | 15 | 0 |

## 适用范围

- 「订阅管理 → 添加订阅 → 游戏更新精选」导入后，在子源列表中开启需要的来源。没有该入口的版本可粘贴上方原始 JSON 地址。已有主目录和平台目录无需删除或重加。单个目录最多 64 项，自定义目录合计 256 项，添加精选前需留出 15 项容量。现有九个目录的项目数不变。
- 图片线索统计 RSS 内 HTML、媒体标签或附件提供图像地址的条目。封面统计原生端启用配图后解析的地址，已排除表情路径。未下载图片，不保证图床可用。正文仅计 content:encoded，图片说明和富文本摘要不充当全文。
- PS 分类与已有总源可能重叠，表中重复按本次新源的原文链接计算。PS Plus 与 eShop 促销分区，活动范围请看原文。Nintendo 更新源也含少量移动游戏，逐条识别平台。Nintendo Life 指南类折扣也保留资源发现分类。
- Steam 的简中入口含英文回退。Steam Deck 含测试与正式渠道。Warframe 仅标 Steam PC。微软模拟飞行包含服务公告。Google Play 含非游戏应用及商店资讯。Mini Motorways 为单款工作室动态。RuneScape 源按声明的 ISO-8859-1 解码。
- 本轮未纳入返回 403 的 Xbox Wire 候选、返回 404 的 Apple Arcade 专题及停更 Vita 专题。既有订阅与授权状态保持原样。公开地址可发生变化，单次成功不作长期可用承诺。
- 三份旧目录的存量源说明移入已有说明字段，保留停更标识、名称、地址和开关。适配旧版严格字段检查。没有向主目录额外加入新域名。
- 原生桌面、Android 宿主 JNI 与 Web 网关使用相同响应回放。测试没有替代实体主机、手机或不同地区网络验收。
