# 特点：二进制格式，加载极快，GeoSite 数据库直接分发
cn-domain:
  type: http
  behavior: domain
  url: "https://fastly.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geo/geosite/cn.mrs"
  format: mrs          # ← mihomo 专用二进制，速度是 yaml/text 的 10 倍以上
  interval: 86400
```

| 项目 | 说明 |
|------|------|
| 格式 | `.mrs`（二进制），加载速度最快，内存最低 |
| 更新频率 | 每 24 小时（86400 秒）即可 |
| 核心优势 | 基于 GeoSite 数据库，规模大；`.mrs` 格式对内存和 CPU 最友好 |
| 注意 | 不区分"非IP类"和"IP类"，需要自己按 behavior 类型排序放置；规则颗粒度不如 SukkA 细 |
| 适合 | 追求启动速度和低内存的用户；路由器/软路由等资源有限的设备 |

---

**来源三：iyyh + SukkA 混合（自用配置的选择）**

```yaml
