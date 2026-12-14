# Airbnb API

[English](#english) · [中文](#中文)

## English

This repo reads public Airbnb data with Python or curl. You can search Airbnb listings by city and read a listing's details, guest reviews, and availability calendar. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 5 capabilities: <https://everyinfra.com/en/airbnb-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/airbnb
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search London --out listings.csv
python main.py listing "<listing url>" --out listing.json
python main.py reviews "<listing url>" --out reviews.csv
python main.py calendar "<listing url>" --out calendar.csv
```

- For `search`, pass a city, area or destination (for example London), not a host name or listing id.
- For `listing`, `reviews` and `calendar`, pass a /rooms/<listing id> link or the listing id. The `url` from a `search` result works.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"airbnb","action":"search","params":{"keyword":"London"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `property_detail`, `reviews`, and `calendar` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `property_detail` | $1.39 |
| `reviews` | $1.39 |
| `calendar` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.

### All endpoints and prices

5 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Property details | `property_detail` | $1.39 |
| Reviews | `reviews` | $1.39 |
| Host profiles | `host` | $1.39 |
| Availability calendar | `calendar` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/airbnb-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `property_type` | Listing type (apartment, villa, guesthouse and so on). |
| `person_capacity` | Maximum number of guests. |
| `price` | Price as a number without a currency symbol; see currency. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `lat` | Latitude. |
| `lng` | Longitude. |
| `location` | Location description passed through as is; the format varies by platform. |
| `host_name` | Name of the host. |
| `amenities` | List of amenities (WiFi, kitchen, washer and so on). |
| `image_url` | Image link. |
| `check_in` | Check-in date of the stay this result is for, YYYY-MM-DD. |
| `check_out` | Check-out date of the stay this result is for, YYYY-MM-DD. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/airbnb-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_en_fields_search>

#### `property_detail` (property details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `property_type` | Listing type (apartment, villa, guesthouse and so on). |
| `room_type` | Room type (entire place, private room, shared room). |
| `person_capacity` | Maximum number of guests. |
| `bathrooms` | Number of bathrooms. |
| `beds` | Number of beds. |
| `location` | Location description passed through as is; the format varies by platform. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `host_name` | Name of the host. |
| `is_superhost` | Whether the host is a Superhost. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/airbnb-api/property_detail?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_en_fields_property_detail>

#### `reviews` (reviews)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `language` | Content language code (for example zh, en) as judged by the platform; it can be wrong. |
| `author_name` | Author's display name. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/airbnb-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_en_fields_reviews>

#### `calendar` (availability calendar)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `date` | The date this calendar entry refers to. |
| `available` | Whether the date can be booked. |
| `available_for_checkin` | Whether the date can be used as a check-in day. |
| `available_for_checkout` | Whether the date can be used as a check-out day. |
| `bookable` | Whether it can be booked now. |
| `min_nights` | Minimum number of nights per stay. |
| `max_nights` | Maximum number of nights per stay. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/airbnb-api/calendar?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_en_fields_calendar>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search London --out listings.csv` | 2026-11-29 18:55 | 20 | $0.001389 |
| `python main.py listing "<listing url>" --out listing.json` | 2026-11-29 18:55 | 1 | $0.001389 |
| `python main.py reviews "<listing url>" --out reviews.csv` | 2026-11-29 18:56 | 20 | $0.001389 |
| `python main.py calendar "<listing url>" --out calendar.csv` | 2026-11-29 18:56 | 31 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Airbnb 公开数据：按城市搜房源，读房源详情、房客评价和可订日历。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39，失败不收费。这个平台全部 5 个接口：<https://everyinfra.com/airbnb-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/airbnb
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search London --out listings.csv
python main.py listing "<房源链接>" --out listing.json
python main.py reviews "<房源链接>" --out reviews.csv
python main.py calendar "<房源链接>" --out calendar.csv
```

- `search` 传城市、区域或目的地名称（如 London），不是房东名或房源 ID。
- `listing`、`reviews`、`calendar` 传 /rooms/<房源 ID> 链接或房源 ID，可用 `search` 结果里的 `url`。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"airbnb","action":"search","params":{"keyword":"London"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`property_detail`、`reviews`、`calendar` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 房源详情 | `property_detail` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 房源可订日历 | `calendar` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 5 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 房源详情 | `property_detail` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 房东资料 | `host` | $1.39 |
| 房源可订日历 | `calendar` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/airbnb-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `property_type` | 房源类型（公寓/别墅/民宿等）。 |
| `person_capacity` | 可住人数上限。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `rating` | 评分。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `lat` | 纬度。 |
| `lng` | 经度。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `host_name` | 房东名称。 |
| `amenities` | 设施清单（WiFi/厨房/洗衣机等）。 |
| `image_url` | 图片链接。 |
| `check_in` | 这条结果对应的那次住宿的入住日期，格式 YYYY-MM-DD。 |
| `check_out` | 这条结果对应的那次住宿的退房日期，格式 YYYY-MM-DD。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/airbnb-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_zh_fields_search>

#### `property_detail`（房源详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `property_type` | 房源类型（公寓/别墅/民宿等）。 |
| `room_type` | 房间类型（整套/独立房间/合住房间）。 |
| `person_capacity` | 可住人数上限。 |
| `bathrooms` | 卫生间数。 |
| `beds` | 床位数。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `rating` | 评分。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `host_name` | 房东名称。 |
| `is_superhost` | 是否为超赞房东。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/airbnb-api/property_detail?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_zh_fields_property_detail>

#### `reviews`（评价）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `rating` | 评分。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `language` | 内容语言代码（如 zh、en），由平台判定，可能不准。 |
| `author_name` | 作者昵称（显示名）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/airbnb-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_zh_fields_reviews>

#### `calendar`（房源可订日历）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `date` | 该日历项对应的日期。 |
| `available` | 该日期是否可订。 |
| `available_for_checkin` | 该日期是否可作为入住日。 |
| `available_for_checkout` | 该日期是否可作为退房日。 |
| `bookable` | 当前是否可预订。 |
| `min_nights` | 最少连住晚数。 |
| `max_nights` | 最多连住晚数。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/airbnb-api/calendar?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_zh_fields_calendar>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search London --out listings.csv` | 2026-11-29 18:55 | 20 | $0.001389 |
| `python main.py listing "<房源链接>" --out listing.json` | 2026-11-29 18:55 | 1 | $0.001389 |
| `python main.py reviews "<房源链接>" --out reviews.csv` | 2026-11-29 18:56 | 20 | $0.001389 |
| `python main.py calendar "<房源链接>" --out calendar.csv` | 2026-11-29 18:56 | 31 | $0.001389 |

`property_detail` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "1659276604029181120",
  "title": "Otherwander Soho - Adults Only, Upper Single Nest.",
  "text": "Upper single nest offers a quiet, comfortable stay with soun…",
  "rating": 4.65,
  "review_count": 133,
  "rating_scale": 5
}
```
