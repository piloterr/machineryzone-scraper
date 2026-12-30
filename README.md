<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=machineryzone-scraper"><img src="images/banner.png" alt="MachineryZone Scraper API by Piloterr – scrape MachineryZone data as JSON" width="100%"></a>
</p>

# MachineryZone Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=machineryzone-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr MachineryZone Scraper API** lets you extract public data from MachineryZone as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **MachineryZone Ad API** — Read one MachineryZone ad from its URL: price, make, model, year, hours, seller, location, description and photos of the machine.
- **MachineryZone Search API** — Search used construction equipment on MachineryZone by category or listing URL: prices, hours, locations and the next results page.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [MachineryZone Ad API](#machineryzone-ad-api) | `/v2/machineryzone/ad` | 100 | Read one MachineryZone ad from its URL |
| [MachineryZone Search API](#machineryzone-search-api) | `/v2/machineryzone/search` | 100 | Search used construction equipment on MachineryZone by category or listing URL |

## Table of contents

- [How it works](#how-it-works)
- [MachineryZone Ad API](#machineryzone-ad-api)
- [MachineryZone Search API](#machineryzone-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=machineryzone-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## MachineryZone Ad API

Read one MachineryZone ad from its URL: price, make, model, year, hours, seller, location, description and photos of the machine.

`GET | POST https://api.piloterr.com/v2/machineryzone/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of an ad on www.machineryzone.com, with its numeric identifier in the path, such as a results url returned by MachineryZone Search. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/machineryzone/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.machineryzone.com/used/crawler-excavator/47263122/caterpillar-320-07-p.html",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MachineryzoneAd = {
  id?: string;
  url?: string;
  make?: string;
  name?: string;
  year?: number;
  hours?: number;
  image?: string;
  model?: string;
  price?: number;
  images?: string[];
  seller?: string;
  category?: string;
  currency?: string;
  location?: string;
  power_hp?: number;
  condition?: string;
  reference?: string;
  description?: string;
  transmission?: unknown;
  hours_display?: string;
  power_display?: unknown;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.machineryzone.com/used/crawler-excavator/47263122/caterpillar-320-07-p.html",
});

const response = await fetch(`https://api.piloterr.com/v2/machineryzone/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MachineryzoneAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/machineryzone/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.machineryzone.com/used/crawler-excavator/47263122/caterpillar-320-07-p.html"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "47263122",
  "url": "https://www.machineryzone.com/used/crawler-excavator/47263122/caterpillar-320-07-p.html",
  "make": "Caterpillar",
  "name": "Caterpillar 320-07 P",
  "year": 2022,
  "hours": 5341,
  "image": "https://d1grzqaobpv15j.cloudfront.net/pa/0-0/367419/47263122/47263122_1797578487_764.jpg",
  "model": "320-07 P",
  "price": 151530,
  "images": [
    "https://d1grzqaobpv15j.cloudfront.net/pa/0-0/367419/47263122/47263122_1797578487_764.jpg"
  ],
  "seller": "example",
  "category": "Crawler Excavators",
  "currency": "USD",
  "location": "USA, Arizona",
  "power_hp": null,
  "condition": "Used - Condition not indicated",
  "reference": "TEX-10322654",
  "description": "ATTACHMENTS SHOWN IN PICTURES ARE SUBJECT TO CHANGE, AND MAY NOT BE INCLUDED IN THE PRICE. unit-number : E181924 feature1 : Online Owner'…",
  "transmission": null,
  "hours_display": "5 341 h",
  "power_display": null,
  "price_display": "151,530 $"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Numeric identifier of the ad, taken from its URL. |
| `url` | string | URL of the ad. |
| `make` | string | Manufacturer of the machine. |
| `name` | string | Title of the ad. |
| `year` | integer | Year of manufacture. |
| `hours` | integer | Operating hours. |
| `image` | string | URL of the main photo. |
| `model` | string | Model of the machine. |
| `price` | integer | Asking price, or null when the ad gives none. |
| `images` | string[] | URLs of the photos. |
| `seller` | string | Name of the selling company, when published. |
| `category` | string | Equipment category. |
| `currency` | string | Currency code of the price, such as USD or EUR. |
| `location` | string | Place where the machine is. |
| `power_hp` | number | Power in horsepower, or null when the ad gives none in that unit. |
| `condition` | string | Condition stated by the ad. |
| `reference` | string | Stock reference of the seller. |
| `description` | string | Text of the ad. |
| `transmission` | null | Gearbox or transmission, when given. |
| `hours_display` | string | Operating hours as written on the ad. |
| `power_display` | null | Power as written on the ad. |
| `price_display` | string | Price label shown on the ad. |

## MachineryZone Search API

Search used construction equipment on MachineryZone by category or listing URL: prices, hours, locations and the next results page.

`GET | POST https://api.piloterr.com/v2/machineryzone/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A MachineryZone category name, or the full URL of a listing page on www.machineryzone.com. A name opens page 1 of the category; in a URL, the number in the path is the page. At most 500 characters. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/machineryzone/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "crawler-excavator",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MachineryzoneSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    year?: number;
    hours?: number;
    image?: string;
    price?: number;
    seller?: unknown;
    category?: string;
    currency?: string;
    location?: string;
    power_hp?: unknown;
    hours_display?: string;
    power_display?: unknown;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "crawler-excavator",
});

const response = await fetch(`https://api.piloterr.com/v2/machineryzone/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MachineryzoneSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/machineryzone/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "crawler-excavator"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "47263122",
      "url": "https://www.machineryzone.com/used/crawler-excavator/47263122/caterpillar-320-07-p.html",
      "name": "Caterpillar 320-07 P",
      "year": 2022,
      "hours": 5341,
      "image": "https://d1grzqaobpv15j.cloudfront.net/none/220-160/367419/47263122/47263122_1797578487_764.jpg",
      "price": 141207,
      "seller": null,
      "category": "Crawler Excavators",
      "currency": "EUR",
      "location": "USA, Arizona",
      "power_hp": null,
      "hours_display": "5,341 h",
      "power_display": null,
      "price_display": "141,207 €"
    }
  ],
  "pagination": {
    "next": "https://www.machineryzone.com/used/2/crawler-excavator.html",
    "page": 1,
    "per_page": 50,
    "total_pages": 125,
    "total_results": 6238
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Ads of the page: id, url, name, price, price_display, currency, year, hours, hours_display, power_hp, power_display, category, location, seller and image. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].year` | integer |  |
| `results[].hours` | integer |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].seller` | null |  |
| `results[].category` | string |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].power_hp` | null |  |
| `results[].hours_display` | string |  |
| `results[].power_display` | null |  |
| `results[].price_display` | string |  |
| `pagination` | object | Position in the list: page, per_page (ads read on this page), total_results, total_pages and next (URL of the following page). Unknown values are null. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — MachineryZone plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=machineryzone-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape MachineryZone?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/machineryzone/ad` **100**, `/v2/machineryzone/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=machineryzone-scraper) for plans.

### What data does the MachineryZone API return?

Each endpoint returns structured JSON: **MachineryZone Ad** — `id`, `url`, `make`, `name`, `year`, `hours`; **MachineryZone Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].year`, `results[].hours`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=machineryzone-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=machineryzone-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=machineryzone-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=machineryzone-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>MachineryZone is a trademark of its respective owner. This repository is not affiliated with or endorsed by MachineryZone. Examples are released under the MIT license.</sub>
