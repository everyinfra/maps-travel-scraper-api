# Naver API

[English](#english) · [中文](#中文)

## English

This repo reads public Naver data with Python or curl. You can search Naver Blog and Cafe posts by keyword and read a post's full text and comments. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 to $20.79 per 1,000 calls, and failed calls are not charged. All 4 capabilities: <https://everyinfra.com/en/naver-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/naver
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "서울 맛집" --out posts.csv
python main.py post "<post url>" --out post.json
python main.py comments "<post url>" --out comments.csv
```

- For `post` and `comments`, pass a Naver Blog or Cafe post link; use the `url` from a `search` result. Naver Place links are not accepted.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"naver","action":"search","params":{"keyword":"서울 맛집"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `post` and `comments` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `post` | $1.39 |
| `comments` | $20.79 |

- Billing is per call, about $0.0014 to $0.0208 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- `search` is billed by the rows you ask for: every 10 rows count as one call, and blocks that come back with no rows are not charged.

### All endpoints and prices

4 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Post details | `post` | $1.39 |
| Comments | `comments` | $20.79 |
| Reviews | `reviews` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/naver-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `source` | Source. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_url` | Link to the author's profile on the platform. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `has_video` | Whether the item has a video. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `image_urls` | Array of image links in the platform's display order; absent when there are no images. |
| `mentioned_places` | Places mentioned in the text, each with name, address, phone, category and latitude/longitude; the field is absent when there are none. |
| `tags` | Array of tags. |

All parameters and fields: <https://everyinfra.com/en/naver-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_en_fields_search>

#### `post` (post details)

| Field | Meaning |
|---|---|
| `source` | Source. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_url` | Link to the author's profile on the platform. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `has_video` | Whether the item has a video. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `image_urls` | Array of image links in the platform's display order; absent when there are no images. |
| `mentioned_places` | Places mentioned in the text, each with name, address, phone, category and latitude/longitude; the field is absent when there are none. |

All parameters and fields: <https://everyinfra.com/en/naver-api/post?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_en_fields_post>

#### `comments` (comments)

| Field | Meaning |
|---|---|
| `author_name` | Author's display name. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `is_reply` | Whether the item is a reply. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `post_url` | Link to the post this comment belongs to (comments). |

All parameters and fields: <https://everyinfra.com/en/naver-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_en_fields_comments>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search "서울 맛집" --out posts.csv` | 2026-12-06 09:34 | 10 | $0.001389 |
| `python main.py post "<post url>" --out post.json` | 2026-12-06 09:34 | 1 | $0.001389 |
| `python main.py comments "<post url>" --out comments.csv` | 2026-12-06 09:35 | 16 | $0.020792 |

## 中文

本仓库用 Python 或 curl 读 Naver 公开数据：按关键词搜 Naver 博客和 Cafe 文章，读文章正文和评论。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39 到 $20.79，失败不收费。这个平台全部 4 个接口：<https://everyinfra.com/naver-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/naver
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "서울 맛집" --out posts.csv
python main.py post "<文章链接>" --out post.json
python main.py comments "<文章链接>" --out comments.csv
```

- `post` 和 `comments` 传具体的 Naver Blog 或 Cafe 文章链接，用 `search` 结果里的 `url`；不收 Naver Place 商户链接。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"naver","action":"search","params":{"keyword":"서울 맛집"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`post`、`comments` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 单条内容 | `post` | $1.39 |
| 评论 | `comments` | $20.79 |

- 按调用次数计费，每次约 $0.0014 到 $0.0208。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `search` 按要的条数计费，每 10 条算一次调用，没返回数据的部分不收费。

### 全部接口和价格

这个平台线上共 4 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 单条内容 | `post` | $1.39 |
| 评论 | `comments` | $20.79 |
| 评价 | `reviews` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/naver-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `source` | 来源。 |
| `title` | 标题。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_url` | 作者在原平台的主页链接。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `has_video` | 是否有视频。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `image_urls` | 图片链接数组，按平台展示顺序；没有图片时不出现这个字段。 |
| `mentioned_places` | 文中提到的地点，每项含名称、地址、电话、分类和经纬度；没有时不出现这个字段。 |
| `tags` | 标签数组。 |

完整参数和字段：<https://everyinfra.com/naver-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_zh_fields_search>

#### `post`（单条内容）

| 字段 | 含义 |
|---|---|
| `source` | 来源。 |
| `title` | 标题。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_url` | 作者在原平台的主页链接。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `has_video` | 是否有视频。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `image_urls` | 图片链接数组，按平台展示顺序；没有图片时不出现这个字段。 |
| `mentioned_places` | 文中提到的地点，每项含名称、地址、电话、分类和经纬度；没有时不出现这个字段。 |

完整参数和字段：<https://everyinfra.com/naver-api/post?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_zh_fields_post>

#### `comments`（评论）

| 字段 | 含义 |
|---|---|
| `author_name` | 作者昵称（显示名）。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `is_reply` | 是否为回复。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `post_url` | 这条评论所属帖子的链接（comments）。 |

完整参数和字段：<https://everyinfra.com/naver-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_zh_fields_comments>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search "서울 맛집" --out posts.csv` | 2026-12-06 09:34 | 10 | $0.001389 |
| `python main.py post "<文章链接>" --out post.json` | 2026-12-06 09:34 | 1 | $0.001389 |
| `python main.py comments "<文章链接>" --out comments.csv` | 2026-12-06 09:35 | 16 | $0.020792 |

`post` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "title": "[서울 맛집투어 18탄] 잠실 초밥 \"스시준\" 스페셜초밥 12p 내돈내산 솔직후기 (가격·주차·메뉴·웨이팅)",
  "category": "서울",
  "like_count": 0,
  "comment_count": 10,
  "posted_at": "2026-11-06T15:00:00"
}
```
