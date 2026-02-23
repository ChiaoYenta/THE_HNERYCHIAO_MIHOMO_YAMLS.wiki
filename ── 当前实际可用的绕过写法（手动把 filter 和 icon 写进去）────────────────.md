# ── 当前实际可用的绕过写法（手动把 filter 和 icon 写进去）────────────────
proxy-groups:
  - { name: "香港|自动", <<: *auto, filter: "^(?=.*(🇭🇰|港|HK|Hong))(?!.*(回国|剩余|到期|客服)).*$", icon: "https://example.com/hk.svg" }
  - { name: "香港|回退", <<: *fall, filter: "^(?=.*(🇭🇰|港|HK|Hong))(?!.*(回国|剩余|到期|客服)).*$", icon: "https://example.com/hk.svg" }
  # 或者用字符串锚点替代 filter，但 icon 还是得重复写：
  - { name: "香港|自动", <<: *auto, filter: *hk_filter, icon: "https://example.com/hk.svg" }
```

> **⚠️ 关键限制（来自 [mihomo issue #2274](https://github.com/MetaCubeX/mihomo/issues/2274)，于 2025 年 9 月提出，closed as not planned）：**
>
> 在**单行 JSON 花括号**格式中，mihomo 目前只支持**一个** `<<:` 合并操作。如果你写了两个 `<<:`（如 `{ <<: *auto, <<: *hk }`），第二个会被 YAML 解析器静默忽略（YAML 规范中同名键后者覆盖前者，而 `<<:` 本身就是一个键）。
>
> **标准多行 YAML 格式中也有同样限制**——多个 `<<:` 在 YAML 1.1 规范里理论上是允许的，但 mihomo 使用的 Go YAML 库只处理第一个。
>
> 结论：**三层锚点思路是最优雅的，但第三层（地区的 filter+icon）目前无法通过第二个 `<<:` 合并进来，只能手写或用字符串锚点替代 filter。** 等这个特性被支持后，流派五将是最推荐的写法。

| 优点 | 缺点 |
|------|------|
| 逻辑分层最清晰，修改基础参数只需改 `area`，改某类型参数只需改 `auto`/`fall` 等 | 多 `<<:` 合并目前不被支持，第三层地区锚点只是"理想" |
| 增加新地区理论上只需加一行 | 现实中仍需手动重复 filter/icon，部分抵消了优雅性 |
| icon 参数与 filter 打包，视觉管理更方便 | 三层嵌套对新手完全不友好，调试链路更长 |
| 代表了社区对锚点用法的最新探索方向 | 当前最佳实践仍是流派二或流派四，而非流派五 |

---

**流派六（a）：官方 geox 快捷配置风格（`pr` 极简锚点，来自官方 Wiki 示例）**

这是 [MetaCubeX 官方 Wiki 快捷配置示例](https://wiki.metacubex.one/example/conf/)的写法，也是早期社区教程广泛流传的格式。

```yaml
