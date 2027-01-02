# Scrape BigCommerce store products and prices with n8n

A starter workflow that runs **BigCommerce Products Scraper** (`trovevault/bigcommerce-products-scraper`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/bigcommerce-products-scraper?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=bigcommerce-products-scraper

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run BigCommerce Products Scraper**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "storeUrls": [
    "https://apacdemostore.mybigcommerce.com/"
  ],
  "maxProducts": 3
}
```
