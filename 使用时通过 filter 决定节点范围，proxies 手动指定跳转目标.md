# 使用时通过 filter 决定节点范围，proxies 手动指定跳转目标
- { name: "🇭🇰 香港-自动", <<: *g_urltest, filter: *FilterHK }
- { name: "🇸🇬 新加坡-自动", <<: *g_urltest, filter: *FilterSG }
```

---

**策略二：锚定"proxies 候选列表"（TheFullSmart 风格，来源：HenryChiao/MIHOMO_AIO）**

```yaml
