# 这样在 group 面板里同名节点也能区分来源
```

| 特点 | 说明 |
|------|------|
| 解决多机场同名节点冲突 | 加 prefix/suffix 后节点名唯一，不会出现引用歧义 |
| 批量统一节点参数 | 不需要逐个节点设置 `udp: true`，在 provider 层一次搞定 |
| proxy-name 正则改名 | 可以把机场节点的乱命名标准化，便于 filter 正则匹配 |
| 缺点 | 加了 prefix 之后，filter 正则也要考虑 prefix 部分（如 `[优] 香港01` 里的 `[优] `）|

---

## 四、完整代理组设计

```yaml
proxy-groups:
  # ── 顶层主入口 ────────────────────────────────────────────────
  - name: "🎯 节点选择"
    type: select
    proxies:
      - "🌐 智能选择"
      - "✋ 手动选择"
      - DIRECT
    include-all: true

  # ── 二级入口：智能 vs 手动 ────────────────────────────────────
  - name: "🌐 智能选择"
    type: select
    proxies:
      - "🇭🇰 香港"
      - "🇸🇬 新加坡"
      - "🇯🇵 日本"
      - "🇺🇸 美国"
      - "🇰🇷 韩国"
      - "🇹🇼 台湾"

  - name: "✋ 手动选择"
    <<: *g_select

  # ── 功能性分组（指向具体地区）─────────────────────────────────
  - name: "🤖 AI 服务"
    type: select
    proxies: ["🇺🇸 美国", "🇸🇬 新加坡", "🎯 节点选择"]

  - name: "📹 流媒体"
    type: select
    proxies: ["🇭🇰 香港", "🇸🇬 新加坡", "🇯🇵 日本", "🇺🇸 美国", "🎯 节点选择"]

  - name: "✈️ 电报消息"
    type: select
    proxies: ["🎯 节点选择", "🇸🇬 新加坡", "🇭🇰 香港"]

  - name: "🍎 苹果服务"
    type: select
    proxies: [DIRECT, "🎯 节点选择", "🇭🇰 香港"]

  - name: "Ⓜ️ 微软服务"
    type: select
    proxies: [DIRECT, "🎯 节点选择", "🇺🇸 美国"]

  - name: "🛡️ 广告拦截"
    type: select
    proxies: [REJECT, DIRECT]     # REJECT = 直接拦截；REJECT-DROP = 静默丢弃

  - name: "🐟 漏网之鱼"
    type: select
    proxies: ["🎯 节点选择", DIRECT]

  # ── 地区组：每个地区都有"自动测速 / 自动回退 / 负载均衡"三合一 ──
  - name: "🇭🇰 香港"
    type: select
    proxies: ["🇭🇰 香港-自动", "🇭🇰 香港-回退", "🇭🇰 香港-均衡"]

  - name: "🇸🇬 新加坡"
    type: select
    proxies: ["🇸🇬 新加坡-自动", "🇸🇬 新加坡-回退", "🇸🇬 新加坡-均衡"]

  - name: "🇯🇵 日本"
    type: select
    proxies: ["🇯🇵 日本-自动", "🇯🇵 日本-回退", "🇯🇵 日本-均衡"]

  - name: "🇺🇸 美国"
    type: select
    proxies: ["🇺🇸 美国-自动", "🇺🇸 美国-回退", "🇺🇸 美国-均衡"]

  - name: "🇰🇷 韩国"
    type: select
    proxies: ["🇰🇷 韩国-自动", "🇰🇷 韩国-回退", "🇰🇷 韩国-均衡"]

  - name: "🇹🇼 台湾"
    type: select
    proxies: ["🇹🇼 台湾-自动", "🇹🇼 台湾-回退", "🇹🇼 台湾-均衡"]

  # ── 地区自动测速（用锚点 + 花括号单行，极简写法）──────────────
  - { name: "🇭🇰 香港-自动",   <<: *g_urltest,  filter: *FilterHK }
  - { name: "🇸🇬 新加坡-自动", <<: *g_urltest,  filter: *FilterSG }
  - { name: "🇯🇵 日本-自动",   <<: *g_urltest,  filter: *FilterJP }
  - { name: "🇺🇸 美国-自动",   <<: *g_urltest,  filter: *FilterUS }
  - { name: "🇰🇷 韩国-自动",   <<: *g_urltest,  filter: *FilterKR }
  - { name: "🇹🇼 台湾-自动",   <<: *g_urltest,  filter: *FilterTW }

  # ── 地区自动回退 ──────────────────────────────────────────────
  - { name: "🇭🇰 香港-回退",   <<: *g_fallback, filter: *FilterHK }
  - { name: "🇸🇬 新加坡-回退", <<: *g_fallback, filter: *FilterSG }
  - { name: "🇯🇵 日本-回退",   <<: *g_fallback, filter: *FilterJP }
  - { name: "🇺🇸 美国-回退",   <<: *g_fallback, filter: *FilterUS }
  - { name: "🇰🇷 韩国-回退",   <<: *g_fallback, filter: *FilterKR }
  - { name: "🇹🇼 台湾-回退",   <<: *g_fallback, filter: *FilterTW }

  # ── 地区负载均衡 ──────────────────────────────────────────────
  - { name: "🇭🇰 香港-均衡",   <<: *g_balance,  filter: *FilterHK }
  - { name: "🇸🇬 新加坡-均衡", <<: *g_balance,  filter: *FilterSG }
  - { name: "🇯🇵 日本-均衡",   <<: *g_balance,  filter: *FilterJP }
  - { name: "🇺🇸 美国-均衡",   <<: *g_balance,  filter: *FilterUS }
  - { name: "🇰🇷 韩国-均衡",   <<: *g_balance,  filter: *FilterKR }
  - { name: "🇹🇼 台湾-均衡",   <<: *g_balance,  filter: *FilterTW }
```

---

## 四·五、📊 代理组架构设计流派对比

完成了代理组的细节写法后，值得停下来对比一下几种主流的**整体架构**思路，因为架构决定了你的配置有多好用、多好维护。

---

**架构一：平铺式（新手最常见，维护困难）**

```yaml
proxy-groups:
  - name: "节点选择"
    type: select
    use: [机场A]

  - name: "香港"
    type: url-test
    use: [机场A]
    filter: "HK"

  - name: "AI 服务"
    type: select
    proxies: ["香港", "节点选择"]  # 直接把香港 group 放进来
```

特点：所有 group 在同一层级，没有层级嵌套。简单直观，但 group 多了以后顶层入口变得混乱，面板里什么都显示。

---

**架构二：漏斗型（iyyh / 主流进阶，推荐）**

```
顶层（主入口）
  ├── 功能组（AI、流媒体、电报...）→ 指向地区组
  ├── 智能选择 → 指向各地区自动组
  └── 手动选择 → include-all，用户自己点

地区层（中间层，不直接暴露给用户）
  ├── 🇭🇰 香港 → [香港-自动, 香港-回退, 香港-均衡]（让用户选策略）
  └── 🇺🇸 美国 → [美国-自动, 美国-回退, 美国-均衡]

底层（自动组，hidden: true，面板不显示）
  ├── 香港-自动（url-test）
  ├── 香港-回退（fallback）
  └── 香港-均衡（load-balance）

兜底
  └── 漏网之鱼
```

特点：功能组不直接持有节点，而是通过地区组间接调度。面板里的信息层次清晰，不被大量底层 group 淹没。

---

**架构三：扁平 + hidden 过滤（HenryChiao YAMLS / YYDS 风格）**

和架构二本质相同，但利用 `hidden: true` 把所有自动/回退/均衡组隐藏，面板里只暴露顶层和地区层。加上 `icon` 字段让面板图标更好看：

```yaml
- { name: "🇭🇰 香港-自动", <<: *g_urltest, filter: *FHK }   # hidden: true（在锚点里）
