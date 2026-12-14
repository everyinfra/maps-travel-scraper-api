# Yandex API

[English](#english) · [中文](#中文)

## English

This repo reads public Yandex data with Python or curl. You can find businesses on Yandex Maps by keyword, read a business's reviews, and search Yandex Market products. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 to $22.39 per 1,000 calls, and failed calls are not charged. All 3 capabilities: <https://everyinfra.com/en/yandex-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/yandex
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py places coffee --out places.csv
python main.py reviews "<business url>" --out reviews.csv
python main.py market "iphone 15" --out market.csv
```

- `places` searches businesses on Yandex Maps, in Moscow by default; use `--location` for another city.
- For `reviews`, pass a business link or business id from Yandex Maps, the `url` of a `places` result; not a Market product link.
- `market` searches Yandex Market products, which is a different data set from map businesses; use `--city` to change the city.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"yandex","action":"search","params":{"keyword":"coffee"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `reviews` and `market` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `reviews` | $1.39 |
| `market` | $22.39 |

- Billing is per call, about $0.0014 to $0.0224 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- `search` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.
- `reviews` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.
- `market` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.

### All endpoints and prices

3 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Market | `market` | $22.39 |
| Reviews | `reviews` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/yandex-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `address` | Full address, passed through as is. |
| `city` | City name in the platform's language, not normalized. |
| `country` | Country or region: a full name or an ISO code depending on the platform, not normalized. |
| `categories` | Business categories. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `phone` | Contact phone number, passed through without format normalization. |
| `website` | External website entered by the account or business. |
| `lat` | Latitude. |
| `lng` | Longitude. |
| `is_open_now` | Whether the business is open now. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/yandex-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_en_fields_search>

#### `reviews` (reviews)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `language` | Content language code (for example zh, en) as judged by the platform; it can be wrong. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `dislike_count` | Number of dislikes. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `author_name` | Author's display name. |
| `owner_reply` | Business owner's reply. |
| `business_id` | Business ID. |
| `business_name` | Business name. |
| `business_rating` | Business rating. |
| `business_review_count` | Number of reviews of the business. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/yandex-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_en_fields_reviews>

#### `market` (market)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `price` | Price as a number without a currency symbol; see currency. |
| `currency` | Currency code of the price (for example CNY, USD). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_count` | Number of people who rated. null means not disclosed, not 0. |
| `stock` | Stock quantity. |
| `is_available` | Whether the item is in stock. |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |
| `shop_name` | Shop name (used for marketplace categories). |

All parameters and fields: <https://everyinfra.com/en/yandex-api/market?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_en_fields_market>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py places coffee --out places.csv` | 2026-12-06 09:35 | 10 | $0.001389 |
| `python main.py reviews "<business url>" --out reviews.csv` | 2026-12-06 09:35 | 20 | $0.001389 |
| `python main.py market "iphone 15" --out market.csv` | 2026-12-06 09:36 | 20 | $0.022389 |

## 中文

本仓库用 Python 或 curl 读 Yandex 公开数据：在 Yandex 地图上按关键词找商户，读商户评价，并按关键词搜 Yandex Market 商品。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39 到 $22.39，失败不收费。这个平台全部 3 个接口：<https://everyinfra.com/yandex-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/yandex
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py places coffee --out places.csv
python main.py reviews "<商户链接>" --out reviews.csv
python main.py market "iphone 15" --out market.csv
```

- `places` 在 Yandex 地图上找商户，默认在莫斯科找，换城市用 `--location`。
- `reviews` 传地图商户链接或商户 ID，用 `places` 结果里的 `url`；不是 Market 商品链接。
- `market` 搜的是 Yandex Market 商品，和地图商户不是同一份数据；换城市用 `--city`。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"yandex","action":"search","params":{"keyword":"coffee"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`reviews`、`market` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 市场与地点搜索 | `market` | $22.39 |

- 按调用次数计费，每次约 $0.0014 到 $0.0224。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `search` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。
- `reviews` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。
- `market` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。

### 全部接口和价格

这个平台线上共 3 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 市场与地点搜索 | `market` | $22.39 |
| 评价 | `reviews` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/yandex-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `address` | 详细地址，原文透传。 |
| `city` | 城市名，用原平台的语言书写，未做中英归一。 |
| `country` | 国家或地区。 |
| `categories` | 商家分类。 |
| `rating` | 评分。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `phone` | 联系电话，原文透传，未做号码格式归一。 |
| `website` | 账号或商家填写的外链网址。 |
| `lat` | 纬度。 |
| `lng` | 经度。 |
| `is_open_now` | 当前是否营业。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/yandex-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_zh_fields_search>

#### `reviews`（评价）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `rating` | 评分。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `language` | 内容语言代码（如 zh、en），由平台判定，可能不准。 |
| `like_count` | 点赞数。 |
| `dislike_count` | 点踩数。 |
| `comment_count` | 评论数。 |
| `author_name` | 作者昵称（显示名）。 |
| `owner_reply` | 商家回复。 |
| `business_id` | 商家 ID。 |
| `business_name` | 商家名称。 |
| `business_rating` | 商家评分。 |
| `business_review_count` | 商家评价数。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/yandex-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_zh_fields_reviews>

#### `market`（市场与地点搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `rating` | 评分。 |
| `rating_count` | 参与评分的人数。 |
| `stock` | 库存。 |
| `is_available` | 是否有货。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |
| `shop_name` | 店铺名（市场类目用）。 |

完整参数和字段：<https://everyinfra.com/yandex-api/market?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_zh_fields_market>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py places coffee --out places.csv` | 2026-12-06 09:35 | 10 | $0.001389 |
| `python main.py reviews "<商户链接>" --out reviews.csv` | 2026-12-06 09:35 | 20 | $0.001389 |
| `python main.py market "iphone 15" --out market.csv` | 2026-12-06 09:36 | 20 | $0.022389 |

`search` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "99373919726",
  "text": "Садовая-Самотёчная ул., 8, Москва",
  "rating": "5",
  "review_count": "257",
  "rating_scale": "5"
}
```
