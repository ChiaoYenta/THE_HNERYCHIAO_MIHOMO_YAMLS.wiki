# 如果使用 MetaCubeX 官方的 .mrs 格式（更快更小）：
rs_mrs:       &rs_mrs       { type: http, behavior: domain,    interval: 86400, format: mrs }

rule-providers:
  # ── 非 IP 类：广告拦截 ────────────────────────────────────────
  reject_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/reject.txt"
    path: ./rule_set/reject_non_ip.txt

  reject_non_ip_drop:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/reject-drop.txt"
    path: ./rule_set/reject_non_ip_drop.txt

  reject_domainset:
    <<: *rs_domain
    url: "https://ruleset.skk.moe/Clash/domainset/reject.txt"
    path: ./rule_set/reject_domainset.txt

  # ── 非 IP 类：AI 服务 ─────────────────────────────────────────
  ai_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/ai.txt"
    path: ./rule_set/ai_non_ip.txt

  # ── 非 IP 类：电报 ────────────────────────────────────────────
  telegram_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/telegram.txt"
    path: ./rule_set/telegram_non_ip.txt

  # ── 非 IP 类：流媒体 ──────────────────────────────────────────
  stream_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/stream.txt"
    path: ./rule_set/stream_non_ip.txt

  # ── 非 IP 类：苹果、微软 ──────────────────────────────────────
  apple_cdn:
    <<: *rs_domain
    url: "https://ruleset.skk.moe/Clash/domainset/apple_cdn.txt"
    path: ./rule_set/apple_cdn.txt

  apple_services:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/apple_services.txt"
    path: ./rule_set/apple_services.txt

  apple_cn_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/apple_cn.txt"
    path: ./rule_set/apple_cn_non_ip.txt

  microsoft_cdn_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/microsoft_cdn.txt"
    path: ./rule_set/microsoft_cdn_non_ip.txt

  microsoft_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/microsoft.txt"
    path: ./rule_set/microsoft_non_ip.txt

  # ── 非 IP 类：国内/国外/直连 ──────────────────────────────────
  global_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/global.txt"
    path: ./rule_set/global_non_ip.txt

  domestic_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/domestic.txt"
    path: ./rule_set/domestic_non_ip.txt

  direct_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/direct.txt"
    path: ./rule_set/direct_non_ip.txt

  lan_non_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/non_ip/lan.txt"
    path: ./rule_set/lan_non_ip.txt

  # ── IP 类规则（放在最后匹配）──────────────────────────────────
  reject_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/ip/reject.txt"
    path: ./rule_set/reject_ip.txt

  telegram_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/ip/telegram.txt"
    path: ./rule_set/telegram_ip.txt

  stream_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/ip/stream.txt"
    path: ./rule_set/stream_ip.txt

  domestic_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/ip/domestic.txt"
    path: ./rule_set/domestic_ip.txt

  lan_ip:
    <<: *rs_classical
    url: "https://ruleset.skk.moe/Clash/ip/lan.txt"
    path: ./rule_set/lan_ip.txt

  china_ip:
    <<: *rs_ipcidr
    url: "https://ruleset.skk.moe/Clash/ip/china_ip.txt"
    path: ./rule_set/china_ip.txt
```

---

## 六、精准路由规则

严格遵守：**所有非 IP 类规则在前，IP 类规则在后**。

```yaml
rules:
  # ════ 非 IP 类规则 ════════════════════════════════════════════

  # 广告拦截（最优先）
  - RULE-SET,reject_non_ip,🛡️ 广告拦截
  - RULE-SET,reject_domainset,🛡️ 广告拦截
  - RULE-SET,reject_non_ip_drop,REJECT-DROP   # 静默丢弃，防止某些探测

  # AI 服务
  - RULE-SET,ai_non_ip,🤖 AI 服务

  # 电报
  - RULE-SET,telegram_non_ip,✈️ 电报消息

  # 流媒体
  - RULE-SET,stream_non_ip,📹 流媒体

  # 苹果（CDN 直连，服务走苹果组，国内苹果直连）
  - RULE-SET,apple_cdn,DIRECT
  - RULE-SET,apple_cn_non_ip,DIRECT
  - RULE-SET,apple_services,🍎 苹果服务

  # 微软（CDN 直连，服务走微软组）
  - RULE-SET,microsoft_cdn_non_ip,DIRECT
  - RULE-SET,microsoft_non_ip,Ⓜ️ 微软服务

  # 国外流量走代理
  - RULE-SET,global_non_ip,🎯 节点选择

  # 国内 / 直连
  - RULE-SET,domestic_non_ip,DIRECT
  - RULE-SET,direct_non_ip,DIRECT
  - RULE-SET,lan_non_ip,DIRECT

  # ════ IP 类规则（会触发 DNS 解析，务必放在域名规则后面）═════

  - RULE-SET,reject_ip,🛡️ 广告拦截
  - RULE-SET,telegram_ip,✈️ 电报消息
  - RULE-SET,stream_ip,📹 流媒体
  - RULE-SET,lan_ip,DIRECT
  - RULE-SET,domestic_ip,DIRECT
  - RULE-SET,china_ip,DIRECT

  # ════ 兜底 ═══════════════════════════════════════════════════
  - MATCH,🐟 漏网之鱼
```

---

## 六·五、📊 规则集来源与格式对比

规则集的来源和格式选择，直接影响启动速度、内存占用和覆盖准确性。这也是各大配置仓库分歧最大的地方之一。

---

**来源一：SukkA 规则集（ruleset.skk.moe）**

```yaml
