# n8n Workflow Template: Product Scam Risk Checker

A starter workflow that runs **Product Scam Risk Checker** (`trovevault/product-scam-risk-checker`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/product-scam-risk-checker?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=product-scam-risk-checker

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Product Scam Risk Checker**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "urls": [
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static",
      "label": "demo store homepage"
    },
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static/product/31",
      "label": "demo product page"
    }
  ]
}
```
