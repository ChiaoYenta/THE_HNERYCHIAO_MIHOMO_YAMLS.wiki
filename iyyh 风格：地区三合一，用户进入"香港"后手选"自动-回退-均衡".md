# iyyh 风格：地区三合一，用户进入"香港"后手选"自动/回退/均衡"
- {name: "🇭🇰 香港", type: select, proxies: ["🇭🇰 香港-自动", "🇭🇰 香港-回退", "🇭🇰 香港-均衡"]}
- {name: "🇭🇰 香港-自动", <<: *g_urltest, filter: *FilterHK}
- {name: "🇭🇰 香港-回退", <<: *g_fallback, filter: *FilterHK}
- {name: "🇭🇰 香港-均衡", <<: *g_balance, filter: *FilterHK}
