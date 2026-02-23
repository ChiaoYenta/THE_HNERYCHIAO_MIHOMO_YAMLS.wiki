# routing-mark: 666              # Linux 路由策略标记（配合 ip rule 使用）
```

**rule-providers 格式选择：** 优先选 `.mrs` 格式（mihomo 专用二进制格式），加载速度比 `.yaml` 快 10 倍以上，内存占用更低。只有在 `.mrs` 格式的规则集不可用时才选 `.yaml`。

---

## 六、进阶 DNS 完整配置

```yaml
dns:
  enable: true
  listen: 0.0.0.0:1053
  ipv6: false
  prefer-h3: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  respect-rules: true         # 代理域名走代理侧 DNS，直连域名走本地 DNS

  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "*.localhost"
    - "time.*.com"
    - "time.nist.gov"
    - "+.stun.*.*"
    - "+.stun.*.*.*"
    - "+.xboxlive.com"
    - "+.nintendo.net"
    - "+.push.apple.com"

  # 解析代理节点域名用
  proxy-server-nameserver:
    - https://223.5.5.5/dns-query
    - https://doh.pub/dns-query

  # 精细 DNS 分流（优先级高于 nameserver）
  nameserver-policy:
    # 国内域名 → 国内 DNS
    "geosite:cn,private":
      - https://223.5.5.5/dns-query
      - https://doh.pub/dns-query
    # 国外域名 → 走代理侧 DNS（配合 respect-rules）
    "geosite:geolocation-!cn":
      - "tls://8.8.8.8"
      - "tls://1.1.1.1"

  # 兜底 DNS
  nameserver:
    - system
    - https://223.5.5.5/dns-query
    - https://doh.pub/dns-query
```

---

## 六·五、📊 `nameserver-policy` 写法对比：geosite vs rule-set 引用

`nameserver-policy` 支持两种键格式，在精度和维护性上差异明显。

---

**写法一：`geosite:` 引用（iyyh 风格，简洁）**

```yaml
nameserver-policy:
  "geosite:cn,private":
    - https://223.5.5.5/dns-query
    - https://doh.pub/dns-query
  "geosite:geolocation-!cn":
    - "tls://8.8.8.8"
    - "tls://1.1.1.1"
```

优点：写法简洁，不需要额外引用 rule-providers，GeoSite 数据库自动维护。缺点：依赖 GeoSite 数据库，精度取决于数据库质量；`geolocation-!cn` 是内置标签，覆盖范围较粗。

---

**写法二：`rule-set:` 引用（TheFullSmart 风格，与分流规则联动）**

```yaml
