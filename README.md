# Karing 风格分流规则 (mihomo / MiSub)

按 Karing 的分流组思路做的 mihomo 分流模板, 供 MiSub 直接拉取。

## 分组顺序 (自上而下, 第一条命中)

1. 🎯 全球直连 — 绕过局域网域名/局域网IP、绕过中国公共DNS域名/IP (阿里/腾讯/114/百度/360)
2. 🚫 阻断UDP443 — QUIC 迫使回退 TCP, 分组里可切到节点选择放行
3. 🛑 广告拦截 — BanAD / category-ads-all
3. 🤖 AI服务 — OpenAI / Claude / Gemini 等
4. 📺 流媒体 — YouTube / Netflix / Spotify / Twitch / 国外媒体
5. 💬 社交通讯 — Telegram / Twitter(X) / Facebook / Instagram / Discord / WhatsApp
6. 👨‍💻 开发服务 — GitHub / GitLab
7. 🍎 苹果服务 / Ⓜ️ 微软服务 — 默认直连, 可在分组里切换
8. 🎯 全球直连 — 国内域名 (ChinaDomain / geosite:cn / google-cn)
9. 🚀 节点选择 — 海外域名 (ProxyGFWlist / geolocation-!cn)
10. 🎯 全球直连 — 国内 IP (ChinaIp / geoip:cn)
11. 🚀 节点选择 — 国外 IP (GEOIP,!CN, 非 CN 的 IP 全部代理)
12. 🐟 漏网之鱼 — 未命中兜底, 默认走节点选择

另有 ♻️ 自动选择 (url-test) 供各分组选用。

## 用法

### MiSub 规则模板 (推荐)

在 MiSub 的规则模板 / 外部配置里填 INI 的 raw 链接:

```
https://raw.githubusercontent.com/bejust/karing-mihomo-rules/main/karing-mihomo.ini
```

### MiSub 远端模板 (mihomo YAML)

在 MiSub 的远端模板 (transformConfig) 里填 YAML 的 raw 链接, `<%proxies%>` 会被替换成你的节点:

```
https://raw.githubusercontent.com/bejust/karing-mihomo-rules/main/karing-mihomo.yaml
```

YAML 版规则集来自 MetaCubeX/meta-rules-dat 的 .mrs 文件, 每天自动更新;
INI 版规则集来自 ACL4SSR 的 .list 文件。

## 说明

- 广告拦截误杀时, 把 🛑 广告拦截 分组切到 DIRECT 即可, 不用改规则。
- 苹果/微软默认直连; OneDrive/Copilot 异常时把 Ⓜ️ 微软服务 切到节点选择。
- 仓库里不含任何节点/订阅信息, 只有分流规则。
