# Realtor API

[English](#english) · [中文](#中文)

## English

This repo reads public Realtor data with Python or curl. You can search listings by ZIP code or city, read a listing's details, and find agents in a city. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 3 capabilities: <https://everyinfra.com/en/realtor-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/realtor
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py listings "Austin, TX" --out listings.csv
python main.py property "<listing url>" --out property.json
python main.py agents "Austin, TX" --out agents.csv
```

- For `listings` and `agents`, pass a five-digit US ZIP code or "City, ST" (for example Austin, TX).
- For `property`, pass a listing link that ends in _M<digits>-<digits>, the `url` from a `listings` result.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"realtor","action":"property_search","params":{"keyword":"Austin, TX"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `property_detail` and `search` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `property_search` | $1.39 |
| `property_detail` | $1.39 |
| `search` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- `property_search` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.
- `search` is billed by the rows you ask for: every 100 rows count as one call, and blocks that come back with no rows are not charged.

### All endpoints and prices

3 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Property search | `property_search` | $1.39 |
| Property details | `property_detail` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/realtor-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `property_search` (property search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `status` | Listing status (for sale, sold, pending and so on). |
| `price` | Price as a number without a currency symbol; see currency. |
| `listed_at` | Listing time. |
| `property_type` | Property type. |
| `beds` | Number of bedrooms. |
| `baths` | Number of bathrooms; can be a fraction (1.5 = one full bath plus one half bath). |
| `area_sqft` | Interior area in square feet. |
| `lot_sqft` | Lot area in square feet. |
| `year_built` | Year built. |
| `address` | Full address, passed through as is. |
| `city` | City name in the platform's language, not normalized. |
| `state` | State. |
| `postal_code` | Postal code. |
| `county` | County. |
| `lat` | Latitude. |
| `lng` | Longitude. |
| `image_url` | Image link. |
| `photo_count` | Number of listing photos. |
| `is_new_listing` | Whether the listing is new. |
| `advertiser_emails` | List of contact emails of the listing advertiser (agent or brokerage) (property_search). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `is_price_reduced` | Whether the price has been reduced. |
| `sold_at` | Sale time. |

All parameters and fields: <https://everyinfra.com/en/realtor-api/property_search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_en_fields_property_search>

#### `property_detail` (property details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `status` | Listing status (for sale, sold, pending and so on). |
| `price` | Price as a number without a currency symbol; see currency. |
| `updated_at` | Time the information was last updated. |
| `property_type` | Property type. |
| `beds` | Number of bedrooms. |
| `baths` | Number of bathrooms; can be a fraction (1.5 = one full bath plus one half bath). |
| `area_sqft` | Interior area in square feet. |
| `year_built` | Year built. |
| `address` | Full address, passed through as is. |
| `city` | City name in the platform's language, not normalized. |
| `state` | State. |
| `postal_code` | Postal code. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/realtor-api/property_detail?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_en_fields_property_detail>

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `office_name` | Name of the real estate office. |
| `broker_name` | Brokerage name. |
| `city` | City name in the platform's language, not normalized. |
| `state` | State. |
| `postal_code` | Postal code. |
| `country` | Country or region: a full name or an ISO code depending on the platform, not normalized. |
| `license_no` | Agent's professional license number, which can be used to verify credentials officially. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `active_listings` | Number of the agent's current active listings. |
| `recently_sold` | Number of properties the agent sold recently. |
| `price_min` | Lower bound of the price range (used in the agent's sold price range). |
| `price_max` | Upper bound of the price range. |
| `specialties` | Agent's areas of specialty. |
| `served_areas` | Areas served. |
| `emails` | Contact email addresses (a record can have several), passed through as is with duplicates removed. |
| `phones` | Contact phone numbers (public information of the agent). |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |
| `languages` | Languages the agent speaks. |

All parameters and fields: <https://everyinfra.com/en/realtor-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_en_fields_search>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py listings "Austin, TX" --out listings.csv` | 2026-12-06 09:41 | 20 | $0.001389 |
| `python main.py property "<listing url>" --out property.json` | 2026-12-06 09:42 | 1 | $0.001389 |
| `python main.py agents "Austin, TX" --out agents.csv` | 2026-12-06 09:42 | 100 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Realtor 公开数据：按邮编或城市搜房源，读房源详情，按城市找经纪人。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39，失败不收费。这个平台全部 3 个接口：<https://everyinfra.com/realtor-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/realtor
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py listings "Austin, TX" --out listings.csv
python main.py property "<房源链接>" --out property.json
python main.py agents "Austin, TX" --out agents.csv
```

- `listings` 和 `agents` 传美国五位邮编或「城市, 州缩写」（如 Austin, TX）。
- `property` 传带 _M数字-数字 后缀的房源链接，用 `listings` 结果里的 `url`。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"realtor","action":"property_search","params":{"keyword":"Austin, TX"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`property_detail`、`search` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 房源搜索 | `property_search` | $1.39 |
| 房源详情 | `property_detail` | $1.39 |
| 关键词搜索 | `search` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `property_search` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。
- `search` 按要的条数计费，每 100 条算一次调用，没返回数据的部分不收费。

### 全部接口和价格

这个平台线上共 3 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 房源搜索 | `property_search` | $1.39 |
| 房源详情 | `property_detail` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/realtor-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `property_search`（房源搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `status` | 房源状态（在售/已售/待定等）。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `listed_at` | 挂牌时间。 |
| `property_type` | 房屋类型。 |
| `beds` | 卧室数量。 |
| `baths` | 卫生间数量，可能是小数（1.5 = 一全卫加一半卫）。 |
| `area_sqft` | 室内面积，平方英尺。 |
| `lot_sqft` | 地块面积，平方英尺。 |
| `year_built` | 建成年份。 |
| `address` | 详细地址，原文透传。 |
| `city` | 城市名，用原平台的语言书写，未做中英归一。 |
| `state` | 州。 |
| `postal_code` | 邮编。 |
| `county` | 所属县。 |
| `lat` | 纬度。 |
| `lng` | 经度。 |
| `image_url` | 图片链接。 |
| `photo_count` | 房源照片数量。 |
| `is_new_listing` | 是否为新上架房源。 |
| `advertiser_emails` | 房源挂牌方（经纪人、经纪公司）的联系邮箱列表（property_search）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `is_price_reduced` | 是否已降价。 |
| `sold_at` | 成交时间。 |

完整参数和字段：<https://everyinfra.com/realtor-api/property_search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_zh_fields_property_search>

#### `property_detail`（房源详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `status` | 房源状态（在售/已售/待定等）。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `updated_at` | 信息更新时间。 |
| `property_type` | 房屋类型。 |
| `beds` | 卧室数量。 |
| `baths` | 卫生间数量，可能是小数（1.5 = 一全卫加一半卫）。 |
| `area_sqft` | 室内面积，平方英尺。 |
| `year_built` | 建成年份。 |
| `address` | 详细地址，原文透传。 |
| `city` | 城市名，用原平台的语言书写，未做中英归一。 |
| `state` | 州。 |
| `postal_code` | 邮编。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/realtor-api/property_detail?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_zh_fields_property_detail>

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `office_name` | 经纪办公室名称。 |
| `broker_name` | 经纪公司名称。 |
| `city` | 城市名，用原平台的语言书写，未做中英归一。 |
| `state` | 州。 |
| `postal_code` | 邮编。 |
| `country` | 国家或地区。 |
| `license_no` | 经纪人执业牌照号，可用于官方核验资质。 |
| `rating` | 评分。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `active_listings` | 该经纪人当前在售房源数。 |
| `recently_sold` | 该经纪人近期成交房源数。 |
| `price_min` | 价格区间下限（经纪人成交区间里用）。 |
| `price_max` | 价格区间上限。 |
| `specialties` | 经纪人专长领域。 |
| `served_areas` | 服务区域。 |
| `emails` | 联系邮箱（经纪人公开信息）。 |
| `phones` | 联系电话（经纪人公开信息）。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |
| `languages` | 经纪人可用语言。 |

完整参数和字段：<https://everyinfra.com/realtor-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_zh_fields_search>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py listings "Austin, TX" --out listings.csv` | 2026-12-06 09:41 | 20 | $0.001389 |
| `python main.py property "<房源链接>" --out property.json` | 2026-12-06 09:42 | 1 | $0.001389 |
| `python main.py agents "Austin, TX" --out agents.csv` | 2026-12-06 09:42 | 100 | $0.001389 |

`property_detail` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "9615207007",
  "title": "1805 E 18th St Unit 3",
  "price": 995000,
  "updated_at": "2026-12-06T01:18:09+00:00"
}
```
