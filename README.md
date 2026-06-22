[Finishline Category Scraper](https://apify.com/getdataforme/finishline-category-scraper?fpr=data)

The Finishline Category Scraper is a powerful tool designed to extract detailed product information from the Finishline website. This Actor is perfect for businesses and researchers looking to gather comprehensive data on product listings, including pricing, reviews, and availability.

## Features

- **Comprehensive Data Extraction**: Scrapes detailed product information including pricing, reviews, and images.
- **Customizable Searches**: Tailor your search with specific keywords to target the exact products you need.
- **Proxy Support**: Utilizes Apify's residential proxies to ensure reliable and anonymous data extraction.
- **High Performance**: Efficiently scrapes large volumes of data with a focus on speed and accuracy.
- **User-Friendly Interface**: Easy to set up and configure, even for users with minimal technical expertise.
- **Scalable**: Capable of handling both small-scale and large-scale data extraction tasks.
- **Reliable Output**: Provides structured and consistent data output for seamless integration into your systems.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `searchQuery` | String | Yes | Enter the Search Keywords | "mens" |
| `maxItems` | Integer | No | Maximum number of items to scrape. | 100 |
| `proxyConfiguration` | Object | No | Specifies proxy servers that will be used by the scraper to hide its origin. | Use Apify Proxy |

## Example Usage

### Input JSON

```
{
  "searchQuery": "mens",
  "maxItems": 50,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

### Output JSON

```
[
  {
    "id": "HF5441-104",
    "productId": "prod2823495",
    "name": "Men's Nike Dunk Low Retro Casual Shoes",
    "brand": "Nike",
    "color": {
      "id": "104",
      "description": "White/University Red/White",
      "count": 11
    },
    "pricing": {
      "original": 120,
      "final": 100,
      "onSale": true,
      "saleText": [
        {
          "displayMessage": "New Markdown",
          "displayOnApp": true,
          "displayOnCart": true,
          "displayOnFinishLine": true,
          "displayOnGrid": true,
          "displayOnJDSports": false,
          "displayOnPDP": true,
          "displayOnRecommendations": false,
          "displayOnResponsive": true,
          "endDateTime": "2026-11-12T10:01:00.000Z",
          "messageId": "15beed4c-d9af-4327-8fd8-00e50a3ab2b5",
          "priority": 2,
          "salesTextType": "Categories",
          "startDateTime": "2026-03-24T19:01:00.000Z"
        }
      ]
    },
    "images": {
      "main": "https://media.finishline.com/s/finishline/HF5441_104",
      "medium": "https://media.finishline.com/s/finishline/HF5441_104?$App_M$",
      "large": "https://media.finishline.com/s/finishline/HF5441_104?$App_L$"
    },
    "url": "https://www.finishline.com/pdp/mens-nike-dunk-low-retro-casual-shoes/prod2823495/HF5441/104",
    "reviews": {
      "rating": "5",
      "count": 2971
    },
    "facets": {
      "gender": [],
      "category": [],
      "activity": [],
      "style": [],
      "collection": []
    },
    "meta": {
      "migratedJd": false,
      "priceMask": true
    }
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data on product trends and consumer preferences.
- **Competitive Intelligence**: Monitor competitor pricing and product offerings.
- **Price Monitoring**: Track price changes and promotions over time.
- **Content Aggregation**: Compile product data for content creation and curation.
- **Academic Research**: Analyze market dynamics and consumer behavior.
- **Business Automation**: Automate data collection for inventory management and sales strategies.

## Installation and Usage

1. Search for "Finishline Category Scraper" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The output is a JSON array where each object contains detailed information about a product, including:

- `id`: Unique identifier for the product.
- `name`: Product name.
- `brand`: Brand of the product.
- `pricing`: Pricing details including original and final prices.
- `images`: URLs for product images.
- `url`: Direct link to the product page.
- `reviews`: Customer review ratings and count.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!