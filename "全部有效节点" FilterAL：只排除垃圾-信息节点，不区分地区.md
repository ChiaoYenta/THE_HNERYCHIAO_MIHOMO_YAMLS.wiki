# "全部有效节点" FilterAL：只排除垃圾/信息节点，不区分地区
FilterAL: &FilterAL '^(?!.*(DIRECT|直接|群|邀请|返利|循环|官网|客服|订阅|流量|到期|机场|过期|邮箱|工单|USE|TOTAL|EXPIRE|Panel|Author))'
```

`FilterOT` 是一个值得关注的设计：它用纯负向模式，把所有不在已知地区里的节点都兜住，用来构建"冷门地区"组，不需要逐一列举小众国家。

| 特性 | iyyh 风格 | TheFullSmart 风格 |
|------|-----------|-------------------|
| 大小写处理 | 手写大小写变体 | `(?i)` 内联，自动不区分大小写 |
| 机场代码覆盖 | 少量城市名 | IATA 三字码（NRT/LAX/HKG 等），覆盖率更高 |
| 排除词策略 | 详尽中文垃圾词列表 | 占位符 + 倍率词（`5x`），需针对自己机场修改 |
| "其他地区"处理 | 归入漏网之鱼 | 专用 `FilterOT` 负向捕捉 |
| "全部节点"处理 | 无专用 filter | `FilterAL` 只排垃圾词，覆盖所有有效节点 |
| 欧盟覆盖 | 不单独建组 | 穷举式 `FilterEU`，中文+Emoji+IATA 全覆盖 |

> **实际使用提示：** TheFullSmart 风格中的排除词 `排除1`/`排除2`/`5x` 都是占位符，使用前需替换成自己机场里实际需要排除的关键词（如倍率节点名称、特定套餐前缀等）。

---

## 三·五、📊 节点引入方式对比：`use` / `include-all` / 双层 `filter`

这是新手最容易混淆的地方。往 proxy-group 里引入节点，有以下几种方式，它们在行为、灵活性和维护性上差异显著。

---

**方式一：`use` 显式指定 provider**

```yaml
proxy-providers:
  机场A:
    type: http
    url: "..."
    filter: "(?i)港|HK"   # ← provider 层过滤：订阅拉下来后只保留香港节点

proxy-groups:
  - name: "🇭🇰 香港-自动"
    type: url-test
    use: [机场A]           # 只引入机场A，不引入机场B
    url: "https://www.gstatic.com/generate_204"
    interval: 300
```

| 特点 | 说明 |
|------|------|
| 精确控制 | 明确知道哪个 group 用哪个 provider，不会意外引入多余节点 |
| 适合多机场有差异时 | 机场A专门放地区A，机场B专门放地区B，互不干扰 |
| 缺点 | 每个 group 都要手写 `use: [机场名]`，provider 多时很繁琐 |

---

**方式二：`include-all: true`（推荐主流用法）**

```yaml
proxy-groups:
  - name: "🇭🇰 香港-自动"
    type: url-test
    include-all: true      # 自动包含所有 proxies 段的节点 + 所有 proxy-providers 的节点
    filter: "(?i)港|HK"   # ← group 层过滤：从全部节点里筛出香港的
    url: "https://www.gstatic.com/generate_204"
    interval: 300
```

| 特点 | 说明 |
|------|------|
| 最省事 | 新加一个 provider 后，所有 group 自动包含，不需要改 group 配置 |
| filter 在 group 层 | provider 里保留所有节点，由 group 自己筛选，灵活性最高 |
| 缺点 | 如果某个 provider 里有重名节点，会出现冲突 |
| 注意 | `include-all` = `include-all-proxies` + `include-all-providers`，可分别单独使用 |

---

**方式三：provider 层 filter + group 层 filter 双重过滤**

```yaml
proxy-providers:
  机场A:
    type: http
    url: "..."
    # provider 层：先排除信息节点（剩余流量、到期提醒等）
    filter: "^(?!.*(剩余|到期|官网|客服|订阅|过期|流量)).*$"

proxy-groups:
  - name: "🇭🇰 香港-自动"
    type: url-test
    include-all: true
    # group 层：再从"已净化"的节点里筛出香港
    filter: "(?i)港|HK|Hong Kong"
    url: "https://www.gstatic.com/generate_204"
    interval: 300
```

| 特点 | 说明 |
|------|------|
| 最干净 | provider 层过滤掉垃圾节点（它们不会被任何 group 引用），group 层再按地区筛选 |
| 责任分离清晰 | provider 管"净化"，group 管"分类" |
| 推荐写法 | 这是目前社区中最常见的最佳实践 |
| 缺点 | 正则要写两套，初次上手稍繁琐 |

---

**方式四：`exclude-filter` + `exclude-type`（组合排除）**

```yaml
proxy-providers:
  机场A:
    type: http
    url: "..."
    exclude-filter: "剩余|到期|官网|免费|试用"   # 排除含这些词的节点
    exclude-type: "ss|http"                      # 排除 ss 和 http 协议的节点（类型精确匹配）

proxy-groups:
  - name: "🇭🇰 香港-自动"
    type: url-test
    include-all: true
    filter: "(?i)港|HK"
    exclude-filter: "IPLC|专线"    # group 层再排除 IPLC 专线（防止过载）
```

| 特点 | 说明 |
|------|------|
| `filter` vs `exclude-filter` | filter 是"白名单"（只留匹配的），exclude-filter 是"黑名单"（排除匹配的） |
| `exclude-type` | 按协议类型排除，不支持正则，用 `|` 分隔，如 `ss|vmess|http` |
| 两者可以同时使用 | filter + exclude-filter 组合，先用 filter 圈范围，再用 exclude-filter 精细剔除 |
| 注意 | `exclude-type` 在 provider 和 group 中均可使用，但含义略有不同（详见官方文档） |

---

**方式五：`override` 批量覆盖节点属性**

```yaml
proxy-providers:
  机场A:
    type: http
    url: "..."
    override:
      additional-prefix: "[优] "    # 给所有节点名加前缀，多机场时便于区分来源
      additional-suffix: " | A"     # 同时也可加后缀
      udp: true                     # 强制开启所有节点的 UDP（即使节点本身没配）
      skip-cert-verify: false       # 强制关闭不安全的证书跳过
      # proxy-name 可以用正则批量改名
      proxy-name:
        - pattern: "IPLC-(.*?)倍"   # 匹配类似 "IPLC-3倍" 的节点名
          target: "iplc x $1"       # 改为 "iplc x 3"
```

**`additional-prefix` 的典型使用场景（多机场区分来源）：**

```yaml
proxy-providers:
  优质机场:
    type: http
    url: "..."
    override:
      additional-prefix: "[优] "   # 节点显示为 "[优] 香港01"

  备用机场:
    type: http
    url: "..."
    override:
      additional-prefix: "[备] "   # 节点显示为 "[备] 香港01"
