# 特点：只锚定"功能组候选列表"，地区组直接 include-all-providers

pr: &pr
  type: select
  proxies:
    - 默认
    - 香港
    - 台湾
    - 日本
    - 新加坡
    - 美国
    - 全部节点
    - 自动选择
    - DIRECT

p: &p
  type: http
  interval: 3600
  health-check:
    enable: true
    url: https://www.gstatic.com/generate_204
    interval: 300

proxy-providers:
  provider1: { <<: *p, url: "..." }
  provider2: { <<: *p, url: "..." }

proxy-groups:
  # 顶层和功能组全部用 pr 锚点（极简两行）
  - { name: 默认,      type: select, proxies: [自动选择, DIRECT, 香港, 台湾, 日本, 新加坡, 美国, 全部节点] }
  - { name: Google,    <<: *pr }
  - { name: Telegram,  <<: *pr }
  - { name: YouTube,   <<: *pr }
  - { name: NETFLIX,   <<: *pr }
  # 地区组：include-all-providers 直接取所有 provider，按 filter 筛选
  - { name: 香港, type: select, include-all-providers: true, filter: "(?i)港|hk|hongkong|hong kong" }
  - { name: 台湾, type: select, include-all-providers: true, filter: "(?i)台|tw|taiwan" }
  - { name: 全部节点,   type: select, include-all-providers: true }
  - { name: 自动选择,   type: url-test, include-all-providers: true, tolerance: 10 }
```

| 优点 | 缺点 |
|------|------|
| 配置文件极短，即抄即用，适合新手快速上手 | 所有功能组候选列表完全相同，无法给 AI 配美国优先、给流媒体配香港优先 |
| 官方维护，写法稳定，不依赖任何第三方规则集 | 地区组用 select 而不是 url-test，没有自动测速 |
| 功能组用 `<<: *pr` 一行搞定，对应到 `pr` 锚点就知道有哪些选项 | 一旦需要差异化，这种模式就要大改，扩展性差 |
| 作为模板起点很好，在此基础上逐步添加功能 | 不区分"自动测速"和"手动选择"层次，结构比较扁平 |

---

**流派六（b）：echs-top 风格（`use` 锚点嵌套 + `zl`/`dl` 双模板，来自真实个人配置）**

这是 [echs-top/proxy](https://github.com/echs-top/proxy) 的真实个人配置（持续更新至 2026 年），也是 Issue #2274 的提交者本人使用的写法。它有几个和其他流派完全不同的设计思路：

```yaml
