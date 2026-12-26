# n8n Workflow Template: Shopify SEO & Performance Auditor

A starter workflow that runs **Shopify SEO & Performance Auditor** (`trovevault/shopify-seo-performance-auditor`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/shopify-seo-performance-auditor?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=shopify-seo-performance-auditor

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Shopify SEO & Performance Auditor**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "startUrls": [
    {
      "url": "https://www.deathwishcoffee.com",
      "label": "Public Shopify storefront"
    }
  ],
  "maxPagesPerStore": 5
}
```
