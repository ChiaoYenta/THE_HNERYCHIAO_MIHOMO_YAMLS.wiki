# 第一步：在顶层定义锚点（键名 p 不存在于 mihomo，会被忽略，只用于锚点）
p: &p                         # &p 给这个块起名叫 p
  type: http
  interval: 86400
  health-check:
    enable: true
    url: "https://www.gstatic.com/generate_204"
    interval: 300
    lazy: true
