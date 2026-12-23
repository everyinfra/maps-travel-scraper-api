# Google Maps, Travel and Real Estate Scraper API

[English](#english) · [中文](#中文)

## English

Read public data from 10 platforms with Python or curl. Each platform has its own folder that runs on its own. You need one EveryInfra API key and no platform account or cookie.

| Platform | What the example reads | Per 1,000 calls | All endpoints |
|---|---|---|---|
| [Google Maps Reviews](google-maps-reviews/) | Search businesses and places by keyword, read a place's details (address, phone, opening hours, rating) and its reviews, and list every review one reviewer has written | $1.39 | [6](https://everyinfra.com/en/google-maps-reviews-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=google_maps_reviews_en_table) |
| [TripAdvisor](tripadvisor/) | Search hotels, restaurants and attractions by place name, read a place's details and traveler reviews, and list restaurants and attractions in a city | $1.39 | [5](https://everyinfra.com/en/tripadvisor-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=tripadvisor_en_table) |
| [Airbnb](airbnb/) | Search Airbnb listings by city and read a listing's details, guest reviews, and availability calendar | $1.39 | [5](https://everyinfra.com/en/airbnb-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_en_table) |
| [Booking](booking/) | Search hotels and stays by destination and read a property's details, guest reviews, and room prices | $1.39 | [4](https://everyinfra.com/en/booking-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_en_table) |
| [Expedia](expedia/) | Search hotels by destination and read a hotel's details and guest reviews | $1.39 | [4](https://everyinfra.com/en/expedia-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_en_table) |
| [Zillow](zillow/) | Search homes by city or ZIP code, read a home's details and Zestimate, and list real estate agents in a state | $1.39 | [5](https://everyinfra.com/en/zillow-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=zillow_en_table) |
| [Realtor](realtor/) | Search listings by ZIP code or city, read a listing's details, and find agents in a city | $1.39 | [3](https://everyinfra.com/en/realtor-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_en_table) |
| [Craigslist](craigslist/) | Search classified listings by keyword and read a listing's details, search suggestions, and the list of city sites | $0.56 to $1.39 | [5](https://everyinfra.com/en/craigslist-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=craigslist_en_table) |
| [Naver](naver/) | Search Naver Blog and Cafe posts by keyword and read a post's full text and comments | $1.39 to $20.79 | [4](https://everyinfra.com/en/naver-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_en_table) |
| [Yandex](yandex/) | Find businesses on Yandex Maps by keyword, read a business's reviews, and search Yandex Market products | $1.39 to $22.39 | [3](https://everyinfra.com/en/yandex-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_en_table) |

The last column is the number of live endpoints for that platform, 44 in total.

### Quick start

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/google-maps-reviews
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "coffee shop in Singapore"
```

For another platform, go to its folder. The commands are in that folder's README. Create the API key in the console: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=en_quickstart#quickstart>

### Claude and Cursor (MCP)

The remote MCP URL is <https://api.everyinfra.com/mcp>. Add the `Authorization: Bearer` header with your API key. EveryInfra runs the server, so you install no local program.

Claude Code:

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor and other clients that read `mcp.json` ([examples/mcp.json](examples/mcp.json)):

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Custom connectors in Claude on the web and desktop, and ChatGPT, accept only a URL. Enter <https://api.everyinfra.com/mcp/all>, sign in to EveryInfra when asked, and allow access. You do not need to enter a key. Full steps: <https://everyinfra.com/en/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=en_mcp>

### Price

Billing is per call, with no monthly fee. Set per-key USD spend caps and RPM limits in the console. A few endpoints count "this item does not exist" as one call, and the platform's README says so. Prices: <https://everyinfra.com/en/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=en_pricing>

Follow applicable law and each platform's terms when you use the data. When you use personal information such as nicknames and avatars, keep only the fields you need.

## 中文

10 个平台的公开数据，用 Python 或 curl 读。每个平台一个目录，能单独运行。只需一把 EveryInfra API Key，不用平台账号和 Cookie。

| 平台 | 示例里有什么 | 每千次 | 全部接口 |
|---|---|---|---|
| [Google 地图](google-maps-reviews/) | 按关键词搜商户和地点，读商户资料（地址、电话、营业时间、评分）和用户评论，再看某位点评人写过的全部评论 | $1.39 | [6](https://everyinfra.com/google-maps-reviews-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=google_maps_reviews_zh_table) |
| [TripAdvisor](tripadvisor/) | 按地名搜酒店、餐厅和景点，读地点详情和游客评价，按城市列餐厅和景点 | $1.39 | [5](https://everyinfra.com/tripadvisor-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=tripadvisor_zh_table) |
| [Airbnb](airbnb/) | 按城市搜房源，读房源详情、房客评价和可订日历 | $1.39 | [5](https://everyinfra.com/airbnb-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=airbnb_zh_table) |
| [Booking](booking/) | 按目的地搜酒店和住宿，读住宿资料、住客点评和房型价格 | $1.39 | [4](https://everyinfra.com/booking-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=booking_zh_table) |
| [Expedia](expedia/) | 按目的地搜酒店，读酒店资料和住客评价 | $1.39 | [4](https://everyinfra.com/expedia-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=expedia_zh_table) |
| [Zillow](zillow/) | 按城市或邮编搜房源，读房源详情和估价，查某个州的房产经纪人 | $1.39 | [5](https://everyinfra.com/zillow-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=zillow_zh_table) |
| [Realtor](realtor/) | 按邮编或城市搜房源，读房源详情，按城市找经纪人 | $1.39 | [3](https://everyinfra.com/realtor-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=realtor_zh_table) |
| [Craigslist](craigslist/) | 按关键词搜分类信息，读单条信息详情、搜索联想词和城市分站表 | $0.56 到 $1.39 | [5](https://everyinfra.com/craigslist-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=craigslist_zh_table) |
| [Naver](naver/) | 按关键词搜 Naver 博客和 Cafe 文章，读文章正文和评论 | $1.39 到 $20.79 | [4](https://everyinfra.com/naver-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=naver_zh_table) |
| [Yandex](yandex/) | 在 Yandex 地图上按关键词找商户，读商户评价，并按关键词搜 Yandex Market 商品 | $1.39 到 $22.39 | [3](https://everyinfra.com/yandex-api?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=yandex_zh_table) |

「全部接口」一列是这个平台在线上一共有多少个接口，这 10 个平台合计 44 个。

### 快速开始

```bash
git clone https://github.com/everyinfra/maps-travel-scraper-api.git
cd maps-travel-scraper-api/google-maps-reviews
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "coffee shop in Singapore"
```

换平台就进另一个目录，命令写在那个目录的 README 里。API Key 在控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=zh_quickstart#quickstart>

### 接进 Claude、Cursor（MCP）

远程 MCP 地址是 <https://api.everyinfra.com/mcp>，请求头加 `Authorization: Bearer` 和 API Key；服务器由 EveryInfra 运行，不用装本地程序。

Claude Code：

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor 等读 `mcp.json` 的客户端（[examples/mcp.json](examples/mcp.json)）：

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Claude 网页版和桌面版的自定义连接器、ChatGPT 只能填网址：填 <https://api.everyinfra.com/mcp/all>，连接时登录 EveryInfra 并允许，不用填 Key。完整步骤见 <https://everyinfra.com/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=zh_mcp>

### 怎么收费

按调用次数计费，没有月费。支持在控制台设置单 Key 消费上限与 RPM 速率限制。个别接口查到「内容不存在」也算一次调用，写在那个平台的 README 里。价格见 <https://everyinfra.com/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=maps-travel-scraper-api&utm_content=zh_pricing>

用数据时请遵守所在地法律和平台条款，用到昵称、头像等个人信息时只留业务用得上的字段。

<!-- ecosystem-shelf -->
## Official EveryInfra Ecosystem (156 Platforms · 1,595 Structured APIs)

- **Cloud CLI** (no local Chrome/cookies): [`everyinfra/everyinfra-cli`](https://github.com/everyinfra/everyinfra-cli) (`npx @everyinfra/cli` · `uvx --from everyinfra-cli everyinfra`)
- **Dify Marketplace Official Plugin**: [EveryInfra on Dify Marketplace](https://marketplace.dify.ai/plugins/everyinfra/everyinfra)
- **n8n Verified Community Node**: [`n8n-nodes-everyinfra@0.2.3`](https://github.com/everyinfra/n8n-nodes-everyinfra)
- **Official Chrome Extension**: [EveryInfra on Chrome Web Store](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk)
- **MCP Server & SDKs** (Node · Python · Go · Ruby · LangChain · CrewAI · LlamaIndex · Haystack · PydanticAI · OpenAI Agents · Vercel AI): [`everyinfra/everyinfra-agent-plugins`](https://github.com/everyinfra/everyinfra-agent-plugins)
- **Full API Docs & Console**: [everyinfra.com/en/docs](https://everyinfra.com/en/docs?ref=d1-repo-mapsapi-b1)
<!-- /ecosystem-shelf -->

## Updates

One data API test like the ones above, every day on Telegram: [t.me/everyinfra](https://t.me/everyinfra)

每天一条数据接口实测，发在 Telegram 频道：[t.me/everyinfra](https://t.me/everyinfra)

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com/en/market?ref=d1-repo-mapsapi-b1)
<!-- /company-info -->

## License

MIT
