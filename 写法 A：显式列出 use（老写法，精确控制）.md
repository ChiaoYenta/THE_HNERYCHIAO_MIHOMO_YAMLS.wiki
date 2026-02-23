# 写法 A：显式列出 use（老写法，精确控制）
proxy-groups:
  - name: "🚀 节点选择"
    type: select
    use:
      - 机场A          # 只包含 机场A 的节点
      - 机场B          # 再加上 机场B 的节点
    proxies:
      - DIRECT
