# 网球场 OPS（运维：加新场馆 / 排错）

按需加载。日常查场不读本文件。

## 添加新场馆 5 步流程

### Step 1：判断平台类型 — 拿到 wxapkg

在 PC 微信打开该小程序，到以下路径按修改时间排序，最新一个就是 wxapkg 文件：

- **Windows**：`C:\Users\{用户名}\AppData\Roaming\Tencent\xwechat\radium\users\{hash}\applet\packages\`
- **macOS**：`~/Library/Containers/com.tencent.xinWeChat/Data/Library/Application Support/com.tencent.xinWeChat/{version}/{hash}/WeApp/LocalCache/release/`

### Step 2：反编译

```
wedecode -o 输出目录 wxapkg文件路径
```

### Step 3：识别系统类型

反编译代码里搜域名特征：

| 代码里出现 | 系统 | 处理方式 |
|---|---|---|
| `pospal.cn` | Pospal | 只需找 StoreId |
| `wtt.huangxuansoft.cn` | 深铁文体通 | 找 venueId + sportId |
| `sports.sztyzx.com.cn` | i深体 | 需 stadiumId + sportscatId + groundtypeId |
| `x-saas.com` | x-saas | 找 ArenaId |
| `room.yunvip123.cn` | yunvip123 | 找 shopId / deskTypeId / X-Merchant-Id |

### Step 4：获取关键参数

- **Pospal**：Stream 抓包看请求头 `STOREID` 和 `Host`。连锁店用 `NearbyStoreList` 获取全部分店，用 `GetStoreDataFast` 确认名称。
- **深铁文体通**：用 API `GET /mini/venue/venueList?typeId=55` 可自动发现新场馆，`GET /mini/venue/make?venueId=&sportId=&makeDate=` 验证。
- **i深体**：在小程序点进该场馆网球订场页，Stream 抓 `stadiumRoundInfo/list` 请求体，记录 `sportscatId`/`groundtypeId`/`stadiumId`。⚠️ 每馆三值都不同，禁止猜测。
- **x-saas**：从订场 URL 提取 `ArenaId`，调 `Booking.ashx?action=GetSeatMap&ArenaId=&DateTime=&CardTypeId=208&IsPrivilege=0` 验证。
- **yunvip123**：抓 `bookingBoard` 请求的 Header `X-Merchant-Id` 与 Body 里的 `shopId` / `deskTypeId` / `token`。

### Step 5：验证并录入

调 API 确认能返回数据后，把场馆写进对应 `platforms/xxx.md` 的"场馆列表"表格：名称、区域、地址、类型、API 参数、订场指引。

## 排错

- **接口返回 418 / 403（深铁文体通 WAF）**：原因是代理走了境外 IP，TLS 指纹被拦。方案：`curl_cffi` + `impersonate="chrome"`；代理配置国内流量走直连。遇 418 先用 `api.ipify.org` 测出口 IP 是否为国内。
- **i深体 Sign 验签失败**：确保签名用的 body 和发送的 body 是同一个紧凑 JSON 字符串（字段顺序、无空格都要一致）；`Timestamp` 字面量要在前缀。
- **i深体价格不对**：必须取 `priceInfoList[0].realprice`，不要用 `price`（会员价）。
- **Pospal 出"匹克球"**：按 `projectName` 或 `classRoomName` 过滤，排除含"匹克"的场。
- **场馆类型描述错误**：不盲信 API 的 `projectName`。已知：保税网球中心（泛思博特）实际是 🏙️ 楼顶，不是室内。

## 通用约定

- 所有查询 API 都不需要用户登录态（高时需要固定 token 字符串）
- 跨平台并行，同平台内请求间隔 0.3s，不做定时轮询，只在用户查询时调 API
- 泛思博特 30 店串行约 9 秒，总查询约 10 秒
