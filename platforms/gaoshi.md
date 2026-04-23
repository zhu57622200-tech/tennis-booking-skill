# 高时运动社区（yunvip123）

订场指引：微信搜「高时运动社区」→ 网球场

Base: `https://room.yunvip123.cn`
特殊 Header: **`X-Merchant-Id: 471151067730944`**
固定 token（非用户登录态）：`roomMini-fe5cd196d7ff4dca8b71a5141e8bfdf4`

## 核心 API：查场地可用时段

```
POST /prod-api/room/smallProgram/bookingBoard
Headers:
  Content-Type: application/json
  X-Merchant-Id: 471151067730944
Body(JSON):
  {
    "deskTypeId": "471751330642944",
    "shopName": "高时运动社区网球馆",
    "shopId": "471657394286592",
    "token": "roomMini-fe5cd196d7ff4dca8b71a5141e8bfdf4",
    "date": "YYYY-MM-DD"
  }
```

返回字段路径：`itemArr[]`（扁平数组，每元素代表一个时段）：
- `deskName` 场地名（例 "网球1号场"）
- `businessBegins` / `businessEnds` 时段
- `status` 状态
- `money` 价格

判断规则：
- **可用** = `status == 0`
- **已订** = `status == 2`

## 场馆列表

| shopId | deskTypeId | X-Merchant-Id | 名称 | 区域 | 地址 | 类型 | 场数 | 时段 | 价格 |
|---|---|---|---|---|---|---|---|---|---|
| 471657394286592 | 471751330642944 | 471151067730944 | 高时运动社区网球馆 | 龙岗 | 坂田街道环城南路22号 | ☀️室外硬地 | 4片（1-4号） | 30分钟为单位，最少60分钟起订 | ¥50/半时（低峰）或 ¥130/半时（高峰） |

## 注意事项

- token 是固定字符串（非用户登录态），请求体里必带
- `X-Merchant-Id` 必须在 Header 中
- 最少 60 分钟起订（连续两个 30 分钟时段）
