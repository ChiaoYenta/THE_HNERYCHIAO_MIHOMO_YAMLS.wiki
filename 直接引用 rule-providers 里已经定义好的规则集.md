# 直接引用 rule-providers 里已经定义好的规则集
nameserver-policy:
  # 这些规则集内的域名用国内 DNS
  "rule-set:LocationDKS,Private,Direct,XPTV,Download,AppleCN,China":
    - 1.12.12.12
    - 180.184.1.1
  # 这些规则集内的域名用国外 DNS
  "rule-set:Github,AI,Speedtest,Twitter,Telegram,SocialMedia,Games,Proxy":
    - https://8.8.8.8/dns-query#RULES&ecs=223.5.5.0/24
    - https://cloudflare-dns.com/dns-query
  # 关键词匹配也支持
  "domain-keyword:speedtest":
    - https://8.8.8.8/dns-query
```

注意其中的 `#RULES&ecs=223.5.5.0/24` 参数：
- `#RULES` 表示这个 DNS 请求也遵循路由规则（即这条 DNS 请求本身也走代理）
- `ecs=223.5.5.0/24` 是 DNS ECS（EDNS Client Subnet）参数，告诉 DNS 服务器客户端在中国大陆，使 CDN 能返回更适合的 IP（即使 DNS 请求走了代理，CDN 也知道"用户在哪"）

**DNS 锚点写法：** TheFullSmart 还把 DNS 服务器列表也做成锚点，减少重复：

```yaml
