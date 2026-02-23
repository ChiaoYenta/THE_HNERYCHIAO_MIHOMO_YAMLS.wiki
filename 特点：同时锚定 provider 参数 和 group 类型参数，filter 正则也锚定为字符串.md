# 特点：同时锚定 provider 参数 和 group 类型参数，filter 正则也锚定为字符串

NodeParam: &NodeParam
  type: http
  interval: 86400
  health-check: { enable: true, url: "https://...", interval: 300 }
