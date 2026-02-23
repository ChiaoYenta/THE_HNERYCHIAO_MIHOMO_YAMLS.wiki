# 适合有多机场且按名称前缀标注质量的用户（配合 override.additional-prefix 使用）
```

`policy-priority` 与 `override.additional-prefix` 配合使用效果最好：

```yaml
proxy-providers:
  优质机场: {<<: *BaseProvider, url: "...", override: {additional-prefix: '[优] '}}
  备用机场: {<<: *BaseProvider, url: "...", override: {additional-prefix: '[备] '}}
