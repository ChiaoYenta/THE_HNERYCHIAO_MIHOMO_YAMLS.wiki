# 不用 rule-providers，直接在 rules 里用 GEOSITE / GEOIP
rules:
  - GEOSITE,CN,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,🐟 漏网之鱼
```

| 项目 | 说明 |
|------|------|
| 优点 | 零配置，不需要 rule-providers 块，配置文件极短 |
| 缺点 | 规则颗粒度极粗，无法细分广告/AI/流媒体；依赖 GeoData 数据库 |
| 适合 | 小白第一阶段临时用，后续应升级为 rule-providers |

---

**格式速查表：**

| 格式 | behavior | 加载速度 | 体积 | 支持版本 |
|------|----------|----------|------|----------|
| `.mrs` | domain / ipcidr | ⭐⭐⭐ 最快 | 最小 | mihomo 专用 |
| `.txt` (text) | classical | ⭐⭐ | 中 | 通用 |
| `.yaml` | 三种都支持 | ⭐ 最慢 | 最大 | 通用（Clash 系） |

**结论：** 如果你的设备性能够用且不在意启动速度，用 SukkA 规则集质量最好；如果在路由器等资源受限设备上，优先 `.mrs` 格式的官方规则集，加载速度快内存低。**两者混用也没问题**，在 rule-providers 里分别定义各自的锚点即可。

---

**来源五：666OS/rules（TheFullSmart 使用的规则集，全 `.mrs`，含 IP 配套）**

```yaml
