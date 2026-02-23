# 地区组 hidden: false，用户能看到
- name: "🇭🇰 香港"
  type: select
  proxies: ["🇭🇰 香港-自动", "🇭🇰 香港-回退", "🇭🇰 香港-均衡"]
  icon: "https://raw.githubusercontent.com/Orz-3/mini/master/Color/HK.png"
```

`icon` 字段需要 Web 面板支持（metacubexd / zashboard 均支持），可以让面板里每个 group 显示国旗或服务商图标，视觉体验好很多。

| 架构 | 适合场景 | 面板体验 | 维护成本 |
|------|----------|----------|----------|
| 平铺式 | 只有 3-5 个 group 的超简配置 | 混乱 | 低 |
| 漏斗型 | 个人日常使用（推荐） | 清晰 | 中 |
| 扁平+hidden | 大型配置 / 配置仓库（5+ 地区） | 最佳 | 低（锚点加持） |

---

## 五、规则集（rule-providers）

规则集是社区维护的域名/IP 列表，自动更新，覆盖全面，远比手写规则靠谱。

强烈推荐使用 **SukkA 规则集**（[ruleset.skk.moe](https://ruleset.skk.moe/)），规则质量极高，分类细致，并且严格区分"非 IP 类规则"和"IP 类规则"，便于按顺序摆放。

```yaml
