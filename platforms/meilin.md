# 梅林昊创（x-saas）

订场指引：微信搜梅林昊创/梅林文体中心，或直达：
`http://mlwtzxwx.x-saas.com/Booking/ArenaBooking.aspx?ArenaId=3`

## 核心 API：查场地可用时段

```
GET http://mlwtzxwx.x-saas.com/Booking/Booking.ashx?action=GetSeatMap&CardTypeId=208&ArenaId={ArenaId}&DateTime=YYYY-MM-DD&IsPrivilege=0
（无需特殊 Headers）
```

返回字段路径：`data[]`，每行一个时段段：
- `SchemeTime` 起始时间（例 `09:00`，默认时长 1 小时：end = start + 1:00）
- `Seats[]` 该时段的场地数组，每元素字段：
  - `SeatName` 场地名
  - `SeatStatus` 状态
  - `Price` 价格（可能为 null）
  - `GuestName` 占用者

判断规则：
- **可用** = `SeatStatus == 0 && GuestName == ""`
- **已订** = `SeatStatus == 10`

## 场馆列表

| ArenaId | 名称 | 区域 | 地址 | 类型 | 场数 |
|---|---|---|---|---|---|
| 3 | 梅林文体中心 | 福田 | 梅林路梅林文体中心 | ☀️室外硬地 | 8片（1-8号） |

## 注意事项

- HTTP 非 HTTPS
- `Price` 可能为 null，按小时制
