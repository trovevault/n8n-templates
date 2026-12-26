# n8n Workflow Template: Apify Store README Optimizer

A starter workflow that runs **Apify Store README Optimizer** (`trovevault/apify-store-readme-optimizer`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/apify-store-readme-optimizer?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=apify-store-readme-optimizer

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Apify Store README Optimizer**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "actorIds": [
    "trovevault/shopify-products-scraper"
  ]
}
```
