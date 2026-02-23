# 特点：每个分类都同时提供 domain 版本 + IP 版本，成对出现
BehaviorDN: &BehaviorDN {type: http, behavior: domain, format: mrs, interval: 86400}
BehaviorIP: &BehaviorIP {type: http, behavior: ipcidr, format: mrs, interval: 86400}

rule-providers:
  Telegram:   {<<: *BehaviorDN, url: https://github.com/666OS/rules/raw/release/mihomo/domain/Telegram.mrs}
  TelegramIP: {<<: *BehaviorIP, url: https://github.com/666OS/rules/raw/release/mihomo/ip/Telegram.mrs}
  AI:         {<<: *BehaviorDN, url: https://github.com/666OS/rules/raw/release/mihomo/domain/AI.mrs}
  AIIP:       {<<: *BehaviorIP, url: https://github.com/666OS/rules/raw/release/mihomo/ip/AI.mrs}
  # ... 每个服务都有对应的 domain 版 + ip 版
```

对应 rules 的写法也配套：

```yaml
rules:
  - RULE-SET,Telegram,电报消息          # 域名规则（不触发 DNS）
  - RULE-SET,TelegramIP,电报消息,no-resolve  # IP 规则（no-resolve 避免重复解析）
```

| 对比项 | SukkA 规则集 | 666OS/rules |
|--------|-------------|-------------|
| 格式 | `.txt` (classical/domain) | 全 `.mrs`（二进制）|
| IP/域名分离 | ✅ 严格分 non_ip 和 ip | ✅ 每类都有 domain + IP 两份 |
| 更新来源 | 作者手工维护 | 第三方汇总 |
| 启动速度 | 稍慢（文本解析）| 最快（二进制）|
| 适合 | 追求规则精度、愿意理解规则逻辑 | 追求速度和简洁、不关心规则来源细节 |

---

## 六·六、📊 `fake-ip-filter` 两种配置方式对比

传统写法和 TheFullSmart 的 `rule` 模式在维护性和精度上差异明显。

---

**方式一：传统域名列表（大多数教程的写法）**

```yaml
dns:
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "localhost.ptlogin2.qq.com"
    - "+.push.apple.com"
    # 手动维护一个域名白名单列表
```

优点：简单直观，复制即用。缺点：列表手动维护，覆盖不全；无法引用 rule-providers，与规则集完全独立。

---

**方式二：`fake-ip-filter-mode: rule` — 基于规则集的精确控制（TheFullSmart 风格）**

```yaml
