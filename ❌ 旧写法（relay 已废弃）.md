# ❌ 旧写法（relay 已废弃）
proxy-groups:
  - name: "链式"
    type: relay
    proxies: ["前置选择", "落地选择"]
  - name: "前置选择"
    type: select
    proxies: ["proxy1", "proxy2"]
  - name: "落地选择"
    type: select
    proxies: ["proxy3", "proxy4"]
```

迁移后的正确写法：

```yaml
