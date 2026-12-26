# n8n Workflow Template: Marketplace Fee & Profit Calculator

A starter workflow that runs **Marketplace Fee & Profit Calculator** (`trovevault/marketplace-fee-calculator`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/marketplace-fee-calculator?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=marketplace-fee-calculator

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Marketplace Fee & Profit Calculator**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "country": "US",
  "marketplaces": [
    "amazon",
    "ebay",
    "etsy"
  ],
  "fulfillmentScenario": "compare",
  "products": [
    {
      "sku": "ceramic-mug-12oz",
      "productName": "12 oz ceramic mug",
      "category": "home_kitchen",
      "salePrice": 24.99,
      "productCost": 6.25,
      "shippingCharged": 4.99,
      "shippingCostToSeller": 5.65,
      "weightOz": 14,
      "lengthIn": 5,
      "widthIn": 4,
      "heightIn": 4
    }
  ]
}
```
