# Worten Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=worten-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=worten-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=worten-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=worten-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Worten Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/worten?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877) is a dedicated endpoint for collecting public Worten data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877); this guide explains how the Worten Scraper works and provides code examples you can run.

- [What is the Worten Scraper?](#what-is-the-worten-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Worten Scraper?

Worten is an Iberian electronics and appliance retailer, operating in Portugal and Spain, and that
regional footprint is the first thing to get right: the Portuguese and Spanish storefronts carry
their own catalogues, prices in euros and their own promotional calendars. Requesting the wrong
domain gives you a perfectly valid page for the wrong market.

Beyond that it behaves like consumer electronics retail generally does. Listings are
specification-heavy, the same model appears under slightly different names across retailers, and
prices move on campaign weeks rather than continuously. Geo-target the request to the market whose
prices you want, and keep the storefront with every record.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877) instead.

## How it works

You can get Worten results by providing your own URLs to our service. We can return the HTML for any page you like.

### Python code example

The example below illustrates how you can get HTML of Worten page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.worten.pt/promocoes/pequenos-eletrodomesticos'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/worten-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"pt-PT\" data-capo=\"\"><head><meta charset=\"utf-8\">\n<meta name=\"viewport\" co ... </html>",
      "created_at": "2025-02-20 12:42:22",
      "updated_at": "2025-02-20 12:42:24",
      "page": 1,
      "url": "https://www.worten.pt/promocoes/pequenos-eletrodomesticos",
      "job_id": "7165687125755597825",
      "status_code": 200
    }
  ]
}
```
Using our special Worten Scraper, you can conveniently pull out public data from any desired Worten web page. Gather all pertinent product data, such as the trending appliances, updated gadget details, or the opinions of tech enthusiasts to better understand the market dynamics and outmaneuver your rivals. In case of any queries, reach out to our dedicated support team through live chat or send them an email at hello@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Iberian price monitoring | Electronics and appliance prices across the Portuguese and Spanish storefronts |
| Cross-border comparison | How the same model is priced in PT versus ES |
| Campaign tracking | Promotional pricing through campaign periods against the preceding regular price |
| Catalogue research | Which brands and models are stocked in a category over time |
| Stock and delivery signals | Availability and stated delivery options, which vary by market |
| Marketplace offers | Third-party seller listings beside Worten's own on the same product |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which Worten storefronts can I collect?

Portugal and Spain each have their own site, catalogue and pricing. Request the domain for the market you want and geo-target the request to match it.

### What currency are prices in?

Euros on both storefronts — but the prices themselves differ by market, so the currency being the same does not make the figures interchangeable.

### Does it render JavaScript?

Yes. Listings and prices load client-side, so request a rendered page. The example below handles that through the Universal source.

### Can I get structured output?

There is no dedicated Worten parser. You will receive the rendered page and parse the fields you need, or supply your own parsing instructions.

### Is scraping Worten legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Review the site's terms and take your own legal advice.

## Learn more

- [Worten Scraper API](https://oxylabs.io/products/web-api/scrape/ecommerce/worten?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877) — other marketplaces and retailers
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=worten-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
