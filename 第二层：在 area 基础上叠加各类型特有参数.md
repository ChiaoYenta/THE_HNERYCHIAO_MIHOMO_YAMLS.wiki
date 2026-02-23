# 第二层：在 area 基础上叠加各类型特有参数
auto:  &auto  { type: url-test,      <<: *area, tolerance: 50, max-failed-times: 3, hidden: true }
fall:  &fall  { type: fallback,      <<: *area, max-failed-times: 3, hidden: true }
bal:   &bal   { type: load-balance,  <<: *area, strategy: consistent-hashing, hidden: true }
