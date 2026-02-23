# proxy-groups 部分仍然手写，没有锚点
proxy-groups:
  - name: "🚀 节点选择"
    type: select
    use: [机场A, 机场B]
    proxies: [DIRECT]
```

| 优点 | 缺点 |
|------|------|
| 结构清晰，一眼看懂 | proxy-groups 部分仍有大量重复 |
| 对新手友好，易于调试 | 地区组多时维护成本上升 |
| 修改 provider 参数只需改一处 | 不适合十几个地区的大型配置 |

---

**流派二：providers + groups 全部锚定（iyyh 风格，社区主流）**

```yaml
