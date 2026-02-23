# 在锚点区定义节点筛选正则（YAML 锚点也可以存储字符串）
FilterHK: &FilterHK '^(?=.*(🇭🇰|港|HK|Hong Kong))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterTW: &FilterTW '^(?=.*(🇹🇼|台|TW|Taiwan))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterJP: &FilterJP '^(?=.*(🇯🇵|日|JP|Japan|Tokyo|Osaka))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterSG: &FilterSG '^(?=.*(🇸🇬|新|SG|Singapore))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterUS: &FilterUS '^(?=.*(🇺🇸|美|US|United States|Los Angeles|Silicon|Seattle))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterKR: &FilterKR '^(?=.*(🇰🇷|韩|KR|Korea))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterAll: &FilterAll '^(?=.*(.))(?!.*(回国|校园|剩余|到期|官网|客服|订阅|节点|过期|时间|流量|邮箱|工单|贩卖|通知|频道|试用|套餐|\d{4}-\d{2}-\d{2}|\d+G)).*$'
```

**正则说明：**
- `(?=.*(关键词))` → 正向前瞻，要求字符串中**包含**这些词
- `(?!.*(关键词))` → 负向前瞻，要求字符串中**不包含**这些词
- 两者组合：**必须含有地区词**且**不能含有垃圾词**

---

## 三·一、📊 Filter 正则写法流派对比

不同配置在正则细节上差异很大，覆盖精度、可维护性、误杀率各有侧重。

---

**风格 A：iyyh 风格——中文关键词 + Emoji 为主**

```yaml
FilterHK: &FilterHK '^(?=.*(🇭🇰|港|HK|Hong Kong))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterJP: &FilterJP '^(?=.*(🇯🇵|日|JP|Japan|Tokyo|Osaka))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
FilterUS: &FilterUS '^(?=.*(🇺🇸|美|US|United States|Los Angeles|Silicon|Seattle))(?!.*(回国|校园|游戏|剩余|到期|官网|客服|订阅|节点|过期|时间)).*$'
```

优点：排除词详尽，误杀率低，可读性好，便于人工检查。缺点：只匹配少量城市名，机场用 IATA 代码命名的节点容易漏掉；不加 `(?i)` 大小写敏感，`HK`/`hk` 都要手写。

---

**风格 B：TheFullSmart 风格——`(?i)` 内联 + IATA 机场代码（来源：HenryChiao/MIHOMO_AIO）**

```yaml
FilterHK: &FilterHK '^(?=.*(?i)(港|🇭🇰|HK|Hong|HKG))(?!.*(排除1|排除2|5x)).*$'
FilterJP: &FilterJP '^(?=.*(?i)(日|🇯🇵|JP|Japan|NRT|HND|KIX|CTS|FUK))(?!.*(尼日利亚|排除1|5x)).*$'
FilterUS: &FilterUS '^(?=.*(?i)(美|🇺🇸|US|USA|JFK|SJC|LAX|ORD|ATL|DFW|SFO|MIA|SEA|IAD))(?!.*(Plus|Australia|5x)).*$'
