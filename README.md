[Allrecipes Recipes Ingredients Nutrition](https://apify.com/fortuitous_pirate/allrecipes-recipes-ingredients-nutrition?fpr=data)

# AllRecipes - Recipes with Ingredients, Nutrition & Ratings

## Overview

Scrapes AllRecipes. com for complete recipe data including ingredients, step-by-step instructions, nutrition facts (calories, fat, protein, carbs), ratings, prep time, cook time, and servings. Recipes with Ingredients, Nutrition & Ratings.

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Includes ratings and review data
- Supports direct URL input for targeted scraping
- Built-in proxy support for reliable data collection

## Use Cases

- **Aggregate** - Aggregate recipes for content platforms and meal planners
- **Build** - Build nutrition databases from recipe ingredients
- **Analyze** - Analyze food trends and popular ingredients
- **Create** - Create recipe recommendation datasets

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `searchQuery` | string | Keywords to search for recipes (e.g., 'chicken pasta', 'vegetarian dinner', '... |  |
| `startUrls` | array | Direct URLs to scrape. Can be search pages, category pages, or individual rec... | `[]` |
| `category` | string | Filter by recipe category |  |
| `maxRecipes` | integer **(required)** | Maximum number of recipes to scrape | `50` |
| `includeNutrition` | boolean | Extract detailed nutrition information (calories, fat, protein, carbs, etc.) | true |
| `includeInstructions` | boolean | Extract step-by-step cooking instructions | true |
| `proxyConfiguration` | object | Proxy settings for the scraper | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "name": "AllRecipes Sample Item",
  "rating": 4.5,
  "reviewCount": 127,
  "prepTime": "30 minutes",
  "cookTime": "30 minutes",
  "totalTime": "Sample totalTime",
  "servings": 4,
  "calories": "Sample calories",
  "ingredients": [
    "flour",
    "sugar",
    "butter",
    "eggs"
  ],
  "url": "https://example.com/item/12345"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [AllRecipes - Recipes with Ingredients, Nutrition & Ratings](https://apify.com/fortuitous_pirate/allrecipes-recipes-ingredients-nutrition) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~allrecipes-recipes-ingredients-nutrition/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/allrecipes-recipes-ingredients-nutrition").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect AllRecipes - Recipes with Ingredients, Nutrition & Ratings with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration