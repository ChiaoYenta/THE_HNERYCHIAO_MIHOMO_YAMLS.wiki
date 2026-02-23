# ── 理想写法（目前 mihomo 不支持！会静默忽略第二个 <<:）────────────────
proxy-groups:
  - { name: "香港|自动", <<: *auto, <<: *hk }   # ❌ 第二个 <<: *hk 被忽略
  - { name: "香港|回退", <<: *fall, <<: *hk }   # ❌ icon 和 filter 都丢失
  - { name: "香港|均衡", <<: *bal,  <<: *hk }   # ❌ 同上
