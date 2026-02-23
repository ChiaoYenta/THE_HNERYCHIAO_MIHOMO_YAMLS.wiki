# ✅ 新写法（dialer-proxy）
proxies:
  - { name: "proxy1", type: "socks", ... }
  - { name: "proxy2", type: "socks", ... }

proxy-groups:
  - name: "前置选择"
    type: select
    proxies: ["proxy1", "proxy2"]

  # 落地节点放进 proxy-providers（inline 类型或 http/file 类型）
  # 通过 override.dialer-proxy 批量指定前置
  - name: "落地选择"
    type: select
    use: ["落地provider"]

proxy-providers:
  落地provider:
    type: inline
    override:
      dialer-proxy: "前置选择"   # 所有落地节点都经过"前置选择"这个组
    payload:
      - { name: "proxy3", type: "socks", ... }
      - { name: "proxy4", type: "socks", ... }
```

---

## 三、WireGuard + dialer-proxy（WARP 套娃）

这是一个常见的进阶用法：让 WireGuard/WARP 节点通过另一个代理节点建立连接。

```yaml
proxies:
  # 前置节点（SS/VMess/Trojan 等，负责连到 WireGuard 服务器）
  - name: "🚀 前置"
    type: ss
    server: your.relay.com
    port: 12345
    cipher: aes-128-gcm
    password: "password"

  # WireGuard 节点（通过前置节点建立 WG 隧道）
  - name: "☁️ WARP"
    type: wireguard
    server: engage.cloudflareclient.com
    port: 2408
    ip: "172.16.0.2/32"
    private-key: "your_private_key"
    public-key: "bmXOC+F1FxEMF9dyiK2H5/1SUtzH0JuVo51h2wPfgyo="
    udp: true
    mtu: 1280
    dialer-proxy: "🚀 前置"        # WARP 通过前置节点建立连接
    remote-dns-resolve: true
    dns:
      - https://dns.cloudflare.com/dns-query
```

---

## 三·五、📊 `listeners` 分区端口 vs 统一端口

大多数教程只介绍 `mixed-port` 单一端口，但 TheFullSmart 使用 `listeners` 字段实现**每个地区固定一个端口**，这是一个进阶用法，适合软路由/服务器场景。

```yaml
