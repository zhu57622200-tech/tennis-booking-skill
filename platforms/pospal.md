# Pospal（恒动侨城 + 泛思博特 30 店）

订场指引：
- 恒动侨城 → 微信搜「恒动鹏城体育」→ 侨城店 → 场地预约
- 泛思博特 → 微信搜「泛思博特」→ 选对应门店 → 场地预约

## 核心 API：查场地可用时段

```
POST https://wxservice-stg48.pospal.cn/wxapi/AppointmentVenue/LoadValidClassRoomApptSettingV2
Headers: Content-Type: application/json; STOREID: {store_id}; PSPLVISITORAUTO: API; APPTYPE: 1
Body(JSON): {"dateTime": "YYYY-MM-DD", "userId": {store_id}}
```

返回字段路径：`result.slots[]`，每个元素字段：
- `classRoomName` 场地名
- `beginDatetime` / `endDatetime` 时段
- `cost` 价格
- `status` 状态
- `apptInfo.canApptOrNot` 是否可约
- `classroomInfo.projectName` 运动类型
- `classroomInfo.gapMinutes` 时长（≤30 视为 half，否则 hour）

判断规则：
- **可用** = `status == 0 && apptInfo.canApptOrNot == true`
- **网球过滤** = `classRoomName` 或 `projectName` 含"网球"且不含"匹克"

## 辅助 API

查泛思博特附近门店：
```
POST https://wxservice-stg48.pospal.cn/wxapi/store/NearbyStoreList
Headers: STOREID: 6019826; PSPLVISITORAUTO: API; APPTYPE: 1
Body: {"longitude": 114.05, "latitude": 22.55}
```

查门店详情：
```
POST https://wxservice-stg48.pospal.cn/wxapi/store/GetStoreDataFast
Headers: STOREID: {store_id}; PSPLVISITORAUTO: API; APPTYPE: 1
Body: {"storeId": {store_id}}
```

## 场馆列表

### 恒动侨城
| StoreId | 名称 | 区域 | 地址 | 类型 | 场数 | 时段 |
|---|---|---|---|---|---|---|
| 6010867 | 恒动（侨城）网球匹克球中心 | 南山 | 侨香路6036号活力方舟（侨城）体育公园 | ☀️室外硬地 | 9片（1-9号，过滤匹克球） | 30分钟 |

### 泛思博特 30 店（共用同一 API，换 StoreId）
| StoreId | 名称 | 区域 | 地址 |
|---|---|---|---|
| 6019826 | 皇岗网球中心 | 福田 | 金田路皇岗上围三村88栋 |
| 6019577 | 保税网球中心 | 福田 | 市花路10号东方嘉盛大厦顶楼（🏙️楼顶，非室内） |
| 6019583 | 侨城东网球中心 | 福田 | 白石路7号侨城东车辆段 |
| 6019572 | 深云网球中心 | 南山 | S301南坪快速路nocc大厦深云文体公园 |
| 6019581 | 安托山网球中心 | 南山 | 深云路6号附近 |
| 6003753 | 沙河网球中心 | 南山 | 沙河高尔夫球会 |
| 6003754 | 沙河网球中心2 | 南山 | 南山区沙河 |
| 6003756 | 棕榈泉网球中心 | 南山 | 南山区棕榈泉 |
| 6019569 | 麒麟网球中心 | 南山 | 南海大道3986号麒麟花园A区 |
| 6019582 | 花园城网球中心 | 南山 | 南海大道1090号招商花园城 |
| 6019557 | 南油网球中心 | 南山 | 东滨路与荔林路交叉口裕发商务中心3栋天台 |
| 6019561 | 蛇口网球中心 | 南山 | 公园路45号蛇口体育中心 |
| 6019542 | 坂田网球中心 | 龙岗 | 环城南路5号坂田国际中心D/E栋天台 |
| 6019546 | 五和网球中心 | 龙岗 | 五和大道五和智荟园天台 |
| 6019551 | 大运网球中心 | 龙岗 | 深惠路1422号(大运地铁站13号口) |
| 6019534 | 横岗网球中心 | 龙岗 | 湛宝路横岗文体中心 |
| 6019533 | 正中网球中心 | 龙岗 | 宝荷路隐秀高尔夫球会 |
| 6019549 | 龙胜网球中心 | 龙华 | 布龙路262号 |
| 6019554 | 观湖网球中心 | 龙华 | 观澜高新科技园 |
| 6019547 | 九龙山网球中心 | 龙华 | 新丹路88号九龙山体育公园 |
| 6019579 | 新安网球中心 | 宝安 | 留仙二路4号新安文体中心 |
| 6019568 | 壹方城网球中心 | 宝安 | 海旺角文体中心 |
| 6019545 | 龙泉网球中心 | 宝安 | 龙泉体育园 |
| 6019570 | 大宝路网球中心 | 宝安 | 大宝路运动公园 |
| 6019573 | 新桥公园网球中心 | 宝安 | 沙井北环路84号新桥公园 |
| 6019571 | 新桥网球中心 | 宝安 | 沙井新桥体育中心 |
| 6019575 | 松岗网球中心 | 宝安 | 东方大道松岗体育中心 |
| 6019538 | 长圳网球中心 | 光明 | 光明区凤凰街道地铁长圳车辆段 |
| 6019552 | 明湖网球中心 | 光明 | 油麻岗路167号明湖城市公园 |
| 6019555 | 茅洲河网球中心 | 光明 | 茅洲河体育艺术中心 |

## 注意事项

- 泛思博特 30 店串行约需 9 秒，可做并发或同平台间隔 0.3s
- 泛思博特部分路线曾遇 WAF（见 ops.md 排错说明）
- Pospal 可通过 API 自动发现新场馆
