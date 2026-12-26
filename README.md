# Mihomo-file

Mihomo / Clash Verge rule sets, audited and pinned. Upstream updates are
reviewed before syncing — nothing auto-updates into this repo.

## 国内域名直连集

`rules/china-clash.yaml` — China 国内域名直连集（blackmatrix7 China 托管版，classical yaml，约 3700 条），引用 `RULE-SET,china,DIRECT` 放在 MATCH 前。provider 示例：

```yaml
rule-providers:
  china:
    type: http
    behavior: classical
    format: yaml
    url: https://cdn.jsdelivr.net/gh/YRSS-coder/Mihomo-file@main/rules/china-clash.yaml
    path: ./rules/china-clash.yaml
    interval: 86400
```

## 广告拦截规则集

`rules/adblock-mihomo.list` — 约 3060 条（合并 AWAvenue 后）（去重去冗余后）广告拦截规则（classical 格式，
每行不带策略），源自 Loon/Surge 合并规则集，过滤 mihomo 不支持的
URL-REGEX / USER-AGENT 类型。

在 mihomo / Clash Verge 配置里引用：

```yaml
rule-providers:
  adblock:
    type: http
    behavior: classical
    format: text
    url: https://raw.githubusercontent.com/YRSS-coder/Mihomo-file/main/rules/adblock-mihomo.list
    path: ./rules/adblock-mihomo.list
    interval: 86400

rules:
  # 例外放行必须排在 RULE-SET 之前
  - DOMAIN-SUFFIX,oaistatsig.com,DIRECT
  - DOMAIN,safebrowsing.urlsec.qq.com,DIRECT
  - RULE-SET,adblock,REJECT
  - GEOSITE,cn,DIRECT
  - MATCH,DIRECT
```

注意：`RULE-SET,adblock,REJECT` 要排在 GEOSITE,cn 和 MATCH 之前；
oaistatsig（OpenAI 功能开关）与腾讯安全检查的放行规则排在它之前。

## Layout

- `rules/` — rule-provider text files (paths are stable; do not rename)

## Clash Verge 全局扩展脚本

`clash-verge/clash-verge-YR.js` — 复制全文粘贴到 Clash Verge →
订阅 → 全局扩展脚本，保存后更新订阅/重启内核即可。按节点名关键词
自动装桶（美区/日区/OT区/AI区/Google Agent/Proxy/Safety），含
DNS fake-ip 防泄漏、TUN strict-route、QUIC 防御、AWAvenue +
adblock 双广告规则集。tailnet 与订阅域名为占位符，按需替换。

## mihomo 主配置

`config.yaml` — Mac mini mihomo 容器主配置的脱敏快照（密钥/订阅已占位），
按上游域名分流到不同地区组；改完用 API 热重载、无需重启容器。
仅作还原参考，勿直接照抄占位符部署。
