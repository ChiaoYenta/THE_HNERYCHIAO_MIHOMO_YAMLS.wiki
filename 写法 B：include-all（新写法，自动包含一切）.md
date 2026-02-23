# 写法 B：include-all（新写法，自动包含一切）
proxy-groups:
  - name: "🚀 节点选择"
    type: select
    include-all: true  # 自动包含所有 proxies + 所有 proxy-providers
    proxies:
      - DIRECT          # proxies 里手写的条目仍然有效，排在 include-all 节点之前
