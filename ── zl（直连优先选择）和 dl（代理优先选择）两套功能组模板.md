# ── zl（直连优先选择）和 dl（代理优先选择）两套功能组模板
zl: &zl { type: select, proxies: [直接连接, 代理连接, 最低延迟, 香港|故障转移, ...], include-all-providers: true }
dl: &dl { type: select, proxies: [代理连接, 直接连接, 最低延迟, 香港|故障转移, ...], include-all-providers: true }

proxy-groups:
  - { name: 代理连接, type: select, proxies: [最低延迟, 香港|故障转移, ...], include-all-providers: true, icon: '...' }
  - { name: 直接连接, type: select, proxies: [DIRECT, ipv4-prefer, ipv6-prefer], icon: '...' }
  # zl 用于"直连时也允许代理"的服务（如 FCM 推送）
  - { name: FCM推送,  <<: *zl, icon: '...' }
  # dl 用于"走代理为主"的服务
  - { name: TELEGRAM, <<: *dl, icon: '...' }
  - { name: 国外AI,   <<: *dl, icon: '...' }
  # 最低延迟：url-test
  - { name: 最低延迟, type: url-test, tolerance: 30, <<: *use, hidden: true, icon: '...' }
  # 地区组：只用 fallback，没有 url-test + load-balance 三合一
  - { name: 香港|故障转移, <<: *fall, filter: '(?i)🇭🇰|香港|\bHK\b', icon: '...' }
  - { name: 日本|故障转移, <<: *fall, filter: '(?i)🇯🇵|日本|\bJP\b', icon: '...' }
  # ...
```

**几个真正独特的设计决策：**

1. **`use` 锚点嵌套**：把"哪些 provider 进组"也抽象成锚点。`fall: &fall { type: fallback, <<: *use }` 展开后 `use` 字段直接从锚点继承，这样修改参与自动组的 provider 只需改一行 `use` 锚点。

2. **`zl` / `dl` 双模板**：zl（直连优先）和 dl（代理优先）本质上是同一套候选列表，区别在于 `proxies` 列表里"直接连接"和"代理连接"的先后顺序不同。功能组选哪套模板，就决定了面板里的默认选项是什么——而不是所有功能组都用同一套。

3. **只用 fallback，不用 url-test + load-balance**：echs-top 的选择是"只要能用就用，挂了再切"（fallback），而不是"持续测速选最快的"（url-test）。这降低了节点的健康检查频率和流量消耗。

4. **`exclude-filter` 在 provider 层而不是 filter**：用"黑名单"排除垃圾节点，而不是"白名单"只保留想要的，这样一个订阅里不同地区的节点都能被各自地区组正确筛选。

| 特点 | 说明 |
|------|------|
| `use` 锚点嵌套 | 地区组的 provider 来源集中管理，不用重复写 `use: [link1, link2]` |
| `zl`/`dl` 双模板 | 功能组有"直连优先"和"代理优先"两套候选顺序，而不是统一的一套 |
| 只用 fallback | 减少健康检查流量，适合节点稳定的场景；代价是没有实时测速排序 |
| `exclude-filter` 净化 | provider 层用黑名单排垃圾，比用 filter 白名单更能保留有效节点 |
| 与 iyyh 的本质差异 | iyyh 用三合一（自动/回退/均衡），每个地区三个组；echs-top 只用一个 fallback 组 |
| 不设 url-test 地区组 | 不追求最低延迟，追求稳定连接，适合不需要精细调节速度的用户 |

---

**横向对比一：`filter` 的三种写法**

这是锚点写法中最容易忽视的细节差异，不同风格对 filter 的处理方式不同：

```yaml
