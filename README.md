[Amazon Product Scraper](https://apify.com/fatihai-tools/amazon-product-scraper?fpr=data)

# Amazon Product Scraper

Scrape Amazon product listings at scale — prices, ratings, reviews, availability, images, categories, and more. Supports 12 Amazon marketplaces.

## Features

- Search by **keyword** or scrape **direct product URLs**
- Extracts: title, ASIN, price, rating, review count, image, Prime badge, seller, availability, categories, brand, bullet features
- Supports **12 Amazon marketplaces**: US, UK, DE, FR, IT, ES, CA, JP, AU, IN, MX, BR
- **Anti-bot bypass** via residential proxies + stealth Playwright
- Automatic **pagination** for search results
- Pay-per-result pricing ($0.005/item)

## Input

```
{
  "searchQueries": ["wireless earbuds", "laptop stand"],
  "productUrls": ["https://www.amazon.com/dp/B09XYZ1234"],
  "maxResults": 50,
  "country": "US",
  "proxy": { "useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"] }
}
```

## Output

```
{
  "title": "Sony WH-1000XM5 Wireless Headphones",
  "asin": "B09XS7JWHH",
  "productUrl": "https://www.amazon.com/dp/B09XS7JWHH",
  "price": "$279.99",
  "rating": 4.4,
  "reviewCount": 12453,
  "imageUrl": "https://m.media-amazon.com/images/I/...",
  "isPrime": true,
  "seller": "Amazon.com",
  "availability": "In Stock",
  "categories": ["Electronics", "Headphones"],
  "brand": "Sony",
  "features": ["Industry-leading noise cancellation", ...],
  "scrapedAt": "2026-03-04T10:00:00.000Z"
}
```

## Supported Countries

| Code | Marketplace |
| --- | --- |
| US | amazon.com |
| UK | amazon.co.uk |
| DE | amazon.de |
| FR | amazon.fr |
| IT | amazon.it |
| ES | amazon.es |
| CA | amazon.ca |
| JP | amazon.co.jp |
| AU | amazon.com.au |
| IN | amazon.in |
| MX | amazon.com.mx |
| BR | amazon.com.br |

## Use Cases

- **Price monitoring** — track competitor prices daily
- **Market research** — analyze top products in any category
- **Dropshipping** — find profitable products with ratings/reviews
- **SEO & content** — gather product data for comparison sites
- **E-commerce analytics** — bulk product data extraction