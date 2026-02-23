# 特点：文本格式（classical/domain），分类极细，区分非IP和IP类，质量最高
reject_non_ip:
  type: http
  behavior: classical
  url: "https://ruleset.skk.moe/Clash/non_ip/reject.txt"
  format: text
  interval: 43200
```

| 项目 | 说明 |
|------|------|
| 格式 | `.txt` 文本，`classical` / `domain` / `ipcidr` 三种 behavior |
| 更新频率 | 每 12 小时（43200 秒）较为合理 |
| 核心优势 | 严格区分非 IP 类和 IP 类，便于正确排序；规则逻辑清晰，有详细说明文档 |
| 注意 | 需要 mihomo 联网拉取，首次启动慢；格式是文本，加载比 `.mrs` 慢 |
| 适合 | 追求高质量、规则准确的用户；愿意花时间理解规则分类的人 |

---

**来源二：MetaCubeX 官方 meta-rules-dat（`.mrs` 格式）**

```yaml
