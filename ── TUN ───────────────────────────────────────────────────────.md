# ── TUN ───────────────────────────────────────────────────────
tun:
  enable: true
  stack: mixed
  device: mihomo
  dns-hijack: ["any:53", "tcp://any:53"]
  auto-detect-interface: true
  auto-route: true
  strict-route: true
  mtu: 9000
  route-exclude-address: ["192.168.0.0/16", "10.0.0.0/8", "172.16.0.0/12"]
