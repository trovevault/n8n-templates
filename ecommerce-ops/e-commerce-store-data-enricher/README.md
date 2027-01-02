# Enrich a list of online stores with company data with n8n

A starter workflow that runs **E-commerce Store Data Enricher** (`trovevault/e-commerce-store-data-enricher`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/e-commerce-store-data-enricher?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=e-commerce-store-data-enricher

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run E-commerce Store Data Enricher**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "domains": [
    "chubbiesshorts.com",
    "tentree.com",
    "ruggable.com"
  ]
}
```

**Video:** [Get Every Social Link From an Online Store](https://www.youtube.com/shorts/9fluUZGMz_I)
