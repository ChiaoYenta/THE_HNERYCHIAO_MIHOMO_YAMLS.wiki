# 用途：把 Telegram 的 MTProto 服务器 IP 直接 tunnel 过去，绕过规则匹配延迟
tunnels:
  - {network: [tcp, udp], address: 0.0.0.0:9100, target: 91.108.56.147:443, proxy: "电报消息"}
  - {network: [tcp, udp], address: 0.0.0.0:9101, target: 91.108.56.117:443, proxy: "电报消息"}
  - {network: [tcp, udp], address: 0.0.0.0:9102, target: 149.154.167.91:443,  proxy: "电报消息"}
  - {network: [tcp, udp], address: 0.0.0.0:9103, target: 149.154.167.92:443,  proxy: "电报消息"}
```

配合 `hosts` 和 IP 映射一起使用，把 Telegram 客户端解析到的 IP 重定向到本地 tunnel 端口：

```yaml
hosts:
  # 把这些 Telegram IP 重映射，让所有请求通过 tunnel 走代理
  '91.108.56.100': [91.108.56.147, 91.108.56.117, 91.108.56.135]
  '91.108.56.101': [91.108.56.147, 91.108.56.117, 91.108.56.135]
```

**实际用途：**
- Telegram MTProto 直连优化：某些网络环境下 Telegram 规则匹配后仍然不稳定，通过 tunnel 强制绑定到代理
- 本地服务转发：把本地端口流量 tunnel 到远端服务，类似反向代理但通过代理链走

| 方式 | 规则依赖 | 适合场景 |
|------|----------|----------|
| 普通 `RULE-SET` 规则匹配 | 需要先匹配规则 | 通用分流 |
| `tunnels` 直通 | 无需规则，直接绑定 proxy-group | IP 固定的服务（Telegram/特定游戏服务器）|

> **注意：** `tunnels` 里写死了目标 IP，目标 IP 变动需手动更新。Telegram DC 的 IP 相对稳定，但也不是永久不变。如果 Telegram 上线新 DC，要补充新的 tunnel 条目。

---

## 四、子规则（sub-rule）

子规则允许在命中某个规则后，进入一个子规则集进一步细分，实现嵌套分流：

```yaml
sub-rules:
  # 当流量进入流媒体规则后，进一步细分到具体平台
  streaming:
    - GEOSITE,netflix,🎬 Netflix
    - GEOSITE,youtube,📺 YouTube
    - GEOSITE,bilibili,DIRECT          # B站直连
    - GEOSITE,bahamut,🇹🇼 台湾         # 巴哈姆特需台湾节点
    - MATCH,📹 流媒体                   # 其他流媒体走通用组

proxy-groups:
  - name: "🎬 Netflix"
    type: select
    proxies: ["🇺🇸 美国", "🇸🇬 新加坡", "🇭🇰 香港"]

  - name: "📺 YouTube"
    type: select
    proxies: ["🇭🇰 香港", "🇸🇬 新加坡", "🇯🇵 日本"]

rules:
  # 流媒体流量进入子规则
  - RULE-SET,stream_non_ip,SUB-RULE,streaming
  # ... 其他规则
  - MATCH,🐟 漏网之鱼
```

---

## 五、性能调优

```yaml
