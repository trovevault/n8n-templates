# n8n Workflow Template: Kleinanzeigen Product Scraper

A starter workflow that runs **Kleinanzeigen Product Scraper** (`trovevault/kleinanzeigen-product-scraper`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/kleinanzeigen-product-scraper?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=kleinanzeigen-product-scraper

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Kleinanzeigen Product Scraper**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "searchTerms": [
    "fahrrad"
  ],
  "maxResultsPerSearch": 25
}
```
