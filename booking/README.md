# Booking API

[English](#english) · [中文](#中文)

## English

This repo reads public Booking data with Python or curl. You can search hotels and stays by destination and read a property's details, guest reviews, and room prices. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 4 capabilities: <https://everyinfra.com/en/booking-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/booking
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search Tokyo --out hotels.csv
python main.py hotel "<hotel url>" --out hotel.json
python main.py reviews "<hotel url>" --out reviews.csv
python main.py prices "<hotel url>" --out prices.csv
```

- For `hotel`, `reviews` and `prices`, pass one property's /hotel/ page link. The `url` from a `search` result works; a destination search page does not.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"booking","action":"search","params":{"keyword":"Tokyo"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `profile`, `reviews`, and `prices` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `profile` | $1.39 |
| `reviews` | $1.39 |
| `prices` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.

### All endpoints and prices

4 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Details | `profile` | $1.39 |
| Reviews | `reviews` | $1.39 |
| Prices | `prices` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/booking-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `type` | Record type; values depend on the capability (for example video / image / text). |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `stars` | Hotel star class (1–5), an official rating of the property's facilities. **It is not the same thing as the guest rating in rating.** |
| `address` | Full address, passed through as is. |
| `city` | City name in the platform's language, not normalized. |
| `country` | Country or region: a full name or an ISO code depending on the platform, not normalized. |
| `latitude` | Latitude. |
| `longitude` | Longitude. |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `category_ratings` | Category scores, each with a name (such as cleanliness or location) and a score; absent when there are none. |
| `image_urls` | Array of image links in the platform's display order; absent when there are no images. |
| `facilities` | Facility and service names, in the order of the page's groups; absent when there are none. |
| `breakfast` | Breakfast note (included, not included or extra). |

All parameters and fields: <https://everyinfra.com/en/booking-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_en_fields_search>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `type` | Record type; values depend on the capability (for example video / image / text). |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `stars` | Hotel star class (1–5), an official rating of the property's facilities. **It is not the same thing as the guest rating in rating.** |
| `address` | Full address, passed through as is. |
| `city` | City name in the platform's language, not normalized. |
| `country` | Country or region: a full name or an ISO code depending on the platform, not normalized. |
| `latitude` | Latitude. |
| `longitude` | Longitude. |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `category_ratings` | Category scores, each with a name (such as cleanliness or location) and a score; absent when there are none. |
| `image_urls` | Array of image links in the platform's display order; absent when there are no images. |
| `facilities` | Facility and service names, in the order of the page's groups; absent when there are none. |

All parameters and fields: <https://everyinfra.com/en/booking-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_en_fields_profile>

#### `reviews` (reviews)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `stay_date` | The month the reviewer stayed, useful for judging how recent the review is. |
| `author_name` | Author's display name. |
| `room_name` | Room type name. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text_positive` | The positive part of the review: Booking asks reviewers to fill in what they liked and disliked separately. |
| `owner_response` | The business's public reply to this review: text, author_name and posted_at; absent when there is no reply. |
| `text_negative` | The negative part of the review. |

All parameters and fields: <https://everyinfra.com/en/booking-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_en_fields_reviews>

#### `prices` (prices)

| Field | Meaning |
|---|---|
| `url` | Link to the record on the platform. |
| `hotel_name` | Hotel name. |
| `check_in` | Check-in date this price row is for, YYYY-MM-DD (prices). |
| `check_out` | Check-out date this price row is for, YYYY-MM-DD (prices). |
| `currency` | Currency code of the price (for example CNY, USD). |
| `is_sold_out` | Whether this room type is sold out. |
| `availability_status` | Room availability status (available, few left, sold out). |
| `rate_options_count` | Number of rate options available for this room type. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `id` | The record's unique ID on the platform. |
| `room_name` | Room type name. |
| `bed_type` | Bed type description. |
| `max_guests` | Maximum number of guests for this room type. |
| `room_size_sqm` | Room area, in square meters. |
| `price` | Price as a number without a currency symbol; see currency. |
| `taxes_included` | Whether the quoted price already includes taxes and fees. |
| `rooms_left` | Number of rooms left. |
| `meal_plan` | Meal plan (breakfast included, half board, full board and so on). |
| `is_refundable` | Whether it can be cancelled for free. |

All parameters and fields: <https://everyinfra.com/en/booking-api/prices?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_en_fields_prices>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search Tokyo --out hotels.csv` | 2026-11-29 18:56 | 10 | $0.001389 |
| `python main.py hotel "<hotel url>" --out hotel.json` | 2026-11-29 18:57 | 1 | $0.001389 |
| `python main.py reviews "<hotel url>" --out reviews.csv` | 2026-11-29 18:58 | 20 | $0.001389 |
| `python main.py prices "<hotel url>" --out prices.csv` | 2026-11-29 18:59 | 8 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Booking 公开数据：按目的地搜酒店和住宿，读住宿资料、住客点评和房型价格。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39，失败不收费。这个平台全部 4 个接口：<https://everyinfra.com/booking-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/booking
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search Tokyo --out hotels.csv
python main.py hotel "<酒店链接>" --out hotel.json
python main.py reviews "<酒店链接>" --out reviews.csv
python main.py prices "<酒店链接>" --out prices.csv
```

- `hotel`、`reviews`、`prices` 传单个住宿的 /hotel/ 页面链接，可用 `search` 结果里的 `url`；不要传目的地搜索页。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"booking","action":"search","params":{"keyword":"Tokyo"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`profile`、`reviews`、`prices` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 价格与房型 | `prices` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 4 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 价格与房型 | `prices` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/booking-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `name` | 名称。 |
| `type` | 记录类型，取值随能力而定（如 video / image / text）。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `stars` | 酒店星级（1–5），是官方评定的硬件等级，**与住客评分 rating 不是一回事**。 |
| `address` | 详细地址，原文透传。 |
| `city` | 城市名，用原平台的语言书写，未做中英归一。 |
| `country` | 国家或地区。 |
| `latitude` | 纬度。 |
| `longitude` | 经度。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `category_ratings` | 分项评分列表，每项含名称（name，如清洁度、位置）和分数（score）；没有时不出现这个字段。 |
| `image_urls` | 图片链接数组，按平台展示顺序；没有图片时不出现这个字段。 |
| `facilities` | 设施与服务名称列表，按页面分组顺序展开；没有时不出现这个字段。 |
| `breakfast` | 早餐说明（含/不含/需加购）。 |

完整参数和字段：<https://everyinfra.com/booking-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_zh_fields_search>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `name` | 名称。 |
| `type` | 记录类型，取值随能力而定（如 video / image / text）。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `stars` | 酒店星级（1–5），是官方评定的硬件等级，**与住客评分 rating 不是一回事**。 |
| `address` | 详细地址，原文透传。 |
| `city` | 城市名，用原平台的语言书写，未做中英归一。 |
| `country` | 国家或地区。 |
| `latitude` | 纬度。 |
| `longitude` | 经度。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `category_ratings` | 分项评分列表，每项含名称（name，如清洁度、位置）和分数（score）；没有时不出现这个字段。 |
| `image_urls` | 图片链接数组，按平台展示顺序；没有图片时不出现这个字段。 |
| `facilities` | 设施与服务名称列表，按页面分组顺序展开；没有时不出现这个字段。 |

完整参数和字段：<https://everyinfra.com/booking-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_zh_fields_profile>

#### `reviews`（评价）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `rating` | 评分。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `stay_date` | 点评人实际入住的月份，用于判断评价的新鲜度。 |
| `author_name` | 作者昵称（显示名）。 |
| `room_name` | 房型名称。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |
| `title` | 标题。 |
| `text_positive` | 点评里的正面部分，Booking 把好评差评拆成两栏填写。 |
| `owner_response` | 酒店对该条点评的回复。 |
| `text_negative` | 点评里的负面部分。 |

完整参数和字段：<https://everyinfra.com/booking-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_zh_fields_reviews>

#### `prices`（价格与房型）

| 字段 | 含义 |
|---|---|
| `url` | 该记录在原平台上的可访问链接。 |
| `hotel_name` | 酒店名称。 |
| `check_in` | 这一行价格对应的入住日期，格式 YYYY-MM-DD（prices）。 |
| `check_out` | 这一行价格对应的退房日期，格式 YYYY-MM-DD（prices）。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `is_sold_out` | 该房型是否已售罄。 |
| `availability_status` | 房态（可订/剩余紧张/售罄）。 |
| `rate_options_count` | 该房型下可选的价格方案数量。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `id` | 该记录在原平台上的唯一标识。 |
| `room_name` | 房型名称。 |
| `bed_type` | 床型描述。 |
| `max_guests` | 该房型最多入住人数。 |
| `room_size_sqm` | 房间面积，平方米。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `taxes_included` | 报价是否已含税费。 |
| `rooms_left` | 剩余房间数。 |
| `meal_plan` | 餐食方案（含早/半食宿/全食宿等）。 |
| `is_refundable` | 是否可免费取消。 |

完整参数和字段：<https://everyinfra.com/booking-api/prices?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_zh_fields_prices>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search Tokyo --out hotels.csv` | 2026-11-29 18:56 | 10 | $0.001389 |
| `python main.py hotel "<酒店链接>" --out hotel.json` | 2026-11-29 18:57 | 1 | $0.001389 |
| `python main.py reviews "<酒店链接>" --out reviews.csv` | 2026-11-29 18:58 | 20 | $0.001389 |
| `python main.py prices "<酒店链接>" --out prices.csv` | 2026-11-29 18:59 | 8 | $0.001389 |

`profile` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": 2708004,
  "type": "guest_house",
  "text": "About this propertyComfortable Accommodations: HISAYO'S INN …"
}
```
