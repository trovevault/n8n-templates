# Check product price history and score deals with n8n

A starter workflow that runs **Product Price History & Deal Quality Scorer** (`trovevault/deal-quality-scorer`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/deal-quality-scorer?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=deal-quality-scorer

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Product Price History & Deal Quality Scorer**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "productUrls": [
    {
      "url": "https://www.brooklinen.com/products/pride-stripe-beach-towel-last-call"
    },
    {
      "url": "https://www.allbirds.com/products/mens-tree-runners"
    }
  ]
}
```

**Video:** [Percent Off or Dollars Off: What Matters?](https://www.youtube.com/shorts/Rf1uaDrXnMc)
