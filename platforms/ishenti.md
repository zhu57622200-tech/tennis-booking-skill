# i深体（KOCA）

订场指引：微信搜「i深体」→ 搜场馆名 → 网球

Base: `https://sports.sztyzx.com.cn`

## 签名算法（必须）

每次请求需计算 `Timestamp` + `Sign`：

- `Timestamp` = 当前 Unix 秒（字符串）
- `body_str` = 紧凑 JSON（无空格，等价 `json.dumps(body, separators=(',',':'))`）
- `Sign` = `md5("Timestamp" + Timestamp + "#&!6" + body_str)` 的十六进制
- 密钥固定为字面量 `#&!6`
- 注意：拼接串前缀是字面字符串 `Timestamp`（不是变量名），后面再接时间戳

## 核心 API：查场地可用时段

```
POST /module-stadium/stadiumRoundInfo/list
Headers:
  Content-Type: application/json
  Timestamp: {ts}
  Sign: {sign}
  （不需要 Authorization）
Body(JSON，紧凑，与签名体一致):
  {
    "sportscatId": {见下表},
    "groundtypeId": {见下表},
    "stadiumId": "{见下表，字符串}",
    "useDate": "YYYY-MM-DD",
    "publicType": 2,
    "isPriceEmpty": 1,
    "applicationId": "4",
    "qryPriceFlag": 1,
    "auditFlag": 3
  }
```

返回字段路径：`body[]`，每元素字段：
- `placeName` 场地名
- `startTime` / `endTime` 时段
- `roundStatus` 状态
- `indoorOrOutdoor` 室内外（1=室内, 2=室外）
- `priceInfoList[0].realprice` **必须用 realprice（实际零售价）**；`price` 是会员/优惠价，不准

判断规则：
- **可用** = `roundStatus == 1`
- 其他状态：`2` 已订、`4` 锁定、`5` 锁定（教学占用）

## 场馆列表

| stadiumId | sportscatId | groundtypeId | 场馆 | 区域 | 片数 | 类型 | 地址 |
|---|---|---|---|---|---|---|---|
| 868 | 1621 | 1744 | 深圳市体育中心 | 福田 | 7片 | ☀️室外 | 笋岗西路体育中心 |
| 874 | 1633 | 1774 | 沙河生态体育公园 | 南山 | 5片 | ☀️室外+🌿人造草 | 沙河东路 |
| 583 | 937  | 967  | 莲花二村网球场 | 福田 | 2片 | ☀️室外 | 莲花二村内 |

## 注意事项

- 每个场馆的 `sportscatId` 和 `groundtypeId` 都不一样，必须按上表取值，**禁止猜测**
- 添加新 i深体 场馆必须抓包获取三参数
- 价格必须取 `realprice`
