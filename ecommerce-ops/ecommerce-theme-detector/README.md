# Detect the theme of Shopify and other online stores with n8n

A starter workflow that runs **E-commerce Theme Detector** (`trovevault/ecommerce-theme-detector`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/ecommerce-theme-detector?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ecommerce-theme-detector

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run E-commerce Theme Detector**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "urls": [
    "porterandyork.com",
    "nalgene.com",
    "woocommerce.com"
  ]
}
```

**Video:** [How Do Big Stores Name Their Themes?](https://www.youtube.com/shorts/_-1hbtz2wHs)
