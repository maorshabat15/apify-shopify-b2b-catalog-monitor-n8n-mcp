# Shopify B2B Catalog & Price Monitor: n8n workflow, MCP server config & no-code integrations

> **Run it now:** [**Shopify B2B Catalog & Price Monitor on Apify Store**](https://apify.com/maor-data-labs/shopify-b2b-catalog-monitor). Press *Start* and get structured data in minutes.

Monitor competitor Shopify stores at scale: prices, compare-at discounts, SKUs, variants and stock from the public /products.json feed, with run-over-run price change flags.

<!-- why:start -->
## Built for catalog and price monitoring

| What a catalog feed needs | What happens here |
|---|---|
| Direct JSON, not page scraping | Reads the store's own `/products.json`, up to 250 products per request. No browser to start and no HTML to parse. |
| A price you know before the run | You pay per result, and `maxItems` caps the whole run (`maxItemsPerStore` caps each store). |
| A schema that stays put | One fixed schema with numeric prices, currency and `scrapedAt`, in product or variant mode. |
| Many stores in one run | A site that is not a Shopify store, or hides its feed, is skipped with a warning in the log and the other stores continue. |

**What it does not do:** It reads the public product feed, so it cannot see sales volume or exact stock counts.

### Copy and paste: Claude (MCP)

```bash
claude mcp add --transport http apify "https://mcp.apify.com/?actors=maor-data-labs/shopify-b2b-catalog-monitor" --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

Then ask: *"Run maor-data-labs/shopify-b2b-catalog-monitor on these Shopify stores and give me a table."*

### Copy and paste: n8n

HTTP Request node, method `POST`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, JSON body = the Actor input:

```text
https://api.apify.com/v2/acts/maor-data-labs~shopify-b2b-catalog-monitor/run-sync-get-dataset-items
```

Ready workflow file: [n8n-workflow.json](https://github.com/maorshabat15/apify-shopify-b2b-catalog-monitor-n8n-mcp/blob/main/n8n-workflow.json)

### Free sample: 25 rows from your own target

[Ask for a free sample](https://github.com/maorshabat15/apify-shopify-b2b-catalog-monitor-n8n-mcp/issues/new?title=Free+25-row+sample&body=Target%3A%20) with the public site or search term you care about. You get up to 25 live rows as CSV. The request is public, so leave out private details.
<!-- why:end -->

This repository holds ready-made integrations for the Apify Actor
[`maor-data-labs/shopify-b2b-catalog-monitor`](https://apify.com/maor-data-labs/shopify-b2b-catalog-monitor), so you can push its data into **n8n, Make (Integromat), Clay, Google
Sheets, Zapier** or any **AI agent over MCP** without writing a scraper.

- `n8n-workflow.json`: import into n8n (manual or daily schedule), which runs the Actor and returns CSV
- `mcp-config.json`: connects Claude Desktop, Cursor, VS Code or any MCP client to the Actor
- No servers, proxies or browser to maintain: the Actor runs on Apify's cloud.

## What data you get

Fields include: `storeUrl`, `storeDomain`, `productId`, `title`, `handle`, `productUrl`, `vendor`, `productType`, `tags`, `currency`, `minPrice`, `maxPrice`, `compareAtPrice`, `discountPercent`, `onSale`, `available`, `availableVariantCount`, `variantCount`, `skus`, `options`.

Real example record (from a live run):

```json
{
  "storeUrl": "https://www.allbirds.com",
  "storeDomain": "allbirds.com",
  "productId": 7216610836560,
  "title": "Men's Wool Cruiser Waterproof - Dark Grey (Light Grey Sole)",
  "handle": "mens-wool-cruiser-waterproof-dark-grey",
  "productUrl": "https://www.allbirds.com/products/mens-wool-cruiser-waterproof-dark-grey",
  "vendor": "Allbirds",
  "productType": "Shoes",
  "tags": [
    "01/27 RESTOCK",
    "allbirds::carbon-score => undefined",
    "allbirds::cfId => color-91b2f405e8089ce921b032f3bf6ab27c"
  ],
  "currency": "USD",
  "minPrice": 112,
  "maxPrice": 112,
  "compareAtPrice": 140,
  "discountPercent": 20,
  "onSale": true,
  "available": false,
  "availableVariantCount": 0,
  "variantCount": 13,
  "skus": [
    "A11660M080",
    "A11660M085",
    "A11660M090"
  ],
  "options": [
    {
      "name": "Size",
      "values": [
        "8",
        "8.5",
        "9",
        "9.5",
        "10",
        "10.5",
        "11",
        "11.5",
        "12",
        "12.5",
        "13",
        "13.5",
        "14"
      ]
    }
  ],
  "imageUrl": "https://cdn.shopify.com/s/files/1/1104/4168/files/A11660_25Q3_Wool-Cruiser-Waterproof-Dark-Grey-Light-Grey-Sole_PDP_LEFT.png?v=1757024728",
  "imageCount": 5,
  "descriptionSnippet": "Cruise into stormy season in style. Our sleek new low-profile sneaker features a waterproof Merino wool blend upper, plus a wrap-around natural rubber blend outsole and one-piece tongue design to help keep water where it belongs (outside of course).",
  "createdAt": "2025-09-04T09:03:28-07:00",
  "updatedAt": "2026-12-18T11:33:53-08:00",
  "publishedAt": "2026-12-16T09:47:31-08:00",
  "variants": [
    {
      "variantId": 41325624033360,
      "sku": "A11660M080",
      "title": "8",
      "price": 112,
      "compareAtPrice": 140,
      "discountPercent": 20,
      "available": false,
      "option1": "8",
      "grams": 996,
      "requiresShipping": true,
      "taxable": true,
      "updatedAt": "2026-12-18T11:33:53-08:00"
    },
    {
      "variantId": 41325624066128,
      "sku": "A11660M085",
      "title": "8.5",
      "price": 112,
      "compareAtPrice": 140,
      "discountPercent": 20,
      "available": false,
      "option1": "8.5",
      "grams": 956,
      "requiresShipping": true,
      "taxable": true,
      "updatedAt": "2026-12-18T11:33:53-08:00"
    },
    {
      "variantId": 41325624098896,
      "sku": "A11660M090",
      "title": "9",
      "price": 112,
      "compareAtPrice": 140,
      "discountPercent": 20,
      "available": false,
      "option1": "9",
      "grams": 996,
      "requiresShipping": true,
      "taxable": true,
      "updatedAt": "2026-12-18T11:33:53-08:00"
    }
  ],
  "changeStatus": "unchanged",
  "scrapedAt": "2026-12-18T19:33:52.745Z"
}
```

## How to use Shopify B2B Catalog & Price Monitor with n8n

1. Download [`n8n-workflow.json`](n8n-workflow.json) and in n8n choose **Workflows → Import from file**.
2. Open the **Run shopify-b2b-catalog-monitor on Apify** node and create an **HTTP Header Auth** credential:
   `Authorization` = `Bearer YOUR_APIFY_TOKEN` (get the token in Apify Console → Settings → API & Integrations).
3. Edit the JSON body (the Actor input) and run it. Results come back as items, ready for
   Google Sheets, Airtable, Postgres, Slack, HubSpot or a webhook.

The workflow calls the Apify API endpoint
`POST https://api.apify.com/v2/acts/maor-data-labs~shopify-b2b-catalog-monitor/run-sync-get-dataset-items`, which runs the Actor
and returns the dataset in one request.

## How to connect Shopify B2B Catalog & Price Monitor to an AI agent (MCP)

Add [`mcp-config.json`](mcp-config.json) to your MCP client (Claude Desktop `claude_desktop_config.json`,
Cursor, Windsurf, VS Code). Use the hosted Apify MCP server (`https://mcp.apify.com`) or the local
`@apify/actors-mcp-server` package. Your agent can then call the Actor as a tool ("get me the data
for these sites") and reason over fresh results.

## How to send the data to Google Sheets

- **No code:** on the [Actor page](https://apify.com/maor-data-labs/shopify-b2b-catalog-monitor) open *Integrations → Google Sheets* and pick a sheet.
  Every run appends rows automatically.
- **Through n8n:** replace the *Save results as CSV* node with a *Google Sheets → Append row* node.

## How to use it with Make (Integromat)

Use the official **Apify** app in Make: *Run an Actor* (`maor-data-labs/shopify-b2b-catalog-monitor`, synchronous), then
*Get Dataset Items* → map them to Google Sheets, HubSpot, Pipedrive or Airtable modules.

## How to enrich rows in Clay

In Clay add an **HTTP API** enrichment column:
`POST https://api.apify.com/v2/acts/maor-data-labs~shopify-b2b-catalog-monitor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN`,
with a JSON body that passes the row's website/domain into the Actor input. Map the returned fields
to new columns.

## Example input

```json
{
  "startUrls": [
    {
      "url": "https://www.allbirds.com"
    },
    {
      "url": "https://kith.com"
    },
    {
      "url": "https://www.colourpop.com"
    }
  ],
  "maxItems": 20,
  "maxItemsPerStore": 0,
  "outputMode": "product",
  "includeVariants": true,
  "onlyDiscounted": false,
  "onlyAvailable": false,
  "trackChanges": true
}
```

## Pricing

Pay only for the results you get, and start on the Apify free plan. See current pricing on the [Actor page](https://apify.com/maor-data-labs/shopify-b2b-catalog-monitor).

## FAQ

**Do I need to code?** No. Use the Apify Console, n8n, Make, Clay or Google Sheets.
**Is the data public?** Yes. The Actor reads only publicly available, structured sources, with no login.
**Can I schedule it?** Yes. Use Apify Schedules, or the daily trigger in the n8n workflow.

---
Built and maintained by [maor-data-labs on Apify](https://apify.com/maor-data-labs).
Repository: `apify-shopify-b2b-catalog-monitor-n8n-mcp`. MIT licensed.

<!-- related-actors:start -->
## Related B2B Automation Actors by Maor Data Labs

Other ready-to-run Apify Actors from the same publisher, each with a free n8n workflow template:

- **[SaaS Pricing Plan Monitor](https://apify.com/maor-data-labs/saas-pricing-plan-monitor)** — track competitors’ SaaS plans, prices and limits, with a diff when they change. n8n template: [apify-saas-pricing-plan-monitor-n8n-mcp](https://github.com/maorshabat15/apify-saas-pricing-plan-monitor-n8n-mcp)
- **[Shopify App Store Vendor Leads](https://apify.com/maor-data-labs/shopify-app-store-vendor-leads)** — Shopify App Store apps with vendor, website, rating and contact details. n8n template: [apify-shopify-app-store-vendor-leads-n8n-mcp](https://github.com/maorshabat15/apify-shopify-app-store-vendor-leads-n8n-mcp)
- **[WooCommerce Store API Extractor](https://apify.com/maor-data-labs/woocommerce-store-api-extractor)** — products, prices and stock from WooCommerce stores, no login needed. n8n template: [apify-woocommerce-store-api-extractor-n8n-mcp](https://github.com/maorshabat15/apify-woocommerce-store-api-extractor-n8n-mcp)
- **[Schema.org Business Lead Extractor](https://apify.com/maor-data-labs/schema-org-business-lead-extractor)** — company name, phone, email, address and socials from business websites. n8n template: [apify-schema-org-business-lead-extractor-n8n-mcp](https://github.com/maorshabat15/apify-schema-org-business-lead-extractor-n8n-mcp)

All Actors: [apify.com/maor-data-labs](https://apify.com/maor-data-labs)
<!-- related-actors:end -->
