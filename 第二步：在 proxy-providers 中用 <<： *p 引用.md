# 第二步：在 proxy-providers 中用 <<: *p 引用
proxy-providers:
  机场A:
    <<: *p                    # 把 p 锚点的所有字段合并进来
    url: "https://your-airport-a.com/subscribe?token=xxx"
    path: ./proxy_providers/airport-a.yaml

  机场B:
    <<: *p                    # 同样引用 p，避免重复
    url: "https://your-airport-b.com/subscribe?token=xxx"
    path: ./proxy_providers/airport-b.yaml
```

等价展开后是：

```yaml
proxy-providers:
  机场A:
    type: http
    interval: 86400
    health-check: { enable: true, url: "...", interval: 300, lazy: true }
    url: "https://your-airport-a.com/subscribe?token=xxx"
    path: ./proxy_providers/airport-a.yaml
  # 机场B 同理...
```

**注意：** 锚点内有重复键时，当前块的键优先（不会被锚点覆盖）。例如 `机场B` 里如果单独写了 `interval: 43200`，则该值覆盖锚点里的 `86400`。

---

### 📊 各流派锚点写法对比

社区里存在四种主要的锚点使用风格，各有侧重，没有绝对的好坏，理解区别后选择适合自己的即可。

---

**流派一：只锚定 proxy-providers（最简单，入门首选）**

```yaml
