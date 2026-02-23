# filter 正则也锚定为字符串引用
FilterHK: &FilterHK '^(?=.*(🇭🇰|港|HK))(?!.*(剩余|到期|客服)).*$'

proxy-providers:
  Node: { <<: *NodeParam, url: "...", path: ./proxy_providers/node.yaml }

proxy-groups:
  - { name: "🇭🇰 香港-自动",   <<: *UrlTest,    filter: *FilterHK }
  - { name: "🇭🇰 香港-回退",   <<: *FallBack,   filter: *FilterHK }
  - { name: "🇭🇰 香港-均衡",   <<: *LoadBalance, filter: *FilterHK }
  - { name: "🇭🇰 手动选择",   <<: *Select,     filter: *FilterHK }
```

| 优点 | 缺点 |
|------|------|
| 极大减少重复，地区组增减只需一行 | 初次阅读有一定理解门槛 |
| filter 锚点保证正则一致，不怕改漏 | 调试时需要展开锚点才能看完整参数 |
| 是目前社区最主流的进阶写法 | `<<:` 合并不能覆盖数组，只能整体替换 |

---

**流派三：proxies 选项也锚定（旧式兼容写法）**

```yaml
