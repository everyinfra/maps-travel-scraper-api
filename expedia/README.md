# Expedia API

[English](#english) · [中文](#中文)

## English

This repo reads public Expedia data with Python or curl. You can search hotels by destination and read a hotel's details and guest reviews. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 4 capabilities: <https://everyinfra.com/en/expedia-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/expedia
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search Tokyo --out hotels.csv
python main.py hotel "<hotel url>" --out hotel.json
python main.py reviews "<hotel url>" --out reviews.csv
```

- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"expedia","action":"search","params":{"keyword":"Tokyo"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `profile` and `reviews` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `profile` | $1.39 |
| `reviews` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.

### All endpoints and prices

4 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Details | `profile` | $1.39 |
| Reviews | `reviews` | $1.39 |
| Car rental quotes | `car_rental` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/expedia-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `hotel_id` | Hotel ID. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `neighborhood` | Neighborhood. |
| `region` | Region the hotel belongs to. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_label` | Text label for the rating level. |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `price_per_night` | Price per night. |
| `price_total` | Total price: on search it covers the whole stay, on car_rental it covers the whole rental period. |
| `discount_percent` | Discount percentage. |
| `vip_access` | Whether the hotel is an Expedia VIP Access hotel (member-only benefits). |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/expedia-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_en_fields_search>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `hotel_id` | Hotel ID. |
| `hotel_name` | Hotel name. |
| `hotel_url` | Link to the hotel page. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_label` | Text label for the rating level. |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `star_rating` | Hotel star rating, an official facilities classification. |
| `property_type` | Property type (such as hotel or apartment), as Expedia gives it (profile). |
| `address` | Full address, passed through as is. |
| `latitude` | Latitude. |
| `longitude` | Longitude. |
| `category_ratings` | Category scores (profile): each entry has label (the category, such as Cleanliness) and percent (its score as a percentage, such as 70); absent when there are none. |
| `languages` | Languages spoken at the property, as Expedia lists them (profile); absent when not listed. |
| `review_summary` | Review highlights by topic as Expedia summarizes them (profile): each entry has category, text and mentions; absent when there are none. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/expedia-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_en_fields_profile>

#### `reviews` (reviews)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_label` | Text label for the rating level. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `stay_date` | When the reviewer stayed. |
| `author_name` | Author's display name. |
| `trip_type` | Trip type (business, leisure or family). |
| `stay_duration` | Number of nights stayed. |
| `verified` | Whether the review comes from a verified stay. |
| `language` | Content language code (for example zh, en) as judged by the platform; it can be wrong. |
| `hotel_id` | Hotel ID. |
| `hotel_name` | Hotel name. |
| `hotel_url` | Link to the hotel page. |
| `hotel_rating` | Average guest review score. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `liked` | "Liked" tags the reviewer ticked (such as location or cleanliness); absent when there are none. |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |
| `traveled_with` | Type of travel companions (partner, family, friends or solo). |
| `disliked` | "Disliked" tags the reviewer ticked; absent when there are none. |

In this test `title` was empty. Not every record has a value for it.

All parameters and fields: <https://everyinfra.com/en/expedia-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_en_fields_reviews>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search Tokyo --out hotels.csv` | 2026-11-29 19:29 | 24 | $0.001389 |
| `python main.py hotel "<hotel url>" --out hotel.json` | 2026-11-29 19:29 | 1 | $0.001389 |
| `python main.py reviews "<hotel url>" --out reviews.csv` | 2026-11-29 19:30 | 20 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Expedia 公开数据：按目的地搜酒店，读酒店资料和住客评价。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39，失败不收费。这个平台全部 4 个接口：<https://everyinfra.com/expedia-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/expedia
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search Tokyo --out hotels.csv
python main.py hotel "<酒店链接>" --out hotel.json
python main.py reviews "<酒店链接>" --out reviews.csv
```

- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"expedia","action":"search","params":{"keyword":"Tokyo"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`profile`、`reviews` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 4 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 租车报价 | `car_rental` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/expedia-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `hotel_id` | 酒店 ID。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `neighborhood` | 所在街区。 |
| `region` | 所属区域。 |
| `rating` | 评分。 |
| `rating_label` | 评分的文字档位。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `price_per_night` | 每晚价格。 |
| `price_total` | 总价：search 是整个入住期的总价，car_rental 是整段租期的总价。 |
| `discount_percent` | 折扣百分比。 |
| `vip_access` | 是否为 Expedia VIP Access 酒店（会员专属权益）。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/expedia-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_zh_fields_search>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `hotel_id` | 酒店 ID。 |
| `hotel_name` | 酒店名称。 |
| `hotel_url` | 酒店页链接。 |
| `rating` | 评分。 |
| `rating_label` | 评分的文字档位。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `star_rating` | 酒店星级，官方硬件评定，**与 hotel_rating 不是一回事**。 |
| `property_type` | 住宿类型（如酒店、公寓），按 Expedia 原文（profile）。 |
| `address` | 详细地址，原文透传。 |
| `latitude` | 纬度。 |
| `longitude` | 经度。 |
| `category_ratings` | 分项评分列表（profile）：每项含 label（项目名，如 Cleanliness）和 percent（该项得分的百分数，如 70）；没有时不出现这个字段。 |
| `languages` | 酒店可用语言列表，按 Expedia 原文（profile）；没有时不出现这个字段。 |
| `review_summary` | Expedia 按主题汇总的点评要点（profile）：每项含 category、text、mentions；没有时不出现这个字段。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/expedia-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_zh_fields_profile>

#### `reviews`（评价）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `title` | 标题。 |
| `rating` | 评分。 |
| `rating_label` | 评分的文字档位。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `stay_date` | 点评人入住的时间。 |
| `author_name` | 作者昵称（显示名）。 |
| `trip_type` | 出行类型（商务/休闲/家庭）。 |
| `stay_duration` | 住宿晚数。 |
| `verified` | 是否为已验证入住的点评。 |
| `language` | 内容语言代码（如 zh、en），由平台判定，可能不准。 |
| `hotel_id` | 酒店 ID。 |
| `hotel_name` | 酒店名称。 |
| `hotel_url` | 酒店页链接。 |
| `hotel_rating` | 住客点评均分。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `liked` | 点评者勾选的「喜欢」标签（如位置、干净程度）；没有时不出现这个字段。 |
| `rating_scale` | 上一列 `rating` 的满分。 |
| `traveled_with` | 同行人类型（伴侣/家人/朋友/独行）。 |
| `disliked` | 点评者勾选的「不喜欢」标签；没有时不出现这个字段。 |

这次实测里 `title` 是空的，不是每条记录都有。

完整参数和字段：<https://everyinfra.com/expedia-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_zh_fields_reviews>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search Tokyo --out hotels.csv` | 2026-11-29 19:29 | 24 | $0.001389 |
| `python main.py hotel "<酒店链接>" --out hotel.json` | 2026-11-29 19:29 | 1 | $0.001389 |
| `python main.py reviews "<酒店链接>" --out reviews.csv` | 2026-11-29 19:30 | 20 | $0.001389 |

`profile` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "rating": 9,
  "review_count": 2473,
  "rating_scale": 10
}
```
