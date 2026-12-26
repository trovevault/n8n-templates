# n8n Workflow Template: Cross-Border Landed Cost & Marketplace Margin Engine

A starter workflow that runs **Cross-Border Landed Cost & Marketplace Margin Engine** (`trovevault/cross-border-landed-cost-engine`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/cross-border-landed-cost-engine?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=cross-border-landed-cost-engine

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Cross-Border Landed Cost & Marketplace Margin Engine**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "sku": "SKU-DEMO-01",
  "unitCost": 14.5,
  "costCurrency": "USD",
  "shippingCost": 4.2,
  "sellingPrice": 49.99,
  "sellingCurrency": "EUR",
  "originCountry": "CN",
  "destinationCountry": "DE",
  "category": "apparel",
  "marketplace": "amazon_fba_eu",
  "weightKg": 0.45,
  "returnRatePct": 8,
  "targetMarginPct": 25
}
```
