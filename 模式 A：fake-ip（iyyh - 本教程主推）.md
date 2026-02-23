# 模式 A：fake-ip（iyyh / 本教程主推）
dns:
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  # ✅ 特点：收到 DNS 查询后立即返回假 IP，流量发到假 IP 后才真正建立连接
  # 域名规则在 DNS 解析完成前就能匹配，速度快，fake-ip 不在本地真正解析代理域名
