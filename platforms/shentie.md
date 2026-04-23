# 深铁文体通

订场指引：微信搜「深铁文体通」→ 选场馆 → 网球

**所有接口都用 GET，不是 POST**。
Base: `https://wtt.huangxuansoft.cn/api/mini`
通用 Headers: `platform: mp-weixin`, `tenantId: 1`

## 核心 API：查场地可用时段

```
GET /venue/make?venueId={venueId}&sportId={sportId}&makeDate=YYYY-MM-DD
```

返回字段路径：`data.list[]`，每元素字段：
- `venueName` / `sportName` / `sceneName` 场馆/类型/场地名
- `makeTimeStart` / `makeTimeEnd` 时段
- `status` 状态
- `currentPrice` 价格

判断规则：
- **可用** = `status == "LOADING"`
- 其他状态：`SUCCESS` 已付款、`NOT_PAY` 待付款（可能释放）、`LOCK` 锁定

## 辅助 API

查运动类型列表：`GET /venue/list`
查场馆列表：`GET /venue/venueList?typeId={sportId}`

## 网球相关 sportId

| sportId | 名称 | 类型图标 |
|---|---|---|
| 33 | 网球遮阳场 | ⛱️遮阳 |
| 54 | 深云室内网球场 | 🏠室内 |
| 55 | 室外网球场 | ☀️室外硬地 |
| 64 | 网球发球机练习场 | — |
| 66 | 网球墙球 | — |
| 70 | 网球室外场12号场 | ☀️室外硬地 |

## 场馆列表（venueId + 可用 sportId）

| venueId | 场馆 | 区域 | 可用sportId | 地址 |
|---|---|---|---|---|
| 31 | 深云文体公园 | 南山 | 33,55,70 | 龙苑路（深云地铁站C口） |
| 30 | 深云TOP运动场馆 | 南山 | 54 | 龙苑路（深云地铁站C口） |
| 22 | 塘朗运动中心 | 南山 | 33,55 | 塘朗 |
| 28 | 黄木岗运动馆 | 福田 | 33,55 | 黄木岗 |
| 26 | 侨城东车辆段运动中心 | 福田 | 33,55 | 侨城东 |
| 38 | 安托山网球场 | 南山 | 33,55 | 安托山 |
| 41 | 松岗深铁璟城室外网球场 | 宝安 | 55 | 松岗 |
| 42 | 大运枢纽运动馆 | 龙岗 | 33,55 | 大运 |
| 44 | 福田枢纽运动馆 | 福田 | 33,55 | 福田 |
| 23 | 长圳运动中心 | 光明 | 33,55 | 长圳 |
| 24 | 地铁民乐运动馆 | 龙华 | 33,55 | 民乐 |

## 注意事项

- 每个 venueId 需遍历其可用 sportId 各查一次
- 曾遇 WAF 418（境外 IP + TLS 指纹）→ 见 ops.md
