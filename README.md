# loon-rules

把 18 个 Loon 订阅清洗、去重、合并后的规则集（全量审计 44,409 行 → 36,766 条）。

生成日期：2026-12-22

## 文件

| 文件 | 条数 | 策略 | 来源 |
|---|---:|---|---|
| `ads.list` | 3548 | REJECT | 秋风去广告 + rejectAd（去重、去掉无效行） |
| `direct-domain.list` | 3730 | DIRECT | China.lsr + DouYin |
| `direct-ip.list` | 20628 | DIRECT | ChinaIPs.lsr + ChinaASN.list + REGION_SPLITTER |
| `ai.list` | 636 | AI工具 | AIGC.list + AI.lsr |
| `github.list` | 31 | GitHub | GitHub.lsr + api.github.com |
| `tiktok.list` | 27 | TikTok | TikTok.list |
| `youtube.list` | 14 | 油管视频 | YouTube.list |
| `telegram.list` | 13 | 电报消息 | Telegram.list |
| `twitter.list` | 31 | 电报消息 | Twitter.lsr |
| `paypal.list` | 248 | 默认代理 | PayPal.lsr |
| `proxy.list` | 7860 | 默认代理 | Proxy.lsr + ProxyGFW + ProxyMedia |

## 相比原订阅的改动

- 跨表去重：按下面的顺序，先出现的列表“赢”，后面的重复键删掉（例如 chatgpt.com 保留在 ai.list，从 proxy.list 删掉）
- 表内重复：Proxy 合并后去掉了 6966 条重复
- 删掉无效行：`[Rule]`、`DOMAIN-WILDCARD`（Loon 不支持）、`pagespeed-mod`
- 删掉 TLD 级规则：`DOMAIN-SUFFIX,hk/jp/kr/sg/tw/uk/us/ca/eu/gle/goog/google`
- 放行 5 个被广告表误伤的国内服务：baidustatic.com / iciba.com / qiyukf.com / getui.com / docer.com
- `api.github.com` 从 ai 移到 github
- `ads-twitter.com` 归 REJECT
- PayPal 不再走「美国故障转移」

## 用法（Loon → 配置 → [Remote Rule]）

按顺序放（**顺序必须保持**，先匹配先赢）：

```
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/ads.list, policy=REJECT, tag=MR-ads, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/direct-domain.list, policy=DIRECT, tag=MR-direct-domain, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/direct-ip.list, policy=DIRECT, tag=MR-direct-ip, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/ai.list, policy=AI工具, tag=MR-ai, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/github.list, policy=GitHub, tag=MR-github, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/tiktok.list, policy=TikTok, tag=MR-tiktok, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/youtube.list, policy=油管视频, tag=MR-youtube, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/telegram.list, policy=电报消息, tag=MR-telegram, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/twitter.list, policy=电报消息, tag=MR-twitter, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/paypal.list, policy=默认代理, tag=MR-paypal, enabled=true
https://raw.githubusercontent.com/MrAcT-Cat/loon-rules/main/proxy.list, policy=默认代理, tag=MR-proxy, enabled=true
```

## 重新生成

见会话里的 `build_loon_rules.py`（源文件需先按审计步骤下载到 /tmp/rules）。
