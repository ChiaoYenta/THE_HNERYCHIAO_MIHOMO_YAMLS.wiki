# TheFullSmart 风格：地区两层，入口层允许手选个别节点，底层用 smart 自动
- {name: 香港策略, type: select, proxies: [香港智能], include-all: true, filter: *FilterHK}
  # ↑ 入口层：平时走"香港智能"自动，也可手选某个具体节点（应急用）

- {name: 香港智能, <<: *BaseSmart, include-all: true, filter: *FilterHK,
   policy-priority: '优:2;中:1;备:0.2'}
  # ↑ 底层：type: smart 自动决策，hidden 对面板隐藏
```

---

**`type: smart` 组——TheFullSmart 的核心特性（教程其他地方均未提及）**

`type: smart` 是 mihomo 特有的代理组类型，使用机器学习（LightGBM）模型根据节点历史表现自动选择最优节点，而不是简单按延迟排序：

```yaml
BaseSmart: &BaseSmart
  type: smart
  interval: 200
  lazy: true
  url: 'https://www.google.com/generate_204'
  hidden: true
  uselightgbm: true    # 启用 LightGBM 模型（需要 mihomo 支持该特性）
