# 写法 C：include-all-proxies / include-all-providers（拆分控制）
proxy-groups:
  - name: "🚀 节点选择"
    type: select
    include-all-proxies: true    # 只包含 proxies 段手写的节点
    include-all-providers: false # 不包含 proxy-providers 的节点
    proxies: [DIRECT]
```

| | 写法 A（显式 use） | 写法 B（include-all） | 写法 C（拆分） |
|--|--|--|--|
| 新增 provider 后 | ❌ 要手动去每个 group 加 `use` | ✅ 自动包含，零维护 | 按需控制 |
| 精确指定来源 | ✅ 精确到 provider 级别 | ❌ 全包含，无法排除某个 provider | ✅ 可分别控制 |
| 搭配 filter 使用 | ✅ 在 group 层 filter | ✅ 在 group 层 filter | ✅ |
| 推荐场景 | 多机场各司其职、不想混合 | **日常主力，最省事** | 精细控制场景 |

> **注意：** `include-all` 时 `use:` 字段会失效，`include-all-providers` 设为 true 后同样使 `use:` 失效。不要同时写两者。

---

**流派六：liuran001「懒人配置」风格（`pr` + `use` 双锚点，完全不同的思路）**

这是 [liuran001 的社区高星配置（584 stars）](https://gist.github.com/liuran001/5ca84f7def53c70b554d3f765ff86a33) 代表的另一套完全不同的锚点哲学：**不锚定组类型参数，而是锚定"功能组的 proxies 候选列表"和"订阅组的完整定义"**。

```yaml
